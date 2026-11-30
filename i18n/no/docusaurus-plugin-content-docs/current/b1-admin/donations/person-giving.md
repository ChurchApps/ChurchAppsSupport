---
title: "Giving på en persons post"
description: "Se en givers fullstendige givehistorikk i B1 Admin, skriv ut oppgaven, eksporter den, og administrer vedkommendes faste gaver og lagrede betalingsmetoder fra personposten."
---

# Giving på en persons post

<div class="article-intro">

Hver personpost i B1 Admin har en givingsdel. Den viser hva personen (og husstanden) har gitt i år, åpnes til en fullstendig oversikt over hver gave på fil, og lar ansatte skrive ut en oppgave, eksportere historikken, gi på giverens vegne, og administrere giverens faste gaver og lagrede betalingsmetoder -- alt uten å forlate posten.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **View Donations** for å se giving på en personpost i det hele tatt. **Log a gift** krever også **Edit Donations** (se [Hvem kan se hva](index.md#who-can-see-what))
- Nettbasert giving må være [satt opp](online-giving-setup.md) for at verktøyene **Give**, **Recurring** og **Payment methods** skal fungere; historikken, oppgaven og CSV-filen fungerer også for kontant- og sjekkgaver

</div>

## Givekortet {#the-donations-card}

Åpne en person under **People**. Blant kortene på posten finnes **Donations**. Det viser:

- Årets totalsum, etterfulgt av «in 2026 · 12 gifts». Hvis personen bor i en husstand med andre, dekker totalsummen alle husstandsmedlemmene, og linjen legger til «whole household».
- En kort tabell med de siste gavene i år (opptil fem) med **Date**, **Fund** og **Amount**. Når mer enn ett husstandsmedlem har gitt, viser en kolonne **Given by** hvem som ga. Under tabellen står «showing latest 5» når det finnes flere.
- Lenker til **Log a gift** (hvis du har **Edit Donations**; se [Registrere en gave fra en persons post](recording-donations.md#logging-a-gift-from-a-persons-record)), **All years** og **2026 statement**, som åpner årets oppgave i utskriftsvisningen.

Hvis ingen i husstanden har gitt i år, står det «No gifts recorded in 2026.» (eller «No household gifts recorded in 2026.») og, når det finnes eldre giving, «Last gift Mar 3, 2025.», slik at du kan skille en giver som har sluttet fra noen som aldri har gitt.

:::info
Hvis menigheten din har slått på [Personvern for giving](../settings/church-settings.md#giving-privacy), står det «Giving is hidden on person records.» på kortet, og det vises en lenke **Show giving** i stedet for beløp. Klikk på den for å laste personens giving; den skjules igjen når du åpner en annen post.
:::

## Visningen for giving {#the-giving-view}

Klikk på **All years** for å åpne personens fullstendige visning for giving. En lenke **Back** øverst går tilbake til posten, og **Log a gift** står ved siden av for personer med **Edit Donations**.

Oversikten **Giving** viser:

- En hovedsum for valgt år og en oppsummeringslinje, for eksempel «14 gifts in 2026 · $8,450.00 since 2019» -- det andre tallet er alt som finnes på fil for denne personen.
- Knapper for **Year** for alle årene personen har gitt, pluss inneværende år og **All years**. Visningen åpnes på inneværende år, eller på det siste året med gaver hvis det ikke finnes noen i år. Hvis oppgaveåret ditt ikke starter i januar, bruker knappene oppgaveår som **2025–2026** (se [Startmåned for oppgaveår](giving-statements.md#statement-year-start-month)).
- Gavene for det året, én rad per fond gaven gikk til, med **Batch** (en lenke **View batch** som åpner batchen gaven ble registrert i), **Date**, **Method** (med sjekknummer eller kortsiffer), **Fund**, **Notes** og **Amount**. Gaver til fond som ikke er fradragsberettigede, er med her, selv om de utelates fra oppgavene.

Ved siden av hovedsummen står handlingene:

- **Statement** -- skriver ut oppgaven for valgt år (skjult på **All years**). Oppgaven åpnes i en utskriftsvisning med knappene **Print** og **Close**, og går tilbake til posten etter at du har skrevet ut. Den har samme oppsett som [Givingsoppgaver](giving-statements.md#whats-on-a-statement).
- **CSV** -- laster ned gavene som vises, som `2026_donations.csv` (eller `all_donations.csv`), med kolonnene amount, donationDate, fundName, method, methodDetails og notes.
- **Give** -- gi på giverens vegne (vises bare når en givingsleverandør er koblet til).
- **Recurring** -- giverens planlagte gaver.
- **Payment methods** -- giverens lagrede kort og bankkontoer.

Hver av de tre siste åpnes i stedet for oversikten, med en tilbakelenke **Giving** for å gå tilbake.

## Gi på en givers vegne {#giving-on-a-donors-behalf}

Bruk **Give** når en giver ringer inn en kortgave eller ber deg belaste et kort de har på fil.

1. Klikk på **Give**. Velg **Make a Donation** for en engangsgave eller **Make a Recurring Donation** for en plan.
2. Velg en lagret betalingsmetode, eller velg å skrive inn et nytt kort. Med avkrysningsboksen **Save this card for future donations** avkrysset, beholdes det nye kortet på giverens post til neste gang.
3. For en fast gave setter du **Start Date** og **Frequency** (**Weekly**, **Bi-Weekly**, **Monthly**, **Quarterly** eller **Annually**).
4. Under **Fund** skriver du inn beløpet for hvert fond, og bruker **Add More** for å dele gaven. Bare fond merket **Visible to Donors** tilbys her, på samme måte som på givesiden.
5. Hvis giveren vil dekke behandlingsgebyret, krysser du av i boksen som sier «I'll generously add ... to cover the transaction fees so you can keep 100% of my donation.» (Hvis menigheten din påtvinger gebyrer, viser skjemaet i stedet «Transaction fees of ... are applied.»; se [Giving-innstillinger](giving-settings.md#transaction-fee-switch).) **Total Donation Amount** oppdateres underveis.
6. Legg til eventuelle **Notes**, og klikk deretter **Preview Donation**. Forhåndsvisningen viser giveren, **Donation Type**, **Donation Date** eller **Starting On**, **Funds**, **Donation Method**, eventuelt **Transaction Fee**, og **Total**. Klikk **Donate** for å belaste kortet.

Gaven belastes gjennom leverandøren din og registreres under giveren som alle andre nettgaver, og giverens e-postadresse får den automatiske takkeeposten (se [Givermeldinger](online-giving-setup.md#donor-emails)).

:::warning
Å gi på en annens vegne krever **Edit Donations**. Uten den registrerer B1 gaven på *din egen* personpost, ikke giverens, selv om du åpnet skjemaet fra hans eller hennes side. Beløpet må være minst 0,50 i din valuta.
:::

## Administrere en givers faste gaver {#managing-a-donors-recurring-gifts}

Klikk på **Recurring** for å åpne **Recurring Donations**. Hver planlagt gave viser **Start Date**, **Amount** (hvert fond og **Total**), **Interval** («Every 1 month», «Every 2 weeks» og så videre) og **Payment Method** (kort eller bank med de fire siste sifrene; «Payment method not found.» hvis betalingsmetoden gaven belastes, er fjernet).

Ikonene på hver rad avhenger av leverandøren din:

- **Edit** (blyant) -- vises for Stripe når giveren har minst én lagret betalingsmetode. Skjemaet **Edit Recurring Donation** lar deg endre **Method** (hvilket lagret kort eller bankkonto som belastes) og **Frequency**. Klikk **Save**, eller **Delete** for å avbryte gaven herfra. Beløpet og fondene kan ikke endres; for å endre dem avbryter du gaven og setter opp en ny med **Give**.
- **Pause** / **Resume** -- bare Stripe. Pausing stopper belastningene til du gjenopptar; en pauset gave er merket **Paused**. Begge ber om bekreftelse.
- **Cancel** (søppelbøtte) -- tilgjengelig for alle leverandører. Bekreft «Are you sure you want to cancel this recurring donation?», og planen avbrytes hos leverandøren og fjernes fra listen.

Å endre, pause eller avbryte en annens faste gave krever **Edit Donations**. Planer hos Kingdom Funding og Paystack kan avbrytes, men ikke redigeres eller settes på pause. En Stripe-plan som Stripe selv avbryter etter gjentatte mislykkede belastninger, forsvinner også fra denne listen; se [Mislykkede faste gaver](failed-gifts.md).

## Administrere en givers betalingsmetoder {#managing-a-donors-payment-methods}

Klikk på **Payment methods** for å åpne **Payment Methods**, en liste over giverens lagrede kort og bankkontoer med de fire siste sifrene («No saved payment methods.» når det ikke finnes noen). Listen vises bare når leverandøren din kan lagre betalingsmetoder (Stripe, Kingdom Funding eller Paystack); med PayPal er visningen tom.

- Klikk på **+**-knappen og velg **Add Card** eller **Add Bank Account** (bankkontoer tilbys for Stripe og Kingdom Funding). Skriv inn opplysningene i skjemaet som åpnes, og lagre.
- En bankkonto som er lagt til uten umiddelbar verifisering, viser en lenke **Verify Account** til giverens mikroinnskuddsbeløp er oppgitt.
- Klikk på **Edit** (blyant) ved en metode for å oppdatere den (Stripe) eller **Delete** den. Sletting ber om bekreftelse.

Kontrollene for å legge til og redigere vises for personer med tillatelsen **Edit Settings** (og for en person som ser sin egen post); å lagre eller slette en metode på en annens vegne krever også **Edit Donations**.

:::info
Et kort eller en bankkonto som en av giverens aktive faste gaver belastes til, kan ikke slettes. Du får melding om «This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one.» Endre først **Method** på den faste gaven, eller avbryt den. For PayPal kan ikke B1 slå dette opp, og slettingen gjennomføres.
:::

## Relaterte artikler {#related-articles}

- [Registrere gaver](recording-donations.md) -- registrer kontant-, sjekk- og naturalgaver, inkludert **Log a gift** fra personposten
- [Givingsoppgaver](giving-statements.md) -- oppgaver ved årsslutt for alle givere, og hva en oppgave inneholder
- [Mislykkede faste gaver](failed-gifts.md) -- faste belastninger som gatewayen ikke kunne innkreve
- [Oppsett av nettbasert giving](online-giving-setup.md) -- koble til en leverandør slik at medlemmene kan gi på nett
- [Givehistorikk i B1.church](../../b1-church/giving/donation-history.md) -- hva giveren ser på sin egen Giving-side
