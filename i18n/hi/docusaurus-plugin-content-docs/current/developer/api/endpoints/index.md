---
title: "एंडपॉइंट संदर्भ"
description: "मॉड्यूल के अनुसार हर ChurchApps API एंडपॉइंट खोजें, प्रत्येक मार्ग की HTTP विधि, पथ, प्रमाणीकरण और अनुमति देखें, और API कॉल करने से पहले बैच-सेव व त्रुटि नियम सीखें।"
---

# एंडपॉइंट संदर्भ

<div class="article-intro">

यह खंड ChurchApps API द्वारा उपलब्ध कराए गए सभी REST एंडपॉइंट का दस्तावेज़ है। प्रत्येक मॉड्यूल पृष्ठ में हर रूट की HTTP विधि, पथ, प्रमाणीकरण आवश्यकताएँ और आवश्यक अनुमतियाँ सूचीबद्ध हैं।

</div>

## बेस URL

| वातावरण | URL |
|-------------|-----|
| लोकल डेवलपमेंट | `http://localhost:8084` |
| प्रोडक्शन | `https://api.churchapps.org` |

[Lessons API](./lessons.md) एक अलग सेवा है जिसका अपना बेस URL है (`https://api.lessons.church`); यह वही JWT स्वीकार करती है।

## अनुरोध संबंधी परंपराएँ

- **Content-Type:** सभी अनुरोध और प्रतिक्रिया बॉडी `application/json` का उपयोग करती हैं
- **मल्टी-टेनेंट:** हर प्रमाणित अनुरोध JWT टोकन से निकाले गए `churchId` तक सीमित होता है — आप URL में `churchId` पास नहीं करते
- **बैच सेव:** अधिकांश `POST` एंडपॉइंट **ऑब्जेक्ट की एक सरणी** स्वीकार करते हैं। API एक ही कॉल में नए रिकॉर्ड (बिना `id` फ़ील्ड वाले) जोड़ता है और मौजूदा रिकॉर्ड (`id` फ़ील्ड वाले) अपडेट करता है
- **ID:** इकाई की ID API द्वारा बनाई गई 11 अक्षरों की स्ट्रिंग होती है (अक्षर, अंक, `-` और `_`)। रिकॉर्ड बनाने के लिए `id` न भेजें; किसी रिकॉर्ड को अपडेट करने के लिए उसे भेजें

### उदाहरण: बैच सेव

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

पहला ऑब्जेक्ट नया बनाया जाता है; दूसरा अपडेट होता है (उसमें `id` है)।

## प्रतिक्रिया प्रारूप

सफल प्रतिक्रियाएँ JSON लौटाती हैं — या तो एक ऑब्जेक्ट या एक सरणी। त्रुटि प्रतिक्रियाएँ मानक HTTP स्टेटस कोड का उपयोग करती हैं:

| कोड | अर्थ |
|------|---------|
| `200` | सफल |
| `400` | खराब अनुरोध (सत्यापन त्रुटियाँ) |
| `401` | अनधिकृत (टोकन गायब/अमान्य या अपर्याप्त अनुमतियाँ) |
| `404` | नहीं मिला |
| `500` | सर्वर त्रुटि |

सत्यापन त्रुटियाँ इस प्रकार लौटती हैं:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## एंडपॉइंट टेबल कैसे पढ़ें

प्रत्येक मॉड्यूल पृष्ठ एंडपॉइंट को कंट्रोलर के अनुसार व्यवस्थित करता है। टेबल में ये कॉलम उपयोग होते हैं:

