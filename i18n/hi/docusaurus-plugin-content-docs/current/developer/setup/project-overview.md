---
title: "प्रोजेक्ट अवलोकन"
description: "हर ChurchApps रिपॉज़िटरी को श्रेणी के अनुसार देखें, जिसमें फ़्रेमवर्क, dev पोर्ट, डेटाबेस, और साझा @churchapps पैकेज उन्हें कैसे जोड़ते हैं, developer setup दस्तावेज़ में।"
---

# प्रोजेक्ट अवलोकन

<div class="article-intro">

ChurchApps लगभग 20 स्वतंत्र रिपॉज़िटरी से बना है, जिनमें से हर एक [ChurchApps GitHub organization](https://github.com/ChurchApps) के अंतर्गत प्रकाशित है। यह पेज श्रेणी के अनुसार व्यवस्थित सभी प्रोजेक्टों की पूरी सूची देता है, साथ में उनके फ़्रेमवर्क, पोर्ट और आपसी संबंध।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- जिस प्रोजेक्ट श्रेणी पर आप काम करना चाहते हैं, उसकी [prerequisites](./prerequisites.md) इंस्टॉल करें

</div>

## बैकएंड APIs

सभी APIs Node.js, Express और TypeScript से बने हैं, और एक CloudFormation टेम्पलेट और डिप्लॉय स्क्रिप्ट के साथ AWS Lambda पर डिप्लॉय होते हैं।

| प्रोजेक्ट | उद्देश्य | Dev पोर्ट | डेटाबेस |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | मुख्य मॉड्यूलर मोनोलिथ, जो सदस्यता, उपस्थिति, कंटेंट, दान, मैसेजिंग और doing को कवर करता है | 8084 | SQLite: हर चर्च के लिए एक फ़ाइल, साथ में एक साझा डायरेक्टरी |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Lessons.church बैकएंड | 8090 | एक ही SQLite डेटाबेस |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | OpenAI द्वारा संचालित AI क्वेरी टूल | -- | -- |

:::info
मुख्य **Api** प्रोजेक्ट एक मॉड्यूलर मोनोलिथ है। हर module (membership, attendance, content, giving, messaging, doing) की अपनी तालिकाएँ हैंं और वह `/membership` या `/giving` जैसे सब-पाथ पर उपलब्ध है। Production में, API Gateway के पीछे एक Lambda फ़ंक्शन उन सभी को सेवा देता है।
:::

## Web Apps

| प्रोजेक्ट | फ़्रेमवर्क | Dev पोर्ट | उद्देश्य |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | चर्च प्रशासन डैशबोर्ड |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | सार्वजनिक-मुखी चर्च सदस्य ऐप |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Lessons.church फ़्रंटएंड |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | डेटा आयात/निर्यात उपयोगिता |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Static | -- | स्टैटिक चर्च ब्रोशर वेबसाइट |

## Mobile Apps

सभी mobile apps Expo के साथ React Native का उपयोग करते हैं।

| प्रोजेक्ट | उद्देश्य | प्रमुख संस्करण |
|---------|---------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | चेक-इन कियोस्क ऐप | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Android TV पाठ प्रदर्शन | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | कंटेंट प्लेबैक (TV OS सहित) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | FreeShow के लिए मोबाइल रिमोट कंट्रोल | Expo |

## Desktop

| प्रोजेक्ट | स्टैक | उद्देश्य |
|---------|-------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | प्रस्तुति और पूजा सॉफ़्टवेयर |

## साझा लाइब्रेरी

साझा कोड `@churchapps` scope के अंतर्गत npm पर प्रकाशित होता है, और ऊपर के प्रोजेक्ट इसे सामान्य npm निर्भरताओं के रूप में उपयोग करते हैं। सभी साझा पैकेज एक ही रिपॉज़िटरी में रहते हैं -- [Packages](https://github.com/ChurchApps/Packages) -- जो एक Yarn workspace के रूप में प्रबंधित है और changesets के साथ जारी होता है।

| पैकेज | उद्देश्य | उपयोग करने वाले |
|---------|---------|----------|
| `@churchapps/helpers` | मूल उपयोगिताएँ और साझा TypeScript interfaces (DateHelper, ApiHelper, CurrencyHelper, आदि) | LessonsApi को छोड़कर सभी प्रोजेक्ट |
| `@churchapps/apihelper` | Express सर्वर उपयोगिताएँ (auth, base controllers, डेटाबेस एक्सेस, AWS एकीकरण) | Api, AskApi |
| `@churchapps/apphelper` | React component लाइब्रेरी, जिसमें login, donations, forms, markdown, और website building के लिए subpath modules हैं | सभी web apps |
| `@churchapps/content-providers` | तृतीय-पक्ष कंटेंट प्रदाता का abstraction (Lessons.church, Planning Center, Dropbox, और अन्य) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | B1.church इंटीग्रेशन टूलकिट: webhooks, REST client, OAuth | बाहरी इंटीग्रेशन developers |
| `@churchapps/texting` | SMS प्रदाता का abstraction | Api |

workspace सेटअप और release workflow के लिए देखें [Shared Libraries](../shared-libraries/index.md)।

## प्रोजेक्ट संबंध

```
Frontend Apps              Shared Libraries           Backend APIs
--------------             ----------------           ------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      AskApi
FreeShow     ──────┘
                           @churchapps/apihelper ◄────┘
```

सभी frontend apps `@churchapps/helpers` पर निर्भर हैं। Web apps अतिरिक्त रूप से `@churchapps/apphelper` पैकेज पर निर्भर हैं। Api और AskApi `@churchapps/helpers` और `@churchapps/apihelper`, दोनों पर निर्भर हैं। LessonsApi कोई साझा पैकेज उपयोग नहीं करता।

## अगले चरण

- **[Environment Variables](./environment-variables.md)** -- APIs से जुड़ने के लिए अपनी `.env` फ़ाइलें कॉन्फ़िगर करें
- **[API Local Setup](../api/local-setup.md)** -- बैकएंड API स्थानीय रूप से सेट करें
