# ⏱️ Latency Numbers & Kapasite Matematiği

> **"Kestirim yapamayan mühendisin sezgisi çalışmaz; sezgisi çalışmayan mühendis yanlış sistem kurar."**

Bu doküman, staff+ bir mühendisin **büyüklük mertebesi olarak** bilmesi gereken sayıları ve bunları üretim kararlarında nasıl kullanacağını anlatır. Amaç sayıları ezberlemek değil; "bu iş mikro saniye mi, mili saniye mi, saniye mi sürer?" sorusuna refleksle cevap verebilmek.

> 📌 **Kaynak notu:** Donanım sayıları Jeff Dean'in Google'da yaydığı, Peter Norvig'in de yayımladığı klasik listeye ve Colin Scott'ın [güncellenmiş interaktif versiyonuna](https://colin-scott.github.io/personal_website/research/interactive_latency.html) dayanır. Bulut ve yazılım sayıları (Lambda, Postgres, Redis) **tipik aralıklardır**; donanıma, bölgeye ve konfigürasyona göre değişir. Karar vermeden önce kendi ortamında ölç.

---

## 📑 İçindekiler

1. [Latency Sayıları](#1--latency-sayıları)
2. [Throughput ve IOPS](#2--throughput-ve-iops)
3. [Little's Law — Kapasitenin Anahtar Denklemi](#3--littles-law--kapasitenin-anahtar-denklemi)
4. [Kuyruk Teorisi — Utilization Eğrisi](#4--kuyruk-teorisi--utilization-eğrisi)
5. [p50, p99, p99.9 — Tail Latency](#5--p50-p99-p999--tail-latency)
6. [Coordinated Omission — Ölçüm Hatası](#6--coordinated-omission--ölçüm-hatası)
7. [HdrHistogram — Doğru Ölçüm](#7--hdrhistogram--doğru-ölçüm)
8. [Pratik Kapasite Hesabı (Vakalar)](#8--pratik-kapasite-hesabı-vakalar)
9. [Sayısal Sezgi Egzersizleri](#9--sayısal-sezgi-egzersizleri)

---

## 1. 🧮 Latency Sayıları

### Büyüklük mertebesi merdiveni

Her basamak, bir öncekinden kabaca **100 kat** yavaştır. Bu merdiveni bilmek, tablonun tamamını ezberlemekten daha değerlidir:

```mermaid
flowchart LR
  A["L1 cache<br/>~1 ns"] -- "×100" --> B["RAM<br/>~100 ns"]
  B -- "×100" --> C["SSD random read<br/>~16 µs"]
  C -- "×30" --> D["Aynı DC round-trip<br/>~0,5 ms"]
  D -- "×10" --> E["HDD seek<br/>~2–10 ms"]
  E -- "×20" --> F["Kıtalar arası<br/>round-trip<br/>~150 ms"]
```

### Tablo

İnsan ölçeği sütununda **1 ns = 1 saniye** kabul edilmiştir. Böylece mertebe farkları sezgisel hâle gelir.

| İşlem | Süre | İnsan ölçeği (1 ns = 1 sn) |
|---|---|---|
| L1 cache referansı | ~1 ns | 1 sn |
| Branch misprediction | ~3–5 ns | 3–5 sn |
| L2 cache referansı | ~4–7 ns | 4–7 sn |
| Mutex lock/unlock (çekişmesiz) | ~17–25 ns | ~20 sn |
| RAM erişimi | **~100 ns** | ~1,7 dakika |
| 1 KB sıkıştırma (Snappy) | ~2 µs | ~33 dakika |
| RAM'den 1 MB sıralı okuma | ~3 µs | ~50 dakika |
| 1 Gbps ağdan 1 KB gönderme | ~10 µs | ~2,8 saat |
| SSD random read (4 KB) | **~16 µs** | ~4,4 saat |
| SSD'den 1 MB sıralı okuma | ~49 µs | ~13,6 saat |
| Aynı veri merkezinde round-trip | **~0,5 ms** | ~5,8 gün |
| Aynı bölgede AZ'ler arası round-trip | ~0,5–2 ms | 6–23 gün |
| HDD seek | ~2–10 ms | 23–115 gün |
| HDD'den 1 MB sıralı okuma | ~5 ms | ~58 gün |
| 1 Gbps ağdan 1 MB aktarma | **~8–10 ms** | ~3–4 ay |
| ABD Doğu ↔ Batı Avrupa round-trip | ~70–90 ms | ~2,2–2,9 yıl |
| California ↔ Hollanda round-trip | **~150 ms** | ~4,8 yıl |
| 4G mobil round-trip | ~50–100 ms | ~1,6–3,2 yıl |
| TCP paket kaybında retransmit | **≥ ~200 ms** (Linux min RTO) | ≥ ~6 yıl |

> ⚠️ **TCP retransmit'i hafife alma:** Linux'ta retransmission timeout'un alt sınırı ~200 ms'dir. Bağlantı kurulurken (SYN) kaybolan paket için ilk bekleme ~1 saniyedir. Yani %0,1 paket kaybı bile p99.9'u yüzlerce milisaniyeye çıkarabilir. Tail latency'deki gizemli "200 ms" ve "1 s" tepeleri çoğu zaman budur.

### Yazılım ve bulut bileşenleri (tipik aralıklar)

| İşlem | Tipik süre | Not |
|---|---|---|
| TLS 1.3 handshake (yeni) | 1 RTT + CPU | TLS 1.2'de 2 RTT. Süre büyük ölçüde mesafeye bağlı |
| TLS 1.3 resumption (0-RTT) | ~0 RTT ek | Replay riski yüzünden sadece idempotent isteklerde |
| DNS sorgusu (cache miss) | ~10–100 ms | Resolver'ın yakınlığına bağlı |
| Redis GET (aynı AZ) | ~0,2–1 ms | Neredeyse tamamı ağ RTT'si |
| Postgres indeksli SELECT (veri RAM'de) | ~0,1–1 ms | Client tarafından ölçülen, ağ dahil |
| Postgres SELECT (veri diskte, SSD) | ~1–5 ms | HDD'de 10–30 ms |
| Elasticsearch basit sorgu | ~5–50 ms | Shard sayısına ve sorguya bağlı |
| Lambda cold start (Node.js) | ~100–500 ms | Paket boyutu ve VPC ayarına bağlı |
| Lambda cold start (Java) | ~1–5 s | SnapStart ile büyük ölçüde azalır |

### Ezberlenecek oranlar

```text
SSD random read   ≈ RAM erişiminin   ~150×
Aynı DC RTT       ≈ RAM erişiminin   ~5.000×
Kıtalar arası RTT ≈ aynı DC RTT'nin  ~300×
HDD seek          ≈ SSD random'ın    ~100–500×
```

> 💡 **Pratik sonuç:** Bir isteğin içinde ağ çağrısı varsa, CPU'da yaptığın mikro optimizasyonlar genellikle gürültüdür. Önce **ağ round-trip sayısını** azalt (batch, pipelining, N+1 sorgu eliminasyonu), sonra gerisine bak.

---

## 2. 💾 Throughput ve IOPS

### Sıralı throughput

| Ortam | Throughput | Tipik kullanım |
|---|---|---|
| DDR5 RAM (kanal başına) | ~40–50 GB/s | Sunucularda 8–12 kanal → yüzlerce GB/s |
| NVMe SSD (PCIe 5.0) | ~10–14 GB/s | Yeni nesil yerel disk |
| NVMe SSD (PCIe 4.0) | ~5–7 GB/s | Production DB yerel disk |
| SATA SSD | ~500 MB/s | Eski / düşük maliyetli disk |
| HDD (7200 rpm) | ~150–250 MB/s | Arşiv, soğuk veri |
| 100 Gbps NIC | ~12,5 GB/s | Hyperscaler veri merkezi |
| 25 Gbps NIC | ~3 GB/s | Tipik bulut VM |
| 10 Gbps NIC | ~1,25 GB/s | Yaygın taban |
| 1 Gbps NIC | ~125 MB/s | Eski donanım |

> 🔢 **Bit ↔ byte:** Ağ hızları **bit**, disk hızları **byte** ile verilir. 1 Gbps ≈ 125 MB/s. Kapasite hesabında en sık yapılan hata 8 kat farkı unutmaktır.

### IOPS (random 4 KB)

| Ortam | IOPS |
|---|---|
| Kurumsal NVMe SSD | ~500 K – 1 M+ |
| Bulut blok disk (ör. AWS gp3) | 3.000 taban, provision ile on binlerce |
| Bulut yüksek performans disk (ör. AWS io2) | yüz binlerce |
| HDD 7200 rpm | **~80–100** |
| HDD 15.000 rpm | ~200 |

> **Pratik:** Bir HDD saniyede ~80 random okuma yapar, yani dakikada ~5.000. Veritabanının working set'i RAM'e sığmıyor ve disk HDD ise **IOPS senin tavanındır**. Bulutta da aynısı geçerli: provision ettiğin IOPS'u aşınca latency aniden artar.

---

## 3. 📐 Little's Law — Kapasitenin Anahtar Denklemi

$$L = \lambda \cdot W$$

- **L** = sistemde aynı anda bulunan ortalama iş sayısı (concurrency)
- **λ** = birim zamanda gelen iş sayısı (arrival rate, throughput)
- **W** = bir işin sistemde geçirdiği ortalama süre (**kuyrukta bekleme dahil**)

```mermaid
flowchart LR
  IN["Gelen istekler<br/>λ = 1.000 / sn"] --> SYS["Sistem<br/>aynı anda L = λ·W = 50 istek"]
  SYS --> OUT["Biten istekler"]
  W["Her istek ortalama<br/>W = 50 ms kalır"] -.- SYS
```

> **Formülün gücü:** Üç değişkenden ikisini biliyorsan üçüncüsü bellidir. Dağılım varsayımı gerektirmez; kararlı durumdaki her sistem için kanıtlanmış bir teoremdir.

### Vaka 1: Kaç worker / connection gerekir?

> Servis **1.000 RPS** alıyor, ortalama istek **50 ms** sürüyor.

$$L = 1000 \cdot 0{,}050 = 50 \text{ eşzamanlı istek}$$

Worker, thread veya event loop'ta bekleyen istek kapasitesi **en az 50** olmalı. Daha azsa istekler kuyrukta bekler, W büyür, L daha da büyür: kısır döngü.

### Vaka 2: DB connection pool

> Postgres'e saniyede 500 sorgu gidiyor, ortalama sorgu 20 ms.

$$L = 500 \cdot 0{,}020 = 10 \text{ connection}$$

Pool'u Little's Law sonucunun ~1,5 katıyla (15) başlat, p99 bekleme süresine bakarak ayarla. Çok büyük pool da zararlıdır: Postgres'te her connection bir process'tir ve fazlası CPU'yu context switch'e harcar.

> 💡 **İnce nokta:** Connection'ı **sadece sorgu süresince** tutuyorsan W = sorgu süresidir, isteğin tamamı değil. Transaction açıp içinde HTTP çağrısı yapan kod, connection'ı o çağrı boyunca da tutar ve pool ihtiyacını katlar.

### Vaka 3: Lambda concurrency

> Fonksiyon 100 RPS alıyor, ortalama 200 ms sürüyor.

$$L = 100 \cdot 0{,}200 = 20$$

Concurrency limitini 20'nin üstünde tut; spike'lar için ~%50 pay bırak (30).

> ⚠️ **Tuzak:** Little's Law **ortalamalar** ve **kararlı durum** için geçerlidir. Trafik ani yükseldiğinde L anlık olarak çok daha büyüktür. Kapasiteyi peak λ ve p99 W ile de hesapla.

---

## 4. 📈 Kuyruk Teorisi — Utilization Eğrisi

En basit kuyruk modeli M/M/1'de (rastgele gelişler, rastgele servis süreleri, tek sunucu) bir isteğin sistemde geçirdiği toplam süre:

$$W = \frac{S}{1-\rho}$$

- **S** = kuyruk yokken servis süresi
- **ρ** = utilization, yani sunucunun meşgul olduğu zaman oranı (0–1)

Kuyrukta bekleme süresi ise $W_q = S \cdot \frac{\rho}{1-\rho}$ olur.

### Sayısal sezgi

| Utilization (ρ) | Toplam süre / servis süresi | Bekleme / servis süresi | Anlamı |
|---|---|---|---|
| 0,5 | 2× | 1× | Rahat |
| 0,7 | 3,3× | 2,3× | Sağlıklı çalışma bölgesi |
| **0,8** | **5×** | **4×** | Pratik tavan |
| 0,9 | 10× | 9× | Küçük dalgalanma büyük gecikme yaratır |
| 0,95 | 20× | 19× | Kuyruk hızla birikir |
| 0,99 | 100× | 99× | Pratikte çalışmaz |

```mermaid
xychart-beta
  title "M/M/1: toplam süre / servis süresi"
  x-axis "Utilization" [0.1, 0.3, 0.5, 0.6, 0.7, 0.8, 0.85, 0.9, 0.95]
  y-axis "Kat" 0 --> 20
  line [1.1, 1.4, 2, 2.5, 3.3, 5, 6.7, 10, 20]
```

> 📐 **Doğru terim:** Eğri **eksponansiyel değil, hiperboliktir**: $1/(1-\rho)$. ρ 1'e yaklaştıkça sonsuza gider. Pratikteki sonuç aynı: %80'den sonra her ek yüzde puanı, gecikmeyi öncekinden çok daha fazla artırır.

> **Kural:** Web servislerini **ρ ≈ 0,6–0,7** civarında tut. Autoscaling'i CPU %70'te tetikle, %85'te değil. Yeni instance'ın ayağa kalkması dakikalar sürer; %85'te tetiklersen, kapasite gelene kadar p99 zaten patlamıştır.

> ⚠️ Gerçek sistemler M/M/1'den daha kötü davranabilir: istek boyutları çok değişkense (bazı istekler 100 kat uzun) eğri daha erken diklesir. Model sana **şekli** söyler, kesin sayıyı değil.

---

## 5. 📊 p50, p99, p99.9 — Tail Latency

### Yanlış: Ortalama

> 99 istek 10 ms, 1 istek 5 saniye sürsün. Ortalama ~60 ms çıkar. Bu sayı ne tipik kullanıcıyı (10 ms) ne de mağdur kullanıcıyı (5 s) anlatır.

### Doğru: Yüzdelikler

| Yüzdelik | Anlamı | Ne için kullanılır? |
|---|---|---|
| p50 (medyan) | İsteklerin yarısı bundan hızlı | Tipik deneyim |
| p95 | %95'i bundan hızlı | Genel sağlık |
| **p99** | %99'u bundan hızlı | Yaygın SLO hedefi |
| **p99.9** | %99,9'u bundan hızlı | Yüksek trafikli sistemler, fan-out |
| p99.99 | %99,99'u bundan hızlı | Çok büyük ölçek |

### Tail at Scale (Dean & Barroso, 2013)

Bir istek **N sunucuya paralel** gidiyor ve hepsinin cevabını bekliyorsa, en yavaş cevap toplam süreyi belirler. Her sunucunun %1 ihtimalle yavaş olduğunu varsayalım:

$$P(\text{istek yavaş}) = 1 - 0{,}99^{N}$$

```mermaid
xychart-beta
  title "Fan-out arttıkça yavaş isteklerin oranı (%)"
  x-axis "Paralel çağrı sayısı (N)" [1, 5, 10, 20, 50, 100]
  y-axis "Yavaş istek %" 0 --> 70
  bar [1, 4.9, 9.6, 18.2, 39.5, 63.4]
```

Makalenin ünlü örneği: Sunucuların p99'u 1 saniye olsun. İstek 100 sunucuya dağılıyorsa isteklerin **%63'ü** 1 saniyeden uzun sürer. Tek sunucuda "nadir" olan, fan-out'ta **normal** hâle gelir.

**Makaledeki çözümler:**

- **Hedged requests:** İstek, o tip isteklerin p95'i kadar sürede dönmezse **ikinci bir replikaya** da gönderilir; ilk gelen cevap kullanılır. Az ek yükle tail'i ciddi azaltır.
- **Tied requests:** İstek iki sunucuya birden gönderilir, ama her biri diğerinin kimliğini taşır. Sunucu işe başlarken diğerine "iptal et" mesajı yollar. Böylece iş iki kez yapılmaz.
- **Micro-partitioning:** Veriyi sunucu sayısından çok daha fazla küçük parçaya böl. Yavaş bir sunucudan parça taşımak kolaylaşır.
- **Latency-induced probation:** Sürekli yavaş cevap veren sunucuyu geçici olarak trafikten çıkar.

### p99 ≠ "kullanıcıların %1'i"

Bir sayfa açılışı **20 istek** yapıyorsa:

$$P(\text{hepsi p99 altında}) = 0{,}99^{20} \approx 0{,}82$$

Yani sayfa açılışlarının **~%18'i** en az bir p99-üstü istek içerir. Bir kullanıcı oturumda yüzlerce istek yapar; neredeyse her kullanıcı p99'u **mutlaka** yaşar. Bu yüzden p99 bir "uç durum" değil, kullanıcı deneyiminin parçasıdır.

---

## 6. ⚠️ Coordinated Omission — Ölçüm Hatası

> Gil Tene'nin adlandırdığı bu hata, çoğu yük testi aracının ve monitoring kodunun latency'yi **olduğundan iyi** göstermesine neden olur.

### Problem

Klasik (closed-loop) yük test aracı bir istek gönderir, cevabı bekler, sonra bir sonrakini gönderir. Sistem takıldığında araç da **beklemeye başlar** ve o sırada göndermesi gereken istekleri hiç göndermez. Böylece en kötü anlar ölçümden kaybolur.

```mermaid
sequenceDiagram
  participant C as Closed-loop araç
  participant S as Sistem
  participant O as Open-loop araç
  Note over S: 10 sn donma
  C->>S: istek 1
  S-->>C: 10 sn sonra cevap
  Note over C: Sadece 1 yavaş örnek kaydeder.<br/>Donma boyunca istek GÖNDERMEZ.
  O->>S: istek 1 (planlanan: t=0)
  O->>S: istek 2 (planlanan: t=0,01)
  O->>S: ... 1.000 istek
  S-->>O: hepsi donma bitince
  Note over O: Her isteğin gecikmesini PLANLANAN<br/>gönderim zamanından ölçer:<br/>10 sn, 9,99 sn, ... → gerçek tablo
```

### Gil Tene'nin klasik örneği

Bir sistem 100 saniye boyunca her isteğe 1 ms'de cevap veriyor, sonra **100 saniye tamamen donuyor**. Test aracı saniyede 100 istek göndermeye çalışıyor.

| | Closed-loop ölçüm | Gerçek (open-loop) |
|---|---|---|
| Örnek sayısı | 10.001 (donmada sadece 1) | 20.000 |
| Ortalama | ~10,9 ms | ~25 saniye |
| p99 | 1 ms | ~98 saniye |
| Max | 100 saniye | 100 saniye |

İlk sütuna bakan biri "p99 1 ms, harika" der. Oysa sistemi o 200 saniyede kullanan herkesin yarısı ortalama 50 saniye beklemiştir.

### Çözüm: Planlanan zamandan ölç (open-loop)

- Yük üreticisi istekleri **sabit bir hızla, planlanmış zamanlarda** gönderir. Sistem yavaşlasa da göndermeye devam eder.
- Gecikme, isteğin **gönderilmesi gereken** zamandan itibaren hesaplanır.
- Doğru ölçen araçlar: `wrk2`, `vegeta`, Gatling (open model injection), k6 (`constant-arrival-rate` executor).
- Yanlış ölçen (closed-loop) yaklaşımlar: `ab`, orijinal `wrk`, basit "gönder-bekle" döngüleri.

### Ölçüm aracı kontrol listesi

- [ ] Sabit hızda (open-loop) istek gönderebiliyor mu?
- [ ] Gecikmeyi planlanan gönderim zamanından mı ölçüyor?
- [ ] Sonuçları histogramla tutuyor mu, p99.9'u doğru hesaplayabiliyor mu?

---

## 7. 📏 HdrHistogram — Doğru Ölçüm

### Neden basit array yetmez?

100 milyon isteğin her birinin süresini tutmak 100M × 8 byte = **800 MB** bellek ister. Sabit genişlikli bucket kullanırsan da ikilemde kalırsın: dar bucket = çok fazla bucket, geniş bucket = düşük hassasiyet.

### HdrHistogram'ın çözümü

- Değerleri **logaritmik** gruplara, her grubun içini **lineer** alt bucket'lara böler.
- Böylece tüm aralıkta **sabit bağıl hassasiyet** sağlar: 1 µs da 1 saat de, örneğin 3 anlamlı basamakla tutulur.
- Örnek: 1 µs ile 1 saat arasını 3 anlamlı basamak hassasiyetle tutan bir histogram ~185 KB bellek kullanır (HdrHistogram dokümantasyonu).
- Kayıt işlemi sabit sürelidir, sıcak yolda kullanılabilir.

### Node.js'te yerleşik histogram

Node.js'in `perf_hooks.createHistogram()` fonksiyonu HdrHistogram tabanlıdır. Ek paket gerekmez:

```ts
import { createHistogram } from 'node:perf_hooks';

const latency = createHistogram(); // nanosaniye kaydeder

async function measured<T>(work: () => Promise<T>): Promise<T> {
  const start = process.hrtime.bigint();
  try {
    return await work();
  } finally {
    latency.record(process.hrtime.bigint() - start);
  }
}

// p99.9'u milisaniye olarak raporla
const p999Ms = latency.percentile(99.9) / 1e6;
```

### Birleştirme (merge)

Birden fazla pod'dan gelen yüzdelikleri **ortalaması alınarak birleştiremezsin**. Doğrusu histogramları birleştirip yüzdeliği sonra hesaplamaktır.

```ts
// ❌ Yanlış: yüzdeliklerin ortalaması anlamsızdır
const wrong = (pod1.percentile(99) + pod2.percentile(99)) / 2;

// ✅ Doğru: önce histogramları birleştir, sonra yüzdeliği hesapla
const total = createHistogram();
total.add(pod1);
total.add(pod2);
const right = total.percentile(99);
```

Prometheus'ta da aynı kural geçerli:

```promql
histogram_quantile(
  0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

Önce bucket'ları `sum by (le)` ile **birleştir**, sonra quantile hesapla. Prometheus **Summary** tipindeki hazır quantile'lar pod'lar arasında birleştirilemez; bu yüzden servisler arası toplanacak metriklerde histogram kullan. Klasik histogram'da sonuç bucket sınırları kadar hassastır; bucket'ları SLO eşiğin etrafında sık seç.

---

## 8. 🎯 Pratik Kapasite Hesabı (Vakalar)

### Vaka 1: E-ticaret peak günü

> Kampanya günü trafiği normalin **15 katı**: 200 RPS → 3.000 RPS. Bir istek ortalama 80 ms sürüyor, bunun **40 ms**'si DB sorgusu. DB connection limiti 100.

İsteklerin değil, **DB sorgularının** connection tuttuğuna dikkat:

$$L_{DB} = 3000 \cdot 0{,}040 = 120 \text{ connection}$$

Limit 100 olduğu için DB darboğaz. Seçenekler:

```mermaid
flowchart TB
  P["Peak'te 120 connection gerek<br/>limit 100"] --> A & B & C
  A["Cache (Redis)<br/>okumaların %60'ı cache'ten"] --> A2["120 × 0,4 = 48 ✅<br/>en ucuz ve en etkili"]
  B["Read replica<br/>okuma/yazma ayrımı"] --> B2["Yük ikiye bölünür<br/>replication lag'i kabul et"]
  C["Connection pooler<br/>(PgBouncer)"] --> C2["Connection'ları paylaştırır<br/>DB CPU'su yetiyorsa"]
```

> Ayrıca uygulama tarafında 3.000 × 0,080 = **240 eşzamanlı istek** taşıyabilecek worker kapasitesi gerekir. İki hesap ayrı ayrı yapılır.

### Vaka 2: Microservice fan-out

> API gateway 8 servise paralel çağrı yapıyor, hepsini bekliyor. Her servisin p99'u 50 ms.

$$P(\text{en az biri yavaş}) = 1 - 0{,}99^{8} \approx \%7{,}7$$

Yani sayfanın **p92'si**, servislerin p99'una denk gelir. Sayfa için p99 = 50 ms hedefliyorsan, her servisin bu süreyi **p99,87**'de tutturması gerekir ($0{,}99^{1/8} \approx 0{,}9987$). Fan-out arttıkça servislere düşen hedef sertleşir.

Çözümler: kritik olmayan çağrılara timeout + varsayılan değer, en yavaş servislere hedged request, fan-out sayısını azaltmak.

### Vaka 3: Kafka consumer kapasitesi

> Saniyede 10.000 mesaj üretiliyor, bir consumer bir mesajı 5 ms'de işliyor (sıralı).

$$\text{Tek consumer} = \frac{1}{0{,}005} = 200 \text{ mesaj/sn} \qquad \text{Gereken consumer} = \frac{10000}{200} = 50$$

Bir partition'ı aynı anda tek consumer okuyabildiği için **en az 50 partition** gerekir. Büyüme ve yeniden dengeleme payı için partition sayısını baştan daha yüksek seç (ör. 64–100); partition sayısını sonradan artırmak key → partition eşlemesini değiştirir.

> 💡 İşleme I/O ağırlıklıysa (ör. her mesajda bir HTTP çağrısı), consumer içinde **key bazında sırayı koruyarak** paralel işlemek, partition sayısını artırmaktan daha ucuz olabilir.

### Vaka 4: Session storage

> 10 milyon günlük aktif kullanıcı, kullanıcı başına günde ortalama 30 dakika aktiflik, session boyutu 2 KB, TTL 30 dakika.

1. **Ortalama aktif kullanıcı:** 30 dk / 24 saat = 1/48 → 10M / 48 ≈ **208 K**.
2. **Peak:** Trafik gün içine eşit dağılmaz; akşam peak'i ortalamanın ~3 katı olsun → **~625 K**.
3. **TTL etkisi:** Kullanıcı çıktıktan sonra session 30 dakika daha yaşar. Aktif kullanıcı sayısı kadar "son 30 dakikada çıkmış" session da tutulur → **~1,25 M** session.
4. **Bellek:** 1,25 M × (2 KB veri + ~100 byte Redis key overhead) ≈ **~2,6 GB**.

Ortalamayla yapılan ilk hesap 416 MB derdi; peak ve TTL hesaba katılınca **6 kat** fazlası çıktı. HA için primary + replica, farklı AZ'lerde.

### Vaka 5: Egress maliyeti ve CDN yanılgısı

> Günde 1 TB video internete servis ediliyor (ayda ~30 TB). AWS'de internete egress liste fiyatı ilk 10 TB için ~$0,09/GB, sonraki kademe ~$0,085/GB (güncel fiyatı kontrol et).

$$10.000 \cdot 0{,}09 + 20.000 \cdot 0{,}085 \approx \$2.600 / \text{ay}$$

**Yaygın yanılgı:** "Önüne CDN koyarız, %90 cache hit olur, maliyet onda birine iner." Yanlış. S3 → CloudFront arası ücretsizdir, ama CloudFront'tan kullanıcıya giden trafik **yine ücretlidir** ve liste fiyatı S3 egress'ine yakındır. CDN'in getirisi:

- ✅ Kullanıcıya düşük latency
- ✅ Origin'in (S3/sunucu) yükünün azalması
- ⚠️ Maliyette ciddi düşüş, ancak **taahhütlü/özel fiyatlandırma** veya egress ücreti almayan sağlayıcılarla gelir

> **Ders:** Maliyet tahmininde "hangi trafik nereden nereye gidiyor, hangisi ücretli?" haritasını çıkar. Detay: [FinOps & Cloud Maliyet](finops-cloud-maliyet.md).

---

## 9. 🧠 Sayısal Sezgi Egzersizleri

> Staff+ mühendis bu soruları birkaç dakikada, kâğıt kalemle cevaplayabilmeli.

### Soru 1
> Postgres'te 100 milyon satırlık tabloda indeksli kolondan tek satır okuyorsun. Veri RAM'de değilse en kötü durumda ne kadar sürer?

<details>
<summary>Cevap</summary>

B-tree'nin dallanma sayısı yüzler mertebesinde → derinlik ≈ log₁₀₀(10⁸) = **4 seviye**. Üst seviyeler neredeyse her zaman RAM'dedir; en kötü durumda 1–2 index sayfası + 1 heap sayfası (satırın kendisi) diskten okunur:

- **SSD:** 3 × ~0,1 ms ≈ **< 1 ms**
- **HDD:** 3 × ~5–10 ms ≈ **15–30 ms**

Veri RAM'deyse ~0,1 ms. HDD ile SSD arasındaki 30 kat fark, "DB yavaş" şikâyetlerinin çoğunun açıklamasıdır.

</details>

### Soru 2
> 1 GB veriyi başka kıtaya (RTT 150 ms) 1 Gbps hat üzerinden tek TCP bağlantısıyla göndermek ne kadar sürer?

<details>
<summary>Cevap</summary>

Teorik: 1 GB / 125 MB/s = **8 saniye**.

Ama TCP aynı anda en fazla **pencere boyutu** kadar onaylanmamış veri gönderebilir. Hattı doldurmak için gereken pencere = **bandwidth-delay product**:

$$125 \text{ MB/s} \times 0{,}15 \text{ s} \approx 19 \text{ MB}$$

Pencere bunun altında kalırsa (ör. 4 MB), throughput = 4 MB / 0,15 s ≈ 27 MB/s → **~40 saniye**. Üstüne slow start ve paket kaybı eklenir.

Çözüm: TCP buffer'larını büyütmek, **paralel akışlar** (multipart upload) veya BBR gibi modern congestion control.

</details>

### Soru 3
> Tek bir pod'da kaç WebSocket bağlantısı tutabilirim?

<details>
<summary>Cevap</summary>

İlk duvar **file descriptor limitidir**: Linux'ta varsayılan soft limit çoğu zaman 1.024'tür, mutlaka artırılır.

Ephemeral port **sunucu tarafında sorun değildir**; gelen bağlantıların hepsi aynı porta gelir, bağlantıyı (kaynak IP, kaynak port, hedef IP, hedef port) dörtlüsü ayırt eder. Ephemeral port limiti, **dışarı** bağlantı açan tarafta (LB → backend, proxy) önemlidir.

Asıl tavanlar **bellek** (bağlantı başına buffer + uygulama state'i, onlarca KB olabilir) ve **mesaj başına CPU**'dur. İyi ayarlanmış sunucular yüz binlerce, hatta milyonlarca bağlantı tutabilir.

Pratik sınırı çoğu zaman donanım değil **blast radius** belirler: Pod ölünce bağlı herkes aynı anda yeniden bağlanır. Pod başına bağlantıyı, reconnect fırtınasını (jitter ile) kaldırabileceğin seviyede tut. Bkz. [Postmortem Arşivi](postmortem-arsivi.md).

</details>

### Soru 4
> Redis'e 10.000 key yazıyorsun, her komut 1 ms dönüyor. Ne kadar sürer?

<details>
<summary>Cevap</summary>

Tek bağlantı, sıralı: 10.000 × 1 ms = **10 saniye**. Sürenin neredeyse tamamı ağ round-trip'i; Redis o sırada boş bekliyor.

**Pipelining** ile komutlar cevap beklenmeden arka arkaya gönderilir → birkaç round-trip + işlem süresi ≈ **onlarca milisaniye**. Aynı iş ~100 kat hızlanır.

</details>

### Soru 5
> JWT doğrulaması CPU'da ne kadar sürer? Saniyede kaç doğrulama yapabilirim?

<details>
<summary>Cevap</summary>

- **RS256 (RSA-2048) doğrulama:** RSA'da doğrulama, imzalamadan çok daha ucuzdur (küçük public exponent). Çekirdek başına saniyede **on binlerce** doğrulama yapılabilir (~20–50 µs). Pahalı olan imzalamadır (~1 ms).
- **ES256 doğrulama:** RS256 doğrulamadan birkaç kat yavaştır.
- **HS256:** Mikrosaniye altı ile birkaç mikrosaniye arası.

Sonuç: API gateway'de JWT doğrulaması nadiren darboğazdır. HS256'ya geçmek için performans iyi bir gerekçe değildir; HS256 ortak gizli anahtar demektir ve token'ı doğrulayan her servis token **üretebilir** hâle gelir. Kendi ortamında `openssl speed rsa2048` ile ölç.

</details>

---

## ⚠️ Kapasite Planlama Anti-Pattern'leri

| Anti-Pattern | Neden Tehlikeli | Doğru Yaklaşım |
|---|---|---|
| **Ortalama ile planlama** | Tail latency'yi gizler | p50 + p99 + p99.9 ile planla |
| **Peak'i hesaplamamak** | Ortalamada yeterli kaynak, peak'te çöküş | Peak/ortalama oranını ölç (çoğu zaman 3–10×), pay bırak |
| **Pay bırakmamak** | %80 üstünde gecikme hiperbolik artar | Hedef %60–70; autoscaling %70'te tetiklensin |
| **Tek boyutlu bakış** | Sadece CPU izlenir; bellek, disk, connection pool kaçar | USE metodu: her kaynak için Utilization, Saturation, Errors |
| **Coordinated omission** | Yük testi gerçek p99'u göstermez | Open-loop test (wrk2, vegeta, k6 constant-arrival-rate) |
| **"Instance ekleriz, olur"** | Stateful bileşenler (DB, cache) yatay ölçeklenmez | Darboğazı bul; sharding planı, connection pool hesabı |
| **Bit/byte karışıklığı** | 8 kat hatalı kapasite | Ağ = bit, disk = byte; hesabı birim yazarak yap |

---

## 🎯 Staff+ Kapasite Kontrol Listesi

### Yeni servis launch öncesi

- [ ] Peak trafik tahmini yapıldı mı? (ortalama × peak katsayısı)
- [ ] Little's Law ile worker ve connection pool ihtiyacı hesaplandı mı?
- [ ] p99 latency SLO'su tanımlı mı?
- [ ] Darboğaz bileşeni belli mi? (CPU, bellek, DB connection, ağ, IOPS)
- [ ] Autoscaling eşikleri ve üst sınırları tanımlı mı?

### Çeyreklik kapasite review

- [ ] Utilization trendleri ve 6 aylık projeksiyon incelendi mi?
- [ ] DB connection pool kullanımı %70'in altında mı?
- [ ] Disk büyüme hızı provision edilen alanla uyumlu mu?
- [ ] Son 3 ayda open-loop yük testi yapıldı mı?
- [ ] İstek başına maliyet trendi izleniyor mu?

### Incident sonrası

- [ ] Kök nedende kapasite varsa pay artırıldı mı?
- [ ] Cascading failure senaryosu test edildi mi?
- [ ] Postmortem'e kestirim hesabı eklendi mi?

---

## 📚 İleri Okuma

- Colin Scott — [Latency Numbers Every Programmer Should Know (interaktif)](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- Jeffrey Dean, Luiz André Barroso — [*The Tail at Scale*](https://research.google/pubs/the-tail-at-scale/), Communications of the ACM, 2013
- Gil Tene — *How NOT to Measure Latency* (Strange Loop 2015)
- Brendan Gregg — *Systems Performance*, 2. baskı, Bölüm 2: Methodologies
- Neil Gunther — *Guerrilla Capacity Planning*
- Aleksey Shipilёv — [*Nanotrusting the Nanotime*](https://shipilev.net/blog/2014/nanotrusting-nanotime/)
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram) · [Node.js `perf_hooks.createHistogram`](https://nodejs.org/api/perf_hooks.html)

> [⬅️ Pratik klasörü](README.md) · [📚 Sözlük](../glossary/terim-sozlugu.md) · [🔬 Kaynakça](../kaynakca.md)
