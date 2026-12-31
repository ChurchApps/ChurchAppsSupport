---
title: "मेंबरशिप एंडपॉइंट्स"
description: "ChurchApps Membership API का endpoint संदर्भ: लोग, परिवार, समूह, सूचियाँ, कस्टम फ़ील्ड, भूमिकाएँ, फ़ॉर्म, सेटिंग्स, डोमेन, वेबहुक और ऑडिट लॉग, प्रमाणीकरण और अनुमति नियमों सहित।"
---

# मेंबरशिप एंडपॉइंट्स

<div class="article-intro">

मेंबरशिप मॉड्यूल लोगों, चर्चों, कैम्पस, समूहों, परिवारों, सहेजी गई सूचियों, कस्टम व्यक्ति फ़ील्ड, भूमिकाओं, अनुमतियों, फ़ॉर्मों और सेटिंग्स का प्रबंधन करता है। यह सबसे बड़ा मॉड्यूल है और बाकी सभी मॉड्यूलों के लिए मुख्य पहचान और प्राधिकरण की परत प्रदान करता है। इसमें चर्च-स्तरीय एडमिन उपकरण भी हैं: डोमेन और साइटें, वेबहुक, ऑडिट लॉग, पूर्ववत करने योग्य बैच, GDPR निर्यात और मिटाना, और सर्वर स्वास्थ्य जाँच।

</div>

**बेस पाथ:** `/membership`

## लोग {#people}

बेस पाथ: `/membership/people`

जिस पंक्ति में **Member** लिखा है, वहाँ People.View के बिना कॉलर को चर्च की `directoryVisibility` सेटिंग के अनुसार प्रवेश मिलता है: `Members` (डिफ़ॉल्ट) सदस्यता स्थिति Member या Staff को प्रवेश देता है, `Regular Attendees` Regular Attendee जोड़ता है, `Everyone` Visitor जोड़ता है, और `Staff` किसी को प्रवेश नहीं देता।

