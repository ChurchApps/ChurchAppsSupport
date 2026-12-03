---
title: "Lessons-API-Endpunkte"
description: "Endpoint-Referenz der Lessons-API hinter Lessons.church: Programme, Studien, Lektionen, Venue-Feeds, Playlists, Dateien, Klassenzimmer und Zeitpläne."
---

# Lessons-API-Endpunkte

<div class="article-intro">

Die Lessons-API (LessonsApi) ist das Backend für [Lessons.church](https://lessons.church). Sie hält die Curriculum-Bibliothek (Programme, Studien, Lektionen und ihre Venues), die Dateien und Videos, die daran hängen, und die Klassenzimmer und Zeitpläne jeder Gemeinde. Sie ist ein eigenständiger Dienst neben der Haupt-ChurchApps-API: Sie hat eine eigene Basis-URL und eine eigene Datenbank, und ihre Routen tragen kein Modul-Präfix (`/programs`, nicht `/lessons/programs`).

</div>

## Basis-URL

| Umgebung | URL |
|-------------|-----|
| Lokale Entwicklung | `http://localhost:8090` |
| Produktion | `https://api.lessons.church` |

Pfade auf dieser Seite werden direkt an die Basis-URL angehängt, zum Beispiel `https://api.lessons.church/programs/public`. Für diesen Dienst gibt es keine gehostete Demo- oder Staging-Instanz.

Die Haupt-API liefert diese Routen nicht aus. Die einzige Brücke ist ihr [MCP-Server](../mcp.md): Ein `api_call`, dessen Pfad mit `/lessons/` beginnt, wird an diesen Dienst weitergeleitet, wobei das Präfix entfernt wird (`/lessons/programs/public` erreicht `/programs/public`), mit einem 15 Minuten gültigen JWT, das für den aufrufenden Benutzer signiert ist.

## Authentifizierung und Berechtigungen

Der Dienst akzeptiert dasselbe JWT, das die Haupt-API ausstellt. Er prüft das `Authorization: Bearer`-Token mit dem gemeinsamen JWT-Geheimnis und liest Benutzer, Gemeinde, Gruppen-IDs und Berechtigungen direkt aus dem Token. Er hat keinen eigenen Anmelde-Endpoint, daher melden Sie sich über die Haupt-API an (siehe [Authentifizierung & Berechtigungen](./authentication.md)) und senden das Token hierher. API-Schlüssel (`cak_...`) werden nicht direkt akzeptiert; verwenden Sie dafür die MCP-Brücke oben.

Die Spalte **Auth** bedeutet:

- **Public** — der Handler läuft anonym. Kein Token nötig.
- **JWT** — senden Sie das JWT als Bearer-Token. Der Handler liest den Aufrufer aus dem Token und beschränkt seine Arbeit auf die Gemeinde des Tokens.

Zwei Berechtigungen werden geprüft. Beide sind schlichte Zeichenkettenvergleiche mit der Berechtigungsliste des Tokens; es gibt keine Domain-Admin-Abkürzung, daher muss das Token die Berechtigung selbst enthalten.

| Berechtigung | Gespeichert als (API / Inhaltstyp / Aktion) | Verwendet für |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Curriculum-Erstellung: Programme, Studien, Lektionen, Venues, Abschnitte, Rollen, Aktionen, Bundles, Ressourcen, Dateien, Videos, Add-ons, Jahrespläne, Anbieter |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | Die eigenen Klassenzimmer, Zeitpläne, Anpassungen und externen Anbieter einer Gemeinde. Im Rollen-Editor als **Edit Schedules** im Bereich **Lessons** angezeigt |

Ein fehlgeschlagener Berechtigungscheck gibt `401` mit einem leeren Objekt zurück. Dieser Dienst verwendet kein `403`.

## Anfrage-Konventionen

- **Content-Type:** Anfrage- und Antwort-Bodies sind `application/json`
- **Gemeinde-Zuordnung:** Authentifizierte Routen nehmen die Gemeinde aus dem Token. `public`-Routen, die eine Gemeinde brauchen, nehmen sie im Pfad (`/classrooms/public/church/:churchId`)
- **Batch-Speichern:** Jedes `POST`, das eine Ressource speichert, nimmt ein **Array**. Elemente ohne `id` werden angelegt und erhalten eine erzeugte 11-stellige ID; Elemente mit `id` werden aktualisiert. Aktualisierungen betreffen nur Zeilen, die zur Gemeinde des Aufrufers gehören
- **Bilder:** Das Feld `image` bei Programmen, Studien, Lektionen und Add-ons akzeptiert beim Speichern eine `data:image/...`-URL. Der Server speichert das Bild (als `.png`-Datei) und ersetzt das Feld durch dessen URL
- **Fehler:** Nicht behandelte Fehler und unbekannte Routen geben `{ error: { message, status, timestamp, path } }` zurück. Ein Handler, der einen erforderlichen Query-Parameter (etwa `ids`) liest und ihn nicht findet, scheitert auf diese Weise mit einem `500`

## Inhaltshierarchie

Der Lehrplan ist verschachtelt. Ein **Anbieter** (die veröffentlichende Organisation, im Besitz einer Gemeinde) hat **Programme**; ein Programm hat **Studien**; eine Studie hat **Lektionen**. Eine Lektion hat **Venues**, benannte Varianten der Lektion, die jeweils ihren eigenen Inhalt enthalten. Ein Venue ist in **Abschnitte** unterteilt, ein Abschnitt in benannte **Rollen**, und eine Rolle in geordnete **Aktionen**. Eine Aktion hat einen `actionType` (der Code behandelt `Say`, `Do`, `Play`, `Download` und `Add-on` besonders) und kann auf eine Ressource, ein Asset, ein externes Video oder ein Add-on zeigen. Deshalb sind die meisten Routen über die ID des übergeordneten Elements geschlüsselt: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

Medien hängen am selben Baum. Ein **Bundle** ist an ein Inhaltselement wie ein Programm, eine Studie oder eine Lektion angehängt (`contentType` plus `contentId`) und wird zu einem einzigen Download gezippt. Ein Bundle enthält **Ressourcen**; eine Ressource hat **Varianten** (alternative Fassungen der ganzen Ressource, etwa die für Player erzeugte `WEBM`-Kopie) und **Assets** (geordnete einzelne Dateien darin), die jeweils auf einen **Datei**-Eintrag zeigen. **Externe Videos** sind Videos, die bei einem externen Video-Anbieter gehostet werden (der Code bindet Vimeo ein), und **Add-ons** sind ein gemeinsamer Katalog zusätzlicher Elemente, auf die eine Aktion verweisen kann.

Auf der Verbraucherseite hat eine Gemeinde **Klassenzimmer**; jedes Klassenzimmer hat datierte **Zeitpläne**, die auf ein Venue oder auf eine Lektion eines **externen Anbieters** (eine von der Gemeinde registrierte Katalog-URL eines Dritten) zeigen. **Anpassungen** erlauben einer Gemeinde, Abschnitte, Rollen und Aktionen eines Venues auszublenden oder umzuordnen, ohne die Inhalte des Herausgebers zu verändern. **Jahrespläne** sind eine geordnete Liste von Wochen eines Herausgebers, die jeweils auf eine Lektion zeigt.

## Was „public“ bedeutet

Routen mit `public` im Pfad laufen anonym und überspringen den Gemeindefilter. Ob sie zusätzlich nach einem Veröffentlicht-Flag filtern, hängt von der Ebene ab:

- **Programme, Studien, Lektionen und Jahrespläne** haben ein `live`-Flag, und ihre `public`-Routen liefern nur Zeilen zurück, bei denen `live` wahr ist (die eine Ausnahme ist bei `GET /lessons/public/tree` vermerkt). Routen, die von der vollständigen Programmliste ausgehen (die Programmliste selbst, die Bibliotheks- und Katalogbäume sowie der Such-Export), verlangen außerdem, dass der Anbieter des Programms live ist.
- **Venues, Abschnitte, Rollen, Aktionen, Add-ons, externe Videos, Anbieter, Klassenzimmer, Zeitpläne und Anpassungen** werden nicht nach einem Veröffentlicht-Flag gefiltert. Ihre `public`-Routen liefern Zeilen nach ID oder übergeordneter ID so zurück, wie sie sind. Die Feed- und Playlist-Routen sind die Ausnahme: Sie prüfen, dass die übergeordnete Lektion (und bei Feeds die Studie) live ist, wie bei jeder Zeile vermerkt.

Die Abschnitte unten beginnen mit den Routen, die Apps anonym lesen (von Programmen bis zu Aktionen, dann Add-ons, Jahrespläne, Anbieter und Suche), fahren mit den Erstellungsressourcen fort (Bundles, Ressourcen, Dateien, Videos, Downloads) und enden mit den Ressourcen auf Gemeindeseite (Klassenzimmer, Zeitpläne, Anpassungen, externe Anbieter) sowie internen und Wartungsrouten.

## Programme

Basispfad: `/programs`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Live-Programme auflisten, deren Anbieter ebenfalls live ist, sortiert nach `sort` |
| GET | `/public/:id` | Public | — | Ein Live-Programm anhand der ID abrufen |
| GET | `/public/slug/:slug` | Public | — | Ein Live-Programm anhand des Slugs abrufen. Gibt `{}` zurück, wenn kein Live-Programm diesen Slug hat |
| GET | `/public/tree` | Public | — | Die gesamte Live-Bibliothek als Baum für Player: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Jeder Knoten ist `{ id, name, description, image, children }`; die Venue-Knoten ganz unten tragen statt Kindern `apiUrl` (`/venues/playlistNew/:venueId`) |
| GET | `/` | JWT | Lessons.Edit | Die Programme der Gemeinde auflisten, live oder nicht |
| GET | `/:id` | JWT | — | Eines der Programme der Gemeinde anhand der ID abrufen |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Die Programme der Gemeinde für einen Anbieter auflisten |
| POST | `/` | JWT | Lessons.Edit | Programme erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Ein neues Programm wird automatisch dem Anbieter der Gemeinde zugeordnet; eine `providerId` im Body wird ignoriert. 404, wenn eine bestehende `id`, die mit einem neuen Bild gesendet wird, nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein Programm löschen. 404, wenn es nicht zur Gemeinde gehört; 400 mit `{ errors }`, solange es noch Studien oder Dateien hat. Gibt `{ id }` zurück |

### Beispiel: Öffentliche Programme auflisten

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

## Studien

Basispfad: `/studies`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Alle Live-Studien auflisten |
| GET | `/public/:id` | Public | — | Eine Live-Studie anhand der ID abrufen |
| GET | `/public/ids?ids=` | Public | — | Live-Studien für kommagetrennte IDs. `ids` ist erforderlich |
| GET | `/public/program/:programId` | Public | — | Live-Studien eines Programms, sortiert nach `sort`. Jede Zeile hat eine `lessonCount`, die jede Lektion der Studie zählt, live oder nicht |
| GET | `/public/programs?ids=` | Public | — | Live-Studien für kommagetrennte Programm-IDs, sortiert nach `sort`. Gibt `[]` zurück, wenn `ids` fehlt |
| GET | `/public/slug/:programId/:slug` | Public | — | Eine Live-Studie anhand von Programm-ID und Slug abrufen. Gibt `{}` zurück, wenn keine passt |
| GET | `/` | JWT | Lessons.Edit | Die Studien der Gemeinde auflisten, sortiert nach `sort` |
| GET | `/:id` | JWT | — | Eine der Studien der Gemeinde anhand der ID abrufen |
| GET | `/program/:programId` | JWT | Lessons.Edit | Die Studien der Gemeinde in einem Programm, live oder nicht, sortiert nach `sort` |
| POST | `/` | JWT | Lessons.Edit | Studien erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404, wenn `programId` oder eine bestehende `id`, die mit einem neuen Bild gesendet wird, nicht zur Gemeinde gehört. `programId` wird nur beim Anlegen gespeichert; eine Aktualisierung verschiebt eine Studie nicht |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Studie löschen. 404, wenn sie nicht zur Gemeinde gehört; 400 mit `{ errors }`, solange sie noch Lektionen oder Dateien hat. Gibt `{ id }` zurück |

## Studienkategorien

Basispfad: `/studyCategories`

Kategorie-Zeilen gruppieren die Studien eines Programms unter benannten Überschriften. Jede Zeile ist `{ id, programId, studyId, categoryName, sort }`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | Alle Kategorie-Zeilen eines Programms, sortiert nach `sort`. Es wird kein `live`-Filter angewendet |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | Die verschiedenen Kategorienamen, die in einem Programm verwendet werden, als sortiertes Array von Zeichenketten |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Die Zeilen einer Kategorie in einem Programm, sortiert nach `sort` |
| POST | `/` | JWT | Lessons.Edit | Kategorie-Zeilen erstellen oder aktualisieren (Stapel). Jede `programId` und `studyId` muss zur Gemeinde gehören, sonst 404. Nach dem Speichern wird die Kategorie des ersten Elements ab 0 in ihrer aktuellen Reihenfolge neu nummeriert |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Kategorie-Zeile löschen. 404, wenn sie nicht existiert oder ihr Programm nicht zur Gemeinde gehört |

## Lektionen

Basispfad: `/lessons`

„Erweiterte Lektionsdaten“ bedeutet unten `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, wobei jedes Venue seine `sections` trägt, jeder Abschnitt seine `roles` und jede Rolle ihre `actions`; Bundles und Add-ons tragen ihre `file`, und Ressourcen tragen ihre `variants` und `assets` mit Dateien.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | Der Katalog als verschachteltes JSON: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Lektionsnamen sind `name: title`; Lektionen tragen außerdem `bottomLine`, `verse`, `parentQuestion` und `parentNote`, und die `apiUrl` jedes Venues ist die absolute URL seines `/venues/public/feed/:id`. Studien und Lektionen sind nur live. Ohne `providerId` sind die Programme die Live-Programme mit einem Live-Anbieter; mit `providerId` wird jedes Programm dieses Anbieters zurückgegeben, und das `live`-Flag des Programms wird nicht geprüft |
| GET | `/public/actionTree?providerId=` | Public | — | Derselbe Baum, bis zu den Aktionen heruntergebrochen: Programme, Studien, Lektionen, Venues, Abschnitte, dann `actions` als `{ id, name, actionType, roleName }` (`name` sind die ersten 50 Zeichen des Inhalts der Aktion). Zweige ohne Aktionen werden weggelassen. `providerId` verhält sich wie bei `/public/tree` |
| GET | `/public/:id` | Public | — | Erweiterte Lektionsdaten für eine Live-Lektion. 404, wenn die Lektion oder ihre Studie nicht live ist |
| GET | `/public/ids?ids=` | Public | — | Live-Lektionen für kommagetrennte IDs. `ids` ist erforderlich |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Erweiterte Lektionsdaten, gefunden über die drei Slugs. Gibt `{}` zurück, wenn Programm, Studie oder Lektion fehlt oder nicht live ist |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | Dieselbe Suche, zurückgegeben als `{ venues }` mit jedem Venue im Feed-Format (siehe `/venues/public/feed/:id`). Abgelaufene Video-Links werden vorher erneuert. Gibt `{}` zurück, wenn nichts Live-Passendes gefunden wird |
| GET | `/public/studies?ids=` | Public | — | Live-Lektionen für kommagetrennte Studien-IDs, sortiert nach `sort`. Gibt `[]` zurück, wenn `ids` fehlt |
| GET | `/public/study/:studyId` | Public | — | Live-Lektionen einer Studie, sortiert nach `sort` |
| GET | `/` | JWT | Lessons.Edit | Die Lektionen der Gemeinde auflisten, sortiert nach `sort` |
| GET | `/:id` | JWT | — | Eine der Lektionen der Gemeinde anhand der ID abrufen |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Die Lektionen der Gemeinde in einer Studie, live oder nicht, sortiert nach `sort` |
| POST | `/` | JWT | Lessons.Edit | Lektionen erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404, wenn `studyId` oder eine bestehende `id`, die mit einem neuen Bild gesendet wird, nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Lektion löschen. 404, wenn sie nicht zur Gemeinde gehört; 400 mit `{ errors }`, solange sie noch Dateien hat. Gibt `{ id }` zurück |

### Beispiel: Öffentlichen Katalog laden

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

Basispfad: `/venues`

Venues tragen die beiden Formate, die Player verwenden. Der **Feed** (`/public/feed/:id`) ist das vollständige Lehrskript mit Dateien. Die **Playlists** (`/playlist/:venueId`, `/playlistNew/:venueId`) enthalten nur, was auf dem Bildschirm abgespielt wird: die `Play`- und `Add-on`-Aktionen, in Reihenfolge.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Ein Venue mit seinen `sections`, jede mit `roles`, jede mit `actions`. 404, wenn das Venue nicht existiert. Das `live`-Flag der Lektion wird nicht geprüft |
| GET | `/public/lesson/:lessonId` | Public | — | Jedes Venue einer Lektion, sortiert nach `sort`, genauso verschachtelt. Das `live`-Flag der Lektion wird nicht geprüft |
| GET | `/public/feed/:id` | Public | — | Der Venue-Feed: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Jeder Abschnitt ist `{ id, name, sort, materials, actions }` und jede Aktion `{ id, actionType, content, sort, roleId, role, files }`. Aktionstypen werden kleingeschrieben, `Download`-Aktionen werden aus den Abschnitten weggelassen, und `Add-on`-Aktionen werden als `play` gemeldet. 404, wenn das Venue nicht existiert oder seine Lektion oder Studie nicht live ist |
| GET | `/public/actions/:id` | Public | — | Eine Zusammenfassung für Auswahlmenüs: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` sind die ersten 50 Zeichen des Inhalts der Aktion, `seconds` ist eine geschätzte Dauer, und Abschnitte ohne Aktionen werden weggelassen. 404, wenn das Venue nicht existiert |
| GET | `/public/planItems/:id` | Public | — | Das Venue als Ablaufpunkte eines Gottesdienstplans: `{ venueName, items }` mit einem `header`-Element, dessen `children` je ein `lessonSection`-Element pro Abschnitt sind, jeweils mit einer geschätzten `seconds`. 404, wenn das Venue nicht existiert |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` für kommagetrennte Venue-IDs. Gibt `[]` zurück, wenn `ids` fehlt |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Playlist, nach Abschnitt gruppiert: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` wählt 1080p-Videolinks (sonst 720p); `mode=web` liefert Videos als `provider:videoId`-Verweise statt Dateilinks. Schleifende Dateien und Dateien ohne bekannte Länge erhalten `seconds: 3600`. 404, wenn das Venue nicht existiert oder seine Lektion nicht live ist. Erfasst einen Playlist-Download für die Lektion, einmal pro IP-Adresse am Tag |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | Derselbe Inhalt im Folienformat: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, eine Nachricht pro abspielbarer Aktion. Gleiche Parameter, 404-Regeln und Download-Protokollierung wie bei `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Die Venues der Gemeinde auflisten, sortiert nach `sort` |
| GET | `/:id` | JWT | — | Eines der Venues der Gemeinde anhand der ID abrufen |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Die Venues der Gemeinde für eine Lektion, sortiert nach `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | Die verschiedenen Venue-Namen der Lektionen, die in einem Klassenzimmer der Gemeinde geplant sind, als sortiertes Array von Zeichenketten |
| GET | `/timeline?venueIds=` | JWT | — | Timeline-Karten für kommagetrennte Venue-IDs: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, wobei `slug` der Pfad `/program/study/lesson` der Lektion ist. Nicht auf die Gemeinde des Aufrufers beschränkt. Gibt `[]` zurück, wenn `venueIds` fehlt |
| POST | `/` | JWT | Lessons.Edit | Venues erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, lessonId, name, sort }`. 404, wenn `lessonId` nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein Venue zusammen mit seinen Abschnitten, deren Rollen und Aktionen löschen. Gibt `{}` zurück |

## Abschnitte

Basispfad: `/sections`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Abschnitte eines Venues, sortiert nach `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Abschnitte jedes Venues einer Lektion, sortiert nach `sort` |
| GET | `/public/feed/:id` | Public | — | Ein Abschnitt im Feed-Format: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, wobei `section` seine Aktionen und deren Dateien enthält. Gibt einen leeren Body zurück, wenn der Abschnitt nicht existiert. Schlägt mit `500` fehl, wenn die Lektion, Studie oder das Programm des Abschnitts nicht live ist |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Die Abschnitte der Gemeinde für ein Venue, sortiert nach `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Einen Abschnitt mit seinen Rollen und Aktionen in ein anderes Venue kopieren. Dies ist ein `GET`, der schreibt. 401 mit `{ errors }`, sofern nicht sowohl der Quellabschnitt als auch das Ziel-Venue zur Gemeinde gehören. Gibt `[]` zurück |
| POST | `/` | JWT | Lessons.Edit | Abschnitte erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, lessonId, venueId, name, sort, materials }`. 404, wenn `venueId` oder `lessonId` nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Einen Abschnitt zusammen mit seinen Rollen und deren Aktionen löschen. Gibt `{}` zurück |

