---
title: "Lessons API एंडपॉइंट"
description: "Lessons.church के पीछे के Lessons API का एंडपॉइंट संदर्भ: प्रोग्राम, अध्ययन, पाठ, venue फ़ीड, प्लेलिस्ट, फ़ाइलें, कक्षाएँ और शेड्यूल।"
---

# Lessons API एंडपॉइंट

<div class="article-intro">

Lessons API (LessonsApi) [Lessons.church](https://lessons.church) का बैकएंड है। यह पाठ्यक्रम लाइब्रेरी (प्रोग्राम, अध्ययन, पाठ और उनके venues), उनसे जुड़ी फ़ाइलें और वीडियो, और हर चर्च की कक्षाएँ व शेड्यूल रखता है। यह मुख्य ChurchApps API से अलग सेवा है: इसका अपना बेस URL और अपना डेटाबेस है, और इसके रूट में कोई मॉड्यूल प्रीफ़िक्स नहीं होता (`/lessons/programs` नहीं, `/programs`)।

</div>

## बेस URL

| वातावरण | URL |
|-------------|-----|
| लोकल डेवलपमेंट | `http://localhost:8090` |
| प्रोडक्शन | `https://api.lessons.church` |

इस पृष्ठ के पथ सीधे बेस URL के साथ जोड़े जाते हैं, जैसे `https://api.lessons.church/programs/public`। इस सेवा का कोई होस्टेड डेमो या स्टेजिंग इंस्टेंस नहीं है।

मुख्य API ये रूट नहीं देता। इसका एकमात्र पुल उसका [MCP सर्वर](../mcp.md) है: जिस `api_call` का पथ `/lessons/` से शुरू होता है, वह इस सेवा को उस प्रीफ़िक्स को हटाकर भेजा जाता है (`/lessons/programs/public` पहुँचता है `/programs/public` तक), और कॉल करने वाले उपयोगकर्ता के लिए साइन किए गए 15 मिनट के JWT के साथ।

## प्रमाणीकरण और अनुमतियाँ

सेवा वही JWT स्वीकार करती है जो मुख्य API जारी करता है। यह `Authorization: Bearer` टोकन को साझा JWT secret से सत्यापित करती है और उपयोगकर्ता, चर्च, समूह ID और अनुमतियाँ सीधे टोकन से पढ़ती है। इसका अपना कोई लॉगिन एंडपॉइंट नहीं है, इसलिए मुख्य API के माध्यम से साइन इन करें (देखें [Authentication & Permissions](./authentication.md)) और वह टोकन यहाँ भेजें। API keys (`cak_...`) सीधे स्वीकार नहीं होतीं; उनके लिए ऊपर बताया MCP पुल उपयोग करें।

**Auth** कॉलम का अर्थ है:

- **Public** — हैंडलर बेनाम रूप से चलता है। किसी टोकन की आवश्यकता नहीं है।
- **JWT** — JWT को bearer टोकन के रूप में भेजें। हैंडलर टोकन से कॉलर को पढ़ता है और उसका काम टोकन के चर्च तक सीमित रखता है।

दो अनुमतियाँ जाँची जाती हैं। दोनों टोकन की अनुमति-सूची से सीधे string मिलान हैं; यहाँ कोई डोमेन-एडमिन शॉर्टकट नहीं है, इसलिए टोकन में वही अनुमति होनी चाहिए।

| अनुमति | कैसे संग्रहीत है (API / content type / action) | किसके लिए उपयोग होती है |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | पाठ्यक्रम लेखन: प्रोग्राम, अध्ययन, पाठ, venues, sections, roles, actions, bundles, resources, फ़ाइलें, वीडियो, add-ons, year plans, providers |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | किसी चर्च की अपनी कक्षाएँ, शेड्यूल, customizations और बाहरी providers। भूमिका संपादक में **Lessons** समूह के अंतर्गत **Edit Schedules** के रूप में दिखती है |

विफल अनुमति जाँच `401` लौटाती है, जिसमें खाली ऑब्जेक्ट होता है। यह सेवा `403` का उपयोग नहीं करती।

## अनुरोध संबंधी परंपराएँ

- **Content-Type:** अनुरोध और प्रतिक्रिया बॉडी `application/json` हैं
- **चर्च सीमा:** प्रमाणित रूट चर्च टोकन से लेते हैं। जिन `public` रूट को चर्च चाहिए, वे उसे पथ में लेते हैं (`/classrooms/public/church/:churchId`)
- **बैच सेव:** संसाधन सहेजने वाला हर `POST` **एक सरणी** लेता है। `id` के बिना आइटम बनते हैं और 11 अक्षरों का जनरेट किया गया ID पाते हैं; `id` वाले आइटम अपडेट होते हैं। अपडेट केवल कॉलर के चर्च की पंक्तियों को छूते हैं
- **छवियाँ:** प्रोग्राम, अध्ययन, पाठ और add-ons पर `image` फ़ील्ड सहेजते समय `data:image/...` URL स्वीकार करता है। सर्वर छवि को (`.png` फ़ाइल के रूप में) संग्रहीत करता है और फ़ील्ड को उसके URL से बदल देता है
- **त्रुटियाँ:** अनहैंडल्ड त्रुटियाँ और अज्ञात रूट `{ error: { message, status, timestamp, path } }` लौटाते हैं। कोई हैंडलर आवश्यक क्वेरी पैरामीटर (जैसे `ids`) पढ़ने में विफल रहे, तो यह `500` के साथ इसी तरह विफल होता है

## सामग्री की संरचना

पाठ्यक्रम नेस्टेड होता है। एक **provider** (प्रकाशक संगठन, जो किसी चर्च का होता है) के पास **प्रोग्राम** होते हैं; प्रोग्राम के पास **अध्ययन** (studies) होते हैं; अध्ययन के पास **पाठ** (lessons) होते हैं। पाठ के पास **venues** होते हैं, यानी पाठ के नामित रूपांतर, जिनमें से हर एक अपनी सामग्री रखता है। venue **sections** में बँटा होता है, section **नामित roles** में, और role क्रमबद्ध **actions** में। किसी action का `actionType` होता है (कोड `Say`, `Do`, `Play`, `Download`, और `Add-on` को विशेष रूप से संभालता है) और वह किसी resource, asset, बाहरी वीडियो या add-on की ओर संकेत कर सकता है। इसी नेस्टिंग के कारण अधिकांश रूट अभिभावक के ID से कुंजीबद्ध हैं: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`।

मीडिया इसी पेड़ से जुड़ता है। **bundle** किसी सामग्री आइटम, जैसे प्रोग्राम, अध्ययन या पाठ, से जुड़ता है (`contentType` और `contentId`) और एक ही डाउनलोड के रूप में zip किया जाता है। bundle में **resources** होते हैं; resource के पास **variants** (पूरे resource के वैकल्पिक रूप, जैसे प्लेयर के लिए बना `WEBM` संस्करण) और **assets** (उसके भीतर क्रमबद्ध अलग-अलग फ़ाइलें) होते हैं, और हर एक एक **file** रिकॉर्ड की ओर संकेत करता है। **बाहरी वीडियो** किसी बाहरी वीडियो provider पर होस्ट किए जाते हैं (कोड Vimeo के साथ एकीकृत है), और **add-ons** अतिरिक्त आइटमों की एक साझा कैटलॉग हैं जिनका कोई action संदर्भ दे सकता है।

उपभोक्ता पक्ष पर, किसी चर्च के पास **कक्षाएँ** (classrooms) होती हैं; हर कक्षा में तारीख वाले **शेड्यूल** होते हैं जो या तो किसी venue की ओर संकेत करते हैं, या किसी **बाहरी provider** (चर्च द्वारा पंजीकृत तृतीय-पक्ष कैटलॉग URL) के पाठ की ओर। **Customizations** किसी चर्च को प्रकाशक की सामग्री छुए बिना venue के sections, roles और actions छिपाने या क्रम बदलने देते हैं। **Year plans** प्रकाशक की सप्ताहों की क्रमबद्ध सूची हैं, जिसका हर सप्ताह एक पाठ की ओर संकेत करता है।

## "public" का अर्थ

जिन रूट के पथ में `public` है, वे बेनाम चलते हैं और चर्च फ़िल्टर छोड़ देते हैं। क्या वे प्रकाशित फ़्लैग पर भी फ़िल्टर करते हैं, यह स्तर पर निर्भर है:

- **प्रोग्राम, अध्ययन, पाठ और year plans** में `live` फ़्लैग होता है, और उनके `public` रूट केवल वही पंक्तियाँ लौटाते हैं जिनमें `live` सही है (एक अपवाद `GET /lessons/public/tree` पर नोट है)। वे रूट जो पूरी प्रोग्राम सूची से शुरू होते हैं (स्वयं प्रोग्राम सूची, लाइब्रेरी और कैटलॉग ट्री, और search export) यह भी माँगते हैं कि प्रोग्राम का provider live हो।
- **Venues, sections, roles, actions, add-ons, बाहरी वीडियो, providers, classrooms, schedules और customizations** को प्रकाशित फ़्लैग पर फ़िल्टर नहीं किया जाता। उनके `public` रूट ID या पैरेंट ID से पंक्तियाँ जैसी हैं वैसी लौटाते हैं। feed और playlist रूट अपवाद हैं: वे जाँचते हैं कि पैरेंट पाठ (और feeds के लिए अध्ययन) live है, जैसा हर पंक्ति पर नोट है।

नीचे के खंड उन रूट से शुरू होते हैं जिन्हें ऐप बेनाम रूप से पढ़ते हैं (प्रोग्राम से actions तक), फिर add-ons, year plans, providers और search, फिर लेखन संसाधन (bundles, resources, files, videos, downloads), फिर चर्च-पक्ष के संसाधन (classrooms, schedules, customizations, external providers), और अंत में आंतरिक और रखरखाव रूट।

## प्रोग्राम (Programs)

Base path: `/programs`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public` | Public | — | वे live प्रोग्राम सूचीबद्ध करें जिनका provider भी live है, `sort` के अनुसार क्रमबद्ध |
| GET | `/public/:id` | Public | — | ID से live प्रोग्राम प्राप्त करें |
| GET | `/public/slug/:slug` | Public | — | slug से live प्रोग्राम प्राप्त करें। जब उस slug का कोई live प्रोग्राम न हो तो `{}` लौटाता है |
| GET | `/public/tree` | Public | — | प्लेयर के लिए पूरी live लाइब्रेरी एक ट्री के रूप में: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`। हर नोड `{ id, name, description, image, children }` है; नीचे के venue नोड children के बजाय `apiUrl` (`/venues/playlistNew/:venueId`) रखते हैं |
| GET | `/` | JWT | Lessons.Edit | चर्च के प्रोग्राम सूचीबद्ध करें, live हों या नहीं |
| GET | `/:id` | JWT | — | ID से चर्च का एक प्रोग्राम प्राप्त करें |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | एक provider के लिए चर्च के प्रोग्राम सूचीबद्ध करें |
| POST | `/` | JWT | Lessons.Edit | प्रोग्राम बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`। नया प्रोग्राम अपने आप चर्च के provider से जुड़ता है; बॉडी में `providerId` अनदेखा होता है। नई छवि के साथ भेजा गया मौजूदा `id` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | प्रोग्राम हटाएँ। यदि वह चर्च का नहीं है तो `404`; जब तक उसमें अध्ययन या फ़ाइलें हैं, `{ errors }` के साथ `400`। `{ id }` लौटाता है |

### उदाहरण: सार्वजनिक प्रोग्राम सूची

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## अध्ययन (Studies)

Base path: `/studies`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public` | Public | — | सभी live अध्ययन सूचीबद्ध करें |
| GET | `/public/:id` | Public | — | ID से live अध्ययन प्राप्त करें |
| GET | `/public/ids?ids=` | Public | — | अल्पविराम से अलग ID के लिए live अध्ययन। `ids` आवश्यक है |
| GET | `/public/program/:programId` | Public | — | एक प्रोग्राम के live अध्ययन, `sort` के अनुसार। हर पंक्ति में `lessonCount` है, जो अध्ययन के हर पाठ को गिनता है, live हो या नहीं |
| GET | `/public/programs?ids=` | Public | — | अल्पविराम से अलग प्रोग्राम ID के लिए live अध्ययन, `sort` के अनुसार। `ids` न हो तो `[]` लौटाता है |
| GET | `/public/slug/:programId/:slug` | Public | — | प्रोग्राम ID और slug से live अध्ययन प्राप्त करें। कोई मेल न हो तो `{}` लौटाता है |
| GET | `/` | JWT | Lessons.Edit | चर्च के अध्ययन सूचीबद्ध करें, `sort` के अनुसार |
| GET | `/:id` | JWT | — | ID से चर्च का एक अध्ययन प्राप्त करें |
| GET | `/program/:programId` | JWT | Lessons.Edit | एक प्रोग्राम में चर्च के अध्ययन, live हों या नहीं, `sort` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | अध्ययन बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`। `programId`, या नई छवि के साथ भेजा गया मौजूदा `id`, चर्च का न हो तो `404`। `programId` केवल बनाते समय संग्रहीत होता है; अपडेट अध्ययन को दूसरे प्रोग्राम में नहीं ले जाता |
| DELETE | `/:id` | JWT | Lessons.Edit | अध्ययन हटाएँ। यदि वह चर्च का नहीं है तो `404`; जब तक उसमें पाठ या फ़ाइलें हैं, `{ errors }` के साथ `400`। `{ id }` लौटाता है |

## अध्ययन श्रेणियाँ (Study Categories)

Base path: `/studyCategories`

श्रेणी पंक्तियाँ किसी प्रोग्राम के अध्ययनों को नामित शीर्षकों में समूहित करती हैं। हर पंक्ति `{ id, programId, studyId, categoryName, sort }` है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/program/:programId` | Public | — | किसी प्रोग्राम की सभी श्रेणी पंक्तियाँ, `sort` के अनुसार। कोई `live` फ़िल्टर लागू नहीं होता |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | किसी प्रोग्राम में उपयोग किए गए अलग-अलग श्रेणी नाम, string की क्रमबद्ध सरणी के रूप में |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | किसी प्रोग्राम में एक श्रेणी की पंक्तियाँ, `sort` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | श्रेणी पंक्तियाँ बनाएँ या अपडेट करें (बैच)। हर `programId` और `studyId` चर्च का होना चाहिए, अन्यथा `404`। सहेजने के बाद, पहले आइटम में दी गई श्रेणी को उसके वर्तमान क्रम में 0 से फिर से गिना जाता है |
| DELETE | `/:id` | JWT | Lessons.Edit | एक श्रेणी पंक्ति हटाएँ। यदि वह मौजूद नहीं है या उसका प्रोग्राम चर्च का नहीं है तो `404` |

## पाठ (Lessons)

Base path: `/lessons`

नीचे "विस्तारित पाठ डेटा" का अर्थ है `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, जहाँ हर venue अपने `sections` रखता है, हर section अपने `roles`, और हर role अपने `actions`; bundles और add-ons अपनी `file` रखते हैं, और resources अपने `variants` और `assets` को फ़ाइलों के साथ रखते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/tree?providerId=` | Public | — | कैटलॉग नेस्टेड JSON के रूप में: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`। पाठों के नाम `name: title` होते हैं, पाठों में `bottomLine`, `verse`, `parentQuestion`, और `parentNote` भी होते हैं, और हर venue का `apiUrl` उसके `/venues/public/feed/:id` का पूरा URL है। अध्ययन और पाठ केवल live होते हैं। `providerId` के बिना प्रोग्राम वे live प्रोग्राम हैं जिनका provider live है; `providerId` के साथ उस provider के हर प्रोग्राम लौटते हैं और प्रोग्राम का `live` फ़्लैग नहीं जाँचा जाता |
| GET | `/public/actionTree?providerId=` | Public | — | वही ट्री actions तक नीचे ले जाकर: प्रोग्राम, अध्ययन, पाठ, venues, sections, फिर `{ id, name, actionType, roleName }` के रूप में `actions` (`name` action की सामग्री के पहले 50 अक्षर है)। जिन शाखाओं में actions नहीं हैं, वे छोड़ दी जाती हैं। `providerId` `/public/tree` जैसा व्यवहार करता है |
| GET | `/public/:id` | Public | — | एक live पाठ का विस्तारित पाठ डेटा। पाठ या उसका अध्ययन live न हो तो `404` |
| GET | `/public/ids?ids=` | Public | — | अल्पविराम से अलग ID के लिए live पाठ। `ids` आवश्यक है |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | तीन slugs से मिला विस्तारित पाठ डेटा। प्रोग्राम, अध्ययन या पाठ न हो या live न हो तो `{}` लौटाता है |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | वही खोज, `{ venues }` के रूप में, जिसमें हर venue feed प्रारूप में है (देखें `/venues/public/feed/:id`)। समाप्त हो चुके वीडियो लिंक पहले ताज़ा किए जाते हैं। कुछ live मेल न हो तो `{}` लौटाता है |
| GET | `/public/studies?ids=` | Public | — | अल्पविराम से अलग अध्ययन ID के लिए live पाठ, `sort` के अनुसार। `ids` न हो तो `[]` लौटाता है |
| GET | `/public/study/:studyId` | Public | — | एक अध्ययन में live पाठ, `sort` के अनुसार |
| GET | `/` | JWT | Lessons.Edit | चर्च के पाठ सूचीबद्ध करें, `sort` के अनुसार |
| GET | `/:id` | JWT | — | ID से चर्च का एक पाठ प्राप्त करें |
| GET | `/study/:studyId` | JWT | Lessons.Edit | एक अध्ययन में चर्च के पाठ, live हों या नहीं, `sort` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | पाठ बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`। `studyId`, या नई छवि के साथ भेजा गया मौजूदा `id`, चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | पाठ हटाएँ। यदि वह चर्च का नहीं है तो `404`; जब तक उसमें फ़ाइलें हैं, `{ errors }` के साथ `400`। `{ id }` लौटाता है |

### उदाहरण: सार्वजनिक कैटलॉग लोड करना

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Venues

Base path: `/venues`

Venues दो प्रारूप रखते हैं जिन्हें प्लेयर उपयोग करते हैं। **feed** (`/public/feed/:id`) फ़ाइलों के साथ पूरी शिक्षण स्क्रिप्ट है। **playlists** (`/playlist/:venueId`, `/playlistNew/:venueId`) केवल वही रखते हैं जो स्क्रीन पर चलता है: `Play` और `Add-on` actions, क्रम में।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/:id` | Public | — | एक venue, उसके `sections` के साथ, हर section में `roles`, और हर role में `actions`। venue न हो तो `404`। पाठ का `live` फ़्लैग नहीं जाँचा जाता |
| GET | `/public/lesson/:lessonId` | Public | — | किसी पाठ का हर venue, `sort` के अनुसार, उसी तरह नेस्टेड। पाठ का `live` फ़्लैग नहीं जाँचा जाता |
| GET | `/public/feed/:id` | Public | — | venue feed: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`। हर section `{ id, name, sort, materials, actions }` है और हर action `{ id, actionType, content, sort, roleId, role, files }`। action types छोटे अक्षरों में हैं, `Download` actions sections से बाहर छोड़ दिए जाते हैं, और `Add-on` actions को `play` के रूप में रिपोर्ट किया जाता है। venue न हो, या उसका पाठ या अध्ययन live न हो, तो `404` |
| GET | `/public/actions/:id` | Public | — | चुनने वालों के लिए सारांश: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`। `name` action की सामग्री के पहले 50 अक्षर है, `seconds` अनुमानित अवधि है, और बिना actions वाले sections छोड़ दिए जाते हैं। venue न हो तो `404` |
| GET | `/public/planItems/:id` | Public | — | venue सेवा-योजना आइटम के रूप में: `{ venueName, items }`, जिसमें एक `header` आइटम है और उसके `children` हर section के लिए एक `lessonSection` आइटम हैं, हर एक के अनुमानित `seconds` के साथ। venue न हो तो `404` |
| GET | `/public/images?ids=` | Public | — | अल्पविराम से अलग venue ID के लिए `[{ venueId, lessonImage }]`। `ids` न हो तो `[]` लौटाता है |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | section के अनुसार समूहित प्लेलिस्ट: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`। `resolution=1080` 1080p वीडियो लिंक चुनता है (अन्यथा 720p); `mode=web` वीडियो को फ़ाइल लिंक के बजाय `provider:videoId` संदर्भों के रूप में लौटाता है। लूप होने वाली फ़ाइलों और ज्ञात लंबाई न वाली फ़ाइलों के लिए `seconds: 3600`। venue न हो या उसका पाठ live न हो तो `404`। पाठ के लिए प्लेलिस्ट डाउनलोड दर्ज करता है, हर IP पते के लिए प्रतिदिन एक बार |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | वही सामग्री स्लाइड प्रारूप में: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, हर चलाने योग्य action के लिए एक message। वही पैरामीटर, `404` नियम और डाउनलोड लॉगिंग जो `/playlist/:venueId` पर हैं |
| GET | `/` | JWT | Lessons.Edit | चर्च के venues सूचीबद्ध करें, `sort` के अनुसार |
| GET | `/:id` | JWT | — | ID से चर्च का एक venue प्राप्त करें |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | एक पाठ के लिए चर्च के venues, `sort` के अनुसार |
| GET | `/names/classroom/:classroomId` | JWT | — | चर्च की किसी एक कक्षा में निर्धारित पाठों के अलग-अलग venue नाम, क्रमबद्ध string सरणी के रूप में |
| GET | `/timeline?venueIds=` | JWT | — | अल्पविराम से अलग venue ID के लिए टाइमलाइन कार्ड: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, जहाँ `slug` पाठ का `/program/study/lesson` पथ है। कॉलर के चर्च तक सीमित नहीं। `venueIds` न हो तो `[]` लौटाता है |
| POST | `/` | JWT | Lessons.Edit | venues बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, lessonId, name, sort }`। `lessonId` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | venue को उसके sections, उनके roles और उनके actions के साथ हटाएँ। `{}` लौटाता है |

## Sections

Base path: `/sections`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/venue/:venueId` | Public | — | एक venue के sections, `sort` के अनुसार |
| GET | `/public/lesson/:lessonId` | Public | — | एक पाठ के हर venue के sections, `sort` के अनुसार |
| GET | `/public/feed/:id` | Public | — | एक section feed प्रारूप में: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, जहाँ `section` में उसके actions और उनकी फ़ाइलें हैं। section न हो तो खाली बॉडी लौटाता है। section का पाठ, अध्ययन या प्रोग्राम live न हो तो `500` से विफल होता है |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | एक venue के लिए चर्च के sections, `sort` के अनुसार |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | एक section को उसके roles और actions के साथ दूसरे venue में कॉपी करें। यह एक लिखने वाला `GET` है। जब तक स्रोत section और गंतव्य venue दोनों चर्च के न हों, `{ errors }` के साथ `401`। `[]` लौटाता है |
| POST | `/` | JWT | Lessons.Edit | sections बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, lessonId, venueId, name, sort, materials }`। `venueId` या `lessonId` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | section को उसके roles और उनके actions के साथ हटाएँ। `{}` लौटाता है |

## Roles

Base path: `/roles`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | एक पाठ के हर section के roles, `sort` के अनुसार |
| GET | `/:id` | Public | — | ID से role प्राप्त करें। यह रूट बेनाम है और चर्च-सीमित नहीं, हालाँकि इसके पथ में `public` खंड नहीं है |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | एक section के लिए चर्च के roles, `sort` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | roles बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, lessonId, sectionId, name, sort }`। `sectionId` या `lessonId` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | role हटाएँ। उसके actions उसके साथ नहीं हटते। `{}` लौटाता है |

## Actions

Base path: `/actions`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | एक पाठ के हर action, `sort` के अनुसार |
| GET | `/public/feed/:id` | Public | — | एक action feed प्रारूप में: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, जहाँ `action` अपनी चलाने योग्य `files` रखता है। action, उसकी role या उसका section न हो तो खाली बॉडी लौटाता है। पाठ, अध्ययन या प्रोग्राम live न हो तो `500` से विफल होता है |
| GET | `/:id` | JWT | — | ID से action प्राप्त करें। न हो या किसी और चर्च का हो तो `404` |
| GET | `/role/:roleId` | JWT | Lessons.Edit | एक role के लिए चर्च के actions, `sort` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | actions बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`। `roleId`, `lessonId`, `resourceId`, `assetId`, या `externalVideoId` चर्च का न हो तो `404`। `addOnId` की जाँच नहीं होती, क्योंकि add-ons एक साझा कैटलॉग हैं |
| DELETE | `/:id` | JWT | Lessons.Edit | action हटाएँ। `{}` लौटाता है |

