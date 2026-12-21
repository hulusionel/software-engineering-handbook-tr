# 🧹 Clean Code — Türkçe Kapsamlı Rehber

> "You know you are working on clean code when each routine you read turns out to be pretty much what you expected."
> — Ward Cunningham, *Clean Code* 1. bölümde aktarıldığı şekliyle

Bu rehber, Robert C. Martin'in (Uncle Bob) **"Clean Code: A Handbook of Agile Software Craftsmanship"** kitabını Türkçe olarak, kendi örneklerimizle ve kendi cümlelerimizle anlatır. Bir çeviri değildir: kitabın fikirlerini açıklar, örnekleri TypeScript'e taşır ve bugünkü bakış açısıyla nerede haklı, nerede tartışmalı olduğunu da gösterir.

**Kitap hakkında kısa bilgi:**

- İlk baskı 2008'de Prentice Hall'dan çıktı. Kapakta Martin'in yanında Object Mentor'dan çalışma arkadaşları da var. Bazı bölümleri onlar yazdı: *Meaningful Names* (Tim Ottinger), *Error Handling* (Michael Feathers), *Boundaries* (James Grenning), *Classes* ve *Emergence* (Jeff Langr), *Systems* (Kevin Dean Wampler), *Concurrency* (Brett Schuchert).
- Örneklerin büyük kısmı **Java** ile yazılmıştır. Bu rehberde örnekler TypeScript'tir; Java'ya özgü bir nokta olduğunda bunu ayrıca belirtiyoruz.
- **İkinci baskı** Addison-Wesley'den Eylül 2025'te (bazı kaynaklarda Ekim 2025) çıktı. Yayıncının tanıtımına göre test disiplinleri, tasarım ve mimari ilkeleri genişletilmiş, Java dışındaki dillerden de örnekler eklenmiş ve yapay zekâ / LLM'ler üzerine bir bölüm konmuş. Bu rehber ağırlıklı olarak ilk baskının içeriğini anlatır; ikinci baskıya özgü bir şey söylediğimizde bunu belirtiyoruz.

> **Bu rehberi nasıl okumalı?** Clean Code'daki kuralların çoğu "her zaman doğru" kurallar değil, belli bir bağlamda doğan **sezgisel ilkeler (heuristics)**. Kitap çok etkili oldu, ama bazı tavsiyeleri (çok küçük fonksiyonlar, yorumlara karşı sert tavır, bazı örnek kodlar) bugün yaygın biçimde eleştiriliyor. Her bölümde önce kitabın söylediğini, sonra gerekiyorsa "**Dengeli bakış**" kutusunda karşı görüşü bulacaksın. Tüm eleştirileri bir arada [15. bölümde](#15--eleştiriler-ve-modern-bakış) topladık.

---

## 📖 Konular

