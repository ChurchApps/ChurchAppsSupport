---
title: "ApiHelper"
description: "Packages वर्कस्पेस में ChurchApps Express APIs द्वारा उपयोग किए जाने वाले @churchapps/apihelper पैकेज का संदर्भ, जिसमें लोकल बिल्ड, Yarn पोर्टल से टेस्टिंग और changeset प्रकाशन शामिल हैं।"
---

# ApiHelper

<div class="article-intro">

`@churchapps/apihelper` पैकेज ChurchApps Express.js APIs के लिए सर्वर-साइड उपयोगिताएँ प्रदान करता है। इसमें बेस कंट्रोलर क्लास, JWT प्रमाणीकरण, डेटाबेस उपयोगिताएँ और AWS एकीकरण शामिल हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- **Node.js** और **Git** इंस्टॉल करें -- देखें [Prerequisites](../setup/prerequisites.md)
- [Packages वर्कस्पेस](./index.md) सेटअप और रिलीज़ फ़्लो से परिचित हो जाएँ
- यह पैकेज [`@churchapps/helpers`](./helpers.md) पर निर्भर करता है (peer dependency के रूप में) और उसे री-एक्सपोर्ट करता है

</div>

## इसमें क्या शामिल है

- **CustomBaseController** -- API कंट्रोलर के लिए बेस क्लास, जो `inversify-express-utils` पर आधारित है
- **Auth** -- `CustomAuthProvider`, `AuthenticatedUser`, और `Principal` के माध्यम से JWT प्रमाणीकरण
- **डेटाबेस उपयोगिताएँ** -- MySQL कनेक्शन प्रबंधन के लिए `DB.query` / `DB.queryOne` और `Pool` क्लास, साथ ही स्कीमा सेटअप के लिए `MySqlHelper` और `DBCreator`। Api अपना डेटा SQLite में रखता है और इनका उपयोग नहीं करता। 2.0.0 से, `mysql2` एक वैकल्पिक peer dependency है: जो ऐप `Pool`, `DB`, या `DBCreator` उपयोग करता है उसे `mysql2` को अपनी dependencies में जोड़ना होगा, अन्यथा `Pool.initPool()` एक त्रुटि फेंकता है जो यही बताती है
- **AWS एकीकरण** -- S3 फ़ाइल स्टोरेज और SSM Parameter Store से पढ़ने के लिए `AwsHelper`
- **ईमेल** -- SES और SMTP ट्रांसपोर्ट को सपोर्ट करने वाला `EmailHelper`
- **कॉन्फ़िग लोडिंग** -- `EnvironmentBase` कनेक्शन स्ट्रिंग और सीक्रेट्स को एनवायरनमेंट वेरिएबल या Parameter Store से पढ़ता है
- **Logging** -- `LoggingHelper` हर संदेश के लिए stdout पर एक JSON पंक्ति लिखता है। Lambda पर पंक्तियाँ फ़ंक्शन के अपने CloudWatch log group में जाती हैं; 2.0.0 से पहले वे एक अलग `<appName>_<appEnv>` group में जाती थीं
- **विविध** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## लोकल डेवलपमेंट के लिए सेटअप

यह पैकेज [Packages](https://github.com/ChurchApps/Packages) वर्कस्पेस में है, जहाँ अन्य साझा लाइब्रेरियाँ भी हैं:

1. वर्कस्पेस क्लोन करें:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. वर्कस्पेस रूट पर डिपेंडेंसी इंस्टॉल करें:

   ```bash
   cd Packages && yarn install
   ```

3. बिल्ड करें (TypeScript को `dist/` में कंपाइल करता है):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   या डिपेंडेंसी क्रम में हर पैकेज बिल्ड करने के लिए रूट पर `yarn build` चलाएँ।

किसी उपभोक्ता API में बदलावों का परीक्षण करने के लिए, एक अस्थायी Yarn portal का उपयोग करें -- देखें [उपभोक्ता ऐप के विरुद्ध लोकल डेवलपमेंट](./index.md#local-development-against-a-consuming-app)।

## प्रकाशन

रिलीज़ changesets के माध्यम से होती हैं: हर बदलाव के साथ वर्कस्पेस रूट पर `yarn changeset` चलाएँ, फिर रिलीज़ के लिए तैयार होने पर `yarn publish-all` चलाएँ। पूरे फ़्लो के लिए [साझा लाइब्रेरियों का अवलोकन](./index.md#releasing-with-changesets) देखें।

:::info
मुख्य Api और AskApi इस पैकेज पर निर्भर हैं (AskApi अभी भी एक पुराने 0.x संस्करण पर है)। LessonsApi अब इसका उपयोग नहीं करता और `src/shared/` तथा `src/http/` में अपने छोटे helpers रखता है। बदलाव करते समय, प्रकाशित करने से पहले मुख्य Api के विरुद्ध लोकल रूप से परीक्षण करें।
:::

## संबंधित लेख

- **[Helpers](./helpers.md)** -- बेस उपयोगिता पैकेज, जिस पर यह पैकेज निर्भर करता है
- **[Module Structure](../api/module-structure.md)** -- API मॉड्यूल में कंट्रोलर और auth middleware कैसे उपयोग होते हैं
- **[Local API Setup](../api/local-setup.md)** -- लोकल डेवलपमेंट के लिए API सेटअप करना