## Add-ons

Base path: `/addOns`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public` | Public | — | हर चर्च का हर add-on, `category` और फिर `name` के अनुसार। जिन add-ons के पास वीडियो है, उनमें उसका `seconds` भी होता है |
| GET | `/public/:id` | Public | — | एक add-on, उसके `video` (बाहरी वीडियो रिकॉर्ड), `seconds`, और जब हो तब `file` के साथ। add-on न हो तो खाली बॉडी लौटाता है |
| GET | `/` | JWT | Lessons.Edit | चर्च के add-ons सूचीबद्ध करें, `category` और फिर `name` के अनुसार |
| GET | `/:id` | JWT | — | ID से add-on प्राप्त करें। चर्च तक सीमित नहीं |
| POST | `/` | JWT | Lessons.Edit | add-ons बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, providerId, category, name, image, addOnType, fileId }`। नई छवि के साथ भेजा गया मौजूदा `id` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | add-on हटाएँ। `{}` लौटाता है |

## Year Plans

Base path: `/yearPlans`

year plan `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }` है। हर सप्ताह `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }` है। पढ़ते समय, खाली `programId`, `studyId`, `studyName`, `lessonName`, `venueId`, और `venueName` मान पाठ से भरे जाते हैं। खाली venue पाठ के venues में से चुना जाता है: वह पहला जिसका नाम `venuePreference` से मेल खाता है (नामों की अल्पविराम से अलग सूची, पहले पूरे मेल और फिर आंशिक मेल के रूप में आज़माई जाती है), या अन्यथा पाठ का पहला venue।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public` | Public | — | live year plans, उनके सप्ताहों सहित, `sort` और फिर `name` के अनुसार। नाम केवल live पाठों और अध्ययनों से भरे जाते हैं |
| GET | `/public/:id` | Public | — | एक live year plan, उसके सप्ताहों सहित। न हो या live न हो तो `404` |
| GET | `/` | JWT | Lessons.Edit | चर्च के year plans, उनके सप्ताहों सहित, live हों या नहीं |
| GET | `/:id` | JWT | Lessons.Edit | चर्च का एक year plan, उसके सप्ताहों सहित। चर्च का न हो तो `404` |
| POST | `/` | JWT | Lessons.Edit | year plans बनाएँ या अपडेट करें (बैच)। जब कोई आइटम `weeks` शामिल करता है, तो प्लान के मौजूदा सप्ताह हटाकर उस सूची से बदल दिए जाते हैं; उन्हें रखने के लिए `weeks` छोड़ दें। मौजूदा `id` चर्च का न हो तो `404` |
| DELETE | `/:id` | JWT | Lessons.Edit | year plan और उसके सप्ताह हटाएँ। `{}` लौटाता है |

## Providers

Base path: `/providers`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public` | Public | — | हर provider सूचीबद्ध करें। यहाँ provider का `live` फ़्लैग लागू नहीं होता |
| GET | `/public/:id` | Public | — | ID से provider प्राप्त करें। यहाँ provider का `live` फ़्लैग लागू नहीं होता |
| GET | `/stats` | Public | — | लाइब्रेरी के कुल: `{ providers, studies, lessons }`, जो सभी providers, live अध्ययन और live पाठ गिनता है |
| GET | `/` | JWT | — | चर्च के providers सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से चर्च का एक provider प्राप्त करें |
| POST | `/` | JWT | Lessons.Edit | providers बनाएँ या अपडेट करें (बैच)। केवल `name` संग्रहीत होता है; `live` इस रूट से सेट नहीं किया जा सकता |
| DELETE | `/:id` | JWT | Lessons.Edit | provider हटाएँ। `{}` लौटाता है |

