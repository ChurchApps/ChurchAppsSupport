---
title: "FreePlay का समस्या निवारण"
description: "FreePlay TV ऐप की सामान्य समस्याएँ ठीक करें: Offline स्क्रीन, न चलने वाला वीडियो, समाप्त हुआ pairing या sign-in कोड, खाली फ़ोल्डर, या ऐसा TV जिसका शेड्यूल खो गया।"
---

# FreePlay का समस्या निवारण

<div class="article-intro">

ज़्यादातर FreePlay समस्याएँ इंटरनेट कनेक्शन, समाप्त हुए कोड, या ऐसी फ़ाइल पर आती हैं जो डाउनलोड नहीं हुई। यह पेज वे संदेश सूचीबद्ध करता है जो आप TV पर देख सकते हैं, हर एक का अर्थ क्या है, और उस पर क्या करना है।

</div>

## TV कहता है "Offline: Internet access is currently unavailable" {#the-tv-says-offline-internet-access-is-currently-unavailable}

यह स्क्रीन [Plan Mode](../plan-mode/index.md) में तब दिखती है जब FreePlay मौजूदा योजना लोड करने के लिए इंटरनेट तक नहीं पहुँच सकता, या जब लोड होने में कुछ सेकंड से अधिक लगते हैं।

- यदि योजना पहले डाउनलोड हो चुकी थी, तो स्क्रीन कहती है **You can still play what was downloaded in advance.** स्टोरेज से चलाने के लिए **Start** दबाएँ।
- यदि कुछ भी डाउनलोड नहीं हुआ है, तो वह कहती है **Nothing has been downloaded for offline play yet. Please check your connection and try again.** TV को Wi-Fi से फिर जोड़ें, फिर **Content Providers** स्क्रीन पर लौटने के लिए **Back** दबाएँ और **Today's Plan** फिर से खोलें।

:::tip
जब इमारत का कनेक्शन अच्छा हो, तब उस सप्ताह की सामग्री डाउनलोड करें। जो कुछ आप डाउनलोड करते हैं वह रविवार को बिना इंटरनेट के चलता है। देखें [Downloads and Storage](./downloads-and-storage.md)।
:::

## "Video failed to load" या "Image failed to load" {#video-failed-to-load-or-image-failed-to-load}

प्लेबैक के दौरान, जो फ़ाइल नहीं खुलती उसके लिए यह संदेश **Skipping to next item...** के साथ कुछ सेकंड दिखता है, फिर FreePlay अपने-आप आगे बढ़ जाता है। जो वीडियो 15 सेकंड के भीतर शुरू नहीं होता, उसके साथ भी यही होता है।

- **डाउनलोड की गई छवि जो विफल हो** को स्टोरेज से हटा दिया जाता है, ताकि अगला डाउनलोड ताज़ा प्रति लाए। उसके provider से पाठ फिर से डाउनलोड करें।
- **स्ट्रीम किया गया वीडियो जो विफल हो** आमतौर पर धीमे कनेक्शन का संकेत है। उसे स्ट्रीम करने के बजाय डाउनलोड करें।
- **कैलेंडर से जुड़े TV पर**, FreePlay खराब फ़ाइल को घुमावदार सूची से हटा देता है और उसे अपने-आप फिर डाउनलोड करता है।

## "Playback failed - Press back to return" {#playback-failed---press-back-to-return}

प्लेयर को ऐसी त्रुटि मिली जिससे वह उबर नहीं सका। प्लेयर से बाहर निकलने के लिए **Back** दबाएँ, फिर सामग्री फिर से खोलें। यदि वही आइटम हर बार विफल हो, तो **Settings > Downloads** से डाउनलोड हटाएँ और उसे फिर से डाउनलोड करें।

## "The plan could not be loaded" {#the-plan-could-not-be-loaded}

Plan Mode में, इसका अर्थ है कि TV पेयर्ड है पर दिखाने के लिए कोई योजना नहीं है। स्क्रीन जोड़ती है **Make sure a plan is scheduled for this plan type.** B1 Admin में उस योजना प्रकार के लिए कोई योजना बनाएँ या शेड्यूल करें, फिर **Try Again** दबाएँ।

## Pairing कोड या Sign-In कोड समाप्त हो गया {#a-pairing-code-or-sign-in-code-expired}

- **इस स्क्रीन को पेयर करें** कोड 15 मिनट चलते हैं। पुराना कोड खत्म होने पर FreePlay अपने-आप नया कोड दिखाता है, और आप किसी भी समय **Generate New Code** चुन सकते हैं। हमेशा वही कोड दर्ज करें जो TV अभी दिखा रहा है। देखें [स्क्रीन पेयर करना](../scheduled-mode/pairing-a-screen.md)।
- **Provider sign-in कोड** भी समाप्त होते हैं। **Connect to** स्क्रीन **Code expires in N minutes** दिखाती है। यदि वह खत्म हो जाए, तो आपको **Authentication code expired. Please try again.** दिखता है। **Generate New Code** या **Try Again** चुनें। देखें [Providers से जुड़ना](../content-providers/connecting-providers.md)।
- **Failed to generate pairing code** का अर्थ है कि TV इंटरनेट तक नहीं पहुँच सका। कनेक्शन जाँचें और **Try Again** चुनें।

## "Your ... connection has expired" {#connection-expired}

