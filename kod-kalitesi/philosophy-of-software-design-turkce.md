# 🧠 A Philosophy of Software Design — Türkçe Kapsamlı Rehber

> "The most fundamental problem in computer science is problem decomposition."
> — John Ousterhout, *A Philosophy of Software Design*, Önsöz

Bu rehber John Ousterhout'un *A Philosophy of Software Design* (kısaca APOSD) kitabındaki fikirleri Türkçe, kendi cümlelerimizle ve güncel TypeScript örnekleriyle anlatır. Kitabın çevirisi değildir; kitabı okurken ya da okuduktan sonra kavramları oturtmak için yazıldı. Örneklerin çoğu kitaptaki örneklerin ruhunu taşır ama Node.js / TypeScript dünyasına uyarlanmıştır.

**Kitap hakkında kısa bilgi**

| | |
|---|---|
| Yazar | John Ousterhout, Stanford Üniversitesi bilgisayar bilimleri profesörü |
| Yazarın bilinen işleri | Tcl/Tk dili, Sprite dağıtık işletim sistemi, log-structured file system (Mendel Rosenblum ile), Raft consensus algoritması (Diego Ongaro ile), RAMCloud |
| 1. baskı | 2018 |
| 2. baskı | Temmuz 2021 |
| Kaynağı | Stanford'daki CS 190 (Software Design Studio) dersi |

**Okuma önerisi:** Bölüm 2 (karmaşıklık), 4 (derin modüller) ve 5 (bilgi gizleme) kitabın omurgasıdır. Diğer bölümler bu üç fikrin farklı durumlara uygulanmasıdır. Acelen varsa önce bu üçünü oku.

---

## 📖 İçindekiler

