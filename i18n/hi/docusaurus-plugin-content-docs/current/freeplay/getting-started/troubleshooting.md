---
title: "FreePlay की समस्याओं का समाधान"
description: "FreePlay TV ऐप की आम समस्याएँ ठीक करें: Offline स्क्रीन, न चलने वाला वीडियो, समाप्त हो चुका पेयरिंग या साइन-इन कोड, खाली फ़ोल्डर, या ऐसा TV जिसका शेड्यूल खो गया हो।"
---

# FreePlay की समस्याओं का समाधान

<div class="article-intro">

FreePlay की ज़्यादातर समस्याएँ इंटरनेट कनेक्शन, समाप्त हो चुके कोड, या ऐसी फ़ाइल से जुड़ी होती हैं जो डाउनलोड नहीं हुई। यह पेज उन संदेशों की सूची देता है जो आप TV पर देख सकते हैं, हर एक का अर्थ, और उसके लिए क्या करना है।

</div>

## TV कहता है "You're offline" {#the-tv-says-youre-offline}

यह स्क्रीन [Plan Mode](../plan-mode/index.md) में तब दिखती है जब FreePlay वर्तमान प्लान लोड करने के लिए इंटरनेट तक नहीं पहुँच पाता, या लोड होने में कुछ सेकंड से अधिक समय लगता है।

- यदि प्लान पहले डाउनलोड हुआ था, तो स्क्रीन कहती है **You can still play what was downloaded in advance.** स्टोरेज से चलाने के लिए **Play Downloaded Content** दबाएँ।
- यदि कुछ डाउनलोड नहीं हुआ है, तो वह कहती है **Nothing has been downloaded for offline play yet. Please check your connection and try again.** TV को Wi-Fi से फिर जोड़ें, फिर ऐप पर लौटने के लिए **Back** दबाएँ और साइडबार से **Today's Plan** फिर से खोलें।

:::tip
जब भवन में अच्छा कनेक्शन हो, तब सप्ताह का कंटेंट डाउनलोड कर लें। जो कुछ भी आप डाउनलोड करते हैं, वह रविवार को बिना इंटरनेट के चलता है। देखें [Downloads and Storage](./downloads-and-storage.md)।
:::

## "Video failed to load" या "Image failed to load" {#video-failed-to-load-or-image-failed-to-load}

प्लेबैक के दौरान, जो फ़ाइल नहीं खुलती वह **Skipping to next item...** के साथ यह संदेश दिखाती है, कुछ सेकंड के लिए, फिर FreePlay अपने आप आगे बढ़ जाता है। जो वीडियो 15 सेकंड में शुरू नहीं होता, उसके साथ भी यही होता है।

- **डाउनलोड किया गया चित्र जो विफल होता है** स्टोरेज से हटा दिया जाता है, ताकि अगला डाउनलोड ताज़ा प्रति लाए। उस पाठ को उसके प्रदाता से फिर डाउनलोड करें।
- **स्ट्रीम किया गया वीडियो जो विफल होता है** आम तौर पर धीमे कनेक्शन का संकेत है। उसे स्ट्रीम करने के बजाय डाउनलोड करें।
- **एक TV पर जो कैलेंडर से जुड़ा है**, FreePlay खराब फ़ाइल को रोटेशन से हटा देता है और उसे अपने आप फिर डाउनलोड करता है।

## "Playback failed - Press back to return"

प्लेयर को एक ऐसी त्रुटि मिली जिससे वह उबर नहीं सका। प्लेयर से बाहर निकलने के लिए **Back** दबाएँ, फिर कंटेंट को फिर से खोलें। यदि वही आइटम हर बार विफल होता है, तो **Settings > Downloads** से डाउनलोड हटाएँ और उसे फिर से डाउनलोड करें।

## "The plan could not be loaded"

Plan Mode में, इसका अर्थ है कि TV पेयर है लेकिन दिखाने के लिए कोई प्लान नहीं है। स्क्रीन जोड़ती है **Make sure a plan is scheduled for this plan type.** B1 Admin में उस प्लान प्रकार के लिए एक प्लान बनाएँ या शेड्यूल करें, फिर **Try Again** दबाएँ।

## पेयरिंग कोड या साइन-इन कोड समाप्त हो गया

- **इस स्क्रीन को कैलेंडर से पेयर करने** के कोड 15 मिनट तक चलते हैं। पुराना कोड खत्म होने पर FreePlay अपने आप नया कोड दिखाता है, और आप किसी भी समय **Generate New Code** चुन सकते हैं। हमेशा वही कोड दर्ज करें जो TV अभी दिखा रहा है। देखें [Pairing a Screen](../scheduled-mode/pairing-a-screen.md)।
- **प्रदाता के साइन-इन कोड** भी समाप्त होते हैं। **Connect to** स्क्रीन **Code expires in N minutes** दिखाती है। यदि वह खत्म हो जाए, तो आपको **Authentication code expired. Please try again.** दिखता है। **Generate New Code** या **Try Again** चुनें। देखें [Connecting to Providers](../content-providers/connecting-providers.md)।
- **Failed to generate pairing code** का अर्थ है कि TV इंटरनेट तक नहीं पहुँच सका। कनेक्शन जाँचें और **Try Again** चुनें।

## "Your ... connection has expired" {#connection-expired}

