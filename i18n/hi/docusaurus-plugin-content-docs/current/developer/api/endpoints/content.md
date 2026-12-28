---
title: "कंटेंट एंडपॉइंट"
description: "ChurchApps Content API का endpoint संदर्भ: वेबसाइट पेज, ब्लॉग पोस्ट, सरमन, इवेंट, पंजीकरण, कमरे और संसाधन की बुकिंग, फ़ाइलें, स्टोरेज, बाइबल खोज और गीत।"
---

# कंटेंट एंडपॉइंट

<div class="article-intro">

कंटेंट मॉड्यूल वेबसाइट के पेज, सेक्शन, एलिमेंट, ब्लॉक, ब्लॉग पोस्ट, रीडायरेक्ट, सरमन, प्लेलिस्ट, स्ट्रीमिंग सेवाएँ, इवेंट, RSVP, इवेंट पंजीकरण और उनके भुगतान, स्वीकृति कार्यप्रवाह वाली कमरों और संसाधनों की बुकिंग, क्यूरेटेड कैलेंडर, फ़ाइलें, अपने स्टोरेज प्रदाता, गैलरी, बाइबल अनुवाद और वचन खोज, गीत, अरेंजमेंट, ग्लोबल स्टाइल, स्टॉक फ़ोटो और सेटिंग्स को प्रबंधित करता है। यह API का सबसे बड़ा मॉड्यूल है और सभी ChurchApps एप्लिकेशन में CMS, मीडिया/स्ट्रीमिंग, कैलेंडर और इवेंट पंजीकरण, वर्शिप प्लानिंग और बाइबल सुविधाओं को सशक्त बनाता है।

</div>

**बेस पाथ:** `/content`

## पेज {#pages}

बेस पाथ: `/content/pages`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:churchId/tree?url=&id=` | Public | — | URL या ID द्वारा पूरा पेज ट्री (सेक्शन, एलिमेंट, ब्लॉक) लोड करें। URL से लाने पर आंतरिक ID हटा दी जाती हैं। URL-आधारित फ़ेच `pages.visibility` लागू करते हैं — सीमित पेज `{ restricted: true, visibility }` लौटाता है, जब तक (वैकल्पिक) JWT शर्त पूरी न करे |
| GET | `/public/:churchId` | Public | — | सार्वजनिक पेज सूचीबद्ध करें (`url`, `title`, `metaDescription`); केवल `visibility = everyone` वाले |
| GET | `/:id` | JWT | — | ID द्वारा पेज प्राप्त करें |
| GET | `/` | JWT | — | चर्च के सभी पेज सूचीबद्ध करें |
| POST | `/duplicate/:id` | JWT | Content.Edit | सभी सेक्शन और एलिमेंट के साथ पेज की प्रतिलिपि बनाएँ |
| POST | `/temp/ai` | JWT | Content.Edit | AI द्वारा बनाया गया पेज सहेजें (एक कॉल में पेज, सेक्शन और एलिमेंट) |
| POST | `/importTree` | JWT | Content.Edit | नेस्टेड ट्री से पेज बनाएँ (`title`, `url`, `sections[].elements[]…`)। हमेशा कॉलर के चर्च के अंदर डालता है; बॉडी के ID अनदेखे किए जाते हैं। पंक्तियों में उनके `column` चाइल्ड होने चाहिए। अधिकतम 30 सेक्शन / 500 एलिमेंट |
| POST | `/` | JWT | Content.Edit | पेज बनाएँ या अपडेट करें (बैच में) |
| POST | `/:id/publish` | JWT | Content.Edit | पेज प्रकाशित करें: उसके वर्तमान सेक्शन और एलिमेंट का स्नैपशॉट सहेजता है। इसके बाद सार्वजनिक ट्री अनुरोध वही स्नैपशॉट देते हैं, जबकि संपादक कार्यशील प्रति देखते रहते हैं। `{ publishedAt }` लौटाता है। पेज न होने पर `404` |
| POST | `/:id/discard` | JWT | Content.Edit | अप्रकाशित बदलाव छोड़ें: पेज के कार्यशील सेक्शन और एलिमेंट को प्रकाशित स्नैपशॉट से बदलता है। `{ success: true }` लौटाता है। पेज का कोई प्रकाशित संस्करण न होने पर `400` |
| DELETE | `/:id` | JWT | Content.Edit | पेज हटाएँ |
| DELETE | `/:id/published` | JWT | Content.Edit | पेज का प्रकाशित स्नैपशॉट हटाएँ (`publishedAt` साफ़ करता है), ताकि सार्वजनिक ट्री अनुरोध फिर से कार्यशील प्रति दें |

### उदाहरण: पेज ट्री लोड करना

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## सेक्शन {#sections}

बेस पाथ: `/content/sections`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा सेक्शन प्राप्त करें |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | सेक्शन की प्रतिलिपि बनाएँ या उसे पुन: उपयोग योग्य ब्लॉक में बदलें |
| POST | `/` | JWT | Content.Edit | सेक्शन बनाएँ या अपडेट करें (बैच में)। क्रम अपने-आप अपडेट होता है |
| POST | `/tree` | JWT | Content.Edit | एक सेक्शन उसके पूरे नेस्टेड एलिमेंट ट्री के साथ एक कॉल में बनाएँ। बॉडी: `{ section }`, जहाँ `section` में `pageId` या `blockId` और नेस्टेड `elements[]` होते हैं। हमेशा कॉलर के चर्च में नई पंक्तियाँ डालता है; बॉडी के ID अनदेखे किए जाते हैं। सहेजा गया सेक्शन लौटाता है और क्रम अपने-आप अपडेट करता है। जब `pageId` और `blockId` दोनों न हों, या `answersJSON`, `stylesJSON` या `animationsJSON` का कोई मान वैध JSON न हो, या किसी एलिमेंट के उत्तर सत्यापन में विफल हों, तो `errors[]` के साथ `400` |
| DELETE | `/:id` | JWT | Content.Edit | सेक्शन हटाएँ (क्रम अपने-आप अपडेट होता है) |

## एलिमेंट {#elements}

बेस पाथ: `/content/elements`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा एलिमेंट प्राप्त करें |
| POST | `/duplicate/:id` | JWT | Content.Edit | सभी चाइल्ड के साथ एलिमेंट की प्रतिलिपि बनाएँ |
| POST | `/` | JWT | Content.Edit | एलिमेंट बनाएँ या अपडेट करें (बैच में)। रो के कॉलम और कैरोसेल स्लाइड अपने-आप प्रबंधित होते हैं |
| DELETE | `/:id` | JWT | Content.Edit | एलिमेंट हटाएँ |

## ब्लॉक {#blocks}

बेस पाथ: `/content/blocks`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा ब्लॉक प्राप्त करें |
| GET | `/` | JWT | — | सभी ब्लॉक सूचीबद्ध करें |
| GET | `/:churchId/tree/:id` | Public | — | सेक्शन और एलिमेंट के साथ पूरा ब्लॉक ट्री लोड करें |
| GET | `/blockType/:blockType` | JWT | — | प्रकार के अनुसार ब्लॉक लोड करें (जैसे footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | किसी चर्च के लिए फ़ुटर ब्लॉक ट्री लोड करें |
| POST | `/` | JWT | Content.Edit | ब्लॉक बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Content.Edit | ब्लॉक हटाएँ |

## लिंक {#links}

बेस पाथ: `/content/links`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — (People.View for person links) | ID द्वारा लिंक प्राप्त करें। `personLink` श्रेणी का लिंक (किसी व्यक्ति के रिकॉर्ड पर लिंक) People.View के बिना `401` लौटाता है |
| GET | `/` | JWT | — (People.View for person links) | सभी लिंक सूचीबद्ध करें। वैकल्पिक `?category=` फ़िल्टर। व्यक्ति लिंक तभी शामिल होते हैं जब `?category=personLink&linkData=` (व्यक्ति id) माँगा जाए, जिसके लिए People.View चाहिए। सहेजने के बाद अपने-आप क्रमबद्ध |
| GET | `/church/:churchId/filtered?category=` | JWT | — | दृश्यता के अनुसार फ़िल्टर किए गए लिंक लोड करें (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | श्रेणी के अनुसार किसी चर्च के लिंक लोड करें (सार्वजनिक) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | लिंक बनाएँ या अपडेट करें (बैच में)। श्रेणी के अनुसार अपने-आप क्रमबद्ध। `personLink` लिंक का बैच इसके बजाय People.Edit माँगता है, और हर एक में `linkData` (व्यक्ति id) होना चाहिए। व्यक्ति लिंक एक बैच में दूसरे लिंक के साथ मिलाए नहीं जा सकते, और मौजूदा लिंक को `personLink` श्रेणी में लाया या वहाँ से हटाया नहीं जा सकता (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | लिंक हटाएँ |

## ग्लोबल स्टाइल {#global-styles}

बेस पाथ: `/content/globalStyles`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/church/:churchId` | Public | — | किसी चर्च के ग्लोबल स्टाइल लोड करें (कुछ सेट न होने पर डिफ़ॉल्ट लौटाता है) |
| GET | `/:id` | JWT | — | ग्लोबल स्टाइल रिकॉर्ड ID द्वारा प्राप्त करें |
| GET | `/` | JWT | — | प्रमाणित चर्च के ग्लोबल स्टाइल लोड करें |
| POST | `/` | JWT | Content.Edit | ग्लोबल स्टाइल बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Content.Edit | ग्लोबल स्टाइल हटाएँ |

## पेज इतिहास {#page-history}

