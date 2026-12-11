---
title: "Modeller ve araçlar"
description: "Model türleri, güçlü ve zayıf yönleri; sohbet, editör ve terminal tabanlı araçlar."
lastVerified: "2026-12-11"
translationKey: "ai/models-and-tools"
quiz:
  - question: "Agent `CartSummary` hatası için ilgili dosyaları okudu, testi çalıştırdı ama hâlâ yanlış çözüyor. Dersin önerdiği adım hangisidir?"
    options:
      - "Daha hızlı bir modele geçmek"
      - "Effort'u artırmak"
      - "Bir üst model katmanına geçmek"
      - "Prompt'a \"iyice düşün\" eklemek"
    answer: 2
    explanation: "Model dosyayı okumadan yüzeysel bir yama yapıp bıraktıysa sorun effort'tur. Okuyup test çalıştırdığı hâlde yanlış çözüyorsa sorun modeldir. \"İyice düşün\" gibi ifadeler effort ayarının üstüne çıkarmaz."
  - question: "30 dosyada import yollarını güncellemek için hangi model katmanı uygundur?"
    options:
      - "Hızlı ve ucuz katman"
      - "En yüksek effort'lu düşünen model"
      - "Dengeli katman"
      - "En güçlü katman"
    answer: 0
    explanation: "Mantıksal risk taşımayan mekanik güncellemeleri pahalı modellere bırakmayın. Basit işte büyük model hem daha çok token harcar hem de token başı ücreti yüksektir; çıktı token'ı da girdiden genellikle birkaç kat pahalıdır."
  - question: "Projedeki kütüphane modelin eğitim tarihinden yeni ve model eski API'yi öneriyor. Ders ne önerir?"
    options:
      - "Effort'u `max` yapmak"
      - "Modele \"emin ol\" demek"
      - "Daha büyük bir model seçmek"
      - "Güncel dokümanı bağlama vermek"
    answer: 3
    explanation: "Modelin bilgisi eğitim tarihinde kalır; büyük model ya da yüksek effort bunu değiştirmez. Model var olmayan paket de önerebilir; önerilen her paketi kurmadan önce npm'de kontrol edin."
---

Frontend geliştirmesinde yapay zekâ iki katmandan oluşur:

- **Model:** Kodu üreten yapay zekâdır *(örn: [!claude], [!gpt], [!gemini] sürümleri)*.
- **Araç:** Dosyaları okuyan, projeyi anlayan ve komut çalıştıran arayüzdür *(örn: Grok Build ([!cursor]), [!claudeCode])*.

Yazılan kodun kalitesini büyük ölçüde seçilen model belirler. Araç da fark yaratır: aynı model farklı araçlarda farklı sonuç verebilir, çünkü her araç modele farklı bağlam gönderir. Bunu [Prompt ve Context Engineering](/academy/ai/prompt-and-context-engineering) rehberinde göreceksiniz.

Araç tarafındaki asıl ayrım sohbet ile agent arasındadır. `useCart` hook'unu bir sohbet aracına yazdırırsanız kodu kendiniz kopyalayıp projeye eklersiniz. Bir agent *([!claudeCode], Grok Build'in agent modu)* aynı hook'u doğrudan dosyaya yazar, testi çalıştırır ve hata çıkarsa kendisi düzeltir[^1].

## Yapay zekâ şirketleri ve model sıralaması

Aşağıdaki sıralama tabloları, Arena AI sitesinin WebDev sıralamasındaki Frontend filtresinden 10 Aralık 2026 tarihindeki veriler alınarak hazırlanmıştır[^2]. Arena, kullanıcıların iki modelin yaptığı arayüzü karşılaştırıp oy verdiği bir kodlama sıralamasıdır. Yeni testler ve oylamalarla sıralama günlük değişebilir; en güncel sonuçlar için siteyi kontrol edin.

### Şirketler sıralaması

Arena AI verileri geliştirici şirket bazında incelendiğinde *(10 Aralık 2026, 169 model genelinde 952.185 oy)* tablo şu şekildedir:

| Sıra | Şirket | En iyi modeli | Model skoru |
| --- | --- | --- | ---: |
| 1. | [!anthropic] Anthropic | **Claude Opus 5.5** | 1.862 |
| 2. | [!openai] OpenAI | **GPT-6.2 Astra** | 1.794 |
| 3. | [!google] Google | **Gemini 4 Neon** | 1.791 |
| 4. | [!qwen] Alibaba | **Qwen4-Max** | 1.770 |
| 5. | MiniMax | **MiniMax-M4** | 1.764 |

### Model sıralaması

Aynı değerlendirmenin model bazlı sıralaması *(10 Aralık 2026, 169 model genelinde 952.185 oy)* ise şu şekildedir:

