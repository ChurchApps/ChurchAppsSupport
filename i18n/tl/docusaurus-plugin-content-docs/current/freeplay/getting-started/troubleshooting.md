---
title: "Pag-troubleshoot ng FreePlay"
description: "Ayusin ang mga karaniwang problema sa FreePlay TV app: ang screen na Offline, video na hindi maipe-play, expired na pairing o sign-in code, walang laman na folder, o TV na nawalan ng iskedyul."
---

# Pag-troubleshoot ng FreePlay

<div class="article-intro">

Karamihan sa mga problema sa FreePlay ay nagmumula sa koneksyon sa internet, expired na code, o file na hindi na-download. Inililista ng pahinang ito ang mga mensaheng maaaring makita mo sa TV, ang ibig sabihin ng bawat isa, at kung ano ang gagawin.

</div>

## Sinasabi ng TV ang "Offline: Internet access is currently unavailable" {#the-tv-says-offline-internet-access-is-currently-unavailable}

Lumalabas ang screen na ito sa [Plan Mode](../plan-mode/index.md) kapag hindi maabot ng FreePlay ang internet para i-load ang kasalukuyang plan, o kapag higit sa ilang segundo ang pag-load.

- Kung na-download na ang plan dati, sinasabi ng screen na **You can still play what was downloaded in advance.** Pindutin ang **Start** para i-play ito mula sa storage.
- Kung walang na-download, sinasabi nito na **Nothing has been downloaded for offline play yet. Please check your connection and try again.** Ikonekta muli ang TV sa Wi-Fi, pagkatapos pindutin ang **Back** para bumalik sa screen na **Content Providers** at buksan muli ang **Today's Plan**.

:::tip
I-download ang content ng linggo habang may magandang koneksyon ang gusali. Lahat ng na-download mo ay mapapatakbo nang walang internet tuwing Linggo. Tingnan ang [Downloads and Storage](./downloads-and-storage.md).
:::

## "Video failed to load" o "Image failed to load" {#video-failed-to-load-or-image-failed-to-load}

Habang nagpe-playback, ang file na hindi mabuksan ay nagpapakita ng mensaheng ito kasama ang **Skipping to next item...** sa loob ng ilang segundo, pagkatapos kusang lilipat ang FreePlay. Ang video na hindi nagsimula sa loob ng 15 segundo ay tinatratong gayon din.

- **Ang na-download na imaheng pumalya** ay binubura sa storage para ang susunod na download ay kumuha ng bagong kopya. I-download muli ang aralin mula sa provider nito.
- **Ang na-stream na video na pumalya** ay kadalasang nangangahulugang mabagal na koneksyon. I-download ang content sa halip na i-stream ito.
- **Sa TV na naka-pair sa isang calendar**, inaalis ng FreePlay ang sirang file sa rotation at dina-download ito muli nang kusa.

## "Playback failed - Press back to return"

May error na hindi na mabawi ng player. Pindutin ang **Back** para lumabas sa player, pagkatapos buksan muli ang content. Kung palaging pumapalya ang parehong item, burahin ang download mula sa **Settings > Downloads** at i-download itong muli.

## "The plan could not be loaded"

Sa Plan Mode, ibig sabihin nito ay naka-pair ang TV pero walang plan na ipapakita. Nagdadagdag ang screen ng **Make sure a plan is scheduled for this plan type.** Gumawa o mag-iskedyul ng plan para sa plan type na iyon sa B1 Admin, pagkatapos pindutin ang **Try Again**.

## Nag-expire ang Pairing Code o Sign-In Code

- Ang mga code na **Pair this screen** ay tumatagal ng 15 minuto. Awtomatikong magpapakita ang FreePlay ng bagong code kapag naubos ang luma, at maaari mong piliin ang **Generate New Code** anumang oras. Laging ilagay ang code na kasalukuyang ipinapakita ng TV. Tingnan ang [Pairing a Screen](../scheduled-mode/pairing-a-screen.md).
- Nag-e-expire din ang **provider sign-in codes**. Ipinapakita ng screen na **Connect to** ang **Code expires in N minutes**. Kapag naubos ito, makikita mo ang **Authentication code expired. Please try again.** Piliin ang **Generate New Code** o **Try Again**. Tingnan ang [Connecting to Providers](../content-providers/connecting-providers.md).
- Ang **Failed to generate pairing code** ay nangangahulugang hindi naabot ng TV ang internet. Suriin ang koneksyon at piliin ang **Try Again**.

