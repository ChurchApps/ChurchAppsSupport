---
title: "दान"
description: "B1 Admin में चर्च के दान रिकॉर्ड, व्यवस्थित और रिपोर्ट करें -- बैच, फ़ंड और अभियानों से लेकर वार्षिक विवरण और ऑनलाइन उपहारों तक।"
---

# दान

<div class="article-intro">

B1 Admin में Donations अनुभाग आपके चर्च के दान प्रबंधित करने के लिए आवश्यक सब कुछ देता है। साप्ताहिक भेंट दर्ज करने से लेकर वार्षिक कर विवरण बनाने तक, आपके सभी दान उपकरण एक ही जगह व्यवस्थित हैं, ताकि आप चर्च के वित्त पर नज़र रख सकें।

</div>

## उप-अनुभाग

Donations अनुभाग में आपको ये पेज मिलेंगे:

### Summary

**Summary** पेज आपको सभी giving गतिविधि का दृश्य सारांश देता है। यह चार्ट और फ़िल्टर की गई रिपोर्ट दिखाता है ताकि आप अपने चर्च में दान के रुझान जल्दी देख सकें। Summary और रिपोर्ट उपकरणों के उपयोग के बारे में अधिक विवरण के लिए देखें [Donation Reports](donation-reports.md)।

### Batches

**[Batches](batches.md)** आपको दान समूहों में रखने देते हैं -- जैसे रविवार की भेंट के दौरान इकट्ठे सभी चेक और नकद। हर बैच अपनी दान संख्या और कुल राशि ट्रैक करता है, ताकि मिलान आसान हो। एक बार बैच गिना जाने के बाद, **Edit Donations** वाला कोई व्यक्ति उसे बंद कर सकता है, ताकि गिनती करने वाले स्वयंसेवक उसे फिर न बदल सकें। जिन स्वयंसेवकों के पास केवल **Enter Donations** अनुमति है, वे खुले बैच देखते हैं, उन्हें खोलते हैं, और उनमें उपहार दर्ज करते हैं, बिना बंद बैच या Donations अनुभाग के बाकी हिस्से को देखे।

### Funds

**[Funds](funds.md)** आपके दानों को उद्देश्य के अनुसार वर्गीकृत करते हैं। आम उदाहरण हैं General Fund, Building Fund, और Missions। आप हर फ़ंड को कर-कटौती योग्य या न योग्य के रूप में चिह्नित कर सकते हैं।

### Campaigns

**[Campaigns](campaigns.md)** एक लक्ष्य की ओर चलने वाले धन-संग्रह अभियान को ट्रैक करते हैं, जिसमें सदस्यों के वादे (pledges) अभियान के फ़ंड में वास्तविक उपहारों के साथ दिखते हैं।

### Giving Statements

**[Giving Statements](giving-statements.md)** पेज आपके दाताओं के लिए वार्षिक giving विवरण बनाता है। आप अलग-अलग CSV फ़ाइलें डाउनलोड कर सकते हैं, या सभी विवरण एक साथ प्रिंट कर सकते हैं।

### Failed Gifts

**[Failed Gifts](failed-gifts.md)** वे आवर्ती ऑनलाइन उपहार सूचीबद्ध करता है जिन्हें payment gateway एकत्र नहीं कर सका, साथ में दाता, राशि, तारीख और gateway का संदेश, और एक **Retry** बटन। जब तक भुगतान नहीं होता, B1 दाता को ईमेल से याद दिलाता है।

### Import Missing Gifts

यदि आप Stripe या Kingdom Funding के माध्यम से ऑनलाइन दान स्वीकार करते हैं, तो **[Import Missing Gifts](stripe-import.md)** उपकरण आपको वे उपहार लाने देता है जो gateway को मिले लेकिन B1 Admin में कभी दर्ज नहीं हुए, ताकि सब कुछ एक ही सिस्टम में रहे।

## व्यक्ति के रिकॉर्ड पर दान

