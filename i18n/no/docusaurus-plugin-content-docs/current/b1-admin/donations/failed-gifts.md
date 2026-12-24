---
title: "Mislykkede gaver"
description: "Finn gjentakende og engangsgaver fra bank som betalingsgatewayen ikke kunne innkreve i B1 Admin, prøv dem på nytt, følg påminnelsesepostene givere får, og fjern mislykkede gatewayhendelser."
---

# Mislykkede gaver

<div class="article-intro">

Når en givers planlagte gave ikke kan belastes, eller en engangsgave fra bank blir returnert -- et utløpt kort, en avvist betaling, en tom konto -- registrerer B1 den som en mislykket gave i stedet for å stille droppe den. Siden **Failed Gifts** samler disse på ett sted, slik at du kan prøve belastningen på nytt eller følge opp giveren, og B1 sender e-post til giveren på dine vegne så lenge gaven er ubetalt.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **View Donations** for å åpne **Failed Gifts**, og **Edit Donations** for å bruke **Retry**
- Mislykkede belastninger rapporteres av gatewayens webhook (Stripe eller Kingdom Funding). Hvis menigheten din koblet til Stripe før denne funksjonen fantes, åpner du **Settings**, klikker på edit under **Giving** og klikker på **Save** én gang for å oppdatere webhooken. På Kingdom Funding må du passe på at webhooken i kontrollpanelet til Kingdom Funding sender mislykkede transaksjoner i tillegg til vellykkede (se [Oppsett av nettgivning](online-giving-setup.md#failed-recurring-gifts))

</div>

## Hvordan en gave havner her

Hver gang Stripe eller Kingdom Funding forsøker å innkreve en gjentakende gave og betalingen mislykkes, sier de fra til B1, og B1 lagrer en gave med statusen **Failed** for det forsøket. Mislykkede gaver holdes utenfor batchsummer, oppsummeringsdashbordet, fundsummer, kampanjefremdrift og givreoppgaver, slik at rapportene dine bare teller penger som faktisk er kommet inn. Bare Stripe og Kingdom Funding rapporterer mislykkede gjentakende belastninger til B1. En engangsgave fra en bankkonto vises også her hvis banken avviser den etter betaling; engangsgaver som avvises ved betaling, blir aldri en post. På Kingdom Funding registreres en mislykket belastning bare når B1 kan se hvilken givers lagrede betalingsmetode den gjaldt, siden det uten giver ikke finnes noen å sende e-post til og ingenting å prøve på nytt.

## Siden Failed Gifts

Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), utvid **Donations**, og klikk på **Failed Gifts** (eller gå til **/donations/failed**). Undertittelen under sidetittelen oppsummerer listen: «3 failed · $275 at risk». Beløpet omregnes til din menighetsvaluta hvis gavene ble gjort i en annen valuta.

Hver rad viser:

- **Person** -- giveren, lenket til personposten deres hvis du kan se personer, eller **Anonymous**
- **Amount** -- i valutaen gaven ble forsøkt i
- **Date** -- datoen for det mislykkede forsøket
- **Gateway Message** -- årsaken gatewayen oppga, for eksempel avvisningsmeldingen fra kortutstederen. Lange meldinger forkortes; hold musepekeren over for å lese hele teksten
- **Retry** -- en knapp for personer med **Edit Donations**, vist når gatewayen din kan prøve på nytt (Stripe eller Kingdom Funding)

Når ingenting er utestående, står det «No failed gifts.» på siden.

## Prøve en belastning på nytt

Når giveren har løst problemet -- oppdatert kortet sitt i B1.church, eller du har lagt til en ny betalingsmetode for dem (se [Administrere en givers betalingsmetoder](person-giving.md#managing-a-donors-payment-methods)) -- klikker du på **Retry** på raden. På Stripe ber B1 Stripe om å innkreve den åpne fakturaen på nytt. På Kingdom Funding belaster B1 givers lagrede kort eller bankkonto én gang for gavens beløp.

- Hvis belastningen går gjennom, endres gavens status til **Complete**, den forsvinner fra denne listen, og den teller i summer og oppgaver som alle andre gaver.
- Hvis belastningen avvises igjen, blir raden stående, og en melding vises øverst på siden: «The retry was declined.  Ask the donor to update their payment method.» (eller gatewayens egen feilmelding).

Bare gaver som fortsatt har statusen **Failed** kan prøves på nytt, og bare via en gateway som støtter det. Du kan ikke endre beløpet eller betalingsmetoden fra denne siden; selve den gjentakende gaven til giveren redigeres fra personposten deres under **Recurring**.

## Hva giveren mottar {#what-the-donor-receives}

B1 sender giveren automatisk en e-post til e-postadressen på personposten deres, så du trenger vanligvis ikke å følge opp den første feilen selv:

| Når | E-post |
|------|-------|
| Dagen belastningen mislykkes | «We couldn't process your recurring gift» |
| 3 dager senere, hvis fortsatt ubetalt | «Your recurring gift still hasn't gone through» |
| 7 dager senere, hvis fortsatt ubetalt | «Last reminder about your recurring gift» |

Hver e-post har emnet «Your Recurring Donation Needs Attention», nevner beløpet og datoen for forsøket, sier at banken eller kortutstederen avviste betalingen, og har en lenke **Update your payment method** som åpner givers side **Giving** på B1.church-nettstedet ditt. Hver påminnelse sendes bare én gang per mislykket gave. Givere uten e-postadresse registrert får ingenting, så sjekk **Gateway Message** og kontakt dem på en annen måte.

Hvis Stripe gir opp etter sine egne forsøk og kansellerer den gjentakende gaven, får giveren én e-post til, «Your Recurring Donation Was Canceled», som forklarer at det ikke blir flere belastninger og inviterer dem til å sette opp gaven på nytt. En gjentakende gave som du eller giveren kansellerer med vilje, sender ingen e-post.

:::tip
Utløseren for arbeidsflyt **Recurring gift · Created** [workflow trigger](../serving/workflows.md#triggers) kan legge en giver til en oppfølgingstavle når de setter opp en ny plan, noe som er et godt sted å bekrefte at en gave som ble kansellert etter gjentatte feil, har blitt erstattet.
:::

## Mislykkede gatewayhendelser på siden Batches {#failed-gateway-events-on-the-batches-page}

Adskilt fra mislykkede gaver fører B1 en logg over problemhendelser rapportert av betalingsgatewayen din. Når det finnes noen, vises en knapp **Failed events (2)** øverst på **Donations > Batches**; tallet teller hendelser som ikke er merket som løst. Klikk på den for å vise eller skjule panelet **Failed Donations** under batchlisten.

Hver hendelse viser hendelsestypen og datoen, **Person** den gjelder (lenket når du kan se personer), navnet på **Event** (lenket til hendelsen i gatewayens dashbord når leverandøren støtter det) og **Message** fra gatewayen. Når du har håndtert en hendelse, klikker du på **Mark as Resolved**; oppføringen endres fra rødt til vanlig tekst og faller ut av tallet. Klikk på **Mark as Unresolved** for å åpne den igjen. Lagring av denne endringen krever **Edit Donations**.

## Ventende gaver

Banktransaksjoner (ACH) bruker noen dager på å gjøres opp. Mens Stripe venter, vises gaven i batchen sin med et merke **Pending** og beløpet i oransje; den er allerede regnet med i batchsummen. Når betalingen er gjort opp, blir den **Complete** uten at du må gjøre noe. Hvis banken avviser den, blir den en mislykket gave og vises på denne siden.

## Relaterte artikler

- [Oppsett av nettgivning](online-giving-setup.md) -- koble til Stripe eller Kingdom Funding og sette opp webhooken
- [Givning på en persons post](person-giving.md) -- endre en givers gjentakende gave eller betalingsmetoder
- [Gavebatcher](batches.md) -- der panelet **Failed events** ligger
- [Registrere gaver](recording-donations.md#gift-statuses) -- hva **Pending**, **Refunded** og **Failed** betyr for en gave