जो कॉलर **Member** के रूप में प्रवेश पाता है और जिसके पास People.Edit भी नहीं है, उसे केवल उन रूटों से डायरेक्टरी फ़ील्ड मिलते हैं जो लोगों की सूची बनाते या खोजते हैं: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole`, और `allowDirectMessages`। `contactInfo` में वह सब छोड़ा जाता है जिसे व्यक्ति छिपाता है, और ईमेल या फ़ोन खोज ऐसे मान से मेल नहीं खाती जो कॉलर नहीं देख सकता।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | चर्च के सभी लोगों की सूची लौटाएँ। जिन कॉलर के पास People.View या People.Edit नहीं है उन्हें केवल डायरेक्टरी फ़ील्ड मिलते हैं। जिस भी व्यक्ति के पास परिवार है, उसके पास `householdOrder` भी होता है, जो 0 से गिनते हुए उसके परिवार में उसका स्थान है: मुखिया, जीवनसाथी, बच्चे, फिर बाकी सब, हर समूह में सबसे बड़ा पहले और फिर नाम के अनुसार। यह लौटाए गए लोगों से निकाला जाता है और कभी सहेजा नहीं जाता, ताकि क्लाइंट जन्मतिथि के बिना भी परिवार को क्रम में रख सकें |
| GET | `/list?pageSize=` | JWT | People.View or Member | अक्षरानुक्रम में लोग (अंतिम नाम, फिर पहला नाम)। `pageSize` लौटाए जाने वाले लोगों की अधिकतम संख्या तय करता है; सभी के लिए इसे छोड़ें या `0` भेजें। People.View के बिना कॉलर को डायरेक्टरी पहुँच चाहिए और उन्हें डायरेक्टरी दृश्य मिलता है: जिन लोगों ने opt-out किया है और चर्च के `directoryVisibility` स्तर से बाहर के लोग छोड़ दिए जाते हैं, और वे संपर्क फ़ील्ड हटा दिए जाते हैं जिन्हें कॉलर नहीं देख सकता |
| GET | `/:id` | JWT | People.View or own record | ID से व्यक्ति प्राप्त करें (फ़ॉर्म सबमिशन सहित) |
| GET | `/:id/household` | JWT | People.View or Member | व्यक्ति का परिवार, जैसा डायरेक्टरी में सूचीबद्ध है: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`। कोई परिवार न होने पर या डायरेक्टरी में सूचीबद्ध न होने पर `[]` |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | अल्पविराम से अलग IDs द्वारा कई लोग प्राप्त करें। People.View के बिना People.ViewNames वाले कॉलर्स को बुनियादी मॉडल मिलता है, जिसमें opt-out किए गए लोग छोड़ दिए जाते हैं (कॉलर को छोड़कर) |
| GET | `/basic?ids=` | JWT | — | कई लोगों की बुनियादी जानकारी (केवल नाम) प्राप्त करें |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, उन अल्पविराम से अलग IDs के लिए जिन तक कॉलर की पहुँच है, अंतिम नाम और फिर पहले नाम के अनुसार क्रमबद्ध। इससे बिना People.View वाली भूमिकाएँ (दान, उपस्थिति) लोगों को लेबल कर सकती हैं। कोई खोज या डायरेक्टरी फ़िल्टर नहीं |
| POST | `/names` | JWT | Any church permission | `GET /names` के समान। बॉडी: `{ peopleIds }` (या `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | हाल ही में जोड़े गए लोग। People.View के बिना People.ViewNames वाले कॉलर्स (डायरेक्टरी एक्सेस वाले सदस्यों सहित) को बुनियादी मॉडल (`id`, `name.display`, `photo`, `membershipStatus`) मिलता है, जिसमें opt-out किए गए लोग छोड़ दिए जाते हैं |
| GET | `/guest-register/options?churchId=` | Public | — | QR अतिथि साइन-अप की चेकलिस्ट: `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }` लौटाता है, हर एक `"off"`, `"optional"`, या `"required"` के रूप में (सार्वजनिक `guestRegistrationFields` सेटिंग से पढ़ा गया; गायब या गलत मान ईमेल/फ़ोन को वैकल्पिक और बाकी को off मानते हैं)। मिलते-जुलते site/church टोकन वाले अनुरोध के अलावा `enableQRGuestRegistration` आवश्यक है; दर-सीमित (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | नाम या ईमेल से लोग खोजें (अधिकतम 100, अंतिम नाम और फिर पहले नाम के अनुसार क्रमबद्ध)। People.View के बिना People.ViewNames वाले कॉलर्स (डायरेक्टरी एक्सेस वाले सदस्यों सहित) को बुनियादी मॉडल लौटाने वाली नाम-खोज मिलती है; `email` खोज `[]` लौटाती है |
| GET | `/search/phone?number=` | JWT | People.View or Member | फ़ोन नंबर से खोजें |
| GET | `/search/group?groupId=` | JWT | People.View or Member | किसी विशेष समूह के लोग प्राप्त करें। कॉलर के पास GroupMembers.View न हो या वह समूह का सदस्य न हो तो `401` |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | परिवार के सभी लोग प्राप्त करें। जिस कॉलर के पास Attendance.Checkin है पर दोनों people अनुमतियों में से कोई नहीं, उसे चेक-इन मॉडल मिलता है (नाम, फ़ोटो, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`)। People.View या People.Edit के बिना कोई भी अन्य केवल अपना परिवार पढ़ सकता है (अन्यथा 401) |
| GET | `/attendance` | JWT | People.Edit | फ़िल्टर (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) के साथ उपस्थित लोग लोड करें |
| GET | `/demographics` | JWT | People.View | चर्च के लोगों की गिनती: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`। `ageGroups` में हर आयु वर्ग (`0-3` से `65+`) के लिए एक `{ group, female, male, unassigned }` प्रविष्टि होती है (केवल जन्मतिथि वाले लोग गिने जाते हैं)। बाकी `{ name, count }` सूचियाँ हैं (`campus` के साथ कैम्पस का `id` भी होता है), जिनमें खाली मानों को `Unassigned` गिना जाता है |
| GET | `/possibleDuplicates` | JWT | People.Edit | पूरे चर्च में संभावित डुप्लिकेट रिकॉर्ड की जाँच। अधिकतम 100 जोड़े `{ person1, person2, matchedOn }` के रूप में लौटाता है, जहाँ `matchedOn` में `email`, `phone`, और/या `nameBirthDate` (वही पहला नाम, अंतिम नाम और जन्मतिथि) सूचीबद्ध होते हैं। ईमेल और फ़ोन मेल के लिए वही पहला नाम भी चाहिए, और जो मान छह से अधिक लोगों के बीच साझा है उसे छोड़ दिया जाता है |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | लोगों और समूहों के लिए टाइमलाइन डेटा लोड करें। People.View के बिना, लोग बुनियादी मॉडल के रूप में लौटते हैं, जिनमें वे नहीं जो opt out कर चुके हैं। GroupMembers.View के बिना, वे गोपनीय समूह छोड़ दिए जाते हैं जिनका कॉलर सदस्य नहीं है |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | डायरेक्टरी दृश्य के लिए व्यक्ति प्राप्त करें (दृश्यता प्राथमिकताओं का पालन करता है)। पूरी डायरेक्टरी के लिए id के रूप में `all` भेजें। People.View के साथ कॉलर को फ़ॉर्म सबमिशन सहित पूरा रिकॉर्ड मिलता है, या `all` के लिए हर व्यक्ति। अपना रिकॉर्ड माँगने वाले कॉलर को भी पूरा रिकॉर्ड मिलता है। अन्य हर कॉलर को डायरेक्टरी पहुँच चाहिए (अन्यथा 401) और उसे नाम, फ़ोटो, `membershipStatus`, और वे संपर्क फ़ील्ड मिलते हैं जो दृश्यता नियम उन्हें देखने देते हैं; `all` के लिए उन्हें चर्च के `directoryVisibility` स्तर के लोगों का बुनियादी मॉडल मिलता है, जिनमें opt-out करने वाले शामिल नहीं होते |
| GET | `/claim/:churchId` | JWT | — | किसी चर्च में वर्तमान उपयोगकर्ता के लिए व्यक्ति रिकॉर्ड का दावा करें |
| POST | `/` | JWT | People.Edit or EditSelf | लोग बनाएँ या अपडेट करें (बैच) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | लोग खोजें (POST संस्करण)। बॉडी: `{ term }` या `{ email }`; `GET /search` के समान केवल-नाम नियम लागू होते हैं |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | कई शर्तों वाली खोज (आयु, birthMonth, membershipStatus आदि)। `hasLogin` शर्त (`"true"` या `"false"`) के लिए People.View चाहिए, और उसके बिना 403 लौटता है। बॉडी शर्तों की एक ऐरे है; खाली बॉडी का अर्थ है कोई शर्त नहीं, और कोई भी अन्य गैर-ऐरे बॉडी 400 लौटाती है |
| POST | `/loadOrCreate` | Public | — | ईमेल से व्यक्ति खोजें या बनाएँ। बॉडी: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | QR अतिथि साइन-अप। बॉडी: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (1–10 सदस्य; email/phone/maritalStatus केवल पहले सदस्य पर लागू होते हैं)। चर्च द्वारा बंद किए गए फ़ील्ड हटा दिए जाते हैं; आवश्यक फ़ील्ड गायब होने या अमान्य मान होने पर 400 लौटता है। पहले मौजूदा लोगों का पुन: उपयोग होता है: कोई सदस्य तब मेल खाता है जब ठीक एक गैर-हटाया गया व्यक्ति समान पहला नाम (केस-इनसेंसिटिव) और समान ईमेल या फ़ोन अंक (घर, कार्यस्थल या मोबाइल) रखता हो; जिस सदस्य के पास ईमेल या फ़ोन नहीं है, वह मेल खाए परिवार के भीतर पहले नाम से मेल खाता है। मेल खाने वाले लोगों को कभी संपादित नहीं किया जाता। बिना मेल वाले सदस्य मेल खाए परिवार में शामिल होते हैं, या फिर एक नया परिवार बनता है (पहले सदस्य के अंतिम नाम पर), जिसमें `membershipStatus: "Visitor"` और साझा `address` होता है। `comments` पहले सदस्य पर नोट के रूप में सहेजे जाते हैं, सेट होने पर सभी को निजी `guestRegistrationGroupId` समूह में जोड़ा जाता है, और जब `guestRegistrationRecordAttendance` `"true"` हो तो उस समूह के उन निर्धारित सेवा समयों के लिए उपस्थिति दर्ज होती है जिनकी चेक-इन विंडो अभी खुली है। लौटाता है `{ householdId, people: [{ id, name }] }`, जिसमें सहेजे गए नामों के बजाय भेजे गए नाम दोहराए जाते हैं। वही opt-in/टोकन और दर-सीमा नियम जो options कॉल पर लागू होते हैं |
| POST | `/household/:householdId` | JWT | People.Edit | परिवार के सदस्यों की असाइनमेंट अपडेट करें |
| POST | `/public/email` | Public | — | किसी व्यक्ति को ईमेल भेजें। बॉडी: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | किसी रिकॉर्ड के बनाने से पहले जैसे, एक सेट के विवरण को मौजूदा लोगों से मिलाएँ। बॉडी: `{ email, phone, firstName, lastName, birthDate }` (सभी वैकल्पिक)। अधिकतम 25 लोग लौटाता है जिनका ईमेल मेल खाता है, जिनका घर, कार्यस्थल या मोबाइल नंबर वही अंक रखता है, या जो पहला नाम, अंतिम नाम और जन्मतिथि साझा करते हैं। बॉडी में ईमेल, फ़ोन, और पूरा नाम व जन्मतिथि कुछ भी न होने पर `[]` लौटाता है। People.View के बिना कॉलर को केवल वे लोग मिलते हैं जिन्हें डायरेक्टरी सूचीबद्ध करती है |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | दो रिकॉर्ड मर्ज करें। बॉडी: `{ winnerId, loserId, person? }`, जहाँ `person` में वे फ़ील्ड मान होते हैं जिन्हें रखना है। समूह सदस्यताएँ, उपस्थिति, दान, फ़ॉर्म, नोट्स और बाकी सब `winnerId` पर चले जाते हैं, और `loserId` हटा दिया जाता है; सब कुछ हो या कुछ भी नहीं। कॉलर को समूह सदस्यों, उपस्थिति और दान देखने की पहुँच, फ़ॉर्म की पहुँच, और जिस व्यक्ति को हटाया जा रहा है उसके हर रिकॉर्ड पर संपादन पहुँच भी चाहिए; अन्यथा `401` जिसका कारण `error` में होगा। किसी ID के गायब होने, दोनों के समान होने, या `loserId` कॉलर का अपना रिकॉर्ड होने पर `400`; कोई व्यक्ति न मिलने पर `404`। `{ id, removedId, sharedLogin }` लौटाता है |
| POST | `/stationGuest` | Station key | Attendance.Checkin | चेक-इन स्टेशन से किसी मौजूदा परिवार में अतिथि जोड़ें। बॉडी: `{ first, last, email, householdId }`। `{ id }` लौटाता है। किसी अन्य प्रकार के क्रेडेंशियल पर `403`; कोई फ़ील्ड गायब होने या परिवार न होने पर `400` |
| POST | `/familyMember` | JWT | People.EditSelf | कॉलर के अपने परिवार में एक व्यक्ति जोड़ें। बॉडी: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; केवल `first` आवश्यक है (इसके बिना 400)। `last` डिफ़ॉल्ट रूप से कॉलर के अंतिम नाम पर, और `householdRole` (`Head`, `Spouse`, `Child`, या `Other`) डिफ़ॉल्ट रूप से `Other` होता है। जो कॉलर परिवार का Head या Spouse नहीं है (या जिसके 18 से कम होने की जानकारी है), वह `Head` या `Spouse` नहीं जोड़ सकता; भूमिका `Other` के रूप में सहेजी जाती है। `photo` 5 MB तक का PNG data URL है; अन्य कुछ भी अनदेखा होता है। जिस चर्च में डायरेक्टरी अनुमोदन समूह है (`directoryApprovalGroupId` सेटिंग), वहाँ 403 लौटता है, और जिस कॉलर के पास व्यक्ति रिकॉर्ड या परिवार नहीं है वहाँ 401। `person.created` भेजता है |
| POST | `/bulk-update` | JWT | People.Edit | कई लोगों पर एक ही मान सेट करें। बॉडी: `{ personIds, updates }`, जहाँ `updates` में `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade`, और `school` हो सकते हैं; अन्य कुंजियाँ अनदेखी होती हैं। `personIds` खाली होने या `updates` में इनमें से कोई कुंजी न होने पर 400 लौटता है, और जब कोई id चर्च में न हो तो 404 (`missingIds` के साथ), तब कुछ नहीं बदला जाता। `{ success, updatedIds, count, batchId }` लौटाता है और हर व्यक्ति के लिए `person.updated` भेजता है। `batchId` को [बैच](#batches) के माध्यम से पूर्ववत किया जा सकता है |
| POST | `/bulk-delete` | JWT | People.Edit | एक साथ कई लोगों को हटाएँ। बॉडी: `{ personIds }`। सूची खाली होने पर 400 लौटता है, और जब कोई id चर्च में न हो तो 404 (`missingIds` के साथ), तब कुछ नहीं हटाया जाता। `{ success, deletedIds, count, batchId }` लौटाता है और हर व्यक्ति के लिए `person.destroyed` भेजता है। `batchId` को [बैच](#batches) के माध्यम से पूर्ववत किया जा सकता है |
| DELETE | `/:id` | JWT | People.Edit | व्यक्ति हटाएँ |

### उदाहरण: लोग खोजें

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### उदाहरण: एक व्यक्ति बनाएँ

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## उपयोगकर्ता {#users}

बेस पाथ: `/membership/users`

लॉगिन, रजिस्ट्रेशन और पासवर्ड प्रबंधन endpoints के लिए [प्रमाणीकरण और अनुमतियाँ](./authentication.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | लॉग इन करें (ईमेल/पासवर्ड, JWT रीफ़्रेश, या authGuid) |
| POST | `/register` | Public | — | नया उपयोगकर्ता रजिस्टर करें |
| POST | `/forgot` | Public | — | पासवर्ड रीसेट ईमेल भेजें |
| POST | `/setPasswordGuid` | Public | — | ईमेल लिंक से मिले auth GUID का उपयोग करके पासवर्ड सेट करें |
| POST | `/verifyCredentials` | Public | — | ईमेल/पासवर्ड सत्यापित करें और संबंधित चर्च लौटाएँ |
| POST | `/loadOrCreate` | JWT | — | ईमेल/userId से उपयोगकर्ता खोजें या बनाएँ |
| POST | `/setDisplayName` | JWT | — | उपयोगकर्ता का पहला और अंतिम नाम अपडेट करें |
| POST | `/updateEmail` | JWT | — | उपयोगकर्ता का ईमेल पता बदलें। बॉडी: `{ email, userId?, code? }`। जब कॉलर अपना पता बदलते हैं और सर्वर मेल भेज सकता है, तो `code` के बिना अनुरोध नए पते पर 6 अंकों का कोड भेजता है और बिना बदले उपयोगकर्ता को `codeSent: true` के साथ लौटाता है; 15 मिनट के भीतर `code` के साथ दोहराने पर बदलाव होता है। गलत या समाप्त कोड पर 400, बहुत अधिक कोड या प्रयासों पर 429 |
| POST | `/updatePassword` | JWT | — | उपयोगकर्ता का पासवर्ड बदलें (न्यूनतम 6 अक्षर) |
| POST | `/updateOptedOut` | JWT | — | किसी व्यक्ति की opted-out स्थिति सेट करें |
| POST | `/sendInviteEmail` | JWT | People.Edit | इस चर्च के किसी व्यक्ति को आमंत्रण ईमेल भेजें (`email`, `personName`, `contextName`)। बटन पर खाते के बिना व्यक्ति के लिए **Sign Up** और मौजूदा उपयोगकर्ता के लिए **Log In** लिखा होता है। जिस उपयोगकर्ता ने कभी लॉग इन नहीं किया, उसे इसके बजाय 7 दिनों में समाप्त होने वाला **Set Your Password** लिंक मिलता है। यह एक निश्चित टेम्पलेट है, इसलिए यह चर्च की दैनिक ईमेल सीमा में नहीं गिना जाता। इसकी अपनी सीमाएँ हैं: एक पते पर प्रतिदिन 5 आमंत्रण और चर्च के लिए प्रतिदिन 300 (उसके बाद `429`) |
| GET | `/search?term=` | JWT | Server.Admin | नाम/ईमेल से सभी उपयोगकर्ता खोजें |
| DELETE | `/` | JWT | — | वर्तमान उपयोगकर्ता खाता हटाएँ |

## चर्च {#churches}

बेस पाथ: `/membership/churches`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | वर्तमान उपयोगकर्ता के सभी चर्च लोड करें |
| GET | `/current` | JWT | — | कॉलर का अपना चर्च `{ id, name, subDomain }` के रूप में, उन क्लाइंट्स के लिए जिनके पास केवल टोकन है। चर्च न रहने पर 404 |
| GET | `/:id` | JWT | — | ID से चर्च प्राप्त करें |
| GET | `/:id/getDomainAdmin` | JWT | — | किसी चर्च का डोमेन एडमिन उपयोगकर्ता प्राप्त करें |
| GET | `/:id/impersonate` | JWT | Server.Admin | किसी चर्च का इम्पर्सोनेशन करें (केवल सर्वर एडमिन) |
| GET | `/all?term=` | JWT | Server.Admin | सभी चर्च खोजें (एडमिन) |
| GET | `/search/?name=` | Public | — | नाम से चर्च खोजें |
| GET | `/lookup/?subDomain=&id=` | Public | — | सबडोमेन या ID से चर्च खोजें |
| POST | `/` | JWT | Settings.Edit | चर्च का विवरण अपडेट करें |
| POST | `/add` | JWT | — | नया चर्च रजिस्टर करें। आवश्यक फ़ील्ड: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | नाम से चर्च खोजें (POST संस्करण) |
| POST | `/select` | JWT | — | चर्च चुनें/बदलें। बॉडी: `{ churchId }` या `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | चर्च को आर्काइव या अनआर्काइव करें |
| POST | `/:id/emailApproval` | JWT | Server.Admin | चर्च को अपनी ईमेल (ईमेल टेम्पलेट, फ़ॉर्म फ़ॉलो-अप, वर्कफ़्लो ईमेल) भेजने की स्वीकृति दें, या स्वीकृति वापस लें। बॉडी: `{ approved }`। चर्च का `emailApprovedDate` सेट या साफ़ करता है और चर्च लौटाता है। चर्च न होने पर 404 |
| POST | `/byIds` | Public | — | IDs द्वारा कई चर्च लोड करें |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | 7+ दिनों से छोड़े गए चर्च हटाएँ |

