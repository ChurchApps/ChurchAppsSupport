---
title: "Commons एंडपॉइंट"
description: "WorshipCommons के पीछे हर Commons API रूट देखें: गीत और संपत्तियाँ ब्राउज़ करें, समीक्षा के लिए काम जमा करें, रिपोर्ट दर्ज करें, और समीक्षा कतार का मॉडरेशन करें।"
---

# Commons एंडपॉइंट

<div class="article-intro">

Commons मॉड्यूल [WorshipCommons](https://worshipcommons.org) का बैकएंड है, जो गीतों और अन्य उपासना संपत्तियों की एक साझा लाइब्रेरी है। यह सार्वजनिक कैटलॉग, हर उपयोगकर्ता की सहेजी गई लाइब्रेरी और लेखक पृष्ठ, जमा करने और समीक्षा करने का प्रवाह, प्रकाशित सामग्री के बारे में रिपोर्ट, और मॉडरेशन उपकरण उपलब्ध कराता है।

</div>

**Base path:** `/commons`

## प्रमाणीकरण और पहुँच {#authentication-and-access}

Commons अन्य मॉड्यूल से तीन तरीकों से अलग काम करता है।

**लाइब्रेरी किसी चर्च से सीमित नहीं है।** सभी एक ही कैटलॉग देखते हैं। रिकॉर्ड उस उपयोगकर्ता के हैं जिसने उन्हें प्रकाशित या जमा किया (टोकन में उपयोगकर्ता `id`), टोकन के `churchId` के नहीं, इसलिए कोई भी वैध ChurchApps टोकन कॉलर की पहचान करता है। Commons ID 11 अक्षरों की स्ट्रिंग हैं, UUID नहीं।

**बेनाम पहुँच हर रूट पर तय होती है।** इस पृष्ठ की तालिकाओं में:

- **Public** का अर्थ है कि टोकन की आवश्यकता नहीं। जहाँ विवरण कहता है कि टोकन वैकल्पिक है, वहाँ उसे भेजने से उस कॉलर के लिए अतिरिक्त डेटा जुड़ता है।
- **JWT** का अर्थ है कि साइन-इन किया हुआ उपयोगकर्ता आवश्यक है। टोकन न होने या अमान्य होने पर `401` मिलता है।

**संचालन चर्च की अनुमति नहीं है।** Permission कॉलम में ये मान उपयोग होते हैं:

| Permission | कौन पास होता है |
|------------|------------|
| — | Public रूट पर कोई भी, JWT रूट पर कोई भी साइन-इन उपयोगकर्ता |
| Asset publisher | संपत्ति का प्राथमिक प्रकाशक या उसका कोई सह-प्रकाशक। बाकी सभी को `404` |
| Submitter or reviewer | जिस उपयोगकर्ता ने जमा किया, या कोई reviewer। बाकी सभी को `404` |
| Reviewer | सर्वर एडमिन या एक music editor। बाकी सभी को `401` |
| Server.Admin | केवल सर्वर एडमिन। music editor को `{ errors: ["Server admin required"] }` के साथ `403`, और बाकी सभी को `401` |

- **Server admin** वह `Server.Admin` अनुमति है (देखें [Authentication & Permissions](./authentication.md#server-admin)), जो सर्वर चलाने वाले लोगों के पास होती है: होस्टेड API पर ChurchApps स्टाफ़। यह किसी चर्च की अपनी एडमिन भूमिका नहीं है, और कोई चर्च Commons की कोई अनुमति नहीं दे सकता। जाँच JWT के भीतर की अनुमति-सूची पढ़ती है, इसलिए टोकन चर्च-सीमित होना चाहिए और उसमें `Server.Admin` होना चाहिए, जैसा B1Admin उपयोग करता है। WorshipCommons साइट उपयोगकर्ताओं को उपयोगकर्ता-स्तर पर साइन इन करती है, और उस टोकन में कोई चर्च अनुमति नहीं होती। उसके साथ सर्वर एडमिन एक साधारण उपयोगकर्ता माना जाता है, दो अपवादों के साथ जो इसके बजाय सदस्यता में अनुमति देखते हैं: `GET /commons/admin/status` `admin: true` लौटाता है, और `POST /commons/songs/:id/abc` व `POST /commons/submissions/:id/submit` उन गीतों के लिए reviewer छूट लागू करते हैं जो community edits के लिए बंद हैं।
- **Music editor** वह उपयोगकर्ता है जिसका id या ईमेल सर्वर की `COMMONS_MUSIC_EDITORS` सेटिंग में सूचीबद्ध है। Music editors समीक्षा कतार पर काम कर सकते हैं और listen gate दर्ज कर सकते हैं, पर ऐसी स्वीकृति जो अधिकार बदलती है, उसके लिए सर्वर एडमिन चाहिए: किसी नई संपत्ति का पहला प्रकाशन, `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer`, या `detail.masterLicense` में बदलाव, या कोई जोड़ा गया demo, stems, master, या accompaniment रिकॉर्डिंग।
- **Reviewer** इन दोनों में से कोई भी हो सकता है।

Validation त्रुटियाँ सादे string के साथ `{ errors: ["message"] }` के रूप में लौटती हैं। कई not-found और not-allowed प्रतिक्रियाएँ स्थिति कोड के साथ खाली ऑब्जेक्ट होती हैं।

## गीत (Songs)

Base path: `/commons/songs`

एसेट तालिकाओं पर गीत-आकार के दृश्य, जिनका उपयोग WorshipCommons साइट और B1Admin में गीत खोज करते हैं। `GET /library`, दोनों `/:id/library` रूट, `POST /:id/abc`, और `POST /` नए [Assets](#assets) और [Submissions](#submissions) रूट पर shims हैं, उन क्लाइंट्स के लिए रखे गए जो उनसे पहले के हैं।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | प्रकाशित गीत सूचीबद्ध करें, सबसे लोकप्रिय पहले। `sundayReady=true` केवल Sunday-ready गीत रखता है और `confidence` को ओवरराइड करता है (एक सटीक confidence स्तर); `language` एक सटीक भाषा नाम है जैसे `English`; `q` title, पहली पंक्ति, या लेखक पर बिना केस-भेद का मिलान है। पंक्तियाँ संक्षिप्त हैं: खाली फ़ील्ड छोड़ दिए जाते हैं, और फ़ाइलें flags (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) और URL के बजाय `packageDir` के रूप में दिखती हैं |
| GET | `/lyric-index` | Public | — | प्रकाशित हर गीत के बोल खोज के लिए क्लाइंट-साइड पर: `[{ id, lyrics }]`, जिनमें से कॉर्ड, निर्देश और सेक्शन लेबल हटा दिए गए हैं। 5 मिनट तक कैश होता है |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | जमा करने से पहले डुप्लिकेट जाँच: अधिकतम 5 प्रकाशित गीत जिनका title या पहली गाई जाने वाली पंक्ति मेल खाती है, `[{ id, title, writer }]` के रूप में। मेल खाने वाला `writer` केवल किसी हिट को ऊपर रैंक करता है। `title` और `firstLine` दोनों खाली हों तो `[]` लौटाता है |
| GET | `/mine` | JWT | — | वे गीत जो कॉलर प्रकाशित करता है (प्राथमिक या सह-प्रकाशक के रूप में), किसी भी स्थिति में, सबसे नया पहले, हर एक के साथ `status` और `fileUrls` |
| GET | `/library` | JWT | — | कॉलर के सहेजे गए गीत (केवल प्रकाशित), सबसे हाल में सहेजे गए पहले। `GET /commons/assets/saved` का गीत-आकार का दृश्य |
| GET | `/:id` | Public | — | एक प्रकाशित गीत: उसके फ़ील्ड और ChordPro पाठ, `fileUrls` (फ़ाइल भूमिका से सार्वजनिक URL), अधिकार (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors`, और listen-gate फ़ील्ड। गीत न हो या प्रकाशित न हो तो `404` |
| GET | `/:id/page` | Public | — | गीत पृष्ठ के लिए एक ही कॉल में सब कुछ: `{ song, history, family, similar }`। `song` `GET /:id` का payload है, `history` स्वीकृत-जमा समयरेखा है, `family` `parentSongId` से जुड़े मूल, सहोदर और उपगीत हैं, और `similar` उसी भाषा के अधिकतम 6 गीत हैं, हर एक के साथ एक-वाक्य का `reason`। प्रकाशित न हो तो `404` |
| GET | `/:id/chordpro` | Public | — | एक प्रकाशित गीत को ChordPro पाठ फ़ाइल (शीर्षक पर नामित `.cho` attachment) के रूप में डाउनलोड करें। इसे एक डाउनलोड गिना जाता है, हर IP पते के लिए प्रतिदिन अधिकतम एक। प्रकाशित न हो तो `404` |
| GET | `/:id/lyrics` | Public | — | एक प्रकाशित गीत के बोल, बिना जीवाओं के, `.txt` attachment के रूप में डाउनलोड करें। इसे उसी तरह डाउनलोड गिना जाता है। प्रकाशित न हो तो `404` |
| POST | `/` | JWT | — | एक कॉल में गीत जमा करना (shim)। बॉडी: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, जहाँ `files` में `demoAudio`, `sheetPdf`, और `stemsZip` हो सकते हैं, हर एक `{ name, contentType, base64 }` के रूप में। `language` डिफ़ॉल्ट रूप से `English` और `license` `WC` है। एक draft जमा बनाता है, फ़ाइलें संग्रहीत करता है, और उसे समीक्षा के लिए भेजता है; विफल होने पर draft हटा दिया जाता है। `{ id, submissionId, title, status: "pending" }` लौटाता है। `title`, `chordPro`, या `certified` गायब हो या validation विफल हो तो `400`; `POST /commons/submissions/:id/submit` की तरह `409` और `429` |
| POST | `/:id/library` | JWT | — | एक प्रकाशित गीत को कॉलर की लाइब्रेरी में सहेजें (`PUT /commons/assets/:id/saved` के लिए shim)। `{ inLibrary: true }` लौटाता है। ID प्रकाशित गीत न हो तो `404` |
| POST | `/:id/abc` | JWT | — | एक प्रकाशित गीत की धुन का ABC लिप्यंतरण प्रस्तावित करें। बॉडी: `{ abc }` (पाठ, आवश्यक, अधिकतम 100,000 अक्षर; अन्यथा `400`)। `tune.abc` वाली एक `additionalFile` submission बनाता है और उसे जमा करता है, जो जमा ID के साथ `{ id, status: "pending" }` लौटाती है। जब गीत का लाइसेंस सभी बदलावों को उसके लेखक के पास रखता है और कॉलर न उसका प्रकाशक है न reviewer, तो `403`; ID प्रकाशित गीत न हो तो `404`; `POST /commons/submissions/:id/submit` की तरह `409` और `429` |
| DELETE | `/:id/library` | JWT | — | कॉलर की लाइब्रेरी से एक गीत हटाएँ। `{ inLibrary: false }` लौटाता है। ID प्रकाशित गीत न हो तो `404` |

## संपत्तियाँ (Assets) {#assets}

Base path: `/commons/assets`

एसेट किसी भी प्रकार की एक लाइब्रेरी वस्तु का सार्वजनिक रिकॉर्ड है; गीत एक ऐसी एसेट है जिसमें अतिरिक्त गीत फ़ील्ड हैं। एसेट का `status` `pending` (कभी प्रकाशित नहीं), `published`, `unpublished`, या `removed` होता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | प्रकाशित एसेट खोजें। `tags` अल्पविराम से अलग है और हर टैग मेल खाना चाहिए; `q` नाम या विवरण से मेल खाता है; `featured=true` featured एसेट रखता है; `sort` `downloads`, `saves`, या `featured` है (डिफ़ॉल्ट: सबसे नई प्रकाशित पहले); `pageSize` डिफ़ॉल्ट 50 है (अधिकतम 200)। `{ assets, total, page, pageSize }` लौटाता है। हर एसेट के साथ `publisherName`, `files` (हर एक `role` के साथ), और `fileUrls` (फ़ाइल भूमिका से सार्वजनिक URL) होते हैं |
| GET | `/saved` | JWT | — | कॉलर की सहेजी गई एसेट (केवल प्रकाशित), सबसे हाल में सहेजी गई पहले, खोज परिणामों के समान प्रारूप में |
| GET | `/mine` | JWT | — | वे एसेट जो कॉलर प्रकाशित करता है (प्राथमिक या सह-प्रकाशक के रूप में), किसी भी स्थिति में, सबसे नई पहले, हर एक के साथ `hasPendingSubmission` |
| GET | `/:id` | Public | — | `version` (स्वीकृत जमा की संख्या), `hasPendingSubmission`, और गीत के लिए `detail` में गीत फ़ील्ड के साथ एक एसेट। टोकन वैकल्पिक है: इसके साथ प्रतिक्रिया `mySaved` जोड़ती है, और एसेट के प्रकाशक और Server.Admin इसे `pending` या `unpublished` होने पर भी पढ़ सकते हैं (बाकी सभी को 404)। `removed` एसेट `{ removedReason }` के साथ 410 लौटाती है |
| GET | `/:id/history` | Public | — | एसेट की स्वीकृत-जमा समयरेखा, सबसे पुरानी पहले: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`। एसेट न हो या अब भी `pending` हो तो `404` |
| GET | `/:id/editable` | JWT | — | संपादन शुरू करने के लिए स्नैपशॉट, submission `payload` के प्रारूप में: `{ name, description, tags, language, license, detail }`। `pending` या `removed` एसेट के लिए `404`; `unpublished` एसेट केवल उसके प्रकाशकों और reviewers को लौटाई जाती है |
| POST | `/:id/download` | Public | — | एक डाउनलोड गिनें (हर IP पते के लिए प्रतिदिन अधिकतम एक) और `{ url, downloadCount }` लौटाएँ, जहाँ `url` एसेट की `content` फ़ाइल का सार्वजनिक URL है। जिस एसेट में `content` फ़ाइल नहीं है, वह केवल `{ downloadCount }` लौटाती है। प्रकाशित न हो तो `404` |
| POST | `/:id/files/:name/download` | Public | — | उसी तरह डाउनलोड गिनें और एक live फ़ाइल के लिए `{ url, downloadCount }` लौटाएँ। `:name` संग्रहीत फ़ाइल नाम है (स्लैश को URL-encode करें) या केवल उसका base name। एसेट प्रकाशित न हो या ऐसी फ़ाइल न हो तो `404` |
| POST | `/:id/unpublish` | JWT | Asset publisher | कॉलर की अपनी एसेट छिपाएँ: `published` बदलकर `unpublished` होता है, फ़ाइलें और इतिहास रखे जाते हैं। `{ status: "unpublished" }` लौटाता है। एसेट न हो या कॉलर उसका प्रकाशक न हो तो `404`; वह `published` न हो तो `400` |
| POST | `/:id/republish` | JWT | Asset publisher | कॉलर की अपनी एसेट वापस प्रकाशित करें: `unpublished` बदलकर `published` होता है। `{ status: "published" }` लौटाता है। `404` और `400` unpublish जैसे ही हैं |
| PUT | `/:id/saved` | JWT | — | कॉलर के लिए एक प्रकाशित एसेट सहेजें या हटाएँ। बॉडी: `{ saved }` (boolean)। `{ saved }` लौटाता है। प्रकाशित न हो तो `404` |

## लेखक (Authors)

Base path: `/commons/authors`

लेखक एक लेखक का सार्वजनिक पृष्ठ है। उपयोगकर्ता अपने खाते से जुड़ा पृष्ठ संपादित कर सकता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/mine` | JWT | — | कॉलर से जुड़ा लेखक पृष्ठ: `{ id, name, bio, portraitUrl, links, supportLinks }`। कॉलर के पास कोई न हो तो `{}` लौटाता है |
| GET | `/by-name?name=` | Public | — | ठीक उसी नाम वाला लेखक पेज, `/mine` के समान आकार में। कोई न हो तो `{}` लौटाता है |
| GET | `/:id` | Public | — | एक लेखक पृष्ठ, साथ में `songs`, लेखक के प्रकाशित गीत `[{ id, title, year, language, license }]` के रूप में। लेखक न हो तो `404` |
| PUT | `/mine` | JWT | — | कॉलर का `bio` और `links` बदलें। बॉडी: `{ bio, links, supportLinks }`; `bio` अधिकतम 2,000 अक्षर है, और `links` व `supportLinks` `http` या `https` URL वाली अधिकतम 5 `{ label, url }` प्रविष्टियों की सूचियाँ हैं। संग्रहीत को रखने के लिए `supportLinks` छोड़ दें। सहेजा गया पृष्ठ लौटाता है। validation त्रुटि पर `400`; कॉलर से कोई लेखक पृष्ठ जुड़ा न हो तो `404` |

## जमा (Submissions) {#submissions}

Base path: `/commons/submissions`

submission एक एसेट के विरुद्ध एक प्रस्ताव है: एक नई एसेट, या किसी प्रकाशित एसेट में बदलाव, चाहे उसके प्रकाशक द्वारा किया गया हो या किसी और द्वारा। इसका `type` `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording`, या `removal` है, जो `payload.type` से लिया जाता है या अनुमानित होता है। कोड जो जीवनचक्र लागू करता है:

1. **Draft.** `POST /` submission को `draft` के रूप में बनाता है। नई एसेट के लिए यह एसेट को भी `pending` के रूप में बनाता है, जिसका प्रकाशक कॉलर होता है। `PUT /:id` draft को संपादित करता है।
2. **फ़ाइलें अपलोड करें।** हर फ़ाइल को एसेट प्रकार में उसकी भूमिका के लिए पारंपरिक नाम चाहिए, जैसे `demoAudio.mp3` या `tune.abc`। नाम के साथ `POST /:id/postUrl` कॉल करें। जब सर्वर S3 स्टोरेज उपयोग करता है, तो उत्तर एक presigned form post होता है: उसके `fields` और फ़ाइल को उसके `url` पर भेजें, फिर `POST /:id/files` (`name`, `sizeBytes`, `contentHash`) से फ़ाइल दर्ज करें। जब सर्वर फ़ाइलें डिस्क पर रखता है, तो उत्तर `POST /:id/upload/:name` की ओर इंगित करता है जिसमें `authRequired: true` है: उसी multipart फ़ॉर्म को bearer टोकन के साथ वहाँ भेजें, और API फ़ाइल को एक चरण में संग्रहीत और दर्ज करता है। 1 MB तक की फ़ाइल दोनों को छोड़ सकती है और `POST /:id/files` में `base64` के रूप में inline जा सकती है। अनुमोदन तक अपलोड निजी रहते हैं।
3. **जमा करें।** `POST /:id/submit` payload और फ़ाइलों को एसेट प्रकार के विरुद्ध validate करता है और submission को `pending` में ले जाता है। प्रति एसेट केवल एक submission pending हो सकती है, एक उपयोगकर्ता एक साथ 5 pending रख सकता है, और एक उपयोगकर्ता कुल मिलाकर 20 ऐसी submissions भेज सकता है जो नई एसेट बनाती हैं (`new`, `translation`, `arrangement`), जब तक सर्वर उस उपयोगकर्ता के लिए कोई अलग सीमा न रखे।
4. **समीक्षा।** reviewer स्वीकृत करता है, बदलाव माँगता है, या अस्वीकार करता है (देखें [Admin (Moderation)](#admin-moderation))। स्वीकृति `approved` सेट करती है, प्रस्तावित फ़ील्ड और फ़ाइलें live करती है, और एसेट प्रकाशित करती है; स्वीकृत `removal` इसके बजाय एसेट को अप्रकाशित करता है, और अप्रकाशित एसेट में बदलाव उसे अप्रकाशित ही छोड़ता है। बदलाव माँगना submission को `reviewNote` में reviewer के नोट के साथ `draft` पर लौटाता है, फ़ाइलें रखी जाती हैं, ताकि उसे फिर से संपादित और जमा किया जा सके। अस्वीकार करना `rejected` सेट करता है और प्रस्तावित फ़ाइलें हटाता है, साथ ही एसेट भी, यदि वह कभी प्रकाशित नहीं हुई थी।
5. **वापस लें।** `POST /:id/withdraw` pending submission को `draft` पर वापस ले जाता है, और `DELETE /:id` draft को हटाता है। `withdrawn` स्थिति केवल सिस्टम द्वारा सेट होती है, उस एसेट की खुली submissions पर जिसे हटाया गया हो।

submission प्राप्त होने, स्वीकृत होने, बदलाव के लिए वापस भेजे जाने, या अस्वीकार होने पर जमा करने वाले को ईमेल भेजा जाता है। एक रात्रि जॉब 14 दिन से पुराने बनाए गए drafts हटा देता है।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/mine?status=` | JWT | — | कॉलर की submissions, सबसे नई पहले, वैकल्पिक रूप से `status` से फ़िल्टर। हर पंक्ति में एसेट का `assetType`, `assetName`, और `assetStatus` जुड़ता है, साथ में `isNewAsset` और `isThirdParty` (कॉलर एसेट के प्रकाशकों में से नहीं है) |
| GET | `/licenses` | JWT | — | लाइसेंस ID जो एसेट प्रकार की मानक सूची के ऊपर कॉलर को दिए गए हैं, string की सरणी के रूप में (कॉलर के पास कोई अनुदान न हो तो `[]`) |
| GET | `/:id` | JWT | Submitter or reviewer | किसी भी स्थिति में एक submission, `submittedByName`, एसेट का `assetType`, `assetName`, और `assetStatus`, `isNewAsset`, `isThirdParty`, `files` (प्रस्तावित फ़ाइलें, हर एक के साथ हस्ताक्षरित `url` जो 2 घंटे के लिए वैध है, जब तक वह हटाने का प्रस्ताव न हो), और `live` (वर्तमान एसेट, उसकी `files`, `fileUrls`, और संपादन योग्य `payload` के साथ) के साथ। न हो या किसी और की हो तो `404` |
| GET | `/:id/preview?token=` | Public | — | `GET /:id` जैसा ही payload, समीक्षा स्क्रीन में एम्बेड किए गए उत्पाद पूर्वावलोकन के लिए, जो कोई सत्र नहीं भेजता। `GET /commons/admin/submissions/:id` द्वारा लौटाए गए `previewUrl` से हस्ताक्षरित `token` आवश्यक है (2 घंटे के लिए वैध); वैध के बिना `404` |
| POST | `/` | JWT | — | एक draft शुरू करें। नई एसेट के लिए बॉडी: `{ assetType, payload, note }`, या मौजूदा एसेट में बदलाव प्रस्तावित करने के लिए `{ assetId, payload, note }`। `payload` `{ name, description, tags, language, license, type, detail }` है, जहाँ `detail` में एसेट प्रकार के अपने फ़ील्ड हैं। `{ submissionId, assetId, status: "draft" }` लौटाता है। न `assetId` भेजा गया हो न कोई ज्ञात `assetType`, तो `400`; एसेट न हो या हटाई गई हो तो `404` |
| PUT | `/:id` | JWT | Submitter or reviewer | एक draft अपडेट करें। बॉडी: `{ payload, note }`; भेजा गया `payload` संग्रहीत को पूरी तरह बदल देता है। 204 लौटाता है। submission `draft` न हो तो `400` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | एक draft की एक फ़ाइल के लिए अपलोड निर्देश प्राप्त करें। बॉडी: `{ name, contentType }`; `name` एक ऐसा फ़ाइल नाम होना चाहिए जिसे एसेट प्रकार स्वीकार करता है (अन्यथा `400`)। `{ url, fields, method: "POST" }` लौटाता है: S3 स्टोरेज के साथ एक presigned form post जो 1 घंटे में समाप्त होता है और उस फ़ाइल की आकार सीमा पर सीमित है; डिस्क स्टोरेज के साथ `upload/:name` URL और `authRequired: true`। submission `draft` न हो तो `400` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | API के माध्यम से एक draft की एक फ़ाइल अपलोड करें: एक `file` फ़ील्ड वाला multipart फ़ॉर्म डेटा, 50 MB तक (उससे ऊपर `413`)। फ़ाइल को pending के रूप में संग्रहीत और दर्ज करता है, फ़ाइल रिकॉर्ड लौटाता है। `file` गायब या खाली हो, `:name` एसेट प्रकार के लिए स्वीकार्य न हो, या submission `draft` न हो तो `400` |
| POST | `/:id/files` | JWT | Submitter or reviewer | एक draft पर प्रस्तावित फ़ाइल दर्ज करें। बॉडी: presigned अपलोड के बाद `{ name, sizeBytes, contentHash }`, किसी live फ़ाइल को हटाने का प्रस्ताव करने के लिए `{ name, action: "remove" }`, या inline अपलोड के लिए `{ name, contentType, base64 }` (1 MB सीमा)। संग्रहीत `action` `replace` होता है जब उस नाम की live फ़ाइल हो, अन्यथा `add`। फ़ाइल रिकॉर्ड `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }` लौटाता है। एसेट प्रकार द्वारा अस्वीकृत नाम, ऐसी फ़ाइल का हटाना जो live नहीं है, या `draft` न होने वाली submission के लिए `400` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | एक draft को समीक्षा के लिए भेजें: `draft` `pending` बनता है। `{ status: "pending" }` लौटाता है। `400` के साथ `errors` में हर validation समस्या सूचीबद्ध (आवश्यक फ़ील्ड, लाइसेंस, attestations, फ़ाइल नियम, एक दर्ज फ़ाइल जो कभी अपलोड नहीं हुई); `409` जब कोई समान फ़ाइल किसी और एसेट के अंतर्गत पहले से प्रकाशित हो, या उसी एसेट की कोई और submission pending हो; `429` जब जमा करने वाले की 5 pending submissions पहले से हों या वह नई एसेट की सीमा तक पहुँच चुका हो |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | एक pending submission को `draft` पर वापस लें, ताकि उसे संपादित या हटाया जा सके। `{ status: "draft" }` लौटाता है। submission `pending` न हो तो `400` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | draft से एक प्रस्तावित फ़ाइल हटाएँ, रिकॉर्ड और लंबित अपलोड दोनों। 204 लौटाता है। submission `draft` न हो तो `400` |
| DELETE | `/:id` | JWT | Submitter or reviewer | draft और उसकी प्रस्तावित फ़ाइलें हटाएँ। यदि एसेट कभी प्रकाशित नहीं हुई और उसकी कोई और खुली submission नहीं है, तो एसेट भी हट जाती है। 204 लौटाता है। submission `draft` न हो तो `400` |

## रिपोर्ट (Reports)

Base path: `/commons/reports`

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| POST | `/` | Public | — | लाइब्रेरी सामग्री के बारे में रिपोर्ट दर्ज करें। टोकन वैकल्पिक है। बॉडी: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`। `contentText` (जिसकी रिपोर्ट की जा रही है) और `details` आवश्यक हैं; `reason` `copyright` (डिफ़ॉल्ट), `ai`, `policy`, `quality`, या `other` है; copyright रिपोर्ट को `name`, `email`, `signature`, और `reporterRole` भी चाहिए। साइन-इन कॉलर जो `reporterRole: "writer"` भेजता है वह इसके बजाय लेखक अनुरोध दर्ज करता है: केवल `assetId` और `details` आवश्यक हैं, और `other` न भेजने पर `reason` `copyright` रहता है। `{ id }` लौटाता है और रिपोर्ट के पते पर पुष्टि ईमेल भेजता है। कोई आवश्यक फ़ील्ड न हो तो `400`; एक घंटे में एक IP पते या एक ईमेल से 3 रिपोर्ट के बाद `429` (जब API अपने `dev` वातावरण में चल रहा हो तो लागू नहीं) |

सर्वर एडमिन नीचे दिए एडमिन रूट के माध्यम से रिपोर्ट सूचीबद्ध, claim, और resolve करते हैं।

## एडमिन (मॉडरेशन) {#admin-moderation}

Base path: `/commons/admin`

मॉडरेशन API, B1Admin के Server Admin पृष्ठ के Commons टैब के पीछे है। पंक्तियाँ उसी तरह समूहित हैं जैसे वह स्क्रीन है: समीक्षा कतार, रिपोर्ट, एसेट, फिर रखरखाव। Reviewer और Server.Admin का अर्थ, और यहाँ कुछ रूट Public क्यों हैं, इसके लिए देखें [Authentication and Access](#authentication-and-access)।

| विधि | पथ | Auth | अनुमति | विवरण |
|--------|------|------|------|-------------|
| GET | `/status` | Public | — | क्लाइंट को बताता है कि कौन से मॉडरेशन उपकरण दिखाने हैं, बिना 401 लाए। बेनाम कॉलर और साधारण उपयोगकर्ताओं को `{ admin: false, musicEditor: false }` लौटाता है, और सर्वर एडमिन या music editor को `{ admin, musicEditor, pendingCount }` |
| GET | `/types` | Public | — | एसेट प्रकार रजिस्ट्री: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | हर एसेट प्रकार की समीक्षा कतार: `status` (डिफ़ॉल्ट `pending`) में submissions, सबसे ऊँचे triage score पहले और फिर सबसे पुरानी, प्रति पृष्ठ 100। `product` या `assetType` से फ़िल्टर करें। पंक्तियाँ `payload` छोड़ती हैं और `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate`, और गीतों के लिए `song` सारांश जोड़ती हैं |
| GET | `/submissions/:id` | JWT | Reviewer | एक submission का समीक्षा विवरण: प्रस्तावित `files` (हस्ताक्षरित URL) के साथ submission, `live` एसेट (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` live संस्करण के मुकाबले), `qualityDetail`, `submitterStats`, एसेट प्रकार के `detailFields` और `attestations`, और यदि प्रकार का उत्पाद पूर्वावलोकन है तो `previewUrl`। submission या उसकी एसेट न हो तो `404` |
| POST | `/submissions/:id/approve` | JWT | Reviewer | एक pending submission स्वीकृत करें और उसे प्रकाशित करें। वैकल्पिक बॉडी: `{ note, declineFiles }`, जहाँ `declineFiles` `[{ name, reason }]` है, जो उन प्रस्तावित फ़ाइलों के नाम देता है जिन्हें छोड़ना है। `{ status: "approved", assetId, declined }` लौटाता है। submission `pending` न हो, एसेट हटाई गई हो, या `declineFiles` अमान्य हो तो `400`; music editor अधिकार बदलाव स्वीकृत करे तो `403` |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | एक pending submission को जमा करने वाले के लिए नोट के साथ `draft` पर वापस भेजें। बॉडी: `{ note }` (आवश्यक; पहले 500 अक्षर रखे जाते हैं)। कुछ भी प्रकाशित या हटाया नहीं जाता। `{ status: "draft" }` लौटाता है। नोट के बिना `400`; अज्ञात submission के लिए `404`; `pending` न होने पर `409` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | एक pending submission अस्वीकार करें। बॉडी: `{ reason, note }`, दोनों आवश्यक; `reason` `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete`, या `other` है। प्रस्तावित फ़ाइलें हटाता है और, जब कभी कुछ प्रकाशित न हुआ हो, एसेट भी। `{ status: "rejected" }` लौटाता है। कोई फ़ील्ड गायब हो या submission `pending` न हो तो `400` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | समीक्षा प्लेयर और छवि टैग के लिए एक pending अपलोड परोसें, जो कोई टोकन नहीं भेजते। केवल एक हस्ताक्षरित फ़ाइल `url` के `exp` और `sig` मानों के साथ काम करता है (जो तब जारी होता है जब सर्वर फ़ाइलें डिस्क पर रखता है, 2 घंटे के लिए वैध), और जब तक submission `draft` या `pending` है; अन्यथा `404` |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | रिपोर्ट सूचीबद्ध करें, सबसे पुरानी पहले, वैकल्पिक रूप से `status` (`open`, `reviewing`, `resolved`) और `reason` से फ़िल्टर। हर पंक्ति में जुड़ी एसेट का `assetName` और `assetStatus` होता है |
| POST | `/reports/:id/claim` | JWT | Server.Admin | एक खुली रिपोर्ट claim करें: `open` बदलकर `reviewing` होता है, कॉलर `reviewedBy` बनता है। `{ status: "reviewing" }` लौटाता है। रिपोर्ट `open` न हो तो `400` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | एक रिपोर्ट resolve करें। बॉडी: `{ resolution, action, note }`; `resolution` `upheld`, `dismissed`, या `duplicate` है, और `action` `none` (डिफ़ॉल्ट), `unpublish`, या `remove` है, जो जुड़ी एसेट पर लागू होता है। रिपोर्टर को ईमेल भेजता है, और जब एसेट हटाई जाए तो उसके प्रकाशकों को भी। `{ status: "resolved" }` लौटाता है। अज्ञात मान, पहले से resolved रिपोर्ट, या बिना जुड़ी एसेट वाली रिपोर्ट पर action के लिए `400` |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | किसी भी स्थिति की एसेट ब्राउज़ करें, सबसे हाल में संशोधित पहले, प्रति पृष्ठ 100। `q` नाम के भाग या एक सटीक asset id से मेल खाता है। हर पंक्ति में `publishers` (`[{ id, name }]`), `publisherName`, और `typeLabel` जुड़ते हैं |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | एक एसेट के प्रकाशक बदलें। बॉडी: `{ userIds }`, अधिकतम 20 उपयोगकर्ता ID की सूची; पहला प्राथमिक प्रकाशक बनता है और बाकी सह-प्रकाशक। `{ publishers: [{ id, name }] }` लौटाता है। गलत सूची के लिए `400` |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | एक प्रकाशित एसेट छिपाएँ: `published` बदलकर कारण `policy` के साथ `unpublished` होता है, फ़ाइलें और इतिहास रखे जाते हैं। `{ status: "unpublished" }` लौटाता है। `published` न हो तो `400` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | एक अप्रकाशित एसेट वापस लाएँ: `unpublished` बदलकर `published` होता है। `{ status: "published" }` लौटाता है। `unpublished` न हो तो `400` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | एक एसेट को हमेशा के लिए हटाएँ। बॉडी: `{ reason }`, `copyright` या `policy`। उसकी फ़ाइलें हटाता है, उसकी खुली submissions को `withdrawn` चिह्नित करता है, और स्थिति `removed` सेट करता है; ID रखा जाता है ताकि `GET /commons/assets/:id` कारण के साथ 410 लौटाए। `{ status: "removed" }` लौटाता है। कोई और कारण या पहले से हटाई गई एसेट के लिए `400` |
| POST | `/assets/:id/feature` | JWT | Server.Admin | एसेट का `featured` फ़्लैग बदलें। नया मान वाला `{ featured }` लौटाता है |
| GET | `/authors?q=` | JWT | Server.Admin | नाम से लेखकों को खोजें: `[{ id, name, userId, userName }]`, जहाँ `userId` जुड़ा हुआ अकाउंट है या null। `q` में कम से कम 2 अक्षर चाहिए, अन्यथा `[]` |
| POST | `/authors/link` | JWT | Server.Admin | किसी अकाउंट को लेखक से जोड़ें ताकि वह व्यक्ति लेखक का पेज संपादित कर सके, या उसे अलग करें। बॉडी: `{ name, userId }`, अलग करने के लिए `userId: null`। उत्तर `{ id, name, userId, userName }` लौटाता है। नाम गायब या ID गलत होने पर `400`, लेखक या अकाउंट न मिलने पर `404`, और मौजूदा लिंक से टकराव होने पर `409` |
| POST | `/songs/:id/listen` | JWT | Reviewer | एक गीत के लिए listen gate दर्ज करें। बॉडी: `{ keys }`, अधिकतम 12 कुंजी नामों की सूची जैसे `G`, `Bb`, या `F#m`। जब कुंजियाँ हर प्रकाशित कुंजी को कवर करें और गीत एक score, chords, और slides परोसता हो, तो गीत `sunday-ready` बन जाता है; खाली सूची रिकॉर्ड साफ़ करती है और गणना किया गया स्तर बहाल करती है। गीत का विवरण लौटाता है। अमान्य सूची के लिए `400`; गीत न हो या हटाया गया हो तो `404` |
| POST | `/sync-audio` | JWT | Server.Admin | रखरखाव, बिना बॉडी। हर प्रकाशित गीत के लिए जिसका पहले से एक पंजीकृत audio output है, गीत का `output/audio` फ़ोल्डर स्टोरेज में सूचीबद्ध करता है और वहाँ कोई भी `.zip` या `.m4a` फ़ाइल जिसका अभी कोई फ़ाइल रिकॉर्ड नहीं है, पंजीकृत करता है। `{ scanned, added }` लौटाता है |
| POST | `/sync-output` | JWT | Server.Admin | सामग्री पाइपलाइन के प्रकाशन जॉब के लिए, जब वह गीत की उत्पन्न फ़ाइलें अपलोड कर ले। बॉडी: `{ ids }`, 1 से 20 गीत ID (अन्यथा `400`)। हर गीत के लिए यह पैकेज के `output/` फ़ोल्डर में मिली उत्पन्न फ़ाइलें पंजीकृत करता है, उन उत्पन्न फ़ाइलों के रिकॉर्ड हटाता है जो अब मौजूद नहीं हैं, और उनसे `scoreSource`, `confidence`, `singTimeSeconds`, और खाली `bpm` या `songKey` भरता है। गीत ID से `{ added, removed }` का मानचित्र लौटाता है, या बिना पढ़ने योग्य पैकेज वाले गीत के लिए `null`। किसी गीत की उत्पन्न फ़ाइलें पहली बार पंजीकृत होने पर, जमा करने वाले को वह स्वीकृति ईमेल मिलता है जिसे approve ने रोका था |
| POST | `/score-missing` | JWT | Server.Admin | रखरखाव, बिना बॉडी। अधिकतम 8 ऐसे गीतों पर LLM गुणवत्ता स्कोरर चलाता है जिनका कोई गुणवत्ता स्कोर नहीं है, या केवल completeness-heuristic स्कोर है, और परिणाम को केवल-reviewer triage score के रूप में संग्रहीत करता है। `{ scored, remaining }` लौटाता है; `remaining` 1 होता है जब अधिक गीत प्रतीक्षा में हों, इसलिए कॉल को 0 होने तक दोहराएँ। सर्वर पर कोई LLM API key कॉन्फ़िगर न हो तो `503` |

ये तीन रखरखाव रूट डेटा की मरम्मत या भरपाई करते हैं और सामान्य मॉडरेशन का हिस्सा नहीं हैं। इन्हें केवल सर्वर एडमिन चला सकता है, और music editor को `403` मिलता है। API में कोई भी चीज़ `sync-audio` या `score-missing` को निर्धारित रूप से नहीं बुलाती; दोनों को दोहराना सुरक्षित है। `sync-output` बिना कॉल के भी चलता है: एक टाइमर हर 30 मिनट पर उसी sync को उन प्रकाशित गीतों पर लागू करता है जो पिछले 7 दिनों में स्वीकृत हुए।

## संबंधित पृष्ठ

- [Content Commons](../../architecture/commons.md) — एसेट डेटा मॉडल, submission जीवनचक्र, और मॉडरेशन कहाँ रहता है
- [Endpoint Reference](./index.md) — बेस URL, अनुरोध परंपराएँ, और मॉड्यूल सूची
- [Authentication & Permissions](./authentication.md) — लॉगिन प्रवाह, JWT, और अनुमति मॉडल
- [WorshipCommons Overview](../../../worship-commons/index.md) — चर्चों और लेखकों को लाइब्रेरी कैसी दिखती है
