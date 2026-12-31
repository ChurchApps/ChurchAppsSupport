---
title: "Endepunktreferanse"
description: "Finn ChurchApps API-endepunkter etter modul, med HTTP-metode, sti, autentisering og tillatelse for hver rute, samt batchlagring og feilkonvensjoner før du kaller API-et."
---

# Endepunktreferanse

<div class="article-intro">

Denne seksjonen dokumenterer alle REST-endepunkter som eksponeres av ChurchApps API. Hver modulsside lister opp alle ruter med HTTP-metode, sti, autentiseringskrav og nødvendige tillatelser.

</div>

## Basis-URL

| Miljø | URL |
|-------|-----|
| Lokal utvikling | `http://localhost:8084` |
| Produksjon | `https://api.churchapps.org` |

[Lessons API](./lessons.md) er en egen tjeneste med sin egen basis-URL (`https://api.lessons.church`); den godtar det samme JWT-tokenet.

## Forespørselskonvensjoner

- **Content-Type:** Alle forespørsels- og responslegemer bruker `application/json`
- **Flerleietaker:** Hver autentisert forespørsel er avgrenset til en `churchId` hentet fra JWT-tokenet -- du sender ikke `churchId` i URL-en
- **Masselagring:** De fleste `POST`-endepunkter aksepterer en **liste med objekter**. API-et vil sette inn nye oppføringer (uten `id`-felt) og oppdatere eksisterende (med `id`-felt) i ett enkelt kall
- **ID-er:** Entitets-ID-er er 11 tegn lange strenger generert av API-et (bokstaver, sifre, `-` og `_`). Utelat `id` for å opprette en oppføring; send den for å oppdatere en

### Eksempel: Masselagring

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

Det første objektet opprettes (nytt); det andre oppdateres (har `id`).

## Responsformat

Vellykkede responser returnerer JSON -- enten et enkelt objekt eller en liste. Feilresponser bruker standard HTTP-statuskoder:

| Kode | Betydning |
|------|-----------|
| `200` | Suksess |
| `400` | Ugyldig forespørsel (valideringsfeil) |
| `401` | Uautorisert (manglende/ugyldig token eller utilstrekkelige tillatelser) |
| `404` | Ikke funnet |
| `500` | Serverfeil |

Valideringsfeil returnerer:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Hvordan lese endepunkttabeller

Hver modulsside organiserer endepunkter etter kontroller. Tabellene bruker disse kolonnene:

