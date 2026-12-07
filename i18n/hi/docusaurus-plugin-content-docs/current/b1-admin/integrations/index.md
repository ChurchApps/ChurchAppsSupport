---
title: "Integrations"
description: "B1 Admin को Slack, Discord, Zapier, Mailchimp, और Claude व ChatGPT जैसे AI सहायकों से जोड़ें, हर एक के लिए सेटअप चरण और आवश्यक API key scopes के साथ।"
---

# Integrations

<div class="article-intro">

B1 आपकी टीम के पहले से उपयोग किए जा रहे उपकरणों से जुड़ता है। staff सूचनाओं के लिए Slack या Discord जोड़ें, Zapier में workflows स्वचालित करें, या AI सहायक जैसे Claude से अपने चर्च के डेटा के बारे में पूछें — बिना अलग integration platform के पैसे दिए और बिना ChurchApps द्वारा कुछ अतिरिक्त होस्ट किए। हर integration तीसरे पक्ष के अपने infrastructure पर चलता है और B1 के webhooks या REST API के माध्यम से आपके चर्च से बात करता है।

</div>

## प्रशिक्षण वीडियो {#training-video}

<YouTube id="wT3C-lFCxMc" title="B1 में Integrations जोड़ना" next="What Is B1.church?" nextUrl="/docs/b1-admin/introduction" />

## क्या उपलब्ध है {#whats-available}

| Integration | यह क्या करता है | दिशा | सेटअप में लगने वाला प्रयास |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Slack channel में पढ़ने योग्य सूचनाएँ (नए लोग, donations, sign-ups, …) पोस्ट करता है | B1 → Slack | 2 मिनट |
| **[Discord](./slack-discord.md)** | वही, Discord channel में | B1 → Discord | 2 मिनट |
| **[Zapier](./zapier.md)** | Zapier के 7,000+ ऐप्स में से किसी में भी B1 events को triggers और B1 actions के रूप में उपयोग करें | दोनों | प्रति Zap 5–10 मिनट |
| **[Claude](./claude.md)** | Anthropic के Claude से अपने चर्च के डेटा के बारे में पूछें, आपकी अनुमतियों के दायरे में — आज़माना मुफ़्त है, अनुशंसित | दोनों | 3 मिनट से कम |
| **[ChatGPT](./chatgpt.md)** | OpenAI के ChatGPT के साथ वही विचार (भुगतान वाला ChatGPT plan चाहिए) | दोनों | 10 मिनट |
| **[Mailchimp](./services/mailchimp.md)** | अपने लोगों, groups, और सहेजी गई सूचियों के साथ Mailchimp audience को सिंक रखें — B1 में अंतर्निहित | B1 → Mailchimp | 5 मिनट |
| **[अपनी वेबसाइट पर एम्बेड करें](../website/embedding.md)** | अपनी किसी दूसरी होस्ट की गई वेबसाइट के अंदर अपना B1 giving फ़ॉर्म, कोई फ़ॉर्म, या कैलेंडर दिखाएं | B1 → आपकी वेबसाइट | 5 मिनट |
| **[जुड़ी हुई सेवाएँ](./services/index.md)** | Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message के लिए चुनी हुई विधियाँ | अलग-अलग | प्रत्येक के लिए 5–10 मिनट |

## कैसे चुनें {#how-to-pick}

- **बस chat में एक सूचना चाहिए?** **Slack** या **Discord** का उपयोग करें — किसी तीसरे पक्ष के account की ज़रूरत नहीं, संभालने के लिए कोई Zap नहीं। पूरी तरह B1Admin के अंदर कॉन्फ़िगर होता है।
- **ऐप्स के बीच कुछ स्वचालित करना चाहते हैं** (जैसे "जब कोई दान करे, तो उसे मेरी Mailchimp सूची और Slack #donations में जोड़ो")? **Zapier** का उपयोग करें।
- **एक बार का डेटा निकालना चाहिए?** B1 के अंतर्निहित CSV निर्यात का उपयोग करें। People पेज पर **Export** बटन आपकी directory या किसी भी खोज को डाउनलोड करता है, और Settings में **Import/Export** आपके चर्च का सारा डेटा डाउनलोड करता है। देखें [Exporting Data](../people/exporting-data.md)। जो रिपोर्ट निर्धारित समय पर अपने-आप ताज़ा होनी चाहिए, उसके लिए किसी script से [API key](../../developer/api/api-keys.md) के साथ [REST API](../../developer/api/index.md) को call करवाएं।
- **सरल भाषा में सवाल पूछना चाहते हैं** ("पिछले रविवार कितने पहली बार आने वाले मेहमान थे?", "इस महीने की giving का सारांश दो")? **[Claude](./claude.md)** से शुरू करें — आज़माना मुफ़्त है और 3 मिनट से कम में सेट हो जाता है। **[ChatGPT](./chatgpt.md)** भी भुगतान वाले plan के साथ काम करता है। Claude अपने B1 account से साइन इन करके जुड़ता है; ChatGPT B1 API key का उपयोग करता है।
- **अपनी खुद की custom integration बना रहे हैं?** ऊपर में से कोई नहीं — [API key](/docs/developer/api/api-keys) के साथ सीधे [REST API](/docs/developer/api) से बात करें, या अपने नियंत्रण वाले server को [webhooks](/docs/developer/api/webhooks) की सदस्यता दें।