## Search

Base path: `/search`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/export` | Public | — | एक समतल सरणी, जिसमें हर live प्रोग्राम (live provider वाला), हर live अध्ययन और हर live पाठ के लिए एक search दस्तावेज़ है, जो क्लाइंट-साइड search इंडेक्स बनाने के लिए है। हर दस्तावेज़: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`। `type` `program`, `study`, या `lesson` है, और `id` उसी से शुरू होता है (`lesson-...`)। `categories` अध्ययन की श्रेणी नामों को अल्पविराम से जोड़कर है |

## Bundles

Base path: `/bundles`

bundle किसी एक सामग्री आइटम (`contentType` और `contentId`, जैसे प्रोग्राम, अध्ययन या पाठ) से जुड़ता है और एक zip फ़ाइल के रूप में दिया जाता है। bundle सहेजने, या उसके भीतर कुछ बदलने पर उसे `pendingUpdate` चिह्नित किया जाता है; हर पाँच मिनट पर चलने वाला एक निर्धारित जॉब चिह्नित bundles का zip फिर से बनाता है। नीचे की queue रूट लेखक को अपने चर्च के लिए उस जॉब की जाँच करने और उसे आगे बढ़ाने देते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | ID से चर्च का एक bundle प्राप्त करें |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | दिए गए प्रोग्राम या अध्ययन से जुड़े चर्च के bundles, ताकि चुना जा सके कि resource कहाँ जाए। दोनों पैरामीटर पढ़े जाते हैं; केवल प्रोग्राम पर मेल करने के लिए `studyId=` खाली भेजें |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | एक सामग्री आइटम से जुड़े चर्च के bundles, `name` के अनुसार |
| GET | `/zip` | JWT | Lessons.Edit | निर्धारित जॉब की प्रतीक्षा करने के बजाय चर्च के अधिकतम पाँच चिह्नित bundles का zip अभी फिर से बनाएँ। `[]` लौटाता है |
| GET | `/queue/health` | JWT | Lessons.Edit | चर्च के लिए zip queue की स्थिति: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`। `status` `WARNING` होता है जब कोई चिह्नित bundle अटका हुआ गिना जाए (उसका `dateModified` गायब हो या एक घंटे से पुराना हो), `HIGH_LOAD` जब 10 से अधिक चिह्नित हों, अन्यथा `HEALTHY`। अधिकतम 50 चिह्नित bundles देखता है |
| POST | `/` | JWT | Lessons.Edit | bundles बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, contentType, contentId, name }`। हर सहेजे गए bundle को zip के लिए चिह्नित किया जाता है |
| POST | `/:id/rezip` | JWT | Lessons.Edit | चर्च के एक bundle को zip के लिए चिह्नित करें। `{ id, pendingUpdate: true }` लौटाता है |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | चर्च के अटके हुए bundles से `pendingUpdate` फ़्लैग हटाएँ (वही जाँच जो `/queue/health` की है, एक बार में अधिकतम 100), उन्हें zip किए बिना। `{ clearedCount, clearedBundleIds, timestamp }` लौटाता है |
| DELETE | `/:id` | JWT | Lessons.Edit | bundle को उसके resources, उनके variants और assets, और संग्रहीत फ़ाइलों के साथ हटाएँ। `{}` लौटाता है |

