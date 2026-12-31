---
title: "उपस्थिति एंडपॉइंट्स"
description: "B1 Admin और B1 Checkin के लिए उपस्थिति API संदर्भ: सेवाएँ, सेवा समय, सत्र, विज़िट, चेक-इन और चेक-आउट, headcounts, और label templates।"
---

# उपस्थिति एंडपॉइंट्स

<div class="article-intro">

उपस्थिति (Attendance) मॉड्यूल सेवाओं, सेवा समय, उपस्थिति सत्रों, विज़िटों और विज़िट सत्रों का प्रबंधन करता है, साथ ही headcounts और चेक-इन label templates का भी। यह ट्रैक करने का आधार देता है कि किस व्यक्ति ने किस सेवा या समूह की बैठक में भाग लिया, चेक-इन और चेक-आउट कार्यप्रवाह का समर्थन करता है (चेक-इन किए गए व्यक्ति के परिवार के वयस्कों को टेक्स्ट करना सहित), और उपस्थिति के रुझान और सारांश रिपोर्ट प्रदान करता है। कैंपस अब Membership मॉड्यूल में प्रबंधित होते हैं; यहाँ के कैंपस रूट केवल-पढ़ने योग्य हैं।

</div>

**Base path:** `/attendance`

## Campuses

Base path: `/attendance/campuses`

अप्रचलित और केवल-पढ़ने योग्य। कैंपस अब Membership मॉड्यूल में प्रबंधित होते हैं: उन्हें `/membership/campuses` (Settings.Edit) के माध्यम से बनाएँ, अपडेट करें और हटाएँ, जिसका विवरण [Membership Endpoints](./membership.md) पेज पर है। नीचे के दो रूट मॉड्यूल की अपनी जमी हुई (frozen) कैंपस सूची पढ़ते हैं, जिसे हटाया जाने वाला है, इसलिए नए integrations को कैंपस `/membership/campuses` से भी पढ़ने चाहिए। `POST /attendance/campuses` और `DELETE /attendance/campuses/:id` अब मौजूद नहीं हैं।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | चर्च के सभी कैंपस सूचीबद्ध करें |
| GET | `/:id` | JWT | — | ID के आधार पर कैंपस प्राप्त करें |

## Services

Base path: `/attendance/services`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी सेवाएँ सूचीबद्ध करें (कैंपस की जानकारी सहित) |
| GET | `/:id` | JWT | — | ID के आधार पर सेवा प्राप्त करें |
| GET | `/search?campusId=` | JWT | — | कैंपस ID के आधार पर सेवाएँ खोजें |
| POST | `/` | JWT | Services.Edit | सेवाएँ बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Services.Edit | सेवा हटाएँ |

### उदाहरण: कैंपस के आधार पर सेवाएँ खोजें

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## Service Times {#service-times}

