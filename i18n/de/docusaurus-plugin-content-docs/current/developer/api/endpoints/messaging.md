---
title: "Messaging-Endpunkte"
description: "Referenz der API-Endpunkte für Nachrichten bei ChurchApps: Unterhaltungen, Regeln für den Zugriff auf Notizen, Benachrichtigungen, Erinnerungen, Web Push, Texting, E-Mail-Vorlagen und Geräte."
---

# Messaging-Endpunkte

<div class="article-intro">

Das Messaging-Modul verwaltet Echtzeit-Unterhaltungen, Chat-Nachrichten, Push-Benachrichtigungen (mobil und Web Push im Browser), geplante Erinnerungen, SMS- und E-Mail-Zustellung, WebSocket-Verbindungen, private Nachrichten, Geräteregistrierung und Texting-Anbieter. Es stellt die Kommunikationsschicht bereit, die in allen ChurchApps-Anwendungen sowohl für den Live-Chat im Stream als auch für asynchrone Benachrichtigungen genutzt wird.

</div>

**Basispfad:** `/messaging`

## Unterhaltungen {#conversations}

Basispfad: `/messaging/conversations`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | Lädt Unterhaltungen anhand kommagetrennter IDs mit erster und letzter Nachricht |
| GET | `/messages/:contentType/:contentId` | JWT | — | Lädt Unterhaltungen für einen Inhalt mit paginierten Nachrichten (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Ruft Beitrags-Unterhaltungen für die Gruppen des aktuellen Benutzers ab. Private Nachrichten-Threads werden nie einbezogen |
| GET | `/posts/group/:groupId` | JWT | — | Ruft Beitrags-Unterhaltungen für eine bestimmte Gruppe ab |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Neueste Notizen aller Datensätze für die Seite Notizen im B1 Admin. `section` ist `people`, `groups`, `events` oder `workflows` (sonst 400); `limit` ist standardmäßig 25 (maximal 100); `before` ist der Cursor der vorherigen Seite. Jede Notiz besteht weiterhin die Regel ihres eigenen Typs (Berechtigung Personen bearbeiten / vertrauliche Notizen, Leiter der Gruppe, Veranstaltungsbetrachter, Betrachter von Workflow-Karten), sodass Aufrufer nur Notizen sehen, die sie öffnen dürften. Der Notiztext wird auf 300 Zeichen gekürzt |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Nachrichtenanzahl für Diskussionen zu Veranstaltungsanfragen: eine Zeile `{ eventId, postCount }` pro Anfrage mit einem Verlauf. Bis zu 200 kommagetrennte Veranstaltungs-IDs. Kalendermitarbeitende (Content Edit oder Calendars Admin) erhalten jede ID; alle anderen nur die Anfragen, die sie selbst gestellt haben |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Ruft die aktuelle Unterhaltung für einen Inhalt ab oder erstellt sie (entschlüsselt contentId automatisch) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Lädt Unterhaltungen nach Inhaltstyp und ID |
| GET | `/:churchId/:id` | Public | — | Lädt eine einzelne Unterhaltung nach ID |
| POST | `/` | JWT | — | Erstellt oder aktualisiert Unterhaltungen (Stapel). Um eine mit einer `groupId` zu starten, muss der Aufrufer dieser Gruppe angehören oder `content.edit` haben |
| POST | `/start` | JWT | — | Startet eine neue Unterhaltung mit einer ersten Kommentarnachricht. Dieselben Regeln wie bei `POST /` |
| POST | `/ensure` | JWT | — | Holt oder erstellt den öffentlichen Live-Stream-Chatraum für die Gemeinde des Aufrufers. Body: `{ contentType, contentId }`, wobei `contentType` `streamingLive` sein muss. Gibt die aktuelle Unterhaltung für diese `contentId` zurück und erstellt sie (öffentlich, anonyme Beiträge erlaubt), falls keine existiert. `401` ohne angemeldeten Benutzer, bei einem anderen `contentType` oder wenn `contentId` fehlt |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Löscht eine Unterhaltung |

### Zugriffskontrolle für private Nachrichten {#private-message-access-control}

Unterhaltungen mit `contentType: "privateMessage"` können nur von den beiden Personen in ihnen gelesen werden, und nur diese beiden können dort posten. Keine Berechtigung gewährt Zugriff, auch nicht `content.edit`: Mitarbeitende können eine private Nachricht oder ihren Thread über keine Route auf dieser Seite lesen, bearbeiten oder löschen. Solche Aufrufe erhalten `401`, und Routen, die Listen zurückgeben, lassen private Threads aus. `GET /current/:churchId/privateMessage/:contentId` gibt immer `401` zurück; öffnen Sie einen Thread stattdessen über seine Unterhaltungs-ID.

### Zugriffskontrolle für Personennotizen {#person-notes-access-control}

Unterhaltungen mit `contentType: "person"` (der Reiter Notizen eines Personendatensatzes) oder `contentType: "personConfidential"` (der Abschnitt Vertrauliche Notizen) sind bei jedem Lese- und Schreibpfad geschützt, auch bei den oben genannten öffentlichen Routen, die für diese Inhaltstypen mit `401` antworten. `person` erfordert die Berechtigung MembershipApi **Personen / Bearbeiten**; `personConfidential` erfordert **Personen / Vertrauliche Notizen anzeigen**. Bei eingeschränkten API-Schlüsseln deckt `people:write` beide Aktionen ab (der Benutzer des Schlüssels muss weiterhin die zugrunde liegende Rollenberechtigung besitzen).

### Zugriffskontrolle für Gruppen- und Veranstaltungsnotizen {#group-and-event-notes-access-control}

Zwei weitere Notiz-Inhaltstypen sind auf die gleiche Weise bei jedem Lese- und Schreibpfad geschützt (einschließlich der oben genannten öffentlichen Routen) und stehen nie für anonyme Beiträge offen:

- **`groupNote`** (`contentId` = Gruppen-ID) -- der Feed **Leiternotizen** einer Gruppe. Nur die Leiter dieser Gruppe (`leaderGroupIds` im JWT) können lesen oder schreiben. Keine Mitarbeiterberechtigung gewährt Zugriff, auch nicht `content.edit` und die Berechtigungen für Gruppenmitgliedschaften.
- **`eventNote`** (`contentId` = Veranstaltungs-ID) -- die Notizen zu einer Kalenderveranstaltung. Mitarbeiter mit `content.edit` oder **Kalender / Administrator** können immer lesen und schreiben. Ansonsten richtet sich der Zugriff nach `notesViewRole` (Lesen) und `notesPostRole` (Schreiben) der Veranstaltung: `staff` (der Standard, wenn das Feld `null` ist) lässt niemand anderen zu, `leaders` lässt Leiter der Gruppe der Veranstaltung zu, und `members` lässt Mitglieder und Leiter der Veranstaltungsgruppe zu. Eine Veranstaltung ohne `groupId` ist nur für Mitarbeiter zugänglich.

### Zugriffskontrolle für Notizen zu Workflow-Karten {#workflow-card-notes-access-control}

Unterhaltungen mit `contentType: "workflowCard"` (die Notizen zu einer Workflow-Karte, wobei `contentId` die Aufgaben-ID der Karte ist) sind nur für Personen lesbar und beschreibbar, die diese Karte öffnen dürfen: ein Benutzer mit der Berechtigung DoingApi **Aufgaben / Anzeigen** oder die Person bzw. Gruppe, der die Karte zugewiesen, von der sie erstellt oder für die sie bestimmt ist. Alle anderen erhalten bei jedem Lesepfad `401`, einschließlich der oben genannten öffentlichen Routen. Die Unterhaltung einer Karte wird über die Karte selbst mit `POST /doing/tasks/:id/conversation` angehängt (Body `{ "conversationId": "..." }`; die zuerst angehängte Unterhaltung gewinnt), was die Bearbeiter der Karte und ihr Verantwortlicher aufrufen dürfen.

### Beispiel: Eine Unterhaltung starten {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Nachrichten {#messages}

Basispfad: `/messaging/messages`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | Lädt alle Nachrichten einer Unterhaltung |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Lädt alle Nachrichten einer Unterhaltung (öffentlicher Nachholmechanismus für Live-Chat) |
| GET | `/:churchId/:id` | Public | — | Lädt eine einzelne Nachricht nach ID |
| POST | `/` | JWT | — | Speichert Nachrichten (Stapel). Sendet Echtzeit-Updates und löst Benachrichtigungen aus. Eine neue Nachricht wird immer als angemeldete Person gespeichert, unabhängig davon, welche `personId` gesendet wird. Das Aktualisieren einer bestehenden Nachricht erfordert, dass man ihr Autor ist oder `content.edit` besitzt (bei einer privaten Nachricht nur der Autor); Autor und Unterhaltung können nicht geändert werden. `404`, wenn die Nachricht nicht gefunden wird |
| POST | `/send` | Public | — | Sendet Nachrichten (Stapel, öffentlich). Sendet Echtzeit-Updates über WebSocket und löst Benachrichtigungen aus |
| POST | `/setCallout` | JWT | — | (veraltet) Sendet eine Hinweisnachricht in Echtzeit. Kein aktiver Client; der Live-Stream-Chat zeigt Hinweise nicht mehr an |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Einen Chat-Anhang starten. Body: `{ conversationId, fileName, mimeType, size }`. Eine PDF-, JPG- oder PNG-Datei mit bis zu 10 MB, nur in Gesprächen des Typs `group`, `groupAnnouncement` und `privateMessage`, und nur, wenn die Gemeinde Google Drive, Dropbox oder OneDrive verbunden hat. Gibt `{ upload, uploadToken, fileName }` zurück; der Browser sendet die Datei an `upload`. `400` mit `unsupported_file_type`, `file_too_large`, `storage_not_connected` oder `storage_provider_error`; `401`, wenn der Aufrufer dort nicht posten darf; `429` nach 60 Uploads in einer Stunde |
| POST | `/attachments` | JWT | Can post to the conversation | Die hochgeladene Datei registrieren. Body: `{ conversationId, uploadToken, fileName }`. Größe und erste Bytes werden geprüft, und eine fehlerhafte Datei wird entfernt (`400` `invalid_file`). Gibt `{ id, fileName, fileType, size }` zurück. Setzen Sie einen Link zu `/mobile/attachment/{id}` auf der B1-Website der Gemeinde in den `content` der Nachricht |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Ruft `{ url, fileName, fileType }` ab, um einen Anhang zu öffnen. Dropbox- und OneDrive-Links sind nur kurz gültig. `401`, wenn der Aufrufer das Gespräch nicht lesen darf; `404`, wenn die Datei nicht mehr existiert |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Schaltet eine Emoji-Reaktion des aktuellen Benutzers um. Body: `{ emoji }`. Fügt die Reaktion hinzu oder entfernt sie, wenn der Aufrufer mit diesem Emoji bereits reagiert hat, und sendet ein Ereignis `reaction` an die Unterhaltung. Gibt `{ messageId, emoji, added }` zurück. Erlaubt für Gruppenmitglieder in den Feeds ihrer Gruppe (auch in Feeds, in die sie nicht schreiben können), die beiden Personen einer privaten Nachricht, Gastgeber mit `chat.host` im Gastgeber-Chat, alle, die zu dieser Notiz schreiben oder die Workflow-Karte bzw. Aufgabe öffnen können, jeden angemeldeten Gemeindebenutzer in einem öffentlichen Live-Stream-Raum und Mitarbeiter mit `content.edit` überall außer in privaten Nachrichten; sonst `401`. `400` ohne `emoji`; `404`, wenn die Nachricht oder ihre Unterhaltung nicht gefunden wird |
| DELETE | `/:id` | JWT | Author or moderator | Löscht eine Nachricht und sendet die Löschung in Echtzeit. `404`, wenn die Nachricht nicht gefunden wird; `401`, wenn der Aufrufer weder Autor ist noch sie moderieren darf. Siehe [Moderation von Nachrichten](#message-moderation) |

### Moderation von Nachrichten {#message-moderation}

Das Löschen einer Nachricht ist erlaubt für:

- den Autor der Nachricht;
- Mitarbeiter mit `content.edit` (überall in der Gemeinde außer in privaten Nachrichten);
- **Gruppenleiter** bei Unterhaltungen mit `contentType` `group` oder `groupAnnouncement`, deren `contentId` eine Gruppe ist, die sie leiten (`leaderGroupIds` im JWT).

Diskussionen zu Veranstaltungsanfragen (`contentType` `eventRequest`, `contentId` die Veranstaltungs-ID) werden nur von Kalendermitarbeitenden (Content Edit oder Calendars Admin) und der Person gelesen und geschrieben, die die Veranstaltung angefragt hat. Sie sind von den Veranstaltungsnotizen `eventNote` getrennt. Die anfragende Person kann nur ihre eigenen Nachrichten löschen; Kalendermitarbeitende können jede Nachricht im Verlauf löschen.

Unterhaltungen über Personennotizen (`person` / `personConfidential`) werden nie von Leitern moderiert -- sie folgen stattdessen den Notizberechtigungen (`people.edit`, `people.viewConfidentialNotes`).

Leiter dürfen nur löschen, nicht bearbeiten: Das Umschreiben der Nachricht eines anderen Mitglieds bleibt auf den Autor und Mitarbeiter mit `content.edit` beschränkt.

### Beispiel: Eine Nachricht senden {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Private Nachrichten {#private-messages}

Basispfad: `/messaging/privatemessages`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lädt alle privaten Nachrichten des aktuellen Benutzers (inklusive letzter Nachricht je Unterhaltung; markiert alle als gelesen) |
| GET | `/existing/:personId` | JWT | — | Findet eine bestehende private Unterhaltung mit einer bestimmten Person |
| GET | `/:id` | JWT | — | Lädt eine private Nachricht nach ID (löscht die Benachrichtigung, wenn sie an den aktuellen Benutzer adressiert ist) |
| POST | `/` | JWT | — | Sendet private Nachrichten (Stapel). Löst eine Push-Benachrichtigung an den Empfänger aus |
| DELETE | `/:id` | JWT | Sender or recipient | Löscht den Datensatz einer privaten Nachricht (die Zeile, die die beiden Personen mit ihrer Unterhaltung verbindet). Nur die beiden Teilnehmer dürfen dies aufrufen. Gibt `{ success: true }` zurück. `404`, wenn er nicht gefunden wird; `401` für alle anderen |

## Benachrichtigungen {#notifications}

Basispfad: `/messaging/notifications`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Ruft die Anzahl ungelesener Benachrichtigungen des aktuellen Benutzers ab |
| GET | `/my` | JWT | — | Lädt alle Benachrichtigungen des aktuellen Benutzers (markiert alle als gelesen) |
| GET | `/:churchId/person/:personId` | JWT | — | Lädt Benachrichtigungen für eine bestimmte Person |
| GET | `/:churchId/:id` | JWT | — | Lädt eine Benachrichtigung nach ID |
| POST | `/` | JWT | — | Erstellt oder aktualisiert Benachrichtigungen (Stapel) |
| POST | `/create` | JWT | `messaging.admin` | Erstellt Benachrichtigungen für mehrere Personen. Body: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Markiert alle Benachrichtigungen einer Person als gelesen |
| POST | `/sendTest` | JWT | — | Sendet eine Test-Push-Benachrichtigung. Body: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Erstellt eine Benachrichtigung für eine Person in der Gemeinde des Aufrufers. Body: `{ personId, contentType, contentId, message }`. Der Aufrufer wird als die Person vermerkt, die sie ausgelöst hat. Eine `churchId` oder `triggeredByPersonId` im Body wird nicht gelesen |
| DELETE | `/my` | JWT | — | Löscht alle Benachrichtigungen des aktuellen Benutzers. Die verborgenen Einträge, die ungelesene private Nachrichten verfolgen, bleiben erhalten |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Löscht eine Benachrichtigung |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Zählt, wie viele Mitglieder einer Gruppe ein Push erreichen würde |
| GET | `/churchPreview` | JWT | `content.edit` | Zählt, wie viele Personen ein Push an alle mit der App erreichen würde |
| POST | `/group/send` | JWT | `groupMembers.edit` | Sendet sofort ein Push an die Mitglieder einer Gruppe |

### Beispiel: Benachrichtigungen erstellen {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Geplante Benachrichtigungen {#scheduled-notifications}

Basispfad: `/messaging/scheduledNotifications`

Im Voraus geplante Pushes. `audience` ist `church` (alle mit der App; erfordert `content.edit`) oder `group` (erfordert `groupMembers.edit` und eine `groupId`). Der Titel ist auf 80 Zeichen begrenzt, die Nachricht auf 240. Eine fällige Zeile wird vom Minuten-Timer gesendet.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Listet geplante und kürzlich versendete Benachrichtigungen der Gemeinde auf |
| POST | `/` | JWT | per audience | Erstellt eine geplante Benachrichtigung oder aktualisiert eine, wenn `id` gesetzt ist. Body: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Die Aktualisierung einer nicht mehr ausstehenden gibt 409 zurück |
| POST | `/:id/sendNow` | JWT | per audience | Sendet eine ausstehende Benachrichtigung sofort. Gibt 409 zurück, wenn sie bereits gesendet, storniert wurde oder gerade gesendet wird |
| DELETE | `/:id` | JWT | per audience | Storniert eine ausstehende Benachrichtigung oder entfernt eine gesendete, fehlgeschlagene oder stornierte aus der Liste. Gibt 409 zurück, während sie gesendet wird |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Entfernt alle gesendeten, fehlgeschlagenen und stornierten Benachrichtigungen für die Zielgruppen, an die der Benutzer senden darf. Gibt `{ deleted }` zurück |

## Erinnerungen

Basispfad: `/messaging/reminders`

Erinnerungsdefinitionen legen fest, wann die Erinnerungs-Engine die Personen benachrichtigt, die einer Entität zugeordnet sind. `entityType` ist `event`, `plan` oder `task`; jeder andere Wert ergibt `400`. Eine Definition gehört entweder zu einer Entität (`/:entityType/:entityId`) oder zu einem Bereich, dessen Entitäten sie alle erben (`/scope/:entityType/:scopeId`, verwendet für Dienst-Erinnerungen je Planungstyp). Beim Speichern einer Definition werden ihre ausstehenden Versände, die noch in der Zukunft liegen, storniert und neue sofort geplant. Siehe [Architektur der Benachrichtigungen und Erinnerungen](../../architecture/notifications.md) für die Engine, die Zustellkanäle und die Einstellungsregeln.

Body der Definition: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` sind Minuten vorher (ein Array oder eine kommagetrennte Zeichenkette wie `1440,60`; Standard `1440`), und jede Sendezeit ist das Datum des Vorkommens um `sendLocalTime` (`HH:MM` oder `HH:MM:SS`, Standard 9:00) minus den Versatz. `timeZone` ist eine IANA-Zeitzone und fällt auf die der Gemeinde zurück. `channels` ist ein Array oder eine kommagetrennte Liste aus `push`, `email`, `in_app` und `sms`. `enabled` ist standardmäßig `true`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Listet die für eine Entität gespeicherten Erinnerungsdefinitionen auf |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Listet die für einen Bereich gespeicherten Definitionen auf |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Zeigt eine Vorschau einer Veranstaltungserinnerung vor dem Speichern: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` ist `registrants` oder `group`, `unlinkedAttendeeCount` zählt angemeldete Teilnehmende ohne Personendatensatz (nur im Bereich Anmeldungen), und `nextFires` listet bis zu fünf Sendezeitpunkte (ISO) für Vorkommen in den nächsten 14 Tagen. Standardwerte: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, die Zeitzone der Gemeinde. Eine unbekannte Veranstaltung gibt null Zählungen mit `scope: "none"` zurück |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Die 50 neuesten Erinnerungsvorkommen der Gemeinde (ausstehend, gesendet, storniert oder fehlgeschlagen), neueste Sendezeit zuerst |
| GET | `/mute?entityType=` | JWT | — | Die eigenen Stummschaltungen des aktuellen Benutzers je Entität, optional auf einen `entityType` eingeengt (zum Beispiel `group`). `[]`, wenn der Benutzer keiner Person zugeordnet ist |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Erstellt oder aktualisiert die Erinnerungsdefinition der Entität (eine vorhandene Definition wird überschrieben). Das Hinzufügen des Kanals `sms` zu einer Definition, die noch keine Textnachrichten sendet, erfordert außerdem `texting.send`, sonst `401`. Gibt die gespeicherte Definition zurück |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Erstellt oder aktualisiert eine Definition auf Bereichsebene. Ein Bereich enthält eine Erinnerung und daneben höchstens eine Warnung zu Leiterlücken (`recipientMode: "leaderGaps"`); der `recipientMode` im Body entscheidet, welche der beiden gespeichert wird. Dieselbe `texting.send`-Regel gilt für das Hinzufügen von `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Sendet die gespeicherte Erinnerung der Entität sofort an ihre Empfänger über die Kanäle der Definition. Die Definition muss gespeichert und aktiviert sein (sonst `400`), und wenn ihre Kanäle `sms` enthalten, braucht der Aufrufer außerdem `texting.send` (`401`). Die geplanten Versände bleiben bestehen und werden trotzdem gesendet. Auf diese Weise gesendete E-Mails zählen auf das E-Mail-Versandlimit der Gemeinde. Gibt `{ sent, textsSent, textsSkipped }` zurück: `sent` ist die Zahl der benachrichtigten Empfänger, und `textsSkipped` zählt Empfänger, die keine Nachricht erhielten, etwa weil sie Texterinnerungen nicht aktiviert haben, sich abgemeldet haben, kein Mobiltelefon haben oder die Gemeinde keinen SMS-Anbieter hat. Definitionen auf Bereichsebene können so nicht gesendet werden |
| POST | `/mute` | JWT | — | Legt die Benachrichtigungsstufe des aktuellen Benutzers für eine Entität fest. Body: `{ entityType, entityId, level? }`, wobei `level` `all` (Standard), `mentions` oder `muted` ist. Erneutes Speichern für dieselbe Entität aktualisiert die Stufe. `400`, wenn `entityType` oder `entityId` fehlt |
| DELETE | `/:defId` | JWT | `content.edit` | Löscht eine Definition und storniert ihre ausstehenden Vorkommen. `404`, wenn sie nicht gefunden wird |

## Benachrichtigungseinstellungen {#notification-preferences}

Basispfad: `/messaging/notificationpreferences`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | Listet Benachrichtigungskategorien mit ihren Standard- und erlaubten Kanälen auf |
| GET | `/my` | JWT | — | Lädt die Benachrichtigungseinstellungen des aktuellen Benutzers (legt Standardwerte automatisch an, falls keine existieren) |
| POST | `/` | JWT | — | Speichert die Einstellungen des aktuellen Benutzers. Body: beliebige der Felder `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay` sowie optional `overrides: [{ categoryKey, channel, optedIn }]` (channel kann `push`, `email`, `in_app` oder `sms` sein; gesperrte Kategorien werden ignoriert). `allowSms` ist die Zustimmung des Mitglieds zu Texterinnerungen. Ein veralteter Body als Zeilenliste wird weiterhin akzeptiert |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Liest die Texterinnerungs-Zustimmung einer Person: `{ allowSms }` (`false`, wenn die Person keine gespeicherten Einstellungen hat) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Setzt die Texterinnerungs-Zustimmung einer Person in deren Namen. Body: `{ allowSms }`. Nur `allowSms` ändert sich; eine Einstellungszeile wird angelegt, falls die Person keine hat. Gibt `{ allowSms }` zurück |

## Verbindungen {#connections}

Basispfad: `/messaging/connections`

Verwaltet WebSocket-/Echtzeitverbindungen für Chat, Gruppenunterhaltungen, private Nachrichten und Live-Streaming. Das vollständige Protokoll findest du unter [Echtzeit-Architektur](../../realtime.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | Lädt alle Verbindungen einer Unterhaltung |
| POST | `/` | Public | — | Registriert Verbindungen (Stapel). Löst eine Anwesenheitsmeldung für die Unterhaltung aus. Body-Einträge: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Aktualisiert den Anzeigenamen einer Verbindung anhand der Socket-ID. Body: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Entfernt eine Verbindung aus einer Unterhaltung. Löst eine Anwesenheitsmeldung aus |

## Geräte {#devices}

Basispfad: `/messaging/devices`

Verwaltet die Geräteregistrierung für Push-Benachrichtigungen und die Kopplung von Inhalten (z. B. die Lessons-App auf TV-Bildschirmen).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | Registriert oder aktualisiert ein Gerät (Push-Registrierung auf dem Mobilgerät). Gleicht anhand des FCM-Tokens oder der Geräte-ID ab |
| POST | `/enrollAnon` | Public | — | Registriert ein anonymes Gerät und erzeugt einen 4-stelligen Kopplungscode |
| POST | `/` | Public | — | Speichert Geräte (Stapel) |
| GET | `/pair/:pairingCode` | JWT | — | Koppelt ein Gerät mit seinem Kopplungscode. Optional `?contentType=&contentId=`, um Inhalte zuzuweisen |
| GET | `/status/:deviceId` | Public | — | Prüft den Kopplungsstatus eines Geräts |
| GET | `/:churchId` | JWT | — | Lädt alle Geräte einer Gemeinde |
| GET | `/:churchId/person/:personId` | JWT | — | Lädt alle Geräte einer Person |
| GET | `/:churchId/:id` | JWT | — | Lädt ein Gerät nach ID |
| DELETE | `/:churchId/:id` | JWT | — | Löscht ein Gerät |

### Beispiel: Ein Gerät registrieren {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Geräteinhalte {#device-contents}

Basispfad: `/messaging/devicecontents`

Verwaltet Inhaltszuweisungen für gekoppelte Geräte (z. B. welche Lektion auf einem TV angezeigt wird).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | Lädt die Inhaltszuweisungen eines Geräts |
| POST | `/` | JWT | — | Speichert Inhaltszuweisungen von Geräten (Stapel) |
| DELETE | `/:id` | JWT | — | Löscht eine Inhaltszuweisung eines Geräts |

## Web Push

Basispfad: `/messaging/webpush`

Browser-Push-Abonnements (W3C Web Push mit VAPID-Schlüsseln). Ein Abonnement wird als Gerätedatensatz neben den mobilen Push-Registrierungen gespeichert. Siehe [Web-Push-Benachrichtigungen](../../web-push.md) für die Schlüssel, den Client-Helfer und die Behandlung durch den Service Worker.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: der öffentliche VAPID-Schlüssel des Servers (`""`, wenn keiner gesetzt ist) und ob Web Push eingerichtet ist, das heißt, beide VAPID-Schlüssel sind vorhanden |
| POST | `/subscribe` | JWT | — | Speichert das Browser-Abonnement des aktuellen Benutzers. Body: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` muss eine `https`-URL auf einem öffentlichen Host sein, und `appName` ist standardmäßig `B1AppPwa`. Aktualisiert das Gerät der Gemeinde, das dieses Abonnement oder diesen Endpunkt bereits hält (sonst wird eines angelegt), verknüpft es mit dem Aufrufer und entfernt die übrigen Gerätezeilen der Gemeinde für denselben Endpunkt. Gibt `{ success: true, id }` zurück; ein ungültiger Body ergibt `200` mit `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Löscht jede Gerätezeile mit einem Abonnement-Endpunkt, in jeder Gemeinde. Body: `{ endpoint }`, eine `https`-URL mit mindestens 40 Zeichen (sonst `{ success: false }`). Keine Anmeldung nötig; die Kenntnis der Endpunkt-URL ist die einzige Prüfung. Gibt `{ success: true }` zurück |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Löscht ein Abonnement anhand seiner Geräte-ID. Gibt `{ success: true }` zurück. `401`, wenn das Gerät nicht dem Aufrufer gehört oder nicht existiert |

## Texting {#texting}

Basispfad: `/messaging/texting`

Verwaltet SMS- und WhatsApp-Texting-Anbieter, den Versand von Gruppennachrichten und die Zustellverfolgung.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Lädt die Texting-Anbieter der Gemeinde (Zugangsdaten sind maskiert) |
| GET | `/status` | JWT | — | `{ enabled, channel }` -- ob die Gemeinde einen aktivierten Texting-Anbieter hat und ob ihre Texte als `sms` oder `whatsapp` versendet werden. Jeder angemeldete Benutzer der Gemeinde; dient dazu, **Text**-Optionen nur anzuzeigen, wenn SMS versendet werden können |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` -- die eingehende Webhook-URL (STOP) der Gemeinde, die beim Anbieter eingetragen wird, und das Verify-Token, das Meta bei WhatsApp verlangt |
| GET | `/inbound/:churchId/:token` | Public | — | Metas Webhook-Prüfung für WhatsApp. Gibt `hub.challenge` als Klartext zurück, wenn das Pfad-Token und `hub.verify_token` beide zur Gemeinde passen, andernfalls `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook für eingehende Nachrichten des Anbieters. `token` ist ein HMAC der Gemeinde-ID (`401`, wenn er nicht übereinstimmt). Eine Antwort, die genau einem Stopp-Wort entspricht (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`), markiert jede Person mit dieser Mobilnummer als `smsOptedOut` und schaltet ihr `allowSms` aus; gibt `{ optedOut: <count> }` zurück. Eine Antwort `START` oder `UNSTOP` hebt `smsOptedOut` für diese Personen auf und gibt `{ optedIn: <count> }` zurück; `allowSms` wird dabei nicht wieder eingeschaltet. Jede andere Antwort gibt `{ optedOut: 0 }` zurück. Ein WhatsApp-Webhook (`object: "whatsapp_business_account"`) kann mehrere Antworten und Zustellfehler auf einmal enthalten und gibt `{ optedOut, optedIn, failed }` zurück |
| GET | `/whatsapp/number` | JWT | `texting.send` | Die WhatsApp-Nummer der Gemeinde, so wie Meta sie meldet: `{ displayNumber, verifiedName, status }`, wobei `status` `CONNECTED` ist, sobald sie registriert ist. `{ error: "number_unavailable" }`, wenn Meta nicht erreicht werden kann. `400`, wenn der Anbieter der Gemeinde nicht WhatsApp ist |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Registriert die Nummer bei Meta, damit sie senden kann. Body: `{ pin }` (6 Ziffern; wird nicht gespeichert). Gibt `{ success: true }` zurück oder `400` mit der Meldung von Meta. Nicht automatisch wiederholen: Meta erlaubt 10 Versuche in 72 Stunden |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Die WhatsApp-Vorlagen der Gemeinde: `{ templates, starters, languages }`. `starters` sind die allgemeinen Vorlagen, die B1 einreichen kann. Wenn Meta nicht erreicht werden kann, ist `templates` leer und `error` lautet `templates_unavailable`. `400`, wenn der Anbieter der Gemeinde nicht WhatsApp ist |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Eine allgemeine Vorlage bei Meta zur Prüfung einreichen und die App für die Webhooks des Kontos anmelden. Body: `{ starter, language }`, wobei `starter` `notice` oder `announcement` ist und `language` `en`, `fr`, `pt_PT` oder `sw`. Gibt `{ status }` zurück, zusätzlich `webhookError`, wenn die Vorlage angenommen, aber die Anmeldung fehlgeschlagen ist. `400` mit der Meldung von Meta, wenn die Vorlage abgelehnt wird |
| GET | `/credits` | JWT | — | Status des Textnachrichten-Guthabens der Gemeinde. Ohne aktivierten Texting-Anbieter: `{ configured: false, supported: false }`. Ein anderer Anbieter als MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` plus die Guthabenfelder, die dieser Dienst meldet, oder `hasCredits: false, error: "unavailable"`, wenn der Stand nicht abgerufen werden kann. Nur lesend; es werden keine Guthaben verbraucht |
| GET | `/preview/:groupId` | JWT | `texting.send` | Zeigt Empfänger für eine Gruppen-SMS in der Vorschau (Anzahl berechtigter, abgemeldeter und Personen ohne Telefonnummer) |
| POST | `/preview` | JWT | `texting.send` | Zeigt Empfänger für eine Nachricht an bestimmte Personen in der Vorschau. Body: `{ personIds }`. Liefert nur Zählungen: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Personen mit derselben Mobilnummer zählen einmal zu `eligibleCount`. Es wird nichts gesendet |
| GET | `/sent` | JWT | `texting.send` | Lädt alle versendeten SMS-Datensätze der Gemeinde |
| GET | `/sent/:id/details` | JWT | `texting.send` | Lädt eine versendete SMS mit Zustellprotokollen je Empfänger |
| POST | `/providers` | JWT | `texting.send` | Speichert Texting-Anbieter (Stapel). Verschlüsselt API-Zugangsdaten |
| POST | `/send` | JWT | `texting.send` | Eine SMS an die berechtigten Mitglieder einer Gruppe oder an bestimmte Personen senden. Body: `{ groupId, message }` oder `{ personIds, message }` (`groupId` wird verwendet, wenn beides gesendet wird). Platzhalterfelder (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) werden pro Empfänger aufgelöst. Dauert der Versand länger als etwa 10 Sekunden, läuft er im Hintergrund weiter (siehe [Versände, die länger dauern](#sends-that-take-longer)). `400`, wenn der Body unvollständig ist, die Gemeinde keinen aktivierten Texting-Anbieter hat, keine berechtigten Empfänger vorhanden sind oder jeder Versand wegen fehlender Guthaben scheitert (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Fortschritt einer Gruppen-SMS, in derselben Form wie die Antwort von `/send`. `404` bei einem unbekannten Auftrag |
| POST | `/sendPerson` | JWT | `texting.send` | Sendet eine SMS an eine einzelne Person. Body: `{ personId, message, personName? }`. Die Nachricht geht an die Mobilnummer im Datensatz der Person; eine `phoneNumber` im Body wird ignoriert. Platzhalterfelder werden aufgelöst, und der aufgelöste Text wird protokolliert. Gibt `{ recipientCount, successCount, failCount }` zurück, dazu `error` (weiterhin `200`), wenn der Anbieter den Versand nicht ausführt. `404`, wenn die Person nicht gefunden wird; `400`, wenn `personId` oder `message` fehlt, die Person keine Mobilnummer hat oder sich von Textnachrichten abgemeldet hat, die Gemeinde keinen aktivierten Texting-Anbieter hat oder kein Guthaben mehr vorhanden ist (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Löscht einen Texting-Anbieter |

### Beispiel: Gruppen-SMS senden {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Versände, die länger dauern {#sends-that-take-longer}

Dies gilt für `POST /messaging/texting/send` und `POST /messaging/emailTemplates/send`. Die Anfrage sendet etwa 10 Sekunden lang und antwortet dann. Ist `finished` `false`, warten noch `pendingCount` Personen, und ein Timer von einer Minute versendet den Rest. Den Fortschritt über `GET /send/:jobId` unter demselben Basispfad abfragen. Nicht erneut `/send` aufrufen.

Einen `sendKey` übergeben (16 bis 64 Buchstaben, Ziffern, `-` oder `_`), der für jede Nachricht neu ist, damit Wiederholungen sicher sind. Eine zweite Anfrage mit demselben Schlüssel liefert den Fortschritt des ersten Auftrags zurück, statt erneut zu senden.

## E-Mail-Vorlagen {#email-templates}

Basispfad: `/messaging/emailTemplates`

Verwaltet wiederverwendbare E-Mail-Vorlagen und das Versenden vorlagenbasierter E-Mails an Gruppen.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lädt alle E-Mail-Vorlagen der Gemeinde |
| GET | `/:id` | JWT | — | Lädt eine E-Mail-Vorlage nach ID |
| GET | `/mergeFields` | JWT | — | Listet die Platzhalterfelder auf, die eine Vorlage verwenden kann: `[{ key, label }]`, zum Beispiel `{ key: "{{firstName}}", label: "Vorname" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Der E-Mail-Status der Gruppen der Gemeinde: `{ approved, paused, remaining, requested }`. Der Dialog E-Mail senden im B1Admin und die Workflow-Aktion **E-Mail senden** nutzen ihn, um zu warnen, wenn keine E-Mails versendet werden |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Bittet den Support, die Gemeinde für Gruppen-E-Mails freizuschalten (höchstens einmal pro Gemeinde und Woche) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Vorschau der E-Mail-Zustellung für eine Gruppe (Anzahl berechtigter Empfänger, Mitglieder ohne E-Mail sowie `optedOutCount`, Mitglieder, die sich von der Gruppen-E-Mail abgemeldet haben) |
| POST | `/preview` | JWT | `groupMembers.edit` | Vorschau der E-Mail-Zustellung an bestimmte Personen. Body: `{ personIds }`. Liefert `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Es wird nichts gesendet |
| POST | `/` | JWT | `groupMembers.edit` | Erstellt oder aktualisiert E-Mail-Vorlagen (Stapel) |
| POST | `/send` | JWT | `groupMembers.edit` | Eine vorlagenbasierte E-Mail an die Mitglieder einer Gruppe oder an bestimmte Personen senden. Body: `{ subject, htmlContent, groupId }` oder `{ subject, htmlContent, personIds }` (`groupId` wird verwendet, wenn beides gesendet wird), dazu optional `sendCopy`, um dem Absender eine Kopie zu senden; die Antwort enthält dann `copySent` (true oder false), sobald mindestens eine E-Mail versendet wurde. `400`, wenn `subject` oder `htmlContent` fehlt, weder `groupId` noch `personIds` gesendet wird, kein Empfänger eine E-Mail-Adresse hat oder alle Empfänger mit einer Adresse sich von der Gruppen-E-Mail abgemeldet haben. Dauert der Versand länger als etwa 10 Sekunden, läuft er im Hintergrund weiter (siehe [Versände, die länger dauern](#sends-that-take-longer)). `403` mit `code: "emailNotApproved"`, wenn die Gemeinde für Gruppen-E-Mails nicht freigeschaltet ist. `429` mit `code: "emailPaused"`, wenn Gruppen-E-Mails für die Gemeinde pausiert sind, und `429`, wenn der Versand das aktuelle Sendelimit der Gemeinde überschreiten würde |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Fortschritt einer Gruppen-E-Mail, in derselben Form wie die Antwort von `/send`. `404` bei einem unbekannten Auftrag |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Löscht eine E-Mail-Vorlage. Das Segment `churchId` ist im Pfad erforderlich, wird aber nicht verwendet: Die Vorlage wird aus der eigenen Gemeinde des Aufrufers gelöscht |

### Beispiel: E-Mail an eine Gruppe senden {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Unterstützte Platzhalterfelder:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Abmeldung {#unsubscribe}

Basispfad: `/messaging/unsubscribe`

Die Seiten hinter dem Link **Unsubscribe** in Gruppen-E-Mails. Das signierte Token im Pfad ist die Autorisierung und läuft nicht ab. Geändert wird nur die Einstellung **Group Email** des Empfängers sowie die aller Personen der Gemeinde, die dieselbe E-Mail-Adresse teilen.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | Eine HTML-Seite, auf der die Person die Abmeldung bestätigen soll. Ändert nichts, weil Mail-Scanner jeden Link öffnen. `400` bei einem ungültigen Token |
| POST | `/:churchId/:personId/:token` | Public | — | Abmelden oder mit `?action=subscribe` wieder anmelden. Gibt eine HTML-Seite zurück. Mail-Apps rufen dies für ihre eigene Ein-Klick-Schaltfläche **Unsubscribe** auf (RFC 8058) |

## Gesperrte IP-Adressen {#blocked-ips}

Basispfad: `/messaging/blockedips`

(veraltet) IP-Sperre für den Live-Stream-Chat. Der B1App-Client ruft `POST /` nicht mehr auf -- die IP-Sperre wurde bei der Migration zur einheitlichen Zustellung entfernt. Die Route `/clear` wird weiterhin server-zu-server von `StreamingServiceController` aufgerufen, wenn Streaming-Gottesdienste gespeichert werden.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (veraltet) Speichert gesperrte IPs (Stapel). Kein aktiver Client |
| POST | `/clear` | JWT | — | Entfernt alle gesperrten IPs für bestimmte Gottesdienste. Body: `[{ serviceId, churchId }]` |

## Zustellprotokolle {#delivery-logs}

Basispfad: `/messaging/deliverylogs`

Verfolgt den Zustellstatus gesendeter Nachrichten (SMS, Push-Benachrichtigungen, E-Mail).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Lädt Zustellprotokolle nach Inhaltstyp und ID |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Lädt Zustellprotokolle einer Person. Optional `?startDate=&endDate=` als Filter |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Ob das letzte E-Mail-Ereignis der Person eine Zurückweisung war: `{ bounced: false }` oder `{ bounced: true, address, date }`. Zeigt die Warnung bei einer Zurückweisung im Profil, ohne das vollständige Zustellprotokoll offenzulegen |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Die 25 neuesten fehlgeschlagenen Zustellungen der Person, neueste zuerst: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. Der Nachrichteninhalt wird nie zurückgegeben |
| GET | `/recent` | JWT | `messaging.admin` | Lädt die neuesten Zustellprotokolle der Gemeinde. Optional `?limit=` (Standard 100, höchstens 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Lädt ein Zustellprotokoll nach ID |

## Verwandte Seiten {#related-pages}

- [Echtzeit-Architektur](../../realtime.md) -- WebSocket-Protokoll, Raumabonnements und das einheitliche Zustellsystem
- [Web-Push-Benachrichtigungen](../../web-push.md) -- Browser-Push-Registrierung und Zustellung
- [Architektur der Benachrichtigungen und Erinnerungen](../../architecture/notifications.md) -- Der Zustellweg, die Erinnerungs-Engine und die Einstellungen für Benachrichtigungen
- [Membership-Endpunkte](./membership.md) -- Personen, Gruppen, Rollen und Kernidentität
- [Anwesenheits-Endpunkte](./attendance.md) -- Erfassung von Gottesdiensten und Besuchen
- [Authentifizierung & Berechtigungen](./authentication.md) -- Anmeldeablauf, JWT, OAuth, Berechtigungsmodell
- [Modulstruktur](../module-structure.md) -- Organisationsmuster des Codes
