---
title: "Gabay: Buuin ang Iyong Sermon Library at Live Stream"
description: "I-import ang iyong mga sermon mula sa YouTube o Vimeo, ayusin ang mga ito sa mga playlist, at mag-set up ng paulit-ulit na live stream na may chat sa B1 Admin para sa website ng iyong simbahan."
---

# Buuin ang Iyong Sermon Library at Live Stream {#build-your-sermon-library-live-stream}

<div class="article-intro">

Ilagay online ang iyong archive ng sermon at i-set up ang live streaming — mula sa pag-import ng iyong kasalukuyang YouTube o Vimeo library hanggang sa pag-iskedyul ng paulit-ulit na live na serbisyo na may interaktibong chat. Sa pagtatapos, makakapanood na ang iyong kongregasyon ng mga nakaraang sermon at makakasali sa mga live na serbisyo sa iyong website at mobile app.

</div>

## Training Video {#training-video}

<YouTube id="b3B3A25g2Sk" title="Pagbuo ng Iyong Sermon Library sa B1" next="Pag-set up ng Live Streaming sa B1" nextUrl="/docs/b1-admin/sermons/live-streaming" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- B1 Admin account na may pahintulot sa pamamahala ng content
- YouTube o Vimeo channel na may mga video ng sermon, at ang channel ID nito (para sa pag-import ng iyong archive)
- YouTube Channel ID (para sa live streaming — hanapin ito sa iyong YouTube Studio settings)

</div>

## Hakbang 1: Gumawa ng Sermon Playlist {#step-1-create-sermon-playlists}

Inaayos ng mga playlist ang iyong mga sermon sa mga serye at koleksyon para madaling mabrowse.

Sundin ang gabay na [Playlists](../sermons/playlists.md) para:

1. Sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu), piliin ang **Sermons > Sermons** at hanapin ang panel na **Playlists**
2. I-click ang **Add playlist** (o **Create First Playlist**) para gumawa ng mga serye/koleksyon tulad ng "2024 Sunday Messages", "Marriage Series", "Christmas Services"
3. Ilagay ang **Playlist Title**, **Description**, at **Publish Date**, i-click ang **Add Thumbnail** para magdagdag ng larawan, at i-click ang **Save**

:::tip
Gumawa ng mga playlist bago magdagdag ng mga sermon. Mas madaling ayusin ang mga sermon sa tamang serye habang idinadagdag mo ang mga ito.
:::

## Hakbang 2: I-import ang Iyong Kasalukuyang mga Sermon {#step-2-import-your-existing-sermons}

Kung mayroon ka nang mga video ng sermon sa YouTube o Vimeo, maaari mo itong kunin nang sabay-sabay.

Sundin ang gabay na [Bulk Import](../sermons/bulk-import.md) para:

1. I-click ang **Add Sermon** at piliin ang **Bulk Import**, pagkatapos ay piliin ang YouTube o Vimeo
2. Ilagay ang iyong **YouTube Channel ID** o **Vimeo Channel ID** at i-click ang **Fetch** para ilista ang mga video ng channel
3. Lagyan ng check ang mga video na gusto mo, pumili ng playlist sa **Import Into Playlist**, at i-click ang **Import**

## Hakbang 3: Magdagdag ng Indibidwal na mga Sermon {#step-3-add-individual-sermons}

Para sa mga isahang karagdagan o sermon na wala sa bulk import, idagdag ang mga ito nang isa-isa.

Sundin ang gabay na [Managing Sermons](../sermons/managing-sermons.md) para:

1. I-click ang **Add Sermon** at piliin ang **Add Sermon**
2. Pumili ng **Playlist** at ang **Video Provider** (YouTube, Vimeo, Facebook, o Custom Embed Url), pagkatapos ay i-paste ang video link o ID
3. Para sa YouTube at Vimeo, i-click ang **Fetch** para mapunan ang pamagat, paglalarawan, thumbnail, tagal, at petsa ng paglathala mula sa video, pagkatapos ay i-click ang **Save**

