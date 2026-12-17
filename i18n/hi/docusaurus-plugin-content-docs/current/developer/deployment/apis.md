---
title: "API डिप्लॉयमेंट"
description: "CloudFormation के साथ ChurchApps API को AWS Lambda पर deploy करें, जिसमें demo और prod वर्कफ़्लो, change-set पूर्वावलोकन, रोलबैक, डेटाबेस schema अपग्रेड और SSM कॉन्फ़िगरेशन शामिल हैं।"
---

# API डिप्लॉयमेंट

<div class="article-intro">

ChurchApps APIs को Api रिपो में एक CloudFormation टेम्पलेट और डिप्लॉय स्क्रिप्ट (`deploy/template.json` और `deploy/deploy.mjs`) AWS Lambda फ़ंक्शन के रूप में डिप्लॉय करते हैं। यह पेज डिप्लॉय वर्कफ़्लो, पूर्वावलोकन और रोलबैक, इन्फ़्रास्ट्रक्चर बदलाव, और demo व production वातावरण के लिए कॉन्फ़िगरेशन समझाता है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- स्थानीय रूप से API सेट करें -- देखें [Local API Setup](../api/local-setup.md)
- Api रिपॉज़िटरी में **Deploy Demo**, **Deploy Prod**, और **Rollback Prod** वर्कफ़्लो चलाने की अनुमति रखें। डिप्लॉय क्रेडेंशियल रिपॉज़िटरी के GitHub Actions secrets में रहते हैं

</div>

## डिप्लॉय कैसे चलता है

Api केवल GitHub Actions द्वारा डिप्लॉय होता है: **Deploy Demo** हर `main` पर push पर चलता है, और **Deploy Prod** मैन्युअली शुरू किया जाता है (workflow dispatch)। कोई staging वातावरण नहीं है, और अब आपकी मशीन से चलाने के लिए `deploy-demo` या `deploy-prod` स्क्रिप्ट नहीं है।

हर वर्कफ़्लो:

