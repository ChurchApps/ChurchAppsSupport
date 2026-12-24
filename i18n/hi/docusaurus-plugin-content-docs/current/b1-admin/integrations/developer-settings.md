---
title: "API Keys, Webhooks और Connected Apps"
sidebar_label: "Developer Settings"
description: "B1 Admin Settings के Developer अनुभाग का उपयोग करके सीमित API keys बनाएँ, Slack, Discord, Mailchimp, या raw JSON connectors के साथ webhooks सेट करें, deliveries की जाँच करें, और connected apps रद्द करें।"
---

# API Keys, Webhooks & Connected Apps

<div class="article-intro">

इस अनुभाग का हर integration B1 Admin में एक ही जगह से चालू होता है: **Settings** का **Developer** अनुभाग। इसके तीन टैब आपको B भेजने वाले उपकरणों के लिए **API Keys** बनाने, B की घटनाओं को दूसरे उपकरणों तक पहुँचाने वाले **Webhooks** बनाने, और आपके चर्च तक पहुँच पाए **Connected Apps** की समीक्षा करने देते हैं। यह पेज हर टैब को फ़ील्ड-दर-फ़ील्ड समझाता है; तकनीकी payload और signature का विवरण [developer reference](/docs/developer/api) में है।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- आपके पास **Edit Church Settings** अनुमति होनी चाहिए ([Roles & Permissions](../settings/roles-permissions.md) में **Settings** > **Edit** अनुमति)। Developer अनुभाग का हर टैब, और उस पर हर कार्रवाई, यह अनुमति जाँचती है।
- जानें कि आप कौन सा integration सेट कर रहे हैं: [Integrations](./index.md) के अंतर्गत के पेज बताते हैं कि उसे API key, webhook, या दोनों में से कुछ नहीं चाहिए।

</div>

## Developer अनुभाग खोलना {#opening-the-developer-section}

