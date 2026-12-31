---
title: "मैसेजिंग एंडपॉइंट"
description: "ChurchApps मैसेजिंग API एंडपॉइंट का संदर्भ: बातचीत, नोट तक पहुँच के नियम, सूचनाएँ, रिमाइंडर, वेब पुश, टेक्स्टिंग, ईमेल टेम्पलेट और डिवाइस।"
---

# मैसेजिंग एंडपॉइंट

<div class="article-intro">

मैसेजिंग मॉड्यूल रीयल-टाइम बातचीत, चैट संदेश, पुश सूचनाएँ (मोबाइल और ब्राउज़र वेब पुश), निर्धारित रिमाइंडर, SMS/ईमेल डिलीवरी, WebSocket कनेक्शन, निजी संदेश, डिवाइस पंजीकरण और टेक्स्टिंग प्रदाताओं का प्रबंधन करता है। यह सभी ChurchApps एप्लिकेशन में लाइव स्ट्रीमिंग चैट और अतुल्यकालिक (asynchronous) सूचनाओं, दोनों के लिए उपयोग होने वाली संचार परत प्रदान करता है।

</div>

**मूल पथ:** `/messaging`

## बातचीत {#conversations}

मूल पथ: `/messaging/conversations`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | कॉमा से अलग किए गए ID द्वारा बातचीत लोड करें, पहले और आखिरी संदेशों के साथ |
| GET | `/messages/:contentType/:contentId` | JWT | — | कंटेंट के लिए बातचीत पेजिनेटेड संदेशों के साथ लोड करें (`?page=&limit=`) |
| GET | `/posts` | JWT | — | वर्तमान उपयोगकर्ता के समूहों की post-प्रकार की बातचीत प्राप्त करें। निजी संदेश के थ्रेड कभी शामिल नहीं होते |
| GET | `/posts/group/:groupId` | JWT | — | किसी विशिष्ट समूह की post-प्रकार की बातचीत प्राप्त करें |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | B1 Admin के Notes पेज के लिए हर रिकॉर्ड के सबसे नए नोट। `section` `people`, `groups`, `events` या `workflows` होना चाहिए (अन्यथा 400); `limit` का डिफ़ॉल्ट 25 है (अधिकतम 100); `before` पिछले पेज का कर्सर है। हर नोट अपने प्रकार के नियम से गुज़रता है (People Edit / गोपनीय नोट अनुमति, समूह के लीडर, इवेंट देखने वाले, वर्कफ़्लो कार्ड देखने वाले), इसलिए कॉलर केवल वही नोट देखते हैं जिन्हें वे खोल सकते हैं। नोट का टेक्स्ट 300 अक्षरों पर काटा जाता है |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | इवेंट अनुरोध चर्चाओं के संदेश गिनती: हर उस अनुरोध के लिए एक `{ eventId, postCount }` पंक्ति जिसकी थ्रेड है। 200 तक कॉमा-अलग किए गए event id। कैलेंडर स्टाफ़ (Content Edit या Calendars Admin) को हर id मिलती है; बाकी केवल वे अनुरोध जो उन्होंने बनाए |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | कंटेंट के लिए वर्तमान बातचीत प्राप्त करें या बनाएँ (contentId को स्वतः डिक्रिप्ट करता है) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | कंटेंट प्रकार और ID के आधार पर बातचीत लोड करें |
| GET | `/:churchId/:id` | Public | — | ID से एक बातचीत लोड करें |
| POST | `/` | JWT | — | बातचीत बनाएँ या अपडेट करें (बैच)। `groupId` के साथ एक शुरू करने के लिए, कॉलर को उस समूह का सदस्य होना चाहिए या `content.edit` रखना चाहिए |
| POST | `/start` | JWT | — | प्रारंभिक टिप्पणी संदेश के साथ नई बातचीत शुरू करें। वही नियम जो `POST /` के हैं |
| POST | `/ensure` | JWT | — | चर्च के लिए सार्वजनिक लाइव स्ट्रीम चैट रूम प्राप्त करें या बनाएँ। बॉडी: `{ contentType, contentId }`, जहाँ `contentType` `streamingLive` होना चाहिए। उस `contentId` की वर्तमान बातचीत लौटाता है, और यदि कोई नहीं है तो उसे बनाता है (सार्वजनिक, गुमनाम पोस्ट की अनुमति के साथ)। बिना साइन-इन उपयोगकर्ता के, किसी अन्य `contentType` के लिए, या `contentId` न होने पर `401` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | बातचीत हटाएँ |

### निजी संदेश पहुँच नियंत्रण {#private-message-access-control}

`contentType: "privateMessage"` वाली बातचीत केवल उसमें शामिल दो लोग पढ़ सकते हैं और उनमें पोस्ट कर सकते हैं। कोई भी अनुमति पहुँच नहीं देती, `content.edit` सहित: स्टाफ़ इस पेज के किसी भी रूट से निजी संदेश या उसके थ्रेड को पढ़, संपादित या हटा नहीं सकता। ऐसी कॉल पर `401` मिलता है, और सूचियाँ लौटाने वाले रूट निजी थ्रेड छोड़ देते हैं। `GET /current/:churchId/privateMessage/:contentId` हमेशा `401` लौटाता है; इसके बजाय बातचीत के ID से थ्रेड खोलें।

### व्यक्ति नोट का एक्सेस नियंत्रण {#person-notes-access-control}

`contentType: "person"` (व्यक्ति रिकॉर्ड पर Notes टैब) या `contentType: "personConfidential"` (Confidential Notes सेक्शन) वाली बातचीत हर पढ़ने और लिखने के मार्ग पर सीमित है, जिनमें ऊपर दिए सार्वजनिक रूट भी शामिल हैं। इन कंटेंट प्रकारों के लिए वे `401` लौटाते हैं। `person` के लिए MembershipApi **People / Edit** अनुमति चाहिए; `personConfidential` के लिए **People / View Confidential Notes** चाहिए। स्कोप्ड API कुंजियों के लिए `people:write` में दोनों क्रियाएँ शामिल होती हैं (कुंजी के उपयोगकर्ता के पास भी अंतर्निहित भूमिका की अनुमति होनी चाहिए)।