## "Ang ... connection has expired" {#connection-expired}

Kapag nagbukas ang TV ng isang provider at tumangging i-renew ng provider ang sign-in nito, ipinapakita ng FreePlay ang **Your (provider) connection has expired** at **Pair this TV again to keep showing its content.** I-click ang **Pair Again** para diretsong pumunta sa sign-in screen ng provider na iyon at muling ikonekta ito. Tingnan ang [Pagkonekta ng Mga Provider](../content-providers/connecting-providers.md).

## "That code didn't match a TV" sa FreePlay Admin

Ang apat na letrang tinype mo ay hindi tumutugma sa anumang TV na naghihintay na mag-pair. Suriin ang code sa screen, at tiyaking hindi pa ito nag-e-expire. Kung lumipat na ang TV sa bagong code, gamitin ang bagong code na iyon.

## "No content available" sa isang Folder

Walang laman ang folder, o walang ibinalik ang provider. Nagmumungkahi ang screen ng **Try Different Folder**. Pindutin ang **Back** para umakyat ng isang antas at pumili ng ibang folder. Kung ang provider na nangangailangan ng sign-in ay nagpapakita ng walang lamang folder kahit saan, idiskonekta ito at mag-sign in muli mula sa **Settings > Providers**.

:::info
Tanging ang mga age group at video na kasama sa iyong Go membership ang nakalista sa **GO! Curriculum**. Ang login na walang membership ay makakakita ng walang lamang library. Ang mga Small Group guide ay text lamang at hindi isinasama sa TV.
:::

## Nagpapakita ng "Coming Soon" ang Provider Card

Hindi pa available sa bersyong ito ng FreePlay ang provider na iyon. Ang pagpili dito ay nagpapakita lamang ng mensaheng **Coming Soon**.

## Sinasabi ng Naka-pair na TV na "Nothing is scheduled right now"

Naka-pair ang TV sa isang calendar, pero walang nakaiskedyul para sa sandaling ito at walang default loop ang screen group. Magdagdag ng iskedyul o magtakda ng default loop sa FreePlay Admin. Tingnan ang [Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md). Makukuha ng TV ang pagbabago sa loob ng mga 10 minuto, o agad kung i-restart mo ang FreePlay.

## Natigil sa "Downloading X of Y files" ang Naka-pair na TV

Hindi pa natatapos ng TV ang pag-download ng content na kailangan nito. Siguraduhing online ito at may libreng storage. Kung ipinapakita ng FreePlay Admin ang **N files missing** para sa screen, tingnan ang [Downloads and Storage](./downloads-and-storage.md) para malaman kung paano pinipigilan ng mababang storage ang mga download.

## Bumalik sa Pagpapakita ng Pairing Code ang Naka-pair na TV

May nag-unpair sa screen sa FreePlay Admin, o naalis ang pairing nito. I-pair itong muli mula sa pahinang **Screens**. Tingnan ang [Pairing a Screen](../scheduled-mode/pairing-a-screen.md).

## Nagbukas ang FreePlay sa Maling Screen

- Ang TV na naka-pair sa isang calendar ay laging nagbubukas sa naka-iskedyul na player, at bumabalik dito tuwing babalik ang FreePlay sa foreground. Para mag-browse ng content sa halip, pindutin ang **Select** sa player at piliin ang **Browse Content**. Tingnan ang [Scheduled Playback on the TV](../scheduled-mode/scheduled-playback.md)
- Ang TV na hindi naka-pair ay nagbubukas sa library ng unang nakakonektang provider, o sa screen na **Content Providers** kapag walang nakakonekta

## Paghahanap ng Iyong Bersyon ng FreePlay {#finding-your-freeplay-version}

Maaaring itanong ng support kung anong bersyon ng FreePlay ang tumatakbo sa isang TV. Buksan ang **Settings > Providers**. Ipinapakita ang bersyon sa kanang itaas ng screen na **Content Providers**, halimbawa **v1.5.1**. Sa Plan Mode, ipinapakita rin ito ng screen ng pag-download ng plan. Para sa TV na naka-pair sa isang calendar, inililista ng FreePlay Admin ang **App version** sa seksyong **Device** ng screen.

## Mga Kaugnay na Artikulo

- **[Getting Started](./index.md)** - Pag-install at mga remote control
- **[Downloads and Storage](./downloads-and-storage.md)** - Pamahalaan ang nakasave sa TV
- **[Connecting to Providers](../content-providers/connecting-providers.md)** - Mag-sign in muli sa isang provider
