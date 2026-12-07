---
title: "Mga Integration"
description: "Ikonekta ang B1 Admin sa Slack, Discord, Zapier, Mailchimp, at mga AI assistant gaya ng Claude at ChatGPT, kasama ang mga hakbang sa setup at ang mga API key scope na kailangan ng bawat isa."
---

# Mga Integration

<div class="article-intro">

Nakakabit ang B1 sa mga tool na ginagamit na ng iyong team. Ikonekta ang Slack o Discord para sa mga notification ng staff, i-automate ang mga workflow sa Zapier, o magtanong ng tungkol sa datos ng iyong simbahan sa isang AI assistant gaya ng Claude -- nang hindi nagbabayad para sa hiwalay na integration platform at nang hindi nagho-host ang ChurchApps ng anumang dagdag. Tumatakbo ang bawat integration sa sariling imprastraktura ng third party at nakikipag-usap sa iyong simbahan sa pamamagitan ng mga webhook o REST API ng B1.

</div>

## Training Video {#training-video}

<YouTube id="wT3C-lFCxMc" title="Pagkonekta ng mga Integration sa B1" next="Ano ang B1.church?" nextUrl="/docs/b1-admin/introduction" />

## Ano ang Available {#whats-available}

| Integration | Ano ang ginagawa nito | Direksyon | Pagsisikap sa setup |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Nagpo-post ng nababasang notification (mga bagong tao, donasyon, sign-up, …) sa isang Slack channel | B1 → Slack | 2 minuto |
| **[Discord](./slack-discord.md)** | Pareho, sa isang Discord channel | B1 → Discord | 2 minuto |
| **[Zapier](./zapier.md)** | Gamitin ang mga event ng B1 bilang trigger at mga aksyon ng B1 sa alinmang 7,000+ app ng Zapier | Pareho | 5–10 min kada Zap |
| **[Claude](./claude.md)** | Magtanong sa Claude ng Anthropic tungkol sa datos ng iyong simbahan, nakabatay sa iyong mga pahintulot — libre subukan, inirerekomenda | Pareho | Wala pang 3 minuto |
| **[ChatGPT](./chatgpt.md)** | Parehong ideya gamit ang ChatGPT ng OpenAI (kailangan ng bayad na ChatGPT plan) | Pareho | 10 minuto |
| **[Mailchimp](./services/mailchimp.md)** | Panatilihing naka-sync ang isang Mailchimp audience sa iyong mga tao, grupo, at naka-save na listahan — built-in sa B1 | B1 → Mailchimp | 5 minuto |
| **[Embed sa iyong website](../website/embedding.md)** | Ipakita ang iyong B1 giving form, isang form, o isang calendar sa loob ng website na hino-host mo sa ibang lugar | B1 → iyong website | 5 minuto |
| **[Mga konektadong serbisyo](./services/index.md)** | Mga piniling recipe para sa Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message | Iba-iba | 5–10 min bawat isa |

## Paano Pumili {#how-to-pick}

- **Gusto mo lang ng notification sa chat?** Gamitin ang **Slack** o **Discord** — walang third-party account, walang Zap na kailangang alagaan. Naka-configure nang buo sa loob ng B1Admin.
- **Gusto mong i-automate ang isang bagay sa iba't ibang app** (hal. "kapag may nagbigay, idagdag siya sa aking Mailchimp list at sa Slack #donations")? Gamitin ang **Zapier**.
- **Kailangan mo ng isahang pagkuha ng datos?** Gamitin ang mga built-in na CSV export ng B1. Dina-download ng button na **Export** sa pahina ng People ang iyong directory o anumang search, at dina-download ng **Import/Export** sa Settings ang lahat ng datos ng iyong simbahan. Tingnan ang [Pag-export ng Datos](../people/exporting-data.md). Para sa ulat na kailangang mag-refresh ayon sa iskedyul, ipatawag sa isang script ang [REST API](../../developer/api/index.md) gamit ang isang [API key](../../developer/api/api-keys.md).
- **Gusto mong magtanong sa simpleng wika** ("ilan ang first-time visitor noong nakaraang Linggo?", "ibuod ang giving ngayong buwan")? Magsimula sa **[Claude](./claude.md)** — libre itong subukan at natatapos ang setup sa wala pang 3 minuto. Gumagana rin ang **[ChatGPT](./chatgpt.md)** kung may bayad na plan. Kumokonekta ang Claude sa pamamagitan ng pag-sign in gamit ang iyong B1 account; gumagamit ang ChatGPT ng B1 API key.
- **Gumagawa ka ng sarili mong custom na integration?** Wala sa mga nasa itaas — direktang makipag-usap sa [REST API](/docs/developer/api) gamit ang isang [API key](/docs/developer/api/api-keys), o mag-subscribe ng server na kontrolado mo sa [webhooks](/docs/developer/api/webhooks).

