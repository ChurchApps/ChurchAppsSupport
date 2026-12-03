---
title: "Pagkonekta ng Provider at Pagbuo ng Playlist"
description: "I-set up ang konektadong content provider sa FreePlay Admin, pagkatapos gumawa, mag-ayos, at mag-preview ng playlist para sa naka-iskedyul na TV screen."
---

# Pagkonekta ng Provider at Pagbuo ng Playlist

<div class="article-intro">

Ang playlist ay isang loop ng mga larawan at video na inilalagay mo sa kalendaryo. Sa FreePlay Admin, ikokonekta mo nang minsan ang iyong mga content provider para sa buong simbahan. Pagkatapos, bubuo ka ng mga playlist sa pamamagitan ng pagpili ng mga file mula sa mga provider na iyon.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Mag-sign in sa FreePlay Admin sa [admin.freeplay.church](https://admin.freeplay.church)
- Magkaroon ng login para sa anumang account ng provider na nais mong ikonekta, gaya ng Dropbox o OneDrive

</div>

## Pagkonekta ng Mga Provider {#connecting-providers}

Nakalista sa pahinang **Providers** ang iyong mga pinagmumulan ng content sa dalawang seksyon:

- **Connected** - Mga provider na maaari mong gamitin ngayon. Ang mga pampublikong provider na hindi nangangailangan ng sign-in, gaya ng Lessons.church at Bible Project, ay laging nakalista rito bilang **Public · no sign-in needed**. Ang mga naka-link na account ay nagpapakita ng **Account linked** at kung kailan mag-e-expire ang link.
- **Available** - Mga provider na kailangan mo munang mag-sign in bago magamit.

Para ikonekta ang isang provider:

1. Pumunta sa **Providers**.
2. Hanapin ang provider sa ilalim ng **Available** at i-click ang **Connect**.
3. Mag-sign in sa iyong account sa provider na iyon:
   - Ang **Dropbox**, **Google Drive**, **OneDrive**, at **GO! Curriculum** ay nagbubukas ng sign-in popup. Sinasabi ito ng row, halimbawa **Sign in with Google · opens a popup**. Kung walang lumabas, payagan ang mga popup para sa admin.freeplay.church. Ang pagsasara ng popup ay nagkakansela ng sign-in.
   - Ang **SignPresenter** at **B1.Church** ay nagpapakita ng link at code. Bisitahin ang link, ilagay ang code (may copy button sa tabi nito), at aprubahan ang access. Sinasabi ng dialog na **Waiting for you to authorize...** at kusang nag-a-update kapag tapos ka na.
4. Kapag nakita mo ang **Account linked successfully!**, lilipat ang provider sa **Connected**.

Hanggang tatlong aksyon ang available para sa mga naka-connect na provider:

- **Browse** - Tingnan ang mga folder ng provider sa isang dialog, ang parehong view na makikita mo kapag nagdaragdag ng mga item sa playlist
- **Refresh** - I-renew ang sign-in ng provider. Lumalabas lamang para sa mga naka-link na account
- **Unlink** - Idiskonekta agad ang account, nang walang kumpirmasyon. Nananatili ang mga playlist na gumagamit ng mga file nito, pero hindi na makakakuha ng mga file ang mga screen hanggang muli mo itong ikonekta

Ang mga pampublikong provider ay may **Browse** lamang, dahil walang sign-in na kailangan.

:::info
Ang mga koneksyon ng provider sa FreePlay Admin ay pag-aari ng buong simbahan, hindi ng isang tao o isang TV lamang. Nakukuha ng mga naka-iskedyul na screen ang kanilang mga file sa pamamagitan ng mga koneksyong ito, kaya hindi mo kailangang mag-sign in sa bawat provider sa bawat TV.
:::

Ang **FreeShow** ay nakalista bilang **On your church network · each TV finds it itself**. Walang kailangang ikonekta para dito sa FreePlay Admin.

### Mga Custom Provider {#custom-providers}

Kung naglalathala ang iyong simbahan ng sarili nitong media library bilang provider file (isang `.json` file sa isang `https://` address), idagdag ito sa seksyong **Custom** sa ibaba ng pahinang **Providers**. Kailangan mo ng permiso na **Edit Church Settings** para magdagdag, mag-reload, o mag-alis ng isa.

1. I-click ang **Add custom provider**.
2. I-paste ang address ng file sa **Provider JSON URL** at i-click ang **Add provider**. Ilo-load at susuriin muna ng FreePlay Admin ang file at sasabihan ka kung hindi ito magagamit. Binubuksan ng link na **How to make one** ang [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Lilitaw ang provider sa mga listahan ng provider na may tag na **Custom**. Ikonekta ito gaya ng ibang provider. Ang provider na hindi nangangailangan ng sign-in ay handa nang i-browse agad.

Ipinapakita ng bawat custom provider sa seksyong **Custom** ang pangalan at address nito. Kinukuha ng **Reload** ang mga pagbabago pagkatapos mong i-edit ang file, at inaalis ito ng **Remove** pagkatapos mong kumpirmahin. Tumitigil sa pag-load ng mga ito ang mga screen na naka-schedule sa isa sa mga folder nito. Ang **Couldn't reach this URL · the last saved copy is in use** ay nangangahulugang hindi na-load ang file noong huling sinubukan ito ng FreePlay Admin.

Ang listahan ay ibinabahagi sa B1 Admin: ang custom provider na idaragdag dito ay lumalabas din sa Content Providers settings ng B1 Admin, at ang idaragdag doon ay lumalabas dito. Tingnan ang [Pagdaragdag ng Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Ang Pahina ng Mga Playlist

Ipinapakita ng pahinang **Playlists** ang bawat playlist sa isang table na may **Name** nito, bilang ng **Items**, kabuuang **Duration**, **Used by** (**Default loop · Lobby** para sa isang grupo, **2 schedules**, o **Not scheduled**), at kung kailan ito huling **Updated**. Gamitin ang **Search playlists** para i-filter ang listahan. Ang bawat hilera ay may mga aksyong ito:

- **Present** - I-play ang playlist nang full screen sa iyong browser. Lumalabas lamang kapag may item ang playlist
- **Edit** - Buksan ang editor ng playlist. Ganoon din ang ginagawa ng pag-click sa pangalan
- **Duplicate** - Gumawa ng kopya na may pangalang "(copy)" at buksan ito

## Paggawa ng Playlist

1. Pumunta sa **Playlists** at i-click ang **Add playlist**.
2. Maglagay ng **Name**, halimbawa "Welcome loop".
3. I-click ang **Add playlist**. Bubukas ang editor ng playlist.

## Pagdaragdag ng Mga Item

Ipinapakita ng editor ng playlist ang **Items** ng iyong playlist sa kaliwa at ang **Add from provider** sa kanan.

1. Sa kanan, pumili ng tab ng provider. Nakalista lamang ang mga naka-connect na provider. Para magdagdag ng isa pang pinagmulan, i-click ang **Connect another**, na magbubukas sa pahinang **Providers**.
2. I-click ang mga folder para pumasok sa loob. Gamitin ang breadcrumb trail para bumalik paitaas. Ang folder na walang laman ay nagsasabing **Nothing in this folder.**
3. I-click ang isang file para idagdag ito sa dulo ng playlist. Ang bawat file card ay nagsasabing **Image**, **Video**, o **Audio**, kasama ang haba kapag iniulat ito ng provider. Ang mga file na nasa playlist na ay minamarkahan ng tsek.
4. Para idagdag ang lahat ng nasa kasalukuyang folder nang sabay-sabay, i-click ang **Add all**. Ipinapakita ng button kung ilang file ang wala pa sa playlist, halimbawa **Add all (6)**.
5. I-click ang **Save** sa itaas ng editor. Ang buod doon ay nagsasabing **Items · 8 · 2:30**.

:::warning
Hindi nase-save ang mga pagbabago hangga't hindi mo i-click ang **Save**. I-click ang **Cancel** para umalis nang hindi nagse-save.
:::

## Pag-aayos ng Mga Item

Sa listahan ng **Items** sa kaliwa:

- **Reorder** - I-drag ang item sa pamamagitan ng handle nito sa kaliwa
- **Image timing** - Ipinapakita ang mga larawan nang 10 segundo bilang default. Palitan ang bilang ng segundo sa tabi ng larawan (1 segundo ang pinakamababa)
- **Videos** - Ipinapakita ng mga video ang **Plays to end** at tumatakbo sa buong haba nila, kasunod ang haba nila kapag iniulat ito ng provider
- **Remove** - Alisin ang isang item sa playlist

Ipinapakita ng bawat item ang thumbnail, pamagat, at pinanggalingan nito, halimbawa **Dropbox · Lobby / welcome.jpg**. Ipinapakita ng buod sa itaas ang bilang ng mga item at ang kabuuang haba ng playlist, kasama ang iniulat na haba ng bawat video kung mayroon.

## Pagpapalit ng Pangalan, Pagkopya, at Pagbura

Ipinapakita ng panel sa kaliwang bahagi ng editor ang isang stack ng unang tatlong thumbnail, ang bilang ng item at kabuuang haba, at kung saan ginagamit ang playlist: isang pill na **Default loop · Lobby** para sa bawat grupong umuulit dito, at **Used by 2 schedules** o **Not on a schedule yet**, kasama kung kailan ito huling na-save. Mayroon din itong mga aksyong ito:

- **Present** - I-play ang playlist sa iyong browser. Naka-off habang walang laman ang playlist
- **Rename** - Palitan ang pangalan ng playlist. Agad na nase-save ang bagong pangalan
- **Duplicate** - Gumawa ng kopya para i-edit nang hiwalay
- **Delete** - Alisin ang playlist pagkatapos mong kumpirmahin. Ang mga schedule na nagpe-play nito ay babalik sa default loop ng grupo

## Pag-present ng Playlist sa Iyong Browser

I-click ang **Present** para i-play ang playlist nang full screen sa iyong browser. Kapaki-pakinabang ito para sa pag-preview ng playlist, o para patakbuhin ito mula sa laptop na nakakonekta sa projector. Umuulit ang playlist. Igalaw ang mouse para ipakita ang control bar, na nagsasabi halimbawa ng **Welcome loop · 2 of 8 — Welcome.jpg** na may **Next:** at progress bar, at kusang nagtatago pagkalipas ng ilang segundo. Gamitin ang mga key na ito:

| Key | Aksyon |
|---|---|
| **Espasyo** | I-pause o ipagpatuloy |
| **←** / **→** | Nakaraan o susunod na item |
| **F** | I-toggle ang fullscreen |
| **Esc** | Lumabas |

## Mga Kaugnay na Artikulo

- **[Pag-iiskedyul ng Kalendaryo](./scheduling-the-calendar.md)** - Ilagay ang iyong playlist sa kalendaryo ng isang screen group
- **[Pamamahala ng Screen at Grupo](./managing-screens.md)** - Itakda ang isang playlist bilang default loop ng grupo
- **[Content Providers](../content-providers/index.md)** - Mga provider na maaari mong ikonekta mismo sa TV
