---
title: "Pamamahala ng mga Screen at Group"
description: "Tingnan kung online at handa para sa Linggo ang FreePlay TV, i-edit ang screen settings, at mag-set up ng grupong may iisang kalendaryo sa FreePlay Admin."
---

# Pamamahala ng mga Screen at Group {#managing-screens-and-groups}

<div class="article-intro">

Ipinapakita ng pahinang **Mga Screen** sa FreePlay Admin ang bawat TV na naka-pair sa simbahan mo, kasama ang kasalukuyang pinapatugtog nito at kung handa na ito para sa Linggo. Dito mo rin pinamamahalaan ang mga **screen group**. Ang mga screen sa iisang group ay nagbabahagi ng iisang kalendaryo at iisang default loop.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Mag-sign in sa FreePlay Admin sa [admin.freeplay.church](https://admin.freeplay.church)
- [I-pair ang kahit isang screen](./pairing-a-screen.md)

</div>

## Ang Pahinang Screens {#the-screens-page}

Sa itaas, tatlong numero ang nagbibigay ng mabilisang pagsusuri sa kalusugan:

- **Online ngayon** -- Mga screen na nag-check in sa huling 15 minuto
- **Handa para sa Linggo** -- Ilan sa mga naka-schedule na screen ang nakadownload na ng lahat hanggang sa darating na Linggo
- **Nangangailangan ng atensyon** -- Mga screen na offline o kulang ang mga file

Ang subtitle sa ilalim ng pamagat ng pahina ang nagbubuod nito, halimbawa **4 screens in 2 groups · First Church**.

Sa ibaba nito, gamitin ang **Maghanap ng screen** para mahanap ang screen ayon sa label, group, o kung ano ang pinapatugtog nito. Pinapaliit ng mga filter chip ang listahan sa **Lahat**, **Naka-iskedyul**, **Manual**, **Nangangailangan ng atensyon**, o isang partikular na group. Lumipat sa pagitan ng mga view na **Table** at **Grid** gamit ang toggle sa kanan; naaalala ng FreePlay Admin ang pinili mo sa browser na ito.

Ipinapakita ng bawat screen ang:

- **Label** -- Ang pangalang ibinigay mo, kasama ang modelo ng device at bersyon ng FreePlay sa ilalim nito. Ang screen na naipares nang walang label ay nagpapakitang **Unnamed screen**
- **Group**
- **Mode** -- **Naka-iskedyul** o **Manual**
- **Kasalukuyang pinapatugtog** -- Ang nasa screen ngayon. Ang mga manual screen ay nagpapakitang **Classroom · pinipindot ng guro ang Start**
- **Handa hanggang** -- Ang petsang nadownload na ng screen. Kung hindi nadownload ang mga file, ipapakita nito ang **N nawawalang file** sa halip. Ang bagong screen ay magpapakitang **Naghihintay sa unang sync**, at ang manual na screen ay magpapakitang **n/a**
- **Huling nakita** -- Kailan huling nag-check in ang screen, halimbawa **3 min ago**. Ang screen na hindi nag-check in nang 15 minuto ay magpapakitang **Offline**, at ang hindi pa nakakakonekta kailanman ay magpapakitang **Hindi pa nakita kailanman**

Gamitin ang **I-present** (para lamang sa naka-iskedyul na screen) para i-play ang kalendaryo ng screen sa browser mo, o ang **I-edit** para baguhin ang mga setting nito. I-click ang label para buksan ang sariling pahina ng screen.

## Pagtingin sa Isang Screen {#viewing-a-screen}

I-click ang label ng screen para buksan ang pahina nito. Sa kaliwa:

- Ang label ng screen, modelo ng device, at bersyon ng FreePlay, na may mga pill para sa group at mode nito
- Isang linya ng status: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, o **N files missing · last seen ...**
- **I-present sa browser** (para lamang sa naka-iskedyul na screen) -- I-play ang kalendaryo ng screen na ito nang full screen sa browser mo, gaya ng itsura nito sa TV. Tingnan ang [Presenting from a Browser](./scheduled-playback.md#presenting-from-a-browser)
- **I-edit** -- Baguhin ang label, group, o mode
- **Higit pa** > **I-unpair** -- Idiskonekta ang TV. Babalik ito sa pagpapakita ng pairing code
- **Paired** -- Ang petsa kung kailan naipares ang TV

Ang natitira sa pahina ay may mga seksyong ito:

- **Ngayon at susunod** (para sa naka-iskedyul na screen) -- Ano ang pinapatugtog ngayon at hanggang kailan, kasunod ng hanggang anim na paparating na item mula sa susunod na 7 araw. Kung walang naka-schedule, ipinapakita nito ang default loop at kung kailan magsisimula ang susunod na schedule, o **Nothing (screen is dark)**. I-click ang **Buksan ang kalendaryo** para pumunta sa kalendaryo ng group na ito
- **Manual mode** (para sa manual na screen) -- Paalala na may pumipili ng content gamit ang remote, at na ang **I-edit** ay nagpapalipat sa screen sa **Naka-iskedyul**
- **Mga Download** (para sa naka-iskedyul na screen) -- **Handa hanggang** ng isang petsa kapag nadownload na ang lahat, o talahanayan ng mga file na nawawala. Ang screen na hindi pa nag-check in ay nagsasabing **This screen hasn't reported its downloads yet**
- **Device** -- **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Polls** (gaano kadalas nag-check in ang TV), **Storage** (nagamit at natitira), **Last seen**, at **Mode**
- **Recent** -- Ang pinakabagong aktibidad na iniulat ng screen, hanggang sampung entry

:::tip
Kung may nawawalang file ang isang screen, siguraduhing online ito at may natitirang storage. Idodownload ng TV ang mga nawawalang file nang kusa sa susunod nitong pag-check in.
:::

## Pag-edit ng Screen {#editing-a-screen}

1. I-click ang **I-edit** sa tabi ng screen, o sa pahina nito.
2. Baguhin ang **Label**, **Group**, o **Mode** (**Naka-iskedyul** o **Manual**).
3. I-click ang **I-save**.

Kapag inilipat ang screen sa ibang group, lilipat ito sa kalendaryo ng group na iyon. Kapag pinili mo ang **Manual**, na-o-off ang field na **Group**, dahil hindi sumusunod sa kalendaryo ang manual na screen. Maaari ka ring gumawa ng group mula rito gamit ang **＋ New group…**.

## Mga Screen Group {#screen-groups}

Ang screen group ay isang set ng mga screen na nagpapatugtog ng parehong bagay sa parehong oras, gaya ng "Lobby" o "Kids Wing". May sariling kalendaryo ang bawat group at maaaring magkaroon ng **default loop** na tumatakbo kapag walang naka-schedule.

Para pamahalaan ang mga group, i-click ang **Mga Group** sa itaas ng pahinang **Mga Screen**. Ipinapakita ng listahang **Mga screen group** ang **Pangalan** ng bawat group, kung ilang **Screens** ang nasa loob nito, at ang **Default loop** nito (o **Wala — mamamatay ang screen**). I-click ang **Mga Screen** para bumalik.

### Pagdagdag ng Group {#adding-a-group}

1. Sa view na **Mga screen group**, i-click ang **Magdagdag ng group**.
2. Ilagay ang **Pangalan**, halimbawa "Lobby".
3. Pumili ng playlist para sa **Default loop**, o iwan sa **Wala — mamamatay ang screen**.
4. I-click ang **I-save**.

Maaari ka ring gumawa ng group habang nagpa-pair ng screen sa pamamagitan ng pagpili ng **＋ New group…** sa field na **Group**.

### Pag-edit o Pagbura ng Group {#editing-or-deleting-a-group}

1. I-click ang **I-edit** sa tabi ng group.
2. Baguhin ang pangalan o default loop, pagkatapos i-click ang **I-save**.
3. Para alisin ang group, i-click ang **Burahin** at kumpirmahin.

:::warning
Kapag binura ang isang group, mabubura rin ang schedule nito. Mamamatay ang mga screen sa group na iyon hanggang ilipat mo sila sa ibang group.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- **[Pairing a Screen](./pairing-a-screen.md)** -- Magdagdag ng bagong TV
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** -- Itakda kung ano ang pinapatugtog ng bawat group at ang default loop nito
- **[Scheduled Playback on the TV](./scheduled-playback.md)** -- Ano ang ibig sabihin ng petsang "Ready through" sa mismong TV
