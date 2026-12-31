---
title: "Doing-Endpunkte"
description: "Endpunkt-Referenz der Doing-API für Dienstpläne, Ehrenamtszuweisungen, Aufgaben, Workflows und Bildschirme für Beschilderung mit Pfaden, Authentifizierung und Berechtigungen."
---

# Doing-Endpunkte

<div class="article-intro">

Das Doing-Modul verwaltet Gottesdienstplanung, Ehrenamtsplanung, Aufgaben, Workflows und Bildschirme für Beschilderung. Es bietet Werkzeuge zum Erstellen von Plänen mit Zeiten und Positionen, zum Zuweisen von Ehrenamtlichen, zur Verwaltung von Sperrterminen und Planungseinstellungen, zum Aufbau von Gottesdienstabläufen und zur Anbindung externer Inhaltsanbieter. Workflows führen Karten durch geordnete Schritte, mit Auslösern, Bedingungen und Schritt-Aktionen, die Nachfolgeaktionen automatisieren. Die Endpunkte für Bildschirme planen Wiedergabelisten, Plantypen und Anbieterordner auf Gruppen von Beschilderungsbildschirmen.

</div>

**Basispfad:** `/doing`

In der Spalte Permission bedeutet **Ministry edit** (Dienstbereich bearbeiten), dass der Aufrufer Plans.Edit hat oder Leiter des Dienstbereichs ist (der Gruppe, zu der ein Plan oder Plantyp gehört und die mit `ministry` markiert ist), und **Plan edit** (Plan bearbeiten) bedeutet dieselbe Prüfung gegenüber dem Dienstbereich, dem der Plan gehört. Ein Aufrufer, der eine aufgeführte Prüfung nicht besteht, erhält eine 401.

## Pläne

Basispfad: `/doing/plans`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Pläne der Gemeinde auflisten |
| GET | `/:id` | JWT | — | Einen Plan anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | — | Mehrere Pläne anhand kommagetrennter IDs abrufen |
| GET | `/types/:planTypeId` | JWT | — | Pläne nach Plantyp abrufen |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Dienstübersicht für Pläne mit einem `serviceDate` im Zeitraum, optional auf einen Dienstbereich oder Plantyp beschränkt. Eine Zeile je Position und zugewiesener Ehrenamtlicher: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, sortiert nach Kategorie, Position und dann Datum. Nur Zuweisungen mit Status Accepted und Unconfirmed sind enthalten; eine Position ohne solche Zuweisungen liefert trotzdem eine Zeile mit leeren Zuweisungsfeldern. `startDate` und `endDate` sind erforderlich |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Vorschau der Nachricht **Ehrenamtliche per Text**, die die Dienstübersicht versendet: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` für die Ehrenamtlichen, die im Zeitraum eingeteilt sind (eine Person pro Eintrag, abgemeldete und fehlende Nummern übersprungen, gemeinsam genutzte Nummern dedupliziert, auf 200 begrenzt) |
| GET | `/presenter` | JWT | — | Pläne der nächsten 7 Tage abrufen (Präsentatorenansicht) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Aktive Workflows zur Bestätigung von Dienstzuweisungen (`workflowType = "assignmentConfirmation"`), die ein Plan auswählen kann: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Den aktuellen Plan eines Plantyps abrufen |
| GET | `/public/signup/:churchId` | Public | — | Pläne, für die eine Selbstanmeldung möglich ist, die nächsten zuerst, jeweils mit ihren Selbstanmeldungs-Positionen (sortiert nach `categoryName`, dann `name`, zusätzlich `filledCount` der Zuweisungen mit Status Accepted/Unconfirmed) und Zeiten. Keine Namen von Ehrenamtlichen. Wenn die Gemeindeeinstellung `volunteerSignupNextOnly` den Wert `"true"` hat, wird pro Plantyp nur der erste Plan zurückgegeben. Jeder `plan` enthält einen berechneten `signupDeadline` (ISO-Zeitpunkt oder `null`): `signupDeadlineHours` vor der frühesten Zeit vom Typ `service` des Plans (ist keine Gottesdienstzeit vorhanden, eine beliebige Zeitangabe; hat der Plan keine Zeiten, 9:00 Uhr in der Zeitzone der Gemeinde am `serviceDate`) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` für die Selbstanmeldungs-Positionen des Plans (Anzeigenamen der Zuweisungen mit Status Accepted/Unconfirmed). Gibt `[]` zurück, sofern `showVolunteerNames` des Plans nicht aktiviert ist |
| POST | `/` | JWT | Ministry edit | Pläne erstellen oder aktualisieren (akzeptiert ein einzelnes Objekt oder ein Array). Setzen Sie `confirmationWorkflowId`, um den Plan für einen Bestätigungs-Workflow für Dienste zu aktivieren, oder `null`, um ihn für künftige Anfragen abzumelden. Senden Sie `signupDeadlineHours: null`, um eine Frist zu entfernen; wenn das Feld fehlt, bleibt der gespeicherte Wert erhalten |
| POST | `/copy/:id` | JWT | Ministry edit | Einen Plan kopieren, einschließlich Positionen, Zeiten, Zuweisungen und Gottesdienstabauelementen. Der Body enthält `ministryId`, `serviceDate`, `copyMode` (`"none"`, `"positions"`, `"all"`) und `copyServiceOrder` (boolesch). Ohne `targetPlanId` wird ein neuer Plan erstellt; `notes`, `signupDeadlineHours`, `showVolunteerNames` und `autoReplaceOnDecline` werden vom Quellplan übernommen, sofern der Body keine Werte liefert. Mit `targetPlanId` wird stattdessen dieser bestehende Plan befüllt (der Aufrufer muss ihn bearbeiten dürfen). Die Option **Wöchentlich wiederholen** in B1Admin ruft diesen Endpunkt einmal pro Woche auf, wobei jeweils vom Plan der Vorwoche kopiert wird |
| POST | `/notifyRange` | JWT | Ministry edit | Jeden Ehrenamtlichen, der im Datumsbereich eingeteilt ist, eine Benachrichtigung zum Dienstplan senden, per E-Mail als Zusammenfassung seiner Zuweisungen (Plan, Datum und Positionen). Body: `{ startDate, endDate, ministryId, planTypeId? }`; die ersten drei sind erforderlich (400). Umfasst Zuweisungen mit Status Accepted und Unconfirmed, eine Nachricht pro Person, auf 200 Personen begrenzt. Gibt `{ sent, failed, capped }` zurück |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Jeden Ehrenamtlichen, der im Datumsbereich eingeteilt ist, über den Texting-Anbieter der Gemeinde anschreiben. Body: `{ startDate, endDate, ministryId, planTypeId?, message }` (Nachricht bis zu 1600 Zeichen; Seriendruckfelder werden pro Empfänger ersetzt). Gibt die Vorschauzahlen sowie `recipientCount`, `successCount`, `failCount` und `error` (`no_provider` oder `insufficient_credits`) zurück, wenn der Versand vorzeitig abbricht |
| POST | `/:id/issueRequests` | JWT | Plan edit | Die neuen, noch nicht benachrichtigten, unbestätigten Zuweisungen des Plans über dessen Bestätigungs-Workflow ausgeben: markiert jede als benachrichtigt und startet pro Zuweisung eine Workflow-Karte. Leerer Body; gibt `{ issued }` zurück. Schlägt fehl, wenn der Plan nicht veröffentlicht ist (`prepared`), keine aktive `confirmationWorkflowId` mit mindestens einem Schritt hat oder seine Antwortfrist abgelaufen ist |
| POST | `/:id/sendRequests` | JWT | Plan edit | Alle auf einem veröffentlichten Plan benachrichtigen, die noch nicht angefragt wurden, mit einer Benachrichtigung pro Person, die alle ihre Positionen auflistet. Der Body wird ignoriert; Personen, die abgelehnt haben, werden übersprungen. Gibt `{ sent, failed, unsaved }` zurück. `400`, wenn der Plan vorläufig eingeplant ist oder einen Bestätigungsablauf verwendet (dann `/:id/issueRequests` verwenden); `404`, wenn es keinen solchen Plan gibt |
| POST | `/autofill/:id` | JWT | Plan edit | Ehrenamtliche Zuweisungen für einen Plan automatisch ausfüllen. Body: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Die letzte automatische Besetzung des Plans rückgängig machen: löscht die Zuweisungen dieses Laufs, die noch Unconfirmed sind, und leert `lastAutofillRunId` des Plans. Gibt `{ removed }` zurück (0, wenn kein Lauf zum Rückgängigmachen vorhanden ist) |
| DELETE | `/:id` | JWT | Plan edit | Einen Plan sowie alle zugehörigen Zeiten, Zuweisungen, Positionen und Planelemente löschen |

