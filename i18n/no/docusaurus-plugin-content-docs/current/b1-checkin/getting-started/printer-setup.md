---
title: "Printeroppsett"
description: "Sett opp en Brother QL- eller Zebra-nettverksetikettskriver for B1 Checkin-kiosker: finn den på Wi-Fi-nettverket eller skriv inn IP-adressen, kjør en testutskrift, les diagnostikkloggen og lagre valget."
---

# Printeroppsett

<div class="article-intro">

B1 Church Checkin kan skrive ut navnelapper og hentelapper for foreldre til en nettverksetikettskriver. Oppsett av skriveren er valgfritt – du kan bruke appen uten skriver, bare for oppmøteregistrering.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Logg inn](./logging-in.md) i appen B1 Church Checkin og velg menigheten din
- Koble en kompatibel nettverksetikettskriver til samme WiFi-nettverk som nettbrettet

</div>

## Støttede skrivere og etiketter {#supported-printers-and-labels}

Kiosken skriver ut over det lokale nettverket (Wi-Fi) til to skriverfamilier:

- **Brother QL-etikettskrivere** med nettverksstøtte, for eksempel QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W og QL-580N.
- **Zebra-etikettskrivere** med nettverksstøtte.

Skrivere som bare støtter USB eller bare Bluetooth, støttes ikke; skriveren må ha en IP-adresse på samme nettverk som nettbrettet.

B1 Checkins standardmal for etiketter er tilpasset **1.1" x 3.5"**-etiketter. Hvis du bruker en **Brother QL-skriver**, må du bruke **Brother DK-1201**-etiketter (1.1" x 3.5"). Brother-skrivere finner etikettstørrelsen ut fra rullen som er satt i skriveren – hvis rullen ikke samsvarer med malens størrelse, skriver skriveren ikke ut. Ikke bruk en annen størrelse.

