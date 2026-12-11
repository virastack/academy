---
title: "İş takibi"
description: "Jira, ticket yazma, backlog, önceliklendirme ve estimation."
lastVerified: "2026-12-11"
translationKey: "glossary/work-tracking"
---

## Jira ve ticket

[!jira], takımların işlerini planlayıp takip ettiği bir proje yönetim aracıdır.[^1] Aracın içindeki her iş kaydına **ticket** (ya da issue, iş kaydı) denir. Jira bunlara artık work item diyor.[^2] Bir ticket bir hata düzeltmesi, yeni bir özellik ya da küçük bir görev olabilir. Aynı işi yapan başka araçlar da vardır, örneğin [!linear] ve [!azuredevops], ama kavramlar büyük ölçüde aynıdır.

Ticket'lar genellikle şu türlere ayrılır: büyük bir iş grubunu temsil eden **epic**, kullanıcı gözünden yazılmış bir gereksinim olan **story**, yapılması gereken genel bir iş olan **task** ve düzeltilmesi gereken bir sorunu bildiren **bug**.[^2]

## Ticket yazma

İyi bir ticket, onu hiç görmemiş biri açtığında ne yapılacağını anlayabilmesini sağlar. Genellikle şunları içerir: kısa ve net bir başlık, işin neden gerekli olduğu, **kabul kriterleri** (işin ne zaman bitmiş sayılacağı) ve bir hataysa nasıl yeniden üretileceği.[^3] Kabul kriterleri belirsiz bir ticket, geliştirici ile istek sahibi arasında "bitti mi, bitmedi mi" tartışmasına yol açar.

## Backlog

**Backlog** (iş listesi), yapılması planlanan tüm işlerin sıralı listesidir. Scrum Guide Product Backlog'u ürünü geliştirmek için gerekenlerin sıralı listesi olarak tanımlar.[^4] Backlog sabit bir liste değildir, ürün ve ihtiyaçlar değiştikçe sürekli güncellenir. Scrum'da sprint başında backlog'un en üstündeki işlerden bir kısmı o sprintin işi olarak seçilir.[^4]

## Önceliklendirme

Önceliklendirme, backlog'daki işlerin hangisinin önce yapılacağına karar vermektir. Scrum'da bu karar Product Owner'a (Ürün Sahibi) aittir.[^4] Genel ölçüt, bir işin kullanıcıya ya da işe sağlayacağı değer ile onu yapmanın maliyetini birlikte değerlendirmektir. Canlıdaki bir hata genellikle yeni bir özellikten önce gelir.

Bir iş de önceliğe göre aşamalara (**faz**) bölünebilir. Örneğin bir ödeme özelliğinde kredi kartıyla ödeme ilk fazda yapılır, Masterpass ile ödeme ise 2. faza bırakılır. Böylece kullanıcıya değer katan kısım daha erken teslim edilir. Faz bölümüne karar verirken Product Owner gerekirse müşteriyle ya da paydaşlarla görüşür, ama kararı önceliklere göre kendisi verir.[^4] Faz, Scrum'a ait bir terim değil, planlamada yaygın kullanılan bir yöntemdir.

## Estimation (Tahmin)

**Estimation**, bir işin ne kadar süreceğini ya da ne kadar büyük, karmaşık ve riskli olduğunu önceden tahmin etmektir.[^5] Amaç tam süre vermek değil, sprinte ne kadar işin sığacağını öngörmektir. İşin büyüklüğünü, işi yapacak geliştiriciler belirler. Product Owner onlara öncelikleri ve ödünleşimleri (trade-off) anlatarak etkileyebilir ama puanı kendisi vermez.[^4]

Takımlar iki temel yaklaşım kullanır:

