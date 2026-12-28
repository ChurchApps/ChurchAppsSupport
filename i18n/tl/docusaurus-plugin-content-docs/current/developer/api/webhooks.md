---
title: "Webhooks"
description: "I-set up ang real-time webhook mula sa B1 Admin: magrehistro ng endpoint, pumili ng event, i-verify ang HMAC signature, pangasiwaan ang retry, at i-redeliver ang pumalyang payload."
---

# Webhooks {#webhooks}

<div class="article-intro">

Hinahayaan ng webhooks ang isang simbahan na magpadala ng real-time na notification sa mga third-party na tool -- mga automation platform (Zapier, n8n), CRM, accounting system, o anumang tumatanggap ng HTTP POST. Kapag nagbago ang isang tao, grupo, o household sa B1, nagpapadala ang B1 ng naka-sign na JSON payload sa bawat URL na naka-subscribe sa event na iyon.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Ang church admin na may permission na **Edit Church Settings** ang nagrerehistro at namamahala ng mga webhook
- Dapat maabot ang iyong receiving endpoint sa pamamagitan ng **HTTPS** sa isang public na address
- Magkaroon ng ligtas na paraan para itago ang signing secret -- isang beses lamang itong ipinapakita

</div>

## Pangkalahatang-tanaw {#overview}

Ang webhooks ay **outbound** lamang: tumatawag ang B1 sa iyong endpoint, hindi ikaw ang tumatawag sa B1. Ang bawat webhook ay subscription ng isang simbahan na binubuo ng destination URL, signing secret, at listahan ng mga naka-subscribe na event.

Gumagamit ang delivery ng **durable outbox**: kapag nangyari ang naka-subscribe na event, nagtatala ang B1 ng delivery row at ipinapadala ito ng background worker sa loob ng humigit-kumulang isang minuto. Ang mga pumalyang delivery ay sinusubukang muli na may exponential backoff. Walang nawawala kahit mabagal ang delivery o pansamantalang down ang iyong endpoint.

