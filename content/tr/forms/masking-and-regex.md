---
title: "Maskeleme ve regex"
description: "Görünen değer, ham değer ve @virastack/mask."
lastVerified: "2026-12-11"
translationKey: "forms/masking-and-regex"
quiz:
  - question: "Bu test ne döndürür?"
    lang: ts
    code: |-
      const taxNumber = /\d{10}/;
      taxNumber.test("abc12345678901234");
    options:
      - "Hata fırlatır"
      - "`true`; `^` ve `$` olmadığı için içinde 10 rakam geçen her metin kabul edilir"
      - "`false`"
      - "`null`"
    answer: 1
    explanation: "`^` ve `$` metnin başını ve sonunu bağlar. Onları unutmak en sık hatadır; tam 10 rakam için `/^\\d{10}$/` yazın."
  - question: "Telefon numarası alanı için dersin önerdiği input hangisi?"
    options:
      - "`<input type=\"range\" />`"
      - "`<input type=\"text\" inputmode=\"numeric\" />`"
      - "`<input type=\"tel\" pattern=\"\\d+\" />`"
      - "`<input type=\"number\" />`"
    answer: 1
    explanation: "Telefon, kart ve IBAN rakamlardan oluşan metinlerdir. GOV.UK `type=\"number\"`'ı bıraktı: ekran okuyucular tanımıyor, fare tekerleği değeri değiştiriyor, uzun sayılar yuvarlanabiliyor. Metin alanı ve sayısal klavye kullanın."
  - question: "`zodResolver` kullanan bir formda şema TCKN'nin sağlamasını kontrol etmiyor. Maskenin kendi hatasının (`tckn.invalid`) görünmesi için ne yapılır?"
    options:
      - "Alanı ayrıca `register(\"tckn\", { validate })` ile kaydederek"
      - "Resolver'ı `maskResolver(masks, zodResolver(schema))` ile sararak"
      - "`mode: \"onChange\"` vererek"
      - "Hiçbir şekilde; maskenin kontrolleri yalnızca sunucuda çalışır"
    answer: 1
    explanation: "Resolver varken RHF `register` kurallarını çalıştırmaz. `maskResolver` önce şemayı çalıştırır, şemanın hata vermediği alanlarda maskenin kontrolünü ekler; mesaj `tckn.invalid` gibi bir anahtardır."
---

## Görünen değer, ham değer

Telefon alanına `5321234567` yazan kullanıcı ekranda `(532) 123 45 67` görmek ister; okuması ve kontrol etmesi kolaydır. Sunucu ise boşluksuz `5321234567`'yi bekler. **Maske** bu iki değeri ayırır:

| | Görünen değer | Ham değer |
| :-- | :-- | :-- |
| Telefon | `(532) 123 45 67` | `5321234567` |
| IBAN | `TR33 0006 1005 1978 6457 8413 26` | `TR330006100519786457841326` |
| Kart | `4111 1111 1111 1111` | `4111111111111111` |

İyi bir maske üç şey yapar: izin verilmeyen karakteri hiç yazdırmaz, ayırıcıları kendisi ekler ve imleci doğru yerde tutar. Ayırıcıları kullanıcıya yazdırmak yerine yok saymak GOV.UK'in de önerisidir: boşluk ve tire gibi karakterler hata sebebi olmamalıdır.[^1]

Kural: **doğrulama ve saklama ham değerle yapılır.** Görünen değer yalnızca ekran içindir.

## Regex ile biçim doğrulamak

Ham değerin biçimini düzenli ifadeyle *(regex)* kontrol edersiniz. Formlarda gereken parçalar azdır:[^2]

| Parça | Anlamı | Örnek |
| :-- | :-- | :-- |
| `^` ve `$` | Metnin başı ve sonu | `^\d{10}$`: tam 10 rakam, fazlası değil |
| `\d` | Bir rakam | `\d{3}`: üç rakam |
| `[...]` | Karakter kümesi | `[.,]`: nokta ya da virgül |
| `{n}`, `{n,m}` | Tekrar sayısı | `\d{1,2}`: bir ya da iki rakam |
| `?` | İsteğe bağlı | `([.,]\d{1,2})?`: kuruş kısmı olabilir |

```ts
const taxNumber = /^\d{10}$/; // 10 haneli vergi numarası
const mobilePhone = /^5\d{9}$/; // 5 ile başlayan 10 hane
const price = /^\d+([.,]\d{1,2})?$/; // 249 ya da 249,90
```

`^` ve `$`'ı unutmak en sık hatadır: `/\d{10}/` içinde 10 rakam geçen her metni, `abc12345678901234`'ü de kabul eder.

> [!DONT]
>
> - Ad ve soyad alanını `/^[a-zA-Z]+$/` ile kısıtlamak. "Çağrı", "Ayşe Nur" ve "O'Brien" reddedilir. Ad alanında uzunluktan başka kural koymayın.
> - E-postayı kendi regex'inizle doğrulamak. Zod'un `z.email()`'i ve sunucuya giden doğrulama e-postası daha güvenilirdir.

