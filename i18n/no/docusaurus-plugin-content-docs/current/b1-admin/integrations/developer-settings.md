---
title: "API-nøkler, webhooks og tilkoblede apper"
sidebar_label: "Utviklerinnstillinger"
description: "Bruk utviklerdelen av B1 Admin-innstillingene til å opprette avgrensede API-nøkler, sette opp webhooks med Slack-, Discord-, Mailchimp- eller rå JSON-koblinger, inspisere leveranser og trekke tilbake tilkoblede apper."
---

# API-nøkler, webhooks og tilkoblede apper

<div class="article-intro">

Alle integrasjonene i denne delen slås på fra ett sted i B1 Admin: delen **Developer** under **Settings**. De tre fanene lar deg opprette **API Keys** for verktøy som kaller B1, lage **Webhooks** som sender B1-hendelser ut til andre verktøy, og gjennomgå **Connected Apps** som har fått tilgang til menigheten din. Denne siden går gjennom hver fane felt for felt; de tekniske detaljene for nyttelast og signaturer finner du i [utviklerreferansen](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Church Settings** (tillatelsen **Settings** > **Edit** i [Roller og tillatelser](../settings/roles-permissions.md)). Hver fane i delen Developer, og hver handling i den, sjekker denne tillatelsen.
- Vit hvilken integrasjon du setter opp: sidene under [Integrasjoner](./index.md) forteller om den trenger en API-nøkkel, en webhook, eller ingen av delene.

</div>

## Åpne utviklerdelen {#opening-the-developer-section}

1. Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) i B1 Admin (søkefeltet øverst til venstre), utvid **Settings** og klikk **Settings**.
2. Klikk på **Developer** i listen **Configuration**. Delen åpnes med tre faner i pilform: **API Keys**, **Webhooks** og **Connected Apps**.

Du kan også gå direkte dit: **/settings/developer** åpner delen på fanen **API Keys**, og **/settings/webhooks** åpner den på fanen **Webhooks**. Begge adressene sender deg videre til innstillingssiden med utviklerdelen valgt.

## API-nøkler {#api-keys}

En API-nøkkel lar et annet program handle i B1 på dine vegne. Bruk en til [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude med nøkkel](./claude.md) eller egne skript.

Fanen **API Keys** lister hver nøkkel med **Name**, **Key** (prefikset `cak_` etterfulgt av de første tegnene og en ellipse; hele nøkkelen vises aldri igjen), **Scopes** (én brikke per omfang), **Last Used** og **Expires**. En strek betyr at nøkkelen aldri er brukt eller ikke utløper. Når du ikke har noen nøkler ennå, står det *No API keys yet.* på kortet.

### Opprette en nøkkel {#creating-a-key}

