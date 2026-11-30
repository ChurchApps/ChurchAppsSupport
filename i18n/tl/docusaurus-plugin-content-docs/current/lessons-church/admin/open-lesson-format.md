---
title: "Open Lesson Format"
description: "Format spec para sa third-party curriculum providers sa Lessons.church: provider tree at venue feed na JSON fields, actions, at media files."
---

# Open Lesson Format

<div class="article-intro">

Ang Open Lesson Format ay isang standardized JSON schema na nagbibigay-daan sa third-party content providers na mag-publish ng curriculum para sa Lessons.church. Anumang organisasyon na nag-host ng feed sa format na ito ay maaaring idagdag bilang external provider ng isang simbahan, at magiging puwedeng iiskedyul at i-play ang mga aralin nito kasama ng built-in na library.

</div>

## Paano Ito Gumagana

Ang isang provider ay nag-host ng dalawang uri ng endpoints:

1. **Provider Tree** -- Isang solong URL na nagbabalik ng buong catalog ng programs, studies, lessons, at venues. Bawat venue ay may kasamang feed URL na tumuturo sa detailed lesson content.
2. **Venue Feed** -- Isang URL bawat venue, na nagbabalik ng buong lesson content (sections, actions, at media files).

Kapag idinagdag ng isang simbahan ang iyong provider URL sa Lessons.church, kukunin ng platform ang iyong tree para matuklasan ang available na content, pagkatapos ay kukunin ang mga indibidwal na venue feed kapag kailangan na.

## Provider Tree

Ang iyong provider URL ay dapat magbalik ng JSON object na may ganitong structure:

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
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

### Mga Field ng Tree

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `programs[].id` | string | Natatanging program identifier |
| `programs[].name` | string | Display name |
| `programs[].slug` | string | URL-friendly name |
| `programs[].image` | string | Program image URL (optional) |
| `programs[].about` | string | Paglalarawan (optional) |
| `studies[].id` | string | Natatanging study identifier |
| `studies[].name` | string | Display name |
| `studies[].slug` | string | URL-friendly name |
| `studies[].image` | string | Study image URL (optional) |
| `lessons[].id` | string | Natatanging lesson identifier |
| `lessons[].name` | string | Display name |
| `lessons[].slug` | string | URL-friendly name |
| `lessons[].title` | string | Full title |
| `lessons[].image` | string | Lesson image URL (optional) |
| `lessons[].description` | string | Lesson summary (optional). Catalog copy para sa mga guro na nagba-browse ng library -- hindi take-home para sa magulang. |
| `lessons[].bottomLine` | string | Isang pangungusap na take-home para sa magulang (optional) |
| `lessons[].verse` | string | Reference ng memory verse at maikling teksto (optional) |
| `lessons[].parentQuestion` | string | Isang tanong para itanong ng magulang sa bahay (optional) |
| `lessons[].parentNote` | string | Opsyonal na dagdag na tala para sa magulang (markdown) (optional) |
| `venues[].id` | string | Natatanging venue identifier |
| `venues[].name` | string | Venue name (hal. "Kids", "Adults", "Youth") |
| `venues[].apiUrl` | string | URL na nagbabalik ng venue feed (tingnan sa ibaba) |

Ang apat na parent take-home field (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) ay opsyonal sa tree at sa venue feed. Kapag inalis, ituturing silang walang laman. Huwag kopyahin ang `description` sa mga ito.

**Venues** ay kumakatawan sa iba't ibang bersyon ng parehong aralin na inangkop para sa iba't ibang audience (age group, setting, atbp.).

## Venue Feed

Ang `apiUrl` ng bawat venue ay dapat magbalik ng JSON object na tumutugma sa schema na ito:

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Mga Field ng Venue Feed

#### Root Object

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `id` | string | Venue identifier |
| `name` | string | Venue name |
| `lessonId` | string | Lesson identifier |
| `lessonName` | string | Lesson display name (ipinapadala ng Lessons.church dito ang pamagat ng aralin) |
| `lessonImage` | string | Lesson image URL |
| `lessonDescription` | string | Lesson summary (catalog copy) |
| `bottomLine` | string | Isang pangungusap na take-home para sa magulang (optional) |
| `verse` | string | Reference ng memory verse at maikling teksto (optional) |
| `parentQuestion` | string | Isang tanong para itanong ng magulang sa bahay (optional) |
| `parentNote` | string | Opsyonal na dagdag na tala para sa magulang, markdown (optional) |
| `studyName` | string | Parent study name |
| `studySlug` | string | Parent study slug |
| `programName` | string | Parent program name |
| `programSlug` | string | Parent program slug |
| `programAbout` | string | Program description |
| `downloads` | array | Mga bundle ng mada-download na file, makikita sa ilalim ng **Downloads** sa lesson sidebar |
| `sections` | array | Ayos-ayos na lesson section |

