---
title: "Zapier"
description: "Koble B1 Admin til Zapier for å starte automatiseringer ved nye personer, gaver og gruppemedlemmer, og skrive poster tilbake til B1 uten koding."
---

# Zapier

<div class="article-intro">

Den offisielle B1.church-appen i Zapier lar en Zap reagere på hendelser i kirken din (ny person, ny gave, nytt gruppemedlem osv.) og skrive poster tilbake til B1. Ingen koding og ingen infrastruktur. Du kobler det sammen i Zapiers dra-og-slipp-editor, limer inn en API-nøkkel og slår på Zapen.

</div>

:::caution Venter på godkjenning fra Zapier
B1.church-appen er bygget og fungerer, men den venter fortsatt på Zapiers gjennomgang før den vises offentlig i appkatalogen i Zap-editoren. Inntil den er godkjent, kan bare inviterte kontoer bruke den. Alt nedenfor beskriver hvordan den vil fungere når den er godkjent.
:::

<div class="prereqs">
<h4>Før du begynner</h4>

- En [Zapier](https://zapier.com)-konto (gratisnivået er nok for en håndfull Zaper)
- En kirkeadministrator med tillatelsen **Rediger innstillinger** i B1 Admin (du oppretter en API-nøkkel)
- En idé om hva du vil gjøre, f.eks. «når en person legges til i B1, legg dem til i Mailchimp-listen min»

</div>

## Utløsere, handlinger og søk {#triggers-actions-and-searches}

### Utløsere {#triggers}

Det finnes én utløser for hver B1-[webhook-hendelse](../../developer/api/webhooks.md#event-catalog), 25 totalt. Hver utløser krever omfanget **`settings:write`**, fordi det å slå på Zapen registrerer en webhook for den. Den siste kolonnen er det ekstra omfanget som lar Zapier laste inn ekte poster fra kirken din når du tester utløseren. Uten det omfanget, eller der kolonnen står *bare eksempel*, bruker testen et innebygd eksempel, og utløseren fungerer likevel.

| Utløser | B1-hendelse | Starter når | Omfang for ekte testposter |
|---|---|---|---|
| Ny person | `person.created` | En person legges til | `people:read` |
| Oppdatert person | `person.updated` | En personregistrering endres | `people:read` |
| Slettet person | `person.destroyed` | En person slettes eller anonymiseres | Bare eksempel |
| Ny gruppe | `group.created` | En gruppe opprettes | Ingen nødvendig |
| Oppdatert gruppe | `group.updated` | Innstillingene for en gruppe endres | Ingen nødvendig |
| Slettet gruppe | `group.destroyed` | En gruppe slettes | Bare eksempel |
| Nytt gruppemedlem | `group.member.added` | En person legges til i en gruppe | `groups:read` |
| Fjernet gruppemedlem | `group.member.removed` | En person fjernes fra en gruppe | Bare eksempel |
| Ny forespørsel om å bli med i gruppe | `group.member.requested` | En person ber om å bli med i en gruppe som krever godkjenning | Bare eksempel |
| Ny husstand | `household.created` | En husstand opprettes | `people:read` |
| Oppdatert husstand | `household.updated` | En husstand redigeres | `people:read` |
| Slettet husstand | `household.destroyed` | En husstand slettes | Bare eksempel |
| Ny gave | `donation.created` | En gave registreres, ved manuell registrering eller nettgiving | `donations:read` |
| Oppdatert gave | `donation.updated` | En eksisterende gave redigeres | `donations:read` |
| Nytt oppmøte | `attendance.recorded` | En persons oppmøte registreres, ved innsjekking eller ved at personen merkes som til stede | Bare eksempel |
| Ny oppmøteutsjekking | `attendance.checkout` | En person sjekkes ut av en gudstjeneste eller klasse | Bare eksempel |
| Ny oppmøtesesjon | `session.created` | En oppmøtesesjon (et gruppe- eller gudstjenestemøte på en dato) opprettes | Bare eksempel |
| Ny skjemainnsending | `form.submission.created` | Et skjema sendes inn | `forms:write` |
| Nytt arrangement | `event.created` | Et kalenderarrangement opprettes | Bare eksempel |
| Oppdatert arrangement | `event.updated` | Et kalenderarrangement endres | Bare eksempel |
| Slettet arrangement | `event.destroyed` | Et kalenderarrangement slettes | Bare eksempel |
| Ny påmelding | `registration.created` | Noen melder seg på et arrangement | Bare eksempel |
| Kansellert påmelding | `registration.cancelled` | En arrangementspåmelding kanselleres | Bare eksempel |
| Nytt medlem på liste | `list.member.added` | Den nattlige oppdateringen legger en person til i en lagret liste | Bare eksempel |
| Fjernet medlem fra liste | `list.member.removed` | Den nattlige oppdateringen fjerner en person fra en lagret liste | Bare eksempel |

To av disse oppfører seg annerledes enn navnene antyder:

- **Ny gave** starter én gang, når gaven først registreres. Den starter ikke på nytt når en ventende gave (for eksempel en banktransaksjon som fortsatt gjøres opp) senere fullføres.
- **Nytt medlem på liste** og **Fjernet medlem fra liste** starter bare for en [lagret liste](../people/lists.md#nightly-refresh) der **Oppdater hver natt** er avkrysset, og de starter under den nattlige oppdateringen, ikke i det øyeblikket en person begynner eller slutter å samsvare.

### Handlinger {#actions}

| Handling | Hva den gjør | Omfang |
|---|---|---|
| Opprett person | Legger til en ny person fra fornavn, etternavn og valgfri e-post og mobiltelefon | `people:write` |
| Oppdater person | Endrer en persons fornavn, etternavn, e-post, mobiltelefon eller medlemsstatus. Felt du lar stå tomme, beholder sin nåværende verdi | `people:write` |
| Legg til gave | Registrerer en gave, med et valgfritt fond. La **Person** stå tom for en anonym gave | `donations:write` |
| Legg til gruppemedlem | Legger en person til i en gruppe | `groups:write` |
| Fjern gruppemedlem | Fjerner en person fra en gruppe. Feiler Zapen hvis personen ikke er i gruppen | `groups:write` |
| Finn person | Slår opp en person etter ID, e-post eller navn. Feiler Zapen hvis ingen samsvarer | `people:read` |

Appen har ingen handling for å legge en person til i en lagret liste, opprette en husstand eller registrere oppmøte.

### Søk {#searches}

| Søk | Hva den gjør | Omfang |
|---|---|---|
| Finn person | Finner en person etter ID, e-post eller navn | `people:read` |
| Finn gruppe | Finner en gruppe etter nøyaktig navn, uten å skille store og små bokstaver | Ingen nødvendig |
| Finn eller opprett person | Kjører Finn person og oppretter personen hvis ingen samsvarer | `people:write` |

**Finn person** bruker den første av ID, e-post og navn du fyller inn. En e-post må samsvare med hele adressen (bortsett fra store og små bokstaver), mens et navn kan samsvare med en del av et navn; når flere personer samsvarer med et navn, brukes den første etter etternavn. Den finnes både som søk og som handling. Søket returnerer ingenting når ingen samsvarer, og handlingen stopper Zapen med en feil. Bruk **Finn eller opprett person** når noen som ikke er i B1 ennå, skal legges til.

Du kan kombinere disse fritt med en hvilken som helst av Zapiers over 7 000 støttede apper.

## Oppsett {#setup}

### 1. Lag en B1 API-nøkkel {#1-create-a-b1-api-key}

1. I B1 Admin går du til **Innstillinger → Utvikler → API-nøkler**.
2. Klikk på **Ny API-nøkkel**, gi den et navn som «Zapier», og velg omfangene Zapen trenger.
3. **Viktig:** ta alltid med omfanget **`settings:write`**. Zapier sjekker nøkkelen mot B1s webhook-liste når du kobler den til, og B1-utløsere registrerer en webhook på dine vegne når Zapen slås på. Begge deler krever `settings:write`. En nøkkel uten det mislykkes i tilkoblingstesten, selv om Zapene dine bare bruker B1-handlinger.
4. Gi også omfangene utløserne, handlingene og søkene trenger. Tabellene over viser dem. For eksempel trenger Legg til gave `donations:write`, og Opprett person trenger `people:write`.
5. Lagre. Den fullstendige `cak_…`-nøkkelen vises **én gang**. Kopier den.

### 2. Koble Zapier til B1 {#2-connect-zapier-to-b1}

1. I Zapier lager du en ny Zap.
2. Når du velger en B1-utløser eller -handling for første gang, ber Zapier deg om å **logge inn på B1.church**.
3. Lim inn API-nøkkelen fra steg 1 i **API Key** (la **API URL** stå tomt), og klikk på **Yes, Continue**. Zapier validerer nøkkelen mot kirken din.

Tilkoblingen lagres i Zapier og gjenbrukes av alle Zaper på kontoen din.

### 3. Bygg Zapen {#3-build-the-zap}

Velg en utløser, og legg deretter til ett eller flere handlingssteg. Eksempler nedenfor.

## Vanlige oppskrifter {#common-recipes}

### Legg nye B1-personer til i Mailchimp {#add-new-b1-people-to-mailchimp}

- **Utløser**: B1: Ny person
- **Handling**: Mailchimp: Legg til/oppdater abonnent. Map B1s `name__first`, `name__last` og `contactInfo__email` til Mailchimps felt for fornavn, etternavn og e-post.

### Publiser gaver i en Slack-kanal med et rikere kort enn den innebygde connectoren {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Utløser**: B1: Ny gave
- **Handling**: Slack: Send kanalmelding. Lag det oppsettet du vil ha, med knapper, vedlegg osv., som den innebygde [Slack-connectoren](./slack-discord.md) ikke støtter.

### Legg nye gruppemedlemmer til i en Google-gruppe {#add-new-group-members-to-a-google-group}

- **Utløser**: B1: Nytt gruppemedlem
- **Handling**: Filter by Zapier: fortsett bare hvis utløserens `groupId` er B1-gruppen du bryr deg om
- **Handling**: B1: Finn person (bruk utløserens `personId` for å hente e-posten)
- **Handling**: Google Groups: Legg til medlem

### Videresend skjemainnsendinger til et oppgavesystem {#forward-form-submissions-to-a-project-tracker}

- **Utløser**: B1: Ny skjemainnsending
- **Handling**: Notion / Linear / Asana / Trello: Opprett side / sak / oppgave

## Slik fungerer utløserne under panseret {#how-triggers-work-under-the-hood}

Utløserne er **REST-hooks**, ikke polling. Zapier spør ikke B1 hvert 15. minutt. Når du slår på Zapen, ber Zapier B1 om å registrere en webhook som peker mot en privat Zapier-URL. Når hendelsen inntreffer, sender B1 innholdet til Zapier, og Zapen starter **innen sekunder**. Slår du av Zapen, ber Zapier B1 om å slette webhooken. Det blir ingen foreldreløse abonnementer.

Det betyr at utløseren bare starter for hendelser som skjer **etter** at Zapen er slått på. Det finnes ingen etterfylling. Å slå på en Zap spiller ikke av gårsdagens gaver på nytt.

## Begrensninger og merknader {#limits--notes}

- **Flere Zaper med samme utløser** registrerer hver sin B1-webhook. Det gir ingen konflikt, men det er greit å vite hvis du går til **Innstillinger → Utvikler → Webhooks** og lurer på hvorfor det finnes tre identiske rader `Zapier — donation.created`.
- **Testdata i Zap-oppsettet.** Når du bygger en Zap, ber Zapier om eksempeldata for å koble felter. For personer, grupper, gruppemedlemmer, husstander, gaver og skjemainnsendinger henter den nylige poster fra kirken din, så lenge nøkkelen har lesetilgangen som vises i utløsertabellen. For alle andre utløsere, og når nøkkelen mangler det omfanget, bruker den et innebygd eksempel.
- **Mislykkede handlinger vises som Zap-feil** i Zapiers oppgavelogg. Vanlig årsak: en API-nøkkel uten riktig omfang (f.eks. trenger handlingen «Legg til gave» `donations:write`). Lag nøkkelen på nytt med riktige omfang, og koble til på nytt i Zapier.
- **Kvoter for utgående API-kall**: hvert B1-API-kall fra en handling teller mot Zapiers oppgavekvote, ikke mot noe på B1s side.

## Feilsøking {#troubleshooting}

- **«Authentication failed»** ved tilkobling: API-nøkkelen er feil, slettet eller mangler `settings:write`. Lag en ny nøkkel i B1 Admin med `settings:write` pluss ressursomfangene Zapen bruker (omfang kan ikke endres på en eksisterende nøkkel), og oppdater tilkoblingen.
- **Utløseren starter aldri**: kontroller at webhooken faktisk ble registrert. I B1 Admin skal **Innstillinger → Utvikler → Webhooks** nå vise en rad med navnet «Zapier — &lt;hendelse&gt;». Hvis den ikke finnes, manglet API-nøkkelen sannsynligvis `settings:write` da du slo på Zapen. Rett nøkkelen, slå Zapen av og på igjen.
- **Utløseren starter to ganger**: Zapier sender av og til på nytt hvis bekreftelsen gikk tapt. Bruk et steg «Filter by Zapier» på en unik ID (f.eks. personens `id`) hvis du trenger streng deduplisering.

## Se også {#see-also}

- [Slack og Discord](./slack-discord.md): enklere chatvarsler uten Zapier
- [Webhooks (referanse for utviklere)](/docs/developer/api/webhooks)
