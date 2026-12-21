---
title: "प्रदाताओं से कनेक्ट करना"
description: "QR कोड, एक बार के कोड, या बिना किसी साइन-इन के, TV पर FreePlay को कंटेंट प्रदाता से कनेक्ट करें, फिर उसकी Provider Settings समायोजित करें या उसका कनेक्शन काटें।"
---

# प्रदाताओं से कनेक्ट करना

<div class="article-intro">

प्रदाता से कंटेंट ब्राउज़ करने से पहले, आपको उसे TV पर कनेक्ट करना होगा। सार्वजनिक प्रदाता एक ही दबाव में कनेक्ट हो जाते हैं। जो प्रदाता आपकी अपनी फ़ाइलें या सशुल्क पाठ्यक्रम रखते हैं, वे आपको अपने फ़ोन या कंप्यूटर से साइन इन करने को कहते हैं, ताकि आपको रिमोट से पासवर्ड कभी न टाइप करना पड़े।

</div>

## प्रशिक्षण वीडियो

<YouTube id="tvGF47kPBks" title="Connecting Content Providers on the TV" next="Browsing, Downloading, and Playing Content" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- FreePlay इंस्टॉल करें और लॉन्च करें -- देखें [Getting Started](../getting-started/index.md)
- नेविगेशन के लिए अपना TV रिमोट तैयार रखें
- जिन प्रदाताओं को साइन-इन चाहिए, उनके लिए अपना फ़ोन पास रखें और खाते का लॉगिन जानते हों

</div>

:::tip FreePlay को B1 Admin के साथ एक साथ सेट कर रहे हैं?
हमारी **<a href="/guides/freeplay-b1admin" target="_blank">चरण-दर-चरण गाइड</a>** B1 Admin को लिंक करने, एक पाठ शेड्यूल करने और FreePlay को कनेक्ट करने की प्रक्रिया एक ही जगह समझाती है। इसे अनुसरण करने के लिए नए टैब में खोलें।
:::

## उपलब्ध प्रदाता ब्राउज़ करना

1. स्क्रीन के नीचे साइडबार में **Settings** खोलें, फिर **Providers** चुनें ताकि **Providers** स्क्रीन खुले
2. प्रदाता कार्डों की एक ग्रिड दिखेगी, जिसमें हर प्रदाता का लोगो और नाम होता है
3. कनेक्ट किए गए प्रदाताओं के नाम के नीचे एक हरा **Connected** बैज दिखता है
4. जो प्रदाता अभी उपलब्ध नहीं हैं, उन पर **Coming Soon** लेबल दिखता है

आप किस तरह कनेक्ट करते हैं, यह प्रदाता पर निर्भर है:

| प्रदाता | कैसे कनेक्ट होता है |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | कोई साइन-इन नहीं। कार्ड चुनते ही कनेक्ट हो जाता है |
| **SignPresenter**, **B1.Church** | QR कोड स्कैन करें या कोई वेब पता खोलें, फिर TV पर दिखाया गया छोटा कोड दर्ज करें |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | QR कोड स्कैन करें और अपने फ़ोन पर अपने खाते में साइन इन करें। कोई कोड टाइप नहीं करना |

## बिना प्रमाणीकरण के कनेक्ट करना

Lessons.church, Bible Project और Jesus Film Project को लॉगिन की ज़रूरत नहीं है। कार्ड चुनें और FreePlay तुरंत कनेक्ट हो जाता है, प्रदाता को साइडबार की **Browse** सूची में जोड़ता है, और उसका कंटेंट ब्राउज़र खोल देता है।

## डिवाइस फ़्लो प्रमाणीकरण (QR कोड) {#device-flow-authentication-qr-code}

SignPresenter और B1.Church एक device flow का उपयोग करते हैं, जो उस तरह का है जैसे आप स्ट्रीमिंग ऐप्स में TV पर साइन इन करते हैं:

1. **Providers** स्क्रीन पर प्रदाता कार्ड चुनें
2. FreePlay एक **Connect to** स्क्रीन दिखाता है, जिसमें प्रदाता का नाम, एक QR कोड और एक वेब पता होता है, साथ में निर्देश **Scan the QR code with your phone, or visit** पता **and enter the code below**
3. अपने फ़ोन से QR कोड स्कैन करें, या किसी भी डिवाइस पर पता खोलें
4. TV पर **Enter this code:** के अंतर्गत दिखाया गया कोड दर्ज करें
5. अपने फ़ोन या कंप्यूटर पर साइन-इन पूरा करें
6. FreePlay आपकी स्वीकृति पहचानता है और **Connected!** दिखाता है, फिर **Loading your content...**
7. कंटेंट ब्राउज़र अपने आप खुल जाता है

