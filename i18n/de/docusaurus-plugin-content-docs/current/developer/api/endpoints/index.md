---
title: "Endpoint-Referenz"
description: "Alle ChurchApps-API-Endpunkte nach Modul finden, mit HTTP-Methode, Pfad, Auth und Berechtigung je Route sowie Batch-Speicherung und Fehlerkonventionen."
---

# Endpoint-Referenz

<div class="article-intro">

Dieser Abschnitt dokumentiert alle REST-Endpoints, die von der ChurchApps API bereitgestellt werden. Jede Modulseite listet jede Route mit ihrer HTTP-Methode, ihrem Pfad, Authentifizierungsanforderungen und erforderlichen Berechtigungen auf.

</div>

## Basis-URL

| Umgebung | URL |
|-------------|-----|
| Lokale Entwicklung | `http://localhost:8084` |
| Produktion | `https://api.churchapps.org` |

Die [Lessons-API](./lessons.md) ist ein eigenständiger Dienst mit eigener Basis-URL (`https://api.lessons.church`); sie akzeptiert dasselbe JWT.

## Anfrage-Konventionen

- **Content-Type:** Alle Request- und Response-Bodies verwenden `application/json`
- **Multi-Tenant:** Jede authentifizierte Anfrage ist auf einen `churchId` begrenzt, der aus dem JWT-Token extrahiert wird — Sie übergeben `churchId` nicht in der URL
- **Batch-Speichern:** Die meisten `POST`-Endpoints akzeptieren ein **Array von Objekten**. Die API fügt neue Datensätze ein (ohne `id`-Feld) und aktualisiert vorhandene (mit `id`-Feld) in einem einzigen Aufruf
- **IDs:** Entitäts-IDs sind 11-stellige Zeichenketten, die von der API erzeugt werden (Buchstaben, Ziffern, `-` und `_`). Lassen Sie `id` weg, um einen Datensatz zu erstellen; senden Sie es, um einen zu aktualisieren

### Beispiel: Batch-Speichern

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

Das erste Objekt wird erstellt (neu); das zweite wird aktualisiert (hat `id`).

## Antwortformat

Erfolgreiche Antworten geben JSON zurück — entweder ein einzelnes Objekt oder ein Array. Fehlerantworten verwenden Standard-HTTP-Status-Codes:

| Code | Bedeutung |
|------|---------|
| `200` | Erfolg |
| `400` | Ungültige Anfrage (Validierungsfehler) |
| `401` | Nicht autorisiert (fehlender/ungültiger Token oder unzureichende Berechtigungen) |
| `404` | Nicht gefunden |
| `500` | Serverfehler |

Validierungsfehler geben:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Wie man Endpoint-Tabellen liest

Jede Modulseite organisiert Endpoints nach Controller. Die Tabellen verwenden diese Spalten:

