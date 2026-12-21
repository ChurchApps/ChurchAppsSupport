---
title: "Pamamahala ng mga Sermon"
description: "Pamahalaan ang iyong sermon library sa B1 Admin: magdagdag ng sermon mula sa YouTube, Vimeo, o Facebook, kunin ang mga detalye nito, mag-iskedyul ng petsa ng paglalathala, maglakip ng podcast audio, at maglipat o magburà ng mga sermon nang maramihan."
---

# Pamamahala ng mga Sermon

<div class="article-intro">

Ipinapakita ng pahinang Sermons ang buong sermon library ng iyong simbahan. Mula rito, maaari kang magdagdag ng bagong sermon, mag-edit ng umiiral na entry, ayusin ang nilalaman ayon sa playlist, at kopyahin ang address ng iyong podcast feed. Ang bawat sermon ay maaaring mag-link sa video na naka-host sa YouTube, Vimeo, o Facebook (o sa custom embed URL) at magkaroon ng audio file para sa iyong podcast.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Services** sa seksyong **Content** ng iyong role. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md) kung wala kang access.
- Gumawa ng kahit isang [playlist](./playlists.md) para pagpangkatin ang iyong mga sermon
- Ihanda ang iyong video ID o URL mula sa YouTube, Vimeo, o Facebook

</div>

## Pagtingin sa Iyong Sermon Library

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Sermons**, at i-click ang **Sermons**. Available din ang pahina sa **/sermons**.
2. Ipinapakita ng pahinang Sermons ang mga sermon sa isang table, kasama ang **Playlist** ng bawat sermon (o **No Playlist**), pamagat (**Sermon**), at **Publish Date**, pinakabago muna, kasama ang bilang tulad ng "11 of 11 sermons". I-type ang kahong **Search sermons by title or playlist...** para i-filter ang listahan; mag-a-update ang bilang para ipakita kung ilan ang tugma, at lilitaw ang "No sermons found" kapag wala. Nakalista ang iyong mga playlist sa panel na **Playlists** sa tabi ng table (sa itaas nito sa telepono), at nasa ibaba nito ang panel na **Podcast Feed**. I-click ang pangalan ng playlist para ipakita lang ang mga sermon nito: mamarkahan ang playlist, lilitaw sa tabi ng bilang ang chip na may pangalan nito, at ang kahon ng paghahanap ay maghahanap na lang sa loob ng playlist na iyon. I-click muli ang playlist, o ang **×** sa chip, para ipakita ang lahat ng sermon. Ang pagbabago ng filter ay nag-aalis ng anumang sermon na naka-tsek.
3. I-hover ang row ng sermon at i-click ang **Edit** para tingnan o i-edit ang mga detalye nito.

Kapag walang laman ang library, ipinapakita ng table ang "No sermons yet" kasama ang button na **Add First Sermon** na nagbubukas ng parehong form ng **Add Sermon**.

## Pagdaragdag ng Sermon

1. I-click ang button na **Add Sermon** sa kanang itaas na sulok at piliin ang **Add Sermon** mula sa dropdown. Magbubukas ang form na **Edit Sermon** sa itaas ng listahan, na may titulong **New Sermon**, **YouTube** bilang provider, at 90 minuto bilang tagal na awtomatikong nakalagay.
2. Pumili ng **Playlist** para italaga ang sermon dito (o iwanang **None**).
3. Piliin ang iyong **Video Provider** -- **YouTube**, **Vimeo**, **Facebook**, o **Custom Embed Url**. Inirerekomenda namin ang YouTube dahil pinakamahusay itong gumagana sa sistemang B1.
4. Ilagay ang **YouTube ID**, **Vimeo ID**, **Sermon ID** (Facebook), o **Sermon Embed Url** ng video. Para sa YouTube, Vimeo, at Facebook, maaari mong i-paste ang buong link ng video at ang B1 na ang kukuha lang ng ID:
   - YouTube: gumagana ang `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, mobile na `m.youtube.com` na link, at mga link ng YouTube Studio na `studio.youtube.com/video/.../edit`, kasama ang mga share link na may dagdag na teksto gaya ng `?si=...` sa dulo. Ang ID ay ang string pagkatapos ng `v=` (o pagkatapos ng `/live/` o `/shorts/`).
   - Vimeo: `vimeo.com/123456789` o `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - Ang **Custom Embed Url** ay tumatanggap ng buong address ng isang embeddable na player at ginagamit ito nang eksakto as-is.