जब TV किसी प्रदाता को खोलता है और प्रदाता अपना साइन-इन नवीनीकृत करने से इनकार करता है, तो FreePlay **Your (provider) connection has expired** और **Pair this TV again to keep showing its content.** दिखाता है। उस प्रदाता के साइन-इन स्क्रीन पर सीधे जाने और उसे फिर से कनेक्ट करने के लिए **Pair Again** चुनें। देखें [Connecting to Providers](../content-providers/connecting-providers.md)।

## FreePlay Admin में "That code didn't match a TV"

आपके द्वारा टाइप किए गए चार अक्षर किसी भी उस TV से मेल नहीं खाते जो पेयर होने का इंतज़ार कर रहा है। स्क्रीन पर दिया कोड जाँचें, और सुनिश्चित करें कि वह समाप्त नहीं हुआ है। यदि TV पहले ही एक नए कोड पर चला गया है, तो वही कोड उपयोग करें।

## फ़ोल्डर में "No content available"

फ़ोल्डर खाली है, या प्रदाता ने कुछ नहीं लौटाया। स्क्रीन कहती है **This folder is empty. Press Back to choose another.** एक स्तर ऊपर जाने और दूसरा फ़ोल्डर चुनने के लिए **Back** दबाएँ। यदि साइन-इन की ज़रूरत वाला प्रदाता हर जगह खाली फ़ोल्डर दिखाता है, तो उसे डिस्कनेक्ट करें और **Settings > Providers** से फिर साइन इन करें।

:::info
**GO! Curriculum** केवल वही आयु-समूह और वीडियो सूचीबद्ध करता है जो आपकी Go सदस्यता में हैं। बिना सदस्यता वाला लॉगिन खाली लाइब्रेरी देखता है। Small Group गाइड केवल टेक्स्ट वाले हैं और TV पर छोड़ दिए जाते हैं।
:::

## प्रदाता कार्ड पर "Coming Soon" लिखा है

वह प्रदाता FreePlay के इस संस्करण में अभी उपलब्ध नहीं है। उसे चुनने पर केवल एक **Coming Soon** संदेश दिखता है।

## पेयर किया हुआ TV "Nothing is scheduled right now" दिखाता है

TV किसी कैलेंडर से पेयर है, लेकिन इस क्षण के लिए कुछ भी शेड्यूल नहीं है और कैलेंडर में कोई डिफ़ॉल्ट लूप नहीं है। FreePlay Admin में एक इवेंट जोड़ें या डिफ़ॉल्ट लूप सेट करें। देखें [Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md)। TV बदलाव लगभग 5 मिनट के भीतर पकड़ लेता है, या FreePlay को फिर से शुरू करने पर तुरंत।

## पेयर किया हुआ TV "Downloading X of Y files" पर अटका है

TV को जो कंटेंट चाहिए, उसका डाउनलोड पूरा नहीं हुआ है। सुनिश्चित करें कि वह ऑनलाइन है और उसके पास खाली स्टोरेज है। यदि FreePlay Admin उस स्क्रीन के लिए **N files missing** दिखाता है, तो देखें [Downloads and Storage](./downloads-and-storage.md) कि कम स्टोरेज डाउनलोड को कैसे रोकता है।

## पेयर किया हुआ TV वापस पेयरिंग कोड दिखाने लगा

किसी ने FreePlay Admin में स्क्रीन को अनपेयर कर दिया है, या उसकी पेयरिंग हटा दी गई है। **Screens** पेज से उसे फिर से पेयर करें। देखें [Pairing a Screen](../scheduled-mode/pairing-a-screen.md)।

## FreePlay गलत स्क्रीन पर खुला

- एक TV जो कैलेंडर से पेयर है, हमेशा शेड्यूल्ड प्लेयर पर खुलता है, और जब भी FreePlay फ़ोरग्राउंड में वापस आता है, वह उसी पर लौटता है। कंटेंट ब्राउज़ करने के लिए, प्लेयर में **Select** दबाएँ और **Browse Content** चुनें। देखें [Scheduled Playback on the TV](../scheduled-mode/scheduled-playback.md)
- एक TV जो पेयर नहीं है, वह पहले कनेक्टेड प्रदाता की लाइब्रेरी पर खुलता है, या कुछ भी कनेक्ट न होने पर **Providers** स्क्रीन पर

## अपना FreePlay संस्करण ढूँढना {#finding-your-freeplay-version}

सहायता टीम पूछ सकती है कि किसी TV पर FreePlay का कौन सा संस्करण चल रहा है। **Settings > Providers** खोलें। संस्करण **Providers** स्क्रीन के ऊपर-दाईं ओर दिखता है, जैसे **v1.5.1**। Plan Mode में, प्लान डाउनलोड स्क्रीन भी इसे दिखाती है। किसी कैलेंडर से पेयर TV के लिए, FreePlay Admin स्क्रीन के **Device** खंड में **App version** सूचीबद्ध करता है।

## संबंधित लेख

- **[Getting Started](./index.md)** - इंस्टॉलेशन और रिमोट कंट्रोल
- **[Downloads and Storage](./downloads-and-storage.md)** - TV पर सहेजी गई चीज़ों का प्रबंधन
- **[Connecting to Providers](../content-providers/connecting-providers.md)** - किसी प्रदाता में फिर से साइन इन करें
