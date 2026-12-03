---
title: "Pare enheten din"
description: "Koble en FreePlay TV til en plantype i B1 Admin med en firebokstavskode som vises på skjermen, og last deretter ned planens medier for avspilling i planmodus."
---

# Pare enheten din

<div class="article-intro">

For å bruke Planmodus parer du TV-en med en plantype i B1 Admin. FreePlay viser en kort paringskode på TV-en. Du skriver inn koden i B1 Admin og velger plantypen som skal følges, og TV-en henter innholdet for den planen automatisk hver uke.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer og start FreePlay. Se [Kom i gang](../getting-started/index.md)
- Ha tilgang til **B1 Admin** på en datamaskin eller telefon for å fullføre paringen

</div>

## Generere paringskoden

1. På TV-en åpner du **Innstillinger** nederst i sidefeltet.
2. Velg **Par til en kalender**.
3. FreePlay viser en firebokstavs paringskode med store bokstaver, ved siden av en QR-kode.
4. Under koden viser en pulserende **Venter på bekreftelse**-indikator at FreePlay venter på at du skal fullføre paringen.

Den samme koden fungerer for [Planlagt modus](../scheduled-mode/index.md) i FreePlay Admin og for Planmodus i B1 Admin. QR-koden og adressen **freeplay.church/pair** på skjermen åpner FreePlay Admin. For Planmodus kan du se bort fra dem og skrive inn koden i B1 Admin som beskrevet nedenfor.

## Skrive inn koden i B1 Admin

1. I B1 Admin går du til **Profil** > **Enheter** og klikker **Legg til skjerm**.
2. Skriv inn de fire bokstavene fra TV-en i **Paringskode**.
3. Under **Vis planer for** velger du plantypen du vil at denne skjermen skal følge, for eksempel «Søndagsgudstjeneste».
4. Lagre.

FreePlay sjekker hvert par sekunder om paringen er fullført. Når B1 Admin bekrefter det, viser TV-en **Tilkoblet!** og går videre til skjermen for nedlasting av planen.

## Laste ned innhold for planen

Etter paringen laster FreePlay inn gjeldende plan for den plantypen. Den viser:

- Navnet på planen og tjenestedatoen
- Navnet på leksjonen, hvis planen inneholder leksjonsinnhold
- En fremdriftsindikator som viser **Laster ned element X av Y**

Når alle mediefilene er lastet ned, vises knappen **Start plan**. Trykk **Velg** på fjernkontrollen for å starte avspillingen.

:::tip
Planen oppdateres automatisk hver time mens denne skjermen er åpen, og igjen hver gang FreePlay starter. Hvis noen oppdaterer planen i løpet av dagen, henter FreePlay endringene av seg selv. Se [Spille av dagens plan](./playing-todays-plan.md) for resten av denne skjermen.
:::

Hvis TV-en ikke kan nå internett, viser FreePlay **Frakoblet: Internettilgang er ikke tilgjengelig for øyeblikket** i stedet. Når planen ble lastet ned tidligere, lar en knapp **Start** deg spille den likevel.

## Hvis paringen mislykkes

Hvis FreePlay ikke kan generere en paringskode (for eksempel på grunn av et nettverksproblem), vises en feilmelding med en knapp for **Prøv igjen**. Sjekk at TV-en er koblet til internett, og prøv igjen.

:::warning
Paringskoder utløper etter 15 minutter. FreePlay viser en ny kode automatisk når den gamle utløper, og du kan velge **Generer ny kode** når som helst. Hvis koden du skrev inn ikke fungerer, bruk den koden TV-en viser nå.
:::

## Relaterte artikler

- **[Oversikt over Planmodus](./index.md)** - Hvordan Planmodus skiller seg fra Planlagt modus
- **[Spille av dagens plan](./playing-todays-plan.md)** - Start planen, hold den oppdatert, og slå av Planmodus
- **[Pare en skjerm](../scheduled-mode/pairing-a-screen.md)** - Par den samme TV-en til en kalender i FreePlay Admin i stedet
- **[Spille av innhold](../content-providers/playing-content.md)** - Kontroller for avspilling
