---
title: "Masking and regex"
description: "The displayed value, the raw value and @virastack/mask."
lastVerified: "2026-11-17"
translationKey: "forms/masking-and-regex"
quiz:
  - question: "What does this test return?"
    lang: ts
    code: |-
      const vatNumber = /\d{9}/;
      vatNumber.test("abc12345678901234");
    options:
      - "It throws an error"
      - "`true`; without `^` and `$`, any text containing nine digits is accepted"
      - "`false`"
      - "`null`"
    answer: 1
    explanation: "`^` and `$` anchor the start and the end of the text. Forgetting them is the most common mistake; for exactly nine digits write `/^\\d{9}$/`."
  - question: "Which input does the lesson recommend for a phone number field?"
    options:
      - "`<input type=\"range\" />`"
      - "`<input type=\"text\" inputmode=\"numeric\" />`"
      - "`<input type=\"tel\" pattern=\"\\d+\" />`"
      - "`<input type=\"number\" />`"
    answer: 1
    explanation: "Phone, card and IBAN numbers are strings of digits. GOV.UK dropped `type=\"number\"`: screen readers do not recognise it, the mouse wheel changes the value, and long numbers can be rounded. Use a text field with a numeric keyboard."
  - question: "In a form with `zodResolver`, the schema does not run the card number's Luhn check. What makes the mask's own error (`card.invalid`) show up?"
    options:
      - "By registering the field again with `register(\"card\", { validate })`"
      - "By wrapping the resolver as `maskResolver(masks, zodResolver(schema))`"
      - "By setting `mode: \"onChange\"`"
      - "It cannot; the mask's checks only run on the server"
    answer: 1
    explanation: "With a resolver, RHF does not run `register` rules. `maskResolver` runs the schema first, then adds the mask's check on the fields the schema did not reject; the message is a key such as `card.invalid`."
---

## The displayed value and the raw value

A user who types `4111111111111111` into a card field wants to see `4111 1111 1111 1111` on screen; it is easier to read and to check. The server, meanwhile, expects `4111111111111111` with no spaces. A **mask** separates those two values:

| | Displayed value | Raw value |
| :-- | :-- | :-- |
| IBAN | `DE89 3704 0044 0532 0130 00` | `DE89370400440532013000` |
| Card | `4111 1111 1111 1111` | `4111111111111111` |

A good mask does three things: it never lets a disallowed character be typed, it adds the separators itself, and it keeps the cursor in the right place. Ignoring the separators rather than making the user type them is GOV.UK's advice too: characters such as spaces and hyphens should not be a cause of errors.[^1]

The rule: **validation and storage use the raw value.** The displayed value is only for the screen.

## Validating the format with a regex

You check the raw value's format with a regular expression. Forms need only a few pieces of it:[^2]

| Piece | Meaning | Example |
| :-- | :-- | :-- |
| `^` and `$` | The start and end of the text | `^\d{9}$`: exactly 9 digits, no more |
| `\d` | One digit | `\d{3}`: three digits |
| `[...]` | A character set | `[.,]`: a dot or a comma |
| `{n}`, `{n,m}` | How many times | `\d{1,2}`: one or two digits |
| `?` | Optional | `([.,]\d{1,2})?`: the decimal part may be there |

```ts
const vatNumber = /^DE\d{9}$/; // DE and 9 digits
const mobilePhone = /^\+\d{8,15}$/; // + and 8 to 15 digits, country code included
const price = /^\d+([.,]\d{1,2})?$/; // 249 or 249.90
```

Forgetting `^` and `$` is the most common mistake: `/\d{9}/` accepts any text with nine digits in it, including `abc12345678901234`.

> [!DONT]
>
> - Restricting a name field with `/^[a-zA-Z]+$/`. "Zoë", "Mary Jane" and "O'Brien" are all rejected. Put no rule other than a length on a name field.
> - Validating an e-mail address with a regex of your own. Zod's `z.email()`, and a confirmation e-mail sent from the server, are more reliable.

## inputMode instead of type="number"

