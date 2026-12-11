---
title: "Kurulum"
description: "Vitest, jsdom ve React Testing Library kurulumu."
lastVerified: "2026-12-11"
translationKey: "vitest/setup"
quiz:
  - question: "Testi çalıştırınca bu hatayı alıyorsunuz. Sebebi nedir?"
    lang: text
    code: |-
      ReferenceError: document is not defined
    options:
      - "Setup dosyası yüklenmemiş"
      - "`@testing-library/dom` kurulu değil"
      - "Test dosyasının adında `.test.` yok"
      - "Test ortamı varsayılan `node` olarak kalmış; `environment: \"jsdom\"` eklenmeli"
    answer: 3
    explanation: "Vitest'in varsayılan ortamı `node`'dur ve orada `document` yoktur. `test` bloğuna `environment: \"jsdom\"` ekleyin."
  - question: "Bu hatanın sebebi nedir?"
    lang: text
    code: |-
      Invalid Chai property: toBeInTheDocument
    options:
      - "`toBeInTheDocument` Vitest 5'te kaldırıldı"
      - "jsdom kurulu değil"
      - "Setup dosyası yüklenmemiş; `@testing-library/jest-dom/vitest` import'u çalışmamış"
      - "Testte `await` eksik"
    answer: 2
    explanation: "jest-dom matcher'larını Vitest'e setup dosyasındaki `import \"@testing-library/jest-dom/vitest\"` ekler. `setupFiles` yolunu kontrol edin."
  - question: "`globals: false` kullanıyorsunuz. Setup dosyasına ayrıca ne eklemelisiniz?"
    options:
      - "`environment: \"node\"`"
      - "Hiçbir şey"
      - "`vi.useFakeTimers()`"
      - "`afterEach(() => cleanup())`; React Testing Library'nin otomatik temizliği global `afterEach`'e bağlıdır"
    answer: 3
    explanation: "`globals: false` ile `test`, `expect` ve `vi`'yi her dosyada `vitest`'ten import edersiniz. Otomatik temizlik global `afterEach` olmadan çalışmaz; setup dosyasında `cleanup`'ı kendiniz çağırın."
---

## Gereksinimler

- Node.js 22.22.2, 24.15 veya 26 ve üstü.
- Vite 6.4 veya üstü.
- React 18 veya 19.

Vitest 5, Node.js 22.12 ve Vite 6.4 ister.[^1] Aralık 2026 itibarıyla jsdom 31 ise Node.js 22.22.2, 24.15 ya da 26 ve üstünü ister; en yüksek Node.js gereksinimi bu yüzden jsdom'dan gelir.[^2] Projeniz Vite ile oluşturulduysa ek bir ayar gerekmez.

## Paketleri kurun

```command
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

| Paket | Ne için |
| --- | --- |
| `vitest` | Test runner |
| `jsdom` | DOM ortamı |
| `@testing-library/react` | `render`, `screen` ve `renderHook` |
| `@testing-library/dom` | React Testing Library'nin peer dependency paketi |
| `@testing-library/jest-dom` | DOM matcher'ları |
| `@testing-library/user-event` | Kullanıcı etkileşimi |

> [!WARNING]
>
> `@testing-library/dom` paketini ayrıca kurun. React Testing Library bu paketi kendisi kurmaz.[^3]

## Vitest ayarı

`vite.config.ts` dosyasına bir `test` bloğu ekleyin. `defineConfig` fonksiyonunu `vitest/config` paketinden alın.

```ts
import react from "@vitejs/plugin-react";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./src/vitest.setup.ts"],
  },
});
```

| Ayar | Anlamı |
| --- | --- |
| `environment: "jsdom"` | Testler jsdom ortamında çalışır. Varsayılan ortam `node` olduğu için bu ayar olmadan `document` tanımsız olur.[^4] |
| `globals: true` | `describe`, `test`, `expect` ve `vi` fonksiyonlarını import etmeden kullanırsınız.[^5] |
| `setupFiles` | Her test dosyasından önce çalışan dosya.[^6] |

## Setup dosyası

`src/vitest.setup.ts` dosyasını oluşturun:

```ts
import "@testing-library/jest-dom/vitest";
```

Bu satır `toBeInTheDocument` gibi matcher'ları Vitest'e ekler.[^7]

## TypeScript tipleri

`tsconfig.app.json` dosyasındaki `types` listesine iki paket ekleyin. Projenizde tek bir `tsconfig.json` varsa o dosyayı kullanın.[^5]

```json
{
  "compilerOptions": {
    "types": ["vite/client", "vitest/globals", "@testing-library/jest-dom"]
  }
}
```

## Script'ler

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

| Komut | Davranış |
| --- | --- |
| `npm test` | Watch mode. Dosya değişince ilgili testler tekrar çalışır.[^8] |
| `npm run test:run` | Testleri bir kez çalıştırır. CI ortamında bunu kullanın. |

Vitest, rapor dosyalarını `.vitest` klasörüne yazar. Bu klasörü `.gitignore` dosyasına ekleyin:[^1]

```bash
.vitest/
```

## İlk test

E-ticaret örneğimiz için önce `Product` tipini oluşturun. Dosya: `src/types.ts`.

```ts
export type Product = {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
};
```

Fiyatı euro olarak biçimlendiren bir fonksiyon yazın. Dosya: `src/format-price.ts`.

```ts
export function formatPrice(price: number): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "EUR",
  }).format(price);
}
```

Ürün adını ve fiyatını gösteren bir component yazın. Dosya: `src/ProductCard.tsx`.

```tsx
import { formatPrice } from "./format-price";
import type { Product } from "./types";

