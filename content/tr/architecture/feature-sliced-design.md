---
title: "Feature-Sliced Design"
description: "Katmanlar, dilimler ve tek yönlü import kuralıyla frontend mimarisi."
lastVerified: "2026-11-17"
translationKey: "architecture/feature-sliced-design"
quiz:
  - question: "FSD'de `features/add-to-cart` dilimi için hangi import kurala uygundur?"
    options:
      - "`features/wishlist`'ten import"
      - "`pages/cart`'tan import"
      - "`entities/product`'tan import"
      - "`widgets/header`'dan import"
    answer: 2
    explanation: "Bir katmandaki modül yalnızca kendi altındaki katmanlardan import edebilir ve aynı katmandaki dilimler birbirini import edemez. `features`, `entities` ve `shared`'i bilir; tersi olmaz."
  - question: "FSD'yi Next.js ile kullanırken `app` ve `pages` katman adları Next.js'inkilerle çakışır. FSD dokümanının önerisi nedir?"
    options:
      - "FSD katmanlarını Next.js'in `app/` klasörünün içine koymak"
      - "Next.js'in `app/` klasörünü silmek"
      - "`pages` katmanını hiç kullanmamak"
      - "FSD katmanlarını `_app` ve `_pages` diye adlandırıp Next.js'in `app/` klasörünü kökte tutmak; rota dosyaları FSD kodunu yeniden dışa aktarır"
    answer: 3
    explanation: "Rota dosyaları `@/_pages/...`'tan re-export yapan ince dosyalar olur. Server'a özel dışa aktarımlar için `index.server.ts` önerilir."
  - question: "FSD açısından bu public API'nin sorunu nedir?"
    lang: ts
    code: |-
      // features/add-to-cart/index.ts
      export * from './ui'
      export * from './model'
    options:
      - "`index.ts` FSD'de yasaktır"
      - "`export *` dilimin neyi sunduğunu gizler ve iç ayrıntıyı sızdırabilir"
      - "Sorun yoktur"
      - "Dilimler arasında göreli import gerekir"
    answer: 1
    explanation: "Dilim dışarıya bir public API açar ve dışarıdaki kod yalnızca oradan ulaşır. Adlandırılmış re-export kullanın; dilim içinde göreli, dilimler arasında mutlak import yazın."
---

[Klasör Yapısı ve İsimlendirme](/academy/architecture/folder-structure) rehberinde özelliğe göre dizilimi gördük. **Feature-Sliced Design** *(FSD)* bunun üstüne kural ekler: kodun hangi katmana ait olduğu ve neyi import edebileceği. Bu rehber FSD'nin modelini kısaca anlatıyor, Next.js'e uyarlamasını gösteriyor ve [!virastack] Start'ın yapısıyla karşılaştırıyor.

## Katmanlar

FSD, frontend uygulamaları için bir mimari yöntemdir: projeyi iş gereksinimleri değişirken anlaşılır ve kararlı tutmayı hedefleyen kurallar ve kurallar topluluğu.[^1] Kod **katmanlara** ayrılır. Yukarıdan aşağıya:[^1][^2]

| Katman | Ne taşır? |
| --- | --- |
| **app** | Uygulamayı çalıştıran kod: routing, giriş noktası, global stil, provider'lar |
| **pages** | Ekranlar ya da rotalar, genelde sayfa başına bir dilim |
| **widgets** | Birden fazla sayfada kullanılan büyük, bağımsız arayüz blokları |
| **features** | Kullanıcıya iş değeri veren etkileşimler |
| **entities** | Ürünün çalıştığı iş kavramları *(kullanıcı, ürün)* |
| **shared** | İş mantığı taşımayan temel kod: API client'ı, UI kiti, yardımcılar, yapılandırma |

Eski bir **processes** katmanı da vardı. Spesifikasyon artık kullanılmamasını ve içeriğinin `features` ile `app`'e taşınmasını öneriyor.[^2] Katmanların hepsi zorunlu değil: çoğu proje en az `shared`, `pages` ve `app` kullanır, `widgets` ile `entities` isteğe bağlıdır.[^2]

## Dilim ve bölüm

Her katman **dilimlere** *(slice)* ayrılır. Dilim kodu iş alanına göre gruplar, adı serbesttir. `app` ve `shared` dilimsizdir. Dilimin içi ise teknik amaca göre **bölümlere** *(segment)* ayrılır. Yaygın adlar `ui`, `api`, `model` *(şema, store, iş mantığı)*, `lib` ve `config`'dir ama standart değildir.[^1]

```text
features/
  add-to-cart/
    ui/
    api/
    model/
    index.ts
```

## Tek kural: aşağıya doğru import

Bir katmandaki modül yalnızca kendi altındaki katmanlardan import edebilir. Aynı katmandaki dilimler de birbirini import edemez.[^1][^2] Yani `features`, `entities` ve `shared`'i bilir; tersi olmaz.