जब TV कोई provider खोलता है और provider अपना sign-in नवीनीकृत करने से इनकार करता है, तो FreePlay **Your ... connection has expired** और **Pair this TV again to keep showing its content.** दिखाता है। उस provider की sign-in स्क्रीन पर सीधे जाने और उसे फिर से कनेक्ट करने के लिए **Pair Again** चुनें। देखें [Providers से जुड़ना](../content-providers/connecting-providers.md)।

## FreePlay Admin में "That code didn't match a TV" {#that-code-didnt-match-a-tv-in-freeplay-admin}

आपके टाइप किए चार अक्षर किसी ऐसे TV से मेल नहीं खाते जो पेयर होने की प्रतीक्षा कर रहा हो। स्क्रीन पर कोड जाँचें, और सुनिश्चित करें कि वह समाप्त नहीं हुआ। यदि TV पहले ही नए कोड पर चला गया है, तो वही कोड उपयोग करें।

## फ़ोल्डर में "No content available" {#no-content-available-in-a-folder}

फ़ोल्डर खाली है, या provider ने कुछ नहीं लौटाया। स्क्रीन **Try Different Folder** सुझाती है। एक स्तर ऊपर जाने और कोई दूसरा फ़ोल्डर चुनने के लिए **Back** दबाएँ। यदि साइन-इन माँगने वाला provider हर जगह खाली फ़ोल्डर दिखाए, तो उसे डिस्कनेक्ट करें और **Settings > Providers** से फिर साइन इन करें।

:::info
**GO! Curriculum** केवल वही आयु-समूह और वीडियो सूचीबद्ध करता है जो आपकी Go सदस्यता में शामिल हैं। बिना सदस्यता वाला लॉगिन खाली लाइब्रेरी देखता है। Small Group गाइड केवल टेक्स्ट हैं और TV पर छोड़ दिए जाते हैं।
:::

## Provider कार्ड पर "Coming Soon" लिखा है {#a-provider-card-says-coming-soon}

वह provider FreePlay के इस वर्शन में अभी उपलब्ध नहीं है। उसे चुनने पर केवल **Coming Soon** संदेश दिखता है।

## पेयर्ड TV पर "Nothing is scheduled right now" दिखता है {#a-paired-tv-shows-nothing-is-scheduled-right-now}

TV एक कैलेंडर से पेयर्ड है, पर इस क्षण के लिए कुछ शेड्यूल नहीं है और स्क्रीन ग्रुप में कोई डिफ़ॉल्ट लूप नहीं है। FreePlay Admin में शेड्यूल जोड़ें या डिफ़ॉल्ट लूप सेट करें। देखें [कैलेंडर शेड्यूल करना](../scheduled-mode/scheduling-the-calendar.md)। TV लगभग 10 मिनट में बदलाव उठा लेता है, या FreePlay रीस्टार्ट करने पर तुरंत।

## पेयर्ड TV "Downloading X of Y files" पर अटका है {#a-paired-tv-is-stuck-on-downloading-x-of-y-files}

TV को जिस सामग्री की ज़रूरत है, उसका डाउनलोड पूरा नहीं हुआ है। सुनिश्चित करें कि वह ऑनलाइन है और उसके पास खाली स्टोरेज है। यदि FreePlay Admin स्क्रीन के लिए **N files missing** दिखाता है, तो देखें [Downloads and Storage](./downloads-and-storage.md) कि कम स्टोरेज डाउनलोड को कैसे रोकता है।

## पेयर्ड TV फिर से pairing कोड दिखाने लगा {#a-paired-tv-went-back-to-showing-a-pairing-code}

किसी ने FreePlay Admin में स्क्रीन को अनपेयर कर दिया है, या उसका pairing हटा दिया गया है। **Screens** पेज से उसे फिर से पेयर करें। देखें [स्क्रीन पेयर करना](../scheduled-mode/pairing-a-screen.md)।

## FreePlay गलत स्क्रीन पर खुला {#freeplay-opened-to-the-wrong-screen}

- कैलेंडर से पेयर्ड TV हमेशा शेड्यूल किए गए प्लेयर पर खुलता है, और जब भी FreePlay फ़ोरग्राउंड में लौटता है तब उसी पर वापस आता है। इसके बजाय सामग्री ब्राउज़ करने के लिए, प्लेयर में **Select** दबाएँ और **Browse Content** चुनें। देखें [TV पर शेड्यूल्ड प्लेबैक](../scheduled-mode/scheduled-playback.md)।
- जो TV पेयर्ड नहीं है, वह पहले जुड़े provider की लाइब्रेरी पर खुलता है, या कुछ भी जुड़ा न होने पर **Content Providers** स्क्रीन पर।

## अपना FreePlay वर्शन खोजना {#finding-your-freeplay-version}

सहायता पूछ सकती है कि किसी TV पर FreePlay का कौन सा वर्शन चल रहा है। **Settings > Providers** खोलें। वर्शन **Content Providers** स्क्रीन के ऊपर-दाईं ओर दिखता है, जैसे **v1.5.1**। Plan Mode में, योजना डाउनलोड स्क्रीन पर भी यह दिखता है। कैलेंडर से पेयर्ड TV के लिए, FreePlay Admin उस स्क्रीन के **Device** अनुभाग में **App version** सूचीबद्ध करता है।

## संबंधित लेख {#related-articles}

- **[Getting Started](./index.md)** - इंस्टॉलेशन और रिमोट नियंत्रण
- **[Downloads and Storage](./downloads-and-storage.md)** - TV पर सहेजी गई सामग्री प्रबंधित करें
- **[Connecting to Providers](../content-providers/connecting-providers.md)** - किसी provider में फिर से साइन इन करें
