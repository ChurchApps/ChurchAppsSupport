---
title: "Koble til leverandører"
description: "Koble FreePlay til en innholdsleverandør på TV-en med en QR-kode, en engangskode eller uten innlogging i det hele tatt, og juster leverandørinnstillingene eller koble den fra."
---

# Koble til leverandører

<div class="article-intro">

Før du kan bla gjennom innhold fra en leverandør, må du koble til den på TV-en. Offentlige leverandører kobles til med ett trykk. Leverandører som har dine egne filer eller en betalt læreplan ber deg logge inn fra telefonen eller datamaskinen, slik at du aldri må skrive et passord med fjernkontrollen.

</div>

## Opplæringsvideo

<YouTube id="tvGF47kPBks" title="Connecting Content Providers on the TV" next="Browsing, Downloading, and Playing Content" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer og start FreePlay -- se [Komme i gang](../getting-started/index.md)
- Ha TV-fjernkontrollen klar for navigering
- For leverandører som krever innlogging, ha telefonen for hånden og kjenn kontoinnloggingen

</div>

:::tip Setter du opp B1 Admin + FreePlay sammen?
Vår **<a href="/guides/freeplay-b1admin" target="_blank">steg-for-steg-guide</a>** viser hvordan du kobler til B1 Admin, planlegger en leksjon og kobler til FreePlay -- alt samlet på ett sted. Åpne den i en ny fane for å følge med.
:::

## Bla gjennom tilgjengelige leverandører

1. Åpne **Innstillinger** nederst i sidemenyen, og velg deretter **Leverandører** for å åpne skjermen **Leverandører**
2. Du ser et rutenett med leverandørkort, der hvert viser leverandørens logo og navn
3. Tilkoblede leverandører viser et grønt merke **Tilkoblet** under navnet
4. Leverandører som ikke er tilgjengelige ennå viser en etikett **Kommer snart**

Hvordan du kobler til avhenger av leverandøren:

| Leverandør | Slik kobler den til |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Ingen innlogging. Kobler til så snart du velger kortet |
| **SignPresenter**, **B1.Church** | Skann en QR-kode eller besøk en nettadresse, og skriv inn en kort kode som vises på TV-en |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | Skann en QR-kode og logg inn på kontoen din på telefonen. Ingen kode å skrive inn |

## Koble til uten autentisering

Lessons.church, Bible Project og Jesus Film Project krever ingen innlogging. Velg kortet, og FreePlay kobler til med en gang, legger leverandøren til i listen **Bla** i sidemenyen, og åpner innholdsleseren.

## Enhetsflyt-autentisering (QR-kode) {#device-flow-authentication-qr-code}

SignPresenter og B1.Church bruker en enhetsflyt, omtrent slik du logger inn i strømmetjenester på en TV:

1. Velg leverandørkortet på skjermen **Leverandører**
2. FreePlay viser en skjerm **Koble til** med leverandørens navn, en QR-kode og en nettadresse, med instruksjonen **Skann QR-koden med telefonen din, eller besøk** adressen **og skriv inn koden nedenfor**
3. Skann QR-koden med telefonen din, eller besøk adressen på en hvilken som helst enhet
4. Skriv inn koden som vises under **Skriv inn denne koden:** på TV-en
5. Fullfør innloggingen på telefonen eller datamaskinen
6. FreePlay oppdager godkjenningen og viser **Tilkoblet!**, og deretter **Laster innholdet ditt...**
7. Innholdsleseren åpnes automatisk

:::info
En pulserende indikator **Venter på bekreftelse** og linjen **Sjekk telefonen din for å bekrefte** viser at FreePlay sjekker om du har godkjent. **Koden utløper om N minutter** teller ned hvor lang tid du har. Hvis den går ut, ser du **Autentiseringskoden er utløpt. Prøv igjen.** Velg **Generer ny kode** for en ny, eller **Avbryt** for å gå tilbake.
:::

Når du kobler til **B1.Church**, kan godkjenningen i B1 Admin også tilordne en planstype til denne TV-en. I så fall åpner FreePlay skjermen for nedlasting av planen i stedet for leseren, og **Dagens plan** vises i sidemenyen. Se [Spille dagens plan](../plan-mode/playing-todays-plan.md).

## Telefoninnlogging (kun QR-kode) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** og **GO! Curriculum** bruker QR-kodeinnlogging uten kode å skrive inn:

1. Velg leverandørkortet på skjermen **Leverandører**
2. FreePlay viser en skjerm **Koble til** med leverandørens navn og en QR-kode: **Skann QR-koden med telefonen din for å gi tilgang. TV-en kobler seg til automatisk når du har godkjent.**
3. Skann QR-koden med telefonen din og logg inn på kontoen din hos leverandøren (Dropbox-kontoen din, Google-kontoen din for Google Drive, Microsoft-kontoen din for OneDrive, eller gocurriculum.com-kontoen din for GO! Curriculum)
4. Godkjenn tilgangen. TV-en viser **Kobler til...**, deretter **Tilkoblet!**, og åpner innholdsleseren

**Koden utløper om N minutter** viser hvor lang tid du har på deg til å fullføre innloggingen. Hvis innloggingen avvises eller går ut, forklarer skjermen hva som skjedde (for eksempel **Autorisasjonsøkten er utløpt. Prøv igjen.**) og tilbyr **Prøv igjen**. Velg **Avbryt** for å gå tilbake til skjermen **Leverandører**.

:::tip
GO! Curriculum viser bare aldersgruppene og videoene som ditt Go-medlemskap inkluderer. Logg inn med kontoen som har kirkens medlemskap.
:::

## Leverandørinnstillinger {#provider-settings}

