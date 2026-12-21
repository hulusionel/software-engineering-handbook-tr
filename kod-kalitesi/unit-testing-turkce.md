# 🧪 Unit Testing — Principles, Practices, and Patterns — Türkçe Kapsamlı Rehber

> **Kitap:** Vladimir Khorikov, *Unit Testing: Principles, Practices, and
> Patterns*, Manning, Ocak 2020 (304 sayfa). Kitabın örnekleri C# ile yazılmış;
> fikirler dilden bağımsız. Khorikov, kitaptaki konuların çoğunu
> [Enterprise Craftsmanship](https://enterprisecraftsmanship.com/) blogunda da
> tartışıyor.

Bu rehber kitabın çevirisi değil. Kitabın fikirlerini kendi örneklerimizle,
TypeScript (Node 24) üzerinden anlatıyor. Unit test örnekleri Node'un yerleşik
test runner'ı (`node:test` + `node:assert/strict`) ile, integration test
örnekleri gerçek veritabanını Docker içinde ayağa kaldıran
[Testcontainers](https://node.testcontainers.org/) ile yazıldı. Kitaptan yalnızca
kısa alıntılar var; geri kalanı yorum ve açıklama. Kitapta olmayan ama konuyu
tamamlayan kısımlar (mutation testing, sektörden örnekler, yapay zeka) ayrıca
belirtiliyor.

Kitabın çoğu test kitabından farkı şu: "daha çok test yaz" demiyor. Bir testin
**değerini** ölçmek için bir çerçeve kuruyor ve o çerçeveyle hangi testlerin
yazılmaya değmediğini, hangi testlerin zarar verdiğini gösteriyor. Rehberi
okurken aklında tutman gereken dört fikir:

1. Testin amacı projenin **sürdürülebilir büyümesi**. Bug yakalamak bunun bir
   parçası, tamamı değil.
2. Her testin bir **değeri** ve bir **maliyeti** var. Değeri maliyetinden az olan
   test, test takımına yük olur.
3. Test, kodun **gözlemlenebilir davranışını** doğrulamalı; o davranışın nasıl
   üretildiğini (implementation detail) değil.
4. Mock bir araç, varsayılan değil. Sadece başka sistemlerin gözlemlediği
   **unmanaged** bağımlılıklarda (mesaj kuyruğu, SMTP, üçüncü taraf API) kullanılır.
   Kendi veritabanın gibi **managed** bağımlılıkları integration testlerde
   gerçeğiyle kullanırsın.

---

## 📖 Bu Rehberde

1. [Unit Testing'in Amacı](#1--unit-testingin-amacı)
2. [Unit Test Nedir? Classical ve London Okulları](#2--unit-test-nedir-classical-ve-london-okulları)
3. [Bir Unit Test'in Anatomisi](#3--bir-unit-testin-anatomisi)
4. [Dört Sütun: Bir Testin Değerini Ölçmek](#4--dört-sütun-bir-testin-değerini-ölçmek)
5. [Mock'lar ve Test Kırılganlığı](#5--mocklar-ve-test-kırılganlığı)
6. [Unit Testing Stilleri ve Functional Architecture](#6--unit-testing-stilleri-ve-functional-architecture)
7. [Değerli Testlere Doğru Refactoring](#7--değerli-testlere-doğru-refactoring)
8. [Integration Testing Neden Gerekli?](#8--integration-testing-neden-gerekli)
9. [Mocking Best Practices](#9--mocking-best-practices)
10. [Veritabanını Test Etmek](#10--veritabanını-test-etmek)
11. [Unit Testing Anti-Pattern'leri](#11--unit-testing-anti-patternleri)
12. [Coverage ve Mutation Testing](#12--coverage-ve-mutation-testing)
13. [Sektörden Örnekler](#13--sektörden-örnekler)
14. [Yapay Zeka Çağında Unit Testing](#14--yapay-zeka-çağında-unit-testing)
15. [Özet, Kontrol Listesi ve Kaynaklar](#15--özet-kontrol-listesi-ve-kaynaklar)

Kitabın kendi yapısı dört kısım, on bir bölüm. Rehberin 1–11. bölümleri kitabın
bölümlerini aynı sırayla izliyor:

| Kısım | Kitap bölümü | Bu rehberde |
|---|---|---|
| 1. The bigger picture | 1. The goal of unit testing | Bölüm 1 |
| | 2. What is a unit test? | Bölüm 2 |
| | 3. The anatomy of a unit test | Bölüm 3 |
| 2. Making your tests work for you | 4. The four pillars of a good unit test | Bölüm 4 |
| | 5. Mocks and test fragility | Bölüm 5 |
| | 6. Styles of unit testing | Bölüm 6 |
| | 7. Refactoring toward valuable unit tests | Bölüm 7 |
| 3. Integration testing | 8. Why integration testing? | Bölüm 8 |
| | 9. Mocking best practices | Bölüm 9 |
| | 10. Testing the database | Bölüm 10 |
| 4. Unit testing anti-patterns | 11. Unit testing anti-patterns | Bölüm 11 |

---

## 1. 🎯 Unit Testing'in Amacı

### Testler neden var?

Sorulduğunda çoğu geliştirici "bug bulmak için" der. Khorikov daha geniş bir
cevap veriyor: unit testing'in amacı yazılım projesinin **sürdürülebilir
büyümesini** sağlamak (*"enable sustainable growth of the software project"*).

Bunun ne demek olduğunu bir projenin zaman içindeki hızına bakarak görebilirsin.
Testsiz bir projede başlangıç hızlıdır: yazacak test yok, kurulacak altyapı yok.
Kod büyüdükçe her değişiklik daha önce çalışan bir şeyi bozma riski taşır. Bu
riski yönetmenin tek yolu elle kontrol etmektir; o da yavaştır ve eksik kalır.
Sonunda ekip zamanının çoğunu yeni özelliğe değil, regresyon kovalamaya harcar.

```
Geliştirme hızı
  │
  │ ●  ●
  │       ●   ●                         ○ ○ ○ ○ ○ ○ ○  ← iyi testlerle
  │  ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○
  │               ●   ●
  │                       ●   ●
  │                               ●   ●   ●  ← testsiz (ya da kötü testlerle)
  └────────────────────────────────────────────→ Zaman
```

Bu eğrinin altında yatan mekanizma şu: kod tabanı büyüdükçe **entropi** (düzensizlik)
artar. Entropiyi azaltmak için sürekli temizlik, yani refactoring gerekir. Testler
olmadan refactoring yapmak kodu değiştirip umut etmektir. Testler bu yüzden bir
güvenlik ağı: yeni özellik eklerken ve kodu yeniden düzenlerken mevcut davranışın
bozulmadığını söylerler.

### Kötü testler de hızı düşürür

Testlerin varlığı yetmez. Kötü yazılmış testler de bu eğriyi aşağı çeker, sadece
daha yavaş. Kötü bir test takımının belirtileri tanıdıktır:

- Kodun davranışını değiştirmeyen bir refactoring'de onlarca test kırılır.
- Kırılan testleri düzeltmek, asıl değişiklikten uzun sürer.
- Ekip kırmızı testlere alışır; `skip` eklemeye, testleri silmeye başlar.
- Testler geçiyor ama ekip yine de deploy'dan korkuyor.

Khorikov bu yüzden testlerin **varlık** (asset) değil, **yükümlülük**
(liability) olduğunu hatırlatıyor. Kod ne kadar çoksa bakımı o kadar pahalıdır;
test kodu da koddur. Her testin bir maliyeti var:

| Maliyet | Ne zaman ödenir |
|---|---|
| Refactoring sırasında testi de değiştirmek | Kod her yeniden düzenlendiğinde |
| Testi her kod değişikliğinde çalıştırmak | CI ve lokal geliştirme döngüsünde |
| Yanlış alarmla uğraşmak | Test sebepsiz kırıldığında |
| Testin ne doğruladığını anlamak için okumak | Test kırıldığında ya da kod değiştiğinde |

Bir testin değeri, yakaladığı regresyonlar ve verdiği güven. Bu değer
maliyetini karşılamıyorsa test takımında kalmamalı. "Az ama değerli test, çok
ama değersiz testten iyidir" fikri buradan gelir.

### Coverage başarıyı ölçer mi?

Kitabın birinci bölümünün ikinci yarısı coverage metriklerine ayrılmış. Khorikov'un
özeti şu: coverage iyi bir **negatif gösterge**, kötü bir **pozitif gösterge**.
%10 coverage, test takımının yetersiz olduğunu kesin olarak söyler. %90 coverage
ise testlerin iyi olduğunu söylemez. Detayları [Bölüm 12](#12--coverage-ve-mutation-testing)'de.

### Başarılı bir test takımının özellikleri

Khorikov başarılı bir test takımını üç özellikle tanımlıyor:

1. **Geliştirme döngüsüne entegre.** Testler her kod değişikliğinde, tercihen
   otomatik olarak çalışır. Çalıştırılmayan test yoktur.
2. **Kod tabanının en önemli kısımlarını hedefler.** Bu, iş mantığının yaşadığı
   **domain model**dir. Altyapı kodu, harici servis entegrasyonları ve
   bileşenleri birbirine bağlayan "yapıştırıcı" kod daha az önemlidir.
3. **En düşük bakım maliyetiyle en yüksek değeri verir.** Bunun için hem değerli
   testleri tanıyabilmek hem de değerli testler yazabilmek gerekir. Kitabın geri
   kalanı bu ikisini öğretiyor.

```mermaid
flowchart LR
    A["Kod değişikliği"] --> B["Test takımı çalışır"]
    B --> C{"Kırmızı mı?"}
    C -- "Evet, gerçek hata" --> D["Regresyon yakalandı"]
    C -- "Evet, yanlış alarm" --> E["Güven azalır, maliyet artar"]
    C -- "Hayır" --> F["Güvenle merge"]
    D --> F
    E -.-> G["Ekip testleri görmezden gelmeye başlar"]
```

---

## 2. 🔬 Unit Test Nedir? Classical ve London Okulları

### Üç özellik

Khorikov unit test'i üç özellikle tanımlıyor. Bir unit test:

1. küçük bir kod parçasını (bir **unit**'i) doğrular,
2. bunu **hızlı** yapar,
3. bunu **izole** biçimde yapar.

İlk iki madde tartışmasızdır. Test dünyasını ikiye bölen, üçüncü maddedeki
"izole" kelimesinin nasıl yorumlandığıdır. Bu ayrım iki okul doğurdu:

- **London okulu** (mockist): adını Londra'daki XP topluluğundan alıyor. Steve
  Freeman ve Nat Pryce'ın *Growing Object-Oriented Software, Guided by Tests*
  (2009) kitabı bu yaklaşımın referansı.
- **Classical okul** (classicist, Detroit okulu da denir): Kent Beck'in
  *Test-Driven Development: By Example* (2002) kitabındaki ilk TDD yaklaşımı.
  "Classical" denmesinin sebebi, unit testing'e herkesin başlangıçta bu şekilde
  yaklaşmış olması.

Martin Fowler'ın [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
makalesi bu iki yaklaşımı "classicist" ve "mockist" adlarıyla karşılaştıran ilk
yaygın metinlerden biri.

### Bağımlılık türleri

Okulları ayırt edebilmek için önce bağımlılıkları sınıflandırmak gerekiyor:

- **Shared dependency** (paylaşılan): testler arasında paylaşılan ve bir testin
  diğerinin sonucunu etkilemesine yol açabilen bağımlılık. Statik, değiştirilebilir
  bir alan; bir veritabanı; dosya sistemi.
- **Private dependency** (özel): paylaşılmayan bağımlılık. Her test kendi
  örneğini oluşturur.
- **Out-of-process dependency** (süreç dışı): uygulamanın çalıştığı process'in
  dışında koşan bağımlılık. Veritabanı, mesaj kuyruğu, SMTP sunucusu.
- **Value object** (değer nesnesi): değiştirilemeyen (immutable), kimliği
  değil değeri önemli olan nesne. `Money`, `Email`, `DateRange` gibi.

```mermaid
flowchart TD
    D["Bağımlılık"] --> S["Shared"]
    D --> P["Private"]
    P --> M["Mutable collaborator<br/>(ör. Cart, Inventory)"]
    P --> V["Value object, immutable<br/>(ör. Money, Email)"]
    D --> O["Out-of-process"]
    O --> OS["Hem shared hem out-of-process<br/>(ör. veritabanı)"]
    O --> ON["Out-of-process ama shared değil<br/>(ör. her test için yeni<br/>Docker container'ı, read-only API)"]
```

Çoğu out-of-process bağımlılık aynı zamanda shared'dır (tek bir test veritabanını
bütün testler kullanır). Ama ikisi aynı şey değil: her test için ayrı bir container
açarsan veritabanı out-of-process olur ama shared olmaz. Pratikte bu çok yavaş
olduğu için nadiren yapılır.

### Okullar neyi izole ediyor?

| | London okulu | Classical okul |
|---|---|---|
| İzole edilen | **Unit'ler** birbirinden | **Testler** birbirinden |
| Unit nedir? | Bir sınıf | Bir sınıf ya da birlikte çalışan sınıflar; ölçü **davranış birimi** |
| Test double kullanılan yer | Immutable olanlar dışında **tüm** bağımlılıklar | Sadece **shared** bağımlılıklar |

London okuluna göre test edilen sınıfın (SUT, *system under test*) tüm
collaborator'ları test double ile değiştirilir; böylece test kırıldığında hatanın
yeri kesin olarak o sınıftır. Classical okula göre ise sorun sınıfların birbirine
bağlı olması değil, **testlerin** birbirini etkilemesidir. Testler paralel ya da
sırayla, hangi sırada çalışırsa çalışsın sonuçları değişmemeli. Bu yüzden sadece
testleri birbirine bağlayabilecek shared bağımlılıklar değiştirilir.

```mermaid
flowchart LR
    subgraph LONDON["London: unit = sınıf"]
        LT["Test"] --> LS["OrderService (SUT)"]
        LS --> LM1["mock: Inventory"]
        LS --> LM2["mock: PriceCalculator"]
        LS --> LM3["mock: OrderRepository"]
    end
    subgraph CLASSICAL["Classical: unit = davranış"]
        CT["Test"] --> CS["OrderService (SUT)"]
        CS --> CR1["gerçek Inventory"]
        CS --> CR2["gerçek PriceCalculator"]
        CS --> CF["test double: veritabanı<br/>(shared bağımlılık)"]
    end
```

### Aynı davranış, iki farklı test

Elimizde bir sepet ve bir stok sınıfı olsun. Sepetten sipariş oluştururken
stoktan düşülüyor; stok yetmiyorsa sipariş reddediliyor.

```typescript
// src/inventory.ts
export class Inventory {
  readonly #stock = new Map<string, number>();

  add(sku: string, quantity: number): void {
    this.#stock.set(sku, this.available(sku) + quantity);
  }

  available(sku: string): number {
    return this.#stock.get(sku) ?? 0;
  }

  hasEnough(sku: string, quantity: number): boolean {
    return this.available(sku) >= quantity;
  }

  remove(sku: string, quantity: number): void {
    if (!this.hasEnough(sku, quantity)) {
      throw new Error(`insufficient stock: ${sku}`);
    }
    this.#stock.set(sku, this.available(sku) - quantity);
  }
}

// src/checkout.ts
export type PurchaseResult = { ok: true } | { ok: false; reason: string };

export function purchase(
  inventory: Inventory,
  sku: string,
  quantity: number,
): PurchaseResult {
  if (!inventory.hasEnough(sku, quantity)) {
    return { ok: false, reason: 'insufficient_stock' };
  }
  inventory.remove(sku, quantity);
  return { ok: true };
}
```

**Classical** testte `Inventory`'nin gerçek örneği kullanılır ve sonuç, stoğun
son durumu üzerinden doğrulanır:

```typescript
// test/checkout.test.ts — classical
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { Inventory } from '../src/inventory.ts';
import { purchase } from '../src/checkout.ts';

test('purchase succeeds and reduces stock when enough is available', () => {
  const inventory = new Inventory();
  inventory.add('kalem', 10);

  const result = purchase(inventory, 'kalem', 3);

  assert.deepEqual(result, { ok: true });
  assert.equal(inventory.available('kalem'), 7);
});

test('purchase fails and keeps stock when not enough is available', () => {
  const inventory = new Inventory();
  inventory.add('kalem', 2);

  const result = purchase(inventory, 'kalem', 3);

  assert.deepEqual(result, { ok: false, reason: 'insufficient_stock' });
  assert.equal(inventory.available('kalem'), 2);
});
```

**London** testinde `Inventory` bir test double ile değiştirilir ve SUT'un
`Inventory`'yi **nasıl çağırdığı** doğrulanır:

```typescript
// test/checkout.london.test.ts — London tarzı
import { test, mock } from 'node:test';
import assert from 'node:assert/strict';
import type { Inventory } from '../src/inventory.ts';
import { purchase } from '../src/checkout.ts';

test('purchase removes stock when enough is available', () => {
  const hasEnough = mock.fn(() => true);
  const remove = mock.fn();
  const inventory = { hasEnough, remove } as unknown as Inventory;

  const result = purchase(inventory, 'kalem', 3);

  assert.deepEqual(result, { ok: true });
  assert.equal(remove.mock.callCount(), 1);
  assert.deepEqual(remove.mock.calls[0]?.arguments, ['kalem', 3]);
});
```

İkinci testin ne kadar şeyi "bildiğine" dikkat et: `purchase`'ın önce
`hasEnough`'u, sonra `remove`'u çağırdığını biliyor. Yarın `purchase`'ı
`hasEnough` çağırmadan doğrudan `remove` çağırıp hatayı yakalayacak şekilde
değiştirirsen davranış aynı kalır, ama London testi kırılır. `as unknown as`
cast'i de ayrı bir uyarı: test double gerçek tipin sadece bir parçasını taklit
ediyor ve derleyici bunu artık kontrol edemiyor.

### London okulunun avantajları ve Khorikov'un cevabı

London okulunun öne sürdüğü üç avantaj var. Khorikov her birini tartışıyor:

| London'ın iddiası | Khorikov'un karşı argümanı |
|---|---|
| **Granülerlik:** her test tek bir sınıfı kontrol eder. | Testler kod birimlerini değil, **davranış birimlerini** doğrulamalı. Bir davranış birden fazla sınıfa yayılabilir. "Bir test = bir sınıf" hedefi testleri iş açısından anlamsız parçalara böler. |
| **Büyük bağımlılık grafiklerini test etmek kolaylaşır.** | Sınıf grafiği o kadar büyükse test etmenin zorluğu bir **tasarım sorununa** işaret eder. Mock'larla bu sorunu gizlemek, belirtiyi bastırmaktır. |
| **Test kırıldığında hatanın yeri kesin bellidir.** | Classical okulda bir hata birden fazla testi kırabilir, doğru. Ama testleri her değişiklikte çalıştırıyorsan hatanın son değişiklikte olduğunu zaten bilirsin. Kırılan testlerin dağılımı da hatanın ne kadar önemli olduğunu gösterir. |

Khorikov'a göre okullar arasındaki asıl fark şu: London okulu testleri
**implementation detail'e** bağlar. Test, SUT'un collaborator'larıyla nasıl
konuştuğunu doğruladığı için, konuşma biçimi değiştiğinde kırılır. Bu
**over-specification** sorunu, kitabın bir sonraki kısmının (Bölüm 5) ana konusu.
Khorikov kitap boyunca classical okulu tercih ediyor.

TDD açısından da fark var: London okulu genelde **outside-in** TDD'ye götürür
(önce dış katmanın testini yazıp, beklenen collaborator'ları mock'larla tanımlarsın).
Classical okul ise genelde **inside-out** ilerler: önce domain model, sonra
üstündeki katmanlar.

### Integration test ve end-to-end test

Bu tanımlardan sonra integration test'in tanımı kolaylaşıyor: unit test
kriterlerinden **en az birini** karşılamayan her test bir integration testtir.
Pratikte bu, shared ya da out-of-process bir bağımlılığa (veritabanı, mesaj kuyruğu)
gerçekten dokunan, ya da birden fazla ekibin geliştirdiği kodu birlikte doğrulayan
test demek.

End-to-end test, integration testin bir alt kümesi. Khorikov'un ayrımı derecesel:
integration test bir ya da iki out-of-process bağımlılıkla çalışır,
end-to-end test ise bağımlılıkların tamamıyla ya da çoğuyla. Örneğin veritabanı ve
dosya sistemi gerçek, ödeme sağlayıcısı mock'lu bir test integration testtir;
uygulamayı kullanıcı gözünden (HTTP ya da UI üzerinden), ödeme sağlayıcısının test
ortamı dahil her şeyle çalıştıran test end-to-end'dir.

---

## 3. 🧩 Bir Unit Test'in Anatomisi

### AAA: Arrange, Act, Assert

Her test üç kısımdan oluşur:

- **Arrange:** SUT'u ve bağımlılıklarını istenen duruma getir.
- **Act:** SUT üzerinde test edilen davranışı tetikle, varsa çıktıyı al.
- **Assert:** sonucu doğrula. Sonuç bir dönüş değeri, SUT'un ya da
  collaborator'larının son durumu, ya da SUT'un collaborator'larına yaptığı çağrılar
  olabilir.

BDD'deki **Given-When-Then** aynı yapının, programcı olmayanların da okuyabileceği
biçimde adlandırılmış hâli.

```mermaid
flowchart LR
    A["Arrange<br/>SUT ve bağımlılıkları<br/>hazırla"] --> B["Act<br/>tek bir davranışı<br/>tetikle"]
    B --> C["Assert<br/>dönüş değeri, son durum<br/>ya da dış çağrı"]
```

```typescript
// test/shipping.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { shippingFee } from '../src/shipping.ts';

test('orders of 500 TL or more ship for free', () => {
  // Arrange
  const order = { totalKurus: 50_000, weightGrams: 2_000 };

  // Act
  const fee = shippingFee(order);

  // Assert
  assert.equal(fee, 0);
});
```

Para tutarlarının kuruş cinsinden tamsayı olduğuna dikkat et. `0.1 + 0.2`'nin
`0.30000000000000004` ettiği bir dilde parayı ondalıklı sayıyla tutmak hem üretim
kodunda hem testte gereksiz hatalar üretir.

### Kurallar

**Birden fazla AAA bölümünden kaçın.** "Arrange, act, assert, act, assert" diye
ilerleyen bir test birden fazla davranışı doğruluyordur; artık bir unit test
değil, bir senaryo testidir. Unit testi ikiye böl. Integration testlerde istisna
yapılabilir: veritabanını belli bir duruma getirmek pahalıysa, birden fazla act
bölümü kabul edilebilir.

**Testte `if` kullanma.** Test içinde dallanma, testin birden fazla şeyi
doğruladığını ve okunmasının zorlaştığını gösterir. Testin her çalıştırmada aynı
yoldan geçmesi gerekir.

**Act bölümü genelde tek satırdır.** Birden fazla satır gerekiyorsa SUT'un public
API'sinde bir sorun olabilir. Örneğin:

```typescript
// Act bölümü iki satır: müşteri ve stok ayrı ayrı güncelleniyor
const ok = customer.purchase(inventory, 'kalem', 3);
customer.recordPurchase('kalem', 3);
```

Burada test, istemci kodun (client) iki metodu doğru sırayla çağırmasına güveniyor.
Üretim kodunda biri ilk satırı yazıp ikincisini unutursa müşteri bir ürün almış ama
kaydı tutulmamış olur. Bu bir **invariant ihlali** riski. Çözüm, ikisini tek
bir işlemde birleştiren bir metot: `customer.purchase(...)` kaydı da kendi
tutmalı. Tek satırlık act bölümü bir "kural" olmaktan çok, bir **kapsülleme
(encapsulation) testi**.

**Assert bölümünde birden fazla assertion olabilir.** "Her test tek bir assertion"
kuralı yanlış bir sadeleştirme. Ölçü assertion sayısı değil, davranış birimi. Tek
bir davranış birden fazla sonuç üretebilir (sipariş başarılı + stok düştü); hepsini
doğrulamak doğrudur. Ama assertion bölümü çok uzuyorsa SUT'ta eksik bir
soyutlama olabilir: on alanı tek tek karşılaştırmak yerine nesnelerin eşitliğini
(value object) karşılaştırmak daha iyidir.

**Teardown çoğu zaman gerekmez.** Unit testler out-of-process bağımlılığa
dokunmadığı için temizlenecek bir şey bırakmazlar. Temizlik integration testlerin
konusu (Bölüm 10).

**SUT'u ayırt et.** Bir testte birden fazla nesne olduğunda hangisinin test
edildiği hemen anlaşılmalı. Khorikov SUT'u `sut` diye adlandırmayı öneriyor.
Alternatif olarak AAA bölümlerini boş satırlarla ayırmak da yeterli; yorum
satırlarını sadece bölümler uzunsa ekle.

### Test fixture'larını yeniden kullanmak

Birden fazla testin aynı arrange kodunu kullanması doğal. Yanlış yöntem, bu kodu
`beforeEach` içinde paylaşılan bir değişkene koymak:

```typescript
// Kaçın: testler arasında görünmez bir bağ kuruyor
let inventory: Inventory;

beforeEach(() => {
  inventory = new Inventory();
  inventory.add('kalem', 10);
});
```

Bu iki sorun yaratır. Birincisi, testler birbirine bağlanır: birinin ihtiyacı için
`beforeEach`'i değiştirirsen diğerleri etkilenir. İkincisi, test okunaksızlaşır:
`inventory`'nin durumunu anlamak için dosyanın başına gitmen gerekir.

Doğru yöntem küçük **factory fonksiyonları**. Parametreleri testin neye önem
verdiğini gösterecek kadar genel tut:

```typescript
function inventoryWith(sku: string, quantity: number): Inventory {
  const inventory = new Inventory();
  inventory.add(sku, quantity);
  return inventory;
}

test('purchase fails when stock is short', () => {
  const inventory = inventoryWith('kalem', 2);

  const result = purchase(inventory, 'kalem', 3);

  assert.equal(result.ok, false);
});
```

`beforeEach`'in yerinde olduğu durumlar da var: integration testlerde veritabanı
bağlantısı gibi **bütün testlerin** kullandığı ve testin anlamını değiştirmeyen
altyapı. Bu durumda bile bağlantıyı bir test sınıfında (ya da `describe`
bloğunda) paylaşırsın, test verisini değil.

Domain nesneleri çok alanlıysa **Test Data Builder** ya da **Object Mother**
kalıpları işe yarar. Builder'ın amacı, testte sadece o test için önemli alanların
görünmesi:

```typescript
// test/builders.ts
import type { Customer } from '../src/customer.ts';

export function aCustomer(overrides: Partial<Customer> = {}): Customer {
  return {
    id: 'c-1',
    tier: 'standard',
    email: 'musteri@example.com',
    balanceKurus: 0,
    ...overrides,
  };
}

// Testte sadece önemli olan alan görünüyor:
const gold = aCustomer({ tier: 'gold' });
```

### Testleri isimlendirmek

Yaygın bir kalıp `[MethodUnderTest]_[Scenario]_[ExpectedResult]`
(ör. `Sum_TwoNumbers_ReturnsSum`). Khorikov bu kalıbı önermiyor. Sebebi: test
**kodu değil davranışı** anlatmalı; davranışı anlatırken metot adını içine koymak
testi bir implementation detail'e (metot adı) bağlıyor ve cümleyi zorlama
hâle getiriyor.

Önerdiği yönergeler:

- Katı bir isimlendirme şablonuna uyma. Karmaşık bir davranışı dar bir kalıba
  sığdıramazsın.
- Testi, domain'i bilen ama programcı olmayan birine anlatıyormuş gibi adlandır.
- SUT'un metot adını test adına koyma; metot adı değişince test adı yalan
  söylemeye başlar.
- `should` yerine **olgu** cümlesi kur. "Delivery should be invalid" bir istek;
  "delivery with a past date is invalid" bir olgu. Test, davranış hakkında bir
  gerçeği ifade eder.

```typescript
// Kötü: metot adına ve şablona bağlı
test('isValid_PastDate_ReturnsFalse', () => { /* ... */ });

// Daha iyi ama dolambaçlı
test('delivery should be invalid when date is in the past', () => {
  /* ... */
});

// İyi: domain dilinde bir olgu
test('delivery with a past date is invalid', () => { /* ... */ });
```

`node:test` ile test adları düz string olduğu için Türkçe de yazabilirsin
("geçmiş tarihli teslimat geçersizdir"). Ekibin ortak dili hangisiyse onu kullan.

### Parametrik testler

Benzer birkaç olguyu tek tek test yazmadan doğrulamak için parametrik test
kullanılır. `node:test`'te ayrı bir `test.each` API'si yok; bir dizinin üzerinden
geçip her eleman için ayrı bir `test` tanımlamak yeterli. Bu bir "test içinde
döngü" değil: döngü test **tanımlarını** üretiyor, her durum kendi adıyla ayrı
raporlanıyor. Örnekteki kural: teslimat tarihi en erken iki gün sonrası olabilir.

```typescript
const cases = [
  { daysFromNow: -1, valid: false },
  { daysFromNow: 0, valid: false },
  { daysFromNow: 1, valid: false },
  { daysFromNow: 2, valid: true },
] as const;

for (const { daysFromNow, valid } of cases) {
  test(`delivery ${daysFromNow} days from now: valid=${valid}`, () => {
    const now = new Date('2026-03-10T09:00:00Z');
    const date = addDays(now, daysFromNow);

    assert.equal(isDeliveryDateValid(date, now), valid);
  });
}
```

Parametrik testin bir bedeli var: olgular bir tabloya dönüşünce, her satırın
**neyi** temsil ettiği kaybolabilir. Khorikov'un önerisi: pozitif ve negatif
durumlar kolayca anlaşılıyorsa tek tabloda birleştir; anlaşılmıyorsa pozitif
durumu ayrı, açık isimli bir teste çıkar. Yukarıdaki örnekte `now`'ın dışarıdan
parametre olarak verildiğine de dikkat et: zamanı test edilebilir yapmanın yolu bu
([Bölüm 11](#11--unit-testing-anti-patternleri)).

### Assertion kütüphaneleri

`node:assert/strict` küçük ve yeterli. `assert.deepEqual` strict modda
`deepStrictEqual` gibi davranır; tip farkı (`1` ve `'1'`) yakalanır. Akıcı
(fluent) assertion kütüphaneleri (`expect(x).toBe(y)`) testi bir cümle gibi
okutur; Khorikov da okunabilirlik için bunları öneriyor. Hangisini seçtiğin
önemli değil, ekipte tutarlı olması önemli.

---

## 4. 🏛️ Dört Sütun: Bir Testin Değerini Ölçmek

Kitabın en çok alıntılanan kısmı bu bölüm. Khorikov bir testin değerini dört
özellikle ölçüyor:

1. **Protection against regressions** (regresyona karşı koruma)
2. **Resistance to refactoring** (refactoring'e dayanıklılık)
3. **Fast feedback** (hızlı geri bildirim)
4. **Maintainability** (bakım kolaylığı)

Bu dört özellik, her testi (unit, integration, end-to-end) aynı ölçekte
karşılaştırmanı sağlıyor.

### Sütun 1: Regresyona karşı koruma

Regresyon, bir değişiklikten sonra daha önce çalışan bir özelliğin bozulmasıdır.
Bir testin regresyonları ne kadar iyi yakaladığı üç şeye bağlı:

- testin **çalıştırdığı kod miktarı**: test ne kadar çok kod çalıştırırsa o kodda
  bir hata çıkma ihtimali o kadar yüksek;
- o kodun **karmaşıklığı**;
- o kodun **domain açısından önemi**: iş kurallarındaki bir hata, bir log
  mesajındaki hatadan daha pahalıdır.

Kendi yazdığın kod kadar, kullandığın kütüphaneler, framework'ler ve harici
sistemler de bu "çalışan kod"a dahil. Gerçek veritabanıyla çalışan bir test, SQL
sorgunun ve veritabanı sürücüsünün de doğru çalıştığını kontrol eder.

Trivial kod (tek satırlık bir getter) bu açıdan değersizdir: o kodda bir hata
çıkma ihtimali çok düşük.

```typescript
// Değeri yok: bu kodda hata yapmak neredeyse imkânsız
test('customer keeps the given name', () => {
  const customer = new Customer('Ayşe');
  assert.equal(customer.name, 'Ayşe');
});
```

### Sütun 2: Refactoring'e dayanıklılık

Bir testin refactoring'e dayanıklılığı, uygulama kodunun **davranışı değişmeden**
yeniden düzenlendiğinde testin kırmızıya dönmemesidir. Davranış değişmediği
hâlde kırılan teste **false positive** (yanlış alarm) denir.

False positive'ler iki zarara yol açar:

1. **Ekibin testlere güveni azalır.** Sürekli yanlış alarm veren testlerden sonra
   ekip kırmızıyı ciddiye almaz. Sonunda gerçek bir regresyon da "yine o test"
   diye geçiştirilir.
2. **Refactoring yavaşlar ya da hiç yapılmaz.** Her yeniden düzenlemede onlarca
   testi düzeltmek gerekiyorsa refactoring pahalılaşır; kod tabanı çürümeye
   bırakılır. Testlerin varlık sebebi olan sürdürülebilir büyüme baltalanır.

False positive'lerin sebebi, testin SUT'un **implementation detail'lerine**
bağlı olması. Test ne kadar çok iç detay bilirse, o kadar çok yerden kırılabilir.
Çözüm, testi SUT'un **son sonucuna** (observable behavior) bağlamak: istemcinin
gördüğü dönüş değeri, durum değişikliği ya da dış dünyaya yansıyan etki.

```typescript
// Kırılgan: hangi SQL'in çalıştığını doğruluyor
test('register stores the user (brittle)', async () => {
  const query = mock.fn(
    async (_sql: string, _params: unknown[]) => ({ rows: [] }),
  );
  const service = new UserService({ query });

  await service.register('Ayşe', 'ayse@example.com');

  assert.equal(
    query.mock.calls[0]?.arguments[0],
    'INSERT INTO users (name, email) VALUES ($1, $2)',
  );
});
```

Bu test sorguya `ON CONFLICT` eklediğinde, kolon sırasını değiştirdiğinde, bir
query builder'a geçtiğinde kırılır; hiçbirinde davranış değişmez. Üstelik SQL'in
gerçekten çalışıp çalışmadığını hiç kontrol etmez: sorguda yazım hatası olsa test
yine geçer. Yani hem false positive üretir hem de regresyonu kaçırır. Aynı davranışın
doğru testi, gerçek veritabanıyla çalışan bir integration test
([Bölüm 8](#8--integration-testing-neden-gerekli)):

```typescript
test('registered user can be found by email', async () => {
  const service = new UserService(db);

  await service.register('Ayşe', 'ayse@example.com');

  const user = await service.findByEmail('ayse@example.com');
  assert.equal(user?.name, 'Ayşe');
});
```

### Doğruluk: false positive ve false negative

İlk iki sütun testin **doğruluğunu** (accuracy) belirler. Test sonucunun dört
olası durumu var:

| | Kod doğru çalışıyor | Kodda hata var |
|---|---|---|
| **Test geçti** | Doğru sonuç (true negative) | **False negative**: hata kaçtı |
| **Test kırıldı** | **False positive**: yanlış alarm | Doğru sonuç (true positive) |

- **Regresyona karşı koruma** false negative'leri azaltır.
- **Refactoring'e dayanıklılık** false positive'leri azaltır.

Khorikov bunu sinyal/gürültü oranına benzetiyor: test doğruluğu, bulunan hataların
(sinyal) yanlış alarmlara (gürültü) oranıdır. Sinyali artırmak için daha çok hata
yakalayan testler, gürültüyü azaltmak için yanlış alarm vermeyen testler gerekir.

Projenin yaşına göre hangisinin daha acil olduğu değişiyor. Projenin başında
refactoring az yapılır; false positive'ler fazla görünmez, false negative'ler
(kaçan hatalar) daha önemlidir. Proje büyüdükçe refactoring sıklaşır ve bakım
yükü artar; false positive'ler en az false negative'ler kadar zarar vermeye başlar.
İyi bir test takımı ikisini de baştan dikkate alır.

### Sütun 3: Hızlı geri bildirim

Test ne kadar hızlıysa o kadar sık çalıştırılır, hata o kadar erken bulunur ve
düzeltmesi o kadar ucuz olur. Yavaş testler geri bildirimi geciktirir; geliştirici
testleri çalıştırmayı bırakır ya da CI'ı beklerken başka işe geçer.

Khorikov hız için kesin sınırlar vermiyor. Ölçü şu: test takımının süresi seni
testleri seyrek çalıştırmaya itiyorsa yavaştır. Pratikte bir unit test
milisaniyeler içinde biter. Container içinde gerçek veritabanıyla çalışan bir
integration test, container ayağa kalktıktan sonra test başına onlarca milisaniye
sürebilir; container'ın kendisini başlatmak ise birkaç saniye sürer, bu yüzden
container test dosyası başına bir kez açılır.

### Sütun 4: Bakım kolaylığı

Bakım maliyetinin iki bileşeni var:

- **Testi anlamak ne kadar zor?** Test ne kadar kısaysa o kadar okunur. Ama test
  kodunu kısaltmak için okunabilirlikten ödün verme; test kodu da üretim kodu
  kadar özenle yazılmalı.
- **Testi çalıştırmak ne kadar zor?** Test out-of-process bağımlılıklarla
  çalışıyorsa, onları çalışır durumda tutmak gerekir: veritabanı ayakta mı, şema
  güncel mi, ağ erişilebilir mi?

### Değer: dört sütunun çarpımı

Khorikov testin değerini dört sütunun **çarpımı** olarak düşünmeyi öneriyor. Her
sütun 0 ile 1 arasında bir puan alıyor gibi düşün. Bir sütun sıfırsa, diğerleri
ne kadar yüksek olursa olsun testin değeri sıfırdır.

```
Değer = Regresyon koruması × Refactoring direnci × Hız × Bakım kolaylığı
```

Bu formül hesap yapmak için değil, düşünmek için. Mesajı şu: tek bir sütunda
sıfıra yakın olan test (örneğin her refactoring'de kırılan bir test) ne kadar
hızlı ve ne kadar çok kodu kapsıyor olursa olsun değersizdir.

### Neden ideal test yok?

İlk üç sütun birbiriyle çelişiyor. Hiçbir test üçünü birden maksimuma
çıkaramaz. İkisini maksimuma çıkarmak için üçüncüden vazgeçmek gerekiyor.
Khorikov bunu üç uç örnekle gösteriyor:

```mermaid
flowchart TD
    R["Regresyona karşı koruma"]
    F["Refactoring'e dayanıklılık"]
    S["Hızlı geri bildirim"]
    E2E["End-to-end testler<br/>koruma + dayanıklılık yüksek<br/>hız düşük"]
    TRIV["Trivial testler<br/>dayanıklılık + hız yüksek<br/>koruma düşük"]
    BRIT["Kırılgan testler<br/>koruma + hız yüksek<br/>dayanıklılık düşük"]
    R --- E2E --- F
    F --- TRIV --- S
    S --- BRIT --- R
```

- **End-to-end testler:** sistemi kullanıcı gözünden çalıştırır; çok kod
  çalıştırdıkları için regresyonları yakalarlar, iç yapıya bakmadıkları için
  refactoring'e dayanıklıdırlar. Ama yavaştırlar.
- **Trivial testler:** bir getter'ın değer döndürdüğünü doğrulayan test hızlıdır
  ve kırılmaz. Ama neredeyse hiçbir regresyonu yakalamaz.
- **Kırılgan testler:** SUT'un iç detaylarını doğrulayan test hızlıdır ve kodda
  bir değişiklik olduğunda hemen kırılır. Ama değişikliğin hata mı refactoring mi
  olduğunu ayırt edemez.

### Refactoring direnci pazarlık konusu değil

Bu durumda ne yapmalı? Khorikov'un cevabı: **refactoring'e dayanıklılığı her
zaman maksimuma çıkar**, ödünleşimi diğer ikisi (regresyon koruması ve hız)
arasında yap.

Sebebi şu: refactoring'e dayanıklılık çoğunlukla ikilidir. Bir test ya
implementation detail'e bağlıdır ya da değildir; "biraz bağlı" olması pek
mümkün değil. Bağlıysa, er ya da geç yanlış alarm üretecektir. Regresyon koruması
ve hız ise bir yelpaze üzerinde ayarlanabilir: daha çok kod çalıştıran ama daha
yavaş bir test ile daha az kod çalıştıran ama daha hızlı bir test arasında
seçim yapabilirsin. Unit test ile integration test arasındaki fark tam olarak bu
ayar.

Bakım kolaylığı ise ilk üçünden görece bağımsız. End-to-end testler hariç (onlar
hem büyük hem de çok sayıda bağımlılık ister), her test türünde yüksek tutulabilir.

### Test piramidi ve Khorikov'un okuması

Test piramidi fikri Mike Cohn'un *Succeeding with Agile* (2009) kitabıyla yaygınlaştı.
Piramit üç test türünün **sayıca** oranını gösterir: tabanda çok sayıda unit test,
ortada daha az integration test, tepede birkaç end-to-end test.

Khorikov piramidi dört sütunla açıklıyor. Piramidin her katmanı regresyon koruması
ile hız arasında farklı bir nokta seçiyor; hiçbir katman refactoring direncinden
ödün vermiyor. Tepeye çıktıkça testler daha çok kod çalıştırır (koruma artar) ama
yavaşlar ve bakımları zorlaşır (hız ve bakım kolaylığı azalır). Bu yüzden
end-to-end testler sadece en kritik akışlar için yazılır.

```mermaid
flowchart TB
    subgraph PYRAMID["Klasik piramit"]
        direction TB
        P1["End-to-end: birkaç tane"]
        P2["Integration: orta"]
        P3["Unit: çok"]
        P1 --> P2 --> P3
    end
    subgraph AXIS["Dört sütunla okuma"]
        direction TB
        A1["Yukarı çıktıkça:<br/>regresyon koruması artar"]
        A2["Aşağı indikçe:<br/>hız ve bakım kolaylığı artar"]
        A3["Her katmanda:<br/>refactoring direnci maksimum"]
    end
    PYRAMID --- AXIS
```

Khorikov kesin oranlar (yüzde 70/20/10 gibi) vermiyor ve piramidin şeklinin
projeye göre değiştiğini vurguluyor:

- **İş kuralı az olan basit CRUD uygulamaları:** domain mantığı az olduğu için unit
  testlerin değeri düşer. Piramit bir dikdörtgene, hatta unit testlerden çok
  integration testin olduğu bir şekle dönüşebilir.
- **Tek bir out-of-process bağımlılığa (ör. sadece veritabanı) konuşan API'ler:**
  end-to-end testlerle integration testler arasındaki fark bulanıklaşır;
  end-to-end katmanı ayrıca yazmaya gerek kalmayabilir.

Sektörde dolaşan oranların kaynakları için bkz. [Bölüm 13](#13--sektörden-örnekler).

### Black-box ve white-box test

- **Black-box testing:** sistemin iç yapısını bilmeden, gereksinimlere ve
  davranışa göre test etmek.
- **White-box testing:** iç yapıyı bilerek, kodun yollarını hedefleyerek test
  etmek.

White-box testler genelde daha kapsamlıdır, ama implementation detail'e bağlı
oldukları için kırılgandırlar. Khorikov'un önerisi: testleri yazarken varsayılan
olarak **black-box** düşün; testleri **analiz ederken** white-box araçları (coverage
raporları) kullan. Coverage raporunda çalıştırılmamış bir dal görürsen, o dalın
temsil ettiği **davranışı** bul ve onu dışarıdan test et.

---

## 5. 🎭 Mock'lar ve Test Kırılganlığı

### Test double türleri

"Test double", testte gerçek bağımlılığın yerine geçen her şey için kullanılan
genel terim. Terim Gerard Meszaros'un *xUnit Test Patterns* (2007) kitabından
geliyor ve beş tür tanımlıyor: dummy, stub, spy, mock, fake.

Khorikov bu beş türü iki gruba ayırıyor:

```mermaid
flowchart TD
    TD["Test double"] --> MOCKS["Mock'lar:<br/>dışa giden etkileşimleri<br/>taklit eder ve doğrular"]
    TD --> STUBS["Stub'lar:<br/>içe gelen etkileşimleri<br/>taklit eder"]
    MOCKS --> MOCK["Mock<br/>mock framework'üyle üretilir"]
    MOCKS --> SPY["Spy<br/>elle yazılmış mock"]
    STUBS --> STUB["Stub<br/>ayarlanabilir sabit cevap"]
    STUBS --> DUMMY["Dummy<br/>sadece parametreyi doldurur"]
    STUBS --> FAKE["Fake<br/>basit ama çalışan<br/>alternatif implementasyon"]
```

| Tür | Ne yapar | Örnek |
|---|---|---|
| **Dummy** | İmza gereği verilen, hiç kullanılmayan değer. | Bu senaryoda hiç okunmayan bir `customerName` parametresine `''` vermek |
| **Stub** | Testin ayarladığı cevabı döner. | `findCustomer` her zaman `{ tier: 'gold' }` döner |
| **Fake** | Gerçeğin basitleştirilmiş, çalışan bir versiyonu. Genelde henüz var olmayan bir bağımlılığın yerine yazılır. | `Map` üzerinde çalışan bir in-memory cache |
| **Spy** | Kendisine yapılan çağrıları kaydeder, test sonra bunları doğrular. Khorikov'un tanımında elle yazılmış bir mock. | Gönderilen mesajları bir diziye ekleyen `FakeBus` |
| **Mock** | Çağrıları kaydeder ve doğrular; mock framework'üyle üretilir. | `mock.fn()` ile oluşturup `callCount()` kontrol etmek |

Mock ve stub arasındaki fark, **etkileşimin yönü**:

- **Mock'lar** SUT'tan bağımlılığa giden, **dışa giden** (outgoing) etkileşimleri
  taklit eder ve doğrular. Bu çağrılar bağımlılığın durumunu değiştiren yan
  etkilerdir: e-posta göndermek, kuyruğa mesaj yayınlamak.
- **Stub'lar** bağımlılıktan SUT'a gelen, **içe gelen** (incoming) etkileşimleri
  taklit eder. Bu çağrılar SUT'a veri sağlar: müşteriyi okumak, kur bilgisini
  almak.

```mermaid
flowchart LR
    STUB["Stub<br/>(ör. ExchangeRates)"] -- "içe gelen veri<br/>(query)" --> SUT["SUT"]
    SUT -- "dışa giden yan etki<br/>(command)" --> MOCK["Mock<br/>(ör. EmailGateway)"]
```

Bu ayrım Bertrand Meyer'in **Command-Query Separation** (CQS) ilkesiyle örtüşür:
yan etki üreten ve değer döndürmeyen metotlar **command**, yan etkisiz ve değer
döndüren metotlar **query**dir. Command'ların test double'ları mock, query'lerinkiler
stub'dır.

"Mock" kelimesinin iki anlamı olduğunu da not et: test double türü olarak mock ve
araç olarak mock (Jest'in `jest.fn()`'i, Node'un `mock.fn()`'i, Moq'un `Mock<T>`'si).
Aynı araçla hem mock hem stub üretebilirsin; aradaki farkı aracın adı değil,
testte nasıl kullanıldığı belirler.

### Stub'larla etkileşimi doğrulama

Bir stub'ın çağrılıp çağrılmadığını doğrulamak, en yaygın kırılganlık
sebeplerinden biri. Stub'a yapılan çağrı son sonuç değil; sonucu üretmenin bir
yolu, yani bir implementation detail. Buna **over-specification** denir.

```typescript
test('gold customers get 10% off (over-specified)', async () => {
  const findCustomer = mock.fn(async () => ({ tier: 'gold' as const }));
  const pricing = new PricingService({ findCustomer });

  const price = await pricing.priceFor('c-1', 10_000);

  assert.equal(price, 9_000);
  // Gereksiz ve zararlı: stub'ın çağrıldığını doğruluyor
  assert.equal(findCustomer.mock.callCount(), 1);
});
```

`PricingService` yarın müşteriyi bir cache'ten okumaya başlarsa, ya da müşteriyi
iki kez yerine bir kez okumak için kodu düzenlersen son assertion kırılır. Fiyat
hâlâ 9.000 kuruş. İlk assertion yeterli: doğru fiyatın gelmesi, müşterinin bir şekilde
okunduğunu zaten kanıtlıyor.

Kural: **stub'larla etkileşimi asla doğrulama**. Sadece mock'larla (dışa giden yan
etkilerle) etkileşimi doğrula, o da sadece bu etkileşim son sonucun bir parçasıysa.

### Observable behavior ve implementation detail

Kitabın bütün tavsiyeleri bu ayrıma dayanıyor. Khorikov'a göre bir kod parçasının
**observable behavior**'ın parçası olması için şunlardan birini yapması gerekir:

- istemcinin hedeflerinden birine ulaşmasını sağlayan bir **operasyon** sunmak
  (hesap yapan, yan etki üreten ya da ikisini birden yapan bir metot), veya
- istemcinin hedeflerinden birine ulaşmasını sağlayan bir **durum** (state)
  sunmak.

Bu ikisinden birini yapmayan her şey **implementation detail**dır. "İstemci"
bağlama göre değişir: bir domain sınıfı için istemci application service olabilir;
uygulamanın kendisi için istemci başka bir servis ya da kullanıcıdır.

İyi tasarlanmış bir API'de observable behavior ile public API örtüşür;
implementation detail'ler private'tır. API'de **gözlemlenebilir davranışın
dışında** bir şey public'se, API implementation detail sızdırıyor demektir.
Khorikov'un pratik testi: istemcinin **tek bir hedefe** ulaşmak için birden fazla
operasyon çağırması gerekiyorsa, muhtemelen implementation detail sızıyordur.

```typescript
// Sızdıran API: isim değiştirmek için iki çağrı gerekiyor
class Customer {
  name = '';

  normalizeName(name: string): string {
    return name.trim().slice(0, 50);
  }
}

// İstemci kod
customer.name = customer.normalizeName(input);
```

İstemcinin amacı "müşterinin adını değiştirmek". Bunun için hem `normalizeName`'i
hem de `name` setter'ını çağırması gerekiyor. Biri normalize etmeyi unutursa
sistemde 50 karakterden uzun bir isim oluşur. Doğrusu:

```typescript
class Customer {
  #name = '';

  get name(): string {
    return this.#name;
  }

  rename(name: string): void {
    this.#name = Customer.#normalize(name);
  }

  static #normalize(name: string): string {
    return name.trim().slice(0, 50);
  }
}

test('customer name is trimmed and capped at 50 characters', () => {
  const customer = new Customer();

  customer.rename(`  ${'a'.repeat(60)}  `);

  assert.equal(customer.name, 'a'.repeat(50));
});
```

Artık `rename` tek operasyon; normalizasyon bir implementation detail ve testi onu
`rename` üzerinden, davranış olarak doğruluyor. İyi kapsülleme ile refactoring'e
dayanıklı test aynı şeyin iki yüzü.

### Hexagonal architecture ve iki tür iletişim

Bir uygulamanın içinde iki tür iletişim var:

- **Intra-system** (sistem içi): uygulamanın kendi sınıfları arasındaki iletişim.
  `OrderService`'in `PriceCalculator`'ı çağırması gibi.
- **Inter-system** (sistemler arası): uygulamanın başka uygulamalarla iletişimi.
  Sipariş onaylanınca bir e-posta göndermek ya da diğer servislerin dinlediği bir
  kuyruğa `order-placed` olayı yayınlamak gibi.

```mermaid
flowchart LR
    subgraph APP["Uygulama (hexagon)"]
        direction LR
        AS["Application service"] --> DM["Domain model"]
        DM --> DM2["Başka bir domain sınıfı"]
    end
    CLIENT["İstemci (HTTP)"] --> AS
    AS --> SMTP["SMTP sunucusu"]
    AS --> BUS["Mesaj kuyruğu<br/>(başka servisler dinliyor)"]
    AS --> DB["Uygulamanın kendi<br/>veritabanı"]
```

Intra-system iletişim implementation detail'dır: sınıflar arasındaki iş bölümünü
yarın değiştirebilirsin ve istemci bunu fark etmez. Bu yüzden bu iletişimi mock'larla
doğrulamak kırılgan testler üretir. Inter-system iletişim ise gözlemlenebilir
davranıştır: e-posta gönderildi mi, kuyruğa doğru olay doğru içerikle düştü mü,
bunu dış dünya görür ve buna güvenir. Uygulamanın dışarıyla kurduğu sözleşmenin
parçasıdır ve geriye uyumlu kalması gerekir. Mock'lar burada meşrudur.

Bir istisna var: uygulamanın kendi veritabanı da out-of-process, ama ona sadece
uygulamanın kendisi erişiyorsa dış dünya bu iletişimi görmez. Bu ayrım (managed
ve unmanaged bağımlılıklar) [Bölüm 8](#8--integration-testing-neden-gerekli)'de
ayrıntılı ele alınıyor.

### Okullara geri dönüş

Bu noktada iki okulun farkı netleşiyor:

| | London okulu | Classical okul |
|---|---|---|
| Mock'lanan şey | Immutable olmayan her bağımlılık | Shared bağımlılıklar (unit testte) |
| Intra-system iletişim | Mock'larla doğrulanır | Doğrulanmaz |
| Sonuç | Sınıflar arası iletişim değişince testler kırılır | Testler davranışa bağlı kalır |

Classical okul da out-of-process bağımlılıkları mock'layabilir. Khorikov'un önerisi
bunun da ötesine geçiyor: integration testlerde shared bağımlılıkların bile
çoğunu (veritabanı) gerçeğiyle kullan; sadece başka sistemlerin gözlemlediği
etkileşimleri mock'la.

---

## 6. 📝 Unit Testing Stilleri ve Functional Architecture

### Üç stil

Bir unit test, SUT'un davranışını üç şekilde doğrulayabilir:

```mermaid
flowchart LR
    subgraph OUT["Output-based"]
        O1["Girdi"] --> O2["SUT"] --> O3["Dönüş değerini<br/>doğrula"]
    end
    subgraph STATE["State-based"]
        S1["Act"] --> S2["SUT"] --> S3["SUT'un ya da<br/>collaborator'ın son<br/>durumunu doğrula"]
    end
    subgraph COMM["Communication-based"]
        C1["Act"] --> C2["SUT"] --> C3["SUT'un collaborator'a<br/>yaptığı çağrıyı<br/>mock ile doğrula"]
    end
```

**1. Output-based (çıktı bazlı).** SUT'a girdi verirsin, dönüş değerini kontrol
edersin. SUT'un yan etkisi yoktur. Bu stil, fonksiyonel programlamadaki **saf
(pure) fonksiyonlar** için geçerli.

```typescript
// src/shipping.ts
export type Parcel = { weightGrams: number; express: boolean };

export function shippingFeeKurus(parcel: Parcel): number {
  const base = 3_000;
  const perKg = 500 * Math.ceil(parcel.weightGrams / 1_000);
  const express = parcel.express ? 2_000 : 0;
  return base + perKg + express;
}

// test/shipping.test.ts
test('a 2.5 kg express parcel costs 65 TL', () => {
  const fee = shippingFeeKurus({ weightGrams: 2_500, express: true });

  assert.equal(fee, 6_500);
});
```

Beklenen değer `6_500` olarak sabit yazıldı; `3_000 + 500 * 3 + 2_000` gibi
formülü testte tekrar hesaplamadık. Formülü teste kopyalamak, üretim kodundaki
hatayı teste de kopyalamaktır ([Bölüm 11](#11--unit-testing-anti-patternleri),
"domain bilgisini teste sızdırmak").

**2. State-based (durum bazlı).** İşlem bittikten sonra SUT'un, collaborator'larının
ya da bir out-of-process bağımlılığın (veritabanı, dosya) durumunu kontrol edersin.

```typescript
test('adding a product to the cart increases the total', () => {
  const cart = new Cart();

  cart.add({ sku: 'kalem', unitPriceKurus: 2_500, quantity: 2 });

  assert.equal(cart.totalKurus, 5_000);
  assert.equal(cart.lineCount, 1);
});
```

**3. Communication-based (iletişim bazlı).** SUT'un collaborator'larını mock'larla
değiştirir ve SUT'un onları doğru çağırıp çağırmadığını doğrularsın.

```typescript
test('cancelling a paid order requests a refund', async () => {
  const refund = mock.fn(async (_req: RefundRequest) => undefined);
  const service = new CancellationService({ refund });

  await service.cancel({ id: 'o-1', paidKurus: 12_000, status: 'paid' });

  assert.deepEqual(refund.mock.calls.map((c) => c.arguments), [
    [{ orderId: 'o-1', amountKurus: 12_000 }],
  ]);
});
```

Burada ödeme sağlayıcısı başka bir şirketin sistemi; iade isteği dışarıya giden,
dış dünyanın gördüğü bir yan etki. Communication-based test bu yüzden meşru.
Assertion'ın `callCount() > 0` değil, **tam çağrı listesi** olduğuna dikkat et:
iki kez iade istemek de bir hata (Bölüm 9).

### Stilleri dört sütunla karşılaştırmak

| | Output-based | State-based | Communication-based |
|---|---|---|---|
| Regresyon koruması | Stilden bağımsız | Stilden bağımsız | Stilden bağımsız |
| Hızlı geri bildirim | Stilden bağımsız | Stilden bağımsız | Stilden bağımsız |
| Refactoring direnci için harcanan dikkat | Düşük | Orta | Orta |
| Bakım maliyeti | Düşük | Orta | Yüksek |

- **Regresyon koruması ve hız** stile göre pek değişmez; hangi kodu çalıştırdığına
  ve out-of-process bağımlılık olup olmadığına bağlıdır.
- **Refactoring direnci:** output-based testler sadece dönüş değerine bağlıdır;
  implementation detail'e bağlanmaları çok zordur. State-based testler, private
  durumu açığa çıkarmaya meyillidir. Communication-based testler, intra-system
  iletişimi doğrulamaya en meyilli olanlardır.
- **Bakım:** output-based testler kısadır. State-based testler büyük durum
  nesneleri yüzünden uzayabilir (value object eşitliği ve yardımcı metotlarla
  azaltılabilir). Communication-based testler, mock kurulumu ve etkileşim
  assertion'ları yüzünden en pahalı olanlardır.

Sonuç: **output-based testleri tercih et**. Ama output-based test, sadece yan
etkisiz koda yazılabilir. Kodu bu şekle sokmanın yolu functional architecture.

### Matematiksel fonksiyon ve gizli girdi/çıktılar

Fonksiyonel programlamada fonksiyon matematiksel anlamda bir fonksiyondur: aynı
girdi için her zaman aynı çıktıyı verir ve imzasında görünmeyen hiçbir girdi
ya da çıktısı yoktur. Bir metodun **gizli** girdi ve çıktıları onu matematiksel
fonksiyon olmaktan çıkarır:

- **Yan etkiler:** imzada görünmeyen bir çıktı. Bir alanı değiştirmek, dosyaya
  yazmak, veritabanına kayıt atmak.
- **Exception'lar:** imzadaki dönüş tipini atlayan bir çıkış yolu.
- **Dış ya da iç duruma referans:** imzada görünmeyen bir girdi. `Date.now()`,
  veritabanından okumak, değiştirilebilir (mutable) bir alanı okumak.

Bir metodun matematiksel fonksiyon olup olmadığını anlamanın pratik yolu
**referential transparency** sorusu: metodun çağrısını dönüş değeriyle değiştirsen
programın davranışı değişir mi? Değişmiyorsa metot saftır.

### Functional core, mutable shell

Functional architecture, iş kurallarını yan etkilerden ayırır. Kod iki kısma bölünür:

- **Functional core:** karar veren kod. Sadece saf fonksiyonlardan oluşur. Girdi
  olarak ihtiyacı olan tüm veriyi alır, karar olarak bir değer döner. Output-based
  testlerle test edilir.
- **Mutable shell:** eyleme geçen kod. Gerekli veriyi okur (veritabanı, dosya,
  saat), çekirdeğe verir, çekirdeğin kararını uygular (yazar, gönderir). Az sayıda
  integration testle test edilir.

Fikir Gary Bernhardt'ın "functional core, imperative shell" kavramıyla aynı.
Khorikov kabuğa "mutable shell" diyor.

```mermaid
sequenceDiagram
    participant C as İstemci
    participant S as Mutable shell
    participant DB as Veritabanı
    participant F as Functional core
    participant BUS as Mesaj kuyruğu
    C->>S: POST /customers/c-1/loyalty
    S->>DB: Son 90 günün siparişlerini oku
    DB-->>S: siparişler
    S->>F: decideLoyaltyCoupon(customer, orders, now)
    F-->>S: karar (kupon ver / verme)
    S->>DB: Kuponu yaz (karar "ver" ise)
    S->>BUS: coupon-issued olayını yayınla
    S-->>C: 201 Created
```

Somut bir örnek: son 90 günde 3 ya da daha fazla teslim edilmiş siparişi olan
müşteriye bir sadakat kuponu veriliyor; müşteri son 30 gün içinde zaten kupon
aldıysa tekrar verilmiyor.

```typescript
// src/loyalty/decide.ts — functional core
export type Order = { deliveredAt: Date | null };
export type LoyaltyInput = {
  customerId: string;
  lastCouponAt: Date | null;
  orders: readonly Order[];
  now: Date;
};
export type LoyaltyDecision =
  | { kind: 'issue'; customerId: string; discountPercent: number }
  | { kind: 'skip'; reason: 'not_enough_orders' | 'recently_issued' };

const DAY_MS = 24 * 60 * 60 * 1000;

function daysBetween(from: Date, to: Date): number {
  return (to.getTime() - from.getTime()) / DAY_MS;
}

export function decideLoyaltyCoupon(input: LoyaltyInput): LoyaltyDecision {
  const { lastCouponAt, now } = input;
  if (lastCouponAt && daysBetween(lastCouponAt, now) < 30) {
    return { kind: 'skip', reason: 'recently_issued' };
  }
  const recent = input.orders.filter(
    (o) => o.deliveredAt !== null && daysBetween(o.deliveredAt, now) <= 90,
  );
  if (recent.length < 3) {
    return { kind: 'skip', reason: 'not_enough_orders' };
  }
  return { kind: 'issue', customerId: input.customerId, discountPercent: 10 };
}
```

Çekirdek veritabanını, saati ya da kuyruğu bilmiyor. `now` bile parametre olarak
geliyor. Bu yüzden testleri tamamen output-based:

```typescript
// test/loyalty/decide.test.ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { decideLoyaltyCoupon } from '../../src/loyalty/decide.ts';

const now = new Date('2026-03-10T12:00:00Z');
const daysAgo = (n: number) => new Date(now.getTime() - n * 86_400_000);
const delivered = (n: number) => ({ deliveredAt: daysAgo(n) });

test('three deliveries in 90 days earn a 10% coupon', () => {
  const decision = decideLoyaltyCoupon({
    customerId: 'c-1',
    lastCouponAt: null,
    orders: [delivered(5), delivered(40), delivered(89)],
    now,
  });

  assert.deepEqual(decision, {
    kind: 'issue',
    customerId: 'c-1',
    discountPercent: 10,
  });
});

test('deliveries older than 90 days do not count', () => {
  const decision = decideLoyaltyCoupon({
    customerId: 'c-1',
    lastCouponAt: null,
    orders: [delivered(5), delivered(40), delivered(91)],
    now,
  });

  assert.deepEqual(decision, { kind: 'skip', reason: 'not_enough_orders' });
});

test('undelivered orders do not count', () => {
  const decision = decideLoyaltyCoupon({
    customerId: 'c-1',
    lastCouponAt: null,
    orders: [delivered(5), delivered(6), { deliveredAt: null }],
    now,
  });

  assert.deepEqual(decision, { kind: 'skip', reason: 'not_enough_orders' });
});

test('a coupon issued within 30 days blocks a new one', () => {
  const decision = decideLoyaltyCoupon({
    customerId: 'c-1',
    lastCouponAt: daysAgo(29),
    orders: [delivered(1), delivered(2), delivered(3)],
    now,
  });

  assert.deepEqual(decision, { kind: 'skip', reason: 'recently_issued' });
});
```

Kabuk ise sadece "oku, karar sor, uygula" yapıyor:

```typescript
// src/loyalty/issue-coupon.ts — mutable shell (application service)
import { decideLoyaltyCoupon } from './decide.ts';
import type { LoyaltyDecision, Order } from './decide.ts';

export type LoyaltyDeps = {
  loadCustomer(id: string): Promise<{ lastCouponAt: Date | null }>;
  loadRecentOrders(id: string, since: Date): Promise<Order[]>;
  saveCoupon(customerId: string, percent: number): Promise<void>;
  publishCouponIssued(customerId: string, percent: number): Promise<void>;
  now(): Date;
};

export async function issueLoyaltyCoupon(
  deps: LoyaltyDeps,
  customerId: string,
): Promise<LoyaltyDecision> {
  const now = deps.now();
  const since = new Date(now.getTime() - 90 * 86_400_000);
  const [customer, orders] = await Promise.all([
    deps.loadCustomer(customerId),
    deps.loadRecentOrders(customerId, since),
  ]);

  const decision = decideLoyaltyCoupon({
    customerId,
    lastCouponAt: customer.lastCouponAt,
    orders,
    now,
  });

  if (decision.kind === 'issue') {
    await deps.saveCoupon(customerId, decision.discountPercent);
    await deps.publishCouponIssued(customerId, decision.discountPercent);
  }
  return decision;
}
```

Kabuğun içinde karar yok; tek
`if`, çekirdeğin kararını uyguluyor. Kabuğu birkaç integration testle (gerçek
veritabanı, kuyruğa sahte bir spy) test edersin: bir "kupon verildi" senaryosu,
belki bir "verilmedi" senaryosu. Kuralın bütün kenar durumları çekirdeğin
testlerinde.

Bir uyarı: `saveCoupon` ile `publishCouponIssued` ayrı iki işlem. Kupon kaydedilip
olay yayınlanamazsa sistem tutarsız kalır. Gerçek sistemde bunu **transactional
outbox** ile çözersin: olay, kuponla aynı veritabanı transaction'ında bir outbox
tablosuna yazılır, ayrı bir süreç onu kuyruğa taşır. Bu, test stilinden bağımsız
bir tasarım konusu ama örneği eksik bırakmamak için not ediyoruz.

### Functional architecture ve hexagonal architecture

İkisi de yan etkileri kenara iter, ikisi de bağımlılıkların tek yönde akmasını
ister. Fark şu: hexagonal architecture domain katmanında yan etkiye izin verir
(domain nesneleri kendi durumlarını değiştirebilir), sadece out-of-process
yan etkileri dış katmana iter. Functional architecture ise **bütün** yan etkileri
kabuğa iter. Functional architecture, hexagonal'ın daha katı bir alt kümesi gibi
düşünülebilir.

### Functional architecture'ın bedeli

Khorikov bu yaklaşımı her yerde önermiyor; iki bedeli var:

1. **Performans.** Çekirdek karar verirken veritabanına soru soramaz; bütün
   girdinin önceden okunması gerekir. Yukarıdaki örnekte son 90 günün bütün
   siparişleri okunuyor. Kural "son kupondan sonraki siparişler" gibi bir şey olsa,
   önce müşteriyi okuyup sonra sorguyu daraltmak mümkün, ama kararın bir kısmı
   kabuğa kayar. Sorgu sayısı ile saf çekirdek arasında bir ödünleşim var.
2. **Kod miktarı.** Karar ve eylemi ayırmak için ek tipler ve katmanlar
   gerekir. Basit, iş kuralı az bir sistemde bu ek kod kendini amorti etmeyebilir.

Kitaptaki yaklaşım: functional architecture'ı **stratejik olarak**, karmaşıklığın
yüksek olduğu yerde uygula. Çoğu projede pratik sonuç, domain model'i mümkün
olduğunca saf tutup yan etkileri application service katmanında toplamak.

---

## 7. 🔧 Değerli Testlere Doğru Refactoring

### Dört kod türü

Khorikov uygulama kodunu iki eksende sınıflandırıyor:

- **Karmaşıklık ya da domain önemi** (dikey eksen): kodda ne kadar karar dalı
  (if, döngü) var, ya da kod iş açısından ne kadar önemli? Karmaşık olmasa bile
  domain açısından önemli kod bu eksende yüksektir.
- **Collaborator sayısı** (yatay eksen): kod kaç tane mutable ya da out-of-process
  bağımlılıkla çalışıyor?

```mermaid
quadrantChart
    title Dört kod türü
    x-axis Az collaborator --> Çok collaborator
    y-axis Düşük karmaşıklık --> Yüksek karmaşıklık
    quadrant-1 Overcomplicated - böl
    quadrant-2 Domain model - unit test
    quadrant-3 Trivial kod - test yazma
    quadrant-4 Controller - integration
```

| | Az collaborator | Çok collaborator |
|---|---|---|
| **Yüksek karmaşıklık / domain önemi** | **Domain model ve algoritmalar** → unit testlerle kapsamlı test et | **Overcomplicated kod** → domain mantığını ve orkestrasyonu ayır |
| **Düşük karmaşıklık / domain önemi** | **Trivial kod** → test etme | **Controller'lar** → az sayıda integration testle test et |

- **Domain model ve algoritmalar:** testin en çok değer ürettiği yer. Karmaşık
  ya da önemli oldukları için regresyon koruması yüksek; az collaborator'ları
  olduğu için testleri ucuz.
- **Trivial kod:** parametresiz constructor'lar, tek satırlık property'ler. Test
  edilmeye değmez; regresyon koruması sıfıra yakın.
- **Controller'lar:** kendileri karar vermez; domain sınıflarını ve out-of-process
  bağımlılıkları koordine ederler. Kısa ve özet integration testlerle test edilirler.
- **Overcomplicated kod:** hem karmaşık hem çok bağımlı. "Fat controller" bunun
  tipik örneği. Test etmesi zor ama test edilmeden bırakmak da riskli. Çözüm, bu
  kodu domain kısmı ve controller kısmı olarak **ikiye bölmek**.

Bölümün ana mesajı şu: kod ne kadar önemli ya da karmaşıksa, o kadar az
collaborator'ı olmalı. Hedef, sağ üst kutuyu (overcomplicated) boşaltmak.

Bu tablo bir "her şeyi test et" listesi değil. Khorikov'un ifadesiyle derinlik ve
genişlik: domain model'in kodu **derin** (karmaşık ama az bağımlı), controller'ların
kodu **geniş** (basit ama çok bağımlı) olmalı. Kod hem derin hem geniş olmamalı.

### Humble Object

Overcomplicated kodu bölmenin kalıbı **Humble Object**. Gerard Meszaros'un
*xUnit Test Patterns* kitabında tanımlanan bu kalıbın fikri şu: test etmesi zor
olan kısmı (out-of-process bağımlılıkla konuşan kod, UI, framework kodu) mümkün
olduğunca "alçakgönüllü" (humble) yap. Mantık içermeyen, sadece bağlayıcı olan
ince bir katman kalsın. Bütün mantık, test edilmesi kolay ayrı bir nesneye taşınsın.

```mermaid
flowchart LR
    subgraph BEFORE["Önce: overcomplicated"]
        X["Sınıf<br/>iş kuralları +<br/>DB + e-posta + HTTP"]
    end
    subgraph AFTER["Sonra: humble object"]
        direction LR
        H["Humble object<br/>(controller)<br/>bağımlılıkları<br/>koordine eder"] --> L["Mantık<br/>(domain model)<br/>karar verir,<br/>bağımlılık yok"]
        H --> D1["DB"]
        H --> D2["E-posta"]
    end
    BEFORE ==> AFTER
```

Bu kalıbı aslında zaten tanıyorsun. Hexagonal architecture (domain katmanı
mantık, application service katmanı humble object), functional architecture
(çekirdek mantık, kabuk humble object), MVC'de controller'ın ince tutulması ve
Single Responsibility Principle hep aynı ayrımın farklı yüzleri.

### Örnek: fat controller'ı bölmek

Aşağıdaki route handler'da sipariş oluşturma mantığı, veritabanı, ödeme ve
e-posta iç içe:

```typescript
// Önce: overcomplicated (Express benzeri bir handler)
app.post('/orders', async (req, res) => {
  const user = await db.users.findById(req.body.userId);
  let total = 0;
  for (const item of req.body.items) {
    // Döngü içinde sorgu: N ürün için N sorgu
    const product = await db.products.findById(item.productId);
    if (product.stock < item.quantity) {
      return res.status(400).json({ error: 'Stok yetersiz' });
    }
    total += product.price * item.quantity;
  }
  if (user.membership === 'premium') total *= 0.9;
  await payments.charge(user.id, total);
  const order = await db.orders.insert({ userId: user.id, total });
  await mailer.sendConfirmation(user.email, order);
  res.json(order);
});
```

Sorunlar: iş kuralları (stok kontrolü, indirim) test etmek için veritabanını,
ödemeyi ve e-postayı ayağa kaldırmayı ya da hepsini mock'lamayı gerektiriyor. Döngü
içinde veritabanı sorgusu var. Tutar ondalıklı sayı. Stok düşülmüyor. Ödeme
alındıktan sonra sipariş kaydı başarısız olursa para alınmış ama sipariş yok.

Önce iş kurallarını saf bir fonksiyona çıkaralım:

```typescript
// src/orders/price-order.ts — domain (saf)
export type Product = { id: string; priceKurus: number; stock: number };
export type Line = { productId: string; quantity: number };
export type Pricing =
  | { ok: true; totalKurus: number }
  | { ok: false; error: 'unknown_product' | 'insufficient_stock';
      productId: string };

export function priceOrder(
  lines: readonly Line[],
  products: ReadonlyMap<string, Product>,
  membership: 'standard' | 'premium',
): Pricing {
  let subtotal = 0;
  for (const line of lines) {
    const product = products.get(line.productId);
    if (!product) {
      return { ok: false, error: 'unknown_product',
        productId: line.productId };
    }
    if (product.stock < line.quantity) {
      return { ok: false, error: 'insufficient_stock',
        productId: line.productId };
    }
    subtotal += product.priceKurus * line.quantity;
  }
  const discount = membership === 'premium'
    ? Math.round(subtotal / 10)
    : 0;
  return { ok: true, totalKurus: subtotal - discount };
}
```

Bu fonksiyonun bütün kenar durumları (bilinmeyen ürün, yetersiz stok, indirimin
yuvarlanması) hızlı, mock'suz unit testlerle kapsanır:

```typescript
const catalog = new Map([
  ['p1', { id: 'p1', priceKurus: 10_000, stock: 5 }],
  ['p2', { id: 'p2', priceKurus: 333, stock: 1 }],
]);

test('premium members get 10% off the subtotal', () => {
  const result = priceOrder(
    [{ productId: 'p1', quantity: 2 }], catalog, 'premium');

  assert.deepEqual(result, { ok: true, totalKurus: 18_000 });
});

test('the premium discount is rounded to the nearest kurus', () => {
  const result = priceOrder(
    [{ productId: 'p2', quantity: 1 }], catalog, 'premium');

  assert.deepEqual(result, { ok: true, totalKurus: 300 });
});

test('an order exceeding stock is rejected', () => {
  const result = priceOrder(
    [{ productId: 'p2', quantity: 2 }], catalog, 'standard');

  assert.deepEqual(result, {
    ok: false, error: 'insufficient_stock', productId: 'p2',
  });
});
```

Controller ise humble object hâline gelir: oku (tek sorguda), karar sor, uygula.

```typescript
// src/orders/place-order.ts — application service (humble)
export async function placeOrder(deps: OrderDeps, cmd: PlaceOrder) {
  const ids = cmd.lines.map((l) => l.productId);
  const [user, products] = await Promise.all([
    deps.users.findById(cmd.userId),
    deps.products.findByIds(ids), // Map döner; tek sorgu, ANY($1)
  ]);
  if (!user) return { ok: false as const, error: 'unknown_user' };

  const pricing = priceOrder(cmd.lines, products, user.membership);
  if (!pricing.ok) return pricing;

  // Stok düşme + sipariş + outbox kaydı tek transaction'da
  const order = await deps.orders.create(user.id, cmd.lines, pricing);
  return { ok: true as const, orderId: order.id };
}
```

Ödeme ve e-posta bu örnekte siparişle aynı transaction'da outbox'a yazılan olaylar
üzerinden, ayrı bir süreçte yapılıyor; böylece "para alındı ama sipariş yok"
durumu ortadan kalkıyor. Controller'ı artık birkaç integration testle doğrularsın
([Bölüm 8](#8--integration-testing-neden-gerekli)).

### Controller'da karar verme ikilemi

Her şey bu kadar temiz ayrılmıyor. Bazen domain kararının ortasında bir dış veri
gerekir: örneğin kullanıcı e-postasını değiştirirken yeni e-postanın başka bir
kullanıcıda olmadığı kontrol edilmeli. Bu durumda üç özellik arasında seçim
yapman gerekiyor ve Khorikov'a göre üçüne birden sahip olamazsın:

```mermaid
flowchart TB
    subgraph OPTIONS["Seçenekler"]
        direction LR
        X1["1. Bütün dış okuma/yazmaları<br/>kenara it"]
        X2["2. Out-of-process bağımlılığı<br/>domain'e enjekte et"]
        X3["3. Kararı daha küçük<br/>adımlara böl"]
    end
    subgraph PROPS["Korunan özellikler (üçünden en fazla ikisi)"]
        direction LR
        A["A. Domain model<br/>test edilebilirliği"]
        B["B. Controller<br/>sadeliği"]
        C["C. Performans"]
    end
    X1 --> A
    X1 --> B
    X2 --> B
    X2 --> C
    X3 --> A
    X3 --> C
```

1. **Bütün dış okuma ve yazmaları kenara itmek:** "e-posta kullanılıyor mu"
   bilgisini her istekte önceden okursun, gerekmese bile. Domain saf kalır,
   controller basit kalır, performans düşer.
2. **Out-of-process bağımlılığı domain model'e enjekte etmek:** domain nesnesine
   bir repository verirsin, gerektiğinde kendisi sorar. Performans iyi, controller
   basit, ama domain artık out-of-process bağımlılıkla konuşuyor ve
   overcomplicated kutusuna kayıyor.
3. **Karar sürecini daha küçük adımlara bölmek:** controller önce domain'e
   "değişiklik yapılabilir mi?" diye sorar, gerekiyorsa dış veriyi okur, sonra
   değişikliği yaptırır. Domain saf, performans iyi, ama controller'a karar
   dalları girer.

Khorikov üçüncüyü öneriyor ve controller'daki karmaşıklığı iki teknikle
sınırlıyor.

**CanExecute/Execute kalıbı.** Domain nesnesi, bir işlemin yapılıp yapılamayacağına
karar veren bir metot sunar ve asıl işlem metodu bu kontrolü kendisi de yapar.
Böylece controller kontrolü atlasa bile domain invariant'ı korunur:

```typescript
export class User {
  constructor(
    readonly id: string,
    private email: string,
    private emailConfirmed: boolean,
  ) {}

  canChangeEmail(): string | null {
    return this.emailConfirmed ? 'email_already_confirmed' : null;
  }

  changeEmail(newEmail: string): void {
    const error = this.canChangeEmail();
    // Precondition: controller kontrolü atladıysa bu bir programcı hatası
    if (error) throw new Error(error);
    this.email = newEmail;
  }
}

// Controller: karar domain'de, sıra controller'da
const user = await users.findById(cmd.userId);
const error = user.canChangeEmail();
if (error) return { ok: false, error };
if (await users.emailExists(cmd.newEmail)) {
  return { ok: false, error: 'email_taken' };
}
user.changeEmail(cmd.newEmail);
await users.save(user);
```

Controller'da `if`'ler var ama bunlar karar değil, domain'in kararını uygulama.
`emailExists` kontrolü gerçekten domain dışı bir bilgi; onu ancak veritabanı
bilir. Eşzamanlı iki istek aynı e-postayı alabilir, bu yüzden veritabanında
`email` üzerinde bir **unique index** de olmalı; `emailExists` kontrolü
kullanıcıya iyi bir hata mesajı vermek için, son savunma hattı index.

**Domain event'leri.** Domain model'deki önemli değişiklikleri takip etmenin yolu.
`User.changeEmail` değişikliği bir olay olarak kaydeder (`EmailChanged`);
controller işlem sonunda bu olayları dışarıya (mesaj kuyruğuna) iletir. Böylece
"hangi durumda dışarıya mesaj gidecek" kararı controller'da değil, domain'de
kalır ve unit testle doğrulanır:

```typescript
type EmailChanged = { type: 'EmailChanged'; userId: string; email: string };

export class User {
  readonly events: EmailChanged[] = [];
  // ...
  changeEmail(newEmail: string): void {
    // ...
    if (newEmail === this.email) return; // Değişiklik yok, olay yok
    this.email = newEmail;
    this.events.push({ type: 'EmailChanged', userId: this.id,
      email: newEmail });
  }
}

test('changing to the same email raises no event', () => {
  const user = new User('u-1', 'a@example.com', false);

  user.changeEmail('a@example.com');

  assert.deepEqual(user.events, []);
});
```

### Precondition'ları test etmek

Bir precondition'ı (yukarıdaki `changeEmail`'deki kontrol gibi) test etmeli
misin? Khorikov'un cevabı: precondition **domain açısından anlamlıysa** test et
(onaylanmış e-posta değiştirilemez bir iş kuralıdır). Sadece programcı hatasını
yakalamak için konmuş, domain anlamı olmayan precondition'lar (bir parametrenin
`null` olmaması gibi) test edilmeye değmez.

---

## 8. 🔗 Integration Testing Neden Gerekli?

### Unit testler yetmez

Unit testler domain model'i iyi korur, ama bir uygulamanın çalışması için domain
model'in doğru olması yetmez: SQL sorgularının doğru çalışması, şemanın kodla
uyumlu olması, mesajın doğru formatta kuyruğa düşmesi gerekir. Bunları sadece
gerçek bağımlılıklarla çalışan testler doğrulayabilir.

Bölüm 7'deki tabloya göre integration testlerin işi **controller'ları**
doğrulamak. Unit testler domain model ve algoritmalara, integration testler
controller'lara ve out-of-process bağımlılıklarla iletişime odaklanır.

### Unit ve integration testler arasındaki denge

Integration testler daha çok kod çalıştırdığı için regresyon koruması daha
yüksek, ama daha yavaş ve bakımı daha pahalı. Khorikov'un önerisi:

- Domain'in bütün kenar durumlarını (edge case) **unit testlerle** kontrol et.
- Integration testlerde bir **mutlu yol** (happy path) ve unit testlerin
  kapsayamadığı kenar durumları kontrol et.
- Mutlu yol olarak **en uzun** mutlu yolu seç: bütün out-of-process
  bağımlılıklara dokunan yolu. Tek bir test bütün bağımlılıklarla
  iletişimi kapsayamıyorsa, birden fazla integration test yaz.

```mermaid
flowchart TD
    Q{"Bu senaryo<br/>unit testle<br/>doğrulanabilir mi?"}
    Q -- "Evet (iş kuralı,<br/>hesap, karar)" --> U["Unit test<br/>(domain model)"]
    Q -- "Hayır (sorgu, şema,<br/>unique index, mesaj formatı)" --> F{"Hata anında,<br/>ilk adımda mı<br/>ortaya çıkar?<br/>(fail fast)"}
    F -- "Evet" --> N["Integration test<br/>genelde gerekmez"]
    F -- "Hayır" --> I["Integration test"]
```

**Fail fast ilkesi.** Bazı kenar durumlarında uygulama hemen başarısız olur:
domain bir precondition ihlalinde exception fırlatır ve işlem yarıda kalır.
Bu tür bir hata, kod ilk çalıştırıldığında kendini gösterir; sessizce bozuk veri
üretmez. Khorikov bu durumları integration testle ayrıca doğrulamanın düşük
değerli olduğunu söylüyor. Fail fast, kodu daha güvenilir yapmanın yanında test
ihtiyacını da azaltıyor.

Kural basit: bir senaryo unit testle kapsanamıyorsa ve fail fast ile kendini
göstermiyorsa integration test yaz.

### Managed ve unmanaged bağımlılıklar

Out-of-process bağımlılıklar iki türe ayrılıyor; kitabın mock tavsiyesinin özü
bu ayrım:

- **Managed dependency** (yönetilen): uygulamanın tam kontrolü altındaki
  out-of-process bağımlılık. Onunla kurulan iletişimi dış dünya görmez.
  Tipik örnek, sadece senin uygulamanın eriştiği **veritabanı**. Başka sistemler
  o veritabanına değil, senin API'ne erişir.
- **Unmanaged dependency** (yönetilmeyen): uygulamanın tam kontrolü altında
  olmayan, iletişimi dış dünyadan görülebilen out-of-process bağımlılık. **SMTP
  sunucusu**, başka servislerin dinlediği **mesaj kuyruğu**, **üçüncü taraf
  API**.

Ayrımı belirleyen şey bağımlılığın teknolojisi değil, **kimin gözlemlediği**.
Managed bir bağımlılıkla iletişim implementation detail'dır: veritabanı şemanı
yarın değiştirebilirsin, kimse fark etmez (migration'la birlikte). Unmanaged bir
bağımlılıkla iletişim ise observable behavior'dır: kuyruğa yayınladığın mesajın
formatını değiştirirsen onu okuyan diğer servisler kırılır. Bu iletişim geriye
uyumlu kalmak zorunda.

```mermaid
flowchart TD
    D["Out-of-process bağımlılık"] --> Q1{"Bu iletişimi<br/>başka bir sistem<br/>görüyor ya da ona<br/>dayanıyor mu?"}
    Q1 -- "Hayır, sadece<br/>bizim uygulama" --> M["Managed<br/>(ör. kendi Postgres/Mongo'muz,<br/>kendi Redis cache'imiz)"]
    Q1 -- "Evet" --> UN["Unmanaged<br/>(ör. SMTP, ödeme sağlayıcı,<br/>başka servislerin dinlediği topic)"]
    M --> MR["Integration testte GERÇEĞİNİ kullan<br/>(Testcontainers). Mock'lama:<br/>iletişimi implementation detail."]
    UN --> UR["Integration testte MOCK'LA<br/>(tercihen spy, sistemin kenarında).<br/>Mesajın içeriğini ve sayısını doğrula."]
    Q1 -- "Kısmen: bazı tablolar<br/>başka uygulamalarla paylaşılıyor" --> P["Paylaşılan tablolar unmanaged,<br/>geri kalanı managed"]
```

Bu yüzden Khorikov'un kuralı şöyle özetlenebilir:

> Managed bağımlılıkların gerçek örneklerini kullan; unmanaged bağımlılıkları
> mock'larla değiştir.

Bunun pratikteki karşılığı şu: integration testte veritabanı gerçek (Docker'da),
e-posta gönderen adapter ise bir spy. Veritabanını mock'larsan neyi kaybettiğine
bak:

| Veritabanını mock'larsan | Gerçek veritabanı (container) kullanırsan |
|---|---|
| SQL'deki yazım hatası test geçerken production'da patlar | Sorgu gerçekten çalışır |
| Şema ile kod uyumsuzluğu fark edilmez | Migration'lar test öncesi uygulanır, uyumsuzluk yakalanır |
| Unique index, foreign key, transaction davranışı test edilmez | Constraint ihlali gerçekten oluşur |
| Sorgunun **nasıl** yazıldığına bağlı, kırılgan testler | Sadece sonuca (kayıt var mı, doğru mu) bağlı testler |

Khorikov bir adım daha ileri gidiyor: integration testlerde gerçek veritabanını
kullanamıyorsan (örneğin kurum içi bir kısıt yüzünden), veritabanını mock'layan
integration testler yazma; onlar ancak ek bakım yükü olan unit testlerdir. Bu
durumda domain model'in unit testlerine odaklan. Bugün Testcontainers gibi araçlar
bu kısıtı çoğu ekip için ortadan kaldırdı.

Cache (ör. Redis) ilginç bir ara durum: uygulamanın kendi cache'iyse managed'dır,
gerçeğini kullanırsın. Cache'in **varlığı** genelde bir implementation detail'dır
(cache'i kapatınca davranış aynı kalmalı, sadece yavaşlamalı). Testlerin "cache'e
yazıldı mı" yerine "doğru veri döndü mü, güncellemeden sonra eski veri dönmüyor
mu" sorusunu sorması gerekir.

### Örnek: e-posta değiştirme akışının integration testi

Bölüm 7'deki e-posta değiştirme akışını Postgres ve bir mesaj kuyruğu üzerinden
çalıştıralım. Postgres managed (gerçeği kullanılacak); kuyruktaki `user-events`
topic'ini başka servisler dinliyor, yani unmanaged (spy kullanılacak).

Önce şema. Production'da hangi migration'lar uygulanıyorsa testte de onlar
uygulanır; böylece testteki tablolar ve **index'ler** production ile aynıdır:

```sql
-- migrations/001_users.sql
CREATE TABLE users (
  id               uuid PRIMARY KEY,
  email            text NOT NULL,
  email_confirmed  boolean NOT NULL DEFAULT false
);
-- E-posta tekilliğinin son savunma hattı
CREATE UNIQUE INDEX users_email_lower_key ON users (lower(email));
```

```typescript
// src/db/migrate.ts — production da aynı fonksiyonu kullanır
import { readdir, readFile } from 'node:fs/promises';
import { join } from 'node:path';
import type pg from 'pg';

export async function migrate(pool: pg.Pool, dir = 'migrations') {
  const files = (await readdir(dir)).filter((f) => f.endsWith('.sql'));
  for (const file of files.sort()) {
    await pool.query(await readFile(join(dir, file), 'utf8'));
  }
}
```

(Gerçek bir projede hangi migration'ın uygulandığını bir tabloda tutan bir araç
kullanırsın; burada fikri göstermek için en basit hâli.)

Mesaj kuyruğu için uygulamanın sahip olduğu ince bir arayüz ve onun test spy'ı:

```typescript
// src/messaging/message-bus.ts
export interface MessageBus {
  // Ham mesaj: topic, partition key, serileştirilmiş gövde
  publish(topic: string, key: string, body: string): Promise<void>;
}

// test/support/bus-spy.ts
import assert from 'node:assert/strict';
import type { MessageBus } from '../../src/messaging/message-bus.ts';

type Sent = { topic: string; key: string; body: unknown };

export class BusSpy implements MessageBus {
  readonly #sent: Sent[] = [];

  async publish(topic: string, key: string, body: string): Promise<void> {
    this.#sent.push({ topic, key, body: JSON.parse(body) });
  }

  assertSentExactly(expected: Sent[]): void {
    assert.deepEqual(this.#sent, expected);
  }
}
```

Application service (controller):

```typescript
// src/users/change-email.ts
export type ChangeEmailResult =
  | { ok: true }
  | { ok: false; error: string }; // user_not_found, email_taken, ...

export async function changeEmail(
  deps: { users: UserRepository; bus: MessageBus },
  userId: string,
  newEmail: string,
): Promise<ChangeEmailResult> {
  const user = await deps.users.findById(userId);
  if (!user) return { ok: false, error: 'user_not_found' };

  const error = user.canChangeEmail();
  if (error) return { ok: false, error };
  if (await deps.users.emailExists(newEmail)) {
    return { ok: false, error: 'email_taken' };
  }

  user.changeEmail(newEmail);
  const saved = await deps.users.save(user); // unique ihlali -> false
  if (!saved) return { ok: false, error: 'email_taken' };

  for (const event of user.events) {
    await deps.bus.publish('user-events', event.userId, JSON.stringify({
      ...event, schemaVersion: 1,
    }));
  }
  return { ok: true };
}
```

Mesajın **anahtarı** kullanıcı id'si (aynı kullanıcının olayları aynı partition'a
düşer ve sırası korunur) ve gövdede bir **şema versiyonu** var; tüketiciler format
değişikliklerini buradan anlar. Production'da veritabanı yazması ile yayın arasındaki
tutarsızlık riskini outbox ile çözersin (Bölüm 6); o durumda "kenar", outbox'tan
kuyruğa taşıyan relay'in `publish` çağrısı olur.

Ve integration test:

```typescript
// test/users/change-email.int.test.ts
import { after, before, beforeEach, describe, test } from 'node:test';
import assert from 'node:assert/strict';
import { randomUUID } from 'node:crypto';
import {
  PostgreSqlContainer,
  type StartedPostgreSqlContainer,
} from '@testcontainers/postgresql';
import pg from 'pg';
import { migrate } from '../../src/db/migrate.ts';
import { PgUserRepository } from '../../src/users/pg-user-repository.ts';
import { changeEmail } from '../../src/users/change-email.ts';
import { BusSpy } from '../support/bus-spy.ts';

describe('changeEmail', () => {
  let container: StartedPostgreSqlContainer;
  let pool: pg.Pool;

  before(async () => {
    container = await new PostgreSqlContainer('postgres:17-alpine').start();
    pool = new pg.Pool({
      connectionString: container.getConnectionUri(),
      connectionTimeoutMillis: 5_000, // bağlantı için zaman aşımı
      statement_timeout: 5_000, // sorgu için zaman aşımı
    });
    await migrate(pool); // production ile aynı tablolar ve index'ler
  });

  after(async () => {
    await pool?.end();
    await container?.stop();
  });

  // Temizlik testten ÖNCE: yarıda kalan bir test sonrakini bozamaz
  beforeEach(async () => {
    await pool.query('TRUNCATE users');
  });

  async function insertUser(email: string, confirmed = false) {
    const id = randomUUID();
    await pool.query(
      'INSERT INTO users (id, email, email_confirmed) VALUES ($1, $2, $3)',
      [id, email, confirmed],
    );
    return id;
  }

  async function emailOf(id: string): Promise<string | undefined> {
    const { rows } = await pool.query<{ email: string }>(
      'SELECT email FROM users WHERE id = $1', [id]);
    return rows[0]?.email;
  }

  test('changing email updates the user and announces it', async () => {
    const id = await insertUser('eski@example.com');
    const bus = new BusSpy();

    const result = await changeEmail(
      { users: new PgUserRepository(pool), bus }, id, 'yeni@example.com');

    assert.deepEqual(result, { ok: true });
    assert.equal(await emailOf(id), 'yeni@example.com');
    bus.assertSentExactly([{
      topic: 'user-events',
      key: id,
      body: { type: 'EmailChanged', userId: id,
        email: 'yeni@example.com', schemaVersion: 1 },
    }]);
  });

  test('an email used by someone else is rejected', async () => {
    await insertUser('dolu@example.com');
    const id = await insertUser('eski@example.com');
    const bus = new BusSpy();

    const result = await changeEmail(
      { users: new PgUserRepository(pool), bus }, id, 'DOLU@example.com');

    assert.deepEqual(result, { ok: false, error: 'email_taken' });
    assert.equal(await emailOf(id), 'eski@example.com');
    bus.assertSentExactly([]);
  });

  test('two users racing for one email: exactly one wins', async () => {
    const a = await insertUser('a@example.com');
    const b = await insertUser('b@example.com');
    const deps = { users: new PgUserRepository(pool), bus: new BusSpy() };

    const results = await Promise.all([
      changeEmail(deps, a, 'ortak@example.com'),
      changeEmail(deps, b, 'ortak@example.com'),
    ]);

    const winners = results.filter((r) => r.ok);
    assert.equal(winners.length, 1);
    const emails = [await emailOf(a), await emailOf(b)];
    assert.equal(emails.filter((e) => e === 'ortak@example.com').length, 1);
  });
});
```

Bu testler hakkında birkaç not:

- **İlk test en uzun mutlu yol:** veritabanına hem okuyor hem yazıyor, kuyruğa
  yayın yapıyor. Bütün out-of-process bağımlılıklara dokunuyor.
- **İkinci test**, unit testle kapsanamayacak bir kenar durumu: "e-posta
  kullanılıyor mu" bilgisi veritabanında. Büyük/küçük harf farkının da yakalandığı
  (`DOLU@` ile `dolu@`) bu test, `lower(email)` index'inin ve sorgunun birlikte
  doğru çalıştığını gösteriyor.
- **Üçüncü test**, unique index'in production'daki gibi var olduğunu doğruluyor.
  Testteki şema production migration'larından gelmeseydi ve index unutulsaydı, bu
  test iki kullanıcıya da aynı e-postayı verirdi. Hangi isteğin kazanacağı
  belirsiz, ama test sadece **kesin olanı** (tam bir kazanan) doğruluyor.
- Gösterilmeyen `PgUserRepository`, `emailExists`'te `lower(email) = lower($1)`
  ile sorgular ve `save` sırasında Postgres'in unique ihlali hatasını (`23505`)
  `false`'a çevirir. Üçüncü test bu eşlemenin de doğru olduğunu kanıtlıyor.
- `canChangeEmail`'in "onaylanmış e-posta değiştirilemez" kuralı burada yok;
  o bir domain kuralı ve `User`'ın unit testlerinde. Integration testte tekrar
  etmek, aynı şeyi daha pahalıya test etmek olurdu.
- Spy'ın assertion'ı **tam liste**: hem beklenen mesajın gittiğini hem de başka
  mesaj gitmediğini doğruluyor.

### Bağımlılıklar için interface kullanmak

Birçok kod tabanında her sınıfın bir interface'i vardır (`IUserRepository`,
`UserRepositoryImpl`). Gerekçe genelde "mock'layabilmek için" ya da
"soyutlama için"dır. Khorikov ikisine de itiraz ediyor:

- Tek implementasyonu olan bir interface soyutlama değildir. Soyutlamalar
  keşfedilir, önceden icat edilmez; ikinci bir implementasyon ortaya çıktığında
  interface'e anlamlı bir sebep doğar.
- Mock'lamak için interface gerekir, ama mock'lanması gereken sadece unmanaged
  bağımlılıklar. Managed bağımlılıklar (veritabanı repository'si) gerçeğiyle
  test edildiği için onların interface'e ihtiyacı yok.

Sonuç: interface'leri **unmanaged bağımlılıklar** için kullan (`MessageBus`,
`PaymentGateway`). TypeScript'te yapısal tipleme (structural typing) sayesinde
bu daha da hafif: bir `type` ya da fonksiyon imzası, interface sınıfı yazmadan
aynı işi görür.

### Integration testler için diğer pratikler

- **Domain model sınırlarını açık tut.** Domain sınıfları ayrı bir klasörde ya da
  modülde olsun; neyin unit testle, neyin integration testle test edileceği
  bakınca anlaşılsın.
- **Katman sayısını azalt.** Her ek dolaylılık katmanı (indirection) kodu
  anlamayı zorlaştırır ve testlerin neyi doğruladığını bulanıklaştırır. Khorikov
  çoğu backend için üç katmanı yeterli görüyor: domain, application service,
  altyapı.
- **Döngüsel bağımlılıkları kaldır.** İki sınıf birbirini çağırıyorsa (ör.
  callback'lerle), biri test edilirken diğerini de anlamak gerekir. Bağımlılığı
  tek yönlü yap; çoğu zaman bir dönüş değeri callback'in yerini alabilir.
- **Birden fazla act bölümü integration testte kabul edilebilir.** Bir
  out-of-process bağımlılığı istenen duruma getirmenin tek yolu bir act'i önceden
  çalıştırmaksa (ör. önce kayıt ol, sonra sil), tek testte birden fazla act
  bölümü olabilir. Unit testte bu bir kokudur.

### Logging test edilmeli mi?

Khorikov'un cevabı logun türüne göre değişiyor:

- **Support logging:** destek ekibinin ya da sistem yöneticilerinin takip etmesi
  gereken olaylar ("kullanıcının hesap tipi değişti", "ödeme üç kez reddedildi").
  Bir iş gereksinimidir; observable behavior'ın parçasıdır. Test edilir.
- **Diagnostic logging:** geliştiricinin hata ayıklamak için koyduğu loglar
  ("cache miss", "retry 2/3"). Implementation detail'dır. Test edilmez.

Support logging'i test edilebilir kılmanın yolu, onu bir **domain logger** ya da
domain event'leri ile açık hâle getirmek. Böylece "hangi olay loglanacak" kararı
domain'de kalır ve unit testle doğrulanır; logger'ın kendisi (dosyaya, stdout'a
yazan) kenarda bir unmanaged bağımlılık gibi ele alınır. Log satırının kendisini
string olarak karşılaştırmak ise kırılgandır; yapılandırılmış (structured) log
alanlarını karşılaştır. Loglara kişisel veri (e-posta, telefon) yazmamak da ayrı
bir kural; support log'unda kullanıcıyı id ile an.

---

## 9. 🎯 Mocking Best Practices

### Mock'ları kenarda kullan

Bir unmanaged bağımlılığa giden yol genelde birkaç katmandan geçer:

```mermaid
flowchart LR
    C["Controller"] --> EP["UserEventPublisher<br/>emailChanged(user)"]
    EP --> MB["MessageBus<br/>publish(topic, key, body)"]
    MB --> K["Kafka client<br/>(üçüncü taraf kütüphane)"]
    K --> BROKER["Broker<br/>(dış dünya)"]
    style MB stroke-width:3px
```

Hangisini mock'lamalısın? Khorikov'un cevabı: **unmanaged bağımlılıktan önceki
son tipi**, yani sistemin kenarındaki tipi. Yukarıdaki zincirde bu `MessageBus`.

`UserEventPublisher`'ı mock'larsan test "controller `emailChanged`'i çağırdı mı"
sorusunu sorar. Ama dış dünya `emailChanged` çağrısını görmez; dış dünya topic'e
düşen **mesajı** görür. `UserEventPublisher`'ın mesajı yanlış serileştirmesi,
yanlış topic'e ya da yanlış key ile göndermesi bu testten kaçar. Kenardaki
`MessageBus`'ı mock'larsan test, aradaki bütün katmanları (publisher, serileştirme)
gerçekten çalıştırır ve dış dünyanın gördüğü şeyi doğrular. Hem regresyon
koruması artar hem de aradaki katmanları refactor etmek testi kırmaz.

### Kenarda mock yerine spy

Kenarda elle yazılmış bir spy (yukarıdaki `BusSpy`) bir mock framework'ünden
genelde daha iyidir:

- Assertion kodu spy'ın içinde toplanır, testler kısalır ve okunur.
- Spy, mesaj formatını bilen yardımcı metotlar sunabilir (`assertSentExactly`,
  gövdeyi parse etme).
- Birden fazla test aynı spy'ı yeniden kullanır.

### Çağrı sayısını da doğrula

Bir unmanaged bağımlılıkla iletişimi doğrularken iki şeyi kontrol et:

1. beklenen çağrıların yapıldığını,
2. **beklenmeyen çağrıların yapılmadığını**.

İki kez gönderilen bir "ödeme alındı" mesajı, hiç gönderilmeyen kadar ciddi bir
hata olabilir. `assertSentExactly` gibi tam liste karşılaştıran bir assertion
ikisini birden yapar. "En az bir kez çağrıldı" (`callCount() > 0`) yeterli değil.

### Sadece sahip olduğun tipleri mock'la

Bu kural Steve Freeman ve Nat Pryce'ın *Growing Object-Oriented Software, Guided
by Tests* kitabından: üçüncü taraf kütüphanelerin tiplerini (Kafka client'ı,
SMTP SDK'sı, ödeme sağlayıcısının SDK'sı) doğrudan mock'lama; onların üzerine
kendi **adapter**'ını yaz ve onu mock'la.

Sebepleri:

- Üçüncü taraf kütüphanenin nasıl davrandığını tam bilemezsin. Onu mock'ladığında
  aslında kütüphanenin davranışı hakkındaki **varsayımını** test ediyorsun.
- Kütüphanenin API'si geniş ve senin ihtiyacın dar. Adapter sadece ihtiyacın olan
  kısmı, domain'in dilinde sunar.
- Kütüphane sürüm atladığında değişiklik adapter'da kalır, testlere yayılmaz.

"Kenarda mock'la" ile "sahip olduğun tipi mock'la" birlikte şu anlama geliyor:
üçüncü taraf kütüphanenin üstüne ince bir adapter yaz (`MessageBus`); bu adapter
kenardaki son tip olsun; testte onu mock'la ya da spy ile değiştir.

Adapter'ın kendisi (kütüphaneyi gerçekten çağıran kod) ne olacak? Ona ayrıca,
gerçek bir broker'a karşı çalışan, az sayıda bir integration test yazabilirsin.
Adapter ince olduğu sürece bu testler az ve kararlı olur.

### Mock'lar sadece integration testler için

Domain model out-of-process bağımlılıkla konuşmamalı (Bölüm 7). Bu yüzden domain
model'in unit testlerinde mock'a ihtiyaç olmamalı. Bir unit testte mock
kullanıyorsan ya bir intra-system iletişimi doğruluyorsundur (kırılganlık) ya
da domain model'e out-of-process bir bağımlılık sızmıştır (overcomplicated kod).
Mock'ların yeri, controller'ları test eden integration testlerdir.

### Gerçek broker mı, spy mı?

Khorikov unmanaged bağımlılıklar için mock (tercihen spy) öneriyor. Başka servislerin
dinlediği bir Kafka topic'i unmanaged'dır, dolayısıyla kitabın varsayılanı
`MessageBus`'ı spy ile değiştirmek. Bazı ekipler ise Testcontainers ile gerçek bir
Kafka broker'ı ayağa kaldırıp, testte topic'i okuyarak doğrulamayı tercih ediyor.
Bu, kitabın ilkesiyle çelişmiyor: doğrulanan şey hâlâ **dış dünyanın gördüğü
mesaj** (topic, key, gövde, sayı), sistemin iç iletişimi değil.

| | Kenarda spy | Container'da gerçek broker |
|---|---|---|
| Hız | Çok hızlı | Broker açılışı birkaç saniye; okuma için bekleme gerekir |
| Neyi doğrular | Uygulamanın kenara verdiği mesajı | Mesajın broker'a gerçekten yazıldığını, serileştirmeyi, key/partition'ı, topic ayarlarını |
| Kırılganlık | Düşük | Asenkron okuma yüzünden flaky olmaya daha açık; okumayı zaman aşımıyla sınırlamak gerekir |
| Ne zaman | Varsayılan; controller testlerinin çoğu | Adapter'ın kendi testleri ve en kritik birkaç akış |

Mantıklı bir dağılım: controller'ların integration testlerinde spy, `MessageBus`
adapter'ının kendi testlerinde gerçek broker.

Üçüncü taraf HTTP API'leri (ödeme sağlayıcısı, SMS sağlayıcısı) her durumda
mock'lanır: onları test ortamında gerçekten çağırmak hem yavaş hem güvenilmez,
çoğu zaman da ücretlidir. Adapter'ı (HTTP client'ı saran kod) yerel bir sahte HTTP
sunucusuna karşı test etmek, zaman aşımı ve hata cevaplarını denemenin iyi bir
yolu. Servisler aynı şirket içinde farklı ekiplere aitse, formatın uyumluluğunu
**contract testleri** (ör. Pact) ile korumak bu tabloyu tamamlar
([Test Stratejileri](../pratik/test-stratejileri.md)).

---

## 10. 🗄️ Veritabanını Test Etmek

### Ön koşullar

Gerçek veritabanıyla integration test yazabilmek için birkaç ön koşul gerekiyor.

**Şemayı kaynak kontrolünde tut.** Şema; tablolar, view'lar, index'ler,
stored procedure'ler ve veritabanının çalışması için gereken her şey kod gibi
versiyonlanmalı. Aksi hâlde testlerin hangi şemaya karşı çalıştığını bilemezsin.

**Referans veri de şemanın parçası.** Uygulamanın çalışması için gereken sabit
veri (ör. ülke kodları, sipariş durumları tablosu) migration'larla birlikte
gelmeli.

**Her geliştiricinin ayrı bir veritabanı olsun.** Paylaşılan bir geliştirme
veritabanında testler birbirini bozar, biri şemayı değiştirince herkes etkilenir.
Testcontainers bunu kendiliğinden çözüyor: her test çalıştırması kendi
container'ını açar.

**Migration-based delivery'yi tercih et.** Veritabanını güncellemenin iki yolu var:
*state-based* (hedef şemayı tanımla, bir araç farkı hesaplasın) ve
*migration-based* (her değişikliği açık bir migration adımı olarak yaz). Khorikov
migration-based yaklaşımı öneriyor; çünkü veri dönüşümleri (bir kolonu ikiye
bölmek gibi) ancak açık adımlarla güvenle yapılabiliyor.

### Index'ler production ile aynı olmalı

Testteki şema production'dan farklıysa testler yanlış güven verir. En sık
unutulan kısım **index'ler**: unique index yoksa duplicate kayıt testi geçer;
sorgunun beklediği index yoksa test geçer ama production'da sorgu yavaşlar.

- Postgres gibi migration'larla yönetilen veritabanlarında: test, production'ın
  kullandığı **aynı migration'ları** uygular (yukarıdaki `migrate(pool)`).
- Index'lerin bir yönetim arayüzünden (ör. MongoDB Atlas UI) elle yönetildiği
  durumlarda: index tanımlarını repoda bir dokümanda (ör. `docs/indexes.md`)
  listele ve testte aynı tanımları oluşturan bir yardımcı kullan. Production kodu
  index oluşturmaz; sadece test kurulumu oluşturur.

```typescript
// test/support/mongo.ts
import { MongoDBContainer } from '@testcontainers/mongodb';
import { MongoClient, type Db, type IndexDescription } from 'mongodb';

// docs/indexes.md ile birebir aynı olmalı
const INDEXES: Record<string, IndexDescription[]> = {
  users: [{ key: { emailLower: 1 }, name: 'emailLower_1', unique: true }],
  orders: [{ key: { customerId: 1, createdAt: -1 },
    name: 'customerId_1_createdAt_-1' }],
};

export async function startMongo() {
  const container = await new MongoDBContainer('mongo:8').start();
  const client = new MongoClient(container.getConnectionString(), {
    directConnection: true,
    serverSelectionTimeoutMS: 5_000,
    socketTimeoutMS: 5_000,
  });
  await client.connect();
  const db = client.db('test');
  await createIndexes(db);
  return { container, client, db };
}

async function createIndexes(db: Db): Promise<void> {
  await Promise.all(Object.entries(INDEXES).map(([name, specs]) =>
    db.collection(name).createIndexes(specs)));
}
```

### Transaction'lar ve unit of work

Production kodunda her iş operasyonu (bir controller çağrısı) kendi transaction'ı
ya da unit of work'ü içinde çalışmalı; operasyon ya bütünüyle başarılı olur ya da
hiç etkisi kalmaz.

Testte ise yaygın bir hata, arrange, act ve assert bölümlerini **aynı**
transaction ya da aynı ORM context'i içinde çalıştırmak. ORM'ler (ör. bir
identity map tutan ORM'ler) okunan nesneleri bellekte cache'ler; assert bölümü
veriyi veritabanından değil cache'ten okur ve test, veritabanına hiç yazılmamış
bir değişikliği "doğrular". Khorikov'un önerisi: bir integration testte **en az
üç** ayrı transaction/unit of work kullan; biri arrange, biri act, biri assert
için. Yukarıdaki örnekte `insertUser`, `changeEmail` ve `emailOf` ayrı
sorgularla çalıştığı için bu kendiliğinden sağlanıyor.

### Test verisinin yaşam döngüsü

- **Integration testleri aynı veritabanı üzerinde sıralı çalıştır.** Aynı
  veritabanını paylaşan testleri paralel çalıştırmak, birbirlerinin verisini
  görmelerine yol açar. Ya sıralı çalıştır ya da her paralel işçiye ayrı bir
  veritabanı ver. `node --test` her test dosyasını ayrı bir alt süreçte,
  varsayılan olarak paralel çalıştırır. Her dosya kendi container'ını açıyorsa
  sorun yok; dosyalar tek bir veritabanını paylaşıyorsa `--test-concurrency=1`
  kullan.
- **Veriyi testin başında temizle, sonunda değil.** Test sonunda temizlik yapan
  bir test yarıda kesilirse (debugger, çöken süreç) veritabanında artık bırakır
  ve sonraki test bozulur. Başında temizlemek bu riski ortadan kaldırır.
  Referans veriyi (migration'la gelen) silme.
- **In-memory veritabanı kullanma.** Postgres yerine SQLite gibi bir in-memory
  veritabanı hızlıdır, ama davranışı farklıdır: tipler, kısıtlar, `lower()` ile
  index, transaction izolasyonu, JSON operatörleri. Test geçer, production patlar.
  Production ile aynı veritabanını (aynı ana sürümü) container'da kullan.

```mermaid
sequenceDiagram
    participant R as Test runner
    participant C as Container (Postgres)
    participant T as Test
    R->>C: Dosya başında bir kez başlat
    R->>C: Production migration'larını uygula<br/>(tablolar + index'ler)
    loop Her test
        T->>C: TRUNCATE (başta temizle)
        T->>C: Arrange: veriyi ekle (transaction 1)
        T->>T: Act: controller'ı çağır (transaction 2)
        T->>C: Assert: veriyi oku (transaction 3)
    end
    R->>C: Dosya sonunda durdur
```

### Test kodunu kısaltmak

Integration testler hızla uzar. Kısaltmanın yolları:

- **Arrange için factory yardımcıları** (`insertUser` gibi). Parametrelerin
  varsayılan değerleri olsun; test sadece önemli alanları belirtsin.
- **Assert için okuma yardımcıları** (`emailOf` gibi). Akıcı bir assertion
  yardımcısı da yazılabilir; amaç testte SQL görmemek.
- **Act için yardımcı.** Controller'ı her test aynı bağımlılıklarla çağırıyorsa,
  bağımlılıkları kuran küçük bir fonksiyon yaz.

### Okumaları test etmeli misin?

Yazma işlemleri (insert, update) hatası en pahalı olanlar; veri bozulur ve bozuk
veri yayılır. Khorikov yazmaları kapsamlı, okumaları ise sadece **karmaşık
olanları** test etmeyi öneriyor. Basit bir `SELECT ... WHERE id = $1` için ayrı
test yazmak, değerinden çok bakım maliyeti getirir. Okuma tarafında ORM yerine
elle yazılmış SQL kullanmak da bir seçenek; okumalar zaten domain model'e
ihtiyaç duymaz.

### Repository'leri ayrıca test etmeli misin?

Khorikov'un cevabı genelde hayır. Repository'ler bir controller'ın parçası olarak
integration testlerde zaten çalışıyor. Onları ayrıca test etmek bakım maliyetini
artırır ama regresyon korumasına az şey ekler. İstisna: içinde karmaşık bir
eşleme (mapping) ya da sorgu mantığı olan repository'ler. O mantığı mümkünse
ayrı, saf bir fonksiyona çıkar ve onu unit testle test et.

---

## 11. 🚫 Unit Testing Anti-Pattern'leri

### Private metotları test etmek

Private bir metodu test etmek için onu public yapmak ya da reflection gibi
yollarla çağırmak, testi implementation detail'a bağlar. Private metodu, onu
kullanan public API üzerinden, observable behavior olarak test et.

```typescript
class Signup {
  register(email: string): { ok: boolean; error?: string } {
    if (!Signup.#isValidEmail(email)) {
      return { ok: false, error: 'invalid_email' };
    }
    // ...
    return { ok: true };
  }

  static #isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }
}

// Gerçek bir #private alan dışarıdan çağrılamaz bile.
// Doğrusu: davranışı public API üzerinden test et.
test('registration with a malformed email is rejected', () => {
  const result = new Signup().register('gecersiz');

  assert.deepEqual(result, { ok: false, error: 'invalid_email' });
});
```

Private metot çok karmaşıksa ve public API üzerinden test etmek zorlaşıyorsa,
bu bir **eksik soyutlama** işaretidir. Mantığı ayrı bir sınıfa ya da modüle
(ör. `EmailAddress` value object'i) çıkar; o artık kendi public API'si olan,
doğrudan test edilebilen bir birimdir.

Private bir metot hiçbir public yoldan çalıştırılamıyorsa, ölü koddur; sil.

### Private durumu açığa çıkarmak

Testte kontrol edebilmek için private bir alanı public yapmak da aynı hata.
Örneğin müşterinin `status` alanı sadece indirim hesabını etkiliyorsa, testte
`status`'ü değil, **indirimi** kontrol et. Testler production kodla aynı şekilde
etkileşmeli; production kodun görmediği bir şeyi testin görmesi kırılganlık
demektir.

### Domain bilgisini teste sızdırmak

Testte beklenen değeri, üretim kodundaki algoritmayı tekrar ederek hesaplamak
yaygın bir hata:

```typescript
// Kötü: testteki formül, kodun formülünün kopyası
test('vat is added to the price', () => {
  const price = 10_000;
  assert.equal(withVat(price), Math.round(price * 1.2));
});
```

`withVat` yanlış oran kullanıyorsa ve sen o oranı teste de kopyaladıysan, test
hatayı yakalamaz. Kod değişince testi de "senkronize" etmek gerekir; test bir
uygulama kopyası hâline gelir. Doğrusu, beklenen sonucu **önceden bilinen**,
sabit değerlerle yazmak:

```typescript
for (const [net, gross] of [[10_000, 12_000], [1, 1], [5, 6]] as const) {
  test(`${net} kurus net is ${gross} kurus with 20% vat`, () => {
    assert.equal(withVat(net), gross);
  });
}
```

(1 kuruşun KDV'li hâli `1,2` → `1`, 5 kuruşunki `6`; bu değerler yuvarlama
kuralını da belgeliyor.) Beklenen değerleri bir alan uzmanından ya da elle
hesaplanmış bir tablodan almak da iyi bir pratik.

### Code pollution (test için üretim kodunu kirletmek)

Sadece test için var olan üretim kodu:

```typescript
// Kötü: üretim kodunda test bayrağı
export class Mailer {
  constructor(private readonly isTest: boolean) {}

  async send(msg: Message): Promise<void> {
    if (this.isTest) return; // testte e-posta atma
    // ...
  }
}
```

Bu bayrak production'da yanlışlıkla açılırsa hiç e-posta gitmez ve kimse fark
etmez. Doğrusu, test için ayrı bir implementasyon: üretim kodu bir `Mailer`
arayüzüne bağlı olur, testte spy verilir. Üretim kodunda testi bilen dal kalmaz.
Bir test bayrağı gerçekten gerekiyorsa (ör. lokal ortamda sahte ödeme), bayrağın
production'da **kapalı başarısız olması** (fail closed) gerekir: production
ortamında bu bayrak açıksa uygulama hiç başlamasın.

### Somut sınıfları mock'lamak

Bir sınıfın bir metodunu mock'layıp diğerini gerçek bırakmak (kısmi mock) genelde
o sınıfın iki ayrı sorumluluğu olduğunu gösterir:

```typescript
// Hem HTTP'den teslimat verisi çekiyor hem istatistik hesaplıyor
class DeliveryStats {
  async fetchDeliveries(customerId: string): Promise<Delivery[]> { /* ... */ }
  summarize(deliveries: Delivery[]): Summary { /* ... */ }
}
```

`summarize`'ı test etmek için `fetchDeliveries`'i mock'lamak yerine sınıfı ikiye
böl: `DeliveryGateway` (unmanaged bağımlılığa giden adapter) ve saf bir
`summarizeDeliveries` fonksiyonu. Hesaplama unit testle, gateway gerekiyorsa
integration testle test edilir. Bu Single Responsibility Principle'ın test
tarafından görünüşü.

### Zamanla çalışmak

Zaman bir gizli girdidir. Kodun içinde `new Date()` ya da `Date.now()`
çağırmak, aynı girdilerle farklı sonuç üretir ve testi zamana bağlar.

Khorikov üç yaklaşımı karşılaştırıyor:

1. **Ambient context** (statik bir `Clock.now` alanını testte değiştirmek):
   anti-pattern. Bağımlılığı gizler, testler arasında paylaşılan değiştirilebilir
   bir durum yaratır.
2. **Zamanı servis olarak enjekte etmek** (`deps.now()`): kabul edilebilir.
3. **Zamanı değer olarak geçmek** (`now: Date` parametresi): en iyisi.

Pratikteki kural: zamanı **controller'a servis olarak** enjekte et, controller
domain'e **değer olarak** geçsin. Bölüm 6'daki `issueLoyaltyCoupon` tam olarak
bunu yapıyor: `deps.now()` bir kez çağrılıyor, `decideLoyaltyCoupon`'a `now`
değeri gidiyor. Domain testleri sabit bir `now` ile yazılıyor.

`setTimeout` ve `setInterval` kullanan kodda `node:test`'in `mock.timers`
API'si zamanı ileri sarmanı sağlar; bu, gerçek bekleme yapmadan zaman aşımı ve
retry davranışını test etmenin yolu.

### Genel test hijyeni

Aşağıdakiler kitabın anti-pattern bölümünde değil, ama Bölüm 3'teki kuralların
doğrudan sonuçları:

**Testler birbirine bağımlı olmamalı.** Bir testin ürettiği veriyi (bir id'yi)
başka bir testin kullanması, testleri sıraya bağlar. İlk test kırılınca ikincisi
de kırılır, testler farklı sırada ya da paralel çalıştığında bozulur. Her test
kendi verisini kendi arrange bölümünde oluşturmalı.

**Test içinde döngü ve koşul olmamalı.** Döngü içinde assertion yapan bir test,
dizi boşsa hiçbir şey doğrulamadan geçer:

```typescript
// Kötü: getActiveUsers() boş dönerse test hiçbir şey doğrulamadan geçer
test('active users have a verified email', async () => {
  for (const user of await getActiveUsers()) {
    assert.equal(user.emailVerified, true);
  }
});
```

Doğrusu, testin kendi bilinen verisini oluşturması ve sonucu bir bütün olarak
karşılaştırması:

```typescript
test('only users with a verified email are listed as active', async () => {
  await insertUser({ id: 'u-1', emailVerified: true });
  await insertUser({ id: 'u-2', emailVerified: false });

  const active = await getActiveUsers();

  assert.deepEqual(active.map((u) => u.id), ['u-1']);
});
```

**Dev test (god test) yazma.** Kayıt, giriş, profil güncelleme, sipariş ve
hesap silmeyi tek testte doğrulayan bir test kırıldığında neyin bozulduğunu
söylemez. Her test tek bir davranış birimini doğrulamalı.

---

## 12. 📊 Coverage ve Mutation Testing

### Coverage ne ölçer, ne ölçmez?

Bölüm 1'de geçen özeti açalım. Khorikov iki coverage metriğini inceliyor:

- **Code (line) coverage:** test takımının çalıştırdığı satır sayısının toplam
  satır sayısına oranı.
- **Branch coverage:** test takımının geçtiği dal sayısının (`if`'in iki yolu,
  `switch`'in her kolu) toplam dal sayısına oranı.

Branch coverage daha anlamlı; çünkü line coverage kodun nasıl yazıldığına
duyarlı. Aynı mantık tek satırda yazılınca coverage artar:

```typescript
export function isLongName(name: string): boolean {
  return name.length > 20 ? true : false; // tek satır, iki dal
}

test('a 25 character name is long', () => {
  assert.equal(isLongName('a'.repeat(25)), true);
});
```

Bu tek test line coverage'ı %100 yapar; ama `false` dalı hiç denenmedi. Branch
coverage %50 der. Fonksiyonu üç satıra (`if`, `return true`, `return false`)
bölseydin line coverage %67'ye düşerdi; mantık değişmeden metrik değişti.

İki metriğin de ortak iki sorunu var:

1. **Testin sonucu doğrulayıp doğrulamadığını bilemezler.** Assertion'ı olmayan
   bir test de coverage'ı artırır.

   ```typescript
   test('calculates the total', () => {
     priceOrder(lines, catalog, 'premium'); // sonuç kontrol edilmiyor
   });
   ```

   Bu test `priceOrder`'ın her satırını çalıştırabilir ve hiçbir hatayı yakalamaz.
   Coverage hedefi olan ekiplerde bu tür testler kaçınılmaz olarak ortaya çıkar.
2. **Dış kütüphanelerdeki kod yollarını hesaba katmazlar.** `Number.parseInt`
   çağıran tek satırlık bir fonksiyonun %100 coverage'ı, boş string, negatif sayı,
   `'12abc'` gibi girdilerin denendiği anlamına gelmez.

### Coverage hedefi koymak

Coverage'ı bir **hedef** yapmak sapkın bir teşvik yaratır: ekip, değerli testler
yerine coverage'ı artıran testler yazar (getter testleri, assertion'sız testler).
Khorikov'un önerisi coverage'ı bir göstergeye çevirmek: düşük coverage bir
sorun olduğunu gösterir, yüksek coverage bir şey kanıtlamaz. Coverage raporunu,
test edilmemiş önemli bir **davranış** var mı diye bakmak için kullan.

Bir taban çizgisi (ör. "coverage yeni kodla düşmesin") makul olabilir. Asıl
soru her zaman şu: domain model ve algoritmalar iyi test edildi mi, controller'ların
mutlu yolu integration testle kapsandı mı?

### Mutation testing

> Bu kısım kitapta yok; coverage'ın açığını kapatan bir teknik olarak ekledik.

Mutation testing, testlerin **doğrulama gücünü** ölçer. Araç kodda küçük
değişiklikler (mutant) yapar ve testleri her mutant için yeniden çalıştırır:

```
Orijinal:   if (product.stock < line.quantity)
Mutant 1:   if (product.stock <= line.quantity)   (sınır değişti)
Mutant 2:   if (true)                             (koşul hep doğru)

Testlerden en az biri kırıldı → mutant "öldürüldü"  (iyi)
Bütün testler geçti           → mutant "hayatta kaldı"
                                (bir davranış test edilmiyor)
```

Mutation score, öldürülen mutantların oranıdır. Assertion'sız testler hiçbir
mutantı öldüremez; coverage'ın göremediği sorunu mutation testing görür.

Bedeli hız: her mutant için testlerin (en azından ilgili kısmının) yeniden
çalışması gerekir. Bu yüzden genelde bütün kod tabanında değil, değişen kod üzerinde
ya da domain modülleri üzerinde çalıştırılır. JavaScript/TypeScript için en
yaygın araç [StrykerJS](https://stryker-mutator.io/); hangi test runner'larla
çalıştığını kendi dokümantasyonundan kontrol et. Google'ın mutation testing'i
kod incelemesine entegre etme deneyimi için bkz. [Bölüm 13](#13--sektörden-örnekler).

---

## 13. 🏢 Sektörden Örnekler

> Bu bölüm kitapta yok. Khorikov'un fikirlerinin sektördeki karşılıklarını
> kaynaklarıyla birlikte topladık.

### Google

- **Testing on the Toilet.** Google'da test pratiklerini yaymak için Nisan
  2006'da başlayan, tuvalet kabinlerine asılan tek sayfalık bültenler. Bir kısmı
  [Google Testing Blog](https://testing.googleblog.com/)'da yayımlanıyor.
- **Test karışımı.** *Software Engineering at Google* (O'Reilly, 2020) kitabının
  11. bölümü, test sayısı olarak kabaca %80 dar kapsamlı unit test, %15 integration
  test ve %5 end-to-end test hedeflediklerini söylüyor. Daha önce Mike Wacker'ın
  [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)
  (2015) yazısı ilk tahmin olarak 70/20/10 oranını önermişti. İkisi de oranları
  kesin kural olarak değil, piramidin şeklini korumak için bir başlangıç noktası
  olarak veriyor; Khorikov'un "oran projeye göre değişir" görüşüyle uyumlu.
- **Coverage.** [Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)
  (2020) yazısı, ideal bir sayı olmadığını vurgulayıp genel bir yönerge veriyor:
  %60 "kabul edilebilir", %75 "övgüye değer", %90 "örnek". Şirket genelinde
  zorunlu bir hedef konmadığını, kararın ürün ekibine bırakıldığını da belirtiyor.
- **Flaky testler.** Aynı kitabın 11. bölümüne göre flaky oranı %1'e yaklaştıkça
  testler değer kaybetmeye başlıyor; Google'daki oran yaklaşık %0,15 ve bu bile
  günde binlerce flaky sonuç demek. Khorikov'un "yanlış alarm güveni yok eder"
  argümanının ölçekteki karşılığı bu.
- **Mutation testing.** Goran Petrović ve Marko Ivanković'in "State of Mutation
  Testing at Google" (ICSE-SEIP 2018) makalesi, mutantları bütün kod tabanında
  değil, kod incelemesindeki değişen satırlar üzerinde üretip incelemeciye
  göstermeyi anlatıyor; maliyet sorununu böyle çözüyorlar.
- **Test double'lar.** *Software Engineering at Google*'ın 13. bölümü, gerçek
  implementasyonları test double'lara tercih etmeyi, gerekiyorsa önce fake'leri,
  en son mock framework'lerini kullanmayı öneriyor. Bu, classical okula yakın bir
  duruş.

### Spotify: testing honeycomb

Spotify Engineering blogundaki [Testing of Microservices](https://engineering.atspotify.com/2018/01/testing-of-microservices)
(André Schaffer, 2018) yazısı, mikroservisler için piramit yerine bir **bal
peteği** öneriyor:

```mermaid
flowchart TB
    A["Integrated testler<br/>(çok az, ideal olarak hiç):<br/>başka bir sistemin doğruluğuna<br/>bağlı olarak geçen ya da kırılan testler"]
    B["Integration testler<br/>(çoğunluk):<br/>servisi kendi sınırlarında,<br/>gerçek bağımlılıklarıyla doğrulayan testler"]
    C["Implementation detail testleri<br/>(birkaç tane):<br/>kendi içinde karmaşık,<br/>doğal olarak izole kod parçaları"]
    A --- B --- C
```

Bu model Khorikov'un "piramidin şekli projeye göre değişir" görüşünün somut bir
örneği. Az iş kuralı olan, çoğunlukla veri taşıyan mikroservislerde değerin büyük
kısmı integration testlerden geliyor. Spotify'ın "implementation detail
testleri", Khorikov'un "domain model ve algoritmalar" kutusuna denk düşüyor:
karmaşık ve izole kod.

### J.B. Rainsberger: "Integrated Tests Are A Scam"

Spotify yazısının da atıf yaptığı bu konuşma ve yazı dizisi
([blog](https://blog.thecodewhisperer.com/permalink/integrated-tests-are-a-scam)),
birçok modülü birlikte ve başka sistemlere bağlı olarak doğrulayan **integrated**
testlerle bütün davranışları kapsamaya çalışmanın kombinatoryal olarak imkânsız
olduğunu savunuyor. Önerisi, collaboration ve contract testleriyle (London
okuluna yakın bir yaklaşım) modüller arası sözleşmeleri ayrı ayrı doğrulamak.
Burada "integrated" kelimesi Khorikov'un "integration" testinden daha geniş:
başka ekiplerin sistemlerine bağlı testleri kastediyor. Khorikov'un unmanaged
bağımlılıkları mock'lama önerisi de bu tür bağımlılığı testten çıkarıyor.

---

## 14. 🤖 Yapay Zeka Çağında Unit Testing

> Bu bölüm kitapta yok. Kitabın çerçevesini AI ile test yazmaya uyguluyoruz.

### AI'ın test yazarken düştüğü tipik hatalar

Kod asistanlarına "bu fonksiyonun testlerini yaz" dediğinde gelen testlerde
şu kalıplar sık görülür. Her biri kitabın bir ilkesine ters düşüyor:

| AI'ın eğilimi | İhlal edilen ilke |
|---|---|
| Her bağımlılığı mock'lamak | Managed bağımlılıklar gerçeğiyle test edilir (Bölüm 8) |
| Stub'ların çağrıldığını doğrulamak | Stub'larla etkileşim doğrulanmaz (Bölüm 5) |
| Beklenen değeri koddaki formülle hesaplamak | Domain bilgisini teste sızdırmak (Bölüm 11) |
| Getter, constructor, mapping için test üretmek | Trivial kod test edilmez (Bölüm 7) |
| Private fonksiyonları export edip test etmek | Davranış public API üzerinden test edilir (Bölüm 11) |
| `toHaveBeenCalled()` gibi gevşek assertion'lar | Çağrı sayısı ve içeriği tam doğrulanır (Bölüm 9) |
| Mevcut kodun davranışını "doğru" kabul etmek | Testler gereksinimden yazılır, koddan değil |

Son madde özellikle önemli. AI, kodu okuyup testleri ondan türettiğinde, koddaki
hatayı da beklenen davranış olarak teste yazar. Bu testler sadece **mevcut
durumu** dondurur (characterization test). Mevcut kodu refactor etmeden önce bunu
bilerek istiyorsan faydalı; yeni bir özelliği doğrulamak için zararlı.

Bir de ölçek sorunu var: AI çok hızlı test üretir. Kitabın "test kodu da bir
yükümlülük" argümanı burada daha da önemli hâle geliyor. Bin tane değersiz test,
bakım maliyetini artırırken güveni artırmaz.

### Prompt örnekleri

Zayıf bir prompt:

```
Bu fonksiyon için test yaz.
```

Kitabın ilkelerini kodlayan bir prompt:

```
Bu modülün testlerini yaz. Kurallar:
- Davranışı public API üzerinden test et; private fonksiyonları export etme.
- Domain mantığı için mock kullanma; output-based test tercih et.
- Veritabanı (bizim Postgres'imiz) gerçek olsun: @testcontainers/postgresql,
  production migration'larıyla. Sadece dış sistemlere (ödeme sağlayıcısı,
  e-posta, başka servislerin dinlediği topic) giden çağrıları kenardaki
  adapter'da spy ile doğrula ve tam çağrı listesini karşılaştır.
- Stub'ların çağrıldığını assert etme.
- Beklenen değerleri sabit yaz, koddaki formülü tekrar etme.
- Getter/constructor gibi trivial kod için test yazma.
- node:test + node:assert/strict, AAA düzeni, test başına tek davranış.
- Test adları domain dilinde bir olgu cümlesi olsun
  (ör. "delivery with a past date is invalid"), metot adı içermesin.
- Gereksinimle kod arasında çelişki görürsen testi gereksinime göre yaz ve
  çelişkiyi ayrıca raporla.
```

### AI ile test review

Mevcut test takımını AI'a inceletmek, yeni test yazdırmaktan çoğu zaman daha
değerli:

```
Bu test dosyasını Khorikov'un "Unit Testing" kitabındaki ölçütlere göre incele:
- Hangi testler implementation detail'e bağlı (refactoring'de kırılır)?
- Hangi assertion'lar stub'larla etkileşimi doğruluyor?
- Hangi mock'lar managed bir bağımlılık (kendi veritabanımız, cache'imiz) için?
- Hangi testler beklenen değeri koddaki formülle hesaplıyor?
- Hangi testler trivial kodu test ediyor ve silinebilir?
Her bulgu için dosya:satır ve önerilen düzeltmeyi ver.
```

AI'ın önerdiği her değişikliği yine aynı soruyla kontrol et: bu test kırıldığında
bir hata mı bulmuş olacak, yoksa sadece kodun değiştiğini mi söyleyecek?

---

## 15. 🎬 Özet, Kontrol Listesi ve Kaynaklar

### Kitabın ana fikirleri

| # | Fikir | Kısaca |
|---|---|---|
| 1 | Testin amacı sürdürülebilir büyüme | Testler değişikliği güvenli kılmak için var; her test bir maliyet |
| 2 | Unit test = davranış birimi, hızlı, testlerden izole | Classical okul; unit bir sınıf değil, bir davranış |
| 3 | Dört sütun | Regresyon koruması, refactoring direnci, hız, bakım; değer çarpımla hesaplanır |
| 4 | Refactoring direnci pazarlık konusu değil | Ödünleşim regresyon koruması ile hız arasında yapılır |
| 5 | Observable behavior'ı test et | Implementation detail'a bağlı test yanlış alarm üretir |
| 6 | Mock = dışa giden, stub = içe gelen | Stub'larla etkileşimi asla doğrulama |
| 7 | Output-based > state-based > communication-based | Functional core / mutable shell ile daha çok output-based test |
| 8 | Dört kod türü | Domain'i unit testle, controller'ı integration testle test et; trivial kodu test etme; overcomplicated kodu böl |
| 9 | Managed gerçek, unmanaged mock | Kendi veritabanın container'da gerçek; SMTP, kuyruk, üçüncü taraf API kenarda spy |
| 10 | Integration test: en uzun mutlu yol + unit'in kapsayamadığı kenar durumlar | Fail fast olan durumlar için integration test gerekmez |
| 11 | Veritabanı testleri | Aynı migration'lar ve index'ler, başta temizlik, in-memory veritabanı yok |
| 12 | Anti-pattern'ler | Private test, private durum, domain bilgisi sızdırmak, code pollution, kısmi mock, ambient zaman |

```mermaid
flowchart TD
    CODE["Yeni kod"] --> Q1{"Karmaşık ya da<br/>domain açısından<br/>önemli mi?"}
    Q1 -- "Hayır" --> Q2{"Çok collaborator'ı<br/>var mı?"}
    Q2 -- "Hayır" --> TRIV["Trivial: test yazma"]
    Q2 -- "Evet" --> CTRL["Controller: integration test<br/>(en uzun mutlu yol +<br/>unit'in kapsayamadığı durumlar)"]
    Q1 -- "Evet" --> Q3{"Out-of-process<br/>bağımlılığa ya da çok<br/>collaborator'a dokunuyor mu?"}
    Q3 -- "Evet" --> SPLIT["Overcomplicated:<br/>humble object ile böl"]
    SPLIT --> Q1
    Q3 -- "Hayır" --> DOM["Domain / algoritma:<br/>output-based unit test,<br/>bütün kenar durumlar"]
    CTRL --> DEP{"Bağımlılık başka<br/>sistemlerce gözlemleniyor mu?"}
    DEP -- "Hayır (managed)" --> REAL["Gerçeğini kullan<br/>(Testcontainers)"]
    DEP -- "Evet (unmanaged)" --> SPY["Kenarda spy,<br/>tam çağrı listesi"]
```

### Test yazmadan önce kontrol listesi

- [ ] Bu test hangi **davranışı** doğruluyor? Adı bunu domain dilinde söylüyor mu?
- [ ] Davranış değişmeden kodu yeniden düzenlersem bu test kırılır mı? Kırılırsa
      implementation detail'a bağlı.
- [ ] Kod domain model / algoritma mı, controller mı, trivial mi? Doğru test
      türünü mü seçtim?
- [ ] Mock kullandıysam: bağımlılık unmanaged mı? Managed ise gerçeğini kullan.
- [ ] Mock'u kenardaki son tipte mi kurdum? Çağrı sayısını ve içeriğini tam
      doğruluyor muyum?
- [ ] Stub'ın çağrıldığını assert ediyor muyum? Ediyorsam sil.
- [ ] Beklenen değer sabit mi, yoksa koddaki formülün kopyası mı?
- [ ] Testte `if`, döngü içinde assertion ya da birden fazla act bölümü var mı?
- [ ] Integration testte şema ve index'ler production migration'larından mı geliyor?
      Veri testin başında mı temizleniyor?
- [ ] Zaman, rastgelelik gibi gizli girdiler parametre olarak mı geçiyor?

### Bağlantılı rehberler

- [Refactoring (Fowler)](refactoring-turkce.md): refactoring'in güvenlik ağı olarak
  testler; davranışı koruyan küçük adımlar.
- [Clean Code](clean-code-turkce.md): temiz test kodu ve isimlendirme üzerine.
- [A Philosophy of Software Design](philosophy-of-software-design-turkce.md):
  derin modüller; Khorikov'un "domain derin, controller geniş" ayrımına başka bir
  açıdan bakış.
- [Test Stratejileri](../pratik/test-stratejileri.md): test piramidi, contract
  testleri, test ortamları.

### Kaynaklar

- Vladimir Khorikov, *Unit Testing: Principles, Practices, and Patterns*, Manning,
  2020.
- Vladimir Khorikov, [Enterprise Craftsmanship](https://enterprisecraftsmanship.com/)
  blogu.
- Gerard Meszaros, *xUnit Test Patterns: Refactoring Test Code*, Addison-Wesley,
  2007.
- Steve Freeman, Nat Pryce, *Growing Object-Oriented Software, Guided by Tests*,
  Addison-Wesley, 2009.
- Kent Beck, *Test-Driven Development: By Example*, Addison-Wesley, 2002.
- Martin Fowler, [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html).
- Martin Fowler, [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html).
- Gary Bernhardt, [Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell)
  (screencast, 2012).
- Titus Winters, Tom Manshreck, Hyrum Wright (ed.), *Software Engineering at
  Google*, O'Reilly, 2020: [Bölüm 11: Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html),
  [Bölüm 13: Test Doubles](https://abseil.io/resources/swe-book/html/ch13.html).
- Mike Wacker, [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html),
  Google Testing Blog, 2015.
- Carlos Arguelles, Marko Ivanković, Adam Bender, [Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html),
  Google Testing Blog, 2020.
- Goran Petrović, Marko Ivanković, "State of Mutation Testing at Google",
  ICSE-SEIP 2018.
- André Schaffer, [Testing of Microservices](https://engineering.atspotify.com/2018/01/testing-of-microservices),
  Spotify Engineering, 2018.
- J.B. Rainsberger, [Integrated Tests Are A Scam](https://blog.thecodewhisperer.com/permalink/integrated-tests-are-a-scam).
- [Node.js test runner dokümantasyonu](https://nodejs.org/api/test.html).
- [Testcontainers for Node.js](https://node.testcontainers.org/).
- [StrykerJS](https://stryker-mutator.io/).

---

> Bir testi yazmadan önce sorulacak tek soru: bu test kırıldığında bana bir hata
> mı gösterecek, yoksa sadece kodu değiştirdiğimi mi? İlki test takımına değer
> katar, ikincisi bakım yükü ekler.
