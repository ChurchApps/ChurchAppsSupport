---
title: "लोगों का थोक संपादन"
description: "B1 Admin में एक साथ कई लोगों की membership status, वैवाहिक स्थिति, लिंग, directory opt-out, campus, Yes/No custom fields, या groups अपडेट करें।"
---

# लोगों का थोक संपादन

<div class="article-intro">
थोक संपादन आपको एक साथ कई लोगों को अपडेट करने देता है, जिससे कई व्यक्तियों पर एक ही बदलाव करते समय समय बचता है। आप membership status, वैवाहिक स्थिति, लिंग, directory opt-out, campus, Yes/No custom fields, group सदस्यताएँ, और workflows एक ही ऑपरेशन में अपडेट कर सकते हैं, या लोगों को हटा सकते हैं।
</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- लोगों के डेटा को प्रबंधित करने की अनुमति चाहिए। विवरण के लिए [Roles & Permissions](./roles-permissions.md) देखें।
- जिन लोगों को आप संपादित करना चाहते हैं, उन्हें आपने पहले ही जोड़ा या इंपोर्ट किया होना चाहिए। ज़रूरत हो तो [Adding People](./adding-people.md) देखें।
</div>

## थोक संपादन के लिए लोगों का चयन {#selecting-people-for-bulk-editing}

1. B1 Admin में **People** पर जाएँ
2. जिन लोगों को अपडेट करना है उन्हें खोजने के लिए खोज या फ़िल्टर उपकरणों का उपयोग करें
3. लोगों को चुनने के लिए बॉक्स चेक करें
   - **Households** दृश्य में, किसी household को चेक करने से उसके सभी सदस्य चुने जाते हैं
   - **Table** दृश्य में (**View as** टॉगल से बदलें), आप लोगों को अलग-अलग चुन सकते हैं
   - या सभी दृश्यमान लोगों को चुनने के लिए सूची के ऊपर के बॉक्स का उपयोग करें
4. कम से कम एक व्यक्ति चुनने के बाद, सूची के ऊपर की पट्टी दिखाती है कि कितने चुने गए हैं, साथ में **Clear Selection** और एक **Actions** बटन

:::tip
अगर आपको किसी विशिष्ट मानदंड के आधार पर लोगों के एक बड़े समूह को अपडेट करना है, तो पहले अपनी सूची सीमित करने के लिए [AI Search](./ai-search.md) सुविधा या फ़िल्टर का उपयोग करें, फिर सभी मेल खाते लोगों को चुनें।
:::

## उपलब्ध थोक क्रियाएँ {#available-bulk-actions}

**Actions** मेनू नीचे के विकल्प देता है। हर एक एक छोटा dialog खोलता है जो बताता है कि वह कितने लोगों को बदलेगा; एक मान चुनें और **Apply** पर क्लिक करें। नया मान चुने गए हर व्यक्ति के पिछले मान की जगह लेता है। पूरा होने पर, पेज के नीचे एक संदेश पुष्टि करता है कि कितने लोग अपडेट हुए।

### Membership Status सेट करें {#set-membership-status}

1. **Actions** → **Set Membership Status** पर क्लिक करें
2. नया **Membership Status** चुनें:
   - **Visitor** -- पहली बार या कभी-कभी आने वाले लोग
   - **Guest** -- मेहमान, जैसे check-in kiosk पर पंजीकृत परिवार
   - **Regular Attendee** -- नियमित रूप से आने वाले लोग जो सदस्य नहीं हैं
   - **Member** -- आधिकारिक चर्च सदस्य
   - **Staff** -- चर्च के staff सदस्य
   - **Inactive** -- जो लोग अब नहीं आते
   - **Deceased** -- जो लोग गुज़र चुके हैं
3. **Apply** पर क्लिक करें

### वैवाहिक स्थिति सेट करें {#set-marital-status}

1. **Actions** → **Set Marital Status** पर क्लिक करें
2. **Unknown**, **Single**, **Married**, **Divorced**, या **Widowed** चुनें
3. **Apply** पर क्लिक करें