बेस पाथ: `/content/pageHistory`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/page/:pageId` | JWT | Content.Edit | किसी पेज की इतिहास प्रविष्टियाँ सूचीबद्ध करें |
| GET | `/block/:blockId` | JWT | Content.Edit | किसी ब्लॉक की इतिहास प्रविष्टियाँ सूचीबद्ध करें |
| GET | `/:id` | JWT | Content.Edit | ID द्वारा इतिहास प्रविष्टि प्राप्त करें |
| POST | `/` | JWT | Content.Edit | पेज/ब्लॉक का स्नैपशॉट सहेजें। समय-समय पर 30 दिन से पुरानी प्रविष्टियाँ साफ़ करता है |
| POST | `/restore/:id` | JWT | Content.Edit | इतिहास स्नैपशॉट से पेज/ब्लॉक पुनर्स्थापित करें (मौजूदा सामग्री हटाकर स्नैपशॉट से दोबारा बनाता है) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | इनलाइन स्नैपशॉट ऑब्जेक्ट से पुनर्स्थापित करें। बॉडी: `{ pageId, blockId, snapshot }` |

## पोस्ट (ब्लॉग) {#posts}

बेस पाथ: `/content/posts`

ब्लॉग पोस्ट स्वतंत्र पंक्तियाँ हैं: `title`, `slug` (हर चर्च में अद्वितीय), `excerpt`, `content` (markdown बॉडी), `authorId`, `photoUrl`, `publishDate`, `category`, और `tags`। पोस्ट सहेजते समय `category` से आगे-पीछे के स्पेस हटा दिए जाते हैं। `publishDate` सेट होने और अतीत में होने पर ही पोस्ट प्रकाशित मानी जाती है। पढ़ने वाले एंडपॉइंट हर पोस्ट में `authorId` से हल किया गया `authorName` जोड़ते हैं। देखें [वेबसाइट बिल्डर आर्किटेक्चर](../../architecture/website-builder.md#blog)।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | प्रकाशित पोस्ट सूचीबद्ध करें, पेजिनेटेड (प्रति पेज अधिकतम 50)। किसी भी सूचीबद्ध श्रेणी की पोस्ट लौटाने के लिए `category` दोहराएँ (`?category=A&category=B`, अधिकतम 50); मिलान में आगे-पीछे के स्पेस अनदेखे होते हैं |
| GET | `/public/:churchId/categories` | Public | — | प्रकाशित पोस्ट में अलग-अलग श्रेणियाँ, काटी गई और वर्णानुक्रम में क्रमबद्ध |
| GET | `/public/:churchId/slug/:slug` | Public | — | slug द्वारा प्रकाशित पोस्ट प्राप्त करें |
| GET | `/rss/:churchId?siteUrl=` | Public | — | प्रकाशित पोस्ट का RSS 2.0 फ़ीड (लिंक `{siteUrl}/blog/{slug}` के रूप में बनते हैं) |
| GET | `/:id` | JWT | — | ID द्वारा पोस्ट प्राप्त करें। मसौदा या निर्धारित पोस्ट के लिए, जब तक कॉलर के पास Content.Edit न हो, `null` लौटाता है |
| GET | `/` | JWT | — | चर्च की सभी पोस्ट सूचीबद्ध करें। बिना Content.Edit वाले कॉलर को केवल वे प्रकाशित पोस्ट मिलती हैं जिन्हें वे पढ़ सकते हैं |
| POST | `/` | JWT | Content.Edit | पोस्ट बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | पोस्ट हटाएँ |

## रीडायरेक्ट {#redirects}

बेस पाथ: `/content/redirects`

हर चर्च के लिए URL रीडायरेक्ट (`fromPath` → `toPath`), प्रति चर्च अधिकतम 200। पाथ सामान्यीकृत होते हैं (छोटे अक्षर, आरंभ में स्लैश, अंत में स्लैश नहीं) और प्रति चर्च `fromPath` अद्वितीय होता है। B1App संभावित 404 पर इन्हें हल करता है और HTTP 308 जारी करता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/public/:churchId?path=` | Public | — | पाथ हल करें (`path` न होने पर सभी रीडायरेक्ट सूचीबद्ध करें) |
| GET | `/:id` | JWT | — | ID द्वारा रीडायरेक्ट प्राप्त करें |
| GET | `/` | JWT | — | चर्च के सभी रीडायरेक्ट सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | रीडायरेक्ट बनाएँ या अपडेट करें। `fromPath = toPath` अस्वीकार करता है और 200-पंक्ति सीमा लागू करता है |
| DELETE | `/:id` | JWT | Content.Edit | रीडायरेक्ट हटाएँ |

## सरमन {#sermons}

बेस पाथ: `/content/sermons`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/public/freeshowSample` | JWT | — | FreeShow प्लेलिस्ट संरचना का नमूना प्राप्त करें |
| GET | `/public/tvWrapper/:churchId` | JWT | — | सरमन, पाठ और FreeShow स्रोतों के साथ TV ऐप रैपर प्राप्त करें |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | एक सरमन को TV फ़ीड प्लेलिस्ट के रूप में प्राप्त करें |
| GET | `/public/tvFeed/:churchId` | Public | — | सभी सार्वजनिक प्लेलिस्ट/सरमन को TV फ़ीड के रूप में प्राप्त करें |
| GET | `/public/:churchId` | Public | — | किसी चर्च के सभी सार्वजनिक सरमन सूचीबद्ध करें |
| GET | `/public/download/:churchId/:sermonId` | Public | — | प्रकाशित सरमन की मीडिया फ़ाइल पर `302` रीडायरेक्ट: उसका `audioUrl`, या उसका `videoUrl` जब वह सीधे `.mp3`, `.m4a` या `.mp4` फ़ाइल की ओर इशारा करे। प्लेटफ़ॉर्म के S3 स्टोरेज पर चर्च की सरमन फ़ाइलों में अपलोड की गई फ़ाइल को अल्पकालिक साइन्ड लिंक मिलता है, जो सरमन के शीर्षक से डाउनलोड होता है। सरमन न होने, प्रकाशित न होने, या सीधा मीडिया URL न होने पर `404` |
| GET | `/rss/:churchId?siteUrl=` | Public | — | चर्च के उन प्रकाशित सरमन का पॉडकास्ट RSS 2.0 फ़ीड (`application/rss+xml`, iTunes टैग के साथ) जिनके पास सीधी मीडिया फ़ाइल है (डाउनलोड रूट वाला वही नियम)। आइटम के लिंक `{siteUrl}/sermons/{id}` के रूप में बनते हैं। शीर्षक `podcastTitle` सेटिंग से आता है (सेट न होने पर चर्च का नाम), और छवि `podcastImage` से (सेट न होने पर चर्च का लोगो) |
| GET | `/timeline?sermonIds=` | JWT | — | सरमन के लिए टाइमलाइन डेटा लोड करें |
| GET | `/lookup?videoType=&videoData=` | Public | — | YouTube या Vimeo से सरमन की मेटाडेटा खोजें |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | सरमन के सबटाइटल से AI सोशल मीडिया पोस्ट सुझाव बनाएँ |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | URL से AI पाठ रूपरेखा बनाएँ |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | YouTube चैनल से वीडियो आयात करें। YouTube के सर्च API के शीर्षक और विवरण में आने वाले HTML एंटिटी (जैसे `&amp;` और `&#39;`) डिकोड किए जाते हैं |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Vimeo चैनल से वीडियो आयात करें |
| GET | `/:id` | JWT | — | ID द्वारा सरमन प्राप्त करें |
| GET | `/` | JWT | — | सभी सरमन सूचीबद्ध करें |
| POST | `/` | JWT | StreamingServices.Edit | सरमन बनाएँ या अपडेट करें। सरणी या एकल सरमन ऑब्जेक्ट स्वीकार करता है (हमेशा सरणी लौटाता है); खाली बॉडी पर 400 लौटता है। base64 थंबनेल अपलोड समर्थित |
| DELETE | `/:id` | JWT | StreamingServices.Edit | सरमन हटाएँ |

### उदाहरण: YouTube सरमन खोजना

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## प्लेलिस्ट {#playlists}

बेस पाथ: `/content/playlists`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा प्लेलिस्ट प्राप्त करें |
| GET | `/` | JWT | — | सभी प्लेलिस्ट सूचीबद्ध करें |
| GET | `/public/:churchId` | Public | — | किसी चर्च की सभी सार्वजनिक प्लेलिस्ट सूचीबद्ध करें |
| POST | `/` | JWT | StreamingServices.Edit | प्लेलिस्ट बनाएँ या अपडेट करें (बैच में, base64 थंबनेल अपलोड समर्थित) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | प्लेलिस्ट हटाएँ |

## स्ट्रीमिंग सेवाएँ {#streaming-services}

बेस पाथ: `/content/streamingServices`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id/hostChat` | JWT | Chat.Host | किसी सेवा के लिए एन्क्रिप्टेड होस्ट चैट रूम ID प्राप्त करें |
| GET | `/` | JWT | — | सभी स्ट्रीमिंग सेवाएँ सूचीबद्ध करें। समाप्त हुई गैर-आवर्ती सेवाएँ अपने-आप हटाता है और आवर्ती सेवाओं को आगे बढ़ाता है |
| POST | `/` | JWT | StreamingServices.Edit | स्ट्रीमिंग सेवाएँ बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | स्ट्रीमिंग सेवा हटाएँ (ब्लॉक किए गए IP भी साफ़ करता है) |

## पॉडकास्ट फ़ीड {#podcast-feeds}

बेस पाथ: `/content/podcast`

वेबसाइट के पॉडकास्ट एलिमेंट के लिए किसी तृतीय-पक्ष पॉडकास्ट फ़ीड को पढ़ता है। चर्च का अपना सरमन पॉडकास्ट फ़ीड `GET /content/sermons/rss/:churchId` है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/feed?url=` | Public | — | पॉडकास्ट RSS फ़ीड लाकर JSON के रूप में लौटाता है: `{ title, description, image, link, author, episodes }`, जिसमें हर एपिसोड `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` के रूप में है (`duration` सेकंड में; पहले 200 एपिसोड)। परिणाम 15 मिनट के लिए कैश होते हैं। `url` गायब होने, `http`/`https` न होने, या किसी ब्लॉक या निजी होस्ट की ओर इशारा करने पर `400`; प्रतिक्रिया RSS फ़ीड न होने पर `422`; फ़ीड लोड न हो पाने पर `502` |

## इवेंट {#events}

