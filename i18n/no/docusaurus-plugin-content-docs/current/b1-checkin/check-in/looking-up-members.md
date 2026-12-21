---
title: "Slå opp medlemmer"
description: "Finn familien din på B1 Checkin-kiosken ved å skrive inn sifre fra telefonnummeret eller et etternavn, se resultatene mens du skriver, skann en innsjekkingskode fra telefonen, og registrer deg som gjest hvis du er første gang på besøk."
---

# Slå opp medlemmer

<div class="article-intro">

Etter at du har valgt en gudstjeneste, kommer du til skjermbildet for oppslag av medlemmer -- skjermen kiosken står på mellom familiene. Der møtes du av **Welcome! Let's check you in.** og et telefontastatur. Søk med telefonnummer eller etternavn, trykk på navnet ditt, så laster kiosken inn husstanden din.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Velg en gudstjeneste](./selecting-service.md) fra skjermbildet for gudstjenester
- Kontroller at husstanden din er [lagt inn i systemet](../../b1-admin/people/adding-people.md) av en kirkeadministrator

</div>

## Søke med telefonnummer {#searching-by-phone-number}

Oppslagsskjermen åpnes i telefonmodus med et stort tastatur på skjermen.

1. Skriv inn minst de **siste 4 sifrene** av et telefonnummer som er registrert for en person i husstanden din. Sifrene vises over tastaturet, formatert som et telefonnummer etter hvert som du skriver; kiosken godtar opptil 10 sifre. Hintet **Your full number works too** minner deg på at det går bra å skrive mer.
2. Treff begynner å dukke opp over tastaturet et øyeblikk etter at du har sluttet å skrive (se [Resultater mens du skriver](#results-as-you-type)). Trykk på navnet ditt for å fortsette, eller trykk på **Search** for å få hele resultatskjermen.

Hvis du skriver nøyaktig 4 sifre, sammenlignes de med de **siste 4 sifrene** i telefonnumrene som er registrert. Hvis du skriver mer enn 4, brukes hele nummeret du skrev inn. Bruk tilbaketasten for å rette et siffer, eller tømknappen for å starte på nytt.

## Søke med navn {#searching-by-name}

1. Trykk på **Search by name** (tastaturtasten nederst til venstre på tastaturet).
2. I boksen **Enter last name** skriver du inn minst **2 bokstaver** av etternavnet. Skjermen minner deg på det: **Please enter at least two letters of the last name.**
3. Treff vises under boksen etter hvert som du skriver. Trykk på navnet ditt, eller trykk på **Search** (eller søketasten på tastaturet) for å få hele resultatskjermen.

For å gå tilbake til tastaturet trykker du på **Use phone number**.

## Resultater mens du skriver {#results-as-you-type}

Du må ikke trykke på **Search**. Når du har skrevet inn minst 4 sifre eller 2 bokstaver, vises treff under tastaturet eller navneboksen et øyeblikk etter at du har sluttet å skrive, og listen oppdateres etter hvert som du fortsetter. Trykk på en person i listen for å fortsette. Hvis ingenting samsvarer ennå, står det **No Matches Found** i listen; skriv videre eller kontroller nummeret.

Hvis du trykker på **Search**, vises i stedet hele resultatskjermen, med antall resultater øverst (for eksempel **3 results**) og en knapp **Back to keypad**. Hvert resultat viser personens **navn** og **bilde** (hvis det finnes et på fil).

## Velge en person {#selecting-a-person}

Trykk på en persons rad. Kiosken laster inn alle medlemmene i personens husstand og åpner [gjennomgangen av husstanden](./household-review.md). Raden viser en spinner mens den lastes.

Hvis ingen resultater blir funnet, viser skjermen **No Matches Found** med et hint om å prøve et annet telefonnummer eller etternavn. Trykk på **Try again** for å tømme søket, eller på **Search by name** / **Use phone number** for å bytte modus. Hvis selve søket mislykkes -- vanligvis fordi nettbrettet mistet forbindelsen -- viser kiosken **Unable to complete search. Please try again.**

:::tip
Å søke med de siste 4 sifrene i et telefonnummer er den raskeste måten å finne familien din på. Oppfordre medlemmene til å bruke denne metoden for en raskere innsjekking.
:::

:::warning
Hver voksens mobilnummer må stå på personregistreringen for at telefonsøket skal finne vedkommende. Hvis en familie ikke kan finnes med telefon, søk med etternavn, eller be en frivillig om hjelp til å få [telefonnummeret lagt til](../../b1-admin/people/adding-people.md). Førstegangsbesøkende kan bruke [Registrer deg som gjest](#registering-as-a-guest) når det er slått på.
:::

## Andre knapper på oppslagsskjermen {#other-buttons-on-the-lookup-screen}

Under tastaturet kan du se opptil tre flere handlinger, avhengig av hvordan menigheten og dette nettbrettet er satt opp:

- **Scan code** -- for familier som allerede [har sjekket inn på telefonen sin](./scanning-codes.md) og trenger at etiketter skrives ut.
- **Register as guest** -- vises når menigheten har slått på QR-registrering for gjester (se nedenfor).
- **Check out** -- vises bare på [Assisted Check-in-stasjoner](../getting-started/admin-settings.md#self-service-and-manned-stations); åpner [utsjekkingsflyten](./checking-out.md). En Checkout-stasjon åpner på utsjekkingstastaturet i stedet for denne skjermen.
- **Arrival list** -- vises bare på Assisted Check-in-stasjoner; en venteliste med telefonsifre for familier som ankommer mens kiosken er frakoblet. Se [Holde en venteliste under et avbrudd](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Hvis kiosken står urørt på denne skjermen lenge nok, starter menighetens [hvileskjerm](../getting-started/kiosk-display.md#idle-screen) med lysbildefremvisning (når en er satt opp). Trykk hvor som helst for å gå tilbake til tastaturet.

## Registrere deg som gjest {#registering-as-a-guest}

Hvis menigheten din har QR-registrering for gjester slått på, vises en lenke **Register as guest** under tastaturet på oppslagsskjermen. Førstegangsbesøkende kan bruke den til å legge familien sin inn i menighetens system før innsjekking.

1. Trykk på **Register as guest**. Et vindu åpnes med en QR-kode og meldingen **Scan to register as a guest**.
2. Velg hvordan du vil fylle ut [registreringsskjemaet for gjester](../../b1-church/checkin/guest-registration.md):
   - **På telefonen din** -- Skann QR-koden, fyll ut skjemaet på telefonen, og trykk på **OK** for å lukke vinduet.
   - **På kiosken** -- Trykk på **Register here** for å åpne det samme skjemaet direkte på nettbrettet. Fyll det ut og trykk på **Register**, og trykk deretter på **Done** (eller tilbakepilen) for å gå tilbake til oppslagsskjermen. Når kiosken kjører i en nettleser, står det på denne knappen **Show larger QR code**, og den åpner en QR-kode i fullskjerm å skanne i stedet for skjemaet.
3. Når du er registrert, søker du etter familien din med navn eller telefonnummer for å sjekke inn.

:::info
Skjemaet som åpnes med **Register here**, blir på siden for gjesteregistrering -- besøkende kan ikke bla til andre deler av menighetens nettside fra kiosken. Hvis ingen berører eller skriver i skjemaet på 2 minutter, lukker kiosken det og går tilbake til oppslagsskjermen. Hver gang skjemaet lukkes, tømmes alt som er skrevet inn i det, slik at neste familie starter med et tomt skjema.
:::

Menighetens ansatte slår dette på og velger feltene i skjemaet i B1 Admin; se [Gjesteregistrering via QR-kode](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code).

## Skrive ut etiketter for innsjekking på telefon {#printing-labels-for-a-phone-check-in}

Familier som allerede har sjekket inn på telefonen sin via [B1 Church-selvinnsjekking](../../b1-church/checkin/self-checkin.md), kan skrive ut navnelappene sine på kiosken uten å slå seg opp selv: trykk på **Scan code** og hold QR-koden fra telefonen opp mot kameraet. En stasjon kan også settes til å åpne på skanneren. Begge deler er beskrevet i [Skanne en innsjekkingskode fra telefonen](./scanning-codes.md).

## Neste steg {#next-step}

Etter at du har valgt en person, [gjennomgår du husstanden din](./household-review.md) og administrerer gruppetilordningene.

## Relaterte artikler {#related-articles}

- [Skanne en innsjekkingskode fra telefonen](./scanning-codes.md)
- [Gjennomgå husstanden din](./household-review.md)
- [Utsjekking og barnesikkerhet](./checking-out.md)
- [Kioskvisning, hvileskjerm og språk](../getting-started/kiosk-display.md)