export function ProductCard({ product }: { product: Product }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>{formatPrice(product.price)}</p>
    </article>
  );
}
```

Şimdi testi yazın. Dosya: `src/ProductCard.test.tsx`.

```tsx
import { render, screen } from "@testing-library/react";
import { ProductCard } from "./ProductCard";

test("shows the product name and price", () => {
  render(
    <ProductCard
      product={{ id: 1, name: "Wireless Headphones", price: 1299, inStock: true }}
    />,
  );

  expect(
    screen.getByRole("heading", { name: "Wireless Headphones" }),
  ).toBeInTheDocument();
  expect(screen.getByText("€1,299.00")).toBeInTheDocument();
});
```

Testi çalıştırın:

```bash
npm run test:run
```

Test geçerse kurulum tamamdır. Vitest, adında `.test.` veya `.spec.` geçen dosyaları çalıştırır.[^9] Test dosyasını, test ettiğiniz dosyanın yanına koyun.

<details>
<summary>Sık kurulum hataları</summary>

- `document is not defined`: Test ortamı `node` olarak kalmış. `environment: "jsdom"` ayarını ekleyin.
- `Invalid Chai property: toBeInTheDocument`: Setup dosyası yüklenmemiş. `setupFiles` yolunu kontrol edin.
- TypeScript `toBeInTheDocument` için hata verir: Setup dosyası tsconfig'in `include` listesinin dışında kalmış ya da `.js` uzantılı. Dosyayı `.ts` yapın ve `include` kapsamına alın *(Vite şablonunda `src` klasörü yeterli)*.[^7]
- `Cannot find module '@testing-library/dom'`: Peer dependency eksik. Paketi kurun.

</details>

<details>
<summary>globals: false ve Next.js</summary>

- `globals: false` kullanırsanız her test dosyasında `test`, `expect` ve `vi` fonksiyonlarını `vitest` paketinden import edin. React Testing Library'nin otomatik temizliği global `afterEach` fonksiyonuna bağlıdır. Bu durumda setup dosyasında `afterEach(() => cleanup())` çağırın.[^5]
- Next.js projelerinde Vitest, Client Component ve senkron Server Component testleri için çalışır. `async` Server Component'ler için E2E test kullanın.[^10]

</details>

## Kendin dene

- `src/format-price.test.ts` dosyası oluşturun.
- `formatPrice(0)` ifadesinin `€0.00` döndürdüğünü test edin.
- Beklenen değeri bilerek bozun. Testin başarısız olduğunu görün.
- Beklenen değeri düzeltin. Testin geçtiğini görün.

## Kaynaklar

1. [Vitest: Getting Started](https://vitest.dev/guide/) *(doc)* — Vite ve Node gereksinimleri, kurulum komutu ve `.vitest` klasörü.
2. [jsdom: package.json](https://github.com/jsdom/jsdom/blob/main/package.json) *(repo)* — `engines` alanı: jsdom 31 için Node.js 22.22.2, 24.15 ya da 26 ve üstü.
3. [React Testing Library: Introduction](https://testing-library.com/docs/react-testing-library/intro) *(doc)* — `@testing-library/react` kurulumu ve `@testing-library/dom` peer dependency'si.
4. [Vitest: environment](https://vitest.dev/config/environment) *(doc)* — Varsayılan `node` ortamı ve jsdom'un ayrıca kurulması.
5. [Vitest: globals](https://vitest.dev/config/globals) *(doc)* — `globals` ayarı, `vitest/globals` tipi ve React Testing Library'nin otomatik temizliği.
6. [Vitest: setupFiles](https://vitest.dev/config/setupfiles) *(doc)* — Setup dosyalarının her test dosyasından önce çalışması.
7. [jest-dom](https://github.com/testing-library/jest-dom) *(repo)* — Vitest ile `@testing-library/jest-dom/vitest` import'u.
8. [Vitest: Features](https://vitest.dev/guide/features) *(doc)* — Watch mode'da yalnızca ilgili testlerin yeniden çalışması.
9. [Vitest: include](https://vitest.dev/config/include) *(doc)* — Varsayılan test dosyası deseni: `.test.` ve `.spec.`.
10. [Next.js: Testing with Vitest](https://nextjs.org/docs/app/guides/testing/vitest) *(doc)* — `async` Server Component'lerin Vitest ile desteklenmemesi ve E2E önerisi.