## Rollen

Basispfad: `/roles`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Rollen jedes Abschnitts einer Lektion, sortiert nach `sort` |
| GET | `/:id` | Public | — | Eine Rolle anhand der ID abrufen. Diese Route ist anonym und nicht auf die Gemeinde beschränkt, obwohl ihr Pfad kein `public`-Segment hat |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Die Rollen der Gemeinde für einen Abschnitt, sortiert nach `sort` |
| POST | `/` | JWT | Lessons.Edit | Rollen erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, lessonId, sectionId, name, sort }`. 404, wenn `sectionId` oder `lessonId` nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Rolle löschen. Ihre Aktionen werden nicht mit gelöscht. Gibt `{}` zurück |

## Aktionen

Basispfad: `/actions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Jede Aktion einer Lektion, sortiert nach `sort` |
| GET | `/public/feed/:id` | Public | — | Eine Aktion im Feed-Format: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, wobei `action` seine abspielbaren `files` trägt. Gibt einen leeren Body zurück, wenn die Aktion, ihre Rolle oder ihr Abschnitt nicht existiert. Schlägt mit `500` fehl, wenn die Lektion, Studie oder das Programm nicht live ist |
| GET | `/:id` | JWT | — | Eine Aktion anhand der ID abrufen. 404, wenn sie nicht existiert oder zu einer anderen Gemeinde gehört |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Die Aktionen der Gemeinde für eine Rolle, sortiert nach `sort` |
| POST | `/` | JWT | Lessons.Edit | Aktionen erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404, wenn `roleId`, `lessonId`, `resourceId`, `assetId` oder `externalVideoId` nicht zur Gemeinde gehört. `addOnId` wird nicht geprüft, da Add-ons ein gemeinsamer Katalog sind |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Aktion löschen. Gibt `{}` zurück |