## type="number" yerine inputMode

Sayı gibi görünen her alan sayı değildir. Telefon, kart, IBAN ve vergi numarası **rakamlardan oluşan metinlerdir**: başındaki sıfır önemlidir, toplanmazlar, artırılmazlar. GOV.UK ekibi `type="number"`'ı bu yüzden bıraktı: ekran okuyucular ve sesle kontrol yazılımları alanı tanımıyor, fare tekerleği değeri sessizce değiştiriyor, uzun sayılar yuvarlanabiliyor ve Chrome harfleri haber vermeden siliyor.[^3]

Önerileri metin alanı ve sayısal klavyedir:[^3]

```html
<input type="text" inputmode="numeric" autocomplete="tel-national" />
```

Kuruşlu fiyat için `inputMode="decimal"` virgül ya da nokta tuşu olan klavyeyi açar. Bu rehberin proje örneğinde fiyat alanı bu yüzden metindir ve `249,90` da `249.90` da kabul edilir.

## @virastack/mask

[!virastack] Mask, [!react-hook-form] ile çalışan küçük bir maske kütüphanesidir. Alanı RHF'ye kendisi kaydeder; forma **ham değeri** yazar, input'ta görünen değeri gösterir.[^4]

```command
npm install @virastack/mask
```

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { maskResolver, useViraMask } from "@virastack/mask";
import { paymentSchema, type PaymentValues } from "./payment-schema";

const paymentMasks = {
  tckn: "tckn",
  card: "card",
  iban: { preset: "iban", country: "TR" },
  phone: { preset: "phone", country: "TR" },
} as const;

export function PaymentForm() {
  const form = useForm<PaymentValues>({
    resolver: maskResolver(paymentMasks, zodResolver(paymentSchema)),
    defaultValues: { tckn: "", card: "", iban: "", phone: "" },
    mode: "onTouched",
  });

  const masks = useViraMask(form, paymentMasks);

  return (
    <form onSubmit={form.handleSubmit(savePayment)} noValidate>
      <label htmlFor="phone">Cep telefonu</label>
      <input id="phone" {...masks.phone} />
      {/* tckn, card ve iban için aynı kalıp */}
    </form>
  );
}
```

`useViraMask`'a önce formu, sonra hangi alanın hangi maskeyi kullanacağını verirsiniz. Her alan için `ref`, `name`, `defaultValue`, olay yöneticileri, `inputMode` ve `autoComplete`'i içeren bir nesne döner; input'a yayarsınız. Alanı ayrıca `register` etmeyin.[^5]

**Hazır maskeler:** `phone`, `iban`, `card`, `cvv`, `expiry`, `tckn`, `vkn`, `plate`, `fullName`, `currency`, `number` ve `date`. Her biri doğru `inputMode`'u, izin verilen karakterleri ve kendi kontrolünü getirir. `phone`, `iban`, `currency` ve `number` Türkiye yazımı için `country: "TR"` alır. Düz `"phone"` uluslararası E.164 biçimidir *(`+905321234567`)*; ABD gibi bir varsayılan yoktur. Hazır maskenin yanına `mask` yazılmaz. Kendi kalıbınız için yalnızca `mask` verin: `9` bir rakam, `a` bir harf, `{...}` değerde de kalan sabit bir parçadır; başka karakterler `tokens` ile tanımlanır.[^5]

Form gönderildiğinde gelen değerler hamdır:

```ts
{ tckn: "10000000146", card: "4111111111111111", iban: "TR330006100519786457841326", phone: "5321234567" }
```

IBAN'ın ham değeri `TR` ile başlar: `TR` ve 24 rakam. Şemada `/^\d{24}$/` gibi yalnızca rakam bekleyen bir kural bu değeri reddeder.[^5]

## Doğrulama Zod'da

Hazır maskeler kendi kontrollerini de yapar *(Luhn, TCKN, IBAN sağlaması)* ve hatayı `tckn.invalid` gibi bir anahtarla bildirir. Bu kontroller `register` üzerinden bağlanır. [React Hook Form ile Zod](/academy/forms/react-hook-form-with-zod) dersinde gördüğünüz gibi resolver varken `register` kuralları **çalışmaz**.[^6] Yukarıdaki form bu yüzden resolver'ı `maskResolver` ile sarar: önce şema çalışır, şemanın hata vermediği alanlarda maskenin kontrolü eklenir. Anahtarları kendi mesajlarınıza siz çevirirsiniz.[^7]

Sunucuya giden istek maskeden geçmez. Kuralları ham değer üzerinden şemaya da yazın:

```ts
// payment-schema.ts
import { z } from "zod";
import { isValidTCKN } from "@virastack/mask/server";