## Resources

Base path: `/resources`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | ID से चर्च का एक resource प्राप्त करें |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | एक सामग्री आइटम के लिए चर्च के bundles में resources, `name` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | resources बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, bundleId, name, category, loopVideo }`। `bundleId` चर्च का न हो तो `404`। किसी resource को अलग सामग्री के bundle में ले जाने पर उसकी संग्रहीत फ़ाइलें भी जाती हैं, और शामिल bundles zip के लिए चिह्नित होते हैं |
| DELETE | `/:id` | JWT | Lessons.Edit | resource को उसके variants, assets और उनकी संग्रहीत फ़ाइलों के साथ हटाएँ, और उसके bundle को zip के लिए चिह्नित करें। `{}` लौटाता है |

## Variants

Base path: `/variants`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | ID से चर्च का एक variant प्राप्त करें |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | एक सामग्री आइटम के हर resource के लिए चर्च के variants, `name` के अनुसार |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | एक resource के लिए चर्च के variants, `name` के अनुसार |
| GET | `/createWebms` | JWT | Lessons.Edit | रखरखाव। हर उस resource के लिए WEBM ट्रांसकोड शुरू करता है, किसी भी चर्च का, जिसका MP4 variant है और जिसका अभी तक कोई `WEBM` variant नहीं है। `{}` लौटाता है |
| POST | `/` | JWT | Lessons.Edit | variants बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`। `resourceId` चर्च का न हो तो `404`। bundle को zip के लिए चिह्नित करता है, और जब resource के पास MP4 हो और `WEBM` variant न हो, तो WEBM ट्रांसकोड शुरू करता है |
| DELETE | `/:id` | JWT | Lessons.Edit | variant और उसकी संग्रहीत फ़ाइल हटाएँ, और bundle को zip के लिए चिह्नित करें। `{}` लौटाता है |

