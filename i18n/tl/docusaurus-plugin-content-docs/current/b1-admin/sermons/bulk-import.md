---
title: "Bulk Import"
description: "I-import nang sabayan ang mga sermon video mula sa YouTube channel o Vimeo channel, o mga episode ng podcast mula sa RSS feed, papunta sa B1 Admin, pagkatapos ayusin ang mga ito sa isang playlist."
---

# Bulk Import

<div class="article-intro">

Hinahayaan ka ng pahinang Bulk Import na mabilis na punan ang iyong sermon library sa pamamagitan ng pag-import ng mga video mula sa YouTube o Vimeo channel, o ng mga episode mula sa podcast RSS feed. Ito ang pinakamabilis na paraan para maidala ang umiiral mong sermon content, sa halip na idagdag ang bawat sermon nang isa-isa.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Services** sa seksyong **Content** ng iyong role. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md) kung wala kang access.
- Gumawa ng kahit isang [playlist](./playlists.md) kung saan i-import ang iyong mga sermon; hindi tatakbo ang import kung wala nito
- Ihanda ang iyong YouTube Channel ID, pangalan ng Vimeo channel, o address ng podcast feed

</div>

## Pagpili ng Source {#choosing-your-source}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Sermons**, at i-click ang **Sermons**. I-click ang **Add Sermon** at piliin ang **Bulk Import** mula sa menu. Bubukas ang pahina sa **/sermons/bulk**.
2. Sa ilalim ng **Choose Import Source**, makikita mo ang tatlong opsyon:
    - **YouTube** -- "Mag-import ng mga video mula sa iyong YouTube channel o mga playlist"
    - **Vimeo** -- "Mag-import ng mga video mula sa iyong Vimeo account o mga showcase"
    - **Podcast RSS Feed** -- Mag-import ng mga episode mula sa podcast feed bilang mga audio sermon
3. I-click ang opsyon ng platform kung saan naka-host ang iyong mga sermon (o i-click ang **Import from YouTube**, **Import from Vimeo**, o **Import from Podcast Feed** sa ibaba ng paglalarawan nito). I-click ang **Back** sa itaas ng pahina para bumalik sa pagpili ng source.

:::tip
Maaari kang bumalik at magpalit ng source anumang oras kung may mga video ka sa higit sa isang platform.
:::

## Bago Ka Mag-import {#before-you-import}

Bago mag-import ng mga video, kailangan mo ng kahit isang playlist para pag-ayusin ang mga ito. Kung wala ka pang nagawang playlist:

1. Bumalik sa pahinang **Sermons** at hanapin ang panel na **Playlists**.
2. I-click ang **Create First Playlist** at punan ang pamagat, paglalarawan, petsa ng publish, at thumbnail.
3. I-click ang **Save**, pagkatapos bumalik sa Bulk Import sa pamamagitan ng pag-click sa **Add Sermon** at pagpili sa **Bulk Import**.

Tingnan ang [Playlists](./playlists.md) para sa detalyadong tagubilin sa paggawa at pamamahala ng mga playlist.

## Pag-import mula sa YouTube {#importing-from-youtube}

1. Piliin ang **YouTube** at ilagay ang iyong **YouTube Channel ID** -- ang ID na nagsisimula sa `UC`, gaya ng `UCfiDl90gAfZMkgbeCqX1WiA`. Hindi ito ang pangalan, handle, o URL ng iyong channel. Sa YouTube Studio, buksan ang **Settings > Channel > Advanced settings** at kopyahin ang **Channel ID**.
2. I-click ang **Fetch** (nagiging **Fetching...** ito habang gumagana). Binabasa ng B1 ang mga video ng channel, pinakabago muna, hanggang 250 pinakabago. Kung hindi ma-load ang mga video o walang laman ang channel, lalabas ang "Couldn't load videos. Check the channel ID and try again." o "No videos were found for this channel."
3. Naglilista ang table ng mga video na may checkbox na **Import** at **Title** para sa bawat isa. Lagyan ng check ang kahon sa tabi ng bawat video na gusto mong i-import.
4. Pumili ng playlist mula sa dropdown na **Import Into Playlist**.
5. I-click ang **Import**. Ibabalik ka sa pagpili ng source kapag natapos ito, at lalabas ang mga sermon sa iyong library.

Bawat na-import na video ay nagiging sermon na may pamagat, paglalarawan, petsa ng publish, at thumbnail, na naka-link sa YouTube sa pamamagitan ng video ID nito. Ang mga espesyal na character sa mga pamagat at paglalarawan, gaya ng `&`, kudlit, at quotation mark, ay lalabas nang tulad ng pagkakasulat ng mga ito at hindi bilang mga code gaya ng `&amp;`.

:::note
Hindi dinadala ng YouTube import ang haba ng bawat video, kaya walang **Total Sermon Duration** ang mga sermon na ito hanggang buksan mo ang mga ito at itakda ito. Gamitin ang **Fetch** sa form na **Edit Sermon** ng sermon para punan ito, o i-type ito.
:::

## Pag-import mula sa Vimeo {#importing-from-vimeo}