1. [Bu kitap neden önemli?](#1-bu-kitap-neden-önemli)
2. [Karmaşıklığın doğası](#2-karmaşıklığın-doğası)
3. [Çalışan kod yetmez: stratejik ve taktiksel programlama](#3-çalışan-kod-yetmez-stratejik-ve-taktiksel-programlama)
4. [Modüller derin olmalı](#4-modüller-derin-olmalı)
5. [Bilgi gizleme ve bilgi sızıntısı](#5-bilgi-gizleme-ve-bilgi-sızıntısı)
6. [Genel amaçlı modüller daha derindir](#6-genel-amaçlı-modüller-daha-derindir)
7. [Farklı katman, farklı soyutlama](#7-farklı-katman-farklı-soyutlama)
8. [Karmaşıklığı aşağı çek](#8-karmaşıklığı-aşağı-çek)
9. [Bir arada mı, ayrı mı?](#9-bir-arada-mı-ayrı-mı)
10. [Hataları tanımdan çıkar](#10-hataları-tanımdan-çıkar)
11. [Tasarımı iki kez yap](#11-tasarımı-iki-kez-yap)
12. [Yorumlar: neden ve nasıl](#12-yorumlar-neden-ve-nasıl)
13. [Ad seçmek](#13-ad-seçmek)
14. [Mevcut kodu değiştirmek ve tutarlılık](#14-mevcut-kodu-değiştirmek-ve-tutarlılık)
15. [Kod apaçık olmalı](#15-kod-apaçık-olmalı)
16. [Performans için tasarım](#16-performans-için-tasarım)
17. [Yazılım trendlerine eleştirel bakış](#17-yazılım-trendlerine-eleştirel-bakış)
18. [Neyin önemli olduğuna karar ver](#18-neyin-önemli-olduğuna-karar-ver)
19. [Kırmızı bayraklar listesi](#19-kırmızı-bayraklar-listesi)
20. [Clean Code ile tartışma](#20-clean-code-ile-tartışma)
21. [Yapay zeka çağında bu felsefe](#21-yapay-zeka-çağında-bu-felsefe)
22. [Özet ve sonraki adımlar](#22-özet-ve-sonraki-adımlar)

---

## 1. Bu kitap neden önemli?

### Problem ayrıştırma: kitabın asıl konusu

Ousterhout önsözde şunu söyler: bilgisayar biliminin en temel problemi, karmaşık bir problemi bağımsız çözülebilen parçalara bölmektir. Buna rağmen üniversitelerde bu konu neredeyse hiç ayrı bir ders olarak öğretilmez. Algoritma, veri yapısı, dil öğretilir; "bir sistemi nasıl parçalara ayırırsın" sorusu ise deneyimle, deneme yanılmayla öğrenilir.

Kitap bu boşluğu doldurmaya çalışır ve her şeyi tek bir soruya bağlar: **Bu karar sistemin karmaşıklığını artırıyor mu, azaltıyor mu?**

Karmaşıklıkla baş etmenin iki genel yolu vardır (Bölüm 1):

1. **Karmaşıklığı ortadan kaldırmak:** Kodu daha basit ve daha apaçık yapmak, özel durumları yok etmek, tutarlı adlar kullanmak.
2. **Karmaşıklığı kapsüllemek (encapsulate):** Kaçınılmaz karmaşıklığı bir modülün içine gömüp, o modülü kullananların onu görmeden çalışabilmesini sağlamak. Buna **modüler tasarım** denir.

```mermaid
flowchart TD
  C["Karmaşıklık"] --> E["1 - Ortadan kaldır<br/>daha basit, daha apaçık kod"]
  C --> K["2 - Kapsülle<br/>modüler tasarım"]
  E --> E1["Özel durumları yok et"]
  E --> E2["Tutarlı adlar ve kurallar"]
  K --> K1["Derin modüller"]
  K --> K2["Bilgi gizleme"]
  K --> K3["Genel amaçlı interface'ler"]
```

### Tasarım tek seferlik değil, süreklidir

Kitabın Bölüm 1'deki önemli bir gözlemi: yazılım fiziksel bir yapı gibi "bir kere tasarlanıp inşa edilmez". Waterfall yaklaşımında bütün tasarım baştan yapılır; ama büyük bir yazılımın tasarım problemlerini kod yazmadan önce görmek neredeyse imkânsızdır. Bu yüzden çoğu ekip incremental (artımlı) geliştirme yapar. Ousterhout bunu destekler, ama bir şartla: **artımlı geliştirme, tasarımın da sürekli yapılması anlamına gelir.** Her yeni özellik, var olan tasarımı gözden geçirmek için bir fırsattır.

### Stanford CS 190 ve kitabın doğuşu

Kitap, Ousterhout'un Stanford'da verdiği CS 190 (Software Design Studio) dersinden çıkmıştır. Ders bir yazarlık atölyesi gibi işler: öğrenciler ikişerli gruplar hâlinde orta büyüklükte bir sistem yazar, Ousterhout ve asistanlarından ayrıntılı kod incelemesi (code review) alır, sonra aynı kodu bu geri bildirimlerle yeniden düzenler. Kitaptaki "kırmızı bayraklar" (red flags) bu incelemelerde tekrar tekrar görülen sorunlardan derlenmiştir.

### Clean Code'dan farkı

Bu iki kitap sık sık karşılaştırılır. Farkları abartmadan özetlemek gerekirse:

| Konu | Clean Code (Robert C. Martin) | A Philosophy of Software Design |
|---|---|---|
| **Ana odak** | Kod seviyesinde okunabilirlik ve disiplin | Modül ve sistem seviyesinde karmaşıklık |
| **Fonksiyon boyutu** | Küçük olmalı, sonra daha da küçük; 20 satıra nadiren ulaşmalı | Boyut ikincil; önemli olan modülün **derin** olması |
| **Yorumlar** | Yorum çoğunlukla kodla kendini ifade edemediğin yeri telafi eder | Yorum, koddan çıkarılamayan bilgiyi taşır; tasarımın parçasıdır |
| **TDD** | Güçlü biçimde savunur | Unit test'i savunur, TDD'ye mesafelidir |
| **Sınıflar** | Küçük ve tek sorumluluklu | "Çok sınıf daha iyi" düşüncesine (classitis) karşı uyarır |
| **Ortak noktalar** | İyi adlar, tekrar etmeme, tutarlılık | Aynı |

İki kitap da değerlidir. Clean Code'u okumuş biri için APOSD, "neden?" sorusunu soran bir tamamlayıcıdır. Bu repodaki [Clean Code rehberi](clean-code-turkce.md) ile birlikte okumak faydalı olur. İki yazar 2024-2025 arasında bu farklar üzerine yazılı bir tartışma da yaptı; ayrıntısı [Bölüm 20](#20-clean-code-ile-tartışma)'de.

---

## 2. Karmaşıklığın doğası

### Karmaşıklık nedir?

Ousterhout'un tanımı pratik bir tanımdır: **karmaşıklık, yazılım sisteminin yapısıyla ilgili olup sistemi anlamayı ve değiştirmeyi zorlaştıran her şeydir.**

Bu tanımın iki önemli sonucu var:

1. Karmaşıklık "kaç satır" ya da "kaç sınıf" ile ölçülmez. Büyük ama anlaşılır bir sistem basittir; küçük ama her değişikliğin sürpriz ürettiği bir sistem karmaşıktır.
2. Karmaşıklık **okuyanın** gözüyle ölçülür, yazanın değil. Kitapta bu açıkça vurgulanır: yazdığın kod sana basit gelir, çünkü kafanda bütün bağlam vardır. Başkaları onu karmaşık buluyorsa, o kod karmaşıktır. Code review'da "bu kısmı anlamadım" yorumu bu yüzden değerlidir; tartışılacak bir görüş değil, ölçülmüş bir veridir.

### Karmaşıklığın formülü

Kitap karmaşıklığı kabaca şöyle ifade eder:

$$C = \sum_{p} c_p \, t_p$$

- $c_p$: sistemin $p$ parçasının karmaşıklığı
- $t_p$: geliştiricilerin zamanının ne kadarının o parça üzerinde geçtiği

Formülün söylediği şey: karmaşık ama neredeyse hiç dokunulmayan bir parça sistemin toplam karmaşıklığına az katkı yapar. Her gün değiştirilen bir parçadaki küçük bir karmaşıklık ise sürekli ödenen bir vergidir.

```text
Parça A: çok karmaşık, ama yılda bir dokunuluyor    → düşük katkı
Parça B: orta karmaşık, haftada 5 kez değişiyor     → yüksek katkı
```

Bu formül bir ölçüm aracı değil, bir düşünme aracıdır. Pratikte "nereyi önce iyileştirelim?" sorusuna cevap verir: git geçmişinde en sık değişen dosyalar (churn) ile en zor anlaşılan dosyaların kesişimi en iyi adaydır.

### Karmaşıklığın üç belirtisi

```mermaid
flowchart LR
  subgraph S["Belirtiler"]
    CA["Change amplification<br/>küçük değişiklik, çok yer"]
    CL["Cognitive load<br/>akılda tutulacak çok şey"]
    UU["Unknown unknowns<br/>neyi bilmediğini bilmemek"]
  end
  CA --> P["Yavaşlayan geliştirme<br/>ve bug'lar"]
  CL --> P
  UU --> P
```

#### 1. Değişiklik büyümesi (change amplification)

Basit görünen bir değişiklik için birçok yeri değiştirmen gerekir. Kitaptaki örnek bir web sitesidir: her sayfa banner rengini kendi içinde tanımlıyorsa, rengi değiştirmek her sayfayı değiştirmek demektir.

```ts
// ❌ Renk bilgisi her bileşende tekrar ediyor
const header = { background: '#3498db' };
const sidebar = { background: '#3498db' };
const footer = { background: '#3498db' };
// Tasarımcı "rengi değiştirelim" dediğinde 15 dosyaya dokunursun.

// ✅ Bilgi tek yerde
export const theme = { primary: '#3498db' } as const;

const header2 = { background: theme.primary };
const sidebar2 = { background: theme.primary };
```

#### 2. Bilişsel yük (cognitive load)

Bir görevi tamamlamak için geliştiricinin bilmesi ve aklında tutması gereken bilgi miktarı. Yüksek bilişsel yük, öğrenmesi uzun süren ve bir şeyi unutunca bug'a dönüşen sistemler üretir.

Kitap burada önemli bir uyarı yapar: **daha az satır her zaman daha az bilişsel yük demek değildir.** Bazen daha uzun ama apaçık bir kod, kısa ama gizli kurallara dayanan koddan daha basittir.

```ts
// ❌ Yüksek bilişsel yük: anlamak için gizli kodları bilmen gerekir
// s: 1=active, 2=inactive, 3=suspended
// r: 100=admin, 200=user
// c: Unix saniyesi mi, milisaniye mi?
function canAccess(u: RawUser, res: RawResource): boolean {
  return (
    u.s === 1 &&
    u.r === 100 &&
    (u.p & res.p) === res.p &&
    Date.now() / 1000 - u.c < 86_400 * 365
  );
}

// ✅ Düşük bilişsel yük: kurallar adlandırılmış, tipler anlam taşıyor
type UserStatus = 'active' | 'inactive' | 'suspended';

function canAccess2(user: User, resource: Resource): boolean {
  return (
    user.status === 'active' &&
    user.role === 'admin' &&
    hasAllPermissions(user, resource.required) &&
    !isAccountExpired(user)
  );
}
```

İkinci sürüm daha uzun olabilir, ama okuyanın aklında tutması gereken "1 ne demekti, c saniye miydi" gibi bilgileri ortadan kaldırır.

#### 3. Bilinmeyen bilinmeyenler (unknown unknowns)

En tehlikeli belirti budur: bir görevi yapmak için hangi kodu değiştirmen ya da hangi bilgiye sahip olman gerektiği **belli değildir.** Change amplification can sıkar ama en azından neyi değiştireceğini bilirsin. Unknown unknown'da ise yanlış olduğunu ancak bug çıkınca öğrenirsin.

```ts
// ❌ Unknown unknown: fonksiyon basit görünüyor,
// ama kullanıcı silmek aslında birçok sistemi ilgilendiriyor.
async function deleteUser(id: string): Promise<void> {
  await users.deleteOne({ _id: id });
  // Siparişler sahipsiz kaldı mı? Abonelik hâlâ ücretlendiriliyor mu?
  // CRM'de kayıt duruyor mu? Bunları bu koda bakarak bilemezsin.
}
```

Çözüm, bütün çağıranlara "kullanıcı silerken şu beş şeyi de yap" demek değildir; bu, bilgiyi N yere dağıtır. Çözüm, bu bilgiyi **sahibi olan tek bir modüle** vermektir:

```ts
// ✅ Bilgi tek modülde. Çağıran sadece niyetini söyler.
export class AccountClosure {
  constructor(private readonly deps: ClosureDeps) {}

  /**
   * Hesabı kapatır. Idempotent: aynı id ile tekrar çağrılabilir.
   * Diğer sistemler (abonelik, CRM, siparişler) bir event ile
   * bilgilendirilir; bu yüzden işlem at-least-once garantilidir.
   */
  async close(userId: string): Promise<void> {
    await this.deps.users.markClosed(userId);
    await this.deps.outbox.publish({
      type: 'account.closed',
      key: userId, // aynı kullanıcının olayları sıralı kalsın
      version: 1,
    });
  }
}
```

Burada ilginç olan şey şu: sorunu çözen şey daha fazla kod değil, **bilginin nerede durduğu.** Abonelik iptali, CRM güncellemesi gibi işler `account.closed` olayını dinleyen kendi modüllerinde yaşar. Yeni bir sistem eklendiğinde `deleteUser` çağıran hiçbir yerin değişmesi gerekmez.

### Karmaşıklığın iki nedeni

Belirtiler sonuçtur. Kitap bunların iki temel nedeni olduğunu söyler:

1. **Bağımlılıklar (dependencies):** Bir kod parçası tek başına anlaşılamıyor ya da değiştirilemiyorsa, bir bağımlılık vardır. Bağımlılıklar yazılımın doğal parçasıdır (bir fonksiyonu çağırmak bile bağımlılıktır); amaç onları yok etmek değil, sayısını azaltmak ve **apaçık** hâle getirmektir.
2. **Belirsizlik (obscurity):** Önemli bir bilgi açıkça görünmüyorsa belirsizlik vardır. Örnek: `time` adlı bir değişkenin saniye mi milisaniye mi tuttuğu belli değilse. Belirsizlik çoğunlukla belgelenmemiş bağımlılıklardan doğar; tutarsızlık da büyük bir kaynağıdır (aynı ad iki farklı şey için kullanılıyorsa).

```mermaid
flowchart LR
  D["Bağımlılıklar"] --> CA["Change amplification"]
  D --> CL["Cognitive load"]
  O["Belirsizlik"] --> CL
  O --> UU["Unknown unknowns"]
  D -. "belgelenmemişse" .-> O
```

Kitabın geri kalanındaki tekniklerin neredeyse tamamı bu iki nedeni hedefler: derin modüller ve bilgi gizleme bağımlılıkları azaltır; iyi adlar, yorumlar ve tutarlılık belirsizliği azaltır.

### Karmaşıklık birikerek gelir

Karmaşıklık tek bir büyük hatadan doğmaz. Yüzlerce küçük karardan birikir: "şimdilik buraya sabit yazayım", "bu bağımlılık küçük, sorun olmaz". Tek başına her biri önemsiz görünür; bu yüzden de her biri kolayca kabul edilir.

```mermaid
flowchart LR
  A["Küçük kestirme<br/>'şimdilik böyle kalsın'"] --> B["Yeni bir bağımlılık<br/>ya da belirsizlik"]
  B --> C["Sonraki değişiklik<br/>biraz daha zor"]
  C --> D["Zaman baskısı artar"]
  D --> A
```

Ousterhout bu yüzden karmaşıklığa karşı **sıfır tolerans** tavrı önerir. Tek bir küçük kestirmeyi kabul etmek kolaydır; sorun, bu kabulün bir alışkanlığa dönüşmesidir. Bir sonraki bölüm bu alışkanlığın adını koyar.

---

## 3. Çalışan kod yetmez: stratejik ve taktiksel programlama

### Taktiksel programlama

Taktiksel programlamada hedef, önündeki görevi **olabildiğince hızlı çalışır hâle getirmektir.** Bir özellik ekle, bir bug düzelt, bitti. Kulağa makul geliyor; sorun, bu bakış açısında iyi tasarıma hiç zaman ayrılmamasıdır. Her görev "biraz" karmaşıklık ekler, ve Bölüm 2'de gördüğümüz gibi bu birikir.

Kitap burada bir karakter tarif eder: **tactical tornado** (taktik kasırga). Bu kişi çok hızlı kod üretir, yöneticiler onu genellikle "en üretken mühendis" olarak görür. Ama arkasında başkalarının temizlemek zorunda kalacağı bir enkaz bırakır. Ousterhout'a göre o enkazı temizleyen mühendisler gerçek ilerlemeyi yapan kişilerdir, ama daha yavaş göründükleri için takdir görmezler.

### Stratejik programlama

Stratejik programlamada ilk kural şudur: **çalışan kod yetmez.** Asıl hedef, iyi bir tasarım üretmek ve o tasarımın içinde çalışan kod yazmaktır. Bu bir zihniyet değişikliğidir: bugünkü görevi bitirmek kadar, sistemin gelecekte değiştirilebilir kalması da işin parçasıdır.

```mermaid
flowchart TB
  subgraph T["Taktiksel döngü"]
    T1["Görevi en hızlı yoldan bitir"] --> T2["Karmaşıklık birikir"]
    T2 --> T3["Sonraki görev yavaşlar"]
    T3 --> T4["Daha çok baskı,<br/>daha çok kestirme"]
    T4 --> T1
  end
  subgraph S["Stratejik döngü"]
    S1["Görevi yap +<br/>tasarıma küçük yatırım"] --> S2["Karmaşıklık kontrol altında"]
    S2 --> S3["Sonraki görev kolaylaşır"]
    S3 --> S1
  end
```

Kitap bu iki yaklaşımın zaman içindeki ilerleme hızını bir grafikle karşılaştırır. Fikir şu: stratejik yaklaşım başta biraz daha yavaştır, çünkü tasarıma zaman harcar. Ama bir süre sonra taktiksel yaklaşımı geçer, çünkü biriken karmaşıklık taktiksel ekibi giderek yavaşlatır.

| Dönem | Taktiksel ekip | Stratejik ekip |
|---|---|---|
| İlk haftalar | Daha hızlı | Biraz daha yavaş (yatırım yapıyor) |
| Birkaç ay sonra | Yavaşlamaya başlar | Yatırımın getirisi görülür |
| Uzun vadede | Her değişiklik pahalı | Hız korunur |

### Ne kadar yatırım? %10-20

Ousterhout'un önerisi: toplam geliştirme zamanının **yaklaşık %10-20'sini** tasarım yatırımına ayırmak. Bu, "iki hafta özellik geliştirmeyi durdurup refactor yapalım" demek değildir. Yatırım küçük ve süreklidir.

Kitap iki tür yatırımdan söz eder:

- **Proaktif yatırım:** Yeni bir sınıf yazarken ilk akla gelen tasarımı değil, birkaç alternatifi düşünüp en temizini seçmek (bkz. [Bölüm 11](#11-tasarımı-iki-kez-yap)). Belgeleme yazmak. Gelecekte genişletmeyi kolaylaştıracak yerleri düşünmek.
- **Reaktif yatırım:** Bir tasarım hatası fark ettiğinde onu görmezden gelmek ya da etrafından dolaşmak yerine, birkaç dakika (ya da saat) ayırıp düzeltmek.

```text
5 günlük bir görev için kaba bir dağılım:
├── ~4 gün: özelliğin kendisi
└── ~1 gün: dokunulan yerlerin tasarımını iyileştirmek,
            alternatif düşünmek, interface yorumlarını yazmak
```

### Girişimler ve yatırım

Erken aşamadaki şirketlerde "önce çalışsın, sonra düzeltiriz" baskısı güçlüdür. Kitap burada Facebook örneğini verir: şirketin uzun süre kullandığı "hızlı ilerle ve bir şeyleri kır" sloganı mühendisleri taktiksel davranmaya teşvik ediyordu; kod tabanı zamanla çok karışık hâle geldi ve şirket 2014'te sloganını "kararlı altyapı ile hızlı ilerle" anlamına gelen bir sloganla değiştirdi. Kitap buna karşı Google ve VMware'i, tasarım kalitesine önem veren ve bu yüzden iyi mühendisleri çeken kültürlere örnek olarak gösterir.

Buradan çıkan ders şu: kötü kodun maliyeti sadece yavaşlık değildir. İyi mühendisler karmaşık bir kod tabanında çalışmak istemez; bu da işe alımı zorlaştırır.

### Bu bölümle ilgili dürüst bir not

%10-20 bir ölçüm sonucu değil, Ousterhout'un deneyimine dayanan bir tavsiyedir. Bir ürünün piyasaya hiç çıkamama riski varsa daha az yatırım mantıklı olabilir; uzun ömürlü bir platform kodunda daha fazlası. Asıl mesaj oran değil, **yatırımın sürekli olması gerektiğidir.**

---

## 4. Modüller derin olmalı

### Kitabın merkezindeki fikir

Bu bölüm kitabın kalbidir ve diğer bölümlerin çoğu buna dayanır.

**Modül**, interface'i (arayüzü) ve implementation'ı (gerçekleştirimi) olan her yazılım birimidir: bir fonksiyon, bir sınıf, bir paket, bir servis. Her modülün iki yüzü vardır:

1. **Interface:** Modülü kullanan birinin bilmesi gereken her şey. Modülün **ne** yaptığı.
2. **Implementation:** Interface'in vaat ettiğini yerine getiren kod. Modülün **nasıl** yaptığı.

Interface'in iki parçası vardır, ve ikincisi sıkça unutulur:

- **Formal kısım:** Fonksiyon imzaları, parametre ve dönüş tipleri. Derleyici bunları kontrol edebilir.
- **Informal kısım:** Yan etkiler, çağrılma sırası ("önce `open` sonra `read`"), hangi durumda ne hata döndüğü, performans özellikleri. Bunları sadece yorumlar ve belgeler anlatabilir. Informal kısım genellikle formal kısımdan daha büyüktür.

### Soyutlama (abstraction)

Soyutlama, bir şeyin önemsiz ayrıntılarını atıp basitleştirilmiş bir görünümünü sunmaktır. Ousterhout soyutlamanın iki şekilde bozulabileceğini söyler:

1. **Önemsiz ayrıntıları dahil etmek:** Interface gereksiz yere karmaşıklaşır, kullanıcının bilişsel yükü artar.
2. **Önemli ayrıntıları dışarıda bırakmak:** Bu bir **yanlış soyutlamadır** (false abstraction). Basit görünür ama kullanıcının bilmesi gereken bir şeyi saklar ve belirsizlik yaratır.

İkinci hata daha sinsidir. Örnek: bir `save()` metodu basit görünür ama veriyi diske değil sadece bellekteki bir buffer'a yazıyorsa ve bu interface'te söylenmiyorsa, kullanıcı elektrik kesintisinde veri kaybedeceğini bilemez.

### Derin modül ve sığ modül

Kitap modülleri dikdörtgenlerle çizer: üst kenarın genişliği interface'in büyüklüğünü (maliyet), dikdörtgenin alanı ise sağladığı işlevselliği (fayda) temsil eder.

```text
  Derin modül                     Sığ modül
  ┌──────┐  ← küçük interface     ┌──────────────────────────┐ ← büyük
  │      │                        │                          │   interface
  │      │                        └──────────────────────────┘
  │      │  ← çok işlevsellik       ↑ az işlevsellik
  │      │
  │      │
  └──────┘
```

- **Derin modül:** Basit bir interface'in arkasında çok iş yapar. Kullanıcıya düşen bilişsel yük az, kazanç büyüktür.
- **Sığ modül:** Interface'i, sağladığı işlevselliğe göre karmaşıktır. Kullanıcı onu öğrenmek için harcadığı emeğe değecek bir şey almaz.

```mermaid
flowchart LR
  subgraph DEEP["Derin modül"]
    DI["Interface: 5 fonksiyon"] --> DIMP["Implementation:<br/>dizinler, izinler, disk yerleşimi,<br/>cache, eşzamanlı erişim, aygıtlar"]
  end
  subgraph SHALLOW["Sığ modül"]
    SI["Interface: 12 parametre"] --> SIMP["Implementation:<br/>tek satır"]
  end
```

### Klasik derin modül örneği: Unix dosya I/O

Kitabın örneği Unix'in dosya interface'idir. Temel olarak beş sistem çağrısı vardır: `open`, `read`, `write`, `lseek`, `close`. Bu küçük interface'in arkasında şunlar gizlenir:

- Dosyaların diskte bloklar hâlinde nasıl yerleştiği
- Dizin yapısı ve yol çözümleme (path resolution)
- İzin kontrolü
- Okuma ve yazmaların cache'lenmesi, disk erişiminin zamanlanması
- Farklı aygıtların (disk, SSD, ağ dosya sistemi) aynı interface ile kullanılabilmesi
- Birden fazla sürecin aynı dosyaya erişimi

Bu interface onlarca yıldır neredeyse aynı kaldı; altındaki implementation ise defalarca baştan yazıldı. Derin modülün asıl ödülü budur: **interface kararlı kaldığı sürece içerideki her şey değişebilir.**

Node.js'te bu derinlik bir kat daha artar:

```ts
import { readFile } from 'node:fs/promises';

// Tek çağrı: aç, oku, encoding çöz, kapat, hatayı Promise ile ilet.
const text = await readFile('/etc/hosts', 'utf8');
```

Kitabın diğer derin modül örneği **garbage collector**'dür: neredeyse hiç interface'i yoktur, ama programcıyı belleği elle yönetme yükünden kurtarır.

### Sığ modül örnekleri

Kitaptaki sığ modül örneği, interface'i neredeyse implementation'ı kadar uzun olan bir metottur. TypeScript karşılığı:

```ts
// ❌ Sığ: bu metodu öğrenmek, içini okumakla aynı emeği istiyor.
class Attributes {
  private data = new Map<string, string | null>();

  addNullValueForAttribute(attribute: string): void {
    this.data.set(attribute, null);
  }
}
```

Bu metot hiçbir şey gizlemez. Çağıran zaten `data.set(attr, null)` yapacağını biliyordur; araya sadece öğrenilmesi gereken bir ad daha girmiştir.

Başka bir yaygın örnek, hazır bir veri yapısının üstüne sarılmış "işlevsiz sarmalayıcı" sınıflardır:

```ts
// ❌ Sığ: string'in zaten yaptığını tekrar ediyor.
class TextBuffer {
  private buf = '';
  append(s: string): void { this.buf += s; }
  length(): number { return this.buf.length; }
  text(): string { return this.buf; }
}
```

Sarmalayıcı her zaman kötü değildir. Eğer `TextBuffer` ileride gerçekten bir şey gizleyecekse (örneğin büyük metinler için rope veri yapısı, satır indeksi, undo geçmişi) derinleşebilir. Sığlık bir modülün **şu anki** durumu hakkında bir gözlemdir.

### Classitis

Ousterhout, "sınıflar iyidir, öyleyse daha çok sınıf daha iyidir" inancına **classitis** der. Her şeyi küçük sınıflara bölmek, her biri sığ olan çok sayıda sınıf üretir. Her sınıfın kendi interface'i vardır; bu interface'ler toplandığında sistem düzeyinde büyük bir karmaşıklık oluşur.

Kitaptaki klasik örnek eski Java I/O kütüphanesidir. Bir dosyadan serileştirilmiş nesneleri tamponlu (buffered) okumak için üç nesneyi iç içe oluşturmak gerekir:

```java
FileInputStream fileStream = new FileInputStream(fileName);
BufferedInputStream bufferedStream =
    new BufferedInputStream(fileStream);
ObjectInputStream objectStream =
    new ObjectInputStream(bufferedStream);
```

Ousterhout'un itirazı katmanların varlığına değil, **yaygın durumun basit olmamasına**dır. Neredeyse herkes buffering ister; buna rağmen buffering'i ayrıca istemek zorundasın. Unutursan hiçbir hata almazsın, sadece programın yavaş çalışır. Buffering varsayılan olmalı, nadiren gereken "buffering'siz" durum ise ayrıca istenebilmeliydi.

Bu, kitabın genel bir ilkesine bağlanır: **interface'ler yaygın durumu olabildiğince basit yapacak şekilde tasarlanmalıdır.** Node.js'te `fs.createReadStream` buna iyi bir örnektir: buffering varsayılan olarak açıktır (varsayılan `highWaterMark` 64 KiB), isteyen bu değeri değiştirebilir.

### Uzun fonksiyon mu, kısa fonksiyon mu?

Bu bölüm sık sık "Ousterhout uzun fonksiyonları savunuyor" diye özetlenir. Bu eksik bir özettir. Kitabın söylediği şu: **uzunluk tek başına bölme gerekçesi değildir.** Bir fonksiyonu bölmek iki yeni interface yaratır ve bu interface'ler bir maliyettir. Bölme ancak ortaya çıkan parçalar kendi başına anlamlı soyutlamalarsa karşılığını verir.

Aşırı bölünmüş bir örnek:

```ts
// ❌ Aşırı bölünmüş: akışı anlamak için 10 fonksiyonu gezmek gerekiyor
async function processOrder(order: Order): Promise<void> {
  validateOrder(order);
  applyDiscount(order);
  await saveOrder(order);
  await notify(order);
}
function validateOrder(o: Order) { validateItems(o); validateUser(o); }
function validateItems(o: Order) { checkStock(o); checkPrice(o); }
// ... her biri 2-3 satırlık 10 fonksiyon daha
```

Burada sorun fonksiyonların kısa olması değil, **birbirinden bağımsız anlaşılamamalarıdır.** `checkStock` neyi kontrol ediyor? Stok yoksa ne oluyor? Bunu anlamak için hepsini okumak zorundasın. Kitap buna **conjoined methods** (yapışık metotlar) der: birini anlamak için diğerini okumak gerekiyorsa, bölme yanlış yerden yapılmıştır.

Tek yerde toplanmış, ama doğru yerden bölünmüş bir sürüm:

```ts
// ✅ Ana akış tek yerde okunuyor; ayrılan parçalar kendi başına anlamlı.
async function placeOrder(order: Order): Promise<SavedOrder> {
  if (order.items.length === 0) {
    throw new ValidationError('EMPTY_CART', 'Sepet boş');
  }

  // Tek sorgu: N ürün için N ayrı sorgu atmıyoruz.
  const ids = order.items.map((i) => i.productId);
  const stock = await inventory.getStockMany(ids);
  const missing = order.items.filter(
    (i) => (stock.get(i.productId) ?? 0) < i.quantity,
  );
  if (missing.length > 0) {
    throw new ValidationError('OUT_OF_STOCK', 'Stok yetersiz', {
      productIds: missing.map((i) => i.productId),
    });
  }

  // Para kuruş cinsinden tam sayı: kayan nokta yuvarlama hatası olmasın.
  const totalKurus = priceWithCoupon(order.items, order.coupon);

  const saved = await orders.insert({ ...order, totalKurus });
  await outbox.publish({ type: 'order.placed', key: saved.id, version: 1 });
  return saved;
}
```

`priceWithCoupon` ayrı bir fonksiyon olarak kaldı, çünkü kendi başına anlamlı bir soyutlamadır: "ürünler ve kupon verildiğinde toplam fiyat". Onu okumadan `placeOrder`'ı anlayabilirsin. `validateItems` gibi parçalar ise içeri alındı, çünkü ayrı durduklarında bir şey gizlemiyorlardı.

**Denge noktası:** Ne 300 satırlık, beş farklı işi yapan bir fonksiyon; ne de her biri tek başına anlamsız elli tane iki satırlık fonksiyon. Ölçü satır sayısı değil, **her parçanın temiz bir soyutlama sunup sunmadığıdır.** Bu konu [Bölüm 9](#9-bir-arada-mı-ayrı-mı)'da ayrıntılı ele alınıyor.

---

## 5. Bilgi gizleme ve bilgi sızıntısı

### Bilgi gizleme (information hiding)

Derin modül yapmanın en önemli tekniği **bilgi gizlemedir.** Fikir David Parnas'ın 1972'de yayımlanan "On the Criteria To Be Used in Decomposing Systems into Modules" makalesine dayanır: her modül, bir **tasarım kararını** içinde saklamalıdır. Bu karar bir veri yapısı, bir algoritma, bir dosya formatı, bir protokol olabilir. Karar interface'te görünmez; bu yüzden değiştiğinde sadece o modül etkilenir.

Bilgi gizlemenin iki faydası vardır:

1. Interface basitleşir, kullanıcının bilişsel yükü azalır.
2. Sistemin gelişmesi kolaylaşır, çünkü gizli bir karar değiştiğinde dışarıya hiçbir şey sızmaz.

Önemli bir ayrım: TypeScript'te `private` ya da `#field` kullanmak bilgi gizlemenin aynısı değildir. Bir alanı `private` yapıp ona `getX()` / `setX()` eklersen bilgi hâlâ dışarıdadır; sadece daha uzun bir yoldan erişiliyordur. Bilgi gizleme bir dil özelliği değil, bir tasarım kararıdır.

Bir parola modülü örneği. Node'un yerleşik `crypto` modülünü kullanır, ek paket gerektirmez:

```ts
import { randomBytes, scrypt, timingSafeEqual } from 'node:crypto';
import { promisify } from 'node:util';

const scryptAsync = promisify(scrypt) as (
  password: string,
  salt: Buffer,
  keylen: number,
) => Promise<Buffer>;

const KEY_LEN = 64;

/**
 * Parolayı tek yönlü hash'ler. Dönen string kendi algoritmasını
 * ve salt'ını içerir; çağıranın onu olduğu gibi saklaması yeterlidir.
 */
export async function hashPassword(password: string): Promise<string> {
  const salt = randomBytes(16);
  const key = await scryptAsync(password, salt, KEY_LEN);
  return `scrypt$${salt.toString('base64')}$${key.toString('base64')}`;
}

export async function verifyPassword(
  password: string,
  stored: string,
): Promise<boolean> {
  const [algo, saltB64, keyB64] = stored.split('$');
  // Format bilgisi sadece bu dosyada. Yarın argon2'ye geçersek
  // 'argon2id' önekini burada tanıyıp doğru fonksiyona yönlendiririz.
  if (algo !== 'scrypt' || !saltB64 || !keyB64) return false;
  const expected = Buffer.from(keyB64, 'base64');
  const actual = await scryptAsync(
    password,
    Buffer.from(saltB64, 'base64'),
    expected.length,
  );
  return timingSafeEqual(actual, expected);
}
```

Gizlenen kararlar: hangi algoritmanın kullanıldığı, salt uzunluğu, saklama formatı, zamanlama saldırısına karşı sabit süreli karşılaştırma. Dışarıdaki kod sadece "hash'le" ve "doğrula" bilir.

Burada ince bir nokta var: algoritmayı değiştirmek sadece kodu değiştirmek değildir; veritabanında eski formatta milyonlarca hash durur. Saklanan string'in kendi algoritmasını taşıması (`scrypt$...`) bu geçişi de modülün içinde tutar. Format kararını gizlemenin gerçek kazancı buradadır.

### Bilgi sızıntısı (information leakage)

Bilgi gizlemenin tersi **bilgi sızıntısıdır**: aynı tasarım kararı birden fazla modüle yansımıştır. Karar değiştiğinde hepsinin birlikte değişmesi gerekir. Kitap bunu en önemli kırmızı bayraklardan biri sayar.

Sızıntı iki şekilde olur:

- **Interface üzerinden:** Karar bir modülün interface'inde görünür. Bu en azından görünürdür.
- **Interface dışından (back-door leakage):** İki modül de aynı dosya formatını ya da aynı protokolü bilir, ama interface'lerinde bu yazmaz. Bu daha tehlikelidir, çünkü bağımlılık görünmez; bir unknown unknown'dur.

```mermaid
flowchart TB
  subgraph LEAK["❌ Sızıntı"]
    F1["Karar: dosya formatı<br/>key=value, satır başına bir kayıt"]
    F1 -.-> R1["ConfigReader"]
    F1 -.-> W1["ConfigWriter"]
    F1 -.-> V1["ConfigValidator"]
  end
  subgraph HIDE["✅ Gizleme"]
    F2["Karar: dosya formatı"] --> M["KeyValueFile modülü"]
    U1["Okuyan kod"] --> M
    U2["Yazan kod"] --> M
  end
```

Controller'a sızmış bir SQL örneği:

```ts
// ❌ Tablo adı, kolon adları, soft-delete kuralı controller'da.
app.get('/users/:id', async (req, res) => {
  const { rows } = await pool.query(
    `SELECT u.first_name, u.email_addr, a.city_name
       FROM app_users u
       LEFT JOIN user_addresses a ON a.user_id = u.user_id
      WHERE u.user_id = $1 AND u.is_deleted = false`,
    [req.params.id],
  );
  res.json(rows[0]);
});
// Tablo adı, soft-delete kuralı veya veritabanı değişirse
// bu controller (ve bunun gibi onlarcası) değişir.
```

```ts
// ✅ Veritabanı bilgisi data-access katmanında.
app.get('/users/:id', async (req, res) => {
  const user = await userService.getById(req.params.id);
  res.json(toUserResponse(user)); // formatter: sadece gerekli alanlar
});

// user.repository.ts — SQL bilgisi sadece burada
export async function findUserById(id: string): Promise<User | null> {
  const { rows } = await pool.query<UserRow>(
    `SELECT first_name, email_addr FROM app_users
      WHERE user_id = $1 AND is_deleted = false`,
    [id],
  );
  return rows[0] ? toUser(rows[0]) : null;
}
```

Burada `is_deleted = false` kuralı özellikle önemli: bu bir iş kuralıdır ve sızdığında, bir yerde unutulması silinmiş kullanıcıların görünmesi demektir. Tek yerde durduğunda unutulamaz.

### Zamansal ayrıştırma (temporal decomposition)

Kitabın en öğretici kırmızı bayraklarından biri. Kodu **olayların gerçekleşme sırasına** göre bölmek, sezgisel olarak doğru görünür: "önce dosya okunur, sonra değiştirilir, sonra yazılır; o hâlde üç sınıf yapayım." Ama okuma ve yazma aynı dosya formatını bilmek zorundadır. Sıraya göre bölünce format bilgisi iki yere sızar.

Ousterhout'un önerisi: modül tasarlarken **zaman sırasına değil, her işin hangi bilgiye ihtiyaç duyduğuna** bak. Aynı bilgiyi kullanan işler aynı modülde olmalıdır.

```ts
// ❌ Zamansal ayrıştırma: format bilgisi (key=value, \n) iki yerde
// config-reader.ts
export async function readConfig(path: string) {
  const text = await readFile(path, 'utf8');
  return Object.fromEntries(text.split('\n').map((l) => l.split('=')));
}
// config-writer.ts
export async function writeConfig(path: string, c: Record<string, string>) {
  const text = Object.entries(c).map(([k, v]) => `${k}=${v}`).join('\n');
  await writeFile(path, text);
}
```

Bu kodda ayrıca bir bug var: değerin içinde `=` geçerse (`url=https://x.com?a=b`) `split('=')` değeri böler. Format bilgisi iki yerde olduğu için bu bug'ı iki yerde düzeltmen gerekir. Biri unutulursa okuma ve yazma birbirini bozar.

```ts
// ✅ Format bilgisi tek modülde
import { readFile, writeFile } from 'node:fs/promises';

export class KeyValueFile {
  constructor(private readonly path: string) {}

  async read(): Promise<Map<string, string>> {
    const text = await readFile(this.path, 'utf8');
    return parse(text);
  }

  async write(entries: Map<string, string>): Promise<void> {
    await writeFile(this.path, serialize(entries));
  }
}

// Format kararı sadece bu iki fonksiyonda.
function parse(text: string): Map<string, string> {
  const out = new Map<string, string>();
  for (const line of text.split('\n')) {
    const i = line.indexOf('='); // ilk '=': değer '=' içerebilir
    if (i <= 0) continue; // boş ya da bozuk satırı atla
    out.set(line.slice(0, i).trim(), line.slice(i + 1).trim());
  }
  return out;
}

function serialize(entries: Map<string, string>): string {
  return [...entries].map(([k, v]) => `${k}=${v}`).join('\n');
}
```

### Aşırı açıklık (overexposure)

Bir interface, kullanıcıları nadiren kullanılan özellikleri öğrenmeye zorluyorsa bilişsel yük artar. Kitap bunun için Java I/O örneğine ve HTTP sunucusu projelerine döner: iyi bir interface, kullanıcının çoğu zaman düşünmesine gerek olmayan şeyler için **akıllı varsayılan değerler** sunar.

```ts
// ❌ Her çağıran her ayarı bilmek zorunda
await http.request(url, {
  method: 'GET', timeoutMs: 5000, retries: 2, keepAlive: true,
  maxSockets: 50, decompress: true, followRedirects: true,
});

// ✅ Yaygın durum basit; özel durum için ayar hâlâ mümkün
await http.get(url);
await http.get(url, { timeoutMs: 30_000 }); // nadir: yavaş bir rapor
```

### Interface üzerinden sızıntı

```ts
// ❌ Çağıran B-tree olduğunu bilmek zorunda
interface BTreeIndex {
  insertNode(key: string, value: Buffer, leafLevel: number): void;
  rebalanceAfterInsert(nodeId: number): void;
  splitNode(nodeId: number): void;
}

// ✅ Veri yapısı gizli: B-tree, LSM-tree ya da hash olabilir
interface KeyValueIndex {
  put(key: string, value: Buffer): Promise<void>;
  get(key: string): Promise<Buffer | undefined>;
  delete(key: string): Promise<void>;
}
```

İlk interface'te "ekledikten sonra rebalance çağır" kuralı informal interface'in parçasıdır. Unutulursa ağaç bozulur ve derleyici bunu yakalayamaz.

### Sınıf içinde bilgi gizleme

Bilgi gizleme sadece modüller arası bir konu değildir. Bir sınıfın içinde de aynı fikir geçerlidir: özel metotları, her biri bir bilgiyi kapsülleyecek şekilde tasarlamak ve bir alanın (instance variable) kullanıldığı yer sayısını azaltmak. Bir alana sınıfın her yerinden doğrudan dokunuluyorsa, o alanın anlamı değiştiğinde bütün sınıf değişir.

### Aşırıya kaçmamak

Bilgi gizleme, **modül dışında gerçekten gerekmeyen** bilgiyi gizlemek demektir. Dışarıdakilerin ihtiyaç duyduğu bir bilgiyi saklamak yanlış soyutlama üretir. Örneğin bir cache modülü, çağıranın performans ayarı yapabilmesi gereken bir sistemde kapasite parametresini tamamen gizlerse, sorunu çözmek yerine çağıranı çaresiz bırakır. Soru her zaman aynıdır: **bu bilgi modülün dışında gerçekten gerekli mi?**

### Kontrol sorusu

> "Bu modülü kullanan biri, modülün içinde ne olduğunu bilmek zorunda mı?"
>
> - Evet ise: bilgi sızıyor. Hangi kararın sızdığını bul ve onu tek bir modüle topla.
> - Hayır ise: bilgi iyi gizlenmiş.

---

## 6. Genel amaçlı modüller daha derindir

### Özel amaçlı mı, genel amaçlı mı?

Yeni bir modül tasarlarken iki uç arasında seçim yaparsın:

- **Özel amaçlı (special-purpose):** Sadece bugünkü ihtiyacı karşılar. YAGNI ("ihtiyacın olmayacak") düşüncesiyle uyumludur.
- **Genel amaçlı (general-purpose):** Gelecekte farklı kullanımları da kapsayacak şekilde tasarlanır.

Ousterhout'un önerisi ortada bir yerdir: **biraz genel amaçlı (somewhat general-purpose)**. Modülün işlevselliği bugünkü ihtiyacı karşılar, ama **interface'i** o ihtiyaca özgü olmayacak kadar genel tasarlanır. Bu ayrım önemli: genelleştirilen şey özellik listesi değil, interface'tir. Bugün kullanılmayacak özellikleri yazmazsın; yazdığın özelliklerin interface'ini ise tek bir kullanım senaryosuna bağlamazsın.

Yazar bu konuda fikrini zamanla güçlendirdi. Kitabın 2021'deki 2. baskısında bu bölüm yeniden yazılıp genişletildi; Ousterhout'un kendi açıklamasına göre genel amaçlı yaklaşımların önemi ilk baskıdan sonra ona daha da net görünmüştü.

### Kitabın örneği: metin editörü

CS 190 öğrencilerinden biri bir GUI metin editörü yazarken, metni tutan sınıfı kullanıcı arayüzündeki işlemlere göre tasarlamıştı. Benzer bir tasarımın TypeScript karşılığı:

```ts
// ❌ Özel amaçlı: her UI işlemi için ayrı metot
interface TextSpecial {
  backspace(cursor: Position): void; // imlecin solundaki karakteri sil
  delete(cursor: Position): void; // imlecin sağındaki karakteri sil
  deleteSelection(sel: Selection): void;
}
```

Bu tasarımda metin sınıfı kullanıcı arayüzünün ayrıntılarını bilir: "backspace" ne demek, "selection" nedir. Yeni bir UI işlemi (örneğin "kelimeyi sil") her eklendiğinde metin sınıfı da değişir. Bu bir bilgi sızıntısıdır: UI bilgisi metin sınıfına sızmıştır.

Daha genel bir interface:

```ts
// ✅ Biraz genel amaçlı: metin sadece metni bilir
interface Text {
  insert(at: Position, text: string): void;
  delete(start: Position, end: Position): void;
  /** Bir konumu n karakter kaydırır; negatif n geri gider. */
  changePosition(pos: Position, n: number): Position;
}
```

UI işlemleri artık UI katmanında, genel metotlarla tek satırda yazılır:

```ts
// UI katmanı: "backspace" bilgisi burada
function onBackspace(text: Text, cursor: Position): void {
  text.delete(text.changePosition(cursor, -1), cursor);
}

function onDeleteSelection(text: Text, sel: Selection): void {
  text.delete(sel.start, sel.end);
}
```

```mermaid
flowchart TB
  subgraph UI["UI katmanı: özel amaçlı"]
    B["backspace"]
    D["delete tuşu"]
    S["seçimi sil"]
    W["kelimeyi sil (yeni)"]
  end
  subgraph TXT["Metin sınıfı: genel amaçlı"]
    I["insert(at, text)"]
    DEL["delete(start, end)"]
    CP["changePosition(pos, n)"]
  end
  B --> DEL
  B --> CP
  D --> DEL
  S --> DEL
  W --> DEL
  W --> CP
```

Genel interface daha az metot içerir ama daha çok iş görür: yani daha **derindir**. Bölümün başlığı da bunu söyler.

### Doğru dengeyi bulmak için üç soru

Kitap bu kararı vermek için üç soru önerir:

1. **Bugünkü bütün ihtiyaçlarımı karşılayan en basit interface nedir?** Metot sayısını azaltırken her metodun karmaşıklaşmadığından emin ol.
2. **Bu metot kaç farklı durumda kullanılacak?** Sadece tek bir kullanım için tasarlanmış bir metot (örneğin `backspace`) genellikle çok özel bir işarettir.
3. **Bu API bugünkü ihtiyaçlarım için kullanımı kolay mı?** Genelleştirirken bugünkü kullanımı zorlaştırıyorsan çok ileri gitmişsindir. Örneğin metin sınıfı sadece tek karakter ekleme/silme sunsaydı, bir aralığı silmek için döngü yazmak gerekirdi; bu fazla genelleştirmedir.

### Özel kodu yukarı (ya da aşağı) it

Hiçbir sistem tamamen genel amaçlı kodla yazılamaz; bir yerde mutlaka özel durumlar vardır. Önemli olan, özel kodu genel kodla **karıştırmamaktır.** Metin editörü örneğinde özel kod (backspace, kelime silme) yukarıya, UI katmanına itildi. Bazen de tersi doğrudur: aygıt sürücüleri gibi özel kod, genel bir interface'in **altına** itilir. İşletim sistemi her aygıt için ayrı kod içerir, ama bunlar aynı interface'i uygular ve üst katmanlar farkı görmez.

### Bir e-posta örneği

```ts
// ❌ Çok özel: her e-posta türü için yeni fonksiyon
async function sendWelcomeEmail(user: User): Promise<void> { /* ... */ }
async function sendPasswordResetEmail(user: User): Promise<void> {}
async function sendOrderConfirmationEmail(order: Order): Promise<void> {}

// ❌ Çok genel: bugün sadece e-posta gönderiyorsun
interface UniversalMessenger {
  send(
    channel: 'email' | 'sms' | 'push' | 'whatsapp',
    template: string,
    vars: Record<string, unknown>,
    opts?: { schedule?: Date; abTest?: string; priority?: number },
  ): Promise<void>;
}

// ✅ Biraz genel amaçlı: e-postayı bilir, içeriği bilmez
export interface Mailer {
  send(msg: {
    to: string;
    subject: string;
    text: string;
    html?: string;
  }): Promise<void>;
}
```

`Mailer` hangi tür e-posta gönderildiğini bilmez; hoş geldin e-postası da şifre sıfırlama e-postası da aynı metodu kullanır. SMS'i ise bilmez, çünkü bugün ihtiyaç yok. Implementation'ın SMTP sunucusuna yaptığı çağrının bir timeout'u olmalı ve hangi hataların tekrar denenebileceğini (geçici bağlantı hatası) ve hangilerinin kalıcı olduğunu (geçersiz adres) ayırmalıdır. Bunlar interface'te görünmez; derin modülün içindeki karmaşıklıktır.

---

## 7. Farklı katman, farklı soyutlama

### Her katman yeni bir soyutlama sunmalı

İyi tasarlanmış sistemlerde her katman, üstündeki ve altındaki katmandan **farklı bir soyutlama** sunar. Kitabın örneği dosya sistemidir: en üstte uygulama değişken boyutlu bir byte dizisi olarak dosya görür; bir alt katman sabit boyutlu disk bloklarını cache'ler; en altta aygıt sürücüsü blokları fiziksel olarak taşır. Her katman farklı bir "dil" konuşur.

Bir web servisi için benzer bir tablo:

| Katman | Konuştuğu dil | Gizlediği karar |
|---|---|---|
| Route / controller | HTTP: istek, durum kodu, header | HTTP'nin kendisi |
| Service | İş kavramları: sipariş, ödeme, indirim | İş kuralları ve akış |
| Data-access | Kayıt, sorgu, index | Veritabanı türü, şema, sorgu dili |

İki komşu katman aynı soyutlamayı sunuyorsa, ikisinden biri muhtemelen gereksizdir.

### Pass-through metotlar

Bir metodun yaptığı tek iş, aldığı parametreleri **aynı ya da çok benzer imzaya sahip** başka bir metoda iletmekse, buna **pass-through method** denir. Bu bir kırmızı bayraktır: sınıflar arasında sorumluluk ayrımının karıştığını gösterir.

```ts
// ❌ İki katman hiçbir şey eklemiyor
class UserController {
  constructor(private readonly svc: UserService) {}
  getUser(id: string) { return this.svc.getUser(id); }
}

class UserService {
  constructor(private readonly repo: UserRepository) {}
  getUser(id: string) { return this.repo.getUser(id); }
}

class UserRepository {
  getUser(id: string) { /* asıl iş burada */ }
}
```

```mermaid
sequenceDiagram
  participant C as Controller
  participant S as Service
  participant R as Repository
  participant DB as Veritabanı
  C->>S: getUser(id)
  Note over S: hiçbir şey eklemiyor
  S->>R: getUser(id)
  R->>DB: sorgu
  DB-->>R: satır
  R-->>S: User
  S-->>C: User
```

Pass-through metotlar sığdır: interface eklerler, işlevsellik eklemezler. Ayrıca iki sınıf arasında gizli bir bağımlılık yaratırlar; alt metodun imzası değişince üst metot da değişmek zorundadır.

### Pass-through metotları düzeltmenin üç yolu

```mermaid
flowchart TD
  P["Pass-through metot var"] --> A["1 - Alt sınıfı doğrudan aç<br/>çağıran alt katmanı kullansın"]
  P --> B["2 - Sorumluluğu yeniden dağıt<br/>üst katmana gerçek iş ver"]
  P --> C["3 - Sınıfları birleştir<br/>ayrım bir şey gizlemiyorsa"]
```

İkinci seçenek çoğu zaman en doğal olanıdır. Service katmanı gerçekten bir iş yapıyorsa pass-through olmaktan çıkar:

```ts
// ✅ Service artık kendi soyutlamasını sunuyor
class UserService {
  constructor(private readonly repo: UserRepository) {}

  async getVisibleProfile(id: string, viewer: Caller): Promise<Profile> {
    const user = await this.repo.findById(id);
    if (!user) throw new NotFoundError('USER_NOT_FOUND');
    if (user.blockedIds.includes(viewer.id)) {
      throw new ForbiddenError('BLOCKED');
    }
    return toProfile(user, { includeEmail: viewer.id === id });
  }
}
```

Artık controller "HTTP isteğini anla", service "kim kimin profilini görebilir" kuralını, repository "veriyi nereden okursun" bilgisini taşıyor.

**Takım kuralıyla çatışma olursa:** Birçok ekip, route → controller → service → data-access gibi sabit bir katman düzeni kullanır. Basit bir CRUD uç noktasında service metodu gerçekten pass-through olabilir. Burada iki ilke yarışır: pass-through'dan kaçınmak ve tutarlılık ([Bölüm 14](#14-mevcut-kodu-değiştirmek-ve-tutarlılık)). Tutarlılık, okuyanın "bu uç nokta neden farklı?" diye düşünmesini önlediği için çoğu zaman ağır basar. Yine de bu durumda pass-through metotların çoğalması bir sinyaldir: katman gerçekten bir şey gizliyor mu, yoksa sadece alışkanlıkla mı var?

### Ne zaman aynı imza kabul edilebilir?

Her aynı imzalı metot pass-through değildir. Önemli olan, her metodun **kendi başına anlamlı bir işlev** sunmasıdır:

- **Dispatcher:** Bir HTTP sunucusunda gelen isteği URL'e göre doğru handler'a yönlendiren fonksiyon, handler'larla aynı imzaya sahip olabilir. Ama "hangi handler?" kararını verir; gerçek bir iş yapar.
- **Aynı interface'in birden fazla implementation'ı:** Farklı disk sürücüleri aynı interface'i uygular. Bu, bilgiyi azaltır: kullanıcı tek bir interface öğrenir.

### Decorator'lar

Decorator (sarmalayıcı) bir nesneyi alıp onun interface'ini aynen sunar ve küçük bir şey ekler. Kitap decorator'ların sık sık sığ kaldığını söyler: küçük bir işlev için büyük miktarda tekrar eden kod üretirler. Bir decorator yazmadan önce sorulacak sorular:

- Bu işlevi doğrudan alttaki sınıfa ekleyebilir miyim? (Özellikle yaygın bir ihtiyaçsa.)
- Bu işlevi kullanım yerine (çağırana) koyabilir miyim?
- Var olan başka bir decorator ile birleştirebilir miyim?
- Bu işlev gerçekten alttaki sınıfa bağlı mı, yoksa bağımsız bir modül mü olmalı?

Java I/O'daki `BufferedInputStream` kitaptaki örnektir: buffering herkesin istediği bir işlevdi, ayrı bir decorator yerine varsayılan davranış olmalıydı.

### Interface ile implementation farklı olmalı

Bir sınıfın interface'i ile içindeki temsil (representation) farklı olmalıdır. Kitaptaki örnek yine metin editörüdür: metin içeride satırlar dizisi olarak saklansa bile, interface'in satır yerine karakter konumlarıyla çalışması kullanıcıyı satır bölme ayrıntılarından kurtarabilir. Interface içerideki veri yapısının birebir aynası ise, sınıf muhtemelen sığdır.

### Pass-through değişkenler

Pass-through metodun bir benzeri de **pass-through değişkendir**: bir değer, kendisini hiç kullanmayan bir dizi metottan geçerek sadece en alttaki metoda ulaşır.

```ts
// ❌ requestId dört katmandan geçiyor, sadece en altta kullanılıyor
async function handle(requestId: string, body: Body) {
  await placeOrder(requestId, body);
}
async function placeOrder(requestId: string, body: Body) {
  await validate(requestId, body);
}
async function validate(requestId: string, body: Body) {
  log.info({ requestId }, 'validating'); // tek kullanım burada
}
```

Bu değişkenleri eklemek de çıkarmak da can sıkıcıdır: en alta yeni bir bilgi gerektiğinde aradaki her imza değişir. Kitap üç seçenek tartışır: değeri zaten paylaşılan bir nesneye koymak, global değişken (test ve birden fazla örnek çalıştırmayı bozar, önerilmez), ya da bir **context nesnesi**. Ousterhout context nesnesini tercih eder ama ideal olmadığını da söyler: context zamanla her şeyin konduğu bir çekmeceye dönüşebilir ve hangi metodun context'ten neyi kullandığı görünmez olur.

Node.js'te request başına context için yerleşik bir araç vardır: `AsyncLocalStorage`. Request ID, çağıran servis (`x-caller-service`) gibi her log satırında olması gereken bilgiler için uygundur:

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

type RequestContext = { requestId: string; caller: string };
export const requestContext = new AsyncLocalStorage<RequestContext>();

// Middleware: her istek kendi context'iyle çalışır
app.use((req, _res, next) => {
  const ctx = {
    requestId: req.get('x-request-id') ?? randomUUID(),
    caller: req.get('x-caller-service') ?? 'unknown',
  };
  requestContext.run(ctx, next);
});

// Herhangi bir derinlikte, parametre taşımadan:
export function logInfo(msg: string, extra: object = {}): void {
  const ctx = requestContext.getStore();
  log.info({ ...ctx, ...extra }, msg);
}
```

Kitabın uyarısı burada da geçerli: `AsyncLocalStorage`'ı iş verisini (örneğin "hangi kullanıcının siparişi") taşımak için kullanırsan, fonksiyonların gerçek girdileri görünmez olur. Kesişen kaygılar (log, trace, çağıran kimliği) için kullan; iş mantığının girdilerini parametre olarak açıkça geçir.

---

## 8. Karmaşıklığı aşağı çek

### Fikir

Bir modülün geliştiricisi ile kullanıcıları arasında karmaşıklık bir yerde durmak zorundaysa, **modülün içinde durması** daha iyidir. Gerekçe basit bir sayı oyunudur: modül bir kez yazılır, ama onu kullanan çok sayıda yer vardır. Karmaşıklığı modülün içine almak onu bir kere çözmek, kullanıcılara bırakmak ise N kere çözmek demektir.

Kitap bunu şöyle ifade eder: modülün **basit bir interface'e** sahip olması, **basit bir implementation'a** sahip olmasından daha önemlidir.

```mermaid
flowchart LR
  subgraph UP["❌ Karmaşıklık yukarıda"]
    C1["Çağıran 1<br/>timeout + retry + auth"]
    C2["Çağıran 2<br/>timeout + retry + auth"]
    C3["Çağıran N<br/>timeout + retry + auth"]
    C1 --> F1["fetch"]
    C2 --> F1
    C3 --> F1
  end
  subgraph DOWN["✅ Karmaşıklık aşağıda"]
    D1["Çağıran 1"] --> API["ApiClient<br/>timeout, retry, auth<br/>bir kez, tek yerde"]
    D2["Çağıran 2"] --> API
    D3["Çağıran N"] --> API
  end
```

### Örnek: HTTP istemcisi

Karmaşıklık çağıranda:

```ts
// ❌ Her çağıran retry, timeout, auth mantığını tekrar ediyor
for (let attempt = 0; attempt < 3; attempt++) {
  try {
    const res = await fetch(`${BASE}/users/${id}`, {
      headers: { authorization: `Bearer ${await getToken()}` },
      signal: AbortSignal.timeout(2_000),
    });
    if (res.status === 429 || res.status >= 500) {
      await sleep(1000 * 2 ** attempt);
      continue;
    }
    return await res.json();
  } catch { /* ... */ }
}
```

Bu 15 satır her çağrıda tekrar eder, her kopyada biraz farklılaşır, ve biri mutlaka timeout'u unutur.

Karmaşıklık modülde:

```ts
import { randomInt } from 'node:crypto';
import { setTimeout as sleep } from 'node:timers/promises';

const RETRYABLE = new Set([429, 502, 503, 504]);
const BASE_MS = 100;
const CAP_MS = 2_000;

export class ApiClient {
  constructor(
    private readonly baseUrl: string,
    private readonly getToken: () => Promise<string>,
    private readonly maxAttempts = 3,
    private readonly timeoutMs = 2_000,
  ) {}

  /** GET idempotenttir; bu yüzden geçici hatalarda tekrar denenir. */
  async get<T>(path: string): Promise<T> {
    for (let attempt = 0; ; attempt++) {
      const res = await this.send('GET', path).catch((e: unknown) => e);
      if (res instanceof Response && res.ok) return (await res.json()) as T;
      const retryable = !(res instanceof Response) ||
        RETRYABLE.has(res.status);
      if (!retryable || attempt + 1 >= this.maxAttempts) {
        throw toApiError(res);
      }
      await sleep(backoff(attempt));
    }
  }

  private async send(method: string, path: string): Promise<Response> {
    return fetch(`${this.baseUrl}${path}`, {
      method,
      headers: { authorization: `Bearer ${await this.getToken()}` },
      signal: AbortSignal.timeout(this.timeoutMs), // her çağrıda timeout
    });
  }
}

/** Full jitter: üst sınır uygulandıktan sonra [0, cap) aralığında rastgele.
 *  Böylece aynı anda hata alan istemciler aynı anda tekrar denemez. */
function backoff(attempt: number): number {
  const ceiling = Math.min(CAP_MS, BASE_MS * 2 ** attempt);
  return randomInt(0, ceiling);
}
```

Kullanım:

```ts
const user = await api.get<User>(`/users/${id}`);
```

Dikkat edilecek ayrıntı: bu sınıf sadece `get` için retry yapar. `POST` gibi idempotent olmayan bir isteği körü körüne tekrar denemek, ağ hatası yanıt dönerken oluştuysa aynı siparişi iki kez oluşturabilir. Bu karar da modülün içinde verilmiştir; çağıranın bilmesi gerekmez.

### Konfigürasyon parametreleri karmaşıklığı yukarı iter

Kitabın bu bölümdeki en ilginç gözlemlerinden biri: **konfigürasyon parametreleri, karmaşıklığı aşağı çekmenin tersidir.** Bir modül "retry aralığını sen belirle" dediğinde aslında "bu kararı ben vermek istemiyorum, sen ver" demektedir. Kullanıcı çoğu zaman doğru değeri modülden daha iyi bilemez.

Ousterhout'un önerisi: bir parametre eklemeden önce sor: **kullanıcı bu değeri benden daha iyi belirleyebilir mi?** Belirleyemiyorsa, modül makul bir değeri kendisi hesaplamalıdır. Örneğin bir ağ modülü sabit bir retry aralığı istemek yerine, gözlemlediği yanıt sürelerinden makul bir aralık türetebilir. Parametre gerçekten gerekiyorsa, mantıklı bir varsayılan değer sun ki çoğu kullanıcı onu hiç düşünmesin.

### Aşırıya kaçmamak

Aşağı çekme, **modülün mevcut işlevselliğiyle ilgili** karmaşıklık için geçerlidir. Modülün sorumluluğunda olmayan bir şeyi içeri çekmek bilgi sızıntısı yaratır:

```ts
// ❌ İş kuralı HTTP istemcisine sızmış
class ApiClient2 {
  async getUser(id: string): Promise<User> {
    const user = await this.get<User>(`/users/${id}`);
    if (user.age < 18) throw new Error('reşit değil'); // burada ne işi var?
    return user;
  }
}

// ✅ İş kuralı iş katmanında
class MembershipService {
  async getAdultMember(id: string): Promise<User> {
    const user = await this.api.get<User>(`/users/${id}`);
    if (user.age < 18) throw new BusinessError('UNDERAGE');
    return user;
  }
}
```

İyi bir test: içeri çektiğin karmaşıklık modülün interface'ini basitleştiriyor mu, ve o karmaşıklık modülün zaten gizlediği bilgiyle mi ilgili? İkisine de evet diyemiyorsan, yanlış yere çekiyorsun.

---

## 9. Bir arada mı, ayrı mı?

### Temel soru

Yazılım tasarımının en temel sorularından biri: iki işlev aynı modülde mi olmalı, ayrı modüllerde mi? Sezgisel cevap "küçük parçalar daha iyi" olabilir, ama her bölme bir maliyet getirir:

- Parça sayısı arttıkça onları takip etmek zorlaşır, ve her parçanın kendi interface'i vardır.
- Parçaları birbirine bağlayan ek kod gerekebilir.
- Ayrılan parçalar arasında, ayrılmadan önce hiç olmayan bağımlılıklar doğabilir.
- Birlikte kullanılan kod ayrı yerlere düşünce, okuyan her ikisini de bulmak zorundadır.

### Birleştir, eğer...

Kitap birleştirmek için dört işaret verir:

1. **Bilgi paylaşıyorlarsa:** Örneğin aynı dosya formatını ikisi de biliyorsa ([Bölüm 5](#5-bilgi-gizleme-ve-bilgi-sızıntısı)'teki zamansal ayrıştırma).
2. **Birlikte kullanılıyorlarsa,** ve bu ilişki iki yönlüyse: biri kullanıldığında diğeri de neredeyse hep kullanılıyorsa.
3. **Kavramsal olarak örtüşüyorlarsa:** İkisini kapsayan basit bir üst kavram varsa.
4. **Birini diğerine bakmadan anlamak zorsa.**

```ts
// Her yerde bu üç satır yan yana:
const user = await fetchUser(id);
const profile = await fetchProfile(id);
const view = mergeUserAndProfile(user, profile);

// Birlikte kullanılıyorlar ve ayrı ayrı bir anlam taşımıyorlar:
const view2 = await getUserView(id);
```

Not: "birlikte kullanılıyor" ilişkisi tek yönlüyse (profil her zaman kullanıcıyla gelir ama kullanıcı sıkça tek başına kullanılır) birleştirmek doğru olmayabilir. O zaman `fetchUser` ayrı kalır, `getUserView` onu kullanır.

### Ayır, eğer...

- **Genel amaçlı kod ile özel amaçlı kod karışıyorsa.** Kitabın kuralı: genel amaçlı mekanizma ile onu belirli bir amaç için kullanan kod ayrı modüllerde olmalıdır. Örneğin bir undo mekanizması (genel: "geri alınabilir işlemlerin listesi") ile metin editörüne özgü undo işlemleri (özel: "bu karakteri geri koy") ayrı durmalıdır.
- **Bağımsız değişebiliyorlarsa** ve paylaştıkları bir bilgi yoksa.
- **Farklı soyutlama seviyelerindeyseler** (HTTP ayrıştırma ve iş kuralı gibi).

Tekrar (repetition) de bir kırmızı bayraktır: aynı kod parçası tekrar tekrar görünüyorsa, doğru soyutlama henüz bulunmamıştır. Tekrarı bir yardımcı fonksiyona çekmek genellikle iyi bir ilk adımdır, ama yardımcı fonksiyonun imzası çok fazla parametre gerektiriyorsa soyutlama henüz doğru değildir.

### Metotları bölmek ve birleştirmek

Kitap metot bölmeyi iki türe ayırır:

```mermaid
flowchart TB
  subgraph GOOD["✅ Alt görevi ayırmak"]
    P1["Ana metot"] --> C1["Alt görev metodu<br/>genel amaçlı, kendi başına anlamlı"]
    N1["Ana metodu okurken<br/>alt metodu okumana gerek yok"]
  end
  subgraph ALSO["✅ Arayüzü ikiye bölmek"]
    P2["Çok iş yapan metot"] --> A2["Metot A"]
    P2 --> B2["Metot B"]
    N2["Çağıranlar ya A'yı ya B'yi kullanır,<br/>nadiren ikisini birden"]
  end
  subgraph BAD["❌ Yapışık metotlar"]
    X["Metot X"] <--> Y["Metot Y"]
    N3["Birini anlamak için<br/>diğerini okumak zorundasın"]
  end
```

Kitaptaki temel ölçüt: **bir metodu uzunluğu yüzünden bölmek nadiren doğrudur.** Uzunluk tek başına sorun değildir; uzun bir metot basit bir interface'e sahipse ve kodu yukarıdan aşağıya kolayca okunuyorsa sorun yoktur. Bölme ancak daha temiz soyutlamalar ortaya çıkıyorsa yapılmalıdır.

Yapışık metotlara bir örnek:

```ts
// 🚩 Conjoined methods: biri diğerinin iç ayrıntısına dayanıyor
function validateInput(data: Input): void {
  if (data.type === 'premium') {
    (data as any)._premium = true; // diğer fonksiyon bunu bekliyor
  }
}

function processInput(data: Input): void {
  if ((data as any)._premium) applyPremiumDiscount(data);
}
```

`processInput`'u okuyan biri `_premium` alanının nereden geldiğini bilemez; `validateInput`'u da okumak zorundadır. İki fonksiyon aslında tek bir iş yapıyor ama yapay olarak bölünmüş. Çözüm ya birleştirmek ya da bilgiyi açık hâle getirmektir:

```ts
// ✅ Bilgi tipte görünür; gizli bir alan yok
type ValidatedInput = Input & { tier: 'premium' | 'standard' };

function validate(data: Input): ValidatedInput {
  return { ...data, tier: data.type === 'premium' ? 'premium' : 'standard' };
}

function process(data: ValidatedInput): void {
  if (data.tier === 'premium') applyPremiumDiscount(data);
}
```

İkinci sürümde `process` metodunun neye ihtiyaç duyduğu imzasında yazar. Bağımlılık hâlâ var, ama artık **apaçık**: Bölüm 2'deki "belirsizlik" ortadan kalktı.

---

## 10. Hataları tanımdan çıkar

### Exception'lar neden karmaşıklık üretir?

Kitaba göre exception handling, yazılım sistemlerindeki en büyük karmaşıklık kaynaklarından biridir. Bunun birkaç nedeni var:

- **Exception fırlatmak kolay, ele almak zordur.** Fırlatan kod tek satırdır; ele alan kod ise durumu geri almak, kısmi değişiklikleri temizlemek, tekrar denemek gibi zor işler yapmak zorundadır.
- **Hata yolu nadiren çalışır.** Nadiren çalışan kod nadiren test edilir. Bir hatayı ele alırken ikinci bir hata oluşması da sık rastlanan bir durumdur.
- **Exception'lar interface'in parçasıdır.** Bir metodun fırlatabileceği her hata, çağıranın bilmesi gereken bir şeydir; yani interface'i büyütür ve modülü sığlaştırır.
- **Savunmacı programlama** iyi niyetle başlar ama aşırıya kaçınca "ne olur ne olmaz" diye her yerden hata fırlatan, okunması zor kod üretir.

Buradan çıkan sonuç: **ele alınması gereken exception sayısını azalt.** Kitap bunun için dört teknik önerir.

```mermaid
flowchart TD
  E["Bir hata durumu var"] --> Q1{"Semantiği değiştirip<br/>hatayı yok edebilir miyim?"}
  Q1 -- Evet --> R1["1 - Tanımdan çıkar"]
  Q1 -- Hayır --> Q2{"Alt seviyede<br/>çözülebilir mi?"}
  Q2 -- Evet --> R2["2 - Maskele"]
  Q2 -- Hayır --> Q3{"Birçok hata tek yerde<br/>ele alınabilir mi?"}
  Q3 -- Evet --> R3["3 - Topla"]
  Q3 -- Hayır --> Q4{"Nadir ve<br/>kurtarılamaz mı?"}
  Q4 -- Evet --> R4["4 - Sadece çök"]
  Q4 -- Hayır --> R5["Exception'ı interface'e ekle<br/>ve belgele"]
```

### 1. Hatayı tanımdan çıkar (define errors out of existence)

En güçlü teknik: interface'in semantiğini öyle tanımla ki, hata durumu **hiç oluşmasın.**

**Kitabın örneği: Tcl `unset` komutu.** Ousterhout, Tcl'i tasarlarken var olmayan bir değişkeni silmeye çalışmayı hata olarak tanımlamıştı. Sonradan bunu tasarımındaki en büyük hatalarından biri olarak görür: geliştiriciler `unset`'i çoğu zaman "değişken kalmadığından emin ol" niyetiyle çağırıyordu ve her seferinde hatayı yakalamak zorunda kalıyorlardı. Daha iyi tanım: "`unset` sonrasında değişken yoktur." Değişken zaten yoksa, iş zaten yapılmıştır.

Node.js'in kendi API'leri bu tekniği kullanır:

```ts
import { mkdir, rm } from 'node:fs/promises';

// "Dizin yoksa oluştur" değil, "bu çağrıdan sonra dizin var".
// Dizin zaten varsa hata yok.
await mkdir('./cache/images', { recursive: true });

// "Bu çağrıdan sonra dosya yok". Dosya zaten yoksa hata yok.
await rm('./tmp/upload.part', { force: true });
```

Kendi kodunda da aynı fikir:

```ts
// ❌ Silinmiş bir şeyi silmek neden hata olsun?
async function removeFromCart(cartId: string, itemId: string) {
  const res = await carts.updateOne(
    { _id: cartId, 'items.id': itemId },
    { $pull: { items: { id: itemId } } },
  );
  if (res.matchedCount === 0) throw new NotFoundError('ITEM_NOT_IN_CART');
}

// ✅ Semantik: "bu çağrıdan sonra ürün sepette değil".
// Idempotent: kullanıcı butona iki kez basarsa da sorun yok.
async function removeFromCart2(cartId: string, itemId: string) {
  await carts.updateOne(
    { _id: cartId },
    { $pull: { items: { id: itemId } } },
  );
}
```

**Kitabın ikinci örneği: açık bir dosyayı silmek.** Windows'ta bir süreç tarafından açık tutulan dosya silinemez; kullanıcı dosyayı tutan süreci bulup kapatmak zorunda kalır. Unix ise silme işlemini kabul eder: dosya dizinden hemen kaldırılır, ama açık tutan süreçler onu okumaya devam eder; son süreç dosyayı kapattığında veri gerçekten silinir. Böylece iki taraf için de hata durumu ortadan kalkar.

**Kitabın üçüncü örneği: Java `substring`.** Java'da `"hello".substring(0, 100)` bir `StringIndexOutOfBoundsException` fırlatır. Ousterhout, aralık string'in dışına taştığında sadece örtüşen kısmı döndürmenin daha basit olacağını savunur. JavaScript'in `slice` ve `substring` metotları tam olarak böyle davranır:

```ts
'hello'.slice(0, 100); // 'hello': aralık sessizce kırpılır
'hello'.slice(10); // '': boş string, exception yok
```

Bu yaklaşımın bir bedeli vardır: bazı bug'lar sessizce geçebilir. Kitabın cevabı, aralık dışı erişimin çoğu kullanımda bir bug değil, normal bir durum olduğudur; "taşan kısmı yok say" ihtiyacı "taşınca hata ver" ihtiyacından çok daha yaygındır.

### 2. Exception maskeleme (exception masking)

Bir hata durumu sistemin alt seviyesinde tespit edilip **orada ele alınır**, üst seviyeler hiç haberdar olmaz. Kitabın örnekleri:

- **TCP:** Kaybolan paketleri protokol kendisi yeniden gönderir. Uygulama sadece biraz gecikme görür.
- **NFS:** Sunucu cevap vermediğinde istemci istekleri tekrar dener, sunucu dönünce iş devam eder. Uygulama hata görmez, sadece bekler.

```ts
// ✅ Geçici hata alt seviyede maskelenir; çağıran sadece sonucu görür.
// Yalnızca idempotent okuma için: aynı isteği tekrarlamak güvenli.
export async function readConfigValue(key: string): Promise<string> {
  for (let attempt = 0; ; attempt++) {
    try {
      return await store.get(key, { signal: AbortSignal.timeout(500) });
    } catch (err) {
      if (!isTransient(err) || attempt >= 2) throw err;
      await sleep(randomInt(0, Math.min(1_000, 100 * 2 ** attempt)));
    }
  }
}
```

Maskelemenin sınırı: alt seviye, hatayı gerçekten çözebiliyorsa maskele. Çözemiyorsa (örneğin kalıcı bir yetki hatası) gizlemek yanlış soyutlama olur.

### 3. Exception toplama (exception aggregation)

Birçok farklı exception'ı **tek bir yerde** ele almak. Kitabın örneği bir web sunucusudur: her URL handler'ı kendi parametre hatalarını ayrı ayrı ele almak yerine, eksik parametrede exception fırlatır; sunucunun en üst seviyesindeki tek bir handler hepsini yakalayıp standart bir hata yanıtı üretir.

Express 5'te bu doğal olarak çalışır; async handler'dan fırlatılan hata (reject edilen Promise) otomatik olarak hata middleware'ine iletilir:

```ts
// Handler'lar sadece mutlu yolu yazar
app.get('/users/:id', async (req, res) => {
  res.json(toUserResponse(await userService.getById(req.params.id)));
});

app.get('/orders/:id', async (req, res) => {
  res.json(toOrderResponse(await orderService.getById(req.params.id)));
});

// Bütün hatalar tek yerde, tek bir hata şemasıyla
app.use(
  (err: unknown, req: Request, res: Response, _next: NextFunction) => {
    const e = err instanceof AppError ? err : AppError.internal(err);
    if (e.status >= 500) log.error({ err, path: req.path }, e.code);
    // stack ve iç ayrıntılar istemciye gitmez
    res.status(e.status).json({
      error: { code: e.code, message: e.publicMessage },
    });
  },
);
```

Express 4'te async handler'lardan fırlatılan hatalar otomatik iletilmez; orada bir sarmalayıcı (`asyncHandler`) gerekir.

Kitap bu fikrin bir uzantısından daha söz eder: RAMCloud depolama sisteminde, nadir görülen bazı hatalar ayrı ayrı ele alınmak yerine sunucunun "çöktü" sayılmasına yükseltilir. Sistemin zaten bir çökme kurtarma (crash recovery) mekanizması olduğu için, bu nadir hatalar da aynı mekanizmayla, ek kod yazılmadan çözülür.

### 4. Sadece çök (just crash?)

Bazı hatalar o kadar nadirdir ve ele alınması o kadar zordur ki, en basit çözüm programı bir hata mesajıyla durdurmaktır. Kitabın örneği bellek tükenmesidir: `malloc` başarısız olduğunda anlamlı bir kurtarma yolu çoğu zaman yoktur. Node.js dünyasından bir karşılık: uygulama açılışta zorunlu bir ortam değişkenini bulamazsa, yarım yamalak çalışmak yerine hemen çıkmalıdır.

```ts
// Açılışta: eksik zorunlu ayar varsa hemen ve açıkça dur.
function requireEnv(name: string): string {
  const v = process.env[name];
  if (!v) {
    console.error(`missing required env: ${name}`);
    process.exit(1);
  }
  return v;
}
```

Bu yaklaşım her yerde uygun değildir: kullanıcı verisini işleyen bir istek handler'ında tek bir bozuk istek yüzünden bütün sunucuyu çökertmek yanlıştır. Ölçüt, hatanın **nadir** ve **anlamlı biçimde kurtarılamaz** olmasıdır.

### Özel durumları da tanımdan çıkar

Aynı fikir exception'lar dışındaki özel durumlar için de geçerlidir. Kitabın örneği yine metin editörüdür: "seçim var mı, yok mu?" durumu her yerde `if` gerektiriyordu. Çözüm: her zaman bir seçim vardır, sadece bazen boştur (başı ve sonu aynı konumdadır). Böylece seçimle ilgili kodun çoğu özel durum kontrolü olmadan yazılabilir.

```ts
// ❌ Her yerde "seçim var mı?" kontrolü
if (selection !== null) text.delete(selection.start, selection.end);

// ✅ Seçim her zaman var; boş seçimi silmek hiçbir şey yapmaz
text.delete(selection.start, selection.end);
```

### Aşırıya kaçmamak

Hatayı tanımdan çıkarmak, **dışarıdakilerin bilmesi gerekmeyen** hatalar için doğrudur. Kitabın uyarısı: bir ağ modülü bütün ağ hatalarını maskeleyip uygulamaya hiçbir şey söylemezse, uygulama bir mesajın kaybolup kaybolmadığını bilemez. Bu bilgiye ihtiyacı olan bir uygulama için bu yanlış soyutlamadır. Ödeme işlemi zaman aşımına uğradıysa, "başarılı" ya da "başarısız" diye tahmin etmek yerine bunu "sonucu belirsiz" olarak açıkça bildirmek gerekir.

### Özet

| Teknik | Fikir | Örnek |
|---|---|---|
| Tanımdan çıkar | Semantiği, hata oluşmayacak şekilde tanımla | `mkdir recursive`, `rm force`, `slice` |
| Maskele | Alt seviyede çöz, yukarı iletme | TCP yeniden gönderim, idempotent retry |
| Topla | Birçok hatayı tek yerde ele al | Hata middleware'i |
| Çök | Nadir ve kurtarılamaz hatada dur | Eksik zorunlu ayar, bellek tükenmesi |

---

## 11. Tasarımı iki kez yap

### Design it twice

Önemli bir tasarım kararı verirken ilk aklına gelen fikirle yetinme; **birbirinden belirgin biçimde farklı en az iki alternatif** düşün ve karşılaştır. Bu bir sınıfın interface'i için de, bir sistemin modüllere bölünmesi için de geçerlidir.

Kitaptaki örnek yine metin editörüdür. Metni tutan sınıfın interface'i için üç farklı yaklaşım düşünülebilir:

1. **Satır tabanlı:** Satırları ekleyen, silen, değiştiren metotlar.
2. **Karakter tabanlı:** Tek karakter ekleyen ve silen metotlar.
3. **Aralık (string) tabanlı:** Herhangi bir konuma bir string ekleyen, herhangi bir aralığı silen metotlar.

Satır tabanlı yaklaşım, satır içindeki ve satırlar arası değişikliklerde çağıranı zorlar; karakter tabanlı yaklaşım, büyük değişikliklerde döngü gerektirir ve yavaştır. Aralık tabanlı yaklaşım üçü arasında en basit kullanımı sunar ve [Bölüm 6](#6-genel-amaçlı-modüller-daha-derindir)'daki tasarıma götürür. Bu sonuca ancak alternatifleri yan yana koyunca ulaşılır.

### Modern bir örnek: kullanıcı bildirimleri

```text
Görev: kullanıcıya yeni bildirimleri anlık göster.

A) Polling: istemci her N saniyede sunucuya sorar.
B) WebSocket: çift yönlü, kalıcı bağlantı.
C) Server-Sent Events (SSE): sunucudan istemciye tek yönlü akış.
```

| | Polling | WebSocket | SSE |
|---|---|---|---|
| Uygulama basitliği | En basit | En karmaşık | Orta |
| Gecikme | N saniyeye kadar | Anlık | Anlık |
| Yön | İstemci sorar | İki yönlü | Sunucudan istemciye |
| Sunucu tarafı | Stateless, kolay ölçeklenir | Kalıcı bağlantılar, bağlantı durumu tutulur | Kalıcı bağlantılar, ama düz HTTP |
| Proxy / load balancer uyumu | Sorunsuz | Upgrade desteği gerekir | Çoğunlukla sorunsuz, buffering kapatılmalı |

Bu tabloda "en iyi" diye bir şey yok; bağlama göre değişir. Bildirimler sadece sunucudan istemciye akıyorsa SSE dengeli bir seçimdir. Kullanıcı sayısı az ve birkaç saniyelik gecikme kabul edilebiliyorsa polling en az bakım gerektiren çözüm olabilir. İki yönlü, düşük gecikmeli bir etkileşim (sohbet, ortak düzenleme) varsa WebSocket'in karmaşıklığı karşılığını verir. Önemli olan, bu karşılaştırmayı **karar vermeden önce** yapmaktır.

Bazen karşılaştırma, hiçbir alternatifin tam iyi olmadığını gösterir ve iki fikrin özelliklerini birleştiren üçüncü bir tasarım ortaya çıkar. Bu da tekniğin kazançlarından biridir.

### Neden zor gelir?

Ousterhout, bu alışkanlığın özellikle çok yetenekli kişiler için zor olduğunu gözlemler: okul ve iş hayatı boyunca ilk fikirleri genellikle yeterince iyi olmuştur, bu yüzden alternatif aramak gereksiz gelir. Ama büyük sistemlerde ilk fikir nadiren en iyisidir. Tasarımı iki kez yapmak çoğu zaman toplam sürenin küçük bir kısmını alır (bir sınıf için belki bir iki saat), ama yanlış bir interface'in yıllarca taşınmasını engeller.

```mermaid
flowchart LR
  A["Problem"] --> B["Alternatif 1"]
  A --> C["Alternatif 2"]
  A --> D["Alternatif 3"]
  B --> E["Karşılaştır:<br/>interface basitliği,<br/>genel amaçlılık,<br/>performans"]
  C --> E
  D --> E
  E --> F["Seç ya da birleştir"]
```

Karşılaştırırken bakılacaklar: hangisinin interface'i daha basit? Hangisi daha genel amaçlı? Hangisi daha verimli bir implementation'a izin verir? Hangisi daha az bilgi sızdırır?

---

## 12. Yorumlar: neden ve nasıl

Kitap yorumlara dört bölüm ayırır (12, 13, 15 ve 16). Bu, kitabın Clean Code'dan en belirgin ayrıldığı yerdir.

### Yorum yazmamanın dört bahanesi

Ousterhout, geliştiricilerin yorum yazmamak için öne sürdüğü dört gerekçeyi tek tek ele alır:

| Bahane | Kitabın cevabı |
|---|---|
| "İyi kod kendini belgeler." | Adlar ve tipler çok şey anlatır, ama bir tasarımın **neden** böyle olduğunu, bir metodun hangi koşulda ne döndüğünü, bir değerin birimini anlatamaz. Kitaba göre kodun her şeyi tek başına anlatabileceği fikri bir yanılgıdır. |
| "Yorum yazacak zamanım yok." | İyi yorumlar yazmak toplam geliştirme süresinin küçük bir kısmını alır ve kodu okuyan herkesin zamanını kurtarır. Bu, Bölüm 3'teki stratejik yatırımın bir parçasıdır. |
| "Yorumlar eskir ve yanıltıcı olur." | Eskime gerçek bir risktir ama yönetilebilir: yorumu kodun yanında tut, aynı bilgiyi birden fazla yere yazma, code review'da yorumları da kontrol et. |
| "Gördüğüm yorumlar işe yaramıyordu." | Kötü yorum yazmak mümkündür; çözüm iyi yorum yazmayı öğrenmektir. |

### Yorum neden gereklidir?

Kitabın temel argümanı şudur: bir geliştiricinin aklındaki tasarım bilgisinin önemli bir kısmı **kodla ifade edilemez.** Kod, makinenin ne yapacağını anlatır. Ama şunları anlatamaz:

- Bir metodun **interface'i**: hangi koşulda ne döner, neyi garanti eder, hangi yan etkileri vardır.
- Bir değerin **anlamı**: birim (ms mi s mi?), aralık (dahil mi hariç mi?), `null` ne demek.
- Bir kararın **gerekçesi**: neden bu algoritma, neden bu sayı.

Ve en önemlisi: **soyutlama yorum olmadan çalışmaz.** Bir modülün amacı, kullanıcının içini okumadan onu kullanabilmesidir. İçini okumadan kullanabilmek için interface'in bir yerde anlatılmış olması gerekir. Sadece fonksiyon imzası çoğu zaman yetmez.

```ts
// Kod "ne" yaptığını söylüyor, ama neden?
if (retryCount > 3) {
  await sleep(30_000);
}

// Yorumla:
// Sağlayıcı, 3 ardışık başarısız denemeden sonra hesabı 30 saniye
// kilitliyor (sağlayıcının rate limit belgesinde yazıyor). Daha erken
// denemek kilidi uzatıyor, o yüzden tam 30 saniye bekliyoruz.
if (retryCount > 3) {
  await sleep(30_000);
}
```

### Yorumlar koddan apaçık olmayanı anlatmalı

Bölüm 13'ün ana kuralı: **yorum, koddan apaçık olmayan şeyleri anlatmalıdır.** Bu kuralın birkaç sonucu var.

**Kodu tekrar etme.** Yorumu okuyup "bunu koddan zaten anlıyordum" diyorsan, yorum değer katmıyordur.

```ts
// ❌ Kodu tekrar ediyor
i++; // i'yi artır

// ❌ Adı tekrar ediyor, farklı kelime kullanmıyor
/** Normalized resource names. */
normalizedResourceNames: string[];
```

**Adda geçen kelimeleri kullanma.** Yorum, adın kapsamadığı bilgiyi eklemelidir. Kitabın önerisi: yorumda değişkenin adındaki kelimeleri tekrar kullanmak yerine farklı kelimelerle ek bilgi ver.

```ts
// ✅ Ad ne olduğunu, yorum neyi kapsadığını söylüyor
/**
 * Bu isteğin yanıtında yer alacak dosyaların yolları; küçük harfe
 * çevrilmiş ve baştaki '/' kaldırılmış. Aynı yol iki kez olmaz.
 */
normalizedResourceNames: string[];
```

### Daha alt seviye: kesinlik (precision)

Bazı yorumlar koddan **daha ayrıntılı** bilgi verir. Bunlar özellikle değişken ve alan tanımlarında önemlidir. Sorulacak sorular:

- Birimi ne? (`timeout` saniye mi, milisaniye mi?)
- Sınırlar dahil mi, hariç mi?
- `null` ya da `undefined` ne anlama geliyor?
- Bir kaynak ayrılıyorsa, kim serbest bırakıyor?
- Değer için her zaman geçerli olan bir kural (invariant) var mı?

```ts
interface RateLimiterOptions {
  /** Pencere başına izin verilen istek sayısı. 0 olamaz. */
  limit: number;
  /** Pencere uzunluğu, milisaniye. Pencere kayan değil, sabittir:
   *  saat başlarında sıfırlanır. */
  windowMs: number;
  /** undefined ise limit IP başına değil global uygulanır. */
  keyOf?: (req: Request) => string;
}
```

### Daha üst seviye: sezgi (intuition)

Diğer bazı yorumlar koddan **daha soyut** bilgi verir: bir kod bloğunun genel olarak ne yaptığını ve neden yaptığını. Bunlar kodu okuyan birinin "ağaçlar yerine ormanı" görmesini sağlar.

```ts
async function rebalance(shards: Shard[]): Promise<Move[]> {
  // En yüklü shard'dan en boş shard'a, yük farkı eşiğin altına inene
  // kadar parça taşıyoruz (greedy). Tam optimal dağılım bir bin packing
  // problemi ve shard sayısı arttıkça hesaplaması pahalılaşıyor; burada
  // amacımız optimal değil, "yeterince dengeli" bir sonuca hızla ulaşmak.
  const byLoad = shards.toSorted((a, b) => b.load - a.load);
  // ...
}
```

`toSorted` (Node 20+) giriş dizisini değiştirmez; `sort` değiştirirdi ve çağıranın dizisini habersizce bozmak bir unknown unknown yaratırdı.

### Yorum türleri

Kitap dört tür yorum tarif eder:

```mermaid
flowchart TB
  Y["Yorum türleri"] --> I["Interface yorumu<br/>sınıf ve metodun ne yaptığı,<br/>nasıl kullanılacağı"]
  Y --> D["Veri yapısı üyesi yorumu<br/>alanın anlamı, birimi, kuralları"]
  Y --> M["Implementation yorumu<br/>kodun içinde ne ve neden"]
  Y --> X["Modüller arası yorum<br/>sınırları aşan bağımlılıklar"]
  I --> P["En önemlisi"]
```

**1. Interface yorumu.** En önemli türdür. Bir metodun interface yorumu şunları içermelidir: çağıranın gözünden davranışı, her parametrenin ve dönüş değerinin anlamı, yan etkiler, fırlatabileceği hatalar, çağırmadan önce sağlanması gereken koşullar.

```ts
/**
 * Kullanıcı için uygulanabilecek en yüksek tek indirimi döner.
 * İndirimler birleştirilmez; kupon, üyelik ve kampanya
 * indirimlerinden en yükseği seçilir.
 *
 * @returns 0 ile 1 arası oran (0.2 = %20). İndirim yoksa 0.
 * @throws NotFoundError kullanıcı yoksa.
 */
export async function bestDiscount(
  userId: string,
  items: readonly CartItem[],
): Promise<number> { /* ... */ }
```

Bu yorumu okuyan biri fonksiyonun içine bakmadan onu doğru kullanabilir. Bu, modülün derin olmasının ön koşuludur.

Kitabın önemli bir uyarısı: **interface yorumu implementation ayrıntısı içermemeli.** Interface yorumunda "bunu yapmak için önce şu tabloya bakar, sonra şu hash'i hesaplar" gibi şeyler yazıyorsan, iki ihtimal var: ya yorum gereksiz ayrıntı içeriyor, ya da modül o kadar sığ ki kullanıcının içini bilmesi gerekiyor. Kitap bunu bir kırmızı bayrak sayar: **implementation documentation contaminates interface.**

**2. Veri yapısı üyesi yorumu.** Bir sınıfın alanlarının anlamını anlatır. Yukarıdaki "kesinlik" örnekleri bu türdendir.

**3. Implementation yorumu.** Metodun içinde, kodun ne yaptığını üst seviyede anlatan ve neden böyle yapıldığını açıklayan yorumlar. Döngülerin ve uzun blokların başına konduğunda en faydalıdır. "Nasıl" anlatmaya gerek yoktur; kod onu zaten söylüyor.

**4. Modüller arası (cross-module) yorum.** Bazı tasarım kararları birden fazla modülü ilgilendirir; doğal olarak tek bir yere ait değildir. Örneğin yeni bir mesaj türü eklemek üç farklı dosyada değişiklik gerektiriyorsa. Kitap bu tür bilgiyi, ilgili her yere kopyalamak yerine merkezi bir **tasarım notları** dosyasında tutmayı ve kodda oraya kısa bir referans vermeyi önerir.

```ts
// Yeni bir event türü eklerken: docs/design-notes.md#event-turleri
// (şema, consumer ve DLQ eşleşmesi orada listeleniyor)
export const EVENT_TYPES = ['order.placed', 'account.closed'] as const;
```

### Önce yorumu yaz

Bölüm 15'in önerisi: yorumları kodu yazdıktan sonra değil, **önce** yaz. Sıra şöyledir:

```mermaid
flowchart LR
  A["Sınıfın interface<br/>yorumunu yaz"] --> B["Önemli metotların<br/>interface yorumlarını<br/>ve imzalarını yaz"]
  B --> C["Bunlar üzerinde<br/>düşün, düzelt"]
  C --> D["Önemli alanların<br/>yorumlarını yaz"]
  D --> E["Metotların gövdesini yaz,<br/>gerekirse implementation<br/>yorumları ekle"]
```

Bunun üç faydası var:

1. **Yorumlar daha iyi olur.** Tasarım kararları aklındayken yazarsın; kod bittikten sonra yazınca çoğunu unutmuş olursun.
2. **Tasarımı iyileştirir.** Yorum yazmak bir tasarım aracıdır. Bir metodun ya da değişkenin yorumunu basit ve eksiksiz yazamıyorsan, tasarımında bir sorun vardır. Kitap bunu da bir kırmızı bayrak olarak sayar: **hard to describe** (anlatması zor).
3. **Daha keyifli olur.** Kodu bitirdikten sonra yorum yazmak angarya gibi gelir; önce yazınca tasarımın bir parçası olur.

```ts
/**
 * Sepetin ödenecek toplamını kuruş cinsinden hesaplar.
 * Kupon varsa ürün toplamına uygulanır; kargo, kupondan
 * sonraki tutar 200 TL'nin altındaysa eklenir.
 */
export function cartTotalKurus(
  items: readonly CartItem[],
  coupon?: Coupon,
): number {
  // 1. Ürün toplamı
  // 2. Kupon indirimi
  // 3. Kargo (kupondan sonraki tutara göre)
  throw new Error('not implemented');
}
```

Bu iskelet yazılırken bir soru ortaya çıktı: kargo eşiği kupondan önceki mi, sonraki tutara mı bakıyor? Kod yazılmadan önce bu soruyu sormak, iş birimine gidip cevabı almak, sonradan bulunacak bir bug'dan çok daha ucuzdur.

### Yorumları güncel tutmak

Bölüm 16'dan pratik öneriler:

- **Yorumu ilgili kodun yanına koy.** Metodun yorumu metodun hemen üstünde olmalı, ayrı bir belgede değil. Uzaktaki yorum güncellenmez.
- **Yorumu commit mesajına değil, koda yaz.** Bir değişikliğin nedenini sadece commit mesajına yazarsan, kodu okuyan biri onu bulmak için `git log`'u kazmak zorunda kalır. Commit mesajı "ne değişti", koddaki yorum "bu kod neden böyle" sorusunu cevaplar.
- **Tekrardan kaçın.** Aynı bilgiyi birden fazla yerde belgeleme; birini bir yerde yaz, diğerlerinden oraya referans ver.
- **Diff'e bak.** Commit etmeden önce değişikliğin yorumlara doğru yansıyıp yansımadığını kontrol et.

### Kötü yorumlar hâlâ kötü

Ousterhout her yorumu savunmuyor. Kaçınılacak yorumlar:

```ts
// ❌ Kodu tekrar eden
count++; // sayacı artır

// ❌ Belirsiz
// burada bazı işler yapılıyor

// ❌ Eskimiş: yorum ve kod farklı şeyler söylüyor
// Kullanıcının yaşını kontrol eder
function isEmailVerified(user: User): boolean { /* ... */ }

// ❌ Kötü bir adı açıklamaya çalışan: önce adı düzelt
const d = 86_400; // bir gündeki saniye sayısı
const SECONDS_PER_DAY = 86_400; // ✅ yorum gereksiz
```

---

## 13. Ad seçmek

### Ad, okuyanın kafasında bir resim oluşturmalı

Kitaba göre iyi bir adın amacı, okuyanın kafasında **varlığın ne olduğuna dair doğru bir resim** oluşturmaktır. İyi adlar belgelemenin bir biçimidir; belirsizliği azaltır.

### Bir adın yol açtığı altı aylık bug

Kitaptaki hikâye: Ousterhout ve öğrencilerinin 1980'lerin sonu ile 1990'ların başında geliştirdiği Sprite işletim sisteminde, dosya sisteminin bazen rastgele bir disk bloğunu sıfırlarla ezdiği bir bug vardı. Ousterhout bu bug'ı bulmak için altı ay uğraştı. Sonunda neden ortaya çıktı: dosya sistemi kodunda `block` adı iki farklı anlamda kullanılıyordu. Bazı yerlerde diskteki **fiziksel** blok numarasını, bazı yerlerde dosya içindeki **mantıksal** blok numarasını tutuyordu. Bir yerde mantıksal blok numarası tutan bir değişken, fiziksel blok numarası beklenen bir yere geçirilmişti.

`block` kötü bir ad değildi; ikisi için de makul bir addı. Sorun, **yeterince kesin olmaması**ydı. `fileBlock` ve `diskBlock` gibi iki ayrı ad bu bug'ı muhtemelen hiç oluşturmazdı.

```ts
// ❌ Aynı kelime iki farklı şey için
function readBlock(block: number) { /* fiziksel mi mantıksal mı? */ }

// ✅ Kesin adlar, hatta ayrı tipler
type FileBlock = number & { readonly __brand: 'FileBlock' };
type DiskBlock = number & { readonly __brand: 'DiskBlock' };

function toDiskBlock(file: FileHandle, b: FileBlock): DiskBlock {
  /* ... */
}
function readDiskBlock(b: DiskBlock): Promise<Buffer> { /* ... */ }
```

TypeScript'teki "branded type" tekniği, iki sayıyı birbirine karıştırmayı derleme zamanında yakalar. Bu, ad kesinliğinin tipe taşınmış hâlidir.

### Kesin ol

En yaygın ad sorunu, adın **fazla genel ya da belirsiz** olmasıdır. Belirsiz bir ad, okuyanın varlığı yanlış anlamasına izin verir.

```ts
// ❌ Belirsiz: neyin sayısı? neyin durumu?
let count = 0;
let status = true;
function getData(): Data { /* ... */ }

// ✅ Kesin
let activeSessionCount = 0;
let isCursorVisible = true;
function loadInvoiceSummary(): InvoiceSummary { /* ... */ }
```

Bir istisna: çok kısa kapsamlı değişkenler için genel adlar yeterlidir. Üç satırlık bir döngüde `i` herkesin anladığı bir addır. Kural: **adın kesinliği, değişkenin kullanıldığı mesafeyle orantılı olmalıdır.** Tanımından uzakta kullanılan bir değişken daha açıklayıcı bir ad ister.

### Tutarlı ol

Kitabın tutarlılık kuralları:

1. Aynı amaç için **her zaman aynı adı** kullan.
2. O adı **o amaç dışında hiçbir şey** için kullanma.
3. Amacın, o adı taşıyan bütün değişkenlerde gerçekten aynı olduğundan emin ol.

```ts
// ❌ Aynı kavram için beş farklı fiil
getUser(); fetchOrder(); retrieveProduct(); loadCustomer(); findInvoice();

// ✅ Takımın sözlüğü:
//   find*   → veritabanından okuma (yoksa null)
//   get*    → okuma (yoksa hata)
//   fetch*  → dış servisten okuma (timeout'lu)
findUserById(); findOrderById(); fetchExchangeRates();
```

Bu sözlüğün kendisi bir tasarım kararıdır ve bir yerde yazılı olmalıdır (bkz. [Bölüm 14](#14-mevcut-kodu-değiştirmek-ve-tutarlılık)).

### Gereksiz kelimelerden kaçın

Ada bilgi eklemeyen kelimeler sadece gürültüdür: `fieldData`, `userObject`, `managerHelper`.

### Ad bulmak zorsa, tasarım şüphelidir

Kitabın kırmızı bayraklarından biri: **hard to pick name.** Bir değişken ya da metot için kesin ve sezgisel bir ad bulamıyorsan, o varlığın temiz bir tasarımı olmayabilir. Örneğin bir metodu `processDataAndUpdateCacheAndNotify` diye adlandırmak zorunda kalıyorsan, metot muhtemelen birden fazla iş yapıyordur.

### Farklı görüşler: Go ve kısa adlar

Kitap, Go topluluğunun çok kısa adları (tek harf bile) tercih eden yaklaşımını da tartışır. Ousterhout, Go'nun stil önerilerinin bazı kısımlarına katılır (örneğin adın kapsamla orantılı olması), ama kısa adların okunabilirliği her zaman artırdığı fikrine katılmaz. Buradaki ders: okunabilirliğe yazanın değil, **okuyanın** karar vermesidir. Code review'da biri bir adı anlamadıysa, o ad yeterince açık değildir.

### Ad uzunluğu ve abartı

```ts
items.map((x) => x.price); // tek satırlık kapsam: x yeterli

class OrderFulfillmentService { /* geniş kapsam: açıklayıcı ad */ }

// Abartı: her kelime bir soyutlama katmanını anlatıyor,
// ama hiçbiri okuyana bir şey söylemiyor
class AbstractSingletonProxyFactoryBean {}
```

Son örnek Spring Framework'te gerçekten var olan bir sınıftır ve sık sık esprili biçimde "çok katmanlı soyutlama" örneği olarak gösterilir. Uzun bir ad tek başına sorun değildir; sorun, adın her parçasının bir başka sığ soyutlamaya işaret etmesidir.

---

## 14. Mevcut kodu değiştirmek ve tutarlılık

### Stratejik kalmak

Yeni bir sistemi stratejik tasarlamak görece kolaydır. Asıl zorluk, var olan bir sistemi değiştirirken stratejik kalmaktır. Bir bug düzeltirken ya da küçük bir özellik eklerken insan doğal olarak "en az değişiklikle nasıl yaparım?" diye düşünür. Bu, taktiksel programlamanın ta kendisidir.

Kitabın önerisi: bir değişiklik yaparken sor: **sistemi baştan bu değişikliği bilerek tasarlasaydım, nasıl olurdu?** Hedef, değişiklikten sonra sistemin, baştan bu özellik düşünülerek tasarlanmış gibi görünmesidir.

```mermaid
flowchart TD
  A["Görev: bug fix ya da özellik"] --> B{"En küçük değişiklik<br/>tasarımı bozuyor mu?"}
  B -- Hayır --> C["Yap"]
  B -- Evet --> D["Doğru tasarımı düşün:<br/>baştan tasarlasaydım nasıl olurdu?"]
  D --> E{"Makul sürede<br/>yapılabilir mi?"}
  E -- Evet --> F["Doğru tasarımı uygula"]
  E -- Hayır --> G["Mevcut kısıtlar içinde<br/>en iyisini yap,<br/>borcu yazılı hâle getir"]
```

Bu her zaman mümkün değildir; bazen doğru refactoring günler sürer ve o gün yapılamaz. O zaman soru şu olur: bu kısıtlar içinde, sistemi kötüleştirmeden yapabileceğim en iyi şey ne? Kitap burada "her dokunuşta biraz daha iyi bırak" ilkesini önerir.

**Pratikte (kitabın değil, bu rehberin önerisi):** Dokunduğun koddaki küçük iyileştirmeleri aynı PR'da, ama **ayrı bir commit** olarak yapmak review'ı kolaylaştırır: inceleyen, davranış değişikliği ile yapısal değişikliği ayrı ayrı görebilir. Büyük bir refactoring gerekiyorsa ayrı bir iş kaydı aç; ama kaydın gerçekten planlanmasını takip et, yoksa birikir.

### Tutarlılık

Bölüm 17 tutarlılığı ayrı ele alır. Tutarlılık, bilişsel yükü azaltmanın en güçlü araçlarından biridir: bir şeyin bir yerde nasıl yapıldığını öğrendiğinde, benzer her yerde aynı şekilde yapıldığını bilirsin. Bu bilgiyi her seferinde yeniden öğrenmen gerekmez.

Tutarlılık şu alanlarda önemlidir:

- **Adlar:** [Bölüm 13](#13-ad-seçmek)'teki sözlük.
- **Kodlama stili:** Girinti, adlandırma biçimi, dosya düzeni.
- **Interface'ler:** Aynı interface'in birden fazla implementation'ı varsa, birini öğrenen diğerlerini de bilir.
- **Tasarım kalıpları:** Bir problem bir kez bir kalıpla çözüldüyse, benzer problemler de aynı kalıpla çözülmeli.
- **Invariant'lar:** Her zaman doğru olan kurallar (örneğin "her satır bir newline ile biter"). Bir invariant olduğunda, okuyan özel durumları düşünmek zorunda kalmaz.

```text
Projede error middleware varsa:
  → Her handler'da ayrı try/catch yazma, middleware'e bırak.

Projede data-access katmanı varsa:
  → Yeni bir entity için de data-access katmanı yaz,
    controller'dan doğrudan veritabanına gitme.
```

### Tutarlılığı sağlamak

- **Belgele:** Kuralları bir yerde yaz (README, CONTRIBUTING, bir stil rehberi).
- **Araçla zorla:** Belgelenmiş ama zorlanmayan kural zamanla delinir. Linter, formatter, CI kontrolleri ve pre-commit hook'ları kuralları insanların hafızasına bırakmaz.
- **"Roma'dayken Romalılar gibi davran":** Yeni bir koda girdiğinde, oradaki kurallara uy. Kendi alışkanlıklarını getirme.
- **Var olan kuralı değiştirme,** eğer yeni yol **belirgin biçimde daha iyi değilse.** Değiştireceksen, eskisini her yerde güncelle. Yarım bırakılmış bir geçiş, iki kuralın birlikte yaşadığı ve okuyanın "hangisi doğru?" diye sorduğu en kötü durumdur.

### Aşırıya kaçmamak

Tutarlılık, farklı şeyleri aynıymış gibi göstermek değildir. Gerçekten farklı iki kavramı aynı adla anlatmak ya da aynı kalıba zorlamak, tutarlılık değil yanıltmadır; Sprite'taki `block` hikâyesi bunun bir örneğidir.

---

## 15. Kod apaçık olmalı

### Apaçık kod (obvious code)

Bölüm 18'in konusu, belirsizliğin (obscurity) tersidir. Apaçık kod, okuyanın **hızlıca ve çok düşünmeden** ne yaptığını anlayabildiği, ve ilk tahmininin doğru çıktığı koddur. Bir kodun apaçık olup olmadığına yazan değil, okuyan karar verir. Code review bunun için en iyi araçtır.

Kodu daha apaçık yapan şeyler:

- **İyi adlar** ve **tutarlılık** (önceki iki bölüm).
- **Boşlukların akıllıca kullanılması:** İlgili satırları gruplamak, gruplar arasına boş satır koymak, her grubun başına kısa bir yorum eklemek.
- **Yorumlar:** Kod apaçık olamıyorsa, onu apaçık yapacak bilgiyi yorum vermelidir.

### Kodu daha az apaçık yapan şeyler

Kitap bazı yaygın kalıpları sayar:

**1. Event-driven programlama.** Bir event handler'ın ne zaman ve kim tarafından çağrıldığı koddan görünmez; kontrol akışını takip etmek zorlaşır. Çözüm: her handler'ın üstüne ne zaman çağrıldığını yazmak.

```ts
/**
 * 'order.placed' event'i geldiğinde çağrılır (orders-consumer).
 * At-least-once teslim: aynı event birden fazla gelebilir;
 * bu yüzden event id ile idempotent çalışır.
 */
async function onOrderPlaced(evt: OrderPlaced): Promise<void> { /* ... */ }
```

**2. Genel taşıyıcılar (generic containers).** Kitabın örneği Java'daki `Pair` sınıfıdır: `getKey()` ve `getValue()` ne anlama geldiği hakkında hiçbir şey söylemez. TypeScript'teki karşılığı tuple'lardır:

```ts
// ❌ İkinci eleman ne? Çağıran bilmek zorunda.
function loadPage(id: string): Promise<[Page, boolean]> { /* ... */ }
const [page, flag] = await loadPage(id); // flag = cache'ten mi geldi?

// ✅ Alanların adı var
function loadPage2(id: string): Promise<{
  page: Page;
  fromCache: boolean;
}> { /* ... */ }
```

Kitabın kuralı: yazarken kolaylık sağlayan şey okurken zorluk çıkarıyorsa, okuma tarafını seç. Kod bir kez yazılır, çok kez okunur.

**3. Bildirim ile kullanımın farklı tipte olması.** Kitabın örneği Java'da `List<Message> list = new ArrayList<>()` gibi bir tanımdır: okuyan, `list`'in davranışını hangi tipe göre düşüneceğini karıştırabilir. TypeScript'te benzer bir durum, bir değişkeni gereğinden geniş bir tiple bildirip sonra dar bir varsayımla kullanmaktır.

**4. Okuyanın beklentisini bozan kod.** Kitabın örneği, `main` metodu dönünce programın bitmesini bekleyen okuyucunun, arka planda çalışmaya devam eden thread'leri fark edememesidir. Node.js'teki karşılığı: bir fonksiyonun döndükten sonra arka planda iş yapmaya devam etmesi.

```ts
// ❌ Okuyan, fonksiyon dönünce işin bittiğini sanır;
// ama Promise beklenmiyor: hata yutulur, kapanışta yarım kalabilir.
function saveAndForget(doc: Doc): void {
  void audit.write(doc);
}

// ✅ Davranış apaçık: ya bekle ya da sınırlı, izlenen bir kuyruğa ver
async function save(doc: Doc): Promise<void> {
  await audit.write(doc);
}
```

---

## 16. Performans için tasarım

### Performansı ne zaman düşünmeli?

Bölüm 20'nin ana fikri iki uç arasında bir dengedir:

- Her şeyi en hızlı olacak şekilde yazmaya çalışmak gereksiz karmaşıklık üretir ve geliştirmeyi yavaşlatır.
- Performansı tamamen görmezden gelmek ise sistemin her yerine yayılmış küçük verimsizlikler üretir. Bunlar sonradan tek bir yerde düzeltilemez; "binlerce küçük kesik" gibi her yerdedir.

Kitabın önerisi: **performansı doğal olarak düşün,** yani alternatifler arasında seçim yaparken hangi işlemlerin pahalı olduğunu bil, ve eşit derecede temiz iki seçenek varsa hızlı olanı seç. Daha karmaşık bir çözüm sadece hız için seçilecekse, önce ölçüm yap.

### Neyin pahalı olduğunu bil

Kitap bu bölümde ağ çağrıları, disk I/O, dinamik bellek ayırma ve cache miss'ler gibi işlemlerin kabaca maliyetlerini verir. Güncel ve ayrıntılı sayılar için bu repodaki [Latency Numaraları ve Kapasite Matematiği](../pratik/latency-numbers-ve-kapasite-matematigi.md) dokümanına bak. Buradaki önemli nokta sayıların kendisi değil, **mertebeleridir**: aynı datacenter içinde bir ağ gidiş-dönüşü, bellekteki bir işlemden binlerce kat; kıtalar arası bir gidiş-dönüş ise ondan da yüzlerce kat daha uzundur.

Bu bilginin tasarıma yansıması:

```ts
// ❌ N ürün için N ağ gidiş-dönüşü
for (const item of cart.items) {
  item.price = await pricing.getPrice(item.productId);
}

// ✅ Tek gidiş-dönüş
const prices = await pricing.getPrices(cart.items.map((i) => i.productId));
```

İkinci sürüm daha karmaşık değil; sadece pahalı olanın ne olduğunu bilerek yazılmış.

### Önce ölç

Bir kodu hızlandırmak için değiştirmeden önce ölçüm yap. Ölçümün iki amacı vardır: değişikliğin **nereye** yapılacağını bulmak (sezgiler genellikle yanılır) ve değişikliğin gerçekten fark yaratıp yaratmadığını görmek.

```ts
import { performance } from 'node:perf_hooks';

const t0 = performance.now();
await placeOrder(order);
log.info({ ms: performance.now() - t0 }, 'placeOrder');
```

Tek tek zaman ölçmek bir başlangıçtır; ciddi bir analiz için profiler (`node --cpu-prof`, flame graph) kullanılır. Ayrıntılar: [Performance Engineering](../pratik/performance-engineering.md). Sık alıntılanan "erken optimizasyon her kötülüğün köküdür" sözü Donald Knuth'a aittir (1974); devamında kritik küçük bir kısımdaki fırsatları kaçırmamak gerektiğini de söyler. Ousterhout'un yaklaşımı bu dengeyle uyumludur.

### Kritik yol etrafında tasarla (design around the critical path)

Bu bölümün en az anlaşılan fikri budur. Kritik yol, burada profiler'daki "en yavaş fonksiyon" demek değildir. Kitabın tarif ettiği teknik şöyle işler:

1. Performansı önemli olan **en yaygın durumu** belirle.
2. Bu durumu gerçekleştirmek için çalışması gereken **en az kodu** hayal et. Var olan yapıyı unut; ideal dünyada, sadece bu durum için ne kadar kod gerekirdi?
3. Var olan kodu o ideale yaklaştıracak şekilde yeniden tasarla. Özellikle **özel durumları kritik yoldan çıkar**: ideal olarak yaygın durumun başında tek bir kontrol, "özel bir durum var mı?" sorusunu cevaplar; varsa ayrı bir yola gidilir.

```mermaid
flowchart LR
  IN["İstek"] --> CHK{"Özel durum var mı?<br/>tek kontrol"}
  CHK -- "Hayır (çoğu zaman)" --> FAST["Kritik yol:<br/>en az kod, özel durum yok"]
  CHK -- Evet --> SLOW["Özel durum yolu:<br/>nadir, yavaş olabilir"]
  FAST --> OUT["Yanıt"]
  SLOW --> OUT
```

Kitabın örneği RAMCloud'daki `Buffer` sınıfıdır. Ousterhout bu sınıfı yaygın durum etrafında yeniden tasarladığında performans yaklaşık iki katına çıktı ve kod yaklaşık %20 kısaldı. Bu sonuç bölümün asıl mesajını taşır: **temiz tasarım ile yüksek performans genellikle çatışmaz.** Basit kod, daha az iş yaptığı için çoğu zaman daha hızlıdır.

### Tasarım seviyesindeki performans kararları

Bu kısım kitabın değil, bu rehberin pratik bir eklemesidir. Bazı kararlar sonradan değiştirilmesi çok pahalı olduğu için baştan düşünülmelidir:

- Veri modeli ve erişim kalıpları (hangi sorgu en sık çalışacak, hangi index'lere ihtiyaç olacak)
- Senkron mu asenkron mu iletişim
- Sistemin nerede durum (state) tuttuğu
- Cache'in nerede olduğu ve nasıl geçersiz kılınacağı

Buna karşılık şu kararlar ölçümden sonra kolayca değiştirilebilir: hangi sıralama algoritması, hangi veri yapısı, bir döngünün içindeki mikro iyileştirmeler.

---

## 17. Yazılım trendlerine eleştirel bakış

Bölüm 19'da Ousterhout popüler yazılım pratiklerini tek bir soruyla değerlendirir: **karmaşıklığı azaltıyor mu?**

| Trend | Kitabın değerlendirmesi |
|---|---|
| **Nesne yönelimli programlama ve kalıtım** | Interface kalıtımı (aynı interface, farklı implementation) faydalıdır: bir interface'i öğrenen, birden fazla implementation'ı kullanabilir. Implementation kalıtımı ise üst ve alt sınıflar arasında bilgi sızıntısı yaratır: alt sınıfı anlamak için üst sınıfın iç ayrıntılarını bilmek gerekir. Kitap derin kalıtım hiyerarşileri yerine composition'ı önerir. |
| **Agile** | Artımlı geliştirme iyidir. Ama artımların birimi **özellik değil, soyutlama** olmalıdır. Sadece "bu sprint'teki özellik" düşünülürse geliştirme taktiksel hâle gelir. Bir soyutlama gerektiğinde onu parça parça değil, bir kerede ve düzgün tasarlamak gerekir. |
| **Unit test** | Güçlü biçimde desteklenir. Testler refactoring'i güvenli yapar; test olmadan geliştiriciler tasarımı iyileştirecek değişikliklerden kaçınır. |
| **Test-driven development (TDD)** | Ousterhout TDD'ye mesafelidir. Gerekçesi: TDD dikkati "bir sonraki testi geçirmek"e, yani belirli bir özelliği çalıştırmaya odaklar. Bu taktiksel programlamadır; en iyi tasarımı bulmak için gereken bütünsel düşünmeyi teşvik etmez. Kitabın istisnası: **bug düzeltirken** önce bug'ı gösteren testi yazmak mantıklıdır. |
| **Tasarım kalıpları (design patterns)** | Bir kalıp problemine gerçekten uyuyorsa iyidir; yerleşik bir çözüm ve ortak bir dil sunar. Risk aşırı kullanımdır: problemi bir kalıba zorlamak. |
| **Getter ve setter'lar** | Bir alanı `private` yapıp ona birebir getter/setter eklemek sığ metotlar üretir ve iç durumu yine dışarı açar. Mümkünse alanı dışarı açmaktan kaçın. |

```mermaid
flowchart LR
  T["Yeni bir trend<br/>ya da kural"] --> Q{"Büyük bir sistemde<br/>karmaşıklığı<br/>azaltıyor mu?"}
  Q -- Evet --> A["Benimse"]
  Q -- "Bazen" --> B["Bağlamı tanımla,<br/>orada kullan"]
  Q -- Hayır --> C["Popüler olsa da<br/>sorgula"]
```

TDD konusundaki görüş ayrılığı, Ousterhout ile Robert Martin arasındaki tartışmanın da ana başlıklarından biridir (bkz. [Bölüm 20](#20-clean-code-ile-tartışma)). Bu repodaki [Unit Testing rehberi](unit-testing-turkce.md), testlerin tasarıma etkisini farklı bir açıdan ele alır.

---

## 18. Neyin önemli olduğuna karar ver

Bu bölüm 2021'deki 2. baskıda eklenen yeni bölümdür (Bölüm 21). Ana fikri: iyi tasarım büyük ölçüde **önemli olanı önemsiz olandan ayırmak** ve önemli olana odaklanmaktır.

Bu fikir kitabın diğer bölümlerinin arkasında zaten vardır:

- Derin modül, önemli olanı (interface) küçük ve görünür tutar, önemsiz olanı (implementation ayrıntısı) gizler.
- İyi bir ad, bir varlığın en önemli özelliğini öne çıkarır.
- Interface yorumu, kullanıcının bilmesi gereken önemli bilgiyi verir; implementation ayrıntısını dışarıda bırakır.
- Kritik yol etrafında tasarım, en yaygın (önemli) durumu öne alır, özel durumları kenara iter.

### Neyin önemli olduğunu nasıl anlarsın?

- **Çok şeyin ona bağlı olduğu** kararlar önemlidir. Bir veri modelinin şekli, bir interface'in temel kavramları; bunlar değişirse her şey değişir.
- Bir problemi çözerken **önemli olduğunu sandığın şeyleri azaltmaya** çalış. Daha az şeyin önemli olduğu bir tasarım daha basittir. Örneğin bir değeri parametre olarak istemek yerine onu modülün kendisinin hesaplaması, kullanıcı için o değeri "önemsiz" hâle getirir ([Bölüm 8](#8-karmaşıklığı-aşağı-çek)'deki konfigürasyon tartışması).

### Önemli olanı nasıl öne çıkarırsın?

Önemli bilgiyi okuyanın kaçıramayacağı yerlere koy: sınıfın ve metodun en üstündeki yorumlar, adlar, interface'in kendisi. Önemli bir kavramı tekrar tekrar ve tutarlı biçimde aynı adla kullanmak da onu öne çıkarır. Önemsiz ayrıntıları ise gizle ya da okuyanın yolundan çıkar.

### İki tür hata

1. **Çok fazla şeyi önemli saymak:** Her ayrıntıyı interface'e koymak, her durumu yapılandırılabilir yapmak. Sonuç: sığ, karmaşık modüller.
2. **Önemli bir şeyi gözden kaçırmak:** Bir kararın ne kadar çok şeyi etkileyeceğini fark etmemek. Sonuç: yanlış soyutlamalar ve unknown unknown'lar.

Bu bölüm kitabın geri kalanına göre daha kısa ve daha felsefidir; ama kitabın tamamını tek bir cümlede toplamaya en yakın olan bölümdür.

---

## 19. Kırmızı bayraklar listesi

Kitabın sonunda, metin içinde dağınık olarak anlatılan kırmızı bayrakların bir özeti vardır. Bunlar, bir tasarımda bir şeylerin ters gittiğini gösteren belirtilerdir. Code review'da bir kontrol listesi olarak kullanılabilir.

```mermaid
mindmap
  root((Kırmızı bayraklar))
    Modül yapısı
      Shallow module
      Pass-through method
      Conjoined methods
      Special-general mixture
    Bilgi
      Information leakage
      Temporal decomposition
      Overexposure
      Repetition
    Yorum ve ad
      Comment repeats code
      Implementation contaminates interface
      Vague name
      Hard to pick name
      Hard to describe
    Okunabilirlik
      Nonobvious code
```

| Kırmızı bayrak | Ne anlama gelir | Bölüm |
|---|---|---|
| **Shallow module** | Interface, sağladığı işlevselliğe göre karmaşık | [4](#4-modüller-derin-olmalı) |
| **Information leakage** | Aynı tasarım kararı birden fazla modüle yansımış | [5](#5-bilgi-gizleme-ve-bilgi-sızıntısı) |
| **Temporal decomposition** | Kod, bilgiye göre değil işlem sırasına göre bölünmüş | [5](#5-bilgi-gizleme-ve-bilgi-sızıntısı) |
| **Overexposure** | Yaygın özellikleri kullanmak için nadir özellikleri de öğrenmek gerekiyor | [5](#5-bilgi-gizleme-ve-bilgi-sızıntısı) |
| **Pass-through method** | Metot, aldığını aynen başka bir metoda iletiyor | [7](#7-farklı-katman-farklı-soyutlama) |
| **Repetition** | Aynı kod parçası tekrar tekrar görünüyor | [9](#9-bir-arada-mı-ayrı-mı) |
| **Special-general mixture** | Genel amaçlı mekanizma ile özel amaçlı kod iç içe | [9](#9-bir-arada-mı-ayrı-mı) |
| **Conjoined methods** | Bir metodu anlamak için diğerini okumak gerekiyor | [9](#9-bir-arada-mı-ayrı-mı) |
| **Comment repeats code** | Yorumdaki bilgi koddan zaten anlaşılıyor | [12](#12-yorumlar-neden-ve-nasıl) |
| **Implementation documentation contaminates interface** | Interface yorumu, kullanıcının bilmesi gerekmeyen ayrıntıları anlatıyor | [12](#12-yorumlar-neden-ve-nasıl) |
| **Vague name** | Ad, okuyana pek bir şey anlatmıyor | [13](#13-ad-seçmek) |
| **Hard to pick name** | Kesin ve sezgisel bir ad bulunamıyor | [13](#13-ad-seçmek) |
| **Hard to describe** | Bir varlığı eksiksiz anlatan yorum çok uzun olmak zorunda | [12](#12-yorumlar-neden-ve-nasıl) |
| **Nonobvious code** | Kodun davranışı ya da anlamı hızlıca anlaşılamıyor | [15](#15-kod-apaçık-olmalı) |

---

## 20. Clean Code ile tartışma

### Kitabın içindeki karşılaştırma

Ousterhout 2. baskıda iki bölüme Clean Code ile karşılaştırma alt başlıkları ekledi. Kendi ifadesiyle iki kitap arasında metot uzunluğu ve yorumların rolü gibi konularda ciddi görüş ayrılıkları vardır.

### 2024-2025 yazılı tartışması

Eylül 2024 ile Şubat 2025 arasında Ousterhout ve Robert C. Martin, farklarını GitHub'da [aposd-vs-clean-code](https://github.com/johnousterhout/aposd-vs-clean-code) adlı depoda yazılı bir diyalog olarak tartıştılar. Ana konular:

```mermaid
flowchart TB
  D["Ousterhout ve Martin tartışması"] --> M["Metot uzunluğu"]
  D --> C["Yorumlar"]
  D --> T["TDD"]
  M --> M1["Martin: çok küçük metotlar,<br/>her biri tek iş"]
  M --> M2["Ousterhout: aşırı bölme<br/>sığ ve yapışık metotlar üretir"]
  C --> C1["Martin: yorum çoğunlukla<br/>kodun eksikliğini telafi eder"]
  C --> C2["Ousterhout: yorum, koddan<br/>çıkarılamayan bilgiyi taşır"]
  T --> T1["Martin: TDD disiplini"]
  T --> T2["Ousterhout: TDD dikkati<br/>tasarıma değil teste çeker"]
```

Tartışmanın merkezinde Clean Code kitabındaki bir örnek kod vardır: asal sayı üreten, çok sayıda küçük metoda bölünmüş bir sınıf. Ousterhout bu kodun aşırı bölünmesi yüzünden anlaşılmasının zor olduğunu savunur; Martin ise kendi yaklaşımının gerekçelerini anlatır.

Okumaya değer bir belgedir, çünkü iki deneyimli mühendisin aynı kod parçasına bakıp neden farklı sonuçlara vardığını gösterir. Buradan çıkarılacak ders: "küçük fonksiyon iyi mi kötü mü?" sorusunun genel bir cevabı yoktur; ölçü, okuyan birinin kodu ne kadar kolay anladığıdır.

### Bu rehberin önerisi

Kuralları (Clean Code) ve gerekçeleri (APOSD) birlikte öğren. Bir kural ile somut bir durumda karşılaştığında şunu sor: bu kuralı uygulamak bu kodu okuyacak kişinin işini kolaylaştırıyor mu? İki kitap da aslında aynı hedefe hizmet eder; farkları, o hedefe giden yolda nerede durduklarıdır.

---

## 21. Yapay zeka çağında bu felsefe

> Bu bölüm kitapta yoktur; bu rehberin yazarının görüşüdür. Kitap 2021'de, yaygın kod üreten yapay zeka araçlarından önce yayımlandı.

Kod üreten yapay zeka araçları, kitabın temel ayrımını daha görünür hâle getiriyor:

**1. Taktiksel kod üretimi ucuzladı.** Bir modeli "şu özelliği ekle" diye yönlendirmek, tanımı gereği taktiksel bir istektir: görev çalışır hâle gelir. Model, sistemin genel tasarımını ancak ona verilen bağlam kadar bilir. Bu yüzden Bölüm 2'deki "karmaşıklık birikerek gelir" mekanizması daha hızlı işleyebilir: her istek biraz kod ekler, ve eklenen kodun miktarı arttıkça karmaşıklık da daha hızlı birikir. Stratejik yatırımı yapacak olan hâlâ insandır.

**2. Okumak, yazmaktan daha önemli hâle geldi.** Ousterhout'a göre karmaşıklık okuyanın gözüyle ölçülür. Kodu bir model yazdığında, o kodu okuyan ve anlamak zorunda olan kişi sensin. Derin modüller, iyi interface yorumları ve kesin adlar, hem senin hem de bir sonraki istekte o kodu bağlam olarak okuyacak modelin işini kolaylaştırır.

**3. İyi bilinen bazı kırmızı bayraklar sık görülür.** Pratikte gözlenen bazı eğilimler: aynı mantığın farklı dosyalarda küçük farklarla tekrar edilmesi (repetition, information leakage), her durumu ayrı bir `if` ile ele alan kod (özel durumların tanımdan çıkarılmaması), kodu tekrar eden yorumlar. Bunlar kesin kurallar değil; ama kod incelerken Bölüm 19'daki listeyi akılda tutmak işe yarar.

**4. Interface'i insan tasarlasın.** Pratik bir yaklaşım: interface'i ve interface yorumunu ([Bölüm 12](#12-yorumlar-neden-ve-nasıl)'deki "önce yorumu yaz" yöntemiyle) sen tasarla, implementation'ı araca bırak, sonra sonucu derinlik ve bilgi sızıntısı açısından incele. Bu, kitabın "önce tasarla, sonra kodla" fikrinin doğal bir uzantısıdır.

---

## 22. Özet ve sonraki adımlar

### Ana ilkeler

| # | İlke | Tek cümlede |
|---|---|---|
| 1 | **Karmaşıklık asıl düşmandır** | Her kararda sor: karmaşıklığı artırıyor mu, azaltıyor mu? |
| 2 | **Karmaşıklık birikerek gelir** | Küçük kestirmelere karşı sıfır tolerans. |
| 3 | **Stratejik programla** | Çalışan kod yetmez; zamanın %10-20'sini tasarıma yatır. |
| 4 | **Modüller derin olsun** | Basit interface, güçlü implementation. |
| 5 | **Bilgiyi gizle** | Her tasarım kararı tek bir modülde yaşasın. |
| 6 | **Biraz genel amaçlı ol** | Interface'i bugünkü kullanıma bağlama. |
| 7 | **Her katman yeni bir soyutlama sunsun** | Pass-through metot ve değişkenlerden kaçın. |
| 8 | **Karmaşıklığı aşağı çek** | Modül bir kez yazılır, çok kez kullanılır. |
| 9 | **Hataları tanımdan çıkar** | Ele alınması gereken exception sayısını azalt. |
| 10 | **Tasarımı iki kez yap** | İlk fikir nadiren en iyisidir. |
| 11 | **Yorum tasarımın parçasıdır** | Koddan çıkarılamayanı yaz; önce yorumu yaz. |
| 12 | **Adlar kesin ve tutarlı olsun** | Ad bulmak zorsa tasarımı sorgula. |
| 13 | **Kod apaçık olsun** | Okuyan karar verir, yazan değil. |
| 14 | **Neyin önemli olduğuna karar ver** | Önemliyi öne çıkar, önemsizi gizle. |

```mermaid
flowchart TB
  G["Hedef: karmaşıklığı azalt"] --> N1["Bağımlılıkları azalt"]
  G --> N2["Belirsizliği azalt"]
  N1 --> T1["Derin modüller"]
  N1 --> T2["Bilgi gizleme"]
  N1 --> T3["Genel amaçlı interface"]
  N1 --> T4["Hataları tanımdan çıkar"]
  N2 --> T5["Yorumlar"]
  N2 --> T6["Kesin ve tutarlı adlar"]
  N2 --> T7["Apaçık kod"]
  T1 --> P["Stratejik programlama:<br/>sürekli küçük yatırım"]
  T2 --> P
  T3 --> P
  T4 --> P
  T5 --> P
  T6 --> P
  T7 --> P
```

### Bu kitaptan sonra

Bu repodaki ilgili rehberler:

- [Clean Code](clean-code-turkce.md): kod seviyesindeki kurallar; APOSD ile karşılaştırmalı okumak için.
- [Refactoring](refactoring-turkce.md): mevcut kodu güvenle değiştirmenin teknikleri; Bölüm 14'ün pratik tarafı.
- [Unit Testing](unit-testing-turkce.md): testlerin tasarıma etkisi; Bölüm 17'deki TDD tartışmasına farklı bir bakış.
- [Head First Design Patterns](head-first-design-patterns-turkce.md): kalıpların ne zaman faydalı olduğunu görmek için.
- [Designing Data-Intensive Applications](../veri-sistemler/ddia-turkce.md): aynı "karmaşıklığı yönet" fikrinin dağıtık sistemlerdeki karşılığı.

### Kaynaklar

- John Ousterhout, *A Philosophy of Software Design*, 2. baskı, Yaknyam Press, 2021.
- Kitabın resmî sayfası ve 2. baskıdaki değişiklikler: <https://web.stanford.edu/~ouster/cgi-bin/aposd.php>
- Ousterhout ve Martin tartışması: <https://github.com/johnousterhout/aposd-vs-clean-code>
- Ousterhout'un Google'daki konuşması, "A Philosophy of Software Design | John Ousterhout | Talks at Google": <https://www.youtube.com/watch?v=bmSAYlu0NcY>
- David L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", *Communications of the ACM*, 15(12), 1972.
