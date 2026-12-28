---
title: "Logge inn i B1 Church Checkin"
sidebar_label: "Innlogging"
description: "Logg inn i B1 Church Checkin-kioskappen med ChurchApps-kontoen din, skriv inn en tofaktorkode ved behov, velg menigheten din, og forstå automatisk innlogging på innsjekkingsnettbrettet."
---

# Innlogging

<div class="article-intro">

Før kiosken kan brukes til innsjekking, må du logge inn med en ChurchApps-konto som har tilgang til menigheten din. Denne siden dekker den første innloggingen, tofaktorkoder, valg av menighet, automatisk innlogging og lenken til personvernerklæringen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer B1 Church Checkin på iPad- eller Android-nettbrettet ditt (se [Komme i gang](./index.md))
- Ha e-postadressen og passordet til ChurchApps-kontoen din klare
- Kontoen må ha tillatelsen **Checkin** (eller **Rediger oppmøte**) i menigheten din. En administrator legger den til i B1 Admin under **Innstillinger > Roller** — se [Kontoer for innsjekkingskiosk](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Første innlogging

1. Åpne B1 Church Checkin-appen. Etter startskjermen ser du kortet **Welcome Back** med B1 Church Checkin-logoen.
2. Skriv inn **e-postadressen din** i feltet **Email**.
3. Skriv inn **passordet ditt** i feltet **Password**. Trykk på øyeikonet for å vise eller skjule det du skrev.
4. Trykk på **Login**.

Appen validerer påloggingsopplysningene dine og logger deg inn. Hvis et felt er tomt eller e-postadressen ikke er gyldig, vises en melding under feltet, for eksempel **Please enter your email address**. Hvis e-postadressen eller passordet er feil, vises et banner **Login failed.**, og kortet rister.

### Tofaktorkoder

Hvis kontoen har [tofaktorpålogging](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktivert, endrer kortet seg til **Enter the 6-digit code from your authenticator app, or one of your backup codes.** Skriv inn koden i feltet **Code or backup code** og trykk på **Login** igjen. En feil kode gir **That code didn't work. Please try again.**; trykk på **Back** for å gå tilbake til e-post- og passordfeltene.

Du trenger koden bare ved denne første innloggingen; etter det forblir kiosken innlogget.

:::info
Dette er samme e-postadresse og passord som du bruker for B1 Admin eller andre ChurchApps-produkter. Du trenger ikke en egen konto for innsjekkingskiosken, selv om mange menigheter oppretter en dedikert kioskkonto med bare tillatelsen **Checkin**.
:::

### Personvernerklæring

Under knappen **Login** står det **By logging in, I confirm that I have read the privacy policy**. Trykk på **privacy policy** for å åpne ChurchApps personvernerklæring i appen; trykk på tilbakepilen for å gå tilbake til innloggingsskjermen. Versjonsnummeret for appen vises under kortet.

## Velge menigheten din {#selecting-your-church}

Etter vellykket innlogging viser skjermen **Select a Church** menighetene der kontoen din har tillatelsen **Checkin** eller **Rediger oppmøte**. Menigheter der du kun har andre tillatelser, utelates. Hver menighet vises med navn og logo (hvis en logo er konfigurert i B1 Admin).

- Hvis kontoen din bare er knyttet til **én menighet**, vises likevel valgskjermen. Trykk på menigheten din for å fortsette.
- Hvis kontoen din er knyttet til **flere menigheter**, trykk på menigheten du vil at denne kiosken skal betjene. Med mer enn åtte menigheter vises et felt **Search** over listen for å filtrere etter navn.
- Hvis **ingen menighet** kvalifiserer, viser skjermen **No check-in access** -- *Your account needs the Check-in permission to run this kiosk. Ask your church admin to add it to one of your roles.* Trykk på **Logout**, få tillatelsen lagt til, og logg inn igjen.

Når du har valgt en menighet, laster appen menighetens logo og utseendeinnstillinger. Hvis dette nettbrettet ennå ikke har en kiosk-PIN, ber skjermen **Set Admin PIN** deg om å opprette en PIN med 4-6 sifre (se [Beskytte kiosken med en PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Deretter åpnes [gudstjenesteskjermen](../check-in/selecting-service.md). Menighetslogoen din vises i toppteksten på alle påfølgende skjermer; se [Kioskvisning, hvileskjerm og språk](./kiosk-display.md).

Hvis det mislykkes å laste menigheten, vises meldingen **Couldn't load services.**; sjekk tilkoblingen og trykk på menigheten igjen.

## Automatisk innlogging ved senere besøk

Etter den første vellykkede innloggingen lagrer appen et sikkert innloggingstoken og den valgte menigheten din på nettbrettet. Den lagrer ikke passordet ditt. Ved fremtidige oppstarter viser startskjermen fremdriften — **Checking for updates...**, **Logging in...**, **Loading church data...** — og deretter:

- Logger deg automatisk inn igjen med det lagrede tokenet.
- Gjenoppretter den lagrede menigheten og fører deg direkte til **gudstjenesteskjermen** (eller til **Set Admin PIN** først hvis nettbrettet ikke har en PIN).
- Går tilbake til skjermen for **valg av menighet** hvis du logget inn tidligere, men aldri valgte en menighet.
- Går tilbake til **innloggingsskjermen** hvis den lagrede innloggingen ikke lenger er gyldig, eller nettbrettet ikke har tilkobling. Når tilkoblingen er tilbake, er det vanligvis nok å lukke og åpne appen på nytt for å bli innlogget igjen uten å skrive inn noe.

Et nettbrett [registrert som administrert stasjon](./admin-settings.md#registering-a-managed-station) logger inn med sin stasjonsregistrering i stedet for en ansattkonto. Hvis stasjonen er trukket tilbake i B1 Admin, åpnes appen på innloggingsskjermen; logg inn med en ansattkonto og registrer nettbrettet på nytt hvis det skal fortsette å kjøre som stasjon.

:::tip
Fordi kiosken logger inn automatisk, trenger du bare å skrive inn påloggingsopplysningene én gang under førstegangsoppsettet. Deretter kan nettbrettet slås på, og det er klart til bruk.
:::

## Bruke din egen B1-server {#using-your-own-b1-server}

Hopp over denne delen med mindre menigheten din [kjører sin egen B1-server](../../developer/deployment/docker.md). Appen kobler til de vanlige ChurchApps-serverne med mindre du endrer det.

1. På innloggingsskjermen trykker du på **Server** under innloggingskortet. På et nettbrett som allerede er logget inn, åpner du [Administratorinnstillinger](./admin-settings.md) og trykker på **Server**.
2. Skriv inn **Server address**, for eksempel `https://church.example.org/api`. Det må være en `https://`-adresse med et sertifikat nettbrettet stoler på. Du kan utelate `https://`, og hvis du bare skriver inn adressen til nettstedet ditt, prøver appen den også med `/api` på slutten.
3. Trykk på **Connect**. Appen sjekker at en B1-server svarer på den adressen.
4. Hvis nettbrettet var logget inn eller fortsatt har en PIN, advarer et vindu **Change servers?** om at *This station will sign out and clear its PIN and waiting lists.* Trykk på **Change server** for å fortsette.
5. Logg inn med en konto på din egen server.

Adressen som brukes, vises ved siden av **Server** på innloggingsskjermen. For å gå tilbake åpner du samme skjerm og trykker på **Use the standard server**.

| Melding | Hva du skal gjøre |
|---|---|
| **Skriv inn en sikker adresse, for eksempel https://church.example.org/api** | Adressen er ugyldig eller begynner med `http://`. |
| **Fant ikke den adressen. Kontroller stavemåten og at serveren kjører.** | Ingen svarte. Sjekk adressen, serveren og nettbrettets Wi-Fi. |
| **Adressen svarte, men det er ikke en B1-server.** | Et nettsted svarte, men ikke B1-API-et. Ta med stien til API-et, vanligvis `/api`. |

:::info
- [QR-koden for gjesteregistrering](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) vises ikke på et nettbrett som bruker sin egen serveradresse, fordi appen ikke kjenner adressen til medlemsnettstedet ditt. Frivillige kan fortsatt [legge til gjester](../check-in/adding-guests.md) på kiosken.
- Hvis du ikke ser **Server**, oppdaterer du B1 Church Checkin fra appbutikken.
:::

## Administratorinnstillinger

Administratorinnstillingene er skjult bak logoen i toppteksten: trykk på **menighetslogoen sju ganger** raskt etter hverandre, og skriv inn kiosk-PIN-koden hvis en er satt. Derfra kan du velge stasjonsmodus (Self Check-in, Assisted Check-in eller Checkout), endre tjeneste eller skriver, kjøre stasjonsdiagnostikk, endre PIN-koden, velge skannerkameraet, starte på skanneren, registrere nettbrettet som administrert stasjon, endre serveren eller logge ut. Se [Administratorinnstillinger og kiosk-PIN](./admin-settings.md) for alle alternativene.

:::warning
Utlogging fjerner den lagrede innloggingen, valget av menighet og kiosk-PIN-koden. Du må skrive inn e-postadressen og passordet ditt på nytt for å bruke kiosken igjen. Logg bare ut når du må bytte konto eller konfigurere kiosken på nytt.
:::

## Neste steg

Når du er innlogget, [sett opp en skriver](./printer-setup.md), [sett en kiosk-PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin), eller gå direkte til [innsjekkingsarbeidsflyten](../check-in/index.md).

## Relaterte artikler

- [Administratorinnstillinger og kiosk-PIN](./admin-settings.md)
- [Kontoer for innsjekkingskiosk](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Feilsøking og oppførsel uten nett](./troubleshooting.md)