1. Piliin ang **Vimeo** at ilagay ang iyong **Vimeo Channel ID**. Ang import ay bumabasa ng Vimeo *channel*: ilagay ang huling bahagi ng address ng channel, kaya para sa `vimeo.com/channels/staffpicks`, i-type ang `staffpicks`. Ang mga video na nasa iyong account o showcase lamang at wala sa isang channel ay hindi mahahanap; idagdag muna ang mga ito sa isang channel sa Vimeo.
2. I-click ang **Fetch**. Binabasa ng B1 ang bawat pahina ng channel, pinakabago muna. Kung hindi ma-load ang channel o walang video, may mensaheng magsasabi nito.
3. Lagyan ng check ang mga video na gusto mo sa ilalim ng **Import**, pumili ng playlist mula sa **Import Into Playlist**, at i-click ang **Import**.

Bawat na-import na video ay nagiging sermon na may pamagat, paglalarawan, petsa ng publish, thumbnail, at tagal, na naka-link sa Vimeo sa pamamagitan ng video ID nito.

## Ang Aasahan Pagkatapos ng Video Import {#what-to-expect-after-a-video-import}

Kung i-click mo ang **Import** nang walang napiling playlist, lalabas ang "Please select a playlist"; kung walang video na nakalagay ng check, lalabas ang "Check at least one video to import." I-click ang **Cancel** para umalis nang hindi nag-iimport.

Hindi sinusuri ng YouTube at Vimeo import kung nasa library mo na ang isang video. Kapag inulit mo ang parehong import, gagawa ito ng pangalawang kopya ng bawat video na nilagyan mo ng check, kaya i-check lamang ang mga bagong video sa pag-ulit, o alisin ang mga dagdag na kopya pagkatapos gamit ang [Delete Selected](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
Mainam ang bulk import para sa pagsisimula kapag lumilipat ka mula sa ibang platform. Para sa pagdaragdag ng mga indibidwal na sermon sa hinaharap, gamitin ang pahinang [Managing Sermons](./managing-sermons.md) sa halip.
:::

## Pag-import ng mga Episode ng Podcast {#importing-podcast-episodes}

Kung nai-publish ang iyong mga sermon bilang podcast (Spotify for Podcasters / Anchor, Buzzsprout, Podbean, at iba pa), maaari mong dalhin ang mga episode bilang mga audio sermon.

1. Piliin ang **Podcast RSS Feed** at i-paste ang address ng iyong feed sa **Podcast Feed URL**. Kung saan ito makikita:
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**. Ganito ang itsura ng address: `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- ang link na **RSS Feed** sa dashboard ng iyong podcast.
   - Karamihan sa iba pang host ay nagpapakita ng address ng RSS feed sa settings o distribution page ng podcast.
2. I-click ang **Fetch**. Lalabas ang pangalan at artwork ng podcast sa itaas ng table ng mga episode nito (**Import**, **Title**, **Publish Date**), hanggang 200 pinakabago. Kung hindi ma-load ang feed, hindi ito RSS podcast feed, o mas malaki sa 5 MB, lalabas ang "Couldn't load the feed. Check the address and try again."; ang feed na walang media file sa mga episode nito ay magpapakita ng "No episodes were found in this feed."
3. Awtomatikong nilalagyan ng check ang mga bagong episode para sa iyo. Ang mga episode na may audio file na nasa sermon sa library mo na ay minamarkahang **Already imported** at hindi maaaring lagyan ng check, kaya walang madadagdag nang dalawang beses.
4. Alisin ang check sa mga episode na ayaw mo, pumili ng playlist sa ilalim ng **Import Into Playlist**, at i-click ang **Import**. Kung walang playlist, makikita mo ang "Please select a playlist"; kung walang nakalagay ng check, "Check at least one episode to import."

Bawat episode ay nagiging audio sermon: kinokopya ang pamagat, paglalarawan, petsa ng publish, artwork (ang sariling larawan ng episode, o ang sa show), at haba nito, at ang media file ng episode ay nagiging **Audio File URL** ng sermon. Walang video provider ang sermon. Makikita ng mga miyembro ang **Listen** at **Download audio** sa mga sermon na ito sa B1 app, at kasama ang mga ito sa sarili mong [podcast feed](./podcast-feed.md).

Isang beses na kopya ang pag-import, hindi live na link sa feed. Kapag nag-publish ka ng mga bagong episode, bumalik at patakbuhin ulit ang import gamit ang parehong address ng feed; ang mga bagong episode lamang ang lalagyan ng check.

:::note
Kinukuha ng importer ang media file na nakakabit sa bawat episode bilang audio ng sermon at hindi ito kino-convert. Kung video file ang mga episode ng iyong podcast, mas mabuting idagdag ang mga iyon sa pamamagitan ng YouTube, Vimeo, o [Managing Sermons](./managing-sermons.md) para tumakbo sa video player.
:::

:::tip
Gusto mo ba ng listahan sa iyong website o app na laging sumasalamin sa iyong podcast nang hindi nire-re-import? Idagdag ang elementong **Podcast** sa isang page sa [page editor ng website](../website/page-editor.md), pagkatapos idagdag ang page na iyon bilang **Page** tab sa iyong [mobile app](../settings/mobile-app.md).
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Managing Sermons](./managing-sermons.md) -- I-edit ang mga detalye ng na-import na sermon
- [Playlists](./playlists.md) -- Gumawa at pamahalaan ang mga sermon series
- [Podcast Feed](./podcast-feed.md) -- I-publish ang iyong mga sermon bilang podcast
- [Live Streaming](./live-streaming.md) -- I-set up ang live streaming para sa iyong mga serbisyo