## Add-ons

Basispfad: `/addOns`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Jedes Add-on aller Gemeinden, sortiert nach `category` und dann `name`. Add-ons mit Video tragen außerdem dessen `seconds` |
| GET | `/public/:id` | Public | — | Ein Add-on mit seinem `video` (dem Datensatz des externen Videos), `seconds` und `file`, sofern vorhanden. Gibt einen leeren Body zurück, wenn das Add-on nicht existiert |
| GET | `/` | JWT | Lessons.Edit | Die Add-ons der Gemeinde auflisten, sortiert nach `category` und dann `name` |
| GET | `/:id` | JWT | — | Ein Add-on anhand der ID abrufen. Nicht auf die Gemeinde des Aufrufers beschränkt |
| POST | `/` | JWT | Lessons.Edit | Add-ons erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404, wenn eine bestehende `id`, die mit einem neuen Bild gesendet wird, nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein Add-on löschen. Gibt `{}` zurück |

## Jahrespläne

Basispfad: `/yearPlans`

Ein Jahresplan ist `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Jede Woche ist `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. Beim Lesen werden leere Werte von `programId`, `studyId`, `studyName`, `lessonName`, `venueId` und `venueName` aus der Lektion ergänzt. Ein leeres Venue wird aus den Venues der Lektion gewählt: das erste, dessen Name `venuePreference` entspricht (eine kommagetrennte Liste von Namen, zuerst als exakte, dann als Teiltreffer geprüft), andernfalls das erste Venue der Lektion.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Live-Jahrespläne mit ihren Wochen, sortiert nach `sort` und dann `name`. Namen werden nur aus Live-Lektionen und -Studien ergänzt |
| GET | `/public/:id` | Public | — | Ein Live-Jahresplan mit seinen Wochen. 404, wenn er nicht existiert oder nicht live ist |
| GET | `/` | JWT | Lessons.Edit | Die Jahrespläne der Gemeinde mit ihren Wochen, live oder nicht |
| GET | `/:id` | JWT | Lessons.Edit | Einer der Jahrespläne der Gemeinde mit seinen Wochen. 404, wenn er nicht zur Gemeinde gehört |
| POST | `/` | JWT | Lessons.Edit | Jahrespläne erstellen oder aktualisieren (Stapel). Enthält ein Element `weeks`, werden die bestehenden Wochen des Plans gelöscht und durch diese Liste ersetzt; `weeks` weglassen, um sie zu behalten. 404, wenn eine bestehende `id` nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Einen Jahresplan und seine Wochen löschen. Gibt `{}` zurück |

