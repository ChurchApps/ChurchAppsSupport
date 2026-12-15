---
title: "स्क्रीन प्रबंधित करना"
description: "जांचें कि कौन-से FreePlay TV ऑनलाइन और रविवार के लिए तैयार हैं, फिर FreePlay Admin में स्क्रीन का नाम बदलें, उन्हें दूसरे कैलेंडर पर ले जाएं, या उन्हें सिंक करें।"
---

# स्क्रीन प्रबंधित करना

<div class="article-intro">

FreePlay Admin में **Screens** पेज आपके चर्च से पेयर किए गए हर TV को दिखाता है, साथ में यह कि वह अभी क्या चला रहा है और रविवार के लिए तैयार है या नहीं। हर शेड्यूल की गई स्क्रीन एक कैलेंडर का पालन करती है, और कई स्क्रीन एक ही कैलेंडर साझा कर सकती हैं। आप कैलेंडर जोड़ते और संपादित करते हैं [Calendars पेज](./scheduling-the-calendar.md) पर।

</div>

## प्रशिक्षण वीडियो

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- [admin.freeplay.church](https://admin.freeplay.church) पर FreePlay Admin में साइन इन करें
- [कम से कम एक स्क्रीन पेयर करें](./pairing-a-screen.md)

</div>

## Screens पेज

पेज के शीर्ष पर तीन संख्याएं आपको एक त्वरित स्वास्थ्य जांच देती हैं:

- **Online now** - वे स्क्रीन जो पिछले 15 मिनट में चेक इन कर चुकी हैं
- **Ready for Sunday** - कितनी शेड्यूल की गई स्क्रीन के पास इस आने वाले रविवार तक की हर चीज़ डाउनलोड है
- **Needs attention** - वे स्क्रीन जो ऑफ़लाइन हैं या जिनकी फ़ाइलें गायब हैं

पेज शीर्षक के नीचे का सबटाइटल इसे सारांशित करता है, जैसे **4 screens · 2 calendars · First Church**।

उसके नीचे, किसी स्क्रीन को लेबल, कैलेंडर, या वह क्या चला रही है इससे खोजने के लिए **Search screens** का उपयोग करें। फ़िल्टर चिप सूची को **All**, **Scheduled**, **Manual**, **Needs attention**, या किसी एक कैलेंडर तक सीमित करते हैं। दाईं ओर टॉगल से **Table** और **Grid** व्यू के बीच बदलें; FreePlay Admin आपकी पसंद इस ब्राउज़र में याद रखता है।

हर स्क्रीन दिखाती है:

- **Label** - वह नाम जो आपने उसे दिया है, उसके नीचे डिवाइस मॉडल और FreePlay संस्करण। बिना लेबल के पेयर की गई स्क्रीन पर **Unnamed screen** लिखा होता है
- **Calendar** - वह कैलेंडर जिसका शेड्यूल की गई स्क्रीन पालन करती है। Manual स्क्रीन पर **—** दिखता है
- **Mode** - **Scheduled** या **Manual**
- **Now playing** - अभी स्क्रीन पर क्या है। Manual स्क्रीन **Manual · controlled with TV remote** दिखाती हैं
- **Ready through** - वह तारीख जिस तक स्क्रीन ने डाउनलोड किया है। यदि फ़ाइलें डाउनलोड नहीं हुईं, तो इसके बजाय **N files missing** दिखता है। नई स्क्रीन **Waiting for first sync** दिखाती है, और manual स्क्रीन **—**
- **Last seen** - स्क्रीन ने आखिरी बार कब चेक इन किया, जैसे **3 min ago**। जो स्क्रीन 15 मिनट से चेक इन नहीं कर रही, वह **Offline · 3 hr ago** दिखाती है, और जो कभी कनेक्ट नहीं हुई वह **Never seen**

अपने ब्राउज़र में स्क्रीन का कैलेंडर फ़ुल स्क्रीन चलाने के लिए **Present** (केवल scheduled स्क्रीन) का उपयोग करें, या उसकी सेटिंग बदलने के लिए **Edit**। स्क्रीन के अपने पेज को खोलने के लिए लेबल पर क्लिक करें।

## स्क्रीन देखना

स्क्रीन का पेज खोलने के लिए उसके लेबल पर क्लिक करें। बाईं ओर:

- स्क्रीन का लेबल, डिवाइस मॉडल, और FreePlay संस्करण, उसके कैलेंडर (जैसे **Lobby calendar**, जो उस कैलेंडर को खोलता है) और उसके mode के pills के साथ
- एक स्थिति पंक्ति: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, या **N files missing · last seen ...**
- **Present in browser** (केवल scheduled स्क्रीन) - इस स्क्रीन का कैलेंडर आपके ब्राउज़र में फ़ुल स्क्रीन चलाएं, जैसा वह TV पर दिखेगा। देखें [Presenting from a Browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (केवल scheduled स्क्रीन) - TV को अगले 5-मिनट के चेक इन पर जुड़े हुए तीसरे-पक्ष providers (जैसे नई Dropbox या Google Drive फ़ाइलें) से ताज़ा सामग्री खींचने के लिए कहें
- **Edit** - लेबल, कैलेंडर, या mode बदलें
- **More** > **Unpair** - TV को डिस्कनेक्ट करें। वह पेयरिंग कोड दिखाने पर लौट जाता है
- **Paired** - वह तारीख जब TV पेयर हुआ था

पेज के बाकी हिस्से में ये अनुभाग हैं:

- **Now and next** (scheduled स्क्रीन) - अभी क्या चल रहा है और कब तक, उसके बाद अगले 7 दिनों की छह आने वाली आइटम तक। यदि कुछ भी शेड्यूल नहीं है, तो यह डिफ़ॉल्ट लूप और अगला शेड्यूल कब शुरू होगा, या **Nothing (screen is dark)** दिखाता है। उसके कैलेंडर पर जाने के लिए **Open Lobby calendar** (स्क्रीन के कैलेंडर के नाम पर) पर क्लिक करें
- **Manual mode** (manual स्क्रीन) - एक याद दिलाना कि कोई रिमोट से सामग्री चुनता है, और **Edit** स्क्रीन को **Scheduled** में बदलता है
- **Downloads** (scheduled स्क्रीन) - जब सब कुछ डाउनलोड हो तो **Ready through** एक तारीख, या गायब फ़ाइलों की तालिका। जो स्क्रीन अभी तक रिपोर्ट नहीं कर रही, वह **This screen hasn't reported its downloads yet** कहती है
- **Device** - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (TV कितनी बार चेक इन करता है और उसका वर्तमान manifest revision), **Storage** (उपयोग हुआ और खाली), **Last seen**, और **Mode**
- **Recent** - स्क्रीन द्वारा रिपोर्ट की गई हाल की गतिविधि, अधिकतम दस प्रविष्टियां

:::tip
यदि कोई स्क्रीन गायब फ़ाइलें दिखाती है, तो सुनिश्चित करें कि वह ऑनलाइन है और उसके पास खाली जगह है। TV अगली बार चेक इन करने पर गायब फ़ाइलें अपने आप डाउनलोड करता है।
:::

## स्क्रीन संपादित करना {#editing-a-screen}

1. स्क्रीन के आगे, या उसके पेज पर **Edit** पर क्लिक करें।
2. **Label**, **Calendar**, या **Mode** (**Scheduled** या **Manual**) बदलें।
3. **Save** पर क्लिक करें।

कोई दूसरा कैलेंडर चुनने पर स्क्रीन उसमें चली जाती है। **Manual** चुनने पर **Calendar** फ़ील्ड बंद हो जाता है, क्योंकि manual स्क्रीन किसी कैलेंडर का पालन नहीं करती। आप यहीं से **＋ New calendar…** और **New calendar name** के साथ एक कैलेंडर भी बना सकते हैं।

## संबंधित लेख

- **[Pairing a Screen](./pairing-a-screen.md)** - एक नया TV जोड़ें
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - कैलेंडर जोड़ें, हर एक क्या चलाए और उसका डिफ़ॉल्ट लूप सेट करें
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - TV पर स्वयं "Ready through" तारीख का क्या अर्थ है