export const paymentSchema = z.object({
  tckn: z
    .string()
    .regex(/^\d{11}$/, "A Turkish ID number must be 11 digits.")
    .refine(isValidTCKN, "The Turkish ID number is invalid; check the number."),
  card: z.creditCard("The card number is invalid; check the number."),
  iban: z
    .string()
    .regex(/^TR\d{24}$/, "An IBAN must have 24 digits after TR.")
    .refine((value) => z.iban().validate(value), "The IBAN is invalid; check the number."),
  phone: z.string().regex(/^5\d{9}$/, "A phone number must be 10 digits starting with 5."),
});

export type PaymentValues = z.infer<typeof paymentSchema>;
```

- **Kart:** `z.creditCard()` Zod 4.5 ile geldi; 12-19 hane ve Luhn sağlaması yapar.[^8]
- **IBAN:** `z.iban()` Zod 4.6 ile geldi; ülke kodlu, boşluksuz ve büyük harfli elektronik biçimi bekler. Maskenin ham değeri tam bu biçimdedir; `.validate()` ile olduğu gibi kontrol edilir.[^9]
- **TCKN:** Zod'da hazır biçim yok. Sağlamayı paketin `isValidTCKN` fonksiyonu yapar. `abc` gibi bir girdi maskeden geçemez ama sunucuya giden her istek maskeden geçmez; şema yine de kontrol eder.

Aynı alan için birden fazla kural tutmadığında RHF ilk mesajı gösterir: 10 haneli bir TCKN'de kullanıcı "11 haneli olmalı"yı görür, sağlama hatasını değil. `maskResolver`'da da şemanın mesajı önce gelir; maskenin anahtarı yalnızca şemanın geçirdiği alanda görünür.

> [!NOTE]
>
> Paketin kök girişi hook'u içerdiği için `"use client"` ile işaretlidir. `isValidTCKN`, `isValidIBAN` ve `parseMasked` gibi fonksiyonları Server Action'da ya da sunucuyla paylaşılan şemada `@virastack/mask/server`'dan import edin.[^5]

## Kendin dene

- Telefon maskesini kurun ve `form.watch("phone")` ile forma yazılan değeri ekranda gösterin. Görünen değerle aynı mı?
- IBAN alanına harf ve boşluk yapıştırın. Ne oluyor?
- Şemadan TCKN `refine`'ını silin ve `10000000147` yazın. Hangi hata görünüyor? `maskResolver`'ı kaldırıp yalnızca `zodResolver` bırakınca ne değişiyor?
- Vergi numarası için `vkn` hazır maskesini ekleyin ve şemada `isValidVKN` ile kontrol edin.
- Bir fiyat alanını `type="number"` ile yapın; fare tekerleğiyle üzerinden geçin ve `e` yazmayı deneyin.

## Detaylı öğrenmek için

- **Resmi doküman:** [ViraStack Mask](https://virastack.com/mask/); hazır maskeler, seçenekler ve örnekler.[^4]
- **Yazı:** GOV.UK, "Why the GOV.UK Design System team changed the input type for numbers"; `type="number"`'ın sorunları.[^3]
- **Resmi doküman:** MDN, "Regular expressions"; regex sözdizimi.[^2]

## Kaynaklar

1. [GOV.UK Design System: Validation](https://design-system.service.gov.uk/patterns/validation/) *(doc)* — Boşluk ve tire gibi karakterleri hata saymamak.
2. [MDN: Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions) *(doc)* — Çapalar, karakter kümeleri ve tekrar sayıları.
3. [GOV.UK Technology: Why the GOV.UK Design System team changed the input type for numbers](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/) *(article)* — 24 Şubat 2020. `type="number"`'ın erişilebilirlik ve veri sorunları, `inputmode="numeric"`.
4. [ViraStack: Mask](https://virastack.com/mask/) *(doc)* — `useViraMask`, hazır maskeler ve ham değer.
5. [ViraStack Mask: Upgrading from v1 to v2](https://virastack.com/mask/docs/upgrade) *(doc)* — `useViraMask(form, şema)`, dönen alanlar, 2.x hazır maskeleri, `country: "TR"`, IBAN'ın `TR`'li ham değeri ve `@virastack/mask/server`.
6. [React Hook Form: useForm](https://react-hook-form.com/docs/useform#resolver) *(doc)* — Resolver varken yerleşik kuralların çalışmaması.
7. [ViraStack Mask: Validation](https://virastack.com/mask/docs/validation) *(doc)* — Hata anahtarları ve `maskResolver`.
8. [Zod: Zod 4.5](https://zod.dev/blog/zod-4-5) *(doc)* — 28 Ağustos 2026. `z.creditCard()`.
9. [Zod: Zod 4.6](https://zod.dev/blog/zod-4-6) *(doc)* — 9 Eylül 2026. `z.iban()` ve `.validate()`.