Base path: `/attendance/servicetimes`

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी सेवा समय सूचीबद्ध करें। `?serviceId=` से फ़िल्टर करें। समूह डेटा जोड़ने के लिए `?include=groups` जोड़ें। प्रत्येक पंक्ति में एक गणना किया गया `checkinOpen` बूलियन शामिल होता है (केवल तभी `false` जब सेवा समय का चेक-इन शेड्यूल हो और उसकी विंडो अभी बंद हो)। यह विंडो सेवा के कैंपस के समय क्षेत्र में मापी जाती है, फिर चर्च के समय क्षेत्र में, फिर पहले कैंपस में जिसका समय क्षेत्र हो, और अंत में `America/New_York` में |
| GET | `/:id` | JWT | — | ID के आधार पर सेवा समय प्राप्त करें |
| GET | `/search?campusId=&serviceId=` | JWT | — | कैंपस और सेवा के आधार पर सेवा समय खोजें |
| GET | `/public/:churchId` | Public | — | किसी चर्च के लिए कैंपस → सेवा → समय का ट्री प्राप्त करें। यह वेबसाइट बिल्डर के `serviceTimes` एलिमेंट को शक्ति देता है |
| POST | `/` | JWT | Services.Edit | सेवा समय बनाएँ या अपडेट करें। वैकल्पिक शेड्यूल फ़ील्ड: `dayOfWeek` (0 = रविवार … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (आरंभ से पहले), `checkinCloseMinutes` (समाप्ति के बाद)। चेक-इन का समय तभी सीमित होता है जब `dayOfWeek` और `startTime` दोनों सेट हों |
| DELETE | `/:id` | JWT | Services.Edit | सेवा समय हटाएँ |

## Group Service Times

Base path: `/attendance/groupservicetimes`

समूहों को विशिष्ट सेवा समय से जोड़ता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | सभी समूह-सेवा समय संबंध सूचीबद्ध करें। सेवा के नाम सहित संबंध पाने के लिए `?groupId=` से फ़िल्टर करें |
| GET | `/:id` | JWT | — | ID के आधार पर समूह-सेवा समय संबंध प्राप्त करें |
| POST | `/` | JWT | Services.Edit | समूह-सेवा समय संबंध बनाएँ या अपडेट करें |
| DELETE | `/:id` | JWT | Services.Edit | समूह-सेवा समय संबंध हटाएँ |

## Attendance Records

Base path: `/attendance/attendancerecords`

रिपोर्टिंग और प्रदर्शन के लिए उपस्थिति डेटा के केवल-पढ़ने योग्य (read-only) समेकित दृश्य प्रदान करता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | किसी व्यक्ति के लिए उपस्थिति रिकॉर्ड लोड करें। `?personId=` आवश्यक है |
| GET | `/my` | JWT | — | स्व-सीमित: साइन-इन सदस्य के अपने पिछले 12 महीनों के उपस्थिति रिकॉर्ड, सबसे नए पहले। यदि उपयोगकर्ता किसी व्यक्ति से जुड़ा नहीं है तो `401` लौटाता है। B1 Me पेज के **My Attendance** अनुभाग को डेटा देता है |
| GET | `/tree` | JWT | — | पूरा उपस्थिति ट्री लोड करें (कैंपस, सेवाएँ, सेवा समय, समूह) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | वैकल्पिक फ़िल्टर के साथ उपस्थिति रुझान डेटा लोड करें |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | किसी दिए गए सप्ताह में किसी सेवा के लिए समूह उपस्थिति लोड करें |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | पिछले `weeks` हफ़्तों में तारीख वाले सत्रों पर हर समूह का उपस्थिति सारांश (डिफ़ॉल्ट 13, न्यूनतम 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`। `averageAttendance` प्रति सत्र विज़िट है, जो एक दशमलव तक गोल किया जाता है। जिन समूहों का इस अवधि में कोई सत्र नहीं है, वे छोड़ दिए जाते हैं |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | सेवा समय पर असाइन हर समूह के लिए, उस तारीख का `{ groupId, sessionId, attendanceCount }` लौटाएँ (`date` का प्रारूप `YYYY-MM-DD` है; यदि समूह का कोई सत्र नहीं है तो `sessionId` null होता है)। B1Admin के **Who Still Needs Attendance** डायलॉग को डेटा देता है |
| GET | `/engagement?start=&end=` | JWT | Attendance.View और People.View | दी गई तारीख सीमा के लिए सहभागिता सारांश (`start`/`end` `YYYY-MM-DD` हैं, दोनों समावेशी), ठीक उतनी ही लंबी पिछली अवधि से तुलना करते हुए। लौटाता है `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`। स्वयंसेवक डेटा (`ministries`, हर व्यक्ति का `volunteer` फ़्लैग) तभी भरा जाता है जब कॉलर के पास Plans.Edit भी हो; अन्यथा `hasServing` `false` और `volunteer` `null` होता है। गायब या अमान्य तारीख, या 1–366 दिनों के बाहर की सीमा, `400` लौटाती है; अनुमतियाँ न होने पर `403`। B1Admin के **Engagement** टैब को सहायता देता है |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | फ़िल्टर (कैंपस, सेवा, सेवा समय, समूह, तारीख सीमा) के साथ उपस्थिति रिकॉर्ड खोजें |

### उदाहरण: उपस्थिति रुझान

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sessions

Base path: `/attendance/sessions`

समूह लीडर बिना किसी उपस्थिति अनुमति के अपने समूहों के सत्र बना और अपडेट कर सकते हैं, और किसी समूह के सदस्य और लीडर उस समूह के सत्र सूचीबद्ध कर सकते हैं।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | सभी सत्र सूचीबद्ध करें। `?groupId=` से फ़िल्टर करें (नाम सहित), या एक दिन की एक सेवा समय के लिए `?serviceTimeId=&date=` से (`date` `YYYY-MM-DD` रूप में होना चाहिए, अन्यथा `400`; `groupId` भेजे जाने पर अनदेखा)। Attendance.View के बिना, कॉलर को उस समूह का `groupId` देना होगा जिसका वह सदस्य या लीडर है |
| GET | `/:id` | JWT | Attendance.View | ID के आधार पर सत्र प्राप्त करें |
| POST | `/` | JWT | Attendance.Edit or Group Leader | सत्र बनाएँ या अपडेट करें। समूह लीडर अपने समूहों के सत्र सहेज सकते हैं |
| DELETE | `/:id` | JWT | Attendance.Edit | सत्र हटाएँ |

## Visits

Base path: `/attendance/visits`

व्यक्तिगत विज़िट रिकॉर्ड (किसी विशिष्ट तारीख को उपस्थित व्यक्ति) प्रबंधित करता है और चेक-इन कार्यप्रवाह प्रदान करता है।

`b1s_` स्टेशन कुंजी से प्रमाणित होता है (उपयोगकर्ता JWT से नहीं), वह B1Checkin टैबलेट जो प्रबंधित स्टेशन के रूप में पंजीकृत है (देखें [प्रबंधित चेक-इन स्टेशन](../../architecture/check-ins.md#managed-check-in-stations))। स्टेशन कुंजी केवल उन किओस्क रूट पर स्वीकार होती है जो उसके मोड द्वारा अनुमत हैं: `GET /checkin`, `/active`, `/code/:code`, और `/availability`, और `POST /checkin` तथा `/checkout`। `/station`, `/move`, `/correct`, और `/attendance/checkin/page` तथा `/broadcast` रूट इसे हमेशा अस्वीकार करते हैं।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | सभी विज़िट सूचीबद्ध करें। `?personId=` से फ़िल्टर करें |
| GET | `/:id` | JWT | Attendance.View | ID के आधार पर विज़िट प्राप्त करें। वह मौजूद न हो तो `404` |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | किसी सेवा में लोगों के लिए चेक-इन डेटा लोड करें। अंतिम दर्ज की गई तारीख के विज़िट सत्रों सहित विज़िट लौटाता है |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | वर्तमान विज़िट (देखें [नीचे](#current-visits)) जो चेक-आउट नहीं हुईं, कॉमा से अलग किए गए व्यक्ति ID की सूची के लिए। हर विज़िट में उसके `visitSessions` शामिल होते हैं, और हर एक के साथ उसका `session`। `peopleIds` खाली होने पर `400` |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | वर्तमान विज़िट (देखें [नीचे](#current-visits)) जो चेक-आउट नहीं हुईं और सुरक्षा कोड `code` रखती हैं (केस-इनसेंसिटिव), `visitSessions` और उनके `session` के साथ। चेक-आउट पर एक ही कोड के तहत चेक-इन किए सभी लोगों को खोजने के लिए उपयोग होता है |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | विज़िट के व्यक्ति के परिवार के वयस्क (वे परिवार के सदस्य जिनकी भूमिका `Child` नहीं है): `[{ personId, name, mobilePhone }]`। विज़िट न मिलने पर `[]` लौटता है |
| POST | `/` | JWT | Attendance.Edit | विज़िट बनाएँ या अपडेट करें |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | चेक-इन डेटा सबमिट करें। परिवार की आज की विज़िट को जगह पर अपडेट करता है, भेजे गए डेटा से मेल खाने के लिए विज़िट सत्र जोड़ता, बदलता और हटाता है। जो विज़िट पहले ही चेक-आउट हो चुकी हैं उन्हें कभी नहीं छुआ जाता। `attendance.recorded` केवल नई उपस्थिति के लिए भेजा जाता है। `{ streaks, securityCode }` लौटाता है: `streaks` `peopleIds` में हर व्यक्ति ID को उनके लगातार उपस्थित हफ़्तों की संख्या से मैप करता है, इस हफ़्ते तक और इसमें शामिल; `securityCode` इस बैच का 4-अक्षर का कोड है (जो लोग आज पहले से कोड रखते हैं और अनुरोध उसे वापस भेजता है तो दोबारा चेक-इन उसी कोड को रखता है) |
| GET | `/availability?serviceId=` | JWT या स्टेशन कुंजी | Attendance.Checkin या Attendance.Edit | सेवा के समय पर निर्धारित हर समूह के लिए कमरे की स्थिति: `[{ id, closed, full }]`। `full` तब true होता है जब समूह की क्षमता हो और सभी सेवाओं में आज के सक्रिय चेक-इन उसे पहुँच जाएँ। किओस्क का कमरा चयनकर्ता हर 30 सेकंड में इसे पोल करता है। `serviceId` के बिना `400` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View या Attendance.Edit | एक दिन पर एक सेवा के लिए लाइव निगरानी डेटा (`date` `YYYY-MM-DD` है, डिफ़ॉल्ट आज): `{ rooms, times, visits, date, today }`। हर कमरा `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }` है, जहाँ `total` और `volunteers` सभी सेवाओं में उस समूह के आज के सक्रिय चेक-इन गिनते हैं। `visits` में उस दिन की सेवा की हर विज़िट होती है, चेक-आउट हुई हो या नहीं, सबसे नई पहले, `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` और उनके `visitSessions` के साथ; सुरक्षा कोड कभी शामिल नहीं होते। B1Admin के **Live Check-in** को सहायता देता है। `serviceId` के बिना या गलत तारीख के साथ `400` |
| POST | `/correct` | JWT | Attendance.Edit | आज की एक सक्रिय विज़िट का चेक-इन प्रकार बदलें। बॉडी: `{ visitId, personId, from, to }`, जहाँ `from` और `to`, `member`, `guest`, या `volunteer` के अलग-अलग मान हैं (बिना प्रकार की विज़िट `member` मानी जाती है)। `{ corrected: true }` लौटाता है। विज़िट सक्रिय न रहने या उसका प्रकार `from` न होने पर `409` |
| POST | `/move` | JWT | Attendance.Edit | एक सक्रिय विज़िट के सत्र को उसी सेवा समय पर दूसरे समूह में ले जाएँ। बॉडी: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` visitSession का id है)। केवल गंतव्य के लिए क्षमता और अनुपात गेट चलाता है (चेतावनी-मोड के अनुपात की चेतावनियाँ स्वीकार नहीं होतीं, इसलिए वे स्थानांतरण रोक देती हैं), फिर visitSession को आज के गंतव्य समूह के सत्र पर फिर से इंगित करता है, ज़रूरत हो तो उसे बनाकर। विज़िट और उसका सुरक्षा कोड नहीं बदलते। `{ moved: true }` लौटाता है। गंतव्य समूह उस सेवा समय पर निर्धारित न हो तो `400`; विज़िट गायब हो, व्यक्ति पहले से उस समूह में हो, या गेट रोक दे तो `409` |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | विज़िट चेक-आउट करें। बॉडी: `{ visitIds, checkedOutBy?, checkedOutById? }`। हर विज़िट पर `checkoutTime` अभी के समय पर सेट होता है और दर्ज होता है कि उन्हें किसने लिया (`OVERRIDE: ` से शुरू होने वाला `checkedOutBy` अपने पहले 210 अक्षरों तक काटा जाता है और उसके बाद ` [station <apiKeyId>]` या ` [staff <userId>]` जोड़ा जाता है), हर विज़िट के लिए `attendance.checkout` webhook भेजा जाता है, और अपडेट की गई विज़िट लौटाई जाती हैं। खाली `visitIds` पर `[]` लौटता है। `409` के साथ `{ error, notAuthorized: true }` जब `checkedOutBy` या `checkedOutById` किसी ऐसे व्यक्ति से मेल खाए जिसे परिवार ने पिकअप के लिए अनधिकृत चिह्नित किया है, और `checkedOutBy` `OVERRIDE: ` से शुरू न हो; कोई चेक-आउट नहीं होता |
| DELETE | `/:id` | JWT | Attendance.Edit | विज़िट हटाएँ |