1. Klikk på **New API Key**.
2. Fyll ut skjemaet:
   - **Name** -- En etikett som forteller hva nøkkelen er til, for eksempel *Zapier integration*. Påkrevd.
   - **Expires** -- En valgfri dato da nøkkelen slutter å virke. *La stå tom for en nøkkel som aldri utløper.*
   - **Scopes** -- Kryss av for minst ett. Omfangene er gruppert etter ressurs (**people**, **groups**, **donations**, **attendance**, **forms**, **content**, **messaging**, **roles**, **settings**, **workflows**). Et `write`-omfang inkluderer det tilsvarende `read`. Se [Velge omfang](#choosing-scopes).
3. Klikk **Save**. Hvis navnet mangler eller ingen omfang er krysset av, ser du *Name is required* eller *Select at least one scope*.
4. En dialog **API Key** viser hele nøkkelen med merknaden *Copy your API key now — it will not be shown again.* Klikk **Copy** (knappen endres til **Copied**) og lim nøkkelen inn i verktøyet du kobler til, og klikk deretter **Close**.

:::warning
B1 lagrer bare en hash av nøkkelen, så det er ingen måte å se den igjen etter at du har lukket dialogen. Hvis du mister den, slett nøkkelen og lag en ny.
:::

En nøkkel er knyttet til personen som opprettet den. Den kan aldri gjøre mer enn det personens egen rolle tillater, og omfangene begrenser den ytterligere. Hvis opprettet mister en tillatelse, mister også alle nøklene han eller hun laget den.

### Velge omfang {#choosing-scopes}

| Omfang | Lar nøkkelen... |
|---|---|
| `people:read` / `people:write` | Se / legge til og redigere personer og husstander |
| `groups:read` / `groups:write` | Se / redigere grupper og gruppemedlemmer |
| `donations:read` / `donations:write` | Se / registrere gaver |
| `attendance:read` / `attendance:write` | Se / registrere oppmøte, økter og innsjekkinger |
| `forms:write` | Administrere skjemaer og innsendingene deres (det finnes ikke noe eget lesomfang) |
| `content:read` / `content:write` | Se / redigere innhold på nettstedet, påmeldinger og innstillinger for direktesending |
| `messaging:read` / `messaging:write` | Lese meldinger / også sende tekstmeldinger |
| `roles:read` / `roles:write` | Se / redigere roller |
| `settings:read` / `settings:write` | Se / redigere kirkeinnstillinger. **Kreves** for Zapier, som registrerer webhooks for deg |
| `workflows:read` / `workflows:write` | Se / kjøre og redigere [arbeidsflyter](../serving/workflows.md) |

Gi hver nøkkel bare de omfangene integrasjonen trenger. Et skript som bare leser katalogen din trenger `people:read`, ikke `settings:write`; en Zap som utløses ved nye personer trenger `settings:write` pluss `people:read`.

### Slette en nøkkel {#deleting-a-key}

Klikk på slettikonet i slutten av nøkkelens rad og bekreft *Delete API key "name"? Any integration using it will stop working.* Tilgangen opphører umiddelbart; ingenting annet i B1 endres. Det finnes ingen redigeringsskjema for nøkler -- for å endre en nøkkels omfang eller utløpsdato, lag en ny nøkkel og slett den gamle.

## Webhooks {#webhooks}

En webhook sender en melding ut fra B1 når noe du velger skjer: en person legges til, en gave kommer inn, et skjema sendes inn, og så videre. B1 leverer den til en URL du oppgir, eller, med en kobling, rett inn i Slack, Discord eller Mailchimp.

Fanen **Webhooks** lister hver webhook med **Name**, **URL**, antall **Events** og **Status** (**Active** eller **Disabled**). Klikk på en rad, eller på redigeringsikonet, for å åpne den; slettikonet fjerner den etter at du har bekreftet *Delete webhook "name"?*. Når ingen er satt opp ennå, står det på kortet *No webhooks yet -- Create a webhook to notify external tools when people, groups, or households change.*

### Opprette en webhook {#creating-a-webhook}

1. Klikk på **New Webhook**.
2. Skriv inn et **Name**, for eksempel *Zapier — new members*. Påkrevd.
3. Velg en **Connector Type**. Det avgjør hva B1 sender, og hvilke felt som vises videre:
   - **Standard (raw JSON)** -- En signert JSON-melding til en hvilken som helst HTTPS-adresse. Bruk dette for din egen server, eller et automatiseringsverktøy som tar imot innkommende webhooks. Skriv inn **Payload URL**.
   - **Slack** -- Lesbare chatmeldinger som sendes til en Slack-kanal. Lim inn kanalens Incoming Webhook-URL i **Payload URL**. Se [Slack og Discord](./slack-discord.md).
   - **Discord** -- Det samme for en Discord-kanals Incoming Webhook-URL.
   - **Mailchimp** -- Ingen URL. Skriv inn din **Mailchimp API Key** (*Finnes i Mailchimp under Account > Extras > API keys. Lagres kryptert.*) og **Audience ID** (*Finnes i Mailchimp under Audience > Settings > Audience name and defaults*). Når du velger Mailchimp, forhåndsvelges også hendelsene for person, gruppemedlem og listemedlem som den kan synkronisere, og de andre skjules. Se [Mailchimp](./services/mailchimp.md).
4. La **Active** være på. Slå den av for å beholde oppsettet til webhooken, men slutte å sende.
5. Under **Events** kryss av hver hendelse webhooken skal motta (minst én). Se [Hendelser du kan abonnere på](#webhook-events).
6. Klikk **Save**. B1 sjekker skjemaet (*Name is required*, *URL is required*, *API key is required*, *Audience ID is required*, *Select at least one event*), og for en **Payload URL** avviser den adresser som ikke bruker `https`, peker på `localhost` eller et privat nettverk, eller ikke kan løses opp. For Mailchimp verifiserer B1 nøkkelen og målgruppen mot Mailchimp før lagring.
7. For en webhook av typen **Standard**, **Slack** eller **Discord** vises en gang en dialog **Signing Secret**: *Copy your signing secret now — it will not be shown again. Use it to verify the X-B1-Signature header on every delivery.* Klikk **Copy**, lagre hemmeligheten sammen med integrasjonen din, og deretter **Close**. Slack, Discord og de fleste automatiseringsverktøy ignorerer signaturen, så du trenger bare hemmeligheten hvis din egen kode skal verifisere leveranser (se [Verifisere signaturer](/docs/developer/api/webhooks#verifying-signatures)). Mailchimp-webhooks har ingen hemmelighet.

:::info
Zapier oppretter sine egne webhooks her når du slår på en Zap (med navn som *Zapier — person.created*), og fjerner dem når du slår den av. Du trenger ikke legge dem til manuelt, men de vises i denne listen, og du kan inspisere leveransene deres som alle andre.
:::

### Hendelser du kan abonnere på {#webhook-events}

Hendelsene er gruppert etter posten de beskriver:

| Gruppe | Hendelser |
|---|---|
| Personer | `person.created`, `person.updated`, `person.destroyed` |
| Grupper | `group.created`, `group.updated`, `group.destroyed` |
| Gruppemedlemmer | `group.member.added`, `group.member.removed`, `group.member.requested` (noen ber om å bli med i en gruppe) |
| Husstander | `household.created`, `household.updated`, `household.destroyed` |
| Gaver | `donation.created`, `donation.updated`, `donation.completed` (en ventende gave blir klarert), `donation.refunded` |
| Gjentakende gaver | `subscription.created`, `subscription.cancelled` |
| Oppmøte | `attendance.recorded`, `attendance.checkout` |
| Økter | `session.created` |
| Skjemaer | `form.submission.created` |
| Kalenderhendelser | `event.created`, `event.updated`, `event.destroyed` |
| Påmeldinger | `registration.created`, `registration.cancelled` |
| Lagrede lister | `list.member.added`, `list.member.removed` |

En **Mailchimp**-webhook kan bare bruke hendelsene for person, gruppemedlem og listemedlem. For hva hver nyttelast inneholder, se [utviklerreferansen for webhooks](/docs/developer/api/webhooks#event-catalog).

### Testing, hemmeligheter og leveranser {#testing-secrets-and-deliveries}

Åpne en eksisterende webhook for å se to ekstra knapper under hendelsene og en liste **Recent Deliveries** under skjemaet:

- **Send Test Event** (knappen leser **Sending…** mens den jobber) -- Sender en eksempelnyttelast for den første hendelsen du krysset av, med webhookens faktiske adresse, format og signatur, og legger resultatet til i **Recent Deliveries** slik at du kan se svaret. For en **Mailchimp**-webhook sjekker testen i stedet nøkkel og målgruppe mot Mailchimp (slik at ingen falsk abonnent skrives til målgruppen din), og den legger ikke til en rad.
- **Regenerate Secret** (vises ikke for Mailchimp) -- Etter at du har bekreftet *Regenerate the signing secret? The current secret stops working immediately.*, viser en ny dialog **Signing Secret** erstatningen én gang. Oppdater integrasjonen din med en gang.
- **Recent Deliveries** -- De siste 50 leveransene med **Event**, **Status**, **Attempts**, **Response** (HTTP-statuskoden endepunktet ditt returnerte, eller en strek) og **Date**. Til noe er sendt, står det *No deliveries yet.* Klikk på en rad for å åpne **Delivery Detail**, som viser den nøyaktige **Payload** B1 sendte og **Response Body** den fikk tilbake. Klikk **Redeliver** på en rad for å sette den samme nyttelasten i kø på nytt, for eksempel etter at du har rettet endepunktet ditt.

Leveransestatuser:

| Status | Betydning |
|---|---|
| **pending** | I kø; en bakgrunnsprosess sender den innen omtrent ett minutt |
| **succeeded** | Endepunktet ditt svarte med en 2xx-status |
| **failed** | Siste forsøk fikk ikke en 2xx (eller tidsavbrudd etter 10 sekunder); B1 prøver på nytt med økende mellomrom, fra ett minutt til noen dager |
| **exhausted** | Alle nye forsøk mislyktes, eller webhooken ble deaktivert før leveransen gikk ut; B1 har gitt opp denne leveransen |

:::warning
Tre utmattede leveranser på rad slår webhooken over til **Disabled** automatisk, slik at et ødelagt endepunkt ikke fortsetter å feile for evig. Rett endepunktet, åpne webhooken, slå **Active** på igjen og lagre. Enhver vellykket leveranse nullstiller feilantallet.
:::

### Redigere eller slette en webhook {#editing-or-deleting-a-webhook}

Åpne webhooken, endre et felt (inkludert **Connector Type** eller de krysset hendelsene), og klikk **Save**. Klikk **Delete** på skjemaet, eller slettikonet i listen, for å fjerne den; leveransene stopper umiddelbart. Å slette en webhook som Zapier opprettet, vil ødelegge den Zapen til du slår den av og på igjen.

## Tilkoblede apper {#connected-apps}

Fanen **Connected Apps** lister apper du har logget inn i med B1-kontoen din, for eksempel [Claude](./claude.md) koblet til via B1-koblingen. Hver rad viser **Application**-navnet, **Scopes** du godkjente da du logget inn, når den ble **Authorized**, og når tilgangen **Expires**. Utløpte tilkoblinger forsvinner fra listen av seg selv; inntil en app er koblet til, står det *No apps have been authorized yet.* på fanen.

For å stenge av en app, klikk **Revoke** og bekreft *Revoke access for "name"?*. Appen slutter å virke ved neste forespørsel; for å bruke den igjen logger du inn i B1 fra appen en gang til.

:::tip
Connected Apps lister bare apper som logget inn med kontoen din. En app du ga en **API-nøkkel** står ikke her -- slett nøkkelen på fanen **API Keys** i stedet.
:::

## Relaterte artikler {#related-articles}

- [Integrasjoner](./index.md) -- Hvilken integrasjon som trenger en nøkkel, en webhook, eller ingen av delene
- [Slack og Discord](./slack-discord.md) -- Chatvarsler gjennom en webhook for Slack- eller Discord-kobling
- [Mailchimp](./services/mailchimp.md) -- Målgruppesynkronisering gjennom Mailchimp-koblingen
- [Zapier](./zapier.md) -- En automatiseringsplattform som bruker en API-nøkkel og registrerer webhooks for deg
- [Roller og tillatelser](../settings/roles-permissions.md) -- Gi tillatelsen Edit Church Settings
- [API-nøkler](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks) og [Tilkoblede apper og OAuth](/docs/developer/api/connected-apps) -- Utviklerreferanse for nyttelaster, headere, signaturer og REST-endepunktene bak fanene
