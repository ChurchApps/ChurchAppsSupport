---
title: "Kunngjøringer"
description: "Gjenta en mappe med lysbilder på FreePlay TV til lobby- eller forhåndsklasse-kunngjøringer: velg en leverandørmappe, hold den synkronisert og slå den av når du er ferdig."
---

# Kunngjøringer

<div class="article-intro">

FreePlay kan spille en mappe med kunngjøringslysbilder i loop på TV-en din — for eksempel i lobbyen eller før timen begynner. Du velger en mappe fra en av de tilkoblede innholdsleverandørene dine, FreePlay laster ned lysbildene til enheten, og et **Kunngjøringer**-element vises i sidefeltet slik at du kan starte loopen når som helst.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Koble til en innholdsleverandør](./connecting-providers.md) som har kunngjøringslysbildene dine, for eksempel Dropbox eller OneDrive
- Legg bildene eller videoene du vil ha i loop i én mappe hos den leverandøren

</div>

## Velge mappen for kunngjøringer

1. Åpne **Innstillinger** nederst i sidefeltet, og velg deretter **Leverandører**
2. Velg den tilkoblede leverandøren som har lysbildene dine (den viser et merke for **Tilkoblet**) for å åpne **Leverandørinnstillinger**
3. Velg **Bruk for kunngjøringer**
4. Nettleseren **Velg mappen for kunngjøringer** åpnes. Gå gjennom mappene til du finner den med lysbildene dine, og velg deretter den mappen (eller en hvilken som helst fil inni den)
5. FreePlay laster ned lysbildene og går tilbake til **Leverandørinnstillinger**, der raden nå leser **Looper «*mappenavn*» -- *antall* lysbilder lastet ned**

Bare én mappe brukes til kunngjøringer om gangen. Hvis du velger en mappe fra en annen leverandør, erstattes den forrige.

## Spille av kunngjøringer

Når lysbildene er lastet ned, vises et **Kunngjøringer**-element nær toppen av sidefeltet (under **Dagens plan**, hvis TV-en din viser den). Velg det for å starte loopen.

- Bilder blir på skjermen i 15 sekunder, med mindre leverandøren gir filen sin egen varighet
- Videoer spilles til slutten før de går videre til neste lysbilde
- Etter det siste lysbildet starter loopen på nytt fra det første
- Hvis mappen har én enkelt video, gjentas den på stedet

Loopen spilles fra filene som er lagret på enheten, så den fortsetter å kjøre uten internettforbindelse. Du kan bruke de samme fjernkontrollene som for alt annet innhold — se [Spille av innhold](./playing-content.md). Trykk på **Back** for å stoppe loopen; FreePlay åpner skjermbildet **Downloads**, og sidefeltet er ett **Back**-trykk til.

## Oppdatere lysbildene

FreePlay sjekker kunngjøringsmappen hver gang appen starter, laster ned eventuelle nye lysbilder og fjerner lysbilder som er slettet fra mappen.

For å sjekke med en gang, åpne leverandørens **Leverandørinnstillinger** og velg **Sjekk for oppdateringer av kunngjøringer**. Raden viser **Oppdatert** med antall lysbilder når den er ferdig.

:::info
Hvis FreePlay ikke kan nå leverandøren, eller mappen kommer tilbake tom, fortsetter den å spille lysbildene den allerede har. For å slutte å bruke kunngjøringer helt, slå dem av som beskrevet nedenfor.
:::

:::warning
Et lysbilde som er erstattet med en ny versjon under samme filnavn, lastes ikke ned på nytt. For å endre et lysbilde, legg det til som en ny fil og slett det gamle.
:::

## Slå av kunngjøringer

Åpne leverandørens **Leverandørinnstillinger** og velg **Bruk for kunngjøringer** igjen. FreePlay slutter å bruke mappen, sletter de nedlastede lysbildene fra enheten og fjerner **Kunngjøringer** fra sidefeltet.

Hvis du kobler fra leverandøren, slås også kunngjøringer som kom fra den av.

## Relaterte artikler

- **[Koble til leverandører](./connecting-providers.md)** - Koble til leverandøren som har lysbildene dine
- **[Bla gjennom og last ned innhold](./browsing-content.md)** - Bla gjennom en leverandørs mapper og spill av innhold på forespørsel
- **[Spille av innhold](./playing-content.md)** - Spillerkontroller for TV-fjernkontrollen din
