---
title: "Serveradministrasjon"
description: "Kun for Server.Admin-brukere: tilbakestill tofaktorinnlogging, utgi deg for å være en konto, moderer Commons og godkjenn kirkens e-post i B1 Admin."
---

# Serveradministrasjon

<div class="article-intro">

Funksjoner for serveradministrasjon i ChurchApps er bare tilgjengelige for brukere med tillatelsen **Server.Admin**. Disse verktøyene brukes til plattformdrift, support og feilsøking på tvers av alle kirker i systemet.

</div>

:::warning Begrenset tilgang
Funksjonene på denne siden krever tillatelsen **Server.Admin** og er ikke tilgjengelige for vanlige kirkeadministratorer. De er laget kun for plattformoperatører og supportpersonell.
:::

## Åpne serveradministrasjon

Brukere med tillatelsen Server.Admin kan åpne serveradministrasjonspanelet fra B1 Admin:

1. Logg inn på [admin.b1.church](https://admin.b1.church)
2. Åpne [hurtigmenyen](../b1-admin/introduction.md#getting-around-with-the-jump-menu), utvid **Innstillinger**, og klikk **Server Admin**. (Du kan også gå direkte til `admin.b1.church/admin`.)
3. Panelet for serveradministrasjon lister seksjonene sine nedover venstre side i tre grupper: **Katalog** (Kirker, Brukere, Utgi deg for en bruker), **Drift** (I dag, Bakgrunnsjobber, Commons, Scorecard) og **System** (Oversettelsesoppslag, Serverhelse, Databasemigreringer)

## I dag {#today}

Seksjonen **I dag** viser hva som må håndteres av en person nå. Så langt er én av de seks boksene i bruk: **Scheduled jobs**. De andre sier **Not watched yet**.

**Scheduled jobs** viser **All ran on time**, eller hvor mange jobber som trenger oppmerksomhet. Jobber som har stoppet eller fortsetter å feile, listes under boksene, hver med hvor den kjører (**AWS** eller **GitHub**) og sist vellykkede kjøring. Hvis selve sjekken mislykkes, sier boksen **Couldn't check** eller **Couldn't check GitHub**, slik at en mislykket sjekk aldri ser ut som gode nyheter. Siden oppdateres hvert 5. minutt.

GitHub-jobbene sjekkes bare på ChurchApps' produksjonsserver, som også sender e-post til support én gang når en av dem slutter å lykkes. Dataene kommer fra [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Tilbakestille tofaktorinnlogging

Hvis en bruker har [tofaktorinnlogging](../b1-admin/profile/managing-profile.md#two-factor-sign-in) slått på og har mistet både telefonen og reservekodene, kan en serveradministrator slå den av:

1. Åpne seksjonen **Brukere** i panelet for serveradministrasjon og finn brukeren.
2. Brukere med tofaktorinnlogging viser en merkelapp **Two-factor on**. Klikk **Reset 2FA** ved siden av den.
3. Bekreft spørsmålet. Gjør dette bare etter at du har bekreftet hvem du snakker med.

Brukeren kan deretter logge inn med bare passordet sitt og sette opp tofaktorinnlogging igjen fra profilen sin. Tilbakestillinger føres i revisjonsloggen som `mfa_reset`. Endepunktet er `POST /membership/users/mfa/reset/:userId` og krever Server.Admin.

## Utgi deg for en bruker

Funksjonen for å utgi seg for en bruker lar serveradministratorer logge inn som en annen bruker i støtte- og feilsøkingsøyemed. Dette er nyttig når man undersøker problemer brukeren har meldt, eller hjelper kirker med å konfigurere systemene sine.

### Slik utgir du deg for en bruker

1. Åpne seksjonen **Utgi deg for en bruker** i panelet for serveradministrasjon
2. Skriv inn brukerens navn eller e-postadresse i søkefeltet
3. Klikk **Search** eller trykk Enter
4. Klikk på brukeren du vil utgi deg for i søkeresultatene
5. Bekreft at du vil utgi deg for brukeren i dialogen som vises
6. Du blir logget inn som den brukeren og sendt videre til kontoen deres

### Viktige merknader

- Å utgi seg for en bruker oppretter en ny økt med målbrukerens tillatelser og kirketilgang
- Din opprinnelige administratorøkt avsluttes når du utgir deg for en annen bruker
- Alle handlinger utført mens du er utgitt for en bruker, føres i revisjonssporet
- For å gå tilbake til administratorkontoen din, logg ut og logg inn igjen med påloggingsopplysningene dine
- Bruk bare utgivelse når det er nødvendig for støtte, og informer alltid brukere når du får tilgang til kontoene deres i støtteøyemed

### API-endepunkt

Funksjonen for å utgi seg for en bruker støttes av endepunktet `/users/:userId/impersonate` i Membership-API-et. Se [Membership-endepunkter](/docs/developer/api/endpoints/membership#users) for tekniske detaljer.

### Sikkerhetshensyn

- Å utgi seg for en bruker krever tillatelsen Server.Admin — denne tillatelsen bør deles ut sparsomt og bare til betrodde plattformoperatører
- Alle hendelser med utgivelse føres med administratorens bruker-ID og målbrukerens bruker-ID
- Kirker varsles ikke når utgivelse skjer, så etabler klare retningslinjer for når og hvordan funksjonen skal brukes
- Vurder å dokumentere hendelser med utgivelse i ditt system for støttesaker, for ansvarlighetens skyld

## Commons-moderering

Commons er den felles moderasjonskøen for brukerinnsendt innhold på tvers av produkter — WorshipCommons-sanger, Lessons.church-leksjoner, FreeShow-maler og maler for nettstedsbyggeren i B1 flyter alle gjennom samme kø i stedet for separate gjennomgangsverktøy per produkt.

### Åpne Commons

1. Velg **Commons** i den venstre listen i panelet for serveradministrasjon.
2. Du ser tre underfaner: **Queue**, **Reports** og **Assets**.

En begrenset rolle for **musikkredigerer** kan også se køfanen, men den er blokkert fra å godkjenne innsendinger som endrer en sangs rettigheter eller lisensiering.

### Kø

Køen lister alle ventende innsendinger på tvers av alle produkter, og kan filtreres etter produkt og ressurstype. Hver rad viser om innsendingen er en ny ressurs, en endring fra den opprinnelige forfatteren, eller en endring fra en tredjepart, sammen med innsenderens godkjenningshistorikk og hvor lenge innsendingen har ventet (markert når den passerer 72 timer).

Klikk **Review** for å åpne en skuff med diff-visning på feltnivå, forhåndsvisning av filer og en innebygd skrivebeskyttet forhåndsvisning av elementet. Bruk hurtigtastene **a**/**r** for å godkjenne eller avvise, og **j**/**k** for å gå til neste eller forrige innsending uten å forlate skuffen. Å avvise krever at du velger en grunn (for eksempel kvalitet, duplikat, lisensiering, ccli, ai eller off-topic) og et notat.

### Rapporter

Fanen Reports håndterer opphavsrettsrapporter og rapporter om retningslinjer/kvalitet som er sendt inn mot allerede publiserte ressurser. De er delt i separate køer for Copyright og Policy & Other, pluss en historikk over løste rapporter. Ta en rapport for å begynne å jobbe med den, og løs den deretter med en løsning (upheld, dismissed eller duplicate) og en handling (none, unpublish eller remove).

### Ressurser

Fanen Assets er en søkbar nettleser over publisert innhold, med handlinger for å **Feature** en ressurs (fremhever den på produktets hjemmeside), **Unpublish**/**Republish** den, eller **Remove** den (med en grunn knyttet til opphavsrett eller retningslinjer).

For sanger spesielt er dette også stedet der en sang blir **Sunday-ready**, merket som kirker ser på den i B1 Admins sangsøk: en gjennomgåer åpner ressursen og merker hver publiserte toneart som **Listened** når de har lyttet gjennom den og bekreftet at notene, akkordene og lysbildene er til stede. En sang blir først Sunday-ready når alle tonearter er avkrysset.

:::info
Commons-moderering er kun for personalet — enkeltkirker ser aldri denne køen. Det ene stedet B1 Admin for en enkelt kirke berører Commons-data, er seksjonen «WorshipCommons — gratis» i [sangsøket](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), som bare viser publiserte sanger.
:::

### Forfattere {#writers}

Fanen Writers kobler en sangskrivers ChurchApps-konto til vedkommendes WorshipCommons-forfattersside. Søk etter forfatteren, og klikk deretter **Link account** og velg kontoen, eller **Unlink** for å fjerne koblingen. Den koblede kontoen kan redigere forfatterens side med biografi, lenker og støttelenker. Bruk dette for medforfattere: en som ennå ikke har en forfatterpost, kan kobles ved sitt fulle kreditteringsnavn.

Se siden [Content Commons-arkitektur](/docs/developer/architecture/commons) for den underliggende datamodellen og livssyklusen for innsendinger.

## Godkjenning av gruppe-e-post

Kirker kan ikke sende kirkeskrevet e-post (gruppe-e-post, oppfølginger fra skjemaer, arbeidsflyt-e-poster og kontoinvitasjoner) før en serveradministrator har godkjent dem. Dette hindrer kirker som er registrert av roboter i å bruke den felles ChurchApps-avsenderadressen til spam.

1. Velg **Churches** i den venstre listen i panelet for serveradministrasjon.
2. Hver kirke viser en merkelapp **Group Email**: **Approved** (grønn) eller **Not approved** (kun kontur).
3. Klikk på merkelappen og bekreft for å godkjenne kirken, eller for å trekke tilbake en godkjenning.

Kirkens personale ber om godkjenning med knappen **Request review** i B1 Admins dialog Send Email. Forespørselen sendes på e-post til supportadressen og lister kirkens navn, ID, registreringsdato, sted og hvem som ba om det. En kirke kan sende én forespørsel per uke. Se [Grenser for kirkeskrevet e-post](/docs/developer/architecture/notifications#church-authored-email-limits) for den daglige kvoten og den automatiske pausen ved returnerte e-poster og klager.

## Scorecard {#scorecard}

Seksjonen **Scorecard** erstattet Usage Trends. Den har en rad for hver av de siste 12 fulle månedene:

- **Signed In** -- menigheter der noen logget inn i B1 Admin, B1, Lessons.church eller FreePlay, med et antall for hvert produkt. FreePlay-TV-er teller også med.
- **FreeShow** -- et anslag, fordi FreeShow ikke har innlogging: datamaskiner som åpnet det den måneden, fra Google Analytics, delt på 3.
- **Active Churches** -- menigheter som er innlogget, pluss FreeShow-anslaget.
- **Countries** -- hvor de innloggede menighetene er.
- **New That Stayed** -- av menighetene som registrerte seg den måneden, hvor mange som logget inn på 5 eller flere dager i de første 90. Den er tom til alle har fått sine 90 dager.
- **Cost Per Church** og **Equivalent Per Church** -- hva hver aktiv menighet koster å betjene, ved siden av hva en gjennomsnittlig menighet ville betalt for lignende verktøy.

Pek på et understreket tall for å se hvordan det ble beregnet. **What the numbers mean**, under tabellen, forklarer hver kolonne. Kolonnene som avhenger av FreeShow, forblir tomme til Google Analytics er koblet til serveren.

## Rapport over nye kirker {#new-churches-report}

For å se hvor mange nye kirker som fortsetter å bruke B1, åpne `/admin/report/newChurches` i B1 Admin. Det finnes ingen menypost for den. Velg en **Start Date** og en **Application**, så viser rapporten, for hver måned:

- hvor mange kirker som meldte seg på
- hvor mange som kom tilbake en annen dag
- hvor mange som logget inn på 5 eller flere dager
- hvor mange som logget inn i en senere måned

Den siste måneden ser alltid lav ut, fordi disse kirkene har hatt lite tid til å komme tilbake.

## Databasemigreringer {#database-migrations}

Fanen **Database Migrations** har ikke lenger noe å administrere. API-et lagrer data i SQLite-filer og oppgraderer dem selv (se [Skjemaendringer](/docs/developer/api/database#schema-changes)). Fanen viser bare notatet «SQLite databases are upgraded automatically when the server opens them. No manual migration is required.»

`GET /membership/serverHealth/migrations` svarer fortsatt, med `storage: "sqlite"` og en tom `modules`-liste. Rutene som kjørte, oppdaget eller registrerte migreringer, er fjernet.

## Delegering av Server Admin-tilgang til tilkoblede apper {#oauth-delegation}

Apper som er koblet til via OAuth (for eksempel [Claude-konnektoren](/docs/b1-admin/integrations/claude)) får aldri **Server.Admin**-tillatelsen din som standard. Når en serveradministrator kobler til en selvregistrert app, legger samtykkesiden i B1 Admin til avkrysningsboksen **Grant full server admin access**. Å krysse den av gir appen alle tillatelsene dine i kirken pluss serveromfattende administratorrettigheter, inkludert endringer som påvirker andre kirker. Tilgangstokenene varer høyst 15 minutter, og fornyelse feiler så snart du mister **Server.Admin**. Aktiver det bare for en app du stoler på. Se [Server Admin-delegering](/docs/developer/api/connected-apps#server-admin-delegation) for fullstendige regler.

## Relaterte sider

- [Autentisering og tillatelser](/docs/developer/api/endpoints/authentication) — tillatelsesmodell og JWT-autentisering
- [Membership-endepunkter](/docs/developer/api/endpoints/membership) — API for administrasjon av brukere og kirker
- [Revisjonslogg](/docs/b1-admin/reports/audit-log) — se aktivitetslogger for en kirke
- [Content Commons-arkitektur](/docs/developer/architecture/commons) — delt ressursmodell og livssyklus for moderering