| कॉलम | विवरण |
|--------|-------------|
| **Method** | HTTP विधि (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Path** | कंट्रोलर के बेस पथ के सापेक्ष रूट पथ |
| **Auth** | **JWT** = `Authorization` हेडर में bearer टोकन आवश्यक है (लॉगिन JWT, OAuth एक्सेस टोकन, या [API key](../api-keys.md)), **Public** = किसी प्रमाणीकरण की आवश्यकता नहीं, **Internal** = सर्वर-से-सर्वर रूट जो उपयोगकर्ता टोकन के बजाय साझा कुंजी से सुरक्षित है |
| **Permission** | आवश्यक अनुमति (जैसे `People.Edit`)। `—` का अर्थ है कोई भी प्रमाणित उपयोगकर्ता |
| **Description** | एंडपॉइंट क्या करता है |

अधिकांश संसाधन एक ही चार-रूट संरचना का पालन करते हैं: `GET /` (सभी की सूची), `GET /:id` (ID से प्राप्त करें), `POST /` (बैच के रूप में बनाएँ या अपडेट करें), और `DELETE /:id` (हटाएँ)। हर रूट अपने कंट्रोलर में घोषित होता है, इसलिए अनुमति एक संसाधन से दूसरे में अलग हो सकती है; मॉड्यूल पृष्ठ हर रूट को उसकी लागू जाँच के साथ सूचीबद्ध करते हैं।

## रिपोर्टिंग मॉड्यूल

रिपोर्टिंग मॉड्यूल अन्य मॉड्यूल से अलग तरीके से काम करता है। डेटाबेस-आधारित संसाधनों के बजाय, यह API के साथ आने वाली JSON फ़ाइलों से रिपोर्ट परिभाषाएँ लोड करता है और उनकी पैरामीटराइज़्ड SQL क्वेरी चलाता है।

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | की-नेम द्वारा रिपोर्ट परिभाषा (प्रदर्शन नाम, पैरामीटर, क्वेरी, आउटपुट) लोड करें। `keyName` में केवल अक्षर, अंक, `_` और `-` हो सकते हैं (अन्यथा 400)। जब उस की-नेम की कोई रिपोर्ट न हो तो 404 |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | रिपोर्ट चलाएँ और `{ displayName, description, outputs, table }` लौटाएँ, जहाँ `table` परिणाम पंक्तियाँ है। कॉलर के पास रिपोर्ट की अनुमति न होने पर 401, और उस की-नेम की कोई रिपोर्ट न होने पर 404 |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | समूह उपस्थिति डाउनलोड चलाएँ। प्रतिक्रिया का आकार वही है, पर `table` में समूह के हर सदस्य या समूह में चेक-इन किए गए हर उपस्थित व्यक्ति के लिए एक पंक्ति होती है (`displayName`, `groupName`, `personId`, `groupId`), और हर तारीख वाले सत्र के लिए एक `present` / `absent` कॉलम (दोहराए गए सत्र नाम को ` #2` प्रत्यय मिलता है) |

रिपोर्ट पैरामीटर क्वेरी स्ट्रिंग मानों के रूप में पास किए जाते हैं (जैसे `?startDate=2024-01-01&endDate=2024-12-31`); जो पैरामीटर छोड़ दिया गया हो, उसे क्वेरी में खाली स्ट्रिंग के रूप में भेजा जाता है। `churchId` पैरामीटर JWT टोकन से स्वचालित रूप से जोड़ा जाता है।

### उपलब्ध रिपोर्ट

| की-नेम | रिपोर्ट | Permission | क्वेरी पैरामीटर |
|----------|--------|------------|------------------|
| `activeChurches` | Active Churches | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Anniversaries by Month | People.View | `month`, `groupId` |
| `attendanceTrend` | Attendance Trend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Birthdays by Month | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Group Attendance by Day | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Giving Dashboard, Weekly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Giving Dashboard, Monthly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Giving Dashboard, Quarterly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Donation Summary | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Group Attendance | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Group Attendance Download | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Headcount Trend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Lapsed Givers | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Scorecard | Server.Admin | — |
| `usageTrends` | Usage Trends (अब B1 Admin द्वारा उपयोग नहीं होता) | Server.Admin | — |

## प्लेटफ़ॉर्म एंडपॉइंट

ये रूट मॉड्यूल प्रीफ़िक्स से बाहर हैं। ये सेवा के बारे में जानकारी देते हैं और MCP सर्वर को सहायता देते हैं।

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | सेवा का विवरण: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | मॉड्यूल सूची: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | लाइवनेस जाँच: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | बताता है कि हर मॉड्यूल की डेटाबेस कॉन्फ़िगरेशन लोड हुई है या नहीं: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`। `status` `healthy` होता है (200 के साथ), या `degraded` (503 के साथ) जब कोई मॉड्यूल अपनी कॉन्फ़िगरेशन के बिना हो |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP सर्वर](../mcp.md) एंडपॉइंट (JSON प्रतिक्रियाएँ, कोई सत्र स्थिति नहीं)। bearer टोकन JWT या `cak_` API key हो सकता है। वैध टोकन के बिना यह 401 लौटाता है, जिसके `WWW-Authenticate` हेडर में नीचे दिए गए protected-resource मेटाडेटा का पता होता है |
| GET | `/.well-known/oauth-protected-resource` | Public | — | MCP सर्वर के लिए OAuth protected-resource मेटाडेटा: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | ऊपर वाला ही दस्तावेज़, उस path-suffixed URL पर जिसे MCP क्लाइंट पहले आज़माते हैं |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth authorization-server मेटाडेटा: issuer, authorization, token और registration एंडपॉइंट, समर्थित स्कोप, grant types और PKCE विधि। देखें [OAuth discovery](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | ChurchApps आइकन, जो एक दिन के लिए कैश होता है। MCP कनेक्टर स्क्रीन अपने टूल के साथ होस्ट का favicon दिखाती हैं |

## मॉड्यूल सूची

| मॉड्यूल | बेस पथ | विवरण |
|--------|-----------|-------------|
| [Authentication](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | लॉगिन, साइन-इन कोड, सिंगल साइन-ऑन, टू-फ़ैक्टर साइन-इन, OAuth, API keys, अनुमतियाँ |
| [Membership](./membership.md) | `/membership/*` | लोग, परिवार, समूह, सूचियाँ, कस्टम फ़ील्ड, भूमिकाएँ, फ़ॉर्म, सेटिंग्स, डोमेन, वेबहुक, ऑडिट लॉग |
| [Attendance](./attendance.md) | `/attendance/*` | सेवाएँ, सेवा के समय, सत्र, विज़िट, चेक-इन और चेक-आउट, हेडकाउंट, लेबल टेम्पलेट |
| [Content](./content.md) | `/content/*` | पृष्ठ, प्रवचन, इवेंट, पंजीकरण, कमरे और संसाधन की बुकिंग, फ़ाइलें, गैलरी, स्टोरेज, बाइबल, स्ट्रीमिंग |
| [Giving](./giving.md) | `/giving/*` | दान, फ़ंड, अभियान और प्रतिज्ञाएँ, भुगतान गेटवे, सदस्यताएँ |
| [Messaging](./messaging.md) | `/messaging/*` | वार्तालाप, सूचनाएँ, रिमाइंडर, वेब पुश, टेक्स्टिंग, ईमेल टेम्पलेट, डिवाइस |
| [Doing](./doing.md) | `/doing/*` | योजनाएँ, असाइनमेंट, कार्य, वर्कफ़्लो, साइनेज स्क्रीन |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons गीत और संपत्तियाँ, सबमिशन, रिपोर्ट, मॉडरेशन |
| [Lessons API](./lessons.md) | अलग सेवा | कार्यक्रम, अध्ययन, पाठ, venue फ़ीड, प्लेलिस्ट, कक्षाएँ, शेड्यूल |

रिपोर्टिंग और प्लेटफ़ॉर्म रूट इसी पृष्ठ पर, ऊपर सूचीबद्ध हैं।
