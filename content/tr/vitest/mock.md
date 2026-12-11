---
title: "Mock"
description: "vi.fn, vi.mock ve MSW ile API mock'u."
lastVerified: "2026-12-11"
translationKey: "vitest/mock"
quiz:
  - question: "Bu mock neden çalışmaz?"
    lang: tsx
    code: |-
      const fakeTrack = vi.fn();

      vi.mock(import("./analytics"), () => ({ trackEvent: fakeTrack }));
    options:
      - "Vitest `vi.mock`'u dosyanın başına taşır (hoisting); fabrika çalıştığında `fakeTrack` henüz tanımlı değildir"
      - "`import()` biçimi desteklenmez"
      - "`vi.fn()` modül mock'unda kullanılamaz"
      - "`trackEvent` export edilmemiş"
    answer: 0
    explanation: "`vi.mock` import'lardan önce çalışır. Bu yüzden fabrika fonksiyonunda dosyadaki diğer değişkenleri kullanamazsınız. `vi.fn()`'i fabrikanın içinde oluşturun ya da değişkeni `vi.hoisted` ile tanımlayın."
  - question: "Dersteki kurulumla (`environment: \"jsdom\"`, handler'lar `https://api.shop.test` için, `onUnhandledFrame: \"error\"`) bu satır testte neden başarısız olur?"
    lang: ts
    code: |-
      await fetch("/products");
    options:
      - "`fetch` jsdom'da yoktur"
      - "MSW göreli URL'leri hiçbir zaman yakalayamaz"
      - "jsdom göreli URL'yi çözümleyemez ve `Failed to parse URL` hatası verir"
      - "İstek `http://localhost:3000/products`'a gider ve hiçbir handler'a uymaz"
    answer: 3
    explanation: "jsdom'da göreli URL sayfanın adresine göre çözümlenir; Vitest bu adresi `http://localhost:3000/` kabul eder. Handler başka bir adres için tanımlı olduğundan MSW isteği eşleşmeyen istek olarak reddeder. Uygulama kodunda ve handler'da aynı tam URL'yi kullanın."
  - question: "`ProductCard` testinde hangisi mock'lanmalıdır?"
    options:
      - "Kartın içinde kullanılan kendi `PriceTag` component'iniz"
      - "Test ettiğiniz `ProductCard`'ın kendisi"
      - "`navigator.sendBeacon` çağıran analitik modülü"
      - "React Testing Library'nin `render` fonksiyonu"
    answer: 2
    explanation: "Ağ istekleri, analitik ve yan etkisi olan tarayıcı API'leri mock'lanır. Kendi alt component'lerinizi, test ettiğiniz component'i ve React ya da Testing Library fonksiyonlarını mock'lamayın."
---

## Mock nedir?

Mock, gerçek bir bağımlılığın yerine geçen test kopyasıdır. Testin kontrolünü elinize verir. Gerçek bir ağ isteği, gerçek bir analitik servisi veya gerçek bir zamanlayıcı kullanmazsınız.

### Neyi mock'lamalı?

> [!DO]
>
> - Ağ istekleri (API çağrıları).
> - Analitik ve loglama servisleri.
> - Tarayıcıda olmayan veya yan etkisi olan API'ler (`window.open`, `navigator.sendBeacon`).
> - Zaman (`setTimeout`, `Date`).

> [!DONT]
>
> - Kendi alt component'lerinizi. Kullanıcı bunları ekranda gerçek halleriyle görür.
> - Test ettiğiniz component'in kendisini.
> - React veya Testing Library fonksiyonlarını.

## vi.fn: sahte fonksiyon

`vi.fn()` çağrıları kaydeden bir fonksiyon üretir. Callback prop'larını test etmek için kullanılır. Önceki adımlarda `onAddToCart` ve `onApply` için kullandınız.

| Kod | Anlamı |
| --- | --- |
| `vi.fn()` | Boş sahte fonksiyon. `undefined` döner. |
| `vi.fn().mockReturnValue(5)` | Her çağrıda `5` döner. |
| `vi.fn().mockResolvedValue(data)` | `Promise.resolve(data)` döner. Async fonksiyonlar için. |
| `vi.fn().mockRejectedValue(new Error("hata"))` | Reddedilen Promise döner. |

