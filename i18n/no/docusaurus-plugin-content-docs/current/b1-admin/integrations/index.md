---
title: "Integrasjoner"
description: "Koble B1 Admin til Slack, Discord, Zapier, Mailchimp og KI-assistenter som Claude og ChatGPT, med oppsettstegene og API-nøkkelomfangene hver av dem trenger."
---

# Integrasjoner

<div class="article-intro">

B1 kobles til verktøyene teamet ditt allerede bruker. Koble til Slack eller Discord for varsler til staben, automatiser arbeidsflyter i Zapier, eller still en KI-assistent som Claude spørsmål om kirkens data, uten å betale for en egen integrasjonsplattform og uten at ChurchApps må drifte noe ekstra. Hver integrasjon kjører på tredjepartens egen infrastruktur og snakker med kirken din gjennom B1s webhooks eller REST API.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="wT3C-lFCxMc" title="Koble til integrasjoner i B1" next="Hva er B1.church?" nextUrl="/docs/b1-admin/introduction" />

## Hva som finnes {#whats-available}

| Integrasjon | Hva den gjør | Retning | Innsats for oppsett |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Publiserer lesbare varsler (nye personer, gaver, påmeldinger, …) til en Slack-kanal | B1 → Slack | 2 minutter |
| **[Discord](./slack-discord.md)** | Samme, i en Discord-kanal | B1 → Discord | 2 minutter |
| **[Zapier](./zapier.md)** | Bruk B1-hendelser som utløsere og B1-handlinger i hvilken som helst av Zapiers over 7 000 apper | Begge veier | 5–10 min per Zap |
| **[Claude](./claude.md)** | Still Anthropics Claude spørsmål om kirkens data, begrenset av tillatelsene dine. Gratis å prøve, anbefalt | Begge veier | Under 3 minutter |
| **[ChatGPT](./chatgpt.md)** | Samme idé med OpenAIs ChatGPT (krever et betalt ChatGPT-abonnement) | Begge veier | 10 minutter |
| **[Mailchimp](./services/mailchimp.md)** | Hold en Mailchimp-målgruppe synkronisert med personene, gruppene og lagrede lister dine. Innebygd i B1 | B1 → Mailchimp | 5 minutter |
| **[Bygg inn på nettsted](../website/embedding.md)** | Vis ditt B1-givskjema, et skjema eller en kalender inne i et nettsted du er vert for et annet sted | B1 → nettstedet ditt | 5 minutter |
| **[Tilkoblede tjenester](./services/index.md)** | Ferdige oppskrifter for Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message | Varierer | 5–10 min hver |

## Hvordan velge {#how-to-pick}

- **Vil du bare ha et varsel i chatten?** Bruk **Slack** eller **Discord**. Ingen konto hos tredjepart, ingen Zap å vedlikeholde. Settes opp helt inne i B1 Admin.
- **Vil du automatisere noe på tvers av apper** (f.eks. «når noen gir, legg dem til i Mailchimp-listen min og i Slack #gaver»)? Bruk **Zapier**.
- **Trenger du et engangsuttrekk av data?** Bruk B1s innebygde CSV-eksporter. Knappen **Eksporter** på siden Personer laster ned katalogen din eller et hvilket som helst søk, og **Import/Eksport** i Innstillinger laster ned alle kirkens data. Se [Eksportere data](../people/exporting-data.md). For en rapport som må oppdateres etter en plan, la et skript kalle [REST API-et](../../developer/api/index.md) med en [API-nøkkel](../../developer/api/api-keys.md).
- **Vil du stille spørsmål på vanlig språk** («hvor mange førstegangsbesøkende var det sist søndag?», «oppsummer gavene denne måneden»)? Start med **[Claude](./claude.md)**. Det er gratis å prøve og settes opp på under 3 minutter. **[ChatGPT](./chatgpt.md)** fungerer også, med et betalt abonnement. Claude kobles til ved at du logger inn med B1-kontoen din. ChatGPT bruker en B1 API-nøkkel.
- **Bygger du en egen integrasjon?** Ingen av de over. Snakk direkte med [REST API-et](/docs/developer/api) med en [API-nøkkel](/docs/developer/api/api-keys), eller abonner en server du kontrollerer på [webhooks](/docs/developer/api/webhooks).

## Det de har felles {#what-they-have-in-common}

Alt settes opp i B1 Admin under **Innstillinger → Utvikler**, som har tre faner: **API-nøkler**, **Webhooks** og **Tilkoblede apper**. [Utviklerinnstillinger](./developer-settings.md) går gjennom hvert felt på fanene, inkludert listen over webhook-hendelser, leveringsloggen og API-nøkkelomfangene.

- **Slack, Discord og Mailchimp** er webhooks du oppretter selv på fanen **Webhooks** (velg riktig **Connector-type**). De trenger ikke en API-nøkkel.
- **Claude** (innlogging med B1-kontoen din) vises på fanen **Tilkoblede apper**, der du kan trekke det tilbake.
- **Zapier, ChatGPT og Claude med en nøkkel** autentiserer med en **B1 API-nøkkel**, laget på fanen **API-nøkler**. Nøkkelen:

  - Er knyttet til personen som laget den og arver tillatelsene til den personen
  - Kan begrenses med **omfang**. For eksempel trenger et skript som bare leser katalogen din, `people:read`, ikke `settings:write`
  - Kan slettes når som helst, og stopper øyeblikkelig integrasjonens tilgang uten å påvirke noe annet

Zapier registrerer også en [webhook](/docs/developer/api/webhooks) på dine vegne når en Zap slås på, og fjerner den når du slår Zapen av, så du administrerer ikke webhook-URL-en selv.

:::tip
For at Zapier skal registrere webhooks automatisk, trenger API-nøkkelen omfanget **`settings:write`** (pluss ressursomfangene for det integrasjonen berører). Zapier sjekker også nøkkelen mot B1s webhook-liste når du kobler den til, så en nøkkel uten `settings:write` mislykkes i tilkoblingstesten selv om Zapene dine bare bruker B1-handlinger. En skrivebeskyttet nøkkel fungerer for handlinger og eksporter, men ikke for utløsere.
:::

## Kostnad {#cost}

ChurchApps er gratis og åpen kildekode. Slack/Discord, [`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk) og den offisielle Zapier-appen er også gratis fra vår side. Tredjepartene kan ta betalt for sine egne plattformer (Zapier har et generøst gratisnivå; Slack og Discord er gratis til dette formålet).

## Bygg din egen {#building-your-own}

Hvis ingen av de over passer, er alle B1-flater åpne:

- **[REST API](/docs/developer/api)**: kall B1 fra et hvilket som helst språk med en `Authorization: Bearer cak_…`-header
- **[Webhooks](/docs/developer/api/webhooks)**: abonner et offentlig HTTPS-endepunkt på én eller flere hendelsestyper, og motta signerte JSON-data
- **[OAuth + tilkoblede apper](/docs/developer/api/connected-apps)**: hvis du bygger et SaaS-produkt som brukes av mange kirker

## Neste steg {#next-steps}

- [Slack og Discord](./slack-discord.md): publiser chatvarsler
- [Zapier](./zapier.md): koble til over 7 000 apper
- [Utviklerinnstillinger](./developer-settings.md): fanene for API-nøkler, webhooks og tilkoblede apper, felt for felt
- [Claude](./claude.md): still Anthropics Claude spørsmål om kirkens data
- [ChatGPT](./chatgpt.md): still OpenAIs ChatGPT spørsmål om kirkens data
- [Tilkoblede tjenester](./services/index.md): oppskrifter per tjeneste (Mailchimp, Donorbox, Clearstream, …)
