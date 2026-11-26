---
title: "बल्क इम्पोर्ट"
description: "YouTube चैनल या Vimeo चैनल से, या RSS feed से podcast एपिसोड, प्रवचन वीडियो B1 Admin में एक साथ आयात करें, फिर उन्हें प्लेलिस्ट में व्यवस्थित करें।"
---

# बल्क इम्पोर्ट

<div class="article-intro">

Bulk Import पेज आपको YouTube या Vimeo चैनल से वीडियो, या podcast RSS feed से एपिसोड आयात करके अपनी प्रवचन लाइब्रेरी जल्दी भरने देता है। हर प्रवचन को एक-एक करके जोड़ने के बजाय अपनी मौजूदा प्रवचन सामग्री लाने का यह सबसे तेज़ तरीका है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपकी भूमिका के **Content** अनुभाग में **Edit Services** अनुमति होनी चाहिए। यदि आपके पास पहुँच नहीं है, तो [Roles & Permissions](../settings/roles-permissions.md) देखें।
- कम से कम एक [प्लेलिस्ट](./playlists.md) बनाएँ जिसमें आप अपने प्रवचन आयात कर सकें; इसके बिना आयात नहीं चलेगा
- अपना YouTube Channel ID, Vimeo चैनल का नाम, या podcast feed का पता तैयार रखें

</div>

## स्रोत चुनना {#choosing-your-source}

