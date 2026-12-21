# 🔧 Refactoring — Improving the Design of Existing Code — Türkçe Kapsamlı Rehber

> **Kitap:** Martin Fowler, *Refactoring: Improving the Design of Existing Code*,
> ikinci baskı (Addison-Wesley, 2018). Code smell bölümü Kent Beck ile birlikte
> yazıldı. Kitabın ilk baskısı 1999'da Java örnekleriyle çıkmıştı; ikinci baskı
> örnekleri JavaScript'e taşıdı ve kataloğu baştan düzenledi.

Bu rehber kitabın çevirisi değil. Kitabın fikirlerini kendi örneklerimizle,
TypeScript (Node 24) üzerinden anlatıyor. Kitaptan yalnızca kısa alıntılar var;
geri kalanı yorum ve açıklama.

Kitabın asıl katkısı şu: mevcut kodu iyileştirmeyi sezgiye bırakmıyor. Her
iyileştirmeyi isimli, küçük, davranışı koruyan bir dönüşüme çeviriyor. 2. baskıdaki
katalogda **61 refactoring** var; [refactoring.com/catalog](https://refactoring.com/catalog/)
sitesinde bunlara web'e özel birkaç tane daha ekleniyor (ör. *Replace Magic Literal*,
*Replace Error Code with Exception*).

Rehberi okurken aklında tutman gereken üç fikir:

1. Refactoring **davranışı değiştirmez**. Davranış değişiyorsa yaptığın şey başka bir iş.
2. Refactoring **küçük adımlarla** yapılır. Kod hiçbir an uzun süre kırık kalmaz.
3. Bu ancak **iyi bir test takımı** varsa güvenlidir. Testler olmadan yaptığın şey
   "kodu değiştirip umut etmek"tir.

