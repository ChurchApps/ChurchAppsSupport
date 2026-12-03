---
title: "Feilsøking i FreePlay"
description: "Løs vanlige problemer med FreePlay-TV-appen: en skjerm for frakobling, en video som ikke spilles av, en utløpt parings- eller innloggingskode, en tom mappe, eller en TV som har mistet timeplanen."
---

# Feilsøking i FreePlay

<div class="article-intro">

De fleste problemer med FreePlay skyldes internettforbindelsen, en utløpt kode eller en fil som ikke ble lastet ned. Denne siden lister meldingene du kan se på TV-en, hva hver av dem betyr, og hva du bør gjøre.

</div>

## TV-en sier «Frakoblet: Internettilgang er ikke tilgjengelig for øyeblikket» {#the-tv-says-offline-internet-access-is-currently-unavailable}

Denne skjermen vises i [Planmodus](../plan-mode/index.md) når FreePlay ikke kan nå internett for å laste inn den gjeldende planen, eller når innlastingen tar mer enn noen få sekunder.

- Hvis planen ble lastet ned tidligere, står det **Du kan fortsatt spille det som ble lastet ned på forhånd.** Trykk på **Start** for å spille det fra lagringen.
- Hvis ingenting er lastet ned, står det **Ingenting er lastet ned for frakoblet avspilling ennå. Sjekk tilkoblingen og prøv igjen.** Koble TV-en til Wi-Fi på nytt, trykk deretter på **Tilbake** for å gå tilbake til skjermen **Innholdsleverandører** og åpne **Dagens plan** igjen.

:::tip
Last ned ukens innhold mens bygget har en god tilkobling. Alt du laster ned, spilles av uten internett på søndag. Se [Nedlastinger og lagring](./downloads-and-storage.md).
:::

## «Videoen kunne ikke lastes» eller «Bildet kunne ikke lastes» {#video-failed-to-load-or-image-failed-to-load}

Under avspilling viser en fil som ikke åpnes denne meldingen med **Hopper til neste element...** i noen sekunder, og deretter går FreePlay videre av seg selv. En video som ikke har startet innen 15 sekunder, behandles på samme måte.

- **Et nedlastet bilde som ikke fungerer**, slettes fra lagringen, slik at neste nedlasting henter en ny kopi. Last ned leksjonen på nytt fra leverandøren.
- **En strømmet video som ikke fungerer**, skyldes vanligvis en treg forbindelse. Last ned innholdet i stedet for å strømme det.
- **På en TV som er koblet til en kalender**, tar FreePlay den defekte filen ut av rotasjonen og laster den ned på nytt av seg selv.

## «Avspillingen mislyktes - trykk tilbake for å gå tilbake»

Avspilleren fikk en feil den ikke klarte å gjenopprette fra. Trykk på **Tilbake** for å forlate avspilleren, og åpne innholdet på nytt. Hvis det samme elementet mislykkes hver gang, sletter du nedlastingen under **Innstillinger > Nedlastinger** og laster den ned på nytt.

## «Planen kunne ikke lastes»

I Planmodus betyr dette at TV-en er koblet til, men at det ikke finnes noen plan å vise. Skjermen legger til **Kontroller at det er planlagt en plan for denne plantypen.** Opprett eller planlegg en plan for den plantypen i B1 Admin, og trykk deretter på **Prøv igjen**.

## En paringskode eller innloggingskode for leverandøren er utløpt

- **Paringskoder for denne skjermen** varer i 15 minutter. FreePlay viser en ny kode av seg selv når den gamle løper ut, og du kan velge **Generer ny kode** når som helst. Skriv alltid inn koden TV-en viser akkurat nå. Se [Koble til en skjerm](../scheduled-mode/pairing-a-screen.md).
- **Innloggingskoder for leverandører** utløper også. Skjermen **Koble til** viser **Kode utløper om N minutter**. Hvis den løper ut, ser du **Autentiseringskoden er utløpt. Prøv igjen.** Velg **Generer ny kode** eller **Prøv igjen**. Se [Koble til leverandører](../content-providers/connecting-providers.md).
- **Kunne ikke generere paringskode** betyr at TV-en ikke kunne nå internett. Sjekk tilkoblingen og velg **Prøv igjen**.

