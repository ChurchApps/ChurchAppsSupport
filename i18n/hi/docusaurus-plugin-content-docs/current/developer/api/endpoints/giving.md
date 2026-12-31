---
title: "Giving Endpoints"
description: "ChurchApps में Giving API एंडपॉइंट का संदर्भ: दान, बैच, फंड, अभियान और प्रतिज्ञाएँ, गेटवे, सदस्यताएँ और भुगतान तरीके, प्रमाणीकरण और अनुमति नियमों सहित।"
---

# Giving Endpoints

<div class="article-intro">

Giving मॉड्यूल दान, फंड, प्रतिज्ञा अभियान (pledge campaigns), भुगतान प्रसंस्करण, सदस्यताएँ और संबंधित वित्तीय संचालन प्रबंधित करता है। यह कई भुगतान गेटवे (Stripe, PayPal) का समर्थन करता है, एकबारगी और आवर्ती दान संभालता है, दान बैच ट्रैक करता है, अभियानों के विरुद्ध प्रतिज्ञाएँ दर्ज करता है, और अतुल्यकालिक (asynchronous) भुगतान घटनाओं के लिए webhook प्रसंस्करण प्रदान करता है।

</div>

**Base path:** `/giving`

## दान (Donations)

Base path: `/giving/donations`

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | सभी दान सूचीबद्ध करें। `?batchId=` या `?personId=` से फ़िल्टर करें। Donations.Enter (बिना Donations.View) केवल खुले बैच के लिए `?batchId=` का उपयोग कर सकता है (बंद बैच या किसी और फ़िल्टर के लिए `401`)। `?personId=` के साथ, गैर-कर-कटौती योग्य फंड के उपहार छोड़ दिए जाते हैं (giving statements की तरह), जब तक कोई Donations.View कॉलर `&includeNonDeductible=1` न जोड़े, जो B1Admin का व्यक्ति रिकॉर्ड करता है। `?startDate=&endDate=` के साथ इसके बजाय (केवल Donations.View), उस सीमा (समावेशी) में दिनांकित दान लौटाता है; दोनों तारीखें `YYYY-MM-DD` के रूप में आवश्यक हैं, अन्यथा `400`। B1Admin के giving statements पृष्ठ इसी तरह एक कैलेंडर वर्ष माँगते हैं, चर्च के पूरे इतिहास के बजाय |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | ID से दान प्राप्त करें। Donations.Enter बिना Donations.View के `401` पाता है, जब तक दान का बैच खुला न हो |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता के दान प्राप्त करें |
| GET | `/my/summary?year=` | JWT | — | वर्तमान उपयोगकर्ता का किसी वर्ष का कुल दान (डिफ़ॉल्ट इस वर्ष): `{ year, total, count, currency, isConverted }`, कुल चर्च मुद्रा में परिवर्तित। सदस्य होम पृष्ठ पर giving पूर्वावलोकन का समर्थन करता है |
| GET | `/summary` | JWT | Donations.ViewSummary | दान सारांश प्राप्त करें। `?startDate=&endDate=&type=` से फ़िल्टर करें। प्रति-व्यक्ति विवरण के लिए `type=person` उपयोग करें |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | चुनी गई तारीख सीमा के लिए डैशबोर्ड कुल (छोड़ने पर 2000 से अब तक), वैकल्पिक रूप से एक फंड के लिए: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`। केवल वे दान गिने जाते हैं जिनकी स्थिति `complete` है या सेट नहीं है। राशियाँ सर्वर की विनिमय दरों से चर्च मुद्रा में परिवर्तित होती हैं |
| GET | `/exchange-rates` | JWT | — | चर्च मुद्रा और उसके लिए सर्वर की विनिमय-दर तालिका: `{ base, rates, asOf }`। `base` पहले गेटवे की मुद्रा है, अन्यथा चर्च की `currency` सेटिंग, अन्यथा `usd`; `rates` खाली होता है जब कोई दर उपलब्ध न हो। दरें कभी क्लाइंट से स्वीकार नहीं की जातीं |
| GET | `/failed` | JWT | Donations.View | स्थिति `failed` वाले दान सूचीबद्ध करें, सबसे नए पहले। हर पंक्ति में `gatewayMessage` (दाता के गेटवे ग्राहक के लिए दर्ज नवीनतम विफलता संदेश) और `canRetry` (जब चर्च का कोई गेटवे पुनः प्रयास का समर्थन करता हो तो true) जुड़ते हैं। `POST /giving/donate/retry/:donationId` से किसी एक को फिर से प्रयास करें |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | दान (बैच) बनाएँ या अपडेट करें। केवल Donations.Enter के साथ, लक्ष्य बैच और (अपडेट के लिए) दान का वर्तमान बैच दोनों खुले होने चाहिए, और गेटवे उपहार (जिनमें `transactionId` है) बदले नहीं जा सकते; अन्यथा `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | दान हटाएँ। केवल Donations.Enter: दान खुले बैच में होना चाहिए और गेटवे उपहार नहीं होना चाहिए, अन्यथा `403` |

