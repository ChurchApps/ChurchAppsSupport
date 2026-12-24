---
title: "आज की योजना चलाना"
description: "FreePlay TV पर Today's Plan स्क्रीन का उपयोग करें: वर्तमान सेवा योजना डाउनलोड करें, Start Plan दबाएँ, जानें कि वह कैसे ताज़ा होती है, और काम खत्म होने पर Plan Mode बंद करें।"
---

# आज की योजना चलाना

<div class="article-intro">

जब कोई TV B1 Admin से एक plan type का अनुसरण करता है, तो साइडबार के शीर्ष पर **Today's Plan** आइटम दिखता है। यह प्लान डाउनलोड स्क्रीन खोलता है, जहाँ FreePlay वर्तमान प्लान का मीडिया लाता है, और कक्षा शुरू होने पर कोई स्वयंसेवक **Start Plan** दबाता है। यह पेज उस स्क्रीन, प्लान के अद्यतन रहने के तरीके, और किसी प्लान का अनुसरण बंद करने के तरीके को समझाता है।

</div>

## प्रशिक्षण वीडियो

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- TV को B1 Admin में एक plan type से पेयर करें। देखें [Pairing Your Device](./device-pairing.md)
- B1 Admin में सुनिश्चित करें कि उस plan type के लिए एक प्लान शेड्यूल है

</div>

## Today's Plan स्क्रीन

साइडबार के शीर्ष पर **Today's Plan** चुनें। FreePlay TV के plan type के लिए वर्तमान प्लान लोड करता है और दिखाता है:

- प्लान का कवर चित्र, यदि उसका हो
- प्लान का **title** (या यदि कोई न हो तो **Service Plan**) और उसकी **service date**
- **Downloading item X of Y** जब प्लान की फ़ाइलें TV पर सहेजी जा रही हों
- **Start Plan** बटन, एक बार हर फ़ाइल डाउनलोड हो जाने पर
- नीचे छोटे अक्षरों में FreePlay का संस्करण नंबर

यह स्क्रीन खुली होने पर साइडबार छिपा रहता है, ताकि प्लान पूरे TV में फैले। साइडबार खोलने के लिए **Back** दबाएँ।

:::tip
FreePlay हर बार ऐप शुरू होने पर बैकग्राउंड में वर्तमान प्लान भी डाउनलोड करता है, इसलिए आप **Today's Plan** खोलने से पहले फ़ाइलें आम तौर पर तैयार होती हैं।
:::

## प्लेबैक शुरू करना

1. **Start Plan** दिखने तक प्रतीक्षा करें।
2. अपने रिमोट पर **Select** दबाएँ।
3. प्लेयर प्लान के आइटम क्रम में खोलता है। [Playing Content](../content-providers/playing-content.md) में बताए अनुसार रिमोट का उपयोग करें। किसी भी आइटम पर जाने के लिए **Up** दबाएँ, और प्लान डाउनलोड स्क्रीन पर लौटने के लिए **Back** दबाएँ।

## योजना कैसे अद्यतन रहती है

- जब **Today's Plan** स्क्रीन खुली हो, FreePlay हर घंटे प्लान की जाँच करता है और जो कुछ बदला है उसे डाउनलोड करता है।
- हर सप्ताह, जब B1 Admin में उस plan type के लिए नया वर्तमान प्लान होता है, तो TV उसे अपने आप उठा लेता है। किसी को TV फिर से पेयर करने की ज़रूरत नहीं होती।
- डाउनलोड किए गए प्लान **Settings > Downloads** के अंतर्गत भी सूचीबद्ध होते हैं, ताकि आप किसी प्लान को फिर से चला सकें या हटा सकें। देखें [Downloads and Storage](../getting-started/downloads-and-storage.md)।

## यदि प्लान लोड न हो

- अगर TV पर पहले से सहेजी योजना है, तो वह उसी को नोट **Couldn't check for a newer plan. This is the one saved on this TV.** के साथ देता है।
- **The plan could not be loaded** के साथ **Make sure a plan is scheduled for this plan type** का अर्थ है कि B1 Admin में उस plan type के लिए कोई वर्तमान प्लान नहीं है। एक प्लान शेड्यूल करें, फिर **Try Again** चुनें।
- **You're offline** (**Internet access is currently unavailable**) का अर्थ है कि TV इंटरनेट तक नहीं पहुँच सकता। यदि प्लान पहले डाउनलोड हुआ था, तो उसे फिर भी चलाने के लिए **Play Downloaded Content** दबाएँ। देखें [Troubleshooting FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline)।

## B1.Church को प्रदाता के रूप में कनेक्ट करना {#connecting-b1church-as-a-provider}

B1.Church कंटेंट प्रदाता वही वर्तमान प्लान बिना पेयरिंग-कोड प्रवाह के देता है:

1. **Settings > Providers** खोलें और **B1.Church** चुनें।
2. स्क्रीन पर दिए **Connect to B1.Church** चरणों का पालन करें (दिखाया गया QR कोड स्कैन करें या पता खोलें, और कोड दर्ज करें)। देखें [Connecting to Providers](../content-providers/connecting-providers.md#device-flow-authentication-qr-code)।
3. यदि B1 Admin में स्वीकृति इस TV को एक plan type भी सौंपती है, तो FreePlay **Connected!** दिखाता है और प्लान डाउनलोड स्क्रीन खोलता है। उसके बाद साइडबार में **Today's Plan** दिखने लगता है।

एक बार B1.Church कनेक्ट हो जाए, तो उसकी **Provider Settings** स्क्रीन पर **Auto-Download Today's Lesson** स्विच होता है (*इस प्रदाता को आज के पाठ का स्रोत बनाएँ और फ़ाइलें पहले से डाउनलोड करें*)। इसे चालू करने से B1.Church **Today's Plan** का स्रोत बन जाता है और वर्तमान प्लान तुरंत डाउनलोड होता है। यह स्विच केवल B1.Church के लिए दिखता है, क्योंकि TV पर केवल यही प्रदाता प्लान दे सकता है।

## Plan Mode बंद करना

TV पर Plan Mode के लिए कोई अनपेयर बटन नहीं है; **Settings** में **Pair to a calendar** पंक्ति, जब TV प्लान का अनुसरण करता है, तब भी **Not paired** पढ़ती है। प्लान का अनुसरण बंद करने के लिए:

- **B1 Admin में**, **Profile > Devices** से स्क्रीन हटाएँ। TV उस plan type के लिए प्लान प्राप्त करना बंद कर देता है।
- **TV पर**, यदि B1.Church एक प्रदाता के रूप में कनेक्ट है, तो **Settings > Providers > B1.Church** खोलें और **Auto-Download Today's Lesson** बंद करें। FreePlay वर्तमान प्लान भूल जाता है और **Today's Plan** साइडबार से हट जाता है।
- **इसके बजाय TV को एक कैलेंडर से पेयर करें।** कैलेंडर से पेयर TV हमेशा शेड्यूल्ड प्लेयर पर खुलता है। देखें [Pairing a Screen](../scheduled-mode/pairing-a-screen.md)।

## संबंधित लेख

- **[Pairing Your Device](./device-pairing.md)** - चार-अक्षर के कोड से TV को plan type से पेयर करें
- **[Playing Content](../content-providers/playing-content.md)** - प्लेबैक के दौरान रिमोट कंट्रोल
- **[Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md)** - किसी तय समय पर वर्तमान प्लान चलाएँ, बिना किसी के Start दबाए
