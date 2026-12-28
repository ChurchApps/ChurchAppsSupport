---
title: "Inhalts-Endpunkte"
description: "Endpunkt-Referenz der ChurchApps-Content-API: Webseiten, Blogbeiträge, Predigten, Veranstaltungen, Anmeldungen und Raum- sowie Ressourcenbuchungen, Dateien, Speicher, Bibelabfragen und Lieder."
---

# Inhalts-Endpunkte

<div class="article-intro">

Das Inhaltsmodul verwaltet Website-Seiten, Abschnitte, Elemente, Blöcke, Blogbeiträge, Weiterleitungen, Predigten, Wiedergabelisten, Streaming-Dienste, Veranstaltungen, Anmeldungen zu Veranstaltungen und deren Zahlungen, Raum- und Ressourcenbuchungen mit ihrem Genehmigungsablauf, kuratierte Kalender, Dateien, Speicheranbieter, die eigenen Speicher mitbringen, Galerien, Bibelübersetzungen und Bibelvers-Suchen, Lieder, Arrangements, globale Stile, Stockfotos und Einstellungen. Es ist das größte Modul der API und treibt das CMS, Medien- und Streaming-Funktionen, Kalender und Veranstaltungsanmeldungen, die Gottesdienstplanung und die Bibelfunktionen in allen ChurchApps-Anwendungen an.

</div>

**Basispfad:** `/content`

## Seiten

Basispfad: `/content/pages`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Vollständigen Seitenbaum (Abschnitte, Elemente, Blöcke) anhand von URL oder ID laden. Entfernt interne IDs, wenn über die URL abgerufen wird. URL-basierte Abrufe erzwingen `pages.visibility` — eine eingeschränkte Seite gibt `{ restricted: true, visibility }` zurück, sofern das (optionale) JWT die Sperre nicht erfüllt |
| GET | `/public/:churchId` | Public | — | Öffentliche Seiten auflisten (`url`, `title`, `metaDescription`); nur `visibility = everyone` |
| GET | `/:id` | JWT | — | Eine Seite anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Seiten der Kirche auflisten |
| POST | `/duplicate/:id` | JWT | Content.Edit | Eine Seite mit allen Abschnitten und Elementen duplizieren |
| POST | `/temp/ai` | JWT | Content.Edit | Eine KI-generierte Seite speichern (Seite, Abschnitte und Elemente in einem Aufruf) |
| POST | `/importTree` | JWT | Content.Edit | Eine Seite aus einem verschachtelten Baum erstellen (`title`, `url`, `sections[].elements[]…`). Wird immer unter der Kirche des Aufrufers eingefügt; IDs im Body werden ignoriert. Zeilen müssen ihre `column`-Untereinträge enthalten. Maximal 30 Abschnitte / 500 Elemente |
| POST | `/` | JWT | Content.Edit | Seiten erstellen oder aktualisieren (Stapelverarbeitung) |
| POST | `/:id/publish` | JWT | Content.Edit | Eine Seite veröffentlichen: speichert eine Momentaufnahme ihrer aktuellen Abschnitte und Elemente. Öffentliche Baumabrufe liefern danach diese Momentaufnahme aus, während Redakteure weiterhin die Arbeitskopie sehen. Gibt `{ publishedAt }` zurück. `404`, wenn die Seite nicht existiert |
| POST | `/:id/discard` | JWT | Content.Edit | Unveröffentlichte Änderungen verwerfen: ersetzt die Arbeitsabschnitte und -elemente der Seite durch die veröffentlichte Momentaufnahme. Gibt `{ success: true }` zurück. `400`, wenn die Seite keine veröffentlichte Version hat |
| DELETE | `/:id` | JWT | Content.Edit | Eine Seite löschen |
| DELETE | `/:id/published` | JWT | Content.Edit | Die veröffentlichte Momentaufnahme einer Seite entfernen (löscht `publishedAt`), sodass öffentliche Baumabrufe wieder die Arbeitskopie ausliefern |

### Beispiel: Seitenbaum laden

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

## Abschnitte

Basispfad: `/content/sections`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen Abschnitt anhand der ID abrufen |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Einen Abschnitt duplizieren oder in einen wiederverwendbaren Block umwandeln |
| POST | `/` | JWT | Content.Edit | Abschnitte erstellen oder aktualisieren (Stapelverarbeitung). Aktualisiert die Sortierreihenfolge automatisch |
| POST | `/tree` | JWT | Content.Edit | Einen Abschnitt mit seinem vollständigen verschachtelten Elementbaum in einem Aufruf erstellen. Body: `{ section }`, wobei `section` eine `pageId` oder `blockId` und verschachtelte `elements[]` enthält. Neue Zeilen werden immer unter der Kirche des Aufrufers eingefügt; IDs im Body werden ignoriert. Gibt den gespeicherten Abschnitt zurück und aktualisiert die Sortierreihenfolge automatisch. `400` mit `errors[]`, wenn `pageId` und `blockId` beide fehlen, ein Wert `answersJSON`, `stylesJSON` oder `animationsJSON` kein gültiges JSON ist oder die Antworten eines Elements die Validierung nicht bestehen |
| DELETE | `/:id` | JWT | Content.Edit | Einen Abschnitt löschen (aktualisiert die Sortierreihenfolge automatisch) |

## Elemente

Basispfad: `/content/elements`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Ein Element anhand der ID abrufen |
| POST | `/duplicate/:id` | JWT | Content.Edit | Ein Element mit allen untergeordneten Elementen duplizieren |
| POST | `/` | JWT | Content.Edit | Elemente erstellen oder aktualisieren (Stapelverarbeitung). Verwaltet Zeilenspalten und Karussell-Folien automatisch |
| DELETE | `/:id` | JWT | Content.Edit | Ein Element löschen |

## Blöcke