### लिंग सेट करें {#set-gender}

1. **Actions** → **Set Gender** पर क्लिक करें
2. **Unspecified**, **Male**, या **Female** चुनें
3. **Apply** पर क्लिक करें

### Directory Opt-Out सेट करें {#set-directory-opt-out}

Directory opt-out नियंत्रित करता है कि लोग member directory में दिखेंगे या नहीं -- [छपी हुई directory](./print-directory.md) और B1 ऐप में member directory। यह किसी व्यक्ति के रिकॉर्ड पर **Hide me from the member directory** वाली सेटिंग ही है।

1. **Actions** → **Set Directory Opt-Out** पर क्लिक करें
2. चुने गए लोगों को directory से छिपाने के लिए **Opted Out Yes**, या उन्हें फिर से दिखाने के लिए **Opted Out No** चुनें
3. **Apply** पर क्लिक करें

:::warning
जिन लोगों ने खुद को directory से छिपाने का चुनाव किया है, उन्हें छिपा रहने दें जब तक वे फिर से सूचीबद्ध होने का अनुरोध न करें।
:::

### Campus सेट करें {#set-campus}

यह विकल्प तब दिखता है जब आपके चर्च में [campuses](../settings/campuses.md) सेट हों।

1. **Actions** → **Set Campus** पर क्लिक करें
2. campus चुनें
3. **Apply** पर क्लिक करें

### Custom Field सेट करें {#set-custom-field}

सभी चुने गए लोगों के लिए एक साथ Yes/No [custom field](../settings/custom-fields.md) मान सेट करें:

1. **Actions** → **Set Custom Field** पर क्लिक करें।
2. वह Yes/No **Custom Field** चुनें जिसे आप सेट करना चाहते हैं।
3. लागू करने के लिए **Value** (**Yes** या **No**) चुनें।
4. **Apply** पर क्लिक करें।

:::info
इस थोक क्रिया के लिए केवल Yes/No custom fields उपलब्ध हैं। अन्य प्रकार के फ़ील्ड सेट करने के लिए, हर व्यक्ति को अलग से संपादित करें। अगर आपके चर्च में कोई Yes/No custom field नहीं है, तो dialog यही बताता है।
:::

### Group में जोड़ें {#add-to-group}

1. **Actions** → **Add to Group** पर क्लिक करें
2. लोगों को जोड़ने के लिए **Group** चुनें। उन्हें बिल्कुल नए group में डालने के लिए, **Create New Group** चेक करें और एक **New Group Name** लिखें।
3. **Apply** पर क्लिक करें

हर व्यक्ति group का एक सामान्य सदस्य बनता है। बाद में आप [Group Members](../groups/group-members.md) पेज से व्यक्तियों को group leaders बना सकते हैं। कई groups में लोगों को जोड़ने के लिए, हर group के लिए यह दोहराएँ।

### Group से हटाएँ {#remove-from-group}

1. **Actions** → **Remove from Group** पर क्लिक करें
2. वह **Group** चुनें जिससे लोगों को हटाना है
3. **Apply** पर क्लिक करें

:::info
यह क्रिया केवल लोगों को group से हटाती है। यह उनके person रिकॉर्ड नहीं हटाती।
:::

### Workflow में जोड़ें {#add-to-workflow}

चुने गए लोगों को cards के रूप में एक [workflow](../serving/workflows.md) में जोड़ें:

1. **Actions** → **Add to Workflow** पर क्लिक करें
2. workflow चुनें
3. **Apply** पर क्लिक करें

### लोगों को हटाएँ {#delete-people}

चुने गए लोगों को अपने चर्च के डेटाबेस से हटाएँ:

1. **Actions** → **Delete** पर क्लिक करें
2. **Delete Selected People** dialog पुष्टि माँगता है कि कितने लोग हटाए जाएँगे
3. **Delete** पर क्लिक करें

