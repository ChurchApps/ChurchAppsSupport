---
title: "Admin-innstillinger og kiosk-PIN"
sidebar_label: "Admin-innstillinger"
description: "Åpne de skjulte Admin Settings på en B1 Checkin-kiosk, beskytt dem med en PIN, velg modusen Self Check-in, Assisted Check-in eller Checkout, registrer en administrert stasjon, kjør stasjonsdiagnostikk, og logg ut nettbrettet."
---

# Admin-innstillinger og kiosk-PIN

<div class="article-intro">

Hvert B1 Church Checkin-nettbrett har en skjult skjerm, **Admin Settings**, for den frivillige eller ansatte som har ansvaret for det. Der velger du stasjonsmodus, endrer gudstjenesten eller skriveren, tester stasjonen, beskytter kiosken med en PIN, velger skannerkameraet, får nettbrettet til å starte med kameraskanneren, registrerer det som en administrert stasjon, eller logger ut. Disse innstillingene ligger på selve nettbrettet, så hver kiosk kan settes opp på forskjellig måte.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Logg inn](./logging-in.md) på kiosken og velg menigheten din
- Kjenn kiosk-PIN-koden -- det finnes ingen måte å tilbakestille den fra selve appen

</div>

## Åpne Admin Settings {#opening-admin-settings}

Admin Settings er skjult med vilje, slik at familiene som bruker kiosken ikke kan endre konfigurasjonen.

1. Trykk på **menighetens logo** i toppteksten **sju ganger** raskt etter hverandre. Pause i mer enn to sekunder, så begynner tellingen på nytt. Gesten virker først når en menighet er valgt.
2. Hvis en kiosk-PIN er satt, vises vinduet **Enter Admin PIN**. Skriv inn PIN-koden på tallknappene og trykk på **OK**.
3. Skjermen **Admin Settings** åpnes.

Trykk på **Back to Kiosk** nederst for å gå ut. Kiosken tømmer eventuell familie som er i gang, og går tilbake til startskjermen for sin stasjonsmodus (oppslagsskjermen, eller utsjekkingstastaturet på en Checkout-stasjon), eller til gudstjenesteskjermen hvis ingen gudstjeneste er valgt ennå.