### समूह और इवेंट नोट का एक्सेस नियंत्रण {#group-and-event-notes-access-control}

दो और नोट कंटेंट प्रकार उसी तरह सीमित हैं, हर पढ़ने और लिखने के मार्ग पर (ऊपर के सार्वजनिक रूट सहित), और इन पर गुमनाम पोस्टिंग कभी नहीं होती:

- **`groupNote`** (`contentId` = समूह ID) -- किसी समूह पर **Leader notes** फ़ीड। केवल उस समूह के लीडर (JWT पर `leaderGroupIds`) पढ़ या पोस्ट कर सकते हैं। `content.edit` और समूह-सदस्यता अनुमतियों सहित कोई भी स्टाफ़ अनुमति एक्सेस नहीं देती।
- **`eventNote`** (`contentId` = इवेंट ID) -- कैलेंडर इवेंट पर नोट। `content.edit` या **Calendars / Admin** वाले स्टाफ़ हमेशा पढ़ और पोस्ट कर सकते हैं। अन्यथा एक्सेस इवेंट के `notesViewRole` (पढ़ना) और `notesPostRole` (पोस्ट करना) का पालन करता है: `staff` (डिफ़ॉल्ट, जब फ़ील्ड `null` हो) किसी और को अनुमति नहीं देता, `leaders` इवेंट के समूह के लीडर को अनुमति देता है, और `members` इवेंट समूह के सदस्यों और लीडर्स को अनुमति देता है। जिस इवेंट में `groupId` नहीं है, वह केवल स्टाफ़ के लिए है।

### वर्कफ़्लो कार्ड नोट का एक्सेस नियंत्रण {#workflow-card-notes-access-control}

`contentType: "workflowCard"` वाली बातचीत (वर्कफ़्लो कार्ड पर नोट, जहाँ `contentId` कार्ड का टास्क ID है) केवल वही व्यक्ति पढ़ और लिख सकता है जो वह कार्ड खोल सकता है: DoingApi **Tasks / View** अनुमति वाला उपयोगकर्ता, या वह व्यक्ति या समूह जिसे कार्ड सौंपा गया है, जिसने उसे बनाया है, या जिससे वह संबंधित है। अन्य सभी को ऊपर के सार्वजनिक रूट सहित हर पढ़ने के मार्ग पर `401` मिलता है। कार्ड की बातचीत स्वयं कार्ड के माध्यम से `POST /doing/tasks/:id/conversation` (बॉडी `{ "conversationId": "..." }`) से जुड़ती है; पहली जुड़ी बातचीत ही मान्य रहती है। इसे कार्ड के संपादक और उसका असाइनी कॉल कर सकते हैं।

### उदाहरण: बातचीत शुरू करना {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## संदेश {#messages}