:::danger
हटाए गए लोग आपकी directory, groups, और खोजों से गायब हो जाते हैं। यह क्रिया तभी उपयोग करें जब आप निश्चित हों कि आप इन लोगों को अपने सिस्टम से हटाना चाहते हैं।
:::

आप खुद को चुन नहीं सकते, इसलिए अपना रिकॉर्ड थोक में हटा या संपादित नहीं कर सकते।


## थोक क्रिया वापस लेना {#undoing-a-bulk-action}

**Set Membership Status**, **Set Marital Status**, **Set Gender**, **Set Directory Opt-Out**, **Set Campus**, **Add to Group**, **Remove from Group**, और **Delete** में से हर एक एक batch के रूप में दर्ज होती है। यदि उनमें से कोई गलत लोगों पर गई, तो **Edit Church Settings** अनुमति वाला एक प्रशासक **Settings > Batches** खोल सकता है, batch खोज सकता है (जैसे *Bulk update 42 people*), और 30 दिनों के भीतर **Undo** पर क्लिक करके हर प्रभावित रिकॉर्ड को पहले जैसा कर सकता है। थोक क्रिया के बाद जिस रिकॉर्ड को किसी ने संपादित किया है, उसे छोड़ दिया जाता है। **Set Custom Field** और **Add to Workflow** batch के रूप में दर्ज नहीं होते। देखें [Batches](../settings/batches.md)।

## सर्वोत्तम प्रथाएँ {#best-practices}

- **छोटे से शुरू करें** -- सही बदलाव हो रहे हैं यह सुनिश्चित करने के लिए पहले कुछ रिकॉर्ड पर थोक क्रियाओं का परीक्षण करें
- **फ़िल्टर उपयोग करें** -- लोगों को चुनने से पहले फ़िल्टर या AI search से अपनी सूची सीमित करें, ताकि आप केवल सही व्यक्तियों को अपडेट करें
- **चयन दोबारा जाँचें** -- थोक बदलाव लागू करने से पहले चुने गए लोगों की समीक्षा करें
- **बड़े बदलाव दर्ज करें** -- थोक अपडेट के बारे में नोट रखें, ताकि बाद में उनका संदर्भ मिल सके
- **अपनी टीम से समन्वय करें** -- बड़े थोक बदलाव करते समय अन्य administrators को बताएँ

## सामान्य उपयोग के मामले {#common-use-cases}

### नए सदस्यों को अपडेट करना {#updating-new-members}

एक membership कक्षा के बाद, सभी उपस्थित लोगों को Member status दें:

1. उन लोगों को खोजें जो कक्षा में आए
2. उन सभी को चुनें
3. **Actions** → **Set Membership Status** → **Member** का उपयोग करें

### छोटे groups को व्यवस्थित करना {#organizing-small-groups}

एक नए छोटे group में कई लोगों को जोड़ें:

1. उन लोगों को खोजें जिन्हें आप group में चाहते हैं
2. उन्हें चुनें
3. **Actions** → **Add to Group** का उपयोग करें और छोटा group चुनें

### डेटा साफ़ करना {#cleaning-up-data}

पूर्व उपस्थितों के एक समूह को निष्क्रिय चिह्नित करें:

1. **Advanced** search खोलें और जिन लोगों को आप अपडेट करना चाहते हैं उनके लिए फ़िल्टर करें (उदाहरण के लिए, हर वह व्यक्ति जो हाल में नहीं आया)
2. उन्हें चुनें
3. **Actions** → **Set Membership Status** → **Inactive** का उपयोग करें

## संबंधित लेख {#related-articles}

- [Searching People](./searching-people.md) -- संपादित करने के लिए लोगों को खोजें
- [AI Search](./ai-search.md) -- लोगों के विशिष्ट समूह खोजने के लिए प्राकृतिक भाषा का उपयोग करें
- [Group Members](../groups/group-members.md) -- group सदस्यता प्रबंधित करें
- [Exporting Data](./exporting-data.md) -- थोक बदलाव करने से पहले लोगों का डेटा निर्यात करें