:::info
एक धड़कता हुआ **Waiting for confirmation** संकेतक और पंक्ति **Check your phone to confirm** दिखाते हैं कि FreePlay आपकी स्वीकृति की जाँच कर रहा है। **Code expires in N minutes** बताता है कि आपके पास कितना समय है। यदि वह समाप्त हो जाए, तो आपको **Authentication code expired. Please try again.** दिखता है। एक नया कोड पाने के लिए **Generate New Code** चुनें, या वापस जाने के लिए **Cancel**।
:::

जब आप **B1.Church** कनेक्ट करते हैं, तो B1 Admin में स्वीकृति इस TV को एक प्लान प्रकार भी सौंप सकती है। उस स्थिति में FreePlay ब्राउज़र के बजाय प्लान डाउनलोड स्क्रीन खोलता है, और साइडबार में **Today's Plan** दिखने लगता है। देखें [Playing Today's Plan](../plan-mode/playing-todays-plan.md)।

## फ़ोन साइन-इन (केवल QR कोड) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive**, और **GO! Curriculum** बिना कोड टाइप किए QR-कोड साइन-इन का उपयोग करते हैं:

1. **Providers** स्क्रीन पर प्रदाता कार्ड चुनें
2. FreePlay एक **Connect to** स्क्रीन दिखाता है, जिसमें प्रदाता का नाम और एक QR कोड होता है: **Scan the QR code with your phone to authorize access. Your TV will connect automatically once you approve.**
3. अपने फ़ोन से QR कोड स्कैन करें और उस प्रदाता के साथ अपने खाते में साइन इन करें (आपका Dropbox खाता, Google Drive के लिए आपका Google खाता, OneDrive के लिए आपका Microsoft खाता, या GO! Curriculum के लिए आपका gocurriculum.com खाता)
4. पहुँच की स्वीकृति दें। TV **Connecting...** और फिर **Connected!** दिखाता है, और कंटेंट ब्राउज़र खोलता है

**Code expires in N minutes** बताता है कि साइन-इन पूरा करने के लिए आपके पास कितना समय है। यदि साइन-इन अस्वीकार हो जाए या समय समाप्त हो जाए, तो स्क्रीन बताती है कि क्या हुआ (उदाहरण के लिए **Authorization session expired. Please try again.**) और **Try Again** देती है। वापस **Providers** स्क्रीन पर जाने के लिए **Cancel** चुनें।

:::tip
GO! Curriculum केवल वही आयु-समूह और वीडियो दिखाता है जो आपकी Go सदस्यता में शामिल हैं। उस खाते से साइन इन करें जिसमें आपके चर्च की सदस्यता है।
:::

## Provider Settings {#provider-settings}

**Connected** बैज वाला प्रदाता कार्ड चुनने पर उसकी **Provider Settings** स्क्रीन खुलती है, जिसके शीर्ष पर प्रदाता का लोगो और नाम होता है। हर पंक्ति एक स्विच है, जिसे आप **Select** से बदलते हैं:

