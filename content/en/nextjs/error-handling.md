---
title: "Error handling"
description: "Expected errors, error.tsx and retry, catchError and notFound."
lastVerified: "2026-11-17"
translationKey: "nextjs/error-handling"
quiz:
  - question: "If the product does not exist, what is shown?"
    lang: tsx
    code: |-
      try {
        const product = await getProduct(slug);
        if (!product) notFound();
        return <h1>{product.name}</h1>;
      } catch {
        return <p>Something went wrong.</p>;
      }
    options:
      - "\"Something went wrong.\", because `notFound()` works by throwing and the `catch` catches it"
      - "`not-found.tsx`"
      - "An empty page"
      - "`error.tsx`"
    answer: 0
    explanation: "`notFound()` and `redirect()` work by throwing internally. Called inside a `try` block, they are caught by the `catch` and do nothing; call them outside `try`/`catch`."
  - question: "What is the difference between `retry()` in `error.tsx` and `reset()` in older examples?"
    options:
      - "They do the same thing"
      - "`reset()` refetches data, `retry()` reloads the page"
      - "`retry()` only works in `global-error.tsx`"
      - "`retry()` refetches the segment's data and re-renders; `reset()` only clears the error state"
    answer: 3
    explanation: "`retry()` became stable in 16.3 and re-renders after fetching the data again. `reset()` only clears the error state and does not refetch."
  - question: "`notFound()` is called in a child component after the page has started streaming. What happens?"
    options:
      - "The response turns into `404`"
      - "The response stays `200`; Next.js adds a `noindex` meta tag to the page"
      - "The response becomes `500`"
      - "A server-side HTTP redirect happens"
    answer: 1
    explanation: "Once streaming has started, the server has committed to a `200` status and cannot switch to `404`. Next.js adds `<meta name=\"robots\" content=\"noindex\">` so search engines do not index the page."
---

## Two kinds of error

Next.js splits errors in two and handles them differently:[^1]

| Kind | Example | How it is handled |
| :-- | :-- | :-- |
| An expected error | An invalid coupon, out of stock, a product that is not there | Return it as a value, or call `notFound()` |
| An unexpected error | The database went down, a bug in the code | `throw` it and let an error boundary catch it |

## Expected errors: return a value

Do not `throw` for a validation error in a Server Action; return a message to `useActionState`. The documentation recommends modelling the error as a return value rather than using `try`/`catch` and `throw` in that case.[^1] You saw the example in the [Server Actions](/academy/nextjs/server-actions) lesson.

The same reasoning holds in a Server Component: if the response failed, render a message.

```tsx
async function Reviews({ slug }: { slug: string }) {
  const res = await fetch(`https://api.example.com/reviews/${slug}`);
  if (!res.ok) return <p>Reviews cannot be loaded right now.</p>;

  const reviews: Review[] = await res.json();
  return <ReviewList reviews={reviews} />;
}
```

## Not found: notFound

When somebody arrives at a product that does not exist, call `notFound()`. The nearest `not-found.tsx` is shown.[^1] `ProductDetails` is rendered inside the page's `<Suspense>`, as in the [Navigation and prefetching](/academy/nextjs/navigation-and-prefetching) lesson.

```tsx
// app/products/[slug]/page.tsx
import { notFound } from "next/navigation";

async function ProductDetails({ params }: Pick<PageProps<"/products/[slug]">, "params">) {
  const { slug } = await params;
  const product = await getProduct(slug);
  if (!product) notFound();

  return <h1>{product.name}</h1>;
}
```

```tsx
// app/products/[slug]/not-found.tsx
import Link from "next/link";

export default function ProductNotFound() {
  return (
    <>
      <h1>Product not found</h1>
      <Link href="/products">All products</Link>
    </>
  );
}
```

> [!NOTE]
>
> Once the page has started streaming, the server is committed to the `200` status code, and a `notFound()` called afterwards cannot turn it into a `404`. Next.js then adds `<meta name="robots" content="noindex">` to the page and the search engine does not index it. In the same way, a `redirect()` during streaming becomes a client-side redirect rather than an HTTP one.[^2] In this guide's project application, `/products/nope` behaved exactly like this.

> [!WARNING]
>
> `notFound()` and `redirect()` work by throwing internally. Call them inside a `try` block and the `catch` swallows them and they do nothing. Call them outside `try`/`catch`.[^3]

## Unexpected errors: error.tsx

Adding an `error.tsx` to a segment wraps that segment in an Error Boundary. The error travels up to the nearest boundary above, which lets you confine it to one part of the page. Error boundaries have to be Client Components.[^4]

```tsx
// app/products/error.tsx
"use client";