1. [Temiz Kod Nedir?](#1--temiz-kod-nedir)
2. [Anlamlı İsimlendirme](#2--anlamlı-i̇simlendirme)
3. [Fonksiyonlar](#3--fonksiyonlar)
4. [Yorumlar (Comments)](#4--yorumlar-comments)
5. [Formatlama](#5--formatlama)
6. [Nesneler ve Veri Yapıları](#6--nesneler-ve-veri-yapıları)
7. [Hata Yönetimi (Error Handling)](#7--hata-yönetimi-error-handling)
8. [Sınırlar (Boundaries)](#8--sınırlar-boundaries)
9. [Unit Testler](#9--unit-testler)
10. [Sınıflar (Classes)](#10--sınıflar-classes)
11. [Sistemler](#11--sistemler)
12. [Ortaya Çıkan Tasarım (Emergent Design)](#12--ortaya-çıkan-tasarım-emergent-design)
13. [Eşzamanlılık (Concurrency)](#13--eşzamanlılık-concurrency)
14. [Kod Kokuları (Code Smells)](#14--kod-kokuları-code-smells)
15. [Eleştiriler ve Modern Bakış](#15--eleştiriler-ve-modern-bakış)
16. [Son Sözler](#16--son-sözler)

Kitabın genel akışı aşağı yukarı şöyle: küçük yapı taşlarından (isim, fonksiyon) başlayıp büyük yapılara (sınıf, sistem) çıkar, sonra bunları bir arada tutan disiplinleri (test, refactoring) anlatır.

```mermaid
flowchart LR
    A["İsimler"] --> B["Fonksiyonlar"]
    B --> C["Yorumlar ve Format"]
    C --> D["Nesneler / Veri Yapıları"]
    D --> E["Hata Yönetimi"]
    E --> F["Sınırlar"]
    F --> G["Sınıflar"]
    G --> H["Sistemler"]
    T["Unit Testler"] -.->|"güvenlik ağı"| B
    T -.-> G
    R["Refactoring ve Kokular"] -.->|"sürekli temizlik"| B
    R -.-> G
```

---

## 1. 🌟 Temiz Kod Nedir?

### Hikaye: İki Mutfak 👨‍🍳👩‍🍳

İki restoran düşün:

**Restoran A:** Mutfak dağınık. Tezgahta sos lekeleri, bıçaklar rastgele yerlerde, baharatlar etiketsiz kavanozlarda. Aşçı aradığını bulamıyor, sinirleniyor, yemeği yakıyor. Ama yemek bir şekilde çıkıyor.

**Restoran B:** Her alet yerli yerinde, baharatlar etiketli, tezgah temiz. Aşçı elini uzatıyor, istediğini buluyor. Yemek hem lezzetli hem hızlı çıkıyor.

İkisi de yemek üretiyor. Fark, **yarın** ortaya çıkıyor: yeni bir aşçı hangisine daha hızlı alışır? Menüye yeni bir yemek eklemek hangisinde daha kolay? Hangisinde yanlışlıkla tuz yerine şeker atılır?

Yazılımda da "çalışıyor" olmak başlangıç çizgisidir. Temiz kod, **değiştirilmesi kolay** koddur. Kod bir kere yazılır, ama yıllarca okunur ve değiştirilir.

### Ünlülerin Tanımları

Martin, kitabın ilk bölümünde tanınmış programcılara "temiz kod nedir?" diye sormuş. Cevapları kısaca şöyle özetleyebiliriz (kitaptaki uzun alıntıların özü, kendi cümlelerimizle):

| Kim | Ana fikir |
|---|---|
| **Bjarne Stroustrup** (C++'ın yaratıcısı) | Zarif ve verimli olmalı; hata yönetimi eksiksiz olmalı; tek bir şeyi iyi yapmalı. |
| **Grady Booch** (UML'in ortak yaratıcılarından) | İyi yazılmış düz yazı gibi okunmalı; tasarımcının niyetini gizlememeli. |
| **"Big" Dave Thomas** (OTI'nin kurucusu; *Pragmatic Programmer*'ın yazarı Dave Thomas ile karıştırılmamalı) | Yazarı dışında birinin de okuyup geliştirebileceği kod; testleri olmalı. |
| **Michael Feathers** (*Working Effectively with Legacy Code*) | Önemseyen birinin yazdığı belli olan kod. |
| **Ron Jeffries** (Extreme Programming'in kurucularından) | Testlerin hepsi geçer, tekrar yoktur, fikirleri ifade eder, sınıf ve metot sayısı en azdadır. |
| **Ward Cunningham** (Wiki'nin mucidi) | Okuduğun her rutin aşağı yukarı beklediğin şeyi yapar. |

Bu tanımların ortak noktası: temiz kod **okuyan insana** göre tanımlanıyor. Makine için kodun temiz olup olmaması fark etmez.

### Neden Önemli? Okuma / Yazma Oranı 📊

Martin kitapta, kod okumaya harcanan zamanın yazmaya harcanan zamana oranının **10'a 1'in çok üzerinde** olduğunu söyler. Yeni kod yazmak için bile önce eski kodu okursun: nereye ekleyeceğini, neyi çağıracağını, neyi bozabileceğini anlamak için.

Bu kontrollü bir araştırmayla ölçülmüş bir oran değil, Martin'in kendi gözlemidir. Ama sezgisel olarak doğru: okunması zor kod, **ekipteki herkesin** zamanını yavaş yavaş tüketir. Dolayısıyla kodu okumayı kolaylaştıran her şey, yazmayı da hızlandırır.

### Teknik Borç (Technical Debt) 💳

"Technical debt" metaforu Ward Cunningham'a aittir (1992). Kirli kod yazmak borç almak gibidir:

- Bugün hızlı ilerlersin (borç alırsın).
- Her değişiklikte faiz ödersin: kodu anlamak, yan etkilerini tahmin etmek, bozmamak için uğraşmak.
- Faiz biriktikçe yeni özellik eklemek yavaşlar. Sonunda ekip "her şeyi baştan yazalım" der.

Martin, bu sürecin bir kısır döngü olduğunu anlatır: dağınıklık ekibi yavaşlatır, yavaşlık yönetimi baskı yapmaya iter, baskı altındaki ekip daha da hızlı ve daha da dağınık kod yazar.

```mermaid
flowchart LR
    A["Baskı: 'Hemen yetişmeli'"] --> B["Kestirme, dağınık kod"]
    B --> C["Kod anlaşılmaz hale gelir"]
    C --> D["Her değişiklik yavaşlar,<br/>bug artar"]
    D --> E["Teslimatlar gecikir"]
    E --> A
    D -.->|"sonunda"| F["'Baştan yazalım'<br/>(büyük rewrite)"]
```

Kitaptaki önemli bir gözlem: büyük "rewrite" projeleri de genellikle aynı sona varır. Eski sistem çalışmaya devam ederken yeni sistem onu yakalamaya çalışır; yıllar sonra yeni sistem de dağınık hale gelmiş olur. Çıkış yolu, dağınıklığı **sürekli ve küçük adımlarla** temizlemektir.

> **Not:** "Hızlı gitmek için kirli yazmak gerekir" inancına Martin karşı çıkar: kirli kod sizi kısa vadede bile yavaşlatır. Bu iddia tartışmaya açıktır. Prototiplerde, atılacak kodda veya pazarı test ederken bilerek borç almak makul bir karar olabilir. Önemli olan borcun **bilinçli** alınması ve geri ödenmesidir.

### Boy Scout Kuralı 🏕️

İzcilerin "kamp alanını bulduğundan daha temiz bırak" kuralını Martin koda uyarlar: **dokunduğun kodu biraz daha temiz bırak.** Bir değişken ismini düzelt, uzun bir fonksiyondan bir parça çıkar, bir tekrarı kaldır. Büyük refactoring projeleri gerekmez; küçük iyileştirmeler birikince kod zamanla çürümek yerine iyileşir.

Pratikte dikkat edilecek nokta: temizlik değişikliklerini mümkünse davranış değişikliğinden **ayrı commit**'te yap. Review eden kişi "bu satır neden değişti, davranış mı değişti, isim mi?" diye düşünmek zorunda kalmasın.

---

## 2. 📛 Anlamlı İsimlendirme

> Bu bölüm kitapta Tim Ottinger tarafından yazılmıştır.

### Hikaye: Muamma Kod 🕵️

Şu koda bak:

```typescript
function calc(a: number, b: number, c: number): number {
  const x = a * b;
  return x - x * c;
}
```

Ne yapıyor? Çarpıp bir oran düşüyor, ama neyin nesi? Şimdi buna bak:

```typescript
function discountedTotal(
  unitPrice: number,
  quantity: number,
  discountRate: number,
): number {
  const total = unitPrice * quantity;
  return total - total * discountRate;
}
```

**Aynı mantık.** Ama artık neyi hesapladığını, hangi parametrenin ne olduğunu ve nasıl yanlış kullanılabileceğini (örneğin `discountRate`'e 20 yerine 0.2 vermek gerektiğini) anlıyorsun. İsimler, kodun **belgelendirmesinin en ucuz yoludur**.

### Kural 1: Amacını Anlatan İsimler Kullan 🎯

İyi bir isim üç soruya cevap verir: **neden var, ne yapıyor, nasıl kullanılıyor.** Bir isim yorum gerektiriyorsa, amacını anlatmıyordur.

```typescript
// ❌ KÖTÜ: yorum olmadan anlaşılmıyor
let d: number; // elapsed time in days

// ✅ İYİ: birimi ve anlamı isimde
let elapsedDays: number;
let daysSinceLastLogin: number;
```

Kitaptaki klasik örnek, bir mayın tarlası oyununda "işaretlenmiş hücreleri" bulan koddur. Orijinalinde `theList`, `x[0] == 4` gibi ifadeler vardır; kodun basit olmasına rağmen **ne** yaptığı anlaşılmaz. Aynı mantığı isimlerle anlatınca:

```typescript
// ❌ KÖTÜ: mantık basit ama bağlam yok
function getThem(theList: number[][]): number[][] {
  const list1: number[][] = [];
  for (const x of theList) {
    if (x[0] === 4) list1.push(x);
  }
  return list1;
}

// ✅ İYİ: oyunun dili kodda görünüyor
const FLAGGED = 4;

type Cell = { status: number };

function isFlagged(cell: Cell): boolean {
  return cell.status === FLAGGED;
}

function getFlaggedCells(board: Cell[]): Cell[] {
  return board.filter(isFlagged);
}
```

Kodun karmaşıklığı değişmedi. Değişen, **zihinde tutman gereken şey** azaldı: "x[0] neydi, 4 ne demekti" gibi soruları artık sormuyorsun.

### Kural 2: Yanlış Yönlendirmeden Kaçın 🚫

İsim, gerçekte olmayan bir şeyi ima etmemeli.

```typescript
// ❌ KÖTÜ: "List" diyor ama aslında Map
const accountList = new Map<string, Account>();

// ✅ İYİ
const accountsById = new Map<string, Account>();

// ❌ KÖTÜ: neredeyse aynı görünen uzun isimler
const controllerForEfficientHandlingOfStrings = 1;
const controllerForEfficientStorageOfStrings = 2;
```

Kitaptaki diğer örnekler: `l` (küçük L) ve `O` (büyük o) gibi, `1` ve `0` ile karışan değişken isimleri; `hp`, `aix`, `sco` gibi o dönem bilinen Unix platform isimlerini taşıyan kısaltmalar. Ortak nokta: okuyucunun kafasında **yanlış bir çağrışım** yaratmak.

### Kural 3: Anlamlı Ayrımlar Yap 🔤

Derleyiciyi susturmak için isimlere sayı veya anlamsız kelime eklemek, okuyucuya hiçbir şey anlatmaz.

```typescript
// ❌ KÖTÜ: a1 ve a2 hangisi kaynak, hangisi hedef?
function copyChars(a1: string[], a2: string[]): void { /* ... */ }

// ✅ İYİ
function copyChars(source: string[], target: string[]): void {
  /* ... */
}
```

"Noise word" (gürültü kelimesi) de aynı sorundur: `ProductData` ile `ProductInfo` arasındaki fark nedir? `getActiveAccount()`, `getActiveAccounts()` ve `getActiveAccountInfo()` aynı projede varsa, hangisini çağıracağını nereden bileceksin?

```typescript
// ❌ KÖTÜ: farkı belli olmayan isimler
type ProductData = { /* ... */ };
type ProductInfo = { /* ... */ };

// ✅ İYİ: fark ismin içinde
type Product = { id: string; name: string; price: number };
type ProductSummary = Pick<Product, 'id' | 'name' | 'price'>;
type ProductDetails = Product & {
  description: string;
  imageUrls: string[];
};
```

### Kural 4: Telaffuz Edilebilir İsimler Kullan 🗣️

Programlama sosyal bir iştir; kodu toplantılarda, code review'da, Slack'te konuşursun.

```typescript
// ❌ KÖTÜ: "gen-why-em-dee-aich-em-es" mi diyeceksin?
let genymdhms: Date;

// ✅ İYİ
let generatedAt: Date;
let modifiedAt: Date;
```

### Kural 5: Aranabilir İsimler Kullan 🔍

Tek harfli isimler ve çıplak sayılar (magic numbers) kodda aranamaz. Kodda `7` arattığında yüzlerce sonuç çıkar; `MAX_CLASSES_PER_STUDENT` arattığında tek bir tanım ve onu kullanan yerler çıkar.

```typescript
// ❌ KÖTÜ: 5 neyi ifade ediyor?
if (members.length > 5) throw new Error('team full');

// ✅ İYİ: hem anlamı var, hem tek yerden değişir
const MAX_TEAM_SIZE = 5;
if (members.length > MAX_TEAM_SIZE) throw new Error('team full');
```

Kitaptaki kural şudur: **ismin uzunluğu, kapsamının (scope) büyüklüğüyle orantılı olmalı.** Üç satırlık bir döngüde `i` gayet iyidir. Modülün her yerinden görünen bir sabit ise uzun ve aranabilir bir isim taşımalıdır.

### Kural 6: Kodlamalardan (Encoding) Kaçın 🏷️

Eskiden derleyiciler tür kontrolü yapmadığı için **Hungarian notation** (`strName`, `iCount`) yaygındı. Martin, modern dillerde bunun gereksiz olduğunu söyler: tür bilgisi zaten tip sisteminde ve editörde.

```typescript
// ❌ KÖTÜ: tür bilgisi isimde, üstelik tür değişince isim yalan söyler
let strPhone: string;
let m_name: string; // üye değişken öneki

// ✅ İYİ
let phone: string;
```

Arayüzler için `I` öneki (`IShapeFactory`) de bu kapsamdadır. Martin ön ek yerine, gerekiyorsa implementasyona ek koymayı (`ShapeFactoryImpl`) tercih ettiğini söyler. TypeScript topluluğunda da yaygın görüş `I` önekini kullanmamaktır, ama bu bir ekip kararıdır; .NET dünyasında `I` öneki standarttır. **Tutarlılık, hangi kuralı seçtiğinden daha önemlidir.**

### Kural 7: Zihinsel Eşleştirmeden Kaçın 🧠

Okuyucu bir ismi okurken kafasında onu başka bir şeye "çevirmek" zorunda kalmamalı. `r` görüp "bu, şemasız ve küçük harfe çevrilmiş URL idi" diye hatırlamak zorundaysan, isim kötüdür. Martin'in ifadesiyle: zeki programcı ile profesyonel programcının farkı, profesyonelin **anlaşılırlığın en önemli şey** olduğunu bilmesidir.

### Kural 8: Sınıflar İsim, Metotlar Fiil 📝

- Sınıf ve tip isimleri **isim (noun)** olur: `Customer`, `WikiPage`, `AddressParser`. `Manager`, `Processor`, `Data`, `Info` gibi belirsiz kelimelerden kaçın.
- Metot isimleri **fiil** olur: `postPayment`, `deletePage`, `save`. Erişimci (accessor) ve sorgular `get`, `is`, `has` ile başlar.

```typescript
// ❌ KÖTÜ: sınıf ne yapıyor? "Manager" her şeyi yönetebilir
class UserManager { /* ... */ }

// ✅ İYİ: sorumluluk isimde
class UserRegistration { /* ... */ }
class PasswordResetService { /* ... */ }
```

### Kural 9: Kavram Başına Tek Kelime 🎯

Aynı kavram için tek bir kelime seç ve her yerde onu kullan. Bir yerde `fetch`, başka yerde `retrieve`, başka yerde `get` kullanırsan okuyucu "bunlar arasında bir fark var mı?" diye düşünür.

```typescript
// ❌ KÖTÜ: aynı iş için üç farklı fiil
userRepo.fetchById(id);
orderRepo.retrieveById(id);
productRepo.getById(id);

// ✅ İYİ: tek kavram, tek kelime
userRepo.findById(id);
orderRepo.findById(id);
productRepo.findById(id);
```

Bunun tersi de sorun: **kelime oyunu (pun) yapma.** Projede `add` her zaman "iki değeri toplayıp yeni değer döndür" anlamına geliyorsa, bir koleksiyona eleman ekleyen metoda da `add` demek okuyucuyu yanıltır. Orada `insert` veya `append` daha doğru olur.

### Kural 10: Çözüm ve Problem Alanından İsimler 🧩

- Okuyucu programcıdır. Bilinen teknik terimleri kullanmaktan çekinme: `JobQueue`, `AccountVisitor`, `RetryPolicy`. Bunlar **çözüm alanı (solution domain)** isimleridir.
- Teknik bir karşılığı yoksa **problem alanının (problem domain)** dilini kullan: `Shipment`, `Invoice`, `Courier`. Böylece alan uzmanıyla konuşurken aynı kelimeleri kullanırsın. (Bu, Domain-Driven Design'daki *ubiquitous language* fikriyle örtüşür.)

### Kural 11: Anlamlı Bağlam Ekle, Gereksiz Bağlam Ekleme 🏗️

`state` tek başına görülürse ne anlama gelir? Bir sipariş durumu mu, adresteki il mi? Değişken bir grubun parçasıysa, onu o gruba koyarak bağlam kazandır:

```typescript
// ❌ KÖTÜ: bu değişkenler neye ait?
const firstName = 'Ayşe';
const street = 'Atatürk Caddesi';
const district = 'Kadıköy';
const city = 'İstanbul';
const postalCode = '34710';

// ✅ İYİ: kişi ile adres ayrı kavramlar, ayrı tipler
type Address = {
  street: string;
  district: string;
  city: string;
  postalCode: string;
};

type Customer = {
  firstName: string;
  lastName: string;
  address: Address;
};
```

Diğer uç: her şeyin başına uygulama adını eklemek. "Gas Station Deluxe" diye bir uygulamada her sınıfa `GSD` öneki koymak, editörde `G` yazınca yüzlerce öneri çıkarır ve hiçbir bilgi katmaz. Modül ve paket isimleri bu bağlamı zaten sağlar.

```typescript
// ❌ KÖTÜ
class GsdCustomer { /* ... */ }
class GsdOrder { /* ... */ }

// ✅ İYİ: bağlamı klasör/modül veriyor (gas-station/customer.ts)
class Customer { /* ... */ }
class Order { /* ... */ }
```

### Karar Akışı: İsim Seçmek

```mermaid
flowchart TD
    A["Yeni bir isim lazım"] --> B{"İsmi okuyan biri<br/>yorum olmadan<br/>anlıyor mu?"}
    B -->|"Hayır"| C["Amacı, birimi,<br/>rolü isme ekle"]
    C --> B
    B -->|"Evet"| D{"Projede aynı kavram için<br/>başka kelime var mı?"}
    D -->|"Evet"| E["Var olan kelimeyi kullan"]
    D -->|"Hayır"| F{"Kapsam büyük mü?<br/>(modül, public API)"}
    E --> F
    F -->|"Evet"| G["Uzun, aranabilir isim"]
    F -->|"Hayır"| H["Kısa isim yeterli<br/>(ör. döngüde i)"]
    G --> I{"İsim bulmakta<br/>zorlanıyor musun?"}
    H --> I
    I -->|"Evet"| J["Fonksiyon/sınıf muhtemelen<br/>birden fazla iş yapıyor:<br/>bölmeyi düşün"]
    I -->|"Hayır"| K["✅ Tamam"]
```

### Kontrol Listesi: İsimlendirme ✅

- [ ] İsmi okuyan biri, yorum olmadan ne olduğunu anlıyor mu?
- [ ] Gereksiz kısaltma ve tür kodlaması (encoding) yok mu?
- [ ] Telaffuz edilebilir ve aranabilir mi?
- [ ] Yanlış bir şeyi ima etmiyor mu?
- [ ] Projede aynı kavram için aynı kelime mi kullanılmış?
- [ ] Uzunluğu kapsamıyla orantılı mı?

### 🧠 Akılda Kalası Özet

> İyi isim bulmak zaman alır ama okuyan herkesin zamanını kazandırır. İsimleri değiştirmekten korkma: modern editörlerde rename güvenli bir refactoring'dir.
> **İsim seçemiyorsan, adlandırmaya çalıştığın şey muhtemelen birden fazla iş yapıyordur.**

---

## 3. 🔧 Fonksiyonlar

Bu bölüm kitabın en etkili ve aynı zamanda **en çok tartışılan** bölümüdür. Önce kitabın söylediklerini anlatacağız, sonra "Dengeli bakış" kutularında karşı görüşü vereceğiz.

### Kural 1: Küçük Olmalı! 🐜

Martin'in ilk kuralı: fonksiyonlar küçük olmalı. İkinci kuralı: **bundan da küçük olmalı.** Kitapta fonksiyonların 20 satıra neredeyse hiç ulaşmaması gerektiğini söyler ve 2 ila 4 satırlık fonksiyonlardan oluşan bir programı örnek gösterir. (Martin, Ousterhout ile tartışmasında bu örneğin Kent Beck ile 1999'da TDD alıştırması olarak yazdıkları bir applet olduğunu ve kitabın keyfi bir satır sınırı koymadığını belirtir.) Ayrıca `if`, `else`, `while` bloklarının içinin ideal olarak **tek satır**, genellikle de bir fonksiyon çağrısı olmasını önerir. Bu da girinti seviyesinin bir veya iki ile sınırlı kalması demektir.

Neden? Çünkü küçük bir fonksiyonun ismi, yaptığı işi tam olarak anlatabilir. Uzun bir fonksiyonun ismi ise içindekilerin ancak bir özetidir.

```typescript
// ❌ KÖTÜ: farklı işler tek fonksiyonda
async function processOrder(order: Order): Promise<void> {
  // validasyon
  if (order.items.length === 0) throw new Error('empty order');
  if (!order.userId) throw new Error('missing user');

  // fiyat hesaplama
  let total = 0;
  for (const item of order.items) {
    const line = item.unitPrice * item.quantity;
    total += line - line * (item.discountRate ?? 0);
  }

  // stok kontrolü: her ürün için ayrı sorgu (N+1 problemi!)
  for (const item of order.items) {
    const stock = await db.stock.findOne({ sku: item.sku });
    if (!stock || stock.available < item.quantity) {
      throw new Error(`out of stock: ${item.sku}`);
    }
  }

  // kaydet + e-posta
  await db.orders.insertOne({ ...order, total });
  await mailer.send(order.userId, 'Siparişiniz alındı');
}
```

Bu fonksiyonda iki sorun var. Birincisi Clean Code'un konusu: farklı soyutlama seviyelerindeki işler (iş akışı, döngü detayı, veritabanı sorgusu) iç içe. İkincisi Clean Code'da yazmayan ama gerçek hayatta çok önemli bir sorun: döngü içinde veritabanı sorgusu var. 50 ürünlük bir sipariş 50 ayrı sorgu demek.

```typescript
// ✅ İYİ: üst seviye fonksiyon bir "içindekiler" sayfası gibi
async function processOrder(order: Order): Promise<void> {
  validateOrder(order);
  const total = calculateTotal(order.items);
  await ensureStockAvailable(order.items);
  await saveOrder(order, total);
  await sendConfirmation(order);
}

function calculateTotal(items: OrderItem[]): number {
  return items.reduce((sum, item) => sum + lineTotal(item), 0);
}

function lineTotal(item: OrderItem): number {
  const gross = item.unitPrice * item.quantity;
  return gross - gross * (item.discountRate ?? 0);
}

async function ensureStockAvailable(items: OrderItem[]): Promise<void> {
  // Tek sorgu: N ürün için N sorgu atmak yerine $in ile toplu okuma.
  const skus = items.map((i) => i.sku);
  const stocks = await stockRepo.findBySkus(skus);
  const short = items.filter(
    (i) => (stocks.get(i.sku) ?? 0) < i.quantity,
  );
  if (short.length > 0) throw new OutOfStockError(short);
}
```

`processOrder` artık beş satırlık bir özet. Detayını merak ettiğin adıma "zoom" yapabilirsin; merak etmiyorsan okumaya gerek yok.

> **Dengeli bakış — Fonksiyon uzunluğu:** "2-4 satır" hedefi kitabın en çok eleştirilen tavsiyesidir.
>
> - John Ousterhout (*A Philosophy of Software Design*), Martin ile 2024-2025'te yaptığı ve GitHub'da yayınladığı yazılı tartışmada, Clean Code'da bir fonksiyonun "fazla kısa" olabileceğine dair hiçbir uyarı bulamadığını söyler. Ona göre bir işi çok parçaya bölmek karmaşıklığı yok etmez, **parçalar arasındaki bağlantılara taşır**: okuyucu artık beş fonksiyon arasında gidip gelerek akışı kafasında birleştirmek zorundadır. Birbirini anlamadan okunamayan fonksiyonlara "conjoined methods" der.
> - Steve McConnell *Code Complete* (2. baskı) kitabında rutin uzunluğu üzerine 1980'lerden çalışmaları derler. Bu çalışmaların sonuçları çelişkilidir: bazıları belirli bir boyuta (yaklaşık 200 satıra) kadar rutin uzunluğu arttıkça satır başına hata sayısının **azaldığını** bulmuştur; çok uzun rutinlerin (yüzlerce satır) hataya daha açık olduğu konusunda ise kaynaklar hemfikirdir. McConnell'in vardığı sonuç, karmaşık bir algoritma gerektiriyorsa rutinin 100-200 satıra kadar doğal biçimde büyümesine izin verilebileceğidir.
>
> **Pratik çıkarım:** Hedef "satır sayısı" değil, **tek bir soyutlama seviyesinde kalan ve tek başına anlaşılabilen** fonksiyonlardır. Bir parçayı çıkardığında okuyucu onu anlamak için yine çağırana bakmak zorunda kalıyorsa, çıkarmak kodu iyileştirmemiştir.

### Kural 2: Tek Bir Şey Yap! ☝️

Kitabın en bilinen cümlelerinden biri: fonksiyonlar tek bir şey yapmalı, onu iyi yapmalı ve sadece onu yapmalı.

Peki "tek şey" ne demek? `processOrder` beş iş yapmıyor mu? Martin'in cevabı: fonksiyonun adımları, **ismindeki işin bir alt seviyesindeyse** fonksiyon tek bir şey yapıyordur. `processOrder`'ın adımları "sipariş işleme"nin alt adımlarıdır, yani tek bir şeydir.

Kitaptaki pratik test: **Fonksiyondan, kendi içeriğini tekrar etmekten öte bir isme sahip başka bir fonksiyon çıkarabiliyorsan**, fonksiyon birden fazla şey yapıyordur.

```typescript
// ❌ İki iş: doğrulama + kalıcı hale getirme
async function validateAndSaveUser(input: NewUser): Promise<User> {
  if (!input.email.includes('@')) {
    throw new ValidationError('email');
  }
  if (input.age < 18) throw new ValidationError('age');
  return userRepo.insert(input);
}

// ✅ Her parça kendi işini yapıyor; birleştiren ayrı
function validateNewUser(input: NewUser): void {
  if (!input.email.includes('@')) {
    throw new ValidationError('email');
  }
  if (input.age < 18) throw new ValidationError('age');
}

async function registerUser(input: NewUser): Promise<User> {
  validateNewUser(input);
  return userRepo.insert(input);
}
```

Fonksiyon isminde **"And"** veya **"Or"** görüyorsan, birden fazla iş yaptığına dair güçlü bir ipucudur.

### Kural 3: Soyutlama Seviyesini Koru ve "Step-Down Rule" 🪜

Bir fonksiyondaki tüm ifadeler **aynı soyutlama seviyesinde** olmalı. Yüksek seviyeli bir kavramın (`renderPage`) yanında düşük seviyeli bir detay (regex, byte işlemi) görürsen, okuyucu hangisinin önemli olduğunu ayırt edemez. Daha kötüsü, detaylar fonksiyona birikmeye başlar.

```typescript
// ❌ KÖTÜ: seviyeler karışmış
function renderPage(html: string, res: ServerResponse): void {
  const title = /<title>(.*?)<\/title>/.exec(html)?.[1] ?? '';
  appendHeader(title);                          // yüksek seviye
  const body = Buffer.from(html, 'utf-8');      // düşük seviye
  res.setHeader('content-length', body.length); // protokol detayı
  res.end(body);
}

// ✅ İYİ: tek seviye; detaylar bir alt fonksiyonda
function renderPage(html: string, res: ServerResponse): void {
  appendHeader(extractTitle(html));
  sendHtml(res, html);
}
```

> **Analoji:** Bir yemek tarifinde "1. Soğanı doğra. 2. Bıçağın çelik alaşımındaki karbon oranını kontrol et. 3. Soğanı kavur." yazmak tuhaftır. 2. adım başka bir seviyeye aittir.

**Step-Down Rule (Basamak Kuralı):** Kod yukarıdan aşağıya bir anlatı gibi okunmalı. Her fonksiyonun ardından, bir alt soyutlama seviyesindeki fonksiyonlar gelmeli. Kitap bunu, her paragrafı "YAPMAK İÇİN..." diye başlayan bir metne benzetir: "Sayfayı render etmek için başlığı ekleriz ve HTML'i göndeririz. Başlığı eklemek için..."

```mermaid
flowchart TD
    subgraph L1["Seviye 1: Ne yapılıyor?"]
        A["processOrder"]
    end
    subgraph L2["Seviye 2: Hangi adımlarla?"]
        B["validateOrder"]
        C["calculateTotal"]
        D["ensureStockAvailable"]
        E["saveOrder"]
    end
    subgraph L3["Seviye 3: Nasıl?"]
        F["lineTotal"]
        G["stockRepo.findBySkus"]
        H["orderRepo.insert"]
    end
    A --> B
    A --> C
    A --> D
    A --> E
    C --> F
    D --> G
    E --> H
```

Okuyucu üst seviyeden başlar, sadece ihtiyacı olan dala iner. Yukarıdaki resimde "fiyat nasıl hesaplanıyor?" sorusunun cevabı için `processOrder → calculateTotal → lineTotal` yolunu izlemen yeter; stok veya kayıt koduna bakmazsın.

### Kural 4: Switch İfadeleri 🔀

`switch` (veya uzun `if/else` zinciri) doğası gereği N şey yapar. Martin'in önerisi: switch'i bir kez, **düşük seviyede, bir factory içinde** kullan ve sonrasında polimorfizm ile devam et. Böylece yeni bir tür eklediğinde onlarca yerdeki switch'i değiştirmek zorunda kalmazsın.

```typescript
// ❌ Aynı switch birçok fonksiyonda tekrar ediyor
function calculatePay(e: Employee): number {
  switch (e.type) {
    case 'commissioned': return commissionedPay(e);
    case 'hourly': return hourlyPay(e);
    case 'salaried': return salariedPay(e);
  }
}
// isPayday(e), deliverPay(e) ... hepsinde aynı switch

// ✅ Switch tek yerde (factory), gerisi polimorfik
interface PayPolicy {
  calculatePay(): number;
  isPayday(date: Date): boolean;
}

function makePayPolicy(e: Employee): PayPolicy {
  switch (e.type) {
    case 'commissioned': return new CommissionedPolicy(e);
    case 'hourly': return new HourlyPolicy(e);
    case 'salaried': return new SalariedPolicy(e);
  }
}
```

> **Dengeli bakış:** TypeScript'te **discriminated union + exhaustive switch** çok güçlü bir alternatiftir. Derleyici, yeni bir tür eklendiğinde ele alınmayan her switch'i hata olarak gösterir (`never` kontrolü ile). Bu durumda switch'i birçok yerde kullanmak tehlikeli olmaktan çıkar ve yeni **işlem** eklemek kolaylaşır. Hangisinin daha iyi olduğu, sistemde daha sık neyin değiştiğine bağlıdır: yeni **tür** mü ekleniyor, yeni **işlem** mi? Bu konuya [6. bölümde](#6--nesneler-ve-veri-yapıları) "expression problem" başlığında döneceğiz. Casey Muratori'nin performans eleştirisi de tam olarak bu tavsiyeyi hedef alır (bkz. [15. bölüm](#15--eleştiriler-ve-modern-bakış)).

### Kural 5: Açıklayıcı İsimler Kullan 🏷️

Fonksiyon küçüldükçe ve tek iş yaptıkça, ona iyi isim bulmak kolaylaşır. Uzun ve açıklayıcı bir isim, kısa ve gizemli bir isimden iyidir. İsimlendirmede tutarlı ol: `includeSetupPage`, `includeTeardownPage`, `includeSuiteSetupPage` gibi aynı kalıbı izleyen isimler, okuyucuya bir hikaye anlatır.

### Kural 6: Fonksiyon Argümanları 📥

Kitaptaki sıralama:

| Argüman sayısı | Kitaptaki terim | Kitabın tavrı |
|---|---|---|
| 0 | niladic | İdeal |
| 1 | monadic | Çok iyi |
| 2 | dyadic | Kabul edilebilir |
| 3 | triadic | Mümkünse kaçın |
| 3'ten fazla | polyadic | Çok özel bir gerekçe ister |

Argümanlar neden maliyetli? Her argüman, okuyucunun aklında tutması gereken bir kavramdır. Ayrıca test açısından: üç argümanlı bir fonksiyonun bütün kombinasyonlarını test etmek, tek argümanlıdan katlanarak zordur. **Sıralama** da bir tuzaktır: `assertEquals(expected, actual)` sırasını kaç kişi ilk denemede doğru hatırlar?

TypeScript'te birden fazla ilişkili argüman için en yaygın çözüm **parameter object** (isimlendirilmiş argümanlar):

```typescript
// ❌ KÖTÜ: 28 ne, 'admin' ne? Sırayı karıştırmak çok kolay
createUser('Ali', 'ali@example.com', 28, 'admin', 'engineering');

// ✅ İYİ: her değerin adı çağrı yerinde görünür
type CreateUserInput = {
  name: string;
  email: string;
  age: number;
  role: 'admin' | 'member';
  department: string;
};

function createUser(input: CreateUserInput): Promise<User> {
  /* ... */
}

createUser({
  name: 'Ali',
  email: 'ali@example.com',
  age: 28,
  role: 'admin',
  department: 'engineering',
});
```

> **Dikkat:** Parameter object, argüman sayısını "kozmetik olarak" bire indirir ama fonksiyonun bağımlı olduğu kavram sayısını azaltmaz. Bu nesneler gerçek bir kavrama karşılık geliyorsa (ör. `DateRange`, `Address`) çok değerlidir; sadece "argümanları paketlemek" için oluşturuluyorsa karmaşıklık yine oradadır.

**Çıktı argümanlarından (output arguments) kaçın.** Bir fonksiyonun argümanını değiştirerek sonuç döndürmesi şaşırtıcıdır. `appendFooter(report)` çağrısını gören biri, `report`'un değişeceğini mi yoksa `report`'un bir yere ekleneceğini mi düşünür? Sonucu **döndür** veya değişim nesnenin kendi davranışı olsun (`report.appendFooter()`).

### Kural 7: Flag (Boolean) Argüman Kullanma 🚩

Fonksiyona `true`/`false` geçmek, fonksiyonun **iki farklı şey** yaptığını açıkça ilan etmektir. Üstelik çağrı yerinde `render(true)` hiçbir şey anlatmaz.

```typescript
// ❌ KÖTÜ: çağrı yerinde true ne demek?
getUsers(true);

function getUsers(includeInactive: boolean): Promise<User[]> {
  return includeInactive
    ? userRepo.findAll()
    : userRepo.find({ status: 'active' });
}

// ✅ İYİ: iki ayrı niyet, iki ayrı isim
function getActiveUsers(): Promise<User[]> {
  return userRepo.find({ status: 'active' });
}

function getAllUsers(): Promise<User[]> {
  return userRepo.findAll();
}
```

> **Dengeli bakış:** İki davranış gerçekten ayrıysa bölmek doğrudur. Ama boolean sadece küçük bir varyasyonu kontrol ediyorsa (ör. bir sorguya filtre eklemek), isimlendirilmiş bir seçenek (`{ includeInactive: true }`) okunabilirliği korur ve tekrarı önler. Asıl sorun boolean'ın kendisi değil, çağrı yerinde **anlamsız** görünmesidir.

### Kural 8: Yan Etkilerden (Side Effects) Kaçın 💥

Yan etki, fonksiyonun isminin söz vermediği bir şeyi gizlice yapmasıdır. Kitaptaki örnek, bir parola kontrol fonksiyonunun parolayı doğruladıktan sonra **oturumu (session) da başlatmasıdır**. İsminden bunu anlayamayan biri, sadece parolayı kontrol etmek için bu fonksiyonu çağırırsa, kullanıcının var olan oturumunu istemeden sıfırlar. Bu bir **temporal coupling** (zamansal bağlılık) yaratır: fonksiyon sadece belli bir anda güvenle çağrılabilir.

```mermaid
sequenceDiagram
    participant C as Çağıran kod
    participant P as checkPassword
    participant S as Session
    C->>P: checkPassword(user, pw)
    P->>P: hash karşılaştır
    P->>S: initialize() (gizli yan etki!)
    Note over S: Mevcut oturum sıfırlandı
    P-->>C: true
    Note over C: Çağıran sadece kontrol<br/>istediğini sanıyordu
```

```typescript
import { timingSafeEqual } from 'node:crypto';

// ✅ Sorgu sadece sorgu: yan etkisi yok
async function isPasswordValid(
  user: User,
  password: string,
): Promise<boolean> {
  const hash = await hashPassword(password, user.passwordSalt);
  // timingSafeEqual: karşılaştırma süresi eşleşen bayt sayısını
  // sızdırmasın diye (timing attack). İki buffer eşit boyda olmalı.
  return hash.length === user.passwordHash.length
    && timingSafeEqual(hash, user.passwordHash);
}

// ✅ Yan etki isimde açıkça söyleniyor
async function logIn(user: User, password: string): Promise<Session> {
  if (!(await isPasswordValid(user, password))) {
    throw new UnauthorizedError();
  }
  return sessions.start(user.id);
}
```

Yan etki kaçınılmazsa (her gerçek program bir noktada veritabanına yazar), en azından **isimde belli et**.

### Kural 9: Command-Query Separation (CQS) 🔀

Bu fikir Bertrand Meyer'e aittir: bir fonksiyon ya bir **şey yapar (command)** ya da bir **şey söyler (query)**, ikisini birden yapmaz.

```typescript
// ❌ KÖTÜ: hem değiştiriyor hem sonuç döndürüyor
// "username 'bob' mu?" yoksa "username'i 'bob' yap" mı?
if (set('username', 'bob')) { /* ... */ }

// ✅ İYİ: soru ile eylem ayrı
if (!attributeExists('username')) {
  setAttribute('username', 'bob');
}
```

> **Dengeli bakış:** CQS pratik bir rehberdir, mutlak değil. `Array.prototype.pop()` hem diziyi değiştirir hem eleman döndürür ve herkes ne yaptığını bilir. Ayrıca eşzamanlı sistemlerde "önce sor, sonra yap" (check-then-act) deseni **race condition** doğurabilir; orada atomik "dene ve sonucu döndür" işlemleri (`insertIfAbsent`, MongoDB'de `findOneAndUpdate`, Redis'te `SET NX`) doğru tercihtir. Bkz. [13. bölüm](#13--eşzamanlılık-concurrency).

### Kural 10: Hata Kodu Yerine Exception, ve Try/Catch'i Ayır ⚠️

Hata kodu döndürmek, çağıranı hatayı **hemen** ele almaya zorlar ve iç içe `if`'ler doğurur. Exception kullanınca normal akış ile hata akışı ayrılır. Martin bir adım daha ileri gider: `try/catch` bloğu kodun yapısını bozduğu için içeriğini ayrı bir fonksiyona çıkar, çünkü **hata yönetimi de "tek bir iş"tir**. Detaylar [7. bölümde](#7--hata-yönetimi-error-handling).

### Kural 11: DRY — Don't Repeat Yourself 🔁

"DRY" terimi Andy Hunt ve Dave Thomas'ın *The Pragmatic Programmer* (1999) kitabından gelir. Asıl tanımı kod satırları hakkında değil, **bilgi** hakkındadır: her bilgi parçasının sistemde tek, net, yetkili bir temsili olmalı. Martin kitapta tekrarı yazılımdaki pek çok kötülüğün kökü olarak görür.

```typescript
// ❌ KÖTÜ: e-posta kuralı üç yerde; biri değişirse diğerleri unutulur
function createUser(data: UserInput): void {
  if (!data.email.includes('@')) throw new ValidationError('email');
  // ...
}
function updateUser(data: UserInput): void {
  if (!data.email.includes('@')) throw new ValidationError('email');
  // ...
}

// ✅ İYİ: kural tek yerde
function assertValidEmail(email: string): void {
  if (!email.includes('@')) throw new ValidationError('email');
}
```

> **Dengeli bakış — Yanlış soyutlama:** İki kod parçasının **bugün** benzer görünmesi, aynı bilgiyi temsil ettikleri anlamına gelmez. Sandi Metz'in ünlü cümlesi: *"duplication is far cheaper than the wrong abstraction"* (2016, "The Wrong Abstraction" yazısı). İki farklı nedenle değişecek kodu erken birleştirirsen, ileride soyutlamaya `if` ve parametre eklemeye başlarsın ve kod tekrarlanmış halinden daha karmaşık hale gelir. Yaygın bir pratik kural: tekrarı üçüncü kez gördüğünde soyutla (*rule of three*). Asıl soru şudur: **bu iki parça aynı nedenle mi değişir?**

### Kural 12: Yapısal Programlama ve Erken Return 🚪

Dijkstra'nın yapısal programlama kuralı (her fonksiyonun tek girişi ve tek çıkışı olmalı) büyük fonksiyonlar için anlamlıdır. Martin, fonksiyonlar küçük tutulduğunda **birden fazla `return`, `break` veya `continue`'nun zararsız**, hatta bazen daha anlaşılır olduğunu söyler. `goto` ise küçük fonksiyonlarda da anlamsızdır.

Erken return'ün (guard clause) en yaygın kullanımı, hata ve sınır durumlarını fonksiyonun başında elemektir:

```typescript
// ❌ Derin iç içe if: mutlu yol en sağda kayboluyor
function shippingCost(order: Order): number {
  if (order.items.length > 0) {
    if (order.address.country === 'TR') {
      if (order.total < FREE_SHIPPING_LIMIT) {
        return DOMESTIC_FEE;
      } else {
        return 0;
      }
    } else {
      return internationalFee(order);
    }
  } else {
    throw new ValidationError('empty order');
  }
}

// ✅ Guard clause: önce istisnalar, sonra ana kural
function shippingCost(order: Order): number {
  if (order.items.length === 0) throw new ValidationError('empty order');
  if (order.address.country !== 'TR') return internationalFee(order);
  if (order.total >= FREE_SHIPPING_LIMIT) return 0;
  return DOMESTIC_FEE;
}
```

### Böyle Fonksiyonları Nasıl Yazarsın? ✍️

Kitaptaki en dürüst kısımlardan biri burasıdır. Martin, bu kurallara göre fonksiyonları **ilk seferde** yazmadığını söyler. İlk taslak uzun ve karmaşık olur, uzun argüman listeleri, tekrarlar vardır. Ama o kodu kapsayan **unit testleri** de vardır. Sonra fonksiyonları böler, isimleri değiştirir, tekrarları kaldırır ve her adımda testlerin geçtiğini kontrol eder.

Bu süreç bir yazarın taslak yazıp düzeltmesine benzer: önce düşünceni kâğıda dökersin, sonra okunur hale getirirsin.

```mermaid
flowchart LR
    A["1. Çalışan ama<br/>dağınık taslak"] --> B["2. Testlerle<br/>güvenceye al"]
    B --> C["3. Küçük bir<br/>refactoring adımı"]
    C --> D{"Testler<br/>yeşil mi?"}
    D -->|"Hayır"| E["Adımı geri al<br/>veya düzelt"]
    E --> C
    D -->|"Evet"| F{"Kod yeterince<br/>anlaşılır mı?"}
    F -->|"Hayır"| C
    F -->|"Evet"| G["✅ Commit"]
```

### Uzun Bir Fonksiyonu Parçalamak: Önce ve Sonra

Aşağıdaki diyagram, bir HTTP handler'ın refactoring öncesi ve sonrası yapısını gösteriyor. Öncesinde tek fonksiyonda her şey var; sonrasında her parçanın tek bir sorumluluğu ve tek bir değişme nedeni var.

```mermaid
flowchart TB
    subgraph BEFORE["Önce: tek handler"]
        X["handleCreateOrder<br/>• body parse<br/>• validasyon<br/>• fiyat hesabı<br/>• stok sorgusu<br/>• DB yazma<br/>• e-posta<br/>• response formatlama<br/>• try/catch + log"]
    end
    subgraph AFTER["Sonra: katmanlara ayrılmış"]
        R["route"] --> CT["controller<br/>(parse + response)"]
        CT --> S["orderService.place<br/>(iş kuralı)"]
        S --> P["pricing.calculateTotal"]
        S --> ST["stockRepo.findBySkus"]
        S --> OR["orderRepo.insert"]
        S --> N["notifier.orderPlaced"]
        CT --> F["formatOrder<br/>(sadece gereken alanlar)"]
        EH["errorHandler middleware"] -.->|"hataları tek yerde<br/>standart şekle çevirir"| CT
    end
    BEFORE ==>|"refactoring"| AFTER
```

### 📊 Araştırmalar Ne Diyor?

Önceki sürümde bu bölümde bazı "araştırma rakamları" vardı; kaynakları doğrulanamadığı için kaldırıldı. Doğrulanabilen birkaç bulgu:

- **Rutin uzunluğu:** Yukarıda anlatıldığı gibi, *Code Complete*'te derlenen çalışmalar çelişkili sonuçlar verir. "Kısa fonksiyon her zaman daha az hata demektir" iddiasını destekleyen net bir kanıt yoktur; çok uzun rutinlerin ise sorunlu olduğu konusunda genel bir uzlaşı vardır.
- **Code review boyutu:** SmartBear'ın Cisco'da 10 ay boyunca yaklaşık 2.500 review ve 3,2 milyon satır kod üzerinde yaptığı çalışmadan çıkan öneriler: tek seferde **200-400 satırdan** fazlasını review etmemek, saatte yaklaşık **300-500 satırı** aşmamak ve bir oturumu **60-90 dakika** ile sınırlamak. Not: bu çalışmayı, code review aracı satan şirketin kendisi yapmıştır.

### 🧠 Akılda Kalası Özet

> İyi fonksiyon: **tek bir soyutlama seviyesinde kalan, ismi yaptığı işi tam anlatan, az argümanlı, gizli yan etkisi olmayan** fonksiyondur.
> Küçüklük bir araçtır, amaç değil. Bölmek okumayı kolaylaştırıyorsa böl; okuyucuyu dosyalar arasında koşturuyorsa bölme.

---

## 4. 💬 Yorumlar (Comments)

### Kitabın Tavrı 🔥

Clean Code'un yorumlara bakışı serttir. Martin'e göre yorumların doğru kullanımı, **kodla kendimizi ifade edemediğimiz yerleri telafi etmektir**; bu yüzden her yorum, bir bakıma bir başarısızlıktır. Kitaptaki kısa ifadesiyle: *"Comments do not make up for bad code."*

Bu görüş çok tartışmalıdır (bkz. aşağıdaki "Dengeli bakış"). Ama arkasındaki mantığı anlamak önemli.

### Neden Yorumlar Sorun Çıkarır?

**1. Yorumlar eskir, kod değişir 📅**

Derleyici kodu kontrol eder, yorumu kontrol etmez. Kod değişip yorum güncellenmediğinde, yorum **yalan söylemeye** başlar. Yanlış bir yorum, hiç yorum olmamasından daha zararlıdır çünkü okuyucuyu yanlış yöne götürür.

```typescript
// Kullanıcının yaşını kontrol eder
function validateUser(user: User): void {
  // Yaş kontrolü yıllar önce kaldırılmış, yorum kalmış
  if (!user.email) throw new ValidationError('email');
}
```

**2. Yorum, kötü kodun mazereti olmamalı**

```typescript
// ❌ KÖTÜ: yorum, kötü ismi açıklamaya çalışıyor
// Kullanıcının premium üyeliği bitti mi?
function check(u: User): boolean {
  return u.d < Date.now();
}

// ✅ İYİ: isim yorumun işini görüyor
function isPremiumExpired(user: User): boolean {
  return user.premiumExpiresAt.getTime() < Date.now();
}
```

**3. Bir ifadeyi isimlendirmek, onu yorumlamaktan iyidir**

```typescript
// ❌ Yorumla açıklanan karmaşık koşul
// Çalışan saatlik ücretli mi ve 65 yaşın üstünde mi?
if (e.flags & HOURLY_FLAG && e.age > 65) { /* ... */ }

// ✅ Açıklayıcı fonksiyon (veya açıklayıcı değişken)
if (isEligibleForFullBenefits(e)) { /* ... */ }
```

### Faydalı Yorumlar ✅

Kitap, yorumların hepsini kötü saymaz. Yazılmaya değer olanlar:

#### 1. Yasal yorumlar
Telif ve lisans başlıkları. Mümkünse tam metni kopyalamak yerine standart bir lisansa referans ver.

```typescript
// Copyright (c) 2026 Example Ltd. MIT License, see LICENSE file.
```

#### 2. Bilgilendirici yorumlar
Kodun tek başına anlatamadığı bir bilgiyi verir. Örneğin bir regex'in hangi formatı eşleştirdiği:

```typescript
// Eşleşen format: "2026-12-21T14:05:00Z" (UTC, saniye hassasiyeti)
const ISO_UTC = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/;
```

Yine de mümkünse ismi geliştir: `ISO_UTC_SECONDS`.

#### 3. Niyeti açıklayan yorumlar (neden?)
Kodun **ne** yaptığını değil, **neden** öyle yapıldığını anlatır. Kodu okuyarak çıkaramayacağın kararlar burada yaşar.

```typescript
// Eşit teklifte önce gelen kazanır: açık artırma kuralları bunu
// gerektiriyor, aksi halde son saniye teklifleri adil olmaz.
if (bid.amount === highest.amount) {
  return bid.placedAt < highest.placedAt ? bid : highest;
}
```

#### 4. Netleştirme (clarification)
Değiştiremeyeceğin bir kütüphanenin anlamsız dönüş değerini çevirmek gibi durumlarda:

```typescript
// compare() negatif dönerse a, b'den önce gelir
assert(compare(a, b) < 0);
```

Bu tür yorumların yanlış olma riski yüksektir; dikkatli yaz.

#### 5. Sonuçlar hakkında uyarı
```typescript
// Bu test gerçek bir S3 bucket'ına 10 GB yazar ve yaklaşık 30 dk
// sürer. CI'da kapalı; release öncesi elle çalıştırılır.
test.skip('large multipart upload', async () => { /* ... */ });
```

Bazı durumlarda uyarı, kodun kendisinden daha kalıcı bir bilgi taşır: "Bu sınıf thread-safe değil", "Bu fonksiyon her çağrıda dış API'ye istek atar (rate limit!)".

#### 6. TODO yorumları
Yapılması gereken ama şu an yapılamayan işler için. Bir iş takip numarası ile bağla, yoksa TODO'lar birikip kimsenin okumadığı bir gürültüye dönüşür.

```typescript
// TODO(JB-1234): rate limiting eklenecek; şimdilik gateway'de sınırlı
```

#### 7. Vurgulama (amplification)
Önemsiz görünen ama kritik olan bir satırı vurgular:

```typescript
// trim() şart: baştaki boşluk, satırı liste elemanı olarak
// algılatıyor ve ayrıştırma tamamen bozuluyor.
const line = raw.trim();
```

#### 8. Public API dokümantasyonu
Başkalarının kullanacağı bir kütüphanenin public API'si için JSDoc/TSDoc yorumları değerlidir. Ama burada da yanlış bilgi verme riski vardır; parametre isimlerini tekrarlayan otomatik üretilmiş doküman yorumları işe yaramaz.

```typescript
/**
 * Verilen tutarı kuruş hassasiyetinde yuvarlar.
 * Banker's rounding kullanır (0.5 en yakın çift sayıya gider),
 * çünkü muhasebe raporlarında toplam sapmayı en aza indirir.
 */
export function roundMoney(amount: number): number { /* ... */ }
```

### Kötü Yorumlar ❌

#### 1. Mırıldanan yorumlar
Yazarın sadece kendisi için anlamlı olan notlar.

```typescript
try {
  config = loadProperties();
} catch {
  // Dosya yoksa varsayılanlar yüklendi
}
```

Hangi varsayılanlar? Kim, nerede yükledi? Okuyucu bunu bulmak için başka dosyalara bakmak zorunda. Daha kötüsü, bu kod hatayı sessizce yutuyor: dosya bulunamaması dışındaki hatalar (izin hatası, bozuk JSON) da yutuluyor.

#### 2. Gereksiz (redundant) yorumlar
Kodu tekrarlayan, hiçbir bilgi katmayan yorumlar:

```typescript
// i'yi 1 artır
i++;

// Kullanıcının adını döndürür
getUserName(): string {
  return this.userName;
}
```

Bu yorumlar gürültüdür. Gürültü görmezden gelinmeyi öğretir ve gerçekten önemli olan yorum da bu gürültünün içinde kaybolur.

#### 3. Zorunlu (mandated) yorumlar
"Her fonksiyonun JSDoc'u olmalı" kuralı, işe yaramayan ve zamanla yanlışlaşan yorumlar doğurur.

#### 4. Günlük (journal) yorumları
Dosyanın başında tutulan değişiklik listesi. Bunun için version control var.

```typescript
// ❌ Bunun için git log var
// 12.01.2024 - login fonksiyonu eklendi
// 15.01.2024 - null kontrolü düzeltildi
```

#### 5. Pozisyon işaretleri ve kapanış parantezi yorumları
```typescript
// ❌ Bu yorumlara ihtiyaç duyuyorsan fonksiyon çok uzundur
      } // while sonu
    } // for sonu
  } // if sonu
```

#### 6. Yorum satırına alınmış kod 👻
En kalıcı kötülüklerden biridir. Gören herkes "önemli olabilir" diye düşünüp silmeye çekinir, ve kod yıllarca orada kalır.

```typescript
function calculatePrice(item: Item): number {
  const price = item.basePrice;
  // const discount = getDiscount(item);
  // if (item.isPremium) price *= 0.9;
  return price + calculateTax(price);
}
```

Version control kodu hatırlar. **Sil.**

#### 7. Yerel olmayan (nonlocal) bilgi ve fazla bilgi
Yorum, yanındaki kodu anlatmalı. Bir fonksiyonun yorumunda sistemin başka bir yerindeki varsayılan port numarasını anlatırsan, o port değiştiğinde yorum yalan söyler. Benzer şekilde, bir RFC'nin tarihçesini yoruma koymak yerine linkini ver.

### Yorum Yazmalı mıyım? 🌳

```mermaid
flowchart TD
    A["Yorum yazmayı düşünüyorum"] --> B{"Daha iyi bir isim, açıklayıcı<br/>bir değişken veya fonksiyonla<br/>anlatabilir miyim?"}
    B -->|"Evet"| C["Kodu düzelt,<br/>yorum yazma"]
    B -->|"Hayır"| D{"Kodun 'neden'ini mi<br/>anlatıyor? (iş kuralı, performans<br/>kararı, bilinen tuzak)"}
    D -->|"Evet"| E["✅ Yaz"]
    D -->|"Hayır"| F{"Uyarı, lisans, TODO veya<br/>public API dokümanı mı?"}
    F -->|"Evet"| E
    F -->|"Hayır"| G{"Kodun 'ne' yaptığını<br/>mı tekrarlıyor?"}
    G -->|"Evet"| H["❌ Yazma"]
    G -->|"Hayır"| I["Okuyucunun kodu okuyarak<br/>çıkaramayacağı bir şey mi?<br/>Öyleyse yaz, değilse yazma"]
```

> **Dengeli bakış — Yorumlar:** Martin ile Ousterhout arasındaki tartışmanın en net ayrıldığı nokta yorumlardır.
>
> - Ousterhout'a göre kod, tasarımcının aklındaki bilginin sadece bir kısmını taşıyabilir. Bir modülün **arayüz yorumu** (ne yapar, ne garanti eder, hangi durumda hata verir, neden böyle tasarlandı) kodda ifade edilemez ve bu yorumlar olmadan soyutlama sızdırır: kullanıcı, implementasyonu okumak zorunda kalır. Ousterhout, yorumu kodla birlikte **önce** yazmayı bile önerir (*comments-first*).
> - Martin, kod ile yorumun zamanla birbirinden koptuğunu, bu yüzden yorumların yalan söylemeye başladığını ve önce kodu daha anlaşılır yapmaya çalışmak gerektiğini savunur.
>
> İkisi de bir şeyi doğru görür. Yaygın orta yol: **"ne" yorumlarını isimle gider, "neden" ve "sözleşme" (contract) yorumlarını yaz, ve review'da yorumun hâlâ doğru olup olmadığını da kontrol et.**

### 🧠 Akılda Kalası Özet

> Kodun **ne** yaptığını kod anlatmalı; yorum **neden** yapıldığını ve kodun anlatamadığı sözleşmeyi anlatmalı.
> Yanlış yorum, yorumsuzluktan kötüdür. Yorumlanmış kodu sil, günlük tutma, bariz olanı tekrar etme.

---

## 5. 📏 Formatlama

### Gazete Benzetmesi 📰

Bir gazete haberini düşün:
1. **Başlık:** Ne hakkında olduğunu söyler.
2. **İlk paragraf:** Özeti verir.
3. **Devamı:** İlgilenirsen detaylara iner.

Martin kaynak dosyasının da böyle olmasını ister: üstte yüksek seviyeli kavramlar ve algoritmalar, aşağı indikçe daha düşük seviyeli detaylar.

```mermaid
flowchart TD
    A["Dosya adı = başlık<br/>(order-service.ts)"] --> B["Export edilen ana fonksiyon /<br/>sınıf: dosyanın özeti"]
    B --> C["Ana fonksiyonun çağırdığı<br/>yardımcılar, çağrılma sırasıyla"]
    C --> D["En düşük seviye detaylar<br/>(format, parse, hesap)"]
```

Formatlama "estetik" değil, **iletişim** meselesidir. Bugün yazdığın kodun işlevi değişecek; ama okunabilirlik standardın, sonradan gelecek her değişikliğin kalitesini etkiler.

### Dikey Formatlama 📐

#### Dosya boyutu
Martin, kitabı yazarken JUnit, FitNesse, Tomcat gibi Java projelerindeki dosya uzunluklarına bakmış. FitNesse gibi büyük bir sistemin çoğunlukla **200 satır civarı**, en fazla 500 satırlık dosyalarla yazılabildiğini gösterir. Bu bir kural değil, "büyük sistemleri küçük dosyalarla kurmak mümkün" gözlemidir. Küçük dosyalar genellikle daha kolay anlaşılır.

#### Kavramlar arasında dikey boşluk (vertical openness)
Her boş satır, "burada yeni bir düşünce başlıyor" demektir.

```typescript
// ❌ KÖTÜ: import, kurulum ve route'lar birbirine yapışık
import { Router } from 'express';
import { UserService } from './user-service.js';
import { validate } from './validate.js';
const router = Router();
router.get('/', async (_req, res) => {
  res.json(await UserService.list());
});
export default router;

// ✅ İYİ: mantıksal gruplar boş satırla ayrılmış
import { Router } from 'express';

import { UserService } from './user-service.js';
import { validate } from './validate.js';

const router = Router();

router.get('/', async (_req, res) => {
  res.json(await UserService.list());
});

export default router;
```

#### Dikey yoğunluk (vertical density)
Birbiriyle yakından ilişkili satırlar **yan yana** durmalı. Araya giren gereksiz yorumlar bu ilişkiyi koparır.

```typescript
// ❌ KÖTÜ: ilişkili iki satır yorum yığınıyla ayrılmış
const name = user.name;

// İsim büyük harfe çevrilir
// çünkü arama indeksinde böyle saklanır

const searchKey = name.toLocaleUpperCase('tr-TR');

// ✅ İYİ
const name = user.name;
// Arama indeksi büyük harf saklıyor; Türkçe i/İ için locale şart.
const searchKey = name.toLocaleUpperCase('tr-TR');
```

#### Dikey mesafe (vertical distance)
- **Değişkenleri kullanıldıkları yere en yakın** yerde tanımla.
- Sınıfın alanları (instance variables) tek bir yerde, genellikle sınıfın başında olsun.
- **Bağımlı fonksiyonlar** yakın olsun: bir fonksiyon diğerini çağırıyorsa dikeyde yakın dursun, mümkünse çağıran üstte.
- **Kavramsal yakınlık:** Aynı işi farklı varyasyonlarla yapan fonksiyonlar (`assertTrue`, `assertFalse`) birbirini çağırmasa bile yan yana durmalı.

#### Dikey sıralama: çağıran üstte, çağrılan altta

```typescript
// ✅ Yukarıdan aşağı bir hikaye gibi okunuyor
export function processOrder(order: Order): Receipt {
  validateOrder(order);
  const total = calculateTotal(order);
  return buildReceipt(order, total);
}

function validateOrder(order: Order): void {
  if (order.items.length === 0) {
    throw new ValidationError('empty order');
  }
}

function calculateTotal(order: Order): number {
  return order.items.reduce(
    (sum, item) => sum + item.unitPrice * item.quantity,
    0,
  );
}

function buildReceipt(order: Order, total: number): Receipt {
  return { orderId: order.id, total };
}
```

> **Not:** Bu sıralama dillere göre değişebilir. TypeScript'te `function` bildirimleri hoist edildiği için çağıran üstte olabilir. Ama `const helper = () => ...` şeklinde tanımlanan fonksiyonlar hoist edilmez; modül yüklenirken üst seviyede çalışan kod onları tanımlanmadan önce çağırırsa hata alırsın. C gibi dillerde ise önce tanım gelir. Ekibin seçtiği sırayı tutarlı uygula.

### Yatay Formatlama ↔️

#### Satır uzunluğu
Martin'in incelediği projelerde satırların büyük çoğunluğu 80 karakterin altındaydı. Kendi sınırını **120 karakter** olarak verir. Bugün ekranlar geniş olsa da kısa satırlar hâlâ değerlidir: yan yana diff, code review, telefon ekranında okuma.

#### Yatay boşluk
Boşluk, operatörlerin önceliğini ve ilişkiyi göstermek için kullanılabilir:

```typescript
// ❌ Her şey yapışık
const r=a*b+c/d;

// ✅ Operatörler etrafında boşluk
const r = a * b + c / d;
```

Kitapta, çarpma ve bölmenin etrafında boşluk bırakmayıp toplama ve çıkarmanın etrafında bırakarak öncelik göstermek gibi bir öneri de vardır (`b*b - 4*a*c`). Ancak otomatik formatlayıcılar bunu korumaz, o yüzden pratikte formatlayıcıya bırakmak daha mantıklıdır.

#### Yatay hizalama yapma
Değişken isimlerini veya atamaları sütun halinde hizalamak (`name     = ...`), göze yanlış şeyi vurgular ve bir isim değiştiğinde tüm bloğu yeniden hizalamayı gerektirir. Diff'leri de gereksiz büyütür.

#### Girinti (indentation)
Girinti, kapsamın (scope) hiyerarşisini görselleştirir. Kısa `if`'leri ve fonksiyonları tek satıra sıkıştırmak bu hiyerarşiyi gizler. Martin, kısa olsa bile girintiyi bozmamayı önerir.

### Takım Kuralları 🤝

Kitabın bu bölümdeki en önemli mesajı: **Takımdaki herkes aynı formatı kullanmalı.** Bireysel tercihler, takımın kuralının önüne geçmemeli. İyi bir yazılım sistemi, tek tek parçaları farklı insanlar tarafından yazılmış gibi değil, **tutarlı bir belge** gibi okunmalı.

Bugün bu tartışmayı büyük ölçüde araçlar çözüyor:

- **Prettier** (veya Biome, dprint) ile formatlamayı tamamen otomatikleştir; formatlama artık bir tartışma konusu olmaz.
- **ESLint** (typescript-eslint ile) ile format dışı kuralları (kullanılmayan değişken, `any` kullanımı, floating promise) yakala.
- `.editorconfig` ile editörler arası temel ayarları (girinti, satır sonu) eşitle.
- Format kontrolünü **CI'da** zorunlu kıl; böylece review'larda boşluk tartışması yapılmaz.

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 80
}
```

### 🧠 Akılda Kalası Özet

> Formatlama bir iletişim aracıdır. Dosya bir gazete gibi okunmalı: üstte özet, aşağıda detay.
> İlişkili satırlar yakın, ilişkisiz kavramlar boş satırla ayrı olmalı.
> Formatlama kararlarını tartışmak yerine bir araca ve CI'a devret.

---

## 6. 🧱 Nesneler ve Veri Yapıları

### Veri Yapısı mı, Nesne mi? 🌍

Kitap, iki farklı yapı arasında net bir ayrım yapar:

- **Veri yapısı (data structure):** Verisini açıkça gösterir, anlamlı bir davranışı yoktur.
- **Nesne (object):** Verisini soyutlamaların arkasına gizler, o veri üzerinde çalışan **davranışlar** sunar.

```typescript
// Veri yapısı: alanlar açık, davranış dışarıda
type Rect = { width: number; height: number };
const area = (r: Rect): number => r.width * r.height;

// Nesne: veri gizli, davranış içeride
class Rectangle {
  readonly #width: number;
  readonly #height: number;

  constructor(width: number, height: number) {
    this.#width = width;
    this.#height = height;
  }

  area(): number {
    return this.#width * this.#height;
  }
}
```

Martin'in önemli bir uyarısı: her alana bir getter ve setter eklemek, veriyi **gizlemek** değildir. `getX()`, `setX()` olan bir sınıf, alanları public olan bir sınıftan çok da farklı değildir. Gerçek soyutlama, verinin **özünü** ifade eden bir arayüz sunar. Örneğin bir aracın yakıt durumunu sorarken `getFuelTankCapacityInGallons()` ve `getGallonsOfGasoline()` yerine `getPercentFuelRemaining()` sunmak, implementasyonu gerçekten gizler.

### Veri/Nesne Anti-Simetrisi ⚖️

Kitabın bu bölümdeki en önemli fikri şudur:

| | Yeni **işlem** eklemek | Yeni **tür** eklemek |
|---|---|---|
| **Prosedürel kod (veri yapıları + fonksiyonlar)** | ✅ Kolay: yeni bir fonksiyon yaz, veri yapıları değişmez | ❌ Zor: her fonksiyona yeni bir durum eklemek gerekir |
| **Nesne yönelimli kod (polimorfik nesneler)** | ❌ Zor: her sınıfa yeni metot eklemek gerekir | ✅ Kolay: yeni bir sınıf yaz, diğerleri değişmez |

```typescript
// PROSEDÜREL: yeni işlem (perimeter) eklemek kolay, yeni şekil zor
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.radius ** 2;
    case 'square': return s.side ** 2;
  }
}
```

```typescript
// NESNE YÖNELİMLİ: yeni şekil eklemek kolay, yeni işlem zor
interface Shape {
  area(): number;
}

class Circle implements Shape {
  constructor(private readonly radius: number) {}
  area(): number { return Math.PI * this.radius ** 2; }
}

class Square implements Shape {
  constructor(private readonly side: number) {}
  area(): number { return this.side ** 2; }
}
// perimeter() eklemek = her sınıfa dokunmak
```

```mermaid
flowchart LR
    subgraph P["Prosedürel"]
        direction TB
        P1["Shape verisi<br/>(union type)"]
        P2["area()"]
        P3["perimeter()"]
        P4["+ yeni işlem: kolay"]
        P5["+ yeni tür: her<br/>fonksiyonu değiştir"]
        P1 --- P2
        P1 --- P3
    end
    subgraph O["Nesne yönelimli"]
        direction TB
        O1["Circle<br/>area()"]
        O2["Square<br/>area()"]
        O3["+ yeni tür: kolay"]
        O4["+ yeni işlem: her<br/>sınıfı değiştir"]
    end
```

Programlama dili teorisinde bu ikilem **"expression problem"** olarak bilinir (terimi Philip Wadler 1998'de kullanmıştır). Hiçbir yaklaşım her iki eksende birden kolay değildir. Bu yüzden Martin'in vardığı sonuç önemlidir: **"Her şey nesne olmalı" bir efsanedir.** Bazen düz veri yapıları ve onlar üzerinde çalışan fonksiyonlar daha doğru seçimdir.

> **TypeScript için ek not:** Yukarıdaki prosedürel örnekte, `switch`'in sonunda `const _exhaustive: never = s;` gibi bir kontrol eklersen, yeni bir şekil türü eklendiğinde derleyici ele alınmayan **her** fonksiyonu sana gösterir. Bu, prosedürel yaklaşımın "yeni tür eklemek zor" dezavantajını büyük ölçüde azaltır, çünkü unutma riskini ortadan kaldırır.

### Law of Demeter (Demeter Yasası) 🚪

Kısaca: **bir modül, kullandığı nesnelerin iç yapısını bilmemeli.** Daha resmi haliyle, bir `C` sınıfının `f` metodu sadece şunların metotlarını çağırmalı:

- `C`'nin kendisi,
- `f`'in içinde oluşturulan nesneler,
- `f`'e argüman olarak geçilen nesneler,
- `C`'nin alanlarında tutulan nesneler.

Bu metotların **döndürdüğü** nesnelerin metotlarını çağırmak, "yabancılarla konuşmak" olur.

```typescript
// ❌ "Train wreck": zincirleme çağrılar, iç yapıyı bilmek gerekiyor
const outFile = ctxt.getOptions().getScratchDir().getAbsolutePath();
```

Bu satır, `ctxt`'nin içinde `options`, onun içinde `scratchDir` olduğunu bilmek zorunda. Yapı değişirse bu satır da değişir.

Dikkat: zinciri ara değişkenlere bölmek **sorunu çözmez**, sadece görüntüyü değiştirir:

```typescript
// Hâlâ aynı bilgiye bağımlı: sadece satırlara bölünmüş
const opts = ctxt.getOptions();
const scratchDir = opts.getScratchDir();
const outFile = scratchDir.getAbsolutePath();
```

Kitaptaki asıl çözüm, şu soruyu sormaktır: **"Bu yolu ne yapmak için istiyordum?"** Kitaptaki örnekte cevap "geçici bir dosya oluşturmak" idi. O zaman bu işi, bilgiye sahip olan nesneye yaptır (*Tell, Don't Ask*):

```typescript
// ✅ Ne istediğini söyle, iç yapıyı sorma
const out = ctxt.createScratchFileStream(classFileName);
```

```mermaid
flowchart LR
    subgraph BAD["❌ Yabancılarla konuşmak"]
        A1["Senin kodun"] --> B1["ctxt"]
        A1 --> C1["options"]
        A1 --> D1["scratchDir"]
        B1 --- C1 --- D1
    end
    subgraph GOOD["✅ Sadece yakın arkadaşla"]
        A2["Senin kodun"] --> B2["ctxt.createScratchFileStream()"]
        B2 --> C2["options"]
        C2 --> D2["scratchDir"]
    end
```

**Önemli ayrım:** Demeter yasası **nesneler** için geçerlidir. Eğer `ctxt`, `options` ve `scratchDir` davranışı olmayan düz **veri yapılarıysa**, onların iç yapısını göstermesi zaten doğaldır ve `ctxt.options.scratchDir.absolutePath` gibi bir erişim ihlal sayılmaz. Bir API yanıtından gelen JSON'u okumak da bu kapsamdadır.

### Hibritler: İki Dünyanın Kötüsü ⚠️

Yarısı nesne, yarısı veri yapısı olan sınıflar (önemli işler yapan metotları **ve** public alanları ya da her alan için getter/setter'ı olan) hem yeni işlem eklemeyi hem yeni tür eklemeyi zorlaştırır. Bu genellikle tasarımcının "bu bir davranış nesnesi mi, veri taşıyıcı mı" kararını vermediğinin işaretidir.

### DTO — Data Transfer Object 📦

Sadece veri taşıyan, davranışı olmayan yapılar. Veritabanı satırlarını, API isteklerini ve yanıtlarını temsil ederken kullanılır. TypeScript'te genellikle bir sınıf yerine bir `type` veya `interface` yeterlidir:

```typescript
// DTO: sadece şekil, davranış yok
type UserResponse = {
  id: string;
  name: string;
  email: string;
};

// Formatter: iç modelden dışarıya giden alanları SEÇER.
// Böylece passwordHash gibi alanlar yanlışlıkla sızmaz.
function toUserResponse(user: UserRecord): UserResponse {
  return { id: user.id, name: user.name, email: user.email };
}
```

### Active Record ⚠️

Active Record, bir veritabanı satırını temsil eden ve üzerinde `save()`, `find()` gibi metotlar bulunan yapılardır (Rails ActiveRecord, Sequelize modelleri gibi):

```typescript
const user = await User.findByPk(123);
user.name = 'Ali';
await user.save();
```

Martin'in uyarısı: Active Record'u bir **veri yapısı** olarak gör ve iş kurallarını içine koyma. İş kuralları ayrı nesnelerde (servis, domain modeli) dursun. Aksi takdirde, veritabanı şeması ile iş mantığı birbirine yapışır ve bir hibrit oluşur.

### 🧠 Akılda Kalası Özet

> Nesneler verilerini gizleyip davranış sunar; veri yapıları verilerini açar, davranış sunmaz. Biri yeni tür eklemeyi, diğeri yeni işlem eklemeyi kolaylaştırır.
> "Her şey nesne olmalı" dogmasına kapılma; sistemde **neyin daha sık değiştiğine** göre seç.
> Demeter yasası nesneler için geçerlidir: zinciri bölmek değil, işi bilgiye sahip olana **yaptırmak** çözümdür.

---

## 7. 🚨 Hata Yönetimi (Error Handling)

> Bu bölüm kitapta Michael Feathers tarafından yazılmıştır.

### Hikaye: Uçak Kokpiti ✈️

Uçuş sırasında bir motor arızalandığında iyi bir pilot panik yapmaz. Yıllarca prova edilmiş bir kontrol listesi vardır: arızayı tanımla, motoru izole et, kuleyi bilgilendir, en yakın havalimanına yönel. Hata **beklenen** bir şeydir ve onun için bir plan vardır.

Feathers bölümün başında şunu vurgular: hata yönetimi önemlidir, ama **kodun asıl mantığını gölgeliyorsa** yanlış yapılıyordur.

### Kural 1: Hata Kodu Yerine Exception Kullan

```typescript
// ❌ KÖTÜ: hata kodları, çağıranı iç içe if'lere zorluyor
function deleteUser(id: string): number {
  const user = findUser(id);
  if (!user) return -2;              // bulunamadı
  if (!db.delete(user)) return -1;   // silinemedi
  return 0;                          // başarılı
}

const code = deleteUser('42');
if (code === 0) { /* ... */ }
else if (code === -1) { /* ... */ }
else if (code === -2) { /* ... */ }
// -1 ve -2 neydi? Çağıran kontrol etmeyi unutursa ne olur?
```

```typescript
// ✅ İYİ: normal akış ile hata akışı ayrı
async function deleteUser(id: string): Promise<void> {
  const user = await userRepo.findById(id);
  if (!user) throw new NotFoundError('user', id);
  await userRepo.delete(user.id);
}
```

Hata kodlarının en büyük sorunu, **kontrol edilmeyi unutulabilmesidir.** Exception ise yakalanmadıkça yukarı çıkar ve görmezden gelinemez.

> **Dengeli bakış — Result türleri:** Feathers'ın bölümü 2008'de Java bağlamında yazıldı. O günden beri Rust (`Result<T, E>`), Go (`value, err`), Swift ve fonksiyonel diller, hatayı **dönüş değerinin bir parçası** yapan bir yaklaşımı yaygınlaştırdı. Bu, eski "-1 döndür" yaklaşımından farklıdır: tip sistemi, çağıranı hatayı ele almaya **zorlar**. TypeScript'te iki yaklaşım birlikte kullanılabilir: **beklenen iş sonuçları** (ör. "kupon geçersiz") için bir discriminated union döndürmek, **beklenmeyen/altyapısal hatalar** (ör. veritabanı bağlantısı koptu) için exception fırlatmak.
>
> ```typescript
> type ApplyCouponResult =
>   | { ok: true; discount: number }
>   | { ok: false; reason: 'expired' | 'not_found' | 'min_total' };
> ```

### Kural 2: Önce Try/Catch/Finally'yi Yaz

Feathers'ın ilginç bir önerisi: exception fırlatabilecek bir kod yazarken, işe `try/catch/finally` bloğunu yazarak başla. `try` bloğu bir **transaction** gibidir: içinde ne olursa olsun, `catch` programı tutarlı bir durumda bırakmalıdır. Bu yaklaşım, kodu "ne ters gidebilir, o zaman sistem hangi durumda kalır?" sorusunu baştan düşünerek yazmanı sağlar. TDD ile de iyi çalışır: önce exception bekleyen bir test yaz, sonra kodu yaz.

### Kural 3: İş Mantığını Hata Yönetiminden Ayır

```typescript
// ❌ KÖTÜ: iş akışı, log ve response formatı iç içe
app.post('/orders/:id/pay', async (req, res) => {
  try {
    const order = await db.orders.findOne({ id: req.params.id });
    if (!order) return res.status(404).json({ msg: 'yok' });
    await payments.charge(order.userId, order.total);
    res.json({ ok: true });
  } catch (err) {
    console.error(err);
    // stack trace istemciye sızıyor!
    res.status(500).json({ error: String(err), stack: err.stack });
  }
});
```

Bu kodda üç sorun var: iş mantığı ile hata yönetimi karışık, her route kendi hata formatını uyduruyor (`msg`, `error`), ve iç detaylar (stack trace) istemciye sızıyor. Stack trace, saldırgana dosya yollarını, kütüphane sürümlerini ve kodun yapısını gösterir.

Çözüm: hataları **tipli** fırlat ve **tek bir yerde** standart bir şekle çevir.

```typescript
// errors.ts: tek hata hiyerarşisi
export class AppError extends Error {
  constructor(
    readonly code: string,
    readonly status: number,
    message: string,
    options?: { cause?: unknown },
  ) {
    super(message, options);
    this.name = new.target.name;
  }
}

export class NotFoundError extends AppError {
  constructor(entity: string, id: string) {
    super('NOT_FOUND', 404, `${entity} not found: ${id}`);
  }
}

export class ValidationError extends AppError {
  constructor(field: string) {
    super('VALIDATION_FAILED', 400, `invalid field: ${field}`);
  }
}
```

```typescript
// error-handler.ts: hatayı İSTEMCİ için standart şekle çeviren
// tek yer. İç detaylar sadece log'a gider.
import type { ErrorRequestHandler } from 'express';

type ErrorBody = {
  error: { code: string; message: string; requestId: string };
};

export const errorHandler: ErrorRequestHandler = (
  err, req, res, _next,
) => {
  const requestId = String(req.headers['x-request-id'] ?? '');
  if (err instanceof AppError) {
    const body: ErrorBody = {
      error: { code: err.code, message: err.message, requestId },
    };
    res.status(err.status).json(body);
    return;
  }
  // Beklenmeyen hata: ayrıntı log'a, istemciye genel mesaj.
  logger.error({ err, requestId }, 'unhandled error');
  const body: ErrorBody = {
    error: { code: 'INTERNAL', message: 'Internal error', requestId },
  };
  res.status(500).json(body);
};
```

```typescript
// Route artık sadece iş akışını anlatıyor.
// Express 5, async handler'dan fırlayan hatayı errorHandler'a iletir.
app.post('/orders/:id/pay', async (req, res) => {
  const receipt = await orderService.pay(req.params.id);
  res.json(formatReceipt(receipt));
});
```

```mermaid
sequenceDiagram
    participant C as İstemci
    participant R as Route / Controller
    participant S as Service
    participant D as Repository
    participant E as errorHandler
    participant L as Logger
    C->>R: POST /orders/42/pay
    R->>S: pay("42")
    S->>D: findById("42")
    D-->>S: null
    S--xR: throw NotFoundError
    R--xE: hata yukarı çıkar
    E->>L: (beklenmeyen hatalarda) detay + stack
    E-->>C: 404 + standart hata gövdesi (code NOT_FOUND)
    Note over C,E: İstemci her zaman aynı şekli görür,<br/>stack trace asla görmez
```

### Kural 4: Exception'a Bağlam Ekle

Bir hata mesajı, hatanın **nerede ve neden** oluştuğunu anlatmalı: hangi işlem başarısız oldu, hangi girdilerle, alttaki sebep neydi. ES2022'den beri `Error` sınıfının `cause` seçeneği, alttaki hatayı kaybetmeden yeni bir bağlam eklemeyi sağlar:

```typescript
async function chargeCustomer(
  userId: string,
  amountKurus: number,
): Promise<void> {
  try {
    await paymentGateway.charge({ userId, amountKurus });
  } catch (err) {
    // Bağlam eklenir, orijinal hata kaybolmaz (cause).
    throw new AppError(
      'PAYMENT_FAILED',
      502,
      `charge failed for user ${userId}`,
      { cause: err },
    );
  }
}
```

**İki ayrı kitle olduğunu unutma:**

| Kitle | Ne görmeli? | Ne görmemeli? |
|---|---|---|
| **Log (geliştirici, on-call)** | İşlem adı, ilgili ID'ler, `cause` zinciri, stack trace, request ID | Parola, token, kart numarası gibi gizli veya kişisel veri (PII) |
| **İstemci (kullanıcı, API tüketicisi)** | Kararlı bir hata kodu, anlaşılır bir mesaj, destek için request ID | Stack trace, SQL, iç servis isimleri, bankanın ham yanıtı |

### Kural 5: Exception Sınıflarını Çağıranın İhtiyacına Göre Tanımla

Exception'ları nereden geldiklerine veya türlerine göre değil, **çağıranın onları nasıl ele alacağına** göre sınıflandır. Kitaptaki örnekte, üçüncü parti bir port kütüphanesi üç farklı exception fırlatır ve çağıran üçünü de aynı şekilde ele alır. Çözüm, kütüphaneyi saran bir **wrapper** yazıp bu exception'ları tek bir türe çevirmektir:

```typescript
// Üçüncü parti SDK'nın hatalarını, bizim sistemimizin
// anladığı tek bir türe çeviren sınır (boundary).
class SmsSender {
  constructor(private readonly sdk: VendorSmsClient) {}

  async send(phone: string, text: string): Promise<void> {
    try {
      await this.sdk.sendMessage({ to: phone, body: text });
    } catch (err) {
      throw new NotificationError(classify(err), { cause: err });
    }
  }
}

// Çağıranın tek bilmesi gereken: tekrar denenebilir mi?
function classify(err: unknown): 'retryable' | 'permanent' {
  if (err instanceof VendorRateLimitError) return 'retryable';
  if (err instanceof VendorTimeoutError) return 'retryable';
  return 'permanent';
}
```

Bu wrapper'ın ek faydaları: kütüphaneyi değiştirmek kolaylaşır, testte sahte (fake) bir implementasyon kullanılabilir ve hata sınıflandırması (tekrar denenebilir mi, kalıcı mı) tek yerde yapılır.

### Kural 6: Normal Akışı Tanımla (Special Case Pattern)

Bazen exception, normal iş akışını bozar. Kitaptaki örnek: çalışanın yemek masrafı varsa onu toplama ekle, yoksa günlük harcırahı (per diem) ekle. Bunu `try/catch` ile yazmak, iş kuralını bir hata gibi gösterir.

```typescript
// ❌ "Masraf yok" durumu exception ile ele alınıyor
let total = 0;
try {
  total += expenseRepo.getMeals(employeeId).total;
} catch (e) {
  if (e instanceof MealExpensesNotFound) total += perDiem();
  else throw e;
}
```

Martin Fowler'ın **Special Case** deseni: "yok" durumunu temsil eden ve beklenen davranışı sunan bir nesne döndür.

```typescript
// ✅ "Masraf yok" durumu da bir nesne: çağıran fark etmiyor
interface MealExpenses {
  total(): number;
}

class PerDiemMealExpenses implements MealExpenses {
  total(): number {
    return PER_DIEM_AMOUNT;
  }
}

async function getMealExpenses(id: string): Promise<MealExpenses> {
  const found = await expenseRepo.findMeals(id);
  return found ?? new PerDiemMealExpenses();
}

total += (await getMealExpenses(employeeId)).total();
```

### Kural 7: Null Döndürme 🚫

Feathers'a göre `null` döndürmek, çağırana iş yükler ve **tek bir unutulan kontrol** sistemi çökertebilir.

```typescript
// ❌ Her çağıran kontrol etmek zorunda
function getEmployees(): Employee[] | null { /* ... */ }

const employees = getEmployees();
if (employees !== null) {
  for (const e of employees) totalPay += e.pay;
}

// ✅ Boş koleksiyon döndür: çağıranın özel bir şey yapmasına gerek yok
function getEmployees(): Employee[] {
  return []; // hiç çalışan yoksa
}

for (const e of getEmployees()) totalPay += e.pay;
```

Seçenekler ve ne zaman hangisi:

```mermaid
flowchart TD
    A["Fonksiyon bazen<br/>sonuç bulamıyor"] --> B{"Dönüş bir koleksiyon mu?"}
    B -->|"Evet"| C["Boş dizi / Map döndür"]
    B -->|"Hayır"| D{"Bulunamaması çağıran için<br/>beklenen bir durum mu?"}
    D -->|"Hayır, bir hata"| E["Tipli exception fırlat<br/>(NotFoundError)"]
    D -->|"Evet"| F{"'Yok' durumunun mantıklı<br/>bir varsayılan davranışı var mı?"}
    F -->|"Evet"| G["Special Case nesnesi döndür"]
    F -->|"Hayır"| H["T | undefined döndür<br/>(strictNullChecks ile<br/>derleyici kontrolü zorlar)"]
```

> **Dengeli bakış — TypeScript'te null:** Kitap, null'un tip sisteminde görünmediği Java için yazıldı; orada her referans null olabilir ve bunu unutmak `NullPointerException` ile sonuçlanır. TypeScript'te `strictNullChecks` açıkken `User | undefined` dönen bir fonksiyonun sonucunu kontrol etmeden kullanmak **derleme hatası** verir. Yani "null döndürme" kuralının en önemli gerekçesi (unutulan kontrol) büyük ölçüde ortadan kalkar. Bu durumda `findById(): Promise<User | undefined>` döndürmek, her "bulunamadı" durumu için exception fırlatmaktan çoğu zaman daha dürüst bir API'dir. Kural yine de geçerli olduğu yerler: **koleksiyonlar** (her zaman boş dizi) ve tipsiz/`any` ile dolu kod.

### Kural 8: Null Geçme 🚫

Bir fonksiyona `null` geçmek, döndürmekten daha da kötüdür; çünkü çoğu fonksiyon null beklemez. Kitap, çoğu dilde çağıranın yanlışlıkla null geçmesini engellemenin iyi bir yolu olmadığını, en mantıklı yaklaşımın **varsayılan olarak null geçmeyi yasaklamak** olduğunu söyler.

TypeScript'te bu, tip sistemiyle yapılır: parametre tipinde `null` yoksa, strict modda derleyici null geçmeye izin vermez. Dış dünyadan (HTTP body, kuyruk mesajı) gelen veri için ise sınırda (boundary) doğrulama yap; içeride tekrar tekrar null kontrolü yapma.

```typescript
// Sınırda bir kez doğrula; içeride tipler garanti ediyor.
function parsePoint(input: unknown): Point {
  if (
    typeof input !== 'object' || input === null ||
    typeof (input as Point).x !== 'number' ||
    typeof (input as Point).y !== 'number'
  ) {
    throw new ValidationError('point');
  }
  return input as Point;
}

// İç fonksiyon null kontrolü yapmıyor; tipi buna izin vermiyor.
function distance(a: Point, b: Point): number {
  return Math.hypot(b.x - a.x, b.y - a.y);
}
```

### 🧠 Akılda Kalası Özet

> Hata yönetimi iş mantığını gölgelememeli: hataları **tipli** fırlat, **tek bir yerde** standart bir şekle çevir.
> Exception'a bağlam ekle (`cause` ile), ama iç detayları sadece log'a yaz; istemci asla stack trace görmemeli.
> Koleksiyon için boş dizi, "yok" durumunun anlamı varsa Special Case, gerçekten hata ise exception. TypeScript'te `strictNullChecks` açıkken `T | undefined` da meşru bir seçenek.

---

## 8. 🔲 Sınırlar (Boundaries)

> Bu bölüm kitapta James Grenning tarafından yazılmıştır.

### Hikaye: Gümrük Kapısı 🗺️

İki ülke arasındaki sınırda bir gümrük kapısı vardır. İçeride kendi kuralların geçerlidir; dışarıdan gelen her şey kapıda kontrol edilir ve içerinin kurallarına uygun hale getirilir.

Yazılımda da **kendi kodun** ile **kontrol etmediğin kod** (üçüncü parti kütüphaneler, harici API'ler, başka ekiplerin servisleri) arasında bir sınır vardır. Bu sınırı nerede ve nasıl çizdiğin, dış dünyadaki bir değişikliğin kodunun ne kadarını etkileyeceğini belirler.

### Gerilim: Sağlayıcı ve Kullanıcı

Kütüphane yazanlar, mümkün olduğunca çok kullanıcıya hitap etmek için **geniş ve genel** API'ler sunar. Kullanıcılar ise kendi ihtiyaçlarına **odaklanmış** bir arayüz ister. Kitaptaki örnek Java'nın `Map`'idir: `clear()` gibi, uygulamanın hiç istemediği güçlü metotlar sunar. Bir `Map<string, Sensor>`'ü sistem içinde serbestçe dolaştırırsan, herhangi bir yer onu temizleyebilir veya içine yanlış türde bir şey koyabilir.

```typescript
// ❌ Ham Map her yere dağılıyor: herkes clear() çağırabilir,
// iç yapı (Map) değişirse tüm kullanıcılar değişir.
function monitor(sensors: Map<string, Sensor>): void {
  /* ... */
}

// ✅ Sınır bir sınıfın içinde: sadece gereken işlemler açık
class Sensors {
  readonly #byId = new Map<string, Sensor>();

  register(sensor: Sensor): void {
    this.#byId.set(sensor.id, sensor);
  }

  get(id: string): Sensor | undefined {
    return this.#byId.get(id);
  }
}
```

Kitabın önerisi her `Map` kullanımını sarmak değildir. Öneri, `Map` gibi sınır arayüzlerini **sistemin her yerine yaymamak**, onları onu kullanan sınıfın veya küçük bir sınıf ailesinin içinde tutmaktır. Özellikle public API'lerden ham sınır tiplerini döndürmekten kaçın.

### Üçüncü Parti Koda Dağınık Bağımlılık

```typescript
// ❌ Her serviste doğrudan HTTP çağrısı; timeout yok,
// hata ayrımı yok, base URL her yerde tekrar ediyor.
const res = await fetch('https://api.example.com/users');
const users = await res.json();
```

Bu kod 50 dosyada tekrar ediyorsa: timeout eklemek, header eklemek, hata formatını değiştirmek veya kütüphaneyi değiştirmek 50 dosyaya dokunmak demektir.

### Çözüm: İnce Bir Adaptör (Wrapper) 🎁

```typescript
// http-client.ts: dış dünyaya giden TEK kapı.
// Timeout, hata çevirisi ve ortak header'lar burada.
export class HttpClient {
  constructor(
    private readonly baseUrl: string,
    private readonly timeoutMs = 3_000,
  ) {}

  async getJson<T>(path: string): Promise<T> {
    const res = await fetch(new URL(path, this.baseUrl), {
      // Her dış çağrının bir üst süresi olmalı; yoksa yavaş bir
      // bağımlılık tüm isteklerimizi asılı bırakır.
      signal: AbortSignal.timeout(this.timeoutMs),
      headers: { accept: 'application/json' },
    });
    if (!res.ok) {
      throw new UpstreamError(res.status, path);
    }
    return (await res.json()) as T;
  }
}
```

```typescript
// user-api.ts: domain diliyle konuşan istemci.
// Çağıranlar URL, HTTP veya JSON bilmiyor.
export class UserApi {
  constructor(private readonly http: HttpClient) {}

  findAll(): Promise<UserDto[]> {
    return this.http.getJson<UserDto[]>('/users');
  }
}
```

```mermaid
flowchart LR
    subgraph OURS["Bizim kodumuz (kurallarımız geçerli)"]
        S1["OrderService"]
        S2["UserService"]
        P["UserApi / PaymentPort<br/>(domain dili)"]
    end
    subgraph EDGE["Sınır (adaptör)"]
        H["HttpClient<br/>timeout · hata çevirisi · header"]
    end
    subgraph THEIRS["Dış dünya (kontrolümüzde değil)"]
        X["api.example.com"]
        V["Vendor SDK"]
    end
    S1 --> P
    S2 --> P
    P --> H
    H --> X
    H -.-> V
```

> **Dengeli bakış — Her şeyi sarmalı mıyım?** Hayır. Wrapper'ın bir maliyeti var: yeni bir katman, yeni bir isim, öğrenilmesi gereken bir API. Sarmayı en çok hak edenler: **sık değişen veya değiştirilmesi muhtemel** bağımlılıklar (ödeme sağlayıcı, SMS sağlayıcı), **ortak politika** gerektirenler (timeout, retry, hata çevirisi) ve **testte sahtesiyle değiştirmek** istediğin dış sistemler. `lodash`'ın `groupBy`'ını sarmak çoğu zaman gereksizdir. Ayrıca 2016'daki left-pad olayı bize sarmanın her şeyi çözmediğini de gösterdi (bkz. [15. bölüm](#gerçek-dünyadan-olaylar)).

### Learning Tests (Öğrenme Testleri) 📚

Yeni bir kütüphaneyi öğrenirken, nasıl çalıştığını anlamak için doğrudan production koduna gömmek yerine **küçük testler** yaz. Grenning bunlara *learning tests* der. Kitaptaki örnek log4j'dir; biz bir tarih kütüphanesiyle gösterelim:

```typescript
import dayjs from 'dayjs';
import { describe, expect, test } from 'vitest';

describe('dayjs learning tests', () => {
  test('month() 0 tabanlı: Mart = 2', () => {
    expect(dayjs('2024-03-15').month()).toBe(2);
  });

  test('add() yeni nesne döndürür, orijinali değiştirmez', () => {
    const d = dayjs('2024-03-15');
    d.add(7, 'day');
    expect(d.format('YYYY-MM-DD')).toBe('2024-03-15');
  });

  test('diff artık yılı hesaba katar', () => {
    const days = dayjs('2024-03-01').diff('2024-01-01', 'day');
    expect(days).toBe(60); // 31 (Ocak) + 29 (Şubat, artık yıl)
  });
});
```

Bu testler:
1. Kütüphaneyi **deneyerek** öğrenmeni sağlar (dokümanı okumaktan genellikle daha hızlı).
2. Kütüphane yeni bir sürüme geçtiğinde davranış değişirse **erkenden** haber verir.
3. Ekip için çalıştırılabilir bir dokümantasyon olur.

Grenning'in vurgusu: learning test'ler **bedavadır**; kütüphaneyi zaten öğrenmen gerekiyordu, bu yöntemle öğrenirken bir de test kazanırsın.

### Henüz Var Olmayan Kodu Kullanmak 🔮

Bazen sınırın öbür tarafındaki sistem daha yazılmamıştır. Kitaptaki örnekte ekip, başka bir ekibin geliştirdiği telsiz verici (transmitter) API'sini beklerken durmak yerine, **kendi istedikleri arayüzü** tanımlarlar. Bu arayüzü kullanarak kodlarını yazar, test için sahte bir implementasyon (fake) kullanırlar. Gerçek API geldiğinde, aradaki boşluğu bir **adaptör** ile kapatırlar.

```typescript
// Bizim istediğimiz arayüz (gerçek API henüz yok).
interface Transmitter {
  transmit(frequencyHz: number, stream: ReadableStream): Promise<void>;
}

// Test için sahte implementasyon.
class FakeTransmitter implements Transmitter {
  readonly calls: number[] = [];
  async transmit(frequencyHz: number): Promise<void> {
    this.calls.push(frequencyHz);
  }
}

// Gerçek API geldiğinde: adaptör aradaki farkı kapatır.
class VendorTransmitterAdapter implements Transmitter {
  constructor(private readonly vendor: VendorRadioApi) {}
  async transmit(freq: number, s: ReadableStream): Promise<void> {
    await this.vendor.tune(freq);
    await this.vendor.send(s);
  }
}
```

Bu, Hexagonal Architecture'daki (Ports & Adapters) **port** fikrinin küçük bir örneğidir: arayüzü kullanan taraf tanımlar, dış dünya ona uyum sağlar.

### 🧠 Akılda Kalası Özet

> Kontrol etmediğin koda olan bağımlılığı **az sayıda yerde** topla; ham sınır tiplerini (Map, SDK nesneleri) sistem geneline yayma.
> Dış çağrıların ortak politikasını (timeout, hata çevirisi) tek bir adaptörde uygula.
> Yeni kütüphaneleri **learning test** ile öğren; henüz olmayan sistemler için kendi arayüzünü tanımla.

---

## 9. ✅ Unit Testler

### TDD'nin Üç Kanunu 🔴🟢🔵

Martin, TDD'yi (Test-Driven Development) üç kanunla tanımlar. Kendi kelimelerimizle:

1. Başarısız bir unit test yazmadan production kodu yazma.
2. Başarısız olmaya yetecek kadardan fazla test yazma (derlenmemek de başarısızlık sayılır).
3. Şu an başarısız olan testi geçirmeye yetecek kadardan fazla production kodu yazma.

Bu üç kanun seni saniyeler veya dakikalar süren çok kısa bir döngüye sokar. Kent Beck'in tanımladığı "Red → Green → Refactor" döngüsü de bunun daha yaygın bilinen halidir:

```mermaid
stateDiagram-v2
    [*] --> Red
    Red: 🔴 RED - başarısız bir test yaz
    Green: 🟢 GREEN - testi geçiren en basit kodu yaz
    Refactor: 🔵 REFACTOR - testler yeşilken kodu temizle
    Red --> Green: test başarısız (beklenen)
    Green --> Refactor: tüm testler geçiyor
    Refactor --> Red: sıradaki davranış
    Refactor --> Refactor: küçük bir temizlik adımı daha
```

> **Dengeli bakış — TDD:** TDD'nin faydaları (tasarımı test edilebilir hale getirmesi, güvenle refactor edebilme) yaygın kabul görür. Ama "her satırdan önce test" disiplininin **her durumda** en iyi yol olduğu tartışmalıdır. Ousterhout, Martin ile yaptığı tartışmada TDD'nin geliştiriciyi küçük, taktiksel adımlara odakladığını ve büyük resmi (modül tasarımını) düşünmeyi ihmal ettirebileceğini savunur; testleri bir **özellik/soyutlama parçası tamamlandığında** yazmayı tercih eder. Martin ise disiplinin tasarımı olumsuz etkilemediğini, aksine iyileştirdiğini savunur. Ortak noktaları: **testsiz kod, güvenle değiştirilemez.**

### Testleri Temiz Tut 🧽

Kitaptaki bir hikaye: bir ekip, test kodunun production kodu kadar kaliteli olması gerekmediğine karar verir. Testler zamanla dağınıklaşır, her production değişikliğinde testleri düzeltmek daha uzun sürer, sonunda ekip test takımını tamamen bırakır. Testler olmayınca da kodu değiştirmekten korkmaya, dolayısıyla temizlememeye başlarlar ve production kodu da çürür.

Ders: **Test kodu, production kodu kadar önemlidir.** Testler, kodun esnek, bakımı kolay ve yeniden kullanılabilir kalmasını sağlayan şeydir. Çünkü testlerin varsa, kodu **değiştirmekten korkmazsın**.

### Okunabilirlik: Testin Birinci Kuralı 📖

```typescript
// ❌ KÖTÜ: ne test ettiği belli değil
test('test1', () => {
  const a = new Account();
  a.d(100);
  a.w(50);
  expect(a.b()).toBe(50);
});

// ✅ İYİ: test bir davranışı anlatıyor
test('para yatırıp çektikten sonra bakiye farkı kadar olur', () => {
  const account = new Account();

  account.deposit(100);
  account.withdraw(50);

  expect(account.balance()).toBe(50);
});
```

Kitap, testlerde **"Build-Operate-Check"** kalıbını önerir: veriyi hazırla, üzerinde işlem yap, sonucu kontrol et. Bu kalıp bugün daha çok **Arrange-Act-Assert (AAA)** veya **Given-When-Then** olarak bilinir.

### Alana Özgü Test Dili (Domain-Specific Testing Language) 🗣️

Testlerde tekrar eden kurulum ve kontrol kodlarını, testin **ne yaptığını anlatan** yardımcı fonksiyonlara çevir. Zamanla bu fonksiyonlar, testleri yazmayı ve okumayı kolaylaştıran küçük bir "test dili" oluşturur.

```typescript
// Yardımcılar: testin niyetini anlatan küçük bir dil
function cartWith(...items: Array<[string, number]>): Cart {
  const cart = new Cart();
  for (const [sku, price] of items) {
    cart.add({ sku, price, qty: 1 });
  }
  return cart;
}

test('%20 kupon toplamı %20 düşürür', () => {
  const cart = cartWith(['LAPTOP', 10_000]);

  cart.applyCoupon(percentCoupon(20));

  expect(cart.total()).toBe(8_000);
});
```

### Çifte Standart ⚖️

Test kodu temiz olmalı, ama production koduyla **aynı verimlilik kısıtlarına** tabi değildir. Kitaptaki örnek: bir test, birden fazla durumu tek bir okunabilir string'de birleştirerek kontrol eder (`"HBchL"` gibi). Bu, production'da gereksiz bir string oluşturmak olurdu ama testte okunabilirliği artırır. Test ortamı bellekte veya CPU'da sınırlı değilse, **okunabilirlik verimlilikten önce gelir**.

### Test Başına Tek Assert mi, Tek Kavram mı? ☝️

Kitapta "her test fonksiyonunda tek bir assert olmalı" fikri tartışılır. Martin bunun iyi bir **yönlendirme** olduğunu ama katı bir kural olmadığını, kendisinin de tek testte birden fazla assert yazmaktan çekinmediğini söyler. Asıl önerdiği kural şudur: **test başına tek kavram.**

```typescript
// 🟡 Tek kavram (varsayılan değerler) için birden fazla assert: OK.
// Tek bir toMatchObject, hangi alanın yanlış olduğunu da gösterir.
test('yeni kullanıcı varsayılan değerlerle oluşur', () => {
  const user = createUser({ name: 'Ali', email: 'ali@example.com' });

  expect(user).toMatchObject({
    status: 'active',
    role: 'member',
    loginCount: 0,
  });
});
```

```typescript
// ❌ Tek testte birden fazla KAVRAM: hangisi bozuldu belli olmuyor
test('tarih fonksiyonları çalışır', () => {
  expect(lastDayOfMonth(2024, 2)).toBe(29);
  expect(addDays('2024-01-31', 1)).toBe('2024-02-01');
  expect(isWeekend('2024-03-16')).toBe(true);
});

// ✅ Her kavram ayrı test, isimler davranışı anlatıyor
describe('lastDayOfMonth', () => {
  test('artık yılda Şubat 29 gündür', () => {
    expect(lastDayOfMonth(2024, 2)).toBe(29);
  });
});

describe('isWeekend', () => {
  test('Cumartesi hafta sonudur', () => {
    expect(isWeekend('2024-03-16')).toBe(true);
  });
});
```

### F.I.R.S.T. Kuralları 🏅

```mermaid
mindmap
  root((F.I.R.S.T.))
    Fast
      Saniyeler içinde biter
      Yavaş test çalıştırılmaz
    Independent
      Sıradan bağımsız
      Birbirinin verisine dokunmaz
    Repeatable
      Laptop, CI, ağsız ortam
      Saat ve rastgelelik kontrol altında
    Self-Validating
      Sadece geçti veya kaldı
      Log okuyup karar verme yok
    Timely
      Production kodundan hemen önce
      Sonradan yazılan test zor yazılır
```

| Harf | İngilizce | Anlamı | Pratikte |
|---|---|---|---|
| **F** | Fast | Hızlı | Yavaş testler sık çalıştırılmaz, sorunlar geç fark edilir. |
| **I** | Independent | Bağımsız | Bir test diğerinin bıraktığı veriye güvenmemeli; her test kendi verisini kurmalı. |
| **R** | Repeatable | Tekrarlanabilir | Her ortamda aynı sonucu vermeli. `Date.now()` ve `Math.random()` gibi kaynakları enjekte et veya sabitle. |
| **S** | Self-Validating | Kendi kendini doğrulayan | Sonuç boolean: geçti/kaldı. Çıktıyı gözle kontrol etmek gerekmemeli. |
| **T** | Timely | Zamanında | Testi, geçireceği production kodundan **hemen önce** yaz. Sonradan yazılan testlerde kod genellikle test edilmesi zor bir şekilde tasarlanmış olur. |

### Kitapta Olmayan Ama Bugün Önemli: Test Dağılımı 🔺

Clean Code unit testlere odaklanır. Bugün çoğu ekip, farklı seviyelerde testleri birlikte kullanır. Mike Cohn'un popülerleştirdiği **test piramidi** bunun klasik modelidir: tabanda çok sayıda hızlı unit test, ortada daha az entegrasyon testi, tepede az sayıda uçtan uca (E2E) test.

```mermaid
flowchart TB
    E2E["🔺 E2E testleri<br/>az sayıda · yavaş · gerçek kullanıcı akışı"]
    INT["🔶 Entegrasyon testleri<br/>gerçek DB/kuyruk (ör. testcontainers)<br/>repository, servis sınırları"]
    UNIT["🟩 Unit testler<br/>çok sayıda · milisaniyeler · saf iş mantığı"]
    E2E --- INT --- UNIT
```

Kent C. Dodds'un "Testing Trophy" modeli gibi alternatifler, entegrasyon testlerine daha fazla ağırlık verir. Hangi dağılımın doğru olduğu sisteme bağlıdır; ama genel ilke aynıdır: **gerçek davranışı en ucuz şekilde doğrulayan test seviyesini seç.** Veritabanı sorgusu yazan bir repository'yi mock'la test etmek, sorgunun doğru olduğunu kanıtlamaz; onu gerçek bir veritabanıyla (ör. testcontainers ile ayağa kaldırılmış bir MongoDB/Postgres) test etmek gerekir. Mock'ları, kontrol etmediğin üçüncü parti servisler için sakla.

### 🧠 Akılda Kalası Özet

> Test kodu, production kodu kadar önemlidir: kirli testler zamanla terk edilir ve onlarla birlikte refactor etme cesareti de gider.
> Test başına **tek kavram**; testin adı davranışı anlatsın; Arrange-Act-Assert yapısını izle.
> F.I.R.S.T.: Hızlı, Bağımsız, Tekrarlanabilir, Kendi kendini doğrulayan, Zamanında.

---

## 10. 🏛️ Sınıflar (Classes)

> Bu bölüm kitapta Martin ve Jeff Langr tarafından yazılmıştır.

### Sınıf Organizasyonu 📂

Java geleneğinde bir sınıfın içi yukarıdan aşağıya şöyle sıralanır: public sabitler, private alanlar, public metotlar, ve her public metodun hemen altında onun kullandığı private yardımcılar. Bu, yine **step-down rule**'a uyar: sınıf bir gazete makalesi gibi okunur.

**Kapsülleme:** Alanları ve yardımcı metotları private tut. Ama Martin pragmatiktir: test etmek için bir şeyi `protected` veya package-private yapmak gerekiyorsa, testlerin önemi buna değer. Önce gizliliği korumanın başka bir yolunu ara, sonra gevşet.

### Kural 1: Küçük Olmalı! (Yine mi? 😄)

Fonksiyonlarda ölçü satır sayısıydı. Sınıflarda ölçü **sorumluluk** sayısıdır.

İlk test **isim**dir: sınıfın sorumluluğunu kısa ve net bir isimle anlatabiliyor musun? `Processor`, `Manager`, `Super` gibi belirsiz isimler, sınıfın çok fazla şey yaptığına işaret eder. İkinci test: sınıfın ne yaptığını **"eğer", "ve", "veya", "ama"** kelimelerini kullanmadan yaklaşık 25 kelimede anlatabiliyor musun?

### Single Responsibility Principle (SRP) ☝️

Kitaptaki tanım: **bir sınıfın veya modülün değişmek için bir, ve yalnızca bir nedeni olmalı.**

Martin daha sonra *Clean Architecture* (2017) kitabında bu tanımı netleştirir: SRP aslında **"bir modül tek bir aktöre (actor) karşı sorumlu olmalı"** demektir. "Aktör", o modülde değişiklik isteyen kişi veya gruptur (ör. muhasebe, insan kaynakları, operasyon). Yani SRP, "tek bir şey yap" demek değildir; bu fonksiyonlar için geçerli olan ayrı bir kuraldır. SRP, **farklı kişilerin farklı nedenlerle istediği değişikliklerin aynı koda çarpışmamasıyla** ilgilidir.

```typescript
// ❌ KÖTÜ: üç farklı aktöre hizmet eden tek sınıf
class Employee {
  calculatePay(): Money { /* muhasebe (CFO) istiyor */ }
  reportHours(): string { /* insan kaynakları (COO) istiyor */ }
  save(): Promise<void> { /* DBA / altyapı ekibi istiyor */ }
}
```

*Clean Architecture*'daki örnekte sorun şöyle ortaya çıkar: `calculatePay` ve `reportHours` ortak bir `regularHours()` yardımcısını kullanır. Muhasebe, mesai hesaplama kuralını değiştirmek ister; geliştirici `regularHours()`'ı değiştirir. İnsan kaynaklarının raporu da sessizce değişir ve kimse fark etmez.

```mermaid
flowchart LR
    CFO["👔 Muhasebe<br/>(maaş kuralları)"] --> PC["PayCalculator"]
    COO["📋 İnsan Kaynakları<br/>(saat raporu)"] --> HR["HourReporter"]
    DBA["🗄️ Altyapı<br/>(kalıcılık)"] --> ER["EmployeeRepository"]
    PC --> ED["EmployeeData<br/>(sadece veri)"]
    HR --> ED
    ER --> ED
```

```typescript
// ✅ İYİ: her aktörün değişikliği kendi sınıfına düşüyor
type EmployeeData = {
  id: string;
  name: string;
  hourlyRate: number;
};

class PayCalculator {
  calculatePay(e: EmployeeData, hours: number): number {
    /* muhasebe kuralları */
  }
}

class HourReporter {
  reportHours(e: EmployeeData): string { /* İK formatı */ }
}

class EmployeeRepository {
  save(e: EmployeeData): Promise<void> { /* kalıcılık */ }
}
```

### Küçük Sınıf = Çok Sınıf. Sorun mu? 🤔

"Ama çok fazla dosya olacak, akışı takip edemem!" Martin'in cevabı bir analojiyle: Aletlerini birkaç etiketli çekmeceye mi koymak istersin, yoksa her şeyi tek büyük çekmeceye atmak mı? Toplam alet sayısı aynı. Küçük sınıflarla dolu bir sistemde **öğrenilmesi gereken toplam şey** büyük sınıflı bir sistemdekinden fazla değildir; sadece düzenlidir.

> **Dengeli bakış:** Bu analoji, çekmeceler arasında geçiş yapmanın bedava olduğunu varsayar. Gerçekte her yeni sınıf, yeni bir isim, yeni bir arayüz ve yeni bir "atlama" demektir. Ousterhout'un **sığ modül (shallow module)** eleştirisi buradadır: arayüzü neredeyse implementasyonu kadar karmaşık olan küçük sınıflar, sistemin toplam karmaşıklığını **artırır**. İyi bir sınıf, basit bir arayüzün arkasında anlamlı miktarda işlevsellik saklayan **derin (deep)** bir sınıftır. Bkz. [15. bölüm](#15--eleştiriler-ve-modern-bakış).

### Cohesion (Bağlılık) 🤝

Bir sınıfın metotları, sınıfın alanlarını ne kadar çok kullanıyorsa sınıf o kadar **cohesive** (bağlı, tutarlı) demektir. Her metodun her alanı kullandığı bir sınıf maksimum bağlılıktadır.

```typescript
// ✅ YÜKSEK COHESION: her metot aynı alanı kullanıyor
class Stack<T> {
  readonly #items: T[] = [];

  push(item: T): void {
    this.#items.push(item);
  }

  pop(): T | undefined {
    return this.#items.pop();
  }

  peek(): T | undefined {
    return this.#items.at(-1);
  }

  get size(): number {
    return this.#items.length;
  }
}
```

```typescript
// ❌ DÜŞÜK COHESION: metotlar ortak hiçbir şey paylaşmıyor
class Utils {
  static calculateTax(price: number): number { /* ... */ }
  static formatDate(date: Date): string { /* ... */ }
  static hashPassword(pw: string): Promise<string> { /* ... */ }
}
// Bu bir sınıf değil, bir torba. Her fonksiyon kendi modülüne.
```

**Cohesion'ı korumak küçük sınıflara yol açar.** Büyük bir fonksiyonu parçalara bölerken, parçalar arasında değişken paylaşmak için o değişkenleri sınıf alanına taşırsan, sınıf yavaş yavaş bağlılığını kaybeder: alanların bir kısmını sadece birkaç metot kullanır. Bu, o metotların ve alanların **ayrı bir sınıf** olmak istediğinin işaretidir.

> **Not:** Kitapta bu fikir, Knuth'un asal sayı programının (`PrintPrimes`) birkaç sınıfa bölünmesiyle gösterilir. Ousterhout, Martin ile tartışmasında bu örneği ayrıntılı olarak eleştirmiştir: ona göre ortaya çıkan kodu anlamak zordur, çünkü metotlar birbirleriyle sınıf alanları üzerinden gizlice haberleşir. Tartışma sırasında Martin'in kodu yeniden düzenlediği bir versiyonun ise Ousterhout'un ölçümüne göre önceki versiyonlardan 3-4 kat yavaş çalıştığı ortaya çıkmıştır (bir döngünün ikiye bölünmesi, erken çıkışı ortadan kaldırmıştı). Cohesion fikri değerlidir; ama "alanlara taşı, sonra sınıfa böl" tekniği, metotları alanlar üzerinden **gizli** iletişim kurmaya iter. Saf fonksiyonlarla (girdi alır, çıktı verir) bölmek çoğu zaman daha okunaklı sonuç verir.

### Değişime Göre Organize Et: Open/Closed Principle (OCP) 🚪🔒

OCP'nin kökeni Bertrand Meyer'e (1988) dayanır; Martin onu SOLID ilkelerinin bir parçası olarak popülerleştirmiştir: **modüller genişletmeye açık, değiştirmeye kapalı olmalı.** Yeni bir davranış eklemek, mevcut ve test edilmiş kodu değiştirmeyi değil, **yeni kod eklemeyi** gerektirmeli.

Kitaptaki örnek, her SQL türü (`select`, `insert`, `update`) için metot içeren bir `Sql` sınıfıdır. Yeni bir sorgu türü eklemek bu sınıfı açmayı gerektirir; çözüm her türü kendi alt sınıfına ayırmaktır. Aynı fikri ödeme yöntemleriyle gösterelim:

```typescript
// ❌ Yeni ödeme yöntemi = mevcut sınıfı açıp else-if eklemek
class PaymentProcessor {
  pay(method: string, amount: number): Promise<void> {
    if (method === 'card') { /* ... */ }
    else if (method === 'wallet') { /* ... */ }
    // yeni yöntem? buraya bir else-if daha...
    throw new Error(`unknown method: ${method}`);
  }
}
```

```typescript
// ✅ Yeni yöntem = yeni sınıf; mevcut kod değişmez
interface PaymentMethod {
  readonly id: string;
  pay(amountKurus: number): Promise<PaymentReceipt>;
}

class CardPayment implements PaymentMethod {
  readonly id = 'card';
  async pay(amountKurus: number): Promise<PaymentReceipt> {
    /* ... */
  }
}

class WalletPayment implements PaymentMethod {
  readonly id = 'wallet';
  async pay(amountKurus: number): Promise<PaymentReceipt> {
    /* ... */
  }
}

class PaymentProcessor {
  readonly #methods: Map<string, PaymentMethod>;

  constructor(methods: PaymentMethod[]) {
    this.#methods = new Map(methods.map((m) => [m.id, m]));
  }

  pay(methodId: string, amountKurus: number) {
    const method = this.#methods.get(methodId);
    if (!method) throw new ValidationError('paymentMethod');
    return method.pay(amountKurus);
  }
}
```

```mermaid
classDiagram
    class PaymentProcessor {
        -methods: Map
        +pay(methodId, amount)
    }
    class PaymentMethod {
        <<interface>>
        +id: string
        +pay(amount) PaymentReceipt
    }
    class CardPayment
    class WalletPayment
    class BnplPayment
    PaymentProcessor --> PaymentMethod : kullanır
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. WalletPayment
    PaymentMethod <|.. BnplPayment
```

> **Dengeli bakış — OCP'nin maliyeti:** Her `if/else`'i bir arayüz ve alt sınıflara çevirmek gerekmez. Sadece iki seçenek varsa ve yenisinin gelmesi beklenmiyorsa, basit bir `switch` daha okunaklıdır. OCP, **gerçekten değişen eksen** belli olduğunda değerlidir (yukarıdaki örnekte: yeni ödeme yöntemleri düzenli olarak ekleniyor). Değişimin nereden geleceğini tahmin edip **önceden** soyutlama eklemek, çoğu zaman hiç kullanılmayan karmaşıklık üretir. Pratik bir yaklaşım: ilk değişiklikte basit tut, aynı eksende ikinci veya üçüncü değişiklik geldiğinde soyutla.

### Değişimden İzole Et: Dependency Inversion (DIP) 🔌

Kitaptaki örnek: bir `Portfolio` sınıfı, hisse fiyatlarını almak için doğrudan dış bir `TokyoStockExchange` API'sine bağlıdır. Fiyatlar her an değiştiği için bu sınıfı test etmek neredeyse imkansızdır. Çözüm: `Portfolio`, somut bir borsaya değil, bir `StockExchange` **arayüzüne** bağlı olsun. Testte sabit fiyat döndüren bir implementasyon verilir.

```typescript
interface StockExchange {
  currentPrice(symbol: string): Promise<number>;
}

class Portfolio {
  constructor(private readonly exchange: StockExchange) {}

  async value(holdings: Map<string, number>): Promise<number> {
    // Tüm fiyatları paralel iste: sırayla N istek atmaktan hızlı.
    const entries = [...holdings];
    const prices = await Promise.all(
      entries.map(([symbol]) => this.exchange.currentPrice(symbol)),
    );
    return entries.reduce(
      (sum, [, qty], i) => sum + qty * prices[i]!,
      0,
    );
  }
}

// Test: sabit fiyatlı implementasyon
class FixedStockExchange implements StockExchange {
  constructor(private readonly prices: Record<string, number>) {}
  async currentPrice(symbol: string): Promise<number> {
    return this.prices[symbol] ?? 0;
  }
}
```

DIP'in özü: **üst seviye politika** (portföy değerini hesaplamak) **alt seviye detaya** (hangi borsa, hangi HTTP API) bağlı olmamalı; ikisi de bir soyutlamaya bağlı olmalı.

### 🧠 Akılda Kalası Özet

> **SRP:** Bir modül tek bir aktöre karşı sorumlu olmalı; farklı nedenlerle değişen kodlar ayrılmalı.
> **Cohesion:** Sınıfın metotları alanlarını birlikte kullanmalı; kullanmıyorsa ayrı bir sınıf saklanıyordur.
> **OCP / DIP:** Gerçekten değişen eksenlerde yeni davranışı yeni kodla ekle; üst seviye kodu somut detaylardan soyutlamayla ayır.
> Küçük sınıf iyi, ama **sığ** sınıf değil: her sınıf, arayüzünün karmaşıklığına değecek kadar iş yapmalı.

---

## 11. 🏗️ Sistemler

> Bu bölüm kitapta Kevin Dean Wampler tarafından yazılmıştır.

### Hikaye: Bir Şehir Nasıl Yönetilir? 🏙️

Kitap bu bölüme bir soruyla başlar: bir şehri nasıl inşa ederdin? Tek bir kişi tüm detayları yönetemez. Şehirler çalışır çünkü **sorumluluklar ayrılmıştır** (su, elektrik, trafik, emniyet) ve uygun **soyutlama seviyeleri** vardır: belediye başkanı her binanın tesisatını bilmez. Yazılım sistemleri de büyüdükçe aynı ihtiyaca sahiptir.

### Bir Sistemi Kurmayı, Kullanmaktan Ayır 🔧

Kitabın bu bölümdeki ana fikri: **nesneleri oluşturma ve birbirine bağlama (construction)** ile **onları kullanma (use)** farklı iki iştir ve farklı yerlerde yapılmalıdır. Bir binanın inşaatı sırasındaki vinçler ve iskeleler, bina kullanılmaya başladığında ortadan kalkar.

Yaygın bir anti-pattern, **lazy initialization**'ın iş kodunun içine gömülmesidir:

```typescript
// ❌ Kullanan kod, nesnenin NASIL kurulacağını da biliyor
class ReportService {
  #db?: MongoClient;

  private getDb(): MongoClient {
    // Bağlantı bilgisi, iş mantığının içine gömülmüş.
    this.#db ??= new MongoClient('mongodb://localhost:27017');
    return this.#db;
  }
}
```

Sorunlar: `ReportService`, `MongoClient`'ın somut sınıfına ve bağlantı detaylarına bağlı. Testte gerçek bir Mongo olmadan çalışamaz. Ve "nesne zaten oluşturulmuş mu?" sorusu her kullanım yerinde ayrı ayrı cevaplanır.

### Çözüm: Composition Root ve Dependency Injection 💉

Tüm nesneler **tek bir yerde** (uygulamanın başlangıç noktasında, *composition root* denilen yerde) oluşturulur ve bağımlılıklar dışarıdan verilir. Uygulamanın geri kalanı, nesnelerin nasıl oluşturulduğunu bilmez.

```typescript
// user-service.ts: bağımlılıkları dışarıdan alıyor
export class UserService {
  constructor(
    private readonly users: UserRepository,
    private readonly mailer: Mailer,
  ) {}

  async register(input: NewUser): Promise<User> {
    const user = await this.users.insert(input);
    await this.mailer.sendWelcome(user.email);
    return user;
  }
}
```

```typescript
// main.ts: composition root. Her şey burada kurulur.
async function main(): Promise<void> {
  const config = loadConfig(process.env);

  const mongo = new MongoClient(config.mongoUrl, {
    serverSelectionTimeoutMS: 5_000,
  });
  await mongo.connect();

  const users = new MongoUserRepository(mongo.db());
  const mailer = new SmtpMailer(config.smtp);
  const userService = new UserService(users, mailer);

  const app = createApp({ userService });
  const server = app.listen(config.port);

  // Kapanışta kaynakları sırayla bırak: önce yeni istek alma,
  // sonra DB bağlantısını kapat.
  process.once('SIGTERM', async () => {
    server.close();
    await mongo.close();
  });
}
```

```mermaid
flowchart TD
    subgraph ROOT["main.ts (composition root)"]
        CFG["config"] --> M["MongoClient"]
        CFG --> SM["SmtpMailer"]
        M --> UR["MongoUserRepository"]
        UR --> US["UserService"]
        SM --> US
        US --> APP["createApp()"]
    end
    subgraph USE["Uygulamanın geri kalanı"]
        RT["routes"] --> CT["controllers"]
        CT --> SV["UserService<br/>(nasıl kurulduğunu bilmez)"]
    end
    APP --> RT
    subgraph TEST["Testte"]
        FR["InMemoryUserRepository<br/>veya testcontainers Mongo"] --> TU["UserService"]
        FM["FakeMailer"] --> TU
    end
```

Testte aynı `UserService`'e farklı implementasyonlar verilir. Veritabanı katmanı için en güvenilir yol, gerçek bir veritabanını (testcontainers ile) kullanmaktır; e-posta gibi üçüncü parti servisler için ise sahte bir implementasyon yeterlidir.

> **Not:** DI için bir framework (InversifyJS, NestJS'in DI container'ı) kullanmak zorunlu değildir. Yukarıdaki gibi elle yapılan "constructor injection", küçük ve orta ölçekli Node.js uygulamaları için genellikle yeterlidir ve daha anlaşılırdır.

### Ölçeklenme: Sistemler Büyüyerek Doğar 📈

Kitap, "sistemi ilk seferde doğru kurmak" fikrinin bir **efsane** olduğunu söyler. Şehirler de köyden kasabaya, kasabadan şehre büyür; yollar önce dar yapılır, sonra genişletilir. Önemli olan, sistemin **kaygıları düzgün ayrılmış** bir şekilde kurulmasıdır; böylece büyürken yeniden yapılandırılabilir.

Bunun pratik karşılıkları:

- **Kararları ertele:** Bir kararı, onu vermek için yeterli bilgiye sahip olduğun en son makul ana bırak (*last responsible moment*). Erken verilen kararlar, eksik bilgiyle verilmiş kararlardır.
- **Standartları akıllıca kullan:** Bir standart (ör. kitabın yazıldığı dönemde EJB2) sadece "standart" olduğu için seçilmemeli; somut bir değer sağlamalıdır. Kitap, EJB2'nin iş mantığını container'a sıkıca bağladığını ve gereksiz karmaşıklık getirdiğini örnek olarak verir.
- **Mimariyi test ederek sür (test-drive the architecture):** İş mantığı framework'ten bağımsız, sade nesnelerle yazılırsa, mimari zamanla basit bir yapıdan karmaşık bir yapıya evrilebilir.

### Kesişen Kaygılar (Cross-Cutting Concerns) ✂️

Bazı kaygılar uygulamanın **her yerinde** gerekir: loglama, kimlik doğrulama, transaction yönetimi, metrikler, hata yönetimi. Bunları her fonksiyona tek tek yazarsan, iş mantığı bu tekrarların altında kaybolur.

Kitap, Java dünyasındaki çözümleri anlatır: Java proxy'leri, Spring AOP ve AspectJ ile **aspect-oriented programming**. Node.js dünyasındaki en yaygın karşılık **middleware** zinciridir:

```typescript
// ❌ Her route aynı kesişen kaygıları tekrar ediyor
app.get('/users', async (req, res) => {
  const started = performance.now();
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'unauthorized' });
  }
  try {
    res.json(await userService.list());
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'internal' });
  } finally {
    metrics.observe('GET /users', performance.now() - started);
  }
});
```

```typescript
// ✅ Kesişen kaygılar middleware'de, route sadece iş akışında
app.use(requestContext);  // request id + caller kimliği
app.use(requestMetrics);  // süre, status, caller etiketi
app.use(authenticate);    // kimlik doğrulama

app.get('/users', async (_req, res) => {
  res.json((await userService.list()).map(formatUser));
});

app.use(errorHandler);    // en sonda: tüm hatalar tek yerde
```

```mermaid
sequenceDiagram
    participant C as İstemci
    participant RC as requestContext
    participant RM as requestMetrics
    participant AU as authenticate
    participant RT as GET /users
    participant EH as errorHandler
    C->>RC: istek
    RC->>RM: next() (requestId eklendi)
    RM->>AU: next() (zamanlayıcı başladı)
    AU->>RT: next() (kullanıcı doğrulandı)
    RT-->>C: 200 + formatlanmış liste
    Note over RT,EH: Hata olursa RT'den fırlayan<br/>hata doğrudan errorHandler'a gider
    RT--xEH: throw
    EH-->>C: standart hata gövdesi
```

Not: Express'te error handler middleware'i, diğer middleware'ler ve route'lardan **sonra** kaydedilmelidir; çünkü hatalar zincirde ileriye doğru aranır.

### 🧠 Akılda Kalası Özet

> Nesneleri **kurmak** ile **kullanmak** ayrı işlerdir: kurulum composition root'ta, kullanım uygulamanın geri kalanında.
> Bağımlılıkları dışarıdan ver (DI); test edilebilirlik ve değiştirilebilirlik kendiliğinden gelir.
> Kesişen kaygıları (log, auth, metrik, hata) middleware gibi merkezi mekanizmalarla yönet.
> Sistemler büyüyerek doğar; ilk seferde mükemmel mimari değil, **değiştirilebilir** mimari hedefle.

---

## 12. 🌱 Ortaya Çıkan Tasarım (Emergent Design)

> Bu bölüm kitapta Jeff Langr tarafından yazılmıştır.

### Kent Beck'in Basit Tasarım Kuralları 📜

Kent Beck, Extreme Programming bağlamında "basit tasarım"ı dört kuralla tanımlar. Kitaptaki sıralamayla, bir tasarım şu durumda basittir:

1. **Tüm testleri çalıştırır (ve geçer).**
2. **Tekrar içermez.**
3. **Programcının niyetini ifade eder.**
4. **Sınıf ve metot sayısını en aza indirir.**

Langr'ın iddiası: Bu kurallara uyarak çalışırsan, iyi tasarım **ortaya çıkar (emerge)**. Büyük bir ön tasarım yapmadan, her adımda bu dört kuralı uygulayarak SRP ve DIP gibi ilkelere doğal olarak ulaşırsın.

```mermaid
flowchart TD
    A["Yeni bir değişiklik"] --> B{"1. Tüm testler<br/>geçiyor mu?"}
    B -->|"Hayır"| B1["Önce testleri<br/>geçir"]
    B1 --> B
    B -->|"Evet"| C{"2. Tekrar var mı?"}
    C -->|"Evet"| C1["Ortak parçayı çıkar<br/>(aynı bilgi mi, kontrol et)"]
    C1 --> B
    C -->|"Hayır"| D{"3. Kod niyeti<br/>açıkça anlatıyor mu?"}
    D -->|"Hayır"| D1["İsimleri düzelt,<br/>yapıyı netleştir"]
    D1 --> B
    D -->|"Evet"| E{"4. Gereksiz sınıf /<br/>metot / arayüz var mı?"}
    E -->|"Evet"| E1["Kaldır veya birleştir"]
    E1 --> B
    E -->|"Hayır"| F["✅ Basit tasarım"]
```

#### 1. Tüm testleri çalıştırır

Test edilemeyen bir sistemin çalıştığını doğrulayamazsın. Daha ilginç olanı: **test edilebilir olmak tasarımı iyileştirir.** Küçük, tek amaçlı sınıfları test etmek kolaydır; sıkı bağlı (tightly coupled) kodu test etmek zordur. Test yazmak seni DI, arayüzler ve soyutlamalar kullanmaya iter. Testlerin varlığı da 2., 3. ve 4. kuralı uygulamak için gereken **güvenliği** sağlar: kodu temizlerken bir şeyi bozup bozmadığını hemen görürsün.

#### 2. Tekrar yok

Tekrar sadece birebir kopya kod değildir. Aynı işi farklı yollarla yapan kod da tekrardır. Kitaptaki örnek: bir koleksiyonda `size()` ve `isEmpty()` metotları ayrı ayrı implement edilirse, `isEmpty()`'yi `size() === 0` olarak yazmak tekrarı kaldırır.

```typescript
// ❌ Aynı kural iki fonksiyonda
function validateCreate(data: UserInput): void {
  if (!data.email.includes('@')) throw new ValidationError('email');
  if (data.name.trim().length < 2) throw new ValidationError('name');
}

function validateUpdate(data: UserInput): void {
  if (!data.email.includes('@')) throw new ValidationError('email');
  if (data.name.trim().length < 2) throw new ValidationError('name');
}

// ✅ Kurallar tek yerde, ihtiyaca göre birleştiriliyor
function assertEmail(email: string): void {
  if (!email.includes('@')) throw new ValidationError('email');
}

function assertName(name: string): void {
  if (name.trim().length < 2) throw new ValidationError('name');
}

function validateUser(data: UserInput): void {
  assertEmail(data.email);
  assertName(data.name);
}
```

Daha büyük ölçekte tekrar, **Template Method** gibi desenlerle kaldırılabilir: algoritmanın iskeleti bir yerde, değişen adımlar alt sınıflarda. TypeScript'te çoğu zaman daha basit bir yol, değişen adımı bir **fonksiyon parametresi** olarak geçmektir.

#### 3. Niyeti ifade eder

Yazılım projesinin maliyetinin büyük kısmı uzun vadeli bakımdır. Kodu yazan kişi, yazdığı anda problemi derinden anladığı için kodun anlaşılır olduğunu sanır. Sonraki okuyucu bu bağlama sahip değildir. Niyeti ifade etmenin yolları: iyi isimler, küçük fonksiyonlar ve sınıflar, **standart desen isimleri** kullanmak (`Command`, `Visitor` gibi isimler, tasarımı tek kelimeyle anlatır) ve iyi yazılmış unit testler (testler, örneklerle yazılmış bir dokümantasyondur).

Langr'ın belki de en önemli cümlesi bu konudadır: niyeti ifade etmenin en önemli yolu **denemektir**. Kodu çalıştırdıktan sonra bir sonraki işe geçmeden önce, bir sonraki okuyucu için onu biraz daha anlaşılır hale getirmeye zaman ayır.

#### 4. Minimum sınıf ve metot

Bu kural, ilk üç kuralın aşırıya kaçmasını engeller. SRP ve tekrarı kaldırma çabası, her küçük kavram için bir sınıf ve arayüz oluşturmaya kadar gidebilir. Kitap, "her sınıf için bir arayüz yaz" gibi dogmatik kuralları açıkça eleştirir. Amaç, sistemi küçük tutarken fonksiyonları ve sınıfları da küçük tutmaktır.

**Bu kural, listenin en sonundadır.** Yani testler, tekrarsızlık ve ifade gücü, sınıf sayısını azaltmaktan daha önemlidir.

> **Sıralama hakkında not:** Bu dört kural farklı kaynaklarda farklı cümlelerle ve bazen 2. ile 3. kuralın yeri değişmiş olarak verilir. Martin Fowler "BeckDesignRules" notunda ortadaki iki kuralın göreli önemi konusunda farklı görüşler olduğunu, iki kuralın pratikte genellikle birbirini desteklediğini anlatır. Pratikte "tekrarı kaldırmak mı, okunabilirlik mi?" ikilemiyle karşılaştığında, genellikle **okunabilirlik** kazanmalıdır.

### 🧠 Akılda Kalası Özet

> Basit tasarım: **testler geçer → tekrar yok → niyet açık → gereksiz yapı yok.**
> Testler, diğer üç kuralı uygulamak için gereken güveni sağlar; bu yüzden ilk sıradadır.
> İyi tasarım büyük bir ön planla değil, her değişiklikte bu dört kuralı uygulayarak **zamanla** ortaya çıkar.

---

## 13. ⚡ Eşzamanlılık (Concurrency)

> Bu bölüm kitapta Brett Schuchert tarafından yazılmıştır. Kitaptaki örnekler Java thread'leri üzerinedir. Aşağıda ilkeleri anlatıp Node.js'e uyarlıyoruz, çünkü Node'un eşzamanlılık modeli farklıdır.

### Neden Eşzamanlılık? 🍽️

Schuchert'in ana fikri: eşzamanlılık bir **ayırma (decoupling)** stratejisidir. Bir işin **ne** yapıldığını, **ne zaman** yapıldığından ayırır. Tek thread'li bir programda bu ikisi birbirine sıkıca bağlıdır: bir adım bitmeden diğeri başlamaz.

Restoran mutfağı benzetmesi: tek aşçı her yemeği sırayla yapar; beş aşçı aynı anda beş yemek yapar. Ama aynı tuzluğa aynı anda uzanırlarsa sorun çıkar. Eşzamanlılık hız ve verim getirir, ama **paylaşılan kaynaklara erişimi** yönetmeyi gerektirir.

### Efsaneler ve Yanılgılar 🧐

Kitap, eşzamanlılık hakkında yaygın yanılgıları sıralar. Özetle:

| Yanılgı | Gerçek |
|---|---|
| Eşzamanlılık her zaman performansı artırır. | Sadece bekleme süresi varsa (I/O) veya iş gerçekten paralel çalışabiliyorsa artırır. |
| Eşzamanlı program yazarken tasarım değişmez. | Değişir: "ne" ile "ne zaman" ayrıldığında sistemin yapısı da değişir. |
| Framework kullanıyorsam eşzamanlılık sorunlarını bilmeme gerek yok. | Framework'ün ne yaptığını bilmezsen, onun içinde de race condition yazabilirsin. |

Doğru olanlar: eşzamanlılık bir miktar ek yük (overhead) getirir, karmaşıktır, hataları genellikle **tekrarlanamaz** (her çalıştırmada çıkmaz) ve temel tasarım stratejisinde köklü değişiklik gerektirir.

### Race Condition: Neyi Yanlış Yapıyoruz? 🏁

Kitaptaki örnek, `return ++lastIdUsed;` gibi tek bir satırın, iki thread aynı anda çalıştırdığında JVM seviyesinde binlerce farklı yoldan geçebileceğini ve bazılarında iki thread'in **aynı ID'yi** alabileceğini gösterir.

Node.js tek thread'de JavaScript çalıştırır, dolayısıyla `++counter` ifadesi iki parçaya bölünmez. Ama bu Node'da race condition olmayacağı anlamına gelmez. Race condition, **`await` noktalarında** ortaya çıkar: bir isteğin okuma ve yazma işlemleri arasında başka bir istek araya girebilir. Ayrıca gerçek sistemlerde uygulama birden fazla instance (pod) olarak çalışır ve instance'lar aynı veritabanını paylaşır.

```typescript
// ❌ TEHLİKELİ: "check-then-act" iki ayrı await ile yapılıyor
async function withdraw(accountId: string, amount: number) {
  const account = await accounts.findById(accountId);  // OKU
  if (account.balance < amount) {
    throw new InsufficientFundsError();
  }
  // ← burada başka bir istek aynı bakiyeyi okuyabilir
  await accounts.setBalance(accountId, account.balance - amount);
}
```

```mermaid
sequenceDiagram
    participant A as İstek A (800 TL)
    participant DB as Veritabanı
    participant B as İstek B (700 TL)
    A->>DB: bakiye oku
    DB-->>A: 1000
    B->>DB: bakiye oku
    DB-->>B: 1000
    Note over A: 1000 ≥ 800 ✔
    Note over B: 1000 ≥ 700 ✔
    A->>DB: bakiye = 200
    B->>DB: bakiye = 300
    Note over DB: Son yazan kazanır: bakiye 300<br/>Ama 1500 TL çekildi!<br/>Doğrusu: isteklerden biri reddedilmeliydi
```

Çözüm, kontrolü ve güncellemeyi **tek bir atomik işlemde** yapmaktır. Kontrolü veritabanına bırak:

```typescript
// ✅ GÜVENLİ: koşul ve güncelleme tek atomik işlemde
async function withdraw(accountId: string, amount: number) {
  const result = await db.collection<Account>('accounts').updateOne(
    // Koşul filtrenin içinde: bakiye yetiyorsa güncelle
    { _id: accountId, balance: { $gte: amount } },
    { $inc: { balance: -amount } },
  );
  if (result.matchedCount === 0) {
    throw new InsufficientFundsError();
  }
}
```

Postgres'te aynı fikir: `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`. Bu yaklaşım, kaç instance çalışırsa çalışsın doğrudur. Birden fazla tabloyu/dokümanı birlikte değiştirmen gerekiyorsa veritabanı **transaction**'ı kullan.

### Eşzamanlılık Savunma İlkeleri 🛡️

Kitaptaki ilkeler ve Node.js'teki karşılıkları:

| İlke (kitap) | Açıklama | Node.js'te |
|---|---|---|
| **Eşzamanlılık için SRP** | Eşzamanlılık kodu, iş kodundan ayrı dursun. Kendi yaşam döngüsü ve hata türleri vardır. | Kuyruk tüketicisi, worker havuzu, eşzamanlılık limiti gibi mekanizmaları ayrı modüllerde tut. |
| **Paylaşılan verinin kapsamını sınırla** | Paylaşılan veriye erişen yer sayısı ne kadar azsa, unutma riski o kadar az. | Paylaşılan durumu (in-memory cache, sayaç) tek bir modülün arkasına sakla. |
| **Verinin kopyasını kullan** | Paylaşmak yerine kopyalayıp sonra birleştirmek, kilit ihtiyacını ortadan kaldırabilir. | `worker_threads`'e veri gönderirken zaten kopyalanır (structured clone). Immutable veri yapılarını tercih et. |
| **Thread'ler mümkün olduğunca bağımsız olsun** | Her iş birimi kendi verisiyle çalışsın. | Her isteğin durumu kendi kapsamında (request context) yaşasın; modül seviyesinde değişken durum tutma. |
| **Kütüphaneni tanı** | Thread-safe koleksiyonlar, executor'lar gibi hazır araçları kullan. | `Promise.all` / `allSettled`, `AbortSignal`, `worker_threads` ve veritabanının atomik operatörleri. |
| **Senkronize bölümleri küçük tut** | Kilit tutulan süre kısa olmalı. | Dağıtık kilit (ör. Redis) kullanıyorsan TTL ver ve kilit altındaki işi minimumda tut. |
| **Kapanışı (shutdown) doğru yaz** | Düzgün kapanmak zordur; deadlock'lar en çok burada çıkar. | SIGTERM'de yeni iş almayı durdur, devam eden işlerin bitmesini **bir süre sınırıyla** bekle, sonra kaynakları kapat. |

Kitap ayrıca bilinmesi gereken klasik çalışma modellerini sayar: **Producer-Consumer** (üretici ve tüketici bir kuyruk üzerinden haberleşir), **Readers-Writers** (çok okuyucu, az yazıcı) ve **Dining Philosophers** (kaynaklar için rekabet ve deadlock). Bunların her biri, gerçek hayattaki pek çok eşzamanlılık probleminin şablonudur. Örneğin bir Kafka veya SQS tüketicisi, Producer-Consumer modelinin doğrudan uygulamasıdır.

### Node.js'te Paralel I/O 🟢

Bağımsız I/O işlemlerini sırayla beklemek gereksiz yavaşlıktır:

```typescript
// ❌ Sırayla: toplam süre = 3 + 2 + 1 saniye
const users = await getUsers();
const orders = await getOrders();
const products = await getProducts();

// ✅ Paralel: toplam süre ≈ en yavaşı (3 saniye)
const [users, orders, products] = await Promise.all([
  getUsers(),
  getOrders(),
  getProducts(),
]);
```

İki önemli dikkat noktası:

1. **`Promise.all` ilk hatada reddedilir**, ama diğer işlemleri iptal etmez; onlar arka planda çalışmaya devam eder. Bazı sonuçlar başarısız olsa bile diğerlerini kullanmak istiyorsan `Promise.allSettled`, iptal etmek istiyorsan ortak bir `AbortSignal` kullan.
2. **Sınırsız paralellik tehlikelidir.** 10.000 elemanlı bir diziyi `Promise.all(items.map(callApi))` ile işlemek, karşı servise aynı anda 10.000 istek atar. Bunun yerine paralelliği sınırla:

```typescript
// Küçük, bağımlılıksız bir eşzamanlılık sınırlayıcı:
// aynı anda en fazla `limit` iş çalışır.
async function mapWithLimit<T, R>(
  items: readonly T[],
  limit: number,
  fn: (item: T) => Promise<R>,
): Promise<R[]> {
  const results = new Array<R>(items.length);
  let next = 0;

  async function worker(): Promise<void> {
    while (next < items.length) {
      const i = next++; // tek thread: bu satır atomik
      results[i] = await fn(items[i]!);
    }
  }

  const workers = Array.from(
    { length: Math.min(limit, items.length) },
    worker,
  );
  await Promise.all(workers);
  return results;
}

// Kullanım: aynı anda en fazla 10 istek
const prices = await mapWithLimit(skus, 10, fetchPrice);
```

Veritabanı için ise genellikle en iyi çözüm, çok sayıda paralel sorgu atmak değil, **tek bir toplu sorgu** (`$in`, `bulkWrite`) yazmaktır.

### Eşzamanlı Kodu Test Etmek 🧪

Kitaptaki öneriler:
- **Ara sıra oluşan hataları "kozmik ışın" diye geçiştirme.** Tekrarlanamayan bir test hatası, büyük ihtimalle gerçek bir eşzamanlılık hatasıdır.
- Önce eşzamanlı olmayan kodu çalışır hale getir; eşzamanlılık hatalarını ayrı ele al.
- Eşzamanlı kodu **ayarlanabilir** yap (thread/worker sayısı, eşzamanlılık limiti) ve farklı ayarlarla çalıştır.
- İşlemci sayısından fazla thread ile çalıştır; zamanlama farklılıkları hataları ortaya çıkarır.
- Kodu **enstrümante et** (araya bekleme veya `yield` ekleyerek farklı sıralamaları zorla).

Node.js için pratik bir karşılık: race condition'ı test etmek için aynı işlemi `Promise.all` ile birçok kez paralel çalıştır ve sonucun tutarlı olduğunu doğrula (ör. 10 paralel `withdraw` sonrasında bakiye asla negatif olmamalı). Bunu gerçek bir veritabanına karşı yapmak gerekir; mock'lanmış bir repository, atomikliği test edemez.

### 🧠 Akılda Kalası Özet

> Eşzamanlılık "ne" ile "ne zaman"ı ayırır; performans kazandırabilir ama karmaşıklık getirir.
> Node.js'te race condition'lar `await` noktalarında ve birden fazla instance arasında oluşur: **kontrol + güncellemeyi atomik yap**.
> Paralelliği sınırla, eşzamanlılık kodunu iş kodundan ayır, kapanışı (shutdown) bir süre sınırıyla düzgün yaz.

---

## 14. 👃 Kod Kokuları (Code Smells)

### Kod Kokusu Nedir?

"Code smell" terimi Kent Beck'e aittir ve Martin Fowler'ın *Refactoring* (1999) kitabıyla yaygınlaştı. Koku, kodda **bir sorun olabileceğinin işaretidir**; mutlaka bir bug demek değildir. Clean Code'un 17. bölümü, Fowler'ın listesini temel alıp Martin'in kendi gözlemleriyle genişlettiği bir **koku ve sezgisel ilke (heuristic) kataloğudur**. Kitapta her madde bir kodla etiketlenir: Comments (C1-C5), Environment (E1-E2), Functions (F1-F4), General (G1-G36), Java (J1-J3), Names (N1-N7), Tests (T1-T9).

```mermaid
mindmap
  root((Kod kokuları))
    Yorumlar
      Uygunsuz bilgi
      Eskimiş yorum
      Gereksiz yorum
      Yorumlanmış kod
    Ortam
      Build birden fazla adım
      Testler birden fazla adım
    Fonksiyonlar
      Çok argüman
      Çıktı argümanı
      Flag argüman
      Ölü fonksiyon
    Genel
      Tekrar
      Yanlış soyutlama seviyesi
      Feature envy
      Selector argüman
      Sihirli sayılar
      Gizli zamansal bağlılık
    İsimler
      Belirsiz isim
      Kodlama encoding
      Yan etkiyi gizleyen isim
      Kapsama uygun olmayan uzunluk
    Testler
      Yetersiz test
      Sınır koşulları test edilmemiş
      Yavaş testler
```

### Kokular Kataloğu (Seçmeler) 📋

#### 🔴 Yorum Kokuları

| Koku | Açıklama | Çözüm |
|---|---|---|
| Uygunsuz bilgi | Commit geçmişi, yazar bilgisi gibi başka sistemlere ait bilgi | Git'e, issue tracker'a taşı |
| Eskimiş yorum | Kod değişmiş, yorum kalmış | Güncelle veya sil |
| Gereksiz yorum | Kodu tekrarlayan yorum | Sil |
| Kötü yazılmış yorum | Dağınık, belirsiz, imla hatalı | Yazacaksan özenle yaz |
| Yorumlanmış kod | Yorum satırına alınmış eski kod | Sil, version control hatırlar |

#### 🟣 Ortam Kokuları

| Koku | Açıklama | Çözüm |
|---|---|---|
| Build birden fazla adım gerektiriyor | Projeyi derlemek için bir dizi elle yapılan işlem | Tek komut (`npm run build`, `make`) |
| Testler birden fazla adım gerektiriyor | Tüm testleri çalıştırmak zahmetli | Tek komut (`npm test`), CI'da otomatik |

#### 🟠 Fonksiyon Kokuları

| Koku | Açıklama | Çözüm |
|---|---|---|
| Çok argüman | Üçten fazla argüman | Gerçek bir kavram varsa parameter object, yoksa fonksiyonu böl |
| Çıktı argümanı | Argümanı değiştirerek sonuç vermek | Değer döndür veya nesnenin kendi metodu yap |
| Flag argüman | Boolean ile iki davranış | İki ayrı fonksiyon |
| Ölü fonksiyon | Hiçbir yerden çağrılmıyor | Sil |

#### 🟡 Genel Kokular (seçmeler)

| Koku | Açıklama | Çözüm |
|---|---|---|
| Tekrar | Aynı bilgi birden fazla yerde | Ortak bir fonksiyon/modül; aynı nedenle değişip değişmediğini kontrol et |
| Yanlış soyutlama seviyesinde kod | Düşük seviye detayın üst seviye arayüzde veya temel sınıfta bulunması | Detayı doğru seviyeye taşı |
| Feature envy | Bir metot, kendi sınıfından çok başka bir sınıfın verisiyle ilgileniyor | Davranışı verinin sahibine taşı |
| Selector argüman | Boolean/enum ile fonksiyonun davranışını seçmek | Ayrı fonksiyonlar |
| Sihirli sayılar | Açıklamasız sabit değerler | İsimli sabit |
| Gizli zamansal bağlılık | Fonksiyonların belli bir sırayla çağrılması gerekiyor ama bu görünmüyor | Her adımın çıktısını bir sonrakinin girdisi yap |
| Negatif koşullar | `if (!isNotEmpty(x))` gibi | Pozitif ifadeye çevir: `if (isEmpty(x))` |
| Fonksiyon birden fazla şey yapıyor | | Böl |

#### 🔵 İsim Kokuları

| Koku | Açıklama | Çözüm |
|---|---|---|
| Belirsiz isim | İsimden ne yaptığı anlaşılmıyor | Amacını anlatan isim |
| Kodlama (encoding) | `strName`, `m_count` | Tür/kapsam bilgisini isimden çıkar |
| Yan etkiyi gizleyen isim | `getOos()` hem nesneyi döndürüyor hem yoksa oluşturuyor | `createOrReturnOos()` gibi, yan etkiyi isimde söyle |
| Kapsama uygun olmayan uzunluk | Geniş kapsamda kısa isim, dar kapsamda gereksiz uzun isim | Uzunluğu kapsamla orantıla |
| İsim ile davranış uyuşmuyor | İsim bir şey söylüyor, kod başka şey yapıyor | Ya ismi ya kodu düzelt |

#### 🟢 Test Kokuları

| Koku | Açıklama | Çözüm |
|---|---|---|
| Yetersiz test | Bozulabilecek her şey test edilmemiş | Coverage aracıyla boşlukları bul |
| Sınır koşulları atlanmış | Boş liste, sıfır, maksimum değer | Sınırları ayrıca test et |
| Bug'ların yakınını test etmemek | Bug'lar kümelenir | Bir bug bulduğun fonksiyonu kapsamlı test et |
| Yavaş testler | | Hızlandır; yavaşları ayrı bir aşamaya al |

### Koku → Refactoring Haritası 🗺️

Bu eşleşmeler büyük ölçüde Fowler'ın *Refactoring* kataloğundan gelir:

```mermaid
flowchart LR
    S1["Uzun fonksiyon"] --> R1["Extract Function"]
    S2["Büyük sınıf"] --> R2["Extract Class"]
    S3["Tekrar eden kod"] --> R3["Extract Function<br/>+ Move Function"]
    S4["Uzun parametre listesi"] --> R4["Introduce Parameter Object"]
    S5["Tekrarlayan switch/if zinciri"] --> R5["Replace Conditional<br/>with Polymorphism"]
    S6["Feature envy"] --> R6["Move Function"]
    S7["Sihirli sayı"] --> R7["Replace Magic Literal"]
    S8["Flag argüman"] --> R8["Remove Flag Argument"]
```

> **Not:** Bir koku, refactoring için bir **davettir**, emir değil. Örneğin bir "switch" kokusu, switch tek bir yerdeyse ve TypeScript exhaustive kontrolü ile korunuyorsa, büyük ihtimalle olduğu gibi kalmalıdır.

### 🪜 Successive Refinement (Ardışık İyileştirme): Args Örneği

Kitabın 14. bölümü, en öğretici bölümlerinden biridir. Martin, `Args` adında bir komut satırı argüman ayrıştırıcısının (ör. `-l -p 8080 -d /tmp` gibi argümanları okuyan) **evrimini** adım adım gösterir. Temel mesaj: **temiz kod bir seferde yazılmaz; önce çalışan bir taslak yazılır, sonra art arda küçük iyileştirmelerle temizlenir.**

Bölümün akışı kendi cümlelerimizle şöyledir:

1. Martin ilk olarak sadece boolean argümanları destekleyen bir sürüm yazar. Kod küçüktür ve gayet temizdir.
2. Sonra string argüman desteği ekler. Birkaç yeni alan ve `if` gelir. Sonra integer desteği ekler. Her ekleme "sadece birkaç satır" gibi görünür.
3. Bir noktada durur: kod çalışıyordur ama her yeni tür eklemek bir öncekinden daha zor hale gelmiştir. Yeni tür eklemek dosyanın birçok yerine dokunmayı gerektiriyordur.
4. Yeni özellik eklemeyi bırakır ve **refactoring'e** geçer. Elinde kapsamlı testler vardır.
5. Her argüman türünün davranışını kendi sınıfına ayıran bir `ArgumentMarshaler` soyutlaması ortaya çıkarır. Bunu yüzlerce küçük adımda yapar; her adımdan sonra tüm testler çalışmaya devam eder.
6. Sonuçta yeni bir tür eklemek, yeni bir sınıf eklemek ve onu kaydetmekten ibaret hale gelir.

```mermaid
stateDiagram-v2
    Clean: Temiz - sadece boolean
    Growing: Büyüyor
    Rotting: Çürüyor
    Stop: Dur
    Refactor: Refactor
    Extensible: Temiz ve genişletilebilir
    [*] --> Clean
    Clean --> Growing: + string, + integer
    Growing --> Rotting: her ekleme zorlaşıyor
    Rotting --> Stop: yeni özellik eklemeyi bırak
    Stop --> Refactor: testler hazır
    Refactor --> Refactor: küçük adım, testler yeşil
    Refactor --> Extensible: ArgumentMarshaler ayrıldı
    Extensible --> Extensible: yeni tür = yeni sınıf
```

Aynı fikrin TypeScript'te çok küçük bir karşılığı: her argüman türü kendi ayrıştırıcısına sahip ve yeni tür eklemek mevcut kodu değiştirmiyor.

```typescript
// Her şema karakteri bir tür ayrıştırıcısına karşılık gelir.
// Yeni tür = bu tabloya yeni bir satır.
type Parser = (raw: string | undefined) => unknown;

const parsers: Record<string, Parser> = {
  bool: () => true,
  string: (raw) => {
    if (raw === undefined) throw new ArgsError('missing string');
    return raw;
  },
  int: (raw) => {
    const n = Number(raw);
    if (!Number.isInteger(n)) throw new ArgsError(`bad int: ${raw}`);
    return n;
  },
};
```

Bölümden çıkan dersler:

- **"Önce dağınık yaz, sonra temizle" doğal bir süreçtir.** Martin bunu açıkça söyler: temiz kod yazmak için önce kirli kod yazıp sonra temizlersin.
- **Ama temizliği erteleme.** Çalışan kodu "çalışıyor" diye bırakmak, profesyonellikten uzaktır. Dağınıklık her eklemeyle katlanarak büyür.
- **Büyük "rewrite" yerine küçük, test korumalı adımlar.** Martin, sistemi bozmadan iyileştirmek için TDD disiplinini kullanır; her adımda sistem çalışır durumdadır.
- *The Pragmatic Programmer* kitabının **"broken windows"** benzetmesi de buraya uyar: ilk küçük dağınıklığa göz yummak, sonrakilere kapı açar.

> **Bağlantı:** Bu bölüm, [Emergent Design](#12--ortaya-çıkan-tasarım-emergent-design) (tasarım refactoring'le ortaya çıkar) fikrinin ve [Refactoring rehberindeki](refactoring-turkce.md) küçük adım disiplininin Clean Code'daki uygulamalı örneğidir.

### 🧠 Akılda Kalası Özet

> Koku = "burada bir sorun olabilir" sinyali. Her koku bir refactoring fırsatıdır ama her koku düzeltilmek zorunda değildir.
> Temiz kod bir seferde yazılmaz: çalıştır, testle güvenceye al, küçük adımlarla temizle.

---

## 15. 🥊 Eleştiriler ve Modern Bakış

Clean Code, yayımlandığı 2008'den beri en çok önerilen programlama kitaplarından biri oldu. Son yıllarda ise aynı ölçüde eleştirildi. Bu eleştirileri bilmek, kitabı daha iyi kullanmanı sağlar. Aşağıda en önemli tartışmaları, tarafların görüşleriyle birlikte özetliyoruz.

### Ousterhout ve Martin Tartışması (2024-2025) 🎙️

John Ousterhout (Stanford profesörü, *A Philosophy of Software Design* kitabının yazarı, 2018; 2. baskı 2021) ve Robert Martin, birkaç ay boyunca yazılı olarak tartıştılar ve bu tartışmayı 2025'in başında [GitHub'da yayımladılar](https://github.com/johnousterhout/aposd-vs-clean-code). Tartışmanın ana başlıkları:

| Konu | Martin | Ousterhout |
|---|---|---|
| **Fonksiyon uzunluğu** | Küçük fonksiyonlar, her biri tek iş yapar ve isimleriyle belgelenir. | Clean Code fonksiyonun "fazla kısa" olabileceğini hiç söylemiyor. Aşırı bölmek karmaşıklığı arayüzlere taşır; birbirini okumadan anlaşılamayan fonksiyonlar (conjoined methods) ortaya çıkar. |
| **Yorumlar** | Önce kodu anlaşılır yap; yorumlar zamanla yalan söyler. | Arayüz yorumları (ne yapar, ne garanti eder) kodda ifade edilemez ve soyutlamanın parçasıdır. |
| **Asal sayı örneği** | Kitaptaki `PrimeGenerator` refactoring'i, küçük sınıflar ve metotlarla daha anlaşılır. | Kitaptaki versiyon zor anlaşılıyor; kendi yeniden yazdığı versiyonu sunuyor. Martin'in tartışma sırasında bu versiyonu metotlara bölerek yeniden düzenlemesi ise, Ousterhout'un ölçümüne göre kodu 3-4 kat yavaşlatıyor. |
| **TDD** | Disiplin tasarımı iyileştirir. | Çok küçük adımlar taktiksel düşünmeye iter; testleri bir soyutlama parçası tamamlandığında yazmayı tercih eder. |

Ousterhout'un çerçevesini anlamak için iki kavram önemli:

- **Derin modül (deep module):** Basit bir arayüzün arkasında çok iş yapan modül. Örnek: Unix dosya API'si (`open`, `read`, `write`, `close`); beş fonksiyonun arkasında disk, önbellek, izinler, dosya sistemleri saklanır.
- **Sığ modül (shallow module):** Arayüzü neredeyse yaptığı iş kadar karmaşık olan modül. Çok sayıda 2-3 satırlık fonksiyon ve "her şey için bir sınıf" sistemleri genellikle sığ modüllerle doludur.

```mermaid
flowchart LR
    subgraph DEEP["Derin modül"]
        direction TB
        DI["Arayüz: küçük<br/>open · read · write · close"]
        DB["Implementasyon: büyük<br/>önbellek · disk · izin · FS"]
        DI --> DB
    end
    subgraph SHALLOW["Sığ modül"]
        direction TB
        SI["Arayüz: büyük<br/>12 metot, 8 parametre tipi"]
        SB["Implementasyon: küçük<br/>her metot 2 satır delegasyon"]
        SI --> SB
    end
```

**Bu tartışmadan ne çıkarmalı?** İki yaklaşım çoğu zaman aynı yöne bakar (anlaşılır isimler, tekrarsızlık, iyi test). Ayrıldıkları yer **ölçü**dür. Martin'in kuralları, büyük ve dağınık kodu parçalamak için güçlü bir başlangıç noktasıdır. Ousterhout'un "derinlik" kavramı ise **ne zaman durmak gerektiğini** söyler: bir parçayı çıkardığında okuyucunun anlaması gereken toplam şey azalmıyorsa, çıkarmak işe yaramamıştır.

### DRY ve Yanlış Soyutlama 🔁

- **Sandi Metz, ["The Wrong Abstraction"](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) (2016):** Erken yapılan bir soyutlama, sonraki ihtiyaçları karşılamak için parametreler ve koşullarla şişer. Bu durumda doğru hamle, soyutlamayı geri açıp (inline edip) tekrarı geçici olarak geri getirmek, sonra doğru soyutlamayı aramaktır.
- **Dan Abramov, ["Goodbye, Clean Code"](https://overreacted.io/goodbye-clean-code/) (2020):** Bir iş arkadaşının kodundaki tekrarı, ona sormadan "temizleyip" bir soyutlamaya çevirdiğini anlatır. Bu değişiklik geri alınmıştır. Abramov'un vardığı sonuçlar: temiz kod bir hedef değil; tekrarı kaldırmak, kodu değiştirilebilirlik açısından daha kötü hale getirebilir ve ekip arkadaşının kodunu habersizce yeniden yazmak güveni zedeler.

### Örneklerin Kalitesi 📕

- **qntm, ["It's probably time to stop recommending Clean Code"](https://qntm.org/clean) (2020):** Yazar, kitabın genel tavsiyelerinin bir kısmına katılsa da **örnek kodların** çoğunun kötü olduğunu savunur. Eleştirilerinden biri: kitaptaki bazı refactoring'ler, argümanları sınıf alanlarına taşıyarak argümansız metotlar elde ediyor; bu da metotları gizli durum (state) üzerinden iletişim kurmaya, yani tam da kitabın uyardığı yan etkilere itiyor. Yazara göre yeni başlayanlar, kuralların hangisini ne zaman uygulayacaklarını ayırt etmeden bu örnekleri taklit ediyor.

### Performans 🏎️

- **Casey Muratori, ["Clean" Code, Horrible Performance](https://www.computerenhance.com/p/clean-code-horrible-performance) (2023):** Oyun motoru geliştirme geçmişi olan Muratori, şekillerin alanını hesaplayan basit bir C++ örneğinde, Clean Code'un "switch yerine polimorfizm" tavsiyesine uyan versiyonu, switch kullanan ve tablo kullanan versiyonlarla karşılaştırır. Ölçümlerinde switch versiyonu yaklaşık 1,5 kat, tablo tabanlı versiyon yaklaşık 10 kat hızlıdır; örneğe yeni bir özellik eklendiğinde fark 15 katı geçer.
- **Bağlam:** Bu fark, CPU'nun asıl işi yaptığı **sıcak döngüler** (oyunlar, sayısal hesaplama, veri işleme) için önemlidir. Çoğu web backend'inde süre, veritabanı ve ağ beklemelerinde harcanır; orada sanal çağrı maliyeti ölçülemez kadar küçüktür. Asıl ders: "temiz" kuralları performans kritik kodda **ölçmeden** uygulama; ve tersine, performans gerekmeyen kodda okunabilirliği mikro optimizasyona feda etme.

### Clean Code'un İkinci Baskısı (2025) 📘

Martin, kitabın ikinci baskısını Eylül 2025'te yayımladı. Yayıncının tanıtımına göre bu baskıda test disiplinleri, tasarım ve mimari ilkeleri genişletilmiş; Java'nın yanında Python, Go, Ruby, Clojure, JavaScript ve C gibi dillerden de örnekler var; yapay zekâ ve LLM'ler üzerine bir bölüm ve zanaatkârlık (craftsmanship) üzerine yeni bölümler eklenmiş. İkinci baskının yukarıdaki eleştirilere nasıl cevap verdiğini değerlendirmek için kitabın kendisini okumak gerekir; bu rehber, büyük ölçüde ilk baskının içeriğine dayanır.

### Gerçek Dünyadan Olaylar

Aşağıdaki olaylar sık sık "clean code" tartışmalarında örnek olarak verilir. Her birinde asıl dersin ne olduğuna dikkat et; hepsi doğrudan "temiz kod" dersi değildir.

| Olay | Ne oldu? | Asıl ders |
|---|---|---|
| **Knight Capital (1 Ağustos 2012)** | Yeni bir özellik için, yıllardır kullanılmayan eski bir işlevin ("Power Peg") bayrağı yeniden kullanıldı. Deploy sekiz sunucudan birinde yapılmadı; o sunucu eski kodu çalıştırıp yaklaşık 45 dakikada milyonlarca istenmeyen emir gönderdi. Şirket yaklaşık 440 milyon dolar zarar etti (SEC'in sonraki raporu 460 milyon doların üzerinde diyor). Şirket batmadı; birkaç gün içinde yatırımcılardan acil sermaye aldı ve 2013'te Getco ile birleşti. | **Ölü kodu silmek**, eski bayrakları yeniden kullanmamak ve deploy sürecini otomatik + doğrulanabilir yapmak. |
| **left-pad (Mart 2016)** | 11 satırlık `left-pad` paketi npm'den kaldırıldı; ona dolaylı bağımlı olan binlerce projenin (Babel, React gibi araçların kurulumları dahil) build'i kırıldı. npm paketi geri yükledi ve paket kaldırma politikasını değiştirdi. | Bu olayda **wrapper yazmak işe yaramazdı**; paket zaten indirilemiyordu. Asıl ders: bağımlılıkları lockfile ile sabitlemek, kritik bağımlılıkları bir kayıt/aynada (registry mirror) tutmak ve gereksiz küçük bağımlılıklardan kaçınmak. |
| **Cloudflare (2 Temmuz 2019)** | WAF'a eklenen yeni bir kural, aşırı geri izlemeye (catastrophic backtracking) giren bir regex içeriyordu. Kural tüm dünyaya aynı anda dağıtıldı; HTTP trafiğini işleyen CPU'lar doldu ve Cloudflare üzerinden sunulan siteler yaklaşık yarım saat 502 hatası verdi. | Kademeli dağıtım (staged rollout), çalışma süresi garantili regex motorları ve kaynak kullanımı limitleri. [Cloudflare'in olay raporu](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/) bu dersleri ayrıntılı anlatır. |

### Yapay Zekâ Çağında Clean Code 🤖

Kod asistanları artık kodun önemli bir kısmını yazıyor. Bu, Clean Code ilkelerini önemsiz yapmaz; aksine rollerini değiştirir:

1. **Review edilmesi gereken kod miktarı artıyor.** Asistanın ürettiği kod çoğu zaman çalışır ama mutlu yola (happy path) odaklanır, hata yönetimi eksik olabilir, isimleri tutarsız olabilir, projede zaten var olan bir yardımcıyı yeniden yazabilir. Bunu fark etmek için iyi kodun neye benzediğini bilmek gerekir.
2. **İyi isimler ve küçük, net modüller, asistanın da işini kolaylaştırır.** Bağlamı anlaşılır bir kod tabanında asistanın doğru yeri bulup doğru değişikliği yapma ihtimali artar.
3. **Testler, üretilen kodun güvenlik ağıdır.** Asistanın yazdığı testler bazen implementasyonun kendisini tekrar eder (davranışı değil, iç detayı test eder) veya her şeyi mock'lar. F.I.R.S.T. ve "test başına tek kavram" ilkeleri, bu testleri değerlendirmek için iyi bir kontrol listesidir.
4. **İstek yazarken de aynı ilkeler geçerli.** "Bu fonksiyonu tek bir soyutlama seviyesinde tut, hata durumlarını tipli hatalarla ifade et, sihirli sayıları isimli sabitlere çevir" gibi net talimatlar, daha iyi sonuç verir.

### Ustalaşma Yolu 🛤️

```mermaid
flowchart TD
    A["🟢 Başlangıç<br/>'Çalışıyor mu? Tamam.'"] --> B["🟡 Farkındalık<br/>'Bunu 3 ay sonra anlayabilir miyim?'"]
    B --> C["🟠 Pratik<br/>İsimleri düzeltiyor, fonksiyonları bölüyor,<br/>testlerle güvenceye alıyor"]
    C --> D["🔴 İçselleştirme<br/>Temiz yazmak bir refleks"]
    D --> E["⭐ Muhakeme<br/>Kuralın neden var olduğunu bilir;<br/>ne zaman esneteceğini ölçerek karar verir"]
```

### Aşırıya Kaçıldığında ⚠️

| Kural | Aşırıya kaçmış hali | Daha dengeli hali |
|---|---|---|
| **Kısa fonksiyon** | Her 3 satırı ayrı fonksiyona çıkarmak; okuyucu akışı takip etmek için 10 fonksiyon arasında gidip geliyor | Tek soyutlama seviyesi ve tek başına anlaşılabilirlik; satır sayısı ikincil |
| **Anlamlı isim** | Spring'deki `AbstractSingletonProxyFactoryBean` gibi uzun ve kalıp yığını isimler | İsim uzunluğu kapsamla orantılı; dar kapsamda kısa isim yeterli |
| **Yorum yazma** | "Kod kendini anlatır" deyip hiç yorum yazmamak | "Ne" için isim, "neden" ve sözleşme için yorum |
| **Tek sorumluluk** | Her sınıf tek metot; sınıf patlaması | SRP = tek aktöre karşı sorumluluk; "tek bir şey yapmak" değil |
| **Flag argüman yok** | Küçük bir varyasyon için tüm fonksiyonu ikiye kopyalamak | Davranışlar gerçekten farklıysa böl; küçük varyasyonsa isimli seçenek |
| **DRY** | Benzer görünen her şeyi hemen birleştirmek | Aynı nedenle değişiyorlarsa birleştir; emin değilsen üçüncü tekrarı bekle |
| **OCP** | Her `if` için strateji arayüzü | Gerçekten değişen eksen belli olduğunda soyutla |

> **Özet:** Clean Code'un kuralları bir **başlangıç noktasıdır**. Her kuralın arkasında bir amaç var: okuyucunun aklında tutması gereken şeyi azaltmak ve kodu güvenle değiştirebilmek. Bir kuralı uygulamak bu amaca hizmet etmiyorsa, kuralı değil amacı izle.

---

## 16. 🎬 Son Sözler

### Kitabın Özeti: 10 Ana Fikir 🏆

| # | Fikir | Bir cümlede |
|---|---|---|
| 1 | **Anlamlı isimlendirme** | İsim, neden var olduğunu ve nasıl kullanıldığını anlatmalı. |
| 2 | **Odaklı fonksiyonlar** | Tek bir soyutlama seviyesinde, tek bir iş, gizli yan etki yok. |
| 3 | **Yorumların doğru kullanımı** | "Ne" için kod, "neden" ve sözleşme için yorum. |
| 4 | **Tutarlı formatlama** | Takım kuralı, araçla otomatikleştirilmiş. |
| 5 | **Nesneler ve veri yapıları** | İkisi farklı araçlar; neyin sık değiştiğine göre seç. |
| 6 | **Hata yönetimi** | Tipli hatalar, tek bir yerde standart yanıt, istemciye iç detay yok. |
| 7 | **Sınırlar** | Dış dünyaya bağımlılığı az sayıda adaptörde topla. |
| 8 | **Temiz testler** | Test kodu, production kodu kadar önemli; F.I.R.S.T. |
| 9 | **Sınıflar ve sistemler** | Tek aktöre karşı sorumluluk; kurulum ve kullanım ayrı. |
| 10 | **Sürekli iyileştirme** | Boy Scout kuralı: dokunduğun yeri biraz daha temiz bırak. |

### Okuma Önerileri 📚

- **John Ousterhout — *A Philosophy of Software Design*:** Karmaşıklığı ve modül derinliğini merkeze alır; Clean Code'u en iyi dengeleyen kitap.
- **Martin Fowler — *Refactoring* (2. baskı, 2018):** Kokuları ve onları gideren küçük adımları sistematik olarak anlatır; örnekleri JavaScript ile.
- **Steve McConnell — *Code Complete* (2. baskı):** Kod yazımının neredeyse her yönünü, araştırmalara dayanarak ele alır.
- **Kent Beck — *Tidy First?* (2023):** Küçük temizlik adımlarının ne zaman ve neden yapılacağını, ekonomik bir bakışla anlatır.

### Son Söz 🎤

Clean Code'un en kalıcı fikri, belirli bir satır sayısı ya da yorum kuralı değil, şu tutumdur: **kod, onu sonra okuyacak insanlar için yazılır** ve o insan büyük ihtimalle birkaç ay sonraki sensin. Kuralları bu amaca hizmet ettikleri sürece uygula; etmedikleri yerde, nedenini bilerek esnet.

---

> 📖 **Sonraki kitap önerisi:** "A Philosophy of Software Design" — John Ousterhout
> Clean Code'un kurallarının hangi probleme cevap verdiğini ve nerede durmak gerektiğini anlamak için.
