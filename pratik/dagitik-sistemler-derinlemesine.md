# 🌐 Dağıtık Sistemler Derinlemesine

> "Dağıtık sistem, varlığından haberin bile olmayan bir bilgisayarın çökmesinin senin bilgisayarını kullanılamaz hâle getirebildiği sistemdir." — Leslie Lamport, DEC SRC'deki bir e-posta (28 Mayıs 1987)

Bu doküman dağıtık sistemlerin teorik temellerini (FLP, CAP, tutarlılık modelleri, saatler, consensus) ve bu teorinin üretimde karşımıza çıktığı hâlleri (timeout, retry, idempotency, outbox, fencing) birlikte anlatır. Her bölüm şu soruya cevap vermeye çalışır: **bu kural nereden geliyor ve uymazsam ne bozulur?**

Kod örnekleri TypeScript (Node 24, `strict`) ile yazıldı. Örneklerdeki ortak kurallar:

- Her dış çağrının bir timeout'u var (`AbortSignal.timeout`, driver timeout'ları).
- Sadece idempotent operasyonlar retry edilir.
- Backoff "full jitter"dır ve jitter cap uygulandıktan **sonra** `crypto.randomInt` ile seçilir.
- Yeniden bağlanma (reconnect) kalıcı olarak asla vazgeçmez.
- Kuyruklarda ack/commit iş başarıyla bittikten sonra yapılır; teslimat at-least-once'tır ve handler'lar idempotent'tir. Hatalar retryable/permanent diye açıkça ayrılır, max deneme sayısı aşılınca mesaj DLQ'ya gider. Mesajlar entity id ile key'lenir ve bir version taşır.
- Döngü içinde sorgu yok; toplu işlem `$in` ve bulk write ile yapılır.

---

## 📑 Bölümler