Her dilim dışarıya bir **public API** açar, genelde bir `index` dosyası. Dışarıdaki kod dilime yalnızca buradan ulaşır; böylece dilimin iç yapısı değişince geri kalan kod etkilenmez.[^3] İki uyarı: `export *` dilimin neyi sunduğunu gizler ve iç ayrıntıyı sızdırabilir, ayrıca dilim içinde göreli, dilimler arasında mutlak import kullanılmalıdır.[^3]

> [!TIP]
>
> Dokümana göre `index` dosyaları `shared/ui` ve `shared/lib`'de tree shaking'i zorlaştırabilir.[^3] Bu tartışma [Klasör Yapısı ve İsimlendirme](/academy/architecture/folder-structure) rehberindeki "Import kuralları" bölümünde.

## Next.js ile

[!nextjs] Next.js'in `app` ve `pages` adları FSD katmanlarıyla çakışır. FSD dokümanı iki katmanı `_app` ve `_pages` diye yeniden adlandırmayı, Next.js'in `app/` klasörünü ise proje kökünde tutmayı önerir. Rota dosyaları FSD kodunu yeniden dışa aktaran ince dosyalar olur:[^4]

```text
app/                     # Next.js rotaları (kök)
  example/page.tsx       # @/_pages/example'dan re-export
src/
  _app/  _pages/  widgets/  features/  entities/  shared/
```

Bir dilim hem client hem yalnızca server'da çalışan modül içeriyorsa, server'a özel dışa aktarımları `index.ts` yerine `index.server.ts`'e koymanız önerilir.[^4]

## ViraStack Start'ta

[!virastack] Start şablonlarında *(Next.js ve TanStack Start)* ViraStack AI'nın mimari kuralı geçerlidir. Kod önce `features/<feature>/` altında başlar, ikinci bir özellik ihtiyaç duyunca `src/` altındaki ortak klasörlere taşınır. Bir özellik yalnızca ihtiyaç duyduğu alt klasörleri açar: `api`, `components`, `constants`, `helpers`, `hooks`, `icons`, `schemas`, `stores`, `types`, Next.js'te ayrıca `actions`. Özellikler birbirini import etmez. Import'lar tek yönlü akar: ortak klasörler, sonra özellikler, sonra rotalar. Rota dosyaları yalnızca veri yükler, metadata belirler ve feature component'lerini çizer.[^5]

Kural FSD'den söz etmez. Ortak noktaları özellik dilimleri, dilimlerin birbirini import etmemesi ve tek yönlü import akışıdır. Start'ta FSD'nin **katmanları** *(`pages`, `widgets`, `entities`)* ve dilim başına bir **public API** dosyası yoktur; ortak kod `src/` altında düz klasörlerde durur.[^5] FSD kademeli benimsenebildiği için ekip ve kod büyürse katman kuralı sonradan eklenebilir.[^1] Bu karşılaştırma bu rehberin yorumudur.

## Ne zaman gerekmez?

> [!CAUTION]
>
> FSD dokümanının kendi önerisi: mevcut mimari işe yarıyorsa değiştirmeye değmeyebilir. Yöntem uygulamalar içindir, kütüphaneler için değil. Geçiş için işaret, mimarinin sorun çıkarmaya başlamasıdır: proje özellik eklemeyi yavaşlatacak kadar iç içe geçmiş ya da ekibe çok sayıda yeni kişi katılmıştır.[^1]
>
> Küçük bir projede feature klasörleri ve tek yönlü import kuralı çoğu zaman yeter. Katman kuralını ihtiyaç doğunca ekleyin.

## Kaynaklar

1. [Feature-Sliced Design: Overview](https://feature-sliced.design/docs/get-started/overview) *(doc)* — FSD'nin tanımı, katmanlar, dilim ve bölüm, import kuralı, kademeli benimseme ve ne zaman gerekmediği.
2. [Feature-Sliced Design: Layers](https://feature-sliced.design/docs/reference/layers) *(doc)* — Katmanların görevleri, `processes`'in kullanımdan kalkması, isteğe bağlı katmanlar ve import kuralı.
3. [Feature-Sliced Design: Public API](https://feature-sliced.design/docs/reference/public-api) *(doc)* — Dilimin dışa açılan sözleşmesi, `export *` ve döngüsel import uyarıları, `index` dosyalarının tree shaking etkisi.
4. [Feature-Sliced Design: Usage with Next.js](https://feature-sliced.design/docs/guides/tech/with-nextjs) *(doc)* — `app` ve `pages` çakışması, `_app` ve `_pages` adları, kökte `app/` klasörü ve `index.server.ts`.
5. [ViraStack AI: architecture.md](https://github.com/virastack/ai/blob/main/templates/rules/architecture.md) *(repo)* — Start şablonlarındaki klasör ağacı, `features/<feature>/` bölümleri ve import kuralları.