1. B1 Admin में, [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (ऊपर-बाएँ कोने में खोज बार), **Sermons** का विस्तार करें, और **Sermons** पर क्लिक करें। **Add Sermon** पर क्लिक करें और मेनू से **Bulk Import** चुनें। पेज **/sermons/bulk** पर खुलता है।
2. **Choose Import Source** के अंतर्गत आपको तीन विकल्प दिखेंगे:
   - **YouTube** -- "Import videos from your YouTube channel or playlists"
   - **Vimeo** -- "Import videos from your Vimeo account or showcases"
   - **Podcast RSS Feed** -- podcast feed से एपिसोड को audio प्रवचन के रूप में आयात करें
3. उस प्लेटफ़ॉर्म का विकल्प चुनें जहाँ आपके प्रवचन होस्ट हैं (या उसके विवरण के नीचे **Import from YouTube**, **Import from Vimeo**, या **Import from Podcast Feed** पर क्लिक करें)। स्रोत चयन पर लौटने के लिए पेज के ऊपर **Back** पर क्लिक करें।

:::tip
यदि आपके वीडियो एक से अधिक प्लेटफ़ॉर्म पर हैं, तो आप किसी भी समय वापस जाकर स्रोत बदल सकते हैं।
:::

## इम्पोर्ट से पहले {#before-you-import}

वीडियो आयात करने से पहले, उन्हें व्यवस्थित करने के लिए आपको कम से कम एक प्लेलिस्ट चाहिए। यदि आपने अभी तक कोई प्लेलिस्ट नहीं बनाई है:

1. **Sermons** पेज पर वापस जाएँ और **Playlists** पैनल खोजें।
2. **Create First Playlist** पर क्लिक करें और शीर्षक, विवरण, प्रकाशन तिथि और थंबनेल भरें।
3. **Save** पर क्लिक करें, फिर **Add Sermon** पर क्लिक करके और **Bulk Import** चुनकर Bulk Import पर वापस जाएँ।

प्लेलिस्ट बनाने और प्रबंधित करने के विस्तृत निर्देशों के लिए [Playlists](./playlists.md) देखें।

## YouTube से आयात करना {#importing-from-youtube}

1. **YouTube** चुनें और अपना **YouTube Channel ID** दर्ज करें -- वह ID जो `UC` से शुरू होता है, जैसे `UCfiDl90gAfZMkgbeCqX1WiA`। यह आपके चैनल का नाम, हैंडल, या URL नहीं है। YouTube Studio में **Settings > Channel > Advanced settings** खोलें और **Channel ID** कॉपी करें।
2. **Fetch** पर क्लिक करें (काम होते समय यह **Fetching...** दिखाता है)। B1 चैनल के वीडियो सबसे नए पहले पढ़ता है, अधिकतम 250 सबसे हाल के तक। यदि वीडियो लोड नहीं हो सकते या चैनल में कोई वीडियो नहीं है, तो "Couldn't load videos. Check the channel ID and try again." या "No videos were found for this channel." दिखता है।
3. एक तालिका में हर वीडियो का **Import** चेकबॉक्स और **Title** दिखता है। जिस हर वीडियो को आयात करना चाहते हैं उसके आगे का बॉक्स चेक करें।
4. **Import Into Playlist** ड्रॉपडाउन से एक प्लेलिस्ट चुनें।
5. **Import** पर क्लिक करें। पूरा होने पर आप स्रोत चयन पर वापस आ जाते हैं, और प्रवचन आपकी लाइब्रेरी में दिखते हैं।

हर आयातित वीडियो एक प्रवचन बन जाता है, जिसका शीर्षक, विवरण, प्रकाशन तिथि और थंबनेल होता है, और जो अपनी वीडियो ID से YouTube से जुड़ा होता है। शीर्षकों और विवरणों में विशेष अक्षर, जैसे `&`, अपॉस्ट्रॉफ़ी और उद्धरण चिह्न, `&amp;` जैसे कोड के बजाय जैसे लिखे गए हैं वैसे ही आते हैं।

:::note
YouTube इम्पोर्ट हर वीडियो की लंबाई नहीं लाता, इसलिए इन प्रवचनों की **Total Sermon Duration** तब तक नहीं होती जब तक आप उन्हें खोलकर एक सेट न करें। उसे भरने के लिए प्रवचन के **Edit Sermon** फ़ॉर्म पर **Fetch** का उपयोग करें, या उसे टाइप करें।
:::

## Vimeo से आयात करना {#importing-from-vimeo}

1. **Vimeo** चुनें और अपना **Vimeo Channel ID** दर्ज करें। आयात एक Vimeo *चैनल* को पढ़ता है: उसके पते का आखिरी भाग दर्ज करें, इसलिए `vimeo.com/channels/staffpicks` के लिए `staffpicks` लिखें। जो वीडियो केवल आपके खाते में या showcase में हैं, चैनल में नहीं, वे नहीं मिलते; उन्हें पहले Vimeo पर किसी चैनल में जोड़ें।
2. **Fetch** पर क्लिक करें। B1 चैनल के हर पेज को सबसे नए पहले पढ़ता है। यदि चैनल लोड नहीं हो सकता या उसमें कोई वीडियो नहीं है, तो एक संदेश यह बताएगा।
3. **Import** के अंतर्गत जो वीडियो चाहिए उन्हें चेक करें, **Import Into Playlist** से एक प्लेलिस्ट चुनें, और **Import** पर क्लिक करें।

हर आयातित वीडियो एक प्रवचन बन जाता है, जिसका शीर्षक, विवरण, प्रकाशन तिथि, थंबनेल और अवधि होती है, और जो अपनी वीडियो ID से Vimeo से जुड़ा होता है।

## वीडियो आयात के बाद क्या अपेक्षित है {#what-to-expect-after-a-video-import}

यदि आप बिना प्लेलिस्ट चुने **Import** पर क्लिक करते हैं, तो "Please select a playlist" दिखता है; यदि कोई वीडियो चेक नहीं है, तो "Check at least one video to import." दिखता है। बिना आयात किए निकलने के लिए **Cancel** पर क्लिक करें।

YouTube और Vimeo इम्पोर्ट यह जाँच नहीं करते कि कोई वीडियो पहले से आपकी लाइब्रेरी में है या नहीं। एक ही इम्पोर्ट दोबारा चलाने पर चेक किए गए हर वीडियो की दूसरी प्रति बनती है, इसलिए दोबारा चलाने पर केवल नए वीडियो चेक करें, या बाद में अतिरिक्त प्रतियाँ [Delete Selected](./managing-sermons.md#deleting-several-sermons-at-once) से हटाएँ।

:::info
जब आप किसी दूसरे प्लेटफ़ॉर्म से माइग्रेट कर रहे हों, तब शुरुआत के लिए बल्क इम्पोर्ट आदर्श है। आगे से अलग-अलग प्रवचन जोड़ने के लिए इसके बजाय [Managing Sermons](./managing-sermons.md) पेज का उपयोग करें।
:::

## पॉडकास्ट एपिसोड आयात करना {#importing-podcast-episodes}

यदि आपके प्रवचन podcast के रूप में प्रकाशित होते हैं (Spotify for Podcasters / Anchor, Buzzsprout, Podbean, और इसी तरह), तो आप एपिसोड को audio प्रवचन के रूप में ला सकते हैं।

1. **Podcast RSS Feed** चुनें और अपना feed पता **Podcast Feed URL** में पेस्ट करें। इसे कहाँ ढूँढें:
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**। पता कुछ इस तरह दिखता है: `https://anchor.fm/s/…/podcast/rss`।
   - **Buzzsprout** -- आपके podcast के dashboard पर **RSS Feed** लिंक।
   - अधिकांश अन्य होस्ट RSS feed का पता podcast की settings या distribution पेज पर दिखाते हैं।
2. **Fetch** पर क्लिक करें। podcast का नाम और artwork उसके एपिसोड की तालिका के ऊपर दिखते हैं (**Import**, **Title**, **Publish Date**), अधिकतम 200 सबसे हाल के। यदि feed लोड नहीं हो सकता, RSS podcast feed नहीं है, या 5 MB से बड़ा है, तो "Couldn't load the feed. Check the address and try again." दिखता है; जिस feed के एपिसोड में कोई media फ़ाइल नहीं है, वहाँ "No episodes were found in this feed." दिखता है।
3. नए एपिसोड आपके लिए चेक किए जाते हैं। जिन एपिसोड की audio फ़ाइल आपकी प्रवचन लाइब्रेरी में किसी प्रवचन पर पहले से है, उन पर **Already imported** चिह्नित होता है और उन्हें चेक नहीं किया जा सकता, ताकि कुछ भी दो बार न जुड़े।
4. जो एपिसोड नहीं चाहिए उनका चेक हटाएँ, **Import Into Playlist** के अंतर्गत एक प्लेलिस्ट चुनें, और **Import** पर क्लिक करें। बिना प्लेलिस्ट के "Please select a playlist" दिखता है; कुछ भी चेक न होने पर "Check at least one episode to import."।

हर एपिसोड एक audio प्रवचन बन जाता है: उसका शीर्षक, विवरण, प्रकाशन तिथि, artwork (एपिसोड की अपनी छवि, या शो की), और लंबाई कॉपी होते हैं, और एपिसोड की media फ़ाइल प्रवचन का **Audio File URL** बन जाती है। प्रवचन का कोई video provider नहीं होता। सदस्य B1 ऐप में इन प्रवचनों पर **Listen** और **Download audio** देखते हैं, और वे आपके अपने [podcast feed](./podcast-feed.md) में भी शामिल होते हैं।

आयात एक बार की प्रतिलिपि है, feed से जुड़ा लाइव लिंक नहीं। जब आप नए एपिसोड प्रकाशित करें, तो उसी feed पते के साथ आयात फिर से चलाने के लिए लौटें; केवल नए एपिसोड चेक किए जाते हैं।

:::note
आयातक हर एपिसोड की संलग्न media फ़ाइल को प्रवचन की audio के रूप में लेता है और उसे बदलता नहीं। यदि आपके podcast के एपिसोड वीडियो फ़ाइलें हैं, तो वे संदेश YouTube, Vimeo, या [Managing Sermons](./managing-sermons.md) के जरिए जोड़ना बेहतर है, ताकि वे वीडियो प्लेयर में चलें।
:::

:::tip
क्या आप बिना फिर से आयात किए अपनी वेबसाइट या ऐप पर एक ऐसी सूची चाहते हैं जो हमेशा आपके podcast को दर्शाए? [वेबसाइट पेज एडिटर](../website/page-editor.md) में किसी पेज पर **Podcast** element जोड़ें, फिर उस पेज को अपने [mobile app](../settings/mobile-app.md) में **Page** tab के रूप में जोड़ें।
:::

## संबंधित लेख {#related-articles}

- [Managing Sermons](./managing-sermons.md) -- आयातित प्रवचन के विवरण संपादित करें
- [Playlists](./playlists.md) -- प्रवचन श्रृंखलाएँ बनाएँ और प्रबंधित करें
- [Podcast Feed](./podcast-feed.md) -- अपने प्रवचनों को podcast के रूप में प्रकाशित करें
- [Live Streaming](./live-streaming.md) -- अपनी सेवाओं के लिए लाइव स्ट्रीमिंग सेट करें
