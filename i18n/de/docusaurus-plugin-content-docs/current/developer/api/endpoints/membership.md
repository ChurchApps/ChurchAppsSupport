---
title: "Membership-Endpunkte"
description: "Endpunkt-Referenz der ChurchApps-Membership-API: Personen, Haushalte, Gruppen, Listen, benutzerdefinierte Felder, Rollen, Formulare, Einstellungen, Domains, Webhooks und Audit-Logs mit Auth- und Berechtigungsregeln."
---

# Membership-Endpunkte

<div class="article-intro">

Das Membership-Modul verwaltet Personen, Gemeinden, Campus, Gruppen, Haushalte, gespeicherte Listen, benutzerdefinierte Personenfelder, Rollen, Berechtigungen, Formulare und Einstellungen. Es ist das größte Modul und stellt die zentrale Identitäts- und Autorisierungsschicht für alle anderen Module bereit. Außerdem enthält es die Verwaltungswerkzeuge auf Gemeindeebene: Domains und Websites, Webhooks, das Audit-Log, rückgängig machbare Stapel, DSGVO-Export und -Löschung sowie die Zustandsprüfungen des Servers.

</div>

**Basispfad:** `/membership`

## Personen {#people}

Basispfad: `/membership/people`

Wenn in einer Zeile **Member** steht, wird ein Aufrufer ohne People.View gemäß der Einstellung `directoryVisibility` der Gemeinde zugelassen: `Members` (Standard) lässt den Mitgliedsstatus Member oder Staff zu, `Regular Attendees` fügt Regular Attendee hinzu, `Everyone` zusätzlich Visitor, und `Staff` lässt niemanden zu.

