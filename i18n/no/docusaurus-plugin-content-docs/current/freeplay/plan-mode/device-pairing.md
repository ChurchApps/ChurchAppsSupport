---
title: "Koble til enheten din"
description: "Koble en FreePlay-TV til en plantype i B1 Admin ved hjelp av en firebokstavskode som vises på skjermen, og last deretter ned planens medier for avspilling i Plan Mode."
---

# Koble til enheten din

<div class="article-intro">

For å bruke Plan Mode kobler du TV-en til en plantype i B1 Admin. FreePlay viser en kort paringskode på TV-en. Du skriver inn koden i B1 Admin og velger plantypen som skal følges, og TV-en henter innholdet for den planen automatisk hver uke.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer og start FreePlay. Se [Kom i gang](../getting-started/index.md)
- Ha tilgang til **B1 Admin** på en datamaskin eller telefon for å fullføre paringen

</div>

## Generere paringskoden

1. På TV-en åpner du **Settings** nederst i sidepanelet.
2. Velg **Pair to a calendar**.
3. FreePlay viser en firebokstavskode med store bokstaver, ved siden av en QR-kode.
4. Under koden viser en pulserende indikator **Waiting for confirmation** at FreePlay venter på at du skal fullføre paringen.

Den samme koden fungerer for [Scheduled Mode](../scheduled-mode/index.md) i FreePlay Admin og for Plan Mode i B1 Admin. QR-koden og adressen **freeplay.church/pair** på skjermen åpner FreePlay Admin. For Plan Mode kan du ignorere dem og skrive inn koden i B1 Admin som beskrevet nedenfor.

## Skrive inn koden i B1 Admin

1. I B1 Admin går du til **Profile** > **Devices** og klikker på **Add Screen**.
2. Skriv inn de fire bokstavene fra TV-en i **Pairing Code**.
3. Under **Show Plans For** velger du plantypen du vil at denne skjermen skal følge, for eksempel «Sunday Service».
4. Lagre.

FreePlay sjekker hvert par sekunder om paringen er gjort. Når B1 Admin bekrefter den, viser TV-en **Connected!** og går videre til skjermen for nedlasting av planen.

## Laste ned planinnhold

Etter paringen laster FreePlay den gjeldende planen for den plantypen. Den viser:

- Planens navn og tjenestedato
- Leksjonsnavnet, hvis planen inneholder leksjonsinnhold
- En fremdriftsindikator som viser **Downloading item X of Y**

Når alle mediefilene er lastet ned, vises knappen **Start Plan**. Trykk **Select** på fjernkontrollen for å starte avspillingen.

:::tip
Planen oppdateres automatisk hver time mens denne skjermen er åpen, og igjen hver gang FreePlay starter. Hvis noen oppdaterer planen i løpet av dagen, henter FreePlay endringene av seg selv. Se [Spille dagens plan](./playing-todays-plan.md) for resten av denne skjermen.
:::

Hvis TV-en ikke får kontakt med internett, viser FreePlay **You're offline** og **Internet access is currently unavailable** i stedet. Når planen ble lastet ned tidligere, lar knappen **Play Downloaded Content** deg spille den likevel.

## Hvis paringen mislykkes

Hvis FreePlay ikke kan generere en paringskode (for eksempel på grunn av et nettverksproblem), ser du en feilmelding med en knapp **Try Again**. Sørg for at TV-en er koblet til internett, og prøv igjen.

:::warning
Paringskoder utløper etter 15 minutter. FreePlay viser en ny kode av seg selv når den gamle går ut, og du kan velge **Generate New Code** når som helst. Hvis koden du skrev inn ikke fungerer, bruk den TV-en viser nå.
:::

## Relaterte artikler

- **[Oversikt over Plan Mode](./index.md)** - Hvordan Plan Mode skiller seg fra Scheduled Mode
- **[Spille dagens plan](./playing-todays-plan.md)** - Start planen, hold den oppdatert, og slå av Plan Mode
- **[Koble til en skjerm](../scheduled-mode/pairing-a-screen.md)** - Koble samme TV til en kalender i FreePlay Admin i stedet
- **[Spille av innhold](../content-providers/playing-content.md)** - Avspillerkontroller for planavspilling