| Sıra | Model | Skor | Fiyat *(girdi / çıktı, $ / 1M token)* |
| --- | --- | --- | ---: |
| 1. | [!claude] **Claude Opus 5.5**<br>Anthropic | 1.862 | $4 / $20 |
| 2. | [!claude] **Claude Fable 5.2**<br>Anthropic | 1.858 | $8 / $40 |
| 3. | [!claude] **Claude Sonnet 5.5**<br>Anthropic | 1.813 | $2 / $10 |
| 4. | [!openai] **GPT-6.2 Astra**<br>OpenAI | 1.794 | $8 / $40 |
| 5. | [!gemini] **Gemini 4 Neon**<br>Google | 1.791 | $3 / $15 |
| 6. | [!gemini] **Gemini 4 Carbon**<br>Google | 1.784 | $4 / $20 |
| 8. | [!openai] **GPT-6.2 Sol**<br>OpenAI | 1.778 | $2 / $10 |
| 11. | [!qwen] **Qwen4-Max**<br>Alibaba | 1.770 | $1.50 / $4.50 |
| 12. | **MiniMax-M4**<br>MiniMax | 1.764 | $0.80 / $3.10 |
| 14. | [!meta] **Muse Wonder Full**<br>Meta | 1.742 | Belirtilmemiş |

Tabloyu okurken dört şeye dikkat edin:

- Skorlar, Arena'nın model adının yanında gösterdiği effort ayarıyla *(çoğunlukla max veya xhigh)* ölçülmüş sonuçlardır. Günlük kullanımda daha düşük ayarla skor düşebilir[^2].
- Birkaç puanlık farklar kesin bir üstünlük göstermez; oylar arttıkça yakın modeller yer değiştirebilir.
- Aynı modelin genel WebDev sıralamasındaki veya React filtresindeki sırası farklı olabilir.
- Fiyatlar her şirketin kendi sayfasındaki standart API fiyatlarıdır.[^3][^4][^5][^6][^7]

Frontend geliştirmede ilk üç sırayı [!claude] modelleri alıyor: **Opus 5.5** zirvede, **Fable 5.2** dört puan geride. Bu ailede [!claude] **Sonnet 5.5**, Opus 5.5'in yarı fiyatına üçüncü sırada durarak fiyat ve performans dengesini kuruyor.

Anthropic'e göre **Sonnet 5.5**, **Opus 5.5**'in daha hızlı ve daha ucuz tamamlayıcısıdır. **Opus 5.5** dikkatli karar gerektiren karmaşık işler için, **Sonnet 5.5** ise iyi tanımlanmış günlük görevler ve hata düzeltme için daha uygundur[^8].

## Model katmanları

Modeller güç, gecikme süresi ve maliyet ekseninde üç katmana ayrılır.

- **En güçlü katman.** Karmaşık akıl yürütme, sıfırdan sistem mimarisi tasarlama ve zorlu hata ayıklama içindir. Maliyetli ve görece yavaştır. Örnek: [!claude] **Fable 5.2** ve **Opus 5.5**, **GPT-6.2 Astra**. [!anthropic], emin olmadığınızda çoğu iş için Opus 5.5 ile başlamayı öneriyor. Fable 5.2 zorlu akıl yürütme ve uzun soluklu agent işleri içindir; Opus 5.5 yüksek effort'ta da yetmediğinde ona geçin.[^3][^4]
- **Dengeli katman.** Günlük bileşen ve hook yazımı, feature geliştirme ve kod inceleme için ana tercihtir. Hız, maliyet ve kalite dengesi en yüksek katmandır. Örnek: [!claude] **Sonnet 5.5**, **GPT-6.2 Sol**.[^4]
- **Hızlı ve ucuz katman.** Düşük gecikme süresi gerektiren mekanik işler, toplu import güncellemeleri, tip düzeltmeleri ve lint hatalarını gidermek içindir. Örnek: [!claude] **Haiku 5.5**, **GPT-6 Luna** *($0.10 / $0.50)*.[^4]

Düşünen *(reasoning)* modeller çok adımlı, karmaşık işlerde güçlüdür ama genelde daha yavaş ve pahalıdır. Küçük modeller daha hızlı ve ucuzdur[^9].

> [!TIP]
>
> Basit işlerde büyük bir model seçmek hem daha çok token harcar hem de token başı ücreti yüksek olduğu için aynı işi daha pahalıya getirir. Çıktı token'ı girdiden genellikle 3-5 kat daha pahalıdır[^10][^11]. Bu yüzden modeli işin zorluğuna göre seçin.

## Model mi, effort mi?

**Model**, yeteneğin sınırını belirler. **Effort** ise modelin işe ne kadar emek harcayacağını belirler: kaç dosya okuyacağını, ne kadar doğrulama yapacağını[^11]. Çoğu iş için varsayılan ayar yeterlidir.

