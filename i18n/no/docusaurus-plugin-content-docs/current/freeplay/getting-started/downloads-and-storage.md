---
title: "Nedlastinger og lagring"
description: "Se hva FreePlay har lagret på en TV, spill av eller slett nedlastinger fra Innstillinger, og finn ut hvordan FreePlay frigjør plass av seg selv når lagringen blir lav."
---

# Nedlastinger og lagring

<div class="article-intro">

Alt FreePlay spiller av frakoblet, ligger i TV-ens lagring. Skjermen **Downloads** under **Innstillinger** lister leksjonene og mappene du har lagret, lar deg spille dem på nytt uten tilkobling, og lar deg slette dem for å frigjøre plass. FreePlay rydder også opp i gamle nedlastinger av seg selv når enheten blir full.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer FreePlay og start det. Se [Kom i gang](./index.md)
- Last ned noe først, for eksempel en leksjon fra en leverandør. Se [Bla gjennom og last ned innhold](../content-providers/browsing-content.md)

</div>

## Åpne skjermen Downloads

1. Åpne **Innstillinger** nederst i sidemenyen.
2. Velg **Downloads** (raden lyder **Play or delete content saved on this device**).

Skjermen **Downloads** viser et rutenett med kort, tre per rad. Hvert kort har et omslagsbilde (eller et nedlastingsikon når det ikke finnes noe bilde), en tittel og en beskrivelse når det finnes en. Den nyeste nedlastingen står først.

Hvis ingenting er lagret på denne TV-en, står det **No downloads yet** på skjermen.

## Hva som vises her

Skjermen Downloads lister innholdet du lagret med vilje:

- **Leverandørnedlastinger** - En leksjon eller mappe du lastet ned med knappen **Download** fra en innholdsleverandør
- **Planer** - Gjeldende gudstjenesteplan lastet ned i [Planmodus](../plan-mode/index.md)

To typer lagrede filer administreres andre steder og vises ikke i denne listen:

- **Planlagt innhold** - Filer en TV i [Planlagt modus](../scheduled-mode/index.md) laster ned til kalenderen sin. FreePlay legger til og fjerner disse av seg selv når kalenderen endres
- **Lysbilder til kunngjøringer** - Administreres fra leverandørens **Provider Settings**. Se [Kunngjøringer](../content-providers/announcements.md)

:::info
FreePlay sjekker hver nedlasting når skjermen åpnes. Hvis noen av filene i en nedlasting mangler i lagringen, fjernes nedlastingen fra listen. Last den ned igjen fra leverandøren for å få den tilbake.
:::

## Spille av en nedlasting

1. Marker et kort med fjernkontrollen og trykk **Velg**.
2. Spilleren åpnes og spiller innholdet fra lagringen, så det fungerer uten internettforbindelse.
3. Trykk **Back** for å gå tilbake til skjermen **Downloads**.

Se [Spille av innhold](../content-providers/playing-content.md) for fjernkontrollknappene under avspilling.

## Slette en nedlasting

1. Marker kortet du vil fjerne. Et søppelbøtteikon vises i øvre høyre hjørne.
2. Flytt til søppelbøtteikonet og trykk **Velg**. Du kan også holde inne **Velg** på kortet.
3. Filene i nedlastingen fjernes med en gang, og kortet forsvinner. Det er ikke noe bekreftelsessteg.

En slettet leksjon kan lastes ned igjen fra leverandøren når som helst.

## Hvordan FreePlay frigjør plass av seg selv

Når ledig plass faller under omtrent 500 MB, fjerner FreePlay nedlastingene du har spilt av lengst siden, til omtrent 1 GB er ledig igjen. Det fjerner hele leksjoner, aldri halvparten av en, og det fjerner aldri leksjonen det laster ned akkurat nå.

Denne sjekken kjører hver gang FreePlay starter en ny nedlasting, også når en TV i Planlagt modus henter innholdet til kalenderen sin. En TV som er paret med en kalender kan derfor rydde ut gamle leverandørnedlastinger for å gi plass til det som er planlagt.

:::warning
En TV i Planlagt modus slutter å laste ned kalenderinnhold når mindre enn omtrent 300 MB er ledig og ingenting annet kan fjernes. I FreePlay Admin viser en slik skjerm **N files missing**. Slett nedlastinger du ikke trenger lenger, eller flytt til en enhet med mer lagring. Se [Velge en enhet](./choosing-a-device.md).
:::

## Sjekke ledig plass

FreePlay viser ikke lagringstall på TV-en. Enhetens egne innstillinger gjør det, for eksempel under **Settings > My Fire TV > About** på en Fire TV.

For en TV som er paret med en kalender, viser FreePlay Admin også lagringen. Åpne skjermen fra siden **Screens** og se på **Storage** i delen **Device**, der det står **N GB free**. Se [Administrere skjermer og grupper](../scheduled-mode/managing-screens.md).

## Relaterte artikler

- **[Bla gjennom og last ned innhold](../content-providers/browsing-content.md)** - Last ned leksjoner før søndag
- **[Velge en enhet](./choosing-a-device.md)** - Hvorfor lagringsstørrelsen betyr noe når du kjøper en enhet
- **[Planlagt avspilling på TV-en](../scheduled-mode/scheduled-playback.md)** - Hvordan en paret TV laster ned uken som kommer