### उदाहरण: बैच द्वारा दान सूचीबद्ध करना

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### उदाहरण: दान सारांश प्राप्त करना

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## दान बैच (Donation Batches) {#donation-batches}

Base path: `/giving/donationbatches`

बैच हटाने पर बैच के भीतर के सभी दान भी हट जाते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | सभी दान बैच सूचीबद्ध करें, या `startDate` (`YYYY-MM-DD`, अन्यथा `400`) के साथ केवल वे जिनकी तिथि उसी दिन या उसके बाद है। Donations.Enter (बिना Donations.ViewSummary, Donations.View, या Donations.Edit) को केवल खुले बैच मिलते हैं |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | ID से दान बैच प्राप्त करें। वही नियम: केवल Donations.Enter के लिए बंद बैच `404` है |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | दान बैच बनाएँ या अपडेट करें। केवल Donations.Enter: मौजूदा बैच अपडेट करने के लिए उसका खुला होना आवश्यक है, अन्यथा `403 { "error": "This batch is closed." }`। यहाँ `status` अनदेखा होता है, इसलिए बैच सहेजने से वह फिर से नहीं खुलता |
| POST | `/:id/close` | JWT | Donations.Edit | बैच बंद करें: `status` को `closed`, `closedDate` को अभी, और `closedBy` को कॉलर की user id पर सेट करता है। बैच लौटाता है |
| POST | `/:id/reopen` | JWT | Donations.Edit | बैच फिर से खोलें: `status` को `open` पर सेट करता है और `closedDate` व `closedBy` साफ़ करता है। बैच लौटाता है |
| DELETE | `/:id` | JWT | Donations.Edit | बैच और उसके सभी दान हटाएँ |

हर बैच में `status` (`open` या `closed`; नए और मौजूदा बैच `open` हैं), `closedDate`, और `closedBy` शामिल होते हैं। Donations.Edit किसी भी बैच के दान बदल सकता है; Donations.Enter (भूमिका संपादक में **Enter Donations** के रूप में दिखाया गया) केवल तब दान और फंड विभाजन पढ़, जोड़, बदल या हटा सकता है जब उनका बैच खुला हो, और अकेले बंद बैच नहीं देखता।

## Donate

Base path: `/giving/donate`

