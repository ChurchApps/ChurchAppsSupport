---
title: "Autentisering og tillatelser"
description: "Referanse for ChurchApps API-ets JWT-innlogging, innloggingskoder, SSO, tofaktorinnlogging, OAuth 2.0-flyter, API-nøkler og tillatelsesmodell for utviklere."
---

# Autentisering og tillatelser

<div class="article-intro">

ChurchApps API bruker JWT-basert autentisering. Brukere logger inn for å motta et token som koder identiteten deres, kirketilhørigheten og tillatelsene deres. Denne siden dekker innloggingsflytene (passord, e-postkode, single sign-on, tofaktor), tillatelsesmodellen, OAuth, leverandørreleen som brukes av TV-apper, og administrasjon av API-nøkler.

</div>

## Innloggingsflyt

### Standard innlogging

```
POST /membership/users/login
```

**Autentisering:** Public

Godtar en av tre typer legitimasjon:

| Felt | Beskrivelse |
|-------|-------------|
| `email` + `password` | Standard innlogging med e-post og passord |
| `jwt` | Autentiser på nytt med et eksisterende JWT |
| `authGuid` | Engangs-GUID for autentisering, fra `verifyCode`, en invitasjonslenke i e-post, eller `register` når serveren ikke har e-post konfigurert |

**Respons:**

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

Det finnes ikke noe token på toppnivå. Hver `userChurches`-oppføring inneholder et `jwt` avgrenset til den kirken; send det som `Authorization: Bearer <jwt>` i påfølgende forespørsler. `user.jwt` identifiserer bare brukeren (ingen kirke, ingen tillatelser), og hver `apis`-oppføring har et eget `jwt` med de samme påstandene som kirke-tokenet, pluss `apiName`. Alle utløper etter 2 dager; `user.jwt` kan fortsatt sendes tilbake til dette endepunktet som `jwt` i 30 dager etter det, for å få en ny respons.

