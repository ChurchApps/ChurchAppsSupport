---
title: "Spille dagens plan"
description: "Bruk skjermen Today's Plan på en FreePlay-TV: last ned gjeldende tjenesteplan, trykk på Start Plan, forstå hvordan den oppdateres, og slå av Plan Mode når du er ferdig."
---

# Spille dagens plan

<div class="article-intro">

Når en TV følger en plantype fra B1 Admin, ligger et punkt **Today's Plan** øverst i sidemenyen. Det åpner nedlastingsskjermen for planen, der FreePlay henter gjeldende plans media, og en frivillig trykker på **Start Plan** når timen begynner. Denne siden dekker denne skjermen, hvordan planen holdes oppdatert, og hvordan du slutter å følge en plan.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Koble TV-en til en plantype i B1 Admin. Se [Koble til enheten din](./device-pairing.md)
- Kontroller at det er planlagt en plan for den plantypen i B1 Admin

</div>

## Skjermen Today's Plan

Velg **Today's Plan** øverst i sidemenyen. FreePlay laster inn gjeldende plan for TV-ens plantype og viser:

- Planens forsidebilde, når den har et
- Planens **tittel** (eller **Service Plan** hvis den ikke har noen) og **service date**
- **Downloading Item X of Y** mens planens filer lagres på TV-en
- Knappen **Start Plan** når alle filene er lastet ned
- FreePlay-versjonsnummeret med liten skrift under

Sidemenyen skjules mens denne skjermen er åpen, slik at planen fyller TV-en. Trykk på **Back** for å åpne den.

:::tip
FreePlay laster også ned gjeldende plan i bakgrunnen hver gang appen starter, så filene er vanligvis klare før du åpner **Today's Plan**.
:::

## Starte avspillingen

1. Vent til **Start Plan** vises.
2. Trykk på **Select** på fjernkontrollen.
3. Spilleren åpnes med planens elementer i rekkefølge. Bruk fjernkontrollen slik som beskrevet i [Spille av innhold](../content-providers/playing-content.md). Trykk på **Up** for å hoppe til et hvilket som helst element, og på **Back** for å gå tilbake til nedlastingsskjermen for planen.

## Hvordan planen holder seg oppdatert

- Mens skjermen **Today's Plan** er åpen, sjekker FreePlay planen på nytt hver time og laster ned det som har endret seg.
- Hver uke, når B1 Admin har en ny gjeldende plan for plantypen, henter TV-en den av seg selv. Ingen trenger å koble TV-en til på nytt.
- Nedlastede planer listes også under **Settings > Downloads**, slik at du kan spille en plan på nytt eller slette den. Se [Nedlastinger og lagring](../getting-started/downloads-and-storage.md).

## Hvis planen ikke laster

- **The plan could not be loaded** med **Make sure a plan is scheduled for this plan type** betyr at B1 Admin ikke har noen gjeldende plan for den plantypen. Planlegg en, og velg deretter **Try Again**.
- **Offline: Internet access is currently unavailable** betyr at TV-en ikke kan nå internett. Hvis planen ble lastet ned tidligere, trykk på **Start** for å spille den likevel. Se [Feilsøking i FreePlay](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable).

## Koble B1.Church til som leverandør {#connecting-b1church-as-a-provider}

Innholdsleverandøren B1.Church tilbyr den samme gjeldende planen uten flyten med koblingskode:

1. Åpne **Settings > Providers** og velg **B1.Church**.
2. Følg trinnene **Connect to B1.Church** på skjermen (skann QR-koden eller besøk adressen som vises, og skriv inn koden). Se [Koble til leverandører](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Hvis godkjenningen i B1 Admin også tildeler en plantype til denne TV-en, viser FreePlay **Connected!** og åpner nedlastingsskjermen for planen. **Today's Plan** vises i sidemenyen fra da av.

Når B1.Church er koblet til, har skjermen **Provider Settings** en bryter **Auto-Download Today's Lesson** (*Use this provider as the source of today's lesson and pre-download files*). Når du slår den på, blir B1.Church kilden til **Today's Plan**, og gjeldende plan lastes ned med en gang. Denne bryteren vises bare for B1.Church, fordi det er den eneste leverandøren på TV-en som kan levere en plan.

## Slå av Plan Mode

Det finnes ingen knapp for å koble fra Plan Mode på TV-en; raden **Pair to a calendar** under **Settings** viser fortsatt **Not paired** mens TV-en følger en plan. For å slutte å følge en plan:

- **I B1 Admin** fjerner du skjermen under **Profile > Devices**. TV-en slutter å motta planer for den plantypen.
- **På TV-en**, hvis B1.Church er koblet til som leverandør, åpner du **Settings > Providers > B1.Church** og slår av **Auto-Download Today's Lesson**. FreePlay glemmer gjeldende plan, og **Today's Plan** forsvinner fra sidemenyen.
- **Koble TV-en til en kalender i stedet.** En TV som er koblet til en kalender, åpner alltid den planlagte spilleren. Se [Koble til en skjerm](../scheduled-mode/pairing-a-screen.md).

## Relaterte artikler

- **[Koble til enheten din](./device-pairing.md)** - Koble TV-en til en plantype med den firebokstavs koden
- **[Spille av innhold](../content-providers/playing-content.md)** - Fjernkontrollen under avspilling
- **[Planlegge kalenderen](../scheduled-mode/scheduling-the-calendar.md)** - Spill gjeldende plan til et fast tidspunkt uten at noen trykker på Start
