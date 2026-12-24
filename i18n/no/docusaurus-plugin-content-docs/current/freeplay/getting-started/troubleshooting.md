---
title: "Feilsøking i FreePlay"
description: "Løs vanlige problemer i FreePlay-TV-appen: en skjerm for frakoblet modus, en video som ikke spilles av, en utløpt paringskode eller innloggingskode, en tom mappe, eller en TV som har mistet tidsplanen sin."
---

# Feilsøking i FreePlay

<div class="article-intro">

De fleste FreePlay-problemer skyldes internettforbindelsen, en utløpt kode eller en fil som ikke ble lastet ned. Denne siden lister opp meldingene du kan se på TV-en, hva hver av dem betyr, og hva du bør gjøre med dem.

</div>

## TV-en sier "Du er frakoblet" {#the-tv-says-youre-offline}

Denne skjermen vises i [Planmodus](../plan-mode/index.md) når FreePlay ikke kan nå internett for å laste inn gjeldende plan, eller når innlastingen tar mer enn noen få sekunder.

- Hvis planen ble lastet ned tidligere, sier skjermen **Du kan fortsatt spille det som ble lastet ned på forhånd.** Trykk på **Spill av nedlastet innhold** for å spille det fra lagringen.
- Hvis ingenting er lastet ned, står det **Ingenting er lastet ned for frakoblet avspilling ennå. Sjekk tilkoblingen og prøv igjen.** Koble TV-en til Wi-Fi igjen, og trykk deretter på **Tilbake** for å gå tilbake til appen og åpne **Dagens plan** fra sidemenyen igjen.

:::tip
Last ned ukens innhold mens bygget har god forbindelse. Alt du laster ned spilles uten internett på søndag. Se [Nedlastinger og lagring](./downloads-and-storage.md).
:::

## «Can't connect to ...» {#cant-connect}

Når du åpner en leverandør og den ikke svarer, viser TV-en **Can't connect to (provider)** og **Check this TV's internet connection. If other apps work, (provider) may be down. Try again in a few minutes.**

- Velg **Try Again** når tilkoblingen er tilbake.
- Velg **Open Downloads** for å spille av noe som allerede er lagret på TV-en. Denne knappen vises bare når TV-en har nedlastinger.

En leksjon du allerede har lastet ned, åpnes fortsatt fra TV-ens lagring.

På en [TV koblet til en kalender](../scheduled-mode/scheduled-playback.md) er meldingen **Can't connect to load what's scheduled right now. This TV will keep trying.** Du trenger ikke trykke på noe; den fortsetter når tilkoblingen kommer tilbake.

## «Couldn't check for a newer plan» {#couldnt-check-for-a-newer-plan}

TV-en kunne ikke nå planen, så den tilbyr den som allerede er lagret på den. Du kan spille den planen som vanlig. Den kan mangle endringer som er gjort siden TV-en sist sjekket.

## Noen filer ble ikke lastet ned {#some-files-didnt-download}

Når filer ikke lastes ned, sier plan- eller innholdsskjermen hvor mange. Velg **Retry Download** for å prøve dem på nytt, eller **Play Anyway** for å starte nå. De manglende filene strømmes, så de krever en tilkobling.

## "Video kunne ikke lastes" eller "Bilde kunne ikke lastes" {#video-failed-to-load-or-image-failed-to-load}

Under avspilling viser en fil som ikke åpnes denne meldingen med **Hopper til neste element...** i noen sekunder, og deretter går FreePlay videre av seg selv. En video som ikke har startet innen 15 sekunder behandles på samme måte.

- **Et nedlastet bilde som feiler** slettes fra lagringen, slik at neste nedlasting henter en ny kopi. Last ned leksjonen på nytt fra leverandøren.
- **En strømmet video som mister tilkoblingen** viser **Reconnecting...** og fortsetter der den slapp. FreePlay prøver i ett til to minutter før den går videre.
- **En strømmet video som aldri starter** skyldes vanligvis en treg tilkobling. Last ned innholdet i stedet for å strømme det.
- **På en TV som er paret med en kalender** fjerner FreePlay den dårlige filen fra rotasjonen og laster den ned på nytt av seg selv.

## "Avspilling mislyktes - trykk tilbake for å gå tilbake"

Spilleren fikk en feil den ikke kunne gjenopprette fra. Trykk på **Tilbake** for å forlate spilleren, og åpne deretter innholdet igjen. Hvis samme element feiler hver gang, slett nedlastingen fra **Innstillinger > Nedlastinger** og last den ned på nytt.

## "Planen kunne ikke lastes"

I Planmodus betyr dette at TV-en er paret, men det finnes ingen plan å vise. Skjermen legger til **Sørg for at en plan er planlagt for denne plantypen.** Opprett eller planlegg en plan for den plantypen i B1 Admin, og trykk deretter på **Prøv igjen**.

## En paringskode eller innloggingskode har utløpt

- **Koder for å pare denne skjermen med en kalender** gjelder i 15 minutter. FreePlay viser en ny kode av seg selv når den gamle utløper, og du kan velge **Generer ny kode** når som helst. Skriv alltid inn koden TV-en viser akkurat nå. Se [Pare en skjerm](../scheduled-mode/pairing-a-screen.md).
- **Innloggingskoder for leverandører** utløper også. Skjermen **Koble til** viser **Koden utløper om N minutter**. Hvis den går ut, ser du **Autentiseringskoden er utløpt. Prøv igjen.** Velg **Generer ny kode** eller **Prøv igjen**. Se [Koble til leverandører](../content-providers/connecting-providers.md).
- **Kunne ikke generere paringskode** betyr at TV-en ikke kunne nå internett. Sjekk tilkoblingen og velg **Prøv igjen**.