Bu tablodaki dönüş değerleri için bkz. [^1]

```tsx
const loadProducts = vi.fn().mockResolvedValue(products);

render(<ProductList loadProducts={loadProducts} onAddToCart={vi.fn()} />);
await screen.findAllByRole("article");

expect(loadProducts).toHaveBeenCalledTimes(1);
```

| Kontrol | Anlamı |
| --- | --- |
| `toHaveBeenCalled()` | En az bir kez çağrıldı. |
| `toHaveBeenCalledTimes(n)` | Tam `n` kez çağrıldı. |
| `toHaveBeenCalledWith(...)` | Bu argümanlarla en az bir kez çağrıldı. |
| `not.toHaveBeenCalled()` | Hiç çağrılmadı. |

## vi.mock: modülü mock'lama

Ürün butonu, her tıklamada analitik olayı gönderir:

```tsx
import { trackEvent } from "./analytics";
import type { Product } from "./types";

type AddToCartButtonProps = {
  product: Product;
  onAdd: (product: Product) => void;
};

export function AddToCartButton({ product, onAdd }: AddToCartButtonProps) {
  function handleClick() {
    onAdd(product);
    trackEvent("add_to_cart", { productId: product.id });
  }

  return (
    <button type="button" onClick={handleClick}>
      Add to cart
    </button>
  );
}
```

`trackEvent` fonksiyonu `navigator.sendBeacon` çağırır. jsdom bu API'yi sunmaz. Mock olmadan test hata verir. Modülü mock'layın:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { AddToCartButton } from "./AddToCartButton";
import { trackEvent } from "./analytics";
import type { Product } from "./types";

vi.mock(import("./analytics"));

const keyboard: Product = {
  id: 2,
  name: "Mechanical Keyboard",
  price: 2199,
  inStock: true,
};

test("adds the product and sends the analytics event", async () => {
  const user = userEvent.setup();
  const onAdd = vi.fn();
  render(<AddToCartButton product={keyboard} onAdd={onAdd} />);

  await user.click(screen.getByRole("button", { name: "Add to cart" }));

  expect(onAdd).toHaveBeenCalledWith(keyboard);
  expect(trackEvent).toHaveBeenCalledWith("add_to_cart", { productId: 2 });
});
```

Fabrika fonksiyonu vermezseniz Vitest özgün modülü yükler ve dışa aktardığı her şeyi otomatik olarak mock'lar. Metotlar `undefined` döner.[^2] `import("./analytics")` biçimi yolun yazım hatasını TypeScript'e doğrulatır. Dosya taşınırsa yol ile tipler birlikte güncellenir.[^3]

> [!WARNING]
>
> Vitest `vi.mock` çağrısını dosyanın başına taşır (hoisting); çağrı import'lardan önce çalışır.[^2] Mock'un `fabrika` fonksiyonunda dosyadaki diğer değişkenleri kullanamazsınız.[^3] Çağrıyı dosyanın **en üst seviyesine** yazın. Vitest 5, bir fonksiyonun, bloğun ya da `describe`/`test` callback'inin içindeki `vi.mock` çağrısı için hata fırlatır.[^4]

> [!TIP]
>
> Vitest varsayılan olarak her testten önce mock çağrı geçmişini temizler (`clearMocks`). Bu yüzden bir testteki çağrı sayısı diğer testi etkilemez.[^5]

<details>
<summary>spyOn ve restoreAllMocks</summary>

- `vi.spyOn(nesne, "metot")` mevcut bir metodu izler. Örnek: `vi.spyOn(window, "open").mockImplementation(() => null)`. Böylece "Paylaş" butonunun yeni pencere açtığını test edersiniz.
- `vi.restoreAllMocks()` yalnızca `vi.spyOn` ile oluşturulan spy'ları orijinal haline döndürür. Otomatik mock'lanan modülleri etkilemez.[^3]
- Spy'ı her testten sonra geri almak için `afterEach(() => vi.restoreAllMocks())` yazın.

</details>

## MSW: ağ isteğini mock'lama

Ürünler API'den gelir. `fetch` fonksiyonunu elle mock'lamak yerine [!msw] ([Mock Service Worker](https://mswjs.io)) kullanın.[^6] MSW ağ isteğini yakalar ve sahte yanıt döner.[^7][^8] Uygulama kodunuz gerçek `fetch` kullanmaya devam eder.

Önce API çağrısını yazın:

```ts
import type { Product } from "./types";

