---
title: "समूह का पेज"
description: "B1 Admin में किसी समूह के पेज पर अपनी राह खोजें: उसका विवरण और स्थिति के झंडे, Edit, Email, Text, Notify, Share, और Duplicate क्रियाएं, और Members, Sessions, Calendar, Linked forms, Leader notes, और Health अनुभाग।"
---

# समूह का पेज

<div class="article-intro">

B1 Admin में हर समूह का अपना पेज होता है। बाईं ओर दिखता है कि समूह कौन है और उसने क्या चालू किया है; दाईं ओर उसके सदस्यों, उपस्थिति sessions, कैलेंडर, linked forms, leader notes, और health का सारांश है, हर एक के साथ पूरे दृश्य का लिंक। यह पेज बताता है कि कौन सी चीज़ कहाँ मिलेगी, कौन से बटन किस अनुमति के साथ दिखते हैं, और serving teams व गोपनीय समूह कैसे अलग हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपके पास कम से कम एक समूह होना चाहिए। देखें [Creating Groups](./creating-groups.md)।
- पूरी Groups सूची खोलने के लिए आपको **Edit Groups**, **View Group Members**, या **View People** चाहिए (या **View People Names Only** के साथ **View Attendance** या **Edit Attendance**)। जिन group leaders के पास ये अनुमतियाँ नहीं हैं, वे अपने समूह [Dashboard](../dashboard.md#my-tasks-and-my-groups) पर **My Groups** से खोलते हैं। देखें [Roles & Permissions](../people/roles-permissions.md)।

</div>

## समूह खोलना

[Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (B1 Admin में ऊपर-बाईं ओर का सर्च बार), **People** का विस्तार करें, **Groups** पर क्लिक करें, और समूह के नाम पर क्लिक करें। समूह Dashboard पर **My Groups** से, किसी व्यक्ति के profile के **Groups** अनुभाग से, [Attendance](../attendance/index.md) पेज की **Rooms** सूची से, और [Group Health](./groups-health.md) तालिका से भी खुलते हैं। हर समूह का एक वेब पता होता है जो **/groups/** और उसके बाद उसकी ID के रूप में होता है, इसलिए आप किसी एक को बुकमार्क कर सकते हैं।

## समूह का विवरण

बायाँ स्तंभ समूह की पहचान है:

- समूह का **फ़ोटो** (कोई सेट न होने पर एक सामान्य समूह आइकन), समूह का **नाम**, और उसकी **श्रेणी**। सेवा टीम के लिए श्रेणी की जगह यहाँ **Team** दिखता है।
- **Meeting Time** बड़े अक्षरों में, और उसके नीचे **Meeting Location**, जब वे भरे हों।
- समूह का **विवरण**, सादे पाठ के रूप में।
- स्थिति चिप्स की एक पंक्ति, हर एक पर हरा निशान जब सेटिंग चालू हो और धूसर क्रॉस जब बंद हो: **Track Attendance**, **Print Nametag**, **Parent Pickup**, **Discussions**, और **Announcements**। बंद अवस्थाएँ भी दिखती रहती हैं, ताकि एक नज़र में पता चले कि कोई chat feed या check-in विकल्प बंद है।
- समूह के **labels**, उसके बाद वे **service times** जिन्हें वह सौंपा गया है।

ये सब समूह की सेटिंग्स से आते हैं। हर एक का अर्थ और उसे बदलने का तरीका जानने के लिए देखें [Configuring Group Settings](./creating-groups.md#configuring-group-settings)।

## क्रियाएं

विवरण के नीचे समूह की क्रियाएं हैं। B1 Admin केवल वही दिखाता है जिसकी अनुमति आपके पास है:

| क्रिया | यह क्या करती है | इसे कौन देखता है |
|--------|--------------|-------------|
| **Edit** | **Group Details** फ़ॉर्म खोलता है, जहाँ से आप समूह को **Archive** या **Delete** भी कर सकते हैं। देखें [Configuring Group Settings](./creating-groups.md#configuring-group-settings)। | **Edit Groups** |
| **Email** | ईमेल पता वाले हर सदस्य को ईमेल भेजता है। देखें [Emailing Group Members](./group-members.md#emailing-group-members)। | **Edit Group Members** |
| **Text** | हर उस सदस्य को टेक्स्ट भेजता है जिसका मोबाइल नंबर है और जिसने बाहर रहने का विकल्प नहीं चुना। देखें [Texting Group Members](./group-members.md#texting-group-members)। | **Send Text Messages**, और केवल तब जब एक [texting provider](../settings/church-settings.md#texting) जुड़ा हो |
| **Notify** | B1.church ऐप इस्तेमाल करने वाले सदस्यों को push notification भेजता है। देखें [Sending Push Notifications to Group Members](./group-members.md#sending-push-notifications-to-group-members)। | **Edit Group Members** |
| **Share** | आपकी B1.church साइट पर समूह के पेज का लिंक और QR कोड दिखाता है। देखें [Sharing a Group Link](./creating-groups.md#sharing-a-group-link)। | सभी, नियमित समूहों के लिए जो गोपनीय या archived नहीं हैं |
| **Duplicate** | समूह की सेटिंग्स एक नए समूह में कॉपी करता है। देखें [Duplicating a Group](./creating-groups.md#duplicating-a-group)। | **Edit Groups** |

जब आप समूह संपादित कर रहे हों, तो सेव या रद्द करने तक क्रिया बटन छिपे रहते हैं।

## अनुभाग

पेज के दाईं ओर हर क्षेत्र का एक छोटा सारांश है। हर सारांश **All members** जैसे लिंक के साथ खत्म होता है, जो उसी जगह पूरा दृश्य खोलता है; दृश्यों के बीच लौटने के लिए समूह के नाम वाले **Back to** लिंक पर क्लिक करें। (जैसे-जैसे आप दृश्यों के बीच जाते हैं, एड्रेस बार बदलता है, इसलिए आप सीधे किसी समूह की सदस्य सूची या sessions का लिंक बुकमार्क या साझा कर सकते हैं।)

### Members

अधिकतम छह सदस्यों के नाम चिप्स के रूप में दिखाता है, हर leader के नाम के बाद **Leader** के साथ, फिर सदस्यों और leaders की गिनती, और जब लोग शामिल होने की प्रतीक्षा कर रहे हों, तो कितने अनुरोध लंबित हैं (जैसे "2 pending")। यदि आप लोगों को देख सकते हैं तो नाम व्यक्ति के रिकॉर्ड के लिंक होते हैं। सदस्य सूची खोलने के लिए **All members** पर क्लिक करें, जहाँ आप सदस्य जोड़ते और हटाते हैं, leaders नियुक्त करते हैं, join अनुरोध स्वीकृत करते हैं, सदस्यों को संदेश भेजते हैं, प्रिंट करते हैं, और निर्यात करते हैं। देखें [Group Members](./group-members.md) और [Group Join Requests](./group-join-requests.md)।

नाम देखने के लिए आपको **View Group Members**, **View Attendance**, या **Edit Attendance** चाहिए; अन्यथा केवल **All members** लिंक दिखता है।

### Sessions

उन समूहों के लिए जो उपस्थिति ट्रैक करते हैं, नवीनतम session की तारीख ("Latest Mar 3, 2026") और समूह के कुल sessions की संख्या दिखाता है। sessions की सूची खोलने और उपस्थिति दर्ज करने के लिए **All sessions** पर क्लिक करें। देखें [Recording Attendance](../attendance/recording-attendance.md)।

यदि **Track Attendance** बंद है, तो अनुभाग कहता है "Turn on attendance tracking to record sessions and check-ins for this group."। **Edit Groups** वाले लोग समूह की सेटिंग खोले बिना वहीं **Enable Attendance** पर क्लिक करके उसे चालू कर सकते हैं। देखें [Turning On Attendance Tracking from the Group Page](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page)।

### Calendar

समूह के अगले इवेंट (**Next** लेबल वाला) का शीर्षक और तारीख दिखाता है, या जब कुछ निर्धारित न हो तो उसका सबसे हाल का इवेंट (**Last**)। समूह के इवेंट देखने और एक साथ बैठकों का एक सत्र जोड़ने के लिए **All events** पर क्लिक करें। देखें [Group Calendar](./group-calendar.md)।

### Linked forms

केवल तभी दिखता है जब कम से कम एक Stand Alone form [समूह से जुड़ा](../forms/creating-forms.md#linking-a-form-to-a-group) हो, और केवल समूह के leaders और **Form Admin** वाले लोगों को। हर form पर **Open** या **Closed** दिखता है। Form admins किसी form को खोलने के लिए उस पर क्लिक कर सकते हैं, या Forms पेज पर जाने के लिए **All forms**। देखें [Linked Forms](./group-members.md#linked-forms)।

### Leader notes

केवल तभी दिखता है जब आप इस समूह के leader हों। सबसे नया note और उनकी संख्या दिखाता है; केवल समूह के leaders को दिखने वाले notes पढ़ने और लिखने के लिए **All notes** पर क्लिक करें। देखें [Leader Notes](./group-members.md#leader-notes)।

### Health

"12 members · 3 joined · 1 left in 90 days" जैसा दिखाता है। समूह की सदस्यता, उपस्थिति, आयु, और लिंग के चार्ट देखने के लिए **See health** पर क्लिक करें। देखें [One Group's Health](./groups-health.md#one-groups-health)। इस अनुभाग के लिए **View Group Members** चाहिए।

## Serving Teams और Ministries

[Serving](../serving/index.md) क्षेत्र की serving teams और ministries समूहों के रूप में सहेजी जाती हैं और उसी पेज पर खुलती हैं, लेकिन वे सारांश छोड़ देती हैं:

- **team** सीधे उसकी सदस्य सूची पर खुलती है, उसके बाद एक **Block-out dates** कार्ड आता है, जहाँ **Edit Plans** वाला स्टाफ़ वे तारीखें दर्ज करता है जब स्वयंसेवक सेवा नहीं कर सकते। देखें [Block-Out Dates](../serving/plans.md#block-out-dates)। पहचान स्तंभ में श्रेणी की जगह **Team** दिखता है, और केवल **Meeting Location** (कोई meeting time, विवरण, या स्थिति चिप्स नहीं)। किसी team को संपादित करने पर केवल उसका **Group Name** और **Meeting Location** दिखते हैं।
- **ministry** सीधे उसकी सदस्य सूची पर खुलती है।

Teams और ministries में Sessions, Calendar, या Health अनुभाग नहीं होते, और वे मुख्य Groups पेज पर सूचीबद्ध नहीं होतीं; उन्हें **Serving** से प्रबंधित करें।

## गोपनीय समूह

जो समूह **Confidential group** के रूप में चिह्नित है, वह Groups सूची से हटा दिया जाता है, और जो कोई सदस्य नहीं है उसके लिए उसका पेज Dashboard पर रीडायरेक्ट करता है, जब तक उसके पास **View Group Members**, **Edit Groups**, या **View People** न हो। समूह के सदस्य उसे हमेशा खोल सकते हैं। देखें [Configuring Group Settings](./creating-groups.md#configuring-group-settings)।

## कौन क्या कर सकता है {#who-can-do-what}

| यह करने के लिए | आपको चाहिए |
|------------|----------|
| Groups सूची और समूह पेज खोलना | **Edit Groups**, **View Group Members**, या **View People**; या **View Attendance** या **Edit Attendance** के साथ **View People Names Only**; या सदस्य होना (अपने समूहों के लिए) |
| समूह जोड़ना, संपादित, duplicate, archive, restore, या delete करना, archived समूह दिखाना, groups सूची निर्यात करना, **Enable Attendance** चालू करना | **Edit Groups** |
| सदस्यों के नाम, group health, समूह पर लंबित अनुरोधों की गिनती, और rosters प्रिंट करना | **View Group Members** (उपस्थिति ले सकने वाले लोगों को भी सदस्यों के नाम दिखते हैं; leaders अपने समूह का roster प्रिंट कर सकते हैं) |
| सदस्य जोड़ना और हटाना, leaders बनाना या हटाना, join अनुरोध स्वीकृत या अस्वीकृत करना, समूह को ईमेल या notify करना, सदस्यों को in-app संदेश भेजना, Groups पेज पर **pending requests** बटन देखना | **Edit Group Members** |
| समूह को टेक्स्ट करना | **Send Text Messages** और एक जुड़ा texting provider |
| समूह से किसी सदस्य का profile खोलना | **View People** |
| sessions जोड़ना और उपस्थिति सहेजना | **Edit Attendance** |
| हर session में कौन आया और उपस्थिति की गिनती देखना | **View Attendance**, या समूह का नेतृत्व करना |
| B1 Admin में समूह के लिए इवेंट जोड़ना | **Edit Content**, या समूह का नेतृत्व करना |
| B1 Admin में समूह का इवेंट हटाना | **Edit Content** |
| leader notes पढ़ना और लिखना, linked forms देखना | समूह का नेतृत्व करना (linked forms **Form Admin** को भी दिखते हैं) |

अनुमति के नाम वैसे ही हैं जैसे **Edit Permissions** पैनल में दिखते हैं। देखें [Configuring Permissions](../settings/roles-permissions.md#configuring-permissions)।

## संबंधित लेख

- [Creating Groups](./creating-groups.md) -- समूह और उसकी सेटिंग्स सेट करें
- [Group Members](./group-members.md) -- सदस्य, leaders जोड़ें, और समूह से संवाद करें
- [Group Calendar](./group-calendar.md) -- समूह की बैठकें शेड्यूल करें
- [Recording Attendance](../attendance/recording-attendance.md) -- समूह पेज से sessions और उपस्थिति
- [Groups Health](./groups-health.md) -- सदस्यता और उपस्थिति के रुझान
