---
title: "ऑनलाइन giving सेटअप"
description: "Stripe, Kingdom Funding, या Paystack को B1 Admin से जोड़ें ताकि सदस्य आपकी B1.church साइट के माध्यम से ऑनलाइन दान दे सकें और दान आपके रिकॉर्ड में सिंक हों।"
---

# ऑनलाइन giving सेटअप

<div class="article-intro">

B1 Admin **Stripe**, **Kingdom Funding**, और **Paystack** (अफ़्रीका के चर्चों के लिए) के साथ एकीकृत होता है, ताकि आपके सदस्य आपकी B1.church साइट के माध्यम से ऑनलाइन दान दे सकें। कॉन्फ़िगर होने के बाद, ऑनलाइन दान स्वतः आपके दान रिकॉर्ड में हाथ से दर्ज किए गए दानों के साथ दिखाई देते हैं, जिससे सब कुछ एक ही सिस्टम में रहता है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- दाता अपने दान निर्दिष्ट कर सकें, इसके लिए अपने [donation funds](funds.md) सेट करें
- [stripe.com](https://stripe.com) पर Stripe खाता बनाएँ और उसे सक्रिय करें (test mode से बाहर निकालें)
- अपने B1 Admin लॉगिन क्रेडेंशियल तैयार रखें

</div>

## Stripe सेट करना

1. यदि आपका खाता नहीं है तो [stripe.com](https://stripe.com) पर खाता बनाएँ। सुनिश्चित करें कि आप **अपना खाता सक्रिय** करें और उसे test mode से बाहर निकालें।
2. Stripe में **Developers > API Keys** पर जाएँ।
3. अपनी **Publishable Key** कॉपी करें।
4. [B1 Admin](https://admin.b1.church/) में लॉग इन करें।
5. **Settings** पर जाएँ और **Giving** सेक्शन खोलें।
6. **Giving** सेक्शन पर **Edit** क्लिक करें।
7. **Provider** को **Stripe** पर सेट करें।
8. अपनी Publishable Key **Public Key** फ़ील्ड में पेस्ट करें।
9. Stripe पर वापस जाएँ और अपनी **Secret Key** दिखाएँ (इसे आप केवल एक बार देख सकते हैं, इसलिए उसका बैकअप सहेजें)।
10. Secret Key को **Secret Key** फ़ील्ड में पेस्ट करें और **Save** पर क्लिक करें।

:::warning
आपकी Stripe Secret Key केवल एक बार दिखाई जाती है। Stripe dashboard से दूर जाने से पहले उसे किसी सुरक्षित स्थान पर कॉपी करें। यदि यह खो जाए, तो आपको नई key बनानी होगी।
:::

## अपनी मुद्रा चुनना {#choosing-your-currency}

Stripe को अपने provider के रूप में चुनने के बाद, आपकी API keys के साथ एक **Currency** ड्रॉपडाउन दिखता है। ऐसी मुद्रा चुनें जो आपके Stripe खाते की settlement मुद्रा से मेल खाती हो, ताकि दान सही तरह से चार्ज हों।

यदि आपने अभी तक कोई मुद्रा सहेजी नहीं है, तो ड्रॉपडाउन US dollars के बजाय साइन-अप के समय आपके चर्च के देश की मुद्रा से शुरू होता है। सहेजने से पहले जाँच लें कि वह आपके Stripe खाते से मेल खाती है।

यदि आपका चर्च ऑनलाइन दान नहीं लेता, तो **Provider** को **None** पर रखें और फिर भी एक **Currency** चुनें -- तब सूची में हर मुद्रा होती है, साथ में नोट "The currency your church records gifts in." होता है। बैच में हाथ से दर्ज किए गए उपहार उसी मुद्रा में रिकॉर्ड होते हैं, और giving के कुल उसी मुद्रा में दिखाए जाते हैं।

समर्थित मुद्राओं में USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL, और PHP शामिल हैं। आप अपने [Stripe Dashboard](https://dashboard.stripe.com/settings/currencies) में अपने खाते की डिफ़ॉल्ट मुद्रा की पुष्टि या बदलाव कर सकते हैं।

:::info
यहाँ चुनी गई मुद्रा एकबारगी दानों, आवर्ती सदस्यताओं, शुल्क गणना और दान रिपोर्ट के लिए उपयोग होती है। यदि आप बाद में मुद्रा बदलते हैं, तो केवल नए दान और सदस्यताएँ नई मुद्रा का उपयोग करेंगी -- मौजूदा आवर्ती उपहार उसी मुद्रा में चलते रहेंगे जिसमें वे बनाए गए थे।
:::

:::warning
सुनिश्चित करें कि आपका Stripe खाता चुनी गई मुद्रा स्वीकार करने के लिए कॉन्फ़िगर है। यदि आपका Stripe खाता चुनी गई मुद्रा का समर्थन नहीं करता, तो checkout पर दान विफल होंगे।
:::

## Apple Pay और Google Pay

Stripe वाले चर्चों को सार्वजनिक giving पेज पर अपने आप Apple Pay और Google Pay बटन मिलते हैं। एकबारगी उपहारों के लिए, जब दाता कोई fund और राशि चुन लेता है, तब ये बटन कार्ड फ़ील्ड के ऊपर दिखते हैं, और केवल तभी जब दाता के ब्राउज़र या डिवाइस पर वॉलेट सेट हो। आवर्ती उपहार अब भी कार्ड या बैंक फ़ील्ड उपयोग करते हैं।

Google Pay के लिए कोई सेटअप नहीं चाहिए। Apple Pay के लिए आपके giving पेज का डोमेन Stripe में पंजीकृत होना ज़रूरी है; B1 इसे पहली बार पंजीकृत करता है जब आपके डोमेन पर giving पेज लोड होता है। यदि किसी iPhone पर Apple Pay बटन न दिखे, तो अपने Stripe Dashboard में **Settings > Payment method domains** जाँचें और पुष्टि करें कि आपका `yoursubdomain.b1.church` (या कस्टम) डोमेन सूचीबद्ध और सत्यापित है।

## अनाम उपहार

सार्वजनिक giving पेज पर दाता **Give anonymously** पर निशान लगा सकते हैं। एक अनाम उपहार बिना किसी दाता के जुड़े रिकॉर्ड होता है, फिर भी वह दाता द्वारा चुने गए fund में जाता है, और आपके बैच और रिपोर्ट में **Anonymous** के रूप में दिखता है। रसीद भेजने के लिए दाता का ईमेल अब भी ज़रूरी है, परंतु कोई व्यक्ति रिकॉर्ड नहीं बनता। अनाम उपहार केवल एकबारगी होते हैं और किसी giving statement पर नहीं आते।

## विफल आवर्ती उपहार {#failed-recurring-gifts}

जब Stripe या Kingdom Funding पर कोई आवर्ती उपहार विफल होता है (उदाहरण के लिए, समाप्त या अस्वीकृत कार्ड), तो विफल चार्ज **Donations > Failed Gifts** के अंतर्गत दाता, राशि, तारीख और गेटवे द्वारा दिए गए कारण के साथ दिखता है। जब दाता अपनी भुगतान विधि अपडेट कर ले, तब चार्ज फिर से प्रयास करने के लिए **Retry** पर क्लिक करें।

जब चार्ज विफल होता है, तो B1 दाता को भी ईमेल करता है, और यदि भुगतान अब भी नहीं हुआ तो तीन और सात दिन बाद फिर, उस लिंक के साथ जिससे वे B1.church पर अपनी भुगतान विधि अपडेट कर सकें। पेज, ईमेल, और Batches पेज पर **Failed events** पैनल के लिए [Failed Recurring Gifts](failed-gifts.md) देखें।

:::info
यदि आपके चर्च ने Stripe इस सुविधा से पहले सेट किया था, तो **Settings** > **Giving** खोलें, edit पर क्लिक करें, और एक बार **Save** करें। इससे Stripe webhook रिफ़्रेश होता है ताकि विफल चार्ज B1 को रिपोर्ट हों। Kingdom Funding पर जाँचें कि Kingdom Funding control panel का webhook केवल सफल नहीं, विफल लेनदेन भी भेजता है।
:::

## कार्ड विवाद में हार (Stripe)

यदि कोई दाता अपने बैंक के साथ कार्ड उपहार पर विवाद (dispute) करता है और Stripe रिपोर्ट करता है कि चर्च वह dispute **हार** गया, तो B1 उस उपहार को **Refunded** चिह्नित करता है, जैसे कि रिफ़ंड हुआ हो। फिर वह giving statements, कुल और रिपोर्ट से बाहर हो जाता है। जो disputes चर्च जीतता है, या जो किसी अन्य तरह से बंद होते हैं, उपहार वैसा ही रहता है जैसा था।

:::info
यदि आपके चर्च ने नवंबर 2026 से पहले Stripe सेट किया था, तो **Settings** > **Giving** खोलें, edit पर क्लिक करें, और एक बार **Save** करें। इससे Stripe webhook रिफ़्रेश होता है ताकि जब dispute बंद हो तो B1 को बताया जाए।
:::

## आवर्ती उपहार द्वारा उपयोग की गई भुगतान विधियाँ

कोई सहेजा हुआ कार्ड या बैंक खाता तब नहीं हटाया जा सकता जब दाता का कोई सक्रिय आवर्ती उपहार उस पर चार्ज हो रहा हो। प्रयास करने पर दिखता है: "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one." यह जाँच दाता की भुगतान विधियाँ प्रबंधित करने वाले स्टाफ़ और सदस्यों, दोनों पर लागू होती है। पहले आवर्ती उपहार को किसी दूसरी विधि पर ले जाने के लिए संपादित करें, या उसे रद्द करें, फिर पुरानी विधि हटाएँ।

यह जाँच Stripe, Kingdom Funding, और Paystack के लिए काम करती है। PayPal के लिए, B1 यह नहीं देख सकता कि कोई आवर्ती उपहार किस विधि का उपयोग करता है, इसलिए हटाना पहले की तरह आगे बढ़ता है।

## अपनी B1.church साइट पर दान पेज जोड़ना

1. [b1.church](https://b1.church/) पर जाएँ और लॉग इन करें।
2. **Settings** आइकन पर क्लिक करें।
3. **Add Tab** पर क्लिक करें।
4. प्रकार के रूप में **Donation** चुनें।
5. टैब का नाम दर्ज करें (जैसे "Give") और **Save** पर क्लिक करें।
6. वैकल्पिक रूप से, टैब आइकन बदलें -- giving से संबंधित आइकन के लिए आइकन खोज में "Giv" टाइप करें।

आपका दान पेज अब सक्रिय है। सदस्य उसे `yoursubdomain.b1.church/donate` पर देख सकते हैं।

## अपना giving लिंक साझा करना {#sharing-your-giving-link}

अपना giving URL खोजने के लिए, **B1 Admin** पर जाएँ और अपना subdomain देखने के लिए **Settings** आइकन पर क्लिक करें। आपका दान लिंक इस प्रारूप का होता है:

`https://yoursubdomain.b1.church/donate`

इस लिंक को अपनी वेबसाइट पर, ईमेल में, या अपने बुलेटिन में साझा करें ताकि सदस्य जान सकें कि ऑनलाइन कहाँ दें। B1 के बाहर होस्ट की गई वेबसाइट पर giving फ़ॉर्म स्वयं डालने के लिए, [Embedding B1 on Your Own Website](../website/embedding.md) देखें।

आप **Donations > Funds** के शीर्ष पर **Giving Page Link** पर क्लिक करके यह लिंक कॉपी कर सकते हैं, या इसे QR कोड (**Download PNG**) के रूप में डाउनलोड कर सकते हैं।

### पूर्व-निर्धारित fund और राशि वाले लिंक {#links-with-a-preset-fund-and-amount}

किसी विशेष fund पर सीधे दाताओं को भेजने के लिए, **Donations > Funds** पर जाएँ और fund पर **Giving Link** क्लिक करें। वैकल्पिक रूप से एक राशि दर्ज करें, फिर लिंक कॉपी करें। डायलॉग उसी लिंक का QR कोड भी दिखाता है; बुलेटिन, स्लाइड या पोस्टर के लिए उसे सहेजने हेतु **Download PNG** क्लिक करें। जब दाता लिंक खोलता है या कोड स्कैन करता है, तब giving पेज पर fund और राशि पहले से चुनी हुई होती है। लिंक इस रूप का होता है:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

वही पैरामीटर वेबसाइट बिल्डर के **Donate Link** एलिमेंट में भी काम करते हैं।

### आवर्ती उपहार से शुरू होने वाले लिंक {#links-that-start-on-a-recurring-gift}

**Giving Link** और **Giving Page Link** दोनों डायलॉग में **Start as a recurring gift** चेकबॉक्स होता है। उसे चेक करने पर लिंक (और उसका QR कोड) `recurring=1` जोड़ लेता है, उदाहरण के लिए:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

तब दान फ़ॉर्म एकबारगी के बजाय **Recurring** चुने हुए खुलता है। दाता अब भी दोनों विकल्प देखते हैं और दान से पहले एकबारगी उपहार पर स्विच कर सकते हैं। इसे "Give monthly" बटन या pledge card पर QR कोड के लिए उपयोग करें।

:::info
जो सदस्य पहले से साइन इन हैं, उन्हें `/donate` से उनके अपने **Giving** पेज पर भेजा जाता है। लिंक का fund, राशि और आवर्ती चुनाव साथ आते हैं, और दान फ़ॉर्म भरने के लिए तैयार खुलता है।
:::

यदि किसी fund में **Description** है ([Funds](funds.md#fund-descriptions-on-the-giving-form) पेज पर सेट), तो दाता उस fund के लिंक को खोलने पर उसके नीचे दिखता है।

## दान सूचनाएँ

Stripe हर बार दान मिलने पर एक ईमेल सूचना भेजता है। सूचना का ईमेल पता बदलने के लिए, Stripe dashboard पर जाएँ, ऊपर-दाईं ओर अपनी प्रोफ़ाइल पर क्लिक करें, **Profile** चुनें, और अपना ईमेल पता अपडेट करें।

## दाता ईमेल {#donor-emails}

B1 दाता को अपने स्वयं के ईमेल भेजता है, आपके चर्च के नाम से और ऊपर आपके **Light Background Logo** के साथ, इसलिए ऑनलाइन उपहारों के लिए आपको अलग रसीद प्रक्रिया की ज़रूरत नहीं है:

- **Thank You For Donating** -- जैसे ही एकबारगी उपहार सफल होता है या आवर्ती उपहार सेट होता है, दान पर दिए गए ईमेल पते पर भेजा जाता है। इसमें हर **Fund** और **Amount** सूचीबद्ध होता है; जब दाता ने प्रोसेसिंग शुल्क स्वयं दिया हो, तो इसमें एक **Transaction Fee** पंक्ति और **Total** जुड़ता है। आवर्ती उपहार के लिए इसमें **Interval** और शुरू होने की तारीख भी दिखती है, और B1.church पर दाता के Giving पेज का "Modify your subscription here!" लिंक होता है। अनाम दाताओं को भी यह मिलता है, क्योंकि वे फिर भी ईमेल दर्ज करते हैं।
- **Your Recurring Donation Needs Attention** और **Your Recurring Donation Was Canceled** -- जब आवर्ती चार्ज विफल होता है और यदि Stripe अंततः शेड्यूल रद्द कर देता है, तब भेजे जाते हैं। देखें [Failed Recurring Gifts](failed-gifts.md#what-the-donor-receives)।

बैच में हाथ से दर्ज किए गए उपहार कोई ईमेल नहीं भेजते; यदि दाता चाहे तो उनके लिए [receipt](recording-donations.md#printing-a-receipt-for-one-gift) प्रिंट करें। दाताओं को अपने शब्दों में धन्यवाद देने के लिए, ईमेल टेम्पलेट के साथ **Donation · Created** [workflow](../serving/workflows.md#triggers) उपयोग करें।

## प्रोसेसिंग शुल्क विकल्प

दाताओं को giving फ़ॉर्म पर हमेशा एक चेकबॉक्स दिखता है जो प्रोसेसिंग शुल्क वहन करने की पेशकश करता है, ताकि आपके चर्च को पूरी राशि मिले: "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation." शुल्क वहन करना *अनिवार्य* बनाने के लिए, **Settings > Giving** पर जाएँ, edit पर क्लिक करें, और अपनी keys के पास **Transaction Fee** स्विच चालू करें (उसका सहायक टेक्स्ट कहता है "Automatically forces users to cover the transaction fees")। तब फ़ॉर्म दिखाता है "Transaction fees of ... are applied." और शुल्क हमेशा कुल में जुड़ जाता है।

दरें जिनसे शुल्क निकाला जाता है, **Fees & statements** के अंतर्गत हैं: कार्ड के लिए **Flat Rate [ Credit Card ]** और **Transaction Fee [ Credit Card ]**, US dollars में Stripe bank (ACH) उपहारों के लिए **Flat Rate [ ACH ]** (एक प्रतिशत) और **Hard limit [ ACH ]**, और Kingdom Funding बैंक उपहारों के लिए **Flat Rate [ Kingdom Funding ACH ]** और **Transaction Fee [ Kingdom Funding ACH ]** (खाली छोड़ने पर बैंक उपहार कार्ड दरें उपयोग करते हैं)। ये आपके provider की मानक दरों से शुरू होती हैं; यदि आपकी तय दरें अलग हैं तो उन्हें बदलें, फिर **Save** पर क्लिक करें। हर फ़ील्ड का विवरण [Giving Settings Reference](giving-settings.md#processing-fee-rates) में है।

:::tip
सेटअप के बाद, ऑनलाइन giving की घोषणा करने से पहले एक छोटा परीक्षण दान करके पुष्टि करें कि सब कुछ काम कर रहा है।
:::

## Kingdom Funding सेट करना

Kingdom Funding एक ईसाई भुगतान प्रोसेसर है जो क्रेडिट/डेबिट कार्ड और ACH बैंक ट्रांसफ़र का समर्थन करता है। यदि आपका चर्च Kingdom Funding में नामांकित है, तो आप इसे अपने giving gateway के रूप में जोड़ सकते हैं।

:::info
Kingdom Funding एकीकरण अभी बीटा में है। इसे अपने चर्च के लिए सक्षम करने हेतु अपने B1 खाता प्रतिनिधि से संपर्क करें।
:::

1. [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply) पर साइन अप करें या लॉग इन करें।
2. Kingdom Funding dashboard से अपनी **Tokenization Key** और **Source Key** प्राप्त करें।
3. B1 Admin में **Settings** पर जाएँ, **Giving** सेक्शन खोलें और edit पर क्लिक करें।
4. **Provider** को **Kingdom Funding** पर सेट करें।
5. keys को **Tokenization Key** और **Source Key** फ़ील्ड में पेस्ट करें।
6. **Webhook Key** दर्ज करें (Kingdom Funding control panel का webhook signing secret), और provider के नीचे दिखाए गए webhook URL को अपनी Kingdom Funding सेटिंग्स में कॉपी करें ताकि Kingdom Funding पूरे हुए लेनदेन की सूचना B1 को दे सके। सफल और विफल, दोनों लेनदेन इवेंट चालू करें, ताकि अस्वीकृत आवर्ती उपहार [Failed Gifts](failed-gifts.md) के अंतर्गत दिखें।
7. **Save** पर क्लिक करें।

एक बार जुड़ने के बाद, सदस्य दान पेज पर card/bank टॉगल देखेंगे और क्रेडिट कार्ड या ACH ट्रांसफ़र से दे सकेंगे। बैंक उपहारों पर कार्ड उपहारों से अलग प्रोसेसिंग शुल्क लग सकता है; देखें [Kingdom Funding बैंक (ACH) शुल्क](giving-settings.md#kingdom-funding-ach-fees)। यदि कोई उपहार Kingdom Funding में दिखता है पर B1 में नहीं, तो उसे लाने के लिए [Import Missing Gifts](stripe-import.md) उपयोग करें।

## PayPal और Venmo बटन

नए सेटअप के लिए **Provider** सूची में PayPal अब नहीं दिया जाता। जो चर्च पहले से **PayPal** से जुड़े हैं, उन्हें giving पेज पर कार्ड फ़ील्ड के ऊपर **PayPal** और **Venmo** बटन मिलते हैं, एकबारगी उपहारों के लिए। जो दाता इनमें से किसी पर क्लिक करके भुगतान पूरा करते हैं, वे PayPal विंडो में भुगतान पूरा करते हैं, और उपहार किसी भी अन्य ऑनलाइन दान की तरह रिकॉर्ड होता है। Venmo केवल संयुक्त राज्य अमेरिका के उन दाताओं को दिखता है जिनके डिवाइस PayPal के अनुसार पात्र हैं। आवर्ती उपहार अब भी कार्ड फ़ील्ड उपयोग करते हैं।

## Paystack सेट करना (अफ़्रीका)

Stripe घाना, नाइजीरिया, केन्या, दक्षिण अफ़्रीका और कोट डी'आइवर के चर्चों के लिए खाते नहीं खोलता। [Paystack](https://paystack.com) खोलता है, और वह स्थानीय कार्ड, **mobile money** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), बैंक ट्रांसफ़र और USSD स्वीकार करता है -- दाता आपकी स्थानीय मुद्रा में भुगतान करते हैं (GHS, NGN, KES, ZAR, XOF)।

1. अपने चर्च के व्यावसायिक पंजीकरण प्रमाणपत्र और स्थानीय बैंक खाते के साथ [paystack.com](https://paystack.com) पर पंजीकरण करें, और Paystack की सक्रियता (go-live) समीक्षा पूरी करें।
2. Paystack Dashboard में **Settings → API Keys & Webhooks** खोलें और **Public Key** और **Secret Key** कॉपी करें (test keys नहीं, live keys उपयोग करें)।
3. B1 Admin में **Settings** पर जाएँ, **Giving** सेक्शन खोलें और edit पर क्लिक करें।
4. **Provider** को **Paystack** पर सेट करें, Public Key और Secret Key पेस्ट करें, और अपनी **Currency** चुनें।
5. provider के नीचे दिखाया गया **webhook URL** कॉपी करें, Paystack Dashboard (**Settings → API Keys & Webhooks**) पर वापस जाएँ और उसे **Webhook URL** फ़ील्ड में पेस्ट करें। इसी से आवर्ती उपहार और mobile money भुगतान रिकॉर्ड होते हैं।
6. Save करें।

दाता एक सुरक्षित Paystack विंडो में भुगतान पूरा करते हैं और वहीं कार्ड, mobile money या बैंक ट्रांसफ़र चुन सकते हैं। ध्यान दें:

- **आवर्ती उपहारों** के लिए कार्ड चाहिए; mobile money को स्वचालित रूप से दोबारा चार्ज नहीं किया जा सकता, इसलिए Paystack केवल एकबारगी mobile money उपहारों की अनुमति देता है।
- Paystack आवर्ती उपहार B1 से रद्द किए जा सकते हैं, पर रोके या संपादित नहीं किए जा सकते -- राशि बदलने के लिए रद्द करें और नया बनाएँ।
- **Processing Fee** के डिफ़ॉल्ट आपकी मुद्रा के लिए Paystack की स्थानीय-कार्ड दरों को दर्शाते हैं; यदि आपकी तय दरें अलग हैं तो उन्हें संपादित करें।

## अगले चरण

- **Settings > Giving** का कोई भी फ़ील्ड [Giving Settings Reference](giving-settings.md) में देखें
- यदि Stripe या Kingdom Funding के लेनदेन अपने आप सिंक नहीं हो रहे हैं, तो उन्हें B1 Admin में लाने के लिए [Import Missing Gifts](stripe-import.md) उपयोग करें
- पुष्टि करने के लिए कि ऑनलाइन दान सही दिख रहे हैं, अपनी [Donation Reports](donation-reports.md) देखें
- ऑनलाइन और ऑफ़लाइन, दोनों दानों वाले [Giving Statements](giving-statements.md) बनाएँ