| Spalte | Beschreibung |
|--------|-------------|
| **Methode** | HTTP-Methode (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Pfad** | Route relativ zum Basis-Pfad des Controllers |
| **Auth** | **JWT** = Bearer-Token im `Authorization`-Header erforderlich (ein Anmelde-JWT, ein OAuth-Zugriffstoken oder ein [API-Schlüssel](../api-keys.md)), **Public** = keine Auth erforderlich, **Internal** = Server-zu-Server-Route, die durch einen gemeinsamen Schlüssel statt eines Benutzer-Tokens geschützt ist |
| **Berechtigung** | Erforderliche Berechtigung (z.B. `People.Edit`). `—` bedeutet jeden authentifizierten Benutzer |
| **Beschreibung** | Was der Endpoint tut |

Die meisten Ressourcen folgen demselben Vier-Routen-Muster: `GET /` (alle auflisten), `GET /:id` (nach ID abrufen), `POST /` (erstellen oder aktualisieren, als Stapel) und `DELETE /:id` (löschen). Jede Route ist in ihrem eigenen Controller deklariert, daher kann sich die Berechtigung von Ressource zu Ressource unterscheiden; die Modulseiten listen jede Route mit der Prüfung auf, die sie durchsetzt.

## Reporting-Modul

Das Reporting-Modul funktioniert anders als die anderen Module. Statt datenbankgestützter Ressourcen lädt es Berichtsdefinitionen aus JSON-Dateien, die mit der API ausgeliefert werden, und führt deren parametrisierte SQL-Queries aus.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | Eine Berichtsdefinition (Anzeigename, Parameter, Queries, Ausgaben) anhand des Schlüsselnamens laden. `keyName` darf nur Buchstaben, Ziffern, `_` und `-` enthalten (sonst `400`). `404`, wenn kein Bericht diesen Schlüssel hat |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Einen Bericht ausführen und `{ displayName, description, outputs, table }` zurückgeben, wobei `table` die Ergebniszeilen enthält. `401`, wenn der Aufrufer die Berechtigung des Berichts nicht hat; `404`, wenn kein Bericht diesen Schlüssel hat |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Den Download der Gruppenanwesenheit ausführen. Gleiche Antwortform, aber `table` enthält eine Zeile pro Gruppenmitglied oder eingechecktem Teilnehmer der Gruppe (`displayName`, `groupName`, `personId`, `groupId`) mit einer Spalte `present` / `absent` pro datierter Sitzung (ein wiederholter Sitzungsname erhält das Suffix ` #2`) |

Berichtsparameter werden als Query-String-Werte übergeben (z.B. `?startDate=2024-01-01&endDate=2024-12-31`); ein weggelassener Parameter wird als leerer String an die Abfrage übergeben. Der Parameter `churchId` wird automatisch aus dem JWT-Token eingefügt.

### Verfügbare Berichte

| Schlüsselname | Bericht | Berechtigung | Query-Parameter |
|----------|--------|------------|------------------|
| `activeChurches` | Aktive Gemeinden | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Jubiläen nach Monat | People.View | `month`, `groupId` |
| `attendanceTrend` | Anwesenheitstrend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Geburtstage nach Monat | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Gruppenanwesenheit nach Tag | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Spenden-Dashboard, wöchentlich | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Spenden-Dashboard, monatlich | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Spenden-Dashboard, vierteljährlich | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Spendenübersicht | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Gruppenanwesenheit | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Download der Gruppenanwesenheit | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Teilnehmerzahl-Trend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Inaktive Spender | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Scorecard | Server.Admin | — |
| `usageTrends` | Nutzungstrends (wird von B1 Admin nicht mehr verwendet) | Server.Admin | — |

## Plattform-Endpoints

Diese Routen liegen außerhalb der Modul-Präfixe. Sie berichten über den Dienst selbst und unterstützen den MCP-Server.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Dienstbeschreibung: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Modulliste: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Liveness-Prüfung: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Meldet, ob die Datenbankkonfiguration jedes Moduls geladen ist: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` ist `healthy` mit 200, oder `degraded` mit 503, wenn einem Modul seine Konfiguration fehlt |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP-Server](../mcp.md)-Endpoint (JSON-Antworten, kein Sitzungszustand). Das Bearer-Token darf ein JWT oder ein `cak_`-API-Schlüssel sein. Ohne gültiges Token wird 401 mit einem `WWW-Authenticate`-Header zurückgegeben, der auf die unten stehenden Metadaten für geschützte Ressourcen verweist |
| GET | `/.well-known/oauth-protected-resource` | Public | — | OAuth-Metadaten der geschützten Ressource für den MCP-Server: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | Dasselbe Dokument wie oben, unter der mit Pfadsuffix versehenen URL, die MCP-Clients zuerst versuchen |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth-Metadaten des Autorisierungsservers: Issuer, Autorisierungs-, Token- und Registrierungs-Endpoints, unterstützte Scopes, Grant-Types und PKCE-Methode. Siehe [OAuth-Erkennung](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | Das ChurchApps-Symbol, einen Tag lang zwischengespeichert. MCP-Connector-Dialoge zeigen das Favicon des Hosts neben seinen Tools |

## Modul-Index

| Modul | Basispfad | Beschreibung |
|--------|-----------|-------------|
| [Authentifizierung](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Login, Anmelde-Codes, Single Sign-on, Zwei-Faktor-Anmeldung, OAuth, API-Schlüssel, Berechtigungen |
| [Membership](./membership.md) | `/membership/*` | Personen, Haushalte, Gruppen, Listen, benutzerdefinierte Felder, Rollen, Formulare, Einstellungen, Domains, Webhooks, Audit-Protokolle |
| [Attendance](./attendance.md) | `/attendance/*` | Services, Service-Zeiten, Sessions, Besuche, Check-in und Check-out, Teilnehmerzahlen, Etikettenvorlagen |
| [Content](./content.md) | `/content/*` | Seiten, Predigten, Veranstaltungen, Anmeldungen, Raum- und Ressourcenbuchung, Dateien, Galerien, Speicher, Bibel, Streaming |
| [Giving](./giving.md) | `/giving/*` | Spenden, Fonds, Kampagnen und Zusagen, Zahlungsgateways, Abos |
| [Messaging](./messaging.md) | `/messaging/*` | Unterhaltungen, Benachrichtigungen, Erinnerungen, Web-Push, SMS, E-Mail-Vorlagen, Geräte |
| [Doing](./doing.md) | `/doing/*` | Pläne, Zuweisungen, Aufgaben, Workflows, Signage-Bildschirme |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons-Lieder und -Assets, Einreichungen, Meldungen, Moderation |
| [Lessons-API](./lessons.md) | Eigenständiger Dienst | Programme, Studien, Lektionen, Venue-Feeds, Playlists, Klassenzimmer, Zeitpläne |

Berichts- und Plattform-Routen stehen oben auf dieser Seite.