Når du velger et leverandørkort som viser merket **Tilkoblet**, åpnes skjermen **Leverandørinnstillinger** med leverandørens logo og navn øverst. Hver rad er en bryter du slår av og på med **Velg**:

- **Bla i biblioteket** -- *Vis denne leverandørens innholdsbibliotek i menyen.* Slå av for å skjule leverandøren fra listen **Bla** i sidemenyen uten å koble den fra. Dette er praktisk for en leverandør du bare bruker til kunngjøringer. Slå den på igjen for å bla igjen
- **Auto-last ned dagens leksjon** -- *Bruk denne leverandøren som kilde til dagens leksjon, og last ned filer på forhånd.* Vises bare for **B1.Church**. Se [Spille dagens plan](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Bruk til kunngjøringer** -- *Velg en mappe fra denne leverandøren som skal gå i løkke fra kunngjøringsmenyen.* Når en mappe er valgt, står det **Går i løkke "mappenavn" — N lysbilder lastet ned** på raden. Se [Kunngjøringer](./announcements.md)
- **Se etter oppdateringer til kunngjøringer** -- Vises når en kunngjøringsmappe er valgt. *Last ned nye lysbilder og fjern slettede. Kjører også hver gang appen starter.* Mens den kjører, står det **Sjekker…** på raden, og deretter **Oppdatert — N lysbilder** eller **Kunne ikke oppdatere**
- **Oppdater leverandørkonfigurasjon** -- Bare for en [egendefinert leverandør](#adding-a-custom-provider). Viser filens adresse; velg den for å laste ned den nyeste versjonen av filen. Raden viser **Ser etter konfigurasjonsoppdateringer…**, og deretter **Leverandørkonfigurasjon oppdatert** eller **Kunne ikke oppdatere leverandørkonfigurasjonen. Sjekk tilkoblingen og adressen.**
- **Koble fra** -- Fjern tilkoblingen. Se nedenfor
- **Fjern egendefinert leverandør** -- Bare for en egendefinert leverandør. Fjerner den fra denne TV-en med en gang og går tilbake til skjermen **Leverandører**

Trykk **Tilbake** for å gå tilbake til skjermen **Leverandører**.

## Legge til en egendefinert leverandør {#adding-a-custom-provider}

En kirke eller menighet kan publisere sitt eget mediebibliotek som en leverandørkonfigurasjonsfil: en `.json`-fil på en `https://`-adresse. [Veiledningen for egendefinerte leverandører](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) beskriver formatet.

1. På skjermen **Leverandører** velger du kortet **Legg til leverandør** (*Fra .json-URL*) på slutten av listen
2. Skriv inn filens adresse i **URL til leverandørkonfigurasjon (JSON)** og velg **Legg til leverandør**
3. FreePlay laster inn og sjekker filen. Hvis den ikke klarer det, viser den hvorfor (for eksempel *Kunne ikke laste leverandørkonfigurasjonen fra den URL-en.*), slik at du kan rette adressen og prøve igjen
4. En leverandør som ikke krever innlogging, kobles til med en gang og åpner innholdet. Ellers går FreePlay til leverandørens innloggingsskjerm, på samme måte som for en innebygd leverandør

FreePlay lagrer filen på TV-en, så leverandøren fungerer uten nett. Egendefinerte leverandører viser en merkelapp **Egendefinert** på kortet sitt. Skjermen **Legg til leverandør** lister dem også under **Lagt til egendefinerte leverandører**, hver med en knapp **Fjern** som ber om bekreftelse før den fjerner leverandøren fra denne TV-en.

:::tip
Egendefinerte leverandører lagt til i FreePlay gjelder bare for den TV-en. For at en skal være tilgjengelig for alle menighetens tjenesteplaner i B1 Admin, legger du til samme fil i B1 Admins innstillinger. Se [Legge til en egendefinert leverandør](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Koble fra en leverandør

For å koble fra en leverandør du allerede har koblet til:

1. Gå til skjermen **Leverandører** (**Innstillinger** > **Leverandører**)
2. Velg leverandørkortet som viser merket **Tilkoblet**
3. På skjermen **Leverandørinnstillinger** velger du **Koble fra**

FreePlay spør **Koble fra** etterfulgt av leverandørens navn, og forklarer at TV-en slutter å vise innholdet, inkludert kunngjøringer fra den, til du kobler til igjen. Velg **Koble fra** for å bekrefte, eller **Avbryt** for å beholde den. FreePlay går deretter tilbake til skjermen **Leverandører**. Leverandøren forsvinner fra listen **Bla** i sidemenyen. Hvis du brukte en av dens mapper til kunngjøringer, fjernes også de lysbildene, og hvis B1.Church var kilden til **Dagens plan**, slutter også det.

:::warning
Å koble fra fjerner den lagrede innloggingen fra enheten din. Du må logge inn igjen hvis du vil koble til senere. Innhold du lastet ned fra leverandøren ligger fortsatt under **Innstillinger > Nedlastinger** til du sletter det.
:::

:::info
Leverandører du kobler til på TV-en gjelder bare for den TV-en. Hvis skjermene dine følger en kalender, kobler du til leverandørene en gang i FreePlay Admin i stedet, og alle skjermer kan spille fra dem. Se [Koble til leverandører og lage spillelister](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Relaterte artikler

- **[Bla gjennom og last ned innhold](./browsing-content.md)** - Naviger i mapper og spill av innhold etter tilkobling
- **[Kunngjøringer](./announcements.md)** - Gå i løkke med en mappe med lysbilder fra en tilkoblet leverandør
- **[Oversikt over innholdsleverandører](./index.md)** - Se alle tilgjengelige leverandører
