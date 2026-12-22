---
title: "Distribusjon av API-er"
description: "Distribuer ChurchApps API-et til AWS Lambda med CloudFormation, og dekk demo- og prod-arbeidsflytene, forhåndsvisning av endringssett, tilbakerullinger, oppgraderinger av databaseskjema og SSM-konfigurasjon."
---

# Distribusjon av API-er

<div class="article-intro">

ChurchApps-API-er distribueres som AWS Lambda-funksjoner av en CloudFormation-mal og et distribusjonsskript i Api-repoet (`deploy/template.json` og `deploy/deploy.mjs`). Denne siden dekker distribusjonsarbeidsflytene, forhåndsvisninger og tilbakerullinger, infrastrukturendringer, og konfigurasjon for demo- og produksjonsmiljøene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp API-et lokalt -- se [Lokalt oppsett av API](../api/local-setup.md)
- Ha tillatelse til å kjøre arbeidsflytene **Deploy Demo**, **Deploy Prod** og **Rollback Prod** i Api-repoet. Distribusjonslegitimasjon ligger i repoets hemmeligheter for GitHub Actions

</div>

## Slik kjører en distribusjon

Api-et distribueres kun av GitHub Actions: **Deploy Demo** kjører ved hver push til `main`, og **Deploy Prod** startes manuelt (workflow dispatch). Det finnes ikke noe staging-miljø, og det finnes ikke lenger et `deploy-demo`- eller `deploy-prod`-skript å kjøre fra maskinen din.

Hver arbeidsflyt:

