---
title: "प्रमाणीकरण और अनुमतियाँ"
description: "डेवलपर्स के लिए ChurchApps API का संदर्भ: JWT लॉगिन, साइन-इन कोड, SSO, दो-चरणीय साइन-इन, OAuth 2.0 प्रवाह, API कुंजियाँ और अनुमति मॉडल।"
---

# प्रमाणीकरण और अनुमतियाँ

<div class="article-intro">

ChurchApps API JWT-आधारित प्रमाणीकरण का उपयोग करता है। उपयोगकर्ता लॉग इन करके एक टोकन प्राप्त करते हैं, जो उनकी पहचान, चर्च सदस्यता और अनुमतियों को एन्कोड करता है। यह पृष्ठ साइन-इन प्रवाहों (पासवर्ड, ईमेल से भेजा गया कोड, सिंगल साइन-ऑन, दो-चरणीय), अनुमति मॉडल, OAuth, TV ऐप्स द्वारा उपयोग किए जाने वाले प्रदाता रिले और API कुंजी प्रबंधन को कवर करता है।

</div>

## लॉगिन प्रवाह

### मानक लॉगिन

```
POST /membership/users/login
```

**Auth:** Public

तीन में से एक क्रेडेंशियल प्रकार स्वीकार करता है:

| फ़ील्ड | विवरण |
|-------|-------------|
| `email` + `password` | मानक ईमेल/पासवर्ड लॉगिन |
| `jwt` | मौजूदा JWT के साथ पुनः प्रमाणीकरण |
| `authGuid` | एक बार उपयोग होने वाला auth GUID, जो `verifyCode`, आमंत्रण ईमेल के लिंक, या ऐसे `register` से आता है जिसमें सर्वर पर ईमेल कॉन्फ़िगर नहीं है |

**Response:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

इस प्रतिक्रिया में सबसे ऊपर कोई token फ़ील्ड नहीं है। हर `userChurches` प्रविष्टि में उस चर्च तक सीमित एक `jwt` होता है; इसे बाद के अनुरोधों में `Authorization: Bearer <jwt>` के रूप में भेजें। `user.jwt` केवल उपयोगकर्ता की पहचान करता है (कोई चर्च या अनुमति नहीं), और हर `apis` प्रविष्टि का अपना `jwt` होता है, जिसमें चर्च टोकन के समान claims के साथ `apiName` भी होता है। ये सभी 2 दिन बाद समाप्त हो जाते हैं; `user.jwt` को उसके बाद भी 30 दिन तक इस endpoint पर `jwt` के रूप में वापस भेजकर नई प्रतिक्रिया पाई जा सकती है।

