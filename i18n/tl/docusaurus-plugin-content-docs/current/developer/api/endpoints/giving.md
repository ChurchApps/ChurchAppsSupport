---
title: "Mga Giving Endpoint"
description: "Sanggunian ng Giving API endpoints sa ChurchApps: mga donasyon, batch, fund, campaign at pledge, gateway, subscription, at paraan ng pagbabayad, kasama ang mga patakaran sa auth at permission."
---

# Mga Giving Endpoint

<div class="article-intro">

Pinamamahalaan ng Giving module ang mga donasyon, fund, pledge campaign, pagproseso ng bayad, subscription, at mga kaugnay na operasyong pinansyal. Sinusuportahan nito ang maraming payment gateway (Stripe, PayPal), humahawak sa isang beses at paulit-ulit na donasyon, sumusubaybay sa mga batch ng donasyon, nagtatala ng mga pledge laban sa mga campaign, at nagbibigay ng pagproseso ng webhook para sa mga asynchronous na pangyayari sa bayad.

</div>

**Base path:** `/giving`

## Mga Donasyon

Base path: `/giving/donations`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Ilista ang lahat ng donasyon. I-filter gamit ang `?batchId=` o `?personId=`. Ang Donations.Enter na walang Donations.View ay maaaring gumamit ng `?batchId=` para sa bukas na batch lamang (`401` para sa saradong batch o alinmang ibang filter). Gamit ang `?personId=`, hindi isinasama ang mga regalo sa mga hindi-deductible na fund (gaya ng nasa giving statement) maliban kung magdagdag ang caller na may Donations.View ng `&includeNonDeductible=1`, na ginagawa ng person record ng B1Admin. Sa halip, gamit ang `?startDate=&endDate=` (Donations.View lang), ibinabalik ang mga donasyong may petsa sa loob ng saklaw (kasama ang dalawang dulo); kailangan ang parehong petsa bilang `YYYY-MM-DD`, kung hindi ay `400`. Ganito humihiling ang mga pahina ng giving statement ng B1Admin ng isang kalendaryong taon sa halip na buong kasaysayan ng simbahan |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Kunin ang donasyon ayon sa ID. Ang Donations.Enter na walang Donations.View ay makakakuha ng `401` maliban kung bukas ang batch ng donasyon |
| GET | `/my` | JWT | — | Kunin ang mga donasyon ng kasalukuyang user |
| GET | `/my/summary?year=` | JWT | — | Kabuuang giving ng kasalukuyang user para sa isang taon (default ang taong ito): `{ year, total, count, currency, isConverted }`, na may mga kabuuang na-convert sa currency ng simbahan. Sumusuporta sa giving preview sa home page ng miyembro |
| GET | `/summary` | JWT | Donations.ViewSummary | Kunin ang buod ng donasyon. I-filter gamit ang `?startDate=&endDate=&type=`. Gamitin ang `type=person` para sa breakdown bawat tao |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Kabuuang nasa dashboard para sa saklaw ng petsa (lahat mula 2000 hanggang ngayon kapag wala), opsyonal para sa isang fund: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Binibilang lang ang mga donasyong ang status ay `complete` o walang laman. Kino-convert ang mga halaga sa currency ng simbahan gamit ang mga exchange rate ng server |
| GET | `/exchange-rates` | JWT | — | Ang currency ng simbahan at ang talaan ng exchange rate ng server para dito: `{ base, rates, asOf }`. Ang `base` ay ang currency ng unang gateway, kung wala ay ang setting na `currency` ng simbahan, kung wala rin ay `usd`; walang laman ang `rates` kapag walang available na rate. Hindi kailanman tinatanggap ang mga rate mula sa client |
| GET | `/failed` | JWT | Donations.View | Ilista ang mga donasyong may status na `failed`, pinakabago muna. Nagdaragdag ang bawat hilera ng `gatewayMessage` (ang pinakahuling mensahe ng failure na naka-log para sa gateway customer ng donor) at `canRetry` (`true` kapag may gateway ang simbahan na sumusuporta sa retry). Ulitin ang isa gamit ang `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Gumawa o mag-update ng mga donasyon (batch). Kapag Donations.Enter lang, dapat bukas ang target na batch at (para sa update) ang kasalukuyang batch ng donasyon, at hindi maaaring baguhin ang mga gateway gift (yaong may `transactionId`); kung hindi, `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Burahin ang donasyon. Donations.Enter lang: dapat nasa bukas na batch ang donasyon at hindi ito gateway gift, kung hindi ay `403` |