Ang aksyong **Call Webhook** ng isang workflow step ay hiwalay at mas simpleng mekanismo: isang unsigned na POST na walang retry at walang delivery log. Tingnan ang [Calling a webhook](../../b1-admin/serving/workflows.md#calling-a-webhook).

## Pagrerehistro ng Webhook {#registering-a-webhook}

### Sa B1Admin {#in-b1admin}

Pumunta sa **Settings → Developer → Webhooks → New Webhook**. Maglagay ng pangalan, ang payload URL, at piliin ang mga event na ii-subscribe. Pagkatapos i-save, **ipinapakita nang isang beses ang signing secret** -- kopyahin agad ito at itago kasama ng iyong integration. Hindi na ito muling ipapakita (maaari mo itong palitan sa susunod, pero hindi mo na mababawi ang orihinal).

### Sa pamamagitan ng API {#via-the-api}

Lahat ng endpoint ay nasa ilalim ng Membership module base path na `/membership/webhooks` at nangangailangan ng alinman sa JWT mula sa church admin na may permission na `Settings / Edit`, **o isang [API key](./api-keys.md) na ginawa gamit ang `settings:write` scope**. Parehong tinatanggap ng parehong route ang alinman. Dito nakasalalay ang kakayahan ng Zapier na magrehistro ng webhook sa ngalan ng simbahan kapag na-on ang isang Zap.

```http
POST /membership/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "name": "Zapier — new members",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"]
}
```

Kasama sa create response -- at **tanging** sa create response -- ang `secret`:

```json
{
  "id": "a1b2c3d4e5f",
  "name": "Zapier — new members",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"],
  "active": true,
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822c"
}
```

| Method at Path | Layunin |
|---|---|
| `GET /membership/webhooks` | Ilista ang mga webhook ng simbahan (wala ang secret) |
| `GET /membership/webhooks/events` | Ang catalog ng mga wastong pangalan ng event, bilang `{ groups, all }` |
| `GET /membership/webhooks/:id` | I-load ang isang webhook |
| `POST /membership/webhooks` | Gumawa (walang `id`) o mag-update (may `id`) |
| `POST /membership/webhooks/:id/regenerate-secret` | Palitan ang signing secret; ibinabalik ang bagong value nang isang beses |
| `DELETE /membership/webhooks/:id` | Burahin ang isang webhook |
| `GET /membership/webhooks/:id/deliveries` | Mga kamakailang pagtatangka ng delivery para sa isang webhook |
| `GET /membership/webhooks/deliveries/:deliveryId` | Buong payload at response para sa isang delivery |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | Muling ilagay sa pila ang isang delivery |

## Catalog ng Event {#event-catalog}

Sumusunod ang mga pangalan ng event sa pattern na `{entity}.{action}`. Kunin ang kasalukuyang listahan mula sa `GET /membership/webhooks/events`.

| Event | Nagpapaputok kapag |
|---|---|
| `person.created` | May idinagdag na tao |
| `person.updated` | Nabago ang record ng tao |
| `person.destroyed` | Nabura ang tao (dala rin ng payload ang `email` ng tao kapag may nakatala) |
| `household.created` | May idinagdag na household |
| `household.updated` | Nabago ang household |
| `household.destroyed` | Nabura ang household |
| `group.created` | May idinagdag na grupo |
| `group.updated` | Nabago ang grupo |
| `group.destroyed` | Nabura ang grupo |
| `group.member.added` | May idinagdag na tao sa grupo |
| `group.member.removed` | May inalis na tao sa grupo |
| `group.member.requested` | Humiling ang miyembro na sumali sa grupong nangangailangan ng approval (dala ng payload ang `groupName` at `personName`) |
| `donation.created` | Naitala ang isang regalo, sa pamamagitan ng manual na entry o online. Ang regalong nagsimulang pending ay nagpapaputok nang isang beses, kapag unang naitala ito na may `status` na `pending`; susunod ang `donation.completed` kung ito ay mabayaran |
| `donation.updated` | Na-edit at na-save ang isang donation record. Ang pagbabago ng status na iniulat ng payment gateway ay hindi nagpapaputok ng event na ito |
| `donation.completed` | Nababayaran na ang pending na regalo, o nabayaran ng retry ang nabigong regalo. Nagpapaputok nang isang beses bawat regalo. Ang regalong kumpleto na sa oras ng pagtatala ay nagpapaputok lamang ng `donation.created` |
| `donation.refunded` | Buo o bahagi ng isang regalo ay na-refund, sa B1 o sa gateway na nag-uulat nito (Stripe, PayPal, Paystack; nag-uulat lamang ng void ang Kingdom Funding, at mga refund na sinimulan sa B1 lamang ang PawaPay). Nagpapaputok nang isang beses bawat refund. Ang `refundAmount` ay kung magkano ang ibinalik ng refund na ito. Pagkatapos ng partial refund, nananatiling `complete` ang `status` at ang `amount` ay ang natitira; pagkatapos ng full refund, `refunded` ang `status` at ang `amount` ay ang naibigay |
| `subscription.created` | Nagsisimula ang donor ng paulit-ulit na regalo (may dalang `amount`, `interval`, at `subscriptionFunds` ang payload) |
| `subscription.cancelled` | Humihinto ang paulit-ulit na regalo: kinansela ng donor o staff sa B1, o natapos sa gateway na nag-uulat nito (Stripe, PayPal, Paystack). Dala ng payload ang `subscriptionFunds`. Hindi ito nagpapaputok kapag na-pause |
| `attendance.recorded` | Naitala ang isang pagdalo (manual na entry o check-in) |
| `attendance.checkout` | Na-check out ang isang naka-check-in na tao sa kiosk (dala ng payload ang `checkoutTime` at `checkedOutBy`) |
| `session.created` | Nagawa ang bagong attendance session (manu-mano o awtomatiko sa unang check-in) |
| `form.submission.created` | Naisumite ang isang form |
| `event.created` | May idinagdag na calendar event |
| `event.updated` | Na-edit ang calendar event |
| `event.destroyed` | Nabura ang calendar event |
| `registration.created` | May nagparehistro sa isang event (kasama sa payload ang `members` ng registration) |
| `registration.cancelled` | Kinansela ang registration ng miyembro o ng staff; nagpapaputok nang isang beses bawat registration, at hindi muli kapag naibalik ang kinanselang registration |
| `list.member.added` | Sumali ang isang tao sa naka-save na listahan ng mga tao (dala ng payload ang `listName` at `personName`) |
| `list.member.removed` | Umalis ang isang tao sa naka-save na listahan ng mga tao |

## Format ng Payload {#payload-format}

Ang bawat delivery ay HTTP `POST` na may JSON body at mga header na ito:

| Header | Paglalarawan |
|---|---|
| `Content-Type` | Palaging `application/json` |
| `X-B1-Event` | Ang pangalan ng event, hal. `person.created` |
| `X-B1-Delivery-Id` | Natatanging id para sa pagtatangkang ito ng delivery -- gamitin ito para ma-deduplicate |
| `X-B1-Signature` | HMAC-SHA256 signature ng raw body (tingnan sa ibaba) |
| `X-B1-Timestamp` | Unix epoch seconds noong ipinadala ang request |
| `User-Agent` | `B1-Webhooks/1.0` |

Ibinabalot ng body ang nabagong resource sa isang maliit na envelope:

```json
{
  "event": "person.created",
  "churchId": "AbC123XyZ90",
  "occurredAt": "2026-05-17T14:32:08.114Z",
  "data": {
    "id": "Pq7Rs2Tu4Vw",
    "churchId": "AbC123XyZ90",
    "name": { "display": "Jordan Rivera", "first": "Jordan", "last": "Rivera" },
    "contactInfo": { "email": "jordan@example.com" }
  }
}
```

Para sa mga event na `*.destroyed`, tanging ang `id` at `churchId` ng naburang record ang nasa `data`. Dala rin ng `person.destroyed` ang `email` ng naburang tao kapag mayroon sila nito.

Ang mga event na ang payload ay tumutukoy sa ibang record sa pamamagitan ng id ay dala rin ang mga pangalang nababasa ng tao, na hinahanap sa oras ng pagpapaputok ng event: ang `personName` at `groupName` sa mga group membership event, ang `personName` sa attendance, donation, recurring gift, at list membership event, ang `groupName` sa `session.created`, at ang `formName` (kasama ang `personName` kapag nakatali ang pagsusumite sa isang tao) sa `form.submission.created`. Saanman idinagdag ang `personName`, idinadagdag din ang `personEmail` kapag may email address ang tao sa talaan. Dala rin ng `form.submission.created` ang `submitterName`, ang pangalan (o kung wala, ang email) na inilagay sa form.

## Mga Uri ng Connector {#connector-types}

Ang default na format ng delivery ay ang JSON envelope sa itaas -- `connectorType: "standard"`. Para sa [Slack at Discord](/docs/b1-admin/integrations/slack-discord), ang parehong webhook engine ay nagpapadala ng mensaheng hugis-chat na tinatanggap nang diretso ng mga serbisyong iyon:

| `connectorType` | Body na ipinadala | Gamitin kapag |
|---|---|---|
| `"standard"` (default) | `{event, churchId, occurredAt, data}` envelope, naka-sign | Ikaw ang gumagawa ng sarili mong integration, o nagtuturo sa Zapier o sa custom na server |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | Direkta kang nagpo-post sa Slack Incoming Webhook URL |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | Direkta kang nagpo-post sa Discord channel webhook URL |
| `"mailchimp"` | Wala -- ang connector mismo ang tumatawag sa API ng Mailchimp | Gusto mo ng [audience sync](/docs/b1-admin/integrations/services/mailchimp) nang walang URL na ihohost |

Itinatakda ang connector type sa dropdown na **Connector Type** sa webhook editor, o sa pamamagitan ng `connectorType` sa body ng `POST /membership/webhooks`. Ipinapadala pa rin ang naka-sign na header na `X-B1-Signature` para sa mga delivery sa Slack/Discord (binabalewala nila ito nang walang epekto), kaya hindi na kailangang mag-sign muli kapag ibinalik mo ang isang webhook sa `standard` sa susunod.

Ang Slack at Discord ay purong pag-aayos ng body -- nagpo-POST pa rin ang engine sa URL na ibinigay ng simbahan. Ang `mailchimp` ang unang connector na siya mismo ang humahawak sa HTTP exchange: sa bawat event, nagpapadala ito ng authenticated na upsert/archive/tag request sa API ng Mailchimp (`MailchimpConnector.deliver`), at ang mga credential nito (`{apiKey, audienceId}`) ay naka-imbak na naka-AES-encrypt sa `webhooks.connectorConfig`, write-only sa pamamagitan ng API. Tanging person, group-member, at list-member event lamang ang tinatanggap ng Mailchimp webhooks; sinusuri ng save route ang key at audience laban sa Mailchimp bago tanggapin. Ang mga delivery row ay nag-iimbak ng standard envelope, kaya ipinapakita ng delivery log kung ano ang nakita ng B1 kasama ang tugon ng Mailchimp. Ang mga sitwasyong walang mapa (taong walang email, event na walang mapa) ay natatapos bilang succeeded na may `Skipped:` na response body sa halip na sayangin ang mga retry.

## Mga Test Delivery {#test-deliveries}

Bawat webhook editor ay may button na **Send Test Event** -- ang katumbas na API call ay `POST /membership/webhooks/:id/test`. Gumagawa ang test route ng sintetikong payload para sa unang naka-subscribe na event (o para sa naka-subscribe na event na tinukoy sa opsyonal na `event` field ng request body), ipinapadala ito nang sabay sa tunay na signed-delivery path (at sa pamamagitan ng `formatForConnector` para sa Slack/Discord), at ibinabalik ang resultang delivery row kasama ang `responseStatus` at `responseBody`. Gamitin ito para kumpirmahin ang connectivity at paghawak ng signature bago i-on nang totoo ang integration. Para sa mga `mailchimp` webhook, ang test ay sa halip ay tinitingnan ang mga naka-imbak na credential laban sa API ng Mailchimp (magsusulat ang sintetikong event ng pekeng subscriber sa tunay na audience ng simbahan) at nagbabalik ng resulta na hugis-delivery nang hindi gumagawa ng row.

## Pag-verify ng Signature {#verifying-signatures}

Laging i-verify ang `X-B1-Signature` bago pagkatiwalaan ang isang payload. Ang signature ay `sha256=` na sinusundan ng hex HMAC-SHA256 ng **raw request body**, na ginamit ang iyong signing secret bilang key. Kalkulahin ito sa mga byte na natanggap mo -- huwag i-serialize muli ang na-parse na JSON.

**Node.js**

```js
const crypto = require("crypto");

function isValid(rawBody, signatureHeader, secret) {
  const expected = "sha256=" + crypto.createHmac("sha256", secret).update(rawBody, "utf8").digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader || "");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

**Python**

```python
import hashlib, hmac

def is_valid(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header or "")
```

**PHP**

```php
function isValid(string $rawBody, string $signatureHeader, string $secret): bool {
    $expected = "sha256=" . hash_hmac("sha256", $rawBody, $secret);
    return hash_equals($expected, $signatureHeader ?? "");
}
```

Tanggihan ang anumang request na hindi tugma ang signature. Opsyonal ding tanggihan ang mga request na lampas na ng ilang minuto ang `X-B1-Timestamp` para mabawasan ang replay window.

## Suporta ng SDK {#sdk-support}

Para sa Node.js, may kasamang typed verifier at Express middleware ang `@churchapps/integration-sdk` na humahawak sa pagkuha ng raw body, pagsusuri ng signature, at pag-parse ng envelope para sa iyo:

```ts
import express from "express";
import { b1WebhookMiddleware } from "@churchapps/integration-sdk";

const app = express();
// Kunin ang raw body bago i-parse ang JSON -- kailangan para magtugma pa rin ang signature.
app.use(express.json({ verify: (req, _res, buf) => { (req as any).rawBody = buf; } }));

app.post("/webhooks/b1", b1WebhookMiddleware({ secret: process.env.B1_WEBHOOK_SECRET! }), (req, res) => {
  const env = req.b1Webhook!;
  switch (env.event) {
    case "donation.created": console.log("new gift", env.data.amount); break;
  }
  res.sendStatus(200);
});
```

Inilalantad din ng SDK ang `WebhookVerifier.verify(secret, rawBody, signatureHeader)` para sa mga runtime na hindi Express (serverless function, Fastify, atbp.). Tingnan ang package sa npm.

## Delivery at Mga Retry {#delivery-retries}

Dapat magbalik ang iyong endpoint ng `2xx` na status nang mabilis hangga't maaari -- mainam na pagkatapos lamang ilagay sa pila ang trabaho, hindi pagkatapos itong iproseso. Ang anumang hindi-`2xx` na response, pagkabigo ng koneksyon, o response na mas mabagal sa **10 segundo** ay binibilang bilang pumalyang delivery.

Sinusubukang muli ang mga pumalyang delivery na may exponential backoff -- **16 na pagtatangka sa loob ng humigit-kumulang 11 araw**. Lumalaki ang agwat mula 1 minuto, dumadaan sa mga oras, hanggang araw-araw, saka 2-araw at sa huli ay 3-araw na agwat bago ang huling pagtatangka (ang iskedyul sa `WebhookRetryPolicy.ts` ay umaabot nang humigit-kumulang 11 araw). Pagkatapos ng ika-16 na pumalyang pagtatangka, mamarkahan ang delivery bilang `exhausted` at iiwanan.

Ang delivery ay **at-least-once**: maaaring dumating nang higit sa isang beses ang isang delivery (halimbawa, kung nagtagumpay ang iyong endpoint pero nawala ang response). Gamitin ang header na `X-B1-Delivery-Id` para ma-deduplicate -- iproseso ang bawat id nang isang beses lamang at ituring na walang epekto ang mga pag-uulit.

### Awtomatikong pag-disable {#auto-disabling}

Kung ang isang webhook ay makagawa ng **tatlong sunud-sunod na exhausted na delivery**, awtomatiko itong dinidisable ng B1. Ayusin ang iyong endpoint, pagkatapos i-enable muli ang webhook sa B1Admin (o sa pamamagitan ng `POST /membership/webhooks` na may `"active": true`).

## Pagsusuri at Muling Pagpapadala {#inspecting-redelivering}

Ipinapakita ng webhook editor sa B1Admin ang table na **Recent Deliveries** -- event, status, bilang ng pagtatangka, response code, at timestamp. Kapag pinili ang isang row, makikita ang buong payload na ipinadala at ang response na bumalik.

Gamitin ang **Redeliver** para muling ilagay sa pila ang alinmang nakaraang delivery kasama ang orihinal nitong payload -- kapaki-pakinabang pagkatapos ayusin ang bug sa iyong endpoint, o para punan ang mga event na hindi natanggap ng iyong endpoint habang down ito.

## Mga Kinakailangan sa URL {#url-requirements}

Dahil ibinibigay ng simbahan ang mga webhook URL, nagpapatupad ang B1 ng mga guard laban sa server-side request forgery. Tatanggihan ang webhook URL -- sa pagpaparehistro at muling susuriin bago ang bawat delivery -- kung:

- hindi ito gumagamit ng **`https`**
- tumuturo ito sa `localhost`, sa hostname na `.local` / `.internal`, o
- nagre-resolve sa **private, loopback, link-local, o cloud-metadata** na IP address

Dapat na isang publicly reachable na HTTPS service ang iyong endpoint.
