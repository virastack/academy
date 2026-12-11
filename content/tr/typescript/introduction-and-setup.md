---
title: "Giriş ve kurulum"
description: "TypeScript nedir, neden kullanılır ve ilk projede tip kontrolü."
lastVerified: "2026-12-11"
translationKey: "typescript/introduction-and-setup"
quiz:
  - question: "Vite geliştirme sunucusu açıkken bu satırı kaydediyorsunuz. Ne olur?"
    lang: ts
    code: |-
      const price: number = "1299"; // tip hatası
    options:
      - "Vite hatayı tarayıcıda gösterip sayfayı durdurur"
      - "Kod çalışır; Vite `.ts` dosyalarında yalnızca dönüştürme yapar, tip kontrolü yapmaz"
      - "Vite değeri kendiliğinden `number`'a çevirir"
      - "Sunucu kodu çalıştırmayı reddeder"
    answer: 1
    explanation: "Vite tipleri silip kodu çalıştırır, tip kontrolünü editöre ve build sürecine bırakır. Bu yüzden tip kontrolü ayrıca çalıştırılır (Vite şablonunda `npx tsc -b`)."
  - question: "Projede tip hatası olduğu hâlde bu komut ne yapar?"
    lang: bash
    code: |-
      # Vite react-ts şablonunun kökünde
      npx tsc --noEmit
    options:
      - "Yalnızca `tsconfig.node.json`'daki dosyaları kontrol eder"
      - "Hiçbir dosyayı kontrol etmez ve başarılı biter"
      - "JavaScript dosyalarını üretip hataları uyarı olarak yazar"
      - "Hataları listeler ve başarısız olur"
    answer: 1
    explanation: "Vite şablonundaki kök `tsconfig.json` kendi başına dosya içermez (`\"files\": []`), yalnızca diğer iki dosyaya referans verir. Bu yüzden komut hiçbir şeyi kontrol etmez; Vite projelerinde `npx tsc -b` kullanılır."
  - question: "Bu satır, API'den gelen verinin gerçekten `Product` şeklinde olduğunu garanti eder mi?"
    lang: ts
    code: |-
      const product: Product = await response.json();
    options:
      - "Evet, veri uymazsa `fetch` hata fırlatır"
      - "Yalnızca `strict` mod açıksa"
      - "Evet, TypeScript yanıtı çalışma anında doğrular"
      - "Hayır; tipler çalışmadan önce silinir, gelen veri hiçbir tip kontrolünden geçmez"
    answer: 3
    explanation: "TypeScript yalnızca sizin yazdığınız kodu kontrol eder; tipler çalışma anında yoktur. `fetch`, `JSON.parse` ya da form girdisiyle gelen veri ayrıca doğrulanmalıdır (narrowing ya da Zod gibi bir şema ile)."
---

## TypeScript nedir

[!typescript], JavaScript'in üzerine **statik tip** sistemi ekleyen bir dildir. JavaScript'in bütün özelliklerini içerir; çalışan her JavaScript kodu aynı zamanda geçerli TypeScript kodudur.[^1] Bu yüzden TypeScript'e JavaScript'in **üst kümesi** *(superset)* denir.

Fark şudur: değişkenlerin, fonksiyon parametrelerinin ve nesnelerin hangi tipte olduğunu yazarsınız *(ya da TypeScript bunu kendisi çıkarır)*, kod çalışmadan önce bir **tip denetleyicisi** *(type checker)* bu tiplerin tutarlı olup olmadığını kontrol eder.[^2]

Bu ders TypeScript'in ne olduğunu, bir projeye nasıl kurulduğunu ve tip kontrolünün nerede çalıştığını anlatır. Tipleri yazmayı sonraki derslerde adım adım öğreneceksiniz.

## Neden kullanılır

JavaScript dinamik tiplidir: bir değişkenin tipi ancak kod çalışınca belli olur. TypeScript bu bilgiyi kod yazarken verir. Bunun üç somut faydası vardır:

- **Hatalar çalıştırmadan önce görünür.** Yanlış tipte değer, yazım hatası olan property ya da çağrılmayı unutulan bir fonksiyon editörde kırmızı çizgiyle işaretlenir.[^2]
- **Editör sizi tanır.** Otomatik tamamlama, bir nesnede hangi alanların olduğunu, bir fonksiyonun hangi parametreleri beklediğini gösterir.
- **Değişiklik yapmak güvenlidir.** Bir alanın adını değiştirdiğinizde onu kullanan her dosya hata verir; hiçbir yeri gözden kaçırmazsınız.

