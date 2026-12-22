---
title: "Skanne en innsjekkingskode fra telefonen"
sidebar_label: "Skanne koder"
description: "Skriv ut navnelapper på en B1 Checkin-kiosk for en familie som allerede har sjekket inn på telefonen, ved å skanne QR-koden fra B1 Church-appen."
---

# Skanne en innsjekkingskode fra telefonen

<div class="article-intro">

Familier som sjekker inn fra telefonen gjennom [selvinnsjekking i B1 Church](../../b1-church/checkin/self-checkin.md), trenger fortsatt navnelapper og en hentelapp. I stedet for å slå seg opp på nytt på kiosken, holder de QR-koden fra telefonen opp mot nettbrettets kamera, og kiosken skriver ut etikettene for den innsjekkingen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Familien har fullført [selvinnsjekking](../../b1-church/checkin/self-checkin.md) i B1 Church-appen for dagens gudstjeneste, og har skjermen **You're checked in!** med QR-koden åpen
- Kiosken har en [valgt skriver](../getting-started/printer-setup.md) -- skanning skriver bare ut etiketter
- Nettbrettet har gitt appen tilgang til kameraet (den spør første gang)

</div>

## Hva kiosken skanner

QR-koden på bekreftelsesskjermen på telefonen inneholder familiens **4-tegns sikkerhetskode** -- den samme koden som står på navnelappene og hentelappen deres. Kiosken slår opp koden blant dagens aktive innsjekkinger og skriver ut etikettene for alle den dekker, akkurat som den ville gjort etter en innsjekking på kiosken: en navnelapp for hver person i en gruppe med **Print Nametag**, og én hentelapp når noen er i en gruppe med **Parent Pickup**. Koden på etikettene samsvarer med koden på telefonen, så henting fungerer på samme måte.

Bare QR-koder leses av oppslagsskanneren. Strekkoden på den trykte etiketten kan skannes ved [utsjekking](./checking-out.md) i stedet.

## Skanne en kode

1. På [oppslagsskjermen](./looking-up-members.md) trykker du på **Scan code** (QR-ikonet under tastaturet).
2. Skjermen **Scan Code** åpnes med kameravisningen og hintet **Hold the QR code from your phone up to the camera**. Som standard brukes **frontkameraet**, slik at et veggmontert nettbrett vender mot personen (endre standarden under **Scanner camera** i [Admin Settings](../getting-started/admin-settings.md#the-admin-settings-options)); trykk på knappen **flip camera** i hjørnet av kameravisningen for å bytte til bakkameraet.
3. Hold telefonen stødig noen centimeter fra kameraet. Nettbrettet vibrerer når det har lest koden.
4. Kiosken viser **Printing your labels...** med bildene og fornavnene til personene den fant, og sender deretter etikettene til skriveren.
5. Når utskriften er ferdig, vises meldingen **Labels sent to printer**, og kiosken går tilbake til oppslagsskjermen, klar for neste familie.

Trykk på **tilbake-pilen** øverst på skanneskjermen når som helst for å gå tilbake til tastaturet uten å skanne.

:::info
Skanning registrerer aldri oppmøte -- det skjedde da familien sjekket inn på telefonen. Det kan heller ikke endre rommene deres. For å flytte et barn til en annen gruppe slår du opp familien etter [telefon eller navn](./looking-up-members.md) og sjekker dem inn på nytt; kiosken advarer om at de allerede er **Already Checked In**, og lar deg velge **Check In Again** med de nye gruppene.
:::

## Meldinger du kan se

| Melding | Betydning |
|---|---|
| **No active check-ins match that code. Check in on your phone first.** | Koden finnes ikke blant dagens aktive innsjekkinger. Familien har kanskje ikke fullført selvinnsjekkingen, har sjekket inn for en annen kirke, eller er allerede sjekket ut. Skann på nytt, eller slå dem opp etter telefon eller navn og sjekk dem inn på kiosken. |
| **Couldn't look up that code. Please try again.** | Oppslaget mislyktes, vanligvis fordi nettbrettet mistet forbindelsen. Sjekk Wi-Fi og skann på nytt. |
| **You're checked in! No printer is set up on this station.** | Koden ble funnet, men dette nettbrettet har **No Printer** valgt. Ingenting skrives ut. Velg en skriver i [skriverinnstillingene](../getting-started/printer-setup.md), eller send familien til en kiosk med skriver. |
| **You're checked in! No labels needed.** | Koden ble funnet, men ingen av familiens grupper har **Print Nametag** eller **Parent Pickup** slått på, så det er ingenting å skrive ut. |
| **Camera access is needed to scan check-in codes.** | Appen har ikke kameratillatelse. Trykk på **Allow Camera**, eller gi tillatelse i nettbrettets systeminnstillinger. |

Etter en feilmelding forblir kameraet på, slik at familien bare kan prøve igjen. Den samme koden ignoreres i noen sekunder etter at den er lest, så hvis telefonen holdes foran kameraet, skrives etikettene ikke ut to ganger.

## Starte på skanneren {#starting-on-the-scanner}

Hvis de fleste familiene på en stasjon sjekker inn på telefonen sin, åpner du [Admin Settings](../getting-started/admin-settings.md) og slår på **Start on scanner**. Oppslagsskjermen åpnes da rett på kameraet, og etter at hver familiens etiketter er skrevet ut, blir kiosken på skanneren i stedet for å gå tilbake til tastaturet.

En familie uten innsjekking på telefon kan fortsatt bruke tastaturet: trykk på **tilbake-pilen** på skanneskjermen for å komme til søk etter telefon og navn. Neste gang oppslagsskjermen lastes (etter at den familiens innsjekking er ferdig), åpnes skanneren igjen.

Innstillingen lagres bare på det nettbrettet, så du kan ha én skannerførst-stasjon ved siden av en vanlig selvbetjent kiosk.

## Relaterte artikler

- [Selvinnsjekking](../../b1-church/checkin/self-checkin.md) -- hvordan familier sjekker inn fra B1 Church-appen
- [Slå opp medlemmer](./looking-up-members.md) -- tastaturet og navnesøket
- [Fullføre innsjekking](./completing-checkin.md#label-printing) -- hvilke etiketter som skrives ut, og hvorfor
- [Utsjekking og barnesikkerhet](./checking-out.md) -- skanne den trykte etiketten ved henting
- [Skriveroppsett](../getting-started/printer-setup.md)
