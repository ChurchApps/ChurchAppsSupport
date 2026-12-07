---
title: "चेक-इन"
description: "B1Checkin, B1App और B1 Admin में चेक-इन कैसे काम करता है: उपस्थिति डेटा मॉडल, कक्षों के रूप में समूह, क्षमता सीमाएँ और पिकअप सुरक्षा नियम।"
---

# चेक-इन

<div class="article-intro">

चेक-इन एक सिस्टम है जिसके तीन प्रवेश द्वार हैं: स्टाफ़ वाले और सेल्फ़-सर्व स्टेशनों के लिए B1Checkin किओस्क ऐप, B1App सदस्य पोर्टल के भीतर सेल्फ़ चेक-इन, और B1Admin में एडमिन-पक्ष उपस्थिति। तीनों मुख्य Api के एक ही attendance मॉड्यूल में लिखते हैं, और कक्षा routing पूरी तरह Groups से चलता है -- कोई अलग "locations" या "rooms" entity नहीं है। एक बाल-सुरक्षा परत इसके ऊपर बैठती है: हर विज़िट के लिए चेक-इन प्रकार, सर्वर-साइड क्षमता और स्वयंसेवक-अनुपात गेट, किओस्क-साइड आयु/ग्रेड पात्रता, चेक-आउट पर विश्वसनीय पिकअप सत्यापन, और चर्च के टेक्स्टिंग प्रदाता के माध्यम से माता-पिता को पेजिंग। यह पृष्ठ डेटा मॉडल, चेक-इन प्रवाह, सुरक्षा परत, और लेबल प्रिंटिंग पाइपलाइन का मानचित्र देता है।

</div>

## अवलोकन

```
┌──────────────────────────┐
│ B1Checkin (Expo kiosk)   │──┐         ┌──────────────────────────────────────────────┐
│  lookup → household →    │  │         │ Api                                          │
│  groups → complete/print │  │  HTTPS  │  ┌─ membership module ─────────────────────┐ │
├──────────────────────────┤  ├───────▶ │  │ people · households · groups            │ │
│ B1App (self check-in)    │──┤         │  └─────────────────────────────────────────┘ │
│  /mobile/checkin screen  │  │         │  ┌─ attendance module ─────────────────────┐ │
├──────────────────────────┤  │         │  │ campuses → services → serviceTimes      │ │
│ B1Admin (staff)          │──┘         │  │ groupServiceTimes  (room routing)       │ │
│  setup · reports ·       │            │  │ sessions ← visitSessions → visits       │ │
│  label designer          │            │  │ labelTemplates                          │ │
└──────────────────────────┘            │  └─────────────────────────────────────────┘ │
                                        └──────────────────────────────────────────────┘

Label print path (kiosk only):
POST /attendance/visits/checkin ──▶ { securityCode, streaks }
  └▶ LabelHelper (label templates, or bundled HTML fallback)
       └▶ LabelRenderer → HTML doc + inline SVG barcodes
            └▶ PrintUI: WebView render → ViewShot JPG capture
                 └▶ printer-helper native module → Brother QL / Zebra
```

| सतह | रिपॉज़िटरी | स्टैक | भूमिका |
|---------|-----------|-------|--------|
| Kiosk | `B1Checkin` | Expo / React Native, expo-router फ़ाइल routing; Android, Amazon Fire, और iOS के लिए EAS builds; `expo-updates` के माध्यम से OTA अपडेट | स्टाफ़ वाला या सेल्फ़-सर्व स्टेशन, लेबल प्रिंटिंग और सत्यापित चेक-आउट के साथ |
| Self check-in | `B1App` | Next.js (b1.church सदस्य पोर्टल) | लॉग-इन सदस्य फ़ोन से अपना परिवार चेक इन करते हैं; कोई प्रिंटिंग नहीं |
| Admin | `B1Admin` | React SPA | सेवा संरचना कॉन्फ़िगर करता है, सेवा समयों को समूह असाइन करता है, लेबल डिज़ाइन करता है, मैन्युअल उपस्थिति दर्ज करता है, रिपोर्ट चलाता है |

तीनों `ApiHelper` के माध्यम से एक ही दो API मॉड्यूलों को कॉल करते हैं: लोग, परिवार और समूहों के लिए **MembershipApi** (`/membership`); और नीचे की हर चीज़ के लिए **AttendanceApi** (`/attendance`)।

## डेटा मॉडल (`Api/src/modules/attendance`)

