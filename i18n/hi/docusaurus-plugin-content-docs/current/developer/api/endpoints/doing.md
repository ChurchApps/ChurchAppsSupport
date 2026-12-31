---
title: "Doing Endpoints"
description: "Doing API का endpoint संदर्भ: सेवा योजनाएँ, स्वयंसेवक असाइनमेंट, कार्य, वर्कफ़्लो और साइनेज स्क्रीन, पथ, प्रमाणीकरण और अनुमतियों सहित।"
---

# Doing Endpoints

<div class="article-intro">

Doing मॉड्यूल सेवा योजना, स्वयंसेवक शेड्यूलिंग, कार्य, वर्कफ़्लो और साइनेज स्क्रीन का प्रबंधन करता है। यह समय और पदों के साथ सेवा योजनाएँ बनाने, स्वयंसेवकों को असाइन करने, ब्लॉकआउट तारीखें और शेड्यूलिंग प्राथमिकताएँ प्रबंधित करने, सेवा क्रम आइटम बनाने, और बाहरी सामग्री प्रदाताओं से जुड़ने के उपकरण देता है। वर्कफ़्लो कार्ड को क्रमबद्ध चरणों से होकर ले जाते हैं, जिनमें ट्रिगर, शर्तें और चरण क्रियाएँ होती हैं जो फ़ॉलो-अप को स्वचालित करती हैं। स्क्रीन endpoints प्लेलिस्ट, योजना प्रकार और प्रदाता फ़ोल्डर को स्क्रीन समूहों पर शेड्यूल करते हैं।

</div>

**बेस पाथ:** `/doing`

Permission कॉलम में, **Ministry edit** का अर्थ है कि कॉलर के पास Plans.Edit है या वह उस मिनिस्ट्री (वह समूह जिससे कोई प्लान या प्लान प्रकार संबंधित है, `ministry` टैग वाला) का लीडर है, और **Plan edit** का अर्थ है उस मिनिस्ट्री के लिए वही जाँच जिसका वह प्लान है। जो कॉलर सूचीबद्ध जाँच में विफल होता है, उसे 401 मिलता है।

## योजनाएँ (Plans)

बेस पाथ: `/doing/plans`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च की सभी योजनाएँ सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से योजना प्राप्त करें |
| GET | `/ids?ids=` | JWT | — | अल्पविराम से अलग IDs द्वारा कई योजनाएँ प्राप्त करें |
| GET | `/types/:planTypeId` | JWT | — | योजना प्रकार के अनुसार योजनाएँ प्राप्त करें |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | सीमा में `serviceDate` वाली योजनाओं का सेवा अवलोकन, वैकल्पिक रूप से किसी सेवकाई या योजना प्रकार तक सीमित। हर पद और असाइन स्वयंसेवक के लिए एक पंक्ति: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, जो category, पद, फिर तारीख के अनुसार क्रमबद्ध होती है। केवल Accepted और Unconfirmed असाइनमेंट शामिल होते हैं; जिस पद पर कोई नहीं है, उसकी भी एक पंक्ति खाली असाइनमेंट फ़ील्ड के साथ लौटती है। `startDate` और `endDate` आवश्यक हैं |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | सेवा अवलोकन के **Text Volunteers** भेजने से पहले का पूर्वावलोकन: सीमा में असाइन स्वयंसेवकों के लिए `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` (हर व्यक्ति एक बार, opted-out और बिना नंबर वाले छोड़े गए, साझा नंबर एक बार गिने गए, 200 तक सीमित) |
| GET | `/presenter` | JWT | — | अगले 7 दिनों की योजनाएँ प्राप्त करें (presenter दृश्य) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | सक्रिय सेवा असाइनमेंट पुष्टि वर्कफ़्लो (`workflowType = "assignmentConfirmation"`) जिन्हें कोई योजना चुन सकती है: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | योजना प्रकार के लिए वर्तमान योजना प्राप्त करें |
| GET | `/public/signup/:churchId` | Public | — | स्व-साइनअप के लिए खुली योजनाएँ, सबसे पहले वाली पहले, हर एक अपने स्व-साइनअप पदों सहित (`categoryName`, फिर `name` के अनुसार क्रमबद्ध, साथ में Accepted/Unconfirmed असाइनमेंट की `filledCount`) और समय। स्वयंसेवकों के नाम नहीं। जब चर्च सेटिंग `volunteerSignupNextOnly` `"true"` हो, तो हर योजना प्रकार की केवल पहली योजना लौटाई जाती है। हर `plan` में एक गणना की गई `signupDeadline` (ISO instant, या `null`) होती है: योजना के सबसे पहले `service`-प्रकार समय से `signupDeadlineHours` पहले (यदि कोई service समय नहीं है तो कोई भी समय वाली प्रविष्टि; यदि योजना में कोई समय नहीं है तो `serviceDate` पर चर्च के समय क्षेत्र में 9:00) |
| GET | `/signup/:planId/volunteers` | JWT | — | योजना के स्व-साइनअप पदों के लिए `[{ positionId, names }]` (Accepted/Unconfirmed असाइनी के प्रदर्शित नाम)। जब तक योजना का `showVolunteerNames` चालू न हो, `[]` लौटाता है |
| POST | `/` | JWT | Ministry edit | योजनाएँ बनाएँ या अपडेट करें (एकल ऑब्जेक्ट या सरणी स्वीकार)। योजना को किसी सेवा पुष्टि वर्कफ़्लो में शामिल करने के लिए `confirmationWorkflowId` सेट करें, या भविष्य के अनुरोधों के लिए बाहर रहने हेतु `null`। समय-सीमा हटाने के लिए `signupDeadlineHours: null` भेजें; फ़ील्ड छोड़ने पर सहेजा गया मान बना रहता है |
| POST | `/copy/:id` | JWT | Ministry edit | पदों, समयों, असाइनमेंट और सेवा क्रम आइटमों सहित योजना कॉपी करें। बॉडी में `ministryId`, `serviceDate`, `copyMode` ("none", "positions", "all") और `copyServiceOrder` (boolean) होते हैं। `targetPlanId` के बिना एक नई योजना बनती है, और `notes`, `signupDeadlineHours`, `showVolunteerNames`, और `autoReplaceOnDecline` स्रोत योजना से आते हैं जब तक बॉडी उन्हें न दे। `targetPlanId` के साथ, कॉपी उस मौजूदा योजना को भरती है (कॉलर को उसे संपादित करने योग्य होना चाहिए)। B1Admin का **Repeat weekly** विकल्प हर सप्ताह के लिए इसे एक बार कॉल करता है, हर बार पिछले सप्ताह बनी योजना से कॉपी करते हुए |
| POST | `/notifyRange` | JWT | Ministry edit | तारीख सीमा में असाइन हर स्वयंसेवक को सेवा-शेड्यूल की एक सूचना भेजें, जो उनके असाइनमेंट (योजना, तारीख और पद) के सारांश के रूप में ईमेल होती है। बॉडी: `{ startDate, endDate, ministryId, planTypeId? }`; पहले तीन आवश्यक हैं (400)। Accepted और Unconfirmed असाइनमेंट शामिल हैं, हर व्यक्ति के लिए एक संदेश, 200 लोगों तक सीमित। `{ sent, failed, capped }` लौटाता है |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | तारीख सीमा में असाइन हर स्वयंसेवक को चर्च के टेक्स्टिंग प्रदाता के माध्यम से टेक्स्ट करें। बॉडी: `{ startDate, endDate, ministryId, planTypeId?, message }` (संदेश 1600 अक्षर तक; मर्ज फ़ील्ड प्रति प्राप्तकर्ता हल होते हैं)। पूर्वावलोकन गिनती के साथ `recipientCount`, `successCount`, `failCount`, और भेजना जल्दी रुकने पर `error` (`no_provider` या `insufficient_credits`) लौटाता है |
| POST | `/:id/issueRequests` | JWT | Plan edit | योजना के नए Unconfirmed, अभी तक सूचित न किए गए असाइनमेंट को उसके पुष्टि वर्कफ़्लो से जारी करें: हर एक को सूचित चिह्नित करता है और प्रति असाइनमेंट एक वर्कफ़्लो कार्ड शुरू करता है। खाली बॉडी; `{ issued }` लौटाता है। तब तक विफल होता है जब तक योजना प्रकाशित न हो (`prepared` नहीं), उसका सक्रिय `confirmationWorkflowId` कम से कम एक चरण के साथ न हो, और उसकी उत्तर समय-सीमा न बीती हो |
| POST | `/:id/sendRequests` | JWT | Plan edit | प्रकाशित योजना पर हर उस व्यक्ति को सूचित करें जिससे अभी तक नहीं पूछा गया है, हर व्यक्ति को एक सूचना, जिसमें उसकी सभी पोज़ीशन सूचीबद्ध हों। बॉडी अनदेखी होती है, और जिन लोगों ने मना किया है उन्हें छोड़ दिया जाता है। `{ sent, failed, unsaved }` लौटाता है। योजना अस्थायी रूप से तय (penciled in) होने पर या पुष्टि वर्कफ़्लो का उपयोग करने पर `400` (इसके लिए `/:id/issueRequests` का उपयोग करें); ऐसी कोई योजना न होने पर `404` |
| POST | `/autofill/:id` | JWT | Plan edit | योजना के लिए स्वयंसेवक असाइनमेंट स्वतः भरें। बॉडी: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | योजना का सबसे हाल का स्वतः-भराव पलटें: उस run द्वारा बने और अभी भी Unconfirmed असाइनमेंट हटाता है और योजना का `lastAutofillRunId` साफ़ करता है। `{ removed }` लौटाता है (पलटने के लिए कोई run न होने पर 0) |
| DELETE | `/:id` | JWT | Plan edit | योजना और उससे जुड़े सभी समय, असाइनमेंट, पद और योजना आइटम हटाएँ |

