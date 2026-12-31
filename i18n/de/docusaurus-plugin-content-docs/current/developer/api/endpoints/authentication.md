---
title: "Authentifizierung und Berechtigungen"
description: "Referenz zur JWT-Anmeldung, zu Anmeldecodes per E-Mail, SSO, Zwei-Faktor-Anmeldung, OAuth-2.0-Abläufen, API-Schlüsseln und zum Berechtigungsmodell der ChurchApps-API für Entwickler."
---

# Authentifizierung und Berechtigungen

<div class="article-intro">

Die ChurchApps-API verwendet JWT-basierte Authentifizierung. Benutzer melden sich an und erhalten ein Token, das ihre Identität, Gemeindezugehörigkeit und Berechtigungen kodiert. Diese Seite behandelt die Anmeldeabläufe (Passwort, per E-Mail gesendeter Code, Single Sign-On, Zwei-Faktor), das Berechtigungsmodell, OAuth, den Provider-Relay für TV-Apps und die Verwaltung von API-Schlüsseln.

</div>

## Anmeldeablauf

### Standardanmeldung

```
POST /membership/users/login
```

**Auth:** Öffentlich

Akzeptiert einen von drei Anmeldedatentypen:

| Feld | Beschreibung |
|-------|-------------|
| `email` + `password` | Standardanmeldung mit E-Mail und Passwort |
| `jwt` | Erneute Authentifizierung mit einem vorhandenen JWT |
| `authGuid` | Einmalige Auth-GUID, aus `verifyCode`, einem Link in einer Einladungs-E-Mail oder aus `register`, wenn auf dem Server kein E-Mail-Versand konfiguriert ist |

**Antwort:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

Es gibt kein Token auf oberster Ebene. Jeder Eintrag in `userChurches` enthält ein `jwt`, das auf diese Gemeinde beschränkt ist; senden Sie es bei nachfolgenden Anfragen als `Authorization: Bearer <jwt>`. `user.jwt` identifiziert nur den Benutzer (keine Gemeinde, keine Berechtigungen), und jeder Eintrag in `apis` hat ein eigenes `jwt` mit denselben Angaben wie das Gemeinde-Token sowie `apiName`. Alle laufen nach 2 Tagen ab; `user.jwt` kann danach noch 30 Tage lang als `jwt` an diesen Endpunkt zurückgesendet werden, um eine neue Antwort zu erhalten.