## Assets

Base path: `/assets`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | ID से चर्च का एक asset प्राप्त करें |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | एक सामग्री आइटम के हर resource के लिए चर्च के assets, `sort` के अनुसार |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | एक resource के लिए चर्च के assets, `sort` के अनुसार |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | अल्पविराम से अलग resource ID के लिए चर्च के assets, `sort` के अनुसार। `resourceIds` आवश्यक है |
| POST | `/` | JWT | Lessons.Edit | assets बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, resourceId, fileId, name, sort }`। `resourceId` चर्च का न हो तो `404`। bundle को zip के लिए चिह्नित करता है |
| DELETE | `/:id` | JWT | Lessons.Edit | asset और उसकी संग्रहीत फ़ाइल हटाएँ, और bundle को zip के लिए चिह्नित करें। `{}` लौटाता है |

## Files

Base path: `/files`

फ़ाइल रिकॉर्ड `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }` है। `contentPath` फ़ाइल का URL है और सर्वर उसे सेट करता है। फ़ाइल जोड़ने के दो तरीके हैं: उसकी सामग्री `POST /` को सीधे (inline) भेजें, या `postUrl` रूट में से किसी एक से अपलोड लक्ष्य माँगें, सीधे स्टोरेज पर अपलोड करें, और फिर रिकॉर्ड को `fileContents` के बिना `POST /` करें।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/` | JWT | — | चर्च के फ़ाइल रिकॉर्ड सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से चर्च का एक फ़ाइल रिकॉर्ड प्राप्त करें |
| GET | `/cleanup` | JWT | Lessons.Edit | रखरखाव। चर्च के वे फ़ाइल रिकॉर्ड हटाता है जिन्हें कोई bundle, asset या variant इंगित नहीं करता, फिर चर्च के फ़ाइल फ़ोल्डरों में वे संग्रहीत ऑब्जेक्ट हटाता है जिन्हें कोई बचा हुआ रिकॉर्ड इंगित नहीं करता। `{ paths }` लौटाता है, यानी हटाए गए स्टोरेज पथ |
| POST | `/` | JWT | Lessons.Edit | फ़ाइल रिकॉर्ड बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`। `resourceId` के साथ फ़ाइल उस resource के अंतर्गत दर्ज होती है; अन्यथा `contentType` और `contentId` के अंतर्गत, जो चर्च की स्वामित्व वाली सामग्री का नाम होना चाहिए (`program`, `study`, `lesson`, या `addOn`), अन्यथा कॉल `401` लौटाती है। `fileContents` एक वैकल्पिक base64 data URL है जो स्टोरेज में लिखा जाता है |
| POST | `/postUrl` | JWT | Lessons.Edit | किसी resource से संबंधित फ़ाइल के लिए presigned अपलोड लक्ष्य प्राप्त करें। बॉडी: `{ resourceId, fileName }`। `{ url, fields, key }` लौटाता है, जो एक घंटे के लिए वैध है, या जब सेवा फ़ाइलें स्थानीय डिस्क पर रखती है तो `{}` |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | वही, उस फ़ाइल के लिए जो सीधे किसी सामग्री आइटम से जुड़ी है। बॉडी: `{ fileName }`। सामग्री चर्च की न हो तो `401` |
| DELETE | `/:id` | JWT | Lessons.Edit | फ़ाइल रिकॉर्ड हटाएँ। संग्रहीत ऑब्जेक्ट इस रूट से नहीं हटता। `{}` लौटाता है |

## बाहरी वीडियो (External Videos)

Base path: `/externalVideos`

बाहरी वीडियो `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }` है। play और download लिंक वीडियो provider से आते हैं और समाप्त हो जाते हैं, इसलिए सार्वजनिक रूट `downloadsExpire` बीत जाने पर उन्हें ताज़ा करते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/:id` | Public | — | ID से बाहरी वीडियो प्राप्त करें, ताज़ा किए गए लिंकों के साथ। न हो तो `404` |
| GET | `/download/:id` | Public | — | वीडियो के 1080p डाउनलोड लिंक पर रीडायरेक्ट करें, या 1080p न होने पर 720p लिंक पर। वीडियो न हो, या उसका कोई भी लिंक न हो, तो `404`। फ़ीड वीडियो डाउनलोड के लिए यही URL उपयोग करते हैं |
| GET | `/:id` | JWT | Lessons.Edit | ID से चर्च का एक बाहरी वीडियो प्राप्त करें |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | एक सामग्री आइटम के लिए चर्च के बाहरी वीडियो, `name` के अनुसार |
| POST | `/` | JWT | Lessons.Edit | बाहरी वीडियो बनाएँ या अपडेट करें (बैच)। `contentType` और `contentId` को चर्च की स्वामित्व वाली सामग्री का नाम होना चाहिए (`program`, `study`, `lesson`, या `addOn`), अन्यथा `404`। जब `videoId` सेट हो, तो अवधि, play और download लिंक, और thumbnail वीडियो provider से लोड होते हैं और भेजे गए मानों को बदल देते हैं |
| DELETE | `/:id` | JWT | Lessons.Edit | बाहरी वीडियो हटाएँ। `{}` लौटाता है |