### उदाहरण: चेक-इन प्रवाह

**चरण 1 -- मौजूदा चेक-इन डेटा लोड करें:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**चरण 2 -- चेक-इन सबमिट करें:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

यदि लक्षित सेवा समय का चेक-इन शेड्यूल है और उसकी विंडो बंद है (उसी कैंपस-प्राथमिकता वाले समय क्षेत्र क्रम में मापी गई जैसे `checkinOpen` के लिए), तो कुछ भी सहेजा नहीं जाता और प्रतिक्रिया `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }` होती है। क्षमता (capacity) और स्वयंसेवक-अनुपात (volunteer-ratio) के उल्लंघन पर भी 409 लौटता है (`error: "capacity"` या `"ratio"`)। जिन सत्रों पर कोई व्यक्ति आज पहले से है (हर चेक-इन पर फिर से पोस्ट किए गए), उनके लिए विंडो जाँच छोड़ दी जाती है, ताकि किसी परिवार के सदस्य किसी पहले वाले सेवा समय की विंडो बंद होने के बाद भी खुले सेवा समय को जोड़ सकें।

### कौन-सी विज़िट वर्तमान मानी जाती हैं {#current-visits}

चेक-इन रूट्स में "आज" वह कैलेंडर तिथि है जहाँ सेवा होती है (कैंपस का समय क्षेत्र, फिर चर्च का), सर्वर की तिथि नहीं। जो विज़िट अभी खुली है वह चेक-इन के बाद 12 घंटे तक भी वर्तमान मानी जाती है, ताकि आधी रात के बाद चलने वाले इवेंट से बच्चों को लिया जा सके।

