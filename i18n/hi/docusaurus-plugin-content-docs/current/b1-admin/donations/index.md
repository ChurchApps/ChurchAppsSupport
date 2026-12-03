---
title: "दान"
description: "B1 Admin में बैच, फ़ंड और अभियानों से लेकर वर्ष-अंत विवरण और ऑनलाइन उपहारों तक, चर्च के दान को दर्ज करें, व्यवस्थित करें और उसकी रिपोर्ट बनाएं।"
---

# दान

<div class="article-intro">

B1 Admin का Donations अनुभाग आपके चर्च के दान प्रबंधन के लिए सब कुछ देता है। साप्ताहिक भेंट दर्ज करने से लेकर वर्ष-अंत के कर विवरण बनाने तक, आपके सभी दान उपकरण एक ही स्थान पर व्यवस्थित हैं ताकि आप अपने चर्च के वित्त पर नज़र रख सकें।

</div>

## उप-अनुभाग {#sub-sections}

Donations अनुभाग में आपको ये पेज मिलेंगे:

### Summary {#summary}

**Summary** पेज आपको सभी दान गतिविधि का दृश्य सारांश देता है। यह चार्ट और फ़िल्टर्ड रिपोर्ट दिखाता है ताकि आप अपने चर्च में दान के ट्रेंड जल्दी देख सकें। सारांश और रिपोर्ट उपकरणों के उपयोग के विवरण के लिए [Donation Reports](donation-reports.md) देखें।

### Batches {#batches}

**[Batches](batches.md)** आपको दानों को एक साथ समूहित करने देते हैं -- उदाहरण के लिए, किसी रविवार की भेंट के दौरान एकत्र किए गए सभी चेक और नकद। हर बैच उसकी दान संख्या और कुल राशि ट्रैक करता है ताकि मिलान आसान हो। एक बार बैच गिन लिए जाने के बाद, **Edit Donations** वाला कोई व्यक्ति उसे बंद कर सकता है ताकि गिनती करने वाले स्वयंसेवक उसे और न बदल सकें। जिनके पास केवल **Enter Donations** अनुमति है, वे खुले बैच देखते हैं, उन्हें खोलते हैं, और उनमें उपहार दर्ज करते हैं, बंद बैच या Donations अनुभाग के बाकी हिस्से को देखे बिना।

### Funds {#funds}

**[Funds](funds.md)** आपके दानों को उनके उद्देश्य के अनुसार वर्गीकृत करते हैं। सामान्य उदाहरणों में General Fund, Building Fund, और Missions शामिल हैं। आप हर फ़ंड को कर-कटौती योग्य या न योग्य के रूप में चिह्नित कर सकते हैं।

### Campaigns {#campaigns}

**[Campaigns](campaigns.md)** एक लक्ष्य की ओर चलने वाले धन-संग्रह अभियान को ट्रैक करते हैं, जिसमें सदस्यों के वादे (pledges) अभियान के फ़ंड को किए गए वास्तविक उपहारों के साथ दिखते हैं।

### Giving Statements {#giving-statements}

**[Giving Statements](giving-statements.md)** पेज आपके दाताओं के लिए वर्ष-अंत दान विवरण बनाता है। आप व्यक्तिगत CSV फ़ाइलें डाउनलोड कर सकते हैं या सभी विवरण एक साथ प्रिंट कर सकते हैं।

### Failed Gifts {#failed-gifts}

**[Failed Gifts](failed-gifts.md)** उन आवर्ती ऑनलाइन उपहारों की सूची देता है जिन्हें भुगतान गेटवे एकत्र नहीं कर सका, साथ में दाता, राशि, तारीख और गेटवे का संदेश, और एक **Retry** बटन। जब तक उपहार अवैतनिक रहता है, B1 ईमेल के माध्यम से दाता को याद दिलाता है।

### Stripe Import {#stripe-import}

यदि आप Stripe के माध्यम से ऑनलाइन दान स्वीकार करते हैं, तो **[Stripe Import](stripe-import.md)** उपकरण आपको उन लेनदेनों को B1 Admin में लाने देता है ताकि सब कुछ एक ही सिस्टम में रहे।

## किसी व्यक्ति के रिकॉर्ड पर दान

