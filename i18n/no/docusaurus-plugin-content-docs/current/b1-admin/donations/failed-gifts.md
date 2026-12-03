---
title: "Mislykkede gjentakende gaver"
description: "Finn gjentakende gaver betalingsløsningen ikke kunne trekke inn i B1 Admin, prøv dem på nytt, følg påminnelsene givere får på e-post, og fjern mislykkede hendelser fra betalingsløsningen."
---

# Mislykkede gjentakende gaver

<div class="article-intro">

Når en givers planlagte gave ikke kan belastes -- et utløpt kort, en avvist betaling, en tom konto -- registrerer B1 den som en mislykket gave i stedet for å stille og rolig forkaste den. Siden **Failed Gifts** samler disse på ett sted, slik at du kan prøve belastningen på nytt eller følge opp giveren, og B1 sender e-post til giveren på dine vegne mens gaven er ubetalt.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **View Donations** for å åpne **Failed Gifts**, og **Edit Donations** for å bruke **Retry**
- Mislykkede belastninger rapporteres av Stripe-webhooks. Hvis menigheten din koblet til Stripe før denne funksjonen fantes, åpner du **Settings**, klikker redigeringsknappen på **Giving** og klikker **Save** én gang for å oppdatere webhooken (se [Oppsett av nettgiving](online-giving-setup.md#failed-recurring-gifts))

</div>

## Hvordan en gave havner her

Hver gang Stripe prøver å trekke inn en gjentakende gave og betalingen mislykkes, sier den fra til B1, og B1 lagrer en gave med statusen **Failed** for det forsøket. Mislykkede gaver holdes utenfor batchsummene, oppsummeringsdashbordet, fondsummene, kampanjefremdriften og gaveoversiktene, slik at rapportene dine bare teller penger som har kommet inn. Bare Stripe rapporterer mislykkede gjentakende belastninger til B1; engangsgaver som avvises i kassen, blir aldri en registrering.

## Siden Failed Gifts

Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), utvid **Donations**, og klikk **Failed Gifts** (eller gå til **/donations/failed**). Siden har tittelen **Failed Recurring Gifts**, og undertittelen oppsummerer listen: «3 failed · $275 at risk». Beløpet omregnes til menighetens valuta hvis gavene ble gitt i en annen valuta.

Hver rad viser:

- **Person** -- giveren, lenket til personposten når du kan se personer, eller **Anonymous**
- **Amount** -- i valutaen gaven ble forsøkt i
- **Date** -- datoen for det mislykkede forsøket
- **Gateway Message** -- grunnen betalingsløsningen oppga, for eksempel kortutsteders avslagsmelding. Lange meldinger forkortes; hold musepekeren over for å lese hele teksten
- **Retry** -- en knapp for personer med **Edit Donations**, vist når betalingsløsningen din kan prøve på nytt (Stripe)

Når ingenting står igjen, står det «No failed recurring gifts.» på siden.

## Prøve en belastning på nytt

Når giveren har rettet problemet -- oppdatert kortet sitt på B1.church, eller du har lagt til en ny betalingsmetode for dem (se [Administrere en givers betalingsmetoder](person-giving.md#managing-a-donors-payment-methods)) -- klikker du **Retry** på raden. B1 ber Stripe om å trekke inn den åpne fakturaen på nytt.

- Hvis belastningen går gjennom, endres gavens status til **Complete**, den forsvinner fra denne listen, og den telles i summer og oversikter som alle andre gaver.
- Hvis belastningen avvises igjen, blir raden stående, og en melding vises øverst på siden: «The retry was declined.  Ask the donor to update their payment method.» (eller betalingsløsningens egen feilmelding).

Bare gaver som fortsatt har statusen **Failed** kan prøves på nytt, og bare gjennom en betalingsløsning som støtter det. Du kan ikke endre beløp eller betalingsmetode fra denne siden; selve givers gjentakende gave redigeres fra personposten deres under **Recurring**.

## Hva giveren får {#what-the-donor-receives}

B1 sender giveren en e-post automatisk, til e-postadressen på personposten deres, så du trenger vanligvis ikke å jage den første feilen selv:

| Når | E-post |
|------|-------|
| Dagen belastningen mislykkes | «We couldn't process your recurring gift» |
| 3 dager senere, hvis fortsatt ubetalt | «Your recurring gift still hasn't gone through» |
| 7 dager senere, hvis fortsatt ubetalt | «Last reminder about your recurring gift» |

Hver e-post har emnet «Your Recurring Donation Needs Attention», nevner beløpet og datoen for forsøket, sier at banken eller kortutsteder avslo betalingen, og har en lenke **Update your payment method** som åpner givers side **Giving** på B1.church-nettstedet ditt. Hver påminnelse sendes bare én gang per mislykket gave. Givere uten e-postadresse på fil får ingenting, så sjekk **Gateway Message** og kontakt dem på en annen måte.

Hvis Stripe gir opp etter sine egne forsøk og kansellerer den gjentakende gaven, får giveren én e-post til, «Your Recurring Donation Was Canceled», som forklarer at det ikke blir flere belastninger, og inviterer dem til å sette opp gaven på nytt. En gjentakende gave som du eller giveren kansellerer med vilje, sender ingen e-post.

:::tip
En arbeidsflyt-utløser **Recurring gift · Created** [workflow trigger](../serving/workflows.md#triggers) kan legge en giver til en oppfølgingstavle når de setter opp en ny plan, og det er et godt sted å bekrefte at en gave som ble kansellert etter gjentatte mislykkede forsøk, er erstattet.
:::

## Mislykkede betalingshendelser på siden Batches {#failed-gateway-events-on-the-batches-page}

Adskilt fra mislykkede gaver fører B1 en logg over problemhendelser som betalingsløsningen din har rapportert. Når det finnes noen, vises en knapp **Failed events (2)** øverst på **Donations > Batches**; tallet teller hendelsene som ikke er merket som løst. Klikk på den for å vise eller skjule panelet **Failed Donations** under batchlisten.

Hver hendelse viser hendelsestypen og datoen, **Person** den gjelder (lenket når du kan se personer), navnet på **Event** (lenket til hendelsen i betalingsløsningens dashbord når leverandøren støtter det), og **Message** fra betalingsløsningen. Når du har håndtert en hendelse, klikker du **Mark as Resolved**; oppføringen går fra rød til vanlig tekst og faller ut av telletallet. Klikk **Mark as Unresolved** for å åpne den igjen. Å lagre denne endringen krever **Edit Donations**.

## Ventende gaver

Banknavnede gaver (ACH) bruker noen dager på å gjøres opp. Mens Stripe venter, vises gaven i batchen sin med et merke **Pending** og beløpet i oransje; den er allerede med i batchsummen. Når betalingen gjøres opp, blir den **Complete** uten at du gjør noe. Hvis banken avviser den, blir den en mislykket gave og dukker opp på denne siden.

## Relaterte artikler

- [Oppsett av nettgiving](online-giving-setup.md) -- koble til Stripe og oppdatere webhooken
- [Giving på en persons post](person-giving.md) -- endre en givers gjentakende gave eller betalingsmetoder
- [Gavebatcher](batches.md) -- der panelet **Failed events** ligger
- [Registrere gaver](recording-donations.md#gift-statuses) -- hva **Pending**, **Refunded** og **Failed** betyr på en gave
