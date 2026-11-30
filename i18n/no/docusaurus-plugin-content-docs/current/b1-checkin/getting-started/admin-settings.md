---
title: "Admin-innstillinger og kiosk-PIN"
sidebar_label: "Admin-innstillinger"
description: "Åpne de skjulte Admin Settings på en B1 Checkin-kiosk, beskytt dem med en PIN, bytt mellom selvbetjeningsmodus og bemannet stasjon, og logg ut nettbrettet."
---

# Admin-innstillinger og kiosk-PIN

<div class="article-intro">

Hvert B1 Church Checkin-nettbrett har en skjult skjerm, **Admin Settings**, for den frivillige eller ansatte som har ansvaret for det. Der kan du endre gudstjenesten eller skriveren, beskytte kiosken med en PIN, slå på verktøy for bemannede stasjoner, få nettbrettet til å starte med kameraskanneren, sende en nødkunngjøring eller logge ut. Disse innstillingene ligger på selve nettbrettet, så hver kiosk kan settes opp på forskjellig måte.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Logg inn](./logging-in.md) på kiosken og velg menigheten din
- Hvis en kiosk-PIN allerede er satt, må du kjenne PIN-koden -- det finnes ingen måte å tilbakestille den fra selve appen

</div>

## Åpne Admin Settings {#opening-admin-settings}

Admin Settings er skjult med vilje, slik at familiene som bruker kiosken ikke kan endre konfigurasjonen.

1. Trykk på **menighetens logo** i toppteksten **sju ganger** raskt etter hverandre. Pause i mer enn to sekunder, så begynner tellingen på nytt.
2. Hvis en kiosk-PIN er satt, vises vinduet **Enter Admin PIN**. Skriv inn PIN-koden på tallknappene og trykk på **OK**.
3. Skjermen **Admin Settings** åpnes.

Trykk på **Back to Kiosk** nederst for å gå tilbake til skjermen du kom fra.

:::tip
Når en skriver er valgt, vises en liten statusprikk til høyre i toppteksten. Hvis du trykker på den, åpnes [skriverinnstillingene](./printer-setup.md) direkte; ledeteksten for PIN-kode vises først hvis en PIN er satt.
:::

## Alternativene i Admin Settings