Sektör de bu yöne gitti. State of JS 2025 anketinde katılımcıların %40'ı yalnızca TypeScript yazdığını söyledi *(2024'te %34)*; statik tip eksikliği hâlâ JavaScript'in en büyük sıkıntısı olarak gösteriliyor.[^3] GitHub'ın Octoverse 2026 raporuna göre TypeScript, katkı veren kişi sayısıyla GitHub'da en çok kullanılan dil olmayı 2026'da da sürdürdü.[^4]

### İlk örnek

Sepet toplamını hesaplayan basit bir JavaScript kodu düşünün. Fiyatlardan biri API'den metin olarak gelmiş:

```js
const cart = [
  { name: "Wireless Headphones", price: 1299 },
  { name: "Phone Case", price: "249" },
];

const total = cart.reduce((sum, item) => sum + item.price, 0);
console.log(total); // "1299249" — toplama değil, metin birleştirme
```

JavaScript hata vermez; yanlış sonucu sessizce üretir. Aynı kodu TypeScript ile, sepet elemanının şeklini tanımlayarak yazdığınızda hata kod çalışmadan yakalanır:

```ts
type CartItem = {
  name: string;
  price: number;
};

const cart: CartItem[] = [
  { name: "Wireless Headphones", price: 1299 },
  { name: "Phone Case", price: "249" },
  // Hata: Type 'string' is not assignable to type 'number'.
];
```

`type` ile tip tanımlamayı [Interface, type ve union](/academy/typescript/interfaces-types-and-unions) dersinde ayrıntılı göreceksiniz.

## Tipler çalışma anında yoktur

Tarayıcılar ve Node.js TypeScript tiplerini anlamaz. Kod çalışmadan önce tipler silinir ve geriye düz JavaScript kalır. Handbook'un ifadesiyle tip açıklamaları programın çalışma davranışını hiçbir zaman değiştirmez.[^2]

```ts
// Yazdığınız
function formatPrice(price: number): string {
  return `${price} TL`;
}

// Çalışan (tipler silindikten sonra)
function formatPrice(price) {
  return `${price} TL`;
}
```

> [!WARNING]
>
> TypeScript yalnızca **sizin yazdığınız** kodu kontrol eder. `fetch` ile gelen veri, `JSON.parse` sonucu ya da form girdisi çalışma anında gelir ve hiçbir tip kontrolünden geçmez. Bir API yanıtına `Product` tipi vermek, verinin gerçekten öyle olduğunu garanti etmez. Bu tür veriyi güvenle daraltmayı [Narrowing ve type guard](/academy/typescript/narrowing-and-type-guards) dersinde, şema ile doğrulamayı Formlar yolundaki [!zod] dersinde göreceksiniz.

## Playground'da deneyin

Kurulum yapmadan denemenin en kısa yolu TypeScript Playground'dur.[^5] Sol tarafa kod yazarsınız, hatalar anında altı çizili görünür, sağ tarafta tipleri silinmiş JavaScript çıktısını izlersiniz. Yazdığınız kodu bir link ile paylaşabilirsiniz; soru sorarken çok işe yarar.

Yukarıdaki sepet örneğini Playground'a yapıştırıp `price: "249"` satırının üzerine gelmeyi deneyin.

## .ts ve .tsx

TypeScript dosyaları `.ts` uzantısını kullanır. İçinde JSX olan her dosya ise `.tsx` olmalıdır; bu uzantı TypeScript'e dosyada JSX olduğunu söyler.[^6]

| Dosya | Uzantı |
| :-- | :-- |
| Tip tanımları, yardımcı fonksiyonlar, API çağrıları | `types.ts`, `format-price.ts` |
| React component'leri | `ProductCard.tsx`, `App.tsx` |

## Yeni proje: Vite ile React ve TypeScript

[!react] ile TypeScript projesi başlatmanın en kolay yolu [!vite]'ın `react-ts` şablonudur.[^7]

```command
npm create vite@latest my-store -- --template react-ts
```

Şablonda `src/main.tsx` ve `src/App.tsx` hazır gelir; kök dizinde üç tsconfig dosyası *(`tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`)* bulunur. `package.json`'daki `build` script'i `tsc -b && vite build` şeklindedir: önce tip kontrolü yapılır, hata varsa build durur.

> [!NOTE]
>
> Aralık 2026 itibarıyla `create-vite` 9.4 şablonu `typescript` paketini `~7.0.2` olarak kurar; yeni proje doğrudan TypeScript 7 ile başlar. Bu sürümün getirdiklerini aşağıdaki TypeScript 7 bölümünde göreceksiniz.

tsconfig dosyaları derleyiciye hangi dosyaları hangi kurallarla kontrol edeceğini söyler; ayrıntısını [tsconfig ve strict mod](/academy/typescript/tsconfig-and-strict-mode) dersinde göreceksiniz.

## Var olan projeye eklemek

TypeScript bir npm paketidir ve `tsc` adında bir derleyici komutu getirir.[^2] Projeye geliştirme bağımlılığı olarak kurulur:

```command
npm install -D typescript
```

Ardından bir `tsconfig.json` oluşturun:

```command
npx tsc --init
```

TypeScript 7'de bu komut `strict`, `noUncheckedIndexedAccess`, `verbatimModuleSyntax` gibi önerilen ayarların açık olduğu bir dosya üretir. React projesinde ayrıca `@types/react` ve `@types/react-dom` paketlerini kurmanız gerekir.[^6] Sonra dosyaları birer birer `.ts` / `.tsx` yapmaya başlayabilirsiniz; JavaScript dosyaları çalışmaya devam eder.

## Tip kontrolünü kim yapar?

Bu, TypeScript'e yeni başlayanların en sık atladığı noktadır. Bir projede TypeScript iki ayrı işe yarar ve bu işleri farklı araçlar yapar:

| İş | Kim yapar |
| :-- | :-- |
| Tipleri silip JavaScript üretmek | Vite *(Oxc)*, Next.js *(SWC)*, esbuild, Node.js |
| Tiplerin doğru olup olmadığını kontrol etmek | `tsc` ve editör |

Vite `.ts` dosyalarında yalnızca dönüştürme yapar ve **tip kontrolü yapmaz**; dokümantasyonu bu işi editöre ve build sürecine bırakır.[^8] Yani geliştirme sunucusu, tip hatası olan kodu da çalıştırır. Next.js de geliştirme sırasında kodu SWC ile derler; `next build` ise varsayılan olarak tip kontrolü yapar ve hata varsa build'i durdurur.[^9]

Bu yüzden tip kontrolünü ayrıca çalıştırırsınız:

```command
npx tsc --noEmit
```

`--noEmit`, JavaScript dosyası üretmeden yalnızca kontrol yapar. Vite şablonunda ise doğru komut `npx tsc -b`'dir.

> [!CAUTION]
>
> Vite şablonundaki kök `tsconfig.json` dosyası kendi başına hiçbir dosya içermez *(`"files": []`)*, yalnızca diğer iki dosyaya referans verir. Bu yüzden kök dizinde `npx tsc --noEmit` çalıştırmak hiçbir şeyi kontrol etmez ve hata olsa bile başarılı biter. Vite projelerinde `npx tsc -b` kullanın.

Pratikte tip hatalarını üç yerde görürsünüz: yazarken editörde, build sırasında ve CI'da. CI adımını [tsconfig ve strict mod](/academy/typescript/tsconfig-and-strict-mode) dersinde kuracağız.

## Node.js ile doğrudan çalıştırmak

[!nodejs] 22.18 ve 23.6 sürümlerinden itibaren `.ts` dosyalarını ek araç olmadan çalıştırabilir; özellik 24.12 ve 25.2'de kararlı *(stable)* oldu.[^10] Node tip yazımını boşlukla değiştirip kodu çalıştırır, buna **type stripping** denir.

```command
node price.ts
```

Bu yöntemin iki sınırı vardır:[^10]

- **Tip kontrolü yapılmaz.** Hatalı tipli kod da çalışır; kontrol için yine `tsc` gerekir.
- **Yalnızca silinebilir söz dizimi desteklenir.** `enum`, çalışma anı kodu olan `namespace` ve class parameter property'leri dönüştürme gerektirdiği için desteklenmez. `.tsx` dosyaları da çalışmaz ve `tsconfig.json` okunmaz.

Script'ler ve küçük araçlar için idealdir. React uygulamasında ise bu işi Vite ya da Next.js yapar.

## TypeScript 7

8 Temmuz 2026'da yayımlanan TypeScript 7, derleyicinin Go diline taşınmış **native** sürümüdür. Tam build'lerde tipik olarak 8–12 kat hız sağlar; kurulumu ve `tsc` komutu aynı kalır.[^11] `strict` artık varsayılan olarak açıktır.

Kararlı TypeScript 7.0 bir JavaScript API'si sunmuyor; yeni API 7.1 ile geliyor.[^11] 7.1, 4 Aralık 2026'da RC *(sürüm adayı)* aşamasına geçti; kararlı sürüm henüz yayımlanmadı.[^12] TypeScript'i kütüphane olarak kullanan araçlar *(typescript-eslint, Vue, Svelte gibi)* şimdilik 6.0 ile çalışır; bunun için `@typescript/typescript6` paketi yayımlandı.[^11] Vite şablonu lint için TypeScript API'sine dayanmayan `oxlint`'i kullanır ve doğrudan 7.0 kurar. Next.js ise `next build` sırasında projedeki `tsc` komutunu kullandığı için TypeScript 7 ile doğrudan çalışır.[^9]

Yeni başlıyorsanız bu ayrım sizi çok etkilemez: 6.0'da temiz derlenen kod 7.0'da da aynı şekilde derlenir.[^11]