### उदाहरण: योजना कॉपी करना

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## योजना प्रकार (Plan Types)

बेस पाथ: `/doing/planTypes`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी योजना प्रकार सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से योजना प्रकार प्राप्त करें |
| GET | `/ids?ids=` | JWT | — | अल्पविराम से अलग IDs द्वारा कई योजना प्रकार प्राप्त करें |
| GET | `/ministryId/:ministryId` | JWT | — | किसी सेवकाई के योजना प्रकार प्राप्त करें |
| POST | `/` | JWT | Ministry edit | योजना प्रकार बनाएँ या अपडेट करें। किसी योजना प्रकार को दूसरे मंत्रालय में ले जाने के लिए दोनों में Ministry edit चाहिए |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | योजना प्रकार का पाठ-trim सहेजें: किसी एक अनुकूलित योजना ने अपने सेवा क्रम में जो भाग पाठ से रखे, वे इस योजना प्रकार में शेड्यूल किए गए पाठों पर फिर से लागू होते हैं। बॉडी: `{ fromPlanId, applyUpcoming?, preview? }`। `fromPlanId` इसी योजना प्रकार की ऐसी पाठ-लिंक्ड योजना होनी चाहिए जिसके सेवा क्रम में अभी भी पाठ आइटम हों (अन्यथा 400)। `preview: true` के साथ कुछ नहीं सहेजा जाता और परिणाम `{ keep, upcoming: [{ planId, name, serviceDate }] }` होता है, यानी वे आगामी पाठ जिन पर trim लागू होता। अन्यथा `{ keep, applied }` लौटाता है; `applyUpcoming: true` उन आगामी पाठों को फिर से trim करता है, उनका सेवा क्रम बदलता है, और उन्हें `applied` में `{ planId, name, serviceDate, warning }` के रूप में सूचीबद्ध करता है |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | योजना प्रकार का सहेजा गया पाठ-trim साफ़ करें |
| DELETE | `/:id` | JWT | Ministry edit | योजना प्रकार हटाएँ |

## योजना टेम्पलेट (Plan Templates)

बेस पाथ: `/doing/plantemplates`

योजना के पुन: उपयोग योग्य स्नैपशॉट, जो हर सेवकाई के लिए संग्रहीत होते हैं। `data` एक JSON स्ट्रिंग है जिसमें `{ notes, items, positions }` होता है: योजना की टिप्पणियाँ, सेवा क्रम आइटम और पद।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | किसी सेवकाई के योजना टेम्पलेट नाम के अनुसार सूचीबद्ध करें |
| GET | `/:id` | JWT | Ministry edit | ID से योजना टेम्पलेट प्राप्त करें (न मिलने पर 404) |
| POST | `/` | JWT | Ministry edit | योजना टेम्पलेट बनाएँ या अपडेट करें (batch)। फ़ील्ड: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | योजना को टेम्पलेट के रूप में सहेजें: योजना की टिप्पणियाँ, सेवा क्रम आइटम और पद `data` में कैप्चर करता है। नया टेम्पलेट बनाने के लिए बॉडी `{ name, ministryId }`, या मौजूदा टेम्पलेट का स्नैपशॉट ताज़ा करने के लिए `{ id }` (उसका नाम और सेवकाई तब तक रहते हैं जब तक न दिए जाएँ; कॉलर को उस टेम्पलेट पर Ministry edit चाहिए; न मिलने पर 404) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | योजनाओं पर टेम्पलेट लागू करें। बॉडी: `{ planIds, serviceOrder?, positions? }`। टेम्पलेट की टिप्पणियाँ, यदि हों, हर योजना की टिप्पणियों की जगह लेती हैं। `serviceOrder` (डिफ़ॉल्ट true) योजना के सेवा क्रम आइटम बदलता है; `positions` (डिफ़ॉल्ट false) उसके पद बदलता है और मौजूदा असाइनमेंट हटाता है। `{ applied }` लौटाता है, जो योजनाओं की संख्या है; टेम्पलेट न मिलने पर 404 |
| DELETE | `/:id` | JWT | Ministry edit | योजना टेम्पलेट हटाएँ (न मिलने पर 404) |

## योजना आइटम (Plan Items)

बेस पाथ: `/doing/planItems`

सेवा क्रम आइटम (हेडर, सेक्शन, गीत, आदि) प्रबंधित करता है, जो एक पैरेंट-चाइल्ड ट्री संरचना में व्यवस्थित होते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | ID से योजना आइटम प्राप्त करें |
| GET | `/ids?ids=` | JWT | — | अल्पविराम से अलग IDs द्वारा कई योजना आइटम प्राप्त करें |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | उन योजनाओं पर गीत आइटम (`itemType` `song` या `arrangementKey`, जिनमें `relatedId` हो), जिनकी `serviceDate` सीमा में आती है, सबसे पुराने पहले: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`। दोनों तारीखें `YYYY-MM-DD` के रूप में आवश्यक हैं (400) |
| GET | `/plan/:planId` | JWT | — | किसी योजना के सभी योजना आइटम प्राप्त करें (ट्री संरचना लौटाता है) |
| GET | `/presenter/:churchId/:planId` | Public | — | presenter दृश्य के लिए योजना आइटम प्राप्त करें (ट्री संरचना लौटाता है) |
| POST | `/` | JWT | Plan edit | योजना आइटम बनाएँ या अपडेट करें |
| POST | `/sort` | JWT | Plan edit | योजना आइटम का सॉर्ट क्रम अपडेट करें (भाई-बहनों को पुनः क्रमबद्ध करता है) |
| DELETE | `/:id` | JWT | Plan edit | योजना आइटम हटाएँ |

## योजना आइटम समय (Plan Item Times)

बेस पाथ: `/doing/planItemTimes`

सेवा क्रम आइटमों के लिए हर सेवा-समय का रिकॉर्ड। हर रिकॉर्ड एक योजना आइटम (`planItemId`) को योजना के एक समय (`timeId`) से जोड़ता है, जिसमें `excluded` फ़्लैग (वह आइटम उस सेवा समय से बाहर है) और वैकल्पिक `positionId` होता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | किसी योजना के हर आइटम के रिकॉर्ड प्राप्त करें |
| GET | `/planItem/:planItemId` | JWT | — | एक योजना आइटम के रिकॉर्ड प्राप्त करें |
| POST | `/` | JWT | Plan edit | योजना आइटम समय बनाएँ या अपडेट करें (batch)। फ़ील्ड: `planItemId`, `timeId`, `excluded`, `positionId`। `planItemId` मौजूद न होने पर 401 लौटता है |
| DELETE | `/:id` | JWT | Plan edit | योजना आइटम समय हटाएँ |

## योजना फ़ीड (Plan Feed)

बेस पाथ: `/doing/planFeed`

presenter के लिए योजना आइटम फ़ीड प्रदान करता है। यदि कोई योजना आइटम मौजूद नहीं हैं, तो योजना के `contentId` का उपयोग करके Lessons.church venue फ़ीड से अपने आप भरता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | presenter के लिए योजना फ़ीड प्राप्त करें (खाली होने पर venue फ़ीड से अपने आप भरता है) |
| GET | `/signage/:planTypeId` | Public | — | योजना प्रकार की वर्तमान योजना (सबसे पहली योजना जो कल की या उसके बाद की तारीख की है) के लिए साइनेज फ़ीड: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`। संदेश योजना के सेवा क्रम आइटमों से आते हैं, या जब योजना में कोई न हो तो जुड़ी Lessons.church venue फ़ीड से। योजना प्रकार की कोई वर्तमान योजना न होने पर `{ messages: [] }` लौटाता है |

## पद (Positions)

