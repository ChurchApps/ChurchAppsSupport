---
title: "Spille dagens plan"
description: "Bruk skjermen Dagens plan på en FreePlay-TV: last ned gjeldende gudstjenesteplan, trykk Start plan, forstå hvordan den oppdateres, og slå av Planmodus når du er ferdig."
---

# Spille dagens plan

<div class="article-intro">

Når en TV følger en planttype fra B1 Admin, sitter et element **Dagens plan** øverst i sidemenyen. Det åpner skjermen for nedlasting av planen, der FreePlay henter mediene til gjeldende plan, og en frivillig trykker på **Start plan** når timen begynner. Denne siden dekker den skjermen, hvordan planen holdes oppdatert, og hvordan du slutter å følge en plan.

</div>

## Opplæringsvideo

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Par TV-en med en planttype i B1 Admin. Se [Pare enheten din](./device-pairing.md)
- Sørg for at en plan er planlagt for den planttypen i B1 Admin

</div>

## Skjermen Dagens plan

Velg **Dagens plan** øverst i sidemenyen. FreePlay laster inn gjeldende plan for TV-ens planttype og viser:

- Planens forsidebilde, hvis den har et
- Planens **tittel** (eller **Gudstjenesteplan** hvis den ikke har en) og dens **tjenestedato**
- **Laster ned element X av Y** mens planens filer lagres på TV-en
- Knappen **Start plan** når alle filene er lastet ned
- FreePlay-versjonsnummeret med liten skrift nederst

Sidemenyen skjules mens denne skjermen er åpen, slik at planen fyller hele TV-en. Trykk på **Tilbake** for å åpne den.

:::tip
FreePlay laster også ned gjeldende plan i bakgrunnen hver gang appen starter, så filene er vanligvis klare før du åpner **Dagens plan**.
:::

## Starte avspillingen

1. Vent til **Start plan** vises.
2. Trykk på **Velg** på fjernkontrollen.
3. Spilleren åpnes med planens elementer i rekkefølge. Bruk fjernkontrollen slik som beskrevet i [Spille av innhold](../content-providers/playing-content.md). Trykk **Opp** for å hoppe til et hvilket som helst element, og **Tilbake** for å gå tilbake til skjermen for nedlasting av planen.

## Hvordan planen holdes oppdatert

- Mens skjermen **Dagens plan** er åpen, sjekker FreePlay planen på nytt hver time og laster ned alt som har endret seg.
- Hver uke, når B1 Admin har en ny gjeldende plan for planttypen, henter TV-en den av seg selv. Ingen trenger å pare TV-en på nytt.
- Nedlastede planer listes også under **Innstillinger > Nedlastinger**, slik at du kan spille en plan på nytt eller slette den. Se [Nedlastinger og lagring](../getting-started/downloads-and-storage.md).

## Hvis planen ikke lastes

- Hvis TV-en allerede har en lagret plan, tilbyr den den med merknaden **Couldn't check for a newer plan. This is the one saved on this TV.**
- **Planen kunne ikke lastes** med **Sørg for at en plan er planlagt for denne planttypen** betyr at B1 Admin ikke har en gjeldende plan for den planttypen. Planlegg en, og velg deretter **Prøv igjen**.
- **Du er frakoblet** (**Internettilgang er for øyeblikket utilgjengelig**) betyr at TV-en ikke kan nå internett. Hvis planen ble lastet ned tidligere, trykk på **Spill av nedlastet innhold** for å spille den likevel. Se [Feilsøking i FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## Koble til B1.Church som leverandør {#connecting-b1church-as-a-provider}

Innholdsleverandøren B1.Church tilbyr den samme gjeldende planen uten paringskodeflyten:

1. Åpne **Innstillinger > Leverandører** og velg **B1.Church**.
2. Følg trinnene **Koble til B1.Church** på skjermen (skann QR-koden eller besøk adressen som vises, og skriv inn koden). Se [Koble til leverandører](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Hvis godkjenningen i B1 Admin også tilordner en planttype til denne TV-en, viser FreePlay **Tilkoblet!** og åpner skjermen for nedlasting av planen. **Dagens plan** vises i sidemenyen fra da av.

Når B1.Church er tilkoblet, har skjermen **Leverandørinnstillinger** en bryter **Auto-last ned dagens leksjon** (*Bruk denne leverandøren som kilde til dagens leksjon, og last ned filer på forhånd*). Hvis du slår den på, blir B1.Church kilden til **Dagens plan**, og gjeldende plan lastes ned med en gang. Denne bryteren vises bare for B1.Church, fordi det er den eneste leverandøren på TV-en som kan levere en plan.

## Slå av Planmodus

Det finnes ingen knapp for å fjerne paringen av Planmodus på TV-en; raden **Par til en kalender** under **Innstillinger** fortsetter å vise **Ikke paret** mens TV-en følger en plan. For å slutte å følge en plan:

- **I B1 Admin** fjerner du skjermen fra **Profil > Enheter**. TV-en slutter å motta planer for den planttypen.
- **På TV-en**, hvis B1.Church er tilkoblet som leverandør, åpner du **Innstillinger > Leverandører > B1.Church** og slår av **Auto-last ned dagens leksjon**. FreePlay glemmer gjeldende plan, og **Dagens plan** forsvinner fra sidemenyen.
- **Par TV-en med en kalender i stedet.** En TV som er paret med en kalender åpner alltid den planlagte spilleren. Se [Pare en skjerm](../scheduled-mode/pairing-a-screen.md).

## Relaterte artikler

- **[Pare enheten din](./device-pairing.md)** - Par TV-en med en planttype med den firesifrede koden
- **[Spille av innhold](../content-providers/playing-content.md)** - Fjernkontroller under avspilling
- **[Planlegge kalenderen](../scheduled-mode/scheduling-the-calendar.md)** - Spill gjeldende plan til et fastsatt tidspunkt uten at noen trykker Start