## कैम्पस {#campuses}

बेस पाथ: `/membership/campuses`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च के कैम्पस नाम के अनुसार क्रमबद्ध सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID से कैम्पस प्राप्त करें |
| GET | `/public/:churchId` | Public | — | किसी चर्च के कैम्पस केवल `{ id, name }` के रूप में, समूह ब्राउज़र जैसे सार्वजनिक कैम्पस फ़िल्टर के लिए |
| POST | `/` | JWT | Settings.Edit | कैम्पस बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | कैम्पस हटाएँ। पंक्ति हटाई गई चिह्नित होती है और ऊपर की किसी भी read में नहीं दिखती |

## समूह {#groups}

बेस पाथ: `/membership/groups`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी समूहों की सूची |
| GET | `/:id` | JWT | — | ID से समूह प्राप्त करें |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | सेवा फ़िल्टर से समूह खोजें |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता के समूह प्राप्त करें |
| GET | `/my/:tag` | JWT | — | वर्तमान उपयोगकर्ता के समूह, टैग से फ़िल्टर किए हुए, प्राप्त करें |
| GET | `/tag/:tag` | JWT | — | किसी विशेष टैग वाले सभी समूह प्राप्त करें |
| GET | `/public/:churchId/:id` | Public | — | चर्च और ID से सार्वजनिक समूह प्राप्त करें |
| GET | `/public/:churchId/tag/:tag` | Public | — | टैग से सार्वजनिक समूह प्राप्त करें |
| GET | `/public/:churchId/label?label=` | Public | — | लेबल से सार्वजनिक समूह प्राप्त करें |
| GET | `/public/:churchId/slug/:slug` | Public | — | slug से सार्वजनिक समूह प्राप्त करें |
| GET | `/public/:churchId/list` | Public | — | चर्च के वे समूह सूचीबद्ध करें जिन पर `standard` टैग है, आर्काइव और गोपनीय समूहों को छोड़कर। श्रेणी और फिर नाम के अनुसार क्रमबद्ध, हर एक के साथ उसका `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | हर `standard` समूह के लिए एक पंक्ति: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`। `joins90` और `leaves90` पिछले 90 दिन गिनते हैं, और `churnRate90` उस अवधि के आरंभ में समूह के आकार के प्रतिशत के रूप में छोड़ने वालों की संख्या है |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | एक समूह का स्वास्थ्य विवरण: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`। `monthly` पिछले 12 कैलेंडर महीनों में से हर एक के लिए `{ month, joins, leaves }` रखता है, और `demographics` सदस्यों का `gender` और `ageGroups` विभाजन रखता है |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | सेवा योजनाएँ जिनसे समूह [सहयोगी समूह](#associated-groups) के माध्यम से जुड़ा है, जिसका content type `planType` है, सबसे नई सेवा तारीख पहले। जिस लिंक का `settings` `past` या `future` है, वह उसकी योजनाओं को आज के उस ओर तक सीमित करता है। जो कॉलर सदस्य नहीं है और जिसके पास कोई भी अनुमति नहीं है, उसके लिए 403; कोई योजना प्रकार जुड़ा न होने पर `[]` |
| POST | `/` | JWT | Groups.Edit | समूह बनाएँ या अपडेट करें (slug स्वतः बनता है)। बॉडी एक ऐरे है; यदि नहीं है, या किसी समूह में न `name` है न `slug`, तो `400` |
| DELETE | `/:id` | JWT | Groups.Edit | समूह हटाएँ (सेवकाई समूहों के बाल टीम भी हटाता है) |

## समूह के सदस्य {#group-members}

बेस पाथ: `/membership/groupmembers`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | ID से समूह सदस्य प्राप्त करें |
| GET | `/` | JWT | GroupMembers.View* | समूह के सदस्यों की सूची। `?groupId=`, `?groupIds=`, या `?personId=` से फ़िल्टर करें। *यदि उपयोगकर्ता समूह में है या अपना personId खोज रहा है, तो भी अनुमति है, और Attendance.View या Attendance.Edit होने पर किसी भी गैर-गोपनीय समूह के `?groupId=` के लिए भी (उनके लिए 13 वर्ष से कम आयु के सदस्य शामिल होते हैं) |
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की समूह सदस्यताएँ प्राप्त करें |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | किसी समूह की बुनियादी सदस्य सूची (`id`, `groupId`, `personId`, `displayName`)। गोपनीय समूह के लिए कॉलर को उसका सदस्य होना चाहिए या GroupMembers.View होना चाहिए (अन्यथा 401)। ज्ञात रूप से 13 वर्ष से कम आयु के सदस्य छोड़ दिए जाते हैं, जब तक कॉलर के पास GroupMembers.View, Attendance.View, या Attendance.Edit न हो, या वह समूह का नेता न हो |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | समूह के नेता प्राप्त करें (सार्वजनिक) |
| GET | `/public/:churchId/:groupId` | Public | — | समूह की सार्वजनिक रोस्टर प्राप्त करें (न्यूनतम फ़ील्ड: `personId`, `displayName`, `leader`, photo)। केवल तब जब समूह `publicRoster` के माध्यम से opt-in करे और न आर्काइव हो, न गोपनीय हो; वेबसाइट बिल्डर के `staffGrid` एलिमेंट को शक्ति देता है |
| POST | `/` | JWT | GroupMembers.Edit | समूह सदस्य जोड़ें या अपडेट करें |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | एक समूह में कई लोग जोड़ें। बॉडी: `{ groupId, personIds }`। जो लोग पहले से समूह में हैं उन्हें छोड़ दिया जाता है, और बाकी गैर-नेता के रूप में जुड़ते हैं। `{ success, addedIds, count, batchId }` लौटाता है (`addedIds` व्यक्ति IDs हैं) और हर एक के लिए `group.member.added` भेजता है। `groupId` या `personIds` गायब होने पर 400। `batchId` को [बैच](#batches) के माध्यम से पूर्ववत किया जा सकता है |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | एक समूह से कई लोग हटाएँ। बॉडी: `{ groupId, personIds }`। जो IDs समूह में नहीं हैं उन्हें अनदेखा किया जाता है। `{ success, removedIds, count, batchId }` लौटाता है (`removedIds` व्यक्ति IDs हैं) और हर एक के लिए `group.member.removed` भेजता है। `groupId` या `personIds` गायब होने पर 400। `batchId` को [बैच](#batches) के माध्यम से पूर्ववत किया जा सकता है |
| POST | `/self` | JWT | — | साइन इन किए व्यक्ति के रूप में समूह में शामिल हों। बॉडी: `{ groupId }` (इसके बिना 400)। केवल तभी काम करता है जब समूह का `joinPolicy` `open` हो, जो डिफ़ॉल्ट है। जब समूह जॉइन अनुरोध स्वीकार करता हो तो `{ redirect: "request" }` के साथ 409 लौटता है (उपयोग करें [समूह जॉइन अनुरोध](#group-join-requests)); समूह `closed` हो, कोई मंत्रालय (`ministry` टैग वाला, उसके `joinPolicy` से परे) हो, या ऐसा गोपनीय समूह हो जो अनुरोध नहीं लेता, तो 403; न मिलने या आर्काइव होने पर 404; और जिस कॉलर के पास व्यक्ति रिकॉर्ड नहीं है उसके लिए 401। जो कॉलर पहले से सदस्य है उसे मौजूदा सदस्यता वापस मिलती है। `group.member.added` भेजता है |
| DELETE | `/:id` | JWT | GroupMembers.Edit | समूह सदस्य हटाएँ |

## समूह जॉइन अनुरोध {#group-join-requests}

बेस पाथ: `/membership/groupjoinrequests`

उन समूहों में शामिल होने के अनुरोध जिनका `joinPolicy` `request` है। अनुरोध की `status` `pending`, `approved`, `declined`, या `cancelled` होती है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | साइन इन किए व्यक्ति के अनुरोध, सबसे नए पहले, हर एक के साथ `group` में समूह का `id` और `name` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | एक समूह के लंबित अनुरोध, सबसे पुराने पहले, हर एक के साथ `person` में अनुरोधकर्ता का नाम, फ़ोटो, और ईमेल |
| GET | `/pending` | JWT | GroupMembers.Edit | चर्च के हर लंबित अनुरोध, सबसे पुराने पहले, `person` और `group` के साथ |
| POST | `/` | JWT | — | साइन इन किए व्यक्ति के रूप में किसी समूह में शामिल होने का अनुरोध करें। बॉडी: `{ groupId, message }` (एक ऑब्जेक्ट; `message` वैकल्पिक है और 1,000 अक्षरों तक काटा जाता है)। `groupId` न होने या समूह अनुरोध न लेता हो तो 400, समूह न मिलने या आर्काइव होने पर 404, और कॉलर पहले से सदस्य हो तो 409 लौटता है। जब एक अनुरोध लंबित हो तब दूसरा अनुरोध मौजूदा को लौटाता है। समूह के नेताओं को सूचित करता है और `group.member.requested` भेजता है |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | लंबित अनुरोध स्वीकार करें: व्यक्ति को गैर-नेता के रूप में समूह में जोड़ता है, अनुरोध को `approved` चिह्नित करता है, अनुरोधकर्ता को सूचित करता है, और `group.member.added` भेजता है। न मिलने पर 404; अब लंबित न होने पर 400 |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | लंबित अनुरोध अस्वीकार करें और अनुरोधकर्ता को सूचित करें। बॉडी: `{ declineReason }` (वैकल्पिक, 500 अक्षरों तक काटा जाता है, और सूचना में शामिल होता है)। न मिलने पर 404; अब लंबित न होने पर 400 |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | अनुरोध रद्द करें। लंबित अनुरोध हटाने के बजाय `cancelled` चिह्नित होता है, और जो पहले ही तय हो चुका है वह जैसा है वैसा रहता है। न मिलने पर 404 |

## सहयोगी समूह {#associated-groups}

बेस पाथ: `/membership/associatedGroups`

किसी समूह को `contentType` और `contentId` से किसी दूसरे रिकॉर्ड से जोड़ता है। सेवा योजना प्रकार इसका उपयोग करते हैं (`contentType` `planType`) यह तय करने के लिए कि कौन से समूह उनकी योजनाएँ देखते हैं; देखें `GET /membership/groups/:id/plans`।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | एक रिकॉर्ड से जुड़े समूह, `{ id, churchId, contentType, contentId, groupId, settings }` पंक्तियों के रूप में |
| GET | `/group/:groupId?contentType=` | JWT | — | एक समूह से जुड़े रिकॉर्ड। `contentType` वैकल्पिक है और परिणाम को एक प्रकार तक सीमित करता है |
| POST | `/` | JWT | Plans.Edit | लिंक बनाएँ या अपडेट करें (batch)। हर आइटम: `{ contentType, contentId, groupId, settings }`। `planType` लिंक पर `settings` `past` या `future` हो तो समूह किन योजनाओं को देखता है, यह सीमित होता है |
| DELETE | `/:id` | JWT | Plans.Edit | लिंक हटाएँ |

## परिवार {#households}

बेस पाथ: `/membership/households`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | सभी परिवारों की सूची |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | ID से परिवार प्राप्त करें |
| POST | `/` | JWT | People.Edit | परिवार बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | People.Edit | परिवार हटाएँ |

## परिवार का पिकअप {#household-pickup}

बेस पाथ: `/membership/householdpickup`

किसी परिवार की पिकअप सूची के लोग, हर एक का `status` `trusted` या `notAuthorized` है। चेक-इन इस सूची को पढ़ता है ताकि किओस्क चेक-आउट पर दिखा सके कि कौन पिकअप कर सकता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | किसी परिवार के पिकअप लोग, `status` और फिर `name` के अनुसार क्रमबद्ध |
| POST | `/` | JWT | People.Edit | पिकअप लोग बनाएँ या अपडेट करें (batch)। हर आइटम: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl`, और `notes` वैकल्पिक हैं |
| DELETE | `/:id` | JWT | People.Edit | पिकअप व्यक्ति हटाएँ |