मूल पथ: `/messaging/messages`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | किसी बातचीत के सभी संदेश लोड करें |
| GET | `/catchup/:churchId/:conversationId` | Public | — | किसी बातचीत के सभी संदेश लोड करें (लाइव चैट के लिए सार्वजनिक catchup) |
| GET | `/:churchId/:id` | Public | — | ID से एक संदेश लोड करें |
| POST | `/` | JWT | — | संदेश सहेजें (बैच)। रीयल-टाइम अपडेट भेजता है और सूचनाएँ ट्रिगर करता है। नया संदेश हमेशा साइन-इन व्यक्ति के रूप में सहेजा जाता है, चाहे कोई भी `personId` भेजा गया हो। मौजूदा संदेश अपडेट करने के लिए लेखक होना या `content.edit` रखना ज़रूरी है (निजी संदेश में केवल लेखक); उसका लेखक और बातचीत बदले नहीं जा सकते। संदेश न मिलने पर `404` |
| POST | `/send` | Public | — | संदेश भेजें (बैच, सार्वजनिक)। WebSocket के ज़रिए रीयल-टाइम अपडेट भेजता है और सूचनाएँ ट्रिगर करता है |
| POST | `/setCallout` | JWT | — | (पुराना) संदेश को रीयल-टाइम में callout के रूप में प्रसारित करें। कोई सक्रिय क्लाइंट नहीं; लाइव स्ट्रीम चैट अब callouts नहीं दिखाता |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | चैट अनुलग्नक शुरू करें। बॉडी: `{ conversationId, fileName, mimeType, size }`। केवल `group`, `groupAnnouncement` और `privateMessage` बातचीत में, और केवल तब जब चर्च ने Google Drive, Dropbox या OneDrive जोड़ा हो, 10 MB तक की एक PDF, JPG या PNG। `{ upload, uploadToken, fileName }` लौटाता है; ब्राउज़र फ़ाइल को `upload` पर भेजता है। `400` के साथ `unsupported_file_type`, `file_too_large`, `storage_not_connected` या `storage_provider_error`; जो कॉलर वहाँ पोस्ट नहीं कर सकता उसके लिए `401`; एक घंटे में 60 अपलोड के बाद `429` |
| POST | `/attachments` | JWT | Can post to the conversation | अपलोड की गई फ़ाइल दर्ज करें। बॉडी: `{ conversationId, uploadToken, fileName }`। आकार और पहले बाइट्स जाँचे जाते हैं, और खराब फ़ाइल हटा दी जाती है (`400` `invalid_file`)। `{ id, fileName, fileType, size }` लौटाता है। संदेश `content` में चर्च की B1 साइट पर `/mobile/attachment/{id}` का लिंक डालें |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | अनुलग्नक खोलने के लिए `{ url, fileName, fileType }` प्राप्त करें। Dropbox और OneDrive लिंक अल्पकालिक होते हैं। जो कॉलर बातचीत नहीं पढ़ सकता, उसके लिए `401`; जब फ़ाइल हटा दी गई हो तो `404` |
| POST | `/:messageId/reactions` | JWT | Conversation participant | वर्तमान उपयोगकर्ता के लिए एक emoji reaction टॉगल करें। बॉडी: `{ emoji }`। reaction जोड़ता है, या यदि कॉलर ने उसी emoji से पहले ही react किया है तो उसे हटाता है, और बातचीत पर `reaction` इवेंट प्रसारित करता है। `{ messageId, emoji, added }` लौटाता है। समूह के सदस्यों को उनके समूह के फ़ीड में अनुमति है (उन फ़ीड सहित जिनमें वे पोस्ट नहीं कर सकते), निजी संदेश के दोनों लोगों को, होस्ट चैट में `chat.host` वाले होस्ट को, जो भी उस नोट पर पोस्ट कर सकता है या वह वर्कफ़्लो कार्ड या टास्क खोल सकता है उसे, सार्वजनिक लाइव स्ट्रीम रूम में किसी भी साइन-इन चर्च उपयोगकर्ता को, और निजी संदेशों के अलावा कहीं भी `content.edit` स्टाफ़ को; अन्यथा `401`। `emoji` के बिना `400`; संदेश या उसकी बातचीत न मिलने पर `404` |
| DELETE | `/:id` | JWT | Author or moderator | संदेश हटाएँ और हटाने को रीयल-टाइम में प्रसारित करें। संदेश न मिलने पर `404`; कॉलर न लेखक हो न मॉडरेट कर सकता हो तो `401`। देखें [संदेश मॉडरेशन](#message-moderation) |

### संदेश मॉडरेशन {#message-moderation}

संदेश हटाने की अनुमति इन्हें है:

- संदेश का लेखक;
- `content.edit` वाला स्टाफ़ (चर्च में कहीं भी, निजी संदेशों को छोड़कर);
- **समूह लीडर**, उन बातचीत के लिए जिनका `contentType` `group` या `groupAnnouncement` है और जिनका `contentId` ऐसा समूह है जिसका वे नेतृत्व करते हैं (JWT पर `leaderGroupIds`)।

इवेंट अनुरोध चर्चाएँ (`contentType` `eventRequest`, `contentId` इवेंट id) केवल कैलेंडर स्टाफ़ (Content Edit या Calendars Admin) और उस व्यक्ति द्वारा पढ़ी और लिखी जाती हैं जिसने इवेंट का अनुरोध किया था। वे इवेंट के `eventNote` स्टाफ़ नोट्स से अलग रखी जाती हैं। अनुरोधकर्ता केवल अपने संदेश हटा सकता है; कैलेंडर स्टाफ़ थ्रेड में कोई भी संदेश हटा सकता है।

व्यक्ति-नोट बातचीत (`person` / `personConfidential`) का मॉडरेशन लीडर कभी नहीं करते; उनके लिए नोट की अनुमतियाँ (`people.edit`, `people.viewConfidentialNotes`) लागू होती हैं।

लीडर केवल हटा सकते हैं, संपादित नहीं कर सकते: किसी और सदस्य का संदेश फिर से लिखना केवल लेखक और `content.edit` स्टाफ़ तक सीमित रहता है।

### उदाहरण: संदेश भेजना {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## निजी संदेश {#private-messages}

मूल पथ: `/messaging/privatemessages`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | वर्तमान उपयोगकर्ता के सभी निजी संदेश लोड करें (हर बातचीत का आखिरी संदेश शामिल, सभी को पढ़ा हुआ चिह्नित करता है) |
| GET | `/existing/:personId` | JWT | — | किसी विशिष्ट व्यक्ति के साथ मौजूदा निजी बातचीत खोजें |
| GET | `/:id` | JWT | — | ID से निजी संदेश लोड करें (यदि वर्तमान उपयोगकर्ता को संबोधित है तो सूचना हटाता है) |
| POST | `/` | JWT | — | निजी संदेश भेजें (बैच)। प्राप्तकर्ता को पुश सूचना भेजता है |
| DELETE | `/:id` | JWT | Sender or recipient | निजी संदेश रिकॉर्ड हटाएँ (वह पंक्ति जो दोनों लोगों को उनकी बातचीत से जोड़ती है)। केवल इसके दोनों प्रतिभागी इसे कॉल कर सकते हैं। `{ success: true }` लौटाता है। न मिलने पर `404`; किसी और के लिए `401` |

## सूचनाएँ {#notifications}

मूल पथ: `/messaging/notifications`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | वर्तमान उपयोगकर्ता की बिना पढ़ी सूचनाओं की गिनती प्राप्त करें |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की सभी सूचनाएँ लोड करें (सभी को पढ़ा हुआ चिह्नित करता है) |

| GET | `/:churchId/person/:personId` | JWT | — | किसी विशिष्ट व्यक्ति की सूचनाएँ लोड करें |
| GET | `/:churchId/:id` | JWT | — | ID से सूचना लोड करें |
| POST | `/` | JWT | — | सूचनाएँ बनाएँ या अपडेट करें (बैच) |
| POST | `/create` | JWT | `messaging.admin` | कई लोगों के लिए सूचनाएँ बनाएँ। बॉडी: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | किसी व्यक्ति की सभी सूचनाओं को पढ़ा हुआ चिह्नित करें |
| POST | `/sendTest` | JWT | — | परीक्षण पुश सूचना भेजें। बॉडी: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | कॉलर के चर्च में एक व्यक्ति के लिए सूचना बनाएँ। बॉडी: `{ personId, contentType, contentId, message }`। कॉलर को उस व्यक्ति के रूप में दर्ज किया जाता है जिसने इसे ट्रिगर किया। बॉडी में `churchId` या `triggeredByPersonId` नहीं पढ़े जाते |
| DELETE | `/my` | JWT | — | वर्तमान उपयोगकर्ता की सभी सूचनाएँ हटाएँ। बिना पढ़ी निजी संदेशों को ट्रैक करने वाली छिपी प्रविष्टियाँ रखी जाती हैं |
| DELETE | `/:churchId/:id` | JWT | अपनी सूचना या `messaging.admin` | सूचना हटाएँ |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | गिनें कि किसी समूह के कितने सदस्यों तक पुश पहुँचेगा |
| GET | `/churchPreview` | JWT | `content.edit` | गिनें कि ऐप वाले सभी लोगों को पुश भेजने पर कितने लोगों तक पहुँचेगा |
| POST | `/group/send` | JWT | `groupMembers.edit` | किसी समूह के सदस्यों को अभी पुश भेजें |

### उदाहरण: सूचनाएँ बनाना {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## निर्धारित सूचनाएँ {#scheduled-notifications}

मूल पथ: `/messaging/scheduledNotifications`

पुश पहले से निर्धारित किए जाते हैं। `audience` `church` (ऐप वाले सभी लोग; `content.edit` चाहिए) या `group` (`groupMembers.edit` और `groupId` चाहिए) हो सकता है। शीर्षक 80 अक्षरों और संदेश 240 अक्षरों तक सीमित है। देय पंक्ति 1-मिनट के टाइमर से भेजी जाती है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | चर्च की निर्धारित और हाल की सूचनाएँ सूचीबद्ध करें |
| POST | `/` | JWT | per audience | निर्धारित सूचना बनाएँ, या `id` सेट होने पर उसे अपडेट करें। बॉडी: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`। जो सूचना अब लंबित नहीं है उसे अपडेट करने पर 409 लौटता है |
| POST | `/:id/sendNow` | JWT | per audience | लंबित सूचना अभी भेजें। यदि वह पहले ही भेजी जा चुकी है, रद्द है, या भेजी जा रही है, तो 409 लौटता है |
| DELETE | `/:id` | JWT | per audience | लंबित सूचना रद्द करें, या भेजी गई, विफल, या रद्द की गई सूचना सूची से हटाएँ। भेजे जाने के दौरान 409 लौटता है |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | उन audiences के लिए जिन तक उपयोगकर्ता भेज सकता है, हर भेजी गई, विफल, और रद्द की गई सूचना हटाएँ। `{ deleted }` लौटाता है |

## रिमाइंडर {#reminders}

मूल पथ: `/messaging/reminders`

रिमाइंडर परिभाषाएँ रिमाइंडर इंजन को बताती हैं कि किसी इकाई से जुड़े लोगों को कब सूचित करना है। `entityType` `event`, `plan`, या `task` है; कोई अन्य मान `400` लौटाता है। कोई परिभाषा या तो एक इकाई (`/:entityType/:entityId`) की होती है, या एक स्कोप की (`/scope/:entityType/:scopeId`), जिसकी सभी इकाइयाँ उसे विरासत में लेती हैं (हर plan प्रकार के सेवा रिमाइंडर के लिए उपयोग होता है)। परिभाषा सहेजने पर उसके भविष्य के लंबित भेजे रद्द हो जाते हैं और नए तुरंत शेड्यूल हो जाते हैं। इंजन, डिलीवरी चैनलों और प्राथमिकता नियमों के लिए देखें [Notifications & Reminders Architecture](../../architecture/notifications.md)।

परिभाषा बॉडी: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`। `offsets` मिनट पहले के हैं (एक सरणी, या `1440,60` जैसी कॉमा से अलग स्ट्रिंग; डिफ़ॉल्ट `1440`), और हर भेजने का समय घटना की तारीख पर `sendLocalTime` (`HH:MM` या `HH:MM:SS`, डिफ़ॉल्ट 9:00) में से offset घटाकर होता है। `timeZone` एक IANA ज़ोन है और न होने पर चर्च का ज़ोन लिया जाता है। `channels` `push`, `email`, `in_app`, और `sms` की सरणी या कॉमा-सूची है। `enabled` डिफ़ॉल्ट रूप से `true` है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | एक इकाई के लिए सहेजी रिमाइंडर परिभाषाएँ सूचीबद्ध करें |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | किसी स्कोप के लिए सहेजी परिभाषाएँ सूचीबद्ध करें |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | सहेजने से पहले इवेंट रिमाइंडर का पूर्वावलोकन करें: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`। `scope` `registrants` या `group` है, `unlinkedAttendeeCount` उन पंजीकृत उपस्थितों की गिनती है जिनका कोई person रिकॉर्ड नहीं है (केवल registrant स्कोप), और `nextFires` अगले 14 दिनों की घटनाओं के लिए अधिकतम पाँच भेजने के समय (ISO) देता है। डिफ़ॉल्ट: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, चर्च का समय क्षेत्र। अज्ञात इवेंट `scope: "none"` के साथ शून्य गिनतियाँ लौटाता है |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | चर्च की 50 सबसे नई रिमाइंडर घटनाएँ (लंबित, भेजी गई, रद्द, या विफल), सबसे नया भेजने का समय पहले |
| GET | `/mute?entityType=` | JWT | — | वर्तमान उपयोगकर्ता के अपने प्रति-इकाई म्यूट, वैकल्पिक रूप से एक `entityType` (जैसे `group`) तक सीमित। उपयोगकर्ता किसी व्यक्ति से जुड़ा न हो तो `[]` |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | इकाई की रिमाइंडर परिभाषा बनाएँ या अपडेट करें (मौजूदा परिभाषा अधिलेखित होती है)। जो परिभाषा पहले से टेक्स्ट नहीं भेजती, उसमें `sms` चैनल जोड़ने के लिए `texting.send` भी चाहिए, अन्यथा `401`। सहेजी गई परिभाषा लौटाता है |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | स्कोप-स्तर की परिभाषा बनाएँ या अपडेट करें। स्कोप में एक रिमाइंडर और उसके साथ अधिकतम एक लीडर गैप अलर्ट (`recipientMode: "leaderGaps"`) होता है; बॉडी का `recipientMode` तय करता है कि इन दोनों में से कौन सहेजा जाए। `sms` जोड़ने का वही `texting.send` नियम लागू होता है |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | इकाई की सहेजी रिमाइंडर उसके प्राप्तकर्ताओं को तुरंत, परिभाषा के चैनलों से भेजें। परिभाषा सहेजी और सक्षम होनी चाहिए (अन्यथा `400`), और चैनलों में `sms` हो तो कॉलर को `texting.send` भी चाहिए (`401`)। निर्धारित भेजे हटते नहीं और फिर भी जाते हैं। इस तरह भेजे गए ईमेल चर्च की ईमेल भेजने की सीमा में गिने जाते हैं। `{ sent, textsSent, textsSkipped }` लौटाता है: `sent` सूचित प्राप्तकर्ताओं की संख्या है, और `textsSkipped` उन प्राप्तकर्ताओं को गिनता है जिन्हें टेक्स्ट नहीं गया, जैसे उन्होंने टेक्स्ट रिमाइंडर चालू नहीं किए, opt-out किया, मोबाइल फ़ोन नहीं है, या चर्च के पास टेक्स्टिंग प्रदाता नहीं है। स्कोप-स्तर की परिभाषाएँ इस तरह नहीं भेजी जा सकतीं |
| POST | `/mute` | JWT | — | एक इकाई के लिए वर्तमान उपयोगकर्ता का सूचना स्तर सेट करें। बॉडी: `{ entityType, entityId, level? }`, जहाँ `level` `all` (डिफ़ॉल्ट), `mentions`, या `muted` है। उसी इकाई के लिए दोबारा सहेजने पर स्तर अपडेट होता है। `entityType` या `entityId` न होने पर `400` |
| DELETE | `/:defId` | JWT | `content.edit` | परिभाषा हटाएँ और उसकी लंबित घटनाएँ रद्द करें। न मिलने पर `404` |

## सूचना प्राथमिकताएँ {#notification-preferences}

मूल पथ: `/messaging/notificationpreferences`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | सूचना श्रेणियों की सूची उनके डिफ़ॉल्ट और अनुमत चैनलों के साथ |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की सूचना प्राथमिकताएँ लोड करें (कोई न होने पर डिफ़ॉल्ट स्वतः बनाता है) |
| POST | `/` | JWT | — | वर्तमान उपयोगकर्ता की प्राथमिकताएँ सहेजें। बॉडी: `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay` में से कोई भी, साथ में वैकल्पिक `overrides: [{ categoryKey, channel, optedIn }]` (channel `push`, `email`, `in_app`, या `sms` हो सकता है; लॉक की गई श्रेणियाँ अनदेखी होती हैं)। `allowSms` सदस्य की टेक्स्ट रिमाइंडर के लिए सहमति है। पंक्तियों की पुरानी सरणी वाली बॉडी अभी भी स्वीकार की जाती है |
| GET | `/person/:personId/sms` | JWT | `texting.send` | किसी व्यक्ति की टेक्स्ट रिमाइंडर सहमति पढ़ें: `{ allowSms }` (यदि व्यक्ति की कोई सहेजी प्राथमिकताएँ नहीं हैं तो `false`) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | किसी व्यक्ति की ओर से उसकी टेक्स्ट रिमाइंडर सहमति सेट करें। बॉडी: `{ allowSms }`। केवल `allowSms` बदलता है; यदि व्यक्ति के पास प्राथमिकताओं की पंक्ति नहीं है तो एक बनती है। `{ allowSms }` लौटाता है |

## कनेक्शन {#connections}

मूल पथ: `/messaging/connections`

चैट, समूह बातचीत, निजी संदेश और लाइव स्ट्रीमिंग के लिए WebSocket/रीयल-टाइम कनेक्शन का प्रबंधन करता है। पूरे प्रोटोकॉल के लिए देखें [रीयल-टाइम आर्किटेक्चर](../../realtime.md)।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | किसी बातचीत के सभी कनेक्शन लोड करें |
| POST | `/` | Public | — | कनेक्शन पंजीकृत करें (बैच)। बातचीत पर उपस्थिति प्रसारण ट्रिगर करता है। बॉडी आइटम: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | socket ID द्वारा कनेक्शन का प्रदर्शन नाम अपडेट करें। बॉडी: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | किसी बातचीत से कनेक्शन हटाएँ। उपस्थिति प्रसारण ट्रिगर करता है |


## डिवाइस {#devices}

मूल पथ: `/messaging/devices`

पुश सूचनाओं और कंटेंट पेयरिंग (जैसे TV डिस्प्ले पर Lessons ऐप) के लिए डिवाइस पंजीकरण का प्रबंधन करता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | डिवाइस नामांकित करें या अपडेट करें (मोबाइल पुश पंजीकरण)। FCM टोकन या डिवाइस ID से मेल खाता है |
| POST | `/enrollAnon` | Public | — | गुमनाम डिवाइस नामांकित करें और 4-अक्षर का पेयरिंग कोड बनाएँ |
| POST | `/` | Public | — | डिवाइस सहेजें (बैच) |
| GET | `/pair/:pairingCode` | JWT | — | पेयरिंग कोड से डिवाइस पेयर करें। कंटेंट असाइन करने के लिए वैकल्पिक `?contentType=&contentId=` |
| GET | `/status/:deviceId` | Public | — | डिवाइस की पेयरिंग स्थिति जाँचें |
| GET | `/:churchId` | JWT | — | किसी चर्च के सभी डिवाइस लोड करें |
| GET | `/:churchId/person/:personId` | JWT | — | किसी व्यक्ति के सभी डिवाइस लोड करें |
| GET | `/:churchId/:id` | JWT | — | ID से डिवाइस लोड करें |
| DELETE | `/:churchId/:id` | JWT | — | डिवाइस हटाएँ |

### उदाहरण: डिवाइस नामांकित करना {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## डिवाइस कंटेंट {#device-contents}

मूल पथ: `/messaging/devicecontents`

पेयर किए गए डिवाइसों के लिए कंटेंट असाइनमेंट का प्रबंधन करता है (जैसे TV पर कौन-सा पाठ दिख रहा है)।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | किसी डिवाइस के कंटेंट असाइनमेंट लोड करें |
| POST | `/` | JWT | — | डिवाइस कंटेंट असाइनमेंट सहेजें (बैच) |
| DELETE | `/:id` | JWT | — | डिवाइस कंटेंट असाइनमेंट हटाएँ |

## वेब पुश {#web-push}

मूल पथ: `/messaging/webpush`

ब्राउज़र पुश सदस्यताएँ (VAPID कुंजियों के साथ W3C Web Push)। एक सदस्यता डिवाइस रिकॉर्ड के रूप में, मोबाइल पुश पंजीकरणों के साथ, सहेजी जाती है। कुंजियों, क्लाइंट सहायक और service worker हैंडलिंग के लिए देखें [Web Push Notifications](../../web-push.md)।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: सर्वर की VAPID सार्वजनिक कुंजी (कोई सेट न हो तो `""`) और क्या web push कॉन्फ़िगर है, यानी दोनों VAPID कुंजियाँ मौजूद हैं |
| POST | `/subscribe` | JWT | — | वर्तमान उपयोगकर्ता की ब्राउज़र सदस्यता सहेजें। बॉडी: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` सार्वजनिक होस्ट पर एक `https` URL होना चाहिए और `appName` डिफ़ॉल्ट रूप से `B1AppPwa` है। चर्च के उस डिवाइस को अपडेट करता है जिसके पास वह सदस्यता या endpoint पहले से है (अन्यथा एक बनाता है), उसे कॉलर से जोड़ता है, और उसी endpoint के लिए चर्च की अन्य डिवाइस पंक्तियाँ हटाता है। `{ success: true, id }` लौटाता है; अमान्य बॉडी पर `200` के साथ `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | किसी भी चर्च में हर वह डिवाइस पंक्ति हटाएँ जिसमें सदस्यता endpoint है। बॉडी: `{ endpoint }`, कम से कम 40 अक्षरों का `https` URL (अन्यथा `{ success: false }`)। साइन-इन की ज़रूरत नहीं; endpoint URL जानना ही एकमात्र जाँच है। `{ success: true }` लौटाता है |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | डिवाइस ID से सदस्यता हटाएँ। `{ success: true }` लौटाता है। डिवाइस कॉलर का न हो या मौजूद न हो तो `401` |

## टेक्स्टिंग {#texting}

मूल पथ: `/messaging/texting`

SMS और WhatsApp टेक्स्टिंग प्रदाताओं, समूह टेक्स्ट संदेश और डिलीवरी ट्रैकिंग का प्रबंधन करता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | चर्च के लिए टेक्स्टिंग प्रदाता लोड करें (क्रेडेंशियल मास्क किए जाते हैं) |
| GET | `/status` | JWT | — | `{ enabled, channel }` -- क्या चर्च के पास सक्षम टेक्स्टिंग प्रदाता है, और उसके टेक्स्ट `sms` या `whatsapp` के रूप में जाते हैं या नहीं। कोई भी साइन-इन चर्च उपयोगकर्ता; केवल तब **Text** विकल्प दिखाने के लिए जब टेक्स्ट भेजे जा सकें |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` -- चर्च का इनबाउंड (STOP) webhook URL, जिसे प्रदाता में चिपकाना होता है, और WhatsApp के साथ Meta द्वारा माँगा गया verify token |
| GET | `/inbound/:churchId/:token` | Public | — | WhatsApp के लिए Meta की webhook जाँच। जब पथ का token और `hub.verify_token` दोनों चर्च से मेल खाएँ तो `hub.challenge` सादे टेक्स्ट के रूप में लौटाता है, अन्यथा `403` |
| POST | `/inbound/:churchId/:token` | Public | — | प्रदाता इनबाउंड-संदेश webhook। `token` चर्च ID का HMAC है (मेल न खाने पर `401`)। ऐसा उत्तर जो बिल्कुल स्टॉप शब्द हो (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) तो उस मोबाइल नंबर वाले हर व्यक्ति को `smsOptedOut` चिह्नित करता है और उनका `allowSms` बंद करता है, `{ optedOut: <count> }` लौटाता है। `START` या `UNSTOP` का उत्तर उन लोगों का `smsOptedOut` साफ़ करता है और `{ optedIn: <count> }` लौटाता है; यह `allowSms` को वापस चालू नहीं करता। अन्य कोई भी उत्तर `{ optedOut: 0 }` लौटाता है। WhatsApp webhook (`object: "whatsapp_business_account"`) एक साथ कई उत्तर और डिलीवरी विफलताएँ ला सकता है, और `{ optedOut, optedIn, failed }` लौटाता है |
| GET | `/whatsapp/number` | JWT | `texting.send` | चर्च का WhatsApp नंबर, जैसा Meta रिपोर्ट करता है: `{ displayNumber, verifiedName, status }`, जहाँ `status` पंजीकृत होने पर `CONNECTED` होता है। Meta तक पहुँच न होने पर `{ error: "number_unavailable" }`। चर्च का प्रदाता WhatsApp न होने पर `400` |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | नंबर को भेजने योग्य बनाने के लिए Meta के साथ पंजीकृत करें। बॉडी: `{ pin }` (6 अंक; सहेजा नहीं जाता)। `{ success: true }` लौटाता है, या Meta के संदेश के साथ `400`। स्वतः दोबारा प्रयास न करें: Meta 72 घंटों में 10 प्रयासों की अनुमति देता है |
| GET | `/whatsapp/templates` | JWT | `texting.send` | चर्च के WhatsApp टेम्पलेट: `{ templates, starters, languages }`। `starters` वे सामान्य टेम्पलेट हैं जिन्हें B1 जमा कर सकता है। Meta तक पहुँच न होने पर `templates` खाली होता है और `error` `templates_unavailable` होता है। चर्च का प्रदाता WhatsApp न होने पर `400` |
| POST | `/whatsapp/templates` | JWT | `texting.send` | एक सामान्य टेम्पलेट समीक्षा के लिए Meta को भेजें और ऐप को खाते के webhooks की सदस्यता दें। बॉडी: `{ starter, language }`, जहाँ `starter` `notice` या `announcement` है और `language` `en`, `fr`, `pt_PT`, या `sw` है। `{ status }` लौटाता है, और टेम्पलेट स्वीकार हो गया पर सदस्यता विफल हुई हो तो `webhookError`। टेम्पलेट अस्वीकार होने पर Meta के संदेश के साथ `400` |
| GET | `/credits` | JWT | — | चर्च के लिए टेक्स्टिंग क्रेडिट की स्थिति। कोई सक्षम टेक्स्टिंग प्रदाता न होने पर: `{ configured: false, supported: false }`। MinistryStuff के अलावा कोई प्रदाता: `{ configured: true, supported: false }`। MinistryStuff: `{ configured: true, supported: true }` और उस सेवा द्वारा दी गई क्रेडिट फ़ील्ड, या बैलेंस न मिलने पर `hasCredits: false, error: "unavailable"`। केवल-पढ़ने योग्य; कोई क्रेडिट खर्च नहीं होता |
| GET | `/preview/:groupId` | JWT | `texting.send` | समूह टेक्स्ट के प्राप्तकर्ताओं का पूर्वावलोकन करें (योग्य, opt-out, बिना फ़ोन की गिनती) |
| POST | `/preview` | JWT | `texting.send` | विशिष्ट लोगों के लिए टेक्स्ट का पूर्वावलोकन करें। बॉडी: `{ personIds }`। केवल गिनतियाँ लौटाता है: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`। जो लोग एक ही मोबाइल नंबर साझा करते हैं, वे `eligibleCount` में एक बार गिने जाते हैं। कुछ भी भेजा नहीं जाता |
| GET | `/sent` | JWT | `texting.send` | चर्च के सभी भेजे गए टेक्स्ट संदेश रिकॉर्ड लोड करें |
| GET | `/sent/:id/details` | JWT | `texting.send` | प्रति प्राप्तकर्ता डिलीवरी लॉग के साथ भेजा गया टेक्स्ट लोड करें |
| POST | `/providers` | JWT | `texting.send` | टेक्स्टिंग प्रदाता सहेजें (बैच)। API क्रेडेंशियल एन्क्रिप्ट करता है |
| POST | `/send` | JWT | `texting.send` | किसी समूह के योग्य सदस्यों, या विशिष्ट लोगों को SMS भेजें। बॉडी: `{ groupId, message }` या `{ personIds, message }` (दोनों भेजे जाने पर `groupId` उपयोग होता है)। मर्ज फ़ील्ड (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) हर प्राप्तकर्ता के लिए हल किए जाते हैं। भेजने में लगभग 10 सेकंड से अधिक समय लगे तो भेजना पृष्ठभूमि में जारी रहता है (देखें [लंबे समय तक चलने वाले भेजना](#sends-that-take-longer))। अधूरा बॉडी, चर्च के पास सक्षम टेक्स्टिंग प्रदाता न होना, कोई योग्य प्राप्तकर्ता न होना, या क्रेडिट की कमी से हर भेजना विफल होने पर (`{ error: "insufficient_credits" }`) `400` |
| GET | `/send/:jobId` | JWT | `texting.send` | ग्रुप टेक्स्ट की प्रगति, `/send` उत्तर के समान आकार में। अज्ञात job के लिए `404` |
| POST | `/sendPerson` | JWT | `texting.send` | एक व्यक्ति को SMS भेजें। बॉडी: `{ personId, message, personName? }`। टेक्स्ट व्यक्ति के रिकॉर्ड पर मोबाइल फ़ोन पर जाता है; बॉडी में `phoneNumber` अनदेखा होता है। मर्ज फ़ील्ड हल किए जाते हैं, और हल किया हुआ टेक्स्ट ही लॉग होता है। `{ recipientCount, successCount, failCount }` लौटाता है, और प्रदाता भेजने में विफल होने पर `error` भी (`200` के साथ)। व्यक्ति न मिलने पर `404`; `personId` या `message` न होने, व्यक्ति के पास मोबाइल फ़ोन न होने या टेक्स्ट से opt-out करने, चर्च के पास सक्षम टेक्स्टिंग प्रदाता न होने, या क्रेडिट खत्म होने पर (`{ error: "insufficient_credits" }`) `400` |
| DELETE | `/providers/:id` | JWT | `texting.send` | टेक्स्टिंग प्रदाता हटाएँ |

### उदाहरण: समूह टेक्स्ट भेजना {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### लंबे समय तक चलने वाले भेजना {#sends-that-take-longer}

यह `POST /messaging/texting/send` और `POST /messaging/emailTemplates/send` पर लागू होता है। अनुरोध लगभग 10 सेकंड तक भेजता है और फिर उत्तर देता है। यदि `finished` `false` है, तो `pendingCount` लोग अभी इंतज़ार में हैं और एक मिनट का टाइमर बाकी भेजता है; प्रगति के लिए उसी बेस पाथ के अंतर्गत `GET /send/:jobId` पोल करें। `/send` को दोबारा कॉल न करें।

हर संदेश के लिए नया `sendKey` पास करें (16 से 64 अक्षर, अंक, `-`, या `_`), ताकि दोबारा कोशिश सुरक्षित रहे। उसी key वाला दूसरा अनुरोध फिर से भेजने के बजाय पहले job की प्रगति लौटाता है।

## ईमेल टेम्पलेट {#email-templates}

मूल पथ: `/messaging/emailTemplates`

पुन: उपयोग योग्य ईमेल टेम्पलेट का प्रबंधन और समूहों को टेम्पलेट-आधारित ईमेल भेजना।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च के सभी ईमेल टेम्पलेट लोड करें |
| GET | `/:id` | JWT | — | ID से एक ईमेल टेम्पलेट लोड करें |
| GET | `/mergeFields` | JWT | — | वे merge fields सूचीबद्ध करें जिनका टेम्पलेट उपयोग कर सकता है: `[{ key, label }]`, उदाहरण के लिए `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | चर्च की समूह ईमेल स्थिति: `{ approved, paused, remaining, requested }`। B1Admin का Send Email डायलॉग और वर्कफ़्लो **Send Email** क्रिया इसका उपयोग करते हैं ताकि ईमेल न जाने पर चेतावनी दी जा सके |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | समूह ईमेल के लिए चर्च को स्वीकृति देने हेतु सहायता टीम से अनुरोध करें (प्रति चर्च प्रति सप्ताह अधिकतम एक बार) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | किसी समूह के लिए ईमेल डिलीवरी का पूर्वावलोकन करें (योग्य प्राप्तकर्ताओं की संख्या, बिना ईमेल वाले सदस्य, और `optedOutCount`, यानी वे सदस्य जिन्होंने समूह ईमेल से सदस्यता रद्द की है) |
| POST | `/preview` | JWT | `groupMembers.edit` | विशिष्ट लोगों के लिए ईमेल डिलीवरी का पूर्वावलोकन करें। बॉडी: `{ personIds }`। लौटाता है `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`। कुछ भी भेजा नहीं जाता |
| POST | `/` | JWT | `groupMembers.edit` | ईमेल टेम्पलेट बनाएँ या अपडेट करें (बैच) |
| POST | `/send` | JWT | `groupMembers.edit` | किसी समूह के सदस्यों, या विशिष्ट लोगों को टेम्पलेट-आधारित ईमेल भेजें। बॉडी: `{ subject, htmlContent, groupId }` या `{ subject, htmlContent, personIds }` (दोनों भेजे जाने पर `groupId` उपयोग होता है), साथ में वैकल्पिक `sendCopy` ताकि भेजने वाले को एक प्रति ईमेल हो; तब प्रतिक्रिया में `copySent` (true या false) शामिल होता है, जब कम से कम एक ईमेल गया हो। `subject` या `htmlContent` न होने, न `groupId` न `personIds` भेजे जाने, किसी प्राप्तकर्ता के पास ईमेल पता न होने, या जिन्होंने ईमेल पता दिया है उन सभी के समूह ईमेल से सदस्यता रद्द करने पर `400`। भेजने में लगभग 10 सेकंड से अधिक समय लगे तो भेजना पृष्ठभूमि में जारी रहता है (देखें [लंबे समय तक चलने वाले भेजना](#sends-that-take-longer))। चर्च को समूह ईमेल के लिए स्वीकृति न मिली हो तो `code: "emailNotApproved"` के साथ `403`। समूह ईमेल चर्च के लिए रुका हो तो `code: "emailPaused"` के साथ `429`, और जब भेजना चर्च की वर्तमान सीमा से अधिक हो तो `429` |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | समूह ईमेल की प्रगति, `/send` उत्तर के समान आकार में। अज्ञात job के लिए `404` |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | ईमेल टेम्पलेट हटाएँ। पथ में `churchId` खंड आवश्यक है पर उपयोग नहीं होता: टेम्पलेट कॉलर के अपने चर्च से हटाया जाता है |

### उदाहरण: समूह को ईमेल भेजना {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**समर्थित मर्ज फ़ील्ड:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## सदस्यता रद्द करें {#unsubscribe}

बेस पाथ: `/messaging/unsubscribe`

ये पेज समूह ईमेल में **Unsubscribe** लिंक के पीछे हैं। पाथ में मौजूद हस्ताक्षरित टोकन ही अधिकृति है और उसकी अवधि समाप्त नहीं होती। केवल प्राप्तकर्ता की **Group Email** प्राथमिकता बदलती है, साथ ही चर्च में उस व्यक्ति के ईमेल पते को साझा करने वाले हर किसी की।

| मेथड | पाथ | ऑथ | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | एक HTML पेज जो व्यक्ति से पुष्टि माँगता है। कुछ नहीं बदलता, क्योंकि मेल स्कैनर हर लिंक खोलते हैं। अमान्य टोकन पर `400` |
| POST | `/:churchId/:personId/:token` | Public | — | सदस्यता रद्द करें, या `?action=subscribe` के साथ फिर से सदस्यता लें। एक HTML पेज लौटाता है। मेल ऐप्स अपने एक-क्लिक Unsubscribe बटन (RFC 8058) के लिए इसे कॉल करते हैं |

## ब्लॉक किए गए IP {#blocked-ips}

मूल पथ: `/messaging/blockedips`

(पुराना) लाइव स्ट्रीमिंग चैट के लिए IP ब्लॉकिंग। B1App क्लाइंट अब `POST /` को कॉल नहीं करता -- unified-delivery माइग्रेशन में IP ब्लॉकिंग हटा दी गई थी। `/clear` रूट अभी भी `StreamingServiceController` द्वारा सर्वर-से-सर्वर कॉल होता है, जब स्ट्रीमिंग सेवाएँ सहेजी जाती हैं।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (पुराना) ब्लॉक किए गए IP सहेजें (बैच)। कोई सक्रिय क्लाइंट नहीं |
| POST | `/clear` | JWT | — | विशिष्ट सेवाओं के लिए सभी ब्लॉक किए गए IP साफ़ करें। बॉडी: `[{ serviceId, churchId }]` |

## डिलीवरी लॉग {#delivery-logs}

मूल पथ: `/messaging/deliverylogs`

भेजे गए संदेशों (SMS, पुश सूचनाएँ, ईमेल) की डिलीवरी स्थिति ट्रैक करता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | कंटेंट प्रकार और ID के आधार पर डिलीवरी लॉग लोड करें |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | किसी व्यक्ति के डिलीवरी लॉग लोड करें। वैकल्पिक `?startDate=&endDate=` फ़िल्टर |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | व्यक्ति की सबसे हाल की ईमेल घटना बाउंस थी या नहीं: `{ bounced: false }`, या `{ bounced: true, address, date }`। पूरा डिलीवरी लॉग दिखाए बिना प्रोफ़ाइल पर बाउंस चेतावनी देता है |
| GET | `/person/:personId/failures` | JWT | `people.edit` | व्यक्ति की सबसे नई 25 विफल डिलीवरी, सबसे नई पहले: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`। संदेश की सामग्री कभी वापस नहीं होती |
| GET | `/recent` | JWT | `messaging.admin` | चर्च के हालिया डिलीवरी लॉग लोड करें। वैकल्पिक `?limit=` (डिफ़ॉल्ट 100, अधिकतम 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | ID से डिलीवरी लॉग लोड करें |

## संबंधित पेज {#related-pages}

- [रीयल-टाइम आर्किटेक्चर](../../realtime.md) -- WebSocket प्रोटोकॉल, रूम सब्सक्रिप्शन और unified delivery फ़्रेमवर्क
- [वेब पुश सूचनाएँ](../../web-push.md) -- ब्राउज़र पुश नामांकन और डिलीवरी
- [Notifications & Reminders Architecture](../../architecture/notifications.md) -- रिमाइंडर इंजन, डिलीवरी चैनल और प्राथमिकता नियम
- [मेंबरशिप एंडपॉइंट](./membership.md) -- लोग, समूह, भूमिकाएँ और मूल पहचान
- [उपस्थिति एंडपॉइंट](./attendance.md) -- सेवा और विज़िट ट्रैकिंग
- [प्रमाणीकरण और अनुमतियाँ](./authentication.md) -- लॉगिन फ़्लो, JWT, OAuth, अनुमति मॉडल
- [मॉड्यूल संरचना](../module-structure.md) -- कोड संगठन के पैटर्न
