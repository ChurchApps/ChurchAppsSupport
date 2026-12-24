---
title: "स्थानीय API सेटअप"
description: "ChurchApps API को स्थानीय रूप से सेट करें: रिपो क्लोन करें, dependencies इंस्टॉल करें, अंतर्निहित SQLite स्टोरेज के साथ हॉट-रीलोड dev server शुरू करें, और नमूना डेटा लोड करें।"
---

# स्थानीय API सेटअप

<div class="article-intro">

यह गाइड आपको स्थानीय विकास के लिए ChurchApps API सेट करने की प्रक्रिया बताती है। आप रिपो क्लोन करेंगे, उसकी dependencies इंस्टॉल करेंगे, और हॉट रीलोड के साथ dev server शुरू करेंगे। API अपना SQLite डेटाबेस स्वयं बनाता है, इसलिए किसी डेटाबेस सर्वर को इंस्टॉल करने की ज़रूरत नहीं है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- **Node.js 24+** और **Git** इंस्टॉल करें -- देखें [आवश्यकताएँ](../setup/prerequisites.md)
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
corepack enable
yarn install
```

### 3. dev server शुरू करें {#3-start-the-dev-server}

```bash
yarn dev
```

API [http://localhost:8084](http://localhost:8084) पर हॉट रीलोड के साथ शुरू होता है। पहली बार चलने पर यह `.storage/development` के अंतर्गत खाली SQLite फ़ाइलें और अपनी keys बनाता है। `.env` फ़ाइल या AWS credentials की ज़रूरत नहीं है।

### 4. नमूना डेटा लोड करें (वैकल्पिक) {#4-load-sample-data-optional}

dev server बंद करें, फिर चलाएँ:

```bash
yarn reset-demo
yarn dev
```

इससे तीन नमूना चर्च बनते हैं। पासवर्ड `password` के साथ `demo@b1.church` से साइन इन करें। आपका पहले का स्थानीय डेटा नए फ़ोल्डर के बगल में, टाइमस्टैंप वाले फ़ोल्डर में रखा जाता है।

:::warning
ये खाते केवल स्थानीय उपयोग के लिए हैं। dev server को कभी इंटरनेट पर उजागर न करें।
:::

### 5. वैकल्पिक सेटिंग्स जोड़ें {#5-add-optional-settings}

`yarn dev` `.env` फ़ाइल नहीं पढ़ता। किसी ऐसी सुविधा को आज़माने के लिए जिसे key चाहिए (जैसे `YOUTUBE_API_KEY`), server शुरू करने से पहले वेरिएबल को अपने shell में export करें। `.env.sample` उपलब्ध सेटिंग्स की सूची देता है। पुराने सेटअप की डेटाबेस सेटिंग्स, जैसे `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL`, या `MYSQL_` से शुरू होने वाली कोई भी सेटिंग, API को शुरू होने से रोकती हैं, इसलिए उन्हें अपने shell से हटा दें।

## मुख्य कमांड

| कमांड | विवरण |
|---------|-------------|
| `yarn dev` | हॉट रीलोड के साथ dev server शुरू करें (tsx watch) |
| `yarn initdb` | सर्वर शुरू किए बिना स्थानीय डेटाबेस फ़ाइलें बनाएँ या अपग्रेड करें |
| `yarn populateDemo` | खाली development डायरेक्टरी में नमूना डेटा जोड़ें |
| `yarn reset-demo` | मौजूदा डेटा एक तरफ़ रखें और नमूना डेटा के साथ फिर से शुरू करें |
| `yarn build` | साफ़ करें, TypeScript कंपाइल करें, और assets कॉपी करें |
| `yarn test` | बिल्ट-इन Node test runner (`node:test`) से टेस्ट चलाएँ |
| `yarn test:sqlite` | एक अस्थायी सर्वर और नमूना डेटा के विरुद्ध API routes जाँचें |
| `yarn test:watch` | watch mode में टेस्ट चलाएँ |
| `yarn test:coverage` | coverage के साथ टेस्ट चलाएँ |
| `yarn lint` | auto-fix के साथ ESLint चलाएँ (ESLint ही एकमात्र formatter है) |

उसी डेटा को खोलने वाली कमांड चलाने से पहले dev server बंद करें। एक समय में केवल एक प्रक्रिया इसका उपयोग कर सकती है।

## CLI के लिए टोकन प्राप्त करना {#cli-token}

किसी स्क्रिप्ट या टर्मिनल से होस्टेड API को कॉल करने के लिए, Api रिपॉज़िटरी में एक स्वतंत्र सहायक है जो ब्राउज़र के माध्यम से साइन इन करता है और एक एक्सेस टोकन प्रिंट करता है। इसके लिए Node 20 या बाद का संस्करण चाहिए और कोई पैकेज नहीं।

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

अपने टूल को जिन [scopes](./api-keys.md#scopes) की ज़रूरत है उनके नाम दें, या उस चर्च में आप जो कुछ कर सकते हैं उसके लिए `--full-access` पास करें। साइन-इन लिंक खोलने के बजाय उसे प्रिंट करने के लिए `--no-browser` जोड़ें। टोकन एक गुप्त जानकारी है, इसलिए इसे किसी लॉग या फ़ाइल में न लिखें। जो चीज़ बिना निगरानी के चलती है उसके लिए इसके बजाय [API कुंजी](./api-keys.md) का उपयोग करें।

## डिप्लॉयमेंट

Staging एनवायरनमेंट बंद कर दिया गया है। Api `main` पर हर push पर demo एनवायरनमेंट में डिप्लॉय होता है, और मैन्युअल **Deploy Prod** workflow के माध्यम से production में डिप्लॉय होता है। दोनों, जब कोई release स्कीमा बदलता है, तो पहले डेटाबेस वर्कर अपडेट करते हैं। विवरण के लिए देखें [API Deployment](../deployment/apis.md)।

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

- **[Database](./database.md)** -- साझा डायरेक्टरी, चर्च की फ़ाइलें, और स्कीमा में बदलाव
- **[Module Structure](./module-structure.md)** -- controllers, repositories और models कैसे व्यवस्थित हैं
- **[Shared Libraries](../shared-libraries/index.md)** -- `@churchapps/helpers` और `@churchapps/apihelper` के साथ काम करना
