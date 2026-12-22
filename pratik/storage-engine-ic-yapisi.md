# 💾 Storage Engine'lerin İç Yapısı

Bu doküman bir veritabanının "diske yazdım" dediği anda arkada ne olduğunu
anlatır: page'ler, WAL ve `fsync`, B-tree ve LSM-tree, MVCC, checkpoint ve crash
recovery, index türleri. Hedef okuyucu, her gün PostgreSQL, MySQL veya MongoDB
kullanan ama motorun içine hiç bakmamış bir backend mühendisi. Sonunda şu
sorulara kendi cevabını verebilmelisin:

- Bir `INSERT` neden bazen 1 ms, bazen 50 ms sürüyor?
- Composite index'te kolon sırası neden bu kadar önemli?
- PostgreSQL tablosu neden içindeki veriden üç kat büyük olabiliyor?
- Cassandra neden yazmada hızlı, silmede dertli?
- "Commit OK" cevabı geldiğinde veri gerçekten diskte mi?

Konular birbirine bağlı. WAL'i anlamadan checkpoint, checkpoint'i anlamadan
crash recovery, MVCC'yi anlamadan VACUUM anlaşılmıyor. Bu yüzden sıralı okumanı
öneririm. Gecikme rakamlarının daha ayrıntılı hali için
[Latency & Kapasite Matematiği](latency-numbers-ve-kapasite-matematigi.md)
dokümanına bakabilirsin.

---

## 📖 Bu Rehberde

