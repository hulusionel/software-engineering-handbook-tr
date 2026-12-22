# 📊 Designing Data-Intensive Applications (DDIA) — Türkçe Kapsamlı Rehber

> **Kitap:** Martin Kleppmann, *Designing Data-Intensive Applications: The Big
> Ideas Behind Reliable, Scalable, and Maintainable Systems* (O'Reilly, 2017).
> **2. baskı:** Martin Kleppmann ve Chris Riccomini, O'Reilly, Mart 2026
> ([yazarın duyurusu](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html)).

Bu rehber kitabın çevirisi değil. Kitabın fikirlerini kendi örneklerimizle,
kendi diyagramlarımızla ve TypeScript (Node 24, `strict`) kod parçalarıyla
anlatıyor. Tırnak içinde ve isimle verilen cümleler kaynağından alınmıştır;
geri kalanı açıklama ve yorumdur. Bölüm numaraları 1. baskıyı izler, çünkü
Türkçe kaynakların ve ders notlarının çoğu hâlâ o numaralandırmayı kullanıyor.
2. baskının farkları ilgili yerlerde ayrıca not edildi.

Kitabın çıkış noktası şu gözlem: bugün yazılan uygulamaların çoğunda asıl zorluk
CPU gücü değil, **verinin kendisi**. Ne kadar veri var, ne kadar karmaşık, ne
hızla değişiyor? Kitap bu soruların arkasındaki mekanizmaları (index'ler,
replikasyon, sharding, transaction'lar, consensus, log'lar) tek tek açar ve her
birinin **neyi garanti ettiğini, neyi garanti etmediğini** gösterir. Bir
veritabanının dokümantasyonundaki "eventual consistency", "snapshot isolation"
ya da "at-least-once" ifadesini okuyunca kafanda somut bir resim oluşuyorsa kitap
amacına ulaşmıştır.

Rehberi okurken aklında tutman gereken üç fikir:

1. **Her garanti bir bedelle gelir.** Daha güçlü tutarlılık daha fazla
   koordinasyon, dolayısıyla daha fazla gecikme ve daha az kullanılabilirlik
   demektir. Kitabın tamamı bu trade-off'ları görünür kılmaya çalışır.
2. **Pazarlama terimleri tanımlı değildir, mekanizmalar tanımlıdır.** "ACID",
   "consistency", "exactly-once" gibi kelimeler farklı ürünlerde farklı
   anlamlara gelir. Hangi anomaliyi önlediğini sor.
3. **Ağ, saat ve süreçler güvenilmezdir.** Dağıtık sistem tasarımı, bu
   güvensizliği varsayıp yine de doğru çalışan algoritmalar kurmaktır.

---

## 📖 İçindekiler

- [Kitabın haritası ve 2. baskı](#kitabın-haritası-ve-2-baskı)

**Bölüm I — Veri sistemlerinin temelleri**

1. [Güvenilir, Ölçeklenebilir, Bakımı Kolay Uygulamalar](#1--güvenilir-ölçeklenebilir-bakımı-kolay-uygulamalar)
2. [Veri Modelleri ve Sorgu Dilleri](#2--veri-modelleri-ve-sorgu-dilleri)
3. [Depolama ve Veri Çekme](#3--depolama-ve-veri-çekme)
4. [Encoding ve Evrim](#4--encoding-ve-evrim)

**Bölüm II — Dağıtık veri**

5. [Replikasyon](#5--replikasyon)
6. [Partitioning (Sharding)](#6--partitioning-sharding)
7. [Transaction'lar](#7--transactionlar)
8. [Dağıtık Sistemlerin Sorunları](#8--dağıtık-sistemlerin-sorunları)
9. [Tutarlılık ve Konsensus](#9--tutarlılık-ve-konsensus)

**Bölüm III — Türetilmiş veri**

10. [Batch Processing](#10--batch-processing)
11. [Stream Processing](#11--stream-processing)
12. [Veri Sistemlerinin Geleceği](#12--veri-sistemlerinin-geleceği)

**Kapanış**

- [Büyük tablo: kavramlar ve trade-off'lar](#büyük-tablo-kavramlar-ve-trade-offlar)
- [Sık yapılan yanılgılar](#sık-yapılan-yanılgılar)
- [2017'den bu yana neler değişti?](#2017den-bu-yana-neler-değişti)
- [Kaynaklar ve ilgili rehberler](#kaynaklar-ve-ilgili-rehberler)

---

## Kitabın haritası ve 2. baskı

Kitap üç kısımdan oluşur. Birinci kısım **tek bir makinedeki** veri sistemini
anlatır: veri nasıl modellenir, diske nasıl yazılır, ağ üzerinden nasıl
taşınır. İkinci kısım veriyi **birden fazla makineye** dağıtınca ortaya çıkan
sorunları ele alır. Üçüncü kısım ise bir sistemin verisinden **türetilen**
verileri (index, cache, analitik tablo, arama motoru) ve bunları üreten batch
ve stream işlemeyi anlatır.

```mermaid
flowchart TB
  subgraph K1["Kısım I — Temeller (tek makine)"]
    C1["1 Güvenilirlik, ölçek, bakım"]
    C2["2 Veri modelleri"]
    C3["3 Depolama motorları"]
    C4["4 Encoding ve evrim"]
  end
  subgraph K2["Kısım II — Dağıtık veri"]
    C5["5 Replikasyon"]
    C6["6 Partitioning"]
    C7["7 Transaction'lar"]
    C8["8 Dağıtık sistem sorunları"]
    C9["9 Tutarlılık ve consensus"]
  end
  subgraph K3["Kısım III — Türetilmiş veri"]
    C10["10 Batch"]
    C11["11 Stream"]
    C12["12 Geleceğe bakış"]
  end
  K1 --> K2 --> K3
  C5 --> C9
  C8 --> C9
  C10 --> C12
  C11 --> C12
```

### 2. baskıda ne değişti?

2. baskı (Kleppmann ve Chris Riccomini, O'Reilly, Mart 2026) aynı büyük
fikirleri korur ama bulut servislerini ve son yıllarda yaygınlaşan mimarileri
daha merkezî bir yere koyar. Doğrulayabildiğimiz yapısal farklar:

- **Birinci bölüm yeniden yazıldı.** Yeni başlık *Trade-Offs in Data Systems
  Architecture*. Bölüm, mimari kararları üç eksende tartışır: operasyonel
  (OLTP) ve analitik sistemler, bulut servisi ve kendi barındırdığın
  (self-hosted) sistem, tek düğümlü ve dağıtık sistem.
- **Güvenilirlik, ölçeklenebilirlik ve bakım kolaylığı ikinci bölüme taşındı.**
  Başlık *Defining Nonfunctional Requirements*; performans ölçümü, yükün
  modellenmesi, arızalar ve karmaşıklık yönetimi burada.
- **"Partitioning" bölümünün adı "Sharding" oldu** (2. baskıda 7. bölüm).
  Kavram aynı; sektörde daha yaygın olan isim tercih edildi.

Bu rehberdeki bölüm numaraları 1. baskıya göredir. 2. baskının ayrıntılı
içerik listesini kendin kontrol etmek istersen O'Reilly sayfasına bakabilirsin;
biz burada yalnızca doğrulayabildiğimiz farkları yazdık.

---

# BÖLÜM I — Veri Sistemlerinin Temelleri

---

## 1. 🏗️ Güvenilir, Ölçeklenebilir, Bakımı Kolay Uygulamalar

Tipik bir veri yoğun uygulama hazır yapı taşlarını birleştirir: kalıcı veri
için veritabanı, pahalı sonuçları saklamak için cache, arama için index,
asenkron işler için mesaj kuyruğu, büyük veriyi toplu işlemek için batch
işler. Bu parçaları birleştirdiğin anda **sen de bir veri sistemi tasarlamış
olursun**: "cache'i ne zaman invalidate edeceğim?", "kuyruk dolarsa ne olacak?",
"index ile veritabanı uyumsuz kalırsa kim fark edecek?" gibi soruların sahibi
artık sensin.

```mermaid
flowchart LR
  U["İstemci"] --> API["Uygulama kodu"]
  API --> DB[("Birincil veritabanı")]
  API --> C[("Cache")]
  API --> Q["Mesaj kuyruğu"]
  DB -- "değişiklikler (CDC)" --> S[("Arama index'i")]
  Q --> W["Worker"]
  W --> E["E-posta / dış servis"]
```

Kitap bu sistemlerden üç özellik bekler: **güvenilirlik**, **ölçeklenebilirlik**
ve **bakım kolaylığı**. 2. baskıda bunlar "nonfunctional requirements"
(işlevsel olmayan gereksinimler) başlığı altında toplanır.

### 1.1 Güvenilirlik (Reliability) 🛡️

Kabaca: **bir şeyler ters gittiğinde bile sistemin doğru çalışmaya devam
etmesi.** Burada iki terimi ayırmak önemli:

- **Fault (arıza):** Sistemin bir bileşeninin beklenen davranıştan sapması.
  Bir diskin bozulması, bir sürecin çökmesi, bir ağ paketinin kaybolması.
- **Failure (çöküş, hizmet kaybı):** Sistemin bütün olarak kullanıcıya
  beklenen hizmeti verememesi.

Fault olasılığını sıfıra indirmek mümkün değil. Hedef, fault'ların
**failure'a dönüşmesini engelleyen** (fault-tolerant) bir sistem kurmak.
Bunu sınamanın bir yolu, fault'ları bilerek üretmektir: Netflix'in Chaos Monkey
aracı üretimde rastgele makineleri kapatarak ekiplerin bu durumu gerçekten
tolere edip etmediğini sınar. Bu pratiğe **chaos engineering** denir.

```mermaid
flowchart LR
  F["Fault<br/>ör. bir disk bozuldu"] --> D{"Sistem tolere<br/>edebiliyor mu?"}
  D -- "Evet: replika,<br/>retry, failover" --> OK["Kullanıcı fark etmez"]
  D -- "Hayır" --> X["Failure<br/>kullanıcı hata görür"]
```

#### Donanım arızaları

Kitap, sabit disklerin ortalama arızaya kadar geçen süresinin (MTTF) yaklaşık
**10 ila 50 yıl** olduğunu aktarır. Tek bir disk için uzun bir süre gibi
görünür, ama 10.000 diskli bir kümede bu, ortalama **günde bir disk** arızası
demektir. Ölçek büyüdükçe "nadir" olay sıradan hale gelir.

Klasik çözüm donanım yedekliliğidir: RAID, çift güç kaynağı, yedek sunucu.
Bulut ortamında ise sanal makinelerin haber verilmeden kaybolabildiği kabul
edilir; bu yüzden tek makinenin kaybını yazılım düzeyinde tolere eden
(replikasyon, otomatik failover) tasarımlar tercih edilir. Bu yaklaşımın bir
yan faydası da rolling upgrade'dir: düğümleri tek tek yamalayıp yeniden
başlatırken sistem hizmet vermeye devam eder.

#### Yazılım hataları

Donanım arızaları genellikle **birbirinden bağımsızdır**: bir diskin bozulması
diğerinin bozulma olasılığını pek artırmaz. Yazılım hataları ise
**korelasyonludur**: aynı kod her düğümde çalıştığı için bir bug tüm düğümlerde
aynı anda tetiklenebilir. Kitabın verdiği örnek 30 Haziran 2012'deki artık
saniyedir (leap second): Linux çekirdeğindeki bir bug yüzünden birçok uygulama
aynı anda askıda kaldı.

Diğer tipik örnekler:

- Paylaşılan bir kaynağı (CPU, bellek, disk, bant genişliği) tüketen bir süreç.
- Bağımlı olunan bir servisin yavaşlaması ve bunun zincirleme çöküşe
  (cascading failure) yol açması.
- Belirli bir girdi gelince her düğümü çökerten bir parse hatası.

Tek bir çözüm yok. İşe yarayanlar: varsayımları dikkatle düşünmek, test,
süreç izolasyonu, çökmesine izin verip yeniden başlatma, üretimde ölçüm ve
alarm. Ayrıca sistem kendi kendini kontrol edebilir: bir mesaj kuyruğu
"giren mesaj sayısı = çıkan mesaj sayısı" değişmezliğini sürekli doğrulayıp
sapınca alarm üretebilir.

#### Operatör ve insan hataları

Kitap, büyük internet servisleri üzerine yapılmış bir çalışmayı aktarır:
operatörlerin yaptığı **konfigürasyon hataları kesintilerin başlıca
nedeniydi**, donanım arızaları ise kesintilerin yalnızca **%10–25'inde** rol
oynuyordu. İnsanları suçlamak yerine sistemi hata yapmayı zorlaştıracak ve
hatanın etkisini sınırlayacak şekilde tasarlamak gerekir:

- Doğru şeyi yapmayı kolay, yanlış şeyi yapmayı zor kılan API ve yönetim
  arayüzleri.
- Gerçek veriyle ama gerçek kullanıcıyı etkilemeden deneme yapılabilen
  sandbox ortamları.
- Birim testlerden uçtan uca testlere kadar katmanlı test.
- Hızlı geri alma (rollback), kademeli dağıtım (önce kullanıcıların küçük bir
  yüzdesine), yanlış hesaplanmış veriyi yeniden hesaplama araçları.
- Ayrıntılı telemetri: metrik, log ve izleme (tracing).

#### Güvenilirlik ne kadar önemli?

"Bu sadece bir dahili araç" denen sistemler de güvenilir olmalı. Bir şirketin
fatura verisi bozulursa yasal sorun çıkar; bir ailenin fotoğraf arşivi kaybolursa
geri gelmez. Bazen bilinçli olarak güvenilirlikten ödün verilir (örneğin bir
prototipte), ama bu kararın **bilinçli** verilmesi gerekir.

### 1.2 Ölçeklenebilirlik (Scalability) 📈

"Bu sistem ölçeklenebilir mi?" sorusu tek başına anlamsızdır. Doğru soru:
**"Yük şu şekilde artarsa sistem nasıl davranır ve bununla başa çıkmak için
hangi kaynakları eklememiz gerekir?"**

#### Yükü tanımlamak

Önce yükü sayılarla tanımlaman gerekir. Bu sayılara **load parameters** denir:
saniyedeki istek sayısı, okuma/yazma oranı, aynı anda aktif kullanıcı sayısı,
cache isabet oranı. Hangisinin önemli olduğu mimariye bağlıdır.

Kitabın 1. baskısındaki klasik örnek Twitter'ın ana sayfa zaman akışıdır (home
timeline). Kitap, Twitter mühendislerinin 2012'de paylaştığı verileri aktarır:

- Tweet gönderme: ortalama **4,6 bin** istek/sn, zirvede **12 bin**'in üzeri.
- Ana sayfa zaman akışını okuma: **300 bin** istek/sn.

Saniyede 12 bin yazma tek başına zor değil. Zorluk **fan-out**'tan gelir: her
kullanıcı birçok kişiyi takip eder ve birçok kişi tarafından takip edilir. Bir
tweet'i takipçilerin akışına iki şekilde ulaştırabilirsin:

```mermaid
flowchart TB
  subgraph R["Yaklaşım 1: fan-out on read"]
    direction LR
    R1["Kullanıcı akışını açar"] --> R2["Takip ettiklerini bul"]
    R2 --> R3["Hepsinin son tweet'lerini çek"]
    R3 --> R4["Birleştir, zamana göre sırala"]
  end
  subgraph W["Yaklaşım 2: fan-out on write"]
    direction LR
    W1["Kullanıcı tweet atar"] --> W2["Takipçi listesini bul"]
    W2 --> W3["Her takipçinin akış<br/>cache'ine tweet'i ekle"]
    W3 --> W4["Okuma: cache'ten tek sorgu"]
  end
```

- **Fan-out on read:** Yazma ucuz (tweet tek tabloya eklenir), okuma pahalı
  (her akış açılışında yüzlerce kullanıcının tweet'leri birleştirilir).
- **Fan-out on write:** Okuma ucuz (akış önceden hesaplanmış), yazma pahalı.
  Kitaba göre bir tweet ortalama yaklaşık 75 takipçiye ulaşıyordu; yani
  saniyede 4,6 bin tweet, akış cache'lerine saniyede yaklaşık
  4,6 bin × 75 ≈ **345 bin yazma** demekti.

Okumalar yazmalardan iki mertebe fazla olduğu için Twitter ikinci yaklaşıma
geçti. Ama bazı hesapların on milyonlarca takipçisi vardı; tek bir tweet on
milyonlarca cache yazması demekti. Bu yüzden **hibrit** bir yaklaşım
benimsendi: çoğu kullanıcının tweet'leri yazma anında dağıtıldı, çok fazla
takipçisi olan hesapların tweet'leri ise okuma anında akışa karıştırıldı. Burada
**takipçi sayısının dağılımı** (ortalama değil, uç değerler) en önemli load
parameter'dır.

> Not: Bu sayılar 2012'ye aittir ve bir mimari düşünme örneği olarak
> kullanılır. Şirketin bugünkü mimarisi hakkında bir şey söylemez.

#### Performansı tanımlamak: ortalama değil, yüzdelik

Bir web servisinde önemli olan genellikle **response time**'dır: isteğin
gönderilmesiyle cevabın alınması arasındaki süre. Aynı istek bile her seferinde
farklı sürede cevaplanır (GC duraklaması, bir paketin yeniden gönderilmesi, disk
erişimi). Bu yüzden response time tek bir sayı değil, bir **dağılımdır**.

Ortalama (aritmetik ortalama) bu dağılımı iyi anlatmaz, çünkü "tipik bir
kullanıcı ne yaşıyor?" sorusunu cevaplamaz. Bunun yerine **percentile**
(yüzdelik) kullanılır:

- **p50 (medyan):** İsteklerin yarısı bundan hızlı, yarısı yavaş.
- **p95, p99, p999:** İsteklerin %95'i, %99'u, %99,9'u bundan hızlı. Bunlara
  **tail latency** (kuyruk gecikmesi) denir.

Kendi örneğimiz: 1000 isteğin 990'ı 50 ms, 10'u 3 saniye sürsün. Ortalama
`(990 × 50 + 10 × 3000) / 1000 = 79,5 ms` çıkar; sağlıklı görünür. Ama p99
yaklaşık 3 saniyedir: her yüz kullanıcıdan biri üç saniye bekliyor.

Kitap, Amazon'un dahili servislerin response time gereksinimlerini
**p99,9** üzerinden tanımladığını aktarır. Gerekçe ilginçtir: en yavaş
isteklere maruz kalan müşteriler çoğu zaman hesabında en çok veri olanlardır,
çünkü en çok alışveriş yapan onlardır; yani en değerli müşteriler. Öte yandan
p99,99'u optimize etmek, elde edilen faydaya göre çok pahalı bulunmuştur.

Yüzdelikleri hesaplamak için tüm değerleri sıralayıp ilgili sıradaki değeri
almak yeterli. Üretimde ise milyonlarca ölçümü saklamak yerine HdrHistogram,
t-digest gibi yaklaşık algoritmalar kullanılır.

```ts
// Basit percentile hesabı: nearest-rank yöntemi.
// Üretimde histogram tabanlı yaklaşık bir yapı tercih edilir.
export function percentile(samples: number[], p: number): number {
  if (samples.length === 0) throw new Error('no samples');
  if (p <= 0 || p > 100) throw new RangeError('p must be in (0, 100]');
  const sorted = [...samples].sort((a, b) => a - b);
  const rank = Math.ceil((p / 100) * sorted.length);
  return sorted[rank - 1]!;
}

const ms = [...Array(990).fill(50), ...Array(10).fill(3000)];
percentile(ms, 50); // 50
percentile(ms, 99.5); // 3000
```

**Tail latency amplification:** Bir kullanıcı isteği arka planda birden fazla
servise paralel çağrı yapıyorsa, en yavaş çağrı tüm isteği bekletir. Her
backend çağrısının yalnızca %1'i yavaş olsa bile, 100 paralel çağrı yapan bir
istekte en az bir çağrının yavaş olma olasılığı `1 − 0,99^100 ≈ %63`'tür.

```mermaid
flowchart LR
  U["Kullanıcı isteği"] --> G["API gateway"]
  G --> A["Servis A: 20 ms"]
  G --> B["Servis B: 25 ms"]
  G --> C["Servis C: 900 ms<br/>(p99'a denk geldi)"]
  A --> M["Cevap ancak en yavaş<br/>çağrı bitince döner: ~900 ms"]
  B --> M
  C --> M
```

Bu yüzden her dış çağrıya **timeout** konur, gerektiğinde aynı isteği ikinci
bir replikaya da gönderen "hedged request" tekniği kullanılır ve yüzdelikler
**istemci tarafında** ölçülür. Sunucu tarafında ölçülen süre, isteğin kuyrukta
beklediği zamanı göstermeyebilir (head-of-line blocking).

#### SLO, SLA ve kullanılabilirlik

Yüzdelikler sıklıkla hizmet seviyesi hedeflerinde (SLO) ve sözleşmelerinde
(SLA) kullanılır. Örneğin: "medyan response time 200 ms'nin, p99 ise 1
saniyenin altında olacak ve servis zamanın %99,9'unda cevap verecek."

| Kullanılabilirlik | Yıllık izin verilen kesinti (yaklaşık) |
|---|---|
| %99 | 3,65 gün |
| %99,9 | 8,77 saat |
| %99,99 | 52,6 dakika |
| %99,999 | 5,26 dakika |

#### Yükle başa çıkmak

- **Dikey ölçekleme (scale up):** Daha güçlü bir makineye geçmek. Basittir;
  ama maliyet doğrusal artmaz ve bir noktada daha büyük makine yoktur.
- **Yatay ölçekleme (scale out):** Yükü birden çok makineye dağıtmak
  (**shared-nothing** mimari). Teorik olarak sınırsızdır ama dağıtık sistemin
  tüm karmaşıklığını getirir.
- **Elastik sistemler:** Yük artınca otomatik kaynak ekler. Yükün tahmin
  edilemediği durumlarda faydalıdır, ama operasyonel sürprizleri de vardır.

Stateless servisleri yatay ölçeklemek kolaydır. **Stateful** veri sistemlerini
dağıtmak ise zordur; bu yüzden uzun süre "veritabanını tek makinede tut,
gerekirse büyüt" yaklaşımı yaygındı. Dağıtık veritabanları olgunlaştıkça bu
denge değişiyor.

Önemli bir uyarı: **her ölçekte işe yarayan tek bir mimari yoktur.** Saniyede
100.000 küçük istek alan bir sistem ile dakikada 3 büyük istek alan bir sistem,
toplam veri hacmi aynı olsa bile çok farklı tasarlanır. Erken aşamadaki bir
ürün için en önemli özellik genellikle ölçek değil, **hızlı değişebilmektir**.

### 1.3 Bakım Kolaylığı (Maintainability) 🔧

Kitabın bu bölümdeki gözlemi: yazılımın maliyetinin büyük kısmı ilk
geliştirmede değil, **sürdürmededir**: hataları düzeltmek, sistemi işletmek,
yeni platformlara taşımak, yeni ihtiyaçlara uyarlamak, teknik borcu ödemek.
Kitap bakım kolaylığını üç ilkeye ayırır:

**1. Operability (işletilebilirlik).** Operasyon ekibinin sistemi sorunsuz
işletebilmesi. İyi bir sistem: içini görünür kılar (metrik, log), otomasyonu
destekler, tek bir makineye bağımlı olmaz, iyi dokümante edilmiştir, makul
varsayılanlarla gelir ve kendi kendini toparlayabilir ama gerektiğinde
yöneticinin müdahalesine izin verir.

**2. Simplicity (basitlik).** Karmaşıklık her şeyi yavaşlatır ve bug riskini
artırır. Kitap, Moseley ve Marks'ın *Out of the Tar Pit* (2006) makalesindeki
ayrımı kullanır: problemin doğasından gelen **essential complexity** ile
uygulamanın kendisinin yarattığı **accidental complexity**. İkincisini
azaltmanın en güçlü aracı **iyi soyutlamalardır**. SQL, karmaşık disk
yapılarını ve eşzamanlılık kontrolünü gizleyen böyle bir soyutlamadır.

**3. Evolvability (geliştirilebilirlik).** Gereksinimler sürekli değişir:
yeni özellikler, yeni yasal düzenlemeler, büyüyen veri. Sistemin değişmeye
açık olması basitliği ve iyi soyutlamaları gerektirir. Agile, TDD ve
refactoring bu ilkenin kod düzeyindeki karşılıklarıdır. Kitap aynı fikri
veri sistemi düzeyinde tartışır: şema evrimi (bölüm 4) ve türetilmiş veriyi
yeniden hesaplayabilmek (bölüm 10–12) bunun örnekleridir.

---

## 2. 📊 Veri Modelleri ve Sorgu Dilleri

Uygulamalar katman katman veri modellerinden oluşur. Sen gerçek dünyayı
nesnelerle modellersin; bu nesneleri JSON, tablo ya da graf olarak saklarsın;
veritabanı onları baytlara çevirir; donanım baytları elektrik sinyaline çevirir.
Her katman altındakinin karmaşıklığını gizler. Seçtiğin veri modeli ise **hangi
soruların kolay, hangilerinin zor cevaplandığını** belirler.

### 2.1 SQL ve ilişkisel model 🗃️

Edgar F. Codd'un 1970'te önerdiği modelde veri **ilişkilere** (relation, SQL'de
tablo) ayrılır; her ilişki sırasız bir **satır** (tuple) kümesidir. İlişkisel
model 1980'lerin ortasından itibaren baskın hale geldi ve bugün hâlâ çoğu iş
uygulamasının temelidir.

```sql
CREATE TABLE users (
  id         BIGSERIAL PRIMARY KEY,
  name       TEXT NOT NULL,
  email      TEXT NOT NULL UNIQUE,
  city_id    BIGINT NOT NULL REFERENCES cities(id)
);

CREATE TABLE orders (
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id),
  total      NUMERIC(12, 2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Son 30 günde en çok harcayan 10 kullanıcı ve şehirleri
SELECT u.name, c.name AS city, SUM(o.total) AS spent
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN cities c ON c.id = u.city_id
WHERE o.created_at > now() - interval '30 days'
GROUP BY u.name, c.name
ORDER BY spent DESC
LIMIT 10;
```

#### Impedance mismatch

Uygulama kodu genellikle nesnelerle çalışır; ilişkisel tablolar ise düzdür. Bir
kullanıcının profilini (birden fazla adres, iş geçmişi, ilgi alanları) nesne
olarak tutmak doğaldır; tablolara bölmek ise bir çeviri katmanı (ORM) gerektirir.
Bu uyumsuzluğa **object-relational impedance mismatch** denir.

#### Neden ID kullanırız? (Normalization)

Kullanıcının şehrini `"İstanbul"` metni olarak mı, yoksa `cities` tablosuna
bir ID olarak mı saklamalı? ID kullanmanın faydaları:

- Yazım tutarlılığı: herkes aynı "İstanbul" kaydını seçer.
- Güncelleme kolaylığı: şehrin adı değişirse tek yerde değişir.
- Yerelleştirme: şehir adı kullanıcının diline göre gösterilebilir.
- Daha iyi arama: "Marmara bölgesindeki kullanıcılar" sorgusu şehir kaydındaki
  bölge bilgisiyle yapılabilir.

Bilginin tek bir yerde tutulması fikrine **normalization** denir. Bedeli:
veriyi okurken **join** gerekir. Çoğa-bir (many-to-one) ilişkiler, yani birçok
kullanıcının aynı şehirde yaşaması, ilişkisel modelde doğal, belge modelinde
ise zordur.

### 2.2 Belge modeli (Document) 📄

Belge veritabanları (MongoDB, Couchbase, CouchDB vb.) her kaydı JSON benzeri,
kendi içinde iç içe yapılar barındıran bir **belge** olarak saklar.

```json
{
  "_id": "u_1001",
  "name": "Deniz Kaya",
  "cityId": "c_34",
  "addresses": [
    { "label": "ev", "district": "Kadıköy", "line": "Örnek Sk. 1" },
    { "label": "iş", "district": "Şişli", "line": "Deneme Cd. 5" }
  ],
  "interests": ["koşu", "fotoğraf"]
}
```

Bu yapı bir **ağaçtır**: bir kullanıcının birden fazla adresi var (bire-çok,
one-to-many), adresler kullanıcıya aittir ve başka biriyle paylaşılmaz. Belge
modeli bu tür veride parlar:

- **Locality (yerellik):** Profilin tamamı tek okumayla gelir. İlişkisel bir
  şemada aynı bilgi için birden fazla tablo veya join gerekebilir.
- **Esnek şema:** Belgeler arasında alan farkı olabilir. Daha doğru terimle bu
  **schema-on-read**'dir: şema yine vardır ama veritabanı yazarken zorlamaz,
  okuyan kod yorumlar. İlişkisel model ise **schema-on-write** uygular.

Zayıf yanları:

- **Join desteği zayıf ya da sınırlı.** Çoğa-bir ve çoğa-çok ilişkilerde ya
  veriyi kopyalarsın (denormalization, tutarsızlık riski), ya da join'i
  uygulama kodunda yaparsın.
- **Belgenin içindeki bir parçaya doğrudan referans verilemez** ("3. adres"
  gibi), erişim belgenin bütünü üzerinden yapılır.
- **Büyük belgeleri güncellemek pahalı olabilir;** belge büyürse veritabanı
  çoğu zaman tamamını yeniden yazar. Bu yüzden belgeleri küçük tutmak önerilir.

Uygulama tarafında join yapacaksan, **döngü içinde sorgu atma**. Önce ihtiyaç
duyduğun ID'leri topla, sonra tek bir `$in` sorgusuyla çek ve yalnızca gereken
alanları al (projection):

```ts
import type { Collection } from 'mongodb';

interface Order {
  _id: string;
  userId: string;
  total: number;
  createdAt: Date;
}
interface User { _id: string; name: string; cityId: string }

// N+1 yerine 2 sorgu: siparişler + ilgili kullanıcılar tek seferde.
export async function ordersWithUserNames(
  orders: Collection<Order>,
  users: Collection<User>,
  since: Date,
): Promise<Array<{ orderId: string; total: number; userName: string }>> {
  const recent = await orders
    .find({ createdAt: { $gte: since } }, {
      projection: { _id: 1, userId: 1, total: 1 },
      maxTimeMS: 2_000,
    })
    .limit(500)
    .toArray();

  const ids = [...new Set(recent.map((o) => o.userId))];
  const found = await users
    .find({ _id: { $in: ids } }, {
      projection: { _id: 1, name: 1 },
      maxTimeMS: 2_000,
    })
    .toArray();

  const nameById = new Map(found.map((u) => [u._id, u.name]));
  return recent.map((o) => ({
    orderId: o._id,
    total: o.total,
    userName: nameById.get(o.userId) ?? 'bilinmiyor',
  }));
}
```

#### Belge ve ilişkisel modeller birbirine yaklaşıyor

PostgreSQL ve MySQL JSON sütunlarını ve bunlar üzerinde index'i destekliyor;
MongoDB ise `$lookup` ile join'e benzer bir işlem ve çok belgeli transaction
sunuyor. Seçim artık "hangisi daha iyi" değil, **verinin şekli** üzerinden
yapılmalı:

```mermaid
flowchart TB
  Q{"Verinin şekli nasıl?"}
  Q -- "Ağaç: bir kayıt ve ona ait<br/>alt kayıtlar, birlikte okunur" --> D["Belge modeli rahat"]
  Q -- "Çok sayıda çoğa-bir ve<br/>çoğa-çok ilişki" --> R["İlişkisel model rahat"]
  Q -- "Her şey her şeyle ilişkili,<br/>ilişkinin kendisi sorgulanıyor" --> G["Graf modeli rahat"]
```

### 2.3 Sorgu dilleri: bildirimsel ve buyurgan

SQL **bildirimsel (declarative)** bir dildir: *ne* istediğini söylersin, *nasıl*
bulunacağını veritabanının sorgu optimizer'ı seçer. Buyurgan (imperative) kodda
ise adımları sen yazarsın:

```ts
interface Animal { name: string; family: string }

// Buyurgan: adımları ve sırayı sen belirliyorsun.
function sharks(animals: Animal[]): Animal[] {
  const result: Animal[] = [];
  for (const a of animals) {
    if (a.family === 'Sharks') result.push(a);
  }
  return result;
}
// Bildirimsel karşılığı:
//   SELECT * FROM animals WHERE family = 'Sharks';
```

Bildirimsel sorgunun avantajları: daha kısadır; veritabanı yeni bir index
eklendiğinde sorguyu değiştirmeden hızlanabilir; sonuç sırası belirtilmediği
için veritabanı işi **paralel** yürütmekte serbesttir. Aynı fikir web'de de
vardır: CSS bildirimsel, DOM'u JavaScript ile adım adım değiştirmek buyurgan.

MongoDB'nin eski `mapReduce` komutu buyurgan ve bildirimsel arasında bir
yerdeydi; MongoDB 5.0'da kullanımdan kaldırıldı (deprecated) ve yerine
bildirimsel **aggregation pipeline** önerildi.

### 2.4 Graf modelleri 🕸️

Çoğa-çok ilişkiler verinin merkezindeyse graf modeli doğal hale gelir: sosyal
ağlar, yol haritaları, dolandırıcılık tespiti, bilgi grafları. Bir graf
**düğümlerden (vertex)** ve **kenarlardan (edge)** oluşur. Graf modelinin
gücü, farklı türden düğümleri tek bir yapıda tutabilmesidir.

```mermaid
flowchart LR
  A(("Ece")) -- "ARKADAŞ" --> B(("Mert"))
  A -- "SATIN_ALDI" --> P["Kamp çadırı"]
  B -- "SATIN_ALDI" --> P
  B -- "SATIN_ALDI" --> S["Uyku tulumu"]
  A -- "YAŞIYOR" --> I["İzmir"]
  I -- "İÇİNDE" --> T["Türkiye"]
```

**Property graph** modelinde (Neo4j, Amazon Neptune vb.) her düğüm ve kenarın
etiketi ve özellikleri vardır. Neo4j'nin sorgu dili **Cypher**'dır:

```cypher
// Ece'nin arkadaşlarının aldığı ama Ece'nin almadığı ürünler
MATCH (me:Person {name: 'Ece'})-[:ARKADAŞ]-(friend:Person),
      (friend)-[:SATIN_ALDI]->(p:Product)
WHERE NOT (me)-[:SATIN_ALDI]->(p)
RETURN p.name, count(friend) AS score
ORDER BY score DESC
```

Aynı sorgu SQL'de de yazılabilir, ama değişken uzunlukta yollar ("İzmir'in
içinde bulunduğu her bölge, ülke, kıta") için SQL'de `WITH RECURSIVE` gerekir ve
sorgu birkaç kat uzar. Graf dilleri bu tür yol geçişlerini (traversal) birinci
sınıf olarak destekler.

Diğer graf yaklaşımları: **triple store** modeli (her bilgi
`(özne, yüklem, nesne)` üçlüsüdür; sorgu dili SPARQL) ve eski ama zarif bir
mantık dili olan **Datalog**. Kitap bunları da tanıtır; günlük işte en sık
karşına çıkacak olan property graph ve Cypher'dır.

### 2.5 Ne zaman hangisi? 🤔

| | İlişkisel | Belge | Graf |
|---|---|---|---|
| Veri şekli | Tablolar, çok sayıda ilişki | Ağaç, birlikte okunan kayıtlar | Yoğun çoğa-çok ilişkiler |
| Şema | Schema-on-write | Genellikle schema-on-read | Genellikle esnek |
| Join | Güçlü | Sınırlı veya uygulamada | Yol geçişi birinci sınıf |
| Tipik kullanım | Sipariş, muhasebe, envanter | İçerik, profil, katalog | Öneri, dolandırıcılık, ağ analizi |
| Örnekler | PostgreSQL, MySQL, Oracle | MongoDB, Couchbase | Neo4j, Neptune |

Eski tablolarda sık görülen "SQL dikey ölçeklenir, NoSQL yatay ölçeklenir"
genellemesi yanıltıcıdır. Ölçeklenme veri modelinin değil, sistemin
**replikasyon ve sharding** tasarımının özelliğidir (bölüm 5 ve 6). Bugün
yatay ölçeklenen ilişkisel veritabanları da (CockroachDB, YugabyteDB, Spanner
gibi) tek makinede çalışan belge veritabanları da vardır. Aynı şekilde
"ilişkisel = ACID, NoSQL = eventual consistency" eşlemesi de artık geçerli
değil; her ürünün garantilerine ayrıca bakmak gerekir.

Birden fazla veri modelini aynı sistemde, her birini en uygun olduğu iş için
kullanmaya **polyglot persistence** denir. Bedeli, bu sistemleri birbiriyle
tutarlı tutma işinin sana kalmasıdır (bölüm 11 ve 12).

---

## 3. 💾 Depolama ve Veri Çekme

Bir veritabanının temelde iki işi vardır: veri verildiğinde **saklamak**, sonra
istendiğinde **geri vermek**. Kendi depolama motorunu yazmayacaksın, ama
hangisini seçeceğini ve nasıl ayarlayacağını bilmek için içeride ne olduğunu
anlaman gerekir. Özellikle iki büyük aile var: **log-structured** motorlar ve
**page-oriented** motorlar (B-tree).

### 3.1 En basit veritabanı: append-only log 📝

İki satırlık bir "veritabanı" düşün: `set` her çağrıda dosyanın sonuna
`anahtar,değer` satırı ekler; `get` dosyayı baştan sona tarar ve o anahtarın
**son** değerini döndürür. Yazma çok hızlıdır (sadece sona ekleme), okuma ise
veri büyüdükçe yavaşlar: O(n).

Burada **log** kelimesi "uygulama log'u" anlamında değil, **yalnızca sona
eklenebilen kayıt dizisi** anlamında kullanılıyor. Kitabın en önemli
kavramlarından biridir ve replikasyonda, stream processing'de tekrar karşımıza
çıkacak.

Okumayı hızlandırmak için **index** gerekir: asıl veriden türetilmiş, aramayı
hızlandıran ek bir yapı. Her index yazmayı yavaşlatır, çünkü her yazmada index
de güncellenir. Bu yüzden veritabanları varsayılan olarak her şeyi index'lemez;
hangi index'lerin gerektiğine sen karar verirsin.

#### Hash index (Bitcask yaklaşımı)

En basit index: bellekte, her anahtarın dosyadaki **byte offset**'ini tutan bir
hash map. Riak'ın varsayılan depolama motoru Bitcask bu şekilde çalışır.

```ts
import { appendFile, open } from 'node:fs/promises';

// Öğretici, tek süreçli bir Bitcask benzeri: değerler dosyanın sonuna
// eklenir, bellekteki Map her anahtarın son kaydının yerini tutar.
export class HashIndexedLog {
  private readonly index = new Map<string, { pos: number; len: number }>();
  private size = 0;

  constructor(private readonly path: string) {}

  async set(key: string, value: string): Promise<void> {
    const line = `${JSON.stringify([key, value])}\n`;
    const buf = Buffer.from(line, 'utf8');
    await appendFile(this.path, buf);
    this.index.set(key, { pos: this.size, len: buf.length });
    this.size += buf.length;
  }

  async get(key: string): Promise<string | undefined> {
    const at = this.index.get(key);
    if (!at) return undefined;
    const fh = await open(this.path, 'r');
    try {
      const buf = Buffer.alloc(at.len);
      await fh.read(buf, 0, at.len, at.pos);
      const [, value] = JSON.parse(buf.toString('utf8')) as [string, string];
      return value;
    } finally {
      await fh.close();
    }
  }
}
```

Gerçek bir motorda çözülmesi gereken sorunlar:

- **Disk dolması:** Log sonsuza kadar büyüyemez. Çözüm, log'u belirli
  boyuttaki **segment**'lere bölmek ve arka planda **compaction** yapmak:
  her anahtarın yalnızca son değerini tutup eski kayıtları atmak.
- **Silme:** Silinen anahtar için özel bir **tombstone** kaydı eklenir;
  compaction o anahtarın eski değerlerini atar.
- **Çökme sonrası kurtarma:** Bellekteki hash map kaybolur. Bitcask her
  segment için index'in bir kopyasını diske yazar ki yeniden başlatma hızlı
  olsun.
- **Yarım yazılmış kayıtlar:** Checksum ile tespit edilip atlanır.
- **Eşzamanlılık:** Genellikle tek bir yazıcı thread vardır; segmentler
  değişmez (immutable) olduğu için okumalar paralel yapılabilir.

```mermaid
flowchart LR
  subgraph S1["Segment 1 (eski)"]
    A1["sayaç: 1"] --- A2["renk: mavi"] --- A3["sayaç: 2"]
  end
  subgraph S2["Segment 2 (eski)"]
    B1["sayaç: 3"] --- B2["renk: yeşil"]
  end
  S1 --> M["Compaction + merge<br/>her anahtarın son değeri"]
  S2 --> M
  M --> N["Yeni segment:<br/>sayaç: 3, renk: yeşil"]
```

Neden yerinde güncelleme yerine sona ekleme? Sıralı yazma, rastgele yazmadan
çok daha hızlıdır (HDD'de büyük fark, SSD'de daha küçük ama yine var). Ayrıca
değişmez segmentlerde çökme anında yarım kalmış bir üzerine yazma olmaz.
Sınırlamaları: tüm anahtarlar **belleğe sığmalı** ve **aralık sorguları**
(`k0001` ile `k0999` arası) verimsizdir.

### 3.2 SSTable ve LSM-tree 🌲

Segment dosyalarındaki kayıtları **anahtara göre sıralı** tutarsak bu yapıya
**SSTable** (Sorted String Table) denir. Sıralı olmanın getirdikleri:

- **Merge verimli:** Birden fazla segment, mergesort'taki gibi yan yana
  okunarak birleştirilir; dosyalar belleğe sığmasa da olur.
- **Seyrek index yeter:** Her anahtarı index'lemek gerekmez. Birkaç kilobaytta
  bir anahtar tutmak yeterlidir; aranan anahtar iki index girişi arasındaysa o
  aralık taranır.
- **Sıkıştırma:** İki index girişi arasındaki blok sıkıştırılarak yazılabilir.

Peki yazmalar rastgele sırada gelirken dosyayı nasıl sıralı tutarız? Bellekte
sıralı bir yapı kullanarak. Bu tasarıma **LSM-tree** (Log-Structured
Merge-Tree) denir; LevelDB, RocksDB, Cassandra, ScyllaDB ve HBase gibi
sistemlerin temelindedir.

```mermaid
flowchart TB
  W["Yazma isteği"] --> WAL["1. Write-ahead log'a ekle<br/>(çökme sonrası kurtarma için)"]
  WAL --> MT["2. Memtable'a ekle<br/>(bellekte sıralı ağaç)"]
  MT -- "eşik aşılınca flush" --> L0["3. Yeni SSTable olarak<br/>diske yaz"]
  L0 --> CP["4. Arka planda compaction:<br/>SSTable'ları birleştir"]
  R["Okuma isteği"] --> RM["Memtable'a bak"]
  RM -- "yoksa" --> BF{"Bloom filter:<br/>bu SSTable'da<br/>olabilir mi?"}
  BF -- "kesinlikle yok" --> NX["Bir sonraki (daha eski)<br/>SSTable'a geç"]
  BF -- "olabilir" --> RD["Seyrek index ile<br/>bloğu oku"]
```

Okuma sırası **yeniden eskiye** doğrudur: önce memtable, sonra en yeni SSTable,
sonra bir öncekine. Var olmayan bir anahtarı aramak bu yüzden pahalı olabilir;
tüm SSTable'lara bakmak gerekir. **Bloom filter** bunu ucuzlatır: "bu anahtar bu
dosyada **kesinlikle yok**" diyebilir. Yanlış pozitif olabilir (yok olduğu
halde "olabilir" der), yanlış negatif olmaz.

#### Compaction stratejileri

- **Size-tiered:** Benzer boyuttaki SSTable'lar birikince daha büyük bir
  SSTable'a birleştirilir. Yazma maliyeti düşüktür; ama aynı anahtarın
  birçok kopyası farklı dosyalarda kalabildiği için okuma ve geçici disk
  kullanımı artar. Cassandra'nın klasik varsayılanıdır.
- **Leveled:** Veri seviyelere ayrılır; her seviye bir öncekinin yaklaşık 10
  katı büyüklüktedir (LevelDB'de L1 ≈ 10 MB, L2 ≈ 100 MB, ...). L1 ve
  sonrasında her seviyede anahtar aralıkları örtüşmez, yani bir anahtar her
  seviyede en fazla bir dosyada olabilir. Okuma ve disk kullanımı daha iyidir,
  ama veri seviyeler arasında defalarca yeniden yazıldığı için **write
  amplification** artar. LevelDB ve RocksDB'nin varsayılanıdır.

Üç "amplification" kavramı bu dengeyi anlatır: **write amplification** (bir
mantıksal yazma için diske kaç kat yazıldığı), **read amplification** (bir
okuma için kaç dosyaya bakıldığı) ve **space amplification** (eski kopyalar
yüzünden kullanılan fazladan disk).

### 3.3 B-tree 🌳

B-tree 1970'lerden beri ilişkisel veritabanlarının standart index yapısıdır ve
çoğu belge veritabanı da kullanır. Log-structured motorlardan farklı olarak
veriyi değişken boyutlu segmentlere değil, sabit boyutlu **sayfalara (page)**
böler ve sayfaları **yerinde günceller**. Geleneksel sayfa boyutu 4 KB'tır;
PostgreSQL varsayılan olarak 8 KB, MySQL InnoDB 16 KB kullanır.

```mermaid
flowchart TB
  ROOT["Kök sayfa<br/>| 100 | 300 |"]
  ROOT -->|"< 100"| P1["| 30 | 60 |"]
  ROOT -->|"100–300"| P2["| 180 | 240 |"]
  ROOT -->|"> 300"| P3["| 450 | 700 |"]
  P2 -->|"< 180"| L1["Yaprak: 100..179<br/>değerler veya satır referansları"]
  P2 -->|"180–240"| L2["Yaprak: 180..239"]
  P2 -->|"> 240"| L3["Yaprak: 240..299"]
```

`key = 205` araması: kökte 100 ile 300 arası → ortadaki sayfa; orada 180 ile 240
arası → ortadaki yaprak; yaprakta 205 bulunur. Bir sayfanın çocuk sayısına
**branching factor** denir; tipik olarak birkaç yüzdür.

**Kaç seviye gerekir?** Kitabın hesabıyla 4 KB sayfalı, branching factor'ı 500
olan 4 seviyeli bir ağaç yaklaşık **256 TB** veri tutabilir:
`500^4 ≈ 6,25 × 10^10` yaprak sayfa, her biri 4 KB. Yani milyarlarca kaydı
bulmak için bile birkaç sayfa okuması yeterlidir. Üst seviyeler genellikle
bellekte cache'lendiği için pratikte disk erişimi daha da azdır.

**Ekleme ve bölünme:** Yeni anahtarın düşeceği yaprakta yer yoksa yaprak ikiye
bölünür ve üst sayfadaki referanslar güncellenir. Bu, ağacın her zaman
**dengeli** kalmasını sağlar.

**Çökme güvenliği:** Bir bölünme birden fazla sayfayı değiştirir. Ortada çökme
olursa ağaç bozulabilir. Bu yüzden B-tree motorları her değişikliği önce
**write-ahead log**'a (WAL, redo log) yazar; çökme sonrası WAL'dan ağaç tutarlı
duruma getirilir. Bazı motorlar (LMDB gibi) yerinde güncelleme yerine
**copy-on-write** kullanır: değişen sayfa yeni bir yere yazılır, üst sayfalar
yeni sayfayı gösterecek şekilde güncellenir.

### 3.4 B-tree ve LSM-tree karşılaştırması

Genel kural olarak LSM-tree'ler **yazmada**, B-tree'ler **okumada** daha hızlı
kabul edilir. Ama bu bir başlangıç tahmini; gerçek cevap iş yüküne bağlıdır ve
kendi verinle ölçmeden karar verilmemelidir.

| | B-tree | LSM-tree |
|---|---|---|
| Yazma | Her yazma en az iki kez diske gider (WAL + sayfa); küçük değişiklikte tüm sayfa yazılır | Sıralı yazma, genelde daha yüksek throughput |
| Okuma | Bir anahtar tam bir yerde; tahmin edilebilir | Birden fazla SSTable'a bakmak gerekebilir |
| Disk kullanımı | Sayfalarda boşluk (fragmentation) kalır | Daha sıkı, daha iyi sıkıştırılır |
| Gecikme tahmini | Daha öngörülebilir | Compaction arka planda kaynak tüketir; p99'da sıçramalar olabilir |
| Transaction ve kilit | Her anahtar tek yerde olduğundan aralık kilitleri ağaca doğrudan bağlanabilir | Mümkün (RocksDB transaction destekler), ama tasarım farklı |
| Örnekler | PostgreSQL, MySQL InnoDB, SQL Server, MongoDB WiredTiger (varsayılan) | RocksDB, LevelDB, Cassandra, ScyllaDB, HBase |

LSM tarafında dikkat edilmesi gereken bir operasyonel risk var: yazma hızı,
compaction'ın yetişebileceği hızı geçerse diskte birleştirilmemiş segmentler
birikir, okumalar yavaşlar ve sonunda disk dolar. Bu yüzden compaction
gecikmesini izlemek gerekir.

### 3.5 Diğer index yapıları

- **Secondary index:** Birincil anahtar dışındaki bir alana göre arama. Anahtar
  benzersiz değildir; index girdisi ya eşleşen satır ID'lerinin listesini
  tutar ya da anahtara satır ID'si eklenerek benzersiz yapılır.
- **Clustered index:** Satırın kendisi index içinde saklanır. MySQL InnoDB'de
  birincil anahtar böyledir; secondary index'ler birincil anahtarı gösterir.
- **Heap file + index:** Satırlar ayrı bir dosyada (heap) durur, index'ler o
  dosyadaki konumu gösterir. PostgreSQL bu yaklaşımı kullanır.
- **Covering index:** Sorgunun ihtiyaç duyduğu sütunları index'in içinde de
  tutar; sorgu tabloya gitmeden index'ten cevaplanır.
- **Çok sütunlu (concatenated) index:** `(soyad, ad)` gibi; sütunların sırası
  önemlidir. Çok boyutlu aralık sorguları (enlem **ve** boylam aralığı) için
  R-tree gibi uzamsal index'ler gerekir.
- **Full-text ve bulanık arama:** Lucene (Elasticsearch, Solr) terimlerden
  belgelere giden bir index tutar; bunun için SSTable benzeri bir yapı
  kullanır.

#### Bellek içi veritabanları

RAM ucuzladıkça veri kümesinin tamamı bellekte tutulabilir hale geldi (Redis,
VoltDB, Memcached). İlginç olan nokta şu: bellek içi veritabanlarının hız
avantajı yalnızca diskten okumamalarından gelmez; çünkü disk tabanlı bir motor
da sık okunan sayfaları zaten cache'ler. Asıl avantaj, veriyi **diske yazılacak
biçime encode etme maliyetinden** kurtulmaktır. Ayrıca diskte modellemesi zor
veri yapıları (Redis'in sorted set'i, priority queue'su) sunabilirler.
Kalıcılık için log veya periyodik snapshot kullanılır.

### 3.6 OLTP ve OLAP 📊

Veritabanlarına iki farklı erişim deseni vardır:

| | OLTP (transaction processing) | OLAP (analytic processing) |
|---|---|---|
| Okuma deseni | Anahtarla az sayıda kayıt | Çok sayıda kaydın birkaç sütunu üzerinde aggregate |
| Yazma deseni | Rastgele, düşük gecikmeli, kullanıcı girdisi | Toplu yükleme (ETL) veya olay akışı |
| Kim kullanır | Son kullanıcı, uygulama | Analist, raporlama, ML |
| Veri ne gösterir | Verinin güncel hali | Zaman içindeki olay geçmişi |
| Boyut | GB–TB | TB–PB |
| Örnekler | PostgreSQL, MySQL | BigQuery, Snowflake, Redshift, ClickHouse |

Analitik sorgular OLTP veritabanını zorlar ve kullanıcı trafiğini
yavaşlatabilir. Bu yüzden analiz için ayrı bir **data warehouse** kurulur.
OLTP sistemlerinden veri **ETL** (Extract–Transform–Load) süreçleriyle ya da
değişiklik akışıyla (CDC, bölüm 11) buraya taşınır.

Warehouse'larda tipik şema **star schema**'dır: ortada her satırı bir olay olan
büyük bir **fact table** (ör. her satış), etrafında bu olayın "kim, ne, nerede,
ne zaman" boyutlarını tutan **dimension table**'lar (müşteri, ürün, mağaza,
tarih).

```mermaid
erDiagram
  FACT_SALES }o--|| DIM_PRODUCT : product_id
  FACT_SALES }o--|| DIM_STORE : store_id
  FACT_SALES }o--|| DIM_DATE : date_id
  FACT_SALES }o--|| DIM_CUSTOMER : customer_id
  FACT_SALES {
    bigint date_id
    bigint product_id
    bigint store_id
    bigint customer_id
    int quantity
    numeric net_price
  }
```

### 3.7 Sütun bazlı depolama (column-oriented) 🧱

Fact table'lar milyarlarca satır ve yüzlerce sütun içerebilir; ama tipik bir
analitik sorgu bunlardan yalnızca 4–5 tanesine bakar. Satır bazlı depolamada
her satır diskte ardışık durduğundan, gereksiz sütunlar da diskten okunur.
**Sütun bazlı** depolamada her sütun ayrı saklanır; sorgu yalnızca ihtiyaç
duyduğu sütunları okur.

```mermaid
flowchart LR
  subgraph ROW["Satır bazlı: satırlar ardışık"]
    direction TB
    r1["1 | Ankara | 2026-01-03 | 120"]
    r2["2 | İzmir | 2026-01-03 | 80"]
    r3["3 | Ankara | 2026-01-04 | 95"]
  end
  subgraph COL["Sütun bazlı: sütunlar ayrı dosyalar"]
    direction TB
    c1["id: 1, 2, 3"]
    c2["şehir: Ankara, İzmir, Ankara"]
    c3["tarih: ..."]
    c4["tutar: 120, 80, 95"]
  end
  Q["SELECT şehir, SUM(tutar)<br/>GROUP BY şehir"] -.->|"yalnızca bu iki<br/>sütun okunur"| COL
```

Dikkat edilmesi gereken nokta: her sütun dosyasında satırlar **aynı sırada**
olmalıdır. 23. satırın tarihi, tarih dosyasındaki 23. değerdir.

**Sıkıştırma:** Bir sütundaki değerler çoğu zaman tekrar eder (şehir, ürün
kategorisi). Bu yüzden sütunlar çok iyi sıkıştırılır:

- **Bitmap encoding:** Her farklı değer için bir bit dizisi. `şehir = Ankara`
  için `1, 0, 1, ...`. `WHERE şehir IN ('Ankara', 'İzmir')` sorgusu iki bitmap'in
  bit düzeyinde OR'u olur.
- **Run-length encoding:** Bitmap'lerde ardışık sıfırlar ve birler sayı
  olarak saklanır (`0 × 9, 1 × 3, 0 × 120 ...`).

Sıkıştırılmış veri CPU cache'ine daha çok sığar; modern motorlar veriyi
**vektörel işleme** ile parça parça, SIMD komutlarıyla işler.

**Sıralama:** Satırlar sık sorgulanan bir sütuna (ör. tarih) göre sıralanırsa
hem aralık sorguları hızlanır hem de o sütun run-length encoding ile çok iyi
sıkışır. Bazı sistemler aynı veriyi farklı sıralarla birden fazla kopya
halinde tutar; zaten replikasyon için kopya tutulacaksa, her kopyanın farklı
sıralanması sorgulara göre en uygununu seçmeyi sağlar.

**Yazma:** Sütun bazlı depolamada B-tree gibi yerinde güncelleme zordur. Bu
yüzden LSM'e benzer bir yaklaşım kullanılır: yazmalar önce bellekte birikir,
sonra toplu olarak sütun dosyalarına birleştirilir.

**Materialized view ve data cube:** Sık kullanılan aggregate'ler (günlük, ürün
bazında toplam satış) önceden hesaplanıp saklanabilir. Sorgu hızlanır, ama
önceden hesaplanmamış bir boyutta soru sormak esnekliğini kaybedersin.

### 3.8 Ölçek sezgisi için gecikme mertebeleri

Aşağıdaki tablo kitaptan değil; yaygın olarak paylaşılan donanım
ölçümlerinden derlenmiş **mertebe** değerleridir. Donanıma ve ortama göre bir
mertebe sapabilir. Amaç kesin sayı vermek değil, "bu işlem ötekinden kaç kat
yavaş?" sezgisini kurmaktır.

| İşlem | Yaklaşık süre | Not |
|---|---|---|
| L1 cache erişimi | ~1 ns | |
| Ana bellekten okuma | ~100 ns | L1'den ~100 kat yavaş |
| NVMe SSD rastgele okuma | ~10–100 µs | RAM'den ~100–1000 kat yavaş |
| Aynı veri merkezinde ağ gidiş-dönüşü | ~0,1–0,5 ms | |
| HDD rastgele okuma (seek) | ~5–10 ms | RAM'den ~100.000 kat yavaş |
| Kıtalar arası ağ gidiş-dönüşü | ~100–200 ms | Işık hızı ve kablo rotası sınırlar |

Çıkarım: bir istek sırasında ağ üzerinden **sıralı** olarak 20 sorgu atmak,
yerel bellekten milyonlarca işlem yapmaktan daha uzun sürebilir. Bu yüzden
döngü içinde sorgu yerine toplu sorgu (`$in`, bulk write) tercih edilir.

---

## 4. 📦 Encoding ve Evrim

Uygulamalar değişir: yeni alanlar eklenir, eskileri kalkar. Ama değişiklik bir
anda her yere yayılmaz. Sunucu tarafında **rolling upgrade** yapılır, yani
yeni sürüm düğümlere birer birer dağıtılır. İstemci tarafında ise kullanıcı
uygulamayı hiç güncellemeyebilir. Bu yüzden bir süre boyunca **eski ve yeni
kod, eski ve yeni veri biçimleri bir arada** yaşar. Bunun için iki yönde
uyumluluk gerekir:

- **Backward compatibility (geriye uyumluluk):** Yeni kod, eski kodun yazdığı
  veriyi okuyabilir. Genellikle kolaydır: yeni kodu yazan kişi eski biçimi
  bilir.
- **Forward compatibility (ileriye uyumluluk):** Eski kod, yeni kodun yazdığı
  veriyi okuyabilir. Daha zordur: eski kod, kendisinden sonra eklenen alanları
  **görmezden gelebilmelidir**.

```mermaid
sequenceDiagram
  participant V1 as Sunucu (v1)
  participant DB as Veritabanı
  participant V2 as Sunucu (v2, yeni alan: phone)
  Note over V1,V2: Rolling upgrade sırasında ikisi aynı anda çalışıyor
  V2->>DB: {id, name, phone} yazar
  V1->>DB: kaydı okur
  Note over V1: Forward compat: "phone"u tanımaz,<br/>hata vermeden yok sayar
  V1->>DB: {id, name} yazar
  V2->>DB: kaydı okur
  Note over V2: Backward compat: phone yok,<br/>varsayılan değer kullanır
```

### 4.1 Encoding nedir?

Bellekte veri nesneler, listeler, hash map'ler ve pointer'lar halindedir. Diske
yazmak ya da ağdan göndermek için kendi kendine yeten bir **byte dizisine**
çevrilmesi gerekir. Bu çeviriye **encoding** (serialization, marshalling),
tersine **decoding** denir.

#### Dile özgü formatlar: kaçın

Java'nın `Serializable`'ı, Python'un `pickle`'ı gibi yerleşik formatlar
pratiktir ama:

- Veriyi tek bir dile bağlar; başka dilde okumak zordur.
- Decode sırasında rastgele sınıfların örneklenmesine izin verdikleri için
  **güvenlik açığı** kaynağıdır: güvenilmeyen veriyi decode etmek uzaktan kod
  çalıştırmaya yol açabilir.
- Sürümleme ve performans genellikle sonradan düşünülmüştür.

#### JSON, XML, CSV: yaygın ama kusurlu

Okunabilir ve evrensel oldukları için sistemler arası veri alışverişinde
standarttırlar. Bilinen sorunlar:

- **Sayı belirsizliği:** JSON tam sayı ile ondalık sayıyı ayırmaz ve kesinlik
  belirtmez. JavaScript'te sayılar IEEE 754 double olduğundan `2^53`'ten büyük
  tam sayılar kesinliğini kaybeder. Kitabın örneği: Twitter API'si 64 bit tweet
  ID'lerini hem sayı hem de string (`id_str`) olarak döndürür; JavaScript
  istemcileri sayıyı doğru okuyamaz.
- **Binary veri yok:** Base64 ile metne çevrilir, boyut yaklaşık üçte bir
  büyür.
- **Şema desteği isteğe bağlı ve karmaşık:** JSON Schema ve XML Schema
  güçlüdür ama yaygın olarak kullanılmaz; çoğu uygulama yorumlama mantığını
  kodun içine gömer.

```ts
// 2^53'ten büyük tam sayılar JSON.parse ile kesinlik kaybeder.
const raw = '{"id": 9007199254740993}';
JSON.parse(raw).id; // 9007199254740992  (son hane değişti)

// Çözüm: büyük ID'leri string olarak taşı, gerekiyorsa BigInt'e çevir.
const safe = '{"id": "9007199254740993"}';
BigInt(JSON.parse(safe).id as string); // 9007199254740993n
```

### 4.2 Binary encoding: Protocol Buffers ve Avro

Şemalı binary formatlar hem daha kompakt hem de evrim için daha güvenlidir.
Kendi örneğimizle karşılaştıralım:

```json
{"userName":"Ayse","favoriteNumber":1337,"interests":["yuzme","satranc"]}
```

Bu JSON, boşluksuz haliyle **73 bayttır**. Alan adları her kayıtta tekrar
eder.

#### Protocol Buffers

Google'ın geliştirdiği Protocol Buffers'ta (Protobuf) şema bir `.proto`
dosyasında tanımlanır. Her alanın bir **field tag** numarası vardır ve
encode edilmiş veride alan adı yerine bu numara bulunur.

```protobuf
syntax = "proto3";

message Person {
  string user_name = 1;
  int64 favorite_number = 2;
  repeated string interests = 3;
}
```

Aynı veri Protobuf ile **25 bayt** tutar. Hesap: `user_name` için 1 bayt
tag + 1 bayt uzunluk + 4 bayt metin; `favorite_number` için 1 bayt tag +
1337'nin variable-length (varint) kodlaması 2 bayt; iki `interests` öğesi için
1 + 1 + 5 ve 1 + 1 + 7 bayt. Toplam 6 + 3 + 7 + 9 = 25.

#### Avro

Apache Avro, Hadoop ekosisteminden çıktı. Şema JSON ile ya da daha okunaklı
IDL ile yazılır:

```json
{
  "type": "record",
  "name": "Person",
  "fields": [
    { "name": "userName", "type": "string" },
    { "name": "favoriteNumber", "type": ["null", "long"], "default": null },
    { "name": "interests", "type": { "type": "array", "items": "string" } }
  ]
}
```

Avro'nun encode edilmiş verisinde **ne alan adı ne de tag numarası** vardır;
değerler şemadaki sırayla art arda gelir. (Yukarıdaki şemada `favoriteNumber`
null olabilen bir union olduğundan union indeksi için 1 bayt daha eklenir;
alan düz `long` olsaydı aynı veri yaklaşık **23 bayt** tutardı.) Veriyi
çözmek için onu yazan şemayı bilmek **zorunludur**. Bu ilk bakışta kırılgan
görünür, ama Avro'nun evrim modeli tam bu noktada güçlenir.

> Kitap aynı karşılaştırmayı kendi örneğiyle yapar (JSON 81, Protobuf 33,
> Avro 32 bayt). Sayılar örneğe göre değişir; oran benzerdir: şemalı binary
> formatlar alan adlarını taşımadığı için JSON'un yaklaşık üçte biri boyuta
> iner.

### 4.3 Şema evrimi kuralları 🔄

#### Protobuf'ta evrim

Field tag'ler encode edilmiş verinin anlamını belirler. Bu yüzden kural basit:
**bir alanın tag numarası asla değişmez ve asla yeniden kullanılmaz.**

- **Alan eklemek:** Yeni tag numarasıyla eklenir. Eski kod tanımadığı tag'i
  atlar (forward compat); veride tipin uzunluğu belli olduğu için nereden
  devam edeceğini bilir. Yeni kod eski veride alanı bulamazsa varsayılan değeri
  kullanır (backward compat).
- **Alan silmek:** Silinebilir, ama tag numarası `reserved` ile işaretlenmeli ki
  ileride yanlışlıkla başka bir alana verilmesin.
- **Zorunlu alanlar:** proto2'deki `required` sonradan eklenirse eski veriyi
  okuyamaz; kaldırılırsa eski kod yeni veriyi reddeder. proto3 bu yüzden
  `required`'ı tamamen kaldırdı.
- **Tip değiştirmek:** Bazı dönüşümler mümkündür (`int32` → `int64`), ama eski
  kod yeni değeri okurken kırpar (truncate). Genellikle yeni alan eklemek daha
  güvenlidir.

```protobuf
message Person {
  reserved 4;              // eski 'nickname' alanı silindi
  reserved "nickname";
  string user_name = 1;
  int64 favorite_number = 2;
  repeated string interests = 3;
  string phone = 5;        // yeni alan: yeni tag
}
```

#### Avro'da evrim: writer's schema ve reader's schema

Avro'da veriyi okuyan uygulama iki şema görür: verinin yazıldığı şema
(**writer's schema**) ve kendi beklediği şema (**reader's schema**). İkisi aynı
olmak zorunda değildir, **uyumlu** olmak zorundadır. Avro kütüphanesi alanları
**adlarına göre** eşleştirir:

```mermaid
flowchart LR
  subgraph WS["Writer's schema (v1)"]
    w1["userName: string"]
    w2["favoriteNumber: long?"]
    w3["nickname: string"]
  end
  subgraph RS["Reader's schema (v2)"]
    r1["userName: string"]
    r2["favoriteNumber: long?"]
    r4["phone: string?<br/>default: null"]
  end
  w1 -->|"ada göre eşleşir"| r1
  w2 --> r2
  w3 -.->|"reader'da yok:<br/>yok sayılır"| X["(atılır)"]
  D["writer'da yok"] -.->|"default kullanılır"| r4
```

Bundan çıkan kural: **yalnızca varsayılan değeri olan alanlar eklenebilir veya
silinebilir.** Varsayılansız bir alan eklersen yeni okuyucular eski veriyi
okuyamaz; varsayılansız bir alanı silersen eski okuyucular yeni veriyi okuyamaz.
Null olabilmesi için alanın tipi `["null", "long"]` gibi bir union olmalıdır.

Okuyucu writer's schema'yı nereden bilir? Kullanım şekline bağlıdır:

- **Büyük dosyalar** (Hadoop, Parquet benzeri): Şema dosyanın başına bir kez
  yazılır.
- **Veritabanında farklı sürümlerle yazılmış kayıtlar:** Her kaydın başına bir
  şema sürüm numarası konur; şemalar bir tabloda tutulur.
- **Ağ üzerinden bağlantı:** Bağlantı kurulurken şema sürümü üzerinde
  anlaşılır.
- **Mesaj akışları (Kafka gibi):** Her mesajın başında şema ID'si bulunur;
  şemalar bir **schema registry**'de saklanır ve registry yeni şemanın eskiyle
  uyumlu olup olmadığını yayın öncesi kontrol eder.

Avro'nun tag numarası kullanmamasının bir avantajı var: şema
**veritabanı şemasından otomatik üretilebilir.** Bir tabloya sütun eklenince yeni
Avro şeması üretilir; alanlar adlarıyla eşleştiği için elle tag yönetmeye gerek
kalmaz.

#### Şemanın değeri

Şemalı binary formatlar yalnızca küçük oldukları için değil, şu nedenlerle de
değerlidir: şema **güncel kalmak zorunda olan bir dokümantasyondur**; şema
değişiklikleri dağıtımdan önce uyumluluk açısından **otomatik kontrol
edilebilir**; statik tipli dillerde koddan tip üretilebilir.

### 4.4 Veri akış modları

Encode edilmiş veri bir süreçten diğerine üç temel yoldan akar ve her birinde
uyumluluk sorusu farklı görünür.

#### 1. Veritabanı üzerinden

Veritabanına yazan süreç veriyi encode eder, okuyan süreç decode eder. Burada
kritik gözlem şudur: **veri koddan uzun yaşar.** Uygulamayı beş dakikada yeni
sürüme geçirirsin, ama beş yıl önce yazılmış kayıtlar hâlâ eski biçimdedir.
Bütün veriyi yeniden yazmak (migration) büyük tablolarda pahalıdır; bu yüzden
çoğu ilişkisel veritabanı varsayılan değeri `NULL` olan bir sütun eklemeyi
mevcut satırları yeniden yazmadan yapar.

İnce bir tuzak: eski kod bir kaydı okur, tanımadığı yeni alanı yok sayar, sonra
kaydı geri yazarsa **yeni alan sessizce kaybolur.**

```mermaid
sequenceDiagram
  participant N as Yeni kod (v2)
  participant DB as Veritabanı
  participant O as Eski kod (v1)
  N->>DB: {id: 7, name: "Ada", phone: "555"} yaz
  O->>DB: id=7 oku
  DB-->>O: {id, name, phone}
  Note over O: Kendi modeline map eder:<br/>{id, name} — phone düştü
  O->>DB: {id: 7, name: "Ada Y."} geri yaz
  Note over DB: phone kayboldu
```

Çözüm, bilinmeyen alanları koruyan bir okuyucu yazmaktır ("tolerant reader"):

```ts
// Bilinmeyen alanları atmadan saklayan model: eski kod yeni alanları
// yok sayar ama geri yazarken korur.
interface UserV1 {
  id: number;
  name: string;
}

type WithUnknown<T> = T & { readonly extra: Record<string, unknown> };

export function decodeUser(raw: Record<string, unknown>): WithUnknown<UserV1> {
  const { id, name, ...extra } = raw;
  if (typeof id !== 'number' || typeof name !== 'string') {
    throw new TypeError('invalid user record');
  }
  return { id, name, extra };
}

export function encodeUser(u: WithUnknown<UserV1>): Record<string, unknown> {
  // Önce bilinmeyenler, sonra bilinen alanlar: bilinenler kazanır.
  return { ...u.extra, id: u.id, name: u.name };
}
```

Daha iyisi, mümkünse **tam belgeyi geri yazmak yerine yalnızca değişen alanı
güncellemektir** (`UPDATE ... SET name = ...` veya MongoDB'de `$set`). Böylece
bilmediğin alanlara hiç dokunmamış olursun.

#### 2. Servisler üzerinden: REST ve RPC

Bir servis ağ üzerinden bir API sunar; istemciler istek gönderir. Burada
genellikle sunucular istemcilerden önce güncellenir; bu yüzden isteklerde
**backward**, cevaplarda **forward** uyumluluk gerekir. Mobil uygulama gibi
kontrol etmediğin istemciler varsa uyumluluğu çok uzun süre korumak, gerekirse
API'yi sürümlemek (URL'de, header'da) gerekir.

**RPC** (Remote Procedure Call), uzak bir servise yapılan çağrıyı yerel bir
fonksiyon çağrısı gibi göstermeye çalışır (gRPC, Thrift). Kitap bu fikrin
temelde kusurlu olduğunu savunur, çünkü ağ çağrısı yerel çağrıdan çok
farklıdır:

| Yerel fonksiyon çağrısı | Ağ çağrısı |
|---|---|
| Ya döner ya exception fırlatır | İstek veya cevap kaybolabilir, timeout ile biter; ne olduğunu bilemezsin |
| Tekrar çağırmak güvenli olabilir | Tekrar göndermek işlemi iki kez yaptırabilir (idempotency gerekir) |
| Süre aşağı yukarı sabit | Süre çok değişkendir |
| Pointer ve nesne geçirebilirsin | Her şey encode edilip baytlara çevrilir |
| Aynı dil | İstemci ve sunucu farklı dillerde olabilir; tip eşlemesi sorunlu |

Kitabın vardığı sonuç RPC'yi bırakmak değil, onu **farklı bir şey olarak kabul
etmektir**: modern RPC çerçeveleri future/promise, timeout ve iptal gibi
kavramları açıkça sunar. Kendi kodunda da her dış çağrıya timeout koy ve
yalnızca idempotent işlemleri otomatik olarak yeniden dene (bölüm 7.2'deki
retry helper'ına bak).

#### 3. Asenkron mesajlaşma üzerinden

Gönderici mesajı bir **message broker**'a bırakır, alıcı ondan okur (RabbitMQ,
Kafka, SQS vb.). RPC'ye göre faydaları: alıcı geçici olarak çökse bile mesaj
kaybolmaz (broker tampon görevi görür); gönderici alıcının adresini bilmek
zorunda kalmaz; bir mesaj birden fazla alıcıya gidebilir; gönderici ve alıcı
birbirinden bağımsız dağıtılabilir. Mesajlar da encode edilmiş veri olduğu için
burada da ileri ve geri uyumluluk gerekir; schema registry bu yüzden
yaygındır. Ayrıntılar bölüm 11'de.

**Actor modeli** (Akka, Orleans, Erlang/OTP) bu fikrin uç noktasıdır: her
actor durumu kendinde tutar ve diğerleriyle yalnızca asenkron mesajlarla
konuşur. Dağıtık actor çerçevelerinde de rolling upgrade sırasında mesaj
biçimlerinin uyumluluğu ayrıca düşünülmelidir.

---

# BÖLÜM II — Dağıtık Veri

---

Veriyi birden fazla makineye dağıtmanın üç temel nedeni vardır: **ölçek**
(veri veya yük tek makineyi aşıyor), **hata toleransı** (bir makine çökünce
sistem çalışmaya devam etmeli) ve **gecikme** (kullanıcılara coğrafi olarak
yakın olmak). Dağıtmanın iki temel yolu vardır ve genellikle birlikte
kullanılır:

- **Replikasyon:** Aynı verinin kopyasını birden fazla düğümde tutmak.
- **Partitioning (sharding):** Büyük veriyi parçalara bölüp parçaları farklı
  düğümlere vermek.

```mermaid
flowchart TB
  subgraph N1["Düğüm 1"]
    A1["Shard A (leader)"]
    B2["Shard B (follower)"]
  end
  subgraph N2["Düğüm 2"]
    B1["Shard B (leader)"]
    C2["Shard C (follower)"]
  end
  subgraph N3["Düğüm 3"]
    C1["Shard C (leader)"]
    A2["Shard A (follower)"]
  end
  A1 -.->|"replikasyon"| A2
  B1 -.->|"replikasyon"| B2
  C1 -.->|"replikasyon"| C2
```

---

## 5. 🔄 Replikasyon

Veri hiç değişmeseydi replikasyon kolay olurdu: bir kez kopyalar, biterdin.
Bütün zorluk **değişikliklerin** kopyalara taşınmasındadır. Üç ana yaklaşım
var: **single-leader**, **multi-leader** ve **leaderless**.

### 5.1 Single-leader (leader–follower) replikasyon

Kopyalardan biri **leader** (primary) seçilir. Bütün yazmalar leader'a gider.
Leader yazmayı kendi depolamasına uygular ve bir **replication log** ya da
değişiklik akışı olarak **follower**'lara (replica, secondary) gönderir. Her
follower değişiklikleri leader'daki sırayla uygular. Okumalar leader'dan ya da
follower'lardan yapılabilir.

PostgreSQL, MySQL, Oracle Data Guard, SQL Server Always On, MongoDB replica
set'leri ve Kafka partition'ları bu modeli kullanır.

```mermaid
flowchart LR
  CW["İstemci: yazma"] --> L[("Leader")]
  L -- "replication log" --> F1[("Follower 1")]
  L -- "replication log" --> F2[("Follower 2")]
  CR1["İstemci: okuma"] --> F1
  CR2["İstemci: okuma"] --> F2
  CR3["İstemci: okuma"] --> L
```

#### Senkron ve asenkron replikasyon

Leader istemciye "tamam" demeden önce follower'ın onayını bekliyorsa
replikasyon **senkron**, beklemiyorsa **asenkron**dur.

```mermaid
sequenceDiagram
  participant C as İstemci
  participant L as Leader
  participant F1 as Follower 1 (senkron)
  participant F2 as Follower 2 (asenkron)
  C->>L: UPDATE ...
  L->>F1: değişiklik
  L->>F2: değişiklik
  F1-->>L: uygulandı
  L-->>C: OK
  Note over F2: F2 birkaç ms ya da<br/>dakikalar sonra uygular
  F2-->>L: uygulandı
```

- **Senkron:** Follower'da verinin güncel bir kopyası olduğu garanti edilir.
  Ama follower yavaşlar veya çökerse leader yazmayı onaylayamaz, sistem durur.
  Bu yüzden **bütün follower'ları senkron yapmak pratik değildir**.
- **Asenkron:** Leader hiç beklemez; hızlı ve follower arızalarından
  etkilenmez. Ama leader çökerse henüz follower'lara ulaşmamış yazmalar
  **kaybolur**, istemci "OK" almış olsa bile.
- **Semi-synchronous:** Kitabın kullandığı anlamda, follower'lardan **biri**
  senkron, diğerleri asenkron. Senkron follower yavaşlarsa asenkronlardan
  biri senkron yapılır. Böylece verinin en az iki düğümde güncel olduğu
  garanti edilir. PostgreSQL'in `synchronous_standby_names` ayarı bu tür bir
  yapılandırmaya izin verir. (MySQL'in "semisynchronous replication" eklentisi
  biraz farklı çalışır: leader, en az bir replica'nın değişikliği **aldığını**
  onaylamasını bekler, uygulamasını değil.)

MongoDB'de bu seçim istek başına yapılır: `writeConcern: { w: 'majority' }`
yazmanın replica set üyelerinin çoğunluğuna ulaşmasını bekler; böyle
onaylanmış bir yazma failover'da geri alınmaz. `w: 1` ise yalnızca primary'nin
onayını bekler.

#### Yeni follower eklemek

Leader'ın veri dosyalarını kopyalamak yetmez, çünkü kopyalama sürerken yeni
yazmalar gelir. İzlenen yol:

1. Leader'ın **tutarlı bir snapshot**'ını al (mümkünse tüm veritabanını
   kilitlemeden).
2. Snapshot'ı yeni follower'a kopyala.
3. Follower leader'a bağlanıp **snapshot anından sonraki** tüm değişiklikleri
   ister. Snapshot'ın replication log'daki konumu bilinmelidir: PostgreSQL'de
   **LSN** (log sequence number), MySQL'de binlog koordinatları veya GTID.
4. Follower geride kalan değişiklikleri uyguladığında yetişmiş (caught up)
   olur.

#### Düğüm arızaları

- **Follower çökerse:** Yeniden başladığında log'unda uyguladığı son işlemi
  bilir; leader'dan oradan sonrasını ister (**catch-up recovery**).
- **Leader çökerse: failover.** Bir follower yeni leader yapılmalı, istemciler
  yeni leader'a yönlendirilmeli, diğer follower'lar yeni leader'ı takip
  etmeli. Bu adımlar otomatik olduğunda bile birçok tuzak barındırır.

```mermaid
sequenceDiagram
  participant L1 as Eski leader
  participant F as Follower
  participant M as Failover mekanizması
  participant C as İstemci
  L1-xF: (ağ kesildi / L1 askıda)
  M->>M: timeout: L1 öldü mü?
  M->>F: Sen yeni leader'sın
  C->>F: yazmalar artık F'ye
  Note over L1: L1 geri gelir ve hâlâ<br/>kendini leader sanır
  L1->>L1: yazma kabul eder
  Note over L1,F: Split brain: iki leader,<br/>çakışan yazmalar
```

Failover'ın zor noktaları:

- **Kayıp yazmalar:** Asenkron replikasyonda yeni leader eski leader'ın son
  yazmalarını almamış olabilir. Eski leader geri geldiğinde bu yazmalar
  genellikle atılır; bu da istemcinin "kalıcı" sandığı verinin kaybolması
  demektir.
- **Dış sistemlerle tutarsızlık:** Kitap GitHub'da yaşanmış bir olayı aktarır:
  geride kalmış bir MySQL follower'ı leader yapıldı; otomatik artan birincil
  anahtar sayacı geride olduğu için eski leader'ın daha önce kullandığı
  anahtarlar yeniden verildi. Bu anahtarlar bir Redis deposunda da
  kullanıldığından, bazı kullanıcılara başka kullanıcıların özel verisi
  gösterildi.
- **Split brain:** İki düğüm aynı anda kendini leader sanır ve ikisi de yazma
  kabul eder. Önlem olarak eski leader'ı zorla kapatan mekanizmalar (STONITH)
  veya **fencing token** kullanılır (bölüm 8.4).
- **Doğru timeout'u seçmek:** Kısa timeout gereksiz failover'a yol açar (zaten
  yük altında olan sistemi daha da yorar), uzun timeout ise uzun kesinti
  demektir.

Bu yüzden bazı ekipler, otomatik failover destekleniyor olsa bile failover'ı
elle yapmayı tercih eder.

#### Replication log nasıl uygulanır?

| Yöntem | Nasıl çalışır | Sorun |
|---|---|---|
| Statement-based | Leader SQL ifadelerini (`INSERT`, `UPDATE`) gönderir | `now()`, `rand()`, otomatik artan sütunlar her replikada farklı sonuç verebilir |
| WAL shipping | Depolama motorunun düşük seviyeli WAL kayıtları gönderilir (PostgreSQL fiziksel replikasyon) | Disk formatına bağlı; leader ve follower aynı sürümü çalıştırmalı, sıfır kesintili sürüm yükseltme zorlaşır |
| Logical (row-based) | Satır düzeyinde "şu satır eklendi / şu sütun değişti" kayıtları (MySQL row-based binlog, PostgreSQL logical replication) | Depolama formatından bağımsız; farklı sürümler ve dış sistemler (CDC) okuyabilir |
| Trigger-based | Uygulama kodu veya trigger değişiklikleri ayrı bir tabloya yazar | Esnek ama yavaş ve hataya açık |

### 5.2 Replication lag sorunları ⏱️

Asenkron follower'lardan okumak okuma kapasitesini artırır, ama follower'lar
leader'ın gerisinde kalabilir. Normalde bu gecikme bir saniyenin altındadır;
sistem yük altındayken veya ağ sorunu varken saniyelere ya da dakikalara
çıkabilir. Yazmayı durdurursan follower'lar **sonunda** yetişir; buna
**eventual consistency** denir. "Sonunda" kelimesinin bir üst sınırı yoktur.
Bu gecikmenin kullanıcıya yansıyan üç tipik anomalisi var.

#### Anomali 1: kendi yazdığını görememe (read-your-writes)

```mermaid
sequenceDiagram
  participant U as Kullanıcı
  participant L as Leader
  participant F as Follower (geride)
  U->>L: Profil fotoğrafını değiştir
  L-->>U: OK
  L--)F: replikasyon (gecikmeli)
  U->>F: Profilimi göster
  F-->>U: ESKİ fotoğraf
  Note over U: "Değişiklik kaydedilmedi mi?"
```

**Read-after-write consistency** (read-your-writes), kullanıcının kendi
yazdığını her zaman görmesini garanti eder; başka kullanıcıların değişikliklerini
hemen görmesi garanti edilmez. Uygulama yolları:

- Kullanıcının **kendi düzenleyebileceği** veriyi leader'dan oku (kendi
  profili), geri kalanını follower'dan.
- Son yazmadan sonraki belirli bir süre (örneğin bir dakika) boyunca o
  kullanıcının okumalarını leader'a yönlendir.
- İstemci son yazmasının **log konumunu** (LSN veya zaman damgası) hatırlar;
  okuma yapılan replica en az o konuma gelmiş olmalıdır. Gelmemişse başka
  replica'ya gidilir veya beklenir.
- Kullanıcı birden fazla cihaz kullanıyorsa bu bilgi cihazda değil, sunucu
  tarafında merkezî tutulmalıdır.

```ts
// Read-your-writes: oturum, kullanıcının son yazmasının log konumunu
// taşır. Replica o konuma ulaşmadıysa leader'dan okunur.
interface Replica {
  name: string;
  appliedLsn(): Promise<bigint>; // ör. pg_last_wal_replay_lsn()
  query<T>(sql: string, args: unknown[], signal: AbortSignal): Promise<T>;
}

export async function readOwnData<T>(
  leader: Replica,
  replicas: Replica[],
  lastWriteLsn: bigint | undefined,
  sql: string,
  args: unknown[],
): Promise<T> {
  const signal = AbortSignal.timeout(1_000);
  if (lastWriteLsn === undefined) {
    return pick(replicas).query<T>(sql, args, signal);
  }
  for (const r of replicas) {
    if ((await r.appliedLsn()) >= lastWriteLsn) {
      return r.query<T>(sql, args, signal);
    }
  }
  return leader.query<T>(sql, args, signal); // hiçbiri yetişmedi
}

function pick<T>(xs: T[]): T {
  if (xs.length === 0) throw new Error('no replicas');
  return xs[Math.floor(Math.random() * xs.length)]!;
}
```

#### Anomali 2: zamanda geriye gitme (monotonic reads)

```mermaid
sequenceDiagram
  participant U as Kullanıcı
  participant F1 as Follower 1 (güncel)
  participant F2 as Follower 2 (geride)
  U->>F1: Yorumları göster
  F1-->>U: 3 yorum (yeni yorum dahil)
  U->>F2: Sayfayı yenile
  F2-->>U: 2 yorum
  Note over U: Yeni yorum kayboldu,<br/>sonra tekrar belirecek
```

**Monotonic reads** garantisi: kullanıcı art arda okuma yaptığında zamanda
geriye gitmez; bir kez yeni veriyi gördüyse daha eski veriyi görmez. Güncel
veriyi görmesi garanti edilmez, yalnızca geriye gitmemesi. Basit bir çözüm,
her kullanıcıyı hep **aynı replica'ya** yönlendirmektir (örneğin kullanıcı
ID'sinin hash'ine göre). O replica çökerse kullanıcı başka birine
yönlendirilir; bu durumda garanti için LSN karşılaştırması gerekir.

#### Anomali 3: neden-sonuç sırasının bozulması (consistent prefix)

Bu anomali özellikle **shard'lı** sistemlerde görülür. Farklı shard'lar
birbirinden bağımsız çalışır; aralarında küresel bir yazma sırası yoktur.

```mermaid
sequenceDiagram
  participant A as Ayla
  participant S1 as Shard 1 (az gecikme)
  participant S2 as Shard 2 (çok gecikme)
  participant B as Burak
  participant G as Gözlemci
  A->>S2: "Toplantı kaçta?"
  B->>S1: "Saat 3'te." (soruyu gördükten sonra)
  G->>S1: oku
  S1-->>G: Burak: "Saat 3'te."
  G->>S2: oku (replika henüz geride)
  S2-->>G: (boş)
  Note over G: Cevap sorudan önce görünüyor
```

**Consistent prefix reads**, yazmalar belirli bir sırayla yapıldıysa okuyan
herkesin onları aynı sırayla görmesini garanti eder. Çözüm yolları: nedensel
olarak ilişkili yazmaları **aynı shard'a** yazmak (aynı sohbetin mesajları aynı
shard'da) ya da nedenselliği açıkça izleyen algoritmalar kullanmak (bölüm 9.2 ve 9.3).

#### Replication lag için tasarım

Eventual consistency ile çalışırken sorulacak soru şudur: **gecikme birkaç
dakikaya çıkarsa ne olur?** Cevap "sorun yok" ise mesele kalmaz. Değilse
uygulama kodunda yukarıdaki teknikleri uygulamak gerekir, ki bunlar karmaşık ve
hataya açıktır. Transaction'ların var olma nedeni de budur: uygulama
geliştiricisinin bu tür sorunları her seferinde yeniden çözmek zorunda
kalmaması (bölüm 7).

### 5.3 Multi-leader replikasyon

Birden fazla düğüm yazma kabul eder; her leader aynı zamanda diğer leader'ların
follower'ıdır. Tek bir veri merkezinde buna nadiren değer; karmaşıklığı
faydasını aşar. Mantıklı olduğu durumlar:

- **Birden fazla veri merkezi:** Her veri merkezinde bir leader. Yazmalar
  yerel veri merkezinde işlenir, diğerlerine asenkron taşınır. Bir veri
  merkezi tamamen koparsa diğerleri yazmaya devam edebilir.
- **Çevrimdışı çalışan istemciler:** Telefondaki takvim uygulaması internet
  yokken de düzenleme kabul eder. Her cihaz bir leader gibidir; bağlantı
  gelince senkronize edilir. Replication lag saatler, hatta günler olabilir.
- **Gerçek zamanlı ortak düzenleme:** Google Docs gibi editörlerde her
  kullanıcının değişikliği önce yerel kopyaya uygulanır, sonra diğerlerine
  dağıtılır.

#### Topolojiler

```mermaid
flowchart LR
  subgraph RING["Halka (circular)"]
    direction LR
    a1(("L1")) --> a2(("L2")) --> a3(("L3")) --> a1
  end
  subgraph STAR["Yıldız (star)"]
    direction LR
    s0(("Merkez"))
    s1(("L1")) <--> s0
    s2(("L2")) <--> s0
    s3(("L3")) <--> s0
  end
  subgraph ALL["Herkes herkese (all-to-all)"]
    direction LR
    m1(("L1")) <--> m2(("L2"))
    m2 <--> m3(("L3"))
    m1 <--> m3
  end
```

Halka ve yıldız topolojilerinde tek bir düğümün arızası replikasyonu
durdurabilir. All-to-all daha dayanıklıdır, ama yeni bir sorun getirir:
bazı bağlantılar diğerlerinden hızlı olduğunda mesajlar **sıra dışı**
ulaşabilir. Örneğin L1'de bir satır eklenir, L2'de güncellenir; L3 güncellemeyi
eklemeden önce alırsa "var olmayan satırı güncelle" durumu oluşur. Bunu
doğru çözmek için **version vector** gibi nedensellik izleme teknikleri
gerekir.

#### Yazma çakışmaları

Multi-leader'ın asıl zorluğu **write conflict**'tir. İki kullanıcı aynı
belgenin başlığını farklı leader'larda aynı anda değiştirir; iki değişiklik de
yerelde başarılı olur ve çakışma ancak sonra, asenkron replikasyonda fark
edilir.

```mermaid
sequenceDiagram
  participant U1 as Kullanıcı 1
  participant L1 as Leader 1
  participant L2 as Leader 2
  participant U2 as Kullanıcı 2
  U1->>L1: başlık = "Bütçe 2027"
  U2->>L2: başlık = "2027 Planı"
  L1-->>U1: OK
  L2-->>U2: OK
  L1--)L2: başlık = "Bütçe 2027"
  L2--)L1: başlık = "2027 Planı"
  Note over L1,L2: Çakışma: hangisi kazanacak?
```

Yaklaşımlar:

- **Çakışmadan kaçınmak:** Belirli bir kaydın bütün yazmalarını aynı leader'a
  yönlendirmek (ör. bir kullanıcının verisi hep kendi "ev" veri merkezine).
  En basit ve en çok önerilen yol. Ama o veri merkezi çökerse veya kullanıcı
  taşınırsa yine çakışma olabilir.
- **Last write wins (LWW):** Her yazmaya bir zaman damgası veya rastgele ID
  verilir, büyük olan kazanır. Replikalar aynı sonuca ulaşır (convergence),
  ama kaybeden yazma **sessizce atılır**. Zaman damgası fiziksel saate
  dayanıyorsa saat sapması yüzünden "sonra" yapılan yazma bile kaybedebilir
  (bölüm 8.2).
- **Değerleri birleştirmek veya kayıt altında tutmak:** Çakışan değerleri
  saklayıp sonra uygulama koduyla ya da kullanıcıya sorarak birleştirmek.
  CouchDB çakışan revizyonları saklar, deterministik bir kazanan seçer ve
  diğerlerini uygulamanın çözmesi için bırakır.
- **Otomatik çakışma çözümü:** **CRDT**'ler (Conflict-free Replicated Data
  Types) sayaç, küme, map, sıralı liste gibi veri yapılarının eşzamanlı
  değişikliklerini matematiksel olarak tutarlı biçimde birleştirir; Riak ve
  Automerge gibi kütüphaneler kullanır. **Operational transformation** ise ortak
  metin düzenlemede eşzamanlı ekleme ve silmeleri birbirine göre dönüştürür;
  Google Docs gibi editörlerin arkasındaki yöntem olarak bilinir.

"Çakışma" her zaman aynı alana yazmak değildir. Bir toplantı odası
rezervasyon sistemi iki farklı leader'da aynı odayı aynı saate iki kez
ayırabilir; bu da bir çakışmadır ve genellikle uygulama düzeyinde tespit
edilmesi gerekir.

### 5.4 Leaderless replikasyon

Leader yoktur; istemci (veya onun adına bir koordinatör düğüm) yazmayı
doğrudan birden fazla replikaya gönderir. Amazon'un 2007'de yayımladığı
**Dynamo** makalesi bu yaklaşımı popülerleştirdi; Riak, Cassandra ve
Voldemort ondan esinlenmiştir. Bu yüzden bu stile "Dynamo-style" denir.

> **Sık yapılan hata:** Amazon **DynamoDB**, adı benzese de Dynamo
> makalesindeki leaderless mimariyi kullanmaz. Kitap bunu açıkça belirtir:
> DynamoDB single-leader replikasyona dayanır. DynamoDB ekibinin 2022'de
> USENIX ATC'de yayımladığı makale de her partition'ın replikaları arasında
> Multi-Paxos ile seçilen bir leader olduğunu anlatır.

#### Quorum okuma ve yazma

`n` replika varsa: her yazma en az `w` replikadan onay aldığında başarılı
sayılır; her okuma en az `r` replikaya sorulur. **`w + r > n`** ise yazılan
ve okunan replika kümeleri **en az bir düğümde kesişir**; bu yüzden okuma en az
bir güncel değer görür. Replikalar değerleri bir sürüm numarasıyla birlikte
döner, okuyucu en yeni sürümü seçer.

```mermaid
flowchart LR
  subgraph W["Yazma: w = 2 (v7)"]
    direction TB
    WA[("Replika A: v7")]
    WB[("Replika B: v7")]
  end
  WC[("Replika C: v6<br/>(yazma ulaşmadı)")]
  subgraph R["Okuma: r = 2"]
    direction TB
    RB["B'den: v7"]
    RC["C'den: v6"]
  end
  WB -.-> RB
  WC -.-> RC
  RB --> P["En yüksek sürüm: v7<br/>n=3, w+r=4 > 3: kesişim garanti"]
  RC --> P
```

| n | w | r | w + r > n? | Kaç düğüm kaybı tolere edilir | Yorum |
|---|---|---|---|---|---|
| 3 | 2 | 2 | Evet (4 > 3) | Okuma ve yazma için 1 | Yaygın varsayılan |
| 5 | 3 | 3 | Evet (6 > 5) | Okuma ve yazma için 2 | Daha dayanıklı |
| 3 | 3 | 1 | Evet (4 > 3) | Okuma için 2, yazma için 0 | Okuma ağırlıklı yük; bir düğüm çökünce yazma durur |
| 3 | 1 | 1 | Hayır (2 ≤ 3) | 2 | Hızlı, ama eski veri okuma olasılığı yüksek |

Genel kural: `n` genellikle tek sayı seçilir ve `w = r = ⌊n/2⌋ + 1` alınır.
Yazma `n − w` düğüm erişilemezken, okuma `n − r` düğüm erişilemezken de
çalışmaya devam eder.

Aşağıdaki kod quorum okumanın ana fikrini gösteriyor: her replikaya timeout'lu
paralel istek, en az `r` cevap, en yüksek sürüm, eski kopyalar için arka planda
**read repair**. Eski kod örneklerinde sık görülen hatalar burada düzeltildi:
quorum koşulu kontrol ediliyor, yavaş replikalar tüm isteği bekletmiyor ve
yetersiz cevapta hata dönülüyor.

```ts
interface Versioned { value: string; version: number }

interface ReplicaClient {
  id: string;
  get(key: string, signal: AbortSignal): Promise<Versioned | null>;
  put(key: string, v: Versioned, signal: AbortSignal): Promise<void>;
}

export async function quorumRead(
  replicas: ReplicaClient[],
  key: string,
  w: number,
  r: number,
  timeoutMs = 300,
): Promise<Versioned | null> {
  const n = replicas.length;
  if (w + r <= n) throw new Error(`w + r must exceed n (${w}+${r}<=${n})`);

  const signal = AbortSignal.timeout(timeoutMs);
  const settled = await Promise.allSettled(
    replicas.map(async (rep) => ({ rep, v: await rep.get(key, signal) })),
  );
  const ok = settled.flatMap((s) =>
    s.status === 'fulfilled' ? [s.value] : [],
  );
  if (ok.length < r) throw new Error(`quorum not reached: ${ok.length}/${r}`);

  const newest = ok.reduce<Versioned | null>(
    (best, { v }) => (v && (!best || v.version > best.version) ? v : best),
    null,
  );
  if (newest) {
    // Read repair: eski kopyaları güncelle. Hata olursa yut; sonraki okuma
    // veya anti-entropy süreci tekrar deneyecek. Promise'leri topluyoruz
    // ki çağıran isterse bekleyebilsin (fire-and-forget bırakmıyoruz).
    const stale = ok.filter(({ v }) => !v || v.version < newest.version);
    await Promise.allSettled(
      stale.map(({ rep }) =>
        rep.put(key, newest, AbortSignal.timeout(timeoutMs)),
      ),
    );
  }
  return newest;
}
```

Gerçek sistemler bu fikri daha verimli uygular: tüm replikaları beklemek yerine
`r` cevap gelince döner, read repair'i arka planda sınırlı bir kuyrukta yapar.

#### Eski veriyi düzeltmek: read repair ve anti-entropy

Çöken ve geri dönen bir replika eksik yazmaları nasıl alır?

- **Read repair:** Okuma sırasında eski kopya fark edilirse güncellenir. Sık
  okunan veri için iyi çalışır; hiç okunmayan veri eski kalabilir.
- **Anti-entropy:** Arka planda replikalar arasındaki farkları bulup kopyalayan
  bir süreç. Farkları verimli bulmak için Merkle tree'ler kullanılır.

#### Quorum'un sınırları

`w + r > n` olsa bile eski veri okumak mümkündür. Kitabın sıraladığı durumlar:

- **Sloppy quorum** kullanılıyorsa (aşağıda) yazma ve okuma kümeleri
  kesişmeyebilir.
- **Eşzamanlı iki yazma** varsa hangisinin önce olduğu belli değildir. LWW
  kullanılıyorsa biri saat sapması yüzünden kaybolabilir.
- Bir yazma ile bir okuma **aynı anda** oluyorsa, yazma bazı replikalara
  ulaşmış ve bazılarına ulaşmamış olabilir; okuma hangisini göreceği
  belirsizdir.
- Yazma bazı replikalarda başarılı olup `w`'ye ulaşamadıysa, başarılı
  replikalardaki değer **geri alınmaz**. Yazma "başarısız" raporlansa bile
  sonraki okumalar bu değeri görebilir.
- Yeni değeri taşıyan bir replika çöküp eski değeri taşıyan bir replikadan
  geri yüklenirse, yeni değeri taşıyan kopya sayısı `w`'nin altına düşebilir.

Bu yüzden Dynamo-style veritabanları genellikle eventual consistency için
optimize edilir. `w` ve `r` parametreleri eski veri okuma **olasılığını**
ayarlar, ama kesin bir garanti vermez. Read-your-writes, monotonic reads veya
linearizability (bölüm 9) gibi garantiler için ek mekanizmalar gerekir.

#### Sloppy quorum ve hinted handoff

Bir ağ kesintisi istemciyi o anahtarın asıl `n` replikasının çoğundan
ayırırsa ne olur? İki seçenek var: quorum'a ulaşılamadığı için hata dönmek ya
da yazmayı geçici olarak **o anahtarın asıl replikası olmayan** ama
erişilebilen düğümlere yazmak. İkincisine **sloppy quorum** denir. Kesinti
bitince geçici düğümler veriyi asıl sahiplerine iletir: **hinted handoff**.

Sloppy quorum yazma kullanılabilirliğini artırır, ama `w + r > n` olsa bile
okumanın güncel değeri görmesi garanti edilmez; çünkü güncel değer asıl
replikalarda değil, başka bir düğümde bekliyor olabilir. Kitaba göre bu özellik
Riak'ta varsayılan olarak açık, Cassandra ve Voldemort'ta kapalıdır.

#### Eşzamanlı yazmaları tespit etmek

İki yazma ne zaman "eşzamanlıdır"? Saat zamanıyla değil, **nedensellik** ile
tanımlanır: A işlemi B'den önce olduysa (**happens-before**), yani B, A'yı
biliyorsa ya da ona dayanıyorsa, B, A'nın üzerine yazabilir. Hiçbiri diğerini
bilmiyorsa ikisi **eşzamanlıdır** ve bir çakışma vardır; hangisinin önce
geldiği saat ile belirlenemez.

Bunu izlemenin yolu sürüm numaralarıdır. Tek replikada mantık şöyle işler:
sunucu her anahtar için bir sürüm numarası tutar; istemci yazmadan önce okur,
yazarken okuduğu sürümü de gönderir. Sunucu o sürümün ve öncekilerin üzerine
yazar, ama daha yüksek sürümlü değerleri **kardeş (sibling)** olarak saklar.
Birden fazla replikada her replikanın kendi sayacı olur; bu sayaçların
kümesine **version vector** denir. Riak bunu "causal context" olarak
istemciye taşır. Kardeş değerlerin nasıl birleştirileceği uygulamanın işidir
(ör. alışveriş sepetinde küme birleşimi); silinen öğelerin geri dönmemesi
için de tombstone gerekir.

---

## 6. 🧩 Partitioning (Sharding)

Veri veya yazma yükü tek bir düğümün kapasitesini aştığında veri **parçalara
(partition, shard)** bölünür. Her kayıt tam olarak bir partition'a aittir; her
partition kendi başına küçük bir veritabanı gibidir. Terimler ürüne göre
değişir: MongoDB, Elasticsearch ve SolrCloud'da **shard**, HBase'de
**region**, Bigtable'da **tablet**, Cassandra ve Riak'ta **vnode**. 2. baskı
bölümün adını "Sharding" olarak değiştirdi; biz iki terimi eş anlamlı
kullanıyoruz.

Amaç, veriyi ve sorgu yükünü düğümlere **eşit** yaymaktır. Dağılım dengesizse
(**skew**), yükün orantısız kısmını alan bir **hot spot** oluşur ve on düğüm
eklemek sistemi on kat hızlandırmaz.

### 6.1 Key-value verisini bölmek

#### Anahtar aralığına göre (key range)

Her partition sürekli bir anahtar aralığına sahip olur, ansiklopedi ciltleri
gibi. Aralık sınırları verinin dağılımına göre seçilmelidir; harfleri eşit
bölmek eşit veri vermez. Bigtable, HBase, RethinkDB ve MongoDB'nin ranged
sharding'i bu yöntemi kullanır.

- **Artısı:** Partition içinde anahtarlar sıralıdır; **aralık sorguları**
  verimlidir.
- **Eksisi:** Belirli erişim desenlerinde hot spot oluşur. Anahtar zaman damgası
  ise bütün yazmalar o günün partition'ına gider, diğerleri boş bekler. Çözüm
  olarak anahtarın başına başka bir değer konur, ör. `sensörAdı + zaman`;
  böylece yazmalar sensörlere dağılır, ama "tüm sensörlerin son bir saati"
  sorgusu her sensör için ayrı bir aralık sorgusu olur.

#### Anahtarın hash'ine göre

Anahtar iyi bir hash fonksiyonundan geçirilir; her partition bir **hash
aralığına** sahip olur. MongoDB'nin hashed sharding'i MD5 kullanır;
Cassandra'nın varsayılan partitioner'ı Murmur3'tür. Programlama dillerinin
nesne hash'leri (Java'nın `Object.hashCode()`'u, Ruby'nin `Object#hash`'i
gibi) bu iş için uygun değildir, çünkü aynı anahtar farklı süreçlerde farklı
hash verebilir.

- **Artısı:** Anahtarlar düzgün dağılır; hot spot riski düşer.
- **Eksisi:** Bitişik anahtarlar dağıldığı için **aralık sorgusu verimsiz**
  hale gelir; tüm partition'lara sorulmalıdır.

Cassandra bir uzlaşma sunar: **compound primary key**'in ilk kısmı hash'lenip
partition'ı belirler, geri kalan sütunlar partition içinde sıralamayı. Örneğin
`(user_id, posted_at)` anahtarıyla bir kullanıcının gönderileri tek partition'da
zamana göre sıralı tutulur; "bir kullanıcının belirli tarih aralığındaki
gönderileri" verimli sorgulanır.

#### Neden `hash(key) mod N` kullanılmaz?

En çok yapılan hata. Düğüm sayısı `N` değişince neredeyse **her anahtar** başka
bir düğüme taşınır. 4 düğümden 5'e geçerken bir anahtarın yerinde kalması için
`h mod 4 = h mod 5` olmalıdır; bu, `h mod 20` değerinin 0, 1, 2, 3 olduğu
durumlarda, yani anahtarların yalnızca **%20**'sinde sağlanır. Verinin %80'i
taşınır.

```ts
// hash mod N ile düğüm sayısı 4'ten 5'e çıkınca kaç anahtar yer değiştirir?
import { createHash } from 'node:crypto';

function h(key: string): number {
  return createHash('md5').update(key).digest().readUInt32BE(0);
}

let moved = 0;
const total = 100_000;
for (let i = 0; i < total; i++) {
  const k = `user-${i}`;
  if (h(k) % 4 !== h(k) % 5) moved++;
}
console.log(`${((moved / total) * 100).toFixed(1)}% taşındı`); // ~%80
```

```mermaid
flowchart LR
  subgraph MOD["hash mod N: 4 → 5 düğüm"]
    direction TB
    m1["Anahtarların ~%80'i<br/>başka düğüme taşınır"]
  end
  subgraph FIX["Sabit partition sayısı: 4 → 5 düğüm"]
    direction TB
    f1["Anahtar → partition eşlemesi<br/>hiç değişmez"]
    f2["Yeni düğüm her eski düğümden<br/>birkaç partition'ı devralır:<br/>verinin ~%20'si taşınır"]
    f1 --> f2
  end
```

### 6.2 Rebalancing stratejileri ⚖️

Zamanla sorgu yükü artar, veri büyür, düğümler çöker veya eklenir. Yükü
düğümler arasında yeniden dağıtmaya **rebalancing** denir. Beklentiler: yük
dengeli kalmalı, rebalancing sırasında okuma ve yazma devam etmeli, gereğinden
fazla veri taşınmamalı.

- **Sabit sayıda partition:** Düğüm sayısından çok daha fazla partition
  baştan oluşturulur (ör. 10 düğüm, 1000 partition). Yeni düğüm eklenince
  mevcut düğümlerden birkaç partition'ı **bütün olarak** devralır;
  anahtar-partition eşlemesi hiç değişmez. Riak, Elasticsearch, Couchbase ve
  Voldemort bu yöntemi kullanır. Zorluk, partition sayısını baştan doğru
  seçmektir: çok az olursa partition'lar büyür ve taşınması pahalılaşır, çok
  fazla olursa yönetim yükü artar.
- **Dinamik partitioning:** Bir partition belirli boyutu aşınca ikiye bölünür,
  çok küçülünce komşusuyla birleştirilir (B-tree'deki sayfa bölünmesine
  benzer). HBase, RethinkDB ve MongoDB bu yöntemi kullanır. Boş bir
  veritabanı tek partition ile başladığından, başta tüm yük tek düğüme
  biner; bu yüzden HBase ve MongoDB başlangıçta önceden bölmeye
  (pre-splitting) izin verir.
- **Düğüm başına sabit partition:** Her düğümün sabit sayıda partition'ı
  olur; yeni düğüm katıldığında mevcut partition'lardan rastgele birkaçını
  ikiye bölüp yarılarını devralır. Cassandra bu yöntemi kullanır (her düğüm
  için yapılandırılabilir sayıda token / vnode).

#### "Consistent hashing" hakkında bir not

**Consistent hashing** (Karger ve arkadaşları, 1997) özgün olarak CDN
cache'leri için önerilmiş bir yöntemdir: düğümler ve anahtarlar aynı hash
halkasına yerleştirilir, her anahtar halkada saat yönünde karşılaştığı ilk
düğüme gider. Düğüm eklenince yalnızca komşu aralıktaki anahtarlar taşınır.
Kitap, "consistent hashing" teriminin veritabanı bağlamında gevşek ve
tutarsız kullanıldığını belirtir ve doğrudan "hash partitioning" demeyi
önerir. Pratikte veritabanları ya sabit sayıda partition ya da düğüm başına
çok sayıda sanal düğüm (vnode) kullanarak benzer bir etki elde eder.

```mermaid
flowchart LR
  subgraph RING["Hash halkası (0 … 2^32)"]
    direction LR
    NA(("Düğüm A<br/>token 10"))
    NB(("Düğüm B<br/>token 40"))
    NC(("Düğüm C<br/>token 75"))
    ND(("Yeni D<br/>token 55"))
  end
  K1["anahtar h=33"] -->|"saat yönünde ilk düğüm"| NB
  K2["anahtar h=50"] -->|"önce C'ye giderdi"| ND
  K3["anahtar h=70"] -->|"hâlâ C"| NC
```

#### Otomatik mi, elle mi?

Tam otomatik rebalancing rahat görünür ama tehlikelidir. Bir düğüm geçici
olarak yavaşladığında diğerleri onun öldüğüne karar verip verisini taşımaya
başlarsa, zaten aşırı yüklü düğüme ve ağa ek yük biner; bu da zincirleme
arızaya yol açabilir. Bu yüzden birçok sistem rebalancing planını otomatik
üretir ama uygulamadan önce bir operatör onayı ister.

### 6.3 Hot spot'lar ve skew

Hash partitioning dengesizliği azaltır, ama tamamen ortadan kaldırmaz. Aynı
anahtara gelen istekler hep aynı partition'a gider. Milyonlarca takipçisi olan
bir hesabın paylaşımı gibi "ünlü anahtarlar" o partition'ı ısıtır.

Kitabın önerdiği basit teknik: çok sıcak olduğu bilinen anahtarların başına
veya sonuna **rastgele bir ek** (ör. 00–99 arası iki basamak) koyarak yazmaları
100 farklı anahtara, dolayısıyla farklı partition'lara dağıtmak. Bedeli
okumadadır: okuyucu 100 anahtarın hepsini okuyup birleştirmek zorundadır. Bu
yüzden bu teknik yalnızca bilinen sıcak anahtarlarda uygulanır ve hangi
anahtarların bölündüğünün ayrıca takip edilmesi gerekir.

### 6.4 Partitioning ve secondary index'ler

Birincil anahtarla erişim kolay: anahtardan partition'ı hesaplarsın. Ama
"rengi kırmızı olan arabalar" gibi bir **secondary index** sorgusu herhangi bir
partition'daki kayıtlara denk gelebilir. İki yaklaşım var.

#### Local index (document-partitioned)

Her partition yalnızca **kendi kayıtlarının** index'ini tutar. Yazma kolaydır:
yalnızca kaydın partition'ı güncellenir. Okumada ise sorgu **bütün
partition'lara** gönderilip sonuçlar birleştirilir (**scatter/gather**). Tek
bir yavaş partition bütün sorguyu yavaşlatır (tail latency amplification).
MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud ve VoltDB bu yaklaşımı
kullanır.

#### Global index (term-partitioned)

Index'in kendisi de partition'lanır, ama **index'lenen değere göre**: `renk:a`
ile `renk:m` arası bir index partition'ında, gerisi diğerinde. Okuma verimlidir:
"kırmızı" sorgusu tek bir index partition'ına gider. Yazma ise yavaş ve
karmaşıktır: tek bir kaydın yazılması birden fazla index partition'ını
etkileyebilir. Bu yüzden global index'ler genellikle **asenkron** güncellenir;
yazmadan hemen sonra index'i okursan değişikliği göremeyebilirsin. DynamoDB'nin
global secondary index'leri bu şekilde çalışır.

```mermaid
flowchart TB
  subgraph LOCAL["Local index: sorgu her partition'a gider"]
    direction LR
    Q1["renk = kırmızı?"] --> P0["Partition 0<br/>kayıtlar + kendi index'i<br/>kırmızı: 191, 306"]
    Q1 --> P1["Partition 1<br/>kayıtlar + kendi index'i<br/>kırmızı: 768"]
    Q1 --> P2["Partition 2<br/>kayıtlar + kendi index'i<br/>kırmızı: (yok)"]
  end
  subgraph GLOBAL["Global index: index de değere göre bölünür"]
    direction LR
    Q2["renk = kırmızı?"] --> I0["Index partition a–m<br/>gri: ..., kırmızı: 191, 306, 768"]
    I0 -.-> R["Kayıtları ilgili<br/>veri partition'larından getir"]
    W["Kayıt 768 yazıldı"] -. "asenkron güncelleme" .-> I0
  end
```

### 6.5 Request routing: isteği doğru partition'a yönlendirmek

İstemci "anahtar `user:42`'yi istiyorum" dediğinde, isteği hangi düğüme
göndereceğini nasıl bilir? Partition'lar rebalancing ile yer değiştirdiği için
bu bilginin güncel tutulması gerekir. Bu, genel bir **service discovery**
problemidir. Üç yaklaşım:

```mermaid
flowchart LR
  subgraph A1["1. Herhangi bir düğüm"]
    direction TB
    c1["İstemci"] --> n1["Rastgele düğüm"]
    n1 -->|"partition bende değilse<br/>doğru düğüme ilet"| n2["Doğru düğüm"]
  end
  subgraph A2["2. Routing katmanı"]
    direction TB
    c2["İstemci"] --> rt["Partition-aware router<br/>(ör. mongos)"]
    rt --> n3["Doğru düğüm"]
  end
  subgraph A3["3. Akıllı istemci"]
    direction TB
    c3["İstemci (eşlemeyi bilir)"] --> n4["Doğru düğüm"]
  end
  ZK[("Koordinasyon servisi<br/>ZooKeeper / etcd<br/>partition → düğüm eşlemesi")]
  ZK -. "değişiklik bildirimi" .-> rt
  ZK -. "değişiklik bildirimi" .-> c3
```

Eşlemenin güvenilir kaynağı genellikle ZooKeeper veya etcd gibi bir
koordinasyon servisidir (bölüm 9.7). HBase ve SolrCloud ZooKeeper kullanır;
MongoDB kendi config server'larını ve `mongos` router'larını kullanır;
Cassandra ve Riak ise düğümler arasında **gossip protokolü** ile küme durumunu
yayar. Kafka eskiden partition meta verisi için ZooKeeper kullanıyordu;
**Kafka 4.0 (Mart 2025)** itibarıyla ZooKeeper tamamen kaldırıldı ve meta veri
Kafka'nın kendi Raft tabanlı **KRaft** protokolüyle yönetiliyor
([duyuru](https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/)).

#### Paralel sorgular

Buraya kadar tek anahtarlı basit sorgulara baktık. Analitik sistemlerdeki
**MPP** (massively parallel processing) motorları ise join, filtre ve
aggregate içeren karmaşık sorguları birden çok aşamaya ve partition'a bölüp
paralel yürütür. Bu konu bölüm 10'daki batch işleme fikirleriyle doğrudan
ilişkilidir.

---

## 7. 💼 Transaction'lar

Bir veri sisteminde ters gidebilecek çok şey var: yazma sırasında yazılım veya
donanım çökebilir, uygulama işlemin ortasında çökebilir, ağ kesilebilir,
birden fazla istemci aynı anda yazıp birbirinin değişikliğini ezebilir, bir
istemci yarım güncellenmiş veriyi okuyabilir. **Transaction**, birden fazla
okuma ve yazmayı tek bir mantıksal birim olarak gruplamanın yoludur: ya hepsi
başarılı olur (**commit**) ya da hiçbiri etkili olmaz (**abort**, rollback).
Başarısız olursa uygulama güvenle tekrar deneyebilir.

Transaction'lar doğa kanunu değildir; uygulama geliştirmeyi basitleştirmek için
yaratılmış bir **soyutlamadır**. Bazı eşzamanlılık ve arıza sorunlarını
veritabanına devretmeni sağlar. Ama hangi sorunları devrettiğini bilmek için
izolasyon seviyelerinin ne garanti ettiğini anlaman gerekir.

### 7.1 ACID'in gerçek anlamı ⚗️

ACID terimi 1983'te Theo Härder ve Andreas Reuter tarafından ortaya atıldı.
Pratikte farklı veritabanlarının "ACID uyumlu" derken farklı şeyleri
kastettiğini akılda tutmak gerekir; terim biraz da bir pazarlama etiketine
dönüşmüştür.

**Atomicity (atomiklik).** Genel programlamada "atomik", başka bir thread'in
yarım hali göremeyeceği anlamına gelir. ACID'de ise anlam farklıdır ve
**eşzamanlılıkla ilgili değildir**: bir transaction'ın birden fazla yazması
varsa ve ortada bir hata olursa (çökme, ağ kesintisi, kısıt ihlali), yapılmış
yazmalar **geri alınır**. Kitap bu özellik için "abortability" kelimesinin daha
uygun olacağını söyler. Değeri şudur: hata olursa uygulama "hangi adımlar
uygulandı, hangileri uygulanmadı" diye düşünmek zorunda kalmaz; tekrar
denemek güvenlidir.

**Consistency (tutarlılık).** Verinin uygulamaya özgü değişmezlerinin
(invariant) her zaman sağlanması: "muhasebede her hesap hareketinin toplamı
sıfırdır" gibi. Ama bu değişmezleri veritabanı bilmez; transaction'ları bu
değişmezleri koruyacak şekilde yazmak **uygulamanın** sorumluluğudur.
Veritabanı yalnızca bazılarını kısıtlarla (foreign key, unique, check)
zorlayabilir. Bu yüzden C, diğer üçünden farklı olarak aslında veritabanının
değil uygulamanın özelliğidir. "Consistency" kelimesinin bu kitapta en az dört
farklı anlamda kullanıldığına dikkat: replikasyonda eventual consistency,
consistent hashing, CAP teoremindeki consistency (linearizability) ve ACID'deki
consistency.

**Isolation (izolasyon).** Eşzamanlı çalışan transaction'ların birbirinin
işine karışmaması. Ders kitabı tanımı **serializability**dir: sonuç,
transaction'lar sırayla tek tek çalışmış gibi olmalıdır. Pratikte bunun
performans maliyeti yüksek olduğu için çoğu veritabanı varsayılan olarak daha
zayıf seviyeler kullanır. Örneğin Oracle'ın "serializable" adlı seviyesi
aslında **snapshot isolation**'dır; serializability'den daha zayıftır.

**Durability (kalıcılık).** Commit edilen veri, donanım arızası veya çökme
olsa bile kaybolmaz. Tek düğümde bu, verinin diske (ve WAL'a) yazılması;
replikasyonlu sistemde verinin birkaç düğüme kopyalanması demektir. **Mükemmel
kalıcılık yoktur:** bütün diskler ve bütün yedekler aynı anda yok olabilir;
SSD'ler bazen `fsync` sonrası bile veri kaybeder; bozuk bir disk kontrolcüsü
sessizce veri bozabilir. Kalıcılık bir risk azaltma tekniğidir, mutlak bir
garanti değil. Pratikte birden fazla teknik (diske yazma, replikasyon,
yedekleme) birlikte kullanılır.

> **BASE** (Basically Available, Soft state, Eventual consistency) terimi
> "ACID olmayan sistemler" için kullanılır; ama "ACID değil" dışında net bir
> anlamı yoktur.

### 7.2 Tek nesneli ve çok nesneli işlemler

Çok nesneli transaction'lar şu durumlarda gerekir: ilişkisel modelde bir
satırın başka bir tablodaki satıra yaptığı referansın geçerli kalması;
belge modelinde denormalize edilmiş birden fazla belgenin birlikte
güncellenmesi; secondary index'lerin kayıtla tutarlı kalması.

Tek bir nesneye yazmak için bile atomiklik ve izolasyon gerekir: 20 KB'lık bir
JSON belgesi yazılırken çökme olursa yarım bir belge kalmamalı. Bu yüzden
depolama motorları tek nesne düzeyinde neredeyse her zaman atomiklik (log ile)
ve izolasyon (nesne başına kilit ile) sağlar. Bazı veritabanları ayrıca
**atomik artırma** (`INCR`, `$inc`) ve **compare-and-set** gibi işlemler sunar.
Bunlar faydalıdır ama kelimenin olağan anlamında "transaction" değildir;
birden fazla nesneyi kapsamazlar.

#### Abort edilen transaction'ı tekrar denemek

Transaction'ın en büyük faydası, abort edildiğinde güvenle tekrar
denenebilmesidir. Ama retry de masum değildir:

- Transaction aslında **başarılı olmuş**, ama commit onayı ağda kaybolmuşsa,
  tekrar denemek işlemi iki kez yapar. Uygulama düzeyinde bir **idempotency
  anahtarı** gerekir (bölüm 12.4).
- Hata aşırı yükten kaynaklanıyorsa, hemen tekrar denemek yükü artırır.
  **Exponential backoff** ve deneme sayısı sınırı gerekir.
- Yalnızca **geçici** hatalarda (deadlock, serialization failure, ağ kesintisi,
  failover) tekrar denemek mantıklıdır. Kısıt ihlali gibi **kalıcı** hatalarda
  anlamsızdır.
- Transaction'ın veritabanı dışında yan etkileri varsa (e-posta göndermek
  gibi), bu yan etkiler abort'ta geri alınmaz.

Aşağıdaki helper bu kuralları uygular: yalnızca açıkça geçici olarak
sınıflandırılmış hataları ve yalnızca çağıranın idempotent olduğunu beyan
ettiği işlemleri tekrar dener. Bekleme süresi **full jitter** ile hesaplanır:
üst sınır uygulandıktan sonra 0 ile o sınır arasında rastgele bir değer. Bu,
aynı anda başarısız olan çok sayıda istemcinin hep birlikte tekrar deneyip
sistemi yeniden boğmasını engeller.

```ts
import { randomInt } from 'node:crypto';
import { setTimeout as sleep } from 'node:timers/promises';

export interface RetryOptions {
  idempotent: boolean; // false ise hiç tekrar deneme
  maxAttempts: number;
  baseMs: number;
  capMs: number;
  isRetryable: (err: unknown) => boolean;
}

export async function withRetry<T>(
  op: (attempt: number) => Promise<T>,
  opts: RetryOptions,
): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await op(attempt);
    } catch (err) {
      const canRetry = opts.idempotent
        && attempt < opts.maxAttempts
        && opts.isRetryable(err);
      if (!canRetry) throw err;
      const ceiling = Math.min(opts.capMs, opts.baseMs * 2 ** attempt);
      await sleep(randomInt(0, ceiling + 1)); // full jitter, cap sonrası
    }
  }
}

// PostgreSQL: serialization_failure (40001) ve deadlock_detected (40P01)
// geçicidir; transaction baştan tekrar çalıştırılabilir.
export const isPgTransient = (err: unknown): boolean =>
  typeof err === 'object' && err !== null && 'code' in err
  && (err.code === '40001' || err.code === '40P01');
```

### 7.3 Zayıf izolasyon: read committed

Eşzamanlılık hataları zamanlamaya bağlıdır, test ile bulunması zordur ve
tekrar üretilmesi güçtür. Serializable izolasyon bunları tamamen önler, ama
maliyeti yüzünden birçok veritabanı varsayılan olarak daha zayıf bir seviye
kullanır. Zayıf seviyeler **bazı** anomalileri önler, hepsini değil. Hangi
anomaliyi önlediklerini bilmek bu yüzden önemlidir.

**Read committed** en temel seviyedir ve iki garanti verir:

1. **Dirty read yok:** Başka bir transaction'ın henüz commit etmediği veriyi
   okumazsın.
2. **Dirty write yok:** Başka bir transaction'ın henüz commit etmediği veriyi
   ezmezsin.

PostgreSQL, Oracle ve SQL Server'ın varsayılan seviyesidir. (MySQL InnoDB'nin
varsayılanı ise `REPEATABLE READ`'dir.)

```mermaid
sequenceDiagram
  participant T1 as Transaction 1
  participant DB as Veritabanı
  participant T2 as Transaction 2
  T1->>DB: UPDATE stok SET adet = 4 WHERE id = 1 (önce 5)
  T2->>DB: SELECT adet WHERE id = 1
  DB-->>T2: 5 (commit edilmiş eski değer)
  Note over T2: Read committed: 4'ü göremez
  T1->>DB: COMMIT
  T2->>DB: SELECT adet WHERE id = 1
  DB-->>T2: 4
```

**Nasıl uygulanır?** Dirty write'ı önlemek için satır düzeyinde yazma kilidi
kullanılır: bir satırı değiştirmek isteyen transaction kilidi alır ve commit
veya abort edene kadar tutar. Dirty read için okumaya da kilit koymak mümkündür
ama uzun süren bir yazma transaction'ı bütün okumaları bekletir. Bu yüzden
veritabanları her satır için **eski commit edilmiş değeri** de hatırlar; yazma
transaction'ı sürerken diğer okuyuculara eski değer verilir.

#### Read committed neyi önlemez: read skew

Kendi örneğimiz: Deniz'in vadesiz hesabında 300 TL, birikim hesabında 700 TL
var; toplam 1000 TL. Bir transfer transaction'ı birikimden vadesize 200 TL
aktarırken Deniz bakiyelerine bakar:

```mermaid
sequenceDiagram
  participant D as Deniz (okuyucu)
  participant DB as Veritabanı
  participant T as Transfer
  D->>DB: SELECT bakiye FROM hesap WHERE ad = 'vadesiz'
  DB-->>D: 300
  T->>DB: UPDATE vadesiz: 300 → 500
  T->>DB: UPDATE birikim: 700 → 500
  T->>DB: COMMIT
  D->>DB: SELECT bakiye FROM hesap WHERE ad = 'birikim'
  DB-->>D: 500
  Note over D: 300 + 500 = 800 TL görüyor<br/>200 TL "kayboldu"
```

Her okuma commit edilmiş bir değer döndürdü, yani read committed ihlal
edilmedi. Ama iki okuma veritabanının **farklı anlarına** ait. Buna **read
skew** veya **non-repeatable read** denir. Deniz sayfayı yenilediğinde
doğru toplamı görür, bu yüzden bu senaryoda zarar küçüktür. Şu durumlarda ise
kabul edilemez:

- **Yedek alma:** Yedeklemek saatler sürer; yedeğin bir kısmı eski, bir kısmı
  yeni veri içerirse, geri yüklendiğinde tutarsızlık kalıcı hale gelir.
- **Analitik sorgular ve bütünlük kontrolleri:** Veritabanının büyük kısmını
  tarayan bir sorgu, farklı anlara ait parçalar görürse anlamsız sonuç üretir.

### 7.4 Snapshot isolation ve MVCC 📸

**Snapshot isolation**'da her transaction, veritabanının **başladığı andaki
tutarlı bir görüntüsünü (snapshot)** okur. Başka transaction'lar sonradan
commit etse bile o transaction eski görüntüyü görmeye devam eder. Read skew
böylece ortadan kalkar; uzun süren yedekleme ve analitik sorgular için
idealdir.

Temel ilke: **okuyucular yazıcıları, yazıcılar okuyucuları bloklamaz.**
Yazma çakışmalarını önlemek için yazma kilitleri yine kullanılır.

#### MVCC nasıl çalışır?

Veritabanı bir satırın **birden fazla commit edilmiş sürümünü** aynı anda
tutar. Buna **multi-version concurrency control (MVCC)** denir. PostgreSQL'deki
uygulamanın basitleştirilmiş hali şöyledir: her transaction'a artan bir ID
(txid) verilir. Her satır sürümünde iki alan vardır: `xmin` (bu sürümü yaratan
transaction) ve `xmax` (bu sürümü silen veya güncelleyen transaction; yoksa
boş). Güncelleme, eski sürümü silinmiş olarak işaretleyip yeni bir sürüm
eklemek demektir.

Bir sürümün bir transaction'a görünür olması için:

1. Sürümü yaratan transaction, okuyan transaction başladığında **commit
   edilmiş** olmalı.
2. Sürüm silinmemiş olmalı, ya da onu silen transaction okuyan başladığında
   henüz commit edilmemiş olmalı.

```mermaid
flowchart LR
  subgraph ROWS["hesap tablosunda 'birikim' satırının sürümleri"]
    direction TB
    v1["bakiye = 700<br/>xmin = 10, xmax = 15"]
    v2["bakiye = 500<br/>xmin = 15, xmax = (boş)"]
  end
  T12["txid 12 (tx 15'ten önce başladı)<br/>snapshot: 15 görünmez"] -->|"görür"| v1
  T20["txid 20 (tx 15 commit olduktan sonra)"] -->|"görür"| v2
```

Önceki read skew örneği snapshot isolation altında: Deniz'in transaction'ı
transferden önce başladığı için ikinci okumada da birikim hesabının **700 TL**
olan eski sürümünü görür. Toplam 1000 TL çıkar.

Artık hiçbir transaction'ın göremeyeceği eski sürümler arka planda temizlenir
(PostgreSQL'de **VACUUM**). Index'ler de bu çoklu sürümlerle çalışmak zorundadır:
ya index bir satırın tüm sürümlerini gösterir ve okuma sırasında görünmeyenler
filtrelenir, ya da (CouchDB, LMDB gibi) copy-on-write B-tree'ler her yazmada
ağacın değişen kısmının yeni bir kopyasını oluşturur.

#### Seviye adlarındaki karmaşa

SQL standardı izolasyon seviyelerini System R'ın 1975 tanımlarına dayanarak
belirlemiştir ve o zaman snapshot isolation henüz icat edilmemişti. Bu yüzden
standartta "snapshot isolation" diye bir seviye yoktur ve veritabanları aynı
şeye farklı adlar verir:

| Veritabanı | Seviye adı | Gerçekte sağlanan |
|---|---|---|
| PostgreSQL | `REPEATABLE READ` | Snapshot isolation (lost update tespiti dahil) |
| MySQL InnoDB | `REPEATABLE READ` (varsayılan) | MVCC tabanlı tutarlı okuma; lost update'i otomatik tespit etmez |
| Oracle | `SERIALIZABLE` | Snapshot isolation (gerçek serializability değil) |
| PostgreSQL | `SERIALIZABLE` (9.1'den beri) | Gerçek serializability (SSI) |
| SQL Server | `SNAPSHOT` | Snapshot isolation |

Sonuç: Bir veritabanının "repeatable read" ya da "serializable" demesi, hangi
anomaliyi önlediğini söylemez. Dokümantasyonu oku, mümkünse kendi
senaryolarınla test et.

### 7.5 Lost update 🧨

Buraya kadar okuyucuların eşzamanlı yazmalar karşısında ne gördüğüne baktık.
İki **yazıcı** aynı anda çalışınca da sorunlar çıkar. En bilineni **lost
update**: iki transaction aynı değeri okur, değiştirir ve geri yazar
(**read-modify-write** döngüsü); biri diğerinin değişikliğini ezer.

```mermaid
sequenceDiagram
  participant A as İstek A
  participant DB as Veritabanı
  participant B as İstek B
  A->>DB: SELECT begeni FROM post WHERE id = 9
  DB-->>A: 41
  B->>DB: SELECT begeni FROM post WHERE id = 9
  DB-->>B: 41
  A->>DB: UPDATE post SET begeni = 42 WHERE id = 9
  B->>DB: UPDATE post SET begeni = 42 WHERE id = 9
  Note over DB: İki beğeni geldi, sayaç yalnızca 1 arttı
```

Aynı desen bir JSON belgesinde liste güncellemekte, iki kullanıcının aynı
wiki sayfasını aynı anda düzenleyip tamamını kaydetmesinde de görülür.

**Çözümler:**

1. **Atomik yazma işlemleri:** Read-modify-write döngüsünü veritabanına bırak.

   ```sql
   UPDATE post SET begeni = begeni + 1 WHERE id = 9;
   ```

   MongoDB'de `$inc`, `$push`; Redis'te `INCR`. Mümkün olan her yerde ilk
   tercih budur. ORM'ler kolayca `obj.count = obj.count + 1; save()` biçiminde
   güvensiz kod ürettiği için dikkat gerekir.

2. **Açık kilitleme:** Değeri okurken satırı kilitle; diğer transaction'lar
   ilk transaction bitene kadar bekler.

   ```sql
   BEGIN;
   SELECT * FROM figur WHERE oyun_id = 222 AND oyuncu_id = 7 FOR UPDATE;
   -- hamlenin geçerli olup olmadığını uygulamada kontrol et
   UPDATE figur SET konum = 'c4' WHERE id = 1234;
   COMMIT;
   ```

3. **Otomatik tespit:** Transaction'ları paralel çalıştır; veritabanı lost
   update fark ederse birini abort etsin, uygulama tekrar denesin.
   PostgreSQL'in repeatable read'i, Oracle'ın serializable'ı ve SQL Server'ın
   snapshot seviyesi bunu yapar. MySQL InnoDB'nin repeatable read'i yapmaz.

4. **Compare-and-set:** Değeri yalnızca okunduğundan beri değişmemişse güncelle.
   Belge veritabanlarında sık kullanılan bir sürüm alanıyla
   (**optimistic concurrency control**):

   ```ts
   import type { Collection } from 'mongodb';

   interface Page { _id: string; body: string; version: number }

   // Sürüm eşleşmezse kimseyi ezmeden 'conflict' döner; çağıran yeniden
   // okuyup kullanıcıya birleştirme sunabilir.
   export async function savePage(
     pages: Collection<Page>,
     id: string,
     body: string,
     readVersion: number,
   ): Promise<'ok' | 'conflict'> {
     const res = await pages.updateOne(
       { _id: id, version: readVersion },
       { $set: { body }, $inc: { version: 1 } },
       { maxTimeMS: 2_000 },
     );
     return res.matchedCount === 1 ? 'ok' : 'conflict';
   }
   ```

   Dikkat: SQL'de `WHERE` koşulu snapshot'tan okunuyorsa compare-and-set
   eşzamanlı bir yazmayı göremeyebilir. Kullandığın veritabanında bu desenin
   güvenli olduğunu doğrula.

**Replikasyonlu sistemlerde:** Multi-leader ve leaderless sistemlerde tek bir
güncel kopya olmadığı için kilit ve compare-and-set işe yaramaz. Burada
eşzamanlı yazmaların kardeş değerler olarak saklanıp sonra birleştirilmesi
gerekir. Değişmeli (commutative) işlemler (sayaç artırma, kümeye ekleme)
otomatik birleştirilebilir. LWW ise varsayılan olarak lost update'e **açıktır**.

### 7.6 Write skew ve phantom 👻

Lost update iki transaction'ın **aynı nesneyi** güncellemesiydi. Daha sinsi bir
anomali **farklı nesneleri** güncellerken ortaya çıkar.

Kendi örneğimiz: Bir bankada Deniz'in iki hesabı var. Kural: **iki hesabın
toplamı negatif olamaz**, ama tek bir hesap eksiye düşebilir. Şu an her iki
hesapta da 100 TL var. Deniz aynı anda iki farklı cihazdan, her iki hesaptan
150'şer TL çeker.

```mermaid
sequenceDiagram
  participant T1 as Çekim 1 (vadesiz)
  participant DB as Veritabanı (snapshot isolation)
  participant T2 as Çekim 2 (birikim)
  T1->>DB: SELECT SUM(bakiye) WHERE musteri = 'deniz'
  DB-->>T1: 200
  T2->>DB: SELECT SUM(bakiye) WHERE musteri = 'deniz'
  DB-->>T2: 200 (aynı snapshot)
  Note over T1: 200 - 150 = 50 ≥ 0, izin ver
  Note over T2: 200 - 150 = 50 ≥ 0, izin ver
  T1->>DB: UPDATE vadesiz SET bakiye = -50
  T2->>DB: UPDATE birikim SET bakiye = -50
  T1->>DB: COMMIT
  T2->>DB: COMMIT
  Note over DB: Toplam -100: kural ihlal edildi
```

İki transaction farklı satırları güncellediği için ne dirty write ne lost
update var; snapshot isolation bunu tespit etmez. Ama sırayla çalışsalardı
ikinci çekim reddedilirdi. Bu anomaliye **write skew** denir. Benzer
örnekler: "nöbette en az bir doktor kalmalı", "aynı kullanıcı adı iki kez
alınamaz", "bir oyunda iki oyuncu aynı kareye taş koyamaz", "harcama limiti
aşılamaz".

**Ortak desen:**

1. Bir `SELECT` bir koşulu kontrol eder (toplam ≥ 0 mı, bu saat boş mu?).
2. Sonuca göre uygulama karar verir.
3. Bir yazma yapılır ve bu yazma 1. adımdaki koşulun **sonucunu değiştirir**.

Bir transaction'daki yazmanın, başka bir transaction'daki **arama sorgusunun
sonucunu** değiştirmesine **phantom** denir.

**Çözümler:**

- **Serializable izolasyon** (bölüm 7.7): En temiz çözüm.
- **Kısıtlar:** Bazı durumlar unique constraint ile çözülür (kullanıcı adı).
  Çok satırlı kısıtlar ise çoğu veritabanında doğrudan desteklenmez.
- **İlgili satırları açıkça kilitlemek:** Kontrol edilen satırlar zaten
  varsa `SELECT ... FOR UPDATE` işe yarar. Yukarıdaki örnekte iki hesap satırı
  kilitlenirse ikinci çekim birincinin bitmesini bekler ve güncel toplamı görür.
- **Çakışmayı somutlaştırmak (materializing conflicts):** 1. adım "böyle bir
  satır **yok** mu?" diye soruyorsa kilitlenecek satır da yoktur. Örneğin
  toplantı odası rezervasyonunda "bu saatte rezervasyon yok mu?" kontrolü.
  Çözüm olarak her oda ve 15 dakikalık her zaman dilimi için önceden satırlar
  oluşturulur ve rezervasyon yapan transaction bu satırları `FOR UPDATE` ile
  kilitler. İşe yarar ama eşzamanlılık kontrolünü veri modeline sızdırdığı
  için son çare olmalıdır.

```sql
-- Phantom: kontrol edilen koşul "satır yok". Snapshot isolation altında iki
-- transaction da 0 görür ve ikisi de INSERT eder.
BEGIN;
SELECT count(*) FROM rezervasyon
 WHERE oda_id = 4
   AND bitis > '2027-01-05 12:00' AND baslangic < '2027-01-05 13:00';
-- 0 ise:
INSERT INTO rezervasyon (oda_id, baslangic, bitis, kisi)
VALUES (4, '2027-01-05 12:00', '2027-01-05 13:00', 'ekip-a');
COMMIT;
```

PostgreSQL'de bu özel durum için bir kısıt da var: `btree_gist` eklentisiyle
`EXCLUDE USING gist (oda_id WITH =, tstzrange(baslangic, bitis) WITH &&)`
çakışan aralıkları veritabanı düzeyinde engeller. Genel çözüm yine
serializable izolasyondur.

### 7.7 Serializability 🏰

Serializable izolasyon en güçlü seviyedir: transaction'lar paralel çalışsa bile
sonuç, **bir sırayla tek tek** çalışmış gibi olur. Böylece yukarıdaki bütün
anomaliler önlenir. Günümüzde üç uygulama yöntemi var.

#### 1. Gerçekten seri çalıştırmak

En basit yol: transaction'ları tek bir thread'de birer birer çalıştırmak.
Uzun süre verimsiz kabul edildi; 2000'lerde iki gelişme bunu mümkün kıldı:
RAM ucuzladı (veri belleğe sığıyor, disk beklenmiyor) ve OLTP
transaction'larının genellikle kısa olduğu fark edildi. VoltDB/H-Store, Redis
ve Datomic bu yaklaşımı kullanır.

Koşulları:

- **Transaction'lar kısa ve hızlı olmalı.** Tek yavaş transaction herkesi
  bekletir. Bu yüzden etkileşimli, birden fazla ağ gidiş-dönüşü olan
  transaction'lara izin verilmez; transaction kodu **stored procedure** olarak
  önceden veritabanına gönderilir.
- **Veri belleğe sığmalı.** Diskten okuma gerektiren transaction tek thread'i
  durdurur.
- **Yazma throughput'u tek CPU çekirdeğiyle sınırlıdır.** Aşmak için veri
  partition'lanır ve her partition kendi thread'inde çalışır. Ama birden fazla
  partition'a dokunan transaction'lar ek koordinasyon gerektirir ve çok daha
  yavaştır.

#### 2. Two-phase locking (2PL)

Yaklaşık 30 yıl boyunca serializability için tek yaygın algoritma buydu.
(İsim benzerliğine dikkat: **2PL ile 2PC tamamen farklı şeylerdir**; 2PC
bölüm 9.5'te.)

Snapshot isolation'da okuyucular ve yazıcılar birbirini bloklamaz. 2PL'de ise
bloklar:

- Bir nesneyi okumak için **shared lock** alınır. Birden fazla okuyucu aynı
  anda shared lock tutabilir.
- Yazmak için **exclusive lock** gerekir. Exclusive lock varken kimse okuyamaz
  veya yazamaz; okuyucular varken kimse yazamaz.
- Kilitler **transaction sonuna kadar** tutulur. İlk aşamada kilitler alınır
  (expanding), commit veya abort ile hepsi bırakılır (shrinking). Adı buradan
  gelir.

MySQL InnoDB ve SQL Server'ın serializable seviyeleri 2PL kullanır.

Phantom'ları önlemek için yalnızca mevcut satırlar değil, **arama koşulları**
da kilitlenmelidir. Bir **predicate lock** "oda 4, 12:00–13:00 arası" gibi bir
koşula uyan bütün satırları, henüz var olmayanlar dahil kilitler. Predicate
lock'ların kontrolü pahalı olduğu için pratikte **index-range lock** (next-key
locking) kullanılır: koşulu kapsayan daha geniş bir aralık (ör. oda 4'ün bütün
rezervasyonları, ya da index'teki bir aralık) kilitlenir.

**Bedeli:** Throughput ve response time ciddi şekilde kötüleşir. Bir
transaction'ın beklediği kilit zinciri uzayabilir; p99 gecikme öngörülemez
hale gelir. **Deadlock**'lar sık olur: veritabanı tespit edip birini abort
eder ve uygulamanın tekrar denemesi gerekir.

#### 3. Serializable snapshot isolation (SSI)

2008'de Michael Cahill ve arkadaşlarının yayımladığı bir algoritma.
Snapshot isolation'ın üzerine kurulur ve tam serializability sağlarken
performans kaybı küçüktür. PostgreSQL 9.1'den beri `SERIALIZABLE` seviyesi SSI
kullanır.

2PL **pesimistik**tir: bir şey ters gidebilecekse bekler. SSI
**optimistik**tir: transaction'ları bloklamadan çalıştırır, commit anında
serializability'nin ihlal edilip edilmediğini kontrol eder; ihlal edildiyse
transaction'ı abort eder. Çekişme düşükse optimistik yöntem çok daha iyi
performans verir; çekişme yüksekse çok sayıda abort ve retry olur.

Write skew'in özü, transaction'ın **artık geçerli olmayan bir öncül**
(premise) üzerinden karar vermesidir: "toplam 200" diye okudu, ama commit
ettiğinde bu doğru değildi. SSI bu durumu iki şekilde yakalar:

1. **Eski MVCC okumalarını tespit etmek:** Transaction okuma yaptığında,
   başka bir transaction'ın henüz commit edilmemiş yazmasını görmezden
   gelmişse veritabanı bunu not eder. Commit anında o yazma commit edilmişse,
   bu transaction abort edilir.
2. **Önceki okumaları etkileyen yazmaları tespit etmek:** Transaction yazma
   yaptığında, aynı veriyi yakın zamanda okumuş diğer transaction'lar
   index üzerinden bulunur ve okudukları verinin artık eskidiği kendilerine
   bildirilir (2PL'deki kilitlere benzer bir iz, ama bloklamaz).

```mermaid
sequenceDiagram
  participant T1 as Çekim 1
  participant DB as PostgreSQL (SERIALIZABLE)
  participant T2 as Çekim 2
  T1->>DB: SUM(bakiye) oku → 200
  T2->>DB: SUM(bakiye) oku → 200
  T1->>DB: UPDATE vadesiz
  T2->>DB: UPDATE birikim
  T1->>DB: COMMIT
  DB-->>T1: OK
  T2->>DB: COMMIT
  DB-->>T2: ERROR 40001 serialization_failure
  Note over T2: Uygulama transaction'ı baştan<br/>tekrar dener, güncel toplamı (50) görür<br/>ve çekimi reddeder
```

Uygulama tarafında bu şu demek: serializable kullanıyorsan transaction'ı
**baştan sona yeniden çalıştırılabilir** bir fonksiyon olarak yaz ve
serialization hatasında tekrar dene.

```ts
import type { Pool } from 'pg';
import { isPgTransient, withRetry } from './retry.js';

export async function withdraw(
  pool: Pool,
  customer: string,
  account: string,
  amount: number,
): Promise<void> {
  // Transaction'ın tamamı tek birim olarak tekrar denenir; yan etki yok.
  await withRetry(async () => {
    const client = await pool.connect();
    try {
      await client.query('BEGIN ISOLATION LEVEL SERIALIZABLE');
      await client.query("SET LOCAL statement_timeout = '2s'");
      const { rows } = await client.query<{ total: string }>(
        'SELECT SUM(balance) AS total FROM accounts WHERE customer = $1',
        [customer],
      );
      if (Number(rows[0]?.total ?? 0) - amount < 0) {
        throw new Error('insufficient funds'); // kalıcı hata: retry yok
      }
      await client.query(
        'UPDATE accounts SET balance = balance - $1 WHERE id = $2',
        [amount, account],
      );
      await client.query('COMMIT');
    } catch (err) {
      await client.query('ROLLBACK').catch(() => undefined);
      throw err;
    } finally {
      client.release();
    }
  }, {
    idempotent: true, // abort edilen transaction hiçbir etki bırakmaz
    maxAttempts: 5,
    baseMs: 20,
    capMs: 500,
    isRetryable: isPgTransient,
  });
}
```

Not: Burada `idempotent: true` demek güvenlidir, çünkü serialization hatasında
veritabanı transaction'ı tamamen geri alır. Ama `COMMIT` cevabı ağda
kaybolursa transaction'ın commit edilip edilmediğini bilemezsin; para
çekme gibi işlemlerde bunun için ayrıca bir idempotency anahtarı gerekir
(bölüm 12.4).

#### Özet: hangi seviye neyi önler?

| Anomali | Read committed | Snapshot isolation | Serializable |
|---|---|---|---|
| Dirty read | Önler | Önler | Önler |
| Dirty write | Önler | Önler | Önler |
| Read skew (non-repeatable read) | Önlemez | Önler | Önler |
| Lost update | Önlemez | Uygulamaya göre değişir (PostgreSQL tespit eder, MySQL etmez) | Önler |
| Write skew | Önlemez | Önlemez | Önler |
| Phantom (write skew biçiminde) | Önlemez | Önlemez | Önler |

---

## 8. 🌪️ Dağıtık Sistemlerin Sorunları

Tek bir bilgisayarda yazılım genellikle **deterministiktir**: ya çalışır ya
tamamen çöker. Donanım hatası varsa çoğu zaman bütün makine durur; "yarım
doğru" bir sonuç vermek yerine çökmek tercih edilir. Dağıtık sistemde ise
bazı parçalar çalışırken bazıları öngörülemez biçimde bozuk olabilir. Buna
**partial failure** denir ve dağıtık sistemleri zor yapan şey **belirsizliktir**
(nondeterminism): bir şeyin başarılı olup olmadığını çoğu zaman **bilemezsin**.

Kitabın bu bölümdeki tutumu karamsar gibi görünür ama amaç pratiktir: neyin
ters gidebileceğini bilmeden ona dayanıklı bir sistem kuramazsın.

### 8.1 Güvenilmez ağlar 🌐

Veri merkezlerindeki dağıtık sistemlerin çoğu **shared-nothing** mimaridedir
ve düğümler yalnızca ağ üzerinden haberleşir. Bu ağlar **asenkron paket
ağlarıdır**: bir paketin ulaşacağının da ne zaman ulaşacağının da garantisi
yoktur. Bir istek gönderip cevap beklerken şunlardan biri olmuş olabilir:

```mermaid
sequenceDiagram
  participant C as İstemci
  participant N as Ağ
  participant S as Sunucu
  C->>N: istek
  alt 1. istek kayboldu
    N--xS: (ulaşmadı)
  else 2. istek kuyrukta bekliyor
    N-->>S: (çok geç ulaşacak)
  else 3. sunucu çöktü veya askıda (GC duraklaması)
    N->>S: istek
    Note over S: işlemiyor
  else 4. sunucu işledi, cevap kayboldu
    N->>S: istek
    S->>N: cevap
    N--xC: (ulaşmadı)
  else 5. sunucu işledi, cevap gecikiyor
    N->>S: istek
    S->>N: cevap
    Note over N: ağ tıkanık
  end
  Note over C: Hepsinde istemcinin gördüğü aynı:<br/>cevap yok → timeout
```

Bu durumların hepsinde istemcinin göreceği tek şey **timeout**'tur. Özellikle
4. durum önemli: işlem **gerçekleşmiş** olabilir. Bu yüzden timeout sonrası
retry yalnızca **idempotent** işlemler için güvenlidir; para transferi gibi
işlemlerde istemci bir idempotency anahtarı göndermelidir.

Ağ sorunları yalnızca teoride değil; kitap, büyük veri merkezlerinde ağ
bölünmelerinin, switch arızalarının ve hatta köpekbalıklarının denizaltı
kablolarını ısırmasının belgelendiğini aktarır. Ağın **bir gün mutlaka**
bölüneceğini varsayan ve buna nasıl tepki vereceğini önceden tasarlayan bir
yazılım gerekir. Bunu test etmenin yolu da yine kasıtlı ağ arızası
oluşturmaktır.

#### Timeout ne kadar olmalı?

Kesin bir doğru cevap yoktur. Uzun timeout, ölü bir düğümün fark edilmesini
geciktirir. Kısa timeout ise yalnızca yavaş olan bir düğümü ölü sayar;
o düğümün işi başkasına aktarılırken iş iki kez yapılabilir, ayrıca aktarım
zaten yüklü olan sisteme ek yük bindirir ve zincirleme arızaya yol açabilir.

Teorik olarak her paketin en fazla `d` sürede ulaştığı ve her düğümün en fazla
`r` sürede cevap verdiği garanti edilseydi, `2d + r` iyi bir timeout olurdu.
Ama asenkron ağlarda **gecikmenin üst sınırı yoktur** (unbounded delay):

- Switch kuyrukları: Birden fazla makine aynı hedefe gönderiyorsa paketler
  switch'te sıraya girer. Kuyruk dolunca paket düşer ve yeniden gönderilir.
- İşletim sistemi kuyrukları: CPU çekirdekleri meşgulse gelen paket
  uygulamaya ulaşmadan bekler.
- Sanallaştırma: Sanal makine başka bir VM'e CPU verildiği sırada birkaç
  milisaniye tamamen duraklatılabilir.
- TCP akış ve tıkanıklık kontrolü: Gönderici kendi hızını düşürür, kaybolan
  paketleri belirli bir süre sonra yeniden gönderir.

Pratik yaklaşım: gecikme dağılımını ölçüp timeout'u ona göre seçmek, ya da
sabit bir değer yerine ölçülen jitter'a göre dinamik ayarlamak. Cassandra ve
Akka'daki **Phi Accrual failure detector** bu fikri kullanır.

> Neden telefon şebekesi gibi garantili gecikme yok? Klasik telefon hatları
> bir arama için sabit bant genişliği ayırır (circuit switching). Veri
> merkezi ağları ise ani yük patlamalarına (bursty traffic) göre optimize
> edilmiştir; kullanılmayan kapasiteyi rezerve etmek yerine paylaştırır. Bu
> maliyet açısından verimli ama gecikmeyi öngörülemez kılar.

### 8.2 Güvenilmez saatler ⏰

Her makinenin kendi donanım saati vardır (genellikle bir kuvars kristal
osilatör) ve hepsi biraz farklı hızda çalışır. **NTP** (Network Time Protocol)
ile bir zaman sunucusuna göre ayarlanırlar, ama bu ayarın doğruluğu ağ
gecikmesiyle sınırlıdır.

#### Saatin iki türü

| | Time-of-day clock | Monotonic clock |
|---|---|---|
| Ne döndürür | Takvim tarihi ve saati (epoch'tan beri geçen süre) | Belirli olmayan bir başlangıçtan beri geçen süre |
| Node'daki karşılığı | `Date.now()` | `performance.now()`, `process.hrtime.bigint()` |
| Geriye gidebilir mi | **Evet:** NTP düzeltmesinde, artık saniyede, elle ayarlanınca | Hayır, yalnızca ileri gider |
| Ne için uygun | Bir olayın takvimdeki zamanını kaydetmek | **Süre ölçmek:** timeout, latency, rate limit |
| Makineler arası karşılaştırma | Kısıtlı (sapma var) | Anlamsız |

```ts
// Yanlış: Date.now() ile süre ölçmek. NTP saati geri alırsa süre negatif
// çıkabilir, ileri alırsa sahte bir timeout tetiklenir.
const start = Date.now();
// ... iş ...
const elapsedWrong = Date.now() - start;

// Doğru: monotonic saat.
const t0 = performance.now();
// ... iş ...
const elapsedMs = performance.now() - t0;
```

#### Saatler ne kadar sapar?

Kitabın aktardığı sayılar: Google, sunucuları için **200 ppm** (milyonda 200)
saat sapması varsayar. Bu, saati her 30 saniyede bir senkronize edilen bir
makine için **6 ms**, günde bir senkronize edilen için **yaklaşık 17 saniye**
sapma demektir (200 × 10^-6 × 86.400 s ≈ 17,3 s). Ek sorunlar:

- Saat NTP sunucusundan çok farklıysa senkronizasyonu reddedebilir ya da
  **zorla sıfırlanabilir**; uygulama zamanın geriye ya da ileriye zıpladığını
  görür.
- NTP doğruluğu ağ gecikmesiyle sınırlıdır; tıkanık bir ağda hata payı
  büyür.
- **Artık saniyeler:** Bir dakika 59 ya da 61 saniye olabilir ve bunu
  varsaymayan yazılımlar çöker (bölüm 1.1'deki 2012 örneği). 2022'de Ağırlıklar
  ve Ölçüler Genel Konferansı (CGPM) artık saniye uygulamasına en geç 2035'te
  son verilmesine karar verdi; ama o tarihe kadar ve eski sistemlerde sorun
  sürmeye devam ediyor. Bazı sağlayıcılar artık saniyeyi günün tamamına
  yayarak (leap smearing) uygular.
- Sanal makinelerde, VM duraklatılıp devam ettirilince saat aniden ileri
  zıplar.

#### Senkronize saate güvenmenin tehlikesi: LWW

Multi-leader ve leaderless sistemlerde sık kullanılan **last write wins**,
"sonraki yazma" kararını zaman damgasına göre verir. Saatler senkronize
değilse:

```mermaid
sequenceDiagram
  participant A as Düğüm A (saat 3 ms ileride)
  participant B as Düğüm B (saat doğru)
  participant C as Düğüm C
  Note over A: gerçek zaman t=0
  A->>C: x = 1, ts = 42,004
  Note over B: gerçek zaman t=2 ms (A'dan sonra)
  B->>C: x = 2, ts = 42,002
  Note over C: LWW: 42,004 > 42,002<br/>x = 1 kalır, B'nin sonraki yazması<br/>sessizce kaybolur
```

B'nin yazması gerçekte **sonra** olduğu halde kaybolur ve hiçbir hata
raporlanmaz. Kitabın vardığı sonuç: olayları sıralamak için fiziksel saat
yerine **mantıksal saatler** (artan sayaçlar, Lamport timestamp, version
vector) kullanılmalıdır. Mantıksal saatler zamanın kendisini değil, olayların
**göreli sırasını** ölçer (bölüm 9.3).

#### Güven aralıkları ve TrueTime

Bir saat okumasını tek bir nokta değil, bir **aralık** olarak düşünmek daha
dürüsttür: "şu an 10:00:00,000 ile 10:00:00,007 arasında". Çoğu sistem bu
belirsizliği göstermez. Google'ın **Spanner**'ı ise **TrueTime** API'siyle
açıkça `[en erken, en geç]` aralığı döndürür. Spanner makalesine (OSDI 2012)
göre bu belirsizlik, her veri merkezindeki GPS alıcıları ve atomik saatler
sayesinde genellikle birkaç milisaniyedir (makalede yaklaşık 1–7 ms).

Spanner bunu snapshot isolation için kullanır: bir transaction commit
etmeden önce kendi zaman damgasının güven aralığı kadar **bekler** (commit
wait). Böylece daha sonra başlayan bir transaction'ın aralığı öncekiyle
örtüşmez ve zaman damgaları gerçek sırayı yansıtır. Belirsizlik küçük
tutulmalıdır, çünkü her commit bu kadar bekler.

### 8.3 Süreç duraklamaları

Klasik bir tuzak: lease (kiralama) tabanlı leader. Bir düğüm belirli bir süre
için leader olma hakkını alır ve süresi dolmadan yeniler.

```ts
// HATALI: lease kontrolü ile işlem arasında süreç duraklarsa, lease
// çoktan dolmuş ve başka bir düğüm leader olmuş olabilir.
async function leaderLoop(lease: { expiresAt: number }, q: Queue) {
  while (true) {
    const req = await q.next();
    if (lease.expiresAt - Date.now() < 10_000) {
      await renewLease(lease);
    }
    if (Date.now() < lease.expiresAt) {
      await process(req); // ← kontrol ile bu satır arasında 30 sn GC?
    }
  }
}
// (Queue, renewLease, process: örnek için varsayılmış yardımcılar)
```

Bu kodun iki sorunu var. Birincisi, lease süresi başka bir makinenin
saatiyle belirlenmiş ve yerel `Date.now()` ile karşılaştırılıyor; saatler
senkronize değilse kontrol anlamsızdır. İkincisi, daha önemlisi: kontrol ile
işlem arasında **süreç duraklayabilir**. Bunun nedenleri gerçek ve yaygındır:

- Garbage collector'ın "stop-the-world" duraklamaları (kitap birkaç dakikalık
  örneklerden bahseder).
- Sanal makinenin askıya alınıp başka bir sunucuya taşınması (live migration).
- Dizüstü bilgisayarın kapağının kapatılması.
- İşletim sisteminin başka bir thread'e ya da VM'e CPU vermesi.
- Senkron disk erişimi, bellek sayfalarının diske takas edilmesi (swap).
- `SIGSTOP` sinyali.

Duraklayan süreç devam ettiğinde **duraklamış olduğunu bilmez**; lease'in hâlâ
geçerli olduğunu sanarak yazmaya devam eder. Bu sorunun "daha dikkatli kod
yazarak" çözülemeyeceği, bir sonraki bölümdeki fencing token'larla
çözülebileceği gösterilir.

Gerçek zamanlı (hard real-time) sistemler bu duraklamaları garanti altına
alarak önler, ama bu çok pahalıdır ve uçak, roket gibi alanlara özgüdür.
Veri sistemlerinde pratik yaklaşımlar: GC duraklamalarını planlı bir kesinti
gibi ele almak (duraklama yaklaşırken düğüme istek göndermeyi durdurmak) ya
da kısa ömürlü nesneleri sık toplayıp uzun ömürlüleri birikmeden süreci
periyodik olarak yeniden başlatmak.

### 8.4 Bilgi, gerçek ve yalanlar: çoğunluk ve fencing token 🤔

Bir düğüm ağ üzerinden yalnızca mesajlarla bilgi edinir; diğer düğümlerin
durumunu **kesin olarak bilemez**. Bir düğümün yanıt vermemesi ölü olduğunu mu,
ağın koptuğunu mu, yoksa GC'de olduğunu mu gösteriyor?

#### Gerçeği çoğunluk belirler

Bir düğüm kendi durumuna bile tek başına güvenemez. Bir düğüm "ben hâlâ
leader'ım" diye düşünürken diğerleri onu ölü ilan edip yeni bir leader
seçmiş olabilir. Bu yüzden birçok dağıtık algoritma kararları **quorum**'la,
yani düğümlerin **çoğunluğunun** oyuyla verir. `N` düğümlü bir kümede çoğunluk
**⌊N/2⌋ + 1** düğümdür: 3 düğümde 2, 5 düğümde 3, 7 düğümde 4. İki farklı
çoğunluk her zaman en az bir düğümde kesiştiği için aynı anda birbiriyle
çelişen iki karar alınamaz. 5 düğümlü küme 2 düğümün kaybını tolere eder.

> Eski sürümlerde yer alan "çoğunluk = ⌈N/2⌉ + 1" formülü yanlıştır: 5 düğüm
> için 4 verir. Doğrusu ⌊N/2⌋ + 1'dir.

#### Fencing token

Bir dosyaya yalnızca bir istemcinin yazmasını sağlamak için bir kilit servisi
kullandığını düşün. İstemci 1 kilidi (lease'i) alır, sonra uzun bir GC
duraklamasına girer. Bu sırada lease süresi dolar, kilit istemci 2'ye
verilir. İstemci 1 uyandığında hâlâ kilidin kendisinde olduğunu sanır ve
yazar: veri bozulur.

Çözüm: kilit servisi kilidi her verişinde **monoton artan bir sayı**
(**fencing token**) verir. İstemci her yazma isteğine bu sayıyı ekler. Depolama
servisi şimdiye kadar gördüğü en yüksek token'ı hatırlar ve **daha düşük
token'lı yazmaları reddeder**.

```mermaid
sequenceDiagram
  participant C1 as İstemci 1
  participant L as Kilit servisi
  participant C2 as İstemci 2
  participant S as Depolama
  C1->>L: kilidi ver
  L-->>C1: OK, token = 33
  Note over C1: uzun GC duraklaması
  Note over L: lease süresi doldu
  C2->>L: kilidi ver
  L-->>C2: OK, token = 34
  C2->>S: yaz (token 34)
  S-->>C2: OK (en yüksek: 34)
  Note over C1: uyanır, hâlâ kilitli sanır
  C1->>S: yaz (token 33)
  S-->>C1: REDDEDİLDİ: 33 < 34
```

Önemli nokta: kontrolü **istemci değil, kaynağın kendisi** yapar. İstemcinin
iyi niyetine güvenilmez. ZooKeeper'ı kilit servisi olarak kullanıyorsan
işlem ID'si (`zxid`) veya znode sürümü (`cversion`) fencing token olarak
kullanılabilir; ikisi de monoton artar.

```ts
import type { Collection } from 'mongodb';

interface Doc { _id: string; body: string; fence: number }

// Depolama tarafında fencing: yazma yalnızca token şimdiye kadar
// görülenden büyük veya eşitse kabul edilir. Kontrol ve yazma tek bir
// atomik koşullu güncelleme içinde yapılır.
export async function fencedWrite(
  docs: Collection<Doc>,
  id: string,
  body: string,
  token: number,
): Promise<boolean> {
  const res = await docs.updateOne(
    { _id: id, fence: { $lte: token } },
    { $set: { body, fence: token } },
    { maxTimeMS: 2_000 },
  );
  return res.matchedCount === 1; // false: eski token, yazma reddedildi
}
```

(Belge henüz yoksa ilk yazma için ayrı bir `insertOne` gerekir; burada
gösterilmedi.)

### 8.5 Byzantine arızalar 🏴‍☠️

Fencing token'lar, düğümlerin **dürüst ama güvenilmez** olduğunu varsayar:
yavaş olabilirler, çökebilirler, ama yalan söylemezler. Bir düğümün kasıtlı
veya bozuk biçimde **yanlış** mesaj gönderebildiği (sahte bir fencing token
uydurmak gibi) duruma **Byzantine fault** denir. Byzantine arızalara dayanıklı
algoritmalar, `f` hatalı düğümü tolere etmek için en az **3f + 1** düğüm
gerektirir; yani düğümlerin üçte birinden azı hatalı olmalıdır.

Byzantine dayanıklılık şu alanlarda önemlidir: radyasyon nedeniyle bellek
bozulmalarının olabildiği uçak ve uzay sistemleri; katılımcıların birbirine
güvenmediği ve bazılarının hile yapabileceği sistemler. Kripto paralar bu
problemin bir türünü çözmeye çalışır; ama Bitcoin gibi sistemlerin
mekanizması (proof-of-work) klasik BFT algoritmalarından farklıdır.

Kendi kontrolündeki bir veri merkezinde ise Byzantine dayanıklılık
genellikle **gereksiz ve pahalı** kabul edilir; zaten bütün düğümler aynı
yazılımı çalıştırdığı için bir bug çoğu zaman hepsinde birden görülür ve
BFT algoritması yardım etmez. Bunun yerine daha ucuz önlemler alınır:
ağ paketlerinde checksum, kullanıcı girdisinin doğrulanması, birden fazla
NTP sunucusu kullanıp aykırı olanı dışlamak.

### 8.6 Sistem modelleri, safety ve liveness

Algoritmalar hakkında konuşabilmek için neyin olabileceğini resmîleştiren
**sistem modelleri** kullanılır.

**Zamanlama modelleri:**

- **Synchronous:** Ağ gecikmesi, süreç duraklaması ve saat sapmasının bir üst
  sınırı vardır. Gerçekçi değildir.
- **Partially synchronous:** Sistem çoğu zaman senkron gibi davranır, ama
  ara sıra sınırlar aşılır. **Pratik sistemler için en gerçekçi model budur.**
- **Asynchronous:** Hiçbir zamanlama varsayımı yoktur; saat bile yoktur. Çok
  kısıtlayıcıdır.

**Düğüm arıza modelleri:**

- **Crash-stop:** Düğüm çökerse bir daha geri gelmez.
- **Crash-recovery:** Düğüm çöker ve bir süre sonra geri gelebilir. Diskteki
  veri korunur, bellekteki kaybolur. **Pratikte en yaygın varsayım.**
- **Byzantine:** Düğüm her şeyi yapabilir.

**Doğruluk özellikleri iki türdür:**

- **Safety:** "Kötü bir şey asla olmaz." Örnek: aynı fencing token iki kez
  verilmez. İhlal edilirse ihlalin olduğu anı gösterebilirsin ve geri
  alınamaz.
- **Liveness:** "İyi bir şey sonunda olur." Örnek: bir istek sonunda cevap
  alır. Tanımında genellikle "sonunda" kelimesi geçer.

Dağıtık algoritmalarda yaygın beklenti şudur: safety özellikleri **her
durumda** korunmalı, ağın tamamı çökse bile. Liveness için ise uyarılar kabul
edilebilir: "düğümlerin çoğunluğu çalışıyor ve ağ sonunda düzeliyorsa istek
cevap alır."

---

## 9. 🤝 Tutarlılık ve Konsensus

Önceki bölümde neyin ters gidebileceğini gördük. Bu bölüm, bu sorunlara
rağmen işe yarayan **genel amaçlı soyutlamaları** ve garantileri anlatır.
Transaction'ların uygulamayı çökme ve eşzamanlılık sorunlarından koruması
gibi, **consensus** de uygulamayı dağıtık sistemin belirsizliklerinden
korumaya çalışır.

### 9.1 Linearizability

Eventual consistency garantisi zayıftır: "sonunda" bütün replikalar aynı
değere ulaşır, ama ne zaman olacağı belli değildir. Bir uçta
**linearizability** vardır (atomic consistency, strong consistency diye de
geçer): sistem, verinin **tek bir kopyası** varmış ve her işlem o kopyaya
atomik olarak uygulanıyormuş gibi davranır.

Daha kesin ifadeyle bir **güncellik (recency)** garantisidir: bir yazma
tamamlandıktan sonra başlayan **her** okuma o değeri (veya daha yenisini)
görmelidir. Ve bir okuma yeni değeri döndürdüyse, ondan sonra başlayan bütün
okumalar da yeni değeri döndürmelidir; değer bir kez "döndükten" sonra eskiye
geri dönülmez.

Kendi örneğimiz: bir maç skoru `x` register'ında tutuluyor. Yazma işlemi
`0 → 1` sürerken iki taraftar okuma yapıyor.

```mermaid
sequenceDiagram
  participant W as Yazıcı
  participant DB as Skor (x)
  participant A as Taraftar A
  participant B as Taraftar B
  Note over DB: x = 0
  W->>DB: write(x, 1) başladı
  A->>DB: read(x)
  DB-->>A: 1
  Note over A: A yeni değeri gördü ve<br/>B'ye "gol oldu" diye haber verdi
  B->>DB: read(x) (A'nın okuması bittikten sonra başladı)
  DB-->>B: 0
  Note over B: Linearizability ihlali:<br/>A 1 gördükten sonra başlayan<br/>okuma 0 döndüremez
  DB-->>W: write OK
```

Yazma sürerken (başlangıç ile onay arası) okumalar 0 da 1 de döndürebilir;
henüz tamamlanmamış bir yazmanın görünüp görünmediği belirsizdir. Ama
**birisi 1'i gördüyse**, ondan sonra başlayan bütün okumalar 1 görmelidir. B'nin
okuması 0 döndürdüğü için bu sistem linearizable değildir. Bu, asenkron bir
follower'dan okumanın tipik sonucudur.

#### Linearizability nerede gerekir?

- **Leader seçimi ve kilitler:** Bir kilidin kimde olduğu konusunda bütün
  düğümler hemfikir olmalıdır; yoksa split brain olur. ZooKeeper ve etcd bu
  yüzden linearizable işlemler sunar.
- **Benzersizlik kısıtları:** "Bu kullanıcı adı alınmış mı?" sorusunun tek
  bir güncel cevabı olmalıdır. Banka bakiyesinin eksiye düşmemesi, bir
  koltuğun iki kez satılmaması da aynı sınıftandır.
- **Kanallar arası zamanlama bağımlılıkları:** Bir kullanıcı resim yükler; web
  sunucusu dosyayı depolamaya yazar ve küçük resim üretmesi için kuyruğa bir
  mesaj koyar. Kuyruk depolamadan **hızlı** ise worker dosyayı istediğinde
  henüz göremeyebilir. İki farklı iletişim kanalı (depolama ve kuyruk)
  arasında bir yarış vardır.

#### Hangi replikasyon yöntemi linearizable olabilir?

| Yöntem | Linearizable mı? |
|---|---|
| Single-leader | **Potansiyel olarak.** Okumalar leader'dan ya da senkron güncel follower'lardan yapılırsa. Ama kendini leader sanan eski bir leader veya asenkron failover bunu bozabilir. |
| Consensus algoritmaları | **Evet.** Split brain ve eski replika sorunlarını önleyecek şekilde tasarlanmışlardır. Ayrıntıya dikkat: ZooKeeper'da yazmalar linearizable, ama varsayılan okumalar bağlı olunan sunucudan yapılır ve eski olabilir; güncel okuma için önce `sync()` çağrılır. etcd'nin varsayılan okumaları linearizable'dır. |
| Multi-leader | **Hayır.** Birden fazla düğüm eşzamanlı yazma kabul eder. |
| Leaderless (Dynamo-style) | **Muhtemelen hayır.** Saate dayalı LWW ve sloppy quorum bozar. Katı quorum bile ağ gecikmeleri yüzünden linearizable olmayabilir; senkron read repair ile mümkündür ama performans maliyeti yüksektir. |

#### Linearizability'nin bedeli: CAP

İki veri merkezi arasında ağ koptuğunu düşün. Linearizable olmak istiyorsan,
leader'a ulaşamayan veri merkezindeki replikalar istek **kabul edemez**;
eski veriyle cevap verirlerse linearizability bozulur. Ya hata dönersin
(**tutarlı ama kullanılamaz**), ya da cevap verirsin (**kullanılabilir ama
linearizable değil**).

**CAP teoremi** (Eric Brewer'ın 2000'deki varsayımı, 2002'de Gilbert ve Lynch
tarafından ispatlandı) genellikle "Consistency, Availability, Partition
tolerance: üçünden ikisini seç" diye anlatılır. Kitap bu sunumun yanıltıcı
olduğunu vurgular:

- **Network partition bir seçenek değildir, bir arıza türüdür.** Ağ bölünmesi
  olacaktır; olduğunda seçim **linearizability ile kullanılabilirlik**
  arasındadır. Daha doğru ifade: "partition olduğunda ya consistent ya da
  available ol".
- CAP'teki "consistency" yalnızca **linearizability**'dir; "availability" de
  bir partition sırasında **her** düğümün cevap vermesi gibi özel bir
  tanımdır. Gündelik anlamlarıyla karıştırılmamalıdır.
- Teorem yalnızca **tek bir** arıza türünü (partition) ele alır; düğüm
  çökmeleri, gecikmeler gibi diğerlerini kapsamaz. Bu yüzden kitap, CAP'in
  pratik sistem tasarımında sınırlı yarar sağladığını söyler.

Kleppmann bu yüzden veritabanlarını "CP" ya da "AP" diye etiketlemenin
yanıltıcı olduğunu ayrıca bir blog yazısında da tartışmıştır
([Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)).
Aynı veritabanı farklı yapılandırmalarda farklı garantiler verir. Örneğin
MongoDB'nin garantileri read concern ve write concern ayarlarına göre
değişir; Cassandra'nınki ise sorgu başına seçilen consistency level'a göre.

**Asıl bedel gecikmedir:** Linearizability yalnızca partition sırasında değil,
**her zaman** yavaştır. Kitap, Attiya ve Welch'in bir ispatını aktarır:
linearizable okuma ve yazmaların response time'ı en az ağ gecikmelerindeki
belirsizlikle orantılıdır. Hatta tek bir bilgisayardaki çok çekirdekli bir
CPU bile varsayılan olarak linearizable değildir: her çekirdeğin kendi
cache'i vardır ve bellek bariyeri kullanılmazsa bir çekirdeğin yazması
diğerine hemen görünmez. Bunun nedeni hata toleransı değil, **performanstır**.

Daniel Abadi'nin önerdiği **PACELC** bu dengeyi daha iyi ifade eder:
**P**artition varsa **A**vailability ile **C**onsistency arasında seçim yapılır;
**E**lse (partition yokken) **L**atency ile **C**onsistency arasında.

#### Linearizability ve serializability: sık karıştırılan iki kavram

| | Serializability | Linearizability |
|---|---|---|
| Ne hakkında | Transaction izolasyonu | Tek bir nesnenin (register) güncelliği |
| Kapsam | Birden fazla nesneye dokunan transaction'lar | Tek nesne üzerindeki okuma ve yazmalar |
| Gerçek zaman sırası | Şart değil: seri sıra, transaction'ların gerçek başlama sırasından farklı olabilir | Şart: tamamlanmış bir yazmadan sonra başlayan okuma onu görmeli |
| Önlediği | Write skew, lost update, phantom | Eski (stale) okuma |

İkisini birden sağlayan sisteme **strict serializability** (veya strong
one-copy serializability) denir. Gerçek seri çalıştırma veya 2PL tabanlı
serializability uygulamaları genellikle linearizable'dır. **SSI ise
linearizable değildir**, çünkü okumalar bir snapshot'tan yapılır ve
snapshot'tan sonraki yazmaları görmez. Spanner, TrueTime sayesinde dağıtık
ortamda strict serializability'ye karşılık gelen **external consistency**
sağlar.

Pratik sezgi: "kullanıcı adı benzersiz olmalı, kilit tek kişide olmalı" →
linearizability. "İki hesabın toplamı bozulmamalı" → serializability.

### 9.2 Sıralama ve nedensellik

Bu kitapta sıralama defalarca karşımıza çıktı: single-leader'da replication
log'un sırası, serializability'de transaction'ların sırası, saatlerde olayların
sırası. Sıralamanın bu kadar önemli olmasının nedeni **nedenselliği
(causality)** korumasıdır: soru cevaptan önce gelir; bir satır güncellenmeden
önce yaratılmış olmalıdır; bir snapshot bir yazmayı içeriyorsa, o yazmanın
nedensel olarak dayandığı yazmaları da içermelidir.

- **Total order (tam sıralama):** Her iki olay karşılaştırılabilir.
  Linearizable bir sistemde bütün işlemler tek bir zaman çizgisi üzerindedir.
- **Partial order (kısmi sıralama):** Bazı olaylar karşılaştırılamaz.
  Nedensellik kısmi bir sıralamadır: iki olay arasında nedensel bağ yoksa
  ikisi eşzamanlıdır.

Önemli bir sonuç: **linearizability nedenselliği içerir**, ama nedenselliği
korumak için linearizability gerekmez. **Causal consistency**, ağ gecikmeleri
yüzünden yavaşlamayan ve ağ bölünmelerinde kullanılabilir kalan en güçlü
tutarlılık modellerinden biridir. Birçok sistemin gerçekten ihtiyaç duyduğu
şey linearizability değil, causal consistency'dir.

### 9.3 Sıra numaraları ve Lamport zaman damgaları

Nedenselliği izlemek için bütün okuma ve yazma bağımlılıklarını tutmak
pahalıdır. Daha ucuz bir yol, olaylara **sıra numarası** vermektir.
Single-leader replikasyonda leader her işleme artan bir sayaç değeri verir.
Leader yoksa (multi-leader, leaderless, birden fazla partition) her düğüm kendi
sayacını tutabilir, ama farklı düğümlerin sayaçları birbiriyle
karşılaştırılamaz ve nedenselliği yansıtmaz.

**Lamport timestamp** (Leslie Lamport, 1978) bunu çözer. Her düğümün bir
sayacı ve benzersiz bir ID'si vardır; zaman damgası `(sayaç, düğüm ID)`
çiftidir. Kural: her düğüm ve istemci gördüğü **en büyük sayacı** takip eder
ve her istekte gönderir; daha büyük bir sayaç görürse kendi sayacını hemen o
değere çeker.

```ts
// Lamport saati: (counter, nodeId) çiftleri tam sıralama verir ve
// nedenselliği korur. Ama bir olayın "şu an" kesinleştiğini söylemez.
export class LamportClock {
  private counter = 0n;
  constructor(private readonly nodeId: string) {}

  tick(): [bigint, string] {
    this.counter += 1n;
    return [this.counter, this.nodeId];
  }

  observe(remote: bigint): void {
    if (remote > this.counter) this.counter = remote;
  }
}

export function compare(a: [bigint, string], b: [bigint, string]): number {
  if (a[0] !== b[0]) return a[0] < b[0] ? -1 : 1;
  return a[1] < b[1] ? -1 : a[1] > b[1] ? 1 : 0;
}
```

**Sınırı:** Lamport timestamp tam sıralamayı **sonradan**, tüm işlemler
toplandıktan sonra verir. Ama "bu kullanıcı adını şu an kapabilir miyim?" gibi
bir karara **o anda** varmak için yetmez: başka bir düğümün daha küçük zaman
damgasıyla aynı kullanıcı adını isteyip istemediğini bilmek için bütün
düğümlere sormak gerekir; bir düğüm erişilemezse sistem durur. İşlemlerin
tam sıralamasının **ne zaman kesinleştiğini** de bilmek gerekir. Bu fikir
**total order broadcast**'e götürür.

### 9.4 Total order broadcast

**Total order broadcast** (atomic broadcast), düğümler arasında mesaj
alışverişi için bir protokoldür ve iki safety özelliği garanti eder:

1. **Reliable delivery:** Bir mesaj bir düğüme teslim edildiyse bütün
   düğümlere teslim edilir; hiçbir mesaj kaybolmaz.
2. **Totally ordered delivery:** Mesajlar her düğüme **aynı sırayla** teslim
   edilir.

Bu tam olarak replikasyon için gereken şeydir: her mesaj bir yazmayı temsil
ederse ve her replika aynı yazmaları aynı sırayla uygularsa, replikalar
birbiriyle tutarlı kalır (**state machine replication**). Mesajlar teslim
edildiği anda sıra sabitlenir; sonradan araya mesaj eklenemez. Bu yüzden
total order broadcast bir **log** oluşturmak gibidir: her düğüm aynı log'u
aynı sırayla okur.

Total order broadcast ile linearizable bir depolama kurulabilir. Örneğin
benzersiz kullanıcı adı şöyle alınır:

```mermaid
sequenceDiagram
  participant A as Düğüm A
  participant LOG as Total order log
  participant B as Düğüm B
  A->>LOG: claim("ece")
  B->>LOG: claim("ece")
  Note over LOG: Log sırası: 1) A claim ece  2) B claim ece
  LOG-->>A: kendi mesajını oku: ilk claim benim → kazandım
  LOG-->>B: ilk claim A'nın → başarısız
```

Bu şekilde linearizable yazma elde edilir. Okumaların da linearizable
olması için okuma isteği de log'a eklenir ya da okuma öncesi log'un en son
konumuna kadar okunması beklenir (ZooKeeper'ın `sync()`'i, etcd'nin quorum
read'leri bu tür mekanizmalardır).

Kitabın bu bölümdeki en önemli sonucu, şu problemlerin **birbirine
eşdeğer** olduğudur; birini çözen bir algoritmayla diğerleri de çözülebilir:

```mermaid
flowchart LR
  TOB["Total order broadcast"] <--> CAS["Linearizable compare-and-set<br/>register"]
  CAS <--> CON["Consensus"]
  CON <--> TOB
  CON --> AC["Atomik commit"]
  CON --> LOCK["Kilit ve lease"]
  CON --> MEM["Üyelik ve<br/>leader seçimi"]
  CON --> UQ["Benzersizlik kısıtı"]
```

### 9.5 Dağıtık transaction'lar ve two-phase commit (2PC)

Bir transaction birden fazla düğüme yazıyorsa (farklı shard'lar, ya da bir
veritabanı ile bir mesaj kuyruğu), **atomik commit** sorunu ortaya çıkar:
bütün düğümler ya commit etmeli ya da hepsi abort etmeli. Her düğüme ayrı
ayrı commit göndermek yetmez; bazıları başarılı olup bazıları kısıt ihlali,
çökme ya da ağ kopması yüzünden başarısız olabilir. Commit edilmiş bir veri
ise geri alınamaz, çünkü başka transaction'lar onu görmüş olabilir.

**Two-phase commit (2PC)** bunun klasik algoritmasıdır. Bir **koordinatör**
(transaction manager) kullanır:

```mermaid
sequenceDiagram
  participant App as Uygulama
  participant C as Koordinatör
  participant P1 as Katılımcı 1 (DB shard)
  participant P2 as Katılımcı 2 (DB shard)
  App->>C: global transaction ID al
  App->>P1: yazmalar (txid ile)
  App->>P2: yazmalar (txid ile)
  App->>C: commit et
  Note over C,P2: Faz 1: prepare
  C->>P1: prepare?
  C->>P2: prepare?
  P1-->>C: evet (diske yazdım, söz veriyorum)
  P2-->>C: evet
  Note over C: Kararı kendi log'una yaz:<br/>COMMIT (commit point)
  Note over C,P2: Faz 2: commit
  C->>P1: commit
  C->>P2: commit
  P1-->>C: OK
  P2-->>C: OK
```

Neden işe yarar? İki **geri dönülmez söz** sayesinde:

1. Bir katılımcı "prepare: evet" dediğinde, transaction'ı **her koşulda**
   commit edebileceğini garanti eder (veriyi diske yazmış, kısıtları kontrol
   etmiş, kilitleri tutuyor). Artık kendi kararıyla abort edemez.
2. Koordinatör kararı kendi diskine yazdığında (**commit point**) karar
   kesinleşir. Bir katılımcıya commit mesajı ulaşmazsa koordinatör
   başarılı olana kadar **sonsuza kadar** tekrar dener.

#### Koordinatör çökerse

```mermaid
sequenceDiagram
  participant C as Koordinatör
  participant P1 as Katılımcı 1
  participant P2 as Katılımcı 2
  C->>P1: prepare?
  C->>P2: prepare?
  P1-->>C: evet
  P2-->>C: evet
  C->>P1: commit
  Note over C: Koordinatör çöktü<br/>(P2'ye commit gönderilmeden)
  Note over P2: "Evet" dedi, artık tek başına<br/>commit de abort da edemez.<br/>In-doubt: kilitler tutulmaya devam eder
  Note over C: Koordinatör geri gelir,<br/>log'undan kararı okur
  C->>P2: commit
```

"Evet" dedikten sonra katılımcı **in-doubt** (belirsiz) durumdadır. Kendi
kafasına göre abort ederse, diğer katılımcının commit etmiş olabileceği için
atomiklik bozulur. Bu yüzden koordinatörün geri gelmesini **beklemek
zorundadır** ve bu süre boyunca ilgili satırlardaki kilitleri tutar. Bu
satırlara erişmek isteyen diğer transaction'lar da bloklanır. Bu nedenle 2PC'ye
**blocking** atomik commit protokolü denir. Koordinatörün log'u kaybolursa
(**orphaned in-doubt transaction**), bir yöneticinin elle karar vermesi
gerekir.

#### Pratikte dağıtık transaction'lar

- **Veritabanının kendi içindeki** dağıtık transaction'lar (bir veritabanının
  shard'ları arasında): Bütün katılımcılar aynı yazılımı çalıştırdığı için
  optimize edilebilir ve oldukça iyi çalışabilir.
- **Heterojen dağıtık transaction'lar** (farklı teknolojiler arasında, örneğin
  bir veritabanı ve bir mesaj broker'ı): **XA** standardı (1991) bunu sağlar.
  Ama koordinatör genellikle uygulama sunucusunun içinde bir kütüphanedir;
  o sunucu tek bir arıza noktası olur, sistemin stateless olma avantajı
  kaybolur, in-doubt kilitler bütün sistemi kilitleyebilir. Kitap bu yüzden
  XA'nın operasyonel sorunlarını ayrıntılı tartışır ve bölüm 11–12'de log
  tabanlı alternatifleri önerir.

**Exactly-once mesaj işleme** buraya bağlanır: bir mesaj kuyruğundan alınan
mesajın işlenmesi ve veritabanına yazılması tek atomik transaction'da
yapılırsa, işleme hata durumunda bile yalnızca bir kez etkili olur. Ama bu,
etkilenen bütün sistemlerin aynı atomik commit protokolünü desteklemesini
gerektirir. Pratikte daha yaygın yol, **idempotent** işleme ile
at-least-once teslimi birleştirmektir (bölüm 11.5).

### 9.6 Fault-tolerant consensus

Consensus problemi gayriresmî olarak: birkaç düğümün bir değer üzerinde
**anlaşması**. Resmî olarak bir consensus algoritması şu özellikleri
sağlamalıdır:

- **Uniform agreement:** Hiçbir iki düğüm farklı bir karara varmaz.
- **Integrity:** Hiçbir düğüm iki kez karar vermez.
- **Validity:** Bir düğüm `v` değerine karar verdiyse, `v` bir düğüm
  tarafından önerilmiştir.
- **Termination:** Çökmeyen her düğüm sonunda bir karara varır.

İlk üçü safety, sonuncusu liveness özelliğidir. 2PC termination özelliğini
sağlamaz: koordinatör çökerse katılımcılar sonsuza kadar bekleyebilir. Gerçek
bir consensus algoritması ise düğümlerin **çoğunluğu** çalıştığı sürece karar
vermeye devam eder.

> **FLP sonucu:** Fischer, Lynch ve Paterson 1985'te, bir düğümün çökebildiği
> tam asenkron bir modelde her zaman sonlanan deterministik bir consensus
> algoritması olmadığını ispatladı. Pratikteki algoritmalar bu sonucu
> timeout'lar (partially synchronous model) veya rastgelelik kullanarak aşar.

#### Bilinen algoritmalar

- **Viewstamped Replication** (Oki ve Liskov, 1988).
- **Paxos** (Leslie Lamport; *The Part-Time Parliament* makalesi 1989'da
  yazıldı, 1998'de yayımlandı). Google'ın Chubby kilit servisi ve Spanner'ın
  replikasyonu Paxos kullanır.
- **Zab** (ZooKeeper Atomic Broadcast): ZooKeeper'ın protokolü.
- **Raft** (Diego Ongaro ve John Ousterhout, 2014): Anlaşılırlık hedefiyle
  tasarlandı. etcd, Consul, CockroachDB, TiKV ve Kafka'nın KRaft'ı Raft
  kullanır.

Bunların çoğu doğrudan "bir değer üzerinde anlaşma" yerine **total order
broadcast** uygular; yani bir dizi değer (log girdisi) üzerinde sırayla
anlaşırlar.

#### Epoch ve quorum: leader'ın da leader'ı yok

Bu algoritmalar bir leader kullanır, ama leader'ın benzersiz olduğunu garanti
etmezler. Bunun yerine her seçim bir **epoch numarası** (Raft'ta **term**,
Paxos'ta **ballot number**) artırır ve bu numara monoton artar. İki farklı
epoch'ta iki leader olabilir; **yüksek epoch'lu kazanır**.

Bir leader bir karar vermeden önce, kendisinden daha yüksek epoch'lu bir
leader olmadığından emin olmalıdır. Bunun için önerisini düğümlerin bir
quorum'una oylatır. İki oylama yapılır: biri leader'ı seçmek, diğeri
leader'ın önerisini onaylamak için. Kilit nokta, **iki quorum'un kesişmesidir**:
öneriyi onaylayan düğümlerden en az biri son leader seçimine katılmıştır ve
daha yüksek bir epoch görmüşse onaylamaz. Bu, 8.4'teki fencing token fikrinin
genelleştirilmiş halidir.

#### Raft'ın ana hatları

```mermaid
stateDiagram-v2
  [*] --> Follower
  Follower --> Candidate: heartbeat gelmedi<br/>(rastgele election timeout)
  Candidate --> Leader: çoğunluğun oyunu aldı
  Candidate --> Candidate: oylar bölündü,<br/>yeni term ile tekrar dene
  Candidate --> Follower: daha yüksek term'li<br/>leader veya aday gördü
  Leader --> Follower: daha yüksek term gördü
```

1. **Leader seçimi:** Her düğüm follower olarak başlar. Belirli süre (her
   düğümde rastgele seçilen bir election timeout) leader'dan heartbeat
   gelmezse term'i bir artırıp aday olur ve diğerlerinden oy ister. Her düğüm
   bir term'de en fazla bir adaya oy verir, ve yalnızca log'u en az kendisininki
   kadar güncel olan adaya. Çoğunluğun (⌊N/2⌋ + 1) oyunu alan leader olur.
   Rastgele timeout'lar oyların bölünmesini nadir kılar.
2. **Log replikasyonu:** İstemci yazmaları leader'a gider. Leader girdiyi
   kendi log'una ekler ve follower'lara gönderir. Girdi **çoğunluğun**
   log'una yazıldığında commit edilmiş sayılır; leader onu state machine'e
   uygular ve istemciye cevap verir.

```mermaid
flowchart LR
  subgraph CL["5 düğümlü Raft kümesi, term 7"]
    direction TB
    L["Leader: [1 2 3 4 5]"]
    F1["Follower 1: [1 2 3 4 5]"]
    F2["Follower 2: [1 2 3 4 5]"]
    F3["Follower 3: [1 2 3 4]"]
    F4["Follower 4: [1 2 3] (yavaş)"]
  end
  L --> R["Girdi 5: leader + F1 + F2 = 3/5<br/>çoğunluk tamam → commit"]
```

Leader çökerse, commit edilmiş her girdi en az bir çoğunluktadır; yeni leader
da bir çoğunluğun oyunu almak zorunda olduğundan ve oy veren düğümler daha eski
log'lu adaya oy vermediğinden, yeni leader commit edilmiş bütün girdileri
taşır.

#### Consensus'un bedeli

- Her karar için bir çoğunluğa oylama: senkron replikasyon maliyeti.
- Düğüm sayısının sabit olması beklenir; üyelik değişikliği ayrı ve dikkatli
  bir protokol gerektirir.
- Leader'ın ölüp ölmediğine **timeout** ile karar verilir. Ağ gecikmesi
  dalgalı olan ortamlarda (coğrafi dağıtık sistemler) gereksiz leader
  seçimleri olur; seçim sırasında sistem yazma kabul etmez.
- Kitap, Raft'ın bazı uç ağ arızalarında (belirli bir bağlantı sürekli
  güvenilmezken) leader'ın iki düğüm arasında sürekli gidip geldiği
  durumlardan bahseder.

### 9.7 Koordinasyon servisleri: ZooKeeper ve etcd

Uygulama geliştiricisi consensus algoritmasını doğrudan nadiren kullanır.
Bunun yerine ZooKeeper veya etcd gibi bir **koordinasyon servisine**
dayanır. Bunlar küçük, tamamen belleğe sığan bir key-value deposu gibi
görünür, ama içlerinde fault-tolerant total order broadcast vardır.
Sundukları özellikler:

- **Linearizable atomik işlemler:** Compare-and-set ile kilit almak.
- **İşlemlerin tam sıralaması:** Her işleme monoton artan bir ID (ZooKeeper'da
  `zxid`, etcd'de revision); fencing token olarak kullanılabilir.
- **Arıza tespiti:** İstemciler uzun ömürlü bir oturum tutar ve heartbeat
  gönderir; oturum düşünce o oturumun **ephemeral** kilitleri otomatik
  silinir (etcd'de lease).
- **Değişiklik bildirimleri:** Bir istemci, başka bir istemcinin aldığı kilidi
  veya bir değeri izleyebilir (watch).

Kullanım alanları:

- **Leader seçimi ve iş dağıtımı:** Bir veritabanının veya bir iş
  planlayıcısının birden fazla örneğinden hangisinin leader olacağı.
- **Partition atama:** Hangi partition'ın hangi düğümde olduğu (bölüm 6.5).
- **Service discovery ve üyelik:** Hangi düğümlerin canlı olduğu.

Bu servisler **yavaş değişen** meta veri için tasarlanmıştır: dakikalar
veya saatler içinde değişen yapılandırma, saniyede binlerce kez değişen
uygulama verisi değil. Kubernetes bütün küme durumunu etcd'de saklar.

**Kitaptan sonraki önemli bir değişiklik:** Kafka, partition meta verisi ve
controller seçimi için yıllarca ZooKeeper kullandı. Kafka'nın kendi Raft
uygulaması olan **KRaft** zamanla olgunlaştı ve **Kafka 4.0 (Mart 2025)**
ZooKeeper desteği tamamen kaldırılmış ilk büyük sürüm oldu. Yani "harici
koordinasyon servisi" fikri, bazı sistemlerde consensus'un ürünün içine
gömülmesine doğru evriliyor.

---

# BÖLÜM III — Türetilmiş Veri

---

Gerçek uygulamalar tek bir veritabanıyla yetinmez: birincil veritabanı,
cache, arama index'i, analitik warehouse, ML feature deposu. Kitabın üçüncü
kısmı bu sistemleri iki gruba ayırır:

- **System of record (doğruluk kaynağı):** Verinin otoriter hali. Yeni veri
  önce buraya yazılır; iki sistem çelişirse bu kazanır. Genellikle normalize
  edilmiştir.
- **Derived data (türetilmiş veri):** Başka bir sistemdeki veriden bir dönüşüm
  ile üretilen veri: cache, index, materialized view, öneri modeli.
  Kaybedilirse kaynaktan **yeniden üretilebilir**. Genellikle denormalize
  edilmiştir ve okuma performansı için vardır.

Bu ayrım bir veritabanının özelliği değil, **uygulamadaki rolüdür**. Aynı
PostgreSQL bir sistemde doğruluk kaynağı, başka bir sistemde türetilmiş bir
görünüm olabilir. Türetilmiş veriyi üretmenin iki yolu var: biriken veriyi
toplu olarak işlemek (**batch**) ve geldiği anda işlemek (**stream**).

```mermaid
flowchart LR
  subgraph B["Batch"]
    direction TB
    b1["Sınırlı (bounded) girdi:<br/>dünün log dosyaları"] --> b2["İş çalışır<br/>(dakikalar–saatler)"] --> b3["Çıktı: yeni index,<br/>rapor, model"]
  end
  subgraph S["Stream"]
    direction TB
    s1["Sınırsız (unbounded) girdi:<br/>sürekli gelen olaylar"] --> s2["Sürekli çalışan işlemci<br/>(milisaniyeler–saniyeler)"] --> s3["Çıktı: sürekli güncellenen<br/>görünüm, alarm"]
  end
```

Kitap sistemleri üç türe ayırır: **servisler** (online; istek gelir, hızlı
cevap verilir; ölçüt response time), **batch işler** (offline; büyük girdiyi
işler; ölçüt throughput) ve **stream işler** (near-real-time; ikisinin
arasında).

---

## 10. ⚙️ Batch Processing

### 10.1 Unix felsefesi

Kitap batch işlemeyi Unix araçlarıyla açar, çünkü MapReduce'un fikirleri
neredeyse doğrudan buradan gelir. Bir web sunucusu log'unda en çok istenen beş
sayfayı bulmak için:

```bash
# Her satırın 7. alanı istenen URL olsun (tipik access log biçimi).
awk '{print $7}' access.log |
  sort |
  uniq -c |
  sort -rn |
  head -n 5
```

Bu pipeline birkaç gigabaytlık bir log'u birkaç saniyede işleyebilir. Dikkat
çekici nokta: `sort` belleğe sığmayan veriyi otomatik olarak diske döker ve
parçaları birleştirir (bölüm 3'teki SSTable merge'ü ile aynı fikir). Kitabın
vurguladığı Unix ilkeleri:

- Her program **tek bir işi iyi yapar**.
- Her programın çıktısı, henüz bilinmeyen başka bir programın **girdisi**
  olabilir. Ortak arayüz: satırlardan oluşan metin dosyası.
- Girdi değiştirilmez (immutable); aynı komutu tekrar tekrar çalıştırıp
  sonuçla oynayabilirsin.
- Pipeline'ın ortasındaki çıktıyı `less` ile incelemek kolaydır.

Sınırı: Unix araçları **tek bir makinede** çalışır.

### 10.2 MapReduce ve dağıtık dosya sistemleri 🗺️

Google'ın 2004 tarihli MapReduce makalesi (Jeffrey Dean ve Sanjay Ghemawat,
OSDI) bu fikri binlerce makineye taşıdı; Hadoop açık kaynak uygulamasıdır.
Girdi ve çıktılar Unix'teki dosyalar yerine **dağıtık bir dosya sisteminde**
durur (Google'da GFS, Hadoop'ta **HDFS**). HDFS dosyaları bloklara böler, her
bloğu birden fazla makinede çoğaltır (replikasyon veya erasure coding).

Bir MapReduce işi iki kullanıcı fonksiyonundan oluşur:

1. **Mapper:** Her girdi kaydı için çağrılır, sıfır veya daha fazla
   `(anahtar, değer)` çifti üretir. Kayıtlar arasında durum tutmaz.
2. **Reducer:** Aynı anahtara sahip bütün değerleri bir arada alır ve çıktı
   üretir.

Arada çerçevenin kendisi bir **shuffle** yapar: mapper çıktılarını anahtara
göre partition'lar, sıralar ve her anahtarın değerlerini aynı reducer'a
taşır.

```mermaid
flowchart LR
  subgraph IN["HDFS girdi blokları"]
    i1["blok 1"]
    i2["blok 2"]
    i3["blok 3"]
  end
  subgraph MAP["Map görevleri<br/>(verinin bulunduğu makinede)"]
    m1["map"]
    m2["map"]
    m3["map"]
  end
  subgraph RED["Reduce görevleri"]
    r1["reduce: anahtar a–m"]
    r2["reduce: anahtar n–z"]
  end
  i1 --> m1
  i2 --> m2
  i3 --> m3
  m1 -- "shuffle:<br/>anahtara göre<br/>partition + sort" --> r1
  m1 --> r2
  m2 --> r1
  m2 --> r2
  m3 --> r1
  m3 --> r2
  r1 --> o1["HDFS çıktı"]
  r2 --> o2["HDFS çıktı"]
```

Aşağıdaki kod aynı modeli tek süreçte, kelime sayımı üzerinde gösteriyor.
Gerçek çerçevede map ve reduce görevleri farklı makinelerde çalışır ve
shuffle ağ üzerinden yapılır.

```ts
type KV<K, V> = readonly [K, V];

function mapReduce<I, K, V, O>(
  input: Iterable<I>,
  mapper: (rec: I) => Iterable<KV<K, V>>,
  reducer: (key: K, values: V[]) => O,
): O[] {
  const groups = new Map<K, V[]>(); // shuffle: anahtara göre grupla
  for (const rec of input) {
    for (const [k, v] of mapper(rec)) {
      const bucket = groups.get(k);
      if (bucket) bucket.push(v);
      else groups.set(k, [v]);
    }
  }
  return [...groups].map(([k, vs]) => reducer(k, vs));
}

const pages = ['kedi halıda uyudu', 'kedi balık yedi'];
const counts = mapReduce(
  pages,
  function* (text) {
    for (const w of text.split(/\s+/)) yield [w, 1] as const;
  },
  (word, ones) => [word, ones.length] as const,
);
// [['kedi', 2], ['halıda', 1], ['uyudu', 1], ['balık', 1], ['yedi', 1]]
```

Önemli özellikler:

- **Veriyi işleme değil, işlemeyi veriye taşı:** Planlayıcı map görevini,
  girdi bloğunun bir kopyasının bulunduğu makinede çalıştırmaya çalışır.
- **Hata toleransı:** Bir görev başarısız olursa yalnızca o görev başka bir
  makinede yeniden çalıştırılır. Girdiler değişmez ve başarısız görevlerin
  çıktısı atılır, bu yüzden tekrar çalıştırmak güvenlidir.
- **İş akışları:** Gerçek analizler genellikle birbirine bağlı onlarca
  MapReduce işinden oluşur; bir işin çıktı dizini bir sonrakinin girdisidir.
  Airflow gibi iş planlayıcıları bu bağımlılıkları yönetir.

### 10.3 Batch işlerde join

Batch işlemede join'in amacı tek bir kaydı bulmak değil, **bütün** kayıtlar
için ilişkili kaydı bulmaktır. Bu yüzden index yerine tam tarama yapılır.
Örnek: kullanıcı aktivite olayları (her tıklama) ile kullanıcı profillerini
birleştirip "hangi yaş grubu hangi sayfaları ziyaret ediyor?" sorusunu
cevaplamak. Her olay için profil veritabanına ağ üzerinden sorgu atmak hem
yavaş olur hem de veritabanını boğar; ayrıca veritabanı iş sürerken
değişebileceği için sonuç deterministik olmaz. Bu yüzden profil verisinin bir
kopyası alınır ve join batch sistemin içinde yapılır.

- **Sort-merge join (reduce tarafında):** Her iki veri kümesindeki mapper'lar
  kullanıcı ID'sini anahtar olarak üretir. Shuffle aynı kullanıcıya ait profil
  ve aktiviteleri aynı reducer'a, sıralı olarak getirir. Reducer önce profili
  görecek şekilde düzenlenebilir (**secondary sort**), sonra aktiviteleri tek
  tek işler. Girdiler hakkında hiçbir varsayım gerektirmez; ama sıralama ve
  ağ trafiği pahalıdır.
- **Skew'e dikkat:** Bir anahtarın (ünlü bir kullanıcı) çok fazla kaydı varsa
  tek bir reducer çok yüklenir ve bütün iş onu bekler. Çözüm olarak sıcak
  anahtarlar önceden tespit edilip kayıtları birden fazla reducer'a dağıtılır.
- **Broadcast hash join (map tarafında):** Veri kümelerinden biri belleğe
  sığacak kadar küçükse, her mapper onu tamamen belleğe yükler ve büyük veri
  kümesini tararken hash tablosundan arar. Shuffle gerekmez.
- **Partitioned hash join (map tarafında):** İki veri kümesi de **aynı
  anahtarla ve aynı sayıda partition'a** bölünmüşse, her mapper yalnızca
  eşleşen partition çiftini birleştirir. Ön koşulu sağlandığında en verimli
  yöntemdir.

### 10.4 Batch işlerin çıktısı

Batch işlerin çıktısı genellikle bir rapor değil, başka bir sistemdir:

- **Arama index'leri:** Google MapReduce'u başlangıçta web arama index'ini
  oluşturmak için kullandı. Index değişmez dosyalar halinde üretilir;
  yenilemek gerektiğinde iş baştan çalıştırılıp dosyalar atomik olarak
  değiştirilir.
- **Key-value deposu:** ML sınıflandırıcıları, öneri sistemleri. İş içinden
  üretim veritabanına kayıt kayıt yazmak yerine, batch iş içinde yeni bir
  veritabanı dosyası üretilir ve okuma servislerine yüklenir. Böylece hem
  üretim veritabanı yük altında kalmaz hem de iş başarısız olursa yarım
  yazılmış veri kalmaz.

Bu yaklaşımın felsefesi **değişmez girdi, değiştirilebilir çıktı**dır.
Hatalı bir kod dağıtıp yanlış çıktı üretirsen, kodu geri alıp işi yeniden
çalıştırman yeter. Üretim veritabanına doğrudan yazan kodda bu kadar kolay
geri dönüş olmaz. Kitap bu özelliği **human fault tolerance** olarak
tanımlar.

### 10.5 MapReduce'un ötesi: dataflow motorları

MapReduce her işin ara çıktısını dağıtık dosya sistemine yazar
(**materialization**). Bu, çok aşamalı iş akışlarında gereksiz disk ve ağ
maliyeti yaratır; ayrıca bir aşama, önceki aşamanın **tamamı** bitmeden
başlayamaz. **Spark**, **Flink** ve **Tez** gibi dataflow motorları bütün iş
akışını tek bir iş olarak, operatörlerden oluşan bir **DAG** (directed acyclic
graph) şeklinde ele alır:

- Ara sonuçlar mümkünse bellekte veya yerel diskte tutulur, dağıtık dosya
  sistemine yazılmaz.
- Sıralama yalnızca gerçekten gerektiğinde yapılır.
- Bir operatör, girdisinin tamamını beklemeden çıktısı hazır olan parçaları
  bir sonraki operatöre aktarabilir (pipelining).
- Planlayıcı, verinin nereye gideceğini bütün DAG'ı bilerek optimize eder.

**Hata toleransı nasıl sağlanır?** Ara durum diske yazılmadığı için bir makine
kaybolursa o veriyi yeniden **hesaplamak** gerekir. Spark bunun için her veri
parçasının hangi girdiden hangi operatörlerle türetildiğini (lineage, RDD)
izler; Flink ise operatör durumunun periyodik **checkpoint**'lerini alır. Bu
yüzden operatörlerin **deterministik** olması önemlidir: aynı girdiden aynı
çıktıyı üretmezse, yeniden hesaplanan parça daha önce kullanılan parçayla
çelişebilir.

**Graf işleme:** PageRank gibi algoritmalar grafı birçok kez tekrar tekrar
dolaşır. Bunun için **Pregel** modeli (bulk synchronous parallel) geliştirildi:
her tur bir düğümden komşularına mesaj gönderir; Spark GraphX ve Flink Gelly
bu modeli uygular.

**Yüksek seviyeli API'ler:** Hive, Pig, Spark SQL ve Flink'in Table API'si
gibi araçlar, el ile mapper ve reducer yazmak yerine **bildirimsel** sorgular
yazmayı sağlar. Bildirimsel olduğu için sorgu optimizer'ı join yöntemini
(sort-merge mı broadcast mi) kendisi seçebilir. Bu, batch sistemlerini MPP
veritabanlarına yaklaştırır.

---

## 11. 🌊 Stream Processing

Batch işleme girdinin **sınırlı** (bounded) olduğunu varsayar: dünün log'ları
biter. Gerçekte veri sürekli gelir. Günlük batch işler, değişikliklerin
sonuca ancak bir gün sonra yansıması demektir. Stream processing bu süreyi
saniyelere indirir: olayı geldiği anda işler.

Bir **olay (event)** küçük, değişmez ve kendi kendine yeten bir kayıttır: "şu
zamanda şu oldu". Bir olay bir kez **producer** tarafından üretilir ve
birden fazla **consumer** tarafından işlenebilir. İlişkili olaylar bir
**topic** veya stream altında gruplanır.

### 11.1 Mesajlaşma sistemleri 📨

Producer'ları consumer'lara bağlayan sistemler iki soruyla ayrışır:

1. **Producer consumer'dan hızlı mesaj üretirse ne olur?** Mesajları düşürmek,
   kuyrukta biriktirmek veya producer'ı yavaşlatmak (**backpressure**, akış
   kontrolü). Biriktiriliyorsa kuyruk belleğe sığmadığında ne olacağı da
   önemli.
2. **Bir düğüm çökerse mesajlar kaybolur mu?** Kalıcılık için diske yazma
   ve replikasyon gerekir, bunun da maliyeti var.

#### Message broker'lar (AMQP/JMS tarzı)

RabbitMQ, ActiveMQ, Amazon SQS ve Google Cloud Pub/Sub gibi sistemler
mesajları geçici olarak tutar: consumer mesajı işleyip **onayladığında
(ack)** broker mesajı siler. İki dağıtım deseni var:

- **Load balancing:** Her mesaj consumer'lardan **yalnızca birine** gider.
  İşi paralelleştirmek için.
- **Fan-out:** Her mesaj **bütün** consumer'lara gider.

Consumer mesajı işlerken çökerse ack gelmez; broker mesajı başka bir
consumer'a yeniden verir. Bunun iki sonucu var: mesaj **en az bir kez**
işlenir (aynı mesaj iki kez gelebilir), ve load balancing ile birleşince
mesajların **sırası bozulabilir**.

#### Log tabanlı broker'lar (Kafka tarzı)

Broker'lar mesajları işledikten sonra sildiği için "dün işlenmiş mesajları
yeni bir consumer ile tekrar işle" mümkün değildir. **Log tabanlı broker**'lar
bölüm 3'teki append-only log fikrini mesajlaşmaya uygular. Apache Kafka (ilk
olarak LinkedIn'de geliştirildi), Amazon Kinesis Data Streams ve
Twitter'ın DistributedLog'u bu yaklaşımı kullanır.

- Producer mesajı log'un sonuna ekler.
- Consumer log'u sırayla okur ve **nerede kaldığını (offset)** kaydeder.
- Ölçeklemek için log **partition**'lara bölünür; her partition ayrı bir
  log'dur ve farklı makinelerde durabilir. Bir topic birden fazla partition'dan
  oluşur.
- Sıralama **yalnızca bir partition içinde** garanti edilir.

```mermaid
flowchart LR
  P["Producer<br/>partition = hash(key)"] --> T
  subgraph T["Topic: orders"]
    direction TB
    p0["Partition 0: 0 1 2 3 4 5 ..."]
    p1["Partition 1: 0 1 2 3 ..."]
    p2["Partition 2: 0 1 2 3 4 ..."]
  end
  subgraph G1["Consumer group: fatura"]
    c1["Consumer A ← P0, P1"]
    c2["Consumer B ← P2"]
  end
  subgraph G2["Consumer group: analitik"]
    c3["Consumer C ← P0, P1, P2<br/>(kendi offset'leri)"]
  end
  T --> G1
  T --> G2
```

Kafka'nın davranışı hakkında doğru bilinmesi gerekenler:

- **Partition seçimi:** Anahtarlı mesajlarda varsayılan partitioner,
  anahtarın murmur2 hash'ini partition sayısına göre alır; aynı anahtarlı
  mesajlar aynı partition'a gider ve **sırası korunur**. Anahtarsız mesajlar
  partition'lara "sticky" biçimde dağıtılır. Bu yüzden aynı varlığa (sipariş,
  kullanıcı) ait olayları **varlık ID'siyle anahtarlamak** gerekir. Partition
  sayısını sonradan artırmak anahtar-partition eşlemesini değiştirir.
- **Paralellik:** Bir consumer group içinde her partition aynı anda **yalnızca
  bir consumer**'a atanır. Partition sayısından fazla consumer boşta kalır.
- **Saklama:** Mesajlar okunduktan sonra silinmez; topic'in **retention**
  ayarına göre (süre veya boyut) tutulur, ya da **log compaction** ile her
  anahtarın yalnızca son değeri saklanır. "Sonsuza kadar sakla" bir seçenektir
  ama varsayılan değildir.
- **Replay:** Consumer offset'ini geri alarak geçmiş mesajları tekrar
  işleyebilir. Bu, batch işlemedeki "girdiyi değiştirmeden işi yeniden
  çalıştır" özelliğinin stream karşılığıdır.
- **Teslim garantisi kendiliğinden gelmez:** Offset'i **işlemden sonra**
  commit edersen çökmede mesaj tekrar işlenir (**at-least-once**). Offset'i
  **işlemden önce** commit edersen çökmede mesaj kaybolur (**at-most-once**).
  Otomatik offset commit'i ise ikisi arasında belirsiz bir davranış verir.
- **Head-of-line blocking:** Bir partition'daki tek bir yavaş mesaj, o
  partition'daki arkasındaki bütün mesajları bekletir.

| | Klasik broker (RabbitMQ, SQS) | Log tabanlı (Kafka, Kinesis) |
|---|---|---|
| İşlenen mesaj | Silinir | Retention süresince kalır |
| Paralellik birimi | Mesaj (her mesaj boştaki herhangi bir consumer'a) | Partition |
| Sıralama | Load balancing ile bozulabilir | Partition içinde korunur |
| Replay | Yok | Var (offset'i geri al) |
| Uygun olduğu yer | Her mesajın işlenmesi pahalı, sıra önemsiz işler | Yüksek throughput, sıranın önemli olduğu olay akışları |

### 11.2 Veritabanları ve stream'ler: CDC

Bir veritabanının replication log'u da bir olay akışıdır. Bu fikir çok
güçlüdür, çünkü bölüm III'ün başındaki sorunu çözer: **birden fazla sistemi
birbiriyle nasıl tutarlı tutacağız?**

#### Dual write tuzağı

En sezgisel yol, uygulama kodundan iki sisteme de yazmaktır: önce
veritabanına, sonra arama index'ine. Bu yaklaşımın iki ciddi sorunu var:

```mermaid
sequenceDiagram
  participant A as İstek A
  participant B as İstek B
  participant DB as Veritabanı
  participant S as Arama index'i
  A->>DB: x = 1
  B->>DB: x = 2
  B->>S: x = 2
  A->>S: x = 1
  Note over DB,S: DB'de x = 2, index'te x = 1<br/>Sessizce ve kalıcı olarak tutarsız
```

1. **Yarış durumu:** İki eşzamanlı yazma iki sisteme farklı sırayla ulaşabilir.
   Hiçbir hata raporlanmaz.
2. **Kısmi başarısızlık:** Biri başarılı, diğeri başarısız olabilir. Bunu
   çözmek atomik commit (2PC) gerektirir.

#### Change data capture

**CDC**, veritabanına yazılan bütün değişiklikleri gözlemleyip başka
sistemlere aktarılabilecek bir **akış** olarak sunmaktır. Veritabanı leader,
diğer sistemler follower olur; değişiklikler tek bir sırayla aktığı için
yarış durumu ortadan kalkar.

```mermaid
flowchart LR
  APP["Uygulama"] -->|"yalnızca buraya yazar"| DB[("PostgreSQL<br/>system of record")]
  DB -->|"WAL / logical decoding"| CDC["CDC bağlayıcısı<br/>(ör. Debezium)"]
  CDC --> K["Kafka topic<br/>anahtar = satır ID"]
  K --> ES[("Arama index'i")]
  K --> RC[("Cache invalidation")]
  K --> DW[("Data warehouse")]
```

Uygulama araçları: **Debezium** (MySQL binlog, PostgreSQL logical decoding,
MongoDB change streams, SQL Server, Oracle için bağlayıcılar), MySQL için
**Maxwell**. PostgreSQL'in yerleşik `pgoutput` eklentisi logical decoding
çıktısını üretir; Debezium gibi araçlar bunu kullanabilir. MongoDB'nin
**change streams** özelliği de bir CDC arayüzüdür.

Pratikte dikkat edilmesi gerekenler:

- **İlk snapshot:** CDC yalnızca başladığı andan sonraki değişiklikleri
  yakalar. Yeni bir index'i doldurmak için önce tutarlı bir snapshot alınır;
  snapshot'ın log'daki konumu bilinir ve oradan sonraki değişiklikler
  uygulanır (bölüm 5.1'deki yeni follower ekleme ile aynı fikir).
- **Log compaction:** Kafka'nın log compaction'ı her anahtarın yalnızca son
  değerini tutar; silinen kayıt için **tombstone** (değeri null olan mesaj)
  yazılır. Böylece topic'in boyutu toplam değişiklik sayısıyla değil,
  veritabanının mevcut boyutuyla orantılı kalır ve yeni bir consumer
  topic'i baştan okuyarak veritabanının tam kopyasını oluşturabilir.
- CDC genellikle **asenkron**dur: türetilmiş sistemler biraz geride kalır
  (replication lag sorunlarının hepsi burada da geçerlidir).

Benzer bir desen olan **transactional outbox**'ta uygulama, iş verisiyle
birlikte aynı veritabanı transaction'ı içinde bir `outbox` tablosuna olay
yazar; CDC bu tabloyu okuyup broker'a aktarır. Böylece "veritabanına yazıldı
ama olay yayınlanmadı" durumu oluşmaz ve olayın biçimi iç tablo yapısından
bağımsız tutulabilir.

### 11.3 Event sourcing

**Event sourcing** CDC'ye benzer ama farklı bir soyutlama düzeyinde çalışır:

- **CDC'de** uygulama veritabanını olağan şekilde (değiştirilebilir satırlar)
  kullanır; değişiklik log'u veritabanından **düşük seviyede** çıkarılır
  ("şu satırın şu sütunu değişti").
- **Event sourcing'de** uygulamanın kendisi, kullanıcının yaptığı şeyleri
  **değişmez olaylar** olarak kaydeder ("sepete ürün eklendi", "sipariş iptal
  edildi"). Olay deposu yalnızca sona ekleme kabul eder; güncelleme ve silme
  yoktur. Olaylar uygulama düzeyinde anlam taşır.

```text
olaylar (yalnızca eklenir)             türetilmiş durum
---------------------------------      ----------------------------
1  SepetOlusturuldu {sepet: 77}        sepet 77: []
2  UrunEklendi {sku: "A", adet: 2}     sepet 77: [A×2]
3  UrunEklendi {sku: "B", adet: 1}     sepet 77: [A×2, B×1]
4  UrunCikarildi {sku: "A", adet: 1}   sepet 77: [A×1, B×1]
```

Mevcut durum, olayları baştan sona uygulayarak (**fold**) türetilir.
Performans için periyodik **snapshot**'lar alınır; ama snapshot yalnızca bir
optimizasyondur, doğruluk kaynağı olayların kendisidir.

Faydaları:

- **Denetim izi ve hata ayıklama:** Bir sepetin neden şu halde olduğu,
  olaylara bakarak anlaşılır. Yanlış kod yüzünden bozulan durum, kod
  düzeltildikten sonra olaylar yeniden oynatılarak düzeltilir.
- **Niyet korunur:** "Ürün sepetten çıkarıldı" olayı analitik açıdan
  değerlidir; ürün satın alınmadı ama ilgi gördü. Mevcut durumu tutan bir
  tabloda bu bilgi kaybolur.
- **Komut ve olay ayrımı:** Kullanıcının isteği önce bir **komut**tur ve
  reddedilebilir (stok yok). Doğrulama geçtikten sonra kaydedilen şey bir
  **olaydır**; olay bir **olgudur** ve artık değiştirilemez. Sonradan iptal
  ayrı bir olayla ifade edilir.

**CQRS** (Command Query Responsibility Segregation) burada doğal olarak ortaya
çıkar: yazma tarafı olayları kaydeder, okuma tarafı her biri farklı bir
sorgu desenine göre optimize edilmiş bir veya daha fazla **read model**
(materialized view) tutar. Örneğin aynı sipariş olaylarından bir tane
"müşterinin sipariş geçmişi" görünümü, bir tane de "günlük satış raporu"
görünümü türetilir. Bedeli, okuma modellerinin yazma tarafının biraz
gerisinde kalmasıdır (read-your-writes sorunları).

#### Değişmezliğin sınırları

Her şeyi sonsuza kadar saklamak her zaman mümkün değildir. Güncelleme ve
silme oranı yüksek veride olay geçmişi çok büyür. Daha önemlisi, **yasal
silme** zorunlulukları vardır: GDPR ve KVKK kişisel verinin silinmesini
gerektirebilir. "Silindi" diye yeni bir olay eklemek, eski olaylardaki verinin
hâlâ orada olduğu gerçeğini değiştirmez. Seçenekler: geçmişi gerçekten
yeniden yazmak (Datomic bunu **excision**, Fossil **shunning** olarak
adlandırır); ya da kişisel veriyi kullanıcı başına bir anahtarla şifreleyip
silme talebinde **anahtarı silmek** (**crypto-shredding**). Verinin yedeklerde
ve türetilmiş sistemlerde de kopyaları olduğunu unutmamak gerekir.

### 11.4 Stream'leri işlemek

Bir stream ile üç şey yapılabilir: olayları bir depolama sistemine yazmak
(veritabanı, cache, index), kullanıcıya iletmek (bildirim, dashboard) veya
bir ya da daha fazla stream'i işleyip yeni stream'ler üretmek. Sonuncusuna
**stream processing** denir. Tipik kullanımlar:

- **Complex event processing (CEP):** Belirli olay desenlerini aramak
  (dolandırıcılık: aynı kart beş dakika içinde üç farklı ülkede).
- **Stream analitiği:** Kayan pencerelerde ölçümler (son 5 dakikadaki istek
  oranı, p99 gecikme).
- **Materialized view'ları güncel tutmak:** Cache, arama index'i.
- **Stream üzerinde arama:** Kayıtlı sorgulara uyan yeni olayları bulmak
  (yeni bir ilan, kayıtlı aramaya uyuyor mu?).

#### Zaman hakkında akıl yürütmek

Batch işte "son bir saat" girdideki zaman damgalarına göre hesaplanır.
Stream'de ise iki zaman vardır:

- **Event time:** Olayın gerçekte olduğu an (cihazın saati).
- **Processing time:** Olayın işlemciye ulaştığı an (sunucunun saati).

İkisini karıştırmak yanlış sonuç verir. Örneğin işlemci yeniden başlatılıp
birikmiş olayları hızla işlerse, processing time'a göre hesaplanan "istek
oranı" sahte bir zirve gösterir. Event time kullanınca da yeni bir soru
doğar: bir pencere ne zaman **bitmiş** sayılır? Mobil uygulama çevrimdışıyken
oluşan olaylar saatler sonra gelebilir (**straggler**). Seçenekler:

- Geç olayları yok saymak ve kaç tane atıldığını metrik olarak izlemek.
- Geç olaylar geldiğinde pencerenin sonucunu **düzeltilmiş** olarak yeniden
  yayınlamak.
- **Watermark** kullanmak: "event time'ı T'den küçük başka olay
  beklemiyorum" tahmini. Watermark T'yi geçince pencere kapatılır; ondan sonra
  gelen olaylar için yukarıdaki iki yoldan biri seçilir.

Cihazın saati de güvenilmezdir; kullanıcı saati yanlış ayarlamış olabilir.
Kitap bunun için üç zaman damgası kaydetmeyi önerir: cihaz saatine göre olayın
zamanı, cihaz saatine göre gönderilme zamanı, sunucu saatine göre alınma
zamanı. Son ikisinin farkı cihaz saatinin sapmasını tahmin etmeyi sağlar.

#### Pencere türleri

```mermaid
gantt
  title Pencere türleri (dakika ölçeğinde örnek)
  dateFormat HH:mm
  axisFormat %H:%M
  section Tumbling 5 dk
  P1 :t1, 10:00, 5m
  P2 :t2, 10:05, 5m
  P3 :t3, 10:10, 5m
  section Hopping 5 dk, adım 2 dk
  H1 :h1, 10:00, 5m
  H2 :h2, 10:02, 5m
  H3 :h3, 10:04, 5m
  section Session, 3 dk boşlukla
  Oturum 1 :s1, 10:00, 4m
  Oturum 2 :s2, 10:09, 6m
```

- **Tumbling:** Sabit uzunlukta, örtüşmeyen pencereler. Her olay tam olarak
  bir pencereye girer (10:00–10:05, 10:05–10:10).
- **Hopping:** Sabit uzunlukta ama örtüşen pencereler; 5 dakikalık pencere 2
  dakikada bir başlar. Bir olay birden fazla pencereye girebilir.
- **Sliding:** Birbirinden belirli bir süre içinde gerçekleşen bütün olayları
  içerir. Sınırları sabit değildir, olaylara göre kayar; "herhangi bir 5
  dakikalık aralıkta 100'den fazla hatalı giriş" gibi kurallar için kullanılır.
- **Session:** Sabit süresi yoktur. Aynı kullanıcının olayları, aralarında
  belirli bir süreden (ör. 30 dakika) uzun boşluk olmadıkça aynı oturuma
  girer. Web analitiğinde yaygındır.

#### Stream join'leri

- **Stream–stream join:** Bir arama olayı ile o aramadaki bir sonuca tıklama
  olayını, aynı oturum ID'si üzerinden belirli bir zaman penceresi içinde
  eşleştirmek. İşlemci son bir saatteki olayları **durum (state)** olarak
  tutar.
- **Stream–table join (enrichment):** Her aktivite olayını kullanıcı
  profiliyle zenginleştirmek. Her olayda uzak veritabanına sorgu atmak yerine,
  işlemci profil tablosunun yerel bir kopyasını tutar ve bu kopyayı profil
  veritabanının CDC akışıyla güncel tutar.
- **Table–table join (materialized view bakımı):** Bölüm 1'deki zaman akışı
  cache'i: tweet olayları ve takip olayları birleştirilerek her kullanıcının
  akışı sürekli güncellenir.

Join'lerde **zamanlama** belirleyicidir: profil güncellemesi olaydan önce mi
sonra mı işlendi? Sıra partition'lar arasında garanti edilmediği için join
sonucu deterministik olmayabilir. Gerekiyorsa join, olayın gerçekleştiği
andaki **sürümle** yapılır (veri ambarlarında **slowly changing dimension**
denen teknik).

### 11.5 Hata toleransı ve "exactly-once"

Batch işte hata toleransı kolaydı: başarısız görevi yeniden çalıştır, çıktısını
at. Stream işi ise hiç bitmez; çıktıyı "iş bitince" yayınlamak mümkün değildir.
Bir olay işlenirken çökme olursa, olay tekrar işlendiğinde yan etkiler iki kez
olabilir.

Hedef genellikle **exactly-once semantics** (daha doğru adıyla
**effectively-once**) olarak ifade edilir: bazı olaylar ağ veya çökme yüzünden
birden fazla kez **teslim** edilse bile, nihai sonuç her olayın **bir kez**
işlenmiş olmasıyla aynı olmalıdır. Kullanılan teknikler:

- **Microbatching ve checkpointing:** Spark Streaming akışı küçük batch'lere
  (yaklaşık bir saniyelik) böler. Flink ise operatör durumunun periyodik
  checkpoint'lerini alır; çökmede son checkpoint'ten devam edilir. İkisi de
  işlemcinin **kendi içinde** exactly-once sağlar; ama işlemcinin dışına çıkan
  yan etkiler (e-posta göndermek, başka bir veritabanına yazmak) checkpoint ile
  geri alınamaz.
- **Atomik commit:** Olayın işlenmesi, çıktıların yazılması ve offset'in ilerletilmesi
  tek atomik transaction'da yapılır. Kafka 0.11'de (2017) gelen
  idempotent producer ve transaction'lar (KIP-98), Kafka'dan okuyup Kafka'ya
  yazan işlemlerde bunu sağlar. Dış bir veritabanına yazıyorsan bu garanti
  oraya uzanmaz.
- **Idempotent işleme:** Aynı işlemi birden fazla kez uygulamak bir kez
  uygulamakla aynı sonucu verir. Doğası gereği idempotent olmayan işlemler de
  biraz ek meta veriyle idempotent yapılabilir: her mesajın offset'ini veya
  bir olay ID'sini, işlemin sonucuyla **aynı atomik yazmada** saklamak ve
  daha önce görüleni atlamak.

Aşağıdaki consumer bu kuralları bir araya getiriyor: mesajlar varlık ID'siyle
anahtarlanmış ve bir **sürüm** taşıyor; yazma koşullu olduğu için tekrar
gelen veya sırası bozulmuş eski bir mesaj durumu geri götüremez; offset
yalnızca işlem başarılı olduktan sonra commit ediliyor; hatalar geçici ve
kalıcı olarak ayrılıyor; belirli deneme sayısını aşan veya kalıcı hata veren
mesaj **DLQ**'ya (dead-letter queue) gidiyor. Kütüphane bağımlılığını
göstermemek için küçük arayüzler tanımlandı.

```ts
import type { Collection } from 'mongodb';

export interface OrderEvent {
  orderId: string; // mesaj anahtarı = varlık ID'si
  version: number; // varlık başına monoton artan sürüm
  status: 'created' | 'paid' | 'shipped';
}

export interface Message<T> {
  key: string;
  value: T;
  offset: string;
  attempt: number; // bu mesaj kaçıncı kez teslim ediliyor
}

export interface ConsumerPort<T> {
  commit(offset: string): Promise<void>;
  sendToDlq(msg: Message<T>, reason: string): Promise<void>;
}

export class PermanentError extends Error {}

interface OrderView { _id: string; status: string; version: number }

const MAX_ATTEMPTS = 5;

export async function handle(
  msg: Message<OrderEvent>,
  views: Collection<OrderView>,
  port: ConsumerPort<OrderEvent>,
): Promise<void> {
  try {
    validate(msg);
    // Koşullu upsert: yalnızca daha yeni sürüm uygulanır. Aynı mesaj
    // ikinci kez gelirse eşleşme olmaz, duplicate key de yutulur.
    await views.updateOne(
      { _id: msg.key, version: { $lt: msg.value.version } },
      { $set: { status: msg.value.status, version: msg.value.version } },
      { upsert: true, maxTimeMS: 2_000 },
    ).catch((err: unknown) => {
      if (isDuplicateKey(err)) return; // daha yeni sürüm zaten yazılmış
      throw err;
    });
    await port.commit(msg.offset); // ack: yalnızca başarıdan sonra
  } catch (err) {
    const permanent = err instanceof PermanentError;
    if (permanent || msg.attempt >= MAX_ATTEMPTS) {
      await port.sendToDlq(msg, permanent ? err.message : 'max attempts');
      await port.commit(msg.offset); // DLQ'ya güvenle yazıldıktan sonra
      return;
    }
    throw err; // geçici: commit yok, mesaj yeniden teslim edilecek
  }
}

function validate(msg: Message<OrderEvent>): void {
  const v = msg.value;
  if (msg.key !== v.orderId || !Number.isInteger(v.version)) {
    throw new PermanentError('malformed event');
  }
}

function isDuplicateKey(err: unknown): boolean {
  return typeof err === 'object' && err !== null && 'code' in err
    && err.code === 11000;
}
```

Neden `upsert` ile duplicate key yakalanıyor? Belge zaten daha yüksek bir
sürümle varsa filtre eşleşmez ve MongoDB aynı `_id` ile yeni belge eklemeye
çalışır; bu bir duplicate key hatası verir ve "bu mesaj eski" anlamına gelir.
Bu desen bir partition içindeki sıralamaya güvenir, ama sıra bozulsa bile
**eski bir sürümün yeniyi ezmesine** izin vermez.

---

## 12. 🔮 Veri Sistemlerinin Geleceği

Kitabın son bölümü daha kişisel ve ileriye dönüktür: Kleppmann, önceki
bölümlerdeki fikirleri birleştirerek veri sistemlerinin nasıl tasarlanması
gerektiğine dair görüşünü anlatır. Burada "kesin doğru" yerine yazarın
argümanlarını okuyoruz.

### 12.1 Veri entegrasyonu

Her veri sistemi bazı erişim desenlerinde iyi, bazılarında kötüdür; bu yüzden
gerçek uygulamalar birden fazla sistemi birleştirir. Sorulacak soru: **veri
hangi sırayla, hangi sistemden hangisine akıyor?** Bütün yazmalar önce tek bir
doğruluk kaynağına gidip oradan sırayla türetilmiş sistemlere akıyorsa (CDC
veya event sourcing ile), tutarlılık çok daha kolay sağlanır.

Kitap bu noktada **dağıtık transaction'lar** (2PC/XA) ile **log tabanlı
türetilmiş veri**yi karşılaştırır. Dağıtık transaction'lar kilitlerle
eşzamanlılığı kontrol eder ve linearizability sağlar; log tabanlı yaklaşım
ise genellikle asenkron güncellenir, ama hata izolasyonu ve farklı
teknolojilerle çalışabilme açısından üstündür. Yazarın görüşü: XA'nın kötü
hata toleransı ve performansı yüzünden log tabanlı yaklaşım daha umut
vericidir.

**Toplam sıralamanın sınırları:** Her şeyi tek bir log'dan geçirmek, log'un
tek bir leader'ın throughput'uyla sınırlanması, coğrafi dağıtıkta her bölgeye
ayrı leader gerekmesi ve microservice'lerin bağımsız durumu gibi nedenlerle
her zaman mümkün değildir. Bu durumlarda nedenselliği (bölüm 9.2) korumak
için ek mekanizmalar gerekir.

#### Lambda ve kappa mimarileri

- **Lambda mimarisi** (Nathan Marz): Gelen veri değişmez olaylar olarak
  kaydedilir; bir batch katmanı (Hadoop) yavaş ama doğru görünümler üretir,
  paralelde bir hız katmanı (stream) hızlı ama yaklaşık görünümler üretir;
  sorgular ikisini birleştirir. Sorunu: aynı mantığı iki farklı sistemde iki kez
  yazmak ve sonuçları birleştirmek zordur.
- **Kappa mimarisi** (Jay Kreps, 2014, *Questioning the Lambda Architecture*):
  Her şeyi stream olarak işle; geçmişi yeniden işlemek gerekirse log'u baştan
  oynat (replay). Kitap, batch ve stream'in aynı sistemde birleşmesini
  (Flink'in ve Beam'in yaklaşımı) bu yönde bir gelişme olarak görür. Bunun ön
  koşulu, log'un yeterince uzun saklanması ve yeniden işlemenin pratik
  olmasıdır.

```mermaid
flowchart TB
  subgraph LAMBDA["Lambda"]
    direction LR
    li["Olaylar"] --> lb["Batch katmanı<br/>doğru, yavaş"]
    li --> ls["Hız katmanı<br/>yaklaşık, hızlı"]
    lb --> lq["Sorgu: ikisini birleştir"]
    ls --> lq
  end
  subgraph KAPPA["Kappa"]
    direction LR
    ki["Olaylar"] --> kl[("Uzun saklanan log")]
    kl --> kp["Stream işlemci v1"]
    kl -. "yeniden işleme: baştan oku" .-> kp2["Stream işlemci v2"]
    kp --> kv["Görünüm v1"]
    kp2 --> kv2["Görünüm v2 (hazır olunca geçiş)"]
  end
```

Türetilmiş görünümü baştan yeniden üretebilmek, **şema evrimi**ni de
kolaylaştırır: yeni bir görünüm eski görünümle yan yana kurulur, kullanıcılar
kademeli olarak yeniye taşınır ve bir sorun çıkarsa geri dönülür. Kitap bunu
demiryolu hatlarının genişliğini değiştirmeye benzetir: önce iki hat yan
yana döşenir, sonra trenler kademeli taşınır.

### 12.2 Veritabanlarını ayrıştırmak (unbundling)

Bir veritabanının içinde neler var? Index'ler, materialized view'lar,
replication log, trigger'lar. Kitabın önerisi, bu parçaların **tek bir ürünün
içinde değil, bütün organizasyon ölçeğinde** düşünülmesidir. Bu yaklaşım
"database inside-out" olarak da anılır:

- Veritabanının içindeki `CREATE INDEX`, mevcut verinin snapshot'ını alıp
  index'i doldurmak ve sonra her değişikliği index'e uygulamaktır. CDC ile
  bir arama index'ini beslemek de **aynı işlemdir**, yalnızca farklı
  sistemler arasında.
- Sistemleri birbirine bağlayan şey dağıtık transaction değil, **asenkron
  bir olay log'u** olmalıdır. Böylece bir bileşenin arızası diğerlerine
  sıçramaz (consumer geride kalır, log tampon olur).
- Uygulama kodu, girdi olaylarını alıp türetilmiş veriyi üreten bir
  **dönüşüm fonksiyonu** haline gelir.

#### Yazma yolu ve okuma yolu

Türetilmiş veri, işin bir kısmını **yazma anında** (önceden hesaplama),
bir kısmını **okuma anında** yapmanın bir yoludur. Arama index'i olmadan
okuma anında tam tarama yaparsın; index ile işin bir kısmını yazma anına
taşırsın. Bölüm 1'deki zaman akışı örneği de aynı dengeyi anlatır: fan-out on
write, yazma yolunu uzatıp okuma yolunu kısaltır. Cache'ler, index'ler ve
materialized view'lar bu sınırın nerede çizileceğine dair seçimlerdir.

Kitap bu fikri istemciye kadar uzatır: tarayıcı veya mobil uygulamadaki durum
da sunucudaki verinin bir **türetilmiş görünümüdür**. Sunucu, istemcinin
"ilgilendiği" verideki değişiklikleri ona sürekli iterse (WebSocket, server-sent
events), istemci her şeyi yeniden sorgulamadan güncel kalır. Kitabın ilk
baskısından sonra yaygınlaşan **local-first** yazılım akımı (Kleppmann'ın da
öncülerinden olduğu, CRDT tabanlı) bu fikrin devamı olarak görülebilir.

### 12.3 Doğruluğu hedeflemek

Kitap bu kısımda, transaction'ların sağladığı garantilerin bile tek başına
uygulamanın doğru çalışmasını garanti etmediğini anlatır.

#### Uçtan uca argüman

Saltzer, Reed ve Clark'ın 1984 tarihli **end-to-end argument** makalesine
göre bazı garantiler ancak sistemin **uç noktalarında** sağlanabilir. TCP
paketlerin tekrarını kendi bağlantısı içinde önler; ama kullanıcı bir form
gönderip cevap alamayınca tekrar gönderirse, bu ikinci istek yeni bir TCP
bağlantısında gelir ve TCP'nin bundan haberi olmaz. Veritabanı transaction'ı da
aynı şekilde: istemci commit sonucunu alamayıp tekrar denerse, veritabanı
bunu yeni bir transaction olarak görür.

Bu yüzden tekrarları önlemek için isteğin ta **başlangıcında** (istemcide)
benzersiz bir ID üretilip uçtan uca taşınması gerekir.

### 12.4 Idempotency anahtarı ile tekrarı önlemek

```mermaid
sequenceDiagram
  participant C as İstemci
  participant API as Ödeme API'si
  participant DB as Veritabanı (unique index: requestId)
  C->>C: requestId = randomUUID()
  C->>API: POST /transfer {requestId, tutar}
  API->>DB: INSERT requests(requestId) + transfer (tek transaction)
  DB-->>API: OK
  API--xC: cevap ağda kayboldu
  C->>API: aynı istek, aynı requestId (retry)
  API->>DB: INSERT requests(requestId)
  DB-->>API: unique violation
  API->>DB: önceki sonucu oku
  API-->>C: önceki sonuç (ikinci transfer yok)
```

```ts
import { randomUUID } from 'node:crypto';
import type { Pool } from 'pg';

// İstemci tarafı: ID bir kez üretilir ve her retry'da aynen gönderilir.
export const newRequestId = (): string => randomUUID();

// Sunucu tarafı: request_id üzerinde UNIQUE kısıt şart (docs/indexes.md).
export async function transfer(
  pool: Pool,
  requestId: string,
  from: string,
  to: string,
  amount: number,
): Promise<{ transferId: string }> {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query("SET LOCAL statement_timeout = '2s'");
    const inserted = await client.query<{ id: string }>(
      `INSERT INTO transfers (request_id, from_acc, to_acc, amount)
       VALUES ($1, $2, $3, $4)
       ON CONFLICT (request_id) DO NOTHING
       RETURNING id`,
      [requestId, from, to, amount],
    );
    if (inserted.rowCount === 0) {
      // Aynı istek daha önce işlenmiş: aynı sonucu döndür.
      const prev = await client.query<{ id: string }>(
        'SELECT id FROM transfers WHERE request_id = $1',
        [requestId],
      );
      await client.query('COMMIT');
      return { transferId: prev.rows[0]!.id };
    }
    await client.query(
      `UPDATE accounts SET balance = balance
         + CASE WHEN id = $1 THEN -$3::numeric ELSE $3::numeric END
       WHERE id IN ($1, $2)`,
      [from, to, amount],
    );
    await client.query('COMMIT');
    return { transferId: inserted.rows[0]!.id };
  } catch (err) {
    await client.query('ROLLBACK').catch(() => undefined);
    throw err;
  } finally {
    client.release();
  }
}
```

Bu örnekte iki hesabın güncellemesi tek `UPDATE` ile yapılıyor, yani
döngüde sorgu yok. Gerçek bir sistemde bakiye kontrolü ve serializable
izolasyon (bölüm 7.7) da eklenir.

#### Kısıtları log ile uygulamak

Benzersizlik gibi kısıtlar normalde consensus gerektirir. Kitap, log tabanlı
bir alternatif önerir: bir kullanıcı adının bütün talepleri, kullanıcı adının
hash'ine göre seçilen **aynı log partition'ına** yazılır. Bu partition'ı tek bir
işlemci sırayla okur ve her kullanıcı adı için ilk talebi kabul eder,
sonrakileri reddeder. Partition içinde sıra kesin olduğu için çakışma
deterministik çözülür; ölçeklemek için partition sayısı artırılır. Bu, total
order broadcast'in (bölüm 9.4) pratik bir uygulamasıdır.

Birden fazla partition'a dokunan bir işlem (para bir hesaptan çıkıp diğerine
girer) de 2PC olmadan yapılabilir: istek benzersiz bir ID ile bir log'a yazılır;
bir işlemci bu isteği okuyup her iki hesabın partition'ına ayrı ayrı
"borç" ve "alacak" olaylarını aynı ID ile yazar; bu olayların işlenmesi
idempotent olduğu için çökme sonrası tekrar güvenlidir.

#### Zamanında olmak ve bütünlük

Kitap "consistency" kelimesini iki ayrı gereksinime ayırmayı önerir:

- **Timeliness (zamanında olmak):** Kullanıcının güncel durumu görmesi. İhlal
  edilirse geçicidir: biraz bekleyip tekrar okuyunca düzelir.
- **Integrity (bütünlük):** Verinin bozulmaması, kaybolmaması, çelişmemesi.
  İhlal edilirse **kalıcıdır**; beklemek düzeltmez.

Birçok uygulamada bütünlük, zamanında olmaktan çok daha önemlidir. Kredi
kartı ekstresinde son işlemin bir gün sonra görünmesi normaldir; ama ekstre
toplamının işlemlerin toplamına eşit olmaması kabul edilemez. Log tabanlı
asenkron sistemler, bütünlüğü (idempotent ve deterministik işleme ile)
koruyup zamanında olmaktan ödün verebilir. Bazı kısıtlar ise geçici olarak
ihlal edilip sonradan **telafi** edilebilir: bir uçuş fazla satıldıysa
yolcuya özür ve tazminat verilir. Bu durumlarda senkron koordinasyona
gerek kalmaz.

#### Güven ama doğrula

Donanım ve yazılımın verdiği garantiler bazen bozulur (bit flip, veritabanı
bug'ları). Kitap, sistemin kendi bütünlüğünü sürekli **denetlemesini**
(auditing) önerir: yedeklerin gerçekten geri yüklenip test edilmesi, türetilmiş
verinin kaynakla karşılaştırılması, olay log'larının hash zinciriyle
doğrulanması. Event sourcing ve deterministik türetme bu denetimi
kolaylaştırır.

### 12.5 Etik: doğru olanı yapmak

Kitabın son bölümü teknik değil etiktir ve bilinçli olarak okuyucuyu
düşünmeye davet eder:

- **Tahmine dayalı analitik:** Kredi, sigorta, işe alım gibi kararlarda
  algoritmik sistemler, geçmiş verideki önyargıları öğrenip kurumsallaştırabilir
  ve bu kararlara itiraz etmek zordur.
- **Gözetim:** Kitabın önerdiği bir düşünce deneyi var: "veri" kelimesini
  "gözetim" (surveillance) ile değiştirip cümleyi yeniden okumak. "Gözetim
  odaklı bir organizasyonuz" kulağa farklı gelir.
- **Rıza ve özgürlük:** Kullanıcılar hangi verilerinin nasıl işlendiğini çoğu
  zaman anlamaz; hizmeti kullanmamak da çoğu zaman pratik bir seçenek değildir.
- **Veri bir varlık değil, bir sorumluluktur:** Kitap, veriyi bir varlıktan
  çok bir yük, hatta bir kirlilik sorunu olarak gören görüşleri aktarır:
  saklandıkça risk taşır; sızdırılabilir, kötüye kullanılabilir, şirketler el
  değiştirdiğinde veri de el değiştirir. Gereksiz veriyi toplamamak ve işi
  bitince silmek bu yüzden önemlidir.

Mühendisler olarak bu sistemleri inşa eden kişilerin, yalnızca yasal
düzenlemelere (GDPR, KVKK) uymakla değil, insanlara saygıyla davranmakla da
yükümlü olduğu fikri kitabın kapanış mesajıdır.

---

## Büyük tablo: kavramlar ve trade-off'lar

| Karar | Seçenekler | Neyi neyle takas ediyorsun |
|---|---|---|
| Veri modeli | İlişkisel / belge / graf | İlişki zenginliği ve kısıtlar ↔ yerellik ve şema esnekliği |
| Depolama motoru | B-tree / LSM-tree | Öngörülebilir okuma ↔ yazma throughput'u ve sıkıştırma |
| Depolama düzeni | Satır bazlı / sütun bazlı | Tek kayda hızlı erişim ↔ çok satırlı analitik tarama |
| Encoding | JSON / Protobuf / Avro | Okunabilirlik ↔ boyut ve şema ile güvenli evrim |
| Replikasyon | Single / multi / leaderless | Basit tutarlılık ↔ yazma kullanılabilirliği ve gecikme |
| Senkronluk | Senkron / asenkron | Kayıpsız failover ↔ yazma gecikmesi ve kullanılabilirlik |
| Partitioning | Key range / hash | Aralık sorgusu ↔ düzgün dağılım |
| Secondary index | Local / global | Ucuz yazma ↔ ucuz okuma |
| Isolation | Read committed / snapshot / serializable | Throughput ↔ önlenen anomaliler |
| Tutarlılık | Eventual / causal / linearizable | Gecikme ve kullanılabilirlik ↔ güncellik garantisi |
| Atomik commit | 2PC / log + idempotent işleme | Senkron, kilitli tutarlılık ↔ asenkron, hata izolasyonlu tutarlılık |
| İşleme | Batch / stream | Basitlik ve yeniden işleme ↔ düşük gecikme |

Her tasarım kararında kendine sorabileceğin sorular:

1. **Bu bileşen çökerse veya yavaşlarsa ne olur?** Kullanıcı ne görür, veri
   kaybolur mu?
2. **Bu veri ne kadar eski olabilir?** Saniyeler mi, dakikalar mı, hiç mi?
3. **Bu işlem tekrar edilirse ne olur?** İdempotent mi, değilse anahtarı nerede?
4. **İki istemci aynı anda yaparsa ne olur?** Hangi anomali mümkün, hangi
   izolasyon veya koşullu yazma bunu önler?
5. **Doğruluk kaynağı hangisi?** Diğer kopyalar ondan nasıl türetiliyor ve
   bozulursa nasıl yeniden üretilir?

---

## Sık yapılan yanılgılar

| Yanılgı | Gerçek |
|---|---|
| "Sistemimiz CP" / "Sistemimiz AP" | CAP'teki C yalnızca linearizability, A da özel bir tanım. Çoğu sistem yapılandırmaya göre farklı garantiler verir; etiket yanıltıcıdır (bölüm 9.1). |
| "NoSQL ölçeklenir, SQL ölçeklenmez" | Ölçeklenebilirlik veri modelinin değil, replikasyon ve sharding tasarımının özelliğidir. Yatay ölçeklenen SQL veritabanları da vardır. |
| "DynamoDB, Dynamo makalesinin uygulamasıdır" | Değildir. DynamoDB partition başına leader kullanır; leaderless Dynamo tasarımının torunları Cassandra, Riak ve Voldemort'tur (bölüm 5.4). |
| "`w + r > n` ise her okuma günceldir" | Sloppy quorum, eşzamanlı yazmalar, kısmen başarısız yazmalar ve saat sapması yüzünden yine eski veri okunabilir. |
| "Repeatable read her yerde aynı şeydir" | PostgreSQL'de snapshot isolation (lost update tespiti dahil), MySQL'de lost update'i tespit etmeyen bir MVCC seviyesidir. Oracle'ın "serializable"ı da snapshot isolation'dır. |
| "Snapshot isolation yeterince güvenli" | Write skew ve phantom'ları önlemez (bölüm 7.6). |
| "Replikasyon yedek yerine geçer" | Yanlışlıkla silinen veri veya bozuk bir yazma anında bütün replikalara yayılır. Belirli bir ana geri dönüş (point-in-time recovery) için yedek gerekir. |
| "Eventual consistency birkaç milisaniye demek" | "Sonunda" kelimesinin üst sınırı yoktur. Gecikmeyi ölç, izle ve gecikme büyüdüğünde uygulamanın ne yapacağını tasarla. |
| "Consensus yavaştır, kaçınmak gerek" | Sabit bir leader varken bir karar, çoğunluğa bir gidiş-dönüş ve diske yazma maliyetindedir. Asıl maliyet coğrafi dağıtıkta ve leader seçimleri sırasında ortaya çıkar. |
| "Kafka exactly-once garanti eder, idempotency gereksiz" | Kafka'nın transaction'ları Kafka'dan okuyup Kafka'ya yazan işlemlerde effectively-once sağlar. Dış bir veritabanına veya API'ye giden yan etkiler için yine idempotent işleme gerekir. |
| "Timestamp'e göre son yazan kazansın, basit" | Saat sapması yüzünden gerçekte sonra yapılan yazma sessizce kaybolabilir (bölüm 8.2). |
| "Bir kilit servisi kullanıyoruz, eşzamanlı yazma olmaz" | GC duraklaması ve süresi dolan lease yüzünden iki istemci kilidi elinde sanabilir. Depolama tarafında fencing token gerekir (bölüm 8.4). |
| "Ağ güvenilirdir" | Peter Deutsch ve arkadaşlarının "dağıtık hesaplamanın yanılgıları" listesinin ilk maddesi. Timeout, idempotent retry ve partition senaryoları tasarımın parçası olmalıdır. |

---

## 2017'den bu yana neler değişti?

1. baskı 2017'de yayımlandı. Kitabın temel fikirleri eskimedi, ama
uygulamaların bazıları değişti. Aşağıdakiler kitabın değil, bu rehberin
gözlemleridir:

- **Bulut servisleri merkeze geçti.** Birçok ekip veritabanını kendisi
  işletmek yerine yönetilen servis kullanıyor; depolama ve hesaplamanın
  ayrıldığı mimariler (object storage üzerinde çalışan warehouse'lar)
  yaygınlaştı. 2. baskının ilk bölümünün "bulut mu kendi barındırdığın mı"
  sorusunu ele alması bunu yansıtıyor.
- **Dağıtık SQL olgunlaştı.** Spanner'dan esinlenen CockroachDB, YugabyteDB,
  TiDB gibi sistemler, consensus tabanlı replikasyonla yatay ölçeklenen SQL
  sunuyor.
- **Kafka ZooKeeper'dan ayrıldı.** Kafka 4.0 (Mart 2025) ile meta veri yönetimi
  tamamen KRaft'a geçti (bölüm 9.7). Kafka protokolüyle uyumlu alternatifler
  (Redpanda gibi) ve Apache Pulsar da var; log tabanlı mesajlaşmanın ilkeleri
  aynı kaldı.
- **Açık tablo formatları:** Apache Iceberg, Delta Lake ve Hudi gibi
  formatlar, object storage üzerindeki sütun bazlı dosyalara (Parquet)
  transaction, snapshot ve şema evrimi ekliyor. Bölüm 3, 4 ve 10'daki
  kavramların (değişmez dosyalar, snapshot isolation, şema evrimi) yeni bir
  birleşimi.
- **Vektör arama.** Embedding'ler üzerinde yaklaşık en yakın komşu araması
  yapan index'ler (HNSW gibi) hem ayrı vektör veritabanlarında hem de mevcut
  sistemlerde (PostgreSQL için pgvector gibi eklentiler) yaygınlaştı. Bir
  vektör index'i de kaynaktan **türetilmiş** bir veridir: kaynak belge
  değişince embedding'in ve index'in nasıl güncel tutulacağı, bölüm 11'deki
  CDC ve materialized view sorusunun aynısıdır.
- **Local-first ve CRDT'ler.** Çevrimdışı çalışan ve cihazlar arasında
  senkronize olan uygulamalar için CRDT kütüphaneleri (Automerge, Yjs)
  olgunlaştı (bölüm 5.3 ve 12.2).

---

## Kaynaklar ve ilgili rehberler

**Birincil kaynaklar**

- Martin Kleppmann, *Designing Data-Intensive Applications*, O'Reilly, 2017.
- Martin Kleppmann ve Chris Riccomini, *Designing Data-Intensive
  Applications*, 2. baskı, O'Reilly, 2026 —
  [yazarın duyurusu](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html).
- Kitabın sitesi: [dataintensive.net](https://dataintensive.net/).
- Martin Kleppmann, [Please stop calling databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html) (2015).
- Martin Kleppmann, [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) (2016) — fencing token'ların ayrıntılı anlatımı.
- G. DeCandia ve ark., [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf), SOSP 2007.
- M. Elhemali ve ark., [Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service](https://www.usenix.org/conference/atc22/presentation/elhemali), USENIX ATC 2022.
- J. C. Corbett ve ark., [Spanner: Google's Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database-2/), OSDI 2012.
- D. Ongaro ve J. Ousterhout, [In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/), USENIX ATC 2014.
- Apache Kafka, [4.0.0 sürüm duyurusu](https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/) (Mart 2025).
- Jay Kreps, *Questioning the Lambda Architecture*, O'Reilly Radar (2014).

**Bu el kitabında ilgili rehberler**

- [Dağıtık sistemler derinlemesine](../pratik/dagitik-sistemler-derinlemesine.md)
- [Storage engine iç yapısı](../pratik/storage-engine-ic-yapisi.md)
- [Latency sayıları ve kapasite matematiği](../pratik/latency-numbers-ve-kapasite-matematigi.md)
- [Veri mühendisliği](../pratik/veri-muhendisligi.md)
- [Release It!](../mimari-tasarim/release-it-turkce.md): timeout, circuit breaker ve kararlılık desenleri.
- [Building Microservices](../mimari-tasarim/building-microservices-turkce.md): servisler arası veri ve tutarlılık.
- [A Philosophy of Software Design](../kod-kalitesi/philosophy-of-software-design-turkce.md): karmaşıklığı yönetmenin kod düzeyindeki karşılığı.
- [Thinking in Systems](thinking-in-systems-turkce.md): geri besleme döngüleri ve sistem davranışı.