5. Para sa YouTube at Vimeo, i-click ang **Fetch** sa tabi ng kahon ng ID para awtomatikong i-import ang mga detalye ng sermon: ang pamagat, paglalarawan, petsa ng paglalathala, tagal, at thumbnail. Kung hindi ma-load ang mga detalye, lilitaw ang "Couldn't fetch that video's details. Check the ID, or fill them in yourself." Walang button na Fetch ang Facebook at custom URL; ikaw mismo ang maglagay ng mga detalye.
6. Gumawa ng anumang pagbabagong gusto mo (tingnan ang [Sermon Details](#sermon-details)) at i-click ang **Save**. Magsasara ang form at lilitaw ang sermon sa listahan.

:::tip
Maaari ka ring magdagdag ng permanenteng live stream URL sa pamamagitan ng pagpili ng **Add Permanent Live URL** mula sa dropdown ng **Add Sermon**. Gagawa ito ng tuloy-tuloy na koneksyon sa live stream ng YouTube channel mo gamit ang iyong Channel ID. Tingnan ang [Setting Up Your YouTube Live Stream](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Pag-edit ng Sermon

1. I-click ang **Edit** sa anumang row ng sermon sa iyong library para buksan ang mga detalye nito sa itaas ng listahan. Ang mga permanent live URL ay nagbubukas ng form na **Edit Permanent Live Url**, na walang playlist o publish date.
2. I-update ang pamagat, petsa, paglalarawan, thumbnail, tagal, media link, o audio file kung kinakailangan.
3. I-click ang **Save** para ilapat ang mga pagbabago, o ang **Cancel** para isara ang form.

Para alisin ang sermon, buksan ito, i-click ang **Delete**, at kumpirmahin ang "Are you sure you wish to delete this sermon?".

### Pagdaragdag ng Sermon sa Ibang Playlist

Para ilista ang parehong sermon sa pangalawang playlist (halimbawa, sermon na bahagi ng isang series at ng koleksyong "Best Of"), buksan ang sermon, i-click ang **Add to another playlist**, piliin ang playlist mula sa dropdown na lilitaw (hindi inaalok ang kasalukuyang playlist ng sermon), at i-click ang **Add**. Gagawa ito ng kopya ng sermon sa playlist na iyon, kaya ang mga susunod na pag-edit sa isang kopya ay hindi magbabago sa isa pa.

## Pagbura ng Maraming Sermon nang Sabay {#deleting-several-sermons-at-once}

Para linisin ang iyong library sa isang pagkakataon -- halimbawa, pagkatapos ng maramihang import na nagdala ng mga video na ayaw mo -- piliin ang mga sermon at burahin silang magkakasama:

1. Lagyan ng tsek ang kahon sa simula ng bawat row ng sermon na gusto mong alisin. Para piliin ang bawat sermon sa listahan, lagyan ng tsek ang kahon sa header row. Kung nag-type ka muna sa kahon ng paghahanap, ang mapipili lang ay ang mga sermon na ipinapakita ng paghahanap.
2. I-click ang **Delete Selected** sa itaas ng table. Ipinapakita ng button kung ilan ang napili, halimbawa **Delete Selected (3)**.
3. Sa window na **Delete selected sermons**, tingnan ang bilang at i-click ang **Delete** para kumpirmahin, o ang **Cancel** para panatilihin ang mga ito.

Maaaring pagsamahin sa isang pagpili ang mga sermon mula sa iba't ibang playlist at mga sermon na may **No Playlist**. Ang pagbabago ng teksto sa paghahanap ay nag-aalis ng pagpili. Habang may bukas kang sermon o playlist para i-edit, naka-off ang mga checkbox.

Kung may ilang sermon na hindi mabubura, lilitaw ang "Some sermons could not be deleted. Please try again." at mananatiling napili ang mga sermon na iyon, para ma-click mong muli ang **Delete Selected** at subukan ulit.

:::warning
Hindi na mababawi ang pagbura ng mga sermon. Ang mga permanent live URL ay walang checkbox at hindi maaaring burahin nang maramihan; buksan ang isa gamit ang **Edit** para alisin ito.
:::

## Paglipat ng Maraming Sermon sa Playlist {#moving-several-sermons-to-a-playlist}

Para muling ayusin ang iyong library sa isang pagkakataon -- halimbawa, pagkatapos ng maramihang import o kapag hinati mo sa dalawa ang mahabang series -- piliin ang mga sermon at ilipat silang magkakasama:

1. Lagyan ng tsek ang kahon sa simula ng bawat row ng sermon na gusto mong ilipat, o lagyan ng tsek ang kahon sa header row para piliin ang bawat sermon sa listahan. Para magtrabaho sa mga sermon ng isang playlist, i-type muna ang pangalan ng playlist sa kahon ng paghahanap; ipapakita ng listahan ang mga sermon ng playlist na iyon lang.
2. I-click ang **Move to Playlist** sa itaas ng table. Ipinapakita ng button kung ilan ang napili, halimbawa **Move to Playlist (3)**.
3. Pumili ng playlist mula sa menu. Para alisin ang mga sermon sa kanilang playlist, piliin ang **No Playlist**.

Kinukumpirma ng mensaheng tulad ng "Moved 3 sermons to Easter Services" ang paglipat, ina-update ang column na **Playlist**, at nawawala ang pagpili. Kung mabigo ang paglipat, lilitaw ang "Some sermons could not be moved. Please try again." at mananatiling napili ang mga sermon para maulit mo ang pagsubok. Ang mga permanent live URL ay walang checkbox at hindi maaaring ilipat sa ganitong paraan.

## Mga Detalye ng Sermon {#sermon-details}

Ang bawat entry ng sermon ay maaaring maglaman ng:

- **Playlist** -- Ang series na kinabibilangan ng sermon, o **None**. Nananatili ang sermon sa library kahit burahin mo ang playlist nito; ipapakita nitong **No Playlist**.
- **Video Provider** at video ID -- Kung saan naka-host ang video ng sermon: YouTube, Vimeo, Facebook, o custom embed URL.
- **Publish Date** -- Kinokontrol kung kailan makikita ang sermon. Ang sermon na ang publish date ay ngayon o mas maaga (o walang petsa) ay agad lumalabas sa iyong website, sa member app, at sa podcast feed; ang sermon na may hinaharap na publish date ay nakatago sa lahat ng lugar maliban sa B1 Admin hanggang dumating ang petsang iyon, at ito ang paraan para mag-iskedyul ng sermon nang maaga. Ang mga sermon na walang petsa ay nagpapakita ng **Not scheduled** sa listahan at napupunta sa ibaba.
- **Total Sermon Duration** -- Ang haba ng sermon, na inilalagay bilang **Minutes** at **Seconds**. Pinupunan ito ng **Fetch** para sa mga video ng YouTube at Vimeo; ang mga sermon na na-import mula sa YouTube bulk import ay walang tagal hangga't hindi mo ito itinatakda. Ipinapakita ng member app ang tagal sa tabi ng sermon, at ginagamit ito ng mga podcast app bilang haba ng episode.
- **Thumbnail** -- Larawang pampreview na ipinapakita sa iyong sermon library, sa iyong website, at sa app. I-click ang larawan para i-crop o palitan ito; pinapanatili ng editor ang 16:9 na hugis at nagse-save ng 640x360 na larawan. Ang sermon na walang thumbnail ay gumagamit ng thumbnail ng playlist nito.
- **Title** -- Ang pangalan ng sermon na nakikita ng mga bisita.
- **Description** -- Buod ng nilalaman ng sermon.
- **Audio File URL (for podcast)** -- Direktang link sa **isang** MP3 o M4A file para sa sermon na ito. Hindi ito ang lugar para sa address ng podcast feed; hindi tutugtog ang feed na ipapaste dito. Para mag-import ng buong podcast, gamitin ang [Bulk Import](./bulk-import.md#importing-podcast-episodes). Maaari mong i-paste ang URL o mag-upload ng MP3 o M4A file (hanggang 25 MB). Sa bagong sermon, pumili ng file at i-click ang **Save**: sine-save muna ng B1 ang sermon, saka ina-upload dito ang file at pinupunan ang kahon. Sa sermon na naka-save na, pumili ng file, i-click ang **Upload Audio** para punan ang kahon, at pagkatapos i-click ang **Save**. Isinasama sa iyong [podcast feed](./podcast-feed.md) ang mga sermon na may nakatakdang field na ito (o direktang link ng video file), at makikita ng mga miyembro ang **Listen** at **Download audio** sa mga ito sa app.

## Pag-link sa Pinakabagong Sermon {#linking-to-the-latest-sermon}

May link ang website ng iyong simbahan na laging nagbubukas ng pinakabago mong sermon: `/sermons/latest` (halimbawa, `https://yourchurch.b1.church/sermons/latest`). Dinadala nito ang bisita sa pampublikong sermon na may pinakahuling **Publish Date**, kaya maaari mo itong ilagay sa navigation menu, newsletter, o email signature nang isang beses at hindi na kailangang i-update. Kung walang sermon, bubuksan nito ang pahinang Sermons. Tingnan ang [Sermons](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) para sa nakikita ng mga bisita.

## Ang Iyong Podcast Feed {#your-podcast-feed}

Kapag may kahit isang sermon na may nakalakip na audio o video file, awtomatikong gagawa ang B1 Admin ng podcast RSS feed para sa iyong simbahan -- walang kailangang i-on. Makikita ito sa panel na **Podcast Feed** sa tabi ng listahan ng sermon (sa ilalim ng panel na **Playlists**): i-click ang icon ng kopya para kopyahin ang URL ng feed, pagkatapos ay isumite ang URL na iyon sa Apple Podcasts, Spotify, o anumang podcast directory. Para sa nilalaman ng feed, saan kinukuha ang pamagat at artwork nito, at kung paano ito isusumite, tingnan ang [Podcast Feed](./podcast-feed.md).

:::info
Hindi lalabas sa podcast feed ang mga sermon na naka-link lang sa embedded player (tulad ng video ID ng YouTube o Vimeo) -- kailangan ng mga podcast app ang direkta at madadownload na media file. Magdagdag ng **Audio File URL** para maisama ang sermon.
:::

## Pag-iskedyul ng Sermon para sa Live Stream

Pagkatapos magdagdag ng sermon, maaari mo itong i-play sa iyong live stream page sa oras ng serbisyo:

1. Sa Jump menu, piliin ang **Sermons > Live Stream Times**.
2. Magdagdag o mag-edit ng serbisyo at, sa ilalim ng **Video Settings**, piliin ang iyong sermon mula sa dropdown na **Sermon**. Iwanan itong **Latest Sermon** para laging i-play ang sermon na may pinakabagong **Publish Date**.
3. Ipe-play ang sermon sa itinakdang oras ng serbisyo (o mas maaga, kung naka-set ang **Start Video Early**). Tingnan ang [Live Streaming](./live-streaming.md).

:::info
Para mag-import ng maraming sermon nang sabay-sabay sa halip na isa-isa, gamitin ang [Bulk Import](./bulk-import.md) para kunin ang mga video direkta mula sa iyong YouTube o Vimeo channel, o mga episode mula sa podcast feed.
:::

## Mga Kaugnay na Artikulo

- [Playlists](./playlists.md) -- Ayusin ang mga sermon sa mga series
- [Podcast Feed](./podcast-feed.md) -- Ilathala ang iyong mga sermon bilang podcast
- [Live Streaming](./live-streaming.md) -- I-configure ang iskedyul ng iyong streaming
- [Bulk Import](./bulk-import.md) -- Mag-import ng maraming sermon nang sabay
- [Sermons (Members)](../../b1-church/content/sermons.md) -- Paano nanonood at nakikinig ang mga miyembro
