---
title: "साइट टेम्पलेट और AI पेज"
description: "B1 चर्च वेबसाइट जल्दी बनाएँ: किसी साइट टेम्पलेट से पेजों का एक सेट बनाएँ, या एक पेज का वर्णन करें और AI को उसके सेक्शनों का मसौदा बनाने दें ताकि आप उन्हें संपादित कर सकें।"
---

# साइट टेम्पलेट और AI पेज

<div class="article-intro">

हर पेज को खाली सेक्शन से शुरू करना ज़रूरी नहीं है। एक **साइट टेम्पलेट** एक ही कदम में पूरी शुरुआती साइट बनाता है -- तैयार सेक्शनों और मेल खाते नेविगेशन लिंकों वाले कई पेज। **AI** पेज प्रकार आपके चाहे गए पेज के एक छोटे विवरण से एक ही पेज का मसौदा बनाता है, B1 जो आपके चर्च के बारे में पहले से जानता है उसका उपयोग करके। दोनों से आपको सामान्य पेज मिलते हैं, जिन्हें आप बाद में [पेज एडिटर](./page-editor.md) में पूरा करते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपको **Edit Content** (content.edit) अनुमति चाहिए
- [Church Settings](../settings/church-settings.md) में अपने चर्च का नाम और पता भरें -- टेम्पलेट और AI उन्हें बनाए गए पेजों में उपयोग करते हैं
- यदि आपके चर्च की एक से अधिक वेबसाइटें हैं, तो पहले साइट स्विचर में सही साइट चुनें; पेज चुनी गई साइट पर बनते हैं

</div>

## साइट टेम्पलेट से शुरू करना {#site-templates}

