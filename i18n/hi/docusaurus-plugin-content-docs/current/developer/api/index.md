---
title: "API"
description: "ChurchApps API के मॉड्यूलर मोनोलिथ डिज़ाइन, उसके छह डेटा मॉड्यूल, टेक स्टैक, पोर्ट और Lambda फ़ंक्शन की व्याख्या, साथ में डेवलपरों के लिए सेटअप, डेटाबेस, auth और endpoint दस्तावेज़ों के लिंक।"
---

# API

<div class="article-intro">

ChurchApps API एक **modular monolith** है -- एक ही कोडबेस जो छह डेटा मॉड्यूल की सेवा करता है, और हर मॉड्यूल की अपनी तालिकाएँ हैं। यह आर्किटेक्चर माइक्रोसर्विसेज़ के संगठनात्मक लाभ (स्पष्ट सीमाएँ, डेटा का अलग स्वामित्व) देता है, और एकल डिप्लॉयमेंट की परिचालन सरलता के साथ आता है।

</div>

## मॉड्यूल

| मॉड्यूल | उद्देश्य |
|--------|---------|
| **Membership** | लोग, समूह, परिवार, अनुमतियाँ |
| **Attendance** | सेवाएँ, सत्र, चेक-इन रिकॉर्ड |
| **Content** | पेज, सेक्शन, एलिमेंट, स्ट्रीमिंग |
| **Giving** | दान, फ़ंड, भुगतान प्रोसेसिंग |
| **Messaging** | वार्तालाप, सूचनाएँ, ईमेल |
| **Doing** | कार्य, योजनाएँ, असाइनमेंट |

## टेक स्टैक

- **Runtime:** TypeScript (ES modules) के साथ Node.js 24.x
- **Framework:** Express
- **Dependency Injection:** Inversify (डेकोरेटर-आधारित रूटिंग)
- **Database:** SQLite -- हर चर्च के लिए एक फ़ाइल, साथ ही एक साझा डायरेक्टरी डेटाबेस (देखें [Database](./database.md))
- **Auth:** `CustomAuthProvider` के माध्यम से JWT-आधारित प्रमाणीकरण
- **Deployment:** CloudFormation टेम्पलेट (`deploy/template.json`) के माध्यम से AWS Lambda

## पोर्ट

| प्रोटोकॉल | पोर्ट | विवरण |
|----------|------|-------------|
| HTTP | `8084` | मुख्य REST API |
| WebSocket | `8084` | रियल-टाइम सॉकेट कनेक्शन, HTTP के समान पोर्ट पर |

## Lambda फ़ंक्शन

जब AWS पर deploy होता है, तो API नौ Lambda फ़ंक्शन के रूप में चलता है:

- **`web`** -- सभी HTTP अनुरोध संभालता है
- **`mcpAuthorizer`** -- `/mcp` अनुरोधों पर टोकन जाँचता है
- **`socket`** -- WebSocket कनेक्शन प्रबंधित करता है
- **`timer15Min`** -- ईमेल सूचनाओं के लिए हर 30 मिनट में चलता है (नाम ऐतिहासिक है)
- **`timerMidnight`** -- डाइजेस्ट ईमेल और रखरखाव कार्यों के लिए रोज़ चलता है
- **`timerScheduledTasks`** -- देय स्वचालन और अतिदेय वर्कफ़्लो प्रसंस्करण के लिए रोज़ चलता है
- **`timerWebhooks`** -- कतारबद्ध आउटबाउंड webhooks पहुँचाने के लिए हर मिनट चलता है
- **`migrate`** -- पुष्टि करता है कि SQLite डायरेक्टरी कॉन्फ़िगर है
- **`sesFeedback`** -- ईमेल बाउंस और शिकायत सूचनाएँ संभालता है

## साझा लाइब्रेरी

API दो साझा ChurchApps पैकेज पर निर्भर है:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- मूल उपयोगिताएँ (DateHelper, ApiHelper, आदि)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Express सर्वर उपयोगिताएँ, जिनमें auth, डेटाबेस सहायक, और AWS एकीकरण शामिल हैं

:::info
API ES modules का उपयोग करता है (`package.json` में `"type": "module"`)। सुनिश्चित करें कि आपके imports ES module सिंटैक्स का उपयोग करें।
:::

## इस खंड में

- **[Local Setup](./local-setup.md)** -- API को स्थानीय रूप से क्लोन, कॉन्फ़िगर और चलाएँ
- **[Database](./database.md)** -- साझा डायरेक्टरी, हर चर्च की एक फ़ाइल, स्कीमा में बदलाव, और डेटा एक्सेस पैटर्न
- **[Module Structure](./module-structure.md)** -- Controllers, repositories, models, और प्रमाणीकरण
- **[API Keys](./api-keys.md)** -- स्क्रिप्ट और कनेक्टरों के लिए व्यक्तिगत एक्सेस टोकन
- **[Connected Apps (OAuth)](./connected-apps.md)** -- तृतीय-पक्ष ऐप्स के लिए मल्टी-टेनेंट OAuth फ़्लो
- **[Webhooks](./webhooks.md)** -- बाहरी सिस्टमों को इवेंट सूचनाएँ भेजें
- **[MCP Server](./mcp.md)** -- Model Context Protocol endpoint जो API को AI सहायकों के लिए उपलब्ध कराता है
- **[Custom Person Fields](./custom-fields.md)** -- फ़ील्ड परिभाषाएँ, हर व्यक्ति के मान, और लोगों व सूचियों को उनसे फ़िल्टर करना
- **[Endpoint Reference](./endpoints/index.md)** -- सभी मॉड्यूलों के लिए पूर्ण REST API दस्तावेज़
