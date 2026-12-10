---
title: "गाइड: वार्षिक अंत दान रिपोर्ट बनाना"
description: "B1 Admin में वर्ष के दान रिकॉर्ड पूरे करें, फ़ंड कर टेक्स्ट सेटिंग्स जाँचें, और हर दाता के लिए कर-कटौती योग्य giving statements बनाएँ।"
---

# वार्षिक अंत giving रिपोर्ट बनाना

<div class="article-intro">

वर्ष के अंत की प्रक्रिया से गुज़रें: दान रिकॉर्ड को अंतिम रूप देना, fund सेटिंग्स सत्यापित करना, और हर दाता के लिए कर-कटौती योग्य giving statements बनाना। यह आम तौर पर पिछले कैलेंडर वर्ष के लिए जनवरी के शुरू में किया जाता है। यदि आपके चर्च का कर वर्ष किसी अन्य महीने में शुरू होता है, तो **Statement Year Starts In** (चरण 4) सेट करें और यह प्रक्रिया उस वर्ष के बंद होने के बाद चलाएँ।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- वित्तीय पहुँच वाला B1 Admin खाता
- पूरे वर्ष में दर्ज किए गए दान (Stripe के माध्यम से ऑनलाइन और/या हाथ से दर्ज)
- यदि आप ऑनलाइन दान लेते हैं तो अपने Stripe खाते तक पहुँच

</div>

## चरण 1: अंतिम ऑनलाइन लेनदेन आयात करें

सुनिश्चित करें कि वर्ष के अंत के सभी ऑनलाइन दान आपके सिस्टम में हैं।

[Import Missing Gifts](../donations/stripe-import.md) गाइड का पालन करें:

1. [Jump menu](../introduction.md#getting-around-with-the-jump-menu) में, **Donations > Import Missing Gifts** चुनें (यह केवल तभी दिखता है जब आपका giving provider Stripe या Kingdom Funding हो)
2. **Start Date** और **End Date** सेट करें ताकि वर्ष का अंत कवर हो (जैसे 1 दिसंबर - 31 दिसंबर)
3. समीक्षा के लिए पहले **Preview** पर क्लिक करें, फिर अंतिम रूप देने के लिए **Import Missing**

:::warning
statements बनाने से पहले यह आयात चलाएँ। जो लेनदेन आपने आयात नहीं किए, वे दाता statements पर नहीं आएँगे।
:::

## चरण 2: दान रिपोर्ट की समीक्षा करें

statements बनाने से पहले सत्यापित करें कि आपके रिकॉर्ड सटीक हैं।

[Donation Reports](../donations/donation-reports.md) गाइड का पालन करें:

1. Jump menu में, **Donations > Summary** चुनें, **Filter Report** में **Start Date** और **End Date** पूरे वर्ष पर सेट करें, और **Run Report** पर क्लिक करें
2. fund के अनुसार कुल की समीक्षा करें और किसी भी अंतर को पकड़ने के लिए अपने बैंक स्टेटमेंट से मिलाएँ। CSV के लिए **Download Options** पर क्लिक करें और **Summary** चुनें
3. यदि आवश्यक हो तो दाता-स्तर का विवरण सत्यापित करने के लिए **Donations > Batches** के अंतर्गत व्यक्तिगत बैच खोलें

## चरण 3: fund का कर स्थिति सत्यापित करें

सुनिश्चित करें कि हर fund की कर-कटौती योग्य सेटिंग सही है ताकि statements सटीक हों।

[Funds](../donations/funds.md) गाइड का पालन करें:

1. Jump menu में, **Donations > Funds** चुनें और हर fund की **Tax Status** जाँचें
2. उसकी **Tax Deductible** सेटिंग बदलने के लिए किसी fund पर **Edit** क्लिक करें

:::info
केवल कर-कटौती योग्य चिह्नित fund के दान giving statements पर दिखते हैं। यदि कोई fund कर-कटौती योग्य होना चाहिए पर वैसा चिह्नित नहीं है, तो statements बनाने से पहले उसे अपडेट करें।
:::

## चरण 4: giving statements बनाएँ

अपने दाताओं के लिए आधिकारिक giving statements बनाएँ।

[Giving Statements](../donations/giving-statements.md) गाइड का पालन करें:

1. Jump menu में, **Donations > Giving Statements** चुनें
2. **Statement format** पर क्लिक करें और प्रिंट से पहले [statement settings](../donations/giving-statements.md#statement-settings) जाँचें: **Tax ID** और **Organization Address** (भरे होने पर Standard statement पर छपते हैं), **Tax Disclaimer** (मानक "no goods or services" वाक्य की जगह आपके अपने शब्द), और **Statement Year Starts In** (जनवरी, जब तक आपका कर वर्ष किसी अन्य महीने में शुरू न होता हो)। कनाडा, ऑस्ट्रेलिया, या न्यूज़ीलैंड के चर्च **Statement Format** को अपने देश के आधिकारिक रसीद लेआउट पर भी बदल सकते हैं
3. Giving Statements पेज पर वापस आकर **Year** चुनें और सारांश आँकड़े देखें
4. अपनी डाउनलोड विधि चुनें:
   - **Download ZIP** — व्यक्तिगत CSV फ़ाइलें, हर दाता के लिए एक
   - **Print All** — छपने योग्य दृश्य, जिसमें हर statement नए पेज पर होता है, और शीर्ष पर आपका चर्च लोगो (यदि आपने अपलोड किया हो)

:::tip
जनवरी की शुरुआत में ही statements बनाएँ, जब रिकॉर्ड ताज़ा हों। इससे उन्हें भेजने से पहले किसी भी समस्या को पकड़ने का समय मिलता है।
:::

## चरण 5: दाताओं तक पहुँचाएँ

statements दाताओं के हाथों तक पहुँचाएँ।

1. statements प्रिंट करके डाक से भेजें, या व्यक्तिगत CSV ईमेल करें
2. सदस्य अपना दान इतिहास देख सकते हैं और [B1.church या B1 App](../../b1-church/giving/donation-history.md) पर statements प्रिंट भी कर सकते हैं

## आप हो गए!

आपकी वार्षिक अंत giving रिपोर्ट पूरी हो गई है। दाताओं के पास उनके कर-कटौती योग्य statements हैं, और वर्ष के लिए आपके वित्तीय रिकॉर्ड अंतिम रूप ले चुके हैं।

## संबंधित लेख

- [Import Missing Gifts](../donations/stripe-import.md) — ऑनलाइन लेनदेन आयात करें
- [Donation Reports](../donations/donation-reports.md) — giving के रुझान और कुल देखें
- [Funds](../donations/funds.md) — funds और कर-कटौती योग्य सेटिंग्स प्रबंधित करें
- [Giving Statements](../donations/giving-statements.md) — वर्ष के अंत के statements बनाएँ, और देखें [what's on a statement](../donations/giving-statements.md#whats-on-a-statement)
- [Recording Donations](../donations/recording-donations.md) — नकद/चेक दान हाथ से दर्ज करें
- [Donation History (Web)](../../b1-church/giving/donation-history.md) — सदस्य का स्वयं-सेवा दृश्य
- [Set Up Online Giving Guide](./online-giving.md) — प्रारंभिक Stripe और giving सेटअप