#### Section

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `id` | string | Section identifier |
| `name` | string | Section title |
| `sort` | number | Display order |
| `materials` | string | Materyales o tala sa paghahanda (optional) |
| `actions` | array | Ayos-ayos na actions sa loob ng section na ito |

#### Action

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `id` | string | Action identifier |
| `actionType` | string | Isa sa: `say`, `do`, `note`, `play` (tingnan ang Action Types sa ibaba) |
| `content` | string | Text content o media label |
| `sort` | number | Display order |
| `role` | string | Pangalan ng role, hal. "Leader", "Host" (optional); itakda ito kung saan nagbabago ang role |
| `roleId` | string | Role identifier (optional) |
| `files` | array | Media files para sa `play` actions (optional) |

#### File

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `id` | string | File identifier |
| `name` | string | File name |
| `url` | string | Direct download URL |
| `streamUrl` | string | Streaming URL, hal. Vimeo link (optional) |
| `fileType` | string | MIME type (hal. `video/mp4`, `image/jpeg`) |
| `seconds` | number | Tagal sa segundo para sa audio/video (optional) |
| `bytes` | number | Laki ng file sa bytes (optional) |
| `thumbnail` | string | Thumbnail image URL (optional) |
| `loop` | boolean | Kung dapat i-loop ang media (optional, default false) |

#### Download

| Field | Type | Paglalarawan |
|-------|------|-------------|
| `name` | string | Pangalan ng download bundle (hal. "Printable Materials") |
| `files` | array | Mga file sa download bundle na ito (parehong field ng File sa itaas) |

## Action Types

| Type | Layunin |
|------|---------|
| `say` | Script na babasahin o paraphrase-hin ng leader. Ipinapakita bilang speech bubble. Markdown. |
| `do` | Isang instruksiyon o aktibidad na gagawin. Ipinapakita bilang checklist. Markdown. |
| `note` | Background o paalala para sa volunteer, hindi binabasa nang malakas. Markdown. |
| `play` | Media playback -- video, larawan, o slideshow. Dapat may `files`. Ang `content` ang display name. |

Ito ang apat na uri na ipinapakita ng lesson page ng Lessons.church, ng B1 app, at ng FreePlay. Ang anumang ibang value ay hindi papansinin ng viewer, kaya dumikit sa mga ito. Itakda ang `role` sa unang action ng bawat bagong grupo ng role sa loob ng isang section. Hindi ipinapi-print ng lesson page ang pangalan ng role, kaya gawing malinaw sa mismong content kung sino ang kumikilos.

Kapag nilalathala ng Lessons.church ang sarili nitong content bilang feed, ang mga action na `Say`, `Do`, `Note`, at `Play` ay nagiging mga lowercase na uring ito, ang mga action na `Add-on` ay nagiging `play`, at ang mga action na `Download` ay hindi isinasama sa `sections` (nasa `downloads` na lang ang kanilang bundle).

## Pagbuo ng Feed Nang Walang Pagsusulat ng JSON

Ang [Open Lesson Format Builder](./open-lesson-tools.md) sa `lessons.church/tools/olf` ay gumagawa ng venue feed mula sa form, at ang Open Lesson List Builder sa `lessons.church/tools/oll` ay gumagawa ng provider tree. Parehong dina-download ang JSON para ma-host mo.

:::tip
Para makita ang gumaganang halimbawa ng feed, tingnan ang built-in na content tree ng Lessons.church sa `https://api.lessons.church/lessons/public/tree` at kunin ang kahit anong venue feed URL mula rito.
:::

## Mga Kaugnay na Artikulo

- [Open Lesson Format Tools](./open-lesson-tools.md) -- Gumawa at mag-preview ng mga feed sa browser
- [Third-Party Providers](./third-party-providers.md) -- Paano ikinokonekta ng isang simbahan ang iyong feed
- [External Providers](../browsing/external-providers.md) -- Ano ang nakikita ng mga simbahan kapag nakakonekta na
