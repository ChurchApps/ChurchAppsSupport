---
title: "Lister over bursdager og jubileer"
description: "Lag en liste over alle med bursdag eller jubileum i en gitt måned ved hjelp av søkefiltrene for personer i B1 Admin, og se eller eksporter datoene."
---

# Lister over bursdager og jubileer

<div class="article-intro">

Trenger du en liste over alle med bursdag eller jubileum i en bestemt måned, til menighetsbladet, kunngjøringer eller kort? Personsøket kan filtrere menigheten din etter **Fødselsmåned** og **Jubileumsmåned**, og vise datoene direkte i resultatene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sørg for at fødselsdatoer (og jubileer) er registrert på hver persons profil. Se [Legge til personer](../people/adding-people.md).
- Du trenger tillatelse til å se personer. Se [Roller og tillatelser](../settings/roles-permissions.md).

</div>

## Få en bursdagsliste for en måned {#getting-a-birthday-list-for-a-month}

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **Personer**, og klikk på **Personer**.
2. Klikk på **Avansert** under søkefeltet.
3. Utvid delen **Demografi**, kryss av for **Fødselsmåned**, og velg måneden.
4. Resultatene oppdateres så snart filteret er merket av — alle med bursdag den måneden vises.
5. For å se datoene setter du **Vis som** til **Tabell**, klikker på ikonet **Velg kolonner** i sidehodet og slår på kolonnen **Fødselsdato** (eller **Bursdag (uten år)** for å utelate året). Bruk **Eksporter** for å laste ned listen som regneark, hvis du heller vil sortere eller skrive den ut der.

## Få en jubileumsliste {#getting-an-anniversary-list}

Samme trinn — i delen **Demografi** krysser du av for **Jubileumsmåned** i stedet (eller i tillegg), velger måneden og slår på kolonnen **Jubileum** i resultatene.

## Praktisk bruk {#practical-uses}

- **Ukentlige menighetsblad** -- Kjør listen for inneværende måned og les navnene rett inn i bladet.
- **Kort for bursdager og jubileer** -- Eksporter månedens liste og gi den til teamet som skriver kortene.
- **Milepæler** -- Kombiner med filteret **Alder** for å finne runde bursdager.

:::tip
Begge listene henter data fra feltene for fødselsdato og jubileum på hver persons profil. Hvis noen mangler, må dato bare legges til på profilen.
:::

## Rapporten Birthdays by Month {#the-birthdays-by-month-report}

B1 har også en ferdig rapport, **Birthdays by Month**. Den finnes ikke i menyene, så gå rett til **admin.b1.church/reports/birthdays** (legg den til i bokmerkene) -- du trenger tillatelse til å se personer.

1. I panelet **Filter Report** velger du **Month**. Du kan eventuelt velge en **Group** for å bare liste medlemmene av én klasse eller gruppe, for eksempel en barneklasse.
2. Klikk på **Run Report**.
3. Resultattabellen lister **Birthday** og **Name** for hver person. Bruk skriverikonet for å skrive den ut.

Rapporten viser de samme personene som filteret **Birth Month** ovenfor, men som en enkel tabell som er klar for utskrift, uten kolonner som må settes opp. Det gjør den til det raskere valget for en liste i menighetsbladet. Personsøket er bedre hvis du i tillegg vil se alder, sende e-post til personene eller lagre søket som en [liste](../people/lists.md). Den tilsvarende rapporten **Anniversaries by Month** finnes på **/reports/anniversaries**; se [Jubileumsliste](./anniversary-report.md#the-anniversaries-by-month-report).

:::info
Tidligere versjoner av B1 Admin hadde en lenke til bursdagsrapporten i menyen. Den lenken er fjernet, så nå når du rapporten via adressen, eller via søkefiltrene for personer ovenfor, som også dekker jubileer.
:::