1. जाँचता है कि रिलीज़ डेटाबेस schema या storage कोड बदलती है या नहीं, और अगर बदलती है तो पहले SQLite workers अपडेट करता है (देखें [Database Schema Upgrades](#database-migrations))।
2. कोड बनाता है (`yarn build`) और रनटाइम निर्भरताओं की Lambda layer (`yarn build-layer`)।
3. `node deploy/deploy.mjs deploy --stage <demo|Prod>` चलाता है। यह `deploy/template.json` से CloudFormation स्टैक `api-<Stage>` को एक change set के माध्यम से अपडेट करता है। Serverless Framework और `serverless.yml` अब उपयोग नहीं होते।
4. जाँचता है कि हर फ़ंक्शन चल रहा है और API स्वस्थ रिपोर्ट करता है।

Change set चलने से पहले प्रिंट और जाँची जाती है। Lambda कोड और कॉन्फ़िगरेशन अपडेट (और सामान्य Lambda version, layer version, और API Gateway deployment रोटेशन) के अलावा कुछ भी जॉब को कुछ बदलने से पहले ही रोक देता है। अपडेट के बाद, स्क्रिप्ट हर फ़ंक्शन की लाइव कॉन्फ़िगरेशन की तुलना टेम्पलेट से करती है।

- **Preview** - वर्कफ़्लो को `plan` चेक करके मैन्युअली चलाएँ, किसी भी ब्रांच से। यह change set बनाती है, प्रिंट करती है और हटाती है, और दिखाती है कि लाइव फ़ंक्शन build से कैसे अलग हैं। कुछ नहीं बदलता।
- **Roll back** - हर डिप्लॉय `recorded release <id>` लॉग करता है, और हर वातावरण के लिए आखिरी 10 releases रखे जाते हैं। Production के लिए, **Rollback Prod** चलाएँ (`releases_back`, डिफ़ॉल्ट 1, या एक सटीक `release_id`; पूर्वावलोकन के लिए `plan` जाँचें)। Demo के लिए, **Deploy Demo** चलाएँ जिसमें `rollback_release` सेट हो। रोलबैक उस release का टेम्पलेट, कोड और layer फिर से डिप्लॉय करता है।
- **AWS के बिना पैकेज करें** - `yarn deploy-package` zips, टेम्पलेट और `.deploy/resolved-template.json` बनाता है और लिखता है (हर stage का मान भरा हुआ, SSM मान `<ssm:/path>` के रूप में दिखाए गए), AWS को छुए बिना।

## इन्फ़्रास्ट्रक्चर बदलना

कोई फ़ंक्शन, टाइमर, REST रूट, या SSM सेटिंग जोड़ने के लिए, `deploy/template.json` को सीधे संपादित करें, किसी मौजूदा ब्लॉक की प्रति बनाकर। Api का `README.md` बताता है कि हर प्रकार के बदलाव को किन संसाधनों की ज़रूरत है।

क्योंकि change-set गेट कुछ भी नया रोकता है, बदलाव को परखने के लिए अपनी ब्रांच से `plan` चेक करके उस stage का वर्कफ़्लो चलाएँ। योजना नए संसाधन सूचीबद्ध करती है। मर्ज होने के बाद, `allow_changes` को ठीक उन प्रविष्टियों पर सेट करके डिप्लॉय करें, कॉमा से अलग, इस रूप में `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (उदाहरण के लिए `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`)। केवल सूचीबद्ध बदलाव पास होते हैं, और जो प्रविष्टि कुछ भी मेल न खाए, वह रन को विफल करती है। Demo मर्ज पर डिप्लॉय होता है, इसलिए ऐसे बदलाव का पहला demo डिप्लॉय गेट पर रुक जाता है बिना कुछ बदले: `main` से `allow_changes` के साथ **Deploy Demo** मैन्युअली फिर चलाएँ, फिर उसी तरह **Deploy Prod**।

## डेटाबेस स्कीमा अपग्रेड {#database-migrations}

Production और demo अपना डेटा private worker servers पर SQLite फ़ाइलों में रखते हैं (देखें [Database](../api/database.md))। Workers फ़ाइलों को स्वयं अपग्रेड करते हैं, इसलिए deploy के लिए कोई अलग माइग्रेशन चरण चलाने की ज़रूरत नहीं है:

- Deploy workflow storage कोड की तुलना आखिरी सत्यापित रिलीज़ से करता है। अगर वह बदला है, तो API deploy करने से पहले workflow workers को अपडेट और जाँचता है। बाकी रिलीज़ workers को अकेला छोड़ती हैं।
- **Deploy Prod** storage बदलाव तभी भेजता है जब वही commit demo पर सफलतापूर्वक deploy हो चुका हो।
- किसी चर्च की फ़ाइल को API उस चर्च को सेवा देने से पहले कोई आवश्यक अपग्रेड मिलता है।

**Rollback Prod** केवल Lambda कोड को वापस करता है। अपग्रेड की गई फ़ाइलें अपग्रेड रहती हैं, इसलिए ऐसे schema बदलाव करें जिनके साथ पिछला API संस्करण अब भी काम कर सके। `plan` चिह्नित करके workflow चलाने से storage कभी नहीं छुआ जाता।

बैकअप, जाँच और पुनर्प्राप्ति जैसे होस्टेड संचालन के लिए, Api रिपॉज़िटरी में [Hosted SQLite operations](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) देखें।

## क्या बनता है

हर API डिप्लॉय ये AWS Lambda फ़ंक्शन बनाता या अपडेट करता है:

| फ़ंक्शन | उद्देश्य |
|----------|---------|
| `web` | API Gateway के माध्यम से HTTP अनुरोध हैंडलर |
| `mcpAuthorizer` | `/mcp` अनुरोधों के लिए टोकन पूर्व-जाँच |
| `socket` | WebSocket कनेक्शन हैंडलर |
| `timer15Min` | व्यक्तिगत ईमेल सूचनाएँ, हर 30 मिनट में (नाम ऐतिहासिक है) |
| `timerMidnight` | दैनिक डाइजेस्ट ईमेल |
| `timerScheduledTasks` | दैनिक शेड्यूल्ड कार्य |
| `timerWebhooks` | वेबहुक डिलीवरी और शेड्यूल्ड पुश, हर मिनट |
| `migrate` | पुष्टि करता है कि SQLite डायरेक्टरी कॉन्फ़िगर है। यह अब schema नहीं बदलता |
| `sesFeedback` | SNS से SES bounce और complaint सूचनाएँ |

## वातावरण कॉन्फ़िगरेशन

डिप्लॉय किए गए वातावरण में, कॉन्फ़िगरेशन `.env` फ़ाइलों के बजाय **AWS SSM Parameter Store** से आता है। डिप्लॉय स्क्रिप्ट `deploy/template.json` में `Metadata.SsmParameters` के अंतर्गत सूचीबद्ध SSM मान पढ़ती है (`/demo/...` और `/prod/...` जैसे पथ) और उन्हें NoEcho स्टैक parameters के माध्यम से फ़ंक्शनों को environment variables के रूप में देती है, ताकि वे कभी प्रिंट न हों। चूँकि मान डिप्लॉय के समय पढ़े जाते हैं, किसी मान को बदलने के बाद फिर डिप्लॉय करें (या रोलबैक करें, जो उन्हें नए सिरे से पढ़ता है)।

:::warning
Production के क्रेडेंशियल कभी repository में commit न करें। सभी संवेदनशील कॉन्फ़िगरेशन AWS SSM Parameter Store में रखा जाना चाहिए और रनटाइम पर एक्सेस किया जाना चाहिए।
:::

:::tip
`main` पर हर मर्ज पहले demo वातावरण में डिप्लॉय होता है। Deploy Prod चलाने से पहले अपना बदलाव वहाँ जाँचें (उदाहरण के लिए [demo.b1.church](https://demo.b1.church) पर)।
:::

## संबंधित लेख

- **[Local API Setup](../api/local-setup.md)** -- विकास के लिए API सेट करना
- **[Module Structure](../api/module-structure.md)** -- Lambda फ़ंक्शन आर्किटेक्चर को समझना
- **[Web App Deployment](./web-apps.md)** -- फ़्रंटएंड एप्लिकेशन डिप्लॉय करना
