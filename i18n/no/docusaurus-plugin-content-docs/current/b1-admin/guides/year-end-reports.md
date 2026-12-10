---
title: "Veiledning: Generere årsoppgaver for givere"
description: "Fullfør årets gaveregistreringer, kontroller skatteinnstillingene for fundene, og generer skattefradragsberettigede givoppgaver for hver giver i B1 Admin."
---

# Generere årsoppgaver for givere

<div class="article-intro">

Gå gjennom årsavslutningsprosessen: å fullføre gaveregistreringene, kontrollere fundinnstillingene, og generere skattefradragsberettigede givoppgaver for hver giver. Dette gjøres vanligvis tidlig i januar for forrige kalenderår. Hvis menighetens skatteår starter i en annen måned, angir du **Statement Year Starts In** (steg 4) og kjører denne prosessen etter at det året er avsluttet.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- B1 Admin-konto med økonomitilgang
- Gaver registrert gjennom hele året (online via Stripe og/eller manuelt registrert)
- Tilgang til din Stripe-konto hvis du tar imot nettgaver

</div>

## Steg 1: Importer siste nettransaksjoner

Sørg for at alle nettgaver fra slutten av året er i systemet ditt.

Følg veiledningen [Importer manglende gaver](../donations/stripe-import.md) for å:

1. I [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) velger du **Donations > Import Missing Gifts** (den vises bare når gaveleverandøren din er Stripe eller Kingdom Funding)
2. Sett **Start Date** og **End Date** slik at de dekker slutten av året (f.eks. 1. desember - 31. desember)
3. Klikk på **Preview** først for å gjennomgå, og deretter **Import Missing** for å fullføre

:::warning
Kjør denne importen før du genererer oppgaver. Transaksjoner du ikke har importert, vil ikke vises på givoppgavene.
:::

## Steg 2: Gjennomgå gaverapporter

Kontroller at registreringene dine er korrekte før du genererer oppgavene.

Følg veiledningen [Gaverapporter](../donations/donation-reports.md) for å:

1. I Hurtigmenyen velger du **Donations > Summary**, setter **Start Date** og **End Date** i **Filter Report** til hele året, og klikker på **Run Report**
2. Gjennomgå summene per fund og sammenlign med kontoutskriftene dine for å fange opp avvik. Klikk på **Download Options** og velg **Summary** for en CSV-fil
3. Åpne enkeltbatcher under **Donations > Batches** for å kontrollere gaver på giverniva hvis det trengs

## Steg 3: Kontroller fundets skattestatus

Sørg for at hvert fund har riktig innstilling for skattefradrag, slik at oppgavene blir riktige.

Følg veiledningen [Funds](../donations/funds.md) for å:

1. I Hurtigmenyen velger du **Donations > Funds** og kontrollerer hvert funds **Tax Status**
2. Klikk på **Edit** på et fund for å endre innstillingen **Tax Deductible**

:::info
Bare gaver til fond merket som skattefradragsberettigede vises på givoppgaver. Hvis et fund skulle vært skattefradragsberettiget, men ikke er merket slik, oppdater det før du genererer oppgavene.
:::

## Steg 4: Generer givoppgaver

Lag de offisielle givoppgavene for giverne dine.

Følg veiledningen [Givoppgaver](../donations/giving-statements.md) for å:

1. I Hurtigmenyen velger du **Donations > Giving Statements**
2. Klikk på **Statement format** og kontroller [oppgaveinnstillingene](../donations/giving-statements.md#statement-settings) før du skriver ut: **Tax ID** og **Organization Address** (skrives ut på standardoppgaven når de er fylt ut), **Tax Disclaimer** (din egen formulering i stedet for standardsetningen om «ingen varer eller tjenester»), og **Statement Year Starts In** (januar, med mindre skatteåret ditt starter i en annen måned). Menigheter i Canada, Australia eller New Zealand kan også bytte **Statement Format** til landets offisielle kvitteringsoppsett
3. Tilbake på siden Giving Statements velger du **Year** og gjennomgår oppsummeringen
4. Velg hvordan du vil laste ned:
   - **Download ZIP** -- individuelle CSV-filer, én per giver
   - **Print All** -- utskriftsvisning med hver oppgave på en ny side, med menighetens logo øverst (hvis du har lastet den opp)

:::tip
Generer oppgavene tidlig i januar mens registreringene fortsatt er friske. Da har du tid til å fange opp eventuelle problemer før de sendes ut.
:::

## Steg 5: Send til givere

Få oppgavene ut til giverne.

1. Skriv ut og send oppgavene i posten, eller send de enkelte CSV-filene på e-post til givere
2. Medlemmer kan også se sin egen gavehistorikk og skrive ut oppgaver på [B1.church eller i B1-appen](../../b1-church/giving/donation-history.md)

## Du er ferdig!

Årsoppgavene dine for givere er ferdige. Givere har sine skattefradragsberettigede oppgaver, og regnskapene dine er avsluttet for året.

## Relaterte artikler

- [Importer manglende gaver](../donations/stripe-import.md) — importer nettransaksjoner
- [Gaverapporter](../donations/donation-reports.md) — se givertrender og totaler
- [Funds](../donations/funds.md) — administrer fond og innstillinger for skattefradrag
- [Givoppgaver](../donations/giving-statements.md) — generer årsoppgaver, og se [hva som står på en oppgave](../donations/giving-statements.md#whats-on-a-statement)
- [Registrere gaver](../donations/recording-donations.md) — registrer kontant- og sjekkgaver manuelt
- [Gavehistorikk (Web)](../../b1-church/giving/donation-history.md) — selvbetjeningsvisning for medlemmer
- [Veiledning for oppsett av nettgivning](./online-giving.md) — første oppsett av Stripe og gaver
