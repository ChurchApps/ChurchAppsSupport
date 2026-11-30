---
title: "Open Lesson Format टूल्स"
description: "Lessons.church के OLF और OLL बिल्डरों से Open Lesson Format venue फ़ीड और Open Lesson List कैटलॉग लिखें, अपलोड करें, पूर्वावलोकन करें, प्रिंट करें और डाउनलोड करें।"
---

# Open Lesson Format टूल्स

<div class="article-intro">

Lessons.church में Open Lesson Format के साथ हाथ से JSON लिखे बिना काम करने के लिए दो ब्राउज़र टूल हैं। **Open Lesson Format Builder** एक venue फ़ीड (एक पाठ के खंड और क्रियाएँ) को संपादित करता है, और **Open Lesson List Builder** प्रोग्राम, अध्ययन, पाठ, और venue लिंक के प्रदाता कैटलॉग को संपादित करता है। चर्च तब भी OLF बिल्डर तक पहुँचते हैं जब वे किसी कार्यक्रम पर **Preview / Print** या किसी पाठ पर **Export to OLF** क्लिक करते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- फ़ील्ड के नाम परिचित होने के लिए [Open Lesson Format](./open-lesson-format.md) विनिर्देश पढ़ें
- Lessons.church में लॉग इन करें; ये टूल `lessons.church/tools/olf` और `lessons.church/tools/oll` पर हैं

</div>

## Open Lesson Format Builder

`https://lessons.church/tools/olf` खोलें। पेज पर तीन बॉक्स हैं।

### Venue Details

फ़ीड के हेडर फ़ील्ड भरें: **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (एक URL), **Lesson Description** (markdown), और **Venue Name**।

### Sections

1. **+ Section** क्लिक करें, एक **Name** दर्ज करें, और **Save** क्लिक करें।
2. सेक्शन की पंक्ति पर **+ Action** क्लिक करें। action फ़ॉर्म में:
   - **Action Type** चुनें: **Say**, **Do**, **Play**, या **Note**।
   - वैकल्पिक रूप से **Role (Optional)** दर्ज करें, जैसे "Leader"। जिस पहले action पर भूमिका बदलती है, फ़ीड वहाँ उसे दर्ज करती है।
   - Say, Do, और Note के लिए markdown एडिटर में सामग्री लिखें। Play के लिए **Display Name** दर्ज करें और फ़ाइलें जोड़ें।
   - Play actions के लिए **Add File** क्लिक करें और **Name**, **URL** (सीधा फ़ाइल लिंक) भरें, और **Video Details** के अंतर्गत वैकल्पिक **Thumbnail**, **Stream URL** (ब्राउज़र में चलाने के लिए Vimeo या YouTube लिंक), **Loop Video**, और **Seconds** (अवधि; लूप होने पर छिप जाती है)। फ़ाइल सहेजें और स्लाइडशो के लिए दोहराएँ।
3. action पर **Save** क्लिक करें। वह सेक्शन के अंतर्गत अपने प्रकार, सामग्री पूर्वावलोकन और फ़ाइल संख्या के साथ दिखता है।
4. सेक्शन और actions को पुनर्व्यवस्थित करने के लिए ऊपर-नीचे तीरों का उपयोग करें। सेक्शन या action का नाम क्लिक करके उसे संपादित या हटाएँ।

### OLF File

- **Upload** -- अपने कंप्यूटर से एक मौजूदा `.json` फ़ीड बिल्डर में लोड करें।
- **Download** -- वर्तमान फ़ीड को `olf.json` के रूप में सहेजें।
- **Print Preview** -- वही प्रिंट डायलॉग खोलें जो चर्च उपयोग करते हैं, **Lessons.church**, **Color Coded**, और **Script** प्रारूपों के साथ।
- **Play Media** -- हर Play action की फ़ाइलों को Presenter Mode से चलाएँ ताकि जाँच हो कि URL काम करते हैं।

वर्तमान फ़ीड का JSON बटनों के नीचे दिखता है और आपके संपादन के साथ अपडेट होता है।

### URL से फ़ीड लोड करना

एक होस्ट की गई फ़ीड सीधे खोलने के लिए एन्कोडेड फ़ीड URL के साथ `?feedUrl=` जोड़ें, जैसे `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`। यही काम पाठ के **Share** मेनू का **Export to OLF** आइटम और कार्यक्रम पर **Preview / Print** बटन करते हैं। लोड की गई फ़ीड का संपादन स्रोत नहीं बदलता; अपने बदलाव रखने के लिए उसे डाउनलोड करें।

## Open Lesson List Builder

`https://lessons.church/tools/oll` खोलें ताकि वह कैटलॉग बनाएँ जिसे एक बाहरी प्रदाता अपने API URL पर प्रकाशित करता है।

1. **+ Program** क्लिक करें और **Id**, **Name**, **Image**, और **Description** (markdown) दर्ज करें। Ids आपके कैटलॉग में अनोखे और समय के साथ स्थिर होने चाहिए, क्योंकि चर्चों के शेड्यूल उन्हें सहेजते हैं।
2. प्रोग्राम की पंक्ति पर **+ Study** क्लिक करें और वही चार फ़ील्ड भरें।
3. अध्ययन की पंक्ति पर **+ Lesson** क्लिक करें। **Id**, **Name**, **Image**, और **Description** के अलावा, एक पाठ में **Parent take-home** फ़ील्ड होते हैं: **Bottom line**, **Verse**, **Question**, और **Optional note** (markdown)। यदि माता-पिता के लिए आपके पास कुछ नहीं है तो इन्हें खाली छोड़ें।
4. पाठ की पंक्ति पर **+ Venue** क्लिक करें और venue का **Id**, **Name**, और **API Url** दर्ज करें, वह पता जो उस venue की OLF फ़ीड लौटाता है।
5. किसी भी स्तर को तीरों से पुनर्व्यवस्थित करें; नाम क्लिक करके उसे संपादित या हटाएँ।
6. **OLL File** के अंतर्गत, `lessons.json` सहेजने के लिए **Download** क्लिक करें, या सहेजे गए कैटलॉग का संपादन जारी रखने के लिए **Upload** क्लिक करें। `?feedUrl=` यहाँ भी काम करता है।

डाउनलोड की गई फ़ाइल को एक सार्वजनिक URL पर होस्ट करें और वह URL चर्चों को प्रदाता के **API URL** के रूप में दें (देखें [तृतीय-पक्ष प्रदाता](./third-party-providers.md))।

:::warning
दोनों टूल पूरी तरह आपके ब्राउज़र में चलते हैं। कुछ भी Lessons.church पर सहेजा नहीं जाता; पेज रीलोड करने से बिना सहेजा काम खो जाता है, इसलिए बार-बार डाउनलोड करें।
:::

## संबंधित लेख

- [Open Lesson Format](./open-lesson-format.md) -- फ़ील्ड-दर-फ़ील्ड विनिर्देश
- [तृतीय-पक्ष प्रदाता](./third-party-providers.md) -- चर्च आपका कैटलॉग कैसे जोड़ता है
- [Volunteer Guides](../presenting/volunteer-guides.md) -- Print Preview में प्रिंट प्रारूप
