---
title: "Gavebatcher"
description: "Samle offergavene i gavebatcher i B1 Admin, og lukk, skriv ut eller eksporter hver enkelt, slik at summene stemmer med banktilgodeføringene dine."
---

# Gavebatcher

<div class="article-intro">

Batcher samler gavene dine for enklere oppfølging og avstemming. En typisk batch representerer én innsamling, for eksempel en søndagsoffer eller en spesiell anledning. Batcher hjelper deg å holde orden og gjør det enkelt å kontrollere at registrene dine stemmer med de faktiske innskuddene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sørg for at du har [satt opp fundene dine](funds.md), slik at de er tilgjengelige når du registrerer gaver
- Du trenger tillatelsen **View Donation Summaries**, **Edit Donations** eller **Enter Donations** for å se siden Batches (se [Hvem kan endre en batch](#who-can-change-a-batch))

</div>

## Siden Batches

Når du går til **Donations > Batches**, ser du en liste over batchene dine. Hver rad viser:

- **Name** -- navnet du ga batchen
- **Date** -- datoen for innsamlingen
- **Donations** -- antall enkeltgaver i batchen
- **Total** -- det samlede beløpet i kroner/dollar
- **Status** -- **Open** eller **Closed** (se [Lukke og gjenåpne en batch](#closing-and-reopening-a-batch))

Over listen lar årsknappene deg vise bare batcher fra ett år, eller **All** batcher. Ved siden av dem filtrerer knappene **All**, **Open** og **Closed** listen etter status. Siden åpnes på **Open**, slik at du ser batcher som fortsatt arbeides med, og ferdige batcher er ett klikk unna under **Closed** eller **All**. Hvis alle batcher er lukket, sier listen det og viser deg til **All**. En oppsummering på én linje viser antall batcher, antall gaver og totalbeløpet for batchene som vises.

På telefon vises hver batch som et stablet kort med feltene merket (for eksempel **Donations** og **Total**), og sorteringskontrollene for listen står over kortene.

## Opprette en ny batch

1. Klikk på **Add Batch** øverst på siden.
2. Skriv inn et beskrivende navn (f.eks. «Søndagsoffer - 9. feb»). Navnet er valgfritt, men et tydelig navn gjør batchen lettere å finne senere.
3. Velg datoen for innsamlingen. Den starter på dagens dato.
4. Klikk på **Save**.

Den nye batchen vises i listen, klar for at du kan legge til gaver.

For å sette opp flere ukentlige batcher etter hverandre, klikk på **Save and add another** i stedet for **Save**. B1 lagrer batchen og holder skjemaet åpent med neste batch fylt ut:

- Datoen flyttes en uke frem.
- Et navn som slutter på et tall, telles opp, slik at *Week 1* blir *Week 2*.
- Et navn som slutter på batchens egen dato, flyttes med den, slik at *Sunday Offering - Jan 3* blir *Sunday Offering - Jan 10*. Andre navn beholdes slik du skrev dem.

Endre en av boksene hvis du trenger det, og lagre på nytt. Når du er ferdig, klikk **Save** for den siste batchen, eller **Cancel** hvis du ikke vil ha den som er fylt ut.

## Arbeide med batcher

- **Vis gaver** -- klikk på navnet på en batch for å åpne den og se alle enkeltgavene den inneholder. Derfra kan du legge til, redigere eller fjerne gaver, eller klikke på **Import CSV** for å legge til mange gaver samtidig fra et regneark (se [Importere gaver fra en CSV-fil](recording-donations.md#importing-donations-from-a-csv-file)).
- **Rediger batchdetaljer** -- klikk på knappen **Edit** på en batchrad (eller **Edit Batch** øverst på en åpen batch) for å endre navn eller dato. Bare personer med **Edit Donations** ser **Delete** der; sletting av en batch fjerner gavene i den, og hvis du sletter den fra batchens egen side, kommer du tilbake til listen over batcher.
- **Sorter** -- bruk kolonneoverskriftene for å sortere batchene etter navn eller dato.
- **Eksporter** -- klikk på **Export** øverst på siden for å laste ned batchene som vises, som et regneark (CSV).
- **Failed events** -- hvis betalingsgatewayen din har meldt om problemer, vises en knapp **Failed events** (med antall uløste hendelser) øverst på siden. Klikk på den for å vise eller skjule listen over hendelser under batchene, der du kan merke hver enkelt som løst. Se [Mislykkede gatewayhendelser på siden Batches](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Importer manglende gaver** -- klikk på **Import missing gifts** øverst på siden for å åpne verktøyet [Importer manglende gaver](stripe-import.md). Lenken vises bare når menighetens gatewayleverandør for gaver er Stripe eller Kingdom Funding.

## Hvem som registrerte hver gave

Hver gave som skrives inn i en batch, viser **Entered by** og navnet på personen under givernavnet, slik at du kan se hvem som registrerte den, uten et signaturark. B1 registrerer dette automatisk ut fra hvem som er logget inn, og redigering av gaven senere endrer det ikke. Gaver som er importert med **Import CSV**, viser personen som kjørte importen.

Nettgaver, gaver lagt til av verktøyet [Importer manglende gaver](stripe-import.md), og gaver som ble registrert før dette ble lagt til i november 2026, viser ikke et navn.

Under datoen for hver gave viser **Entered** dato og klokkeslett da gaven ble lagret i B1, for eksempel når en gave datert søndag ble skrevet inn mandag morgen. Den utskrevne batchen viser den samme linjen.

## Lukke og gjenåpne en batch {#closing-and-reopening-a-batch}

Når en batch er talt og satt inn på bankkontoen, lukk den slik at gavene forblir akkurat som de var da du lukket den.

1. Åpne batchen.
2. Klikk på **Close Batch** øverst på siden.

Statusmerket ved siden av batchnavnet endres fra **Open** til **Closed**, batchen viser **Closed** i kolonnen **Status** på siden Batches, og en melding øverst på batchen forklarer at den er lukket. Mens en batch er lukket, ser ikke personer som kun har **Enter Donations** den lenger: den forsvinner fra siden Batches deres, og de kan ikke åpne den, legge til, redigere eller slette gavene i den, eller endre batchens navn eller dato. Å lukke hver telt batch er slik du holder et tellelag til offeret som står foran dem.

For å gjøre endringer igjen, åpner du batchen og klikker på **Reopen Batch**. Nye batcher starter alltid åpne.

:::info
Bare personer med **Edit Donations** ser knappene **Close Batch** og **Reopen Batch**. De kan også fortsatt endre gaver i en lukket batch dersom det trengs en korreksjon, uten å gjenåpne den.
:::

## Hvem som kan endre en batch {#who-can-change-a-batch}

To [rolletillatelser](../settings/roles-permissions.md) lar noen arbeide med batcher:

- **Edit Donations** -- full tilgang: legge til og slette batcher, lukke og gjenåpne dem, og legge til, redigere eller slette enhver gave, enten batchen er åpen eller lukket.
- **Enter Donations** -- for tellelag og frivillige som registrerer offergaver. De kan legge til batcher og legge til, redigere eller slette gaver, men bare mens batchen er åpen. De kan ikke slette batcher, lukke eller gjenåpne dem, eller endre gaver som kom inn via nettgivning.

**Enter Donations** fungerer alene. Noen med bare denne tillatelsen ser **Donations** i B1 Admin-menyen, som går rett til siden Batches. Der ser de bare åpne batcher -- ingen knapper for statusene **Open** / **Closed**, ingen **Print** eller **Export** -- og kan klikke på et batchnavn for å åpne det, se gavene i det, og legge til, redigere eller slette dem. Lukkede batcher, **Summary**, **Funds**, **Campaigns**, **Giving Statements**, utskrift av alle batcher og hver givers gavehistorikk er skjult for dem. Legg til **View Donations** kun for ansatte som trenger den historikken, lukkede batcher og knappene **Print** og **Export** på siden Batches.

:::tip
Et vanlig oppsett er en rolle «Counting Team» med kun **Enter Donations**, og en kasserer med **Edit Donations** som lukker hver batch når innskuddet er avstemt. Når batchen er lukket, ser ikke tellelaget den lenger.
:::

## Skrive ut en batch

Åpne en batch og klikk på **Print** over gavelisten for å skrive ut en papirkopi til tellelaget ditt eller til innskuddsarkivet. Utskriften inneholder:

- Menighetens brevhode -- logoen din (**Light Background Logo** fra [Website > Appearance](../website/appearance.md), hvis du har lastet opp en), med menighetens navn under -- og deretter batchens navn og batchdato
- Hver gave i batchen, med givernavnet, hvem som registrerte den, metode, notater, dato (med når den ble registrert) og beløp (refunderte gaver er streket over og merket som refundert, og utelates fra delsummene)
- **Fund Subtotals** -- totalen som er gitt til hvert fund i batchen
- **Batch Total** -- det samlede beløpet for hele batchen

Knappen **Print** vises først når batchen har minst én gave.

### Skrive ut flere batcher samtidig

For å skrive ut alle batcher fra en periode på én gang -- for eksempel alle innskuddene fra forrige måned -- klikker du på **Print** øverst på siden **Batches**, ved siden av **Export**. Siden **Print Batches** åpnes med en **Start Date** og **End Date** som samsvarer med batchene på skjermen: 1. januar til 31. desember i året du valgte, eller fra tidligste til seneste batchdato når **All** er valgt. Endre en av datoene for å velge et annet område.

Hver batch datert innenfor perioden (inkludert start- og sluttdato) skrives ut i datorekkefølge, én batch per side, med samme oppsett som en enkeltbatch-utskrift. Batcher uten gaver utelates, og hvis ingen av batchene i perioden har gaver, ser du «No batches with donations in this date range.» Klikk på **Print** for å åpne nettleserens utskriftsdialog, eller **Close** for å gå tilbake til batchlisten.

## Eksportere en batch til QuickBooks Online

Åpne en batch og klikk på **Export for QuickBooks** for å laste ned batchen som en journalpost som QuickBooks Online kan importere (**Settings > Import Data > Journal Entries**). Filen inneholder ett debet til **Undeposited Funds** for batchsummen og én kredit per fund, med fundets navn som kontonavn. QuickBooks ber deg matche disse navnene mot kontoplanen din under importen, så gi fundene dine navn slik regnskapsføreren din kaller inntektskontoene, eller kartlegg dem én gang ved import.

:::tip
Gi batchene dine konsekvente navn, slik at de er lette å finne senere. Å ta med dato og type innsamling (f.eks. «Sunday AM - 2025-02-09») holder listen organisert etter hvert som den vokser.
:::

## Neste steg

Når du har en batch, se [Registrere gaver](recording-donations.md) for å lære hvordan du legger til enkeltgaver i den. Du kan også [importere manglende gaver](stripe-import.md) fra Stripe eller Kingdom Funding.

Leter du etter siden **Batches** under **Settings**? Den sporer masseendringer og import av personer og grupper, slik at de kan angres; se [Batcher (Settings)](../settings/batches.md).
