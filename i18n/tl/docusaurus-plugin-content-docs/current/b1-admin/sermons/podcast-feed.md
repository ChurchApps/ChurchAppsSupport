---
title: "Podcast Feed"
description: "I-publish ang iyong mga sermon bilang podcast mula sa B1 Admin: hanapin ang iyong feed URL, magdagdag ng audio file sa mga sermon, alamin kung ano ang kasama sa feed, at isumite ito sa Apple Podcasts o Spotify."
---

# Podcast Feed

<div class="article-intro">

Awtomatikong gumagawa ang B1 Admin ng podcast RSS feed para sa iyong simbahan. Ang sinumang sermon na may nakakabit na direktang audio o video file ay nagiging episode, para masundan ng mga miyembro ang iyong mga sermon sa Apple Podcasts, Spotify, o anumang ibang podcast app. Walang kailangang i-on; kailangan mo lamang maglakip ng audio sa iyong mga sermon at ibigay ang address ng feed sa mga directory na gusto mong malistahan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Services** sa seksyong **Content** ng iyong role. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md) kung wala kang access.
- Kahit isang sermon na may **Audio File URL** (o direktang link ng file na `.mp3`, `.m4a`, o `.mp4`). Tinatanggihan ng karamihan ng directory ang feed na walang episode.
- I-upload ang iyong **Light Background Logo** sa [Appearance](../website/appearance.md#logo-and-branding); ginagamit ito bilang podcast artwork.

</div>

## Paghahanap ng Iyong Feed URL {#finding-your-feed-url}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Sermons**, at i-click ang **Sermons**.
2. Sa kanang column, sa ilalim ng panel na **Playlists**, hanapin ang panel na **Podcast Feed**. Ipinapakita nito ang address ng iyong feed, na nagtatapos sa `/sermons/rss/` kasunod ng ID ng iyong simbahan, at ang hint na "Submit this URL to Apple Podcasts / Spotify. Only sermons with an audio or video file are included."
3. I-click ang copy icon sa tabi ng address. Kukumpirmahin ng "Podcast feed URL copied" na nasa clipboard na ito.

Pampubliko ang feed at hindi nangangailangan ng login, kaya maaari mo itong i-paste sa anumang podcast app para i-preview bago ito isumite saanman.

## Aling mga Sermon ang Kasama {#which-sermons-are-included}

Binubuo ang feed mula sa pampublikong sermon library mo sa tuwing hihingiin ito ng podcast app, kaya laging updated ito. Nagiging episode ang isang sermon kapag:

- May **Audio File URL** ito, o ang video link nito ay direktang media file na nagtatapos sa `.mp3`, `.m4a`, o `.mp4`. Hindi isinasama ang mga sermon na naka-embed lamang ang player ng YouTube, Vimeo, o Facebook, dahil kailangan ng podcast app ang file na maaaring i-download.
- Ang **Publish Date** nito ay ngayon o mas maaga, o wala itong publish date. Sumasali sa feed ang sermon na nakaiskedyul sa hinaharap sa araw ng petsang iyon.

Dala ng bawat episode ang **Title**, **Description**, **Publish Date**, **Total Sermon Duration** (ipinapakita bilang haba ng episode), at **Thumbnail** (ginagamit bilang artwork ng episode) ng sermon. Nakalista ang mga episode mula sa pinakabago.

:::info
Tumuturo ang mga permanenteng live URL sa live player at hindi sa file, kaya hindi isinasama ang mga ito sa feed.
:::

## Pamagat at Artwork ng Feed {#feed-title-and-artwork}

Ang pamagat at author ng podcast ay ang pangalan ng iyong simbahan gaya ng itinakda sa [Church Settings](../settings/church-settings.md). Ang artwork ng show ay ang iyong **Light Background Logo** mula sa **Website > Appearance**; inaasahan ng mga podcast directory ang square na artwork na hindi bababa sa 1400x1400 pixel, kaya maaaring tanggihan o i-crop ng ilang directory ang malapad na logo. Nai-publish ang feed sa Ingles at sa kategoryang **Religion & Spirituality > Christianity**.

## Pagdaragdag ng Audio sa Sermon {#adding-audio-to-a-sermon}

May tatlong paraan para makapaglagay ng playable na file sa isang sermon:

- **I-paste ang link.** Buksan ang sermon gamit ang **Edit** at i-paste ang direktang link ng isang MP3 o M4A file sa **Audio File URL (for podcast)**, pagkatapos i-click ang **Save**. Dapat itong tumuro sa mismong file (kadalasang nagtatapos sa `.mp3` o `.m4a`), hindi sa podcast page o sa address ng feed. Tingnan ang [Sermon Details](./managing-sermons.md#sermon-details).
- **Mag-upload ng file.** Buksan ang sermon na nai-save na, i-click ang **Upload Audio** sa ilalim ng kahong **Audio File URL**, pumili ng MP3 o M4A file (hanggang 25 MB), at awtomatikong pupunan ang URL. I-click ang **Save**.
- **Mag-import ng umiiral na podcast.** Kung nai-publish na ang iyong mga sermon bilang podcast sa ibang lugar, piliin ang **Add Sermon > Bulk Import > Podcast RSS Feed** para dalhin ang mga episode bilang audio sermon sa isang bagsakan. Tingnan ang [Pag-import ng mga Episode ng Podcast](./bulk-import.md#importing-podcast-episodes).

Maaaring magkaroon ng video (para sa iyong website at app) at audio file (para sa feed) ang isang sermon; ang audio file ang gagamitin ng feed.

## Pagsusumite ng Iyong Feed {#submitting-your-feed}

Hihingin ng bawat directory ang address ng feed nang isang beses at pagkatapos ay titingnan ito sa sarili nitong iskedyul para sa mga bagong episode.

1. **Apple Podcasts** -- Mag-sign in sa Apple Podcasts Connect, magdagdag ng bagong show na may RSS feed, at i-paste ang feed URL mo. Sinusuri ng Apple ang mga bagong show bago ilista ang mga ito.
2. **Spotify** -- Sa Spotify for Podcasters, piliing magdagdag ng podcast na hino-host mo na at i-paste ang feed URL mo; kukumpirmahin mo ang pagmamay-ari sa pamamagitan ng email.
3. **Iba pang app at directory** (Amazon Music, Pocket Casts, Overcast, at iba pa) -- May opsyong "add a podcast by RSS" ang bawat isa na tumatanggap ng parehong URL.

Pagkatapos ka malistahan, lalabas ang mga bagong sermon sa bawat app kapag binasa nito ang feed mo sa susunod, karaniwan sa loob ng ilang oras mula sa publish date ng sermon.

:::tip
Lagyan ng **Total Sermon Duration** at halos parisukat na **Thumbnail** ang bawat sermon bago i-publish. Ipinapakita ng mga podcast app ang haba sa kanilang listahan ng episode at ginagamit ang thumbnail bilang episode art.
:::

## Podcast Feed, Podcast Import, at ang Podcast Element {#podcast-feed-podcast-import-and-the-podcast-element}

May tatlong feature ng podcast sa B1 na madaling malito:

- **Podcast Feed** (ang pahinang ito) ay nagpapablish ng *iyong* mga sermon *palabas* sa mga podcast app.
- **Podcast RSS Feed import** sa [Bulk Import](./bulk-import.md#importing-podcast-episodes) ay kumokopya ng mga episode mula sa podcast na pinapatakbo mo na *papasok* sa iyong sermon library bilang audio sermon.
- Ang **Podcast** element sa [page editor ng website](../website/page-editor.md) ay nagpapakita ng mga episode mula sa anumang external na feed sa isang pahina ng iyong website, nang hindi ito idinadagdag sa iyong library.

## Mga Kaugnay na Artikulo {#related-articles}

- [Managing Sermons](./managing-sermons.md) -- Magdagdag ng sermon at maglakip ng audio file
- [Bulk Import](./bulk-import.md) -- Mag-import ng mga episode ng umiiral na podcast
- [Appearance](../website/appearance.md) -- Mag-upload ng logo na ginagamit bilang podcast artwork
- [Sermons (Members)](../../b1-church/content/sermons.md) -- Paano nakikinig ang mga miyembro ng audio sermon sa app
