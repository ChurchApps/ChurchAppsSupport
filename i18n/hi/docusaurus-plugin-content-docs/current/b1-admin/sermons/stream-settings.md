---
title: "स्ट्रीम सेटिंग्स"
description: "B1 Admin में अपनी लाइव स्ट्रीम के साथ दिखने वाले Content Tabs चुनें: अंतर्निहित Chat और Prayer टैब, साथ ही External URL टैब, आइकन, क्रम, और हटाने के विकल्प के साथ।"
---

# स्ट्रीम सेटिंग्स

<div class="article-intro">

Stream Settings पेज आपके चर्च के लाइव स्ट्रीम पेज पर वीडियो के साथ दिखने वाले **Content Tabs** नियंत्रित करता है। इसका उपयोग अंतर्निहित **Chat** और **Prayer** टैब चालू करने, और **External URL** टैब जोड़ने के लिए करें, जो दर्शकों को बुलेटिन, प्रवचन नोट्स, giving पेज, या किसी अन्य लिंक पर भेजते हैं। टैब दर्शकों को उसी क्रम में दिखते हैं जो आप यहाँ सेट करते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपकी भूमिका के **Content** अनुभाग में **Edit Services** अनुमति होनी चाहिए। यदि आपके पास पहुँच नहीं है, तो [Roles & Permissions](../settings/roles-permissions.md) देखें।
- स्ट्रीम के साथ दिखाए जाने वाले किसी भी लिंक के वेब पते तैयार रखें।

</div>

## स्ट्रीम सेटिंग्स खोलना {#opening-stream-settings}

