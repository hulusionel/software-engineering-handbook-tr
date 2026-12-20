# 🚀 Performance Engineering

> **"Ölçmediğin şeyi optimize edemezsin; ölçtüğünü de yanlış yorumlarsan yanlış yeri optimize edersin."**

Bu doküman performans mühendisliğinin **disiplinini** anlatır: neyi ölçeceğin, hangi metotla adım adım ilerleyeceğin, profiler çıktısını nasıl okuyacağın ve hangi tuzaklardan kaçınacağın. Sayıların temeli için önce [Latency Numaraları & Kapasite Matematiği](latency-numbers-ve-kapasite-matematigi.md) dokümanını oku.

---

## 📑 İçindekiler

1. [Performans Felsefesi](#1-performans-felsefesi)
2. [USE, RED, Four Golden Signals](#2-use-red-four-golden-signals)
3. [Latency vs Throughput vs Utilization](#3-latency-vs-throughput-vs-utilization)
4. [Profiling Türleri](#4-profiling-türleri)
5. [Flame Graph Okuma Sanatı](#5-flame-graph-okuma-sanatı)
6. [Mekanik Sempati & CPU](#6-mekanik-sempati--cpu)
7. [Memory & GC](#7-memory--gc)
8. [I/O Performansı](#8-io-performansı)
9. [Network Performansı](#9-network-performansı)
10. [Benchmarking Disiplini](#10-benchmarking-disiplini)
11. [Performance Anti-Pattern'leri](#11-performance-anti-patternleri)

---

## 1. Performans Felsefesi

### Önce ölç, sonra karar ver

Knuth'un 1974 tarihli "Structured Programming with go to Statements" makalesindeki ünlü cümle genellikle yarım alıntılanır. Tamamı şöyle der: küçük verimlilik kazançlarını zamanın %97'sinde unutmalıyız, erken optimizasyon her kötülüğün köküdür; **ama o kritik %3'teki fırsatları da kaçırmamalıyız.**

Yani mesaj "optimize etme" değil, "**neresi kritikse onu ölçerek bul**"dur.

### Performans çalışmasının döngüsü

```mermaid
flowchart LR
  S["🎯 SLO<br/>p99 < 200 ms"] --> M["📏 Ölç<br/>RED / USE"]
  M --> H["🔍 Hipotez<br/>flame graph,<br/>trace"]
  H --> C["🔧 Tek değişiklik"]
  C --> V["✅ Doğrula<br/>aynı yük, aynı ortam"]
  V -- "hedefe ulaşıldı" --> D["Bitir"]
  V -- "ulaşılmadı" --> M
```

> Bir seferde **tek değişiklik** yap. Üç şeyi birden değiştirirsen hangisinin işe yaradığını (veya hangisinin işi bozduğunu) bilemezsin.

### Nereye bakmalı? Etki sırası

```mermaid
flowchart TB
  A["1 · Mimari<br/>gereksiz ağ çağrısı, N+1, senkron zincir,<br/>cache eksikliği"] --> B
  B["2 · Algoritma ve veri yapısı<br/>O(n²) → O(n log n), doğru index"] --> C
  C["3 · Implementasyon<br/>gereksiz allocation, serialization, kopyalama"] --> D
  D["4 · Runtime ve OS ayarı<br/>GC, thread pool, TCP ayarları"] --> E
  E["5 · Donanım<br/>daha hızlı CPU, NVMe, daha çok RAM"]
```

Üst katmanlardaki kazançlar genellikle **kat kat**, alt katmanlardakiler **yüzde** mertebesindedir. Bir isteğin %90'ı ağ beklerken harcanıyorsa, CPU'daki mikro optimizasyonun etkisi en fazla kalan %10 kadar olabilir (Amdahl yasası).

---

## 2. USE, RED, Four Golden Signals

Üç metot aynı soruya farklı açılardan bakar: **"Sorun nerede?"**

```mermaid
flowchart LR
  subgraph KT["Kullanıcı tarafı"]
    G["Four Golden Signals<br/>Latency · Traffic · Errors · Saturation"]
  end
  subgraph ST["Servis tarafı"]
    R["RED<br/>Rate · Errors · Duration<br/>(her endpoint)"]
  end
  subgraph RT["Kaynak tarafı"]
    U["USE<br/>Utilization · Saturation · Errors<br/>(CPU, RAM, disk, ağ, pool)"]
  end
  G -- "hangi servis?" --> R
  R -- "hangi kaynak?" --> U
```

### USE (Brendan Gregg, sistem kaynakları için)

Her **kaynak** için üç soru:

| | Soru | Örnek |
|---|---|---|
| **U**tilization | Kaynak zamanın ne kadarında meşgul? | CPU %85 |
| **S**aturation | Sırada bekleyen iş var mı? | run queue uzunluğu, swap, pool'da bekleyen istek |
| **E**rrors | Hata var mı? | ağ hataları, disk I/O hataları |

Kaynaklar yalnızca donanım değildir: connection pool, thread pool, file descriptor ve kuyruklar da birer kaynaktır.

> 💡 **Saturation, utilization'dan önemlidir.** %100 utilization tek başına sorun değildir (iş yetişiyorsa). Sorun, işin **beklemeye** başlamasıdır.

### RED (Tom Wilkie, servisler için)

Her **endpoint** için:

| | Açıklama |
|---|---|
| **R**ate | Saniyedeki istek sayısı |
| **E**rrors | Başarısız istek oranı |
| **D**uration | Latency dağılımı (p50, p99, p99.9) |

### Four Golden Signals (Google SRE kitabı, Bölüm 6)

| | Açıklama |
|---|---|
| **Latency** | İstek süresi. Başarılı ve başarısız istekler **ayrı** ölçülür; hızlı dönen hata ortalamayı yanıltıcı biçimde düşürür |
| **Traffic** | Sisteme gelen talep (istek/sn, oturum, mesaj) |
| **Errors** | Açık (5xx), örtük (yanlış içerikli 200) ve politika bazlı (SLO'yu aşan yavaş cevap) hatalar |
| **Saturation** | Sistem ne kadar "dolu"; çoğu zaman bir kuyruk veya en kısıtlı kaynak üzerinden ölçülür |

| Bağlam | Metot |
|---|---|
| VM / node / veritabanı sunucusu | USE |
| Mikroservis endpoint'leri | RED |
| Kullanıcıya dönük SLO | Four Golden Signals |

Üçü çatışmaz, birbirini tamamlar: golden signals alarmı çalar, RED hangi servis olduğunu, USE hangi kaynak olduğunu söyler.

---

## 3. Latency vs Throughput vs Utilization

### Little's Law

$$L = \lambda \cdot W$$

Sistemdeki eşzamanlı iş (L), gelen iş hızı (λ) ile bir işin sistemde kaldığı sürenin (W) çarpımıdır.

### Utilization arttıkça latency

Basit kuyruk modelinde (M/M/1) toplam süre $W = S / (1 - \rho)$:

| ρ (utilization) | Latency çarpanı |
|---|---|
| 0,5 | 2× |
| 0,7 | 3,3× |
| 0,8 | 5× |
| 0,9 | 10× |
| 0,95 | 20× |

> **Tasarım kuralı:** Kararlı durumda %60–70 utilization'da kal. Grafik ve detaylar: [Latency Numaraları & Kapasite Matematiği](latency-numbers-ve-kapasite-matematigi.md#4--kuyruk-teorisi--utilization-eğrisi).

### Throughput ↔ latency trade-off

- **Batching:** Throughput artar (sabit maliyet paylaşılır), tek tek isteklerin latency'si artar (batch dolmayı bekler).
- **Küçük ve sık istek:** Latency düşer, ama istek başına sabit maliyet (header, syscall, round-trip) throughput'u düşürür.
- Doğru nokta iş yüküne göre değişir; ölçerek bulunur.

### Tail latency ve fan-out

Bir istek N servise paralel gidip hepsini bekliyorsa, her servisin %1 ihtimalle yavaş olduğu durumda isteğin yavaş olma olasılığı $1 - 0{,}99^N$'dir: N=10 için ~%10, N=100 için ~%63. Detaylı hesap ve çözümler (hedged request vb.): [Tail at Scale](latency-numbers-ve-kapasite-matematigi.md#5--p50-p99-p999--tail-latency).

---

## 4. Profiling Türleri

### Sampling vs Instrumentation

| | Sampling | Instrumentation |
|---|---|---|
| Yöntem | Belirli aralıklarla stack'in fotoğrafını çeker | Her fonksiyon giriş/çıkışını kaydeder |
| Overhead | Düşük (genelde birkaç %) | Yüksek, kodun yapısına göre çok artabilir |
| Doğruluk | İstatistiksel | Tam sayım |
| Kısa ve nadir çağrılar | Kaçırabilir | Görür |
| **Üretimde** | ✅ Uygun | ⚠️ Genelde sadece hedefli |

### Önce teşhis: CPU mu, bekleme mi?

```mermaid
flowchart TB
  Q{"İstek yavaş"} --> C{"Süreç CPU'yu<br/>yoğun kullanıyor mu?"}
  C -- "evet" --> ON["On-CPU profiling<br/>CPU flame graph"]
  C -- "hayır" --> OFF["Off-CPU / bekleme analizi<br/>lock, I/O, ağ, DB, sleep"]
  OFF --> T["Distributed trace:<br/>zaman hangi çağrıda?"]
  ON --> A["Allocation profili:<br/>GC payı yüksek mi?"]
```

> Çoğu backend servisinde yavaşlığın büyük kısmı **beklemedir** (DB, başka servis, lock). CPU profiler bekleme zamanını göstermez; bunun için off-CPU analiz ve distributed tracing gerekir.

### Dil ve platforma göre araçlar

| Platform | CPU | Bellek / allocation |
|---|---|---|
| **Node.js** | `node --cpu-prof`, Chrome DevTools, `perf` + `--perf-basic-prof` | `node --heap-prof`, heap snapshot (`--heapsnapshot-signal`) |
| **Go** | `pprof` (`net/http/pprof`, `go test -cpuprofile`) | `pprof -sample_index=alloc_space` / `inuse_space` |
| **JVM** | async-profiler, JFR | async-profiler `-e alloc`, heap dump + Eclipse MAT |
| **Python** | py-spy | memray, tracemalloc |
| **Linux (her şey)** | `perf`, eBPF (`profile`, `offcputime`) | eBPF (`memleak`) |

### Continuous profiling

Üretimde sürekli, düşük overhead'li örnekleme yapıp zaman içinde karşılaştırma imkânı verir: "dünkü deploy'dan sonra `serializeJson` neden 2 kat pahalı?" Örnekler: Grafana Pyroscope, Parca, Datadog Continuous Profiler, Google Cloud Profiler.

### eBPF tabanlı araçlar

Kernel'e güvenli küçük programlar yükleyerek, uygulamayı değiştirmeden gözlem yapar:

- **bcc:** Hazır araç seti (`offcputime`, `biolatency`, `tcplife`, `memleak` ...).
- **bpftrace:** DTrace benzeri tek satırlık betikler.
- **Pixie, Cilium Hubble:** Kubernetes ve ağ gözlemi.

---

## 5. Flame Graph Okuma Sanatı

Brendan Gregg'in geliştirdiği flame graph, binlerce stack örneğini tek bir resimde birleştirir.

```text
   ┌──────────┐┌────┐
   │ parseRow ││ gc │            ← en üst: o anda CPU'da çalışan fonksiyon
   ├──────────┴┴────┤┌───────┐
   │   decodeJson    ││ hash  │
   ├─────────────────┴┴───────┤
   │        handleRequest      │
   ├───────────────────────────┤
   │           main            │  ← en alt: kök
   └───────────────────────────┘
   ◀──── genişlik = örnek sayısı (zaman payı) ────▶
```

### Okuma kuralları

1. **Y ekseni stack derinliğidir.** Kök altta, CPU'da o an çalışan fonksiyon üstte (klasik yönelim; "icicle" görünümde ters çevrilir).
2. **X ekseni zaman değildir.** Kutular genellikle alfabetik sıralanır; **genişlik**, o fonksiyonun içinde (veya altındaki çağrılarda) geçen örnek payıdır.
3. **Geniş "plato" ara:** Üstünde başka kutu olmayan geniş kutu, CPU'yu doğrudan o fonksiyonun harcadığı yerdir (self time).
4. **Geniş ama üstü dolu kutu:** Zaman, onun çağırdığı fonksiyonlarda harcanıyordur; yukarı doğru takip et.
5. **Renk** varsayılan olarak anlam taşımaz (ayırt etmek içindir); bazı araçlar dile veya kütüphaneye göre renklendirir.

### Differential flame graph

İki profili karşılaştırır: **kırmızı** artan, **mavi** azalan zaman. Bir değişikliğin etkisini doğrulamak için idealdir.

### Off-CPU flame graph

CPU'da **olmayan** zamanı gösterir: lock beklemesi, I/O, ağ, sleep. Latency sorunlarının çoğu buradadır.

---

## 6. Mekanik Sempati & CPU

> "Mechanical sympathy" kavramını yazılıma Martin Thompson taşıdı: donanımın nasıl çalıştığını bilen kod, ona karşı değil onunla birlikte çalışır.

### Bellek hiyerarşisi

| Seviye | Tipik boyut | Tipik erişim |
|---|---|---|
| L1 | 32–64 KB (çekirdek başına) | ~1 ns |
| L2 | 1–2 MB (çekirdek başına) | ~4 ns |
| L3 | onlarca MB (paylaşımlı) | ~10–20 ns |
| RAM | GB'lar | ~100 ns |

### Cache line (64 byte) ve locality

CPU belleği tek tek byte değil, **64 byte'lık satırlar** hâlinde getirir.

- **Spatial locality:** Yan yana duran veriye sırayla erişmek, bir satır getirip tamamını kullanmak demektir.
- **Temporal locality:** Yakın zamanda kullanılan veri cache'te durur.

```c
// ✅ Satır satır gezme: bellekte sıralı erişim
for (i = 0; i < N; i++) for (j = 0; j < N; j++) sum += a[i][j];

// ❌ Sütun sütun gezme: her erişim başka bir cache line
for (j = 0; j < N; j++) for (i = 0; i < N; i++) sum += a[i][j];
```

Algoritma aynı, ama büyük matrislerde ikinci döngü **kat kat** yavaş çalışabilir. Aynı ilke yüksek seviyede de geçerlidir: "array of structs" yerine "struct of arrays", pointer takibi gerektiren linked list yerine dizi.

### False sharing

```mermaid
flowchart LR
  A["Çekirdek A<br/>counterA++"] --> L["Aynı 64 byte'lık<br/>cache line<br/>[counterA | counterB]"]
  B["Çekirdek B<br/>counterB++"] --> L
  L -. "her yazmada satır<br/>diğer çekirdekte geçersiz olur" .-> A
  L -.-> B
```

İki thread farklı değişkenleri günceller ama değişkenler aynı cache line'dadır. Her yazma, satırı diğer çekirdekte geçersiz kılar ve satır çekirdekler arasında gidip gelir. Çözüm, sık yazılan değişkenleri ayrı satırlara koymaktır (padding, `alignas(64)`, Java'da `@Contended`).

### Branch prediction

CPU, `if`'in hangi yöne gideceğini tahmin edip ilerler. Yanlış tahmin pipeline'ı boşaltır (modern CPU'larda ~15–20 cycle).

```c
// Veri sıralıysa tahmin neredeyse hep doğru, rastgeleyse sık yanlış
if (a[i] >= 128) sum += a[i];
```

Rastgele veride bu döngü birkaç kat yavaş çalışabilir. Derleyici bu `if`'i dallanmasız bir koda (cmov veya vektör komutu) çevirirse fark kaybolur; bu yüzden sonucu tahmin etme, ölç.

### SIMD

Tek komutla birden çok veri işlenir; örneğin AVX-512 tek komutta 16 adet 32-bit float işler. Derleyici basit döngüleri otomatik vektörize edebilir. Uygulama kodunda çoğu zaman doğrudan değil, bunu yapan kütüphaneler (NumPy, Polars, simdjson) üzerinden kullanılır.

### CPU-bound mu, I/O-bound mu?

```bash
top          # %us + %sy yüksek, %wa düşük → büyük ihtimalle CPU-bound
vmstat 1     # r sütunu çekirdek sayısını aşıyorsa CPU kuyruğu var
iostat -x 1  # await yüksek → disk bekleniyor
```

> Bulutta `%st` (steal) sütununa da bak: yüksekse sanal makinen fiziksel CPU'yu komşularla paylaşırken bekliyordur.

---

## 7. Memory & GC

### Allocation maliyeti

- **Stack:** Neredeyse bedava (stack pointer kaydırmak).
- **Heap:** Allocation'ın kendisi çoğu runtime'da hızlıdır (bump pointer); asıl maliyet sonradan gelir: **GC'nin taraması**, cache miss'ler ve bellek parçalanması.
- **Sonuç:** Sıcak yolda (saniyede binlerce kez çalışan kod) gereksiz allocation'dan kaçınmak, GC basıncını doğrudan düşürür.

### Sıcak yolda buffer'ı yeniden kullanmak

```ts
// ❌ Her mesajda yeni 64 KB buffer → GC basıncı
for (const msg of messages) {
  const buf = Buffer.alloc(64 * 1024);
  encode(msg, buf);
}

// ✅ Tek buffer, döngü boyunca yeniden kullanılır
const buf = Buffer.alloc(64 * 1024);
for (const msg of messages) {
  encode(msg, buf);
}
```

> ⚠️ Buffer'ı yeniden kullanırken eski verinin sızmamasına dikkat et: yazılan uzunluğu takip et ve sadece o kadarını kullan. Async kodda aynı buffer'ı iki işin aynı anda kullanmadığından emin ol.

### Runtime'lara göre GC

| Runtime | GC | Bilinmesi gerekenler |
|---|---|---|
| **Node.js (V8)** | Generational: kısa ömürlü nesneler için hızlı scavenge, uzun ömürlüler için concurrent mark-compact | `--max-old-space-size` ile heap tavanı; container limitinin altında ayarla. Event loop gecikmesini izle |
| **Go** | Concurrent tri-color mark-sweep, nesne taşımaz | Duraklamalar genelde milisaniyenin altında. `GOGC` (varsayılan 100) ve `GOMEMLIMIT` (Go 1.19+) ile ayarlanır |
| **JVM** | G1 (varsayılan), ZGC, Shenandoah | G1'in varsayılan duraklama hedefi 200 ms. ZGC (JDK 15+ üretimde, 21+ generational) milisaniye altı duraklama hedefler |
| **Python** | Reference counting + döngü toplayıcı | Klasik CPython'da GIL, CPU işini thread'lerle paralelleştirmeyi engeller. Python 3.13 ile deneysel, 3.14 ile resmî desteklenen free-threaded build bu kısıtı kaldırır |

### Node.js: event loop gecikmesini ölç

Node'da GC duraklamaları ve senkron CPU işleri, **event loop gecikmesi** olarak görünür. Yerleşik histogramla ölçülür:

```ts
import { monitorEventLoopDelay } from 'node:perf_hooks';

const loopDelay = monitorEventLoopDelay({ resolution: 20 });
loopDelay.enable();

// Metrik olarak dışa aktar (ör. her 10 sn'de bir)
setInterval(() => {
  const p99Ms = loopDelay.percentile(99) / 1e6;
  metrics.gauge('event_loop_delay_p99_ms', p99Ms);
  loopDelay.reset();
}, 10_000).unref();
```

> p99 event loop gecikmesi onlarca milisaniyeyi aşıyorsa, o süreçteki **her** istek bu kadar ek gecikme yaşar.

### Memory leak teşhisi

| Belirti | Bakılacak yer |
|---|---|
| Heap sürekli büyüyor | İki heap snapshot alıp farkına bak (Node: DevTools, Go: `pprof inuse_space`) |
| RSS büyüyor ama heap değil | Native bellek: Buffer'lar, native modüller, allocator parçalanması (jemalloc profiler) |
| File descriptor sayısı artıyor | `lsof -p <pid>`, `/proc/<pid>/fd` |
| Bağlantı sayısı artıyor | `ss -s`, connection pool metrikleri |

### Bellek baskısı ve OOM killer

- Linux OOM killer kurbanı **rastgele seçmez**: en çok bellek kullanan ve `oom_score_adj` ile ağırlıklandırılmış süreci seçer. Genellikle bu, tam da korumak istediğin büyük servis olur.
- Container'da (cgroup limiti) limit aşılınca süreç doğrudan öldürülür (`OOMKilled`).
- Çözüm: Runtime heap limitini container limitinin **altında** ayarla (Node `--max-old-space-size`, Go `GOMEMLIMIT`, JVM `-XX:MaxRAMPercentage`), bellek kullanımına alarm kur.

---

## 8. I/O Performansı

### Senkron vs asenkron I/O

| | Thread başına bir istek (sync) | Event loop / async |
|---|---|---|
| Programlama | Basit, sıralı kod | Callback/await disiplini gerekir |
| Eşzamanlılık | Thread sayısıyla sınırlı | Az thread, çok bağlantı |
| Uygun olduğu yer | CPU ağırlıklı işler | Çok sayıda bekleyen bağlantı (ağ servisleri) |

> Go'nun goroutine'leri ve Java'nın virtual thread'leri iki dünyayı birleştirir: sıralı görünen kod, altta async I/O ile çalışır.

### `io_uring` (Linux 5.1+)

Uygulama ile kernel arasında paylaşılan halka tamponlar üzerinden I/O isteklerini toplu gönderip sonuçları toplu alır; syscall sayısını azaltır. Seastar (ScyllaDB'nin altyapısı) ve RocksDB gibi sistemler kullanır.

> ⚠️ io_uring'in saldırı yüzeyi geniş olduğu için bazı ortamlarda kapalıdır; örneğin Google 2023'te üretim sunucularında kısıtladığını açıkladı. Kullanmadan önce hedef ortamda açık olduğunu doğrula.

### Direct I/O vs buffered I/O

- **Buffered (varsayılan):** OS page cache üzerinden; tekrar okunan veri RAM'den gelir.
- **Direct (`O_DIRECT`):** Page cache atlanır; veritabanı gibi kendi cache'ini yöneten sistemler kullanır.
- Genel uygulama kodu için buffered doğru tercihtir.

### Disk performans metrikleri

| Disk | IOPS (random 4 KB) | Sıralı throughput |
|---|---|---|
| HDD 7200 rpm | ~80–100 | ~150–250 MB/s |
| SATA SSD | on binlerce | ~500 MB/s |
| NVMe SSD (PCIe 4.0) | yüz binler – 1M+ | ~5–7 GB/s |
| AWS EBS gp3 | 3.000 taban, provision ile artar | 125 MB/s taban, provision ile artar |
| AWS EBS io2 Block Express | 256.000'e kadar | 4.000 MB/s'ye kadar |

> Bulut disk limitleri sık değişir; güncel değerleri sağlayıcının dokümantasyonundan kontrol et.

### `iostat` okumak

```bash
iostat -xmt 1
# r_await / w_await : okuma/yazma başına ortalama süre (ms), kuyruk dahil
# aqu-sz            : ortalama kuyruk uzunluğu
# %util             : diskin meşgul olduğu zaman oranı
```

> ⚠️ **`%util` SSD ve NVMe için yanıltıcıdır.** Bu cihazlar aynı anda çok sayıda isteği paralel işler; %100 util, cihazın doyduğu anlamına gelmez. Doygunluğu `await` artışı ve kuyruk uzunluğuyla değerlendir. "Kaç ms çok?" sorusunun cevabı cihaza bağlıdır: NVMe'de birkaç ms bile şüphelidir, HDD'de 10 ms normaldir.

---

## 9. Network Performansı

### TCP ayarları

- **Window scaling:** Modern kernel'lerde varsayılan açık; uzun mesafeli yüksek bant genişliğinde buffer boyutları önemli (bkz. bandwidth-delay product).
- **Congestion control:** Linux'ta varsayılan `cubic`. Google'ın `bbr` algoritması, paket kaybının yüksek olduğu ve uzun mesafeli hatlarda throughput'u belirgin artırabilir.
- **Nagle algoritması:** Küçük paketleri birleştirir; düşük gecikme isteyen etkileşimli protokollerde `TCP_NODELAY` ile kapatılır.

```bash
sysctl -w net.ipv4.tcp_congestion_control=bbr
```

### Bağlantıyı yeniden kullanmak

Her yeni bağlantı TCP handshake (1 RTT) + TLS handshake (TLS 1.3'te 1 RTT) demektir. Aynı hedefe giden isteklerde bağlantıyı yeniden kullanmak, istek başına bu maliyeti ortadan kaldırır.

- **HTTP/1.1 keep-alive:** Bağlantı açık kalır, istekler sırayla aynı bağlantıdan gider.
- **HTTP/2:** Tek bağlantıda çok sayıda eşzamanlı stream.
- **Node.js:** Node 19'dan beri global HTTP agent'ında keep-alive varsayılan olarak açık; `fetch` (undici) de bağlantı havuzu kullanır.
- **Go:** `http.Client` bağlantıları havuzda tutar, ama varsayılan `MaxIdleConnsPerHost` değeri **2**'dir. Tek bir servise yoğun istek atan kodda bu değer artırılmazsa bağlantılar sürekli kapanıp açılır:

```go
transport := http.DefaultTransport.(*http.Transport).Clone()
transport.MaxIdleConnsPerHost = 100 // varsayılan 2: yoğun trafikte yetersiz

client := &http.Client{Transport: transport, Timeout: 5 * time.Second}
```

- **Veritabanı:** Her zaman connection pool kullan; Postgres için gerekirse PgBouncer.

### TLS maliyeti

- TLS 1.2 handshake: 2 RTT. TLS 1.3: 1 RTT.
- Resumption (session ticket / PSK) ile tam handshake atlanır; TLS 1.3'te 0-RTT de mümkündür ama replay riski yüzünden sadece idempotent isteklerde kullanılmalıdır.
- Asıl maliyet çoğu zaman CPU değil **round-trip**'tir; bu yüzden bağlantı yeniden kullanımı TLS optimizasyonunun en etkili adımıdır.

### Ağ mesafesinin maliyeti

| Yol | Tipik RTT |
|---|---|
| Aynı veri merkezi | ~0,5 ms |
| Aynı bölge, farklı AZ | ~0,5–2 ms |
| Aynı kıtada farklı bölge | ~20–70 ms |
| Kıtalar arası | ~70–150+ ms |
| Mobil 4G | ~50–100 ms |

> Bir sayfa açılışı sıralı 5 round-trip gerektiriyorsa, kıtalar arası bir kullanıcı için bu tek başına ~0,5 saniyedir. CDN ve edge, bu mesafeyi kısaltmak içindir.

---

## 10. Benchmarking Disiplini

### Warmup

JIT'li runtime'lar (V8, JVM) kodu önce yorumlar, sık çalışanı sonra derler. İlk çalıştırmalar gerçek performansı göstermez. Ölçüm, **warmup** fazından sonra yapılır. Hazır framework'ler (JMH, Go `testing.B`, Rust criterion) bunu sizin yerinize yapar.

### Coordinated omission

Yük üreticisi sistem yavaşladığında istek göndermeyi de yavaşlatıyorsa, ölçtüğün p99 gerçek p99'dan çok daha iyi görünür. Open-loop (sabit hızlı) araçlar kullan: `wrk2`, `vegeta`, k6 (`constant-arrival-rate`), Gatling. Detay: [Coordinated Omission](latency-numbers-ve-kapasite-matematigi.md#6--coordinated-omission--ölçüm-hatası).

### İstatistik

- Tek çalıştırma **anlamsızdır**; birden çok tekrar yap ve dağılımı raporla.
- Ortalama yerine medyan ve yüzdelikleri, mümkünse güven aralığıyla ver.
- Aykırı değerleri "temizlemeden" önce düşün: latency ölçümünde aykırı değerler çoğu zaman **asıl hikâyedir** (GC duraklaması, lock, retransmit).

### Ortam

- Dizüstü bilgisayardaki 8 çekirdek ≠ üretimdeki 32 çekirdekli, paylaşımlı VM.
- Yerel NVMe ≠ ağ üzerinden bağlanan bulut diski.
- CPU frekans ölçekleme, termal kısma ve arka plan işleri sonuçları oynatır.
- Mikro benchmark'ta hızlı olan, gerçek yük altında farklı davranabilir: önce mikro benchmark, sonra yük testi, sonra **canary** ile üretimde SLO karşılaştırması.

### Mikro benchmark araçları

| Dil | Araç |
|---|---|
| Go | `go test -bench`, `benchstat` (sonuçları istatistiksel karşılaştırır) |
| Node.js | `process.hrtime.bigint()` + warmup ile kendi döngün; `node --cpu-prof` ile nedenini bul |
| Java | JMH |
| Rust | criterion |
| C++ | Google Benchmark |

---

## 11. Performance Anti-Pattern'leri

| # | Anti-pattern | Neden yanlış | Doğrusu |
|---|---|---|---|
| 1 | **Ölçmeden optimize etmek** | "Bu döngü yavaş" sanılır; profiler zamanın %95'inin DB çağrısında olduğunu gösterir | Önce profil, sonra değişiklik |
| 2 | **Ortalama latency'ye bakmak** | Tail'i gizler; çok istek yapan her kullanıcı p99'u mutlaka yaşar | p50 + p99 + p99.9 |
| 3 | **Sıralı senkron çağrı zinciri** | Zincirdeki en yavaş halka tüm isteği belirler | Bağımsız çağrıları paralelleştir, timeout koy |
| 4 | **N+1 sorgu** | ORM lazy loading her kayıt için ayrı sorgu atar | Batch / `$in` / join |
| 5 | **Cache'i invalidation planı olmadan eklemek** | Bayat veri ve tutarsızlık hataları | Önce DB'ye yaz, sonra invalidate et; TTL her zaman olsun |
| 6 | **Erken paralellik** | Küçük işleri thread pool'a dağıtmanın maliyeti işin kendisinden büyük olabilir | İş birimini, dağıtma maliyetinden çok büyük tut; ölç |
| 7 | **Yanlış lock granülaritesi** | Tek büyük lock → contention; çok küçük lock → karmaşıklık | Ölç; sharded lock veya lock-free yapıları ancak gerekiyorsa |
| 8 | **Sıcak yolda senkron loglama** | Her istekte disk/ağ I/O'su | Async logger, sampling, seviyeyi doğru seç |
| 9 | **Gereksiz kopyalama ve allocation** | GC basıncı, cache miss | Sıcak yolda buffer yeniden kullanımı, streaming |
| 10 | **Profiler'ı yanlış okumak** | Self time ile total time karıştırılır; inlining fonksiyonları gizler | Plato'ları ara; optimize edilmiş build'i profil et |

> Phil Karlton'a atfedilen söz: *"There are only two hard things in Computer Science: cache invalidation and naming things."*

---

## 🎯 Staff+ Performans Yaklaşımı

### "Bu yavaş" demek yerine

> "p99 latency 850 ms, SLO 200 ms. CPU flame graph'ta zamanın %40'ı `serializeJson` içinde; allocation profili büyük ara JSON ağaçları gösteriyor. Streaming serializer'a geçersek p99'un 300 ms civarına inmesini bekliyorum; canary'de ölçüp karar vereceğim."

İyi bir performans iddiası **ölçüm + teşhis + hipotez + doğrulama planı** içerir.

### Sık görülen hızlı kazanımlar (önce ölç, sonra uygula)

1. Eksik index'i ekle.
2. N+1 sorguları batch'e çevir.
3. Tekrar eden pahalı okumalara cache (doğru invalidation ile).
4. Bağlantıları yeniden kullan (keep-alive, pool, HTTP/2).
5. Yanıtları sıkıştır (gzip, brotli) ve gereksiz alanları gönderme.
6. Pagination ve alan seçimi (projection).
7. Kullanıcının beklemesi gerekmeyen işi arka plan kuyruğuna taşı.
8. Okuma yükünü read replica'ya dağıt (replication lag'i hesaba kat).
9. Algoritmayı değiştir (O(n²) → O(n log n)).

---

## 📚 İleri Okuma

- Brendan Gregg — *Systems Performance*, 2. baskı (2020)
- Brendan Gregg — *BPF Performance Tools* (2019) · [brendangregg.com](https://www.brendangregg.com/)
- Brendan Gregg — [Flame Graphs](https://www.brendangregg.com/flamegraphs.html) · [USE Method](https://www.brendangregg.com/usemethod.html)
- Google — *Site Reliability Engineering*, [Bölüm 6: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- Martin Thompson — Mechanical Sympathy blogu, LMAX Disruptor
- Ulrich Drepper — *What Every Programmer Should Know About Memory* (2007)
- Alex Petrov — *Database Internals*
- Schwartz ve diğerleri — *High Performance MySQL*

> [⬅️ Pratik klasörü](README.md) · [📚 Sözlük](../glossary/terim-sozlugu.md) · [🔬 Kaynakça](../kaynakca.md)