En oppføring kan også inneholde `actFor`, barna personen kan handle for, som `[{ id, name }]`. Bruk det bare for å bestemme hva som vises: API-et kontrollerer hver forespørsel selv (se [Handle på vegne av et barn](./doing.md#acting-for-a-child)).

Hvis en menighets data ikke kan leses under innloggingen, utelates den menigheten fra `userChurches`, og IDen står i `unavailableChurchIds`. Både det feltet og `incompleteChurchRoleLookup` (`true` når noen rolleoppslag mislyktes) vises bare når det er et problem.

Eksempelet er forkortet. Hver `church` har også `archivedDate`, adressefeltene og en `settings`-matrise med logoinnstillingene; hver gruppe har `tags`; hver tillatelse har `contentId`; og `apis` kan inkludere en `ReportingApi`-oppføring med en tom `permissions`-liste. En mislykket innlogging svarer `401` med `{ "errors": ["Login failed"] }`, og for mange mislykkede forsøk svarer `429`.

### Tofaktorinnlogging {#two-factor-sign-in}

Brukere kan slå på tofaktorinnlogging med autentiseringsapp (TOTP). For disse brukerne returnerer ikke en innlogging med `email` + `password`, `authGuid` eller SSO et token. I stedet svarer den med en utfordring:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

Utfordringstokenet gjelder i 5 minutter. Send det tilbake til samme endepunkt sammen med koden:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` kan være den nåværende 6-sifrede koden fra autentiseringsappen, eller en av brukerens ti engangs-reservekoder. En feil kode returnerer `Invalid code`, og gjentatte feil begrenses per konto. En innlogging med `jwt` utfordres aldri, slik at eksisterende økter fortsetter å fornyes. Innloggingsresponsen sier ikke om tofaktorinnlogging er slått på; en innlogget bruker leser det fra `GET /status` nedenfor.

Endepunktene nedenfor administrerer tofaktorinnlogging. De fire første gjelder den innloggede brukerens egen konto; tilbakestillingen er for serveradministratorer.

Basissti: `/membership/users/mfa`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | Innringerens egen status: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Starter (eller starter på nytt) oppsettet; returnerer `{ secret, otpauthUrl }` for QR-koden. Ingenting håndheves før `/enable` lykkes. 400 hvis tofaktorinnlogging allerede er på |
| POST | `/enable` | JWT | — | Body: `{ code }`, den nåværende koden fra autentiseringsappen for hemmeligheten fra `/setup`. Slår den på og returnerer `{ backupCodes }` én gang. 400 for feil kode (`Invalid code`) eller når ingen oppsett venter (`Start setup again`); 429 etter 10 feile koder i løpet av 15 minutter |
| POST | `/disable` | JWT | — | Body: `{ code }` (kode fra autentiseringsapp eller reservekode). Slår den av og returnerer `{ enabled: false }`. 400 `Invalid code`; 429 etter 10 feile koder i løpet av 15 minutter, et budsjett som deles med innloggingsutfordringen |
| POST | `/reset/:userId` | JWT | Server.Admin | Slår den av for en annen bruker ved å slette den brukerens tofaktorpost. Ingen kode fra den brukeren er nødvendig. Returnerer `{ enabled: false }` |

Hemmeligheter lagres kryptert, og reservekoder lagres som hasher. Aktivering, deaktivering og tilbakestilling skrives til revisjonsloggen.

### E-postkoder for innlogging

En bruker kan også logge inn med en 6-sifret kode som sendes til e-postadressen i stedet for passord. En kode gjelder i 10 minutter og kan bare brukes én gang. Serveren må ha utgående e-post konfigurert.

Basissti: `/membership/users`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | Send en innloggingskode på e-post. Body: `{ email }`. Svarer alltid `{ emailed: true }`, så responsen avslører ikke om adressen har en konto. En ny kode erstatter alle innlogging- eller tilbakestillingskoder for passord utstedt tidligere. 400 for ugyldig adresse eller når serveren ikke har e-post konfigurert; 429 etter 10 forespørsler for én adresse i løpet av 15 minutter (et budsjett som deles med `/forgot`) |
| POST | `/loginWithCode` | Public | — | Logg inn med koden. Body: `{ email, code, appName? }`. Returnerer samme respons som `POST /login`, eller `{ mfaRequired, mfaToken }`-utfordringen når brukeren har tofaktorinnlogging på. En feil, utløpt eller brukt kode returnerer 400 `Invalid or expired code`. Hver kode tillater 5 forsøk og kasseres deretter; 429 etter 10 mislykkede forsøk for én adresse i løpet av 15 minutter (et budsjett som deles med `/verifyCode`) |

En grense per IP-adresse på 50 telte forsøk i løpet av 15 minutter, som deles med de andre innloggingsendepunktene, gjelder også.

### Single Sign-On

Innlogging med Google og Microsoft kjører som en omdirigeringsflyt i nettleseren. En leverandør tilbys bare når serveren har en klient-ID og hemmelighet konfigurert for den.

Basissti: `/membership/users/sso`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | Lister de konfigurerte leverandørene, for eksempel `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Start innlogging: setter en `sso_state`-cookie som gjelder i 10 minutter, og omdirigerer (302) til leverandørens kontovelger. `returnUrl` er stedet nettleseren havner etterpå. Den må være en `https`-URL på `b1.church` eller et underdomene av den, en URL på nøyaktig `https://admin.freeplay.church` eller `https://lessons.church` (FreePlay Admin og Lessons.church; underdomener av disse godtas ikke), eller en opprinnelse eller vert serveren lister i `SSO_ALLOWED_ORIGINS`; `localhost` godtas bare på utviklingsservere. 400 for en ukjent eller ukonfigurert leverandør, eller en `returnUrl` som ikke er tillatt |
| GET | `/callback/:provider?code=&state=` | Public | — | Der leverandøren sender nettleseren tilbake; klienter kaller det ikke direkte. Sjekker den signerte `state` (gyldig i 10 minutter) mot cookien, verifiserer leverandørens ID-token, og krever en e-postadresse som leverandøren har verifisert, og finner deretter brukeren med den e-posten eller oppretter en. Omdirigerer (302) til `returnUrl` med resultatet i URL-fragmentet: `#jwt=` (et brukertoken som gjelder i 10 minutter; send det til `/membership/users/login` som `jwt`), `#mfaToken=` (tofaktorutfordringen, når brukeren har den på), eller `#loginError=` (en melding). 400 når `state` er ugyldig eller utløpt |

### Tokeninnhold

Et kirke-`jwt` koder:
- `id` — Bruker-ID (med `email`, `firstName` og `lastName`)
- `churchId` — Kirken tokenet er avgrenset til
- `personId` — Personpost for den kirken
- `permissions` — Brukerens tillatelser i den kirken, som én flat liste
- `groupIds`, `leaderGroupIds` og `membershipStatus` — Personens grupper, gruppene personen leder, og medlemsstatusen

### Valg av kirke

Brukere kan tilhøre flere kirker. Innloggingsresponsen har én `userChurches`-oppføring per kirke, hver med sine tillatelser og sitt eget `jwt`. For å bytte kirke sender klienten `jwt` fra den kirkens oppføring; den genererer ikke token selv.

En bruker med mange menigheter får raskere innlogging hvis klienten ber om én menighet om gangen. Legg til disse valgfrie feltene i body til `POST /membership/users/login` eller `POST /membership/users/loginWithCode`:

| Felt | Beskrivelse |
|-------|-------------|
| `churchMode` | `"selected"` laster bare tillatelser og tokens for `churchId` |
| `churchId` | Menigheten å logge inn i. Utelat det for å bare få listen, for en menighetsvelger |

Brukerens andre menigheter kommer tilbake med `deferred: true`, bare menighetens `id`, `name` og `subDomain`, en tom `apis`-liste og ingen `jwt`. Sjekk alltid `deferred` før du bruker en oppføring. Når brukeren velger en av disse menighetene, send `user.jwt` tilbake som `jwt` med `churchMode: "selected"` og menighetens `churchId`. Å be om en menighet brukeren ikke tilhører, legger aldri til brukeren i den.

Uten `churchMode` lastes alle menigheter som før.

## Brukerregistrering

### Registrer en ny bruker

```
POST /membership/users/register
```

**Autentisering:** Public

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Oppretter en bruker med et tilfeldig midlertidig passord og sender en 6-sifret bekreftelseskode på e-post som gjelder i 15 minutter. Klienten sender den koden til `POST /membership/users/verifyCode` for å få en `authGuid`, og setter deretter et passord med `setPasswordGuid` (se [Passordhåndtering](#password-management)). Responsen er den nye brukeren pluss `mailConfigured`. Når serveren ikke har e-post konfigurert, sendes ingen kode: responsen har `mailConfigured: false` og inneholder en `authGuid`, gyldig i 15 minutter, som kan brukes direkte. En adresse som allerede har en konto, returnerer 400 `user already exists`. Registrering gir aldri serveradministrator-tilgang; på en egenhostet server gir eieren den [fra verten](../../deployment/docker.md#grant-server-admin-access).

Ett valgfritt felt for bottfelle godtas: `fillMs`, hvor lenge skjemaet var åpent, i millisekunder. Hvis `fillMs` er et tall under 2000, opprettes ingen konto, men endepunktet returnerer likevel en vanlig `200`-respons, slik at bots ikke kan se at de ble avvist. Klienter som utelater feltet, registrerer seg som vanlig. Det finnes ikke noe honeypot-felt; en `website`-verdi ignoreres.

Registrering er begrenset til 20 forespørsler per IP-adresse per time. Flere forespørsler svarer `429`.

### Registrer en ny kirke

```
POST /membership/churches/add
```

**Autentisering:** JWT

Etter at du har registrert en bruker, kall dette endepunktet for å opprette en kirke og knytte brukeren til den.

### Sjekk om en e-post har en konto

Innloggings- og registreringsskjemaer kan spørre om en adresse allerede tilhører en bruker, før de velger hvilket steg som skal vises.

Basissti: `/membership/users`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | Body: `{ email }`. Returnerer `{ exists, peopleMatches }`: `exists` sier om en brukerkonto har den adressen, og `peopleMatches` er alltid en tom matrise. 400 for ugyldig adresse; 429 etter 60 kall fra én IP i løpet av 10 minutter |

## Passordhåndtering {#password-management}

| Metode | Sti | Autentisering | Beskrivelse |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | Send en e-post for tilbakestilling av passord. Body: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Sjekk den 6-sifrede koden fra en e-post om tilbakestilling av passord eller registrering (gyldig i 15 minutter). Body: `{ "email": "...", "code": "..." }`. Returnerer `{ "authGuid": "..." }`, gyldig i 15 minutter, som sendes videre til `setPasswordGuid`. Innloggingskoder godtas ikke her. 400 `invalid code` eller `code expired`; 429 `too many attempts` ved det sjette forsøket på én kode, som da kasseres; 429 etter 10 feile koder for én adresse i løpet av 15 minutter (et budsjett som deles med `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Sett et nytt passord ved hjelp av en auth-GUID. GUID-en kommer fra `verifyCode` (etter en kode for tilbakestilling eller registrering), fra responsen på `register` når serveren ikke har e-post konfigurert, eller fra lenken i en invitasjons-e-post. Body: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` må være minst 6 tegn (ellers 400). Returnerer `{ "success": true, "email": "..." }` og fjerner GUID-en, eller `{ "success": false }` (fortsatt 200) når GUID-en er ukjent eller utløpt |
| POST | `/membership/users/updatePassword` | JWT | Endre den innloggede brukerens passord. Body: `{ "currentPassword": "...", "newPassword": "..." }`. Begge er påkrevd, og `newPassword` må være minst 6 tegn (ellers 400). Et feil `currentPassword` returnerer 401 `Incorrect password` |

## Tillatelsesmodell

Tillatelser er organisert etter modul og tilordnes brukere gjennom roller. Hver tillatelse har en **innholdstype** og en **handling**.

### Tillatelsesreferanse

| Visningsseksjon | Innholdstype | Handling | Beskrivelse |
|----------------|--------------|--------|-------------|
| **Oppmøte** | Attendance | Checkin | Sjekk inn medlemmer ved gudstjenester |
| | Attendance | Edit | Rediger oppmøteregistreringer |
| | Services | Edit | Administrer gudstjenester og gudstjenestetider |
| | Attendance | View | Se oppmøteregistreringer |
| | Attendance | View Summary | Se oppmøteoppsummeringer og rapporter |
| **Gaver** | Donations | Edit | Opprett og rediger giveregistreringer |
| | Donations | Enter | Legg til eller endre gaver i batcher som fortsatt er åpne; betalinger via betalingsløsning krever bare Edit |
| | Settings | Edit | Rediger innstillinger for gaver/betaling |
| | Donations | View Summary | Se oppsummeringsrapporter for gaver |
| | Donations | View | Se enkeltregistreringer av gaver |
| **Personer og grupper** | Forms | Admin | Full administrasjon av skjemaer |
| | Forms | Edit | Rediger skjemadefinisjoner |
| | Plans | Edit | Rediger tjenesteplaner |
| | Group Members | Edit | Legg til/fjern gruppemedlemmer |
| | Groups | Edit | Opprett og rediger grupper |
| | Households | Edit | Rediger husstandstilordninger |
| | People | Edit | Rediger alle personposter |
| | People | Edit Self | Rediger bare din egen personpost |
| | Roles | Edit | Administrer roller og brukertilordninger |
| | Group Members | View | Se gruppemedlemslister |
| | People | View Members | Se bare medlemmer (ikke besøkende) |
| | People | View Names | Se bare navn; personsøk returnerer den grunnleggende modellen |
| | People | View | Se alle personer |
| | People | View Confidential Notes | Se konfidensielle notater om en person |
| | Roles | View | Se roller og tilordninger |
| | Settings | Edit | Rediger kirkeinnstillinger |
| **Innhold** | Content | Edit | Rediger sider, seksjoner, elementer |
| | Settings | Edit | Rediger innholdsinnstillinger |
| | StreamingServices | Edit | Administrer konfigurasjon av direktesending |
| | Chat | Host | Vær vert for/moderer chatøkter |
| | Registrations | View | Se arrangementspåmeldinger og tilhørende betalinger |
| | Registrations | Edit | Administrer arrangementspåmeldinger: typer, valg, kuponger, betalinger og refusjoner |
| | Calendars | Admin | Løs kalenderkonflikter og godkjenninger; godtas i stedet for Content Edit på arrangementsendepunkter |
| **Meldinger** | Texting | Send | Send SMS-meldinger |
| | Messaging | Admin | Administrasjon av meldinger: leveringslogger, og andres enheter og varsler |
| **Oppgaver** | Tasks | View | Se arbeidsflyter og kort |
| | Tasks | Edit | Rediger alle kort og oppgaver |
| | Tasks | Admin | Administrer arbeidsflyter og automatiseringer |
| **Leksjoner** | Schedules | Edit | Rediger leksjonsplaner (Lessons API) |
| | Content | Edit | Rediger innhold (Lessons API) |

### Slik sjekkes tillatelser

Hver behandler sjekker sine egne tillatelser. `actionWrapper` sender innringeren til behandleren som `au`, og behandleren kaller `au.checkAccess()` med tillatelsen den trenger:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Krev en bestemt tillatelse
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...lagre campusene, avgrenset til au.churchId
  });
}
```

Det finnes ikke noe generisk CRUD-lag: hver behandler kaller `checkAccess` for tillatelsen den trenger, og endepunkttabellene viser den tillatelsen i kolonnen Tillatelse (`—` når en rute ikke krever en bestemt tillatelse). `checkAccess` returnerer bare `true` når innringerens token har den innholdstypen og handlingen; en mislykket sjekk svarer vanligvis `401` med en tom JSON-body.

### Serveradministrator {#server-admin}

Tillatelsen `Server.Admin` gir full tilgang på tvers av alle menigheter. Den kommer fra medlemskap i serveradministratorrollen. På en egenhostet server gir eieren den [fra verten](../../deployment/docker.md#grant-server-admin-access).

## Verktøy for serveradministrator

Støtteendepunkter for å undersøke en brukerkonto og logge inn som den brukeren. Begge svarer 401 med mindre innringeren har `Server.Admin`. Brukersøket (`GET /membership/users/search`) står under [Membership: Users](./membership.md#users), og tilbakestillingen av tofaktor står under [Tofaktorinnlogging](#two-factor-sign-in).

Basissti: `/membership/users`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Kontosammendrag for en hvilken som helst bruker: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Hver kirke er `{ id, name, subDomain, viaMembership, viaRoles }`, der de to flaggene sier om brukeren er koblet til den via en bruker-kirke-post, via en rolle, eller begge. 404 hvis brukeren ikke finnes |
| GET | `/:id/impersonate` | JWT | Server.Admin | Returnerer `{ jwt }`, et brukertoken for målbrukeren. Det gjelder i 2 timer og kan ikke fornyes når det er utløpt. Send det til `/login` som `jwt` for å få målbrukerens innloggingsrespons. Hvert kall skrives til revisjonsloggen med administratorens bruker-ID og IP-adresse. 404 hvis brukeren ikke finnes |

## OAuth 2.0

API-et støtter OAuth 2.0 for integrasjoner fra tredjepart. To granttyper er tilgjengelige.

### Autorisasjonskodeflyt

1. **Autoriser:** `POST /membership/oauth/authorize` (krever JWT)
   - Body: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, bare `S256`) kreves for offentlige klienter uten hemmelighet
   - Returnerer: `{ "code": "...", "state": "..." }`

2. **Bytt kode mot token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Send `code_verifier` når autoriseringssteget brukte en `code_challenge`; offentlige klienter utelater `client_secret`. JSON- eller skjemakodede body-formater godtas
   - Returnerer: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Forny token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Tilgangstokener utløper etter **7 dager** som standard (`expires_in` er `604800` sekunder). Et selvdrevet API kan endre dette med miljøvariabelen `OAUTH_ACCESS_TOKEN_SECONDS`. Oppdateringstokener utløper etter **90 dager**. Se [Tilkoblede apper](../connected-apps.md#refresh-token) for hvordan oppdateringstokener roteres.

### Enhetskodeflyt (RFC 8628)

For enheter uten nettleser (TV-apper, kiosker):

1. **Be om enhetskode:** `POST /membership/oauth/device/authorize` (Public)
   - Body: `{ "client_id": "...", "scope": "..." }`
   - Returnerer: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` er 6 bokstaver og siffer uten bindestrek. `verification_uri` er serverens B1Admin-adresse etterfulgt av `/device`, og `verification_uri_complete` er den samme adressen med koden allerede utfylt

2. **Brukeren skriver inn koden** på verifiseringsadressen og godkjenner eller avslår

3. **Spør etter token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Returnerer `authorization_pending` til den er godkjent, og returnerer deretter tilgangstokenet

### Autorisasjons- og token-endepunkter

Endepunktene flytene over bruker. Feil besvares med status 400 og en OAuth-lignende body, for eksempel `{ "error": "invalid_grant" }`.

Basissti: `/membership/oauth`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | Utsteder en autorisasjonskode for den innloggede brukeren og kirken i JWT-en. Body: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` må samsvare nøyaktig med en som er registrert for klienten, `response_type` må være `code`, og en klient uten hemmelighet må sende en `S256`-`code_challenge`. Returnerer `{ code, state }`; koden virker én gang og utløper etter 10 minutter. 400 med `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` eller `access_denied` (innringeren har ingen bruker-kirke-post for den kirken) |
| POST | `/token` | Public | — | Bytt en grant mot tokener. Body (JSON eller skjemakodet) inneholder `client_id` og en `grant_type` på `authorization_code` (med `code`, pluss `code_verifier` når koden ble utstedt med en utfordring), `refresh_token` (med `refresh_token`), eller `urn:ietf:params:oauth:grant-type:device_code` (med `device_code`). En klient som har en hemmelighet må også sende `client_secret`, unntatt ved device-grant. Returnerer `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, pluss `plan_type_id` når en ble valgt ved enhetsgodkjenning. 400 med `invalid_client`, `invalid_request`, `invalid_grant` eller `unsupported_grant_type`; ved device-grant betyr `authorization_pending` at man fortsetter å spørre, og `expired_token` eller `access_denied` avslutter flyten |
| POST | `/device/authorize` | Public | — | Start enhetsflyten. Body: `{ client_id, scope? }`; `scope` har standardverdien `content offline_access`. Returnerer `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`: en 6-tegns `user_code`, `expires_in` på 900 sekunder, og et spørreintervall (`interval`) på 5 sekunder. 400 `invalid_request` uten `client_id`; 400 `invalid_client` for en ukjent eller selvregistrert klient |

### Administrasjon av OAuth-klienter

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | List alle OAuth-klienter |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Hent klient etter ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Hent klient etter klient-ID (hemmelighet skjult) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Opprett eller oppdater en klient |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Slett en klient |
| POST | `/membership/oauth/register` | Public | — | Dynamisk klientregistrering (RFC 7591) for offentlige klienter, for eksempel MCP-tilkoblinger. Se [Tilkoblede apper](../connected-apps.md#dynamic-client-registration) |

### Endepunkter for godkjenning av enheter

| Metode | Sti | Autentisering | Beskrivelse |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Hent info om ventende enhetskode for godkjenningsgrensesnittet |
| POST | `/membership/oauth/device/approve` | JWT | Godkjenn en enhetsautorisasjon. Body: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Avslå en enhetsautorisasjon. Body: `{ "user_code": "..." }` |

### Tilkoblede apper

Appene en bruker har autorisert, slik de vises i B1Admin under **Settings → Developer → Connected Apps**. Se [Tilkoblede apper og OAuth](../connected-apps.md#connected-apps-user-facing) for begrepene.

Basissti: `/membership/oauth`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | List innringerens egne aktive tilkoblinger i gjeldende kirke: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Utløpte tokener utelates, og det samme gjelder roterte tokener som bare beholdes i karensperioden for oppdatering |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Opphev én av innringerens egne tilkoblinger etter token-ID. Sletter det lagrede tokenet og eventuelle roterte forgjengere som fortsatt er i karensperioden for oppdatering, slik at oppdateringstokenet ikke lenger kan brukes. 404 hvis ID-en er ukjent; 403 hvis tokenet ikke er innringerens eget i gjeldende kirke |

## Leverandørrelé

En TV-app kan ikke motta en OAuth-omdirigering, så API-et videresender innlogging til eksterne innholdsleverandører (skytjenester for filer, læreplanbiblioteker) på dens vegne. Enheten oppretter en reléøkt, sender brukeren til leverandørens innloggingsside med øktens `redirectUri` som omdirigerings-URI og øktkoden som `state`, og spør deretter til leverandøren har kalt tilbake. Ingen av disse rutene tar en B1-innlogging: øktkoden, PKCE-verifikatoren eller leverandørens eget token er legitimasjonen. En økt varer i 15 minutter.

Basissti: `/membership/oauth/relay`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | Opprett en reléøkt. Body: `{ provider, codeChallenge? }`: `provider` er innholdsleverandørens ID, og `codeChallenge` er en PKCE S256-utfordring, som trengs hvis enheten skal kalle `/exchange`. Returnerer `{ sessionCode, redirectUri, expiresIn, interval }`: en 8-tegns kode, callback-URL-en som skal gis til leverandøren, 900 sekunder, og et spørreintervall på 5 sekunder. 400 `invalid_request` hvis `provider` mangler eller utfordringen er ugyldig |
| GET | `/sessions/:sessionCode` | Public | — | Spør om økten. Returnerer `{ status, expiresIn }` mens den venter. Etter at leverandøren har kalt tilbake, returnerer den `{ status: "completed", authCode }` én gang og sletter økten; enheten bytter så koden med leverandøren selv. 404 hvis koden er ukjent eller utløpt |
| GET | `/callback?code=&state=` | Public | — | Omdirigeringsmålet leverandøren sender brukerens nettleser til, med `state` satt til øktkoden. Lagrer autorisasjonskoden på den ventende økten og viser en HTML-bekreftelsesside. En `error` fra leverandøren, en manglende parameter, eller en økt som er utløpt eller allerede fullført, viser i stedet en HTML-feilside |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Spør og bytt i ett kall, for leverandørene som serveren har klienthemmeligheten til (`onedrive`, `googledrive`). Body: `{ codeVerifier }`, som må samsvare med `codeChallenge` økten ble opprettet med. Returnerer `{ status, expiresIn }` mens den venter. Når leverandøren har kalt tilbake, sletter den økten, bytter koden med leverandøren, og returnerer `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 for ukjent eller utløpt økt; 400 `unsupported_provider`, `invalid_request` (ugyldig verifikator, eller en økt opprettet uten utfordring), eller `invalid_grant` (verifikatoren samsvarer ikke, eller leverandøren avviste koden); 500 hvis leverandørens hemmelighet ikke er konfigurert |
| POST | `/refresh` | Public | — | Forny leverandørtokener for `onedrive` eller `googledrive`. Body: `{ provider, refreshToken }`. Returnerer `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`; når leverandøren ikke utsteder et nytt oppdateringstoken, returneres det som ble sendt inn. 400 `unsupported_provider`, `invalid_request` eller `invalid_grant`; 500 hvis leverandørens hemmelighet ikke er konfigurert |
| POST | `/gocurriculum/catalog` | Public | — | Last en privat katalog for en Go Curriculum-gruppe. Body: `{ groupId, accessToken }`, der `accessToken` er brukerens Go Curriculum-token; det verifiseres hos leverandøren før noe returneres. 400 `invalid_request` hvis noen av feltene mangler; 404 `not_found` for en ugyldig innlogging eller en ukjent gruppe; 429 `too_many_requests` etter 300 kall fra én IP i løpet av en time |

## API-nøkler

Endepunkter for å administrere en kirkes API-nøkler (`cak_`-bearertokener). Se [API-nøkler](../api-keys.md) for nøkkelformatet, katalogen over omfang og hvordan en nøkkel brukes.

Basissti: `/membership/apiKeys`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | List kirkens nøkler, nyeste først. Nøkler for innsjekkingsstasjoner er utelatt. Den lagrede hashen returneres aldri; hver oppføring har `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` og `createdAt`, pluss `churchId`, `personId` og `userId` nøkkelen er knyttet til |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: alle omfangsnavn en nøkkel kan få |
| POST | `/` | JWT | Settings.Edit | Opprett en nøkkel knyttet til innringerens bruker, person og kirke. Body: `{ name, scopes, expiresAt? }` (ett objekt, ikke en matrise). `scopes` er en matrise eller en streng med mellomrom eller komma som skilletegn; hvis den er tom, får nøkkelen innringerens fulle tillatelser. Responsen er nøkkelposten pluss `key`, den rå verdien `cak_<prefix>.<secret>`, som bare returneres denne ene gangen. 400 for et ukjent omfangsnavn; 403 når legitimasjonen som gjør forespørselen selv er begrenset, og den nye nøkkelen ville gi mer tilgang enn den |
| GET | `/stations` | JWT | Settings.Edit | Kirkens innsjekkingsstasjoner: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Registrer en innsjekkingsstasjon, eller gi nytt navn til eller endre en ved å sende dens `id`. Body: `{ id?, name, mode }`. Responsen for en ny stasjon inkluderer `key` (`b1s_<prefix>.<secret>`), som bare returneres denne ene gangen. 400 for et manglende eller for langt navn (60 tegn) eller en ukjent modus; 403 når innringerens legitimasjon er begrenset av omfang |
| GET | `/station` | Stasjonsnøkkel | — | Stasjonen nøkkelen tilhører: `{ id, name, mode, churchId }`. 403 for enhver annen legitimasjon |
| DELETE | `/:id` | JWT | Settings.Edit | Slett en av kirkens nøkler. Returnerer `{}` enten ID-en samsvarte med en nøkkel eller ikke |

### Ruter som krever en ekte innlogging {#session-only-routes}

Noen kontoruter aksepterer bare et token fra en vanlig B1-innlogging. En API-nøkkel eller et OAuth-tilgangstoken får `403` med `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, uansett omfang. Det gjelder: endring av visningsnavn, e-post eller passord; sletting eller etterligning av en konto; oppsett, avslåing eller tilbakestilling av tofaktorbekreftelse; valg eller etterligning av en kirke; og godkjenning av en OAuth-app eller -enhet. Et OAuth-token kan heller ikke byttes mot et innloggingstoken.

## Offentlige vs. autentiserte endepunkter

API-ets innpakningsfunksjoner avgjør autentiseringskravene:

- **`actionWrapper`** (og varianten `actionWrapperAuth`) — For ruter som forventer et JWT. Det autentiserte brukerobjektet (`au`) er tilgjengelig med `churchId`, `id` og tillatelsessjekker.
- **`actionWrapperAnon`** — Ingen autentisering kreves. Brukes til innlogging, registrering, offentlige innholdsoppslag og webhook-mottakere.

I endepunkttabellene i denne dokumentasjonen angis disse henholdsvis som **JWT** og **Public** i kolonnen Autentisering.

## Relaterte sider

- [API-nøkler](../api-keys.md) — Nøkkelformat, omfang og bruk av en nøkkel
- [Tilkoblede apper og OAuth](../connected-apps.md) — OAuth-klienter, grant-flyter, oppdateringstokener og tilbakekalling av tilgang
- [MCP-server](../mcp.md) — OAuth-oppdagelse og innlogging for MCP-klienter
- [Modulstruktur](../module-structure.md) — Hvordan kontrollere, repositorier og modeller er organisert
- [Lokalt oppsett](../local-setup.md) — Kjør API-et lokalt for utvikling