Donations अनुभाग के बाहर, **People** में हर व्यक्ति रिकॉर्ड पर **Donations** कार्ड है, जिसमें इस वर्ष का giving और उसके पीछे एक पूरा giving दृश्य है: फ़ाइल में हर उपहार, किसी भी वर्ष के लिए प्रिंट करने योग्य **Statement**, एक **CSV** निर्यात, और दाता की ओर से देने और उनके आवर्ती उपहार व सहेजी गई भुगतान विधियां प्रबंधित करने के उपकरण। देखें [Giving on a Person's Record](person-giving.md)।

## ऑनलाइन giving

B1 Admin ऑनलाइन दान स्वीकार करने के लिए **Stripe**, **Kingdom Funding**, **Paystack** और **PawaPay** (मोबाइल मनी) के साथ एकीकृत होता है। एक बार कॉन्फ़िगर होने पर, सदस्य आपकी B1.church साइट के माध्यम से दे सकते हैं, और वे दान अपने आप आपके रिकॉर्ड में दिखते हैं। शुरू करने के लिए देखें [Online Giving Setup](online-giving-setup.md), और **Settings > Giving** के हर फ़ील्ड के लिए [Giving Settings Reference](giving-settings.md)।

## कौन क्या देख सकता है {#who-can-see-what}

Donations अनुभाग तक पहुंच [Roles & Permissions](../settings/roles-permissions.md) में **Donations** अनुमतियों से नियंत्रित होती है:

| पेज या कार्रवाई | आवश्यक अनुमति |
|----------------|-------------------|
| **Summary** डैशबोर्ड, **Funds** सूची, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** दृश्य, Giving Statements पेज के उपहार | **View Donations** |
| **Batches** सूची | **View Donation Summaries**; केवल **Enter Donations** खुले बैच दिखाता है, बिना **Print** या **Export** के |
| बैच खोलें और उसके उपहार देखें | **View Donations**, या **Enter Donations** जब बैच खुला हो |
| किसी फ़ंड का विवरण पेज, किसी फ़ंड का **Giving Link**, रसीद प्रिंट करना, **Print** सभी बैच | **View Donations** |
| बैच जोड़ें और खुले बैचों में उपहार दर्ज करें | **Enter Donations** (या **Edit Donations**) |
| बैच बंद या फिर से खोलें, बैच हटाएं, फ़ंड और अभियान संपादित करें, वादे जोड़ें, रिफ़ंड करें, **Log a gift**, दाता की ओर से दें | **Edit Donations** |
| **Failed Gifts** पेज | **View Donations**; **Retry** के लिए **Edit Donations** चाहिए |
| **Import Missing Gifts** | **Edit Donations**, और चर्च का provider Stripe या Kingdom Funding होना चाहिए |
| व्यक्ति रिकॉर्ड पर giving | **View Donations**; **Log a gift** के लिए **Edit Donations** चाहिए |
| **Settings > Giving** और **Giving privacy** | **Edit Settings** |

जिसके पास **Enter Donations** है लेकिन **View Donation Summaries** नहीं, उसे मेनू में Donations के अंतर्गत केवल **Batches** दिखता है, और वह भी केवल खुले बैच।

:::tip
यदि आप B1 Admin में दान के लिए नए हैं, तो [अपने फ़ंड सेट करके](funds.md) शुरू करें, फिर [पहला बैच बनाएं](batches.md) और उसमें [दान दर्ज करें](recording-donations.md)।
:::

## अगले कदम

- [Recording Donations](recording-donations.md) -- बैच में दान दर्ज करें
- [Giving on a Person's Record](person-giving.md) -- एक दाता का इतिहास, विवरण, आवर्ती उपहार और भुगतान विधियां
- [Donation Batches](batches.md) -- दानों को समूहों में व्यवस्थित करें
- [Managing Funds](funds.md) -- giving श्रेणियां सेट और प्रबंधित करें
- [Campaigns & Pledges](campaigns.md) -- एक धन-संग्रह लक्ष्य और सदस्य वादों को ट्रैक करें
- [Giving Statements](giving-statements.md) -- दाताओं के लिए कर विवरण बनाएं
- [Online Giving Setup](online-giving-setup.md) -- Stripe, Kingdom Funding, Paystack या PawaPay जोड़ें
- [Giving Settings Reference](giving-settings.md) -- Settings > Giving के अंतर्गत हर फ़ील्ड
- [Failed Gifts](failed-gifts.md) -- अस्वीकृत आवर्ती शुल्क फिर से आज़माएं और दाताओं से फ़ॉलो-अप करें
- [Multi-Currency Support](multi-currency.md) -- एक से अधिक मुद्राओं में उपहार और कुल
- [Import Missing Gifts](stripe-import.md) -- ऑनलाइन लेनदेन आयात करें
- [Donation Reports](donation-reports.md) -- दान के सारांश देखें और फ़िल्टर करें