एक प्रविष्टि में `actFor` भी हो सकता है, जिसमें वे बच्चे होते हैं जिनकी ओर से व्यक्ति `[{ id, name }]` के रूप में कार्य कर सकता है। इसका उपयोग केवल यह तय करने के लिए करें कि क्या दिखाना है: API हर अनुरोध की जाँच स्वयं करता है (देखें [बच्चे की ओर से कार्य करना](./doing.md#acting-for-a-child))।

अगर लॉगिन के दौरान किसी चर्च का डेटा पढ़ा नहीं जा सकता, तो वह चर्च `userChurches` से बाहर रहता है और उसका ID `unavailableChurchIds` में सूचीबद्ध होता है। यह फ़ील्ड और `incompleteChurchRoleLookup` (जब कुछ भूमिका खोजें विफल होती हैं तब `true`) केवल तभी दिखते हैं जब कोई समस्या हो।

यह उदाहरण संक्षिप्त है। हर `church` में `archivedDate`, उसके पते के फ़ील्ड और उसकी लोगो सेटिंग्स रखने वाला `settings` सरणी भी होता है; हर group में `tags` होते हैं; हर अनुमति में `contentId` होता है; और `apis` में खाली `permissions` सूची वाली `ReportingApi` प्रविष्टि हो सकती है। विफल लॉगिन `401` के साथ `{ "errors": ["Login failed"] }` लौटाता है, और बहुत अधिक विफल प्रयासों पर `429` लौटता है।

### दो-चरणीय साइन-इन {#two-factor-sign-in}

उपयोगकर्ता ऑथेंटिकेटर-ऐप (TOTP) दो-चरणीय साइन-इन चालू कर सकते हैं। ऐसे उपयोगकर्ताओं के लिए, `email` + `password`, `authGuid`, या SSO लॉगिन टोकन नहीं लौटाता। इसके बजाय एक चुनौती (challenge) लौटाता है:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

चुनौती टोकन 5 मिनट तक वैध है। कोड के साथ उसे उसी endpoint पर वापस भेजें:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` उपयोगकर्ता का वर्तमान 6-अंकीय ऑथेंटिकेटर कोड या उनके दस एकल-उपयोग backup codes में से कोई एक हो सकता है। गलत कोड `Invalid code` लौटाता है, और बार-बार विफलताएँ प्रति खाता दर-सीमित (rate limited) होती हैं। `jwt` पुनः-लॉगिन पर कभी चुनौती नहीं दी जाती, इसलिए मौजूदा सत्र लगातार रिफ़्रेश होते रहते हैं। लॉगिन प्रतिक्रिया यह नहीं बताती कि दो-चरणीय साइन-इन चालू है या नहीं; साइन-इन उपयोगकर्ता यह नीचे दिए `GET /status` से पढ़ते हैं।

नीचे दिए endpoints दो-चरणीय साइन-इन का प्रबंधन करते हैं। पहले चार साइन-इन उपयोगकर्ता के अपने खाते पर काम करते हैं; रीसेट केवल सर्वर एडमिन के लिए है।

Base path: `/membership/users/mfa`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | कॉल करने वाले की अपनी स्थिति: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | सेटअप शुरू (या दोबारा शुरू) करता है; QR कोड के लिए `{ secret, otpauthUrl }` लौटाता है। `/enable` सफल होने तक कुछ भी लागू नहीं होता। यदि दो-चरणीय साइन-इन पहले से चालू है तो 400 |
| POST | `/enable` | JWT | — | बॉडी: `{ code }`, जो `/setup` के secret का वर्तमान ऑथेंटिकेटर कोड है। इसे चालू करता है और `{ backupCodes }` एक बार लौटाता है। गलत कोड (`Invalid code`) या सेटअप लंबित न होने पर (`Start setup again`) 400; 15 मिनट में 10 गलत कोड के बाद 429 |
| POST | `/disable` | JWT | — | बॉडी: `{ code }` (ऑथेंटिकेटर या backup code)। इसे बंद करता है और `{ enabled: false }` लौटाता है। 400 `Invalid code`; 15 मिनट में 10 गलत कोड के बाद 429, जो साइन-इन चुनौती के साथ साझा बजट है |
| POST | `/reset/:userId` | JWT | Server.Admin | उस उपयोगकर्ता का दो-चरणीय रिकॉर्ड हटाकर किसी दूसरे उपयोगकर्ता के लिए इसे बंद करता है। उस उपयोगकर्ता से किसी कोड की आवश्यकता नहीं। `{ enabled: false }` लौटाता है |

Secrets एन्क्रिप्टेड संग्रहीत होते हैं और backup codes हैश के रूप में संग्रहीत होते हैं। चालू करना, बंद करना और रीसेट करना ऑडिट लॉग में लिखे जाते हैं।

### ईमेल साइन-इन कोड

उपयोगकर्ता पासवर्ड के बजाय अपने ईमेल पते पर भेजे गए 6-अंकीय कोड से भी साइन इन कर सकते हैं। कोड 10 मिनट तक वैध रहता है और एक बार ही काम करता है। सर्वर पर आउटगोइंग ईमेल कॉन्फ़िगर होना आवश्यक है।

Base path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | साइन-इन कोड ईमेल करता है। बॉडी: `{ email }`। हमेशा `{ emailed: true }` लौटाता है, ताकि प्रतिक्रिया से यह पता न चले कि पते का खाता है या नहीं। नया कोड पहले जारी किए गए किसी भी साइन-इन या पासवर्ड रीसेट कोड की जगह ले लेता है। अमान्य पते या सर्वर पर ईमेल कॉन्फ़िगर न होने पर 400; 15 मिनट में एक पते के लिए 10 अनुरोधों के बाद 429 (यह `/forgot` के साथ साझा बजट है) |
| POST | `/loginWithCode` | Public | — | कोड से साइन इन करता है। बॉडी: `{ email, code, appName? }`। वही प्रतिक्रिया लौटाता है जो `POST /login` लौटाता है, या जब उपयोगकर्ता के लिए दो-चरणीय साइन-इन चालू हो तो `{ mfaRequired, mfaToken }` चुनौती। गलत, समाप्त या पहले से उपयोग किए गए कोड पर 400 `Invalid or expired code`। हर कोड के लिए 5 प्रयास मिलते हैं, उसके बाद वह हटा दिया जाता है; 15 मिनट में एक पते के लिए 10 विफल प्रयासों के बाद 429 (यह `/verifyCode` के साथ साझा बजट है) |

इसके अलावा, 15 मिनट में प्रति IP 50 गिने गए प्रयासों की सीमा भी लागू होती है, जो अन्य साइन-इन endpoints के साथ साझा है।

### सिंगल साइन-ऑन

Google और Microsoft साइन-इन एक ब्राउज़र रीडायरेक्ट प्रवाह के रूप में चलते हैं। कोई प्रदाता तभी दिया जाता है जब सर्वर पर उसके लिए client ID और secret कॉन्फ़िगर हों।

Base path: `/membership/users/sso`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | कॉन्फ़िगर किए गए प्रदाताओं की सूची, उदाहरण के लिए `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | साइन-इन शुरू करता है: 10 मिनट की `sso_state` cookie सेट करता है और प्रदाता के खाता चयनकर्ता पर रीडायरेक्ट (302) करता है। `returnUrl` वह जगह है जहाँ बाद में ब्राउज़र पहुँचता है। यह `b1.church` या उसके किसी सब-डोमेन का `https` URL होना चाहिए, ठीक `https://admin.freeplay.church` या `https://lessons.church` पर का URL (FreePlay Admin और Lessons.church; उनके सब-डोमेन स्वीकार नहीं होते), या कोई ऐसा origin या host जिसे सर्वर `SSO_ALLOWED_ORIGINS` में सूचीबद्ध करता है; `localhost` केवल डेवलपमेंट सर्वर पर स्वीकार होता है। अज्ञात या अकॉन्फ़िगर प्रदाता, या अस्वीकृत `returnUrl` पर 400 |
| GET | `/callback/:provider?code=&state=` | Public | — | जहाँ प्रदाता ब्राउज़र को वापस भेजता है; क्लाइंट इसे सीधे कॉल नहीं करते। हस्ताक्षरित `state` (10 मिनट तक वैध) को cookie से मिलाता है, प्रदाता का ID token सत्यापित करता है, और ऐसा ईमेल पता माँगता है जिसे प्रदाता ने सत्यापित किया हो, फिर उस ईमेल वाला उपयोगकर्ता खोजता है या नया बनाता है। परिणाम URL fragment में लेकर `returnUrl` पर रीडायरेक्ट (302) करता है: `#jwt=` (10 मिनट तक वैध उपयोगकर्ता टोकन; इसे `jwt` के रूप में `/membership/users/login` पर भेजें), `#mfaToken=` (दो-चरणीय चुनौती, यदि उपयोगकर्ता के लिए चालू है), या `#loginError=` (एक संदेश)। `state` अमान्य या समाप्त होने पर 400 |

### टोकन की सामग्री

चर्च `jwt` में एन्कोड होता है:
- `id` — उपयोगकर्ता ID (साथ में `email`, `firstName`, और `lastName`)
- `churchId` — वह चर्च जिसके लिए टोकन सीमित है
- `personId` — उस चर्च के लिए व्यक्ति रिकॉर्ड
- `permissions` — उस चर्च में उपयोगकर्ता की अनुमतियाँ, एक समतल सूची के रूप में
- `groupIds`, `leaderGroupIds`, और `membershipStatus` — व्यक्ति के समूह, वे समूह जिनका वह नेतृत्व करता है, और उसकी सदस्यता स्थिति

### चर्च चयन

उपयोगकर्ता कई चर्चों के सदस्य हो सकते हैं। लॉगिन प्रतिक्रिया में हर चर्च के लिए एक `userChurches` प्रविष्टि होती है, जिसमें उसकी अनुमतियाँ और उसका अपना `jwt` होता है। चर्च बदलने के लिए, क्लाइंट उस चर्च की प्रविष्टि का `jwt` भेजता है; वह स्वयं टोकन नहीं बनाता।

जिस उपयोगकर्ता के कई चर्च हैं, उसे तेज़ लॉगिन तब मिलता है जब क्लाइंट एक बार में एक चर्च माँगता है। `POST /membership/users/login` या `POST /membership/users/loginWithCode` की बॉडी में ये वैकल्पिक फ़ील्ड जोड़ें:

| फ़ील्ड | विवरण |
|-------|-------------|
| `churchMode` | `"selected"` केवल `churchId` के लिए अनुमतियाँ और टोकन लोड करता है |
| `churchId` | वह चर्च जिसमें साइन इन करना है। केवल सूची पाने के लिए इसे छोड़ दें, जैसे चर्च चुनने के लिए |

उपयोगकर्ता के बाकी चर्च `deferred: true` के साथ लौटते हैं, केवल चर्च का `id`, `name`, और `subDomain`, एक खाली `apis` सूची, और बिना `jwt` के। किसी प्रविष्टि का उपयोग करने से पहले हमेशा `deferred` जाँचें। जब उपयोगकर्ता उनमें से कोई चर्च चुनता है, तो `user.jwt` को `jwt` के रूप में, `churchMode: "selected"` और उस चर्च के `churchId` के साथ वापस भेजें। ऐसा चर्च माँगने से उपयोगकर्ता उस चर्च का सदस्य कभी नहीं बनता।

`churchMode` के बिना, हर चर्च पहले की तरह लोड होता है।

## उपयोगकर्ता पंजीकरण

### नया उपयोगकर्ता पंजीकृत करना

```
POST /membership/users/register
```

**Auth:** Public

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

एक यादृच्छिक अस्थायी पासवर्ड के साथ उपयोगकर्ता बनाता है और 15 मिनट तक वैध 6-अंकीय सत्यापन कोड ईमेल करता है। क्लाइंट वह कोड `POST /membership/users/verifyCode` को देकर `authGuid` प्राप्त करता है, फिर `setPasswordGuid` से पासवर्ड सेट करता है (देखें [पासवर्ड प्रबंधन](#password-management))। प्रतिक्रिया में नया उपयोगकर्ता और `mailConfigured` होता है। जब सर्वर पर ईमेल कॉन्फ़िगर नहीं होता, तब कोई कोड नहीं भेजा जाता: प्रतिक्रिया में `mailConfigured: false` होता है और एक `authGuid` होता है, जो 15 मिनट तक वैध है और सीधे उपयोग किया जा सकता है। जिस पते का पहले से खाता है, उसके लिए 400 `user already exists` लौटता है। पंजीकरण से कभी server admin पहुँच नहीं मिलती; स्व-होस्टेड सर्वर पर मालिक इसे [होस्ट से दे सकता है](../../deployment/docker.md#grant-server-admin-access)।

एक वैकल्पिक bot-trap फ़ील्ड स्वीकार होता है: `fillMs`, यानी फ़ॉर्म कितनी देर खुला रहा, मिलीसेकंड में। यदि `fillMs` 2000 से कम संख्या है, तो कोई खाता नहीं बनता, लेकिन endpoint फिर भी एक सामान्य दिखने वाला `200` लौटाता है, ताकि बॉट यह न जान सकें कि उन्हें अस्वीकार किया गया है। जो क्लाइंट इसे छोड़ते हैं, वे सामान्य रूप से पंजीकृत होते हैं। कोई honeypot फ़ील्ड नहीं है; `website` का मान अनदेखा किया जाता है।

पंजीकरण प्रति IP पते पर प्रति घंटे 20 अनुरोधों तक सीमित है। इससे अधिक अनुरोधों पर `429` लौटता है।

### नया चर्च पंजीकृत करना

```
POST /membership/churches/add
```

**Auth:** JWT

उपयोगकर्ता को पंजीकृत करने के बाद, चर्च बनाने और उपयोगकर्ता को उससे जोड़ने के लिए इस endpoint को कॉल करें।

### जाँचें कि ईमेल का कोई खाता है या नहीं

साइन-इन और पंजीकरण फ़ॉर्म यह तय करने से पहले पूछ सकते हैं कि कोई पता पहले से किसी उपयोगकर्ता का है या नहीं, ताकि यह चुना जा सके कि कौन-सा चरण दिखाना है।

Base path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | बॉडी: `{ email }`। `{ exists, peopleMatches }` लौटाता है: `exists` बताता है कि उस पते का उपयोगकर्ता खाता है या नहीं, और `peopleMatches` हमेशा खाली सरणी होती है। अमान्य पते पर 400; 10 मिनट में एक IP से 60 कॉल के बाद 429 |

## पासवर्ड प्रबंधन {#password-management}

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | पासवर्ड रीसेट ईमेल भेजें। बॉडी: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | पासवर्ड रीसेट या पंजीकरण ईमेल से 6-अंकीय कोड जाँचें (15 मिनट तक वैध)। बॉडी: `{ "email": "...", "code": "..." }`। `{ "authGuid": "..." }` लौटाता है, जो 15 मिनट तक वैध है और `setPasswordGuid` को देना है। साइन-इन कोड यहाँ स्वीकार नहीं होते। 400 `invalid code` या `code expired`; एक ही कोड पर छठे प्रयास पर 429 `too many attempts`, जिससे वह कोड हटा दिया जाता है; 15 मिनट में एक पते के लिए 10 गलत कोड के बाद 429 (यह `loginWithCode` के साथ साझा बजट है) |
| POST | `/membership/users/setPasswordGuid` | Public | auth GUID से नया पासवर्ड सेट करें। GUID `verifyCode` से आता है (रीसेट या पंजीकरण कोड के बाद), सर्वर पर ईमेल कॉन्फ़िगर न होने पर `register` के उत्तर से, या आमंत्रण ईमेल के लिंक से। बॉडी: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` कम से कम 6 अक्षरों का होना चाहिए (अन्यथा 400)। `{ "success": true, "email": "..." }` लौटाता है और GUID हटा देता है, या GUID अज्ञात या समाप्त होने पर `{ "success": false }` (फिर भी 200) |
| POST | `/membership/users/updatePassword` | JWT | वर्तमान उपयोगकर्ता का पासवर्ड बदलें। बॉडी: `{ "currentPassword": "...", "newPassword": "..." }`। दोनों आवश्यक हैं, और `newPassword` कम से कम 6 अक्षरों का होना चाहिए (अन्यथा 400)। गलत `currentPassword` पर 401 `Incorrect password` |

## अनुमति मॉडल

अनुमतियाँ मॉड्यूल के अनुसार व्यवस्थित होती हैं और भूमिकाओं के माध्यम से उपयोगकर्ताओं को सौंपी जाती हैं। हर अनुमति का एक **content type** और एक **action** होता है।

### अनुमति संदर्भ

| प्रदर्शन अनुभाग | Content Type | Action | विवरण |
|----------------|--------------|--------|-------------|
| **Attendance** | Attendance | Checkin | सेवाओं में सदस्यों को चेक इन करें |
| | Attendance | Edit | उपस्थिति रिकॉर्ड संपादित करें |
| | Services | Edit | सेवाएँ और सेवा समय प्रबंधित करें |
| | Attendance | View | उपस्थिति रिकॉर्ड देखें |
| | Attendance | View Summary | उपस्थिति सारांश और रिपोर्ट देखें |
| **Donations** | Donations | Edit | दान रिकॉर्ड बनाएँ और संपादित करें |
| | Donations | Enter | खुले बैच में दान जोड़ें या बदलें; गेटवे भुगतान केवल Edit के अंतर्गत रहते हैं |
| | Settings | Edit | giving/भुगतान सेटिंग्स संपादित करें |
| | Donations | View Summary | दान सारांश रिपोर्ट देखें |
| | Donations | View | व्यक्तिगत दान रिकॉर्ड देखें |
| **People and Groups** | Forms | Admin | फ़ॉर्म का पूर्ण प्रशासन |
| | Forms | Edit | फ़ॉर्म परिभाषाएँ संपादित करें |
| | Plans | Edit | सेवा योजनाएँ संपादित करें |
| | Group Members | Edit | समूह सदस्य जोड़ें/हटाएँ |
| | Groups | Edit | समूह बनाएँ और संपादित करें |
| | Households | Edit | परिवार (household) असाइनमेंट संपादित करें |
| | People | Edit | कोई भी व्यक्ति रिकॉर्ड संपादित करें |
| | People | Edit Self | केवल अपना व्यक्ति रिकॉर्ड संपादित करें |
| | Roles | Edit | भूमिकाएँ और उपयोगकर्ता असाइनमेंट प्रबंधित करें |
| | Group Members | View | समूह सदस्य सूचियाँ देखें |
| | People | View Names | केवल नाम देखें; व्यक्ति खोज मूल रिकॉर्ड लौटाती है |
| | People | View Members | केवल सदस्य देखें (आगंतुक नहीं) |
| | People | View | सभी लोग देखें |
| | People | View Confidential Notes | किसी व्यक्ति की गोपनीय टिप्पणियाँ देखें |
| | Roles | View | भूमिकाएँ और असाइनमेंट देखें |
| | Settings | Edit | चर्च सेटिंग्स संपादित करें |
| **Content** | Content | Edit | पृष्ठ, सेक्शन, एलिमेंट संपादित करें |
| | Settings | Edit | सामग्री सेटिंग्स संपादित करें |
| | StreamingServices | Edit | स्ट्रीमिंग सेवा कॉन्फ़िगरेशन प्रबंधित करें |
| | Chat | Host | चैट सत्रों की मेज़बानी/मॉडरेट करें |
| | Registrations | View | इवेंट पंजीकरण और उनके भुगतान देखें |
| | Registrations | Edit | इवेंट पंजीकरण प्रबंधित करें: प्रकार, चयन, कूपन, भुगतान और रिफ़ंड |
| | Calendars | Admin | कैलेंडर के टकराव और स्वीकृतियाँ हल करें; इवेंट endpoints पर Content Edit के स्थान पर स्वीकार होता है |
| **Messaging** | Texting | Send | SMS टेक्स्ट संदेश भेजें |
| | Messaging | Admin | मैसेजिंग प्रशासन: डिलीवरी लॉग, और अन्य लोगों के डिवाइस व सूचनाएँ |
| **Tasks** | Tasks | View | वर्कफ़्लो और कार्ड देखें |
| | Tasks | Edit | सभी कार्ड और कार्य संपादित करें |
| | Tasks | Admin | वर्कफ़्लो और स्वचालन प्रबंधित करें |
| **Lessons** | Schedules | Edit | पाठ अनुसूचियाँ संपादित करें (Lessons API) |
| | Content | Edit | सामग्री संपादित करें (Lessons API) |

### अनुमतियाँ कैसे जाँची जाती हैं

हर handler अपनी अनुमतियाँ स्वयं जाँचता है। `actionWrapper` handler को कॉल करने वाले को `au` के रूप में देता है, और handler को जिस अनुमति की आवश्यकता है, उसके साथ `au.checkAccess()` कॉल करता है:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // किसी विशिष्ट अनुमति की आवश्यकता
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...au.churchId के अंतर्गत campuses सहेजें
  });
}
```

कोई सामान्य CRUD परत नहीं है: हर handler अपनी आवश्यक अनुमति के लिए `checkAccess` कॉल करता है, और endpoint तालिकाओं के Permission कॉलम में वही अनुमति दिखाई जाती है (जब किसी route को विशेष अनुमति नहीं चाहिए तो `—`)। `checkAccess` तभी `true` लौटाता है जब कॉल करने वाले के टोकन में वह content type और action हो; विफल जाँच पर आमतौर पर खाली JSON body के साथ `401` लौटता है।

### Server Admin

`Server.Admin` अनुमति सभी चर्चों में पूर्ण पहुँच देती है। यह server admin भूमिका की सदस्यता से आती है। स्व-होस्टेड सर्वर पर मालिक इसे [होस्ट से दे सकता है](../../deployment/docker.md#grant-server-admin-access)।

## Server Admin उपयोगकर्ता उपकरण

किसी उपयोगकर्ता खाते की जाँच करने और उस उपयोगकर्ता के रूप में साइन इन करने के लिए सहायक endpoints। दोनों तब तक 401 लौटाते हैं जब तक कॉल करने वाले के पास `Server.Admin` न हो। उपयोगकर्ता खोज (`GET /membership/users/search`) [Membership: Users](./membership.md#users) में सूचीबद्ध है, और दो-चरणीय रीसेट [दो-चरणीय साइन-इन](#two-factor-sign-in) के अंतर्गत है।

Base path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | किसी भी उपयोगकर्ता का खाता सारांश: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`। हर चर्च `{ id, name, subDomain, viaMembership, viaRoles }` है, जहाँ दो फ़्लैग बताते हैं कि उपयोगकर्ता उसे user-church रिकॉर्ड से, भूमिका से, या दोनों से जुड़ा है। उपयोगकर्ता न होने पर 404 |
| GET | `/:id/impersonate` | JWT | Server.Admin | लक्ष्य उपयोगकर्ता के लिए `{ jwt }` लौटाता है, जो उपयोगकर्ता टोकन है। यह 2 घंटे तक वैध है और समाप्त होने के बाद रिफ़्रेश नहीं हो सकता। इसे `jwt` के रूप में `/login` पर भेजकर उस उपयोगकर्ता की लॉगिन प्रतिक्रिया मिलती है। हर कॉल एडमिन की उपयोगकर्ता ID और IP पते के साथ ऑडिट लॉग में लिखी जाती है। उपयोगकर्ता न होने पर 404 |

## OAuth 2.0

API तृतीय-पक्ष एकीकरण के लिए OAuth 2.0 सपोर्ट करता है। दो ग्रांट प्रकार उपलब्ध हैं।

### Authorization Code Flow

1. **Authorize:** `POST /membership/oauth/authorize` (JWT आवश्यक)
   - बॉडी: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - बिना secret वाले public clients के लिए `code_challenge` / `code_challenge_method` (PKCE, केवल `S256`) आवश्यक हैं
   - लौटाता है: `{ "code": "...", "state": "..." }`

2. **कोड को टोकन में बदलें:** `POST /membership/oauth/token` (Public)
   - बॉडी: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - जब authorize चरण में `code_challenge` उपयोग हुआ था, तो `code_verifier` भेजें; public clients `client_secret` छोड़ते हैं। JSON या form-encoded बॉडी स्वीकार होती हैं
   - लौटाता है: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Refresh token:** `POST /membership/oauth/token` (Public)
   - बॉडी: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Access tokens डिफ़ॉल्ट रूप से **7 दिन** बाद समाप्त हो जाते हैं (`expires_in` `604800` सेकंड है)। स्व-होस्टेड API इसे `OAUTH_ACCESS_TOKEN_SECONDS` एनवायरनमेंट वेरिएबल से बदल सकता है। Refresh tokens **90 दिन** बाद समाप्त होते हैं। refresh tokens कैसे रोटेट होते हैं, इसके लिए [Connected Apps](../connected-apps.md#refresh-token) देखें।

### Device Code Flow (RFC 8628)

बिना ब्राउज़र वाले डिवाइसों (TV ऐप, किओस्क) के लिए:

1. **डिवाइस कोड माँगें:** `POST /membership/oauth/device/authorize` (Public)
   - बॉडी: `{ "client_id": "...", "scope": "..." }`
   - लौटाता है: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` 6 अक्षरों और अंकों का होता है, इसमें हाइफ़न नहीं होता। `verification_uri` सर्वर का B1Admin पता है जिसके बाद `/device` लगा होता है, और `verification_uri_complete` वही पता है जिसमें कोड पहले से भरा होता है

2. **उपयोगकर्ता verification URI पर कोड दर्ज करता है** और स्वीकृति या अस्वीकृति देता है

3. **टोकन के लिए poll करें:** `POST /membership/oauth/token` (Public)
   - बॉडी: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - स्वीकृत होने तक `authorization_pending` लौटाता है, फिर access token लौटाता है

### प्रमाणीकरण और टोकन endpoints

ऊपर के दोनों प्रवाह जिन endpoints का उपयोग करते हैं। त्रुटियों का उत्तर स्टेटस 400 और OAuth-शैली की body के साथ दिया जाता है, जैसे `{ "error": "invalid_grant" }`।

Base path: `/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | साइन इन किए उपयोगकर्ता और उसके JWT में मौजूद चर्च के लिए authorization code जारी करता है। बॉडी: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`। `redirect_uri` क्लाइंट के लिए पंजीकृत किसी एक से बिल्कुल मेल खाना चाहिए, `response_type` `code` होना चाहिए, और बिना secret वाले क्लाइंट को `S256` `code_challenge` भेजना होगा। `{ code, state }` लौटाता है; कोड एक बार काम करता है और 10 मिनट बाद समाप्त होता है। `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request`, या `access_denied` के साथ 400 (कॉल करने वाले का उस चर्च के लिए user-church रिकॉर्ड नहीं है) |
| POST | `/token` | Public | — | ग्रांट को टोकन में बदलता है। body (JSON या form-encoded) में `client_id` और `grant_type` होता है: `authorization_code` (`code` के साथ, और कोड challenge के साथ जारी हुआ हो तो `code_verifier` भी), `refresh_token` (`refresh_token` के साथ), या `urn:ietf:params:oauth:grant-type:device_code` (`device_code` के साथ)। जिस क्लाइंट का secret है उसे device grant को छोड़कर `client_secret` भी भेजना होगा। `{ access_token, token_type, expires_in, created_at, refresh_token, scope }` लौटाता है, और device approval के समय चुना गया हो तो `plan_type_id` भी। `invalid_client`, `invalid_request`, `invalid_grant`, या `unsupported_grant_type` के साथ 400; device grant पर `authorization_pending` का अर्थ है poll करते रहें, और `expired_token` या `access_denied` प्रवाह समाप्त करते हैं |
| POST | `/device/authorize` | Public | — | डिवाइस प्रवाह शुरू करता है। बॉडी: `{ client_id, scope? }`; `scope` का डिफ़ॉल्ट `content offline_access` है। `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }` लौटाता है: 6-अक्षरों का `user_code`, 900 सेकंड का `expires_in`, और 5 सेकंड का polling `interval`। `client_id` के बिना `invalid_request` के साथ 400; अज्ञात या स्वयं-पंजीकृत क्लाइंट के लिए `invalid_client` के साथ 400 |

### OAuth क्लाइंट प्रबंधन

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | सभी OAuth क्लाइंट सूचीबद्ध करें |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | ID से क्लाइंट प्राप्त करें |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | client ID से क्लाइंट प्राप्त करें (secret छिपा हुआ) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | क्लाइंट बनाएँ या अपडेट करें |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | क्लाइंट हटाएँ |
| POST | `/membership/oauth/register` | Public | — | MCP कनेक्टर जैसे public clients के लिए Dynamic client registration (RFC 7591)। देखें [Connected Apps](../connected-apps.md#dynamic-client-registration) |

### डिवाइस स्वीकृति endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | स्वीकृति UI के लिए लंबित डिवाइस कोड की जानकारी प्राप्त करें |
| POST | `/membership/oauth/device/approve` | JWT | डिवाइस प्राधिकरण स्वीकृत करें। बॉडी: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | डिवाइस प्राधिकरण अस्वीकृत करें। बॉडी: `{ "user_code": "..." }` |

### Connected Apps

वे ऐप्स जिन्हें उपयोगकर्ता ने अधिकृत किया है, जैसा कि B1Admin में **Settings → Developer → Connected Apps** के अंतर्गत सूचीबद्ध है। अवधारणाओं के लिए देखें [Connected Apps & OAuth](../connected-apps.md#connected-apps-user-facing)।

Base path: `/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | वर्तमान चर्च में कॉल करने वाले के अपने सक्रिय कनेक्शन सूचीबद्ध करता है: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`। समाप्त टोकन छोड़ दिए जाते हैं, और वे रोटेट किए गए टोकन भी जो केवल refresh grace window के लिए रखे गए हैं |
| DELETE | `/connections/:id` | JWT | Settings.Edit | कॉल करने वाले के अपने किसी कनेक्शन को उसके टोकन ID से रद्द करता है। संग्रहीत टोकन और refresh grace window में अब भी मौजूद पूर्ववर्ती रोटेट टोकन हटा देता है, ताकि उसका refresh token अब काम न करे। अज्ञात ID पर 404; यदि टोकन वर्तमान चर्च में कॉल करने वाले का अपना नहीं है तो 403 |

## Provider Relay

TV ऐप OAuth रीडायरेक्ट प्राप्त नहीं कर सकता, इसलिए API उसकी ओर से बाहरी कंटेंट प्रदाताओं (क्लाउड ड्राइव, पाठ्यक्रम लाइब्रेरी) के साथ साइन-इन रिले करता है। डिवाइस एक relay session बनाता है, उपयोगकर्ता को प्रदाता के साइन-इन पृष्ठ पर भेजता है, जिसमें redirect URI के रूप में session का `redirectUri` और `state` के रूप में session कोड होता है, फिर तब तक poll करता है जब तक प्रदाता वापस कॉल न कर दे। इनमें से कोई भी route B1 लॉगिन नहीं लेता: session कोड, PKCE verifier, या प्रदाता का अपना टोकन ही क्रेडेंशियल है। session 15 मिनट तक चलता है।

Base path: `/membership/oauth/relay`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | relay session बनाता है। बॉडी: `{ provider, codeChallenge? }`: `provider` कंटेंट प्रदाता का id है, और `codeChallenge` PKCE S256 challenge है, जो तब चाहिए जब डिवाइस `/exchange` कॉल करेगा। `{ sessionCode, redirectUri, expiresIn, interval }` लौटाता है: 8-अक्षरों का कोड, प्रदाता को देने के लिए callback URL, 900 सेकंड, और 5 सेकंड का polling interval। `provider` गायब होने या challenge खराब होने पर `invalid_request` के साथ 400 |
| GET | `/sessions/:sessionCode` | Public | — | session को poll करता है। लंबित होने पर `{ status, expiresIn }` लौटाता है। प्रदाता के वापस कॉल करने के बाद यह `{ status: "completed", authCode }` एक बार लौटाता है और session हटा देता है; फिर डिवाइस कोड को प्रदाता के साथ स्वयं एक्सचेंज करता है। कोड अज्ञात या समाप्त होने पर 404 |
| GET | `/callback?code=&state=` | Public | — | वह redirect लक्ष्य जिस पर प्रदाता उपयोगकर्ता के ब्राउज़र को भेजता है, जिसमें `state` session कोड पर सेट होता है। लंबित session पर authorization code सहेजता है और एक HTML पुष्टि पृष्ठ दिखाता है। प्रदाता की `error`, कोई गायब पैरामीटर, या समाप्त या पहले से पूर्ण session होने पर इसके बजाय HTML त्रुटि पृष्ठ दिखता है |
| POST | `/sessions/:sessionCode/exchange` | Public | — | एक ही कॉल में poll और exchange, उन प्रदाताओं के लिए जिनका client secret सर्वर के पास है (`onedrive`, `googledrive`)। बॉडी: `{ codeVerifier }`, जो उस `codeChallenge` से मेल खाना चाहिए जिसके साथ session बनाया गया था। लंबित होने पर `{ status, expiresIn }` लौटाता है। प्रदाता के वापस कॉल करने के बाद यह session हटाता है, प्रदाता के साथ कोड एक्सचेंज करता है, और `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }` लौटाता है। अज्ञात या समाप्त session पर 404; `unsupported_provider`, `invalid_request` (गलत verifier, या challenge के बिना बनाया गया session), या `invalid_grant` (verifier मेल नहीं खाता, या प्रदाता ने कोड अस्वीकार किया) के साथ 400; प्रदाता का secret कॉन्फ़िगर न होने पर 500 |
| POST | `/refresh` | Public | — | `onedrive` या `googledrive` के लिए प्रदाता टोकन रिफ़्रेश करता है। बॉडी: `{ provider, refreshToken }`। `{ access_token, refresh_token, token_type, expires_in, scope, created_at }` लौटाता है; जब प्रदाता नया refresh token जारी नहीं करता, तो भेजा गया ही लौटाया जाता है। `unsupported_provider`, `invalid_request`, या `invalid_grant` के साथ 400; प्रदाता का secret कॉन्फ़िगर न होने पर 500 |
| POST | `/gocurriculum/catalog` | Public | — | Go Curriculum समूह की निजी catalog लोड करता है। बॉडी: `{ groupId, accessToken }`, जहाँ `accessToken` उपयोगकर्ता का Go Curriculum टोकन है; कुछ भी लौटाने से पहले इसे प्रदाता के साथ सत्यापित किया जाता है। यदि दोनों में से कोई फ़ील्ड गायब हो तो `invalid_request` के साथ 400; अमान्य लॉगिन या अज्ञात समूह के लिए `not_found` के साथ 404; एक घंटे में एक IP से 300 कॉल के बाद `too_many_requests` के साथ 429 |

## API कुंजियाँ

किसी चर्च की API कुंजियाँ (`cak_` bearer tokens) प्रबंधित करने के लिए endpoints। कुंजी का प्रारूप, scope सूची और कुंजी का उपयोग कैसे करें, इसके लिए [API Keys](../api-keys.md) देखें।

Base path: `/membership/apiKeys`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | चर्च की कुंजियाँ सबसे नई पहले सूचीबद्ध करता है। चेक-इन स्टेशन की कुंजियाँ शामिल नहीं होतीं। संग्रहीत hash कभी वापस नहीं आता; हर प्रविष्टि में `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt`, और `createdAt` होते हैं, साथ ही कुंजी से जुड़े `churchId`, `personId`, और `userId` |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: हर scope नाम जो किसी कुंजी को दिया जा सकता है |
| POST | `/` | JWT | Settings.Edit | कॉल करने वाले के उपयोगकर्ता, व्यक्ति और चर्च से जुड़ी कुंजी बनाता है। बॉडी: `{ name, scopes, expiresAt? }` (एक ऑब्जेक्ट, सरणी नहीं)। `scopes` एक सरणी या स्पेस/कॉमा से अलग स्ट्रिंग है; इसे खाली छोड़ने पर कुंजी को कॉल करने वाले की पूरी अनुमतियाँ मिलती हैं। उत्तर में कुंजी रिकॉर्ड के साथ `key` होता है, यानी कच्चा `cak_<prefix>.<secret>` मान, जो केवल एक बार लौटाया जाता है। अज्ञात scope नाम पर 400; जब अनुरोध करने वाला क्रेडेंशियल स्वयं सीमित हो और नई कुंजी उसकी तुलना में अधिक पहुँच देती हो, तो 403 |
| GET | `/stations` | JWT | Settings.Edit | चर्च के चेक-इन स्टेशन: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | चेक-इन स्टेशन दर्ज करें, या उसका `id` भेजकर उसका नाम या मोड बदलें। बॉडी: `{ id?, name, mode }`। नए स्टेशन के उत्तर में `key` (`b1s_<prefix>.<secret>`) शामिल होती है, जो केवल एक बार लौटाई जाती है। नाम गायब होने या बहुत लंबा होने (60 अक्षर) पर 400, या अज्ञात मोड पर 400; जब कॉलर का क्रेडेंशियल scopes से सीमित हो तो 403 |
| GET | `/station` | Station key | — | वह स्टेशन जिसकी यह कुंजी है: `{ id, name, mode, churchId }`। किसी अन्य क्रेडेंशियल पर 403 |
| DELETE | `/:id` | JWT | Settings.Edit | चर्च की एक कुंजी हटाता है। ID किसी कुंजी से मेल खाए या न खाए, `{}` लौटाता है |

### वे रूट्स जिन्हें वास्तविक साइन-इन चाहिए {#session-only-routes}

कुछ अकाउंट रूट्स केवल सामान्य B1 साइन-इन के टोकन को स्वीकार करते हैं। API कुंजी या OAuth एक्सेस टोकन को स्कोप चाहे जो भी हो, `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }` के साथ `403` मिलता है। ये रूट्स हैं: अपना प्रदर्शित नाम, ईमेल या पासवर्ड बदलना; अकाउंट हटाना या उसका रूप धारण करना; दो-चरणीय सत्यापन सेट करना, बंद करना या रीसेट करना; चर्च चुनना या उसका रूप धारण करना; और OAuth ऐप या डिवाइस को स्वीकृति देना। OAuth टोकन को साइन-इन टोकन में भी नहीं बदला जा सकता।

## सार्वजनिक बनाम प्रमाणित endpoints

API के wrapper फ़ंक्शन तय करते हैं कि प्रमाणीकरण आवश्यक है या नहीं:

- **`actionWrapper`** (और उसका वैरिएंट `actionWrapperAuth`) — उन routes के लिए जो JWT अपेक्षित करते हैं। प्रमाणित उपयोगकर्ता ऑब्जेक्ट (`au`) `churchId`, `id`, और अनुमति जाँचों के साथ उपलब्ध होता है।
- **`actionWrapperAnon`** — किसी प्रमाणीकरण की आवश्यकता नहीं। लॉगिन, पंजीकरण, सार्वजनिक सामग्री खोज और webhook receivers के लिए उपयोग होता है।

इस दस्तावेज़ीकरण की endpoint तालिकाओं में, इन्हें Auth कॉलम में क्रमशः **JWT** और **Public** द्वारा दर्शाया गया है।

## संबंधित पृष्ठ

- [API Keys](../api-keys.md) — कुंजी का प्रारूप, scopes, और कुंजी का उपयोग
- [Connected Apps & OAuth](../connected-apps.md) — OAuth क्लाइंट, ग्रांट प्रवाह, refresh tokens, और पहुँच रद्द करना
- [MCP Server](../mcp.md) — MCP क्लाइंट्स के लिए OAuth discovery और साइन-इन
- [Module Structure](../module-structure.md) — कंट्रोलर, रिपॉज़िटरी और मॉडल कैसे व्यवस्थित हैं
- [Local Setup](../local-setup.md) — विकास के लिए API को स्थानीय रूप से चलाना