1. B1 Admin में, [Jump menu](../introduction.md#getting-around-with-the-jump-menu) खोलें (ऊपर-बाएँ कोने में खोज बार), **Settings** का विस्तार करें, और **Settings** पर क्लिक करें।
2. **Configuration** सूची में **Developer** पर क्लिक करें। अनुभाग तीन pill टैब के साथ खुलता है: **API Keys**, **Webhooks**, और **Connected Apps**।

आप सीधे वहाँ भी जा सकते हैं: **/settings/developer** अनुभाग को **API Keys** टैब पर खोलता है, और **/settings/webhooks** उसे **Webhooks** टैब पर। दोनों पते Developer अनुभाग चुने हुए Settings पेज पर रीडायरेक्ट करते हैं।

## API Keys {#api-keys}

एक API key दूसरे प्रोग्राम को आपकी ओर से B में काम करने देती है। इसे [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [key के साथ Claude](./claude.md), या अपनी स्क्रिप्ट के लिए उपयोग करें।

**API Keys** टैब हर key को उसके **Name**, **Key** (`cak_` उपसर्ग, उसके बाद पहले कुछ अक्षर और एक ellipsis; पूरी key फिर कभी नहीं दिखाई जाती), **Scopes** (हर scope के लिए एक चिप), **Last Used**, और **Expires** के साथ सूचीबद्ध करता है। डैश का मतलब है कि key कभी इस्तेमाल नहीं हुई या उसकी समाप्ति नहीं है। जब आपके पास अभी कोई key नहीं है, तो कार्ड लिखता है *No API keys yet.*।

### Key बनाना {#creating-a-key}

1. **New API Key** पर क्लिक करें।
2. फ़ॉर्म भरें:
   - **Name** -- एक लेबल जो बताए कि key किसलिए है, जैसे *Zapier integration*। आवश्यक।
   - **Expires** -- एक वैकल्पिक तारीख जिसके बाद key काम करना बंद कर देती है। *कभी न समाप्त होने वाली key के लिए खाली छोड़ें।*
   - **Scopes** -- कम से कम एक चुनें। Scopes संसाधन के अनुसार समूहित हैं (**people**, **groups**, **donations**, **attendance**, **forms**, **content**, **messaging**, **roles**, **settings**, **workflows**)। एक `write` scope में मिलता `read` भी शामिल होता है। देखें [Scopes चुनना](#choosing-scopes)।
3. **Save** पर क्लिक करें। यदि नाम नहीं है या कोई scope नहीं चुना गया, तो *Name is required* या *Select at least one scope* दिखता है।
4. एक **API Key** संवाद पूरी key दिखाता है, साथ में नोट *Copy your API key now — it will not be shown again.*। **Copy** पर क्लिक करें (यह **Copied** में बदल जाता है) और key को उस उपकरण में चिपकाएँ जिसे आप जोड़ रहे हैं, फिर **Close** पर क्लिक करें।

:::warning
B1 key का केवल एक hash संग्रहीत करता है, इसलिए संवाद बंद करने के बाद उसे फिर से देखने का कोई तरीका नहीं है। यदि वह खो जाए, तो key हटाएँ और नई बनाएँ।
:::

एक key उस व्यक्ति से बंधी होती है जिसने उसे बनाया। वह उस व्यक्ति की अपनी भूमिका की अनुमति से अधिक कभी नहीं कर सकती, और scopes उसे और सीमित करते हैं। यदि बनाने वाला कोई अनुमति खो दे, तो उसकी बनाई हर key भी उसे खो देती है।

### Scopes चुनना {#choosing-scopes}

| Scope | key को अनुमति देता है... |
|---|---|
| `people:read` / `people:write` | लोगों और परिवारों को देखना / जोड़ना और संपादित करना |
| `groups:read` / `groups:write` | समूहों और समूह सदस्यों को देखना / संपादित करना |
| `donations:read` / `donations:write` | दान देखना / दर्ज करना |
| `attendance:read` / `attendance:write` | उपस्थिति, सत्र, और चेक-इन देखना / दर्ज करना |
| `forms:write` | फ़ॉर्म और उनकी सबमिशन प्रबंधित करना (कोई अलग read scope नहीं है) |
| `content:read` / `content:write` | वेबसाइट सामग्री, पंजीकरण, और स्ट्रीमिंग सेटिंग्स देखना / संपादित करना |
| `messaging:read` / `messaging:write` | संदेश पढ़ना / टेक्स्ट भी भेजना |
| `roles:read` / `roles:write` | roles देखना / संपादित करना |
| `settings:read` / `settings:write` | चर्च सेटिंग्स देखना / संपादित करना। Zapier के लिए **आवश्यक**, जो webhooks आपके लिए रजिस्टर करता है |
| `workflows:read` / `workflows:write` | [workflows](../serving/workflows.md) देखना / चलाना और संपादित करना |

हर key को केवल वही scopes दें जो उसके integration को चाहिए। केवल आपकी डायरेक्टरी पढ़ने वाली स्क्रिप्ट को `people:read` चाहिए, `settings:write` नहीं; नए लोगों पर ट्रिगर होने वाले Zap को `settings:write` के साथ `people:read` चाहिए।

### Key हटाना {#deleting-a-key}

key की पंक्ति के अंत में delete आइकन पर क्लिक करें और *Delete API key "name"? Any integration using it will stop working.* की पुष्टि करें। पहुँच तुरंत समाप्त होती है; B में कुछ और नहीं बदलता। key के लिए कोई संपादन फ़ॉर्म नहीं है -- उसके scopes या समाप्ति बदलने के लिए नई key बनाएँ और पुरानी हटाएँ।

## Webhooks {#webhooks}

एक webhook B से एक संदेश बाहर भेजता है जब भी आपकी चुनी कोई चीज़ होती है: किसी व्यक्ति को जोड़ा जाता है, कोई दान आता है, कोई फ़ॉर्म सबमिट होता है, और इसी तरह। B उसे आपके दिए URL पर पहुँचाता है, या, किसी connector के साथ, सीधे Slack, Discord, या Mailchimp में।

**Webhooks** टैब हर webhook को उसके **Name**, **URL**, **Events** की संख्या, और **Status** (**Active** या **Disabled**) के साथ सूचीबद्ध करता है। उसे खोलने के लिए एक पंक्ति पर, या उसके edit आइकन पर क्लिक करें; delete आइकन पुष्टि के बाद *Delete webhook "name"?* हटाता है। अभी कोई सेट नहीं है तो कार्ड लिखता है *No webhooks yet -- Create a webhook to notify external tools when people, groups, or households change.*।

### Webhook बनाना {#creating-a-webhook}

1. **New Webhook** पर क्लिक करें।
2. **Name** दर्ज करें, जैसे *Zapier — new members*। आवश्यक।
3. **Connector Type** चुनें। यह तय करता है कि B क्या भेजता है और उसके बाद कौन से फ़ील्ड दिखते हैं:
   - **Standard (raw JSON)** -- किसी भी HTTPS पते पर एक signed JSON संदेश। इसे अपने सर्वर के लिए, या किसी भी ऐसे automation उपकरण के लिए उपयोग करें जो incoming webhooks स्वीकार करता हो। **Payload URL** दर्ज करें।
   - **Slack** -- Slack चैनल पर पोस्ट होने वाले पढ़ने योग्य chat संदेश। चैनल का Incoming Webhook URL **Payload URL** में चिपकाएँ। देखें [Slack & Discord](./slack-discord.md)।
   - **Discord** -- Discord चैनल के Incoming Webhook URL के लिए भी यही।
   - **Mailchimp** -- कोई URL नहीं। अपनी **Mailchimp API Key** (*Mailchimp में Account > Extras > API keys के अंतर्गत मिलती है। एन्क्रिप्टेड संग्रहीत।*) और **Audience ID** (*Mailchimp में Audience > Settings > Audience name and defaults के अंतर्गत मिलती है।*) दर्ज करें। Mailchimp चुनने से वे व्यक्ति, समूह-सदस्य, और सूची-सदस्य events पहले से चुने जाते हैं जिन्हें वह सिंक कर सकता है, और बाकी छिप जाते हैं। देखें [Mailchimp](./services/mailchimp.md)।
4. **Active** चालू रखें। webhook का सेटअप रखते हुए भेजना रोकने के लिए इसे बंद करें।
5. **Events** के अंतर्गत हर वह event चेक करें जो webhook को मिलना चाहिए (कम से कम एक)। देखें [आप किन events की सदस्यता ले सकते हैं](#webhook-events)।
6. **Save** पर क्लिक करें। B फ़ॉर्म की जाँच करता है (*Name is required*, *URL is required*, *API key is required*, *Audience ID is required*, *Select at least one event*) और, **Payload URL** के लिए, वे पते अस्वीकार करता है जो `https` का उपयोग नहीं करते, `localhost` या किसी निजी नेटवर्क की ओर इशारा करते हैं, या जो resolve नहीं होते। Mailchimp के लिए, B सहेजने से पहले Mailchimp के विरुद्ध key और audience सत्यापित करता है।
7. एक **Standard**, **Slack**, या **Discord** webhook के लिए, एक **Signing Secret** संवाद एक बार दिखता है: *Copy your signing secret now — it will not be shown again. Use it to verify the X-B1-Signature header on every delivery.*। **Copy** पर क्लिक करें, secret को अपने integration के साथ संग्रहीत करें, फिर **Close** करें। Slack, Discord, और अधिकांश automation उपकरण signature को अनदेखा करते हैं, इसलिए secret की आवश्यकता तभी है जब आपका अपना कोड deliveries सत्यापित करेगा (देखें [signatures सत्यापित करना](/docs/developer/api/webhooks#verifying-signatures))। Mailchimp webhooks में कोई secret नहीं होता।

:::info
Zapier जब आप एक Zap चालू करते हैं तो यहाँ अपने webhooks बनाता है (*Zapier — person.created* जैसे नाम से) और जब आप उसे बंद करते हैं तो उन्हें हटाता है। आपको उन्हें हाथ से जोड़ने की ज़रूरत नहीं है, पर वे इस सूची में दिखते हैं और आप उनकी deliveries किसी भी दूसरे की तरह जाँच सकते हैं।
:::

### आप किन events की सदस्यता ले सकते हैं {#webhook-events}

Events उस रिकॉर्ड के अनुसार समूहित हैं जिसका वे वर्णन करते हैं:

| समूह | Events |
|---|---|
| लोग | `person.created`, `person.updated`, `person.destroyed` |
| समूह | `group.created`, `group.updated`, `group.destroyed` |
| समूह सदस्य | `group.member.added`, `group.member.removed`, `group.member.requested` (कोई समूह में शामिल होना चाहता है) |
| परिवार | `household.created`, `household.updated`, `household.destroyed` |
| दान | `donation.created`, `donation.updated`, `donation.completed` (एक लंबित उपहार साफ़ होता है), `donation.refunded` |
| आवर्ती उपहार | `subscription.created`, `subscription.cancelled` |
| उपस्थिति | `attendance.recorded`, `attendance.checkout` |
| सत्र | `session.created` |
| फ़ॉर्म | `form.submission.created` |
| कैलेंडर इवेंट | `event.created`, `event.updated`, `event.destroyed` |
| पंजीकरण | `registration.created`, `registration.cancelled` |
| सहेजी गई सूचियाँ | `list.member.added`, `list.member.removed` |

एक **Mailchimp** webhook केवल व्यक्ति, समूह-सदस्य, और सूची-सदस्य events उपयोग कर सकता है। हर payload में क्या है, इसके लिए [webhook developer reference](/docs/developer/api/webhooks#event-catalog) देखें।

### परीक्षण, Secrets, और Deliveries {#testing-secrets-and-deliveries}

किसी मौजूदा webhook को खोलने पर events के नीचे दो अतिरिक्त बटन और फ़ॉर्म के नीचे एक **Recent Deliveries** सूची दिखती है:

- **Send Test Event** (काम होते समय बटन **Sending…** दिखाता है) -- आपके चुने पहले event के लिए एक नमूना payload भेजता है, webhook के असली पते, फ़ॉर्मेट और signature का उपयोग करते हुए, और परिणाम को **Recent Deliveries** में जोड़ता है ताकि आप response देख सकें। **Mailchimp** webhook के लिए परीक्षण इसके बजाय आपकी key और audience को Mailchimp के विरुद्ध जाँचता है (ताकि आपकी audience में कोई नकली subscriber न लिखा जाए) और कोई पंक्ति नहीं जोड़ता।
- **Regenerate Secret** (Mailchimp के लिए नहीं दिखता) -- *Regenerate the signing secret? The current secret stops working immediately.* की पुष्टि के बाद, एक नया **Signing Secret** संवाद बदला हुआ secret एक बार दिखाता है। अपना integration तुरंत अपडेट करें।
- **Recent Deliveries** -- आखिरी 50 deliveries, उनके **Event**, **Status**, **Attempts**, **Response** (आपके endpoint ने जो HTTP status code लौटाया, या डैश), और **Date** के साथ। जब तक कुछ भेजा नहीं गया, यह लिखता है *No deliveries yet.*। किसी पंक्ति पर क्लिक करके **Delivery Detail** खोलें, जो ठीक वह **Payload** दिखाता है जो B ने भेजा, और वह **Response Body** जो वापस मिला। किसी पंक्ति पर **Redeliver** क्लिक करें ताकि वही payload फिर कतार में लगे, जैसे अपने endpoint को ठीक करने के बाद।

Delivery statuses:

| Status | मतलब |
|---|---|
| **pending** | कतार में; एक पृष्ठभूमि worker उसे लगभग एक मिनट में भेजता है |
| **succeeded** | आपके endpoint ने 2xx status से जवाब दिया |
| **failed** | आखिरी प्रयास को 2xx नहीं मिला (या 10 सेकंड बाद timeout हुआ); B बढ़ते अंतराल के साथ फिर से प्रयास करेगा, एक मिनट से लेकर कुछ दिन दूर तक |
| **exhausted** | हर प्रयास विफल हुआ, या delivery भेजे जाने से पहले webhook बंद हो गया; B ने इस delivery को छोड़ दिया है |

:::warning
लगातार तीन exhausted deliveries webhook को अपने-आप **Disabled** में बदल देती हैं, ताकि टूटा हुआ endpoint हमेशा के लिए विफल न होता रहे। endpoint ठीक करें, webhook खोलें, **Active** फिर से चालू करें, और सहेजें। कोई भी सफल delivery विफलता की गिनती रीसेट कर देती है।
:::

### Webhook संपादित करना या हटाना {#editing-or-deleting-a-webhook}

webhook खोलें, कोई भी फ़ील्ड बदलें (**Connector Type** या चुने हुए events सहित), और **Save** पर क्लिक करें। उसे हटाने के लिए फ़ॉर्म पर **Delete**, या सूची में delete आइकन पर क्लिक करें; deliveries तुरंत रुक जाती हैं। Zapier द्वारा बनाए गए webhook को हटाने से वह Zap तब तक टूटा रहेगा जब तक आप उसे बंद करके फिर चालू नहीं करते।

## Connected Apps {#connected-apps}

**Connected Apps** टैब उन apps को सूचीबद्ध करता है जिनमें आपने अपने B खाते से साइन इन किया है, जैसे [Claude](./claude.md) जो अपने B connector के माध्यम से जुड़ा है। हर पंक्ति **Application** का नाम, साइन इन करते समय आपने जो **Scopes** स्वीकृत किए थे, वह कब **Authorized** हुआ, और उसकी पहुँच कब **Expires** होती है, दिखाती है। समाप्त कनेक्शन अपने-आप सूची से हट जाते हैं; जब तक कोई app जुड़ता नहीं, टैब लिखता है *No apps have been authorized yet.*।

किसी app की पहुँच बंद करने के लिए **Revoke** पर क्लिक करें और *Revoke access for "name"?* की पुष्टि करें। app अपने अगले अनुरोध पर काम करना बंद कर देता है; उसे फिर इस्तेमाल करने के लिए आप app से B में एक बार फिर साइन इन करते हैं।

:::tip
Connected Apps केवल उन apps को सूचीबद्ध करता है जो आपके खाते से साइन इन हुए। जिस app को आपने **API key** दी है, वह यहाँ सूचीबद्ध नहीं है -- उसकी key **API Keys** टैब पर हटाएँ।
:::

## संबंधित लेख

- [Integrations](./index.md) -- कौन सा integration key, webhook, या दोनों में से कुछ नहीं चाहता
- [Slack & Discord](./slack-discord.md) -- Slack या Discord connector webhook के माध्यम से chat सूचनाएँ
- [Mailchimp](./services/mailchimp.md) -- Mailchimp connector के माध्यम से audience सिंक
- [Zapier](./zapier.md) -- एक automation platform जो API key उपयोग करता है और आपके लिए webhooks रजिस्टर करता है
- [Roles & Permissions](../settings/roles-permissions.md) -- Edit Church Settings अनुमति देना
- [API Keys](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks), और [Connected Apps & OAuth](/docs/developer/api/connected-apps) -- payloads, headers, signatures, और इन टैबों के पीछे के REST endpoints के लिए developer reference