| Alternativ | Hva det gjør |
|---|---|
| **Change Service** | Går tilbake til [gudstjenesteskjermen](../check-in/selecting-service.md), slik at du kan velge en annen gudstjeneste for denne kiosken. |
| **Change Printer** | Åpner [skriverinnstillingene](./printer-setup.md) for å søke etter, velge og teste en etikettskriver. |
| **Set Admin PIN** / **Change Admin PIN** | Oppretter eller endrer PIN-koden som beskytter Admin Settings. Teksten er **Set Admin PIN** helt til det finnes en PIN. Se [Beskytte kiosken med en PIN](#protecting-the-kiosk-with-a-pin). |
| **Emergency broadcast** | Sender tekstmelding til foresatte i alle husstander som er sjekket inn til en gudstjeneste. Se [Nødkunngjøring](../check-in/checking-out.md#emergency-broadcast). |
| **Manned station mode** | Bryter. Legger til utsjekking, personsøk, utskrift på nytt og redigering av profiler på denne stasjonen. Se [Selvbetjening og bemannede stasjoner](#self-service-and-manned-stations). |
| **Start on scanner** | Bryter. Åpner kameraskanneren i stedet for tastaturet, og går tilbake til den etter hver innsjekking. Se [Starte på skanneren](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Logout** | Logger nettbrettet ut av kioskkontoen. Se [Logge ut](#logging-out). |

Versjonsnummeret for appen vises nederst på skjermen. Ha det klart hvis du må kontakte support.

## Beskytte kiosken med en PIN {#protecting-the-kiosk-with-a-pin}

Uten PIN kan alle som kjenner sju-trykk-gesten, åpne Admin Settings. En PIN anbefales på det sterkeste for alle nettbrett som står i en lobby.

### Angi en PIN

1. Åpne Admin Settings og trykk på **Set Admin PIN**.
2. Under **Enter a PIN** skriver du inn **4 til 6 sifre** på tallknappene. De seks sirklene over tastaturet fylles ut etter hvert som du skriver; de to siste er stiplede fordi de er valgfrie. Trykk på **Continue**. En PIN med færre enn fire sifre viser **PIN must be at least 4 digits**.
3. Under **Confirm your PIN** skriver du inn de samme sifrene igjen og trykker på **Confirm your PIN**. Hvis de to innskrivingene er ulike, viser appen **PINs do not match. Please try again.** og tømmer den andre innskrivingen.

PIN-koden trer i kraft med én gang. Fra nå av spør både sju-trykk-gesten og statusprikken for skriveren i toppteksten etter den.

### Endre PIN-koden

1. Åpne Admin Settings (ved å skrive inn den gjeldende PIN-koden) og trykk på **Change Admin PIN**.
2. Skriv inn den **gjeldende PIN-koden** og trykk på **OK**.
3. Skriv inn den **nye PIN-koden** og trykk på **Continue**, og bekreft den deretter.

### Feil PIN-kode og låsing

Hver feil innskriving viser **Incorrect PIN. Please try again.** sammen med antall forsøk som gjenstår. Etter **tre** feil forsøk låses tastaturet i **30 sekunder** med en nedtelling og meldingen **Too many failed attempts. Please wait.** Telleren nullstilles når låsingen er over, eller når en riktig PIN-kode er skrevet inn.

:::warning
Det finnes ikke noe alternativ for «glemt PIN-kode». PIN-koden lagres bare på nettbrettet. Hvis ingen husker den, er den eneste veien tilbake til Admin Settings å tømme appens data, eller avinstallere og installere appen på nytt, deretter [logge inn](./logging-in.md) og sette opp kiosken igjen. Skriv ned PIN-koden et sted innsjekkingsteamet ditt finner den.
:::

### Fjerne PIN-koden

PIN-koden kan ikke fjernes alene. [Utlogging](#logging-out) fjerner PIN-koden sammen med valget av menighet; etter ny innlogging er kiosken låst opp helt til du angir en ny PIN-kode.

## Selvbetjening og bemannede stasjoner {#self-service-and-manned-stations}

Hver kiosk starter i modusen **selvbetjening**, der familiene gjennomfører hele innsjekkingen selv. Hvis du slår på **Manned station mode**, legges det til verktøy for en stasjon der en frivillig står:

- En knapp **Check out** på [oppslagsskjermen](../check-in/looking-up-members.md), som åpner [utsjekkingsflyten](../check-in/checking-out.md) med innskriving av sikkerhetskode, skanning og søk etter navn eller telefonnummer.
- Et **blyantikon** på hvert kort for husstandsmedlemmer for [redigering av personens profil](../check-in/household-review.md#editing-a-profile-manned-stations) -- navn, fødselsdato, mobilnummer, e-post og merknader for navneskilt.
- Knappene **Page parent** og **Reprint labels** på utsjekkingsskjermen.

Bryteren gjelder bare for dette nettbrettet, og den huskes etter omstart. Trykk på raden eller bryteren for å veksle; endringen trer i kraft neste gang oppslagsskjermen vises.

:::tip
Et vanlig oppsett er én eller to selvbetjeningskiosker i lobbyen, pluss én bemannet stasjon ved innsjekkingsdisken for barn, til utsjekking, spørsmål og tapte etiketter.
:::

## Starte på skanneren {#starting-on-the-scanner}

Slå på **Start on scanner** på en stasjon der de fleste familiene først [sjekker inn fra telefonen sin](../../b1-church/checkin/self-checkin.md) og bare trenger at etiketter skrives ut. Oppslagsskjermen åpnes rett på kameraskanneren og blir værende der etter at etikettene til hver familie er skrevet ut. Detaljer finner du i [Skanne en innsjekkingskode fra telefonen](../check-in/scanning-codes.md#starting-on-the-scanner).

## Logge ut {#logging-out}

1. Åpne Admin Settings og trykk på **Logout**.
2. En bekreftelse fra **Secret Menu** spør **Are you sure you want to logout?** Trykk på **Logout** for å bekrefte, eller på **Cancel** for å forbli innlogget.

Ved utlogging fjernes den lagrede innloggingen, valget av menighet og kiosk-PIN-koden, og du sendes tilbake til [innloggingsskjermen](./logging-in.md). Valget av skriver og innstillingene **Manned station mode** og **Start on scanner** blir værende på nettbrettet, så etter ny innlogging trenger du ikke å sette opp skriveren på nytt.

:::warning
Logg bare ut når du må bytte konto eller menighet. En kiosk som er logget ut, trenger e-postadresse, passord og eventuell tofaktorkode for kontoen før den kan sjekke inn noen.
:::

## Hva som lagres på nettbrettet

| Element | Hvor det settes | Tømmes av |
|---|---|---|
| Innloggingstoken (ikke passordet ditt) | [Innlogging](./logging-in.md) | Logout |
| Valgt menighet og logoen | Valg av menighet | Logout |
| Kiosk-PIN og låsing | Admin Settings | Logout |
| Valgt skriver | [Skriverinnstillinger](./printer-setup.md) | Velge **No Printer** |
| Manned station mode, Start on scanner | Admin Settings | Slå av bryteren |
| Hurtigbufret etikettmaler og kioskens tema | Lastes ned automatisk | Oppdateres ved hver lasting |

## Relaterte artikler

- [Logge inn](./logging-in.md) -- logge inn og velge en menighet
- [Skriveroppsett](./printer-setup.md) -- velge og teste en etikettskriver
- [Utsjekking og barnesikkerhet](../check-in/checking-out.md) -- verktøyene for bemannede stasjoner
- [Kioskvisning, hvileskjerm og språk](./kiosk-display.md) -- innstillingene for hele menigheten som denne kiosken følger
