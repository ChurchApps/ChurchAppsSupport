---
title: "आज की योजना चलाना"
description: "FreePlay TV पर Today's Plan स्क्रीन का उपयोग करें: मौजूदा सेवा योजना डाउनलोड करें, Start Plan दबाएँ, जानें कि वह कैसे ताज़ा होती है, और जब हो जाए तो Plan Mode बंद करें।"
---

# आज की योजना चलाना

<div class="article-intro">

जब कोई TV B1 Admin के किसी प्लान प्रकार का अनुसरण करता है, तो साइडबार के सबसे ऊपर **Today's Plan** आइटम दिखता है। यह योजना डाउनलोड स्क्रीन खोलता है, जहाँ FreePlay मौजूदा योजना की मीडिया लाता है, और कक्षा शुरू होने पर कोई स्वयंसेवक **Start Plan** दबाता है। यह पेज उसी स्क्रीन, योजना अद्यतन कैसे रहती है, और किसी योजना का अनुसरण कैसे बंद करें, इसे समझाता है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- TV को B1 Admin में किसी प्लान प्रकार से पेयर करें। देखें [Pairing Your Device](./device-pairing.md)
- सुनिश्चित करें कि B1 Admin में उस प्लान प्रकार के लिए कोई योजना शेड्यूल हो

</div>

## Today's Plan स्क्रीन

साइडबार के सबसे ऊपर **Today's Plan** चुनें। FreePlay TV के प्लान प्रकार की मौजूदा योजना लोड करता है और दिखाता है:

- योजना का कवर चित्र, यदि उसका हो
- योजना का **शीर्षक** (या कोई न हो तो **Service Plan**) और उसकी **service date**
- **Downloading Item X of Y** जब योजना की फ़ाइलें TV पर सहेजी जा रही हों
- **Start Plan** बटन, जब हर फ़ाइल डाउनलोड हो जाए
- नीचे छोटे अक्षरों में FreePlay का संस्करण नंबर

यह स्क्रीन खुली रहने पर साइडबार छिपा रहता है, ताकि योजना पूरे TV पर दिखे। साइडबार खोलने के लिए **Back** दबाएँ।

:::tip
हर बार ऐप शुरू होने पर FreePlay पृष्ठभूमि में मौजूदा योजना भी डाउनलोड करता है, इसलिए आप **Today's Plan** खोलने तक फ़ाइलें आम तौर पर तैयार होती हैं।
:::

## प्लेबैक शुरू करना

1. **Start Plan** दिखने तक प्रतीक्षा करें।
2. अपने रिमोट पर **Select** दबाएँ।
3. प्लेयर योजना के आइटम क्रम से खोलता है। [Playing Content](../content-providers/playing-content.md) में बताए अनुसार रिमोट उपयोग करें। किसी भी आइटम पर जाने के लिए **Up** दबाएँ, और योजना डाउनलोड स्क्रीन पर लौटने के लिए **Back**।

## योजना कैसे अद्यतन रहती है

- जब **Today's Plan** स्क्रीन खुली हो, FreePlay हर घंटे योजना फिर से जाँचता है और जो बदला हो उसे डाउनलोड करता है।
- हर सप्ताह, जब B1 Admin में उस प्लान प्रकार के लिए नई मौजूदा योजना होती है, तो TV उसे अपने आप ले लेता है। TV को फिर से पेयर करने की ज़रूरत किसी को नहीं पड़ती।
- डाउनलोड की गई योजनाएँ **Settings > Downloads** के अंतर्गत भी सूचीबद्ध होती हैं, ताकि आप किसी योजना को दोबारा चला सकें या हटा सकें। देखें [Downloads and Storage](../getting-started/downloads-and-storage.md)।

## यदि योजना लोड न हो

- **The plan could not be loaded** के साथ **Make sure a plan is scheduled for this plan type** का मतलब है कि B1 Admin में उस प्लान प्रकार की कोई मौजूदा योजना नहीं है। एक शेड्यूल करें, फिर **Try Again** चुनें।
- **Offline: Internet access is currently unavailable** का मतलब है कि TV इंटरनेट तक नहीं पहुँच सकता। यदि योजना पहले डाउनलोड हो चुकी थी, तो फिर भी उसे चलाने के लिए **Start** दबाएँ। देखें [Troubleshooting FreePlay](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable)।

## B1.Church को प्रदाता के रूप में जोड़ना {#connecting-b1church-as-a-provider}

B1.Church कंटेंट प्रदाता वही मौजूदा योजना बिना पेयरिंग-कोड प्रवाह के देता है:

1. **Settings > Providers** खोलें और **B1.Church** चुनें।
2. स्क्रीन पर **Connect to B1.Church** के चरण पालन करें (QR कोड स्कैन करें या दिखाया गया पता खोलें, और कोड दर्ज करें)। देखें [Connecting to Providers](../content-providers/connecting-providers.md#device-flow-authentication-qr-code)।
3. यदि B1 Admin में स्वीकृति इस TV को एक प्लान प्रकार भी सौंपती है, तो FreePlay **Connected!** दिखाता है और योजना डाउनलोड स्क्रीन खोलता है। उसके बाद से **Today's Plan** साइडबार में दिखता है।

एक बार B1.Church जुड़ जाए, तो उसकी **Provider Settings** स्क्रीन पर **Auto-Download Today's Lesson** स्विच होता है (*Use this provider as the source of today's lesson and pre-download files*)। इसे चालू करने पर B1.Church **Today's Plan** का स्रोत बन जाता है, और मौजूदा योजना तुरंत डाउनलोड होती है। यह स्विच केवल B1.Church के लिए दिखता है, क्योंकि TV पर यही एकमात्र प्रदाता है जो योजना दे सकता है।

## Plan Mode बंद करना

TV पर Plan Mode के लिए कोई अनपेयर बटन नहीं है; जब TV किसी योजना का अनुसरण करता है, तब **Settings** में **Pair to a calendar** पंक्ति **Not paired** ही दिखाती रहती है। किसी योजना का अनुसरण रोकने के लिए:

- **B1 Admin में**, स्क्रीन को **Profile > Devices** से हटाएँ। TV उस प्लान प्रकार की योजनाएँ पाना बंद कर देता है।
- **TV पर**, यदि B1.Church प्रदाता के रूप में जुड़ा है, तो **Settings > Providers > B1.Church** खोलें और **Auto-Download Today's Lesson** बंद करें। FreePlay मौजूदा योजना भूल जाता है और **Today's Plan** साइडबार से हट जाता है।
- **इसके बजाय TV को एक कैलेंडर से पेयर करें।** कैलेंडर से पेयर किया गया TV हमेशा शेड्यूल किए गए प्लेयर पर खुलता है। देखें [Pairing a Screen](../scheduled-mode/pairing-a-screen.md)।

## संबंधित लेख

- **[Pairing Your Device](./device-pairing.md)** - चार अक्षरों के कोड से TV को प्लान प्रकार से पेयर करें
- **[Playing Content](../content-providers/playing-content.md)** - प्लेबैक के दौरान रिमोट नियंत्रण
- **[Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md)** - बिना किसी के Start दबाए, तय समय पर मौजूदा योजना चलाएँ