## Anbieter

Basispfad: `/providers`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Jeden Anbieter auflisten. Das `live`-Flag des Anbieters wird hier nicht angewendet |
| GET | `/public/:id` | Public | — | Einen Anbieter anhand der ID abrufen. Das `live`-Flag des Anbieters wird hier nicht angewendet |
| GET | `/stats` | Public | — | Bibliothekssummen: `{ providers, studies, lessons }`, gezählt über alle Anbieter, Live-Studien und Live-Lektionen |
| GET | `/` | JWT | — | Die Anbieter der Gemeinde auflisten |
| GET | `/:id` | JWT | — | Einen der Anbieter der Gemeinde anhand der ID abrufen |
| POST | `/` | JWT | Lessons.Edit | Anbieter erstellen oder aktualisieren (Stapel). Nur `name` wird gespeichert; `live` kann über diese Route nicht gesetzt werden |
| DELETE | `/:id` | JWT | Lessons.Edit | Einen Anbieter löschen. Gibt `{}` zurück |

## Suche

Basispfad: `/search`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | Ein flaches Array mit einem Suchdokument pro Live-Programm (mit Live-Anbieter), Live-Studie und Live-Lektion, zum Aufbau eines clientseitigen Suchindex. Jedes Dokument: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` ist `program`, `study` oder `lesson`, und `id` ist damit präfixiert (`lesson-...`). `categories` sind die Kategorienamen der Studie, mit Kommas verbunden |

## Bundles

Basispfad: `/bundles`

Ein Bundle ist an ein Inhaltselement (`contentType` plus `contentId`, etwa ein Programm, eine Studie oder eine Lektion) angehängt und wird als eine einzige ZIP-Datei ausgeliefert. Beim Speichern eines Bundles oder bei jeder Änderung darin wird es als `pendingUpdate` markiert; ein geplanter Job, der alle fünf Minuten läuft, baut die ZIP-Datei markierter Bundles neu. Die unten stehenden Warteschlangen-Routen erlauben einem Autor, diesen Job für die eigene Gemeinde zu prüfen und anzustoßen.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Eines der Bundles der Gemeinde anhand der ID abrufen |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Die Bundles der Gemeinde, die an das angegebene Programm oder die Studie angehängt sind, um zu wählen, wohin eine Ressource kommt. Beide Parameter werden gelesen; `studyId=` leer senden, um nur über das Programm abzugleichen |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Die Bundles der Gemeinde, die an ein Inhaltselement angehängt sind, sortiert nach `name` |
| GET | `/zip` | JWT | Lessons.Edit | Die ZIP-Datei für bis zu fünf markierte Bundles der Gemeinde jetzt neu bauen, statt auf den geplanten Job zu warten. Gibt `[]` zurück |
| GET | `/queue/health` | JWT | Lessons.Edit | Status der ZIP-Warteschlange für die Gemeinde: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` ist `WARNING`, wenn ein markiertes Bundle als hängend gilt (sein `dateModified` fehlt oder ist mehr als eine Stunde alt), `HIGH_LOAD`, wenn mehr als 10 markiert sind, sonst `HEALTHY`. Betrachtet bis zu 50 markierte Bundles |
| POST | `/` | JWT | Lessons.Edit | Bundles erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, contentType, contentId, name }`. Jedes gespeicherte Bundle wird zum Zippen markiert |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Eines der Bundles der Gemeinde zum Zippen markieren. Gibt `{ id, pendingUpdate: true }` zurück |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Das Flag `pendingUpdate` der hängenden Bundles der Gemeinde löschen (gleicher Test wie bei `/queue/health`, bis zu 100 auf einmal), ohne sie zu zippen. Gibt `{ clearedCount, clearedBundleIds, timestamp }` zurück |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein Bundle zusammen mit seinen Ressourcen, deren Varianten und Assets sowie den gespeicherten Dateien löschen. Gibt `{}` zurück |

## Ressourcen

Basispfad: `/resources`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Eine der Ressourcen der Gemeinde anhand der ID abrufen |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ressourcen in den Bundles der Gemeinde für ein Inhaltselement, sortiert nach `name` |
| POST | `/` | JWT | Lessons.Edit | Ressourcen erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, bundleId, name, category, loopVideo }`. 404, wenn `bundleId` nicht zur Gemeinde gehört. Wird eine Ressource in ein Bundle für anderen Inhalt verschoben, werden ihre gespeicherten Dateien mitverschoben, und die betroffenen Bundles werden zum Zippen markiert |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Ressource zusammen mit ihren Varianten, Assets und deren gespeicherten Dateien löschen und ihr Bundle zum Zippen markieren. Gibt `{}` zurück |

