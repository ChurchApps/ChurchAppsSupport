---
title: "Open Lesson Format"
description: "Format-Spezifikation für Drittanbieter von Lehrplänen auf Lessons.church: die Anbieterstruktur und die JSON-Felder der Venue-Feeds, Aktionen und Mediendateien."
---

# Open Lesson Format

<div class="article-intro">

Das Open Lesson Format ist ein standardisiertes JSON-Schema, mit dem Drittanbieter von Inhalten Lehrpläne für Lessons.church veröffentlichen können. Jede Organisation, die einen Feed in diesem Format bereitstellt, kann von einer Kirche als externer Anbieter hinzugefügt werden; ihre Lektionen lassen sich dann neben der eingebauten Bibliothek planen und abspielen.

</div>

## So funktioniert es

Ein Anbieter stellt zwei Arten von Endpunkten bereit:

1. **Anbieterstruktur** -- Eine einzelne URL, die den vollständigen Katalog aus Programmen, Studien, Lektionen und Venues liefert. Jeder Venue enthält eine Feed-URL, die auf die detaillierten Lektionsinhalte verweist.
2. **Venue-Feed** -- Eine URL pro Venue, die die vollständigen Lektionsinhalte liefert (Abschnitte, Aktionen und Mediendateien).

Wenn eine Kirche Ihre Anbieter-URL in Lessons.church hinzufügt, ruft die Plattform Ihre Struktur ab, um die verfügbaren Inhalte zu ermitteln, und lädt die einzelnen Venue-Feeds bei Bedarf.

## Anbieterstruktur

Ihre Anbieter-URL muss ein JSON-Objekt mit dieser Struktur liefern:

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

### Felder der Struktur

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `programs[].id` | string | Eindeutige Kennung des Programms |
| `programs[].name` | string | Anzeigename |
| `programs[].slug` | string | URL-freundlicher Name |
| `programs[].image` | string | URL des Programmbilds (optional) |
| `programs[].about` | string | Beschreibung (optional) |
| `studies[].id` | string | Eindeutige Kennung der Studie |
| `studies[].name` | string | Anzeigename |
| `studies[].slug` | string | URL-freundlicher Name |
| `studies[].image` | string | URL des Studienbilds (optional) |
| `lessons[].id` | string | Eindeutige Kennung der Lektion |
| `lessons[].name` | string | Anzeigename |
| `lessons[].slug` | string | URL-freundlicher Name |
| `lessons[].title` | string | Vollständiger Titel |
| `lessons[].image` | string | URL des Lektionsbilds (optional) |
| `lessons[].description` | string | Zusammenfassung der Lektion (optional). Katalogtext für Lehrende, die die Bibliothek durchsuchen – kein Take-home-Text für Eltern. |
| `lessons[].bottomLine` | string | Ein Satz als Take-home-Text für Eltern (optional) |
| `lessons[].verse` | string | Verweis auf den Merkvers und kurzer Text (optional) |
| `lessons[].parentQuestion` | string | Eine Frage, die Eltern zu Hause stellen können (optional) |
| `lessons[].parentNote` | string | Optionale zusätzliche Notiz für Eltern (Markdown) |
| `venues[].id` | string | Eindeutige Kennung des Venues |
| `venues[].name` | string | Name des Venues (z. B. „Kids“, „Adults“, „Youth“) |
| `venues[].apiUrl` | string | URL, die den Venue-Feed liefert (siehe unten) |

Die vier Take-home-Felder für Eltern (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) sind sowohl in der Struktur als auch im Venue-Feed optional. Fehlen sie, werden sie als leer behandelt. Kopieren Sie `description` nicht in diese Felder.

**Venues** stellen verschiedene Fassungen derselben Lektion dar, die auf unterschiedliche Zielgruppen zugeschnitten sind (Altersgruppen, Einsatzorte usw.).

## Venue-Feed

Die `apiUrl` jedes Venues muss ein JSON-Objekt liefern, das diesem Schema entspricht:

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

### Felder des Venue-Feeds

#### Wurzelobjekt

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `id` | string | Kennung des Venues |
| `name` | string | Name des Venues |
| `lessonId` | string | Kennung der Lektion |
| `lessonName` | string | Anzeigename der Lektion (Lessons.church sendet hier den Lektionstitel) |
| `lessonImage` | string | URL des Lektionsbilds |
| `lessonDescription` | string | Zusammenfassung der Lektion (Katalogtext) |
| `bottomLine` | string | Ein Satz als Take-home-Text für Eltern (optional) |
| `verse` | string | Verweis auf den Merkvers und kurzer Text (optional) |
| `parentQuestion` | string | Eine Frage, die Eltern zu Hause stellen können (optional) |
| `parentNote` | string | Optionale zusätzliche Notiz für Eltern, Markdown (optional) |
| `studyName` | string | Name der übergeordneten Studie |
| `studySlug` | string | Slug der übergeordneten Studie |
| `programName` | string | Name des übergeordneten Programms |
| `programSlug` | string | Slug des übergeordneten Programms |
| `programAbout` | string | Beschreibung des Programms |
| `downloads` | array | Pakete mit herunterladbaren Dateien, angezeigt unter **Downloads** in der Seitenleiste der Lektion |
| `sections` | array | Geordnete Abschnitte der Lektion |

