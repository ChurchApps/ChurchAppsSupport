---
title: "डेवलपर दस्तावेज़"
description: "ChurchApps डेवलपर दस्तावेज़ में अपना रास्ता खोजें: स्थानीय सेटअप, API और वेब ऐप गाइड, साझा लाइब्रेरी, मोबाइल बिल्ड, और ओपन-सोर्स प्रोजेक्ट के लिए डिप्लॉयमेंट।"
---

# डेवलपर दस्तावेज़

<div class="article-intro">

ChurchApps लगभग 20 ओपन-सोर्स प्रोजेक्ट्स का एक संग्रह है, जो मिलकर एक पूर्ण चर्च प्रबंधन प्लेटफ़ॉर्म देते हैं। ये प्रोजेक्ट्स बैकएंड API, वेब एप्लिकेशन, मोबाइल ऐप, एक डेस्कटॉप एप्लिकेशन, और साझा लाइब्रेरी तक फैले हैं -- और सभी TypeScript में लिखे गए हैं। यह खंड स्थानीय विकास वातावरण सेट करने और योगदान शुरू करने के लिए आवश्यक सब कुछ देता है।

</div>

## आर्किटेक्चर एक नज़र में

ये प्रोजेक्ट **स्वतंत्र रिपॉज़िटरी** हैं (monorepo नहीं)। साझा कोड `@churchapps/*` स्कोप के तहत npm पर प्रकाशित होता है और सामान्य डिपेंडेंसी के रूप में उपयोग होता है। इसका अर्थ है कि आप पूरे ecosystem को क्लोन किए बिना एक ही प्रोजेक्ट पर काम कर सकते हैं।

मुख्य विशेषताएं:

- **भाषा:** हर जगह TypeScript
- **बैकएंड:** Node.js / Express APIs, CloudFormation के माध्यम से AWS Lambda पर डिप्लॉय
- **वेब:** React 19 (Vite और Next.js), Material-UI 7
- **मोबाइल:** Expo के साथ React Native
- **Database:** SQLite, हर चर्च के लिए एक फ़ाइल के साथ एक साझा डायरेक्टरी

## इस खंड में क्या है

- **[Setup](./setup/index.md)** -- स्थानीय विकास वातावरण, पूर्व-आवश्यकताएं, और कॉन्फ़िगरेशन
  - [Prerequisites](./setup/prerequisites.md) -- आवश्यक उपकरण और सॉफ़्टवेयर
  - [Project Overview](./setup/project-overview.md) -- सभी प्रोजेक्ट एक नज़र में
  - [Environment Variables](./setup/environment-variables.md) -- `.env` फ़ाइलें कॉन्फ़िगर करना
- **[API](./api/index.md)** -- कोर API स्थानीय सेटअप, डेटाबेस स्टोरेज, और मॉड्यूल संरचना
- **[Web Apps](./web-apps/index.md)** -- B1Admin, B1App, और LessonsApp को स्थानीय रूप से चलाना
- **[Mobile Apps](./mobile/index.md)** -- B1Checkin और अन्य Expo ऐप बनाना
- **[Shared Libraries](./shared-libraries/index.md)** -- Helpers, ApiHelper, और AppHelper के साथ काम करना
- **[Deployment](./deployment/index.md)** -- APIs, वेब ऐप, और मोबाइल ऐप डिप्लॉय करना
- **[FreePlay Content Provider](./freeplay-content-provider.md)** -- अपनी लेसन लाइब्रेरी को FreePlay से एकीकृत करना

## समुदाय और संसाधन

| संसाधन | लिंक |
|----------|------|
| GitHub Organization | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Issue Tracker | [ChurchAppsSupport Issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Slack Community | [Join Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
योगदान शुरू करने का सबसे तेज़ तरीका है कोई वेब ऐप (जैसे B1Admin) चुनना, उसे साझा **demo APIs** की ओर इंगित करना, और फ्रंटएंड परिवर्तन करना शुरू करना। किसी डेटाबेस या API सेटअप की ज़रूरत नहीं है।
:::
