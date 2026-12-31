---
title: "Anwesenheit-Endpunkte"
description: "Referenz der Anwesenheits-API in B1 Admin und B1 Checkin: Gottesdienste, Gottesdienstzeiten, Sitzungen, Besuche, Check-in und Check-out, Teilnehmerzahlen und Etikettenvorlagen."
---

# Anwesenheit-Endpunkte

<div class="article-intro">

Das Anwesenheitsmodul verwaltet Gottesdienste, Gottesdienstzeiten, Anwesenheitssitzungen, Besuche und Besuchssitzungen sowie Teilnehmerzahlen und Etikettenvorlagen für den Check-in. Es stellt die Infrastruktur bereit, um zu erfassen, wer an welchem Gottesdienst oder Gruppentreffen teilgenommen hat, unterstützt Check-in- und Check-out-Abläufe (einschließlich Textnachrichten an die Erwachsenen im Haushalt eingecheckter Personen) und bietet Auswertungen zu Anwesenheitstrends und Zusammenfassungen. Campus werden jetzt im Mitgliedschaftsmodul verwaltet; die Campus-Routen hier sind nur lesbar.

</div>

**Basispfad:** `/attendance`

## Campus

Basispfad: `/attendance/campuses`

Veraltet und nur lesbar. Campus werden jetzt im Mitgliedschaftsmodul verwaltet: Erstellen, Ändern und Löschen erfolgt über `/membership/campuses` (Settings.Edit), dokumentiert auf der Seite [Mitgliedschafts-Endpunkte](./membership.md). Die beiden folgenden Routen lesen die eigene, eingefrorene Kopie der Campusliste des Anwesenheitsmoduls, die zum Entfernen vorgesehen ist. Neue Integrationen sollten Campus daher ebenfalls über `/membership/campuses` lesen. `POST /attendance/campuses` und `DELETE /attendance/campuses/:id` gibt es nicht mehr.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Campus der Kirche auflisten |
| GET | `/:id` | JWT | — | Einen Campus anhand der ID abrufen |

## Gottesdienste

Basispfad: `/attendance/services`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Gottesdienste auflisten (inklusive Campus-Informationen) |
| GET | `/:id` | JWT | — | Einen Gottesdienst anhand der ID abrufen |
| GET | `/search?campusId=` | JWT | — | Gottesdienste nach Campus-ID suchen |
| POST | `/` | JWT | Services.Edit | Gottesdienste erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Services.Edit | Einen Gottesdienst löschen |