| Entity / तालिका | मुख्य फ़ील्ड | अर्थ |
|----------------|-----------|---------|
| `campuses` | name, address | यहाँ अब अप्रचलित -- परिसर membership मॉड्यूल (`/membership/campuses`) में मास्टर किए जाते हैं; attendance की प्रति पुरानी पाठकों के लिए केवल-पढ़ने योग्य जमी हुई है (`models/Campus.ts`) |
| `services` | campusId, name | एक आवर्ती सभा, जैसे "Sunday Morning" (`models/Service.ts`) |
| `serviceTimes` | serviceId, name, dayOfWeek, startTime, endTime, checkinOpenMinutes, checkinCloseMinutes | एक सेवा के भीतर एक समय-स्लॉट, जैसे "9:00 AM" (`models/ServiceTime.ts`)। शेड्यूल कॉलम वैकल्पिक हैं (माइग्रेशन `tools/migrations/attendance/2026-10-10_service_time_schedule.ts`) और [चेक-इन विंडो](#scheduled-check-in-windows) को चलाते हैं |
| `groupServiceTimes` | groupId, serviceTimeId | जॉइन तालिका: कौन से समूह (कक्षाएँ) किन सेवा समयों पर मिलते हैं (`models/GroupServiceTime.ts`) |
| `sessions` | groupId, serviceTimeId, sessionDate | एक तारीख पर एक समूह की एक बैठक -- चेक-इन के समय आलसी रूप से बनती है (`models/Session.ts`) |
| `visits` | personId, serviceId, visitDate, checkinTime, securityCode, checkinType, checkedInById, checkoutTime, checkedOutBy, checkedOutById | एक तिथि पर एक व्यक्ति की उपस्थिति (`models/Visit.ts`)। `checkinType` `member` / `guest` / `volunteer` है (NULL = पुराना member), किओस्क द्वारा सेट होता है और क्षमता/अनुपात गेट द्वारा उपयोग होता है। `checkedInById` वह सदस्यता व्यक्ति है जिसने परिवार को चेक इन किया (देखें [Who checked in](#who-checked-in)); एक अस्थायी `checkedInBy` प्रदर्शन नाम पढ़ते समय भरा जाता है और कभी सहेजा नहीं जाता। `checkoutTime` / `checkedOutBy` / `checkedOutById` चेक-आउट द्वारा अंकित होते हैं |
| `visitSessions` | visitId, sessionId | एक विज़िट कौन से सत्र(सत्रों) को कवर करती है -- दो सेवा समयों पर चेक इन किए बच्चे की दो पंक्तियाँ होती हैं (`models/VisitSession.ts`) |
| `labelTemplates` | name, labelType (`nametag`/`pickup`), width, height, isDefault, content (JSON blocks) | डिज़ाइन करने योग्य लेबल लेआउट (`models/LabelTemplate.ts`) |

### पूरा हुआ चेक-इन कैसे सहेजा जाता है

`VisitController.postCheckin` (`Api/src/modules/attendance/controllers/VisitController.ts`) `POST /attendance/visits/checkin?serviceId=&peopleIds=` को संभालता है। बॉडी `Visit` ऑब्जेक्ट्स की एक सरणी है, हर एक में `visitSessions` होते हैं जिनका एम्बेडेड `session` केवल एक `(serviceTimeId, groupId)` जोड़ी बताता है। फिर सर्वर:

1. **प्रेषक की सीमा तय करता है।** गैर-staff कॉलर (member का स्वयं चेक-इन) केवल अपने परिवार तक सीमित होते हैं, किसी भी गैर-`member` `checkinType` को साफ़ किया जाता है, और `checkedInById` को उनके अपने `au.personId` पर बाध्य किया जाता है। staff/किओस्क कॉलर द्वारा भेजा गया `checkedInById` केवल तभी रखा जाता है जब `CheckedInByHelper.keepChurchPeopleOnly()` (`helpers/CheckedInByHelper.ts`) पाता है कि वह चर्च का वर्तमान व्यक्ति है; अन्यथा उसे साफ़ किया जाता है, ताकि क्लाइंट किसी बाहरी व्यक्ति को चेक-इन का श्रेय न दे सके।
2. **किसी भी लिखाई से पहले क्षमता और अनुपात गेट करता है।** `evaluateGates()` → `CheckinGateHelper.evaluate()` लक्षित हर कक्ष की क्षमता, अतिथि क्षमता, बंद फ़्लैग, और स्वयंसेवक अनुपात को वर्तमान उपस्थिति के विरुद्ध जाँचता है। postCheckin **गैर-ट्रांज़ैक्शनल** है, इसलिए गेट को पहली सेव से पहले चलना चाहिए -- गंभीर उल्लंघन पर उल्लंघन करने वाले कक्ष(कक्षों) का नाम लेते हुए 409 लौटता है और कुछ भी सहेजा नहीं जाता। देखें [Capacity and volunteer-ratio gates](#capacity-and-volunteer-ratio-gates)।
3. **सत्र आलसी रूप से हल करता है।** `getSessionId()` `(groupId, serviceTimeId, today)` के लिए `sessions` पंक्ति खोजता या बनाता है -- सत्र ids प्रति तिथि इन-प्रोसेस कैश होते हैं। नए सत्र `session.created` webhook भेजते हैं। लूप एक awaited `for..of` है -- पहले का fire-and-forget `forEach(async …)` सेव से टकराता था और पहले सत्र के निर्माण पर NULL sessionIds लिखता था (ठीक किया गया; लूप पर कोड टिप्पणी में नोट है)।
4. **दिन के रिकॉर्ड बदलता है।** उस सेवा में आज उन लोगों की कोई भी मौजूदा विज़िट उनकी visitSessions के साथ हटा दी जाती है, फिर सबमिट किया गया सेट सहेजा जाता है। किसी परिवार को फिर से चेक इन करना इसलिए एक idempotent "यह वर्तमान स्थिति है" ऑपरेशन है, append नहीं। `?checkDuplicates=true` पास करने पर बिना लिखे `{ duplicates: [personId…] }` लौटता है, और किओस्क इसी से ओवरराइट करने से पहले चेतावनी देता है।
5. **हर बैच के लिए एक सुरक्षा कोड बनाता है।** `SecurityCodeHelper.generate()` वर्णमाला `23456789BCDFGHJKLMNPQRSTVWXYZ` से 4-अक्षर का कोड बनाता है (कोई स्वर या भ्रामक अक्षर नहीं, ताकि कोड शब्द न बनें या गलत न पढ़े जाएँ)। सर्वर उसी चर्च की उसी दिन की खुली विज़िटों के विरुद्ध टकराव पर पुनः प्रयास करता है और बैच की हर विज़िट पर कोड अंकित करता है।
6. **`{ streaks, securityCode }` लौटाता है।** `streaks` personId को लगातार-सप्ताह उपस्थिति गणना से मैप करता है; किओस्क मील के पत्थरों (हर 5वें सप्ताह) पर कॉन्फ़ेटी के साथ जश्न मनाता है।

### चेक-इन करने वाला व्यक्ति {#who-checked-in}

`visits.checkedInById` (मौजूदा कॉलम, कोई migration नहीं) उस वयस्क को दर्ज करता है जिसने परिवार को चेक इन किया। B1Checkin इसे `app/lookup.tsx` में सेट करता है: परिवार लोड होने के बाद यह देखे गए व्यक्ति पर `VisitHelper.getCheckedInById()` कॉल करता है (परिवार सूची से फिर से पढ़ा गया, जिसमें `householdRole` और `birthDate` होते हैं)। नियम जानबूझकर सतर्क है: `householdRole: "Child"` नहीं; यदि जन्मतिथि ज्ञात है, तो 18+ (`EligibilityHelper.ageInMonths >= 216`); बिना जन्मतिथि के, केवल `Head` या `Spouse` गिने जाते हैं (`Other` पोता या पालक बच्चा हो सकता है)। अन्य कुछ भी किसी को दर्ज नहीं करता (`""` → `undefined`)। `CachedData.checkedInById` हर व्यक्ति चयन पर और पूरा होने के बाद रीसेट होता है, और `VisitHelper.stampCheckedInBy()` सबमिट के समय उसे हर लंबित विज़िट पर लिखता है, ताकि पिछले सप्ताह से आई विज़िट कभी पुराना मान न रखे। B1App का सेल्फ़ चेक-इन इसे नहीं भेजता; सर्वर कॉलर को अंकित करता है।

नाम पढ़ते समय `CheckedInByHelper` द्वारा एक batched `MembershipModuleGateway.loadPeople` कॉल में हल होते हैं (हटाए गए या अज्ञात लोगों के लिए `""`)।

### चेक-इन विवरण के लिए read पक्ष {#read-side-for-check-in-details}

- `GET /attendance/visitsessions?sessionId=` हर embedded `visit` पर `checkinTime`, `checkedInBy`, `checkoutTime`, और `checkedOutBy` लौटाता है (`personId` और `checkinType` के साथ; `VisitSessionRepo` `visits` को join करता है)।
- `GET /attendance/attendancerecords?personId=` रिकॉर्ड वही चार फ़ील्ड रखते हैं (`AttendanceRepo`)।
- `GET /attendance/visitsessions/download/:sessionId` पंक्तियाँ `toSessionDownloadRow()` (`VisitSessionController.ts`) से बनती हैं और `checkinTime`, `checkedInBy`, `checkoutTime`, `checkedOutBy`, और `checkinType` जोड़ती हैं।

B1Admin इन्हें एक कॉलम परिभाषा से रेंडर करता है, `B1Admin/src/attendance/checkinDetails.ts` (`checkinDetailColumns`: Checked In, Checked In By, Checked Out, Picked Up By)। `visibleCheckinColumns()` हमेशा Checked In दिखाता है और अन्य कॉलम केवल तब जोड़ता है जब किसी पंक्ति में मान हो। यह सत्र roster (`groups/components/SessionAttendance.tsx`, जो CSV में भी कॉलम जोड़ता है, समय को घड़ी प्रारूप में लिखता है, और `checkedOutBy` का नाम `pickedUpBy` रखता है), व्यक्ति इतिहास (`people/components/PersonAttendance.tsx`), और Attendance पेज के **Today** कक्ष roster (`attendance/components/RoomRosterDialog.tsx`) द्वारा साझा होता है। roster `GET /attendance/sessions?groupId=` लोड करता है, आज की तारीख (ब्राउज़र की स्थानीय तारीख) वाले सत्र रखता है, हर सत्र की visitSessions लाता है, `GET /membership/people/ids` से नाम हल करता है, `checkinTime` से क्रमबद्ध करता है, और `checkoutTime` रहित पंक्तियों से `"{checkedIn} checked in, {stillHere} not picked up yet"` का सारांश देता है; Service Time कॉलम केवल तभी दिखता है जब आज के सत्र एक से अधिक service time में फैले हों।

सहेजी गई हर विज़िट एक `attendance.recorded` webhook भी भेजती है। पढ़ने वाला पक्ष, `GET /attendance/visits/checkin`, लोगों की विज़िट उनकी **अंतिम दर्ज तिथि** से लौटाता है -- यदि वह पिछला सप्ताह था तो ids हटा दिए जाते हैं, इसलिए क्लाइंट को पिछले सप्ताह के कक्ष चयनों की पूर्व-भरी प्रति मिलती है जो नए रिकॉर्ड के रूप में सहेजी जाएगी। `VisitController.dropClosedTemplateSessions()` पहले पिछली तिथि के उन टेम्पलेट सत्रों को हटाता है जिनका समूह `checkinClosed` है, या जिनकी सेवा-समय विंडो अभी बंद है, ताकि कोई याद किया गया चयन पूरे बैच को अस्वीकार न करा दे। आज की विज़िट पूरी तरह रखी जाती हैं।

### चेक-आउट

दो endpoints लूप पूरा करते हैं (`VisitController`):

- `GET /attendance/visits/code/:code` -- उस सुरक्षा कोड वाली आज की, अभी तक चेक-आउट न हुई विज़िट, sessions भरी हुई।
- `GET /attendance/visits/active?peopleIds=a,b,c`: उल्लिखित लोगों की आज की, अभी तक चेक-आउट न हुई विज़िट (ids और सत्र)। (`VisitRepo.loadActiveTodayByPeople`, `personId IN (...)` के साथ `loadByCodeToday` क्वेरी)। वही permission जाँच जो `code/:code` पर है (`attendance.view` या `attendance.checkin`)। छपे कोड के बिना नाम या फ़ोन से चेक-आउट का आधार है।
- `POST /attendance/visits/checkout` -- बॉडी `{ visitIds, checkedOutBy?, checkedOutById? }`; `checkoutTime` और लेने वाले व्यक्ति को अंकित करता है, और हर विज़िट के लिए `attendance.checkout` webhook भेजता है। केवल सूचीबद्ध विज़िट छुई जाती हैं, और इसी से प्रति-बच्चा चेक-आउट संभव होता है: किओस्क एक उपसमुच्चय भेजता है और बाकी उसी कोड के अंतर्गत खुली रहती हैं।

अनुमतियाँ: किओस्क `attendance.checkin` से प्रमाणित होते हैं, जो ठीक चेक-इन/चेक-आउट/लेबल-टेम्पलेट सतह देता है, साथ ही वे परिवार lookups जो किओस्क को `people.view` के बिना चाहिए (फ़ोन/नाम खोज, check-in मॉडल में परिवार के सदस्य, और परिवार की pickup सूची)। B1Checkin का `SessionHelper.filterChurches` केवल उन्हीं चर्चों की पेशकश करता है जहाँ खाते के पास `Attendance/Checkin` या `Attendance/Edit` है। `Checkin` अब Everyone (null-role) अनुमतियों का हिस्सा नहीं है (`RoleHelper` और migration `2026-11-01_remove_everyone_checkin`), इसलिए इसे एक वास्तविक भूमिका के माध्यम से देना होगा; `attendance.view`/`attendance.edit` रिपोर्टिंग और मैन्युअल प्रविष्टि को कवर करते हैं; संरचना (services, service times, group assignments) के लिए `services.edit` चाहिए। सदस्य का स्वयं चेक-इन (B1App) को कोई अनुमति नहीं चाहिए: चर्च में जुड़े व्यक्ति वाला कोई भी प्रमाणित उपयोगकर्ता `GET`/`POST /attendance/visits/checkin` कॉल कर सकता है, और सर्वर भेजे गए `personId`s को कॉलर के अपने परिवार तक सीमित करता है (अन्यथा 403 -- यही बाड़ दूसरे परिवारों के `securityCode` को अपठनीय रखती है)। सदस्यता ही अनुदान है; सदस्य इस सुविधा को *देखते* हैं या नहीं, यह चर्च के B1App नेविगेशन टैब नियंत्रित करते हैं। अन्य चेक-इन endpoints (`code/:code`, `checkout`, `guardians`, `CheckinController`) केवल किओस्क/staff के लिए रहते हैं।

## समूह कक्ष routing चलाते हैं

पूरे सिस्टम में कहीं भी कोई कमरा या कक्षा entity नहीं है। "कमरा" एक सदस्यता **समूह** है जिसमें `trackAttendance` सक्षम है, और जो `groupServiceTimes` के माध्यम से एक या अधिक सेवा समयों से जुड़ा है। समूह के फ़ील्ड (`Api/src/modules/membership/models/Group.ts` पर) जो किओस्क व्यवहार को आकार देते हैं:

| फ़ील्ड | प्रभाव |
|------|--------|
| `trackAttendance` | समूह उपस्थिति में भाग लेता है; B1Admin का setup tree बिना `groupServiceTimes` पंक्ति वाले `trackAttendance` समूहों को असाइन न किए गए के रूप में चिह्नित करता है |
| `parentPickup` | एक बच्चा कक्ष चिह्नित करता है: उसमें चेक इन करने से विज़िट "child" विज़िट बनती है, जो एक परिवार पिकअप लेबल प्रिंट करती है और नेमटैग पर सुरक्षा कोड लगाती है |
| `printNametag` | क्या इस समूह में चेक-इन पर कोई नेमटैग प्रिंट होता है |
| `capacity` / `guestCapacity` / `checkinClosed` | कक्ष क्षमता सीमाएँ और एक कठोर "closed" स्विच, जिसे चेक-इन गेट द्वारा सर्वर-साइड लागू किया जाता है (B1Admin के समूह सेटिंग्स में "Check-In Capacity" के अंतर्गत संपादित) |
| `volunteerRatio` / `minVolunteers` | बच्चे-प्रति-स्वयंसेवक अनुपात और न्यूनतम स्वयंसेवक संख्या, चर्च-व्यापी `ratioEnforcement` सेटिंग के अनुसार लागू |
| `minAgeMonths` / `maxAgeMonths` / `minGrade` / `maxGrade` | आयु/ग्रेड पात्रता सीमाएँ, जिन्हें किओस्क-साइड पर कक्षों को उजागर या धुंधला करने के लिए मूल्यांकित किया जाता है |

हर क्लाइंट इसी तरह सामान्यीकृत करता है (जैसे `B1Checkin/app/services.tsx`, `B1App/src/app/[sdSlug]/mobile/components/screens/CheckinPage.tsx`): `GET /attendance/servicetimes?serviceId=`, `GET /attendance/groupservicetimes`, और `GET /membership/groups` को समानांतर लोड करें, फिर हर सेवा समय के लिए उन समूहों को एकत्र करें जिनकी `groupServiceTimes` पंक्ति उस पर इंगित करती है `serviceTime.groups` में। वही सरणी कक्ष पिकर में दिखती है, समूह `categoryName` के अनुसार व्यवस्थित।

असाइनमेंट B1Admin में समूह के पृष्ठ से संपादित होते हैं (`B1Admin/src/groups/components/ServiceTimesEdit.tsx` -- `POST`/`DELETE /attendance/groupservicetimes`), और पूरा Campus → Service → Service Time → Group tree `B1Admin/src/attendance/components/AttendanceSetup.tsx` में `GET /attendance/attendancerecords/tree` के माध्यम से दिखाया जाता है।

:::info
चूँकि समूह ही एकमात्र सत्य का स्रोत हैं, वही समूह सदस्यता किओस्क routing, B1Admin के समूह पृष्ठों पर रोस्टर-शैली उपस्थिति, और उपस्थिति रिपोर्टिंग को शक्ति देती है -- किसी समूह को सेवा समय असाइन करना ही उसे चेक-इन गंतव्य बनाने के लिए एकमात्र आवश्यक कदम है।
:::

## बाल सुरक्षा

### चेक-इन प्रकार {#check-in-types}

हर विज़िट एक `checkinType` रखती है -- `member`, `guest`, या `volunteer` (NULL का अर्थ लेगेसी/सदस्य है; माइग्रेशन `tools/migrations/attendance/2026-07-03_checkin_type.ts`)। प्रकार **किओस्क-साइड** पर चुना जाता है: विस्तारित सदस्य पंक्ति पर Member / Guest / Volunteer चिप्स (`B1Checkin/src/components/MemberServiceTimes.tsx`), जो पूरा होने पर हर लंबित विज़िट पर अंकित होता है (`app/checkinComplete.tsx`, डिफ़ॉल्ट `member`)। सर्वर इसे गेट में उपयोग करता है -- स्वयंसेवक क्षमता के विरुद्ध गिनने के बजाय अनुपात कवरेज में गिने जाते हैं, और अतिथि `guestCapacity` के विरुद्ध गिने जाते हैं।

### क्षमता और स्वयंसेवक-अनुपात गेट {#capacity-and-volunteer-ratio-gates}

`CheckinGateHelper.evaluate()` (`Api/src/modules/attendance/helpers/CheckinGateHelper.ts`) किसी भी save से पहले `postCheckin` के भीतर चलता है (endpoint non-transactional है, इसलिए save-से-पहले-गेटिंग ही सही होने का तंत्र है)। यह `VisitRepo.countActiveByGroupToday` के माध्यम से लक्षित समूह की वर्तमान उपस्थिति और membership मॉड्यूल गेटवे के माध्यम से समूह कॉन्फ़िग लोड करता है, फिर उल्लंघनों को वर्गीकृत करता है:

- **गंभीर (हमेशा ब्लॉक):** `checkinClosed` (केवल आगमन के लिए: जो सत्र व्यक्ति आज पहले से रखता है, वे इसे ट्रिगर नहीं करते, इसलिए कमरा बंद होने के बाद कोई परिवार अपनी मौजूदा विज़िट फिर से भेजे तो उसे अस्वीकार नहीं किया जाता), `current + incoming > capacity`, guest संख्या `guestCapacity` से अधिक। बैच `409 { error: "capacity", groups: [{ groupId, groupName, reason }] }` के साथ अस्वीकार होता है -- किओस्क नामित कक्ष दिखाता है।
- **अनुपात (चेतावनी या ब्लॉक):** आने वाले गैर-स्वयंसेवकों को ऐसे कक्ष में जहाँ `volunteers < minVolunteers`, बिल्कुल स्वयंसेवक नहीं, या `children > volunteers × volunteerRatio`। गंभीरता चर्च-प्रति सेटिंग `ratioEnforcement` (`"warn"` डिफ़ॉल्ट / `"block"`, B1Admin Manage Church → Check-In, `CheckinSettingsEdit.tsx` में संपादित) का पालन करती है। Warn मोड `409 { warning: true, error: "ratio", … }` लौटाता है जब तक क्लाइंट `acknowledgeWarnings=true` के साथ फिर से सबमिट न करे -- वह फिर से सबमिट किओस्क का स्टाफ़-पुष्टि ओवरराइड है।

### निर्धारित चेक-इन विंडो {#scheduled-check-in-windows}

एक सेवा समय में एक वैकल्पिक साप्ताहिक शेड्यूल हो सकता है (`dayOfWeek` 0–6, जहाँ 0 = रविवार, `startTime`/`endTime` `HH:mm` के रूप में, `checkinOpenMinutes`, `checkinCloseMinutes`), जिसे B1Admin के **Attendance → Setup** सेवा-समय फ़ॉर्म में संपादित किया जाता है (`B1Admin/src/attendance/components/ServiceTimeEdit.tsx`, "Check-in Schedule")। `CheckinGateHelper.hasSchedule()` किसी सेवा समय को तभी निर्धारित मानता है जब `dayOfWeek` और `startTime` दोनों सेट हों; अनिर्धारित समय कभी समय से गेट नहीं होते। `isServiceTimeOpen()` स्थानीय दीवार-घड़ी समय में विंडो की गणना करता है (`DateHelper.toChurchTime`)। क्षेत्र हर सेवा समय के लिए `CheckinTimeZoneHelper.load()` (`Api/src/modules/attendance/helpers/CheckinTimeZoneHelper.ts`) द्वारा हल होता है: सेवा के परिसर का `timezone` (`service.campusId`, `MembershipModuleGateway.loadCampusTimeZones` के माध्यम से) पहले आता है, फिर चर्च का `timeZone` (B1Admin की Church Information में सेट), फिर पहला गैर-हटाया गया परिसर जिसका `timezone` है (`loadCampusTimeZone`), और केवल तब `America/New_York`। परिसर पहले आता है क्योंकि अधिकांश चर्चों में `America/New_York` उनके चर्च क्षेत्र के रूप में भरा गया था। नीचे की सूची और पोस्ट दोनों पथ इसे उसी तरह हल करते हैं। विंडो `checkinOpenMinutes` पहले के प्रारंभ से लेकर `checkinCloseMinutes` बाद के अंत तक (या अंत न होने पर प्रारंभ के बाद) चलती है, आधी रात या सप्ताह की सीमा पार करने वाली विंडो को संभालते हुए।

विंडो दो स्थानों पर लागू होती है:

- **सूची:** `GET /attendance/servicetimes` हर पंक्ति पर एक गणना किया गया `checkinOpen` boolean लगाता है। B1App का सेल्फ़ चेक-इन (`CheckinPage.tsx`) और B1Checkin का सेवा पिकर (`app/services.tsx`) हर समय रखते हैं। जब किसी सेवा के सभी समय बंद होते हैं, तो वे सबसे जल्दी खुलने वाला समय दिखाते हैं ("Check-in opens Sun 9:30 AM." B1App में, "Check-in for this service opens Sun 9:30 AM." B1Checkin में, `CheckinHelper.opensLabel` / `ServiceTimeHelper.getOpensLabel` से), और जब कोई खुलने का समय गणना नहीं हो सकता तो "Check-in isn't open for this service right now." पर वापस जाते हैं (किओस्क दूसरी सेवा चुनने के लिए एक Back बटन देता है)। अन्यथा बंद समय एक गैर-चयन योग्य "Closed" / "Closed · opens 9:30 AM" पंक्ति के रूप में दिखते हैं। B1Checkin की परिवार स्क्रीन (`MemberServiceTimes.tsx`) `ServiceTimeHelper.isCheckinOpen()` के साथ डिवाइस घड़ी पर लाइव खुलने की स्थिति फिर से मूल्यांकित करती है (डिवाइस का समय क्षेत्र, चर्च का नहीं), ताकि चालू छोड़ा गया किओस्क समय पर खुले और बंद हो, और उस बंद समय पर "Kids Room 1 · Checked in" (समूह का नाम) दिखाती है जो व्यक्ति पहले से रखता है।
- **पोस्ट करना:** `evaluateGates()` के भीतर, क्षमता/अनुपात मूल्यांकन से पहले, `findClosedServiceTimeGroups()` बैच को `409 { error: "notOpen", groups: [{ groupId, groupName, reason: "notOpen" }] }` के साथ अस्वीकार करता है यदि किसी लक्षित सत्र का सेवा समय उसकी विंडो से बाहर है। चूँकि किसी परिवार की आज की मौजूदा विज़िट हर चेक-इन के साथ फिर से पोस्ट होती हैं, व्यक्ति के पास पहले से मौजूद सत्र (मौजूदा विज़िट में `personId|sessionId`) इस गेट को छोड़ देते हैं, ताकि एक बाद का खुला सेवा समय जोड़ना इसलिए अस्वीकार न हो कि पहले की विंडो बंद हो गई। B1Checkin इसे अपनी hard-gate स्क्रीन के माध्यम से "check-in isn't open right now" कारण के साथ दिखाता है (क्षमता उल्लंघन अब भी "room is full or closed" पढ़ते हैं)।

### आयु/ग्रेड पात्रता (किओस्क-साइड) {#agegrade-eligibility-kiosk-side}

कक्ष पात्रता केवल सलाहकार UI है, जिसका मूल्यांकन किओस्क पर होता है, सर्वर द्वारा लागू नहीं। `B1Checkin/src/helpers/EligibilityHelper.ts` किसी व्यक्ति की जन्मतिथि/ग्रेड की तुलना समूह के `minAgeMonths`/`maxAgeMonths`/`minGrade`/`maxGrade` से करता है (ग्रेड क्रम: PreK, K, 1–12, Graduated) और `eligible` / `ineligible` / `unknown` लौटाता है -- डेटा न होने पर `unknown` आता है और कभी कक्ष नहीं छिपता। आयु और ग्रेड चर्च की **grade promotion date** (`gradePromotionDate` सेटिंग, `"MM-DD"`, जो `B1Admin/src/settings/components/GradePromotionSettingsEdit.tsx` में संपादित होती है) के अनुसार गिने जाते हैं; किओस्क इसे `GET /attendance/checkin/settings` से लाता है (जो `{ gradePromotionDate, checkinAnnouncement }` लौटाता है), और `resolveAsOfDate` आज या उससे पहले की सबसे हाल की घटना चुनता है। कक्ष picker पात्र कक्षों को हाइलाइट करता है और अपात्र कक्षों को धुंधला करता है; धुंधले कक्ष को चुनने के लिए staff की पुष्टि चाहिए।

### विश्वसनीय और अनधिकृत पिकअप {#trusted-and-not-authorized-pickup}

पिकअप लोग एक सदस्यता entity हैं, परिवार-प्रति: `householdPickupPeople` (`Api/src/modules/membership/models/HouseholdPickupPerson.ts` — householdId, वैकल्पिक personId, name, photoUrl, relationship, `status` `trusted` / `notAuthorized`, notes)। CRUD `GET /membership/householdpickup/:householdId` है (कोई भी प्रमाणित चर्च उपयोगकर्ता, ताकि किओस्क इसे पढ़ सकें), साथ में `POST` / `DELETE` जो `people.edit` से नियंत्रित हैं। staff सूची को व्यक्ति पेज के **Pickup** कार्ड पर प्रबंधित करता है (`B1Admin/src/people/components/PickupPeople.tsx`) -- फ़ोटो, relationship, और Trusted/Not Authorized स्थिति चिप। `personId` वाली पंक्तियाँ उस व्यक्ति का फ़ोन `tel:` लिंक के रूप में भी दिखाती हैं (पहले mobile, फिर home, फिर work; `GET /membership/people/ids` के माध्यम से)।

चेक-आउट (`B1Checkin/app/checkout.tsx`) पर किओस्क परिवार की पिकअप सूची लोड करता है: `trusted` प्रविष्टियाँ परिवार के वयस्कों की फ़ोटो ग्रिड के साथ टैप योग्य पिकअप कार्ड के रूप में दिखती हैं, और मुक्त-टाइप किया गया "Other" नाम `notAuthorized` प्रविष्टियों के विरुद्ध फ़ज़ी-मैच होता है (Levenshtein, `src/helpers/PickupMatchHelper.ts`) -- एक मैच चेतावनी शीट के साथ चेक-आउट ब्लॉक करता है और स्टाफ़ **Override** बटन देता है। ओवरराइड विज़िट पर ही लॉग होता है: यह सामान्य `POST /attendance/visits/checkout` के माध्यम से `checkedOutBy` को `"OVERRIDE: {name}"` के रूप में भेजता है, इसलिए यह एक अलग ऑडिट तालिका के बजाय उपस्थिति रिकॉर्ड और `attendance.checkout` webhook में जाता है।

### माता-पिता को पेज करना और आपातकालीन प्रसारण

`CheckinController` (`Api/src/modules/attendance/controllers/CheckinController.ts`, `/attendance/checkin`) दो SMS endpoints देता है:

- `POST /page` -- `{ visitId, message }`: एक चेक-इन बच्चे के अभिभावकों को पेज करता है (किओस्क चेक-आउट स्क्रीन, मैन्ड मोड)।
- `POST /broadcast` -- `{ serviceId, message }`: किसी सेवा के लिए हर चेक-इन परिवार के वयस्कों को टेक्स्ट करता है (किओस्क एडमिन सेटिंग्स, `B1Checkin/app/adminSettings.tsx` में एक टाइप-`EMERGENCY`-पुष्टि शीट के पीछे)।

दोनों membership गेटवे के माध्यम से परिवार के वयस्कों को हल करते हैं, फिर डिलीवरी **`MessagingModuleGateway.sendBulkText`** (`Api/src/shared/modules/MessagingModuleGateway.ts`) को सौंपते हैं -- चर्च के कॉन्फ़िगर किए गए टेक्स्टिंग प्रदाता (`@churchapps/texting`: TextInChurch, Clearstream, या MutualMinistry; कोई अंतर्निहित SMS भेजने वाला नहीं है) का क्रॉस-मॉड्यूल द्वार। गेटवे एक `sentText` पंक्ति और प्रति-प्राप्तकर्ता `deliveryLog` प्रविष्टियाँ लॉग करता है और एक बैच को 500 प्राप्तकर्ताओं तक सीमित करता है; बिना प्रदाता के यह `no_provider` लौटाता है, जिसे किओस्क "No SMS provider configured" के रूप में दिखाता है। नियंत्रक का `dispatch()` फ़ोन नंबरों को डुप्लिकेट से हटाता है और बिना मोबाइल वाले या `optedOut` लोगों को छोड़ता है, `{ sent, failed, skippedOptedOut, skippedNoPhone }` लौटाते हुए ताकि किओस्क दिखा सके कि क्या छोड़ा गया।

## किओस्क (B1Checkin)

स्क्रीनें `B1Checkin/app/` के अंतर्गत expo-router फ़ाइलें हैं; स्क्रीनों के बीच की स्थिति एक स्थैतिक `CachedData` क्लास (`src/helpers/CachedData.ts`) में रहती है, React state में नहीं।

```
index (boot/auto-login) → selectChurch → services ──▶ lookup ──▶ household ──▶ checkinComplete
                                          │             │  ▲         │ │            │
             loads serviceTimes, groups,  │             │  └─────────┘ └▶ addGuest  └▶ print labels,
             groupServiceTimes,           │             └▶ checkout (manned)           auto-return
             labelTemplates               │                                            to lookup
```

1. **Lookup** (`app/lookup.tsx`) — फ़ोन से खोजें (`GET /membership/people/search/phone?number=`, last-4 या पूरा) या नाम से (`GET /membership/people/search?term=`)। वही खोज 400 ms बाद, आख़िरी keystroke के बाद, लाइव भी चलती है, जब Search बटन की न्यूनतम सीमा (4 अंक / 2 अक्षर) पूरी हो, और एक sequence counter पुराने उत्तरों को छोड़ता है। मैच चुनने पर परिवार लोड होता है (`GET /membership/people/household/{householdId}`), जिन सदस्यों का `membershipStatus` `Deceased` है उन्हें हटाया जाता है (निष्क्रिय सदस्य बने रहते हैं), `checkedInById` गणना होती है (देखें [Who checked in](#who-checked-in)), और मौजूदा विज़िट (`GET /attendance/visits/checkin`) लोड होती हैं, जो `pendingVisits` को पिछले सप्ताह के चयनों से भरती हैं। B1App का सेल्फ़ चेक-इन वही `Deceased` फ़िल्टर `CheckinPage.tsx` में लागू करता है।
2. **परिवार समीक्षा** (`app/household.tsx`, `src/components/MemberList.tsx`) — सबसे पहले, जब टेक्स्ट खाली न हो, `src/components/CheckinAnnouncement.tsx` चर्च की चेक-इन घोषणा एक ऐसी sheet में दिखाता है जिसे बंद नहीं किया जा सकता, OK बटन के साथ। टेक्स्ट निजी `checkinAnnouncement` सेटिंग है (अधिकतम 500 अक्षर, B1Admin के Mobile > B1 CheckIn पेज पर `src/mobile/CheckinAnnouncementEdit.tsx` से संपादित, `POST /membership/settings` से सहेजा गया), जिसे किओस्क सेवा चुने जाने पर (`app/services.tsx`) `GET /attendance/checkin/settings` से पढ़ता है और `CachedData.checkinAnnouncement` में कैश करता है। `AnnouncementHelper` याद रखता है कि किस परिवार-array के लिए इसकी पुष्टि हुई; चूँकि lookup हर परिवार के लिए नया array लोड करता है, add-guest या change-rooms से लौटने पर यह फिर नहीं दिखता, पर अगला परिवार देखता है। यह सादे `<Text>` के रूप में रेंडर होता है और कुछ भी दर्ज नहीं होता। इसके नीचे हर सदस्य पंक्ति पर पहले से-चेक-इन बैज, एलर्जी/`nametagNotes` बैज, और उनके वर्तमान कक्ष चिप दिखते हैं। किसी सदस्य को विस्तृत करने पर हर service time, कक्ष बटन और Member / Guest / Volunteer check-in-type चिप के साथ सूचीबद्ध होता है (`MemberServiceTimes.tsx`)। चिप का डिफ़ॉल्ट `VisitHelper.getDefaultCheckinType()` से आता है: अभी जोड़े गए अतिथि के लिए `guest`, यदि व्यक्ति की इस सेवा की पिछली विज़िट (`GET /visits/checkin` से) volunteer विज़िट थी तो `volunteer`, अन्यथा `member`; Guest कभी आगे नहीं ले जाया जाता। `checkinComplete.tsx` विज़िट अंकित करते समय वही डिफ़ॉल्ट उपयोग करता है। हर service time नाम के नीचे `ServiceTimeHelper.getGroupSummary()` वहाँ पेश किए गए groups दिखाता है (`serviceTime.groups` नाम, trim किए हुए, बड़े-छोटे अक्षर अनदेखे करके दोहराव हटाकर, कॉमा से जुड़े); समय में कोई group न हो तो कुछ नहीं दिखता।
3. **समूह असाइनमेंट** (`app/selectGroup.tsx`) -- `serviceTime.groups` से बना एक श्रेणी tree, आयु/ग्रेड-पात्र कक्ष उजागर और अपात्र धुंधले, स्टाफ़ पुष्टि के पीछे (देखें [आयु/ग्रेड पात्रता](#agegrade-eligibility-kiosk-side)); कक्ष चुनने पर उस व्यक्ति की लंबित विज़िट में एक `{ session: { serviceTimeId, groupId } }` visitSession लिखा जाता है (`src/helpers/VisitSessionHelper.ts`)। "None" उसे साफ़ करता है।
4. **पूरा करें** (`app/checkinComplete.tsx`) — `pendingVisits` के साथ `POST /attendance/visits/checkin` (हर एक पर उसका `checkinType` और `checkedInById` अंकित), फिर प्रिंटर कॉन्फ़िगर होने पर लेबल प्रिंट होते हैं और lookup पर स्वतः लौटता है। `409` capacity या `notOpen` उत्तर नामित कक्ष को कारण के साथ दिखाता है (भरा/बंद, या चेक-इन खुला नहीं); अनुपात चेतावनी staff पुष्टि की पेशकश करती है जो `acknowledgeWarnings=true` के साथ फिर सबमिट करती है।

**चेक-आउट** स्क्रीन (`app/checkout.tsx`) 4-अक्षर का सुरक्षा कोड एक स्वतः-फ़ोकस इनपुट से स्वीकार करती है -- इसलिए USB/Bluetooth keyboard-wedge बारकोड स्कैनर बिना कैमरे के काम करते हैं -- या उसी वर्णमाला वाला स्क्रीन कीपैड, 4 अक्षरों पर स्वतः सबमिट। **Scan** बटन शेयर्ड `src/components/CodeScanner.tsx` कैमरा वाली sheet खोलता है (डिफ़ॉल्ट रूप से back-facing, QR, Code 128, और Code 39 स्वीकार करता है), ताकि बिना wedge स्कैनर वाले स्टेशन pickup लेबल पढ़ सकें; स्कैन किया गया कोड टाइप किए गए इनपुट के समान `handleCode()` पथ में जाता है। **Search by name** बटन कीपैड को `src/components/HouseholdSearch.tsx` से बदलता है (डिफ़ॉल्ट रूप से अंतिम नाम, **Use phone number** से फ़ोन); व्यक्ति चुनने पर परिवार लोड होता है और सभी सदस्य ids के साथ `GET /attendance/visits/active?peopleIds=` कॉल होता है, और उसी pickup दृश्य पर पहुँचता है। दोनों तरह से यह लिए जा रहे बच्चों को चेकबॉक्स के रूप में दिखाता है (डिफ़ॉल्ट रूप से सभी चुने हुए; `selectedPersonIds` सबमिट होने वाले `visitIds` को फ़िल्टर करता है, और कोई न चुने जाने पर pickup बटन निष्क्रिय होते हैं), और परिवार के **trusted pickup people** को परिवार के वयस्कों के फ़ोटो ग्रिड के साथ टैप-योग्य कार्ड के रूप में पेश करता है (साथ में एक "Other" मुक्त-टेक्स्ट विकल्प जिसकी not-authorized नामों से fuzzy जाँच होती है -- देखें [Trusted and not-authorized pickup](#trusted-and-not-authorized-pickup)), फिर चुने गए व्यक्ति के नाम/id के साथ `POST /attendance/visits/checkout` भेजता है। manned मोड में स्क्रीन **Page a parent** (`POST /attendance/checkin/page`) और **security-label reprint** भी देती है -- `reprint()` `LabelHelper.getAllLabelsFor(...)` से परिवार के लेबल फिर बनाता है और उन्हें चेक-इन वाले उसी `PrintUI` पाइपलाइन से भेजता है।

स्टेशन का व्यक्तित्व एक AsyncStorage फ़्लैग `@StationMode` (`"self"` | `"manned"`, `app/adminSettings.tsx` में टॉगल) है। एक दूसरा प्रति-टैबलेट फ़्लैग, `@StartOnScanner` (`CachedData.startOnScanner`), lookup स्क्रीन को माउंट पर `/scan` पर ले जाता है, और `scan.tsx` हर प्रिंट के बाद lookup पर लौटने के बजाय कैमरे पर ही रहता है। manned मोड lookup स्क्रीन पर चेक-आउट प्रवेश बिंदु और परिवार स्क्रीन से प्रति-सदस्य प्रोफ़ाइल संपादन (`POST /membership/people`) जोड़ता है। किओस्क की सुरक्षा अंतर्निहित है: एक वैकल्पिक PIN (`app/setPin.tsx`, `src/components/PinEntryModal.tsx`) admin और printer स्क्रीन को गेट करता है, admin स्क्रीन केवल हेडर लोगो पर 7 तेज़ टैप से खुलती है, और एक निष्क्रिय attract स्क्रीन (`src/hooks/useInactivityTimer.ts`) परिवारों के बीच नियंत्रण लेती है।

## सेल्फ़ चेक-इन (B1App)

सदस्य b1.church पोर्टल से `/mobile/checkin` स्क्रीन पर चेक इन करते हैं (`B1App/src/app/[sdSlug]/mobile/components/ScreenRouter.tsx` द्वारा `screens/CheckinPage.tsx` पर रूट)। इसके लिए लॉग-इन उपयोगकर्ता चाहिए और यह वही चार चरण चलता है जो किओस्क चलाता है -- सेवाएँ → परिवार → समूह → पूरा -- उन्हीं endpoints के विरुद्ध, स्थिति `B1App/src/helpers/CheckinHelper.ts` में। किओस्क से अंतर: परिवार लॉग-इन उपयोगकर्ता के अपने `householdId` से आता है (कोई खोज चरण नहीं), और कोई लेबल प्रिंटिंग नहीं है -- इसके बजाय पूर्णता स्क्रीन बैच का सुरक्षा कोड एक QR (`qrcode.react`) के रूप में दिखाती है, "show this at a check-in station" संकेत के साथ। यदि पृष्ठ लोड होने पर परिवार पहले से चेक इन है, तो एक "Show check-in code" बटन पहली मौजूदा विज़िट (`GET /attendance/visits/checkin` से) से QR फिर दिखाता है जिसमें `securityCode` हो। चेक-इन सबमिट के समय तुरंत दर्ज होता है (कोई लंबित स्थिति नहीं); QR केवल किओस्क पर लेबल प्रिंटिंग चलाता है।

**फ़ोन-से-किओस्क लेबल प्रिंटिंग** (`B1Checkin/app/scan.tsx`, लुकअप स्क्रीन पर QR "Scan code" बटन से पहुँचा): किओस्क `CodeScanner` (एक `expo-camera` `CameraView`, डिफ़ॉल्ट रूप से फ़्रंट-फ़ेसिंग, पलटने योग्य) दिखाता है जो QR कोड स्कैन करता है। `ScanCodeHelper.parse()` एक payload तभी स्वीकार करता है जब वह सुरक्षा-कोड वर्णमाला में केवल 4-अक्षर का कोड हो, और `ScanCodeHelper.isRepeat()` उसी कोड को 4 सेकंड के लिए अनदेखा करता है, इसलिए B1App QR और छपे लेबल का QR ब्लॉक दोनों काम करते हैं। स्क्रीन फिर चेक-आउट पुनः-प्रिंट पथ का अनुसरण करती है -- `GET /attendance/visits/code/{code}` → `GET /membership/people/ids` → `LabelHelper.getAllLabelsFor(visits, people, code)` → `PrintUI` -- और लुकअप पर लौटती है। स्कैन के समय कोई उपस्थिति लिखी नहीं जाती; केवल लेबल। बिना सक्रिय विज़िट वाले कोड, बिना प्रिंटर वाले स्टेशन, और बिना लेबल वाले समूह हर एक एक toast दिखाते हैं और लुकअप पर लौटते हैं।

प्रकार और `ApiHelper`/`ArrayHelper` `@churchapps/helpers` और `@churchapps/apphelper` से आते हैं; B1Admin के साथ कोई React कंपोनेंट साझा नहीं होता।

## एडमिन-पक्ष उपस्थिति (B1Admin)

- **Setup** -- `/attendance` (`B1Admin/src/attendance/AttendancePage.tsx`) संरचना tree रेंडर करता है और सेवाएँ (`ServiceEdit.tsx`) और सेवा समय (`ServiceTimeEdit.tsx`) बनाता है। परिसर डेटा `useCampuses()` hook के माध्यम से membership से आता है।
- **मैन्युअल उपस्थिति** उपस्थिति अनुभाग पर नहीं, बल्कि समूह पक्ष पर रहती है: `B1Admin/src/groups/components/GroupSessionsTab.tsx` सत्र बनाता है (`POST /attendance/sessions`; जोड़ते समय, `SessionEdit.tsx` चुने गए सेवा समय को साझा करने वाले हर अन्य समूह के लिए एक सत्र शामिल कर सकता है, उस तारीख पर पहले से सत्र वाले समूहों को छोड़ते हुए) और `POST /attendance/visitsessions/log` के माध्यम से लोगों को उपस्थित चिह्नित करता है, जो उस व्यक्ति और सत्र के लिए विज़िट खोजता या बनाता है। समूह लीडर `attendance.edit` अनुमति के बिना अपने समूहों की उपस्थिति दर्ज कर सकते हैं -- नियंत्रक `au.leaderGroupIds` जाँचते हैं।
- **रिपोर्टिंग** -- उपस्थिति रुझान और समूह उपस्थिति सर्वर-परिभाषित रिपोर्ट हैं (`B1Admin/src/components/reporting/ReportWithFilter.tsx` ReportingApi के विरुद्ध; परिभाषाएँ `Api/reports/*.json` में)। दोनों `startDate`/`endDate` लेते हैं (अंतिम तारीख समावेशी); रुझान रिपोर्ट डिफ़ॉल्ट रूप से एक साल पहले से आज तक होती है और प्रति-सप्ताह `sessionDates` कॉलम जोड़ती है, और समूह उपस्थिति का स्क्रीन tree हर विज़िट का `checkinTime` और व्यक्ति का `membershipStatus` शामिल करता है। समूह उपस्थिति का CSV सहयोगी `groupAttendanceDownload` रिपोर्ट से आता है, जिसे `GroupAttendanceDownloadHelper` हर समूह सदस्य या चेक-इन किए गए उपस्थित व्यक्ति के लिए एक पंक्ति में बदलता है (`groupMembers` और विज़िट के `personId` का संघ, हर समूह के लिए हर व्यक्ति एक बार) जिसमें हर तारीख वाले सत्र के लिए एक उपस्थित/अनुपस्थित कॉलम होता है, और दोहराए गए सत्र नामों को (` #2`) क्रमांकित करता है ताकि एक कॉलम दूसरे को न मिटाए; व्यक्ति-प्रति इतिहास `GET /attendance/attendancerecords?personId=` है (`B1Admin/src/people/components/PersonAttendance.tsx`)।

## लेबल प्रिंटिंग

### टेम्पलेट और डिज़ाइनर

चर्च अपने लेबल B1Admin में `/mobile/checkin/labels` पर डिज़ाइन करते हैं (`B1Admin/src/mobile/LabelsPage.tsx` + `src/mobile/components/LabelEditor.tsx`, जो Check-In सेटिंग्स पेज से पहुँचे जाते हैं)। टेम्पलेट एक `labelTemplates` पंक्ति है जिसका `content` ब्लॉकों का JSON array है -- `text`, `field`, `barcode`, `qrcode`, या `box` -- हर एक प्रतिशत निर्देशांक में फ़ॉन्ट, संरेखण, symbology (`code39`/`code128`/`qr`), और वैकल्पिक दृश्यता शर्तों के साथ स्थित (जैसे केवल तब एलर्जी बॉक्स रेंडर करना जब `person.nametagNotes` खाली न हो)। दो `labelType` हैं: `nametag` (हर चेक-इन व्यक्ति के लिए एक; `person.displayName`, `sessions`, `securityCode`, और `person.isBirthdayWeek` जैसे फ़ील्ड -- `"true"` जब जन्मदिन का महीना/दिन आज से 3 दिन के भीतर हो, वर्ष के अंत को लपेटते हुए, `LabelHelper.isBirthdayWithin()` से गणना; साथ ही `person.age` (पूरे वर्ष, या 24 महीने से कम पर `"{n} mo"`, `LabelHelper.formatAge` से), `person.grade`, `person.birthDate` (YYYY-MM-DD, स्थानीय तिथि के रूप में पढ़ी जाती है, टैबलेट के locale में छपती है), `checkinType`, और `checkedInBy.name` / `checkedInBy.phone` (लोड किए गए परिवार से `checkedInById` वाला वयस्क; फ़ोन पहले mobile, फिर home, फिर work)) और `pickup` (हर परिवार के लिए एक; `children`, `childrenAllergies` जैसे फ़ील्ड)। सर्वर चर्च में हर प्रकार के लिए केवल एक डिफ़ॉल्ट लागू करता है (`LabelTemplateController.save`)। डिज़ाइनर किओस्क के बंडल लेबलों जैसे स्टार्टर टेम्पलेट देता है और नमूना डेटा पर पूर्वावलोकन करता है। फ़ील्ड `LabelEditor.tsx` के `FIELD_DEFS` में एक बार घोषित होते हैं (key, label key, sample, label types); नए फ़ील्ड के लिए वहाँ एक पंक्ति, `en.json` में उसका `attendance.labels.*` लेबल, और किओस्क के `LabelHelper.getNametagContext()` में मान चाहिए। `checkinType` विशेष है: संदर्भ में स्थिर अंग्रेज़ी मान (`Member` / `Guest` / `Volunteer`) होता है, ताकि शर्तें और बारकोड किसी भी किओस्क भाषा में मेल खाएँ, जबकि `LabelRenderer.render()` फ़ील्ड ब्लॉकों के लिए अनुवादित टेक्स्ट वाला अलग `printed` संदर्भ लेता है; डिज़ाइनर इस पर Equals / Does not equal शर्त के लिए इन तीन मानों का select देता है। बंडल HTML फ़ॉलबैक लेबल केवल `[Name]`, `[Sessions]`, `[Allergies]`, और `[PickupCode]` भरते हैं।

### किओस्क पर रेंडरिंग और प्रिंटिंग

चेक-इन पूरा होने पर `B1Checkin/src/helpers/LabelHelper.ts` हर लंबित विज़िट पर समूह फ़्लैग से तय करता है कि क्या प्रिंट करना है: `printNametag` समूहों के लिए नेमटैग, और यदि किसी विज़िट ने `parentPickup` समूह को छुआ है तो एक परिवार पिकअप लेबल। `checkinType` `volunteer` वाली विज़िट `LabelHelper.selectChildVisits()` द्वारा छोड़ी जाती हैं, इसलिए Parent Pickup कक्ष में एक चाइल्डकेयर कार्यकर्ता कभी पिकअप लेबल ट्रिगर नहीं करता। चेक-इन प्रतिक्रिया से सुरक्षा कोड बच्चों के नेमटैग और पिकअप लेबल पर जाता है; वयस्क नेमटैग बिना कोड के प्रिंट होते हैं। यदि चर्च के पास टेम्पलेट हैं, तो `LabelRenderer` (`src/helpers/LabelRenderer.ts`) ब्लॉक + एक फ़ील्ड संदर्भ को एक स्वतंत्र HTML दस्तावेज़ में बदलता है; अन्यथा `B1Checkin/assets/labels/` में बंडल HTML लेबल placeholder प्रतिस्थापन के साथ उपयोग होते हैं।

बारकोड `B1Checkin/src/helpers/barcode.ts` में शुद्ध-TypeScript encoders द्वारा inline SVG के रूप में बनाए जाते हैं -- Code 39 पैटर्न तालिकाएँ और Code 128 (code set B, mod-103 checksum के साथ) चौड़ाई तालिकाएँ, साथ में `qrcode` पैकेज के माध्यम से QR। **ये encoders जानबूझकर B1Admin में दोहराए गए हैं** (`LabelEditor.tsx` वही तालिकाएँ inline करता है, एक कोड टिप्पणी में नोट है) ताकि डिज़ाइनर पूर्वावलोकन किओस्क आउटपुट से पिक्सल-समान हों; एक में बदलाव दूसरे में प्रतिबिंबित होना चाहिए।

प्रिंट पाइपलाइन (`src/components/PrintUI.tsx`) हर HTML लेबल को एक `WebView` में रेंडर करती है, `react-native-view-shot` के माध्यम से JPG में कैप्चर करती है, और इमेज URIs को मूल **printer-helper** Expo मॉड्यूल (`B1Checkin/modules/printer-helper/`) को सौंपती है। मॉड्यूल `scan()`, `checkInit()`, `printUris()`, और स्थिति इवेंट देता है, दोनों प्लेटफ़ॉर्म पर हर ब्रांड के लिए एक provider के साथ:

| ब्रांड | Android | iOS | टिप्पणियाँ |
|-------|---------|-----|-------|
| Brother | `BrotherProvider.kt` (Brother print SDK) | `BrotherProvider.swift` (`BRLMPrinterKit.xcframework`) | QL-श्रृंखला नेटवर्क प्रिंटर (QL-800/810W/820NWB/1100/1110NWB…), डाई-कट 29×90 लेबल, अनुशंसित डिफ़ॉल्ट |
| Zebra | `ZebraProvider.kt` (Link-OS SDK) | `ZebraProvider.swift` + `ZebraBridge` | नेटवर्क discovery + TCP/ZPL इमेज प्रिंटिंग |

प्रिंटर चयन `app/printers.tsx` पर रहता है (नेटवर्क स्कैन `brand~model~ip` प्रविष्टियाँ लौटाता है; एक **Enter IP address** sheet एक निश्चित `MANUAL_MODELS` सूची से IPv4 सत्यापन के साथ मैन्युअल रूप से एक जोड़ता है, और सहेजा गया मैन्युअल प्रिंटर हर स्कैन के बाद सूची में फिर जोड़ा जाता है; चयन AsyncStorage में बना रहता है), और `src/helpers/PrinterLog.ts` एक ऑन-डिवाइस डायग्नोस्टिक लॉग रखता है जो किओस्क हेडर में एक लाइव स्थिति बिंदु के माध्यम से दिखता है।

## अतिथि पंजीकरण

दो पथ चेक-इन के बीच एक व्यक्ति बनाते हैं:

- **किओस्क पर** -- परिवार स्क्रीन का "Add guest" `B1Checkin/app/addGuest.tsx` खोलता है, जो पहले `GET /membership/people/search?term=` से मौजूदा गैर-सदस्य मैच खोजता है और अन्यथा `POST /membership/people` से एक नया बनाता है, जो वर्तमान परिवार से जुड़ता है (वैकल्पिक Email फ़ील्ड भरा हो तो `contactInfo.email` के साथ; मेल खाने वाला रिकॉर्ड अपडेट नहीं होता)। अतिथि फिर समूह असाइनमेंट से किसी भी सदस्य की तरह गुज़रता है।
- **QR के माध्यम से सेल्फ़-सर्व** -- जब चर्च सेटिंग `enableQRGuestRegistration` चालू हो (B1Admin की चेक-इन सेटिंग्स में कॉन्फ़िगर, `GET /membership/settings/public/{churchId}` से पढ़ी गई), तो किओस्क लुकअप स्क्रीन `https://{subdomain}.b1.church/guest-register?serviceId=` से जुड़ा QR कोड दिखाती है। वह B1App पृष्ठ (`src/app/[sdSlug]/(public)/guest-register/page.tsx`) आने वाले परिवार को गुमनाम `POST /membership/people/guest-register` endpoint के माध्यम से अपने फ़ोन पर स्वयं को पंजीकृत करने देता है, किओस्क की कतार चलती रखते हुए। QR शीट पर एक **Register here** बटन भी है जो वही पृष्ठ किओस्क पर (`app/guestRegister.tsx`) एक गुप्त, कैश-रहित `WebView` में खोलता है; `src/helpers/GuestRegisterHelper.ts` QR और WebView दोनों के लिए URL बनाता है और `https://{subdomain}.b1.church/guest-register` से बाहर के नेविगेशन को रोकता है। **Done**, बैक, या 120 सेकंड की निष्क्रियता पर स्क्रीन लुकअप पर वापस जाती है (फ़ॉर्म टाइपिंग WebView से गतिविधि के रूप में प्रसारित होती है), WebView को अनमाउंट करते हुए ताकि एक परिवार की प्रविष्टियाँ अगले तक न पहुँचें।

QR साइन-अप उन चर्च सेटिंग्स से चलता है जो B1Admin के **QR Guest Registration** कार्ड (`src/mobile/CheckInPage.tsx`) से सहेजी गई हैं:

| सेटिंग | दृश्यता | उद्देश्य |
|---|---|---|
| `enableQRGuestRegistration` | public | किओस्क QR और गुमनाम endpoints के लिए opt-in स्विच |
| `guestRegistrationFields` | public | JSON map: `title`, `email`, `phone`, `householdRole`, `address`, `birthDate`, `gender`, `maritalStatus`, `grade`, `comments`, `photo` → `"off"` / `"optional"` / `"required"`। डिफ़ॉल्ट: email, phone, और household role वैकल्पिक, बाकी off। पहला/अंतिम नाम हमेशा आवश्यक हैं |
| `guestRegistrationImage` | public | हेडर फ़ोटो URL; B1App इसे फ़ॉर्म और पुष्टि स्क्रीन पर आइकन की जगह 16:9 में रेंडर करता है |
| `guestRegistrationGroupId` | private | वह समूह जिसमें हर साइन-अप जुड़ता है (अतिथि इसे कभी नहीं देखते या चुनते) |
| `guestRegistrationRecordAttendance` | private | उस समूह के लिए उपस्थिति भी दर्ज करने हेतु `"true"` |

B1App का `src/components/checkin/GuestRegister.tsx` गुमनाम `GET /membership/people/guest-register/options?churchId=` से चेकलिस्ट लाता है और केवल शामिल फ़ील्ड रेंडर करता है (प्राथमिक संपर्क पर marital status और address; हर सदस्य के लिए email, phone, birth date, gender, grade, और photo, जिनमें email, phone, और photo केवल प्राथमिक संपर्क पर आवश्यक हो सकते हैं; एक comments बॉक्स), और केवल वही भेजता है। फ़ोटो ब्राउज़र में apphelper के `ImageEditor` से 4:3 में crop होते हैं और PNG data URLs के रूप में भेजे जाते हैं; `sanitize()` उन्हें `PhotoDataUrl.isAcceptable` से जाँचता है और वे नए व्यक्ति का प्रोफ़ाइल फ़ोटो बनते हैं। सर्वर `PersonHelper.registerGuestHousehold()` चलने से पहले `GuestRegistrationHelper.sanitize()` में चेकलिस्ट फिर लागू करता है -- off फ़ील्ड हटाए जाते हैं, आवश्यक या सूची से बाहर के मान छूटने पर 400। यह पहले हर उस सदस्य के लिए `PersonRepo.findGuestMatch()` कॉल करता है जिसके पास email या phone है: ठीक एक जीवित व्यक्ति जिसका पहला नाम और वही email या phone अंक हों, पुनः उपयोग होता है (शून्य या कई मैच पर नया व्यक्ति बनता है, इसलिए यह अनुमान नहीं लगाता)। बिना संपर्क वाले सदस्य का मिलान मैच हुए परिवार के भीतर पहले नाम से होता है। पुनः उपयोग किए गए लोग कभी संपादित नहीं होते, इसलिए गुमनाम फ़ॉर्म संग्रहीत विवरण नहीं बदल सकता, और उत्तर सबमिट किए गए नाम लौटाता है। मैच न हुए सदस्य मैच हुए परिवार या नए परिवार में `membershipStatus: "Visitor"` के रूप में जुड़ते हैं, और हर नए व्यक्ति के लिए `person.created` भेजते हैं। इसके बाद विफलताएँ लौटाने के बजाय लॉग होती हैं: सदस्य कॉन्फ़िगर्ड समूह में जोड़े जाते हैं (`group.member.added`); यदि attendance रिकॉर्डिंग चालू है, तो `AttendanceModuleGateway.recordAttendance()` हर सदस्य को समूह की हर उस service time के लिए उपस्थित चिह्नित करता है जिसका शेड्यूल हो और जिसकी check-in विंडो (`CheckinGateHelper.isServiceTimeOpen`) अभी खुली हो, आज की चर्च-स्थानीय तारीख के लिए सत्र आवश्यकता होने पर बनाते हुए -- बिना शेड्यूल की service times और विंडो के बाहर के sign-ups कुछ दर्ज नहीं करते; और comments परिवार के मुखिया पर एक छिपी हुई person-note बातचीत बन जाते हैं (संदेश लेखक "Guest sign-up"), `person.conversationId` के माध्यम से जुड़े।

## संबंधित पृष्ठ

- [Attendance Endpoints](../api/endpoints/attendance.md) -- परिसर, सेवाओं, सत्रों, विज़िटों और विज़िट सत्रों के लिए पूर्ण REST सतह
- [Membership Endpoints](../api/endpoints/membership.md) -- लोग, परिवार और समूह
- [Webhooks](../api/webhooks.md) -- `session.created`, `attendance.recorded`, और `attendance.checkout` इवेंट
- [Module Structure](../api/module-structure.md) -- attendance मॉड्यूल सर्वर-साइड पर कैसे व्यवस्थित है