#### Abschnitt

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `id` | string | Kennung des Abschnitts |
| `name` | string | Titel des Abschnitts |
| `sort` | number | Anzeigereihenfolge |
| `materials` | string | Materialien oder Vorbereitungshinweise (optional) |
| `actions` | array | Geordnete Aktionen innerhalb dieses Abschnitts |

#### Aktion

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `id` | string | Kennung der Aktion |
| `actionType` | string | Eines von: `say`, `do`, `note`, `play` (siehe Aktionstypen unten) |
| `content` | string | Textinhalt oder Bezeichnung des Mediums |
| `sort` | number | Anzeigereihenfolge |
| `role` | string | Rollenname, z. B. „Leader“ oder „Host“ (optional); dort setzen, wo die Rolle wechselt |
| `roleId` | string | Kennung der Rolle (optional) |
| `files` | array | Mediendateien für `play`-Aktionen (optional) |

#### Datei

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `id` | string | Kennung der Datei |
| `name` | string | Dateiname |
| `url` | string | Direkte Download-URL |
| `streamUrl` | string | Streaming-URL, z. B. ein Vimeo-Link (optional) |
| `fileType` | string | MIME-Typ (z. B. `video/mp4`, `image/jpeg`) |
| `seconds` | number | Dauer in Sekunden für Audio/Video (optional) |
| `bytes` | number | Dateigröße in Bytes (optional) |
| `thumbnail` | string | URL des Vorschaubilds (optional) |
| `loop` | boolean | Ob das Medium wiederholt werden soll (optional, Standard false) |

#### Download

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `name` | string | Name des Download-Pakets (z. B. „Printable Materials“) |
| `files` | array | Dateien in diesem Download-Paket (dieselben Felder wie bei Datei oben) |

## Aktionstypen

| Typ | Zweck |
|------|---------|
| `say` | Text für die Leitung zum Vorlesen oder Umschreiben. Wird als Sprechblasen dargestellt. Markdown. |
| `do` | Eine Anweisung oder Aktivität, die ausgeführt werden soll. Wird als Checkliste dargestellt. Markdown. |
| `note` | Hintergrundinformation oder Erinnerung für die Ehrenamtlichen, wird nicht vorgelesen. Markdown. |
| `play` | Medienwiedergabe – ein Video, Bild oder eine Diashow. Muss `files` enthalten. `content` ist der Anzeigename. |

Dies sind die vier Typen, die die Lektionsseite von Lessons.church, die B1-App und FreePlay darstellen. Jeder andere Wert wird vom Viewer ignoriert, halten Sie sich daher an diese. Setzen Sie `role` bei der ersten Aktion jeder neuen Rollengruppe innerhalb eines Abschnitts. Die Lektionsseite druckt keine Rollennamen; formulieren Sie den Inhalt daher selbst so, dass klar ist, wer handelt.

Wenn Lessons.church eigene Inhalte als Feed veröffentlicht, werden die Aktionen `Say`, `Do`, `Note` und `Play` zu diesen kleingeschriebenen Typen, `Add-on`-Aktionen werden zu `play`, und `Download`-Aktionen werden aus `sections` herausgelassen (ihre Pakete erscheinen stattdessen in `downloads`).

## Einen Feed ohne JSON-Schreiben erstellen

Der [Open Lesson Format Builder](./open-lesson-tools.md) unter `lessons.church/tools/olf` erstellt aus einem Formular einen Venue-Feed, und der Open Lesson List Builder unter `lessons.church/tools/oll` erstellt die Anbieterstruktur. Beide laden das JSON für Sie zum Hosten herunter.

:::tip
Ein funktionierendes Beispiel des Feeds sehen Sie in der eingebauten Inhaltsstruktur von Lessons.church unter `https://api.lessons.church/lessons/public/tree`; von dort können Sie jede Venue-Feed-URL abrufen.
:::

## Verwandte Artikel

- [Werkzeuge für das Open Lesson Format](./open-lesson-tools.md) -- Feeds im Browser erstellen und ansehen
- [Drittanbieter](./third-party-providers.md) -- Wie eine Kirche Ihren Feed verbindet
- [Externe Anbieter](../browsing/external-providers.md) -- Was Kirchen nach der Verbindung sehen