### Beispiel: Gottesdienste nach Campus suchen

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sonntagmorgen"
  }
]
```

## Gottesdienstzeiten {#service-times}

Basispfad: `/attendance/servicetimes`

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Gottesdienstzeiten auflisten. Mit `?serviceId=` filtern. Mit `?include=groups` werden Gruppendaten angehängt. Jede Zeile enthält einen berechneten Wert `checkinOpen` (Boolean; nur `false`, wenn die Gottesdienstzeit einen Check-in-Zeitplan hat, dessen Fenster gerade geschlossen ist). Das Fenster wird in der Zeitzone des Campus des Gottesdienstes gemessen, dann in der Zeitzone der Kirche, dann in der Zeitzone des ersten Campus, der eine hat, und schließlich in `America/New_York` |
| GET | `/:id` | JWT | — | Eine Gottesdienstzeit anhand der ID abrufen |
| GET | `/search?campusId=&serviceId=` | JWT | — | Gottesdienstzeiten nach Campus und Gottesdienst suchen |
| GET | `/public/:churchId` | Public | — | Den Baum aus Campus, Gottesdienst und Zeit für eine Kirche abrufen. Speist das Element `serviceTimes` des Website-Builders |
| POST | `/` | JWT | Services.Edit | Gottesdienstzeiten erstellen oder aktualisieren. Optionale Zeitplanfelder: `dayOfWeek` (0 = Sonntag … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (vor Beginn), `checkinCloseMinutes` (nach Ende). Der Check-in ist nur dann zeitlich begrenzt, wenn sowohl `dayOfWeek` als auch `startTime` gesetzt sind |
| DELETE | `/:id` | JWT | Services.Edit | Eine Gottesdienstzeit löschen |

## Gruppen-Gottesdienstzeiten

Basispfad: `/attendance/groupservicetimes`

Verknüpft Gruppen mit bestimmten Gottesdienstzeiten.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Zuordnungen von Gruppe zu Gottesdienstzeit auflisten. Mit `?groupId=` filtern, um Zuordnungen mit Gottesdienstnamen zu erhalten |
| GET | `/:id` | JWT | — | Eine Zuordnung von Gruppe zu Gottesdienstzeit anhand der ID abrufen |
| POST | `/` | JWT | Services.Edit | Zuordnungen von Gruppe zu Gottesdienstzeit erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Services.Edit | Eine Zuordnung von Gruppe zu Gottesdienstzeit löschen |

## Anwesenheitsdatensätze

Basispfad: `/attendance/attendancerecords`

Stellt schreibgeschützte, aggregierte Ansichten der Anwesenheitsdaten für Auswertungen und Anzeige bereit.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Anwesenheitsdatensätze einer Person laden. `?personId=` ist erforderlich |
| GET | `/my` | JWT | — | Nur für den eigenen Bereich: die Anwesenheitsdatensätze des angemeldeten Mitglieds aus den letzten 12 Monaten, neueste zuerst. Gibt `401` zurück, wenn der Benutzer keiner Person zugeordnet ist. Speist den Abschnitt **Meine Anwesenheit** auf der B1-Me-Seite |
| GET | `/tree` | JWT | — | Den vollständigen Anwesenheitsbaum laden (Campus, Gottesdienste, Gottesdienstzeiten, Gruppen) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Daten zum Anwesenheitstrend mit optionalen Filtern laden |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Gruppenanwesenheit für einen Gottesdienst in einer bestimmten Woche laden |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Übersicht der Anwesenheit je Gruppe über Sitzungen, die in den letzten `weeks` Wochen liegen (Standard 13, mindestens 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` ist die Anzahl der Besuche pro Sitzung, auf eine Nachkommastelle gerundet. Gruppen ohne Sitzung im Zeitraum werden ausgelassen |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Für jede Gruppe, die der Gottesdienstzeit zugewiesen ist, `{ groupId, sessionId, attendanceCount }` für das Datum zurückgeben (`date` im Format `YYYY-MM-DD`; `sessionId` ist null, wenn die Gruppe keine Sitzung hat). Speist den Dialog **Wer braucht noch Anwesenheit?** in B1Admin |
| GET | `/engagement?start=&end=` | JWT | Attendance.View und People.View | Engagement-Übersicht für einen Datumsbereich (`start`/`end` sind `YYYY-MM-DD`, beide inklusive), verglichen mit dem gleich langen Zeitraum davor. Gibt `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }` zurück. Ehrenamtsdaten (`ministries`, das Feld `volunteer` jeder Person) werden nur gefüllt, wenn der Aufrufer außerdem Plans.Edit hat; andernfalls ist `hasServing` `false` und `volunteer` `null`. Ein fehlendes oder ungültiges Datum oder ein Bereich außerhalb von 1–366 Tagen liefert `400`; fehlende Berechtigungen liefern `403`. Unterstützt den Tab **Engagement** von B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Anwesenheitsdatensätze mit Filtern suchen (Campus, Gottesdienst, Gottesdienstzeit, Gruppe, Datumsbereich) |

### Beispiel: Anwesenheitstrend

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sitzungen

Basispfad: `/attendance/sessions`