## «Tilkoblingen din til ... er utløpt» {#connection-expired}

Når TV-en åpner en leverandør, og leverandøren nekter å forny innloggingen, viser FreePlay **Tilkoblingen din til (leverandør) er utløpt** og **Koble denne TV-en til igjen for å fortsette å vise innholdet.** Velg **Koble til igjen** for å gå rett til innloggingsskjermen til leverandøren og koble den til igjen. Se [Koble til leverandører](../content-providers/connecting-providers.md).

## «Koden samsvarte ikke med en TV» i FreePlay Admin

De fire bokstavene du skrev inn, samsvarer ikke med noen TV som venter på paring. Sjekk koden på skjermen, og kontroller at den ikke er utløpt. Hvis TV-en allerede har gått videre til en ny kode, bruker du den.

## «Ingen innhold tilgjengelig» i en mappe

Mappen er tom, eller leverandøren returnerte ingenting. Skjermen foreslår **Prøv en annen mappe**. Trykk på **Tilbake** for å gå opp ett nivå og velge en annen mappe. Hvis en leverandør som krever innlogging viser tomme mapper overalt, kobler du den fra og logger inn igjen under **Innstillinger > Leverandører**.

:::info
**GO! Curriculum** viser bare aldersgruppene og videoene som medlemskapet ditt i Go omfatter. En innlogging uten medlemskap ser et tomt bibliotek. Veiledninger for smågrupper er bare tekst og utelates på TV-en.
:::

## Et leverandørkort sier «Kommer snart»

Den leverandøren er ikke tilgjengelig i denne versjonen av FreePlay ennå. Hvis du velger den, vises bare meldingen **Kommer snart**.

## En paret TV viser «Ingenting er planlagt akkurat nå»

TV-en er koblet til en kalender, men ingenting er planlagt for dette øyeblikket, og skjermgruppen har ingen standardløkke. Legg til en plan eller angi en standardløkke i FreePlay Admin. Se [Planlegge kalenderen](../scheduled-mode/scheduling-the-calendar.md). TV-en plukker opp endringen i løpet av omtrent 10 minutter, eller med én gang hvis du starter FreePlay på nytt.

## En paret TV står fast på «Laster ned X av Y filer»

TV-en har ikke fullført nedlastingen av innholdet den trenger. Sjekk at den er på nett og har ledig lagringsplass. Hvis FreePlay Admin viser **N filer mangler** for skjermen, se [Nedlastinger og lagring](./downloads-and-storage.md) for hvordan lav lagringsplass stopper nedlastinger.

## En paret TV gikk tilbake til å vise en paringskode

Noen har koblet skjermen fra i FreePlay Admin, eller paringen er fjernet. Koble den til igjen fra siden **Skjermer**. Se [Koble til en skjerm](../scheduled-mode/pairing-a-screen.md).

## FreePlay åpnet på feil skjerm

- En TV som er koblet til en kalender, åpner alltid den planlagte spilleren, og går tilbake til den når FreePlay kommer tilbake i forgrunnen. Hvis du vil bla i innhold i stedet, trykker du på **Velg** i spilleren og velger **Bla gjennom innhold**. Se [Planlagt avspilling på TV-en](../scheduled-mode/scheduled-playback.md)
- En TV som ikke er paret, åpner den første tilkoblede leverandørens bibliotek, eller skjermen **Innholdsleverandører** når ingenting er tilkoblet

## Finne FreePlay-versjonen din {#finding-your-freeplay-version}

Støtte kan spørre hvilken versjon av FreePlay en TV kjører. Åpne **Innstillinger > Leverandører**. Versjonen vises øverst til høyre på skjermen **Innholdsleverandører**, for eksempel **v1.5.1**. I Planmodus viser nedlastingsskjermen for planen den også. For en TV som er koblet til en kalender, viser FreePlay Admin **App-versjon** i delen **Enhet** for skjermen.

## Relaterte artikler

- **[Kom i gang](./index.md)** - Installasjon og fjernkontroller
- **[Nedlastinger og lagring](./downloads-and-storage.md)** - Administrer hva som er lagret på TV-en
- **[Koble til leverandører](../content-providers/connecting-providers.md)** - Logg inn på en leverandør igjen
