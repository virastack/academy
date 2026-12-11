---
title: "Setup"
description: "Installing Vitest, jsdom and React Testing Library."
lastVerified: "2026-12-11"
translationKey: "vitest/setup"
quiz:
  - question: "Running the test gives this error. Why?"
    lang: text
    code: |-
      ReferenceError: document is not defined
    options:
      - "The setup file was not loaded"
      - "`@testing-library/dom` is not installed"
      - "The test file's name has no `.test.`"
      - "The test environment is still the default `node`; add `environment: \"jsdom\"`"
    answer: 3
    explanation: "Vitest's default environment is `node`, which has no `document`. Add `environment: \"jsdom\"` to the `test` block."
  - question: "What causes this error?"
    lang: text
    code: |-
      Invalid Chai property: toBeInTheDocument
    options:
      - "`toBeInTheDocument` was removed in Vitest 5"
      - "jsdom is not installed"
      - "The setup file was not loaded, so the `@testing-library/jest-dom/vitest` import never ran"
      - "An `await` is missing in the test"
    answer: 2
    explanation: "The setup file's `import \"@testing-library/jest-dom/vitest\"` adds the jest-dom matchers to Vitest. Check the `setupFiles` path."
  - question: "You use `globals: false`. What else must you add to the setup file?"
    options:
      - "`environment: \"node\"`"
      - "Nothing"
      - "`vi.useFakeTimers()`"
      - "`afterEach(() => cleanup())`; React Testing Library's automatic cleanup relies on a global `afterEach`"
    answer: 3
    explanation: "With `globals: false` you import `test`, `expect` and `vi` from `vitest` in every file. Automatic cleanup does not run without a global `afterEach`, so call `cleanup` yourself in the setup file."
---

## Requirements

- Node.js 22.22.2, 24.15 or 26 and newer.
- Vite 6.4 or newer.
- React 18 or 19.

Vitest 5 needs Node.js 22.12 and Vite 6.4.[^1] As of December 2026, jsdom 31 needs Node.js 22.22.2, 24.15 or 26 and newer, so the highest Node.js requirement comes from jsdom.[^2] If your project was created with Vite, no extra setup is needed.

## Install the packages

```command
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

| Package | What it's for |
| --- | --- |
| `vitest` | The test runner |
| `jsdom` | The DOM environment |
| `@testing-library/react` | `render`, `screen` and `renderHook` |
| `@testing-library/dom` | React Testing Library's peer dependency |
| `@testing-library/jest-dom` | The DOM matchers |
| `@testing-library/user-event` | User interaction |

> [!WARNING]
>
> Install the `@testing-library/dom` package separately. React Testing Library does not install it for you.[^3]

## The Vitest setting

Add a `test` block to `vite.config.ts`. Take the `defineConfig` function from the `vitest/config` package.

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

| Setting | Meaning |
| --- | --- |
| `environment: "jsdom"` | The tests run in the jsdom environment. Because the default environment is `node`, `document` is undefined without this setting.[^4] |
| `globals: true` | You use the `describe`, `test`, `expect` and `vi` functions without importing them.[^5] |
| `setupFiles` | The file that runs before every test file.[^6] |

## The setup file

Create `src/vitest.setup.ts`:

```ts
import "@testing-library/jest-dom/vitest";
```

This line adds matchers such as `toBeInTheDocument` to Vitest.[^7]

## TypeScript types

Add two packages to the `types` list in `tsconfig.app.json`. If your project has a single `tsconfig.json`, use that file.[^5]

```json
{
  "compilerOptions": {
    "types": ["vite/client", "vitest/globals", "@testing-library/jest-dom"]
  }
}
```

## The scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

| Command | Behaviour |
| --- | --- |
| `npm test` | Watch mode. When a file changes, the related tests run again.[^8] |
| `npm run test:run` | Runs the tests once. Use this one in CI. |

Vitest writes its report files to the `.vitest` folder. Add that folder to `.gitignore`:[^1]

```bash
.vitest/
```

## The first test

For our e-commerce example, create the `Product` type first. File: `src/types.ts`.

```ts
export type Product = {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
};
```

Write a function that formats the price in euros. File: `src/format-price.ts`.

```ts
export function formatPrice(price: number): string {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "EUR",
  }).format(price);
}
```

Write a component that shows the product's name and price. File: `src/ProductCard.tsx`.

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

Now write the test. File: `src/ProductCard.test.tsx`.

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

Run the test:

```bash
npm run test:run
```

If the test passes, the setup is done. Vitest runs the files whose names contain `.test.` or `.spec.`.[^9] Put the test file next to the file it tests.

<details>
<summary>Common setup errors</summary>

- `document is not defined`: the test environment is still `node`. Add the `environment: "jsdom"` setting.
- `Invalid Chai property: toBeInTheDocument`: the setup file was not loaded. Check the `setupFiles` path.
- TypeScript complains about `toBeInTheDocument`: the setup file is outside the tsconfig `include` list, or it is a `.js` file. Make it `.ts` and keep it inside `include` *(in the Vite template the `src` folder is enough)*.[^7]
- `Cannot find module '@testing-library/dom'`: the peer dependency is missing. Install the package.

</details>

<details>
<summary>globals: false and Next.js</summary>

- If you use `globals: false`, import the `test`, `expect` and `vi` functions from the `vitest` package in every test file. React Testing Library's automatic cleanup depends on the global `afterEach` function, so in that case call `afterEach(() => cleanup())` in the setup file.[^5]
- In Next.js projects Vitest works for Client Components and synchronous Server Components. Use an E2E test for `async` Server Components.[^10]

</details>

## Try it yourself

- Create the file `src/format-price.test.ts`.
- Test that `formatPrice(0)` returns `€0.00`.
- Break the expected value on purpose. Watch the test fail.
- Fix the expected value. Watch the test pass.

## Sources

1. [Vitest: Getting Started](https://vitest.dev/guide/) *(doc)* — The Vite and Node requirements, the install command and the `.vitest` folder.
2. [jsdom: package.json](https://github.com/jsdom/jsdom/blob/main/package.json) *(repo)* — The `engines` field: jsdom 31 needs Node.js 22.22.2, 24.15 or 26 and newer.
3. [React Testing Library: Introduction](https://testing-library.com/docs/react-testing-library/intro) *(doc)* — Installing `@testing-library/react`, and the `@testing-library/dom` peer dependency.
4. [Vitest: environment](https://vitest.dev/config/environment) *(doc)* — The default `node` environment, and installing jsdom separately.
5. [Vitest: globals](https://vitest.dev/config/globals) *(doc)* — The `globals` setting, the `vitest/globals` type and React Testing Library's automatic cleanup.
6. [Vitest: setupFiles](https://vitest.dev/config/setupfiles) *(doc)* — Setup files running before every test file.
7. [jest-dom](https://github.com/testing-library/jest-dom) *(repo)* — The `@testing-library/jest-dom/vitest` import for Vitest.
8. [Vitest: Features](https://vitest.dev/guide/features) *(doc)* — Only the related tests re-running in watch mode.
9. [Vitest: include](https://vitest.dev/config/include) *(doc)* — The default test file pattern: `.test.` and `.spec.`.
10. [Next.js: Testing with Vitest](https://nextjs.org/docs/app/guides/testing/vitest) *(doc)* — `async` Server Components not being supported by Vitest, and the E2E recommendation.