- **Adam/gün** (a/g): işin kaç iş gününde kodlanıp test edilerek yayına hazır hâle geleceğini söyler, örneğin 3 a/g.
- **Story point**: işin toplam eforunu (iş miktarı, karmaşıklık, risk ve belirsizlik) diğer işlere göre göreli ölçer. Önemli olan sayıların kendisi değil, aralarındaki orandır.[^5]
  - Puanlar genellikle Fibonacci dizisine dayanır: 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144.
  - [Mike Cohn](https://www.mountaingoatsoftware.com/about/mike-cohn)'un Planning Poker destesinde ise 13'ten sonra 20, 40 ve 100 gelir.[^6]
  - Sayılar büyüdükçe aralarındaki fark açılır. Bu, iş büyüdükçe belirsizliğin de arttığını gösterir ve büyük işler için *"13 mü 14 mü"* diye tartışmanın anlamsız olduğunu hatırlatır.
  - Story point ve Fibonacci Scrum Guide'da geçmez, ama Agile takımlarda yaygın kullanılan bir pratiktir.

Takımlar genellikle kendi eşik değerini belirler, örneğin 13 ya da 21 puan. Bu puanın üzerinde çıkan işin tek sprintte bitmesi riskli görüldüğü için daha küçük parçalara bölünür ve sprinte bu şekilde alınır. Eşik bir **kural değil, takımın kendi kararıdır**. Scrum Guide ise bir sprintte bitirilebilecek işlerin sprint planlamasında seçilmeye hazır sayıldığını söyler.[^4]

### Örnek: Puanlama akışı

**Puanlama:** Takım bir ürün listeleme sayfasını puanlarken ekrandaki bileşenleri ve test işini birlikte değerlendirir. Puanlama genellikle oylamayla yapılır, bu yönteme **Planning Poker** denir.[^6] Bir geliştirici 5, diğeri 13 puan verdiyse aradaki fark, gizli kalmış risk ve belirsizlikleri konuşmak için fırsattır.[^6] Tartışmanın sonunda takım örneğin 8 puanda anlaşır.

**Kapasite:** Takımın bir sprintte tamamladığı story point toplamına **velocity** (hız) denir.[^7] Velocity 35 puansa, backlog'dan toplamı 35 puanı geçmeyecek işler sprinte alınır. Örneğin 1, 3, 5, 5, 8 ve 13 puanlık altı görev toplam 35 puan eder.

**Bölme:** "Tüm özellikleri içeren Ürün Listeleme Sayfası" tek başına 55 puan çıktıysa, 35 puanlık kapasitenin çok üzerinde olduğu için sprinte bu hâliyle girmez. İş Ürün Listeleme, Sepete Ekleme, Filtreleme ve Arama gibi daha küçük parçalara bölünür (story splitting), her parça ayrıca puanlanır ve sprinte bu şekilde alınır.[^8]

## Kaynaklar

1. [Atlassian: Jira Basics](https://www.atlassian.com/software/jira/guides/getting-started/basics) *(doc)* — Jira'nın ne olduğu ve iş kayıtlarının takipte nasıl kullanıldığı.
2. [Atlassian: Jira work items overview](https://www.atlassian.com/software/jira/guides/issues/overview) *(doc)* — Issue'ların artık work item adını taşıdığı ve varsayılan türler: epic, story, task, bug, sub-task.
3. [Bugzilla: Bug Writing Guidelines](https://bugzilla.mozilla.org/page.cgi?id=bug-writing.html) *(doc)* — Yeniden üretme adımlarının hata kaydının en önemli parçası olması, beklenen ve gerçekleşen sonucun ayrı yazılması, kısa ve ayırt edici başlık.
4. [The Scrum Guide (2020)](https://scrumguides.org/scrum-guide.html) *(doc)* — Resmi Scrum tanımı: sorumluluklar, sprint, olaylar, süreler ve backlog. Ken Schwaber ve Jeff Sutherland, 2020.
5. [Mountain Goat Software: What Are Agile Story Points?](https://www.mountaingoatsoftware.com/agile/what-are-story-points) *(article)* — Story point'in efor, karmaşıklık, risk ve belirsizliği birlikte ölçtüğü, önemli olanın oranlar olduğu. Mike Cohn.
6. [Mountain Goat Software: Planning Poker](https://www.mountaingoatsoftware.com/agile/story-points/planning-poker) *(article)* — Gizli oylama, en yüksek ve en düşük tahmini verenlerin gerekçesini anlatması ve 0, 1, 2, 3, 5, 8, 13, 20, 40, 100 destesi.
7. [Agile Alliance: Velocity](https://www.agilealliance.org/glossary/velocity/) *(article)* — Velocity'nin bir iterasyonda tamamlanan story'lerin toplam tahmini olması.
8. [Mountain Goat Software: Five Simple but Powerful Ways to Split User Stories](https://www.mountaingoatsoftware.com/agile/five-simple-but-powerful-ways-to-split-user-stories) *(article)* — SPIDR: Spike, Path, Interfaces, Data, Rules ile story bölme teknikleri.