## Visit Sessions

Base path: `/attendance/visitsessions`

विज़िट और सत्रों के बीच संबंध प्रबंधित करता है (कि किसी विज़िट के दौरान कोई व्यक्ति किस विशिष्ट सत्र में उपस्थित हुआ)। साथ ही एक त्वरित लॉग एंडपॉइंट और डाउनलोड/एक्सपोर्ट एंडपॉइंट भी प्रदान करता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | विज़िट सत्र सूचीबद्ध करें। `?sessionId=` से फ़िल्टर करें। समूह लीडर अपने समूहों के विज़िट सत्र देख सकते हैं |
| GET | `/:id` | JWT | Attendance.View | ID के आधार पर विज़िट सत्र प्राप्त करें |
| GET | `/download/:sessionId` | JWT | Attendance.View | किसी सत्र की उपस्थिति डाउनलोड करें (उपस्थित/अनुपस्थित स्थिति के साथ व्यक्तियों के नाम लौटाता है) |
| POST | `/` | JWT | Attendance.Edit | विज़िट सत्र बनाएँ या अपडेट करें |
| POST | `/log` | JWT | Attendance.Edit या Group Leader | किसी व्यक्ति की उपस्थिति एक सत्र में त्वरित रूप से लॉग करें। यदि उस दिन उसकी किसी भी विज़िट पर उस सत्र का रिकॉर्ड पहले से है, तो कुछ नहीं जोड़ता; अन्यथा ज़रूरत हो तो विज़िट बनाता है। समूह लीडर अपने समूहों के लिए उपस्थिति लॉग कर सकते हैं |
| DELETE | `/:id` | JWT | Attendance.Edit | ID के आधार पर विज़िट सत्र हटाएँ |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit या Group Leader | किसी व्यक्ति को सत्र से हटाएँ। उस सत्र के लिए व्यक्ति की हर विज़िट सत्र को हटाता है (डुप्लिकेट सहित), और उसकी कोई भी विज़िट जिसमें कोई सत्र न बचे। समूह लीडर अपने समूहों की उपस्थिति हटा सकते हैं |