[Brother DK-1201-kompatible etiketter -- 12 ruller (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Maskinvareanbefalinger finner du i [Innsjekking: Anbefalt maskinvare](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Åpne printerinnstillingene {#accessing-printer-settings}

Du kan åpne skjermen **Select a Printer** når som helst via menyen **Admin Settings**:

1. Trykk på **menighetens logo** i toppteksten **sju ganger** raskt etter hverandre (innen to sekunder).
2. Hvis en PIN for kiosken er satt, skriver du inn PIN-koden når du blir bedt om det.
3. På skjermen Admin Settings trykker du på **Change Printer**.

Når en gudstjeneste er valgt, kan du også trykke på den lille **skriverstatus**-indikatoren til høyre i toppteksten (PIN kreves hvis den er satt) for å gå rett til denne skjermen.

:::info
På en iPad ber det første søket om tillatelse til å finne enheter på det **lokale nettverket**. Trykk på **Allow**; uten den kan søket ikke se noen skrivere.
:::

## Søke etter skrivere {#scanning-for-printers}

Når skjermen for printerinnstillinger åpnes, søker appen automatisk etter kompatible skrivere på det lokale nettverket ditt. Du ser en lasteindikator med meldingen **Scanning for printers...** mens søket pågår.

Når søket er ferdig, ser du en liste over funnet skrivere. Hver rad viser:

- **Skrivermodellen**, for eksempel *Brother QL-820NWB*
- **IP-adressen** til skriveren på nettverket ditt

Et valg **No Printer** er alltid med nederst på listen. Trykk på **Rescan** øverst til høyre for å søke på nytt, for eksempel etter at du har slått på en skriver.

Hvis ingenting blir funnet, vises et varsel **No printers found on this network** over listen, og raden **Enter IP address** forklarer at du kan skrive inn skriverens adresse i stedet.

:::warning
Nettbrettet og skriveren må være koblet til samme lokale nettverk for at søket skal finne skriveren. Hvis skriveren ikke vises, kontroller at begge enhetene er på samme Wi-Fi-nettverk og at skriveren er slått på, eller [skriv inn den med IP-adresse](#entering-a-printer-by-ip-address).
:::

## Legge inn en skriver med IP-adresse {#entering-a-printer-by-ip-address}

Hvis søket ikke finner skriveren din (noen nettverk blokkerer oppdagelse av skrivere), kan du legge den til med IP-adressen. Du finner adressen på utskriften med nettverksinnstillinger for skriveren eller på displayet.

1. Under skriverlisten trykker du på **Enter IP address**.
2. Skriv inn skriverens **IP-adresse**, for eksempel `192.168.1.50`.
3. Under **Printer model** trykker du på modellen din: Brother QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W, QL-580N eller Zebra Printer.
4. Trykk på **Use This Printer**. Knappen er deaktivert til adressen er en gyldig IP-adresse.

Skriveren legges til i listen og velges. Kjør en [testutskrift](#test-printing), og trykk deretter på **Save & Restart**. En skriver lagt inn på denne måten blir stående i listen neste gang du åpner printerinnstillingene, selv om søket ikke finner den.

:::tip
Gi skriveren en reservert (statisk) IP-adresse i ruteren din, slik at adressen ikke endres og kiosken fortsetter å skrive ut.
:::

## Velge en skriver {#selecting-a-printer}

1. Trykk på skriveren du vil bruke. Den valgte raden er uthevet med en hakemerke.
2. For å skrive ut uten en fysisk skriver (for testing eller modus med bare oppmøte), velger du **No Printer**.

## Testutskrift {#test-printing}

Før du lagrer valget ditt, kontrollerer du at forbindelsen fungerer:

1. Velg en skriver fra listen.
2. Trykk på **Test Print** nederst på skjermen.
3. Appen lagrer valget og sender en testetikett med teksten **B1 Check-in · Test label**. Hvis skriveren er riktig tilkoblet, skrives den ut i løpet av noen sekunder. Kontroller at teksten er rettet ut og lesbar på etiketten.

Hvis etiketten ikke kan sendes, vises et vindu **Labels need attention**. Sjekk skriveren, og trykk deretter på **Retry printing**, eller **Continue without printing** for å lukke det.

Hvis du trykker på **Test Print** med **No Printer** valgt, viser appen et varsel om **No printer selected**.

:::tip
Kjør alltid en testutskrift etter at du har valgt en skriver, for å bekrefte forbindelsen før neste gudstjeneste.
:::

## Lese diagnostikkloggen {#reading-the-diagnostics-log}

Under skriverlisten trykker du på **Diagnostics** for å utvide skriverloggen. Den lister, nyeste først, hver utskriftsjobb nettbrettet har forsøkt – testutskrifter, innsjekkinger for familier, utskrifter fra QR-skanning og utskrifter ved utsjekking – med hvor mange etiketter som ble laget, og eventuelle statuser eller feil skriverdriveren rapporterte. Trykk på **Share** for å sende loggen på e-post eller melding når du jobber med støtte, eller **Clear** for å tømme den.

## Lagre valget ditt {#saving-your-selection}

Når du er fornøyd med valget av skriver:

1. Trykk på **Save & Restart** nederst på skjermen.
2. Appen lagrer skrivervalget ditt og starter på nytt for å ta i bruk innstillingene. Den logger automatisk inn igjen og går tilbake til tjenesteskjermen.

Valget av skriver huskes mellom omstarter av appen og består etter utlogging. Du trenger ikke sette det opp på nytt med mindre du vil bytte skriver.

## Skriverstatus i toppteksten {#the-printer-status-dot}

Når en gudstjeneste er valgt, vises en liten prikk med en kort status til høyre i toppteksten på kioskskjermene:

| Status | Prikk | Betydning |
|---|---|---|
| **Last print OK** | Grønn | Den siste etikettjobben ble skrevet ut. |
| **Detected** | Grønn | Kiosken fant den valgte skriveren på nettverket. Mens oppslagsskjermen (eller utsjekkingstastaturet på en Checkout-stasjon) vises, leter kiosken etter skriveren omtrent én gang i minuttet. |
| **Not detected** | Gul | Den siste nettverkssjekken fant ikke skriveren på IP-adressen. |
| **Print error** / **Scan failed** | Rød | Skriveren meldte en feil, eller nettverkssjekken mislyktes. |
| **Configured** | Gul | En skriver er valgt, men er ikke sjekket eller brukt ennå. |
| **No printer** | Gul | **No Printer** er valgt på dette nettbrettet. |
| **Web · no print** | Gul | Kiosken kjører i en nettleser, som ikke kan skrive ut etiketter. |

Trykk på indikatoren for å åpne skriverinnstillingene. Du kan også teste skriveren fra [Stasjonsdiagnostikk](./admin-settings.md#station-diagnostics). Hvis etiketter slutter å skrives ut, start der; se [Etiketter skrives ikke ut](./troubleshooting.md#labels-are-not-printing).

:::info
Hvis du flytter kiosken til et annet sted eller endrer nettverksoppsettet, går du tilbake til printerinnstillingene for å søke etter skrivere på nytt og oppdatere valget ditt.
:::

## Neste steg {#next-steps}

Når skriveren er konfigurert, er du klar til å begynne å sjekke inn. Se [innsjekkingsflyten](../check-in/index.md) for å lære hvordan hele prosessen fungerer, og start med [valg av tjeneste](../check-in/selecting-service.md). For å lage egne navnelapper og hentelapper, se [Etikettdesigneren](../../b1-admin/attendance/labels.md).

## Relaterte artikler {#related-articles}

- [Fullføre innsjekking](../check-in/completing-checkin.md#label-printing) -- hvilke etiketter som skrives ut og hva de inneholder
- [Feilsøking og oppførsel uten nett](./troubleshooting.md)
- [Administratorinnstillinger og PIN for kiosk](./admin-settings.md)