1. Sjekker om utgivelsen endrer databaseskjemaet eller lagringskoden, og oppdaterer SQLite-arbeiderne først hvis den gjør det (se [Oppgradering av databaseskjema](#database-migrations)).
2. Bygger koden (`yarn build`) og Lambda-laget med kjøretidsavhengigheter (`yarn build-layer`).
3. Kjører `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Dette oppdaterer CloudFormation-stakken `api-<Stage>` fra `deploy/template.json` gjennom et endringssett. Serverless Framework og `serverless.yml` brukes ikke lenger.
4. Sjekker at hver funksjon kjører og at API-et rapporterer som friskt.

Endringssettet skrives ut og kontrolleres før det kjøres. Alt annet enn oppdateringer av Lambda-kode og -konfigurasjon (og den vanlige rotasjonen av Lambda-versjon, layer-versjon og API Gateway-distribusjon) stopper jobben før noe endres. Etter oppdateringen sammenligner skriptet hver funksjons konfigurasjon i drift med malen.

- **Forhåndsvisning** - Kjør arbeidsflyten manuelt med `plan` avkrysset, fra en hvilken som helst gren. Den oppretter, skriver ut og sletter endringssettet, og viser hvordan funksjonene i drift skiller seg fra bygget. Ingenting endres.
- **Rull tilbake** - Hver distribusjon logger `recorded release <id>`, og de siste 10 utgivelsene per miljø beholdes. For produksjon kjører du **Rollback Prod** (`releases_back`, standard 1, eller en eksakt `release_id`; kryss av `plan` for å forhåndsvise). For demo kjører du **Deploy Demo** med `rollback_release` satt. En tilbakerulling distribuerer på nytt den utgivelsens mal, kode og layer.
- **Pakk uten AWS** - `yarn deploy-package` bygger og skriver zip-filene, malen og `.deploy/resolved-template.json` (hver miljøverdi fylt ut, SSM-verdier vist som `<ssm:/path>`) uten å røre AWS.

## Endre infrastrukturen

For å legge til en funksjon, en timer, en REST-rute eller en SSM-innstilling, rediger `deploy/template.json` direkte ved å kopiere en eksisterende blokk. `README.md` i Api-et lister opp ressursene hver type endring trenger.

Fordi endringssettgaten stopper alt nytt, test endringen ved å kjøre miljøets arbeidsflyt med `plan` avkrysset fra grenen din. Planen lister de nye ressursene. Etter sammenslåing distribuerer du med `allow_changes` satt til nøyaktig disse oppføringene, kommaseparert, som `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (for eksempel `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Bare de oppførte endringene slipper gjennom, og en oppføring som ikke matcher noe får kjøringen til å feile. Demo distribueres ved sammenslåing, så den første demo-distribusjonen av en slik endring stopper ved gaten uten å endre noe: kjør **Deploy Demo** manuelt fra `main` med `allow_changes`, og deretter **Deploy Prod** på samme måte.

## Oppgradering av databaseskjema {#database-migrations}

Produksjon og demo lagrer data i SQLite-filer på private arbeidertjenere (se [Database](../api/database.md)). Arbeiderne oppgraderer filene selv, så en distribusjon har ikke et eget migreringstrinn å kjøre:

- Distribusjonsarbeidsflyten sammenligner lagringskoden med den sist verifiserte utgivelsen. Hvis den har endret seg, oppdaterer og sjekker arbeidsflyten arbeiderne før den distribuerer API-et. Andre utgivelser lar arbeiderne være i fred.
- **Deploy Prod** sender bare en lagringsendring etter at samme commit er distribuert til demo uten feil.
- En menighets fil får eventuelle påkrevde oppgraderinger før API-et betjener den menigheten.

**Rollback Prod** reverserer bare Lambda-koden. Oppgraderte filer forblir oppgraderte, så lag skjemaendringer som den forrige API-versjonen fortsatt kan jobbe med. Å kjøre en arbeidsflyt med `plan` avkrysset berører aldri lagringen.

For driftsoppgaver som sikkerhetskopier, kontroller og gjenoppretting, se [Hosted SQLite operations](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) i Api-repoet.

## Hva som opprettes

Hver API-distribusjon oppretter eller oppdaterer følgende AWS Lambda-funksjoner:

| Funksjon | Formål |
|----------|---------|
| `web` | HTTP-forespørselshåndterer via API Gateway |
| `mcpAuthorizer` | Forhåndssjekk av token for `/mcp`-forespørsler |
| `socket` | Håndterer WebSocket-tilkoblinger |
| `timer15Min` | Enkeltvise e-postvarsler, hvert 30. minutt (navnet er historisk) |
| `timerMidnight` | Daglige sammendragsepost |
| `timerScheduledTasks` | Daglige planlagte oppgaver |
| `timerWebhooks` | Webhook-leveranser og planlagte pushes, hvert minutt |
| `migrate` | Bekrefter at SQLite-katalogen er konfigurert. Den endrer ikke skjemaet lenger |
| `sesFeedback` | SES-varsler om studs og klager fra SNS |

## Miljøkonfigurasjon

I distribuerte miljøer kommer konfigurasjonen fra **AWS SSM Parameter Store** i stedet for `.env`-filer. Distribusjonsskriptet leser SSM-verdiene som er listet under `Metadata.SsmParameters` i `deploy/template.json` (stier som `/demo/...` og `/prod/...`), og sender dem til funksjonene som miljøvariabler gjennom NoEcho-stakkparametere, slik at de aldri skrives ut. Fordi verdiene leses under distribusjonen, må du distribuere på nytt (eller rulle tilbake, som leser dem på nytt) etter at du endrer en.

:::warning
Commit aldri produksjonslegitimasjon til repoet. All sensitiv konfigurasjon skal lagres i AWS SSM Parameter Store og hentes ved kjøring.
:::

:::tip
Hver sammenslåing til `main` distribueres først til demo-miljøet. Sjekk endringen din der (for eksempel på [demo.b1.church](https://demo.b1.church)) før du kjører Deploy Prod.
:::

## Relaterte artikler

- **[Lokalt oppsett av API](../api/local-setup.md)** -- Sette opp API-et for utvikling
- **[Modulstruktur](../api/module-structure.md)** -- Forstå arkitekturen for Lambda-funksjonene
- **[Distribusjon av web-apper](./web-apps.md)** -- Distribuere frontend-applikasjonene
