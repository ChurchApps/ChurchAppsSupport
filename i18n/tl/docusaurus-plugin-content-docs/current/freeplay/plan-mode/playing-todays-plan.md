---
title: "Pag-play ng Plano ng Ngayon"
description: "Gamitin ang screen ng Today's Plan sa FreePlay TV: i-download ang kasalukuyang service plan, pindutin ang Start Plan, alamin kung paano ito nire-refresh, at i-off ang Plan Mode kapag tapos ka na."
---

# Pag-play ng Plano ng Ngayon

<div class="article-intro">

Kapag sinusundan na ng TV ang isang uri ng plan mula sa B1 Admin, may item na **Today's Plan** sa itaas ng sidebar. Binubuksan nito ang screen ng pag-download ng plan, kung saan kinukuha ng FreePlay ang media ng kasalukuyang plan at pinipindot ng volunteer ang **Start Plan** kapag magsisimula na ang klase. Sakop ng pahinang ito ang screen na iyon, kung paano nananatiling updated ang plan, at kung paano itigil ang pagsunod sa isang plan.

</div>

## Training Video

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-pair ang TV sa isang uri ng plan sa B1 Admin. Tingnan ang [Pairing Your Device](./device-pairing.md)
- Siguraduhing may naka-iskedyul na plan para sa uri ng planong iyon sa B1 Admin

</div>

## Ang Screen ng Today's Plan

Piliin ang **Today's Plan** sa itaas ng sidebar. Ilo-load ng FreePlay ang kasalukuyang plan para sa uri ng plan ng TV at ipapakita ang:

- Ang cover image ng plan, kung mayroon
- Ang **title** ng plan (o **Service Plan** kung wala itong pamagat) at ang **service date** nito
- **Downloading item X of Y** habang sine-save ang mga file ng plan sa TV
- Ang button na **Start Plan** kapag na-download na ang lahat ng file
- Ang numero ng bersyon ng FreePlay sa maliit na teksto sa ibaba

Nakatago ang sidebar habang bukas ang screen na ito para mapuno ng plan ang TV. Pindutin ang **Back** para mabuksan ito.

:::tip
Dina-download din ng FreePlay ang kasalukuyang plan sa background tuwing magsisimula ang app, kaya kadalasang handa na ang mga file bago mo pa buksan ang **Today's Plan**.
:::

## Pagsisimula ng Playback

1. Hintayin na lumabas ang **Start Plan**.
2. Pindutin ang **Select** sa remote mo.
3. Bubuksan ang player kasama ang mga item ng plan ayon sa pagkakasunod. Gamitin ang remote gaya ng nakasaad sa [Playing Content](../content-providers/playing-content.md). Pindutin ang **Up** para tumalon sa anumang item, at ang **Back** para bumalik sa screen ng pag-download ng plan.

## Paano Nananatiling Kasalukuyan ang Plan

- Habang bukas ang screen na **Today's Plan**, sinusuri ng FreePlay muli ang plan kada oras at dina-download ang anumang nagbago.
- Tuwing linggo, kapag may bagong kasalukuyang plan ang B1 Admin para sa uri ng plan, kusang kinukuha ito ng TV. Hindi na kailangang i-pair muli ang TV.
- Nakalista rin ang mga na-download na plan sa ilalim ng **Settings > Downloads**, kaya maaari mong i-replay o burahin ang isang plan. Tingnan ang [Downloads and Storage](../getting-started/downloads-and-storage.md).

## Kapag Hindi Mai-load ang Plan

- Kung may nai-save nang plano ang TV, iniaalok nito ang isang iyon na may tala na **Couldn't check for a newer plan. This is the one saved on this TV.**
- **The plan could not be loaded** kasama ang **Make sure a plan is scheduled for this plan type** ay nangangahulugang walang kasalukuyang plan ang B1 Admin para sa uri ng plan na iyon. Mag-iskedyul ng isa, saka piliin ang **Try Again**.
- **You're offline** (**Internet access is currently unavailable**) ay nangangahulugang hindi maabot ng TV ang internet. Kung na-download na ang plan dati, pindutin ang **Play Downloaded Content** para i-play pa rin ito. Tingnan ang [Troubleshooting FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## Pagkonekta ng B1.Church bilang Provider {#connecting-b1church-as-a-provider}

Ang provider ng content na B1.Church ay nag-aalok ng parehong kasalukuyang plan nang walang daloy ng pairing code:

1. Buksan ang **Settings > Providers** at piliin ang **B1.Church**.
2. Sundin ang mga hakbang na **Connect to B1.Church** sa screen (i-scan ang QR code o bisitahin ang address na ipinapakita, at ilagay ang code). Tingnan ang [Connecting to Providers](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Kung ang pag-apruba sa B1 Admin ay nagtatalaga rin ng uri ng plan sa TV na ito, ipapakita ng FreePlay ang **Connected!** at bubuksan ang screen ng pag-download ng plan. Mula noon ay lalabas na ang **Today's Plan** sa sidebar.

Kapag nakakonekta na ang B1.Church, may switch na **Auto-Download Today's Lesson** ang screen nitong **Provider Settings** (*Gamitin ang provider na ito bilang pinagmulan ng aralin ngayon at i-pre-download ang mga file*). Kapag in-on ito, ang B1.Church ang magiging pinagmulan ng **Today's Plan** at agad na dina-download ang kasalukuyang plan. Ipinapakita lamang ang switch na ito para sa B1.Church, dahil ito lamang ang provider sa TV na makapagbibigay ng plan.

## Pag-off ng Plan Mode

Walang button na unpair para sa Plan Mode sa TV; nananatiling nagbabasang **Not paired** ang hilerang **Pair to a calendar** sa **Settings** habang sumusunod ang TV sa plan. Para itigil ang pagsunod sa plan:

- **Sa B1 Admin**, alisin ang screen mula sa **Profile > Devices**. Hihinto ang TV sa pagtanggap ng plan para sa uri ng plan na iyon.
- **Sa TV**, kung nakakonekta ang B1.Church bilang provider, buksan ang **Settings > Providers > B1.Church** at i-off ang **Auto-Download Today's Lesson**. Kinakalimutan ng FreePlay ang kasalukuyang plan at aalis ang **Today's Plan** sa sidebar.
- **I-pair ang TV sa kalendaryo sa halip.** Ang TV na naka-pair sa kalendaryo ay laging nagbubukas sa scheduled player. Tingnan ang [Pairing a Screen](../scheduled-mode/pairing-a-screen.md).

## Mga Kaugnay na Artikulo

- **[Pairing Your Device](./device-pairing.md)** - I-pair ang TV sa uri ng plan gamit ang apat na letrang code
- **[Playing Content](../content-providers/playing-content.md)** - Mga remote control habang nagpe-playback
- **[Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md)** - I-play ang kasalukuyang plan sa takdang oras nang walang pumipindot ng Start