Not every field that looks like a number is one. A phone number, a card number, an IBAN and a VAT number are **strings of digits**: a leading zero matters, they are not added up and they are not incremented. That is why the GOV.UK team dropped `type="number"`: screen readers and voice control software do not recognise the field, the mouse wheel changes the value silently, long numbers can be rounded, and Chrome removes letters without saying so.[^3]

Their recommendation is a text field with a numeric keyboard:[^3]

```html
<input type="text" inputmode="numeric" autocomplete="tel" />
```

For a price with decimals, `inputMode="decimal"` opens the keyboard that has a comma or a dot. That is why the price field in this guide's project example is text, and why both `249.90` and `249,90` are accepted.

## @virastack/mask

[!virastack] Mask is a small masking library that works with [!react-hook-form]. It registers the field with RHF itself; it writes the **raw value** into the form and shows the displayed value in the input.[^4]

```command
npm install @virastack/mask
```

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { maskResolver, useViraMask } from "@virastack/mask";
import { paymentSchema, type PaymentValues } from "./payment-schema";

const paymentMasks = {
  card: "card",
  iban: { mask: "{DE}99 9999 9999 9999 9999 99", inputMode: "numeric" },
  phone: "phone",
  vatNumber: { mask: "{DE}999999999", inputMode: "numeric" },
} as const;

export function PaymentForm() {
  const form = useForm<PaymentValues>({
    resolver: maskResolver(paymentMasks, zodResolver(paymentSchema)),
    defaultValues: { card: "", iban: "", phone: "", vatNumber: "" },
    mode: "onTouched",
  });

  const masks = useViraMask(form, paymentMasks);

  return (
    <form onSubmit={form.handleSubmit(savePayment)} noValidate>
      <label htmlFor="phone">Mobile phone</label>
      <input id="phone" {...masks.phone} />
      {/* the same pattern for card, iban and vatNumber */}
    </form>
  );
}
```

You give `useViraMask` the form first, then which mask each field uses. For every field it returns an object holding the `ref`, the `name`, the `defaultValue`, the event handlers, the `inputMode` and the `autoComplete`, which you spread onto the input. Do not `register` the field separately as well.[^5]

**The ready-made masks:** `phone`, `iban`, `card`, `cvv`, `expiry`, `tckn`, `vkn`, `plate`, `fullName`, `currency`, `number` and `date`. Each one brings the right `inputMode`, the characters it allows and its own check. `phone`, `iban`, `currency` and `number` take `country: "TR"` for the Turkish layout. The plain `"phone"` is the international E.164 format *(`+493012345678`)*; there is no US default. A ready-made mask takes no `mask` next to it. For a pattern of your own, pass only `mask`: a `9` is a digit, an `a` is a letter, and `{...}` is a fixed part that also goes into the value; other characters are defined with `tokens`.[^5]

When the form is submitted, the values that arrive are raw:

```ts
{ card: "4111111111111111", iban: "DE89370400440532013000", phone: "+493012345678", vatNumber: "DE123456789" }
```

The `iban` preset accepts any country, so the user would type `DE` too. The example above passes its own pattern instead: the `{DE}` fixed part is shown and kept in the value, so the raw IBAN starts with `DE`. A schema rule such as `/^\d{20}$/` that expects digits only rejects it.[^5]

## The validation lives in Zod

The ready-made masks run checks of their own too *(Luhn, the IBAN checksum, the Turkish ID number)* and report an error as a key such as `card.invalid`. Those checks attach through `register`. As you saw in the [React Hook Form with Zod](/academy/forms/react-hook-form-with-zod) lesson, `register` rules **do not run** when there is a resolver.[^6] That is why the form above wraps its resolver in `maskResolver`: the schema runs first, and the mask's check is added on the fields the schema did not reject. Turning the keys into messages is up to you.[^7]

A request that reaches the server does not go through the mask. Write the rules into the schema too, against the raw value:

```ts
// payment-schema.ts
import { z } from "zod";

/** The number of digits an EU VAT number has after its country code. */
const vatLengths: Record<string, number> = { DE: 9, FR: 11, NL: 12, IT: 11 };

export function isValidVatNumber(value: string) {
  const length = vatLengths[value.slice(0, 2)];
  const digits = value.slice(2);
  return length !== undefined && /^\d+$/.test(digits) && digits.length === length;
}

