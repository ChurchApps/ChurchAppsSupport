---
title: "Mga Endpoint ng Content"
description: "Sanggunian ng endpoint para sa ChurchApps Content API: mga pahina ng website, blog post, sermon, event, registration, pag-book ng kuwarto at resource, file, storage, Bible lookup, at kanta."
---

# Content Endpoints

<div class="article-intro">

Pinamamahalaan ng Content module ang mga pahina ng website, seksyon, elemento, block, blog post, redirect, sermon, playlist, streaming service, event, RSVP, registration sa event at mga bayad nito, pag-book ng kuwarto at resource kasama ang daloy ng pag-apruba nito, curated na kalendaryo, file, mga bring-your-own storage provider, galeriya, mga salin ng Bible at paghahanap ng talata, kanta, arrangement, global style, stock photo, at mga setting. Ito ang pinakamalaking module sa API at pinapagana nito ang CMS, media at streaming, kalendaryo at registration sa event, pagpaplano ng pagsamba, at mga tampok ng Bible sa lahat ng ChurchApps application.

</div>

**Batayang path:** `/content`

## Pages

Batayang path: `/content/pages`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | I-load ang buong page tree (mga seksyon, elemento, block) gamit ang URL o ID. Tinatanggal ang mga internal na ID kapag URL ang ginamit sa pagkuha. Ang mga pagkuhang gamit ang URL ay sumusunod sa `pages.visibility`: ang pahinang may restriksyon ay nagbabalik ng `{ restricted: true, visibility }` maliban kung natutugunan ng (opsyonal) JWT ang restriksyon |
| GET | `/public/:churchId` | Public | — | Ilista ang mga pampublikong pahina (`url`, `title`, `metaDescription`); `visibility = everyone` lamang |
| GET | `/:id` | JWT | — | Kunin ang pahina ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng pahina ng simbahan |
| POST | `/duplicate/:id` | JWT | Content.Edit | Kopyahin ang pahina kasama ang lahat ng seksyon at elemento |
| POST | `/temp/ai` | JWT | Content.Edit | I-save ang pahinang ginawa ng AI (pahina, mga seksyon, at mga elemento sa iisang call) |
| POST | `/importTree` | JWT | Content.Edit | Gumawa ng pahina mula sa nested na tree (`title`, `url`, `sections[].elements[]…`). Palaging ipinapasok sa ilalim ng simbahan ng tumatawag; hindi pinapansin ang mga ID sa body. Dapat isama ang mga `column` child ng mga row. Pinakamataas na 30 seksyon / 500 elemento |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga pahina (batch) |
| POST | `/:id/publish` | JWT | Content.Edit | I-publish ang pahina: nag-iimbak ng snapshot ng kasalukuyang mga seksyon at elemento nito. Ang mga public tree request ay naghahatid na ng snapshot na iyon, habang patuloy na nakikita ng mga editor ang working copy. Nagbabalik ng `{ publishedAt }`. `404` kung wala ang pahina |
| POST | `/:id/discard` | JWT | Content.Edit | Itapon ang mga hindi pa nai-publish na pagbabago: pinapalitan ang working sections at elements ng pahina ng published snapshot. Nagbabalik ng `{ success: true }`. `400` kung walang published na bersyon ang pahina |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang pahina |
| DELETE | `/:id/published` | JWT | Content.Edit | Alisin ang published snapshot ng pahina (binubura ang `publishedAt`), kaya muling ang working copy ang inihahatid sa public tree request |

### Halimbawa: I-load ang Page Tree

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Sections

Batayang path: `/content/sections`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang seksyon ayon sa ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Kopyahin ang seksyon o gawing reusable na block |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga seksyon (batch). Awtomatikong ina-update ang sort order |
| POST | `/tree` | JWT | Content.Edit | Gumawa ng isang seksyon kasama ang buong nested na tree ng mga elemento nito sa iisang tawag. Body: `{ section }`, kung saan ang `section` ay may `pageId` o `blockId` at nested na `elements[]`. Palaging naglalagay ng mga bagong row sa ilalim ng simbahan ng tumatawag; hindi pinapansin ang mga ID sa body. Nagbabalik ng na-save na seksyon at awtomatikong ina-update ang sort order. `400` na may `errors[]` kapag kulang ang parehong `pageId` at `blockId`, kapag hindi wasto ang JSON ng `answersJSON`, `stylesJSON` o `animationsJSON`, o kapag hindi pumasa sa validation ang answers ng isang elemento |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang seksyon (awtomatikong ina-update ang sort order) |

## Elements

Batayang path: `/content/elements`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang elemento ayon sa ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Kopyahin ang elemento kasama ang lahat ng child nito |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga elemento (batch). Awtomatikong pinamamahalaan ang row column at carousel slide |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang elemento |

## Blocks