import { useEffect } from "react";

export default function ProductsError({
  error,
  retry,
}: {
  error: unknown;
  retry: () => void;
}) {
  useEffect(() => {
    console.error(error); // send it to an error tracking service
  }, [error]);

  return (
    <>
      <h2>Products could not be loaded.</h2>
      <button onClick={() => retry()}>Try again</button>
    </>
  );
}
```

Three details:[^4]

- `retry()` **fetches the segment's data again** and re-renders it. It became stable in 16.3. The `reset()` in older examples only clears the error state and does not refetch.
- The type of `error` is `unknown`. Narrow it before reading `message` or `digest`. An error from a Server Component is an `Error` instance, and the documentation recommends narrowing with `instanceof Error`. If you name the component `Error`, that name shadows the global class and the check always returns `false`; pick a name like `ProductsError` *(see [Error monitoring](/academy/production/error-monitoring))*.
- In production, Server Component errors arrive with a generic message so that no detail leaks. `error.digest` lets you find the matching entry in the server logs.

To catch errors in the root layout there is `app/global-error.tsx`. Because it replaces the root layout, it writes its own `<html>` and `<body>` tags.[^1]

## At component level: catchError

To protect a single section of a page *(the recommendations, the reviews)* you can use `catchError` instead of the file convention. It became stable in 16.3.[^5]

```tsx
// components/section-boundary.tsx
"use client";

import { catchError, type ErrorInfo } from "next/error";

function SectionError(props: { title: string }, { retry }: ErrorInfo) {
  return (
    <div role="alert">
      <p>{props.title} could not be loaded.</p>
      <button onClick={() => retry()}>Try again</button>
    </div>
  );
}

export default catchError(SectionError);
```

```tsx
<SectionBoundary title="Suggestions">
  <Recommendations />
</SectionBoundary>
```

How it differs from an Error Boundary class of your own: it does not catch `redirect()` and `notFound()` by accident, `retry()` refetches the data, and the error state clears itself when you move to another page.[^5]

## What an error boundary does not catch

Error boundaries catch errors during render. An error inside an `onClick` is not caught; catch it with `try`/`catch` and hold it in state. An error thrown inside `startTransition` does reach the nearest boundary.[^1] Collecting errors in production is the subject of the [Getting to production](/academy/production) guide.

## Try it yourself

- Write `throw new Error("db down")` inside `getProducts`. Does `error.tsx` appear? Is the header still there?
- Change it to throw only on the first call and press **Try again**.
- Run it with `next build && next start` and look at the `error` object's message. Is it the same as in development?
- Put `notFound()` inside a `try` block. What happens?

## Going deeper

- **Official docs:** the "Error Handling" page; expected and unexpected errors, nested boundaries and `global-error`.[^1]
- **Official docs:** the `error.js` reference; the difference between `retry` and `reset`, and a custom error boundary example.[^4]
- **Official docs:** React's account of the Error Boundary; the errors a boundary catches and the ones it does not.[^6]

## Sources

1. [Next.js: Error Handling](https://nextjs.org/docs/app/getting-started/error-handling) *(doc)* — Expected errors, `notFound`, nested `error.js`, `catchError`, event handler errors and `global-error`.
2. [Next.js: Streaming, Status codes](https://nextjs.org/docs/app/guides/streaming#status-codes) *(doc)* — The behaviour of `notFound()` and `redirect()` after streaming has started, and the `noindex` meta tag.
3. [Next.js: redirect](https://nextjs.org/docs/app/api-reference/functions/redirect) *(doc)* — `redirect` working by throwing, and being called outside a `try` block.
4. [Next.js: error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error) *(doc)* — The `error`, `error.digest`, `retry` and `reset` props, the generic message in production, and the version history.
5. [Next.js: catchError](https://nextjs.org/docs/app/api-reference/functions/catchError) *(doc)* — An error boundary at component level, `retry`, and getting along with the framework's own errors.
6. [React: Catching rendering errors with an Error Boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary) *(doc)* — How an Error Boundary works and what its limits are.