### Beispiel: Plan kopieren

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Plantypen

Basispfad: `/doing/planTypes`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Plantypen auflisten |
| GET | `/:id` | JWT | — | Einen Plantyp anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | — | Mehrere Plantypen anhand kommagetrennter IDs abrufen |
| GET | `/ministryId/:ministryId` | JWT | — | Plantypen eines Dienstbereichs abrufen |
| POST | `/` | JWT | Ministry edit | Plantypen erstellen oder aktualisieren. Das Verschieben eines Plantyps in einen anderen Dienstbereich erfordert Ministry edit in beiden |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Den gespeicherten Lektionszuschnitt des Plantyps speichern: die Teile einer Lektion, die ein angepasster Plan in seinem Gottesdienstablauf behalten hat, werden auf Lektionen angewendet, die in diesen Plantyp eingeplant werden. Body: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` muss ein mit einer Lektion verknüpfter Plan dieses Plantyps sein, dessen Gottesdienstablauf noch Lektionselemente enthält (sonst 400). Mit `preview: true` wird nichts gespeichert, und das Ergebnis ist `{ keep, upcoming: [{ planId, name, serviceDate }] }`, also die bevorstehenden Lektionen, auf die der Zuschnitt angewendet würde. Andernfalls wird `{ keep, applied }` zurückgegeben; `applyUpcoming: true` schneidet diese bevorstehenden Lektionen erneut zu und ersetzt dabei ihren Gottesdienstablauf, und sie werden in `applied` als `{ planId, name, serviceDate, warning }` aufgeführt |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Den gespeicherten Lektionszuschnitt des Plantyps löschen |
| DELETE | `/:id` | JWT | Ministry edit | Einen Plantyp löschen |

## Planvorlagen

Basispfad: `/doing/plantemplates`

Wiederverwendbare Momentaufnahmen eines Plans, je Dienstbereich gespeichert. `data` ist ein JSON-String mit `{ notes, items, positions }`: den Notizen, Gottesdienstabauelementen und Positionen des Plans.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Die Planvorlagen eines Dienstbereichs auflisten, nach Name sortiert |
| GET | `/:id` | JWT | Ministry edit | Eine Planvorlage anhand der ID abrufen (404, wenn nicht gefunden) |
| POST | `/` | JWT | Ministry edit | Planvorlagen erstellen oder aktualisieren (als Stapel). Felder: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Einen Plan als Vorlage speichern: übernimmt die Notizen, Gottesdienstabauelemente und Positionen des Plans in `data`. Body: `{ name, ministryId }`, um eine Vorlage anzulegen, oder `{ id }`, um die Momentaufnahme einer bestehenden Vorlage zu aktualisieren (ihr Name und Dienstbereich bleiben erhalten, sofern nichts anderes angegeben wird; der Aufrufer benötigt Dienstbereich bearbeiten für diese Vorlage; 404, wenn sie nicht gefunden wird) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Eine Vorlage auf Pläne anwenden. Body: `{ planIds, serviceOrder?, positions? }`. Die Notizen der Vorlage, sofern vorhanden, ersetzen die Notizen jedes Plans. `serviceOrder` (Standard true) ersetzt die Gottesdienstabauelemente des Plans; `positions` (Standard false) ersetzt dessen Positionen und löscht die bestehenden Zuweisungen. Gibt `{ applied }` zurück, die Anzahl der Pläne; 404, wenn die Vorlage nicht gefunden wird |
| DELETE | `/:id` | JWT | Ministry edit | Eine Planvorlage löschen (404, wenn nicht gefunden) |

## Planelemente

Basispfad: `/doing/planItems`

Verwaltet die Elemente des Gottesdienstablaufs (Überschriften, Abschnitte, Lieder usw.), die in einer Baumstruktur aus Eltern- und Kindelementen organisiert sind.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Ein Planelement anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | — | Mehrere Planelemente anhand kommagetrennter IDs abrufen |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Liedelemente (`itemType` `song` oder `arrangementKey`, mit einer `relatedId`) auf Plänen, deren `serviceDate` im Zeitraum liegt, älteste zuerst: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Beide Datumsangaben sind erforderlich, im Format `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Alle Planelemente eines Plans abrufen (gibt eine Baumstruktur zurück) |
| GET | `/presenter/:churchId/:planId` | Public | — | Planelemente für die Präsentatorenansicht abrufen (gibt eine Baumstruktur zurück) |
| POST | `/` | JWT | Plan edit | Planelemente erstellen oder aktualisieren |
| POST | `/sort` | JWT | Plan edit | Sortierreihenfolge eines Planelements aktualisieren (sortiert Geschwisterelemente neu) |
| DELETE | `/:id` | JWT | Plan edit | Ein Planelement löschen |

## Zeiten der Planelemente

Basispfad: `/doing/planItemTimes`

Datensätze je Gottesdienstzeit für Elemente des Gottesdienstablaufs. Jeder verknüpft ein Planelement (`planItemId`) mit einer der Zeiten des Plans (`timeId`), mit einem Kennzeichen `excluded` (das Element wird für diese Gottesdienstzeit ausgelassen) und einer optionalen `positionId`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | Die Datensätze für jedes Element eines Plans abrufen |
| GET | `/planItem/:planItemId` | JWT | — | Die Datensätze für ein Planelement abrufen |
| POST | `/` | JWT | Plan edit | Zeiten von Planelementen erstellen oder aktualisieren (als Stapel). Felder: `planItemId`, `timeId`, `excluded`, `positionId`. Gibt 401 zurück, wenn eine `planItemId` nicht existiert |
| DELETE | `/:id` | JWT | Plan edit | Eine Zeit eines Planelements löschen |

## Plan-Feed

Basispfad: `/doing/planFeed`

Stellt Planelement-Feeds für den Präsentator bereit. Sind keine Planelemente vorhanden, werden sie automatisch aus dem Venue-Feed von Lessons.church anhand der `contentId` des Plans befüllt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Plan-Feed für den Präsentator abrufen (wird bei leerem Feed automatisch aus dem Venue-Feed befüllt) |
| GET | `/signage/:planTypeId` | Public | — | Beschilderungs-Feed für den aktuellen Plan eines Plantyps (der früheste Plan mit einem Datum ab gestern): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. Die Nachrichten stammen aus den Gottesdienstabauelementen des Plans oder, wenn er keine hat, aus dem verknüpften Venue-Feed von Lessons.church. Gibt `{ messages: [] }` zurück, wenn der Plantyp keinen aktuellen Plan hat |