### उदाहरण: उपस्थिति त्वरित लॉग करें

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### उदाहरण: सत्र की उपस्थिति डाउनलोड करें

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Check-in

Base path: `/attendance/checkin`

चेक-इन के लिए सहायक रूट: वे चर्च सेटिंग्स जिनकी किओस्क को ज़रूरत है, और चेक-इन किए गए लोगों के वयस्कों को टेक्स्ट संदेश। टेक्स्टिंग रूट B1Admin के **Live Check-in** से बुलाए जाते हैं (page parent, emergency broadcast); B1Checkin किओस्क अब टेक्स्ट नहीं भेजता, और स्टेशन कुंजियाँ केवल `GET /settings` बुला सकती हैं। टेक्स्ट चर्च के टेक्स्टिंग प्रदाता के माध्यम से, व्यक्ति के परिवार के हर वयस्क (जिनकी भूमिका `Child` नहीं है) के मोबाइल फ़ोन पर भेजे जाते हैं। जिन वयस्कों के पास मोबाइल फ़ोन नहीं है या जिन्होंने टेक्स्ट से opt-out किया है उन्हें छोड़ दिया जाता है, कई वयस्कों द्वारा साझा किया गया नंबर एक बार ही टेक्स्ट होता है, और एक अनुरोध अधिकतम 500 नंबरों तक पहुँचता है। हर भेजा गया संदेश प्रति प्राप्तकर्ता डिलीवरी लॉग के साथ भेजे गए टेक्स्ट के रूप में सहेजा जाता है। देखें कि चेक-इन एक साथ कैसे फ़िट होते हैं: [Check-Ins](../../architecture/check-ins.md)।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | किओस्क के लिए आवश्यक चर्च सेटिंग्स: `{ gradePromotionDate, checkinAnnouncement }`। सेट न होने पर `gradePromotionDate` `null` और `checkinAnnouncement` `""` होता है |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | चेक-इन किए गए एक व्यक्ति के परिवार के वयस्कों को टेक्स्ट करें। बॉडी: `{ visitId, message }` (`message` 480 अक्षर तक)। `{ sent, failed, skippedOptedOut, skippedNoPhone }` लौटाता है। किसी फ़ील्ड के न होने, संदेश के बहुत लंबे होने, या चर्च के पास टेक्स्टिंग प्रदाता न होने पर `400`; विज़िट न मिलने पर `404` |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | किसी सेवा में अभी भी चेक-इन किए सभी लोगों के परिवार के वयस्कों को टेक्स्ट करें (`serviceId` की आज की विज़िट जिनका checkout time नहीं है)। बॉडी: `{ serviceId, message }` (`message` 480 अक्षर तक)। `{ sent, failed, skippedOptedOut, skippedNoPhone }` लौटाता है, और कोई चेक-इन न होने पर `sent: 0`। प्रति चर्च प्रति घंटे 10 broadcasts तक सीमित (`429`); बाकी कारणों के लिए `/page` जैसे `400` |