## Ano ang Pare-pareho ng Lahat {#what-they-have-in-common}

Lahat ay naka-set up sa B1Admin sa ilalim ng **Settings → Developer**, na may tatlong tab: **API Keys**, **Webhooks**, at **Connected Apps**. Tinatalakay ng [Developer Settings](./developer-settings.md) ang bawat field sa mga tab na iyon, kabilang ang listahan ng webhook event, delivery log, at mga scope ng API key.

- **Slack, Discord, at Mailchimp** ay mga webhook na ikaw mismo ang gagawa sa tab na **Webhooks** (piliin ang katugmang **Connector Type**). Hindi nila kailangan ng API key.
- **Claude** (pag-sign in gamit ang iyong B1 account) ay lumalabas sa tab na **Connected Apps**, kung saan puwede mo itong bawiin.
- **Zapier, ChatGPT, at Claude gamit ang key** ay nag-a-authenticate gamit ang **B1 API key**, na ginagawa sa tab na **API Keys**. Ang key:

  - Nakatali sa taong gumawa nito at minamana ang mga pahintulot ng taong iyon
  - Puwedeng paliitin gamit ang **scopes**. Halimbawa, ang script na nagbabasa lamang ng iyong directory ay kailangan lang ng `people:read`, hindi `settings:write`
  - Puwedeng burahin anumang oras, agad na puputol sa access ng integration nang hindi naaapektuhan ang iba

Nagrerehistro rin ang Zapier ng [webhook](/docs/developer/api/webhooks) para sa iyo kapag na-on ang isang Zap, at inaalis ito kapag na-off mo ang Zap, kaya hindi mo kailangang pamahalaan ang webhook URL mismo.

:::tip
Para awtomatikong magrehistro ng webhook ang Zapier, kailangan ng API key ang scope na **`settings:write`** (kasama ang resource scope ng anumang ginagalaw ng integration). Sinusuri rin ng Zapier ang key laban sa listahan ng webhook ng B1 kapag ikinokonekta mo ito, kaya mabibigo ang connection test ng key na walang `settings:write` kahit B1 action lamang ang gamit ng iyong mga Zap.
:::

## Gastos {#cost}

Libre at open-source ang ChurchApps. Libre rin mula sa aming panig ang Slack/Discord, ang [`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk), at ang opisyal na Zapier app. Maaaring maningil ang mga third party para sa sarili nilang platform (may mapagbigay na libreng tier ang Zapier; libre ang Slack at Discord para sa ganitong gamit).

## Gumawa ng Sarili Mo {#building-your-own}

Kung wala sa nasa itaas ang bagay sa iyo, bukas ang bawat surface ng B1:

- **[REST API](/docs/developer/api)** — tumawag sa B1 mula sa anumang wika gamit ang header na `Authorization: Bearer cak_…`
- **[Webhooks](/docs/developer/api/webhooks)** — mag-subscribe ng pampublikong HTTPS endpoint sa isa o higit pang uri ng event at tumanggap ng mga naka-sign na JSON payload
- **[OAuth + Connected Apps](/docs/developer/api/connected-apps)** — kung gumagawa ka ng SaaS product na ginagamit ng maraming simbahan

## Mga Susunod na Hakbang {#next-steps}

- [Developer Settings](./developer-settings.md) — ang mga tab na API Keys, Webhooks, at Connected Apps, field por field
- [Slack at Discord](./slack-discord.md) — mag-post ng chat notification
- [Zapier](./zapier.md) — kumonekta sa 7,000+ app
- [Claude](./claude.md) — magtanong kay Claude ng Anthropic tungkol sa datos ng iyong simbahan
- [ChatGPT](./chatgpt.md) — magtanong sa ChatGPT ng OpenAI tungkol sa datos ng iyong simbahan
- [Mga konektadong serbisyo](./services/index.md) — mga recipe bawat serbisyo (Mailchimp, Donorbox, Clearstream, …)
