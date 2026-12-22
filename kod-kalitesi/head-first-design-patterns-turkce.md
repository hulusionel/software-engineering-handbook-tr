# 🎨 Head First Design Patterns — Türkçe Kapsamlı Rehber

> **Kitap:** Eric Freeman & Elisabeth Robson, *Head First Design Patterns*,
> ikinci baskı (O'Reilly, 2020). İlk baskı 2004'te Kathy Sierra ve Bert Bates'in
> de yazar olarak yer aldığı kadroyla çıkmıştı. İkinci baskı Java 8'e göre
> güncellendi; örnekler hâlâ Java.

Bu rehber kitabın çevirisi değil. Kitabın anlattığı fikirleri kendi
örneklerimizle, TypeScript (Node 24) üzerinden anlatıyor. Kitabın ördek, pizza,
kahve gibi örneklerine yer yer kısaca değiniyoruz ama kodu ve hikâyeleri
kendimiz kuruyoruz. Örneklerin çoğu kurgusal bir online market şirketi olan
**Kuzey Market**'in backend'inden geliyor.

Kitabın asıl katkısı pattern kataloğu değil. Pattern'ların hepsi zaten 1994'te
Gamma, Helm, Johnson ve Vlissides'in (*Gang of Four*, kısaca GoF) yazdığı
*Design Patterns: Elements of Reusable Object-Oriented Software* kitabında var.
Head First'ün yaptığı şey, her pattern'ın arkasındaki **tasarım ilkesini**
öne çıkarmak. Bölümleri okurken "bu pattern'ın adı ne" sorusundan çok "burada
hangi ilke çalışıyor, neyi neden ayırdık" sorusunu takip edersen kitaptan
alacağın şey kalıcı olur.

Rehberi okurken aklında tutman gereken üç fikir:

1. Pattern bir **kod parçası** değil, tekrar eden bir **problem + çözüm fikri +
   bedel** üçlüsü. Aynı pattern iki projede çok farklı koda dönüşebilir.
2. Her pattern bir şeyi esnek yaparken başka bir şeyi karmaşıklaştırır.
   Esnekliğe ihtiyacın yoksa bedeli boşa ödersin
   ([Bölüm 19](#19--pattern-fever-aşırı-mühendislik-ve-yapay-zeka)).
3. GoF ve Head First, sınıf tabanlı Java/C++ dünyası için yazıldı. JavaScript ve
   TypeScript'te first-class function, closure, module, generator ve yerleşik
   `Proxy` var. Bazı pattern'lar bu dillerde tek satıra iner, bazıları dile
   gömülüdür. Her bölümde "Modern TypeScript'te" başlığı altında bunu ayrıca
   konuşuyoruz.

---

## 📖 İçindekiler

1. [Design Pattern Nedir?](#1--design-pattern-nedir)
2. [Kitabın Tasarım Prensipleri](#2--kitabın-tasarım-prensipleri)
3. [Strategy Pattern](#3--strategy-pattern)
4. [Observer Pattern](#4--observer-pattern)
5. [Decorator Pattern](#5--decorator-pattern)
6. [Factory Pattern'ları: Simple Factory, Factory Method, Abstract Factory](#6--factory-patternları-simple-factory-factory-method-abstract-factory)
7. [Singleton Pattern](#7--singleton-pattern)
8. [Command Pattern](#8--command-pattern)
9. [Adapter Pattern](#9--adapter-pattern)
10. [Facade Pattern ve Principle of Least Knowledge](#10--facade-pattern-ve-principle-of-least-knowledge)
11. [Template Method Pattern ve Hollywood Principle](#11--template-method-pattern-ve-hollywood-principle)
12. [Iterator Pattern](#12--iterator-pattern)
13. [Composite Pattern](#13--composite-pattern)
14. [State Pattern](#14--state-pattern)
15. [Proxy Pattern](#15--proxy-pattern)
16. [Compound Patterns: MVC](#16--compound-patterns-mvc)
17. [Leftover Patterns: Kitabın Ekindeki Dokuz Pattern](#17--leftover-patterns-kitabın-ekindeki-dokuz-pattern)
18. [Hangi Problemde Hangi Pattern?](#18--hangi-problemde-hangi-pattern)
19. [Pattern Fever: Aşırı Mühendislik ve Yapay Zeka](#19--pattern-fever-aşırı-mühendislik-ve-yapay-zeka)
20. [Özet ve Kaynaklar](#20--özet-ve-kaynaklar)

---

## 1. 🧩 Design Pattern Nedir?

### Tanım

Pattern fikri yazılımdan değil mimarlıktan gelir. Christopher Alexander 1977'de
*A Pattern Language* kitabında şehir ve bina tasarımında tekrar eden problemler
için isimli çözümler kataloglamıştı. GoF bu fikri nesne yönelimli tasarıma
taşıdı. Head First kitabın son bölümlerinde pattern'ı kabaca şöyle tanımlar:
**belirli bir bağlamda (context), tekrar eden bir problemin (problem) çözümü
(solution).**

Bu üçlünün her parçası önemli:

- **Bağlam:** Pattern'ın geçerli olduğu durum. "Birden fazla ödeme yöntemin
  var ve yenileri eklenecek" bir bağlamdır.
- **Problem:** Ulaşmak istediğin hedef ve o bağlamdaki kısıtlar. "Yeni yöntem
  eklerken checkout kodunu değiştirmek istemiyorum."
- **Çözüm:** Hedefe ulaştıran, başkalarının da uygulayabileceği genel bir
  tasarım. "Her yöntemi ortak bir interface'in arkasına koy, checkout yalnızca
  interface'i bilsin."

Bir de dördüncü parça var ve kitaplar bunu en az vurgulayan kısım: **sonuçlar
(consequences)**. GoF kataloğunda her pattern'ın bir "Consequences" bölümü
vardır. Pattern'ı uyguladığında ne kazandığını ve neyi kaybettiğini anlatır.
Pattern'ı doğru kullanmak büyük ölçüde bu bölümü ciddiye almaktır.

### Pattern bir kod şablonu değil

Pattern kopyalanıp yapıştırılacak bir kod parçası değildir. Bir tasarım
fikridir ve her projede o projenin diline, framework'üne, ihtiyacına göre
farklı koda dönüşür. Strategy pattern Java'da bir interface ve üç sınıf olarak
görünürken TypeScript'te bir fonksiyon tipi ve üç fonksiyon olarak görünebilir.
İkisi de aynı pattern'dır çünkü aynı problemi aynı fikirle çözer.

Pattern'ların en somut faydası **ortak kelime dağarcığıdır**. Code review'da
"buraya bir Decorator koyalım" dediğinde karşındaki kişi tek kelimeden yapıyı,
niyeti ve bedeli anlar. Head First bu konuya ayrı bir bölüm ayırır: pattern'ları
bilmek, takımla daha kısa ve daha az yanlış anlaşılan cümlelerle konuşmayı
sağlar.

### GoF kataloğu ve Head First'ün kapsamı

GoF 23 pattern tanımlar ve onları üç gruba ayırır:

| Grup | Neyle ilgilenir? | Pattern'lar |
|---|---|---|
| **Creational** | Nesnelerin nasıl oluşturulduğu | Abstract Factory, Builder, Factory Method, Prototype, Singleton |
| **Structural** | Sınıf ve nesnelerin nasıl birleştirildiği | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | Nesnelerin sorumlulukları nasıl paylaştığı ve nasıl iletişim kurduğu | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

Head First bu 23 pattern'ın 14'ünü ayrıntılı işler, kalan 9'unu ekteki
"Leftover Patterns" bölümünde birkaç sayfayla tanıtır. Kitabın sırası şöyle:

| Bölüm | Konu | Bu bölümde tanıtılan ilke |
|---|---|---|
| 1 | Strategy (kitabın girişi, ördek simülatörü) | Encapsulate what varies, program to an interface, favor composition over inheritance |
| 2 | Observer (hava durumu istasyonu) | Loose coupling |
| 3 | Decorator (kahve dükkânı) | Open-Closed Principle |
| 4 | Factory Method, Abstract Factory ve Simple Factory deyimi (pizza dükkânı) | Dependency Inversion Principle |
| 5 | Singleton | — |
| 6 | Command (ev otomasyonu kumandası) | — |
| 7 | Adapter ve Facade | Principle of Least Knowledge |
| 8 | Template Method (çay ve kahve) | Hollywood Principle |
| 9 | Iterator ve Composite (restoran menüleri) | Single Responsibility Principle |
| 10 | State (sakız makinesi) | — |
| 11 | Proxy | — |
| 12 | Compound Patterns ve MVC | — |
| 13 | Pattern'larla gerçek dünyada yaşamak | — |
| Ek | Leftover Patterns: Bridge, Builder, Chain of Responsibility, Flyweight, Interpreter, Mediator, Memento, Prototype, Visitor | — |

Builder da kitapta var: ekteki dokuz pattern'dan biri olarak, birkaç sayfalık
kısa bir tanıtımla.

### Bu rehberde her pattern nasıl anlatılıyor?

Her pattern için aynı soruları cevaplamaya çalışıyoruz:

1. **Problem:** Pattern olmadan kod nasıl görünüyor ve nerede acıtıyor?
2. **Prensip:** Hangi tasarım ilkesi işin içinde?
3. **Yapı:** Rol isimleri ve ilişkileri (mermaid diyagramı).
4. **TypeScript örneği:** Çalışan, strict mode uyumlu kod.
5. **Backend'de gerçek kullanım:** Bir servis yazarken nerede karşına çıkar?
6. **Modern TypeScript'te:** Dil özellikleri pattern'ı nasıl değiştiriyor?
7. **Ne zaman kullanma:** Pattern'ın bedeli ve onu gereksiz kılan durumlar.

---

## 2. 🧭 Kitabın Tasarım Prensipleri

Head First'ü diğer pattern kitaplarından ayıran şey, pattern'ları dokuz tasarım
ilkesi üzerine kurmasıdır. Pattern'ları unutsan bile bu ilkeleri hatırlarsan
çoğu pattern'ı kendin yeniden keşfedebilirsin. İlkelerin İngilizce adlarını
koruyoruz çünkü literatürde ve code review'da bu adlarla geçerler.

```mermaid
mindmap
  root(("Tasarım ilkeleri"))
    Değişimi yönet
      Encapsulate what varies
      Open-Closed
      Single Responsibility
    Bağımlılığı yönet
      Program to an interface
      Dependency Inversion
      Loose coupling
      Least Knowledge
    Yapıyı seç
      Composition over inheritance
      Hollywood Principle
```

### 2.1 Encapsulate what varies

Uygulamanda değişen kısımları bul ve onları değişmeyen kısımlardan ayır.
Kitabın ilk ve en temel ilkesi budur; neredeyse her pattern bu ilkenin bir
uygulamasıdır.

Neden işe yarar? Çünkü değişiklik maliyeti, değişen kodun ne kadar yere
dağıldığıyla orantılıdır. Kargo ücreti hesaplama kuralları her ay değişiyorsa
ve bu kurallar checkout, sepet özeti ve fatura kodunun içine dağılmışsa her
değişiklik üç yere dokunur ve üç yerde hata riski taşır. Kuralları tek bir
yere toplarsan değişiklik tek yere dokunur.

Bu ilkeyi uygulamanın ön koşulu, **neyin değiştiğini bilmektir**. Bunu tahminle
değil gözlemle bulmak en sağlıklısıdır: git geçmişinde sık değişen dosyalar,
product ekibinin sürekli yeni varyasyon istediği yerler, "bir tane daha
ekleyelim" denilen listeler. Henüz değişmemiş bir şeyi "belki değişir" diye
soyutlamak bu ilkenin değil, aşırı mühendisliğin ürünüdür.

### 2.2 Program to an interface, not an implementation

Kodunu somut sınıflara değil, onların sözleşmesine (interface, abstract class
ya da TypeScript'te bir tip) göre yaz. Buradaki "interface" kelimesi Java'nın
`interface` anahtar kelimesini değil, **supertype** fikrini anlatır: çağıran
kod nesnenin ne yapabildiğini bilsin, nasıl yapıldığını ve hangi sınıf olduğunu
bilmesin.

```ts
// Çağıran kod yalnızca sözleşmeyi biliyor.
interface PaymentMethod {
  charge(amountKurus: number, orderId: string): Promise<string>;
}

async function checkout(
  method: PaymentMethod,
  orderId: string,
  totalKurus: number,
): Promise<string> {
  // Hangi sınıf geldiği önemli değil; kart, havale, cüzdan olabilir.
  return method.charge(totalKurus, orderId);
}
```

TypeScript'te bu ilke Java'dakinden daha ucuzdur çünkü tip sistemi
**structural**'dır: bir nesnenin `PaymentMethod` sayılması için
`implements PaymentMethod` demesine gerek yok, gerekli metotlara sahip olması
yeterli. Testte iki satırlık bir obje literal ile sahte bir ödeme yöntemi
yazabilirsin.

### 2.3 Favor composition over inheritance

Davranışı kalıtımla (IS-A) almak yerine, davranışı taşıyan bir nesneye sahip
olarak (HAS-A) almayı tercih et.

Kalıtımın üç bilinen sorunu var:

- **Derleme anında sabitlenir.** Bir sınıfın üst sınıfını çalışma anında
  değiştiremezsin. Bir alanın içindeki nesneyi değiştirebilirsin.
- **Kırılgan üst sınıf (fragile base class).** Üst sınıfa eklenen bir metot
  bütün alt sınıflara sızar. Kitabın ilk bölümündeki meşhur örnekte üst sınıfa
  eklenen `fly()` metodu yüzünden plastik oyuncak ördekler de uçmaya başlar.
- **Kombinasyon patlaması.** İki bağımsız eksende varyasyon varsa (ör. ödeme
  yöntemi × taksit politikası) kalıtımla her kombinasyon için bir sınıf
  gerekir. Composition ile iki ekseni ayrı nesnelerde tutarsın.

"Favor" kelimesi önemli: kalıtım yasak değil. Gerçek bir IS-A ilişkisi varsa ve
alt sınıf üst sınıfın sözleşmesini bozmuyorsa (Liskov Substitution) kalıtım
doğru araç olabilir. Template Method pattern'ı bilerek kalıtım kullanır.

### 2.4 Strive for loosely coupled designs between objects that interact

Etkileşen nesneler birbirleri hakkında olabildiğince az şey bilsin. Observer
bölümünde göreceğimiz gibi, olayı yayınlayan nesne dinleyicilerin kim olduğunu
bilmeden onlara haber verebilir. Gevşek bağlı iki parçadan biri değiştiğinde
diğerinin değişme ihtimali düşüktür.

### 2.5 Open-Closed Principle

Sınıflar genişlemeye açık, değişikliğe kapalı olmalı. Yeni bir davranış
eklemek için mevcut, test edilmiş kodu düzenlemek yerine yeni kod ekleyebilmek
istiyoruz. Decorator bu ilkenin ders kitabı örneğidir.

Head First burada önemli bir uyarı yapar: her şeyi OCP'ye uygun yapmaya
çalışmak hem imkânsız hem zararlıdır. Her genişleme noktası bir soyutlama
katmanı demektir. İlkeyi yalnızca **değişmesi muhtemel** yerlere uygula.

### 2.6 Dependency Inversion Principle

Soyutlamalara bağımlı ol, somut sınıflara bağımlı olma. Daha açık hâliyle:
üst seviye modüller (iş kuralları) alt seviye modüllere (veritabanı, HTTP
istemcisi) bağımlı olmasın; ikisi de bir soyutlamaya bağımlı olsun.

"Inversion" kelimesi neyi tersine çeviriyor? Klasik katmanlı tasarımda
bağımlılık okları yukarıdan aşağı akar: `OrderService` → `MongoOrderRepository`.
DIP uygulandığında `OrderService` kendi ihtiyacını bir interface olarak tanımlar
(`OrderRepository`) ve alt seviye modül bu interface'i uygular. Artık alt
seviye modül üst seviyenin tanımladığı soyutlamaya bağımlıdır. Ok tersine döner.

```mermaid
flowchart LR
  subgraph BEFORE["DIP öncesi"]
    S1["OrderService"] --> M1["MongoOrderRepository"]
  end
  subgraph AFTER["DIP sonrası"]
    S2["OrderService"] --> I2["OrderRepository (interface)"]
    M2["MongoOrderRepository"] -.->|implements| I2
  end
```

### 2.7 Principle of Least Knowledge

"Talk only to your immediate friends": bir metot yalnızca kendi nesnesiyle,
parametre olarak aldığı nesnelerle, kendi oluşturduğu nesnelerle ve kendi
alanlarıyla konuşsun. Başka bir metodun döndürdüğü nesnenin metotlarını zincir
hâlinde çağırmasın. Literatürde *Law of Demeter* adıyla da bilinir. Facade
bölümünde örnekleriyle işliyoruz.

### 2.8 Hollywood Principle

"Don't call us, we'll call you." Üst seviye bileşen, alt seviye bileşenleri ne
zaman ve nasıl çağıracağına kendisi karar verir; alt seviye bileşenler sisteme
takılır ama üst seviyeyi çağırmaz. Template Method, framework'ler ve
callback'ler bu ilkeye dayanır. Template Method bölümünde ayrıntılı.

### 2.9 Single Responsibility Principle

Bir sınıfın değişmek için tek bir nedeni olmalı. Kitap bu ilkeyi Iterator
bölümünde tanıtır: bir koleksiyon hem elemanlarını saklamak hem de onları
dolaşmak zorunda kalırsa iki ayrı nedenle değişir. Dolaşmayı ayrı bir nesneye
(iterator) vermek sorumluluğu böler.

"Tek neden" ifadesini "tek metot" ya da "tek iş" diye okumamak gerekir. Neden,
genelde bir **paydaş** ya da bir **değişim kaynağıdır**: muhasebe kuralları,
veritabanı şeması, API formatı. Aynı paydaşın isteğiyle birlikte değişen
şeylerin aynı yerde durması normaldir.

### SOLID ile ilişki

Head First ilkeleri SOLID başlığı altında toplamaz, ama örtüşme büyüktür:

| SOLID | Head First'teki karşılığı |
|---|---|
| **S**ingle Responsibility | Aynı adla, Bölüm 9 |
| **O**pen-Closed | Aynı adla, Bölüm 3 |
| **L**iskov Substitution | Ayrı bir ilke olarak yok; composition tercihi ve "interface'e programla" ilkesinin arka planında var |
| **I**nterface Segregation | Ayrı bir ilke olarak yok |
| **D**ependency Inversion | Aynı adla, Bölüm 4 |

---

## 3. 🎯 Strategy Pattern

### Problem

Kuzey Market'in checkout servisi kargo ücretini hesaplıyor. İlk sürümde tek bir
kural vardı: 300 TL altı siparişlere 40 TL kargo. Sonra kurallar çoğaldı:
premium üyelere kargo bedava, aynı gün teslimatta ek ücret, kampanya
dönemlerinde sabit ücret. Kod şuna dönüştü:

```ts
// Her yeni kural bu fonksiyona bir dal daha ekliyor.
function shippingFee(order: Order): number {
  if (order.customer.isPremium) {
    return 0;
  } else if (order.deliveryType === 'same-day') {
    return order.totalKurus >= 30_000 ? 2_000 : 6_000;
  } else if (campaign.isActive()) {
    return campaign.flatFeeKurus;
  } else {
    return order.totalKurus >= 30_000 ? 0 : 4_000;
  }
}
```

Bu fonksiyonun sorunları:

- Yeni bir kural eklemek mevcut, çalışan kodu değiştirmeyi gerektiriyor (OCP
  ihlali).
- Kuralların hepsi birbirine bağlı: sıralamayı değiştirirsen davranış değişir.
- Tek bir kuralı izole test edemiyorsun; her testte bütün dalları hesaba
  katman gerekiyor.
- Hangi kuralın uygulanacağı kararı ile kuralın kendisi aynı yerde.

Kitap aynı problemi ördek simülatörüyle anlatır: üst sınıfa `fly()` eklenince
uçmaması gereken ördek türleri de uçmaya başlar ve her alt sınıfta metodu boş
override etmek gerekir. Kalıtım, değişen davranışı paylaşmak için yanlış
araçtır.

### Prensip

Üç ilke birlikte çalışıyor:

- **Encapsulate what varies:** Değişen şey kargo hesaplama kuralı. Onu
  checkout'tan ayır.
- **Program to an interface:** Checkout somut kurala değil, "kargo ücreti
  hesaplayan bir şey" sözleşmesine bağımlı olsun.
- **Composition over inheritance:** Checkout kuralı miras almasın, bir kurala
  sahip olsun.

### Tanım

GoF'un tanımını kendi cümlelerimizle verirsek: bir algoritma ailesi tanımla,
her birini ayrı bir nesneye koy ve birbirinin yerine kullanılabilir yap.
Algoritma, onu kullanan istemciden bağımsız olarak değişebilsin.

### Yapı

```mermaid
classDiagram
  class Checkout {
    -strategy: ShippingStrategy
    +total(order) number
  }
  class ShippingStrategy {
    <<interface>>
    +fee(order) number
  }
  class StandardShipping {
    +fee(order) number
  }
  class SameDayShipping {
    +fee(order) number
  }
  class PremiumShipping {
    +fee(order) number
  }
  Checkout o-- ShippingStrategy
  ShippingStrategy <|.. StandardShipping
  ShippingStrategy <|.. SameDayShipping
  ShippingStrategy <|.. PremiumShipping
```

Roller:

- **Context** (`Checkout`): Stratejiyi kullanan nesne. Stratejinin hangisi
  olduğunu bilmez.
- **Strategy** (`ShippingStrategy`): Ortak sözleşme.
- **Concrete Strategy:** Her bir algoritma.

### TypeScript örneği: sınıflarla

```ts
type DeliveryType = 'standard' | 'same-day';

interface Order {
  readonly totalKurus: number; // Para hesabında float kullanmıyoruz.
  readonly deliveryType: DeliveryType;
  readonly isPremiumCustomer: boolean;
}

interface ShippingStrategy {
  fee(order: Order): number;
}

class StandardShipping implements ShippingStrategy {
  constructor(
    private readonly freeAboveKurus: number,
    private readonly feeKurus: number,
  ) {}

  fee(order: Order): number {
    return order.totalKurus >= this.freeAboveKurus ? 0 : this.feeKurus;
  }
}

class SameDayShipping implements ShippingStrategy {
  fee(order: Order): number {
    return order.totalKurus >= 30_000 ? 2_000 : 6_000;
  }
}

class PremiumShipping implements ShippingStrategy {
  fee(): number {
    return 0;
  }
}

class Checkout {
  constructor(private readonly shipping: ShippingStrategy) {}

  total(order: Order): number {
    return order.totalKurus + this.shipping.fee(order);
  }
}
```

Dikkat: `PremiumShipping.fee()` parametre almıyor ama yine de
`ShippingStrategy`'yi karşılıyor. TypeScript'te daha az parametre alan bir
fonksiyon, daha fazla parametre bekleyen bir tipe atanabilir. Bu bilinçli bir
dil kuralı ve `Array.prototype.map` callback'lerinin çalışmasını sağlayan şey.

### Stratejiyi kim seçer?

Pattern stratejinin **nasıl kullanılacağını** çözer, **hangisinin seçileceğini**
çözmez. Seçim mantığı bir yere yazılmak zorunda. Kötü bir yere yazarsan baştaki
if-else zincirini sadece taşımış olursun. İyi seçenekler:

```ts
// Seçim mantığı tek bir yerde ve test edilebilir.
function pickShipping(order: Order): ShippingStrategy {
  if (order.isPremiumCustomer) return new PremiumShipping();
  if (order.deliveryType === 'same-day') return new SameDayShipping();
  return new StandardShipping(30_000, 4_000);
}
```

Bu fonksiyonda hâlâ if var. Fark şu: koşullar yalnızca **seçimi** yapıyor,
hesaplama mantığı stratejilerin içinde. Yeni bir strateji eklemek bu fonksiyona
bir satır ekler, mevcut stratejilere dokunmaz. Seçim kuralı config'den veya bir
feature flag'den geliyorsa bir `Map<string, ShippingStrategy>` registry'si de
iyi çalışır.

### Modern TypeScript'te: strateji bir fonksiyondur

Java'da bir davranışı parametre olarak geçirmenin tek yolu (Java 8 lambda'larına
kadar) onu bir nesneye sarmaktı. JavaScript'te fonksiyonlar first-class
değerlerdir. Tek metotlu bir strateji interface'i çoğu zaman bir **fonksiyon
tipi** olarak yazılır:

```ts
type ShippingFee = (order: Order) => number;

const standard =
  (freeAboveKurus: number, feeKurus: number): ShippingFee =>
  (order) => (order.totalKurus >= freeAboveKurus ? 0 : feeKurus);

const sameDay: ShippingFee = (order) =>
  order.totalKurus >= 30_000 ? 2_000 : 6_000;

const premium: ShippingFee = () => 0;

function total(order: Order, fee: ShippingFee): number {
  return order.totalKurus + fee(order);
}
```

Bu kod sınıflı sürümle **aynı pattern'dır**. `standard(30_000, 4_000)` bir
closure döndürür; closure, sınıftaki `private readonly` alanların yaptığı işi
yapar. Aslında her gün kullandığın birçok API Strategy'dir:
`array.sort((a, b) => a.price - b.price)` bir karşılaştırma stratejisi alır.

Ne zaman sınıf, ne zaman fonksiyon?

- **Fonksiyon:** Strateji tek bir işlemden oluşuyorsa ve durum taşımıyorsa.
- **Sınıf veya obje:** Strateji birden fazla ilişkili metottan oluşuyorsa
  (`fee()` + `estimatedDeliveryDate()` + `label()`), ya da ağır bağımlılıkları
  (HTTP client, cache) varsa ve bunları constructor'da almak istiyorsan.

### Backend'de gerçek kullanım

- **Fiyatlandırma ve indirim kuralları.** En klasik kullanım.
- **Retry/backoff politikası.** Bir HTTP client'a "nasıl bekleyeceğini"
  strateji olarak verirsin: sabit bekleme, exponential backoff, full jitter.
- **Serileştirme.** JSON, Protobuf, Avro encoder'ları aynı interface'in
  arkasında.
- **Kimlik doğrulama.** Passport.js'in her "strategy"si (JWT, OAuth, local)
  adını doğrudan bu pattern'dan alır.
- **A/B testi.** Deney varyantlarının her biri bir strateji, seçimi deney
  servisi yapar.

Retry politikası örneği, stratejinin neden "algoritma" kelimesiyle tanımlandığını
iyi gösterir:

```ts
import { randomInt } from 'node:crypto';

type Backoff = (attempt: number) => number; // ms cinsinden bekleme

// Full jitter: önce üst sınır (cap) uygulanır, sonra 0..sınır arası rastgele
// seçilir. Böylece aynı anda hata alan istemciler aynı anda tekrar denemez.
const fullJitter =
  (baseMs: number, capMs: number): Backoff =>
  (attempt) => {
    const ceiling = Math.min(capMs, baseMs * 2 ** attempt);
    return randomInt(0, ceiling + 1);
  };

const fixed =
  (ms: number): Backoff =>
  () => ms;
```

### Ne zaman kullanma

- **Tek bir algoritma varsa** ve ikincisi için somut bir talep yoksa. "Belki bir
  gün başka bir kargo firması gelir" diye interface + factory + tek
  implementasyon yazmak, bugün okunabilirliği bozar ve yarın gelecek ihtiyacı
  büyük ihtimalle yanlış tahmin eder.
- **Varyasyonlar sadece veri farkıysa.** Üç kargo kuralı sadece eşik ve ücret
  bakımından farklıysa üç strateji değil, üç config satırı yeterli:
  `{ freeAboveKurus: 30_000, feeKurus: 4_000 }`.
- **İstemci stratejiler arasındaki farkı bilmek zorundaysa.** Strateji, istemcinin
  hangi stratejiyi kullandığını umursamadığı durumlar için tasarlandı. Farklı
  stratejiler farklı parametreler istiyorsa ortak interface zorlama olur.

### Kendini test et

- Strategy ile basit bir callback arasındaki fark nedir? Kavramsal olarak
  yok. Bir callback, tek metotlu bir stratejidir. Pattern dili bize bu
  callback'in **değiştirilebilir bir algoritma** olduğunu söyler.
- Context stratejiyi çalışma anında değiştirebilmeli mi? Kitaptaki örnekte
  setter ile değiştirilir. Gerçek servislerde genelde istek başına seçilir ve
  Context immutable tutulur; bu, eşzamanlı isteklerin birbirinin stratejisini
  ezmesini önler.

---

## 4. 👁️ Observer Pattern

### Problem

Kuzey Market'te bir sipariş oluşturulduğunda birkaç şey olması gerekiyor:
müşteriye e-posta gitsin, depo hazırlık listesine eklensin, analitik sisteme
olay yazılsın, sadakat puanı hesaplansın. İlk sürüm şöyle:

```ts
class OrderService {
  async create(input: CreateOrderInput): Promise<Order> {
    const order = await this.repo.insert(input);
    await this.email.sendConfirmation(order);
    await this.warehouse.enqueue(order);
    await this.analytics.track('order_created', order);
    await this.loyalty.award(order);
    return order;
  }
}
```

Sorunlar:

- `OrderService` dört farklı ekibin koduna bağımlı. Analitik ekibi yeni bir
  olay istediğinde sipariş servisinin kodu değişiyor.
- E-posta servisi yavaşsa sipariş oluşturma yavaşlıyor. E-posta servisi hata
  verirse sipariş oluşturma hata veriyor, oysa sipariş veritabanına çoktan
  yazıldı.
- Test etmek için dört bağımlılığın hepsini sahtelemek gerekiyor.

Kitap aynı durumu bir hava durumu istasyonuyla anlatır: ölçüm değiştiğinde
istasyon her ekranı tek tek, adıyla güncelliyorsa yeni bir ekran eklemek
istasyon kodunu değiştirmeyi gerektirir.

### Prensip

**Loose coupling.** Olayı üreten taraf (subject) olayı tüketenlerin kim
olduğunu, kaç tane olduğunu, ne yaptığını bilmesin. Sadece "beni dinleyenlere
haber veririm" sözleşmesini bilsin.

### Tanım

Nesneler arasında bire-çok bir bağımlılık tanımla: bir nesnenin durumu
değiştiğinde ona bağlı tüm nesneler haberdar edilsin ve kendilerini
güncellesin. Kitap bunu gazete aboneliğine benzetir: yayıncı yayınlar,
aboneler abone olur veya aboneliği bırakır, yayıncı abonelerin kim olduğuyla
ilgilenmez.

### Yapı

```mermaid
classDiagram
  class Subject~E~ {
    <<interface>>
    +subscribe(observer) Unsubscribe
    +notify(event) void
  }
  class Observer~E~ {
    <<interface>>
    +update(event) void
  }
  class OrderEvents {
    -observers: Set~Observer~
    +subscribe(observer) Unsubscribe
    +notify(event) void
  }
  class EmailNotifier {
    +update(event) void
  }
  class LoyaltyAwarder {
    +update(event) void
  }
  Subject <|.. OrderEvents
  Observer <|.. EmailNotifier
  Observer <|.. LoyaltyAwarder
  OrderEvents o-- "0..*" Observer
```

Bildirim akışı:

```mermaid
sequenceDiagram
  participant S as OrderService
  participant E as OrderEvents (subject)
  participant M as EmailNotifier
  participant L as LoyaltyAwarder
  M->>E: subscribe()
  L->>E: subscribe()
  S->>E: notify(OrderCreated)
  E->>M: update(OrderCreated)
  E->>L: update(OrderCreated)
  Note over E: Subject sadece listeyi dolaşır,<br/>observer'ların ne yaptığını bilmez
  M->>E: unsubscribe()
```

### TypeScript örneği: elle yazılmış subject

```ts
type Unsubscribe = () => void;
type Listener<E> = (event: E) => void;

class Subject<E> {
  // Set: aynı listener iki kez eklenmesin, silmek O(1) olsun.
  readonly #listeners = new Set<Listener<E>>();

  subscribe(listener: Listener<E>): Unsubscribe {
    this.#listeners.add(listener);
    // Aboneliği bırakma fonksiyonunu döndürmek, observer'ın subject'e
    // ayrıca referans tutma ihtiyacını ortadan kaldırır.
    return () => this.#listeners.delete(listener);
  }

  notify(event: E): void {
    // Kopya üzerinde dolaş: bir listener bildirim sırasında abonelikten
    // çıkarsa dolaşım bozulmasın.
    for (const listener of [...this.#listeners]) {
      try {
        listener(event);
      } catch (err) {
        // Bir observer'ın hatası diğerlerini engellemesin.
        console.error('listener failed', err);
      }
    }
  }
}

interface OrderCreated {
  readonly orderId: string;
  readonly customerId: string;
  readonly totalKurus: number;
}

const orderCreated = new Subject<OrderCreated>();

const stop = orderCreated.subscribe((e) => {
  console.log(`puan hesapla: ${e.customerId}`);
});

orderCreated.notify({
  orderId: 'o-1',
  customerId: 'c-7',
  totalKurus: 45_000,
});
stop(); // Artık bu listener çağrılmaz.
```

Örnekteki iki küçük ayrıntı gerçek hayatta sık görülen iki hatayı önlüyor:
listener'ları kopya üzerinde dolaşmak ve her listener'ı ayrı `try/catch`'e
almak. Bunlar yapılmazsa bir observer'ın hatası diğer observer'ların çalışmasını
sessizce engeller.

### Push ve pull modeli

Kitap iki bildirim modelini karşılaştırır:

- **Push:** Subject değişen veriyi event'in içinde gönderir (yukarıdaki örnek).
  Observer ihtiyacı olmayan alanları da alır.
- **Pull:** Subject sadece "değiştim" der, observer ihtiyacı olan veriyi
  subject'in getter'larından çeker. Observer'lar farklı veri istiyorsa daha
  esnektir.

Kitap pull modelini genellikle daha doğru bulur. Dağıtık sistemlerde ise bu
tercih bir ödünleşmedir: pull modelinde observer'ın veriyi okuduğu anda veri
yeniden değişmiş olabilir. Bu yüzden event'e en azından `version` veya
`updatedAt` koymak, observer'ın eski veriyle çalışıp çalışmadığını anlamasını
sağlar.

### Modern TypeScript'te: EventEmitter ve EventTarget

JavaScript dünyasında Observer dile yakın bir yerde, platformun içinde gelir:

- **Node.js `EventEmitter`** (`node:events`): Node'un stream'leri, HTTP
  server'ı, process nesnesi bunun üzerine kurulu.
- **`EventTarget`**: Tarayıcıdaki DOM olaylarının altındaki API. Node 15'ten
  beri Node'da da global olarak var.

```ts
import { EventEmitter } from 'node:events';

// Event isimlerini ve payload tiplerini tek yerde tanımla.
interface OrderEventMap {
  created: [OrderCreated];
  cancelled: [{ orderId: string; reason: string }];
}

// @types/node, EventEmitter'ı generic bir event map ile tiplemeye izin verir.
const orderEvents = new EventEmitter<OrderEventMap>();

orderEvents.on('created', (e) => {
  console.log(`depoya bildir: ${e.orderId}`);
});

orderEvents.emit('created', {
  orderId: 'o-2',
  customerId: 'c-9',
  totalKurus: 12_000,
});
```

`EventEmitter` ile ilgili bilinmesi gereken davranışlar:

- **`emit()` senkrondur.** Listener'lar sırayla, `emit()` dönmeden çalışır.
  Yavaş bir listener emit eden kodu bekletir.
- **Listener'daki hata emit edene döner.** Bir listener throw ederse `emit()`
  da throw eder ve sonraki listener'lar çalışmaz. Elle yazdığımız subject'teki
  `try/catch` bu yüzden vardı.
- **`async` listener'ların hatası yakalanmaz.** Bir `async` listener reject
  ederse `emit()` bunu beklemez; sonuç unhandled rejection olur. Node'un
  `captureRejections` seçeneği bu durumda rejection'ı `'error'` event'ine
  yönlendirir.
- **`'error'` event'i özeldir.** Dinleyicisi olmayan bir `'error'` emit
  edilirse process çöker.
- **Unutulan listener bellek sızıntısıdır.** Aynı event'e 10'dan fazla listener
  eklendiğinde Node `MaxListenersExceededWarning` basar. Bu uyarı genelde her
  istekte `on()` çağırıp `off()` çağırmayı unuttuğunu gösterir.

### Backend'de gerçek kullanım ve sınırları

In-process Observer (EventEmitter) ile dağıtık event'leri (Kafka, SQS, SNS)
karıştırmamak gerekir. İkisi de aynı fikrin uygulamasıdır ama garantileri çok
farklıdır:

| | In-process (EventEmitter) | Message broker (Kafka, SQS) |
|---|---|---|
| Process çökerse | Event kaybolur | Broker'da kalır |
| Teslim garantisi | Yok | At-least-once (genelde) |
| Listener hatası | Emit edeni etkiler | Ayrı consumer, retry ve DLQ |
| Sıralama | Kayıt sırası | Partition/key bazında |
| Uygun olduğu yer | Aynı process içinde gevşek bağ | Servisler arası, kaybı kabul edilemeyen olaylar |

Siparişin e-postası kaybolursa müşteri şikâyet eder. Bu yüzden ilk örnekteki
problemi production'da genelde şöyle çözeriz: sipariş ve "OrderCreated"
event'i aynı transaction'da veritabanına yazılır (**transactional outbox**),
ayrı bir süreç outbox'ı okuyup broker'a yayınlar, her tüketici servis kendi
consumer'ını çalıştırır. Consumer'lar idempotent yazılır çünkü at-least-once
teslimatta aynı event iki kez gelebilir. Mesaj sipariş id'si ile key'lenir ve
sırasız gelen event'leri ayırt edebilmek için bir `version` taşır. Mimari
olarak bu hâlâ Observer'dır; sadece subject ile observer arasına kalıcı bir
kuyruk girmiştir.

### Ne zaman kullanma

- **Akışın sırası önemliyse ve okunabilir kalması gerekiyorsa.** Observer
  kontrol akışını görünmez yapar. `create()` metodunu okuyan biri hangi
  kodların çalışacağını göremez; bunun için tüm `subscribe` çağrılarını
  araması gerekir. İki adımlı, hep birlikte değişen bir iş için doğrudan çağrı
  daha anlaşılırdır.
- **Tüketici sonucu döndürmek zorundaysa.** Observer'lar fire-and-forget'tir.
  Subject, observer'ın sonucunu bekleyip kullanacaksa bu bir Observer değil,
  bir bağımlılıktır.
- **Kaybı kabul edilemeyen olaylar için in-process emitter yeterli değildir.**
  Yukarıdaki tabloya bak.

---

## 5. 🎁 Decorator Pattern

### Problem

Kuzey Market'in ürün servisi, stok bilgisini bir dış tedarikçi API'sinden
okuyan bir `StockClient` kullanıyor. Zamanla bu client'a ek davranışlar
istendi:

- Her çağrı loglansın ve süresi metriklere yazılsın.
- Geçici hatalarda tekrar denensin (retry).
- Aynı ürünün stoğu 30 saniye boyunca cache'ten dönsün.
- Testlerde ve bazı iç araçlarda bunların bazıları kapalı olsun.

Kalıtımla çözmeye çalışırsan şuna varırsın:

```text
StockClient
├── LoggingStockClient
├── RetryingStockClient
├── CachingStockClient
├── LoggingRetryingStockClient
├── LoggingCachingStockClient
├── RetryingCachingStockClient
└── LoggingRetryingCachingStockClient
```

Üç bağımsız özellik 2³ = 8 kombinasyon üretiyor (hiçbir özelliğin olmadığı
temel sınıf dahil). Dördüncü özellik eklenince 16 olur. Üstelik sıralama da
önemli: cache retry'ın içinde mi dışında mı? Kalıtım sıralamayı da sınıf
adına gömmeyi gerektirir. Kitap aynı patlamayı kahve dükkânı örneğiyle
gösterir: her içecek ve her ek malzeme kombinasyonu için ayrı sınıf.

### Prensip

**Open-Closed Principle.** `StockClient`'a dokunmadan ona yeni davranış
eklemek istiyoruz. Decorator'ın yolu şu: nesneyi aynı interface'i uygulayan
başka bir nesneyle **sar**. Sarmalayıcı işini yapar ve çağrıyı içerideki
nesneye iletir.

### Tanım

Bir nesneye çalışma anında, dinamik olarak ek sorumluluklar ekle. Decorator,
davranış genişletmek için alt sınıf üretmeye esnek bir alternatiftir. Kilit
nokta: **decorator, sardığı nesneyle aynı tiptedir**. Bu yüzden decorator'ı
saran başka bir decorator olabilir ve istemci aradaki farkı göremez.

### Yapı

```mermaid
classDiagram
  class StockClient {
    <<interface>>
    +getStock(sku) Promise~number~
  }
  class HttpStockClient {
    +getStock(sku) Promise~number~
  }
  class StockClientDecorator {
    <<abstract>>
    #inner: StockClient
    +getStock(sku) Promise~number~
  }
  class LoggingStockClient {
    +getStock(sku) Promise~number~
  }
  class RetryingStockClient {
    +getStock(sku) Promise~number~
  }
  class CachingStockClient {
    +getStock(sku) Promise~number~
  }
  StockClient <|.. HttpStockClient
  StockClient <|.. StockClientDecorator
  StockClientDecorator o-- StockClient : inner
  StockClientDecorator <|-- LoggingStockClient
  StockClientDecorator <|-- RetryingStockClient
  StockClientDecorator <|-- CachingStockClient
```

Diyagramdaki tuhaf görünen ilişkiye dikkat: `StockClientDecorator` hem
`StockClient`'ı **uyguluyor** (IS-A) hem de bir `StockClient`'a **sahip**
(HAS-A). Kitap bunu açıkça söyler: burada kalıtım/interface davranış almak için
değil, **tip uyumu** için kullanılıyor. Davranış composition'dan geliyor.

### TypeScript örneği

```ts
interface StockClient {
  getStock(sku: string): Promise<number>;
}

class HttpStockClient implements StockClient {
  constructor(private readonly baseUrl: string) {}

  async getStock(sku: string): Promise<number> {
    const res = await fetch(`${this.baseUrl}/stock/${sku}`, {
      // Dış çağrıda timeout yoksa yavaş tedarikçi bizi de kilitler.
      signal: AbortSignal.timeout(2_000),
    });
    if (!res.ok) throw new HttpError(res.status);
    const body = (await res.json()) as { quantity: number };
    return body.quantity;
  }
}

class HttpError extends Error {
  constructor(readonly status: number) {
    super(`HTTP ${status}`);
  }
}
```

Decorator'lar:

```ts
class LoggingStockClient implements StockClient {
  constructor(private readonly inner: StockClient) {}

  async getStock(sku: string): Promise<number> {
    const started = performance.now();
    try {
      return await this.inner.getStock(sku);
    } finally {
      const ms = Math.round(performance.now() - started);
      console.info({ op: 'getStock', sku, ms });
    }
  }
}

class CachingStockClient implements StockClient {
  readonly #cache = new Map<string, { value: number; expiresAt: number }>();

  constructor(
    private readonly inner: StockClient,
    private readonly ttlMs: number,
  ) {}

  async getStock(sku: string): Promise<number> {
    const hit = this.#cache.get(sku);
    if (hit && hit.expiresAt > Date.now()) return hit.value;
    const value = await this.inner.getStock(sku);
    this.#cache.set(sku, { value, expiresAt: Date.now() + this.ttlMs });
    return value;
  }
}
```

Retry decorator'ı, Strategy bölümündeki backoff stratejisini kullanır. Okuma
işlemi idempotent olduğu için retry güvenli. Sipariş oluşturma gibi idempotent
olmayan bir işlemi bu decorator ile sarmak çift sipariş üretebilir.

```ts
import { setTimeout as sleep } from 'node:timers/promises';

const isRetryable = (err: unknown): boolean =>
  err instanceof HttpError ? err.status >= 500 : true;

class RetryingStockClient implements StockClient {
  constructor(
    private readonly inner: StockClient,
    private readonly maxAttempts: number,
    private readonly backoff: Backoff,
  ) {}

  async getStock(sku: string): Promise<number> {
    for (let attempt = 0; ; attempt++) {
      try {
        return await this.inner.getStock(sku);
      } catch (err) {
        const last = attempt + 1 >= this.maxAttempts;
        // 4xx kalıcı hatadır; tekrar denemek sonucu değiştirmez.
        if (last || !isRetryable(err)) throw err;
        await sleep(this.backoff(attempt));
      }
    }
  }
}
```

Bileşimi tek yerde, uygulamanın başlangıcında kurarsın:

```ts
const stock: StockClient = new LoggingStockClient(
  new CachingStockClient(
    new RetryingStockClient(
      new HttpStockClient('https://supplier.example.com'),
      3,
      fullJitter(100, 2_000),
    ),
    30_000,
  ),
);
```

### Sıralama davranışı değiştirir

Decorator zincirinde sıra bir tasarım kararıdır. Yukarıdaki zincirde bir
çağrının izlediği yol:

```mermaid
sequenceDiagram
  participant C as Çağıran
  participant L as LoggingStockClient
  participant K as CachingStockClient
  participant R as RetryingStockClient
  participant H as HttpStockClient
  C->>L: getStock("sku-1")
  L->>K: getStock("sku-1")
  alt cache hit
    K-->>L: 12
  else cache miss
    K->>R: getStock("sku-1")
    R->>H: deneme 1
    H-->>R: 503
    R->>H: deneme 2 (jitter sonrası)
    H-->>R: 12
    R-->>K: 12
    K-->>L: 12
  end
  L-->>C: 12 (süre loglandı)
```

Sırayı değiştirince ne olur?

- **Logging en dışta:** Kullanıcının gördüğü toplam süreyi (retry'lar dahil)
  loglarsın. Logging'i `HttpStockClient`'ın hemen dışına koyarsan her denemeyi
  ayrı loglarsın. İkisi de geçerli; ne ölçmek istediğine bağlı.
- **Cache retry'ın dışında:** Cache hit olduğunda retry hiç devreye girmez.
  Tersini yaparsan (retry cache'in dışında) cache her denemede tekrar
  sorgulanır; anlamsız.

### Decorator, middleware ve TypeScript `@decorator` sözdizimi

Bu üçü sık karıştırılır.

**Fonksiyon sarmalayıcıları (higher-order function) Decorator'dır.** Tek
metotlu bir interface'i sarmak için sınıf yazmak zorunda değilsin:

```ts
type Handler = (req: Request) => Promise<Response>;

const withTiming =
  (next: Handler): Handler =>
  async (req) => {
    const started = performance.now();
    const res = await next(req);
    console.info({ path: new URL(req.url).pathname,
      ms: Math.round(performance.now() - started) });
    return res;
  };
```

`withTiming(handler)` aynı tipte (`Handler`) bir değer döndürüyor. Yani
pattern'ın kilit şartı, "sarılan ve saran aynı tipte olsun", sağlanıyor.

**Express middleware'i tam olarak Decorator değildir.** Express'te
middleware'ler `(req, res, next)` imzasıyla bir **zincir** oluşturur; her
halka isteği işler, isterse `next()` ile sıradakine verir, isterse cevabı
kendisi yazıp zinciri keser. Bu yapı GoF'taki **Chain of Responsibility**'ye
daha yakındır ([Bölüm 17](#17--leftover-patterns-kitabın-ekindeki-dokuz-pattern)).
Middleware handler'ı sarmaz; ikisi de aynı listede yan yana durur. Koa'nın
`await next()` ile çalışan "onion" modeli Decorator'a daha çok benzer, çünkü
her middleware sonrakinin etrafını sarar ve hem önce hem sonra kod
çalıştırabilir. Pratik farkı küçük, ama birine "Express middleware'leri
Decorator'dır" demek yanlış bir zihinsel model kurar.

**TypeScript'in `@decorator` sözdizimi ayrı bir şeydir.** TypeScript 5.0, TC39
decorator önerisini (stage 3) destekler. Bu sözdizimi bir sınıfı, metodu veya
alanı tanım anında değiştiren bir **metaprogramlama** aracıdır. GoF
Decorator'ını uygulamak için kullanılabilir (ör. bir `@logged` metot
decorator'ı), ama iki fark önemli: sözdizimsel decorator **tanım anında ve
sınıfın tüm örneklerine** uygulanır, GoF Decorator ise **çalışma anında ve tek
bir nesneye**. Ayrıca NestJS gibi framework'lerin `@Injectable()`,
`@Controller()` gibi decorator'ları çoğunlukla metadata işaretlemek için
kullanılır, nesne sarmak için değil.

### Gerçek dünyadan örnekler

- **Java I/O:** Kitabın verdiği klasik örnek. `BufferedInputStream`,
  `FileInputStream`'i sarar; ikisi de `InputStream`'dir.
- **Node.js stream'leri:** `pipeline(fileStream, zlib.createGzip(), output)`
  benzer bir sarma yapısıdır, ama burada her halka ayrı bir stream; daha çok
  bir pipeline.
- **HTTP client'lar:** Logging, retry, cache, circuit breaker, auth header
  ekleme gibi kesişen sorumluluklar (cross-cutting concerns) neredeyse her
  zaman decorator olarak eklenir.
- **Repository'ler:** `CachedProductRepository`, `ProductRepository`'yi sarar.

### Ne zaman kullanma

- **Çok fazla küçük nesne.** Decorator, tasarımı çok sayıda küçük sınıfa
  böler. Stack trace'ler uzar ve hata ayıklarken "bu çağrı hangi katmandan
  geçti?" sorusu zorlaşır. Kitap da bunu pattern'ın bedeli olarak açıkça
  belirtir.
- **Somut tipe bakan kod.** Bir yerde `if (client instanceof HttpStockClient)`
  varsa decorator'la sardığın anda o kontrol bozulur. Decorator yalnızca
  istemci interface'e programlanmışsa güvenlidir.
- **Tek bir sabit kombinasyon.** Logging + retry her zaman birlikte ve hep aynı
  sırayla kullanılıyorsa, onları tek bir sınıfta yazmak daha okunabilir
  olabilir.
- **Kitabın kahve örneğindeki fiyat hesabı.** Sabit bir fiyat listesi için
  decorator zinciri kurmak iyi bir öğretim örneğidir, ama gerçek bir
  e-ticaret sisteminde ek malzemeler bir liste olarak veride tutulur ve toplam
  `reduce` ile hesaplanır. Decorator, **davranış** eklemek için güçlüdür; veri
  toplamak için genelde gereksizdir.

---

## 6. 🏭 Factory Pattern'ları: Simple Factory, Factory Method, Abstract Factory

Kitabın en uzun bölümlerinden biri bu. "Factory" adı üç farklı şeyi
anlatır ve bunlar sık karıştırılır:

| | Nedir? | GoF pattern'ı mı? |
|---|---|---|
| **Simple Factory** | Nesne oluşturma kodunu tek bir sınıfa/fonksiyona toplamak | Hayır. Kitap bunu açıkça bir programlama deyimi (idiom) olarak tanıtır |
| **Factory Method** | Hangi nesnenin oluşturulacağına alt sınıfların karar verdiği bir metot | Evet (creational, class scope) |
| **Abstract Factory** | Birbiriyle ilişkili nesne ailelerini oluşturan bir interface | Evet (creational, object scope) |

### Problem: `new` bir bağımlılıktır

`new SmsNotifier()` yazdığın her yer `SmsNotifier` sınıfına bağımlıdır. Bu
kendi başına sorun değil. Sorun, hangi sınıfın oluşturulacağı bir koşula bağlı
olduğunda ve bu koşul kod tabanının birçok yerinde tekrarlandığında başlar:

```ts
// Bu blok sipariş, kampanya ve hesap servislerinde kopyalanmış durumda.
let notifier: Notifier;
if (channel === 'sms') notifier = new SmsNotifier(smsConfig);
else if (channel === 'push') notifier = new PushNotifier(fcmConfig);
else notifier = new EmailNotifier(smtpConfig);
```

Yeni bir kanal (ör. WhatsApp) eklemek bütün kopyalara dokunmayı gerektirir.
Encapsulate what varies: değişen şey **hangi nesnenin oluşturulduğu**.

### 6.1 Simple Factory

Oluşturma kararını tek bir yere taşı:

```ts
interface Notifier {
  send(to: string, text: string): Promise<void>;
}

type Channel = 'sms' | 'push' | 'email';

interface NotifierDeps {
  readonly sms: SmsConfig;
  readonly push: PushConfig;
  readonly email: SmtpConfig;
}

function createNotifier(channel: Channel, deps: NotifierDeps): Notifier {
  switch (channel) {
    case 'sms':
      return new SmsNotifier(deps.sms);
    case 'push':
      return new PushNotifier(deps.push);
    case 'email':
      return new EmailNotifier(deps.email);
    default: {
      // Yeni bir Channel eklenip burası unutulursa derleme hatası alırız.
      const unreachable: never = channel;
      throw new Error(`unknown channel: ${String(unreachable)}`);
    }
  }
}
```

`never` kontrolü TypeScript'e özgü küçük ama değerli bir teknik: `Channel`
union'ına `'whatsapp'` eklendiğinde `default` dalında `channel` artık `never`
olmaz ve derleyici hata verir. Böylece "factory'yi güncellemeyi unuttum" hatası
çalışma anına kalmaz.

Simple Factory'nin bir pattern olmaması onu kötü yapmaz. Çoğu backend'de
ihtiyacın olan şey tam olarak budur.

### 6.2 Factory Method

Simple Factory'de oluşturma kararı ayrı bir nesnede. Factory Method'da ise karar
bir **sınıf hiyerarşisinin** içinde, alt sınıflara bırakılır. Üst sınıf bir iş
akışı tanımlar ve akışın bir adımında ihtiyaç duyduğu nesneyi soyut bir metotla
ister. Hangi somut nesnenin döneceğine alt sınıf karar verir.

Kitap bunu farklı şehirlerin farklı pizza stilleri üreten şubeleriyle anlatır:
sipariş süreci (hazırla, pişir, kes, kutula) her şubede aynı, ama hangi pizza
nesnesinin oluşturulacağı şubeye göre değişir.

Bizim örneğimiz: Kuzey Market her gece rapor üretiyor. Rapor üretme akışı aynı
(veriyi çek, satırlara dönüştür, yaz, yükle), ama çıktı formatı rapora göre
değişiyor.

```mermaid
classDiagram
  class ReportJob {
    <<abstract>>
    +run(date) Promise~void~
    #createWriter()* ReportWriter
  }
  class FinanceReportJob {
    #createWriter() ReportWriter
  }
  class OpsReportJob {
    #createWriter() ReportWriter
  }
  class ReportWriter {
    <<interface>>
    +write(rows) Buffer
    +extension: string
  }
  class CsvWriter
  class JsonLinesWriter
  ReportJob <|-- FinanceReportJob
  ReportJob <|-- OpsReportJob
  ReportWriter <|.. CsvWriter
  ReportWriter <|.. JsonLinesWriter
  ReportJob ..> ReportWriter : kullanır
  FinanceReportJob ..> CsvWriter : oluşturur
  OpsReportJob ..> JsonLinesWriter : oluşturur
```

```ts
type Row = Readonly<Record<string, string | number>>;

interface ReportWriter {
  readonly extension: string;
  write(rows: readonly Row[]): Buffer;
}

abstract class ReportJob {
  constructor(private readonly storage: BlobStore) {}

  // İş akışı üst sınıfta sabit.
  async run(date: string): Promise<void> {
    const rows = await this.loadRows(date);
    const writer = this.createWriter(); // factory method
    const key = `${this.name}/${date}.${writer.extension}`;
    await this.storage.put(key, writer.write(rows));
  }

  protected abstract readonly name: string;
  protected abstract loadRows(date: string): Promise<Row[]>;
  // Hangi writer'ın oluşturulacağına alt sınıf karar verir.
  protected abstract createWriter(): ReportWriter;
}

class FinanceReportJob extends ReportJob {
  protected readonly name = 'finance';

  constructor(storage: BlobStore, private readonly finance: FinanceRepo) {
    super(storage);
  }

  protected loadRows(date: string): Promise<Row[]> {
    // Tek sorgu, gün için toplu sonuç; satır başına sorgu yok.
    return this.finance.dailyTotals(date);
  }

  protected createWriter(): ReportWriter {
    return new CsvWriter(';'); // Muhasebe dosyayı Excel'de açıyor.
  }
}
```

Factory Method'un özü şu: üst sınıftaki `run()`, `ReportWriter`'ın somut
sınıfını hiç bilmeden onu kullanır. Bu, Template Method'a
([Bölüm 11](#11--template-method-pattern-ve-hollywood-principle)) çok benzer;
aslında Factory Method, adımlarından biri "bir nesne oluştur" olan özel bir
Template Method'dur.

### 6.3 Abstract Factory

Bazen tek bir nesne değil, **birlikte çalışması gereken bir nesne ailesi**
oluşturman gerekir ve ailenin üyeleri karıştırılmamalıdır. Kitapta bu, her
bölgenin pizzalarında kendi malzeme setini (hamur, sos, peynir) kullanmasıdır;
bir bölgenin hamuru başka bölgenin sosuyla karışmamalı.

Backend'deki karşılığı: Kuzey Market hem bulutta hem de geliştiricilerin
makinesinde çalışıyor. Bulutta dosyalar S3'e, kuyruk mesajları SQS'e gidiyor;
yerelde ise bunların yerine dosya sistemi ve bellek içi kuyruk kullanılıyor.
S3 + bellek içi kuyruk gibi karışık bir kombinasyon hem anlamsız hem de
hata kaynağı.

```mermaid
classDiagram
  class InfraFactory {
    <<interface>>
    +blobStore() BlobStore
    +queue(name) Queue
  }
  class AwsInfraFactory
  class LocalInfraFactory
  class BlobStore {
    <<interface>>
  }
  class Queue {
    <<interface>>
  }
  class S3BlobStore
  class SqsQueue
  class FsBlobStore
  class MemoryQueue
  InfraFactory <|.. AwsInfraFactory
  InfraFactory <|.. LocalInfraFactory
  BlobStore <|.. S3BlobStore
  BlobStore <|.. FsBlobStore
  Queue <|.. SqsQueue
  Queue <|.. MemoryQueue
  AwsInfraFactory ..> S3BlobStore
  AwsInfraFactory ..> SqsQueue
  LocalInfraFactory ..> FsBlobStore
  LocalInfraFactory ..> MemoryQueue
```

```ts
interface InfraFactory {
  blobStore(): BlobStore;
  queue(name: string): Queue;
}

class AwsInfraFactory implements InfraFactory {
  constructor(private readonly cfg: AwsConfig) {}

  blobStore(): BlobStore {
    return new S3BlobStore(this.cfg.bucket, this.cfg.region);
  }

  queue(name: string): Queue {
    return new SqsQueue(`${this.cfg.queuePrefix}${name}`, this.cfg.region);
  }
}

class LocalInfraFactory implements InfraFactory {
  blobStore(): BlobStore {
    return new FsBlobStore('./.data');
  }

  queue(): Queue {
    return new MemoryQueue();
  }
}

// Uygulamanın geri kalanı sadece InfraFactory'yi bilir.
function buildApp(infra: InfraFactory): App {
  return new App(infra.blobStore(), infra.queue('orders'));
}
```

Abstract Factory'nin bedeli şu: aileye yeni bir **ürün türü** eklemek (ör.
`cache()`) interface'i ve **bütün** factory'leri değiştirmeyi gerektirir. Yeni
bir **aile** eklemek (ör. `GcpInfraFactory`) ise kolaydır. Pattern, aile
sayısının ürün türü sayısından daha sık değiştiği durumlar için uygundur.

Bir uyarı: `MemoryQueue` ile yerelde test etmek, production'daki SQS
davranışını (visibility timeout, at-least-once, mesaj boyutu limiti) test
etmez. Entegrasyon testlerinde LocalStack gibi gerçek davranışı taklit eden
bir altyapı kullanmak, bellek içi sahtelerden daha çok hata yakalar.

### Prensip: Dependency Inversion

Kitap DIP'i bu bölümde tanıtır. Factory'siz kodda üst seviye `PizzaStore`
(bizde `ReportJob`) bütün somut ürün sınıflarına bağımlıydı. Factory ile iki
taraf da bir soyutlamaya (`ReportWriter`) bağımlı oldu.

Kitap DIP'e uymak için üç yönerge verir ve hemen ardından bunların kesin kural
değil, uğraşılacak hedefler olduğunu ekler:

- Somut bir sınıfa referans tutan değişken olmasın (factory kullan).
- Somut bir sınıftan türetme yapma.
- Üst sınıfta uygulanmış bir metodu override etme.

Bu yönergeleri harfiyen uygulayan bir kod tabanı yazılamaz; `new Date()` bile
somut bir sınıf oluşturur. Önemli olan, **değişmesi muhtemel** somut sınıfları
soyutlamanın arkasına koymaktır. `Date` ya da `Map` değişmeyecek, onları
doğrudan kullanmak sorun değil.

### Modern TypeScript'te

- **Factory çoğu zaman bir fonksiyondur.** `createNotifier(channel, deps)`
  yeterli; `NotifierFactory` sınıfına gerek yok.
- **Registry ile switch'ten kurtulmak:** Kanal listesi eklentilerle büyüyorsa
  `Map<Channel, (deps) => Notifier>` kullanılabilir. Bedeli: `never` kontrolü
  ile gelen derleme zamanı güvencesini kaybedersin.
- **Constructor parametreleri ve DI.** Modern backend'de Abstract Factory'nin
  rolünü çoğu zaman uygulamanın **composition root**'u üstlenir: `main.ts`'te
  ortama göre doğru implementasyonlar oluşturulur ve constructor'lardan
  geçirilir. Ayrı bir factory interface'i ancak aynı ailenin birden fazla
  örneğini çalışma anında oluşturman gerekiyorsa (ör. tenant başına ayrı
  bağlantı) değer katar.

### Backend'de gerçek kullanım

- Konfigürasyona göre bildirim kanalı, ödeme sağlayıcısı, depolama backend'i
  seçmek (Simple Factory).
- Test ve production altyapısını ayırmak (Abstract Factory veya composition
  root).
- Framework'lerde genişleme noktaları: bir base class'ın `createXxx()` metodunu
  override ederek kendi implementasyonunu takmak (Factory Method).

### Ne zaman kullanma

- **Tek bir somut sınıf varsa.** `UserServiceFactory` → `new UserService()`
  dışında hiçbir şey yapmayan bir factory, okuyucuya "burada bir varyasyon
  var" diye yanlış bir sinyal verir.
- **Factory Method için kalıtım hiyerarşisi kurmak gerekiyorsa.** Sadece bir
  nesne oluşturma adımını değiştirmek için alt sınıf açmak yerine, o nesneyi
  constructor'dan almak (composition) genelde daha basittir.
- **Abstract Factory'de ürün türleri sık değişiyorsa.** Yukarıdaki bedel
  bölümüne bak.

---

## 7. 🔒 Singleton Pattern

### Problem

Bazı kaynakların process içinde tek bir örneği olmalı: veritabanı connection
pool'u, metrik registry'si, bir thread pool. Kitap bunu bir çikolata
fabrikasındaki kazan kontrolcüsüyle anlatır: aynı fiziksel kazanı kontrol eden
iki nesne olursa biri kazanı boşaltırken diğeri doldurmaya çalışabilir.

Mongo bağlantısı için somut hâli: her istek `new MongoClient(uri)` çağırıp
bağlanırsa her istek kendi pool'unu açar ve veritabanının bağlantı limiti
dakikalar içinde dolar.

### Tanım

Bir sınıfın yalnızca tek bir örneği olmasını garanti et ve bu örneğe global
bir erişim noktası sağla. Tanımda **iki ayrı iş** var: tekliği garanti etmek ve
global erişim. Singleton'ın sorunlarının çoğu ikinci kısımdan gelir.

### Yapı

```mermaid
classDiagram
  class Singleton {
    -instance$: Singleton
    -Singleton()
    +getInstance()$ Singleton
    +operation() void
  }
```

Private constructor dışarıdan `new` çağrısını engeller. Statik
`getInstance()` ilk çağrıda örneği oluşturur, sonrakilerde aynı örneği döner.

### Klasik hâli ve Java'daki thread-safety meselesi

Kitabın bu bölümünün büyük kısmı Java'ya özgü bir problemle ilgilenir: iki
thread aynı anda `getInstance()`'a girerse ikisi de `instance == null` görüp
iki örnek oluşturabilir. Kitap üç çözüm karşılaştırır: metodu `synchronized`
yapmak (basit ama her çağrıda kilit maliyeti), örneği sınıf yüklenirken
oluşturmak (eager), ve `volatile` ile double-checked locking. 2. baskıda bir de
`enum` ile singleton yazmayı önerir. Bu noktayı Java ile göstermek anlamlı,
çünkü problem Java'nın bellek modeline özgü:

```java
public class MetricsRegistry {
  // volatile olmadan başka bir thread yarı kurulmuş nesneyi görebilir.
  private static volatile MetricsRegistry instance;

  private MetricsRegistry() {}

  public static MetricsRegistry getInstance() {
    if (instance == null) {                 // 1. kontrol: kilitsiz, hızlı
      synchronized (MetricsRegistry.class) {
        if (instance == null) {             // 2. kontrol: kilit altında
          instance = new MetricsRegistry();
        }
      }
    }
    return instance;
  }
}
```

JavaScript'te bu problem bu biçimde yok: bir Node process'inde JavaScript kodu
tek bir event loop thread'inde çalışır, iki senkron kod parçası aynı anda
`getInstance()` içinde olamaz. Ama **asenkron** başlatma kendi yarış
durumunu getirir, aşağıda göreceğiz.

### TypeScript'te klasik Singleton

```ts
class MetricsRegistry {
  static #instance: MetricsRegistry | undefined;
  readonly #counters = new Map<string, number>();

  private constructor() {}

  static get instance(): MetricsRegistry {
    MetricsRegistry.#instance ??= new MetricsRegistry();
    return MetricsRegistry.#instance;
  }

  inc(name: string): void {
    this.#counters.set(name, (this.#counters.get(name) ?? 0) + 1);
  }
}

MetricsRegistry.instance.inc('orders_created');
```

### Modern JavaScript'te: modül zaten tek örnektir

Node'da bir modül ilk `import` edildiğinde çalıştırılır ve sonucu cache'lenir.
Sonraki `import`'lar aynı modül örneğini alır. Bu yüzden şu kod pratikte bir
singleton'dır:

```ts
// metrics.ts
const counters = new Map<string, number>();

export function inc(name: string): void {
  counters.set(name, (counters.get(name) ?? 0) + 1);
}
```

Ama "modül = singleton" garantisi sanıldığı kadar güçlü değil:

- **Cache, çözümlenmiş dosya yoluna göre tutulur.** Aynı paket
  `node_modules` içinde iki farklı sürümle iki kez kurulmuşsa (bağımlılık
  ağacında sık olur) iki ayrı "singleton" oluşur.
- **CommonJS ve ESM ayrı yüklenebilir.** Hem `require` hem `import` ile
  yüklenen dual-package'larda aynı kütüphanenin iki kopyası oluşabilir
  ("dual package hazard").
- **Worker thread'ler ve cluster.** Her `worker_threads` worker'ı ve her
  `cluster` process'i kendi modül grafiğini yükler. "Tek örnek" process başına
  veya worker başına tektir, uygulama başına değil.
- **Test runner'lar modül registry'sini sıfırlayabilir.** Jest her test
  dosyası için ayrı modül registry'si kullanır.

### Asenkron başlatmadaki yarış

Veritabanı bağlantısı gibi asenkron başlatılan bir kaynağı "lazy singleton"
yapmak klasik bir hataya açıktır:

```ts
// HATALI: iki eşzamanlı çağrı iki ayrı client ve iki pool oluşturur.
let client: MongoClient | undefined;

export async function getClient(): Promise<MongoClient> {
  if (!client) {
    const c = new MongoClient(uri);
    await c.connect(); // Bu bekleme sırasında ikinci çağrı da buraya girer.
    client = c;
  }
  return client;
}
```

İlk çağrı `await c.connect()` satırında beklerken event loop başka işlere
geçer. İkinci bir istek `getClient()`'ı çağırdığında `client` hâlâ
`undefined`'dır ve ikinci bir client oluşturulur. Thread yok ama yarış var.
Doğru yol, sonucu değil **promise'i** cache'lemektir:

```ts
let clientPromise: Promise<MongoClient> | undefined;

export function getClient(): Promise<MongoClient> {
  // Bütün eşzamanlı çağrılar aynı promise'i, yani aynı bağlantıyı bekler.
  clientPromise ??= connect().catch((err: unknown) => {
    // Başarısız bağlantı kalıcı olarak cache'lenmesin; sonraki çağrı
    // yeniden denesin.
    clientPromise = undefined;
    throw err;
  });
  return clientPromise;
}

async function connect(): Promise<MongoClient> {
  const client = new MongoClient(uri, {
    serverSelectionTimeoutMS: 5_000,
    connectTimeoutMS: 5_000,
  });
  await client.connect();
  return client;
}
```

### Neden sorunlu kabul edilir?

Singleton GoF'un 23 pattern'ı içinde en çok eleştirilenidir. Bu bir görüş, ama
yaygın ve gerekçeli bir görüş. Eleştirilerin hepsi "global erişim" kısmından
gelir:

- **Gizli bağımlılık.** `OrderService`'in constructor'ına bakınca
  `MetricsRegistry`'ye bağımlı olduğunu göremezsin; metodun ortasında
  `MetricsRegistry.instance` çağrısı vardır. Bağımlılık imzada yoktur.
- **Test edilebilirlik.** Testte gerçek registry yerine bir sahte koymak için
  ya singleton'a bir `setInstance()` arka kapısı eklemen ya da modül mock'lama
  kütüphanelerine başvurman gerekir. Testler aynı global durumu paylaştığı
  için birbirini etkiler; sıraya bağımlı, paralel çalışmayan testler ortaya
  çıkar.
- **İki iş bir arada.** Sınıf hem kendi işini hem de kendi yaşam döngüsünü
  yönetir. Kitap da Singleton'ın Single Responsibility'yi ihlal ettiği
  eleştirisini aktarır.
- **"Tek" varsayımı genelde geçicidir.** Bugün tek veritabanı var; yarın
  okuma replikası için ikinci bir client gerekir ve kod tabanının her yerinde
  `Database.getInstance()` çağrıları vardır.

### Daha iyi yol: tek örnek oluştur, global yapma

Tekliği garanti etmekle global erişimi ayır. Örneği uygulamanın giriş
noktasında (composition root) **bir kez** oluştur ve ihtiyacı olanlara
constructor'dan ver:

```ts
// main.ts: bütün uzun ömürlü nesneler burada, bir kez oluşturulur.
const mongo = await connect();
const metrics = new MetricsRegistry();
const orders = new OrderService(new MongoOrderRepo(mongo.db()), metrics);
const server = createServer(orders);

// Kapanışta kaynaklar sırayla ve beklenerek bırakılır.
process.once('SIGTERM', async () => {
  await server.close();
  await mongo.close();
});
```

Bu yaklaşımda `OrderService` testte `new OrderService(fakeRepo, metrics)` ile
oluşturulur. Arka kapı yok, global durum yok, bağımlılıklar imzada görünüyor.
Pratikte hâlâ tek bir `db` örneği var; tekliği sınıf değil, uygulamanın
kurulumu garanti ediyor.

### Ne zaman kullanılabilir?

- **Gerçekten process başına tek olması gereken ve durumsuz ya da salt
  okunur kaynaklar:** logger, config nesnesi, metrik registry'si. Bunlar bile
  test edilebilirlik için constructor'dan verilebilir.
- **Kütüphane yazıyorsan** ve kullanıcıların DI kurmasını bekleyemiyorsan,
  makul bir varsayılan örnek sunmak (ama değiştirilmesine izin vermek)
  kabul edilebilir bir uzlaşmadır.

### Ne zaman kullanma

- İş mantığı taşıyan servisler, repository'ler, controller'lar. Bunlar için
  singleton kullanmak testleri kırılganlaştırır ve bağımlılıkları gizler.
- "Her yerden kolayca erişeyim" motivasyonu. Bu tekliğe değil, global
  değişkene duyulan ihtiyaçtır ve global değişkenin bütün sorunlarını taşır.

---

## 8. 📋 Command Pattern

### Problem

Kuzey Market'in iç yönetim panelinde kategori yöneticileri ürünler üzerinde
toplu işlemler yapıyor: fiyat değiştir, ürünü yayından kaldır, kategoriye
taşı. Üç istek geldi:

1. Yapılan işlem **geri alınabilsin** (yanlışlıkla 500 ürünün fiyatı
   değişirse).
2. Ağır işlemler **kuyruğa** alınıp arka planda çalışsın.
3. Her işlem **audit log**'a "kim, neyi, ne zaman" bilgisiyle yazılsın.

Panelin backend'inde her düğmenin handler'ı doğrudan servis metodunu çağırıyor:

```ts
router.post('/products/:id/price', async (req, res) => {
  await products.setPrice(req.params.id, req.body.priceKurus);
  res.sendStatus(204);
});
```

Bu yapıda "işlem" diye tutulabilecek, saklanabilecek, kuyruğa konabilecek veya
tersine çevrilebilecek bir şey yok. İşlem bir metot çağrısı olarak gerçekleşip
kayboluyor.

Kitap aynı problemi bir ev otomasyonu kumandasıyla anlatır: kumandanın
düğmeleri farklı üreticilerin cihazlarına (ışık, garaj kapısı, müzik seti)
bağlanabilmeli ve kumanda bu cihazların API'lerini bilmemeli.

### Tanım

Bir isteği bir **nesne** olarak kapsülle. Böylece istekleri parametre olarak
geçirebilir, kuyruğa koyabilir, loglayabilir ve geri alınabilir işlemleri
destekleyebilirsin.

Fikrin özü şu: "fiyatı değiştir" bir fiil. Command pattern bu fiili bir
**isme** dönüştürür: `ChangePriceCommand`. İsim olunca saklanabilir, taşınabilir,
sıraya konabilir.

### Yapı

```mermaid
classDiagram
  class Command {
    <<interface>>
    +execute() Promise~void~
    +undo() Promise~void~
  }
  class ChangePriceCommand {
    -productId: string
    -newPriceKurus: number
    -oldPriceKurus: number
    +execute() Promise~void~
    +undo() Promise~void~
  }
  class UnpublishCommand {
    +execute() Promise~void~
    +undo() Promise~void~
  }
  class ProductRepo {
    +getPrice(id) Promise~number~
    +setPrice(id, kurus) Promise~void~
  }
  class CommandRunner {
    -history: Command[]
    +run(cmd) Promise~void~
    +undoLast() Promise~void~
  }
  Command <|.. ChangePriceCommand
  Command <|.. UnpublishCommand
  ChangePriceCommand --> ProductRepo : receiver
  CommandRunner o-- Command : invoker
```

Roller:

- **Command:** `execute()` (ve gerekirse `undo()`) sözleşmesi.
- **Concrete Command:** İşlemin parametrelerini ve hangi nesne üzerinde
  çalışacağını tutar.
- **Receiver** (`ProductRepo`): İşi gerçekten yapan nesne.
- **Invoker** (`CommandRunner`): Command'ı çalıştıran ama ne yaptığını bilmeyen
  nesne. Kitaptaki kumanda.
- **Client:** Command'ı oluşturup invoker'a veren kod (HTTP handler).

### TypeScript örneği: undo destekli komutlar

```ts
interface Command {
  readonly label: string;
  execute(): Promise<void>;
  undo(): Promise<void>;
}

class ChangePriceCommand implements Command {
  #oldPriceKurus: number | undefined;

  constructor(
    private readonly repo: ProductRepo,
    private readonly productId: string,
    private readonly newPriceKurus: number,
  ) {}

  get label(): string {
    return `price:${this.productId}->${this.newPriceKurus}`;
  }

  async execute(): Promise<void> {
    // Undo için eski değeri execute anında yakalamak gerekir;
    // komut oluşturulduğu anda değil.
    this.#oldPriceKurus = await this.repo.getPrice(this.productId);
    await this.repo.setPrice(this.productId, this.newPriceKurus);
  }

  async undo(): Promise<void> {
    if (this.#oldPriceKurus === undefined) {
      throw new Error('undo before execute');
    }
    await this.repo.setPrice(this.productId, this.#oldPriceKurus);
  }
}

class CommandRunner {
  readonly #history: Command[] = [];

  constructor(private readonly audit: AuditLog) {}

  async run(cmd: Command, actor: string): Promise<void> {
    await cmd.execute();
    this.#history.push(cmd);
    await this.audit.write({ actor, action: cmd.label, at: new Date() });
  }

  async undoLast(actor: string): Promise<void> {
    const cmd = this.#history.pop();
    if (!cmd) return;
    await cmd.undo();
    await this.audit.write({
      actor,
      action: `undo ${cmd.label}`,
      at: new Date(),
    });
  }
}
```

Undo akışı:

```mermaid
sequenceDiagram
  participant H as HTTP handler (client)
  participant R as CommandRunner (invoker)
  participant C as ChangePriceCommand
  participant P as ProductRepo (receiver)
  H->>R: run(new ChangePriceCommand("p-1", 4990))
  R->>C: execute()
  C->>P: getPrice("p-1")
  P-->>C: 5990
  C->>P: setPrice("p-1", 4990)
  R->>R: history.push(cmd)
  H->>R: undoLast()
  R->>R: history.pop()
  R->>C: undo()
  C->>P: setPrice("p-1", 5990)
```

### Macro command ve null object

Kitap iki ek fikir verir:

- **Macro command:** Birden fazla komutu tek bir komut olarak çalıştırır.
  Toplu fiyat güncellemesi, her ürün için bir `ChangePriceCommand`'ı saran bir
  `MacroCommand` olabilir. Undo, komutları **ters sırayla** geri alır.
- **Null object:** Boş kumanda düğmesine "komut yok mu?" diye `if` yazmak
  yerine hiçbir şey yapmayan bir `NoCommand` koymak. Kontrol kodunu sadeleştirir.

Gerçek bir backend'de toplu işlemi 500 ayrı komut ve 500 ayrı sorgu olarak
çalıştırmak doğru değildir. Daha iyisi, toplu işlemi tek bir komut olarak
modellemek: `BulkChangePriceCommand` eski fiyatları tek bir `$in` sorgusuyla
okur ve yeni fiyatları tek bir `bulkWrite` ile yazar. Pattern sana birimi
seçme serbestisi veriyor; birimi veritabanının verimli çalıştığı boyutta seç.

### Undo'nun iki yolu

1. **Ters işlem (compensating action):** Yukarıdaki gibi, her komut kendi
   tersini bilir. Basit durumlarda yeterli.
2. **Snapshot (Memento):** İşlemden önce durumun kopyası saklanır, undo
   kopyayı geri yükler. Ters işlemi yazmak zor olduğunda kullanılır.

Paylaşılan durumda dikkat: kullanıcı A fiyatı 59,90'dan 49,90'a çekti, sonra
kullanıcı B 44,90 yaptı. A undo'ya basarsa fiyat 59,90'a mı dönmeli?
Basit undo B'nin değişikliğini sessizce ezer. Çözüm genelde **optimistic
concurrency**: undo yalnızca mevcut değer komutun yazdığı değerse (veya belge
versiyonu beklenen versiyonsa) uygulanır, aksi hâlde kullanıcıya çakışma
bildirilir.

### Command'ın dağıtık hâli: mesaj olarak komut

Kuyruğa koymak için komutun **serileştirilebilir** olması gerekir. Bir closure
veya bir repo referansı JSON'a çevrilemez. Bu yüzden kuyruğa giden komut sadece
**veridir**; onu çalıştıracak kod (handler) tüketici tarafındadır:

```ts
// Kuyruğa giden şey: saf veri, versiyonlu, idempotency key'li.
interface ChangePriceMsg {
  readonly type: 'ChangePrice';
  readonly schemaVersion: 1;
  readonly commandId: string; // idempotency key
  readonly productId: string; // partition key
  readonly newPriceKurus: number;
  readonly requestedBy: string;
}

// Tüketici tarafı: tipine göre handler seçer.
const handlers = {
  ChangePrice: async (msg: ChangePriceMsg, deps: Deps): Promise<void> => {
    // At-least-once teslimatta aynı mesaj iki kez gelebilir.
    if (await deps.processed.has(msg.commandId)) return;
    await deps.repo.setPrice(msg.productId, msg.newPriceKurus);
    await deps.processed.add(msg.commandId);
  },
};
```

Bu, CQRS mimarisindeki "command" kavramının ve iş kuyruklarının (BullMQ,
SQS consumer'ları) kökenidir. Mesajı ürün id'si ile key'lemek aynı ürün için
komutların sırasını korur; `commandId` ile tekrar gelen mesaj ikinci kez
işlenmez. Gerçek kodda "kontrol et, yaz, işaretle" üçlüsü atomik değildir;
işaretleme ile yazmayı aynı transaction'a almak ya da unique index'li bir
"processed" koleksiyonuna insert'i ilk adım yapmak gerekir.

### Modern TypeScript'te

Undo ve kuyruk gerekmiyorsa Command çoğu zaman bir closure'dır:

```ts
type Task = () => Promise<void>;

const tasks: Task[] = [
  () => products.setPrice('p-1', 4_990),
  () => products.unpublish('p-2'),
];
```

`setTimeout(fn)`, `queueMicrotask(fn)`, bir butonun `onClick` handler'ı:
hepsi "çalıştırılacak işi bir değer olarak geçir" fikrinin örnekleridir.
Undo gerektiğinde `{ execute, undo }` alanlı bir obje literal yeterli olur;
sınıf ancak komutun durumu (eski değer gibi) veya bağımlılıkları varsa gerekir.

### Backend'de gerçek kullanım

- Arka plan iş kuyrukları (job'lar komuttur).
- Audit log ve event sourcing'de "ne istendi" kaydı.
- Veritabanı migration'ları: her migration bir `up()` ve `down()` taşır.
- Saga'larda her adımın telafi (compensation) işlemi.

### Ne zaman kullanma

- Undo, kuyruk, log, yeniden deneme gibi ihtiyaçların hiçbiri yoksa. Bir HTTP
  handler'ın servis metodunu doğrudan çağırması tamamen sağlıklıdır; araya
  `Command` + `CommandHandler` + `CommandBus` koymak (sık görülen bir
  "kurumsal" kalıp) sadece dolaylılık ekler.
- Undo'nun anlamlı olmadığı işlemler: gönderilmiş bir e-posta, yapılmış bir
  ödeme geri "alınmaz", ancak telafi edilir (iade, düzeltme e-postası). Bu
  işlemlere `undo()` metodu koymak yanlış bir güven verir.

---

## 9. 🔌 Adapter Pattern

### Problem

Kuzey Market SMS gönderimi için yıllardır bir sağlayıcı kullanıyor. Yeni bir
sağlayıcıya geçilecek ama geçiş kademeli olacak: bir süre iki sağlayıcı da
çalışacak. Uygulamanın geri kalanı şu sözleşmeyi biliyor:

```ts
interface SmsSender {
  send(phone: string, text: string): Promise<{ messageId: string }>;
}
```

Yeni sağlayıcının SDK'sı ise bambaşka bir şekle sahip: farklı metot adı,
telefon numarası için farklı format, hata için exception yerine bir durum
kodu döndürüyor.

```ts
// Üçüncü taraf SDK, değiştiremeyiz.
interface AcmeSmsSdk {
  dispatch(req: {
    msisdn: string; // başında + olmadan: 905551112233
    body: string;
    sender: string;
  }): Promise<{ code: number; ref?: string; error?: string }>;
}
```

Uygulamadaki onlarca `SmsSender` kullanımını değiştirmek istemiyoruz. SDK'yı da
değiştiremeyiz.

### Tanım

Bir sınıfın interface'ini, istemcinin beklediği başka bir interface'e çevir.
Adapter, interface uyumsuzluğu yüzünden birlikte çalışamayan sınıfları
birlikte çalıştırır. Kitabın benzetmesi priz adaptörüdür: adaptör elektriği
değiştirmez, sadece fişin şeklini uydurur. Kitabın kod örneğinde bir hindi
nesnesi ördek interface'ine uyarlanır.

### Yapı

```mermaid
classDiagram
  class SmsSender {
    <<interface>>
    +send(phone, text) Promise~SendResult~
  }
  class AcmeSmsAdapter {
    -sdk: AcmeSmsSdk
    +send(phone, text) Promise~SendResult~
  }
  class AcmeSmsSdk {
    +dispatch(req) Promise~AcmeResult~
  }
  class NotificationService {
    -sms: SmsSender
  }
  NotificationService --> SmsSender : client
  SmsSender <|.. AcmeSmsAdapter : target
  AcmeSmsAdapter o-- AcmeSmsSdk : adaptee
```

Roller: **Target** (`SmsSender`, istemcinin beklediği), **Adaptee**
(`AcmeSmsSdk`, uyarlanan), **Adapter** (ikisi arasındaki çevirmen).

### TypeScript örneği

```ts
class SmsSendError extends Error {
  constructor(
    message: string,
    readonly retryable: boolean,
  ) {
    super(message);
  }
}

class AcmeSmsAdapter implements SmsSender {
  constructor(
    private readonly sdk: AcmeSmsSdk,
    private readonly senderName: string,
  ) {}

  async send(phone: string, text: string): Promise<{ messageId: string }> {
    const res = await withTimeout(
      this.sdk.dispatch({
        msisdn: phone.replace(/^\+/, ''), // E.164 -> sağlayıcı formatı
        body: text,
        sender: this.senderName,
      }),
      3_000,
    );
    if (res.code === 0 && res.ref) return { messageId: res.ref };
    // Sağlayıcının hata kodlarını bizim hata modelimize çeviriyoruz.
    // Hangi kodun geçici olduğunu bilen tek yer burası.
    const retryable = res.code >= 500;
    throw new SmsSendError(res.error ?? `acme code ${res.code}`, retryable);
  }
}

// SDK kendi timeout seçeneğini sunmuyorsa çağrıyı biz sınırlarız.
// Not: bu yalnızca beklemeyi keser, SDK'nın arka plandaki isteğini iptal
// etmez. SDK AbortSignal kabul ediyorsa onu kullanmak daha doğrudur.
async function withTimeout<T>(p: Promise<T>, ms: number): Promise<T> {
  let timer: NodeJS.Timeout | undefined;
  const timeout = new Promise<never>((_, reject) => {
    timer = setTimeout(() => reject(new Error(`timeout ${ms}ms`)), ms);
  });
  try {
    return await Promise.race([p, timeout]);
  } finally {
    clearTimeout(timer);
  }
}
```

Adapter'ın yaptığı üç çeviriye dikkat et:

1. **İsim ve imza:** `send(phone, text)` → `dispatch({ ... })`.
2. **Veri formatı:** `+90...` → `90...`.
3. **Hata modeli:** durum kodu → exception, ve hangi hatanın tekrar
   denenebilir olduğu bilgisi.

Üçüncüsü en çok ihmal edilen kısımdır. Sağlayıcının hata semantiğini
çevirmezsen, sağlayıcıya özgü bilgi (`code === 503`) uygulamanın içine sızar ve
adapter'ın koruduğu sınır delinir.

### Object adapter ve class adapter

Kitap iki türü ayırır:

- **Object adapter:** Adapter, adaptee'ye **sahip** olur (composition).
  Yukarıdaki örnek bu.
- **Class adapter:** Adapter hem target'tan hem adaptee'den **türer**. Çoklu
  kalıtım gerektirir. Java ve TypeScript sınıf düzeyinde çoklu kalıtımı
  desteklemediği için bu dillerde pratikte object adapter kullanılır.

### Backend'de gerçek kullanım

- Ödeme, SMS, e-posta, kargo sağlayıcılarının SDK'larını kendi
  interface'inin arkasına koymak. Sağlayıcı değiştirmek sadece yeni bir
  adapter yazmaktır.
- Eski (legacy) bir servisi yeni bir kod tabanına bağlamak.
- Callback tabanlı API'yi promise'e çevirmek: Node'un `util.promisify`'ı
  genel amaçlı bir adapter üreticisidir.
- Kitabın verdiği Java örneği: eski `Enumeration` arayüzünü yeni `Iterator`
  arayüzüne uyarlamak.

DDD'deki **Anti-Corruption Layer** aynı fikrin büyük ölçeklisidir: başka bir
sistemin modelinin (isimleri, kavramları, hata kodları) kendi domain modeline
sızmasını engelleyen bir adapter katmanı.

### Ne zaman kullanma

- **Kontrol sende ise.** İki interface'in de sahibi sensen, adapter yazmak
  yerine birini diğerine uydurmak genelde daha basittir. Adapter, değiştiremediğin
  kod için vardır.
- **Uyarlama anlamsal farkı gizliyorsa.** Hedef interface "senkron, hemen
  teslim" vaat ediyor ama altta kuyruğa yazan, dakikalar sonra teslim eden bir
  sağlayıcı varsa adapter bu farkı gizleyemez. Bu durumda interface'in kendisi
  yanlıştır.
- **Tek bir kullanım yeri varsa** ve sağlayıcıyı değiştirme planı yoksa, SDK'yı
  doğrudan çağırmak kabul edilebilir. Yine de dış sistemin hata modelini kendi
  modeline çevirmek her zaman değerlidir.

---

## 10. 🏨 Facade Pattern ve Principle of Least Knowledge

### Problem

Bir siparişi iptal etmek Kuzey Market'te altı alt sistemi ilgilendiriyor:
sipariş durumunu güncelle, ödemeyi iade et, stok rezervasyonunu bırak, kurye
atamasını iptal et, müşteriye bildirim gönder, sadakat puanlarını geri al.
Müşteri uygulaması, çağrı merkezi paneli ve otomatik iptal job'u bu altı
adımı kendi kodlarında ayrı ayrı yapıyor ve üç yer üç farklı sırayla yapıyor.

Kitap aynı durumu bir ev sineması sistemiyle anlatır: film izlemek için
projeksiyonu aç, perdeyi indir, ses sistemini ayarla, ışıkları kıs... Her film
için on adım.

### Tanım

Bir alt sistemdeki bir grup interface'e **tek, basitleştirilmiş** bir
interface sağla. Facade, alt sistemi kullanmayı kolaylaştıran üst seviye bir
interface tanımlar. Önemli ayrıntı: facade alt sistemi **saklamaz**. İhtiyacı
olan istemci alt sistemlere yine doğrudan erişebilir. Facade sadece yaygın
kullanım için kısa bir yol sunar.

### Yapı

```mermaid
classDiagram
  class OrderCancellation {
    +cancel(orderId, reason) Promise~void~
  }
  class OrderRepo
  class PaymentGateway
  class InventoryService
  class CourierService
  class Notifier
  class LoyaltyService
  OrderCancellation --> OrderRepo
  OrderCancellation --> PaymentGateway
  OrderCancellation --> InventoryService
  OrderCancellation --> CourierService
  OrderCancellation --> Notifier
  OrderCancellation --> LoyaltyService
```

### TypeScript örneği

```ts
class OrderCancellation {
  constructor(
    private readonly orders: OrderRepo,
    private readonly payments: PaymentGateway,
    private readonly inventory: InventoryService,
    private readonly couriers: CourierService,
    private readonly notifier: Notifier,
    private readonly loyalty: LoyaltyService,
  ) {}

  async cancel(orderId: string, reason: CancelReason): Promise<void> {
    // Önce kendi durumumuzu yazıyoruz: diğer adımlar başarısız olsa da
    // sipariş "iptal ediliyor" durumunda kalır ve yeniden denenebilir.
    const order = await this.orders.markCancelling(orderId, reason);

    // Birbirinden bağımsız adımlar paralel çalışabilir.
    await Promise.all([
      this.inventory.release(order.reservationId),
      this.couriers.unassign(order.id),
    ]);

    // İade, idempotency key ile: retry'da çift iade olmasın.
    await this.payments.refund(order.paymentId, {
      idempotencyKey: `refund:${order.id}`,
    });
    await this.loyalty.revoke(order.id);
    await this.orders.markCancelled(order.id);
    await this.notifier.orderCancelled(order.customerId, order.id);
  }
}
```

Artık üç istemci de `cancellation.cancel(id, reason)` çağırıyor. Adımların
sırası, hangilerinin paralel çalışabileceği, idempotency gibi bilgiler tek bir
yerde.

Gerçek bir sistemde bu akışın ortasında bir adım başarısız olursa ne olacağı
ayrı bir konu (saga, outbox, yeniden denenen job). Facade bunu çözmez ama
çözümü yazmak için doğru yeri sağlar: tüm akış tek bir sınıfta.

### Facade, Adapter ve Decorator farkı

Üçü de bir nesneyi başka bir nesneyle sarıyor gibi görünür. Kitap farkı
**niyet** üzerinden anlatır:

| Pattern | Kaç nesneyi sarar? | Niyeti |
|---|---|---|
| **Adapter** | Genelde bir | Interface'i **çevirmek** (uyumsuzluğu gidermek) |
| **Decorator** | Bir | Interface'i aynı bırakıp **davranış eklemek** |
| **Facade** | Birden çok | Interface'i **sadeleştirmek** |

### Prensip: Principle of Least Knowledge

Kitap Facade ile birlikte bu ilkeyi tanıtır: bir nesnenin metodu sadece şu
nesnelerin metotlarını çağırsın:

1. Nesnenin kendisi (`this`),
2. Metoda parametre olarak gelen nesneler,
3. Metodun kendi oluşturduğu nesneler,
4. Nesnenin alanları (bileşenleri).

Bu listede **başka bir metodun döndürdüğü nesne** yok. İhlal tipik olarak
zincirleme çağrı olarak görünür:

```ts
// İhlal: sipariş, müşteri, adres ve şehir yapısının hepsini biliyoruz.
const cityViaChain = order.getCustomer().getAddress().getCity();

// Daha iyi: siparişten ihtiyacımız olanı istiyoruz.
const city = order.deliveryCity();
```

İlk satırda kodun `Customer`, `Address` ve `City`'nin yapısına bağımlı. Adres
modeli değişirse (ör. bir müşterinin birden fazla adresi olursa) bu satır
kırılır. İkinci satırda bu bilgi `Order`'ın içinde kalıyor.

İlkenin bedeli de var ve kitap bunu belirtir: her şeyi "arkadaşın" üzerinden
istemek, sadece başka nesnelere iletim yapan çok sayıda **sarmalayıcı metot**
üretir. Ayrıca ilke **davranış** taşıyan nesneler içindir. Bir DTO'nun veya
JSON verisinin alanlarında gezinmek (`config.db.pool.max`) ihlal sayılmaz;
orada gizlenecek bir davranış yok, sadece veri var.

### Backend'de gerçek kullanım

- Birden çok alt servisi orkestre eden **application service**'ler
  (`OrderCancellation`, `CheckoutService`).
- SDK'lar: AWS SDK'nın üst seviye yardımcıları (`@aws-sdk/lib-storage`'deki
  `Upload` sınıfı gibi) multipart upload'ın birçok adımını tek bir çağrıya
  indirir.
- **Backend for Frontend (BFF)** ve API gateway'ler, mobil uygulamaya birçok
  mikroservisin üstünde tek bir uç nokta sunar. Mimari ölçekte bir facade.

### Ne zaman kullanma

- **Facade her şeyi bilen bir "god class"a dönüşüyorsa.** `OrderFacade` içinde
  sipariş, iade, fatura, kargo ve kampanya metotları birikiyorsa facade artık
  sadeleştirmiyor, her değişikliğin geçtiği bir darboğaz oluyor. Facade'ı
  kullanım senaryosuna göre böl (`OrderCancellation`, `OrderPlacement`).
- **Tek bir alt sistemi sarmak için.** Bir servisin üç metodunu aynen ileten bir
  facade, değer katmayan bir katmandır.
- **İş kurallarını facade'a koymak.** Facade orkestrasyon yapar. İş kuralları
  (iade tutarı nasıl hesaplanır) domain nesnelerinde veya ilgili serviste
  kalmalı.

---

## 11. 📐 Template Method Pattern ve Hollywood Principle

### Problem

Kuzey Market'e her gün dört tedarikçiden ürün kataloğu dosyası geliyor. Her
import aynı adımlardan geçiyor: dosyayı indir, satırları ayrıştır, doğrula,
veritabanına toplu yaz, sonucu raporla. Farklı olan sadece **ayrıştırma**
(biri CSV, biri JSON, biri XML) ve **doğrulama** kuralları.

Dört ayrı import script'i yazılmış. Bir gün "toplu yazmadan önce mevcut
ürünleri tek sorguyla çek" optimizasyonu yapıldı; dört script'ten sadece
ikisine uygulandı.

Kitap bu problemi çay ve kahve hazırlamayla anlatır: su kaynat, demle, bardağa
dök, ekle. Adımların sırası aynı, iki adımın içeriği farklı.

### Tanım

Bir algoritmanın iskeletini bir metotta tanımla, bazı adımlarını alt sınıflara
bırak. Template Method, alt sınıfların algoritmanın yapısını değiştirmeden
belirli adımlarını yeniden tanımlamasına izin verir.

### Yapı

```mermaid
classDiagram
  class CatalogImport {
    <<abstract>>
    +run(source) Promise~ImportReport~
    #parse(raw)* CatalogRow[]
    #validate(row)* string[]
    #shouldSkip(row) boolean
  }
  class CsvSupplierImport {
    #parse(raw) CatalogRow[]
    #validate(row) string[]
  }
  class JsonSupplierImport {
    #parse(raw) CatalogRow[]
    #validate(row) string[]
    #shouldSkip(row) boolean
  }
  CatalogImport <|-- CsvSupplierImport
  CatalogImport <|-- JsonSupplierImport
```

`run()` template method'dur. `parse` ve `validate` soyut adımlar (alt sınıf
yazmak zorunda), `shouldSkip` ise **hook** (alt sınıf isterse override eder).

### TypeScript örneği

```ts
interface CatalogRow {
  readonly sku: string;
  readonly name: string;
  readonly priceKurus: number;
}

interface ImportReport {
  readonly written: number;
  readonly rejected: number;
}

abstract class CatalogImport {
  constructor(
    private readonly files: FileFetcher,
    private readonly products: ProductRepo,
  ) {}

  // Template method. Sıra burada sabit; alt sınıflar değiştiremez.
  async run(source: string): Promise<ImportReport> {
    const raw = await this.files.fetch(source); // timeout fetcher'da
    const rows = this.parse(raw).filter((r) => !this.shouldSkip(r));

    const valid: CatalogRow[] = [];
    let rejected = 0;
    for (const row of rows) {
      if (this.validate(row).length === 0) valid.push(row);
      else rejected++;
    }

    // Satır başına sorgu yok: büyük dosyayı sabit boyutlu parçalarla
    // ve her parçayı tek bir bulkWrite ile yazıyoruz.
    for (const batch of chunk(valid, 1_000)) {
      await this.products.upsertMany(batch);
    }
    return { written: valid.length, rejected };
  }

  protected abstract parse(raw: Buffer): CatalogRow[];
  protected abstract validate(row: CatalogRow): string[];

  // Hook: varsayılan davranış "hiçbir satırı atlama".
  protected shouldSkip(_row: CatalogRow): boolean {
    return false;
  }
}

function* chunk<T>(items: readonly T[], size: number): Generator<T[]> {
  for (let i = 0; i < items.length; i += size) {
    yield items.slice(i, i + size);
  }
}

class CsvSupplierImport extends CatalogImport {
  protected parse(raw: Buffer): CatalogRow[] {
    return raw
      .toString('utf8')
      .split('\n')
      .slice(1) // başlık satırı
      .filter((line) => line.trim() !== '')
      .map((line) => {
        const [sku = '', name = '', price = '0'] = line.split(';');
        return { sku, name, priceKurus: Math.round(Number(price) * 100) };
      });
  }

  protected validate(row: CatalogRow): string[] {
    const errors: string[] = [];
    if (!/^[A-Z0-9-]{4,32}$/.test(row.sku)) errors.push('sku');
    if (!(row.priceKurus > 0)) errors.push('price');
    return errors;
  }
}
```

Not: gerçek bir CSV ayrıştırıcısı tırnak içindeki ayırıcıları, satır içi
yeni satırları ve BOM'u ele almalıdır. Örnekte `split` kullanmamızın tek nedeni
kısalık. Production'da test edilmiş bir CSV kütüphanesi kullan.

### Hook'lar

Hook, üst sınıfta varsayılan (çoğu zaman boş) bir gövdesi olan metottur. Alt
sınıflara algoritmanın belirli noktalarına **isteğe bağlı** olarak takılma
imkânı verir. Kitaptaki örnekte müşteri süt ve şeker istemiyorsa ekleme adımı
atlanır. Soyut metot ile hook arasındaki seçim şu soruya bağlı: bu adım **her**
alt sınıf için zorunlu mu? Zorunluysa soyut, isteğe bağlıysa hook.

### Prensip: Hollywood Principle

"Bizi aramayın, biz sizi ararız." Template Method'da alt sınıflar üst sınıfı
çağırmaz; üst sınıf (`run()`) uygun zamanda alt sınıfın adımlarını çağırır.
Kontrol akışı yukarıdadır.

Bu ilke bir bağımlılık örüntüsünü engeller: üst seviye bileşen alt seviyeye,
alt seviye de tekrar üst seviyeye bağımlı olduğunda oluşan **dependency rot**
(bağımlılık çürümesi). Kitap bu terimi kullanır: kimin kime bağımlı olduğu
anlaşılmaz hâle gelir.

Hollywood Principle framework'lerin temelidir. Express'e bir route handler
verirsin; Express onu ne zaman çağıracağına karar verir. Test runner'a
`describe`/`it` blokları verirsin; runner onları çalıştırır. Bu, **inversion
of control** olarak da bilinir.

DIP ile farkı: DIP "somut sınıflara değil soyutlamalara bağımlı ol" der ve
bağımlılığın **yönüyle** ilgilenir. Hollywood Principle ise **kimin kimi
çağırdığıyla** ilgilenir. İkisi aynı hedefe (gevşek bağ) farklı açılardan
bakar.

### Template Method mı, Strategy mi?

İkisi de "algoritmanın değişen kısmını ayır" der. Fark mekanizmada:

| | Template Method | Strategy |
|---|---|---|
| Mekanizma | Kalıtım | Composition |
| Değişen kısım | Algoritmanın **bazı adımları** | Algoritmanın **tamamı** (veya tek bir adımı, ayrı nesne olarak) |
| Ne zaman seçilir? | Sınıf tanımlanırken | Nesne oluşturulurken veya çalışma anında |
| Bağlılık | Alt sınıf üst sınıfa sıkı bağlı | Context ve strateji gevşek bağlı |

Kitap da bunu tartışır ve şunu not eder: Java'nın `Arrays.sort()` metodu bir
template method gibi davranır ama kalıtım değil `Comparable` interface'ini
kullanır. Pratikte iki pattern arasındaki çizgi incedir.

### Modern TypeScript'te: kalıtım yerine fonksiyonlar

TypeScript'te aynı fikri kalıtım olmadan da yazabilirsin. Template method bir
fonksiyon, adımlar ise parametredir:

```ts
interface ImportSteps {
  parse(raw: Buffer): CatalogRow[];
  validate(row: CatalogRow): string[];
  shouldSkip?(row: CatalogRow): boolean; // opsiyonel = hook
}

async function runImport(
  steps: ImportSteps,
  deps: { files: FileFetcher; products: ProductRepo },
  source: string,
): Promise<ImportReport> {
  const raw = await deps.files.fetch(source);
  const skip = steps.shouldSkip ?? (() => false);
  const rows = steps.parse(raw).filter((r) => !skip(r));
  // ... aynı doğrulama ve batch yazma
}
```

Bu artık teknik olarak Strategy'dir (adımlar composition ile veriliyor), ama
iskeleti tanımlayan bir fonksiyon olduğu için niyet Template Method'un niyeti.
Avantajları: alt sınıf yok, `protected` erişim belirsizliği yok, adımlar tek
tek test edilebilir. Çoğu TypeScript kod tabanında bu sürüm tercih edilir.

### Backend'de gerçek kullanım

- ETL/import job'ları (yukarıdaki örnek).
- Kuyruk consumer'larının ortak iskeleti: mesajı al, parse et, işle, ack et,
  hata durumunda retry/DLQ kararını ver. İşleme adımı consumer'a göre değişir.
- Test framework'lerinde `beforeEach`/`afterEach` hook'ları.
- React'in eski sınıf bileşenlerindeki yaşam döngüsü metotları
  (`componentDidMount` gibi) framework'ün çağırdığı hook'lardır.

### Ne zaman kullanma

- **Alt sınıf sayısı bir ise.** Tek bir somut sınıf için soyut üst sınıf
  yazmak, iki dosyaya bölünmüş tek bir sınıftır.
- **Adımlar çoğaldıkça.** On soyut metotlu bir template, alt sınıf yazarının
  üst sınıfın iç işleyişini ezberlemesini gerektirir. Kalıtım hiyerarşisi
  derinleştikçe hangi metodun nerede override edildiğini takip etmek
  zorlaşır.
- **Adımların farklı kombinasyonları gerekiyorsa.** CSV ayrıştırma + JSON
  doğrulama gibi karışımlar istendiğinde kalıtım yine kombinasyon patlamasına
  döner. Bu noktada composition (yukarıdaki fonksiyon sürümü) daha uygun.

---

## 12. 🔁 Iterator Pattern

### Problem

Kuzey Market'in kampanya servisi, belirli bir segmentteki bütün müşterilere
kupon tanımlıyor. Müşteriler üç farklı kaynaktan gelebiliyor: bir Mongo
koleksiyonu, sayfalı bir HTTP API'si (CRM) ve bir S3'teki CSV dosyası. Her
kaynağın dolaşılma biçimi farklı:

- Mongo: cursor, `_id` üzerinden range sorgusu.
- CRM API: `?cursor=...` parametresiyle sayfa sayfa.
- CSV: satır satır stream.

Kupon tanımlama kodu bu üç farklı dolaşma mantığını bilirse, dördüncü kaynak
eklendiğinde yine değişmek zorunda kalır. Ayrıca bir milyon müşteriyi belleğe
tek seferde yüklemek mümkün değil.

Kitap bu problemi iki restoranın birleşmesiyle anlatır: biri menüsünü bir
dizide, diğeri bir listede tutuyor ve garson her ikisini de dolaşmak için iki
ayrı döngü yazmak zorunda kalıyor.

### Tanım

Bir koleksiyonun elemanlarına, koleksiyonun iç yapısını açığa çıkarmadan
sırayla erişmenin bir yolunu sağla. Dolaşma sorumluluğu koleksiyondan alınır
ve ayrı bir nesneye (iterator) verilir.

### Prensip: Single Responsibility

Kitap SRP'yi burada tanıtır. Bir koleksiyon hem elemanları **saklamaktan**
hem de onları **dolaşmaktan** sorumlu olursa iki farklı nedenle değişir:
saklama yapısı değiştiğinde ve dolaşma biçimi değiştiğinde (filtreli dolaşma,
ters dolaşma). Iterator dolaşmayı ayrı bir nesneye taşır.

Kitap bu ilkeyi **cohesion** (uyum) kavramıyla birlikte anlatır: bir sınıfın
bütün metotları tek bir amaca hizmet ediyorsa yüksek uyumludur. SRP'ye uyan
sınıflar yüksek uyumlu olma eğilimindedir.

### Yapı

Diyagramdaki `iterator()` ve `asyncIterator()` metotları, JavaScript'te
`[Symbol.iterator]()` ve `[Symbol.asyncIterator]()` adlarını taşır.

```mermaid
classDiagram
  class Iterable~T~ {
    <<interface>>
    +iterator() Iterator~T~
  }
  class Iterator~T~ {
    <<interface>>
    +next() IteratorResult~T~
  }
  class CustomerSource {
    <<interface>>
    +asyncIterator() AsyncIterator~Customer~
  }
  class MongoCustomers
  class CrmCustomers
  class CsvCustomers
  class CouponService {
    +grantAll(source) Promise~number~
  }
  CustomerSource <|.. MongoCustomers
  CustomerSource <|.. CrmCustomers
  CustomerSource <|.. CsvCustomers
  CouponService --> CustomerSource
```

### Klasik hâli

Kitaptaki Java interface'i iki metotludur: `hasNext()` ve `next()`. Bunun
TypeScript'teki karşılığı:

```ts
interface ClassicIterator<T> {
  hasNext(): boolean;
  next(): T;
}
```

Bu interface'i elle yazmak artık nadiren gerekir, çünkü JavaScript'te Iterator
pattern dilin kendisine gömülüdür.

### Modern JavaScript'te: iteration protocol ve generator'lar

ES2015 ile gelen **iteration protocol**, GoF Iterator'ının dil düzeyindeki
karşılığıdır:

- **Iterable:** `[Symbol.iterator]()` metodu olan nesne. `for...of`, spread
  (`[...x]`), `Array.from`, destructuring bu metodu kullanır.
- **Iterator:** `next()` metodu `{ value, done }` döndüren nesne. Java'daki
  `hasNext()` + `next()` ikilisi burada tek bir çağrıda birleşmiştir.
- **Async iterable:** `[Symbol.asyncIterator]()` ve `for await...of`. Her
  `next()` bir promise döndürür. Veritabanı cursor'ları, sayfalı API'ler ve
  stream'ler için doğal araç budur.

**Generator** fonksiyonları (`function*`, `async function*`) bu protokolü
elle `next()` yazmadan uygulamanın en kısa yoludur. `yield` her çağrıldığında
fonksiyon duraklar ve tüketici bir sonraki elemanı isteyene kadar bekler.
Bu tembel (lazy) davranış, bir milyon kaydı belleğe almadan dolaşabilmenin
anahtarıdır.

Sayfalı CRM API'si için async generator:

```ts
interface Customer {
  readonly id: string;
  readonly email: string;
}

interface CrmPage {
  readonly items: Customer[];
  readonly nextCursor: string | null;
}

async function* crmCustomers(
  baseUrl: string,
  segment: string,
): AsyncGenerator<Customer> {
  let cursor: string | null = null;
  do {
    const url = new URL('/customers', baseUrl);
    url.searchParams.set('segment', segment);
    url.searchParams.set('limit', '500');
    if (cursor) url.searchParams.set('cursor', cursor);

    const res = await fetch(url, { signal: AbortSignal.timeout(5_000) });
    if (!res.ok) throw new Error(`crm ${res.status}`);
    const page = (await res.json()) as CrmPage;

    yield* page.items; // Sayfadaki elemanları tek tek ver.
    cursor = page.nextCursor;
  } while (cursor);
}
```

Mongo için aynı şekil. Burada `_id` üzerinden range sorgusu kullanıyoruz:
`skip` tabanlı sayfalama büyük offset'lerde her sayfada atlanan kayıtları
tekrar tarar ve yavaşlar.

```ts
async function* mongoCustomers(
  col: Collection<CustomerDoc>,
  segment: string,
): AsyncGenerator<Customer> {
  let lastId: ObjectId | undefined;
  for (;;) {
    const filter = lastId
      ? { segment, _id: { $gt: lastId } }
      : { segment };
    const batch = await col
      .find(filter, { projection: { email: 1 }, maxTimeMS: 5_000 })
      .sort({ _id: 1 })
      .limit(500)
      .toArray();
    if (batch.length === 0) return;
    for (const doc of batch) {
      yield { id: doc._id.toHexString(), email: doc.email };
    }
    lastId = batch.at(-1)?._id;
  }
}
```

Bu sorgu `{ segment: 1, _id: 1 }` index'ine ihtiyaç duyar; index'i olmayan bir
range sorgusu her sayfada koleksiyonu tarar.

Tüketici artık kaynağı bilmez:

```ts
async function grantCoupons(
  customers: AsyncIterable<Customer>,
  coupons: CouponRepo,
  campaignId: string,
): Promise<number> {
  let count = 0;
  let batch: Customer[] = [];
  for await (const c of customers) {
    batch.push(c);
    if (batch.length === 500) {
      // Müşteri başına değil, 500'lük grup başına bir yazma.
      await coupons.grantMany(campaignId, batch.map((x) => x.id));
      count += batch.length;
      batch = [];
    }
  }
  if (batch.length > 0) {
    await coupons.grantMany(campaignId, batch.map((x) => x.id));
    count += batch.length;
  }
  return count;
}

// Hangi kaynak gelirse gelsin aynı fonksiyon:
await grantCoupons(crmCustomers(crmUrl, 'gold'), coupons, 'c-42');
await grantCoupons(mongoCustomers(col, 'gold'), coupons, 'c-42');
```

İki önemli davranış:

- **Backpressure kendiliğinden gelir.** `for await` bir sonraki elemanı ancak
  döngü gövdesi bitince ister. Kupon yazma yavaşsa CRM'den yeni sayfa da
  çekilmez. Bellek kullanımı sabit kalır.
- **Erken çıkış kaynağı kapatır.** Döngüden `break` ile çıkarsan veya hata
  fırlatırsan generator'ın `return()` metodu çağrılır ve generator içindeki
  `finally` blokları çalışır. Cursor kapatma gibi temizlik işleri buraya
  konur.

Node 22 ile gelen **iterator helper**'lar (`.map()`, `.filter()`, `.take()`
gibi, senkron iterator'lar üzerinde) Iterator'ı daha da güçlendiriyor:
`gen().filter(isActive).take(10)` tembel çalışır, ara dizi oluşturmaz.

### Ne zaman kullanma

- **Koleksiyon zaten bir dizi ise** ve tek bir yerde dolaşılıyorsa. Bir
  `Array`'i `for...of` ile dolaşmak zaten Iterator pattern'ını kullanmaktır;
  üstüne `MenuIterator` sınıfı yazmak gereksiz.
- **Tüketici rastgele erişime ihtiyaç duyuyorsa.** Iterator sadece ileri doğru,
  tek geçişlik bir erişim sağlar. "50. elemana atla" ya da "toplam kaç eleman
  var" soruları için uygun değildir.
- **Generator'ın bir kez tüketilebildiğini unutma.** Bir generator nesnesini iki
  kez dolaşırsan ikinci döngü boş döner. Birden çok kez dolaşılacak bir
  kaynak, her seferinde yeni generator üreten bir fonksiyon olarak verilmelidir.

---

## 13. 🌳 Composite Pattern

### Problem

Kuzey Market'in kampanya motoru, bir sepetin kampanyaya uygun olup olmadığını
kurallarla değerlendiriyor. Kurallar iç içe olabiliyor:

```text
VE
├── sepet tutarı >= 500 TL
├── VEYA
│   ├── müşteri segmenti = "gold"
│   └── ilk sipariş
└── DEĞİL
    └── sepette alkol var
```

Tekil kurallar (yapraklar) ve kural grupları (VE, VEYA, DEĞİL) var. Kampanya
motorunun "bu kural mı yoksa grup mu?" diye tip kontrolü yapmadan **her
düğümü aynı şekilde** değerlendirebilmesini istiyoruz.

Kitap bu problemi Iterator bölümündeki menülerin devamı olarak anlatır:
menülerin içinde alt menüler (tatlı menüsü) olabilir ve garson menüleri ve menü
öğelerini aynı şekilde dolaşabilmelidir.

### Tanım

Nesneleri parça-bütün hiyerarşilerini temsil eden **ağaç yapıları** hâlinde
birleştir. Composite, istemcilerin tekil nesnelere (leaf) ve nesne gruplarına
(composite) aynı şekilde davranmasını sağlar.

### Yapı

```mermaid
classDiagram
  class Rule {
    <<interface>>
    +evaluate(ctx) boolean
    +describe() string
  }
  class MinTotal {
    -minKurus: number
    +evaluate(ctx) boolean
  }
  class InSegment {
    -segment: string
    +evaluate(ctx) boolean
  }
  class AllOf {
    -children: Rule[]
    +evaluate(ctx) boolean
  }
  class AnyOf {
    -children: Rule[]
    +evaluate(ctx) boolean
  }
  class Not {
    -child: Rule
    +evaluate(ctx) boolean
  }
  Rule <|.. MinTotal
  Rule <|.. InSegment
  Rule <|.. AllOf
  Rule <|.. AnyOf
  Rule <|.. Not
  AllOf o-- "1..*" Rule
  AnyOf o-- "1..*" Rule
  Not o-- "1" Rule
```

Anahtar ilişki: `AllOf`, `Rule` interface'ini uygular **ve** `Rule`'lardan
oluşur. Bu öz-yinelemeli (recursive) yapı ağacı mümkün kılar.

### TypeScript örneği

```ts
interface CartContext {
  readonly totalKurus: number;
  readonly segment: string;
  readonly isFirstOrder: boolean;
  readonly categories: ReadonlySet<string>;
}

interface Rule {
  evaluate(ctx: CartContext): boolean;
  describe(): string;
}

// Leaf'ler
const minTotal = (minKurus: number): Rule => ({
  evaluate: (ctx) => ctx.totalKurus >= minKurus,
  describe: () => `tutar >= ${minKurus / 100} TL`,
});

const inSegment = (segment: string): Rule => ({
  evaluate: (ctx) => ctx.segment === segment,
  describe: () => `segment = ${segment}`,
});

const firstOrder: Rule = {
  evaluate: (ctx) => ctx.isFirstOrder,
  describe: () => 'ilk sipariş',
};

const hasCategory = (category: string): Rule => ({
  evaluate: (ctx) => ctx.categories.has(category),
  describe: () => `sepette ${category} var`,
});

// Composite'ler: kendileri de Rule, içleri Rule.
const allOf = (...children: Rule[]): Rule => ({
  // every: ilk false'ta durur (kısa devre).
  evaluate: (ctx) => children.every((c) => c.evaluate(ctx)),
  describe: () => `(${children.map((c) => c.describe()).join(' VE ')})`,
});

const anyOf = (...children: Rule[]): Rule => ({
  evaluate: (ctx) => children.some((c) => c.evaluate(ctx)),
  describe: () => `(${children.map((c) => c.describe()).join(' VEYA ')})`,
});

const not = (child: Rule): Rule => ({
  evaluate: (ctx) => !child.evaluate(ctx),
  describe: () => `DEĞİL ${child.describe()}`,
});

const campaign = allOf(
  minTotal(50_000),
  anyOf(inSegment('gold'), firstOrder),
  not(hasCategory('alcohol')),
);

campaign.evaluate({
  totalKurus: 62_000,
  segment: 'silver',
  isFirstOrder: true,
  categories: new Set(['dairy']),
}); // true
```

Sınıf yerine fonksiyon ve obje literal kullandık; pattern değişmedi. Önemli
olan `Rule` interface'inin hem leaf hem composite tarafından uygulanması.

Kurallar genelde veritabanında JSON olarak saklanır
(`{ "op": "and", "children": [...] }`). Bu JSON'dan yukarıdaki nesne ağacını
kuran fonksiyon, Composite ile Interpreter pattern'ının buluştuğu yerdir.

### Transparency ve safety arasındaki seçim

Kitap burada dürüst bir ödünleşmeyi tartışır. `add(child)` ve `getChildren()`
gibi çocuk yönetimi metotları nereye konmalı?

- **Transparency (şeffaflık):** Metotlar ortak interface'e konur. İstemci
  leaf ile composite'i hiç ayırt etmez. Ama leaf'te `add()` anlamsızdır ve
  çağrılırsa hata fırlatmak zorundadır.
- **Safety (güvenlik):** Metotlar sadece composite'e konur. Leaf'e `add()`
  çağırmak derleme hatası olur. Ama istemci bazen tip kontrolü yapmak zorunda
  kalır.

Kitap, menü örneğinde transparency'yi seçer ve bunun Single Responsibility'den
bilinçli bir taviz olduğunu kabul eder: ortak interface hem hiyerarşiyi
yönetmek hem de eleman işlemlerini yapmak zorunda kalır. TypeScript'te
discriminated union kullanarak safety tarafını ucuza alabilirsin:

```ts
type RuleNode =
  | { kind: 'minTotal'; minKurus: number }
  | { kind: 'segment'; segment: string }
  | { kind: 'and' | 'or'; children: RuleNode[] }
  | { kind: 'not'; child: RuleNode };
```

Bu veri modelinde yalnızca `and`/`or` düğümlerinin `children` alanı vardır ve
derleyici bunu `kind` üzerinden takip eder.

### Backend'de gerçek kullanım

- Kural motorları, feature flag hedefleme kuralları, yetki politikaları
  (`allOf(hasRole('admin'), anyOf(...))`).
- Kategori ağaçları, organizasyon şemaları, dosya sistemi.
- UI tarafında bileşen ağaçları (React bileşenleri iç içe bileşenlerden
  oluşur).
- Fiyat bileşenleri: paket ürün fiyatı, içindeki ürünlerin fiyatlarının
  toplamıdır.

### Ne zaman kullanma

- **Ağaç yoksa.** Sadece iki seviye (grup ve elemanları) varsa ve iç içe
  gruplar hiçbir zaman olmayacaksa, bir dizi ve bir döngü yeterli.
- **Derin ağaçlarda öz-yinelemenin sınırı.** Kullanıcı tarafından üretilen
  ağaçlar (ör. JSON'dan yüklenen kurallar) çok derin olabilir ve recursive
  `evaluate` stack overflow'a yol açabilir. Kullanıcıdan gelen yapılara bir
  derinlik limiti koy.
- **Ağacı veritabanından düğüm düğüm yüklemek.** Her düğüm için ayrı sorgu
  atan bir composite (N+1 problemi) yavaştır. Ağacı tek sorguda (bir belge
  olarak, ya da `parentId` ile toplu) yükle, sonra bellekte kur.

---

## 14. 🚦 State Pattern

### Problem

Kuzey Market'te bir siparişin yaşam döngüsü şöyle: oluşturuldu → ödendi →
hazırlanıyor → yolda → teslim edildi. Her aşamada iptal edilebilir mi, iade
alınabilir mi, adres değiştirilebilir mi soruları farklı cevaplara sahip.
İlk sürüm:

```ts
class Order {
  status: 'created' | 'paid' | 'preparing' | 'shipped' | 'delivered'
    | 'cancelled' = 'created';

  cancel(): void {
    if (this.status === 'created' || this.status === 'paid') {
      this.status = 'cancelled';
    } else if (this.status === 'preparing') {
      throw new Error('hazırlanıyor, destek ekibine yönlendir');
    } else if (this.status === 'shipped') {
      throw new Error('yolda, iptal edilemez');
    } else {
      throw new Error(`iptal edilemez: ${this.status}`);
    }
  }

  changeAddress(address: Address): void {
    // ... yine aynı if-else zinciri
  }

  // markPaid, startPreparing, ship, deliver: hepsinde aynı zincir.
}
```

Her metot bütün durumları biliyor. Yeni bir durum eklemek (ör. "kurye
atanmadı, bekliyor") **her metoda** bir dal eklemek demek. Kitap aynı
problemi bir sakız makinesiyle anlatır: makineye %10 ihtimalle iki sakız veren
bir "kazanan" durumu eklemek istendiğinde if-else'lerle dolu kod iyice
karmaşıklaşır.

### Tanım

Bir nesnenin iç durumu değiştiğinde davranışının da değişmesine izin ver.
Nesne sanki sınıfını değiştirmiş gibi görünür. Yol şu: her durumu ayrı bir
nesneye koy ve ana nesne (context) davranışı o anki durum nesnesine devretsin.

### Durum diyagramı

Kodu yazmadan önce durum makinesini çizmek, hangi geçişlerin geçerli olduğunu
netleştirmenin en ucuz yoludur:

```mermaid
stateDiagram-v2
  [*] --> Created
  Created --> Paid: markPaid
  Created --> Cancelled: cancel
  Paid --> Preparing: startPreparing
  Paid --> Cancelled: cancel (iade ile)
  Preparing --> Shipped: ship
  Shipped --> Delivered: deliver
  Delivered --> [*]
  Cancelled --> [*]
```

Diyagramda olmayan her geçiş (ör. `Shipped --> Cancelled`) geçersizdir. Bu
diyagram ürün ekibiyle konuşurken de ortak dildir.

### Yapı

```mermaid
classDiagram
  class Order {
    -state: OrderState
    +cancel() void
    +ship() void
    +transitionTo(state) void
  }
  class OrderState {
    <<interface>>
    +name: string
    +cancel(order) void
    +ship(order) void
  }
  class CreatedState
  class PaidState
  class ShippedState
  Order o-- OrderState
  OrderState <|.. CreatedState
  OrderState <|.. PaidState
  OrderState <|.. ShippedState
```

### TypeScript örneği: klasik State pattern

```ts
class InvalidTransition extends Error {
  constructor(from: string, action: string) {
    super(`${action} not allowed in ${from}`);
  }
}

interface OrderState {
  readonly name: string;
  markPaid(order: Order): void;
  cancel(order: Order): void;
  ship(order: Order): void;
}

// Varsayılan: her işlem geçersiz. Durumlar sadece izin verdiklerini yazar.
abstract class BaseState implements OrderState {
  abstract readonly name: string;
  markPaid(_order: Order): void {
    throw new InvalidTransition(this.name, 'markPaid');
  }
  cancel(_order: Order): void {
    throw new InvalidTransition(this.name, 'cancel');
  }
  ship(_order: Order): void {
    throw new InvalidTransition(this.name, 'ship');
  }
}

class Created extends BaseState {
  readonly name = 'created';
  override markPaid(order: Order): void {
    order.transitionTo(new Paid());
  }
  override cancel(order: Order): void {
    order.transitionTo(new Cancelled());
  }
}

class Paid extends BaseState {
  readonly name = 'paid';
  override cancel(order: Order): void {
    order.requestRefund();
    order.transitionTo(new Cancelled());
  }
  override ship(order: Order): void {
    order.transitionTo(new Shipped());
  }
}

class Shipped extends BaseState {
  readonly name = 'shipped';
}

class Cancelled extends BaseState {
  readonly name = 'cancelled';
}

class Order {
  #state: OrderState = new Created();
  readonly #pendingRefunds: string[] = [];

  constructor(readonly id: string) {}

  get status(): string {
    return this.#state.name;
  }

  markPaid(): void {
    this.#state.markPaid(this);
  }
  cancel(): void {
    this.#state.cancel(this);
  }
  ship(): void {
    this.#state.ship(this);
  }

  // Sadece durum nesnelerinin çağırması amaçlanıyor. TypeScript'te
  // "friend" erişimi olmadığı için public; isimle ve review'la korunur.
  transitionTo(next: OrderState): void {
    this.#state = next;
  }

  requestRefund(): void {
    this.#pendingRefunds.push(this.id);
  }
}
```

Örnekteki iki tasarım kararı:

- **Durumlar geçişe kendileri karar veriyor** (`order.transitionTo(new Paid())`).
  Kitaptaki sakız makinesinde de böyle. Avantajı: yeni bir durum eklemek
  sadece ilgili durum sınıflarına dokunur. Dezavantajı: durumlar birbirini
  tanır, yani aralarında bağımlılık oluşur. Alternatif, geçiş kararını
  context'e vermektir.
- **`BaseState` geçersiz işlemleri tek yerde reddediyor.** Böylece her durum
  sadece izin verdiği işlemleri yazıyor. Bu, kitaptaki her durumun her
  metodu ayrı ayrı yazdığı sürümden daha kısa.

### Modern TypeScript'te: discriminated union ve geçiş tablosu

Durum nesneleri davranış açısından zengin değilse (çoğu backend durum
makinesi böyledir) TypeScript'te daha veri odaklı bir yol daha okunaklıdır.
Geçişleri bir tabloda tutmak, durum diyagramını koda birebir taşır:

```ts
type Status =
  | 'created' | 'paid' | 'preparing' | 'shipped' | 'delivered' | 'cancelled';
type Action = 'markPaid' | 'cancel' | 'startPreparing' | 'ship' | 'deliver';

// Diyagramın kod hâli. Tabloda olmayan geçiş geçersizdir.
const transitions: Record<Status, Partial<Record<Action, Status>>> = {
  created: { markPaid: 'paid', cancel: 'cancelled' },
  paid: { startPreparing: 'preparing', cancel: 'cancelled' },
  preparing: { ship: 'shipped' },
  shipped: { deliver: 'delivered' },
  delivered: {},
  cancelled: {},
};

function next(current: Status, action: Action): Status {
  const to = transitions[current][action];
  if (!to) throw new InvalidTransition(current, action);
  return to;
}
```

Hangisini seçmeli?

- **Durumlar farklı davranışlar taşıyorsa** (her durumda fiyat hesaplama,
  bildirim, doğrulama farklıysa) klasik State pattern.
- **Durumlar sadece geçiş kurallarından ibaretse** tablo. Test etmek, loglamak,
  admin panelinde göstermek daha kolay.
- **Karmaşık iş akışları** (paralel durumlar, zamanlayıcılar, hiyerarşik
  durumlar) için XState gibi bir statechart kütüphanesi.

### Backend'de dikkat: durum veritabanında yaşar

Backend'de durum makinesinin asıl zorluğu sınıf tasarımı değil, **eşzamanlılık**.
İki istek aynı anda bir siparişi okuyup biri `cancel`, diğeri `ship`
uygularsa ve ikisi de kendi okuduğu durumu geçerli görürse sipariş hem iptal
edilmiş hem kargolanmış olur. Çözüm, geçişi atomik bir koşullu güncelleme
olarak yapmaktır:

```ts
async function applyTransition(
  orders: Collection<OrderDoc>,
  id: ObjectId,
  action: Action,
): Promise<Status> {
  const doc = await orders.findOne(
    { _id: id },
    { projection: { status: 1, version: 1 } },
  );
  if (!doc) throw new Error('order not found');
  const to = next(doc.status, action);

  // Sadece okuduğumuz versiyon hâlâ geçerliyse yaz (optimistic lock).
  const res = await orders.updateOne(
    { _id: id, version: doc.version },
    { $set: { status: to }, $inc: { version: 1 } },
  );
  if (res.modifiedCount === 0) throw new Error('concurrent update, retry');
  return to;
}
```

### Strategy ve State: aynı yapı, farklı niyet

İki pattern'ın sınıf diyagramı neredeyse aynıdır. Kitap farkı niyetle
açıklar:

| | Strategy | State |
|---|---|---|
| Kim değiştirir? | Genelde istemci seçer | Durum nesneleri veya context, iç mantığa göre |
| Değişim sıklığı | Genelde bir kez seçilir | Nesnenin ömrü boyunca sürekli değişir |
| Nesneler birbirini bilir mi? | Stratejiler birbirini bilmez | Durumlar genelde sonraki durumu bilir |
| Ne modellenir? | Bir işin farklı yapılış biçimleri | Bir nesnenin yaşam döngüsü |

### Ne zaman kullanma

- **İki üç durum ve az davranış varsa.** Bir `switch` ifadesi daha
  okunaklıdır. Pattern, durum × işlem matrisi büyüdüğünde değer katar.
- **Durum sınıfları sadece geçişten ibaretse.** Yukarıdaki tablo yaklaşımı
  daha az kodla aynı işi yapar.
- **Geçiş kuralları sık değişiyor ve iş birimi tarafından yönetiliyorsa.**
  Bu durumda kuralları koddan çıkarıp konfigürasyona taşımak düşünülebilir;
  ama kural motoru kurmanın kendi maliyeti olduğunu unutma.

---

## 15. 🛡️ Proxy Pattern

### Problem

Proxy pattern tek bir problemi değil, aynı yapıyla çözülen bir problem
ailesini anlatır. Ortak nokta şu: istemci bir nesneyle konuştuğunu sanır,
ama arada **erişimi kontrol eden** bir vekil vardır. Vekil, gerçek nesneyle
aynı interface'e sahiptir.

Kitap bu bölümde sakız makinesi örneğine devam eder: şirket merkezi,
şehirlerdeki makinelerin durumunu uzaktan izlemek ister. Java RMI ile bir
**remote proxy** kurulur; istemci uzaktaki makineyle yerel bir nesneymiş gibi
konuşur. Ardından **virtual proxy** (bir albüm kapağı görselini yüklenene
kadar yer tutucu ile göstermek) ve Java'nın yerleşik `java.lang.reflect.Proxy`
sınıfıyla bir **protection proxy** örnekleri gelir.

### Tanım

Başka bir nesneye erişimi kontrol etmek için onun yerine geçen bir vekil
(surrogate, placeholder) sağla.

### Proxy türleri

| Tür | Neyi kontrol eder? | Backend'deki karşılığı |
|---|---|---|
| **Remote proxy** | Başka bir process/makinedeki nesneye erişim | gRPC/tRPC client stub'ları, OpenAPI'den üretilen client'lar |
| **Virtual proxy** | Pahalı bir nesnenin oluşturulma zamanı | Lazy bağlantı, lazy yüklenen büyük config |
| **Protection proxy** | Kimin hangi metodu çağırabileceği | Yetki kontrolü yapan sarmalayıcı |
| **Caching proxy** | Tekrarlanan pahalı çağrılar | Cache-aside sarmalayıcısı |
| **Smart reference / logging** | Çağrı sayısı, metrik, audit | Instrumentation sarmalayıcısı |

### Yapı

```mermaid
classDiagram
  class PriceService {
    <<interface>>
    +getPrice(sku) Promise~number~
  }
  class RemotePriceService {
    +getPrice(sku) Promise~number~
  }
  class PriceServiceProxy {
    -real: PriceService
    +getPrice(sku) Promise~number~
  }
  class Client
  Client --> PriceService
  PriceService <|.. RemotePriceService
  PriceService <|.. PriceServiceProxy
  PriceServiceProxy o-- PriceService : real subject
```

### TypeScript örneği: remote proxy

Remote proxy'nin işi ağı gizlemektir. İstemci `prices.getPrice(sku)` çağırır;
proxy bunu bir HTTP isteğine çevirir, timeout uygular, cevabı ayrıştırır ve
ağ hatalarını uygulamanın hata modeline çevirir.

```ts
interface PriceService {
  getPrice(sku: string): Promise<number>;
}

class HttpPriceServiceProxy implements PriceService {
  constructor(
    private readonly baseUrl: string,
    private readonly callerService: string,
  ) {}

  async getPrice(sku: string): Promise<number> {
    const res = await fetch(
      `${this.baseUrl}/prices/${encodeURIComponent(sku)}`,
      {
        headers: { 'x-caller-service': this.callerService },
        signal: AbortSignal.timeout(1_500),
      },
    );
    if (res.status === 404) throw new PriceNotFound(sku);
    if (!res.ok) throw new UpstreamError('pricing', res.status);
    const body = (await res.json()) as { priceKurus: number };
    return body.priceKurus;
  }
}
```

Remote proxy'nin en büyük tehlikesi, başarısıdır: ağ çağrısını yerel bir metot
çağrısı gibi göstermek, onu yerel bir çağrı gibi kullanmaya davet eder.
Döngü içinde `await prices.getPrice(sku)` yazmak, 200 ürünlük bir sepet için
200 ağ çağrısı demektir. Dağıtık sistemlerin yanılgıları (fallacies of
distributed computing) listesinin ilk maddesi "ağ güvenilirdir" yanılgısıdır.
İyi bir remote proxy interface'i ağın varlığını saklamaz; toplu metotlar sunar
(`getPrices(skus)`) ve hata tiplerini açıkça tanımlar.

### Caching ve protection proxy

```ts
class CachingPriceService implements PriceService {
  readonly #cache = new Map<string, { value: number; expiresAt: number }>();

  constructor(
    private readonly real: PriceService,
    private readonly ttlMs: number,
    private readonly maxEntries: number,
  ) {}

  async getPrice(sku: string): Promise<number> {
    const hit = this.#cache.get(sku);
    if (hit && hit.expiresAt > Date.now()) return hit.value;

    const value = await this.real.getPrice(sku);
    // Sınırsız Map bellek sızıntısıdır. En eski kaydı at (Map ekleme
    // sırasını korur). Gerçek kodda bir LRU kütüphanesi daha uygun.
    if (this.#cache.size >= this.maxEntries) {
      const oldest = this.#cache.keys().next().value;
      if (oldest !== undefined) this.#cache.delete(oldest);
    }
    this.#cache.set(sku, { value, expiresAt: Date.now() + this.ttlMs });
    return value;
  }
}

class AuthorizedPriceAdmin implements PriceAdmin {
  constructor(
    private readonly real: PriceAdmin,
    private readonly user: { id: string; roles: ReadonlySet<string> },
  ) {}

  async setPrice(sku: string, kurus: number): Promise<void> {
    if (!this.user.roles.has('pricing-admin')) {
      throw new Forbidden(`user ${this.user.id} cannot set prices`);
    }
    await this.real.setPrice(sku, kurus);
  }
}
```

Bu iki sınıfın Decorator bölümündeki `CachingStockClient` ile neredeyse aynı
olduğunu fark etmişsindir. Bu bir tesadüf değil.

### Proxy ve Decorator farkı

Yapısal olarak ikisi aynıdır: aynı interface, içeride sarılan bir nesne. Kitap
farkı niyetle açıklar:

- **Decorator davranış ekler.** Sarılan nesnenin yaptığı işe yeni bir
  sorumluluk katar (logla, tekrar dene). Genelde istemci zinciri kendisi
  kurar ve birden çok decorator üst üste konur.
- **Proxy erişimi kontrol eder.** Gerçek nesneye ulaşılıp ulaşılmayacağına,
  ne zaman ve nasıl ulaşılacağına karar verir. Genelde gerçek nesnenin
  yerine geçer; istemci çoğu zaman bir proxy ile konuştuğunu bilmez. Bazı
  proxy'ler (virtual, remote) gerçek nesneyi kendisi oluşturur veya
  temsil eder.

Caching sarmalayıcısını "proxy" ya da "decorator" diye adlandırmak bağlama
göre ikisi de savunulabilir. Önemli olan isim değil, takımın aynı şeyi
kastetmesi.

Çağrı akışı (cache miss ve yetki reddi):

```mermaid
sequenceDiagram
  participant C as Client
  participant A as AuthorizedPriceAdmin
  participant P as CachingPriceService
  participant R as HttpPriceServiceProxy
  participant S as Pricing API
  C->>P: getPrice("sku-1")
  P->>R: getPrice("sku-1") (miss)
  R->>S: GET /prices/sku-1 (timeout 1.5s)
  S-->>R: 200 {priceKurus}
  R-->>P: 4990
  P-->>C: 4990
  C->>A: setPrice("sku-1", 3990)
  A-->>C: Forbidden (rol yok)
```

### Modern JavaScript'te: yerleşik `Proxy` nesnesi

ES2015'teki `Proxy`, bir nesneye yapılan **her** temel işlemi (özellik okuma,
yazma, silme, `in` kontrolü, fonksiyon çağrısı) yakalamana izin verir. Kitabın
Java'daki `java.lang.reflect.Proxy` ile gösterdiği "dinamik proxy" fikrinin
JavaScript karşılığıdır.

```ts
// Bir nesnenin bütün async metotlarına süre ölçümü ekleyen dinamik proxy.
function withTimings<T extends object>(target: T, name: string): T {
  return new Proxy(target, {
    get(obj, prop, receiver) {
      const value: unknown = Reflect.get(obj, prop, receiver);
      if (typeof value !== 'function') return value;
      return async (...args: unknown[]) => {
        const started = performance.now();
        try {
          return await value.apply(obj, args);
        } finally {
          // prop bir Symbol olabilir; String() ile güvenle yazdırıyoruz.
          const ms = Math.round(performance.now() - started);
          console.info({ target: name, method: String(prop), ms });
        }
      };
    },
  });
}

const raw = new HttpPriceServiceProxy(url, 'cart');
const prices = withTimings(raw, 'pricing');
```

`Proxy` ile ilgili dikkat edilecekler:

- **`prop` her zaman string değildir.** `Symbol.iterator` gibi symbol'ler de
  gelir. `prop.startsWith('_')` gibi bir kontrol symbol geldiğinde
  `TypeError` fırlatır; önce `typeof prop === 'string'` kontrol et.
- **Private alanlar (`#x`) proxy'den geçmez.** Bir metodu `this` = proxy ile
  çağırırsan ve metot `this.#x`'e erişirse `TypeError` alırsın. Yukarıda
  `value.apply(obj, args)` ile gerçek nesneyi `this` yapmamızın nedeni bu.
- **Tip güvenliği zayıflar.** Proxy handler'ı `unknown` ile çalışır ve
  derleyici dönüş tipini kontrol edemez. Örnekteki fonksiyon senkron
  metotları da async'e çevirir; genel amaçlı bir araç yazacaksan bunu ayrıca
  ele alman gerekir.
- **Performans.** Her özellik erişimi bir handler çağrısıdır. Sıcak kod
  yollarında ölçmeden kullanma.

Vue 3'ün reaktivite sistemi, MobX ve Immer gibi kütüphaneler `Proxy`'yi
yoğun olarak kullanır.

### Ne zaman kullanma

- **Proxy'nin varlığı davranışı şaşırtıcı biçimde değiştiriyorsa.** Bir
  caching proxy'si nedeniyle "fiyatı güncelledim ama eski fiyat görünüyor"
  hatası, proxy'nin istemciden gizlendiği sistemlerde en zor bulunan hatalardan
  biridir. Cache'in varlığı ve TTL'i belgelenmeli, yazma yolunda invalidation
  düşünülmeli.
- **Dinamik `Proxy` ile "sihir".** Yerleşik `Proxy` ile otomatik getter'lar,
  gizli yan etkiler üretmek kodu okunmaz hâle getirir. Açık bir sınıf yazmak
  çoğu zaman daha iyidir.

---

## 16. 🎼 Compound Patterns: MVC

### Pattern'ları birleştirmek

Kitabın 12. bölümü pattern'ların tek başına değil, **birlikte** kullanıldığını
gösterir. Bölüm önce ördek simülatörüne dönüp birkaç pattern'ı art arda ekler:
bir kazı ördek gibi davranması için **Adapter**, vaklamaları saymak için
**Decorator**, sayacı unutmamak için ördekleri bir **Abstract Factory** ile
üretmek, ördek sürülerini yönetmek için **Composite** ve **Iterator**,
vaklamaları izlemek için **Observer**.

Bölümün kendi uyarısı da önemli: bu örnek pattern'ların nasıl birlikte
çalıştığını göstermek için yazılmış ve gerçek bir ördek simülatörü için aşırı
mühendisliktir. Birlikte kullanılan pattern'lar kendiliğinden "compound
pattern" olmaz. Compound pattern, **birçok problemi çözmek için genel bir
çözümde birleşen** pattern'lardır. Kitabın verdiği asıl örnek MVC'dir.

### MVC içindeki pattern'lar

```mermaid
flowchart LR
  U["Kullanıcı"] -->|"eylem"| V["View"]
  V -->|"eylemi iletir (Strategy)"| C["Controller"]
  C -->|"durumu değiştirir"| M["Model"]
  M -->|"değişti bildirimi (Observer)"| V
  V -->|"durumu okur"| M
  C -->|"görünümü ayarlar"| V
```

- **Observer:** Model değişince ona kayıtlı view'lara haber verir. Model
  view'ları tanımaz; aynı modelin birden çok view'u olabilir.
- **Strategy:** View, kullanıcı eylemine nasıl tepki verileceği kararını
  controller'a bırakır. Controller değiştirilerek aynı view farklı
  davranabilir. View sadece görünümle, controller davranışla ilgilenir.
- **Composite:** View'ın kendisi iç içe bileşenlerden (pencere, panel, buton)
  oluşan bir ağaçtır. Controller "kendini güncelle" dediğinde en üstteki view
  bileşene söyler, composite bunu çocuklarına iletir.

Kitap MVC'yi Java Swing ile yazılmış bir masaüstü uygulaması (tempo
ayarlanabilen bir DJ uygulaması) üzerinden anlatır.

### Web'de MVC ve backend controller'ları

Masaüstü MVC'de model ile view aynı process'te yaşar ve Observer gerçekten
çalışır. Klasik sunucu tarafı web MVC'sinde (Rails, Spring MVC, Express ile
şablon motorları) durum farklıdır: HTTP istek-cevap modelinde view, modele
abone olamaz. Controller isteği alır, modeli günceller, view'ı (HTML ya da
JSON) üretir ve gönderir. Bu modele erken Java web dünyasında "Model 2" de
deniyordu. Observer kısmı ancak WebSocket veya server-sent events ile geri
gelir.

Bir JSON API'si yazarken "MVC" dediğimiz yapı çoğu zaman şu katmanlamadır:

```mermaid
flowchart LR
  R["Route"] --> C["Controller + formatter"]
  C --> S["Service (iş mantığı)"]
  S --> D["Data access (sadece DB)"]
```

Buradaki "view", controller'ın yanındaki **formatter**'dır: domain nesnesini
istemcinin ihtiyaç duyduğu alanlara indirger. Sık yapılan hata **fat
controller**'dır: iş kurallarının controller'a yığılması. Controller HTTP'yi
(parametre okuma, durum kodu, formatlama) bilmeli; iş kuralı servis/domain
katmanında, HTTP'den bağımsız olarak test edilebilir şekilde yaşamalı.

MVC ailesinin sonraki üyeleri (MVP, MVVM) aynı sorumluluk ayrımı fikrinin
farklı UI teknolojilerine uyarlanmış hâlleridir.

---

## 17. 📦 Leftover Patterns: Kitabın Ekindeki Dokuz Pattern

Kitabın eki, GoF kataloğunda olup ana bölümlerde işlenmeyen dokuz pattern'ı
kısaca tanıtır. Kitabın gerekçesi, bunların da tam teşekküllü GoF pattern'ları
olduğu ama ana bölümlerdekiler kadar sık kullanılmadığıdır. Biz de her
birini kısa tutuyoruz, ama backend'de karşına çıkacağı yeri göstererek.

### Builder

**Problem:** Çok sayıda opsiyonel parçası olan, adım adım kurulan ve kurulum
sırasında doğrulanması gereken nesneler.

**Fikir:** Nesnenin kurulumunu ayrı bir builder nesnesine ver. Builder
parçaları adım adım toplar, `build()` sırasında doğrular ve tamamlanmış
(genelde immutable) nesneyi döndürür.

```ts
interface OutboundRequest {
  readonly method: 'GET' | 'POST';
  readonly url: URL;
  readonly headers: Readonly<Record<string, string>>;
  readonly timeoutMs: number;
  readonly body?: string;
}

class RequestBuilder {
  #method: 'GET' | 'POST' = 'GET';
  #url: URL | undefined;
  #headers: Record<string, string> = {};
  #timeoutMs = 2_000; // Güvenli varsayılan: timeout'suz istek kurulamaz.
  #body: string | undefined;

  get(url: string): this {
    this.#method = 'GET';
    this.#url = new URL(url);
    return this;
  }

  postJson(url: string, payload: unknown): this {
    this.#method = 'POST';
    this.#url = new URL(url);
    this.#body = JSON.stringify(payload);
    this.#headers['content-type'] = 'application/json';
    return this;
  }

  header(name: string, value: string): this {
    this.#headers[name.toLowerCase()] = value;
    return this;
  }

  timeout(ms: number): this {
    this.#timeoutMs = ms;
    return this;
  }

  build(): OutboundRequest {
    if (!this.#url) throw new Error('url is required');
    if (this.#timeoutMs <= 0 || this.#timeoutMs > 30_000) {
      throw new Error('timeout must be in (0, 30000] ms');
    }
    return {
      method: this.#method,
      url: this.#url,
      headers: { ...this.#headers },
      timeoutMs: this.#timeoutMs,
      ...(this.#body === undefined ? {} : { body: this.#body }),
    };
  }
}
```

**TypeScript'te dikkat:** Java'da Builder'ın en büyük motivasyonu, isimli
parametre olmaması yüzünden on parametreli constructor'ların okunamaz
olmasıdır. TypeScript'te bir **options nesnesi** bu problemi çoğu zaman tek
başına çözer: `createRequest({ method: 'GET', url, timeoutMs: 2_000 })`.
Builder ancak kurulum gerçekten **adımlı** olduğunda (sorgu oluşturucular:
Knex, Kysely, Mongo aggregation pipeline yardımcıları) ya da adımlar arasında
doğrulama gerektiğinde değer katar.

### Chain of Responsibility

**Problem:** Bir isteği işleyebilecek birden çok nesne var ve hangisinin
işleyeceği önceden belli değil.

**Fikir:** İşleyicileri bir zincire diz. Her halka isteği ya işler ya da
sonrakine iletir. Gönderen, isteği kimin işlediğini bilmez.

Backend'deki en tanıdık örneği **Express middleware zinciridir**: her
middleware `next()` çağırarak isteği sonrakine verir ya da cevabı kendisi
yazarak zinciri keser (auth başarısız → 401). Decorator bölümünde bu ayrımı
konuştuk.

```ts
type Handler = (req: IncomingReq, next: () => Promise<Res>) => Promise<Res>;

function chain(handlers: readonly Handler[], last: () => Promise<Res>) {
  return (req: IncomingReq): Promise<Res> => {
    const run = (i: number): Promise<Res> =>
      i === handlers.length
        ? last()
        : handlers[i]!(req, () => run(i + 1));
    return run(0);
  };
}
```

**Bedel:** İsteğin hiçbir halka tarafından işlenmeme ihtimali vardır ve
zincirin sırası örtük bir bağımlılıktır (auth, rate limit'ten önce mi sonra
mı?).

### Bridge

**Problem:** İki bağımsız eksende varyasyon var ve kalıtımla birleştirmek
kombinasyon patlamasına yol açıyor. Örneğin bildirim **türleri** (sipariş
onayı, kampanya, şifre sıfırlama) ve gönderim **kanalları** (SMS, e-posta,
push).

**Fikir:** İki ekseni ayrı hiyerarşilere böl ve birini diğerine composition
ile bağla. `OrderConfirmation` bir `Channel`'a sahip olur. 3 tür × 3 kanal için
9 sınıf yerine 3 + 3 sınıf.

Bridge, Strategy'ye çok benzer. Fark yine niyettedir: Bridge genelde tasarım
anında iki hiyerarşiyi bağımsız geliştirmek için kurulur, Strategy ise bir
algoritmayı değiştirilebilir yapmak için.

### Flyweight

**Problem:** Çok sayıda benzer nesne bellekte çok yer kaplıyor.

**Fikir:** Nesnelerin paylaşılabilir (intrinsic) durumunu tek bir örnekte
tut, nesneye özgü (extrinsic) durumu dışarıdan ver. Kitabın örneği, bir peyzaj
uygulamasındaki binlerce ağacın her biri için ayrı nesne yerine tek bir ağaç
nesnesi ve koordinat dizisi kullanmaktır.

JavaScript motorları string'leri ve küçük tamsayıları zaten bu fikirle
yönetir. Backend'de karşına çıktığı yer: milyonlarca kayıt işleyen bir
job'da tekrar eden değerleri (kategori adı, para birimi nesnesi) her kayıtta
yeniden oluşturmak yerine bir `Map` üzerinden paylaşmak. Bellek profilinde
somut bir sorun görmeden uygulama.

### Interpreter

**Problem:** Basit bir dili (kural ifadeleri, filtre sorguları) temsil edip
çalıştırman gerekiyor.

**Fikir:** Dilbilgisinin her kuralını bir sınıfla temsil et; ifade bu
sınıflardan oluşan bir ağaçtır ve ağaç kendi kendini yorumlar. Composite
bölümündeki kural ağacı, JSON'dan kurulduğunda tam olarak budur.

**Bedel:** Dilbilgisi büyüdükçe sınıf sayısı patlar. Gerçek bir sorgu dili
için parser üreteçleri veya hazır ifade motorları (JSONLogic, CEL gibi) daha
uygundur.

### Mediator

**Problem:** Birçok nesne birbiriyle doğrudan konuşuyor ve bağımlılık ağı
spagetti hâline geliyor.

**Fikir:** Nesneler birbiriyle değil, merkezi bir mediator ile konuşsun.
Etkileşim mantığı tek yerde toplanır.

Backend karşılığı: bir saga **orchestrator**'ı, servislerin birbirini çağırması
yerine akışı koordine eder. Bedeli: mediator kolayca her şeyi bilen bir
"god object"e dönüşür. Kitap da bu riski açıkça belirtir.

### Memento

**Problem:** Bir nesnenin durumunu, iç yapısını dışarıya açmadan kaydedip
sonra geri yüklemek.

**Fikir:** Nesne kendi durumunun bir anlık görüntüsünü (memento) üretir.
Görüntüyü saklayan taraf (caretaker) onun içeriğine bakamaz; sadece geri
verir. Command bölümünde konuştuğumuz "snapshot ile undo" bunun
uygulamasıdır.

JavaScript'te `structuredClone()` derin kopya almayı kolaylaştırır. Ama
memento'nun asıl fikri kopyalamak değil, **kapsüllemeyi bozmadan**
saklamaktır.

### Prototype

**Problem:** Bir nesneyi sıfırdan oluşturmak pahalı veya karmaşık; var olan
bir örnekten kopyalamak daha kolay.

**Fikir:** Yeni nesneleri mevcut bir prototipi klonlayarak üret.

JavaScript'in nesne modeli zaten **prototip tabanlıdır**: `class` sözdizimi
bile altta prototip zinciri kurar. Pratikte bu pattern'ın günlük karşılığı
şablon nesneyi kopyalayıp değiştirmektir:
`{ ...defaultSettings, locale: 'tr' }` veya `structuredClone(template)`. Spread
yüzeysel (shallow) kopya alır; iç içe nesneleri paylaşır, buna dikkat et.

### Visitor

**Problem:** Değiştiremediğin veya değiştirmek istemediğin bir nesne yapısına
(genelde bir Composite ağacına) yeni işlemler eklemek.

**Fikir:** İşlemi ayrı bir visitor nesnesine koy. Ağaç düğümleri visitor'ı
kabul eder (`accept(visitor)`) ve visitor her düğüm tipi için ayrı bir metotla
çalışır.

En yaygın gerçek örneği derleyici araçlarıdır: Babel eklentileri ve ESLint
kuralları AST üzerinde visitor nesneleri tanımlar
(`{ CallExpression(node) { ... } }`). TypeScript'te discriminated union +
`switch` + `never` kontrolü, Visitor'ın yaptığı işi (her tip için ayrı işlem,
unutulanı derleyicinin yakalaması) çoğu zaman daha az törenle yapar.

**Bedel:** Ağaca yeni bir düğüm tipi eklemek bütün visitor'ları
değiştirmeyi gerektirir. Visitor, düğüm tipleri sabit ve işlemler sık
değişiyorsa uygundur.

---

## 18. 🗺️ Hangi Problemde Hangi Pattern?

Bu bölümü bir **sözlük** gibi kullan, bir **reçete** gibi değil. Önce problemi
somut olarak tarif et; tarifin hangi satıra benzediğine bak; sonra o pattern'ın
"ne zaman kullanma" bölümünü oku.

```mermaid
flowchart TD
  START{"Ne değişiyor ya da<br/>ne acıtıyor?"}
  START --> CR["Nesne oluşturma"]
  START --> ST["Nesnelerin bir araya gelişi"]
  START --> BH["Davranış ve iletişim"]

  CR --> CR1{"Hangi sınıfın oluşturulacağı<br/>koşula mı bağlı?"}
  CR1 -->|"tek yerde karar"| SF["Simple Factory"]
  CR1 -->|"alt sınıf karar versin"| FM["Factory Method"]
  CR1 -->|"uyumlu nesne ailesi"| AF["Abstract Factory"]
  CR --> CR2{"Kurulum adımlı ve<br/>doğrulama gerektiriyor mu?"}
  CR2 -->|"evet"| BU["Builder (önce options<br/>nesnesini dene)"]
  CR --> CR3{"Process başına<br/>tek örnek mi?"}
  CR3 -->|"evet"| SG["Composition root'ta tek örnek<br/>(Singleton son çare)"]

  ST --> ST1{"Interface<br/>uyumsuz mu?"}
  ST1 -->|"evet"| AD["Adapter"]
  ST --> ST2{"Davranış eklemek,<br/>interface aynı kalsın?"}
  ST2 -->|"evet"| DE["Decorator"]
  ST --> ST3{"Karmaşık alt sistem,<br/>basit giriş noktası?"}
  ST3 -->|"evet"| FA["Facade"]
  ST --> ST4{"Parça-bütün<br/>ağacı mı?"}
  ST4 -->|"evet"| CO["Composite"]
  ST --> ST5{"Erişimi kontrol etmek<br/>(uzak, lazy, yetki, cache)?"}
  ST5 -->|"evet"| PR["Proxy"]

  BH --> BH1{"Bir algoritmanın<br/>farklı versiyonları?"}
  BH1 -->|"tamamı değişiyor"| SR["Strategy (çoğu zaman<br/>bir fonksiyon)"]
  BH1 -->|"bazı adımları değişiyor"| TM["Template Method"]
  BH --> BH2{"Bir olay birden çok<br/>tarafı ilgilendiriyor mu?"}
  BH2 -->|"evet"| OB["Observer / event"]
  BH --> BH3{"İşlem saklansın, kuyruğa<br/>konsun, geri alınsın?"}
  BH3 -->|"evet"| CM["Command"]
  BH --> BH4{"Davranış nesnenin<br/>durumuna mı bağlı?"}
  BH4 -->|"evet"| SA["State veya geçiş tablosu"]
  BH --> BH5{"Kaynağı bilmeden<br/>sırayla dolaşmak?"}
  BH5 -->|"evet"| IT["Iterator (generator)"]
```

### Hızlı referans tablosu

| Pattern | Çözdüğü problem | Arkasındaki ilke | Modern TS/JS karşılığı | Bedeli |
|---|---|---|---|---|
| **Strategy** | Değiştirilebilir algoritma | Encapsulate what varies, composition | Fonksiyon parametresi | Seçim mantığı yine bir yerde yazılmalı |
| **Observer** | Bire-çok bildirim | Loose coupling | `EventEmitter`, `EventTarget` | Görünmez kontrol akışı, sızan listener |
| **Decorator** | Davranış ekleme | Open-Closed | Higher-order function | Çok küçük nesne, uzun stack trace |
| **Simple Factory** | Oluşturma kararını toplamak | Encapsulate what varies | Fonksiyon + `never` kontrolü | Az |
| **Factory Method** | Alt sınıfın oluşturma kararı | Dependency Inversion | Constructor'dan bağımlılık almak | Kalıtım hiyerarşisi |
| **Abstract Factory** | Uyumlu nesne aileleri | Dependency Inversion | Composition root | Yeni ürün türü bütün factory'leri değiştirir |
| **Singleton** | Tek örnek | — | Modül, composition root | Global durum, test zorluğu |
| **Command** | İşlemi nesneleştirmek | Encapsulate what varies (çağrının kendisi) | Closure, kuyruk mesajı | Dolaylılık |
| **Adapter** | Interface uyumsuzluğu | Program to an interface | `util.promisify`, ACL | Anlamsal farkı gizleyemez |
| **Facade** | Karmaşık alt sistem | Least Knowledge | Application service, BFF | God class riski |
| **Template Method** | Sabit iskelet, değişen adımlar | Hollywood | Adımları fonksiyon olarak geçmek | Kalıtıma sıkı bağ |
| **Iterator** | Yapıdan bağımsız dolaşma | Single Responsibility | Generator, `for await` | Tek geçiş, rastgele erişim yok |
| **Composite** | Parça-bütün ağacı | Program to an interface | Discriminated union, recursive fonksiyon | Transparency/safety ödünleşmesi |
| **State** | Duruma bağlı davranış | Encapsulate what varies | Geçiş tablosu, XState | Durumlar arası bağımlılık |
| **Proxy** | Erişim kontrolü | — | Yerleşik `Proxy`, client stub | Gizli davranış (cache, ağ) |

---

## 19. 🤒 Pattern Fever: Aşırı Mühendislik ve Yapay Zeka

### Kitabın kendi uyarısı

Kitabın son bölümü, pattern'ları öğrenen birinin geçtiği evreleri anlatır.
Kendi cümlelerimizle özetlersek:

1. **Başlangıç zihni:** Her yerde pattern görür. "Buraya bir pattern
   koymalıyım" diye düşünür ve pattern'ı problemden önce seçer.
2. **Orta seviye zihin:** Nerede gerekli olduğunu ve nerede olmadığını
   ayırt etmeye başlar, ama hâlâ pattern'ları kodun içine sığdırmaya
   çalışır.
3. **Zen zihni:** Pattern'ları doğal olarak gerektiği yerde görür. En basit
   çözümü arar; pattern'a ancak problem onu gerçekten istediğinde başvurur.

Kitap ayrıca bir tasarım yaparken pattern'ları **sonradan** (refactoring
sırasında) uygulamanın, baştan kurmaktan genellikle daha sağlıklı olduğunu
söyler. Önce basit kodu yaz; değişim ihtiyacı somutlaştığında ve kod
acıtmaya başladığında pattern'a doğru refactor et.

### Belirtiler

Bir kod tabanında pattern fever'ın tipik belirtileri:

- **Tek implementasyonlu interface'ler.** `IUserService` ve tek bir
  `UserService`. Interface, bir varyasyon noktası olduğunu iddia ediyor ama
  hiçbir varyasyon yok. (Test için sahte gerekiyorsa TypeScript'in structural
  tipleri zaten interface'e gerek bırakmaz.)
- **Sadece `new` çağıran factory'ler.** `UserServiceFactory.create()`.
- **Tek alt sınıflı soyut sınıflar.** `AbstractBaseHandler` → `OrderHandler`.
- **İsimde pattern adı.** `OrderStrategyFactoryProvider`. İsim problemi değil
  çözümü anlatıyorsa, çözüm problemden önce seçilmiş olabilir.
- **Her şey için katman.** Bir alanı okumak için controller → facade →
  service → manager → repository → DAO zinciri.
- **"İleride lazım olur" gerekçesi.** YAGNI (You Aren't Gonna Need It):
  bugün ihtiyaç duyulmayan esneklik bugün ödenen bir maliyettir ve yarın
  gelen ihtiyaç genelde tahmin edilenden farklıdır.

### Bir örnek: aynı işin iki hâli

Görev: kullanıcının tercih ettiği dile göre selamlama metni döndür.

```ts
// Aşırı mühendislik: dört tip, bir factory, bir registry.
interface GreetingStrategy {
  greet(name: string): string;
}
class TurkishGreeting implements GreetingStrategy {
  greet(name: string): string {
    return `Merhaba ${name}`;
  }
}
class EnglishGreeting implements GreetingStrategy {
  greet(name: string): string {
    return `Hello ${name}`;
  }
}
class GreetingStrategyFactory {
  static create(locale: string): GreetingStrategy {
    return locale === 'tr' ? new TurkishGreeting() : new EnglishGreeting();
  }
}
```

```ts
// Yeterli: veri, davranış değil.
const greetings: Record<'tr' | 'en', string> = {
  tr: 'Merhaba',
  en: 'Hello',
};
const greet = (locale: 'tr' | 'en', name: string): string =>
  `${greetings[locale]} ${name}`;
```

Varyasyon sadece **veri** farkından ibaret. Strategy, davranış farkı için
vardır. Bir gün Türkçede ünvan, İngilizcede sadece ad kullanmak gibi gerçek
bir davranış farkı ortaya çıkarsa, refactor etmek beş dakika sürer.

### Yapay zeka ile üretilen kodda pattern fever

Kod asistanları ve LLM'ler pattern fever'a yatkın kod üretebilir. Bunun
gözlenebilir birkaç nedeni var (bunlar ölçülmüş istatistikler değil, pratikte
sık görülen eğilimler):

- **Eğitim verisindeki "kurumsal" örnekler.** İnternetteki öğretici kodlar,
  pattern'ları göstermek için bilerek abartılı yazılır: tek implementasyonlu
  interface'ler, her şeye bir factory. Model bu biçimi "iyi kod" olarak
  öğrenebilir.
- **Promptun dili.** "Ölçeklenebilir, genişletilebilir, SOLID'e uygun bir
  yapı kur" gibi bir istek, gerekmediği hâlde soyutlama katmanları üretmeye
  davet eder.
- **Bağlamın eksikliği.** Model kod tabanının hangi kısımlarının gerçekten
  değiştiğini (git geçmişi, ürün yol haritası) bilmez. "Encapsulate what
  varies" ilkesini uygulamak için neyin değiştiğini bilmek gerekir; bilmeyen
  her şeyi soyutlar ya da hiçbir şeyi soyutlamaz.

AI ile üretilen bir PR'ı incelerken sorulacak sorular:

1. Bu interface'in **şu anda** kaç implementasyonu var? Bir ise neden var?
2. Bu factory, `new` çağırmaktan fazla ne yapıyor?
3. Bu soyutlamayı kaldırırsam hangi test kırılır, hangi okuyucu zorlanır?
4. Bu pattern hangi **somut** değişim ihtiyacına cevap veriyor? Cevap
   "ileride belki" ise kaldır.
5. Kodun tamamını, soyutlamalar olmadan yazsam kaç satır olurdu?

Tersi de geçerli: AI, var olan bir if-else yığınını Strategy veya State'e
refactor etmekte iyi bir yardımcıdır. Hangi pattern'ın uygun olduğunu sen
söylediğinde ve testler davranışın korunduğunu doğruladığında, refactor'un
mekanik kısmını hızlandırır. Kararı sen ver, mekanik işi ona bırak.

### Anti-pattern kavramı

Kitap son bölümde anti-pattern'ı da tanımlar: bir problemden **kötü** bir
çözüme nasıl gidildiğini anlatan ve o çözümün neden cazip göründüğünü, neden
kötü olduğunu, bunun yerine ne yapılacağını açıklayan bir kayıt. Bilinen
örnekler:

- **God object:** Her şeyi bilen ve her şeyi yapan sınıf. Facade ve Mediator
  kontrolsüz büyüdüğünde buna dönüşür.
- **Golden hammer:** "Elinde çekiç olan her şeyi çivi görür." Bir pattern'ı
  (veya bir teknolojiyi) öğrenince her probleme onu uygulamak.
- **Singleton abuse:** Global değişken ihtiyacını Singleton adıyla meşru
  göstermek.
- **Lava flow:** Kimsenin neden orada olduğunu bilmediği ve silmeye cesaret
  edemediği, eski deneylerden kalma soyutlamalar.

---

## 20. 🏁 Özet ve Kaynaklar

### Dokuz ilke tek tabloda

| # | İlke | Kitapta tanıtıldığı bölüm | Tek cümlede | En çok hangi pattern'da? |
|---|---|---|---|---|
| 1 | Encapsulate what varies | 1 | Değişeni değişmeyenden ayır | Neredeyse hepsi |
| 2 | Program to an interface | 1 | Somut sınıfa değil sözleşmeye bağlan | Strategy, Adapter, Composite |
| 3 | Favor composition over inheritance | 1 | HAS-A ile davranış al | Strategy, Decorator, State |
| 4 | Loose coupling | 2 | Etkileşen nesneler birbirini az tanısın | Observer |
| 5 | Open-Closed | 3 | Yeni davranış için yeni kod ekle, eskiyi değiştirme | Decorator |
| 6 | Dependency Inversion | 4 | Üst ve alt seviye ortak soyutlamaya bağlansın | Factory'ler |
| 7 | Least Knowledge | 7 | Sadece yakın arkadaşlarınla konuş | Facade |
| 8 | Hollywood | 8 | Alt seviye takılır, üst seviye çağırır | Template Method |
| 9 | Single Responsibility | 9 | Bir sınıfın tek bir değişme nedeni olsun | Iterator |

### Akılda kalması gerekenler

- Pattern'ı değil **ilkeyi** öğren. İlkeyi bilen, pattern'ı gerektiğinde
  yeniden türetir.
- Her pattern bir şeyi esnek yaparken başka bir şeyi karmaşık yapar.
  Esnekliğin **bugün** bir müşterisi yoksa bedeli boşa ödersin.
- TypeScript'te birçok pattern bir fonksiyona, bir closure'a, bir generator'a
  ya da yerleşik bir API'ye (`EventEmitter`, `Proxy`, iteration protocol)
  iner. Sınıf ancak birden çok ilişkili metot, durum veya bağımlılık söz
  konusu olduğunda gerekir.
- Backend'de pattern'ların asıl zorluğu sınıf diyagramında değil, dağıtık
  ortamdadır: timeout, retry, idempotency, eşzamanlılık, kaybolan event'ler.
  Her bölümde bunlara ayrıca değinmemizin nedeni bu.

### Kaynaklar

- Eric Freeman, Elisabeth Robson, *Head First Design Patterns*, 2. baskı,
  O'Reilly, 2020.
  [O'Reilly sayfası](https://www.oreilly.com/library/view/head-first-design/9781492077992/)
- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, *Design Patterns:
  Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994.
- Node.js belgeleri: [Events](https://nodejs.org/api/events.html),
  [Modules: caching](https://nodejs.org/api/modules.html#caching)
- MDN: [Iteration protocols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols),
  [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)

### Bu repodaki ilgili rehberler

- [Refactoring](refactoring-turkce.md): Pattern'lara baştan değil, refactoring
  ile ulaşmanın yolu. "Replace Conditional with Polymorphism" Strategy ve
  State'e giden refactoring'dir.
- [Clean Code](clean-code-turkce.md): Fonksiyon ve sınıf düzeyinde okunabilirlik.
- [A Philosophy of Software Design](philosophy-of-software-design-turkce.md):
  "Deep module" fikri, pattern fever'a karşı iyi bir panzehir. Sığ
  soyutlamaların neden zararlı olduğunu anlatır.
- [Unit Testing](unit-testing-turkce.md): Composition ve dependency
  injection'ın test edilebilirliğe etkisi.
