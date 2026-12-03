---
title: "Planlagt modus"
description: "Sett opp FreePlay-TV-er til å spille spillelister etter en kalender i FreePlay Admin, slik at skjermene starter og stopper av seg selv og fortsetter ved Wi-Fi-brudd."
---

# Planlagt modus

<div class="article-intro">

Planlagt modus lar en FreePlay-TV kjøre seg selv. Du lager spillelister og legger dem i en kalender i **FreePlay Admin** på [admin.freeplay.church](https://admin.freeplay.church). Hver TV koblet til den kalenderen laster ned uken som kommer og spiller det som er planlagt, etter klokken, uten at noen trykker Start. Siden filene allerede er lastet ned, fortsetter avspillingen selv om Wi-Fi-en faller ut.

</div>

:::tip
FreePlay Admin bruker din ChurchApps-innlogging, den samme som du bruker for B1 Admin. Det er ingen egen konto å opprette. Se [Slik finner du rundt i FreePlay Admin](./getting-around-freeplay-admin.md) for hvordan du logger inn og finner frem.
:::

## Slik henger det sammen

FreePlay Admin har fire hovedsider, listet øverst på nettstedet:

- **[Skjermer](./managing-screens.md)** - TV-ene du har koblet til, deres status og **skjermgruppene** de tilhører. Skjermer i en gruppe deler én kalender og én standard-sløyfe
- **[Spillelister](./building-playlists.md)** - Sløyfer med bilder og videoer du velger fra innholdsleverandørene dine
- **[Kalender](./scheduling-the-calendar.md)** - Hva hver skjermgruppe spiller, og når
- **[Leverandører](./building-playlists.md#connecting-providers)** - Innholdskildene spillelistene dine henter fra. Du kobler til hver én én gang for hele kirken

Når ingenting er planlagt, spiller en gruppes skjermer sin **standard-sløyfe**. Hvis gruppen ikke har en standard-sløyfe, blir skjermene svarte.

## Hvordan den skiller seg fra planmodus

- **[Planmodus](../plan-mode/index.md)** følger én tjenesteplantype fra B1 Admin. Noen trykker **Start plan** på TV-en, og leksjonen spilles når de gjør det
- **Planlagt modus** følger en kalender. Innhold starter og stopper til tidspunktene du har satt, så den fungerer godt for skilt i lobbyen, kunngjøringssløyfer og klasserom der leksjonen skal være oppe før noen går inn

En kalenderoppføring kan fortsatt spille en tjenesteplan. Velg plantypen under **Tjenesteplaner** når du legger til en tidsplan, og skjermen spiller hvilken plan som er gjeldende i B1 Admin den uken. Dette inkluderer GO! Curriculum-leksjoner, også de du har tilpasset i planen. Skjermen bruker GO! Curriculum-innloggingen som er koblet til plantypens tjeneste i B1 Admin, eller kirkens GO! Curriculum-tilkobling hvis tjenesten ikke har en.

## Komme i gang {#getting-started}

Helt til du har gjort hvert av disse, viser **Skjermer**-siden en **Kom i gang**-sjekkliste med en lenke for hvert trinn:

1. **Koble til en leverandør** - Koble til Dropbox, OneDrive, Lessons.church eller en annen kilde på **Leverandører**-siden
2. **Lag en spilleliste** - Velg bilder og videoer fra en leverandør
3. **Legg den i kalenderen** - Velg hva som spilles når, eller sett en standard-sløyfe for gruppen
4. **Koble til en skjerm** - Skriv inn den firebokstavskoden som vises på TV-en

Klikk **Skjul** for å lukke sjekklisten.

:::tip
Trykk **Ctrl+K** (**⌘K** på en Mac), trykk på **/**, eller klikk på søkefeltet i toppteksten, for å åpne kommandopaletten. Se [Slik finner du rundt i FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette). Derfra kan du hoppe til en hvilken som helst side eller starte en handling som **Koble til skjerm**, **Legg til spilleliste** eller **Legg til tidsplan**.
:::

## I denne delen

- **[Slik finner du rundt i FreePlay Admin](./getting-around-freeplay-admin.md)** - Logg inn, finn de fire sidene, og bruk kommandopaletten
- **[Koble til en skjerm](./pairing-a-screen.md)** - Vis koden på TV-en og koble den til i FreePlay Admin
- **[Administrere skjermer og grupper](./managing-screens.md)** - Sjekk status og nedlastinger, og organiser skjermer i grupper
- **[Koble til leverandører og lage spillelister](./building-playlists.md)** - Koble til innholdskilder og lag sløyfer med bilder og videoer
- **[Planlegge kalenderen](./scheduling-the-calendar.md)** - Bestem hva som spilles når, og hva som skjer når det er ferdig tidlig
- **[Planlagt avspilling på TV-en](./scheduled-playback.md)** - Hva TV-en gjør av seg selv, og hvordan du bruker fjernkontrollen under avspilling
