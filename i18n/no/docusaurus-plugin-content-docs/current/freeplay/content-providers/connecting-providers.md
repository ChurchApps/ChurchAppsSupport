---
title: "Koble til leverandører"
description: "Koble FreePlay til en innholdsleverandør på TV-en med en QR-kode, en engangskode, eller uten innlogging i det hele tatt, og juster deretter leverandørinnstillingene eller koble fra."
---

# Koble til leverandører

<div class="article-intro">

Før du kan bla i innhold fra en leverandør, må du koble til den på TV-en. Offentlige leverandører kobles til med ett trykk. Leverandører som har dine egne filer eller et betalt læreplanmateriell ber deg logge inn fra telefonen eller datamaskinen, slik at du aldri må skrive inn et passord med fjernkontrollen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer og start FreePlay – se [Kom i gang](../getting-started/index.md)
- Ha TV-fjernkontrollen klar for navigering
- For leverandører som krever innlogging, ha telefonen i nærheten og kjenn kontoens innlogging

</div>

:::tip Setter du opp B1 Admin + FreePlay sammen?
Vår **<a href="/guides/freeplay-b1admin" target="_blank">trinn-for-trinn-veiledning</a>** viser hvordan du kobler til B1 Admin, planlegger en leksjon og kobler til FreePlay – alt samlet på ett sted. Åpne den i en ny fane for å følge med.
:::

## Bla gjennom tilgjengelige leverandører

1. Åpne **Innstillinger** nederst i sidemenyen, og velg **Leverandører** for å åpne skjermen **Innholdsleverandører**
2. Du ser et rutenett med leverandørkort, der hvert viser leverandørens logo og navn
3. Tilkoblede leverandører viser et grønt merke **Tilkoblet** under navnet
4. Leverandører som ikke er tilgjengelige ennå, viser en etikett **Kommer snart**

Hvordan du kobler til avhenger av leverandøren:

| Leverandør | Slik kobles den til |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Ingen innlogging. Kobles til så snart du velger kortet |
| **SignPresenter**, **B1.Church** | Skann en QR-kode eller besøk en nettadresse, og skriv inn en kort kode som vises på TV-en |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | Skann en QR-kode og logg inn på kontoen din på telefonen. Ingen kode å skrive inn |

## Koble til uten autentisering

Lessons.church, Bible Project og Jesus Film Project krever ikke innlogging. Velg kortet, så kobler FreePlay seg til med én gang, legger leverandøren til i listen **Browse** i sidemenyen, og åpner innholdsleseren for den.

## Enhetsflyt-autentisering (QR-kode) {#device-flow-authentication-qr-code}

SignPresenter og B1.Church bruker en enhetsflyt, likt som når du logger inn i strømmetjenester på en TV:

1. Velg leverandørkortet på skjermen **Innholdsleverandører**
2. FreePlay viser en skjerm **Koble til** med leverandørens navn, en QR-kode og en nettadresse, med instruksjonen **Scan the QR code with your phone, or visit** adressen **and enter the code below**
3. Skann QR-koden med telefonen, eller besøk adressen på en hvilken som helst enhet
4. Skriv inn koden som vises under **Enter this code:** på TV-en
5. Fullfør innloggingen på telefonen eller datamaskinen
6. FreePlay oppdager godkjenningen og viser **Connected!**, og deretter **Loading your content...**
7. Innholdsleseren åpnes automatisk

:::info
En pulserende indikator **Waiting for confirmation** og linjen **Check your phone to confirm** viser at FreePlay sjekker at du har godkjent. **Code expires in N minutes** teller ned hvor lang tid du har. Hvis den går ut, ser du **Authentication code expired. Please try again.** Velg **Generate New Code** for en ny kode, eller **Cancel** for å gå tilbake.
:::

Når du kobler til **B1.Church**, kan godkjenningen i B1 Admin også tildele en plantype til denne TV-en. I så fall åpner FreePlay skjermen for plannedlasting i stedet for leseren, og **Today's Plan** vises i sidemenyen. Se [Spille av dagens plan](../plan-mode/playing-todays-plan.md).

## Telefoninnlogging (kun QR-kode) {#phone-sign-in-qr-code-only}

**Dropbox**, **OneDrive** og **GO! Curriculum** bruker en QR-kodeinnlogging uten kode å skrive inn:

1. Velg leverandørkortet på skjermen **Innholdsleverandører**
2. FreePlay viser en skjerm **Koble til** med leverandørens navn og en QR-kode: **Scan the QR code with your phone to authorize access. Your TV will connect automatically once you approve.**
3. Skann QR-koden med telefonen og logg inn på kontoen din hos leverandøren (Dropbox-kontoen din, Microsoft-kontoen din for OneDrive, eller gocurriculum.com-kontoen din for GO! Curriculum)
4. Godkjenn tilgangen. TV-en viser **Connecting...**, deretter **Connected!**, og åpner innholdsleseren

**Code expires in N minutes** viser hvor lang tid du har til å fullføre innloggingen. Hvis innloggingen avvises eller går ut, forklarer skjermen hva som skjedde (for eksempel **Authorization session expired. Please try again.**) og tilbyr **Try Again**. Velg **Cancel** for å gå tilbake til skjermen **Content Providers**.

