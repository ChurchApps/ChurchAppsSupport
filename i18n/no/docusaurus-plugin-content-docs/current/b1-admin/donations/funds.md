---
title: "Administrere fond"
description: "Opprett og organiser gavefond i B1 Admin, angi skattefradrag og givernes synlighet, og gå gjennom fondsummer og gavehistorikk til rapportering."
---

# Administrere fond

<div class="article-intro">

Fond lar deg kategorisere gaver etter formål, slik at du kan følge hvor mye menigheten får inn for hvert område i tjenesten. Vanlige fond er Generelt fond, Byggefond, Misjon og Ungdomsarbeid, men du kan opprette så mange du trenger.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **View Donation Summaries** for å åpne siden Funds, **View Donations** for å åpne et fonds detaljside eller **Giving Link**, og **Edit Donations** for å legge til, redigere eller slette fond (se [Hvem kan se hva](index.md#who-can-see-what))
- Bestem hvilke giving-kategorier menigheten trenger, og om hver av dem skal være skattefradragsberettiget

</div>

## Siden Funds {#the-funds-page}

Gå til **Donations > Funds** for å se en liste over alle fondene dine. Hver rad viser fondets navn og **Tax Status** (skattefradragsberettiget eller ikke), som avgjør om gaver til fondet vises på årlige [gaveoversikter](giving-statements.md).

## Opprette et nytt fond {#creating-a-new-fund}

1. Klikk **Add Fund** øverst på siden.
2. Skriv inn et navn på fondet (f.eks. «Byggefond»).
3. Valgfritt: skriv inn en **Description** (opptil 500 tegn; en teller under boksen viser hvor mange du har brukt), for eksempel hva fondet går til. Givere ser den under fondet på gaveskjemaet.
4. Kryss av i boksen **Tax Deductible** hvis gaver til dette fondet skal tas med i gaveoversiktene. Teksten under boksen endrer seg i takt med det: «Tracks donations.» når boksen er avkrysset, eller «Tracks non-donation transactions like camp registrations, tshirts, event tickets, etc.» når den ikke er det. Gaver til fond som ikke er skattefradragsberettiget, vises fortsatt i giverens gaver på personposten deres, og en kvittering for én gave for dem utelater formuleringen om at det ikke er gitt varer eller tjenester.
5. La **Visible to Donors** være avkrysset for å vise fondet på de offentlige skjemaene for gaver og for medlemmer, eller fjern krysset for å skjule fondet for givere, men fortsatt bruke det til manuelt registrerte gaver.
6. Klikk **Save**.

Det nye fondet vises med en gang i listen din, og er tilgjengelig når du registrerer gaver.

## Redigere og slette fond {#editing-and-deleting-funds}

- For å redigere et fond klikker du **Edit** på raden. Du kan endre navnet eller **Description**, slå skattefradragsinnstillingen av eller på, eller slå **Visible to Donors** av eller på for å vise eller skjule fondet på gaveskjemaene.
- For å slette et fond åpner du redigeringsskjemaet, klikker **Delete** og bekrefter.
- For å dele en lenke som åpner giving-siden din med dette fondet allerede valgt, klikker du **Giving Link** på raden (se [Lenker med forhåndsvalgt fond og beløp](online-giving-setup.md#links-with-a-preset-fund-and-amount)).
- For å dele en lenke til selve giving-siden, uten at noe fond er valgt, klikker du **Giving Page Link** øverst på siden. Begge dialogene viser en QR-kode og et valg for **Start as a recurring gift**.

## Fondbeskrivelser på gaveskjemaet {#fund-descriptions-on-the-giving-form}

Når en giver velger et fond på det offentlige skjemaet for gaver eller for medlemmer, vises fondets **Description** med mindre tekst under det. Den vises også når en giver åpner et fonds giving-lenke. Bruk den til å forklare hva fondet er til for, for eksempel «Dekker stipend til sommerleiren for ungdom.» Beskrivelsen er ren tekst, så lenker og formatering vises slik du skrev dem. La den være tom, så vises ingenting ekstra.

:::warning
Å slette et fond fjerner ikke gaver som tidligere er tilordnet det. Disse gaveregistreringene blir liggende i systemet, men fondet er ikke lenger tilgjengelig for nye gaver.
:::

:::info
Fond som er skjult for givere, viser et merke **Hidden** ved siden av navnet i denne listen. Skjulte fond fungerer fortsatt for gaver som registreres manuelt i B1 Admin – de vises bare ikke som et valg på de offentlige skjemaene for gaver eller for medlemmer. Et skjult fond tar fortsatt imot gaver på nettet gjennom sin egen **Giving Link**, så du kan kjøre en stille innsamling ved å dele lenken eller QR-koden med en mindre gruppe uten å liste fondet for alle.
:::

## Se detaljer for et fond {#viewing-fund-details}

Klikk på et **fondnavn** for å åpne detaljsiden (navnet er bare en lenke for personer med **View Donations**). Denne siden viser:

- **Summary** – en linje under sidetittelen med antall gaver, antall givere og totalbeløpet for perioden som vises. Hvis det er gitt gaver i mer enn én valuta, omregnes totalen til menighetens valuta og merkes med «Converted at current exchange rates».
- **Årsknapper** – de siste ti årene; siden åpnes på inneværende år, og når du klikker på et år, vises perioden 1. januar til 31. desember for det kalenderåret
- **Datoperiodefilter** – angi en **Start Date** og **End Date** og klikk **Filter** for å snevre inn resultatene til en bestemt tidsperiode
- **Gavehistorikk** – en liste over gaver til dette fondet med **Date**, en lenke **View batch**, **Donor** (lenket til personposten når du har tilgang til personer, ellers **Anonymous**) og **Amount** i valutaen gaven ble gitt i. Klikk **Export** over listen for å laste den ned som CSV.

Denne visningen er nyttig når du skal rapportere om et bestemt giveprosjekt eller følge fremdriften mot et innsamlingsmål.

## Sortere og eksportere {#sorting-and-exporting}

- Bruk kolonneoverskriftene for å sortere fondene etter navn.
- Klikk **Export** øverst på siden for å laste ned fondlisten din som et regneark (CSV).

:::tip
Sett opp fondene dine før du begynner å [registrere gaver](recording-donations.md). Når alle fond er på plass, blir gavene kategorisert riktig fra starten av.
:::

## Neste steg {#next-steps}

Når fondene dine er satt opp, kan du tilordne dem til gaver når du [registrerer gaver](recording-donations.md) i en batch. Sørg for å merke de riktige fondene som skattefradragsberettiget før du lager [gaveoversikter](giving-statements.md).
