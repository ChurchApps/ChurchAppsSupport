---
title: "Zapier"
description: "नए लोगों, donations, और group members पर Zaps शुरू करने के लिए Zapier को B1 Admin से जोड़ें, और बिना कोडिंग के B1 में रिकॉर्ड वापस लिखें।"
---

# Zapier

<div class="article-intro">

Zapier पर आधिकारिक B1.church ऐप एक Zap को आपके चर्च की घटनाओं (नया व्यक्ति, नया donation, नया group member, …) पर प्रतिक्रिया देने देता है और B1 में रिकॉर्ड वापस लिखता है। कोई कोडिंग नहीं, कोई बुनियादी ढाँचा नहीं — आप इसे Zapier के drag-and-drop editor में वायर करते हैं, एक API key चिपकाते हैं, और Zap चालू कर देते हैं।

</div>

:::caution Zapier की स्वीकृति की प्रतीक्षा
B1.church ऐप बनकर काम कर रहा है, पर Zap editor की app directory में सार्वजनिक रूप से दिखने से पहले वह अब भी Zapier की समीक्षा की प्रतीक्षा में है। स्वीकृति तक केवल आमंत्रित accounts इसका उपयोग कर सकते हैं। नीचे का सब कुछ बताता है कि स्वीकृति के बाद यह कैसे काम करेगा।
:::

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- एक [Zapier](https://zapier.com) account (मुफ़्त स्तर कुछ Zaps के लिए काफ़ी है)
- B1Admin में **Edit Settings** अनुमति वाला एक चर्च admin (आप एक API key बनाएँगे)
- इसका विचार कि आप क्या करना चाहते हैं — जैसे "जब B1 में कोई व्यक्ति जुड़े, तो उसे मेरी Mailchimp सूची में जोड़ो"

</div>

## Triggers, Actions, और Searches {#triggers-actions-and-searches}

### Triggers {#triggers}

हर B1 [webhook event](../../developer/api/webhooks.md#event-catalog) के लिए एक trigger है, कुल 25। हर trigger को **`settings:write`** scope चाहिए, क्योंकि Zap चालू करने पर उसके लिए एक webhook रजिस्टर होता है। आखिरी कॉलम वह अतिरिक्त scope है जिससे Zapier trigger परखते समय आपके चर्च से असली रिकॉर्ड लोड कर सकता है। उस scope के बिना, या जहां कॉलम में *sample only* लिखा है, परीक्षण एक अंतर्निहित नमूने से होता है और trigger फिर भी काम करता है।

| Trigger | B1 event | कब फ़ायर होता है | असली परीक्षण रिकॉर्ड के लिए scope |
|---|---|---|---|
| New Person | `person.created` | कोई व्यक्ति जोड़ा जाता है | `people:read` |
| Updated Person | `person.updated` | किसी व्यक्ति का रिकॉर्ड बदला जाता है | `people:read` |
| Deleted Person | `person.destroyed` | कोई व्यक्ति हटाया या गुमनाम किया जाता है | केवल नमूना |
| New Group | `group.created` | कोई group बनाया जाता है | ज़रूरत नहीं |
| Updated Group | `group.updated` | किसी group की सेटिंग बदली जाती है | ज़रूरत नहीं |
| Deleted Group | `group.destroyed` | कोई group हटाया जाता है | केवल नमूना |
| New Group Member | `group.member.added` | कोई व्यक्ति किसी group में जोड़ा जाता है | `groups:read` |
| Removed Group Member | `group.member.removed` | कोई व्यक्ति किसी group से हटाया जाता है | केवल नमूना |
| New Group Join Request | `group.member.requested` | कोई व्यक्ति ऐसे group में शामिल होने का अनुरोध करता है जिसके लिए स्वीकृति चाहिए | केवल नमूना |
| New Household | `household.created` | कोई household बनाया जाता है | `people:read` |
| Updated Household | `household.updated` | किसी household को संपादित किया जाता है | `people:read` |
| Deleted Household | `household.destroyed` | कोई household हटाया जाता है | केवल नमूना |
| New Donation | `donation.created` | कोई उपहार दर्ज होता है, हाथ से प्रविष्टि या ऑनलाइन giving द्वारा | `donations:read` |
| Updated Donation | `donation.updated` | किसी मौजूदा donation को संपादित किया जाता है | `donations:read` |
| New Attendance Record | `attendance.recorded` | किसी व्यक्ति की उपस्थिति check-in से या उसे present चिह्नित करके दर्ज होती है | केवल नमूना |
| New Attendance Checkout | `attendance.checkout` | किसी व्यक्ति को किसी सेवा या कक्षा से checkout किया जाता है | केवल नमूना |
| New Attendance Session | `session.created` | कोई attendance session (किसी तारीख को group या सेवा की बैठक) बनाया जाता है | केवल नमूना |
| New Form Submission | `form.submission.created` | कोई फ़ॉर्म सबमिट होता है | `forms:write` |
| New Event | `event.created` | कोई calendar इवेंट बनाया जाता है | केवल नमूना |
| Updated Event | `event.updated` | किसी calendar इवेंट को बदला जाता है | केवल नमूना |
| Deleted Event | `event.destroyed` | किसी calendar इवेंट को हटाया जाता है | केवल नमूना |
| New Registration | `registration.created` | कोई व्यक्ति किसी इवेंट के लिए पंजीकरण करता है | केवल नमूना |
| Cancelled Registration | `registration.cancelled` | किसी इवेंट का पंजीकरण रद्द होता है | केवल नमूना |
| New List Member | `list.member.added` | रात का refresh किसी व्यक्ति को सहेजी गई सूची में जोड़ता है | केवल नमूना |
| Removed List Member | `list.member.removed` | रात का refresh किसी व्यक्ति को सहेजी गई सूची से हटाता है | केवल नमूना |

इनमें से दो अपने नाम से अलग तरह से काम करते हैं:

- **New Donation** एक बार फ़ायर होता है, जब उपहार पहली बार दर्ज होता है। जब कोई लंबित उपहार (जैसे बैंक ट्रांसफ़र जो अब भी निपट रहा है) बाद में पूरा होता है, तब यह दोबारा फ़ायर नहीं होता।
- **New List Member** और **Removed List Member** केवल उस [सहेजी गई सूची](../people/lists.md#nightly-refresh) के लिए फ़ायर होते हैं जिसमें **Refresh nightly** चेक है, और वे रात के उस refresh के दौरान फ़ायर होते हैं, न कि जब कोई व्यक्ति मेल खाना शुरू या बंद करता है उस क्षण।

### Actions {#actions}

| Action | यह क्या करता है | Scope |
|---|---|---|
| Create Person | पहले नाम, अंतिम नाम, और वैकल्पिक email व मोबाइल फ़ोन से नया व्यक्ति जोड़ता है | `people:write` |
| Update Person | किसी व्यक्ति का पहला नाम, अंतिम नाम, email, मोबाइल फ़ोन, या membership status बदलता है। जो फ़ील्ड आप खाली छोड़ते हैं वे अपना मौजूदा मान रखते हैं | `people:write` |
| Add Donation | एक donation दर्ज करता है, वैकल्पिक fund के साथ। गुमनाम उपहार के लिए **Person** खाली छोड़ें | `donations:write` |
| Add Group Member | किसी व्यक्ति को group में जोड़ता है | `groups:write` |
| Remove Group Member | किसी व्यक्ति को group से हटाता है। यदि वे group में नहीं हैं तो Zap विफल होता है | `groups:write` |
| Find Person | id, email, या नाम से व्यक्ति खोजता है। यदि कोई मेल नहीं खाता तो Zap विफल होता है | `people:read` |

ऐप में किसी व्यक्ति को सहेजी गई सूची में जोड़ने, household बनाने, या attendance दर्ज करने का कोई action नहीं है।

### Searches {#searches}

| Search | यह क्या करता है | Scope |
|---|---|---|
| Find Person | id, email, या नाम से व्यक्ति खोजता है | `people:read` |
| Find Group | group को उसके सटीक नाम से खोजता है, बड़े-छोटे अक्षरों को अनदेखा करते हुए | ज़रूरत नहीं |
| Find or Create Person | Find Person चलाता है और यदि कोई मेल नहीं खाता तो व्यक्ति बनाता है | `people:write` |

**Find Person** आपके भरे हुए id, email, और नाम में से पहला उपयोग करता है। email को पूरे पते से मेल खाना चाहिए (अक्षरों के बड़े-छोटे होने को छोड़कर), जबकि नाम किसी नाम के हिस्से से मेल खा सकता है; जब कई लोग नाम से मेल खाते हैं, तो अंतिम नाम के अनुसार पहला व्यक्ति लिया जाता है। यह search और action दोनों के रूप में मौजूद है। search कोई मेल न होने पर कुछ नहीं लौटाता, और action Zap को त्रुटि के साथ रोक देता है। जब B1 में अभी न मौजूद व्यक्ति को जोड़ना हो, तो **Find or Create Person** उपयोग करें।

इन्हें Zapier के 7,000+ समर्थित ऐप्स में से किसी के भी साथ स्वतंत्र रूप से जोड़ा जा सकता है।

## सेटअप {#setup}

### 1. B1 API key बनाएँ {#1-create-a-b1-api-key}

1. B1Admin में **Settings → Developer → API Keys** पर जाएँ।
2. **New API Key** पर क्लिक करें, उसे "Zapier" जैसा नाम दें, और Zap को जिन scopes की ज़रूरत है उन्हें चुनें।
3. **ज़रूरी:** हमेशा **`settings:write`** scope शामिल करें। जब आप connect करते हैं तो Zapier key को B1 की webhook सूची से मिलाता है, और जब Zap चालू होता है तो B1 triggers आपकी ओर से एक webhook रजिस्टर करते हैं — दोनों को `settings:write` चाहिए। इसके बिना key connection test में विफल होती है, भले ही आपके Zaps केवल B1 actions इस्तेमाल करें।
4. अपने triggers, actions, और searches को ज़रूरी scopes भी दें। ऊपर की तालिकाएँ उन्हें सूचीबद्ध करती हैं। उदाहरण के लिए, Add Donation को `donations:write` चाहिए और Create Person को `people:write`।
5. सेव करें। पूरी `cak_…` key **एक बार** दिखाई जाती है — उसे कॉपी करें।

### 2. Zapier को B1 से जोड़ें {#2-connect-zapier-to-b1}

1. Zapier में एक नया Zap बनाएँ।
2. जब आप पहली बार कोई B1 trigger या action चुनते हैं, तो Zapier **Sign in to B1.church** के लिए पूछता है।
3. चरण 1 की key **API Key** में चिपकाएँ (**API URL** खाली छोड़ें) और **Yes, Continue** पर क्लिक करें। Zapier उसे आपके चर्च के विरुद्ध सत्यापित करता है।

connection Zapier में सहेजा जाता है और आपके account के हर Zap द्वारा दोबारा उपयोग होता है।

### 3. Zap बनाएँ {#3-build-the-zap}

एक trigger चुनें, फिर एक या अधिक action चरण जोड़ें। नीचे उदाहरण हैं।

## सामान्य रेसिपी {#common-recipes}

### नए B1 लोगों को Mailchimp में जोड़ें {#add-new-b1-people-to-mailchimp}

- **Trigger** — B1: New Person
- **Action** — Mailchimp: Add/Update Subscriber। B1 के `name__first`, `name__last`, `contactInfo__email` को Mailchimp के First Name / Last Name / Email फ़ील्ड्स में map करें।

### Slack channel पर donations को उस अंतर्निहित connector से समृद्ध कार्ड के साथ पोस्ट करें {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Trigger** — B1: New Donation
- **Action** — Slack: Send Channel Message। कोई भी लेआउट बनाएँ — buttons, attachments, आदि — जो [Slack connector](./slack-discord.md) नहीं कर सकता।

### नए group members को Google Group में जोड़ें {#add-new-group-members-to-a-google-group}

- **Trigger** — B1: New Group Member
- **Action** — Zapier द्वारा Filter: केवल तभी आगे बढ़ें जब trigger का `groupId` वही B1 group हो जिसकी आपको परवाह है
- **Action** — B1: Find Person (email लाने के लिए trigger के `personId` का उपयोग करें)
- **Action** — Google Groups: Add Member

### form submissions को project tracker पर भेजें {#forward-form-submissions-to-a-project-tracker}

- **Trigger** — B1: New Form Submission
- **Action** — Notion / Linear / Asana / Trello: page / issue / task बनाएँ

## Triggers पर्दे के पीछे कैसे काम करते हैं {#how-triggers-work-under-the-hood}

Triggers **REST hooks** हैं, polling नहीं — Zapier हर 15 मिनट में B1 को ping नहीं करता। जब आप Zap चालू करते हैं, तो Zapier B1 से एक निजी Zapier URL की ओर इशारा करता webhook रजिस्टर करने को कहता है; जब event फ़ायर होता है, तो B1 envelope को Zapier पर POST करता है और आपका Zap **कुछ ही सेकंड में** शुरू हो जाता है। Zap बंद करें और Zapier B1 से webhook हटाने को कहता है — कोई अनाथ subscriptions नहीं।

इसका मतलब है कि trigger केवल वे events फ़ायर करता है जो Zap चालू होने **के बाद** होते हैं। कोई backfill नहीं — Zap चालू करने से कल के donations फिर से नहीं चलते।

## सीमाएँ और नोट्स {#limits--notes}

- **एक ही trigger वाले कई Zaps** हर एक अपना B1 webhook रजिस्टर करते हैं — कोई टकराव नहीं, पर अगर आप **Settings → Developer → Webhooks** देख रहे हैं और सोचते हैं कि तीन एक जैसी `Zapier — donation.created` पंक्तियाँ क्यों हैं, तो यह जानना उपयोगी है।
- **Zap setup में परीक्षण डेटा।** Zap बनाते समय Zapier फ़ील्ड्स map करने के लिए नमूना डेटा माँगता है। लोगों, groups, group members, households, donations, और form submissions के लिए यह आपके चर्च से हाल के रिकॉर्ड खींचता है, बशर्ते key में trigger तालिका में दिखाया read scope हो। हर दूसरे trigger के लिए, और जब key में वह scope न हो, तब यह एक अंतर्निहित नमूना उपयोग करता है।
- **Action विफलताएँ Zapier के task इतिहास में Zap त्रुटियों के रूप में दिखती हैं।** आम कारण: सही scope के बिना API key (जैसे "Add Donation" action को `donations:write` चाहिए)। सही scopes के साथ key फिर से बनाएँ और Zapier में फिर से जोड़ें।
- **बाहरी API call कोटा** — action से हर B1 API call आपके Zapier task कोटा में गिना जाता है, B1 की ओर किसी चीज़ में नहीं।

## समस्या निवारण {#troubleshooting}

- **connect करते समय "Authentication failed"** — API key गलत है, हटा दी गई है, या उसमें `settings:write` नहीं है। B1Admin में `settings:write` और Zap जिन resource scopes को छूता है उनके साथ नई key बनाएँ (मौजूदा key के scopes सीधे नहीं बदले जा सकते), फिर connection अपडेट करें।
- **Trigger कभी फ़ायर नहीं होता** — पुष्टि करें कि webhook वास्तव में रजिस्टर हुआ: B1Admin में **Settings → Developer → Webhooks** में अब "Zapier — &lt;event&gt;" नाम की पंक्ति दिखनी चाहिए। अगर वह नहीं है, तो शायद Zap चालू करते समय API key में `settings:write` नहीं था। key ठीक करें, Zap बंद करें और फिर चालू करें।
- **Trigger दो बार फ़ायर होता है** — अगर acknowledgement खो गया तो Zapier कभी-कभी फिर से भेजता है। सख्त deduplication चाहिए तो किसी अनोखी id (जैसे व्यक्ति की `id`) पर "Filter by Zapier" चरण का उपयोग करें।

## यह भी देखें {#see-also}

- [Slack & Discord](./slack-discord.md) — Zapier के बिना सरल chat सूचनाएँ
- [Webhooks (developer reference)](/docs/developer/api/webhooks)