Batayang path: `/content/blocks`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang block ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng block |
| GET | `/:churchId/tree/:id` | Public | — | I-load ang buong block tree na may mga seksyon at elemento |
| GET | `/blockType/:blockType` | JWT | — | I-load ang mga block ayon sa uri (hal. footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | I-load ang footer block tree ng isang simbahan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga block |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang block |

## Links

Batayang path: `/content/links`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Kunin ang link ayon sa ID. Ang link sa `personLink` category (link sa record ng isang tao) ay nagbabalik ng `401` kung walang People.View |
| GET | `/` | JWT | — (People.View for person links) | Ilista ang lahat ng link. Opsyonal ang filter na `?category=`. Hindi kasama ang mga person link maliban kung hinihiling ang `?category=personLink&linkData=` (ang person id), na nangangailangan ng People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | I-load ang mga link na sinala ayon sa visibility (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | I-load ang mga link ng simbahan ayon sa kategorya (pampubliko) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Gumawa o mag-update ng mga link (batch). Awtomatikong nag-aayos ayon sa kategorya. Ang batch ng `personLink` na link ay nangangailangan ng People.Edit sa halip, at bawat isa ay dapat magdala ng `linkData` (ang person id). Hindi maaaring paghaluin ang person link sa ibang link sa iisang batch, at hindi maaaring ilipat ang umiiral na link papasok o palabas ng `personLink` category (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Burahin ang link |

## Global Styles

Batayang path: `/content/globalStyles`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/church/:churchId` | Public | — | I-load ang global style ng simbahan (nagbabalik ng default kung walang nakatakda) |
| GET | `/:id` | JWT | — | Kunin ang global styles record ayon sa ID |
| GET | `/` | JWT | — | I-load ang global style para sa naka-authenticate na simbahan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng global styles |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang global styles |

## Page History

Batayang path: `/content/pageHistory`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | Ilista ang mga entry ng kasaysayan ng isang pahina |
| GET | `/block/:blockId` | JWT | Content.Edit | Ilista ang mga entry ng kasaysayan ng isang block |
| GET | `/:id` | JWT | Content.Edit | Kunin ang entry ng kasaysayan ayon sa ID |
| POST | `/` | JWT | Content.Edit | I-save ang snapshot ng pahina/block. Pana-panahong nililinis ang mga entry na mas matanda sa 30 araw |
| POST | `/restore/:id` | JWT | Content.Edit | Ibalik ang pahina/block mula sa snapshot ng kasaysayan (binubura ang kasalukuyang content at muling ginagawa mula sa snapshot) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Ibalik mula sa inline na snapshot object. Body: `{ pageId, blockId, snapshot }` |

## Posts (Blog)

Batayang path: `/content/posts`

Ang mga blog post ay hiwalay na row: `title`, `slug` (natatangi bawat simbahan), `excerpt`, `content` (markdown na katawan), `authorId`, `photoUrl`, `publishDate`, `category`, at `tags`. Tinatrim ang `category` kapag na-save ang post. Nai-publish ang post kapag nakatakda na ang `publishDate` at nasa nakaraan na. Dinadagdagan ng `authorName` na kinuha mula sa `authorId` ang bawat post sa mga read endpoint. Tingnan ang [Website Builder Architecture](../../architecture/website-builder.md#blog).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | Ilista ang mga nai-publish na post, may pagination (hanggang 50 bawat pahina). Ulitin ang `category` (`?category=A&category=B`, hanggang 50) para magbalik ng mga post sa alinman sa mga nakalistang kategorya; hindi pinapansin ng pagtutugma ang mga nangungunang at sumusunod na espasyo |
| GET | `/public/:churchId/categories` | Public | — | Mga natatanging kategorya sa mga nai-publish na post, tinrim at inayos ayon sa alpabeto |
| GET | `/public/:churchId/slug/:slug` | Public | — | Kunin ang nai-publish na post ayon sa slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | RSS 2.0 feed ng mga nai-publish na post (ang mga link ay binubuo bilang `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Kunin ang post ayon sa ID. Nagbabalik ng `null` para sa draft o naka-schedule na post maliban kung may Content.Edit ang tumatawag |
| GET | `/` | JWT | — | Ilista ang lahat ng post para sa simbahan. Ang mga tumatawag na walang Content.Edit ay makakakuha lamang ng mga nai-publish na post na pinapayagan nilang basahin |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga post (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang post |

## Redirects

Batayang path: `/content/redirects`

Mga URL redirect bawat simbahan (`fromPath` → `toPath`), hanggang 200 bawat simbahan. Ang mga path ay ina-normalize (naka-lowercase, may leading slash, walang trailing slash), at natatangi ang `fromPath` bawat simbahan. Ni-re-resolve ito ng B1App kapag may hindi nahanap na pahina (404) at nagpapadala ng HTTP 308.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?path=` | Public | — | I-resolve ang isang path (o ilista ang lahat ng redirect kapag inalis ang `path`) |
| GET | `/:id` | JWT | — | Kunin ang redirect ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng redirect ng simbahan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga redirect. Tinatanggihan ang `fromPath = toPath` at ipinapatupad ang 200-row na limitasyon |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang redirect |

## Sermons

Batayang path: `/content/sermons`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Kunin ang halimbawang istruktura ng FreeShow playlist |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Kunin ang TV app wrapper na may mga source ng sermon, lesson, at FreeShow |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Kunin ang isang sermon bilang TV feed playlist |
| GET | `/public/tvFeed/:churchId` | Public | — | Kunin ang lahat ng pampublikong playlist/sermon bilang TV feed |
| GET | `/public/:churchId` | Public | — | Ilista ang lahat ng pampublikong sermon ng simbahan |
| GET | `/public/download/:churchId/:sermonId` | Public | — | Redirect na `302` papunta sa media file ng nai-publish na sermon: ang `audioUrl` nito, o ang `videoUrl` nito kapag direktang tumuturo ito sa `.mp3`, `.m4a`, o `.mp4` na file. Ang file na in-upload sa sermon files ng simbahan sa S3 storage ng platform ay nakakakuha ng panandaliang signed link na nagda-download sa ilalim ng pamagat ng sermon. `404` kapag wala ang sermon, hindi pa nai-publish, o walang direktang media URL |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Podcast RSS 2.0 feed (`application/rss+xml`, may mga iTunes tag) ng mga nai-publish na sermon ng simbahan na may direktang media file (kaparehong patakaran ng download route). Ang link ng item ay binubuo bilang `{siteUrl}/sermons/{id}`. Ang pamagat ay galing sa setting na `podcastTitle` (pangalan ng simbahan kapag walang nakatakda) at ang larawan ay galing sa `podcastImage` (logo ng simbahan kapag walang nakatakda) |
| GET | `/timeline?sermonIds=` | JWT | — | I-load ang timeline data para sa mga sermon |
| GET | `/lookup?videoType=&videoData=` | Public | — | Maghanap ng metadata ng sermon mula sa YouTube o Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Gumawa ng mga mungkahi sa social media post gamit ang AI mula sa subtitle ng sermon |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Gumawa ng AI lesson outline mula sa isang URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Mag-import ng mga video mula sa YouTube channel. Dine-decode ang mga HTML entity na ibinabalik ng search API ng YouTube sa mga pamagat at paglalarawan (gaya ng `&amp;` at `&#39;`) |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Mag-import ng mga video mula sa Vimeo channel |
| GET | `/:id` | JWT | — | Kunin ang sermon ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng sermon |
| POST | `/` | JWT | StreamingServices.Edit | Gumawa o mag-update ng mga sermon. Tumatanggap ng array o iisang sermon object (palaging nagbabalik ng array); nagbabalik ng 400 ang walang laman na body. Sinusuportahan ang base64 na thumbnail upload |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Burahin ang sermon |

### Halimbawa: Maghanap ng YouTube Sermon

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Playlists

Batayang path: `/content/playlists`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang playlist ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng playlist |
| GET | `/public/:churchId` | Public | — | Ilista ang lahat ng pampublikong playlist ng simbahan |
| POST | `/` | JWT | StreamingServices.Edit | Gumawa o mag-update ng mga playlist (batch, sinusuportahan ang base64 na thumbnail upload) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Burahin ang playlist |

## Streaming Services

Batayang path: `/content/streamingServices`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Kunin ang naka-encrypt na host chat room ID para sa isang service |
| GET | `/` | JWT | — | Ilista ang lahat ng streaming service. Awtomatikong binubura ang mga expired na hindi paulit-ulit na service at inuusad ang mga paulit-ulit |
| POST | `/` | JWT | StreamingServices.Edit | Gumawa o mag-update ng mga streaming service (batch) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Burahin ang streaming service (binubura rin ang mga naka-block na IP) |

## Podcast Feeds

Batayang path: `/content/podcast`

Nagbabasa ng podcast feed ng third-party para sa podcast element ng website. Ang sariling sermon podcast feed ng simbahan ay `GET /content/sermons/rss/:churchId`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/feed?url=` | Public | — | Kunin ang podcast RSS feed at ibalik ito bilang JSON: `{ title, description, image, link, author, episodes }`, kung saan bawat episode ay `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` sa segundo; unang 200 episode). Naka-cache ang mga resulta nang 15 minuto. `400` kapag kulang ang `url`, hindi `http`/`https`, o tumuturo sa naka-block o pribadong host; `422` kapag hindi RSS feed ang sagot; `502` kapag hindi ma-load ang feed |

## Events {#events}

Batayang path: `/content/events`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | I-load ang timeline event ng isang grupo (kasama ang mga exception date, para malaktawan ang mga binurang occurrence) |
| GET | `/timeline?eventIds=` | JWT | — | I-load ang timeline event para sa mga grupo ng kasalukuyang user (kasama ang mga exception date) |
| GET | `/registerable` | JWT | — | Ilista ang mga event ng simbahan na may nakatakdang `registrationEnabled`, nakaayos ayon sa simula |
| GET | `/requests/mine` | JWT | — | Ilista ang mga event request na isinumite ng tumatawag (mga event na ang `requestedBy` ay ang person ng tumatawag), pinakabagong simula muna. Bawat event ay may `bookings` array na may booking nitong kuwarto at resource (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Kaparehong `/requests/mine`, para sa ibang tao |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Ilista ang mga event request na naghihintay ng pag-apruba (`approvalStatus` = `pending`), nakaayos ayon sa simula |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Ilista ang mga na-apruba at tinanggihang event request, pinakabagong simula muna |
| GET | `/subscribe/mine` | JWT | — | Kunin ang personal na calendar feed credentials ng tumatawag: `{ churchId, personId, token }`. Kapag naipasa ang lahat ng tatlo sa `GET /subscribe` (`?churchId=&personId=&token=`), ibinabalik nito ang ICS feed ng taong iyon; ang maling token ay makakakuha ng `401`. Ang token ay isang signature na nakatali sa simbahan at tao at walang expiry. `400` kapag walang person record ang user |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Mag-subscribe sa mga event bilang ICS calendar feed (`text/calendar`). Kailangan ang `churchId` (`400` kung wala), kasama ang isa sa: `groupId` (mga pampublikong event ng grupo); `roomId` (mga event na may naaprubahang booking ng kuwartong iyon, kung saan ang mga event na hindi pampubliko ay nakalista bilang "Reserved" nang walang deskripsyon o lokasyon); `curatedCalendarId` (ang mga pampublikong event sa curated na kalendaryong iyon); o `personId` kasama ang `token` mula sa `/subscribe/mine` (mga paparating at paulit-ulit na event ng mga grupo ng tao, kasama ang mga pampublikong event mula sa curated calendar ng simbahan; `401` kapag wala o mali ang token). Kapag maraming ipinadala, ang una sa pagkakasunod na iyon ang gagamitin |
| GET | `/group/:groupId` | JWT | — | Kunin ang mga event ng grupo (kasama ang mga exception date) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Ilista ang mga pampublikong event na ang `tags` ay naglalaman ng ibinigay na tag, nakaayos ayon sa simula. Hindi kasama ang `confirmationMessage` |
| GET | `/public/registerable/:churchId` | Public | — | Ilista ang mga event ng simbahan na may nakatakdang `registrationEnabled`, nakaayos ayon sa simula. Hindi kasama ang `confirmationMessage` |
| GET | `/public/group/:churchId/:groupId` | Public | — | Kunin ang mga pampublikong event ng grupo |
| GET | `/public/:churchId/:id` | Public | — | Kunin ang isang event para sa pampublikong pahina nito, kasama ang `roomNames` (mga kuwarto mula sa mga booking na hindi tinanggihan). Nagbabalik ng `null` para sa nakabinbin o tinanggihang event, at para sa mga pribadong event na hindi tumatanggap ng registration |
| GET | `/public/:churchId/:id/ical` | Public | — | I-download ang iisang event bilang `.ics` file (`text/calendar`, may mga exception date na nailapat). `404` kapag nakatago ang event ayon sa parehong patakaran |
| GET | `/holidays?start=&end=` | JWT | — | Ilista ang mga holiday sa isang saklaw ng petsa bilang `[{ date, name }]` (ang `date` ay `YYYY-MM-DD`), mula sa nakapirming set ng mga holiday sa US. Ang `start` ay default sa ngayon at ang `end` ay default sa isang taon pagkatapos ng `start` |
| GET | `/:id` | JWT | — | Kunin ang event ayon sa ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Gumawa o mag-update ng mga event (batch). Kung walang Content.Edit o Calendars.Admin, bawat event sa batch ay dapat may `groupId` ng grupong pinamumunuan ng tumatawag, at ang event na ina-update ay dapat nang kabilang sa grupong pinamumunuan ng tumatawag (`401` kung hindi) |
| POST | `/conflicts` | JWT | — | Suriin ang iminumungkahing event at ang mga booking nito sa kuwarto/resource para sa mga salungatan bago i-save. Body: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Nagbabalik ng array ng `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, kung saan ang `type` ay `room` (nakareserba na), `resource` (kulang ang natitirang dami), o `blockout`; ang walang laman na array ay nangangahulugang walang salungatan. Hindi pinapansin ang mga tinanggihang booking at ang mga booking ng mismong `eventId`, at sinusuri ang mga paulit-ulit na event nang halos isang taon ang layo |
| POST | `/request` | JWT | — | Magsumite ng event request. Body: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Gumagawa ng pribadong event na may `approvalStatus` = `pending` at `requestedBy` na nakatakda sa tumatawag, kasama ang isang booking bawat kuwarto at resource (hanggang 50 ng bawat isa; nilalaktawan ang hindi kilalang id). Pinapanatili ang `groupId` lamang kapag kasapi ng grupong iyon ang tumatawag o may Content.Edit. Nagbabalik ng `{ event, bookings }`. `401` kapag walang person record ang user |
| POST | `/ical` | JWT | Content.Edit | Maramihang gumawa ng mga event mula sa iCalendar file. Body: `{ ics, groupId, visibility? }`, kung saan ang `ics` ay ang teksto ng file at ang `visibility` ay default sa `public`. Gumagawa ng isang event sa grupo bawat `VEVENT` (hanggang 500) kasama ang pamagat, deskripsyon, lokasyon, simula, katapusan, all-day flag, at recurrence rule nito; ang mga oras na walang magagamit na `TZID` ay binabasa ayon sa time zone ng simbahan. Nagbabalik ng mga nilikhang event. `400` kapag kulang ang `ics` o `groupId` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Aprubahan ang event request: itinatakda ang `approvalStatus` sa `approved`, itinatala ang `resolvedBy` at `resolvedDate`, ginagawang pampubliko ang event, at inaabisuhan ang humiling. `404` kung wala ang event |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Tanggihan ang event request: itinatakda ang `approvalStatus` sa `rejected`, ginagawang pribado ang event, at inaabisuhan ang humiling. Body: `{ reason? }` (opsyonal, idinaragdag sa abiso ang unang 500 character). `404` kung wala ang event |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Ilipat ang request sa ibang tao. Body: `{ personId }`. Itinatakda ang `requestedBy` sa bawat booking ng event at, kapag ang event mismo ay isang request (may `approvalStatus`), sa event. Nagbabalik ng `{ event, bookings }`. `404` kung wala ang event; `400` kapag kulang ang `personId` o hindi ito tao sa simbahan |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Burahin ang event at ang mga booking nito. Maaaring burahin ito ng mga lider ng grupo ng event, at maaaring bawiin ng humihiling ang sarili niyang nakabinbing request |

Kasama sa mga record ng event ang `photoUrl` (ang 16:9 na larawan ng event na ipinapakita sa pampublikong pahina ng event at sa mga tile ng paparating na event), `tags` (pinaghihiwalay ng kuwit, ginagamit ng tag filter ng Calendar element ng website), at `notesViewRole` / `notesPostRole` (`staff` kapag `null`, `leaders`, o `members`), na kumokontrol sa `eventNote` conversation ng event. Tingnan ang [Group and event notes access control](./messaging.md#group-and-event-notes-access-control). Kasama rin sa mga pampublikong curated-event response ang `photoUrl` at `tags` ng bawat event.

Ang event request (`POST /request`) ay isang event na may `approvalStatus` = `pending` at `requestedBy` na tao. Nananatili ito sa `GET /pending` hanggang may magsa-approve o magre-reject nito na may Content.Edit o Calendars.Admin. Ang pag-apruba o pag-reject sa event ay hindi nagbabago sa mga booking nitong kuwarto at resource, na may sarili nilang status. Tingnan ang [Event Bookings](#event-bookings).

## Event RSVPs

Batayang path: `/content/events`

Nabibilang sa mga group event ang mga RSVP at naka-imbak ang mga ito bawat occurrence: isang tugon (`yes`, `no`, o `maybe`) bawat tao para sa bawat `occurrenceStart`. Ang "Group member" sa ibaba ay miyembro ng grupo ng event.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | Bilang ng RSVP para sa mga event ng grupo sa isang window ng petsa (default: ngayon hanggang 90 araw sa hinaharap). Nagbabalik ng isang entry bawat occurrence na may tugon: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, kung saan ang `mine` ay ang sariling tugon ng tumatawag o `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Ilista ang mga tugon para sa isang occurrence: `[{ id, personId, response, occurrenceStart }]`. `400` kung walang `occurrenceStart`; `404` kung wala ang event |
| POST | `/:eventId/rsvp` | JWT | Group member | Itakda ang sariling tugon ng tumatawag para sa isang occurrence. Body: `{ occurrenceStart, response }`. Ang pag-save ulit ay pumapalit sa naunang tugon. `400` kapag may `rsvpDisabled` ang event, kulang ang `occurrenceStart`, o hindi `yes`, `no` o `maybe` ang `response`; `404` kung wala ang event |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Alisin ang sariling tugon ng tumatawag para sa isang occurrence. `400` kung walang `occurrenceStart`; `404` kung wala ang event |

## Event Exceptions

Batayang path: `/content/eventExceptions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang exception ng event ayon sa ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Gumawa o mag-update ng mga exception ng event (batch). Maaari lamang magdagdag ng exception ang mga lider para sa mga event sa mga grupong pinamumunuan nila |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Burahin ang exception ng event |

## Event Bookings {#event-bookings}

Batayang path: `/content/eventBookings`

Naglalaan ang booking ng kuwarto, o ng dami ng resource, para sa isang event, at may `status` na `pending`, `approved`, o `rejected`. Iniuugnay ng mga booking ang mga event request route sa ilalim ng [Events](#events) sa mga seksyong [Rooms](#rooms), [Resources](#resources), [Calendar Blockouts](#calendar-blockouts), at [Event Templates](#event-templates) sa ibaba. Agad na naaaprubahan ang bagong booking kapag walang `approvalGroupId` ang kuwarto o resource nito, o kapag kasapi ng grupong iyon ang taong gumagawa nito; kung hindi, nananatili itong `pending` hanggang may miyembro ng approval group, o sinuman na may Content.Edit o Calendars.Admin, na mag-approve o mag-reject nito. Ang scheduled job ay nagpapadala ng email sa mga miyembro ng approval group tungkol sa mga bagong nakabinbing booking bilang digest. Minamarkahan ng blockout ang mga oras kung kailan hindi available ang isang kuwarto, resource, o ang buong pasilidad, at iniuulat ng conflict check (`POST /content/events/conflicts`) ang mga ito kasama ang mga nagkakapatong na booking. Ang mga template ay mga nakasave na preset para sa mga bagong event (pamagat, deskripsyon, tagal, visibility, kuwarto at resource); nag-iimbak lamang ang API ng mga ito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | — | Ilista ang mga booking ng isang event, bawat isa ay may `roomName` o `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Ilista ang mga booking na hindi tinanggihan, para sa availability calendar. Bawat row ay nagdadagdag ng `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` at `resourceName`. Ibinabalik ang mga one-time na event kapag nagkakapatong sila sa window (default: ngayon hanggang isang taon sa hinaharap); palaging ibinabalik ang mga paulit-ulit na event at ang client ang nagpapalawak sa mga ito. Opsyonal ang `roomId` at `resourceId` bilang filter |
| GET | `/pending` | JWT | — | Inbox ng mga approval: nakabinbing booking, pinakamatandang request muna, kasama ang detalye ng event, kuwarto, at resource at isang `conflicts` array (kaparehong hugis ng `POST /content/events/conflicts`). Nakikita ng mga tumatawag na may Content.Edit o Calendars.Admin ang bawat nakabinbing booking; nakikita lamang ng ibang tumatawag ang mga booking kung saan ang kuwarto o resource ay may approval group na kinabibilangan nila |
| GET | `/resolved` | JWT | — | Kasaysayan ng mga approval: mga na-apruba at tinanggihang booking, pinakahuling na-desisyunan muna, nalilimitahan sa parehong booking ng `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, o group leader | Gumawa o mag-update ng mga booking (batch). Bawat item ay may `eventId`, `roomId` o `resourceId` (`400` kapag parehong ipinadala), `quantity` (default 1), at opsyonal na `setupMinutes` / `teardownMinutes` (padding sa paligid ng bawat occurrence) o `startTime` / `endTime` (isang absolute window na ginagamit sa halip na oras ng event). Maaari lamang mag-book ang mga lider para sa mga event ng grupong pinamumunuan nila. Itinatala ng bagong booking ang tumatawag bilang `requestedBy` at kinukuha ang status nito mula sa patakaran ng approval group sa itaas. Sine-save lamang ng update ang `quantity`, `status`, ang setup/teardown minutes at `startTime` / `endTime`: nakapirmi ang event, kuwarto, at resource ng booking kapag nagawa na ito, at tanging ang mga tumatawag na may Content.Edit o Calendars.Admin ang makapagtatakda ng `status` (para sa lider, pinananatili ito, o muling kinukuwenta kapag nagbago ang quantity, ang setup/teardown minutes, o ang `startTime` / `endTime`, kaya maaaring bumalik sa `pending` ang isang naaprubahang booking). `404` kapag wala ang `id` |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Aprubahan ang booking: itinatakda ang `status` sa `approved`, itinatala ang `resolvedBy` at `resolvedDate`, at inaabisuhan ang humiling. Opsyonal na body: `{ publish?, curatedCalendarId? }`. Ang `publish: true` ay ginagawang pampubliko rin ang event ng booking at kailangan ng Content.Edit o Calendars.Admin; kapag may `curatedCalendarId`, idinaragdag din sa curated na kalendaryong iyon ang event, na kailangan ng Content.Edit (`400` kung wala ang kalendaryo). `404` kung wala ang booking |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Tanggihan ang booking: itinatakda ang `status` sa `rejected`, itinatala ang `resolvedBy` at `resolvedDate`, at inaabisuhan ang humiling. Body: `{ reason? }` (opsyonal, idinaragdag sa abiso ang unang 500 character). `404` kung wala ang booking |
| DELETE | `/:id` | JWT | Content.Edit or own request | Burahin ang booking. Ang mga tumatawag na walang Content.Edit ay maaari lamang magbura ng mga booking na sila mismo ang humiling. `404` kung wala ang booking |

## Rooms {#rooms}

Batayang path: `/content/rooms`

Mga kuwartong maaaring i-book ng mga event. Mga field: `name`, `description`, `capacity`, `categoryName`, `active`, at `approvalGroupId` (ang grupong ang mga miyembro ang nag-a-approve ng mga booking ng kuwarto; ang walang laman ay nangangahulugang hindi kailangan ng pag-apruba ang mga booking).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang kuwarto ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng kuwarto, nakaayos ayon sa pangalan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga kuwarto (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang kuwarto. Nananatili sa lugar ang mga booking at blockout na tumutukoy dito |

## Resources {#resources}

Batayang path: `/content/resources`

Mga bagay na maaaring i-book ng event ayon sa dami. Mga field: `name`, `description`, `quantity` (ilan ang mayroon ang simbahan; nag-uulat ang conflict check ng salungatan kapag ang nagkakapatong na booking ay mangangailangan ng higit pa), `categoryName`, `active`, at `approvalGroupId` (kaparehong kahulugan ng sa mga kuwarto).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang resource ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng resource, nakaayos ayon sa pangalan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga resource (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang resource. Nananatili sa lugar ang mga booking at blockout na tumutukoy dito |

## Calendar Blockouts {#calendar-blockouts}

Batayang path: `/content/calendarBlockouts`

Minamarkahan ng blockout ang isang saklaw ng oras (`startTime` hanggang `endTime`, na may opsyonal na `reason`) bilang hindi available para sa isang kuwarto (`roomId`), isang resource (`resourceId`), o bawat kuwarto at resource kapag walang nakatakda sa dalawa. Hindi pinipigilan ng blockout ang pag-save ng booking; iniuulat lamang ang mga ito ng conflict check.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang blockout ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng blockout, nakaayos ayon sa oras ng simula |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga blockout (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang blockout |

## Event Templates {#event-templates}

Batayang path: `/content/eventTemplates`

Mga nakasaved na preset para sa paggawa ng event. Mga field: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` at `resourcesJson` (kapwa naka-imbak bilang string gaya ng ipinadala).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang event template ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng event template, nakaayos ayon sa pangalan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga event template (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang event template |

## Curated Calendars

Batayang path: `/content/curatedCalendars`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang curated na kalendaryo ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng curated na kalendaryo |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga curated na kalendaryo (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang curated na kalendaryo |

## Curated Events

Batayang path: `/content/curatedEvents`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Kunin ang mga curated na event ng isang kalendaryo (kasama ang detalye ng event at mga exception date maliban kung may `?withoutEvents`) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Kunin ang mga pampublikong curated na event ng isang kalendaryo |
| GET | `/:id` | JWT | — | Kunin ang curated na event ayon sa ID |
| GET | `/` | JWT | — | Ilista ang lahat ng curated na event |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga curated na event. Sinusuportahan ang array na `eventIds` para magdagdag ng mga partikular na group event |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang curated na event |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Alisin ang isang partikular na event sa curated na kalendaryo |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Alisin ang lahat ng event ng isang grupo sa curated na kalendaryo |

## Registrations

Batayang path: `/content/registrations`

Registration sa event na may mga uri ng dumalo na may presyo, mga add-on na pinili, discount code, bayad, at waitlist. Inilalarawan ng [Event Registrations](../../architecture/registrations.md) ang data model at ang mga daloy nang buo. Mga patakarang nalalapat sa lahat ng seksyon ng registration:

- May `status` ang registration na `pending` (naghihintay ng bayad), `confirmed`, `waitlisted`, o `cancelled`. Tanging ang `pending` at `confirmed` na registration ang binibilang sa `capacity` ng event, sa `capacity` ng uri ng dumalo o pagpili, at sa `maxUses` ng discount code.
- Kinakalkula sa server ang mga presyo mula sa mga type id, selection id, at quantity sa request. Ang `totalAmount` ay ang presyo pagkatapos ng anumang diskwento, ang `amountPaid` ay ang mga bayad na binawasan ng mga refund, at ang balance due ay ang pagkakaiba nila.
- Tumatakbo ang registration form nang naka-sign out, kaya tinatanggap ng mga public route ang `churchId` sa query string o sa body.
- Ang registrant (ang taong kinabibilangan ng registration) ay makakabasa, makakapag-edit, makakabayad para sa, at makakakansela ng sarili niyang registration. Ang iba ay kailangan ng Registrations.View para makabasa at Registrations.Edit para makapagbago.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Ilista ang bawat registration para sa isang event (lahat ng status), pinakamatanda muna, bawat isa ay may `members`. Maaari ding tawagin ito ng mga lider ng grupo ng event |
| GET | `/event/:eventId/count?churchId=` | Public | — | Nagbabalik ng `{ count }`: ang bilang ng `pending` at `confirmed` na registration para sa event (mga registration, hindi mga dumalo). `400` kung walang `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Nagbabalik ng `{ personIds }`: ang tumatawag at ang mga miyembro ng sambahayan ng tumatawag na nasa registration na ng event at hindi kanselado, bilang registrant o dumalo. Walang laman kapag walang person record ang user |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Ilista ang mga registration na ginawa ng isang tao (bilang registrant), pinakabago muna, bawat isa ay may `event` at `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Kunin ang registration kasama ang `members`, `selectionChoices`, `payments`, at `event`. Nagbabalik ng walang lamang object kapag wala ito |
| POST | `/register` | Public | — | Magsumite ng registration bilang bisita, bilang naka-sign in na miyembro, o bilang staff na nagdadagdag ng ibang tao. Body: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, kasama ang mga field ng bayad kapag may singil na dapat bayaran. Nagbabalik ng registration kasama ang `members` nito (ang `personId` at `householdId` ay tinatanggal para sa mga tumatawag na walang person record). Nasa ilalim ng [Registering](#registering) ang mga patakaran at status code |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | I-edit ang registration. Body: `{ notes?, formSubmissionId?, members?, selections? }`. Ang `members` at `selections`, kapag ipinadala, ay pumapalit sa naka-store na mga ito na may kaparehong pagsusuri gaya ng `POST /register` (`400` para sa hindi wastong type, selection, o quantity; `409` `type-full` o `selection-full`, na nag-iiwan ng registration na walang pagbabago; `409` `already-registered`), at ang registrant ay maaari lamang mag-ugnay ng mga dumalo mula sa sarili niyang sambahayan. Muling kinukuwenta ang `totalAmount`, pinananatili ang discount code ng registration habang natutugunan pa ang `minMembers` nito. Walang sinisingil o nire-refund, kaya lalabas bilang balance ang nagbagong total. `404` kung wala ang registration |
| POST | `/:id/promote` | JWT | Registrations.Edit | Ilabas ang waitlisted na registration sa waitlist kapag may puwesto ang event. Nagiging `pending` kapag may utang na balanse, at `confirmed` kung wala, at ini-email ang registrant. `409` kapag walang puwesto o hindi waitlisted ang registration; `404` kung wala ito |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Kanselahin ang registration: itinatakda ang `status` sa `cancelled` at `cancelledDate`, naglalabas ng `registration.cancelled` webhook, ini-email ang registrant, at pagkatapos ay ini-promote ang pinakamatandang waitlisted na registration kapag may puwesto ang event. Nananatili ang mga bayad at walang refund. `403` kapag kinansela ng registrant at naka-off ang `allowSelfCancel` ng event; `400` kung kanselado na; `404` kung wala ito |
| POST | `/:id/restore` | JWT | Registrations.Edit | Ibalik ang kanseladong registration sa `pending` (may utang na balanse) o `confirmed`. `400` kung hindi ito kanselado. `409` na may `code` kapag hindi na ito kasya: `already-registered` (may isang nasa loob nito na nasa ibang registration; nakalista sa `personIds` ang mga ito), `event-full`, `type-full` (kasama ang `registrationTypeId`), o `coupon-max-uses`. `404` kung wala ito |
| DELETE | `/:id` | JWT | Registrations.Edit | Permanenteng burahin ang registration kasama ang mga dumalo at mga piniling pagpili nito, pagkatapos ay i-promote ang pinakamatandang waitlisted na registration kapag may puwesto ang event. `409` na may `code: "registration-has-payments"` kapag may anumang bayad o refund na nakatala rito; kanselahin na lamang ito |

### Registering {#registering}

Ipinapatupad ng `POST /register` ang mga patakaring ito. Maliban kung nabanggit, ang anumang kabiguan ay walang sine-save.

- **Event.** `404` kung wala ang event. `400` kung hindi naka-enable ang registration, hindi pa nagbubukas (`registrationOpenDate`), o nagsara na (`registrationCloseDate`).
- **Mga bisita.** Ang tumatawag na hindi naka-sign in, o naka-sign in sa ibang simbahan, ay itinuturing na bisita sa mga patakarang nasa ibaba.
- **Rate limit.** Nakakakuha ng `429` ang mga bisita pagkatapos ng 30 registration sa isang oras mula sa isang IP address, o 5 sa isang oras para sa iisang guest email. Limitado rin ang mga nabigong singil: `429` pagkatapos ng 15 kada oras, binibilang bawat login para sa naka-sign in na miyembro at bawat IP address para sa bisita.
- **Registrant.** Kapag may `guestInfo`, ang registrant ay ang tao sa simbahang may hawak ng email na iyon, o isang bagong tao na ginawa na may membership status na `Guest`. Kung wala ito, ire-register ng naka-sign in na miyembro ang sarili niya sa pamamagitan ng pagpapadala ng sarili niyang `personId`. Ang tumatawag na may Registrations.Edit sa simbahang iyon na nagpadala ng `personId` ng ibang tao ay nagdadagdag sa taong iyon bilang staff (`404` kung wala ang tao), at hindi kailanman sinisingil ang registration na iyon. `409` kung may registration na na ang registrant para sa event na hindi kanselado.
- **Mga dumalo at pagpili.** `400` para sa uri ng dumalo o pagpili na hindi aktibo sa event na ito, para sa quantity na hindi buong numero na 1 pataas, at, kapag may uri ng dumalo na may presyo ang event, para sa request na walang dumalo o may dumalong walang uri. Pinapanatili ang `personId` ng dumalo lamang para sa mga taong nasa sambahayan ng registrant; hindi limitado ang mga idinagdag ng staff, at ang guest submission mula sa tumatawag na walang person record ay hindi makakapag-ugnay ng sinuman. Maliban kung ipinadala ang `guestInfo`, nagbabalik ang tawag ng `409` na may `status: "already-registered"` at `personIds` kapag nasa ibang registration na hindi kanselado na ang registrant o isang naka-link na dumalo.
- **Presyo.** Ang kabuuan ay ang `price` ng uri ng bawat dumalo kasama ang `price` ng bawat pagpili na pinarami ng quantity nito. Muling sinusuri rito ang `couponCode` at ina-apply ang diskwento nito; ang hindi wastong code ay nagbabalik ng `400` na may `reason` (nakalista sa ilalim ng [Registration Coupons](#registration-coupons)).
- **Kapasidad.** Kapag puno ang event, ise-save ang registration bilang `waitlisted` kung may `waitlistEnabled` ang event (walang kinukuhang bayad at ang tugon ay may `status: "waitlisted"`); kung hindi, nagbabalik ang tawag ng `409` na may `status: "full"`. Ang punong uri ng dumalo ay nagbabalik ng `409` na may `status: "type-full"` at `registrationTypeId`, at ang punong pagpili ay nagbabalik ng `409` na may `status: "selection-full"` at `selectionId`.
- **Bayad.** Ang kabuuang zero ay agad na `confirmed`. Ang anumang ibang registration ay nagsisimula bilang `pending` at sinisingil sa parehong tawag, maliban kapag idinagdag ito ng staff, walang payment gateway ang simbahan, o nagpadala ng `payLater: true` at pinapayagan ito ng event na `allowPayLater` (`400` kapag hindi ito pinapayagan ng event). Ang sisingilin ay ang halagang dapat bayaran ngayon: ang `depositAmount` ng mga uri ng dumalo na mayroon nito, ang buong presyo ng iba, at hindi kailanman lalampas sa diskwentadong kabuuan. Ang mga field ng bayad ay `provider` o `gatewayId` (isa ang kailangan), `type` (default na `card`), `token` o `id`, `customerId`, `paymentMethodId`, at `currency`. Ang matagumpay na singil ay itinatala bilang bayad at kinukumpirma ang registration, at ang anumang natitira ay nananatiling balanse. Ang nabigong singil ay nagbabalik ng `400`. Kapag naka-enforce ang captcha, dapat ding magpadala ng `captchaPass` mula sa `POST /giving/donate/captcha-verify` ang bisita, o nagbabalik ang tawag ng `403`.
- **Pagkatapos.** Ang na-save na registration ay naglalabas ng `registration.created` webhook at nagpapadala ng kumpirmasyon sa email sa registrant. Ang waitlisted na pag-sign up ay nakakakuha ng email pero walang webhook. Kapag humiling ang gateway ng karagdagang customer authentication, ang tawag ay nagbabalik ng registration na `pending pa rin` na may `payment` object; walang bayad na naitala at walang webhook o email na ipinadala.

## Registration Payments

Batayang path: `/content/registrations`

Bawat paggalaw ng pera sa registration ay isang row sa payment ledger nito na may `kind`: `charge` (online na bayad sa pamamagitan ng payment gateway ng simbahan), `payment` (itinala ng staff), o `refund`. Pinapataas ng mga charge at payment ang `amountPaid`. Binababa ng mga refund ang `amountPaid` at hindi kailanman binabago ang `status` ng registration.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Ilista ang mga row ng ledger ng isang registration, pinakamatanda muna: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` kung wala ang registration |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Singilin ang buong balanseng dapat bayaran sa pamamagitan ng payment gateway ng simbahan. Body: ang mga field ng bayad ng `POST /register` (`provider` o `gatewayId`, `type`, `token` o `id`, `customerId`, `paymentMethodId`, `currency`). Nagtatala ng `charge` na row at kinukumpirma ang `pending` na registration kapag nabayaran na nang buo; nagbabalik ng registration. `429` pagkatapos ng 15 nabigong singil kada oras (kasama ang `POST /register`), maliban sa mga tumatawag na may Registrations.Edit. Kapag humiling ang gateway ng karagdagang customer authentication, ibinabalik ang registration kasama ang `payment` object at walang naitala. `409` habang `waitlisted`; `400` kapag walang balanseng dapat bayaran o nabigo ang singil; `404` kung wala ang registration |
| POST | `/:id/payments` | JWT | Registrations.Edit | Itala ang offline na bayad. Body: `{ amount, method, checkNumber? }`, kung saan ang `method` ay isa sa `cash`, `check`, o `other` (tanging para sa tseke ang `checkNumber`). `400` maliban kung mas mataas sa zero ang `amount`, hanggang dalawang decimal, at hindi lalampas sa balanseng dapat bayaran. Kinukumpirma ang `pending` na registration kapag nabayaran na nang buo. `409` para sa kanselado o waitlisted na registration, para sa parehong bayad na muling inilagay sa loob ng 60 segundo, o kapag nagbago ang registration habang sine-save. Nagbabalik ng `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Itala ang offline na refund; walang tinatawag na gateway. Kaparehong body ng `/:id/payments`. `400` kapag hindi wasto ang `amount` o mas malaki sa `amountPaid`; `409` para sa parehong refund na muling inilagay sa loob ng 60 segundo o kapag nagbago ang registration habang sine-save. Nagbabalik ng `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | I-refund ang online na singil, buo o bahagi, sa pamamagitan ng payment gateway. Body: `{ amount }`. `400` kapag hindi online na singil ang bayad, mas malaki ang `amount` kaysa sa natitira sa singil na iyon pagkatapos ng naunang refund o mas malaki sa `amountPaid` ng registration, hindi sinusuportahan ng gateway ang refund, o tinanggihan ng gateway. `409` kapag may isa pang refund sa registration na isinasagawa. `404` kung wala ang bayad. Nagbabalik ng `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | I-email ang bawat `pending` o `confirmed` na registrant sa event na may utang pa ring balanse at may email address: ang kabuuan nila, nabayaran, at balanse, kasama ang link para magbayad. Nagbabalik ng `{ sent }`. `404` kung wala ang event |

## Registration Types

Batayang path: `/content/registrations/types`

Mga uri ng dumalo (halimbawa Adult at Child) na nagtatakda ng presyo bawat dumalo. Mga field: `eventId`, `name`, `description`, `price`, `depositAmount` (opsyonal; sinisingil bawat dumalo sa registration sa halip na buong presyo), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort`, at `active`. Iniimbak ang mga limitasyon sa edad para ilapat ng mga client; hindi ito ipinapatupad ng API.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Ilista ang mga aktibong uri ng dumalo ng isang event, nakaayos ayon sa `sort`, bawat isa ay may `used` (mga dumalo ng uring iyon sa mga `pending` o `confirmed` na registration) at `remainingCapacity` (`null` kapag walang `capacity` ang uri). `400` kung walang `churchId` |
| POST | `/` | JWT | Registrations.Edit | Gumawa o mag-update ng mga uri ng dumalo (batch). `400` kapag ang `depositAmount` ay zero o mas mababa, o mas malaki sa `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Burahin ang uri ng dumalo |

## Registration Selections

Batayang path: `/content/registrations/selections`

Mga pagpiling may presyong add-on na pinipili ayon sa quantity. Mga field: `eventId`, `name`, `description`, `price`, `capacity` (kabuuang quantity na available sa lahat ng registration), `maxQuantity`, `sort`, at `active`. Iniimbak ang `maxQuantity` para ilapat ng mga client; hindi ito ipinapatupad ng API.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Ilista ang mga aktibong pagpili ng isang event, nakaayos ayon sa `sort`, bawat isa ay may `used` (kabuuang quantity na pinili sa mga `pending` o `confirmed` na registration) at `remainingCapacity` (`null` kapag walang `capacity` ang pagpili). `400` kung walang `churchId` |
| POST | `/` | JWT | Registrations.Edit | Gumawa o mag-update ng mga pagpili (batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Burahin ang pagpili |

## Registration Coupons {#registration-coupons}

Batayang path: `/content/registrations/coupons`

Mga discount code para sa isang event. Mga field: `eventId`, `code` (itinutugma nang hindi isinasaalang-alang ang case), `discountType` (`percent` o `amount`), `value`, `startDate`, `endDate`, `minMembers` (pinakamaliit na bilang ng dumalo), `maxUses`, at `active`. Ibinabawas ng percent na diskwento ang `value` na porsyento sa kabuuan at ibinabawas ng amount na diskwento ang `value`; hindi kailanman bumababa sa zero ang kabuuan. Tinatanggihan ang isang code na may isa sa mga dahilang ito: `not-found`, `inactive`, `not-started`, `expired`, `min-members`, o `max-uses`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Ilista ang mga discount code ng isang event, bawat isa ay may `uses` (ang mga `pending` at `confirmed` na registration na gumamit nito) |
| POST | `/validate` | Public | — | Suriin ang discount code bago mag-checkout. Body: `{ churchId, eventId, code, memberCount? }` (ang `memberCount` ay default sa 1). Nagbabalik ng `{ valid: true, discountType, value }` o `{ valid: false, reason }`. `400` kung walang `churchId`; `429` pagkatapos ng 30 pagsuri sa isang oras mula sa isang IP address |
| POST | `/` | JWT | Registrations.Edit | Gumawa o mag-update ng mga discount code (batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Burahin ang discount code |

## Files

Batayang path: `/content/files`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Kunin ang mga file ayon sa content type at content ID. Ang content type na `person` (mga file sa record ng isang tao, na may person id bilang `contentId`) ay nangangailangan ng People.View (`401`) |
| GET | `/` | JWT | — | Ilista ang lahat ng file para sa website ng simbahan |
| GET | `/:id` | JWT | — (People.View for person files) | Kunin ang file ayon sa ID. Ang person file (content type na `person`) ay nangangailangan ng People.View (`401`) |
| GET | `/download/:id` | Public | — | I-download ang file ayon sa ID. Karaniwang `302` redirect ang response papunta sa lugar kung saan naka-imbak ang mga byte; para sa file sa nakakonektang Google Drive, Dropbox, o OneDrive account, ito ay panandaliang provider link na ginagamit muli nang hanggang 30 minuto. Bukas sa sinuman ang mga file na may content type na `website` o `arrangement`. Ang ibang file ay nangangailangan ng JWT para sa simbahan ng file (`401`). Ang person file (content type na `person`) ay nangangailangan ng signed na `exp` at `sig` query value na inisyu ng `/download/:id/link` (`401` kung kulang, mali, o expired). `404` kung wala ang file |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Kunin ang URL para sa pag-download ng file: `{ url }`. Para sa karamihan ng file, ito ang `contentPath` ng file. Para sa person file, ito ay signed na `/download/:id` link na valid nang 5 minuto, at kailangan ng tumatawag ang People.View (`401`). `404` kung wala ang file |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Hanapin kung saan naka-store ang FreeShow sync archive ng isang team. Ang `teamId` ay ang group id at ang `fileName` ay dapat `current.zip` o `previous.zip` (`400` kung hindi). Nagbabalik ng `{ external: false }` kapag nasa content host ng platform ang archive sa karaniwan nitong path, o `{ external: true, url, md5, modified, size }` kapag hawak ito ng nakakonektang Google Drive ng simbahan (`external` lamang ang ibinabalik hanggang sa unang upload) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Mag-upload ng mga file (base64). *Pinapayagan din kung miyembro ang user ng grupong tumutugma sa `contentId` (content type na `group` lamang). Ang base64 content ay maaaring hindi lumampas sa 25 MB kapag na-decode (`400` `file_too_large`). Ang batch na may person file (content type na `person`) ay nangangailangan ng People.Edit sa halip: bawat file dito ay dapat person file na may person id bilang `contentId` at isang `fileName` (`400` `invalid_file`), bawat isa ay palaging ise-save bilang bagong file, at ang mga file ng isang tao ay maaaring kabuuang 100 MB lamang (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Kumuha ng pre-signed na S3 upload URL. *Pinapayagan din para sa mga miyembro ng grupo. Pinakamataas na 100MB bawat content item. Para sa person file (content type na `person`), ang tumatawag ay nangangailangan ng People.Edit sa halip, dapat ang `contentId` ang person id at kailangan ang `fileName` (`400` `invalid_file`), at ang mga file ng isang tao ay maaaring kabuuang 100 MB lamang (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Burahin ang file at alisin sa storage. *Pinapayagan din para sa mga miyembro ng grupo. Ang pagbura ng person file (content type na `person`) ay nangangailangan ng People.Edit sa halip. `404` kung wala ang file |

## Storage Providers

Batayang path: `/content/storage`

Maaaring ikonekta ng simbahan ang sarili nitong storage para sa mga file na ina-upload sa pamamagitan ng `/content/files`: `googledrive`, `dropbox`, `onedrive`, o isang S3-compatible na bucket (`s3`). Isa lamang ang provider na naka-enable sa isang pagkakataon, at kapag wala ni isa, napupunta ang mga file sa default na storage ng platform. Tingnan ang [Bring-Your-Own Storage](../../architecture/byos-storage.md) para sa mga daloy ng upload at download.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Ilista ang mga record ng storage provider ng simbahan bilang `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. Hindi kailanman ibinabalik ang mga secret: nagbabasa ng `********` ang `apiKey` at `apiSecret` kapag may nakatakda, at sinasabi ng `connected` kung may nakaimbak na OAuth token |
| GET | `/status` | JWT | — | Kunin ang storage na kasalukuyang ginagamit ng mga upload ng simbahan: `{ provider }` (ang `churchapps` ang default ng platform), kasama ang `usedBytes` at `quotaBytes` kapag nag-uulat ng quota ang provider, o `error: "unavailable"` kapag nabigo ang paghahanap ng quota |
| POST | `/providers` | JWT | Content.Edit | Gumawa o mag-update ng mga record ng provider (batch). Mga field: `provider`, `enabled`, `apiKey`, `apiSecret`, at `settings` (isang JSON string; para sa `s3`, naglalaman ito ng `endpoint`, `region`, `bucket`, at `publicBase`). Ang item na walang `id` ay nag-a-update ng umiiral na record ng simbahan para sa parehong `provider`. Ang pagpapagana ng record ay nagdi-disable sa iba pang record ng simbahan. Ang pagpapadala ng `********` ay nagpapanatili ng nakaimbak na key o secret, at hindi maitatakda ang OAuth token sa pamamagitan ng route na ito. `400` kapag hindi wasto ang JSON ng `settings`, o kapag ang `endpoint` nito ay hindi `https` URL o tumuturo sa naka-block o pribadong host |
| POST | `/exchange` | JWT | Content.Edit | Tapusin ang OAuth connection. Body: `{ provider, code, codeVerifier, redirectUri }`, kung saan ang `provider` ay isa sa `googledrive`, `dropbox`, o `onedrive`. Pinapalitan ang authorization code ng mga token, iniimbak ang mga ito nang naka-encrypt sa record ng simbahan para sa provider na iyon, pinapagana ito, at dinidisable ang iba. Nagbabalik ng natakpang record. `400` para sa hindi kilalang provider o nabigong palitan |
| DELETE | `/providers/:id` | JWT | Content.Edit | Idiskonekta ang isang provider. Kapag may mga file pang naka-store dito, pinananatili ang record pero dinidisable, para patuloy na gumana ang mga download at pagbura, at ang response ay `{ disabled: true, fileCount }`. Kung hindi, binubura ang record |

## Gallery

Batayang path: `/content/gallery`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/stock/:folder` | Public | — | Ilista ang mga stock photo sa isang folder |
| GET | `/:folder` | JWT | Content.Edit or group leader | Ilista ang mga larawan sa galeriya sa isang folder. Maaaring tawagin ito ng mga lider ng anumang grupo nang walang Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Kumuha ng pre-signed na S3 upload URL para sa isang larawan sa galeriya. Body: `{ folder, fileName, contentType?, size? }`. Maaaring tawagin ito ng mga lider ng anumang grupo nang walang Content.Edit, pero para lamang sa mga file na `.jpg`, `.jpeg`, `.png`, `.webp`, o `.gif` na ang `contentType`, kapag ipinadala, ay `image/jpeg`, `image/png`, `image/webp`, o `image/gif` (`400` kung hindi); ang larawan nila ay naka-store sa ilalim ng randomized na file name. Nagbabalik ng walang lamang object kapag hindi nag-iimbak ng file sa S3 ang API |
| POST | `/upload` | JWT | Content.Edit or group leader | Mag-upload ng larawan sa galeriya sa request body, para sa mga self-hosted na install na nag-iimbak ng file sa disk; kapag nag-iimbak ng file sa S3 ang API, nagbabalik ito ng `400` at dapat gamitin ang `/requestUpload`. Body: `{ folder, fileName, contentType, fileContents }`, kung saan ang `fileContents` ay base64 (hanggang 25 MB lamang, kung hindi ay `400`). Nagbabalik ng `{ key }`. Maaaring mag-upload ang mga lider ng anumang grupo nang walang Content.Edit, pero `.jpg`, `.jpeg`, `.png`, `.webp`, o `.gif` na larawan lamang (`400` kung hindi), na sine-save sa ilalim ng randomized na file name |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Burahin ang larawan sa galeriya |

## Bibles

Batayang path: `/content/bibles`

Lahat ng Bible endpoint ay pampubliko (walang kinakailangang authentication). Kinukuha ang data mula sa mga panlabas na pinagmulan at ina-cache nang lokal. Ang mga request sa api.bible ay nagta-timeout pagkalipas ng 15 segundo; ang timeout ay nagbabalik ng **504**.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Ilista ang lahat ng salin ng Bible (kumukuha mula sa pinagmulan kung walang laman ang cache) |
| GET | `/stats?startDate=&endDate=` | Public | — | Kunin ang estadistika ng paghahanap sa Bible para sa isang saklaw ng petsa |
| GET | `/availableTranslations/:source` | Public | — | Ilista ang mga available na salin mula sa isang pinagmulan (hal. api.bible) |
| GET | `/updateTranslations` | Public | — | I-sync ang lahat ng salin mula sa lahat ng pinagmulan |
| GET | `/updateTranslations/:source` | Public | — | I-sync ang mga salin mula sa isang partikular na pinagmulan |
| GET | `/updateCopyrights` | Public | — | I-update ang impormasyon ng copyright para sa mga salin na wala nito |
| GET | `/:translationKey/updateCopyright` | Public | — | I-update ang copyright ng isang partikular na salin |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Maghanap ng mga talata sa isang salin |
| GET | `/:translationKey/books` | Public | — | Kunin ang mga aklat ng isang salin (nagca-cache nang lokal) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Kunin ang mga kabanata ng isang aklat (nagca-cache nang lokal) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Kunin ang mga talata ng isang kabanata (nagca-cache nang lokal) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Kunin ang teksto ng mga talata sa isang saklaw. Nagtatala ng mga paghahanap. Nilalampasan ng ilang salin ang cache dahil sa lisensya |

### Halimbawa: Kunin ang Teksto ng Talata

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Songs

Batayang path: `/content/songs`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/search?q=` | JWT | — | Maghanap ng mga kanta ayon sa query |
| GET | `/categories` | JWT | — | Ang mga pangalan ng kategorya ng kanta ng simbahan, pinakaginagamit muna |
| GET | `/:id` | JWT | — | Kunin ang kanta ayon sa ID |
| GET | `/` | JWT | Content.Edit | Ilista ang lahat ng kanta |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga kanta (batch). Ang `categoryName` ay tinatrim at pinuputol sa 50 characters; ang walang laman na value ay nagbubura nito |
| POST | `/import` | JWT | — | Mag-import ng mga kanta mula sa FreeShow (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang kanta |

## Song Details

Batayang path: `/content/songDetails`

Global ang mga song detail (hindi nakatali sa simbahan). Kinakatawan nito ang mga kanonikal na metadata ng kanta na ibinabahagi ng mga simbahan.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang song detail ayon sa ID (global) |
| GET | `/` | JWT | — | Ilista ang mga song detail para sa simbahan. Gamit ang `?limit=&offset=&search=&category=` (alinman sa mga ito) ibinabalik nito ang `{ songDetails, count }`, isang pahina ng mga hilera na may `songId` at `categoryName` ng bawat kanta; sinasala ng `category` ang mga kanta sa kategoryang iyon lamang |
| POST | `/create` | JWT | — | Gumawa ng song detail mula sa PraiseCharts ID (nagbabalik ng umiiral na kung nagawa na). Awtomatikong kinukuha ang metadata mula sa PraiseCharts at MusicBrainz |
| POST | `/` | JWT | — | Gumawa o mag-update ng mga song detail (batch) |

## Song Detail Links

Batayang path: `/content/songDetailLinks`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang link ng song detail ayon sa ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Kunin ang lahat ng link ng isang song detail |
| GET | `/church/:service` | JWT | Content.Edit | Ilista ang mga link ng isang serbisyo (ang `service` value ng link, gaya ng `CCLI` o `Spotify`) para sa bawat kanta sa library ng simbahan |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga link ng song detail (batch). Awtomatikong kinukuha ang datos ng MusicBrainz kapag may naka-link. `400` kapag ang `serviceKey` ng `MusicBrainz` link ay hindi recording id (UUID). Ibinabahagi ang mga song detail sa pagitan ng mga simbahan, kaya para sa mga tumatawag na walang Server.Admin: maaaring baguhin ang umiiral na link lamang habang walang ibang simbahan na gumagamit ng song detail nito (`403` kung hindi, at gayundin kapag hindi kilala ang `id` o hindi tumutugma ang `songDetailId` sa naka-store na link); ang `url` ay muling binubuo sa server mula sa `service` at `serviceKey` para sa mga serbisyong kilala ng API (gaya ng `CCLI`, `Spotify`, at `YouTube`); at ang link para sa ibang serbisyo, o may `serviceKey` na walang laman o may puting espasyo, ay tinatanggap lamang sa song detail na walang ibang simbahang gumagamit (`400` kung hindi) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang link ng song detail. Kung walang Server.Admin, `403` kapag wala ang link o ginagamit ng ibang simbahan ang song detail nito |

## Arrangements

Batayang path: `/content/arrangements`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang arrangement ayon sa ID |
| GET | `/song/:songId` | JWT | Content.Edit | Kunin ang mga arrangement ng isang kanta |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Kunin ang mga arrangement ng isang song detail |
| GET | `/` | JWT | Content.Edit | Ilista ang lahat ng arrangement. Idagdag ang `?summary=1` para hindi isama ang lyrics (ginagamit ng mga export ng pahina ng Songs, dahil maaaring lumampas sa 6 MB na limitasyon ng response ang buong listahan ng malaking library) |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga arrangement (batch) |
| POST | `/freeShow/missing` | JWT | — | Hanapin ang mga FreeShow ID na wala sa simbahan. Body: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang arrangement (binubura rin ang mga key; binubura ang kanta kapag wala nang natitirang arrangement) |

## Arrangement Keys

Batayang path: `/content/arrangementKeys`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Kunin ang arrangement key kasama ang buong datos ng kanta para sa presenter view |
| GET | `/:id` | JWT | — | Kunin ang arrangement key ayon sa ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Kunin ang mga key ng isang arrangement |
| GET | `/` | JWT | Content.Edit | Ilista ang lahat ng arrangement key |
| POST | `/` | JWT | Content.Edit | Gumawa o mag-update ng mga arrangement key (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Burahin ang arrangement key |

## Settings

Batayang path: `/content/settings`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Kunin ang mga setting ng kasalukuyang user |
| GET | `/` | JWT | Settings.Edit | Kunin ang lahat ng setting ng simbahan |
| GET | `/public/:churchId` | Public | — | Kunin ang mga pampublikong setting ng simbahan (ibinabalik bilang key-value pairs) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Ilista ang mga setting ng awtomatikong pag-import ng sermon ng simbahan. Bawat setting na `autoImportSermons` ay ibinabalik bilang `{ id, churchId, keyName, playlistId }` kasama ang channel nito bilang `youtubeChannelId` o `vimeoChannelId`. Kapag may `playlistId` at `channelId`, tanging ang import para sa playlist at channel na iyon ang ibinabalik (walang laman na array kapag wala); sinasabi ng `type` kung ang `channelId` ay `youtube` channel, kung hindi ay tinatratong Vimeo channel |
| POST | `/my` | JWT | — | I-save ang mga setting sa antas ng user (sinusuportahan ang base64 na pag-upload ng larawan) |
| POST | `/` | JWT | Settings.Edit | I-save ang mga setting sa antas ng simbahan (sinusuportahan ang base64 na pag-upload ng larawan). Ang batch na may kasamang `blogFooterHtml` na setting ay nangangailangan din ng Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Burahin ang setting ng user |

## Preview

Batayang path: `/content/preview`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/data/:key` | Public | — | I-load ang datos ng streaming preview para sa simbahan ayon sa subdomain key (mga tab, link, service, sermon) |

## Gallery (Stock Photos)

Batayang path: `/content/stock`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/search` | Public | — | Maghanap ng Pexels stock photo. Body: `{ term: "church" }` |

## PraiseCharts

Batayang path: `/content/praiseCharts`

Integrasyon sa PraiseCharts para sa paghahanap ng kanta sa pagsamba at pag-download ng sheet music.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/raw/:id` | JWT | — | Kunin ang raw na datos ng PraiseCharts para sa kanta. Nagbabalik ng `{}` kapag walang tugma ang PraiseCharts |
| GET | `/hasAccount` | JWT | — | Suriin kung may naka-link na PraiseCharts account ang user |
| GET | `/search?q=` | JWT | — | Maghanap sa katalogo ng PraiseCharts |
| GET | `/products/:id?keys=` | JWT | — | Kunin ang mga produkto para sa kanta (mula sa library kung naka-authenticate, kung hindi ay mula sa katalogo). Nagbabalik ng `[]` kapag walang tugma |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Kunin ang raw na datos ng arrangement mula sa library |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Mag-download ng file mula sa PraiseCharts (PDF o ZIP). Nagbabalik ng `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Kunin ang OAuth authorization URL para sa PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Palitan ang OAuth verifier ng access token at i-save sa mga setting ng user |
| GET | `/library` | JWT | — | I-browse ang PraiseCharts library ng user |

## Support

Batayang path: `/content/support`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/createAudio` | Public | — | I-convert ang SSML sa MP3 audio gamit ang AWS Polly. Body: `{ ssml: "<speak>...</speak>" }` |

## Related Pages

- [Website Builder Architecture](../../architecture/website-builder.md) -- Paano nagkakaugnay ang mga pahina, seksyon, elemento, post, at redirect sa iba't ibang app
- [Event Registrations](../../architecture/registrations.md) -- Data model, pagpepresyo, kapasidad, bayad, refund, at waitlist flow sa likod ng mga registration endpoint
- [Bring-Your-Own Storage](../../architecture/byos-storage.md) -- Ang mga storage provider sa likod ng `/content/storage` at ng mga daloy ng file upload at download
- [Membership Endpoints](./membership.md) -- Mga tao, simbahan, grupo, tungkulin, pahintulot
- [Attendance Endpoints](./attendance.md) -- Pagsubaybay sa serbisyo at pagbisita
- [Authentication & Permissions](./authentication.md) -- Daloy ng login, JWT, modelo ng pahintulot
- [Module Structure](../module-structure.md) -- Mga pattern ng organisasyon ng code
