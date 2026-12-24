---
title: "Pamamahala ng Mga Screen"
description: "Tingnan kung online at handa para sa Linggo ang mga FreePlay TV, pagkatapos palitan ang pangalan ng mga screen, ilipat ang mga ito sa ibang calendar, o i-sync ang mga ito sa FreePlay Admin."
---

# Pamamahala ng Mga Screen

<div class="article-intro">

Inililista ng **Screens** page sa FreePlay Admin ang bawat TV na nakapares sa simbahan mo, kasama ang kasalukuyang tumutugtog dito at kung handa ito para sa Linggo. Sinusundan ng bawat nakaiskedyul na screen ang isang calendar, at maaaring magbahagi ng iisang calendar ang maraming screen. Nagdaragdag at nag-e-edit ka ng mga calendar sa [Calendars page](./scheduling-the-calendar.md).

</div>

## Training Video

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Mag-sign in sa FreePlay Admin sa [admin.freeplay.church](https://admin.freeplay.church)
- [Magpares ng kahit isang screen](./pairing-a-screen.md)

</div>

## Ang Screens Page

Sa itaas, tatlong numero ang nagbibigay ng mabilisang pagsusuri ng kalusugan:

- **Online now** - Mga screen na nag-check in sa huling 15 minuto
- **Ready for Sunday** - Ilang nakaiskedyul na screen ang may lahat ng na-download hanggang sa darating na Linggo
- **Needs attention** - Mga screen na offline, kulang ang file, o nagpe-play ng mas lumang content dahil hindi maabot ang isang provider. Ang huling ito ay nagpapakita kung ilang event ang **couldn't be updated**

Ang subtitle sa ilalim ng pamagat ng page ang bumubuod nito, halimbawa **4 screens · 2 calendars · First Church**.

Sa ibaba nito, gamitin ang **Search screens** para makahanap ng screen ayon sa label, calendar, o kung ano ang tumutugtog. Pinapaliit ng mga filter chip ang listahan sa **All**, **Scheduled**, **Manual**, **Needs attention**, o isang calendar lamang. Lumipat sa pagitan ng **Table** at **Grid** view gamit ang toggle sa kanan; inaalala ng FreePlay Admin ang pinili mo sa browser na ito.

Bawat screen ay nagpapakita ng:

- **Label** - Ang pangalang ibinigay mo rito, kasama ang device model at bersyon ng FreePlay sa ilalim. Ang screen na naipares nang walang label ay nagbabasang **Unnamed screen**
- **Calendar** - Ang calendar na sinusundan ng nakaiskedyul na screen. Ang manual na screen ay nagpapakita ng **—**
- **Mode** - **Scheduled** o **Manual**
- **Now playing** - Ang nasa screen ngayon. Ang manual na screen ay nagpapakita ng **Manual · controlled with TV remote**
- **Ready through** - Ang petsang na-download na ng screen hanggang doon. Kung hindi na-download ang mga file, ang ipinapakita nito ay **N files missing** sa halip. Ang bagong screen ay nagpapakita ng **Waiting for first sync**, at ang manual na screen ay nagpapakita ng **—**
- **Last seen** - Kailan huling nag-check in ang screen, halimbawa **3 min ago**. Ang screen na hindi nag-check in nang 15 minuto ay nagpapakita ng **Offline · 3 hr ago**, at ang hindi pa nakakonekta kailanman ay nagpapakita ng **Never seen**

Gamitin ang **Present** (para sa nakaiskedyul na screen lamang) para patugtugin ang calendar ng screen sa browser mo, o ang **Edit** para baguhin ang mga setting nito. I-click ang label para buksan ang sariling page ng screen.

## Ang Saturday Email {#the-saturday-email}

Maaaring mag-email sa iyo ang FreePlay tuwing Sabado kapag hindi handa para sa Linggo ang isang screen sa isang calendar. Naka-off ito hanggang buksan mo:

1. Sa pahinang **Screens**, i-click ang **Saturday email**.
2. I-on ang **Send the email**.
3. Sa ilalim ng **Who gets it**, piliin ang mga tao. Mga taong may pahintulot na mamahala ng mga screen lamang ang nakalista.
4. I-click ang **Save**.

Walang ipinapadala kapag handa na ang lahat ng screen.

## Pagtingin sa Isang Screen

I-click ang label ng screen para buksan ang page nito. Sa kaliwa:

- Ang label, device model, at bersyon ng FreePlay ng screen, kasama ang mga pill para sa calendar nito (halimbawa **Lobby calendar**, na nagbubukas ng calendar na iyon) at mode nito
- Isang linya ng status: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, o **N files missing · last seen ...**
- **Present in browser** (para sa nakaiskedyul na screen lamang) - Patugtugin ang calendar ng screen na ito nang full screen sa browser, gaya ng itsura nito sa TV. Tingnan ang [Presenting from a Browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (para sa nakaiskedyul na screen lamang) - Sabihin sa TV na kumuha ng bagong content mula sa mga konektadong third-party provider (gaya ng bagong ilagay na Dropbox o Google Drive file) sa susunod nitong 5-minutong check-in
- **Edit** - Palitan ang label, calendar, o mode
- **More** > **Unpair** - Idiskonekta ang TV. Babalik ito sa pagpapakita ng pairing code
- **Paired** - Ang petsang naipares ang TV

Ang natitirang bahagi ng page ay may mga section na ito:

- **Now and next** (mga nakaiskedyul na screen) - Ang tumutugtog ngayon at hanggang kailan, kasunod ang hanggang anim na paparating na item mula sa susunod na 7 araw. Kung walang nakaiskedyul, ipinapakita nito ang default loop at kung kailan magsisimula ang susunod na iskedyul, o **Nothing (screen is dark)**. I-click ang **Open Lobby calendar** (pinangalanan ayon sa calendar ng screen) para tumalon dito
- **Manual mode** (mga manual na screen) - Paalala na may pumipili ng content gamit ang remote, at na ang **Edit** ay naglilipat ng screen sa **Scheduled**
- **Downloads** (mga nakaiskedyul na screen) - **Ready through** na may petsa kapag na-download na ang lahat, o table ng mga nawawalang file. Ang screen na hindi pa nag-check in ay nagsasabing **This screen hasn't reported its downloads yet**
- **Device** - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (gaano kadalas nag-check in ang TV at ang kasalukuyang manifest revision nito), **Storage** (nagamit at libre), **Last seen**, at **Mode**
- **Recent** - Ang pinakabagong aktibidad na iniulat ng screen, hanggang sampung entry

:::tip
Kung may ipinapakitang nawawalang file ang screen, tiyaking online ito at may libreng storage. Awtomatikong dina-download ng TV ang mga nawawalang file sa susunod nitong pag-check in.
:::

## Pag-edit ng Screen {#editing-a-screen}

1. I-click ang **Edit** sa tabi ng screen, o sa page nito.
2. Baguhin ang **Label**, **Calendar**, o **Mode** (**Scheduled** o **Manual**).
3. I-click ang **Save**.

Ang pagpili ng ibang calendar ay naglilipat ng screen dito. Ang pagpili ng **Manual** ay nagpapatay sa field na **Calendar**, dahil hindi sumusunod sa calendar ang manual na screen. Maaari ka ring gumawa ng calendar mula rito gamit ang **＋ New calendar…** at isang **New calendar name**.

## Mga Kaugnay na Artikulo

- **[Pairing a Screen](./pairing-a-screen.md)** - Magdagdag ng bagong TV
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Magdagdag ng mga calendar, itakda kung ano ang tutugtog ng bawat isa, at ang default loop nito
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - Ano ang ibig sabihin ng petsang "Ready through" sa mismong TV
