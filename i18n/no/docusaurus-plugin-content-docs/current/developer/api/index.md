---
title: "API"
description: "Forklarer ChurchApps-APIets modulære monolittdesign, de seks datamodulene, teknologistakken, portene og Lambda-funksjonene, med lenker til oppsett-, database-, autentiserings- og endepunktdokumentasjon for utviklere."
---

# API

<div class="article-intro">

ChurchApps-API-et er en **modulær monolitt** -- en enkelt kodebase som betjener seks datamoduler, der hver har sine egne tabeller. Denne arkitekturen gir de organisatoriske fordelene med mikrotjenester (tydelige grenser, eget eierskap til data) med den operasjonelle enkelheten til én enkelt utrulling.

</div>

## Moduler

| Modul | Formål |
|--------|---------|
| **Medlemskap** | Personer, grupper, husstander, tillatelser |
| **Oppmøte** | Tjenester, økter, innsjekkingsregistreringer |
| **Innhold** | Sider, seksjoner, elementer, strømming |
| **Giving** | Gaver, fond, betalingsbehandling |
| **Meldinger** | Samtaler, varsler, e-post |
| **Oppgaver** | Oppgaver, planer, tildelinger |

## Teknologistakk

- **Kjøretid:** Node.js 24.x med TypeScript (ES-moduler)
- **Rammeverk:** Express
- **Avhengighetsinjeksjon:** Inversify (dekoratørbasert ruting)
- **Database:** SQLite -- én fil per menighet, pluss en felles katalogdatabase (se [Database](./database.md))
- **Autentisering:** JWT-basert autentisering via `CustomAuthProvider`
- **Utrulling:** AWS Lambda via en CloudFormation-mal (`deploy/template.json`)

## Porter

| Protokoll | Port | Beskrivelse |
|----------|------|-------------|
| HTTP | `8084` | Hoved-REST-API |
| WebSocket | `8084` | Sanntids-socket-tilkoblinger, på samme port som HTTP |

## Lambda-funksjoner

Når API-et rulles ut til AWS, kjører det som ni Lambda-funksjoner:

- **`web`** -- Håndterer alle HTTP-forespørsler
- **`mcpAuthorizer`** -- Sjekker tokenet på `/mcp`-forespørsler
- **`socket`** -- Administrerer WebSocket-tilkoblinger
- **`timer15Min`** -- Kjører hvert 30. minutt for e-postvarsler (navnet er historisk)
- **`timerMidnight`** -- Kjører daglig for sammendragsepost og vedlikeholdsoppgaver
- **`timerScheduledTasks`** -- Kjører daglig for forfalne automatiseringer og forfalt arbeidsflytbehandling
- **`timerWebhooks`** -- Kjører hvert minutt for å levere køede utgående webhooks
- **`migrate`** -- Bekrefter at SQLite-katalogen er konfigurert
- **`sesFeedback`** -- Håndterer e-postbounce- og klagevarsler

## Delte biblioteker

API-et er avhengig av to delte ChurchApps-pakker:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Grunnleggende verktøy (DateHelper, ApiHelper osv.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Express-serververktøy, inkludert autentisering, databasehjelpere og AWS-integrasjoner

:::info
API-et bruker ES-moduler (`"type": "module"` i `package.json`). Sørg for at importene dine bruker ES-modulsyntaks.
:::

## I denne delen

- **[Lokalt oppsett](./local-setup.md)** -- Klon, konfigurer og kjør API-et lokalt
- **[Database](./database.md)** -- Den felles katalogen, én fil per menighet, skjemaendringer og datatilgangsmønstre
- **[Modulstruktur](./module-structure.md)** -- Kontrollere, repositorier, modeller og autentisering
- **[API-nøkler](./api-keys.md)** -- Personlige tilgangstokener for skript og koblinger
- **[Tilkoblede apper (OAuth)](./connected-apps.md)** -- Flerleietakers OAuth-flyt for tredjepartsapper
- **[Webhooks](./webhooks.md)** -- Send hendelsesvarsler til eksterne systemer
- **[MCP-server](./mcp.md)** -- Model Context Protocol-endepunkt som gjør API-et tilgjengelig for KI-assistenter
- **[Egendefinerte personfelt](./custom-fields.md)** -- Feltdefinisjoner, hver persons verdier, og filtrering av personer og lister etter dem
- **[Endepunktreferanse](./endpoints/index.md)** -- Fullstendig REST API-dokumentasjon for alle moduler
