---
title: "Administrere skjermer"
description: "Sjekk hvilke FreePlay-TV-er som er online og klare til søndag, gi nytt navn til skjermer, flytt dem til en annen kalender, eller synkroniser dem i FreePlay Admin."
---

# Administrere skjermer

<div class="article-intro">

Siden **Screens** i FreePlay Admin lister opp hver TV som er koblet til menigheten din, med det den spiller nå og om den er klar til søndag. Hver planlagt skjerm følger én kalender, og flere skjermer kan dele en kalender. Du legger til og redigerer kalendere på [Calendars-siden](./scheduling-the-calendar.md).

</div>

## Opplæringsvideo

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på FreePlay Admin på [admin.freeplay.church](https://admin.freeplay.church)
- [Koble til minst én skjerm](./pairing-a-screen.md)

</div>

## Siden Screens

Øverst gir tre tall deg en rask helsesjekk:

- **Online now** - Skjermer som har meldt seg de siste 15 minuttene
- **Ready for Sunday** - Hvor mange planlagte skjermer som har alt lastet ned frem til neste søndag
- **Needs attention** - Skjermer som er frakoblet, mangler filer, eller spiller eldre innhold fordi en leverandør ikke kunne nås. De to siste viser hvor mange hendelser som **couldn't be updated**

Undertittelen under sidetittelen oppsummerer det, for eksempel **4 screens · 2 calendars · First Church**.

Under det bruker du **Search screens** for å finne en skjerm etter etikett, kalender eller hva den spiller. Filterbrikkene begrenser listen til **All**, **Scheduled**, **Manual**, **Needs attention** eller en enkelt kalender. Bytt mellom visningene **Table** og **Grid** med bryteren til høyre. FreePlay Admin husker valget ditt i denne nettleseren.

Hver skjerm viser sin:

- **Label** - Navnet du ga den, med enhetsmodell og FreePlay-versjon under. En skjerm koblet uten etikett vises som **Unnamed screen**
- **Calendar** - Kalenderen en planlagt skjerm følger. Manuelle skjermer viser **—**
- **Mode** - **Scheduled** eller **Manual**
- **Now playing** - Det som vises på skjermen akkurat nå. Manuelle skjermer viser **Manual · controlled with TV remote**
- **Ready through** - Datoen skjermen har lastet ned til. Hvis filer ikke ble lastet ned, viser den **N files missing** i stedet. En ny skjerm viser **Waiting for first sync**, og manuelle skjermer viser **—**
- **Last seen** - Når skjermen sist meldte seg, for eksempel **3 min ago**. En skjerm som ikke har meldt seg på 15 minutter, viser **Offline · 3 hr ago**, og en som aldri har koblet til, viser **Never seen**

Bruk **Present** (bare planlagte skjermer) for å spille skjermens kalender i nettleseren din, eller **Edit** for å endre innstillingene. Klikk på etiketten for å åpne skjermens egen side.

## Lørdags-e-posten {#the-saturday-email}

FreePlay kan sende deg en e-post på lørdag når en skjerm på en kalender ikke er klar til søndag. Den er av til du slår den på:

1. På siden **Screens** klikker du **Saturday email**.
2. Slå på **Send the email**.
3. Under **Who gets it** velger du personene. Bare personer som kan administrere skjermer, er oppført.
4. Klikk **Save**.

Ingenting sendes når alle skjermene er klare.

## Vise en skjerm

Klikk på en skjermetikett for å åpne siden. Til venstre finner du:

- Skjermens etikett, enhetsmodell og FreePlay-versjon, med piller for kalenderen (for eksempel **Lobby calendar**, som åpner den kalenderen) og modusen
- En statuslinje: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, eller **N files missing · last seen ...**
- **Present in browser** (bare planlagte skjermer) - Spill av skjermens kalender i fullskjerm i nettleseren din, slik den ser ut på TV-en. Se [Presenting from a Browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (bare planlagte skjermer) - Be TV-en hente ny innhold fra tilkoblede tredjepartsleverandører (for eksempel nylig lagte filer i Dropbox eller Google Drive) ved neste innsjekking etter 5 minutter
- **Edit** - Endre etiketten, kalenderen eller modusen
- **More** > **Unpair** - Koble fra TV-en. Den går tilbake til å vise en koblingskode
- **Paired** - Datoen TV-en ble koblet til

Resten av siden har disse seksjonene:

- **Now and next** (planlagte skjermer) - Det som spilles nå og til når, etterfulgt av opptil seks kommende elementer fra de neste 7 dagene. Hvis ingenting er planlagt, viser den standardløkken og når neste plan starter, eller **Nothing (screen is dark)**. Klikk **Open Lobby calendar** (oppkalt etter skjermens kalender) for å hoppe til den
- **Manual mode** (manuelle skjermer) - En påminnelse om at noen velger innhold med fjernkontrollen, og at **Edit** bytter skjermen til **Scheduled**
- **Downloads** (planlagte skjermer) - **Ready through** med en dato når alt er lastet ned, eller en tabell over filene som mangler. En skjerm som ikke har meldt seg ennå, sier **This screen hasn't reported its downloads yet**
- **Device** - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (hvor ofte TV-en sjekker inn og gjeldende manifestrevisjon), **Storage** (brukt og ledig), **Last seen** og **Mode**
- **Recent** - Den nyeste aktiviteten skjermen har meldt, opptil ti oppføringer

:::tip
Hvis en skjerm viser manglende filer, sjekk at den er online og har ledig lagringsplass. TV-en laster ned manglende filer selv neste gang den sjekker inn.
:::

## Redigere en skjerm {#editing-a-screen}

1. Klikk på **Edit** ved siden av skjermen, eller på siden dens.
2. Endre **Label**, **Calendar** eller **Mode** (**Scheduled** eller **Manual**).
3. Klikk **Save**.

Når du velger en annen kalender, flyttes skjermen dit. Når du velger **Manual**, slås feltet **Calendar** av, fordi en manuell skjerm ikke følger en kalender. Du kan også lage en kalender herfra med **＋ New calendar…** og et **New calendar name**.

## Relaterte artikler

- **[Pairing a Screen](./pairing-a-screen.md)** - Legg til en ny TV
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Legg til kalendere, velg hva hver enkelt spiller, og standardløkken
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - Hva datoen "Ready through" betyr på selve TV-en
