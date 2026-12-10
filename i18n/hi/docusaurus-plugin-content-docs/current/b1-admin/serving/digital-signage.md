---
title: "डिजिटल साइनेज"
description: "B1 Admin में एक lobby या hallway TV पर digital signage feed URL के साथ पाठ सामग्री भेजें, जो हमेशा वर्तमान योजना दिखाता है, या FreePlay TV का उपयोग करें।"
---

# डिजिटल साइनेज

<div class="article-intro">

digital signage feed का उपयोग करके अपनी पाठ सामग्री एक lobby या hallway TV पर भेजें। हर योजना प्रकार को एक feed URL मिलता है जो हमेशा वर्तमान योजना की सामग्री चलाता है, इसलिए हर सप्ताह कुछ अपडेट करने की ज़रूरत नहीं होती। यदि आपके TV FreePlay चलाते हैं, तो इसके बजाय आप FreePlay Admin में उन पर योजना प्रकार शेड्यूल कर सकते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- एक [योजना प्रकार](./plans.md) सेट करें जिसके साथ [Lessons.church](../../b1-church/content/lessons.md) या अन्य पाठ सामग्री निर्धारित हो
- [SignPresenter](https://www.signpresenter.com) खाता और उसे दिखाने के लिए सेट एक डिवाइस रखें, या [FreePlay](../../freeplay/index.md) चलाने वाला एक TV

</div>

## Feed URL पाना

1. **Serving** पर जाएँ, वह मंत्रालय चुनें जिसमें आपका योजना प्रकार है, और उसे खोलने के लिए योजना प्रकार पर क्लिक करें।
2. योजना प्रकार के पेज के ऊपर **Digital Signage** (TV आइकन) पर क्लिक करें।
3. **Digital Signage Feed** संवाद में, **Feed Url** के बगल में कॉपी बटन पर क्लिक करें।

:::info
feed URL एक योजना नहीं, बल्कि योजना प्रकार से जुड़ा होता है। यह उस योजना का अनुसरण अपने-आप करता है जो उस योजना प्रकार के लिए वर्तमान के रूप में निर्धारित है, इसलिए आपको इसे केवल एक बार सेट करना होता है।
:::

## SignPresenter से जोड़ना

feed [SignPresenter](https://www.signpresenter.com) के साथ काम करने के लिए बनाया गया है, जो एक तृतीय-पक्ष digital signage ऐप है। कॉपी किया गया URL SignPresenter में एक बाहरी feed के रूप में चिपकाएँ, ताकि एक जुड़ी हुई स्क्रीन पर आपकी वर्तमान पाठ सामग्री दिखे।

SignPresenter के अंदर चरण-दर-चरण सेटअप के लिए, देखें [SignPresenter's Lessons.church guide](https://support.signpresenter.com/topics/lessons-dot-church.html)। संवाद भी इन निर्देशों से लिंक करता है।

## इसके बजाय FreePlay TV का उपयोग करना

यदि आपकी स्क्रीन [FreePlay](../../freeplay/index.md) चलाती हैं, तो आपको feed URL की ज़रूरत नहीं है। **Digital Signage Feed** संवाद **admin.freeplay.church/calendar** से लिंक करता है, जहाँ आप अपने FreePlay TV पर यह योजना प्रकार शेड्यूल कर सकते हैं:

1. संवाद में **admin.freeplay.church/calendar** लिंक पर क्लिक करें। FreePlay Admin वही लॉगिन इस्तेमाल करता है जो B1 Admin का है।
2. वह कैलेंडर चुनें जिसका आपके TV अनुसरण करते हैं, और **Add event** पर क्लिक करें।
3. **Play** के अंतर्गत, **Service plans** से अपना योजना प्रकार चुनें। वह **(current plan)** चिह्नित है।
4. दिन और समय सेट करें, फिर **Save** पर क्लिक करें।

TV हर सप्ताह उस योजना को चलाते हैं जो उस योजना प्रकार के लिए वर्तमान है, उन समयों पर जो आपने सेट किए हैं। यह GO! Curriculum पाठों के साथ भी काम करता है, जिनमें आपके द्वारा संशोधित की गई योजनाएँ भी शामिल हैं। FreePlay उस GO! Curriculum खाते से साइन इन करता है जो मंत्रालय के लिए **Content Providers** के अंतर्गत जुड़ा है (देखें [Scheduling Lessons](./scheduling-lessons.md)), या यदि मंत्रालय के पास कोई नहीं है तो चर्च का GO! Curriculum कनेक्शन। सभी विकल्पों के लिए [Scheduling the Calendar](../../freeplay/scheduled-mode/scheduling-the-calendar.md) देखें, और TV जोड़ने के लिए [Pairing a Screen](../../freeplay/scheduled-mode/pairing-a-screen.md) देखें।

:::note
feed URL में GO! Curriculum मीडिया शामिल नहीं होता, क्योंकि उस सामग्री के लिए आपके चर्च के GO! Curriculum लॉगिन की ज़रूरत होती है। lobby या classroom TV पर GO! Curriculum पाठ दिखाने के लिए FreePlay का उपयोग करें।
:::

## अगले चरण

- [Plans](./plans.md) पेज पर इस साइनेज डिस्प्ले को फ़ीड करने वाली योजनाएँ प्रबंधित करें
- [Lessons.church](./scheduling-lessons.md) के साथ सामग्री शेड्यूल करें
- [Scheduled Mode](../../freeplay/scheduled-mode/index.md) के साथ FreePlay TV को कैलेंडर पर रखें