## Add-on Playlists

Base path: `/addOnPlaylists`

add-ons की एक नामित सूची: `{ id, providerId, name }`। स्रोत इन रूट को, और नीचे के playlist item रूट को, वर्तमान में उपयोग में न होने के रूप में चिह्नित करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | — | ID से add-on playlist प्राप्त करें। चर्च तक सीमित नहीं |
| POST | `/` | JWT | Lessons.Edit | add-on playlists बनाएँ या अपडेट करें (बैच) |
| DELETE | `/:id` | JWT | Lessons.Edit | add-on playlist हटाएँ। `{}` लौटाता है |

## Add-on Playlist Items

Base path: `/addOnPlaylistItems`

किसी playlist में एक add-on का स्थान: `{ id, playlistId, addOnId, sort }`।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | JWT | — | ID से add-on playlist item प्राप्त करें। चर्च तक सीमित नहीं |
| POST | `/` | JWT | Lessons.Edit | add-on playlist items बनाएँ या अपडेट करें (बैच) |
| DELETE | `/:id` | JWT | Lessons.Edit | add-on playlist item हटाएँ। `{}` लौटाता है |

## डाउनलोड (Downloads)

Base path: `/downloads`

डाउनलोड लॉग, जो प्रकाशक के आँकड़ों के पीछे है। playlist रूट भी इसमें लिखते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| POST | `/` | Public | — | डाउनलोड दर्ज करें (बैच)। हर आइटम: `{ lessonId, fileId, fileName }`। टोकन वैकल्पिक है: भेजा जाए तो चर्च और उपयोगकर्ता उसी से आते हैं; अन्यथा डाउनलोड बिना चर्च या उपयोगकर्ता के दर्ज होता है। IP पता और तारीख सर्वर सेट करता है। जब चर्च हो, तो उसके डाउनलोड कुल उन मार्केटिंग सिस्टम को भी भेजे जाते हैं जिनसे सेवा कॉन्फ़िगर है |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | वे अलग-अलग चर्च जिन्होंने तारीख सीमा में किसी प्रोग्राम से डाउनलोड किया, `[{ churchId }]` के रूप में। प्रोग्राम कॉलर के चर्च का न हो तो `{ errors }` के साथ `401`। दोनों तारीखें आवश्यक हैं और `endDate` समावेशी है |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | प्रोग्राम के लिए स्थान के अनुसार डाउनलोड गणना: `[{ lat, lon, city, state, country, totalDownloads }]`। केवल वे डाउनलोड गिने जाते हैं जिनका IP पता भौगोलिक रूप से पहचाना जा चुका है। वही पहुँच नियम और तारीख पैरामीटर |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | प्रोग्राम के लिए अध्ययन के अनुसार डाउनलोड: `[{ id, studyName, downloadCount }]`, जहाँ `downloadCount` अलग-अलग IP पतों की संख्या है। वही पहुँच नियम और तारीख पैरामीटर |