## सूचियाँ {#lists}

बेस पाथ: `/membership/lists`

सहेजी गई लोगों की सूचियाँ। सूची एक `rules` ट्री संग्रहीत करती है, `{ match, conditions, groups }`, जिसका सर्वर मूल्यांकन करके उसके लोग खोजता है: `match` `all`, `any`, या `none` है, और हर शर्त एक `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance`, या `list`) का नाम देती है। कस्टम फ़ील्ड शर्तों के लिए [कस्टम व्यक्ति फ़ील्ड](../custom-fields.md#filtering-people-and-saved-lists) देखें। जिस सूची का `scope` `private` है वह उसे बनाने वाले व्यक्ति की है; बाकी सभी को उसके लिए 404 मिलता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | सहेजी गई सूचियाँ सूचीबद्ध करें, श्रेणी और फिर नाम के अनुसार क्रमबद्ध, हर एक के साथ `createdByPersonName`। दूसरों की निजी सूचियाँ छोड़ दी जाती हैं |
| GET | `/:id` | JWT | People.View | ID से सूची प्राप्त करें। मौजूद न होने या किसी और की निजी सूची होने पर 404 |
| GET | `/:id/people` | JWT | People.View | सूची के नियमों का मूल्यांकन करें और मेल खाने वाले लोग लौटाएँ। सूची में `rules` न हो तो 400। जिस सूची के नियम दान पर फ़िल्टर करते हैं, उसके लिए Donations.View भी चाहिए (इसके बिना 401) |
| POST | `/preview` | JWT | People.View | सूची सहेजे बिना नियमों का मूल्यांकन करें और मेल खाने वाले लोग लौटाएँ। बॉडी: `{ rules, householdInclusion }`; `rules` आवश्यक है (400)। जो नियम दान पर फ़िल्टर करते हैं उनके लिए Donations.View भी चाहिए (इसके बिना 401) |
| POST | `/` | JWT | People.Edit | सूचियाँ बनाएँ या अपडेट करें (batch)। फ़ील्ड: `name`, `category`, `rules`, `conditions`, `scope` (डिफ़ॉल्ट `org`, या `private`), `householdInclusion` (डिफ़ॉल्ट `none`, `children`, या `household`), `autoRefresh`, `notifyOnChange`, और `actions`। बनाते समय निर्माता तय होता है और बदलता नहीं। जो नियम दान पर फ़िल्टर करते हैं उनके लिए Donations.View भी चाहिए (इसके बिना 401), और जिस सूची को कॉलर देख नहीं सकता उसे अपडेट करने पर 404 |
| DELETE | `/:id` | JWT | People.Edit | सूची और उसके संग्रहीत सदस्य हटाएँ। किसी और की निजी सूची के लिए 404 |

## व्यक्ति फ़ील्ड {#person-fields}

बेस पाथ: `/membership/personfields`

चर्च के कस्टम व्यक्ति फ़ील्ड की परिभाषाएँ। फ़ील्ड प्रकार, मान प्रारूप, और उनसे लोगों को फ़िल्टर करने के तरीके के लिए [कस्टम व्यक्ति फ़ील्ड](../custom-fields.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | चर्च के कस्टम व्यक्ति फ़ील्ड सूचीबद्ध करें, `sort` और फिर `name` के अनुसार क्रमबद्ध। जिन फ़ील्ड का अपना `permissions.view` कॉलर पूरा नहीं करता, वे छोड़ दिए जाते हैं |
| POST | `/` | JWT | People.Edit | फ़ील्ड बनाएँ या अपडेट करें (batch)। हर आइटम: `{ name, fieldType, choices, sort }`। अपडेट हर गुण बदल देता है, इसलिए `choices` छोड़ने पर वह साफ़ हो जाता है। जिस फ़ील्ड का मालिक कोई customization pack है, या जिसकी अपनी अनुमतियाँ हैं, उसे बदलने के लिए Settings.Edit चाहिए (अन्यथा 403) |
| DELETE | `/:id` | JWT | People.Edit | फ़ील्ड और उसके लिए संग्रहीत हर मान हटाएँ। जिस फ़ील्ड का मालिक customization pack है, वह इसके बजाय आर्काइव होता है (मान रखे जाते हैं), और उसके लिए Settings.Edit चाहिए |

नवंबर 2026 से ये व्यक्ति फ़ील्ड `entityType` `person` के साथ [कस्टम फ़ील्ड](#custom-fields) के रूप में संग्रहीत होते हैं, इसलिए यह संसाधन और `/personfieldvalues` नए फ़ील्ड के साथ-साथ काम करते रहते हैं।

## व्यक्ति फ़ील्ड मान {#person-field-values}

बेस पाथ: `/membership/personfieldvalues`

हर व्यक्ति के लिए हर कस्टम फ़ील्ड का संग्रहीत मान, हमेशा स्ट्रिंग के रूप में। देखें [कस्टम व्यक्ति फ़ील्ड](../custom-fields.md#field-values)।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | एक व्यक्ति के लिए संग्रहीत हर कस्टम फ़ील्ड मान |
| GET | `/field/:fieldId` | JWT | People.View | एक फ़ील्ड का मान, उन सभी लोगों के लिए जिनके पास वह है |
| POST | `/` | JWT | People.Edit | मान सेट करें या साफ़ करें (batch)। हर आइटम: `{ personId, fieldId, value }`। मान व्यक्ति और फ़ील्ड से मेल खाकर मिलाए जाते हैं, इसलिए मौजूदा मान बदल दिया जाता है, और खाली `value` उसे हटा देता है। अनुरोध में नामित हर व्यक्ति के लिए अब संग्रहीत हर मान लौटाता है |

## कस्टमाइज़ेशन {#customizations}

बेस पाथ: `/membership/customizations`

चर्च के कस्टमाइज़ेशन पैक: JSON मैनिफ़ेस्ट जो कस्टम फ़ील्ड घोषित करते हैं और उन्हें B1 Admin स्क्रीन पर रखते हैं। मैनिफ़ेस्ट प्रारूप के लिए [कस्टमाइज़ेशन](../../../b1-admin/settings/customizations.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | रेंडर करने के लिए चर्च के सक्षम पैक क्रम में। कमज़ोर ETag भेजता है, इसलिए अपरिवर्तित सेट 304 के रूप में लौटता है |
| GET | `/` | JWT | Settings.Edit | हर पैक, उसके नवीनतम संस्करण, सक्षम स्थिति और क्रम के साथ |
| GET | `/:packId/history` | JWT | Settings.Edit | एक पैक का हर सहेजा गया संस्करण |
| POST | `/validate` | JWT | Settings.Edit | बिना सहेजे मैनिफ़ेस्ट जाँचें। बॉडी: `{ manifest }` (एक ऑब्जेक्ट) या `{ manifestJson }` (एक स्ट्रिंग), साथ में वैकल्पिक `packId`। `{ valid, errors, warnings, impact }` लौटाता है, जहाँ `impact` बताता है कि प्रकाशित करने से पैक के नवीनतम संस्करण के मुकाबले क्या बदलेगा |
| POST | `/publish` | JWT | Settings.Edit | नया संस्करण जाँचें और सहेजें। बॉडी `/validate` जैसी, साथ में वैकल्पिक `name` और `sort`। अमान्य होने पर त्रुटियों के साथ 400। प्रकाशन पैक के फ़ील्ड बनाता या अपडेट करता है और जो फ़ील्ड अब घोषित नहीं हैं उन्हें आर्काइव करता है (मान रखे जाते हैं)। `{ customization, impact, warnings, fieldSync }` लौटाता है |
| POST | `/reorder` | JWT | Settings.Edit | पैक का क्रम सेट करें। बॉडी: `{ packIds }`। जब दो पैक एक ही चीज़ परिभाषित करते हैं, तो बाद वाला पैक जीतता है |
| POST | `/:packId/toggle` | JWT | Settings.Edit | पैक सक्षम या अक्षम करें। बॉडी: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | पुराने संस्करण को पैक का नवीनतम संस्करण बनाकर सहेजें |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | एक रिकॉर्ड के लिए पैक की webhook क्रिया चलाएँ। बॉडी: `{ webhookKey, entityType, entityId, packId? }`। उस key वाले चर्च के सक्रिय [वेबहुक](#webhooks) को `customization.action` इवेंट भेजता है। उस ऑब्जेक्ट की स्क्रीन पर क्रिया वाला कोई सक्षम पैक न होने पर 403; मेल खाने वाला वेबहुक सेट न होने पर 404 |
| DELETE | `/:packId` | JWT | Settings.Edit | पैक और उसका इतिहास हटाएँ। केवल उस पैक द्वारा परिभाषित फ़ील्ड आर्काइव होते हैं; उनके मान रखे जाते हैं |

## कस्टम फ़ील्ड {#custom-fields}

बेस पाथ: `/membership/customfields`

किसी भी ऑब्जेक्ट प्रकार पर कस्टम फ़ील्ड परिभाषाएँ (`person`, `group`, `fund`, `donation`, `campaign`, और [कस्टमाइज़ेशन](../../../b1-admin/settings/customizations.md#objects-and-native-fields) में सूचीबद्ध अन्य)। पहुँच ऑब्जेक्ट के अपने view और edit अनुमतियों का पालन करती है, और फ़ील्ड का `config.permissions` उसे और सीमित कर सकता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | चर्च के फ़ील्ड, एक ऑब्जेक्ट प्रकार के लिए, या हर उस प्रकार के लिए जिसे कॉलर देख सकता है। आर्काइव किए गए फ़ील्ड `includeArchived=true` न होने पर छोड़ दिए जाते हैं। अज्ञात `entityType` पर 400 |
| POST | `/` | JWT | Object edit | एक फ़ील्ड या उनकी ऐरे बनाएँ या अपडेट करें। `id` रहित आइटम `entityType` और key से मौजूदा फ़ील्ड से मेल खाता है। पैक के मालिक फ़ील्ड, और फ़ील्ड का `config.permissions` या `config.memberApp`, के लिए Settings.Edit चाहिए |
| DELETE | `/:id?purge=` | JWT | Object edit | फ़ील्ड आर्काइव करें (मान रखे जाते हैं)। `purge=true` (Settings.Edit) फ़ील्ड और हर मान हटा देता है |

## कस्टम फ़ील्ड मान {#custom-field-values}

बेस पाथ: `/membership/customfieldvalues`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | साइन-इन व्यक्ति के अपने मान उन व्यक्ति फ़ील्ड के लिए जो `memberApp` चिह्नित हैं: `{ fields, values }`। हर फ़ील्ड में `key`, `label`, `type`, `mode` (`view` या `edit`) और उसकी इनपुट सेटिंग्स होती हैं; `values` एक फ़ील्ड key को उसके संग्रहीत टेक्स्ट से मैप करता है। जब लॉगिन से कोई व्यक्ति लिंक न हो तो 401 |
| POST | `/self` | JWT | People.EditSelf | साइन-इन व्यक्ति के अपने मान सेट करें। बॉडी: `[{ fieldKey, value }]`, केवल उन फ़ील्ड के लिए जो `edit` चिह्नित हैं। कुछ भी लिखे जाने से पहले हर आइटम की जाँच होती है (पहली समस्या पर 400)। जब चर्च में डायरेक्टरी अनुमोदन समूह हो तो 403; इसके बजाय `custom.<key>` पंक्तियों के साथ `directoryUpdate` कार्य भेजें। वही आकार लौटाता है जो `GET /self` लौटाता है |
| GET | `/:entityType/:entityId` | JWT | Object view | एक रिकॉर्ड के लिए हर वह मान जिसे कॉलर देख सकता है |
| POST | `/query` | JWT | Object view | कई रिकॉर्ड के मान एक साथ। बॉडी: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | मान सेट करें या साफ़ करें (एक आइटम या ऐरे)। कुछ भी लिखे जाने से पहले हर आइटम की ऑब्जेक्ट और फ़ील्ड की edit अनुमति जाँची जाती है |

## भूमिकाएँ {#roles}

बेस पाथ: `/membership/roles`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | ID से भूमिका प्राप्त करें |
| GET | `/church/:churchId` | JWT | Roles.View | किसी चर्च की सभी भूमिकाएँ प्राप्त करें। हर भूमिका में `memberCount` शामिल है, यानी उसमें मौजूद अलग-अलग उपयोगकर्ताओं की संख्या |
| POST | `/` | JWT | Roles.Edit | भूमिकाएँ बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Roles.Edit | भूमिका हटाएँ (उसकी अनुमतियाँ और सदस्य भी हटाता है) |

## भूमिका के सदस्य {#role-members}

बेस पाथ: `/membership/rolemembers`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | किसी भूमिका के सदस्य प्राप्त करें। उपयोगकर्ता विवरण शामिल करने के लिए `?include=users` जोड़ें |
| POST | `/` | JWT | Roles.Edit | भूमिका में सदस्य जोड़ें (ईमेल मौजूद न हो तो उपयोगकर्ता बनाता है) |
| DELETE | `/:id` | JWT | Roles.View | भूमिका का सदस्य हटाएँ |
| DELETE | `/self/:churchId/:userId` | JWT | — | स्वयं को चर्च से हटाएँ |

## भूमिका की अनुमतियाँ {#role-permissions}

बेस पाथ: `/membership/rolepermissions`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | किसी भूमिका की अनुमतियाँ प्राप्त करें ("Everyone" भूमिका के लिए ID के रूप में `null` का उपयोग करें) |
| POST | `/` | JWT | Roles.Edit | भूमिका अनुमतियाँ बनाएँ या अपडेट करें। `Lessons` अनुमति (Lessons.church कैटलॉग संपादित करना) के लिए `400`, जब तक कॉलर सर्वर एडमिन न हो; किसी चर्च की अपनी `Schedules` अनुमति की अनुमति है |
| DELETE | `/:id` | JWT | Roles.Edit | भूमिका अनुमति हटाएँ |

## अनुमतियाँ {#permissions}

बेस पाथ: `/membership/permissions`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | उपलब्ध अनुमतियों की पूरी सूची प्राप्त करें |

हर प्रविष्टि में `apiName`, `section` (सामग्री प्रकार), `action`, और `displaySection` / `displayAction` लेबल होते हैं, जो B1Admin का भूमिका संपादक दिखाता है। हाल की जोड़ें: `MembershipApi` / `People` / `View Names` (**View People Names Only**, People and Groups के अंतर्गत) और `GivingApi` / `Donations` / `Enter` (**Enter Donations**, Donations के अंतर्गत; देखें [दान बैच](./giving.md#donation-batches))।

## फ़ॉर्म {#forms}

बेस पाथ: `/membership/forms`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | सभी फ़ॉर्म की सूची (एडमिन सब देखता है; एडिटर को असाइन किए गए और गैर-सदस्य फ़ॉर्म दिखते हैं) |
| GET | `/:id` | JWT | Form access | ID से फ़ॉर्म प्राप्त करें |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | आर्काइव किए गए फ़ॉर्म की सूची |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | समूह से जुड़े स्टैंड-अलोन फ़ॉर्म (`forms.groupId`), आर्काइव किए हुए को छोड़कर, नाम के अनुसार क्रमबद्ध। `id`, `name`, `description`, और `open` (उपलब्धता अवधि के भीतर) लौटाता है। सदस्यों को केवल खुले फ़ॉर्म मिलते हैं; नेताओं और फ़ॉर्म एडमिन को बंद फ़ॉर्म भी मिलते हैं। समूह पृष्ठ के जुड़े फ़ॉर्म इसी पर चलते हैं |
| GET | `/standalone/:id?churchId=` | JWT | — | स्टैंड-अलोन फ़ॉर्म प्राप्त करें (प्रतिबंधित फ़ॉर्म के लिए प्रमाणीकरण आवश्यक) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | फ़ॉर्म बनाएँ या अपडेट करें। स्टैंड-अलोन फ़ॉर्म वैकल्पिक `photoUrl` (फ़ॉर्म के ऊपर दिखने वाली हेडर फ़ोटो) और `groupId` (जुड़ा समूह) स्वीकार करते हैं |
| POST | `/duplicate/:id` | JWT | Form access | फ़ॉर्म और उसके प्रश्नों की कॉपी बनाएँ, और नया फ़ॉर्म लौटाएँ। कॉपी का नाम मूल नाम में ` (Copy)` जोड़कर रखा जाता है और वह आर्काइव नहीं होती; कॉपी किए गए हर प्रश्न की `showIf` शर्त उस कॉपी किए गए प्रश्न की ओर इशारा करती है जिस पर वह निर्भर है |
| DELETE | `/:id` | JWT | Form access | फ़ॉर्म हटाएँ |

## फ़ॉर्म सबमिशन {#form-submissions}

बेस पाथ: `/membership/formsubmissions`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | सबमिशन की सूची। `?personId=` या `?formId=` से फ़िल्टर करें |
| GET | `/my?include=questions,answers` | JWT | — | स्व-सीमित: साइन-इन किए सदस्य द्वारा सबमिट किए गए या उनके व्यक्ति रिकॉर्ड से जुड़े अधिकतम 50 स्टैंड-अलोन फ़ॉर्म सबमिशन (व्यक्ति फ़ॉर्म नहीं), सबसे नए पहले, हर एक के साथ `form.name` (`contentType` `person`, `contentId` = उनका person id -- जैसे किसी एडमिन के person बदलने के बाद)। `include` हर फ़ॉर्म के प्रश्न और सबमिशन के उत्तर जोड़ता है। यदि उपयोगकर्ता किसी व्यक्ति से लिंक नहीं है तो `401` लौटता है। B1 Me पृष्ठ के **My Forms** अनुभाग को शक्ति देता है |
| GET | `/group/:groupId` | JWT | Leader of the group | समूह के नेताओं के लिए उत्तर: हर जुड़े फ़ॉर्म और पंजीकरण फ़ॉर्म वाले हर समूह इवेंट के लिए एक प्रविष्टि, जिसमें `form`, `event` (`id`, `title`, `start`; केवल इवेंट प्रविष्टियों के लिए), `questions`, और `submissions` (`answers` और `personName` के साथ, गुमनाम होने पर `null`) हों |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | ID से सबमिशन प्राप्त करें। `?include=form,questions,answers` जोड़ें। फ़ॉर्म के जुड़े समूह के नेता, और जिस समूह से इवेंट पंजीकरण जुड़ा है उसके नेता, इसे भी पढ़ सकते हैं |
| GET | `/formId/:formId` | JWT | Form access (view) | किसी फ़ॉर्म के सभी सबमिशन प्राप्त करें (फ़ॉर्म, प्रश्न, उत्तर, और `personName` शामिल: वह व्यक्ति जिससे सबमिशन जुड़ा है या जिसने भेजा है, अज्ञात होने पर null)। फ़ॉर्म के जुड़े समूह के लीडरों को view एक्सेस है |
| POST | `/` | JWT | — | फ़ॉर्म उत्तर सबमिट करें (प्रतिबंधित/अप्रतिबंधित फ़ॉर्म संभालता है, ईमेल सूचनाएँ भेजता है)। जब फ़ॉर्म में `autoCreatePerson` हो, तो ईमेल से Guest व्यक्ति खोजता या बनाता है और सबमिशन को जोड़ता है; जब फ़ॉर्म में `groupId` भी हो, तो उस व्यक्ति को समूह में जोड़ता है; जब `followUpSubject`/`followUpBody` सेट हों, तो सबमिट करने वाले को टेम्पलेट वाला फ़ॉलो-अप ईमेल भेजता है। जब तक कॉलर फ़ॉर्म प्रबंधित न कर सके, `submittedBy` हमेशा साइन-इन किए सदस्य के व्यक्ति पर सेट होता है (गुमनाम सबमिशन के लिए खाली छोड़ा जाता है) |
| POST | `/:id/person` | JWT | Form access | सबमिशन को किसी व्यक्ति से जोड़ें, या जोड़ हटाएँ। बॉडी: `{ personId }`। व्यक्ति id के साथ (यदि वह व्यक्ति चर्च में न हो तो 400) सबमिशन का `contentType` `person` और `contentId` व्यक्ति का id बन जाता है। `null` के साथ सबमिशन फिर `contentType` `form` पर लौटता है, `contentId` के रूप में फ़ॉर्म का id, और `submittedBy` साफ़ हो जाता है। दोनों ही स्थितियों में कॉलर `revisedBy` के रूप में दर्ज होता है। अपडेट किया गया सबमिशन लौटाता है; न होने पर 404 |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | सबमिशन और उसके उत्तर हटाएँ |

## प्रश्न {#questions}

बेस पाथ: `/membership/questions`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | किसी फ़ॉर्म के प्रश्नों की सूची। `?formId=` आवश्यक |
| GET | `/:id` | JWT | Form access | ID से प्रश्न प्राप्त करें |
| GET | `/unrestricted?formId=` | JWT | — | अप्रतिबंधित फ़ॉर्म के प्रश्न प्राप्त करें |
| GET | `/sort/:id/up` | JWT | — | प्रश्न को क्रम में ऊपर ले जाएँ |
| GET | `/sort/:id/down` | JWT | — | प्रश्न को क्रम में नीचे ले जाएँ |
| POST | `/` | JWT | Form access | प्रश्न बनाएँ या अपडेट करें (क्रम स्वतः तय होता है) |
| DELETE | `/:id?formId=` | JWT | Form access | प्रश्न हटाएँ |

प्रश्न का वैकल्पिक `showIf` (`{ questionId, value }`, या `null`) उसे शर्तीय बनाता है: फ़ॉर्म उसे तभी दिखाता है जब प्रश्न `questionId` का उत्तर दिया गया हो, या जब `value` सेट हो, तो उस मान के साथ उत्तर दिया गया हो (Checkbox ट्रिगर के लिए, जब `value` चुने गए विकल्पों में हो)। `@churchapps/apphelper` में फ़ॉर्म रेंडरर (`QuestionVisibility`) पूरी न होने वाली शर्तों वाले प्रश्न छिपाता है, उन्हें आवश्यक-उत्तर और भुगतान जाँच में छोड़ता है, और उनके उत्तर सबमिशन से हटा देता है। जो शर्त किसी हटाए गए प्रश्न की ओर इशारा करती है, उसे अनदेखा किया जाता है।

## उत्तर {#answers}

बेस पाथ: `/membership/answers`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | उत्तरों की सूची। `?formSubmissionId=` से फ़िल्टर करें |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | उत्तर बनाएँ या अपडेट करें |

## सदस्य अनुमतियाँ {#member-permissions}

बेस पाथ: `/membership/memberpermissions`

हर सदस्य की विशेष फ़ॉर्म तक पहुँच को नियंत्रित करता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | ID से सदस्य अनुमति प्राप्त करें |
| GET | `/member/:id` | JWT | Form access | किसी सदस्य की सभी फ़ॉर्म अनुमतियाँ प्राप्त करें |
| GET | `/form/:id` | JWT | Form access | किसी फ़ॉर्म की सभी सदस्य अनुमतियाँ प्राप्त करें |
| GET | `/form/:id/my` | JWT | Form access | किसी फ़ॉर्म के लिए वर्तमान उपयोगकर्ता की अनुमति प्राप्त करें |
| POST | `/` | JWT | Form access | सदस्य अनुमतियाँ बनाएँ या अपडेट करें |
| DELETE | `/:id?formId=` | JWT | Form access | सदस्य अनुमति हटाएँ |
| DELETE | `/member/:id?formId=` | JWT | Form access | किसी फ़ॉर्म पर किसी सदस्य की सभी अनुमतियाँ हटाएँ |

## सेटिंग्स {#settings}

बेस पाथ: `/membership/settings`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | चर्च की सभी सेटिंग्स प्राप्त करें |
| GET | `/public/:churchId` | Public | — | किसी चर्च की सार्वजनिक सेटिंग्स प्राप्त करें |
| GET | `/public/:churchId/app-theme` | Public | — | चर्च की ऐप थीम: उसकी सार्वजनिक `appTheme` सेटिंग का मान, JSON के रूप में पार्स किया गया। सेटिंग गायब, सार्वजनिक न होने, या JSON न होने पर `{}` लौटाता है |
| GET | `/public/:churchId/checkin-theme` | Public | — | चर्च की चेक-इन थीम: उसकी सार्वजनिक `checkinTheme` सेटिंग का मान, JSON के रूप में पार्स किया गया। सेटिंग गायब, सार्वजनिक न होने, या JSON न होने पर `{}` लौटाता है |
| POST | `/` | JWT | Settings.Edit | सेटिंग्स सहेजें (base64 छवि अपलोड समर्थित) |
| DELETE | `/:id` | JWT | Settings.Edit | ID से सेटिंग हटाएँ |

## डोमेन {#domains}

बेस पाथ: `/membership/domains`

`authorize`, `hostmap`, `caddy`, और `caddy/init` routes कस्टम-डोमेन प्रॉक्सी और उसे चलाने वालों के लिए हैं, क्लाइंट ऐप्स के लिए नहीं। प्रॉक्सी इन्हें कैसे उपयोग करती है, इसके लिए [Caddy कस्टम-डोमेन प्रॉक्सी](../../deployment/caddy-proxy.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी डोमेन की सूची |
| GET | `/:id` | JWT | — | ID से डोमेन प्राप्त करें |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | नाम से डोमेन खोजें। डोमेन पंजीकृत न होने पर `{}` लौटाता है, और जब वह किसी दूसरे चर्च का हो तो भी, जब तक कॉलर के पास Server.Admin न हो |
| GET | `/public/lookup/:domainName` | Public | — | नाम से सार्वजनिक डोमेन खोज |
| GET | `/public/owner/:domainName?churchId=` | Public | — | हाँ/नहीं जाँच कि डोमेन किसी चर्च का है: जब डोमेन `churchId` पर पंजीकृत हो तो `{ owned: true }`, अन्यथा `{ owned: false }`। यह कभी मालिक चर्च नहीं लौटाता |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | बिना जाँचे गए डोमेन पर हेल्थ चेक चलाएँ। सर्वर की internal API key से मेल खाने वाला `x-internal-key` header, या Server.Admin वाला JWT आवश्यक है (अन्यथा 401) |
| GET | `/authorize?domain=` | Public | — | Caddy प्रॉक्सी द्वारा यह पूछने के लिए बुलाया जाता है कि होस्टनाम पंजीकृत कस्टम डोमेन है या नहीं। जब होस्ट (या `www.` होस्ट के लिए उसका बेयर डोमेन) domains तालिका में हो तो 200 `{ authorized: true }` लौटाता है, अन्यथा 404। Caddy केवल स्टेटस कोड पढ़ता है |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | प्रॉक्सी के sync कार्य द्वारा बुलाया जाता है, जिसके पास JWT नहीं होता। `text/plain` लौटाता है: हर पंजीकृत डोमेन के लिए एक क्रमबद्ध, अद्वितीय पंक्ति, जिसमें डोमेन और वह होस्ट है जिससे वह परोसा जाता है। सर्वर की internal API key से मेल खाने वाला `x-internal-key` header, या Server.Admin वाला JWT आवश्यक है |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | ऑपरेटरों के लिए। पंजीकृत डोमेन से प्रॉक्सी की रूट सूची फिर से बनाता है, सर्वर के Caddy admin API कॉन्फ़िगर होने पर उसे वहाँ भेजता है, और उत्पन्न कॉन्फ़िग JSON के रूप में लौटाता है। मेल खाने वाला `x-internal-key` header या Server.Admin वाला JWT आवश्यक है (अन्यथा 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | ऑपरेटरों के लिए। Caddy का आधार कॉन्फ़िग (certificate storage, TLS नीति, HTTPS proxy server, और HTTP redirect server) उसके admin API के माध्यम से लिखता है और `{ success, results }` लौटाता है, विफलता पर `error` और `step` जोड़कर। सर्वर पर Caddy admin API कॉन्फ़िगर न होने पर कुछ नहीं करता। वही guard जो `/caddy` पर है |
| POST | `/` | JWT | Settings.Edit | डोमेन बनाएँ या अपडेट करें (Caddy अपडेट शुरू करता है) |
| DELETE | `/:id` | JWT | Settings.Edit | डोमेन हटाएँ |

## साइटें {#sites}

बेस पाथ: `/membership/sites`

किसी चर्च की अतिरिक्त वेबसाइटें, हर एक अपने सबडोमेन के साथ। डोमेन अपने `siteId` के माध्यम से किसी साइट की ओर इशारा करता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च की साइटें नाम के अनुसार क्रमबद्ध सूचीबद्ध करें |
| POST | `/` | JWT | Settings.Edit | साइटें बनाएँ या अपडेट करें (batch)। हर आइटम को `name` और केवल छोटे अक्षरों व अंकों वाला `subDomain` चाहिए (पहले उसे छोटे अक्षरों में बदलकर ट्रिम किया जाता है)। चर्च और साइट के सबडोमेन एक ही नेमस्पेस साझा करते हैं, इसलिए जो सबडोमेन पहले से किसी चर्च या किसी दूसरी साइट द्वारा उपयोग में है वह अस्वीकार होता है। यदि कोई आइटम विफल हो तो कुछ नहीं सहेजा जाता और `errors` ऐरे के साथ 400 लौटता है |
| DELETE | `/:id` | JWT | Settings.Edit | साइट को उसकी वेबसाइट सामग्री (पेज, ब्लॉक, लिंक, और ग्लोबल स्टाइल) सहित हटाएँ, और उस पर इशारा करने वाले डोमेन का `siteId` साफ़ करें |

## उपयोगकर्ता-चर्च {#user-church}

बेस पाथ: `/membership/userchurch`

उपयोगकर्ताओं और चर्चों के बीच के संबंध का प्रबंधन करता है।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | userId से उपयोगकर्ता-चर्च रिकॉर्ड प्राप्त करें |
| GET | `/personid/:personId` | JWT | — | किसी व्यक्ति से जुड़े उपयोगकर्ता का ईमेल प्राप्त करें |
| GET | `/logins` | JWT | People.View | चर्च में किसी व्यक्ति से जुड़ा हर लॉगिन, सबसे पुराने खाते पहले: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | किसी उपयोगकर्ता के सभी चर्च लोड करें |
| POST | `/` | JWT | — | उपयोगकर्ता-चर्च संबंध बनाएँ |
| PATCH | `/:userId` | JWT | — | अंतिम एक्सेस समय अपडेट करें और एक्सेस लॉग करें |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | उपयोगकर्ता-चर्च रिकॉर्ड हटाएँ |

## दृश्यता प्राथमिकताएँ {#visibility-preferences}

बेस पाथ: `/membership/visibilityPreferences`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | वर्तमान उपयोगकर्ता की दृश्यता प्राथमिकताएँ प्राप्त करें |
| POST | `/` | JWT | — | दृश्यता प्राथमिकताएँ सहेजें (पता, फ़ोन, ईमेल की दृश्यता) |

## क्वेरी {#query}

बेस पाथ: `/membership/query`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | AI का उपयोग करके प्राकृतिक भाषा में सदस्य खोज। बॉडी: `{ text, subDomain, siteUrl }` |

## पैलेट {#palette}

बेस पाथ: `/membership/palette`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | B1Admin के कमांड पैलेट के पीछे का खोज इंडेक्स: `{ items }`, जहाँ हर आइटम `{ n, a, t, u }` है (नाम, वैकल्पिक उपनाम, प्रकार, और लक्ष्य पथ)। `t` `do` (एक क्रिया), `jump` (एक पृष्ठ), `person`, `group`, `plan`, या `fund` है। केवल वही शामिल होता है जो कॉलर खोल सकता है: लोगों के लिए People.View चाहिए, योजनाओं के लिए Plans.Edit या किसी सेवकाई समूह की सदस्यता, फ़ंड के लिए Donations.ViewSummary, और क्रिया व पृष्ठ प्रविष्टियाँ कॉलर की बाकी अनुमतियों का पालन करती हैं। समूह हमेशा शामिल होते हैं |

## क्लाइंट त्रुटियाँ {#client-errors}

बेस पाथ: `/membership/clientErrors`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | क्लाइंट-साइड त्रुटि लॉग करें |

## वेबहुक {#webhooks}

बेस पाथ: `/membership/webhooks`

किसी चर्च की आउटबाउंड वेबहुक सदस्यताएँ प्रबंधित करें और उनकी डिलीवरी देखें। इवेंट सूची, पेलोड प्रारूप, हस्ताक्षर, कनेक्टर प्रकार, और पुनः प्रयास नियमों के लिए [वेबहुक](../webhooks.md) देखें।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | चर्च के वेबहुक, सबसे नए पहले। हस्ताक्षर करने वाला `secret` छोड़ दिया जाता है |
| GET | `/events` | JWT | Settings.Edit | वैध इवेंट नाम, `{ groups, all }` के रूप में: `groups` हर इकाई को उसके इवेंट से मैप करता है और `all` सपाट सूची है |
| GET | `/:id` | JWT | Settings.Edit | एक वेबहुक, उसके `secret` के बिना। न मिलने पर 404 |
| GET | `/:id/deliveries` | JWT | Settings.Edit | वेबहुक की सबसे हाल की 50 डिलीवरी, सबसे नई पहले |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | एक डिलीवरी, भेजे गए पेलोड और मिले उत्तर के साथ। न मिलने पर 404 |
| POST | `/` | JWT | Settings.Edit | एक वेबहुक बनाएँ (`id` रहित) या अपडेट करें (`id` सहित)। बॉडी एक ऑब्जेक्ट है, ऐरे नहीं: `{ name, url, events, active, connectorType, connectorConfig }`। `events` में कम से कम एक वैध इवेंट नाम चाहिए और `url` सार्वजनिक `https` पता होना चाहिए (अन्यथा 400)। `connectorType` `standard` (डिफ़ॉल्ट), `slack`, `discord`, या `mailchimp` है। हस्ताक्षर करने वाला `secret` केवल वेबहुक बनने पर उत्तर में होता है, और `mailchimp` वेबहुक के लिए नहीं। जो वेबहुक मौजूद नहीं उसे अपडेट करने पर 404 |
| POST | `/:id/test` | JWT | Settings.Edit | अभी एक नमूना इवेंट भेजें और `responseStatus` और `responseBody` के साथ डिलीवरी लौटाएँ। बॉडी: `{ event }` (वैकल्पिक; यदि वह वेबहुक के इवेंटों में से नहीं है, तो पहला सदस्यता वाला इवेंट उपयोग होता है)। `mailchimp` वेबहुक के सहेजे गए क्रेडेंशियल जाँचे जाते हैं। न मिलने पर 404 |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | हस्ताक्षर का secret बदलें और `{ id, secret }` लौटाएँ। नया मान केवल इसी बार लौटाया जाता है। न मिलने पर 404 |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | किसी पुरानी डिलीवरी के समान इवेंट और पेलोड वाली नई डिलीवरी कतार में डालें, और उसे लौटाएँ। न मिलने पर 404 |
| DELETE | `/:id` | JWT | Settings.Edit | वेबहुक हटाएँ |

## ऑडिट लॉग {#audit-logs}

बेस पाथ: `/membership/auditlogs`

ऑडिट लॉग रिकॉर्ड करता है कि किसने क्या बदला। हर प्रविष्टि में `userId`, `category`, `action`, `entityType`, `entityId`, `details` (एक JSON स्ट्रिंग), `ipAddress`, `module`, `batchId`, और `created` होते हैं।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | चर्च के ऑडिट लॉग में खोजें, सबसे नए पहले। हर फ़िल्टर वैकल्पिक है। `{ logs, count, limit, offset }` लौटाता है, जहाँ `count` मेल खाने वाली प्रविष्टियों की कुल संख्या है। `limit` डिफ़ॉल्ट 100 है और 1,000 तक सीमित है |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | एक id की प्रविष्टियाँ, सबसे नई पहले: वे जिनका `entityType` `person` और `entityId` वह id है, साथ में वे जिनका `userId` वह id है। `limit` डिफ़ॉल्ट 100 है और 1,000 तक सीमित है |

## बैच {#batches}

बेस पाथ: `/membership/batches`

बैच बदलावों के एक दौर को एक साथ समीक्षा और पूर्ववत करने योग्य बनाता है। `POST /` से एक खोलें, हर सहेजने या हटाने पर उसका id `X-Batch-Id` header में भेजें, फिर उसे पूरा करें। जब तक header मौजूद है, API अनुरोध द्वारा छुए गए हर रिकॉर्ड की पहले और बाद की स्थिति दर्ज करता है। केवल वे routes यह header स्वीकार करते हैं जिन्हें पूर्ववत किया जा सकता है (बाकी 400 `Route is not batch-capable` लौटाते हैं), और जो बैच अज्ञात, बंद, या किसी दूसरे चर्च का हो वह 403 लौटाता है। लोगों और समूह सदस्यों के bulk routes अपना बैच स्वयं खोलते और पूरा करते हैं, और अपना `batchId` लौटाते हैं।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | चर्च के बैच, सबसे नए पहले (500 तक) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: बैच और उसके अंतर्गत दर्ज ऑडिट लॉग प्रविष्टियाँ, सबसे पुरानी पहले। न मिलने पर 404 |
| POST | `/` | JWT | — | कॉलर के स्वामित्व वाला बैच खोलें। बॉडी: `{ label, source }` (दोनों वैकल्पिक)। उसके `id` और `open` स्थिति के साथ बैच लौटाता है |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | खुला बैच बंद करें और सहेजें कि उसने कितनी प्रविष्टियाँ दर्ज कीं। बैच खुला न होने पर 400, न मिलने पर 404 |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | पूरे हो चुके बैच को उलटें। हर रिकॉर्ड बैच से पहले की स्थिति में लौटता है, और जो रिकॉर्ड बैच के बाद फिर बदल चुका है उसे छोड़ दिया जाता है। `{ restored, skippedConflicts, failed, status }` लौटाता है, जहाँ `status` `undone` या `partial` है। बैच पूरा न होने या 30 दिन से पहले बनने पर 400, न मिलने पर 404 |

## GDPR {#gdpr}

बेस पाथ: `/membership/gdpr`

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | एक व्यक्ति के बारे में सब कुछ जो सभी मॉड्यूलों में संग्रहीत है, एक JSON ऑब्जेक्ट में: व्यक्ति और परिवार, समूह और जॉइन अनुरोध, दृश्यता प्राथमिकताएँ, कस्टम फ़ील्ड मान, फ़ॉर्म अनुमतियाँ और सबमिशन (उत्तर सहित), दान और भुगतान रिकॉर्ड, विज़िट, डिवाइस, सूचनाएँ, नोट्स, सेवा असाइनमेंट, ब्लॉकआउट तारीखें और कार्य, पंजीकरण, इवेंट RSVP और बुकिंग, और दस्तावेज़। निजी संदेश छोड़ दिए जाते हैं। गोपनीय नोट केवल तभी शामिल होते हैं जब कॉलर के पास People.ViewConfidentialNotes भी हो; `confidentialNotesIncluded` बताता है कि वे शामिल हुए या नहीं |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | एक व्यक्ति का व्यक्तिगत डेटा मिटाएँ। व्यक्ति रिकॉर्ड बना रहता है पर उसका नाम बदला जाता है (पहला नाम `Anonymized`, अंतिम नाम `User`), उसके संपर्क और निजी फ़ील्ड चले जाते हैं, और वह हटाया और opted out चिह्नित होता है। समूह सदस्यताएँ, भुगतान विधियाँ और सदस्यताएँ, डिवाइस, सूचनाएँ, निजी संदेश, सेवा असाइनमेंट, ब्लॉकआउट तारीखें, पंजीकरण, दस्तावेज़, और फ़ोटो हटाए जाते हैं। दान और विज़िट व्यक्ति के बिना रखे जाते हैं, और व्यक्ति द्वारा पोस्ट किए गए संदेशों का पाठ साफ़ होता है। व्यक्ति का लॉगिन इस चर्च से हटता है, और जब कोई दूसरा चर्च उसे उपयोग न करे तो पूरी तरह हटाया जाता है। व्यक्ति चर्च का एकमात्र Domain Admin हो तो 400 लौटता है। `person.destroyed` भेजता है। यह पलटा नहीं जा सकता |

## सर्वर स्वास्थ्य {#server-health}

बेस पाथ: `/membership/serverHealth`

सर्वर चलाने वाले के लिए डायग्नोस्टिक्स, जो सर्वर एडमिन पेज उपयोग करता है। हर route को Server.Admin अनुमति चाहिए, जिसे कोई चर्च भूमिका या API key scope नहीं देता।

| विधि | पाथ | Auth | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | कॉन्फ़िगरेशन चेकलिस्ट: `{ environment, groups }`, जहाँ हर समूह आइटमों को `{ key, label, configured, detail }` के रूप में सूचीबद्ध करता है। बताता है कि हर सेटिंग मौजूद है या नहीं (सीक्रेट, मेल, स्टोरेज, तृतीय-पक्ष keys, मॉड्यूल URLs, डेटाबेस कनेक्शन), और कभी किसी सीक्रेट का मान नहीं लौटाता। `detail` केवल गैर-गोपनीय नाम रखता है, जैसे environment, मेल सिस्टम, और फ़ाइल स्टोर |
| GET | `/jobs` | JWT | Server.Admin | निर्धारित कार्य की स्थिति: `{ latest, recentFailures }`, हर कार्य का सबसे हाल का रन और 25 सबसे हाल के विफल रन |
| GET | `/today` | JWT | Server.Admin | वे समस्याएँ जिन्हें अभी किसी व्यक्ति की ज़रूरत है: `{ jobs: { problems, recorded, githubUnknown } }`। `problems` में वे निर्धारित जॉब होते हैं जो रुक गए हैं या लगातार विफल हो रहे हैं, `{ job, runsOn, lastSuccess? }` के रूप में (`runsOn` है `AWS` या `GitHub`); `recorded` `false` होता है जब अभी कोई जॉब नहीं चला; और `githubUnknown` `true` होता है जब GitHub से पूछा नहीं जा सका |
| GET | `/migrations` | JWT | Server.Admin | पुरानी क्लाइंट के लिए रखा गया। `{ environment, storage: "sqlite", modules: [] }` लौटाता है। Api अपनी डेटाबेस फ़ाइलें स्वयं अपग्रेड करता है, इसलिए सूचीबद्ध या चलाने के लिए कुछ नहीं है |

## संबंधित पृष्ठ

- [प्रमाणीकरण और अनुमतियाँ](./authentication.md) — लॉगिन प्रवाह, JWT, OAuth, अनुमति मॉडल
- [उपस्थिति एंडपॉइंट्स](./attendance.md) — सेवा और विज़िट ट्रैकिंग
- [मॉड्यूल संरचना](../module-structure.md) — कोड संगठन के पैटर्न