Yapay zeka asistanlarıyla kod üretmenin olağan hâle geldiği bugün bu üç fikir daha da
önemli. AI çok hızlı kod üretiyor ve o kod da koku biriktiriyor. Bu birikimi kontrol
altında tutmanın yolu, testlerin koruması altında sürekli refactoring yapmak
([Bölüm 19](#19--yapay-zeka-çağında-refactoring)).

---

## 📖 İçindekiler

1. [Refactoring Nedir?](#1--refactoring-nedir)
2. [Kitabın Açılış Örneği ve Kendi Örneğimiz](#2--kitabın-açılış-örneği-ve-kendi-örneğimiz)
3. [Neden Refactoring?](#3--neden-refactoring)
4. [Ne Zaman Refactoring Yapmalı?](#4--ne-zaman-refactoring-yapmalı)
5. [Testler: Refactoring'in Güvenlik Ağı](#5--testler-refactoringin-güvenlik-ağı)
6. [Code Smells — Kötü Kokular](#6--code-smells--kötü-kokular)
7. [Temel Refactoring'ler](#7--temel-refactoringler)
8. [Kapsülleme](#8--kapsülleme)
9. [Özellikleri Taşımak](#9--özellikleri-taşımak)
10. [Veriyi Düzenlemek](#10--veriyi-düzenlemek)
11. [Koşullu Mantığı Sadeleştirmek](#11--koşullu-mantığı-sadeleştirmek)
12. [API Refactoring'leri](#12--api-refactoringleri)
13. [Kalıtımla Çalışmak](#13--kalıtımla-çalışmak)
14. [Büyük Refactoring'ler: Mimari Ölçek](#14--büyük-refactoringler-mimari-ölçek)
15. [Refactoring'in Zorlukları ve Maliyeti](#15--refactoringin-zorlukları-ve-maliyeti)
16. [Refactoring ve Performans](#16--refactoring-ve-performans)
17. [Günlük Çalışma Akışı ve Araçlar](#17--günlük-çalışma-akışı-ve-araçlar)
18. [Büyük Ölçekte Refactoring](#18--büyük-ölçekte-refactoring)
19. [Yapay Zeka Çağında Refactoring](#19--yapay-zeka-çağında-refactoring)
20. [Özet, Anti-Pattern'ler ve Kaynaklar](#20--özet-anti-patternler-ve-kaynaklar)

---

## 1. 🔄 Refactoring Nedir?

### Tanım

Fowler kelimeyi iki anlamda kullanır:

- **İsim olarak (a refactoring):** Yazılımın iç yapısında yapılan, onu anlamayı
  kolaylaştıran ve değiştirmeyi ucuzlatan, ama **gözlemlenebilir davranışını
  değiştirmeyen** tek bir dönüşüm. *Extract Function* bir refactoring'dir.
- **Fiil olarak (to refactor):** Bu dönüşümlerden bir diziyi art arda uygulayarak
  kodu yeniden yapılandırmak.

Tanımdaki iki ifade önemli:

**"Gözlemlenebilir davranış"** kodu kullanan tarafın gördüğü şeydir: dönüş değerleri,
fırlatılan hatalar, veritabanına yazılanlar, gönderilen mesajlar, ekrana basılanlar.
Değişebilecek şeyler ise:

- **İç yapı:** fonksiyonlar bölünür, sınıflar doğar, modüller taşınır.
- **Performans:** biraz hızlanabilir ya da yavaşlayabilir
  ([Bölüm 16](#16--refactoring-ve-performans)).
- **İç arayüzler:** modül içindeki private fonksiyonların imzaları.

Bu son madde, testlerin nasıl yazıldığı konusunda bir şey söyler. Testler iç yapıya
(private fonksiyonlara, mock'lanan iç çağrılara) bağlıysa, davranış aynı kalsa bile
refactoring testleri kırar. Bu tür testler refactoring'i engeller.
[Bölüm 5](#5--testler-refactoringin-güvenlik-ağı) bunu ayrıca ele alıyor.

**"Anlamayı kolaylaştıran, değiştirmeyi ucuzlatan"** ifadesi refactoring'in amacını
söyler. Amaç estetik değil, ekonomik. Kodu "güzel" olduğu için değil, bir sonraki
değişikliği daha ucuz yapmak için düzenliyoruz. Bu yüzden Fowler, performans
optimizasyonunu refactoring'den ayırır: optimizasyon da davranışı korur ama kodu
genelde *daha zor* anlaşılır hâle getirir.

### Refactoring, Restructuring ve Rewrite Farkı

Günlük dilde "refactor ediyorum" çoğu zaman "kodu karıştırıyorum" anlamında kullanılır.
Fowler burada katıdır: birisi "refactoring yaparken kod iki gün kırık kaldı" diyorsa,
yaptığı şey refactoring değildir. Daha genel terim *restructuring* olabilir.

| | Refactoring | Restructuring (genel yeniden düzenleme) | Rewrite (yeniden yazma) |
|---|---|---|---|
| Adım büyüklüğü | Dakikalar | Saatler/günler | Haftalar/aylar |
| Testler | Her adımdan sonra yeşil | Arada kırmızı kalabilir | Yeni sistem için yeniden yazılır |
| Kod çalışır mı? | Her an | Arada çalışmayabilir | Eski ve yeni paralel yaşar |
| Geri alma | `git revert` tek commit | Zor | Çok zor |
| Risk | Düşük | Orta | Yüksek |

Rewrite bazen doğru karardır, ama nadiren. Joel Spolsky'nin 2000 tarihli
"Things You Should Never Do" yazısı Netscape'in tarayıcıyı sıfırdan yazma kararını
sıkça anılan bir uyarı örneği olarak anlatır. Kod tabanının içindeki küçük bug
düzeltmeleri ve kenar durum bilgileri, yeniden yazınca kaybolur. Rewrite'ı
düşünmeden önce şunu sor: "Bunu adım adım iyileştiremez miyim?" Büyük sistemler
için bile cevap çoğu zaman evettir ([Strangler Fig](#strangler-fig-kademeli-değiştirme)).

### Two Hats: Kent Beck'in İki Şapka Metaforu

Fowler, Kent Beck'ten aldığı bir metaforla çalışmayı ikiye ayırır. Elinde iki şapka var
ve aynı anda yalnızca birini takabilirsin:

- **Özellik ekleme şapkası:** Yeni davranış ekliyorsun. Yeni testler yazıyorsun ve
  onları geçirmeye çalışıyorsun. Mevcut kodun yapısını değiştirmiyorsun.
- **Refactoring şapkası:** Davranış değişmiyor. Yeni test eklemiyorsun (eksik bir test
  fark etmediysen). Mevcut testler her adımdan sonra geçmeye devam ediyor.

```mermaid
stateDiagram-v2
    direction LR
    state "Özellik şapkası" as F
    state "Refactoring şapkası" as R
    [*] --> F
    F --> F: yeni test yaz, geçir
    F --> R: "kod buna uygun değil" fark ettin
    R --> R: küçük adım + testler yeşil
    R --> F: yapı hazır, commit at
    F --> [*]: özellik bitti, commit at
```

Şapka değişimi günde onlarca kez olabilir. Önemli olan, *şu an hangi şapkayı
taktığını bilmek*. İkisini karıştırınca şu olur: bir test kırıldığında sebebin yeni
davranış mı yoksa yapı değişikliği mi olduğunu ayırt edemezsin. Code review'da da
aynı sorun yaşanır. 400 satırlık bir diff'in hangi kısmı davranış değiştiriyor,
hangisi sadece taşıma, okuyan anlayamaz.

Pratik karşılığı: refactoring commit'leri ile davranış commit'lerini ayır.

```text
refactor: extract pricing rules from checkout
refactor: rename amt to amountInKurus
feat: add coupon support to checkout
```

---

## 2. 🎬 Kitabın Açılış Örneği ve Kendi Örneğimiz

### Kitap ne gösteriyor?

> **Düzeltme notu:** Bu rehberin eski sürümü kitabın açılış örneğini "video kiralama
> mağazası" olarak anlatıyordu. O örnek **1. baskıya** (1999) aittir. 2. baskıda
> Fowler örneği değiştirdi: bir **tiyatro topluluğunun** müşterilerine kestiği faturayı
> yazdıran `statement` fonksiyonu.

İkinci baskının ilk bölümü refactoring'i tanımlamadan önce *gösterir*. Senaryo kısaca şu:
Bir tiyatro topluluğu oyun sahneliyor. Oyunlar türe göre (trajedi, komedi) farklı
fiyatlanıyor ve müşteriye "volume credits" adında sadakat puanı veriliyor. Tek bir
fonksiyon hem tutarı hesaplıyor, hem puanı hesaplıyor, hem de metin faturayı
biçimlendiriyor. Kod çalışıyor. Sorun, iki yeni istek geldiğinde başlıyor: faturanın
HTML sürümü isteniyor ve yeni oyun türleri eklenecek.

Fowler burada kitabın ana kuralını koyar (serbest çeviri):
eklemen gereken özellik için kod uygun yapıda değilse, **önce kodu özelliği eklemesi
kolay olacak şekilde refactor et, sonra özelliği ekle.**

Bölüm, üç aşamada ilerler. Her adımdan sonra testler çalıştırılır:

```mermaid
flowchart TD
    A["Tek büyük statement fonksiyonu"] --> B["Aşama 1: Parçala"]
    B --> B1["Extract Function: tutar ve puan hesapları"]
    B --> B2["Replace Temp with Query, Inline Variable"]
    B --> B3["Split Loop + Slide Statements: toplamlar ayrılır"]
    B1 & B2 & B3 --> C["Aşama 2: Split Phase"]
    C --> C1["Hesaplama: ara veri yapısı üretir"]
    C --> C2["Sunum: metin ve HTML renderer"]
    C1 & C2 --> D["Aşama 3: Replace Conditional with Polymorphism"]
    D --> D1["Her tür için bir hesaplayıcı sınıf"]
    D --> D2["Factory fonksiyonu doğru sınıfı seçer"]
```

Bölümün iki dersi:

1. Adımlar **gülünç derecede küçük**. Bir değişkeni inline etmek, bir fonksiyonu
   yeniden adlandırmak, sonra testleri çalıştırmak. Bu yavaş gibi görünür ama hata
   yaptığında sebebi son 30 saniyede yazdığın satırdadır.
2. Bu küçük adımlar birikince yapı ciddi şekilde değişir: yeni bir çıktı formatı
   yeni bir renderer demektir, yeni bir tür yeni bir sınıf.

Kitaptaki kodu buraya kopyalamak yerine aynı yolculuğu kendi örneğimizle yapalım.

### Kendi örneğimiz: e-ticaret sipariş fişi

Bir e-ticaret sitesi sipariş sonrası metin fişi üretiyor. Kurallar:

- Kitaplarda 3 ve üzeri adette %10 indirim var.
- Elektronik ürünlere satır başına sabit 25 TL sigorta ücreti ekleniyor.
- Her 100 TL için 1 puan veriliyor. Kitaplarda ayrıca adet başına 1 puan var.
- Para birimleri **kuruş cinsinden tam sayı** olarak tutuluyor. Neden: `0.1 + 0.2`
  JavaScript'te `0.30000000000000004` eder. Parayı float ile tutmak yuvarlama
  hatası biriktirir.

Ortak tipler:

```typescript
export type Category = 'book' | 'electronics' | 'food';

export interface Product {
  readonly id: string;
  readonly name: string;
  readonly category: Category;
}

export interface Line {
  readonly productId: string;
  readonly quantity: number;
  readonly unitPrice: number; // kuruş
}

export interface Order {
  readonly customer: string;
  readonly lines: readonly Line[];
}

const tryFormat = new Intl.NumberFormat('tr-TR', {
  style: 'currency',
  currency: 'TRY',
});

export const formatTry = (kurus: number): string =>
  tryFormat.format(kurus / 100);
```

**Başlangıç kodu.** Çalışıyor, testi yok, her şey tek fonksiyonda:

```typescript
export function receipt(
  order: Order,
  products: ReadonlyMap<string, Product>,
): string {
  let total = 0;
  let points = 0;
  let out = `Fiş: ${order.customer}\n`;
  for (const line of order.lines) {
    const product = products.get(line.productId)!;
    let amount = line.quantity * line.unitPrice;
    switch (product.category) {
      case 'book':
        if (line.quantity >= 3) amount = Math.round(amount * 0.9);
        break;
      case 'electronics':
        amount += 2_500;
        break;
      case 'food':
        break;
      default:
        throw new Error(`bilinmeyen kategori: ${product.category}`);
    }
    points += Math.floor(amount / 10_000);
    if (product.category === 'book') points += line.quantity;
    const price = formatTry(amount);
    out += `  ${product.name}: ${price} (${line.quantity} adet)\n`;
    total += amount;
  }
  out += `Toplam: ${formatTry(total)}\n`;
  out += `Kazanılan puan: ${points}\n`;
  return out;
}
```

Bu kodda yanlış bir şey yok gibi görünüyor. 30 satır, okunabilir. Sorun yeni
istekler geldiğinde çıkıyor: "HTML fiş de lazım" ve "kozmetik kategorisi eklenecek,
farklı indirim kuralıyla". İlki için ya bu fonksiyonu kopyalayacağız (hesap mantığı
iki yerde yaşar) ya da içine `if (html)` bayrakları serpeceğiz. İkincisi için switch
ve aşağıdaki `if (product.category === 'book')` satırı birlikte değişmeli. Bu ikinci
satırı unutmak kolay, çünkü kategori mantığı iki ayrı yere dağılmış.

#### Adım 0: Davranışı kilitleyen test

Refactoring'e başlamadan önce mevcut çıktıyı kilitleyen bir test yazıyoruz.
Node 24'ün yerleşik test koşucusu yeterli:

```typescript
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { receipt } from './receipt.ts';
import { order, products } from './fixtures.ts';

// Beklenen metni bir kez mevcut koddan ürettik ve buraya
// yapıştırdık: amaç "doğru" çıktıyı değil, "bugünkü"
// çıktıyı korumak.
const EXPECTED = [
  'Fiş: Ayşe',
  '  Refactoring: ₺1.215,00 (3 adet)',
  '  Kulaklık: ₺1.525,00 (1 adet)',
  '  Kahve: ₺300,00 (2 adet)',
  'Toplam: ₺3.040,00',
  'Kazanılan puan: 33',
  '',
].join('\n');

test('receipt mevcut çıktıyı korur', () => {
  assert.equal(receipt(order, products), EXPECTED);
});
```

Fixture'da üç kitap 450 TL'den (indirimle 1.215 TL), bir kulaklık 1.500 TL
(sigortayla 1.525 TL) ve iki kahve 150 TL'den var. Puan: kitap satırından
`floor(121_500 / 10_000)` = 12 artı 3 adet, kulaklıktan 15, kahveden 3; toplam 33.

Bu hesabı burada sadece açıklamak için yaptık. Gerçekte beklenen metni **kafandan
hesaplama, mevcut koddan üret**: testi önce boş beklentiyle çalıştır, hata
mesajındaki gerçek çıktıyı kopyala. Elle hesaplarsan kendi hatanı teste gömersin.

Bu tür bir teste *characterization test* denir
([Bölüm 5](#characterization-test-mevcut-davranışı-kilitlemek)). Tek bir fixture
yetmez. Her kategori için, sınır değerleri (2 ve 3 kitap) ve bilinmeyen ürün
durumu için ayrı vakalar ekle. Refactoring'in güvenliği testin kapsamı kadardır.

#### Adım 1: Extract Function — satır tutarı ve puan

Switch bloğu tek bir soruyu cevaplıyor: "bu satırın tutarı ne?" Bunu adı olan bir
fonksiyona çıkarıyoruz. Aynısını puan hesabı için de yapıyoruz:

```typescript
function amountFor(line: Line, product: Product): number {
  const gross = line.quantity * line.unitPrice;
  switch (product.category) {
    case 'book':
      return line.quantity >= 3 ? Math.round(gross * 0.9) : gross;
    case 'electronics':
      return gross + 2_500;
    case 'food':
      return gross;
    default:
      throw new Error(`bilinmeyen kategori: ${product.category}`);
  }
}

function pointsFor(line: Line, product: Product, amount: number) {
  const base = Math.floor(amount / 10_000);
  return product.category === 'book' ? base + line.quantity : base;
}
```

Fonksiyonu çıkarırken `let amount` değişkeni ve ona yapılan atamalar `return`
ifadelerine dönüştü. Değişken yeniden atanmadığı için kodu takip etmek kolaylaştı.
Testi çalıştır, yeşil, commit.

#### Adım 2: Split Loop ve Replace Loop with Pipeline

Döngü üç iş yapıyor: satırları biçimlendiriyor, toplamı topluyor, puanı topluyor.
Bunları ayırınca her biri bağımsız okunabilir ve taşınabilir hâle gelir. Önce
toplamları ayrı döngülere, sonra pipeline'a çeviriyoruz:

```typescript
const sum = (xs: readonly number[]): number =>
  xs.reduce((acc, x) => acc + x, 0);
```

Aynı listeyi üç kez dolaşmak performans kaybı mı? Sipariş başına birkaç satır için
ölçülemeyecek kadar küçük. Ölçülebilir bir fark çıkarsa döngüler sonradan
birleştirilebilir ([Bölüm 16](#16--refactoring-ve-performans)).

#### Adım 3: Split Phase — hesaplama ve sunum

Asıl hamle bu. Fonksiyon iki farklı iş yapıyor: **hesaplamak** ve **biçimlendirmek**.
Bunları bir ara veri yapısıyla ayırıyoruz. Hesaplama fazı `ReceiptData` üretir;
sunum fazı onu metne veya HTML'e çevirir:

```typescript
export interface ReceiptLine {
  readonly name: string;
  readonly quantity: number;
  readonly amount: number; // kuruş
  readonly points: number;
}

export interface ReceiptData {
  readonly customer: string;
  readonly lines: readonly ReceiptLine[];
  readonly total: number;
  readonly points: number;
}

export function buildReceipt(
  order: Order,
  products: ReadonlyMap<string, Product>,
): ReceiptData {
  const lines = order.lines.map((line) => {
    const product = products.get(line.productId)!;
    const amount = amountFor(line, product);
    return {
      name: product.name,
      quantity: line.quantity,
      amount,
      points: pointsFor(line, product, amount),
    };
  });
  return {
    customer: order.customer,
    lines,
    total: sum(lines.map((l) => l.amount)),
    points: sum(lines.map((l) => l.points)),
  };
}

export function renderText(data: ReceiptData): string {
  const rows = data.lines.map(
    (l) => `  ${l.name}: ${formatTry(l.amount)} (${l.quantity} adet)`,
  );
  const body = [
    `Fiş: ${data.customer}`,
    ...rows,
    `Toplam: ${formatTry(data.total)}`,
    `Kazanılan puan: ${data.points}`,
  ];
  return body.join('\n') + '\n';
}

export const receipt = (
  order: Order,
  products: ReadonlyMap<string, Product>,
): string => renderText(buildReceipt(order, products));
```

`receipt` fonksiyonunun imzası ve çıktısı aynı kaldı. Characterization testi hiç
değişmeden geçiyor. Çıktının sonundaki `'\n'` detayına dikkat: eski kod her satırı
`\n` ile bitiriyordu, `join('\n') + '\n'` aynı metni üretir. Refactoring'de bu tür
"neredeyse aynı" farklar en sık yapılan hatadır. Test bunları yakalar.

Artık HTML fiş, hesaplama koduna dokunmadan eklenebilir:

```typescript
const escapeHtml = (s: string): string =>
  s.replace(/[&<>"']/g, (c) => `&#${c.charCodeAt(0)};`);

export function renderHtml(data: ReceiptData): string {
  const rows = data.lines
    .map((l) => {
      const name = escapeHtml(l.name);
      const price = formatTry(l.amount);
      return `<li>${name}: ${price} (${l.quantity} adet)</li>`;
    })
    .join('');
  return [
    `<h1>Fiş: ${escapeHtml(data.customer)}</h1>`,
    `<ul>${rows}</ul>`,
    `<p>Toplam: ${formatTry(data.total)}</p>`,
    `<p>Kazanılan puan: ${data.points}</p>`,
  ].join('\n');
}
```

`renderHtml` yeni bir davranış. Onu eklerken özellik şapkasını taktık ve yeni testler
yazdık. Refactoring ile özellik eklemenin ayrı commit'lerde olduğuna dikkat.

#### Adım 4: Replace Conditional with Polymorphism

Kategoriye göre dallanma hâlâ iki fonksiyonda (`amountFor` ve `pointsFor`). Yeni bir
kategori eklemek iki yeri değiştirmek demek. Her kategorinin kurallarını tek bir
yerde toplayalım:

```typescript
interface Pricing {
  amount(line: Line): number;
  points(line: Line, amount: number): number;
}

const INSURANCE_FEE = 2_500; // kuruş, elektronik satır başı

class StandardPricing implements Pricing {
  amount(line: Line): number {
    return line.quantity * line.unitPrice;
  }
  points(_line: Line, amount: number): number {
    return Math.floor(amount / 10_000);
  }
}

class BookPricing extends StandardPricing {
  override amount(line: Line): number {
    const gross = super.amount(line);
    // Kampanya kuralı: 3+ kitapta %10; kuruşa yuvarla.
    return line.quantity >= 3 ? Math.round(gross * 0.9) : gross;
  }
  override points(line: Line, amount: number): number {
    return super.points(line, amount) + line.quantity;
  }
}

class ElectronicsPricing extends StandardPricing {
  override amount(line: Line): number {
    return super.amount(line) + INSURANCE_FEE;
  }
}

const PRICING: Record<Category, Pricing> = {
  book: new BookPricing(),
  electronics: new ElectronicsPricing(),
  food: new StandardPricing(),
};

function pricingFor(category: Category): Pricing {
  const pricing = PRICING[category];
  // Kategori DB'den gelir; tip sistemi çalışma anında
  // korumaz. Eski switch'in hatasını aynen koruyoruz.
  if (!pricing) throw new Error(`bilinmeyen kategori: ${category}`);
  return pricing;
}
```

`buildReceipt` içinde `amountFor`/`pointsFor` yerine `pricingFor(product.category)`
kullanılıyor. `Record<Category, Pricing>` tipi bir bonus veriyor: `Category`
birleşimine `'cosmetics'` eklediğinde TypeScript, `PRICING` nesnesinde eksik anahtar
olduğu için derleme hatası verir. Kategori eklemeyi unutmak artık mümkün değil.

```mermaid
flowchart LR
    subgraph BEFORE["Önce"]
        R1["receipt()"] --> S1["switch kategori"]
        R1 --> P1["if kitap ise puan"]
        R1 --> F1["metin biçimlendirme"]
    end
    subgraph AFTER["Sonra"]
        R2["receipt()"] --> B2["buildReceipt()"]
        R2 --> T2["renderText()"]
        H2["renderHtml()"] -.-> B2
        B2 --> PF["pricingFor()"]
        PF --> BP["BookPricing"]
        PF --> EP["ElectronicsPricing"]
        PF --> SP["StandardPricing"]
    end
```

#### Davranış değişikliği ayrı bir şapkadır

Başlangıç kodundaki `products.get(line.productId)!` satırı bir bug barındırıyor.
Ürün bulunamazsa `!` derleyiciyi susturur ve çalışma anında anlamsız bir
`TypeError: Cannot read properties of undefined` alırsın. Bunu açık bir hataya
çevirmek iyi fikir, ama bu **davranış değişikliği**: fırlatılan hata tipi ve mesajı
değişiyor. Refactoring commit'lerinin içine gizlenmemeli. Ayrı bir commit, ayrı bir
test:

```typescript
function productFor(
  line: Line,
  products: ReadonlyMap<string, Product>,
): Product {
  const product = products.get(line.productId);
  if (!product) throw new Error(`ürün yok: ${line.productId}`);
  return product;
}
```

### Bu örnekten çıkan dersler

- Hiçbir adım birkaç dakikadan uzun sürmedi ve her adımdan sonra test yeşildi.
- En değerli adım Split Phase oldu. Hesaplama ve sunumu ayırmak, yeni çıktı
  formatlarını ucuzlattı.
- Polimorfizm her switch için şart değil. Bu örnekte iki ayrı fonksiyonda aynı
  kategori dallanması olduğu için anlamlı oldu
  ([Repeated Switches](#smell-12-repeated-switches-tekrarlanan-switchler)).
- Bug'ı fark ettik ama refactoring sırasında düzeltmedik. Not aldık, şapka
  değiştirip ayrıca düzelttik.

---

## 3. 💡 Neden Refactoring?

Fowler refactoring'i ahlaki bir mesele olarak sunmaz ("temiz kod yazmak doğrudur").
Argümanı ekonomiktir: refactoring yazılımı **daha hızlı** geliştirmeni sağlar.

### Tasarımı çürümekten korur

Refactoring yapılmayan kodda her değişiklik kısa vadeli bir hedefle yapılır: "şu
özelliği çalıştır". Kodu yazan kişi yapının bütününü düşünmeden ekleme yapar. Zamanla
yapı kaybolur, aynı mantık farklı yerlere kopyalanır, değişiklik yapmak için daha çok
yeri anlamak gerekir. Düzenli refactoring bu eğilimi tersine çevirir.

Tekrarlanan kodu temizlemek özellikle önemlidir. Kod azalınca çalışmasında bir fark
olmaz, ama *değiştirmek* için anlaşılması gereken kod azalır. Aynı kural üç yerde
yazılıysa onu değiştiren kişi üçünü de bulmak zorunda.

### Kodu anlaşılır kılar

Kodu bilgisayar için değil, onu altı ay sonra okuyacak insan için yazıyorsun.
O insan büyük ihtimalle sensin. Fowler'ın 1. baskıdaki meşhur cümlesinin özü:
bilgisayarın anlayacağı kodu herkes yazabilir, iyi programcı insanın anlayacağı
kodu yazar.

```typescript
// Önce: ne hesaplandığını anlamak için gövdeyi okumak gerekir
function calc(a: number, b: number, t: number): number {
  if (t === 1) return a * 0.02;
  if (t === 2) return a * 0.015 + (b > 5 ? 500 : 0);
  return 0;
}
```

```typescript
// Sonra: aynı davranış, niyet isimlerde
type Plan = 'standard' | 'premium';

const PLAN_CODE: Record<number, Plan> = { 1: 'standard', 2: 'premium' };

// Kural müşteri sözleşmesinden geliyor: 5 yıldan uzun üyelerde
// premium planda sabit 500 kuruş sadakat primi eklenir.
function monthlyFee(
  balance: number,
  yearsAsMember: number,
  planCode: number,
): number {
  switch (PLAN_CODE[planCode]) {
    case 'standard':
      return balance * 0.02;
    case 'premium': {
      const loyaltyFee = yearsAsMember > 5 ? 500 : 0;
      return balance * 0.015 + loyaltyFee;
    }
    default:
      return 0;
  }
}
```

İkinci sürümün davranışı birebir aynı: bilinmeyen kodlar hâlâ `0` döndürüyor.
`planCode` parametresinin sayı olarak kalması bilinçli; onu `Plan` tipine çevirmek
çağıranları etkileyen bir API değişikliği, ayrı bir adım
([Change Function Declaration](#change-function-declaration)).

Fowler burada Ward Cunningham'dan bir fikir aktarır: kodu okuyup anladıkça, o
anlayışı kafanda tutmak yerine refactoring ile **koda geri yazarsın**. Bir değişkenin
ne işe yaradığını çözdüysen adını değiştir. Bir blok bir kavramı ifade ediyorsa
fonksiyona çıkar. Böylece anlayış kaybolmaz, bir sonraki okuyucu aynı çabayı
harcamaz.

### Bug bulmayı kolaylaştırır

Kodu yeniden yapılandırırken onu derinlemesine anlaman gerekir. O anlayış genelde
bug'ları ortaya çıkarır: yukarıdaki örnekte `!` ile susturulan eksik ürün
durumu gibi. Fowler bu noktada Kent Beck'in kendisi hakkındaki şu sözünü aktarır:

> "I'm not a great programmer; I'm just a good programmer with great habits."
> — Kent Beck

### Daha hızlı geliştirmeyi sağlar: Design Stamina Hypothesis

En sık duyulan itiraz: "Refactoring'e ayıracak vaktimiz yok, özellik yetiştirmemiz
lazım." Fowler'ın cevabı *Design Stamina Hypothesis* (2007, martinfowler.com):

```text
 Toplam işlevsellik
 (kümülatif)
   │                              iyi iç tasarım
   │                          ╱
   │                      ╱
   │                  ╱
   │              ╱  ·  ·  ·  ·  ·  kötü / hiç tasarım
   │          ╱ ·
   │      ╱·
   │   ·╱
   │ ·╱  ← "design payoff line": eğrilerin kesiştiği nokta
   └──────────────────────────────────────→ Zaman
```

Eksenlere dikkat: dikey eksen kod kalitesi değil, **o ana kadar teslim edilen toplam
işlevsellik**. Tasarıma özen göstermeyen takım başta daha hızlı ilerler. Ama yapı
bozuldukça her yeni özellik daha pahalıya gelir ve eğri yataylaşır. İyi iç tasarımı
koruyan takım bir noktadan sonra öne geçer.

Fowler bu kesişme noktasının çoğu insanın sandığından çok daha erken geldiğini
düşünür: "usually weeks not months". İki uyarı:

- Fowler bunu kendisi bir **hipotez** olarak sunar. Grafik gerçek ölçüme dayanmaz,
  deneyime dayanan bir sezgidir. Yazılım verimliliğini ölçmek zor olduğu için
  kanıtlamak da zor.
- Bu yüzden "çabuk ve kirli" yaklaşımın mantıklı olduğu tek durum, kodun gerçekten
  kısa ömürlü olduğu durumdur (prototip, tek seferlik script). Ama "bu kod nasılsa
  atılacak" denilen kodun ne kadarının production'da yıllarca yaşadığını
  herkes görmüştür.

Fowler'ın vurguladığı nokta şu: iyi tasarım önceden yapılıp bitirilen bir şey değil.
Refactoring sayesinde tasarımı sürekli iyileştirebilirsin; bu yüzden başta her şeyi
öngörmeye çalışmana gerek kalmaz. Bu, aşırı önceden tasarımın (*speculative
generality*) da ilacıdır.

---

## 4. ⏰ Ne Zaman Refactoring Yapmalı?

Kitaptaki temel fikir: refactoring takvime yazılan ayrı bir etkinlik değil, günlük
programlamanın parçası. Fowler farklı tetikleyicileri isimlendirir.

### Rule of Three (Üç Kuralı)

Fowler bu kuralı Don Roberts'a dayandırır:

1. Bir şeyi ilk kez yapıyorsan, sadece yap.
2. İkinci kez benzerini yapıyorsan, tekrara biraz yüzünü buruştur ama yine yap.
3. Üçüncü kez yapıyorsan, refactor et.

Kuralın arkasındaki mantık: tek bir örnekten doğru soyutlamayı çıkarmak zordur.
İki örnek benzerlik gösterir ama tesadüf olabilir. Üç örnek gerçek bir kalıp
olduğunu gösterir. Erken soyutlamanın riskini Sandi Metz şöyle özetler
(2016, "The Wrong Abstraction"): "duplication is far cheaper than the wrong
abstraction". Yanlış soyutlamayı geri almak, tekrarı birleştirmekten daha pahalıdır.

### Preparatory Refactoring (Hazırlık Refactoring'i)

En değerli refactoring çoğu zaman yeni bir özellik eklemeden hemen öncedir.
Fowler bu bölümde Jessica Kerr'in bir benzetmesini aktarır: doğuya 100 km gitmek
istiyorsun. Ormanın içinden yürümek yerine 20 km kuzeye, otoyola gidip oradan
doğuya üç kat hızlı ilerlemek daha kısa sürer. Hazırlık refactoring'i o otoyolu
bulmaktır.

Kent Beck'in 2012 tarihli tweet'i aynı fikri tek cümlede söyler:

> "for each desired change, make the change easy (warning: this may be hard),
> then make the easy change"

> **Düzeltme notu:** Rehberin eski sürümü bu fikri Jessica Kerr'e ait bir alıntı
> olarak veriyordu. Kerr'in kitaptaki katkısı otoyol benzetmesidir; "değişikliği
> kolaylaştır, sonra kolay değişikliği yap" cümlesi Kent Beck'indir.

```typescript
// Görev: "sepete kupon desteği ekle"
// Mevcut kodda indirim hesabı checkout() içine gömülü.

// Commit 1 (refactor şapkası): indirim hesabını çıkar.
//   checkout() -> calculateDiscount(cart) çağırıyor,
//   davranış aynı, testler aynen geçiyor.

// Commit 2 (özellik şapkası): calculateDiscount içine kupon
//   kuralını ekle, kupon için yeni testler yaz.
```

### Comprehension Refactoring (Anlama Refactoring'i)

Kodu değiştirmeden önce ne yaptığını anlaman gerekir. Anlamak için harcadığın
çabayı koda geri yaz: kötü isimleri düzelt, uzun fonksiyonu parçalara ayır.
Bazen bu refactoring'leri anlamak için yaparsın ve sonra geri alırsın. Bu da
meşrudur; amaç kodu anlamaktı.

### Litter-Pickup Refactoring (Çöp Toplama)

Başka bir iş yaparken kötü kod gördün. Seçeneklerin:

- **Küçükse:** hemen düzelt, ayrı bir commit yap.
- **Büyükse:** not al (issue, TODO listesi), mevcut işini bitir, sonra geri dön.

Bu yaklaşım Robert C. Martin'in *Clean Code* (2008) ile yaygınlaştırdığı
**Boy Scout Rule** ile örtüşür: kamp alanını bulduğundan biraz daha temiz bırak.
Her dokunuşta biraz iyileştirme, zamanla kod tabanının en çok değişen
(dolayısıyla en önemli) bölgelerini temizler.

### Planned ve Opportunistic Refactoring

Yukarıdakilerin hepsi *fırsatçı* (opportunistic) refactoring: başka bir iş
yaparken yapılır. Fowler'a göre refactoring'in büyük çoğunluğu böyle olmalı.

*Planlı* refactoring ("bu sprint sadece refactoring yapacağız") tamamen yanlış
değil, ama çoğu zaman bir işarettir: takım günlük refactoring'i ihmal etmiş ve borç
birikmiş. Fowler'ın gözlemi: iyi kod tabanlarında da refactoring sürekli gerekir,
çünkü ihtiyaçlar değişir ve dün doğru olan tasarım bugün yetmez.

### Long-Term Refactoring (Uzun soluklu refactoring)

Bazı yapısal değişiklikler haftalar sürer: bir kütüphaneyi değiştirmek, büyük bir
modülü bölmek. Bunları ayrı bir branch'te haftalarca yürütmek yerine, kod tabanı
her an çalışır kalacak şekilde parça parça yapmak daha güvenlidir.
[Branch by Abstraction](#branch-by-abstraction) bu iş için kullanılır.

### Code Review sırasında refactoring

Code review, kodu ilk kez okuyan birinin "bu anlaşılmıyor" dediği yerdir. Fowler
review'ları, yazar ve okuyucunun birlikte oturduğu, önerilen refactoring'lerin
denendiği oturumlar olarak görmeyi önerir. Pair programming bunun sürekli
yapılan hâlidir.

### Yöneticiye ne söylemeli?

Fowler'ın tavsiyesi tartışmalıdır: profesyonel bir geliştirici en hızlı nasıl
çalışacağını bilir, ve refactoring en hızlı yolun parçasıysa ayrıca izin istemek
gerekmez. Bu "gizlice yap" demek değil: refactoring'i özellik tahmininin içine katmak,
ayrı bir kalem olarak pazarlık konusu yapmamak demek.

Yine de büyük, ekibi etkileyen refactoring'ler (API değişiklikleri, modül
yeniden düzenlemeleri) için bir RFC veya ADR yazıp ekiple konuşmak gerekir.

### Ne zaman refactoring yapmamalı?

| Durum | Neden | Ne yapmalı |
|---|---|---|
| Kod çirkin ama dokunmuyorsun | Faydası ancak değişiklik yapınca gelir | Bir API gibi kullan, içine girme |
| Sıfırdan yazmak gerçekten daha ucuz | Nadir ama olur | Strangler Fig ile kademeli değiştir |
| Test yok ve yazmak çok zor | Davranışı koruduğunu bilemezsin | Önce characterization test, seam aç |
| Kod yakında silinecek | Yatırım geri dönmez | Bırak |
| Yayınlanmış (published) bir API | Dış kullanıcıları kırarsın | Deprecation süreci, paralel versiyon |

Deadline baskısı da sık anılır ama Fowler'ın kitabında "deadline yaklaştıysa
refactoring'i bırak" diye bir kural yoktur. Bu konuda dikkatli olmak gerekir:
deadline'a yetişmek için refactoring'i atlamak borcu artırır ve bir sonraki
deadline daha zor olur. Pragmatik yaklaşım: hazırlık refactoring'i teslimi
hızlandırıyorsa yap, sadece güzelleştiriyorsa not al ve teslimden sonra dön.

```mermaid
flowchart TD
    A["Bu koda dokunman gerekiyor mu?"] -->|Hayır| Z["Refactor etme"]
    A -->|Evet| B["Testler davranışı kapsıyor mu?"]
    B -->|Hayır| C["Önce characterization test yaz"]
    C --> B
    B -->|Evet| D["Yapı, yapacağın değişikliği zorlaştırıyor mu?"]
    D -->|Evet| E["Preparatory refactoring: önce yapıyı hazırla"]
    D -->|Hayır| F["Değişikliği yap"]
    E --> F
    F --> G["Okurken zorlandığın yer kaldı mı?"]
    G -->|Evet, küçük| H["Litter-pickup: hemen düzelt, ayrı commit"]
    G -->|Evet, büyük| I["Not al, ayrı iş olarak planla"]
    G -->|Hayır| J["Bitti"]
    H --> J
    I --> J
```

---

## 5. 🧪 Testler: Refactoring'in Güvenlik Ağı

Kitabın 4. bölümü tamamen test yazmaya ayrılmıştır, çünkü refactoring testlere
yaslanır. Fowler'ın terimiyle **self-testing code**: tek bir komutla çalışan ve
sonucu kendi kontrol eden testler. 2. baskıda örnekler Mocha ve Chai ile yazılmıştır;
bu rehberde Node'un yerleşik `node:test` modülünü kullanıyoruz.

### Neden testler olmadan refactoring olmaz?

Refactoring'in tanımı "davranışı değiştirmeden" diyor. Davranışın değişmediğini
nasıl biliyorsun? İki yol var:

1. **Otomatik, semantiği koruyan araç kullanmak.** IDE'nin "Rename Symbol" veya
   "Extract Function" komutları, dilin tip bilgisini kullanarak dönüşümü yapar.
   Bunlar genelde güvenlidir (dinamik erişim, `eval`, string ile çağrılan
   fonksiyonlar gibi istisnalar dışında).
2. **Testleri çalıştırmak.** Elle yapılan her değişiklik ve AI'ın yaptığı her
   değişiklik bu gruba girer.

Fowler testlerin hızlı olmasını ister: birkaç saniyede çalışmıyorsa sık
çalıştırmazsın, sık çalıştırmazsan küçük adım disiplini bozulur. Pratikte bu,
refactoring yaptığın modülün testlerini sürekli (watch modunda), tüm takımı
commit öncesi çalıştırmak demektir.

```bash
node --test --watch src/receipt.test.ts
```

Node 24, TypeScript dosyalarını tip bilgisini silerek doğrudan çalıştırabilir
(type stripping). Bu mod `enum` veya constructor parameter property gibi silinemeyen
sözdizimini desteklemez; bu yüzden `tsconfig` içinde `erasableSyntaxOnly`
açık tutmak işe yarar. Tip kontrolü ayrıca `tsc --noEmit` ile yapılır.

### Red-Green-Refactor

Kent Beck'in Test-Driven Development döngüsünde refactoring döngünün üçüncü adımıdır.
Bu döngüde iki şapka sırayla takılır:

```mermaid
stateDiagram-v2
    direction LR
    state "RED: başarısız test yaz" as Red
    state "GREEN: en basit kodla geçir" as Green
    state "REFACTOR: yapıyı düzelt" as Refactor
    [*] --> Red
    Red --> Green: test kırmızı
    Green --> Refactor: test yeşil
    Refactor --> Refactor: küçük adım, testler yeşil
    Refactor --> Red: sıradaki davranış
```

Green adımında "en basit kod" bilerek çirkin olabilir; kopyala-yapıştır bile olur.
Bu kabul edilebilir çünkü hemen ardından refactor adımı geliyor. Sorun, refactor
adımını atlayıp bir sonraki red'e geçmektir. TDD'nin en sık yapılan hatası budur.

### Davranışı test et, implementasyonu değil

Refactoring sırasında kırılan bir test iki şey söyleyebilir:

- **Gerçek regresyon:** davranışı bozdun. Test işini yaptı.
- **Yanlış alarm:** davranış aynı ama test iç detaylara bağlı. Örneğin bir private
  fonksiyonun çağrılıp çağrılmadığını mock ile kontrol ediyor.

Yanlış alarmlar refactoring'in en büyük düşmanıdır. Her refactoring'de testleri de
düzeltmen gerekiyorsa testler güvenlik ağı olmaktan çıkar, yük olur. Vladimir
Khorikov bu özelliğe *resistance to refactoring* der
([Unit Testing rehberi](unit-testing-turkce.md)).

```typescript
// Kırılgan: iç yapıya bağlı. amountFor'u inline edersen kırılır.
test('receipt amountFor çağırır', (t) => {
  const spy = t.mock.method(pricing, 'amountFor');
  receipt(order, products);
  assert.equal(spy.mock.callCount(), 3);
});

// Sağlam: sadece gözlemlenebilir sonuca bakar.
test('3+ kitapta %10 indirim uygulanır', () => {
  const data = buildReceipt(threeBooks, products);
  assert.equal(data.lines[0]?.amount, 121_500);
});
```

Mock'ları kaldırmak anlamına gelmiyor: dış sistemlere (ödeme sağlayıcısı, e-posta
servisi) giden çağrılar mock'lanır, çünkü onlar gerçekten gözlemlenebilir davranıştır.
Kendi modüllerinin iç işbirliğini mock'lamak ise refactoring'i zorlaştırır.

### Characterization Test: Mevcut davranışı kilitlemek

Michael Feathers *Working Effectively with Legacy Code* (2004) kitabında testi
olmayan kod için bu tekniği tanımlar. Amaç kodun **doğru** çalıştığını kanıtlamak
değil, **bugün nasıl** çalıştığını kayıt altına almaktır. Bug'lar da dahil.

Adımlar:

1. Kodu bir test içinde çağır, sonuç için bilerek yanlış bir beklenti yaz.
2. Testi çalıştır. Hata mesajı sana gerçek çıktıyı söyler.
3. Gerçek çıktıyı beklenti olarak yaz.
4. Farklı girdilerle tekrarla, özellikle sınır değerlerde.

```typescript
// Anlamadığımız legacy fonksiyon
function legacyFee(a: number, b: number, c: number): number {
  return ((a * 3.14 + b) / c) * (c > 10 ? 1.5 : 1);
}

// Beklenen değerler ÇALIŞTIRARAK elde edildi, formül
// kopyalanarak değil. Formülü teste kopyalamak, kodun
// kendisini kendisiyle karşılaştırmak olur.
test('legacyFee mevcut davranışı korur', () => {
  const cases = [
    { args: [10, 5, 20], expected: 2.73 },
    { args: [10, 5, 10], expected: 3.64 }, // sınır: c = 10
    { args: [10, 5, 11], expected: 4.963636 }, // sınır: c = 11
    { args: [0, 0, 1], expected: 0 },
  ] as const;
  for (const { args, expected } of cases) {
    const actual = legacyFee(...args);
    // Float sonuçlar için tam eşitlik yerine tolerans.
    assert.ok(Math.abs(actual - expected) < 1e-6, `${args}`);
  }
});
```

> **Düzeltme notu:** Eski sürümdeki örnek testte beklenen değer, fonksiyonun
> formülünün aynısıydı (`expect(f(10,5,20)).toBe(((10*3.14+5)/20)*1.5)`). Bu,
> characterization test değil, kodun kendisini tekrar yazmaktır: formül yanlış
> değişse bile kopyası da değiştirilirse test hiçbir şey yakalamaz. Beklenen değer
> çalıştırılarak bulunan somut sayı olmalıdır.

Uzun ve karmaşık çıktılar (HTML, JSON raporlar) için snapshot testleri aynı işi
görür: ilk çalıştırmada çıktı dosyaya yazılır, sonraki çalıştırmalar onunla
karşılaştırılır. Snapshot'ların riski, değiştiğinde düşünmeden "güncelle" komutuna
basılmasıdır.

### Seam: Test edilemeyen kodu test edilebilir yapmak

Legacy kod çoğu zaman test edilemez, çünkü içinde doğrudan veritabanı çağrısı, saat
okuma veya ağ isteği vardır. Feathers bu noktalara *seam* der: davranışı, kodu
düzenlemeden değiştirebileceğin yer. En yaygın seam, bağımlılığı parametre olarak
almaktır:

```typescript
// Önce: saat gömülü, test edilemez
function isExpired(token: { expiresAt: number }): boolean {
  return Date.now() > token.expiresAt;
}

// Sonra: saat varsayılan değerli parametre. Mevcut çağıranlar
// değişmiyor, testler sabit bir saat verebiliyor.
function isExpiredAt(
  token: { expiresAt: number },
  now: () => number = Date.now,
): boolean {
  return now() > token.expiresAt;
}
```

Bu ilk seam'i açmak bazen küçük, dikkatli, testsiz bir değişiklik gerektirir.
Feathers bu ikilemi kabul eder: test yazmak için kodu değiştirmen, kodu güvenle
değiştirmek için test yazman gerekir. Çıkış yolu, IDE'nin otomatik
refactoring'leri gibi en güvenli, en mekanik adımlarla ilk seam'i açmaktır.

### Test kapsamı ne kadar olmalı?

Fowler kapsam yüzdesini hedef olarak görmez. Yüksek kapsam, testlerin iyi olduğunu
garanti etmez; düşük kapsam ise test edilmeyen bölgeleri gösterir. Kendi ölçütü:
birisi kodda bir bug oluşturduğunda testlerin onu yakalayacağından emin misin?
Bu soruyu sistematik olarak soran araçlar *mutation testing* yapar (JavaScript/TS
için Stryker gibi): koda küçük bozulmalar ekler ve testlerin bunları yakalayıp
yakalamadığını ölçer.

---

## 6. 👃 Code Smells — Kötü Kokular

"Ne zaman refactor etmeli" sorusuna kesin bir ölçüt yoktur. Kent Beck ve Fowler bunun
yerine bir sezgi dili önerir: **kod kokusu (code smell)**. Koku bir bug değildir;
kod çalışıyordur. Koku, yapının bir değişikliği zorlaştıracağına dair bir ipucudur.
Her koku, onu gidermek için kullanılabilecek refactoring'lere işaret eder.

İkinci baskının 3. bölümü (Beck ile birlikte yazılan) **24 koku** listeler. 1. baskıya
göre değişiklikler var: *Mysterious Name*, *Global Data*, *Mutable Data* ve *Loops*
eklendi; *Switch Statements* yerini *Repeated Switches*'e bıraktı (tek bir switch
artık koku sayılmıyor, tekrarı koku); *Inappropriate Intimacy* adı *Insider
Trading* oldu; *Lazy Class* genişleyip *Lazy Element* oldu; *Parallel Inheritance
Hierarchies* ve *Incomplete Library Class* listeden çıktı.

Kokuların büyük kısmı bir yargı gerektirir. "Uzun fonksiyon" kaç satırdır? Kitap
sayı vermez, çünkü önemli olan uzunluk değil, kodun anlaşılır olup olmadığıdır.

```mermaid
mindmap
  root((Code Smells))
    Anlaşılırlık
      Mysterious Name
      Long Function
      Long Parameter List
      Comments
      Loops
    Tekrar ve fazlalık
      Duplicated Code
      Lazy Element
      Speculative Generality
      Data Class
    Değişime direnç
      Divergent Change
      Shotgun Surgery
      Repeated Switches
    Veri sorunları
      Global Data
      Mutable Data
      Data Clumps
      Primitive Obsession
      Temporary Field
    Bağımlılık ve sınırlar
      Feature Envy
      Message Chains
      Middle Man
      Insider Trading
    Sınıf ve kalıtım
      Large Class
      Alternative Classes with Different Interfaces
      Refused Bequest
```

Aşağıda en sık karşılaşılan kokuları örnekle, diğerlerini kısa açıklamalarla
inceliyoruz.

### Smell 1: Mysterious Name (gizemli isim)

Kodun en önemli belgesi isimlerdir. Fowler bu kokuyu listenin başına koyar, çünkü
en sık yapılan ve en ucuz düzeltilen refactoring yeniden adlandırmadır.

```typescript
// Koku
function chk(u: U, d: number): boolean {
  return u.s > 3 && Date.now() - u.l < d;
}

// Temiz
function isActiveVeteran(user: User, windowMs: number): boolean {
  const isVeteran = user.yearsOfService > 3;
  const loggedInRecently = Date.now() - user.lastLoginAt < windowMs;
  return isVeteran && loggedInRecently;
}
```

İyi bir isim bulamıyorsan, bu genelde tasarım sorununun işaretidir: fonksiyon
birden fazla iş yapıyor olabilir ya da henüz ne yaptığını tam anlamamışsındır.
`processData`, `handleStuff`, `Manager`, `Helper` gibi isimler bu durumun
belirtisidir.

**Refactoring:** Change Function Declaration (yeniden adlandırma için),
Rename Variable, Rename Field.

### Smell 2: Duplicated Code (Tekrarlanan Kod)

Aynı yapı birden fazla yerde varsa, değişiklikte hepsini bulman ve aynı şekilde
değiştirmen gerekir. Tekrarlar genelde birebir aynı değildir; küçük farklar
"bunlar aynı mı, yoksa farkın bir anlamı var mı?" sorusunu doğurur.

```typescript
// Koku: iki rapor neredeyse aynı
async function adminReport(db: Db) {
  const users = await db.users.find({ role: 'admin' });
  const total = users.reduce((s, u) => s + u.salary, 0);
  return { count: users.length, total, avg: total / users.length };
}

async function managerReport(db: Db) {
  const users = await db.users.find({ role: 'manager' });
  const total = users.reduce((s, u) => s + u.salary, 0);
  return { count: users.length, total, avg: total / users.length };
}
```

```typescript
// Temiz: Parameterize Function + tek sorgu
type Role = 'admin' | 'manager';

function salaryStats(salaries: readonly number[]) {
  const total = salaries.reduce((s, x) => s + x, 0);
  // Boş listede 0/0 = NaN döner; eski kod da böyleydi. 0'a
  // çevirmek davranış değişikliği olur: ayrı commit, ayrı test.
  const avg = total / salaries.length;
  return { count: salaries.length, total, avg };
}

async function roleReport(db: Db, role: Role) {
  const users = await db.users.find(
    { role },
    { projection: { salary: 1 } }, // sadece gereken alan
  );
  return salaryStats(users.map((u) => u.salary));
}
```

Yan not: iki raporu birden üretmen gerekiyorsa `roleReport`'u döngü içinde iki kez
çağırmak yerine tek bir `{ role: { $in: roles } }` sorgusu ve bellekte gruplama
daha verimlidir. Döngü içinde sorgu atmak N+1 sorgu sorununa yol açar.

**Refactoring:** Extract Function, Slide Statements (benzer kısımları yan yana
getirip farkı görmek için), Parameterize Function, Pull Up Method.

### Smell 3: Long Function (Uzun Fonksiyon)

Kısa fonksiyonlardan oluşan programlar daha uzun yaşar ve daha kolay değişir.
Fowler'a göre buradaki ölçüt satır sayısı değil, **fonksiyonun ne yaptığı ile
nasıl yaptığı arasındaki anlamsal mesafedir**. Bir bloğu anlamak için yorum yazma
ihtiyacı hissediyorsan, o bloğu fonksiyona çıkar ve yorumu fonksiyonun adı yap.
Tek satırlık bir fonksiyon bile, adı gövdesinden daha açıklayıcıysa değerlidir.

```typescript
// Koku: her şey tek fonksiyonda
async function placeOrder(input: OrderInput): Promise<OrderId> {
  // doğrulama (20 satır)
  // stok kontrolü (15 satır)
  // fiyat hesaplama (25 satır)
  // ödeme (20 satır)
  // bildirim (15 satır)
}

// Temiz: üst seviye fonksiyon bir içindekiler tablosu gibi okunur
async function placeOrder(input: OrderInput): Promise<OrderId> {
  const order = validateOrder(input);
  await reserveStock(order.items);
  const total = priceOrder(order);
  const payment = await chargeCustomer(order.customerId, total);
  const orderId = await saveOrder(order, payment);
  await notifyCustomer(orderId);
  return orderId;
}
```

İkinci sürümde her adım aynı soyutlama seviyesinde. Okuyucu önce ne olduğunu görür,
detayı merak ederse ilgili fonksiyona iner. Koşullar ve döngüler de çıkarma için iyi
adaylardır: `if` koşulu fonksiyona (`isEligibleForRefund`), döngünün gövdesi
fonksiyona (`priceLine`).

Bu örneğin bir de dağıtık sistem boyutu var: `reserveStock` başarılı olup
`chargeCustomer` başarısız olursa ne olacak? Refactoring bunu çözmez, ama adımları
isimlendirmek bu soruyu görünür kılar.

**Refactoring:** Extract Function (vakaların büyük çoğunluğu), Replace Temp with
Query, Introduce Parameter Object, Preserve Whole Object, Replace Function with
Command, Decompose Conditional, Replace Conditional with Polymorphism, Split Loop.

### Smell 4: Long Parameter List (Uzun Parametre Listesi)

Uzun parametre listesi kafa karıştırır, özellikle aynı tipte parametreler yan yana
olunca: `createUser('Ali', 'Yılmaz', 'ali@ornek.com', '0555...', true, false)`.
Hangisi hangisi?

```typescript
// Koku
function createUser(
  firstName: string,
  lastName: string,
  email: string,
  city: string,
  zip: string,
  marketingOptIn: boolean,
  isAdmin: boolean,
) {}

// Temiz: ilişkili veriler gruplandı, bayrak ayrı fonksiyona alındı
interface PersonName {
  first: string;
  last: string;
}
interface Address {
  city: string;
  zip: string;
}
interface NewUser {
  name: PersonName;
  email: string;
  address: Address;
  marketingOptIn: boolean;
}

function createUser(user: NewUser) {}
function createAdmin(user: NewUser) {}
```

**Refactoring:** Replace Parameter with Query, Preserve Whole Object, Introduce
Parameter Object, Remove Flag Argument, Combine Functions into Class.

### Smell 5: Global Data (Global Veri)

Global veri, kod tabanının herhangi bir yerinden değiştirilebilir ve kimin
değiştirdiğini bulmanın bir yolu yoktur. Modül seviyesindeki değiştirilebilir
değişkenler, singleton'lar ve sınıf (static) değişkenleri de bu kokuya girer.

```typescript
// Koku: herkes yazabilir
export let currentConfig: Config = loadDefaults();

// Temiz: Encapsulate Variable. Okuma serbest, yazma tek kapıdan.
let config: Readonly<Config> = Object.freeze(loadDefaults());

export function getConfig(): Readonly<Config> {
  return config;
}

export function updateConfig(next: Config): void {
  validateConfig(next); // geçersiz config'i yazılmadan reddet
  config = Object.freeze({ ...next });
}
```

Fonksiyonla sarmalamak tek başına sihir değil. Ama artık değişikliklerin geçtiği
tek bir nokta var: oraya log, doğrulama veya breakpoint koyabilirsin.
`Object.freeze` sığdır; iç içe nesneleri dondurmaz.

**Refactoring:** Encapsulate Variable, ardından erişimi daraltmak için Move
Function.

### Smell 6: Mutable Data (Değiştirilebilir Veri)

Bir yerde veriyi değiştirirsin, başka bir yer o verinin eski hâlini beklediği için
bozulur. Fonksiyonel programlamanın temel fikri buradan gelir: veri değişmesin,
değişiklik yeni bir değer üretsin.

```typescript
// Koku: herkes toplamı elle değiştirebilir, tutarsızlık kaçınılmaz
const order = { items: [] as Item[], total: 0 };
order.items.push(laptop);
order.total = 10_000;
order.total = -5; // kimse fark etmez

// Temiz: toplam türetilir, saklanmaz
class Order {
  readonly #items: Item[] = [];
  #status: 'draft' | 'placed' = 'draft';

  addItem(item: Item): void {
    if (this.#status !== 'draft') throw new Error('sipariş kilitli');
    this.#items.push(item);
  }

  place(): void {
    this.#status = 'placed';
  }

  get total(): number {
    return this.#items.reduce((s, i) => s + i.price * i.quantity, 0);
  }

  get items(): readonly Item[] {
    return [...this.#items]; // iç diziyi sızdırma
  }
}
```

`total` artık saklanan bir alan değil, her seferinde hesaplanan bir sorgu
(*Replace Derived Variable with Query*). Böylece `items` ile `total` arasında
tutarsızlık oluşamaz.

**Refactoring:** Encapsulate Variable, Split Variable, Slide Statements, Extract
Function, Separate Query from Modifier, Remove Setting Method, Replace Derived
Variable with Query, Combine Functions into Class/Transform, Change Reference to
Value.

### Smell 7: Divergent Change (Iraksak Değişim)

Bir modül, birbirinden bağımsız nedenlerle sürekli değişiyor: "yeni veritabanı
gelince şu üç fonksiyonu, yeni ödeme yöntemi gelince şu dört fonksiyonu
değiştiriyorum." İki farklı bağlam tek bir modüle sıkışmış. Robert C. Martin'in
Single Responsibility Principle tanımı ("bir modülün değişmek için tek bir nedeni
olmalı") bu kokunun tersidir.

**Refactoring:** Split Phase (değişim nedenleri sıralı bir akışsa), Move Function
(farklı bağlamları farklı modüllere ayırmak için), Extract Function,
Extract Class.

### Smell 8: Shotgun Surgery (Saçma Ameliyatı)

Divergent Change'in tersi. Tek bir mantıksal değişiklik için çok sayıda modülde
küçük değişiklik yapman gerekiyor. "Saçma" burada av tüfeği saçması anlamında:
değişiklik koda saçılmış. Bir değişikliği unutmak kolaydır ve unutulan yer bug olur.

```mermaid
flowchart LR
    subgraph DC["Divergent Change: 1 modül, çok neden"]
        R1["DB değişti"] --> M1["OrderModule"]
        R2["Ödeme kuralı değişti"] --> M1
        R3["Rapor formatı değişti"] --> M1
    end
    subgraph SS["Shotgun Surgery: 1 neden, çok modül"]
        Q["KDV oranı değişti"] --> A1["Cart"]
        Q --> A2["Invoice"]
        Q --> A3["Refund"]
        Q --> A4["Report"]
    end
```

**Refactoring:** Move Function, Move Field (dağılmış mantığı tek yerde toplamak
için), Combine Functions into Class, Combine Functions into Transform, Split
Phase, Inline Function/Class (yanlış bölünmüş parçaları önce birleştirip sonra
doğru yerden ayırmak için).

### Smell 9: Feature Envy (Özellik Kıskançlığı)

Bir fonksiyon, kendi modülünden çok başka bir modülün verisiyle uğraşıyor. Veri ile
o veriyi kullanan davranış farklı yerlerde yaşıyor.

```typescript
// Koku: Address'in içini Shipping biliyor
function shippingZone(order: Order): Zone {
  const a = order.address;
  if (a.country !== 'TR') return 'international';
  return METRO_CITIES.has(a.city) ? 'metro' : 'domestic';
}

// Temiz: davranış verinin yanına taşındı
class Address {
  constructor(
    readonly country: string,
    readonly city: string,
  ) {}

  get zone(): Zone {
    if (this.country !== 'TR') return 'international';
    return METRO_CITIES.has(this.city) ? 'metro' : 'domestic';
  }
}
```

(Bu örnekteki `constructor(readonly country: string)` sözdizimine *parameter
property* denir ve Node'un type stripping modunda çalışmaz; `erasableSyntaxOnly`
açıksa alanları açıkça tanımlaman gerekir. Rehberde bazı örneklerde yer kazanmak
için bu kısa yazımı kullanıyoruz.)

Kural mutlak değil. Strategy ve Visitor gibi bazı tasarım kalıpları, değişen
davranışı bilerek verinin dışında tutar. Temel ilke: **birlikte değişen şeyleri
bir arada tut.**

**Refactoring:** Move Function, Extract Function (fonksiyonun sadece bir kısmı
kıskançsa).

### Smell 10: Data Clumps (Veri Kümeleri)

Hep birlikte dolaşan veri parçaları: `startDate` ve `endDate`, `lat` ve `lng`,
`amount` ve `currency`. Test: bu gruptan bir değeri silsen, diğerlerinin bir anlamı
kalır mı? Kalmıyorsa bir nesne olmak istiyorlar.

```typescript
// Koku
function overlaps(s1: Date, e1: Date, s2: Date, e2: Date): boolean {
  return s1 < e2 && s2 < e1;
}

// Temiz: önce Introduce Parameter Object, sonra davranış taşınır
class DateRange {
  readonly start: Date;
  readonly end: Date;

  constructor(start: Date, end: Date) {
    if (start > end) throw new Error('start, end sonrasında olamaz');
    this.start = start;
    this.end = end;
  }

  overlaps(other: DateRange): boolean {
    return this.start < other.end && other.start < this.end;
  }

  contains(d: Date): boolean {
    return this.start <= d && d <= this.end;
  }
}
```

Veri kümesini nesneye çevirmenin asıl faydası sonradan gelir: o veriye ait
davranışlar (`overlaps`, `contains`) doğal bir ev bulur. Kurucudaki doğrulama
da yeni bir davranıştır; ayrı bir adımda eklenmelidir.

**Refactoring:** Extract Class, Introduce Parameter Object, Preserve Whole Object.

### Smell 11: Primitive Obsession (ilkel tip takıntısı)

Para, telefon numarası, e-posta, koordinat gibi kavramları `number` ve `string`
ile temsil etmek. Sonuç: doğrulama her yere dağılır ve `amount + 5` gibi anlamsız
işlemler derlenir. Para birimini karıştırmak (TL ile dolar toplamak) gibi hatalar
tip sisteminden kaçar.

```typescript
// Temiz: Value Object
type Currency = 'TRY' | 'USD' | 'EUR';

export class Money {
  readonly amount: number; // en küçük birim (kuruş, cent)
  readonly currency: Currency;

  constructor(amount: number, currency: Currency) {
    if (!Number.isSafeInteger(amount)) {
      throw new Error('tutar en küçük birimde tam sayı olmalı');
    }
    this.amount = amount;
    this.currency = currency;
  }

  add(other: Money): Money {
    if (other.currency !== this.currency) {
      throw new Error(`${this.currency} ile ${other.currency} toplanamaz`);
    }
    return new Money(this.amount + other.amount, this.currency);
  }

  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }
}
```

> **Düzeltme notu:** Eski sürümdeki `Money` sınıfı alanları `#amount` ve
> `#currency` olarak private tutup `add` içinde `other.amount` ve
> `other.currency` okuyordu. Bu alanlar dışarıya açık olmadığı için
> `other.amount` her zaman `undefined` dönüyordu: para birimi kontrolü hiçbir
> zaman çalışmıyor ve toplam `NaN` oluyordu. Value object'lerde alanları
> `readonly` ve açık tutmak hem güvenli hem doğru.

Branded type'lar, sınıf istemeyen durumlar için hafif bir alternatiftir:

```typescript
type Email = string & { readonly __brand: 'Email' };

function parseEmail(raw: string): Email {
  const value = raw.trim().toLowerCase();
  if (!/^[^@\s]+@[^@\s]+$/.test(value)) throw new Error('geçersiz e-posta');
  return value as Email;
}
// sendWelcome(email: Email) artık doğrulanmamış string kabul etmez.
```

**Refactoring:** Replace Primitive with Object, Replace Type Code with Subclasses,
Replace Conditional with Polymorphism, Extract Class, Introduce Parameter Object.

### Smell 12: Repeated Switches (Tekrarlanan Switch'ler)

İlk baskıda her `switch` şüpheliydi. 2. baskıda Fowler tutumunu yumuşatır: tek bir
switch sorun değildir. Sorun, **aynı koşul yapısının birden fazla yerde
tekrarlanmasıdır**. Yeni bir durum eklediğinde tüm switch'leri bulup güncellemen
gerekir.

```typescript
// Koku: aynı ayrım üç yerde
function monthlyPay(e: Employee): number {
  switch (e.type) {
    case 'engineer': return e.salary;
    case 'manager': return e.salary + e.bonus;
    case 'intern': return e.salary * 0.5;
  }
}
function title(e: Employee): string {
  switch (e.type) {
    case 'engineer': return 'Yazılım Mühendisi';
    case 'manager': return 'Yönetici';
    case 'intern': return 'Stajyer';
  }
}
// ... vacationDays(e), canApprove(e) ...
```

TypeScript'te iki çözüm var. Biri polimorfizm
([Replace Conditional with Polymorphism](#replace-conditional-with-polymorphism)).
Diğeri, discriminated union kullanıp switch'leri tutarken derleyiciden her vakayı
işlediğini kontrol etmesini istemek (*exhaustiveness check*):

```typescript
function assertNever(x: never): never {
  throw new Error(`işlenmeyen vaka: ${JSON.stringify(x)}`);
}

function title(e: Employee): string {
  switch (e.type) {
    case 'engineer': return 'Yazılım Mühendisi';
    case 'manager': return 'Yönetici';
    case 'intern': return 'Stajyer';
    default: return assertNever(e);
  }
}
```

`Employee` birleşimine `'contractor'` eklediğinde tüm bu switch'ler derleme hatası
verir. Hangisini seçmeli? Davranışlar türe göre çok farklılaşıyorsa ve yeni türler
sık ekleniyorsa sınıflar; türler sabit ama yeni *işlemler* sık ekleniyorsa union +
switch. Bu, "expression problem" olarak bilinen klasik bir tasarım dengesidir.

**Refactoring:** Replace Conditional with Polymorphism.

### Smell 13: Loops (Döngüler)

İkinci baskıda eklenen bir koku. Fowler'a göre birinci sınıf fonksiyon destekleyen
dillerde, döngüler çoğu zaman pipeline işlemleriyle (`filter`, `map`, `reduce`)
daha okunaklı yazılır, çünkü pipeline hangi elemanların işlendiğini ve onlara ne
yapıldığını açıkça söyler.

Bu bir mutlak kural değil. Erken çıkış (`break`), `await` ile sıralı işlem veya
çok büyük veri üzerinde tek geçişte birden çok değer hesaplamak gerektiğinde
`for...of` daha uygun olabilir.

**Refactoring:** Replace Loop with Pipeline.

### Smell 14: Lazy Element (Tembel Eleman)

Varlığını hak etmeyen yapı: gövdesi adı kadar açık olan bir fonksiyon, tek bir
metodu olan ve hiçbir şey eklemeyen bir sınıf. Bazen büyüyeceği düşünülerek
oluşturulmuştur ama büyümemiştir; bazen refactoring sonrası küçülmüştür.

**Refactoring:** Inline Function, Inline Class, Collapse Hierarchy.

### Smell 15: Speculative Generality (Spekülatif Genellik)

"Bir gün lazım olur" diye eklenen kancalar, soyut sınıflar, kullanılmayan
parametreler. Kullanılmıyorsa sadece okunmayı ve anlaşılmayı zorlaştırır.
XP'deki YAGNI (*You Aren't Gonna Need It*) ilkesinin konusu. Bir yapıyı sadece
testler kullanıyorsa bu da bir işarettir.

AI asistanların bu kokuyu sık ürettiğini göreceksin: istenmeyen konfigürasyon
seçenekleri, tek implementasyonu olan interface'ler, "genişletilebilirlik için"
eklenmiş factory'ler ([Bölüm 19](#19--yapay-zeka-çağında-refactoring)).

**Refactoring:** Collapse Hierarchy, Inline Function, Inline Class, Change Function
Declaration (kullanılmayan parametre için), Remove Dead Code.

> **Düzeltme notu:** Eski sürüm "Dead Code"u ayrı bir koku olarak listeliyordu.
> İkinci baskıda Dead Code 24 kokudan biri değildir; ölü kod *Remove Dead Code*
> refactoring'i ile silinir ve Speculative Generality altında anılır. Versiyon
> kontrolü olduğu için yorum satırına alıp saklamaya gerek yoktur.

### Smell 16: Temporary Field (Geçici Alan)

Bir sınıfın bazı alanları sadece belirli durumlarda dolu. Kodu okuyan kişi her
alanın her zaman anlamlı olmasını bekler; `undefined` olan bir alanın neden
`undefined` olduğunu çözmek zorunda kalır.

```typescript
// Koku: discountCode sadece kampanya akışında dolu
class CheckoutSession {
  cart!: Cart;
  discountCode?: string;
  discountRate?: number; // discountCode varsa dolu
}

// Temiz: ilgili alanlar kendi nesnelerinde, var ya da yok
interface Discount {
  readonly code: string;
  readonly rate: number;
}
class CheckoutSession {
  constructor(
    readonly cart: Cart,
    readonly discount: Discount | null,
  ) {}
}
```

**Refactoring:** Extract Class, Move Function, Introduce Special Case.

### Smell 17: Message Chains (Mesaj Zincirleri)

`order.customer.account.manager.email` gibi zincirler. Çağıran kod, nesne grafiğinin
yapısına bağımlı hâle gelir; ortadaki herhangi bir ilişki değişince zincirin her
kullanıldığı yer kırılır. *Law of Demeter* (Demeter yasası) olarak bilinen ilke bu
bağımlılığı azaltmayı hedefler.

Her zincir kötü değil. `items.filter(...).map(...)` gibi pipeline'lar veya
fluent builder'lar zincir şeklindedir ama nesne grafiğinin içine dalmazlar.

**Refactoring:** Hide Delegate, Extract Function + Move Function (zincirin sonunda
yapılan işi zincirin başına taşımak).

### Smell 18: Middle Man (Aracı)

Message Chains'i düzeltmek için Hide Delegate uygularken aşırıya kaçılabilir: bir
sınıfın metotlarının çoğu sadece başka bir sınıfa iletiyorsa (delege ediyorsa),
aradaki sınıf işe yaramıyor.

```mermaid
classDiagram
    direction LR
    class Person {
        +manager() Person
        +departmentCode() string
        +departmentBudget() number
        +departmentHead() Person
    }
    class Department {
        +manager
        +code
        +budget
        +head
    }
    Person --> Department : her metot sadece iletir
```

Message Chains ile Middle Man arasında bir denge vardır. Hide Delegate ile
zinciri gizlersin; aracı şişince Remove Middle Man ile istemcinin doğrudan
delegeyle konuşmasına izin verirsin. Doğru nokta zamanla değişir, bu yüzden iki
yöne de refactoring yapabiliyor olmak önemlidir.

**Refactoring:** Remove Middle Man, Inline Function, Replace Superclass with
Delegate, Replace Subclass with Delegate.

### Smell 19: Insider Trading (içeriden bilgi ticareti)

İlk baskıdaki adıyla *Inappropriate Intimacy*. Modüller arasında belli bir miktar
veri alışverişi kaçınılmaz, ama iki modül birbirinin iç detaylarını çok iyi
biliyorsa (birinin private yapısı değişince diğeri kırılıyorsa) bu bağlılık
azaltılmalı. Alt sınıfların üst sınıfın iç detaylarına fazla bağlı olması da bu
kokunun bir türüdür.

**Refactoring:** Move Function, Move Field, Hide Delegate, Replace Subclass with
Delegate, Replace Superclass with Delegate.

### Smell 20: Large Class (Büyük Sınıf)

Çok fazla alanı ve metodu olan sınıf. Genelde birden fazla sorumluluk taşıyordur.
İpuçları: alanlar ortak önek taşıyor (`billingStreet`, `billingCity`,
`billingZip` → `BillingAddress`), bazı metotlar alanların sadece bir alt kümesini
kullanıyor, sınıfın istemcileri farklı metot gruplarını kullanıyor.

**Refactoring:** Extract Class, Extract Superclass, Replace Type Code with
Subclasses.

### Smell 21: Alternative Classes with Different Interfaces

İki sınıf aynı işi yapıyor ama farklı metot isimleriyle (`EmailSender.send()` ve
`SmsGateway.dispatch()`). Bunlar birbirinin yerine kullanılamıyor. Arayüzleri
hizalarsan, ortak bir interface veya süper sınıf çıkarılabilir.

**Refactoring:** Change Function Declaration, Move Function, Extract Superclass.

### Smell 22: Data Class (Veri Sınıfı)

Sadece alanlar ve getter/setter'lar içeren, davranışı olmayan sınıf. Davranış başka
bir yerde, veriyi kullanan kodda yaşıyordur. Genelde bu davranış veri sınıfına
taşınmak ister.

İstisna: bir işlemin sonucu olarak üretilen, değişmez veri yapıları (Split Phase
ile oluşan ara veri yapısı, DTO'lar, event'ler) bilinçli olarak davranışsızdır.
Fowler da bunu belirtir. Yukarıdaki `ReceiptData` böyle bir yapıdır.

**Refactoring:** Encapsulate Record, Remove Setting Method, Move Function, Extract
Function, Split Phase.

### Smell 23: Refused Bequest (Reddedilen Miras)

Alt sınıf, üst sınıftan miras aldığı metotların ve verinin çoğunu kullanmıyor.
Fowler bu kokunun hafif hâlini çoğu zaman tolere edilebilir bulur. Ciddi olan,
alt sınıfın üst sınıfın **arayüzünü** desteklemek istememesidir (metotları
`throw new Error('desteklenmiyor')` ile ezmek gibi). Bu, Liskov Substitution
Principle ihlalidir.

**Refactoring:** Push Down Method, Push Down Field, Replace Subclass with Delegate,
Replace Superclass with Delegate.

### Smell 24: Comments (Yorumlar)

Yorumların kendisi kötü değil. Koku, yorumların kötü kodu açıklamak için
kullanılmasıdır. Fowler'ın gözlemi: kalın yorumlar çoğu zaman kötü kodun
deodorantıdır. Yorumu yazmadan önce, kodu yorum gereksiz kalacak şekilde refactor
etmeyi dene.

```typescript
// Koku: yorum, kodun ne yaptığını tekrar ediyor
// kullanıcı 18 yaşından büyükse ve 5'ten fazla siparişi varsa
// ve yasaklı değilse
if (u.age > 18 && u.orders.length > 5 && !u.banned) {
  applyDiscount(u);
}

// Temiz: niyet fonksiyon adında
if (isLoyalAdult(u)) applyDiscount(u);
```

Değerli yorumlar *neden* sorusunu cevaplar: "Bu kontrolü burada yapıyoruz çünkü
ödeme sağlayıcısı 3 saniyeden sonra aynı isteği tekrarlıyor." Kod "ne"yi ve
"nasıl"ı anlatabilir, "neden"i anlatamaz. Ayrıca emin olmadığın şeyleri ("bu
mantıktan emin değilim, X durumunu test etmedim") yorumla işaretlemek de değerlidir.

**Refactoring:** Extract Function, Change Function Declaration, Introduce
Assertion.

### Koku → Refactoring hızlı eşleme

```mermaid
flowchart LR
    subgraph SMELLS["Kokular"]
        LF["Long Function"]
        LC["Large Class"]
        FE["Feature Envy"]
        DCL["Data Clumps"]
        SS["Shotgun Surgery"]
        PO["Primitive Obsession"]
        MCH["Message Chains"]
        MM["Middle Man"]
        RS["Repeated Switches"]
        GD["Global Data"]
    end
    subgraph REFS["Refactoring'ler"]
        EF["Extract Function"]
        EC["Extract Class"]
        MF["Move Function"]
        IPO["Introduce Parameter Object"]
        CFC["Combine Functions into Class"]
        RPO["Replace Primitive with Object"]
        HD["Hide Delegate"]
        RMM["Remove Middle Man"]
        RCP["Replace Conditional with Polymorphism"]
        EV["Encapsulate Variable"]
    end
    LF --> EF
    LC --> EC
    FE --> MF
    DCL --> IPO
    SS --> MF
    SS --> CFC
    PO --> RPO
    MCH --> HD
    MM --> RMM
    RS --> RCP
    GD --> EV
```

> **Düzeltme notu:** Eski diyagram Shotgun Surgery için sadece Inline Function/Class
> öneriyordu. Bu kokunun birincil ilacı dağılmış mantığı tek yerde toplamaktır
> (Move Function, Move Field, Combine Functions into Class). Inline, yanlış
> bölünmüş parçaları birleştirmek için bir ara adımdır.

---

## 7. 🧰 Temel Refactoring'ler

Kitabın katalog kısmı (6-12. bölümler) her refactoring'i aynı formatta anlatır: bir
isim, kısa bir taslak (sketch), motivasyon, mekanik (adım adım nasıl yapılır) ve
örnekler. Bu rehberde her bölümün tüm refactoring'lerini bir tabloda listeliyor,
en önemlilerini kendi örneklerimizle ayrıntılandırıyoruz.

Önemli bir gözlem: katalogdaki refactoring'lerin çoğu **çift yönlüdür**. Extract
Function'ın tersi Inline Function, Hide Delegate'in tersi Remove Middle Man'dir.
Bu, refactoring'in "doğru tasarıma" doğru tek yönlü bir yolculuk olmadığını gösterir.
Doğru yapı bağlama göre değişir ve sen o bağlama göre iki yöne de gidebilmelisin.

Kitabın 6. bölümü en sık kullanılan refactoring'leri toplar:

| Refactoring | Ne yapar | Tersi |
|---|---|---|
| Extract Function | Bir kod parçasını adlandırılmış fonksiyona çıkarır | Inline Function |
| Inline Function | Gövdesi adı kadar açık fonksiyonu çağrı yerine koyar | Extract Function |
| Extract Variable | Karmaşık ifadenin bir parçasına isim verir | Inline Variable |
| Inline Variable | İfadeden fazlasını söylemeyen değişkeni kaldırır | Extract Variable |
| Change Function Declaration | Fonksiyonun adını veya parametrelerini değiştirir | — |
| Encapsulate Variable | Veriye erişimi fonksiyonlarla sarar | — |
| Rename Variable | Değişkene daha iyi isim verir | — |
| Introduce Parameter Object | Birlikte dolaşan parametreleri nesneye toplar | — |
| Combine Functions into Class | Aynı veri üzerinde çalışan fonksiyonları sınıfta toplar | — |
| Combine Functions into Transform | Türetilmiş değerleri hesaplayan bir dönüşüm fonksiyonu yazar | — |
| Split Phase | Bir işlemi ara veri yapısıyla ayrılan iki faza böler | — |

### Extract Function

Katalogdaki en önemli refactoring. Fowler'ın kuralı: bir kod parçasının **ne yaptığını**
anlamak için çaba harcıyorsan, onu adı "ne"yi söyleyen bir fonksiyona çıkar.
Fonksiyonun uzunluğu veya tekrar kullanımı değil, **niyet ile implementasyonun
ayrılması** önemli.

```typescript
// Önce
function printInvoice(invoice: Invoice): void {
  printHeader(invoice.company);

  let unpaid = 0;
  for (const p of invoice.payments) {
    if (p.status === 'pending') unpaid += p.amount;
  }

  // gecikme durumu
  const overdue = invoice.dueDate.getTime() < Date.now();
  console.log(`Müşteri: ${invoice.customer}`);
  console.log(`Ödenmemiş: ${formatTry(unpaid)}`);
  if (overdue) console.log('GECİKMİŞ');
}
```

```typescript
// Sonra
function printInvoice(invoice: Invoice, now = Date.now()): void {
  printHeader(invoice.company);
  const unpaid = unpaidAmount(invoice);
  printDetails(invoice, unpaid, isOverdue(invoice, now));
}

function unpaidAmount(invoice: Invoice): number {
  return invoice.payments
    .filter((p) => p.status === 'pending')
    .reduce((sum, p) => sum + p.amount, 0);
}

function isOverdue(invoice: Invoice, now: number): boolean {
  return invoice.dueDate.getTime() < now;
}

function printDetails(
  invoice: Invoice,
  unpaid: number,
  overdue: boolean,
): void {
  console.log(`Müşteri: ${invoice.customer}`);
  console.log(`Ödenmemiş: ${formatTry(unpaid)}`);
  if (overdue) console.log('GECİKMİŞ');
}
```

`now` parametresi bir seam: varsayılan değeri `Date.now()` olduğu için mevcut
çağıranlar etkilenmiyor, testler sabit bir zaman verebiliyor.

**Mekanik (kısaltılmış):**

1. Yeni fonksiyonu oluştur, ona *ne yaptığına* göre isim ver (nasıl yaptığına göre
   değil).
2. Çıkarılacak kodu yeni fonksiyona kopyala.
3. Kodun kullandığı yerel değişkenleri incele:
   - Sadece okunanlar → parametre olur.
   - Sadece blok içinde kullanılanlar → yeni fonksiyonun yereli olur.
   - Blok içinde değiştirilip dışarıda kullanılan **tek** değişken → dönüş değeri olur.
   - Birden fazlaysa → önce başka refactoring'lerle (Split Variable, Replace Temp
     with Query) sadeleştir, ya da bir nesne döndür.
4. Orijinal kodu yeni fonksiyona çağrıyla değiştir. Test et.

```mermaid
flowchart LR
    subgraph BEFORE["Önce: tek fonksiyon"]
        P1["printInvoice: başlık + döngü + tarih + yazdırma"]
    end
    subgraph AFTER["Sonra: niyet ve detay ayrı"]
        P2["printInvoice"] --> H["printHeader"]
        P2 --> U["unpaidAmount"]
        P2 --> O["isOverdue"]
        P2 --> D["printDetails"]
    end
    BEFORE -->|"Extract Function x3"| AFTER
```

**Ne zaman yapmamalı:** Çıkardığın fonksiyonun adı gövdesinden daha açıklayıcı
değilse (`function add(a, b) { return a + b; }`), ya da çıkarma için çok fazla
parametre geçmen gerekiyorsa (bu, yanlış sınırı seçtiğinin işaretidir). Çok
fazla küçük fonksiyon arasında atlayarak okumak da yorucudur; çağrılan
fonksiyonlar iyi adlandırılmışsa okuyucu içlerine girmek zorunda kalmaz.
Adlandırma kötüyse, küçük fonksiyonlar kodu daha da anlaşılmaz yapar.

Performans endişesi: JavaScript motorları (V8) küçük ve sık çağrılan fonksiyonları
çoğunlukla inline eder. Fonksiyon çağrısı maliyeti nadiren gerçek bir sorundur.

### Inline Function

Fonksiyonun gövdesi adı kadar açıksa, ya da yanlış bölünmüş fonksiyonları yeniden
gruplamak için önce hepsini tek yerde toplamak istiyorsan:

```typescript
// Önce: dolaylama bir şey katmıyor
function rating(driver: Driver): number {
  return moreThanFiveLateDeliveries(driver) ? 2 : 1;
}
function moreThanFiveLateDeliveries(driver: Driver): boolean {
  return driver.lateDeliveries > 5;
}

// Sonra
function rating(driver: Driver): number {
  return driver.lateDeliveries > 5 ? 2 : 1;
}
```

Dikkat: fonksiyon polimorfikse (alt sınıflarda eziliyorsa) inline edemezsin.
Fonksiyon başka modüllerden de çağrılıyorsa tüm çağıranları güncellemen gerekir.

### Extract Variable

Karmaşık bir ifadenin parçalarına isim vermek. Değişken sadece bu fonksiyonda
anlamlıysa Extract Variable; daha geniş bağlamda anlamlıysa (başka fonksiyonlar da
kullanacaksa) Extract Function daha iyidir.

```typescript
// Önce
function shippingCost(p: Parcel): number {
  return (
    Math.max(p.weightKg, (p.l * p.w * p.h) / 5_000) * 1_200 +
    (p.isFragile ? 3_000 : 0) -
    Math.min(p.weightKg * 100, 2_000)
  );
}

// Sonra: her terim adını aldı, iş kuralı görünür oldu
function shippingCost(p: Parcel): number {
  // Taşıyıcılar hacimli paketleri "boyutsal ağırlık" ile
  // fiyatlar: l*w*h / 5000 (cm -> kg eşdeğeri).
  const volumetricKg = (p.l * p.w * p.h) / 5_000;
  const billableKg = Math.max(p.weightKg, volumetricKg);
  const base = billableKg * 1_200;
  const fragileFee = p.isFragile ? 3_000 : 0;
  const loyaltyDiscount = Math.min(p.weightKg * 100, 2_000);
  return base + fragileFee - loyaltyDiscount;
}
```

Sıra önemli: orijinal ifadede toplama ve çıkarmanın sırası değişmedi. Kayan noktalı
sayılarda `a + b - c` ile `a - c + b` her zaman aynı sonucu vermez; refactoring
sırasında aritmetik sırasını değiştirmemek güvenlidir.

### Inline Variable

Değişken adı ifadeden fazlasını söylemiyorsa veya başka bir refactoring'in önüne
geçiyorsa:

```typescript
// Önce
const basePrice = order.basePrice;
return basePrice > 1_000;

// Sonra
return order.basePrice > 1_000;
```

### Change Function Declaration

Fonksiyon adını değiştirmek, parametre eklemek/çıkarmak, parametre sırasını
değiştirmek. 1. baskıdaki *Rename Method*, *Add Parameter*, *Remove Parameter*
refactoring'lerini birleştirir. Ad: *Rename Function* de denir.

Fonksiyon az yerde çağrılıyorsa IDE'nin "Rename Symbol" komutu ile tek adımda
yaparsın (*basit mekanik*). Çok yerde çağrılıyorsa, özellikle başka ekiplerin veya
servislerin kullandığı bir API ise, **migration mekaniği** gerekir:

```typescript
// Adım 1: yeni imzayı oluştur, eski fonksiyon onu çağırsın.
export function circumference(radius: number): number {
  return 2 * Math.PI * radius;
}

/** @deprecated circumference kullanın. */
export function circum(radius: number): number {
  return circumference(radius);
}

// Adım 2: çağıranları tek tek circumference'a taşı.
//         Her taşımadan sonra test et, commit at.
// Adım 3: circum'u kullanan kalmayınca sil.
```

```mermaid
flowchart LR
    A["Eski: circum()"] --> B["circum() içini çıkar → circumference()"]
    B --> C["circum() artık sadece delege eder, @deprecated"]
    C --> D["Çağıranlar tek tek circumference() kullanır"]
    D --> E["Kullanan kalmadı: circum() silinir"]
```

`@deprecated` JSDoc etiketi, TypeScript editörlerinde çağrıların üstünü çizer ve
bunu taşımayı unutmamak için kullanışlı bir hatırlatıcıdır. Yayınlanmış bir
kütüphanede eski fonksiyonu silmek, semver'e göre major versiyon gerektirir.

Parametre eklerken de aynı yöntem işler: yeni parametreyi önce isteğe bağlı
(varsayılan değerli) ekle, çağıranları güncelle, sonra zorunlu yap.

### Encapsulate Variable

Global veya geniş kapsamlı değiştirilebilir veriyi fonksiyonlarla sarmak. Detayı
[Global Data](#smell-5-global-data-global-veri) kokusunda gördük. Veriyi kapsüllemek
genelde diğer refactoring'lerin ilk adımıdır: verinin nerede kullanıldığını
görmeni ve değişiklikleri izlemeni sağlar.

Kapsülleme sırasında **değer kopyalama** sorusu çıkar. Getter iç nesneyi
döndürürse çağıran onu değiştirebilir:

```typescript
let owner: Owner = { firstName: 'Ayşe', lastName: 'Demir' };

export function getOwner(): Readonly<Owner> {
  // İki seçenek:
  // 1) kopya döndür: güvenli, ama her çağrıda alloc
  // 2) Readonly tip döndür: derleme zamanında korur,
  //    çalışma anında korumaz (as any ile aşılır)
  return { ...owner };
}

export function setOwner(next: Owner): void {
  owner = { ...next };
}
```

Kopya döndürmenin bir yan etkisi var: `getOwner() === getOwner()` artık `false`.
Bu, nesne kimliğine güvenen bir kod varsa (memoization, `Set` içinde arama)
gözlemlenebilir davranışı değiştirir. Refactoring'in "küçük" adımları bile bazen
bu tür ince farklar taşır.

### Rename Variable

İsim kodun en önemli belgesi. Kısa kapsamlı değişkenlerde kısa isim kabul edilebilir
(`for (const x of xs)`), geniş kapsamlı ve uzun ömürlü değişkenlerde dikkatli
isim gerekir. Değişken modül dışına açıksa önce Encapsulate Variable uygulanır.

### Introduce Parameter Object

[Data Clumps](#smell-10-data-clumps-veri-kümeleri) kokusunun ilacı. Birlikte
dolaşan parametreleri bir nesneye toplar. Asıl kazanç, o nesneye davranış
taşınabilmesidir (`DateRange.contains`).

```typescript
// Önce
function readingsOutside(
  readings: Reading[],
  min: number,
  max: number,
): Reading[] {
  return readings.filter((r) => r.temp < min || r.temp > max);
}

// Sonra
class NumberRange {
  constructor(
    readonly min: number,
    readonly max: number,
  ) {}
  contains(n: number): boolean {
    return n >= this.min && n <= this.max;
  }
}

function readingsOutside(readings: Reading[], range: NumberRange) {
  return readings.filter((r) => !range.contains(r.temp));
}
```

Davranış korunuyor mu? `r.temp < min || r.temp > max` ifadesinin değili
`r.temp >= min && r.temp <= max`'tır. `NaN` bir sıcaklık değeri için: eski
ifade `false || false = false` döner (dışarıda sayılmaz); yeni ifade
`!(false && false) = true` döner (dışarıda sayılır). **Davranış değişti.**
Sınır değerlerde ve `NaN` gibi özel değerlerde mantıksal dönüşümler beklenmedik
farklar yaratır. Ya `NaN` veri kaynağında engellenmeli ya da `contains` tam tersini
değil, eski koşulu birebir korumalı:

```typescript
  isOutside(n: number): boolean {
    return n < this.min || n > this.max;
  }
```

Bu, AI'ın veya insanın "mantıksal olarak eşdeğer" diye yaptığı dönüşümlerin
neden test edilmesi gerektiğine iyi bir örnek.

### Combine Functions into Class

Aynı veri üzerinde çalışan bir grup fonksiyon varsa, onları veriyle birlikte bir
sınıfta toplar. Böylece fonksiyonlara her seferinde aynı veriyi geçmek gerekmez ve
türetilmiş değerler tutarlı hesaplanır.

```typescript
// Önce: üç fonksiyon, hepsi aynı reading'i alıyor
const baseCharge = (r: Reading) => baseRate(r.month) * r.quantity;
const taxableCharge = (r: Reading) =>
  Math.max(0, baseCharge(r) - taxThreshold(r.year));

// Sonra
class MeterReading {
  constructor(private readonly r: Reading) {}

  get baseCharge(): number {
    return baseRate(this.r.month) * this.r.quantity;
  }
  get taxableCharge(): number {
    return Math.max(0, this.baseCharge - taxThreshold(this.r.year));
  }
}
```

### Combine Functions into Transform

Aynı amaç için alternatif: veriyi alıp türetilmiş alanlarla zenginleştirilmiş
**yeni** bir veri yapısı döndüren dönüşüm fonksiyonu. Kaynak veri değişmiyorsa
(değişmez veri, örneğin bir event veya API yanıtı) transform daha uygundur. Kaynak
değişebiliyorsa class daha güvenlidir, çünkü transform'un hesapladığı türetilmiş
değerler eskiyebilir.

```typescript
interface EnrichedReading extends Reading {
  readonly baseCharge: number;
  readonly taxableCharge: number;
}

function enrichReading(r: Reading): EnrichedReading {
  const baseCharge = baseRate(r.month) * r.quantity;
  return {
    ...r, // kaynak nesneyi değiştirme, kopyala
    baseCharge,
    taxableCharge: Math.max(0, baseCharge - taxThreshold(r.year)),
  };
}
```

### Split Phase

Bir kod iki farklı işle uğraşıyorsa (girdiyi çözümle, sonra işle; hesapla, sonra
biçimlendir), onları ara veri yapısıyla ayrılan iki faza böler. Derleyiciler bu
yapının klasik örneğidir: parse → AST → codegen. Açılış örneğimizdeki
`buildReceipt` + `renderText` bir Split Phase'dir.

```mermaid
flowchart LR
    IN["Ham girdi: CSV satırı, HTTP body"] --> P1["Faz 1: parse + doğrula"]
    P1 --> DS["Ara veri yapısı: tipli, doğrulanmış"]
    DS --> P2["Faz 2: iş mantığı"]
    P2 --> OUT["Sonuç"]
```

Bir backend servisinde bunun karşılığı: route → controller (girdiyi doğrula, tipli
bir komut nesnesine çevir) → service (iş mantığı). İş mantığı hiçbir zaman ham
`req.body` görmez. Bu ayrım test etmeyi de kolaylaştırır: faz 2'yi HTTP olmadan,
tipli nesnelerle test edersin.

```typescript
// Önce: parse ve iş mantığı iç içe
function priceOrderCsv(row: string, catalog: Catalog): number {
  const [sku, qtyText] = row.split(',');
  const product = catalog.get(sku ?? '');
  if (!product) throw new Error(`bilinmeyen sku: ${sku}`);
  return product.price * Number(qtyText);
}

// Sonra: faz 1 sadece parse eder, faz 2 sadece hesaplar
interface OrderRow {
  readonly sku: string;
  readonly quantity: number;
}

function parseOrderRow(row: string): OrderRow {
  const [sku = '', qtyText = ''] = row.split(',');
  return { sku, quantity: Number(qtyText) };
}

function priceOrder(o: OrderRow, catalog: Catalog): number {
  const product = catalog.get(o.sku);
  if (!product) throw new Error(`bilinmeyen sku: ${o.sku}`);
  return product.price * o.quantity;
}

const priceOrderCsv = (row: string, catalog: Catalog) =>
  priceOrder(parseOrderRow(row), catalog);
```

Davranış kontrolü: eski kodda `row` içinde virgül yoksa `qtyText` `undefined`
olur ve `Number(undefined)` `NaN` verir. Yeni kodda varsayılan `''` olur ve
`Number('')` **`0`** verir. Fiyat `NaN` yerine `0` döner: bu bir davranış değişikliği.
Davranışı korumak için `qtyText` varsayılanını kaldırıp `Number(qtyText)` ile
`undefined`'ı geçirmek gerekir. Daha iyisi, parse fazında açık doğrulama eklemek;
ama bu, bilinçli ve ayrı bir davranış değişikliği:

```typescript
function parseOrderRow(row: string): OrderRow {
  const [sku, qtyText] = row.split(',');
  const quantity = Number(qtyText);
  // Ayrı commit: geçersiz satırı sessizce NaN fiyata
  // çevirmek yerine erken ve açık hata ver.
  if (!sku || !Number.isInteger(quantity) || quantity <= 0) {
    throw new Error(`geçersiz satır: ${row}`);
  }
  return { sku, quantity };
}
```

Split Phase'in en büyük faydası tam burada: doğrulama tek bir yerde toplanır.

---

## 8. 🔒 Kapsülleme

Modüler tasarımın temeli, her modülün sistemin geri kalanından neyi gizlediğidir.
Kitabın 7. bölümü bu gizlemeyi sağlayan refactoring'leri toplar.

| Refactoring | Ne yapar |
|---|---|
| Encapsulate Record | Ham kayıt (object literal) yerine sınıf kullanır |
| Encapsulate Collection | Koleksiyonun kendisini değil, kontrollü erişimi açar |
| Replace Primitive with Object | `string`/`number` yerine domain nesnesi |
| Replace Temp with Query | Geçici değişkeni fonksiyona çevirir |
| Extract Class | Çok iş yapan sınıftan yeni sınıf çıkarır |
| Inline Class | İşe yaramayan sınıfı diğerine katar |
| Hide Delegate | `a.b.c()` yerine `a.c()` |
| Remove Middle Man | Hide Delegate'in tersi |
| Substitute Algorithm | Algoritmayı daha anlaşılır olanıyla değiştirir |

### Encapsulate Record

Object literal'ler esnektir ama iki sorunu vardır: hangi alanların saklandığını,
hangilerinin hesaplandığını ayırt etmezler ve herkes her alanı değiştirebilir.
TypeScript'te tip tanımı ilk sorunu kısmen çözer; ikincisi için sınıf veya
`readonly` gerekir.

```typescript
// Önce: herkes her şeyi değiştirebilir
const organization = { name: 'Kuzey Kooperatifi', country: 'TR' };
organization.name = ''; // kontrol yok

// Sonra
class Organization {
  #name: string;
  readonly country: string;

  constructor(data: { name: string; country: string }) {
    this.#name = data.name;
    this.country = data.country;
  }

  get name(): string {
    return this.#name;
  }

  rename(next: string): void {
    // Yeni doğrulama = yeni davranış: ayrı commit + test.
    if (!next.trim()) throw new Error('isim boş olamaz');
    this.#name = next.trim();
  }
}
```

Kitapta dikkat çekilen bir nokta: iç içe kayıtlar (JSON gibi derin yapılar)
kapsüllenirken önce en dıştaki kayıt kapsüllenir, sonra kullanım yerlerine göre
içerdekiler. Hepsini bir anda sınıfa çevirmek gerekmez.

### Encapsulate Collection

Bir getter iç diziyi doğrudan döndürüyorsa, sınıf habersizce değiştirilebilir:

```typescript
// Önce
class Team {
  members: Member[] = [];
}
team.members.push(intruder); // Team'in kuralları devre dışı

// Sonra
class Team {
  static readonly MAX_SIZE = 12;
  readonly #members: Member[] = [];

  get members(): readonly Member[] {
    return [...this.#members];
  }

  add(member: Member): void {
    if (this.#members.length >= Team.MAX_SIZE) {
      throw new Error('takım dolu');
    }
    if (this.#members.some((m) => m.id === member.id)) {
      throw new Error('zaten üye');
    }
    this.#members.push(member);
  }

  remove(memberId: string): void {
    const i = this.#members.findIndex((m) => m.id === memberId);
    if (i === -1) throw new Error('üye değil');
    this.#members.splice(i, 1);
  }
}
```

`readonly Member[]` dönüş tipi derleme zamanında `push`'u engeller; kopya da
çalışma anında korur. Takım büyükse ve getter sık çağrılıyorsa kopya maliyeti
olabilir; o zaman sadece `readonly` tipe güvenmek veya bir iterator döndürmek
düşünülebilir.

### Replace Primitive with Object

[Primitive Obsession](#smell-11-primitive-obsession-ilkel-tip-takıntısı) kokusunun ilacı.
Fowler'ın gözlemi: başta basit bir `string` olan telefon numarası, zamanla biçimlendirme,
alan kodu çıkarma, doğrulama gibi davranışlar kazanır. Nesneye çevirdiğin an bu
davranışların bir evi olur. Bu refactoring küçük başlar (sadece sarmalayıcı sınıf)
ve zamanla değerini kanıtlar.

### Replace Temp with Query

Geçici değişkeni bir fonksiyona (sorguya) çevirmek. En çok sınıf içinde işe yarar:
değişken metot olunca, sınıfın diğer metotları da onu kullanabilir ve Extract
Function için değişken engeli kalkar.

```typescript
// Önce
class OrderLine {
  constructor(
    readonly quantity: number,
    readonly unitPrice: number,
  ) {}

  get price(): number {
    const basePrice = this.quantity * this.unitPrice;
    const factor = basePrice > 100_000 ? 0.95 : 0.98;
    return basePrice * factor;
  }
}

// Sonra
class OrderLine {
  constructor(
    readonly quantity: number,
    readonly unitPrice: number,
  ) {}

  get price(): number {
    return this.basePrice * this.discountFactor;
  }

  get basePrice(): number {
    return this.quantity * this.unitPrice;
  }

  get discountFactor(): number {
    return this.basePrice > 100_000 ? 0.95 : 0.98;
  }
}
```

Önkoşul: değişken **bir kez** atanmalı ve hesaplama **yan etkisiz ve deterministik**
olmalı. `Date.now()`, rastgele sayı veya veritabanı çağrısı içeren bir hesaplamayı
sorguya çevirirsen, her çağrı farklı sonuç verebilir veya maliyet katlanır. Bu
durumda geçici değişken kalmalı.

### Extract Class ve Inline Class

Bir sınıf büyüdükçe bazı alan ve metot grupları birbirleriyle daha çok ilişkili
hâle gelir. Ortak önekli alanlar veya birlikte değişen alanlar Extract Class
adayıdır:

```mermaid
classDiagram
    direction LR
    class PersonEski {
        name
        officeAreaCode
        officeNumber
        telephoneNumber()
    }
    class PersonYeni {
        name
        telephoneNumber()
    }
    class TelephoneNumber {
        areaCode
        number
        toString()
    }
    PersonYeni --> TelephoneNumber
```

Inline Class tersidir: Extract edilmiş bir sınıf zamanla küçülüp işlevsiz kaldıysa
geri katılır. Bazen iki sınıfın sorumluluklarını yeniden dağıtmak için önce Inline
Class ile birleştirip sonra Extract Class ile farklı şekilde bölmek en kolay yoldur.

### Hide Delegate ve Remove Middle Man

```typescript
// İstemci, Person'ın Department ile ilişkisini biliyor
const manager = person.department.manager;

// Hide Delegate: Person bu bilgiyi gizler
class Person {
  constructor(private readonly department: Department) {}
  get manager(): Person {
    return this.department.manager;
  }
}
const manager2 = person.manager;
```

Department'ın yapısı değişirse sadece Person değişir, istemciler değil. Ama
Department'ın her yeni özelliği için Person'a bir iletici metot eklemek gerekiyorsa
Person bir [Middle Man](#smell-18-middle-man-aracı) olur ve Remove Middle Man ile
istemcinin doğrudan `department`'a erişmesine izin verilir.

### Substitute Algorithm

Bazen kodu adım adım düzeltmek yerine algoritmanın tamamını daha anlaşılır bir
versiyonla değiştirmek gerekir. Önkoşul: önce fonksiyonu olabildiğince küçültmek
(Extract Function ile) ve sonuçlarını testlerle kilitlemek.

```typescript
// Önce
function findSuspect(people: string[]): string {
  for (const p of people) {
    if (p === 'Ali') return 'Ali';
    if (p === 'Veli') return 'Veli';
    if (p === 'Ayşe') return 'Ayşe';
  }
  return '';
}

// Sonra
const SUSPECTS = new Set(['Ali', 'Veli', 'Ayşe']);

function findSuspect(people: readonly string[]): string {
  return people.find((p) => SUSPECTS.has(p)) ?? '';
}
```

---

## 9. 🚚 Özellikleri Taşımak

Kitabın 8. bölümü kodu bağlamlar arasında taşıyan refactoring'leri toplar. Temel
soru: **bu kod, hangi veriyle en çok konuşuyor?**

| Refactoring | Ne yapar |
|---|---|
| Move Function | Fonksiyonu daha çok etkileştiği modüle taşır |
| Move Field | Alanı daha uygun kayda/sınıfa taşır |
| Move Statements into Function | Her çağrıda tekrarlanan kodu fonksiyonun içine alır |
| Move Statements to Callers | Çağıranlar arasında farklılaşan kodu dışarı çıkarır |
| Replace Inline Code with Function Call | Var olan bir fonksiyonun işini yapan kodu çağrıyla değiştirir |
| Slide Statements | İlişkili satırları yan yana getirir |
| Split Loop | Birden fazla iş yapan döngüyü böler |
| Replace Loop with Pipeline | Döngüyü `filter`/`map`/`reduce` zincirine çevirir |
| Remove Dead Code | Kullanılmayan kodu siler |

### Move Function

```typescript
// Önce: mesafe hesabı Account'ta, ama tamamen GPS verisiyle çalışıyor
class Account {
  totalDistance(points: readonly GeoPoint[]): number {
    let total = 0;
    for (let i = 1; i < points.length; i++) {
      total += haversineKm(points[i - 1]!, points[i]!);
    }
    return total;
  }
}

// Sonra: veriyle birlikte yaşayan bir modülde, tek başına test edilebilir
// track.ts
export function totalDistanceKm(points: readonly GeoPoint[]): number {
  let total = 0;
  for (let i = 1; i < points.length; i++) {
    total += haversineKm(points[i - 1]!, points[i]!);
  }
  return total;
}
```

**Mekanik:** fonksiyonun kullandığı her şeyi incele (taşınması gereken yardımcılar
var mı?), yeni yerde kopyasını oluştur, eskisini yeniye delege edecek şekilde
değiştir, test et, sonra çağıranları tek tek yeniye taşı ve eskiyi sil
(Change Function Declaration'daki migration'a benzer).

### Move Field

Veri yapıları programın iskeletidir. Bir alan, onu kullanan kodun yanında değilse
(birlikte değişen veriler farklı yerlerdeyse) taşınır. Örneğin `discountRate`
`Customer` üzerindeyken iş kuralı onu sözleşmeye (`CustomerContract`) bağlıyorsa.
Önce alanı kapsülle (getter/setter), sonra taşı: kapsülleme sayesinde
değişiklik tek bir noktada olur.

### Move Statements into Function / to Callers

```typescript
// Move Statements into Function: her çağıran aynı satırı tekrar ediyor
emitPhoto(out, photo);
out.push(`<p>konum: ${photo.location}</p>`); // 4 yerde aynı

// Bu satır emitPhoto'nun içine alınır.
// Ters yön (Move Statements to Callers): çağıranlardan biri
// bu satırı farklı istemeye başlarsa satır tekrar dışarı çıkar.
```

Bu iki refactoring, fonksiyon sınırlarının **zamanla kayabileceğini** gösterir.
Bir fonksiyonun gövdesi, onu çağıranların ortak ihtiyacını yansıtmalıdır; ortak
ihtiyaç değişince sınır da değişir.

### Slide Statements

İlişkili satırları yan yana getirmek. Genelde başka bir refactoring'in hazırlığıdır:
Extract Function yapmadan önce çıkarılacak satırları bir araya toplamak gibi.

```typescript
// Önce: kullanıcı ve kampanya satırları iç içe
const user = await loadUser(id);
const campaign = await loadCampaign(code);
const greeting = `Merhaba ${user.name}`;
const discount = campaign.rate;

// Sonra: her grup bir arada, Extract Function'a hazır
const user = await loadUser(id);
const greeting = `Merhaba ${user.name}`;

const campaign = await loadCampaign(code);
const discount = campaign.rate;
```

Satırları kaydırmanın güvenli olup olmadığını belirleyen şey **yan etkiler**dir.
Bir satırın, üzerinden atladığı satırla veri bağımlılığı varsa veya ikisinin de yan
etkisi varsa (iki `await`'in sırası önemliyse: biri diğerinin yazdığını okuyorsa),
kaydırma davranışı değiştirebilir. Yukarıdaki örnekte iki yükleme bağımsız; bu
yüzden kaydırma güvenli. Hatta bağımsız oldukları için `Promise.all` ile paralel
yapılabilir, ama bu bir performans değişikliği, ayrı bir adım.

### Split Loop

Bir döngü iki farklı şey hesaplıyorsa, her birini ayrı döngüye böl. Amaç, her
hesaplamayı ayrı ayrı anlamak ve sonra ayrı fonksiyonlara çıkarabilmek.

```typescript
// Önce
let youngest = Infinity;
let totalSalary = 0;
for (const p of people) {
  if (p.age < youngest) youngest = p.age;
  totalSalary += p.salary;
}

// Adım 1: Split Loop
let totalSalary = 0;
for (const p of people) totalSalary += p.salary;

let youngest = Infinity;
for (const p of people) if (p.age < youngest) youngest = p.age;

// Adım 2: her döngü kendi fonksiyonuna ve pipeline'a
const totalSalary = people.reduce((s, p) => s + p.salary, 0);
const youngest = people.reduce((m, p) => Math.min(m, p.age), Infinity);
```

> **Düzeltme notu:** Eski sürüm `Math.min(...people.map((p) => p.age))`
> kullanıyordu. Spread ile çok büyük dizileri fonksiyon argümanı olarak geçmek,
> motorun argüman sınırını aşınca `RangeError` fırlatır (yüz binler mertebesinde
> elemanda). `reduce` bu sınırdan etkilenmez ve boş dizide eski kodla aynı şekilde
> `Infinity` döner.

İki kez dolaşmak performans sorunu mu? Fowler'ın cevabı: önce refactor et, sonra
ölç. Çoğu durumda fark ölçülemez; ölçülebilirse döngüleri yeniden birleştirmek
kolaydır, ama artık ne yaptığını anlayarak.

### Replace Loop with Pipeline

```typescript
// Önce
const names: string[] = [];
for (const p of people) {
  if (p.age >= 18) {
    if (p.city === 'İzmir') names.push(p.name.toUpperCase());
  }
}
names.sort();

// Sonra
const names = people
  .filter((p) => p.age >= 18)
  .filter((p) => p.city === 'İzmir')
  .map((p) => p.name.toLocaleUpperCase('tr-TR'))
  .sort((a, b) => a.localeCompare(b, 'tr'));
```

**Dikkat, son satırda iki davranış değişikliği var.** `toUpperCase()` ile
`toLocaleUpperCase('tr-TR')` farklı sonuç verir: `'i'.toUpperCase()` → `'I'`,
Türkçe kurallarla → `'İ'`. Varsayılan `sort()` UTF-16 kod birimlerine göre
sıralar, `localeCompare` dil kurallarına göre. İkisi de muhtemelen *iyileştirme*
ama refactoring değil. Saf refactoring hâli:

```typescript
const names = people
  .filter((p) => p.age >= 18 && p.city === 'İzmir')
  .map((p) => p.name.toUpperCase())
  .sort();
```

Türkçe karakter düzeltmesi, testiyle birlikte ayrı bir commit olur. Bu ayrım
pedantik görünebilir ama değerli: bir gün "sıralama değişti" diye bir bug raporu
gelirse, hangi commit'in değiştirdiğini git log söyler.

Pipeline'ı her zaman tercih etme. `for...of` daha iyi olduğu durumlar: erken çıkış
gerektiğinde (`find` ve `some` bunu da karşılar), sıralı `await` gerektiğinde,
veya döngü gövdesi birden çok koleksiyonu aynı anda güncelliyorsa.

Yan not: async işlemlerde pipeline cazibesi bir tuzak barındırır.
`users.map(async (u) => db.save(u))` tüm kayıtları aynı anda başlatır: bin
kullanıcı için bin eşzamanlı sorgu. Büyük veride bunu sınırlı eşzamanlılıkla
veya toplu yazmayla (bulk write) yapmak gerekir.

### Remove Dead Code

Kullanılmayan kodu sil. "Belki lazım olur" diye yorum satırına alma; versiyon
kontrolü onu hatırlıyor. Ölü kod, okuyanın "bu kullanılıyor mu?" diye zaman
harcamasına neden olur. TypeScript'te `noUnusedLocals`, `noUnusedParameters` ve
`knip` gibi araçlar kullanılmayan export'ları bulmaya yardım eder.

---

## 10. 📊 Veriyi Düzenlemek

| Refactoring | Ne yapar |
|---|---|
| Split Variable | Birden fazla amaçla kullanılan değişkeni böler |
| Rename Field | Kayıt alanına daha iyi isim verir |
| Replace Derived Variable with Query | Hesaplanabilen değeri saklamak yerine hesaplar |
| Change Reference to Value | Paylaşılan nesneyi değişmez değer nesnesine çevirir |
| Change Value to Reference | Kopyalanan değeri paylaşılan referansa çevirir |
| Replace Magic Literal *(web kataloğu)* | Sihirli sabiti isimli sabite çevirir |

### Split Variable

Bir değişken, döngü sayacı veya biriktirici (accumulator) değilse ve birden fazla
kez atanıyorsa, büyük ihtimalle birden fazla iş yapıyordur.

```typescript
// Önce: temp iki farklı anlam taşıyor
let temp = 2 * (height + width);
console.log(`Çevre: ${temp}`);
temp = height * width;
console.log(`Alan: ${temp}`);

// Sonra
const perimeter = 2 * (height + width);
console.log(`Çevre: ${perimeter}`);
const area = height * width;
console.log(`Alan: ${area}`);
```

`let` yerine `const` kullanabildiğin her yer, okuyucuya "bu değer değişmeyecek"
garantisi verir. ESLint'in `prefer-const` kuralı bunu otomatik önerir.

Parametrelere atama da bu kokunun bir türü: `function f(input) { input = ... }`
yerine yeni bir değişken tanımla.

### Rename Field

Alan adları özellikle önemlidir, çünkü veri yapıları programın geri kalanını
anlamanın anahtarıdır. Bir alan birçok yerde kullanılıyorsa: kaydı kapsülle,
private alanı yeniden adlandır, erişimcileri yeniden adlandır.

Kalıcı veride (veritabanı kolonları, JSON API alanları, Kafka mesaj şemaları)
yeniden adlandırma basit bir refactoring değildir. Eski ve yeni okuyucular aynı
anda yaşar; bunun için [Parallel Change](#parallel-change-expand--contract)
gerekir.

### Replace Derived Variable with Query

Hesaplanabilen bir değeri ayrıca saklamak, değiştirilebilir verinin en riskli
biçimidir: kaynak değişip türetilmiş değer güncellenmezse tutarsızlık oluşur.

```typescript
// Önce: discountedTotal elle senkron tutuluyor
class Cart {
  #items: Item[] = [];
  #discount = 0;
  #discountedTotal = 0;

  setDiscount(d: number) {
    this.#discount = d;
    this.#discountedTotal = this.#rawTotal() - d;
  }
  addItem(i: Item) {
    this.#items.push(i);
    // Bug: #discountedTotal güncellenmiyor
  }
  get discountedTotal() {
    return this.#discountedTotal;
  }
  #rawTotal() {
    return this.#items.reduce((s, i) => s + i.price, 0);
  }
}

// Sonra: türetilir, saklanmaz
class Cart {
  #items: Item[] = [];
  #discount = 0;

  setDiscount(d: number) {
    this.#discount = d;
  }
  addItem(i: Item) {
    this.#items.push(i);
  }
  get discountedTotal(): number {
    const raw = this.#items.reduce((s, i) => s + i.price, 0);
    return raw - this.#discount;
  }
}
```

Dikkat: bu örnekte "sonra" sürümü eski koddaki bir bug'ı düzeltiyor. Eski kodda
`addItem` sonrası `discountedTotal` eski değeri gösteriyordu; yenisinde doğru
değeri gösteriyor. Fowler'ın önerdiği mekanikte bu yüzden önce bir **assertion**
eklenir: eski saklanan değer ile hesaplanan değeri karşılaştır, testlerde fark
çıkıyor mu bak. Fark çıkıyorsa elinde bir bug var ve onu bilinçli düzeltiyorsun.

İstisna: hesaplama pahalıysa (büyük agregasyon, uzak çağrı) değeri saklamak meşru
bir optimizasyondur. O zaman cache invalidation sorumluluğu da seninle gelir.

### Change Reference to Value ve Change Value to Reference

Bir nesne **değer** (value) olarak ele alınıyorsa, kimliği yoktur: iki
`Money(100, 'TRY')` birbirinin aynısıdır ve değişmezdir. **Referans** olarak ele
alınıyorsa, kimliği vardır: aynı müşteri sistemde tek bir nesneyle temsil edilir
ve değişiklik herkes tarafından görülür.

- **Reference → Value:** İç nesne değişmez olmalıysa (adres, telefon, para).
  Değişmez nesneler paylaşılabilir, cache'lenebilir, eşzamanlı kullanımda güvenlidir.
  Değiştirmek yerine yenisini oluşturursun.
- **Value → Reference:** Aynı mantıksal varlığın kopyaları ayrı ayrı güncellenmeye
  başladıysa (aynı müşterinin üç kopyası, birinde adres değişti). Genelde bir
  repository/registry üzerinden tek nesneye bağlanır.

Değer nesnesinde eşitlik `===` ile değil, alanlarla kontrol edilir. Bu yüzden
`Money.equals` metodu ekledik.

### Replace Magic Literal

> **Düzeltme notu:** Eski sürüm bu refactoring'i *Replace Magic Number with
> Symbolic Constant* adıyla veriyordu. Bu 1. baskıdaki addır. 2. baskının basılı
> kataloğunda yer almaz; refactoring.com'daki web kataloğunda **Replace Magic
> Literal** adıyla bulunur.

```typescript
// Önce
if (amount * 0.2 > 1_000) flag();
setTimeout(cleanup, 86_400_000);
if (retries > 5) throw new Error('vazgeçildi');

// Sonra
const VAT_RATE = 0.2;
const REVIEW_THRESHOLD = 1_000; // risk ekibinin belirlediği sınır
const ONE_DAY_MS = 24 * 60 * 60 * 1_000;
const MAX_RETRIES = 5;

if (amount * VAT_RATE > REVIEW_THRESHOLD) flag();
setTimeout(cleanup, ONE_DAY_MS);
if (retries > MAX_RETRIES) throw new Error('vazgeçildi');
```

Her sayı sabite çevrilmez. `x * 2` veya `arr.length - 1` ifadelerindeki sayılar
gayet açıktır. Kural: değer bir **iş kuralı** veya **yapılandırma** taşıyorsa ve
okuyucu "bu sayı neden bu?" diye soracaksa isim ver.

---

## 11. 🔀 Koşullu Mantığı Sadeleştirmek

Koşullu mantık programın gücünün kaynağı, ama aynı zamanda karmaşıklığının da en
büyük kaynağı. Kitabın 10. bölümü:

| Refactoring | Ne yapar |
|---|---|
| Decompose Conditional | Koşulu ve dallarını adlandırılmış fonksiyonlara çıkarır |
| Consolidate Conditional Expression | Aynı sonuca giden koşulları birleştirir |
| Replace Nested Conditional with Guard Clauses | İç içe if'leri erken dönüşlerle düzleştirir |
| Replace Conditional with Polymorphism | Tür bazlı dallanmayı sınıflara dağıtır |
| Introduce Special Case | Tekrarlanan özel durum kontrolünü bir nesneye taşır |
| Introduce Assertion | Kodun varsaydığı koşulu açıkça yazar |
| Replace Control Flag with Break *(web kataloğu)* | Döngü kontrol bayrağını `break`/`return` ile değiştirir |

### Decompose Conditional

Karmaşık bir koşulun hem kendisini hem dallarını fonksiyonlara çıkarmak.
Extract Function'ın koşullara özel bir uygulamasıdır; ama koşullarda o kadar sık
gerekir ki ayrı bir isim almıştır.

```typescript
// Önce
let fee: number;
if (hour >= 22 || hour < 6 || isPublicHoliday(date)) {
  fee = baseFee * 1.5 + NIGHT_SURCHARGE;
} else {
  fee = baseFee;
}

// Sonra
const fee = isOffHours(date, hour)
  ? offHoursFee(baseFee)
  : baseFee;

function isOffHours(date: Date, hour: number): boolean {
  const isNight = hour >= 22 || hour < 6;
  return isNight || isPublicHoliday(date);
}

function offHoursFee(baseFee: number): number {
  return baseFee * 1.5 + NIGHT_SURCHARGE;
}
```

Ne kazandık? Koşulun **ne** kontrol ettiği (mesai dışı mı?) ile **nasıl** kontrol
ettiği (saat aralığı ve tatil günü) ayrıldı. Bir gün "cumartesi de mesai dışı
sayılsın" denirse değişecek yer bellidir.

### Consolidate Conditional Expression

Farklı koşullar aynı sonucu üretiyorsa, onları tek bir koşulda birleştirip
adlandırmak:

```typescript
// Önce
function refundAmount(o: Order): number {
  if (o.isDigital) return 0;
  if (daysSince(o.deliveredAt) > 14) return 0;
  if (o.isFinalSale) return 0;
  return o.total;
}

// Sonra
function refundAmount(o: Order): number {
  if (isNotRefundable(o)) return 0;
  return o.total;
}

function isNotRefundable(o: Order): boolean {
  return (
    o.isDigital ||
    daysSince(o.deliveredAt) > 14 ||
    o.isFinalSale
  );
}
```

Önkoşul: koşulların **yan etkisi olmamalı**. `||` kısa devre yaptığı için sıralama
korunur, ama koşullardan biri yan etki üretiyorsa (log yazıyor, sayaç artırıyor)
birleştirme davranışı değiştirebilir. Ayrıca bu koşullar gerçekten **tek bir
kavramı** ifade etmeli. Birbirinden bağımsız üç kontrolü birleştirmek, sadece
satır sayısını azaltır; bu durumda ayrı guard clause'lar daha açıklayıcıdır.

### Replace Nested Conditional with Guard Clauses

İki tür koşul vardır: ikisi de normal davranış olan dallar (`if/else`) ve biri
normal, diğeri istisnai olan dallar. İstisnai durumlar için **guard clause** (erken
dönüş) kullanmak, okuyucuya "bu nadir bir durum, hallettim, ana akış aşağıda" der.

```typescript
// Önce: "arrow code", ana akış en derinde
function payout(e: Employee): Payout {
  let result: Payout;
  if (e.isTerminated) {
    result = { amount: 0, reason: 'terminated' };
  } else {
    if (e.isOnUnpaidLeave) {
      result = { amount: 0, reason: 'unpaid-leave' };
    } else {
      result = regularPayout(e);
    }
  }
  return result;
}

// Sonra
function payout(e: Employee): Payout {
  if (e.isTerminated) return { amount: 0, reason: 'terminated' };
  if (e.isOnUnpaidLeave) return { amount: 0, reason: 'unpaid-leave' };
  return regularPayout(e);
}
```

"Tek giriş, tek çıkış" (single exit point) kuralını öğrenmiş olanlar erken
dönüşe karşı çıkabilir. Fowler'ın görüşü net: o kural, açıklığa hizmet etmediği
yerde uygulanmamalı: tek çıkış kodu daha açık yapıyorsa kullan, yapmıyorsa
kullanma. (Kuralın kökeni, kaynakların elle serbest bırakıldığı eski dillere
dayanır; `try/finally` olan dillerde gerekçesi zayıflar.)

Koşulu **tersine çevirmek** de bu refactoring'in parçasıdır:

```typescript
// Önce
if (capital > 0 && rate > 0 && duration > 0) {
  return (income / duration) * ADJUSTMENT;
}
return 0;

// Sonra
if (capital <= 0 || rate <= 0 || duration <= 0) return 0;
return (income / duration) * ADJUSTMENT;
```

Burada da [Introduce Parameter Object](#introduce-parameter-object) örneğindeki
`NaN` tuzağı var: `capital = NaN` için eski kod `0` döner (`NaN > 0` false), yeni
kod koşulu geçer ve hesaplama yapar (`NaN <= 0` de false). Sayısal girdiler
doğrulanmamışsa `!(x > 0)` ifadesi `x <= 0` ile eşdeğer değildir. Güvenli tersine
çevirme: `if (!(capital > 0 && rate > 0 && duration > 0)) return 0;`

### Replace Conditional with Polymorphism

Tür bazlı dallanma birden fazla yerde tekrar ediyorsa, her türü bir sınıfa
dönüştürüp davranışı sınıflara dağıtmak.

```typescript
// Önce: alan ve çevre ayrı switch'lerde
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'rect'; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'rect': return s.w * s.h;
  }
}
function perimeter(s: Shape): number {
  switch (s.kind) {
    case 'circle': return 2 * Math.PI * s.r;
    case 'rect': return 2 * (s.w + s.h);
  }
}
```

```typescript
// Sonra
interface Shape {
  area(): number;
  perimeter(): number;
}

class Circle implements Shape {
  constructor(readonly r: number) {}
  area() { return Math.PI * this.r ** 2; }
  perimeter() { return 2 * Math.PI * this.r; }
}

class Rect implements Shape {
  constructor(readonly w: number, readonly h: number) {}
  area() { return this.w * this.h; }
  perimeter() { return 2 * (this.w + this.h); }
}

// Veri dışarıdan düz nesne olarak geliyorsa (JSON, DB),
// sınıfa çeviren tek yer burası: Replace Constructor
// with Factory Function.
function toShape(raw: RawShape): Shape {
  switch (raw.kind) {
    case 'circle': return new Circle(raw.r);
    case 'rect': return new Rect(raw.w, raw.h);
  }
}
```

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +area() number
        +perimeter() number
    }
    class Circle {
        +r: number
        +area() number
        +perimeter() number
    }
    class Rect {
        +w: number
        +h: number
        +area() number
        +perimeter() number
    }
    Shape <|.. Circle
    Shape <|.. Rect
    note for Shape "Yeni şekil = yeni sınıf + factory'de bir satır"
```

Dikkat: switch tamamen kaybolmadı. Factory'de **bir** switch kaldı. Hedef switch'i
yok etmek değil, **tekrarını** yok etmektir. Yeni bir şekil eklediğinde değişecek
yerler: yeni sınıf ve factory'deki bir satır.

Polimorfizmin ikinci bir kullanımı daha var: temel bir davranış ve onun
**varyasyonları**. Örneğin standart bir fiyatlama ve bazı müşteri tipleri için
küçük farklılıklar. Fowler burada temel sınıf + alt sınıfta sadece farklılaşan
metodu ezmeyi gösterir; açılış örneğimizdeki `StandardPricing` / `BookPricing`
bu kullanımdır.

**Ne zaman yapmamalı:** Tek bir switch varsa ve türler nadiren değişiyorsa, switch
daha basit ve daha okunaklıdır. TypeScript'te discriminated union + exhaustiveness
check, polimorfizmin "eksik vakayı unutma" garantisini derleme zamanında verir
([Repeated Switches](#smell-12-repeated-switches-tekrarlanan-switchler)).

### Introduce Special Case

İlk baskıdaki adıyla *Introduce Null Object*. Bir özel durum (bilinmeyen müşteri,
eksik konfigürasyon) için aynı kontrol kod tabanının birçok yerinde tekrarlanıyorsa,
o durumu temsil eden bir nesne oluşturup kontrolleri ona taşımak.

```typescript
// Önce: her kullanımda aynı kontrol
const name = site.customer === null ? 'Misafir' : site.customer.name;
const plan = site.customer === null ? 'basic' : site.customer.plan;
const tier = site.customer === null ? 0 : site.customer.loyaltyTier;
```

```typescript
// Sonra
interface Customer {
  readonly isUnknown: boolean;
  readonly name: string;
  readonly plan: Plan;
  readonly loyaltyTier: number;
}

const UNKNOWN_CUSTOMER: Customer = Object.freeze({
  isUnknown: true,
  name: 'Misafir',
  plan: 'basic',
  loyaltyTier: 0,
});

// Special case nesnesine dönüşüm tek yerde, sınırda yapılır
function customerOf(site: Site): Customer {
  return site.customer ?? UNKNOWN_CUSTOMER;
}

const c = customerOf(site);
const name = c.name;
```

Dikkat edilmesi gerekenler:

- `site.customer === null` ile `??` aynı değil: `??` hem `null` hem `undefined`
  için devreye girer. Eski kod `undefined` customer'da `site.customer.name`
  okumaya çalışıp `TypeError` fırlatırdı; yeni kod `'Misafir'` döner. Muhtemelen
  daha iyi, ama davranış değişikliği.
- Special case nesnesi değişmez olmalı (`Object.freeze`). Paylaşılan tek bir
  nesneyi biri değiştirirse herkes etkilenir.
- Bazı kodlar hâlâ "bilinmeyen mi?" diye sormak isteyebilir (örneğin giriş
  yapma butonunu göstermek için). `isUnknown` alanı bunun içindir.
- `null`'ı tamamen ortadan kaldırma. TypeScript'in `strictNullChecks` özelliği
  `null` kontrollerini derleyiciye zorunlu kılar ve çoğu durumda yeterli
  güvenliği sağlar. Special Case, *aynı varsayılan davranış birçok yerde
  tekrarlandığında* değerlidir.

### Introduce Assertion

Kodun sadece belirli bir koşul doğruyken çalışacağı varsayımı varsa (indirim oranı
0 ile 1 arası olmalı), bunu yorum yerine assertion ile açıkça yazmak.

```typescript
import assert from 'node:assert/strict';

function applyDiscount(price: number, rate: number): number {
  // Programcı hatasını yakalar; kullanıcı girdisi doğrulaması
  // değildir. Girdi doğrulaması sınırda (controller) yapılır.
  assert.ok(rate >= 0 && rate <= 1, `rate 0..1 olmalı: ${rate}`);
  return price * (1 - rate);
}
```

Fowler'ın vurgusu: assertion'lar programın doğru çalışması için **gerekli
olmamalı**. Hepsini silsen, doğru çalışan bir programın davranışı değişmemeli.
Assertion "bu asla olmamalı, olursa programcı hatası var" demektir. Dış dünyadan
gelen verinin doğrulaması ise assertion değil, normal hata yönetimidir (kullanıcıya
anlamlı bir hata döndürmek).

> **Düzeltme notu:** Eski sürüm `console.assert` kullanıyordu. Node.js'te
> `console.assert` başarısız olduğunda sadece stderr'e mesaj yazar, **hata
> fırlatmaz ve akış devam eder**. Varsayım ihlalinde durmak istiyorsan `node:assert`
> modülünü kullanmalısın.

Bir de **gereksiz** assertion tehlikesi var: her şeyi assert etmek kodu kalabalık
yapar. Sadece "bu doğru olmalı" dediğin ve yanlış olursa sessiz bozulmaya yol
açacak koşulları assert et.

---

## 12. 🔌 API Refactoring'leri

Modüller ve fonksiyonlar yazılımın yapı taşları, API'ler ise onları birleştiren
harç. Kitabın 11. bölümü:

| Refactoring | Ne yapar |
|---|---|
| Separate Query from Modifier | Değer döndüren ve yan etki yapan fonksiyonu ikiye böler |
| Parameterize Function | Sadece bir değerde farklılaşan fonksiyonları birleştirir |
| Remove Flag Argument | Davranışı seçen boolean parametreyi ayrı fonksiyonlara böler |
| Preserve Whole Object | Bir nesneden çekilen değerler yerine nesnenin kendisini geçer |
| Replace Parameter with Query | Fonksiyonun kendisi bulabileceği değeri parametre olmaktan çıkarır |
| Replace Query with Parameter | Fonksiyonun içindeki bağımlılığı parametreye çevirir |
| Remove Setting Method | Değişmemesi gereken alanın setter'ını kaldırır |
| Replace Constructor with Factory Function | `new` yerine isimli factory fonksiyonu |
| Replace Function with Command | Fonksiyonu komut nesnesine çevirir |
| Replace Command with Function | Basit komut nesnesini fonksiyona geri çevirir |
| Return Modified Value *(web)* | Veriyi yerinde değiştirmek yerine yeni değeri döndürür |
| Replace Error Code with Exception *(web)* | Hata kodu döndürmek yerine exception fırlatır |
| Replace Exception with Precheck *(web)* | Beklenen durum için exception yerine önceden kontrol |

### Separate Query from Modifier

Değer döndüren bir fonksiyonun gözlemlenebilir yan etkisi olmamalı. Bertrand
Meyer'in *Command-Query Separation* ilkesi: bir fonksiyon ya soru sorar (query)
ya da bir şey yapar (command), ikisini birden değil.

```typescript
// Önce: "toplamı ver" diyen fonksiyon alarm da gönderiyor
function totalSpend(orders: readonly Order[]): number {
  const total = orders.reduce((s, o) => s + o.amount, 0);
  if (total > 1_000_000) sendAlert('yüksek harcama');
  return total;
}

// Sonra
function totalSpend(orders: readonly Order[]): number {
  return orders.reduce((s, o) => s + o.amount, 0);
}

function alertOnHighSpend(orders: readonly Order[]): void {
  if (totalSpend(orders) > 1_000_000) sendAlert('yüksek harcama');
}
```

Neden önemli: yan etkisiz bir sorguyu istediğin kadar çağırabilir, test edebilir,
cache'leyebilir, sırasını değiştirebilirsin. Eski `totalSpend`'i bir raporlama
ekranında çağıran bir geliştirici, her sayfa yüklemesinde alarm gönderdiğini
fark etmeyebilir.

Mekanik: önce yeni sorgu fonksiyonunu ekle, sonra eski fonksiyonun **çağıranlarını**
tek tek "önce sorgu, sonra komut" çağıracak şekilde değiştir. Davranışın birebir
korunduğunu doğrulamak için şuna bak: eski kodda alarm her `totalSpend` çağrısında
gidiyordu. Yeni kodda sadece `alertOnHighSpend` çağrılan yerlerde gidiyor. Hangi
çağıranların alarmı gerçekten istediğine karar vermek bir tasarım kararı.

İstisna: önbelleğe yazmak gibi **gözlemlenebilir olmayan** yan etkiler (cache'i
doldurmak) sorgularda kabul edilebilir.

### Parameterize Function

```typescript
// Önce
const tenPercentRaise = (p: Person) => p.salary * 1.1;
const fivePercentRaise = (p: Person) => p.salary * 1.05;

// Sonra
const raise = (p: Person, factor: number) => p.salary * (1 + factor);
```

Kayan nokta notu: bu örnekte `1 + 0.1` ve `1 + 0.05`, JavaScript'te `1.1` ve
`1.05` sabitleriyle aynı double değerini üretir; davranış korunur. Ama bu genel bir
garanti değildir (`0.1 + 0.2 !== 0.3`). Sabit bir çarpanı hesaplanan bir ifadeye
çevirdiğinde sonucu testle doğrula. Para hesabında tam sayı (kuruş) kullanmak bu
belirsizliği baştan ortadan kaldırır.

### Remove Flag Argument

Boolean bir parametre, fonksiyonun hangi davranışı göstereceğini seçiyorsa,
çağrı yerinde ne yaptığı anlaşılmaz:

```typescript
// Önce
scheduleDelivery(order, true); // true ne?
scheduleDelivery(order, false);

function scheduleDelivery(order: Order, isExpress: boolean): Date {
  const days = isExpress ? 1 : 3;
  return addBusinessDays(order.placedAt, days);
}

// Sonra
function scheduleExpressDelivery(order: Order): Date {
  return addBusinessDays(order.placedAt, 1);
}

function scheduleStandardDelivery(order: Order): Date {
  return addBusinessDays(order.placedAt, 3);
}
```

Kitaptaki ayrım: argüman bir **literal** olarak geçiliyorsa (`true`, `false`)
flag argument'tir ve kaldırılmalıdır. Argüman bir **veri** olarak akıyorsa
(`scheduleDelivery(order, customer.prefersExpress)`) sorun daha azdır; çağıran
zaten veriye göre karar vermiyor. Ayrıca bayrak birden fazlaysa (`f(a, true,
false, true)`) fonksiyon muhtemelen çok fazla iş yapıyor.

TypeScript'te ara bir çözüm, isimli seçenek nesnesidir:
`scheduleDelivery(order, { speed: 'express' })`. Çağrı yerinde okunur, ama
fonksiyonun içindeki dallanma kalır.

### Preserve Whole Object ve Replace Parameter with Query

```typescript
// Önce: çağıran nesneyi parçalarına ayırıp geçiyor
const { low, high } = room.temperatureRange;
if (!plan.withinRange(low, high)) alert();

// Sonra: Preserve Whole Object
if (!plan.withinRange(room.temperatureRange)) alert();
```

Avantajı: fonksiyon nesneden ileride başka bir alan isterse imza değişmez.
Dezavantajı: fonksiyon artık tüm nesneye bağımlı. Fonksiyon farklı bir modülde
ve sadece iki sayıya ihtiyacı varsa, nesneyi geçmek gereksiz bağımlılık yaratır.

Replace Parameter with Query ise, fonksiyonun kendisi kolayca bulabileceği bir
değeri parametre olarak almasını engeller:

```typescript
// Önce: çağıran, fonksiyonun zaten erişebildiği değeri hesaplayıp geçiyor
const fee = shippingFee(order, order.customer.tier);

function shippingFee(order: Order, tier: Tier): number {
  return tier === 'gold' ? 0 : baseFee(order);
}

// Sonra
const fee = shippingFee(order);

function shippingFee(order: Order): number {
  return order.customer.tier === 'gold' ? 0 : baseFee(order);
}
```

> **Düzeltme notu:** Eski sürümdeki örnekte `finalPrice(basePrice, discountLevel)`
> imzası `finalPrice(basePrice, customer)` olarak değiştiriliyordu. Bu, bir
> parametreyi kaldırmak değil, başka bir parametreyle değiştirmektir (Preserve
> Whole Object'e daha yakın). Replace Parameter with Query'de parametre sayısı
> azalır, fonksiyon değeri zaten erişebildiği bir kaynaktan kendisi bulur.

### Replace Query with Parameter

Tersi. Fonksiyonun içindeki bir bağımlılık (global config, `Date.now()`, bir
singleton) fonksiyonu test edilemez ve **referentially transparent** olmaktan
çıkarıyorsa, o değeri parametreye taşı. Seam örneğimizdeki `isExpiredAt(token,
now)` bunun uygulamasıdır.

İkisi arasındaki tercih bir sorumluluk sorusudur: değeri bulma sorumluluğu
çağıranda mı olmalı, fonksiyonda mı? Saf fonksiyonlar (aynı girdiye aynı çıktı)
test etmesi ve akıl yürütmesi en kolay olanlardır; bu yüzden zamana, rastgeleliğe
ve dış duruma bağımlılıkları parametreye taşımak çoğu zaman iyi bir yatırımdır.

### Remove Setting Method

Bir alan nesne oluşturulduktan sonra değişmemeliyse setter'ını kaldır,
değeri constructor'da al. TypeScript'te `readonly` bunu derleme zamanında
garanti eder:

```typescript
class Account {
  readonly id: string;
  constructor(id: string) {
    this.id = id;
  }
}
```

### Replace Constructor with Factory Function

Constructor'ların sınırlamaları var: her zaman o sınıfın yeni bir örneğini döndürür
(alt sınıf veya cache'lenmiş örnek döndüremez), adı sınıf adıyla sınırlıdır ve
`new` ile çağrılmak zorundadır. Factory fonksiyonu bunları çözer:

```typescript
function createEngineer(name: string): Employee {
  return new Employee(name, 'engineer');
}

// Tür koduna göre alt sınıf seçmek için de kullanılır
function createEmployee(name: string, type: EmployeeType): Employee {
  switch (type) {
    case 'engineer': return new Engineer(name);
    case 'manager': return new Manager(name);
  }
}
```

### Replace Function with Command ve tersi

Bir fonksiyonu, kendi nesnesine sahip bir komuta (`execute()` metodu olan sınıf)
çevirmek. Faydası: karmaşık bir fonksiyonu parçalara ayırırken yerel değişkenler
alan olur ve Extract Function parametre geçmeden yapılabilir. Komut ayrıca undo,
kuyruğa alma veya yeniden deneme gibi yetenekler kazanabilir.

Fowler'ın uyarısı: bu esneklik karmaşıklık pahasına gelir. Vakaların büyük
çoğunluğunda fonksiyon yeterlidir. Komut gereksiz kaldığında Replace Command with
Function ile geri dönülür. JavaScript/TypeScript'te closure'lar, komut nesnesinin
birçok faydasını sınıf yazmadan sağlar.

### Replace Error Code with Exception ve Replace Exception with Precheck

Web kataloğundaki bu ikili, hata yönetiminin iki yüzünü gösterir:

- **Error Code → Exception:** `return -1` gibi sihirli hata kodları kontrol
  edilmeden kolayca yutulur. Gerçekten istisnai bir durumsa exception fırlat.
- **Exception → Precheck:** Beklenen, sık yaşanan bir durumu (dosya yok, kullanıcı
  bulunamadı) exception ile yönetmek, akış kontrolü için exception kullanmaktır.
  Çağıran önceden kontrol edebiliyorsa bunu yap.

TypeScript dünyasında üçüncü bir yol yaygın: `Result` tipi
(`{ ok: true, value } | { ok: false, error }`). Hata dönüş tipine girdiği için
derleyici çağıranı onu ele almaya zorlar. Hangisinin seçileceği projenin
tutarlılığına bağlı; önemli olan bir kod tabanında tek bir standart olması.

---

## 13. 🧬 Kalıtımla Çalışmak

Kalıtım güçlü ama kolay yanlış kullanılan bir mekanizma. Kitabın 12. bölümü:

| Refactoring | Ne yapar |
|---|---|
| Pull Up Method / Pull Up Field | Alt sınıflardaki ortak üyeyi üst sınıfa çeker |
| Pull Up Constructor Body | Alt sınıf constructor'larındaki ortak kodu üst sınıfa taşır |
| Push Down Method / Push Down Field | Sadece bazı alt sınıflarda anlamlı üyeyi aşağı iter |
| Replace Type Code with Subclasses | Tür alanını alt sınıflara çevirir |
| Remove Subclass | İşe yaramayan alt sınıfı alana geri çevirir |
| Extract Superclass | Benzer iki sınıfın ortak kısmını üst sınıfa çıkarır |
| Collapse Hierarchy | Farkı kalmayan üst ve alt sınıfı birleştirir |
| Replace Subclass with Delegate | Alt sınıf kalıtımını delegasyonla değiştirir |
| Replace Superclass with Delegate | Üst sınıf kalıtımını delegasyonla değiştirir |

### Pull Up Method ve Push Down Method

```typescript
// Önce: aynı metot iki alt sınıfta
class Employee {
  constructor(readonly monthlyCost: number) {}
}
class Engineer extends Employee {
  annualCost() { return this.monthlyCost * 12; }
}
class Salesperson extends Employee {
  annualCost() { return this.monthlyCost * 12; }
}

// Sonra: Pull Up Method
class Employee {
  constructor(readonly monthlyCost: number) {}
  annualCost() { return this.monthlyCost * 12; }
}
class Engineer extends Employee {}
class Salesperson extends Employee {}
```

> **Düzeltme notu:** Eski sürümdeki örnekte üst sınıf `this.#name` kullanıyor ama
> `#name` alanını tanımlamıyordu (sözdizimi hatası). Ayrıca alt sınıflar
> `this.monthlySalary` kullanıyordu, ama bu alan hiçbir yerde tanımlı değildi.
> Pull Up Method'un önkoşulu, çekilen metodun kullandığı her şeyin üst sınıfta
> da erişilebilir olmasıdır; gerekirse önce Pull Up Field uygulanır.

İki metot birebir aynı değil, benzerse: önce farklılıkları çıkar (Parameterize
Function, Extract Function), aynı hâle getir, sonra çek. Farklılık bir adımda ise,
*Template Method* kalıbı ortaya çıkar: ortak akış üst sınıfta, değişen adım alt
sınıfta.

Push Down Method tersidir: üst sınıftaki bir metot sadece bir alt sınıf için
anlamlıysa (örneğin `Employee.quota()` sadece satışçılar için), o alt sınıfa
indirilir. Ancak çağıranlar o nesnenin hangi alt sınıf olduğunu bilmeden metodu
çağırıyorsa, indiremezsin; o zaman Replace Conditional with Polymorphism
düşünülür.

### Replace Type Code with Subclasses ve Remove Subclass

Bir nesnenin davranışı bir tür alanına (`type: 'engineer' | 'manager'`) göre
değişiyorsa, alt sınıflar bu dallanmayı polimorfizmle değiştirmenin yolunu açar.
Remove Subclass ise tersidir: alt sınıflar arasındaki farklar azaldıysa ve alt
sınıfların varlığı anlaşılırlığa bir şey katmıyorsa, alt sınıfları kaldırıp tür
alanına geri dönülür.

Kalıtımın ciddi bir sınırlaması var: bir nesne **tek bir** eksende alt sınıflara
ayrılabilir. Çalışanları hem "tam zamanlı / yarı zamanlı" hem "mühendis /
yönetici" olarak ayırmak istiyorsan kalıtım yetmez. Bu durumda delegasyon gerekir.

### Extract Superclass ve Collapse Hierarchy

İki sınıf benzer şeyler yapıyorsa ortak kısmı üst sınıfa çıkar. Alternatifi
Extract Class'tır (kalıtım yerine kompozisyon). Fowler bu ikisi arasında genelde
önce Extract Superclass'ı dener, çünkü sonradan Replace Superclass with Delegate
ile kompozisyona geçmek kolaydır. Collapse Hierarchy ise üst ve alt sınıf arasında
anlamlı bir fark kalmadığında ikisini birleştirir.

### Replace Subclass with Delegate

Kalıtımın iki sorunu var: sadece tek eksende ayrım yapılabilir ve üst sınıf ile
alt sınıf arasında çok sıkı bir bağ oluşur (üst sınıftaki değişiklik alt sınıfları
kırabilir). Gang of Four'un ünlü ilkesi: "favor object composition over class
inheritance". Fowler bu ilkeyi benimser ama şunu ekler: kalıtım çoğu durumda
gayet iyi çalışır; sorun yaşamaya başladığında delegasyona geçmek kolaydır.

```typescript
// Önce: rezervasyon, premium olmak için alt sınıf kullanıyor
class Booking {
  constructor(
    readonly show: Show,
    readonly date: Date,
  ) {}
  basePrice(): number {
    return this.show.price;
  }
}
class PremiumBooking extends Booking {
  constructor(
    show: Show,
    date: Date,
    readonly extras: Extras,
  ) {
    super(show, date);
  }
  override basePrice(): number {
    return Math.round(super.basePrice() + this.extras.premiumFee);
  }
}
```

```typescript
// Sonra: premium bir davranış eklentisi, sonradan eklenip
// çıkarılabilir (kalıtımda nesnenin sınıfı değiştirilemez)
class PremiumDelegate {
  constructor(readonly extras: Extras) {}
  extendBasePrice(base: number): number {
    return Math.round(base + this.extras.premiumFee);
  }
}

class Booking {
  #premium: PremiumDelegate | null = null;

  constructor(
    readonly show: Show,
    readonly date: Date,
  ) {}

  upgradeToPremium(extras: Extras): void {
    this.#premium = new PremiumDelegate(extras);
  }

  basePrice(): number {
    const base = this.show.price;
    return this.#premium ? this.#premium.extendBasePrice(base) : base;
  }
}
```

Delegasyonun kazandırdığı: bir rezervasyon sonradan premium'a yükseltilebilir
(kalıtımda nesnenin sınıfını değiştiremezsin) ve başka bir eksende (örneğin grup
rezervasyonu) ayrı bir delege eklenebilir.

### Replace Superclass with Delegate

> **Düzeltme notu:** Eski sürüm bu refactoring'i *Replace Inheritance with
> Delegation* adıyla veriyordu; o 1. baskıdaki addır. 2. baskıda karşılığı
> **Replace Superclass with Delegate**'tir.

Klasik örnek: bir `Stack` sınıfının bir liste sınıfından kalıtım alması. Stack'in
sadece `push`, `pop`, `peek` sunması gerekirken, kalıtım yüzünden listenin tüm
metotları (`get(3)`, `insertAt`) dışarı açılır ve LIFO garantisi bozulur.
Üst sınıfın arayüzünün tamamı alt sınıfta anlamlı değilse, kalıtım yanlış araçtır.

```typescript
// Önce
class Stack<T> extends Array<T> {
  peek(): T | undefined {
    return this[this.length - 1];
  }
}
const s = new Stack<number>();
s.push(1, 2, 3);
s.splice(0, 1); // Array'in her metodu açık, LIFO bozuldu

// Sonra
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

```mermaid
classDiagram
    direction LR
    class ArrayT {
        +push()
        +pop()
        +splice()
        +sort()
        +diğerMetotlar()
    }
    class StackEski {
        +peek()
    }
    ArrayT <|-- StackEski : is-a, tüm metotlar açık
    class StackYeni {
        -items: T[]
        +push()
        +pop()
        +peek()
        +size
    }
    StackYeni *-- ArrayT : has-a, sadece gerekenler
```

Bu dönüşüm davranışı korur mu? Stack'in **kendi** arayüzü (`push`, `pop`, `peek`)
açısından evet. Ama eski Stack bir `Array` olduğu için `s.length`,
`Array.isArray(s)`, `for...of` veya `JSON.stringify(s)` gibi kullanımlar da
çalışıyordu. Bunları kullanan bir çağıran varsa, refactoring bir API daraltmasıdır
ve o çağıranlar önce güncellenmelidir. Kalıtımı kaldırmadan önce, üst sınıfın
hangi üyelerinin dışarıdan kullanıldığını bul (TypeScript'te `private` yapıp
derleme hatalarına bakmak hızlı bir yöntemdir).

---

## 14. 🌳 Büyük Refactoring'ler: Mimari Ölçek

Katalogdaki refactoring'ler fonksiyon ve sınıf ölçeğindedir. Ama aynı ilkeler
(küçük adımlar, her an çalışan sistem, geri alınabilirlik) mimari değişikliklere de
uygulanır. Bu bölümdeki teknikler kitabın kataloğunda değil; Fowler ve
Thoughtworks'teki meslektaşlarının martinfowler.com'da yazdığı kalıplardır.

### Strangler Fig: Kademeli Değiştirme

Fowler bu kalıbı 2004'te Avustralya yağmur ormanlarındaki boğucu incir ağaçlarından
esinlenerek adlandırdı: incir, bir ağacın tepesinde filizlenir, köklerini aşağı
salar, zamanla ev sahibi ağacı tamamen sarar ve onun yerini alır. Yazılımda
karşılığı: eski sistemin önüne bir yönlendirme katmanı koy, işlevleri tek tek yeni
sisteme taşı, eski sistem küçülerek yok olsun.

```mermaid
flowchart LR
    C["İstemciler"] --> F["Facade / Proxy / API Gateway"]
    F -->|"/orders (taşındı)"| N["Yeni servis"]
    F -->|"/payments (taşındı)"| N
    F -->|"/reports, /users (henüz değil)"| L["Eski monolit"]
    N -.->|"geçiş döneminde eski veriyi okur"| L
```

Adımlar:

1. **Araya gir:** İstemcilerle eski sistem arasına bir yönlendirme katmanı koy.
   Başlangıçta tüm trafiği eski sisteme iletir; davranış değişmez.
2. **Bir dilim seç:** Değeri yüksek ve sınırları belirgin bir işlev seç
   (genelde en çok değişen veya en çok sorun çıkaran).
3. **Yeni sistemde yaz ve trafiği kaydır:** Önce gölge trafikle (yanıtları
   karşılaştır, kullanıcıya eskisini dön), sonra yüzde olarak artan gerçek trafikle.
4. **Eski kodu sil:** Taşınan işlevin eski sistemdeki kodunu kaldır. Bu adım
   atlanırsa iki sistem sonsuza dek yaşar.
5. **Tekrarla.**

Neden "big bang rewrite"tan daha iyi? Değer erken teslim edilir, her adım geri
alınabilir ve öğrenilenler bir sonraki dilime aktarılır. En zor kısım genelde kod
değil, **veridir**: iki sistem geçiş döneminde aynı veriye erişir. Bu yüzden
strangler fig çoğu zaman aşağıdaki parallel change ile birlikte kullanılır.

### Branch by Abstraction

Terim Paul Hammant'a aittir (2007); Fowler 2014'te yazdığı bliki yazısıyla
yaygınlaştırdı. Amaç: büyük bir iç bileşeni (ORM, mesajlaşma kütüphanesi, bildirim
altyapısı) uzun ömürlü bir feature branch açmadan, trunk üzerinde kademeli
değiştirmek.

```mermaid
flowchart TD
    S1["1. Soyutlama katmanı ekle, eski implementasyon arkasında"] --> S2["2. Çağıranları tek tek soyutlamaya geçir"]
    S2 --> S3["3. Yeni implementasyonu yaz, aynı arayüzle"]
    S3 --> S4["4. Flag ile yüzde yüzde yeniye geçir, metrikleri izle"]
    S4 --> S5["5. Eski implementasyonu ve flag'i sil"]
    S5 --> S6["6. Gerekmiyorsa soyutlamayı da kaldır"]
```

```typescript
// 1. Soyutlama: çağıranlar artık somut sınıfı bilmiyor
export interface NotificationSender {
  send(userId: string, message: string): Promise<void>;
}

// 2. Eski implementasyon arkada
class LegacyEmailSender implements NotificationSender {
  constructor(private readonly client: LegacyMailClient) {}
  async send(userId: string, message: string): Promise<void> {
    await this.client.fire(userId, message);
  }
}

// 3. Yeni implementasyon aynı arayüzle
class PushSender implements NotificationSender {
  constructor(private readonly push: PushClient) {}
  async send(userId: string, message: string): Promise<void> {
    await this.push.notify({ userId, body: message });
  }
}

// 4. Geçiş: seçim tek bir yerde, kullanıcı bazlı ve geri alınabilir
function senderFor(userId: string, deps: Deps): NotificationSender {
  return deps.flags.isEnabled('push-notifications', userId)
    ? deps.pushSender
    : deps.legacySender;
}
```

Dikkat edilmesi gerekenler:

- Flag'ler kalıcı değildir. Her flag'in bir sahibi ve silinme tarihi olmalı.
  Unutulmuş flag'ler, kodda kimsenin test etmediği ölü dallar bırakır.
- Flag sisteminin kendisi çökerse ne olacak? Varsayılan değer genelde
  **eski, kanıtlanmış** davranış olmalı.
- Adım 5'teki silme işlemi, sürecin en çok atlanan adımıdır.

### Parallel Change (Expand / Contract)

Danilo Sato'nun 2014'te martinfowler.com'da tanımladığı bu kalıp, geriye uyumsuz
bir arayüz değişikliğini üç faza böler: **expand** (yeniyi ekle, eskiyi koru),
**migrate** (kullanıcıları taşı), **contract** (eskiyi kaldır). Change Function
Declaration'ın migration mekaniğinin sistem ölçeğindeki karşılığıdır.

En tipik kullanımı veritabanı kolonunu yeniden adlandırmaktır. Birden fazla servis
instance'ı aynı anda farklı versiyonlarda çalışırken (rolling deploy) kolonu tek
adımda yeniden adlandırırsan, eski kodu çalıştıran instance'lar hemen kırılır.

```mermaid
sequenceDiagram
    participant App as Uygulama
    participant DB as Veritabanı
    Note over App,DB: EXPAND
    App->>DB: Yeni kolon ekle: full_name (nullable)
    App->>DB: Deploy 1: iki kolona birden yaz, eskiden oku
    App->>DB: Backfill: eski kayıtları batch'lerle full_name'e kopyala
    Note over App,DB: MIGRATE
    App->>DB: Deploy 2: full_name'den oku, hâlâ iki kolona yaz
    App->>App: Metrik ve hataları izle, sorun olursa Deploy 1'e dön
    Note over App,DB: CONTRACT
    App->>DB: Deploy 3: sadece full_name'e yaz
    App->>DB: Eski kolonu kaldır (ayrı migration)
```

Her deploy tek başına geri alınabilir. Backfill büyük tablolarda batch'ler hâlinde
yapılmalı (tek bir `UPDATE` milyonlarca satırı kilitleyebilir). Aynı kalıp JSON
API'lerde (yeni alan ekle, istemcileri taşı, eski alanı kaldır), Kafka mesaj
şemalarında ve gRPC sözleşmelerinde de geçerlidir. Pramod Sadalage ve Scott
Ambler'ın *Refactoring Databases* (2006) kitabı veritabanı tarafındaki bu
dönüşümlerin bir kataloğudur.

---

## 15. 🚧 Refactoring'in Zorlukları ve Maliyeti

Kitabın 2. bölümü refactoring'in sorunlarını da açıkça tartışır. Bir tekniği iyi
kullanmak için sınırlarını bilmek gerekir.

### Yeni özellikleri yavaşlatır mı?

Kısa vadede evet, bir miktar. Fowler'ın cevabı ekonomik: refactoring'in tek amacı
daha hızlı geliştirmektir. Bir refactoring yeni özelliği hızlandırmıyorsa, onu
yapma. Bunun tersi de doğru: bir özelliği eklemenin en hızlı yolu önce refactor
etmekse, refactoring'i atlamak yavaşlamak demektir. Burada dikkat edilmesi gereken
tuzak, refactoring'i "temiz kod" veya "iyi mühendislik pratiği" gibi ahlaki
gerekçelerle savunmaktır. Bu, onu iş tarafına satmayı zorlaştırır. Doğru gerekçe
her zaman hız ve maliyettir.

### Kod sahipliği ve yayınlanmış arayüzler

Bir fonksiyonu yeniden adlandırmak, tüm çağıranlarını değiştirebiliyorsan kolaydır.
Çağıranlar başka bir ekibin kodunda veya dış müşterilerin uygulamalarında ise
(*published interface*) değiştiremezsin. Çözüm: eski arayüzü yenisine delege eden
bir ince katman olarak tut, `@deprecated` işaretle, kullanım metriklerini izle ve
kullanıcılar taşındığında kaldır. Fowler sıkı kod sahipliğini (her modülün sadece
sahibi tarafından değiştirilebilmesi) refactoring'in önünde bir engel olarak görür
ve ekip içinde ortak sahipliği önerir.

### Branch'ler

Uzun ömürlü feature branch'ler refactoring'le kötü anlaşır. Sen bir fonksiyonu
yeniden adlandırırken başka biri kendi branch'inde o fonksiyonu yeni yerlerden
çağırıyorsa, merge zamanında çakışma kaçınılmazdır. Refactoring ne kadar çok
dosyaya dokunursa, çakışma riski o kadar artar. Bu yüzden Fowler, ekip üyelerinin
günde en az bir kez ana hatta entegre ettiği **Continuous Integration** (trunk-based
development) pratiğini önerir. Tamamlanmamış özellikler feature flag arkasında
gizlenir.

### Testler

Kendini test eden kod olmadan refactoring risklidir
([Bölüm 5](#5--testler-refactoringin-güvenlik-ağı)). Test yoksa iki seçenek:
sadece otomatik (IDE) refactoring'leri kullanmak veya önce test yazmak.

### Legacy kod

Michael Feathers'ın legacy kod tanımı: testi olmayan kod. Legacy sistemlerde
refactoring zordur çünkü test yazmak için refactoring, refactoring için test
gerekir. Önerilen yol: sistemin tamamını değil, **değiştirmen gereken bölgeyi**
test altına al. Her dokunuşta biraz daha fazlasını. Kod tabanının en çok değişen
yerleri zamanla en iyi test edilen yerler olur.

### Veritabanları

Veritabanı şeması kod gibi kolay geri alınamaz ve veri kaybı geri döndürülemez.
Bu yüzden şema değişiklikleri versiyonlanmış migration'larla yapılır ve geriye
uyumsuz değişiklikler [Parallel Change](#parallel-change-expand--contract) ile
birden çok deploy'a yayılır.

---

## 16. ⚡ Refactoring ve Performans

En yaygın endişe: "Refactoring yazılımı yavaşlatmaz mı? Daha fazla fonksiyon
çağrısı, daha fazla döngü, daha fazla nesne?"

Fowler'ın cevabı üç adımdan oluşur:

1. Refactoring bazen yazılımı biraz yavaşlatır. Ama aynı zamanda optimizasyonu
   **kolaylaştırır**, çünkü iyi yapılandırılmış kodda darboğazı bulmak ve
   değiştirmek daha kolaydır.
2. Programların çoğu zamanlarının büyük kısmını kodun küçük bir bölümünde geçirir.
   Bu yüzden tüm kodu eşit derecede optimize etmeye çalışmak, emeğin çoğunu
   önemsiz yerlere harcamaktır. (Bu gözlem sıklıkla "90/10 kuralı" diye anılır;
   oran programa göre değişir, ama dağılımın çok dengesiz olduğu genel olarak
   doğrudur.)
3. Bu yüzden: önce anlaşılır kod yaz, sonra **profiler ile ölç**, sadece ölçümün
   gösterdiği sıcak noktaları optimize et.

```mermaid
flowchart LR
    A["Anlaşılır kod yaz"] --> B["Performans hedefi karşılanıyor mu?"]
    B -->|Evet| Z["Dur. Optimize etme."]
    B -->|Hayır| C["Profiler ile ölç"]
    C --> D["Sıcak noktayı bul"]
    D --> E["Küçük bir optimizasyon yap"]
    E --> F["Tekrar ölç"]
    F -->|İyileşme yok| G["Geri al"]
    F -->|İyileşme var| B
    G --> D
```

Kitap üç performans yaklaşımı tanımlar: *zaman bütçesi* (her bileşene önceden
kaynak payı vermek; katı gerçek zamanlı sistemler için), *sürekli dikkat* (her
satırda performansı düşünmek; genelde kodu karmaşıklaştırıp az kazanç getirir) ve
*ölçüme dayalı optimizasyon* (önerilen yaklaşım).

```typescript
// Okunmaz "hızlı" kod
function f(d: { p: number; q: number }[]) {
  let r = 0, i = d.length;
  while (i--) r += d[i]!.p * d[i]!.q;
  return r;
}

// Anlaşılır kod. Modern motorlarda farkı genelde ölçülemez;
// profiler aksini gösterirse hedefli optimize edilir.
function orderTotal(items: readonly LineItem[]): number {
  return items.reduce((t, i) => t + i.price * i.quantity, 0);
}
```

Yapılandırmanın gerçekten önemli olduğu yer genelde CPU değil, **I/O**'dur. Bir
refactoring'in döngü içine veritabanı sorgusu sokması (N+1), fonksiyon çağrısı
maliyetinden binlerce kat daha pahalıdır. Extract Function yaparken çıkardığın
fonksiyon içinde bir sorgu varsa ve onu bir döngü içinden çağırıyorsan, dikkat:

```typescript
// Refactoring sonrası "temiz" ama N+1 sorgu
for (const order of orders) {
  order.customer = await findCustomer(order.customerId);
}

// Tek sorgu + bellekte eşleştirme
const ids = [...new Set(orders.map((o) => o.customerId))];
const customers = await findCustomersByIds(ids); // WHERE id IN (...)
const byId = new Map(customers.map((c) => [c.id, c]));
const enriched = orders.map((o) => ({
  ...o,
  customer: byId.get(o.customerId) ?? null,
}));
```

Daha fazla bilgi için [Performance Engineering rehberi](../pratik/performance-engineering.md).

---

## 17. 🔁 Günlük Çalışma Akışı ve Araçlar

### Güvenli refactoring mikro döngüsü

```mermaid
flowchart TD
    A["Testler yeşil mi?"] -->|Hayır| B["Önce testleri yeşile getir veya yaz"]
    B --> A
    A -->|Evet| C["Tek bir küçük refactoring yap"]
    C --> D["Testleri çalıştır"]
    D -->|Yeşil| E["Commit"]
    D -->|Kırmızı| F["Geri al: git checkout / undo"]
    F --> G["Daha küçük bir adımla tekrar dene"]
    G --> C
    E --> H["Sıradaki koku var mı?"]
    H -->|Evet| C
    H -->|Hayır| I["Bitti: push, PR"]
```

İki kritik nokta:

- **Kırmızıda debug etme, geri al.** Testler kırıldığında, son adımın birkaç
  dakikalık bir değişiklikti. Neyin yanlış gittiğini anlamaya çalışmak yerine geri
  alıp daha küçük bir adım atmak genelde daha hızlıdır. Bu, küçük adımların
  sağladığı en büyük güvencedir.
- **Sık commit:** Her yeşil adım bir commit. Bunları PR'dan önce squash
  edebilirsin, ama yerel olarak her adım bir geri dönüş noktasıdır.

### Commit ve PR stratejisi

```text
refactor(checkout): extract discount calculation       ← davranış aynı
refactor(checkout): move discount rules to pricing     ← davranış aynı
feat(checkout): add coupon support                     ← yeni davranış
fix(checkout): reject expired coupons                  ← davranış düzeltmesi
```

- Refactoring ile davranış değişikliği **ayrı commit'lerde**, mümkünse ayrı PR'larda.
  Reviewer, "refactor" etiketli bir PR'da davranış değişikliği aramak zorunda
  kalmamalı.
- Büyük, mekanik değişiklikler (bir fonksiyonun 300 yerde yeniden adlandırılması)
  kendi PR'ına layıktır. Diff büyük ama düşünsel yükü düşük; reviewer'a bunun
  mekanik bir değişiklik olduğunu ve nasıl üretildiğini (IDE, codemod) açıkla.
- Formatlama veya toplu rename commit'lerini `.git-blame-ignore-revs` dosyasına
  ekle; `git blame --ignore-revs-file` (ve GitHub'ın blame görünümü) bu commit'leri
  atlayarak satırın gerçek yazarını gösterir.

### IDE'nin otomatik refactoring'leri

TypeScript dil servisi, VS Code ve WebStorm gibi editörlerde bir dizi refactoring'i
semantik olarak yapar:

| Editör komutu | Kataloğun karşılığı |
|---|---|
| Rename Symbol (F2) | Rename Variable, Change Function Declaration, Rename Field |
| Extract to function / constant | Extract Function, Extract Variable |
| Inline variable | Inline Variable |
| Move to a new file / Move to file | Move Function |
| Convert parameters to destructured object | Introduce Parameter Object |
| Generate get and set accessors | Encapsulate Variable/Field |

Bu dönüşümler tip bilgisini kullandığı için elle yapmaktan çok daha güvenlidir.
Sınırları: string ile yapılan dinamik erişimler (`obj[key]`), dosya sınırını aşan
dinamik `import()` yolları, framework'lerin isimle eşleştirdiği şeyler (ör. bir
template'te veya config dosyasında geçen isimler). Bunlar için yine testlere
ihtiyacın var.

Fowler'ın 1. baskıda anlattığı ilk otomatik refactoring aracı, 1990'larda
Smalltalk için geliştirilen *Refactoring Browser*'dır (John Brant ve Don Roberts).
Bugün her büyük IDE'deki refactoring menüsü o fikrin devamıdır.

### Codemod: çok dosyalı mekanik refactoring

Yüzlerce dosyada aynı dönüşüm gerekiyorsa (bir kütüphanenin API'si değişti), AST
(abstract syntax tree) üzerinde çalışan araçlar kullanılır: `jscodeshift`,
`ts-morph` veya dil bağımsız `ast-grep` gibi. Regex ile toplu değiştirme kod
yapısını bilmediği için yanlış eşleşmelere açıktır; AST tabanlı araçlar sadece
gerçekten o yapıdaki kodu değiştirir.

### Lint ile kokuları erken yakalamak

Bazı kokular otomatik ölçülebilir. ESLint'in yerleşik kuralları:
`complexity` (cyclomatic complexity sınırı), `max-depth` (iç içe blok derinliği),
`max-params`, `max-lines-per-function`, `no-param-reassign`, `prefer-const`.
Bu sınırlar mutlak doğrular değil, review'da tartışma başlatan sinyallerdir. Özellikle
AI'ın ürettiği kodda erken uyarı sistemi olarak işe yararlar.

---

## 18. 🏢 Büyük Ölçekte Refactoring

### Google: Large-Scale Changes ve Rosie

Titus Winters, Tom Manshreck ve Hyrum Wright'ın editörlüğünü yaptığı *Software
Engineering at Google* (O'Reilly, 2020) kitabının 22. bölümü, Google'ın tek
monorepo'sunda binlerce dosyaya dokunan değişiklikleri (*Large-Scale Changes*,
LSC) nasıl yaptığını anlatır. Önemli noktalar:

- Değişiklikler çoğu zaman otomatik araçlarla üretilir (ör. C++ için Clang tabanlı
  araçlar).
- **Rosie** adlı araç, büyük bir değişikliği proje sınırlarına ve kod sahipliği
  kurallarına göre bağımsız test edilip review edilebilen küçük parçalara
  (shard) böler.
- Her parça kendi testlerinden geçer ve ilgili sahipler tarafından onaylanır.
- Atomik "her şeyi tek commit'te değiştir" yaklaşımı bu ölçekte mümkün değildir;
  geçiş dönemlerinde eski ve yeni API'nin bir arada yaşaması (parallel change)
  normaldir.

Ders: büyük ölçekte de refactoring'in özü değişmez. Küçük, bağımsız doğrulanabilir
adımlar; her adımda çalışan sistem; geri alınabilirlik.

> **Düzeltme notu:** Eski sürüm "Google'da tek bir refactoring 10.000+ dosyayı
> etkileyebilir" gibi kaynaksız bir sayı veriyordu ve Rosie'yi "otomatik
> refactoring aracı" olarak tanımlıyordu. Kaynağa göre Rosie değişikliği üretmez;
> üretilen büyük değişikliği parçalara bölüp test, review ve submit sürecini
> yönetir.

### Fowler ve Thoughtworks

> **Düzeltme notu:** Eski sürüm Thoughtworks'ü "Fowler'ın şirketi" olarak
> tanımlıyordu. Fowler şirketin kurucusu veya sahibi değil; 2000'den beri
> Thoughtworks'te çalışıyor ve **Chief Scientist** unvanını taşıyor.

Strangler Fig (Fowler), Branch by Abstraction (Paul Hammant'ın terimi, Fowler'ın
yazısı) ve Parallel Change (Danilo Sato) kalıplarının üçü de Thoughtworks'teki
legacy modernizasyon projelerinden doğan deneyimlere dayanır. Bunlar kitabın
fonksiyon düzeyindeki refactoring'lerinin mimari ölçekteki karşılıklarıdır:
aynı ilke, farklı ölçek.

### Hızlı büyüyen şirketlerde refactoring

Hızlı büyüyen ürün ekiplerinde sık görülen döngü şudur: "Önce pazara çıkalım,
sonra temizleriz" denir. Bu bazen gerçekten doğru karardır (Design Payoff Line'ın
altında kalan, ömrü kısa bir deneme). Sorun, "sonra"nın gelmemesidir. Borç biriktikçe
her özellik daha yavaş gelir, ekip "refactoring sprint'i" talep eder, iş tarafı
bunu "hiçbir şey teslim etmeyen bir sprint" olarak görür ve gerilim başlar.

Fowler'ın önerdiği çıkış yolu: refactoring'i ayrı bir etkinlik olarak pazarlık
konusu yapma, her özellik işinin içine kat (preparatory ve litter-pickup
refactoring). Büyük borçlar için ise strangler fig ve branch by abstraction ile
özellik teslimini durdurmadan kademeli ilerle.

Conway Yasası da burada devreye girer (Melvin Conway, 1968): sistemlerin yapısı,
onları tasarlayan organizasyonların iletişim yapısını yansıtma eğilimindedir. Ekip
sınırlarını kesen bir refactoring (iki ekibin ortak kullandığı bir modülü bölmek)
teknik olduğu kadar organizasyonel bir iştir.

---

## 19. 🤖 Yapay Zeka Çağında Refactoring

### AI kodu neden hızla koku biriktirir?

AI kod asistanları (Copilot, Cursor, Claude Code ve benzerleri) birkaç saniyede
yüzlerce satır kod üretebilir. Bu hız, refactoring'in önemini azaltmaz, tersine
artırır. Nedenleri:

- **Sınırlı bağlam:** Model, kod tabanının tamamını değil, sadece kendisine
  gösterilen kısmını görür. Var olan bir yardımcı fonksiyonu görmezse aynısını
  yeniden yazar. Sonuç: *Duplicated Code*.
- **Yerel optimizasyon:** İstenen özelliği en kısa yoldan çalıştırmaya odaklanır.
  Mevcut yapıya uydurmak yerine yanına ekler. Sonuç: *Long Function*, *Divergent
  Change*.
- **Aşırı genellik:** "Esnek olsun" diye kimsenin istemediği seçenekler, tek
  implementasyonu olan interface'ler ekleyebilir. Sonuç: *Speculative Generality*.
- **İsim tutarsızlığı:** Aynı kavrama farklı oturumlarda farklı isimler verir
  (`fetchUser`, `getUser`, `loadUserData`). Sonuç: *Mysterious Name*,
  *Alternative Classes with Different Interfaces*.
- **Kopyala-uyarla:** Benzer bir örneği bulup uyarlamak, ortak kısmı çıkarmaktan
  kolaydır.

Bu gözlemleri destekleyen bazı veriler var. Kod analizi şirketi GitClear, 2025
raporunda 2020-2024 arasında yüz milyonlarca değiştirilmiş kod satırını inceledi ve
AI asistanlarının yaygınlaştığı dönemde kopyalanan (duplicate) kod bloklarının
belirgin şekilde arttığını, "taşınan" (yani refactor edilen) kod oranının ise
düştüğünü raporladı. Bu verileri dikkatle yorumlamak gerekir: rapor nedensellik
değil korelasyon gösterir ve GitClear'ın kod kalitesi analiz ürünü sattığı için
konuyla ticari bir ilgisi vardır. Yine de yönü, sahada çalışan birçok geliştiricinin
gözlemiyle örtüşüyor.

### AI ile refactoring: güçlü ve zayıf yanlar

Aşağıdaki değerlendirme yazarın deneyimine dayanan bir görüştür; araçlar hızla
değiştiği için kendi kod tabanında dene.

| Görev | AI'ın genel durumu | Neden |
|---|---|---|
| Rename, Extract Variable, Inline | İyi | Yerel, mekanik dönüşümler |
| Extract Function | İyi | Ama isim seçimi domain bilgisi ister |
| Koku tespiti | Oldukça iyi | Katalog bilgisi geniş |
| Characterization test üretmek | İyi | Ama beklenen değerleri **çalıştırarak** doğrula |
| Move Function (nereye?) | Değişken | Modül sınırları kod tabanının tamamını bilmeyi ister |
| Replace Conditional with Polymorphism | Değişken | Tüm switch kullanımlarını görmesi gerekir |
| Mimari kararlar | Zayıf | İş bağlamı, ekip yapısı, trafik verisi kodda yok |

Kritik fark: IDE'nin "Rename Symbol" komutu **deterministik ve semantiği
koruyan** bir dönüşümdür; bir LLM'in yaptığı rename ise **olasılıksal** bir metin
üretimidir. LLM bazen bir çağrı yerini atlar, bir koşulu "sadeleştirirken" tersine
çevirir (bu rehberdeki `NaN` örneklerini hatırla) veya sessizce bir hata yönetimini
siler. Bu yüzden AI ile refactoring'in güvenliği, tamamen **testlere** ve **diff
review'una** dayanır.

### AI ile güvenli refactoring döngüsü

```mermaid
flowchart TD
    A["Testler yeşil ve davranışı kapsıyor mu?"] -->|Hayır| B["AI'dan characterization test iste"]
    B --> B2["Beklenen değerleri koşarak doğrula, kendin incele"]
    B2 --> A
    A -->|Evet| C["AI'a TEK bir isimli refactoring tarif et"]
    C --> D["Diff'i oku: sadece istenen değişiklik mi?"]
    D -->|"Fazlası var"| E["Reddet, kapsamı daralt"]
    E --> C
    D -->|Evet| F["Tip kontrolü + lint + testler"]
    F -->|Kırmızı| G["Geri al, düzeltmeye çalışma"]
    G --> C
    F -->|Yeşil| H["Commit: refactor(...): ..."]
    H --> I["Sıradaki adım"]
    I --> C
```

Pratik kurallar:

1. **Önce test, sonra refactoring.** Test yoksa AI'dan önce characterization
   test iste. Ürettiği beklenen değerleri kodu çalıştırarak doğrula; AI'ın
   "hesapladığı" beklenen değere güvenme.
2. **Bir seferde tek refactoring.** "Bu dosyayı temizle" yerine "satır 40-62
   arasını `calculateShipping` adıyla Extract Function yap; başka hiçbir şeyi
   değiştirme" de. Kataloğun isimleri burada ortak bir dil sağlar: AI bu isimleri
   tanır ve kapsamı netleştirir.
3. **Davranış ve yapıyı ayır.** AI refactoring sırasında "bu arada şu bug'ı da
   düzelttim" derse, o değişikliği ayrı bir commit'e ayır. İki şapka kuralı AI
   için de geçerli.
4. **Diff'i oku.** Özellikle şunlara bak: silinen `try/catch` blokları, değişen
   koşul operatörleri, kaybolan `await`'ler, değişen varsayılan değerler,
   sessizce eklenen bağımlılıklar.
5. **Kokuları düzenli tara.** AI'ın ürettiği kod biriktikçe periyodik olarak
   "bu modülde tekrarlanan kod ve kullanılmayan export'ları listele" gibi
   tarama istekleri yap, ama düzeltmeleri yine küçük adımlarla uygula.

### Örnek prompt'lar

```text
EXTRACT FUNCTION
"src/checkout.ts içinde placeOrder fonksiyonunun 40-62. satırlarını
calculateShipping adlı ayrı bir fonksiyona çıkar (Fowler'ın Extract
Function'ı). Davranış değişmesin. Başka hiçbir satırı değiştirme,
formatlama dahil. Sonra hangi testlerin bu kodu kapsadığını söyle."

KOKU ANALİZİ
"Bu dosyayı Fowler'ın 2. baskı kod kokularına göre incele. Her bulgu
için: koku adı, satır aralığı, neden koku olduğu, önerilen refactoring
adı. Hiçbir kodu değiştirme, sadece listele. Emin olmadığın
bulguları ayrıca işaretle."

CHARACTERIZATION TEST
"legacyFee fonksiyonu için node:test ile characterization testleri
yaz. Sınır değerleri dahil et. Beklenen değerleri formülü kopyalayarak
değil, fonksiyonu çalıştırıp çıkan somut sayılarla yaz. Testleri
çalıştır ve çıktıyı göster."

REPLACE CONDITIONAL WITH POLYMORPHISM
"employee.type üzerinde switch yapan tüm yerleri listele. Önce sadece
listeyi göster. Onaylarsam, Replace Conditional with Polymorphism'i
adım adım uygula: her adımda bir switch, her adımdan sonra testler."
```

### AI ve "iki şapka"nın geleceği

AI asistanları özellik ekleme şapkasında çok hızlı. Bu, refactoring şapkasını
daha sık takmayı gerektiriyor. Kod üretmenin maliyeti düştükçe, kodu **anlamanın**
ve **değiştirmenin** maliyeti göreli olarak daha da önemli hâle geliyor. Bir
takımın AI ile ürettiği kodun bakımı yapılabilir kalması, Fowler'ın 1999'da
tarif ettiği disipline bağlı: iyi testler, küçük adımlar, sürekli iyileştirme.

İlgili rehberler: [AI ile en iyi pratikler](../yapay-zeka-cagi/en-iyi-pratikler.md),
[Agentic mühendislik](../yapay-zeka-cagi/agentic-muhendislik.md).

---

## 20. 🎯 Özet, Anti-Pattern'ler ve Kaynaklar

### Temel ilkeler

| # | İlke | Bir cümlede |
|---|---|---|
| 1 | Davranış korunur | Davranış değişiyorsa yaptığın şey refactoring değil |
| 2 | İki şapka | Refactoring ve özellik eklemeyi ayır, ayrı commit'le |
| 3 | Küçük adımlar | Her adımdan sonra testler yeşil; kırmızıysa geri al |
| 4 | Testler şart | Self-testing code olmadan refactoring kumardır |
| 5 | Sürekli yap | Refactoring sprint'i değil, günlük alışkanlık |
| 6 | Önce kolaylaştır | Değişikliği kolay hâle getir, sonra kolay değişikliği yap |
| 7 | Kokular rehberdir | Koku → isimli refactoring → uygula |
| 8 | Önce anlaşılır, sonra hızlı | Profiler göstermeden optimize etme |
| 9 | Büyük değişiklik kademeli | Strangler fig, branch by abstraction, parallel change |
| 10 | Rule of three | Üçüncü tekrarda soyutla; yanlış soyutlama tekrardan pahalı |

### Koku → refactoring hızlı başvuru

| Koku | İlk denenecek refactoring |
|---|---|
| Mysterious Name | Change Function Declaration, Rename Variable, Rename Field |
| Duplicated Code | Extract Function, Slide Statements, Pull Up Method |
| Long Function | Extract Function, Decompose Conditional, Split Loop |
| Long Parameter List | Introduce Parameter Object, Preserve Whole Object, Remove Flag Argument |
| Global Data | Encapsulate Variable |
| Mutable Data | Encapsulate Variable, Replace Derived Variable with Query |
| Divergent Change | Split Phase, Extract Class |
| Shotgun Surgery | Move Function, Move Field, Combine Functions into Class |
| Feature Envy | Move Function |
| Data Clumps | Introduce Parameter Object, Extract Class |
| Primitive Obsession | Replace Primitive with Object |
| Repeated Switches | Replace Conditional with Polymorphism |
| Loops | Replace Loop with Pipeline |
| Lazy Element | Inline Function, Inline Class |
| Speculative Generality | Collapse Hierarchy, Inline Function, Remove Dead Code |
| Temporary Field | Extract Class, Introduce Special Case |
| Message Chains | Hide Delegate |
| Middle Man | Remove Middle Man |
| Insider Trading | Move Function, Hide Delegate |
| Large Class | Extract Class, Extract Superclass |
| Alternative Classes with Different Interfaces | Change Function Declaration, Extract Superclass |
| Data Class | Encapsulate Record, Move Function |
| Refused Bequest | Push Down Method, Replace Superclass with Delegate |
| Comments | Extract Function, Introduce Assertion |

### Refactoring anti-pattern'leri

| Anti-pattern | Neden tehlikeli | Doğru yaklaşım |
|---|---|---|
| Big-bang refactoring | Haftalarca kırık kod, merge çakışmaları, regresyon | Küçük adımlar, her commit çalışır; strangler fig |
| Testsiz refactoring | Sessiz regresyon | Önce characterization test |
| Refactoring + davranış aynı commit'te | Review'da ve `git bisect`'te neyin bozduğu bulunamaz | İki şapka: ayrı commit |
| Kırmızıda debug etmek | Küçük adımın avantajı kaybolur | Geri al, daha küçük adımla tekrar dene |
| Erken soyutlama | Yanlış soyutlama tekrardan pahalı | Rule of three; yanlışsa inline edip yeniden çıkar |
| Kapsam kayması | "Şurayı da düzelteyim" → 2000 satırlık PR | Bir PR, bir amaç; yeni keşif yeni iş |
| Refactoring'i ertelemek için kullanmak | İş değeri üretmeyen sonsuz temizlik | Sadece bir sonraki değişikliği kolaylaştıran refactoring |
| İletişimsiz büyük refactoring | Ekip şaşırır, paralel işler çakışır | RFC/ADR, ekiple önceden konuş |
| AI'a "bu dosyayı temizle" demek | Kontrolsüz kapsam, gizli davranış değişikliği | Tek isimli refactoring, diff review, testler |

### Bu rehberdeki düzeltmeler (özet)

Rehberin önceki sürümündeki bazı hatalar düzeltildi. Okurken eski bilgiyle
karşılaşırsan referans olsun:

- Açılış örneği video mağazası değil (o 1. baskı); 2. baskıda tiyatro faturası.
- Katalog "70+" değil; 2. baskıda 61 refactoring var (70'in üzerindeki sayı
  1. baskıya ait).
- "Make the change easy..." cümlesi Jessica Kerr'in değil, Kent Beck'in.
- Design Stamina grafiğinin dikey ekseni kalite değil, kümülatif işlevsellik.
- Katalog isimleri 2. baskıya göre güncellendi: *Replace Inheritance with
  Delegation* → *Replace Superclass with Delegate*, *Consolidate Conditional* →
  *Consolidate Conditional Expression*, *Replace Magic Number with Symbolic
  Constant* → *Replace Magic Literal* (web kataloğu), *Replace with Value Object*
  → *Replace Primitive with Object*.
- Dead Code 2. baskıda bir koku değil, *Remove Dead Code* refactoring'i.
- Fowler'a atfedilen kaynaksız alıntılar ("2023 blog yazısı", "Clean Code
  dogmatik", isimlendirme alıntısı) ve kaynaksız Reddit/Spotify iddiaları çıkarıldı.
- Thoughtworks Fowler'ın şirketi değil; Fowler orada Chief Scientist.
- Hatalı kodlar düzeltildi: `Money.add` private alan okuma hatası,
  `console.assert`'ün hata fırlatmadığı, formülü kopyalayan characterization testi,
  Replace Parameter with Query örneğinin aslında parametre değiştirmesi,
  tanımsız alan kullanan Pull Up örneği.

### Bağlantılı rehberler

- [Clean Code](clean-code-turkce.md): isimlendirme, fonksiyonlar, yorumlar;
  refactoring'in hedeflediği kodun özellikleri.
- [Unit Testing (Khorikov)](unit-testing-turkce.md): refactoring'e dayanıklı
  testler, mock'ların doğru kullanımı.
- [A Philosophy of Software Design](philosophy-of-software-design-turkce.md):
  derin modüller ve karmaşıklık; refactoring'in neyi hedeflediğine farklı bir bakış.
- [Head First Design Patterns](head-first-design-patterns-turkce.md): Replace
  Conditional with Polymorphism'in vardığı Strategy ve State kalıpları.
- [Test Stratejileri](../pratik/test-stratejileri.md): test piramidi, contract
  testleri.
- [Building Microservices](../mimari-tasarim/building-microservices-turkce.md):
  monoliti strangler fig ile ayrıştırmak.
- [DDIA](../veri-sistemler/ddia-turkce.md): şema evrimi ve geriye uyumluluk.

### Kaynaklar

- Martin Fowler, *Refactoring: Improving the Design of Existing Code*, 2. baskı,
  Addison-Wesley, 2018.
- [refactoring.com/catalog](https://refactoring.com/catalog/): kataloğun web
  sürümü.
- Martin Fowler, [Design Stamina Hypothesis](https://martinfowler.com/bliki/DesignStaminaHypothesis.html), 2007.
- Martin Fowler, [Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html).
- Martin Fowler, [Branch By Abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html).
- Danilo Sato, [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html), 2014.
- Sandi Metz, [The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction), 2016.
- Michael Feathers, *Working Effectively with Legacy Code*, Prentice Hall, 2004.
- Titus Winters, Tom Manshreck, Hyrum Wright (ed.), *Software Engineering at
  Google*, O'Reilly, 2020, [Bölüm 22: Large-Scale Changes](https://abseil.io/resources/swe-book/html/ch22.html).
- Kent Beck, *Test-Driven Development: By Example*, Addison-Wesley, 2002.

---

> Refactoring'in özü tek bir cümleye sığar: davranışı değiştirmeden yapıyı
> iyileştir, küçük adımlarla, testlerin koruması altında, her gün biraz.
