---
title: "स्क्रीन को पेयर करना"
description: "FreePlay Admin में TV की चार-अक्षरों वाली कोड का उपयोग करके FreePlay TV को एक कैलेंडर से पेयर करें, ताकि वह निर्धारित सामग्री अपने-आप चलाए।"
---

# स्क्रीन को पेयर करना

<div class="article-intro">

TV को कैलेंडर पर रखने के लिए, उसे **FreePlay Admin** से पेयर करें। TV एक चार-अक्षरों वाला कोड दिखाता है। आप उस कोड को [admin.freeplay.church](https://admin.freeplay.church) पर दर्ज करते हैं और वह कैलेंडर चुनते हैं जिसका वह अनुसरण करे। आपको यह हर TV के लिए केवल एक बार करना होता है।

</div>

## प्रशिक्षण वीडियो

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- TV पर FreePlay इंस्टॉल करें और लॉन्च करें। देखें [Getting Started](../getting-started/index.md)
- अपने चर्च के लिए एक ChurchApps लॉगिन रखें, ताकि आप FreePlay Admin में साइन इन कर सकें
- वैकल्पिक रूप से, पहले [एक प्लेलिस्ट बनाएँ](./building-playlists.md) और उसे [शेड्यूल करें](./scheduling-the-calendar.md), ताकि TV के पास तुरंत चलाने के लिए कुछ हो

</div>

## TV पर कोड दिखाना

1. TV पर, साइडबार के नीचे **Settings** खोलें।
2. **Pair to a calendar** चुनें। जब TV अभी पेयर नहीं है, तो पंक्ति पर **Not paired** दिखता है।
3. **Pair this screen to a calendar** स्क्रीन एक QR कोड और एक चार-अक्षरों वाला पेयरिंग कोड दिखाती है, साथ में संदेश **Scan with your phone, or go to freeplay.church/pair and enter this code**।
4. कोड के नीचे, जब तक FreePlay आपके पेयरिंग पूरी करने की प्रतीक्षा कर रहा है, **Waiting for confirmation** धीरे-धीरे चमकता है।

कोड 15 मिनट तक चलता है, और उसके नीचे की उल्टी गिनती दिखाती है कि कितना समय बचा है। समय समाप्त होने पर, FreePlay अपने-आप एक नया कोड दिखाता है। आप ताज़ा कोड पाने के लिए **Generate New Code** चुन सकते हैं, या Settings पर वापस जाने के लिए **Cancel**।

## FreePlay Admin में पेयर करना

1. QR कोड को अपने फ़ोन से स्कैन करें, या किसी भी कंप्यूटर या फ़ोन पर **freeplay.church/pair** पर जाएँ। पूछे जाने पर साइन इन करें। FreePlay Admin कोड पहले से भरे हुए **Pair screen** फ़ॉर्म को खोलता है।
   - आप फ़ॉर्म स्वयं भी खोल सकते हैं। FreePlay Admin में **Screens** पर जाएँ और **Pair screen** पर क्लिक करें।
2. **Pairing code** जाँचें। यह TV पर दिखने वाले चार अक्षर हैं।
3. इस TV को दूसरों से अलग पहचानने के लिए एक **Label** दर्ज करें, उदाहरण के लिए "Lobby left"। यह वैकल्पिक है।
4. **Calendar** के अंतर्गत, वह कैलेंडर चुनें जिसका यह TV अनुसरण करे। कई स्क्रीन एक ही कैलेंडर साझा कर सकती हैं। नया कैलेंडर शुरू करने के लिए **＋ New calendar…** चुनें और **New calendar name** दर्ज करें। यदि आपने किसी कैलेंडर पर **Pair a screen** से फ़ॉर्म खोला था, तो वह कैलेंडर पहले से चुना होता है।
5. **Mode** के अंतर्गत **Scheduled** चुना रहने दें। TV अपना कैलेंडर अपने-आप चलाएगा।
6. **Pair** पर क्लिक करें।

TV **Connected!** और फिर **Loading your schedule...** दिखाता है। वह जो शेड्यूल है उसे डाउनलोड करता है और चलाना शुरू करता है। देखें [TV पर निर्धारित प्लेबैक](./scheduled-playback.md)।

:::info
यदि FreePlay Admin कहता है **That code didn't match a TV**, तो स्क्रीन पर दिख रहा कोड जाँचें। यदि वह समाप्त हो गया है, तो TV द्वारा अभी दिखाया जा रहा नया कोड उपयोग करें।
:::

### निर्धारित बनाम मैन्युअल

**Mode** सेटिंग के दो विकल्प हैं:

- **Scheduled** - अपना कैलेंडर अपने-आप चलाता है। किसी को Start दबाने की ज़रूरत नहीं होती।
- **Manual** - कोई TV रिमोट से सामग्री ब्राउज़ करके चलाता है, कैलेंडर का अनुसरण करने के बजाय। मैन्युअल स्क्रीन फिर भी आपकी **Screens** सूची में दिखती है (जिसका **Calendar** फ़ील्ड बंद होता है), और TV पर वह निर्धारित प्लेयर के बजाय आपकी जुड़ी हुई प्रदाता लाइब्रेरी (या **Providers** स्क्रीन) खोलती है। **Edit** के अंतर्गत निर्धारित स्क्रीन को **Manual** में बदलने से वह कैलेंडर से हट जाती है, लेकिन आपके चर्च से अनपेयर नहीं होती।

आप [Screens पेज](./managing-screens.md) पर **Edit** से बाद में भी स्क्रीन का मोड बदल सकते हैं।

## सेवा योजना के लिए पेयर करना

**Pair this screen to a calendar** स्क्रीन का कोड B1 Admin में भी काम करता है। यदि आप उसे वहाँ दर्ज करते हैं और **Show Plans For** के अंतर्गत एक योजना प्रकार चुनते हैं, तो TV [Plan Mode](../plan-mode/index.md) में उस योजना प्रकार का अनुसरण करता है, कैलेंडर के बजाय। देखें [Pairing Your Device](../plan-mode/device-pairing.md)।

## TV से बदलना या अनपेयर करना {#changing-or-unpairing-from-the-tv}

एक बार TV पेयर हो जाने पर, **Settings** में **Pair to a calendar** पंक्ति उस कैलेंडर का नाम दिखाती है जिसका वह अनुसरण करता है। **This screen follows** संवाद खोलने के लिए पंक्ति चुनें (उदाहरण के लिए **This screen follows Lobby**), जिसमें तीन विकल्प हैं:

- **Back to schedule** - संवाद बंद करें और निर्धारित प्लेयर पर वापस जाएँ। पेयरिंग में कुछ नहीं बदलता।
- **Unpair** - शेड्यूल का अनुसरण रोकें। FreePlay **Providers** स्क्रीन खोलता है।
- **Pair to a different calendar** - अनपेयर करें, फिर TV को दोबारा पेयर करने के लिए नया पेयरिंग कोड दिखाएँ।

:::warning
अनपेयर करने से उस कैलेंडर के लिए FreePlay द्वारा डाउनलोड की गई फ़ाइलें हट जाती हैं।
:::

## FreePlay Admin से अनपेयर करना

1. **Screens** पर जाएँ और स्क्रीन के लेबल पर क्लिक करें।
2. **More** पर क्लिक करें, फिर **Unpair**।
3. पुष्टि के लिए फिर से **Unpair** पर क्लिक करें।

TV फिर से एक पेयरिंग कोड दिखाने लगता है। जब भी आप चाहें, उसे फिर से पेयर करें।

## संबंधित लेख

- **[Managing Screens](./managing-screens.md)** - स्क्रीन का नाम बदलें, उसे दूसरे कैलेंडर में ले जाएँ, या उसके डाउनलोड देखें
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - तय करें कि कैलेंडर की स्क्रीन क्या चलाएँ
- **[Choosing a Pairing Mode](../getting-started/pairing-modes.md)** - Scheduled Mode की तुलना Plan Mode से करें, और स्वयं प्रदाता ब्राउज़ करें
