---
title: "स्थानीय API सेटअप"
description: "ChurchApps API को स्थानीय रूप से सेट करें: रिपो क्लोन करें, छह MySQL मॉड्यूल डेटाबेस कॉन्फ़िगर करें, स्कीमा initialize करें, और हॉट-रीलोड dev server शुरू करें।"
---

# स्थानीय API सेटअप

<div class="article-intro">

यह गाइड आपको स्थानीय विकास के लिए ChurchApps API सेट करने की प्रक्रिया बताती है। आप रिपो क्लोन करेंगे, अपने डेटाबेस कनेक्शन कॉन्फ़िगर करेंगे, स्कीमा initialize करेंगे, और हॉट रीलोड के साथ dev server शुरू करेंगे।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- **Node.js 24+**, **Git**, और **MySQL 8.0+** इंस्टॉल करें -- देखें [Prerequisites](../setup/prerequisites.md)
- ऐसा MySQL उपयोगकर्ता बनाएं जिसके पास डेटाबेस बनाने की अनुमति हो
- API कॉन्फ़िगरेशन के लिए [Environment Variables](../setup/environment-variables.md) संदर्भ देखें

</div>

## चरण-दर-चरण सेटअप

### 1. रिपॉज़िटरी क्लोन करें

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. डिपेंडेंसी इंस्टॉल करें

प्रोजेक्ट Yarn का उपयोग करता है (एक गार्ड `npm install` को ब्लॉक करता है):

```bash
cd Api
yarn install
```

### 3. एनवायरनमेंट वेरिएबल कॉन्फ़िगर करें

```bash
cp .env.sample .env
```

`.env` खोलें और अपने MySQL कनेक्शन स्ट्रिंग कॉन्फ़िगर करें। हर मॉड्यूल को अपने डेटाबेस कनेक्शन की ज़रूरत है, इस प्रारूप में:

```
mysql://root:password@localhost:3306/dbname
```

आपको सभी छह मॉड्यूल डेटाबेस (membership, attendance, content, giving, messaging, doing) के कनेक्शन स्ट्रिंग चाहिए।

### 4. डेटाबेस initialize करें

```bash
npm run initdb
```

यह अपने आप छहों डेटाबेस और उनकी टेबल बनाता है।

:::tip
आप `npm run initdb -- --module=membership` (या `attendance`, `content`, `giving`, `messaging`, `doing`) से किसी एक मॉड्यूल का डेटाबेस initialize कर सकते हैं।
:::

### 5. dev server शुरू करें

```bash
npm run dev
```

API हॉट रीलोड के साथ [http://localhost:8084](http://localhost:8084) पर शुरू होता है।

## मुख्य कमांड

| कमांड | विवरण |
|---------|-------------|
| `npm run dev` | हॉट रीलोड के साथ dev server शुरू करें (tsx watch) |
| `npm run build` | साफ़ करें, TypeScript कंपाइल करें, और assets कॉपी करें |
| `npm run test` | बिल्ट-इन Node test runner (`node:test`) से टेस्ट चलाएं |
| `npm run test:watch` | watch mode में टेस्ट चलाएं |
| `npm run test:coverage` | coverage के साथ टेस्ट चलाएं |
| `npm run lint` | auto-fix के साथ ESLint चलाएं (ESLint ही एकमात्र formatter है) |

## डिप्लॉयमेंट

Staging एनवायरनमेंट बंद कर दिया गया है। Api `main` पर हर push पर demo एनवायरनमेंट में डिप्लॉय होता है, और मैन्युअल **Deploy Prod** workflow के माध्यम से production में डिप्लॉय होता है, जो लंबित डेटाबेस माइग्रेशन भी लागू करता है। विवरण के लिए देखें [API Deployment](../deployment/apis.md)।

## स्थानीय लाइब्रेरी विकास

यदि आपको API के साथ एक साझा लाइब्रेरी (`@churchapps/helpers` या `@churchapps/apihelper`) विकसित करनी है, तो [Packages](https://github.com/ChurchApps/Packages) workspace में उसे build करें और API में एक अस्थायी Yarn portal जोड़ें:

```bash
# Packages workspace में
yarn build

# API डायरेक्टरी में
yarn link ../Packages/helpers
# ... परीक्षण करें ...
yarn unlink ../Packages/helpers && yarn install
```

इससे आप npm पर प्रकाशित किए बिना API के विरुद्ध लाइब्रेरी परिवर्तनों का परीक्षण कर सकते हैं। विवरण के लिए देखें [Shared Libraries](../shared-libraries/index.md#local-development-against-a-consuming-app) -- और link द्वारा `package.json` में लिखे portal resolution को कभी commit न करें।

## संबंधित लेख

- **[Database](./database.md)** -- database-per-module आर्किटेक्चर को समझना
- **[Module Structure](./module-structure.md)** -- controllers, repositories और models कैसे व्यवस्थित हैं
- **[Shared Libraries](../shared-libraries/index.md)** -- `@churchapps/helpers` और `@churchapps/apihelper` के साथ काम करना
