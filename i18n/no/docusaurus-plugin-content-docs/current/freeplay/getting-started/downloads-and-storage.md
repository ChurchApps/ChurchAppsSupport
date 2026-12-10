---
title: "Nedlastinger og lagring"
description: "Se hva FreePlay har lagret på en TV, spill av eller slett nedlastinger fra Settings, og lær hvordan FreePlay frigjør plass av seg selv når lagringen blir lav."
---

# Nedlastinger og lagring

<div class="article-intro">

Alt FreePlay spiller av offline ligger i TV-ens lagring. Skjermen **Downloads** under **Settings** lister leksjonene og mappene du har lagret, lar deg spille dem på nytt uten tilkobling, og lar deg slette dem for å frigjøre plass. FreePlay rydder også opp i gamle nedlastinger av seg selv når enheten blir full.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer FreePlay og start det. Se [Kom i gang](./index.md)
- Last ned noe først, for eksempel en leksjon fra en leverandør. Se [Bla gjennom og laste ned innhold](../content-providers/browsing-content.md)

</div>

## Åpne skjermen Downloads

1. Åpne **Settings** nederst i sidepanelet.
2. Velg **Downloads** (raden leser **Play or delete content saved on this device**).

Skjermen **Downloads** viser et rutenett med kort, tre på hver rad. Hvert kort har et omslagsbilde (eller et nedlastingsikon når det ikke finnes et bilde), en tittel og en beskrivelse når den finnes. En nedlastet Lessons.church-leksjon viser leksjonens omslag og navn, med klasserommet under. Den nyeste nedlastingen står først.

Hvis ingenting er lagret på denne TV-en, står det **No downloads yet** på skjermen.

## Hva som vises her

Skjermen Downloads viser innholdet du har lagret med vilje:

- **Leverandørnedlastinger** - En leksjon eller mappe du lastet ned med knappen **Download** fra en innholdsleverandør
- **Planer** - Den gjeldende gudstjenesteplanen lastet ned i [Plan Mode](../plan-mode/index.md)

To typer lagrede filer håndteres andre steder og vises ikke i denne listen:

- **Planlagt innhold** - Filer en TV i [Scheduled Mode](../scheduled-mode/index.md) laster ned for sin kalender. FreePlay legger til og fjerner disse av seg selv når kalenderen endres
- **Kunngjøringslysbilder** - Håndteres fra leverandørens **Provider Settings**. Se [Kunngjøringer](../content-providers/announcements.md)

:::info
FreePlay sjekker hver nedlasting når skjermen åpnes. Hvis noen av filene i en nedlasting mangler i lagringen, fjernes nedlastingen fra listen. Last den ned på nytt fra leverandøren for å få den tilbake.
:::

## Spille av en nedlasting

1. Marker et kort med fjernkontrollen og trykk på **Select**.
2. Avspilleren åpner og spiller innholdet fra lagringen, så det fungerer uten internettforbindelse.
3. Trykk på **Back** for å gå tilbake til skjermen **Downloads**.

Se [Spille av innhold](../content-providers/playing-content.md) for fjernkontrollen under avspilling.

## Slette en nedlasting

1. Marker kortet du vil fjerne. Et søppelbøtteikon med **Hold OK to delete** vises i det øverste høyre hjørnet.
2. Trykk og hold inne **Select** (OK) på kortet. På en berøringsskjerm kan du trykke på søppelbøtta i stedet.
3. FreePlay ber deg bekrefte. Velg **Delete** for å fjerne filene i nedlastingen, eller **Cancel** for å beholde den. Kortet forsvinner når det er slettet.

En slettet leksjon kan lastes ned på nytt fra leverandøren når som helst.

## Hvordan FreePlay frigjør plass av seg selv

Når ledig plass faller under omtrent 500 MB, fjerner FreePlay nedlastingene du har spilt av lengst tid siden, til omtrent 1 GB er ledig igjen. Det fjerner hele leksjoner, aldri halve, og det fjerner aldri leksjonen som lastes ned akkurat nå.

Denne sjekken kjører hver gang FreePlay starter en ny nedlasting, også når en TV i Scheduled Mode henter innholdet for kalenderen sin. En TV som er koblet til en kalender kan dermed rydde gamle leverandørnedlastinger for å gi plass til det som er planlagt.

:::warning
En TV i Scheduled Mode slutter å laste ned kalenderinnhold når det er mindre enn omtrent 300 MB ledig og ingenting annet kan fjernes. I FreePlay Admin viser en slik skjerm **N files missing**. Slett nedlastinger du ikke lenger trenger, eller flytt til en enhet med mer lagringsplass. Se [Velge en enhet](./choosing-a-device.md).
:::

## Sjekke ledig plass

FreePlay viser ikke lagringstall på TV-en. Enhetens egne innstillinger viser dem, for eksempel under **Settings > My Fire TV > About** på en Fire TV.

For en TV koblet til en kalender viser også FreePlay Admin lagringen. Åpne skjermen fra siden **Screens** og se på **Storage** i delen **Device**, som viser **N GB free**. Se [Administrere skjermer](../scheduled-mode/managing-screens.md).

## Relaterte artikler

- **[Bla gjennom og last ned innhold](../content-providers/browsing-content.md)** - Last ned leksjoner før søndag
- **[Velge en enhet](./choosing-a-device.md)** - Hvorfor lagringsstørrelse er viktig når du kjøper en enhet
- **[Planlagt avspilling på TV-en](../scheduled-mode/scheduled-playback.md)** - Hvordan en sammenkoblet TV laster ned uken som kommer
