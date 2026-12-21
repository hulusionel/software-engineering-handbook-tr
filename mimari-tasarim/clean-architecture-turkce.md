# 🏛️ Clean Architecture — Türkçe Kapsamlı Rehber

> **Kitap:** Robert C. Martin, *Clean Architecture: A Craftsman's Guide to
> Software Structure and Design* (Prentice Hall, 2017). 34 bölüm, altı kısım ve
> bir ek. 34. bölüm ("The Missing Chapter") Simon Brown tarafından yazıldı.
> Kitabın çekirdeğindeki daire diyagramı ilk kez Martin'in 13 Ağustos 2012
> tarihli [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
> blog yazısında yayımlandı.

Bu rehber kitabın çevirisi değil. Kitabın fikirlerini kendi örneklerimizle,
TypeScript (Node 24, `strict`) üzerinden anlatıyor. Kitaptan yalnızca kısa
alıntılar var; geri kalanı yorum, açıklama ve eleştiri. Bir cümle tırnak içinde
ve isimle verilmişse kitaptan ya da kaynağından alınmıştır. Tırnaksız
cümleler bizim özetimizdir.

Kitabın tek cümlelik özeti şöyle kurulabilir: **iş kurallarını (policy)
teknik detaylardan ayır ve kaynak kod bağımlılıklarını her zaman detaydan
politikaya doğru yönlendir.** Kitabın geri kalanı bu cümlenin neden doğru
olduğunu, nasıl uygulandığını ve bedelini anlatır.

Rehberi okurken aklında tutman gereken üç fikir:

1. Mimarinin ölçüsü sistemin çalışması değil, **değiştirilmesinin ucuzluğu**.
2. "Kontrol akışı" ile "kaynak kod bağımlılığı" farklı şeyler. Polimorfizm
   sayesinde ikincisini birincinin tersine çevirebilirsin. Clean Architecture
   bu tek tekniğin sistem ölçeğinde uygulanmasıdır.
3. Her sınır bir maliyettir. Kitap da bunu söyler; "her yere dört katman"
   kitabın önerisi değil, yanlış okunmasıdır ([Bölüm 19](#19--eleştiri-bedel-ve-ne-zaman-gereksiz)).

---

## 📖 İçindekiler

1. [Tasarım ve Mimari Nedir?](#1--tasarım-ve-mimari-nedir)
2. [Davranış ve Yapı: İki Değer](#2--davranış-ve-yapı-i̇ki-değer)
3. [Programlama Paradigmaları](#3--programlama-paradigmaları)
4. [SOLID Prensipleri](#4--solid-prensipleri)
5. [Bileşen Uyumu: REP, CCP, CRP](#5--bileşen-uyumu-rep-ccp-crp)
6. [Bileşen Bağlılığı: ADP, SDP, SAP](#6--bileşen-bağlılığı-adp-sdp-sap)
7. [Mimari Nedir? Seçenekleri Açık Tutmak](#7--mimari-nedir-seçenekleri-açık-tutmak)
8. [Sınırlar: Çizgi Çekmek ve Sınırın Anatomisi](#8--sınırlar-çizgi-çekmek-ve-sınırın-anatomisi)
9. [Politika, Seviye ve İş Kuralları](#9--politika-seviye-ve-i̇ş-kuralları)
10. [Screaming Architecture](#10--screaming-architecture)
11. [Clean Architecture: Daireler ve Bağımlılık Kuralı](#11--clean-architecture-daireler-ve-bağımlılık-kuralı)
12. [Presenter'lar ve Humble Object](#12--presenterlar-ve-humble-object)
13. [Kısmi Sınırlar, Katmanlar ve Main](#13--kısmi-sınırlar-katmanlar-ve-main)
14. [Servisler, Test Sınırı ve Gömülü Sistemler](#14--servisler-test-sınırı-ve-gömülü-sistemler)
15. [Detaylar: Veritabanı, Web, Framework](#15--detaylar-veritabanı-web-framework)
16. [Eksik Bölüm: Kodu Paketlemek](#16--eksik-bölüm-kodu-paketlemek)
17. [Uçtan Uca Örnek: Sipariş Servisi](#17--uçtan-uca-örnek-sipariş-servisi)
18. [Route → Controller → Service → Data-Access ile Eşleştirme](#18--route--controller--service--data-access-ile-eşleştirme)
19. [Eleştiri: Bedel ve Ne Zaman Gereksiz](#19--eleştiri-bedel-ve-ne-zaman-gereksiz)
20. [Hexagonal, Onion ve Clean](#20--hexagonal-onion-ve-clean)
21. [Yapay Zeka Çağında Clean Architecture](#21--yapay-zeka-çağında-clean-architecture)
22. [Özet, Tuzaklar ve Kaynaklar](#22--özet-tuzaklar-ve-kaynaklar)

### Kitabın haritası

Kitap aşağıdan yukarı kurulur: önce tuğlalar (paradigmalar), sonra duvarlar
(SOLID), sonra odalar (bileşenler), en sonda bina (mimari). Rehber de aynı
sırayı izliyor.

```mermaid
flowchart BT
  P1["Kısım I — Giriş<br/>Bölüm 1-2: mimarinin amacı"]
  P2["Kısım II — Paradigmalar<br/>Bölüm 3-6: structured, OO, functional"]
  P3["Kısım III — Tasarım prensipleri<br/>Bölüm 7-11: SOLID"]
  P4["Kısım IV — Bileşen prensipleri<br/>Bölüm 12-14: REP CCP CRP, ADP SDP SAP"]
  P5["Kısım V — Mimari<br/>Bölüm 15-29: sınırlar, daireler, humble object"]
  P6["Kısım VI — Detaylar<br/>Bölüm 30-34: DB, web, framework, eksik bölüm"]
  P2 --> P3 --> P4 --> P5 --> P6
  P1 -.-> P5
```

---

## 1. 🏗️ Tasarım ve Mimari Nedir?

### Martin'e göre ikisi arasında fark yok

Yaygın kullanımda "mimari" üst düzey kararları (katmanlar, servisler, iletişim
biçimi), "tasarım" ise alt düzey kararları (sınıflar, fonksiyonlar, isimler)
anlatır. Martin bu ayrımı kabul etmez. Kitabın ilk bölümünde bir ev mimarının
çizimlerini örnek verir: aynı çizim setinde hem evin genel şekli hem de priz
yerleri, ışık anahtarları, pencere detayları vardır. Üst düzey kararlar alt
düzey kararlardan ayrı düşünülemez; ikisi aynı bütünün parçasıdır.

Pratikteki karşılığı: "mimariyi mimar yapar, kodu geliştirici yazar" ayrımı
çalışmaz. Bir use case'in hangi fonksiyonlara bölündüğü de, servisin hangi
veritabanını kullandığı da sistemin değiştirilme maliyetini etkiler.

### Mimarinin amacı

Martin'in tanımı ölçülebilir bir hedef koyar:

> Mimarinin hedefi, "minimize the human resources required to build and
> maintain the required system". — Robert C. Martin

Yani mimarinin kalitesi, sistemi kurmak ve yaşatmak için gereken **insan
emeği** ile ölçülür. Bir tasarım her yeni özellikte daha fazla emek istiyorsa
kötüdür; emek düz kalıyorsa iyidir. "Çalışıyor mu?" sorusu bu ölçüye girmez,
çünkü kötü mimarili sistemlerin çoğu da çalışır.

### Kitaptaki vaka: büyüyen ekip, düşen verim

İlk bölümde Martin anonim bir şirketin sekiz sürümlük verisini gösterir.
Mühendis sayısı her sürümde artmış, ama üretilen kod miktarı bir noktadan
sonra yatay seyre girmiş. Satır başına maliyet ise katlanarak büyümüş. Son
sürümlerde ekip, kodun dağınıklığıyla uğraşmaktan neredeyse yeni iş
üretemez hâle gelmiş. Kitaptaki grafiklerin kesin rakamları bu rehberin
konusu değil; önemli olan şekil:

```mermaid
xychart-beta
  title "Temsili: özellik başına emek (keyfi birim)"
  x-axis "Sürüm" [1, 2, 3, 4, 5, 6, 7, 8]
  y-axis "Emek" 0 --> 100
  line [8, 10, 14, 20, 30, 44, 64, 92]
  line [8, 9, 9, 10, 10, 11, 11, 12]
```

Üstteki eğri yapıyı ihmal eden ekip, alttaki yapıya sürekli yatırım yapan
ekip. Rakamlar temsilidir; kitaptaki verinin kopyası değildir.

Martin bu bölümde tavşan ile kaplumbağa masalını anar: hızlı başlayıp kendine
fazla güvenen geliştirici, "sonra temizleriz" diyerek borç biriktirir ve o
"sonra" hiç gelmez. Bölümün ana cümlesi kısadır:

> "The only way to go fast, is to go well." — Robert C. Martin

Bir de yaygın bir tuzak: dağılmış bir sistemi "baştan yazalım" kararı. Aynı
alışkanlıklarla yazan ekip yeni sistemi de aynı noktaya getirir. Sorun kodun
yaşı değil, kodu yazan disiplin.

---

## 2. ⚖️ Davranış ve Yapı: İki Değer

### Davranış ve yapı

Martin'e göre her yazılım paydaşlarına iki farklı değer sunar:

| Değer | Soru | Kim ister? |
|---|---|---|
| **Davranış** (behavior) | Sistem gereksinimleri karşılıyor mu? | Paydaşlar, ürün |
| **Yapı** (architecture) | Sistemi değiştirmek ne kadar kolay? | Genelde kimse açıkça istemez |

*Software* kelimesindeki "soft" yazılımın değiştirilebilir olması gerektiğini
anlatır. Bir değişikliğin maliyeti, değişikliğin kapsamıyla orantılı olmalı,
sistemin **şekliyle** değil. Yeni gelen her istek mevcut yapıya uymuyorsa,
her değişiklik bir öncekinden pahalıdır.

Martin iki uç örnekle hangisinin daha değerli olduğunu gösterir:

- Kusursuz çalışan ama değiştirilemeyen bir program, gereksinimler
  değiştiğinde işe yaramaz hâle gelir.
- Çalışmayan ama kolayca değiştirilebilen bir programı çalışır hâle
  getirebilir ve değişen gereksinimlere uydurabilirsin.

Bu yüzden Martin'e göre yapı, davranıştan daha değerlidir. Bu iddia
tartışmalı görünür; "çalışmayan program kimin işine yarar?" sorusu haklıdır.
Ama uzun ömürlü bir üründe çoğu emek ilk sürümden sonra harcanır ve o emeğin
maliyetini belirleyen şey yapıdır.

### Eisenhower matrisi

Martin, Eisenhower'a atfedilen bir sözü kullanır: acil olan nadiren önemlidir,
önemli olan nadiren acildir. Davranış genelde aciltir ama her zaman önemli
değildir. Yapı ise önemlidir ama hiçbir zaman acil görünmez.

```mermaid
quadrantChart
  title "Martin'in sıralaması: 1 → 4"
  x-axis "Acil değil" --> "Acil"
  y-axis "Önemsiz" --> "Önemli"
  quadrant-1 "1. Acil ve önemli"
  quadrant-2 "2. Önemli, acil değil: yapı"
  quadrant-3 "4. Ne acil ne önemli"
  quadrant-4 "3. Acil ama önemsiz"
  "Mimari": [0.25, 0.8]
  "Kritik prod hatası": [0.85, 0.9]
  "Sprint sonu küçük istek": [0.8, 0.3]
```

Hata, 3. kutudaki işleri 1. kutuya yükseltmektir: "bu özellik bu sprint
yetişmeli" baskısı, önemli ama acil olmayan yapısal işi sürekli erteler.
Sonunda yapı o kadar bozulur ki 1. kutuya kendisi taşınır: her değişiklik
yangın söndürmeye döner.

### Mimari için mücadele etmek

Bölümün sonunda Martin geliştiriciye açık bir sorumluluk yükler: işletmenin
yapıyı korumaya ihtiyacı olduğunu ona anlatabilecek kişi geliştiricinin
kendisidir. Bu bir çatışma değil, rol tanımıdır. Ürün tarafı davranışı
savunur, mühendislik tarafı yapıyı. İkisi de savunulmazsa denge bozulur.

Pratik karşılığı:

- Tahminlere yapısal işi gömmek yerine görünür yapmak (ayrı kalem, ayrı
  gerekçe).
- "Bunu şimdi kestirme yaparsak şu değişiklik ileride iki kat sürer" gibi
  somut, maliyet diliyle konuşmak.
- Refactoring'i ayrı bir proje değil, günlük işin parçası yapmak (bkz.
  [Refactoring rehberi](../kod-kalitesi/refactoring-turkce.md)).

---

## 3. 🔧 Programlama Paradigmaları

### Her paradigma bir şeyi elinden alır

Kitabın ikinci kısmı üç paradigmayı anlatır ve hepsine aynı açıdan bakar: her
paradigma programcıya yeni bir güç vermez, **bir gücü elinden alır**. Martin'e
göre bu üç paradigma 1958–1968 arasındaki on yılda ortaya çıktı ve o
zamandan beri yenisi gelmedi.

| Paradigma | Disipline soktuğu şey | Mimarideki karşılığı |
|---|---|---|
| Structured | Doğrudan kontrol transferi (`goto`) | Fonksiyonel ayrıştırma, test edilebilir küçük birimler |
| Object-oriented | Dolaylı kontrol transferi (function pointer) | Polimorfizm ile bağımlılıkları tersine çevirme, plugin mimarisi |
| Functional | Atama (assignment) | Değişmez veri, değişebilir durumun izolasyonu, event sourcing |

Martin bu üç paradigmayı mimarinin üç temel kaygısına bağlar: fonksiyon
(structured), bileşenlerin ayrılması (OO) ve veri yönetimi (functional).

### Structured programming

1968'de Edsger Dijkstra *Communications of the ACM*'de, sonradan "Go To
Statement Considered Harmful" başlığıyla bilinen mektubu yayımladı. Dijkstra'nın
derdi programların doğruluğunu ispatlamaktı. Sınırsız `goto` kullanımı
programı küçük, ispatlanabilir parçalara bölmeyi engelliyordu.

Böhm ve Jacopini 1966'da her programın üç yapıyla kurulabileceğini
göstermişti: **sequence** (ardışıklık), **selection** (`if`/`else`) ve
**iteration** (döngü). `goto` olmadan da her şey yazılabiliyordu.

Dijkstra'nın matematiksel ispat programı tutmadı; günlük yazılımda kimse
fonksiyonlarını ispatlamıyor. Onun yerine bilimsel yöntem kazandı. Bilim bir
teoriyi doğru olduğunu ispatlayarak değil, yanlışlamaya çalışıp başaramayarak
kabul eder. Testler de aynı işi yapar. Dijkstra'nın bilinen sözü bunu anlatır:

> Test, hataların "presence" (varlığını) gösterebilir; "but never to show
> their absence". — Edsger W. Dijkstra, *Notes on Structured Programming* (1970)

Mimari açıdan sonuç şu: bir modül **yanlışlanabilir** (falsifiable), yani test
edilebilir olmalı. Bunun için de küçük, sınırları belli birimlere bölünmüş
olmalı. Test edilemeyen bir tasarım, doğru olup olmadığını hiçbir zaman
bilemeyeceğin bir tasarımdır.

### Object-oriented programming

"OO nedir?" sorusuna genelde üç cevap verilir: kapsülleme, kalıtım,
polimorfizm. Martin üçünü de C ile karşılaştırır:

- **Kapsülleme:** C'de header dosyasında yalnızca fonksiyon bildirimleri ve
  yarım (incomplete) struct tanımı yayınlanırdı; kullanıcı struct'ın içini
  göremezdi. C++ derleyicinin nesne boyutunu bilmesi gerektiği için üye
  değişkenleri header'a taşıdı. Martin'e göre OO dilleri kapsüllemeyi
  güçlendirmedi, hatta zayıflattı.
- **Kalıtım:** C'de bir struct'ın başına başka bir struct'ın alanlarını aynı
  sırayla koyarak benzerini yapabilirdin. OO dilleri bunu kolay ve güvenli
  hâle getirdi; yeni bir güç sayılmaz.
- **Polimorfizm:** C'de function pointer tablolarıyla vardı (UNIX'in cihaz
  sürücüleri bunun örneği). Ama elle yönetilen function pointer hatalara
  açıktı. OO dilleri polimorfizmi **güvenli ve sıradan** yaptı.

Martin'e göre OO'nun mimariye asıl katkısı budur: polimorfizm sayesinde
sistemdeki her kaynak kod bağımlılığının yönünü kontrol edebilirsin.

#### Kontrol akışı ve kaynak kod bağımlılığı

Bu ayrım kitabın geri kalanını anlamanın anahtarı. **Kontrol akışı**
(flow of control) çalışma anında kimin kimi çağırdığıdır. **Kaynak kod
bağımlılığı** ise derleme anında kimin kimi `import` ettiğidir.

Polimorfizm yoksa ikisi aynı yöne bakar: iş kuralı veritabanı kodunu
çağırıyorsa, onu `import` etmek zorundadır.

```mermaid
flowchart LR
  subgraph ONCE["Polimorfizm olmadan"]
    direction LR
    A1["OrderPolicy<br/>(iş kuralı)"] -->|"çağırır ve import eder"| B1["MongoClient<br/>(detay)"]
  end
```

Araya bir interface koyduğunda çağrı yine iş kuralından detaya gider, ama
kaynak kod bağımlılığı tersine döner. Interface iş kuralının yanında durur ve
detay onu **implement eder**:

```mermaid
flowchart LR
  subgraph SONRA["Polimorfizm ile"]
    direction LR
    A2["OrderPolicy"] -->|"import eder"| I2["«interface»<br/>OrderStore"]
    B2["MongoOrderStore"] -->|"implement eder"| I2
  end
  A2 -.->|"çalışma anında çağrı"| B2
```

Düz oklar kaynak kod bağımlılığı, kesikli ok kontrol akışı. Artık
`OrderPolicy` Mongo'yu bilmez; Mongo tarafı iş kuralına bağımlıdır. Buna
**dependency inversion** denir ve kitabın geri kalanı bunun sonuçlarını
anlatır:

- İş kuralları veritabanından ve UI'dan bağımsız derlenir, test edilir.
- Veritabanı ve UI, iş kurallarına **plugin** olarak takılır.
- Bileşenler ayrı ayrı deploy edilebilir (**independent deployability**).
- Ekipler birbirini beklemeden geliştirebilir (**independent developability**).

### Functional programming

Fonksiyonel programlamanın temeli Alonzo Church'ün 1930'lardaki lambda
calculus'una dayanır; ilk fonksiyonel dil olan LISP 1958'de John McCarthy
tarafından geliştirildi. Bu yüzden üç paradigmanın en eskisidir.

Disipline soktuğu şey **atama**dır. Saf fonksiyonel dilde bir değişkene
değer bir kez verilir ve değişmez. Martin'e göre race condition, deadlock ve
eşzamanlı güncelleme hatalarının hepsi değişebilir değişkenlerden çıkar.
Hiçbir şey değişmiyorsa bu hataların hiçbiri olamaz.

Pratikte her şeyi değişmez yapmak mümkün değil. Martin iki strateji önerir:

1. **Değişebilirliği ayırmak** (segregation of mutability): sistemi
   değişmez bileşenler ve az sayıda değişebilir bileşen olarak böl.
   Değişebilir durumu transactional memory, kilit ya da tek yazar gibi
   mekanizmalarla koru. Mümkün olduğunca çok işi değişmez tarafa taşı.
2. **Event sourcing:** Durumu saklamak yerine durumu değiştiren olayları
   sakla. Bakiye "500" diye tutulmaz; "100 yatırıldı, 200 yatırıldı, 50
   çekildi, 250 yatırıldı" diye tutulur ve bakiye olaylardan hesaplanır.
   Kayıtlar yalnızca eklenir (append-only), hiçbir kayıt güncellenmez ya da
   silinmez. Bedeli depolama ve okuma anında yeniden hesaplamadır; pratikte
   periyodik snapshot ile hafifletilir.

```ts
type AccountEvent =
  | { kind: 'deposited'; amount: number }
  | { kind: 'withdrawn'; amount: number };

// Saf fonksiyon: aynı olay listesi her zaman aynı bakiyeyi verir.
export function balanceOf(events: readonly AccountEvent[]): number {
  return events.reduce(
    (sum, e) => (e.kind === 'deposited' ? sum + e.amount : sum - e.amount),
    0,
  );
}
```

Event sourcing'in dağıtık sistemlerdeki yeri için
[DDIA rehberi](../veri-sistemler/ddia-turkce.md) daha derin bir anlatım sunar.

### Paradigmalardan çıkan ders

Üç paradigma da bize ne yapmamamız gerektiğini söyler: kontrolü rastgele
atlatma, dolaylı çağrıları elle yönetme, durumu gelişigüzel değiştirme.
Martin'in vardığı sonuç şu: yazılım 1946'dan beri özünde değişmedi;
sequence, selection, iteration ve indirection hâlâ temel yapı taşları.
Mimari kurallar da bu yüzden teknolojiden bağımsızdır.

---

## 4. ⭐ SOLID Prensipleri

### Kısa tarihçe

Bu beş prensip Martin'in 1980'lerin sonundan itibaren tartıştığı, 2000'lerin
başında son hâlini alan fikirlerdir. Bazıları başkalarına aittir: OCP'yi
Bertrand Meyer (1988), LSP'yi Barbara Liskov (1988) ortaya koydu. **SOLID**
kısaltmasını ise Martin'in anlattığına göre 2004 civarında Michael Feathers
önerdi: prensipleri yeniden sıralarsan baş harfleri SOLID diziyordu.

Kitapta SOLID'in hedefi açıkça yazılı: modül seviyesinde, yani sınıfların ve
fonksiyon gruplarının üstünde, şu özellikleri taşıyan yapılar kurmak:

- değişikliğe dayanıklı (tolerate change),
- anlaşılması kolay,
- birçok yazılım sisteminde kullanılabilen bileşenlerin temeli.

SOLID kod satırı seviyesini değil, **modül** seviyesini hedefler. Kitapta
modülün en basit tanımı tek bir kaynak dosyadır; TypeScript'te bu bir `.ts`
dosyası ve export ettikleridir.

### S — Single Responsibility Principle

#### Yanlış okuma

En çok yanlış anlaşılan prensip budur. "Her modül tek bir şey yapmalı"
kuralı **fonksiyonlar** için geçerli bir refactoring kuralıdır; SRP değildir.

#### Doğru okuma

Prensibin tarihsel ifadesi: bir modülün değişmek için tek bir nedeni olmalı.
Martin kitapta "neden"in ne olduğunu netleştirir. Değişikliği isteyen
**insanlardır**, yani kullanıcılar ve paydaşlar. Aynı değişikliği isteyen
insan grubuna **aktör** (actor) der ve prensibin son hâlini şöyle verir:

> "A module should be responsible to one, and only one, actor."
> — Robert C. Martin

Yani soru "bu sınıf kaç iş yapıyor?" değil, **"bu sınıfı kim değiştirmek
isteyebilir?"** sorusudur.

#### Kitaptaki örnek: Employee

Bir `Employee` sınıfı üç metod taşır:

- `calculatePay()` — muhasebe ister, CFO'ya raporlar.
- `reportHours()` — insan kaynakları ister, COO'ya raporlar.
- `save()` — veritabanı yöneticileri ister, CTO'ya raporlar.

Üç farklı aktör tek sınıfı paylaşıyor. Martin iki belirti gösterir:

1. **Kazara çoğaltma (accidental duplication):** `calculatePay` ile
   `reportHours` aynı `regularHours()` yardımcısını kullanıyor. CFO fazla
   mesai hesabını değiştirtiyor, geliştirici ortak yardımcıyı değiştiriyor,
   İK raporları sessizce bozuluyor.
2. **Merge çatışması:** İki ekip aynı dosyayı farklı nedenlerle aynı anda
   değiştiriyor.

```mermaid
flowchart LR
  CFO["CFO<br/>muhasebe"] --> PAY["calculatePay()"]
  COO["COO<br/>insan kaynakları"] --> HRS["reportHours()"]
  CTO["CTO<br/>DBA'lar"] --> SAVE["save()"]
  PAY --> REG["regularHours()<br/>ortak yardımcı"]
  HRS --> REG
  subgraph EMP["Employee: üç aktör, tek modül"]
    PAY
    HRS
    SAVE
    REG
  end
```

#### Çözüm: veriyi fonksiyonlardan ayır

Kitabın önerisi, veriyi davranışsız bir yapıya almak ve her aktöre ayrı bir
sınıf vermek. Üç sınıfı tek tek oluşturmak zahmetliyse bir **Facade**
eklenebilir.

```ts
// employee-data.ts — sadece veri, davranış yok
export interface EmployeeData {
  readonly id: string;
  readonly hourlyRate: number;
  readonly hoursWorked: readonly number[];
}

// pay-calculator.ts — aktör: muhasebe
export class PayCalculator {
  calculatePay(e: EmployeeData): number {
    return this.regularHours(e) * e.hourlyRate;
  }
  // Muhasebenin kuralı; İK'nın kuralı değişse de bu değişmez.
  private regularHours(e: EmployeeData): number {
    return e.hoursWorked.reduce((s, h) => s + Math.min(h, 8), 0);
  }
}

// hour-reporter.ts — aktör: insan kaynakları
export class HourReporter {
  reportHours(e: EmployeeData): string {
    const total = e.hoursWorked.reduce((s, h) => s + h, 0);
    return `${e.id}: ${total} saat`;
  }
}

// employee-saver.ts — aktör: DBA'lar
export interface EmployeeSaver {
  save(e: EmployeeData): Promise<void>;
}
```

Burada `regularHours` kodunun iki yerde ayrı yazılması kötü bir tekrar
değildir. İki kural bugün aynı görünse de farklı aktörlere aittir ve farklı
hızlarda değişecektir. Martin bunu **gerçek tekrar** ile **kazara tekrar**
ayrımı olarak anlatır ([Bölüm 7](#7--mimari-nedir-seçenekleri-açık-tutmak)).

#### SRP'nin üst seviyeleri

Aynı fikir farklı ölçeklerde başka adlarla tekrar eder:

| Seviye | Prensip |
|---|---|
| Fonksiyon / sınıf | SRP |
| Bileşen | CCP (Common Closure Principle) |
| Mimari | Değişim eksenleri, mimari sınırlar |

### O — Open-Closed Principle

Bertrand Meyer'in 1988'deki ifadesi: bir yazılım varlığı genişlemeye açık,
değişikliğe kapalı olmalıdır. Yani yeni davranış eklemek için mevcut, test
edilmiş kodu değiştirmek zorunda kalmamalısın.

Martin'e göre OCP'nin asıl ağırlığı sınıf seviyesinde değil, **mimari
seviyede**dir. Kitaptaki örnek bir finansal özet raporu: rapor önce web
sayfasında gösteriliyor, sonra siyah-beyaz yazıcıya da basılması isteniyor.
İyi bir mimaride bu değişiklik mevcut kodu neredeyse hiç değiştirmemeli.

Bunu sağlamak için iki adım var:

1. Sorumlulukları ayır (SRP): hesaplama, sunum (presenter) ve görünüm (view)
   farklı modüllerde olsun.
2. Bağımlılıkları düzenle (DIP): korunmak istenen modül, değişebilecek
   modüle bağımlı olmasın.

Martin'in kuralı şudur: **A bileşeninin B'deki değişikliklerden korunması
gerekiyorsa, B A'ya bağımlı olmalıdır.**

```mermaid
flowchart BT
  WEB["Web view"] --> PRES["Presenter'lar"]
  PRN["Yazıcı view"] --> PRES
  PRES --> CTRL["Controller"]
  CTRL --> INT["Interactor<br/>(finansal iş kuralları)"]
  DB["Veritabanı gateway"] --> INT
```

Oklar kaynak kod bağımlılığı. Interactor hiçbir şeye bağımlı değil; en
korunan modül odur, çünkü en yüksek seviyeli politikayı taşır. View'lar ise
en az korunan modüllerdir.

Sınıf seviyesinde örnek:

```ts
export interface ReportRow {
  readonly label: string;
  readonly amount: number;
}

// Genişleme noktası. Yeni format = yeni implementasyon.
export interface ReportRenderer {
  render(rows: readonly ReportRow[]): string;
}

export class CsvRenderer implements ReportRenderer {
  render(rows: readonly ReportRow[]): string {
    return rows.map((r) => `${r.label},${r.amount}`).join('\n');
  }
}

export class PlainTextRenderer implements ReportRenderer {
  render(rows: readonly ReportRow[]): string {
    return rows.map((r) => `${r.label.padEnd(20)}${r.amount}`).join('\n');
  }
}

// Bu sınıf yeni format eklendiğinde değişmez.
export class FinancialReport {
  constructor(private readonly renderer: ReportRenderer) {}

  build(rows: readonly ReportRow[]): string {
    const visible = rows.filter((r) => r.amount !== 0);
    return this.renderer.render(visible);
  }
}
```

Bir uyarı: OCP her `if`'i polimorfizme çevirmek demek değil. Genişleme
noktası, **gerçekten değişen** eksende açılmalı. Değişmeyecek bir eksende
açılan soyutlama, okuyucuya bedava karmaşıklık olarak döner
([Bölüm 19](#19--eleştiri-bedel-ve-ne-zaman-gereksiz)).

### L — Liskov Substitution Principle

Barbara Liskov 1988'de alt tip (subtype) kavramını şöyle tanımladı (özetle):
T tipiyle yazılmış her program P için, T'nin yerine S tipinde bir nesne
koyduğunda P'nin davranışı değişmiyorsa S, T'nin alt tipidir.

Günlük dile çevirisi: bir interface'i kullanan kod, arkasındaki
implementasyonun hangisi olduğunu **bilmek zorunda kalmamalı**. Kullanan kod
`if (x instanceof Y)` yazmaya başladıysa LSP bozulmuştur.

#### Kare-dikdörtgen problemi

```ts
class Rectangle {
  constructor(protected w: number, protected h: number) {}
  setWidth(w: number): void { this.w = w; }
  setHeight(h: number): void { this.h = h; }
  area(): number { return this.w * this.h; }
}

class Square extends Rectangle {
  constructor(side: number) { super(side, side); }
  override setWidth(w: number): void { this.w = w; this.h = w; }
  override setHeight(h: number): void { this.w = h; this.h = h; }
}

function stretch(r: Rectangle): number {
  r.setWidth(5);
  r.setHeight(2);
  return r.area(); // Rectangle: 10, Square: 4
}
```

Geometride kare bir dikdörtgendir. Ama **davranış** açısından `Square`,
`Rectangle`'ın yerine geçemez: `Rectangle` kullanıcısı genişliği ve yüksekliği
bağımsız değiştirebileceğini varsayar. "IS-A" ilişkisi gerçek dünyada doğru
olsa da tip sisteminde yanlış olabilir.

Çözüm, değişebilir genişlik/yükseklik sözleşmesini paylaşmamak. Ortak
sözleşme yalnızca gerçekten ortak olan davranışı içermeli:

```ts
interface Shape {
  area(): number;
}

const rect = (w: number, h: number): Shape => ({ area: () => w * h });
const square = (side: number): Shape => ({ area: () => side * side });
```

#### Mimari seviyede LSP

Martin LSP'yi mimariye taşır: REST arayüzleri de bir sözleşmedir. Kitaptaki
örnek bir taksi toplayıcı (aggregator). Müşteri bir sürücü şirketi seçer,
sistem o şirketin REST servisine standart bir URI ile istek atar. Şirketlerden
biri sözleşmedeki `destination` alanını `dest` diye kısaltmış olsun. Artık
toplayıcı sistemin içinde şirket adına göre dallanan özel durumlar belirir.

Martin'in önerisi, bu farkı kod yerine **yapılandırma** ile yönetmek: şirket
başına URI şablonlarını bir tabloda tutmak ve ortak kodu şirket adından
habersiz bırakmak.

```ts
// Ortak kod şirket adı bilmez; fark veride durur.
const dispatchTemplates: Readonly<Record<string, string>> = {
  'acme.example': '/driver/{d}/pickup/{p}/dest/{t}',
  'purple.example': '/driver/{d}/pickup/{p}/destination/{t}',
};

export function dispatchUri(
  host: string,
  v: { d: string; p: string; t: string },
): string {
  const tpl = dispatchTemplates[host];
  if (!tpl) throw new Error(`unknown dispatch host: ${host}`);
  return tpl
    .replace('{d}', encodeURIComponent(v.d))
    .replace('{p}', encodeURIComponent(v.p))
    .replace('{t}', encodeURIComponent(v.t));
}
```

Ders: tek bir alt tipin sözleşmeyi bozması, sistemin geri kalanına "özel
durum" mekanizmaları ekletir. Bu mekanizmalar zamanla mimariyi kirletir.

### I — Interface Segregation Principle

Kullananlar, kullanmadıkları şeylere bağımlı olmaya zorlanmamalı.

Kitaptaki örnekte `OPS` sınıfının üç kullanıcısı var. `User1` yalnızca
`op1`'i, `User2` yalnızca `op2`'yi kullanıyor. Statik tipli dillerde (Java,
C++) `op2`'deki değişiklik `User1`'in de yeniden derlenmesine ve deploy
edilmesine yol açar, çünkü `User1` kaynak kodda `OPS`'a bağlıdır.

```ts
// Şişman bağımlılık: okuyucu, yazma metodlarına da bağlı.
interface ConfigStore {
  get(key: string): Promise<string | undefined>;
  set(key: string, value: string): Promise<void>;
  delete(key: string): Promise<void>;
  exportAll(): Promise<Record<string, string>>;
}

// Ayrılmış: her kullanıcı yalnızca ihtiyacını görür.
export interface ConfigReader {
  get(key: string): Promise<string | undefined>;
}
export interface ConfigWriter {
  set(key: string, value: string): Promise<void>;
  delete(key: string): Promise<void>;
}

// Bir implementasyon ikisini birden karşılayabilir.
export class RedisConfigStore implements ConfigReader, ConfigWriter {
  async get(_key: string): Promise<string | undefined> { return undefined; }
  async set(_key: string, _value: string): Promise<void> {}
  async delete(_key: string): Promise<void> {}
}
```

**Dinamik dillerde ISP:** Martin, ISP'nin kısmen bir dil meselesi olduğunu
kabul eder: Python ve Ruby gibi dillerde kaynak kodda `import` edilen bir
tip bildirimi olmadığı için yeniden derleme problemi yoktur. TypeScript'te de
tipler derlemeden sonra silinir ve tipler yapısaldır (structural typing).
Yine de ISP değerini korur: küçük interface'ler test double yazmayı
kolaylaştırır ve bir modülün **gerçekte neye ihtiyaç duyduğunu** belgeler.

**Mimari seviyede ISP:** Kitaptaki örnek: S sistemi F framework'ünü
kullanıyor, F de belirli bir D veritabanına bağlı. S'nin hiç ilgilenmediği
bir D özelliği değişir, F'nin yeniden deploy edilmesi gerekir, S de bundan
etkilenir. Ders: ihtiyacın olmayan yükü taşıyan bir şeye bağımlı olmak,
beklemediğin sorunlar getirir. Bu, "bütün kütüphaneyi değil, ihtiyacın
olanı al" fikrinin mimari karşılığıdır (bkz. CRP, [Bölüm 5](#5--bileşen-uyumu-rep-ccp-crp)).

### D — Dependency Inversion Principle

Martin'in kitaptaki ifadesi: en esnek sistemler, kaynak kod bağımlılıklarının
yalnızca soyutlamalara işaret ettiği sistemlerdir.

Klasik iki maddelik formül (Martin'in 1990'lardaki yazılarından) şöyledir:

1. Üst seviye modüller alt seviye modüllere bağımlı olmamalı; ikisi de
   soyutlamalara bağımlı olmalı.
2. Soyutlamalar detaylara bağımlı olmamalı; detaylar soyutlamalara bağımlı
   olmalı.

#### Kararlı ve değişken somutluklar

Bu kural kelimesi kelimesine uygulanamaz: `string`, `Date`, `Map` somut
tiplerdir ve her yerde kullanılırlar. Martin'in ayrımı **değişkenlik**
(volatility) üzerinedir. Kaçınılması gereken şey, **sık değişen** somut
modüllere bağımlılıktır. Standart kütüphane kararlıdır; senin geliştirme
aşamasındaki `PaymentService` sınıfın değildir.

Kitaptaki pratik kurallar:

- Değişken somut sınıflara referans verme; interface'e referans ver.
- Değişken somut sınıflardan kalıtım alma.
- Somut fonksiyonları override etme.
- Somut ve değişken bir şeyin adını hiç anma.

Son madde nesne yaratmayı sorunlu hâle getirir: nesneyi yaratmak için
sınıfının adını bilmen gerekir. Kitabın çözümü **Abstract Factory**.
Modern TypeScript'te daha yaygın çözüm, nesneleri tek bir yerde
(composition root, Martin'in deyişiyle **Main** bileşeni) yaratıp
constructor üzerinden enjekte etmektir.

```ts
// ---- application/ports.ts (iç halka: iş kuralının sahibi olduğu port)
export interface Order {
  readonly id: string;
  readonly customerId: string;
  readonly totalKurus: number;
}

export interface OrderRepository {
  save(order: Order): Promise<void>;
}

// ---- application/place-order.ts (iç halka)
export class PlaceOrder {
  constructor(private readonly orders: OrderRepository) {}

  async execute(order: Order): Promise<void> {
    if (order.totalKurus <= 0) throw new Error('empty order');
    await this.orders.save(order);
  }
}

// ---- infrastructure/mongo-order-repository.ts (dış halka: detay)
import type { Collection } from 'mongodb';
import type { Order, OrderRepository } from '../application/ports.js';

export class MongoOrderRepository implements OrderRepository {
  constructor(private readonly col: Collection<Order>) {}

  async save(order: Order): Promise<void> {
    await this.col.insertOne({ ...order }, { maxTimeMS: 2_000 });
  }
}
```

Dikkat edilmesi gereken nokta **interface'in nerede durduğu**. `OrderRepository`
detay tarafında değil, onu kullanan iş kuralının paketinde tanımlı. Interface
adaptörün yanına konursa bağımlılık yine dışarı bakar; isimde "interface"
geçmesi DIP'i sağlamaz.

```mermaid
flowchart LR
  subgraph APP["application (iş kuralı)"]
    PO["PlaceOrder"] --> OR["«interface»<br/>OrderRepository"]
  end
  subgraph INFRA["infrastructure (detay)"]
    MR["MongoOrderRepository"]
  end
  MR -->|"implements"| OR
  PO -.->|"çalışma anında çağrı"| MR
```

Kitaptaki şekilde de aynı fikir bir **eğri çizgi** olarak görünür: çizginin
bir tarafında soyut bileşen (iş kuralları ve interface'ler), diğer tarafında
somut bileşen (implementasyonlar ve onları yaratan `main`). Tüm bağımlılıklar
çizgiyi aynı yönde, somuttan soyuta doğru geçer.

#### Gündelik analoji

Duvardaki priz bir sözleşmedir (Türkiye'de 230 V, F tipi). Laptop adaptörü
prizin arkasındaki kablolamayı bilmez; kablolama değiştiğinde adaptör
etkilenmez. Yeni bir cihaz aldığında da duvarı kırmazsın. Bu benzetmenin
eksik kaldığı yer şu: yazılımda sözleşmeyi kimin tanımladığı önemlidir.
DIP'te sözleşmeyi **kullanan taraf** (iş kuralı) tanımlar.

### SOLID özet tablosu

| Prensip | Tek cümle | Sorulacak soru | Mimari karşılığı |
|---|---|---|---|
| SRP | Bir modül tek bir aktöre karşı sorumludur | Bu modülü kim değiştirmek ister? | CCP, değişim eksenleri |
| OCP | Yeni davranış, mevcut kodu değiştirmeden eklenir | Yeni varyant eklemek neyi değiştirtiyor? | Korunan bileşenlere bağımlılık |
| LSP | Alt tipler sözleşmeyi bozmaz | Kullanan kod implementasyonu ayırt ediyor mu? | Servis sözleşmeleri |
| ISP | Kullanmadığın şeye bağımlı olma | Bu bağımlılığın ne kadarını kullanıyorum? | CRP, ince bağımlılıklar |
| DIP | Değişken somutluklara değil soyutlamalara bağımlı ol | Interface kimin paketinde? | Dependency Rule |

---

## 5. 📦 Bileşen Uyumu: REP, CCP, CRP

### Bileşen nedir?

Kitapta **bileşen** (component) deploy birimidir: Java'da bir jar, .NET'te
bir DLL, Node dünyasında bir npm paketi ya da bir monorepo'daki ayrı
workspace. Martin 12. bölümde bileşenlerin tarihini anlatır: programların
belleğin sabit adreslerine yüklendiği dönemden relocatable binary'lere,
linking loader'lara ve sonunda çalışma anında takılan dinamik kütüphanelere.
Bugün bileşenleri çalışma anında birleştirmek ucuz olduğu için **plugin
mimarisi** sıradan bir seçenektir.

SOLID sınıfları nasıl düzenleyeceğimizi anlatıyordu. Bileşen prensipleri ise
sınıfları **hangi bileşene koyacağımızı** (uyum, cohesion) ve bileşenlerin
**birbirine nasıl bağlanacağını** (bağlılık, coupling) anlatır.

### REP — Reuse/Release Equivalence Principle

> "The granule of reuse is the granule of release." — Robert C. Martin

Yeniden kullanılan şey, sürümlenerek yayınlanan şeyle aynı birim olmalı. Bir
bileşeni yeniden kullanmak isteyen kişi, ona sürüm numarası, sürüm notları ve
"hangi sürüme ne zaman geçeceğime ben karar veririm" güvencesiyle bağlanmak
ister.

İkinci ve daha zayıf anlamı: bir bileşendeki sınıflar ve modüller **tutarlı
bir grup** oluşturmalı. "utils" adlı, birbiriyle ilgisiz yardımcıların
toplandığı bir paket REP'i bozar; kullanıcı hangi sürümde neyin değiştiğini
anlayamaz.

### CCP — Common Closure Principle

Aynı nedenle ve aynı zamanda değişen sınıfları aynı bileşende topla. Farklı
nedenlerle ve farklı zamanlarda değişen sınıfları farklı bileşenlere ayır.

Bu, SRP'nin bileşen seviyesindeki karşılığıdır. Çoğu uygulamada bakım
kolaylığı yeniden kullanımdan daha önemlidir. Bir değişiklik on bileşene
yayılıyorsa on bileşeni yeniden doğrulayıp deploy etmen gerekir. Tek
bileşende kalıyorsa yalnızca onu.

CCP aynı zamanda OCP ile bağlantılıdır: %100 kapalılık mümkün değil, o
yüzden "kapalılık" stratejik olmalı. Aynı türden değişikliklere kapalı olan
sınıfları aynı bileşende toplarsın; o türden bir değişiklik geldiğinde tek
bileşen etkilenir.

### CRP — Common Reuse Principle

Bir bileşenin kullanıcılarını ihtiyaç duymadıkları şeylere bağımlı olmaya
zorlama.

Bir bileşenden tek bir sınıf kullansan bile bileşenin tamamına bağımlısın.
Kullanmadığın bir sınıf değiştiğinde yeni sürüm çıkar ve sen de yeniden test
edip deploy etmek zorunda kalabilirsin. CRP bize neyi **ayırmamız**
gerektiğini söyler: birlikte kullanılmayan sınıflar aynı bileşende durmamalı.

Bu, ISP'nin bileşen seviyesindeki karşılığıdır.

### Gerilim üçgeni

Üç prensip birbiriyle çekişir. REP ve CCP **kapsayıcı** (inclusive)
prensiplerdir; bileşenleri büyütme eğilimindedirler. CRP **dışlayıcı**dır
(exclusive); bileşenleri küçültme eğilimindedir. Kitaptaki üçgende her kenar,
karşısındaki prensipten vazgeçmenin bedelini gösterir:

```mermaid
flowchart TB
  REP(("REP<br/>yeniden kullanım için grupla"))
  CCP(("CCP<br/>bakım için grupla"))
  CRP(("CRP<br/>gereksiz sürümleri önlemek için ayır"))
  REP ---|"CRP'den vazgeçersen:<br/>çok fazla gereksiz sürüm"| CCP
  CCP ---|"REP'ten vazgeçersen:<br/>yeniden kullanmak zor"| CRP
  CRP ---|"CCP'den vazgeçersen:<br/>bir değişiklik çok bileşene dokunur"| REP
```

Martin'in gözlemi: projeler genelde CCP tarafında başlar, çünkü erken
dönemde geliştirme hızı yeniden kullanımdan önemlidir. Proje olgunlaştıkça ve
başka projeler ondan beslenmeye başladıkça denge yeniden kullanıma (REP ve
CRP) doğru kayar. Yani bileşen yapısı **zamanla değişir** ve bu normaldir.
Bileşen yapısı uygulamanın işlevine değil, inşa edilebilirliğine ve bakımına
hizmet eder.

Kendi kodunda karşılığı: tek servisin içinde bileşen = klasör/modül sınırı.
Ortak bir `shared/` klasörüne her şeyi doldurmak CRP'yi bozar; her servisin
kendi kopyasını yazması REP'i ve bakım kolaylığını bozar. Doğru nokta
çoğunlukla "değişim nedenine göre küçük paketler"dir.

---

## 6. 🔗 Bileşen Bağlılığı: ADP, SDP, SAP

### ADP — Acyclic Dependencies Principle

Bileşen bağımlılık grafiğinde döngü olmamalı.

Martin bu bölüme "morning after syndrome" ile girer: akşam çalışan kodunu
bırakıp gidiyorsun, sabah geldiğinde başkası senin bağımlı olduğun bir şeyi
değiştirmiş ve kodun bozulmuş. Çözümlerden biri haftalık entegrasyondu; o da
proje büyüdükçe entegrasyonu haftalar süren bir işe çevirdi. Kalıcı çözüm,
geliştirme ortamını sürümlenen bileşenlere bölmek ve bağımlılık grafiğini
**döngüsüz yönlü graf** (DAG) tutmaktır.

Döngü neden kötü? Döngünün içindeki bütün bileşenler fiilen **tek bir büyük
bileşen** hâline gelir. Birini test etmek, sürümlemek ya da derlemek için
hepsine ihtiyaç duyarsın. Hangi sırayla build edeceğin de belirsizleşir.

Döngüyü kırmanın iki yolu var:

1. **DIP uygula:** Döngüdeki bir bağımlılığı tersine çevir. A, C'deki somut
   sınıfı kullanıyorsa A'nın paketine bir interface koy ve C'nin onu
   implement etmesini sağla.
2. **Yeni bileşen çıkar:** A ve C'nin ikisinin de ihtiyaç duyduğu parçayı
   yeni bir bileşene al; ikisi de ona bağımlı olsun.

```mermaid
flowchart LR
  subgraph CYCLE["Döngü var"]
    direction LR
    A1[orders] --> B1[payments] --> C1[notifications] --> A1
  end
  subgraph FIX1["DIP ile kırıldı"]
    direction LR
    A2[orders] --> B2[payments] --> C2[notifications]
    C2 --> P2["«interface»<br/>OrderLookup"]
    A2 -.->|implements| P2
  end
```

İkinci şekilde `OrderLookup` interface'i `notifications` bileşeninin içinde
durur; `orders` onu implement eder. `notifications → orders` bağımlılığı yok
olur, yerine `orders → notifications` gelir ve döngü kırılır.

Node'da döngüsel `import` bazen çalışma anında `undefined` değerlerle kendini
belli eder. `madge --circular` ya da `dependency-cruiser` gibi araçlar
döngüleri CI'da yakalayabilir.

Martin'in bir uyarısı daha var: bileşen grafiği yukarıdan aşağı
**tasarlanamaz**. Sistem büyüdükçe ve değişim nedenleri belli oldukça ortaya
çıkar. İlk gün çizilen "ideal bileşen şeması" genelde yanlıştır.

### SDP — Stable Dependencies Principle

Bağımlılıklar kararlılık yönünde olmalı.

**Kararlılık** (stability) burada "az değişmek" değil, **değiştirilmesi zor
olmak** demektir. Bir bileşene çok şey bağımlıysa onu değiştirmek pahalıdır,
çünkü her değişiklik bağımlılarını etkiler. Bu bileşen kararlıdır.

Ölçmek için iki sayı:

- **Ca (afferent coupling, fan-in):** Bileşenin dışından, içindeki sınıflara
  bağımlı olan sınıf sayısı. "Bana kaç kişi bağımlı?"
- **Ce (efferent coupling, fan-out):** Bileşenin içinden, dışarıdaki
  sınıflara bağımlı olan sınıf sayısı. "Ben kaç şeye bağımlıyım?"

**Kararsızlık** (instability):

```text
I = Ce / (Ca + Ce)        0 ≤ I ≤ 1
```

- **I = 0:** Maksimum kararlı. Kimseye bağımlı değil, başkaları ona bağımlı.
  Değiştirmek için hiçbir dış neden yok, ama değiştirmek pahalı.
- **I = 1:** Maksimum kararsız. Kimse ona bağımlı değil, o başkalarına
  bağımlı. Değiştirmek ucuz ve sık değişmesi beklenir.

**Örnek hesap:** `pricing` bileşeninin içindeki sınıflara dışarıdan 3 sınıf
bağımlı (Ca = 3). `pricing`'in içinden dışarıya 1 bağımlılık var (Ce = 1).
I = 1 / (3 + 1) = 0,25. Oldukça kararlı.

SDP'nin söylediği: **her bileşenin I değeri, bağımlı olduğu bileşenlerin I
değerinden büyük olmalı.** Bağımlılık okları I'nin azaldığı yöne akmalı.
Kararlı bir bileşen kararsız bir bileşene bağımlı olursa, kararsız
bileşendeki her değişiklik kararlı bileşeni de sallar ve onu değiştirmek
zaten pahalıdır.

```mermaid
flowchart BT
  UI["http-handlers<br/>I = 1,0"] --> UC["use-cases<br/>I = 0,5"]
  DB["mongo-adapter<br/>I = 1,0"] --> UC
  UC --> DOM["domain<br/>I = 0,0"]
```

Bütün bileşenlerin kararlı olması da istenmez: o zaman sistem hiç
değiştirilemez. Değişmesi beklenen bileşenler (UI, adaptörler) kararsız,
değişmemesi gereken politika bileşenleri kararlı olmalı.

### SAP — Stable Abstractions Principle

Bir bileşen, kararlı olduğu ölçüde soyut olmalı.

SDP'nin bir sorunu var: kararlı bileşen değiştirilmesi zor bileşendir. Ama
politika bileşenleri de bazen değişmek zorunda. Bu çelişkiyi OCP çözer:
kararlı bir bileşen **soyutsa** genişletilebilir. Interface'ler ve abstract
sınıflar değişmeden yeni implementasyonlarla genişletilir.

**Soyutluk** (abstractness):

```text
A = Na / Nc               0 ≤ A ≤ 1
Na: bileşendeki abstract sınıf ve interface sayısı
Nc: bileşendeki toplam sınıf sayısı
```

SDP ve SAP birlikte, bileşen seviyesinde DIP'i verir: bağımlılıklar
soyutluk yönünde akar.

### Ana dizi, Zone of Pain ve Zone of Uselessness

A ve I'yı iki eksen olarak çizdiğinde iki ideal köşe çıkar:

- **(I = 0, A = 1):** Maksimum kararlı ve tamamen soyut. Interface
  paketleri.
- **(I = 1, A = 0):** Maksimum kararsız ve tamamen somut. Adaptörler,
  UI kodu.

İki köşe arasındaki doğruya **ana dizi** (main sequence) denir: A + I = 1.
Bileşenlerin hepsi köşelerde olamaz; ama bu doğruya yakın olmaları istenir.
Doğrudan uzak iki bölge vardır:

- **Zone of Pain (0, 0 civarı):** Kararlı ama somut. Çok şey ona bağımlı,
  ama soyut olmadığı için genişletilemez; değiştirmek acı verir. Tipik
  örnek veritabanı şeması: her şey ona bağımlı ve değişmesi zor. İstisna:
  standart kütüphanenin `string` tipi gibi **değişmeyen** (non-volatile)
  bileşenler bu bölgede zararsızdır, çünkü zaten değişmeleri gerekmez.
- **Zone of Uselessness (1, 1 civarı):** Soyut ama kimse ona bağımlı
  değil. Yazılmış ama kullanılmayan soyutlamalar; çoğu zaman artık
  implementasyonu bile kalmamış eski interface'ler.

```mermaid
quadrantChart
  title "A–I grafiği: ana dizi A + I = 1 köşegenidir"
  x-axis "I = 0 (kararlı)" --> "I = 1 (kararsız)"
  y-axis "A = 0 (somut)" --> "A = 1 (soyut)"
  quadrant-1 "Zone of Uselessness"
  quadrant-2 "Kararlı ve soyut: iyi"
  quadrant-3 "Zone of Pain"
  quadrant-4 "Kararsız ve somut: iyi"
  "ports (interface)": [0.1, 0.9]
  "domain": [0.25, 0.7]
  "use-cases": [0.5, 0.5]
  "mongo-adapter": [0.9, 0.1]
  "ortak DB şeması": [0.1, 0.1]
  "kullanılmayan interface": [0.9, 0.9]
```

Köşegen boyunca sıralanan noktalar sağlıklı; sol alt ve sağ üst köşedekiler
sorunlu. Bir bileşenin ana diziye uzaklığı:

```text
D = | A + I − 1 |          0 ≤ D ≤ 1
```

D = 0 bileşen tam ana dizi üzerinde, D = 1 köşelerden birinde demektir.
Martin, D'nin zaman içinde izlenmesini önerir: sürümden sürüme D'si artan
bir bileşen, sorun büyümeden incelenmeli.

#### Kendi kodunda hesaplamak

Metrikler bir tool'dan gelmek zorunda değil. Basit bir bağımlılık listesiyle
I değerini hesaplayabilirsin:

```ts
type Edge = readonly [from: string, to: string];

export function instability(edges: readonly Edge[]): Map<string, number> {
  const ca = new Map<string, number>();
  const ce = new Map<string, number>();
  for (const [from, to] of edges) {
    ce.set(from, (ce.get(from) ?? 0) + 1);
    ca.set(to, (ca.get(to) ?? 0) + 1);
  }
  const names = new Set([...ca.keys(), ...ce.keys()]);
  const out = new Map<string, number>();
  for (const n of names) {
    const out_ = ce.get(n) ?? 0;
    const in_ = ca.get(n) ?? 0;
    out.set(n, out_ / (in_ + out_));
  }
  return out;
}
```

Bu hesap sınıf yerine bileşen düzeyinde kenar sayar, yani kitaptaki tanımın
kaba bir yaklaşımıdır. Trendi görmek için yeterlidir.

Bu metrikleri sayısal hedefe çevirmek tehlikelidir; kusursuz ölçüler
değildirler. Amaç, "şu bileşen neden bu kadar çok şeye
bağımlı ve neden herkes ona bağımlı?" sorusunu sorduran bir sinyal elde
etmektir.

---

## 7. 🧭 Mimari Nedir? Seçenekleri Açık Tutmak

### Mimarinin şekli

Martin'e göre bir sistemin mimarisi, onu inşa edenlerin sisteme verdiği
**şekildir**: bileşenlere bölünüşü, bileşenlerin dizilişi ve birbirleriyle
iletişim biçimi. Bu şeklin amacı sistemin geliştirilmesini, deploy
edilmesini, işletilmesini ve bakımını kolaylaştırmaktır.

Bu kolaylaştırmanın stratejisi kitabın en sık alıntılanan fikirlerinden biri:
mümkün olduğunca çok seçeneği, mümkün olduğunca uzun süre açık tutmak.

Hangi seçenekler? **Detaylara** ait olanlar: hangi veritabanı, hangi web
framework'ü, hangi mesajlaşma sistemi, REST mi gRPC mi. Bunlar iş
kurallarının işini yapmak için gereken araçlardır, iş kuralının kendisi
değil.

### Dört kaygı

| Kaygı | Mimarinin sağlaması gereken |
|---|---|
| **Development** | Ekipler birbirini beklemeden çalışabilmeli. Martin, Conway yasasını hatırlatır: ekip yapısı sistem yapısına yansır. |
| **Deployment** | Sistem tek adımda, el emeği az bir şekilde deploy edilebilmeli. Erken aşamada "mikroservis" kararı deploy'u zorlaştırabilir. |
| **Operation** | Donanım ve altyapı ucuzdur; mimarinin işletmeye katkısı, sistemin ne yaptığını (use case'leri) görünür kılmaktır. |
| **Maintenance** | En pahalı kaygı. Bir değişikliğin nereye dokunacağını bulmak ve kırılma riskini almak. |

### Independence: katmanlara ve use case'lere göre ayırmak

Martin iki eksende ayırma önerir:

- **Yatay katmanlar:** UI, uygulamaya özgü iş kuralları, uygulamadan
  bağımsız iş kuralları, veritabanı. Farklı nedenlerle değişirler.
- **Dikey dilimler:** Use case'ler. "Sipariş ekle" ile "sipariş sil" farklı
  hızlarda ve farklı nedenlerle değişir.

İkisi birlikte bir ızgara oluşturur: her use case UI'ın, iş kurallarının ve
veritabanının küçük birer parçasını kullanır.

```mermaid
flowchart TB
  subgraph UCA["Use case: sipariş ver"]
    direction TB
    A1["UI parçası"] --> A2["iş kuralı"] --> A3["DB parçası"]
  end
  subgraph UCB["Use case: siparişi iptal et"]
    direction TB
    B1["UI parçası"] --> B2["iş kuralı"] --> B3["DB parçası"]
  end
  subgraph UCC["Use case: fatura raporu"]
    direction TB
    C1["UI parçası"] --> C2["iş kuralı"] --> C3["DB parçası"]
  end
```

### Gerçek tekrar ve kazara tekrar

Ayırmanın önündeki en büyük psikolojik engel tekrardan korkmaktır. Martin
burada önemli bir ayrım yapar:

- **Gerçek tekrar:** İki kod parçası aynı nedenle ve aynı anda değişir. Biri
  değişince diğerini de değiştirmek gerekir. Bunu birleştirmek doğrudur.
- **Kazara tekrar:** İki kod parçası bugün aynı görünür ama farklı
  nedenlerle değişir. Birleştirirsen, bir gün biri değişmesi gerektiğinde
  diğerini de bozar ya da araya `if` eklenir.

Örnek: "sipariş listesi" ekranı ile "sipariş CSV export"u bugün aynı alanları
gösteriyor olabilir. Ama biri ürün ekibinin, diğeri finansın isteğiyle
değişir. Aynı formatter'ı paylaşmaları ilk değişiklikte sorun olur.

### Ayırma modları

Martin aynı ayrımın üç seviyede yapılabileceğini söyler:

1. **Kaynak seviyesi:** Modüller aynı process'te çalışır, fonksiyon
   çağrısıyla konuşur. Monolith.
2. **Deploy seviyesi:** Bileşenler ayrı deploy edilebilir birimlerdir (jar,
   DLL, paket) ama aynı process'te çalışabilir.
3. **Servis seviyesi:** Bileşenler ayrı process'ler ya da makinelerdir, ağ
   üzerinden konuşur.

Martin'in önerisi: başlangıçta hangisinin gerekeceğini bilmek zordur. Kaynak
seviyesinde ayrılmış ama gerektiğinde deploy ya da servis seviyesine
taşınabilecek bir yapı kur. Ve tersini de unutma: servis seviyesine taşınmış
bir şey gerekirse geri monolith'e de dönebilmeli.

---

## 8. 🧱 Sınırlar: Çizgi Çekmek ve Sınırın Anatomisi

### Sınır neden çizilir?

Sınır (boundary), yazılım elemanlarını birbirinden ayıran ve birinin
diğerini bilmesini engelleyen çizgidir. Martin'e göre sınırların amacı
**erken verilen kararların** iş kurallarını kirletmesini önlemektir.
Projelerin çoğunu yavaşlatan şey, sistemin kullanım amacıyla ilgisi olmayan
kararlara erken bağlanmaktır: framework, veritabanı, uygulama sunucusu.

### FitNesse hikâyesi

Martin ve oğlu Micah, 2001'de FitNesse adlı bir wiki tabanlı test aracı
yazmaya başladı. Bir veritabanına ihtiyaçları olacağını biliyorlardı ama
seçimi ertelediler. Wiki sayfalarına erişimi bir `WikiPage` interface'inin
arkasına aldılar. İlk implementasyon bellekte çalışıyordu ve testlerin hepsi
bununla koştu. Sonra dosya sistemine yazan bir implementasyon eklediler ve bu
uzun süre yetti. Veritabanı kararı, iş kurallarının hiçbirine dokunmadan
ertelenebildi.

Bu hikâyenin dersi "veritabanı kullanma" değil. Ders şu: **iş kurallarını
veritabanını bilmeden yazabiliyorsan, veritabanı kararını gerçek veriyle
alabilirsin.**

### Hangi çizgiyi, nereye?

Çizgileri **önemli olan** ile **önemsiz olan** arasına çekersin. GUI iş
kuralları için önemsizdir, o yüzden arada bir sınır vardır. Veritabanı da
öyle. Bu ilişkiye **plugin mimarisi** denir: iş kuralları çekirdektir; GUI ve
veritabanı ona takılan plugin'lerdir.

```mermaid
flowchart LR
  GUI["GUI"] --> BR["İş kuralları"]
  DBA["Veritabanı erişimi"] --> BR
  BR -->|"tanımlar"| DI["«interface»<br/>DatabaseInterface"]
  DBA -->|"implements"| DI
```

Ok yönü kritik: GUI ve veritabanı erişimi iş kurallarını bilir, iş kuralları
onları bilmez. Böylece biri değiştiğinde iş kuralları etkilenmez.

Bu SRP'nin mimari ölçekteki uygulamasıdır: sistemi, farklı nedenlerle
değişen parçalara ayırırsın ve bağımlılıkları değişmeyen tarafa doğru
yönlendirirsin.

### Sınırın anatomisi

Martin sınırın çalışma anındaki biçimlerini en ucuzdan en pahalıya sıralar:

| Sınır türü | Nasıl geçilir | Maliyet | Not |
|---|---|---|---|
| **Kaynak seviyesi (monolith)** | Fonksiyon çağrısı | Çok düşük | Tek deploy birimi; disiplin tamamen kaynak koddaki bağımlılık yönüne dayanır |
| **Deploy bileşeni** | Fonksiyon çağrısı (dinamik link) | Düşük | jar/DLL/paket; ayrı sürümlenir ama aynı process'te çalışır |
| **Thread** | — | — | Martin'e göre thread bir mimari sınır değil, iş zamanlama biçimidir |
| **Yerel process** | Soket, pipe, paylaşımlı bellek | Orta | İşletim sistemi bağlam değişimi; iletişim sık olmamalı |
| **Servis** | Ağ (HTTP, gRPC, kuyruk) | Yüksek | Gecikme, hata, serileştirme; sohbet (chatty) arayüzlerden kaçın |

Her türde aynı kural geçerlidir: düşük seviyeli taraf (detay) yüksek
seviyeli tarafa (politika) bağımlı olur, tersi olmaz.

Servis sınırında bu kural kaynak kod yerine **sözleşme** üzerinden işler.
Örneğin sipariş servisi bir olay yayınlar, bildirim servisi onu dinler.
Sözleşmenin sahibi olayı üreten taraftır; dinleyen taraf ona uyar.

Ağ sınırının bedeli kodda görünmelidir. Her uzak çağrının bir zaman aşımı
olmalı ve yalnızca idempotent işlemler yeniden denenmeli:

```ts
export async function fetchStock(
  baseUrl: string,
  sku: string,
): Promise<number> {
  const res = await fetch(`${baseUrl}/stock/${encodeURIComponent(sku)}`, {
    signal: AbortSignal.timeout(1_500), // ağ sınırı: her çağrıya süre
  });
  if (!res.ok) throw new Error(`stock service ${res.status}`);
  const body = (await res.json()) as { available: number };
  return body.available;
}
```

---

## 9. 📐 Politika, Seviye ve İş Kuralları

### Politika ve seviye

Bir yazılım sistemi bir **politika** (policy) ifadesidir: girdileri çıktılara
nasıl dönüştüreceğini anlatan kurallar. Politikalar farklı seviyelerde durur.

Martin **seviye**yi (level) şöyle tanımlar: bir politikanın sistemin girdi
ve çıktılarına uzaklığı. Girdi ve çıktıdan ne kadar uzaksa, seviyesi o kadar
yüksektir.

Kitaptaki örnek basit bir şifreleme programı: karakter okuyan, bir tabloya
göre dönüştüren ve yazan bir program. Dönüştürme kuralı en yüksek seviyedir;
okuma ve yazma alt seviyedir. Doğru tasarımda okuma ve yazma, dönüştürme
kuralına bağımlıdır; dönüştürme kuralı ise klavyeyi ya da dosyayı bilmez.

Bunun sonucu: **yüksek seviyeli politikalar daha seyrek ve daha önemli
nedenlerle değişir.** Düşük seviyeli politikalar (I/O formatı, protokol)
daha sık ve daha önemsiz nedenlerle değişir. Bağımlılıkları seviyeye göre
düzenlemek, sık değişen şeyin seyrek değişen şeyi sarsmasını engeller.

### Entity: kritik iş kuralları

Martin **kritik iş kuralı** (critical business rule) ile **kritik iş verisi**
(critical business data) kavramlarını ayırır. Kritik iş kuralı, sistem hiç
olmasaydı da işletmenin para kazanmak ya da korumak için uygulayacağı
kuraldır. Örneğin bir bankanın kredi faizi hesaplaması: bunu kâğıt kalemle
de yapsalardı aynı kuralı uygularlardı.

Kritik iş kuralı ile onun ihtiyaç duyduğu veri bir araya geldiğinde
**Entity** olur. Entity'nin TypeScript'te sınıf olması zorunlu değildir; bir
veri yapısı ve onu işleyen saf fonksiyonlar da aynı rolü görür. Önemli olan,
entity'nin veritabanını, UI'ı ve framework'ü bilmemesidir.

```ts
// domain/loan.ts — framework yok, I/O yok.
export interface Loan {
  readonly principalKurus: number;
  readonly annualRatePct: number;
  readonly months: number;
}

export function monthlyPaymentKurus(loan: Loan): number {
  const r = loan.annualRatePct / 100 / 12;
  if (r === 0) return Math.round(loan.principalKurus / loan.months);
  const f = (1 + r) ** loan.months;
  return Math.round((loan.principalKurus * r * f) / (f - 1));
}
```

### Use case: uygulamaya özgü kurallar

**Use case**, otomatikleştirilmiş bir sistemin **nasıl kullanıldığını**
anlatır: kullanıcıdan hangi girdiyi alır, hangi entity kurallarını hangi
sırayla çağırır, kullanıcıya ne döner. Örneğin "yeni kredi başvurusu
oluştur": önce müşteri bilgileri toplanır ve doğrulanır, kredi skoru belli
bir eşiğin altındaysa başvuru sonraki adıma geçmez.

Use case'ler entity'lere bağımlıdır, entity'ler use case'leri bilmez.
Entity'ler birçok uygulamada kullanılabilecek genellikte kurallardır; use
case'ler ise tek bir uygulamaya özgüdür.

Use case UI'ı tarif etmez. "Butona basınca" ya da "HTTP POST gelince" gibi
ifadeler use case'te yer almaz. Use case'in girdisi ve çıktısı **request
model** ve **response model** adlı basit veri yapılarıdır. Bunlar HTTP
request'ini ya da entity nesnesini taşımamalıdır:

- HTTP tipini taşırsan, use case web'e bağımlı olur.
- Entity'yi taşırsan, entity ile API sözleşmesi aynı nesne olur ve ikisi
  farklı nedenlerle değişir. Bu SRP ihlalidir.

---

## 10. 🏠 Screaming Architecture

### Plan neyi anlatıyor?

Bir binanın planına baktığında ne tür bir bina olduğunu anlarsın: yatak
odaları ve mutfak varsa ev, okuma salonları ve raflar varsa kütüphane.
Planın kendisi binanın amacını "haykırır".

Martin aynı soruyu kod tabanına sorar: üst seviye klasör yapısına
baktığında ne görüyorsun? `controllers/`, `models/`, `views/`, `routes/`
görüyorsan sistem sana "ben bir Express (ya da Rails, Spring) uygulamasıyım"
diye bağırıyordur. Ama sistemin ne iş yaptığını söylemiyordur.

İyi bir mimari **use case'leri** haykırır: bir sağlık sistemi ise klasör
yapısına bakan kişi ilk önce hasta, randevu, reçete kavramlarını görmeli.

```text
# Framework haykırıyor          # Domain haykırıyor
src/                            src/
  controllers/                    orders/
  models/                           place-order.ts
  routes/                           cancel-order.ts
  services/                         order.ts
  repositories/                   payments/
  utils/                            capture-payment.ts
                                  shipping/
                                    quote-shipping.ts
```

### Framework bir araçtır

Martin'e göre framework mimarinin kendisi değil, kullandığın bir araçtır.
Framework'ü önce seçip mimariyi ona göre şekillendirmek, aracı amaç hâline
getirir. Mimari, use case'leri framework'ten bağımsız anlatabilmeli.

**Test edilebilirlik testi:** Use case'lerini web sunucusunu, veritabanını
ve framework'ü ayağa kaldırmadan unit test ile çalıştırabiliyor musun?
Cevap evetse mimarin use case'leri merkezde tutuyordur.

Bir not: screaming architecture klasör isimleriyle sınırlı değil. Klasörlerin
domain'e göre adlandırılması, içerideki bağımlılık yönü yanlışsa hiçbir şey
kazandırmaz. Klasör yapısı ile bağımlılık yapısı arasındaki ilişkiyi
[Bölüm 16](#16--eksik-bölüm-kodu-paketlemek) ayrıntılı anlatıyor.

---

## 11. 🎯 Clean Architecture: Daireler ve Bağımlılık Kuralı

### Ortak fikir

Martin, 2012 tarihli blog yazısında ve kitabın 22. bölümünde, kendinden
önceki birkaç mimariyi aynı fikrin varyasyonları olarak sayar:

- **Hexagonal Architecture** (Ports and Adapters) — Alistair Cockburn;
  Steve Freeman ve Nat Pryce'ın *Growing Object-Oriented Software, Guided by
  Tests* kitabında da benimsendi.
- **DCI** (Data, Context, Interaction) — James Coplien ve Trygve Reenskaug.
- **BCE** (Boundary, Control, Entity) — Ivar Jacobson, *Object-Oriented
  Software Engineering* (1992).
- Blog yazısında ayrıca Jeffrey Palermo'nun **Onion Architecture**'ı.

Hepsinin amacı aynı: **kaygıların ayrılması** (separation of concerns),
yani sistemi en az bir iş kuralları katmanı ve bir arayüz katmanı olarak
ayırmak. Bu ayrımla ortaya çıkan sistemlerin ortak özellikleri:

1. **Framework'ten bağımsız:** Framework bir araç olarak kullanılır,
   sistem onun kısıtlarına sıkıştırılmaz.
2. **Test edilebilir:** İş kuralları UI, veritabanı, web sunucusu ya da
   başka bir dış öğe olmadan test edilebilir.
3. **UI'dan bağımsız:** Web arayüzü, iş kuralları değişmeden bir konsol
   arayüzüyle değiştirilebilir.
4. **Veritabanından bağımsız:** Oracle ya da SQL Server, Mongo ya da
   CouchDB'yle değiştirilebilir. İş kuralları veritabanına bağlı değildir.
5. **Dış ajanslardan bağımsız:** İş kuralları dış dünya hakkında hiçbir şey
   bilmez.

### Daireler

```mermaid
flowchart TB
  subgraph FD["Frameworks & Drivers — web, DB, UI, cihazlar, dış arayüzler"]
    direction TB
    subgraph IA["Interface Adapters — controller, presenter, gateway"]
      direction TB
      subgraph UC["Use Cases — Application Business Rules"]
        direction TB
        subgraph EN["Entities — Enterprise Business Rules"]
          E1["Order, Money, Loan"]
        end
      end
    end
  end
```

İçten dışa:

**1. Entities (Enterprise Business Rules).** Kurumun kritik iş kurallarını
taşır. Bir kurumda birden fazla uygulama varsa, hepsinin kullanabileceği
kurallardır. Tek bir uygulama yazıyorsan, uygulamanın en genel ve en üst
seviyeli kurallarıdır. Sayfalama, güvenlik ya da veritabanı değişikliği gibi
operasyonel bir değişiklik bunları etkilememelidir.

**2. Use Cases (Application Business Rules).** Uygulamaya özgü kurallar.
Verinin entity'lere girişini ve çıkışını yönetir, entity'leri kendi
kurallarını uygulamaya yönlendirir. Bu katmandaki değişiklik entity'leri
etkilemez; veritabanı, UI ya da framework değişikliği de bu katmanı
etkilememelidir. Uygulamanın işleyişindeki bir değişiklik ise bu katmanı
değiştirir.

**3. Interface Adapters.** Use case ve entity'lerin işine en uygun formattaki
veriyi, dış dünyanın (veritabanı, web) işine en uygun formata dönüştüren
adaptörler. Controller'lar, presenter'lar ve gateway'ler buradadır. Bu
dairenin içindeki (use case ve entity) hiçbir kod veritabanını bilmez.
Veritabanı SQL kullanıyorsa bütün SQL bu dairede kalır, daha içeri girmez.

**4. Frameworks & Drivers.** Framework'ler ve araçlar: veritabanı, web
framework'ü, HTTP sunucusu. Genelde burada çok az kod yazarsın; yazdığın kod
çoğunlukla bir sonraki iç daireyle konuşan yapıştırıcıdır. Detaylar burada
yaşar ve dışarıda kaldıkları sürece zarar veremezler.

**Sadece dört daire mi?** Hayır. Martin açıkça şematik olduğunu söyler;
daha fazla daireye ihtiyaç duyabilirsin. Değişmeyen tek şey kuraldır.

### Bağımlılık Kuralı (Dependency Rule)

> "Source code dependencies must point only inward, toward higher-level
> policies." — Robert C. Martin

İç dairedeki hiçbir şey dış dairedeki herhangi bir şeyin adını bilemez:
fonksiyon, sınıf, değişken, veri formatı. Dış dairedeki bir framework'ün
ürettiği bir veri formatı (örneğin bir ORM'in döndüğü satır nesnesi) iç
daireye sızmamalıdır.

```mermaid
flowchart LR
  FD2["Frameworks & Drivers"] --> IA2["Interface Adapters"]
  IA2 --> UC2["Use Cases"]
  UC2 --> EN2["Entities"]
  EN2 -. "asla" .-> UC2
  UC2 -. "asla" .-> IA2
```

Düz oklar izin verilen kaynak kod bağımlılığı. Kesikli oklar yasak olan
yönü gösteriyor: entity use case'i, use case controller'ı `import` etmez.

### Sınırları geçmek: kontrol akışı dışarı, bağımlılık içeri

Burada ilk bakışta bir çelişki var. Use case işini bitirince sonucu
**presenter**'a vermeli; presenter dış dairede. Kontrol akışı içeriden
dışarıya gidiyor. Ama bağımlılık kuralı use case'in presenter'ı bilmesini
yasaklıyor.

Çözüm yine DIP. Use case, kendi dairesinde bir **output port** interface'i
tanımlar ve onu çağırır. Presenter dış dairede bu interface'i implement eder.

```mermaid
flowchart LR
  subgraph IAX["Interface Adapters"]
    CTRL["Controller"]
    PRES["Presenter"]
  end
  subgraph UCX["Use Cases"]
    IP["«interface»<br/>Input Port"]
    INT["Interactor"]
    OP["«interface»<br/>Output Port"]
  end
  CTRL -->|"import eder"| IP
  INT -->|"implements"| IP
  INT -->|"import eder"| OP
  PRES -->|"implements"| OP
  CTRL -. "1. çağrı" .-> INT
  INT -. "2. çağrı" .-> PRES
```

Kesikli oklar çalışma anındaki kontrol akışı: controller → interactor →
presenter, yani içeri girip tekrar dışarı çıkıyor. Düz oklar kaynak kod
bağımlılıkları: hepsi içeri, use case dairesine bakıyor. Kontrol akışı ile
bağımlılık yönü **birbirinden bağımsızlaştırıldı**.

### Sınırdan hangi veri geçer?

Sınırı geçen veri **basit, yalıtılmış veri yapıları** olmalı: düz
struct/DTO, fonksiyon argümanları, basit bir map. Martin iki şeyi özellikle
yasaklar:

- **Entity nesnesini sınırın dışına taşımak.** Entity'nin şekli API
  sözleşmesine dönüşür.
- **Veritabanı satırını içeri taşımak.** Birçok ORM sorgu sonucunu kolay
  bir veri yapısı olarak döner (Martin'in örneğinde `RowStructure`). Bunu
  use case'e geçirirsen use case veritabanı formatını bilir; bağımlılık
  kuralı bozulur.

Veri her zaman **iç dairenin işine en uygun biçimde** sınırı geçer.

### Tipik senaryo

Kitaptaki tipik senaryonun bir web isteği için hâli:

```mermaid
sequenceDiagram
  autonumber
  participant W as Web framework
  participant C as Controller
  participant I as Interactor (use case)
  participant G as Gateway (port)
  participant E as Entity
  participant P as Presenter
  participant V as View
  W->>C: HTTP isteği
  C->>I: Input Data (request model)
  I->>G: veri iste (port üzerinden)
  G-->>I: düz veri
  I->>E: iş kuralını uygula
  E-->>I: sonuç
  I->>P: Output Data (response model)
  P->>V: View Model (sadece string ve bayraklar)
  V-->>W: HTTP yanıtı
```

Burada üç farklı veri yapısı var ve hepsi farklıdır:

| Veri | Kim tanımlar | Ne taşır |
|---|---|---|
| Input Data | Use case dairesi | Use case'in ihtiyaç duyduğu ham girdi |
| Output Data | Use case dairesi | İş sonucunun yapılandırılmış hâli (sayılar, tarihler) |
| View Model | Interface adapter dairesi | Ekrana hazır değerler (formatlanmış string, renk, görünürlük bayrakları) |

Kodda bu senaryonun tamamı [Bölüm 17](#17--uçtan-uca-örnek-sipariş-servisi)'de.

---

## 12. 🙇 Presenter'lar ve Humble Object

### Humble Object pattern

Gerard Meszaros'un *xUnit Test Patterns* (2007) kitabında tanımladığı bir
kalıp. Amaç, test etmesi zor davranışı test etmesi kolay davranıştan
ayırmaktır. Bir modülü ikiye bölersin:

- **Humble (alçakgönüllü) kısım:** Test etmesi zor olan tarafla temas eder
  (ekran, ağ, veritabanı), ama içinde karar yoktur. O kadar basittir ki
  test edilmese de olur.
- **Test edilebilir kısım:** Bütün kararları verir; dış dünyayla temas
  etmez.

### Presenter ve View

GUI'nin ekrandaki görüntüsünü unit test ile doğrulamak zordur. Martin'in
çözümü: view humble'dır, presenter test edilebilir.

- **Presenter**, uygulamadan gelen veriyi alır ve ekranda gösterilecek her
  şeyi hazırlar: tarih formatını, para birimini, negatif bakiyenin kırmızı
  olup olmayacağını, bir butonun aktif olup olmayacağını. Sonucu **View
  Model**'e koyar.
- **View**, View Model'deki değerleri ekrana koymaktan başka hiçbir şey
  yapmaz.

```ts
export interface OrderSummary {
  readonly id: string;
  readonly totalKurus: number;
  readonly status: 'draft' | 'confirmed' | 'cancelled';
  readonly itemCount: number;
}

export interface OrderViewModel {
  readonly id: string;
  readonly total: string;
  readonly statusLabel: string;
  readonly statusTone: 'positive' | 'neutral' | 'negative';
  readonly canCancel: boolean;
}

const money = new Intl.NumberFormat('tr-TR', {
  style: 'currency',
  currency: 'TRY',
});

const labels = {
  draft: 'Taslak',
  confirmed: 'Onaylandı',
  cancelled: 'İptal edildi',
} as const;

// Bütün kararlar burada: saf fonksiyon, I/O yok.
export function presentOrder(o: OrderSummary): OrderViewModel {
  return {
    id: o.id,
    total: money.format(o.totalKurus / 100),
    statusLabel: labels[o.status],
    statusTone: o.status === 'cancelled' ? 'negative'
      : o.status === 'confirmed' ? 'positive' : 'neutral',
    canCancel: o.status !== 'cancelled',
  };
}
```

Test, ekran olmadan koşar:

```ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { presentOrder } from './present-order.js';

test('iptal edilmiş sipariş iptal edilemez ve negatif tonda', () => {
  const vm = presentOrder({
    id: 'o1', totalKurus: 150_000, status: 'cancelled', itemCount: 2,
  });
  assert.equal(vm.canCancel, false);
  assert.equal(vm.statusTone, 'negative');
});
```

View (HTML şablonu, React bileşeni, mobil ekran) yalnızca `vm.total`,
`vm.statusLabel` ve `vm.canCancel` değerlerini yerleştirir. İçinde `if
(status === 'cancelled')` gibi bir karar yoktur.

### Mimarideki diğer humble object'ler

Martin, sınırların çoğunda bu kalıbın kendiliğinden belirdiğini söyler:

| Sınır | Humble taraf | Test edilebilir taraf |
|---|---|---|
| UI | View | Presenter |
| Veritabanı | Gateway implementasyonu (SQL, Mongo sorgusu) | Use case (interactor) |
| Dış servis | Servis istemcisi (HTTP çağrısı) | Çağrının sonucunu yorumlayan kural |
| Mesaj kuyruğu | Consumer (mesajı alıp parse eden) | Handler'ın çağırdığı use case |

**Gateway'ler:** Use case ile veritabanı arasındaki interface'ler gateway'dir.
Use case dairesinde tanımlanır, veritabanı katmanında implement edilir.
Implementasyon humble'dır: sorguyu çalıştırır, sonucu düz veriye çevirir.
Use case ise humble değildir; uygulamaya özgü kuralları taşır. Bu sayede use
case'i gateway'in in-memory bir sahtesiyle test edebilirsin.

**ORM'ler:** Martin "Object Relational Mapper" adının yanıltıcı olduğunu
söyler, çünkü nesneler veri yapısı değildir; dışarıdan bakan biri nesnenin
yalnızca public metodlarını görür. ORM'ler aslında veritabanından veri
yapısı dolduran **data mapper**'lardır. Hangi dairede durur? Veritabanı
katmanında. Gateway interface'i ile veritabanı arasında bir humble object
olarak.

---

## 13. 🪜 Kısmi Sınırlar, Katmanlar ve Main

### Partial boundaries: tam sınırın ucuz akrabaları

Tam bir mimari sınır pahalıdır: iki tarafta input/output port interface'leri,
iki tarafa ait veri yapıları, bağımsız derleme ve deploy için ayrı bileşen
yönetimi. Bazen bu sınırın ileride gerekeceğini düşünürsün ama bugün
bedelini ödemek istemezsin. YAGNI ile "sonra eklemek çok pahalı olur" kaygısı
çatışır. Martin üç ara çözüm sunar:

**1. Son adımı atlamak.** Sınırın iki tarafını bağımsız bileşenler gibi
tasarla: interface'ler, ayrı veri yapıları, bağımlılık yönü doğru. Ama ikisini
**aynı bileşende** derle ve deploy et. Kod tam sınır kadar emek ister, ama
ayrı sürüm yönetimi yükü yoktur. Kitapta FitNesse'in web sunucusu bileşeni
için bu yapıldığı ve zamanla ayrımın zayıfladığı anlatılır: kimse ayrı
kullanmayınca bağımlılıklar sızmaya başlar.

**2. Tek boyutlu sınır (Strategy).** Tam sınırda iki yönlü interface vardır.
Kısmi sınırda yalnızca bir taraf bir interface'e bağımlıdır:

```mermaid
flowchart LR
  CL["Client (use case)"] -->|"import eder"| SB["«interface»<br/>ServiceBoundary"]
  SI["ServiceImpl"] -->|"implements"| SB
  CL -. "bu yönde arka kapı mümkün" .-> SI
```

Ayrım yalnızca disiplinle korunur; geliştiricinin `ServiceImpl`'i doğrudan
`import` etmesini engelleyen bir şey yoktur.

**3. Facade.** Daha da ucuz: bir Facade sınıfı bütün servisleri metod olarak
listeler ve çağrıları ilgili sınıflara iletir. DIP bile yoktur; client
Facade üzerinden dolaylı olarak bütün servis sınıflarına bağımlıdır. Ama
sınırın nereye çizileceği belli olur ve ileride tam sınıra çevirmek
kolaylaşır.

TypeScript'te bu üç seviyenin karşılığı:

| Seviye | TypeScript / Node karşılığı |
|---|---|
| Tam sınır | Ayrı workspace paketi, `package.json` `exports` ile sınırlı public API, port interface'leri |
| Son adım atlanmış | Aynı paket, ayrı klasör, port interface'leri, `index.ts` dışından `import` yasak (lint kuralı) |
| Strategy | Tek bir interface ve constructor injection |
| Facade | `orders/index.ts` her şeyi düz fonksiyonlar olarak dışarı açar |

### Layers and Boundaries: sınır nerede gerekir?

Martin 25. bölümde basit bir metin oyunu (Hunt the Wumpus) üzerinden şunu
gösterir: üç bileşenli görünen basit bir sistemde bile birden fazla değişim
ekseni vardır. Dil (İngilizce, İspanyolca), iletişim kanalı (konsol, SMS),
veri saklama (dosya, bulut). Her eksen bir potansiyel sınırdır. Hepsine tam
sınır çizersen sistem aşırı mühendislik olur; hiçbirine çizmezsen sonradan
eklemek pahalı olur.

Martin'in önerdiği tutum: mimar sistemi **izler**. Bir sınırın eksikliği ilk
kez sürtünme yarattığında (aynı yerde tekrarlayan değişiklikler, bir
değişikliğin ilgisiz yerleri kırması), sınırın maliyetini ve eksikliğinin
maliyetini tartar ve sınırı **o zaman** ekler. Bu bir kerelik bir karar
değil, sürekli bir dikkat işidir.

Bu, "her projeye ilk günden dört katman" yaklaşımının tam tersidir ve
kitabın en az alıntılanan ama en önemli tavsiyelerinden biridir.

### The Main Component

Her sistemde en az bir bileşen bütün diğerlerini yaratır, birbirine bağlar
ve kontrolü onlara devreder. Martin bunu **Main** diye adlandırır ve "en kirli
bileşen" olarak tarif eder: fabrikaları, stratejileri, ortam ayarlarını,
framework kurulumunu bilir. Kimse ona bağımlı değildir.

Mark Seemann'ın dependency injection literatüründe aynı yere **composition
root** denir. Uygulamanın tek bir noktasında bütün bağımlılık grafiği kurulur;
kodun geri kalanı yalnızca constructor parametrelerini görür.

Main'i bir plugin gibi düşün: geliştirme, test ve production için farklı
`main`'ler olabilir. Aynı use case'ler, farklı adaptörlerle bağlanır.

```mermaid
flowchart BT
  MAIN["main.ts<br/>her şeyi bilir"] --> CTRL["controllers"]
  MAIN --> UC["use cases"]
  MAIN --> ADP["mongo / http adaptörleri"]
  CTRL --> UC
  ADP --> UC
  UC --> EN["entities"]
```

---

## 14. 🌐 Servisler, Test Sınırı ve Gömülü Sistemler

### Services: Great and Small

Martin'e göre servisler kendi başlarına bir mimari değildir. Sistemin
mimarisini belirleyen şey, yüksek seviyeli politikayı alt seviye detaydan
ayıran ve bağımlılık kuralına uyan sınırlardır. Servisler ise yalnızca
process ve ağ seviyesinde fonksiyon çağrılarıdır. Bir servis mimari açıdan
önemli olabilir de olmayabilir de.

Kitap servislere atfedilen iki faydayı sorgular:

- **"Servisler birbirinden ayrıktır" yanılgısı.** Ayrı process'te çalışmak,
  değişkenlerini paylaşmamak anlamında ayrık olmayı sağlar. Ama iki servis
  aynı veri yapısına bağlıysa (paylaşılan bir kayıt formatı, aynı veritabanı
  tablosu) o yapıya bir alan eklemek ikisini birden değiştirir.
- **"Bağımsız geliştirme ve deploy" yanılgısı.** Büyük kurumsal sistemler
  monolith'ler ve bileşen tabanlı sistemlerle de ölçeklenebilir. Ve veri ya
  da davranış ile bağlı servisler, deploy'larını koordine etmek zorundadır.

Kitaptaki **kedi problemi:** Bir taksi toplayıcı sistem bir dizi servisten
oluşuyor. İş birimi "kedi teslimatı" adlı yeni bir özellik istiyor: bazı
sürücüler kedi taşımayı kabul etmeyebilir, bazı yolcular kediye alerjik
olabilir. Bu özellik servislerin neredeyse hepsine dokunuyor. Servisler
fonksiyonel bölünmeye göre ayrıldığı için yeni bir özellik eksenine kapalı
değil.

Çözüm servis sayısında değil, servislerin **içindeki** yapıda: her servis
içinde SOLID ve plugin mantığıyla tasarlanırsa, yeni özellik mevcut
sınıfların yanına eklenen yeni bileşenlerle karşılanabilir. Martin'e göre
servisler ölçeklenme ve deploy açısından yararlı olabilir, ama mimariyi
belirleyen şey servislerin içindeki ve arasındaki bileşen sınırlarıdır.

Mikroservis kararının diğer yüzü için
[Building Microservices rehberi](building-microservices-turkce.md) ve
[Software Architecture: The Hard Parts rehberi](software-architecture-hard-parts-turkce.md)
iyi tamamlayıcılardır.

### The Test Boundary

Martin'e göre testler de sistemin parçasıdır ve **en dış daire**dir. Hiçbir
şey testlere bağımlı değildir; testler her şeye bağımlı olabilir. Test
kodu production'a deploy edilmez ama mimarinin kurallarına tabidir.

Asıl sorun **kırılgan testler** (fragile tests problem). Testler GUI'ye ya da
iç yapıya sıkı bağlıysa, küçük bir değişiklik yüzlerce testi kırar.
Geliştiriciler de bir süre sonra yapıyı değiştirmekten kaçınır. Testler,
yapıyı korumak yerine yapıyı dondurmaya başlar.

Martin'in önerisi: testler için ayrı bir **test API**'si tasarla. Bu API,
uygulamanın iş kurallarına doğrudan erişir; güvenlik ve UI gibi pahalı
katmanları atlayabilir. Testlerin iç yapıya değil bu API'ye bağlı olması,
yapının testleri kırmadan değişebilmesini sağlar.

Burada bir not düşmek gerekir: "in-memory fake'lerle use case testi" hızlıdır,
ama gerçek veritabanının davranışını (index'ler, unique ihlali, transaction
semantiği, sorgu planı) test etmez. Sağlıklı bir strateji ikisini birden
kullanır: use case'ler için hızlı testler, adaptörler için gerçek altyapıyla
(örneğin Testcontainers ile ayağa kalkan Mongo veya Postgres) integration
testler. Bu konuda [Unit Testing rehberi](../kod-kalitesi/unit-testing-turkce.md)
ayrıntılı bir çerçeve sunar.

### Clean Embedded Architecture

29. bölüm gömülü sistemler için aynı fikri uygular. Martin donanıma bağlı
kodu (**firmware**) donanımdan bağımsız koddan (**software**) ayırmayı ister.
Donanım değiştiğinde yazılımın tamamının yeniden yazılması, sınırların
eksikliğinin sonucudur.

Önerilen katmanlar: **HAL** (Hardware Abstraction Layer), donanımı bir
interface'in arkasına alır; **OSAL** (Operating System Abstraction Layer),
işletim sistemini. Böylece iş kuralları masaüstünde, gerçek donanım olmadan
test edilebilir. Backend geliştiricisi için ders aynıdır: bulut sağlayıcının
SDK'sı da bir "donanım"dır ve iş kurallarına sızmamalıdır.

---

## 15. 🔩 Detaylar: Veritabanı, Web, Framework

### Veritabanı bir detaydır

Bu bölümün en çok tartışılan cümlesi budur ve en çok yanlış okunan cümlesi
de. Martin'in ayrımı şu:

- **Verinin organizasyonu**, yani veri modeli, mimari açıdan önemlidir.
- Veriyi diske yazıp okuyan **teknoloji ve sistemler** (veritabanı motoru,
  sorgu dili, erişim mekanizması) önemli değildir; bunlar detaydır.

Martin ilişkisel veritabanlarının neden bu kadar baskın olduğunu tarihsel
olarak açıklar: dönen manyetik disklerin yavaşlığı, verinin indekslenmesi
ve önbelleğe alınması ihtiyacını doğurdu. Veritabanı sistemleri bu ihtiyacın
cevabıydı. Martin'e göre disk teknolojisi değiştikçe (RAM'in ucuzlaması, SSD)
bu yapıların mimari üzerindeki ağırlığı da azalır.

Kitapta Martin, 1980'lerin sonunda ekibini yönettiği bir girişimde, satış ve
pazarlama baskısıyla ürüne ilişkisel veritabanı eklenmesine nasıl karşı
çıktığını da anlatır. Teknik açıdan gereksiz görünen bu karar, müşterinin
beklentisi yüzünden alındı. Ders: mimari kararlar bazen teknik değil ticari
nedenlerle alınır; mimarinin işi bu kararları iş kurallarından yalıtmaktır.

**Pratikte ne demek?** İş kuralı "1.000 TL üzeri siparişe %5 indirim" ise,
bu kural Mongo'da da Postgres'te de aynıdır. Kural `Order` tarafında
yaşamalı; repository yalnızca saklamalı.

**Eleştirel not:** "Veritabanı detaydır" cümlesini "veritabanı seçimi
önemsizdir" diye okumak yanlıştır. Transaction sınırları, tutarlılık
modeli, sorgu desenleri ve index'ler sistemin davranışını ve performansını
belirler; bunlar veri modelinin parçasıdır ve Martin'in ayrımında da
"önemli" tarafta kalır. Bu konuda [DDIA rehberi](../veri-sistemler/ddia-turkce.md)
iyi bir karşı ağırlıktır.

### Web bir detaydır

Martin, bilgi işlemin tarihinde hesaplama gücünün merkez ile istemci arasında
sarkaç gibi gidip geldiğini anlatır: ana bilgisayarlar ve terminaller, PC'ler,
web sunucuları, zengin istemci JavaScript uygulamaları. Her salınımda
"işlemin nerede yapıldığı" değişti. İş kuralları bu salınıma bağlıysa her
seferinde yeniden yazılır.

Sonuç: web bir **teslim mekanizmasıdır** (delivery mechanism), yani bir G/Ç
cihazıdır. Use case'ler HTTP status kodunu, header'ı, cookie'yi bilmemeli.
O zaman aynı use case'i bir HTTP handler'dan, bir kuyruk consumer'ından ya da
bir CLI komutundan çağırabilirsin:

```ts
// Use case: teslim mekanizmasından habersiz.
export interface CancelOrderInput { readonly orderId: string }
export interface CancelOrderOutput { readonly cancelled: boolean }
export interface CancelOrder {
  execute(input: CancelOrderInput): Promise<CancelOrderOutput>;
}

// HTTP adaptörü (Fastify)
import type { FastifyInstance } from 'fastify';

export function registerCancelRoute(
  app: FastifyInstance,
  cancelOrder: CancelOrder,
): void {
  app.delete<{ Params: { id: string } }>(
    '/orders/:id',
    async (req, reply) => {
      const out = await cancelOrder.execute({ orderId: req.params.id });
      return reply.code(out.cancelled ? 200 : 409).send(out);
    },
  );
}

// Kuyruk adaptörü: aynı use case, farklı teslim mekanizması.
export async function onCancelRequested(
  msg: { orderId: string },
  cancelOrder: CancelOrder,
): Promise<void> {
  await cancelOrder.execute({ orderId: msg.orderId });
}
```

HTTP status kodu kararı (200 mü 409 mu) adaptördedir. Use case yalnızca
"iptal edildi mi" bilgisini verir.

Martin aynı bölümde bir kabulde de bulunur: UI'ı uygulamadan tamamen
ayırmak, kullanıcı deneyimine dair bazı kararları zorlaştırabilir. Ama iş
kurallarını UI'dan ayırmak her zaman mümkündür.

### Framework bir detaydır

Martin framework ile ilişkiyi **asimetrik bir evlilik** olarak tarif eder:
sen framework'e her şeyini verirsin (sınıflarını onun base class'larından
türetirsin, annotation'larıyla donatırsın), framework sana hiçbir taahhütte
bulunmaz. Yazarları kendi ihtiyaçlarına göre yeni sürüm çıkarır; senin
problemine göre değil.

Riskler:

- Framework'ün mimarisi temiz olmayabilir ve bağımlılık kuralını bozmaya
  zorlayabilir (iş nesnelerini framework'ün base class'ından türetmek gibi).
- Framework başlangıçta işini görür, ürün büyüdükçe "framework'e karşı
  savaşırsın".
- Framework senin gitmek istemediğin yöne evrilebilir.
- Daha iyi bir framework çıktığında geçmek isteyebilirsin.

Çözüm: framework'ü kullan ama ona bağlanma. Mimarinin dış dairesinde tut.
Kendi kodunu onun base class'larından türetme; gerekiyorsa sınırda bir
proxy/adapter yaz. Dependency injection framework'ünün annotation'larını
iş nesnelerine dağıtma; framework'ün bilgisini **Main**'de topla.

Martin bazı "framework"lerle evlenmenin kaçınılmaz olduğunu da kabul eder:
dilin standart kütüphanesi, C++ için STL. Bu bir karardır ve bilinçli
verilmelidir.

```ts
// Kötü: iş kuralı ODM modeline gömülü.
import { Schema, model } from 'mongoose';

const orderSchema = new Schema({ totalKurus: Number, status: String });
orderSchema.methods.applyDiscount = function (): void {
  if (this.totalKurus > 100_000) this.totalKurus *= 0.95;
};
export const OrderModel = model('Order', orderSchema);
```

```ts
// İyi: iş kuralı saf; Mongoose yalnızca adaptörde.
export interface OrderState {
  readonly id: string;
  readonly totalKurus: number;
}

export function withDiscount(o: OrderState): OrderState {
  if (o.totalKurus <= 100_000) return o;
  return { ...o, totalKurus: Math.round(o.totalKurus * 0.95) };
}
```

Mongoose şeması `infrastructure/` altında kalır ve yalnızca saklama
biçimini anlatır. İndirim kuralı test edilirken Mongo bağlantısına ihtiyaç
yoktur.

### Vaka: Video Sales

33. bölümde Martin, video satan bir web sitesi üzerinden şimdiye kadarki
fikirleri birleştirir. Adımlar:

1. **Aktörleri bul:** yazar, yönetici, alıcı, izleyici. Her aktör ayrı bir
   değişim kaynağıdır.
2. **Use case'leri aktörlere göre grupla.** Bazı use case'ler soyut bir
   use case'in özelleşmiş hâlidir (örneğin "katalogu görüntüle" farklı
   aktörler için farklılaşır).
3. **Bileşen mimarisini iki boyutta böl:** aktörlere göre dikey, katmanlara
   göre yatay (view, presenter, interactor, controller).
4. **Bağımlılıkları kontrol et:** hepsi aynı yönde, yüksek seviyeli
   politikaya doğru akmalı.

Sonunda çok sayıda küçük bileşen çıkar. Martin bunların illa ayrı deploy
birimleri olması gerekmediğini vurgular; deploy biçimi (tek jar, birkaç jar,
servis) sonradan seçilebilir.

---

## 16. 📦 Eksik Bölüm: Kodu Paketlemek

### Neden "eksik"?

Kitabın 34. bölümünü, C4 modelinin yaratıcısı Simon Brown yazdı. Brown'ın
çıkış noktası şu: bütün bu prensipler doğru olabilir, ama kodu fiilen nasıl
paketlediğin ve hangi tiplerin dışarıdan görünür olduğu yanlışsa, niyet
ettiğin mimari kodda var olmaz. Bölümün özeti, Brown'ın kısa bir cümlesidir:
"the devil is in the implementation details".

Brown aynı "sipariş görüntüle" özelliğini dört farklı paketleme biçimiyle
karşılaştırır.

### 1. Package by layer

Klasik yatay katmanlar: web, service, repository. Her katman yalnızca bir
altındakine bağımlıdır.

```mermaid
flowchart TB
  subgraph WEBL["web"]
    OC["OrdersController"]
  end
  subgraph SVCL["service"]
    OSI["OrdersServiceImpl"] -.-> OS["«interface» OrdersService"]
  end
  subgraph REPL["repository"]
    ORI["JdbcOrdersRepository"] -.-> OR["«interface» OrdersRepository"]
  end
  OC --> OS
  OSI --> OR
```

**Artıları:** Başlamak kolay, herkes bilir.

**Sorunları:**

- Proje büyüdükçe üç büyük klasör, domain hakkında hiçbir şey anlatmaz
  (screaming architecture'ın tersi).
- Brown'ın vurguladığı daha ciddi sorun: hiçbir şey controller'ın service'i
  atlayıp doğrudan repository'yi çağırmasını engellemez. "Zaten tek satırlık
  sorgu" diye başlayan bu kestirme zamanla yaygınlaşır. Buna **relaxed
  layered architecture** denir ve iş kuralları controller'lara dağılır.

### 2. Package by feature

Dikey dilimler: her özellik kendi klasöründe, controller, service ve
repository birlikte durur.

```mermaid
flowchart TB
  subgraph ORD["orders"]
    OC2["OrdersController"] --> OS2["OrdersService"] --> OR2["OrdersRepository"]
  end
  subgraph CUS["customers"]
    CC2["CustomersController"] --> CS2["CustomersService"] --> CR2["CustomersRepository"]
  end
```

**Artıları:** Kod tabanı domain'i haykırır. Bir özellik değiştiğinde değişen
dosyalar bir aradadır (CCP).

**Sorunu:** Katmanlar arasındaki bağımlılık yönü hâlâ aynıdır;
klasörlerin isimleri değişmiştir, bağımlılık yapısı değil.

### 3. Ports and adapters

İçeride domain, dışarıda altyapı. Brown bu yaklaşımda domain dilinin
kullanılmasını önerir: `OrdersRepository` yerine `Orders` gibi, domain'in
konuştuğu bir isim.

```mermaid
flowchart LR
  subgraph INF["infrastructure (dış)"]
    OC3["OrdersController"]
    JR3["JdbcOrdersRepository"]
  end
  subgraph DOM["domain (iç)"]
    OS3["OrdersService"]
    O3["«interface» Orders"]
  end
  OC3 --> OS3
  OS3 --> O3
  JR3 -->|"implements"| O3
```

**Artıları:** Bağımlılık kuralı açıkça görünür; domain hiçbir altyapı kodunu
bilmez.

**Sorunu:** Brown'a göre bu yaklaşım da, her şey public olduğunda,
controller'ın doğrudan `JdbcOrdersRepository`'yi kullanmasını engellemez.

### 4. Package by component

Brown'ın kendi önerisi. İş mantığı ile veri erişimini tek bir **bileşen**
içinde toplar ve dışarıya yalnızca bileşenin interface'ini açar. Web
controller ayrı kalır.

```mermaid
flowchart LR
  subgraph WEB4["web"]
    OC4["OrdersController"]
  end
  subgraph COMP["orders component"]
    OCI["«public interface»<br/>OrdersComponent"]
    IMPL["OrdersComponentImpl<br/>(paket içi)"]
    REPO4["OrdersRepository<br/>(paket içi)"]
    IMPL -->|"implements"| OCI
    IMPL --> REPO4
  end
  OC4 --> OCI
  OC4 -. "derleyici engeller" .-x REPO4
```

Burada "bileşen" bir mikroservisin monolith içindeki karşılığıdır: kaba
taneli, kendi verisine sahip, dışarıya dar bir API açan bir birim. Bu yapı
ileride bir servis olarak ayrılmaya da hazırdır.

### Organizasyon ile kapsülleme farkı

Brown'ın bölümdeki asıl tezi şu: **her tip public ise, paketler yalnızca
organizasyon aracıdır, kapsülleme aracı değildir.** O durumda dört yaklaşım
arasındaki fark yalnızca klasör isimleridir. Mimari niyeti kodda zorlamanın
yolu, erişim belirleyicilerini kullanmaktır: Java'da `public` yerine
package-private, böylece derleyici ihlali reddeder.

Brown bir de **statik analiz araçlarına** ve **ayrı kaynak ağaçlarına**
(her katman için ayrı derleme birimi) değinir. Ama asıl önerisi, mümkün olan
her yerde derleyicinin zorladığı kapsüllemeyi kullanmaktır.

### TypeScript / Node karşılığı

TypeScript'te package-private yoktur; bir dosyadan `export` edilen her şey
her yerden `import` edilebilir. Aynı sonucu almanın yolları:

| Araç | Nasıl zorlar |
|---|---|
| Workspace paketi + `package.json` `exports` | Paketin dışından yalnızca listelenen giriş noktaları `import` edilebilir; derin `import` reddedilir |
| ESLint `no-restricted-imports` / `import/no-restricted-paths` | "`orders/internal/**` yalnızca `orders/**` içinden import edilebilir" gibi kurallar |
| `dependency-cruiser` | Bağımlılık kurallarını (yön, döngü, yasaklı yollar) CI'da denetler |
| TypeScript project references | Her katmanı ayrı `tsconfig` ile derleyip referansları tek yönlü tanımlamak |

```jsonc
// packages/orders/package.json — yalnızca public API dışarı açılır
{
  "name": "@acme/orders",
  "type": "module",
  "exports": {
    ".": "./dist/index.js"
  }
}
```

```ts
// packages/orders/src/index.ts — bileşenin tek kapısı
export type { OrdersComponent, OrderView } from './orders-component.js';
export { createOrdersComponent } from './create-orders-component.js';
// Repository ve Mongo detayları export edilmez.
```

Bu yapıda başka bir paket `@acme/orders/dist/mongo-orders-repo.js` gibi
derin bir yolu `import` etmeye çalışırsa Node `ERR_PACKAGE_PATH_NOT_EXPORTED`
hatası verir. Kural belgelerde değil, çalışma zamanında ve derlemede
zorlanır.

---

## 17. 🧩 Uçtan Uca Örnek: Sipariş Servisi

Bu bölümde şimdiye kadarki fikirleri tek bir use case üzerinde birleştiriyoruz:
"sipariş ver". Örnek Node 24, TypeScript `strict`, Fastify ve MongoDB
resmi sürücüsü ile yazıldı. Amaç her satırı kopyalamak değil, hangi kodun
hangi dairede durduğunu ve neden orada durduğunu görmek.

### Klasör yapısı

```text
src/
  orders/                       # domain haykırır
    domain/
      order.ts                  # entity: saf kurallar
      errors.ts                 # domain hataları
    application/
      place-order.ts            # use case (interactor)
      ports.ts                  # use case'in sahibi olduğu interface'ler
    adapters/
      http/
        place-order-route.ts    # controller + presenter
      mongo/
        mongo-catalog.ts        # gateway implementasyonu
        mongo-order-repo.ts
  shared/
    http-error.ts               # tek hata şeması
  main.ts                       # composition root
```

### Entity

```ts
// src/orders/domain/errors.ts
export class DomainError extends Error {
  constructor(
    readonly code: 'EMPTY_ORDER' | 'UNKNOWN_SKU' | 'INVALID_QTY',
    message: string,
    readonly details: readonly string[] = [],
  ) {
    super(message);
    this.name = 'DomainError';
  }
}
```

```ts
// src/orders/domain/order.ts
import { DomainError } from './errors.js';

export interface OrderLine {
  readonly sku: string;
  readonly qty: number;
  readonly unitPriceKurus: number;
}

export interface Order {
  readonly id: string;
  readonly customerId: string;
  readonly lines: readonly OrderLine[];
  readonly totalKurus: number;
  readonly createdAt: Date;
}

const DISCOUNT_THRESHOLD_KURUS = 100_000; // 1.000 TL

export function createOrder(
  id: string,
  customerId: string,
  lines: readonly OrderLine[],
  now: Date,
): Order {
  if (lines.length === 0) {
    throw new DomainError('EMPTY_ORDER', 'order has no lines');
  }
  const bad = lines.filter((l) => !Number.isInteger(l.qty) || l.qty <= 0);
  if (bad.length > 0) {
    throw new DomainError(
      'INVALID_QTY', 'quantity must be a positive integer',
      bad.map((l) => l.sku),
    );
  }
  const gross = lines.reduce((s, l) => s + l.qty * l.unitPriceKurus, 0);
  const total = gross > DISCOUNT_THRESHOLD_KURUS
    ? Math.round(gross * 0.95)
    : gross;
  return { id, customerId, lines, totalKurus: total, createdAt: now };
}
```

Bu dosya hiçbir şey `import` etmez (kendi hata tipi dışında). Tutar kuruş
cinsinden tamsayı tutulur, çünkü kayan noktalı sayılar para için güvenilir
değildir.

### Port'lar ve use case

```ts
// src/orders/application/ports.ts
import type { Order } from '../domain/order.js';

export interface PriceQuote {
  readonly sku: string;
  readonly unitPriceKurus: number;
}

// Use case'in ihtiyacına göre şekillenmiş: toplu (batch) sorgu.
export interface Catalog {
  pricesFor(skus: readonly string[]): Promise<readonly PriceQuote[]>;
}

export interface OrderRepository {
  save(order: Order): Promise<void>;
}

export interface Clock { now(): Date }
export interface IdGenerator { next(): string }
```

```ts
// src/orders/application/place-order.ts
import { createOrder } from '../domain/order.js';
import { DomainError } from '../domain/errors.js';
import type {
  Catalog, Clock, IdGenerator, OrderRepository,
} from './ports.js';

export interface PlaceOrderInput {
  readonly customerId: string;
  readonly items: readonly { sku: string; qty: number }[];
}

export interface PlaceOrderOutput {
  readonly orderId: string;
  readonly totalKurus: number;
  readonly lineCount: number;
}

export class PlaceOrder {
  constructor(
    private readonly catalog: Catalog,
    private readonly orders: OrderRepository,
    private readonly clock: Clock,
    private readonly ids: IdGenerator,
  ) {}

  async execute(input: PlaceOrderInput): Promise<PlaceOrderOutput> {
    const skus = [...new Set(input.items.map((i) => i.sku))];
    // Döngü içinde tek tek sorgu yok: tek çağrı, toplu sonuç.
    const quotes = await this.catalog.pricesFor(skus);
    const price = new Map(quotes.map((q) => [q.sku, q.unitPriceKurus]));

    const missing = skus.filter((s) => !price.has(s));
    if (missing.length > 0) {
      throw new DomainError('UNKNOWN_SKU', 'unknown sku', missing);
    }

    const lines = input.items.map((i) => ({
      sku: i.sku,
      qty: i.qty,
      unitPriceKurus: price.get(i.sku) ?? 0,
    }));
    const order = createOrder(
      this.ids.next(), input.customerId, lines, this.clock.now(),
    );
    await this.orders.save(order);
    return {
      orderId: order.id,
      totalKurus: order.totalKurus,
      lineCount: order.lines.length,
    };
  }
}
```

Bu örnekte ayrı bir **output port / presenter interface'i** kullanmadık; use
case bir response model döndürüyor. Kitaptaki output port kalıbı, sonucun
birden fazla presenter'a (ekran, yazıcı, push) gitmesi gereken durumlar için
değerli. Tek bir HTTP yanıtı için response model döndürmek bağımlılık
kuralını bozmaz ve daha az törenle aynı sonucu verir.

### Gateway implementasyonları (humble)

```ts
// src/orders/adapters/mongo/mongo-catalog.ts
import type { Collection } from 'mongodb';
import type { Catalog, PriceQuote } from '../../application/ports.js';

interface ProductDoc {
  _id: string;          // sku
  priceKurus: number;
  description: string;  // burada lazım değil, projection dışarıda bırakır
}

export class MongoCatalog implements Catalog {
  constructor(private readonly products: Collection<ProductDoc>) {}

  async pricesFor(
    skus: readonly string[],
  ): Promise<readonly PriceQuote[]> {
    const docs = await this.products
      .find(
        { _id: { $in: [...skus] } },
        { projection: { priceKurus: 1 }, maxTimeMS: 2_000 },
      )
      .toArray();
    return docs.map((d) => ({ sku: d._id, unitPriceKurus: d.priceKurus }));
  }
}
```

```ts
// src/orders/adapters/mongo/mongo-order-repo.ts
import type { Collection } from 'mongodb';
import type { Order } from '../../domain/order.js';
import type { OrderRepository } from '../../application/ports.js';

interface OrderDoc {
  _id: string;
  customerId: string;
  lines: { sku: string; qty: number; unitPriceKurus: number }[];
  totalKurus: number;
  createdAt: Date;
}

export class MongoOrderRepository implements OrderRepository {
  constructor(private readonly col: Collection<OrderDoc>) {}

  async save(o: Order): Promise<void> {
    // Domain → doküman dönüşümü yalnızca burada.
    await this.col.insertOne(
      {
        _id: o.id,
        customerId: o.customerId,
        lines: o.lines.map((l) => ({ ...l })),
        totalKurus: o.totalKurus,
        createdAt: o.createdAt,
      },
      { maxTimeMS: 2_000 },
    );
  }
}
```

Sorgularda `maxTimeMS` sunucu tarafı süreyi sınırlar. İstemci tarafında da
`MongoClient` için `serverSelectionTimeoutMS` ve `socketTimeoutMS` verilmeli
(composition root'ta). Index'ler kodda yaratılmaz; `products._id` zaten
index'lidir, `orders` için gereken index'ler (`customerId` + `createdAt`
gibi) ayrıca belgelenip yönetilmelidir.

### Tek hata şeması

```ts
// src/shared/http-error.ts
export interface ErrorBody {
  readonly code: string;
  readonly message: string;
  readonly statusCode: number;
  readonly requestId: string;
  readonly details?: readonly string[];
}

export function errorBody(
  statusCode: number,
  code: string,
  message: string,
  requestId: string,
  details?: readonly string[],
): ErrorBody {
  return { code, message, statusCode, requestId, details };
}
```

### Controller ve presenter (interface adapters)

```ts
// src/orders/adapters/http/place-order-route.ts
import type { FastifyInstance } from 'fastify';
import type {
  PlaceOrder, PlaceOrderOutput,
} from '../../application/place-order.js';
import { DomainError } from '../../domain/errors.js';
import { errorBody } from '../../../shared/http-error.js';

interface Body {
  customerId: string;
  items: { sku: string; qty: number }[];
}

const bodySchema = {
  type: 'object',
  required: ['customerId', 'items'],
  additionalProperties: false,
  properties: {
    customerId: { type: 'string', minLength: 1 },
    items: {
      type: 'array',
      minItems: 1,
      maxItems: 100,
      items: {
        type: 'object',
        required: ['sku', 'qty'],
        properties: {
          sku: { type: 'string', minLength: 1 },
          qty: { type: 'integer', minimum: 1 },
        },
      },
    },
  },
} as const;

// Presenter: yalnızca istemcinin ihtiyacı olan alanlar.
function present(out: PlaceOrderOutput) {
  return {
    id: out.orderId,
    total: (out.totalKurus / 100).toFixed(2),
    lines: out.lineCount,
  };
}

const statusFor = { EMPTY_ORDER: 422, INVALID_QTY: 422, UNKNOWN_SKU: 422 };

export function registerPlaceOrder(
  app: FastifyInstance,
  placeOrder: PlaceOrder,
): void {
  app.post<{ Body: Body }>(
    '/orders',
    { schema: { body: bodySchema } },
    async (req, reply) => {
      try {
        const out = await placeOrder.execute(req.body);
        return reply.code(201).send(present(out));
      } catch (err) {
        if (!(err instanceof DomainError)) throw err; // global handler
        const status = statusFor[err.code];
        return reply.code(status).send(
          errorBody(status, err.code, err.message, req.id, err.details),
        );
      }
    },
  );
}
```

Controller'ın işi çevirmektir: HTTP gövdesini use case girdisine, use case
çıktısını HTTP yanıtına, domain hatasını HTTP hata şemasına. İş kuralı
yoktur.

### Composition root

```ts
// src/main.ts
import Fastify from 'fastify';
import { MongoClient } from 'mongodb';
import { randomUUID } from 'node:crypto';
import { PlaceOrder } from './orders/application/place-order.js';
import { MongoCatalog } from './orders/adapters/mongo/mongo-catalog.js';
import {
  MongoOrderRepository,
} from './orders/adapters/mongo/mongo-order-repo.js';
import {
  registerPlaceOrder,
} from './orders/adapters/http/place-order-route.js';
import { errorBody } from './shared/http-error.js';

const mongoUrl = process.env.MONGO_URL;
if (!mongoUrl) throw new Error('MONGO_URL is required');

const client = new MongoClient(mongoUrl, {
  serverSelectionTimeoutMS: 3_000,
  socketTimeoutMS: 5_000,
});
await client.connect();
const db = client.db('shop');

const placeOrder = new PlaceOrder(
  new MongoCatalog(db.collection('products')),
  new MongoOrderRepository(db.collection('orders')),
  { now: () => new Date() },
  { next: () => randomUUID() },
);

const app = Fastify({ logger: true, requestTimeout: 10_000 });

// Beklenmeyen hata: logla, istemciye iç detay (stack) sızdırma.
app.setErrorHandler((err, req, reply) => {
  req.log.error({ err }, 'unhandled');
  const status = err.validation ? 400 : 500;
  const code = err.validation ? 'VALIDATION' : 'INTERNAL';
  const msg = err.validation ? err.message : 'internal error';
  return reply.code(status).send(errorBody(status, code, msg, req.id));
});

registerPlaceOrder(app, placeOrder);
await app.listen({ port: 3000, host: '0.0.0.0' });

// Kapanış await edilebilir: önce HTTP, sonra DB.
for (const sig of ['SIGTERM', 'SIGINT'] as const) {
  process.once(sig, async () => {
    await app.close();
    await client.close();
  });
}
```

`main.ts` her şeyi bilir: Mongo URL'ini, timeout'ları, Fastify'ı, hangi
adaptörün hangi port'a takılacağını. Kodun geri kalanı bunların hiçbirini
bilmez. Testte bu dosyanın yerine başka bir "main" kurulur.

### Testler

Use case, gerçek altyapı olmadan test edilir:

```ts
// test/place-order.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { PlaceOrder } from '../src/orders/application/place-order.js';
import type { Order } from '../src/orders/domain/order.js';

const catalog = {
  pricesFor: async (skus: readonly string[]) =>
    skus.filter((s) => s === 'A').map((s) => ({
      sku: s, unitPriceKurus: 60_000,
    })),
};

function setup() {
  const saved: Order[] = [];
  const repo = { save: async (o: Order) => { saved.push(o); } };
  const uc = new PlaceOrder(
    catalog, repo,
    { now: () => new Date('2026-01-01') },
    { next: () => 'o-1' },
  );
  return { uc, saved };
}

test('1.000 TL üstü siparişe %5 indirim uygulanır', async () => {
  const { uc, saved } = setup();
  const out = await uc.execute({
    customerId: 'c1', items: [{ sku: 'A', qty: 2 }],
  });
  assert.equal(out.totalKurus, 114_000); // 120.000 * 0,95
  assert.equal(saved.length, 1);
});

test('bilinmeyen sku kaydedilmez', async () => {
  const { uc, saved } = setup();
  await assert.rejects(
    uc.execute({ customerId: 'c1', items: [{ sku: 'X', qty: 1 }] }),
    { code: 'UNKNOWN_SKU' },
  );
  assert.equal(saved.length, 0);
});
```

Adaptörler ise gerçek veritabanıyla test edilmelidir. `MongoCatalog`'un
`$in` sorgusunun ve projection'ının doğru çalıştığını, ya da unique index
ihlalinin nasıl bir hata ürettiğini in-memory bir sahte doğrulayamaz.
Bunun için Testcontainers ile gerçek bir Mongo ayağa kaldırılır,
production'daki index'ler test kurulumunda da yaratılır ve adaptör ona karşı
çalıştırılır. Clean Architecture'ın kazandırdığı şey, bu pahalı testlerin
sayısını **adaptör sayısıyla** sınırlamasıdır; iş kuralı kombinasyonları
hızlı testlerde kalır.

---

## 18. 🗺️ Route → Controller → Service → Data-Access ile Eşleştirme

Birçok Node ekibinin kullandığı pratik bir katmanlama şudur:

- **route:** URL, method, şema doğrulama, handler eşlemesi.
- **controller (+ formatter):** isteği alır, service'i çağırır;
  formatter yanıtta yalnızca gereken alanları bırakır.
- **service:** iş mantığı (ve çoğu zaman cache orkestrasyonu).
- **data-access:** yalnızca veritabanı (Mongoose/Redis sorguları).

Bağımlılıklar genelde bir DI container (örneğin awilix) ile enjekte edilir.
Bu yapı Clean Architecture'a ne kadar yakın?

### Eşleştirme

```mermaid
flowchart LR
  subgraph YOURS["Pratik katmanlama"]
    direction TB
    R["route"]
    C["controller"]
    F["formatter"]
    S["service"]
    DA["data-access"]
    SC["service-callers"]
  end
  subgraph CIRCLES["Clean Architecture daireleri"]
    direction TB
    FW["Frameworks & Drivers"]
    IAD["Interface Adapters:<br/>controller, presenter, gateway"]
    UCS["Use Cases"]
    ENT["Entities"]
  end
  R --> FW
  C --> IAD
  F -->|"presenter rolü"| IAD
  S --> UCS
  S -.->|"çoğu zaman ayrı değil"| ENT
  DA -->|"gateway implementasyonu"| IAD
  SC -->|"dış servis gateway'i"| IAD
```

| Katman | Clean karşılığı | Örtüşen | Farklılaşan |
|---|---|---|---|
| route | Frameworks & Drivers | Framework'e özgü kod burada | Şema doğrulama burada; doğru yer |
| controller | Interface Adapters (controller) | HTTP → use case girdisi çevirisi | Bazen iş kuralı sızar; olmamalı |
| formatter | Interface Adapters (presenter) | Saf fonksiyon, yalnızca gereken alanlar; humble object fikriyle aynı | Clean'de presenter çoğu zaman output port üzerinden çağrılır; burada controller doğrudan çağırır. Pratikte sorun değil |
| service | Use Cases | Uygulamaya özgü iş mantığı | Entity dairesi ayrı değil; kurumsal kurallar ile uygulama akışı aynı yerde |
| data-access | Gateway implementasyonu | Yalnızca DB işi | **Bağımlılık yönü**: service data-access'e bağımlı, port yok |

### Asıl fark: bağımlılık yönü

Klasik katmanlı mimaride bağımlılık **yukarıdan aşağıya** akar: controller →
service → data-access. Clean Architecture'da ise data-access, service'in
tanımladığı bir port'u implement eder; bağımlılık **dışarıdan içeriye** akar.

```mermaid
flowchart TB
  subgraph LAYERED["Katmanlı: service detayı bilir"]
    direction TB
    C1["controller"] --> S1["service"] --> D1["data-access<br/>(Mongoose)"]
  end
  subgraph CLEAN["Clean: detay service'in port'unu bilir"]
    direction TB
    C2["controller"] --> S2["service"]
    S2 --> P2["«port»<br/>ConfigStore"]
    D2["data-access<br/>(Mongoose)"] -->|"implements"| P2
  end
```

Peki pratikte ne fark eder? DI container kullanan bir JavaScript projesinde
service dosyası data-access dosyasını `import` etmeyebilir bile; container
nesneyi isimle enjekte eder. Kaynak kodda ok görünmez, ama **sözleşmenin
sahibi** hâlâ data-access'tir:

- Metod isimleri veritabanı dilindedir (`findOneAndUpdate`,
  `aggregateByMarket`), use case dilinde değil.
- Dönen değerler Mongoose dokümanı ya da veritabanı alan adlarını taşıyan
  `lean()` nesneleridir; şema değiştiğinde service de değişir.
- TypeScript'e geçildiğinde service, tipini `import type` ile data-access'ten
  alır; ok artık kaynak kodda da dışarıya bakar.

### Bir istek nasıl akar?

```mermaid
sequenceDiagram
  autonumber
  participant RT as route (şema)
  participant CT as controller
  participant SV as service
  participant CA as cache (Redis)
  participant DA as data-access
  participant FM as formatter
  RT->>CT: doğrulanmış istek
  CT->>SV: getConfigs(keys)
  SV->>CA: mget(versioned keys)
  CA-->>SV: kısmi sonuç
  SV->>DA: findByKeys(eksik keys) — tek $in sorgusu
  DA-->>SV: düz nesneler (projection'lı)
  SV->>CA: set(TTL > 0)
  SV-->>CT: domain sonucu
  CT->>FM: format(sonuç)
  FM-->>CT: sadece gereken alanlar
  CT-->>RT: 200 + gövde
```

### Bu katmanlamayı Clean'e yaklaştırmak (gerektiği kadar)

Bütün yapıyı yeniden kurmak gerekmez. Getirisi yüksek, maliyeti düşük
adımlar:

1. **Port tipini service tarafında tanımla.** Service, ihtiyaç duyduğu
   veri erişimini kendi dosyasında (ya da yanındaki `ports.ts`'te) bir
   interface olarak yazar. data-access bunu implement eder. DI container
   aynı kalır.
2. **data-access düz nesne döndürsün.** `lean()` ve projection ile yalnızca
   gereken alanları al; veritabanı alan adları ile domain adları farklıysa
   dönüşümü data-access'te (ya da bir data-mapper'da) yap.
3. **Karmaşık kuralları saf fonksiyonlara çıkar.** Fiyatlama, uygunluk,
   segment kuralı gibi mantıklar I/O'suz fonksiyonlar olursa, bunlar fiilen
   "entity" dairesidir ve milisaniyede test edilir.
4. **Domain hatası → HTTP hatası çevirisi controller'da olsun.** Service HTTP
   status kodu bilmez; tek hata şeması controller ya da global error
   handler'da üretilir.
5. **Cache bir detaydır.** Service içinde cache orkestrasyonu pratik bir
   tercihtir. Kural büyüdükçe cache, port'u saran bir dekoratöre
   (`CachedConfigStore implements ConfigStore`) taşınabilir; service
   cache'in varlığını bilmez.

```ts
// services/config-service.ts — port, service'in dilinde
export interface ConfigRecord {
  readonly key: string;
  readonly value: string;
  readonly version: number;
}

export interface ConfigStore {
  findByKeys(keys: readonly string[]): Promise<readonly ConfigRecord[]>;
}

export class ConfigService {
  constructor(private readonly store: ConfigStore) {}

  async getConfigs(keys: readonly string[]) {
    const unique = [...new Set(keys)];
    const found = await this.store.findByKeys(unique); // tek sorgu
    const byKey = new Map(found.map((r) => [r.key, r]));
    return {
      configs: unique.flatMap((k) => byKey.get(k) ?? []),
      notFound: unique.filter((k) => !byKey.has(k)),
    };
  }
}
```

```ts
// data-access/mongo-config-store.ts — port'u implement eder
import type { Collection } from 'mongodb';
import type {
  ConfigRecord, ConfigStore,
} from '../services/config-service.js';

interface ConfigDoc { _id: string; v: string; ver: number; meta: unknown }

export class MongoConfigStore implements ConfigStore {
  constructor(private readonly col: Collection<ConfigDoc>) {}

  async findByKeys(
    keys: readonly string[],
  ): Promise<readonly ConfigRecord[]> {
    const docs = await this.col
      .find(
        { _id: { $in: [...keys] } },
        { projection: { v: 1, ver: 1 }, maxTimeMS: 1_000 },
      )
      .toArray();
    // DB alan adları (v, ver) burada kalır; service bunları görmez.
    return docs.map((d) => ({ key: d._id, value: d.v, version: d.ver }));
  }
}
```

Dikkat: bu örnekte `data-access` dosyası `services` dosyasını `import`
ediyor. Bu, alışılmış "yukarıdan aşağıya" yönün tersidir ve bilinçli olarak
öyledir.

### Ne zaman bu kadarı yeter?

Tek bir veritabanıyla konuşan, kuralları az, çoğunlukla okuma yapan bir
servis için route → controller → service → data-access katmanlaması, port
eklenmeden de gayet sağlıklıdır. Clean Architecture'ın getirdiği ek
ayrımların (ayrı entity dairesi, input/output port'lar, presenter
interface'leri) karşılığını alacağın yer, **iş kurallarının karmaşıklaştığı**,
**birden fazla teslim mekanizmasının** (HTTP + kuyruk + cron) aynı kuralı
paylaştığı ve **veri kaynağının gerçekten değiştiği** servislerdir.

---

## 19. ⚖️ Eleştiri: Bedel ve Ne Zaman Gereksiz

Clean Architecture'ın fikirleri sağlam, ama kitap ve özellikle onun
popüler yorumları eleştiriyi hak eden noktalar içeriyor. Bu bölüm,
"ne zaman uygulamamalı?" sorusunun cevabı.

### 1. Aşırı katmanlama (over-layering)

Kitaptaki daire diyagramı internette "her projede şu klasörler olmalı"
şablonuna dönüştü: `domain/`, `application/`, `infrastructure/`,
`presentation/`, her birinin altında interface'ler ve mapper'lar. Oysa Martin
dairelerin şematik olduğunu ve sınırların **ihtiyaç doğdukça** eklenmesi
gerektiğini söyler ([Bölüm 13](#13--kısmi-sınırlar-katmanlar-ve-main)).

Belirtiler:

- Basit bir CRUD endpoint'i için 6–8 dosya: controller, input DTO, use case
  interface'i, use case implementasyonu, repository interface'i, repository
  implementasyonu, entity, output DTO, mapper.
- Her katmanda aynı alanları taşıyan neredeyse aynı tipler ve aralarında
  alan alan kopyalayan **mapper cehennemi**.
- Bir alan eklemek için yedi dosyaya dokunmak. Bu, CCP'nin tam tersidir:
  bir değişiklik birçok bileşene yayılıyor.

### 2. Küçük servislerde tören

Bir mikroservis zaten bir sınırdır. İçinde 200 satır iş mantığı olan bir
servise dört daire uygulamak, sınırın içine sınır çizmek demektir. Bu tür
servislerde çoğu zaman şu yeterlidir:

- Bir HTTP/kuyruk adaptörü,
- Saf fonksiyonlar olarak iş kuralları,
- Veritabanı erişimini toplayan tek bir modül,
- Composition root'ta bağlama.

Sınır, servisin **dış sözleşmesi** (API, olay şeması) seviyesinde ciddiye
alınmalı; iç yapı ise servisin karmaşıklığıyla orantılı kalmalı.

### 3. Tek implementasyonlu interface'ler

Her sınıfın bir `IFoo` interface'i olması DIP değildir; DIP, **değişken bir
detaya** karşı bağımlılığı tersine çevirmektir. Tek implementasyonlu ve
değişmesi beklenmeyen bir şey için interface yazmak, okuyucuya bir dolaylılık
katmanı daha ekler. TypeScript'te yapısal tipleme sayesinde test double
yazmak için interface şart da değildir; sınıfın public şekline uyan bir nesne
yeterlidir.

İyi bir kural: interface'i, **ya sınırda** (veritabanı, dış servis, kuyruk)
**ya da gerçekten birden fazla implementasyon olan yerde** yaz.

### 4. "Veritabanı detaydır" sınırları

Veritabanı motorunu değiştirmek gerçek projelerde nadirdir; olduğunda da
repository interface'i işin küçük bir kısmını çözer. Asıl zorluk transaction
semantiğinde, tutarlılık modelinde ve sorgu desenlerindedir:

- Postgres'teki çok tablolu transaction, Mongo'da farklı modellenir.
- "Repository üzerinden tek tek getir" soyutlaması, N+1 sorgu problemini
  davet edebilir. Port'ları use case'in toplu ihtiyacına göre tasarlamak
  (yukarıdaki `pricesFor(skus)` gibi) bu yüzden önemlidir.
- Performans kritik sorgular (aggregation pipeline, window function)
  soyutlamanın arkasına zorla sokulduğunda ya verimsizleşir ya da port
  veritabanına özgü hâle gelir.

Martin'in kendi ayrımı (veri modeli önemli, depolama teknolojisi detay) bu
eleştirinin çoğunu karşılar. Sorun genelde kitapta değil, "DB'yi istediğimiz
an değiştirebiliriz" diye pazarlanan yorumlarda.

### 5. Kanıt eksikliği

Kitap büyük ölçüde Martin'in deneyimine ve tasarım argümanlarına dayanır;
iddialarını destekleyen kontrollü çalışmalar sunmaz. Bu, fikirleri geçersiz
kılmaz, ama onları **ölçülmüş gerçekler** yerine **uzman görüşü** olarak
okumak gerekir. Kendi kod tabanında karar verirken asıl veri, değişikliklerin
nereye yayıldığı ve testlerin ne kadar hızlı ve güvenilir koştuğudur.

### 6. Framework bağımsızlığının gerçek değeri

"Yarın Express'ten Fastify'a geçebiliriz" çoğu ekip için gerçekleşmeyen bir
senaryodur. Framework bağımsızlığının asıl kazancı geçiş değil:

- İş kurallarının framework'ü ayağa kaldırmadan test edilebilmesi,
- Framework'ün major sürüm yükseltmesinin yalnızca dış katmana dokunması,
- Aynı kuralın HTTP, kuyruk ve cron'dan çağrılabilmesi.

Bu kazançlar framework'ü tamamen soyutlamadan da alınabilir: framework
tiplerini (`FastifyRequest`, Mongoose dokümanı) use case imzalarına
sokmamak çoğu zaman yeterlidir.

### Karar tablosu

| Durum | Öneri |
|---|---|
| Prototip, MVP, kısa ömürlü araç | Basit yapı; iş kuralını en azından saf fonksiyonlarda tut |
| CRUD ağırlıklı, az kurallı servis | route → controller → service → data-access yeterli |
| Karmaşık domain kuralları | Entity dairesini ayır (saf fonksiyonlar / sınıflar) |
| Birden fazla teslim mekanizması | Use case'leri HTTP'den bağımsız yap |
| Dış servis / veri kaynağı değişkenliği | O sınırda port + adaptör |
| Büyük monolith, birçok ekip | Package by component, derleyici/lint ile zorlanan sınırlar |
| Uzun ömürlü ürün, belirsiz gelecek | Sınırları izle; sürtünme başladığında ekle |

---

## 20. 🔬 Hexagonal, Onion ve Clean

### Kısa tarihçe

| Mimari | Kim, ne zaman | Ana metafor | Kilit kavramlar |
|---|---|---|---|
| **Hexagonal** (Ports and Adapters) | Alistair Cockburn, makalesi 2005 | Uygulama bir altıgen; her kenarı bir port | Port (uygulamanın amacına göre tanımlanan arayüz), adapter, **driving** (birincil) ve **driven** (ikincil) taraf |
| **Onion** | Jeffrey Palermo, blog dizisi 2008 | Soğan katmanları | Domain model merkezde, domain services, application services, altyapı en dışta |
| **Clean** | Robert C. Martin, blog 2012, kitap 2017 | İç içe daireler | Entities, use cases, interface adapters, frameworks & drivers; Dependency Rule |

### Hexagonal'ın özgün katkısı: simetri

Cockburn'ün makalesindeki ana fikir, uygulamanın "önü" ve "arkası" olmadığıdır.
Klasik katmanlı resimde UI üstte, veritabanı altta durur ve bu asimetri
iş mantığının UI'a sızmasını kolaylaştırır. Hexagonal'da her dış öğe bir
port üzerinden bağlanır:

- **Driving (primary) adaptörler** uygulamayı çalıştırır: HTTP controller,
  CLI, test sürücüsü.
- **Driven (secondary) adaptörler** uygulama tarafından çalıştırılır:
  veritabanı, mesaj kuyruğu, e-posta servisi.

Cockburn'ün vurguladığı bir hedef de uygulamanın UI ve veritabanı olmadan,
otomatik testlerle sürülebilmesidir. Altıgen şeklinin özel bir anlamı
yoktur; çizimde birden fazla port'a yer açmak için seçilmiştir.

```mermaid
flowchart LR
  HTTP["HTTP adapter"] --> IN1["port: PlaceOrder"]
  CLI["CLI adapter"] --> IN1
  TEST["Test sürücüsü"] --> IN1
  subgraph HEX["Uygulama (altıgen)"]
    IN1 --> CORE["iş mantığı"]
    CORE --> OUT1["port: OrderRepository"]
    CORE --> OUT2["port: Notifier"]
  end
  MONGO["Mongo adapter"] -->|"implements"| OUT1
  SMTP["SMTP adapter"] -->|"implements"| OUT2
```

### Onion'ın özgün katkısı: domain model katmanları

Palermo'nun yazısı, katmanlı mimarinin veritabanını merkeze koyma eğilimine
tepkidir. Merkezde domain model vardır; onun etrafında domain service'ler,
sonra application service'ler, en dışta UI, altyapı ve testler. Altyapı
(veri erişimi dahil) dış halkadadır ve iç halkalardaki interface'leri
implement eder. Onion, DDD topluluğunda yaygınlaştı ve domain service ile
application service ayrımını öne çıkardı.

### Clean'in özgün katkısı: use case odak ve sınır geçişi

Clean, önceki mimarileri tek bir kurala indirger (Dependency Rule) ve iki
şeyi daha açık hâle getirir:

- **Use case** kavramını (Jacobson'un BCE'sinden gelen "control" nesnesi)
  ayrı bir daire olarak merkeze yakın tutmak.
- Sınırı geçerken **kontrol akışı ile bağımlılık yönünün** nasıl
  ayrıştırılacağını (input/output port, presenter) somut olarak göstermek.

### Ortak ve farklı

```mermaid
flowchart TB
  subgraph SAME["Ortak olan"]
    direction TB
    A1["İş kuralları merkezde"]
    A2["Altyapı dışarıda, plugin gibi"]
    A3["Bağımlılıklar içeri"]
    A4["Dış dünya interface'ler üzerinden"]
  end
  subgraph DIFF["Farklı olan"]
    direction TB
    B1["Hexagonal: iç yapı hakkında sessiz,<br/>yalnızca port/adapter"]
    B2["Onion: domain model + domain/app service halkaları"]
    B3["Clean: entity / use case ayrımı,<br/>presenter ve output port"]
  end
```

Pratikte bu üç isim çoğu zaman birbirinin yerine kullanılır ve bu büyük bir
hata değildir. Bir ekip "Hexagonal kullanıyoruz" dediğinde genelde
kastettiği, iş mantığının port'lar arkasında altyapıdan yalıtıldığıdır.
Hexagonal içerinin nasıl katmanlanacağını dayatmadığı için küçük servislere
en hafif uyan seçenektir.

### Gerçek dünyadan bir örnek

Netflix TechBlog'daki "Ready for changes with Hexagonal Architecture" yazısı,
Netflix'in stüdyo tarafındaki bir uygulamada hexagonal mimariyi nasıl
uyguladığını anlatır. Yazının ana fikri, veri kaynaklarını (önce mevcut bir
monolith'in API'si, sonra yeni mikroservisler) iş mantığına dokunmadan
değiştirebilmektir. Yazıda entity, repository ve interactor kavramları
kullanılır; terminoloji Clean Architecture'a oldukça yakındır.

---

## 21. 🤖 Yapay Zeka Çağında Clean Architecture

### AI asistanları ve sınırlar

Kod asistanları yerel bağlamda iyi kod üretir: bir fonksiyon, bir endpoint,
bir test. Ama mimari sınırlar yerel bağlamda görünmez. Asistan "bu
endpoint'i yaz" isteğine çoğu zaman en kısa yolu seçer: sorguyu controller'a
gömer, framework tipini service imzasına koyar, döngü içinde sorgu atar. Bu
kod çalışır; Martin'in dediği gibi kötü mimarili sistemler de çalışır.

Bu yüzden sınırların **makine tarafından denetlenmesi** AI çağında daha
değerlidir:

- `dependency-cruiser` ya da ESLint `import/no-restricted-paths` ile
  "domain hiçbir şey import etmez", "application, adapters'ı import etmez"
  kuralları CI'da zorlanır.
- `package.json` `exports` ile bileşenlerin iç dosyalarına erişim kapatılır.
- Asistanın yazdığı kod bu kurallara takılırsa CI kırılır; mimari karar
  insanın, uygulama asistanındır.

```js
// .dependency-cruiser.cjs — kuralın kendisi mimari belge
module.exports = {
  forbidden: [
    {
      name: 'domain-is-pure',
      from: { path: '^src/[^/]+/domain' },
      to: { pathNot: '^src/[^/]+/domain' },
      severity: 'error',
    },
    {
      name: 'application-not-to-adapters',
      from: { path: '^src/[^/]+/application' },
      to: { path: '^src/[^/]+/adapters' },
      severity: 'error',
    },
    { name: 'no-cycles', from: {}, to: { circular: true }, severity: 'error' },
  ],
};
```

### Asistana mimariyi anlatmak

Kısa ve somut bağlam, uzun bir "Clean Architecture uygula" isteğinden daha
iyi çalışır:

```text
Bu repoda katmanlar: src/<feature>/{domain,application,adapters}.
- domain: saf TypeScript, hiçbir paket import etmez.
- application: use case'ler; yalnızca domain ve ./ports.ts'i import eder.
- adapters: Fastify ve MongoDB burada. Port'ları implement eder.
- Sorgular toplu ($in) olmalı; döngü içinde sorgu yok; her sorguda
  projection ve maxTimeMS.
Yeni use case: "siparişi iptal et". Önce port'ları ve testleri yaz.
```

### ML bileşenleri de birer detaydır

Bir model çağrısı (LLM API'si, öneri modeli) iş kuralı açısından başka bir
dış servistir: gecikmesi, hata oranı ve maliyeti vardır, sağlayıcısı
değişebilir. Onu bir port arkasına almak, sağlayıcı değişikliğini ve testte
deterministik sahte kullanmayı kolaylaştırır.

Sculley ve arkadaşlarının 2014 tarihli "Machine Learning: The High Interest
Credit Card of Technical Debt" makalesi, ML sistemlerinde soyutlama
sınırlarının nasıl aşındığını (entanglement, gizli geri besleme döngüleri,
"glue code") anlatır. Bu, sınırların neden önemli olduğuna dair bağımsız bir
kaynaktır.

---

## 22. 📋 Özet, Tuzaklar ve Kaynaklar

### Fikirlerin haritası

```mermaid
flowchart TB
  PAR["Paradigmalar<br/>polimorfizm = bağımlılık kontrolü"] --> SOLID["SOLID<br/>modül seviyesi"]
  SOLID --> COMP["Bileşen prensipleri<br/>REP CCP CRP / ADP SDP SAP"]
  COMP --> ARCH["Mimari<br/>sınırlar, politika ve seviye"]
  ARCH --> RULE["Dependency Rule<br/>kaynak kod bağımlılığı içeri"]
  RULE --> DET["Detaylar<br/>DB, web, framework = plugin"]
  RULE --> HUM["Humble Object<br/>test edilebilir / humble ayrımı"]
  RULE --> PART["Kısmi sınırlar<br/>ihtiyaç kadar sınır"]
  DET --> PKG["Paketleme<br/>derleyicinin zorladığı kapsülleme"]
```

### Akılda kalması gerekenler

| # | Fikir | Kısa açıklama |
|---|---|---|
| 1 | Mimarinin ölçüsü | Sistemi kurmak ve yaşatmak için gereken insan emeği |
| 2 | Kontrol akışı ≠ bağımlılık | Polimorfizm, bağımlılık yönünü kontrol akışından ayırır |
| 3 | SRP = aktör | "Bu modülü kim değiştirmek ister?" |
| 4 | DIP = interface'in sahibi | Port, onu kullanan iç dairede tanımlanır |
| 5 | Bileşenler zamanla değişir | Önce CCP (geliştirme), sonra REP/CRP (yeniden kullanım) |
| 6 | I, A, D | Kararlı bileşenler soyut olmalı; ana diziye yakın kal |
| 7 | Dependency Rule | Kaynak kod bağımlılıkları yalnızca içeri |
| 8 | Sınırdan düz veri geçer | Entity ve DB satırı sınırı geçmez |
| 9 | Humble Object | Kararları test edilebilir tarafa, I/O'yu aptal tarafa |
| 10 | Sınırlar maliyettir | İzle, sürtünme başlayınca ekle; kısmi sınırları kullan |
| 11 | Paketleme önemlidir | Her şey public ise mimari yalnızca klasör isimleridir |

### ⚠️ Tuzaklar

| Tuzak | Belirti | Ne yapmalı |
|---|---|---|
| Şablon olarak dört daire | CRUD endpoint'i için 8 dosya | Sınırları ihtiyaç doğdukça ekle |
| Interface enflasyonu | Her sınıfın tek implementasyonlu bir interface'i var | Interface'i sınırda ya da gerçek çok-implementasyonda yaz |
| Mapper cehennemi | Aynı alanlar dört tipte, aralarında elle kopya | Katman sayısını azalt; tipleri yalnızca gerçekten farklılaştıkları yerde ayır |
| Yanlış yerdeki interface | `IOrderRepository` adaptörün paketinde | Port'u kullanan use case'in yanına taşı |
| Entity'yi API'den döndürmek | Veritabanı alanı eklenince API değişiyor | Presenter/formatter ile yalnızca gereken alanları döndür |
| Repository'de N+1 | `findById` döngü içinde | Port'u toplu ihtiyaca göre tasarla (`$in`, bulk) |
| Sadece fake'lerle test | Prod'da index/transaction hatası | Adaptörleri gerçek altyapıyla (Testcontainers) test et |
| Relaxed layering | Controller repository'yi doğrudan çağırıyor | Lint / `exports` ile erişimi kapat |
| "Servis = mimari" | Her yeni özellik birçok servise dokunuyor | Servislerin içini de bileşen prensipleriyle tasarla |

### Bağlantılı rehberler

| Rehber | Bağlantı |
|---|---|
| Clean Code | [kod-kalitesi/clean-code-turkce.md](../kod-kalitesi/clean-code-turkce.md) |
| Refactoring | [kod-kalitesi/refactoring-turkce.md](../kod-kalitesi/refactoring-turkce.md) |
| A Philosophy of Software Design | [kod-kalitesi/philosophy-of-software-design-turkce.md](../kod-kalitesi/philosophy-of-software-design-turkce.md) |
| Head First Design Patterns | [kod-kalitesi/head-first-design-patterns-turkce.md](../kod-kalitesi/head-first-design-patterns-turkce.md) |
| Unit Testing | [kod-kalitesi/unit-testing-turkce.md](../kod-kalitesi/unit-testing-turkce.md) |
| Domain-Driven Design | [ddd-turkce.md](ddd-turkce.md) |
| Fundamentals of Software Architecture | [fundamentals-of-software-architecture-turkce.md](fundamentals-of-software-architecture-turkce.md) |
| Building Microservices | [building-microservices-turkce.md](building-microservices-turkce.md) |
| Designing Data-Intensive Applications | [veri-sistemler/ddia-turkce.md](../veri-sistemler/ddia-turkce.md) |

### Kaynaklar

- Robert C. Martin, *Clean Architecture: A Craftsman's Guide to Software
  Structure and Design*, Prentice Hall, 2017.
- Robert C. Martin, [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), 2012.
- Alistair Cockburn, [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/), 2005.
- Jeffrey Palermo, [The Onion Architecture: part 1](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/), 2008.
- Simon Brown, *Clean Architecture* kitabının 34. bölümü ("The Missing
  Chapter"); ayrıca [c4model.com](https://c4model.com/).
- Gerard Meszaros, *xUnit Test Patterns: Refactoring Test Code*,
  Addison-Wesley, 2007 (Humble Object).
- Mark Seemann, *Dependency Injection in .NET*, Manning, 2011 (Composition
  Root).
- Edsger W. Dijkstra, "Go To Statement Considered Harmful",
  *Communications of the ACM*, 1968.
- Barbara Liskov, "Data Abstraction and Hierarchy", *SIGPLAN Notices*, 1988.
- D. Sculley ve diğ., "Machine Learning: The High Interest Credit Card of
  Technical Debt", SE4ML Workshop, NIPS 2014.