| Kolonne | Beskrivelse |
|---------|-------------|
| **Method** | HTTP-metode (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Path** | Rutesti relativ til kontrollerens basissti |
| **Auth** | **JWT** = krever et bearer-token i `Authorization`-headeren (et innloggings-JWT, et OAuth-tilgangstoken eller en [API-nøkkel](../api-keys.md)), **Public** = ingen autentisering kreves, **Internal** = server-til-server-rute beskyttet av en delt nøkkel i stedet for et brukertoken |
| **Permission** | Nødvendig tillatelse (f.eks. `People.Edit`). `—` betyr enhver autentisert bruker |
| **Description** | Hva endepunktet gjør |

De fleste ressurser følger den samme formen med fire ruter: `GET /` (list alle), `GET /:id` (hent etter ID), `POST /` (opprett eller oppdater, som en batch) og `DELETE /:id` (slett). Hver rute deklareres i sin egen kontroller, så tillatelsen kan variere fra én ressurs til neste; modulsidene lister hver rute med kontrollen den håndhever.

## Rapportmodul

Rapportmodulen fungerer annerledes enn de andre modulene. I stedet for databasebaserte ressurser laster den rapportdefinisjoner fra JSON-filer som følger med API-et, og kjører deres parametriserte SQL-spørringer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | Last en rapportdefinisjon (visningsnavn, parametere, spørringer, utdata) etter nøkkelnavn. `keyName` kan bare inneholde bokstaver, sifre, `_` og `-` (ellers `400`). `404` når ingen rapport har den nøkkelen |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Kjør en rapport og returner `{ displayName, description, outputs, table }`, der `table` er resultatradene. `401` når innringeren mangler rapportens tillatelse, `404` når ingen rapport har den nøkkelen |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Kjør nedlastingen av gruppeoppmøte. Samme responsform, men `table` har én rad per gruppemedlem eller innsjekket deltaker i gruppen (`displayName`, `groupName`, `personId`, `groupId`) med én kolonne `present` / `absent` per datert økt (et gjentatt øktnavn får suffikset ` #2`) |

Rapportparametere sendes som spørringsstrengverdier (f.eks. `?startDate=2024-01-01&endDate=2024-12-31`); en parameter som utelates, sendes til spørringen som en tom streng. `churchId`-parameteren injiseres automatisk fra JWT-tokenet.

### Tilgjengelige rapporter

| Nøkkelnavn | Rapport | Tillatelse | Spørringsparametere |
|----------|--------|------------|------------------|
| `activeChurches` | Aktive kirker | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Jubileer per måned | People.View | `month`, `groupId` |
| `attendanceTrend` | Oppmøtetrend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Bursdager per måned | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Gruppeoppmøte per dag | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Giving-dashbord, ukentlig | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Giving-dashbord, månedlig | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Giving-dashbord, kvartalsvis | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Gaveoppsummering | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Gruppeoppmøte | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Nedlasting av gruppeoppmøte | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Trend for antall deltakere | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Inaktive givere | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Scorecard | Server.Admin | — |
| `usageTrends` | Bruksstatistikk (brukes ikke lenger av B1 Admin) | Server.Admin | — |

## Plattformendepunkter

Disse rutene ligger utenfor modulprefiksene. De rapporterer om tjenesten selv og støtter MCP-serveren.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Tjenestebeskrivelse: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Modulliste: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Livssjekk: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Viser om databasekonfigurasjonen for hver modul er lastet: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` er `healthy` med 200, eller `degraded` med 503 når en modul mangler konfigurasjonen sin |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP-server](../mcp.md)-endepunkt (JSON-responser, ingen øktstatus). Bearer-tokenet kan være et JWT eller en `cak_`-API-nøkkel. Uten et gyldig token returneres 401 med en `WWW-Authenticate`-header som peker på metadataene for beskyttet ressurs nedenfor |
| GET | `/.well-known/oauth-protected-resource` | Public | — | OAuth-metadata for beskyttet ressurs for MCP-serveren: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | Samme dokument som over, på den stiendelsesbaserte URL-en som MCP-klienter prøver først |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth-metadata for autorisasjonsserveren: utsteder, endepunkter for autorisasjon, token og registrering, støttede omfang, grant-typer og PKCE-metode. Se [OAuth-oppdagelse](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | ChurchApps-ikonet, bufret i ett døgn. MCP-tilkoblingsskjermer viser vertens favicon ved siden av verktøyene |

## Moduloversikt

| Modul | Basissti | Beskrivelse |
|--------|-----------|-------------|
| [Authentication](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Innlogging, innloggingskoder, single sign-on, tofaktorinnlogging, OAuth, API-nøkler, tillatelser |
| [Membership](./membership.md) | `/membership/*` | Personer, husstander, grupper, lister, egendefinerte felt, roller, skjemaer, innstillinger, domener, webhooks, revisjonslogger |
| [Attendance](./attendance.md) | `/attendance/*` | Gudstjenester, gudstjenestetider, økter, besøk, innsjekking og utsjekking, antall deltakere, etikettmaler |
| [Content](./content.md) | `/content/*` | Sider, prekener, hendelser, registreringer, booking av rom og ressurser, filer, gallerier, lagring, Bibel, strømming |
| [Giving](./giving.md) | `/giving/*` | Gaver, fond, kampanjer og løfter, betalingsgatewayer, abonnementer |
| [Messaging](./messaging.md) | `/messaging/*` | Samtaler, varsler, påminnelser, web push, tekstmeldinger, e-postmaler, enheter |
| [Doing](./doing.md) | `/doing/*` | Planer, tildelinger, oppgaver, arbeidsflyter, skjermer for digital skilting |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons-sanger og -ressurser, innsendinger, rapporter, moderering |
| [Lessons API](./lessons.md) | Egen tjeneste | Programmer, studier, leksjoner, feeder for steder, spillelister, klasserom, planer |

Rapport- og plattformrutene er listet på denne siden, over.