## कक्षाएँ (Classrooms)

Base path: `/classrooms`

कक्षा `{ id, name, recentGroupId, upcomingGroupId }` है। दोनों समूह ID मुख्य API के समूह ID हैं; `GET /person` उन्हें कॉलर के समूहों से मिलाता है।

नीचे "वर्तमान शेड्यूल" का अर्थ है कक्षा का सबसे प्रारंभिक शेड्यूल जिसकी तारीख `date` से एक दिन पहले से बाद की है, यानी आज का पाठ या अगला आने वाला पाठ। `date` एक निश्चित UTC-6 ऑफ़सेट पर वर्तमान समय डिफ़ॉल्ट होता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id` | Public | — | ID से कक्षा प्राप्त करें। यह रूट बेनाम है और चर्च-सीमित नहीं, हालाँकि इसके पथ में `public` खंड नहीं है |
| GET | `/public/church/:churchId` | Public | — | किसी चर्च की कक्षाएँ, `name` के अनुसार |
| GET | `/public/tree/:churchId` | Public | — | किसी चर्च की कक्षाएँ प्लेयर मेनू के रूप में: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`। हर `apiUrl` उस कक्षा के `/playlistNew/:classroomId` का production URL है |
| GET | `/player/:churchId?classrooms=` | Public | — | वही मेनू, `description` के बिना, वैकल्पिक रूप से `classrooms` में दी गई अल्पविराम से अलग कक्षा ID तक सीमित |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | कक्षा के वर्तमान शेड्यूल की प्लेलिस्ट, `/venues/playlist/:venueId` के section प्रारूप में (फ़ाइलों में `thumbnail` नहीं), शेड्यूल करने वाले चर्च की customizations लागू करके (हटाए गए आइटम छोड़े गए, कस्टम क्रम उपयोग किया गया)। जो शेड्यूल किसी बाहरी provider की ओर संकेत करता है, वह उस provider के feed से बनता है। `resolution=1080` 1080p वीडियो लिंक चुनता है। कुछ भी निर्धारित न हो तो `{ error }` के साथ `404`। चर्च के लिए प्लेलिस्ट डाउनलोड दर्ज करता है, हर IP पते के लिए प्रतिदिन एक बार |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | `/venues/playlistNew/:venueId` के स्लाइड प्रारूप में वही। कुछ निर्धारित न हो तो `{ error }` के साथ `404`। यह रूट बाहरी provider की ओर संकेत करने वाले शेड्यूल नहीं संभालता: venue खोज `500` से विफल होती है |
| GET | `/` | JWT | — | चर्च की कक्षाएँ सूचीबद्ध करें, `name` के अनुसार |
| GET | `/person` | JWT | — | चर्च की वे कक्षाएँ जिनका `recentGroupId` या `upcomingGroupId` कॉलर के समूहों (टोकन से) में से एक है। कॉलर किसी समूह में न हो तो `[]` लौटाता है |
| POST | `/` | JWT | Schedules.Edit | कक्षाएँ बनाएँ या अपडेट करें (बैच) |
| DELETE | `/:id` | JWT | Schedules.Edit | कक्षा हटाएँ। उसके शेड्यूल उसके साथ नहीं हटते। `{}` लौटाता है |

## शेड्यूल (Schedules)

Base path: `/schedules`

शेड्यूल `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }` है। `scheduledDate` बिना समय की तारीख के रूप में संग्रहीत होती है। बाहरी provider के पाठ के लिए, `externalProviderId`, `programId`, `studyId`, `lessonId`, और `venueId` उस provider के ID रखते हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | एक कक्षा के हर शेड्यूल, `scheduledDate` के अनुसार |
| GET | `/:id` | JWT | — | ID से शेड्यूल प्राप्त करें। न हो या किसी और चर्च का हो तो `404` |
| GET | `/classroom/:classroomId` | JWT | — | एक कक्षा के लिए चर्च के शेड्यूल, `scheduledDate` के अनुसार |
| POST | `/` | JWT | Schedules.Edit | शेड्यूल बनाएँ या अपडेट करें (बैच)। किसी `classroomId` का चर्च की कक्षाओं में न होना `404` है। `venueId` की जाँच नहीं होती, क्योंकि कक्षाएँ दूसरे चर्चों द्वारा प्रकाशित पाठ शेड्यूल करती हैं |
| DELETE | `/:id` | JWT | Schedules.Edit | शेड्यूल हटाएँ। `{}` लौटाता है |

## Customizations

Base path: `/customizations`

