---
title: "Gabay: Pag-set Up ng Online Giving"
description: "I-set up ang online giving sa B1 Admin sa pamamagitan ng paggawa ng mga donation fund, pagkonekta ng Stripe, at pagdaragdag ng Donate page sa iyong B1.church website para sa mga miyembro."
---

# Pag-set Up ng Online Giving

<div class="article-intro">

Sundan ang lahat ng kailangan para tumanggap ng online na donasyon sa iyong simbahan -- mula sa paggawa ng mga donation fund, pagkonekta ng Stripe para sa pagproseso ng bayad, hanggang sa pagbabahagi ng giving page sa iyong kongregasyon. Sa pagtatapos, makakapag-give na ang mga miyembro online sa pamamagitan ng iyong website at mobile app.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- B1 Admin account na may admin access -- tingnan ang [Roles & Permissions](../people/roles-permissions.md)
- Stripe account (gumawa ng libre sa [stripe.com](https://stripe.com) kung kailangan)

</div>

## Hakbang 1: Gumawa ng mga Donation Fund

Ang mga fund ay ang mga kategorya ng ibinibigay ng mga donor. Kailangan mo ng kahit isang fund bago ka makatanggap ng donasyon.

Sundan ang gabay na [Funds](../donations/funds.md) para i-set up ang iyong mga kategorya ng giving:

1. Sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu), piliin ang **Donations > Funds** at i-click ang **Add Fund**
2. Gumawa ng pinakakaraniwan mong mga fund (hal., "General Fund", "Building Fund", "Missions")
3. Lagyan ng tsek ang **Tax Deductible** sa mga fund na ang mga regalo ay dapat lumabas sa year-end giving statement, at iwanang naka-tsek ang **Visible to Donors** sa mga fund na dapat mapili ng mga donor online
4. Opsyonal na magdagdag ng **Description** sa bawat fund. Makikita ito ng mga donor sa ilalim ng fund sa giving form

:::tip
Maaari kang magdagdag ng mas maraming fund anumang oras. Magsimula sa pinakakaraniwan ninyong kategorya ng giving.
:::

## Hakbang 2: Ikonekta ang Stripe

Pinangangasiwaan ng Stripe ang lahat ng pagproseso ng bayad. Ikokonekta mo ang iyong Stripe account sa B1 Admin para dumaloy ang mga donasyon sa iyong bank account.

Sundan ang gabay na [Online Giving Setup](../donations/online-giving-setup.md) para ikonekta ang Stripe:

1. Mag-log in sa iyong Stripe dashboard at pumunta sa **Developers > API Keys** para hanapin ang iyong Publishable Key at Secret Key
2. Sa B1 Admin, pumunta sa **Settings**, i-click ang **Edit** sa seksyong **Giving**, at itakda ang **Provider** sa **Stripe**
3. I-paste ang Publishable Key sa **Public Key** at ang Secret Key sa **Secret Key**, suriin ang **Currency**, at i-click ang **Save**

Sinusuportahan din ng B1 ang **Kingdom Funding**, **Paystack** (para sa mga simbahan sa Africa) at **PawaPay** (mobile money sa Africa) bilang giving provider — tingnan ang [Online Giving Setup](../donations/online-giving-setup.md).

:::warning
Isang beses lang ipinapakita ng Stripe ang iyong Secret Key. Kopyahin at i-save ito bago umalis sa Stripe dashboard. Kung mawala ito, kailangan mong gumawa ng bago.
:::

## Hakbang 3: Magdagdag ng Giving Page sa Iyong Website

Gawing madaling mapuntahan ang pagbibigay sa pamamagitan ng pagdaragdag ng donation page sa iyong B1 website.

Sundan ang mga gabay na [Online Giving Setup](../donations/online-giving-setup.md) at [Managing Pages](../website/managing-pages.md) para:

1. Magdagdag ng tab na **Donation** sa iyong B1.church site (o elementong **Donation** sa isang page sa website builder)
2. Ang iyong giving URL ay magiging: `https://yoursubdomain.b1.church/donate`
3. Maaaring mag-give ang mga miyembro nang hindi naka-log in (public page) o mag-log in para sa mga naka-save na paraan ng bayad at kasaysayan ng donasyon
4. Para idiretso ang mga donor sa iisang fund, i-click ang **Giving Link** sa fund na iyon sa ilalim ng **Donations > Funds** para kopyahin ang link (o i-download ang QR code) na may nakatakdang fund at halaga. Para sa link ng mismong giving page, i-click ang **Giving Page Link** sa itaas ng Funds page
5. Lagyan ng tsek ang **Start as a recurring gift** sa alinmang dialog para magbukas ang form sa **Recurring**, halimbawa para sa panawagang "give monthly" (tingnan ang [Links That Start on a Recurring Gift](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Hakbang 4: Gumawa ng Test Donation

Bago mag-anunsyo sa iyong kongregasyon, subukan muna ang lahat.

1. Gumawa ng maliit na test donation para masubukan ang buong daloy
2. Suriin kung lumalabas ang donasyon sa B1 Admin sa ilalim ng **Donations > Batches**

:::tip
Para masubukan nang walang totoong singil, maaari mong i-save muna ang mga test key ng Stripe, pagkatapos palitan ang mga ito ng live key sa **Settings > Giving** bago mag-anunsyo sa kongregasyon.
:::

## Hakbang 5: Mag-anunsyo sa Iyong Kongregasyon

Ipaalam sa mga tao na maaari na silang mag-give online.

1. Ibahagi ang giving URL sa pamamagitan ng iyong website, email newsletter, bulletin, at social media
2. Maaari ring mag-give ang mga miyembro sa pamamagitan ng [B1 App](../../b1-church/giving/index.md) -- nakapaloob na ang feature ng giving

:::info
Ang mga miyembrong naka-log in ay maaaring mag-save ng paraan ng bayad, mag-set up ng paulit-ulit na donasyon, at tingnan ang kanilang kasaysayan ng giving. Gumagana rin ang anonymous giving -- walang kailangang login.
:::

## Hakbang 6: Patuloy na Pamamahala

Panatilihing updated ang iyong mga talaan ng donasyon at gumawa ng mga ulat sa buong taon.

1. Awtomatikong naitatala ang mga online na regalo. Gamitin ang [Import Missing Gifts](../donations/stripe-import.md) para mahuli ang anumang transaksyon sa Stripe o Kingdom Funding na hindi nag-sync -- i-click ang **Preview** para makita kung ano ang nawawala, pagkatapos ang **Import Missing**
2. [Tingnan ang mga ulat ng donasyon](../donations/donation-reports.md) sa ilalim ng **Donations > Summary** para subaybayan ang mga trend at kabuuan ng giving ayon sa fund
3. Suriin ang **Donations > Failed Gifts** para sa mga paulit-ulit na regalong na-decline ang card, at i-click ang **Retry** kapag na-update na ng donor ang kanilang paraan ng bayad
4. [Gumawa ng year-end giving statement](../donations/giving-statements.md) para sa mga tala sa buwis ng iyong mga donor

:::tip
Magpatakbo ng preview ng Import Missing Gifts bago isara ang bawat buwan para magtugma ang iyong mga talaan sa iyong gateway. Tingnan ang [Year-End Reports Guide](./year-end-reports.md) para sa buong proseso ng year-end.
:::

## Tapos Ka Na!

Tumatanggap na ng online na donasyon ang iyong simbahan. Maaaring mag-give ang mga miyembro sa pamamagitan ng iyong website, ng B1 App, o ng anumang device na may web browser. Lahat ng donasyon ay awtomatikong sinusubaybayan sa B1 Admin.

## Mga Kaugnay na Artikulo

- [Funds](../donations/funds.md) -- gumawa at mamahala ng mga kategorya ng donasyon
- [Giving Settings Reference](../donations/giving-settings.md) -- bawat provider, bayarin, at field ng statement, kasama ang **Transaction Fee** switch na nagpapakailangan sa mga donor na sagutin ang bayarin
- [Failed Gifts](../donations/failed-gifts.md) — ang nangyayari kapag na-decline ang card ng paulit-ulit na regalo
- [Batches](../donations/batches.md) -- ayusin ang mga donasyon sa mga grupo
- [Recording Donations](../donations/recording-donations.md) -- mano-manong ilagay ang cash at check na donasyon
- [Import Missing Gifts](../donations/stripe-import.md) -- ihatid ang mga online na transaksyon sa B1 Admin
- [Donation Reports](../donations/donation-reports.md) -- tingnan ang mga trend at kabuuan ng giving
- [Giving Statements](../donations/giving-statements.md) -- gumawa ng year-end na tax statement
- [Making Donations](../../b1-church/giving/making-donations.md) -- ang karanasan sa pagbibigay ng miyembro sa B1.church at sa B1 App