:::tip
Når en gudstjeneste er valgt, sitter en liten skriverstatusindikator til høyre i toppteksten. Hvis du trykker på den, åpnes [skriverinnstillingene](./printer-setup.md) direkte; ledeteksten for PIN-kode vises først hvis en PIN er satt. Se [Skriverstatus i toppteksten](./printer-setup.md#the-printer-status-dot).
:::

## Alternativene i Admin Settings {#the-admin-settings-options}

Skjermen har to deler: **Station mode** øverst og **Device settings** under den.

| Alternativ | Hva det gjør |
|---|---|
| **Station mode** | Velg **Self Check-in**, **Assisted Check-in** eller **Checkout**. Se [Stasjonsmodi](#self-service-and-manned-stations). |
| **Change Service** | Går tilbake til [gudstjenesteskjermen](../check-in/selecting-service.md), slik at du kan velge en annen gudstjeneste for denne kiosken. |
| **Change Printer** | Åpner [skriverinnstillingene](./printer-setup.md) for å søke etter, velge og teste en etikettskriver. |
| **Station diagnostics** | Sjekker tilkoblingen, gudstjenesten, kameraet og skriveren. Se [Stasjonsdiagnostikk](#station-diagnostics). |
| **Set Admin PIN** / **Change Admin PIN** | Oppretter eller endrer PIN-koden som beskytter Admin Settings. Se [Beskytte kiosken med en PIN](#protecting-the-kiosk-with-a-pin). |
| **Scanner camera** | Viser **Front** eller **Rear**. Trykk for å bytte hvilket kamera kodeskannerne åpnes med. Frontkameraet er standard, for et nettbrett som vender mot familien. |
| **Start on scanner** | Bryter. Åpner kameraskanneren i stedet for tastaturet, og går tilbake til den etter hver innsjekking. Vises ikke i Checkout-modus. Se [Starte på skanneren](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Register station** | Gjør dette nettbrettet til en administrert stasjon med sin egen innlogging for enheter. Vises bare inntil nettbrettet er registrert. Se [Registrere en administrert stasjon](#registering-a-managed-station). |
| **Server** | Viser **Standard server**, eller adressen til menighetens egen B1-server. Endre den bare hvis menigheten din kjører sin egen server; endring logger nettbrettet av. Se [Bruke din egen B1-server](./logging-in.md#using-your-own-b1-server). |
| **Logout** | Logger nettbrettet ut. Se [Logge ut](#logging-out). |

Versjonsnummeret for appen vises nederst på skjermen. Ha det klart hvis du må kontakte support.

:::info
Alternativet **Emergency broadcast** er flyttet bort fra kiosken. Ansatte sender nå nødkunngjøringer og personsøk til foreldre fra [Live Check-in](../../b1-admin/attendance/live-check-in.md) i B1 Admin.
:::

## Beskytte kiosken med en PIN {#protecting-the-kiosk-with-a-pin}

Kiosken ber om en PIN som en del av oppsettet: rett etter at du [velger menigheten din](./logging-in.md#selecting-your-church), og hver gang appen starter på et nettbrett uten PIN, ber skjermen **Set Admin PIN** deg om å *Create a 4-6 digit PIN to protect admin settings* før gudstjenesteskjermen åpnes.

### Angi en PIN

1. På skjermen **Set Admin PIN** (eller i Admin Settings, **Set Admin PIN**) skriver du inn **4 til 6 sifre** på tallknappene under **Enter a PIN**. De seks sirklene over tastaturet fylles ut etter hvert som du skriver; de to siste er stiplede fordi de er valgfrie. Trykk på **Continue**. En PIN med færre enn fire sifre viser **PIN must be at least 4 digits**.
2. Under **Confirm your PIN** skriver du inn de samme sifrene igjen og trykker på **Confirm your PIN**. Hvis de to innskrivingene er ulike, viser appen **PINs do not match. Please try again.** og tømmer den andre innskrivingen.

PIN-koden trer i kraft med én gang. Fra nå av spør både sju-trykk-gesten og skriverindikatoren i toppteksten etter den.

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

PIN-koden kan ikke fjernes alene. [Utlogging](#logging-out) fjerner PIN-koden sammen med valget av menighet; etter ny innlogging og valg av menighet spør kiosken etter en ny PIN-kode.

## Stasjonsmodi {#self-service-and-manned-stations}

Under **Station mode** trykker du på én av de tre modusene. Valget gjelder bare for dette nettbrettet og huskes etter omstart.

| Modus | Vises på nettbrettet som | Hva stasjonen gjør |
|---|---|---|
| **Self Check-in** | *Familiene sjekker seg selv inn og skriver ut etiketter.* | Standard. Familiene søker eller skanner, velger rom og skriver ut sine egne etiketter. Det finnes ingen utsjekking på denne stasjonen. |
| **Assisted Check-in** | *Hjelp familier, håndter ventende ankomster og utlevering.* | For en skranke der en frivillig står. Legger til verktøy for utsjekking, redigering av profiler og ventelisten (se nedenfor). |
| **Checkout** | *Bekreft henting og gå tilbake til kodetastaturet.* | En skranke kun for henting. Stasjonen åpner på [utsjekkingstastaturet](../check-in/checking-out.md) i stedet for oppslagsskjermen, og går tilbake til det etter hver henting. Den kan ikke sjekke inn noen. |

**Assisted Check-in** legger til disse verktøyene:

- En knapp **Check out** på [oppslagsskjermen](../check-in/looking-up-members.md), som åpner [utsjekkingsflyten](../check-in/checking-out.md) med innskriving av sikkerhetskode, skanning og søk etter navn eller telefonnummer.
- En **blyantikon** på hvert kort for husstandsmedlemmer for [redigering av personens profil](../check-in/household-review.md#editing-a-profile-manned-stations) -- navn, fødselsdato, mobilnummer, e-post og merknader for navneskilt. Registrerte stasjoner viser ikke blyanten.
- **Reprint labels** på utsjekkingsskjermen.
- **Arrival list**, en venteliste for familier som ankommer mens kiosken ikke når serveren. Se [Holde en venteliste under et avbrudd](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

En **Checkout**-stasjon har også utsjekking, reutskrift, skanning og navnesøk. Siden den aldri sjekker inn noen, ignorerer den gudstjenestens innsjekkingsplan og åpnes likevel når alle innsjekkingsvinduer for gudstjenestetidene er stengt.

:::tip
Et vanlig oppsett er én eller to Self Check-in-kiosker i lobbyen, en Assisted Check-in-stasjon ved barnas disk for spørsmål og tapte etiketter, og en Checkout-stasjon ved klasseromsdørene når folk skal hente barna.
:::

Når et nettbrett er [registrert](#registering-a-managed-station), styres modusen fra B1 Admin, og modusvalgene på nettbrettet er nedtonet. Skjermen viser **Managed in B1Admin** og stasjonens navn.

## Stasjonsdiagnostikk {#station-diagnostics}

Trykk på **Station diagnostics** for å teste stasjonen før innsjekkingen åpnes. Skjermen sjekker:

- **Membership API** og **Attendance API** -- **Connected**, eller **Check connection or permissions** hvis nettbrettet ikke kan nå serveren eller kontoen mangler tilgang. Trykk på **Run checks again** for å gjenta.
- **Service** -- navnene på den valgte gudstjenestens tider, eller **Select a service**.
- **Camera** -- trykk på **Test camera** for å åpne en forhåndsvisning med det valgte skannerkameraet. Den melder **Preview opened**, **Permission denied** eller **Camera unavailable**.
- **Label printer** -- den valgte skrivermodellen, eller **No printer selected**. Trykk på **Print test label** for å skrive ut en kort testetikett, og kontroller så selve etiketten: **Driver confirmed · check label** betyr at skriveren godtok den. I en nettleser står det på denne raden **Requires the native app**.

## Registrere en administrert stasjon {#registering-a-managed-station}

Som standard er kiosken pålogget med den ansattkontoen som logget inn, og den kan gjøre alt som kontoens tillatelser tillater. Når du registrerer nettbrettet, byttes ansattinnloggingen ut med en egen enhetsinnlogging som bare kan utføre kioskoppgavene som stasjonsmodusen tillater. Registrerte stasjoner vises, gis nytt navn, byttes mellom moduser og trekkes tilbake på fanen **Stations** i [Live Check-in](../../b1-admin/attendance/live-check-in.md#stations) i B1 Admin.

Kontoen som er logget inn på kiosken, må ha tillatelsen **Edit Church Settings** for å registrere en stasjon.

1. Fullfør eventuelle innsjekkinger som pågår, og tøm ventelisten.
2. Under **Station mode** velger du modusen denne stasjonen skal bruke.
3. Trykk på **Register station**.
4. Skriv et **Station name** (opptil 60 tegn), for eksempel «Nursery checkout», og trykk på **Register device**.

Kiosken erstatter ansattinnloggingen med stasjonens egen og går tilbake til startskjermen. Hvis registreringen mislykkes, viser den **Registration failed. Check the connection and Settings Edit permission.**

Etter registreringen:

- Den native appen beholder registreringen etter omstart og logger inn med den automatisk. I en nettleser varer registreringen bare til siden lastes på nytt.
- Stasjonen sjekker med serveren omtrent hvert 15. sekund. Når noen endrer modusen i B1 Admin, fjerner stasjonen familien fra skjermen og bytter til startskjermen for den nye modusen. Når stasjonen trekkes tilbake, logger den ut og går tilbake til innloggingsskjermen.
- Stasjonen kan fortsatt slå opp familier, sjekke dem inn, legge til gjester og registrere hentinger så langt modusen tillater, men den kan ikke redigere profiler.
- Hvis du logger inn på nettbrettet med en ansattkonto igjen, fjernes stasjonsregistreringen fra nettbrettet. Trekk tilbake den gamle registreringen i B1 Admin, så den ikke står igjen i listen.

:::warning
Å logge ut av et registrert nettbrett trekker ikke tilbake registreringen på serveren. Når du tar ut av bruk eller erstatter et nettbrett, trekk det tilbake på fanen **Stations** i Live Check-in.
:::

## Starte på skanneren {#starting-on-the-scanner}

Slå på **Start on scanner** på en stasjon der de fleste familiene først [sjekker inn fra telefonen sin](../../b1-church/checkin/self-checkin.md) og bare trenger at etiketter skrives ut. Oppslagsskjermen åpnes rett på kameraskanneren og blir værende der etter at etikettene til hver familie er skrevet ut. Detaljer finner du i [Skanne en innsjekkingskode fra telefonen](../check-in/scanning-codes.md#starting-on-the-scanner).

## Logge ut {#logging-out}

1. Åpne Admin Settings og trykk på **Logout**.
2. Et vindu spør **Are you sure you want to logout?** og advarer: *Signing out clears your waiting lists on this station for all services. Complete any pending check-ins first.* Trykk på **Logout** for å bekrefte, eller **Cancel** for å forbli innlogget.

Utlogging fjerner den lagrede innloggingen (eller stasjonsregistreringen), menighetsvalget, kiosk-PIN-koden og eventuell venteliste, tilbakestiller stasjonsmodusen til **Self Check-in**, og sender deg tilbake til [innloggingsskjermen](./logging-in.md). Valget av skriver, **Scanner camera**, **Start on scanner** og **Server** blir værende på nettbrettet, så etter ny innlogging trenger du ikke å sette opp skriveren på nytt.

:::warning
Logg bare ut når du må bytte konto eller menighet. En kiosk som er logget ut, trenger e-postadresse, passord og eventuell tofaktorkode for kontoen før den kan sjekke inn noen.
:::

## Hva som lagres på nettbrettet

| Element | Hvor det settes | Tømmes av |
|---|---|---|
| Innloggingstoken (ikke passordet ditt), eller stasjonsregistreringen | [Innlogging](./logging-in.md) eller **Register station** | Logout |
| Valgt menighet og logoen | Valg av menighet | Logout |
| Kiosk-PIN og låsing | Admin Settings | Logout |
| Stasjonsmodus | Admin Settings (eller B1 Admin for en registrert stasjon) | Logout, som tilbakestiller den til Self Check-in |
| Venteliste (bare de fire siste telefonsifrene, i inntil to timer) | Arrival list på en Assisted Check-in-stasjon | Fjerne hver oppføring, utløp eller Logout |
| Valgt skriver | [Skriverinnstillinger](./printer-setup.md) | Velge **No Printer** |
| Scanner camera, Start on scanner | Admin Settings | Endre innstillingen |
| Serveradresse, hvis menigheten din har sin egen | Innloggingsskjermen eller Admin Settings | **Use the standard server** |
| Hurtigbufret etikettmaler og kioskens tema | Lastes ned automatisk | Oppdateres ved hver lasting |

## Relaterte artikler

- [Logge inn](./logging-in.md) -- logge inn og velge en menighet
- [Skriveroppsett](./printer-setup.md) -- velge og teste en etikettskriver
- [Utsjekking og barnesikkerhet](../check-in/checking-out.md) -- verktøyene for Assisted Check-in- og Checkout-stasjoner
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) -- følge med på rommene og administrere registrerte stasjoner i B1 Admin
- [Kioskvisning, hvileskjerm og språk](./kiosk-display.md) -- innstillingene for hele menigheten som denne kiosken følger