export async function fetchProducts(): Promise<Product[]> {
  const response = await fetch("https://api.shop.test/products");

  if (!response.ok) {
    throw new Error("Products could not be loaded.");
  }

  return response.json();
}
```

> [!WARNING]
>
> Testte `fetch("/products")` gibi göreli URL kullanmayın. `vitest@5.1`, jsdom ve MSW 3 ile yapılan denemede istek Vitest'in jsdom için verdiği varsayılan adrese göre `http://localhost:3000/products` olarak çözümlendi. Handler `https://api.shop.test` için tanımlı olduğundan hiçbirine uymadı ve MSW `intercepted a request without a matching request handler` hatası verdi. `environment: "node"`'da ise göreli URL hiç çözümlenemez. Uygulama kodunda ve handler'da aynı tam URL'yi kullanın.

Paketi kurun:[^9]

```command
npm install -D msw
```

Varsayılan yanıtları `src/mocks/handlers.ts` dosyasında tanımlayın. `http` ve `HttpResponse` MSW 3'te `msw/http` yolundan gelir:[^10]

```ts
import { http, HttpResponse } from "msw/http";
import type { Product } from "../types";

export const products: Product[] = [
  { id: 1, name: "Wireless Headphones", price: 1299, oldPrice: 1499, inStock: true },
  { id: 2, name: "Mechanical Keyboard", price: 2199, inStock: true },
  { id: 3, name: "Gaming Mouse", price: 899, inStock: false },
];

export const handlers = [
  http.get("https://api.shop.test/products", () =>
    HttpResponse.json(products),
  ),
];
```

Sunucuyu `src/mocks/server.ts` dosyasında oluşturun:

```ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

Sunucuyu `src/vitest.setup.ts` dosyasında başlatın:

```ts
import "@testing-library/jest-dom/vitest";
import { server } from "./mocks/server";

