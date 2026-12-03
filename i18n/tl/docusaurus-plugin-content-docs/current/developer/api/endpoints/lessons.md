---
title: "Mga Endpoint ng Lessons API"
description: "Sanggunian ng endpoint para sa Lessons API sa likod ng Lessons.church: mga program, pag-aaral, aralin, venue feed, playlist, file, classroom, at iskedyul."
---

# Mga Endpoint ng Lessons API

<div class="article-intro">

Ang Lessons API (LessonsApi) ang backend ng [Lessons.church](https://lessons.church). Hawak nito ang library ng kurikulum (mga program, pag-aaral, aralin, at ang kanilang mga venue), ang mga file at video na nakakabit dito, at ang mga classroom at iskedyul ng bawat simbahan. Hiwalay itong serbisyo mula sa pangunahing ChurchApps API: may sarili itong base URL at sariling database, at walang module prefix ang mga ruta nito (`/programs`, hindi `/lessons/programs`).

</div>

## Base URL

| Kapaligiran | URL |
|-------------|-----|
| Lokal na development | `http://localhost:8090` |
| Production | `https://api.lessons.church` |

Direktang idinudugtong sa base URL ang mga path sa pahinang ito, halimbawa `https://api.lessons.church/programs/public`. Walang hosted demo o staging instance ang serbisyong ito.

Hindi ini-serve ng pangunahing API ang mga ruta na ito. Ang tulay lang ay ang [MCP server](../mcp.md) nito: ang `api_call` na ang path ay nagsisimula sa `/lessons/` ay ipinapasa sa serbisyong ito na tinanggal ang prefix na iyon (ang `/lessons/programs/public` ay umaabot sa `/programs/public`), gamit ang 15-minutong JWT na pinirmahan para sa user na tumatawag.

## Authentication at Permissions

Tinatanggap ng serbisyo ang parehong JWT na inilalabas ng pangunahing API. Sini-verify nito ang `Authorization: Bearer` token gamit ang shared JWT secret at binabasa mismo sa token ang user, simbahan, group ID, at mga permiso. Wala itong sariling login endpoint, kaya mag-sign in sa pamamagitan ng pangunahing API (tingnan ang [Authentication & Permissions](./authentication.md)) at ipadala rito ang token na iyon. Hindi direktang tinatanggap ang mga API key (`cak_...`); gamitin ang MCP bridge sa itaas para sa mga iyon.

Ang ibig sabihin ng column na **Auth**:

- **Public**: tumatakbo ang handler nang anonymous. Walang kailangang token.
- **JWT**: ipadala ang JWT bilang bearer token. Binabasa ng handler ang tumatawag mula sa token at sinasaklaw ang gawain nito sa simbahan ng token.

Dalawang permiso ang chine-check. Pareho silang tuwirang paghahambing ng string sa listahan ng permiso ng token; walang shortcut para sa domain admin, kaya dapat taglay ng token mismo ang permiso.

| Permission | Nakaimbak bilang (API / content type / action) | Ginagamit para sa |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Pag-author ng kurikulum: mga program, pag-aaral, aralin, venue, seksyon, tungkulin, aksyon, bundle, resource, file, video, add-on, year plan, provider |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | Ang sariling mga classroom, iskedyul, customization, at external provider ng isang simbahan. Ipinapakita sa role editor bilang **Edit Schedules** sa pangkat na **Lessons** |

Ang nabigong pagsusuri ng permiso ay nagbabalik ng `401` na may walang lamang object. Hindi gumagamit ng `403` ang serbisyong ito.

## Request Conventions

- **Content-Type:** ang request at response body ay `application/json`
- **Church scoping:** kinukuha ng mga authenticated na ruta ang simbahan mula sa token. Ang mga `public` na ruta na nangangailangan ng simbahan ay kinukuha ito sa path (`/classrooms/public/church/:churchId`)
- **Batch na pag-save:** bawat `POST` na nagse-save ng resource ay tumatanggap ng **array**. Ang mga item na walang `id` ay ginagawa at binibigyan ng 11-character na generated ID; ang mga item na may `id` ay ina-update. Tanging mga row na pag-aari ng simbahan ng tumatawag ang ina-update
- **Mga larawan:** ang field na `image` sa mga program, pag-aaral, aralin, at add-on ay tumatanggap ng `data:image/...` URL sa pag-save. Iniimbak ng server ang larawan (bilang `.png` na file) at pinapalitan ang field ng URL nito
- **Mga error:** ang mga hindi nahawakang error at hindi kilalang ruta ay nagbabalik ng `{ error: { message, status, timestamp, path } }`. Ang handler na bumabasa ng kinakailangang query parameter (gaya ng `ids`) nang hindi ito nakikita ay pumapalya nang ganito na may `500`

## Content Hierarchy

Nakapugad ang kurikulum. Ang **provider** (ang organisasyong naglalathala, pag-aari ng isang simbahan) ay may **program**; ang program ay may **pag-aaral**; ang pag-aaral ay may **aralin**. Ang aralin ay may **venue**, mga pinangalanang bersyon ng aralin na bawat isa ay may sariling nilalaman. Ang venue ay hinahati sa **seksyon**, ang seksyon ay hinahati sa pinangalanang **tungkulin**, at ang tungkulin ay hinahati sa nakaayos na **aksyon**. Ang aksyon ay may `actionType` (may espesyal na pagtrato ang code sa `Say`, `Do`, `Play`, `Download`, at `Add-on`) at maaaring tumukoy sa resource, asset, external video, o add-on. Kaya karamihan sa mga ruta ay naka-key sa ID ng magulang: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

Nakakabit sa parehong puno ang media. Ang **bundle** ay nakakabit sa isang content item gaya ng program, pag-aaral, o aralin (`contentType` at `contentId`) at naka-zip bilang iisang download. Naglalaman ang bundle ng **resource**; ang resource ay may **variant** (mga alternatibong rendition ng buong resource, gaya ng `WEBM` na kopyang ginawa para sa mga player) at **asset** (mga indibidwal na file na nakaayos sa loob nito), na bawat isa ay tumuturo sa isang **file** record. Ang **external video** ay mga video na naka-host sa labas na video provider (ang code ay may integrasyon sa Vimeo), at ang **add-on** ay isang shared catalog ng karagdagang item na maaaring i-reference ng isang aksyon.

Sa panig ng gumagamit, may **classroom** ang isang simbahan; bawat classroom ay may mga petsadong **iskedyul** na tumuturo sa isang venue, o sa isang aralin mula sa **external provider** (isang third-party na catalog URL na nirehistro ng simbahan). Pinapayagan ng **customization** ang isang simbahan na itago o baguhin ang ayos ng mga seksyon, tungkulin, at aksyon ng isang venue nang hindi ginagalaw ang nilalaman ng naglathala. Ang **year plan** ay isang nakaayos na listahan ng mga linggo ng naglathala, na bawat isa ay tumuturo sa isang aralin.

## Ano ang Ibig Sabihin ng "public"

Ang mga ruta na may `public` sa path ay tumatakbo nang anonymous at nilalaktawan ang filter ng simbahan. Kung sinasala rin nila ayon sa published flag ay nakadepende sa antas:

- **Program, pag-aaral, aralin, at year plan** ay may flag na `live`, at ang kanilang mga `public` na ruta ay nagbabalik lang ng mga row kung saan totoo ang `live` (may isang eksepsiyon na nakatala sa `GET /lessons/public/tree`). Ang mga ruta na nagsisimula sa buong listahan ng program (ang mismong listahan ng program, ang library at catalog tree, at ang search export) ay nangangailangan din na live ang provider ng program.
- **Venue, seksyon, tungkulin, aksyon, add-on, external video, provider, classroom, iskedyul, at customization** ay hindi sinasala ayon sa published flag. Ang kanilang mga `public` na ruta ay nagbabalik ng mga row ayon sa ID o ID ng magulang nila nang walang pagbabago. Ang feed at playlist na ruta ang eksepsiyon: sinusuri nila kung live ang parent na aralin (at, para sa feed, ang pag-aaral), gaya ng nakatala sa bawat row.

Nagsisimula ang mga seksyon sa ibaba sa mga ruta na binabasa ng mga app nang anonymous (mula program hanggang aksyon, saka add-on, year plan, provider, at search), nagpapatuloy sa mga resource ng pag-author (bundle, resource, file, video, download), saka sa mga resource na nakaharap sa simbahan (classroom, iskedyul, customization, external provider), at nagtatapos sa mga internal at maintenance na ruta.

## Programs

Base path: `/programs`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Ilista ang mga live na program na live din ang provider, nakaayos ayon sa `sort` |
| GET | `/public/:id` | Public | — | Kunin ang live na program ayon sa ID |
| GET | `/public/slug/:slug` | Public | — | Kunin ang live na program ayon sa slug. Nagbabalik ng `{}` kapag walang live na program na may ganoong slug |
| GET | `/public/tree` | Public | — | Ang buong live na library bilang tree para sa mga player: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Bawat node ay `{ id, name, description, image, children }`; ang mga venue node sa ibaba ay may `apiUrl` (`/venues/playlistNew/:venueId`) sa halip na children |
| GET | `/` | JWT | Lessons.Edit | Ilista ang mga program ng simbahan, live man o hindi |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga program ng simbahan ayon sa ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Ilista ang mga program ng simbahan para sa isang provider |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga program (batch). Bawat item: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Awtomatikong ikinakabit ang bagong program sa provider ng simbahan; binabalewala ang `providerId` sa body. 404 kung ang umiiral na `id` na ipinadala kasama ng bagong larawan ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang program. 404 kung hindi ito sa simbahan; 400 na may `{ errors }` habang may pag-aaral o file pa ito. Ibinabalik ang `{ id }` |

### Halimbawa: Ilista ang mga Public na Program

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Studies

Base path: `/studies`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Ilista ang lahat ng live na pag-aaral |
| GET | `/public/:id` | Public | — | Kunin ang live na pag-aaral ayon sa ID |
| GET | `/public/ids?ids=` | Public | — | Mga live na pag-aaral para sa mga ID na pinaghiwalay ng kuwit. Kailangan ang `ids` |
| GET | `/public/program/:programId` | Public | — | Mga live na pag-aaral sa isang program, nakaayos ayon sa `sort`. May `lessonCount` ang bawat row, na nagbibilang ng bawat aralin sa pag-aaral, live man o hindi |
| GET | `/public/programs?ids=` | Public | — | Mga live na pag-aaral para sa mga program ID na pinaghiwalay ng kuwit, nakaayos ayon sa `sort`. Nagbabalik ng `[]` kapag wala ang `ids` |
| GET | `/public/slug/:programId/:slug` | Public | — | Kunin ang live na pag-aaral ayon sa program ID at slug. Nagbabalik ng `{}` kapag walang tumutugma |
| GET | `/` | JWT | Lessons.Edit | Ilista ang mga pag-aaral ng simbahan, nakaayos ayon sa `sort` |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga pag-aaral ng simbahan ayon sa ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Ang mga pag-aaral ng simbahan sa isang program, live man o hindi, nakaayos ayon sa `sort` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga pag-aaral (batch). Bawat item: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 kung ang `programId`, o ang umiiral na `id` na ipinadala kasama ng bagong larawan, ay hindi sa simbahan. Iniimbak lang ang `programId` sa paggawa; hindi nililipat ng update ang pag-aaral |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang pag-aaral. 404 kung hindi ito sa simbahan; 400 na may `{ errors }` habang may aralin o file pa ito. Ibinabalik ang `{ id }` |

## Study Categories

Base path: `/studyCategories`

Pinagpapangkat ng mga category row ang mga pag-aaral ng isang program sa ilalim ng mga pinangalanang heading. Bawat row ay `{ id, programId, studyId, categoryName, sort }`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | Lahat ng category row ng isang program, nakaayos ayon sa `sort`. Walang inilalapat na filter na `live` |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | Ang natatanging pangalan ng mga category na ginamit sa isang program, bilang nakaayos na array ng string |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Ang mga row ng isang category sa isang program, nakaayos ayon sa `sort` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga category row (batch). Dapat pag-aari ng simbahan ang bawat `programId` at `studyId`, kung hindi ay 404. Pagkatapos i-save, nire-renumber mula 0 ang category na pinangalanan sa unang item ayon sa kasalukuyang ayos nito |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang category row. 404 kung wala ito o hindi sa simbahan ang program nito |

## Lessons

Base path: `/lessons`

Ang "expanded lesson data" sa ibaba ay nangangahulugang `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, kung saan dala ng bawat venue ang `sections` nito, ang bawat seksyon ang `roles` nito, at ang bawat tungkulin ang `actions` nito; ang bundle at add-on ay may dalang `file`, at ang resource ay may dalang `variants` at `assets` na may kani-kanilang file.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | Ang catalog bilang nested JSON: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Ang pangalan ng aralin ay `name: title`; may dala ring `bottomLine`, `verse`, `parentQuestion`, at `parentNote` ang mga aralin, at ang `apiUrl` ng bawat venue ay ang absolute URL ng `/venues/public/feed/:id` nito. Live na pag-aaral at aralin lang ang kasama. Kapag walang `providerId`, ang mga program ay ang mga live na may live na provider; kapag may `providerId`, ibinabalik ang bawat program ng provider na iyon at hindi sinusuri ang `live` flag ng program |
| GET | `/public/actionTree?providerId=` | Public | — | Ang parehong tree hanggang sa mga aksyon: mga program, pag-aaral, aralin, venue, seksyon, saka ang `actions` bilang `{ id, name, actionType, roleName }` (ang `name` ay ang unang 50 karakter ng nilalaman ng aksyon). Hindi kasama ang mga sangay na walang aksyon. Gumagana ang `providerId` gaya ng sa `/public/tree` |
| GET | `/public/:id` | Public | — | Expanded lesson data para sa live na aralin. 404 kung hindi live ang aralin o ang pag-aaral nito |
| GET | `/public/ids?ids=` | Public | — | Mga live na aralin para sa mga ID na pinaghiwalay ng kuwit. Kailangan ang `ids` |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Expanded lesson data, hinanap gamit ang tatlong slug. Nagbabalik ng `{}` kapag wala, o hindi live, ang program, pag-aaral, o aralin |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | Ang parehong paghahanap, pero ibinabalik bilang `{ venues }` na may bawat venue sa feed format (tingnan ang `/venues/public/feed/:id`). Nire-refresh muna ang mga expired na video link. Nagbabalik ng `{}` kapag walang live na tumutugma |
| GET | `/public/studies?ids=` | Public | — | Mga live na aralin para sa mga study ID na pinaghiwalay ng kuwit, nakaayos ayon sa `sort`. Nagbabalik ng `[]` kapag wala ang `ids` |
| GET | `/public/study/:studyId` | Public | — | Mga live na aralin sa isang pag-aaral, nakaayos ayon sa `sort` |
| GET | `/` | JWT | Lessons.Edit | Ilista ang mga aralin ng simbahan, nakaayos ayon sa `sort` |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga aralin ng simbahan ayon sa ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Ang mga aralin ng simbahan sa isang pag-aaral, live man o hindi, nakaayos ayon sa `sort` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga aralin (batch). Bawat item: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 kung ang `studyId`, o ang umiiral na `id` na ipinadala kasama ng bagong larawan, ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang aralin. 404 kung hindi ito sa simbahan; 400 na may `{ errors }` habang may file pa ito. Ibinabalik ang `{ id }` |

### Halimbawa: I-load ang Public na Catalog

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Venues

Base path: `/venues`

Dala ng mga venue ang dalawang format na ginagamit ng mga player. Ang **feed** (`/public/feed/:id`) ay buong script ng pagtuturo kasama ang mga file. Ang **playlist** (`/playlist/:venueId`, `/playlistNew/:venueId`) ay naglalaman lang ng tumatakbo sa screen: ang mga aksyon na `Play` at `Add-on`, nakaayos.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Isang venue na may `sections`, bawat isa ay may `roles`, bawat isa naman ay may `actions`. 404 kung wala ang venue. Hindi sinusuri ang `live` flag ng aralin |
| GET | `/public/lesson/:lessonId` | Public | — | Bawat venue ng isang aralin, nakaayos ayon sa `sort`, nested sa parehong paraan. Hindi sinusuri ang `live` flag ng aralin |
| GET | `/public/feed/:id` | Public | — | Ang venue feed: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Bawat seksyon ay `{ id, name, sort, materials, actions }` at bawat aksyon ay `{ id, actionType, content, sort, roleId, role, files }`. Naka-lowercase ang mga action type, wala sa mga seksyon ang mga aksyong `Download`, at iniuulat na `play` ang mga aksyong `Add-on`. 404 kung wala ang venue o hindi live ang aralin o pag-aaral nito |
| GET | `/public/actions/:id` | Public | — | Buod para sa mga picker: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. Ang `name` ay ang unang 50 karakter ng nilalaman ng aksyon, ang `seconds` ay tinatayang tagal, at wala sa listahan ang mga seksyong walang aksyon. 404 kung wala ang venue |
| GET | `/public/planItems/:id` | Public | — | Ang venue bilang mga item ng service plan: `{ venueName, items }` na may isang `header` item na ang `children` ay isang `lessonSection` item bawat seksyon, bawat isa ay may tinatayang `seconds`. 404 kung wala ang venue |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` para sa mga venue ID na pinaghiwalay ng kuwit. Nagbabalik ng `[]` kapag wala ang `ids` |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Playlist na nakapangkat ayon sa seksyon: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. Pinipili ng `resolution=1080` ang 1080p na video link (720p kung hindi); ibinabalik ng `mode=web` ang mga video bilang `provider:videoId` na reference sa halip na file link. Ang mga looping na file at mga file na walang kilalang haba ay may `seconds: 3600`. 404 kung wala ang venue o hindi live ang aralin nito. Nagtatala ng playlist download para sa aralin, isang beses bawat IP address kada araw |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | Ang parehong nilalaman sa slide format: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, isang message bawat aksyong maaaring patakbuhin. Pareho ang mga parameter, mga patakaran sa 404, at pagtatala ng download sa `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Ilista ang mga venue ng simbahan, nakaayos ayon sa `sort` |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga venue ng simbahan ayon sa ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Ang mga venue ng simbahan para sa isang aralin, nakaayos ayon sa `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | Ang natatanging pangalan ng venue ng mga aralin na nakaiskedyul sa isa sa mga classroom ng simbahan, bilang nakaayos na array ng string |
| GET | `/timeline?venueIds=` | JWT | — | Mga timeline card para sa mga venue ID na pinaghiwalay ng kuwit: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, kung saan ang `slug` ay ang path ng aralin na `/program/study/lesson`. Hindi limitado sa simbahan ng tumatawag. Nagbabalik ng `[]` kapag wala ang `venueIds` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga venue (batch). Bawat item: `{ id?, lessonId, name, sort }`. 404 kung ang `lessonId` ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang venue kasama ang mga seksyon, tungkulin, at aksyon nito. Nagbabalik ng `{}` |

## Mga Seksyon

Base path: `/sections`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Mga seksyon ng isang venue, nakaayos ayon sa `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Mga seksyon ng bawat venue sa isang aralin, nakaayos ayon sa `sort` |
| GET | `/public/feed/:id` | Public | — | Isang seksyon sa feed format: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, kung saan ang `section` ay may dalang mga aksyon nito at ang mga file ng mga ito. Nagbabalik ng walang lamang body kapag wala ang seksyon. Pumapalya na may `500` kapag hindi live ang aralin, pag-aaral, o program ng seksyon |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Ang mga seksyon ng simbahan para sa isang venue, nakaayos ayon sa `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Kopyahin ang isang seksyon, kasama ang mga tungkulin at aksyon nito, sa ibang venue. Ito ay `GET` na sumusulat. 401 na may `{ errors }` maliban kung pag-aari ng simbahan ang parehong source section at destination venue. Nagbabalik ng `[]` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga seksyon (batch). Bawat item: `{ id?, lessonId, venueId, name, sort, materials }`. 404 kung ang `venueId` o `lessonId` ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang seksyon kasama ang mga tungkulin at aksyon nito. Nagbabalik ng `{}` |

## Mga Tungkulin

Base path: `/roles`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Mga tungkulin ng bawat seksyon sa isang aralin, nakaayos ayon sa `sort` |
| GET | `/:id` | Public | — | Kunin ang tungkulin ayon sa ID. Anonymous ang ruta na ito at hindi nakatali sa simbahan, kahit walang segment na `public` ang path nito |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Ang mga tungkulin ng simbahan para sa isang seksyon, nakaayos ayon sa `sort` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga tungkulin (batch). Bawat item: `{ id?, lessonId, sectionId, name, sort }`. 404 kung ang `sectionId` o `lessonId` ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang tungkulin. Hindi nabubura ang mga aksyon nito kasama nito. Nagbabalik ng `{}` |

## Mga Aksyon

Base path: `/actions`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Bawat aksyon sa isang aralin, nakaayos ayon sa `sort` |
| GET | `/public/feed/:id` | Public | — | Isang aksyon sa feed format: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, kung saan ang `action` ay may dalang `files` na maaaring patakbuhin. Nagbabalik ng walang lamang body kapag wala ang aksyon, ang tungkulin nito, o ang seksyon nito. Pumapalya na may `500` kapag hindi live ang aralin, pag-aaral, o program |
| GET | `/:id` | JWT | — | Kunin ang aksyon ayon sa ID. 404 kung wala ito o pag-aari ng ibang simbahan |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Ang mga aksyon ng simbahan para sa isang tungkulin, nakaayos ayon sa `sort` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga aksyon (batch). Bawat item: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 kung ang `roleId`, `lessonId`, `resourceId`, `assetId`, o `externalVideoId` ay hindi sa simbahan. Hindi sinusuri ang `addOnId` dahil shared catalog ang mga add-on |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang aksyon. Nagbabalik ng `{}` |

## Add-on

Base path: `/addOns`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Bawat add-on mula sa bawat simbahan, nakaayos ayon sa `category` at saka `name`. Dala rin ng mga add-on na may video ang `seconds` nito |
| GET | `/public/:id` | Public | — | Isang add-on kasama ang `video` nito (ang external video record), `seconds`, at `file` kapag mayroon ang mga ito. Nagbabalik ng walang lamang body kapag wala ang add-on |
| GET | `/` | JWT | Lessons.Edit | Ilista ang mga add-on ng simbahan, nakaayos ayon sa `category` at saka `name` |
| GET | `/:id` | JWT | — | Kunin ang add-on ayon sa ID. Hindi limitado sa simbahan ng tumatawag |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga add-on (batch). Bawat item: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 kung ang umiiral na `id` na ipinadala kasama ng bagong larawan ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang add-on. Nagbabalik ng `{}` |

## Year Plan

Base path: `/yearPlans`

Ang year plan ay `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Ang bawat linggo ay `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. Sa pagbasa, pinupunan ang mga walang lamang `programId`, `studyId`, `studyName`, `lessonName`, `venueId`, at `venueName` mula sa aralin. Ang venue na walang laman ay pinipili mula sa mga venue ng aralin: ang una na tumutugma sa `venuePreference` (listahan ng pangalan na pinaghiwalay ng kuwit, sinusubukan muna bilang eksaktong tugma at saka bilang bahagyang tugma), o kung wala, ang unang venue ng aralin.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Mga live na year plan kasama ang kanilang mga linggo, nakaayos ayon sa `sort` at saka `name`. Pinupunan ang mga pangalan mula sa mga live na aralin at pag-aaral lang |
| GET | `/public/:id` | Public | — | Isang live na year plan kasama ang mga linggo nito. 404 kung wala ito o hindi live |
| GET | `/` | JWT | Lessons.Edit | Ang mga year plan ng simbahan kasama ang mga linggo nila, live man o hindi |
| GET | `/:id` | JWT | Lessons.Edit | Isa sa mga year plan ng simbahan kasama ang mga linggo nito. 404 kung hindi ito sa simbahan |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga year plan (batch). Kapag may kasamang `weeks` ang item, binubura ang umiiral na mga linggo ng plano at pinapalitan ng listahang iyon; huwag isama ang `weeks` para mapanatili ang mga ito. 404 kung ang umiiral na `id` ay hindi sa simbahan |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang year plan at ang mga linggo nito. Nagbabalik ng `{}` |

## Providers

Base path: `/providers`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Ilista ang bawat provider. Hindi inilalapat dito ang `live` flag ng provider |
| GET | `/public/:id` | Public | — | Kunin ang provider ayon sa ID. Hindi inilalapat dito ang `live` flag ng provider |
| GET | `/stats` | Public | — | Kabuuan ng library: `{ providers, studies, lessons }`, na nagbibilang ng lahat ng provider, live na pag-aaral, at live na aralin |
| GET | `/` | JWT | — | Ilista ang mga provider ng simbahan |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga provider ng simbahan ayon sa ID |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga provider (batch). `name` lang ang iniimbak; hindi maitatakda ang `live` sa ruta na ito |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang provider. Nagbabalik ng `{}` |

## Search

Base path: `/search`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | Isang flat na array na may isang search document bawat live na program (na may live na provider), live na pag-aaral, at live na aralin, para sa pagbuo ng client-side na search index. Bawat document: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. Ang `type` ay `program`, `study`, o `lesson`, at may prefix ang `id` nito (`lesson-...`). Ang `categories` ay ang mga pangalan ng category ng pag-aaral na pinagdugtong ng kuwit |

## Bundles

Base path: `/bundles`

Nakakabit ang bundle sa isang content item (`contentType` at `contentId`, gaya ng program, pag-aaral, o aralin) at inihahatid bilang iisang zip file. Kapag na-save ang bundle, o nagbago ang anumang nasa loob nito, minamarkahan itong `pendingUpdate`; ang nakaiskedyul na job na tumatakbo kada limang minuto ay bumubuo muli ng zip ng mga minarkahang bundle. Pinapayagan ng mga queue route sa ibaba ang author na siyasatin at itulak ang job na iyon para sa sarili niyang simbahan.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Kunin ang isa sa mga bundle ng simbahan ayon sa ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Ang mga bundle ng simbahan na nakakabit sa ibinigay na program o pag-aaral, para sa pagpili kung saan mapupunta ang resource. Parehong binabasa ang dalawang parameter; ipadala ang `studyId=` na walang laman para tumugma sa program lang |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ang mga bundle ng simbahan na nakakabit sa isang content item, nakaayos ayon sa `name` |
| GET | `/zip` | JWT | Lessons.Edit | Buuing muli ngayon ang zip ng hanggang limang minarkahang bundle ng simbahan, sa halip na maghintay sa nakaiskedyul na job. Nagbabalik ng `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | Katayuan ng zip queue para sa simbahan: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `WARNING` ang `status` kapag may minarkahang bundle na itinuturing na stuck (kulang ang `dateModified` nito o mahigit isang oras na ang lumipas), `HIGH_LOAD` kapag higit sa 10 ang minarkahan, kung hindi ay `HEALTHY`. Tinitingnan ang hanggang 50 minarkahang bundle |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga bundle (batch). Bawat item: `{ id?, contentType, contentId, name }`. Bawat na-save na bundle ay minamarkahan para i-zip |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Markahan ang isa sa mga bundle ng simbahan para i-zip. Nagbabalik ng `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Alisin ang flag na `pendingUpdate` sa mga stuck na bundle ng simbahan (kaparehong pagsusuri ng `/queue/health`, hanggang 100 sa isang pagkakataon) nang hindi sila dinidihan sa zip. Nagbabalik ng `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang bundle kasama ang mga resource nito, ang mga variant at asset ng mga ito, at ang mga naimbak na file. Nagbabalik ng `{}` |

## Resources

Base path: `/resources`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Kunin ang isa sa mga resource ng simbahan ayon sa ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Mga resource sa mga bundle ng simbahan para sa isang content item, nakaayos ayon sa `name` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga resource (batch). Bawat item: `{ id?, bundleId, name, category, loopVideo }`. 404 kung ang `bundleId` ay hindi sa simbahan. Kapag inilipat ang resource sa bundle ng ibang content, dinadala rin nito ang mga naimbak nitong file, at minamarkahan para i-zip ang mga kasangkot na bundle |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang resource kasama ang mga variant, asset, at mga naimbak nitong file, at markahan ang bundle nito para i-zip. Nagbabalik ng `{}` |

## Variants

Base path: `/variants`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Kunin ang isa sa mga variant ng simbahan ayon sa ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ang mga variant ng simbahan para sa bawat resource sa isang content item, nakaayos ayon sa `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Ang mga variant ng simbahan para sa isang resource, nakaayos ayon sa `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Maintenance. Nagsisimula ng WEBM transcode para sa bawat resource, sa anumang simbahan, na may MP4 na variant at wala pang `WEBM` na variant. Nagbabalik ng `{}` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga variant (batch). Bawat item: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 kung ang `resourceId` ay hindi sa simbahan. Minamarkahan ang bundle para i-zip at nagsisimula ng WEBM transcode kapag may MP4 ang resource at walang `WEBM` na variant |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang variant at ang naimbak nitong file, at markahan ang bundle para i-zip. Nagbabalik ng `{}` |

## Assets

Base path: `/assets`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Kunin ang isa sa mga asset ng simbahan ayon sa ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ang mga asset ng simbahan para sa bawat resource sa isang content item, nakaayos ayon sa `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Ang mga asset ng simbahan para sa isang resource, nakaayos ayon sa `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Ang mga asset ng simbahan para sa mga resource ID na pinaghiwalay ng kuwit, nakaayos ayon sa `sort`. Kailangan ang `resourceIds` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga asset (batch). Bawat item: `{ id?, resourceId, fileId, name, sort }`. 404 kung ang `resourceId` ay hindi sa simbahan. Minamarkahan ang bundle para i-zip |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang asset at ang naimbak nitong file, at markahan ang bundle para i-zip. Nagbabalik ng `{}` |

## Files

Base path: `/files`

Ang file record ay `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. Ang `contentPath` ay URL ng file at itinatakda ng server. May dalawang paraan para magdagdag ng file: ipadala ang mga nilalaman nito nang inline sa `POST /`, o humingi ng upload target gamit ang isa sa mga `postUrl` na ruta, mag-upload nang diretso sa storage, saka i-`POST /` ang record nang walang `fileContents`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang mga file record ng simbahan |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga file record ng simbahan ayon sa ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Maintenance. Binubura ang mga file record ng simbahan na hindi itinuturo ng anumang bundle, asset, o variant, saka tinatanggal ang mga naimbak na object sa mga folder ng file ng simbahan na hindi itinuturo ng natitirang record. Nagbabalik ng `{ paths }`, ang mga storage path na tinanggal |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga file record (batch). Bawat item: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Kapag may `resourceId`, nakalagay ang file sa ilalim ng resource na iyon; kung wala, nasa ilalim ito ng `contentType` at `contentId`, na dapat tumukoy sa nilalamang pag-aari ng simbahan (`program`, `study`, `lesson`, o `addOn`), kung hindi ay 401 ang ibabalik ng tawag. Ang `fileContents` ay opsyonal na base64 data URL na isinusulat sa storage |
| POST | `/postUrl` | JWT | Lessons.Edit | Kumuha ng presigned upload target para sa file na kabilang sa isang resource. Body: `{ resourceId, fileName }`. Nagbabalik ng `{ url, fields, key }`, valid nang isang oras, o `{}` kapag sa lokal na disk nag-iimbak ng file ang serbisyo |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Pareho para sa file na direktang nakakabit sa isang content item. Body: `{ fileName }`. 401 kung hindi pag-aari ng simbahan ang content |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang file record. Hindi tinatanggal ng ruta na ito ang naimbak na object. Nagbabalik ng `{}` |

## External Videos

Base path: `/externalVideos`

Ang external video ay `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Ang mga play at download link ay galing sa video provider at nag-e-expire, kaya nire-refresh ng mga public na ruta ang mga ito kapag lumipas na ang `downloadsExpire`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Kunin ang external video ayon sa ID, kasama ang mga na-refresh na link. 404 kung wala ito |
| GET | `/download/:id` | Public | — | Mag-redirect sa 1080p download link ng video, o sa 720p link nito kapag walang 1080p. 404 kung wala ang video o wala itong alinmang link. Ginagamit ng mga feed ang URL na ito para sa mga download ng video |
| GET | `/:id` | JWT | Lessons.Edit | Kunin ang isa sa mga external video ng simbahan ayon sa ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ang mga external video ng simbahan para sa isang content item, nakaayos ayon sa `name` |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga external video (batch). Dapat tumukoy ang `contentType` at `contentId` sa nilalamang pag-aari ng simbahan (`program`, `study`, `lesson`, o `addOn`), kung hindi ay 404. Kapag may `videoId`, ang haba, play at download link, at thumbnail ay kinukuha mula sa video provider at pinapalitan ang mga halagang ipinadala |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang external video. Nagbabalik ng `{}` |

## Add-on Playlists

Base path: `/addOnPlaylists`

Isang pinangalanang listahan ng mga add-on: `{ id, providerId, name }`. Minamarkahan ng source ang mga ruta na ito, at ang mga ruta ng item ng playlist sa ibaba, bilang hindi ginagamit sa kasalukuyan.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang add-on playlist ayon sa ID. Hindi limitado sa simbahan ng tumatawag |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga add-on playlist (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang add-on playlist. Nagbabalik ng `{}` |

## Add-on Playlist Items

Base path: `/addOnPlaylistItems`

Ang puwesto ng isang add-on sa isang playlist: `{ id, playlistId, addOnId, sort }`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang item ng add-on playlist ayon sa ID. Hindi limitado sa simbahan ng tumatawag |
| POST | `/` | JWT | Lessons.Edit | Gumawa o mag-update ng mga item ng add-on playlist (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Burahin ang item ng add-on playlist. Nagbabalik ng `{}` |

## Downloads

Base path: `/downloads`

Ang download log sa likod ng mga estadistika ng naglathala. Sumusulat din dito ang mga playlist na ruta.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Magtala ng mga download (batch). Bawat item: `{ lessonId, fileId, fileName }`. Opsyonal ang token: kapag may ipinadala, sa token kukunin ang simbahan at user; kung wala, itatala ang download nang walang simbahan o user. Itinatakda ng server ang IP address at petsa. Kapag may simbahan, itinutulak din ang kabuuan ng download nito sa mga marketing system na naka-configure sa serbisyo |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | Ang natatanging simbahan na nag-download mula sa isang program sa saklaw ng petsa, bilang `[{ churchId }]`. 401 na may `{ errors }` kung hindi ang program ay sa simbahan ng tumatawag. Kailangan ang parehong petsa at kasama ang `endDate` |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Bilang ng download ayon sa lokasyon para sa isang program: `[{ lat, lon, city, state, country, totalDownloads }]`. Tanging mga download na na-geolocate ang IP address ang binibilang. Parehong patakaran sa access at mga parameter ng petsa |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Mga download bawat pag-aaral para sa isang program: `[{ id, studyName, downloadCount }]`, kung saan ang `downloadCount` ay bilang ng natatanging IP address. Parehong patakaran sa access at mga parameter ng petsa |

## Classrooms

Base path: `/classrooms`

Ang classroom ay `{ id, name, recentGroupId, upcomingGroupId }`. Ang dalawang group ID ay mga group ID mula sa pangunahing API; ihinahambing sila ng `GET /person` sa mga group ng tumatawag.

Ang "current schedule" sa ibaba ay ang pinakamaagang iskedyul ng classroom na may petsang lumampas sa isang araw bago ang `date`, kaya ang aralin ngayong araw o ang susunod na darating. Ang `date` ay default sa kasalukuyang oras sa nakapirming UTC-6 na offset.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | Kunin ang classroom ayon sa ID. Anonymous ang ruta na ito at hindi nakatali sa simbahan, kahit walang segment na `public` ang path nito |
| GET | `/public/church/:churchId` | Public | — | Ang mga classroom ng isang simbahan, nakaayos ayon sa `name` |
| GET | `/public/tree/:churchId` | Public | — | Ang mga classroom ng isang simbahan bilang menu ng player: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Ang bawat `apiUrl` ay ang production URL ng `/playlistNew/:classroomId` ng classroom na iyon |
| GET | `/player/:churchId?classrooms=` | Public | — | Ang parehong menu nang walang `description`, opsyonal na nililimitahan sa mga classroom ID na pinaghiwalay ng kuwit sa `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | Ang playlist para sa kasalukuyang iskedyul ng classroom, sa section format ng `/venues/playlist/:venueId` (walang `thumbnail` ang mga file), na may inilapat na customization ng nag-iiskedyul na simbahan (inaalis ang mga itinanggal na item, ginagamit ang custom na ayos). Ang iskedyul na tumuturo sa external provider ay binubuo mula sa feed ng provider na iyon sa halip. Pinipili ng `resolution=1080` ang 1080p na video link. 404 na may `{ error }` kapag walang nakaiskedyul. Nagtatala ng playlist download para sa simbahan, isang beses bawat IP address kada araw |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Ang parehong nasa slide format ng `/venues/playlistNew/:venueId`. 404 na may `{ error }` kapag walang nakaiskedyul. Hindi hinahawakan ng ruta na ito ang mga iskedyul na tumuturo sa external provider: pumapalya ang venue lookup na may `500` |
| GET | `/` | JWT | — | Ilista ang mga classroom ng simbahan, nakaayos ayon sa `name` |
| GET | `/person` | JWT | — | Ang mga classroom ng simbahan na ang `recentGroupId` o `upcomingGroupId` ay isa sa mga group ng tumatawag (kinuha mula sa token). Nagbabalik ng `[]` kapag wala sa anumang group ang tumatawag |
| POST | `/` | JWT | Schedules.Edit | Gumawa o mag-update ng mga classroom (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Burahin ang classroom. Hindi nabubura kasama nito ang mga iskedyul nito. Nagbabalik ng `{}` |

## Schedules

Base path: `/schedules`

Ang iskedyul ay `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. Iniimbak ang `scheduledDate` bilang petsa na walang oras. Para sa aralin mula sa external provider, hawak ng `externalProviderId`, `programId`, `studyId`, `lessonId`, at `venueId` ang mga ID ng provider na iyon.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Bawat iskedyul ng isang classroom, nakaayos ayon sa `scheduledDate` |
| GET | `/:id` | JWT | — | Kunin ang iskedyul ayon sa ID. 404 kung wala ito o pag-aari ng ibang simbahan |
| GET | `/classroom/:classroomId` | JWT | — | Ang mga iskedyul ng simbahan para sa isang classroom, nakaayos ayon sa `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Gumawa o mag-update ng mga iskedyul (batch). 404 kung ang `classroomId` ay wala sa mga classroom ng simbahan. Hindi sinusuri ang `venueId`, dahil nag-iiskedyul ang mga classroom ng mga aralin na inilathala ng ibang simbahan |
| DELETE | `/:id` | JWT | Schedules.Edit | Burahin ang iskedyul. Nagbabalik ng `{}` |

## Customizations

Base path: `/customizations`

Ang customization ay `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. Ang `contentId` ay ang ID ng seksyon, tungkulin, o aksyon sa venue. Dalawang `action` value ang binabasa ng mga playlist na ruta: inaalis ng `remove` ang item na iyon, at ginagamit ng `sort` ang `actionContent` bilang sort number nito sa halip na sa naglathala.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | Ang mga customization ng isang simbahan para sa isang venue. Kapag may `classroomId`, ang mga row na walang classroom kasama ang mga row para sa classroom na iyon lang ang ibinabalik |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga customization ng simbahan ayon sa ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Ang mga customization ng simbahan para sa isang venue, na may parehong opsyonal na filter na `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Gumawa o mag-update ng mga customization (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Burahin ang customization. Nagbabalik ng `{}` |

## External Providers

Base path: `/externalProviders`

Ang external provider ay `{ id, name, apiUrl }`: isang third-party na lesson catalog na nirehistro ng simbahan. Ang `apiUrl` ay dapat magbalik ng catalog na kaayon ng hugis ng `GET /lessons/public/tree` (mga program, pag-aaral, aralin, venue), at ang sarili nitong `apiUrl` ng bawat venue ay dapat magbalik ng venue feed na kaayon ng hugis ng `GET /venues/public/feed/:id`. Kinukuha ng mga public na ruta sa ibaba ang mga URL na iyon para sa tumatawag. Dapat `https` sa pampublikong host name ang mga URL ng provider (walang IP address o pribadong host), dapat nasa host ng provider mismo (o sa `lessons.church`) ang venue feed, hindi sinusundan ang mga redirect, at nagta-timeout ang bawat fetch pagkalipas ng 10 segundo. Ang hindi kilalang provider ID, nabigong fetch, o venue na wala sa catalog ay nagreresulta sa `500`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | Ang catalog ng provider, kinuha mula sa `apiUrl` nito at ibinalik nang gaya ng dati |
| GET | `/:id/venue/:venueId` | Public | — | Ang feed ng isang venue, hinanap ayon sa ID kahit saan sa catalog. Pinupunan ang `bottomLine`, `verse`, `parentQuestion`, at `parentNote` mula sa aralin ng catalog kapag walang laman ang mga ito sa feed |
| GET | `/:id/venue/:venueId/actions` | Public | — | Ang venue na iyon bilang buod ng aksyon, sa hugis ng `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Ang venue na iyon bilang mga item ng service plan, sa hugis ng `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Ang venue na iyon bilang playlist: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Tanging mga aksyong `play` ang kasama. Hinahanap ang venue sa pamamagitan ng pagsunod sa apat na ID sa catalog |
| GET | `/` | JWT | — | Ilista ang mga external provider ng simbahan |
| GET | `/:id` | JWT | — | Kunin ang isa sa mga external provider ng simbahan ayon sa ID |
| POST | `/` | JWT | Schedules.Edit | Gumawa o mag-update ng mga external provider (batch). Bawat item: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Burahin ang external provider. Nagbabalik ng `{}` |

## Internal at Maintenance

Umiiral ang mga ruta na ito para sa operasyon, hindi para sa mga client app. Walang isa sa mga ito ang protektado ng shared secret, kaya ang mga column na **Auth** at **Permission** ang buo nilang proteksyon. Nakalista kasama ng kanilang resource ang mga maintenance route na pagmamay-ari ng isang resource: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup`, at `GET /variants/createWebms`.

### Health

Base path: `/`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Service banner: `{ name, version, status, timestamp }`. Hindi ginagalaw ang database |
| GET | `/favicon.ico` | Public | — | Laging sumasagot ng `204` na walang body |
| GET | `/health` | Public | — | Health check. Nagpapatakbo ng simpleng query sa database at nagbabalik ng `{ status, environment, modules: { loaded }, timestamp }`. Laging `200` ang HTTP status; `healthy` ang `status` kapag gumagana ang query at `degraded` kapag hindi, kaya basahin ang body sa halip na ang status code |

### Transcode Pingback

Base path: `/pingback`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Walang ginagawa. Walang laman ang handler: tumatanggap ito ng anumang body, walang ginagawang gawain, at walang ibinabalik na data. Ang resulta ng video transcode ay umaabot sa serbisyo bilang mga notification event na hinahawakan ng hiwalay na background function, hindi sa pamamagitan ng ruta na ito |

### IP Details

Base path: `/ipDetails`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Patakbuhin on demand ang backfill ng IP geolocation. Hinahanap ang hanggang 10 download IP address na wala pang lokasyon sa isang external na geolocation service at iniimbak ang lungsod, rehiyon, bansa, coordinates, at ISP na iniuulat ng `GET /downloads/:programId/geo`. Gumagana sa lahat ng simbahan, walang body, at walang ginagawa kapag walang naka-configure na geolocation key. Nagbabalik ng `{}` |

### Temp

Base path: `/temp`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | Isang flattened na venue export na nasa controller na pinangalanang `TempController` sa source: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. Hindi ito may paghawak sa hindi-nahanap: ang hindi kilalang venue, o ang venue na hindi live ang aralin, pag-aaral, o program, ay pumapalya sa `500`. Sinasaklaw ng `/venues/public/feed/:id` ang parehong lugar at 404 ang ibinabalik nito sa halip |

## Mga Kaugnay na Pahina

- [Endpoint Reference](./index.md) — Mga kumbensyon sa request at mga module ng pangunahing API
- [Authentication & Permissions](./authentication.md) — Daloy ng login at ang JWT na tinatanggap ng serbisyong ito
- [MCP Server](../mcp.md) — Paano ipinapasa sa serbisyong ito ang mga path na `/lessons/...`
- [LessonsApp](../../web-apps/lessons-app.md) — Ang web app ng Lessons.church na tumatawag sa mga ruta na ito
