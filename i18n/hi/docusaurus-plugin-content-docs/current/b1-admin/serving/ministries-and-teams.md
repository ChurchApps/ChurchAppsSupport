---
title: "मंत्रालय, टीमें, और योजना प्रकार"
description: "B1 Admin में Serving क्षेत्र सेट करें: मंत्रालय बनाएँ, serving teams और leaders जोड़ें, योजना प्रकार बनाएँ और संपादित करें, और अपनी पहली योजना बनाने से पहले content providers जोड़ें।"
---

# मंत्रालय, टीमें, और योजना प्रकार

<div class="article-intro">

Serving की हर चीज़ तीन निर्माण-खंडों पर टिकी है। **मंत्रालय** एक विभाग है, जैसे Worship या Kids; उसके अपने योजना प्रकार, टीमें, और content providers होते हैं। **Serving team** किसी मंत्रालय के भीतर स्वयंसेवकों का एक समूह है जिससे पद भरे जा सकते हैं। **योजना प्रकार** किसी मंत्रालय के भीतर एक आवर्ती प्रकार की सेवा है, जैसे "Sunday 9 AM" या "Elementary", और योजनाएँ स्वयं उसी में रहती हैं। इन्हें एक बार सेट करें, और हर सप्ताह की योजना इन्हीं पर बनती है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- अपने स्वयंसेवकों को [लोगों की निर्देशिका](../people/adding-people.md) में जोड़ें
- मंत्रालय और टीमें बनाने के लिए आपको **Edit Groups** अनुमति चाहिए (देखें [Roles & Permissions](../settings/roles-permissions.md)); पर्दे के पीछे मंत्रालय और टीमें groups ही हैं
- योजना प्रकार बनाने के लिए आपको या तो **Plans Edit** अनुमति चाहिए या मंत्रालय का लीडर होना

</div>

## Serving पेज {#the-serving-page}

[Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (B1 Admin के ऊपर-बाएँ कोने में खोज बार), **Serving** का विस्तार करें, और **Plans** पर क्लिक करें। पेज मंत्रालय के अनुसार व्यवस्थित है:

- आपके मंत्रालय शीर्ष पर टैब के रूप में दिखते हैं। उस मंत्रालय में काम करने के लिए टैब पर क्लिक करें; उसका नाम पेज का शीर्षक बन जाता है।
- यदि आप एडमिन हैं, तो **Mine** / **All** स्विच तय करता है कि आपको कौन से टैब दिखें। **Mine** वे मंत्रालय दिखाता है जिनके आप सदस्य हैं, साथ में ऐसे मंत्रालय भी जिनमें अभी कोई सदस्य नहीं है; **All** हर मंत्रालय दिखाता है। यदि आप ऐसा मंत्रालय चुनते हैं जिसके आप सदस्य नहीं हैं और वापस **Mine** पर जाते हैं, तो पेज बताता है *"Your ministries are hidden because you're not a member. Choose "All" above to see them."*
- जब आपके चर्च में छह से अधिक मंत्रालय हों, तो एक **Find a ministry** बॉक्स दिखता है ताकि आप नाम से टैब फ़िल्टर कर सकें।
- चुना गया मंत्रालय तीन कार्ड दिखाता है: **Plan Types** और **Serving Teams** साथ-साथ, और उनके नीचे **Content Providers**। **Content Providers** कार्ड केवल उन लोगों को दिखता है जिनके पास **Plans Edit** अनुमति है।

जो staff एडमिन नहीं हैं, उन्हें केवल अपने सदस्य मंत्रालय दिखते हैं। किसी मंत्रालय के लीडर Plans Edit अनुमति के बिना उसके लिए योजना प्रकार और योजनाएँ बना सकते हैं और serving team प्रबंधित कर सकते हैं। उसके अन्य सदस्य योजनाएँ देख सकते हैं, पर बदल नहीं सकते।

## मंत्रालय बनाना {#creating-a-ministry}

1. Serving पेज पर, ऊपर-दाईं ओर **Add Ministry** पर क्लिक करें। **New Ministry** फ़ॉर्म टैब के नीचे खुलता है।
2. एक **Name** दर्ज करें (उदाहरण के लिए, "Worship" या "Children's Ministry")।
3. **Add** पर क्लिक करें।

आप नए मंत्रालय के सदस्य के रूप में अपने-आप जुड़ जाते हैं, इसलिए वह तुरंत **Mine** के अंतर्गत दिखता है। **Add Ministry** बटन केवल उन लोगों को दिखता है जिनके पास **Edit Groups** अनुमति है।

### मंत्रालय और उसके leaders संपादित करना {#editing-a-ministry-and-its-leaders}

मंत्रालय के group पेज को खोलने के लिए Serving पेज के शीर्ष पर **Edit Ministry** पर क्लिक करें। मंत्रालय एक ऐसा group है जिस पर *ministry* टैग है, इसलिए आप उसे किसी भी दूसरे group की तरह प्रबंधित करते हैं:

- **Members** के अंतर्गत उसके staff और स्वयंसेवक जोड़ें या हटाएँ (देखें [Group Members](../groups/group-members.md))। मंत्रालय के सदस्य B1 Admin में उसकी योजनाएँ देख सकते हैं, और उसके लीडर उन्हें संपादित कर सकते हैं। लोग B1.church पर स्वयं किसी मंत्रालय में शामिल नहीं हो सकते, चाहे उसकी **Enrollment** सेटिंग कुछ भी कहे।
- किसी सदस्य के आगे तारे (**Make Leader**) पर क्लिक करके उसे leader चिह्नित करें। मंत्रालय के leaders वे लोग हैं जिन्हें B1 सूचित करता है जब कोई स्वयंसेवक असाइनमेंट स्वीकार या अस्वीकार करता है, जब निर्धारित पाठ अपेक्षा के अनुसार नहीं छँट पाता, और जब [leader gap alerts](./plans.md#leader-gap-alerts) भेजे जाते हैं। बिना डिफ़ॉल्ट assignee वाला [Serving Assignment Confirmation](./workflows.md#serving-assignment-confirmations) कॉल स्टेप भी मंत्रालय के leader पर लौटता है।
- मंत्रालय का नाम बदलने या उसे हटाने के लिए group के **Edit** बटन का उपयोग करें।

## Serving teams बनाना {#creating-serving-teams}

Serving teams वे स्वयंसेवक-पूल हैं जिनसे पद भरे जाते हैं। एक टीम एक ही मंत्रालय की होती है।

1. Serving पेज पर मंत्रालय का टैब चुनें।
2. **Serving Teams** कार्ड में **Create Serving Team** पर क्लिक करें (या जब मंत्रालय में कम से कम एक टीम हो, तो **New Serving Team**)। **New Team** फ़ॉर्म खुलता है।
3. एक **Name** दर्ज करें (उदाहरण के लिए, "Vocals", "Sound & Media", या "Greeters") और **Add** पर क्लिक करें।

कार्ड हर टीम को उसके **Members** की संख्या के साथ सूचीबद्ध करता है। उसे खोलने के लिए टीम के नाम पर क्लिक करें। टीम का पेज दो चीज़ें दिखाता है:

- **Members** -- लोगों को खोजें और जोड़ें, हटाएँ, या तारे (**Make Leader**) से leader चिह्नित करें। देखें [Group Members](../groups/group-members.md)।
- **Block-out dates** -- वे तारीखें जिन पर सदस्यों ने कहा है कि वे सेवा नहीं कर सकते, और स्टाफ़ के लिए **Add block-out** ताकि स्वयंसेवक की ओर से एक तारीख दर्ज की जा सके। देखें [Block-Out Dates](./plans.md#block-out-dates)।

जब आप किसी योजना में पद जोड़ते हैं, तो इनमें से एक टीम उसके **Volunteer Group** के रूप में चुनते हैं। **Assign Position** डायलॉग में केवल उसी टीम के सदस्य पेश किए जाते हैं और **Auto Assign** उन्हीं का उपयोग करता है, इसलिए एक बड़ी "Worship" टीम के बजाय टीमें छोटी और विशिष्ट रखें (गायकों के लिए एक, साउंड के लिए एक, आदि)।

:::tip
किसी टीम का उपयोग उसके मंत्रालय के किसी भी योजना प्रकार के पद कर सकते हैं, इसलिए यदि आपके पास 9 AM और 11 AM दोनों योजना प्रकार हैं, तब भी आपको केवल एक "Sound & Media" टीम चाहिए।
:::

## योजना प्रकार बनाना {#creating-a-plan-type}

योजना प्रकार एक आवर्ती सेवा की योजनाओं को समूहित करता है। रिमाइंडर, leader alerts, टेम्पलेट, संबंधित groups, signage feed, और पाठ की छँटाई सब कुछ प्रति योजना प्रकार सेट होता है।

1. Serving पेज पर मंत्रालय का टैब चुनें।
2. **Plan Types** कार्ड में **Create Plan Type** पर क्लिक करें (या जब एक मौजूद हो, तो **Add Plan Type**)। **Add Plan Type** डायलॉग खुलता है।
3. **Plan Type Name** दर्ज करें -- सेवा का नाम, जैसे "Sunday Morning", "Wednesday Youth", या "Elementary"।
4. **Save** पर क्लिक करें।

योजना प्रकार अब कार्ड में दो लिंक के साथ दिखता है: **Overview** उसके लिए [Plans Overview](./plans-overview.md) ग्रिड खोलता है, और **Edit** डायलॉग फिर से खोलता है। उसका पेज खोलने के लिए योजना प्रकार के नाम पर क्लिक करें।

### योजना प्रकार का पेज {#the-plan-type-page}

योजना प्रकार का पेज उसकी योजनाएँ सूचीबद्ध करता है, और यहीं से हर सप्ताह का अधिकांश काम शुरू होता है। शीर्ष पर:

- **Plans** Serving पेज पर लौटाता है।
- **Overview** इस योजना प्रकार के लिए [Plans Overview](./plans-overview.md) खोलता है।
- **Associated Groups** उस हिस्से पर जाता है जहाँ आप चुनते हैं कि मेंबर ऐप में कौन से groups ये योजनाएँ देखें (देखें [Associating Groups with a Plan Type](./plans.md#associating-groups-with-a-plan-type))।
- **Digital Signage** लॉबी TVs के लिए feed डायलॉग खोलता है (देखें [Digital Signage](./digital-signage.md))।
- **New Plan** एक योजना शुरू करता है (देखें [Creating a Plan](./plans.md#creating-a-plan))।

योजना सूची के ऊपर **Schedule Lesson** लेसन मेनू खोलता है (**Schedule Lesson**, **Bulk Schedule**, **Apply Year Plan**; देखें [Scheduling Lessons](./scheduling-lessons.md)), और **Templates** मंत्रालय के [योजना टेम्पलेट](./plan-templates.md) खोलता है। तालिका के ऊपर की पिल्स से **Upcoming** और **Past** योजनाओं के बीच स्विच करें। हर पंक्ति योजना का **Name**, **Service date**, और यह कि उसमें **Service Order** है या नहीं दिखाती है, साथ में एक **Edit** लिंक जो योजना की सेटिंग्स खोलता है।

### योजना प्रकार संपादित या हटाना {#editing-or-deleting-a-plan-type}

1. **Plan Types** कार्ड में योजना प्रकार के आगे **Edit** पर क्लिक करें। **Edit Plan Type** डायलॉग खुलता है।
2. ज़रूरत हो तो **Plan Type Name** बदलें।
3. यदि इस योजना प्रकार के लिए [पाठ छँटाई](./scheduling-lessons.md#keeping-only-part-of-every-lesson) सहेजी गई है, तो नाम के नीचे एक पंक्ति दिखती है जैसे *"Lesson trim: 4 parts kept, saved from Oct 5 (Oct 1, 2026)"*, जिसके साथ एक **Clear** लिंक होता है जो उसे हटाता है।
4. इस प्रकार की योजनाओं के लिए [स्वयंसेवक रिमाइंडर](./plans.md#volunteer-reminders) और [leader gap alerts](./plans.md#leader-gap-alerts) सेट करने के लिए **Reminders** फैलाएँ, और उस अनुभाग के भीतर **Save Reminders** पर क्लिक करें।
5. अपने बदलाव रखने के लिए **Save** पर क्लिक करें, या पुष्टि के बाद योजना प्रकार हटाने के लिए **Delete** पर।

:::warning
योजना प्रकार हटाने से उसकी योजनाएँ एक-एक करके नहीं हटतीं, पर वे अब Serving में कहीं सूचीबद्ध नहीं होतीं, और उस योजना प्रकार की ओर इशारा करने वाला कोई भी signage feed या FreePlay schedule वर्तमान योजना खोजना बंद कर देता है। जिन योजनाओं की अभी भी ज़रूरत है, उन्हें पहले स्थानांतरित या हटाएँ।
:::

## Content providers जोड़ना {#linking-content-providers}

मंत्रालय के Serving पेज के नीचे **Content Providers** कार्ड पाठ्यक्रम और फ़ाइल स्रोतों को जोड़ता है -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive, और OneDrive -- ताकि पाठ और फ़ाइलें इस मंत्रालय की योजनाओं में शेड्यूल की जा सकें। किसी एक को जोड़ने के लिए **Link New Provider** पर क्लिक करें। जोड़ना प्रति मंत्रालय होता है, इसलिए एक Youth मंत्रालय और एक Kids मंत्रालय अपने-अपने खाते जोड़ते हैं। चरण-दर-चरण निर्देश और **Refresh** व **Unlink** बटन क्या करते हैं, इसके लिए [Scheduling Lessons](./scheduling-lessons.md#link-your-lessonschurch-account) देखें।

## कौन क्या कर सकता है {#who-can-do-what}

| कार्य | आवश्यकता |
|---|---|
| मंत्रालय जोड़ना, टीम जोड़ना, किसी एक का नाम बदलना या हटाना, सदस्य और leaders बदलना | **Edit Groups** अनुमति |
| योजना प्रकार जोड़ना, संपादित करना, या हटाना; योजनाएँ, पद, असाइनमेंट, समय, और सेवा क्रम बनाना और संपादित करना | **Plans Edit** अनुमति, या योजना के मंत्रालय का लीडर होना |
| टीम पेज पर किसी स्वयंसेवक के लिए block-out तारीखें दर्ज करना | **Plans Edit** अनुमति |
| Plans Overview के संपादन उपकरण उपयोग करना (ग्रिड से असाइन, Auto-schedule, Email या Text Volunteers) | **Plans Edit** अनुमति (इसके बिना मंत्रालय के लीडर और सदस्य ग्रिड केवल पढ़ते हैं) |
| content provider जोड़ना या हटाना | **Plans Edit** अनुमति |

## संबंधित लेख {#related-articles}

- [Service Plans](./plans.md) -- योजनाएँ बनाएँ और अपनी टीमों को पदों पर असाइन करें
- [Plans Overview](./plans-overview.md) -- कई सप्ताहों में एक योजना प्रकार की staffing देखें
- [Scheduling Lessons](./scheduling-lessons.md) -- providers जोड़ें और पाठ्यक्रम को योजना प्रकार में शेड्यूल करें
- [Group Members](../groups/group-members.md) -- मंत्रालयों और टीमों में लोग जोड़ें
- [Roles & Permissions](../settings/roles-permissions.md) -- Edit Groups और Plans Edit दें