## Positionen

Basispfad: `/doing/positions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Eine Position anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | — | Mehrere Positionen anhand kommagetrennter IDs abrufen |
| GET | `/plan/ids?planIds=` | JWT | — | Positionen mehrerer Pläne anhand kommagetrennter Plan-IDs abrufen |
| GET | `/plan/:planId` | JWT | — | Alle Positionen eines Plans abrufen |
| POST | `/` | JWT | Plan edit | Positionen erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Plan edit | Eine Position löschen |

## Zeiten

Basispfad: `/doing/times`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | Die Zeiten der Gemeinde auflisten. Mit `startDate` und `endDate` (ISO-Zeitstempel, beide oder keiner) nur die Zeiten, die sich mit diesem Bereich überschneiden; `400`, wenn einer fehlt oder kein Datum ist |
| GET | `/:id` | JWT | — | Eine Zeit anhand der ID abrufen |
| GET | `/plans?planIds=` | JWT | — | Zeiten mehrerer Pläne anhand kommagetrennter Plan-IDs abrufen |
| GET | `/plan/:planId` | JWT | — | Alle Zeiten eines Plans abrufen |
| POST | `/` | JWT | Plan edit | Zeiten erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Plan edit | Eine Zeit löschen |

## Für ein Kind handeln {#acting-for-a-child}

Ein Haushaltsvorstand oder Ehepartner eines Haushalts kann mit den Dienstdatensätzen der Kinder des Haushalts arbeiten, während er selbst angemeldet ist. Ein Kind ist jemand mit der Rolle Child, von dem nicht bekannt ist, dass er 18 oder älter ist; ein Haushaltsvorstand oder Ehepartner, von dem bekannt ist, dass er unter 18 ist, erfüllt diese Bedingung nicht. Die Regel ist `HouseholdRole` in `Api/src/shared/helpers/`, angewendet über `HouseholdAccess`.

- **Listen**: Fügen Sie `?personId=` mit der ID des Kindes zu `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (nur Aufgaben, die dem Kind zugewiesen sind) oder `/doing/tasks/cards/my` hinzu. `401`, wenn der Aufrufer nicht für diese Person handeln darf.
- **Änderungen**: Annehmen oder Ablehnen einer Zuweisung, Speichern oder Löschen von Sperrterminen und Planungseinstellungen (senden Sie die `personId` des Kindes) sowie `POST /doing/tasks/:id/complete` für eine Karte, die dem Kind zugewiesen ist.

Verbundene Apps und API-Schlüssel handeln nur für ihren Besitzer, daher werden sie für ein Kind abgelehnt.

## Zuweisungen

