---
title: "Batches"
description: "B1 Admin में चलाए गए थोक आयात और थोक व्यक्ति क्रियाओं की समीक्षा करें, देखें कि हर एक ने कौन से रिकॉर्ड छुए, और 30 दिनों के भीतर batch वापस लें।"
---

# Batches

<div class="article-intro">

B1 Admin में हर थोक बदलाव एक **batch** के रूप में दर्ज होता है: B1 Transfer उपकरण से एक आयात, लोगों का थोक अपडेट या थोक हटाना, या एक साथ कई group सदस्यों को जोड़ना और हटाना। **Batches** पेज उन्हें सूचीबद्ध करता है, दिखाता है कि हर एक ने ठीक कौन से रिकॉर्ड छुए, और एक गलत हुए batch को वापस लेने देता है, जिससे प्रभावित रिकॉर्ड पहले जैसे हो जाते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपको **Edit Church Settings** अनुमति चाहिए (किसी भूमिका की अनुमतियों के **Content** अनुभाग में)। यह **Settings** मेनू खोलती है, जिसमें **Batches** है। देखें [Roles & Permissions](./roles-permissions.md)।
- ये दान के batches नहीं हैं। चढ़ावे और deposit के batches **Donations > Batches** के अंतर्गत रहते हैं; देखें [Donation Batches](../donations/batches.md)।

</div>

## Batches पेज खोलना