## Varianten

Basispfad: `/variants`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Eine der Varianten der Gemeinde anhand der ID abrufen |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Die Varianten der Gemeinde für jede Ressource eines Inhaltselements, sortiert nach `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Die Varianten der Gemeinde für eine Ressource, sortiert nach `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Wartung. Startet eine WEBM-Transkodierung für jede Ressource, in jeder Gemeinde, die eine MP4-Variante und noch keine `WEBM`-Variante hat. Gibt `{}` zurück |
| POST | `/` | JWT | Lessons.Edit | Varianten erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404, wenn `resourceId` nicht zur Gemeinde gehört. Markiert das Bundle zum Zippen und startet eine WEBM-Transkodierung, wenn die Ressource eine MP4 und keine `WEBM`-Variante hat |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Variante und ihre gespeicherte Datei löschen und das Bundle zum Zippen markieren. Gibt `{}` zurück |

## Assets

Basispfad: `/assets`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Eines der Assets der Gemeinde anhand der ID abrufen |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Die Assets der Gemeinde für jede Ressource eines Inhaltselements, sortiert nach `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Die Assets der Gemeinde für eine Ressource, sortiert nach `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Die Assets der Gemeinde für kommagetrennte Ressourcen-IDs, sortiert nach `sort`. `resourceIds` ist erforderlich |
| POST | `/` | JWT | Lessons.Edit | Assets erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, resourceId, fileId, name, sort }`. 404, wenn `resourceId` nicht zur Gemeinde gehört. Markiert das Bundle zum Zippen |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein Asset und seine gespeicherte Datei löschen und das Bundle zum Zippen markieren. Gibt `{}` zurück |

## Dateien

Basispfad: `/files`

Ein Dateieintrag ist `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` ist die URL der Datei und wird vom Server gesetzt. Es gibt zwei Wege, eine Datei hinzuzufügen: ihren Inhalt direkt an `POST /` senden, oder ein Upload-Ziel über eine der `postUrl`-Routen anfordern, direkt in den Speicher hochladen und dann den Eintrag mit `POST /` ohne `fileContents` senden.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Die Dateieinträge der Gemeinde auflisten |
| GET | `/:id` | JWT | — | Einen der Dateieinträge der Gemeinde anhand der ID abrufen |
| GET | `/cleanup` | JWT | Lessons.Edit | Wartung. Löscht die Dateieinträge der Gemeinde, auf die kein Bundle, Asset oder keine Variante mehr zeigt, und entfernt dann gespeicherte Objekte in den Dateiordnern der Gemeinde, auf die kein verbleibender Eintrag zeigt. Gibt `{ paths }` zurück, die entfernten Speicherpfade |
| POST | `/` | JWT | Lessons.Edit | Dateieinträge erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Mit `resourceId` wird die Datei unter dieser Ressource abgelegt; andernfalls unter `contentType` und `contentId`, die Inhalte der Gemeinde benennen müssen (`program`, `study`, `lesson` oder `addOn`), sonst gibt der Aufruf 401 zurück. `fileContents` ist eine optionale base64-Daten-URL, die in den Speicher geschrieben wird |
| POST | `/postUrl` | JWT | Lessons.Edit | Ein vorsigniertes Upload-Ziel für eine Datei abrufen, die zu einer Ressource gehört. Body: `{ resourceId, fileName }`. Gibt `{ url, fields, key }` zurück, gültig eine Stunde, oder `{}`, wenn der Dienst Dateien auf der lokalen Festplatte speichert |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Dasselbe für eine Datei, die direkt an ein Inhaltselement angehängt ist. Body: `{ fileName }`. 401, wenn der Inhalt nicht zur Gemeinde gehört |
| DELETE | `/:id` | JWT | Lessons.Edit | Einen Dateieintrag löschen. Das gespeicherte Objekt wird durch diese Route nicht entfernt. Gibt `{}` zurück |

## Externe Videos

Basispfad: `/externalVideos`

Ein externes Video ist `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Die Abspiel- und Download-Links stammen vom Video-Anbieter und laufen ab, daher erneuern die öffentlichen Routen sie, wenn `downloadsExpire` verstrichen ist.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Ein externes Video anhand der ID abrufen, mit erneuerten Links. 404, wenn es nicht existiert |
| GET | `/download/:id` | Public | — | Weiterleitung zum 1080p-Download-Link des Videos, oder zu seinem 720p-Link, wenn es keinen 1080p-Link gibt. 404, wenn das Video nicht existiert oder keinen der beiden Links hat. Feeds verwenden diese URL für Video-Downloads |
| GET | `/:id` | JWT | Lessons.Edit | Eines der externen Videos der Gemeinde anhand der ID abrufen |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Die externen Videos der Gemeinde für ein Inhaltselement, sortiert nach `name` |
| POST | `/` | JWT | Lessons.Edit | Externe Videos erstellen oder aktualisieren (Stapel). `contentType` und `contentId` müssen Inhalte der Gemeinde benennen (`program`, `study`, `lesson` oder `addOn`), sonst 404. Ist `videoId` gesetzt, werden Dauer, Abspiel- und Download-Links sowie das Vorschaubild vom Video-Anbieter geladen und überschreiben die gesendeten Werte |
| DELETE | `/:id` | JWT | Lessons.Edit | Ein externes Video löschen. Gibt `{}` zurück |