- **Browse Library** -- *मेनू में इस प्रदाता की कंटेंट लाइब्रेरी दिखाएँ।* इसे बंद करने से प्रदाता साइडबार की **Browse** सूची से छिप जाता है, बिना उसका कनेक्शन काटे। यह उस प्रदाता के लिए उपयोगी है जिसे आप केवल घोषणाओं के लिए उपयोग करते हैं। फिर से ब्राउज़ करने के लिए इसे वापस चालू करें
- **Auto-Download Today's Lesson** -- *इस प्रदाता को आज के पाठ का स्रोत बनाएँ और फ़ाइलें पहले से डाउनलोड करें।* यह केवल **B1.Church** के लिए दिखता है। देखें [Playing Today's Plan](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Use for Announcements** -- *Announcements मेनू से लूप करने के लिए इस प्रदाता का एक फ़ोल्डर चुनें।* एक फ़ोल्डर चुने जाने के बाद पंक्ति **Looping "folder name" — N slides downloaded** पढ़ती है। देखें [Announcements](./announcements.md)
- **Check for Announcement Updates** -- घोषणाओं का फ़ोल्डर चुने जाने के बाद दिखता है। *नए स्लाइड डाउनलोड करें और हटाए गए स्लाइड हटाएँ। हर बार ऐप शुरू होने पर भी चलता है।* चलते समय पंक्ति **Checking…** दिखाती है, फिर **Up to date — N slides** या **Could not update**
- **Update Provider Config** -- केवल एक [custom provider](#adding-a-custom-provider) के लिए। फ़ाइल का पता दिखाता है; उसे चुनने पर फ़ाइल का नवीनतम संस्करण डाउनलोड होता है। पंक्ति **Checking for config updates…** दिखाती है, फिर **Provider config updated** या **Could not refresh provider config. Check your connection and URL.**
- **Disconnect** -- कनेक्शन हटाएँ। नीचे देखें
- **Remove Custom Provider** -- केवल एक custom provider के लिए। उसे तुरंत इस TV से हटाता है और **Providers** स्क्रीन पर लौटाता है

**Providers** स्क्रीन पर वापस जाने के लिए **Back** दबाएँ।

## कस्टम प्रदाता जोड़ना {#adding-a-custom-provider}

कोई चर्च या मंत्रालय अपनी मीडिया लाइब्रेरी एक provider config फ़ाइल के रूप में प्रकाशित कर सकता है: एक `.json` फ़ाइल जो `https://` पते पर होस्ट की गई हो। [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) इसका प्रारूप समझाती है।

1. **Providers** स्क्रीन पर, सूची के अंत में **Add Provider** कार्ड (*From .json URL*) चुनें
2. **Provider Config JSON URL** में फ़ाइल का पता दर्ज करें और **Add Provider** चुनें
3. FreePlay फ़ाइल लोड करके उसकी जाँच करता है। यदि नहीं कर पाता, तो बताता है कि क्यों (उदाहरण के लिए *Could not load the provider config from that URL.*), ताकि आप पता ठीक करके फिर कोशिश कर सकें
4. बिना साइन-इन वाला प्रदाता तुरंत कनेक्ट होकर अपना कंटेंट खोल देता है। अन्यथा FreePlay प्रदाता की साइन-इन स्क्रीन पर जाता है, ठीक वैसे ही जैसे किसी अंतर्निहित प्रदाता के लिए

FreePlay फ़ाइल को TV पर सहेजता है, इसलिए प्रदाता ऑफ़लाइन भी काम करता रहता है। Custom प्रदाता अपने कार्ड पर **Custom** टैग दिखाते हैं। **Add Provider** स्क्रीन उन्हें **Added Custom Providers** के अंतर्गत भी सूचीबद्ध करती है, हर एक के साथ एक **Remove** बटन, जो इस TV से प्रदाता हटाने से पहले पुष्टि माँगता है।

:::tip
FreePlay में जोड़े गए custom प्रदाता केवल उसी TV के लिए हैं। इसे हर मंत्रालय की सेवा योजनाओं में B1 Admin में उपलब्ध कराने के लिए, B1 Admin की सेटिंग में वही फ़ाइल जोड़ें। देखें [Adding a Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider)।
:::

## प्रदाता का कनेक्शन काटना

किसी ऐसे प्रदाता से डिस्कनेक्ट करने के लिए जिससे आप पहले से जुड़े हैं:

1. **Providers** स्क्रीन पर जाएँ (**Settings** > **Providers**)
2. वह प्रदाता कार्ड चुनें जिस पर **Connected** बैज है
3. **Provider Settings** स्क्रीन पर **Disconnect** चुनें

FreePlay **Disconnect** के साथ प्रदाता का नाम पूछता है, और समझाता है कि आप फिर से कनेक्ट न करें तब तक TV उसका कंटेंट दिखाना बंद कर देता है, जिसमें उससे आने वाली घोषणाएँ भी शामिल हैं। पुष्टि करने के लिए **Disconnect** चुनें, या रखने के लिए **Cancel**। फिर FreePlay **Providers** स्क्रीन पर लौट आता है। प्रदाता साइडबार की **Browse** सूची से हट जाता है। यदि आप उसका कोई फ़ोल्डर घोषणाओं के लिए उपयोग कर रहे थे, तो वे स्लाइड भी हटा दिए जाते हैं, और यदि B1.Church **Today's Plan** का स्रोत था, तो वह भी बंद हो जाता है।

:::warning
कनेक्शन काटने से आपके डिवाइस से सहेजा गया साइन-इन हट जाता है। बाद में फिर से कनेक्ट करने के लिए आपको दोबारा साइन इन करना होगा। प्रदाता से डाउनलोड किया गया कंटेंट तब तक **Settings > Downloads** में रहता है जब तक आप उसे हटा न दें।
:::

:::info
TV पर आपके द्वारा कनेक्ट किए गए प्रदाता केवल उसी TV के लिए हैं। यदि आपकी स्क्रीन एक कैलेंडर का अनुसरण करती हैं, तो इसके बजाय FreePlay Admin में एक बार प्रदाता कनेक्ट करें, ताकि हर स्क्रीन उनसे चला सके। देखें [Connecting Providers and Building Playlists](../scheduled-mode/building-playlists.md#connecting-providers)।
:::

## संबंधित लेख

- **[Browsing and Downloading Content](./browsing-content.md)** - कनेक्ट करने के बाद फ़ोल्डर देखें और कंटेंट चलाएँ
- **[Announcements](./announcements.md)** - किसी कनेक्टेड प्रदाता से फ़ोल्डर की स्लाइड लूप करें
- **[Content Providers Overview](./index.md)** - सभी उपलब्ध प्रदाता देखें