बेस पाथ: `/doing/positions`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | ID से पद प्राप्त करें |
| GET | `/ids?ids=` | JWT | — | अल्पविराम से अलग IDs द्वारा कई पद प्राप्त करें |
| GET | `/plan/ids?planIds=` | JWT | — | अल्पविराम से अलग योजना IDs द्वारा कई योजनाओं के पद प्राप्त करें |
| GET | `/plan/:planId` | JWT | — | किसी योजना के सभी पद प्राप्त करें |
| POST | `/` | JWT | Plan edit | पद बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Plan edit | पद हटाएँ |

## समय (Times)

बेस पाथ: `/doing/times`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | चर्च के समय सूचीबद्ध करें। `startDate` और `endDate` के साथ (ISO timestamps, दोनों या कोई नहीं), केवल वे समय जो उस सीमा से ओवरलैप होते हैं; कोई एक गायब हो या तिथि न हो तो `400` |
| GET | `/:id` | JWT | — | ID से समय प्राप्त करें |
| GET | `/plans?planIds=` | JWT | — | अल्पविराम से अलग योजना IDs द्वारा कई योजनाओं के समय प्राप्त करें |
| GET | `/plan/:planId` | JWT | — | किसी योजना के सभी समय प्राप्त करें |
| POST | `/` | JWT | Plan edit | समय बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Plan edit | समय हटाएँ |

## बच्चे की ओर से कार्य करना {#acting-for-a-child}

परिवार का Head या Spouse अपने ही नाम से साइन इन रहते हुए परिवार के बच्चों के सेवा रिकॉर्ड के साथ काम कर सकता है। बच्चा वह है जिसकी भूमिका Child है और जिसके 18 या उससे अधिक होने की जानकारी नहीं है; जिस Head या Spouse के 18 से कम होने की जानकारी है, वह योग्य नहीं है। नियम `Api/src/shared/helpers/` में `HouseholdRole` है, जो `HouseholdAccess` के माध्यम से लागू होता है।

