---
title: "अपने डिवाइस को पेयर करना"
description: "TV पर दिखाए गए चार-अक्षर के कोड से FreePlay TV को B1 Admin में एक plan प्रकार से पेयर करें, फिर Plan Mode प्लेबैक के लिए plan का मीडिया डाउनलोड करें।"
---

# अपने डिवाइस को पेयर करना

<div class="article-intro">

Plan Mode उपयोग करने के लिए, आप अपने TV को B1 Admin में एक plan प्रकार से पेयर करते हैं। FreePlay TV पर एक छोटा पेयरिंग कोड दिखाता है। आप वह कोड B1 Admin में दर्ज करते हैं और वह plan प्रकार चुनते हैं जिसका अनुसरण करना है, और TV हर सप्ताह उस plan की सामग्री अपने आप पा लेता है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- FreePlay इंस्टॉल करें और लॉन्च करें। देखें [Getting Started](../getting-started/index.md)
- पेयरिंग पूरी करने के लिए कंप्यूटर या फ़ोन पर **B1 Admin** तक पहुँच हो

</div>

## पेयरिंग कोड बनाना

1. TV पर, साइडबार के नीचे **Settings** खोलें।
2. **Pair to a calendar** चुनें।
3. FreePlay QR कोड के साथ, बड़े अक्षरों में एक चार-अक्षर का पेयरिंग कोड दिखाता है।
4. कोड के नीचे, एक धड़कता हुआ **Waiting for confirmation** संकेतक दिखाता है कि FreePlay आपके पेयरिंग पूरी करने की प्रतीक्षा कर रहा है।

वही कोड [Scheduled Mode](../scheduled-mode/index.md) के लिए FreePlay Admin में और Plan Mode के लिए B1 Admin में काम करता है। स्क्रीन पर QR कोड और **freeplay.church/pair** पता FreePlay Admin खोलते हैं। Plan Mode के लिए, उन्हें अनदेखा करें और नीचे बताए अनुसार B1 Admin में कोड दर्ज करें।

## B1 Admin में कोड दर्ज करना

1. B1 Admin में **Profile** > **Devices** पर जाएँ और **Add Screen** क्लिक करें।
2. TV से चार अक्षर **Pairing Code** में दर्ज करें।
3. **Show Plans For** के अंतर्गत, वह plan प्रकार चुनें जिसे यह screen फ़ॉलो करे, जैसे "Sunday Service"।
4. Save करें।

FreePlay हर कुछ सेकंड में जाँचता है कि पेयरिंग पूरी हुई या नहीं। एक बार B1 Admin उसकी पुष्टि कर दे, तो TV **Connected!** दिखाता है और plan डाउनलोड स्क्रीन पर चला जाता है।

## Plan की सामग्री डाउनलोड करना

पेयर करने के बाद, FreePlay उस plan प्रकार के लिए वर्तमान plan लोड करता है। यह दिखाता है:

- plan का नाम और सेवा की तारीख
- पाठ का नाम, यदि plan में पाठ सामग्री शामिल है
- एक प्रगति संकेतक जो **Downloading item X of Y** दिखाता है

जब सारी मीडिया फ़ाइलें डाउनलोड हो जाती हैं, तो **Start Plan** बटन दिखता है। प्लेबैक शुरू करने के लिए अपने रिमोट पर **Select** दबाएँ।

:::tip
जब तक यह स्क्रीन खुली है, plan हर घंटे अपने आप ताज़ा होता है, और हर बार FreePlay शुरू होने पर भी। यदि कोई दिन में plan अपडेट करता है, तो FreePlay बदलाव अपने आप उठा लेता है। इस स्क्रीन के बाकी हिस्से के लिए देखें [Playing Today's Plan](./playing-todays-plan.md)।
:::

यदि TV इंटरनेट तक नहीं पहुँच पाता, तो FreePlay **You're offline** और **Internet access is currently unavailable** दिखाता है। जब plan पहले डाउनलोड हो चुका था, तो **Play Downloaded Content** बटन आपको उसे फिर भी चलाने देता है।

## यदि पेयरिंग विफल हो

यदि FreePlay पेयरिंग कोड नहीं बना पाता (उदाहरण के लिए किसी नेटवर्क समस्या के कारण), तो आपको **Try Again** बटन के साथ एक त्रुटि संदेश दिखेगा। सुनिश्चित करें कि TV इंटरनेट से जुड़ा है, और फिर से प्रयास करें।

:::warning
पेयरिंग कोड 15 मिनट में समाप्त हो जाते हैं। पुराना कोड खत्म होने पर FreePlay अपने आप नया कोड दिखाता है, और आप किसी भी समय **Generate New Code** चुन सकते हैं। यदि आपने जो कोड दर्ज किया वह काम नहीं करता, तो TV पर अभी दिख रहा कोड उपयोग करें।
:::

## संबंधित लेख

- **[Plan Mode Overview](./index.md)** - Plan Mode Scheduled Mode से कैसे अलग है
- **[Playing Today's Plan](./playing-todays-plan.md)** - plan शुरू करें, उसे ताज़ा रखें, और Plan Mode बंद करें
- **[Pairing a Screen](../scheduled-mode/pairing-a-screen.md)** - इसके बजाय FreePlay Admin में उसी TV को किसी calendar से पेयर करें
- **[Playing Content](../content-providers/playing-content.md)** - plan प्लेबैक के लिए प्लेयर नियंत्रण