Sonuç yanlış çıktıysa kendinize şunu sorun: model bilmiyor mu, yeterince uğraşmadı mı? Örneğin `CartSummary` toplamı yanlış hesaplıyor:

- Model ilgili dosyayı okumadan yüzeysel bir yama yapıp bıraktıysa sorun **effort**'tur. Effort'u artırın.
- Dosyaları okuyup testi çalıştırdığı hâlde hâlâ yanlış çözüyorsa sorun **modeldir**. Bir üst katmana geçin[^11].

[!claudeCode]'da effort'u `/effort` ile değiştirirsiniz. Gözden kaçması kolay işlerde *(başkasının kodundaki hata, kararsız test)* `high` veya `xhigh`, hızlı taslak ve küçük yeniden adlandırmalarda `low` seçin. `max` zor bir problem içindir, sıradan işte fazla düşünür.[^12] *"İyice düşün"* gibi ifadeler effort ayarının üstüne çıkarmaz. Tek bir mesaj için derin düşünme istiyorsanız o mesaja `ultrathink` yazın.[^12]

Google'ın [!gemini] 3 ve 4 rehberi de benzer bir şey söylüyor: model zaten kendi içinde düşünüyor. "Çok iyi düşün" demek performansı artırabilir ama fazladan düşünme token'ı harcatır[^13].

## Araç türleri

Araçlar genelde çalıştıkları yere göre üçe ayrılır. Sınırlar bulanıklaşıyor: [!claudeCode] terminalin yanında IDE eklentisi, masaüstü ve web olarak da çalışır[^14]. [!anthropic]'in resmi kurs sitesi Claude Academy'deki kurslar ücretsizdir ve giriş yapmadan göz atabilirsiniz.[^14] Claude hesabıyla girerseniz ilerlemeniz kaydedilir, rozetli kurslarda tamamlama rozeti kazanırsınız. Araca yeniyseniz "Claude Code 101" ile, API'yle uygulama geliştirecekseniz "Building with the Claude API" ile başlayın.[^15][^16]

| Araç türü | Nasıl çalışır | Örnek | Ne zaman |
| --- | --- | --- | --- |
| Sohbet | Tarayıcıda veya uygulamada konuşursunuz, kodu kendiniz kopyalarsınız | [!claude][!chatGpt][!gemini] | Fikir almak, kavram öğrenmek, kısa kod parçası |
| Editör | Kod editörünün içinde çalışır, öneri, sohbet ve agent modu sunar | Grok Build ([!cursor]) [!copilot] | Günlük kodlama, değişikliği diff olarak görüp onaylamak |
| Terminal | Projeyi okur, dosyaları düzenler, komut ve test çalıştırır | [!claudeCode][!codex][!geminiCli] | Çok dosyalı işler, test yazıp çalıştırmak, hata ayıklama döngüsü |

> [!WARNING]
>
> API anahtarını, `.env` içeriğini ve müşteri verisini sohbete yapıştırmayın. İş yerinde şirketin yapay zekâ politikasına uyun.

## Gerçek hayat senaryosu: e-ticaret sepet akışı

Bu katman mantığını ve model tercihlerini, bir e-ticaret sitesinin sepet ve ödeme sistemini geliştirirken şöyle uygulayabilirsiniz.

| İş | Katman ve araç | Neden |
| --- | --- | --- |
| Sepet ve ödeme mimarisini tasarlamak | En güçlü katman ([!claude] **Opus**, yetmezse **Fable**) + terminal *(CLI)* veya sohbet | Stok tutarlılığı, state yönetimi ve güvenlik adımlarını doğru kurgulamak derin akıl yürütme gerektirir. |
| `CartItem` bileşenini ve `useCart` hook'unu yazmak | Dengeli katman ([!claude] **Sonnet**) + editör *(Grok Build ([!cursor]) veya [!copilot])* | Günlük arayüz geliştirmede yüksek kod kalitesini hızlı ve makul maliyetle almak esastır. |
| 30 dosyada import yollarını güncellemek | Hızlı ve ucuz katman ([!claude] **Haiku**) + terminal *(CLI)* veya editör | Mantıksal risk taşımayan mekanik güncellemeleri pahalı modellere bırakmamak gerekir. |

## Modelin sınırları

Model ne kadar güçlü olursa olsun dört sınırı vardır. Bunları bilmek, çıktıya ne kadar güveneceğinizi belirler.

