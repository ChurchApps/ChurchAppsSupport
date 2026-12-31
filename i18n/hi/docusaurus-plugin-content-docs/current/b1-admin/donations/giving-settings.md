---
title: "Giving सेटिंग संदर्भ"
description: "B1 Admin के Settings > Giving अनुभाग का हर फ़ील्ड समझाया गया: भुगतान प्रदाता और keys, Transaction Fee स्विच, मुद्रा, प्रोसेसिंग शुल्क दरें, statement विकल्प, और giving privacy।"
---

# Giving सेटिंग संदर्भ

<div class="article-intro">

आपके चर्च का सारा giving कॉन्फ़िगरेशन **Settings** के एक अनुभाग में रहता है। यह पेज **Settings > Giving** और संबंधित **Giving privacy** अनुभाग के हर फ़ील्ड को समझाता है, बताता है कि हर एक क्या बदलता है, और उस लेख की ओर इशारा करता है जो उसे विस्तार से समझाता है। छूने से पहले यह जानना हो कि कोई सेटिंग क्या बदलती है, तो इसका उपयोग करें।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपको **Donations** के अंतर्गत **Edit Settings** अनुमति चाहिए। इसके बिना Settings पेज पर **Giving** अनुभाग नहीं दिखता
- यदि आप कोई गेटवे जोड़ रहे हैं, तो अपने प्रदाता की API keys पास रखें (देखें [Online Giving Setup](online-giving-setup.md))

</div>

## अनुभाग खोलना

[Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें, **Settings** पर क्लिक करें, और बाईं ओर की सूची में **Giving** पर क्लिक करें (Giving Statements पेज का **Statement format** बटन भी आपको यहीं लाता है)। केवल-पढ़ने वाला दृश्य आपका प्रदाता और मुद्रा दिखाता है, जैसे "Stripe · USD"। कुछ भी बदलने के लिए **Edit** पर क्लिक करें। नीचे का हर फ़ील्ड **Save** पर क्लिक करने पर एक साथ सहेजा जाता है, और **Cancel** बदलाव हटा देता है।

## दान सेटिंग्स बदलने पर ईमेल {#change-alerts}

जब किसी बदलाव से यह प्रभावित हो सकता है कि आपके उपहार कहाँ जाते हैं, तो B1 उन सभी को ईमेल भेजता है जो आपके चर्च की सेटिंग्स संपादित कर सकते हैं। ईमेल, "Your online giving settings changed", बताता है कि बदलाव किसने किया और वह क्या था: ऑनलाइन दान सेट अप या हटाया गया, एक नया प्रदाता, नई खाता कुंजियाँ (keys), एक अलग मोड, या अन्य प्रदाता सेटिंग्स। इसमें कभी कुंजियाँ शामिल नहीं होतीं। केवल शुल्क या मुद्रा बदलना, या बिना किसी बदलाव के सहेजना, कोई ईमेल नहीं भेजता।

यदि आपको यह ईमेल मिले और आपने इसकी उम्मीद न की हो, तो **Giving** अनुभाग देखें और उसमें बताए गए व्यक्ति से पूछें।

## भुगतान गेटवे

### Provider

जो कंपनी आपके ऑनलाइन उपहार संसाधित करती है: **None**, **Stripe**, **Kingdom Funding**, **Paystack**, या **PawaPay** (मोबाइल मनी)। **PayPal** केवल तभी दिखता है जब आपका चर्च पहले से उससे जुड़ा हो; नए सेटअप के लिए यह नहीं दिया जाता। किसी प्रदाता को चुनने पर उसका सेटअप वाक्य दिखता है, उसके डैशबोर्ड का लिंक, और नीचे की मुख्य फ़ील्ड।

ऑनलाइन giving बंद करने के लिए **None** चुनें। B1 सहेजा गया गेटवे (keys समेत) हटा देता है, और सार्वजनिक giving पेज उपहार स्वीकार करना बंद कर देता है। आपके दर्ज किए गए donations प्रभावित नहीं होते, और आप अब भी हाथ से दर्ज किए गए उपहारों के लिए **Currency** चुन सकते हैं।

### मुख्य फ़ील्ड

फ़ील्ड प्रदाता पर निर्भर करते हैं:

| Provider | फ़ील्ड |
|----------|--------|
| Stripe | **Public Key**, **Secret Key** |
| Kingdom Funding | **Tokenization Key**, **Source Key**, **Webhook Key** |
| Paystack | **Public Key**, **Secret Key** |
| PawaPay | **Mode** (**Live** या **Test (sandbox)**), **API Token** |
| PayPal (मौजूदा चर्च) | **Client ID**, **Client Secret** |

Secret फ़ील्ड सहेजने के बाद फिर कभी नहीं दिखते; वे `********` के रूप में दिखते हैं। सहेजा गया मान रखने के लिए कोई secret फ़ील्ड खाली छोड़ें, या उसे बदलने के लिए नई key चिपकाएँ। पहली बार प्रदाता चुनने पर, और जब भी एक प्रदाता से दूसरे पर बदलें, secret key आवश्यक है, और उसके बिना B1 "Please enter the secret/private key for this provider before saving." कहकर सहेजने से मना कर देता है।

Kingdom Funding, Paystack और PawaPay के लिए प्रदाता वाक्य के नीचे एक **webhook URL** दिखता है, कॉपी बटन के साथ; उसे अपने प्रदाता के डैशबोर्ड में चिपकाएँ ताकि B1 को पूरे हुए और आवर्ती भुगतानों की जानकारी मिले। यदि Kingdom Funding की **Webhook Key** गायब है, तो एक चेतावनी बताती है कि भुगतान अपडेट अस्वीकार हो रहे हैं: कुंजी दर्ज करें और सहेजें, फिर **Import Missing Gifts** का उपयोग करके वह सब लाएँ जिसकी जानकारी B1 को नहीं मिली थी। Stripe के लिए मैनुअल webhook चरण की ज़रूरत नहीं: सहेजने पर B1 स्वयं Stripe में अपना webhook रजिस्टर करता है, और इसी कारण दोबारा सहेजने से Stripe द्वारा भेजी जाने वाली events ताज़ा होती हैं (देखें [Failed Gifts](failed-gifts.md))।

### Transaction Fee स्विच {#transaction-fee-switch}

**Transaction Fee** स्विच (उसका help आइकन कहता है "Automatically forces users to cover the transaction fees") नियंत्रित करता है कि प्रोसेसिंग शुल्क चुकाना दाता की पसंद है या अनिवार्य:

- **Off** (डिफ़ॉल्ट) -- giving फ़ॉर्म में एक checkbox दिखता है, "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."। दाता तय करते हैं।
- **On** -- शुल्क हमेशा जुड़ता है। फ़ॉर्म में "Transaction fees of ... are applied." दिखता है, बिना checkbox के, और **Total Donation Amount** में शुल्क शामिल होता है।

दोनों स्थितियों में, शुल्क [Fees & Statements](#fees-and-statements) में दी गई दरों से निकाला जाता है, उपहार दाता द्वारा चुनी गई फ़ंड राशि पर दर्ज होता है, और अतिरिक्त राशि दाता के धन्यवाद ईमेल पर **Transaction Fee** के रूप में दिखती है। B1 स्वयं कोई हिस्सा नहीं लेता।

### Currency

वह मुद्रा जिसमें आपका चर्च giving लेता और दर्ज करता है। प्रदाता चुने होने पर, सूची में वे मुद्राएँ होती हैं जो वह प्रदाता समर्थित करता है, और एक नोट याद दिलाता है कि उसी मुद्रा को प्रदाता के डैशबोर्ड में भी सक्षम करें। **None** के साथ हर मुद्रा सूचीबद्ध होती है, नोट के साथ "The currency your church records gifts in."। देखें [Choosing Your Currency](online-giving-setup.md#choosing-your-currency) और [Multi-Currency Support](multi-currency.md)।

## शुल्क और statements {#fees-and-statements}

### प्रोसेसिंग शुल्क दरें {#processing-fee-rates}

ये दरें दाताओं को दिखाए जाने वाले शुल्क (और भुगतान वाले इवेंट पंजीकरणों के लिए) की गणना में उपयोग होती हैं। दिखाए गए फ़ील्ड प्रदाता पर निर्भर करते हैं:

| Provider | फ़ील्ड | शुरुआती मान |
|----------|--------|-----------------|
| Stripe | **Flat Rate [ Credit Card ]**, **Transaction Fee [ Credit Card ]** (प्रतिशत) | आपकी मुद्रा के लिए Stripe की मानक दर, जैसे USD में 0.30 और 2.9 |
| Stripe, केवल USD | **Flat Rate [ ACH ]** (प्रतिशत), **Hard limit [ ACH ]** (राशि) | 0.8 और 5 |
| PayPal | **Flat Rate [ PayPal ]**, **Transaction Fee [ PayPal ]** | 0.30 और 2.9 |
| Kingdom Funding | **Flat Rate [ Kingdom Funding ]**, **Transaction Fee [ Kingdom Funding ]** | 0.30 और 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | खाली (आपकी दरें दर्ज करने तक कोई शुल्क नहीं दिया जाता) |
| Kingdom Funding, बैंक उपहार | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | खाली (बैंक उपहार Kingdom Funding कार्ड दरें उपयोग करते हैं) |

कार्ड शुल्क इस तरह निकाला जाता है कि प्रोसेसर अपना हिस्सा लेने के बाद आपके चर्च को पूरा उपहार मिले: `(gift + flat rate) / (1 − percent) − gift`। 0.30 और 2.9% पर 100.00 के कार्ड उपहार के लिए दाता से 3.30 माँगे जाते हैं। Stripe ACH शुल्क उसी तरह ACH प्रतिशत से निकाला जाता है (बिना किसी फ़्लैट राशि के), फिर **Hard limit** तक सीमित रहता है: 0.8% पर 100.00 के बैंक उपहार के लिए 0.81 माँगे जाते हैं। यदि आपने अपने प्रदाता के साथ विशेष दरें तय की हैं, तो उन्हें यहाँ दर्ज करें ताकि दाताओं से माँगी गई राशि उस शुल्क से मेल खाए जो आपसे लिया जाता है। कोई फ़ील्ड खाली करने से डिफ़ॉल्ट वापस आ जाता है।

### Kingdom Funding बैंक (ACH) शुल्क {#kingdom-funding-ach-fees}

Kingdom Funding के साथ, कार्ड उपहार **Flat Rate [ Kingdom Funding ]** और **Transaction Fee [ Kingdom Funding ]** का उपयोग करते हैं, और बैंक खाते (ACH) के उपहार **Flat Rate [ Kingdom Funding ACH ]** और **Transaction Fee [ Kingdom Funding ACH ]** का उपयोग करते हैं। फ़ील्ड के नीचे का सहायता टेक्स्ट इसे इस तरह समझाता है: "ACH फ़ील्ड खाली छोड़ें ताकि कार्ड शुल्क लिया जाए, या बिना शुल्क के लिए 0 दर्ज करें।"

- **खाली** (डिफ़ॉल्ट) -- बैंक शुल्क का वह हिस्सा कार्ड मान का उपयोग करता है, जो खाली फ़ील्ड में धूसर दिखता है। हर ACH फ़ील्ड अपने लिए अलग से लौटता है, इसलिए आप केवल प्रतिशत सेट कर सकते हैं और कार्ड का फ़्लैट रेट रख सकते हैं।
- **0** -- उस हिस्से के लिए कोई शुल्क नहीं। बैंक उपहारों पर बिल्कुल भी शुल्क न लेने के लिए दोनों ACH फ़ील्ड में 0 दर्ज करें।
- **कोई अन्य मान** -- कार्ड मान के बजाय बैंक उपहारों के लिए उपयोग होता है।

बैंक शुल्क वही सूत्र उपयोग करता है जो कार्ड शुल्क, ताकि चर्च को पूरा उपहार मिले। उदाहरण के लिए, **Transaction Fee [ Kingdom Funding ACH ]** 3 पर और **Flat Rate [ Kingdom Funding ACH ]** 0 पर होने पर, 100.00 के बैंक उपहार के लिए 3.09 माँगे जाते हैं। देने के फ़ॉर्म पर, शुल्क दाता के **Card** / **Bank (ACH)** चयन का पालन करता है और उनके बदलने पर फिर से गणना होती है।

:::info
**Currency** बदलने पर कार्ड शुल्क फ़ील्ड उस मुद्रा के लिए प्रदाता की मानक दरों से फिर भर जाते हैं, लेकिन केवल तभी जब आपने कभी अपने मान सहेजे न हों। आपकी सहेजी दरें रखी जाती हैं।
:::

### Statement फ़ील्ड {#statement-fields}

अनुभाग का बाकी हिस्सा छपे giving statements और सदस्य अपने इतिहास में क्या देखते हैं, यह नियंत्रित करता है:

- **Statement Format** -- **Standard**, **Canada - CRA official receipt**, **Australia**, या **New Zealand**। देखें [Receipt Formats for Canada, Australia and New Zealand](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand)।
- **Tax ID** (उन formats के लिए **CRA Registration Number**, **ABN**, या **NZ Charity Registration Number** लेबल वाला) और **Organization Address** -- देखें [Tax ID and Organization Address](giving-statements.md#tax-id-and-organization-address)।
- **Authorized Signatory Name** और, कनाडा के लिए, **City of Issue** -- केवल देश वाले formats के लिए दिखते हैं।
- **Member Giving History** -- **All years**, **Through 2025** (या कोई दूसरा वर्ष), या **Hidden**। देखें [What Members See in B1.church](giving-statements.md#what-members-see-in-b1church)।
- **Statement Year Starts In** -- आपके statement वर्ष का पहला महीना; **January**, जब तक आपका कर वर्ष अलग न हो। देखें [Statement Year Start Month](giving-statements.md#statement-year-start-month)।
- **Tax Disclaimer** -- "no goods or services" वाक्य की जगह आपके अपने शब्द। देखें [Tax Disclaimer](giving-statements.md#tax-disclaimer)।
- **Giving Note** -- statements के नीचे छपता है और सदस्यों के giving पेजों पर दिखता है, जैसे आपकी refund नीति।

## Giving Privacy

**Giving privacy** Settings की सूची में **Giving** के ठीक नीचे अपना अलग अनुभाग है। इसका एक ही स्विच, **Hide giving on person records until clicked**, राशियों को व्यक्ति के रिकॉर्ड से तब तक छिपाए रखता है जब तक giving तक पहुँच वाला कोई व्यक्ति **Show giving** पर क्लिक न करे। अनुभाग की सारांश पंक्ति **Shown** या **Hidden until clicked** दिखाती है। पूरे चरण जानने के लिए देखें [Giving Privacy](../settings/church-settings.md#giving-privacy), और दोनों स्थितियों में कार्ड कैसा दिखता है, इसके लिए देखें [व्यक्ति के रिकॉर्ड पर Giving](person-giving.md)।

## संबंधित लेख

- [Online Giving Setup](online-giving-setup.md) -- चरण-दर-चरण प्रदाता कनेक्शन
- [Giving Statements](giving-statements.md) -- statement सेटिंग्स विस्तार से
- [Multi-Currency Support](multi-currency.md) -- मुद्रा सेटिंग कुल को कैसे प्रभावित करती है
- [Church Settings](../settings/church-settings.md) -- Settings पेज के बाकी हिस्से