## Add-on-Playlists

Basispfad: `/addOnPlaylists`

Eine benannte Liste von Add-ons: `{ id, providerId, name }`. Der Quellcode kennzeichnet diese Routen sowie die Routen der Playlist-Einträge unten als derzeit nicht verwendet.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Add-on-Playlist anhand der ID abrufen. Nicht auf die Gemeinde des Aufrufers beschränkt |
| POST | `/` | JWT | Lessons.Edit | Add-on-Playlists erstellen oder aktualisieren (Stapel) |
| DELETE | `/:id` | JWT | Lessons.Edit | Eine Add-on-Playlist löschen. Gibt `{}` zurück |

## Add-on-Playlist-Einträge

Basispfad: `/addOnPlaylistItems`

Der Platz eines Add-ons in einer Playlist: `{ id, playlistId, addOnId, sort }`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen Add-on-Playlist-Eintrag anhand der ID abrufen. Nicht auf die Gemeinde des Aufrufers beschränkt |
| POST | `/` | JWT | Lessons.Edit | Add-on-Playlist-Einträge erstellen oder aktualisieren (Stapel) |
| DELETE | `/:id` | JWT | Lessons.Edit | Einen Add-on-Playlist-Eintrag löschen. Gibt `{}` zurück |

## Downloads