बेस पाथ: `/content/events`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | किसी समूह के टाइमलाइन इवेंट लोड करें (अपवाद तिथियाँ शामिल, ताकि हटाई गई पुनरावृत्तियाँ छोड़ी जा सकें) |
| GET | `/timeline?eventIds=` | JWT | — | वर्तमान उपयोगकर्ता के समूहों के टाइमलाइन इवेंट लोड करें (अपवाद तिथियाँ शामिल) |
| GET | `/registerable` | JWT | — | चर्च के वे इवेंट सूचीबद्ध करें जिनमें `registrationEnabled` सेट है, शुरुआत के क्रम में |
| GET | `/requests/mine` | JWT | — | कॉलर द्वारा सबमिट किए गए इवेंट अनुरोध सूचीबद्ध करें (जिनका `requestedBy` कॉलर का व्यक्ति है), सबसे नई शुरुआत पहले। हर इवेंट में `bookings` ऐरे होता है, जिसमें उसकी कमरे और संसाधन की बुकिंग (`roomName` / `resourceName`, `status`) होती हैं |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | `/requests/mine` के समान, किसी दूसरे व्यक्ति के लिए |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | स्वीकृति की प्रतीक्षा वाले इवेंट अनुरोध सूचीबद्ध करें (`approvalStatus` = `pending`), शुरुआत के क्रम में |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | स्वीकृत और अस्वीकृत इवेंट अनुरोध सूचीबद्ध करें, सबसे नई शुरुआत पहले |
| GET | `/subscribe/mine` | JWT | — | कॉलर के निजी कैलेंडर फ़ीड के क्रेडेंशियल प्राप्त करें: `{ churchId, personId, token }`। तीनों को `GET /subscribe` (`?churchId=&personId=&token=`) को देने पर उस व्यक्ति का ICS फ़ीड मिलता है; गलत टोकन पर `401`। टोकन चर्च और व्यक्ति से जुड़ा हस्ताक्षर है और उसकी कोई समाप्ति तिथि नहीं है। उपयोगकर्ता का व्यक्ति रिकॉर्ड न होने पर `400` |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | इवेंट को ICS कैलेंडर फ़ीड के रूप में सब्सक्राइब करें (`text/calendar`)। `churchId` आवश्यक है (इसके बिना `400`), साथ में इनमें से एक: `groupId` (समूह के सार्वजनिक इवेंट); `roomId` (उस कमरे की स्वीकृत बुकिंग वाले इवेंट, जहाँ जो इवेंट सार्वजनिक नहीं हैं वे बिना विवरण या स्थान के "Reserved" के रूप में सूचीबद्ध होते हैं); `curatedCalendarId` (उस क्यूरेटेड कैलेंडर के सार्वजनिक इवेंट); या `personId` के साथ `/subscribe/mine` से मिला `token` (व्यक्ति के समूहों के आगामी और आवर्ती इवेंट, साथ में चर्च के क्यूरेटेड कैलेंडरों के सार्वजनिक इवेंट; टोकन गायब या गलत होने पर `401`)। कई भेजे जाने पर इसी क्रम में पहला उपयोग होता है |
| GET | `/group/:groupId` | JWT | — | किसी समूह के इवेंट प्राप्त करें (अपवाद तिथियाँ शामिल) |
| GET | `/public/tag/:churchId/:tag` | Public | — | सार्वजनिक इवेंट सूचीबद्ध करें जिनके `tags` में दिया गया टैग हो, शुरुआत के क्रम में। `confirmationMessage` छोड़ दिया जाता है |
| GET | `/public/registerable/:churchId` | Public | — | चर्च के वे इवेंट सूचीबद्ध करें जिनमें `registrationEnabled` सेट है, शुरुआत के क्रम में। `confirmationMessage` छोड़ दिया जाता है |
| GET | `/public/group/:churchId/:groupId` | Public | — | किसी समूह के सार्वजनिक इवेंट प्राप्त करें |
| GET | `/public/:churchId/:id` | Public | — | सार्वजनिक पेज के लिए एक इवेंट प्राप्त करें, `roomNames` के साथ (अस्वीकृत न होने वाली बुकिंग के कमरे)। लंबित या अस्वीकृत इवेंट और पंजीकरण न लेने वाले निजी इवेंट के लिए `null` लौटाता है |
| GET | `/public/:churchId/:id/ical` | Public | — | उस एक इवेंट को `.ics` फ़ाइल के रूप में डाउनलोड करें (`text/calendar`, अपवाद तिथियाँ लागू)। उन्हीं नियमों से इवेंट छिपा होने पर `404` |
| GET | `/holidays?start=&end=` | JWT | — | किसी तारीख सीमा के अवकाश `[{ date, name }]` के रूप में सूचीबद्ध करें (`date` `YYYY-MM-DD` है), अमेरिकी अवकाशों के एक निश्चित सेट से। `start` डिफ़ॉल्ट रूप से आज और `end` `start` से एक वर्ष बाद होता है |
| GET | `/:id` | JWT | — | ID द्वारा इवेंट प्राप्त करें |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | इवेंट बनाएँ या अपडेट करें (बैच में)। Content.Edit या Calendars.Admin के बिना, बैच में हर इवेंट में उस समूह का `groupId` होना चाहिए जिसका कॉलर लीडर है, और अपडेट होने वाला इवेंट पहले से उस समूह का होना चाहिए जिसका कॉलर लीडर है (अन्यथा `401`) |
| POST | `/conflicts` | JWT | — | सहेजने से पहले प्रस्तावित इवेंट और उसकी कमरे/संसाधन बुकिंग में टकराव जाँचें। बॉडी: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`। `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }` की ऐरे लौटाता है, जहाँ `type` `room` (पहले से बुक), `resource` (पर्याप्त मात्रा नहीं बची) या `blockout` है; खाली ऐरे का अर्थ है कोई टकराव नहीं। अस्वीकृत बुकिंग और `eventId` की अपनी बुकिंग अनदेखी होती हैं, और आवर्ती इवेंट लगभग एक वर्ष आगे तक जाँचे जाते हैं |
| POST | `/request` | JWT | — | इवेंट अनुरोध सबमिट करें। बॉडी: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`। `approvalStatus` = `pending` और `requestedBy` कॉलर पर सेट वाला निजी इवेंट बनाता है, साथ में हर कमरे और संसाधन के लिए एक बुकिंग (हर एक अधिकतम 50; अज्ञात id छोड़ दिए जाते हैं)। `groupId` तभी रहता है जब कॉलर उस समूह का सदस्य हो या उसके पास Content.Edit हो। `{ event, bookings }` लौटाता है। उपयोगकर्ता का व्यक्ति रिकॉर्ड न होने पर `401` |
| POST | `/ical` | JWT | Content.Edit | iCalendar फ़ाइल से थोक में इवेंट बनाएँ। बॉडी: `{ ics, groupId, visibility? }`, जहाँ `ics` फ़ाइल का टेक्स्ट है और `visibility` डिफ़ॉल्ट रूप से `public`। हर `VEVENT` (अधिकतम 500) के लिए समूह में एक इवेंट बनाता है, उसके शीर्षक, विवरण, स्थान, शुरुआत, समाप्ति, पूरे दिन के फ़्लैग और पुनरावृत्ति नियम के साथ; जिन समयों का उपयोगी `TZID` नहीं है वे चर्च के समय क्षेत्र में पढ़े जाते हैं। बनाए गए इवेंट लौटाता है। `ics` या `groupId` गायब होने पर `400` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | इवेंट अनुरोध स्वीकृत करें: `approvalStatus` को `approved` सेट करता है, `resolvedBy` और `resolvedDate` दर्ज करता है, इवेंट को सार्वजनिक बनाता है, और अनुरोधकर्ता को सूचित करता है। इवेंट न होने पर `404` |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | इवेंट अनुरोध अस्वीकृत करें: `approvalStatus` को `rejected` सेट करता है, इवेंट को निजी बनाता है, और अनुरोधकर्ता को सूचित करता है। बॉडी: `{ reason? }` (वैकल्पिक; पहले 500 अक्षर सूचना में जुड़ते हैं)। इवेंट न होने पर `404` |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | अनुरोध किसी दूसरे व्यक्ति को सौंपें। बॉडी: `{ personId }`। इवेंट की हर बुकिंग पर `requestedBy` सेट करता है और, जब इवेंट स्वयं एक अनुरोध हो (उसका `approvalStatus` हो), तो इवेंट पर भी। `{ event, bookings }` लौटाता है। इवेंट न होने पर `404`; `personId` गायब होने या चर्च का व्यक्ति न होने पर `400` |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | इवेंट और उसकी बुकिंग हटाएँ। इवेंट के समूह के लीडर इसे हटा सकते हैं, और अनुरोधकर्ता अपना लंबित अनुरोध वापस ले सकता है |