:::tip
GO! Curriculum viser bare aldersgruppene og videoene som Go-medlemskapet ditt inkluderer. Logg inn med kontoen som har menighetens medlemskap.
:::

## Leverandørinnstillinger {#provider-settings}

Når du velger et leverandørkort som viser merket **Tilkoblet**, åpnes skjermen **Leverandørinnstillinger**, med leverandørens logo og navn øverst. Hver rad er en bryter du slår av og på med **Velg**:

- **Bla i biblioteket** – *Vis dette leverandørens innholdsbibliotek i menyen.* Slå den av for å skjule leverandøren fra listen **Browse** i sidemenyen uten å koble fra. Dette er nyttig for en leverandør du bare bruker til kunngjøringer. Slå den på igjen for å bla igjen
- **Last ned dagens leksjon automatisk** – *Bruk denne leverandøren som kilde for dagens leksjon, og forhåndslast filene.* Vises bare for **B1.Church**. Se [Spille av dagens plan](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Bruk til kunngjøringer** – *Velg en mappe fra denne leverandøren som skal gå i loop fra kunngjøringsmenyen.* Når en mappe er valgt, lyder raden **Looping "mappenavn" — N slides downloaded**. Se [Kunngjøringer](./announcements.md)
- **Se etter oppdateringer til kunngjøringer** – *Last ned nye lysbilder og fjern slettede. Kjører også hver gang appen starter.* Mens den kjører, lyder raden **Checking…**, deretter **Up to date — N slides** eller **Could not update**. Vises når en kunngjøringsmappe er valgt
- **Oppdater leverandørkonfigurasjon** – Bare for en [egendefinert leverandør](#adding-a-custom-provider). Viser filens adresse; velg den for å laste ned den nyeste versjonen av filen. Raden viser **Checking for config updates…**, deretter **Provider config updated** eller **Could not refresh provider config. Check your connection and URL.**
- **Koble fra** – Fjern tilkoblingen. Se nedenfor
- **Fjern egendefinert leverandør** – Bare for en egendefinert leverandør. Fjerner den fra denne TV-en med en gang og går tilbake til skjermen **Content Providers**

Trykk **Back** for å gå tilbake til skjermen **Content Providers**.

## Legge til en egendefinert leverandør {#adding-a-custom-provider}

En kirke eller menighet kan publisere sitt eget mediebibliotek som en leverandørkonfigurasjonsfil: en `.json`-fil på en `https://`-adresse. [Veiledningen for egendefinerte leverandører](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) beskriver formatet.

1. På skjermen **Content Providers** velger du kortet **Add Provider** (*From .json URL*) på slutten av listen
2. Skriv inn filens adresse i **Provider Config JSON URL** og velg **Add Provider**
3. FreePlay laster inn og sjekker filen. Hvis det ikke går, vises hvorfor (for eksempel *Could not load the provider config from that URL.*), slik at du kan rette adressen og prøve igjen
4. En leverandør som ikke krever innlogging, kobles til med en gang og åpner innholdet sitt. Ellers går FreePlay til leverandørens påloggingsskjerm, på samme måte som for en innebygd leverandør

FreePlay lagrer filen på TV-en, slik at leverandøren fortsetter å fungere uten nett. Egendefinerte leverandører har en etikett **Custom** på kortet sitt. Skjermen **Add Provider** lister dem også under **Added Custom Providers**, hver med en knapp **Remove** som ber om bekreftelse før leverandøren fjernes fra denne TV-en.

:::tip
Egendefinerte leverandører som legges til i FreePlay, gjelder bare for den TV-en. For å gjøre en leverandør tilgjengelig for alle menighetens tjenesteplaner i B1 Admin, legger du til den samme filen i innstillingene i B1 Admin. Se [Legge til en egendefinert leverandør](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Koble fra en leverandør

For å koble fra en leverandør du allerede har koblet til:

1. Gå til skjermen **Innholdsleverandører** (**Innstillinger** > **Leverandører**)
2. Velg leverandørkortet som viser merket **Tilkoblet**
3. På skjermen **Leverandørinnstillinger** velger du **Koble fra**

FreePlay kobler fra med én gang, uten bekreftelsessteg, og går tilbake til skjermen **Innholdsleverandører**. Leverandøren forsvinner fra listen **Browse** i sidemenyen. Hvis du brukte en av mappene hennes til kunngjøringer, fjernes lysbildene også, og hvis B1.Church var kilden til **Today's Plan**, slutter også det.

:::warning
Frakobling fjerner den lagrede innloggingen fra enheten din. Du må logge inn på nytt hvis du vil koble til igjen senere. Innhold du lastet ned fra leverandøren, blir under **Settings > Downloads** til du sletter det.
:::

:::info
Leverandører du kobler til på TV-en gjelder bare for den TV-en. Hvis skjermene dine følger en kalender, kobler du til leverandørene én gang i FreePlay Admin i stedet, og alle skjermene kan spille fra dem. Se [Koble til leverandører og bygge spillelister](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Relaterte artikler

- **[Bla gjennom og last ned innhold](./browsing-content.md)** - Naviger i mapper og spill av innhold etter tilkobling
- **[Kunngjøringer](./announcements.md)** - Gå i loop med en mappe med lysbilder fra en tilkoblet leverandør
- **[Oversikt over innholdsleverandører](./index.md)** - Se alle tilgjengelige leverandører