export const paymentSchema = z.object({
  card: z.creditCard("The card number is invalid; check the number."),
  iban: z
    .string()
    .regex(/^DE\d{20}$/, "An IBAN must have 20 digits after DE.")
    .refine((value) => z.iban().validate(value), "The IBAN is invalid; check the number."),
  phone: z.string().regex(/^\+\d{8,15}$/, "Enter the phone number with its country code."),
  vatNumber: z.string().refine(isValidVatNumber, "A VAT number must be 9 digits after DE."),
});

export type PaymentValues = z.infer<typeof paymentSchema>;
```

- **The card:** `z.creditCard()` arrived with Zod 4.5; it checks for 12 to 19 digits and runs the Luhn check.[^8]
- **The IBAN:** `z.iban()` arrived with Zod 4.6; it expects the electronic format, with the country code, no spaces and uppercase. The mask's raw value is in exactly that format, so `.validate()` checks it as it is.[^9]
- **The VAT number:** Zod has no ready-made format for it, and the arithmetic check differs per country, so the schema checks the length for the country and leaves the real confirmation to the tax authority's own service. Input such as `abc` cannot get through the mask, but not every request that reaches the server goes through a mask; the schema checks it anyway.

When more than one rule fails for the same field, RHF shows the first message: with a 16-digit card number that fails the Luhn check the user sees the schema's message, not the mask's. With `maskResolver` too, the schema's message comes first; the mask's key only shows on a field the schema let through.

> [!NOTE]
>
> The package's root entry ships the hook, so it is marked `"use client"`. In a Server Action or a schema shared with the server, import functions such as `isValidIBAN`, `isValidCard` and `parseMasked` from `@virastack/mask/server`.[^5]

## Try it yourself

- Set the IBAN mask up and show the value written into the form with `form.watch("iban")`. Is it the same as the displayed value?
- Paste letters and spaces into the IBAN field. What happens?
- Replace `z.creditCard()` in the schema with `z.string()` and type `4111111111111112`. Which error shows? What changes when you remove `maskResolver` and keep only `zodResolver`?
- Add the length for another country to the table and give the `vatNumber` mask that country's fixed part, such as `{FR}`.
- Make a price field `type="number"`; run the mouse wheel over it and try typing `e`.

## Going deeper

- **Official docs:** [ViraStack Mask](https://virastack.com/mask/); the ready-made masks, the options and the examples.[^4]
- **Article:** GOV.UK, "Why the GOV.UK Design System team changed the input type for numbers"; the problems with `type="number"`.[^3]
- **Official docs:** MDN, "Regular expressions"; the regex syntax.[^2]

## Sources

1. [GOV.UK Design System: Validation](https://design-system.service.gov.uk/patterns/validation/) *(doc)* — Not treating characters such as spaces and hyphens as errors.
2. [MDN: Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) *(doc)* — Anchors, character sets and repetition counts.
3. [GOV.UK Technology: Why the GOV.UK Design System team changed the input type for numbers](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/) *(article)* — February 24, 2020. The accessibility and data problems with `type="number"`, and `inputmode="numeric"`.
4. [ViraStack: Mask](https://virastack.com/mask/) *(doc)* — `useViraMask`, the ready-made masks and the raw value.
5. [ViraStack Mask: Upgrading from v1 to v2](https://virastack.com/mask/docs/upgrade) *(doc)* — `useViraMask(form, schema)`, the returned fields, the 2.x presets, `country: "TR"`, the IBAN raw value with its country code, and `@virastack/mask/server`.
6. [React Hook Form: useForm](https://react-hook-form.com/docs/useform#resolver) *(doc)* — The built-in rules not running while there is a resolver.
7. [ViraStack Mask: Validation](https://virastack.com/mask/docs/validation) *(doc)* — Error keys and `maskResolver`.
8. [Zod: Zod 4.5](https://zod.dev/blog/zod-4-5) *(doc)* — August 28, 2026. `z.creditCard()`.
9. [Zod: Zod 4.6](https://zod.dev/blog/zod-4-6) *(doc)* — September 9, 2026. `z.iban()` and `.validate()`.