- **Bilgisi eğitim tarihinde kalır.** Kurulu kütüphane modelin bildiğinden yeniyse eski API'yi önerir. Next.js'teki örnekleri [AI agent'larla Next.js](/academy/nextjs/ai-agents) dersinde gördünüz. Çözüm, güncel dokümanı bağlama vermektir.
- **Uydurabilir.** Var olmayan bir prop, fonksiyon ya da paket önerebilir. 16 modelle üretilen 576.000 kod örneğini inceleyen bir çalışmada ticari modeller en az %5,2, açık modeller %21,7 oranında var olmayan paket önerdi.[^17] Saldırganlar bu isimlerle sahte paket yayınlayabilir *(bkz. [Secret ve bağımlılık güvenliği](/academy/auth-security/secrets-and-dependencies))*. Önerilen her paketi kurmadan önce npm'de kontrol edin.
- **Emin görünmek doğru olmak demek değildir.** Model yanlış cevabı da aynı tonla yazar. [!anthropic], modele *"emin değilsen bilmiyorum de"* izni vermenin ve iddialarına kaynak istemenin uydurmayı belirgin şekilde azalttığını söylüyor.[^18]
- **Çalışan uygulamayı görmez.** Tarayıcı, test ya da ekran görüntüsü vermezseniz arayüzün gerçekte nasıl göründüğünü bilemez. Ona kendi işini kontrol edebileceği bir yol verin *(bkz. [Test, eval ve code review](/academy/ai/testing-evals-and-code-review))*.

> [!DONT]
>
> - Açıklayamadığınız kodu commit etmek.
> - Ödeme, yetkilendirme ve kişisel veri koduna incelemeden onay vermek.
> - Önerilen paketi adına bakmadan kurmak.

## Kaynaklar

1. [Addy Osmani: AI Coding Agent](https://addyosmani.com/agentic-engineering/ai-coding-agent/) *(article)* — Kodu yalnızca öneren sohbet ile kodu yazıp çalıştıran ve düzelten kodlama agent'ı arasındaki fark.
2. [Arena: Code Arena | WebDev, Frontend](https://arena.ai/leaderboard/webdev/frontend) *(research)* — Şirket ve model sıralamalarının alındığı frontend kodlama sıralaması.
3. [Claude Platform: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) *(doc)* — Güncel Claude modelleri, fiyatları ve hangi işe hangisiyle başlanacağı.
4. [OpenAI: Models](https://developers.openai.com/api/docs/models) *(doc)* — Güncel GPT modelleri: en güçlü, günlük iş ve en verimli seçenekler.
5. [Google: Gemini Developer API pricing](https://aistudio.google.com/docs/pricing) *(doc)* — Gemini 4 Neon ve Carbon'un ücretli katman fiyatları.
6. [Alibaba Cloud Model Studio: Qwen4-Max](https://www.alibabacloud.com/help/en/model-studio/qwen4-max) *(doc)* — `qwen4-max` fiyatı *(Singapur, uluslararası dağıtım)*.
7. [MiniMax: Pricing](https://platform.minimax.io/docs/guides/pricing) *(doc)* — MiniMax-M4'ün girdi, çıktı ve cache fiyatları.
8. [Anthropic: Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5) *(article)* — Sonnet 5.5'in Opus 5.5 karşısındaki yeri: hız, maliyet ve günlük görevler.
9. [OpenAI: Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) *(doc)* — Düşünen, büyük ve küçük modeller arasındaki ödünler ("Choosing a model" bölümü).
10. [Addy Osmani: Tokens](https://addyosmani.com/agentic-engineering/tokens/) *(article)* — Girdi ve çıktı token'ı, fiyatlandırma ve maliyetle ilişkisi.
11. [Anthropic: Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) *(article)* — Model ile effort'un neyi değiştirdiği, hangisine ne zaman dokunulacağı.
12. [Claude Code: Best practices](https://code.claude.com/docs/en/best-practices) *(doc)* — `/effort` seviyeleri, ne zaman değiştirileceği ve `ultrathink`.
13. [Google: Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies) *(doc)* — Gemini 3 ve 4 serisinin düşünme davranışı ("Enhancing reasoning and planning" bölümü).
14. [Anthropic: Claude Code Overview](https://code.claude.com/docs/en/overview) *(doc)* — Claude Code'un terminal, IDE, masaüstü ve web'de çalıştığı yerler; Claude Academy'nin ücretsiz kursları.
15. [Claude Academy: Claude Code 101](https://academy.claude.com/courses/claude-code-101) *(doc)* — 12 ders, yaklaşık 1,5 saat. Claude Code'u kendi kod tabanınızda kullanmaya giriş.
16. [Claude Academy: Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api) *(doc)* — 67 ders, yaklaşık 9 saat. Prompt, tool use, RAG, agent ve MCP ile Claude API.
17. [USENIX Security: We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen) *(research)* — Spracklen ve diğerleri, USENIX Security 2025. 16 modelde var olmayan paket önerme oranları.
18. [Claude Platform: Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) *(doc)* — "Bilmiyorum" izni, alıntıyla temellendirme ve kaynakla doğrulama.