Basispfad: `/downloads`

Das Download-Protokoll hinter den Veröffentlichungsstatistiken. Die Playlist-Routen schreiben ebenfalls hinein.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Downloads erfassen (Stapel). Jedes Element: `{ lessonId, fileId, fileName }`. Ein Token ist optional: Wird eines gesendet, werden Gemeinde und Benutzer daraus übernommen; andernfalls wird der Download ohne Gemeinde oder Benutzer erfasst. IP-Adresse und Datum setzt der Server. Gibt es eine Gemeinde, werden deren Download-Summen außerdem an die Marketingsysteme übermittelt, mit denen der Dienst konfiguriert ist |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | Die verschiedenen Gemeinden, die im Datumsbereich aus einem Programm heruntergeladen haben, als `[{ churchId }]`. 401 mit `{ errors }`, wenn das Programm nicht zur Gemeinde des Aufrufers gehört. Beide Daten sind erforderlich, und `endDate` ist einschließlich |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Download-Zahlen nach Standort für ein Programm: `[{ lat, lon, city, state, country, totalDownloads }]`. Gezählt werden nur Downloads, deren IP-Adresse geolokalisiert wurde. Gleiche Zugriffsregel und Datumsparameter |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Downloads pro Studie für ein Programm: `[{ id, studyName, downloadCount }]`, wobei `downloadCount` die Anzahl verschiedener IP-Adressen ist. Gleiche Zugriffsregel und Datumsparameter |

## Klassenzimmer

Basispfad: `/classrooms`

Ein Klassenzimmer ist `{ id, name, recentGroupId, upcomingGroupId }`. Die beiden Gruppen-IDs sind Gruppen-IDs der Haupt-API; `GET /person` gleicht sie mit den Gruppen des Aufrufers ab.

„Aktueller Zeitplan“ bedeutet unten den frühesten Zeitplan des Klassenzimmers, der nach einem Tag vor `date` datiert ist, also die heutige oder die nächste anstehende Lektion. `date` ist standardmäßig die aktuelle Zeit mit einem festen UTC-6-Offset.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | Ein Klassenzimmer anhand der ID abrufen. Diese Route ist anonym und nicht auf die Gemeinde beschränkt, obwohl ihr Pfad kein `public`-Segment hat |
| GET | `/public/church/:churchId` | Public | — | Die Klassenzimmer einer Gemeinde, sortiert nach `name` |
| GET | `/public/tree/:churchId` | Public | — | Die Klassenzimmer einer Gemeinde als Player-Menü: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Jede `apiUrl` ist die Produktions-URL von `/playlistNew/:classroomId` dieses Klassenzimmers |
| GET | `/player/:churchId?classrooms=` | Public | — | Dasselbe Menü ohne `description`, optional auf die kommagetrennten Klassenzimmer-IDs in `classrooms` begrenzt |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | Die Playlist für den aktuellen Zeitplan des Klassenzimmers, im Abschnittsformat von `/venues/playlist/:venueId` (Dateien haben kein `thumbnail`), mit den Anpassungen der planenden Gemeinde angewendet (entfernte Elemente weggelassen, eigene Reihenfolge verwendet). Ein Zeitplan, der auf einen externen Anbieter zeigt, wird stattdessen aus dem Feed dieses Anbieters aufgebaut. `resolution=1080` wählt 1080p-Videolinks. 404 mit `{ error }`, wenn nichts geplant ist. Erfasst einen Playlist-Download für die Gemeinde, einmal pro IP-Adresse am Tag |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Dasselbe im Folienformat von `/venues/playlistNew/:venueId`. 404 mit `{ error }`, wenn nichts geplant ist. Diese Route behandelt keine Zeitpläne, die auf einen externen Anbieter zeigen: Die Venue-Suche schlägt mit `500` fehl |
| GET | `/` | JWT | — | Die Klassenzimmer der Gemeinde auflisten, sortiert nach `name` |
| GET | `/person` | JWT | — | Die Klassenzimmer der Gemeinde, deren `recentGroupId` oder `upcomingGroupId` eine der Gruppen des Aufrufers ist (aus dem Token übernommen). Gibt `[]` zurück, wenn der Aufrufer in keiner Gruppe ist |
| POST | `/` | JWT | Schedules.Edit | Klassenzimmer erstellen oder aktualisieren (Stapel) |
| DELETE | `/:id` | JWT | Schedules.Edit | Ein Klassenzimmer löschen. Seine Zeitpläne werden nicht mit gelöscht. Gibt `{}` zurück |

## Zeitpläne

Basispfad: `/schedules`

Ein Zeitplan ist `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` wird als Datum ohne Uhrzeit gespeichert. Bei einer Lektion eines externen Anbieters enthalten `externalProviderId`, `programId`, `studyId`, `lessonId` und `venueId` die IDs dieses Anbieters.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Jeder Zeitplan eines Klassenzimmers, sortiert nach `scheduledDate` |
| GET | `/:id` | JWT | — | Einen Zeitplan anhand der ID abrufen. 404, wenn er nicht existiert oder zu einer anderen Gemeinde gehört |
| GET | `/classroom/:classroomId` | JWT | — | Die Zeitpläne der Gemeinde für ein Klassenzimmer, sortiert nach `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Zeitpläne erstellen oder aktualisieren (Stapel). 404, wenn eine `classroomId` nicht eines der Klassenzimmer der Gemeinde ist. `venueId` wird nicht geprüft, da Klassenzimmer Lektionen anderer Gemeinden planen |
| DELETE | `/:id` | JWT | Schedules.Edit | Einen Zeitplan löschen. Gibt `{}` zurück |

## Anpassungen

Basispfad: `/customizations`

Eine Anpassung ist `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` ist die ID eines Abschnitts, einer Rolle oder einer Aktion im Venue. Die Playlist-Routen lesen zwei `action`-Werte: `remove` entfernt dieses Element, und `sort` verwendet `actionContent` als seine Sortierzahl anstelle der des Herausgebers.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | Die Anpassungen einer Gemeinde für ein Venue. Mit `classroomId` nur die Zeilen ohne Klassenzimmer plus die Zeilen für dieses Klassenzimmer |
| GET | `/:id` | JWT | — | Eine der Anpassungen der Gemeinde anhand der ID abrufen |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Die Anpassungen der Gemeinde für ein Venue, mit demselben optionalen Filter `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Anpassungen erstellen oder aktualisieren (Stapel) |
| DELETE | `/:id` | JWT | Schedules.Edit | Eine Anpassung löschen. Gibt `{}` zurück |