1. [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (B1 Admin में ऊपर-बाईं ओर का सर्च बार) और **Settings** का विस्तार करें।
2. **Batches** पर क्लिक करें। आप सीधे **/settings/batches** पर भी जा सकते हैं, या Jump menu सर्च में "batch jobs" या "bulk edits" टाइप कर सकते हैं।

पेज का शीर्षक **Batches** है, उपशीर्षक *Review and undo bulk imports and actions*। यह सबसे नए 500 batches सबसे नए पहले सूचीबद्ध करता है। जब तक कोई थोक क्रिया या आयात न चला हो, यह **No batches found** दिखाता है।

## Batch कौन बनाता है

| कहाँ | आपने क्या किया | Batch लेबल | स्रोत |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | अपने **B1 Database** में लोग, groups, donations, attendance, या forms आयात किए | *Import from `<source>` `<date>`* (जैसे, *Import from Breeze 11/24/2026*) | `import` |
| [People थोक क्रियाएं](../people/bulk-editing.md) | **Set Membership Status**, **Set Marital Status**, **Set Gender**, **Set Directory Opt-Out**, या **Set Campus** | *Bulk update N people* | `bulk-update` |
| [People थोक क्रियाएं](../people/bulk-editing.md) | चुने गए लोगों को **Delete** करना | *Bulk delete N people* | `bulk-delete` |
| [People थोक क्रियाएं](../people/bulk-editing.md) | **Add to Group** | *Add N group members* | `bulk-add` |
| [People थोक क्रियाएं](../people/bulk-editing.md) | **Remove from Group** | *Remove N group members* | `bulk-remove` |

थोक **Set Custom Field** और **Add to Workflow** कोई batch नहीं बनाते, और न ही वे बदलाव जो आप एक समय में एक रिकॉर्ड पर करते हैं। वे [Audit Log](../reports/audit-log.md) में सामान्य प्रविष्टियों के रूप में दिखते हैं।

:::info
आयात तभी batch के रूप में दर्ज होता है जब आयात की शुरुआत में transfer उपकरण B1 तक पहुँच सके। यदि नहीं पहुँच सका, तो आयात फिर भी चलता है, लेकिन वह यहाँ नहीं दिखेगा और इस पेज से वापस नहीं लिया जा सकेगा।
:::

## सूची पढ़ना

हर पंक्ति में दिखता है:

- **Label** -- batch ने क्या किया, जैसा ऊपर सूचीबद्ध है।
- **Source** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add`, या `bulk-remove`।
- **Status** -- **open** जब क्रिया अब भी चल रही हो, **completed** जब वह पूरी हो गई, **undone** सफल वापसी के बाद, **partial** जब वापसी ने कुछ रिकॉर्ड बहाल किए पर कुछ छोड़े या विफल किए, या **failed**।
- **Items** -- batch ने कितने रिकॉर्ड छुए।
- **Created** -- वह तारीख और समय जब वह चला।
- **Creator** -- उस उपयोगकर्ता खाते की ID जिसने उसे चलाया।
- **Actions** -- **View Results**, और उन batches के लिए **Undo** जिनकी स्थिति **completed** है।

## Batch ने क्या बदला, यह देखना

किसी पंक्ति पर **View Results** पर क्लिक करें। **Batch Results** डायलॉग batch द्वारा लिखी गई हर audit प्रविष्टि सूचीबद्ध करता है, हर रिकॉर्ड के लिए एक पंक्ति, जिसमें **Date**, **Action** (जैसे *Person Saved* या *Group Member Deleted*), **Entity Type**, और **Entity ID** होते हैं। यदि batch ने कुछ नहीं लिखा, तो डायलॉग **No records in this batch** दिखाता है। पूरा होने पर **Close** पर क्लिक करें।

उन रिकॉर्ड में से किसी एक के पुराने और नए मान देखने के लिए, [Audit Log](../reports/audit-log.md) खोलें और मेल खाने वाली प्रविष्टि का विस्तार करें।

## Batch वापस लेना

Undo batch द्वारा छुए गए हर रिकॉर्ड को batch चलने से ठीक पहले की स्थिति में लौटा देता है: batch द्वारा बनाए गए रिकॉर्ड हटा दिए जाते हैं, जिन्हें उसने बदला उनके पहले के मान वापस मिल जाते हैं, और जिन्हें उसने हटाया था वे बहाल हो जाते हैं।

1. batch की पंक्ति पर **Undo** पर क्लिक करें। यह केवल उन batches के लिए दिया जाता है जिनकी स्थिति **completed** है, और केवल batch चलने के **30 दिनों** के भीतर।
2. चेतावनी पढ़ें: *Records modified since this batch was created will be skipped. This cannot be reversed.* फिर डायलॉग पूछता है *Undo batch "`<label>`"? This will restore affected records to their state before the batch.*
3. **Undo** पर क्लिक करें। काम होते समय बटन **Undoing...** दिखाता है; जब तक वह पूरा न हो, डायलॉग खुला रहने दें।

पूरा होने पर डायलॉग बताता है कि क्या हुआ:

- **Restored N record(s).** -- जब सब कुछ लौटाया गया तो हरे रंग में, या जब कुछ छोड़ा या विफल हुआ तो एम्बर रंग में।
- **Skipped (N)** -- वे रिकॉर्ड जिन्हें batch चलने के बाद किसी ने संपादित किया। B1 इन्हें छोड़ देता है ताकि वापसी नए बदलाव पर न लिखे। हर एक को entity type और ID के साथ सूचीबद्ध किया जाता है ताकि आप उसकी हाथ से समीक्षा कर सकें।
- **Failed (N)** -- वे रिकॉर्ड जिन्हें B1 बहाल नहीं कर सका, कारण के साथ। आम कारण हैं एक ऐसी audit प्रविष्टि जिसका विवरण रखने के लिए बहुत बड़ा था (यह *truncated snapshot* दिखाती है; Audit Log इन्हें *Details were truncated and this entry cannot be undone* के साथ चिह्नित करता है), या ऐसा रिकॉर्ड प्रकार जिसे वापस नहीं लौटाया जा सकता।

**Close** पर क्लिक करें। batch की स्थिति **undone** हो जाती है जब सब कुछ लौटाया गया हो, या **partial** जब कुछ भी छोड़ा या विफल हुआ हो। हर बहाल रिकॉर्ड को Audit Log में अपनी *undone* प्रविष्टि भी मिलती है, इसलिए वापसी स्वयं भी ट्रेस की जा सकती है।

:::warning
Undo स्वयं स्थायी है: "redo" जैसी कोई चीज़ नहीं है। पहले **View Results** से पक्का करें कि यही batch वह है जो आप चाहते हैं, और याद रखें कि batch के बाद जिस रिकॉर्ड को किसी ने छुआ है, वह बहाल होने के बजाय छोड़ दिया जाता है।
:::

:::tip
किसी बड़े आयात के गलत आने पर (डुप्लिकेट लोग, गलत membership status, गलत मैप हुआ कॉलम), यहाँ आयात batch को वापस लें, स्रोत फ़ाइल ठीक करें, और आयात फिर से चलाएँ, लोगों को हाथ से हटाने के बजाय। जो लोग अलग-अलग आयातों से दो बार आ गए हैं, उनके लिए इसके बजाय [Possible Duplicates](../people/searching-people.md#possible-duplicates) का उपयोग करें।
:::

## संबंधित लेख

- [Audit Log](../reports/audit-log.md) -- पूरा बदलाव इतिहास जिससे हर batch प्रविष्टि आती है
- [Bulk Editing People](../people/bulk-editing.md) -- वे क्रियाएं जो bulk-update, bulk-delete, bulk-add, और bulk-remove batches बनाती हैं
- [Importing Data](../people/importing-data.md) -- B1 Transfer आयात जो import batches बनाते हैं
- [Donation Batches](../donations/batches.md) -- Donations के अंतर्गत चढ़ावे के batches, जो एक अलग चीज़ हैं