### Halimbawa: Ilista ang mga Donasyon Ayon sa Batch

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Halimbawa: Kunin ang Buod ng Donasyon

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Mga Donation Batch {#donation-batches}

Base path: `/giving/donationbatches`

Kapag binura ang isang batch, binubura rin ang lahat ng donasyon sa loob nito.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Ilista ang lahat ng donation batch, o kapag may `startDate` (`YYYY-MM-DD`, kung hindi ay `400`) ang mga petsang kasunod nito lamang. Ang Donations.Enter na walang Donations.ViewSummary, Donations.View, o Donations.Edit ay bukas na batch lamang |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Kunin ang donation batch ayon sa ID. Pareho ang panuntunan: ang saradong batch ay `404` para sa Donations.Enter lamang |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Gumawa o mag-update ng mga donation batch. Donations.Enter lang: ang pag-update ng umiiral na batch ay nangangailangang bukas ito, kung hindi ay `403 { "error": "This batch is closed." }`. Binabalewala dito ang `status`, kaya hindi mabubuksang muli ng pag-save ang batch |
| POST | `/:id/close` | JWT | Donations.Edit | Isara ang batch: itinatakda ang `status` sa `closed`, ang `closedDate` sa ngayon, at ang `closedBy` sa user id ng caller. Ibinabalik ang batch |
| POST | `/:id/reopen` | JWT | Donations.Edit | Buksan muli ang batch: itinatakda ang `status` sa `open` at binubura ang `closedDate` at `closedBy`. Ibinabalik ang batch |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang batch at lahat ng donasyon nito |

Kasama sa bawat batch ang `status` (`open` o `closed`; ang mga bago at umiiral na batch ay `open`), `closedDate`, at `closedBy`. Maaaring baguhin ng Donations.Edit ang mga donasyon sa anumang batch; ang Donations.Enter (ipinapakita bilang **Enter Donations** sa role editor) ay maaari lang bumasa, magdagdag, magbago, o magbura ng mga donasyon at hati ng fund habang bukas ang batch nila, at kapag mag-isa lamang ay hindi nito nakikita ang mga saradong batch.

## Donate

Base path: `/giving/donate`

Humahawak sa pampublikong daloy ng donasyon, kabilang ang mga singil, subscription, webhook, at kalkulasyon ng bayarin, pati ang mga aksyon ng staff sa isang regalo pagkatapos mangyari: pag-ulit ng nabigong bayad at pag-refund ng nakumpletong bayad. Inilalarawan ng [Arkitektura ng Giving](../../architecture/giving.md) ang buong daloy.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Kunin ang mga available na payment gateway para sa isang simbahan (public keys lang) |
| POST | `/client-token` | JWT | — | Gumawa ng client token para sa initialization ng gateway |
| POST | `/create-order` | JWT | — | Gumawa ng payment order (checkout na istilong PayPal) |
| POST | `/charge` | JWT | — | Iproseso ang singil ng isang beses na donasyon |
| POST | `/subscribe` | JWT | — | Gumawa ng paulit-ulit na donasyong subscription |
| POST | `/log` | Public | — | Mag-log ng donasyon. Body: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Tumanggap ng mga event ng webhook ng bayad (Stripe, PayPal). Kailangan ang `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Subukang muli ang nabigong bayad sa gateway. Dapat may status na `failed` at `transactionId` ang donasyon, at kailangan ng simbahan ng gateway na sumusuporta sa retry (Stripe, at para lang sa nabigong subscription invoice, na ang transaction ID ay nagsisimula sa `in_`). Hinihiling sa gateway na bayaran muli ang invoice, na naniningil sa donor; kapag nabayaran na ito, itinatakda sa `complete` ang status ng donasyon at ang tugon ay `{ success: true }`. `404` kapag hindi nahanap ang donasyon; `400` na may `{ error }` para sa anumang ibang pagtanggi o retry na hindi nagtagumpay |
| POST | `/refund/:donationId` | JWT | Donations.Edit | I-refund ang natitira sa isang donation sa gateway. Ang partial refund ay ginagawa mismo sa gateway at umaabot sa regalo sa pamamagitan ng webhook (tingnan ang [Refunds](../../architecture/giving.md#refunds)). Dapat may status na `complete` (o wala) ang donation at may `transactionId`, at kailangan ng simbahan ng gateway na sumusuporta sa refund (Stripe, para sa transaction ID na nagsisimula sa `ch_` o `pi_`). Ginagawa ang refund sa gateway, na ibinabalik ang pera sa donor, pagkatapos itinatakda sa `refunded` ang status ng donation at ibinabalik ang `{ success: true, refundId }`. `404` kapag hindi nahanap ang donation; `400` na may `{ error }` para sa anumang ibang pagtanggi o refund na pumalya |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | I-replay ang mga event ng Stripe para sa saklaw ng petsa. Body: `{ startDate, endDate, dryRun }`. Ang mga petsang lampas sa 30 araw na kasaysayan ng event ng Stripe ay pinupunan mula sa mga charge nito, pabalik hanggang Pebrero 1, 2026; ang mga refund at disputed na bayad ay bumabalik bilang `skipped` |
| POST | `/fee` | Public | — | Kalkulahin ang mga bayarin sa transaksyon. Body: `{ type, provider, gatewayId, amount, currency }`. Kailangan ang `?churchId=`. Kapag may `provider` o `gatewayId`, ang `type: "ach"` ay nagbabalik ng bank (ACH) fee, at ang alinmang ibang o nawawalang `type` ay nagbabalik ng card fee; kung wala ang alinman, dapat `creditCard` o `ach` ang `type` |
| POST | `/captcha-verify` | Public | — | I-verify ang reCAPTCHA token. Body: `{ token, churchId? }`. Ang sagot na tao ay nagbabalik ng `{ response: "human", pass }`, kung saan ang `pass` ay naka-sign na guest-giving pass na valid nang 10 minuto (at para lang sa `churchId` kapag may ipinadala) |
| POST | `/register-domain` | Public | — | Irehistro ang domain ng website sa Stripe gateway ng simbahan bilang payment method domain, na kailangan ng mga wallet payment gaya ng Apple Pay sa host na iyon. Body: `{ churchId, domain }`. Dapat ang domain ay ang sariling `b1.church` subdomain ng simbahan o custom domain na pag-aari nito, kung hindi ay `400`. Nagbabalik ng `{ registered: true, created }`, o `{ registered: false, reason }` na may `reason` na `local` (localhost) o `unsupported`. Ang paulit-ulit na tawag para sa parehong simbahan at domain sa loob ng isang oras ay nagbabalik ng `{ registered: true, created: false }` nang hindi nakikipag-ugnayan sa gateway. `404` kapag walang Stripe gateway ang simbahan; `502` kapag pumalya ang tawag sa gateway |

Ang tumatawag na hindi naka-sign in, o ang login na hindi pa kabilang sa isang simbahan, ay isang **bisita** sa mga money route.

Kapag tumatakbo ang Api na may `CAPTCHA_ENFORCE=true`, dapat isama sa body ang `captchaPass` sa mga tawag ng bisita sa `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard`, at `/giving/paymentmethods/ach-setup-intent-anon` (at sa mga bisitang may presyong tawag sa `POST /content/registrations/register`), kung hindi ay magbabalik sila ng 403 `Captcha verification required`. Maaaring gamitin muli ang pass hanggang mag-expire ito, dahil dalawang tawag ang ginagawa ng Stripe guest flow (idagdag ang card, pagkatapos ang singil). Hindi apektado ang mga tawag mula sa naka-sign in na miyembro ng simbahan. Ang default ng `CAPTCHA_ENFORCE` ay `false`; awtomatikong ipinapadala ng mga guest giving form ng `@churchapps/apphelper` ang pass.

Ang mga route na iyon ng `/giving` ay nagbabalik din ng `429` pagkatapos ng sobrang dami ng pagtatangka sa loob ng isang oras. Nilalaktawan ang mga tumatawag na may Donations.Edit, maliban sa `create-order`. Palaging binibilang bilang pagtatangka ng bisita ang `ach-setup-intent-anon`.

| Tumatawag | Mga pagtatangka kada oras | Mga tinanggihang bayad kada oras |
|---|---|---|
| Bisita | 60 kada IP address, at 600 pagtatangka ng bisita para sa buong simbahan | 15 kada IP address |
| Naka-sign in na miyembro | 200 kada login | 15 kada login |

### Halimbawa: Iproseso ang Singil ng Donasyon

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Halimbawa: Gumawa ng Paulit-ulit na Subscription

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Mga Fund

Base path: `/giving/funds`

Walang kailangang permiso para tingnan ang mga fund, pero isinasama lang ng `GET /` ang mga nakatagong fund (may `visible` na `false`) para sa mga caller na may Donations.View o Donations.Edit.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng fund |
| GET | `/:id` | JWT | — | Kunin ang fund ayon sa ID |
| GET | `/churchId/:churchId` | Public | — | Kunin ang lahat ng fund ng isang partikular na simbahan (public) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Kunin ang kabuuang donasyon ng isang fund: `{ fundId, totalAmount, donationCount }`. Nagpapagana sa `campaignProgress` element ng website builder |
| POST | `/` | JWT | Donations.Edit | Gumawa o mag-update ng mga fund |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang fund |

## Mga Fund Donation

Base path: `/giving/funddonations`

Sinusubaybayan kung paano inilalaan ang bawat donasyon sa mga fund.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | Ilista ang mga fund donation. I-filter gamit ang `?batchId=`, `?donationId=`, `?personId=`, `?fundId=`, o `?fundName=`. Opsyonal na idagdag ang `?startDate=&endDate=` para sa pag-filter ayon sa petsa. Ang Donations.Enter na walang Donations.View ay maaaring gumamit ng `?batchId=` o `?donationId=` para sa regalo sa bukas na batch lamang |
| GET | `/:id` | JWT | Donations.View | Kunin ang fund donation ayon sa ID |
| GET | `/my` | JWT | — | Kunin ang mga fund donation ng kasalukuyang user |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Kabuuang ibinigay sa isang fund, sa currency ng simbahan: `{ totalAmount, currency, isConverted, amountsByCurrency }`. Kailangan ang `fundId` (kung hindi ay `400`); ang saklaw ng petsa ay ginagamit lang kapag parehong petsa ang ipinadala. Binibilang lang ang mga donasyong ang status ay `complete` o walang laman |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Gumawa o mag-update ng mga fund donation (batch). Donations.Enter lang: dapat bukas ang batch ng parent donation at hindi ito gateway gift, kung hindi ay `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Burahin ang fund donation. Pareho ang panuntunan ng bukas na batch para sa Donations.Enter |

## Mga Campaign

Base path: `/giving/campaigns`

Ang campaign ay isang pledge drive na nakatali sa isang fund. Mga field: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (opsyonal), `showPublic`, at `allowSelfPledge`. Inihahambing ng progreso ang mga pledge sa giving: ang halagang naibigay ay ang kabuuan ng mga fund donation sa fund ng campaign, sa mga donasyong may petsa mula `startDate` hanggang `endDate` (bukas ang dulo kapag walang `endDate`) na ang status ay `complete` o walang laman, pinagsama-sama ayon sa tao.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang mga campaign ng simbahan, ayon sa petsa ng simula, saka sa pangalan |
| GET | `/:id` | JWT | — | Kunin ang campaign ayon sa ID |
| GET | `/churchId/:churchId` | Public | — | Progreso ng mga pampublikong campaign ng isang simbahan: ang mga may `showPublic` na nakatakda at ang `endDate` ay hindi pa lumilipas. Nagbabalik ng `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, walang data bawat tao |
| GET | `/progress` | JWT | Donations.ViewSummary | Kabuuang progreso para sa bawat campaign: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Isang hilera bawat tao bawat campaign, sa lahat ng campaign: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. Ang `status` ay `notStarted`, `inProgress`, `fulfilled`, `beyondPledged`, o `nonPledged` (nagbigay nang walang pledge). Ang mga regalong walang tao ay pinagsama sa ilalim ng `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Kabuuang progreso para sa isang campaign, kasama ang `rows` na may parehong breakdown bawat tao (walang `campaignName`). `404` kapag hindi nahanap ang campaign |
| POST | `/` | JWT | Donations.Edit | Gumawa o mag-update ng mga campaign (batch) |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang campaign (soft delete) at permanenteng burahin ang mga pledge nito |

## Mga Pledge

Base path: `/giving/pledges`

Ang pledge ay ang halagang itinatalaga ng isang tao sa isang campaign: `{ campaignId, personId, amount }`. Isang pledge lang bawat tao bawat campaign. Pinapayagan ng mga ruta ng `/my` ang naka-sign in na miyembro na pamahalaan ang sarili nilang mga pledge.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Ilista ang mga pledge. I-filter gamit ang `?campaignId=` (Donations.View lang) o `?personId=`. Kung walang Donations.View, dapat ipasa ng caller ang sarili niyang `personId` |
| GET | `/:id` | JWT | Donations.View | Kunin ang pledge ayon sa ID |
| GET | `/my` | JWT | — | Ang mga pledge ng kasalukuyang user kasama ang progreso: `[{ pledge, campaign, givenAmount, status }]`. Ang `givenAmount` ay ang ibinigay na nila para sa campaign na iyon, at ang `status` ay gumagamit ng parehong mga halaga ng progreso ng campaign |
| POST | `/` | JWT | Donations.Edit | Gumawa o mag-update ng mga pledge (batch). Ang bagong pledge para sa taong may pledge na sa campaign na iyon ay ina-update ang umiiral na pledge sa halip na magdagdag ng pangalawa |
| POST | `/my` | JWT | — | Gumawa o baguhin ang pledge ng kasalukuyang user para sa isang campaign. Body: `{ campaignId, amount }`. Dapat mas malaki sa zero ang `amount` at dapat nakatakda ang `allowSelfPledge` ng campaign, kung hindi ay `400`. Ina-update ang umiiral na pledge para sa campaign na iyon |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang pledge |
| DELETE | `/my/:id` | JWT | — | Burahin ang isa sa sarili ng kasalukuyang user na pledge. `401` kapag hindi kanila ang pledge o hindi ito umiiral |

## Mga Gateway

Base path: `/giving/gateways`

Pinamamahalaan ang mga configuration ng payment gateway (Stripe, PayPal, atbp.). Naka-encrypt habang naka-imbak ang mga secret ng gateway.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng gateway ng simbahan |
| GET | `/:id` | JWT | Settings.Edit | Kunin ang gateway ayon sa ID |
| GET | `/churchId/:churchId` | Public | — | Kunin ang mga gateway ng isang simbahan (public keys lang) |
| GET | `/configured/:churchId` | Public | — | Tingnan kung may naka-configure na payment gateway ang isang simbahan |
| POST | `/` | JWT | Settings.Edit | Gumawa o mag-update ng mga gateway (nag-e-encrypt ng mga key, nag-p-provision ng mga webhook at product) |
| PATCH | `/:id` | JWT | Settings.Edit | I-update nang bahagya ang isang gateway |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang gateway (inaalis din ang mga webhook nito) |

### Halimbawa: Suriin ang Configuration ng Gateway

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Mga Customer

Base path: `/giving/customers`

Nag-uugnay ng mga tao sa kanilang customer record sa payment gateway.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Ilista ang lahat ng customer |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Kunin ang customer ayon sa ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Kunin ang mga gateway subscription ng isang customer |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang customer |

## Mga Subscription

Base path: `/giving/subscriptions`

Pinamamahalaan ang mga paulit-ulit na donasyong subscription.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Ilista ang lahat ng subscription |
| GET | `/:id` | JWT | Donations.ViewSummary | Kunin ang subscription ayon sa ID |
| POST | `/` | JWT | Donations.Edit or own subscription | I-update ang mga subscription sa payment gateway |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | I-pause ang paulit-ulit na regalo sa payment gateway. Opsyonal ang `provider` (sa query o sa body) para piliin ang gateway; kung wala, ang provider ng customer ng subscription ang gagamitin, saka ang anumang gateway na sumusuporta sa subscription. Sa Stripe, itinatakda nito ang `pause_collection` na may behavior na `void`, kaya nava-void ang mga invoice na ginawa habang naka-pause at hindi sinisingil ang donor. Hindi nagbabago ang naka-imbak na record ng subscription. Ibinabalik ang `{ success: true }`. `400` kapag walang naka-configure na gateway; `500` na `{ error: "Subscription pause failed" }` kapag tinanggihan ng gateway ang tawag, na nangyayari sa bawat gateway maliban sa Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Ituloy ang naka-pause na paulit-ulit na regalo (sa Stripe, inaalis nito ang `pause_collection` para tuloy-tuloy ang singil). Kaparehong pagpili ng gateway, permiso, at tugon ng `/pause`, na may `500` na `{ error: "Subscription resume failed" }` kapag pumalya |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Kanselahin ang subscription at alisin sa database. Body: `{ provider, reason }` |

## Mga Subscription Fund

Base path: `/giving/subscriptionfunds`

Sinusubaybayan ang mga paglalaan ng fund para sa mga paulit-ulit na subscription.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Ilista ang mga subscription fund. I-filter gamit ang `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Kunin ang subscription fund ayon sa ID |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang subscription fund |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Burahin ang lahat ng fund ng isang subscription |

## Mga Paraan ng Pagbabayad

Base path: `/giving/paymentmethods`

Pinamamahalaan ang mga naka-imbak na paraan ng pagbabayad (card, bank account) sa pamamagitan ng API ng payment gateway.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Kunin ang lahat ng naka-imbak na paraan ng pagbabayad ng isang tao (card, bank account) |
| POST | `/addcard` | JWT | — | Magdagdag ng card na paraan ng pagbabayad. Body: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | I-update ang detalye ng card. Body: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Gumawa ng Stripe ACH SetupIntent para sa pag-link ng bank account. Body: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Gumawa ng anonymous na ACH SetupIntent para sa mga donasyon ng guest. Body: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Magdagdag ng bank account sa pamamagitan ng token (deprecated; gamitin ang `ach-setup-intent`). Body: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | I-update ang detalye ng bank account. Body: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | I-verify ang bank account gamit ang micro-deposit. Body: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Burahin ang paraan ng pagbabayad (card o bank account). Nagbabalik ng `409` na may `code: "payment_method_in_use"` kapag ginagamit pa ito ng aktibong recurring gift; kanselahin muna o ilipat sa ibang paraan ang subscription |

## Event Log

Base path: `/giving/eventLog`

Sinusubaybayan ang mga event ng webhook ng payment gateway para sa auditing at deduplication.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Ilista ang lahat ng event log |
| GET | `/:id` | JWT | Donations.ViewSummary | Kunin ang event log ayon sa ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Kunin ang mga event log na sinala ayon sa uri ng event |
| POST | `/` | JWT | Donations.Edit | Gumawa o mag-update ng mga event log |
| DELETE | `/:id` | JWT | Donations.Edit | Burahin ang event log |

## Mga Kaugnay na Pahina

- [Giving Architecture](../../architecture/giving.md) — Mapa ng sistema ng mga gateway, daloy ng donasyon, webhook, at pagbawi sa nabigong bayad
- [Membership Endpoints](./membership.md) — Mga tao, simbahan, grupo, role, at permiso
- [Authentication at Permissions](./authentication.md) — Daloy ng login, JWT, OAuth, modelo ng permiso
- [Module Structure](../module-structure.md) — Mga pattern ng organisasyon ng code