Ein Eintrag kann außerdem `actFor` enthalten, die Kinder, für die die Person handeln darf, als `[{ id, name }]`. Verwenden Sie es nur, um zu entscheiden, was angezeigt wird: Die API prüft jede Anfrage selbst (siehe [Für ein Kind handeln](./doing.md#acting-for-a-child)).

Kann ein Datenbestand einer Gemeinde beim Anmelden nicht gelesen werden, wird diese Gemeinde aus `userChurches` ausgelassen und ihre ID in `unavailableChurchIds` aufgeführt. Dieses Feld und `incompleteChurchRoleLookup` (`true`, wenn einige Rollenabfragen fehlschlugen) erscheinen nur, wenn ein Problem vorliegt.

Das Beispiel ist gekürzt. Jede `church` enthält außerdem `archivedDate`, ihre Adressfelder und ein Array `settings` mit ihren Logo-Einstellungen; jede Gruppe hat außerdem `tags`; jede Berechtigung hat außerdem `contentId`; und `apis` kann einen Eintrag `ReportingApi` mit einer leeren Liste `permissions` enthalten. Eine fehlgeschlagene Anmeldung antwortet mit `401` und `{ "errors": ["Login failed"] }`, und zu viele Fehlversuche antworten mit `429`.

### Zwei-Faktor-Anmeldung {#two-factor-sign-in}

Benutzer können die Zwei-Faktor-Anmeldung per Authenticator-App (TOTP) aktivieren. Für diese Benutzer liefert eine Anmeldung mit `email` + `password`, `authGuid` oder SSO kein Token zurück. Stattdessen antwortet der Server mit einer Challenge:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

Das Challenge-Token ist 5 Minuten gültig. Senden Sie es zusammen mit dem Code erneut an denselben Endpunkt:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` kann der aktuelle 6-stellige Code der Authenticator-App oder einer der zehn einmal verwendbaren Backup-Codes des Benutzers sein. Ein falscher Code liefert `Invalid code`, und wiederholte Fehlversuche werden pro Konto ratenbegrenzt. Eine erneute Anmeldung per `jwt` wird nie zusätzlich abgefragt, sodass bestehende Sitzungen weiterhin erneuert werden. Die Anmeldeantwort gibt nicht an, ob die Zwei-Faktor-Anmeldung aktiv ist; ein angemeldeter Benutzer liest das über `GET /status` weiter unten.

Die folgenden Endpunkte verwalten die Zwei-Faktor-Anmeldung. Die ersten vier betreffen das eigene Konto des angemeldeten Benutzers; das Zurücksetzen ist für Server-Admins gedacht.

Basispfad: `/membership/users/mfa`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | Der eigene Status des Aufrufers: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Startet die Einrichtung (oder startet sie neu); gibt `{ secret, otpauthUrl }` für den QR-Code zurück. Nichts wird erzwungen, bevor `/enable` erfolgreich ist. 400, wenn die Zwei-Faktor-Anmeldung bereits aktiv ist |
| POST | `/enable` | JWT | — | Body: `{ code }`, der aktuelle Authenticator-Code für das Geheimnis aus `/setup`. Schaltet sie ein und gibt `{ backupCodes }` genau einmal zurück. 400 bei einem falschen Code (`Invalid code`) oder wenn keine Einrichtung ansteht (`Start setup again`); 429 nach 10 falschen Codes in 15 Minuten |
| POST | `/disable` | JWT | — | Body: `{ code }` (Authenticator- oder Backup-Code). Schaltet sie aus und gibt `{ enabled: false }` zurück. 400 `Invalid code`; 429 nach 10 falschen Codes in 15 Minuten, ein Kontingent, das sich mit der Anmelde-Challenge teilt |
| POST | `/reset/:userId` | JWT | Server.Admin | Schaltet sie für einen anderen Benutzer aus, indem dessen Datensatz zur Zwei-Faktor-Anmeldung gelöscht wird. Es wird kein Code dieses Benutzers benötigt. Gibt `{ enabled: false }` zurück |

Geheimnisse werden verschlüsselt gespeichert, Backup-Codes als Hashes. Aktivierung, Deaktivierung und Zurücksetzung werden im Audit-Log protokolliert.

### E-Mail-Anmeldecodes

Ein Benutzer kann sich auch mit einem 6-stelligen Code anmelden, der an seine E-Mail-Adresse gesendet wird, statt mit einem Passwort. Ein Code ist 10 Minuten gültig und funktioniert nur einmal. Auf dem Server muss ausgehender E-Mail-Versand konfiguriert sein.

Basispfad: `/membership/users`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | Einen Anmeldecode per E-Mail senden. Body: `{ email }`. Antwortet immer mit `{ emailed: true }`, sodass die Antwort nicht verrät, ob die Adresse ein Konto hat. Ein neuer Code ersetzt jeden früher ausgestellten Anmelde- oder Passwort-Zurücksetzungscode. 400 bei einer ungültigen Adresse oder wenn auf dem Server kein E-Mail-Versand konfiguriert ist; 429 nach 10 Anfragen für eine Adresse in 15 Minuten (ein Kontingent, das sich mit `/forgot` teilt) |
| POST | `/loginWithCode` | Public | — | Mit dem Code anmelden. Body: `{ email, code, appName? }`. Gibt dieselbe Antwort wie `POST /login` zurück oder die Challenge `{ mfaRequired, mfaToken }`, wenn der Benutzer die Zwei-Faktor-Anmeldung aktiv hat. Ein falscher, abgelaufener oder bereits verwendeter Code liefert 400 `Invalid or expired code`. Jeder Code erlaubt 5 Versuche und wird danach verworfen; 429 nach 10 Fehlversuchen für eine Adresse in 15 Minuten (ein Kontingent, das sich mit `/verifyCode` teilt) |

Außerdem gilt eine Obergrenze von 50 gezählten Versuchen pro IP-Adresse in 15 Minuten, die sich mit den übrigen Anmeldeendpunkten teilt.

### Single Sign-On

Die Anmeldung mit Google und Microsoft läuft als Weiterleitungsablauf im Browser. Ein Anbieter wird nur angeboten, wenn auf dem Server eine Client-ID und ein Geheimnis dafür konfiguriert sind.

Basispfad: `/membership/users/sso`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | Die konfigurierten Anbieter auflisten, zum Beispiel `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Anmeldung starten: setzt ein 10 Minuten gültiges Cookie `sso_state` und leitet (302) zur Kontoauswahl des Anbieters weiter. `returnUrl` ist die Stelle, an der der Browser danach landet. Es muss eine `https`-URL unter `b1.church` oder einer ihrer Subdomains sein, eine URL genau unter `https://admin.freeplay.church` oder `https://lessons.church` (FreePlay Admin und Lessons.church; Subdomains davon werden nicht akzeptiert), oder ein Ursprung bzw. Host, den der Server in `SSO_ALLOWED_ORIGINS` aufführt; `localhost` wird nur auf Entwicklungsservern akzeptiert. 400 bei einem unbekannten oder nicht konfigurierten Anbieter oder einer nicht erlaubten `returnUrl` |
| GET | `/callback/:provider?code=&state=` | Public | — | Hierhin sendet der Anbieter den Browser zurück; Clients rufen ihn nicht direkt auf. Prüft das signierte `state` (10 Minuten gültig) gegen das Cookie, verifiziert das ID-Token des Anbieters und verlangt eine E-Mail-Adresse, die der Anbieter bestätigt hat. Dann wird der Benutzer mit dieser E-Mail gesucht oder angelegt. Leitet (302) zu `returnUrl` weiter, mit dem Ergebnis im URL-Fragment: `#jwt=` (ein Benutzer-Token, 10 Minuten gültig; an `/membership/users/login` als `jwt` senden), `#mfaToken=` (die Zwei-Faktor-Challenge, wenn der Benutzer sie aktiv hat) oder `#loginError=` (eine Meldung). 400, wenn `state` ungültig oder abgelaufen ist |

### Inhalt des Tokens

Ein Gemeinde-`jwt` kodiert:
- `id` — Benutzer-ID (mit `email`, `firstName` und `lastName`)
- `churchId` — Die Gemeinde, auf die das Token beschränkt ist
- `personId` — Personendatensatz für diese Gemeinde
- `permissions` — Die Berechtigungen des Benutzers in dieser Gemeinde als eine flache Liste
- `groupIds`, `leaderGroupIds` und `membershipStatus` — Die Gruppen der Person, die Gruppen, die sie leitet, und ihr Mitgliedsstatus

### Gemeindeauswahl

Benutzer können mehreren Gemeinden angehören. Die Anmeldeantwort enthält pro Gemeinde einen Eintrag in `userChurches` mit ihren Berechtigungen und einem eigenen `jwt`. Um die Gemeinde zu wechseln, sendet der Client das `jwt` aus dem Eintrag dieser Gemeinde; er erzeugt keine Token selbst.

Ein Benutzer mit vielen Gemeinden meldet sich schneller an, wenn der Client jeweils nur eine Gemeinde anfordert. Fügen Sie dem Body von `POST /membership/users/login` oder `POST /membership/users/loginWithCode` diese optionalen Felder hinzu:

| Feld | Beschreibung |
|-------|-------------|
| `churchMode` | `"selected"` lädt Berechtigungen und Token nur für `churchId` |
| `churchId` | Die Gemeinde, bei der angemeldet werden soll. Lassen Sie es weg, um nur die Liste zu erhalten, etwa für eine Gemeindeauswahl |

Die übrigen Gemeinden des Benutzers kommen mit `deferred: true` zurück, nur mit `id`, `name` und `subDomain` der Gemeinde, einer leeren Liste `apis` und ohne `jwt`. Prüfen Sie immer `deferred`, bevor Sie einen Eintrag verwenden. Wählt der Benutzer eine dieser Gemeinden, senden Sie `user.jwt` als `jwt` mit `churchMode: "selected"` und der `churchId` dieser Gemeinde zurück. Das Anfordern einer Gemeinde, der der Benutzer nicht angehört, fügt ihn niemals dieser Gemeinde hinzu.

Ohne `churchMode` wird jede Gemeinde wie bisher geladen.

## Benutzerregistrierung

### Neuen Benutzer registrieren

```
POST /membership/users/register
```

**Auth:** Öffentlich

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Legt einen Benutzer mit einem zufälligen temporären Passwort an und sendet einen 6-stelligen Bestätigungscode, der 15 Minuten gültig ist. Der Client übergibt diesen Code an `POST /membership/users/verifyCode`, um eine `authGuid` zu erhalten, und setzt dann mit `setPasswordGuid` ein Passwort (siehe [Passwortverwaltung](#password-management)). Die Antwort enthält den neuen Benutzer und `mailConfigured`. Ist auf dem Server kein E-Mail-Versand konfiguriert, wird kein Code gesendet: Die Antwort hat `mailConfigured: false` und enthält eine `authGuid`, die 15 Minuten gültig ist und direkt verwendet werden kann. Eine Adresse, die bereits ein Konto hat, liefert 400 `user already exists`. Die Registrierung gewährt nie Server-Admin-Zugriff; auf einem selbst gehosteten Server erteilt ihn der Eigentümer [vom Host aus](../../deployment/docker.md#grant-server-admin-access).

Ein optionales Bot-Fallen-Feld wird akzeptiert: `fillMs`, wie lange das Formular geöffnet war, in Millisekunden. Ist `fillMs` eine Zahl unter 2000, wird kein Konto angelegt, der Endpunkt gibt aber trotzdem eine normal aussehende `200` zurück, damit Bots nicht erkennen können, dass sie abgelehnt wurden. Clients, die es weglassen, registrieren sich wie gewohnt. Es gibt kein Honeypot-Feld; ein Wert für `website` wird ignoriert.

Die Registrierung ist auf 20 Anfragen pro IP-Adresse und Stunde begrenzt. Weitere Anfragen antworten mit `429`.

### Neue Gemeinde registrieren

```
POST /membership/churches/add
```

**Auth:** JWT

Rufen Sie diesen Endpunkt nach der Registrierung eines Benutzers auf, um eine Gemeinde anzulegen und den Benutzer ihr zuzuordnen.

### Prüfen, ob eine E-Mail ein Konto hat

Anmelde- und Registrierungsformulare können fragen, ob eine Adresse bereits einem Benutzer gehört, bevor sie den nächsten Schritt anzeigen.

Basispfad: `/membership/users`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | Body: `{ email }`. Gibt `{ exists, peopleMatches }` zurück: `exists` gibt an, ob ein Benutzerkonto diese Adresse hat, und `peopleMatches` ist immer ein leeres Array. 400 bei einer ungültigen Adresse; 429 nach 60 Aufrufen von einer IP-Adresse in 10 Minuten |

## Passwortverwaltung {#password-management}

| Methode | Pfad | Auth | Beschreibung |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | Sendet eine E-Mail zum Zurücksetzen des Passworts. Body: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Prüft den 6-stelligen Code aus einer E-Mail zum Zurücksetzen des Passworts oder zur Registrierung (15 Minuten gültig). Body: `{ "email": "...", "code": "..." }`. Gibt `{ "authGuid": "..." }` zurück, 15 Minuten gültig, das an `setPasswordGuid` übergeben wird. Anmeldecodes werden hier nicht akzeptiert. 400 `invalid code` oder `code expired`; 429 `too many attempts` beim sechsten Versuch mit einem Code, der daraufhin verworfen wird; 429 nach 10 falschen Codes für eine Adresse in 15 Minuten (ein Kontingent, das sich mit `loginWithCode` teilt) |
| POST | `/membership/users/setPasswordGuid` | Public | Setzt ein neues Passwort mit einer Auth-GUID. Die GUID stammt aus `verifyCode` (nach einem Code zum Zurücksetzen oder zur Registrierung), aus der Antwort auf `register`, wenn auf dem Server kein E-Mail-Versand konfiguriert ist, oder aus dem Link in einer Einladungs-E-Mail. Body: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` muss mindestens 6 Zeichen haben (sonst 400). Gibt `{ "success": true, "email": "..." }` zurück und löscht die GUID, oder `{ "success": false }` (weiterhin 200), wenn die GUID unbekannt oder abgelaufen ist |
| POST | `/membership/users/updatePassword` | JWT | Ändert das Passwort des aktuellen Benutzers. Body: `{ "currentPassword": "...", "newPassword": "..." }`. Beide sind erforderlich, und `newPassword` muss mindestens 6 Zeichen haben (sonst 400). Ein falsches `currentPassword` liefert 401 `Incorrect password` |

## Berechtigungsmodell

Berechtigungen sind nach Modul gegliedert und werden Benutzern über Rollen zugewiesen. Jede Berechtigung hat einen **Inhaltstyp** und eine **Aktion**.

### Berechtigungsreferenz

| Anzeigebereich | Inhaltstyp | Aktion | Beschreibung |
|----------------|--------------|--------|-------------|
| **Anwesenheit** | Attendance | Checkin | Mitglieder bei Gottesdiensten einchecken |
| | Attendance | Edit | Anwesenheitsdatensätze bearbeiten |
| | Services | Edit | Gottesdienste und Gottesdienstzeiten verwalten |
| | Attendance | View | Anwesenheitsdatensätze anzeigen |
| | Attendance | View Summary | Anwesenheitszusammenfassungen und Berichte anzeigen |
| **Spenden** | Donations | Edit | Spendendatensätze erstellen und bearbeiten |
| | Donations | Enter | Spenden in offenen Stapeln hinzufügen oder ändern; Zahlungen über das Gateway bleiben nur Edit vorbehalten |
| | Settings | Edit | Einstellungen für Spenden und Zahlungen bearbeiten |
| | Donations | View Summary | Spendenzusammenfassungen als Berichte anzeigen |
| | Donations | View | Einzelne Spendendatensätze anzeigen |
| **Personen und Gruppen** | Forms | Admin | Vollständige Verwaltung der Formulare |
| | Forms | Edit | Formulardefinitionen bearbeiten |
| | Plans | Edit | Dienstpläne bearbeiten |
| | Group Members | Edit | Gruppenmitglieder hinzufügen und entfernen |
| | Groups | Edit | Gruppen erstellen und bearbeiten |
| | Households | Edit | Haushaltszuordnungen bearbeiten |
| | People | Edit | Jeden Personendatensatz bearbeiten |
| | People | Edit Self | Nur den eigenen Personendatensatz bearbeiten |
| | Roles | Edit | Rollen und Benutzerzuweisungen verwalten |
| | Group Members | View | Gruppenmitgliederlisten anzeigen |
| | People | View Members | Nur Mitglieder anzeigen (keine Besucher) |
| | People | View Names | Nur Namen anzeigen; Personensuchen liefern den Basisdatensatz |
| | People | View | Alle Personen anzeigen |
| | People | View Confidential Notes | Vertrauliche Notizen zu einer Person anzeigen |
| | Roles | View | Rollen und Zuweisungen anzeigen |
| | Settings | Edit | Gemeindeeinstellungen bearbeiten |
| **Inhalte** | Content | Edit | Seiten, Abschnitte und Elemente bearbeiten |
| | Settings | Edit | Inhaltseinstellungen bearbeiten |
| | StreamingServices | Edit | Konfiguration der Streaming-Dienste verwalten |
| | Chat | Host | Chatsitzungen hosten und moderieren |
| | Registrations | View | Veranstaltungsanmeldungen und ihre Zahlungen anzeigen |
| | Registrations | Edit | Veranstaltungsanmeldungen verwalten: Typen, Optionen, Gutscheine, Zahlungen und Rückerstattungen |
| | Calendars | Admin | Kalenderkonflikte und Genehmigungen bearbeiten; wird bei Veranstaltungsendpunkten anstelle von Content Edit akzeptiert |
| **Nachrichten** | Texting | Send | SMS-Textnachrichten senden |
| | Messaging | Admin | Verwaltung der Nachrichten: Zustellprotokolle sowie Geräte und Benachrichtigungen anderer Personen |
| **Aufgaben** | Tasks | View | Workflows und Karten anzeigen |
| | Tasks | Edit | Alle Karten und Aufgaben bearbeiten |
| | Tasks | Admin | Workflows und Automatisierungen verwalten |
| **Lektionen** | Schedules | Edit | Lektionspläne bearbeiten (Lessons-API) |
| | Content | Edit | Inhalte bearbeiten (Lessons-API) |

### So werden Berechtigungen geprüft

Jeder Handler prüft seine eigenen Berechtigungen. `actionWrapper` übergibt dem Handler den Aufrufer als `au`, und der Handler ruft `au.checkAccess()` mit der benötigten Berechtigung auf:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Require a specific permission
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...save the campuses, scoped to au.churchId
  });
}
```

Es gibt keine generische CRUD-Schicht: Jeder Handler ruft `checkAccess` für die Berechtigung auf, die er braucht, und die Endpunkttabellen zeigen diese Berechtigung in der Spalte Berechtigung (`—`, wenn eine Route keine bestimmte Berechtigung braucht). `checkAccess` gibt nur dann `true` zurück, wenn das Token des Aufrufers diesen Inhaltstyp und diese Aktion enthält; eine fehlgeschlagene Prüfung antwortet in der Regel mit `401` und einem leeren JSON-Body.

### Server-Admin

Die Berechtigung `Server.Admin` gewährt vollen Zugriff auf alle Gemeinden. Sie stammt aus der Mitgliedschaft in der Server-Admin-Rolle. Auf einem selbst gehosteten Server erteilt der Eigentümer sie [vom Host aus](../../deployment/docker.md#grant-server-admin-access).

## Werkzeuge für Server-Admins

Support-Endpunkte, um ein Benutzerkonto zu prüfen und sich als dieser Benutzer anzumelden. Beide antworten mit 401, sofern der Aufrufer nicht `Server.Admin` hat. Die Benutzersuche (`GET /membership/users/search`) ist unter [Membership: Benutzer](./membership.md#users) aufgeführt, das Zurücksetzen der Zwei-Faktor-Anmeldung unter [Zwei-Faktor-Anmeldung](#two-factor-sign-in).

Basispfad: `/membership/users`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Kontoübersicht für einen beliebigen Benutzer: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Jede Gemeinde ist `{ id, name, subDomain, viaMembership, viaRoles }`, wobei die beiden Kennzeichen angeben, ob der Benutzer über einen Datensatz Benutzer-Gemeinde, über eine Rolle oder über beides mit ihr verbunden ist. 404, wenn der Benutzer nicht existiert |
| GET | `/:id/impersonate` | JWT | Server.Admin | Gibt `{ jwt }` zurück, ein Benutzer-Token für den Zielbenutzer. Es ist 2 Stunden gültig und kann nach Ablauf nicht erneuert werden. Senden Sie es als `jwt` an `/login`, um die Anmeldeantwort dieses Benutzers zu erhalten. Jeder Aufruf wird mit der Benutzer-ID und der IP-Adresse des Admins im Audit-Log protokolliert. 404, wenn der Benutzer nicht existiert |

## OAuth 2.0

Die API unterstützt OAuth 2.0 für Integrationen von Drittanbietern. Zwei Grant-Typen sind verfügbar.

### Autorisierungscode-Ablauf

1. **Autorisieren:** `POST /membership/oauth/authorize` (JWT erforderlich)
   - Body: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, nur `S256`) sind für öffentliche Clients ohne Geheimnis erforderlich
   - Rückgabe: `{ "code": "...", "state": "..." }`

2. **Code gegen Token tauschen:** `POST /membership/oauth/token` (Öffentlich)
   - Body: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Senden Sie `code_verifier`, wenn der Autorisierungsschritt einen `code_challenge` verwendet hat. Öffentliche Clients lassen `client_secret` weg. JSON- und formularkodierte Body-Formate werden akzeptiert.
   - Rückgabe: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Token erneuern:** `POST /membership/oauth/token` (Öffentlich)
   - Body: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Zugriffstoken laufen standardmäßig nach **7 Tagen** ab (`expires_in` beträgt `604800` Sekunden). Eine selbst gehostete API kann dies über die Umgebungsvariable `OAUTH_ACCESS_TOKEN_SECONDS` ändern. Aktualisierungstoken laufen nach **90 Tagen** ab. Wie Aktualisierungstoken rotieren, erfahren Sie unter [Verbundene Apps](../connected-apps.md#refresh-token).

### Geräte-Code-Ablauf (RFC 8628)

Für Geräte ohne Browser (TV-Apps, Kioske):

1. **Geräte-Code anfordern:** `POST /membership/oauth/device/authorize` (Öffentlich)
   - Body: `{ "client_id": "...", "scope": "..." }`
   - Rückgabe: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` besteht aus 6 Buchstaben und Ziffern ohne Bindestrich. `verification_uri` ist die Adresse von B1Admin des Servers, gefolgt von `/device`, und `verification_uri_complete` ist dieselbe Adresse mit bereits eingetragenem Code

2. **Benutzer gibt den Code** auf der Verifizierungsadresse ein und genehmigt oder lehnt ab

3. **Auf Token warten (Polling):** `POST /membership/oauth/token` (Öffentlich)
   - Body: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Liefert `authorization_pending`, bis die Anfrage genehmigt wurde, und gibt danach das Zugriffstoken zurück

### Autorisierungs- und Token-Endpunkte

Die Endpunkte, die die beiden obigen Abläufe verwenden. Fehler werden mit Status 400 und einem OAuth-typischen Body beantwortet, etwa `{ "error": "invalid_grant" }`.

Basispfad: `/membership/oauth`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | Stellt einen Autorisierungscode für den angemeldeten Benutzer und die Gemeinde in seinem JWT aus. Body: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` muss genau einer für den Client registrierten Adresse entsprechen, `response_type` muss `code` sein, und ein Client ohne Geheimnis muss einen `code_challenge` mit `S256` senden. Gibt `{ code, state }` zurück; der Code funktioniert einmal und läuft nach 10 Minuten ab. 400 mit `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` oder `access_denied` (der Aufrufer hat keinen Datensatz Benutzer-Gemeinde für diese Gemeinde) |
| POST | `/token` | Public | — | Tauscht eine Berechtigung gegen Token. Der Body (JSON oder formularkodiert) enthält `client_id` und einen `grant_type` von `authorization_code` (mit `code` und zusätzlich `code_verifier`, wenn der Code mit einer Challenge ausgestellt wurde), `refresh_token` (mit `refresh_token`) oder `urn:ietf:params:oauth:grant-type:device_code` (mit `device_code`). Ein Client mit Geheimnis muss außerdem `client_secret` senden, außer beim Geräte-Grant. Gibt `{ access_token, token_type, expires_in, created_at, refresh_token, scope }` zurück, zusätzlich `plan_type_id`, wenn bei der Geräte-Genehmigung einer gewählt wurde. 400 mit `invalid_client`, `invalid_request`, `invalid_grant` oder `unsupported_grant_type`; beim Geräte-Grant bedeutet `authorization_pending`, dass weiter abgefragt werden soll, und `expired_token` oder `access_denied` beenden den Ablauf |
| POST | `/device/authorize` | Public | — | Startet den Geräte-Ablauf. Body: `{ client_id, scope? }`; `scope` ist standardmäßig `content offline_access`. Gibt `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }` zurück: ein `user_code` mit 6 Zeichen, `expires_in` von 900 Sekunden und ein Abfrageintervall `interval` von 5 Sekunden. 400 `invalid_request` ohne `client_id`; 400 `invalid_client` für einen unbekannten oder selbst registrierten Client |

### Verwaltung von OAuth-Clients

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Alle OAuth-Clients auflisten |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Client anhand der ID abrufen |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Client anhand der Client-ID abrufen (Geheimnis ausgeblendet) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Client erstellen oder aktualisieren |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Client löschen |
| POST | `/membership/oauth/register` | Public | — | Dynamische Client-Registrierung (RFC 7591) für öffentliche Clients wie MCP-Connectors. Siehe [Verbundene Apps](../connected-apps.md#dynamic-client-registration) |

### Endpunkte zur Gerätegenehmigung

| Methode | Pfad | Auth | Beschreibung |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Informationen zum ausstehenden Geräte-Code für die Genehmigungsoberfläche abrufen |
| POST | `/membership/oauth/device/approve` | JWT | Geräteautorisierung genehmigen. Body: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Geräteautorisierung ablehnen. Body: `{ "user_code": "..." }` |

### Verbundene Apps

Die Apps, die ein Benutzer autorisiert hat, wie sie in B1Admin unter **Einstellungen → Entwickler → Verbundene Apps** aufgeführt sind. Die Konzepte finden Sie unter [Verbundene Apps und OAuth](../connected-apps.md#connected-apps-user-facing).

Basispfad: `/membership/oauth`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Die eigenen aktiven Verbindungen des Aufrufers in der aktuellen Gemeinde auflisten: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Abgelaufene Token werden ausgelassen, ebenso rotierte Token, die nur noch für das Karenzfenster der Erneuerung aufbewahrt werden |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Eine eigene Verbindung des Aufrufers anhand ihrer Token-ID widerrufen. Löscht das gespeicherte Token und alle rotierten Vorgänger, die noch im Karenzfenster der Erneuerung liegen, sodass ihr Aktualisierungstoken nicht mehr verwendet werden kann. 404, wenn die ID unbekannt ist; 403, wenn das Token nicht dem Aufrufer in der aktuellen Gemeinde gehört |

## Provider-Relay

Eine TV-App kann keine OAuth-Weiterleitung empfangen, daher leitet die API die Anmeldung an externe Inhaltsanbieter (Cloud-Laufwerke, Lehrplanbibliotheken) in deren Auftrag weiter. Das Gerät erstellt eine Relay-Sitzung, schickt den Benutzer mit der `redirectUri` der Sitzung als Weiterleitungsadresse und dem Sitzungscode als `state` zur Anmeldeseite des Anbieters und fragt dann ab, bis der Anbieter zurückgerufen hat. Keine dieser Routen benötigt eine B1-Anmeldung: Der Sitzungscode, der PKCE-Verifier oder das eigene Token des Anbieters ist die Zugangsberechtigung. Eine Sitzung ist 15 Minuten gültig.

Basispfad: `/membership/oauth/relay`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | Eine Relay-Sitzung erstellen. Body: `{ provider, codeChallenge? }`: `provider` ist die ID des Inhaltsanbieters, und `codeChallenge` ist eine PKCE-S256-Challenge, die benötigt wird, wenn das Gerät `/exchange` aufrufen wird. Gibt `{ sessionCode, redirectUri, expiresIn, interval }` zurück: ein Code mit 8 Zeichen, die Callback-Adresse für den Anbieter, 900 Sekunden und ein Abfrageintervall von 5 Sekunden. 400 `invalid_request`, wenn `provider` fehlt oder die Challenge fehlerhaft ist |
| GET | `/sessions/:sessionCode` | Public | — | Eine Sitzung abfragen. Gibt `{ status, expiresIn }` zurück, solange sie ausstehend ist. Nachdem der Anbieter zurückgerufen hat, gibt sie einmal `{ status: "completed", authCode }` zurück und löscht die Sitzung; das Gerät tauscht den Code dann selbst beim Anbieter ein. 404, wenn der Code unbekannt oder abgelaufen ist |
| GET | `/callback?code=&state=` | Public | — | Das Weiterleitungsziel, zu dem der Anbieter den Browser des Benutzers schickt, mit `state` gleich dem Sitzungscode. Speichert den Autorisierungscode in der ausstehenden Sitzung und zeigt eine HTML-Bestätigungsseite. Ein `error` des Anbieters, ein fehlender Parameter oder eine abgelaufene oder bereits abgeschlossene Sitzung zeigt stattdessen eine HTML-Fehlerseite |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Abfragen und tauschen in einem Aufruf, für die Anbieter, deren Client-Geheimnis der Server hält (`onedrive`, `googledrive`). Body: `{ codeVerifier }`, der zur `codeChallenge` passen muss, mit der die Sitzung erstellt wurde. Gibt `{ status, expiresIn }` zurück, solange sie ausstehend ist. Nachdem der Anbieter zurückgerufen hat, löscht sie die Sitzung, tauscht den Code beim Anbieter ein und gibt `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }` zurück. 404 für eine unbekannte oder abgelaufene Sitzung; 400 `unsupported_provider`, `invalid_request` (fehlerhafter Verifier oder eine Sitzung ohne Challenge) oder `invalid_grant` (der Verifier passt nicht, oder der Anbieter hat den Code abgelehnt); 500, wenn das Geheimnis des Anbieters nicht konfiguriert ist |
| POST | `/refresh` | Public | — | Token eines Anbieters für `onedrive` oder `googledrive` erneuern. Body: `{ provider, refreshToken }`. Gibt `{ access_token, refresh_token, token_type, expires_in, scope, created_at }` zurück; stellt der Anbieter kein neues Aktualisierungstoken aus, wird das gesendete zurückgegeben. 400 `unsupported_provider`, `invalid_request` oder `invalid_grant`; 500, wenn das Geheimnis des Anbieters nicht konfiguriert ist |
| POST | `/gocurriculum/catalog` | Public | — | Den privaten Katalog einer Go-Curriculum-Gruppe laden. Body: `{ groupId, accessToken }`, wobei `accessToken` das Go-Curriculum-Token des Benutzers ist; es wird beim Anbieter geprüft, bevor etwas zurückgegeben wird. 400 `invalid_request`, wenn eines der Felder fehlt; 404 `not_found` bei einer ungültigen Anmeldung oder einer unbekannten Gruppe; 429 `too_many_requests` nach 300 Aufrufen von einer IP-Adresse in einer Stunde |

## API-Schlüssel

Endpunkte zur Verwaltung der API-Schlüssel einer Gemeinde (`cak_`-Bearer-Token). Das Format der Schlüssel, den Katalog der Bereiche und die Verwendung eines Schlüssels finden Sie unter [API-Schlüssel](../api-keys.md).

Basispfad: `/membership/apiKeys`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Die Schlüssel der Gemeinde auflisten, neueste zuerst. Schlüssel von Check-in-Stationen sind ausgenommen. Der gespeicherte Hash wird nie zurückgegeben; jeder Eintrag hat `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` und `createdAt`, dazu die `churchId`, `personId` und `userId`, an die der Schlüssel gebunden ist |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: jeder Bereichsname, den ein Schlüssel erhalten kann |
| POST | `/` | JWT | Settings.Edit | Einen Schlüssel erstellen, der an Benutzer, Person und Gemeinde des Aufrufers gebunden ist. Body: `{ name, scopes, expiresAt? }` (ein Objekt, kein Array). `scopes` ist ein Array oder eine durch Leerzeichen oder Kommas getrennte Zeichenfolge; bleibt es leer, erhält der Schlüssel alle Berechtigungen des Aufrufers. Die Antwort ist der Schlüsseldatensatz plus `key`, der Rohwert `cak_<prefix>.<secret>`, der nur dieses eine Mal zurückgegeben wird. 400 bei einem unbekannten Bereichsnamen; 403, wenn die anfragende Anmeldeinformation selbst eingeschränkt ist und der neue Schlüssel mehr Zugriff hätte als sie |
| GET | `/stations` | JWT | Settings.Edit | Die Check-in-Stationen der Gemeinde: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Eine Check-in-Station registrieren oder umbenennen bzw. ändern, indem ihre `id` gesendet wird. Body: `{ id?, name, mode }`. Die Antwort einer neuen Station enthält `key` (`b1s_<prefix>.<secret>`), der nur dieses eine Mal zurückgegeben wird. 400 bei einem fehlenden Namen, einem Namen mit mehr als 60 Zeichen oder einem unbekannten Modus; 403, wenn die Anmeldeinformation des Aufrufers durch Bereiche eingeschränkt ist |
| GET | `/station` | Station key | — | Die Station, zu der der Schlüssel gehört: `{ id, name, mode, churchId }`. 403 bei jeder anderen Anmeldeinformation |
| DELETE | `/:id` | JWT | Settings.Edit | Einen Schlüssel der Gemeinde löschen. Gibt `{}` zurück, unabhängig davon, ob die ID zu einem Schlüssel gepasst hat |

### Routen, die eine echte Anmeldung erfordern {#session-only-routes}

Einige Konto-Routen akzeptieren nur ein Token aus einer normalen B1-Anmeldung. Ein API-Schlüssel oder ein OAuth-Zugriffstoken erhält `403` mit `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, unabhängig von seinen Bereichen. Dazu gehören: Ändern des Anzeigenamens, der E-Mail-Adresse oder des Passworts; Löschen oder Identitätswechsel eines Kontos; Einrichten, Deaktivieren oder Zurücksetzen der Zwei-Faktor-Bestätigung; Auswählen oder Identitätswechsel einer Gemeinde; sowie Freigabe einer OAuth-App oder eines Geräts. Ein OAuth-Token lässt sich zudem nicht gegen ein Anmelde-Token eintauschen.

## Öffentliche und authentifizierte Endpunkte

Die Wrapper-Funktionen der API legen die Authentifizierungsanforderungen fest:

- **`actionWrapper`** (und seine Variante `actionWrapperAuth`) — Für Routen, die ein JWT erwarten. Das authentifizierte Benutzerobjekt (`au`) ist mit `churchId`, `id` und Berechtigungsprüfungen verfügbar.
- **`actionWrapperAnon`** — Keine Authentifizierung erforderlich. Wird für Anmeldung, Registrierung, öffentliche Inhaltsabfragen und Webhook-Empfänger verwendet.

In den Endpunkttabellen dieser Dokumentation werden diese in der Spalte Auth als **JWT** bzw. **Öffentlich** gekennzeichnet.

## Verwandte Seiten

- [API-Schlüssel](../api-keys.md) — Schlüsselformat, Bereiche und Verwendung eines Schlüssels
- [Verbundene Apps und OAuth](../connected-apps.md) — OAuth-Clients, Berechtigungsabläufe, Aktualisierungstoken und Widerruf des Zugriffs
- [MCP-Server](../mcp.md) — OAuth-Erkennung und Anmeldung für MCP-Clients
- [Modulstruktur](../module-structure.md) — Wie Controller, Repositories und Modelle organisiert sind
- [Lokale Einrichtung](../local-setup.md) — Die API lokal für die Entwicklung ausführen