customization `{ id, venueId, classroomId, contentType, contentId, action, actionContent }` है। `contentId` venue में किसी section, role या action का ID है। प्लेलिस्ट रूट दो `action` मान पढ़ते हैं: `remove` उस आइटम को हटा देता है, और `sort` प्रकाशक के क्रम संख्या के बजाय `actionContent` को क्रम संख्या के रूप में उपयोग करता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | किसी venue के लिए चर्च की customizations। `classroomId` के साथ, केवल वे पंक्तियाँ जिनमें कोई कक्षा नहीं, साथ में उस कक्षा की पंक्तियाँ |
| GET | `/:id` | JWT | — | ID से चर्च की एक customization प्राप्त करें |
| GET | `/venue/:venueId?classroomId=` | JWT | — | किसी venue के लिए चर्च की customizations, उसी वैकल्पिक `classroomId` फ़िल्टर के साथ |
| POST | `/` | JWT | Schedules.Edit | customizations बनाएँ या अपडेट करें (बैच) |
| DELETE | `/:id` | JWT | Schedules.Edit | customization हटाएँ। `{}` लौटाता है |

## बाहरी providers (External Providers)

Base path: `/externalProviders`

बाहरी provider `{ id, name, apiUrl }` है: एक तृतीय-पक्ष पाठ कैटलॉग जिसे कोई चर्च पंजीकृत कर चुका है। `apiUrl` को `GET /lessons/public/tree` के प्रारूप में कैटलॉग लौटाना होगा (प्रोग्राम, अध्ययन, पाठ, venues), और हर venue का अपना `apiUrl` `GET /venues/public/feed/:id` के प्रारूप में venue feed लौटाना होगा। नीचे के सार्वजनिक रूट उन URLs को कॉलर की ओर से लाते हैं। provider URLs एक सार्वजनिक होस्ट नाम पर `https` होने चाहिए (कोई IP पता या निजी होस्ट नहीं), venue feed provider के अपने होस्ट पर (या `lessons.church` पर) होना चाहिए, रीडायरेक्ट का पालन नहीं किया जाता, और हर फ़ेच 10 सेकंड पर समय-सीमा पार करता है। अज्ञात provider ID, विफल फ़ेच, या कैटलॉग में न मिलने वाला venue `500` देता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/:id/lessons` | Public | — | provider का कैटलॉग, उसके `apiUrl` से लाया गया और जैसा है वैसा लौटाया गया |
| GET | `/:id/venue/:venueId` | Public | — | एक venue का feed, जो कैटलॉग में कहीं भी ID से मिला हो। जब feed उन्हें खाली छोड़ता है, तो `bottomLine`, `verse`, `parentQuestion`, और `parentNote` कैटलॉग के पाठ से भरे जाते हैं |
| GET | `/:id/venue/:venueId/actions` | Public | — | वह venue actions सारांश के रूप में, `/venues/public/actions/:id` के प्रारूप में |
| GET | `/:id/venue/:venueId/planItems` | Public | — | वह venue सेवा-योजना आइटम के रूप में, `/venues/public/planItems/:id` के प्रारूप में |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | वह venue प्लेलिस्ट के रूप में: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`। केवल `play` actions शामिल होते हैं। venue को कैटलॉग में चार ID का पीछा करके खोजा जाता है |
| GET | `/` | JWT | — | चर्च के बाहरी providers सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से चर्च का एक बाहरी provider प्राप्त करें |
| POST | `/` | JWT | Schedules.Edit | बाहरी providers बनाएँ या अपडेट करें (बैच)। हर आइटम: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | बाहरी provider हटाएँ। `{}` लौटाता है |

## आंतरिक और रखरखाव (Internal and Maintenance)

ये रूट क्लाइंट ऐप्स के बजाय संचालन के लिए मौजूद हैं। इनमें से कोई भी साझा secret से सुरक्षित नहीं है, इसलिए **Auth** और **Permission** कॉलम ही इनकी पूरी सुरक्षा हैं। जो रखरखाव रूट किसी संसाधन से संबंधित हैं, वे उसी के साथ सूचीबद्ध हैं: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup`, और `GET /variants/createWebms`।

### स्वास्थ्य (Health)

Base path: `/`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/` | Public | — | सेवा बैनर: `{ name, version, status, timestamp }`। डेटाबेस को नहीं छूता |
| GET | `/favicon.ico` | Public | — | हमेशा बिना बॉडी के `204` देता है |
| GET | `/health` | Public | — | स्वास्थ्य जाँच। एक साधारण डेटाबेस क्वेरी चलाता है और `{ status, environment, modules: { loaded }, timestamp }` लौटाता है। HTTP स्थिति हमेशा `200` होती है; क्वेरी काम करे तो `status` `healthy` होता है और न करे तो `degraded`, इसलिए स्थिति कोड के बजाय बॉडी पढ़ें |

### Transcode Pingback

Base path: `/pingback`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| POST | `/` | Public | — | कुछ नहीं करता। हैंडलर खाली है: यह कोई भी बॉडी स्वीकार करता है, कोई काम नहीं करता, और कोई डेटा नहीं लौटाता। वीडियो ट्रांसकोड के परिणाम इस रूट के माध्यम से नहीं, बल्कि एक अलग बैकग्राउंड फ़ंक्शन द्वारा संभाली गई सूचना घटनाओं के रूप में सेवा तक पहुँचते हैं |

### IP विवरण (IP Details)

Base path: `/ipDetails`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | माँग पर IP भौगोलिक स्थान बैकफ़िल चलाता है। अभी तक स्थान न रखने वाले अधिकतम 10 डाउनलोड IP पते एक बाहरी भौगोलिक स्थान सेवा से खोजता है और शहर, क्षेत्र, देश, निर्देशांक, और ISP संग्रहीत करता है जिन्हें `GET /downloads/:programId/geo` रिपोर्ट करता है। सभी चर्चों पर काम करता है, कोई बॉडी नहीं लेता, और जब कोई geolocation key कॉन्फ़िगर न हो तो कुछ नहीं करता। `{}` लौटाता है |

### Temp

Base path: `/temp`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/venue/:venueId` | Public | — | एक समतल venue निर्यात, जो उस controller में रखा गया है जिसे स्रोत `TempController` कहता है: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`। `Download` actions छोड़ दिए जाते हैं और केवल `Play` actions में `files` होती हैं। इसमें not-found की हैंडलिंग नहीं है: कोई अज्ञात venue, या जिसका पाठ, अध्ययन या प्रोग्राम live न हो, `500` से विफल होता है। `/venues/public/feed/:id` वही क्षेत्र कवर करता है, पर उसके बजाय 404 लौटाता है |

## संबंधित पृष्ठ

- [Endpoint Reference](./index.md) — अनुरोध संबंधी परंपराएँ और मुख्य API के मॉड्यूल
- [Authentication & Permissions](./authentication.md) — लॉगिन प्रवाह और यह सेवा जो JWT स्वीकार करती है
- [MCP Server](../mcp.md) — `/lessons/...` पथ इस सेवा तक कैसे भेजे जाते हैं
- [LessonsApp](../../web-apps/lessons-app.md) — Lessons.church वेब ऐप जो ये रूट कॉल करता है
