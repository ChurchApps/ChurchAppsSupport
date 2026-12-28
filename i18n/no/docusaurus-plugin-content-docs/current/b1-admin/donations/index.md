---
title: "Gaver"
description: "Registrer, organiser og rapporter menighetens givertjeneste i B1 Admin, fra batcher, fond og kampanjer til årsoppgaver og nettgaver."
---

# Gaver

<div class="article-intro">

Donations-delen i B1 Admin gir deg alt du trenger for å administrere menighetens givertjeneste. Fra registrering av ukentlige offergaver til generering av årlige skattegrunnlag er alle verktøyene for gaver samlet på ett sted, slik at du har oversikt over menighetens økonomi.

</div>

## Undersider

Du finner følgende sider i Donations-delen:

### Summary

Siden **Summary** gir deg en visuell oversikt over all givingsaktivitet. Den viser diagrammer og filtrerte rapporter, slik at du raskt kan se trender for gaver i menigheten din. Se [Donation Reports](donation-reports.md) for mer om hvordan du bruker oversikten og rapportverktøyene.

### Batches

**[Batches](batches.md)** lar deg samle gaver sammen -- for eksempel alle sjekkene og kontantene som ble samlet inn under en søndagsoffer. Hver batch følger antall gaver og totalbeløp, slik at den er enkel å avstemme. Når en batch er talt opp, kan noen med **Edit Donations** lukke den, slik at telleteamet ikke lenger kan endre den. Frivillige med bare tillatelsen **Enter Donations** ser de åpne batchene, åpner dem og registrerer gaver i dem, uten å se lukkede batcher eller resten av Donations-delen.

### Funds

**[Funds](funds.md)** kategoriserer gavene dine etter formål. Vanlige eksempler er General Fund, Building Fund og Missions. Du kan merke hvert fond som fradragsberettiget eller ikke.

### Campaigns

**[Campaigns](campaigns.md)** følger en innsamlingskampanje mot et mål, med medlemmers løfter ved siden av de faktiske gavene til kampanjens fond.

### Giving Statements

Siden **[Giving Statements](giving-statements.md)** lager årsoppgaver over gaver for giverne dine. Du kan laste ned enkeltvise CSV-filer, eller skrive ut alle oppgavene samtidig.

### Failed Gifts

**[Failed Gifts](failed-gifts.md)** lister opp gjentakende nettgaver som betalingsleverandøren ikke kunne trekke, med giveren, beløpet, datoen og leverandørens melding, og en knapp **Retry**. B1 minner giveren på e-post så lenge gaven er ubetalt.

### Import Missing Gifts

Hvis du tar imot nettgaver via Stripe eller Kingdom Funding, lar verktøyet **[Import Missing Gifts](stripe-import.md)** deg hente inn gaver som leverandøren har mottatt, men som B1 Admin aldri registrerte, slik at alt ligger i ett system.

## Giving på en persons post

Utenfor Donations-delen har hver personpost i **People** et kort **Donations** med årets gaver og en fullstendig givingsoversikt bak: alle registrerte gaver, en utskrivbar **Statement** for et hvilket som helst år, en **CSV**-eksport, og verktøy for å gi på giverens vegne og administrere deres gjentakende gaver og lagrede betalingsmetoder. Se [Giving on a Person's Record](person-giving.md).

## Nettbasert giving

B1 Admin integreres med **Stripe**, **Kingdom Funding**, **Paystack** og **PawaPay** (mobilpenger) for å ta imot nettgaver. Når det er konfigurert, kan medlemmer gi via B1.church-nettstedet ditt, og disse gavene vises automatisk i registrene dine. Se [Online Giving Setup](online-giving-setup.md) for å komme i gang, og [Giving Settings Reference](giving-settings.md) for hva hvert felt under **Settings > Giving** gjør.

## Hvem kan se hva {#who-can-see-what}

Tilgangen til Donations-delen styres av tillatelsene **Donations** i [Roller og tillatelser](../settings/roles-permissions.md):

| Side eller handling | Tillatelse som trengs |
|----------------|-------------------|
| **Summary**-oversikten, listen over **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Visningen **Lapsed Givers**, gavene på siden Giving Statements | **View Donations** |
| Listen over **Batches** | **View Donation Summaries**; **Enter Donations** alene viser bare åpne batcher, uten **Print** eller **Export** |
| Åpne en batch og se gavene i den | **View Donations**, eller **Enter Donations** mens batchen er åpen |
| Et fonds detaljside, et fonds **Giving Link**, skrive ut en kvittering, **Print** alle batcher | **View Donations** |
| Legge til batcher og registrere gaver i åpne batcher | **Enter Donations** (eller **Edit Donations**) |
| Lukke eller gjenåpne en batch, slette en batch, redigere fond og kampanjer, legge til løfter, refundere, **Log a gift**, gi på en givers vegne | **Edit Donations** |
| Siden **Failed Gifts** | **View Donations**; **Retry** krever **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, og menighetens leverandør må være Stripe eller Kingdom Funding |
| Giving på en personpost | **View Donations**; **Log a gift** krever **Edit Donations** |
| **Settings > Giving** og **Giving privacy** | **Edit Settings** |

Noen med **Enter Donations**, men uten **View Donation Summaries**, ser bare **Batches** under **Donations** i menyen, og bare batchene som fortsatt er åpne.

:::tip
Hvis du er ny med gaver i B1 Admin, start med å [sette opp fondene dine](funds.md), deretter [lag din første batch](batches.md) og [registrer gaver](recording-donations.md) i den.
:::

## Neste steg

- [Recording Donations](recording-donations.md) -- registrer gaver i en batch
- [Giving on a Person's Record](person-giving.md) -- én givers historikk, oppgave, gjentakende gaver og betalingsmetoder
- [Donation Batches](batches.md) -- organiser gaver i grupper
- [Managing Funds](funds.md) -- sett opp og administrer givingskategorier
- [Campaigns & Pledges](campaigns.md) -- følg et innsamlingsmål og medlemmers løfter
- [Giving Statements](giving-statements.md) -- generer skattegrunnlag for givere
- [Online Giving Setup](online-giving-setup.md) -- koble til Stripe, Kingdom Funding, Paystack eller PawaPay
- [Giving Settings Reference](giving-settings.md) -- alle feltene under Settings > Giving
- [Mislykkede gaver](failed-gifts.md) -- prøv avviste gjentakende belastninger på nytt og følg opp givere
- [Multi-Currency Support](multi-currency.md) -- gaver og totaler i mer enn én valuta
- [Import Missing Gifts](stripe-import.md) -- importer nettransaksjoner
- [Donation Reports](donation-reports.md) -- vis og filtrer gaveoversikter