1. [Dağıtık sistem nedir, neden zor?](#1-dağıtık-sistem-nedir-neden-zor)
2. [Dağıtık hesaplamanın 8 yanlış varsayımı](#2-dağıtık-hesaplamanın-8-yanlış-varsayımı)
3. [Kısmi hata, timeout ve sistem modelleri](#3-kısmi-hata-timeout-ve-sistem-modelleri)
4. [Zaman, saat ve sıralama](#4-zaman-saat-ve-sıralama)
5. [FLP sonucu ve consensus problemi](#5-flp-sonucu-ve-consensus-problemi)
6. [CAP ve PACELC](#6-cap-ve-pacelc)
7. [Tutarlılık modelleri merdiveni](#7-tutarlılık-modelleri-merdiveni)
8. [Replication stratejileri](#8-replication-stratejileri)
9. [Leader election ve consensus: Raft ve Paxos](#9-leader-election-ve-consensus-raft-ve-paxos)
10. [Idempotency, exactly-once ve outbox](#10-idempotency-exactly-once-ve-outbox)
11. [Split-brain, distributed lock ve fencing token](#11-split-brain-distributed-lock-ve-fencing-token)
12. [CRDT: çakışmasız replike veri tipleri](#12-crdt-çakışmasız-replike-veri-tipleri)
13. [Dağıtık transaction: 2PC, saga, TCC](#13-dağıtık-transaction-2pc-saga-tcc)
14. [Failure detection ve membership](#14-failure-detection-ve-membership)
15. [Retry, backoff, circuit breaker ve backpressure](#15-retry-backoff-circuit-breaker-ve-backpressure)
16. [Üretim tuzakları ve doğrulama](#16-üretim-tuzakları-ve-doğrulama)
17. [Kaynaklar ve ileri okuma](#kaynaklar-ve-ileri-okuma)

---

## 1. Dağıtık sistem nedir, neden zor?

Dağıtık sistem, birbirine yalnızca **mesajla** bağlı, ortak belleği ve ortak saati olmayan birden çok bilgisayarın tek bir işi birlikte yapmaya çalıştığı sistemdir. Bir mikroservis mimarisi, bir veritabanı replica set'i, bir Kafka cluster'ı, hatta bir uygulama + Redis + Postgres üçlüsü bu tanıma girer.

Tek makinede bir fonksiyon çağrısı ya döner ya exception fırlatır ya da process tamamen ölür. Hepsinde ne olduğunu bilirsin. Ağ üzerinden yapılan bir çağrının ise dördüncü bir sonucu vardır: **cevap gelmez ve neden gelmediğini bilemezsin.** İstek hiç ulaşmamış olabilir, karşı taraf işi yapıp cevabı kaybetmiş olabilir, karşı taraf hâlâ çalışıyor olabilir. Bu belirsizlik dağıtık sistemlerdeki zorlukların neredeyse hepsinin kaynağıdır.

Sun Labs'tan Waldo, Wyant, Wollrath ve Kendall'ın 1994 tarihli *A Note on Distributed Computing* makalesi bunu net söyler: uzak çağrıyı yerel çağrı gibi göstermeye çalışan soyutlamalar (o dönemin RPC/CORBA vaatleri) başarısız olur, çünkü latency, bellek erişimi, **kısmi hata (partial failure)** ve eşzamanlılık uzak çağrıda temelden farklıdır. Bugünkü "her şeyi HTTP client'a sar, local gibi kullan" alışkanlığı aynı tuzağa düşer.

Dağıtık sistemde üç temel belirsizlik vardır, kalan her şey bunların sonucudur:

| Belirsizlik | Ne demek | Doğurduğu problem |
|---|---|---|
| **Ağ belirsizliği** | Mesaj kaybolabilir, gecikebilir, çoğalabilir, sırası değişebilir | Retry, idempotency, deduplication |
| **Hata belirsizliği** | Bir node'un öldüğünü mü yoksa yavaş mı olduğunu ayırt edemezsin | Timeout, failure detection, split-brain |
| **Zaman belirsizliği** | Ortak saat yok, her makinenin saati farklı hızda ilerler | Olay sıralaması, lease, LWW veri kaybı |

Teori kısmında (bölüm 3-7) bu belirsizliklerin neyi **imkânsız** kıldığını göreceğiz. Pratik kısımda (bölüm 8-16) bu imkânsızlıkların etrafından nasıl dolaşıldığını.

---

## 2. Dağıtık hesaplamanın 8 yanlış varsayımı

### Nereden geliyor?

Liste Sun Microsystems'te zamanla oluştu. Bill Joy ve Tom Lyon ilk dört maddeyi "networked computing'in yanılgıları" olarak belirlemişti. L. Peter Deutsch 1994'te 5., 6. ve 7. maddeleri ekleyerek listeyi bugünkü adıyla (*Fallacies of Distributed Computing*) yaydı. James Gosling 1997 civarında 8. maddeyi ekledi. Arnon Rotem-Gal-Oz'un 2006 tarihli *Fallacies of Distributed Computing Explained* yazısı maddeleri tek tek açıklayan en çok atıf alan kaynaktır.

Bu maddeler "kimse buna inanmaz" türünden şeyler gibi görünür. Ama kodda bir `await fetch(...)` yazıp timeout koymadığında 1. ve 2. maddeye, bir servisin IP'sini config'e sabitlediğinde 5. maddeye sessizce inanmış olursun.

```mermaid
mindmap
  root((8 yanlış varsayım))
    Ağın kendisi
      Network güvenilirdir
      Latency sıfırdır
      Bandwidth sonsuzdur
      Network homojendir
    Güvenlik ve yönetim
      Network güvenlidir
      Tek bir yönetici vardır
    Değişim ve maliyet
      Topology değişmez
      Transport maliyeti sıfırdır
```

### Maddeler tek tek

**1. Network güvenilirdir.** Paketler kaybolur, switch'ler yeniden başlar, kablolar kopar, BGP konfigürasyonu yanlış yayılır. Haziran 2019'da bir BGP route leak'i Cloudflare dahil pek çok servisin trafiğini yanlış yoldan akıttı ([Postmortem Arşivi #5](postmortem-arsivi.md#5-verizon-bgp-leak-2019--trafik-yanlış-yoldan-aktı)). Ekim 2021'de Facebook'un backbone'undaki bir konfigürasyon değişikliği BGP anonslarının geri çekilmesine yol açtı. DNS sunucuları da erişilemez hâle geldi ve servisler saatlerce kapalı kaldı. Sonuç: her uzak çağrının bir timeout'u ve bir hata yolu olmalı.

**2. Latency sıfırdır.** Aynı datacenter içinde bir round-trip yaklaşık yarım milisaniyedir. Bölgeler arası round-trip onlarca ile yüzlerce milisaniye arasında değişir ve ışık hızı bunun alt sınırını koyar ([Latency & Kapasite Matematiği](latency-numbers-ve-kapasite-matematigi.md#1--latency-sayıları)). Döngü içinde servis çağırmak (N+1 çağrı) bu maddenin en sık görülen ihlalidir: 100 öğe × 2 ms = 200 ms, tek bir batch çağrı ise 2-3 ms.

**3. Bandwidth sonsuzdur.** 10 Gbps bir NIC teorik olarak saniyede 1,25 GB taşır. Büyük JSON payload'ları, gereksiz alanlar döndüren API'ler ve projection'sız sorgular bu kapasiteyi beklenenden hızlı doldurur. Formatter'ın sadece gereken alanları döndürmesi bu yüzden önemlidir.

**4. Network güvenlidir.** İç ağdaki trafik de dinlenebilir ve taklit edilebilir. 2020'deki SolarWinds tedarik zinciri saldırısında saldırganlar iç ağa girdikten sonra aylarca yanal hareket edebildi. "İç ağ güvenlidir" varsayımının yerini zero-trust aldı: servisler arası mTLS, her çağrıda kimlik doğrulama ve çağıran servisin kimliğini (`x-caller-service`) loglama.

**5. Topology değişmez.** Kubernetes'te bir pod yeniden başladığında IP'si değişir. Autoscaling node ekler ve çıkarır, deploy sırasında instance'lar yer değiştirir. Sabit IP yerine service discovery (DNS, Consul, K8s Service) kullanılır ve client'lar bağlantı koptuğunda yeniden çözümleme yapar.

**6. Tek bir yönetici vardır.** Gerçekte ağın bir kısmını cloud sağlayıcısı, bir kısmını platform ekibi, bir kısmını üçüncü parti bir API yönetir. Biri firewall kuralını değiştirdiğinde senin servisin etkilenir ve kimin değiştirdiğini bulmak saatler sürebilir. Sonuç: değişiklikler izlenebilir olmalı ve her bağımlılığın sahibi belli olmalı.

**7. Transport maliyeti sıfırdır.** Maliyetin iki yüzü var. Birincisi CPU: serialization/deserialization ücretsiz değildir. İkincisi para: AWS'de aynı bölgedeki AZ'ler arası trafik her yönde GB başına yaklaşık 0,01 $ ücretlendirilir (güncel fiyat bölgeye göre değişir). Chatty bir mikroservis mimarisi bu kalemi beklenmedik ölçüde büyütebilir ([FinOps](finops-cloud-maliyet.md)).

**8. Network homojendir.** Mobil 4G, ofis Wi-Fi'ı, datacenter fiber'ı ve uydu bağlantısı farklı latency, kayıp oranı ve MTU ile çalışır. Farklı donanım ve protokol sürümleri bir arada yaşar. Aynı client kodu farklı ağlarda çok farklı davranır.

> **Tasarım alışkanlığı:** Bir tasarım dokümanını incelerken bu sekiz maddeyi kontrol listesi olarak kullan. "Bu çağrı cevap vermezse ne olur?", "Bu servis taşınırsa client onu nasıl bulur?", "Bu trafik ayda kaç GB ve kaç para?" gibi sorular çoğu zaman tasarımdaki boşlukları gösterir.

---

## 3. Kısmi hata, timeout ve sistem modelleri

### Yavaş mı, ölü mü? Ayırt edemezsin

Bir servise istek attın ve 5 saniyedir cevap yok. Aşağıdaki senaryoların hepsi senin tarafından **aynı görünür**:

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Ağ
    participant S as Server
    Note over C,S: Senaryo 1: istek kayboldu
    C->>N: POST /pay
    N--xS: paket düştü
    Note over C,S: Senaryo 2: server çöktü
    C->>S: POST /pay
    S--xS: process öldü
    Note over C,S: Senaryo 3: server yavaş, GC pause
    C->>S: POST /pay
    Note right of S: 8 saniye pause
    Note over C,S: Senaryo 4: iş yapıldı, cevap kayboldu
    C->>S: POST /pay
    S->>S: ödeme alındı
    S--xC: 200 OK kayboldu
    Note over C: Dördünde de client yalnızca timeout görür
```

Senaryo 4 en tehlikelisidir: ödeme alınmıştır ama client bilmez. Client retry ederse iki kez ödeme alınır, etmezse kullanıcıya "hata" gösterilir ama para çekilmiştir. Bu problemin tek temiz çözümü işlemi idempotent yapmaktır ([bölüm 10](#10-idempotency-exactly-once-ve-outbox)).

Timeout bu belirsizliği çözmez, sadece **ne kadar bekleyeceğine karar vermeni** sağlar. Timeout dolduğunda bildiğin tek şey "bu süre içinde cevap gelmedi"dir. Karşı tarafın öldüğünü bilmezsin.

### Timeout değeri nasıl seçilir?

İki yönde de hata yapılabilir:

| Timeout | Sonuç |
|---|---|
| Çok kısa | Yavaş ama sağlıklı node'u ölü sanarsın. Gereksiz retry ve failover, yük altındaki sistemi daha da yükler (cascading failure). |
| Çok uzun | Gerçekten ölmüş node'u geç fark edersin. Bekleyen istekler thread/connection havuzunu doldurur, çağıran servis de yavaşlar. |

Pratik kurallar:

- Timeout'u ölçülmüş latency dağılımından türet. Bağımlılığın p99 veya p99.9 değerinin biraz üstü iyi bir başlangıçtır. Tahmine dayalı "30 saniye yeter" değerleri genelde çok uzundur.
- Çağrı zincirinde **deadline** taşı. Kullanıcıya 2 saniye söz verdiysen, üçüncü servise geldiğinde kalan süre belki 800 ms'dir. Her katmanın kendi bağımsız 2 saniyelik timeout'u olursa toplam bekleme 6 saniyeye çıkar.
- Bağlantı kurma (connect) timeout'u ile istek (request) timeout'unu ayrı tut. Connect genelde çok daha kısa olmalıdır.

Node.js'te standart araç `AbortSignal.timeout` ve birden fazla sinyali birleştiren `AbortSignal.any`'dir:

```ts
// Kullanıcı isteğinin toplam deadline'ı ile bu çağrının kendi
// timeout'unu birleştir: hangisi önce dolarsa çağrı iptal edilir.
export async function getPrice(
  sku: string,
  deadline: AbortSignal,
): Promise<number> {
  const signal = AbortSignal.any([deadline, AbortSignal.timeout(800)]);
  const res = await fetch(`https://pricing.internal/v1/prices/${sku}`, {
    signal,
    headers: { 'x-caller-service': 'checkout-api' },
  });
  if (!res.ok) throw new Error(`pricing ${res.status}`);
  const body = (await res.json()) as { amount: number };
  return body.amount;
}
```

### Sistem modelleri: teoremleri okumak için gereken sözlük

Dağıtık sistem makaleleri sonuçlarını belirli bir **sistem modeli** altında kanıtlar. Bir teoremi doğru yorumlamak için hangi modelde geçerli olduğunu bilmek gerekir.

**Zamanlama modelleri:**

| Model | Varsayım | Gerçekçi mi? |
|---|---|---|
| **Synchronous** | Mesaj gecikmesi, process hızı ve saat sapması için bilinen üst sınırlar var | Hayır. Ağlar ve GC pause'lar bu sınırları ihlal eder. |
| **Asynchronous** | Hiçbir zaman varsayımı yok. Mesaj keyfi uzun gecikebilir, timeout kullanılamaz. | Çok kötümser ama güvenlik analizi için değerli |
| **Partially synchronous** | Sistem çoğu zaman senkron davranır ama bazen sınırları aşar (Dwork, Lynch, Stockmeyer 1988) | Gerçeğe en yakın model. Raft ve Paxos bunu varsayar. |

**Hata modelleri:**

| Model | Node ne yapabilir? |
|---|---|
| **Crash-stop** | Çöker ve bir daha dönmez |
| **Crash-recovery** | Çöker, sonra disktekiyle geri döner. Bellektekini kaybeder. |
| **Byzantine** | Keyfi davranır: yalan söyler, farklı node'lara farklı şey söyler |

Raft, Paxos ve çoğu veritabanı **crash-recovery + partially synchronous** modeli için tasarlanmıştır. Byzantine toleransı (PBFT, blockchain) çok daha pahalıdır ve şirket içi sistemlerde genelde gerekmez.

Bu modelin pratik sonucu: algoritma **safety** (yanlış bir şey asla olmaz, ör. iki farklı değer commit edilmez) özelliğini her koşulda korur. **Liveness** (sonunda bir şey olur, ör. bir karar verilir) özelliğini ise yalnızca sistem yeterince uzun süre senkron davrandığında garanti eder. Bir sonraki iki bölümdeki FLP sonucu bu ayrımın neden zorunlu olduğunu gösterir.

---

## 4. Zaman, saat ve sıralama

### Fiziksel saat neden güvenilmez?

```ts
// ❌ İki farklı makinenin wall-clock zamanını karşılaştırmak
if (eventA.timestamp < eventB.timestamp) {
  // "A, B'den önce oldu" sonucu yanlış olabilir
}
```

Her makinenin saati bir quartz kristaline bağlıdır ve sıcaklığa göre farklı hızda ilerler (**drift**). NTP saatleri düzenli olarak düzeltir, ama:

- Düzeltme sırasında saat **geri gidebilir**. `Date.now()` iki çağrı arasında küçülebilir.
- İki makinenin saatleri arasındaki fark (**skew**) NTP'nin kalitesine bağlıdır. İyi yapılandırılmış bir datacenter'da milisaniyeler, kötü yapılandırılmış veya ağı yoğun bir ortamda çok daha fazlası olabilir.
- VM duraklatılıp devam ettirildiğinde veya live migration sırasında saat sıçrayabilir.
- Leap second'lar sistemlerin bir kısmında sorun çıkardı (2012'de pek çok Linux sunucusu leap second sırasında CPU'yu %100 kullanmaya başladı). Büyük sağlayıcılar artık leap second'ı saatlere yayarak (leap smear) uygular.

Bu yüzden iki kural var:

1. **Süre ölçmek** için monotonic saat kullan (`performance.now()`, `process.hrtime.bigint()`). Monotonic saat geri gitmez ama makineler arasında karşılaştırılamaz.
2. **Olayları makineler arasında sıralamak** için fiziksel saate güvenme. Mantıksal saat kullan.

### Happens-before ilişkisi

Leslie Lamport'un 1978 tarihli *Time, Clocks, and the Ordering of Events in a Distributed System* makalesi (CACM 21(7)) sıralamayı fiziksel zamandan ayırdı. Lamport'un tanımladığı **happens-before** (`→`) ilişkisi:

1. Aynı process içinde A, B'den önce olduysa: `A → B`.
2. A bir mesajın gönderilmesi, B aynı mesajın alınmasıysa: `A → B`.
3. `A → B` ve `B → C` ise `A → C` (geçişlilik).

İki olay arasında ne `A → B` ne de `B → A` varsa bu olaylar **concurrent**'tır. "Concurrent" burada "aynı anda" demek değildir, "birbirinden haberdar olmadan" demektir. Aralarında gerçek zamanda bir saat fark olabilir.

### Lamport clock

Her process bir tamsayı sayaç tutar:

- Yerel olay veya mesaj gönderimi: sayacı 1 artır. Gönderirken sayacı mesaja ekle.
- Mesaj alımı: `sayaç = max(yerel, mesajdaki) + 1`.

```mermaid
sequenceDiagram
    participant P1
    participant P2
    participant P3
    Note left of P1: L=1 yerel olay
    P1->>P2: mesaj, L=2
    Note right of P2: L = max(0,2)+1 = 3
    Note right of P3: L=1 yerel olay
    P2->>P3: mesaj, L=4
    Note right of P3: L = max(1,4)+1 = 5
    P3->>P1: mesaj, L=6
    Note left of P1: L = max(2,6)+1 = 7
```

```ts
export class LamportClock {
  #time = 0;

  /** Yerel olayda ve mesaj göndermeden önce çağrılır. */
  tick(): number {
    this.#time += 1;
    return this.#time;
  }

  /** Mesaj alındığında: max(yerel, gelen) + 1. */
  receive(remote: number): number {
    this.#time = Math.max(this.#time, remote) + 1;
    return this.#time;
  }

  get now(): number {
    return this.#time;
  }
}

export interface Stamp {
  time: number;
  nodeId: string;
}

/** Eşit sayaçları node id ile kırarak tam (total) sıra üretir. */
export function compareStamps(a: Stamp, b: Stamp): number {
  if (a.time !== b.time) return a.time - b.time;
  return a.nodeId < b.nodeId ? -1 : a.nodeId > b.nodeId ? 1 : 0;
}
```

**Garanti:** `A → B` ise `L(A) < L(B)`.

**Garanti etmez:** `L(A) < L(B)` olması `A → B` demek değildir. A ve B concurrent olabilir. Lamport clock nedenselliği korur ama nedenselliği **tespit edemez**. `(time, nodeId)` ile kurulan tam sıra, herkesin aynı sırada anlaştığı ama gerçek zamanla ilgisi olmayan keyfi bir sıradır.

### Vector clock

Concurrent olayları tespit etmek gerekiyorsa (ör. iki replica aynı anahtarı birbirinden habersiz güncellediyse) vector clock kullanılır. Fidge ve Mattern 1988'de birbirinden bağımsız olarak önerdi.

N process varsa her process N elemanlı bir vektör tutar. `V[i]`, "process i'nin olaylarından kaçını gördüm" demektir.

- Yerel olay: kendi elemanını artır.
- Gönderim: kendi elemanını artır, vektörü mesaja ekle.
- Alım: eleman bazında `max` al, sonra kendi elemanını artır.

Karşılaştırma:

- `V(A) ≤ V(B)` her elemanda ve en az bir elemanda `<` ise `A → B`.
- İkisi de diğerinden küçük-eşit değilse **concurrent**.

```mermaid
sequenceDiagram
    participant A as Replica A
    participant B as Replica B
    Note over A,B: Başlangıç: [0,0]
    A->>A: x = 1, V=[1,0]
    A->>B: replike et [1,0]
    Note right of B: V=[1,1] gördü ve birleştirdi
    A->>A: x = 2, V=[2,0]
    B->>B: x = 3, V=[1,2]
    Note over A,B: [2,0] ile [1,2]: hiçbiri diğerinden küçük değil
    Note over A,B: Concurrent yazma tespit edildi, çözüm gerekli
```

```ts
type Vector = Readonly<Record<string, number>>;
type Order = 'before' | 'after' | 'equal' | 'concurrent';

export function compareVectors(a: Vector, b: Vector): Order {
  let aLess = false;
  let bLess = false;
  for (const id of new Set([...Object.keys(a), ...Object.keys(b)])) {
    const x = a[id] ?? 0;
    const y = b[id] ?? 0;
    if (x < y) aLess = true;
    if (y < x) bLess = true;
  }
  if (aLess && bLess) return 'concurrent';
  if (aLess) return 'before';
  if (bLess) return 'after';
  return 'equal';
}
```

Amazon'un 2007 tarihli Dynamo makalesi (DeCandia ve diğerleri, SOSP) concurrent yazmaları vector clock ile tespit edip birden fazla versiyonu ("siblings") client'a döndürüyordu. Riak da benzer bir yaklaşım kullandı. Bedeli: vektör boyutu yazan node sayısıyla büyür. Dynamo bu yüzden eski girdileri budayan bir eşik kullanıyordu.

### Hybrid Logical Clock (HLC)

Lamport clock fiziksel zamandan tamamen kopuktur. "Son 5 dakikadaki olaylar" gibi bir sorguda işe yaramaz. HLC (Kulkarni, Demirbas ve diğerleri, 2014) iki dünyayı birleştirir: değer fiziksel zamana yakın kalır, ama happens-before ilişkisini Lamport clock gibi korur. Yapısı `(physical, logical)` çiftidir. Fiziksel saat ilerlediğinde onu kullanır, ilerlemediğinde veya geride kaldığında logical sayacı artırır.

CockroachDB transaction timestamp'leri için HLC kullanır. MongoDB'nin causal consistency için kullandığı `clusterTime` da hibrit bir mantıksal saattir.

### TrueTime ve commit wait

Google Spanner (Corbett ve diğerleri, OSDI 2012) farklı bir yol seçti: saat belirsizliğini ortadan kaldırmak yerine **ölçtü ve sınırladı**. Her datacenter'da GPS alıcıları ve atomik saatler bulunan zaman sunucuları var. `TT.now()` tek bir değer yerine `[earliest, latest]` aralığı döndürür ve gerçek zaman bu aralığın içindedir. Makaledeki ölçümlerde belirsizlik payı (ε) her senkronizasyon döngüsünde yaklaşık 1 ms ile 7 ms arasında testere dişi gibi değişir, çoğu zaman ortalaması 4 ms civarındadır.

Spanner bu aralığı **commit wait** ile kullanır:

```mermaid
sequenceDiagram
    participant L as Spanner leader
    participant TT as TrueTime
    L->>TT: TT.now()
    TT-->>L: [earliest, latest]
    Note over L: commit timestamp s = latest
    loop commit wait
        L->>TT: TT.after(s)?
    end
    Note over L: s artık kesinlikle geçmişte
    L-->>L: commit görünür olur, kilitler bırakılır
```

Leader commit timestamp'i `s = TT.now().latest` olarak seçer ve `TT.after(s)` doğru olana, yani `s` kesinlikle geçmişte kalana kadar bekler. Bekleme süresi ortalama 2ε kadardır. Bu bekleme sayesinde, bir transaction başka biri başlamadan bittiyse timestamp'i de kesinlikle daha küçüktür. Spanner buna **external consistency** der. Bu, strict serializability ile aynı garantidir.

Bedeli donanımdır. AWS 2023'ten itibaren bazı instance tiplerinde mikrosaniye hassasiyetinde zaman sunuyor ve açık kaynak **ClockBound** daemon'ı ile "şu anki zaman + hata aralığı" sorgulanabiliyor. Bu da TrueTime'a benzer bir arayüz sağlar.

### Hangi durumda ne kullanılır?

| İhtiyaç | Araç |
|---|---|
| Tek makinede süre ölçmek | Monotonic clock (`performance.now()`) |
| "En az X saniye geçti mi?" | Monotonic clock, asla wall-clock |
| Nedenselliği koruyan sıra | Lamport clock |
| Concurrent yazmaları tespit etmek | Vector clock (veya version vector) |
| Fiziksel zamana yakın, nedenselliği koruyan timestamp | HLC |
| Global, gerçek zamanla tutarlı sıra | TrueTime/ClockBound + commit wait |
| Zamana göre sıralanabilir ID | UUIDv7 / Snowflake (sıra yaklaşıktır, nedensellik garantisi yok) |
| Entity bazında güncelleme sırası | Entity üzerinde artan `version` alanı |

Son satır pratikte en sık kullanılanıdır. Bir entity'nin değişikliklerini sıralamak için global saate ihtiyacın yok. Entity'nin kendi `version` sayacı, o entity için tek yetkili sıradır. Kuyruk mesajlarına version eklememizin sebebi bu.

---

## 5. FLP sonucu ve consensus problemi

### Consensus problemi

N process bir değer üzerinde anlaşmak istiyor (ör. "log'un 42. girdisi nedir?", "leader kim?", "bu transaction commit mi abort mu?"). Doğru bir consensus algoritması üç özelliği sağlar:

- **Agreement:** Doğru çalışan tüm process'ler aynı değere karar verir.
- **Validity:** Karar verilen değer, bir process'in önerdiği değerlerden biridir.
- **Termination:** Doğru çalışan her process sonunda bir karara varır.

İlk ikisi safety, üçüncüsü liveness özelliğidir.

Consensus pek çok problemle eşdeğerdir: atomic broadcast (total order broadcast), replike state machine, leader election, distributed lock ve atomic commit. Chandra ve Toueg 1996'da consensus ile atomic broadcast'in asenkron sistemlerde birbirine indirgenebildiğini gösterdi. Pratik anlamı: bu problemlerden birini doğru çözen bir sistem kullanıyorsan (etcd, ZooKeeper), diğerlerini de onun üzerine kurabilirsin.

### FLP neyi söyler?

Fischer, Lynch ve Paterson'ın 1985'te JACM'de yayımlanan *Impossibility of Distributed Consensus with One Faulty Process* makalesi (2001'de Dijkstra Prize aldı) şunu kanıtlar:

> Tamamen asenkron bir sistemde, tek bir process'in bile crash olabildiği durumda, her zaman sonlanmayı (termination) garanti eden deterministik bir consensus algoritması yoktur.

Kanıtın sezgisi şu: asenkron modelde yavaş bir process ile çökmüş bir process'i ayırt edemezsin. Algoritma ya o process'i bekler (ölmüşse sonsuza kadar bekler) ya da onsuz karar verir (sadece yavaşsa, o process farklı bir kararla dönebilir). Kanıt, her zaman kararsız ("bivalent") kalan bir çalıştırma dizisinin, mesajları uygun sırayla geciktiren bir zamanlayıcı tarafından üretilebileceğini gösterir.

### FLP neyi söylemez?

FLP sık yanlış okunur. Söylemedikleri:

- **"Consensus imkânsızdır" demez.** Sadece *her zaman sonlanmayı* garanti etmenin imkânsız olduğunu söyler. Safety her zaman korunabilir.
- **Pratikte sık takılma olacağını söylemez.** Kötü senaryo, mesajların algoritmayı tam olarak kararsız tutacak şekilde zamanlanmasını gerektirir. Gerçek ağlarda bu genelde uzun sürmez.
- **Gerçek sistemler için geçerli değildir demez.** Gerçek sistemler de asenkron davranabilir (GC pause, ağ tıkanıklığı). Raft'ta bir leader seçilemeden geçen uzun süreler FLP'nin pratikteki yansımasıdır.

### FLP'nin etrafından nasıl dolaşılır?

| Yol | Nasıl | Örnek |
|---|---|---|
| **Partial synchrony** | Sistemin sonunda senkron davranacağını varsay. Timeout'larla ilerle. Safety her zaman, liveness senkron dönemlerde. | Paxos, Raft, Zab |
| **Randomization** | Deterministiklik varsayımını kaldır. Sonlanma olasılığı 1'e yaklaşır. | Ben-Or (1983). Raft'ın rastgele election timeout'u da split vote'u kırmak için rastgelelik kullanır. |
| **Failure detector** | "Şüpheli" bilgisi veren, hata yapabilen bir oracle ekle | Chandra-Toueg (1996): ◇S detektörü ile consensus mümkün |

Mühendislik özeti: Raft ve Paxos FLP'yi çürütmez, kabul eder. Güvenliği (iki farklı leader'ın aynı term'de commit yapamaması) her koşulda korurlar ve ilerlemeyi ağ sakinleştiğinde sağlarlar. Ağ kötü davrandığında cluster yazma kabul etmeyebilir, ama yanlış veri üretmez.

---

## 6. CAP ve PACELC

### CAP'in kesin hâli

Eric Brewer CAP'i 2000'de PODC konferansındaki *Towards Robust Distributed Systems* başlıklı açılış konuşmasında bir varsayım (conjecture) olarak ortaya koydu. Seth Gilbert ve Nancy Lynch 2002'de SIGACT News'te varsayımı formalize edip kanıtladı. Kanıtlanan teoremdeki terimlerin anlamı gündelik kullanımdan dardır:

- **C (Consistency):** *Linearizability*. Her okuma, en son tamamlanan yazmanın değerini (veya daha yenisini) görür. Sistem tek bir kopya varmış gibi davranır. ACID'deki "C" ile ilgisi yoktur.
- **A (Availability):** *Hata durumunda olmayan her node'a gelen her istek bir cevapla sonuçlanır.* "Yüksek uptime" demek değildir. Partition'ın azınlık tarafındaki bir node'un da cevap vermesi gerekir.
- **P (Partition tolerance):** Ağ node'ları ikiye ayırıp aralarındaki mesajları keyfi olarak düşürebilir ve sistem yine de çalışmaya devam etmelidir.

**Teorem:** Ağ partition'ı olduğunda bir sistem hem C hem A sağlayamaz.

### "3'ten 2'sini seç" neden yanıltıcı?

1. **P bir seçenek değildir.** Ağ partition'ı senin kararınla olmaz, olur. "CA sistem" demek "partition olmayacağını varsayan sistem" demektir. Tek bir node dışında bu varsayım gerçekçi değildir. Gerçek seçim, **partition anında** C mi A mı?
2. **Seçim partition sırasında yapılır.** Partition yokken bir sistem hem linearizable hem available olabilir. CAP normal çalışma hakkında bir şey söylemez.
3. **Tanımlar çok dardır.** CAP'teki A'yı sağlamayan bir sistem (ör. azınlık tarafı yazmayı reddeden Raft cluster'ı) pratikte %99,99 uptime'a sahip olabilir. "CP" etiketi "sık sık kapalı" demek değildir.
4. **Pek çok sistem hiçbirini tam sağlamaz.** Ne linearizable ne de CAP-available olan sistemler çoktur (ör. asenkron replica'dan okuma yapan tek leader'lı bir veritabanı). Martin Kleppmann'ın 2015 tarihli *A Critique of the CAP Theorem* makalesi bu yüzden CAP etiketlerini bırakıp tutarlılık modelini ve latency'yi açıkça konuşmayı önerir.

Brewer da 2012'de IEEE Computer'daki *CAP Twelve Years Later: How the "Rules" Have Changed* yazısında "3'ten 2'si" anlatımının yanıltıcı olduğunu kabul etti ve partition'ın nadir olduğunu, asıl tasarım işinin partition'ı tespit etmek, partition sırasında hangi operasyonlara izin verileceğine karar vermek ve partition bitince durumu onarmak olduğunu yazdı.

### PACELC: partition yokken de bir seçim var

Daniel Abadi 2012'de IEEE Computer'da yayımlanan *Consistency Tradeoffs in Modern Distributed Database System Design* makalesinde eksik parçayı ekledi: partition **yokken** de bir trade-off var.

> **if P** then choose **A** or **C**, **else (E)** choose **L**atency or **C**onsistency.

Normal çalışmada güçlü tutarlılık, yazmanın birden fazla replica'ya (çoğu zaman başka AZ'lere veya bölgelere) ulaşmasını beklemek demektir. Bu da latency'dir. Partition olmasa bile her yazmada bu bedeli ödersin. Pratikte bu trade-off CAP'teki seçimden çok daha sık hissedilir.

```mermaid
flowchart TD
    Start(["Bir istek geldi"]) --> Q1{"Ağ partition'ı var mı?"}
    Q1 -->|Evet| Q2{"Partition sırasında ne öncelikli?"}
    Q2 -->|Tutarlılık| PC["PC: azınlık taraf isteği reddeder<br/>veya bekletir"]
    Q2 -->|Erişilebilirlik| PA["PA: her taraf cevap verir<br/>sonradan uzlaştırma gerekir"]
    Q1 -->|Hayır| Q3{"Normal çalışmada ne öncelikli?"}
    Q3 -->|Tutarlılık| EC["EC: quorum/leader onayını bekle<br/>latency artar"]
    Q3 -->|Latency| EL["EL: yerel replica'dan cevap ver<br/>eski veri görülebilir"]
```

### Sistemler nereye düşer?

Abadi'nin makalesindeki sınıflandırma ve sonrasındaki yaygın yorumlar (bunlar varsayılan ayarlarla ilgilidir, çoğu sistem yapılandırmayla başka bir köşeye kayar):

| Sistem | Partition anında | Normal çalışmada | Not |
|---|---|---|---|
| Dynamo, Cassandra, Riak | A | L | Abadi'nin PA/EL örnekleri. Cassandra'da `QUORUM` okuma/yazma ile C'ye yaklaşılır. |
| Spanner | C | C | Paxos + TrueTime. Yazma latency'si yüksek. |
| CockroachDB, etcd, ZooKeeper | C | C | Consensus tabanlı |
| MongoDB | Ayara bağlı | Ayara bağlı | Abadi 2012'de PA/EC olarak sınıflandırdı. `w: "majority"` + `readConcern: "linearizable"` ile PC/EC'ye yaklaşır. Secondary'den okuma EL'dir. |
| DynamoDB | Ayara bağlı | Ayara bağlı | Varsayılan eventually consistent okuma EL. Strongly consistent okuma seçeneği EC. |

Ders: bir veritabanına "CP" veya "AP" etiketi yapıştırmak yerine **hangi operasyonun, hangi ayarla, hangi tutarlılık garantisini** verdiğini sor.

---

## 7. Tutarlılık modelleri merdiveni

"Tutarlı" kelimesi tek başına bir şey söylemez. Tutarlılık modelleri, replike bir sistemin okuma ve yazmalara hangi sırayla ve hangi gecikmeyle görünebileceğini tanımlayan sözleşmelerdir. Güçlü model programcıya kolaylık sağlar ama koordinasyon (yani latency ve partition'da kullanılamama) gerektirir.

Modeller tam bir çizgi değil, kısmi bir sıra oluşturur. Bazı modeller birbirinin alt kümesi değildir. Jepsen'in [consistency models haritası](https://jepsen.io/consistency) bu ilişkileri gösteren en iyi kaynaktır. Aşağıdaki diyagram tek-nesne (single-object) modellerinin sadeleştirilmiş hâlidir. Ok, "daha güçlüden daha zayıfa" yönündedir.

```mermaid
flowchart TD
    SS["Strict serializable<br/>linearizable + serializable transaction"] --> LIN
    LIN["Linearizable<br/>tek kopya + gerçek zaman sırası"] --> SEQ
    SEQ["Sequential<br/>herkes aynı sırayı görür,<br/>gerçek zaman şartı yok"] --> CAU
    CAU["Causal<br/>nedensel sıra herkes için aynı"] --> RYW
    CAU --> MR["Monotonic reads<br/>okumalar geri gitmez"]
    CAU --> MW["Monotonic writes"]
    CAU --> WFR["Writes follow reads"]
    RYW["Read your writes<br/>kendi yazdığını görürsün"] --> EV
    MR --> EV
    MW --> EV
    WFR --> EV
    EV["Eventual<br/>yazma durunca replica'lar yakınsar"]
```

### Modeller tek tek

**Linearizable** (Herlihy & Wing, 1990). Her operasyon, çağrıldığı an ile döndüğü an arasında bir noktada atomik olarak gerçekleşmiş gibi görünür. Sonuç: A yazmayı bitirdikten *sonra* B okumaya başladıysa, B o yazmayı (veya daha yenisini) görmek zorundadır. Distributed lock, leader election ve unique constraint gibi "tek bir doğru cevap" gerektiren işler bunu ister. Bedeli: her işlemde quorum'a danışmak ve partition'da azınlık tarafının hizmet verememesi.

**Sequential** (Lamport, 1979). Tüm process'ler operasyonları aynı sırada görür ve her process'in kendi operasyonları kendi sırasında kalır. Ama bu sıranın gerçek zamanla uyumlu olması gerekmez. A yazmayı bitirdikten sonra okuyan B eski değeri görebilir, yeter ki herkes aynı tutarlı sırayı görsün.

**Causal** (Ahamad ve diğerleri, 1995). Nedensel olarak ilişkili operasyonlar herkese aynı sırada görünür. Concurrent operasyonlar farklı node'larda farklı sırada görülebilir. Örnek: Ali bir gönderi paylaşır, Ayşe gönderiyi görüp yorum yazar. Causal consistency, kimsenin yorumu gönderiden önce görmemesini garanti eder. Partition sırasında da sağlanabilen en güçlü modellerden biridir. Bu yüzden coğrafi olarak dağıtık sistemler için çekicidir.

**Session guarantees** (Terry ve diğerleri, 1994, Bayou projesi). Tek bir client oturumunun bakış açısından dört garanti:

- **Read your writes:** Bir yazma yaptıysan, sonraki okumaların onu görür. Profil fotoğrafını değiştirip sayfayı yenilediğinde eskisini görmemek.
- **Monotonic reads:** Bir değeri gördüysen, sonraki okumalarda daha eskisini görmezsin. Farklı replica'lara düşen okumalarda yorumun "kaybolup tekrar görünmesini" engeller.
- **Monotonic writes:** Aynı oturumun yazmaları sırasıyla uygulanır.
- **Writes follow reads:** Bir değeri okuyup ona dayanarak yazdıysan, yazman okuduğun değerden sonra sıralanır.

Bu dört garantinin birlikte sağlanması causal consistency'e denktir. Uygulamada en sık ihtiyaç duyulan ikisi read-your-writes ve monotonic reads'tir. Yaygın uygulama yöntemleri: yazmadan sonraki kısa süre için okumaları leader'a yönlendirmek, client'ın gördüğü son version'ı (veya MongoDB'de `operationTime`/causal session) taşıyıp replica'dan "en az bu version" şartıyla okumak.

**Eventual.** Yeni yazma gelmezse tüm replica'lar sonunda aynı değere yakınsar. "Sonunda" için bir üst sınır vermez ve arada ne görülebileceği konusunda hiçbir şey söylemez. Like sayacı, görüntülenme sayısı, öneri listesi gibi verilerde yeterlidir. Tek başına kullanıldığında uygulamanın anomalileri tolere etmesi gerekir.

### Transaction izolasyon seviyeleri ayrı bir eksen

Tutarlılık modelleri tek nesneye yapılan operasyonların replica'lar arasında nasıl göründüğüyle ilgilidir. İzolasyon seviyeleri ise birden çok nesneye dokunan transaction'ların birbirini nasıl gördüğüyle ilgilidir. İkisi farklı eksenlerdir. **Strict serializable** ikisinin birleşimidir: transaction'lar seri bir sırada çalışmış gibi görünür *ve* bu sıra gerçek zamanla uyumludur. Spanner ve FoundationDB bu garantiyi verir.

```text
Read Uncommitted → Read Committed → Repeatable Read / Snapshot Isolation → Serializable
```

Snapshot Isolation serializable değildir. **Write skew** anomalisine izin verir. Klasik örnek: iki doktor aynı anda nöbetten çıkmak ister. Her transaction "nöbette en az bir doktor kalıyor mu?" diye kontrol eder, ikisi de aynı snapshot'ta iki doktor görür, ikisi de commit eder ve nöbette kimse kalmaz. PostgreSQL 9.1'den beri `SERIALIZABLE` seviyesini Serializable Snapshot Isolation (SSI) ile uygular (Ports & Grittner, VLDB 2012). SSI bu tür çakışmaları tespit edip transaction'lardan birini abort eder.

Jepsen analizleri pek çok veritabanının belgelediği izolasyon veya tutarlılık seviyesini belirli hata senaryolarında sağlamadığını gösterdi. Bir veritabanının iddiasına güvenmeden önce o sürüm için yayımlanmış bir Jepsen analizi olup olmadığına bakmak iyi bir alışkanlıktır.

---

## 8. Replication stratejileri

Veriyi birden fazla makineye kopyalamanın üç nedeni var: dayanıklılık (bir disk ölünce veri kaybolmasın), erişilebilirlik (bir node ölünce sistem çalışsın) ve okuma ölçeklemesi. Üç temel mimari var.

### Single-leader

```mermaid
flowchart LR
    C["Client"] -->|yazma| L["Leader"]
    L -->|replication log| F1["Follower 1"]
    L -->|replication log| F2["Follower 2"]
    C -.->|okuma, eski olabilir| F1
    C -->|güncel okuma| L
```

Tüm yazmalar leader'a gider. Leader değişiklikleri bir log olarak follower'lara gönderir.

**Senkron, asenkron, yarı senkron:**

- **Senkron:** Leader, yazmayı onaylamadan önce follower'ların yazdığını bekler. Veri kaybı olmaz ama bir follower yavaşlarsa tüm yazmalar yavaşlar.
- **Asenkron:** Leader yazar ve hemen onaylar. Follower'lar geriden gelir. Hızlıdır ama leader çökerse henüz kopyalanmamış yazmalar kaybolur.
- **Yarı senkron / quorum:** En az bir (veya k tane) follower'ın onayı beklenir. MySQL'de semi-synchronous replication bir plugin olarak sunulur. PostgreSQL'de `synchronous_standby_names` ile `ANY 1 (s1, s2)` gibi quorum tanımlanabilir. İkisinde de varsayılan asenkron replication'dır. MongoDB'de `w: "majority"` yazma onayı replica set'in çoğunluğunu bekler.

**Failover tehlikeleri:**

- **Veri kaybı:** Asenkron replication'da yeni leader eski leader'ın son yazmalarını almamış olabilir. Eski leader geri döndüğünde bu yazmalar ya atılır ya çakışma yaratır.
- **Split-brain:** Eski leader öldüğü düşünülürken aslında çalışıyorsa iki leader aynı anda yazma kabul edebilir ([bölüm 11](#11-split-brain-distributed-lock-ve-fencing-token)). GitHub'ın Ekim 2018 kesintisinde 43 saniyelik bir ağ kopukluğu sonrası otomatik failover, iki bölgedeki veritabanlarına farklı yazmaların gitmesine ve 24 saatten uzun süren bir onarıma yol açtı ([Postmortem Arşivi #4](postmortem-arsivi.md#4-github-2018--43-saniyelik-kopukluk-24-saatlik-kesinti)).
- **Timeout seçimi:** Kısa timeout gereksiz failover'a, uzun timeout uzun kesintiye yol açar (bölüm 3'teki problemin aynısı).

### Multi-leader

Birden fazla node (genelde her datacenter'da bir tane) yazma kabul eder ve birbirine replike eder. Her bölge yerel yazma yapabildiği için latency düşer ve bölgeler arası bağlantı koptuğunda yazma devam eder. Bedeli: aynı veri iki yerde concurrent olarak değişebilir ve **çakışma çözümü** zorunludur.

- **Last-write-wins (LWW):** En büyük timestamp'li yazma kazanır. Basittir ama diğer yazmalar sessizce kaybolur. Saat skew'u varsa "son" yazma gerçekte son olmayabilir ([bölüm 12](#12-crdt-çakışmasız-replike-veri-tipleri)).
- **CRDT:** Matematiksel olarak her zaman birleşebilen veri tipleri.
- **Uygulama seviyesinde birleştirme:** Çakışan versiyonları saklayıp uygulamaya veya kullanıcıya bırakmak.

### Leaderless (Dynamo tarzı)

Client yazmayı doğrudan birden fazla replica'ya gönderir. Leader yoktur.

```text
N = replica sayısı, W = yazma quorum'u, R = okuma quorum'u
W + R > N  ise  okunan ve yazılan replica kümeleri en az bir node'da kesişir
```

Cassandra'da `N=3` ile `QUORUM` okuma ve yazma kullanmak (`W=2, R=2`) bir node düşse de hem okumanın hem yazmanın devam etmesini sağlar.

Yardımcı mekanizmalar:

- **Read repair:** Okuma sırasında replica'lar arasında fark görülürse eski olan güncellenir.
- **Anti-entropy:** Arka planda replica'lar Merkle ağaçlarıyla karşılaştırılır ve farklar onarılır.
- **Hinted handoff ve sloppy quorum:** Asıl replica'lardan biri erişilemezse yazma geçici olarak başka bir node'da "ipucu" olarak tutulur ve asıl node dönünce ona iletilir (Dynamo makalesi). Erişilebilirliği artırır ama `W + R > N` kesişim garantisini bozar, çünkü yazmanın gittiği node'lar asıl replica'lar değildir.

**Önemli uyarı:** `W + R > N` tek başına linearizability sağlamaz. Concurrent yazmalar, LWW ile çakışma çözümü ve yarım kalmış yazmalar (bazı replica'lara ulaşmış, bazılarına ulaşmamış) eski değerlerin okunmasına yol açabilir. Quorum, "büyük olasılıkla güncel veri" sağlar, kesin garanti değil.

---

## 9. Leader election ve consensus: Raft ve Paxos

Single-leader replication'da leader'ı kim seçer ve iki leader olmadığından nasıl emin olunur? Bu bir consensus problemidir. Pratikte bu işi doğrudan yazmazsın: etcd, ZooKeeper, Consul gibi bir sistem kullanırsın veya veritabanının kendi consensus'u (MongoDB replica set, CockroachDB, Kafka KRaft) bunu yapar. Ama bu sistemlerin nasıl davrandığını, özellikle hata anında, anlamak için algoritmanın temelini bilmek gerekir.

### Raft

Diego Ongaro ve John Ousterhout'un *In Search of an Understandable Consensus Algorithm* makalesi (USENIX ATC 2014, en iyi makale ödülü) Paxos'a eşdeğer garantiler veren ama anlaşılması kolay olacak şekilde tasarlanmış bir algoritma sundu. Raft problemi üç parçaya ayırır: leader election, log replication ve safety. Ayrıntılı görselleştirme ve makale için [raft.github.io](https://raft.github.io/).

#### Term ve roller

Zaman, ardışık numaralı **term**'lere bölünür. Her term bir seçimle başlar. Bir term'de en fazla bir leader olabilir. Term numarası mantıksal bir saat gibi çalışır: bir node kendinden büyük term'li bir mesaj görürse hemen o term'e geçer ve follower olur.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: election timeout doldu, leader'dan heartbeat yok
    Candidate --> Candidate: timeout, split vote, yeni term ile tekrar
    Candidate --> Leader: çoğunluktan oy aldı
    Candidate --> Follower: geçerli leader veya daha yüksek term gördü
    Leader --> Follower: daha yüksek term gördü
```

#### Leader election

1. Follower'lar leader'dan düzenli heartbeat (boş `AppendEntries`) bekler.
2. Bir follower **election timeout** süresince heartbeat almazsa term'ini artırır, candidate olur, kendine oy verir ve diğerlerine `RequestVote` gönderir.
3. Her node bir term'de en fazla bir kez oy verir (ilk gelene). Oyu kalıcı olarak diske yazar.
4. Çoğunluğun (N=5 ise 3) oyunu alan leader olur.
5. İki candidate oyları bölerse (split vote) kimse çoğunluk alamaz ve yeni bir term ile tekrar denenir. Timeout'lar **rastgele** seçildiği için (makalede örnek aralık 150-300 ms) bir sonraki turda genelde biri öne geçer.

**Election restriction:** Bir node, log'u kendisininkinden daha az güncel olan bir candidate'e oy vermez. "Daha güncel" önce son girdinin term'ine, eşitse log uzunluğuna bakılarak belirlenir. Bu kural, commit edilmiş bir girdiyi içermeyen bir node'un leader olamamasını sağlar.

**Neden çoğunluk?** İki çoğunluk her zaman en az bir node'da kesişir. Aynı term'de iki farklı leader seçilmesi için bir node'un iki kez oy vermesi gerekirdi. Aynı sebeple 5 node'lu bir cluster 2 node kaybını tolere eder. 4 node'lu bir cluster da yalnızca 1 kaybı tolere eder (çoğunluk 3), bu yüzden cluster'lar tek sayıda node ile kurulur.

#### Log replication

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader, term 3
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: SET x=5
    L->>L: log'a ekle, index 7, term 3
    par paralel replication
        L->>F1: AppendEntries prevIndex=6 prevTerm=3 entry=7
        L->>F2: AppendEntries prevIndex=6 prevTerm=3 entry=7
    end
    F1-->>L: success
    Note over L: 3 node'dan 2'si yazdı, çoğunluk tamam
    L->>L: commitIndex=7, state machine'e uygula
    L-->>C: OK
    F2-->>L: success, geç geldi
    L->>F1: sonraki heartbeat commitIndex=7
    L->>F2: sonraki heartbeat commitIndex=7
    Note over F1,F2: Follower'lar da 7'yi state machine'e uygular
```

- Her `AppendEntries` bir önceki girdinin index ve term'ini taşır (`prevLogIndex`, `prevLogTerm`). Follower'ın log'u bu noktada uyuşmuyorsa isteği reddeder. Leader o follower için geriye giderek uyuşan noktayı bulur ve follower'daki çakışan girdilerin üzerine yazar. Bu **log matching** özelliğini sağlar: iki log aynı index'te aynı term'li girdiye sahipse o noktaya kadar tamamen aynıdır.
- Bir girdi, mevcut term'in leader'ı tarafından çoğunluğa kopyalandığında **committed** olur. Committed girdi asla kaybolmaz.
- İnce bir nokta: leader, *önceki term'lerden* kalan girdileri sadece kopya sayarak commit edemez. Önce kendi term'inden bir girdiyi commit etmesi gerekir, eski girdiler onunla birlikte dolaylı olarak commit olur. Makalenin 8. şekli, bu kural olmasaydı committed sanılan bir girdinin nasıl üzerine yazılabileceğini gösterir.

#### Okumalar da consensus gerektirir

Leader'dan okumak otomatik olarak linearizable değildir. Leader, partition'ın azınlık tarafında kalmış ve yerine yeni bir leader seçilmiş olabilir. Haberi olmadan eski veriyi döndürür. Çözümler:

- **Log üzerinden okuma:** Okumayı da log'a girdi olarak eklemek. Doğru ama pahalı.
- **ReadIndex:** Leader o anki `commitIndex`'i not eder, çoğunluğa bir heartbeat turu atarak hâlâ leader olduğunu doğrular, state machine bu index'e ulaşınca okumayı yapar. etcd linearizable okumaları bu yöntemle yapar. Diske yazma gerekmez ama bir network round-trip gerekir.
- **Lease read:** Leader, son başarılı heartbeat'ten itibaren election timeout'tan kısa bir süre boyunca başka bir leader seçilemeyeceğini varsayar ve bu sürede çoğunluğa danışmadan okur. TiKV ve CockroachDB (range lease) bu yaklaşımı kullanır. Güvenliği saatlerin *hızlarının* (drift) sınırlı olmasına dayanır. Süreler her node'da monotonic saatle ölçüldüğü için mutlak saat farkı değil, saatlerin ne kadar farklı hızda aktığı önemlidir. Bu sınır aşılırsa (ör. uzun bir VM pause) eski leader lease'inin hâlâ geçerli olduğunu sanıp eski veri döndürebilir.

#### Log compaction ve membership

Log sınırsız büyüyemez. Raft makalesindeki ana çözüm **snapshot**'tır: state machine'in o anki durumu diske yazılır ve o noktaya kadarki log girdileri silinir. Çok geride kalmış bir follower'a leader log yerine snapshot gönderir (`InstallSnapshot`). Büyük state'lerde snapshot almak I/O ve bellek baskısı yaratır, bu yüzden snapshot sıklığı ayarlanabilir bir parametredir.

Cluster'a node eklemek veya çıkarmak da consensus gerektirir. Bütün node'lar konfigürasyonu aynı anda değiştiremeyeceği için eski ve yeni çoğunluğun aynı anda iki ayrı leader seçmesi mümkün olabilir. Raft bunu ya iki aşamalı "joint consensus" ile ya da (Ongaro'nun tezindeki) her seferinde tek node değiştirme yöntemiyle çözer.

#### Raft'ı kim kullanıyor?

etcd (Kubernetes'in tüm durumu), Consul, CockroachDB, TiKV, YugabyteDB ve Kafka'nın ZooKeeper'ın yerine geçen KRaft modu Raft tabanlıdır. Kafka 4.0 ile ZooKeeper desteği tamamen kaldırıldı. MongoDB'nin replica set protokolü (protocol version 1) Raft'tan esinlenmiştir. ZooKeeper ise kendi protokolü olan Zab'ı kullanır.

#### Multi-Raft

Tek bir Raft grubunda tüm yazmalar tek leader'dan geçer, bu da throughput'u o leader'ın kapasitesiyle sınırlar. Büyük sistemler veriyi range veya region'lara böler ve her parça için ayrı bir Raft grubu çalıştırır. CockroachDB, TiKV ve YugabyteDB bu modeli kullanır. Leader'lar node'lara dağıtılarak yük yayılır. Birden fazla grubu ilgilendiren transaction'lar için gruplar arası bir commit protokolü (2PC benzeri) gerekir.

### Paxos

Lamport'un *The Part-Time Parliament* makalesi 1990'da dergiye gönderildi ama ancak 1998'de ACM TOCS'ta yayımlandı. Hayali bir Yunan adası parlamentosu üzerinden anlatıldığı için uzun süre anlaşılmadı. Lamport 2001'de *Paxos Made Simple* ile algoritmayı sade dille yeniden anlattı.

Üç rol vardır: **proposer** (değer önerir), **acceptor** (oy verir) ve **learner** (sonucu öğrenir). Bir node birden fazla rolü üstlenebilir. Tek bir değer için (single-decree Paxos) iki faz çalışır:

1. **Prepare / Promise:** Proposer benzersiz ve artan bir `n` numarası seçip acceptor'lara `prepare(n)` gönderir. Acceptor, daha önce `n`'den büyük bir prepare'e söz vermediyse "n'den küçük hiçbir öneriyi kabul etmeyeceğim" diye söz verir ve daha önce kabul ettiği en yüksek numaralı öneriyi (varsa) cevaba ekler.
2. **Accept / Accepted:** Proposer çoğunluktan söz aldıysa `accept(n, v)` gönderir. `v`, cevaplarda gelen en yüksek numaralı önerinin değeridir. Hiçbiri yoksa proposer kendi değerini seçebilir. Acceptor'lar sözlerini bozmuyorsa kabul eder. Çoğunluk kabul ettiğinde değer seçilmiştir.

1. fazdaki "daha önce kabul edilmiş değeri devral" kuralı, bir kez seçilmiş bir değerin sonraki turlarda değişmemesini sağlar.

**Multi-Paxos:** Her log girdisi için iki fazı tekrarlamak pahalıdır. Multi-Paxos'ta sabit bir leader 1. fazı bir kez çalıştırır ve sonraki girdiler için yalnızca 2. fazı kullanır. Bu, Raft'ın "leader append" modeline çok yakındır. Temel fark: Raft'ta log'da boşluk olmaz ve leader seçimi log'u en güncel olanla sınırlanır. Multi-Paxos varyantlarında farklı slot'lar farklı sırada seçilebilir ve yeni leader boşlukları doldurmak zorundadır.

Google Chubby (Burrows, OSDI 2006) ve Spanner Paxos kullanır. Google ekibinin *Paxos Made Live* (Chandra, Griesemer, Redstone, PODC 2007) makalesi, algoritmanın makaledeki hâli ile üretimde çalışan bir sistem arasındaki farkı (disk bozulması, membership değişikliği, snapshot, test) anlatır ve okunmaya değer.

### Byzantine fault tolerance

Raft ve Paxos node'ların çökebileceğini ama yalan söylemeyeceğini varsayar. Kötü niyetli veya bozuk node'ları tolere etmek için Byzantine fault tolerant (BFT) algoritmalar gerekir. PBFT (Castro & Liskov, OSDI 1999) f tane Byzantine node'u tolere etmek için `N ≥ 3f + 1` node ister (crash toleransında `2f + 1` yeterlidir). Mesaj sayısı node sayısının karesiyle büyür. Tendermint ve HotStuff gibi daha yeni algoritmalar blockchain sistemlerinde kullanılır. Tek bir organizasyonun kontrol ettiği sistemlerde crash fault tolerance genelde yeterlidir.

### Mesaj ve gecikme karşılaştırması

| Algoritma | Normal durumda commit gecikmesi | Not |
|---|---|---|
| Raft / Multi-Paxos | Client → leader → çoğunluk → leader: leader açısından 1 round-trip | Tüm yazmalar leader'dan geçer |
| Fast Paxos | Çakışma yoksa client doğrudan acceptor'lara yazar, bir mesaj gecikmesi kazanılır | Daha büyük quorum gerekir, çakışmada yavaşlar |
| EPaxos | Leader yok. Birbirine dokunmayan komutlar en yakın replica üzerinden 1 round-trip | Çakışan komutlarda ek tur |
| PBFT | Üç faz, O(N²) mesaj | Byzantine tolerans |

---

## 10. Idempotency, exactly-once ve outbox

### Exactly-once delivery yok, effectively-once processing var

**Two Generals problemi** (Akkoyunlu, Ekanadham ve Huber 1975'te tanımladı, Jim Gray 1978'de bu adı verdi): güvenilmez bir kanal üzerinden iki taraf, sonlu sayıda mesajla bir eylem üzerinde kesin olarak anlaşamaz. Her onay mesajı da kaybolabilir ve onun onayı da.

Mesajlaşmaya çevirisi: gönderici, mesajın işlenip işlenmediğini ancak bir onay ile öğrenir. Onay kaybolursa iki seçenek vardır:

- Tekrar gönderme: mesaj kaybolmuş olabilir → **at-most-once** (kayıp olabilir).
- Tekrar gönder: mesaj zaten işlenmiş olabilir → **at-least-once** (tekrar olabilir).

Ağ üzerinden "exactly-once delivery" bu yüzden garanti edilemez. Doğru ifade:

> **Effectively-once processing = at-least-once delivery + idempotent işleme (deduplication)**

Kafka'nın "exactly-once semantics" özelliği (KIP-98, Kafka 0.11, 2017) idempotent producer ve transaction'larla Kafka'dan oku → işle → Kafka'ya yaz zincirini atomik yapar. Ama işleme sırasında Kafka dışına bir yan etki (HTTP çağrısı, başka bir veritabanına yazma) varsa o yan etki tekrar edebilir ve idempotent olması gerekir. "Exactly-once" iddiası gördüğünde hangi sınırlar içinde geçerli olduğunu sor.

**Idempotent operasyon:** Bir kez uygulamakla birden çok kez uygulamak aynı sonucu verir. `SET status = 'paid'` idempotent'tir. `balance = balance - 100` değildir. Idempotent olmayan bir operasyonu idempotent yapmanın genel yolu ona **benzersiz bir kimlik** vermek ve bu kimliği daha önce işleyip işlemediğini kaydetmektir.

### Idempotency key: insert-first deseni

Client her mantıksal istek için benzersiz bir anahtar üretir (ör. UUID) ve tüm retry'larda aynı anahtarı gönderir. Stripe bu deseni `Idempotency-Key` header'ı ile popülerleştirdi ve anahtarlar en az 24 saat saklanır. IETF'in httpapi çalışma grubunda bu header'ı standartlaştıran bir taslak var ([API Tasarım Derinliği](api-tasarim-derinligi.md#1--idempotency--en-kritik-konu)).

Yaygın ama **yanlış** uygulama önce kontrol edip sonra yazmaktır:

```ts
// ❌ Check-then-act: iki eşzamanlı istek ikisi de "yok" görür
const existing = await idem.findOne({ key });
if (existing) return existing.response;
await chargeCard(input); // iki kez çalışabilir
await idem.insertOne({ key, response });
```

İki retry aynı anda gelirse ikisi de `findOne`'dan boş döner ve ikisi de işi yapar. Doğru yaklaşım yarışı veritabanının **unique index**'ine çözdürmektir: önce anahtarı eklemeye çalış, ekleyebilen işi yapar.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as MongoDB
    C->>A: POST /orders, Idempotency-Key k1
    A->>DB: insertOne key=k1 status=pending
    alt ilk istek
        DB-->>A: OK
        A->>DB: transaction: order yaz + k1 status=done, response
        A-->>C: 201 orderId=42
    else aynı key zaten var
        DB-->>A: E11000 duplicate key
        A->>DB: findOne key=k1
        alt status=done ve body aynı
            A-->>C: kayıtlı cevabı tekrar döndür, 201 orderId=42
        else status=pending
            A-->>C: 409, ilk istek hâlâ işleniyor
        else body farklı
            A-->>C: 422, aynı key farklı istekle kullanılmış
        end
    end
```

MongoDB client'ı her operasyon için bir üst süre ile kurulur. Böylece her veritabanı çağrısı timeout'lu olur:

```ts
import { MongoClient } from 'mongodb';

export const client = new MongoClient(process.env.MONGO_URI ?? '', {
  timeoutMS: 2_000, // her operasyon için toplam süre sınırı (CSOT)
  serverSelectionTimeoutMS: 2_000,
  connectTimeoutMS: 2_000,
});
```

Idempotency kaydını alan kısım:

```ts
import { createHash } from 'node:crypto';
import { MongoServerError, type Collection } from 'mongodb';

export interface StoredResponse {
  status: number;
  body: unknown;
}

export interface IdemRecord {
  callerId: string; // x-caller-service veya kullanıcı id
  key: string; // Idempotency-Key header
  requestHash: string;
  status: 'pending' | 'done';
  response?: StoredResponse;
  lockedUntil: Date;
  createdAt: Date;
}

// Production index'leri (Atlas UI, docs/indexes.md):
//   { callerId: 1, key: 1 }  unique  -> yarışı DB çözer
//   { createdAt: 1 }         TTL, expireAfterSeconds: 86400

export type Acquire =
  | { kind: 'acquired' }
  | { kind: 'replay'; response: StoredResponse }
  | { kind: 'in_progress' } // 409
  | { kind: 'mismatch' }; // 422

const DUPLICATE_KEY = 11000;
const LOCK_MS = 30_000;

export function hashBody(body: unknown): string {
  // Not: JSON.stringify anahtar sırasına duyarlıdır. Gerçek sistemde
  // body'yi kanonik hâle getirerek (anahtarları sıralayarak) hash'le.
  return createHash('sha256').update(JSON.stringify(body)).digest('hex');
}

export async function acquire(
  col: Collection<IdemRecord>,
  callerId: string,
  key: string,
  requestHash: string,
): Promise<Acquire> {
  const now = new Date();
  const lockedUntil = new Date(now.getTime() + LOCK_MS);
  try {
    await col.insertOne({
      callerId, key, requestHash, status: 'pending',
      lockedUntil, createdAt: now,
    });
    return { kind: 'acquired' };
  } catch (err) {
    const dup = err instanceof MongoServerError && err.code === DUPLICATE_KEY;
    if (!dup) throw err;
  }

  // Önceki işleyici çöktüyse kilidin süresi dolmuştur: atomik devral.
  const taken = await col.findOneAndUpdate(
    {
      callerId, key, requestHash,
      status: 'pending', lockedUntil: { $lt: now },
    },
    { $set: { lockedUntil } },
    { projection: { _id: 1 } },
  );
  if (taken) return { kind: 'acquired' };

  const doc = await col.findOne(
    { callerId, key },
    { projection: { requestHash: 1, status: 1, response: 1 } },
  );
  if (!doc) return { kind: 'in_progress' }; // TTL ile silinmiş, nadir
  if (doc.requestHash !== requestHash) return { kind: 'mismatch' };
  if (doc.status === 'done' && doc.response) {
    return { kind: 'replay', response: doc.response };
  }
  return { kind: 'in_progress' };
}
```

İşin kendisi ve idempotency kaydının `done` yapılması **aynı transaction**'da olur. Böylece "iş yapıldı ama cevap kaydedilmedi" durumu oluşmaz:

```ts
import type { MongoClient } from 'mongodb';
import { randomUUID } from 'node:crypto';

interface Order {
  _id: string;
  callerId: string;
  idempotencyKey: string;
  sku: string;
  qty: number;
  version: number;
}

export async function createOrder(
  client: MongoClient,
  callerId: string,
  key: string,
  input: { sku: string; qty: number },
): Promise<StoredResponse> {
  const db = client.db('shop');
  const idem = db.collection<IdemRecord>('idempotency_keys');
  const state = await acquire(idem, callerId, key, hashBody(input));
  if (state.kind === 'replay') return state.response;
  if (state.kind === 'in_progress') return { status: 409, body: null };
  if (state.kind === 'mismatch') return { status: 422, body: null };

  let response: StoredResponse | undefined;
  try {
    await client.withSession((session) =>
      session.withTransaction(async () => {
        const orderId = randomUUID();
        await db.collection<Order>('orders').insertOne(
          { _id: orderId, callerId, idempotencyKey: key, ...input,
            version: 1 },
          { session },
        );
        response = { status: 201, body: { orderId } };
        await idem.updateOne(
          { callerId, key },
          { $set: { status: 'done', response } },
          { session },
        );
      }),
    );
  } catch (err) {
    // İş commit olmadı: kaydı sil ki client aynı key ile tekrar denesin.
    await idem.deleteOne({ callerId, key, status: 'pending' });
    throw err;
  }
  if (!response) throw new Error('transaction cevap üretmedi');
  return response;
}
```

İki önemli ayrıntı:

1. **"Devralma" adımı da yavaş-ölü belirsizliğinden kurtulamaz.** İlk işleyici ölmemiş, sadece 30 saniyeden uzun bir GC pause'a girmiş olabilir. O zaman iki işleyici aynı işi yapar. Bu yüzden iş verisinde de doğal bir benzersizlik olmalı: `orders` koleksiyonunda `{ callerId: 1, idempotencyKey: 1 }` unique index'i, ikinci transaction'ın commit'ini engeller. Bu index'in eksik olması gerçek bir veri bütünlüğü açığıdır, `docs/indexes.md`'de listelenmelidir.
2. **Dış yan etkiler** (kart çekmek, e-posta göndermek) transaction'a dahil edilemez. Ödeme sağlayıcısına da aynı idempotency key'i (veya ondan türetilmiş bir anahtarı) göndermek gerekir. Sağlayıcı idempotency desteklemiyorsa outbox ile asenkron ve deduplikasyonlu çağrı yapılır.

### Idempotency kaydının saklama süresi

| Kullanım | Tipik saklama |
|---|---|
| Form gönderimi / çift tıklama | Dakikalar |
| Ödeme API'si | Client'ın en uzun retry penceresi kadar. Stripe en az 24 saat saklar. |
| Webhook alıcısı | Sağlayıcının retry penceresi kadar (event id ile deduplikasyon) |
| Arka plan job'u | Job id + durum tablosu, job tamamlanana kadar ve biraz fazlası |

Saklama süresi, client'ın aynı anahtarla tekrar deneyebileceği en uzun süreden kısa olursa koruma sessizce ortadan kalkar.

### Dual write problemi ve transactional outbox

Bir siparişi veritabanına yazıp ardından Kafka'ya `OrderPaid` event'i göndermek masum görünür:

```ts
// ❌ Dual write: iki sistem arasında atomiklik yok
await orders.updateOne({ _id }, { $set: { status: 'paid' } });
await producer.send({ topic: 'orders', messages: [event] }); // çökerse?
```

DB yazması başarılı olup process Kafka'ya göndermeden çökerse event kaybolur. Sırayı ters çevirirsen event gönderilir ama DB yazması başarısız olabilir. İki sistem arasında ortak bir transaction yok ([Anti-Pattern Kataloğu #7](anti-pattern-katalogu.md#7-dual-write-distributed-systems)).

**Transactional outbox** deseni event'i ayrı bir sisteme değil, aynı veritabanındaki bir `outbox` tablosuna/koleksiyonuna, iş verisiyle **aynı transaction'da** yazar. Ayrı bir **relay** süreci outbox'ı okuyup broker'a yayınlar.

```mermaid
sequenceDiagram
    participant S as Order service
    participant DB as MongoDB
    participant R as Outbox relay
    participant K as Kafka
    participant C as Consumer
    S->>DB: transaction başlat
    S->>DB: order status=paid, version 3→4
    S->>DB: outbox insert eventId, aggregateId, version=4
    S->>DB: commit, ikisi birlikte veya hiçbiri
    loop her 200 ms veya change stream
        R->>DB: publishedAt=null olanları oku, 100'lük batch
        R->>K: send, key=aggregateId
        K-->>R: ack
        R->>DB: updateMany publishedAt=now, _id $in batch
    end
    Note over R,K: ack ile işaretleme arasında çökerse batch tekrar gider
    K->>C: OrderPaid v4, en az bir kez
    C->>C: version kontrolü ile idempotent uygula
    C->>K: offset commit, iş bittikten sonra
```

Outbox'a yazma:

```ts
import type { MongoClient } from 'mongodb';
import { randomUUID } from 'node:crypto';

export interface OutboxEvent {
  _id: string; // eventId: consumer tarafında deduplikasyon
  aggregateId: string; // Kafka key: aynı entity aynı partition'a
  version: number; // entity'nin bu event sonrası versiyonu
  type: 'OrderPaid';
  payload: { orderId: string; status: 'paid' };
  createdAt: Date;
  publishedAt: Date | null;
}

interface OrderDoc {
  _id: string;
  status: 'pending' | 'paid';
  version: number;
}

export class ConcurrencyError extends Error {}

export async function markPaid(
  client: MongoClient,
  orderId: string,
  expectedVersion: number,
): Promise<void> {
  const db = client.db('shop');
  await client.withSession((session) =>
    session.withTransaction(async () => {
      // Optimistic concurrency: version eşleşmezse başkası değiştirmiş.
      const order = await db.collection<OrderDoc>('orders')
        .findOneAndUpdate(
          { _id: orderId, version: expectedVersion, status: 'pending' },
          { $set: { status: 'paid' }, $inc: { version: 1 } },
          { session, returnDocument: 'after', projection: { version: 1 } },
        );
      if (!order) throw new ConcurrencyError(orderId);

      await db.collection<OutboxEvent>('outbox').insertOne(
        {
          _id: randomUUID(),
          aggregateId: orderId,
          version: order.version,
          type: 'OrderPaid',
          payload: { orderId, status: 'paid' },
          createdAt: new Date(),
          publishedAt: null,
        },
        { session },
      );
    }),
  );
}
```

Relay (tek sorgu ile batch okur, tek `updateMany` ile işaretler, döngüde sorgu yok):

```ts
import type { Collection } from 'mongodb';
import { setTimeout as sleep } from 'node:timers/promises';
import { fullJitterMs } from './backoff.js';

export interface Producer {
  send(
    messages: { key: string; value: string }[],
    signal: AbortSignal,
  ): Promise<void>;
}

// Index: { publishedAt: 1, createdAt: 1 }
export async function relayOnce(
  outbox: Collection<OutboxEvent>,
  producer: Producer,
  batchSize = 100,
): Promise<number> {
  const batch = await outbox
    .find({ publishedAt: null })
    .sort({ createdAt: 1 })
    .limit(batchSize)
    .toArray();
  if (batch.length === 0) return 0;

  await producer.send(
    batch.map((e) => ({
      key: e.aggregateId,
      value: JSON.stringify({
        eventId: e._id, type: e.type,
        version: e.version, payload: e.payload,
      }),
    })),
    AbortSignal.timeout(5_000),
  );
  // Buraya gelmeden çökersek batch tekrar gönderilir: at-least-once.
  await outbox.updateMany(
    { _id: { $in: batch.map((e) => e._id) } },
    { $set: { publishedAt: new Date() } },
  );
  return batch.length;
}

/** stop sinyali gelince biten, await edilebilir relay döngüsü. */
export async function runRelay(
  outbox: Collection<OutboxEvent>,
  producer: Producer,
  stop: AbortSignal,
): Promise<void> {
  let failures = 0;
  while (!stop.aborted) {
    let waitMs = 0;
    try {
      const sent = await relayOnce(outbox, producer);
      failures = 0;
      if (sent === 0) waitMs = 200;
    } catch (err) {
      console.error({ msg: 'outbox relay failed', err });
      waitMs = fullJitterMs(failures, 100, 10_000);
      failures = Math.min(failures + 1, 30);
    }
    if (waitMs > 0) {
      await sleep(waitMs, undefined, { signal: stop }).catch(() => {});
    }
  }
}
```

Relay için dikkat edilecekler:

- **Aynı anda tek relay.** İki relay instance'ı aynı batch'i okursa her mesaj iki kez gider (idempotent consumer bunu tolere eder) ama daha önemlisi sıra bozulabilir. Relay'i lease tabanlı leader election ile tek aktif instance'a indir veya outbox'ı aggregateId hash'ine göre bölüp her parçayı bir instance'a ver.
- **Polling yerine CDC.** Debezium gibi bir CDC aracı veritabanının replication log'unu (MongoDB change stream, Postgres WAL) okuyarak outbox'ı yayınlayabilir. Polling gecikmesini ve outbox sorgularının yükünü ortadan kaldırır.
- **Temizlik.** Yayınlanmış satırlar TTL index'i (ör. `publishedAt` üzerinde 7 gün) veya periyodik toplu silme ile temizlenir.

### Consumer: idempotent uygulama (version ile)

Relay at-least-once gönderir, Kafka consumer'ı da rebalance sonrası aynı mesajı tekrar alabilir. Consumer'ın tekrar eden ve sırası karışmış mesajları tolere etmesi gerekir. Mesaj entity'nin tam durumunu ve version'ını taşıyorsa en basit yöntem **koşullu upsert**'tir:

```ts
import { MongoServerError, type Collection } from 'mongodb';

export interface OrderView {
  _id: string; // aggregateId
  status: string;
  version: number;
}

export interface OrderEvent {
  eventId: string;
  aggregateId: string;
  version: number;
  payload: { status: string };
}

export async function applyEvent(
  views: Collection<OrderView>,
  evt: OrderEvent,
): Promise<'applied' | 'stale'> {
  try {
    const res = await views.updateOne(
      { _id: evt.aggregateId, version: { $lt: evt.version } },
      { $set: { status: evt.payload.status, version: evt.version } },
      { upsert: true },
    );
    return res.modifiedCount + res.upsertedCount > 0 ? 'applied' : 'stale';
  } catch (err) {
    // Aynı veya daha yeni version zaten var: filtre eşleşmedi, upsert
    // aynı _id ile insert denedi. Bu bir hata değil, tekrar/eski mesaj.
    if (err instanceof MongoServerError && err.code === 11000) {
      return 'stale';
    }
    throw err;
  }
}
```

Bu yöntem, eski bir mesajın yeni durumu ezmesini de engeller. Event'ler durumu değil **değişikliği** taşıyorsa (ör. "bakiyeye 100 ekle") her mesajın tam olarak bir kez uygulanması gerekir. O zaman **inbox** deseni kullanılır: işlenen `eventId`'ler unique `_id` ile bir `inbox` koleksiyonuna, iş verisiyle aynı transaction'da yazılır. Duplicate key hatası "bu mesaj zaten işlendi" demektir.

```ts
// Inbox: eventId unique. Insert ve iş aynı transaction'da.
await client.withSession((session) =>
  session.withTransaction(async () => {
    await inbox.insertOne(
      { _id: evt.eventId, processedAt: new Date() },
      { session },
    );
    await balances.updateOne(
      { _id: evt.aggregateId },
      { $inc: { amount: evt.payload.delta } },
      { session },
    );
  }),
); // 11000 gelirse: zaten işlenmiş, ack et.
```

### Hata sınıflandırma, retry ve DLQ

Consumer'ın her hatada aynı davranması yanlıştır. Hatalar iki gruba ayrılır:

| Tür | Örnek | Davranış |
|---|---|---|
| **Retryable (geçici)** | Timeout, bağlantı hatası, 503, write conflict | Backoff ile tekrar dene |
| **Permanent (kalıcı)** | Şema hatası, doğrulama hatası, bulunamayan referans | Tekrar denemek işe yaramaz, doğrudan DLQ |

```ts
export class PermanentError extends Error {}

export type Decision = 'ack' | 'retry' | 'dlq';

const MAX_ATTEMPTS = 5;

export async function handleMessage(
  evt: OrderEvent,
  attempt: number, // retry topic header'ından
  views: Collection<OrderView>,
): Promise<Decision> {
  try {
    await applyEvent(views, evt);
    return 'ack';
  } catch (err) {
    if (err instanceof PermanentError) return 'dlq';
    return attempt + 1 >= MAX_ATTEMPTS ? 'dlq' : 'retry';
  }
}
```

Bu kararı çağıran döngünün kuralları:

- Offset **ancak** `ack` sonrası veya mesaj DLQ'ya (ya da retry topic'ine) başarıyla yazıldıktan sonra commit edilir. Önce commit edip sonra işlemek at-most-once'tır ve çökmede mesaj kaybolur.
- `retry` kararında mesaj, deneme sayısı artırılmış hâlde gecikmeli bir retry topic'ine gönderilir veya partition kısa süre duraklatılır. Aynı partition'da sıradaki mesajları bloklamamak için retry topic yaygın tercihtir. Ama bu durumda aynı entity'nin sonraki mesajları önce işlenebilir. Version kontrolü bu yüzden önemlidir.
- DLQ mesajı orijinal payload'u, hata sebebini, deneme sayısını ve kaynak topic/partition/offset bilgisini taşır. DLQ izlenir ve alarm üretir, yoksa sessiz bir çöp kutusuna dönüşür.

---

## 11. Split-brain, distributed lock ve fencing token

### Split-brain nedir?

Bir cluster'da iki node aynı anda kendini leader (veya kilidin sahibi) sanırsa **split-brain** oluşur. İkisi de yazma kabul eder ve veri çatallanır. Sebep her zaman aynıdır: bir node'un "öldüğüne" timeout ile karar verildi, ama node aslında yaşıyordu (bölüm 3).

Consensus tabanlı sistemler aynı term'de iki leader'ı çoğunluk kuralıyla engeller. Ama sorun bitmez: eski leader, yeni leader seçildiğini **henüz bilmiyor** olabilir. Bu node, başka bir sisteme (veritabanı, dosya deposu) yazmaya devam ederse o sistem iki leader'dan da yazma alır.

### Lock ile korunan kaynak neden yine bozulabilir?

Martin Kleppmann'ın Şubat 2016 tarihli [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) yazısındaki senaryo:

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock servisi
    participant B as Client B
    participant S as Storage
    A->>L: lock al
    L-->>A: OK, lease 10 sn
    Note over A: GC pause, 15 sn
    Note over L: lease süresi doldu
    B->>L: lock al
    L-->>B: OK, lease 10 sn
    B->>S: yaz
    Note over A: uyandı, hâlâ kilidin sahibi sanıyor
    A->>S: yaz
    Note over S: İki yazar da kabul edildi, veri bozuldu
```

Client A'nın "lease'im hâlâ geçerli mi?" diye kontrol etmesi de çözüm değildir. Kontrol ile yazma arasında da pause olabilir. Pause'u client tarafında tespit etmenin güvenilir yolu yoktur.

### Fencing token

Çözüm, kontrolü **kaynağın kendisine** taşımaktır. Lock servisi her kilit verişinde **monoton artan** bir sayı (fencing token) döndürür. Client her yazmada bu token'ı gönderir. Storage, gördüğü en büyük token'ı saklar ve ondan küçük token'lı yazmaları reddeder.

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock servisi
    participant B as Client B
    participant S as Storage
    A->>L: lock al
    L-->>A: OK, token=33
    Note over A: GC pause
    Note over L: lease doldu
    B->>L: lock al
    L-->>B: OK, token=34
    B->>S: yaz, token=34
    S-->>B: OK, en büyük token artık 34
    Note over A: uyandı
    A->>S: yaz, token=33
    S-->>A: REDDEDİLDİ, 33 < 34
```

Token kaynağı bir consensus sisteminden gelmelidir. ZooKeeper'da znode'un `zxid`'si veya sequential node numarası, etcd'de anahtarın `revision`'ı bu iş için uygundur.

Storage tarafındaki kontrol, kontrol ve yazmanın **tek atomik operasyon** olmasını gerektirir. MongoDB'de koşullu `updateOne` bunu sağlar:

```ts
import type { Collection } from 'mongodb';

export interface FencedResource {
  _id: string;
  fenceToken: number;
  data: string;
}

export class StaleTokenError extends Error {}

export async function writeFenced(
  col: Collection<FencedResource>,
  id: string,
  token: number,
  data: string,
): Promise<void> {
  // Filtre ve güncelleme tek atomik işlem: kontrol ile yazma
  // arasına başka bir yazar giremez. Aynı token sahibi tekrar
  // yazabilsin diye $lte kullanılır.
  const res = await col.updateOne(
    { _id: id, fenceToken: { $lte: token } },
    { $set: { fenceToken: token, data } },
  );
  if (res.matchedCount === 0) {
    throw new StaleTokenError(`token ${token} eski, yazma reddedildi`);
  }
}
```

SQL'de aynı fikir: `UPDATE resource SET data = $1, fence_token = $2 WHERE id = $3 AND fence_token <= $2`, ardından etkilenen satır sayısına bakılır.

### Redlock tartışması

Kleppmann aynı yazıda Redis'in Redlock algoritmasını iki açıdan eleştirdi: Redlock fencing token üretmez ve güvenliği saat ve süre varsayımlarına (sınırlı ağ gecikmesi, sınırlı process pause, sınırlı saat hatası) dayanır. Redis'in yazarı Salvatore Sanfilippo (antirez) [Is Redlock safe?](http://antirez.com/news/101) yazısıyla bu varsayımların pratikte makul olduğunu savundu. Tartışmadan çıkan pratik ayrım:

- Kilit **verimlilik** için ise (aynı işi iki kez yapmamak, arada bir iki kez yapılması zararsız): tek bir Redis instance'ı üzerinde `SET key value NX PX 30000` ve değeri kontrol ederek silme yeterlidir.
- Kilit **doğruluk** için ise (iki kez yapılırsa veri bozulur): consensus tabanlı bir sistem (etcd, ZooKeeper) ve kaynak tarafında fencing token kontrolü gerekir. Veya kilide hiç ihtiyaç duymayan bir tasarım: koşullu yazma, optimistic concurrency (version alanı), unique constraint.

Sık atlanan nokta şu: korunan kaynak fencing token'ı kontrol edemiyorsa (ör. token kavramını bilmeyen üçüncü parti bir API), hiçbir distributed lock tam güvenlik sağlayamaz. O durumda işlemin kendisini idempotent yapmak gerekir.

---

## 12. CRDT: çakışmasız replike veri tipleri

### Fikir

Multi-leader ve leaderless sistemlerde replica'lar koordinasyon olmadan yazma kabul eder ve sonradan birleştirilir. Birleştirme sırasındaki çakışmayı uygulamaya bırakmak zordur. CRDT'ler (Conflict-free Replicated Data Types), birleştirme işleminin **her zaman** tanımlı ve deterministik olduğu veri tipleridir. Replica'lar aynı güncellemeleri (hangi sırayla olursa olsun) aldığında aynı duruma yakınsar. Bu özelliğe **strong eventual consistency** denir.

Formal temel Marc Shapiro, Nuno Preguiça, Carlos Baquero ve Marek Zawirski'nin 2011 çalışmalarıdır: INRIA teknik raporu *A comprehensive study of Convergent and Commutative Replicated Data Types* (Ocak 2011) ve SSS 2011'de yayımlanan *Conflict-free Replicated Data Types* makalesi.

### State-based ve operation-based

- **State-based (CvRDT, convergent):** Replica'lar tam durumlarını birbirine gönderir. `merge` fonksiyonu **commutative** (`a ⊔ b = b ⊔ a`), **associative** (`(a ⊔ b) ⊔ c = a ⊔ (b ⊔ c)`) ve **idempotent** (`a ⊔ a = a`) olmalıdır. Matematikte buna join-semilattice denir. Bu üç özellik sayesinde mesajların sırası karışabilir, tekrar edebilir, yine de sonuç aynı olur. At-least-once teslimat yeterlidir. Bedeli: durumun tamamını göndermek pahalı olabilir (delta-state CRDT'ler bunu hafifletir).
- **Operation-based (CmRDT, commutative):** Replica'lar operasyonları gönderir. Concurrent operasyonlar commutative olmalıdır. Ama teslimat katmanının her operasyonu **tam olarak bir kez** ve nedensel sırayla iletmesi gerekir. Operasyonlar genelde idempotent değildir (aynı "+1" iki kez uygulanırsa sayaç yanlış olur).

### G-Counter

Grow-only counter. Her replica yalnızca kendi elemanını artırır. Değer tüm elemanların toplamıdır. Merge eleman bazında `max` alır.

```mermaid
flowchart LR
    subgraph A1["Replica A"]
        a1["A:3 B:0 C:0<br/>değer 3"]
    end
    subgraph B1["Replica B"]
        b1["A:1 B:2 C:0<br/>değer 3"]
    end
    subgraph M["merge: eleman bazında max"]
        m1["A:max 3,1 = 3<br/>B:max 0,2 = 2<br/>C:0"]
    end
    subgraph R["Sonuç, iki tarafta da"]
        r1["A:3 B:2 C:0<br/>değer 5"]
    end
    a1 --> m1
    b1 --> m1
    m1 --> r1
```

Toplama yerine `max` kullanmanın sebebi idempotency'dir. A'nın durumu B'ye iki kez ulaşırsa `max` sonucu değiştirmez, toplama ise sayacı şişirirdi.

```ts
type NodeId = string;

export class GCounter {
  readonly #counts = new Map<NodeId, number>();
  readonly nodeId: NodeId;

  constructor(nodeId: NodeId) {
    this.nodeId = nodeId;
  }

  increment(by = 1): void {
    if (!Number.isSafeInteger(by) || by < 0) {
      throw new RangeError('G-Counter yalnızca pozitif artar');
    }
    const current = this.#counts.get(this.nodeId) ?? 0;
    this.#counts.set(this.nodeId, current + by);
  }

  value(): number {
    let sum = 0;
    for (const n of this.#counts.values()) sum += n;
    return sum;
  }

  /** Eleman bazında max: commutative, associative, idempotent. */
  merge(other: ReadonlyMap<NodeId, number>): void {
    for (const [id, n] of other) {
      const mine = this.#counts.get(id) ?? 0;
      this.#counts.set(id, Math.max(mine, n));
    }
  }

  state(): ReadonlyMap<NodeId, number> {
    return new Map(this.#counts);
  }
}

// Kullanım: sıra ve tekrar sonucu değiştirmez.
const a = new GCounter('A');
const b = new GCounter('B');
a.increment(3);
b.increment(2);
a.merge(b.state());
b.merge(a.state());
b.merge(a.state()); // tekrar: etkisiz
console.log(a.value(), b.value()); // 5 5
```

### PN-Counter

Azalmaya izin vermek için iki G-Counter kullanılır: biri artışlar (P), biri azalışlar (N). Değer `P - N`'dir. Merge iki sayacı ayrı ayrı birleştirir.

```ts
export class PNCounter {
  readonly #p: GCounter;
  readonly #n: GCounter;

  constructor(nodeId: NodeId) {
    this.#p = new GCounter(nodeId);
    this.#n = new GCounter(nodeId);
  }

  increment(by = 1): void { this.#p.increment(by); }
  decrement(by = 1): void { this.#n.increment(by); }
  value(): number { return this.#p.value() - this.#n.value(); }

  merge(other: { p: ReadonlyMap<NodeId, number>;
                 n: ReadonlyMap<NodeId, number> }): void {
    this.#p.merge(other.p);
    this.#n.merge(other.n);
  }

  state() {
    return { p: this.#p.state(), n: this.#n.state() };
  }
}
```

PN-Counter "değer sıfırın altına düşmesin" gibi bir **invariant**'ı garanti edemez. İki replica aynı anda son stoktan birer adet düşerse, merge sonrası stok -1 olur. Koordinasyonsuz yazmanın doğal sınırı budur. Bu tür kısıtlar koordinasyon (consensus, rezervasyon) gerektirir.

### LWW-Register ve veri kaybı

Last-Write-Wins register her yazmaya bir timestamp ekler. Merge'de büyük timestamp kazanır. Uygulaması en kolay CRDT'dir ve Cassandra'nın hücre seviyesindeki çakışma çözümü de budur. Ama "çakışmasız" olması "veri kaybetmez" demek değildir:

| Zaman (gerçek) | Replica A | Replica B (saati 2 sn ileride) |
|---|---|---|
| 10:00:00.000 | | `email = "eski@x.com"`, ts = 10:00:02 |
| 10:00:01.000 | `email = "yeni@x.com"`, ts = 10:00:01 | |
| Merge | | **`eski@x.com` kazanır** (ts daha büyük) |

Kullanıcı e-postasını gerçek zamanda daha sonra değiştirdi, ama B'nin saati ileride olduğu için eski değer kazandı ve yeni yazma sessizce kayboldu. Concurrent yazmalarda da biri her zaman kaybolur. LWW yalnızca kaybın kabul edilebilir olduğu (ör. "son görülme zamanı", önbellek) veya yazmaların zaten tek bir kaynaktan sıralı geldiği durumlarda güvenlidir.

### OR-Set (Observed-Remove Set)

Basit set'lerde "A ekledi, B aynı anda sildi" çakışmasının cevabı belirsizdir. OR-Set her `add` operasyonuna benzersiz bir etiket (tag) verir. `remove`, yalnızca o anda **gözlemlediği** etiketleri siler. Concurrent bir `add`'in etiketi henüz görülmediği için silinmez. Sonuç olarak OR-Set "add kazanır" (add-wins) semantiğine sahiptir.

```text
A: add("süt")  -> {süt#a1}
B: merge       -> {süt#a1}
B: remove("süt") gözlemlediği etiketler: {a1} silinir
A: add("süt")  -> {süt#a1, süt#a2}     (concurrent, B a2'yi görmedi)
merge sonrası: {süt#a2} -> "süt" set'te kalır
```

Silinen etiketlerin hatırlanması gerekir (tombstone). Bu meta veri zamanla büyür ve tüm replica'ların gördüğünden emin olunduğunda temizlenmesi (garbage collection) gerekir.

### Diğer CRDT'ler

| Tip | Ne yapar | Not |
|---|---|---|
| G-Set | Yalnızca ekleme yapılan set | En basit set |
| 2P-Set | Ekleme seti + silme seti | Silinen eleman bir daha eklenemez |
| LWW-Element-Set | Eleman başına ekleme/silme timestamp'i | LWW'nin saat riskini taşır |
| Sequence CRDT'ler (RGA, Logoot, Yjs, Automerge) | Sıralı liste ve metin | Ortak metin düzenleme |

### Üretimde CRDT

- **Riak** veri tipleri olarak counter, set, map ve register sunar.
- **Redis Enterprise Active-Active** coğrafi olarak dağıtık veritabanlarında CRDT tabanlı çakışma çözümü kullanır.
- **SoundCloud Roshi** (2014) zaman çizelgesi verisi için Redis üzerinde bir LWW-element-set uyguladı.
- **Automerge** ve **Yjs** ortak düzenleme uygulamaları için açık kaynak CRDT kütüphaneleridir.
- **Figma** 2019'daki mühendislik yazısında çok oyunculu düzenleme altyapısının CRDT'lerden esinlendiğini ama merkezi bir sunucu sıralama yaptığı için gerçek bir CRDT olmadığını anlatır. Merkezi bir otoriteniz varsa tam CRDT'nin karmaşıklığına ihtiyacınız olmayabilir.

### CRDT'nin sınırları

- **Global invariant'lar** (bakiye negatif olamaz, kullanıcı adı benzersiz olmalı) koordinasyonsuz garanti edilemez.
- **Meta veri büyümesi:** Tombstone'lar ve node başına sayaçlar zamanla büyür.
- **Semantik uyuşmazlık:** "Add kazanır" veya "son yazan kazanır" iş kuralına uymayabilir. Hangi birleştirme semantiğinin doğru olduğu bir ürün kararıdır.

---

## 13. Dağıtık transaction: 2PC, saga, TCC

Birden fazla veritabanına veya servise dokunan bir işlemin atomik olması gerektiğinde iki aile var: atomik commit protokolleri (2PC) ve telafi tabanlı iş akışları (saga, TCC).

### Two-phase commit (2PC)

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2
    Note over Co,P2: Faz 1: prepare
    Co->>P1: prepare
    Co->>P2: prepare
    P1->>P1: diske yaz, kilitleri tut
    P2->>P2: diske yaz, kilitleri tut
    P1-->>Co: yes
    P2-->>Co: yes
    Note over Co: Karar diske yazılır: COMMIT
    Note over Co,P2: Faz 2: commit
    Co->>P1: commit
    Co->>P2: commit
    P1-->>Co: ack
    P2-->>Co: ack
```

Participant "yes" dedikten sonra artık tek başına abort edemez. Coordinator'ın kararını beklemek zorundadır. Coordinator bu noktada çökerse participant'lar **kilitleri tutarak bekler** (blocking). Coordinator dönene kadar o satırlara kimse dokunamaz. Ayrıca coordinator tek hata noktasıdır ve her transaction en az iki round-trip ve birkaç fsync gerektirir.

2PC tek bir veritabanının içinde (ör. shard'lar arası) consensus ile birlikte kullanıldığında iyi çalışır: Spanner her shard'ı bir Paxos grubu olarak çalıştırır ve gruplar arasında 2PC yapar. Coordinator'ın kendisi de replike olduğu için blocking problemi büyük ölçüde ortadan kalkar. Farklı teknolojiler arasında XA ile 2PC ise pratikte nadiren tercih edilir: tüm katılımcıların XA desteklemesi gerekir ve kilitlenme sorunlarının teşhisi zordur.

**3PC** bir "pre-commit" fazı ekleyerek blocking'i önlemeye çalışır, ama sınırlı gecikme varsayar. Ağ partition'ında yine tutarsızlık üretebilir ve pratikte nadiren kullanılır.

### Saga

Hector Garcia-Molina ve Kenneth Salem'in 1987 SIGMOD makalesi *Sagas*, uzun süren bir transaction'ı her biri kendi başına commit olan **yerel transaction'lar** zincirine böler. Bir adım başarısız olursa önceki adımların etkisi **telafi edici (compensating) transaction**'larla geri alınır.

```text
T1: siparişi oluştur → T2: stoğu ayır → T3: ödemeyi al → T4: kargoyu planla
T3 başarısız → C2: stoğu serbest bırak → C1: siparişi iptal et
```

Saga'nın ACID'e göre en önemli farkı **izolasyon olmamasıdır.** Ara durumlar diğer işlemlere görünür (stok ayrılmış ama ödeme alınmamış). Bunu yönetmek için "pending" gibi semantik kilitler, işlemleri sıralamak veya ara durumu ürün tasarımına dahil etmek gerekir.

Telafi bir "undo" değil, iş anlamında ters bir işlemdir. Gönderilmiş bir e-posta geri alınamaz, ancak düzeltme e-postası gönderilebilir. Para iadesi, ödemeyi silmek değil yeni bir iade işlemi oluşturmaktır. Compensation da başarısız olabilir, bu yüzden compensation adımları idempotent ve retry edilebilir olmalıdır.

#### Orchestration

Merkezi bir orchestrator saga'nın durumunu tutar ve her adımı sırayla çağırır.

```mermaid
sequenceDiagram
    participant O as Order saga orchestrator
    participant I as Inventory
    participant P as Payment
    participant S as Shipping
    O->>I: ReserveStock
    I-->>O: StockReserved
    O->>P: ChargePayment
    P-->>O: PaymentFailed
    Note over O: Telafi başlat, ters sırada
    O->>I: ReleaseStock
    I-->>O: StockReleased
    O->>O: saga durumu: CANCELLED
```

Akış tek bir yerde okunabilir, durumu sorgulanabilir ve zaman aşımları merkezi yönetilir. Orchestrator'ın durumu kalıcı olmalıdır (çökünce kaldığı yerden devam edebilmeli). Temporal, AWS Step Functions ve Camunda bu işi yapan araçlardır. Orchestrator'ın kendisi de bir servistir ve yüksek erişilebilirlik gerektirir.

#### Choreography

Merkezi bir yönetici yoktur. Her servis bir event'e tepki olarak kendi adımını yapar ve yeni bir event yayınlar.

```mermaid
flowchart LR
    OS["Order service"] -->|OrderCreated| IS["Inventory service"]
    IS -->|StockReserved| PS["Payment service"]
    PS -->|PaymentFailed| IS2["Inventory service<br/>stoğu serbest bırak"]
    PS -->|PaymentFailed| OS2["Order service<br/>siparişi iptal et"]
    PS -->|PaymentSucceeded| SS["Shipping service"]
```

Servisler birbirini doğrudan tanımaz, bağımlılık düşüktür. Ama akışın tamamı hiçbir yerde yazılı değildir: bir siparişin neden takıldığını bulmak için birden fazla servisin loglarını birleştirmek gerekir. Adım sayısı arttıkça döngüsel event bağımlılıkları oluşabilir. Pratik kural: 2-3 adımlık basit akışlarda choreography, daha uzun ve telafi mantığı karmaşık akışlarda orchestration.

İki yaklaşımda da her adımın event yayınlaması dual write problemidir. Saga adımları outbox ile event yayınlar ve her adım idempotent'tir, çünkü mesajlar at-least-once gelir ([bölüm 10](#10-idempotency-exactly-once-ve-outbox)).

### TCC (Try-Confirm-Cancel)

Her katılımcı üç operasyon sunar: **Try** kaynağı rezerve eder (ör. stoktan 1 adet "ayrılmış" olarak işaretler), **Confirm** rezervasyonu kesinleştirir, **Cancel** rezervasyonu bırakır. Tüm Try'lar başarılıysa herkese Confirm, biri başarısızsa herkese Cancel gönderilir.

| | Saga | TCC |
|---|---|---|
| Ara durum | Görünür (adım commit olmuştur) | Rezervasyon olarak işaretli, iş anlamında henüz kesin değil |
| Geri alma | Adıma özel telafi işlemi | Cancel = rezervasyonu bırakmak |
| Katılımcı yükü | Her adım için bir işlem + bir telafi | Her katılımcı için üç operasyon + rezervasyon zaman aşımı |
| Uygun olduğu yer | Uzun süren, çok adımlı iş akışları | Kısa süreli rezervasyon gerektiren işler (stok, koltuk, bakiye blokajı) |

TCC'de dikkat: Confirm/Cancel mesajı kaybolabilir, bu yüzden rezervasyonların bir zaman aşımı olur ve Confirm/Cancel idempotent'tir. Cancel, Try'dan önce gelebilir (mesaj sırası karışırsa). Katılımcı "Try'ı hiç görmediğim bir işlem için Cancel geldi" durumunu kaydedip sonradan gelen Try'ı reddetmelidir.

### Deterministik veritabanları: Calvin

Calvin (Thomson ve diğerleri, SIGMOD 2012) farklı bir yol izler: transaction'lar önce bir consensus katmanında global bir sıraya konur, sonra tüm replica'lar bu sırayı deterministik olarak çalıştırır. Replica'lar aynı girdiyi aynı sırada işlediği için aynı sonuca varır ve 2PC'ye gerek kalmaz. Kısıtı: transaction'ın okuyacağı ve yazacağı anahtarların önceden bilinmesi gerekir. FaunaDB Calvin'den esinlenmişti.

---

## 14. Failure detection ve membership

Bölüm 3'te gördük: mükemmel bir failure detector yoktur. Pratik failure detector'lar iki özellik arasında denge kurar: **completeness** (ölü node'ları sonunda tespit etmek) ve **accuracy** (yaşayan node'ları ölü ilan etmemek).

### Heartbeat ve sabit timeout

En basit yöntem: her node belirli aralıklarla heartbeat gönderir, belirli bir süre heartbeat gelmeyen node şüpheli sayılır. Sorunu: sabit bir eşik ağın değişen koşullarına uyum sağlamaz. Yoğun saatlerde latency arttığında yanlış alarmlar başlar.

### Phi accrual failure detector

Hayashibara, Défago, Yared ve Katayama'nın 2004 SRDS makalesi *The φ Accrual Failure Detector*, ikili bir "yaşıyor/öldü" kararı yerine sürekli bir **şüphe seviyesi** üretir. Detektör geçmiş heartbeat aralıklarının dağılımını tutar (ortalama ve varyans). Son heartbeat'ten bu yana geçen süre için:

```text
φ = -log10( P_later(t_şimdi - t_son_heartbeat) )
```

`P_later(t)`, geçmiş dağılıma göre bir heartbeat'in `t` süreden daha geç gelme olasılığıdır. φ = 1 yaklaşık %10, φ = 2 yaklaşık %1, φ = 3 yaklaşık %0,1 hata olasılığına karşılık gelir. Uygulama eşiği kendi seçer. Cassandra'nın `phi_convict_threshold` varsayılanı 8'dir. Akka cluster da aynı detektörü kullanır. Avantajı: ağ yavaşladığında dağılım genişler ve detektör otomatik olarak daha toleranslı olur.

### Gossip ve SWIM

Büyük cluster'larda her node'un her node'a heartbeat göndermesi O(N²) mesaj üretir. **Gossip** protokollerinde her node periyodik olarak rastgele seçtiği birkaç node ile bildiklerini paylaşır. Bilgi salgın gibi yayılır ve O(log N) turda tüm cluster'a ulaşır.

**SWIM** (Das, Gupta, Motivala, DSN 2002) failure detection'ı ve membership yayılımını ayırır:

1. Her turda bir node rastgele bir üyeye doğrudan ping atar.
2. Cevap gelmezse k başka üyeden o node'a **dolaylı ping** atmalarını ister. Bu, aradaki tek bir kötü bağlantı yüzünden yanlış alarmı azaltır.
3. Yine cevap yoksa node "şüpheli" ilan edilir ve bu bilgi gossip mesajlarına eklenerek yayılır. Şüpheli node, yaşadığını yayarak itiraz edebilir.

HashiCorp'un `memberlist` kütüphanesi (Serf ve Consul'un temelinde) SWIM'in geliştirilmiş bir varyantını uygular.

### Membership için consensus

Gossip tabanlı membership eventually consistent'tır: farklı node'lar kısa süre farklı üye listeleri görebilir. Bu, yük dağıtımı için genelde yeterlidir. Ama "bu shard'ın sahibi kim?" gibi kesin cevap gereken kararlar için membership consensus sistemi üzerinde tutulur (etcd, ZooKeeper). Kubernetes node ve pod durumunu etcd'de saklar. Kafka KRaft controller'ları broker membership'ini Raft log'unda tutar.

---

## 15. Retry, backoff, circuit breaker ve backpressure

### Retry ne zaman güvenli?

Retry bölüm 3'teki belirsizliğin doğrudan sonucudur: cevap gelmediyse tekrar denemek isteriz. Ama iki şart var:

1. **Operasyon idempotent olmalı.** `GET`, `PUT`, `DELETE` tanım gereği idempotent'tir. `POST` ancak bir idempotency key ile idempotent hâle getirilirse retry edilir. Aksi hâlde timeout sonrası retry, senaryo 4'teki çift ödemeyi üretir.
2. **Hata geçici olmalı.** `400 Bad Request` veya doğrulama hatası tekrar denemekle düzelmez. `503`, `429`, bağlantı hatası ve timeout geçici olabilir.

### Retry storm ve katmanlı retry

Bir bağımlılık zorlanmaya başladığında retry'lar yükü artırır ve sistemi toparlanamaz hâle getirebilir. Katmanlı mimarilerde etki çarpılır: her katman 3 kez retry ederse (toplam 4 deneme), 5 katmanlı bir zincirde en alttaki servis en kötü durumda `4^5 = 1024` kat yük görür.

```mermaid
flowchart TB
    subgraph Storm["Jitter olmadan: senkron dalgalar"]
        direction LR
        F1["t=0<br/>1000 istek hata alır"] --> F2["t=100ms<br/>1000 retry aynı anda"]
        F2 --> F3["t=300ms<br/>1000 retry aynı anda"]
        F3 --> F4["Servis her dalgada<br/>yeniden boğulur"]
    end
    subgraph Jitter["Full jitter ile: yayılmış yük"]
        direction LR
        J1["t=0<br/>1000 istek hata alır"] --> J2["retry'lar 0 ile cap arasına<br/>rastgele dağılır"]
        J2 --> J3["Servis düzgün bir akış görür<br/>ve toparlanır"]
    end
```

Bu yüzden kurallar:

- Retry'ı zincirin **tek bir katmanında** yap (genelde en dıştaki veya en içteki), her katmanda değil.
- Toplam deneme sayısını sınırla ve bir **retry budget** kullan (ör. retry'lar normal isteklerin %10'unu geçmesin). gRPC'nin retry throttling'i ve AWS SDK'larındaki retry quota bu fikri uygular.
- Sunucu `Retry-After` header'ı gönderiyorsa ona uy.

### Exponential backoff ve full jitter

Marc Brooker'ın AWS Architecture Blog'daki Mart 2015 tarihli [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) yazısı farklı stratejileri simülasyonla karşılaştırdı. Sadece exponential backoff, client'lar aynı anda başladığında retry'ların hâlâ dalgalar hâlinde gelmesini engellemez. Rastgelelik (jitter) eklemek dalgaları dağıtır. Yazıdaki seçenekler:

| Strateji | Bekleme süresi |
|---|---|
| Exponential | `min(cap, base * 2^attempt)` |
| Full jitter | `random(0, min(cap, base * 2^attempt))` |
| Equal jitter | `temp/2 + random(0, temp/2)`, `temp = min(cap, base * 2^attempt)` |
| Decorrelated jitter | `min(cap, random(base, önceki_bekleme * 3))` |

Yazının simülasyonunda full jitter ve decorrelated jitter en az toplam işi ve en kısa tamamlanma süresini verdi, equal jitter belirgin şekilde geride kaldı. Jitter'ın cap'ten **sonra** uygulanması önemlidir: önce `min(cap, ...)` hesaplanır, sonra `[0, o değer]` aralığından rastgele seçilir. Ters sırada (önce jitter, sonra cap) yaparsan büyük attempt'lerde bekleme süreleri cap değerinde yığılır ve jitter ortadan kalkar.

```ts
// backoff.ts
import { randomInt } from 'node:crypto';
import { setTimeout as sleep } from 'node:timers/promises';

/**
 * AWS "Full Jitter": random(0, min(cap, base * 2^attempt)).
 * Jitter cap'ten SONRA uygulanır, yoksa süreler cap'te yığılır.
 */
export function fullJitterMs(
  attempt: number,
  baseMs: number,
  capMs: number,
): number {
  // 2 ** attempt büyük attempt'te Infinity olur, min() onu keser.
  const ceiling = Math.floor(Math.min(capMs, baseMs * 2 ** attempt));
  return randomInt(0, ceiling + 1); // üst sınır hariç, +1 ile dahil
}

export class HttpError extends Error {
  readonly status: number;

  constructor(status: number, message: string) {
    super(message);
    this.status = status;
  }
}

export class PermanentError extends Error {}

const RETRYABLE_STATUS = new Set([408, 429, 502, 503, 504]);

export function isRetryable(err: unknown): boolean {
  if (err instanceof PermanentError) return false;
  if (err instanceof HttpError) return RETRYABLE_STATUS.has(err.status);
  // AbortSignal.timeout -> DOMException 'TimeoutError'
  if (err instanceof DOMException) return err.name === 'TimeoutError';
  // fetch ağ hatalarında TypeError ('fetch failed') fırlatır.
  return err instanceof TypeError;
}

export interface RetryPolicy {
  maxAttempts: number; // ilk deneme dahil
  baseMs: number;
  capMs: number;
  attemptTimeoutMs: number;
}

export async function withRetry<T>(
  op: (signal: AbortSignal) => Promise<T>,
  policy: RetryPolicy,
  opts: { idempotent: boolean; deadline?: AbortSignal },
): Promise<T> {
  // İdempotent olmayan operasyon tek deneme hakkı alır.
  const max = opts.idempotent ? policy.maxAttempts : 1;
  for (let attempt = 0; ; attempt++) {
    const timeout = AbortSignal.timeout(policy.attemptTimeoutMs);
    const signal = opts.deadline
      ? AbortSignal.any([opts.deadline, timeout])
      : timeout;
    try {
      return await op(signal);
    } catch (err) {
      const last = attempt + 1 >= max;
      if (last || !isRetryable(err) || opts.deadline?.aborted) throw err;
      const delay = fullJitterMs(attempt, policy.baseMs, policy.capMs);
      await sleep(delay, undefined, { signal: opts.deadline });
    }
  }
}
```

Kullanımı: idempotency key ile `POST` güvenle retry edilir.

```ts
import { randomUUID } from 'node:crypto';
import { HttpError, withRetry } from './backoff.js';

export async function createShipment(
  orderId: string,
  deadline: AbortSignal,
): Promise<{ shipmentId: string }> {
  const key = randomUUID(); // tüm retry'larda AYNI key
  return withRetry(
    async (signal) => {
      const res = await fetch('https://shipping.internal/v1/shipments', {
        method: 'POST',
        signal,
        headers: {
          'content-type': 'application/json',
          'idempotency-key': key,
          'x-caller-service': 'order-service',
        },
        body: JSON.stringify({ orderId }),
      });
      if (!res.ok) throw new HttpError(res.status, await res.text());
      return (await res.json()) as { shipmentId: string };
    },
    { maxAttempts: 4, baseMs: 100, capMs: 2_000, attemptTimeoutMs: 1_000 },
    { idempotent: true, deadline },
  );
}
```

### Reconnect asla vazgeçmez

Uzun yaşayan bağlantılar (Kafka consumer, Redis pub/sub, WebSocket, change stream) için durum farklıdır: bağlantı koptuğunda belli bir deneme sayısından sonra vazgeçmek, servisin sessizce "zombi" hâle gelmesine yol açar. Process çalışır ama hiçbir mesaj işlemez. Bu yüzden reconnect döngüsü backoff'u cap'te tutar ama **sonsuza kadar** dener ve durumu metrik olarak yayınlar.

```ts
import { setTimeout as sleep } from 'node:timers/promises';
import { fullJitterMs } from './backoff.js';

/**
 * session(): bağlantıyı kurar ve bağlantı yaşadığı sürece bekler,
 * bağlantı kopunca resolve/reject olur. Kendi connect timeout'u olmalı.
 */
export async function reconnectForever(
  session: (stop: AbortSignal) => Promise<void>,
  stop: AbortSignal,
  baseMs = 200,
  capMs = 30_000,
): Promise<void> {
  let attempt = 0;
  while (!stop.aborted) {
    const startedAt = performance.now();
    try {
      await session(stop);
    } catch (err) {
      console.error({ msg: 'connection lost', attempt, err });
    }
    // Bağlantı uzun süre ayakta kaldıysa backoff'u sıfırla.
    if (performance.now() - startedAt > capMs) attempt = 0;
    const delay = fullJitterMs(attempt, baseMs, capMs);
    attempt = Math.min(attempt + 1, 30); // üs taşmasın, ama vazgeçme
    await sleep(delay, undefined, { signal: stop }).catch(() => {});
  }
}
```

Fonksiyon `stop` sinyali gelince döner. Böylece servisin `close()` metodu bu promise'i `await` ederek düzgün kapanabilir.

### Circuit breaker

Bir bağımlılık tamamen çöktüyse her isteğin timeout'a kadar beklemesi hem çağıranın kaynaklarını tüketir hem de toparlanmaya çalışan bağımlılığı yükler. Circuit breaker, Michael Nygard'ın *Release It!* (2007) kitabıyla yaygınlaşan bir desendir ([Release It! özeti](../mimari-tasarim/release-it-turkce.md)). Martin Fowler'ın 2014 tarihli bliki yazısı da sık atıf alır.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: hata oranı eşiği aştı
    Open --> HalfOpen: bekleme süresi doldu
    HalfOpen --> Closed: deneme istekleri başarılı
    HalfOpen --> Open: deneme isteği başarısız
    note right of Open
        İstekler bağımlılığa gitmeden
        hemen hata veya fallback alır
    end note
```

- **Closed:** İstekler normal geçer, hata oranı kayan bir pencerede ölçülür.
- **Open:** Eşik aşıldı. İstekler bağımlılığa gönderilmeden hemen başarısız olur (veya fallback döner: önbellekten eski veri, varsayılan değer).
- **Half-open:** Bekleme süresinden sonra sınırlı sayıda deneme isteği geçirilir. Başarılıysa devre kapanır.

Eşik için mutlak hata sayısı yerine oran ve minimum istek sayısı kullanılır (düşük trafikte 2 hatadan 1'i %50'dir ama anlamsızdır). Circuit breaker retry'ın tamamlayıcısıdır: retry geçici hataları, circuit breaker uzun süren hataları ele alır. Devre açıkken retry yapılmaz.

### Backpressure

Bir üretici, tüketicinin işleyebileceğinden hızlı veri gönderiyorsa fazlalık bir yerde birikir: bellekte sınırsız bir kuyrukta, Kafka lag'inde veya bekleyen promise'lerde. Sınırsız kuyruk sorunu çözmez, sadece çöküşü erteler ve latency'yi artırır (bekleyen her öğe kuyrukta zaman geçirir). **Backpressure**, tüketicinin üreticiyi yavaşlatabilmesidir.

Seçenekler:

| Strateji | Ne yapar | Örnek |
|---|---|---|
| **Sınırlı kuyruk + bekletme** | Kuyruk dolunca üretici bekler | Node.js stream'lerinde `highWaterMark` ve `write()` false döndüğünde `drain` beklemek |
| **Pull tabanlı tüketim** | Tüketici hazır olduğunda ister | Kafka consumer'ı, gRPC flow control, Reactive Streams `request(n)` |
| **Load shedding** | Kapasite aşılınca yeni istekleri hemen reddet | 429/503 döndürmek, öncelik sırasına göre düşürmek |
| **Eşzamanlılık sınırı** | Aynı anda en fazla N işlem | Semaphore, connection pool limiti |

Load shedding sezgiye ters gelir ama doğrudur: aşırı yük altında bazı isteklere hızla "hayır" demek, hepsine yavaşça zaman aşımı vermekten iyidir. Little's Law ve kuyruk teorisi bu davranışın matematiksel nedenini açıklar ([Latency & Kapasite Matematiği](latency-numbers-ve-kapasite-matematigi.md#4--kuyruk-teorisi--utilization-eğrisi)). Eşzamanlılık primitifleri için [Eşzamanlılık Primitifleri](eszamanlilik-primitifleri.md).

---

## 16. Üretim tuzakları ve doğrulama

### Sık karşılaşılan hata kaynakları

1. **Saat farkı.** LWW çakışma çözümü, lease süreleri, token geçerlilik kontrolleri ve log korelasyonu saat farkından etkilenir. Saati kullanan kodun saatin yanlış olduğunda ne yaptığını düşün.
2. **Mesaj tekrarı ve sıra bozulması.** TCP tek bir bağlantı içinde sırayı korur, ama retry, yeniden bağlanma, birden fazla bağlantı ve consumer rebalance'ları uygulama seviyesinde tekrar ve sıra bozulmasına yol açar.
3. **Process pause.** GC, VM steal time, swap ve container CPU throttling bir process'i saniyelerce durdurabilir. Lease ve lock tabanlı her mantık bu pause'larda bozulabilir (bölüm 11).
4. **fsync ve disk.** Bazı diskler ve sanallaştırma katmanları yazma önbelleğini boşaltmadan `fsync` başarılı dönebilir. Ayrıca PostgreSQL 2018'de, Linux'ta başarısız bir `fsync` sonrası tekrar denemenin hatayı gizleyebildiğini fark etti ve davranışını "fsync hatasında panic" olarak değiştirdi.
5. **TCP keepalive ≠ uygulama canlılığı.** Bağlantı açık olabilir ama karşı taraftaki uygulama kilitlenmiş olabilir. Uygulama seviyesinde heartbeat veya istek timeout'u gerekir.
6. **DNS önbelleği.** Client'lar ve ara katmanlar DNS cevaplarını TTL'den uzun süre önbelleğe alabilir. Bazı runtime'lar bağlantı havuzundaki eski IP'leri uzun süre kullanır. Failover sonrası trafiğin eski adrese gitmesi bundandır.
7. **Connection pool tükenmesi.** Yavaş bir bağımlılık havuzdaki tüm bağlantıları tutar ve servisin geri kalan istekleri de beklemeye başlar. Havuz başına timeout ve bulkhead (bağımlılık başına ayrı havuz) bunu sınırlar.
8. **Şema ve serialization uyumsuzluğu.** Rolling deploy sırasında eski ve yeni sürüm aynı anda çalışır. Mesaj formatları ileri ve geri uyumlu olmalıdır. Version alanı burada da işe yarar.

### Doğrulama araçları

| Araç | Ne yapar |
|---|---|
| **Jepsen** (Kyle Kingsbury) | Gerçek bir cluster'da ağ partition'ı, saat kayması, process kill gibi hataları ("nemesis") enjekte eder ve operasyon geçmişini tutarlılık modeline göre kontrol eder |
| **TLA+** (Lamport) | Protokolü formal olarak tanımlar ve model checker ile tüm durumları tarar. AWS, DynamoDB ve S3 gibi sistemlerin tasarımında kullandığını 2015'te CACM'de yayımladı. |
| **P** (Microsoft) | Asenkron, olay güdümlü protokolleri modellemek ve test etmek için bir dil |
| **FoundationDB simülasyonu** | Tüm cluster'ı tek bir process'te, deterministik ve tekrarlanabilir şekilde, enjekte edilmiş hatalarla çalıştırır |
| **Antithesis** | Deterministik simülasyonu bir hizmet olarak sunan, sürekli hata arayan test platformu |
| **Chaos Mesh, LitmusChaos** | Kubernetes üzerinde pod kill, ağ gecikmesi, partition gibi hataları enjekte eder |

Integration testlerinde de aynı fikir küçük ölçekte uygulanabilir: testcontainers ile gerçek MongoDB/Kafka ayağa kaldırıp consumer'a aynı mesajı iki kez göndermek, mesajları ters sırada göndermek, relay'i `send` ile `updateMany` arasında öldürmek. Idempotency iddiası ancak bu testlerle kanıtlanır.

### Tasarım kontrol listesi

Dağıtık bir tasarımı incelerken:

- [ ] Her operasyonun tutarlılık modeli **adıyla** belirtildi mi (linearizable, read-your-writes, eventual)?
- [ ] Partition sırasında hangi operasyonların çalışacağı, hangilerinin reddedileceği belli mi?
- [ ] Her dış çağrının timeout'u ve çağrı zinciri boyunca bir deadline'ı var mı?
- [ ] Retry edilen her operasyon idempotent mi? Retry tek katmanda mı ve full jitter ile mi?
- [ ] Yazma uç noktalarında idempotency key ve iş verisinde unique index var mı?
- [ ] Event yayınlanan yerlerde dual write yerine outbox kullanılıyor mu?
- [ ] Consumer'lar tekrar eden ve sırası karışan mesajları version veya inbox ile tolere ediyor mu?
- [ ] Hatalar retryable/permanent diye ayrılıyor mu? DLQ ve max deneme sayısı var mı, DLQ izleniyor mu?
- [ ] Lock veya lease ile korunan kaynaklarda fencing token kontrolü var mı?
- [ ] Wall-clock zamanı sıralama veya çakışma çözümü için kullanılıyor mu? Kullanılıyorsa saat farkının etkisi düşünüldü mü?
- [ ] Kuyruklar sınırlı mı? Aşırı yükte load shedding var mı?
- [ ] "Exactly-once" iddiası varsa, sınırları açıkça yazılı mı?

---

## Kaynaklar ve ileri okuma

### Makaleler (kronolojik)

- Lamport, L. (1978). *Time, Clocks, and the Ordering of Events in a Distributed System.* CACM 21(7).
- Lamport, L. (1979). *How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs.* IEEE Trans. Computers. (Sequential consistency)
- Fischer, M., Lynch, N., Paterson, M. (1985). *Impossibility of Distributed Consensus with One Faulty Process.* JACM 32(2).
- Garcia-Molina, H., Salem, K. (1987). *Sagas.* SIGMOD.
- Dwork, C., Lynch, N., Stockmeyer, L. (1988). *Consensus in the Presence of Partial Synchrony.* JACM 35(2).
- Herlihy, M., Wing, J. (1990). *Linearizability: A Correctness Condition for Concurrent Objects.* ACM TOPLAS 12(3).
- Terry, D. ve diğerleri (1994). *Session Guarantees for Weakly Consistent Replicated Data.* PDIS.
- Waldo, J., Wyant, G., Wollrath, A., Kendall, S. (1994). *A Note on Distributed Computing.* Sun Microsystems Laboratories, SMLI TR-94-29.
- Chandra, T., Toueg, S. (1996). *Unreliable Failure Detectors for Reliable Distributed Systems.* JACM 43(2).
- Lamport, L. (1998). *The Part-Time Parliament.* ACM TOCS 16(2).
- Castro, M., Liskov, B. (1999). *Practical Byzantine Fault Tolerance.* OSDI.
- Lamport, L. (2001). *Paxos Made Simple.* ACM SIGACT News.
- Das, A., Gupta, I., Motivala, A. (2002). *SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol.* DSN.
- Gilbert, S., Lynch, N. (2002). *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services.* ACM SIGACT News.
- Hayashibara, N. ve diğerleri (2004). *The φ Accrual Failure Detector.* SRDS.
- Burrows, M. (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* OSDI.
- Chandra, T., Griesemer, R., Redstone, J. (2007). *Paxos Made Live: An Engineering Perspective.* PODC.
- DeCandia, G. ve diğerleri (2007). *Dynamo: Amazon's Highly Available Key-value Store.* SOSP.
- Shapiro, M., Preguiça, N., Baquero, C., Zawirski, M. (2011). *A Comprehensive Study of Convergent and Commutative Replicated Data Types.* INRIA RR-7506. Ve *Conflict-free Replicated Data Types*, SSS 2011.
- Abadi, D. (2012). *Consistency Tradeoffs in Modern Distributed Database System Design.* IEEE Computer 45(2).
- Brewer, E. (2012). *CAP Twelve Years Later: How the "Rules" Have Changed.* IEEE Computer 45(2).
- Corbett, J. ve diğerleri (2012). *Spanner: Google's Globally-Distributed Database.* OSDI.
- Thomson, A. ve diğerleri (2012). *Calvin: Fast Distributed Transactions for Partitioned Database Systems.* SIGMOD.
- Kulkarni, S., Demirbas, M. ve diğerleri (2014). *Logical Physical Clocks.* OPODIS.
- Ongaro, D., Ousterhout, J. (2014). *In Search of an Understandable Consensus Algorithm.* USENIX ATC.
- Kleppmann, M. (2015). *A Critique of the CAP Theorem.* arXiv:1509.05393.

### Yazılar

- Marc Brooker (2015). [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/). AWS Architecture Blog.
- Marc Brooker. [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/). Amazon Builders' Library.
- Martin Kleppmann (2016). [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html).
- Salvatore Sanfilippo (2016). [Is Redlock safe?](http://antirez.com/news/101)
- Arnon Rotem-Gal-Oz (2006). *Fallacies of Distributed Computing Explained.*
- [Raft web sitesi](https://raft.github.io/): makale, görselleştirme ve uygulamalar.
- [Jepsen analizleri](https://jepsen.io/analyses) ve [consistency models haritası](https://jepsen.io/consistency).

### Kitaplar

- Martin Kleppmann. *Designing Data-Intensive Applications* (O'Reilly). Bu repoda: [DDIA özeti](../veri-sistemler/ddia-turkce.md).
- Roberto Vitillo. *Understanding Distributed Systems.*
- Michael Nygard. *Release It!* (Pragmatic Bookshelf).

### Bloglar

- Marc Brooker ([brooker.co.za](https://brooker.co.za/blog/)): dağıtık sistemler, kuyruk teorisi, AWS'den pratik deneyim.
- Murat Demirbas ([muratbuffalo.blogspot.com](https://muratbuffalo.blogspot.com/)): dağıtık sistem makalelerinin özetleri.
- Kyle Kingsbury ([aphyr.com](https://aphyr.com/)): Jepsen analizleri ve dağıtık sistem yazıları.

> [⬅️ Pratik klasörü](README.md) · [📚 Sözlük](../glossary/terim-sozlugu.md) · [🔬 Kaynakça](../kaynakca.md)