## Headcounts

Base path: `/attendance/headcounts`

किसी सेवा, सेवा समय, या समूह के लिए किसी तारीख पर मैन्युअल रूप से दर्ज की गई लोगों की संख्या।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | headcounts सूचीबद्ध करें, सबसे नई तारीख पहले। `?serviceTimeId=` या `?groupId=` से फ़िल्टर करें। बिना फ़िल्टर वाली सूची में `serviceName` और `serviceTimeName` भी शामिल होते हैं |
| GET | `/:id` | JWT | Attendance.View | ID के आधार पर headcount प्राप्त करें |
| POST | `/` | JWT | Attendance.Edit | headcounts बनाएँ या अपडेट करें (batch)। हर आइटम में `headcountDate`, शून्य या अधिक पूर्ण संख्या वाला `value`, और `serviceId`, `serviceTimeId`, या `groupId` में से कम से कम एक होना चाहिए (`campusId` वैकल्पिक है); अन्यथा `400`। नई पंक्तियाँ कॉलर को `enteredBy` के रूप में दर्ज करती हैं |
| DELETE | `/:id` | JWT | Attendance.Edit | headcount हटाएँ |

## Label Templates

Base path: `/attendance/labeltemplates`

डिज़ाइन किए जा सकने वाले चेक-इन label लेआउट। हर template में `name`, `labelType`, `width`, `height`, `content`, और एक `isDefault` फ़्लैग होता है; एक चर्च के पास हर `labelType` के लिए अधिकतम एक default होता है।

| विधि | पथ | प्रमाणीकरण | अनुमति | विवरण |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | चर्च के label templates सूचीबद्ध करें, नाम के अनुसार क्रमबद्ध |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | ID के आधार पर label template प्राप्त करें |
| POST | `/` | JWT | Attendance.Edit | label templates बनाएँ या अपडेट करें (batch)। `isDefault` सेट के साथ template सहेजने पर उसी `labelType` के चर्च के अन्य templates पर से `isDefault` हट जाता है |
| DELETE | `/:id` | JWT | Attendance.Edit | label template हटाएँ |

## Related Pages

- [Check-Ins](../../architecture/check-ins.md) — चेक-इन कियोस्क, सदस्य और एडमिन ऐप में कैसे काम करता है
- [Membership Endpoints](./membership.md) — व्यक्ति, समूह, भूमिकाएँ और चर्च प्रबंधन
- [Authentication & Permissions](./authentication.md) — लॉगिन प्रवाह, JWT, अनुमति मॉडल
- [Module Structure](../module-structure.md) — कोड संगठन के पैटर्न