## इनमें क्या समान है {#what-they-have-in-common}

सब कुछ B1Admin में **Settings → Developer** के अंतर्गत सेट होता है, जिसमें तीन tabs हैं: **API Keys**, **Webhooks**, और **Connected Apps**। [Developer Settings](./developer-settings.md) में उन tabs का हर फ़ील्ड समझाया गया है, जिसमें webhook event सूची, delivery log, और API key scopes शामिल हैं।

- **Slack, Discord, और Mailchimp** वे webhooks हैं जिन्हें आप **Webhooks** tab पर खुद बनाते हैं (मेल खाता **Connector Type** चुनें)। इन्हें API key की ज़रूरत नहीं होती।
- **Claude** (अपने B1 account से साइन इन करके) **Connected Apps** tab पर दिखता है, जहाँ आप उसे रद्द कर सकते हैं।
- **Zapier, ChatGPT, और key वाला Claude** एक **B1 API key** से प्रमाणित होते हैं, जो **API Keys** tab पर बनती है। key:

  - उस व्यक्ति से बंधी होती है जिसने उसे बनाया और उस व्यक्ति की अनुमतियाँ लेती है
  - **scopes** से सीमित की जा सकती है। उदाहरण के लिए, केवल आपकी directory पढ़ने वाली script को `people:read` चाहिए, `settings:write` नहीं
  - किसी भी समय हटाई जा सकती है, जिससे integration की पहुँच तुरंत रुक जाती है और कुछ और प्रभावित नहीं होता

Zapier भी Zap चालू होने पर आपकी ओर से एक [webhook](/docs/developer/api/webhooks) रजिस्टर करता है, और Zap बंद होने पर उसे हटा देता है, इसलिए webhook URL आपको खुद प्रबंधित नहीं करना होता।

:::tip
Zapier के webhooks अपने-आप रजिस्टर करने के लिए, API key में **`settings:write`** scope (साथ ही integration जो भी छूता है उसके resource scopes) होना चाहिए। Zapier कनेक्ट करते समय key को B1 की webhook सूची से भी मिलाता है, इसलिए `settings:write` के बिना key कनेक्शन परीक्षण में विफल होती है, भले ही आपके Zaps केवल B1 actions उपयोग करते हों।
:::

## लागत {#cost}

ChurchApps मुफ़्त और open-source है। Slack/Discord, [`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk), और आधिकारिक Zapier app भी हमारी ओर से मुफ़्त हैं। तीसरे पक्ष अपने platforms के लिए शुल्क ले सकते हैं (Zapier में उदार मुफ़्त स्तर है; इस उद्देश्य के लिए Slack और Discord मुफ़्त हैं)।

## अपना खुद का बनाना {#building-your-own}

अगर ऊपर का कोई भी विकल्प फ़िट नहीं बैठता, तो B1 का हर सतह खुला है:

- **[REST API](/docs/developer/api)** — `Authorization: Bearer cak_…` header के साथ किसी भी भाषा से B1 को call करें
- **[Webhooks](/docs/developer/api/webhooks)** — एक सार्वजनिक HTTPS endpoint को एक या अधिक event प्रकारों की सदस्यता दें और हस्ताक्षरित JSON payloads प्राप्त करें
- **[OAuth + Connected Apps](/docs/developer/api/connected-apps)** — अगर आप एक SaaS उत्पाद बना रहे हैं जिसे कई चर्च उपयोग करते हैं

## अगले चरण {#next-steps}

- [Developer Settings](./developer-settings.md) — API Keys, Webhooks, और Connected Apps tabs, फ़ील्ड दर फ़ील्ड
- [Slack & Discord](./slack-discord.md) — chat सूचनाएँ पोस्ट करें
- [Zapier](./zapier.md) — 7,000+ ऐप्स से जुड़ें
- [Claude](./claude.md) — Anthropic के Claude से अपने चर्च के डेटा के बारे में पूछें
- [ChatGPT](./chatgpt.md) — OpenAI के ChatGPT से अपने चर्च के डेटा के बारे में पूछें
- [जुड़ी हुई सेवाएँ](./services/index.md) — सेवा-विशिष्ट विधियाँ (Mailchimp, Donorbox, Clearstream, …)
