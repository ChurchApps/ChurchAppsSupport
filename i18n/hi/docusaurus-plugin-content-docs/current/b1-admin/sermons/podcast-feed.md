---
title: "पॉडकास्ट फ़ीड"
description: "B1 Admin से अपने प्रवचनों को podcast के रूप में प्रकाशित करें: अपना feed URL खोजें, प्रवचनों में audio फ़ाइलें जोड़ें, जानें कि feed में क्या शामिल है, और उसे Apple Podcasts या Spotify पर जमा करें।"
---

# पॉडकास्ट फ़ीड

<div class="article-intro">

B1 Admin आपके चर्च के लिए अपने-आप एक podcast RSS feed बनाता है। जिस प्रवचन के साथ सीधी audio या वीडियो फ़ाइल जुड़ी हो, वह एक एपिसोड बन जाता है, ताकि सदस्य आपके प्रवचन Apple Podcasts, Spotify, या किसी भी दूसरे podcast ऐप में फ़ॉलो कर सकें। चालू करने के लिए कुछ नहीं है; आपको बस अपने प्रवचनों से audio जोड़ना है और feed का पता उन डायरेक्टरी को देना है जिनमें आप सूचीबद्ध होना चाहते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपकी भूमिका के **Content** अनुभाग में **Edit Services** अनुमति होनी चाहिए। यदि आपके पास पहुँच नहीं है, तो [Roles & Permissions](../settings/roles-permissions.md) देखें।
- कम से कम एक प्रवचन जिसमें **Audio File URL** हो (या सीधा `.mp3`, `.m4a`, या `.mp4` फ़ाइल लिंक)। जिस feed में एपिसोड नहीं हैं, उसे अधिकांश डायरेक्टरी अस्वीकार करती हैं।
- [Appearance](../website/appearance.md#logo-and-branding) में अपना **Light Background Logo** अपलोड करें; वह podcast की artwork के रूप में उपयोग होता है।

</div>

## अपना Feed URL खोजना {#finding-your-feed-url}

1. B1 Admin में, [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (ऊपर-बाएँ कोने में खोज बार), **Sermons** का विस्तार करें, और **Sermons** पर क्लिक करें।
2. दाएँ कॉलम में, **Playlists** पैनल के नीचे, **Podcast Feed** पैनल खोजें। उसमें आपका feed पता दिखता है, जो `/sermons/rss/` पर खत्म होता है और उसके बाद आपके चर्च की ID आती है, साथ में यह संकेत: "Submit this URL to Apple Podcasts / Spotify. Only sermons with an audio or video file are included."
3. पते के बगल में कॉपी आइकन पर क्लिक करें। "Podcast feed URL copied" पुष्टि करता है कि वह आपके क्लिपबोर्ड पर है।

feed सार्वजनिक है और उसके लिए लॉग इन नहीं चाहिए, इसलिए आप उसे किसी भी podcast ऐप में चिपकाकर उसे कहीं जमा करने से पहले देख सकते हैं।

## कौन से प्रवचन शामिल होते हैं

feed हर बार बनती है जब कोई podcast ऐप उसे माँगता है, इसलिए वह हमेशा अद्यतन रहता है। कोई प्रवचन एक एपिसोड बनता है जब:

- उसके पास **Audio File URL** है, या उसका वीडियो लिंक `.mp3`, `.m4a`, या `.mp4` पर खत्म होने वाली सीधी media फ़ाइल है। जो प्रवचन केवल YouTube, Vimeo, या Facebook प्लेयर एम्बेड करते हैं, वे छोड़ दिए जाते हैं, क्योंकि podcast ऐप को डाउनलोड करने योग्य फ़ाइल चाहिए।
- उसकी **Publish Date** आज या उससे पहले है, या उसकी कोई प्रकाशन तिथि नहीं है। भविष्य की तारीख वाला प्रवचन उस तारीख को feed में जुड़ता है।

हर एपिसोड में प्रवचन का **Title**, **Description**, **Publish Date**, **Total Sermon Duration** (एपिसोड की लंबाई के रूप में दिखाई जाती है), और **Thumbnail** (एपिसोड की artwork के रूप में) होते हैं। एपिसोड सबसे नए पहले सूचीबद्ध होते हैं।

:::info
स्थायी live URL एक फ़ाइल के बजाय एक live प्लेयर की ओर इंगित करते हैं, इसलिए वे feed से छोड़ दिए जाते हैं।
:::

## Feed का शीर्षक और Artwork

podcast का शीर्षक और लेखक आपके चर्च का नाम है, जैसा वह [Church Settings](../settings/church-settings.md) में सेट है। show की artwork **Website > Appearance** से आपका **Light Background Logo** है; podcast डायरेक्टरी कम से कम 1400x1400 पिक्सल की वर्गाकार artwork चाहती हैं, इसलिए चौड़ा लोगो कुछ डायरेक्टरी द्वारा अस्वीकार या काटा जा सकता है। feed अंग्रेज़ी में और **Religion & Spirituality > Christianity** श्रेणी में प्रकाशित होती है।

## प्रवचन में Audio जोड़ना

किसी प्रवचन पर चलने योग्य फ़ाइल लाने के तीन तरीके हैं:

- **लिंक चिपकाएँ।** प्रवचन को **Edit** के साथ खोलें और एक MP3 या M4A फ़ाइल का सीधा लिंक **Audio File URL (for podcast)** में चिपकाएँ, फिर **Save** पर क्लिक करें। लिंक स्वयं फ़ाइल की ओर इंगित होना चाहिए (आमतौर पर `.mp3` या `.m4a` पर खत्म होता है), किसी podcast पेज या feed पते की ओर नहीं। देखें [प्रवचन का विवरण](./managing-sermons.md#sermon-details)।
- **फ़ाइल अपलोड करें।** पहले से सहेजा गया प्रवचन खोलें, **Audio File URL** बॉक्स के नीचे **Upload Audio** पर क्लिक करें, एक MP3 या M4A फ़ाइल चुनें (अधिकतम 25 MB), और URL आपके लिए भर जाता है। **Save** पर क्लिक करें।
- **मौजूदा podcast आयात करें।** यदि आपके प्रवचन पहले से कहीं podcast के रूप में प्रकाशित हैं, तो **Add Sermon > Bulk Import > Podcast RSS Feed** चुनें ताकि एपिसोड एक ही बार में audio प्रवचनों के रूप में आ जाएँ। देखें [पॉडकास्ट एपिसोड आयात करना](./bulk-import.md#importing-podcast-episodes)।

एक प्रवचन के पास वीडियो (आपकी वेबसाइट और ऐप के लिए) और audio फ़ाइल (feed के लिए), दोनों हो सकते हैं; feed audio फ़ाइल का उपयोग करता है।

## अपना Feed जमा करना

हर डायरेक्टरी एक बार आपसे feed का पता माँगती है और फिर नए एपिसोड के लिए अपने समय-सारणी पर उसे जाँचती है।

1. **Apple Podcasts** -- Apple Podcasts Connect में साइन इन करें, RSS feed वाला नया show जोड़ें, और अपना feed URL चिपकाएँ। Apple सूचीबद्ध करने से पहले नए shows की समीक्षा करता है।
2. **Spotify** -- Spotify for Podcasters में, एक podcast जोड़ने का विकल्प चुनें जिसे आप पहले से होस्ट करते हैं और अपना feed URL चिपकाएँ; स्वामित्व की पुष्टि ईमेल से होती है।
3. **अन्य ऐप और डायरेक्टरी** (Amazon Music, Pocket Casts, Overcast, और इसी तरह) -- हर एक में "add a podcast by RSS" विकल्प है जो वही URL स्वीकार करता है।

सूचीबद्ध होने के बाद, नए प्रवचन हर ऐप में तब दिखते हैं जब वह अगली बार आपकी feed पढ़ता है, आमतौर पर प्रवचन की प्रकाशन तिथि के कुछ घंटों के भीतर।

:::tip
प्रकाशित करने से पहले हर प्रवचन पर **Total Sermon Duration** और लगभग वर्गाकार **Thumbnail** भरें। podcast ऐप अपनी एपिसोड सूचियों में अवधि दिखाते हैं और थंबनेल को एपिसोड की artwork के रूप में उपयोग करते हैं।
:::

## Podcast Feed, Podcast आयात, और Podcast Element

B1 में तीन podcast सुविधाएँ हैं जिन्हें आसानी से मिलाया जा सकता है:

- **Podcast Feed** (यह पेज) आपके प्रवचनों को podcast ऐप *तक* प्रकाशित करता है।
- [Bulk Import](./bulk-import.md#importing-podcast-episodes) में **Podcast RSS Feed** आयात उस podcast के एपिसोड कॉपी करता है जो आप पहले से चलाते हैं, audio प्रवचनों के रूप में आपकी प्रवचन लाइब्रेरी *में*।
- [वेबसाइट पेज एडिटर](../website/page-editor.md) में **Podcast** element किसी भी बाहरी feed के एपिसोड आपकी वेबसाइट के एक पेज पर दिखाता है, उन्हें आपकी लाइब्रेरी में जोड़े बिना।

## संबंधित लेख

- [प्रवचन प्रबंधित करना](./managing-sermons.md) -- प्रवचन जोड़ें और audio फ़ाइलें संलग्न करें
- [बल्क इम्पोर्ट](./bulk-import.md) -- किसी मौजूदा podcast के एपिसोड आयात करें
- [Appearance](../website/appearance.md) -- podcast artwork के रूप में उपयोग होने वाला लोगो अपलोड करें
- [प्रवचन (सदस्यों के लिए)](../../b1-church/content/sermons.md) -- सदस्य ऐप में audio प्रवचन कैसे सुनते हैं
