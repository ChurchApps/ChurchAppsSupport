---
title: "Pag-troubleshoot ng FreePlay"
description: "Ayusin ang mga karaniwang problema sa FreePlay TV app: ang screen na Offline, video na hindi maipe-play, expired na pairing o sign-in code, walang laman na folder, o TV na nawalan ng iskedyul."
---

# Pag-troubleshoot ng FreePlay

<div class="article-intro">

Karamihan sa mga problema sa FreePlay ay nagmumula sa koneksyon sa internet, expired na code, o file na hindi na-download. Inililista ng pahinang ito ang mga mensaheng maaaring makita mo sa TV, ang ibig sabihin ng bawat isa, at kung ano ang gagawin.

</div>

## Sinasabi ng TV na "You're offline" {#the-tv-says-youre-offline}

Lumalabas ang screen na ito sa [Plan Mode](../plan-mode/index.md) kapag hindi maabot ng FreePlay ang internet para i-load ang kasalukuyang plan, o kapag higit sa ilang segundo ang pag-load.

- Kung na-download na ang plan dati, sinasabi ng screen na **You can still play what was downloaded in advance.** Pindutin ang **Play Downloaded Content** para i-play ito mula sa storage.
- Kung walang na-download, sinasabi nito na **Nothing has been downloaded for offline play yet. Please check your connection and try again.** Ikonekta muli ang TV sa Wi-Fi, saka pindutin ang **Back** para bumalik sa app at buksan muli ang **Today's Plan** mula sa sidebar.

:::tip
I-download ang content ng linggo habang may magandang koneksyon ang gusali. Lahat ng na-download mo ay mapapatugtog nang walang internet sa Linggo. Tingnan ang [Downloads and Storage](./downloads-and-storage.md).
:::

## "Video failed to load" o "Image failed to load" {#video-failed-to-load-or-image-failed-to-load}

Habang nagpe-playback, ang file na hindi mabuksan ay nagpapakita ng mensaheng ito kasunod ng **Skipping to next item...** sa loob ng ilang segundo, at pagkatapos ay kusang lumilipat ang FreePlay. Ang video na hindi nagsimula sa loob ng 15 segundo ay tinatrato sa parehong paraan.

- **Ang na-download na larawan na pumalya** ay binubura sa storage para makakuha ng bagong kopya ang susunod na download. I-download muli ang aralin mula sa provider nito.
- **Ang na-stream na video na pumalya** ay kadalasang dahil sa mabagal na koneksyon. I-download ang content sa halip na i-stream ito.
- **Sa TV na naka-pair sa kalendaryo**, aalisin ng FreePlay ang sirang file sa rotation at kusa itong dina-download muli.

## "Playback failed - Press back to return"

Nakaranas ang player ng error na hindi nito kayang mabawi. Pindutin ang **Back** para umalis sa player, saka buksan muli ang content. Kung palaging pumapalya ang parehong item, burahin ang download mula sa **Settings > Downloads** at i-download muli ito.

## "The plan could not be loaded"

Sa Plan Mode, ibig sabihin nito ay naka-pair ang TV pero walang plan na maipapakita. Dinadagdagan ng screen ng **Make sure a plan is scheduled for this plan type.** Gumawa o mag-iskedyul ng plan para sa uri ng plan na iyon sa B1 Admin, saka pindutin ang **Try Again**.

## Nag-expire ang Pairing Code o Sign-In Code

- Ang mga code ng **Pair this screen to a calendar** ay tumatagal ng 15 minuto. Awtomatikong magpapakita ang FreePlay ng bagong code kapag naubos ang luma, at maaari mong piliin ang **Generate New Code** anumang oras. Laging ilagay ang code na ipinapakita ng TV sa sandaling iyon. Tingnan ang [Pairing a Screen](../scheduled-mode/pairing-a-screen.md).
- Nag-e-expire din ang **mga sign-in code ng provider**. Ipinapakita ng screen na **Connect to** ang **Code expires in N minutes**. Kapag naubos ito, makikita mo ang **Authentication code expired. Please try again.** Piliin ang **Generate New Code** o **Try Again**. Tingnan ang [Connecting to Providers](../content-providers/connecting-providers.md).
- Ang **Failed to generate pairing code** ay nangangahulugang hindi naabot ng TV ang internet. Tingnan ang koneksyon at piliin ang **Try Again**.

## "Your ... connection has expired" {#connection-expired}