Donations अनुभाग के बाहर, **People** में हर व्यक्ति के रिकॉर्ड पर एक **Donations** कार्ड होता है जिसमें इस वर्ष का दान दिखता है, और उसके पीछे एक पूरा दान दृश्य: दर्ज हर उपहार, किसी भी वर्ष का प्रिंट करने योग्य **Statement**, एक **CSV** निर्यात, और दाता की ओर से देने तथा उनके आवर्ती उपहारों और सहेजे गए भुगतान तरीकों को प्रबंधित करने के उपकरण। देखें [Giving on a Person's Record](person-giving.md)।

## ऑनलाइन दान {#online-giving}

B1 Admin ऑनलाइन दान स्वीकार करने के लिए **Stripe**, **Kingdom Funding** और **Paystack** के साथ एकीकृत होता है। एक बार कॉन्फ़िगर हो जाने पर, सदस्य आपकी B1.church साइट के माध्यम से दे सकते हैं, और वे दान स्वतः आपके रिकॉर्ड में दिखते हैं। शुरू करने के लिए [Online Giving Setup](online-giving-setup.md) देखें, और **Settings > Giving** के हर फ़ील्ड का काम जानने के लिए [Giving Settings Reference](giving-settings.md) देखें।

## कौन क्या देख सकता है {#who-can-see-what}

Donations अनुभाग की पहुंच [Roles & Permissions](../settings/roles-permissions.md) में **Donations** अनुमतियों से नियंत्रित होती है:

| पेज या क्रिया | आवश्यक अनुमति |
|----------------|-------------------|
| **Summary** डैशबोर्ड, **Funds** सूची, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** दृश्य, Giving Statements पेज के उपहार | **View Donations** |
| **Batches** सूची | **View Donation Summaries**; **Enter Donations** अकेले खुले बैच देखता है, बिना **Print** या **Export** के |
| बैच खोलकर उसके उपहार देखना | **View Donations**, या **Enter Donations** जब बैच खुला हो |
| फ़ंड का विवरण पेज, फ़ंड का **Giving Link**, रसीद प्रिंट करना, सभी बैच **Print** करना | **View Donations** |
| बैच जोड़ना और खुले बैच में उपहार दर्ज करना | **Enter Donations** (या **Edit Donations**) |
| बैच बंद या फिर से खोलना, बैच हटाना, फ़ंड और अभियान संपादित करना, वादे (pledges) जोड़ना, रिफंड करना, **Log a gift**, दाता की ओर से देना | **Edit Donations** |
| **Failed Gifts** पेज | **View Donations**; **Retry** के लिए **Edit Donations** |
| **Stripe Import** | **Edit Donations**, और चर्च का प्रदाता Stripe होना चाहिए |
| व्यक्ति के रिकॉर्ड पर दान | **View Donations**; **Log a gift** के लिए **Edit Donations** |
| **Settings > Giving** और **Giving privacy** | **Edit Settings** |

जिस व्यक्ति के पास **Enter Donations** है लेकिन **View Donation Summaries** नहीं, उसे मेनू में **Donations** के अंतर्गत केवल **Batches** दिखता है, और केवल वे बैच जो अभी खुले हैं।

:::tip
यदि आप B1 Admin में दान के लिए नए हैं, तो [अपने फ़ंड सेट करने](funds.md) से शुरू करें, फिर [अपना पहला बैच बनाएं](batches.md) और उसमें [दान दर्ज करें](recording-donations.md)।
:::

## अगले चरण {#next-steps}

- [Recording Donations](recording-donations.md) -- किसी बैच में दान दर्ज करें
- [Giving on a Person's Record](person-giving.md) -- एक दाता का इतिहास, स्टेटमेंट, आवर्ती उपहार और भुगतान तरीके
- [Donation Batches](batches.md) -- दानों को समूहों में व्यवस्थित करें
- [Managing Funds](funds.md) -- दान की श्रेणियां सेट और प्रबंधित करें
- [Campaigns & Pledges](campaigns.md) -- एक धन-संग्रह लक्ष्य और सदस्यों के वादों को ट्रैक करें
- [Giving Statements](giving-statements.md) -- दाताओं के लिए कर विवरण बनाएं
- [Online Giving Setup](online-giving-setup.md) -- Stripe, Kingdom Funding या Paystack जोड़ें
- [Giving Settings Reference](giving-settings.md) -- Settings > Giving के अंतर्गत हर फ़ील्ड
- [Failed Recurring Gifts](failed-gifts.md) -- विफल आवर्ती शुल्कों को फिर से आज़माएं और दाताओं से संपर्क करें
- [Multi-Currency Support](multi-currency.md) -- एक से अधिक मुद्राओं में उपहार और कुल
- [Stripe Import](stripe-import.md) -- ऑनलाइन लेनदेन आयात करें
- [Donation Reports](donation-reports.md) -- दान सारांश देखें और फ़िल्टर करें