इवेंट रिकॉर्ड में `photoUrl` (सार्वजनिक इवेंट पेज और आगामी इवेंट टाइलों पर दिखने वाली 16:9 इवेंट फ़ोटो), `tags` (कॉमा से अलग, वेबसाइट Calendar एलिमेंट के टैग फ़िल्टर द्वारा उपयोग), और `notesViewRole` / `notesPostRole` (`null` होने पर `staff`, या `leaders`, या `members`) शामिल हैं। ये इवेंट की `eventNote` बातचीत तक पहुँच नियंत्रित करते हैं — देखें [समूह और इवेंट नोट्स पहुँच नियंत्रण](./messaging.md#group-and-event-notes-access-control)। सार्वजनिक क्यूरेटेड-इवेंट प्रतिक्रियाओं में भी हर इवेंट का `photoUrl` और `tags` होता है।

इवेंट अनुरोध (`POST /request`) वह इवेंट है जिसका `approvalStatus` = `pending` और `requestedBy` व्यक्ति है। जब तक Content.Edit या Calendars.Admin वाला कोई इवेंट को स्वीकृत या अस्वीकृत नहीं करता, वह `GET /pending` में रहता है। इवेंट को स्वीकृत या अस्वीकृत करने से उसकी कमरे और संसाधन की बुकिंग नहीं बदलती, क्योंकि उनकी अपनी `status` होती है — देखें [इवेंट बुकिंग](#event-bookings)।

## इवेंट RSVP {#event-rsvps}

बेस पाथ: `/content/events`

RSVP समूह इवेंट से जुड़े होते हैं और हर उपस्थिति के लिए अलग संग्रहीत होते हैं: हर `occurrenceStart` के लिए हर व्यक्ति की एक प्रतिक्रिया (`yes`, `no` या `maybe`)। नीचे "Group member" का अर्थ इवेंट के समूह का सदस्य है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | किसी तारीख अवधि (डिफ़ॉल्ट: अभी से 90 दिन आगे तक) में समूह के इवेंट की RSVP गिनती। हर उस उपस्थिति के लिए एक प्रविष्टि लौटाता है जिसकी प्रतिक्रियाएँ हैं: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, जहाँ `mine` कॉलर की अपनी प्रतिक्रिया या `null` है |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | एक उपस्थिति की प्रतिक्रियाएँ सूचीबद्ध करें: `[{ id, personId, response, occurrenceStart }]`। `occurrenceStart` के बिना `400`; इवेंट न होने पर `404` |
| POST | `/:eventId/rsvp` | JWT | Group member | एक उपस्थिति के लिए कॉलर की अपनी प्रतिक्रिया सेट करें। बॉडी: `{ occurrenceStart, response }`। फिर से सहेजने पर पिछली प्रतिक्रिया बदल जाती है। इवेंट पर `rsvpDisabled` सेट हो, `occurrenceStart` गायब हो, या `response` `yes`, `no` या `maybe` न हो तो `400`; इवेंट न होने पर `404` |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | एक उपस्थिति के लिए कॉलर की अपनी प्रतिक्रिया हटाएँ। `occurrenceStart` के बिना `400`; इवेंट न होने पर `404` |

## इवेंट अपवाद {#event-exceptions}

बेस पाथ: `/content/eventExceptions`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा इवेंट अपवाद प्राप्त करें |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | इवेंट अपवाद बनाएँ या अपडेट करें (बैच में)। लीडर केवल अपने समूहों के इवेंट के लिए अपवाद जोड़ सकते हैं |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | इवेंट अपवाद हटाएँ |

## इवेंट बुकिंग {#event-bookings}

बेस पाथ: `/content/eventBookings`

बुकिंग किसी इवेंट के लिए एक कमरा, या किसी संसाधन की एक मात्रा, आरक्षित करती है, और उसकी `status` `pending`, `approved` या `rejected` होती है। बुकिंग [इवेंट](#events) के अंतर्गत इवेंट अनुरोध routes को नीचे के [कमरे](#rooms), [संसाधन](#resources), [कैलेंडर ब्लॉकआउट](#calendar-blockouts) और [इवेंट टेम्पलेट](#event-templates) से जोड़ती है। नई बुकिंग तुरंत स्वीकृत होती है जब उसके कमरे या संसाधन का `approvalGroupId` न हो, या जब बुकिंग करने वाला व्यक्ति उस समूह का सदस्य हो; अन्यथा वह `pending` रहती है जब तक स्वीकृति समूह का कोई सदस्य, या Content.Edit या Calendars.Admin वाला कोई व्यक्ति, उसे स्वीकृत या अस्वीकृत न करे। एक निर्धारित कार्य नई लंबित बुकिंग की सूचना स्वीकृति समूह के सदस्यों को एक डाइजेस्ट के रूप में ईमेल करता है। ब्लॉकआउट वे समय चिह्नित करते हैं जब कोई कमरा, संसाधन या पूरी सुविधा उपलब्ध नहीं होती, और टकराव जाँच (`POST /content/events/conflicts`) उन्हें ओवरलैप होने वाली बुकिंग के साथ रिपोर्ट करती है। टेम्पलेट नए इवेंट के लिए सहेजे गए प्रीसेट हैं (शीर्षक, विवरण, अवधि, दृश्यता, कमरे और संसाधन); API उन्हें केवल संग्रहीत करता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | — | किसी इवेंट की बुकिंग सूचीबद्ध करें, हर एक के साथ `roomName` या `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | ऐसी बुकिंग सूचीबद्ध करें जो अस्वीकृत नहीं हैं, उपलब्धता कैलेंडर के लिए। हर पंक्ति में `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` और `resourceName` जुड़े होते हैं। एक-बार के इवेंट तब लौटते हैं जब वे विंडो से ओवरलैप करें (डिफ़ॉल्ट: अभी से एक वर्ष आगे तक); आवर्ती इवेंट हमेशा लौटते हैं और क्लाइंट उन्हें विस्तृत करता है। `roomId` और `resourceId` वैकल्पिक फ़िल्टर हैं |
| GET | `/pending` | JWT | — | स्वीकृति इनबॉक्स: लंबित बुकिंग, सबसे पुराना अनुरोध पहले, इवेंट, कमरे और संसाधन के विवरण तथा `conflicts` ऐरे के साथ (वही आकार जो `POST /content/events/conflicts` का है)। Content.Edit या Calendars.Admin वाले कॉलर हर लंबित बुकिंग देखते हैं; अन्य कॉलर केवल वे देखते हैं जिनके कमरे या संसाधन का स्वीकृति समूह उनका सदस्य हो |
| GET | `/resolved` | JWT | — | स्वीकृति इतिहास: स्वीकृत और अस्वीकृत बुकिंग, सबसे हाल में तय की गई पहले, `/pending` वाली बुकिंग तक ही सीमित |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | बुकिंग बनाएँ या अपडेट करें (बैच में)। हर आइटम में `eventId`, `roomId` या `resourceId` (दोनों भेजे जाने पर `400`), `quantity` (डिफ़ॉल्ट 1), और वैकल्पिक रूप से `setupMinutes` / `teardownMinutes` (हर उपस्थिति के आसपास का पैडिंग समय) या `startTime` / `endTime` (इवेंट के समय के बजाय उपयोग होने वाली पूर्ण विंडो) होते हैं। लीडर केवल उन समूहों के इवेंट के लिए बुक कर सकते हैं जिनके वे लीडर हैं। नई बुकिंग कॉलर को `requestedBy` दर्ज करती है और उसकी स्थिति ऊपर के स्वीकृति-समूह नियम से तय होती है। अपडेट केवल `quantity`, `status`, setup/teardown मिनट और `startTime` / `endTime` सहेजता है: बुकिंग का इवेंट, कमरा और संसाधन बनाए जाने के बाद तय रहते हैं, और `status` केवल Content.Edit या Calendars.Admin वाले कॉलर सेट कर सकते हैं (लीडर के लिए वह रखी जाती है, या जब quantity, setup/teardown मिनट या `startTime` / `endTime` बदलें तब फिर से तय होती है, ताकि स्वीकृत बुकिंग `pending` पर लौट सके)। मौजूद न होने वाले `id` पर `404` |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | बुकिंग स्वीकृत करें: `status` को `approved` सेट करता है, `resolvedBy` और `resolvedDate` दर्ज करता है, और अनुरोधकर्ता को सूचित करता है। वैकल्पिक बॉडी: `{ publish?, curatedCalendarId? }`। `publish: true` बुकिंग के इवेंट को भी सार्वजनिक बनाता है और उसके लिए Content.Edit या Calendars.Admin चाहिए; `curatedCalendarId` के साथ इवेंट उस क्यूरेटेड कैलेंडर में भी जुड़ता है, जिसके लिए Content.Edit चाहिए (कैलेंडर न होने पर `400`)। बुकिंग न होने पर `404` |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | बुकिंग अस्वीकृत करें: `status` को `rejected` सेट करता है, `resolvedBy` और `resolvedDate` दर्ज करता है, और अनुरोधकर्ता को सूचित करता है। बॉडी: `{ reason? }` (वैकल्पिक; पहले 500 अक्षर सूचना में जुड़ते हैं)। बुकिंग न होने पर `404` |
| DELETE | `/:id` | JWT | Content.Edit or own request | बुकिंग हटाएँ। Content.Edit के बिना कॉलर केवल वे बुकिंग हटा सकते हैं जिनके अनुरोधकर्ता वे हों। बुकिंग न होने पर `404` |

## कमरे {#rooms}

बेस पाथ: `/content/rooms`

कमरे जिन्हें इवेंट बुक कर सकते हैं। फ़ील्ड: `name`, `description`, `capacity`, `categoryName`, `active`, और `approvalGroupId` (वह समूह जिसके सदस्य कमरे की बुकिंग स्वीकृत करते हैं; खाली होने पर बुकिंग को स्वीकृति की आवश्यकता नहीं होती)।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा कमरा प्राप्त करें |
| GET | `/` | JWT | — | सभी कमरे नाम के अनुसार क्रमबद्ध सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | कमरे बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | कमरा हटाएँ। जो बुकिंग और ब्लॉकआउट उसे संदर्भित करते हैं, वे जैसे हैं वैसे रहते हैं |

## संसाधन {#resources}

बेस पाथ: `/content/resources`

ऐसी वस्तुएँ जिन्हें इवेंट मात्रा के अनुसार बुक कर सकते हैं। फ़ील्ड: `name`, `description`, `quantity` (चर्च के पास कितने हैं; ओवरलैप होती बुकिंग को अधिक की आवश्यकता हो तो टकराव जाँच रिपोर्ट करती है), `categoryName`, `active`, और `approvalGroupId` (कमरों के समान अर्थ)।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा संसाधन प्राप्त करें |
| GET | `/` | JWT | — | सभी संसाधन नाम के अनुसार क्रमबद्ध सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | संसाधन बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | संसाधन हटाएँ। जो बुकिंग और ब्लॉकआउट उसे संदर्भित करते हैं, वे जैसे हैं वैसे रहते हैं |

## कैलेंडर ब्लॉकआउट {#calendar-blockouts}

बेस पाथ: `/content/calendarBlockouts`

ब्लॉकआउट एक समय सीमा (`startTime` से `endTime`, वैकल्पिक `reason` के साथ) को एक कमरे (`roomId`), एक संसाधन (`resourceId`), या, जब दोनों सेट न हों, हर कमरे और संसाधन के लिए अनुपलब्ध चिह्नित करता है। ब्लॉकआउट किसी बुकिंग को सहेजने से नहीं रोकते; टकराव जाँच उन्हें रिपोर्ट करती है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा ब्लॉकआउट प्राप्त करें |
| GET | `/` | JWT | — | सभी ब्लॉकआउट शुरुआत के समय के क्रम में सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | ब्लॉकआउट बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | ब्लॉकआउट हटाएँ |

## इवेंट टेम्पलेट {#event-templates}

बेस पाथ: `/content/eventTemplates`

इवेंट बनाने के लिए सहेजे गए प्रीसेट। फ़ील्ड: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` और `resourcesJson` (दोनों भेजे गए अनुसार स्ट्रिंग के रूप में संग्रहीत)।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा इवेंट टेम्पलेट प्राप्त करें |
| GET | `/` | JWT | — | सभी इवेंट टेम्पलेट नाम के अनुसार क्रमबद्ध सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | इवेंट टेम्पलेट बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | इवेंट टेम्पलेट हटाएँ |

## क्यूरेटेड कैलेंडर {#curated-calendars}

बेस पाथ: `/content/curatedCalendars`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा क्यूरेटेड कैलेंडर प्राप्त करें |
| GET | `/` | JWT | — | सभी क्यूरेटेड कैलेंडर सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | क्यूरेटेड कैलेंडर बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | क्यूरेटेड कैलेंडर हटाएँ |

## क्यूरेटेड इवेंट {#curated-events}

बेस पाथ: `/content/curatedEvents`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | किसी कैलेंडर के क्यूरेटेड इवेंट प्राप्त करें (जब तक `?withoutEvents` सेट न हो, इवेंट विवरण और अपवाद तिथियाँ शामिल) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | किसी कैलेंडर के सार्वजनिक क्यूरेटेड इवेंट प्राप्त करें |
| GET | `/:id` | JWT | — | ID द्वारा क्यूरेटेड इवेंट प्राप्त करें |
| GET | `/` | JWT | — | सभी क्यूरेटेड इवेंट सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | क्यूरेटेड इवेंट बनाएँ या अपडेट करें। विशिष्ट समूह इवेंट जोड़ने के लिए `eventIds` सरणी समर्थित |
| DELETE | `/:id` | JWT | Content.Edit | क्यूरेटेड इवेंट हटाएँ |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | किसी क्यूरेटेड कैलेंडर से एक विशिष्ट इवेंट हटाएँ |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | किसी क्यूरेटेड कैलेंडर से किसी समूह के सभी इवेंट हटाएँ |

## पंजीकरण {#registrations}

बेस पाथ: `/content/registrations`

मूल्य वाले उपस्थित व्यक्ति प्रकार, अतिरिक्त विकल्प, छूट कोड, भुगतान और प्रतीक्षा सूची के साथ इवेंट पंजीकरण। [इवेंट पंजीकरण](../../architecture/registrations.md) डेटा मॉडल और पूरे प्रवाह का वर्णन करता है। पंजीकरण खंडों में लागू होने वाले नियम:

- पंजीकरण की `status` `pending` (भुगतान की प्रतीक्षा), `confirmed`, `waitlisted` या `cancelled` होती है। केवल `pending` और `confirmed` पंजीकरण इवेंट की `capacity`, किसी उपस्थित व्यक्ति प्रकार या विकल्प की `capacity`, और छूट कोड की `maxUses` में गिने जाते हैं।
- कीमतें सर्वर पर अनुरोध के प्रकार id, विकल्प id और मात्राओं से तय होती हैं। `totalAmount` छूट के बाद की कीमत है, `amountPaid` भुगतान घटा रिफ़ंड है, और शेष राशि उनका अंतर है।
- पंजीकरण फ़ॉर्म साइन आउट अवस्था में चलता है, इसलिए सार्वजनिक routes `churchId` को क्वेरी स्ट्रिंग या बॉडी में लेते हैं।
- पंजीकृत व्यक्ति (जिस व्यक्ति का पंजीकरण है) अपना पंजीकरण पढ़, संपादित, भुगतान और रद्द कर सकता है। अन्य किसी को पढ़ने के लिए Registrations.View और बदलने के लिए Registrations.Edit चाहिए।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | किसी इवेंट के हर पंजीकरण (सभी स्थितियाँ), सबसे पुराने पहले, हर एक के `members` के साथ। इवेंट के समूह के लीडर भी इसे कॉल कर सकते हैं |
| GET | `/event/:eventId/count?churchId=` | Public | — | `{ count }` लौटाता है: इवेंट के `pending` और `confirmed` पंजीकरणों की संख्या (पंजीकरण, उपस्थित व्यक्ति नहीं)। `churchId` के बिना `400` |
| GET | `/event/:eventId/household` | JWT | — | `{ personIds }` लौटाता है: कॉलर और कॉलर के परिवार के वे सदस्य जो इवेंट के किसी ऐसे पंजीकरण में पहले से हैं जो रद्द नहीं है, पंजीकृत व्यक्ति या उपस्थित व्यक्ति के रूप में। उपयोगकर्ता का व्यक्ति रिकॉर्ड न होने पर खाली |
| GET | `/person/:personId` | JWT | Registrations.View or own record | किसी व्यक्ति द्वारा किए गए पंजीकरण (पंजीकृत व्यक्ति के रूप में), सबसे नए पहले, हर एक के `event` और `members` के साथ |
| GET | `/:id` | JWT | Registrations.View or own registration | `members`, `selectionChoices`, `payments` और `event` के साथ एक पंजीकरण प्राप्त करें। मौजूद न होने पर खाली ऑब्जेक्ट लौटाता है |
| POST | `/register` | Public | — | अतिथि के रूप में, साइन इन किए सदस्य के रूप में, या किसी दूसरे व्यक्ति को जोड़ने वाले स्टाफ़ के रूप में पंजीकरण सबमिट करें। बॉडी: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, साथ में शुल्क देय होने पर भुगतान फ़ील्ड। `members` के साथ पंजीकरण लौटाता है (व्यक्ति रिकॉर्ड न होने वाले कॉलर के लिए `personId` और `householdId` छोड़ दिए जाते हैं)। नियम और स्थिति कोड [पंजीकरण करना](#registering) के अंतर्गत हैं |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | पंजीकरण संपादित करें। बॉडी: `{ notes?, formSubmissionId?, members?, selections? }`। `members` और `selections` भेजे जाने पर संग्रहीत को `POST /register` जैसी जाँचों के साथ बदलते हैं (अमान्य प्रकार, विकल्प या मात्रा पर `400`; `type-full` या `selection-full` पर `409`, जो पंजीकरण को बदले बिना छोड़ता है; `already-registered` पर `409`), और पंजीकृत व्यक्ति केवल अपने परिवार के उपस्थित व्यक्ति जोड़ सकता है। फिर `totalAmount` दोबारा तय होता है, और पंजीकरण का छूट कोड तब तक रहता है जब तक उसका `minMembers` पूरा हो। कुछ भी शुल्क या रिफ़ंड नहीं होता, इसलिए बदला हुआ कुल बैलेंस के रूप में दिखता है। पंजीकरण न होने पर `404` |
| POST | `/:id/promote` | JWT | Registrations.Edit | प्रतीक्षा सूची वाले पंजीकरण को इवेंट में जगह होने पर प्रतीक्षा सूची से निकालें। बैलेंस बकाया हो तो वह `pending` बनता है, अन्यथा `confirmed`, और पंजीकृत व्यक्ति को ईमेल जाता है। जगह न होने या पंजीकरण प्रतीक्षा सूची में न होने पर `409`; न होने पर `404` |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | पंजीकरण रद्द करें: `status` को `cancelled` और `cancelledDate` सेट करता है, `registration.cancelled` वेबहुक भेजता है, पंजीकृत व्यक्ति को ईमेल करता है, और फिर इवेंट में जगह होने पर सबसे पुराने प्रतीक्षा सूची वाले पंजीकरण को आगे बढ़ाता है। भुगतान रखे जाते हैं और कुछ भी रिफ़ंड नहीं होता। पंजीकृत व्यक्ति रद्द करे और इवेंट का `allowSelfCancel` बंद हो तो `403`; पहले से रद्द होने पर `400`; न होने पर `404` |
| POST | `/:id/restore` | JWT | Registrations.Edit | रद्द पंजीकरण को `pending` (बैलेंस बकाया) या `confirmed` पर बहाल करें। रद्द न होने पर `400`। जब वह अब फ़िट न हो तो `code` के साथ `409`: `already-registered` (उसमें का कोई व्यक्ति किसी दूसरे पंजीकरण में है; `personIds` उन्हें सूचीबद्ध करता है), `event-full`, `type-full` (`registrationTypeId` के साथ) या `coupon-max-uses`। न होने पर `404` |
| DELETE | `/:id` | JWT | Registrations.Edit | पंजीकरण को उसके उपस्थित व्यक्तियों और विकल्प चयनों सहित स्थायी रूप से हटाएँ, फिर इवेंट में जगह होने पर सबसे पुराने प्रतीक्षा सूची वाले पंजीकरण को आगे बढ़ाएँ। रिकॉर्ड पर कोई भुगतान या रिफ़ंड होने पर `code: "registration-has-payments"` के साथ `409`; उसके बजाय रद्द करें |

### पंजीकरण करना {#registering}

`POST /register` ये नियम लागू करता है। जब तक अन्यथा उल्लेख न हो, विफलता पर कुछ सहेजा नहीं जाता।

- **इवेंट।** इवेंट न होने पर `404`। पंजीकरण सक्षम न होने, अभी न खुलने (`registrationOpenDate`), या बंद हो चुका होने (`registrationCloseDate`) पर `400`।
- **अतिथि।** जो कॉलर साइन इन नहीं है, या जो किसी दूसरे चर्च में साइन इन है, उसे नीचे के नियमों में अतिथि माना जाता है।
- **दर सीमा।** अतिथियों को एक IP पते से प्रति घंटे 30 पंजीकरणों के बाद, या एक अतिथि ईमेल से प्रति घंटे 5 के बाद `429` मिलता है। विफल शुल्क भी सीमित हैं: प्रति घंटे 15 के बाद `429`, जो साइन इन सदस्य के लिए प्रति लॉगिन और अतिथि के लिए प्रति IP पते गिने जाते हैं।
- **पंजीकृत व्यक्ति।** `guestInfo` के साथ, पंजीकृत व्यक्ति चर्च में वह व्यक्ति है जिसका वह ईमेल है, या `Guest` सदस्यता स्थिति के साथ बनाया गया नया व्यक्ति। उसके बिना, साइन इन किया सदस्य अपना `personId` भेजकर स्वयं को पंजीकृत करता है। उस चर्च में Registrations.Edit वाला कॉलर जो किसी दूसरे व्यक्ति का `personId` भेजता है, उस व्यक्ति को स्टाफ़ के रूप में जोड़ता है (व्यक्ति न होने पर `404`), और वह पंजीकरण कभी शुल्क नहीं लेता। पंजीकृत व्यक्ति का इवेंट के लिए पहले से रद्द न हुआ कोई पंजीकरण हो तो `409`।
- **उपस्थित व्यक्ति और विकल्प।** इवेंट के सक्रिय उपस्थित व्यक्ति प्रकार या विकल्प न होने, ऐसी मात्रा जो 1 या अधिक पूर्ण संख्या न हो, और जब इवेंट में मूल्य वाला उपस्थित व्यक्ति प्रकार हो तब, बिना उपस्थित व्यक्तियों वाले या बिना प्रकार वाले उपस्थित व्यक्ति वाले अनुरोध के लिए `400`। किसी उपस्थित व्यक्ति का `personId` केवल पंजीकृत व्यक्ति के परिवार के लोगों के लिए रखा जाता है; स्टाफ़ के जोड़ों पर यह सीमा नहीं है, और बिना व्यक्ति रिकॉर्ड वाले कॉलर का अतिथि सबमिशन किसी को नहीं जोड़ सकता। जब तक `guestInfo` न भेजा गया हो, कॉल `status: "already-registered"` और `personIds` के साथ `409` लौटाती है, जब पंजीकृत व्यक्ति या जुड़ा कोई उपस्थित व्यक्ति किसी दूसरे, रद्द न हुए पंजीकरण में पहले से हो।
- **कीमत।** कुल हर उपस्थित व्यक्ति के प्रकार का `price` और हर विकल्प के `price` का उसकी मात्रा से गुणा, जोड़कर बनता है। `couponCode` यहाँ फिर से जाँचा जाता है और उसकी छूट लागू होती है; अमान्य कोड पर `reason` (जो [पंजीकरण कूपन](#registration-coupons) के अंतर्गत सूचीबद्ध हैं) के साथ `400`।
- **क्षमता।** इवेंट भरा होने पर, यदि इवेंट में `waitlistEnabled` है तो पंजीकरण `waitlisted` के रूप में सहेजा जाता है (कोई भुगतान नहीं लिया जाता और उत्तर में `status: "waitlisted"` होता है); अन्यथा कॉल `status: "full"` के साथ `409` लौटाती है। भरा हुआ उपस्थित व्यक्ति प्रकार `status: "type-full"` और `registrationTypeId` के साथ `409` लौटाता है, और भरा हुआ विकल्प `status: "selection-full"` और `selectionId` के साथ `409`।
- **भुगतान।** शून्य कुल तुरंत `confirmed` होता है। अन्य हर पंजीकरण `pending` के रूप में शुरू होता है और उसी कॉल में शुल्क लिया जाता है, सिवाय उन स्थितियों के जब उसे स्टाफ़ ने जोड़ा हो, चर्च के पास भुगतान गेटवे न हो, या `payLater: true` भेजा गया हो और इवेंट में `allowPayLater` हो (जो इसकी अनुमति न दे तो `400`)। शुल्क अभी देय राशि है: जिन उपस्थित व्यक्ति प्रकारों में `depositAmount` है उनका वह, बाकी सब का पूरा मूल्य, और कभी छूट वाले कुल से अधिक नहीं। भुगतान फ़ील्ड `provider` या `gatewayId` (एक आवश्यक), `type` (डिफ़ॉल्ट `card`), `token` या `id`, `customerId`, `paymentMethodId` और `currency` हैं। सफल शुल्क भुगतान के रूप में दर्ज होता है और पंजीकरण की पुष्टि करता है, और बची राशि बैलेंस के रूप में रहती है। विफल शुल्क पर `400`। जब captcha लागू हो, तो अतिथि को `POST /giving/donate/captcha-verify` से `captchaPass` भी भेजना होगा, अन्यथा कॉल `403` लौटाती है।
- **बाद में।** सहेजा गया पंजीकरण `registration.created` वेबहुक भेजता है और पंजीकृत व्यक्ति को पुष्टि ईमेल भेजता है। प्रतीक्षा सूची में जुड़ा व्यक्ति ईमेल पाता है पर वेबहुक नहीं। यदि गेटवे को ग्राहक की आगे की प्रमाणिकता चाहिए, तो कॉल एक `payment` ऑब्जेक्ट के साथ अभी भी `pending` पंजीकरण लौटाती है; कोई भुगतान दर्ज नहीं होता और न वेबहुक, न ईमेल भेजा जाता है।

## पंजीकरण भुगतान {#registration-payments}

बेस पाथ: `/content/registrations`

पंजीकरण पर हर धन-गति उसकी भुगतान खाता-बही में एक पंक्ति है, जिसका `kind` होता है: `charge` (चर्च के भुगतान गेटवे के माध्यम से ऑनलाइन भुगतान), `payment` (स्टाफ़ द्वारा दर्ज) या `refund`। शुल्क और भुगतान `amountPaid` बढ़ाते हैं। रिफ़ंड उसे घटाते हैं और पंजीकरण की `status` कभी नहीं बदलते।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | किसी पंजीकरण की खाता-बही पंक्तियाँ सूचीबद्ध करें, सबसे पुरानी पहले: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`। पंजीकरण न होने पर `404` |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | चर्च के भुगतान गेटवे से पूरा देय बैलेंस शुल्क करें। बॉडी: `POST /register` के भुगतान फ़ील्ड (`provider` या `gatewayId`, `type`, `token` या `id`, `customerId`, `paymentMethodId`, `currency`)। एक `charge` पंक्ति दर्ज करता है, और पूरा भुगतान होने पर `pending` पंजीकरण की पुष्टि करता है; पंजीकरण लौटाता है। एक घंटे में 15 विफल शुल्कों के बाद `429` (`POST /register` के साथ साझा), Registrations.Edit वाले कॉलर को छोड़कर। यदि गेटवे को ग्राहक की आगे की प्रमाणिकता चाहिए, तो पंजीकरण `payment` ऑब्जेक्ट के साथ लौटता है और कुछ दर्ज नहीं होता। `waitlisted` होने पर `409`; कोई बैलेंस न होने या शुल्क विफल होने पर `400`; पंजीकरण न होने पर `404` |
| POST | `/:id/payments` | JWT | Registrations.Edit | ऑफ़लाइन भुगतान दर्ज करें। बॉडी: `{ amount, method, checkNumber? }`, जहाँ `method` `cash`, `check` या `other` में से एक है (`checkNumber` केवल चेक के लिए रखा जाता है)। `amount` शून्य से अधिक, अधिकतम दो दशमलव वाला, और देय बैलेंस से अधिक न होने पर ही `400` नहीं। पूरा भुगतान होने पर `pending` पंजीकरण की पुष्टि करता है। रद्द या प्रतीक्षा सूची वाले पंजीकरण के लिए, 60 सेकंड के भीतर फिर से दर्ज उसी भुगतान के लिए, या सहेजते समय पंजीकरण बदल जाने पर `409`। `{ registration, payments }` लौटाता है |
| POST | `/:id/refunds` | JWT | Registrations.Edit | ऑफ़लाइन रिफ़ंड दर्ज करें; कोई गेटवे कॉल नहीं होती। वही बॉडी जो `/:id/payments` की है। `amount` अमान्य होने या `amountPaid` से अधिक होने पर `400`; 60 सेकंड के भीतर फिर से दर्ज उसी रिफ़ंड पर, या सहेजते समय पंजीकरण बदल जाने पर `409`। `{ registration, payments }` लौटाता है |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | ऑनलाइन शुल्क का पूरा या आंशिक रिफ़ंड, भुगतान गेटवे के माध्यम से। बॉडी: `{ amount }`। `400` जब भुगतान ऑनलाइन शुल्क न हो, `amount` पिछले रिफ़ंड के बाद उस शुल्क में बची राशि से या पंजीकरण के `amountPaid` से अधिक हो, गेटवे रिफ़ंड का समर्थन न करे, या गेटवे उसे अस्वीकार करे। उसी पंजीकरण पर कोई दूसरा रिफ़ंड चल रहा हो तो `409`। भुगतान न होने पर `404`। `{ registration, payments }` लौटाता है |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | इवेंट के हर `pending` या `confirmed` पंजीकृत व्यक्ति को ईमेल करें जिसका बैलेंस बकाया है और जिसका ईमेल पता है: उसका कुल, भुगतान की गई राशि और बैलेंस, भुगतान के लिए लिंक के साथ। `{ sent }` लौटाता है। इवेंट न होने पर `404` |

## पंजीकरण प्रकार {#registration-types}

बेस पाथ: `/content/registrations/types`

उपस्थित व्यक्ति प्रकार (जैसे Adult और Child) प्रति उपस्थित व्यक्ति कीमत तय करते हैं। फ़ील्ड: `eventId`, `name`, `description`, `price`, `depositAmount` (वैकल्पिक; पूरी कीमत के बजाय पंजीकरण पर प्रति उपस्थित व्यक्ति लिया जाता है), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` और `active`। आयु सीमाएँ क्लाइंट द्वारा लागू करने के लिए संग्रहीत हैं; API उन्हें लागू नहीं करता।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/event/:eventId?churchId=` | Public | — | किसी इवेंट के सक्रिय उपस्थित व्यक्ति प्रकार `sort` के क्रम में सूचीबद्ध करें, हर एक के साथ `used` (`pending` या `confirmed` पंजीकरणों पर उस प्रकार के उपस्थित व्यक्ति) और `remainingCapacity` (प्रकार में `capacity` न होने पर `null`)। `churchId` के बिना `400` |
| POST | `/` | JWT | Registrations.Edit | उपस्थित व्यक्ति प्रकार बनाएँ या अपडेट करें (बैच में)। `depositAmount` शून्य या उससे कम, या `price` से अधिक होने पर `400` |
| DELETE | `/:id` | JWT | Registrations.Edit | उपस्थित व्यक्ति प्रकार हटाएँ |

## पंजीकरण विकल्प {#registration-selections}

बेस पाथ: `/content/registrations/selections`

विकल्प मात्रा के आधार पर चुने गए मूल्य वाले अतिरिक्त आइटम हैं। फ़ील्ड: `eventId`, `name`, `description`, `price`, `capacity` (सभी पंजीकरणों में कुल उपलब्ध मात्रा), `maxQuantity`, `sort` और `active`। `maxQuantity` क्लाइंट द्वारा लागू करने के लिए संग्रहीत है; API उसे लागू नहीं करता।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/event/:eventId?churchId=` | Public | — | किसी इवेंट के सक्रिय विकल्प `sort` के क्रम में सूचीबद्ध करें, हर एक के साथ `used` (`pending` या `confirmed` पंजीकरणों पर चुनी गई कुल मात्रा) और `remainingCapacity` (विकल्प में `capacity` न होने पर `null`)। `churchId` के बिना `400` |
| POST | `/` | JWT | Registrations.Edit | विकल्प बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Registrations.Edit | विकल्प हटाएँ |

## पंजीकरण कूपन {#registration-coupons}

बेस पाथ: `/content/registrations/coupons`

एक इवेंट के लिए छूट कोड। फ़ील्ड: `eventId`, `code` (केस पर ध्यान दिए बिना मिलाया जाता है), `discountType` (`percent` या `amount`), `value`, `startDate`, `endDate`, `minMembers` (उपस्थित व्यक्तियों की न्यूनतम संख्या), `maxUses` और `active`। प्रतिशत छूट कुल से `value` प्रतिशत घटाती है और राशि छूट `value` घटाती है; कुल कभी शून्य से नीचे नहीं जाता। कोड इन कारणों में से एक के साथ अस्वीकार होता है: `not-found`, `inactive`, `not-started`, `expired`, `min-members` या `max-uses`।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | किसी इवेंट के छूट कोड सूचीबद्ध करें, हर एक के साथ `uses` (जिन `pending` और `confirmed` पंजीकरणों ने उसका उपयोग किया) |
| POST | `/validate` | Public | — | चेकआउट से पहले छूट कोड जाँचें। बॉडी: `{ churchId, eventId, code, memberCount? }` (`memberCount` डिफ़ॉल्ट 1)। `{ valid: true, discountType, value }` या `{ valid: false, reason }` लौटाता है। `churchId` के बिना `400`; एक IP पते से प्रति घंटे 30 जाँचों के बाद `429` |
| POST | `/` | JWT | Registrations.Edit | छूट कोड बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Registrations.Edit | छूट कोड हटाएँ |

## फ़ाइलें {#files}

बेस पाथ: `/content/files`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | कंटेंट प्रकार और कंटेंट ID के अनुसार फ़ाइलें प्राप्त करें। कंटेंट प्रकार `person` (किसी व्यक्ति के रिकॉर्ड की फ़ाइलें, `contentId` के रूप में व्यक्ति id के साथ) के लिए People.View चाहिए (`401`) |
| GET | `/` | JWT | — | चर्च वेबसाइट की सभी फ़ाइलें सूचीबद्ध करें |
| GET | `/:id` | JWT | — (People.View for person files) | ID द्वारा फ़ाइल प्राप्त करें। व्यक्ति फ़ाइल (कंटेंट प्रकार `person`) के लिए People.View चाहिए (`401`) |
| GET | `/download/:id` | Public | — | ID द्वारा फ़ाइल डाउनलोड करें। उत्तर सामान्यतः उस जगह के `302` रीडायरेक्ट के रूप में होता है जहाँ बाइट्स संग्रहीत हैं; किसी जुड़े Google Drive, Dropbox या OneDrive खाते की फ़ाइल के लिए यह अल्पकालिक प्रदाता लिंक है, जो 30 मिनट तक दोबारा उपयोग होता है। कंटेंट प्रकार `website` या `arrangement` की फ़ाइलें सभी के लिए खुली हैं। अन्य फ़ाइलों को फ़ाइल के चर्च का JWT चाहिए (`401`)। व्यक्ति फ़ाइलें (कंटेंट प्रकार `person`) को `/download/:id/link` से जारी हस्ताक्षरित `exp` और `sig` क्वेरी मान चाहिए (गायब, गलत या समाप्त होने पर `401`)। फ़ाइल न होने पर `404` |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | फ़ाइल डाउनलोड करने का URL प्राप्त करें: `{ url }`। अधिकतर फ़ाइलों के लिए यह फ़ाइल का `contentPath` है। व्यक्ति फ़ाइल के लिए यह 5 मिनट तक वैध हस्ताक्षरित `/download/:id` लिंक है, और कॉलर को People.View चाहिए (`401`)। फ़ाइल न होने पर `404` |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | खोजें कि टीम का FreeShow सिंक आर्काइव कहाँ संग्रहीत है। `teamId` समूह id है और `fileName` `current.zip` या `previous.zip` होना चाहिए (अन्यथा `400`)। आर्काइव प्लेटफ़ॉर्म के कंटेंट होस्ट पर अपने सामान्य पथ पर हो तो `{ external: false }` लौटाता है, या चर्च का जुड़ा Google Drive उसे रखे तो `{ external: true, url, md5, modified, size }` (पहले अपलोड तक केवल `external` लौटता है) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | फ़ाइलें अपलोड करें (base64)। *यदि उपयोगकर्ता `contentId` से मेल खाते समूह का सदस्य है तो भी अनुमति (केवल कंटेंट प्रकार `group`)। base64 सामग्री 25 MB से अधिक में डिकोड नहीं हो सकती (`400` `file_too_large`)। व्यक्ति फ़ाइल (कंटेंट प्रकार `person`) वाले बैच के लिए इसके बजाय People.Edit चाहिए: उसमें हर फ़ाइल व्यक्ति फ़ाइल होनी चाहिए जिसका `contentId` व्यक्ति id और एक `fileName` हो (`400` `invalid_file`), हर एक हमेशा नई फ़ाइल के रूप में सहेजी जाती है, और एक व्यक्ति की फ़ाइलें कुल अधिकतम 100 MB हो सकती हैं (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | पूर्व-हस्ताक्षरित S3 अपलोड URL प्राप्त करें। *समूह सदस्यों के लिए भी अनुमति। प्रति कंटेंट आइटम अधिकतम 100MB। व्यक्ति फ़ाइल (कंटेंट प्रकार `person`) के लिए कॉलर को इसके बजाय People.Edit चाहिए, `contentId` व्यक्ति id होना चाहिए और `fileName` आवश्यक है (`400` `invalid_file`), और एक व्यक्ति की फ़ाइलें कुल अधिकतम 100 MB हो सकती हैं (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | फ़ाइल हटाएँ और स्टोरेज से निकालें। *समूह सदस्यों के लिए भी अनुमति। व्यक्ति फ़ाइल (कंटेंट प्रकार `person`) हटाने के लिए इसके बजाय People.Edit चाहिए। फ़ाइल न होने पर `404` |

## स्टोरेज प्रदाता {#storage-providers}

बेस पाथ: `/content/storage`

चर्च `/content/files` के माध्यम से अपलोड की गई फ़ाइलों के लिए अपना स्टोरेज जोड़ सकता है: `googledrive`, `dropbox`, `onedrive`, या S3-संगत बकेट (`s3`)। एक समय में एक प्रदाता सक्षम होता है, और कोई सक्षम न होने पर फ़ाइलें प्लेटफ़ॉर्म के डिफ़ॉल्ट स्टोरेज में जाती हैं। अपलोड और डाउनलोड प्रवाह के लिए [अपना स्टोरेज लाएँ](../../architecture/byos-storage.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | चर्च के स्टोरेज प्रदाता रिकॉर्ड `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }` के रूप में सूचीबद्ध करें। सीक्रेट कभी नहीं लौटाए जाते: सेट होने पर `apiKey` और `apiSecret` `********` पढ़ते हैं, और `connected` बताता है कि OAuth टोकन संग्रहीत हैं या नहीं |
| GET | `/status` | JWT | — | वह स्टोरेज प्राप्त करें जिसका चर्च के अपलोड अभी उपयोग करते हैं: `{ provider }` (`churchapps` प्लेटफ़ॉर्म का डिफ़ॉल्ट है), साथ में प्रदाता कोटा बताए तो `usedBytes` और `quotaBytes`, या कोटा लुकअप विफल होने पर `error: "unavailable"` |
| POST | `/providers` | JWT | Content.Edit | प्रदाता रिकॉर्ड बनाएँ या अपडेट करें (बैच में)। फ़ील्ड: `provider`, `enabled`, `apiKey`, `apiSecret` और `settings` (JSON स्ट्रिंग; `s3` के लिए इसमें `endpoint`, `region`, `bucket` और `publicBase` होते हैं)। `id` रहित आइटम उसी `provider` के चर्च के मौजूदा रिकॉर्ड को अपडेट करता है। `********` भेजने पर संग्रहीत key या secret रहता है, और OAuth टोकन इस route से सेट नहीं किए जा सकते। कोई रिकॉर्ड सक्षम करने पर चर्च के बाकी रिकॉर्ड बंद हो जाते हैं। `settings` वैध JSON न होने, या उसका `endpoint` `https` URL न होने या किसी ब्लॉक या निजी होस्ट की ओर इशारा करने पर `400` |
| POST | `/exchange` | JWT | Content.Edit | OAuth कनेक्शन पूरा करें। बॉडी: `{ provider, code, codeVerifier, redirectUri }`, जहाँ `provider` `googledrive`, `dropbox` या `onedrive` में से एक है। प्राधिकरण कोड को टोकन में बदलता है, उन्हें उस प्रदाता के लिए चर्च के रिकॉर्ड पर एन्क्रिप्ट करके सहेजता है, उसे सक्षम करता है और बाकी को बंद करता है। मास्क किया गया रिकॉर्ड लौटाता है। अज्ञात प्रदाता या विफल exchange पर `400` |
| DELETE | `/providers/:id` | JWT | Content.Edit | प्रदाता को डिस्कनेक्ट करें। जब फ़ाइलें अभी भी उसके साथ संग्रहीत हों, तो रिकॉर्ड रखा जाता है पर बंद होता है, ताकि डाउनलोड और हटाना काम करते रहें, और उत्तर `{ disabled: true, fileCount }` होता है। अन्यथा रिकॉर्ड हटा दिया जाता है |

## गैलरी {#gallery}

बेस पाथ: `/content/gallery`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/stock/:folder` | Public | — | किसी फ़ोल्डर की स्टॉक फ़ोटो सूचीबद्ध करें |
| GET | `/:folder` | JWT | Content.Edit or group leader | किसी फ़ोल्डर की गैलरी छवियाँ सूचीबद्ध करें। किसी भी समूह के लीडर Content.Edit के बिना इसे कॉल कर सकते हैं |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | गैलरी छवि के लिए पूर्व-हस्ताक्षरित S3 अपलोड URL प्राप्त करें। बॉडी: `{ folder, fileName, contentType?, size? }`। किसी भी समूह के लीडर Content.Edit के बिना इसे कॉल कर सकते हैं, पर केवल `.jpg`, `.jpeg`, `.png`, `.webp` या `.gif` फ़ाइलों के लिए, जिनका `contentType` (यदि भेजा गया) `image/jpeg`, `image/png`, `image/webp` या `image/gif` हो (अन्यथा `400`); उनकी छवि यादृच्छिक फ़ाइल नाम के अंतर्गत संग्रहीत होती है। API फ़ाइलें S3 में संग्रहीत न करे तो खाली ऑब्जेक्ट लौटाता है |
| POST | `/upload` | JWT | Content.Edit or group leader | अनुरोध की बॉडी में गैलरी छवि अपलोड करें, उन स्व-होस्टेड इंस्टॉल के लिए जो फ़ाइलें डिस्क पर रखते हैं; जब API फ़ाइलें S3 में रखता है तो `400` लौटाता है और `/requestUpload` उपयोग करना होता है। बॉडी: `{ folder, fileName, contentType, fileContents }`, जहाँ `fileContents` base64 है (अधिकतम 25 MB, अन्यथा `400`)। `{ key }` लौटाता है। किसी भी समूह के लीडर Content.Edit के बिना अपलोड कर सकते हैं, पर केवल `.jpg`, `.jpeg`, `.png`, `.webp` या `.gif` छवियाँ (अन्यथा `400`), जो यादृच्छिक फ़ाइल नाम के अंतर्गत सहेजी जाती हैं |
| DELETE | `/:folder/:image` | JWT | Content.Edit | गैलरी छवि हटाएँ |

## बाइबल {#bibles}

बेस पाथ: `/content/bibles`

सभी बाइबल एंडपॉइंट सार्वजनिक हैं (प्रमाणीकरण आवश्यक नहीं)। डेटा बाहरी स्रोतों से लाया जाता है और स्थानीय रूप से कैश होता है। api.bible के अनुरोध 15 सेकंड में समय समाप्त होते हैं; समय समाप्त होने पर **504** लौटता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/` | Public | — | सभी बाइबल अनुवाद सूचीबद्ध करें (कैश खाली होने पर स्रोत से लाता है) |
| GET | `/stats?startDate=&endDate=` | Public | — | किसी तिथि सीमा के लिए बाइबल खोज के आँकड़े प्राप्त करें |
| GET | `/availableTranslations/:source` | Public | — | किसी स्रोत (जैसे api.bible) के उपलब्ध अनुवाद सूचीबद्ध करें |
| GET | `/updateTranslations` | Public | — | सभी स्रोतों के सभी अनुवाद सिंक करें |
| GET | `/updateTranslations/:source` | Public | — | किसी विशिष्ट स्रोत के अनुवाद सिंक करें |
| GET | `/updateCopyrights` | Public | — | जिन अनुवादों में कॉपीराइट जानकारी नहीं है, उनकी जानकारी अपडेट करें |
| GET | `/:translationKey/updateCopyright` | Public | — | किसी विशिष्ट अनुवाद का कॉपीराइट अपडेट करें |
| GET | `/:translationKey/search?query=&limit=` | Public | — | किसी अनुवाद में वचन खोजें |
| GET | `/:translationKey/books` | Public | — | किसी अनुवाद की पुस्तकें प्राप्त करें (स्थानीय रूप से कैश करता है) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | किसी पुस्तक के अध्याय प्राप्त करें (स्थानीय रूप से कैश करता है) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | किसी अध्याय के वचन प्राप्त करें (स्थानीय रूप से कैश करता है) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | किसी सीमा का वचन पाठ प्राप्त करें। खोज लॉग होती है। लाइसेंसिंग के कारण कुछ अनुवाद कैशिंग छोड़ते हैं |

### उदाहरण: वचन पाठ प्राप्त करना

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## गीत {#songs}

बेस पाथ: `/content/songs`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/search?q=` | JWT | — | क्वेरी द्वारा गीत खोजें |
| GET | `/categories` | JWT | — | चर्च के गीत श्रेणी नाम, सबसे अधिक उपयोग वाले पहले |
| GET | `/:id` | JWT | — | ID द्वारा गीत प्राप्त करें |
| GET | `/` | JWT | Content.Edit | सभी गीत सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | गीत बनाएँ या अपडेट करें (बैच में)। `categoryName` ट्रिम होता है और 50 अक्षरों तक काटा जाता है; खाली मान उसे साफ़ करता है |
| POST | `/import` | JWT | — | FreeShow से गीत आयात करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | गीत हटाएँ |

## गीत विवरण {#song-details}

बेस पाथ: `/content/songDetails`

गीत विवरण वैश्विक हैं (चर्च-विशिष्ट नहीं)। ये विभिन्न चर्चों में साझा मानक गीत मेटाडेटा दर्शाते हैं।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा गीत विवरण प्राप्त करें (वैश्विक) |
| GET | `/` | JWT | — | चर्च के गीत विवरण सूचीबद्ध करें। `?limit=&offset=&search=&category=` (इनमें से कोई भी) के साथ यह `{ songDetails, count }` लौटाता है: एक पेज की पंक्तियाँ, हर गीत के `songId` और `categoryName` के साथ; `category` केवल उस श्रेणी के गीत रखता है |
| POST | `/create` | JWT | — | PraiseCharts ID से गीत विवरण बनाएँ (पहले से बना हो तो मौजूदा लौटाता है)। PraiseCharts और MusicBrainz से मेटाडेटा अपने-आप लाता है |
| POST | `/` | JWT | — | गीत विवरण बनाएँ या अपडेट करें (बैच में) |

## गीत विवरण लिंक {#song-detail-links}

बेस पाथ: `/content/songDetailLinks`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा गीत विवरण लिंक प्राप्त करें |
| GET | `/songDetail/:songDetailId` | JWT | — | किसी गीत विवरण के सभी लिंक प्राप्त करें |
| GET | `/church/:service` | JWT | Content.Edit | चर्च की लाइब्रेरी के हर गीत के लिए एक सेवा (लिंक का `service` मान, जैसे `CCLI` या `Spotify`) के लिंक सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | गीत विवरण लिंक बनाएँ या अपडेट करें (बैच में)। लिंक होने पर MusicBrainz डेटा अपने-आप लाता है। `MusicBrainz` लिंक का `serviceKey` रिकॉर्डिंग id (UUID) न होने पर `400`। गीत विवरण चर्चों के बीच साझा होते हैं, इसलिए Server.Admin के बिना कॉलर के लिए: मौजूदा लिंक तभी बदला जा सकता है जब उसके गीत विवरण को कोई दूसरा चर्च के गीत उपयोग न करते हों (`403`, और तब भी जब `id` अज्ञात हो या `songDetailId` संग्रहीत लिंक से मेल न खाए); `url` सर्वर पर `service` और `serviceKey` से उन सेवाओं के लिए फिर से बनता है जिन्हें API जानता है (जैसे `CCLI`, `Spotify` और `YouTube`); और किसी अन्य सेवा का लिंक, या खाली या रिक्त स्थान वाले `serviceKey` वाला लिंक, केवल ऐसे गीत विवरण पर स्वीकार होता है जिसे कोई दूसरा चर्च उपयोग न करता हो (अन्यथा `400`) |
| DELETE | `/:id` | JWT | Content.Edit | गीत विवरण लिंक हटाएँ। Server.Admin के बिना, लिंक न होने या उसका गीत विवरण किसी दूसरे चर्च के गीतों द्वारा उपयोग होने पर `403` |

## अरेंजमेंट {#arrangements}

बेस पाथ: `/content/arrangements`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID द्वारा अरेंजमेंट प्राप्त करें |
| GET | `/song/:songId` | JWT | Content.Edit | किसी गीत के अरेंजमेंट प्राप्त करें |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | किसी गीत विवरण के अरेंजमेंट प्राप्त करें |
| GET | `/` | JWT | Content.Edit | सभी अरेंजमेंट सूचीबद्ध करें। गीत के बोल (lyrics) छोड़ने के लिए `?summary=1` जोड़ें (Songs पेज के एक्सपोर्ट इसका उपयोग करते हैं, क्योंकि बड़ी लाइब्रेरी की पूरी सूची 6 MB की प्रतिक्रिया सीमा से आगे निकल सकती है) |
| POST | `/` | JWT | Content.Edit | अरेंजमेंट बनाएँ या अपडेट करें (बैच में) |
| POST | `/freeShow/missing` | JWT | — | ऐसे FreeShow ID खोजें जो चर्च में मौजूद नहीं हैं। बॉडी: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | अरेंजमेंट हटाएँ (उसकी कुंजियाँ भी हटाता है; कोई अरेंजमेंट न बचे तो गीत भी हटाता है) |

## अरेंजमेंट कुंजियाँ {#arrangement-keys}

बेस पाथ: `/content/arrangementKeys`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/presenter/:churchId/:id` | Public | — | प्रस्तुतकर्ता दृश्य के लिए पूर्ण गीत डेटा के साथ अरेंजमेंट कुंजी प्राप्त करें |
| GET | `/:id` | JWT | — | ID द्वारा अरेंजमेंट कुंजी प्राप्त करें |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | किसी अरेंजमेंट की कुंजियाँ प्राप्त करें |
| GET | `/` | JWT | Content.Edit | सभी अरेंजमेंट कुंजियाँ सूचीबद्ध करें |
| POST | `/` | JWT | Content.Edit | अरेंजमेंट कुंजियाँ बनाएँ या अपडेट करें (बैच में) |
| DELETE | `/:id` | JWT | Content.Edit | अरेंजमेंट कुंजी हटाएँ |

## सेटिंग्स {#settings}

बेस पाथ: `/content/settings`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की सेटिंग्स प्राप्त करें |
| GET | `/` | JWT | Settings.Edit | चर्च की सभी सेटिंग्स प्राप्त करें |
| GET | `/public/:churchId` | Public | — | किसी चर्च की सार्वजनिक सेटिंग्स प्राप्त करें (की-वैल्यू जोड़ों के रूप में) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | चर्च की सरमन स्वतः-आयात सेटिंग्स सूचीबद्ध करें। हर `autoImportSermons` सेटिंग `{ id, churchId, keyName, playlistId }` के रूप में आती है, साथ में उसका चैनल `youtubeChannelId` या `vimeoChannelId` के रूप में। `playlistId` और `channelId` दोनों होने पर केवल उस प्लेलिस्ट और चैनल का आयात लौटता है (न होने पर खाली ऐरे); तब `type` बताता है कि `channelId` `youtube` चैनल है, अन्यथा उसे Vimeo चैनल माना जाता है |
| POST | `/my` | JWT | — | उपयोगकर्ता-स्तरीय सेटिंग्स सहेजें (base64 छवि अपलोड समर्थित) |
| POST | `/` | JWT | Settings.Edit | चर्च-स्तरीय सेटिंग्स सहेजें (base64 छवि अपलोड समर्थित)। जिस बैच में `blogFooterHtml` सेटिंग हो, उसके लिए Content.Edit भी चाहिए (`401`) |
| DELETE | `/my/:id` | JWT | — | उपयोगकर्ता सेटिंग हटाएँ |

## पूर्वावलोकन {#preview}

बेस पाथ: `/content/preview`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/data/:key` | Public | — | सबडोमेन कुंजी द्वारा किसी चर्च का स्ट्रीमिंग पूर्वावलोकन डेटा लोड करें (टैब, लिंक, सेवाएँ, सरमन) |

## गैलरी (स्टॉक फ़ोटो) {#gallery-stock-photos}

बेस पाथ: `/content/stock`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| POST | `/search` | Public | — | Pexels स्टॉक फ़ोटो खोजें। बॉडी: `{ term: "church" }` |

## PraiseCharts {#praisecharts}

बेस पाथ: `/content/praiseCharts`

वर्शिप गीत खोजने और शीट म्यूज़िक डाउनलोड के लिए PraiseCharts के साथ एकीकरण।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| GET | `/raw/:id` | JWT | — | किसी गीत का मूल PraiseCharts डेटा प्राप्त करें। PraiseCharts में मेल न होने पर `{}` लौटाता है |
| GET | `/hasAccount` | JWT | — | जाँचें कि उपयोगकर्ता का PraiseCharts खाता लिंक है या नहीं |
| GET | `/search?q=` | JWT | — | PraiseCharts कैटलॉग खोजें |
| GET | `/products/:id?keys=` | JWT | — | किसी गीत के उत्पाद प्राप्त करें (प्रमाणित होने पर लाइब्रेरी से, अन्यथा कैटलॉग से)। मेल न होने पर `[]` लौटाता है |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | लाइब्रेरी से मूल अरेंजमेंट डेटा प्राप्त करें |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | PraiseCharts से फ़ाइल डाउनलोड करें (PDF या ZIP)। `{ redirectUrl }` लौटाता है |
| GET | `/authUrl?returnUrl=` | Public | — | PraiseCharts के लिए OAuth प्राधिकरण URL प्राप्त करें |
| GET | `/access?verifier=&token=&secret=` | JWT | — | OAuth verifier को एक्सेस टोकन में बदलें और उपयोगकर्ता सेटिंग्स में सहेजें |
| GET | `/library` | JWT | — | उपयोगकर्ता की PraiseCharts लाइब्रेरी देखें |

## सहायता {#support}

बेस पाथ: `/content/support`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------|------|
| POST | `/createAudio` | Public | — | AWS Polly से SSML को MP3 ऑडियो में बदलें। बॉडी: `{ ssml: "<speak>...</speak>" }` |

## संबंधित पेज

- [वेबसाइट बिल्डर आर्किटेक्चर](../../architecture/website-builder.md) -- ऐप्स में पेज, सेक्शन, एलिमेंट, पोस्ट और रीडायरेक्ट कैसे एक-दूसरे से जुड़ते हैं
- [इवेंट पंजीकरण](../../architecture/registrations.md) -- पंजीकरण endpoints के पीछे का डेटा मॉडल, कीमत, क्षमता, भुगतान, रिफ़ंड और प्रतीक्षा सूची प्रवाह
- [अपना स्टोरेज लाएँ](../../architecture/byos-storage.md) -- `/content/storage` के पीछे के स्टोरेज प्रदाता और फ़ाइल अपलोड व डाउनलोड प्रवाह
- [सदस्यता एंडपॉइंट](./membership.md) -- लोग, चर्च, समूह, भूमिकाएँ, अनुमतियाँ
- [उपस्थिति एंडपॉइंट](./attendance.md) -- सेवा और विज़िट ट्रैकिंग
- [प्रमाणीकरण और अनुमतियाँ](./authentication.md) -- लॉगिन प्रवाह, JWT, अनुमति मॉडल
- [मॉड्यूल संरचना](../module-structure.md) -- कोड व्यवस्था के पैटर्न
