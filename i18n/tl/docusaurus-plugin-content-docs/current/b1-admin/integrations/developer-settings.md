---
title: "API Keys, Webhooks at Connected Apps"
sidebar_label: "Developer Settings"
description: "Gamitin ang seksyong Developer ng B1 Admin Settings para gumawa ng API key na may saklaw, mag-set up ng webhook gamit ang Slack, Discord, Mailchimp, o raw JSON connector, tingnan ang mga delivery, at bawiin ang connected app."
---

# API Keys, Webhooks at Connected Apps

<div class="article-intro">

Bawat integration sa seksyong ito ay binubuksan mula sa iisang lugar sa B1 Admin: ang seksyong **Developer** ng **Settings**. Hinahayaan ka ng tatlong tab nito na gumawa ng **API Keys** para sa mga tool na tumatawag sa B1, gumawa ng **Webhooks** na nagpapadala ng mga event ng B1 palabas sa ibang tool, at suriin ang mga **Connected Apps** na binigyan ng access sa iyong simbahan. Dinadaanan ng pahinang ito ang bawat tab, field por field; ang detalye ng payload at signature ay nasa [developer reference](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Church Settings** (ang permiso na **Settings** &gt; **Edit** sa [Roles & Permissions](../settings/roles-permissions.md)). Sinusuri ng bawat tab sa seksyong Developer, at ng bawat aksyon dito, ang permisong ito.
- Alamin kung aling integration ang iyong sine-set up: ang mga pahina sa ilalim ng [Integrations](./index.md) ay nagsasabi kung kailangan nito ng API key, webhook, o wala sa dalawa.

</div>

## Pagbubukas ng Seksyong Developer {#opening-the-developer-section}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Settings**, at i-click ang **Settings**.
2. Sa listahang **Configuration**, i-click ang **Developer**. Bubukas ang seksyon na may tatlong pill tab: **API Keys**, **Webhooks**, at **Connected Apps**.

Maaari ka ring dumiretso doon: binubuksan ng **/settings/developer** ang seksyon sa tab na **API Keys**, at ang **/settings/webhooks** ay sa tab na **Webhooks**. Parehong nagre-redirect ang mga address na ito sa pahina ng Settings na may napiling seksyong Developer.

## API Keys {#api-keys}

Hinahayaan ng API key ang ibang programa na kumilos sa B1 para sa iyo. Gumamit ng isa para sa [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude gamit ang key](./claude.md), o sa sarili mong mga script.

Inililista ng tab na **API Keys** ang bawat key kasama ang **Name** nito, **Key** (ang prefix na `cak_` kasunod ang unang ilang karakter at ellipsis; hindi na muling ipinapakita ang buong key), **Scopes** (isang chip bawat saklaw), **Last Used**, at **Expires**. Dash ang ibig sabihin ay hindi pa nagagamit ang key o hindi ito nag-e-expire. Kapag wala ka pang key, ang card ay nagsasabing *No API keys yet.*

### Paggawa ng Key {#creating-a-key}

1. I-click ang **New API Key**.
2. Punan ang form:
   - **Name** -- Label na nagsasabi kung para saan ang key, gaya ng *Zapier integration*. Kinakailangan.
   - **Expires** -- Opsyonal na petsa pagkatapos nito ititigil ng key ang paggana. *Iwanang blangko para sa key na hindi nag-e-expire.*
   - **Scopes** -- Lagyan ng check ang kahit isa. Nakapangkat ang mga saklaw ayon sa resource (**people**, **groups**, **donations**, **attendance**, **forms**, **content**, **messaging**, **roles**, **settings**, **workflows**). Kasama ng `write` na saklaw ang katumbas nitong `read`. Tingnan ang [Pagpili ng mga saklaw](#choosing-scopes).
3. I-click ang **Save**. Kung walang pangalan o walang saklaw na naka-check, makikita mo ang *Name is required* o *Select at least one scope*.
4. Ipinapakita ng dialog na **API Key** ang buong key na may note na *Copy your API key now — it will not be shown again.* I-click ang **Copy** (magiging **Copied** ito) at i-paste ang key sa tool na ikinokonekta mo, pagkatapos i-click ang **Close**.

:::warning
Hash lamang ng key ang iniimbak ng B1, kaya walang paraan para makita itong muli pagkatapos mong isara ang dialog. Kung mawala ito, burahin ang key at gumawa ng bago.
:::

Nakatali ang key sa taong gumawa nito. Hindi ito maaaring gumawa ng higit sa pinapayagan ng sariling role ng taong iyon, at lalo pang pinapaliit ito ng mga saklaw. Kapag nawalan ng permiso ang gumawa, mawawala rin ito sa bawat key na nagawa niya.

### Pagpili ng mga Saklaw {#choosing-scopes}

| Saklaw | Pinapayagan ang key na... |
|---|---|
| `people:read` / `people:write` | Tingnan / magdagdag at mag-edit ng mga tao at household |
| `groups:read` / `groups:write` | Tingnan / mag-edit ng mga grupo at miyembro ng grupo |
| `donations:read` / `donations:write` | Tingnan / magtala ng mga donasyon |
| `attendance:read` / `attendance:write` | Tingnan / magtala ng attendance, session, at check-in |
| `forms:write` | Pamahalaan ang mga form at ang kanilang submission (walang hiwalay na read scope) |
| `content:read` / `content:write` | Tingnan / mag-edit ng website content, registration, at streaming settings |
| `messaging:read` / `messaging:write` | Magbasa ng mensahe / magpadala rin ng text |
| `roles:read` / `roles:write` | Tingnan / mag-edit ng mga role |
| `settings:read` / `settings:write` | Tingnan / mag-edit ng church settings. **Kailangan** ng Zapier, na nagre-register ng mga webhook para sa iyo |
| `workflows:read` / `workflows:write` | Tingnan / patakbuhin at i-edit ang [workflows](../serving/workflows.md) |

Bigyan lamang ang bawat key ng mga saklaw na kailangan ng integration nito. Ang script na nagbabasa lang ng directory mo ay kailangan ng `people:read`, hindi `settings:write`; ang Zap na nagti-trigger sa mga bagong tao ay kailangan ng `settings:write` kasama ang `people:read`.

### Pagbura ng Key {#deleting-a-key}

I-click ang delete icon sa dulo ng row ng key at kumpirmahin ang *Delete API key "name"? Any integration using it will stop working.* Agad na nagtatapos ang access; walang ibang nagbabago sa B1. Walang edit form para sa mga key -- para baguhin ang saklaw o expiry ng key, gumawa ng bagong key at burahin ang luma.

## Webhooks {#webhooks}

Nagpapadala ang webhook ng mensahe palabas ng B1 tuwing may mangyari na pinili mo: may idinagdag na tao, may pumasok na donasyon, may isinumiteng form, at iba pa. Ihahatid ito ng B1 sa URL na ibibigay mo, o, sa tulong ng connector, direkta sa Slack, Discord, o Mailchimp.

Inililista ng tab na **Webhooks** ang bawat webhook kasama ang **Name**, **URL**, bilang ng **Events**, at **Status** (**Active** o **Disabled**). I-click ang row, o ang edit icon nito, para buksan ito; inaalis ito ng delete icon pagkatapos mong kumpirmahin ang *Delete webhook "name"?*. Kapag wala ka pang nagawa, ang card ay nagsasabing *No webhooks yet -- Create a webhook to notify external tools when people, groups, or households change.*

### Paggawa ng Webhook {#creating-a-webhook}

1. I-click ang **New Webhook**.
2. Maglagay ng **Name**, halimbawa *Zapier — new members*. Kinakailangan.
3. Pumili ng **Connector Type**. Tinutukoy nito kung ano ang ipapadala ng B1 at kung aling mga field ang lalabas sa susunod:
   - **Standard (raw JSON)** -- Isang naka-sign na JSON message sa anumang HTTPS address. Gamitin ito para sa sarili mong server, o anumang automation tool na tumatanggap ng incoming webhook. Ilagay ang **Payload URL**.
   - **Slack** -- Mababasang chat message na ipino-post sa isang Slack channel. I-paste ang Incoming Webhook URL ng channel sa **Payload URL**. Tingnan ang [Slack & Discord](./slack-discord.md).
   - **Discord** -- Ganoon din para sa Incoming Webhook URL ng isang Discord channel.
   - **Mailchimp** -- Walang URL. Ilagay ang iyong **Mailchimp API Key** (*Found in Mailchimp under Account &gt; Extras &gt; API keys. Stored encrypted.*) at **Audience ID** (*Found in Mailchimp under Audience &gt; Settings &gt; Audience name and defaults*). Kapag pinili ang Mailchimp, awtomatikong napipili rin ang mga event ng tao, group member, at list member na kaya nitong i-sync, at nagtatago ang iba. Tingnan ang [Mailchimp](./services/mailchimp.md).
4. Iwanang naka-on ang **Active**. I-off ito kung gusto mong itago ang setup ng webhook pero ihinto ang pagpapadala.
5. Sa ilalim ng **Events**, lagyan ng check ang bawat event na dapat matanggap ng webhook (kahit isa). Tingnan ang [Mga event na maaari mong i-subscribe](#webhook-events).
6. I-click ang **Save**. Susuriin ng B1 ang form (*Name is required*, *URL is required*, *API key is required*, *Audience ID is required*, *Select at least one event*) at, para sa **Payload URL**, tatanggihan nito ang mga address na hindi gumagamit ng `https`, tumuturo sa `localhost` o private network, o hindi maresolba. Para sa Mailchimp, beberipikahin ng B1 ang key at audience laban sa Mailchimp bago i-save.
7. Para sa webhook na **Standard**, **Slack**, o **Discord**, lalabas nang isang beses ang dialog na **Signing Secret**: *Copy your signing secret now — it will not be shown again. Use it to verify the X-B1-Signature header on every delivery.* I-click ang **Copy**, itabi ang secret kasama ng iyong integration, pagkatapos **Close**. Hindi pinapansin ng Slack, Discord, at karamihan ng automation tool ang signature, kaya kailangan mo lamang ang secret kung ang sarili mong code ang magve-verify ng mga delivery (tingnan ang [Pag-verify ng mga signature](/docs/developer/api/webhooks#verifying-signatures)). Walang secret ang mga webhook ng Mailchimp.

:::info
Gumagawa ang Zapier ng sarili nitong mga webhook dito kapag binuksan mo ang isang Zap (ipinangalan gaya ng *Zapier — person.created*) at binubura ang mga ito kapag pinatay mo. Hindi mo kailangang idagdag ang mga iyon nang mano-mano, pero lumalabas sila sa listahang ito at maaari mong tingnan ang kanilang mga delivery gaya ng iba.
:::

### Mga Event na Maaari Mong I-subscribe {#webhook-events}

Nakapangkat ang mga event ayon sa record na inilalarawan ng mga ito:

| Grupo | Mga event |
|---|---|
| People | `person.created`, `person.updated`, `person.destroyed` |
| Groups | `group.created`, `group.updated`, `group.destroyed` |
| Group members | `group.member.added`, `group.member.removed`, `group.member.requested` (may humihiling na sumali sa grupo) |
| Households | `household.created`, `household.updated`, `household.destroyed` |
| Donations | `donation.created`, `donation.updated`, `donation.completed` (na-clear ang nakabinbing handog), `donation.refunded` |
| Mga recurring na handog | `subscription.created`, `subscription.cancelled` |
| Attendance | `attendance.recorded`, `attendance.checkout` |
| Sessions | `session.created` |
| Forms | `form.submission.created` |
| Calendar events | `event.created`, `event.updated`, `event.destroyed` |
| Registrations | `registration.created`, `registration.cancelled` |
| Saved lists | `list.member.added`, `list.member.removed` |

Ang webhook na **Mailchimp** ay maaari lamang gumamit ng mga event ng person, group-member, at list-member. Para sa nilalaman ng bawat payload, tingnan ang [webhook developer reference](/docs/developer/api/webhooks#event-catalog).

### Pagsubok, mga Secret, at mga Delivery {#testing-secrets-and-deliveries}

Buksan ang umiiral na webhook para makita ang dalawang dagdag na button sa ilalim ng mga event at isang listahang **Recent Deliveries** sa ibaba ng form:

- **Send Test Event** (nagiging **Sending…** ang button habang gumagana) -- Nagpapadala ng sample payload para sa unang event na na-tick mo, gamit ang tunay na address, format, at signature ng webhook, at idinadagdag ang resulta sa **Recent Deliveries** para makita mo ang response. Para sa webhook na **Mailchimp**, sa halip ay sinusuri ng test ang key at audience mo laban sa Mailchimp (kaya walang pekeng subscriber na nakasulat sa audience mo) at hindi ito nagdadagdag ng row.
- **Regenerate Secret** (hindi ipinapakita para sa Mailchimp) -- Pagkatapos mong kumpirmahin ang *Regenerate the signing secret? The current secret stops working immediately.*, isang bagong dialog na **Signing Secret** ang magpapakita ng kapalit nang isang beses. I-update kaagad ang iyong integration.
- **Recent Deliveries** -- Ang huling 50 delivery kasama ang **Event**, **Status**, **Attempts**, **Response** (ang HTTP status code na ibinalik ng iyong endpoint, o dash), at **Date** nito. Hanggang may maipadala, ang nakasulat ay *No deliveries yet.* I-click ang isang row para buksan ang **Delivery Detail**, na nagpapakita ng eksaktong **Payload** na ipinadala ng B1 at ang **Response Body** na natanggap nito. I-click ang **Redeliver** sa isang row para ipila muli ang parehong payload, halimbawa pagkatapos ayusin ang iyong endpoint.

Mga status ng delivery:

| Status | Kahulugan |
|---|---|
| **pending** | Naka-queue; ipinapadala ito ng background worker sa loob ng mga isang minuto |
| **succeeded** | Sumagot ang iyong endpoint ng 2xx status |
| **failed** | Hindi nakakuha ng 2xx ang huling pagtatangka (o nag-timeout pagkatapos ng 10 segundo); susubukan muli ng B1 na may lumalaking agwat, mula isang minuto hanggang ilang araw ang pagitan |
| **exhausted** | Pumalpak ang bawat retry, o na-disable ang webhook bago naipadala ang delivery; sumuko na ang B1 sa delivery na ito |

:::warning
Ang tatlong sunod-sunod na exhausted na delivery ay awtomatikong nagpapalipat sa webhook sa **Disabled**, para hindi tuloy-tuloy na pumalya ang sirang endpoint. Ayusin ang endpoint, buksan ang webhook, i-on muli ang **Active**, at i-save. Anumang matagumpay na delivery ay nire-reset ang bilang ng pagkabigo.
:::

### Pag-edit o Pagbura ng Webhook {#editing-or-deleting-a-webhook}

Buksan ang webhook, baguhin ang alinmang field (kabilang ang **Connector Type** o ang mga event na na-tick), at i-click ang **Save**. I-click ang **Delete** sa form, o ang delete icon sa listahan, para alisin ito; agad na hihinto ang mga delivery. Ang pagbura ng webhook na ginawa ng Zapier ay sisira sa Zap na iyon hanggang i-off at i-on mo ulit ito.

## Connected Apps {#connected-apps}

Inililista ng tab na **Connected Apps** ang mga app na nag-sign in ka gamit ang iyong B1 account, gaya ng [Claude](./claude.md) na nakakonekta sa pamamagitan ng B1 connector nito. Ipinapakita ng bawat row ang pangalan ng **Application**, ang mga **Scopes** na inaprubahan mo noong nag-sign in ka, kailan **Authorized**, at kailan mag-**Expires** ang access nito. Kusang nawawala sa listahan ang mga nag-expire na koneksyon; hanggang may kumonekta na app, ang tab ay nagsasabing *No apps have been authorized yet.*

Para putulin ang isang app, i-click ang **Revoke** at kumpirmahin ang *Revoke access for "name"?*. Hihinto sa paggana ang app sa susunod nitong request; para gamitin itong muli, mag-sign in ka ulit sa B1 mula sa app.

:::tip
Tanging mga app na nag-sign in gamit ang iyong account ang nakalista sa Connected Apps. Ang app na binigyan mo ng **API key** ay hindi nakalista rito -- burahin ang key nito sa tab na **API Keys** sa halip.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Integrations](./index.md) -- Aling integration ang nangangailangan ng key, webhook, o wala sa dalawa
- [Slack & Discord](./slack-discord.md) -- Mga chat notification sa pamamagitan ng webhook ng Slack o Discord connector
- [Mailchimp](./services/mailchimp.md) -- Pag-sync ng audience sa pamamagitan ng Mailchimp connector
- [Zapier](./zapier.md) -- Isang automation platform na gumagamit ng API key at nagre-register ng mga webhook para sa iyo
- [Roles & Permissions](../settings/roles-permissions.md) -- Pagbibigay ng permiso na Edit Church Settings
- [API Keys](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks), at [Connected Apps & OAuth](/docs/developer/api/connected-apps) -- Developer reference para sa mga payload, header, signature, at REST endpoint sa likod ng mga tab na ito