## Externe Anbieter

Basispfad: `/externalProviders`

Ein externer Anbieter ist `{ id, name, apiUrl }`: ein Lektionskatalog eines Dritten, den eine Gemeinde registriert hat. `apiUrl` muss einen Katalog im Format von `GET /lessons/public/tree` (Programme, Studien, Lektionen, Venues) liefern, und die eigene `apiUrl` jedes Venues muss einen Venue-Feed im Format von `GET /venues/public/feed/:id` liefern. Die öffentlichen Routen unten rufen diese URLs im Auftrag des Aufrufers ab. Anbieter-URLs müssen `https` mit einem öffentlichen Hostnamen sein (keine IP-Adressen oder privaten Hosts), ein Venue-Feed muss auf dem eigenen Host des Anbieters liegen (oder auf `lessons.church`), Weiterleitungen werden nicht gefolgt, und jeder Abruf läuft nach 10 Sekunden ab. Eine unbekannte Anbieter-ID, ein fehlgeschlagener Abruf oder ein Venue, das nicht im Katalog steht, ergibt `500`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | Der Katalog des Anbieters, von seiner `apiUrl` abgerufen und unverändert zurückgegeben |
| GET | `/:id/venue/:venueId` | Public | — | Der Feed für ein Venue, gefunden über die ID irgendwo im Katalog. `bottomLine`, `verse`, `parentQuestion` und `parentNote` werden aus der Lektion des Katalogs ergänzt, wenn der Feed sie leer lässt |
| GET | `/:id/venue/:venueId/actions` | Public | — | Dieses Venue als Aktionszusammenfassung, in der Form von `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Dieses Venue als Ablaufpunkte eines Gottesdienstplans, in der Form von `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Dieses Venue als Playlist: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Es werden nur `play`-Aktionen aufgenommen. Das Venue wird gefunden, indem die vier IDs durch den Katalog verfolgt werden |
| GET | `/` | JWT | — | Die externen Anbieter der Gemeinde auflisten |
| GET | `/:id` | JWT | — | Einen der externen Anbieter der Gemeinde anhand der ID abrufen |
| POST | `/` | JWT | Schedules.Edit | Externe Anbieter erstellen oder aktualisieren (Stapel). Jedes Element: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Einen externen Anbieter löschen. Gibt `{}` zurück |

## Intern und Wartung

Diese Routen dienen dem Betrieb, nicht den Client-Apps. Keine von ihnen ist durch ein gemeinsames Geheimnis geschützt, daher sind die Spalten **Auth** und **Berechtigung** der gesamte Schutz. Wartungsrouten, die zu einer Ressource gehören, sind bei dieser aufgeführt: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` und `GET /variants/createWebms`.

### Health

Basispfad: `/`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Dienst-Banner: `{ name, version, status, timestamp }`. Berührt die Datenbank nicht |
| GET | `/favicon.ico` | Public | — | Antwortet immer mit `204` ohne Body |
| GET | `/health` | Public | — | Gesundheitsprüfung. Führt eine triviale Datenbankabfrage aus und gibt `{ status, environment, modules: { loaded }, timestamp }` zurück. Der HTTP-Status ist immer `200`; `status` ist `healthy`, wenn die Abfrage funktioniert, und `degraded`, wenn nicht. Daher den Body lesen, nicht den Statuscode |

### Transcode-Pingback

Basispfad: `/pingback`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Tut nichts. Der Handler ist leer: Er nimmt jeden Body an, führt keine Arbeit aus und gibt keine Daten zurück. Ergebnisse von Video-Transkodierungen erreichen den Dienst als Benachrichtigungsereignisse, die eine separate Hintergrundfunktion verarbeitet, nicht über diese Route |

### IP-Details

Basispfad: `/ipDetails`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Führt die IP-Geolokalisierungs-Nachpflege auf Abruf aus. Sucht bis zu 10 Download-IP-Adressen ohne Standort über einen externen Geolokalisierungsdienst nach und speichert Stadt, Region, Land, Koordinaten und ISP, über die `GET /downloads/:programId/geo` berichtet. Arbeitet über alle Gemeinden, nimmt keinen Body und tut nichts, wenn kein Geolokalisierungsschlüssel konfiguriert ist. Gibt `{}` zurück |

### Temp

Basispfad: `/temp`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | Ein abgeflachter Venue-Export in einem Controller, den die Quelle `TempController` nennt: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. `Download`-Aktionen werden weggelassen, und nur `Play`-Aktionen tragen `files`. Es gibt keine Behandlung für „nicht gefunden“: Ein unbekanntes Venue oder eines, dessen Lektion, Studie oder Programm nicht live ist, schlägt mit `500` fehl. `/venues/public/feed/:id` deckt dasselbe ab und antwortet stattdessen mit 404 |

## Verwandte Seiten

- [Endpoint-Referenz](./index.md) — Anfrage-Konventionen und die Module der Haupt-API
- [Authentifizierung & Berechtigungen](./authentication.md) — Anmeldeablauf und das JWT, das dieser Dienst akzeptiert
- [MCP-Server](../mcp.md) — Wie `/lessons/...`-Pfade an diesen Dienst weitergeleitet werden
- [LessonsApp](../../web-apps/lessons-app.md) — Die Lessons.church-Web-App, die diese Routen aufruft