Basispfad: `/content/blocks`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen Block anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Blöcke auflisten |
| GET | `/:churchId/tree/:id` | Public | — | Vollständigen Blockbaum mit Abschnitten und Elementen laden |
| GET | `/blockType/:blockType` | JWT | — | Blöcke nach Typ laden (z. B. footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Fußzeilen-Blockbaum einer Kirche laden |
| POST | `/` | JWT | Content.Edit | Blöcke erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Content.Edit | Einen Block löschen |

## Links

Basispfad: `/content/links`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Einen Link anhand der ID abrufen. Ein Link der Kategorie `personLink` (ein Link im Datensatz einer Person) gibt ohne People.View `401` zurück |
| GET | `/` | JWT | — (People.View for person links) | Alle Links auflisten. Optionaler Filter `?category=`. Personenlinks werden ausgelassen, sofern nicht `?category=personLink&linkData=` (die Personen-ID) angefordert wird; dafür ist People.View nötig |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Links nach Sichtbarkeit gefiltert laden (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Links einer Kirche nach Kategorie laden (öffentlich) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Links erstellen oder aktualisieren (Stapelverarbeitung). Sortiert automatisch nach Kategorie. Ein Stapel mit Links der Kategorie `personLink` benötigt stattdessen People.Edit, und jeder Link muss `linkData` (die Personen-ID) enthalten. Personenlinks können nicht mit anderen Links in einem Stapel gemischt werden, und ein bestehender Link kann nicht in die Kategorie `personLink` hinein- oder herausverschoben werden (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Einen Link löschen |

## Globale Stile

Basispfad: `/content/globalStyles`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/church/:churchId` | Public | — | Globale Stile einer Kirche laden (gibt Standardwerte zurück, wenn keine gesetzt sind) |
| GET | `/:id` | JWT | — | Einen Datensatz globaler Stile anhand der ID abrufen |
| GET | `/` | JWT | — | Globale Stile der authentifizierten Kirche laden |
| POST | `/` | JWT | Content.Edit | Globale Stile erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Content.Edit | Globale Stile löschen |

## Seitenverlauf

Basispfad: `/content/pageHistory`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | Verlaufseinträge einer Seite auflisten |
| GET | `/block/:blockId` | JWT | Content.Edit | Verlaufseinträge eines Blocks auflisten |
| GET | `/:id` | JWT | Content.Edit | Einen Verlaufseintrag anhand der ID abrufen |
| POST | `/` | JWT | Content.Edit | Einen Snapshot einer Seite bzw. eines Blocks speichern. Entfernt regelmäßig Einträge, die älter als 30 Tage sind |
| POST | `/restore/:id` | JWT | Content.Edit | Eine Seite bzw. einen Block aus einem Verlaufs-Snapshot wiederherstellen (löscht den aktuellen Inhalt und erstellt ihn aus dem Snapshot neu) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Aus einem eingebetteten Snapshot-Objekt wiederherstellen. Body: `{ pageId, blockId, snapshot }` |

## Beiträge (Blog)

Basispfad: `/content/posts`

Blogbeiträge sind eigenständige Datensätze: `title`, `slug` (pro Kirche eindeutig), `excerpt`, `content` (Markdown-Text), `authorId`, `photoUrl`, `publishDate`, `category` und `tags`. `category` wird beim Speichern eines Beitrags gekürzt. Ein Beitrag ist veröffentlicht, sobald `publishDate` gesetzt und in der Vergangenheit ist. Lese-Endpunkte ergänzen jeden Beitrag um `authorName`, das aus `authorId` ermittelt wird. Siehe [Architektur des Website-Builders](../../architecture/website-builder.md#blog).

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | Veröffentlichte Beiträge seitenweise auflisten (maximal 50 pro Seite). Wiederholen Sie `category` (`?category=A&category=B`, bis zu 50), um Beiträge aus einer der aufgeführten Kategorien zurückzugeben; der Abgleich ignoriert führende und nachgestellte Leerzeichen |
| GET | `/public/:churchId/categories` | Public | — | Verschiedene Kategorien veröffentlichter Beiträge, gekürzt und alphabetisch sortiert |
| GET | `/public/:churchId/slug/:slug` | Public | — | Einen veröffentlichten Beitrag anhand des Slugs abrufen |
| GET | `/rss/:churchId?siteUrl=` | Public | — | RSS-2.0-Feed veröffentlichter Beiträge (Links werden als `{siteUrl}/blog/{slug}` erstellt) |
| GET | `/:id` | JWT | — | Einen Beitrag anhand der ID abrufen. Gibt `null` für einen Entwurf oder geplanten Beitrag zurück, sofern der Aufrufer nicht Content.Edit hat |
| GET | `/` | JWT | — | Alle Beiträge der Kirche auflisten. Aufrufer ohne Content.Edit erhalten nur veröffentlichte Beiträge, die sie lesen dürfen |
| POST | `/` | JWT | Content.Edit | Beiträge erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Einen Beitrag löschen |

## Weiterleitungen

Basispfad: `/content/redirects`

URL-Weiterleitungen pro Kirche (`fromPath` → `toPath`), maximal 200 pro Kirche. Pfade werden normalisiert (Kleinschreibung, führender Schrägstrich, kein abschließender Schrägstrich), und `fromPath` ist pro Kirche eindeutig. B1App löst diese bei Anfragen auf, die sonst einen 404-Fehler erzeugen würden, und sendet eine HTTP-308-Antwort.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?path=` | Public | — | Einen Pfad auflösen (oder alle Weiterleitungen auflisten, wenn `path` weggelassen wird) |
| GET | `/:id` | JWT | — | Eine Weiterleitung anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Weiterleitungen der Kirche auflisten |
| POST | `/` | JWT | Content.Edit | Weiterleitungen erstellen oder aktualisieren. Lehnt `fromPath = toPath` ab und erzwingt die Obergrenze von 200 Zeilen |
| DELETE | `/:id` | JWT | Content.Edit | Eine Weiterleitung löschen |

## Predigten

Basispfad: `/content/sermons`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Eine Beispielstruktur einer FreeShow-Wiedergabeliste abrufen |
| GET | `/public/tvWrapper/:churchId` | JWT | — | TV-App-Wrapper mit Quellen für Predigt, Lektion und FreeShow abrufen |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Eine einzelne Predigt als TV-Feed-Wiedergabeliste abrufen |
| GET | `/public/tvFeed/:churchId` | Public | — | Alle öffentlichen Wiedergabelisten/Predigten als TV-Feed abrufen |
| GET | `/public/:churchId` | Public | — | Alle öffentlichen Predigten einer Kirche auflisten |
| GET | `/public/download/:churchId/:sermonId` | Public | — | `302`-Weiterleitung zur Mediendatei einer veröffentlichten Predigt: ihre `audioUrl` oder ihre `videoUrl`, wenn diese direkt auf eine Datei `.mp3`, `.m4a` oder `.mp4` zeigt. Eine Datei, die in den Predigtdateien der Kirche auf dem S3-Speicher der Plattform hochgeladen wurde, erhält einen kurzlebigen signierten Link, der unter dem Predigttitel heruntergeladen wird. `404`, wenn die Predigt fehlt, noch nicht veröffentlicht ist oder keine direkte Medien-URL hat |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Podcast-RSS-2.0-Feed (`application/rss+xml`, mit iTunes-Tags) der veröffentlichten Predigten der Kirche, die eine direkte Mediendatei haben (dieselbe Regel wie bei der Download-Route). Die Links der Einträge werden als `{siteUrl}/sermons/{id}` erstellt. Der Titel stammt aus der Einstellung `podcastTitle` (Name der Kirche, wenn nicht gesetzt), das Bild aus `podcastImage` (Logo der Kirche, wenn nicht gesetzt) |
| GET | `/timeline?sermonIds=` | JWT | — | Zeitleistendaten für Predigten laden |
| GET | `/lookup?videoType=&videoData=` | Public | — | Predigt-Metadaten von YouTube oder Vimeo nachschlagen |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | KI-generierte Vorschläge für Social-Media-Beiträge aus den Untertiteln einer Predigt erstellen |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | KI-generierte Lektionsgliederung aus einer URL erstellen |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Videos aus einem YouTube-Kanal importieren. HTML-Entitäten, die die YouTube-Suche-API in Titel und Beschreibungen einfügt (etwa `&amp;` und `&#39;`), werden dekodiert |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Videos aus einem Vimeo-Kanal importieren |
| GET | `/:id` | JWT | — | Eine Predigt anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Predigten auflisten |
| POST | `/` | JWT | StreamingServices.Edit | Predigten erstellen oder aktualisieren. Akzeptiert ein Array oder ein einzelnes Predigtobjekt (gibt immer ein Array zurück); ein leerer Body ergibt 400. Unterstützt den Upload von Miniaturbildern als Base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Eine Predigt löschen |

### Beispiel: Eine YouTube-Predigt nachschlagen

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

## Wiedergabelisten

Basispfad: `/content/playlists`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Wiedergabeliste anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Wiedergabelisten auflisten |
| GET | `/public/:churchId` | Public | — | Alle öffentlichen Wiedergabelisten einer Kirche auflisten |
| POST | `/` | JWT | StreamingServices.Edit | Wiedergabelisten erstellen oder aktualisieren (Stapelverarbeitung, unterstützt den Upload von Miniaturbildern als Base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Eine Wiedergabeliste löschen |

## Streaming-Dienste

Basispfad: `/content/streamingServices`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Verschlüsselte ID des Host-Chatraums für einen Dienst abrufen |
| GET | `/` | JWT | — | Alle Streaming-Dienste auflisten. Entfernt abgelaufene, nicht wiederkehrende Dienste automatisch und setzt wiederkehrende Dienste weiter |
| POST | `/` | JWT | StreamingServices.Edit | Streaming-Dienste erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Einen Streaming-Dienst löschen (entfernt außerdem gesperrte IP-Adressen) |

## Podcast-Feeds

Basispfad: `/content/podcast`

Liest einen Podcast-Feed eines Drittanbieters für das Podcast-Element der Website. Der eigene Predigt-Podcast-Feed der Kirche ist `GET /content/sermons/rss/:churchId`.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/feed?url=` | Public | — | Einen Podcast-RSS-Feed abrufen und als JSON zurückgeben: `{ title, description, image, link, author, episodes }`, wobei jede Episode als `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` zurückkommt (`duration` in Sekunden; die ersten 200 Episoden). Ergebnisse werden 15 Minuten lang zwischengespeichert. `400`, wenn `url` fehlt, nicht `http`/`https` ist oder auf einen gesperrten oder privaten Host zeigt; `422`, wenn die Antwort kein RSS-Feed ist; `502`, wenn der Feed nicht geladen werden kann |

## Veranstaltungen {#events}

Basispfad: `/content/events`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Zeitleistenereignisse für eine Gruppe laden (enthält Ausnahmetermine, damit gelöschte Vorkommen übersprungen werden können) |
| GET | `/timeline?eventIds=` | JWT | — | Zeitleistenereignisse für die Gruppen des aktuellen Benutzers laden (enthält Ausnahmetermine) |
| GET | `/registerable` | JWT | — | Die Veranstaltungen der Kirche mit gesetztem `registrationEnabled` auflisten, nach Beginn sortiert |
| GET | `/requests/mine` | JWT | — | Die Veranstaltungsanfragen auflisten, die der Aufrufer eingereicht hat (Veranstaltungen, deren `requestedBy` die Person des Aufrufers ist), mit dem neuesten Beginn zuerst. Jede Veranstaltung enthält ein Array `bookings` mit ihren Raum- und Ressourcenbuchungen (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Wie `/requests/mine`, aber für eine andere Person |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Veranstaltungsanfragen auflisten, die auf Genehmigung warten (`approvalStatus` = `pending`), nach Beginn sortiert |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Genehmigte und abgelehnte Veranstaltungsanfragen auflisten, mit dem neuesten Beginn zuerst |
| GET | `/subscribe/mine` | JWT | — | Die persönlichen Zugangsdaten des Aufrufers für den Kalender-Feed abrufen: `{ churchId, personId, token }`. Wenn alle drei an `GET /subscribe` übergeben werden (`?churchId=&personId=&token=`), wird der ICS-Feed dieser Person zurückgegeben; ein falsches Token erhält `401`. Das Token ist eine Signatur, die an Kirche und Person gebunden ist, und hat kein Ablaufdatum. `400`, wenn der Benutzer keinen Personendatensatz hat |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Veranstaltungen als ICS-Kalender-Feed (`text/calendar`) abonnieren. `churchId` ist erforderlich (ohne diesen Wert `400`), zusammen mit einem der folgenden: `groupId` (die öffentlichen Veranstaltungen der Gruppe); `roomId` (Veranstaltungen mit einer genehmigten Buchung dieses Raums; Veranstaltungen, die nicht öffentlich sind, werden als „Reserved“ ohne Beschreibung und Ort aufgeführt); `curatedCalendarId` (die öffentlichen Veranstaltungen dieses kuratierten Kalenders); oder `personId` mit dem `token` aus `/subscribe/mine` (kommende und wiederkehrende Veranstaltungen der Gruppen der Person sowie öffentliche Veranstaltungen aus den kuratierten Kalendern der Kirche; `401`, wenn das Token fehlt oder falsch ist). Werden mehrere gesendet, wird die erste in dieser Reihenfolge verwendet |
| GET | `/group/:groupId` | JWT | — | Veranstaltungen einer Gruppe abrufen (enthält Ausnahmetermine) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Öffentliche Veranstaltungen auflisten, deren `tags` das angegebene Schlagwort enthalten, nach Beginn sortiert. `confirmationMessage` wird ausgelassen |
| GET | `/public/registerable/:churchId` | Public | — | Die Veranstaltungen der Kirche mit gesetztem `registrationEnabled` auflisten, nach Beginn sortiert. `confirmationMessage` wird ausgelassen |
| GET | `/public/group/:churchId/:groupId` | Public | — | Öffentliche Veranstaltungen einer Gruppe abrufen |
| GET | `/public/:churchId/:id` | Public | — | Eine Veranstaltung für ihre öffentliche Seite abrufen, mit `roomNames` (Räume aus Buchungen, die nicht abgelehnt wurden). Gibt `null` für ausstehende oder abgelehnte Veranstaltungen sowie für private Veranstaltungen zurück, die keine Anmeldungen annehmen |
| GET | `/public/:churchId/:id/ical` | Public | — | Diese einzelne Veranstaltung als `.ics`-Datei herunterladen (`text/calendar`, Ausnahmetermine werden angewendet). `404`, wenn die Veranstaltung nach denselben Regeln ausgeblendet ist |
| GET | `/holidays?start=&end=` | JWT | — | Feiertage in einem Datumsbereich als `[{ date, name }]` auflisten (`date` im Format `YYYY-MM-DD`), aus einer festen Gruppe US-amerikanischer Feiertage. `start` ist standardmäßig heute und `end` standardmäßig ein Jahr nach `start` |
| GET | `/:id` | JWT | — | Eine Veranstaltung anhand der ID abrufen |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Veranstaltungen erstellen oder aktualisieren (Stapelverarbeitung). Ohne Content.Edit oder Calendars.Admin muss jede Veranstaltung im Stapel die `groupId` einer Gruppe enthalten, die der Aufrufer leitet, und eine zu aktualisierende Veranstaltung muss bereits zu einer Gruppe gehören, die der Aufrufer leitet (sonst `401`) |
| POST | `/conflicts` | JWT | — | Eine geplante Veranstaltung und ihre Raum- bzw. Ressourcenbuchungen vor dem Speichern auf Konflikte prüfen. Body: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Gibt ein Array von `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }` zurück, wobei `type` `room` (bereits gebucht), `resource` (nicht genug Menge übrig) oder `blockout` ist; ein leeres Array bedeutet keine Konflikte. Abgelehnte Buchungen und die Buchungen von `eventId` selbst werden ignoriert, und wiederkehrende Veranstaltungen werden etwa ein Jahr im Voraus geprüft |
| POST | `/request` | JWT | — | Eine Veranstaltungsanfrage einreichen. Body: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Erstellt eine private Veranstaltung mit `approvalStatus` = `pending` und `requestedBy` des Aufrufers sowie eine Buchung je Raum und Ressource (jeweils bis zu 50; unbekannte IDs werden übersprungen). `groupId` wird nur übernommen, wenn der Aufrufer zu dieser Gruppe gehört oder Content.Edit hat. Gibt `{ event, bookings }` zurück. `401`, wenn der Benutzer keinen Personendatensatz hat |
| POST | `/ical` | JWT | Content.Edit | Veranstaltungen aus einer iCalendar-Datei gesammelt anlegen. Body: `{ ics, groupId, visibility? }`, wobei `ics` der Text der Datei ist und `visibility` standardmäßig `public` ist. Legt je `VEVENT` eine Veranstaltung in der Gruppe an (bis zu 500) mit Titel, Beschreibung, Ort, Beginn, Ende, Ganztagskennzeichen und Wiederholungsregel; Zeiten ohne verwendbares `TZID` werden in der Zeitzone der Kirche gelesen. Gibt die angelegten Veranstaltungen zurück. `400`, wenn `ics` oder `groupId` fehlt |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Eine Veranstaltungsanfrage genehmigen: setzt `approvalStatus` auf `approved`, speichert `resolvedBy` und `resolvedDate`, macht die Veranstaltung öffentlich und benachrichtigt den Antragsteller. `404`, wenn die Veranstaltung nicht existiert |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Eine Veranstaltungsanfrage ablehnen: setzt `approvalStatus` auf `rejected`, macht die Veranstaltung privat und benachrichtigt den Antragsteller. Body: `{ reason? }` (optional; die ersten 500 Zeichen werden der Benachrichtigung hinzugefügt). `404`, wenn die Veranstaltung nicht existiert |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Eine Anfrage einer anderen Person zuweisen. Body: `{ personId }`. Setzt `requestedBy` bei jeder Buchung der Veranstaltung und, wenn die Veranstaltung selbst eine Anfrage ist (also einen `approvalStatus` hat), auch bei der Veranstaltung. Gibt `{ event, bookings }` zurück. `404`, wenn die Veranstaltung nicht existiert; `400`, wenn `personId` fehlt oder keine Person der Kirche ist |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Eine Veranstaltung und ihre Buchungen löschen. Leiter der Gruppe der Veranstaltung dürfen sie löschen, und ein Antragsteller kann seine eigene ausstehende Anfrage zurückziehen |

Veranstaltungsdatensätze enthalten `photoUrl` (das Veranstaltungsfoto im Format 16:9, das auf der öffentlichen Veranstaltungsseite und in den Kacheln für kommende Veranstaltungen angezeigt wird), `tags` (durch Kommas getrennt; wird vom Kalender-Element der Website für den Tag-Filter genutzt) sowie `notesViewRole` / `notesPostRole` (`staff`, wenn `null`, `leaders` oder `members`), die den Zugriff auf die Unterhaltung `eventNote` der Veranstaltung steuern — siehe [Zugriffssteuerung für Gruppen- und Veranstaltungsnotizen](./messaging.md#group-and-event-notes-access-control). Antworten für öffentliche kuratierte Veranstaltungen enthalten ebenfalls `photoUrl` und `tags` jeder Veranstaltung.

Eine Veranstaltungsanfrage (`POST /request`) ist eine Veranstaltung mit `approvalStatus` = `pending` und einer `requestedBy`-Person. Sie bleibt in `GET /pending`, bis jemand mit Content.Edit oder Calendars.Admin sie genehmigt oder ablehnt. Die Genehmigung oder Ablehnung der Veranstaltung ändert ihre Raum- und Ressourcenbuchungen nicht, denn diese haben einen eigenen Status — siehe [Veranstaltungsbuchungen](#event-bookings).

## Veranstaltungs-RSVPs

Basispfad: `/content/events`

RSVPs gehören zu Gruppenveranstaltungen und werden je Termin gespeichert: eine Antwort (`yes`, `no` oder `maybe`) pro Person für jeden `occurrenceStart`. „Gruppenmitglied“ bezeichnet im Folgenden ein Mitglied der Gruppe der Veranstaltung.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | RSVP-Zählungen für die Veranstaltungen der Gruppe in einem Datumsfenster (Standard: jetzt bis 90 Tage voraus). Gibt je Termin mit Antworten einen Eintrag zurück: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, wobei `mine` die eigene Antwort des Aufrufers oder `null` ist |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Die Antworten für einen Termin auflisten: `[{ id, personId, response, occurrenceStart }]`. `400` ohne `occurrenceStart`; `404`, wenn die Veranstaltung nicht existiert |
| POST | `/:eventId/rsvp` | JWT | Group member | Die eigene Antwort des Aufrufers für einen Termin setzen. Body: `{ occurrenceStart, response }`. Erneutes Speichern ersetzt die frühere Antwort. `400`, wenn bei der Veranstaltung `rsvpDisabled` gesetzt ist, `occurrenceStart` fehlt oder `response` nicht `yes`, `no` oder `maybe` ist; `404`, wenn die Veranstaltung nicht existiert |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Die eigene Antwort des Aufrufers für einen Termin entfernen. `400` ohne `occurrenceStart`; `404`, wenn die Veranstaltung nicht existiert |

## Veranstaltungsausnahmen

Basispfad: `/content/eventExceptions`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Veranstaltungsausnahme anhand der ID abrufen |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Veranstaltungsausnahmen erstellen oder aktualisieren (Stapelverarbeitung). Leiter dürfen nur Ausnahmen für Veranstaltungen in Gruppen hinzufügen, die sie leiten |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Eine Veranstaltungsausnahme löschen |

## Veranstaltungsbuchungen {#event-bookings}

Basispfad: `/content/eventBookings`

Eine Buchung reserviert einen Raum oder eine Menge einer Ressource für eine Veranstaltung und hat den `status` `pending`, `approved` oder `rejected`. Buchungen verbinden die Routen für Veranstaltungsanfragen unter [Veranstaltungen](#events) mit den Abschnitten [Räume](#rooms), [Ressourcen](#resources), [Kalender-Sperrzeiten](#calendar-blockouts) und [Veranstaltungsvorlagen](#event-templates) unten. Eine neue Buchung wird sofort genehmigt, wenn ihr Raum oder ihre Ressource keine `approvalGroupId` hat oder wenn die buchende Person zu dieser Gruppe gehört; andernfalls bleibt sie `pending`, bis ein Mitglied der Genehmigungsgruppe oder jemand mit Content.Edit oder Calendars.Admin sie genehmigt oder ablehnt. Ein geplanter Job sendet neue ausstehende Buchungen an die Mitglieder der Genehmigungsgruppe als Sammel-E-Mail. Sperrzeiten markieren Zeiten, in denen ein Raum, eine Ressource oder die ganze Anlage nicht verfügbar ist; die Konfliktprüfung (`POST /content/events/conflicts`) meldet sie zusammen mit überschneidenden Buchungen. Vorlagen sind gespeicherte Voreinstellungen für neue Veranstaltungen (Titel, Beschreibung, Dauer, Sichtbarkeit, Räume und Ressourcen); die API speichert sie nur.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | — | Die Buchungen einer Veranstaltung auflisten, jeweils mit `roomName` oder `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Buchungen auflisten, die nicht abgelehnt sind, für einen Verfügbarkeitskalender. Jede Zeile ergänzt `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` und `resourceName`. Einmalige Veranstaltungen werden zurückgegeben, wenn sie das Fenster überschneiden (Standard: jetzt bis ein Jahr voraus); wiederkehrende Veranstaltungen werden immer zurückgegeben, und der Client löst sie auf. `roomId` und `resourceId` sind optionale Filter |
| GET | `/pending` | JWT | — | Posteingang für Genehmigungen: ausstehende Buchungen, älteste Anfrage zuerst, mit Angaben zu Veranstaltung, Raum und Ressource sowie einem Array `conflicts` (gleiche Form wie bei `POST /content/events/conflicts`). Aufrufer mit Content.Edit oder Calendars.Admin sehen jede ausstehende Buchung; andere Aufrufer sehen nur diejenigen, deren Raum oder Ressource eine Genehmigungsgruppe hat, zu der sie gehören |
| GET | `/resolved` | JWT | — | Verlauf der Genehmigungen: genehmigte und abgelehnte Buchungen, zuletzt entschiedene zuerst, auf dieselben Buchungen wie `/pending` begrenzt |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Buchungen erstellen oder aktualisieren (Stapelverarbeitung). Jedes Element hat eine `eventId`, eine `roomId` oder eine `resourceId` (`400`, wenn beide gesendet werden), eine `quantity` (Standard 1) und optional `setupMinutes` / `teardownMinutes` (Puffer um jeden Termin) oder `startTime` / `endTime` (ein fester Zeitraum, der anstelle der Zeiten der Veranstaltung verwendet wird). Leiter dürfen nur für Veranstaltungen von Gruppen buchen, die sie leiten. Eine neue Buchung vermerkt den Aufrufer als `requestedBy` und erhält ihren Status nach der obigen Genehmigungsgruppen-Regel. Eine Aktualisierung speichert nur `quantity`, `status`, die Puffer-Minuten sowie `startTime` / `endTime`: Veranstaltung, Raum und Ressource einer Buchung sind nach dem Anlegen festgelegt, und nur Aufrufer mit Content.Edit oder Calendars.Admin können `status` setzen (für einen Leiter bleibt er erhalten oder wird neu berechnet, wenn sich die Menge, die Puffer-Minuten oder `startTime` / `endTime` ändern, sodass eine genehmigte Buchung wieder auf `pending` zurückfallen kann). `404`, wenn eine `id` nicht existiert |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Eine Buchung genehmigen: setzt `status` auf `approved`, speichert `resolvedBy` und `resolvedDate` und benachrichtigt den Antragsteller. Optionaler Body: `{ publish?, curatedCalendarId? }`. `publish: true` macht außerdem die Veranstaltung der Buchung öffentlich und erfordert Content.Edit oder Calendars.Admin; mit `curatedCalendarId` wird die Veranstaltung zusätzlich in diesen kuratierten Kalender aufgenommen, was Content.Edit erfordert (`400`, wenn der Kalender nicht existiert). `404`, wenn die Buchung nicht existiert |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Eine Buchung ablehnen: setzt `status` auf `rejected`, speichert `resolvedBy` und `resolvedDate` und benachrichtigt den Antragsteller. Body: `{ reason? }` (optional; die ersten 500 Zeichen werden der Benachrichtigung hinzugefügt). `404`, wenn die Buchung nicht existiert |
| DELETE | `/:id` | JWT | Content.Edit or own request | Eine Buchung löschen. Aufrufer ohne Content.Edit dürfen nur Buchungen löschen, die sie selbst angefragt haben. `404`, wenn die Buchung nicht existiert |

## Räume {#rooms}

Basispfad: `/content/rooms`

Räume, die Veranstaltungen buchen können. Felder: `name`, `description`, `capacity`, `categoryName`, `active` und `approvalGroupId` (die Gruppe, deren Mitglieder Buchungen des Raums genehmigen; leer bedeutet, dass Buchungen keine Genehmigung brauchen).

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen Raum anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Räume auflisten, nach Name sortiert |
| POST | `/` | JWT | Content.Edit | Räume erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Einen Raum löschen. Buchungen und Sperrzeiten, die darauf verweisen, bleiben bestehen |

## Ressourcen {#resources}

Basispfad: `/content/resources`

Gegenstände, die Veranstaltungen nach Menge buchen können. Felder: `name`, `description`, `quantity` (wie viele die Kirche besitzt; die Konfliktprüfung meldet einen Konflikt, wenn sich überschneidende Buchungen mehr benötigen würden), `categoryName`, `active` und `approvalGroupId` (gleiche Bedeutung wie bei Räumen).

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Ressource anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Ressourcen auflisten, nach Name sortiert |
| POST | `/` | JWT | Content.Edit | Ressourcen erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Eine Ressource löschen. Buchungen und Sperrzeiten, die darauf verweisen, bleiben bestehen |

## Kalender-Sperrzeiten {#calendar-blockouts}

Basispfad: `/content/calendarBlockouts`

Eine Sperrzeit markiert einen Zeitraum (`startTime` bis `endTime`, optional mit `reason`) als nicht verfügbar für einen Raum (`roomId`), eine Ressource (`resourceId`) oder für alle Räume und Ressourcen, wenn keines von beiden gesetzt ist. Sperrzeiten verhindern nicht, dass eine Buchung gespeichert wird; sie werden von der Konfliktprüfung gemeldet.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Sperrzeit anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Sperrzeiten auflisten, nach Startzeit sortiert |
| POST | `/` | JWT | Content.Edit | Sperrzeiten erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Eine Sperrzeit löschen |

## Veranstaltungsvorlagen {#event-templates}

Basispfad: `/content/eventTemplates`

Gespeicherte Voreinstellungen zum Anlegen von Veranstaltungen. Felder: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` und `resourcesJson` (beide werden genau so gespeichert, wie sie gesendet wurden, als Zeichenfolgen).

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Veranstaltungsvorlage anhand der ID abrufen |
| GET | `/` | JWT | — | Alle Veranstaltungsvorlagen auflisten, nach Name sortiert |
| POST | `/` | JWT | Content.Edit | Veranstaltungsvorlagen erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Eine Veranstaltungsvorlage löschen |

## Kuratierte Kalender

Basispfad: `/content/curatedCalendars`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen kuratierten Kalender anhand der ID abrufen |
| GET | `/` | JWT | — | Alle kuratierten Kalender auflisten |
| POST | `/` | JWT | Content.Edit | Kuratierte Kalender erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Einen kuratierten Kalender löschen |

## Kuratierte Veranstaltungen

Basispfad: `/content/curatedEvents`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Kuratierte Veranstaltungen eines Kalenders abrufen (enthält Veranstaltungsdetails und Ausnahmetermine, sofern nicht `?withoutEvents` gesetzt ist) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Öffentliche kuratierte Veranstaltungen eines Kalenders abrufen |
| GET | `/:id` | JWT | — | Eine kuratierte Veranstaltung anhand der ID abrufen |
| GET | `/` | JWT | — | Alle kuratierten Veranstaltungen auflisten |
| POST | `/` | JWT | Content.Edit | Kuratierte Veranstaltungen erstellen oder aktualisieren. Unterstützt das Array `eventIds`, um bestimmte Gruppenveranstaltungen hinzuzufügen |
| DELETE | `/:id` | JWT | Content.Edit | Eine kuratierte Veranstaltung löschen |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Eine bestimmte Veranstaltung aus einem kuratierten Kalender entfernen |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Alle Veranstaltungen einer Gruppe aus einem kuratierten Kalender entfernen |

## Anmeldungen {#registrations}

Basispfad: `/content/registrations`

Anmeldung zu Veranstaltungen mit kostenpflichtigen Teilnehmertypen, Zusatzoptionen, Rabattcodes, Zahlungen und einer Warteliste. [Veranstaltungsanmeldungen](../../architecture/registrations.md) beschreibt das Datenmodell und die Abläufe vollständig. Regeln, die für alle Anmeldungsabschnitte gelten:

- Eine Anmeldung hat den `status` `pending` (wartet auf Zahlung), `confirmed`, `waitlisted` oder `cancelled`. Nur `pending`- und `confirmed`-Anmeldungen zählen auf die `capacity` der Veranstaltung, die `capacity` eines Teilnehmertyps oder einer Option und die `maxUses` eines Rabattcodes.
- Preise werden auf dem Server anhand der Typ-IDs, Options-IDs und Mengen in der Anfrage berechnet. `totalAmount` ist der Preis nach einem Rabatt, `amountPaid` sind die Zahlungen abzüglich Rückerstattungen, und der offene Betrag ist die Differenz.
- Das Anmeldeformular läuft ohne Anmeldung, daher nehmen die öffentlichen Routen `churchId` im Abfragestring oder im Body entgegen.
- Der Anmeldende (die Person, zu der eine Anmeldung gehört) kann die eigene Anmeldung lesen, bearbeiten, bezahlen und stornieren. Alle anderen benötigen Registrations.View zum Lesen und Registrations.Edit zum Ändern.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Jede Anmeldung zu einer Veranstaltung auflisten (alle Status), älteste zuerst, jeweils mit ihren `members`. Leiter der Gruppe der Veranstaltung dürfen sie ebenfalls aufrufen |
| GET | `/event/:eventId/count?churchId=` | Public | — | Gibt `{ count }` zurück: die Anzahl der `pending`- und `confirmed`-Anmeldungen zur Veranstaltung (Anmeldungen, nicht Teilnehmende). `400` ohne `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Gibt `{ personIds }` zurück: den Aufrufer und die Mitglieder des Haushalts des Aufrufers, die bereits auf einer nicht stornierten Anmeldung zur Veranstaltung stehen, als Anmeldende oder Teilnehmende. Leer, wenn der Benutzer keinen Personendatensatz hat |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Die Anmeldungen auflisten, die eine Person vorgenommen hat (als Anmeldende), neueste zuerst, jeweils mit ihrer `event` und `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Eine Anmeldung mit ihren `members`, `selectionChoices`, `payments` und `event` abrufen. Gibt ein leeres Objekt zurück, wenn sie nicht existiert |
| POST | `/register` | Public | — | Eine Anmeldung als Gast, als angemeldetes Mitglied oder als Mitarbeiter für eine andere Person einreichen. Body: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, zusätzlich Zahlungsfelder, wenn eine Gebühr fällig ist. Gibt die Anmeldung mit ihren `members` zurück (`personId` und `householdId` werden für Aufrufer ohne Personendatensatz weggelassen). Die Regeln und Statuscodes stehen unter [Anmeldung](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Eine Anmeldung bearbeiten. Body: `{ notes?, formSubmissionId?, members?, selections? }`. `members` und `selections` ersetzen, wenn sie gesendet werden, die gespeicherten mit denselben Prüfungen wie `POST /register` (`400` für ungültigen Typ, ungültige Option oder Menge; `409` mit `type-full` oder `selection-full`, wodurch die Anmeldung unverändert bleibt; `409` mit `already-registered`), und ein Anmeldender darf nur Teilnehmende aus dem eigenen Haushalt verknüpfen. `totalAmount` wird danach neu berechnet, wobei der Rabattcode der Anmeldung erhalten bleibt, solange ihre `minMembers` noch erfüllt sind. Es wird nichts berechnet oder erstattet, daher zeigt sich ein geänderter Betrag als offener Restbetrag. `404`, wenn die Anmeldung nicht existiert |
| POST | `/:id/promote` | JWT | Registrations.Edit | Eine Anmeldung von der Warteliste nehmen, wenn die Veranstaltung Platz hat. Sie wird `pending`, wenn ein Betrag offen ist, und sonst `confirmed`; der Anmeldende erhält eine E-Mail. `409`, wenn kein Platz frei ist oder die Anmeldung nicht auf der Warteliste steht; `404`, wenn sie nicht existiert |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Eine Anmeldung stornieren: setzt `status` auf `cancelled` und `cancelledDate`, sendet den Webhook `registration.cancelled`, schickt dem Anmeldenden eine E-Mail und rückt danach die älteste Anmeldung auf der Warteliste nach, wenn die Veranstaltung Platz hat. Zahlungen bleiben erhalten, und es wird nichts erstattet. `403`, wenn ein Anmeldender storniert und bei der Veranstaltung `allowSelfCancel` ausgeschaltet ist; `400`, wenn bereits storniert; `404`, wenn sie nicht existiert |
| POST | `/:id/restore` | JWT | Registrations.Edit | Eine stornierte Anmeldung wieder auf `pending` (es ist ein Betrag offen) oder `confirmed` setzen. `400`, wenn sie nicht storniert ist. `409` mit einem `code`, wenn sie nicht mehr passt: `already-registered` (jemand darauf steht bereits auf einer anderen Anmeldung; `personIds` listet sie auf), `event-full`, `type-full` (mit `registrationTypeId`) oder `coupon-max-uses`. `404`, wenn sie nicht existiert |
| DELETE | `/:id` | JWT | Registrations.Edit | Eine Anmeldung mit ihren Teilnehmenden und Optionsauswahlen endgültig löschen und danach die älteste Anmeldung auf der Warteliste nachrücken lassen, wenn die Veranstaltung Platz hat. `409` mit `code: "registration-has-payments"`, wenn eine Zahlung oder Rückerstattung erfasst ist; stattdessen stornieren |

### Anmeldung {#registering}

`POST /register` wendet diese Regeln an. Sofern nicht anders angegeben, speichert ein Fehler nichts.

- **Veranstaltung.** `404`, wenn die Veranstaltung nicht existiert. `400`, wenn die Anmeldung nicht aktiviert ist, noch nicht geöffnet wurde (`registrationOpenDate`) oder bereits geschlossen ist (`registrationCloseDate`).
- **Gäste.** Ein Aufrufer, der nicht angemeldet ist oder bei einer anderen Kirche angemeldet ist, wird in den folgenden Regeln als Gast behandelt.
- **Ratenbegrenzung.** Gäste erhalten `429` nach 30 Anmeldungen pro Stunde von einer IP-Adresse oder 5 pro Stunde für eine Gast-E-Mail. Auch fehlgeschlagene Belastungen sind begrenzt: `429` nach 15 pro Stunde, gezählt pro Anmeldung bei einem angemeldeten Mitglied und pro IP-Adresse bei einem Gast.
- **Anmeldender.** Mit `guestInfo` ist der Anmeldende die Person der Kirche mit dieser E-Mail oder eine neue Person mit dem Mitgliedsstatus `Guest`. Ohne `guestInfo` meldet sich ein angemeldetes Mitglied selbst an, indem es seine eigene `personId` sendet. Ein Aufrufer mit Registrations.Edit in dieser Kirche, der die `personId` einer anderen Person sendet, fügt diese Person als Mitarbeiter hinzu (`404`, wenn die Person nicht existiert), und diese Anmeldung wird niemals belastet. `409`, wenn der Anmeldende bereits eine nicht stornierte Anmeldung zur Veranstaltung hat.
- **Teilnehmende und Optionen.** `400` für einen Teilnehmertyp oder eine Option, die nicht aktiv zu dieser Veranstaltung gehört, für eine Menge, die keine ganze Zahl ab 1 ist, und, wenn die Veranstaltung einen kostenpflichtigen Teilnehmertyp hat, für eine Anfrage ohne Teilnehmende oder mit einem Teilnehmenden ohne Typ. Die `personId` eines Teilnehmenden wird nur für Personen aus dem Haushalt des Anmeldenden übernommen; Hinzufügungen durch Mitarbeiter sind nicht eingeschränkt, und eine Gastübermittlung eines Aufrufers ohne Personendatensatz kann niemanden verknüpfen. Sofern kein `guestInfo` gesendet wurde, gibt der Aufruf `409` mit `status: "already-registered"` und `personIds` zurück, wenn der Anmeldende oder ein verknüpfter Teilnehmender bereits auf einer anderen nicht stornierten Anmeldung steht.
- **Preis.** Der Gesamtbetrag ist der `price` jedes Teilnehmertyps plus der `price` jeder Option multipliziert mit ihrer Menge. Ein `couponCode` wird hier erneut geprüft und sein Rabatt angewendet; ein ungültiger Code liefert `400` mit einem `reason` (aufgeführt unter [Anmeldungs-Rabattcodes](#registration-coupons)).
- **Kapazität.** Ist die Veranstaltung voll, wird die Anmeldung als `waitlisted` gespeichert, wenn die Veranstaltung `waitlistEnabled` hat (es wird keine Zahlung erhoben, und die Antwort hat `status: "waitlisted"`); andernfalls gibt der Aufruf `409` mit `status: "full"` zurück. Ein voller Teilnehmertyp liefert `409` mit `status: "type-full"` und `registrationTypeId`, und eine volle Option liefert `409` mit `status: "selection-full"` und `selectionId`.
- **Zahlung.** Ein Gesamtbetrag von null wird sofort `confirmed`. Jede andere Anmeldung beginnt als `pending` und wird im selben Aufruf belastet, außer wenn sie von einem Mitarbeiter hinzugefügt wurde, die Kirche kein Zahlungsgateway hat oder `payLater: true` gesendet wurde und die Veranstaltung `allowPayLater` hat (`400`, wenn die Veranstaltung dies nicht erlaubt). Die Belastung ist der jetzt fällige Betrag: der `depositAmount` der Teilnehmertypen, die einen haben, der volle Preis aller übrigen Positionen und niemals mehr als der Gesamtbetrag nach Rabatt. Die Zahlungsfelder sind `provider` oder `gatewayId` (eines ist erforderlich), `type` (Standard `card`), `token` oder `id`, `customerId`, `paymentMethodId` und `currency`. Eine erfolgreiche Belastung wird als Zahlung erfasst und bestätigt die Anmeldung; ein verbleibender Rest bleibt als offener Betrag bestehen. Eine fehlgeschlagene Belastung liefert `400`. Ist die Captcha-Prüfung aktiv, muss ein Gast außerdem einen `captchaPass` aus `POST /giving/donate/captcha-verify` senden, sonst gibt der Aufruf `403` zurück.
- **Danach.** Eine gespeicherte Anmeldung sendet den Webhook `registration.created` und schickt dem Anmeldenden eine Bestätigungs-E-Mail. Eine Anmeldung auf der Warteliste erhält die E-Mail, aber keinen Webhook. Verlangt das Gateway eine weitere Authentifizierung des Kunden, gibt der Aufruf die weiterhin `pending` Anmeldung mit einem Objekt `payment` zurück; es wird keine Zahlung erfasst und kein Webhook oder keine E-Mail gesendet.

## Anmeldezahlungen

Basispfad: `/content/registrations`

Jede Geldbewegung zu einer Anmeldung ist eine Zeile in ihrem Zahlungsjournal mit einer `kind`: `charge` (eine Online-Zahlung über das Zahlungsgateway der Kirche), `payment` (von einem Mitarbeiter erfasst) oder `refund` (Rückerstattung). Belastungen und Zahlungen erhöhen `amountPaid`. Rückerstattungen senken ihn und ändern niemals den `status` der Anmeldung.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Die Journalzeilen einer Anmeldung auflisten, älteste zuerst: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404`, wenn die Anmeldung nicht existiert |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Den gesamten offenen Betrag über das Zahlungsgateway der Kirche belasten. Body: die Zahlungsfelder von `POST /register` (`provider` oder `gatewayId`, `type`, `token` oder `id`, `customerId`, `paymentMethodId`, `currency`). Erfasst eine Zeile `charge` und bestätigt eine `pending`-Anmeldung, sobald sie vollständig bezahlt ist; gibt die Anmeldung zurück. `429` nach 15 fehlgeschlagenen Belastungen pro Stunde (gemeinsam mit `POST /register`), außer für Aufrufer mit Registrations.Edit. Verlangt das Gateway eine weitere Authentifizierung des Kunden, wird die Anmeldung mit einem Objekt `payment` zurückgegeben, und nichts wird erfasst. `409`, solange sie `waitlisted` ist; `400`, wenn kein Betrag offen ist oder die Belastung fehlschlägt; `404`, wenn die Anmeldung nicht existiert |
| POST | `/:id/payments` | JWT | Registrations.Edit | Eine Offline-Zahlung erfassen. Body: `{ amount, method, checkNumber? }`, wobei `method` eines von `cash`, `check` oder `other` ist (`checkNumber` wird nur bei Schecks gespeichert). `400`, außer wenn `amount` größer als null ist, höchstens zwei Dezimalstellen hat und nicht höher als der offene Betrag ist. Bestätigt eine `pending`-Anmeldung, sobald sie vollständig bezahlt ist. `409` für eine stornierte oder auf der Warteliste stehende Anmeldung, für dieselbe Zahlung, die innerhalb von 60 Sekunden erneut eingegeben wird, oder wenn sich die Anmeldung während des Speicherns geändert hat. Gibt `{ registration, payments }` zurück |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Eine Offline-Rückerstattung erfassen; es wird kein Gateway aufgerufen. Gleicher Body wie bei `/:id/payments`. `400`, wenn `amount` ungültig ist oder über `amountPaid` liegt; `409` für dieselbe Rückerstattung, die innerhalb von 60 Sekunden erneut eingegeben wird, oder wenn sich die Anmeldung während des Speicherns geändert hat. Gibt `{ registration, payments }` zurück |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Eine Online-Belastung ganz oder teilweise über das Zahlungsgateway erstatten. Body: `{ amount }`. `400`, wenn die Zahlung keine Online-Belastung ist, `amount` größer ist als der Rest dieser Belastung nach früheren Rückerstattungen oder größer als das `amountPaid` der Anmeldung, das Gateway keine Rückerstattungen unterstützt oder das Gateway ablehnt. `409`, wenn eine andere Rückerstattung zu dieser Anmeldung gerade läuft. `404`, wenn die Zahlung nicht existiert. Gibt `{ registration, payments }` zurück |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Jeder Person mit `pending`- oder `confirmed`-Anmeldung zur Veranstaltung, die noch einen Betrag schuldet und eine E-Mail-Adresse hat, eine E-Mail senden: Gesamtbetrag, bezahlter Betrag und offener Betrag, mit einem Link zur Zahlung. Gibt `{ sent }` zurück. `404`, wenn die Veranstaltung nicht existiert |

## Anmeldungstypen

Basispfad: `/content/registrations/types`

Teilnehmertypen (zum Beispiel Erwachsener und Kind) legen den Preis je Teilnehmendem fest. Felder: `eventId`, `name`, `description`, `price`, `depositAmount` (optional; wird bei der Anmeldung je Teilnehmendem statt des vollen Preises belastet), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` und `active`. Die Altersgrenzen werden für die Clients gespeichert; die API erzwingt sie nicht.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Die aktiven Teilnehmertypen einer Veranstaltung auflisten, sortiert nach `sort`, jeweils mit `used` (Teilnehmende dieses Typs auf `pending`- oder `confirmed`-Anmeldungen) und `remainingCapacity` (`null`, wenn der Typ keine `capacity` hat). `400` ohne `churchId` |
| POST | `/` | JWT | Registrations.Edit | Teilnehmertypen erstellen oder aktualisieren (Stapelverarbeitung). `400`, wenn ein `depositAmount` null oder kleiner ist oder über dem `price` liegt |
| DELETE | `/:id` | JWT | Registrations.Edit | Einen Teilnehmertyp löschen |

## Anmeldungsoptionen

Basispfad: `/content/registrations/selections`

Optionen sind kostenpflichtige Zusatzleistungen, die nach Menge gewählt werden. Felder: `eventId`, `name`, `description`, `price`, `capacity` (Gesamtmenge, die über alle Anmeldungen verfügbar ist), `maxQuantity`, `sort` und `active`. `maxQuantity` wird für die Clients gespeichert; die API erzwingt es nicht.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Die aktiven Optionen einer Veranstaltung auflisten, sortiert nach `sort`, jeweils mit `used` (Gesamtmenge, die auf `pending`- oder `confirmed`-Anmeldungen gewählt wurde) und `remainingCapacity` (`null`, wenn die Option keine `capacity` hat). `400` ohne `churchId` |
| POST | `/` | JWT | Registrations.Edit | Optionen erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Registrations.Edit | Eine Option löschen |

## Anmeldungs-Rabattcodes {#registration-coupons}

Basispfad: `/content/registrations/coupons`

Rabattcodes für eine Veranstaltung. Felder: `eventId`, `code` (ohne Berücksichtigung der Groß-/Kleinschreibung abgeglichen), `discountType` (`percent` oder `amount`), `value`, `startDate`, `endDate`, `minMembers` (kleinste Anzahl an Teilnehmenden), `maxUses` und `active`. Ein Prozentrabatt zieht `value` Prozent vom Gesamtbetrag ab, und ein Betragsrabatt zieht `value` ab; der Gesamtbetrag sinkt nie unter null. Ein Code wird mit einem dieser Gründe abgelehnt: `not-found`, `inactive`, `not-started`, `expired`, `min-members` oder `max-uses`.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Die Rabattcodes einer Veranstaltung auflisten, jeweils mit `uses` (die `pending`- und `confirmed`-Anmeldungen, die ihn verwendet haben) |
| POST | `/validate` | Public | — | Einen Rabattcode vor dem Bezahlen prüfen. Body: `{ churchId, eventId, code, memberCount? }` (`memberCount` ist standardmäßig 1). Gibt `{ valid: true, discountType, value }` oder `{ valid: false, reason }` zurück. `400` ohne `churchId`; `429` nach 30 Prüfungen pro Stunde von einer IP-Adresse |
| POST | `/` | JWT | Registrations.Edit | Rabattcodes erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Registrations.Edit | Einen Rabattcode löschen |

## Dateien

Basispfad: `/content/files`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Dateien nach Inhaltstyp und Inhalts-ID abrufen. Der Inhaltstyp `person` (Dateien im Datensatz einer Person, mit der Personen-ID als `contentId`) benötigt People.View (`401`) |
| GET | `/` | JWT | — | Alle Dateien der Kirchen-Website auflisten |
| GET | `/:id` | JWT | — (People.View for person files) | Eine Datei anhand der ID abrufen. Eine Personendatei (Inhaltstyp `person`) benötigt People.View (`401`) |
| GET | `/download/:id` | Public | — | Eine Datei anhand der ID herunterladen. Die Antwort ist normalerweise eine `302`-Weiterleitung an den Ort, an dem die Bytes gespeichert sind; bei einer Datei auf einem verbundenen Google-Drive-, Dropbox- oder OneDrive-Konto ist es ein kurzlebiger Link des Anbieters, der bis zu 30 Minuten wiederverwendet wird. Dateien mit dem Inhaltstyp `website` oder `arrangement` sind für alle offen. Andere Dateien benötigen ein JWT für die Kirche der Datei (`401`). Personendateien (Inhaltstyp `person`) benötigen die signierten Abfragewerte `exp` und `sig`, die von `/download/:id/link` ausgegeben werden (`401`, wenn sie fehlen, falsch oder abgelaufen sind). `404`, wenn die Datei nicht existiert |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Eine URL zum Herunterladen einer Datei abrufen: `{ url }`. Bei den meisten Dateien ist es der `contentPath` der Datei. Bei einer Personendatei ist es ein signierter Link `/download/:id`, der 5 Minuten gültig ist, und der Aufrufer benötigt People.View (`401`). `404`, wenn die Datei nicht existiert |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Ermitteln, wo das FreeShow-Synchronisationsarchiv eines Teams gespeichert ist. `teamId` ist die Gruppen-ID, und `fileName` muss `current.zip` oder `previous.zip` sein (sonst `400`). Gibt `{ external: false }` zurück, wenn das Archiv auf dem Inhaltshost der Plattform am üblichen Pfad liegt, oder `{ external: true, url, md5, modified, size }`, wenn das verbundene Google Drive der Kirche es enthält (bis zum ersten Upload wird nur `external` zurückgegeben) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Dateien hochladen (Base64). *Auch erlaubt, wenn der Benutzer Mitglied der Gruppe ist, die zur `contentId` gehört (nur Inhaltstyp `group`). Der Base64-Inhalt darf nicht mehr als 25 MB ergeben (`400` `file_too_large`). Ein Stapel mit einer Personendatei (Inhaltstyp `person`) benötigt stattdessen People.Edit: jede Datei darin muss eine Personendatei mit der Personen-ID als `contentId` und einem `fileName` sein (`400` `invalid_file`), jede wird immer als neue Datei gespeichert, und die Dateien einer Person dürfen insgesamt höchstens 100 MB umfassen (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Eine vorsignierte S3-Upload-URL abrufen. *Auch für Gruppenmitglieder erlaubt. Maximal 100 MB pro Inhaltselement. Für eine Personendatei (Inhaltstyp `person`) benötigt der Aufrufer stattdessen People.Edit, `contentId` muss die Personen-ID sein, und `fileName` ist erforderlich (`400` `invalid_file`); die Dateien einer Person dürfen insgesamt höchstens 100 MB umfassen (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Eine Datei löschen und aus dem Speicher entfernen. *Auch für Gruppenmitglieder erlaubt. Das Löschen einer Personendatei (Inhaltstyp `person`) benötigt stattdessen People.Edit. `404`, wenn die Datei nicht existiert |

## Speicheranbieter

Basispfad: `/content/storage`

Eine Kirche kann einen eigenen Speicher für Dateien anbinden, die über `/content/files` hochgeladen werden: `googledrive`, `dropbox`, `onedrive` oder einen S3-kompatiblen Bucket (`s3`). Jeweils ein Anbieter ist aktiviert; ohne aktivierten Anbieter landen Dateien im Standardspeicher der Plattform. Die Abläufe für Upload und Download finden Sie unter [Eigener Speicher (Bring-Your-Own Storage)](../../architecture/byos-storage.md).

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Die Speicheranbieter-Datensätze der Kirche als `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }` auflisten. Geheimnisse werden nie zurückgegeben: `apiKey` und `apiSecret` zeigen `********`, wenn sie gesetzt sind, und `connected` gibt an, ob OAuth-Token gespeichert sind |
| GET | `/status` | JWT | — | Den Speicher abrufen, den die Uploads der Kirche derzeit verwenden: `{ provider }` (`churchapps` ist der Standard der Plattform), zusätzlich `usedBytes` und `quotaBytes`, wenn der Anbieter ein Kontingent meldet, oder `error: "unavailable"`, wenn die Kontingentabfrage fehlschlägt |
| POST | `/providers` | JWT | Content.Edit | Anbieter-Datensätze erstellen oder aktualisieren (Stapelverarbeitung). Felder: `provider`, `enabled`, `apiKey`, `apiSecret` und `settings` (ein JSON-String; bei `s3` enthält er `endpoint`, `region`, `bucket` und `publicBase`). Ein Element ohne `id` aktualisiert den vorhandenen Datensatz der Kirche für denselben `provider`. Wird `********` gesendet, bleibt der gespeicherte Schlüssel oder das Geheimnis erhalten; OAuth-Token können über diese Route nicht gesetzt werden. Das Aktivieren eines Datensatzes deaktiviert die übrigen Datensätze der Kirche. `400`, wenn `settings` kein gültiges JSON ist oder sein `endpoint` keine `https`-URL ist oder auf einen gesperrten oder privaten Host zeigt |
| POST | `/exchange` | JWT | Content.Edit | Eine OAuth-Verbindung abschließen. Body: `{ provider, code, codeVerifier, redirectUri }`, wobei `provider` eines von `googledrive`, `dropbox` oder `onedrive` ist. Tauscht den Autorisierungscode gegen Token, speichert sie verschlüsselt im Datensatz der Kirche für diesen Anbieter, aktiviert ihn und deaktiviert die übrigen. Gibt den maskierten Datensatz zurück. `400` für einen unbekannten Anbieter oder einen fehlgeschlagenen Tausch |
| DELETE | `/providers/:id` | JWT | Content.Edit | Einen Anbieter trennen. Liegen noch Dateien darin, bleibt der Datensatz erhalten, wird aber deaktiviert, damit Downloads und Löschungen weiter funktionieren, und die Antwort ist `{ disabled: true, fileCount }`. Andernfalls wird der Datensatz gelöscht |

## Galerie

Basispfad: `/content/gallery`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/stock/:folder` | Public | — | Stockfotos in einem Ordner auflisten |
| GET | `/:folder` | JWT | Content.Edit or group leader | Galeriebilder in einem Ordner auflisten. Leiter einer beliebigen Gruppe dürfen sie ohne Content.Edit aufrufen |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Eine vorsignierte S3-Upload-URL für ein Galeriebild abrufen. Body: `{ folder, fileName, contentType?, size? }`. Leiter einer beliebigen Gruppe dürfen sie ohne Content.Edit aufrufen, aber nur für Dateien `.jpg`, `.jpeg`, `.png`, `.webp` oder `.gif`, deren `contentType`, falls gesendet, `image/jpeg`, `image/png`, `image/webp` oder `image/gif` ist (sonst `400`); ihr Bild wird unter einem zufälligen Dateinamen gespeichert. Gibt ein leeres Objekt zurück, wenn die API Dateien nicht in S3 speichert |
| POST | `/upload` | JWT | Content.Edit or group leader | Ein Galeriebild im Request-Body hochladen, für selbst gehostete Installationen, die Dateien auf der Festplatte speichern; speichert die API Dateien in S3, gibt sie `400` zurück und `/requestUpload` muss verwendet werden. Body: `{ folder, fileName, contentType, fileContents }`, wobei `fileContents` als Base64 vorliegt (höchstens 25 MB, sonst `400`). Gibt `{ key }` zurück. Leiter einer beliebigen Gruppe dürfen ohne Content.Edit hochladen, aber nur Bilder `.jpg`, `.jpeg`, `.png`, `.webp` oder `.gif` (sonst `400`), die unter einem zufälligen Dateinamen gespeichert werden |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Ein Galeriebild löschen |

## Bibeln

Basispfad: `/content/bibles`

Alle Bibel-Endpunkte sind öffentlich (keine Authentifizierung erforderlich). Die Daten werden aus externen Quellen abgerufen und lokal zwischengespeichert. Anfragen an api.bible laufen nach 15 Sekunden ab; eine Zeitüberschreitung gibt **504** zurück.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Alle Bibelübersetzungen auflisten (wird aus der Quelle abgerufen, wenn der Cache leer ist) |
| GET | `/stats?startDate=&endDate=` | Public | — | Bibel-Nachschlagestatistiken für einen Datumsbereich abrufen |
| GET | `/availableTranslations/:source` | Public | — | Verfügbare Übersetzungen einer Quelle auflisten (z. B. api.bible) |
| GET | `/updateTranslations` | Public | — | Alle Übersetzungen aus allen Quellen synchronisieren |
| GET | `/updateTranslations/:source` | Public | — | Übersetzungen einer bestimmten Quelle synchronisieren |
| GET | `/updateCopyrights` | Public | — | Urheberrechtsinformationen für Übersetzungen aktualisieren, bei denen sie fehlen |
| GET | `/:translationKey/updateCopyright` | Public | — | Urheberrecht einer bestimmten Übersetzung aktualisieren |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Verse in einer Übersetzung durchsuchen |
| GET | `/:translationKey/books` | Public | — | Bücher einer Übersetzung abrufen (wird lokal zwischengespeichert) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Kapitel eines Buches abrufen (wird lokal zwischengespeichert) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Verse eines Kapitels abrufen (wird lokal zwischengespeichert) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Verstext für einen Bereich abrufen. Protokolliert Abfragen. Einige Übersetzungen umgehen den Cache aus lizenzrechtlichen Gründen |

### Beispiel: Versttext abrufen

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

## Lieder

Basispfad: `/content/songs`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/search?q=` | JWT | — | Lieder nach Suchbegriff durchsuchen |
| GET | `/categories` | JWT | — | Die Liedkategorienamen der Kirche, die meistgenutzten zuerst |
| GET | `/:id` | JWT | — | Ein Lied anhand der ID abrufen |
| GET | `/` | JWT | Content.Edit | Alle Lieder auflisten |
| POST | `/` | JWT | Content.Edit | Lieder erstellen oder aktualisieren (Stapelverarbeitung). `categoryName` wird gekürzt und auf 50 Zeichen begrenzt; ein leerer Wert entfernt die Kategorie |
| POST | `/import` | JWT | — | Lieder aus FreeShow importieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Ein Lied löschen |

## Liedinformationen

Basispfad: `/content/songDetails`

Liedinformationen sind global (nicht an eine Kirche gebunden). Sie stellen kanonische Liedmetadaten dar, die von Kirchen gemeinsam genutzt werden.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Liedinformationen anhand der ID abrufen (global) |
| GET | `/` | JWT | — | Liedinformationen der Kirche auflisten. Mit `?limit=&offset=&search=&category=` (eines davon genügt) gibt sie `{ songDetails, count }` zurück, eine Seite mit Zeilen, jeweils mit `songId` und `categoryName` jedes Liedes; `category` behält nur Lieder in dieser Kategorie |
| POST | `/create` | JWT | — | Liedinformationen anhand einer PraiseCharts-ID anlegen (gibt das vorhandene Element zurück, wenn es bereits angelegt wurde). Ruft Metadaten automatisch von PraiseCharts und MusicBrainz ab |
| POST | `/` | JWT | — | Liedinformationen erstellen oder aktualisieren (Stapelverarbeitung) |

## Verknüpfungen von Liedinformationen

Basispfad: `/content/songDetailLinks`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Verknüpfung von Liedinformationen anhand der ID abrufen |
| GET | `/songDetail/:songDetailId` | JWT | — | Alle Verknüpfungen einer Liedinformation abrufen |
| GET | `/church/:service` | JWT | Content.Edit | Die Verknüpfungen eines Dienstes (der Wert `service` der Verknüpfung, etwa `CCLI` oder `Spotify`) für jedes Lied in der Bibliothek der Kirche auflisten |
| POST | `/` | JWT | Content.Edit | Verknüpfungen von Liedinformationen erstellen oder aktualisieren (Stapelverarbeitung). Ruft MusicBrainz-Daten automatisch ab, wenn eine Verknüpfung besteht. `400`, wenn der `serviceKey` einer `MusicBrainz`-Verknüpfung keine Aufnahme-ID (eine UUID) ist. Liedinformationen werden zwischen Kirchen geteilt, daher gilt für Aufrufer ohne Server.Admin: Eine bestehende Verknüpfung kann nur geändert werden, solange keine andere Kirche die Lieder dieser Liedinformation verwendet (sonst `403`, ebenso wenn die `id` unbekannt ist oder die `songDetailId` nicht zur gespeicherten Verknüpfung passt); `url` wird auf dem Server aus `service` und `serviceKey` neu erstellt, für die der API bekannten Dienste (etwa `CCLI`, `Spotify` und `YouTube`); und eine Verknüpfung für jeden anderen Dienst oder mit einem `serviceKey`, der leer ist oder Leerzeichen enthält, wird nur auf einer Liedinformation akzeptiert, die keine andere Kirche verwendet (sonst `400`) |
| DELETE | `/:id` | JWT | Content.Edit | Eine Verknüpfung von Liedinformationen löschen. Ohne Server.Admin gibt es `403`, wenn die Verknüpfung nicht existiert oder ihre Liedinformation von Liedern einer anderen Kirche verwendet wird |

## Arrangements

Basispfad: `/content/arrangements`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Ein Arrangement anhand der ID abrufen |
| GET | `/song/:songId` | JWT | Content.Edit | Arrangements eines Liedes abrufen |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Arrangements einer Liedinformation abrufen |
| GET | `/` | JWT | Content.Edit | Alle Arrangements auflisten. Hängen Sie `?summary=1` an, um Liedtexte wegzulassen (wird von den Exporten der Liederseite verwendet, da die vollständige Liste einer großen Bibliothek das Antwortlimit von 6 MB überschreiten kann) |
| POST | `/` | JWT | Content.Edit | Arrangements erstellen oder aktualisieren (Stapelverarbeitung) |
| POST | `/freeShow/missing` | JWT | — | FreeShow-IDs ermitteln, die in der Kirche nicht vorhanden sind. Body: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Ein Arrangement löschen (löscht außerdem die Tonarten; löscht das Lied, wenn keine Arrangements mehr übrig sind) |

## Arrangement-Tonarten

Basispfad: `/content/arrangementKeys`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Arrangement-Tonart mit vollständigen Liededaten für die Präsentationsansicht abrufen |
| GET | `/:id` | JWT | — | Eine Arrangement-Tonart anhand der ID abrufen |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Tonarten eines Arrangements abrufen |
| GET | `/` | JWT | Content.Edit | Alle Arrangement-Tonarten auflisten |
| POST | `/` | JWT | Content.Edit | Arrangement-Tonarten erstellen oder aktualisieren (Stapelverarbeitung) |
| DELETE | `/:id` | JWT | Content.Edit | Eine Arrangement-Tonart löschen |

## Einstellungen

Basispfad: `/content/settings`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Einstellungen des aktuellen Benutzers abrufen |
| GET | `/` | JWT | Settings.Edit | Alle Einstellungen der Kirche abrufen |
| GET | `/public/:churchId` | Public | — | Öffentliche Einstellungen einer Kirche abrufen (als Schlüssel-Wert-Paare zurückgegeben) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Die Einstellungen für automatische Predigtimporte der Kirche auflisten. Jede Einstellung `autoImportSermons` wird als `{ id, churchId, keyName, playlistId }` zurückgegeben, zusätzlich mit ihrem Kanal als `youtubeChannelId` oder `vimeoChannelId`. Mit `playlistId` und `channelId` wird nur der Import für diese Wiedergabeliste und diesen Kanal zurückgegeben (ein leeres Array, wenn es keinen gibt); `type` gibt dann an, ob `channelId` ein `youtube`-Kanal ist, andernfalls wird er als Vimeo-Kanal behandelt |
| POST | `/my` | JWT | — | Benutzereinstellungen speichern (unterstützt den Upload von Bildern als Base64) |
| POST | `/` | JWT | Settings.Edit | Kircheneinstellungen speichern (unterstützt den Upload von Bildern als Base64). Ein Stapel mit der Einstellung `blogFooterHtml` benötigt außerdem Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Eine Benutzereinstellung löschen |

## Vorschau

Basispfad: `/content/preview`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/data/:key` | Public | — | Daten der Streaming-Vorschau einer Kirche anhand des Subdomain-Schlüssels laden (Tabs, Links, Dienste, Predigten) |

## Galerie (Stockfotos)

Basispfad: `/content/stock`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/search` | Public | — | Pexels-Stockfotos durchsuchen. Body: `{ term: "church" }` |

## PraiseCharts

Basispfad: `/content/praiseCharts`

Integration mit PraiseCharts zum Entdecken von Lobpreisliedern und zum Herunterladen von Notenblättern.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/raw/:id` | JWT | — | Rohdaten von PraiseCharts zu einem Lied abrufen. Gibt `{}` zurück, wenn PraiseCharts keine Entsprechung hat |
| GET | `/hasAccount` | JWT | — | Prüfen, ob der Benutzer ein verknüpftes PraiseCharts-Konto hat |
| GET | `/search?q=` | JWT | — | Den PraiseCharts-Katalog durchsuchen |
| GET | `/products/:id?keys=` | JWT | — | Produkte zu einem Lied abrufen (aus der Bibliothek, wenn angemeldet, sonst aus dem Katalog). Gibt `[]` zurück, wenn es keine Entsprechung gibt |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Rohdaten eines Arrangements aus der Bibliothek abrufen |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Eine Datei von PraiseCharts herunterladen (PDF oder ZIP). Gibt `{ redirectUrl }` zurück |
| GET | `/authUrl?returnUrl=` | Public | — | OAuth-Autorisierungs-URL für PraiseCharts abrufen |
| GET | `/access?verifier=&token=&secret=` | JWT | — | OAuth-Verifizierer gegen ein Zugriffstoken tauschen und in den Benutzereinstellungen speichern |
| GET | `/library` | JWT | — | Die PraiseCharts-Bibliothek des Benutzers durchsuchen |

## Support

Basispfad: `/content/support`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/createAudio` | Public | — | SSML mit AWS Polly in eine MP3-Audiodatei umwandeln. Body: `{ ssml: "<speak>...</speak>" }` |

## Verwandte Seiten

- [Architektur des Website-Builders](../../architecture/website-builder.md) -- Wie Seiten, Abschnitte, Elemente, Beiträge und Weiterleitungen in den Apps zusammenspielen
- [Veranstaltungsanmeldungen](../../architecture/registrations.md) -- Datenmodell, Preisgestaltung, Kapazität, Zahlungs-, Rückerstattungs- und Warteliste-Abläufe hinter den Anmelde-Endpunkten
- [Eigener Speicher (Bring-Your-Own Storage)](../../architecture/byos-storage.md) -- Die Speicheranbieter hinter `/content/storage` sowie die Abläufe für Upload und Download von Dateien
- [Mitgliedschafts-Endpunkte](./membership.md) -- Personen, Kirchen, Gruppen, Rollen, Berechtigungen
- [Anwesenheit-Endpunkte](./attendance.md) -- Erfassung von Gottesdiensten und Besuchen
- [Authentifizierung und Berechtigungen](./authentication.md) -- Anmeldeablauf, JWT, Berechtigungsmodell
- [Modulstruktur](../module-structure.md) -- Muster der Code-Organisation
