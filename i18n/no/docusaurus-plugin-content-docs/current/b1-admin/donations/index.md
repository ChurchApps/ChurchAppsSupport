---
title: "Gaver"
description: "Registrer, organiser og rapporter menighetens gaver i B1 Admin, fra batcher, fond og kampanjer til årsoversikter og nettgaver."
---

# Gaver

<div class="article-intro">

Gaver-seksjonen i B1 Admin gir deg alt du trenger for å administrere menighetens giving. Fra registrering av ukentlige offergaver til å lage årsoversikter for skatt – alle verktøyene for gaver er samlet på ett sted, slik at du kan holde oversikt over menighetens økonomi.

</div>

## Undersider {#sub-sections}

Du finner følgende sider i Gaver-seksjonen:

### Summary {#summary}

Siden **Summary** gir deg et visuelt sammendrag av all giving-aktivitet. Den viser diagrammer og filtrerte rapporter, slik at du raskt ser gavetrender i hele menigheten. Se [Gaverapporter](donation-reports.md) for mer om sammendraget og rapportverktøyene.

### Batcher {#batches}

**[Batcher](batches.md)** lar deg gruppere gaver sammen – for eksempel alle sjekker og kontanter som samles inn under en søndagsoffer. Hver batch registrerer antall gaver og totalbeløp for enkel avstemming. Når en batch er talt opp, kan noen med tillatelsen **Edit Donations** lukke den, slik at tellefrivillige ikke lenger kan endre den. Frivillige med bare tillatelsen **Enter Donations** ser de åpne batchene, åpner dem og registrerer gaver i dem, uten å se lukkede batcher eller resten av Gaver-seksjonen.

### Fond {#funds}

**[Fond](funds.md)** kategoriserer gavene dine etter formål. Vanlige eksempler er Generelt fond, Byggefond og Misjon. Du kan merke hvert fond som skattefradragsberettiget eller ikke.

### Kampanjer {#campaigns}

**[Kampanjer](campaigns.md)** følger en innsamling mot et mål, med løfter fra medlemmer sammen med de faktiske gavene til kampanjens fond.

### Gaveoversikter {#giving-statements}

Siden **[Giving Statements](giving-statements.md)** lager årlige gaveoversikter til givere. Du kan laste ned enkeltvise CSV-filer eller skrive ut alle oversiktene samtidig.

### Mislykkede gaver {#failed-gifts}

**[Failed Gifts](failed-gifts.md)** lister gjentakende nettgaver som betalingsløsningen ikke kunne trekke, med giver, beløp, dato og meldingen fra løsningen, og en knapp **Retry**. B1 minner giveren på e-post så lenge gaven er ubetalt.

### Stripe-import {#stripe-import}

Hvis du tar imot nettgaver via Stripe, lar verktøyet **[Stripe-import](stripe-import.md)** deg hente disse transaksjonene inn i B1 Admin, slik at alt ligger i ett system.

## Giving på en persons post

Utenfor Gaver-seksjonen har hver personpost under **People** et kort **Donations** med årets giving og en fullstendig gaveoversikt bak det: alle registrerte gaver, en utskrivbar **Statement** for ethvert år, en **CSV**-eksport, og verktøy for å gi på givers vegne og administrere gjentakende gaver og lagrede betalingsmetoder. Se [Giving på en persons post](person-giving.md).

## Nettbasert giving {#online-giving}

B1 Admin samarbeider med **Stripe**, **Kingdom Funding** og **Paystack** for å ta imot gaver på nett. Når dette er satt opp, kan medlemmer gi via B1.church-nettstedet ditt, og gavene dukker automatisk opp i registreringene dine. Se [Oppsett av nettbasert giving](online-giving-setup.md) for å komme i gang, og [Referanse for givingsinnstillinger](giving-settings.md) for hva hvert felt under **Settings > Giving** gjør.

## Hvem som kan se hva {#who-can-see-what}

Tilgang til Gaver-seksjonen styres av tillatelsene for **Donations** i [Roller og tillatelser](../settings/roles-permissions.md):

| Side eller handling | Nødvendig tillatelse |
|----------------|-------------------|
| Oversiktspanelet **Summary**, listen **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Visningen **Lapsed Givers**, gavene på siden Giving Statements | **View Donations** |
| Listen **Batches** | **View Donation Summaries**; **Enter Donations** alene ser bare åpne batcher, uten **Print** eller **Export** |
| Åpne en batch og se gavene i den | **View Donations**, eller **Enter Donations** mens batchen er åpen |
| Detaljsiden til et fond, et fonds **Giving Link**, skrive ut en kvittering, **Print** for alle batcher | **View Donations** |
| Legge til batcher og registrere gaver i åpne batcher | **Enter Donations** (eller **Edit Donations**) |
| Lukke eller gjenåpne en batch, slette en batch, redigere fond og kampanjer, legge til løfter, refundere, **Log a gift**, gi på en givers vegne | **Edit Donations** |
| Siden **Failed Gifts** | **View Donations**; **Retry** krever **Edit Donations** |
| **Stripe Import** | **Edit Donations**, og menighetens leverandør må være Stripe |
| Giving på en personpost | **View Donations**; **Log a gift** krever **Edit Donations** |
| **Settings > Giving** og **Giving privacy** | **Edit Settings** |

Den som har **Enter Donations**, men ikke **View Donation Summaries**, ser bare **Batches** under **Donations** i menyen, og bare batchene som fortsatt er åpne.

:::tip
Hvis du er ny med gaver i B1 Admin, start med å [sette opp fondene dine](funds.md), deretter [opprette din første batch](batches.md) og [registrere gaver](recording-donations.md) i den.
:::

## Neste steg {#next-steps}

- [Registrere gaver](recording-donations.md) – før inn gaver i en batch
- [Giving på en persons post](person-giving.md) – én givers historikk, oversikt, gjentakende gaver og betalingsmetoder
- [Gavebatcher](batches.md) – organiser gaver i grupper
- [Administrere fond](funds.md) – sett opp og administrer giving-kategorier
- [Kampanjer og løfter](campaigns.md) – følg et innsamlingsmål og medlemmers løfter
- [Gaveoversikter](giving-statements.md) – lag skatteoversikter for givere
- [Oppsett av nettbasert giving](online-giving-setup.md) – koble til Stripe, Kingdom Funding eller Paystack
- [Referanse for givingsinnstillinger](giving-settings.md) – hvert felt under Settings > Giving
- [Mislykkede gjentakende gaver](failed-gifts.md) – prøv på nytt med avviste gjentakende trekk og følg opp givere
- [Støtte for flere valutaer](multi-currency.md) – gaver og summer i mer enn én valuta
- [Stripe-import](stripe-import.md) – importer nettransaksjoner
- [Gaverapporter](donation-reports.md) – se og filtrer gavesammendrag
