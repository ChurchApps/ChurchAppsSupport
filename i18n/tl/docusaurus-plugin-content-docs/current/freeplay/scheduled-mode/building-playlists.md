---
title: "Pagkonekta ng mga Provider at Pagbuo ng mga Playlist"
description: "I-set up ang mga nakakonektang content provider sa FreePlay Admin, saka bumuo, mag-ayos, at mag-preview ng mga playlist para sa mga naka-iskedyul na TV screen."
---

# Pagkonekta ng mga Provider at Pagbuo ng mga Playlist

<div class="article-intro">

Ang playlist ay tuloy-tuloy na loop ng mga larawan at video na inilalagay mo sa kalendaryo. Sa FreePlay Admin, ikokonekta mo ang iyong mga content provider nang isang beses para sa buong simbahan. Pagkatapos, bubuo ka ng mga playlist sa pamamagitan ng pagpili ng mga file mula sa mga provider na iyon.

</div>

## Training Video

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Mag-sign in sa FreePlay Admin sa [admin.freeplay.church](https://admin.freeplay.church)
- Ihanda ang login ng anumang account ng provider na gusto mong ikonekta, gaya ng Dropbox o OneDrive

</div>

## Pagkonekta ng mga Provider {#connecting-providers}

Inililista ng pahinang **Providers** ang iyong mga content source sa mga seksyon:

- **Connected** - Mga provider na magagamit mo na ngayon. Ang mga pampublikong provider na hindi nangangailangan ng sign-in, tulad ng Lessons.church at Bible Project, ay palaging nakalista rito bilang **Public · no sign-in needed**. Ang mga naka-link na account ay nagpapakita ng **Account linked** at kung kailan mag-e-expire ang link.
- **Available** - Mga cloud provider na kailangan mong pagsignan bago mo magamit.
- **Local network** - Mga provider na LAN lamang, gaya ng **FreeShow** (**On your church network · each TV finds it itself**), na hindi nangangailangan ng pag-sign in sa pamamagitan ng FreePlay Admin.
- **Custom** - Ang sarili mong mga custom provider `.json` file ng simbahan.

Para ikonekta ang isang provider:

1. Pumunta sa **Providers**.
2. Hanapin ang provider sa ilalim ng **Available** at i-click ang **Connect**.
3. Mag-sign in sa account mo sa provider na iyon:
   - Ang **Dropbox**, **Google Drive**, **OneDrive**, at **GO! Curriculum** ay nagbubukas ng sign-in popup. Sinasabi ito ng row, halimbawa **Sign in with Google · opens a popup**. Kung walang lumabas, payagan ang popups para sa admin.freeplay.church. Ang pagsasara ng popup ay kumakansela sa sign-in.
   - Ang **SignPresenter** at **B1.Church** ay nagpapakita ng link at code. Bisitahin ang link, ilagay ang code (may button na copy sa tabi nito), at aprubahan ang access. Sinasabi ng dialog na **Waiting for you to authorize...** at kusa itong nag-a-update kapag tapos ka na.
4. Kapag nakita mo ang **Account linked successfully!**, lilipat ang provider sa **Connected**.

May hanggang tatlong aksyon ang mga nakakonektang provider:

- **Browse** - Tingnan ang mga folder ng provider sa isang dialog, katulad ng makikita mo kapag nagdaragdag ng item sa playlist
- **Refresh** - I-renew ang sign-in ng provider at kumpirmahin gamit ang status message. Lumalabas lamang para sa mga naka-link na account
- **Unlink** - Idiskonekta ang account pagkatapos mong kumpirmahin. Mananatili ang mga playlist na gumagamit ng mga file nito, pero hindi na makakakuha ng mga file ang mga screen hanggang muli mo itong ikonekta

Kung nagpapakita ang isang provider ng **Sign-in expired · reconnect so screens can keep updating**, i-click ang **Reconnect** at mag-sign in muli. Patuloy na nagpe-play ang mga screen ng mga na-download na nila habang naghihintay.

Ang mga pampublikong provider ay may **Browse** lamang, dahil walang kailangang i-sign in.

:::info
Ang mga koneksyon ng provider sa FreePlay Admin ay pag-aari ng buong simbahan, hindi ng isang tao o isang TV lamang. Nakukuha ng mga naka-iskedyul na screen ang mga file nila sa pamamagitan ng mga koneksyong ito, kaya hindi mo kailangang mag-sign in sa bawat provider sa bawat TV.
:::

### Mga Custom Provider {#custom-providers}

Kung naglalathala ang simbahan mo ng sarili nitong media library bilang file ng provider (isang `.json` file sa `https://` address), idagdag ito sa seksyong **Custom** sa ibaba ng pahinang **Providers**. Kailangan mo ng permiso na **Edit Church Settings** para magdagdag, mag-refresh, o mag-alis ng isa.

1. I-click ang **Add custom provider**.
2. I-paste ang address ng file sa **Provider JSON URL** at i-click ang **Add provider**. Ilo-load at susuriin muna ng FreePlay Admin ang file at sasabihin sa iyo kung hindi ito magagawa. Bubuksan ng link na **How to make one** ang [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Lalabas ang provider sa mga listahan ng provider na may tag na **Custom**. Ikonekta ito gaya ng ibang provider. Ang hindi nangangailangan ng sign-in ay handa nang i-browse agad.

Ipinapakita ng bawat custom provider sa seksyong **Custom** ang pangalan at address nito. Kinukuha ng **Refresh** ang mga pagbabago pagkatapos mong i-edit ang file, at inaalis ito ng **Remove** pagkatapos mong kumpirmahin. Titigil sa pag-load ng mga file mula rito ang mga screen na naka-iskedyul sa isa sa mga folder nito. Ang **Couldn't reach this URL · the last saved copy is in use** ay nangangahulugang hindi na-load ang file noong huling sinubukan ito ng FreePlay Admin.

Ibinabahagi ang listahan sa B1 Admin: lalabas din sa mga Content Providers setting ng B1 Admin ang custom provider na idinagdag dito, at lalabas dito ang idinagdag doon. Tingnan ang [Adding a Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Ang Pahinang Playlists

Inililista ng pahinang **Playlists** ang bawat playlist sa isang table na may **Name** nito, bilang ng **Items**, kabuuang **Duration**, **Used by** (**Default loop · Lobby** para sa kalendaryo, **2 calendar events**, o **Not on a calendar**), at kung kailan ito huling **Updated**. Gamitin ang **Search playlists** para i-filter ang listahan. Bawat hilera ay may mga aksyong ito:

- **Present** - I-play ang playlist nang full screen sa browser mo. Lumalabas lamang kapag may item ang playlist
- **Edit** - Buksan ang playlist editor. Ganoon din ang gagawin ng pag-click sa pangalan
- **Duplicate** - Gumawa ng kopyang pinangalanang "(copy)" at buksan ito

## Paggawa ng Playlist

1. Pumunta sa **Playlists** at i-click ang **Add playlist**.
2. Ilagay ang **Name**, halimbawa "Welcome loop".
3. I-click ang **Add playlist**. Bubukas ang playlist editor.

## Pagdaragdag ng mga Item

Ipinapakita ng playlist editor ang mga **Items** ng playlist mo sa kaliwa at ang **Add from provider** sa kanan.

1. Sa kanan, pumili ng tab ng provider. Nakalista lamang ang mga nakakonektang provider. Para magdagdag ng ibang pinagmulan, i-click ang **Connect another**, na magbubukas sa pahinang **Providers**.
2. I-click ang mga folder para pumasok sa loob. Gamitin ang breadcrumb trail para bumalik sa itaas. Ang folder na walang laman ay nagsasabing **Nothing in this folder.**
3. I-click ang file para idagdag ito sa dulo ng playlist. Ang bawat file card ay nagsasabing **Image**, **Video**, o **Audio**, kasama ang haba nito kapag iniulat ito ng provider. Ang mga file na nasa playlist na ay minamarkahan ng check.
4. Para idagdag ang lahat ng nasa kasalukuyang folder nang sabay, i-click ang **Add all**. Ipinapakita ng button kung ilang file ang hindi pa nasa playlist, halimbawa **Add all (6)**.
5. I-click ang **Save** sa itaas ng editor. Ang buod doon ay nagbabasang **Items · 8 · 2:30**.

:::warning
Hindi nase-save ang mga pagbabago hangga't hindi mo ina-click ang **Save**. Kapag may hindi pa nase-save na pagbabago, ang buod ay nagbabasang **Unsaved changes**. I-click ang **Discard changes** para ibalik ang playlist sa huling na-save na bersyon nito.
:::

## Pag-aayos ng mga Item

Sa listahang **Items** sa kaliwa:

- **Reorder** - I-drag ang item gamit ang handle nito sa kaliwa
- **Image timing** - Nagpapakita ang mga larawan nang 10 segundo bilang default. Palitan ang bilang ng segundo sa tabi ng larawan (1 segundo ang pinakamababa)
- **Videos** - Ipinapakita ng mga video ang **Plays to end** (o **Loops** para sa mga looping background video) na may haba sa dulo kapag iniulat ito ng provider
- **Remove** - Alisin ang item sa playlist

Ipinapakita ng bawat item ang thumbnail, pamagat, at pinanggalingan nito, halimbawa **Dropbox · Lobby / welcome.jpg**. Ipinapakita ng buod sa itaas ang bilang ng mga item at ang kabuuang haba ng playlist, kasama ang iniulat na haba ng bawat video kung mayroon.

## Pagpapalit ng Pangalan, Pagdodoble, at Pagbubura

Ipinapakita ng panel sa kaliwang bahagi ng editor ang isang stack ng unang tatlong thumbnail, ang bilang ng item at kabuuang haba, at kung saan ginagamit ang playlist: isang pill na **Default loop · Lobby** para sa bawat kalendaryong nag-lo-loop nito, at **Used by 2 calendar events** o **Not on a calendar yet**, kasama kung kailan ito huling na-save. Mayroon din itong mga aksyong ito:

- **Present** - I-play ang playlist sa browser mo. Naka-off kapag walang laman ang playlist
- **Rename** - Palitan ang pangalan ng playlist. Agad na nase-save ang bagong pangalan
- **Duplicate** - Gumawa ng kopyang iedi-edit nang hiwalay
- **Delete** - Alisin ang playlist pagkatapos mong kumpirmahin. Kung ito ang default loop ng isang kalendaryo, babalaan ka ng dialog ng kumpirmasyon na mamamatay ang mga screen na iyon sa pagitan ng mga event; ang mga calendar event na gumagamit nito ay magpapakita ng default loop sa halip

## Pag-present ng Playlist sa Browser

I-click ang **Present** para i-play ang playlist nang full screen sa browser mo. Kapaki-pakinabang ito para mag-preview ng playlist, o para patakbuhin ito mula sa laptop na nakakonekta sa projector. Umuulit ang playlist. Igalaw ang mouse para lumabas ang controls bar, na nagbabasang halimbawa **Welcome loop · 2 of 8 — Welcome.jpg** kasama ang **Next:**, progress bar, at mga button na maaaring i-click para sa Previous, Play/Pause, Next, Fullscreen, at Exit. Nagtatago ulit ito pagkalipas ng ilang segundo. Maaari mo ring gamitin ang mga key na ito:

| Key | Aksyon |
|---|---|
| **Space** | I-pause o ipagpatuloy |
| **←** / **→** | Nakaraan o susunod na item |
| **F** | I-toggle ang fullscreen |
| **Esc** | Lumabas |

## Mga Kaugnay na Artikulo

- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Ilagay ang playlist mo sa kalendaryo
- **[Managing Screens](./managing-screens.md)** - Tiyaking na-download ng mga screen mo ang mga playlist mo
- **[Content Providers](../content-providers/index.md)** - Mga provider na maaaring ikonekta mismo sa TV