Kapag binubuksan ng TV ang isang provider at tumatangging i-renew ng provider ang sign-in nito, magpapakita ang FreePlay ng **Your (provider) connection has expired** at **Pair this TV again to keep showing its content.** Piliin ang **Pair Again** para dumiretso sa sign-in screen ng provider na iyon at muling ikonekta ito. Tingnan ang [Connecting to Providers](../content-providers/connecting-providers.md).

## "That code didn't match a TV" sa FreePlay Admin

Ang apat na letrang tinype mo ay hindi tumutugma sa anumang TV na naghihintay na mag-pair. Tingnan ang code sa screen, at siguraduhing hindi pa ito nag-e-expire. Kung lumipat na ang TV sa bagong code, gamitin ang bagong code na iyon.

## "No content available" sa isang Folder

Walang laman ang folder, o walang ibinalik ang provider. Sinasabi ng screen na **This folder is empty. Press Back to choose another.** Pindutin ang **Back** para umakyat ng isang antas at pumili ng ibang folder. Kung ang provider na nangangailangan ng sign-in ay nagpapakita ng walang lamang folder kahit saan, idiskonekta ito at mag-sign in muli mula sa **Settings > Providers**.

:::info
Ang **GO! Curriculum** ay naglilista lamang ng mga age group at video na kasama sa membership mo sa Go. Ang login na walang membership ay makakakita ng walang lamang library. Ang Small Group guides ay text lamang at hindi kasama sa TV.
:::

## Nagpapakita ng "Coming Soon" ang Card ng Provider

Hindi pa available ang provider na iyon sa bersyong ito ng FreePlay. Ang pagpili dito ay nagpapakita lamang ng mensaheng **Coming Soon**.

## Ang Naka-pair na TV ay Nagpapakita ng "Nothing is scheduled right now"

Naka-pair ang TV sa kalendaryo, pero walang naka-iskedyul para sa sandaling ito at walang default loop ang kalendaryo. Magdagdag ng event o magtakda ng default loop sa FreePlay Admin. Tingnan ang [Scheduling the Calendar](../scheduled-mode/scheduling-the-calendar.md). Makikita ng TV ang pagbabago sa loob ng humigit-kumulang 5 minuto, o agad kung i-restart mo ang FreePlay.

## Ang Naka-pair na TV ay Natigil sa "Downloading X of Y files"

Hindi pa natatapos ng TV ang pag-download ng content na kailangan nito. Siguraduhing online ito at may sapat na libreng storage. Kung ipinapakita ng FreePlay Admin ang **N files missing** para sa screen, tingnan ang [Downloads and Storage](./downloads-and-storage.md) para malaman kung paano pinipigilan ng mababang storage ang mga download.

## Ang Naka-pair na TV ay Bumalik sa Pagpapakita ng Pairing Code

May nag-unpair sa screen sa FreePlay Admin, o inalis ang pairing nito. I-pair itong muli mula sa pahinang **Screens**. Tingnan ang [Pairing a Screen](../scheduled-mode/pairing-a-screen.md).

## Nagbukas ang FreePlay sa Maling Screen

- Ang TV na naka-pair sa kalendaryo ay laging nagbubukas sa scheduled player, at bumabalik doon tuwing babalik ang FreePlay sa foreground. Para mag-browse ng content sa halip, pindutin ang **Select** sa player at piliin ang **Browse Content**. Tingnan ang [Scheduled Playback on the TV](../scheduled-mode/scheduled-playback.md)
- Ang TV na hindi naka-pair ay nagbubukas sa library ng unang nakakonektang provider, o sa screen na **Providers** kapag walang nakakonekta

## Paghahanap ng Bersyon ng FreePlay {#finding-your-freeplay-version}

Maaaring itanong ng support kung aling bersyon ng FreePlay ang pinapatakbo ng isang TV. Buksan ang **Settings > Providers**. Makikita ang bersyon sa kanang-itaas ng screen na **Providers**, halimbawa **v1.5.1**. Sa Plan Mode, ipinapakita rin ito ng screen ng pag-download ng plan. Para sa TV na naka-pair sa kalendaryo, inililista ng FreePlay Admin ang **App version** sa seksyong **Device** ng screen.

## Mga Kaugnay na Artikulo

- **[Getting Started](./index.md)** - Pag-install at mga remote control
- **[Downloads and Storage](./downloads-and-storage.md)** - Pamahalaan ang nakatago sa TV
- **[Connecting to Providers](../content-providers/connecting-providers.md)** - Mag-sign in muli sa isang provider