- **सूचियाँ**: `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (केवल वे कार्य जो बच्चे को सौंपे गए हैं), या `/doing/tasks/cards/my` में `?personId=` बच्चे के id के साथ जोड़ें। जब कॉलर उस व्यक्ति की ओर से कार्य नहीं कर सकता, तब `401`।
- **बदलाव**: किसी असाइनमेंट को स्वीकार या अस्वीकार करना, ब्लॉकआउट तिथियाँ और शेड्यूलिंग प्राथमिकताएँ सहेजना या हटाना (बच्चे का `personId` भेजें), और बच्चे को सौंपे गए कार्ड पर `POST /doing/tasks/:id/complete`।

जुड़े हुए ऐप और API कुंजियाँ केवल अपने मालिक की ओर से कार्य करते हैं, इसलिए बच्चे के लिए उन्हें अस्वीकार किया जाता है।

## असाइनमेंट (Assignments)

बेस पाथ: `/doing/assignments`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता के असाइनमेंट प्राप्त करें |
| GET | `/my/upcoming` | JWT | — | वर्तमान उपयोगकर्ता के कल से आगे की तारीख वाली योजनाओं के अधिकतम 20 असाइनमेंट (penciled-in, या `prepared`, योजनाएँ छोड़ी जाती हैं), सबसे पहले वाले पहले: `{ assignmentId, status, positionName, planId, planName, serviceDate }`। सदस्य होम पृष्ठ पर सेवा पूर्वावलोकन का समर्थन करता है |
| GET | `/my/calendar` | JWT | — | वर्तमान उपयोगकर्ता के निजी सेवा कैलेंडर फ़ीड के क्रेडेंशियल: `{ churchId, personId, token }`। सदस्यता लिंक बनाने के लिए तीनों को `GET /public/calendar` की क्वेरी स्ट्रिंग के रूप में भेजें। लॉगिन से कोई व्यक्ति जुड़ा न होने पर 400 |
| GET | `/monthCounts?date=` | JWT | — | `date` के कैलेंडर महीने की योजनाओं में हर व्यक्ति के गैर-अस्वीकृत असाइनमेंट की संख्या (डिफ़ॉल्ट वर्तमान महीना): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | किसी पद के लिए स्वयंसेवक चुनने का संदर्भ, जिसमें पद के समूह के सदस्य शामिल हैं: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`। `lastServed` बताता है कि हर व्यक्ति इस योजना की तारीख से पहले कब आख़िरी बार सेवा कर चुका है; `sameDay` बताता है कि वे उस दिन और क्या सेवा करते हैं। पद का कोई समूह न होने या योजना की तारीख न होने पर दोनों खाली होते हैं |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | किसी व्यक्ति के Accepted असाइनमेंट का iCalendar फ़ीड (`text/calendar`), प्रकाशित योजनाओं पर, 60 दिन पहले से आगे की तारीखों के लिए (500 तक)। पद की टीम पर लागू होने वाले हर सेवा समय के लिए एक इवेंट, या अन्यथा हर `service`-प्रकार समय के लिए; जिस योजना में उपयोगी समय नहीं है वह पूरे दिन का इवेंट बन जाती है। `GET /my/calendar` से मिला `token` क्रेडेंशियल है और चर्च व व्यक्ति से मेल खाना चाहिए (अन्यथा 401) |
| GET | `/public/respond?token=` | Public | — | सेवा अनुरोध ईमेल में Accept और Decline लिंक के पीछे का HTML पुष्टि पृष्ठ। एक पुष्टि बटन दिखाता है (और अस्वीकार के लिए वैकल्पिक कारण फ़ील्ड); फ़ॉर्म भेजे जाने तक कुछ नहीं बदलता। हस्ताक्षरित, समाप्त होने वाला `token` क्रेडेंशियल है: अमान्य या समाप्त होने पर, या अनुरोध बदल जाने पर (अलग व्यक्ति, पद, योजना या तारीख, या योजना वापस ड्राफ़्ट में होने पर) 400; असाइनमेंट न रहने पर 404 |
| GET | `/:id` | JWT | — | ID से असाइनमेंट प्राप्त करें |
| GET | `/plan/ids?planIds=` | JWT | — | अल्पविराम से अलग योजना IDs द्वारा कई योजनाओं के असाइनमेंट प्राप्त करें |
| GET | `/plan/:planId` | JWT | — | किसी योजना के सभी असाइनमेंट प्राप्त करें |
| POST | `/` | JWT | Plan edit | असाइनमेंट बनाएँ या अपडेट करें (स्थिति डिफ़ॉल्ट रूप से "Unconfirmed") |
| POST | `/accept/:id` | JWT | — | असाइनमेंट स्वीकार करें (असाइन किया गया व्यक्ति या [उसके माता-पिता](#acting-for-a-child) होना चाहिए) |
| POST | `/decline/:id` | JWT | — | असाइनमेंट अस्वीकार करें (असाइन किया गया व्यक्ति या [उसके माता-पिता](#acting-for-a-child) होना चाहिए) |
| POST | `/my/calendar/reset` | JWT | — | वर्तमान उपयोगकर्ता के लिए नया कैलेंडर टोकन जारी करें, जिससे पहले जारी हुए हर लिंक काम करना बंद कर देते हैं। `{ churchId, personId, token }` लौटाता है |
| POST | `/public/respond?token=` | Public | — | टोकन में मौजूद उत्तर लागू करें: असाइनमेंट को Accepted या Declined सेट करता है, सेवकाई के नेताओं को सूचित करता है, और अस्वीकार पर वैकल्पिक फ़ॉर्म फ़ील्ड `reason` (255 अक्षर तक) सहेजता है और योजना में `autoReplaceOnDecline` होने पर पद को प्रतिस्थापन से भरता है। HTML पृष्ठ लौटाता है; वही टोकन नियम और त्रुटियाँ जो GET पर हैं |
| POST | `/signup` | JWT | — | किसी पद के लिए स्व-साइनअप। बॉडी: `{ positionId }`। पद पर स्व-साइनअप की अनुमति और जगह होनी चाहिए; एक Accepted असाइनमेंट बनता है। योजना की साइनअप समय-सीमा (ऊपर की तरह उसके पहले सेवा समय से पीछे गिनी गई) बीत जाने पर "Signup deadline has passed" के साथ अस्वीकार |
| DELETE | `/signup/:id` | JWT | — | अपना स्व-साइनअप हटाएँ। योजना की साइनअप समय-सीमा के बाद "Removal deadline has passed" के साथ अस्वीकार |
| DELETE | `/:id` | JWT | Plan edit | असाइनमेंट हटाएँ |

### उदाहरण: असाइनमेंट स्वीकार करना

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## ब्लॉकआउट तारीखें (Blockout Dates)

बेस पाथ: `/doing/blockoutDates`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | ID से ब्लॉकआउट तारीख प्राप्त करें |
| GET | `/ids?ids=` | JWT | — | अल्पविराम से अलग IDs द्वारा कई ब्लॉकआउट तारीखें प्राप्त करें |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की ब्लॉकआउट तारीखें प्राप्त करें |
| GET | `/upcoming` | JWT | — | चर्च की सभी आगामी ब्लॉकआउट तारीखें प्राप्त करें |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | ब्लॉकआउट तारीखें बनाएँ या अपडेट करें (personId न मिलने पर डिफ़ॉल्ट रूप से वर्तमान उपयोगकर्ता) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | ब्लॉकआउट तारीख हटाएँ |

## शेड्यूलिंग प्राथमिकताएँ (Scheduling Preferences)

बेस पाथ: `/doing/schedulingPreferences`

हर व्यक्ति के लिए एक रिकॉर्ड, जिसे योजना का स्वतः-भराव पढ़ता है: `maxPerMonth` (योजना के कैलेंडर महीने में अपनी सीमा पर पहुँचे लोगों को छोड़ा जाता है), `preferredTimes` (अल्पविराम से अलग सेवा समय के नाम या `9:00` जैसे घड़ी समय; जिस व्यक्ति की प्राथमिकताएँ योजना के किसी समय से मेल नहीं खातीं, उसे बाकियों के बाद चुना जाता है), और `householdScheduling` (`none`, `together`, या `apart`: क्या स्वतः-भराव व्यक्ति को उसके परिवार के अन्य लोगों के साथ उसी दिन शेड्यूल करे)।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की शेड्यूलिंग प्राथमिकता प्राप्त करें |
| GET | `/people?ids=` | JWT | — | अल्पविराम से अलग व्यक्ति IDs द्वारा कई लोगों की प्राथमिकताएँ प्राप्त करें (`ids` के बिना `[]`) |
| GET | `/:id` | JWT | — | ID से शेड्यूलिंग प्राथमिकता प्राप्त करें |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | शेड्यूलिंग प्राथमिकताएँ बनाएँ या अपडेट करें (batch)। `personId` डिफ़ॉल्ट रूप से वर्तमान उपयोगकर्ता है। किसी व्यक्ति का एक ही रिकॉर्ड होता है, इसलिए सहेजने पर मौजूदा रिकॉर्ड अपडेट होता है |
| DELETE | `/:id` | JWT | Plans.Edit or own record | शेड्यूलिंग प्राथमिकता हटाएँ |

## कार्य (Tasks) {#tasks}

बेस पाथ: `/doing/tasks`

जिस कार्य में `workflowId` है, वह एक वर्कफ़्लो कार्ड है (देखें [वर्कफ़्लो](#workflows))। कार्ड हाथ से `/addToWorkflow` से जोड़े जाते हैं और `/bulk/...` तथा `/:id/...` कार्ड क्रियाओं से बदले जाते हैं। `/:id/moveStep` से `/:id/snooze` तक की कार्ड क्रियाएँ अद्यतन कार्ड लौटाती हैं, कार्ड न होने पर 404, और कॉलर उसे संपादित न कर सकता हो तो 401 लौटाती हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | वर्तमान उपयोगकर्ता के लिए खुले कार्य प्राप्त करें |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | ID से कार्य प्राप्त करें |
| GET | `/:id/contact` | JWT | Can view the card | जिस व्यक्ति के बारे में वर्कफ़्लो कार्ड है उसकी संपर्क जानकारी: `{ personId, displayName, mobilePhone, email }`। असाइन किए गए कॉलर को, जिसके पास People पहुँच नहीं है, व्यक्ति से संपर्क करने देता है |
| GET | `/open` | JWT | Tasks.View | चर्च में हर खुला कार्य जो वर्कफ़्लो कार्ड नहीं है, `taskNumber` के अनुसार |
| GET | `/closed` | JWT | — | वर्तमान उपयोगकर्ता के बंद कार्य प्राप्त करें |
| GET | `/timeline?taskIds=` | JWT | — | अल्पविराम से अलग कार्य IDs द्वारा कार्यों का टाइमलाइन डेटा प्राप्त करें |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | किसी व्यक्ति का डायरेक्टरी अपडेट कार्य प्राप्त करें |
| GET | `/person/:personId` | JWT | Tasks.View | किसी व्यक्ति से जुड़े हर कार्य और वर्कफ़्लो कार्ड, खुले और बंद, सबसे नए पहले |
| GET | `/cards/my` | JWT | — | वर्तमान उपयोगकर्ता को असाइन खुले वर्कफ़्लो कार्ड, `dueDate` के अनुसार क्रमबद्ध |
| GET | `/board/:workflowId` | JWT | Tasks.View | एक कॉल में वर्कफ़्लो बोर्ड के लिए आवश्यक सब कुछ: `{ workflow, steps, cards, routes, actions }`। `steps` `sort` क्रम में हैं, `cards` वर्कफ़्लो के खुले कार्ड हैं (`sort`, फिर `taskNumber` के अनुसार), और `routes` व `actions` वर्कफ़्लो के हर चरण मार्ग और चरण क्रिया हैं |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | कार्य बनाएँ या अपडेट करें। डायरेक्टरी अपडेट कार्य संभालने के लिए `?type=directoryUpdate` जोड़ें (फ़ोटो अपने आप अपलोड होती हैं)। Tasks.Edit के बिना, `directoryUpdate` अनुरोध केवल कार्य बना सकता है (`id` दिए जाने पर 401), और वह कॉलर के बारे में या उस परिवार के Child भूमिका वाले सदस्य के बारे में हो सकता है जब कॉलर उस परिवार का Head या Spouse हो (अन्यथा 401; दर्ज जन्मतिथि से यह नहीं दिखना चाहिए कि बच्चा 18 या उससे अधिक है, या कॉलर 18 से कम है)। `accountDeletion` अनुरोध हमेशा कॉलर के बारे में दर्ज होता है। `workflowId` या `stepId` वाला कार्य अस्वीकार होता है (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | कार्ड से नोट्स बातचीत जोड़ें। बॉडी: `{ conversationId }`। जोड़ी गई पहली बातचीत मान्य होती है; बाद की कॉल कार्ड को बिना बदले लौटाती हैं |
| POST | `/loadForGroups` | JWT | Tasks.View | विशिष्ट समूहों के लिए कार्य लोड करें। बॉडी: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | किसी सदस्य के खाता हटाने के अनुरोध (`taskType` `accountDeletion` वाला कार्य) पर निर्णय लें। बॉडी: `{ outcome, reason? }`, जहाँ `outcome` `approved` या `rejected` है। स्वीकृति पर व्यक्ति गुमनाम किया जाता है और उसका लॉगिन हटाया जाता है; अस्वीकृति के लिए कम से कम 10 अक्षरों का `reason` चाहिए। दोनों ही स्थितियों में कार्य बंद होता है और अनुरोधकर्ता को सूचित किया जाता है। कार्य हटाने का अनुरोध न होने पर 404; कार्य पहले से बंद होने या बॉडी अमान्य होने पर 400 |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | किसी एक विषय को वर्कफ़्लो में कार्ड के रूप में जोड़ें। बॉडी: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` डिफ़ॉल्ट रूप से `person`)। कार्ड `stepId` पर, या वर्कफ़्लो के पहले चरण पर शुरू होता है, और उस चरण की क्रियाएँ व `onEnter` मार्ग चलते हैं। जिस विषय का वर्कफ़्लो में पहले से खुला कार्ड है, उसे दूसरा कार्ड बनाने के बजाय वही कार्ड मिलता है। कार्ड लौटाता है (वर्कफ़्लो में चरण न होने पर `{}`); सेवा पुष्टि वर्कफ़्लो के लिए 400, जिसके कार्ड योजना से जारी होते हैं |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | कई लोगों को वर्कफ़्लो में जोड़ें। बॉडी: `{ workflowId, stepId?, people: [{ id, label }] }`। जिन लोगों का वर्कफ़्लो में पहले से खुला कार्ड है, वे छोड़ दिए जाते हैं। बनाए गए कार्ड लौटाता है; सेवा पुष्टि वर्कफ़्लो के लिए 400 |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | `/:id/moveStep` की तरह कई कार्डों को एक चरण पर ले जाएँ। बॉडी: `{ ids, stepId }`। `{ updated, skipped }` लौटाता है (ids की सरणियाँ); कार्ड तब छोड़ा जाता है जब वह न मिले, कॉलर उसे संपादित न कर सके, या `stepId` उसके वर्कफ़्लो में न हो |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | `/:id/complete` की तरह कई कार्ड बिना परिणाम मार्ग के पूरे करें। बॉडी: `{ ids }`। `{ updated, skipped }` लौटाता है |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | कई कार्ड पुनः असाइन करें। बॉडी: `{ ids, assignedToType, assignedToId, assignedToLabel }`। `{ updated, skipped }` लौटाता है |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | कई कार्ड स्नूज़ करें। बॉडी: `{ ids, days }` या `{ ids, until }`, जैसा `/:id/snooze` के लिए है। `{ updated, skipped }` लौटाता है; अमान्य snooze होने पर हर id `skipped` में लौटता है |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | कार्ड को उसके वर्कफ़्लो के दूसरे चरण में ले जाएँ। बॉडी: `{ stepId }` (चरण कार्ड के वर्कफ़्लो में न होने पर 400)। यह एक मैन्युअल स्थानांतरण है: चरण की क्रियाएँ और `onEnter` मार्ग नहीं चलते, लेकिन उसकी देय तारीख और, असाइन न किए गए कार्ड के लिए, उसका डिफ़ॉल्ट असाइनी लागू रहते हैं |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | कार्ड को `sort` क्रम में अगले चरण पर मैन्युअल रूप से ले जाएँ। अगला चरण न होने पर कार्ड बिना बदले लौटाया जाता है |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | कार्ड को पिछले चरण पर मैन्युअल रूप से ले जाएँ। पिछला चरण न होने पर कार्ड बिना बदले लौटाया जाता है |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | कार्ड का वर्तमान चरण पूरा करें। बॉडी: `{ routeId? }`। कार्ड के वर्तमान चरण के किसी मार्ग का id देने पर कार्ड उसका अनुसरण करता है: मार्ग के `targetStepId` पर (उस चरण की क्रियाएँ और `onEnter` मार्ग चलाते हुए), या `targetWorkflowId` के लिए, कार्ड बंद होता है और उसी विषय के लिए उस वर्कफ़्लो में नया कार्ड शुरू होता है। मार्ग न होने पर, या लक्ष्य रहित मार्ग होने पर, कार्ड बंद होता है। सेवा पुष्टि कार्ड इस तरह बंद नहीं होता: वह खुला रहता है, प्रतिक्रिया समय-सीमा तक स्नूज़ रहता है, जब तक स्वयंसेवक उत्तर न दे |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | मार्ग या क्रियाएँ चलाए बिना कार्ड बंद करें, और उसके इतिहास में `Removed` दर्ज करें। किसी कार्ड को बोर्ड से हटाने के लिए इसका उपयोग करें; `DELETE /:id` वर्कफ़्लो कार्ड को अस्वीकार करता है |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | कार्ड पुनः असाइन करें। बॉडी: `{ assignedToType, assignedToId, assignedToLabel }`। बदलाव कार्ड के इतिहास में दर्ज होता है, और नए असाइन किए गए व्यक्ति को सूचना मिलती है, जब तक उसने कार्ड स्वयं को असाइन न किया हो |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | कार्ड के असाइनमेंट को पिन या अनपिन करें। बॉडी: `{ pinned }` (डिफ़ॉल्ट true)। पिन रहते हुए, कार्ड किसी चरण में प्रवेश करता है तो उस चरण का डिफ़ॉल्ट असाइनी लागू नहीं होता |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | कार्ड स्नूज़ करें। बॉडी: `{ days }` (धनात्मक संख्या) या `{ until }` (भविष्य का date-time, दोनों भेजे जाने पर इसका उपयोग होता है); अन्यथा 400 `Invalid snooze date`। `snoozedUntil` सेट करता है, और स्नूज़ समाप्त होने पर असाइन किए गए व्यक्ति को सूचित किया जाता है |
| DELETE | `/:id` | JWT | Tasks.Edit | साधारण कार्य को स्थायी रूप से हटाएँ (न मिलने पर 404)। वर्कफ़्लो कार्ड और खाता हटाने के अनुरोधों को 400 से अस्वीकार किया जाता है: कार्ड बंद करने के लिए `POST /:id/remove` का, और हटाने के अनुरोध का निपटारा करने के लिए `POST /:id/accountDeletionDecision` का उपयोग करें |

## वर्कफ़्लो (Workflows) {#workflows}

बेस पाथ: `/doing/workflows`

वर्कफ़्लो ने पहले के automations का स्थान ले लिया है: `/doing/automations` और `/doing/actions` endpoints अब नहीं हैं, और एक निर्धारित automation अब `schedule` वर्कफ़्लो ट्रिगर है। ये हिस्से इस तरह जुड़ते हैं:

- **वर्कफ़्लो** क्रमबद्ध **चरणों** (उसके कॉलम) से बना एक बोर्ड है। वर्कफ़्लो को **वर्कफ़्लो श्रेणी** के अंतर्गत रखा जा सकता है।
- **कार्ड** एक कार्य है जिसमें `workflowId` और `stepId` होते हैं, और जो एक विषय के बारे में है (आमतौर पर एक व्यक्ति, `associatedWithType` और `associatedWithId` में)। कार्ड [कार्य](#tasks) के अंतर्गत दी गई कार्ड क्रियाओं से जोड़े और ले जाए जाते हैं; `POST /doing/tasks` उन्हें अस्वीकार करता है।
- किसी चरण की **चरण क्रियाएँ** होती हैं, जो कार्ड के चरण में प्रवेश करने पर `sort` क्रम में चलती हैं (ईमेल या टेक्स्ट भेजना, कुछ दिन रुकना, व्यक्ति को समूह में जोड़ना, कार्य बनाना, webhook कॉल करना, आदि), और **चरण मार्ग** होते हैं, जो तय करते हैं कि कार्ड आगे कहाँ जाएगा। `onEnter` मार्ग उसे अपने आप आगे ले जाते हैं, हमेशा या जब व्यक्ति मार्ग की शर्तों से मेल खाए। `onComplete` मार्ग वे परिणाम हैं जो कार्ड पूरा करते समय कॉलर चुनता है; एक किसी दूसरे चरण, किसी दूसरे वर्कफ़्लो तक ले जाता है, या कार्ड बंद कर देता है।
- **वर्कफ़्लो ट्रिगर** कार्ड अपने आप जोड़ते हैं। `event` ट्रिगर API में कहीं और की गतिविधि पर चलता है (व्यक्ति बनाया गया, दान, फ़ॉर्म सबमिशन, समूह में शामिल होना, और अन्य), और उसे ट्रिगर पर संग्रहीत शर्त-ट्री से फ़िल्टर करता है। `schedule` ट्रिगर मध्यरात्रि के थोड़ी देर बाद चर्च के समय क्षेत्र में मूल्यांकित होता है और हर उस व्यक्ति को जोड़ता है जो उसकी **शर्तों** से मेल खाता है, जिन्हें **संयोजनों** द्वारा AND/OR में समूहित किया जाता है। `personMatch` चरण मार्ग वही शर्तें और संयोजन उपयोग करते हैं।
- ट्रिगर जब भी कार्ड जोड़ता है, तो वह एक **निष्पादन** दर्ज करता है (`pending`, `success`, `failed`, या `paused`)। विफल प्रयास अपने आप फिर से चलता है, कुल 6 प्रयासों तक, और निष्पादन हाथ से फिर से चलाए, रोके और जारी किए जा सकते हैं।

जिस वर्कफ़्लो का `workflowType` `assignmentConfirmation` है, वह एक सेवा पुष्टि वर्कफ़्लो है। उसके कार्ड योजना से जारी होते हैं, हर असाइनमेंट के लिए एक (`POST /doing/plans/:id/issueRequests`), और वे तब बंद होते हैं जब स्वयंसेवक स्वीकार या अस्वीकार करे, अनुरोध बदला या वापस लिया जाए, या उसकी प्रतिक्रिया समय-सीमा बीत जाए।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | चर्च के सभी वर्कफ़्लो, `sort` और फिर नाम के अनुसार, सूचीबद्ध करें |
| GET | `/:id` | JWT | Tasks.View | ID से वर्कफ़्लो प्राप्त करें |
| GET | `/:id/report` | JWT | Tasks.View | बोर्ड रिपोर्ट: `{ stepCounts, overdue, throughput }`। `stepCounts` हर चरण पर खुले कार्ड है (`[{ stepId, count }]`), `overdue` वे खुले कार्ड हैं जिनकी `dueDate` बीत चुकी है और जो स्नूज़ नहीं हैं (सबसे पहले देय पहले), और `throughput` पिछले 30 दिनों में हर दिन बंद हुए कार्ड हैं (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | नए वर्कफ़्लो के लिए स्टार्टर टेम्पलेट: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | वर्कफ़्लो बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `categoryId`, `active`, `sort`, `workflowType`। `workflowType` खाली या `assignmentConfirmation` होना चाहिए, और वर्कफ़्लो बनने के बाद बदला नहीं जा सकता (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | किसी स्टार्टर टेम्पलेट से वर्कफ़्लो बनाएँ, टेम्पलेट के चरणों, चरण क्रियाओं और मार्गों के साथ। बॉडी: `{ templateKey, name? }`। अज्ञात key पर 404। `assignmentConfirmation` टेम्पलेट टेक्स्ट भेजता है, इसलिए उसके लिए Texting.Send भी चाहिए (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | वर्कफ़्लो की कॉपी बनाएँ, जिसका नाम मूल के नाम के बाद `(copy)` जोड़कर रखा जाता है, उसके चरणों और चरण क्रियाओं सहित। चरण मार्ग और उनकी शर्तें केवल सेवा पुष्टि वर्कफ़्लो के लिए कॉपी होती हैं; ट्रिगर और कार्ड कभी कॉपी नहीं होते। नया वर्कफ़्लो लौटाता है; स्रोत न मिलने पर 404, और यदि कॉलर के पास इसकी किसी [चरण क्रिया](#workflow-step-actions) की अनुमति नहीं है तो 401 |
| DELETE | `/:id` | JWT | Tasks.Admin | वर्कफ़्लो को उसके ट्रिगर, चरणों, चरण क्रियाओं और चरण मार्गों सहित हटाएँ। उसके खुले कार्ड बंद होते हैं, हटाए नहीं जाते |

## वर्कफ़्लो श्रेणियाँ (Workflow Categories)

बेस पाथ: `/doing/workflowCategories`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | वर्कफ़्लो श्रेणियाँ, `sort` और फिर नाम के अनुसार, सूचीबद्ध करें |
| GET | `/:id` | JWT | Tasks.View | ID से वर्कफ़्लो श्रेणी प्राप्त करें |
| POST | `/` | JWT | Tasks.Admin | वर्कफ़्लो श्रेणियाँ बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | वर्कफ़्लो श्रेणी हटाएँ। जो वर्कफ़्लो उसे संदर्भित करते हैं, वे जैसे हैं वैसे रहते हैं |

## वर्कफ़्लो चरण (Workflow Steps)

बेस पाथ: `/doing/workflowSteps`

चरण एक वर्कफ़्लो (`workflowId`) से संबंधित होता है और उसका `name`, `sort`, वैकल्पिक `instructions`, एक डिफ़ॉल्ट असाइनी (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) होता है जो चरण में प्रवेश करने वाले असाइन न किए गए कार्ड को मिलता है, और `expectedResponseDays`, जो प्रवेश पर कार्ड की देय तारीख सेट करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | किसी वर्कफ़्लो के चरण `sort` क्रम में सूचीबद्ध करें |
| GET | `/:id` | JWT | Tasks.View | ID से चरण प्राप्त करें |
| POST | `/` | JWT | Tasks.Admin | चरण बनाएँ या अपडेट करें (batch) |
| DELETE | `/:id` | JWT | Tasks.Admin | चरण और उसकी चरण क्रियाएँ हटाएँ। चरण के खुले कार्ड वर्कफ़्लो के पहले शेष चरण पर चले जाते हैं, या कोई चरण न बचे तो बंद कर दिए जाते हैं; चरण पर सेवा पुष्टि कार्ड बंद कर दिए जाते हैं |

## वर्कफ़्लो चरण मार्ग (Workflow Step Routes)

बेस पाथ: `/doing/workflowStepRoutes`

मार्ग एक चरण (`stepId`, उसके `workflowId` के साथ) से संबंधित होता है और उसका `trigger` (`onEnter` या `onComplete`), `kind` (`always`, `personMatch`, या `outcome`), `label`, और `sort` होता है। उसका लक्ष्य वर्कफ़्लो के भीतर जाने के लिए `targetStepId` है, दूसरे वर्कफ़्लो को विषय सौंपने के लिए `targetWorkflowId` (केवल `onComplete`), या कार्ड बंद करने के लिए कुछ नहीं। जब कोई कार्ड किसी चरण में प्रवेश करता है, तो उसके `onEnter` मार्ग `sort` क्रम में जाँचे जाते हैं और पहला जो मेल खाए उसका अनुसरण होता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | किसी चरण के मार्ग `sort` क्रम में सूचीबद्ध करें |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | किसी वर्कफ़्लो के हर मार्ग सूचीबद्ध करें |
| POST | `/` | JWT | Tasks.Admin | मार्ग बनाएँ या अपडेट करें (batch)। `personMatch` मार्ग सहेजने पर, यदि उसकी कोई न हो तो, उसका मूल संयोजन (`groupType` `and`) भी बनता है, शर्तों के लिए तैयार |
| DELETE | `/:id` | JWT | Tasks.Admin | मार्ग को उसकी शर्तों और संयोजनों सहित हटाएँ |

## वर्कफ़्लो चरण क्रियाएँ (Workflow Step Actions) {#workflow-step-actions}

बेस पाथ: `/doing/workflowStepActions`

क्रिया एक चरण (`stepId`) से संबंधित होती है और उसका `sort`, `actionType`, और `config` होता है, जो एक JSON स्ट्रिंग है जिसकी keys प्रकार पर निर्भर करती हैं:

- `delay`: `days`। कार्ड को रोकता है; प्रतीक्षा समाप्त होने पर चरण की शेष क्रियाएँ चलती हैं।
- `addNote`: `note`।
- `sendEmail`: `templateId`, `subject`। `sendText`: `message`। दोनों कार्ड के व्यक्ति के पास जाते हैं।
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`।
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`।
- `setField`: `field`, `value`, `fieldLabel`।
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`।
- `notifyPerson`: `personId`, `personLabel`, `message`।
- `webhook`: `url`। `{ cardId, workflowId, stepId, personId, personName }` को JSON के रूप में भेजता है।
- `sendAssignmentRequest` (केवल सेवा पुष्टि वर्कफ़्लो): `channel` (`email` या `sms`), `message`।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | किसी चरण की क्रियाएँ `sort` क्रम में सूचीबद्ध करें |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | किसी वर्कफ़्लो के हर चरण की क्रियाएँ सूचीबद्ध करें |
| POST | `/` | JWT | Tasks.Admin | चरण क्रियाएँ बनाएँ या अपडेट करें (batch)। क्रिया का `stepId` न मिलने पर 404; `config` वैध JSON न होने पर 400। `sendAssignmentRequest` केवल सेवा पुष्टि वर्कफ़्लो में स्वीकार होती है, उसे `channel` `email` या `sms` चाहिए (400), और `sms` के साथ Texting.Send भी चाहिए (401)। ये वर्कफ़्लो `sendEmail`, `sendText`, और `addToWorkflow` को अस्वीकार करते हैं (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | चरण क्रिया हटाएँ |

## वर्कफ़्लो ट्रिगर (Workflow Triggers)

बेस पाथ: `/doing/workflowTriggers`

ट्रिगर का `name`, `triggerKind` (`event`, डिफ़ॉल्ट, या `schedule`), वह `workflowId` जिसमें वह कार्ड जोड़ता है, और शुरू करने के लिए एक वैकल्पिक `stepId` (अन्यथा वर्कफ़्लो का पहला चरण) होता है। `event` ट्रिगर का `eventType` और `conditions` भी होते हैं, जो एक JSON स्ट्रिंग है जिसमें फ़िल्टर-ट्री होता है: समूह नोड, `{ type: "group", conjunction, children }` जिसका `conjunction` `AND` या `OR` है, और शर्त नोड, `{ type: "condition", field, operator, value }`, जिसका `operator` `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in`, या `notIn` में से एक है। `GET /fields` इवेंट प्रकार और हर एक के फ़ील्ड सूचीबद्ध करता है। `schedule` ट्रिगर का `recurs` (`daily`, `weekly`, `monthly`, या `yearly`) होता है, जो हर व्यक्ति को प्रति अवधि ट्रिगर से एक कार्ड तक सीमित करता है, या खाली होने पर कभी भी एक ही; उसकी शर्तें [शर्तें](#conditions) हैं, जिन्हें [संयोजनों](#conjunctions) द्वारा समूहित किया जाता है। `oncePerSubject` (डिफ़ॉल्ट true) के साथ, जिस विषय का कभी वर्कफ़्लो में कार्ड रहा हो उसे फिर नहीं जोड़ा जाता; `allowRepeatAfterClose` (डिफ़ॉल्ट false) इसे केवल उन विषयों तक सीमित करता है जिनका खुला कार्ड है। `active` डिफ़ॉल्ट रूप से true होता है।

निष्पादन `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }` है, जहाँ `eventType` मूल इवेंट, `schedule`, या `runNow` है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | चर्च के सभी ट्रिगर, नाम के अनुसार, सूचीबद्ध करें |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | वे ट्रिगर सूचीबद्ध करें जो किसी वर्कफ़्लो में कार्ड जोड़ते हैं |
| GET | `/fields` | JWT | Tasks.View | वे इवेंट प्रकार जिनका `event` ट्रिगर उपयोग कर सकता है, और जिन फ़ील्ड की शर्तें जाँच सकती हैं: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | किसी ट्रिगर के 100 सबसे हाल के निष्पादन, सबसे नए पहले |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | किसी वर्कफ़्लो के 200 सबसे हाल के निष्पादन, सबसे नए पहले |
| GET | `/check` | Internal | — | अभी हर सक्रिय `schedule` ट्रिगर चलाएँ, सभी चर्चों के लिए। निर्धारित टाइमर के लिए server-to-server fallback है, जो internal API key header से सुरक्षित है (उसके बिना 401)। `{ success: true }` लौटाता है |
| POST | `/` | JWT | Tasks.Admin | ट्रिगर बनाएँ या अपडेट करें (batch)। `donation.` या `subscription.` इवेंट के लिए ट्रिगर जोड़ना, या किसी ट्रिगर को किसी दूसरे वर्कफ़्लो की ओर इंगित करना, इसके लिए भी Donations.View चाहिए (उसके बिना 401)। `schedule` ट्रिगर सहेजने पर, यदि उसका कोई न हो तो, उसका मूल संयोजन (`groupType` `and`) भी बनता है |
| POST | `/:id/runNow` | JWT | Tasks.Admin | ट्रिगर को अभी उस हर व्यक्ति पर लागू करें जो उससे मेल खाता है। `schedule` ट्रिगर अपनी शर्तें उसके सामान्य प्रति-अवधि और प्रति-व्यक्ति नियमों के साथ चलाता है। `event` ट्रिगर `person.created` और `person.updated` (जो भी उसकी शर्तों से मेल खाए) के लिए, और `group.member.added` और `list.member.added` (उसकी शर्तों में नामित समूह या सूची के वर्तमान सदस्य) के लिए समर्थित है, और जिस किसी का वर्कफ़्लो में कभी कार्ड रहा हो उसे छोड़ता है। `{ created, skipped }` लौटाता है; किसी अन्य इवेंट प्रकार या गायब समूह/सूची शर्त पर `{ error }` के साथ 400; न मिलने पर 404 |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | ट्रिगर निष्क्रिय करें और उसके लंबित निष्पादन रोकें। ट्रिगर लौटाता है; न मिलने पर 404 |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | ट्रिगर फिर सक्रिय करें और उसके रोके गए निष्पादन तुरंत देय होकर लंबित पर लौटें। ट्रिगर लौटाता है; न मिलने पर 404 |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | निष्पादन अभी दोबारा चलाएँ और उसकी नई स्थिति के साथ लौटाएँ। न मिलने पर 404; पहले से सफल होने या ट्रिगर हटा दिए जाने पर 400 |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | लंबित निष्पादन रोकें ताकि वह फिर से न चले। न मिलने पर 404; लंबित न होने पर 400 |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | रोके गए निष्पादन को तुरंत देय होकर लंबित पर लौटाएँ। न मिलने पर 404; रोका हुआ न होने पर 400 |
| DELETE | `/:id` | JWT | Tasks.Admin | ट्रिगर को उसकी शर्तों और संयोजनों सहित हटाएँ |

## शर्तें (Conditions) {#conditions}

बेस पाथ: `/doing/conditions`

शर्त `schedule` वर्कफ़्लो ट्रिगर या `personMatch` चरण मार्ग के शर्त-ट्री में एक परीक्षण है। यह एक संयोजन (`conjunctionId`) से संबंधित है और उसका `field`, `fieldData`, `operator`, `value`, और `label` होता है। `field` `today` हो सकता है (चर्च की वर्तमान तारीख पर परीक्षण; `fieldData`, एक JSON स्ट्रिंग, `datePart` को `dayOfMonth`, `dayOfWeek`, या `month` सेट कर सकता है), `giving` (जो नियमित दानदाता छूट गए हैं; `fieldData` `regularWeeks`, `minWeeks`, और `lapsedWeeks` सेट करता है), या membership मॉड्यूल द्वारा मिलाया गया कोई व्यक्ति फ़ील्ड, जहाँ `value` `{currentMonth}` जैसा सापेक्ष टोकन हो सकता है। `field` `giving` वाली शर्त सहेजने या हटाने के लिए Tasks.Admin के अलावा Donations.View भी चाहिए।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | ID से शर्त प्राप्त करें |
| GET | `/trigger/:id` | JWT | Tasks.View | किसी वर्कफ़्लो ट्रिगर की सभी शर्तें प्राप्त करें |
| GET | `/stepRoute/:id` | JWT | Tasks.View | किसी चरण मार्ग की सभी शर्तें प्राप्त करें |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | शर्तें बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | शर्त हटाएँ |

## संयोजन (Conjunctions) {#conjunctions}

बेस पाथ: `/doing/conjunctions`

संयोजन शर्तों को एक ट्री में समूहित करते हैं। हर संयोजन ठीक एक मालिक से संबंधित होता है, एक वर्कफ़्लो ट्रिगर (`triggerId`) या एक चरण मार्ग (`stepRouteId`), और किसी दूसरे संयोजन के अंतर्गत नेस्ट हो सकता है (`parentId`; मूल में कोई नहीं होता)। `groupType` `OR` हो तो उसकी किसी भी शर्त या बच्चे समूह से मेल खाने वाले लोग मेल खाते हैं; कोई अन्य मान उन सभी की माँग करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | ID से संयोजन प्राप्त करें |
| GET | `/trigger/:id` | JWT | Tasks.View | किसी वर्कफ़्लो ट्रिगर के सभी संयोजन प्राप्त करें |
| GET | `/stepRoute/:id` | JWT | Tasks.View | किसी चरण मार्ग के सभी संयोजन प्राप्त करें |
| POST | `/` | JWT | Tasks.Admin | संयोजन बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Tasks.Admin | संयोजन हटाएँ |

## सामग्री प्रदाता प्रमाणीकरण (Content Provider Auths)

बेस पाथ: `/doing/contentProviderAuths`

बाहरी सामग्री प्रदाताओं (जैसे प्रेज़ेंटेशन सॉफ़्टवेयर एकीकरण) के लिए OAuth प्रमाणीकरण रिकॉर्ड प्रबंधित करता है।

`accessToken` और `refreshToken` को `EncryptionHelper` से संग्रह में एन्क्रिप्ट किया जाता है और पढ़ते समय डिक्रिप्ट किया जाता है। API `accessToken` को सादे टोकन के रूप में लौटाता है और हर प्रतिक्रिया से `refreshToken` छोड़ देता है; क्लाइंट `POST /refresh` के माध्यम से रिफ़्रेश करते हैं। एन्क्रिप्शन से पहले सहेजी गई पंक्तियों में सादा टेक्स्ट है (जिसमें कभी `|` नहीं होता); वे जैसी हैं वैसी पढ़ी जाती हैं, और अगली बार सहेजे जाने पर एन्क्रिप्ट हो जाती हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | सभी सामग्री प्रदाता प्रमाणीकरण सूचीबद्ध करें |
| GET | `/:id` | JWT | Plans.Edit | ID से सामग्री प्रदाता प्रमाणीकरण प्राप्त करें |
| GET | `/ids?ids=` | JWT | Plans.Edit | अल्पविराम से अलग IDs द्वारा कई सामग्री प्रदाता प्रमाणीकरण प्राप्त करें |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | किसी सेवकाई के सभी सामग्री प्रदाता प्रमाणीकरण प्राप्त करें |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | किसी विशिष्ट सेवकाई और प्रदाता के लिए प्रमाणीकरण रिकॉर्ड प्राप्त करें |
| GET | `/church` | JWT | Plans.Edit | चर्च-स्तरीय कनेक्शन सूचीबद्ध करें, जिनमें `ministryId` नहीं है |
| GET | `/church/:providerId` | JWT | Plans.Edit | किसी प्रदाता का चर्च-स्तरीय कनेक्शन प्राप्त करें |
| POST | `/` | JWT | Plans.Edit | सामग्री प्रदाता प्रमाणीकरण बनाएँ या अपडेट करें |
| POST | `/church/:providerId` | JWT | Plans.Edit | किसी प्रदाता का चर्च-स्तरीय कनेक्शन बनाएँ या बदलें। बॉडी: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`। `accessToken` आवश्यक है (400); `refreshToken` न भेजने पर संग्रहीत वाला रहता है, और `tokenType` डिफ़ॉल्ट रूप से `Bearer` है |
| POST | `/exchange` | JWT | Plans.Edit | सर्वर पर किसी प्रदाता का OAuth (PKCE) साइन-इन पूरा करें और टोकन सहेजें। बॉडी: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`। `ministryId` भेजे जाने पर उस सेवकाई के कनेक्शन में सहेजता है, अन्यथा चर्च-स्तरीय में, और जो संग्रहीत था उसे बदलता है। कोई पैरामीटर गायब होने, प्रदाता के code exchange को समर्थित न करने, या exchange विफल होने पर 400 |
| POST | `/refresh` | JWT | Plans.Edit | ऐसा कनेक्शन लौटाएँ जिसका उपयोग योग्य access token हो, समाप्त होने पर पहले उसे रिफ़्रेश करके। बॉडी: `{ providerId, ministryId? }`। क्लाइंट इसी route से रिफ़्रेश करते हैं, क्योंकि इस controller की प्रतिक्रियाएँ `refreshToken` छोड़ देती हैं। कोई कनेक्शन न होने पर 404 `Not linked`; रिफ़्रेश न हो सकने पर 400 |
| DELETE | `/:id` | JWT | Plans.Edit | सामग्री प्रदाता प्रमाणीकरण हटाएँ |

## प्रदाता प्रॉक्सी (Provider Proxy)

बेस पाथ: `/doing/providerProxy`

बाहरी सामग्री प्रदाताओं (जैसे ProPresenter, EasyWorship) के लिए अनुरोधों को आगे भेजता है। टोकन समाप्त होने पर टोकन रिफ़्रेश अपने आप संभालता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | सामग्री प्रदाता की फ़ाइलें ब्राउज़ करें। बॉडी: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | सामग्री प्रदाता से प्रेज़ेंटेशन प्राप्त करें। बॉडी: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | सामग्री प्रदाता से प्लेलिस्ट प्राप्त करें। बॉडी: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | किसी सामग्री आइटम के निर्देश प्राप्त करें। बॉडी: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | किसी सामग्री आइटम के विस्तृत निर्देश प्राप्त करें। बॉडी: `{ ministryId, providerId, path }` |

## स्क्रीन (Screens)

बेस पाथ: `/doing/screens`

साइनेज स्क्रीन चर्च के वे उपकरण हैं जो FreePlay ऐप के साथ पंजीकृत हैं। स्क्रीन उस स्क्रीन समूह का शेड्यूल चलाती है जिसे वह सौंपी गई है (डिवाइस का `contentType` `freeplayScreen` है और उसका `contentId` स्क्रीन समूह ID है)। दोनों डिवाइस routes स्वयं स्क्रीन द्वारा कॉल होते हैं और `x-device-secret` header में डिवाइस के secret से प्रमाणित होते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | चर्च के FreePlay डिवाइस सूचीबद्ध करें: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`। किसी स्क्रीन समूह को सौंपे डिवाइस के लिए `screenGroupId` और `screenGroupName` सेट होते हैं; `status` `POST /status/:deviceId` पर उसकी आख़िरी रिपोर्ट है |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: वह समय क्षेत्र जिसमें शेड्यूल प्रविष्टि के समय पढ़े जाते हैं (चर्च का, अन्यथा उसके campus का, अन्यथा `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | प्लेबैक मैनिफ़ेस्ट जिसे स्क्रीन डाउनलोड करती है: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`। `occurrences` अगले 7 दिनों के लिए स्क्रीन समूह का शेड्यूल है, जिसमें ओवरलैप हल किए गए हैं (`[{ id, title, start, end, endBehavior, items }]`), `fallback` समूह की डिफ़ॉल्ट प्लेलिस्ट के आइटम हैं, और `rev` परिवर्तन पहचानने के लिए सामग्री का hash है। हर आइटम में `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, वैकल्पिक request `headers`, और `resolve` (`url`, या ऐसी मीडिया के लिए `lan` जिसे स्क्रीन अपने स्थानीय नेटवर्क पर पाती है) होते हैं। `x-device-secret` header आवश्यक है (401); डिवाइस किसी स्क्रीन समूह को सौंपा न होने या समूह न रहने पर 404 |
| POST | `/status/:deviceId` | Public | — | स्क्रीन की स्थिति रिपोर्ट करें। JSON बॉडी डिवाइस के `status` के रूप में संग्रहीत होती है और उसका `lastActiveDate` अपडेट होता है। `x-device-secret` header आवश्यक है (401) |

## स्क्रीन तैयारी {#screen-readiness}

बेस पाथ: `/doing/screenReadiness`

शनिवार की उस ईमेल के लिए सेटिंग्स (opt-in) जो बताती है कि कौन-सी स्क्रीन रविवार के लिए तैयार नहीं हैं।

| मेथड | पाथ | ऑथ | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`। `people` उन लोगों की सूची देता है जिन्हें चुना जा सकता है, `[{ id, displayName }]` के रूप में: Plans.Edit वाले हर व्यक्ति, चर्च के एडमिन, और कॉलर स्वयं |
| POST | `/` | JWT | Plans.Edit | सेटिंग्स सहेजें। बॉडी: `{ enabled, personIds }`। जो id `people` में नहीं हैं उन्हें हटा दिया जाता है। सहेजे गए `{ enabled, personIds }` लौटाता है; `enabled` true हो और कोई न बचे तो `400` |

## स्क्रीन समूह (Screen Groups)

बेस पाथ: `/doing/screenGroups`

स्क्रीन समूह उन स्क्रीनों का समूह है जो एक ही शेड्यूल साझा करती हैं। `defaultPlaylistId` समूह की फ़ॉलबैक प्लेलिस्ट का नाम है, जो स्क्रीन मैनिफ़ेस्ट में `fallback` के रूप में लौटाई जाती है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | स्क्रीन समूह, नाम के अनुसार, सूचीबद्ध करें |
| GET | `/:id` | JWT | Plans.Edit | ID से स्क्रीन समूह प्राप्त करें |
| POST | `/` | JWT | Plans.Edit | स्क्रीन समूह बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | स्क्रीन समूह और उसकी शेड्यूल प्रविष्टियाँ हटाएँ |

## प्लेलिस्ट (Playlists)

बेस पाथ: `/doing/playlists`

प्लेलिस्ट मीडिया `items` की एक नामित, क्रमबद्ध सूची है, हर आइटम `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` के रूप में, जिसका `mediaType` `video`, `image`, या `audio` है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | प्लेलिस्ट, नाम के अनुसार, सूचीबद्ध करें |
| GET | `/:id` | JWT | Plans.Edit | ID से प्लेलिस्ट प्राप्त करें |
| POST | `/` | JWT | Plans.Edit | प्लेलिस्ट बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `items`; `updatedAt` सर्वर सेट करता है |
| DELETE | `/:id` | JWT | Plans.Edit | प्लेलिस्ट हटाएँ |

## शेड्यूल प्रविष्टियाँ (Schedule Entries)

बेस पाथ: `/doing/scheduleEntries`

शेड्यूल प्रविष्टि किसी स्क्रीन समूह (`screenGroupId`) के कैलेंडर पर सामग्री रखती है। `targetType` `playlist` (`targetId` प्लेलिस्ट ID है), `planType` (`targetId` योजना प्रकार ID है, और स्क्रीन उस योजना प्रकार की वर्तमान योजना चलाती है), या `providerFolder` (`providerId` और `providerPath`) है। `start` और `end` चर्च के समय क्षेत्र में दीवार-घड़ी समय हैं, `YYYY-MM-DDTHH:mm:ss` में बिना offset के लिखे हुए। `recurrenceRule` एक iCalendar RRULE स्ट्रिंग है (जो रोज़ से अधिक बार दोहराने वाला नियम एक बार चलता है), और `exceptionDates` छोड़ी जाने वाली तारीखों की सूची है। `endBehavior` `loop` (डिफ़ॉल्ट), `fallback`, या `teacherPaced` है; अब हटाया गया `holdLast` `teacherPaced` के रूप में चलता है। `enabled` डिफ़ॉल्ट रूप से true है। जहाँ प्रविष्टियाँ ओवरलैप होती हैं, वहाँ जो सबसे बाद में शुरू हुई थी वह चलती है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | चर्च की सभी शेड्यूल प्रविष्टियाँ, `start` के अनुसार, सूचीबद्ध करें |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | किसी स्क्रीन समूह की शेड्यूल प्रविष्टियाँ, `start` के अनुसार, सूचीबद्ध करें |
| GET | `/:id` | JWT | Plans.Edit | ID से शेड्यूल प्रविष्टि प्राप्त करें |
| POST | `/` | JWT | Plans.Edit | शेड्यूल प्रविष्टियाँ बनाएँ या अपडेट करें (batch) |
| DELETE | `/:id` | JWT | Plans.Edit | शेड्यूल प्रविष्टि हटाएँ |

## संबंधित पृष्ठ

- [Membership Endpoints](./membership.md) — लोग, समूह, भूमिकाएँ और अनुमतियाँ
- [Attendance Endpoints](./attendance.md) — सेवा और विज़िट ट्रैकिंग
- [Module Structure](../module-structure.md) — कोड संगठन के पैटर्न