1. B1 Admin में, [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (ऊपर-बाएँ कोने में खोज बार), **Sermons** का विस्तार करें, और **Settings** पर क्लिक करें। आप सीधे **/sermons/settings** पर भी जा सकते हैं।
2. पेज का शीर्षक **Stream Settings** है ("Choose the tabs shown beside your live stream") और उसमें एक बॉक्स है, **Content Tabs**, जो आपके टैब उसी क्रम में सूचीबद्ध करता है जिसमें दर्शक उन्हें देखते हैं। हर पंक्ति टैब का आइकन और **Tab Text** दिखाती है; External URL टैब का नाम एक लिंक है जो उसका पता नए ब्राउज़र टैब में खोलता है, ताकि आप जाँच सकें।
3. किसी पंक्ति पर माउस रखें ताकि उसके **Move up**, **Move down**, और **Edit** बटन दिखें।

अगर अभी कोई टैब नहीं जोड़ा है, तो सूची खाली होती है और स्ट्रीम पेज केवल वीडियो और सेवा के समय दिखाता है।

## टैब के प्रकार {#tab-types}

हर टैब का एक **Link Type** होता है:

- **External URL** -- आपके दर्ज किए गए वेब पते को खोलता है। डायलॉग बताता है "External URL will open in a new tab", ताकि दर्शक लिंक देखते समय स्ट्रीम खुली रख सकें। नए टैब के लिए यह डिफ़ॉल्ट है।
- **Chat** -- अंतर्निहित लाइव चैट। चैट हर सेवा के आसपास खुलती और बंद होती है, उस सेवा की [Live Stream Times](./live-streaming.md#configuring-chat-and-video-settings) में **Enable Chat - Minutes Before** और **Enable Chat - Minutes After** सेटिंग्स के अनुसार। **Host Chat** अनुमति वाले होस्ट को एक निजी **Host Chat** टैब भी मिलता है; देखें [Adding Streaming Hosts](./live-streaming.md#adding-streaming-hosts)।
- **Prayer** -- अंतर्निहित प्रार्थना अनुरोध सुविधा।

Chat और Prayer टैब को URL की ज़रूरत नहीं होती; इनके लिए टाइप किया गया कोई भी पता सहेजते समय साफ़ हो जाता है।

## टैब जोड़ना {#adding-a-tab}

1. **Content Tabs** बॉक्स में **Add** पर क्लिक करें। **Create New Tab** डायलॉग खुलता है ("Configure streaming sidebar tab settings")।
2. **Tab Display** के अंतर्गत, **Tab Text** में वह लेबल टाइप करें जो दर्शक देखेंगे (उदाहरण के लिए, "Bulletin" या "Chat")। आइकन चुनने के लिए **Icon** बॉक्स पर क्लिक करें; नया टैब लिंक आइकन के साथ शुरू होता है।
3. **Link Configuration** के अंतर्गत **Link Type** चुनें: **External URL**, **Chat**, या **Prayer**।
4. **External URL** टैब के लिए, जो बॉक्स दिखता है उसमें पूरा पता (जैसे `https://example.com`) दर्ज करें।
5. **Save Tab** पर क्लिक करें। टैब सहेजे जाने तक बटन **Saving...** दिखाता है, फिर डायलॉग बंद होता है और नया टैब सूची के अंत में दिखता है।

यदि **Tab Text** खाली छोड़ते हैं, तो डायलॉग "Please enter valid text" दिखाता है; बिना पते वाला External URL टैब "Enter a valid URL" दिखाता है। बिना सहेजे निकलने के लिए **Cancel** (या कोने का बंद करने का बटन) पर क्लिक करें।

:::tip
हर टैब को एक छोटा, साफ़ लेबल दें। छोटी स्क्रीन पर स्ट्रीम साइडबार में सीमित जगह होती है, इसलिए एक या दो शब्द ("Notes", "Give", "Chat") सबसे अच्छे काम करते हैं।
:::

## टैब संपादित करना {#editing-a-tab}

1. टैब पर माउस रखें और **Edit** (पेंसिल) पर क्लिक करें। **Edit Tab** डायलॉग टैब की मौजूदा सेटिंग्स के साथ खुलता है।
2. ज़रूरत के अनुसार **Tab Text**, **Icon**, **Link Type**, या **External URL** बदलें।
3. **Save Tab** पर क्लिक करें।

## टैब का क्रम बदलना {#reordering-tabs}

दर्शकों को टैब सूचीबद्ध क्रम में दिखते हैं। किसी टैब पर माउस रखें और उसकी स्थिति बदलने के लिए **Move up** या **Move down** पर क्लिक करें। नया क्रम तुरंत सहेजा जाता है; अलग Save बटन नहीं है। पहले टैब पर **Move up** तीर नहीं होता, और आखिरी टैब पर **Move down** तीर नहीं होता।

## टैब हटाना {#deleting-a-tab}

1. टैब पर माउस रखें और **Edit** पर क्लिक करें।
2. डायलॉग के निचले-बाएँ कोने में **Delete** पर क्लिक करें। **Delete Tab** विंडो पूछती है "Are you sure you want to delete this tab? This action cannot be undone."
3. पुष्टि के लिए **Delete** पर क्लिक करें (काम होते समय बटन **Deleting...** दिखाता है), या टैब रखने के लिए **Cancel** पर।

:::info
Chat या Prayer टैब हटाने से वह केवल साइडबार से हटता है; इससे चैट इतिहास नहीं मिटता और किसी सेवा की चैट सेटिंग्स नहीं बदलती। आप टैब को कभी भी फिर से जोड़ सकते हैं।
:::

## परिणाम जाँचना {#checking-the-result}

**Live Stream Times** खोलें और **View Your Stream** पर क्लिक करें ताकि आपका सार्वजनिक स्ट्रीम पेज (`https://yourchurch.b1.church/stream`) नए ब्राउज़र टैब में खुले। आपके टैब प्लेयर के साथ उसी क्रम में दिखते हैं जिसे आपने सेट किया है। मेंबर ऐप की **Stream** स्क्रीन प्लेयर के नीचे वही टैब दिखाती है। दर्शक क्या देखते हैं, इसके लिए [Live Streaming (Members)](../../b1-church/content/live-streaming.md) देखें।

## संबंधित लेख {#related-articles}

- [Live Streaming](./live-streaming.md) -- सेवाएँ शेड्यूल करें और चैट व प्रारंभिक-आरंभ समय सेट करें
- [Managing Sermons](./managing-sermons.md) -- प्रवचन और स्थायी लाइव URL जोड़ें जो आपकी सेवाएँ चलाती हैं
- [Appearance](../website/appearance.md) -- रंग और लोगो जो आपका स्ट्रीम पेज उपयोग करता है
- [Roles & Permissions](../settings/roles-permissions.md) -- **Edit Services** और **Host Chat** दें