Gruppenleiter können Sitzungen für die Gruppen, die sie leiten, erstellen und aktualisieren, und die Mitglieder und Leiter einer Gruppe können deren Sitzungen auflisten, ohne eine Anwesenheitsberechtigung zu besitzen.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | Alle Sitzungen auflisten. Mit `?groupId=` filtern (inklusive Namen) oder mit `?serviceTimeId=&date=` für eine Gottesdienstzeit an einem Tag (`date` im Format `YYYY-MM-DD`, sonst `400`; wird ignoriert, wenn `groupId` gesendet wird). Ohne Attendance.View muss der Aufrufer die `groupId` einer Gruppe übergeben, der er angehört oder die er leitet |
| GET | `/:id` | JWT | Attendance.View | Eine Sitzung anhand der ID abrufen |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Sitzungen erstellen oder aktualisieren. Gruppenleiter können Sitzungen ihrer eigenen Gruppen speichern |
| DELETE | `/:id` | JWT | Attendance.Edit | Eine Sitzung löschen |

## Besuche

Basispfad: `/attendance/visits`

Verwaltet einzelne Besuchsdatensätze (eine Person nimmt an einem bestimmten Datum teil) und stellt den Check-in-Ablauf bereit.

Ein B1Checkin-Tablet, das als verwaltete Station registriert ist, authentifiziert sich mit einem `b1s_`-Stationsschlüssel statt mit einem Benutzer-JWT (siehe [Verwaltete Check-in-Stationen](../../architecture/check-ins.md#managed-check-in-stations)). Ein Stationsschlüssel wird nur auf den Kiosk-Routen akzeptiert, die sein Modus erlaubt: `GET /checkin`, `/active`, `/code/:code` und `/availability` sowie `POST /checkin` und `/checkout`. `/station`, `/move`, `/correct` sowie die Routen `/attendance/checkin/page` und `/broadcast` lehnen ihn immer ab.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Alle Besuche auflisten. Mit `?personId=` filtern |
| GET | `/:id` | JWT | Attendance.View | Einen Besuch anhand der ID abrufen. `404`, wenn er nicht existiert |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Check-in-Daten für Personen bei einem Gottesdienst laden. Gibt Besuche mit Besuchssitzungen vom zuletzt erfassten Datum zurück |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Aktuelle Besuche (siehe [unten](#current-visits)), die noch nicht ausgecheckt sind, für eine durch Kommas getrennte Liste von Personen-IDs. Jeder Besuch enthält seine `visitSessions`, jeweils mit ihrer `session`. `400`, wenn `peopleIds` leer ist |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Aktuelle Besuche (siehe [unten](#current-visits)), die noch nicht ausgecheckt sind und den Sicherheitscode `code` tragen (Groß-/Kleinschreibung wird nicht beachtet), mit `visitSessions` und deren `session`. Wird beim Check-out verwendet, um alle zu finden, die unter einem Code eingecheckt wurden |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Die Erwachsenen im Haushalt der Person des Besuchs (Haushaltsmitglieder, deren Rolle nicht `Child` ist): `[{ personId, name, mobilePhone }]`. Gibt `[]` zurück, wenn der Besuch nicht gefunden wird |
| POST | `/` | JWT | Attendance.Edit | Besuche erstellen oder aktualisieren |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Check-in-Daten übermitteln. Aktualisiert die Besuche des Haushalts für den Tag direkt, indem Besuchssitzungen hinzugefügt, geändert und entfernt werden, sodass sie dem Gesendeten entsprechen. Bereits ausgecheckte Besuche werden nie verändert. `attendance.recorded` wird nur für neue Anwesenheit ausgelöst. Gibt `{ streaks, securityCode }` zurück: `streaks` ordnet jeder Personen-ID aus `peopleIds` ihre Anzahl aufeinanderfolgender Wochen mit Anwesenheit zu, bis einschließlich dieser Woche, und `securityCode` ist der 4-stellige Code für diesen Stapel (ein erneuter Check-in behält den Code, den diese Personen heute bereits haben, wenn die Anfrage ihn zurückschickt) |
| GET | `/availability?serviceId=` | JWT oder Stationsschlüssel | Attendance.Checkin oder Attendance.Edit | Raumstatus für jede Gruppe, die zu den Zeiten des Gottesdienstes geplant ist: `[{ id, closed, full }]`. `full` ist wahr, wenn die Gruppe eine Kapazität hat und die heutigen aktiven Check-ins über alle Gottesdienste sie erreichen. Die Raumauswahl am Kiosk fragt sie alle 30 Sekunden ab. `400` ohne `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View oder Attendance.Edit | Live-Aufsichtsdaten für einen Gottesdienst an einem Tag (`date` ist `YYYY-MM-DD`, Standard heute): `{ rooms, times, visits, date, today }`. Jeder Raum ist `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, wobei `total` und `volunteers` die heutigen aktiven Check-ins dieser Gruppe über alle Gottesdienste zählen. `visits` enthält jeden Besuch für den Gottesdienst an diesem Tag, ausgecheckt oder nicht, neueste zuerst, mit `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` und ihren `visitSessions`; Sicherheitscodes sind nie enthalten. Unterstützt den Tab **Live Check-in** von B1Admin. `400` ohne `serviceId` oder mit fehlerhaftem Datum |
| POST | `/correct` | JWT | Attendance.Edit | Ändert den Check-in-Typ eines aktiven Besuchs von heute. Body: `{ visitId, personId, from, to }`, wobei `from` und `to` verschiedene Werte von `member`, `guest` oder `volunteer` sind (ein Besuch ohne Typ zählt als `member`). Gibt `{ corrected: true }` zurück. `409`, wenn der Besuch nicht mehr aktiv ist oder sein Typ nicht `from` ist |
| POST | `/move` | JWT | Attendance.Edit | Verschiebt die Sitzung eines aktiven Besuchs in eine andere Gruppe zur selben Gottesdienstzeit. Body: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` ist die ID der visitSession). Führt die Kapazitäts- und Verhältnisprüfung nur für das Ziel aus (Verhältniswarnungen im Warnmodus werden nicht bestätigt, sodass sie den Umzug ablehnen), zeigt dann die visitSession auf die Sitzung der Zielgruppe für heute um, wobei sie bei Bedarf erstellt wird. Besuch und Sicherheitscode bleiben unverändert. Gibt `{ moved: true }` zurück. `400`, wenn die Zielgruppe zu dieser Gottesdienstzeit nicht geplant ist; `409`, wenn der Besuch nicht mehr existiert, die Person bereits in dieser Gruppe ist oder die Prüfung ablehnt |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Besuche auschecken. Body: `{ visitIds, checkedOutBy?, checkedOutById? }`. Setzt `checkoutTime` für jeden Besuch auf die aktuelle Zeit und speichert, wer sie abgeholt hat (ein `checkedOutBy`, das mit `OVERRIDE: ` beginnt, wird auf seine ersten 210 Zeichen gekürzt und mit ` [station <apiKeyId>]` oder ` [staff <userId>]` ergänzt), sendet pro Besuch einen Webhook `attendance.checkout` und gibt die aktualisierten Besuche zurück. Ein leeres `visitIds` gibt `[]` zurück. `409` mit `{ error, notAuthorized: true }`, wenn `checkedOutBy` oder `checkedOutById` jemandem entspricht, den der Haushalt als nicht zur Abholung berechtigt markiert hat, und `checkedOutBy` nicht mit `OVERRIDE: ` beginnt; es wird niemand ausgecheckt |
| DELETE | `/:id` | JWT | Attendance.Edit | Einen Besuch löschen |

### Beispiel: Check-in-Ablauf

**Schritt 1 -- Vorhandene Check-in-Daten laden:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**Schritt 2 -- Check-in übermitteln:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

Wenn eine angefragte Gottesdienstzeit einen Check-in-Zeitplan hat und dessen Fenster geschlossen ist (gemessen in derselben Reihenfolge der Zeitzonen, die bei `checkinOpen` gilt, zuerst Campus), wird nichts gespeichert und die Antwort lautet `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Verstöße gegen Kapazität und Betreuungsschlüssel führen ebenfalls zu 409 (`error: "capacity"` oder `"ratio"`). Sitzungen, die eine Person bereits heute hat (bei jedem Check-in erneut übermittelt), überspringen die Fensterprüfung. So kann ein Haushalt eine offene Gottesdienstzeit hinzufügen, nachdem das Fenster einer früheren Zeit bereits geschlossen ist.

### Welche Besuche als aktuell gelten {#current-visits}

„Heute“ in den Check-in-Routen ist das Kalenderdatum, an dem der Gottesdienst stattfindet (zuerst die Zeitzone des Campus, dann die der Gemeinde), nicht das Datum des Servers. Ein noch offener Besuch gilt auch 12 Stunden nach dem Check-in als aktuell, damit Kinder von einer Veranstaltung abgeholt werden können, die über Mitternacht hinausgeht.

## Besuchssitzungen

Basispfad: `/attendance/visitsessions`

Verwaltet die Zuordnung zwischen Besuchen und Sitzungen (welche konkrete Sitzung eine Person bei einem Besuch besucht hat). Stellt außerdem einen Schnell-Erfassungsendpunkt und einen Download-/Exportendpunkt bereit.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | Besuchssitzungen auflisten. Mit `?sessionId=` filtern. Gruppenleiter können Besuchssitzungen ihrer eigenen Gruppen einsehen |
| GET | `/:id` | JWT | Attendance.View | Eine Besuchssitzung anhand der ID abrufen |
| GET | `/download/:sessionId` | JWT | Attendance.View | Anwesenheit für eine Sitzung herunterladen (gibt Namen der Personen mit Status „anwesend“/„abwesend“ zurück) |
| POST | `/` | JWT | Attendance.Edit | Besuchssitzungen erstellen oder aktualisieren |
| POST | `/log` | JWT | Attendance.Edit oder Gruppenleiter | Schnell die Anwesenheit einer Person für eine Sitzung erfassen. Fügt nichts hinzu, wenn die Person an diesem Tag bereits einen Eintrag für diese Sitzung bei einem ihrer Besuche hat; andernfalls wird bei Bedarf ein Besuch erstellt. Gruppenleiter können die Anwesenheit für ihre eigenen Gruppen erfassen |
| DELETE | `/:id` | JWT | Attendance.Edit | Eine Besuchssitzung anhand der ID löschen |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit oder Gruppenleiter | Entfernt eine Person aus einer Sitzung. Löscht jede Besuchssitzung der Person für diese Sitzung (einschließlich Duplikaten) sowie alle Besuche der Person, die danach keine Sitzungen mehr haben. Gruppenleiter können die Anwesenheit für ihre eigenen Gruppen entfernen |

### Beispiel: Anwesenheit schnell erfassen

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### Beispiel: Anwesenheit einer Sitzung herunterladen

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Check-in

Basispfad: `/attendance/checkin`

Unterstützende Routen für den Check-in: die Kircheneinstellungen, die ein Kiosk benötigt, und Textnachrichten an die Erwachsenen eingecheckter Personen. Die Textrouten werden aus dem Reiter **Live Check-in** von B1Admin aufgerufen (Eltern rufen, Notfall-Rundnachricht); der B1Checkin-Kiosk sendet keine Texte mehr, und Stationsschlüssel können nur `GET /settings` aufrufen. Nachrichten werden über den SMS-Anbieter der Kirche an die Mobilnummer jedes Erwachsenen im Haushalt der Person gesendet (Haushaltsmitglieder, deren Rolle nicht `Child` ist). Erwachsene ohne Mobilnummer oder mit abgemeldeten Textnachrichten werden übersprungen, eine Nummer, die mehrere Erwachsene teilen, wird nur einmal angeschrieben, und eine Anfrage erreicht höchstens 500 Nummern. Jeder Versand wird als gesendete Textnachricht mit Zustellprotokollen je Empfänger gespeichert. Siehe [Check-ins](../../architecture/check-ins.md), wie der Check-in zusammenspielt.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | Die Kircheneinstellungen, die ein Kiosk benötigt: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` ist `null` und `checkinAnnouncement` ist `""`, wenn nichts festgelegt ist |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Den Haushaltserwachsenen einer eingecheckten Person eine Nachricht senden. Body: `{ visitId, message }` (`message` bis zu 480 Zeichen). Gibt `{ sent, failed, skippedOptedOut, skippedNoPhone }` zurück. `400`, wenn ein Feld fehlt, die Nachricht zu lang ist oder die Kirche keinen SMS-Anbieter hat; `404`, wenn der Besuch nicht gefunden wird |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Den Haushaltserwachsenen aller Personen senden, die noch bei einem Gottesdienst eingecheckt sind (heutige Besuche für `serviceId` ohne Check-out-Zeit). Body: `{ serviceId, message }` (`message` bis zu 480 Zeichen). Gibt `{ sent, failed, skippedOptedOut, skippedNoPhone }` zurück, mit `sent: 0`, wenn niemand eingecheckt ist. Begrenzt auf 10 Rundnachrichten pro Kirche und Stunde (`429`); `400` aus den gleichen Gründen wie bei `/page` |

## Teilnehmerzahlen

Basispfad: `/attendance/headcounts`

Manuell erfasste Teilnehmerzahlen: eine Anzahl von Personen für einen Gottesdienst, eine Gottesdienstzeit oder eine Gruppe an einem Datum.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Teilnehmerzahlen auflisten, neueste Daten zuerst. Mit `?serviceTimeId=` oder `?groupId=` filtern. Die ungefilterte Liste enthält außerdem `serviceName` und `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Eine Teilnehmerzahl anhand der ID abrufen |
| POST | `/` | JWT | Attendance.Edit | Teilnehmerzahlen erstellen oder aktualisieren (Stapel). Jedes Element braucht `headcountDate`, einen ganzzahligen `value` von null oder mehr und mindestens eines von `serviceId`, `serviceTimeId` oder `groupId` (`campusId` ist optional); sonst `400`. Neue Zeilen speichern den Aufrufer als `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Eine Teilnehmerzahl löschen |

## Etikettenvorlagen

Basispfad: `/attendance/labeltemplates`

Gestaltbare Etikettenlayouts für den Check-in. Jede Vorlage hat einen `name`, `labelType`, `width`, `height`, `content` und ein Kennzeichen `isDefault`; eine Kirche hat höchstens eine Standardvorlage je `labelType`.

| Methode | Pfad | Authentifizierung | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Die Etikettenvorlagen der Kirche auflisten, nach Name sortiert |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Eine Etikettenvorlage anhand der ID abrufen |
| POST | `/` | JWT | Attendance.Edit | Etikettenvorlagen erstellen oder aktualisieren (Stapel). Beim Speichern einer Vorlage mit gesetztem `isDefault` wird `isDefault` bei den übrigen Vorlagen der Kirche mit demselben `labelType` entfernt |
| DELETE | `/:id` | JWT | Attendance.Edit | Eine Etikettenvorlage löschen |

## Verwandte Seiten

- [Check-ins](../../architecture/check-ins.md) — Wie der Check-in über Kiosk-, Mitglieder- und Admin-Apps zusammenarbeitet
- [Mitgliedschafts-Endpunkte](./membership.md) — Personen, Gruppen, Rollen und Kirchenverwaltung
- [Authentifizierung und Berechtigungen](./authentication.md) — Anmeldeablauf, JWT, Berechtigungsmodell
- [Modulstruktur](../module-structure.md) — Muster der Code-Organisation
