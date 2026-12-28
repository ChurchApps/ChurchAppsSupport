---
title: "Event Registrations"
description: "B1 Admin और B1App में कार्यक्रम पंजीकरण कैसे काम करते हैं: प्रतिभागी प्रकार, डिपॉज़िट, भुगतान वाले ऐड-ऑन, छूट कोड, गेटवे और ऑफ़लाइन भुगतान, रिफ़ंड, प्रतीक्षा सूची से पदोन्नति, और रद्दीकरण।"
---

# Event Registrations

<div class="article-intro">

मूल इवेंट पंजीकरण content मॉड्यूल में रहता है और paid-registrations वेव के बाद से एक पूर्ण कॉमर्स मॉडल रखता है: मूल्य वाले attendee types, मूल्य वाले add-on selections, डिस्काउंट कोड, चर्च के मौजूदा giving gateway के माध्यम से भुगतान, और स्थिति-संचालित प्रतीक्षा सूची। भुगतान पथ जानबूझकर giving स्टैक का पुन: उपयोग करता है -- पंजीकरण नियंत्रक उसी `GatewayService` / `IGatewayProvider` abstraction के माध्यम से charge और refund करता है जो [Giving](./giving.md) में वर्णित है, इसलिए content मॉड्यूल में कोई कार्ड डेटा या gateway SDK ज्ञान नहीं रहता। यह पृष्ठ डेटा मॉडल, मूल्य निर्धारण और क्षमता नियम, और पंजीकरण, भुगतान, रिफ़ंड, और प्रतीक्षा सूची प्रवाह का मानचित्र देता है।

</div>

## अवलोकन

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (member portal)        │            │ Api — content module                        │
│  registration wizard ·       │   HTTPS    │  RegistrationController                     │
│  My Registrations            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (server pricing) │
│ B1Admin (staff)              │            │  RegistrationHelper (emails)                │
│  event registration settings │            └───────────────┬─────────────────────────────┘
│  · roster · CSV export       │                            │ processCharge / refundDonation
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ shared gateway abstraction (giving)         │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

स्टैक में तीन नियम लागू होते हैं:

1. **सर्वर कीमत का मालिक है।** क्लाइंट type ids, selection ids, और मात्राएँ सबमिट करते हैं; `RegistrationPricingHelper.computeTotal()` कुल की गणना सर्वर-साइड करता है और कूपन charge के समय फिर से सत्यापित होते हैं। क्लाइंट द्वारा भेजी राशि कभी भरोसेमंद नहीं मानी जाती।
2. **क्षमता insert के समय परमाणु रूप से लागू होती है।** हर क्षमता-सीमित insert `INSERT … SELECT … FROM dual WHERE …` statement में ही गिनती रखता है, ताकि दो एक साथ पंजीकरण आखिरी स्थान न ले सकें। इवेंट क्षमता **लोगों** को गिनती है, पंजीकरणों को नहीं। गिनतियाँ स्थिति से व्युत्पन्न होती हैं (`pending`/`confirmed`), कभी संग्रहीत नहीं।
3. **भुगतान giving रेल पर चलते हैं।** `RegistrationController` चर्च के कॉन्फ़िगर किए gateway के साथ साझा `GatewayService.processCharge` और `GatewayService.refundDonation` को कॉल करता है -- वही provider abstraction, tokenization मॉडल, और SCA हैंडलिंग जो दानों के लिए है।

## डेटा मॉडल (`Api/src/modules/content`)

मॉडल `models/Registration.ts` में हैं; तालिका मैपिंग `db/DatabaseTypes.ts` में; हर तालिका के लिए `repositories/` के अंतर्गत एक repo।