सार्वजनिक दान प्रवाह को संभालता है, जिसमें शुल्क, सदस्यताएँ, webhooks और शुल्क गणनाएँ शामिल हैं, साथ ही किसी उपहार पर बाद में की जाने वाली स्टाफ़ कार्रवाइयाँ: विफल भुगतान को फिर से प्रयास करना और पूर्ण हुए भुगतान को वापस करना। [Giving Architecture](../../architecture/giving.md) पूरा प्रवाह समझाता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | किसी चर्च के लिए उपलब्ध भुगतान गेटवे प्राप्त करें (केवल सार्वजनिक keys) |
| POST | `/client-token` | JWT | — | गेटवे इनिशियलाइज़ेशन के लिए क्लाइंट टोकन बनाएँ |
| POST | `/create-order` | JWT | — | भुगतान ऑर्डर बनाएँ (PayPal-शैली checkout) |
| POST | `/charge` | JWT | — | एकबारगी दान चार्ज प्रसंस्कृत करें |
| POST | `/subscribe` | JWT | — | आवर्ती दान सदस्यता बनाएँ |
| POST | `/log` | Public | — | दान लॉग करें। बॉडी: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | भुगतान webhook घटनाएँ प्राप्त करें (Stripe, PayPal)। `?churchId=` आवश्यक |
| POST | `/retry/:donationId` | JWT | Donations.Edit | विफल गेटवे भुगतान को फिर से प्रयास करें। दान की स्थिति `failed` और एक `transactionId` होना चाहिए, और चर्च के पास पुनः प्रयास का समर्थन करने वाला गेटवे (Stripe, और केवल विफल सदस्यता इनवॉइस के लिए, जिनके transaction ID `in_` से शुरू होते हैं) होना चाहिए। गेटवे से इनवॉइस दोबारा भुगतान करने को कहा जाता है, जिससे दाता से शुल्क लिया जाता है; एक बार भुगतान हो जाने पर दान की स्थिति `complete` सेट होती है और प्रतिक्रिया `{ success: true }` होती है। दान न मिलने पर `404`; किसी अन्य इनकार या ऐसे पुनः प्रयास के लिए जो सफल न हो, `{ error }` के साथ `400` |
| POST | `/refund/:donationId` | JWT | Donations.Edit | गेटवे पर दान की जो राशि बची है उसे वापस करें। आंशिक रिफ़ंड गेटवे में ही किया जाता है और वेबहुक के माध्यम से उपहार तक पहुँचता है (देखें [रिफ़ंड](../../architecture/giving.md#refunds))। दान की स्थिति `complete` (या कोई नहीं) और एक `transactionId` होना चाहिए, और चर्च के पास रिफ़ंड का समर्थन करने वाला गेटवे (Stripe, `ch_` या `pi_` से शुरू होने वाले transaction ID के लिए) होना चाहिए। गेटवे पर रिफ़ंड बनाया जाता है, जिससे राशि दाता को लौट जाती है; फिर दान की स्थिति `refunded` सेट होती है और `{ success: true, refundId }` लौटाया जाता है। दान न मिलने पर `404`; किसी अन्य इनकार या विफल रिफ़ंड के लिए `{ error }` के साथ `400` |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | किसी तारीख सीमा के लिए Stripe घटनाएँ फिर से चलाएँ। बॉडी: `{ startDate, endDate, dryRun }`। Stripe के 30-दिन के घटना इतिहास से पुरानी तारीखें उसके चार्ज से भरी जाती हैं, 1 फ़रवरी 2026 तक; वापस की गई और विवादित भुगतान `skipped` के रूप में लौटते हैं |
| POST | `/fee` | Public | — | लेन-देन शुल्क की गणना करें। बॉडी: `{ type, provider, gatewayId, amount, currency }`। `?churchId=` आवश्यक है। `provider` या `gatewayId` के साथ, `type: "ach"` बैंक (ACH) शुल्क लौटाता है, और कोई अन्य या गायब `type` कार्ड शुल्क; दोनों में से कोई न हो तो `type` `creditCard` या `ach` होना चाहिए |
| POST | `/captcha-verify` | Public | — | reCAPTCHA टोकन सत्यापित करें। बॉडी: `{ token, churchId? }`। मानवीय उत्तर `{ response: "human", pass }` लौटाता है, जहाँ `pass` 10 मिनट तक वैध एक हस्ताक्षरित guest-giving pass है (और केवल तभी `churchId` के लिए, जब वह भेजा गया हो) |
| POST | `/register-domain` | Public | — | चर्च के Stripe गेटवे के साथ वेबसाइट डोमेन को payment method domain के रूप में पंजीकृत करें, जिसकी आवश्यकता Apple Pay जैसे वॉलेट भुगतानों को उस होस्ट पर होती है। बॉडी: `{ churchId, domain }`। डोमेन चर्च का अपना `b1.church` सबडोमेन या चर्च से संबंधित कस्टम डोमेन होना चाहिए, अन्यथा `400`। `{ registered: true, created }` लौटाता है, या `{ registered: false, reason }` जिसमें `reason` `local` (localhost) या `unsupported` होता है। एक घंटे के भीतर उसी चर्च और डोमेन के लिए दोबारा कॉल `{ registered: true, created: false }` लौटाती है, बिना गेटवे से संपर्क किए। चर्च के पास Stripe गेटवे न होने पर `404`; गेटवे कॉल विफल होने पर `502` |

जो कॉलर साइन इन नहीं है, या जिसका लॉगिन अभी किसी चर्च का नहीं है, वह भुगतान वाले रूटों पर **अतिथि** है।

जब API `CAPTCHA_ENFORCE=true` के साथ चलता है, तो अतिथि कॉल `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard`, और `/giving/paymentmethods/ach-setup-intent-anon` (और अतिथि मूल्य वाले `POST /content/registrations/register` कॉल) को बॉडी में वह `captchaPass` शामिल करना होगा, अन्यथा वे 403 `Captcha verification required` लौटाते हैं। पास समाप्त होने तक पुन: उपयोग किया जा सकता है, क्योंकि Stripe guest प्रवाह दो कॉल करता है (कार्ड जोड़ना, फिर चार्ज)। साइन-इन चर्च सदस्यों की कॉल प्रभावित नहीं होती। `CAPTCHA_ENFORCE` डिफ़ॉल्ट रूप से `false` है; `@churchapps/apphelper` के guest giving फ़ॉर्म पास को अपने आप भेजते हैं।

ये `/giving` रूट एक घंटे में बहुत अधिक प्रयासों के बाद भी `429` लौटाते हैं। जिन कॉलर के पास Donations.Edit है उन्हें छूट है, सिवाय `create-order` के। `ach-setup-intent-anon` हमेशा एक अतिथि प्रयास गिनता है।

| कॉलर | प्रति घंटे प्रयास | प्रति घंटे अस्वीकृत भुगतान |
|---|---|---|
| अतिथि | प्रति IP पता 60, और पूरे चर्च के लिए 600 अतिथि प्रयास | प्रति IP पता 15 |
| साइन इन सदस्य | प्रति लॉगिन 200 | प्रति लॉगिन 15 |

### उदाहरण: एकबारगी दान चार्ज प्रसंस्कृत करना

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### उदाहरण: आवर्ती सदस्यता बनाना

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## फंड (Funds)

Base path: `/giving/funds`

फंड देखने के लिए कोई अनुमति आवश्यक नहीं है, परंतु `GET /` छिपे हुए फंड (`visible` `false` पर सेट) केवल Donations.View या Donations.Edit वाले कॉलर्स को शामिल करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी फंड सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से फंड प्राप्त करें |
| GET | `/churchId/:churchId` | Public | — | किसी विशिष्ट चर्च के सभी फंड प्राप्त करें (सार्वजनिक) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | किसी फंड का दान कुल: `{ fundId, totalAmount, donationCount }`। वेबसाइट बिल्डर के `campaignProgress` एलिमेंट को शक्ति देता है |
| POST | `/` | JWT | Donations.Edit | फंड बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Donations.Edit | फंड हटाएँ |

## फंड दान (Fund Donations)

Base path: `/giving/funddonations`

ट्रैक करता है कि व्यक्तिगत दान फंडों में कैसे आवंटित होते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | फंड दान सूचीबद्ध करें। `?batchId=`, `?donationId=`, `?personId=`, `?fundId=`, या `?fundName=` से फ़िल्टर करें। तारीख फ़िल्टर के लिए वैकल्पिक रूप से `?startDate=&endDate=` जोड़ें। Donations.Enter (बिना Donations.View) केवल खुले बैच में किसी दान के लिए `?batchId=` या `?donationId=` का उपयोग कर सकता है |
| GET | `/:id` | JWT | Donations.View | ID से फंड दान प्राप्त करें |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता के फंड दान प्राप्त करें |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | किसी एक फंड को दिया गया कुल, चर्च मुद्रा में: `{ totalAmount, currency, isConverted, amountsByCurrency }`। `fundId` आवश्यक है (अन्यथा `400`); तारीख सीमा तभी लागू होती है जब दोनों तारीखें भेजी जाएँ। केवल वे दान गिने जाते हैं जिनकी स्थिति `complete` है या सेट नहीं है |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | फंड दान (बैच) बनाएँ या अपडेट करें। केवल Donations.Enter: मूल दान खुले बैच में होना चाहिए और गेटवे उपहार नहीं होना चाहिए, अन्यथा `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | फंड दान हटाएँ। Donations.Enter के लिए वही खुले-बैच नियम |

## अभियान (Campaigns)

Base path: `/giving/campaigns`

अभियान एक प्रतिज्ञा अभियान है जो एक फंड से जुड़ा होता है। फ़ील्ड: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (वैकल्पिक), `showPublic`, और `allowSelfPledge`। प्रगति प्रतिज्ञाओं की तुलना दान से करती है: दी गई राशि उस अभियान के फंड पर, `startDate` से `endDate` तक (कोई `endDate` न हो तो खुली अवधि) की तारीख वाले दानों के फंड दान का योग है जिनकी स्थिति `complete` है या सेट नहीं है, व्यक्ति के अनुसार समूहित।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च के अभियान सूचीबद्ध करें, आरंभ तिथि और फिर नाम के अनुसार |
| GET | `/:id` | JWT | — | ID से अभियान प्राप्त करें |
| GET | `/churchId/:churchId` | Public | — | किसी चर्च के सार्वजनिक अभियानों की प्रगति: वे जिनमें `showPublic` सेट है और जिनकी `endDate` बीत चुकी नहीं है। `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` लौटाता है, बिना व्यक्ति-वार डेटा के |
| GET | `/progress` | JWT | Donations.ViewSummary | हर अभियान के लिए प्रगति कुल: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | सभी अभियानों में, हर अभियान के लिए हर व्यक्ति की एक पंक्ति: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`। `status` `notStarted`, `inProgress`, `fulfilled`, `beyondPledged`, या `nonPledged` (प्रतिज्ञा किए बिना दिया) है। जिन उपहारों में कोई व्यक्ति नहीं है, वे `personId: null` के अंतर्गत समूहित होते हैं |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | एक अभियान के लिए प्रगति कुल, साथ में व्यक्ति-वार विवरण वाली `rows` (बिना `campaignName` के)। अभियान न मिलने पर `404` |
| POST | `/` | JWT | Donations.Edit | अभियान बनाएँ या अपडेट करें (बैच) |
| DELETE | `/:id` | JWT | Donations.Edit | अभियान हटाएँ (सॉफ़्ट डिलीट) और उसकी प्रतिज्ञाएँ स्थायी रूप से हटाएँ |

## प्रतिज्ञाएँ (Pledges)

Base path: `/giving/pledges`

प्रतिज्ञा वह राशि है जिसे एक व्यक्ति किसी अभियान के लिए देने का वचन देता है: `{ campaignId, personId, amount }`। किसी व्यक्ति की हर अभियान के लिए एक ही प्रतिज्ञा होती है। `/my` रूट एक साइन-इन सदस्य को अपनी प्रतिज्ञाएँ प्रबंधित करने देते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | प्रतिज्ञाएँ सूचीबद्ध करें। `?campaignId=` (केवल Donations.View) या `?personId=` से फ़िल्टर करें। Donations.View के बिना, कॉलर को अपना `personId` पास करना होगा |
| GET | `/:id` | JWT | Donations.View | ID से प्रतिज्ञा प्राप्त करें |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की प्रगति सहित प्रतिज्ञाएँ: `[{ pledge, campaign, givenAmount, status }]`। `givenAmount` वह है जो उन्होंने उस अभियान के लिए दिया है, और `status` अभियान प्रगति वाले ही मान उपयोग करता है |
| POST | `/` | JWT | Donations.Edit | प्रतिज्ञाएँ बनाएँ या अपडेट करें (बैच)। जिस व्यक्ति की उस अभियान में पहले से प्रतिज्ञा है, उसके लिए नई प्रतिज्ञा दूसरी जोड़ने के बजाय मौजूदा प्रतिज्ञा को अपडेट करती है |
| POST | `/my` | JWT | — | वर्तमान उपयोगकर्ता की किसी अभियान के लिए प्रतिज्ञा बनाएँ या बदलें। बॉडी: `{ campaignId, amount }`। `amount` शून्य से अधिक होना चाहिए और अभियान पर `allowSelfPledge` सेट होना चाहिए, अन्यथा `400`। उस अभियान की मौजूदा प्रतिज्ञा अपडेट होती है |
| DELETE | `/:id` | JWT | Donations.Edit | एक प्रतिज्ञा हटाएँ |
| DELETE | `/my/:id` | JWT | — | वर्तमान उपयोगकर्ता की अपनी एक प्रतिज्ञा हटाएँ। प्रतिज्ञा उनकी न होने या मौजूद न होने पर `401` |

## गेटवे (Gateways)

Base path: `/giving/gateways`

भुगतान गेटवे कॉन्फ़िगरेशन (Stripe, PayPal, आदि) प्रबंधित करता है। गेटवे secrets संग्रह में एन्क्रिप्टेड होते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च के सभी गेटवे सूचीबद्ध करें |
| GET | `/:id` | JWT | Settings.Edit | ID से गेटवे प्राप्त करें |
| GET | `/churchId/:churchId` | Public | — | किसी चर्च के गेटवे प्राप्त करें (केवल सार्वजनिक keys) |
| GET | `/configured/:churchId` | Public | — | जाँचें कि किसी चर्च का भुगतान गेटवे कॉन्फ़िगर है या नहीं |
| POST | `/` | JWT | Settings.Edit | गेटवे बनाएँ या अपडेट करें (keys एन्क्रिप्ट करता है, webhooks और products प्रावधान करता है) |
| PATCH | `/:id` | JWT | Settings.Edit | गेटवे को आंशिक रूप से अपडेट करें |
| DELETE | `/:id` | JWT | Settings.Edit | गेटवे हटाएँ (उसके webhooks भी हटाता है) |

### उदाहरण: गेटवे कॉन्फ़िगरेशन जाँचना

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## ग्राहक (Customers)

Base path: `/giving/customers`

लोगों को उनके भुगतान गेटवे ग्राहक रिकॉर्ड से जोड़ता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | सभी ग्राहक सूचीबद्ध करें |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | ID से ग्राहक प्राप्त करें |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | किसी ग्राहक की गेटवे सदस्यताएँ प्राप्त करें |
| DELETE | `/:id` | JWT | Donations.Edit | ग्राहक हटाएँ |

## सदस्यताएँ (Subscriptions)

Base path: `/giving/subscriptions`

आवर्ती दान सदस्यताएँ प्रबंधित करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | सभी सदस्यताएँ सूचीबद्ध करें |
| GET | `/:id` | JWT | Donations.ViewSummary | ID से सदस्यता प्राप्त करें |
| POST | `/` | JWT | Donations.Edit or own subscription | भुगतान गेटवे के साथ सदस्यताएँ अपडेट करें |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | भुगतान गेटवे पर आवर्ती उपहार रोकें। वैकल्पिक `provider` (क्वेरी या बॉडी) गेटवे चुनता है; अन्यथा सदस्यता के ग्राहक का provider उपयोग होता है, फिर कोई भी गेटवे जो सदस्यताओं का समर्थन करता है। Stripe पर यह `behavior` `void` के साथ `pause_collection` सेट करता है, इसलिए रुकी अवधि में बनाए गए इनवॉइस रद्द हो जाते हैं और दाता से शुल्क नहीं लिया जाता। संग्रहीत सदस्यता रिकॉर्ड नहीं बदला जाता। `{ success: true }` लौटाता है। कोई गेटवे कॉन्फ़िगर न होने पर `400`; गेटवे कॉल अस्वीकार करने पर `500` `{ error: "Subscription pause failed" }` (Stripe के अलावा हर गेटवे ऐसा करता है) |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | रुके हुए आवर्ती उपहार को फिर से शुरू करें (Stripe पर, `pause_collection` हटाता है ताकि शुल्क जारी रहें)। वही गेटवे चयन, अनुमति और प्रतिक्रियाएँ जो `/pause` की हैं, विफलता पर `500` `{ error: "Subscription resume failed" }` के साथ |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | सदस्यता रद्द करें और डेटाबेस से हटाएँ। बॉडी: `{ provider, reason }` |

## सदस्यता फंड (Subscription Funds)

Base path: `/giving/subscriptionfunds`

आवर्ती सदस्यताओं के लिए फंड आवंटन ट्रैक करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | सदस्यता फंड सूचीबद्ध करें। `?subscriptionId=` से फ़िल्टर करें |
| GET | `/:id` | JWT | Donations.ViewSummary | ID से सदस्यता फंड प्राप्त करें |
| DELETE | `/:id` | JWT | Donations.Edit | सदस्यता फंड हटाएँ |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | किसी सदस्यता के सभी फंड हटाएँ |

## भुगतान विधियाँ (Payment Methods)

Base path: `/giving/paymentmethods`

भुगतान गेटवे APIs के माध्यम से संग्रहीत भुगतान विधियाँ (कार्ड, बैंक खाते) प्रबंधित करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | किसी व्यक्ति की सभी संग्रहीत भुगतान विधियाँ प्राप्त करें (कार्ड, बैंक खाते) |
| POST | `/addcard` | JWT | — | कार्ड भुगतान विधि जोड़ें। बॉडी: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | कार्ड विवरण अपडेट करें। बॉडी: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | बैंक खाता लिंकिंग के लिए Stripe ACH SetupIntent बनाएँ। बॉडी: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | guest दानों के लिए गुमनाम ACH SetupIntent बनाएँ। बॉडी: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | टोकन के माध्यम से बैंक खाता जोड़ें (अप्रचलित; `ach-setup-intent` का उपयोग करें)। बॉडी: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | बैंक खाता विवरण अपडेट करें। बॉडी: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | माइक्रो-डिपॉज़िट से बैंक खाता सत्यापित करें। बॉडी: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | भुगतान विधि (कार्ड या बैंक खाता) हटाएँ। जब कोई सक्रिय आवर्ती उपहार अब भी इसका उपयोग करता हो, तो `code: "payment_method_in_use"` के साथ `409` लौटता है; पहले सदस्यता रद्द करें या उसे किसी दूसरी विधि पर ले जाएँ |

## इवेंट लॉग (Event Log)

Base path: `/giving/eventLog`

ऑडिटिंग और डुप्लिकेट हटाने के लिए भुगतान गेटवे webhook घटनाएँ ट्रैक करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | सभी इवेंट लॉग सूचीबद्ध करें |
| GET | `/:id` | JWT | Donations.ViewSummary | ID से इवेंट लॉग प्राप्त करें |
| GET | `/type/:type` | JWT | Donations.ViewSummary | इवेंट प्रकार के अनुसार फ़िल्टर किए गए इवेंट लॉग प्राप्त करें |
| POST | `/` | JWT | Donations.Edit | इवेंट लॉग बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Donations.Edit | इवेंट लॉग हटाएँ |

## संबंधित पृष्ठ

- [Giving Architecture](../../architecture/giving.md) — गेटवे, दान प्रवाह, webhooks और विफल-भुगतान वसूली का सिस्टम मानचित्र
- [Membership Endpoints](./membership.md) — लोग, चर्च, समूह, भूमिकाएँ और अनुमतियाँ
- [Authentication & Permissions](./authentication.md) — लॉगिन प्रवाह, JWT, OAuth, अनुमति मॉडल
- [Module Structure](../module-structure.md) — कोड संगठन के पैटर्न