## Kendin dene

- Playground'da ilk örnekteki `CartItem` tipini yazın, `price` değerini metin yapın ve hata mesajını okuyun.
- Aynı kodda bir alanın adını yanlış yazın *(`item.prise`)* ve TypeScript'in önerisine bakın.
- `npm create vite@latest` ile `react-ts` projesi açın, `App.tsx` içine bilerek bir tip hatası koyun; `npm run dev` çalışırken `npx tsc -b` ile hatayı görün.
- Bir `price.ts` dosyası yazıp `node price.ts` ile çalıştırın.

## Detaylı öğrenmek için

- **Resmi doküman:** TypeScript Handbook'un "The Basics" bölümü; statik tip kontrolü, `tsc` ve tiplerin silinmesi.[^2]
- **Kitap:** [Matt Pocock](https://www.mattpocock.com/)'un çevrimiçi okunabilen Total TypeScript Essentials kitabının "TypeScript In The Development Pipeline" bölümü.[^13]
- **Kitap:** [Dan Vanderkam](https://danvk.org/)'ın Effective TypeScript kitabı *(2. baskı, 2024, 83 madde)*.[^14]
- **Konuşma:** Anders Hejlsberg'in TypeScript'in Go'ya taşınmasını anlattığı "A 10x faster TypeScript" videosu *(Microsoft Developer, 2025, 14 dk)*.[^15]
- **Alıştırma:** Bu derste denediğiniz her örnek TypeScript Playground'da çalışır.[^5]

## Kaynaklar

1. [TypeScript Handbook: TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) *(doc)* — Mevcut JavaScript kodunun aynı zamanda TypeScript olması ve tip çıkarımı.
2. [TypeScript Handbook: The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html) *(doc)* — Statik tip kontrolü, `tsc` kurulumu, "Erased Types" ve strict ayarları.
3. [InfoQ: State of JavaScript 2025](https://www.infoq.com/news/2026/03/state-of-js-survey-2025) *(research)* — Katılımcıların %40'ının yalnızca TypeScript yazması; statik tip eksikliğinin en büyük sıkıntı olması.
4. [GitHub Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) *(research)* — 28 Ekim 2026. Aylık katkı veren sayısına göre TypeScript'in birinci, Python'ın ikinci, JavaScript'in üçüncü olması.
5. [TypeScript Playground](https://www.typescriptlang.org/play/) *(doc)* — Tarayıcıda TypeScript yazma, çıktı ve paylaşılabilir link.
6. [react.dev: Using TypeScript](https://react.dev/learn/typescript) *(doc)* — JSX içeren dosyaların `.tsx` olması ve var olan projeye `@types/react` eklemek.
7. [Vite: Getting Started](https://vite.dev/guide/) *(doc)* — `npm create vite@latest` komutu, `--template` bayrağı ve Node.js sürüm gereksinimi.
8. [Vite: Features — TypeScript](https://vite.dev/guide/features#typescript) *(doc)* — Vite'ın yalnızca dönüştürme yapıp tip kontrolü yapmaması ve `tsc --noEmit` önerisi.
9. [Next.js: TypeScript](https://nextjs.org/docs/app/api-reference/config/typescript) *(doc)* — `next build` sırasında tip kontrolü, `ignoreBuildErrors` ve TypeScript 7 ile kullanım.
10. [Node.js: Modules — TypeScript](https://nodejs.org/api/typescript.html) *(doc)* — Type stripping'in varsayılan olduğu sürümler, desteklenmeyen söz dizimi ve tip kontrolü yapılmaması.
11. [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) *(article)* — Native derleyici, 8–12 kat hız, yeni varsayılanlar ve `@typescript/typescript6` ile araç uyumluluğu.
12. [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/) *(article)* — 4 Aralık 2026. 7.1'in RC aşaması ve `typescript/sync`, `typescript/async` gibi giriş noktalarıyla gelen yeni API.
13. [Matt Pocock](https://www.mattpocock.com/): [TypeScript In The Development Pipeline](https://www.totaltypescript.com/books/total-typescript-essentials/typescript-in-the-development-pipeline) *(article)* — Tarayıcının TypeScript'i çalıştıramaması, Vite'ın tip kontrolü yapmaması ve CI'da `tsc --noEmit`.
14. [Dan Vanderkam](https://danvk.org/): [Effective TypeScript](https://effectivetypescript.com/) *(article)* — 83 maddelik kitap ve TypeScript yazılarının yer aldığı blog.
15. [Anders Hejlsberg: A 10x faster TypeScript](https://www.youtube.com/watch?v=pNlq-EVld70) *(video)* — Yaklaşık 14 dakika. Derleyicinin Go ile native'e taşınma kararı ve ilk ölçümler.