| तालिका | अर्थ | मुख्य फ़ील्ड |
|-------|---------|-----------|
| `registrations` | एक पंजीकरण (एक इवेंट के लिए एक परिवार/पक्ष) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | एक पंजीकरण पर एक उपस्थित व्यक्ति | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | प्रति इवेंट उपस्थित प्रकार (जैसे Adult / Child) | eventId, name, description, **price**, **depositAmount** (nullable; चेकआउट पर प्रति व्यक्ति price के बजाय charge), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | मूल्य वाले नामित add-on विकल्प (जैसे T-shirt) | eventId, name, description, **price**, **capacity**, **maxQuantity** (प्रति-पंजीकरण सीमा), sort, active |
| `registrationSelectionChoices` | एक पंजीकरण/सदस्य द्वारा चुनी गई selection की मात्रा | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | भुगतान खाता: एक पंजीकरण पर हर धन-गति के लिए एक पंक्ति | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` ऑनलाइन / `payment` स्टाफ़-दर्ज ऑफ़लाइन / `refund`), **status** (`succeeded`, या gateway रिफ़ंड चलते समय `pending`), personId |
| `registrationCoupons` | प्रति इवेंट डिस्काउंट कोड | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

पंजीकरण सेटिंग्स `events` पंक्ति पर रहती हैं: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, डिफ़ॉल्ट 1), **`allowPayLater`** (bit, डिफ़ॉल्ट 0), और **`confirmationMessage`** (nullable VARCHAR(2000), सादा पाठ)। आखिरी तीन नवंबर 2026 में आए, `registrationTypes.depositAmount` (nullable decimal) के साथ, और इवेंट पर एक असंबंधित मुक्त-पाठ `location`।

नोट्स:

- **कोई प्रतीक्षा सूची तालिका नहीं है।** प्रतीक्षा सूची के पक्ष `registrations` पंक्तियाँ हैं जिनका `status = 'waitlisted'` है; पूरा प्रतीक्षा सूची जीवनचक्र उस एक तालिका पर स्थिति संक्रमण है।
- **कोई संग्रहीत काउंटर नहीं।** "Sold" / "used" गिनतियाँ (इवेंट क्षमता, प्रति-प्रकार क्षमता, प्रति-selection क्षमता, कूपन उपयोग) उन पंक्तियों पर correlated subqueries से गणना की जाती हैं जिनकी स्थिति `('pending','confirmed')` में है (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`)। इसलिए पंजीकरण रद्द करने से बिना किसी bookkeeping के क्षमता मुक्त होती है।
- कीमतें decimal कॉलम हैं जिन्हें मूल्य helper के भीतर `Number()` से बदला जाता है।
- **`amountPaid` खाते का शुद्ध योग है।** charges और ऑफ़लाइन भुगतान इसमें जोड़ते हैं, रिफ़ंड घटाते हैं, और देय शेष हमेशा `totalAmount − amountPaid` होता है (`RegistrationPaymentHelper.balanceDue`)। रिफ़ंड कभी `status` नहीं बदलते।

## REST सतह

सब कुछ `/content/registrations` के अंतर्गत है (`controllers/RegistrationController.ts`), `Permissions.registrations` (`view` / `edit`) द्वारा गेट:

| रूट | पहुँच | उद्देश्य |
|-------|--------|---------|
| `POST /register` | गुमनाम | पूर्ण सबमिशन: अतिथि, सदस्य, या स्टाफ़ Add Attendee; सर्वर मूल्य निर्धारण, क्षमता जाँच, वैकल्पिक charge |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | सार्वजनिक | wizard के लिए `used` / `remainingCapacity` के साथ types/selections |
| `POST /types`, `DELETE /types/:id` (`/selections`, `/coupons` के लिए भी) | `registrations.edit` | स्टाफ़ सेटिंग्स CRUD |
| `POST /coupons/validate` | सार्वजनिक | wizard के दौरान इनलाइन डिस्काउंट कोड सत्यापन |
| `GET /coupons/event/:eventId` | स्टाफ़ | uses गिनती के साथ कूपन |
| `GET /event/:eventId` · `GET /event/:eventId/count` | स्टाफ़ · सार्वजनिक | रोस्टर; `{ count }`, सक्रिय पंजीकरणों पर मौजूद लोगों की संख्या, क्षमता प्रदर्शन के लिए |
| `GET /event/:eventId/household` | प्रमाणित | `{ personIds }`: कॉलर के अपने परिवार के कौन से सदस्य पहले से इवेंट के सक्रिय पंजीकरण में हैं (wizard के **Already registered** चिह्न चलाता है) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | हर सक्रिय पंजीकरणकर्ता को ईमेल भेजता है जिस पर राशि बकाया है; `{ sent }` लौटाता है |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | प्रमाणित | My Registrations, विवरण, भुगतान इतिहास |
| `PUT /:id` | मालिक/स्टाफ़ | सबमिशन के बाद संपादन -- ताज़ा परमाणु क्षमता जाँच के साथ सदस्यों और selection choices को बदलता है (जब संपादन इवेंट की क्षमता से अधिक लोग जोड़े तो 409 `status: "full"`), `totalAmount` पुनर्गणना करता है; कभी स्वतः charge या रिफ़ंड नहीं। केवल `formSubmissionId` या `notes` वाली बॉडी मूल्य दोबारा नहीं तय करती (**Answer questions** इसका उपयोग करता है) |
| `POST /:id/pay` | मालिक/स्टाफ़ | "Complete payment": `totalAmount − amountPaid` charge करता है (`waitlisted` पर 409), पूरी तरह भुगतान होने पर `pending` पंजीकरण की पुष्टि करता है |
| `POST /:id/payments` | `registrations.edit` | एक ऑफ़लाइन भुगतान दर्ज करें (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | एक ऑफ़लाइन रिफ़ंड दर्ज करें (कोई gateway कॉल नहीं) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | gateway के माध्यम से एक ऑनलाइन charge का पूरा या आंशिक रिफ़ंड |
| `POST /:id/promote` | स्टाफ़ | मैन्युअल प्रतीक्षा सूची प्रमोशन |
| `POST /:id/cancel` | मालिक/स्टाफ़ | रद्द; मालिक को 403 मिलता है जब इवेंट का `allowSelfCancel` बंद हो; प्रतीक्षा सूची स्वतः-प्रमोशन ट्रिगर करता है |
| `POST /:id/restore` | `registrations.edit` | एक रद्द पंजीकरण को क्षमता, प्रकार, कूपन, और डुप्लिकेट की फिर से जाँच के साथ बहाल करें |
| `DELETE /:id` | `registrations.edit` | स्थायी हटाना; किसी भी भुगतान खाते की पंक्ति होने पर 409 `registration-has-payments`; प्रतीक्षा सूची स्वतः-प्रमोशन ट्रिगर करता है |

**डुप्लिकेट प्रतिभागी सर्वर-साइड पर रोके जाते हैं।** `register` (गैर-अतिथि सबमिशन के लिए), `PUT /:id`, और `restore` पंजीकरणकर्ता और हर जुड़े सदस्य `personId` के लिए `RegistrationRepo.loadRegisteredPersonIds` कॉल करते हैं, और यदि उनमें से कोई पहले से इवेंट के किसी अन्य सक्रिय पंजीकरण पर है, तो 409 `already-registered` (और दोषी `personIds`) के साथ अस्वीकार करते हैं। यह स्टाफ़ Add Attendee पर भी लागू होता है। बनाया गया हर पंजीकरण `WebhookDispatcher` के माध्यम से `registration.created` webhook भेजता है, और हर वास्तविक रद्दीकरण `registration.cancelled` भेजता है (देखें [रद्दीकरण, बहाली, और हटाना](#cancellation-restore-and-delete))।

## मूल्य निर्धारण और डिस्काउंट कोड

`helpers/RegistrationPricingHelper.ts` एकल धन-गणित प्राधिकरण है:

- `computeTotal()` हर सदस्य के type मूल्य और हर selection choice के `price × quantity` को जोड़ता है।
- `validateCoupon()` सक्रिय फ़्लैग, तारीख सीमा (`startDate`/`endDate`), सबमिट किए गए पक्ष आकार के विरुद्ध `minMembers`, और स्थिति-व्युत्पन्न भुनाई गई संख्या के विरुद्ध `maxUses` लागू करता है।
- `applyDiscount()` -- `percent` `total × value/100` घटाता है; `amount` `value` घटाता है; दोनों शून्य पर रुकते हैं।
- `computeDueNow()` -- चेकआउट आज क्या charge करता है: वही योग जो `computeTotal()` देता है, पर हर type का मूल्य उसके डिपॉज़िट से बदला हुआ (`depositFor()` डिपॉज़िट तभी लौटाता है जब वह शून्य से अधिक और मूल्य से कम हो), selections पूरे मूल्य पर, और छूट वाले कुल तक सीमित। `isValidDeposit()` `POST /types` को सहारा देता है, जो शून्य या उससे कम, या मूल्य से अधिक डिपॉज़िट को 400 के साथ अस्वीकार करता है।

wizard इनलाइन फ़ीडबैक के लिए `POST /coupons/validate` कॉल करता है, लेकिन `register` कूपन को सर्वर-साइड पर फिर से सत्यापित और लागू करता है -- क्लाइंट द्वारा दिखाया गया कुल केवल सलाहकार है।

## परमाणु क्षमता मुहावरा

हर क्षमता-सीमित insert क्षमता जाँच को `INSERT` का ही हिस्सा बनाता है। इवेंट क्षमता लोगों को गिनती है: हर उपस्थित व्यक्ति की पंक्ति, साथ में पंजीकरण करने वाला भी जब कोई पंक्ति उसकी न हो सकती हो (`helpers/registrationPeople.ts`, उसी नियम के SQL रूप में `RegistrationRepo` में)। उपस्थित व्यक्तियों की पंक्तियाँ उसी `withChurchTransaction` में पंजीकरण के साथ सहेजी जाती हैं, क्योंकि यही गिनती है जिसके विरुद्ध अगला साइन-अप जाँचा जाता है। इवेंट-स्तर (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

शून्य प्रभावित पंक्तियों का अर्थ है कि पूरा दल फिट नहीं होता। जो इवेंट पहले से क्षमता से अधिक है, वह अपने सभी लोगों को रखता है और गिनती घटने तक किसी नए को प्रवेश नहीं देता। वही मुहावरा प्रति-प्रकार insert की रक्षा करता है (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, सक्रिय पंजीकरणों से जुड़े सदस्यों की गिनती) और प्रति-selection मात्रा (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, `COALESCE(SUM(quantity),0) + ? <= capacity` का उपयोग)। जब किसी सदस्य या selection insert का पंजीकरण के बीच विफल होता है, तो नियंत्रक `deleteCascade()` से आंशिक पंजीकरण वापस लेता है और बताता है कि कौन सा type या selection बिक गया।

## भुगतान प्रवाह {#payment-flow}

नियंत्रक में `processRegistrationCharge` एकमात्र स्थान है जहाँ पंजीकरण पैसे को छूते हैं, और यह giving स्टैक का एक पतला क्लाइंट है:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

Tokenization ठीक दानों की तरह ब्राउज़र में होता है (देखें [Giving](./giving.md)) -- wizard apphelper payment provider रजिस्ट्री का पुन: उपयोग करता है, इसलिए लॉग-इन सदस्य सहेजे कार्डों से भुगतान कर सकते हैं और अतिथि एक नए कार्ड को tokenize करते हैं। नियंत्रक `DonateController` की provider विचित्रताओं को दर्शाता है (Kingdom Funding `pm-{id}` payment-method ids, Stripe SCA `requires_action` प्रतिक्रियाएँ जो भुगतान रिकॉर्ड किए बिना क्लाइंट को लौटाई जाती हैं)। सफल charge एक `registrationPayments` पंक्ति (kind `charge`) लिखता है, `amountPaid` बढ़ाता है, और पंजीकरण की पुष्टि करता है।

**हर भुगतान एक बार जमा होता है।** शुल्क पर पंजीकरण का id और उसका प्रकार (`signup` या `balance`) लगा होता है, और वह एक idempotency key के साथ भेजा जाता है। `RegistrationCreditHelper.credit` फिर `transactionId` से एक लेजर पंक्ति पर दावा करता है, इसलिए जो भी पहले आए, चेकआउट उत्तर या गेटवे वेबहुक, वह पंजीकरण को जमा करता है और दूसरा कुछ नहीं करता। इसी तरह वह भुगतान भी साइन-अप पूरा करता है जिसे 3-D Secure की ज़रूरत पड़ी, या जिसका ब्राउज़र बहुत जल्दी बंद हो गया। अधूरा छोड़ा गया दावा 2 मिनट बाद कोई और ले सकता है।

`pay` शुल्क लेते समय एक आरक्षण रखता है: दूसरा प्रयास 409 पाता है ("इस पंजीकरण पर एक और भुगतान प्रगति में है"), और कहीं और पहले से उपयोग हो चुका भुगतान भी 409 के साथ अस्वीकार होता है। मुद्रा हमेशा चर्च के गेटवे से आती है, अनुरोध से कभी नहीं।

दोनों प्रवेश बिंदु एक ही कोड पथ से गुज़रते हैं: `register` (साइनअप पर भुगतान) और `pay` (शेष भुगतान / प्रतीक्षा सूची पूर्णता)। साइनअप पर `register` पूरा कुल नहीं, बल्कि `computeDueNow()` charge करता है, इसलिए डिपॉज़िट प्रकार वाला पंजीकरण शेष राशि बकाया रखते हुए पुष्ट होता है; `pay` बाद में जो शेष बचा हो वह charge करता है।

`register` तीन स्थितियों में charge छोड़ता है और पंजीकरण को `amountPaid = 0` के साथ `pending` के रूप में सहेजता है, पूरा कुल बकाया छोड़ते हुए:

- **स्टाफ़ Add Attendee।** बॉडी में एक `personId` होता है जो कॉलर का नहीं है, कोई `guestInfo` नहीं, और कॉलर के पास उस चर्च में `registrations.edit` है। व्यक्ति का होना आवश्यक है (अन्यथा 404), परिवार सदस्य फ़िल्टर बायपास होता है, और कोई कार्ड charge नहीं होता।
- **कोई gateway नहीं।** चर्च के पास कोई giving gateway नहीं है (`hasGateway` `gateway.loadAll` जाँचता है)। B1App भुगतान चरण कार्ड फ़ॉर्म की जगह **Register and Pay Later** दिखाता है।
- **बाद में भुगतान।** बॉडी में `payLater: true` आता है और इवेंट का `allowPayLater` चालू है। gateway के साथ और `allowPayLater` बंद होने पर `payLater` 400 से अस्वीकार होता है। B1App कार्ड फ़ॉर्म के साथ **Register and Pay Later** बटन केवल तभी दिखाता है जब `allowPayLater` चालू हो।

विफल शुल्क `AnonymousRateLimiter` में गिने जाते हैं (प्रति घंटे 15, चर्च के सदस्यों के लिए प्रति लॉगिन और अतिथियों के लिए प्रति IP पता)। सीमा पार होने पर `register` नया पंजीकरण वापस लेता है और 429 लौटाता है, और `/:id/pay` `registrations.edit` के बिना किसी के लिए भी 429 लौटाता है। किसी दूसरे चर्च में साइन इन कॉलर अतिथि माना जाता है, और केवल वही भुगतान विधि शुल्क की जा सकती है जो कॉलर की अपनी हो या उसने अभी दर्ज की हो।

अतिथि (कोई `au.id` नहीं, या किसी दूसरे चर्च में साइन इन) मूल्य वाले पंजीकरणों में `POST /giving/donate/captcha-verify` से एक `captchaPass` होना चाहिए। `CaptchaPass.verify` (अब `shared/helpers` में) charge से ठीक पहले चलता है, इसलिए प्रतीक्षा सूची और मुफ़्त साइनअप प्रभावित नहीं होते। जब `CAPTCHA_ENFORCE=true` हो और pass गायब या अमान्य हो, तो नया पंजीकरण `deleteCascade()` से वापस लिया जाता है और कॉल 403 लौटाता है। B1App का `RegistrationPaymentForm` अतिथियों को reCAPTCHA चेकबॉक्स दिखाता है और कार्ड save और पंजीकरण दोनों के साथ pass भेजता है।

## ऑफ़लाइन भुगतान और रिफ़ंड

चेकआउट के बाहर स्टाफ़ की धन-गतियाँ तीन `registrations.edit` रूट्स से जाती हैं। `RegistrationPaymentHelper` गणित रखता है, ताकि नियंत्रक और B1Admin का `registrationCommerce.ts` इस पर सहमत रहें कि क्या अनुमत है।

- **ऑफ़लाइन भुगतान** (`POST /:id/payments`, बॉडी `{ amount, method, checkNumber? }`)। `method` `cash`, `check`, या `other` है; चेक नंबर `transactionId` में सहेजा जाता है। राशि धनात्मक, अधिकतम दो दशमलव वाली, और देय शेष से अधिक नहीं होनी चाहिए (अधिक भुगतान कभी दर्ज नहीं होता)। `cancelled` और `waitlisted` पंजीकरणों के लिए अस्वीकृत। एक `kind: "payment"` पंक्ति लिखता है और `statusAfterPayment()` लागू करता है, इसलिए पूरा भुगतान होने पर `pending` `confirmed` हो जाता है।
- **ऑफ़लाइन रिफ़ंड** (`POST /:id/refunds`)। वही बॉडी; `amountPaid` पर सीमित; बिना gateway कॉल के `kind: "refund"` पंक्ति लिखता है।
- **Gateway रिफ़ंड** (`POST /payments/:paymentId/refund`, बॉडी `{ amount }`)। केवल एक ऑनलाइन charge के लिए (`isGatewayPayment`: रिफ़ंड नहीं, `provider` और `transactionId` है, सफल)। राशि `refundableForPayment()` से सीमित होती है: charge में से उसी `transactionId` के पिछले रिफ़ंड घटाकर, और शुद्ध `amountPaid` से कभी अधिक नहीं। नियंत्रक उस provider का चर्च gateway खोजता है जिसके लिए `GatewayService.supportsRefund()` सच हो, `reservePendingRefund` से एक `pending` रिफ़ंड पंक्ति परमाणु रूप से आरक्षित करता है (जो 15 मिनट तक दूसरे चलते रिफ़ंड को भी रोकता है), फिर उसी `GatewayService.refundDonation` पथ को कॉल करता है जिसे दान उपयोग करते हैं, राशि और idempotency key `registration-refund-{rowId}` के साथ। विफल होने पर आरक्षित पंक्ति हटा दी जाती है और कुछ दर्ज नहीं होता; सफल होने पर पंक्ति `succeeded` चिह्नित होती है और `amountPaid` compare-and-set retry (`updatePaidIfUnchanged`) से घटाया जाता है।

तीनों एक ही पंक्ति को 60 सेकंड के भीतर दोबारा दर्ज करने को डबल सबमिट मानकर अस्वीकार करते हैं (409), `amountPaid` को compare-and-set से अपडेट करते हैं, और पंजीकरण व उसके ताज़ा भुगतान लौटाते हैं। रिफ़ंड कभी `status` नहीं बदलते। giving webhook का `charge.refunded` हैंडलर कभी `registrationPayments` नहीं लिखता, इसलिए पंजीकरण रिफ़ंड दो बार दर्ज नहीं हो सकता।

## ईमेल और बकाया अनुस्मारक

`RegistrationHelper` हर पंजीकरण ईमेल `TransactionalEmailHelper` के माध्यम से भेजता है:

- **पुष्टि** (`sendConfirmationEmail`) register पर, प्रतीक्षा सूची साइनअप सहित। जब इवेंट में `confirmationMessage` हो, तो `confirmationMessageHtml()` उसे HTML-escape करके जोड़ता है, जहाँ लाइन ब्रेक `<br>` बन जाते हैं, `waitlisted` पंजीकरणों को छोड़कर। यह संदेश गुमनाम सार्वजनिक इवेंट प्रतिक्रियाओं से बाहर रखा जाता है।
- **बकाया अनुस्मारक** (`sendBalanceReminderEmail`) `POST /event/:eventId/balance-reminders` से। प्राप्तकर्ता `pending` या `confirmed` पंजीकरण हैं जिनका `personId` और सकारात्मक शेष हो; व्यक्ति का ईमेल membership gateway से लोड होता है और बिना ईमेल वाले लोग छोड़े जाते हैं। ईमेल चर्च की मुद्रा में कुल, भुगतान, और शेष सूचीबद्ध करता है और My Registrations (चर्च की B1 साइट पर `/mobile/registrations`) से लिंक करता है। कोई भी चीज़ यह दर्ज नहीं करती कि अनुस्मारक भेजा गया; उत्तर `{ sent }` है।
- **रद्दीकरण** (`sendCancellationEmail`) रद्द होने पर, और **प्रतीक्षा सूची उपलब्धता** प्रमोशन पर (नीचे)।

## रद्दीकरण, बहाली, और हटाना {#cancellation-restore-and-delete}

- **रद्द** (`POST /:id/cancel`)। पंजीकरणकर्ता या `registrations.edit` स्टाफ़; पंजीकरणकर्ता को 403 मिलता है जब इवेंट का `allowSelfCancel` `false` हो। पहले से रद्द पंक्तियाँ 400 लौटाती हैं, इसलिए संक्रमण एक बार होता है: स्थिति `cancelled` हो जाती है, `cancelledDate` सेट होता है, `registration.cancelled` `WebhookDispatcher` से `registration.created` जैसे ही आकार में भेजा जाता है (`EventTriggerHelper` में वर्कफ़्लो ट्रिगर "Event · Registration Cancelled" के रूप में भी उपलब्ध), रद्दीकरण ईमेल जाता है, और प्रतीक्षा सूची वाले पंजीकरण खाली हुई जगहों में प्रमोट होते हैं। भुगतान पंक्तियाँ रखी जाती हैं।
- **बहाली** (`POST /:id/restore`, `registrations.edit`)। केवल `cancelled` से। क्रम में जाँच: पंजीकरण पर कोई व्यक्ति इवेंट के किसी अन्य सक्रिय पंजीकरण पर नहीं होना चाहिए (409 `already-registered`); इवेंट क्षमता `RegistrationRepo.restoreWithCapacityCheck` से, insert मुहावरे की शैली में एक परमाणु update (409 `event-full`); फिर प्रति-प्रकार क्षमता और कूपन `maxUses`, और यदि इनमें से कोई अब अधिक हो तो बहाली वापस लेकर 409 `type-full` या `coupon-max-uses`। बहाल स्थिति `pending` होती है जब शेष राशि बकाया हो, अन्यथा `confirmed`, और `cancelledDate` साफ़ हो जाता है। बहाली प्रमोट नहीं करती और ईमेल नहीं भेजती।
- **हटाना** (`DELETE /:id`, `registrations.edit`)। 409 `registration-has-payments` से अस्वीकार जब पंजीकरण की कोई `registrationPayments` पंक्ति हो, ताकि खाता कभी मिटाया न जाए; इसके बजाय स्टाफ़ रद्द करता है। अन्यथा `deleteCascade()` और प्रतीक्षा सूची प्रमोशन।

## प्रतीक्षा सूची जीवनचक्र

जब इवेंट में पूरे दल के लिए जगह न हो और इवेंट का `waitlistEnabled` फ़्लैग चालू हो, तो `register` दल को `waitlisted` के रूप में सहेजता है (क्षमता जाँच छोड़ते हुए) और सामान्य पुष्टि ईमेल को प्रतीक्षा सूची स्थान के रूप में चिह्नित करके भेजता है। प्रमोशन `cancel`, `delete`, उन लोगों को हटाने वाले संपादन, और स्टाफ़ `promote` endpoint पर होता है -- सभी `RegistrationRepo.promoteFromWaitlist` में मिलते हैं, जो सबसे लंबे समय से प्रतीक्षा कर रहा और फिट होने वाला पंजीकरण चुनता है और उसे परमाणु रूप से पलटता है। रद्द, डिलीट, और लोगों को हटाने वाले संपादन तब तक प्रमोट करते रहते हैं जब तक उतने ही लोग न आ जाएँ जितने गए।

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

`status='waitlisted'` guard का अर्थ है कि समवर्ती प्रमोशन एक ही पंक्ति को दो बार प्रमोट नहीं कर सकते, और क्षमता subquery का अर्थ है कि प्रमोशन ओवरसेल नहीं कर सकता। प्रमोट की गई पंक्तियाँ `confirmed` के बजाय `pending` पर उतरती हैं, क्योंकि शेष राशि अब भी देय हो सकती है; `RegistrationHelper.sendWaitlistAvailabilityEmail` पंजीकरणकर्ता को बताता है कि उनका स्थान खुल गया है और, जब `totalAmount − amountPaid > 0` हो, चर्च के B1 `/mobile/registrations` पृष्ठ (My Registrations) से लिंक करता है, जो `B1AppRoot` और चर्च सबडोमेन से बनता है। भुगतान करने (या कोई शेष न होने) पर वे पुष्ट होते हैं।

:::info
क्षमता बढ़ाने से अपने आप प्रमोशन नहीं होता -- स्टाफ़ क्षमता बढ़ाने के बाद रोस्टर की Promote क्रिया उपयोग करते हैं। रद्द और हटाना स्वचालित रूप से प्रमोट करते हैं।
:::

## क्लाइंट सतहें

- **B1App wizard** -- एक साझा hook, `B1App/src/components/registration/useEventRegistration.ts`, वेबसाइट कंपोनेंट (`components/registration/EventRegister.tsx`) और मोबाइल portal स्क्रीन (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) दोनों को चरणों `info → members → selections → questions → payment → confirm` के माध्यम से चलाता है (बीच के चरण केवल तभी रेंडर होते हैं जब इवेंट में selections, संलग्न फ़ॉर्म, या शून्येतर कुल हो)। लॉग-इन उपयोगकर्ता के लिए hook `GET /event/:eventId/household` कॉल करता है और पहले से पंजीकृत परिवार सदस्यों को चिह्नित करता है (उन्हें चुना नहीं जा सकता, और यदि उपयोगकर्ता स्वयं पंजीकृत है तो info चरण आगे नहीं बढ़ता)। परिवार सदस्य को चुनने पर पहला प्रकार पहले से चुना जाता है जिसकी `minAgeYears`/`maxAgeYears` सीमा उनकी जन्म तिथि से मेल खाती है; बिना सीमा वाले प्रकार कभी स्वतः नहीं चुने जाते। info/members चरण प्रति-attendee-type पिकर दिखाते हैं जिनमें लाइव शेष क्षमता और बिके-हुए (sold-out) स्थितियाँ होती हैं। hook सर्वर जैसे ही डिपॉज़िट नियम से `dueNow` भी गिनता है। भुगतान (`RegistrationPaymentForm.tsx`) order summary, जब `dueNow` कुल से कम हो तो **Due today** / **Balance due later**, डिस्काउंट कोड प्रविष्टि, और लॉग-इन सदस्यों के लिए apphelper provider रजिस्ट्री के माध्यम से सहेजी भुगतान विधियाँ दिखाता है, जबकि अतिथि नया कार्ड tokenize करते हैं; कार्ड पर `dueNow` charge होता है। जब इवेंट का `allowPayLater` चालू हो, तो **Register and Pay Later** बटन `payLater: true` के साथ सबमिट करता है।
- **B1Admin सेटिंग्स** -- `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` इवेंट-स्तर के स्विच (Enable Waitlist, `allowSelfCancel`, `allowPayLater`) और Confirmation Message रखता है, साथ ही Attendee Types (Deposit और Min/Max age के साथ), Selections, और Discount Codes के accordions (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), सभी `/types`, `/selections`, `/coupons` रूट्स के विरुद्ध CRUD। `CopyRegistrationSetupDialog.tsx` किसी दूसरे पंजीकरण-योग्य इवेंट की क्षमता, प्रतीक्षा सूची फ़्लैग, टैग, और फ़ॉर्म इस इवेंट पर कॉपी करता है, और उसके types, selections, और coupons को नई पंक्तियों के रूप में पोस्ट करता है, जिनका नाम (या कोड) यहाँ पहले से है उन्हें छोड़ते हुए; यह पूरी तरह क्लाइंट-साइड पर मौजूदा रूट्स के माध्यम से चलता है।
- **B1Admin रोस्टर** -- `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: प्रति-attendee Type कॉलम, बकाया चिप के साथ Paid/Total कॉलम, प्रति-type गिनती चिप्स, क्लाइंट-साइड फ़िल्टर चिप्स (स्थिति, प्रकार, बकाया राशि, अनुत्तरित), Cancel / Restore / Delete / Promote पंक्ति क्रियाएँ, **Send Balance Reminder**, और फ़िल्टर की गई पंक्तियों का CSV निर्यात जिसमें attendee types, selections, paid/total/balance, और प्रश्नों के उत्तर शामिल हैं। `RegistrationDetailDialog.tsx` `GET /:id` से खाता दिखाता है, `PUT /:id` से सदस्यों और selection मात्राओं को संपादित करता है, और **Record Payment**, **Record Refund**, और हर charge पर **Refund** (gateway) के लिए `RegistrationPaymentDialog.tsx` खोलता है, जो सर्वर से मेल खाने के लिए क्लाइंट-साइड पर `Registrations Edit` से सीमित है। `RegistrationsPage.tsx` इवेंट सूची को क्लाइंट-साइड पर Upcoming और Past में बाँटता है (आवर्ती इवेंट तब तक upcoming रहता है जब तक उसकी RRULE में बाद की तारीख हो)।

Cross-module lookups (अतिथि व्यक्ति को हल या बनाना, ईमेल के लिए चर्च लोड करना) `getMembershipModuleGateway()` के माध्यम से जाते हैं -- content मॉड्यूल membership तालिकाएँ सीधे कभी नहीं पढ़ता।

## संबंधित पृष्ठ

- [Giving](./giving.md) -- gateway abstraction, provider रजिस्ट्री, और tokenization मॉडल जिनका यह फ़ीचर पुन: उपयोग करता है
- [Content Endpoints](../api/endpoints/content.md) -- content मॉड्यूल की REST सतह
- [Webhooks](../api/webhooks.md) -- `registration.created` और `registration.cancelled` इवेंट
- [Module Structure](../api/module-structure.md) -- content मॉड्यूल सर्वर-साइड पर कैसे व्यवस्थित है