beforeAll(() => server.listen({ onUnhandledFrame: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

| Satır | Görevi |
| --- | --- |
| `onUnhandledFrame: "error"` | Handler'ı olmayan istek hata verir. Gerçek API'ye yanlışlıkla istek atmazsınız.[^11] |
| `resetHandlers()` | Bir testte eklenen geçici handler'ları siler. Testler birbirini etkilemez. |

> [!NOTE]
>
> MSW 2.x kullanıyorsanız seçeneğin adı `onUnhandledRequest` ve `http` ile `HttpResponse` doğrudan `msw` paketinden import edilir.[^10]

Artık `fetchProducts` fonksiyonunu doğrudan kullanın:

```tsx
import { render, screen } from "@testing-library/react";
import { http, HttpResponse } from "msw/http";
import { fetchProducts } from "./fetch-products";
import { server } from "./mocks/server";
import { ProductList } from "./ProductList";

test("shows the products from the API", async () => {
  render(<ProductList loadProducts={fetchProducts} onAddToCart={vi.fn()} />);

  expect(await screen.findAllByRole("article")).toHaveLength(3);
});

test("shows the empty state when the API returns an empty list", async () => {
  server.use(
    http.get("https://api.shop.test/products", () => HttpResponse.json([])),
  );

  render(<ProductList loadProducts={fetchProducts} onAddToCart={vi.fn()} />);

  expect(await screen.findByText("No products found.")).toBeInTheDocument();
});
```

`server.use` yeni handler'ı mevcut handler'ların önüne ekler. Bu handler `resetHandlers` çağrılana kadar kalır.[^12][^13] `afterEach` içindeki `resetHandlers` çağrısı bu yüzden gereklidir.

> [!TIP]
>
> Aynı handler'ları tarayıcıda geliştirme ortamı için de kullanabilirsiniz. Bu konu bu rehberin kapsamı dışındadır.

## Hangisini kullanmalıyım?

| Durum | Araç |
| --- | --- |
| Callback prop'u | `vi.fn()` |
| Analitik, logger, tarayıcı API'si | `vi.mock` veya `vi.spyOn` |
| API çağrısı | MSW |
| `setTimeout`, `Date` | Fake timers.[^14] |

## Kendin dene

API 500 hatası döndürdüğünde ne olur? Bunu test edin:

- `server.use` ile `https://api.shop.test/products` adresine `new HttpResponse(null, { status: 500 })` döndüren bir handler ekleyin.
- `ProductList` bileşenini `fetchProducts` ile render edin.
- `findByRole("alert")` ile **Products could not be loaded.** mesajını doğrulayın.

## Kaynaklar

1. [Vitest: Mock Functions](https://vitest.dev/api/mock) *(doc)* — `mockReturnValue`, `mockResolvedValue` ve `mockRejectedValue` davranışı.
2. [Vitest: Mocking Modules](https://vitest.dev/guide/mocking/modules) *(doc)* — `vi.mock` hoisting'i, otomatik mock kuralları ve `import()` biçimi.
3. [Vitest: vi](https://vitest.dev/api/vi) *(doc)* — `vi.mock` fabrikasında dış değişken kısıtı, `import()` biçiminde yolun güncellenmesi, `vi.spyOn`, `vi.restoreAllMocks` ve `mockImplementation` davranışı.
4. [Vitest: Migration guide](https://vitest.dev/guide/migration#hoisted-mocking-calls-must-be-at-the-top-level) *(doc)* — Vitest 5'te en üst seviyede olmayan `vi.mock` çağrısının hata fırlatması.
5. [Vitest: clearMocks](https://vitest.dev/config/clearmocks) *(doc)* — Her testten önce `vi.clearAllMocks()` çağrısı ve varsayılan değer.
6. [Kent C. Dodds: Stop mocking fetch](https://kentcdodds.com/blog/stop-mocking-fetch) *(article)* — Kod örnekleri MSW v1 ve Jest kullanır. Ağ sınırını mock'lama fikri bu dersle aynıdır.
7. [Vitest: Mocking Requests](https://vitest.dev/guide/mocking/requests) *(doc)* — MSW kurulumu, `onUnhandledRequest` ve sunucu yaşam döngüsü.
8. [Artem Zakharchenko: Mock Service Worker 2.0](https://gitnation.com/contents/a-sneak-peek-into-mock-service-worker-20) *(video)* — MSW'nin isteği yakalayıp sahte yanıt dönme mantığı. Konuşma 2.0 sürümünü anlatır.
9. [MSW: Quick start](https://mswjs.io/docs/quick-start) *(doc)* — Kurulum, handler tanımı, `setupServer` ve Vitest setup dosyası.
10. [MSW: Migrating from 2.x to 3.x](https://mswjs.io/docs/migrations/2.x-to-3.x) *(doc)* — `msw/http` import yolu, `onUnhandledFrame` adı ve Node 22 gereksinimi.
11. [MSW: server.listen()](https://mswjs.io/docs/api/setup-server/listen) *(doc)* — `onUnhandledFrame` seçeneği ve `"error"` stratejisi.
12. [MSW: server.use()](https://mswjs.io/docs/api/setup-server/use) *(doc)* — Çalışma anında handler ekleme ve kalıcılığı.
13. [MSW: server.resetHandlers()](https://mswjs.io/docs/api/setup-server/reset-handlers) *(doc)* — Argümansız çağrının `server.use` ile eklenen handler'ları silmesi.
14. [Vitest: Mocking](https://vitest.dev/guide/mocking) *(doc)* — Zaman mock'lama ve `vi.useFakeTimers` ile `Date`'in değişmesi.
