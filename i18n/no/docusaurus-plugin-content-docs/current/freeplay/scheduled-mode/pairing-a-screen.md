---
title: "Koble til en skjerm"
description: "Koble en FreePlay-TV til en kalender i FreePlay Admin ved hjelp av den firebokstavskoden på TV-en, slik at den spiller planlagt innhold av seg selv."
---

# Koble til en skjerm

<div class="article-intro">

For å sette en TV på en kalender, koble den til **FreePlay Admin**. TV-en viser en firebokstavskode. Du skriver inn den koden på [admin.freeplay.church](https://admin.freeplay.church) og velger kalenderen den skal følge. Dette gjør du bare én gang per TV.

</div>

## Opplæringsvideo

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer og start FreePlay på TV-en. Se [Kom i gang](../getting-started/index.md)
- Ha en ChurchApps-innlogging for menigheten din, slik at du kan logge inn i FreePlay Admin
- Du kan eventuelt [bygge en spilleliste](./building-playlists.md) og [planlegge den](./scheduling-the-calendar.md) først, slik at TV-en har noe å spille med en gang

</div>

## Vise koden på TV-en

1. På TV-en åpner du **Innstillinger** nederst i sidefeltet.
2. Velg **Koble til en kalender**. Raden viser **Ikke koblet til** når TV-en ikke er koblet til ennå.
3. Skjermen **Koble denne skjermen til en kalender** viser en QR-kode og en firebokstavs koblingskode, med meldingen **Skann med telefonen din, eller gå til freeplay.church/pair og skriv inn denne koden**.
4. Under koden vises **Venter på bekreftelse** som pulserer mens FreePlay venter på at du skal fullføre koblingen.

Koden gjelder i 15 minutter, og en nedtelling under den viser hvor mye tid som er igjen. Når tiden er ute, viser FreePlay automatisk en ny kode. Du kan også velge **Generer ny kode** for å få en ny, eller **Avbryt** for å gå tilbake til Innstillinger.

## Koble til i FreePlay Admin

1. Skann QR-koden med telefonen din, eller gå til **freeplay.church/pair** på en hvilken som helst datamaskin eller telefon. Logg inn hvis du blir bedt om det. FreePlay Admin åpner skjemaet **Koble til skjerm** med koden allerede fylt inn.
   - Du kan også åpne skjemaet selv. Gå til **Skjermer** i FreePlay Admin og klikk **Koble til skjerm**.
2. Kontroller **Koblingskoden**. Det er de fire bokstavene på TV-en.
3. Skriv inn en **Etikett** slik at du kan skille denne TV-en fra de andre, for eksempel "Lobby venstre". Dette er valgfritt.
4. Under **Kalender** velger du kalenderen denne TV-en skal følge. Flere skjermer kan dele én kalender. For å starte en ny, velg **＋ Ny kalender…** og skriv inn et **Navn på ny kalender**. Hvis du åpnet skjemaet fra **Koble til en skjerm** på en kalender, er den kalenderen allerede valgt.
5. Under **Modus** lar du **Planlagt** stå valgt. TV-en vil spille kalenderen sin av seg selv.
6. Klikk **Koble til**.

TV-en viser **Tilkoblet!** og deretter **Laster inn planen din...**. Den laster ned det som er planlagt, og begynner å spille av. Se [Planlagt avspilling på TV-en](./scheduled-playback.md).

:::info
Hvis FreePlay Admin sier **Den koden samsvarte ikke med en TV**, sjekk koden på skjermen. Hvis den er utløpt, bruk den nye koden TV-en viser nå.
:::

### Planlagt eller manuell

Innstillingen **Modus** har to alternativer:

- **Planlagt** - Spiller kalenderen sin av seg selv. Ingen trenger å trykke Start.
- **Manuell** - Noen blar gjennom og spiller innhold med TV-fjernkontrollen i stedet for å følge en kalender. En manuell skjerm vises fortsatt i listen din over **Skjermer** (med feltet **Kalender** slått av), og på TV-en åpner den det tilkoblede leverandørbiblioteket ditt (eller skjermen **Leverandører**) i stedet for den planlagte spilleren. Hvis du bytter en planlagt skjerm til **Manuell** under **Rediger**, fjernes den fra kalenderen uten at den kobles fra menigheten din.

Du kan endre en skjermes modus senere fra **Rediger** på [Skjermer-siden](./managing-screens.md).

## Koble til en tjenesteplan i stedet

Koden på skjermen **Koble denne skjermen til en kalender** fungerer også i B1 Admin. Hvis du skriver den inn der og velger en plantype under **Vis planer for**, følger TV-en den plantypen i [Planmodus](../plan-mode/index.md) i stedet for en kalender. Se [Koble til enheten din](../plan-mode/device-pairing.md).

## Endre eller koble fra på TV-en {#changing-or-unpairing-from-the-tv}

Når TV-en er koblet til, viser raden **Koble til en kalender** i **Innstillinger** navnet på kalenderen den følger. Velg raden for å åpne dialogen **Denne skjermen følger** (for eksempel **Denne skjermen følger Lobby**), som har tre alternativer:

- **Tilbake til plan** - Lukk dialogen og gå tilbake til den planlagte spilleren. Ingenting om koblingen endres.
- **Koble fra** - Slutt å følge en plan. FreePlay åpner skjermen **Leverandører**.
- **Koble til en annen kalender** - Koble fra, og vis deretter en ny koblingskode slik at du kan koble TV-en til igjen.

:::warning
Frakobling fjerner filene FreePlay lastet ned for den kalenderen.
:::

## Koble fra i FreePlay Admin

1. Gå til **Skjermer** og klikk på skjermens etikett.
2. Klikk **Mer**, og deretter **Koble fra**.
3. Klikk **Koble fra** igjen for å bekrefte.

TV-en går tilbake til å vise en koblingskode. Koble den til igjen når du vil ha den tilbake.

## Relaterte artikler

- **[Administrere skjermer](./managing-screens.md)** - Gi en skjerm nytt navn, flytt den til en annen kalender, eller sjekk nedlastingene
- **[Planlegge kalenderen](./scheduling-the-calendar.md)** - Bestem hva kalenderens skjermer spiller
- **[Velge koblingsmodus](../getting-started/pairing-modes.md)** - Sammenlign planlagt modus med Planmodus og det å bla gjennom leverandører selv