Basispfad: `/doing/assignments`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Zuweisungen des aktuellen Benutzers abrufen |
| GET | `/my/upcoming` | JWT | — | Bis zu 20 Zuweisungen des aktuellen Benutzers aus Plänen ab gestern (Pläne im Status „vorgemerkt“ bzw. `prepared` werden übersprungen), die nächsten zuerst: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Liefert die Daten für die Dienstvorschau auf der Startseite der Mitglieder |
| GET | `/my/calendar` | JWT | — | Zugangsdaten für den persönlichen Dienstkalender-Feed des aktuellen Benutzers: `{ churchId, personId, token }`. Übergeben Sie alle drei als Abfragezeichenfolge an `GET /public/calendar`, um einen Abonnementlink zu erstellen. 400, wenn die Anmeldung keiner Person zugeordnet ist |
| GET | `/monthCounts?date=` | JWT | — | Anzahl der nicht abgelehnten Zuweisungen jeder Person in Plänen des Kalendermonats von `date` (standardmäßig der aktuelle Monat): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Kontext für die Auswahl eines Ehrenamtlichen für eine Position, mit den Mitgliedern der Gruppe der Position: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` gibt an, wann jede Person zuletzt vor dem Datum dieses Plans gedient hat; `sameDay` gibt an, was sie an diesem Tag sonst noch übernehmen. Beide sind leer, wenn die Position keine Gruppe hat oder der Plan kein Datum hat |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | iCalendar-Feed (`text/calendar`) der Zuweisungen mit Status Accepted einer Person auf veröffentlichten Plänen ab 60 Tagen zurück (bis zu 500). Ein Ereignis je Gottesdienstzeit, die für das Team der Position gilt, andernfalls je Zeit vom Typ `service`; ein Plan ohne verwendbare Zeiten wird zu einem ganztägigen Ereignis. Das `token` aus `GET /my/calendar` ist die Zugangsberechtigung und muss zur Gemeinde und zur Person passen (sonst 401) |
| GET | `/public/respond?token=` | Public | — | HTML-Bestätigungsseite hinter den Links Annehmen und Ablehnen in den E-Mails mit Dienstanfragen. Zeigt eine Schaltfläche zur Bestätigung (und bei einer Ablehnung ein optionales Feld für den Grund); es ändert sich nichts, bis das Formular abgesendet wird. Das signierte, ablaufende `token` ist die Zugangsberechtigung: 400, wenn es ungültig oder abgelaufen ist oder die Anfrage sich inzwischen geändert hat (andere Person, Position, Plan oder Datum, oder der Plan ist wieder ein Entwurf); 404, wenn die Zuweisung nicht mehr existiert |
| GET | `/:id` | JWT | — | Eine Zuweisung anhand der ID abrufen |
| GET | `/plan/ids?planIds=` | JWT | — | Zuweisungen mehrerer Pläne anhand kommagetrennter Plan-IDs abrufen |
| GET | `/plan/:planId` | JWT | — | Alle Zuweisungen eines Plans abrufen |
| POST | `/` | JWT | Plan edit | Zuweisungen erstellen oder aktualisieren (setzt den Status standardmäßig auf „Unconfirmed“) |
| POST | `/accept/:id` | JWT | — | Eine Zuweisung annehmen (muss die zugewiesene Person oder [deren Elternteil](#acting-for-a-child) sein) |
| POST | `/decline/:id` | JWT | — | Eine Zuweisung ablehnen (muss die zugewiesene Person oder [deren Elternteil](#acting-for-a-child) sein) |
| POST | `/my/calendar/reset` | JWT | — | Ein neues Kalendertoken für den aktuellen Benutzer ausgeben; alle zuvor ausgegebenen Links funktionieren danach nicht mehr. Gibt `{ churchId, personId, token }` zurück |
| POST | `/public/respond?token=` | Public | — | Die im Token enthaltene Antwort anwenden: setzt die Zuweisung auf Accepted oder Declined, benachrichtigt die Leitung des Dienstbereichs und speichert bei einer Ablehnung das optionale Formularfeld `reason` (bis zu 255 Zeichen). Ist bei dem Plan `autoReplaceOnDecline` gesetzt, wird die Position außerdem mit einem Ersatz besetzt. Gibt eine HTML-Seite zurück; gleiche Token-Regeln und Fehler wie bei GET |
| POST | `/signup` | JWT | — | Selbstanmeldung für eine Position. Body: `{ positionId }`. Die Position muss Selbstanmeldung erlauben und freie Plätze haben; es wird eine Zuweisung mit Status Accepted erstellt. Wird mit „Signup deadline has passed“ abgelehnt, sobald die Anmeldefrist des Plans abgelaufen ist (zurückgerechnet ab der ersten Gottesdienstzeit, wie oben beschrieben) |
| DELETE | `/signup/:id` | JWT | — | Eigene Selbstanmeldung entfernen. Wird nach der Anmeldefrist des Plans mit „Removal deadline has passed“ abgelehnt |
| DELETE | `/:id` | JWT | Plan edit | Eine Zuweisung löschen |

### Beispiel: Zuweisung annehmen

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Sperrtermine

Basispfad: `/doing/blockoutDates`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Einen Sperrtermin anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | — | Mehrere Sperrtermine anhand kommagetrennter IDs abrufen |
| GET | `/my` | JWT | — | Sperrtermine des aktuellen Benutzers abrufen |
| GET | `/upcoming` | JWT | — | Alle bevorstehenden Sperrtermine der Gemeinde abrufen |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Sperrtermine erstellen oder aktualisieren (setzt `personId` standardmäßig auf den aktuellen Benutzer, wenn nichts angegeben ist) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Einen Sperrtermin löschen |

## Planungseinstellungen

Basispfad: `/doing/schedulingPreferences`

Ein Datensatz je Person, den die automatische Besetzung eines Plans liest: `maxPerMonth` (Personen, die für den Kalendermonat des Plans ihr Maximum erreicht haben, werden übersprungen), `preferredTimes` (kommagetrennte Namen von Gottesdienstzeiten oder Uhrzeiten wie `9:00`; eine Person, deren Vorlieben zu keiner Zeit des Plans passen, wird nach den anderen gewählt) und `householdScheduling` (`none`, `together` oder `apart`: ob die automatische Besetzung die Person am selben Tag wie andere aus ihrem Haushalt einplant).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Die Planungseinstellung des aktuellen Benutzers abrufen |
| GET | `/people?ids=` | JWT | — | Die Einstellungen mehrerer Personen anhand kommagetrennter Personen-IDs abrufen (`[]` ohne `ids`) |
| GET | `/:id` | JWT | — | Eine Planungseinstellung anhand der ID abrufen |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Planungseinstellungen erstellen oder aktualisieren (als Stapel). `personId` ist standardmäßig der aktuelle Benutzer. Eine Person hat einen Datensatz, daher aktualisiert das Speichern den vorhandenen |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Eine Planungseinstellung löschen |

## Aufgaben {#tasks}

Basispfad: `/doing/tasks`

Eine Aufgabe mit einer `workflowId` ist eine Workflow-Karte (siehe [Workflows](#workflows)). Karten werden von Hand mit `/addToWorkflow` hinzugefügt und mit den Kartenaktionen unter `/bulk/...` und `/:id/...` geändert. Die Kartenaktionen von `/:id/moveStep` bis `/:id/snooze` geben die aktualisierte Karte zurück, 404, wenn die Karte nicht existiert, und 401, wenn der Aufrufer sie nicht bearbeiten darf.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Offene Aufgaben des aktuellen Benutzers abrufen |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Eine Aufgabe anhand der ID abrufen |
| GET | `/:id/contact` | JWT | Can view the card | Kontaktdaten der Person, auf die sich eine Workflow-Karte bezieht: `{ personId, displayName, mobilePhone, email }`. Ermöglicht einem zugewiesenen Aufrufer ohne Zugriff auf Personen, die Person zu erreichen |
| GET | `/open` | JWT | Tasks.View | Jede offene Aufgabe der Gemeinde, die keine Workflow-Karte ist, nach `taskNumber` |
| GET | `/closed` | JWT | — | Abgeschlossene Aufgaben des aktuellen Benutzers abrufen |
| GET | `/timeline?taskIds=` | JWT | — | Zeitleistendaten für Aufgaben anhand kommagetrennter Aufgaben-IDs abrufen |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Aufgabe zur Verzeichnisaktualisierung für eine Person abrufen |
| GET | `/person/:personId` | JWT | Tasks.View | Jede Aufgabe und jede Workflow-Karte zu einer Person, offen und abgeschlossen, neueste zuerst |
| GET | `/cards/my` | JWT | — | Offene Workflow-Karten, die dem aktuellen Benutzer zugewiesen sind, sortiert nach `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Alles, was ein Workflow-Board benötigt, in einem Aufruf: `{ workflow, steps, cards, routes, actions }`. `steps` sind nach `sort` geordnet, `cards` sind die offenen Karten des Workflows (nach `sort`, dann `taskNumber`), und `routes` und `actions` sind alle Schrittrouten und Schritt-Aktionen des Workflows |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Aufgaben erstellen oder aktualisieren. Fügen Sie `?type=directoryUpdate` hinzu, um Aufgaben zur Verzeichnisaktualisierung zu verarbeiten (Fotos werden automatisch hochgeladen). Ohne Tasks.Edit kann eine Anfrage `directoryUpdate` nur eine Aufgabe erstellen (eine `id` ergibt 401), und zwar über den Aufrufer selbst oder über ein Haushaltsmitglied mit der Rolle Child, wenn der Aufrufer Head oder Spouse dieses Haushalts ist (sonst 401; ein gespeichertes Geburtsdatum darf das Kind nicht als 18 oder älter und den Aufrufer nicht als unter 18 erscheinen lassen). Eine Anfrage `accountDeletion` betrifft immer den Aufrufer selbst. Eine Aufgabe mit `workflowId` oder `stepId` wird abgelehnt (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Die Notizen-Unterhaltung an eine Karte anhängen. Body: `{ conversationId }`. Die zuerst angehängte Unterhaltung gewinnt; spätere Aufrufe geben die Karte unverändert zurück |
| POST | `/loadForGroups` | JWT | Tasks.View | Aufgaben für bestimmte Gruppen laden. Body: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Über den Antrag eines Mitglieds auf Löschung seines Kontos entscheiden (eine Aufgabe mit `taskType` `accountDeletion`). Body: `{ outcome, reason? }`, wobei `outcome` `approved` oder `rejected` ist. Eine Genehmigung anonymisiert die Person und entfernt ihre Anmeldung; eine Ablehnung benötigt einen `reason` mit mindestens 10 Zeichen. In beiden Fällen wird die Aufgabe geschlossen und der Antragsteller informiert. 404, wenn die Aufgabe kein Löschantrag ist; 400, wenn sie bereits geschlossen oder der Body ungültig ist |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Einen Betreff als Karte einem Workflow hinzufügen. Body: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` ist standardmäßig `person`). Die Karte beginnt bei `stepId` oder dem ersten Schritt des Workflows, und die Schritt-Aktionen und `onEnter`-Routen dieses Schritts werden ausgeführt. Ein Betreff, der bereits eine offene Karte im Workflow hat, erhält diese Karte zurück, statt einer zweiten. Gibt die Karte zurück (`{}`, wenn der Workflow keine Schritte hat); 400 für einen Bestätigungs-Workflow für Dienste, dessen Karten aus einem Plan ausgegeben werden |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Mehrere Personen einem Workflow hinzufügen. Body: `{ workflowId, stepId?, people: [{ id, label }] }`. Personen, die bereits eine offene Karte im Workflow haben, werden übersprungen. Gibt die erstellten Karten zurück; 400 für einen Bestätigungs-Workflow für Dienste |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Mehrere Karten zu einem Schritt verschieben, wie `/:id/moveStep` es tut. Body: `{ ids, stepId }`. Gibt `{ updated, skipped }` zurück (Arrays von IDs); eine Karte wird übersprungen, wenn sie fehlt, der Aufrufer sie nicht bearbeiten darf oder `stepId` nicht zu ihrem Workflow gehört |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Mehrere Karten ohne Ergebnisroute abschließen, wie `/:id/complete` es tut. Body: `{ ids }`. Gibt `{ updated, skipped }` zurück |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Mehrere Karten neu zuweisen. Body: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Gibt `{ updated, skipped }` zurück |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Mehrere Karten zurückstellen. Body: `{ ids, days }` oder `{ ids, until }`, wie bei `/:id/snooze`. Gibt `{ updated, skipped }` zurück; bei einem ungültigen Zurückstellen wird jede ID in `skipped` zurückgegeben |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Eine Karte zu einem anderen Schritt ihres Workflows verschieben. Body: `{ stepId }` (400, wenn der Schritt nicht zum Workflow der Karte gehört). Dies ist eine manuelle Verschiebung: Die Schritt-Aktionen und `onEnter`-Routen des Schritts werden nicht ausgeführt, aber sein Fälligkeitsdatum und, bei einer nicht zugewiesenen Karte, sein Standard-Zuständiger gelten weiterhin |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Eine Karte manuell zum nächsten Schritt in der Reihenfolge `sort` verschieben. Die Karte wird unverändert zurückgegeben, wenn kein nächster Schritt existiert |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Eine Karte manuell zum vorherigen Schritt verschieben. Die Karte wird unverändert zurückgegeben, wenn kein vorheriger Schritt existiert |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Den aktuellen Schritt einer Karte abschließen. Body: `{ routeId? }`. Mit der ID einer Route des aktuellen Schritts der Karte folgt die Karte ihr: zum `targetStepId` der Route (wobei die Schritt-Aktionen und `onEnter`-Routen dieses Schritts ausgeführt werden) oder, bei einem `targetWorkflowId`, wird die Karte geschlossen und eine neue Karte für denselben Betreff startet im genannten Workflow. Ohne Route oder mit einer Route ohne Ziel wird die Karte geschlossen. Eine Karte für eine Bestätigung von Dienstzuweisungen wird so nicht geschlossen: Sie bleibt offen, zurückgestellt bis zur Antwortfrist, bis der Ehrenamtliche antwortet |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Eine Karte schließen, ohne Routen oder Aktionen auszuführen, und `Removed` in ihrem Verlauf vermerken. Verwenden Sie dies, um eine Karte von einem Board zu nehmen; `DELETE /:id` lehnt Workflow-Karten ab |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Eine Karte neu zuweisen. Body: `{ assignedToType, assignedToId, assignedToLabel }`. Die Änderung wird im Verlauf der Karte vermerkt, und eine neu zugewiesene Person wird benachrichtigt, sofern sie die Karte nicht sich selbst zugewiesen hat |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Die Zuweisung einer Karte anheften oder lösen. Body: `{ pinned }` (Standard true). Solange sie angeheftet ist, wird der Standard-Zuständige eines Schritts nicht angewendet, wenn die Karte ihn erreicht |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Eine Karte zurückstellen. Body: `{ days }` (eine positive Zahl) oder `{ until }` (ein Zeitpunkt in der Zukunft, der verwendet wird, wenn beides gesendet wird); sonst 400 `Invalid snooze date`. Setzt `snoozedUntil`, und die zugewiesene Person wird benachrichtigt, wenn das Zurückstellen endet |
| DELETE | `/:id` | JWT | Tasks.Edit | Eine einfache Aufgabe dauerhaft löschen (404, wenn nicht gefunden). Workflow-Karten und Löschanträge für Konten werden mit 400 abgelehnt: Schließen Sie eine Karte mit `POST /:id/remove`, und erledigen Sie einen Löschantrag mit `POST /:id/accountDeletionDecision` |

## Workflows {#workflows}

Basispfad: `/doing/workflows`

Workflows haben die früheren Automatisierungen ersetzt: Die Endpunkte `/doing/automations` und `/doing/actions` gibt es nicht mehr, und eine geplante Automatisierung ist jetzt ein Workflow-Auslöser vom Typ `schedule`. Die Teile greifen so ineinander:

- Ein **Workflow** ist ein Board aus geordneten **Schritten** (seinen Spalten). Workflows können unter einer **Workflow-Kategorie** abgelegt werden.
- Eine **Karte** ist eine Aufgabe mit einer `workflowId` und einer `stepId`, zu einem Betreff (meist eine Person, in `associatedWithType` und `associatedWithId`). Karten werden mit den Kartenaktionen unter [Aufgaben](#tasks) hinzugefügt und verschoben; `POST /doing/tasks` lehnt sie ab.
- Ein Schritt hat **Schritt-Aktionen**, die in der Reihenfolge `sort` ausgeführt werden, wenn eine Karte den Schritt betritt (eine E-Mail oder Textnachricht senden, einige Tage warten, die Person einer Gruppe hinzufügen, eine Aufgabe erstellen, einen Webhook aufrufen usw.), sowie **Schrittrouten**, die festlegen, wohin die Karte als Nächstes geht. Routen `onEnter` verschieben sie automatisch, immer oder wenn die Person die Bedingungen der Route erfüllt. Routen `onComplete` sind die Ergebnisse, die ein Aufrufer beim Abschließen der Karte wählt; eine führt zu einem anderen Schritt, zu einem anderen Workflow oder schließt die Karte.
- **Workflow-Auslöser** fügen Karten automatisch hinzu. Ein Auslöser `event` wird bei Aktivität an anderer Stelle in der API ausgelöst (eine Person angelegt, eine Spende, eine Formularübermittlung, ein Gruppenbeitritt und andere) und filtert sie mit einem Bedingungsbaum, der am Auslöser gespeichert ist. Ein Auslöser `schedule` wird kurz nach Mitternacht in der Zeitzone der Gemeinde ausgewertet und fügt jede Person hinzu, die seinen **Bedingungen** entspricht; diese sind mit UND/ODER über **Verknüpfungen** gruppiert. Schrittrouten `personMatch` verwenden dieselben Bedingungen und Verknüpfungen.
- Jedes Mal, wenn ein Auslöser eine Karte hinzufügt, erfasst er eine **Ausführung** (`pending`, `success`, `failed` oder `paused`). Ein fehlgeschlagener Versuch wird automatisch wiederholt, insgesamt bis zu 6 Versuche, und Ausführungen können von Hand wiederholt, pausiert und fortgesetzt werden.

Ein Workflow, dessen `workflowType` `assignmentConfirmation` ist, ist ein Bestätigungs-Workflow für Dienste. Seine Karten werden aus einem Plan ausgegeben, eine je Zuweisung (`POST /doing/plans/:id/issueRequests`), und sie werden geschlossen, wenn der Ehrenamtliche annimmt oder ablehnt, die Anfrage geändert oder zurückgezogen wird oder ihre Antwortfrist abläuft.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Alle Workflows der Gemeinde auflisten, nach `sort` und dann Name |
| GET | `/:id` | JWT | Tasks.View | Einen Workflow anhand der ID abrufen |
| GET | `/:id/report` | JWT | Tasks.View | Board-Bericht: `{ stepCounts, overdue, throughput }`. `stepCounts` sind die offenen Karten je Schritt (`[{ stepId, count }]`), `overdue` sind die offenen Karten, deren `dueDate` überschritten und die nicht zurückgestellt sind (früheste Fälligkeit zuerst), und `throughput` sind die abgeschlossenen Karten je Tag in den letzten 30 Tagen (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Vorlagen für neue Workflows: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Workflows erstellen oder aktualisieren (als Stapel). Felder: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` muss leer oder `assignmentConfirmation` sein und kann nicht mehr geändert werden, sobald der Workflow existiert (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Einen Workflow aus einer Vorlage erstellen, mit den Schritten, Schritt-Aktionen und Routen der Vorlage. Body: `{ templateKey, name? }`. 404 bei einem unbekannten Schlüssel. Die Vorlage `assignmentConfirmation` versendet Textnachrichten und erfordert daher zusätzlich Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Einen Workflow kopieren, benannt nach dem Original mit dem Zusatz `(copy)`, mit seinen Schritten und Schritt-Aktionen. Schrittrouten und ihre Bedingungen werden nur bei einem Bestätigungs-Workflow für Dienste kopiert; Auslöser und Karten werden nie kopiert. Gibt den neuen Workflow zurück; 404, wenn der Ursprung nicht gefunden wird, und 401, wenn der Aufrufer die Berechtigung für eine seiner [Schritt-Aktionen](#workflow-step-actions) nicht hat |
| DELETE | `/:id` | JWT | Tasks.Admin | Einen Workflow mit seinen Auslösern, Schritten, Schritt-Aktionen und Schrittrouten löschen. Seine offenen Karten werden geschlossen, nicht gelöscht |

## Workflow-Kategorien

Basispfad: `/doing/workflowCategories`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Workflow-Kategorien auflisten, nach `sort` und dann Name |
| GET | `/:id` | JWT | Tasks.View | Eine Workflow-Kategorie anhand der ID abrufen |
| POST | `/` | JWT | Tasks.Admin | Workflow-Kategorien erstellen oder aktualisieren (als Stapel). Felder: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Eine Workflow-Kategorie löschen. Workflows, die auf sie verweisen, bleiben unverändert |

## Workflow-Schritte

Basispfad: `/doing/workflowSteps`

Ein Schritt gehört zu einem Workflow (`workflowId`) und hat einen `name`, ein `sort`, optionale `instructions`, einen Standard-Zuständigen (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`), der einer nicht zugewiesenen Karte beim Betreten des Schritts zugewiesen wird, und `expectedResponseDays`, das beim Betreten das Fälligkeitsdatum der Karte festlegt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Die Schritte eines Workflows in der Reihenfolge `sort` auflisten |
| GET | `/:id` | JWT | Tasks.View | Einen Schritt anhand der ID abrufen |
| POST | `/` | JWT | Tasks.Admin | Schritte erstellen oder aktualisieren (als Stapel) |
| DELETE | `/:id` | JWT | Tasks.Admin | Einen Schritt und seine Schritt-Aktionen löschen. Offene Karten im Schritt wandern zum ersten verbleibenden Schritt des Workflows oder werden geschlossen, wenn kein Schritt mehr übrig ist; Karten für die Bestätigung von Dienstzuweisungen im Schritt werden geschlossen |

## Workflow-Schrittrouten

Basispfad: `/doing/workflowStepRoutes`

Eine Route gehört zu einem Schritt (`stepId`, mit ihrer `workflowId`) und hat einen `trigger` (`onEnter` oder `onComplete`), einen `kind` (`always`, `personMatch` oder `outcome`), ein `label` und ein `sort`. Ihr Ziel ist `targetStepId`, um innerhalb des Workflows zu wechseln, `targetWorkflowId` (nur `onComplete`), um den Betreff an einen anderen Workflow zu übergeben, oder keines von beiden, um die Karte zu schließen. Wenn eine Karte einen Schritt betritt, werden seine `onEnter`-Routen in der Reihenfolge `sort` geprüft, und der erste passende wird verfolgt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Die Routen eines Schritts in der Reihenfolge `sort` auflisten |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Jede Route eines Workflows auflisten |
| POST | `/` | JWT | Tasks.Admin | Routen erstellen oder aktualisieren (als Stapel). Beim Speichern einer Route `personMatch` wird außerdem ihre Wurzel-Verknüpfung (`groupType` `and`) angelegt, sofern noch keine vorhanden ist, bereit für Bedingungen |
| DELETE | `/:id` | JWT | Tasks.Admin | Eine Route mit ihren Bedingungen und Verknüpfungen löschen |

## Workflow-Schritt-Aktionen {#workflow-step-actions}

Basispfad: `/doing/workflowStepActions`

Eine Aktion gehört zu einem Schritt (`stepId`) und hat ein `sort`, einen `actionType` und `config`, einen JSON-String, dessen Schlüssel vom Typ abhängen:

- `delay`: `days`. Hält die Karte an; die übrigen Aktionen des Schritts werden ausgeführt, wenn die Wartezeit endet.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Beide gehen an die Person der Karte.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Sendet `{ cardId, workflowId, stepId, personId, personName }` als JSON.
- `sendAssignmentRequest` (nur Bestätigungs-Workflows für Dienste): `channel` (`email` oder `sms`), `message`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Die Aktionen eines Schritts in der Reihenfolge `sort` auflisten |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Die Aktionen jedes Schritts eines Workflows auflisten |
| POST | `/` | JWT | Tasks.Admin | Schritt-Aktionen erstellen oder aktualisieren (als Stapel). 404, wenn die `stepId` einer Aktion nicht gefunden wird; 400, wenn `config` kein gültiges JSON ist. `sendAssignmentRequest` wird nur in einem Bestätigungs-Workflow für Dienste akzeptiert, benötigt einen `channel` von `email` oder `sms` (400), und mit `sms` außerdem Texting.Send (401). Diese Workflows lehnen `sendEmail`, `sendText` und `addToWorkflow` ab (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Eine Schritt-Aktion löschen |

## Workflow-Auslöser

Basispfad: `/doing/workflowTriggers`

Ein Auslöser hat einen `name`, einen `triggerKind` (`event`, der Standard, oder `schedule`), den `workflowId`, dem er Karten hinzufügt, und einen optionalen `stepId`, bei dem er beginnt (sonst beim ersten Schritt des Workflows). Ein Auslöser `event` hat außerdem einen `eventType` und `conditions`, einen JSON-String mit einem Filterbaum: Gruppenknoten, `{ type: "group", conjunction, children }` mit einer `conjunction` von `AND` oder `OR`, und Bedingungsknoten, `{ type: "condition", field, operator, value }`, deren `operator` eines von `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` oder `notIn` ist. `GET /fields` listet die Ereignistypen und die Felder auf, die jeder anbietet. Ein Auslöser `schedule` hat `recurs` (`daily`, `weekly`, `monthly` oder `yearly`), das jede Person auf eine Karte aus dem Auslöser je Zeitraum begrenzt, oder auf genau eine Karte, wenn es leer ist; seine Bedingungen sind [Bedingungen](#conditions), gruppiert nach [Verknüpfungen](#conjunctions). Mit `oncePerSubject` (Standard true) wird ein Betreff, der jemals eine Karte im Workflow hatte, nicht erneut hinzugefügt; `allowRepeatAfterClose` (Standard false) schränkt dies auf Betreffe mit einer offenen Karte ein. `active` ist standardmäßig true.

Eine Ausführung ist `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, wobei `eventType` das auslösende Ereignis, `schedule` oder `runNow` ist.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Alle Auslöser der Gemeinde nach Name auflisten |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Die Auslöser auflisten, die einem Workflow Karten hinzufügen |
| GET | `/fields` | JWT | Tasks.View | Die Ereignistypen, die ein Auslöser `event` verwenden kann, und die Felder, die seine Bedingungen prüfen können: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | Die 100 neuesten Ausführungen eines Auslösers, neueste zuerst |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | Die 200 neuesten Ausführungen eines Workflows, neueste zuerst |
| GET | `/check` | Internal | — | Jeden aktiven Auslöser `schedule` jetzt ausführen, für alle Gemeinden. Ein Server-zu-Server-Ersatz für den geplanten Timer, geschützt durch den Header mit dem internen API-Schlüssel (ohne ihn 401). Gibt `{ success: true }` zurück |
| POST | `/` | JWT | Tasks.Admin | Auslöser erstellen oder aktualisieren (als Stapel). Das Hinzufügen eines Auslösers für ein Ereignis `donation.` oder `subscription.` oder das Verweisen eines Auslösers auf einen anderen Workflow erfordert außerdem Donations.View (sonst 401). Beim Speichern eines Auslösers `schedule` wird außerdem seine Wurzel-Verknüpfung (`groupType` `and`) angelegt, sofern noch keine vorhanden ist |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Einen Auslöser sofort auf alle anwenden, auf die er zutrifft. Ein Auslöser `schedule` führt seine Bedingungen mit seinen üblichen Regeln je Zeitraum und je Person aus. Ein Auslöser `event` wird für `person.created` und `person.updated` (alle, die seinen Bedingungen entsprechen) und für `group.member.added` und `list.member.added` (aktuelle Mitglieder der Gruppe oder Liste, die in seinen Bedingungen genannt ist) unterstützt; wer jemals eine Karte im Workflow hatte, wird übersprungen. Gibt `{ created, skipped }` zurück; 400 mit `{ error }` für andere Ereignistypen oder eine fehlende Gruppen- oder Listenbedingung; 404, wenn nicht gefunden |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Einen Auslöser deaktivieren und seine wartenden Ausführungen pausieren. Gibt den Auslöser zurück; 404, wenn nicht gefunden |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Einen Auslöser reaktivieren und seine pausierten Ausführungen sofort wieder auf wartend setzen. Gibt den Auslöser zurück; 404, wenn nicht gefunden |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Eine Ausführung jetzt wiederholen und sie mit ihrem neuen Status zurückgeben. 404, wenn nicht gefunden; 400, wenn sie bereits erfolgreich war oder ihr Auslöser gelöscht wurde |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Eine wartende Ausführung pausieren, damit sie nicht erneut versucht wird. 404, wenn nicht gefunden; 400, wenn sie nicht wartend ist |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Eine pausierte Ausführung sofort wieder auf wartend setzen. 404, wenn nicht gefunden; 400, wenn sie nicht pausiert ist |
| DELETE | `/:id` | JWT | Tasks.Admin | Einen Auslöser mit seinen Bedingungen und Verknüpfungen löschen |

## Bedingungen {#conditions}

Basispfad: `/doing/conditions`

Eine Bedingung ist ein Test im Bedingungsbaum eines Workflow-Auslösers vom Typ `schedule` oder einer Schrittroute `personMatch`. Sie gehört zu einer Verknüpfung (`conjunctionId`) und hat ein `field`, `fieldData`, `operator`, `value` und `label`. `field` ist `today` (ein Test auf das aktuelle Datum der Gemeinde; `fieldData`, ein JSON-String, kann `datePart` auf `dayOfMonth`, `dayOfWeek` oder `month` setzen), `giving` (regelmäßige Gebende, deren Spenden ausgesetzt haben; `fieldData` setzt `regularWeeks`, `minWeeks` und `lapsedWeeks`) oder ein Personenfeld, das vom Membership-Modul abgeglichen wird, wobei `value` ein relatives Token wie `{currentMonth}` sein kann. Das Speichern oder Löschen einer Bedingung, deren `field` `giving` ist, erfordert zusätzlich zu Tasks.Admin Donations.View.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Eine Bedingung anhand der ID abrufen |
| GET | `/trigger/:id` | JWT | Tasks.View | Alle Bedingungen eines Workflow-Auslösers abrufen |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Alle Bedingungen einer Schrittroute abrufen |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Bedingungen erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Eine Bedingung löschen |

## Verknüpfungen {#conjunctions}

Basispfad: `/doing/conjunctions`

Verknüpfungen gruppieren Bedingungen in einem Baum. Jede gehört genau einem Besitzer, einem Workflow-Auslöser (`triggerId`) oder einer Schrittroute (`stepRouteId`), und kann unter einer anderen Verknüpfung verschachtelt sein (`parentId`; die Wurzel hat keine). Eine `groupType` von `OR` trifft auf Personen zu, die eine ihrer Bedingungen oder untergeordneten Gruppen erfüllen; jeder andere Wert verlangt alle davon.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Eine Verknüpfung anhand der ID abrufen |
| GET | `/trigger/:id` | JWT | Tasks.View | Alle Verknüpfungen eines Workflow-Auslösers abrufen |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Alle Verknüpfungen einer Schrittroute abrufen |
| POST | `/` | JWT | Tasks.Admin | Verknüpfungen erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Tasks.Admin | Eine Verknüpfung löschen |

## Authentifizierungen für Inhaltsanbieter

Basispfad: `/doing/contentProviderAuths`

Verwaltet OAuth-Authentifizierungsdatensätze für externe Inhaltsanbieter (z. B. Integrationen mit Präsentationssoftware).

`accessToken` und `refreshToken` werden im Ruhezustand mit `EncryptionHelper` verschlüsselt und beim Lesen wieder entschlüsselt. Die API gibt `accessToken` als einfaches Token zurück und lässt `refreshToken` in jeder Antwort weg; Clients erneuern es über `POST /refresh`. Vor der Verschlüsselung gespeicherte Datensätze enthalten Klartext (der nie `|` enthält); sie werden unverändert gelesen und beim nächsten Speichern verschlüsselt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Alle Authentifizierungen für Inhaltsanbieter auflisten |
| GET | `/:id` | JWT | Plans.Edit | Eine Authentifizierung für Inhaltsanbieter anhand der ID abrufen |
| GET | `/ids?ids=` | JWT | Plans.Edit | Mehrere Authentifizierungen für Inhaltsanbieter anhand kommagetrennter IDs abrufen |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Alle Authentifizierungen für Inhaltsanbieter eines Dienstbereichs abrufen |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Authentifizierungsdatensatz für einen bestimmten Dienstbereich und Anbieter abrufen |
| GET | `/church` | JWT | Plans.Edit | Die Verbindungen auf Gemeindeebene auflisten, also die Datensätze ohne `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Die Verbindung auf Gemeindeebene für einen Anbieter abrufen |
| POST | `/` | JWT | Plans.Edit | Authentifizierungen für Inhaltsanbieter erstellen oder aktualisieren |
| POST | `/church/:providerId` | JWT | Plans.Edit | Die Verbindung auf Gemeindeebene für einen Anbieter erstellen oder ersetzen. Body: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` ist erforderlich (400); ein weggelassenes `refreshToken` behält das gespeicherte bei, und `tokenType` ist standardmäßig `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | Die OAuth-Anmeldung (PKCE) eines Anbieters auf dem Server abschließen und die Token speichern. Body: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Speichert in der Verbindung dieses Dienstbereichs, wenn `ministryId` gesendet wird, andernfalls in der Verbindung auf Gemeindeebene, und ersetzt dabei den gespeicherten Wert. 400, wenn ein Parameter fehlt, der Anbieter keinen Codetausch unterstützt oder der Tausch fehlschlägt |
| POST | `/refresh` | JWT | Plans.Edit | Eine Verbindung mit einem verwendbaren Zugriffstoken zurückgeben und sie zuvor erneuern, wenn es abgelaufen ist. Body: `{ providerId, ministryId? }`. Clients erneuern über diese Route, weil Antworten dieses Controllers `refreshToken` weglassen. 404 `Not linked`, wenn keine Verbindung besteht; 400, wenn sie nicht erneuert werden kann |
| DELETE | `/:id` | JWT | Plans.Edit | Eine Authentifizierung für Inhaltsanbieter löschen |

## Provider-Proxy

Basispfad: `/doing/providerProxy`

Leitet Anfragen an externe Inhaltsanbieter weiter (z. B. ProPresenter, EasyWorship). Erneuert Token automatisch, wenn sie abgelaufen sind.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Dateien des Inhaltsanbieters durchsuchen. Body: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Präsentationen von einem Inhaltsanbieter abrufen. Body: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Eine Wiedergabeliste von einem Inhaltsanbieter abrufen. Body: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Anweisungen für ein Inhaltselement abrufen. Body: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Erweiterte Anweisungen für ein Inhaltselement abrufen. Body: `{ ministryId, providerId, path }` |

## Bildschirme

Basispfad: `/doing/screens`

Bildschirme für Beschilderung sind die Geräte der Gemeinde, die bei der App FreePlay registriert sind. Ein Bildschirm spielt den Zeitplan der Bildschirmgruppe ab, der er zugewiesen ist (der `contentType` des Geräts ist `freeplayScreen`, und seine `contentId` ist die ID der Bildschirmgruppe). Die beiden Geräte-Routen werden vom Bildschirm selbst aufgerufen und authentifizieren sich mit dem Geheimnis des Geräts im Header `x-device-secret`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Die FreePlay-Geräte der Gemeinde auflisten: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` und `screenGroupName` sind für ein Gerät gesetzt, das einer Bildschirmgruppe zugewiesen ist; `status` ist seine letzte Meldung an `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: die Zeitzone, in der Zeitplaneinträge gelesen werden (die der Gemeinde, sonst die ihres Campus, sonst `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | Das Wiedergabe-Manifest, das ein Bildschirm herunterlädt: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` ist der Zeitplan der Bildschirmgruppe für die nächsten 7 Tage, mit aufgelösten Überschneidungen (`[{ id, title, start, end, endBehavior, items }]`), `fallback` sind die Elemente der Standard-Wiedergabeliste der Gruppe, und `rev` ist ein Hash des Inhalts zur Erkennung von Änderungen. Jedes Element hat `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, optionale Anfrage-`headers` und `resolve` (`url`, oder `lan` für Medien, die der Bildschirm im lokalen Netzwerk findet). Erfordert den Header `x-device-secret` (401); 404, wenn das Gerät keiner Bildschirmgruppe zugewiesen ist oder die Gruppe nicht mehr existiert |
| POST | `/status/:deviceId` | Public | — | Den Status eines Bildschirms melden. Der JSON-Body wird als `status` des Geräts gespeichert, und sein `lastActiveDate` wird aktualisiert. Erfordert den Header `x-device-secret` (401) |

## Bildschirmbereitschaft {#screen-readiness}

Basispfad: `/doing/screenReadiness`

Einstellungen für die optionale Samstags-E-Mail, die Bildschirme auflistet, die für den Sonntag nicht bereit sind.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` listet auf, wer ausgewählt werden kann, als `[{ id, displayName }]`: alle mit Plans.Edit, Kirchenadministratoren und der Aufrufer selbst |
| POST | `/` | JWT | Plans.Edit | Die Einstellungen speichern. Body: `{ enabled, personIds }`. IDs, die nicht in `people` stehen, werden verworfen. Gibt die gespeicherten `{ enabled, personIds }` zurück; `400`, wenn `enabled` wahr ist und niemand übrig bleibt |

## Bildschirmgruppen

Basispfad: `/doing/screenGroups`

Eine Bildschirmgruppe ist eine Menge von Bildschirmen, die einen Zeitplan teilen. `defaultPlaylistId` nennt die Standard-Wiedergabeliste der Gruppe, die im Bildschirm-Manifest als `fallback` zurückgegeben wird.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Bildschirmgruppen nach Name auflisten |
| GET | `/:id` | JWT | Plans.Edit | Eine Bildschirmgruppe anhand der ID abrufen |
| POST | `/` | JWT | Plans.Edit | Bildschirmgruppen erstellen oder aktualisieren (als Stapel). Felder: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Eine Bildschirmgruppe und ihre Zeitplaneinträge löschen |

## Wiedergabelisten

Basispfad: `/doing/playlists`

Eine Wiedergabeliste ist eine benannte, geordnete Liste von Medienelementen `items`, jeweils `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` mit einem `mediaType` von `video`, `image` oder `audio`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Wiedergabelisten nach Name auflisten |
| GET | `/:id` | JWT | Plans.Edit | Eine Wiedergabeliste anhand der ID abrufen |
| POST | `/` | JWT | Plans.Edit | Wiedergabelisten erstellen oder aktualisieren (als Stapel). Felder: `name`, `items`; der Server setzt `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Eine Wiedergabeliste löschen |

## Zeitplaneinträge

Basispfad: `/doing/scheduleEntries`

Ein Zeitplaneintrag setzt Inhalte in den Kalender einer Bildschirmgruppe (`screenGroupId`). `targetType` ist `playlist` (`targetId` ist eine ID einer Wiedergabeliste), `planType` (`targetId` ist eine ID eines Plantyps, und der Bildschirm spielt den aktuellen Plan dieses Plantyps) oder `providerFolder` (`providerId` und `providerPath`). `start` und `end` sind Ortszeiten in der Zeitzone der Gemeinde im Format `YYYY-MM-DDTHH:mm:ss` ohne Versatz. `recurrenceRule` ist eine iCalendar-RRULE-Zeichenfolge (eine Regel, die häufiger als täglich wiederholt, wird einmal abgespielt), und `exceptionDates` listet Daten auf, die übersprungen werden. `endBehavior` ist `loop` (Standard), `fallback` oder `teacherPaced`; das ausgemusterte `holdLast` wird als `teacherPaced` abgespielt. `enabled` ist standardmäßig true. Überschneiden sich Einträge, wird der zuletzt begonnene abgespielt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Alle Zeitplaneinträge der Gemeinde nach `start` auflisten |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Die Zeitplaneinträge einer Bildschirmgruppe nach `start` auflisten |
| GET | `/:id` | JWT | Plans.Edit | Einen Zeitplaneintrag anhand der ID abrufen |
| POST | `/` | JWT | Plans.Edit | Zeitplaneinträge erstellen oder aktualisieren (als Stapel) |
| DELETE | `/:id` | JWT | Plans.Edit | Einen Zeitplaneintrag löschen |

## Verwandte Seiten

- [Membership-Endpunkte](./membership.md) — Personen, Gruppen, Rollen und Berechtigungen
- [Attendance-Endpunkte](./attendance.md) — Erfassung von Gottesdiensten und Besuchen
- [Modulstruktur](../module-structure.md) — Muster der Code-Organisation