1. [Donanım, Page'ler ve Amplification](#1--donanım-pageler-ve-amplification)
2. [WAL ve Durability](#2--wal-ve-durability)
3. [B-Tree Ailesi](#3--b-tree-ailesi)
4. [LSM-Tree](#4--lsm-tree)
5. [B-Tree vs LSM: Trade-off](#5--b-tree-vs-lsm-trade-off)
6. [MVCC: Multi-Version Concurrency Control](#6--mvcc-multi-version-concurrency-control)
7. [Checkpoint, Crash Recovery ve Backup](#7--checkpoint-crash-recovery-ve-backup)
8. [Indexing Stratejileri](#8--indexing-stratejileri)
9. [Buffer Pool, Page Cache ve Direct I/O](#9--buffer-pool-page-cache-ve-direct-io)
10. [Compression ve Encoding](#10--compression-ve-encoding)
11. [Motor Haritası: Kim Neyi Nasıl Yapıyor](#11--motor-haritası-kim-neyi-nasıl-yapıyor)
12. [Üretim Tuzakları](#12--üretim-tuzakları)
13. [Kontrol Listesi](#-kontrol-listesi)
14. [Kaynaklar ve İleri Okuma](#-kaynaklar-ve-i̇leri-okuma)

---

## 1. 🧱 Donanım, Page'ler ve Amplification

### Storage hiyerarşisi

Storage engine tasarımındaki kararların neredeyse hepsi tek bir gerçekten çıkar:
RAM ile kalıcı depolama arasında binlerce kat hız farkı var. Aşağıdaki rakamlar
büyüklük mertebesidir; donanıma, sürücüye ve yüke göre değişir.

| Katman | Tipik erişim gecikmesi | Not |
|---|---|---|
| L1 cache | ~1 ns | Çekirdek başına, onlarca KB |
| L2 cache | ~3-5 ns | |
| L3 cache | ~10-40 ns | Çekirdekler arasında paylaşılır |
| DRAM | ~80-100 ns | |
| Yerel NVMe SSD, random 4 KB okuma | ~10-100 µs | |
| Yerel SATA SSD | ~100 µs civarı | Arayüz bant genişliği ~550 MB/s ile sınırlı |
| Ağ üzerinden blok disk (ör. AWS EBS gp3) | ~1 ms ve üstü | AWS gp3 için "single-digit millisecond" diyor |
| HDD seek + rotation | ~5-10 ms | |
| Object storage ilk byte (ör. S3) | ~100-200 ms | AWS performans kılavuzundaki rakam |

Pratik sonuç: **sık kullanılan veri (working set) RAM'e sığıyorsa** veritabanı
hızlıdır; sığmıyorsa her sorgu diske düşer ve gecikme 100-1000 kat artar. Buffer
pool boyutlandırması, index tasarımı ve "neden bu sorgu bazen yavaş" sorusunun
cevabı çoğu zaman buraya çıkar.

### Sıralı ve random I/O: HDD ile SSD aynı değil

Eski veritabanı literatürü "random I/O pahalı, sıralı I/O ucuz" der. HDD için bu
çok doğrudur: disk kolu (arm) bir yerden başka yere giderken milisaniyeler
geçer, sıralı okumada ise kol yerinde kalır ve plaka döndükçe veri akar. Fark
yüz katı aşabilir.

SSD'de durum farklıdır ve inceliği önemlidir:

- **Random okuma** SSD'de görece ucuzdur. Mekanik parça yok, paralel
  kanallar var. Sıralı okumaya göre fark HDD'deki kadar büyük değildir.
- **Random küçük yazma** SSD'de hâlâ pahalıdır ama sebep farklıdır. Flash
  hücreleri yerinde güncellenemez; önce silinmeleri gerekir ve silme, page'den
  çok daha büyük **erase block**'lar halinde yapılır. SSD'nin içindeki FTL
  (Flash Translation Layer) yazıları yeni yerlere yönlendirir ve arka planda
  garbage collection yapar. Dağınık küçük yazılar bu GC'yi ve cihazın kendi
  write amplification'ını artırır, cihazın ömrünü kısaltır.

Yani "storage engine'ler random yazıyı sıralı yazıya çevirmeye çalışır" fikri
SSD çağında da geçerli; gerekçesi seek süresinden flash'ın fiziğine kaydı.
LSM-tree bu fikrin en uç uygulamasıdır.

### Page: storage engine'in birimi

Disk byte byte okunmaz. İşletim sistemi ve disk blok halinde çalışır;
veritabanları da veriyi sabit boyutlu **page**'lere böler. Bir satırdan tek bir
byte okumak bile o satırın bulunduğu page'in tamamını okumak demektir.

| Motor | Varsayılan page boyutu | Değiştirilebilir mi? |
|---|---|---|
| PostgreSQL | 8 KB | Sadece derleme zamanında (`--with-blocksize`) |
| MySQL InnoDB | 16 KB | `innodb_page_size` (4, 8, 16, 32, 64 KB), sadece instance kurulurken |
| SQLite | 4 KB (3.12.0'dan beri) | `PRAGMA page_size` |
| WiredTiger (MongoDB) | Sabit değil; WiredTiger'ın varsayılan leaf page üst sınırı (`leaf_page_max`) 32 KB | Collection/index oluştururken `configString` ile |
| Linux page cache | 4 KB (x86-64) | |

Page boyutu bir trade-off'tur. Büyük page daha az ağaç seviyesi ve daha iyi
sıkıştırma demektir; ama tek bir satırı değiştirmek için daha fazla byte
okunur, yazılır ve cache'te yer kaplar.

### Slotted page yapısı

PostgreSQL ve InnoDB gibi motorlar değişken uzunluktaki satırları page içinde
**slotted page** düzeniyle tutar. Page'in başında bir header ve bir slot
(line pointer) dizisi vardır; satırlar page'in sonundan başa doğru büyür. Arada
kalan boş alan dolunca page doludur.

```mermaid
flowchart LR
  subgraph P["8 KB page"]
    direction LR
    H["Page header<br/>LSN, boş alan sınırları"] --> S["Slot dizisi<br/>1, 2, 3 ... başa doğru büyür"]
    S --> F["Boş alan"]
    F --> T["Satırlar<br/>sondan başa doğru büyür"]
  end
  S -. "slot 2 offset'i" .-> T
```

Bu düzenin iki faydası var. Birincisi, satır page içinde yer değiştirse bile
dışarıdan ona "page numarası + slot numarası" ile referans verilebilir;
PostgreSQL'de buna **ctid** denir, ör. `(42, 3)`. İkincisi, page'in header'ında
tutulan **LSN** (o page'i en son değiştiren WAL kaydının numarası) crash
recovery'de "bu değişiklik page'e zaten yazılmış mı?" sorusunu cevaplar.

### Üç amplification ve RUM varsayımı

Storage engine'leri karşılaştırırken üç ölçü kullanılır:

| Ölçü | Tanım | Örnek |
|---|---|---|
| **Write amplification** | Diske fiziksel olarak yazılan byte / uygulamanın yazdığı byte | 100 byte'lık satır güncellemesi için 8 KB page + WAL kaydı yazılırsa oran çok yüksektir |
| **Read amplification** | Bir sorgu için okunan page (veya byte) / dönen veri | LSM'de bir key için 5 farklı dosyaya bakmak |
| **Space amplification** | Diskte kaplanan alan / canlı verinin mantıksal boyutu | Silinmiş ama henüz temizlenmemiş versiyonlar, yarı boş page'ler |

Athanassoulis ve arkadaşlarının 2016'da EDBT'de yayımladığı **RUM
Conjecture** (Read, Update, Memory) şunu söyler: bir erişim yöntemi bu üç
maliyetten ikisini optimize ederken üçüncüsünden ödün vermek zorundadır. Bu
kanıtlanmış bir teorem sayılmaz, yine de motorları anlamak için iyi bir pusula.

```mermaid
flowchart TD
  R["Read amplification<br/>düşük okuma maliyeti"]
  W["Write amplification<br/>düşük güncelleme maliyeti"]
  S["Space amplification<br/>düşük alan maliyeti"]
  R <-- "B-tree: okuma iyi,<br/>yerinde güncelleme pahalı" --> W
  W <-- "Size-tiered LSM: yazma iyi,<br/>alan ve okuma pahalı" --> S
  S <-- "Leveled LSM: alan iyi,<br/>compaction yazması pahalı" --> R
```

Bu dokümandaki her tasarım kararını "hangi amplification'ı hangisi karşılığında
düşürüyor?" diye okuyabilirsin.

---

## 2. 📜 WAL ve Durability

### Temel kural

Veritabanının asıl veri dosyaları random erişimli page'lerden oluşur. Her
commit'te değişen page'leri yerinde diske yazmak hem yavaş (random yazma) hem de
tehlikelidir: yazma yarıda kesilirse page bozulur. Çözüm **Write-Ahead
Logging**:

> Bir page'deki değişiklik diske yazılmadan önce, o değişikliği tarif eden log
> kaydı kalıcı depolamaya yazılmış olmalıdır. Commit, log kaydı kalıcı olunca
> tamamlanmış sayılır.

```mermaid
sequenceDiagram
  participant C as Client
  participant DB as Veritabanı
  participant BP as Buffer pool (RAM)
  participant WAL as WAL dosyası
  participant D as Veri dosyaları
  C->>DB: UPDATE accounts SET balance = 50 WHERE id = 7
  DB->>BP: Page'i bellekte değiştir, page artık dirty
  DB->>WAL: WAL kaydını sona ekle (sıralı yazma)
  DB->>WAL: fsync
  WAL-->>DB: kalıcı
  DB-->>C: COMMIT OK
  Note over BP,D: Dirty page daha sonra yazılır<br/>(background writer veya checkpoint)
  BP->>D: Page'i yerine yaz (random yazma, asenkron)
```

Bu düzenin kazançları:

- Commit yolunda sadece **sıralı** bir yazma ve bir `fsync` var.
- Aynı page'e gelen yüzlerce değişiklik bellekte birikir, page diske bir kez
  yazılır. Random yazma sayısı azalır.
- Crash olursa veri dosyaları eski kalmış olabilir ama WAL'de her şey vardır;
  recovery WAL'i yeniden oynatır (replay).

### LSN, redo ve undo

WAL'deki her kaydın monoton artan bir adresi vardır: **LSN** (Log Sequence
Number). PostgreSQL'de LSN, WAL akışındaki byte offset'idir; InnoDB'de de redo
log'daki byte konumunu ifade eder.

Log kayıtları iki tür bilgi taşıyabilir:

- **Redo bilgisi**: değişikliği yeniden yapmak için gereken bilgi ("page 42,
  slot 3'e şu tuple'ı yaz"). Commit olmuş ama page'i diske yazılmamış
  değişiklikleri geri getirir.
- **Undo bilgisi**: değişikliği geri almak için gereken bilgi (eski değer).
  Commit olmamış bir transaction'ın değişikliği diske sızmışsa onu geri alır.

Motorlar bu ikisini farklı yerlerde tutar. PostgreSQL WAL'i redo kayıtlarıdır;
undo'ya ihtiyaç duymaz, çünkü eski versiyonlar zaten heap'te durur (MVCC
bölümünde göreceğiz). InnoDB redo log ile undo log'u ayrı tutar; undo log hem
rollback hem MVCC için kullanılır. WiredTiger'ın journal'ı da redo amaçlıdır.

### write, fsync, fdatasync: veri gerçekte ne zaman kalıcı?

Bir uygulama `write()` çağırdığında veri diske gitmez. Kernel'in **page
cache**'ine kopyalanır ve çağrı hemen döner. Kernel bu dirty page'leri daha
sonra, kendi zamanlamasıyla diske yazar. Arada makine elektrik kesintisi
yaşarsa veri kaybolur.

```mermaid
flowchart LR
  A["Uygulama belleği"] -- "write()" --> B["Kernel page cache<br/>RAM, uçucu"]
  B -- "fsync / fdatasync<br/>veya kernel writeback" --> C["Disk içi write cache<br/>uçucu olabilir"]
  C -- "FLUSH / FUA komutu" --> D["Kalıcı ortam<br/>flash hücreleri, plaka"]
```

- `fsync(fd)`: dosyanın verisini ve metadata'sını (boyut, zaman damgası vb.)
  kalıcı ortama gönderir ve disk cache'ini flush etmesini ister.
- `fdatasync(fd)`: veriyi ve verinin okunması için gereken metadata'yı (ör.
  dosya boyutu değiştiyse onu) yazar; değişiklik zamanı gibi gereksiz
  metadata'yı atlar. WAL için genellikle yeterlidir ve daha ucuzdur.
- `O_DSYNC` / `O_SYNC` ile açılmış dosyada her `write()` kendisi senkron olur.
- `O_DIRECT` page cache'i atlar ama tek başına durability garantisi **vermez**;
  disk cache'i hâlâ devrede olabilir. Bu yüzden direct I/O kullanan motorlar
  da `fsync` veya `O_DSYNC` kullanır.

Veritabanları WAL'i bu çağrılarla diske indirir. PostgreSQL'de hangi yöntemin
kullanılacağını `wal_sync_method` belirler.

### 2018 PostgreSQL fsync olayı (fsyncgate)

`fsync` semantiğinin ne kadar ince olduğunu gösteren gerçek bir olay var.
Mart 2018'de Craig Ringer pgsql-hackers listesinde, bir depolama hatasından
sonra PostgreSQL'in sessizce veri kaybedebildiğini gösterdi. Tartışma
"fsyncgate" adıyla bilinir; Dan Luu thread'i arşivledi.

Sorunun özü şuydu:

1. PostgreSQL checkpoint sırasında veri dosyalarına `fsync` çağırır.
   `fsync` hata (`EIO`) dönerse, checkpoint başarısız sayılır ve bir sonraki
   checkpoint'te `fsync` tekrar denenir.
2. PostgreSQL'in varsayımı: hata dönen dirty page'ler hâlâ page cache'te
   duruyor ve tekrar deneme onları diske yazmayı yeniden deneyecek.
3. Linux'ta (o dönemki davranışla) writeback hatası olduğunda kernel ilgili
   page'leri **temiz** olarak işaretleyebiliyor, yani yazılamayan veri
   cache'ten düşebiliyordu. Hata bilgisi de bir kez raporlanıp
   temizlenebiliyordu.
4. Sonuç: ikinci `fsync` **başarılı** dönüyor, PostgreSQL checkpoint'i
   tamamlanmış sayıp eski WAL'i silebiliyordu. Oysa veri diske hiç
   yazılmamıştı.

```mermaid
sequenceDiagram
  participant PG as PostgreSQL checkpointer
  participant K as Linux kernel
  participant D as Disk
  PG->>K: fsync(data_file)
  K->>D: dirty page'leri yaz
  D-->>K: I/O hatası
  K-->>PG: EIO
  Note over K: Page'ler temiz işaretlenir,<br/>yazılamayan veri cache'ten düşer
  PG->>K: Sonraki checkpoint: fsync(data_file) tekrar
  K-->>PG: OK (yazılacak dirty page kalmadı)
  Note over PG: Checkpoint tamam sanılır,<br/>eski WAL silinebilir: sessiz veri kaybı
```

Çözüm "fsync hatasından sonra tekrar deneme, çök" oldu. Thomas Munro'nun
"PANIC on fsync() failure" değişikliği Kasım 2018'de commit edildi, 9.4'e kadar
desteklenen sürümlere backport edildi ve 14 Şubat 2019'daki minor sürümlerle
(ör. 11.2, 10.7) yayımlandı. Artık `fsync` hata verirse PostgreSQL PANIC ile
kapanır; yeniden açılışta veriyi WAL'den kurtarır, çünkü WAL hâlâ eldedir. Bu
davranışı `data_sync_retry` parametresi kontrol eder ve varsayılanı `off`'tur.

Bu olaydan çıkan ders sadece PostgreSQL'e ait değil:

- Bir `fsync` hatası, dosyanın o ana kadarki durumu hakkında bilgiyi kaybettiğin
  anlamına gelir. **Tekrar denemek güvenli değildir.** Güvenli davranış
  "fail-stop": süreci durdur ve kalıcı log'dan kurtar.
- Kendi uygulamanda bir dosyaya kalıcı yazıyorsan (ör. yerel bir outbox veya
  kuyruk dosyası) aynı kural geçerli. Aşağıdaki group commit örneği bunu
  uygular.

### Disk cache'i ve power-loss protection

`fsync` başarılı döndükten sonra bile veri diskin kendi uçucu (volatile) write
cache'inde olabilir. Doğru davranan bir disk, flush komutu geldiğinde cache'i
kalıcı ortama yazar. Ama tarihsel olarak flush komutunu yok sayan veya yanlış
uygulayan tüketici sınıfı cihazlar raporlandı.

- Kurumsal (enterprise) SSD'lerde genellikle **power-loss protection (PLP)**
  bulunur: kondansatörler, elektrik kesildiğinde cache'teki veriyi flash'a
  yazacak kadar enerji tutar. Bu cihazlarda flush ucuzdur ve güvenilirdir.
- Veritabanı sunucusunda PLP olmayan bir diskte write cache açıksa `fsync`
  güvencesi zayıflar.
- Dosya sisteminin de payı var: ext4, XFS, ZFS ve btrfs'in metadata ve
  sıralama garantileri farklıdır. Dosya sistemi ve mount seçenekleri motorun
  belgelerinde önerilenlerden seçilmeli.
- PostgreSQL'in `fsync = off` ayarı tüm bu zinciri kapatır. Sadece yeniden
  oluşturulabilir veriler için (ör. test veritabanının ilk yüklemesi) kabul
  edilebilir; crash sonrası veritabanının bozulmasına yol açabilir.

### Torn page: full_page_writes ve doublewrite buffer

Bir başka sorun daha var: 8 KB'lık bir PostgreSQL page'i ya da 16 KB'lık bir
InnoDB page'i, işletim sistemi ve disk için tek bir atomik birim değildir.
Elektrik tam page yazılırken kesilirse page'in yarısı yeni, yarısı eski kalır.
Buna **torn page** (partial write) denir. Redo kaydı genellikle "page'in şu
kısmını şöyle değiştir" der; temeli bozuk bir page'e bu değişikliği uygulamak
sonucu düzeltmez.

İki motor iki farklı çözüm kullanır:

- **PostgreSQL `full_page_writes`** (varsayılan `on`): Bir checkpoint'ten sonra
  bir page ilk kez değiştirildiğinde, WAL'e o page'in **tam görüntüsü** (full
  page image) yazılır. Recovery bu tam görüntüden başlar, torn page sorun
  olmaz. Bedeli: checkpoint'ten hemen sonra WAL hacmi sıçrar.
- **InnoDB doublewrite buffer** (varsayılan açık): Dirty page'ler veri
  dosyasındaki yerlerine yazılmadan önce ayrı bir doublewrite alanına yazılır
  ve `fsync` edilir. Crash sonrası veri dosyasındaki page bozuksa doublewrite
  alanındaki sağlam kopyadan onarılır.

Atomik 16 KB yazmayı garanti eden donanım veya dosya sistemi kullanılıyorsa bu
mekanizmalar kapatılabilir; garanti yoksa kapatmak veri bozulmasına davetiye
çıkarır.

### Group commit

`fsync` ucuz değildir. Ağ üzerinden bağlı bir blok diskte milisaniye, PLP'li
yerel NVMe'de onlarca mikrosaniye sürebilir. Her transaction'ın kendi
`fsync`'ini beklemesi, saniyedeki commit sayısını `1 / fsync süresi` ile
sınırlar.

**Group commit** bu sınırı kaldırır: o anda commit etmek isteyen birden fazla
transaction'ın WAL kayıtları birlikte yazılır ve tek bir `fsync` hepsini kalıcı
yapar. Her transaction yaklaşık bir `fsync` süresi bekler, ama tek `fsync`
onlarca transaction'ı taşır. PostgreSQL, InnoDB ve WiredTiger bunu otomatik
yapar. PostgreSQL'de `commit_delay` ile, yoğun yükte grubun büyümesi için kısa
bir bekleme eklenebilir (varsayılan 0).

```mermaid
sequenceDiagram
  participant T1 as Tx 1
  participant T2 as Tx 2
  participant T3 as Tx 3
  participant L as WAL writer
  participant D as Disk
  T1->>L: commit kaydı
  L->>D: write + fsync (sadece Tx 1)
  T2->>L: commit kaydı (fsync sürerken gelir)
  T3->>L: commit kaydı (fsync sürerken gelir)
  D-->>L: fsync tamam
  L-->>T1: OK
  L->>D: write + fsync (Tx 2 ve Tx 3 birlikte)
  D-->>L: fsync tamam
  L-->>T2: OK
  L-->>T3: OK
```

Aynı fikri uygulama tarafında, yerel bir append-only log için şöyle
yazabiliriz. Bekleyen kayıtlar bir batch'te toplanır, tek `datasync` ile kalıcı
olur. `fsync` hata verirse log "kırık" işaretlenir ve sonraki tüm yazmalar
reddedilir; fsyncgate'in dersi.

```ts
import { open, type FileHandle } from "node:fs/promises";

interface Pending {
  readonly line: string;
  readonly resolve: () => void;
  readonly reject: (err: unknown) => void;
}

export class GroupCommitLog {
  private pending: Pending[] = [];
  private flushing: Promise<void> | null = null;
  private broken: unknown = null;

  private constructor(private readonly fh: FileHandle) {}

  static async open(path: string): Promise<GroupCommitLog> {
    return new GroupCommitLog(await open(path, "a"));
  }

  append(record: object): Promise<void> {
    if (this.broken !== null) {
      return Promise.reject(new Error("log is broken", {
        cause: this.broken,
      }));
    }
    return new Promise((resolve, reject) => {
      const line = JSON.stringify(record) + "\n";
      this.pending.push({ line, resolve, reject });
      this.flushing ??= this.drain();
    });
  }

  // Waits for in-flight batches, then closes the file.
  async close(): Promise<void> {
    await this.flushing;
    await this.fh.close();
  }

  private async drain(): Promise<void> {
    try {
      while (this.pending.length > 0) {
        // Records that arrive during the fsync form the next batch.
        const batch = this.pending;
        this.pending = [];
        await this.flushBatch(batch);
      }
    } finally {
      this.flushing = null;
    }
  }

  private async flushBatch(batch: Pending[]): Promise<void> {
    if (this.broken !== null) {
      batch.forEach((p) => p.reject(this.broken));
      return;
    }
    try {
      await this.fh.write(batch.map((p) => p.line).join(""));
      await this.fh.datasync(); // one fsync for the whole batch
      batch.forEach((p) => p.resolve());
    } catch (err) {
      // After a failed fsync the file state is unknown: never retry.
      this.broken = err;
      batch.forEach((p) => p.reject(err));
    }
  }
}
```

Bu örnek öğretmek için yazıldı. Gerçek bir log'da kayıtların checksum'ı,
yarım yazılmış son satırın recovery'de atlanması ve dosya rotasyonu da gerekir.

### Motor ayarları: PostgreSQL, InnoDB, MongoDB

Her motor durability ile gecikme arasındaki dengeyi ayarlanabilir bırakır. Bu
ayarları değiştirmeden önce "crash olursa ne kaybederim?" sorusunu
cevaplamalısın.

**PostgreSQL**

| Ayar | Varsayılan | Anlamı |
|---|---|---|
| `synchronous_commit` | `on` | `on`: commit, WAL yerel diske `fsync` edilince döner (senkron replica varsa onun onayı da beklenir). `off`: commit WAL flush'ını beklemeden döner |
| `wal_writer_delay` | 200 ms | WAL writer'ın uyanma aralığı |
| `wal_level` | `replica` | Replication ve PITR için yeterli; logical decoding için `logical` |
| `max_wal_size` | 1 GB | Checkpoint'i tetikleyen WAL hacmi (yumuşak sınır) |
| `checkpoint_timeout` | 5 min | En uzun checkpoint aralığı |
| `checkpoint_completion_target` | 0.9 | Checkpoint yazmalarını aralığın %90'ına yay |

`synchronous_commit = off` veritabanını **bozmaz**; crash'te sadece son birkaç
yüz milisaniyelik commit'ler kaybolabilir. PostgreSQL belgeleri risk
penceresini normal koşullarda yaklaşık `3 × wal_writer_delay`, yani varsayılan
ayarla ~600 ms olarak verir. Bu ayar transaction bazında da değiştirilebilir:
log veya metrik gibi kaybı tolere edilen yazmalar için
`SET LOCAL synchronous_commit = off` kullanılıp ödeme gibi kritik yazmalar
senkron bırakılabilir. Kazanılan throughput donanıma bağlıdır; kendi yükünde
ölçmeden rakam varsayma.

**MySQL InnoDB**

| `innodb_flush_log_at_trx_commit` | Davranış | Crash'te kayıp |
|---|---|---|
| `1` (varsayılan) | Her commit'te redo log yazılır ve flush edilir | Yok (tam ACID) |
| `2` | Her commit'te OS'e yazılır, flush yaklaşık saniyede bir | mysqld çökerse kayıp yok; işletim sistemi veya makine çökerse ~1 sn |
| `0` | Yazma ve flush yaklaşık saniyede bir | mysqld çökmesinde bile ~1 sn |

Replication kullanıyorsan binary log için `sync_binlog = 1` (varsayılan) da
aynı derecede önemlidir.

**MongoDB (WiredTiger)**

- WiredTiger her yazmayı önce journal'a ekler. Journal, belgelere göre
  varsayılan olarak yaklaşık her 100 ms'de diske senkronize edilir
  (`storage.journal.commitIntervalMs`).
- Uygulama tarafında durability'yi **write concern** belirler.
  `{ w: "majority", j: true }` yazmanın replica set çoğunluğunda journal'a
  girmesini bekler. Replica set'lerde varsayılan write concern MongoDB 5.0'dan
  beri `w: "majority"`dir; `j` belirtilmezse `writeConcernMajorityJournalDefault`
  (varsayılan `true`) nedeniyle majority yazmalar journal'ı da bekler.
- `w: 1` ile onaylanan bir yazma, primary çöküp bu yazmayı almamış bir
  secondary seçilirse **rollback** edilebilir. "Kalıcılık" tek makine diskinden
  çok replication protokolüyle ilgilidir.

**Cassandra ve RocksDB** gibi LSM sistemleri de WAL kullanır (Cassandra'da
adı commit log). İkisinin varsayılanı da ilk bakışta şaşırtıcı:

- Cassandra'nın `commitlog_sync` varsayılanı `periodic`: yazma, commit log'a
  eklenince onaylanır ama `fsync` varsayılan olarak 10 saniyede bir yapılır.
  Cassandra tek makinenin diskine değil, birden fazla replica'ya güvenir.
- RocksDB'de `WriteOptions.sync` varsayılan `false`: WAL OS'e yazılır ama
  `fsync` edilmez. Süreç çökmesi veriyi kaybettirmez, makine çökmesi
  kaybettirebilir.

---

## 3. 🌳 B-Tree Ailesi

B-tree, Bayer ve McCreight'in 1970'te teknik rapor olarak yazıp 1972'de Acta
Informatica'da yayımladığı yapı. 50 yılı aşkın süredir ilişkisel
veritabanlarının varsayılan index yapısı.

### Neden B-tree diske uyar: fanout hesabı

İkili arama ağacında (binary search tree) her node'da tek key ve iki çocuk
vardır. 1 milyar key için ağaç yüksekliği ~30 olur. Her node ayrı bir diskte
ayrı bir yerde duruyorsa bir arama 30 random okuma demektir.

B-tree'nin fikri, node'u **bir disk page'i** büyüklüğünde yapmak ve içine
yüzlerce key sığdırmaktır. Bir node'daki çocuk sayısına **fanout** denir.

Kaba bir hesap yapalım. PostgreSQL'de 8 KB'lık bir index page'i, `bigint` key
için her girdi yaklaşık 20 byte (8 byte key + 8 byte tuple header + 4 byte line
pointer) taşır. Page header'ı ve boş bırakılan alanı düşünce page başına
birkaç yüz girdi kalır. Fanout'u yuvarlak 300 alalım:

| Seviye sayısı | Adreslenebilir key sayısı (fanout 300) |
|---|---|
| 1 (sadece root) | 300 |
| 2 | 90.000 |
| 3 | 27 milyon |
| 4 | 8,1 milyar |

Milyarlarca satırlık bir tabloda bile arama 4 page okumasıdır. Üstelik root ve
internal page'ler az sayıda olduğundan neredeyse her zaman buffer pool'da
durur; pratikte bir arama sadece 1-2 page için diske gider.

### B-tree ve B+ tree farkı

Orijinal B-tree'de key'ler ve onlara bağlı değerler (veya satır pointer'ları)
ağacın **her seviyesinde** bulunabilir. Veritabanlarının neredeyse tamamı ise
**B+ tree** varyantını kullanır:

| Özellik | B-tree | B+ tree |
|---|---|---|
| Değerler nerede? | Her node'da | Sadece leaf'lerde |
| Internal node'lar | Key + değer + çocuk pointer'ları | Sadece ayırıcı key + çocuk pointer'ları |
| Fanout | Daha düşük (değerler yer kaplar) | Daha yüksek, ağaç daha kısa |
| Range scan | Ağaçta gezinmek gerekir | Leaf'ler birbirine bağlı, sıralı yürünür |
| Bir key ağaçta kaç kez geçer? | Bir kez | Ayırıcı olarak internal node'da da geçebilir |

```mermaid
flowchart TD
  R["Root: 40 | 80"]
  I1["Internal: 15 | 28"]
  I2["Internal: 55 | 67"]
  I3["Internal: 90 | 120"]
  L1["Leaf: 3 7 12"]
  L2["Leaf: 15 21 26"]
  L3["Leaf: 28 33 39"]
  L4["Leaf: 40 48 52"]
  L5["Leaf: 55 60 66"]
  L6["Leaf: 67 71 78"]
  L7["Leaf: 80 85 88"]
  L8["Leaf: 90 101 115"]
  L9["Leaf: 120 130 150"]
  R --> I1
  R --> I2
  R --> I3
  I1 --> L1
  I1 --> L2
  I1 --> L3
  I2 --> L4
  I2 --> L5
  I2 --> L6
  I3 --> L7
  I3 --> L8
  I3 --> L9
  L1 -.-> L2 -.-> L3 -.-> L4 -.-> L5 -.-> L6 -.-> L7 -.-> L8 -.-> L9
```

Kesikli oklar leaf'ler arasındaki sibling bağlantılarıdır.
`WHERE price BETWEEN 50 AND 100` sorgusu ağaçtan bir kez inip 50'yi bulur,
sonra leaf'ler boyunca sağa yürür. Günlük dilde "B-tree index" dediğimiz şey
pratikte B+ tree'dir.

### Okuma yolu

1. Root page'ten başla.
2. Page içindeki sıralı key'lerde binary search yap, hangi çocuğa ineceğini bul.
3. Leaf'e ulaşana kadar tekrarla.
4. Leaf'te key'i bul. Leaf ya satırın kendisini (clustered index) ya da
   satırın adresini (heap pointer veya primary key) içerir.

### Insert ve page split

Yeni key doğru leaf'e eklenir. Leaf'te yer varsa iş biter: page bellekte
değişir, WAL kaydı yazılır. Yer yoksa **page split** olur:

1. Yeni bir page ayrılır.
2. Dolu page'in key'lerinin yaklaşık yarısı yeni page'e taşınır.
3. İki page'i ayıran key, parent'a eklenir.
4. Parent da doluysa o da bölünür. Bölünme root'a kadar çıkabilir; root
   bölünürse yeni bir root oluşur ve ağaç bir seviye uzar. B-tree'ler aşağıdan
   değil, **yukarıdan** büyür; bu yüzden tüm leaf'ler hep aynı derinliktedir.

```mermaid
flowchart TB
  subgraph BEFORE["Önce: 25 eklenmek isteniyor, leaf dolu"]
    direction TB
    P1["Parent: 10 | 40"]
    A1["Leaf A: 10 15 20 22 30"]
    P1 --> A1
  end
  subgraph AFTER["Sonra: split"]
    direction TB
    P2["Parent: 10 | 22 | 40"]
    A2["Leaf A: 10 15 20"]
    B2["Leaf A': 22 25 30"]
    P2 --> A2
    P2 --> B2
    A2 -.-> B2
  end
  BEFORE --> AFTER
```

Split pahalıdır: birden fazla page değişir, hepsi için WAL kaydı yazılır ve
split sırasında ilgili page'ler kısa süre kilitlenir (latch). Yoğun split, hem
yazma gecikmesini hem de yarı boş page'ler yüzünden space amplification'ı
artırır.

### Sıralı key, random key ve fill factor

Key'lerin hangi sırayla geldiği B-tree'nin sağlığını doğrudan etkiler.

- **Monoton artan key** (auto-increment, zaman sıralı ID'ler, UUIDv7, ObjectId
  gibi önü zaman damgalı ID'ler): Her insert ağacın en sağdaki leaf'ine gider.
  Motorlar bu durumu tanır. InnoDB sıralı insert'lerde page'i yaklaşık 15/16
  oranında doldurur; PostgreSQL de en sağdaki page'i bölerken eski page'i dolu
  bırakır. Sıcak page tek olduğundan buffer pool'da kalır.
- **Random key** (UUIDv4, hash): Her insert ağacın rastgele bir leaf'ine
  gider. Working set büyür, çok sayıda page'in bellekte dirty tutulması
  gerekir, split'ler ağacın her yerinde olur ve page'ler ortalama yarı dolu
  kalır. Tablo büyüdükçe ve index RAM'e sığmaz hale geldikçe insert'ler
  belirgin şekilde yavaşlar.

Bu yüzden primary key veya yoğun yazılan bir index için ID seçerken zaman
sıralı bir format seçmek (UUIDv7, ULID, Snowflake tarzı ID) iyi bir
varsayılandır.

**Fill factor**, page'lerin oluşturulurken ne kadar doldurulacağını belirler.
PostgreSQL'de tablolar için varsayılan 100, B-tree index'ler için 90'dır. Sık
güncellenen tablolarda tablo fill factor'unu düşürmek (ör. 80-90), güncellenen
satırın yeni versiyonunun aynı page'e sığmasını kolaylaştırır; bu HOT update'e
imkan verir (MVCC bölümünde).

### Silme ve merge

Teoride B-tree'de bir page yarıdan az dolu kalınca komşusuyla birleştirilir
(merge). Pratikte motorlar farklı davranır:

- **InnoDB** page doluluk oranı `MERGE_THRESHOLD` altına düşerse (varsayılan
  %50) komşu page ile birleştirmeyi dener. Bu eşik index bazında
  değiştirilebilir.
- **PostgreSQL** B-tree'leri boş olmayan page'leri birleştirmez; sadece
  tamamen boşalmış page'leri ağaçtan çıkarır. Çok satır silinen tablolarda
  index'in seyrek page'lerle şişmesi bu yüzdendir. `REINDEX CONCURRENTLY`
  (PostgreSQL 12+) index'i kilitlemeden yeniden kurar.

### Concurrency: latch crabbing ve B-link tree

Aynı anda yüzlerce thread ağacı okuyup yazıyor. Page'leri korumak için
veritabanları kısa ömürlü, bellek içi kilitler kullanır; bunlara transaction
lock'larından ayırmak için **latch** denir.

- **Latch crabbing (coupling)**: Ağaçtan inerken çocuğun latch'ini al, çocuk
  "güvenliyse" (bu işlemle bölünmeyecekse) parent'ın latch'ini bırak. Yengeç
  gibi bir ayağını bırakmadan diğerini atar.
- **B-link tree** (Lehman ve Yao, 1981): Her node'a sağ kardeşine bir pointer
  ve "bu node'daki en büyük key" (high key) eklenir. Bir okuyucu, split
  yüzünden aradığı key'in sağdaki yeni page'e taşındığını görürse sağ
  pointer'ı izleyerek onu bulur. Böylece okuyucular split sırasında parent'ı
  kilitlemek zorunda kalmaz. PostgreSQL'in B-tree implementasyonu bu algoritma
  üzerine kuruludur.

### Clustered index ve heap tablo

Satırların kendisinin nerede durduğu, motorlar arasındaki en önemli farklardan
biridir ve index tasarımını doğrudan etkiler.

```mermaid
flowchart LR
  subgraph INNO["InnoDB: clustered index"]
    direction TB
    S1["Secondary index: email<br/>leaf: email, PK"] -- "PK ile ikinci arama" --> C1["Clustered index: PK<br/>leaf: satırın tamamı"]
  end
  subgraph PG["PostgreSQL: heap"]
    direction TB
    S2["B-tree index: email<br/>leaf: email, ctid"] -- "ctid ile doğrudan" --> H2["Heap dosyası<br/>sırasız page'ler"]
    S3["Primary key index<br/>leaf: id, ctid"] --> H2
  end
  subgraph WT["WiredTiger: MongoDB"]
    direction TB
    S4["Index: email<br/>key: email, RecordId"] -- "RecordId ile" --> C4["Collection B-tree<br/>key: RecordId, değer: BSON belge"]
  end
```

- **InnoDB**: Tablo, primary key'e göre sıralı bir B+ tree'dir (clustered
  index); leaf'ler satırın tamamını taşır. Secondary index'lerin leaf'leri
  satır adresi yerine **primary key değerini** tutar. Secondary index'ten
  yapılan bir arama, sonra clustered index'te ikinci bir arama gerektirir.
  Sonuçları: PK'yi kısa tut (her secondary index'te tekrar ediyor), PK'yi
  sıralı seç (random PK tüm tabloyu dağıtır). Avantajı: PK ile range scan ve
  PK aramaları tek ağaçta biter.
- **PostgreSQL**: Tablo bir **heap**'tir, yani satırlar belirli bir sırada
  değil, boş yer bulunan page'e yazılır. Primary key dahil bütün index'ler
  eşittir; leaf'leri satırın fiziksel adresini (ctid) taşır. Bir satır
  güncellenip yeni versiyonu başka page'e giderse index'lerin de yeni girdi
  alması gerekir (HOT bunun istisnası).
- **WiredTiger (MongoDB)**: Her collection, içsel bir `RecordId`'ye göre
  anahtarlanmış bir B-tree'dir; belgeler bu ağacın leaf'lerinde durur. `_id`
  dahil her index, key'i `RecordId`'ye eşler. MongoDB 5.3'ten itibaren
  **clustered collection** seçeneği var: collection doğrudan `_id`'ye göre
  sıralı tutulur ve ayrı bir `_id` index'i gerekmez.

### B-tree türevleri

| Türev | Fikir | Nerede |
|---|---|---|
| **Copy-on-write B-tree** | Page yerinde değiştirilmez; değişen page ve root'a kadar atası kopyalanır. Eski root eski snapshot'tır | LMDB, btrfs |
| **Bε-tree / fractal tree** | Internal node'larda değişiklik buffer'ı tutulur; değişiklikler toplu halde aşağı itilir. Write amplification düşer | TokuDB/TokuMX (artık geliştirilmiyor) |
| **Bw-tree** | Latch-free; page'ler yerinde değişmez, delta kayıtları zincirlenir, mapping table ile atomik CAS | SQL Server In-Memory OLTP (Hekaton) range index'leri |

### Üretimde B-tree

| Sistem | Veri yerleşimi | Index |
|---|---|---|
| PostgreSQL | Heap (sırasız) | B-tree (Lehman-Yao tabanlı), ayrıca hash, GIN, GiST, SP-GiST, BRIN |
| MySQL InnoDB | Clustered B+ tree (PK) | Secondary B+ tree (leaf'te PK) |
| SQL Server | Clustered index veya heap | Non-clustered B+ tree |
| MongoDB WiredTiger | RecordId'ye göre B-tree (veya clustered collection) | B-tree |
| SQLite | Rowid'ye göre B-tree | B-tree |
| LMDB | Copy-on-write B+ tree | |

---

## 4. 🪵 LSM-Tree

### Temel fikir

**Log-Structured Merge-Tree** fikri O'Neil, Cheng, Gawlick ve O'Neil'in 1996
tarihli makalesine dayanır. Google'ın 2006'daki Bigtable makalesi bugün
kullanılan memtable + SSTable düzenini yaygınlaştırdı; LevelDB, RocksDB,
Cassandra, HBase ve ScyllaDB bu soydan gelir.

B-tree bir page'i **yerinde günceller** (update-in-place). LSM-tree ise
hiçbir şeyi yerinde güncellemez:

- Yazmalar önce bellekte sıralı bir yapıya (memtable) gider.
- Memtable dolunca diske tek seferde, sıralı olarak, **değiştirilemez**
  (immutable) bir dosya (SSTable) olarak yazılır.
- Aynı key'in eski ve yeni versiyonları farklı dosyalarda birikir. Arka planda
  çalışan **compaction** dosyaları birleştirir, eski versiyonları ve silinmiş
  key'leri atar.

Kazanç: yazma yolunda random I/O yok. Bedel: okuma birden fazla dosyaya
bakabilir ve compaction aynı veriyi defalarca yeniden yazar.

### Write path

```mermaid
flowchart LR
  W["put key, value"] --> WAL["WAL / commit log<br/>sona ekle"]
  WAL --> M["Memtable<br/>bellekte sıralı yapı, ör. skip list"]
  M -- "boyut eşiği aşıldı" --> IM["Immutable memtable<br/>yeni yazmalar yeni memtable'a"]
  IM -- "flush: sıralı tek yazma" --> L0["L0 SSTable"]
  L0 -- "compaction" --> L1["L1 SSTable'ları"]
  L1 -- "compaction" --> L2["L2 SSTable'ları"]
  L0 -. "flush bitince ilgili WAL silinebilir" .-> WAL
```

1. Kayıt WAL'e eklenir (crash'te memtable'ı geri getirmek için).
2. Memtable'a eklenir. RocksDB'nin varsayılan memtable'ı bir skip list'tir ve
   varsayılan `write_buffer_size` 64 MB'tır.
3. Memtable eşiği aşınca immutable olur, yerine yeni bir memtable açılır.
4. Arka plan thread'i immutable memtable'ı sıralı olarak SSTable'a yazar.
   Flush bitince o memtable'ın WAL kısmı artık gerekmez.

Yazma, bellek işlemi + sıralı WAL eklemesidir. Bu yüzden LSM'ler yoğun yazma
yükünde B-tree'ye göre çok daha az random I/O yapar.

### Read path

```mermaid
flowchart TD
  Q["get key"] --> M{"Aktif memtable'da var mı?"}
  M -- "evet" --> RET["Değeri dön<br/>tombstone ise: yok"]
  M -- "hayır" --> IM{"Immutable memtable'larda var mı?"}
  IM -- "evet" --> RET
  IM -- "hayır" --> L0{"L0 dosyaları<br/>yeniden eskiye, hepsi"}
  L0 -- "bulundu" --> RET
  L0 -- "yok" --> LN["L1 ve sonrası: her seviyede<br/>key aralığına göre tek dosya"]
  LN --> BF{"Dosyanın bloom filter'ı<br/>belki var diyor mu?"}
  BF -- "kesin yok" --> NEXT["Sonraki seviye"]
  BF -- "belki" --> IDX["Index bloğu ile data bloğunu bul,<br/>bloğu oku ve ara"]
  IDX -- "bulundu" --> RET
  IDX -- "yok, false positive" --> NEXT
  NEXT --> LN
```

Önemli nokta: **ilk bulunan versiyon kazanır**, çünkü aramalar yeniden eskiye
doğru yapılır. Bulunan şey bir tombstone ise key silinmiştir ve arama durur.

Var olmayan bir key'i aramak en kötü durumdur: her seviyeye bakmak gerekir.
Bloom filter tam olarak bu durumu ucuzlatır.

### SSTable formatı

**SSTable** (Sorted String Table), key'e göre sıralı ve değiştirilemez bir
dosyadır. RocksDB'nin varsayılan "block-based table" formatında kabaca:

- **Data block'ları**: Sıralı key-value çiftleri, varsayılan 4 KB civarında
  bloklar halinde; her blok ayrı sıkıştırılır.
- **Index block**: Her data block'un son key'i ve dosyadaki offset'i. Arama,
  index'te binary search ile doğru bloğu bulur.
- **Filter block**: Bloom filter.
- **Footer**: Index ve filter bloklarının yeri.

Dosya immutable olduğu için concurrency kolaydır (okuyucular kilitsiz okur),
sıkıştırma etkilidir ve backup için dosyaları kopyalamak yeterlidir.

### Toy LSM: memtable, flush, get

Aşağıdaki kod fikri göstermek için yazıldı: memtable bir `Map`, SSTable'lar
bellekte sıralı diziler. Gerçek motorda SSTable'lar diskte dosyadır ve WAL
vardır; burada sadece veri akışına odaklanıyoruz. `BloomFilter` sınıfı bir
sonraki bölümde.

```ts
import { BloomFilter } from "./bloom-filter.js";

type Value = string | null; // null = tombstone
type Entry = readonly [key: string, value: Value];

interface SSTable {
  readonly entries: readonly Entry[]; // sorted by key, immutable
  readonly bloom: BloomFilter;
  readonly minKey: string;
  readonly maxKey: string;
}

export class ToyLsm {
  private memtable = new Map<string, Value>();
  private memBytes = 0;
  private sstables: SSTable[] = []; // newest first

  constructor(private readonly flushAtBytes = 4 * 1024 * 1024) {}

  put(key: string, value: string): void {
    this.write(key, value);
  }

  delete(key: string): void {
    this.write(key, null); // a delete is just another write
  }

  get(key: string): string | undefined {
    if (this.memtable.has(key)) {
      return this.memtable.get(key) ?? undefined;
    }
    for (const table of this.sstables) {
      if (key < table.minKey || key > table.maxKey) continue;
      if (!table.bloom.mightContain(key)) continue;
      const found = findInTable(table.entries, key);
      if (found !== undefined) return found ?? undefined;
    }
    return undefined;
  }

  private write(key: string, value: Value): void {
    this.memtable.set(key, value);
    this.memBytes += key.length + (value?.length ?? 0);
    if (this.memBytes >= this.flushAtBytes) this.flush();
  }

  // Sort once and write sequentially: the core LSM trick.
  private flush(): void {
    if (this.memtable.size === 0) return;
    const entries = [...this.memtable.entries()].sort(byKey);
    this.sstables.unshift(buildTable(entries));
    this.memtable = new Map();
    this.memBytes = 0;
  }
}

function byKey(a: Entry, b: Entry): number {
  return a[0] < b[0] ? -1 : a[0] > b[0] ? 1 : 0;
}

function buildTable(entries: Entry[]): SSTable {
  const bloom = new BloomFilter(entries.length);
  for (const [key] of entries) bloom.add(key);
  const first = entries[0];
  const last = entries[entries.length - 1];
  if (first === undefined || last === undefined) {
    throw new Error("empty sstable");
  }
  return { entries, bloom, minKey: first[0], maxKey: last[0] };
}

// Returns undefined when absent, null for a tombstone.
function findInTable(
  entries: readonly Entry[],
  key: string,
): Value | undefined {
  let lo = 0;
  let hi = entries.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >>> 1;
    const entry = entries[mid];
    if (entry === undefined) break;
    if (entry[0] === key) return entry[1];
    if (entry[0] < key) lo = mid + 1;
    else hi = mid - 1;
  }
  return undefined;
}
```

Bu toy versiyonda dosya sayısı sınırsız büyür ve her `get` hepsine bakabilir.
Compaction'ın neden şart olduğu buradan görülüyor. En basit compaction, tüm
tabloları birleştirip her key'in en yeni versiyonunu tutmaktır. Tombstone'lar
sadece **en alttaki** birleşimde atılabilir; daha eski bir dosyada aynı key'in
eski bir değeri kaldıysa tombstone onu gizlemeye devam etmelidir.

```ts
// Full compaction: newest version wins, tombstones are dropped
// because no older table remains that they need to shadow.
export function compactAll(tablesNewestFirst: SSTable[]): SSTable | null {
  const merged = new Map<string, Value>();
  for (const table of tablesNewestFirst) {
    for (const [key, value] of table.entries) {
      if (!merged.has(key)) merged.set(key, value);
    }
  }
  const live = [...merged.entries()]
    .filter((entry): entry is [string, string] => entry[1] !== null)
    .sort(byKey);
  return live.length > 0 ? buildTable(live) : null;
}
```

Gerçek motorlar burada `Map` yerine dosyalar üzerinde **k-way merge** yapar:
her dosya zaten sıralı olduğundan bir min-heap ile tüm dosyalar tek geçişte,
sıralı okunup sıralı yazılır. Bellek kullanımı dosya boyutundan bağımsızdır.

### Compaction: size-tiered ve leveled

Compaction stratejisi, LSM'in üç amplification arasındaki dengesini belirler.
İki ana aile var:

```mermaid
flowchart TB
  subgraph STCS["Size-tiered (tiered)"]
    direction TB
    T1["Tier 1: 4 küçük SSTable"] -- "benzer boyuttaki 4 dosya birleşir" --> T2["Tier 2: 4 orta SSTable"]
    T2 -- "4 orta dosya birleşir" --> T3["Tier 3: büyük SSTable"]
  end
  subgraph LCS["Leveled"]
    direction TB
    LL0["L0: flush edilen dosyalar<br/>key aralıkları çakışabilir"] -- "L1 ile çakışan dosyalarla birleşir" --> LL1["L1: hedef ~256 MB<br/>dosyalar çakışmaz"]
    LL1 -- "bir dosya + L2'de çakışan dosyalar" --> LL2["L2: L1'in ~10 katı"]
    LL2 --> LL3["L3: L2'nin ~10 katı<br/>verinin çoğu burada"]
  end
```

**Size-tiered compaction (STCS)**

- Benzer boyuttaki SSTable'lar belli sayıya ulaşınca (Cassandra'da varsayılan
  `min_threshold` 4) birleştirilip bir üst boyut sınıfına çıkar.
- Bir byte, yaşamı boyunca yaklaşık "tier sayısı" kadar yeniden yazılır. Write
  amplification düşüktür.
- Aynı key'in farklı versiyonları farklı tier'lardaki birçok dosyaya dağılır.
  Okuma birçok dosyaya bakabilir; read amplification yüksektir.
- Büyük bir birleştirme sırasında hem eski dosyalar hem yeni dosya diskte
  durur. En kötü durumda canlı veri kadar boş alan gerekir; space
  amplification 2 kata yaklaşabilir. Güncellenen key'lerin eski versiyonları da
  birleşene kadar yer kaplar.
- Apache Cassandra'da hiçbir strateji belirtilmezse varsayılan budur;
  ScyllaDB'de de varsayılan STCS'dir.

**Leveled compaction (LCS)**

- L1 ve sonrası seviyelerde her seviye, **key aralıkları çakışmayan**
  dosyalardan oluşur ve bir öncekinden belli bir kat büyüktür. RocksDB'de bu
  kat `max_bytes_for_level_multiplier`, varsayılanı 10.
- Bir seviye hedef boyutunu aşınca bir dosyası seçilir, bir alt seviyede key
  aralığı çakışan dosyalarla birleştirilir.
- Okuma: L0'daki dosyalar (aralıkları çakışabildiği için hepsi) + L1 ve
  sonrasında **seviye başına en fazla bir dosya**. Read amplification düşük.
- Space amplification düşük: verinin yaklaşık %90'ı son seviyededir ve eski
  versiyonlar kısa sürede temizlenir. RocksDB ekibi,
  `level_compaction_dynamic_level_bytes` ile teorik oranın yaklaşık 1,11'e
  indiğini yazıyor; bu seçenek RocksDB 8.4'ten beri varsayılan olarak açıktır.
- Bedel: bir L1 dosyası L2'ye inerken, L2'de çakışan yaklaşık 10 dosyayla
  birlikte yeniden yazılır. Seviye başına write amplification teoride fanout
  mertebesine çıkabilir; toplam write amplification size-tiered'den belirgin
  şekilde yüksektir.
- LevelDB ve RocksDB'nin varsayılan stilidir.

| | Size-tiered | Leveled |
|---|---|---|
| Write amplification | Düşük | Yüksek |
| Read amplification | Yüksek | Düşük |
| Space amplification | Yüksek (geçici olarak ~2 kat) | Düşük (~1,1 kat) |
| İyi olduğu yük | Yazma ağırlıklı, az okunan, nadiren güncellenen | Okuma ve güncelleme ağırlıklı, disk alanı değerli |

Ara çözümler de var. Zaman serisi için Cassandra'nın **TWCS**'i (Time Window)
SSTable'ları zaman penceresine göre gruplar ve TTL'i dolan pencereyi tek
seferde atar. Cassandra 5.0 ile gelen **UCS** (Unified Compaction Strategy)
tiered ile leveled arasında ayarlanabilir bir strateji sunar ve belgelerde çoğu
yük için önerilen strateji olarak geçer. RocksDB'nin "universal" stili de
tiered ailesindendir.

### Tombstone'lar

SSTable'lar değiştirilemez, dolayısıyla silme de bir yazmadır: key için bir
**tombstone** (silindi işareti) yazılır. Tombstone, compaction o key'in tüm
eski versiyonlarını içeren dosyalarla birleşene kadar diskte kalmak zorundadır.

Dağıtık sistemlerde tombstone daha da uzun yaşar. Cassandra'da bir replica
silmeyi kaçırmışsa ve tombstone erken atılırsa, repair sırasında eski değer
"dirilir" (zombie data). Bu yüzden tombstone'lar en az `gc_grace_seconds`
(varsayılan 864000 saniye = 10 gün) boyunca tutulur ve bu süre içinde repair
çalıştırılması gerekir.

Klasik tuzak: bir partition'da çok sayıda satırı silip sonra o partition'ı
range ile okumak. Okuma, canlı satırlara ulaşmak için binlerce tombstone'un
üzerinden geçer. Cassandra, bir sorguda taranan tombstone sayısı
`tombstone_warn_threshold` (varsayılan 1000) eşiğini aşınca uyarı loglar;
`tombstone_failure_threshold` (varsayılan 100000) aşılınca sorguyu iptal eder.
Kuyruk tablosu gibi "ekle, işle, sil" desenini Cassandra'da modellemek bu
yüzden kötü bir fikirdir.

### Bloom filter

**Bloom filter**, bir elemanın kümede olup olmadığını sabit ve küçük bellekle
cevaplayan olasılıksal bir yapıdır. Burton Bloom 1970'te tanımladı.

- `m` bitlik bir dizi ve `k` farklı hash fonksiyonu vardır.
- Ekleme: key'in `k` hash'i hesaplanır, karşılık gelen `k` bit 1 yapılır.
- Sorgu: `k` bitin hepsi 1 ise cevap "belki var", herhangi biri 0 ise
  "kesin yok".
- **False negative yoktur**, false positive vardır.

`n` key için optimum hash sayısı `k = (m/n) · ln 2`, false positive oranı
yaklaşık `(1 - e^(-k·n/m))^k`'dir. Key başına 10 bit ayrılırsa optimum `k` ≈ 7
ve false positive oranı ≈ %0,8 olur. RocksDB'de Bloom filter key başına bit
sayısıyla ayarlanır ve 10 bit yaygın bir tercihtir.

LSM'de etkisi: var olmayan bir key için her seviyede bir disk okuması yapmak
yerine, bellekteki filtreye bakılır ve dosyaların yaklaşık %99'u hiç
açılmadan atlanır. Filtre range sorgularına yardım etmez; bunun için RocksDB'de
prefix bloom filter gibi ayrı mekanizmalar vardır.

```ts
import { createHash } from "node:crypto";

export class BloomFilter {
  private readonly bits: Uint8Array;
  private readonly m: number; // number of bits
  private readonly k: number; // number of hash functions

  constructor(expectedKeys: number, bitsPerKey = 10) {
    this.m = Math.max(64, Math.ceil(expectedKeys * bitsPerKey));
    this.k = Math.max(1, Math.round(bitsPerKey * Math.LN2));
    this.bits = new Uint8Array(Math.ceil(this.m / 8));
  }

  add(key: string): void {
    for (const bit of this.positions(key)) {
      const byte = bit >>> 3;
      this.bits[byte] = (this.bits[byte] ?? 0) | (1 << (bit & 7));
    }
  }

  // false means "definitely absent"; true means "maybe present".
  mightContain(key: string): boolean {
    for (const bit of this.positions(key)) {
      const byte = this.bits[bit >>> 3] ?? 0;
      if ((byte & (1 << (bit & 7))) === 0) return false;
    }
    return true;
  }

  // Double hashing (Kirsch-Mitzenmacher): k positions from two hashes.
  private *positions(key: string): Generator<number> {
    const digest = createHash("sha256").update(key).digest();
    const h1 = digest.readUInt32LE(0);
    const h2 = (digest.readUInt32LE(4) | 1) >>> 0; // odd, unsigned
    for (let i = 0; i < this.k; i++) {
      yield (h1 + i * h2) % this.m;
    }
  }
}
```

Gerçek implementasyonlar SHA-256 yerine çok daha hızlı, kriptografik olmayan
hash'ler (xxHash, MurmurHash) ve cache satırına hizalanmış filtre bloğu
kullanır. Hesaplamanın mantığı aynıdır.

### Üretimde LSM

| Sistem | Motor / varsayılan compaction |
|---|---|
| RocksDB | Leveled (varsayılan), universal (tiered) ve FIFO seçenekleri |
| LevelDB | Leveled |
| Apache Cassandra | STCS varsayılan; LCS, TWCS, 5.0 ile UCS |
| ScyllaDB | STCS varsayılan; LCS, TWCS, ICS (incremental) |
| HBase | Kendi compaction'ı: minor/major compaction, varsayılan seçim algoritması tiered'e yakın (`ExploringCompactionPolicy`) |
| CockroachDB | Pebble (Go ile yazılmış, RocksDB'den esinlenen LSM) |
| TiKV (TiDB) | RocksDB |
| MySQL MyRocks | RocksDB tabanlı MySQL storage engine'i |
| Kafka Streams state store | RocksDB |

MongoDB'nin motoru WiredTiger'ın içinde bir LSM modu bulunur, ancak MongoDB bu
modu hiçbir zaman desteklenen bir seçenek olarak sunmadı. MongoDB collection'ları
ve index'leri B-tree ile saklanır.

---

## 5. ⚖️ B-Tree vs LSM: Trade-off

### Amplification karşılaştırması

| Eksen | B-tree (update-in-place) | LSM-tree |
|---|---|---|
| Nokta okuma | 1 ağaç yolu; üst seviyeler cache'te | Memtable + birden fazla dosya; bloom filter ile çoğu atlanır |
| Var olmayan key | 1 ağaç yolu | Her seviyede bloom filter kontrolü |
| Range scan | Leaf'ler sıralı ve bağlı, çok iyi | Her seviyeden sıralı iteratörlerin birleşimi; iyi ama daha fazla iş |
| Yazma yolu | Page'i bul (okuma gerekebilir), değiştir, WAL | WAL + memtable; okuma gerekmez |
| Write amplification | Küçük random güncellemelerde yüksek: 100 byte için page + WAL (+ checkpoint sonrası full page image) | Compaction yüzünden yüksek; ama yazmalar sıralı ve büyük bloklar halinde |
| Space amplification | Page'lerin boş kısımları, fragmentation | Strateji ve compaction gecikmesine bağlı |
| Sıkıştırma | Page bazında, sınırlı | Blok bazında ve immutable dosyalar, genellikle daha iyi |
| Gecikme kararlılığı | Görece öngörülebilir | Compaction arkada kalırsa yazmalar yavaşlatılır (write stall) |
| Silme | Satır/girdi kaldırılır | Tombstone, compaction'a kadar maliyet |

Burada iki inceliğe dikkat et:

1. "LSM yazmada hızlıdır" genellemesi, **yazma throughput'u** ve SSD
   ömrü açısından çoğu zaman doğrudur. Ama compaction sürekli disk bant
   genişliği ve CPU harcar. Compaction yazma hızına yetişemezse RocksDB ve
   Cassandra yazmaları yavaşlatır veya durdurur. Kapasite planı compaction'ı
   hesaba katmalı.
2. "B-tree okumada hızlıdır" da çoğu zaman doğru, ama working set RAM'e
   sığıyorsa iki yapının okuma farkı küçülür; fark disk erişiminde ortaya
   çıkar.

### Hangi yükte hangisi

```mermaid
flowchart TD
  A["Yük profili"] --> B{"Yazma oranı okumadan çok mu yüksek,<br/>veri append ağırlıklı mı?"}
  B -- "evet" --> C{"Zaman serisi, TTL ile silinen veri?"}
  C -- "evet" --> D["LSM + zaman pencereli compaction<br/>ör. Cassandra TWCS"]
  C -- "hayır" --> E["LSM<br/>RocksDB, Cassandra, ScyllaDB"]
  B -- "hayır" --> F{"Karmaşık sorgu, join,<br/>transaction, ikincil index ağırlıklı mı?"}
  F -- "evet" --> G["B-tree tabanlı RDBMS veya doküman DB<br/>PostgreSQL, MySQL, MongoDB"]
  F -- "hayır" --> H{"Gömülü KV, tek süreç?"}
  H -- "okuma ağırlıklı, snapshot önemli" --> I["Copy-on-write B-tree<br/>LMDB"]
  H -- "yazma ağırlıklı" --> J["Gömülü LSM<br/>RocksDB"]
```

Bu akış bir başlangıç noktasıdır. Gerçek seçimde operasyonel deneyim, ekip
bilgisi, managed servis seçenekleri ve sorgu modeli genellikle storage
yapısından daha belirleyicidir. Ayrıca sınır bulanık: CockroachDB ve TiDB, SQL
katmanının altında LSM kullanır.

---

## 6. 🕰️ MVCC: Multi-Version Concurrency Control

### Problem

Klasik kilitlemede (two-phase locking) okuyucu satırı okurken shared lock,
yazıcı exclusive lock alır. Uzun süren bir rapor sorgusu, okuduğu satırları
güncellemek isteyen yazıcıları bekletir; yazıcılar da okuyucuları bekletir.

MVCC'nin fikri: **yazma, satırın yeni bir versiyonunu oluşturur; eski versiyon
bir süre daha yaşar.** Her transaction, başladığı (veya sorgunun başladığı)
andaki tutarlı bir **snapshot**'ı görür. Böylece okuyucular yazıcıları,
yazıcılar okuyucuları bekletmez. İki yazıcının aynı satırı değiştirmesi ise
hâlâ kilit veya çakışma kontrolü gerektirir.

Tüm MVCC implementasyonları üç soruya farklı cevap verir:

1. Eski versiyonlar **nerede** duruyor?
2. Bir okuyucu hangi versiyonu göreceğine **nasıl** karar veriyor?
3. Artık kimsenin görmediği versiyonlar **kim tarafından ve ne zaman**
   temizleniyor?

### Ortak fikir: snapshot ve görünürlük

Her transaction'a artan bir ID verilir. Bir snapshot kabaca şu bilgiyi taşır:
"Şu ID'den küçük ve commit olmuş transaction'ları gör; snapshot alındığında
hâlâ çalışan transaction'ları ve sonra başlayanları görme." Her satır
versiyonu, onu oluşturan transaction'ın ID'sini taşır. Okuyucu her versiyon
için "bu versiyonu oluşturan transaction benim snapshot'ımda görünür mü?"
sorusunu sorar.

### PostgreSQL: heap'te tuple versiyonları

PostgreSQL eski versiyonları **tablonun kendisinde** tutar. Her tuple'ın
header'ında şunlar vardır:

- `xmin`: Bu versiyonu oluşturan transaction ID.
- `xmax`: Bu versiyonu silen veya güncelleyen transaction ID (yoksa 0).
- `ctid`: Bu versiyonun kendi adresi; güncellendiyse yeni versiyonun adresi.

`UPDATE` aslında "eski tuple'ın `xmax`'ını doldur, yeni bir tuple ekle"
demektir. `DELETE` sadece `xmax`'ı doldurur. Hiçbir şey yerinde silinmez.

```mermaid
flowchart LR
  subgraph HEAP["accounts heap"]
    direction LR
    V1["Tuple v1, ctid 0,1<br/>balance 100<br/>xmin 100, xmax 150"]
    V2["Tuple v2, ctid 0,4<br/>balance 80<br/>xmin 150, xmax 0"]
    V1 -- "t_ctid" --> V2
  end
  IDX["Index: id 7<br/>ctid 0,1 ve 0,4"] --> V1
  IDX --> V2
  S1["Snapshot A: tx 150 henüz görünmüyor"] -. "görür" .-> V1
  S2["Snapshot B: tx 150 commit olmuş görünüyor"] -. "görür" .-> V2
```

Görünürlük kuralı sadeleştirilmiş haliyle: bir tuple, snapshot için
`xmin`'i görünür (commit olmuş ve snapshot'tan önce) ve `xmax`'ı boş veya
görünmez ise görünürdür. Transaction'ların commit/abort durumu ayrı bir
yapıda (commit log, `pg_xact`) tutulur; sık sorgulanmasın diye sonuç tuple
header'ındaki hint bit'lere yazılır.

Bu tasarımın sonuçları:

- **Rollback ucuzdur**: Abort olan transaction'ın tuple'ları heap'te kalır ama
  `pg_xact`'ta abort olarak işaretlendiği için kimseye görünmez. Geri alınacak
  bir şey yoktur.
- **Update pahalıdır**: Her update yeni bir tuple yazar ve (HOT olmadıkça) o
  tablonun **bütün** index'lerine yeni girdi ekler, güncellenen kolon o
  index'te olmasa bile. Çok index'li, sık güncellenen tablolarda write
  amplification buradan gelir.
- **Ölü tuple'lar birikir**: Eski versiyonlar, kimse görmeyene kadar heap'te
  ve index'lerde yer kaplar.

### VACUUM, HOT ve transaction ID wraparound

**VACUUM**, artık hiçbir aktif snapshot'ın göremeyeceği ölü tuple'ları bulur,
index girdilerini temizler ve heap'teki yerlerini yeniden kullanılabilir yapar.

- Sıradan `VACUUM` alanı işletim sistemine geri vermez (sondaki tamamen boş
  page'ler hariç); tablo içinde yeniden kullanılabilir hale getirir. Kilidi
  hafiftir, okuma ve yazmayla birlikte çalışır.
- `VACUUM FULL` tabloyu yeniden yazar ve alanı geri verir ama `ACCESS
  EXCLUSIVE` kilit alır: tablo boyunca okuma da yazma da durur. Canlı sistemde
  bunun yerine `pg_repack` gibi araçlar kullanılır.
- **autovacuum** bu işi otomatik yapar. Bir tablo için ölü tuple sayısı
  `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × satır
  sayısı` (varsayılan 50 + %20) eşiğini aşınca tetiklenir. Büyük ve sık
  güncellenen tablolarda %20 çok geç kalabilir; tablo bazında
  `autovacuum_vacuum_scale_factor` düşürmek yaygın bir ayardır.
- VACUUM ayrıca **visibility map**'i günceller: bir page'deki tüm tuple'lar
  herkese görünürse page "all-visible" işaretlenir. Index-only scan'ler bu
  bilgiye dayanır (indexing bölümünde).

**HOT (Heap-Only Tuple) update**: Güncelleme hiçbir indexli kolonu
değiştirmiyorsa ve yeni versiyon aynı page'e sığıyorsa, PostgreSQL index'lere
dokunmaz. Index eski tuple'ı göstermeye devam eder, eski tuple da aynı page
içindeki yeni versiyona işaret eder. Fill factor'u düşürmek ve gereksiz
index'lerden kaçınmak HOT oranını artırır. `pg_stat_user_tables` içindeki
`n_tup_hot_upd` / `n_tup_upd` oranı bunu ölçer.

**Transaction ID wraparound**: PostgreSQL transaction ID'leri 32 bittir ve
dairesel karşılaştırılır; yaklaşık 2 milyar transaction sonra eski ID'ler
"gelecekte" görünmeye başlar. Bunu önlemek için VACUUM eski tuple'ları
**freeze** eder (her snapshot'a görünür olarak işaretler). Bir tablonun en eski
dondurulmamış ID'si `autovacuum_freeze_max_age` (varsayılan 200 milyon) yaşını
geçince, autovacuum kapalı olsa bile zorunlu bir anti-wraparound vacuum başlar.
Bu engellenirse (ör. saatlerce açık bir transaction yüzünden) PostgreSQL
sonunda veri kaybını önlemek için yeni transaction ID vermeyi reddeder. Bu,
yaşanmış ve uzun kesintilere yol açmış bir üretim senaryosudur; izlenmesi
gereken metrik `age(datfrozenxid)`'dir.

### InnoDB: undo log ile versiyon zinciri

InnoDB tersini yapar: **clustered index'te her zaman en yeni versiyon** durur,
eski versiyonlar **undo log**'da tutulur. Her satırda gizli kolonlar vardır:

- `DB_TRX_ID`: Satırı en son değiştiren transaction.
- `DB_ROLL_PTR`: Undo log'daki bir önceki versiyona pointer.

Bir okuyucu satıra geldiğinde **read view**'ına bakar. `DB_TRX_ID` görünür
değilse `DB_ROLL_PTR`'yi izler, undo kaydını uygulayarak eski versiyonu
bellekte yeniden oluşturur; görünür bir versiyona ulaşana kadar devam eder.

```mermaid
flowchart LR
  subgraph CI["Clustered index leaf"]
    R["id 7, balance 50<br/>DB_TRX_ID 210<br/>DB_ROLL_PTR"]
  end
  subgraph UNDO["Undo log"]
    U1["Önceki: balance 80<br/>trx 150"]
    U2["Önceki: balance 100<br/>trx 100"]
  end
  R -- "roll ptr" --> U1
  U1 -- "roll ptr" --> U2
  RV1["Read view: 210 görünmüyor,<br/>150 görünüyor"] -. "80'i yeniden kurar" .-> U1
```

Sonuçları:

- **Update yerinde yapılır**, secondary index'ler sadece kendi kolonları
  değişirse güncellenir. Satır taşınmadığı için diğer index'ler aynı PK'yi
  göstermeye devam eder.
- **Rollback pahalıdır**: Undo kayıtlarının geri uygulanması gerekir. Büyük
  bir transaction'ı iptal etmek, onu çalıştırmak kadar sürebilir.
- **Eski versiyonu okumak pahalıdır**: Uzun bir transaction, çok güncellenmiş
  bir satırı okurken uzun bir undo zincirini yürümek zorunda kalabilir.
- Temizliği **purge** thread'leri yapar: hiçbir read view'ın ihtiyaç duymadığı
  undo kayıtlarını siler ve delete işaretli satırları fiziksel olarak kaldırır.
  Henüz temizlenmemiş undo miktarı `SHOW ENGINE INNODB STATUS` çıktısındaki
  **History list length** ile izlenir. Bu sayının sürekli artması, purge'ün
  geride kaldığını veya uzun açık bir transaction olduğunu gösterir.

```mermaid
flowchart TB
  subgraph PGV["PostgreSQL"]
    direction TB
    PA["Eski versiyonlar heap'te"] --> PB["Okuyucu doğru tuple'ı seçer"]
    PB --> PC["VACUUM ölü tuple'ları<br/>tablo ve index'lerden temizler"]
    PC --> PD["Gecikirse: tablo ve index bloat,<br/>wraparound riski"]
  end
  subgraph INV["InnoDB"]
    direction TB
    IA["Eski versiyonlar undo log'da"] --> IB["Okuyucu zinciri geriye yürür"]
    IB --> IC["Purge thread'leri<br/>gereksiz undo'yu siler"]
    IC --> ID["Gecikirse: undo tablespace büyür,<br/>eski okumalar yavaşlar"]
  end
```

### WiredTiger: bellekte update zinciri ve history store

MongoDB'nin motoru WiredTiger üçüncü bir model kullanır:

- Diskteki page, son checkpoint'teki görüntüdür. Page belleğe okununca her key
  için bir **update listesi** tutulur; yeni değişiklikler bu listenin başına
  eklenir. Her update, transaction ID'si ve timestamp'i taşır.
- Okuyucu, kendi snapshot'ına uyan ilk update'i bulana kadar listeyi yürür.
- Page diske yazılırken (eviction veya checkpoint) en yeni değer page'e yazılır.
  Hâlâ birilerinin ihtiyaç duyabileceği eski versiyonlar MongoDB 4.4'ten beri
  ayrı bir tablo olan **history store**'a (`WiredTigerHS.wt`) taşınır.

Sonuç olarak WiredTiger'da uzun bir transaction veya snapshot okuması, **cache**
üzerinde baskı yaratır: eski versiyonlar bellekte veya history store'da
tutulmak zorundadır, eviction zorlaşır ve tüm yazmalar yavaşlayabilir. MongoDB
bu yüzden multi-document transaction'ları varsayılan olarak 60 saniyeyle sınırlar
(`transactionLifetimeLimitSeconds`). Snapshot read concern ile geçmişe dönük
okuma penceresini ise `minSnapshotHistoryWindowInSeconds` (varsayılan 300 sn)
belirler.

```mermaid
flowchart LR
  K["Key: order 42<br/>bellekteki page"] --> U3["Update: status shipped<br/>txn 930, en yeni"]
  U3 --> U2["Update: status paid<br/>txn 870"]
  U2 --> U1["Diskteki değer: status new<br/>son checkpoint"]
  U2 -. "eviction sırasında hâlâ gerekirse" .-> HS["History store<br/>WiredTigerHS.wt"]
```

### CockroachDB ve Spanner: timestamp'li key'ler

Dağıtık SQL veritabanlarında versiyonlar doğrudan key'in parçasıdır: storage
katmanında kayıt `(key, timestamp) → value` biçimindedir. Okuma, "bu
timestamp'ten önceki en yeni versiyonu" bulur. Eski versiyonlar, bir GC
penceresi geçtikten sonra temizlenir (CockroachDB'de `gc.ttlseconds`).

Timestamp'lerin nereden geldiği farklıdır:

- **CockroachDB** hybrid logical clock (HLC) kullanır: fiziksel saat ile
  mantıksal sayacın birleşimi. Saat sapması için bir üst sınır varsayar.
- **Google Spanner** TrueTime API'sini kullanır: GPS ve atom saatleriyle
  sınırlandırılmış bir belirsizlik aralığı verir ve commit'te bu aralık kadar
  bekler (commit wait).

### Uzun transaction'lar neden her motorda zararlı

Üç motorun ortak noktası: temizlik, **en eski aktif snapshot**'tan daha yeni
olan versiyonlara dokunamaz. Saatlerce açık kalan tek bir transaction
(unutulmuş bir `BEGIN`, connection'ı açık bırakan bir batch işi, `idle in
transaction` durumundaki bir oturum) şuna yol açar:

| Motor | Etki |
|---|---|
| PostgreSQL | VACUUM ölü tuple'ları temizleyemez: tablo ve index'ler şişer, sorgular yavaşlar, en kötü durumda wraparound koruması devreye girer |
| InnoDB | Purge ilerleyemez: history list length büyür, undo büyür, eski versiyon okumaları yavaşlar |
| WiredTiger | Cache'te ve history store'da eski versiyon birikir, eviction baskısı tüm yazmaları yavaşlatır |

Korunma yolları:

- PostgreSQL'de `idle_in_transaction_session_timeout` (9.6+) ve
  `transaction_timeout` (17+) ile süre sınırı koy; `statement_timeout` ile tek
  sorguyu sınırla.
- `pg_stat_activity` içinde `state = 'idle in transaction'` ve eski
  `xact_start` değerli oturumlara alarm kur. Eşik iş yüküne göre seçilir;
  OLTP sisteminde dakikalar bile uzundur.
- Uygulama kodunda transaction içinde ağ çağrısı (HTTP, kuyruk) yapma; dış
  çağrının timeout'u transaction'ın süresini belirler.

### Snapshot isolation ve write skew

MVCC'nin doğal sonucu olan **snapshot isolation** (SI), dirty read,
non-repeatable read ve lost update'i önler. Ama **serializable değildir**.
Klasik anomali **write skew**: iki transaction aynı snapshot'tan okur, farklı
satırlara yazar ve birlikte bir kuralı bozar.

```mermaid
sequenceDiagram
  participant A as Tx A (Ayşe)
  participant DB as DB
  participant B as Tx B (Burak)
  Note over DB: Kural: en az 1 doktor nöbette olmalı
  A->>DB: SELECT count(*) FROM oncall WHERE on_duty
  DB-->>A: 2
  B->>DB: SELECT count(*) FROM oncall WHERE on_duty
  DB-->>B: 2
  A->>DB: UPDATE oncall SET on_duty = false WHERE name = 'Ayşe'
  B->>DB: UPDATE oncall SET on_duty = false WHERE name = 'Burak'
  A->>DB: COMMIT
  B->>DB: COMMIT
  Note over DB: İki update farklı satırlarda, çakışma yok.<br/>Sonuç: nöbette 0 doktor
```

Çözümler:

- PostgreSQL'de `SERIALIZABLE` seviyesi (9.1'den beri) **Serializable Snapshot
  Isolation (SSI)** kullanır: okuma-yazma bağımlılıklarını izler, tehlikeli bir
  desen görünce transaction'lardan birini serialization failure
  (SQLSTATE `40001`) ile iptal eder. Uygulama bu hatada transaction'ı **baştan
  tekrar denemelidir**; retry sayısı sınırlı olmalı ve jitter'lı backoff
  kullanılmalı.
- Kuralı koruyan satırları açıkça kilitlemek: `SELECT ... FOR UPDATE`.
- Kuralı bir constraint'e çevirmek mümkünse onu tercih etmek.

### Varsayılan isolation seviyeleri

| Motor | Varsayılan | Not |
|---|---|---|
| PostgreSQL | READ COMMITTED | Her statement yeni snapshot alır. Read-modify-write desenlerinde lost update mümkündür |
| PostgreSQL REPEATABLE READ | | Aslında snapshot isolation; aynı satıra eşzamanlı güncellemede serialization failure verir |
| MySQL InnoDB | REPEATABLE READ | Düz `SELECT` snapshot'tan okur, ama `SELECT ... FOR UPDATE` ve `UPDATE` en son commit edilmiş veriyi görür ve gap/next-key lock alır. Standart RR'den farklı davranır |
| MongoDB (multi-document transaction) | Snapshot | Transaction içinde `readConcern: "snapshot"` semantiği; yazma çakışmasında `WriteConflict` ile transaction iptal edilir, sürücü belirli hatalarda otomatik retry yapar |

Lost update'in uygulama tarafında en basit çözümü, okuma-değiştirme-yazma
yerine atomik update kullanmaktır: `UPDATE ... SET stock = stock - 1 WHERE
stock > 0` veya MongoDB'de `$inc` ile filtreli `updateOne`. Bu sorgular
yarış koşulunu veritabanına devreder.

---

## 7. 💥 Checkpoint, Crash Recovery ve Backup

### Checkpoint

WAL sonsuza kadar büyüyemez ve crash'te tüm WAL'i baştan oynatmak çok uzun
sürer. **Checkpoint**, belli bir LSN'e kadar olan tüm değişikliklerin veri
dosyalarına yazıldığını garanti eden noktadır. Checkpoint tamamlanınca:

- Recovery bu noktadan başlayabilir.
- Bu noktadan önceki WAL artık crash recovery için gereksizdir (replication
  veya arşiv için tutuluyor olabilir).

Basit bir **sharp checkpoint** tüm yazmaları durdurup bütün dirty page'leri
yazar. Bu, saniyelerce donma demektir. Gerçek motorlar **fuzzy checkpoint**
kullanır: yazmalar devam ederken dirty page'ler arka planda yazılır; checkpoint
kaydı "şu LSN'den itibaren replay et" bilgisini taşır.

Ayar trade-off'u:

| Sık checkpoint | Seyrek checkpoint |
|---|---|
| Crash sonrası replay edilecek WAL az, recovery hızlı | Recovery uzun |
| Aynı page daha sık yazılır | Aynı page'e yapılan çok değişiklik tek yazmada birleşir |
| PostgreSQL'de checkpoint sonrası ilk değişiklik full page image yazdığı için WAL hacmi artar | WAL hacmi daha düşük |

PostgreSQL'de checkpoint, `checkpoint_timeout` (varsayılan 5 dk) veya
`max_wal_size` (varsayılan 1 GB) hangisi önce dolarsa tetiklenir. Yoğun yazan
sistemlerde bu değerleri büyütmek (ör. 15-30 dk, onlarca GB) yaygın bir ayardır;
loglarda "checkpoints are occurring too frequently" uyarısı, `max_wal_size`'ın
küçük kaldığını gösterir. InnoDB'de redo log kapasitesi
(`innodb_redo_log_capacity`, 8.0.30+) benzer rol oynar: redo dolmaya
yaklaştıkça InnoDB dirty page'leri daha agresif yazar. WiredTiger'da MongoDB
3.6'dan beri varsayılan olarak 60 saniyede bir checkpoint alınır.

### WAL ve checkpoint zaman çizelgesi

```mermaid
flowchart LR
  C1["Checkpoint 1 tamam<br/>redo başlangıcı: LSN 1000"] --> W1["WAL: tx 5, 6, 7<br/>LSN 1000-1800"]
  W1 --> C2["Checkpoint 2 başlar<br/>redo noktası: LSN 1800"]
  C2 --> W2["Yazmalar devam eder<br/>dirty page'ler arka planda yazılır<br/>LSN 1800-2600"]
  W2 --> C2E["Checkpoint 2 tamam<br/>LSN 1800 öncesi WAL geri dönüştürülebilir"]
  C2E --> W3["WAL: tx 8, 9<br/>LSN 2600-3100"]
  W3 --> X["CRASH"]
  X --> R["Recovery: son tamamlanan checkpoint'in<br/>redo noktasından, LSN 1800'den replay"]
```

Fuzzy checkpoint'te redo, checkpoint'in **başladığı** andaki noktadan yapılır;
çünkü checkpoint sürerken gelen değişikliklerin page'leri yazılmış da olabilir,
yazılmamış da.

### ARIES: analysis, redo, undo

Modern recovery tasarımlarının çoğu, Mohan ve arkadaşlarının IBM'de geliştirip
1992'de ACM TODS'ta yayımladığı **ARIES** (Algorithms for Recovery and
Isolation Exploiting Semantics) üzerine kuruludur. Temel ilkeleri:

1. **Write-ahead logging**: Page diske yazılmadan önce o page'in LSN'ine kadar
   olan log kalıcı olmalı.
2. **Repeating history**: Redo sırasında commit olmamış transaction'lar dahil
   **her şeyi** crash anındaki duruma getir; sonra kaybedenleri geri al.
3. **Undo'yu da logla**: Geri alma işlemleri de log'a yazılır (Compensation
   Log Record, CLR). Recovery sırasında tekrar crash olursa aynı geri alma iki
   kez yapılmaz.

```mermaid
sequenceDiagram
  participant R as Recovery
  participant L as Log
  participant P as Page'ler
  R->>L: 1. Analysis: son checkpoint kaydını oku
  L-->>R: Dirty page tablosu, aktif transaction tablosu
  R->>L: Log'u sona kadar tara
  Note over R: Hangi page'ler dirty olabilir?<br/>Crash anında hangi tx'ler açıktı?
  R->>P: 2. Redo: en küçük recLSN'den itibaren her kaydı uygula
  Note over P: Page LSN >= kayıt LSN ise atla<br/>(değişiklik zaten page'de)
  R->>P: 3. Undo: commit olmamış tx'lerin değişikliklerini geri al
  R->>L: Her geri alma için CLR yaz
  Note over R,P: Veritabanı tutarlı, bağlantı kabul edilebilir
```

Redo adımındaki "page LSN'i kayıt LSN'inden büyük veya eşitse atla" kuralı,
slotted page bölümündeki page header LSN'inin neden var olduğunu açıklar:
replay **idempotent** olur.

### Motorlar recovery'yi nasıl yapıyor

| Motor | Recovery |
|---|---|
| PostgreSQL | Redo-only. Son checkpoint'in redo noktasından WAL'i oynatır. Undo aşaması yoktur: commit olmamış transaction'ların tuple'ları heap'te kalır ama `pg_xact`'ta commit görünmediği için görünmez; VACUUM daha sonra temizler |
| InnoDB | Redo log'u uygular (doublewrite ile torn page'leri onardıktan sonra), sonra commit olmamış transaction'ları undo log ile geri alır. Rollback arka planda sürebilir; büyük bir transaction yarıda kaldıysa uzun sürebilir |
| WiredTiger | Son checkpoint tutarlı bir snapshot'tır; açılışta o checkpoint yüklenir ve sonrasındaki journal kayıtları oynatılır |
| RocksDB / Cassandra | SSTable'lar immutable ve zaten kalıcıdır; açılışta WAL/commit log oynatılarak memtable yeniden kurulur |

### Backup türleri ve PITR

| Tür | Nasıl | Ne zaman |
|---|---|---|
| **Logical** | `pg_dump`, `mysqldump`, `mongodump`: veriyi SQL/BSON olarak dışarı alır | Küçük-orta veri, sürüm atlama, tek tablo taşıma. Büyük veride geri yükleme çok yavaş |
| **Physical** | `pg_basebackup`, Percona XtraBackup, dosya sistemi/EBS snapshot | Büyük veri, hızlı geri yükleme. Aynı ana sürüm gerekir |
| **Sürekli WAL arşivi** | Base backup + arşivlenen WAL dosyaları | Point-in-time recovery |

**PITR** (Point-in-Time Recovery): Bir base backup geri yüklenir, ardından
arşivlenmiş WAL istenen zamana (ör. yanlışlıkla `DELETE` çalıştırılmadan bir
saniye öncesine) kadar oynatılır. PostgreSQL'de `archive_mode = on` ve
`archive_command` veya `archive_library` ile kurulur; pratikte pgBackRest,
WAL-G gibi araçlar ya da managed servislerin kendi PITR özelliği kullanılır.
MongoDB'de oplog tabanlı benzer bir mekanizma Atlas'ın "continuous cloud
backup" özelliğiyle sunulur.

Backup'ın değeri restore edilebilmesindedir. Restore düzenli olarak, otomatik
ve süresi ölçülerek test edilmezse elinde backup olduğunu bilemezsin.
[Postmortem Arşivi'ndeki GitLab 2017 olayı](postmortem-arsivi.md#2-gitlab-2017--production-veritabanı-silindi)
bunun en çok anılan örneği: GitLab'in postmortem'ine göre kullandıkları beş
backup/replication tekniğinin hiçbiri güvenilir şekilde çalışmıyordu.

### Uygulama tarafında crash-safe dosya yazma

Veritabanlarının kullandığı "önce geçici yere yaz, `fsync`, sonra atomik
olarak yerine koy" deseni, uygulama kodunda da lazım olur: config dosyası,
checkpoint dosyası, yerel state. POSIX'te `rename` atomiktir; ama yeni ismin
**dizin girdisi** de kalıcı olmalıdır. Dizini `fsync` etmezsen crash sonrası
eski dosyayı görebilirsin. Dosyanın içeriğini `fsync` etmeden rename edersen,
bazı dosya sistemlerinde yeni isimle boş veya yarım bir dosya görebilirsin.

```ts
import { open, rename, rm } from "node:fs/promises";
import { basename, dirname, join } from "node:path";

// POSIX only: opening a directory for fsync is not supported on Windows.
export async function writeFileDurable(
  path: string,
  data: string,
): Promise<void> {
  const dir = dirname(path);
  const tmp = join(dir, `.${basename(path)}.${process.pid}.tmp`);
  try {
    const file = await open(tmp, "w");
    try {
      await file.writeFile(data);
      await file.sync(); // contents are durable before the rename
    } finally {
      await file.close();
    }
    await rename(tmp, path); // atomic replace
  } catch (err) {
    await rm(tmp, { force: true });
    throw err;
  }
  const dirHandle = await open(dir, "r");
  try {
    await dirHandle.sync(); // makes the new directory entry durable
  } finally {
    await dirHandle.close();
  }
}
```

---

## 8. 🔎 Indexing Stratejileri

### Index'in bedeli: her index bir yazma daha

Index, okuma için verinin ikinci (üçüncü, dördüncü...) bir sıralı kopyasıdır.
Her `INSERT` ve her `DELETE` tüm index'leri, her `UPDATE` ise motorun modeline
göre bazı veya tüm index'leri günceller:

- PostgreSQL: HOT olmayan her update, tablonun **tüm** index'lerine yeni girdi
  ekler.
- InnoDB ve WiredTiger: Satır yerinde güncellenir; sadece değişen kolonları
  içeren secondary index'ler güncellenir.

Her index girdisi ayrıca WAL'e yazılır, buffer pool'da yer kaplar, backup'ı
büyütür ve replication trafiğini artırır. Bu yüzden "her sorguya bir index"
yaklaşımı yazma yolunu yavaşlatır. Hedef, sorgu desenlerini az sayıda iyi
tasarlanmış composite index ile karşılamaktır.

> Uber'in 2016'da yayımladığı "Why Uber Engineering Switched from Postgres to
> MySQL" yazısı, gerekçelerinden biri olarak PostgreSQL'in update başına tüm
> index'leri güncellemesinden doğan write amplification'ı gösterdi. Yazıdaki
> bazı noktalar PostgreSQL topluluğu tarafından tartışıldı (ör. HOT
> update'lerin etkisi); ama motorların update modelinin index maliyetine
> etkisini anlamak için iyi bir örnek.

### B-tree index

Varsayılan index türü. Desteklediği işlemler: eşitlik, aralık (`<`, `>`,
`BETWEEN`), prefix eşleşmesi (`LIKE 'abc%'`, collation izin veriyorsa), sıralı
çıktı (`ORDER BY` için ayrı sort yapmamak), `MIN`/`MAX`.

**Selectivity** önemlidir: index, sorgunun tablodaki satırların küçük bir
kısmını seçtiği durumda işe yarar. Bir sorgu satırların büyük bir yüzdesini
dönüyorsa, index'ten tek tek random erişim yapmak, tabloyu sıralı taramaktan
pahalı olabilir; planner bu durumda index'i kullanmaz. Tek başına `boolean`
veya birkaç değerli bir kolona index genellikle bu yüzden işe yaramaz. Ama
değer dağılımı çok dengesizse (ör. satırların %1'i `status = 'pending'`) o
nadir değeri arayan sorgular için partial index çok etkilidir.

### Hash index

Sadece eşitlik aramasını destekler; sıralama ve aralık sorgusu yapamaz.

- PostgreSQL hash index'leri 10. sürüme kadar WAL'e yazılmıyordu, yani crash
  sonrası güvenli değildi ve replication'a gitmiyordu. PostgreSQL 10'dan beri
  WAL'e yazılır ve kullanılabilir. Çok uzun key'lerde (hash index sadece 4
  byte'lık hash'i saklar) B-tree'den küçük olabilir; çoğu durumda B-tree yine
  de iyi bir varsayılandır.
- InnoDB disk tabanlı hash index desteklemez; `USING HASH` yazsan da B-tree
  oluşturulur. InnoDB'nin "adaptive hash index"i, sık erişilen B-tree page'leri
  için bellekte otomatik kurulan bir hızlandırıcıdır.
- MongoDB hashed index'leri esas olarak hashed sharding için kullanılır.

### GIN, GiST, BRIN ve diğerleri

PostgreSQL index altyapısı genişletilebilir. B-tree dışındaki türler, B-tree'nin
çözemediği sorgu tipleri içindir:

| Tür | Yapı | Tipik kullanım |
|---|---|---|
| **GIN** (Generalized Inverted Index) | Her eleman (kelime, array elemanı, JSON key) için onu içeren satırların listesi | `jsonb` içinde arama (`@>`), array içerme, full-text search (`tsvector`), `pg_trgm` ile `LIKE '%abc%'` |
| **GiST** (Generalized Search Tree) | Dengeli ağaç, çakışabilen "bounding" bölgeler | Geometrik/coğrafi veri (PostGIS), range type'lar, exclusion constraint'ler, en yakın komşu (`ORDER BY geom <-> point`) |
| **SP-GiST** | Space-partitioned ağaç (quad-tree, k-d tree, radix tree) | Dengesiz dağılımlı veri, IP adresleri, telefon prefix'leri |
| **BRIN** (Block Range Index) | Her blok aralığı için min/max özeti; çok küçük | Fiziksel sırayla korelasyonlu çok büyük tablolar: append-only log, zaman damgası |

GIN okuma için çok hızlıdır ama güncellenmesi pahalıdır; PostgreSQL yeni
girdileri önce bir "pending list"e yazıp toplu halde index'e ekler
(`fastupdate`). Yazma yoğun tablolarda GIN index sayısına dikkat et.

MongoDB tarafında benzer ihtiyaçlar için multikey index (array alanları),
text index, `2dsphere` (coğrafi) ve wildcard index var; Atlas Search ise
Lucene tabanlı ayrı bir arama altyapısıdır.

### Bitmap index ve bitmap scan

İki farklı şeyi karıştırmamak gerekir:

- **Bitmap index** (Oracle, bazı veri ambarları): Kolonun her değeri için,
  satır başına bir bit taşıyan bitmap'ler. Düşük kardinaliteli kolonlarda çok
  kompakttır, AND/OR ile birleştirmesi ucuzdur. Satır bazında güncelleme
  pahalıdır, bu yüzden OLTP değil analitik yükler için uygundur.
- **Bitmap scan** (PostgreSQL): Kalıcı bir index türü değil, bir **erişim
  yöntemi**. Planner bir veya birden fazla B-tree index'ten eşleşen satırların
  page'lerini bellekte bir bitmap'e toplar, bitmap'leri AND/OR ile birleştirir
  ve heap'i page sırasıyla okur. Böylece random I/O sıralıya yaklaşır.
  `EXPLAIN` çıktısında `Bitmap Index Scan` + `Bitmap Heap Scan` olarak görünür.

### Composite index ve kolon sırası

Composite (çok kolonlu) index, kolonları **soldan sağa** sıralı tutar:
`(user_id, created_at)` index'i önce `user_id`'ye, aynı `user_id` içinde
`created_at`'e göre sıralıdır. Telefon rehberini düşün: "soyad, ad" sırasıyla
dizilmiş bir rehberde soyadı bilinen birini bulmak kolaydır, sadece adı
bilinen birini bulmak için tüm rehberi taramak gerekir.

```sql
CREATE INDEX orders_user_created_idx
  ON orders (user_id, created_at DESC);
```

| Sorgu | Index kullanımı |
|---|---|
| `WHERE user_id = $1` | Evet, ilk kolon |
| `WHERE user_id = $1 AND created_at > $2` | Evet, ikisi de |
| `WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20` | Evet; sıralama da index'ten gelir, ayrı sort yok |
| `WHERE created_at > $1` | Genellikle hayır. PostgreSQL 18 ile gelen **skip scan** ve MySQL 8.0.13'ten beri var olan skip scan, ilk kolonun farklı değer sayısı azsa bu durumda da index'i kullanabilir; yine de doğru index yerine geçmez |

Kural kısaca şu: index, **soldan itibaren ardışık** kolonlar için verimli
kullanılır. İlk kolonda aralık (range) koşulu varsa, ondan sonraki kolonlar
artık sıralı değildir; sadece filtre olarak kullanılabilirler.

### ESR kuralı: Equality, Sort, Range

MongoDB belgeleri composite index kolon sırası için **ESR guideline**'ı önerir.
Aynı mantık PostgreSQL ve MySQL B-tree index'lerinde de geçerlidir:

1. **Equality**: Eşitlik koşulu olan alanlar önce. Her eşitlik, taranacak
   aralığı daraltır ve sonraki alanların sıralı kalmasını sağlar.
2. **Sort**: Sonra sıralama alanları. Eşitlikten sonra gelen kısım zaten sıralı
   olduğundan sonuçlar index sırasıyla okunur ve bellekte sort gerekmez.
3. **Range**: En son aralık koşulları (`$gt`, `$lt`, `$gte`, `BETWEEN`).
   Range sort'tan önce gelirse, range'in her değeri için sort alanı ayrı ayrı
   sıralı olur; toplam sonuç sıralı olmaz ve bellekte sort gerekir.

Örnek sorgu: açık siparişleri, son 30 günde oluşturulanlar arasından, tutara
göre azalan sırada getir.

```js
db.orders.find(
  { status: "open", createdAt: { $gte: since } },
).sort({ total: -1 }).limit(50)
```

```mermaid
flowchart LR
  subgraph GOOD["ESR: status, total, createdAt"]
    direction TB
    G1["E: status = open<br/>aralık daralır"] --> G2["S: total azalan<br/>index zaten bu sırada"]
    G2 --> G3["R: createdAt >= since<br/>index içinde filtre"]
    G3 --> G4["Sonuç: IXSCAN, bellekte SORT yok,<br/>limit 50'de durur"]
  end
  subgraph BAD["ERS: status, createdAt, total"]
    direction TB
    B1["E: status = open"] --> B2["R: createdAt aralığı<br/>index createdAt'e göre sıralı"]
    B2 --> B3["total sırası bozuldu"]
    B3 --> B4["Sonuç: aralıktaki tüm girdiler okunur,<br/>bellekte SORT"]
  end
```

| Index | Taranan key | Bellekte sort | Değerlendirme |
|---|---|---|---|
| `{ status: 1, total: -1, createdAt: 1 }` | 50'den biraz fazla (createdAt filtresine uymayanlar atlanır) | Yok | ESR, iyi |
| `{ status: 1, createdAt: 1, total: -1 }` | Son 30 gündeki tüm açık siparişler | Var | Range'den sonra sort, kötü |
| `{ createdAt: 1, status: 1 }` | Son 30 gündeki tüm siparişler | Var | Range önde, en kötü |

İncelikler:

- ESR bir başlangıç kuralıdır. Range koşulu çok seçiciyse (ör. son 5 dakika)
  range'i sort'tan önce koymak daha az key taratabilir; bellekte sıralanan
  sonuç zaten küçüktür. Karar `explain` ile verilir.
- Eşitlik alanları kendi aralarında hangi sırada olursa olsun aynı aralığı
  tarar. Sıralarını, index'in **prefix**'inin başka sorgulara da hizmet
  etmesine göre seç: `{ tenantId, status, ... }` index'i sadece `tenantId`
  ile yapılan sorgulara da yarar.
- MongoDB'de az sayıda değerli `$in` bazen eşitlik gibi davranabilir (her değer
  için ayrı tarama + birleştirerek sıralama, `SORT_MERGE`); çok değerli `$in`
  ise sort açısından range gibidir.
- Sort yönü: Tek alanlı sıralamada index yönü önemli değildir (ağaç iki yönde
  de yürünebilir). Çok alanlı sıralamada yönlerin index'teki yönlerle aynı veya
  tamamen ters olması gerekir: `{ a: 1, b: -1 }` index'i `sort({ a: 1, b: -1 })`
  ve `sort({ a: -1, b: 1 })`'i karşılar, `sort({ a: 1, b: 1 })`'i karşılamaz.

### Covering index ve index-only scan

Sorgunun ihtiyaç duyduğu tüm kolonlar index'te varsa, motor tabloya hiç
gitmeden cevap verebilir. Buna **covering index**, plandaki adımına
**index-only scan** (MongoDB'de **covered query**) denir.

-- PostgreSQL 11+: INCLUDE kolonları sadece leaf'te taşınır
-- PostgreSQL 11+: status ve total sıralamaya katılmaz, sadece leaf'te taşınır
CREATE INDEX orders_user_cover_idx
  ON orders (user_id) INCLUDE (status, total);

SELECT status, total FROM orders WHERE user_id = $1;
```

Motor bazında incelikler:

- **PostgreSQL**: Index tuple'ları görünürlük bilgisi (xmin/xmax) taşımaz.
  Index-only scan, page'in **visibility map**'te all-visible işaretli olduğu
  durumda heap'e gitmeden cevap verebilir; değilse yine heap'e bakmak
  zorundadır. `EXPLAIN ANALYZE` çıktısındaki `Heap Fetches` sayısı bunu
  gösterir. VACUUM'un geride kaldığı, sık güncellenen tablolarda index-only
  scan'in faydası azalır.
- **InnoDB**: Secondary index leaf'leri zaten PK'yi taşır. `(email)`
  index'iyle `SELECT id FROM users WHERE email = ?` sorgusu clustered index'e
  gitmeden cevaplanır. `EXPLAIN` çıktısında `Extra: Using index` görünür.
- **MongoDB**: Sorgu filtresindeki ve projection'daki tüm alanlar index'te
  olmalı ve `_id` index'te değilse projection'da `_id: 0` ile dışlanmalı.
  Array alanı içeren multikey index'ler genellikle sorguyu cover edemez.
  `explain` çıktısında `FETCH` aşaması yoksa ve `totalDocsExamined: 0` ise
  sorgu covered'dır.

### Partial ve expression index

**Partial index**, sadece koşulu sağlayan satırları index'ler. Küçüktür, yazma
maliyeti düşüktür, nadir değerleri arayan sorgular için çok etkilidir.

```sql
CREATE INDEX orders_open_user_idx
  ON orders (user_id) WHERE status = 'open';
```

Sorgunun planner tarafından bu index ile eşleşmesi için `WHERE` koşulunun
index koşulunu mantıksal olarak içermesi gerekir (`status = 'open'` sorguda da
olmalı). MongoDB'de karşılığı `partialFilterExpression`; ayrıca partial unique
index ile "sadece aktif kayıtlar arasında benzersiz" kuralı kurulabilir.

**Expression (function) index**, bir ifadenin sonucunu index'ler:

```sql
CREATE INDEX users_email_lower_idx ON users (lower(email));
-- Kullanılır:  WHERE lower(email) = lower($1)
-- Kullanılmaz: WHERE email = $1
```

Sorgudaki ifade, index ifadesiyle **birebir** aynı olmalı. Büyük/küçük harf
duyarsız e-posta araması gibi durumlarda, PostgreSQL'de `citext` tipi veya
nondeterministic collation, MongoDB'de collation'lı index alternatiflerdir.

### Explain plan okumak

Index tasarımı tahminle değil, plan okuyarak yapılır. Üç motorun aracı:

**PostgreSQL**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total FROM orders
WHERE user_id = 42 AND created_at > now() - interval '30 days'
ORDER BY created_at DESC
LIMIT 20;
```

`ANALYZE` sorguyu **gerçekten çalıştırır** (yazan sorgularda dikkat:
transaction içinde çalıştırıp `ROLLBACK` et). Bakılacaklar:

- Node türü: `Seq Scan` (tam tarama), `Index Scan`, `Index Only Scan`,
  `Bitmap Heap Scan`. Büyük tabloda beklenmedik `Seq Scan` ilk şüphelidir.
- `rows` tahmini ile gerçek `rows` arasındaki fark. Büyük fark, istatistiklerin
  eski olduğunu veya kolonlar arası korelasyonu planner'ın bilmediğini gösterir
  (`ANALYZE`, `CREATE STATISTICS`).
- `Sort` node'u ve `Sort Method: external merge Disk`: sıralama belleğe
  (`work_mem`) sığmadı, diske taştı.
- `Buffers: shared hit=... read=...`: `read` diskten (veya OS cache'ten) gelen
  page sayısıdır; `hit` buffer pool'dan.
- `Rows Removed by Filter`: index'in getirip sonra elenen satırlar; yüksekse
  index koşulu yeterince seçici değil.

**MySQL**: `EXPLAIN` (tahmini plan) ve 8.0.18'den beri `EXPLAIN ANALYZE`
(çalıştırıp gerçek süreleri gösterir). `type` kolonu (`ALL` tam tarama,
`range`, `ref`, `eq_ref`, `const`), `key` (seçilen index), `rows` ve `Extra`
(`Using index`, `Using filesort`, `Using temporary`) ilk bakılacak yerlerdir.

**MongoDB**: `explain("executionStats")` çıktısında:

| Alan / aşama | Anlamı | İyi durum |
|---|---|---|
| `COLLSCAN` | Collection taraması | Büyük collection'da olmamalı |
| `IXSCAN` | Index taraması | Beklenen index'le |
| `FETCH` | Index'ten sonra belgeyi okumak | Covered query'de yok |
| `SORT` | Bellekte sıralama | Yok; index sırası kullanılmalı |
| `totalKeysExamined` | Taranan index girdisi | `nReturned`'e yakın |
| `totalDocsExamined` | Okunan belge | `nReturned`'e yakın, covered'da 0 |
| `nReturned` | Dönen belge | |

```mermaid
flowchart TD
  E["explain executionStats"] --> A{"COLLSCAN var mı?"}
  A -- "evet" --> A1["Uygun index yok veya filtre<br/>index'in prefix'iyle eşleşmiyor"]
  A -- "hayır" --> B{"SORT aşaması var mı?"}
  B -- "evet" --> B1["Kolon sırası ESR'ye uymuyor<br/>veya sort yönü index ile uyumsuz"]
  B -- "hayır" --> C{"totalKeysExamined, nReturned'den<br/>çok mu büyük?"}
  C -- "evet" --> C1["Index seçici değil veya range önde<br/>kolon sırasını gözden geçir"]
  C -- "hayır" --> D{"totalDocsExamined, nReturned'den<br/>çok mu büyük?"}
  D -- "evet" --> D1["Filtrenin bir kısmı index'te değil<br/>alanı index'e eklemeyi düşün"]
  D -- "hayır" --> OK["Plan sağlıklı"]
```

### MongoDB explain: Node driver ile

Planı elle okumak yerine, kritik sorgular için küçük bir yardımcı yazıp
CI'daki integration test'lerde "bu sorgu `COLLSCAN` veya `SORT` yapmamalı"
diye doğrulamak, index regresyonlarını erken yakalar. Aşağıdaki kod MongoDB
Node.js driver'ı (`mongodb` paketi) ile yazıldı. Sorguya `maxTimeMS` verildi,
sadece gereken alanlar projection ile seçildi ve client'ın bağlantı timeout'ları
açıkça ayarlandı.

```ts
import { MongoClient, type Document } from "mongodb";

export interface PlanSummary {
  readonly stages: readonly string[];
  readonly keysExamined: number;
  readonly docsExamined: number;
  readonly returned: number;
  readonly millis: number;
}

export function createClient(uri: string): MongoClient {
  return new MongoClient(uri, {
    serverSelectionTimeoutMS: 5_000,
    connectTimeoutMS: 5_000,
    socketTimeoutMS: 10_000,
  });
}

export async function explainOpenOrders(
  client: MongoClient,
  since: Date,
): Promise<PlanSummary> {
  const plan = await client
    .db("shop")
    .collection("orders")
    .find(
      { status: "open", createdAt: { $gte: since } },
      {
        projection: { _id: 0, orderNo: 1, total: 1 },
        sort: { total: -1 },
        maxTimeMS: 2_000,
      },
    )
    .limit(50)
    .explain("executionStats");
  return summarize(plan);
}

function summarize(plan: Document): PlanSummary {
  const stats: Document = plan["executionStats"] ?? {};
  const winning: unknown = plan["queryPlanner"]?.["winningPlan"];
  const stages: string[] = [];
  collectStages(winning, stages);
  return {
    stages,
    keysExamined: Number(stats["totalKeysExamined"] ?? 0),
    docsExamined: Number(stats["totalDocsExamined"] ?? 0),
    returned: Number(stats["nReturned"] ?? 0),
    millis: Number(stats["executionTimeMillis"] ?? 0),
  };
}

// The plan is a tree; newer servers may nest it under "queryPlan".
function collectStages(node: unknown, out: string[]): void {
  if (node === null || typeof node !== "object") return;
  const record = node as Record<string, unknown>;
  const stage = record["stage"];
  if (typeof stage === "string") out.push(stage);
  for (const child of Object.values(record)) {
    if (Array.isArray(child)) {
      for (const item of child) collectStages(item, out);
    } else {
      collectStages(child, out);
    }
  }
}
```

Bir integration test'te kullanımı (testcontainers ile gerçek MongoDB'ye karşı;
index'ler production ile aynı tanımdan oluşturulmuş olmalı):

```ts
import { test } from "node:test";
import assert from "node:assert/strict";

test("open orders query uses the ESR index without SORT", async () => {
  const since = new Date(Date.now() - 30 * 24 * 3600 * 1000);
  const plan = await explainOpenOrders(client, since);
  assert.ok(plan.stages.includes("IXSCAN"));
  assert.ok(!plan.stages.includes("COLLSCAN"));
  assert.ok(!plan.stages.includes("SORT"));
});
```

### Index yönetimi: kod dışında, ama belgeli ve testli

Production index'lerini uygulama açılışında `createIndex` ile oluşturmak cazip
görünür ama riskleri var: büyük bir collection'da index build'i, deploy anında
beklenmedik yük ve süre demektir; birden fazla instance aynı anda build
başlatabilir; yanlış bir index tanımı geri alınması zor bir değişiklik olarak
production'a gider. Pek çok ekip bu yüzden şu düzeni benimser:

1. **Production index'leri kod dışında yönetilir**: Atlas UI veya Atlas
   API/Terraform, PostgreSQL'de ayrı, gözden geçirilen migration'lar
   (`CREATE INDEX CONCURRENTLY` ile). Index değişikliği bir code review
   konusudur, deploy'un yan etkisi değil.
2. **Repoda `docs/indexes.md`**: Her collection/tablo için index'in tanımı,
   hangi sorguyu karşıladığı, unique olup olmadığı ve ne zaman neden eklendiği.
   Index tanımının ve gerekçesinin tek doğru kaynağı burasıdır.
3. **Integration test'ler aynı index'leri oluşturur**: Testcontainers ile
   kalkan veritabanında, `docs/indexes.md` ile aynı tanımlar (tercihen ortak bir
   test helper'ından) oluşturulur. Böylece testler production'daki planlara
   yakın planlarla çalışır; yukarıdaki explain testi anlamlı olur ve unique
   index'e dayanan davranış (duplicate key hatası) test edilebilir.
4. **Eksik unique index'i işaretle**: "Bir kullanıcının aynı sipariş numarası
   ile iki kaydı olmamalı" gibi bir kural sadece uygulama kodunda kontrol
   ediliyorsa, eşzamanlı iki istek bu kontrolü atlatır. Kuralı garanti eden tek
   şey veritabanındaki unique index'tir.

Örnek `docs/indexes.md` satırları:

| Collection | Index | Unique | Karşıladığı sorgu |
|---|---|---|---|
| `orders` | `{ status: 1, total: -1, createdAt: 1 }` | Hayır | Açık siparişler, tutara göre, tarih filtresiyle |
| `orders` | `{ userId: 1, orderNo: 1 }` | Evet | Kullanıcı başına benzersiz sipariş no; idempotent sipariş oluşturma |
| `users` | `{ email: 1 }` (collation strength 2) | Evet | Büyük/küçük harf duyarsız login |

Test helper'ı bu tabloyla aynı tanımları kullanır:

```ts
import type { Db, IndexDescription } from "mongodb";

// Keep in sync with docs/indexes.md. Production indexes are managed
// in Atlas, so this runs only against test databases.
const INDEXES: Readonly<Record<string, IndexDescription[]>> = {
  orders: [
    { key: { status: 1, total: -1, createdAt: 1 } },
    { key: { userId: 1, orderNo: 1 }, unique: true },
  ],
  users: [
    {
      key: { email: 1 },
      unique: true,
      collation: { locale: "en", strength: 2 },
    },
  ],
};

export async function createTestIndexes(db: Db): Promise<void> {
  await Promise.all(
    Object.entries(INDEXES).map(([name, specs]) =>
      db.collection(name).createIndexes(specs),
    ),
  );
}
```

### Index anti-pattern'leri

| Anti-pattern | Neden kötü | Ne yapmalı |
|---|---|---|
| Her kolona ayrı tek kolonlu index | Yazma maliyeti katlanır; çok koşullu sorgularda planner yine tek index seçer | Sorgu desenlerine göre az sayıda composite index |
| Başka bir index'in prefix'i olan index | `(a)` index'i, `(a, b)` index'i varken çoğunlukla gereksizdir | Fazlalığı kaldır (sıralama veya boyut gerekçesi yoksa) |
| Range alanını composite index'in başına koymak | Sonraki alanlar sıralı olmaz | ESR |
| `LIKE '%foo'` için B-tree beklemek | Baştaki wildcard B-tree sırasını kullanamaz | PostgreSQL'de `pg_trgm` + GIN, ayrı arama motoru |
| Kolonu fonksiyona sokmak: `WHERE date(created_at) = ...` | Kolon üzerindeki index kullanılamaz | Aralığa çevir (`created_at >= ... AND created_at < ...`) veya expression index |
| Tip uyumsuzluğu: string kolonu sayıyla karşılaştırmak | MySQL'de örtük dönüşüm index'i devre dışı bırakabilir | Parametre tipini kolonla eşle |
| Kullanılmayan index'leri tutmak | Her yazmada bedel, sıfır fayda | PostgreSQL `pg_stat_user_indexes.idx_scan`, MongoDB `$indexStats`; replica'lardaki kullanım dahil kontrol edip kaldır |
| Production'da `CREATE INDEX` (concurrently olmadan) | PostgreSQL'de tabloya yazmayı build boyunca engelleyen kilit alır | `CREATE INDEX CONCURRENTLY`; başarısız olursa kalan `INVALID` index'i temizle |

---

## 9. 🧠 Buffer Pool, Page Cache ve Direct I/O

### Cache katmanları

```mermaid
flowchart LR
  APP["Uygulama"] --> BP["DB buffer pool / cache<br/>shared_buffers, InnoDB buffer pool,<br/>WiredTiger cache"]
  BP -- "miss" --> OS["OS page cache"]
  OS -- "miss" --> DISK["Disk"]
  BP -. "O_DIRECT ile bu katman atlanır" .-> DISK
```

Veritabanları işletim sisteminin page cache'ine ek olarak kendi cache'ini
tutar, çünkü motor neyin önemli olduğunu OS'ten daha iyi bilir: hangi page'in
index root'u olduğunu, hangi page'in dirty olup WAL kuralına göre ne zaman
yazılabileceğini, bir sequential scan'in cache'i silip süpürmemesi gerektiğini
(PostgreSQL büyük taramalarda küçük bir ring buffer kullanır).

### Motorların bellek ayarları

| Motor | Ayar | Belgelerdeki öneri / varsayılan | OS page cache ile ilişki |
|---|---|---|---|
| PostgreSQL | `shared_buffers` | Ayrılmış sunucuda başlangıç için RAM'in %25'i; %40'ın üstü nadiren fayda verir | Buffered I/O kullanır; kalan RAM OS cache olarak çalışır, veri iki katmanda da bulunabilir. `effective_cache_size` planner'a toplam cache'i söyler |
| MySQL InnoDB | `innodb_buffer_pool_size` | Ayrılmış sunucuda RAM'in büyük kısmı, belgelerde %80'e kadar | Linux'ta MySQL 8.4'ten beri `innodb_flush_method` varsayılanı `O_DIRECT` (destekleniyorsa); 8.0'da `fsync` idi |
| MongoDB WiredTiger | `storage.wiredTiger.engineConfig.cacheSizeGB` | Varsayılan: (RAM - 1 GB) × %50 veya 256 MB, hangisi büyükse | WiredTiger cache'teki veri sıkıştırılmamış, OS cache'teki dosya sıkıştırılmış haldedir; kalan RAM'i OS cache kullanır |

Container ortamında dikkat: bu varsayılanlar makinenin değil, container'ın
bellek limitine göre hesaplanmalı. Eski sürümler host RAM'ini görüp fazla
cache ayırabilir ve container OOM ile öldürülebilir. Ayarı açıkça vermek en
güvenlisidir.

### Direct I/O

`O_DIRECT`, okuma ve yazmaların page cache'i atlamasını sağlar.

- Artı: Veri hem buffer pool'da hem OS cache'te iki kez tutulmaz (double
  buffering yok); bellek öngörülebilir olur.
- Eksi: OS'in read-ahead'i ve cache'i devre dışı kalır. Buffer pool küçükse,
  OS cache'in önceden sağladığı "ikinci şans" kaybolur ve okumalar doğrudan
  diske gider. MySQL 8.4'teki varsayılan değişikliğinden sonra yapılan
  tartışmaların özü budur: `O_DIRECT` ile buffer pool'u doğru boyutlandırmak
  daha da önemli hale gelir.
- Durability için tek başına yetmez; yukarıda anlatıldığı gibi `fsync` veya
  `O_DSYNC` yine gerekir.

PostgreSQL uzun süre buffered I/O'ya dayandı. PostgreSQL 18, asenkron I/O
altyapısını (`io_method`) getirdi; direct I/O desteği ise henüz deneysel ve
geliştirme amaçlıdır.

### mmap neden çoğu zaman kötü fikir

Dosyayı `mmap` ile belleğe eşlemek, cache yönetimini tamamen işletim sistemine
bırakır: page fault olunca kernel page'i diskten getirir. Uygulaması kolay ve
ilk bakışta hızlıdır. LMDB bu yolu bilinçli olarak seçer; MongoDB'nin eski
MMAPv1 motoru da bunu kullanıyordu (4.2'de kaldırıldı).

Crotty, Leis ve Pavlo'nun CIDR 2022'de yayımladığı *"Are You Sure You Want to
Use MMAP in Your Database Management System?"* makalesi, genel amaçlı bir
DBMS'te mmap'in sorunlarını sıralar:

- **Transactional güvenlik**: Kernel dirty page'i istediği zaman diske
  yazabilir; motor "WAL kaydı kalıcı olmadan bu page diske gitmesin" kuralını
  uygulayamaz. Bunu aşmak için karmaşık yöntemler gerekir.
- **I/O stall'ları**: Page fault senkron ve öngörülemez; motor I/O'yu
  zamanlayamaz, asenkron yapamaz.
- **Hata yönetimi**: Disk hatası, okuma çağrısının dönüş değeri yerine
  `SIGBUS` sinyali olarak gelir.
- **Performans**: Çok çekirdekli makinelerde TLB shootdown ve page table
  kilitleri, yüksek bant genişlikli NVMe cihazlarda throughput'u sınırlar.

Makalenin vardığı sonuç, sıfırdan bir veritabanı yazılıyorsa kendi buffer
pool'unu yazmanın daha doğru olduğudur.

---

## 10. 🗜️ Compression ve Encoding

### Blok seviyesinde sıkıştırma

Satır tabanlı motorlar veriyi page veya blok halinde sıkıştırır.

| Motor | Varsayılan / seçenekler |
|---|---|
| MongoDB WiredTiger | Collection verisi için varsayılan `snappy`; `zlib` ve `zstd` (4.2+) seçilebilir. Index'lerde prefix compression varsayılan açık |
| RocksDB | Derlemede varsa `snappy`; LZ4 ve ZSTD yaygın tercihler. Sık bir desen: üst seviyelerde hızlı LZ4, verinin çoğunun bulunduğu en alt seviyede daha yüksek oranlı ZSTD (`bottommost_compression`) |
| Cassandra | Varsayılan `LZ4Compressor`; Zstd ve diğerleri seçilebilir |
| PostgreSQL | Page sıkıştırması yok; büyük değerler TOAST ile ayrı saklanır ve sıkıştırılır (`pglz`, 14'ten beri `lz4`) |
| InnoDB | `ROW_FORMAT=COMPRESSED` (zlib) veya transparent page compression; ikisinin de operasyonel bedelleri var, yaygın kullanılmaz |

Algoritma seçimi CPU ile alan arasında bir dengedir: Snappy ve LZ4 çok hızlı,
oranları orta; Zstd ayarlanabilir seviyeleriyle daha iyi oran verir; zlib/gzip
yavaştır. Sıkıştırma oranı tamamen veriye bağlıdır. "5-10 kat küçülme" gibi
genel rakamlara güvenme; kendi verinle `db.collection.stats()` veya
`pg_total_relation_size` üzerinden ölç.

LSM'in immutable dosyaları sıkıştırmaya B-tree page'lerinden daha uygundur:
blok bir kez yazılır, yerinde güncellenmez, ve sıkıştırılmış blokların boyut
değişimi page içinde yer sorununa dönüşmez.

### Columnar sıkıştırma

Analitik sistemler (Parquet, ORC, ClickHouse, DuckDB, Snowflake gibi) veriyi
kolon kolon saklar. Aynı tipteki ve genellikle benzer değerler yan yana
geldiği için encoding teknikleri çok etkili olur:

| Encoding | Fikir | Uygun veri |
|---|---|---|
| Run-length (RLE) | "A, A, A, A" yerine "A × 4" | Sıralı ve tekrar eden değerler |
| Dictionary | Değerleri küçük tamsayı kodlarıyla değiştir | Az sayıda farklı değer (ülke, durum) |
| Delta | Bir önceki değerden farkı sakla | Artan ID, zaman damgası |
| Bit-packing | Değer aralığı küçükse daha az bit kullan | Küçük tamsayılar |
| Frame of reference | Bir taban değer + küçük farklar | Birbirine yakın değerler |

Ayrıntılar için [Veri Mühendisliği](veri-muhendisligi.md) dokümanına bakabilirsin.

---

## 11. 🗺️ Motor Haritası: Kim Neyi Nasıl Yapıyor

| | PostgreSQL | MySQL InnoDB | MongoDB WiredTiger | RocksDB | Cassandra / ScyllaDB |
|---|---|---|---|---|---|
| Ana yapı | Heap + B-tree index'ler | Clustered B+ tree | B-tree (RecordId'ye göre) | LSM, leveled | LSM, STCS varsayılan |
| Page / blok | 8 KB | 16 KB | Değişken, varsayılan leaf üst sınırı 32 KB | Data block ~4 KB | SSTable blokları |
| Log | WAL, 16 MB segment | Redo log + undo log + binlog | Journal | WAL | Commit log |
| Varsayılan commit durability | `fsync` (synchronous_commit on) | `fsync` (flush_log_at_trx_commit 1) | Write concern'e bağlı; journal ~100 ms'de sync | `sync = false` | Periodic, 10 sn'de bir `fsync`; replication'a güvenir |
| Eski versiyonlar | Heap'te (yeni tuple) | Undo log | Bellekte update zinciri + history store | Aynı key'in farklı sequence numaralı kayıtları | Timestamp'li hücreler |
| Temizlik | VACUUM / autovacuum | Purge thread'leri | Eviction, history store temizliği | Compaction | Compaction (+ gc_grace_seconds) |
| Torn page koruması | full_page_writes | Doublewrite buffer | Copy-on-write page yazımı, checkpoint | Immutable dosyalar | Immutable dosyalar |
| Crash recovery | Redo-only WAL replay | Redo + undo rollback | Son checkpoint + journal | WAL'den memtable | Commit log'dan memtable |
| Index türleri | B-tree, hash, GIN, GiST, SP-GiST, BRIN | B+ tree, full-text, spatial (R-tree) | B-tree: tekli, compound, multikey, text, 2dsphere, wildcard, hashed | Sadece key sırası (secondary index uygulamaya ait) | Partition + clustering key; sınırlı secondary index (5.0 ile SAI) |

---

## 12. 🚨 Üretim Tuzakları

### 1. Bloat ve fragmentation

- PostgreSQL'de autovacuum'un yetişemediği sık güncellenen tablolar ve
  index'ler şişer. `pgstattuple` uzantısı veya bloat tahmin sorguları ile
  ölç; çözüm önce autovacuum ayarı (tablo bazında scale factor, cost limit),
  gerekirse `pg_repack` veya `REINDEX CONCURRENTLY`. `VACUUM FULL` tabloyu
  kilitler.
- InnoDB'de çok silme sonrası tablespace boşlukları; `OPTIMIZE TABLE` (InnoDB'de
  tabloyu yeniden kurar, online DDL ile çoğu durumda eşzamanlı DML'e izin verir
  ama büyük tabloda ağır bir iştir).
- MongoDB'de silme sonrası alan WiredTiger tarafından yeniden kullanılır ama
  işletim sistemine verilmez; `compact` komutu bunun içindir.

### 2. Uzun transaction

MVCC bölümünde anlatıldı: her üç motorda da temizliği durdurur. Timeout'lar ve
`idle in transaction` alarmı kur; transaction içinde dış çağrı yapma.

### 3. Connection fırtınası

- PostgreSQL her connection için ayrı bir süreç açar. Boşta bir connection
  birkaç MB tutar; sorgu çalışırken `work_mem` ve diğer tamponlarla çok daha
  fazlasını kullanabilir. Binlerce connection hem bellek hem context switch ve
  snapshot alma maliyeti yaratır.
- Çözüm: uygulama tarafında sınırlı pool + PgBouncer veya RDS Proxy gibi bir
  pooler. Pool boyutu için PostgreSQL wiki'deki ve HikariCP'nin "About Pool
  Sizing" yazısındaki `(çekirdek sayısı × 2) + etkin disk sayısı` formülü bir
  **başlangıç noktasıdır**; doğru değer yük testiyle bulunur. Genel ders:
  veritabanına ne kadar az eşzamanlı sorgu girerse o kadar hızlı biter.

### 4. WAL diskinin dolması

- PostgreSQL'de ilerlemeyen bir **replication slot** (kopan bir replica, durmuş
  bir CDC tüketicisi) WAL'in silinmesini engeller; disk dolar ve veritabanı
  durur. `pg_replication_slots` üzerinden slot gecikmesini izle;
  PostgreSQL 13'ten beri `max_slot_wal_keep_size` ile üst sınır konabilir.
- WAL arşivleme (`archive_command`) başarısız olursa da WAL birikir.

### 5. Disk dolması

- Veritabanı diski dolunca yazmalar durur, bazı motorlar çöker. Kapasite
  alarmını erken (ör. %70-80) kur, büyüme hızını izle.
- Compaction'lı sistemlerde (size-tiered LSM) büyük bir compaction için geçici
  olarak ek alan gerekir; diski %50'nin üzerine doldurmak risklidir.

### 6. Test edilmemiş backup

Backup'ın varlığı restore'un çalıştığını göstermez. Restore'u düzenli otomatik
tatbik et, süresini ölç ve RTO/RPO hedefleriyle karşılaştır. Bkz.
[GitLab 2017](postmortem-arsivi.md#2-gitlab-2017--production-veritabanı-silindi).

### 7. Replication lag

- Asenkron replication'da replica saniyeler, yük altında dakikalar geride
  kalabilir.
- Kullanıcı bir şey yazıp hemen replica'dan okursa kendi yazdığını göremez
  (read-your-writes ihlali). Çözümler: yazmadan sonraki kısa süre için
  primary'den okumak, MongoDB'de causal consistency session'ları, PostgreSQL'de
  LSN takibi ile replica'nın yetişmesini beklemek.

### 8. Şema değişikliği kilitleri

- PostgreSQL'de birçok `ALTER TABLE` biçimi `ACCESS EXCLUSIVE` kilit alır.
  Kilit kısa sürse bile **kuyruk** sorunu var: `ALTER`, uzun süren bir sorgunun
  bitmesini beklerken arkasına gelen tüm sorgular da `ALTER`'ı bekler. Her
  DDL'de `lock_timeout` kullan (ör. birkaç saniye) ve başarısız olursa tekrar
  dene.
- `CREATE INDEX` (concurrently olmadan) yazmaları engelleyen `SHARE` kilidi
  alır; production'da `CREATE INDEX CONCURRENTLY` kullan.
- `NOT NULL` kolon eklemek: PostgreSQL 11'den beri sabit varsayılan değerli
  kolon eklemek tabloyu yeniden yazmaz; volatile varsayılan (ör. `random()`)
  hâlâ yeniden yazar.
- MySQL'de online DDL (`ALGORITHM=INSTANT/INPLACE`) veya `gh-ost`,
  `pt-online-schema-change` gibi araçlar.

### 9. Deadlock

- İki transaction aynı kaynakları farklı sırada kilitlerse döngüsel bekleme
  oluşur; veritabanı birini iptal eder.
- Çözüm: kilitleri her zaman aynı sırada al (ör. ID'ye göre sıralı), transaction'ları
  kısa tut ve deadlock hatasını (PostgreSQL `40P01`, MySQL `1213`) retryable
  hata olarak sınıflandırıp sınırlı sayıda tekrar dene.

### 10. Isolation yanılgısı

- PostgreSQL'in varsayılanı READ COMMITTED, InnoDB'ninki REPEATABLE READ; ikisi
  de serializable değil. "Oku, uygulamada hesapla, yaz" deseni lost update veya
  write skew üretebilir.
- Atomik update, `SELECT ... FOR UPDATE`, unique constraint veya SERIALIZABLE +
  retry ile çöz.

### 11. Random primary key

UUIDv4 gibi rastgele key'ler B-tree'nin her yerine yazar: daha fazla split,
yarı boş page'ler, büyüyen working set. Özellikle InnoDB'de clustered index'i
dağıtır. Zaman sıralı ID'leri (UUIDv7, ULID) tercih et.

---

## 🎯 Kontrol Listesi

### Veritabanı seçimi veya büyük bir değişiklik öncesi

- [ ] Yük profili belirlendi mi? Okuma/yazma oranı, güncelleme mi append mi,
  nokta sorgusu mu range mi, veri ömrü (TTL) var mı?
- [ ] Durability gereksinimi net mi? Crash'te kabul edilebilir kayıp ne kadar
  (RPO)? Buna göre `synchronous_commit`, `innodb_flush_log_at_trx_commit`,
  write concern seçildi mi?
- [ ] Replication modeli ve failover davranışı (senkron, asenkron, majority)
  biliniyor mu?
- [ ] Backup + restore tatbikatı yapıldı mı, RTO/RPO ölçüldü mü?
- [ ] Connection pool boyutu yük testiyle belirlendi mi?

### Şema ve index review

- [ ] Her yeni sorgu için plan (`EXPLAIN`, `explain("executionStats")`)
  incelendi mi?
- [ ] Composite index kolon sırası ESR'ye uyuyor mu? Sapma varsa gerekçesi
  explain ile gösterildi mi?
- [ ] Yeni index'in yazma maliyeti düşünüldü mü? Mevcut bir index'in prefix'i mi?
- [ ] İş kuralı gereken yerde unique index var mı?
- [ ] Index `docs/indexes.md`'ye eklendi ve integration test'ler aynı index'i
  oluşturuyor mu?
- [ ] Primary key zaman sıralı mı?
- [ ] Şema değişikliği kilit etkisi değerlendirildi mi (`CONCURRENTLY`,
  `lock_timeout`, online DDL)?

### Operasyonel izleme

- [ ] PostgreSQL: autovacuum gecikmesi, ölü tuple oranı, `age(datfrozenxid)`,
  replication slot gecikmesi, checkpoint sıklığı uyarıları.
- [ ] InnoDB: history list length, buffer pool hit oranı, redo log doluluğu.
- [ ] MongoDB: WiredTiger cache doluluk ve dirty oranı, uzun süren
  operasyonlar, replication lag, `COLLSCAN` yapan sorgular (database
  profiler veya Atlas Query Profiler).
- [ ] LSM sistemleri: bekleyen compaction, SSTable sayısı, tombstone uyarıları,
  write stall'lar.
- [ ] `idle in transaction` ve uzun transaction alarmı var mı?
- [ ] Disk doluluk alarmı yeterince erken mi?

---

## 📚 Kaynaklar ve İleri Okuma

### Makaleler

- R. Bayer, E. McCreight, *Organization and Maintenance of Large Ordered
  Indexes*, Acta Informatica, 1972.
- P. Lehman, S. B. Yao, *Efficient Locking for Concurrent Operations on
  B-Trees*, ACM TODS, 1981.
- C. Mohan ve diğerleri, *ARIES: A Transaction Recovery Method Supporting
  Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging*,
  ACM TODS, 1992.
- P. O'Neil, E. Cheng, D. Gawlick, E. O'Neil, *The Log-Structured Merge-Tree
  (LSM-Tree)*, Acta Informatica, 1996.
- F. Chang ve diğerleri, *Bigtable: A Distributed Storage System for Structured
  Data*, OSDI 2006.
- M. Athanassoulis ve diğerleri, *Designing Access Methods: The RUM
  Conjecture*, EDBT 2016.
- A. Crotty, V. Leis, A. Pavlo, *Are You Sure You Want to Use MMAP in Your
  Database Management System?*, CIDR 2022.

### Kitaplar

- Alex Petrov, *Database Internals* (O'Reilly). Bu dokümandaki konuların
  neredeyse hepsini derinlemesine anlatır.
- Martin Kleppmann, *Designing Data-Intensive Applications*: storage and
  retrieval ve transactions bölümleri.
- Jim Gray, Andreas Reuter, *Transaction Processing: Concepts and Techniques*.
- Peter Bailis, Joseph Hellerstein, Michael Stonebraker (ed.), *Readings in
  Database Systems* ("Red Book"), 5. baskı, çevrim içi ücretsiz.

### Resmi belgeler

- [PostgreSQL: Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
- [PostgreSQL: Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [PostgreSQL wiki: Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors)
- [PostgreSQL: Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [MySQL: InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html)
- [MongoDB: WiredTiger Storage Engine](https://www.mongodb.com/docs/manual/core/wiredtiger/)
- [MongoDB: The ESR (Equality, Sort, Range) Guideline](https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-guideline/)
- [RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
- [RocksDB blog: Dynamic Level Size for Level-Based Compaction](https://rocksdb.org/blog/2015/07/23/dynamic-level.html)
- [Apache Cassandra: Compaction](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/index.html)

### Dersler ve yazılar

- CMU 15-445/645 (Intro to Database Systems) ve 15-721 (Advanced Database
  Systems) ders videoları, YouTube'da ücretsiz.
- [Dan Luu: fsyncgate arşivi](https://danluu.com/fsyncgate/)
- [Use The Index, Luke](https://use-the-index-luke.com/): SQL index'leri
  üzerine ücretsiz, çok iyi bir kitap/site (Markus Winand).

> [⬅️ Pratik klasörü](README.md) · [📚 Sözlük](../glossary/terim-sozlugu.md) · [🔬 Kaynakça](../kaynakca.md)