1. [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (ऊपर-बाईं ओर का सर्च बार), **Website** का विस्तार करें, और **Pages** पर क्लिक करें।
2. **Start From a Template** पर क्लिक करें (**Add Page** के बगल में)। **Start From a Template** डायलॉग हर टेम्पलेट को उसके होम पेज के एक छोटे पूर्वावलोकन के साथ सूचीबद्ध करता है, टेम्पलेट के रंगों में, एक पंक्ति का विवरण, और कितने पेज वह बनाता है।
3. किसी टेम्पलेट पर क्लिक करके उसका विवरण दृश्य खोलें। यह हर उस पेज का पूर्वावलोकन दिखाता है जो वह बनाएगा। वही पथ (जैसे मौजूदा `/about`) पर पहले से जो पेज है, उसे **Already exists** चिह्नित किया जाता है और नोट *Pages you already have are left untouched.* दिखता है। पूर्वावलोकनों के नीचे *These links will be added to your navigation menu.* उन नेविगेशन लिंकों की सूची देता है जो आपकी साइट के लिए नए हैं।
4. **Create Site** पर क्लिक करें। काम होते समय डायलॉग **Creating Home...**, **Creating About Us...**, और इसी तरह दिखाता है; कोई दूसरा टेम्पलेट चुनने के लिए **Back** पर, या बिना कुछ बनाए निकलने के लिए **Cancel** पर क्लिक करें।
5. पूरा होने पर, पहला बनाया गया पेज अपनी पूर्वावलोकन स्क्रीन पर खुलता है। प्लेसहोल्डर टेक्स्ट और चित्र बदलना शुरू करने के लिए **Edit Content** पर क्लिक करें।

### हर टेम्पलेट क्या बनाता है

हर टेम्पलेट अपने पेज उन्हीं [सेक्शन टेम्पलेट](./page-editor.md#adding-a-section) की एक ही लाइब्रेरी से बनाता है (hero, welcome, service times, find us, meet the team, आदि), जो अलग तरह से व्यवस्थित और अलग रंग योजना में होते हैं। "link only" चिह्नित नेविगेशन लिंक B1 के अंतर्निहित पेजों की ओर इशारा करते हैं और कोई कस्टम पेज नहीं बनाते।

| टेम्पलेट | विवरण | बनाए गए पेज | नेविगेशन लिंक |
|---|---|---|---|
| **Classic** | पारंपरिक serif फ़ॉन्ट और गहरा नेवी पैलेट। | Home, About Us, Plan Your Visit | Home, About, Visit, Sermons (केवल लिंक), Give (केवल लिंक) |
| **Simple** | साफ़, बेमेल पेज जो तेज़ी से लोड होते हैं। | Home, About Us | Home, About, Give (केवल लिंक) |
| **Modern** | गोल कार्ड और चमकीला indigo पैलेट। | Home, About Us, Connect | Home, About, Connect, Sermons (केवल लिंक), Give (केवल लिंक) |
| **Visitor Focused** | पहली visit की योजना के इर्द-गिर्द बना। | Home, Plan Your Visit, About Us | Home, Visit, About, Sermons (केवल लिंक), Give (केवल लिंक) |
| **Community** | गर्म और हरा, groups सबसे आगे। | Home, Connect, About Us, Plan Your Visit | Home, Connect, About, Visit, Give (केवल लिंक) |
| **Media First** | गहरा और बोल्ड, sermons और streaming के इर्द-गिर्द बना। | Home, About Us | Home, About, Sermons, Live, Give (तीनों केवल लिंक) |
| **Heritage** | एक स्थापित चर्च के लिए गर्म तटस्थ रंग और पारंपरिक फ़ॉन्ट। | Home, About Us | Home, About, Sermons (केवल लिंक), Give (केवल लिंक) |

पेज `/`, `/about`, `/visit`, और `/connect` पर बनते हैं। केवल-लिंक वाली प्रविष्टियाँ `/sermons`, `/donate`, और `/stream` की ओर इशारा करती हैं, जो B1 आपकी [sermon library](../sermons/managing-sermons.md), [online giving](../donations/online-giving-setup.md), और [live stream](../sermons/live-streaming.md) से बनाता है।

:::info
टेम्पलेट अपने रंग और फ़ॉन्ट केवल उस साइट पर लागू करता है जिसका कभी कोई रंग पैलेट सहेजा न गया हो। एक बार आप [Appearance](./appearance.md) के अंतर्गत अपना पैलेट सहेज लेते हैं, तो टेम्पलेट लागू करने पर आपके रंग और फ़ॉन्ट वैसे ही रहते हैं। टेम्पलेट कभी आपके मौजूदा पेजों को नहीं बदलते, और जब आपके पास एक ही पथ या एक ही टेक्स्ट वाला नेविगेशन लिंक पहले से हो, तो वह लिंक छोड़ दिया जाता है।
:::

:::tip
टेम्पलेट एक शुरुआती बिंदु हैं, कोई बंधन नहीं। किसी को लागू करने के बाद आप सेक्शन जोड़, हटा और दोबारा क्रम में रख सकते हैं, [किसी सेक्शन का लेआउट बदल सकते हैं](./page-editor.md#switching-a-sections-layout), और हर रंग और फ़ॉन्ट बदल सकते हैं।
:::

## AI से पेज बनाना {#ai}

**AI** पेज प्रकार आपके टाइप किए विवरण से एक पेज का पहला मसौदा लिखता है -- उसके सेक्शन, शीर्षक, टेक्स्ट, और फ़ोटो।

1. **Pages** स्क्रीन पर **Add Page** पर क्लिक करें।
2. **Page Type** के अंतर्गत **AI** पर क्लिक करें।
3. **Page Title** दर्ज करें। पेज का पथ शीर्षक से बनता है, जैसे किसी भी दूसरे पेज के साथ।
4. विवरण बॉक्स में वह पेज वर्णित करें जो आप चाहते हैं। प्रॉम्प्ट कहता है: *Describe the page you want. Real details (dates, times, names, who it is for) make it better. Anything you leave out will be filled in with a reasonable guess for you to edit.* विवरण कम से कम 10 अक्षरों का होना चाहिए। डायलॉग तीन उदाहरण देता है:
   - *Create a welcoming homepage with our church name, mission statement, service times, and a donation button*
   - *Build a ministries page showing our youth group, worship team, and community outreach with photos*
   - *Make a contact page with a map to our location, phone number, email form, and social media links*
5. **Save** पर क्लिक करें। एक प्रगति पट्टी **Gathering church information...**, **Planning your page structure...**, **Generating 5 sections...** (योजना बनाए गए सेक्शनों की संख्या के साथ), **Creating page sections and elements...**, और **Opening your new page...** से होकर जाती है, जब पेज की योजना बनाई और लिखा जाता है।
6. नया पेज अपनी पूर्वावलोकन स्क्रीन पर खुलता है। हर सेक्शन की समीक्षा करने, AI के अनुमान सुधारने, और स्टॉक फ़ोटो को अपनी फ़ोटो से बदलने के लिए **Edit Content** पर क्लिक करें।

### AI क्या उपयोग करता है

आपके विवरण के साथ, जनरेटर को आपके चर्च का नाम और पता, आपकी साइट का रंग पैलेट, आपके सेवा समय और groups (जहाँ आपने सेट किए हैं), और यह कि फ़ोटो खोजी जानी चाहिए या नहीं, दिया जाता है। वह पहले पेज का लेआउट योजना बनाता है, फिर हर सेक्शन लिखता है, और जो वह नहीं जान सकता (किसी पास्टर का नाम, एक तारीख) उसे एक विश्वसनीय प्लेसहोल्डर से भरता है, जिसे आपको जाँचकर संपादित करना चाहिए।

यदि आपकी साइट पर कोई पेज अभी नहीं है जब आप एक बनाते हैं, तो AI साइट के लिए एक शुरुआती पैलेट और फ़ॉन्ट जोड़ी भी चुनता है और उन्हें [Appearance](./appearance.md) के अंतर्गत सहेजता है। जिस साइट पर पहले से पेज हैं, वह अपना मौजूदा रूप रखती है।

### यदि जनरेशन विफल हो

डायलॉग समस्या विवरण बॉक्स के ऊपर दिखाता है -- जैसे *Please provide a detailed description (at least 10 characters).*, *Failed to generate page outline*, या *All sections failed to generate. Please try again.*। जनरेशन विफल होने पर कुछ नहीं बनता; विवरण समायोजित करें और फिर **Save** पर क्लिक करें।

:::warning
प्रकाशित करने से पहले AI द्वारा लिखा पेज ध्यान से पढ़ें। वह पूरा लगने के लिए लिखा जाता है, इसलिए एक अनुमानित विवरण (समय, नाम, फ़ोन नंबर) सही लग सकता है जबकि वह गलत हो। सामग्री अंतिम होने के बाद [meta description](./managing-pages.md#page-settings) जोड़ने के लिए **Page Settings** उपयोग करें।
:::

## संबंधित लेख

- [Managing Pages](./managing-pages.md) -- पेज सेटिंग्स, नेविगेशन, और बाकी पेज प्रकार
- [Using the Page Editor](./page-editor.md) -- वे पेज पूरे करें जो टेम्पलेट या AI ने बनाए
- [Appearance](./appearance.md) -- वे रंग और फ़ॉन्ट बदलें जो टेम्पलेट ने सेट किए
- [Element Reference](./element-reference.md) -- बनाए गए सेक्शनों में मौजूद हर एलिमेंट की सेटिंग्स