Kung may na-import na video na hindi mo gusto, lagyan ng check ang mga ito sa sermon list at i-click ang **Delete Selected** para burahin ang mga ito nang sabay-sabay. Tingnan ang [Deleting Several Sermons at Once](../sermons/managing-sermons.md#deleting-several-sermons-at-once).

## Hakbang 4: Mag-set up ng Live Streaming {#step-4-set-up-live-streaming}

Ikonekta ang iyong YouTube channel para awtomatikong makuha ng iyong B1 site ang iyong live stream.

Sundin ang gabay na [Live Streaming](../sermons/live-streaming.md) para:

1. Sa pahinang **Sermons**, i-click ang **Add Sermon**, piliin ang **Add Permanent Live URL**, ilagay ang iyong **YouTube Channel ID**, at i-click ang **Save**
2. Sa Jump menu, piliin ang **Sermons > Live Stream Times**, i-click ang **Add Service**, itakda ang **Service Time** (hal., Linggo nang 10:00 AM) na naka-on ang **Recurs Weekly**, at piliin ang iyong permanent live URL sa dropdown na **Sermon**
3. I-customize ang mga tab ng streaming page (Chat, Prayer, at mga external link) sa pahinang **Sermons > Settings**

:::info
Kapag nag-live ka sa YouTube, awtomatikong makukuha ng B1 streaming page ang stream. Walang kailangang karagdagang hakbang tuwing Linggo ng umaga.
:::

## Hakbang 5: Ipakita sa Iyong Website {#step-5-display-on-your-website}

Gawing madaling ma-access ng mga bisita ang iyong sermon library at live stream.

Sundin ang gabay na [Page Editor](../website/page-editor.md) para:

1. Magdagdag ng **Sermons** element sa isang pahina ng iyong B1 website para makapagbrowse ang mga bisita sa iyong library
2. Magdagdag ng **Stream** element para sa karanasan ng live na panonood

:::tip
Magdagdag ng "Latest Sermon" na link sa navigation ng iyong site na tumuturo sa `/sermons/latest`. Palagi itong magbubukas sa pinakabagong sermon mo, kaya hindi mo na ito kailangang i-update. Tingnan ang [Linking to the Latest Sermon](../sermons/managing-sermons.md#linking-to-the-latest-sermon).
:::

## Hakbang 6: Access sa Mobile {#step-6-mobile-access}

Maaaring ma-access ng mga miyembro ang mga sermon at live na serbisyo mula sa anumang device.

1. Maaaring manood ng mga sermon ang mga miyembro sa [B1.church at sa B1 App](../../b1-church/content/sermons.md)
2. Gumagana ang live streaming na may chat sa mga telepono at computer

:::info
Pinapayagan ng live chat feature ang iyong online na kongregasyon na makilahok nang real time, parang nasa loob mismo ng silid.
:::

## Tapos Ka Na! {#youre-done}

Online na ang iyong sermon library at naka-configure na ang iyong live stream. Maaaring balikan ng mga miyembro ang mga nakaraang sermon anumang oras at sumali sa mga live na serbisyo mula saanman. Idagdag ang bawat bagong sermon gamit ang **Add Sermon** (o ibang **Bulk Import**) pagkatapos itong i-post sa YouTube o Vimeo.

## Mga Kaugnay na Artikulo {#related-articles}

- [Playlists](../sermons/playlists.md) — ayusin ang mga sermon sa mga serye
- [Bulk Import](../sermons/bulk-import.md) — mag-import mula sa YouTube o Vimeo
- [Managing Sermons](../sermons/managing-sermons.md) — magdagdag at mag-edit ng indibidwal na sermon
- [Live Streaming](../sermons/live-streaming.md) — i-configure ang mga live na serbisyo
- [Stream Settings](../sermons/stream-settings.md) — chat, mga content tab, at ang stream page
- [Podcast Feed](../sermons/podcast-feed.md) — ang awtomatikong RSS feed para sa mga podcast app
- [Sermons (Members)](../../b1-church/content/sermons.md) — karanasan sa panonood ng sermon para sa mga miyembro
- [Live Streaming (Members)](../../b1-church/content/live-streaming.md) — karanasan sa live stream para sa mga miyembro