## "Tilkoblingen din til ... har utløpt" {#connection-expired}

Når TV-en åpner en leverandør og leverandøren nekter å forny innloggingen, viser FreePlay **Tilkoblingen din til (leverandør) har utløpt** og **Par denne TV-en på nytt for å fortsette å vise innholdet**. Velg **Par på nytt** for å gå rett til leverandørens innloggingsskjerm og koble til igjen. Se [Koble til leverandører](../content-providers/connecting-providers.md).

## "Den koden samsvarte ikke med en TV" i FreePlay Admin

De fire bokstavene du skrev inn samsvarer ikke med en TV som venter på å bli paret. Sjekk koden på skjermen, og kontroller at den ikke har utløpt. Hvis TV-en allerede har gått videre til en ny kode, bruk den.

## "Ingen innhold tilgjengelig" i en mappe

Mappen er tom, eller leverandøren returnerte ingenting. Skjermen sier **Denne mappen er tom. Trykk på Tilbake for å velge en annen.** Trykk på **Tilbake** for å gå ett nivå opp og velge en annen mappe. Hvis en leverandør som krever innlogging viser tomme mapper overalt, koble den fra og logg inn på nytt fra **Innstillinger > Leverandører**.

:::info
**GO! Curriculum** lister bare opp aldersgruppene og videoene som Go-medlemskapet ditt inkluderer. En innlogging uten medlemskap ser et tomt bibliotek. Små gruppeguider er bare tekst og utelates på TV-en.
:::

## Et leverandørkort sier "Kommer snart"

Den leverandøren er ikke tilgjengelig i denne versjonen av FreePlay ennå. Hvis du velger den, vises bare en melding **Kommer snart**.

## En paret TV viser "Ingenting er planlagt akkurat nå"

TV-en er paret med en kalender, men ingenting er planlagt for dette øyeblikket, og kalenderen har ingen standardløkke. Legg til en hendelse eller angi en standardløkke i FreePlay Admin. Se [Planlegge kalenderen](../scheduled-mode/scheduling-the-calendar.md). TV-en fanger opp endringen innen omtrent 5 minutter, eller med en gang hvis du starter FreePlay på nytt.

## En paret TV står fast på "Laster ned X av Y filer"

TV-en har ikke fullført nedlastingen av innholdet den trenger. Sørg for at den er på nettet og har ledig lagringsplass. Hvis FreePlay Admin viser **N filer mangler** for skjermen, se [Nedlastinger og lagring](./downloads-and-storage.md) for hvordan lav lagringsplass stopper nedlastinger.

## En paret TV gikk tilbake til å vise en paringskode

Noen fjernet paringen av skjermen i FreePlay Admin, eller paringen ble fjernet. Par den igjen fra siden **Skjermer**. Se [Pare en skjerm](../scheduled-mode/pairing-a-screen.md).

## FreePlay åpnet på feil skjerm

- En TV som er paret med en kalender åpner alltid den planlagte spilleren, og går tilbake til den hver gang FreePlay kommer tilbake i forgrunnen. For å bla i innhold i stedet trykker du på **Velg** i spilleren og velger **Bla i innhold**. Se [Planlagt avspilling på TV-en](../scheduled-mode/scheduled-playback.md)
- En TV som ikke er paret åpner det første tilkoblede leverandørbiblioteket, eller skjermen **Leverandører** når ingenting er tilkoblet

## Finne FreePlay-versjonen din {#finding-your-freeplay-version}

Støtte kan spørre hvilken versjon av FreePlay en TV kjører. Åpne **Innstillinger > Leverandører**. Versjonen vises øverst til høyre på skjermen **Leverandører**, for eksempel **v1.5.1**. I Planmodus viser skjermen for nedlasting av planen den også. For en TV som er paret med en kalender lister FreePlay Admin **App-versjon** i **Enhet**-seksjonen for skjermen.

## Når FreePlay oppdaterer seg selv {#when-freeplay-updates-itself}

De fleste forbedringer av FreePlay kommer av seg selv. TV-en ser etter en oppdatering hver dag, laster den ned i bakgrunnen, og installerer den bare når TV-en er inaktiv: ingen har brukt den på noen minutter, ingenting spilles eller lastes ned, ingenting er planlagt de neste 30 minuttene, og det er ikke dagen for planen den er koblet til. FreePlay starter på nytt et øyeblikk og kommer tilbake til vanlig skjerm. En TV som aldri er inaktiv, får oppdateringen neste gang FreePlay starter.

Større oppdateringer kommer via TV-ens appbutikk, så la automatiske appoppdateringer være slått på der.

## Relaterte artikler

- **[Komme i gang](./index.md)** - Installasjon og fjernkontroller
- **[Nedlastinger og lagring](./downloads-and-storage.md)** - Administrer det som er lagret på TV-en
- **[Koble til leverandører](../content-providers/connecting-providers.md)** - Logg inn hos en leverandør på nytt