Ein als **Member** zugelassener Aufrufer, dem außerdem People.Edit fehlt, erhält Verzeichnisfelder nur von den Routen, die Personen auflisten oder suchen: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` und `allowDirectMessages`. `contactInfo` lässt alles aus, was die Person verbirgt, und eine E-Mail- oder Telefonsuche trifft keinen Wert, den der Aufrufer nicht sehen kann.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | Alle Personen der Gemeinde auflisten. Aufrufer ohne People.View oder People.Edit erhalten nur Verzeichnisfelder. Jede Person mit einem Haushalt trägt außerdem `householdOrder`, ihre Position darin, gezählt ab 0: Haushaltsvorstand, Ehepartner, Kinder, danach alle übrigen, jeweils der Älteste zuerst und dann nach Name. Er wird aus den zurückgegebenen Personen berechnet und nie gespeichert, sodass Clients eine Familie auch ohne Geburtsdaten sortieren können |
| GET | `/list?pageSize=` | JWT | People.View or Member | Personen in alphabetischer Reihenfolge (zuerst Nachname, dann Vorname). `pageSize` begrenzt die Anzahl der zurückgegebenen Personen; weglassen oder `0` senden, um alle abzurufen. Aufrufer ohne People.View benötigen Verzeichniszugriff und erhalten die Verzeichnisansicht: Personen, die widersprochen haben, und Personen außerhalb der Stufe `directoryVisibility` der Gemeinde werden ausgelassen, und Kontaktfelder, die der Aufrufer nicht sehen darf, werden entfernt |
| GET | `/:id` | JWT | People.View or own record | Eine Person anhand der ID abrufen (enthält Formularübermittlungen) |
| GET | `/:id/household` | JWT | People.View or Member | Der Haushalt der Person, so wie das Verzeichnis ihn auflistet: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]`, wenn die Person keinen Haushalt hat oder nicht im Verzeichnis steht |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Mehrere Personen anhand kommagetrennter IDs abrufen. Aufrufer mit People.ViewNames ohne People.View erhalten das Basismodell; Personen, die widersprochen haben, werden ausgelassen (außer dem Aufrufer selbst) |
| GET | `/basic?ids=` | JWT | — | Basisinformationen (nur Name) für mehrere Personen abrufen |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, sortiert nach Nachname und dann Vorname, für kommagetrennte IDs, die der Aufrufer bereits kennt. So können Rollen ohne People.View (Spenden, Anwesenheit) Personen beschriften. Keine Suche, kein Verzeichnisfilter |
| POST | `/names` | JWT | Any church permission | Wie `GET /names`. Body: `{ peopleIds }` (oder `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Kürzlich hinzugefügte Personen. Aufrufer mit People.ViewNames ohne People.View (auch Mitglieder mit Verzeichniszugriff) erhalten das Basismodell (`id`, `name.display`, `photo`, `membershipStatus`); Personen, die widersprochen haben, werden ausgelassen |
| GET | `/guest-register/options?churchId=` | Public | — | Checkliste für die Gästeanmeldung per QR-Code: gibt `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }` zurück, jeweils `"off"`, `"optional"` oder `"required"` (aus der öffentlichen Einstellung `guestRegistrationFields` gelesen; fehlende oder fehlerhafte Werte fallen für E-Mail und Telefon auf optional und für den Rest auf off zurück). Erfordert `enableQRGuestRegistration`, sofern die Anfrage kein passendes Site- oder Gemeinde-Token mitsendet; ratenbegrenzt (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Personen nach Name oder E-Mail suchen (bis zu 100, sortiert nach Nachname und dann Vorname). Aufrufer mit People.ViewNames ohne People.View (auch Mitglieder mit Verzeichniszugriff) erhalten bei einer Namenssuche das Basismodell; eine Suche nach `email` liefert `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Nach Telefonnummer suchen |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Personen einer bestimmten Gruppe abrufen. `401`, sofern der Aufrufer nicht GroupMembers.View hat oder zur Gruppe gehört |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Alle Personen eines Haushalts abrufen. Ein Aufrufer mit Attendance.Checkin, aber ohne eine der beiden Personenberechtigungen, erhält das Check-in-Modell (Name, Foto, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Alle anderen ohne People.View oder People.Edit können nur ihren eigenen Haushalt lesen (sonst 401) |
| GET | `/attendance` | JWT | People.Edit | Teilnehmer mit Filtern laden (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Zählwerte für die Personen der Gemeinde: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` enthält je Altersgruppe einen Eintrag `{ group, female, male, unassigned }` (`0-3` bis `65+`, es werden nur Personen mit Geburtsdatum gezählt). Die übrigen sind Listen `{ name, count }` (`campus` enthält zusätzlich die `id` des Campus); leere Werte werden als `Unassigned` gezählt |
| GET | `/possibleDuplicates` | JWT | People.Edit | Gemeindeweite Suche nach wahrscheinlichen Doppelten. Gibt bis zu 100 Paare als `{ person1, person2, matchedOn }` zurück, wobei `matchedOn` `email`, `phone` und/oder `nameBirthDate` (gleicher Vorname, Nachname und Geburtsdatum) auflistet. Treffer bei E-Mail und Telefon setzen außerdem denselben Vornamen voraus, und ein Wert, den mehr als sechs Personen teilen, wird übersprungen |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Zeitleistendaten für Personen und Gruppen laden. Ohne People.View werden Personen als Basismodell zurückgegeben, ohne diejenigen, die sich abgemeldet haben. Ohne GroupMembers.View werden vertrauliche Gruppen, denen der Aufrufer nicht angehört, ausgelassen |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Person für die Verzeichnisansicht abrufen (berücksichtigt die Sichtbarkeitseinstellungen). Als ID `all` senden, um das gesamte Verzeichnis abzurufen. Mit People.View erhält der Aufrufer den vollständigen Datensatz mit Formularübermittlungen bzw. bei `all` alle Personen. Wer den eigenen Datensatz abfragt, erhält ebenfalls den vollständigen Datensatz. Alle anderen Aufrufer benötigen Verzeichniszugriff (sonst 401) und erhalten Name, Foto, `membershipStatus` und die Kontaktfelder, die die Sichtbarkeitsregeln erlauben; bei `all` erhalten sie das Basismodell der Personen in der Stufe `directoryVisibility` der Gemeinde, ohne diejenigen, die widersprochen haben |
| GET | `/claim/:churchId` | JWT | — | Einen Personendatensatz für den aktuellen Benutzer in einer Gemeinde beanspruchen |
| POST | `/` | JWT | People.Edit or EditSelf | Personen erstellen oder aktualisieren (als Stapel) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Personen durchsuchen (POST-Variante). Body: `{ term }` oder `{ email }`; gleiche Regeln für reine Namenssuche wie bei `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Suche mit mehreren Bedingungen (Alter, birthMonth, membershipStatus usw.). Eine `hasLogin`-Bedingung (`"true"` oder `"false"`) erfordert People.View und liefert ohne diese Berechtigung 403. Der Body ist ein Array von Bedingungen; ein leerer Body bedeutet keine Bedingungen, jeder andere Nicht-Array-Body liefert 400 |
| POST | `/loadOrCreate` | Public | — | Eine Person anhand der E-Mail finden oder anlegen. Body: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | Gästeanmeldung per QR-Code. Body: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (1–10 Mitglieder; email/phone/maritalStatus gelten nur für das erste Mitglied). Von der Gemeinde deaktivierte Felder werden verworfen; fehlende Pflichtfelder oder ungültige Werte liefern 400. Zuerst werden bestehende Personen wiederverwendet: Ein Mitglied passt, wenn genau eine nicht entfernte Person denselben Vornamen (ohne Berücksichtigung der Groß-/Kleinschreibung) und dieselbe E-Mail oder dieselben Telefonziffern (privat, geschäftlich oder mobil) hat; ein Mitglied ohne E-Mail oder Telefon passt über den Vornamen innerhalb des zugeordneten Haushalts. Passende Personen werden nie verändert. Nicht zugeordnete Mitglieder treten dem passenden Haushalt bei, andernfalls wird ein neuer Haushalt angelegt (benannt nach dem Nachnamen des ersten Mitglieds), als `membershipStatus: "Visitor"` mit der gemeinsamen `address`. `comments` wird als Notiz beim ersten Mitglied gespeichert; alle werden, falls gesetzt, der privaten Gruppe `guestRegistrationGroupId` hinzugefügt. Ist `guestRegistrationRecordAttendance` auf `"true"` gesetzt, wird außerdem die Anwesenheit für die planmäßigen Gottesdienstzeiten dieser Gruppe erfasst, deren Check-in-Fenster gerade geöffnet ist. Gibt `{ householdId, people: [{ id, name }] }` zurück und spiegelt die übermittelten statt der gespeicherten Namen wider. Gleiche Regeln zu Opt-in/Token und Ratenbegrenzung wie beim Options-Aufruf |
| POST | `/household/:householdId` | JWT | People.Edit | Haushaltszuordnungen der Mitglieder aktualisieren |
| POST | `/public/email` | Public | — | Eine E-Mail an eine Person senden. Body: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Einen Satz von Angaben mit vorhandenen Personen abgleichen, zum Beispiel bevor ein Datensatz angelegt wird. Body: `{ email, phone, firstName, lastName, birthDate }` (alle optional). Gibt bis zu 25 Personen zurück, deren E-Mail übereinstimmt, deren private, geschäftliche oder mobile Nummer dieselben Ziffern hat oder die denselben Vornamen, Nachnamen und dasselbe Geburtsdatum haben. Gibt `[]` zurück, wenn der Body weder E-Mail noch Telefon sowie keinen vollständigen Namen mit Geburtsdatum enthält. Aufrufer ohne People.View erhalten nur Personen, die im Verzeichnis aufgeführt sind |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | Zwei Datensätze zusammenführen. Body: `{ winnerId, loserId, person? }`, wobei `person` die beizubehaltenden Feldwerte enthält. Gruppenmitgliedschaften, Anwesenheit, Spenden, Formulare, Notizen und alles Übrige werden zu `winnerId` verschoben, und `loserId` wird entfernt, alles oder nichts. Der Aufrufer braucht außerdem Ansichtszugriff auf Gruppenmitglieder, Anwesenheit und Spenden, Zugriff auf Formulare sowie Bearbeitungszugriff überall dort, wo die entfernte Person Datensätze hat; andernfalls `401` mit dem Grund in `error`. `400`, wenn eine ID fehlt, beide gleich sind oder `loserId` der eigene Datensatz des Aufrufers ist; `404`, wenn eine der Personen nicht gefunden wird. Gibt `{ id, removedId, sharedLogin }` zurück |
| POST | `/stationGuest` | Station key | Attendance.Checkin | Einen Gast von einer Check-in-Station zu einem bestehenden Haushalt hinzufügen. Body: `{ first, last, email, householdId }`. Gibt `{ id }` zurück. `403` bei jeder anderen Art von Anmeldeinformation; `400`, wenn ein Feld fehlt oder der Haushalt nicht existiert |
| POST | `/familyMember` | JWT | People.EditSelf | Eine Person dem eigenen Haushalt des Aufrufers hinzufügen. Body: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; nur `first` ist erforderlich (ohne diesen Wert 400). `last` ist standardmäßig der Nachname des Aufrufers, `householdRole` (`Head`, `Spouse`, `Child` oder `Other`) standardmäßig `Other`. Ein Aufrufer, der nicht Haushaltsvorstand oder Ehepartner des Haushalts ist (oder von dem bekannt ist, dass er unter 18 ist), kann kein `Head` oder `Spouse` hinzufügen; die Rolle wird als `Other` gespeichert. `photo` ist eine PNG-Data-URL mit bis zu 5 MB; alles andere wird ignoriert. Gibt 403 zurück, wenn die Gemeinde eine Verzeichnis-Genehmigungsgruppe hat (Einstellung `directoryApprovalGroupId`), und 401, wenn der Aufrufer keinen Personendatensatz oder Haushalt hat. Sendet `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Dieselben Werte für mehrere Personen setzen. Body: `{ personIds, updates }`, wobei `updates` `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` und `school` enthalten kann; andere Schlüssel werden ignoriert. Gibt 400 zurück, wenn `personIds` leer ist oder `updates` keinen dieser Schlüssel enthält, und 404 (mit `missingIds`), wenn eine ID nicht zur Gemeinde gehört; in diesem Fall wird nichts geändert. Gibt `{ success, updatedIds, count, batchId }` zurück und sendet für jede Person `person.updated`. Die `batchId` kann über [Stapel](#batches) rückgängig gemacht werden |
| POST | `/bulk-delete` | JWT | People.Edit | Mehrere Personen auf einmal löschen. Body: `{ personIds }`. Gibt 400 zurück, wenn die Liste leer ist, und 404 (mit `missingIds`), wenn eine ID nicht zur Gemeinde gehört; in diesem Fall wird nichts gelöscht. Gibt `{ success, deletedIds, count, batchId }` zurück und sendet für jede Person `person.destroyed`. Die `batchId` kann über [Stapel](#batches) rückgängig gemacht werden |
| DELETE | `/:id` | JWT | People.Edit | Eine Person löschen |

### Beispiel: Personen suchen

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Beispiel: Person anlegen

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Benutzer {#users}

Basispfad: `/membership/users`

Informationen zu den Endpunkten für Anmeldung, Registrierung und Passwortverwaltung finden Sie unter [Authentifizierung und Berechtigungen](./authentication.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | Anmelden (E-Mail/Passwort, JWT-Erneuerung oder authGuid) |
| POST | `/register` | Public | — | Einen neuen Benutzer registrieren |
| POST | `/forgot` | Public | — | E-Mail zum Zurücksetzen des Passworts senden |
| POST | `/setPasswordGuid` | Public | — | Passwort über die Auth-GUID aus dem E-Mail-Link setzen |
| POST | `/verifyCredentials` | Public | — | E-Mail/Passwort prüfen und zugehörige Gemeinden zurückgeben |
| POST | `/loadOrCreate` | JWT | — | Einen Benutzer anhand von E-Mail/Benutzer-ID finden oder anlegen |
| POST | `/setDisplayName` | JWT | — | Vor- und Nachname des Benutzers aktualisieren |
| POST | `/updateEmail` | JWT | — | E-Mail-Adresse eines Benutzers ändern. Body: `{ email, userId?, code? }`. Ändert ein Aufrufer seine eigene Adresse und kann der Server E-Mails senden, sendet eine Anfrage ohne `code` einen 6-stelligen Code an die neue Adresse und gibt den unveränderten Benutzer mit `codeSent: true` zurück; wird sie mit `code` innerhalb von 15 Minuten wiederholt, wird die Änderung vorgenommen. 400 bei einem falschen oder abgelaufenen Code, 429 nach zu vielen Codes oder Versuchen |
| POST | `/updatePassword` | JWT | — | Passwort des Benutzers ändern (mind. 6 Zeichen) |
| POST | `/updateOptedOut` | JWT | — | Den Status „Verzeichnis widersprochen“ einer Person setzen |
| POST | `/sendInviteEmail` | JWT | People.Edit | Eine Einladung per E-Mail an eine Person in dieser Gemeinde senden (`email`, `personName`, `contextName`). Die Schaltfläche lautet **Sign Up** für Personen ohne Konto und **Log In** für bestehende Benutzer. Ein Benutzer, der sich noch nie angemeldet hat, erhält stattdessen einen Link **Set Your Password**, der nach 7 Tagen abläuft. Es handelt sich um eine feste Vorlage, daher zählt sie nicht zum täglichen E-Mail-Limit der Gemeinde. Sie hat stattdessen eigene Limits: 5 Einladungen pro Tag an eine Adresse und 300 pro Tag für die Gemeinde (danach `429`) |
| GET | `/search?term=` | JWT | Server.Admin | Alle Benutzer nach Name/E-Mail durchsuchen |
| DELETE | `/` | JWT | — | Das Konto des aktuellen Benutzers löschen |

## Gemeinden

Basispfad: `/membership/churches`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Gemeinden des aktuellen Benutzers laden |
| GET | `/current` | JWT | — | Die eigene Gemeinde des Aufrufers als `{ id, name, subDomain }`, für Clients, die nur ein Token besitzen. 404, wenn die Gemeinde nicht mehr existiert |
| GET | `/:id` | JWT | — | Gemeinde anhand der ID abrufen |
| GET | `/:id/getDomainAdmin` | JWT | — | Den Domain-Admin-Benutzer einer Gemeinde abrufen |
| GET | `/:id/impersonate` | JWT | Server.Admin | Eine Gemeinde imitieren (nur Server-Admin) |
| GET | `/all?term=` | JWT | Server.Admin | Alle Gemeinden durchsuchen (Admin) |
| GET | `/search/?name=` | Public | — | Gemeinden nach Name durchsuchen |
| GET | `/lookup/?subDomain=&id=` | Public | — | Eine Gemeinde anhand der Subdomain oder ID suchen |
| POST | `/` | JWT | Settings.Edit | Gemeindedetails aktualisieren |
| POST | `/add` | JWT | — | Eine neue Gemeinde registrieren. Pflichtfelder: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Gemeinden nach Name durchsuchen (POST-Variante) |
| POST | `/select` | JWT | — | Eine Gemeinde auswählen/wechseln. Body: `{ churchId }` oder `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Eine Gemeinde archivieren oder das Archiv aufheben |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Einer Gemeinde erlauben, eigene E-Mails zu versenden (E-Mail-Vorlagen, Nachfass-E-Mails zu Formularen, Workflow-E-Mails), oder diese Freigabe zurückziehen. Body: `{ approved }`. Setzt oder löscht das Datum `emailApprovedDate` der Gemeinde und gibt die Gemeinde zurück. 404, wenn die Gemeinde nicht existiert |
| POST | `/byIds` | Public | — | Mehrere Gemeinden anhand von IDs laden |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Gemeinden löschen, die seit 7 oder mehr Tagen verlassen wurden |

## Campus {#campuses}

Basispfad: `/membership/campuses`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Die Campus der Gemeinde nach Name sortiert auflisten |
| GET | `/:id` | JWT | — | Einen Campus anhand der ID abrufen |
| GET | `/public/:churchId` | Public | — | Die Campus einer Gemeinde nur als `{ id, name }`, für öffentliche Campus-Filter wie den Gruppen-Browser |
| POST | `/` | JWT | Settings.Edit | Campus erstellen oder aktualisieren (als Stapel). Felder: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Einen Campus löschen. Die Zeile wird als entfernt markiert und erscheint in keiner der obigen Abfragen mehr |

## Gruppen

Basispfad: `/membership/groups`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Gruppen auflisten |
| GET | `/:id` | JWT | — | Gruppe anhand der ID abrufen |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Gruppen nach Gottesdienstfiltern durchsuchen |
| GET | `/my` | JWT | — | Gruppen des aktuellen Benutzers abrufen |
| GET | `/my/:tag` | JWT | — | Gruppen des aktuellen Benutzers nach Schlagwort gefiltert abrufen |
| GET | `/tag/:tag` | JWT | — | Alle Gruppen mit einem bestimmten Schlagwort abrufen |
| GET | `/public/:churchId/:id` | Public | — | Eine öffentliche Gruppe anhand von Gemeinde und ID abrufen |
| GET | `/public/:churchId/tag/:tag` | Public | — | Öffentliche Gruppen nach Schlagwort abrufen |
| GET | `/public/:churchId/label?label=` | Public | — | Öffentliche Gruppen nach Bezeichnung abrufen |
| GET | `/public/:churchId/slug/:slug` | Public | — | Eine öffentliche Gruppe anhand des Slugs abrufen |
| GET | `/public/:churchId/list` | Public | — | Die Gruppen einer Gemeinde mit dem Schlagwort `standard` auflisten; archivierte und vertrauliche Gruppen werden ausgelassen. Sortiert nach Kategorie und dann Name, jeweils mit `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | Eine Zeile je Gruppe `standard`: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` und `leaves90` zählen die letzten 90 Tage, und `churnRate90` ist der Anteil der Abgänge in Prozent der Gruppengröße zu Beginn dieses Zeitraums |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Zustandsdetails für eine Gruppe: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` enthält `{ month, joins, leaves }` für jeden der letzten 12 Kalendermonate, und `demographics` enthält die Aufschlüsselungen `gender` und `ageGroups` der Mitglieder |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Dienstpläne, mit denen die Gruppe über [Zugehörige Gruppen](#associated-groups) des Inhaltstyps `planType` verknüpft ist, neueste Dienstdaten zuerst. Eine Verknüpfung, deren `settings` `past` oder `future` ist, beschränkt ihre Pläne auf diese Seite von heute. Gibt 403 für Aufrufer zurück, die kein Mitglied sind und keine der beiden Berechtigungen haben, und `[]`, wenn kein Plantyp verknüpft ist |
| POST | `/` | JWT | Groups.Edit | Gruppen erstellen oder aktualisieren (generiert den Slug automatisch). Der Body ist ein Array; `400`, wenn er keines ist oder wenn einer Gruppe weder `name` noch `slug` fehlt |
| DELETE | `/:id` | JWT | Groups.Edit | Eine Gruppe löschen (löscht bei Dienstbereichsgruppen auch die untergeordneten Teams) |

## Gruppenmitglieder

Basispfad: `/membership/groupmembers`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Gruppenmitglied anhand der ID abrufen |
| GET | `/` | JWT | GroupMembers.View* | Gruppenmitglieder auflisten. Filtern mit `?groupId=`, `?groupIds=` oder `?personId=`. *Ebenfalls erlaubt, wenn der Benutzer in der Gruppe ist oder die eigene personId abfragt, sowie für `?groupId=` jeder nicht vertraulichen Gruppe, wenn der Benutzer Attendance.View oder Attendance.Edit besitzt (Mitglieder unter 13 Jahren werden dann einbezogen) |
| GET | `/my` | JWT | — | Gruppenmitgliedschaften des aktuellen Benutzers abrufen |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Einfache Mitgliederliste einer Gruppe abrufen (`id`, `groupId`, `personId`, `displayName`). Bei einer vertraulichen Gruppe muss der Aufrufer dazugehören oder GroupMembers.View haben (sonst 401). Mitglieder, die bekanntermaßen unter 13 Jahre alt sind, werden ausgelassen, sofern der Aufrufer nicht GroupMembers.View, Attendance.View oder Attendance.Edit hat oder die Gruppe leitet |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Gruppenleitungen abrufen (öffentlich) |
| GET | `/public/:churchId/:groupId` | Public | — | Die öffentliche Teilnehmerliste einer Gruppe abrufen (minimale Felder: `personId`, `displayName`, `leader`, Foto). Nur wenn die Gruppe über `publicRoster` zustimmt und weder archiviert noch vertraulich ist; versorgt das Element `staffGrid` des Website-Builders |
| POST | `/` | JWT | GroupMembers.Edit | Gruppenmitglieder hinzufügen oder aktualisieren |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Mehrere Personen einer Gruppe hinzufügen. Body: `{ groupId, personIds }`. Personen, die bereits in der Gruppe sind, werden übersprungen; die übrigen treten als Nicht-Leitung bei. Gibt `{ success, addedIds, count, batchId }` zurück (`addedIds` sind Personen-IDs) und sendet für jede Person `group.member.added`. 400, wenn `groupId` oder `personIds` fehlt. Die `batchId` kann über [Stapel](#batches) rückgängig gemacht werden |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Mehrere Personen aus einer Gruppe entfernen. Body: `{ groupId, personIds }`. IDs, die nicht in der Gruppe sind, werden ignoriert. Gibt `{ success, removedIds, count, batchId }` zurück (`removedIds` sind Personen-IDs) und sendet für jede Person `group.member.removed`. 400, wenn `groupId` oder `personIds` fehlt. Die `batchId` kann über [Stapel](#batches) rückgängig gemacht werden |
| POST | `/self` | JWT | — | Als angemeldete Person einer Gruppe beitreten. Body: `{ groupId }` (ohne diesen Wert 400). Funktioniert nur, wenn der `joinPolicy` der Gruppe `open` ist, was der Standard ist. Gibt 409 mit `{ redirect: "request" }` zurück, wenn die Gruppe Beitrittsanfragen annimmt (siehe [Beitrittsanfragen zu Gruppen](#group-join-requests)), 403, wenn die Gruppe `closed` ist, ein Dienstbereich ist (mit `ministry` markiert, unabhängig von ihrem `joinPolicy`) oder eine vertrauliche Gruppe ist, die keine Anfragen annimmt, 404, wenn sie fehlt oder archiviert ist, und 401, wenn der Aufrufer keinen Personendatensatz hat. Ein Aufrufer, der bereits Mitglied ist, erhält die bestehende Mitgliedschaft zurück. Sendet `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Ein Gruppenmitglied entfernen |

## Beitrittsanfragen zu Gruppen {#group-join-requests}

Basispfad: `/membership/groupjoinrequests`

Anfragen, einer Gruppe beizutreten, deren `joinPolicy` `request` ist. Der `status` einer Anfrage ist `pending`, `approved`, `declined` oder `cancelled`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Die Anfragen der angemeldeten Person, neueste zuerst, jeweils mit `id` und `name` der Gruppe in `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Offene Anfragen für eine Gruppe, älteste zuerst, jeweils mit Name, Foto und E-Mail des Anfragenden in `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Jede offene Anfrage der Gemeinde, älteste zuerst, mit `person` und `group` |
| POST | `/` | JWT | — | Als angemeldete Person um Beitritt zu einer Gruppe bitten. Body: `{ groupId, message }` (ein einzelnes Objekt; `message` ist optional und wird auf 1.000 Zeichen gekürzt). Gibt 400 ohne `groupId` oder wenn die Gruppe keine Anfragen annimmt zurück, 404, wenn die Gruppe fehlt oder archiviert ist, und 409, wenn der Aufrufer bereits Mitglied ist. Eine zweite Anfrage, während eine offen ist, liefert die bestehende zurück. Benachrichtigt die Leitungen der Gruppe und sendet `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Eine offene Anfrage genehmigen: Die Person wird als Nicht-Leitung der Gruppe hinzugefügt, die Anfrage wird als `approved` markiert, der Anfragende benachrichtigt und `group.member.added` gesendet. 404, wenn nicht gefunden, 400, wenn sie nicht mehr offen ist |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Eine offene Anfrage ablehnen und den Anfragenden benachrichtigen. Body: `{ declineReason }` (optional, auf 500 Zeichen gekürzt und in der Benachrichtigung enthalten). 404, wenn nicht gefunden, 400, wenn sie nicht mehr offen ist |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Eine Anfrage abbrechen. Eine offene Anfrage wird als `cancelled` markiert statt gelöscht, und eine bereits entschiedene Anfrage bleibt unverändert. 404, wenn nicht gefunden |

## Zugehörige Gruppen {#associated-groups}

Basispfad: `/membership/associatedGroups`

Verknüpft eine Gruppe über `contentType` und `contentId` mit einem anderen Datensatz. Plantypen nutzen dies (`contentType` `planType`), um festzulegen, welche Gruppen ihre Pläne sehen; siehe `GET /membership/groups/:id/plans`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | Die mit einem Datensatz verknüpften Gruppen als Zeilen `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | Die mit einer Gruppe verknüpften Datensätze. `contentType` ist optional und begrenzt das Ergebnis auf einen Typ |
| POST | `/` | JWT | Plans.Edit | Verknüpfungen erstellen oder aktualisieren (als Stapel). Jedes Element: `{ contentType, contentId, groupId, settings }`. Bei einer Verknüpfung `planType` begrenzt ein `settings` von `past` oder `future` die Pläne, die die Gruppe sieht |
| DELETE | `/:id` | JWT | Plans.Edit | Eine Verknüpfung löschen |

## Haushalte

Basispfad: `/membership/households`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | Alle Haushalte auflisten |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Haushalt anhand der ID abrufen |
| POST | `/` | JWT | People.Edit | Haushalte erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | People.Edit | Einen Haushalt löschen |

## Abholberechtigte im Haushalt {#household-pickup}

Basispfad: `/membership/householdpickup`

Die Personen auf der Abholliste eines Haushalts, jeweils mit einem `status` von `trusted` oder `notAuthorized`. Das Check-in liest die Liste, damit ein Terminal beim Check-out anzeigen kann, wer abholen darf.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Die Abholpersonen eines Haushalts auflisten, sortiert nach `status` und dann `name` |
| POST | `/` | JWT | People.Edit | Abholpersonen erstellen oder aktualisieren (als Stapel). Jedes Element: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl` und `notes` sind optional |
| DELETE | `/:id` | JWT | People.Edit | Eine Abholperson löschen |

## Listen {#lists}

Basispfad: `/membership/lists`

Gespeicherte Personenlisten. Eine Liste speichert einen Regelbaum `rules`, `{ match, conditions, groups }`, den der Server auswertet, um ihre Personen zu finden: `match` ist `all`, `any` oder `none`, und jede Bedingung nennt einen `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` oder `list`). Die Bedingungen für benutzerdefinierte Felder finden Sie unter [Benutzerdefinierte Personenfelder](../custom-fields.md#filtering-people-and-saved-lists). Eine Liste mit `scope` `private` gehört der Person, die sie angelegt hat; alle anderen erhalten dafür 404.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Gespeicherte Listen auflisten, sortiert nach Kategorie und dann Name, jeweils mit `createdByPersonName`. Private Listen anderer Personen werden ausgelassen |
| GET | `/:id` | JWT | People.View | Eine Liste anhand der ID abrufen. 404, wenn sie nicht existiert oder eine private Liste einer anderen Person ist |
| GET | `/:id/people` | JWT | People.View | Die Regeln der Liste auswerten und die passenden Personen zurückgeben. 400, wenn die Liste keine `rules` hat. Eine Liste, deren Regeln nach Spenden filtern, benötigt außerdem Donations.View (sonst 401) |
| POST | `/preview` | JWT | People.View | Regeln auswerten, ohne eine Liste zu speichern, und die passenden Personen zurückgeben. Body: `{ rules, householdInclusion }`; `rules` ist erforderlich (sonst 400). Regeln, die nach Spenden filtern, benötigen außerdem Donations.View (sonst 401) |
| POST | `/` | JWT | People.Edit | Listen erstellen oder aktualisieren (als Stapel). Felder: `name`, `category`, `rules`, `conditions`, `scope` (standardmäßig `org`, oder `private`), `householdInclusion` (standardmäßig `none`, `children` oder `household`), `autoRefresh`, `notifyOnChange` und `actions`. Der Ersteller wird beim Anlegen der Liste gesetzt und ändert sich nicht. Regeln, die nach Spenden filtern, benötigen außerdem Donations.View (sonst 401). Das Aktualisieren einer Liste, die der Aufrufer nicht sehen kann, liefert 404 |
| DELETE | `/:id` | JWT | People.Edit | Eine Liste und ihre gespeicherten Mitglieder löschen. 404 für die private Liste einer anderen Person |

## Personenfelder {#person-fields}

Basispfad: `/membership/personfields`

Die Definitionen der benutzerdefinierten Personenfelder einer Gemeinde. Die Feldtypen, die Wertformate und die Filterung von Personen nach diesen Feldern finden Sie unter [Benutzerdefinierte Personenfelder](../custom-fields.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Die benutzerdefinierten Personenfelder der Gemeinde auflisten, sortiert nach `sort` und dann `name`. Felder, deren eigenes `permissions.view` der Aufrufer nicht erfüllt, werden ausgelassen |
| POST | `/` | JWT | People.Edit | Felder erstellen oder aktualisieren (als Stapel). Jedes Element: `{ name, fieldType, choices, sort }`. Eine Aktualisierung ersetzt jede Eigenschaft, daher löscht das Weglassen von `choices` die Auswahlmöglichkeiten. Das Ändern eines Feldes, das ein Anpassungspaket besitzt, oder eines Feldes mit eigenen Berechtigungen erfordert Settings.Edit (sonst 403) |
| DELETE | `/:id` | JWT | People.Edit | Ein Feld und alle dafür gespeicherten Werte löschen. Ein Feld, das ein Anpassungspaket besitzt, wird stattdessen archiviert (Werte bleiben erhalten) und erfordert Settings.Edit |

Seit November 2026 werden diese Personenfelder als [benutzerdefinierte Felder](#custom-fields) mit `entityType` `person` gespeichert, sodass diese Ressource und `/personfieldvalues` neben den neuen Feldern weiter funktionieren.

## Werte der Personenfelder {#person-field-values}

Basispfad: `/membership/personfieldvalues`

Was jede Person für jedes benutzerdefinierte Feld gespeichert hat, immer als Zeichenfolge. Siehe [Benutzerdefinierte Personenfelder](../custom-fields.md#field-values).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | Jeden gespeicherten Wert eines benutzerdefinierten Feldes für eine Person |
| GET | `/field/:fieldId` | JWT | People.View | Den Wert eines Feldes für jede Person, die einen hat |
| POST | `/` | JWT | People.Edit | Werte setzen oder löschen (als Stapel). Jedes Element: `{ personId, fieldId, value }`. Werte werden über Person und Feld zugeordnet, daher wird ein bestehender Wert ersetzt, und ein leerer `value` löscht ihn. Gibt jeden jetzt gespeicherten Wert für jede in der Anfrage genannte Person zurück |

## Anpassungen {#customizations}

Basispfad: `/membership/customizations`

Die Anpassungspakete einer Gemeinde: JSON-Manifeste, die benutzerdefinierte Felder deklarieren und sie auf Bildschirmen von B1 Admin platzieren. Das Format des Manifests finden Sie unter [Anpassungen](../../../b1-admin/settings/customizations.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | Die aktivierten Pakete der Gemeinde in ihrer Reihenfolge, zum Rendern. Sendet ein schwaches ETag, sodass ein unveränderter Satz als 304 zurückkommt |
| GET | `/` | JWT | Settings.Edit | Jedes Paket mit seiner neuesten Version, dem Aktivierungsstatus und der Reihenfolge |
| GET | `/:packId/history` | JWT | Settings.Edit | Jede gespeicherte Version eines Pakets |
| POST | `/validate` | JWT | Settings.Edit | Ein Manifest prüfen, ohne es zu speichern. Body: `{ manifest }` (ein Objekt) oder `{ manifestJson }` (eine Zeichenfolge), zusätzlich optional `packId`. Gibt `{ valid, errors, warnings, impact }` zurück, wobei `impact` zusammenfasst, was die Veröffentlichung gegenüber der neuesten Version des Pakets ändern würde |
| POST | `/publish` | JWT | Settings.Edit | Eine neue Version prüfen und speichern. Body wie bei `/validate`, zusätzlich optional `name` und `sort`. 400 mit den Fehlern, wenn das Manifest ungültig ist. Die Veröffentlichung legt Felder des Pakets an oder aktualisiert sie und archiviert Felder, die es nicht mehr deklariert (Werte bleiben erhalten). Gibt `{ customization, impact, warnings, fieldSync }` zurück |
| POST | `/reorder` | JWT | Settings.Edit | Die Reihenfolge der Pakete festlegen. Body: `{ packIds }`. Spätere Pakete gewinnen, wenn zwei Pakete dasselbe definieren |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Ein Paket aktivieren oder deaktivieren. Body: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Eine frühere Version als neueste Version des Pakets speichern |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Die Webhook-Aktion eines Pakets für einen Datensatz auslösen. Body: `{ webhookKey, entityType, entityId, packId? }`. Liefert ein Ereignis `customization.action` an den aktiven [Webhook](#webhooks) der Gemeinde mit diesem Schlüssel. 403, wenn kein aktiviertes Paket die Aktion auf den Bildschirmen dieses Objekts hat, 404, wenn kein passender Webhook eingerichtet ist |
| DELETE | `/:packId` | JWT | Settings.Edit | Ein Paket und seinen Verlauf löschen. Felder, die nur dieses Paket definiert hat, werden archiviert; ihre Werte bleiben erhalten |

## Benutzerdefinierte Felder {#custom-fields}

Basispfad: `/membership/customfields`

Definitionen benutzerdefinierter Felder für beliebige Objekttypen (`person`, `group`, `fund`, `donation`, `campaign` und die weiteren unter [Anpassungen](../../../b1-admin/settings/customizations.md#objects-and-native-fields) aufgeführten). Der Zugriff folgt den eigenen Ansichts- und Bearbeitungsberechtigungen des Objekts, und `config.permissions` eines Feldes kann ihn weiter einschränken.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Die Felder der Gemeinde, für einen Objekttyp oder für jeden Typ, den der Aufrufer sehen darf. Archivierte Felder werden ausgelassen, sofern nicht `includeArchived=true` gesetzt ist. 400 bei unbekanntem `entityType` |
| POST | `/` | JWT | Object edit | Ein Feld oder ein Array davon erstellen oder aktualisieren. Ein Element ohne `id` findet ein bestehendes Feld anhand von `entityType` und Schlüssel. Felder, die ein Paket besitzt, sowie `config.permissions` oder `config.memberApp` eines Feldes erfordern Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Ein Feld archivieren (Werte bleiben erhalten). `purge=true` (Settings.Edit) löscht das Feld und jeden Wert |

## Werte benutzerdefinierter Felder {#custom-field-values}

Basispfad: `/membership/customfieldvalues`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | Die eigenen Werte der angemeldeten Person für die mit `memberApp` markierten Personenfelder: `{ fields, values }`. Jedes Feld hat `key`, `label`, `type`, `mode` (`view` oder `edit`) und seine Eingabeeinstellungen; `values` ordnet einen Feldschlüssel dem gespeicherten Text zu. 401, wenn die Anmeldung keiner Person zugeordnet ist |
| POST | `/self` | JWT | People.EditSelf | Die eigenen Werte der angemeldeten Person setzen. Body: `[{ fieldKey, value }]`, nur für Felder mit `edit`. Jeder Eintrag wird geprüft, bevor etwas geschrieben wird (400 beim ersten Problem). 403, wenn die Gemeinde eine Verzeichnis-Genehmigungsgruppe hat; senden Sie stattdessen eine `directoryUpdate`-Aufgabe mit `custom.<key>`-Zeilen. Gibt dieselbe Form wie `GET /self` zurück |
| GET | `/:entityType/:entityId` | JWT | Object view | Jeden Wert, den der Aufrufer für einen Datensatz sehen darf |
| POST | `/query` | JWT | Object view | Werte für viele Datensätze auf einmal. Body: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Werte setzen oder löschen (ein Element oder ein Array). Jedes Element wird vor dem Schreiben gegen die Bearbeitungsberechtigung des Objekts und des Feldes geprüft |

## Rollen

Basispfad: `/membership/roles`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | Rolle anhand der ID abrufen |
| GET | `/church/:churchId` | JWT | Roles.View | Alle Rollen einer Gemeinde abrufen. Jede Rolle enthält `memberCount`, die Anzahl unterschiedlicher Benutzer in ihr |
| POST | `/` | JWT | Roles.Edit | Rollen erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Roles.Edit | Eine Rolle löschen (entfernt auch deren Berechtigungen und Mitglieder) |

## Rollenmitglieder

Basispfad: `/membership/rolemembers`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Mitglieder einer Rolle abrufen. Mit `?include=users` werden die Benutzerdetails mitgeliefert |
| POST | `/` | JWT | Roles.Edit | Mitglieder einer Rolle hinzufügen (legt einen Benutzer an, falls die E-Mail noch nicht existiert) |
| DELETE | `/:id` | JWT | Roles.View | Ein Rollenmitglied entfernen |
| DELETE | `/self/:churchId/:userId` | JWT | — | Sich selbst aus einer Gemeinde entfernen |

## Rollenberechtigungen

Basispfad: `/membership/rolepermissions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Berechtigungen einer Rolle abrufen (`null` als ID für die Rolle „Everyone“ verwenden) |
| POST | `/` | JWT | Roles.Edit | Rollenberechtigungen erstellen oder aktualisieren. `400` für eine `Lessons`-Berechtigung (Bearbeiten des Lessons.church-Katalogs), sofern der Aufrufer kein Server-Admin ist; die eigene Berechtigung `Schedules` einer Gemeinde ist erlaubt |
| DELETE | `/:id` | JWT | Roles.Edit | Eine Rollenberechtigung löschen |

## Berechtigungen

Basispfad: `/membership/permissions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Die vollständige Liste der verfügbaren Berechtigungen abrufen |

Jeder Eintrag enthält `apiName`, `section` (Inhaltstyp), `action` sowie die Bezeichnungen `displaySection` / `displayAction`, die der Rollen-Editor von B1Admin anzeigt. Neuere Ergänzungen sind `MembershipApi` / `People` / `View Names` (**View People Names Only**, unter Personen und Gruppen) und `GivingApi` / `Donations` / `Enter` (**Enter Donations**, unter Spenden; siehe [Spendenstapel](./giving.md#donation-batches)).

## Formulare

Basispfad: `/membership/forms`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Alle Formulare auflisten (Admins sehen alle; Bearbeiter sehen zugewiesene und Nicht-Mitgliederformulare) |
| GET | `/:id` | JWT | Form access | Ein Formular anhand der ID abrufen |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Archivierte Formulare auflisten |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Eigenständige Formulare, die mit der Gruppe verknüpft sind (`forms.groupId`), ohne archivierte, sortiert nach Name. Gibt `id`, `name`, `description` und `open` (innerhalb des Verfügbarkeitszeitraums) zurück. Mitglieder erhalten nur geöffnete Formulare; Leitungen und Formularadministratoren erhalten auch geschlossene. Versorgt die verknüpften Formulare auf der Gruppenseite |
| GET | `/standalone/:id?churchId=` | JWT | — | Ein eigenständiges Formular abrufen (eingeschränkte Formulare erfordern Anmeldung) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Formulare erstellen oder aktualisieren. Eigenständige Formulare akzeptieren ein optionales `photoUrl` (Kopfzeilenfoto über dem Formular) und `groupId` (verknüpfte Gruppe) |
| POST | `/duplicate/:id` | JWT | Form access | Ein Formular und seine Fragen kopieren und das neue Formular zurückgeben. Die Kopie erhält den Namen des Originals mit ` (Copy)` und ist nicht archiviert; die `showIf`-Bedingung jeder kopierten Frage verweist auf die kopierte Frage, von der sie abhängt |
| DELETE | `/:id` | JWT | Form access | Ein Formular löschen |

## Formularübermittlungen

Basispfad: `/membership/formsubmissions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Übermittlungen auflisten. Filtern mit `?personId=` oder `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Nur eigene Daten: bis zu 50 eigenständige Formularübermittlungen (keine Personenformulare), die das angemeldete Mitglied abgesendet hat oder die mit seiner Person verknüpft sind (`contentType` `person`, `contentId` = seine Personen-ID, etwa nach einer Änderung durch einen Admin), die neuesten zuerst, jeweils mit `form.name`. `include` hängt die Fragen jedes Formulars und die Antworten der Übermittlung an. Gibt `401` zurück, wenn der Benutzer keiner Person zugeordnet ist. Versorgt den Bereich **My Forms** der Seite B1 Me |
| GET | `/group/:groupId` | JWT | Leader of the group | Antworten für die Gruppenleitungen: ein Eintrag pro verknüpftem Formular und pro Gruppenereignis mit Anmeldeformular, jeweils mit `form`, `event` (`id`, `title`, `start`; nur bei Ereigniseinträgen), `questions` und `submissions` (mit `answers` und `personName`, `null` bei anonymen Übermittlungen) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Übermittlung anhand der ID abrufen. Mit `?include=form,questions,answers` werden Formular, Fragen und Antworten mitgeliefert. Leitungen der verknüpften Gruppe des Formulars sowie Leitungen der Gruppe, zu der eine Ereignisanmeldung gehört, können sie ebenfalls lesen |
| GET | `/formId/:formId` | JWT | Form access (view) | Alle Übermittlungen eines Formulars abrufen (mit Formular, Fragen, Antworten und `personName`: die Person, auf die sich die Übermittlung bezieht oder von der sie stammt, null wenn unbekannt). Leitungen der verknüpften Gruppe des Formulars haben Ansichtszugriff |
| POST | `/` | JWT | — | Formularantworten übermitteln (verarbeitet eingeschränkte und nicht eingeschränkte Formulare, versendet E-Mail-Benachrichtigungen). Wenn das Formular `autoCreatePerson` hat, wird anhand der E-Mail eine Gastperson gesucht oder angelegt und die Übermittlung verknüpft; wenn das Formular außerdem eine `groupId` hat, wird die Person der Gruppe hinzugefügt; sind `followUpSubject`/`followUpBody` gesetzt, wird dem Absender eine vorlagenbasierte Nachfass-E-Mail gesendet. Sofern der Aufrufer das Formular nicht verwalten kann, wird `submittedBy` immer auf die Person des angemeldeten Mitglieds gesetzt (bei anonymen Übermittlungen leer) |
| POST | `/:id/person` | JWT | Form access | Eine Übermittlung einer Person zuordnen oder die Zuordnung lösen. Body: `{ personId }`. Mit einer Personen-ID (400, wenn diese Person nicht zur Gemeinde gehört) wird der `contentType` der Übermittlung zu `person` und ihr `contentId` zur Personen-ID. Mit `null` wird die Übermittlung wieder `contentType` `form` mit der Formular-ID als `contentId`, und `submittedBy` wird geleert. In beiden Fällen wird der Aufrufer als `revisedBy` vermerkt. Gibt die aktualisierte Übermittlung zurück; 404, wenn sie nicht existiert |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Eine Übermittlung und ihre Antworten löschen |

## Fragen

Basispfad: `/membership/questions`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | Fragen eines Formulars auflisten. Erfordert `?formId=` |
| GET | `/:id` | JWT | Form access | Eine Frage anhand der ID abrufen |
| GET | `/unrestricted?formId=` | JWT | — | Fragen eines nicht eingeschränkten Formulars abrufen |
| GET | `/sort/:id/up` | JWT | — | Eine Frage in der Sortierreihenfolge nach oben verschieben |
| GET | `/sort/:id/down` | JWT | — | Eine Frage in der Sortierreihenfolge nach unten verschieben |
| POST | `/` | JWT | Form access | Fragen erstellen oder aktualisieren (vergibt die Sortierreihenfolge automatisch) |
| DELETE | `/:id?formId=` | JWT | Form access | Eine Frage löschen |

Die optionale Eigenschaft `showIf` einer Frage (`{ questionId, value }` oder `null`) macht sie bedingt: Das Formular zeigt sie nur, wenn die Frage `questionId` beantwortet ist oder, wenn `value` gesetzt ist, mit diesem Wert beantwortet ist (bei einem Auslöser vom Typ Kontrollkästchen, wenn `value` unter den angekreuzten Auswahlmöglichkeiten ist). Der Formular-Renderer in `@churchapps/apphelper` (`QuestionVisibility`) blendet nicht erfüllte Fragen aus, überspringt sie bei den Prüfungen auf Pflichtantworten und Zahlungen und verwirft ihre Antworten aus der Einsendung. Eine Bedingung, die auf eine gelöschte Frage verweist, wird ignoriert.

## Antworten

Basispfad: `/membership/answers`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Antworten auflisten. Filtern mit `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Antworten erstellen oder aktualisieren |

## Mitgliederberechtigungen

Basispfad: `/membership/memberpermissions`

Steuert den Zugriff einzelner Mitglieder auf bestimmte Formulare.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | Eine Mitgliederberechtigung anhand der ID abrufen |
| GET | `/member/:id` | JWT | Form access | Alle Formularberechtigungen eines Mitglieds abrufen |
| GET | `/form/:id` | JWT | Form access | Alle Mitgliederberechtigungen eines Formulars abrufen |
| GET | `/form/:id/my` | JWT | Form access | Berechtigung des aktuellen Benutzers für ein Formular abrufen |
| POST | `/` | JWT | Form access | Mitgliederberechtigungen erstellen oder aktualisieren |
| DELETE | `/:id?formId=` | JWT | Form access | Eine Mitgliederberechtigung löschen |
| DELETE | `/member/:id?formId=` | JWT | Form access | Alle Berechtigungen eines Mitglieds für ein Formular löschen |

## Einstellungen

Basispfad: `/membership/settings`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Alle Einstellungen der Gemeinde abrufen |
| GET | `/public/:churchId` | Public | — | Öffentliche Einstellungen einer Gemeinde abrufen |
| GET | `/public/:churchId/app-theme` | Public | — | Das App-Design der Gemeinde: der Wert ihrer öffentlichen Einstellung `appTheme`, als JSON geparst. Gibt `{}` zurück, wenn die Einstellung fehlt, nicht öffentlich oder kein gültiges JSON ist |
| GET | `/public/:churchId/checkin-theme` | Public | — | Das Check-in-Design der Gemeinde: der Wert ihrer öffentlichen Einstellung `checkinTheme`, als JSON geparst. Gibt `{}` zurück, wenn die Einstellung fehlt, nicht öffentlich oder kein gültiges JSON ist |
| POST | `/` | JWT | Settings.Edit | Einstellungen speichern (unterstützt den Upload von Bildern als Base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Eine Einstellung anhand der ID löschen |

## Domains

Basispfad: `/membership/domains`

Die Routen `authorize`, `hostmap`, `caddy` und `caddy/init` dienen dem Proxy für benutzerdefinierte Domains und den Personen, die ihn betreiben, nicht den Client-Apps. Wie der Proxy sie verwendet, finden Sie unter [Caddy-Proxy für benutzerdefinierte Domains](../../deployment/caddy-proxy.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Domains auflisten |
| GET | `/:id` | JWT | — | Domain anhand der ID abrufen |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Eine Domain anhand des Namens suchen. Gibt `{}` zurück, wenn die Domain nicht registriert ist, und ebenso, wenn sie einer anderen Gemeinde gehört, sofern der Aufrufer nicht Server.Admin hat |
| GET | `/public/lookup/:domainName` | Public | — | Öffentliche Suche einer Domain anhand des Namens |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Ja/Nein-Prüfung, ob eine Domain zu einer Gemeinde gehört: `{ owned: true }`, wenn die Domain bei `churchId` registriert ist, sonst `{ owned: false }`. Die besitzende Gemeinde wird nie zurückgegeben |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Zustandsprüfung für nicht geprüfte Domains ausführen. Benötigt einen Header `x-internal-key`, der dem internen API-Schlüssel des Servers entspricht, oder ein JWT mit Server.Admin (sonst 401) |
| GET | `/authorize?domain=` | Public | — | Wird vom Caddy-Proxy aufgerufen, um zu prüfen, ob ein Hostname eine registrierte benutzerdefinierte Domain ist. Gibt 200 `{ authorized: true }` zurück, wenn der Host (oder bei einem Host mit `www.` seine nackte Domain) in der Domain-Tabelle steht, und sonst 404. Caddy wertet nur den Statuscode aus |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Wird von der Synchronisationsaufgabe des Proxys aufgerufen, die kein JWT hat. Gibt `text/plain` zurück: eine sortierte, doppelte Einträge entfernte Zeile pro registrierter Domain mit der Domain und dem Host, unter dem sie ausgeliefert wird. Benötigt einen Header `x-internal-key`, der dem internen API-Schlüssel des Servers entspricht, oder ein JWT mit Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Für Betreiber. Baut die Routenliste des Proxys aus den registrierten Domains neu auf, übermittelt sie an die Caddy-Admin-API, sofern der Server eine konfiguriert hat, und gibt die erzeugte Konfiguration als JSON zurück. Benötigt einen passenden Header `x-internal-key` oder ein JWT mit Server.Admin (sonst 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Für Betreiber. Schreibt die Grundkonfiguration von Caddy (Zertifikatspeicher, TLS-Richtlinie, der HTTPS-Proxy-Server und der HTTP-Weiterleitungsserver) über dessen Admin-API und gibt `{ success, results }` zurück, bei Fehlern ergänzt um `error` und `step`. Tut nichts, wenn der Server keine Caddy-Admin-API konfiguriert hat. Gleiche Schutzregel wie bei `/caddy` |
| POST | `/` | JWT | Settings.Edit | Domains erstellen oder aktualisieren (löst eine Aktualisierung von Caddy aus) |
| DELETE | `/:id` | JWT | Settings.Edit | Eine Domain löschen |

## Websites {#sites}

Basispfad: `/membership/sites`

Zusätzliche Websites einer Gemeinde, jeweils mit eigener Subdomain. Eine Domain verweist über ihre `siteId` auf eine Website.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Die Websites der Gemeinde auflisten, sortiert nach Name |
| POST | `/` | JWT | Settings.Edit | Websites erstellen oder aktualisieren (als Stapel). Jedes Element braucht einen `name` und eine `subDomain` aus nur Kleinbuchstaben und Ziffern (sie wird zuerst in Kleinbuchstaben umgewandelt und getrimmt). Gemeinde- und Website-Subdomains teilen sich einen Namensraum, daher wird eine Subdomain abgelehnt, die bereits von einer Gemeinde oder einer anderen Website verwendet wird. Schlägt ein Element fehl, wird nichts gespeichert, und die Antwort ist 400 mit einem Array `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Eine Website zusammen mit den zu ihr gehörenden Website-Inhalten löschen (Seiten, Blöcke, Links und globale Stile) und die `siteId` der Domains löschen, die auf sie zeigten |

## Benutzer-Gemeinde-Zuordnung

Basispfad: `/membership/userchurch`

Verwaltet die Zuordnung zwischen Benutzern und Gemeinden.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | Benutzer-Gemeinde-Datensatz anhand der Benutzer-ID abrufen |
| GET | `/personid/:personId` | JWT | — | E-Mail des mit einer Person verknüpften Benutzers abrufen |
| GET | `/logins` | JWT | People.View | Jede Anmeldung, die einer Person in der Gemeinde zugeordnet ist, das älteste Konto zuerst: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Alle Gemeinden eines Benutzers laden |
| POST | `/` | JWT | — | Eine Benutzer-Gemeinde-Zuordnung erstellen |
| PATCH | `/:userId` | JWT | — | Zeitpunkt des letzten Zugriffs aktualisieren und den Zugriff protokollieren |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Einen Benutzer-Gemeinde-Datensatz löschen |

## Sichtbarkeitseinstellungen

Basispfad: `/membership/visibilityPreferences`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Sichtbarkeitseinstellungen des aktuellen Benutzers abrufen |
| POST | `/` | JWT | — | Sichtbarkeitseinstellungen speichern (Sichtbarkeit von Adresse, Telefon und E-Mail) |

## Abfrage

Basispfad: `/membership/query`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | Mitgliedersuche in natürlicher Sprache mit KI. Body: `{ text, subDomain, siteUrl }` |

## Palette

Basispfad: `/membership/palette`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Der Suchindex hinter der Befehlspalette von B1Admin: `{ items }`, wobei jedes Element `{ n, a, t, u }` ist (Name, optionale Aliase, Typ und Zielpfad). `t` ist `do` (eine Aktion), `jump` (eine Seite), `person`, `group`, `plan` oder `fund`. Enthalten ist nur, was der Aufrufer öffnen kann: Personen benötigen People.View, Pläne Plans.Edit oder die Mitgliedschaft in einer Dienstgruppe, Fonds Donations.ViewSummary; Aktions- und Seiteneinträge folgen den übrigen Berechtigungen des Aufrufers. Gruppen sind immer enthalten |

## Client-Fehler

Basispfad: `/membership/clientErrors`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | Einen clientseitigen Fehler protokollieren |

## Webhooks {#webhooks}

Basispfad: `/membership/webhooks`

Verwaltet die ausgehenden Webhook-Abonnements einer Gemeinde und zeigt ihre Zustellungen an. Den Ereigniskatalog, das Nachrichtenformat, die Signaturen, die Connector-Typen und die Wiederholungsregeln finden Sie unter [Webhooks](../webhooks.md).

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Die Webhooks der Gemeinde auflisten, neueste zuerst. Das Signatur-`secret` wird weggelassen |
| GET | `/events` | JWT | Settings.Edit | Die gültigen Ereignisnamen als `{ groups, all }`: `groups` ordnet jeder Entität ihre Ereignisse zu und `all` ist die flache Liste |
| GET | `/:id` | JWT | Settings.Edit | Einen Webhook ohne sein `secret` abrufen. 404, wenn nicht gefunden |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Die 50 neuesten Zustellungen des Webhooks, neueste zuerst |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Eine Zustellung mit dem gesendeten Inhalt und der empfangenen Antwort. 404, wenn nicht gefunden |
| POST | `/` | JWT | Settings.Edit | Einen Webhook erstellen (ohne `id`) oder aktualisieren (mit `id`). Der Body ist ein einzelnes Objekt, kein Array: `{ name, url, events, active, connectorType, connectorConfig }`. `events` braucht mindestens einen gültigen Ereignisnamen, und `url` muss eine öffentliche `https`-Adresse sein (sonst 400). `connectorType` ist `standard` (Standard), `slack`, `discord` oder `mailchimp`. Das Signatur-`secret` steht nur bei der Erstellung in der Antwort, und nicht bei einem `mailchimp`-Webhook. 404, wenn ein nicht vorhandener Webhook aktualisiert werden soll |
| POST | `/:id/test` | JWT | Settings.Edit | Jetzt ein Beispielereignis senden und die Zustellung mit ihrem `responseStatus` und `responseBody` zurückgeben. Body: `{ event }` (optional; ist es keines der Ereignisse des Webhooks, wird das erste abonnierte Ereignis verwendet). Bei einem `mailchimp`-Webhook werden stattdessen die gespeicherten Zugangsdaten geprüft. 404, wenn nicht gefunden |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Das Signatur-Secret ersetzen und `{ id, secret }` zurückgeben. Dies ist das einzige Mal, dass der neue Wert zurückgegeben wird. 404, wenn nicht gefunden |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Eine neue Zustellung mit demselben Ereignis und Inhalt wie eine frühere einreihen und sie zurückgeben. 404, wenn nicht gefunden |
| DELETE | `/:id` | JWT | Settings.Edit | Einen Webhook löschen |

## Audit-Logs

Basispfad: `/membership/auditlogs`

Das Audit-Log erfasst, wer was geändert hat. Jeder Eintrag enthält `userId`, `category`, `action`, `entityType`, `entityId`, `details` (ein JSON-String), `ipAddress`, `module`, `batchId` und `created`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Das Audit-Log der Gemeinde durchsuchen, neueste zuerst. Jeder Filter ist optional. Gibt `{ logs, count, limit, offset }` zurück, wobei `count` die Gesamtzahl der passenden Einträge ist. `limit` ist standardmäßig 100 und auf 1.000 begrenzt |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Einträge zu einer ID, neueste zuerst: diejenigen, deren `entityType` `person` und deren `entityId` die ID ist, sowie diejenigen, deren `userId` die ID ist. `limit` ist standardmäßig 100 und auf 1.000 begrenzt |

## Stapel {#batches}

Basispfad: `/membership/batches`

Ein Stapel fasst eine Reihe von Änderungen zusammen, damit sie gemeinsam geprüft und rückgängig gemacht werden können. Öffnen Sie einen Stapel mit `POST /`, senden Sie seine ID in einem Header `X-Batch-Id` bei jedem Speichern oder Löschen und schließen Sie ihn dann ab. Solange der Header vorhanden ist, erfasst die API ein Vorher- und Nachher-Abbild jedes Datensatzes, den die Anfrage berührt. Nur Routen, die rückgängig gemacht werden können, akzeptieren den Header (andere antworten mit 400 `Route is not batch-capable`), und ein Stapel, der unbekannt, geschlossen oder aus einer anderen Gemeinde ist, liefert 403. Die Massenrouten für Personen und Gruppenmitglieder öffnen und schließen ihren eigenen Stapel und geben dessen `batchId` zurück.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Die Stapel der Gemeinde auflisten, neueste zuerst (bis zu 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: der Stapel und die darunter erfassten Audit-Log-Einträge, älteste zuerst. 404, wenn nicht gefunden |
| POST | `/` | JWT | — | Einen Stapel öffnen, der dem Aufrufer gehört. Body: `{ label, source }` (beides optional). Gibt den Stapel mit seiner `id` und dem `status` `open` zurück |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Einen offenen Stapel schließen und speichern, wie viele Einträge er erfasst hat. 400, wenn der Stapel nicht offen ist, 404, wenn nicht gefunden |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Einen abgeschlossenen Stapel rückgängig machen. Jeder Datensatz wird in seinen Zustand vor dem Stapel zurückversetzt, und ein Datensatz, der seither erneut geändert wurde, wird übersprungen. Gibt `{ restored, skippedConflicts, failed, status }` zurück, wobei `status` `undone` oder `partial` ist. 400, wenn der Stapel nicht abgeschlossen ist oder vor mehr als 30 Tagen angelegt wurde, 404, wenn nicht gefunden |

## DSGVO

Basispfad: `/membership/gdpr`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Alles, was über eine Person in allen Modulen gespeichert ist, als ein einziges JSON-Objekt: die Person und der Haushalt, Gruppen und Beitrittsanfragen, Sichtbarkeitseinstellungen, Werte benutzerdefinierter Felder, Formularberechtigungen und -übermittlungen (mit Antworten), Spenden und Zahlungsbelege, Besuche, Geräte, Benachrichtigungen, Notizen, Dienstzuweisungen, Sperrtermine und Aufgaben, Anmeldungen, Veranstaltungs-Zusagen und Buchungen sowie Dokumente. Private Nachrichten sind nicht enthalten. Vertrauliche Notizen sind nur enthalten, wenn der Aufrufer außerdem People.ViewConfidentialNotes hat; `confidentialNotesIncluded` gibt an, ob sie enthalten sind |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Die personenbezogenen Daten einer Person löschen. Der Personendatensatz bleibt bestehen, wird aber umbenannt (Vorname `Anonymized`, Nachname `User`), verliert seine Kontakt- und persönlichen Felder und wird als entfernt markiert und abgemeldet. Gruppenmitgliedschaften, Zahlungsmethoden und Abonnements, Geräte, Benachrichtigungen, private Nachrichten, Dienstzuweisungen, Sperrtermine, Anmeldungen, Dokumente und das Foto werden gelöscht. Spenden und Besuche bleiben ohne die Person erhalten, und der Text von Nachrichten, die die Person verfasst hat, wird gelöscht. Die Anmeldung der Person wird aus dieser Gemeinde entfernt und gelöscht, wenn keine andere Gemeinde sie verwendet. Gibt 400 zurück, wenn die Person der einzige Domain-Admin der Gemeinde ist. Sendet `person.destroyed`. Dies kann nicht rückgängig gemacht werden |

## Serverzustand {#server-health}

Basispfad: `/membership/serverHealth`

Diagnosen für alle, die den Server betreiben; sie werden von der Serveradministrationsseite verwendet. Jede Route benötigt die Berechtigung Server.Admin, die keine Gemeinderolle und kein API-Schlüssel-Bereich gewährt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | Konfigurationsliste: `{ environment, groups }`, wobei jede Gruppe Einträge als `{ key, label, configured, detail }` auflistet. Angegeben wird, ob jede Einstellung vorhanden ist (Geheimnisse, E-Mail, Speicher, Schlüssel von Drittanbietern, Modul-URLs, Datenbankverbindungen), und niemals der Wert eines Geheimnisses. `detail` enthält nur nicht geheime Namen wie die Umgebung, das E-Mail-System und den Dateispeicher |
| GET | `/jobs` | JWT | Server.Admin | Status der geplanten Aufgaben: `{ latest, recentFailures }`, der letzte Lauf jeder Aufgabe und die 25 letzten fehlgeschlagenen Läufe |
| GET | `/today` | JWT | Server.Admin | Probleme, die jetzt eine Person betreffen: `{ jobs: { problems, recorded, githubUnknown } }`. `problems` listet geplante Aufgaben, die angehalten wurden oder wiederholt fehlschlagen, als `{ job, runsOn, lastSuccess? }` (`runsOn` ist `AWS` oder `GitHub`), `recorded` ist `false`, solange noch keine Aufgabe gelaufen ist, und `githubUnknown` ist `true`, wenn GitHub nicht abgefragt werden konnte |
| GET | `/migrations` | JWT | Server.Admin | Aus Gründen der Kompatibilität für bestehende Clients beibehalten. Liefert `{ environment, storage: "sqlite", modules: [] }`. Die API aktualisiert ihre eigenen Datenbankdateien, daher gibt es nichts aufzulisten oder auszuführen |

## Verwandte Seiten

- [Authentifizierung und Berechtigungen](./authentication.md) — Anmeldeablauf, JWT, OAuth, Berechtigungsmodell
- [Attendance-Endpunkte](./attendance.md) — Erfassung von Gottesdiensten und Besuchen
- [Modulstruktur](../module-structure.md) — Muster der Code-Organisation
