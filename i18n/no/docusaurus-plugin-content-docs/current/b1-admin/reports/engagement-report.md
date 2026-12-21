---
title: "Engasjementsrapport"
description: "Bruk Engasjementsrapporten i B1 Admin til å sammenligne oppmøte med forrige periode, se førstegangsbesøkende som kom tilbake, oppdage personer som har sluttet å komme, og følge gruppe- og frivilligdeltakelse."
---

# Engasjementsrapport

<div class="article-intro">

Engasjementsrapporten sammenligner et datointervall med like mange dager rett før det. Den viser hvem som møtte opp, hvem som besøkte for første gang og kom tilbake, hvem som var til stede forrige periode men ikke denne, hvordan gruppedeltakelsen endret seg, og (for personer som kan redigere planer) hvor mange som tjente i hver tjeneste. Hver liste kan åpnes for å se personene bak tallet, og eksporteres til et regneark.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger både **Vis oppmøte** og **Vis personer** [tillatelser](../settings/roles-permissions.md). Uten en av dem vises ikke fanen **Engasjement**.
- Antallet **Frivillige** og tabellen **Frivillige i tjenestene** krever også **Rediger planer**.
- Rapporten bygges av innsjekkinger og registrert oppmøte, så sørg for at oppmøte [registreres konsekvent](../attendance/tracking-attendance.md).

</div>

## Kjøre rapporten {#running-the-report}

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) og velg **Personer > Oppmøte**.
2. Klikk **Alle år**, og velg deretter fanen **Engasjement** (etter **Gruppeoppmøte**).
3. Rapporten åpnes med de siste 28 dagene, til og med i dag. For å endre perioden, sett **Fra** og **Til** og klikk **Kjør rapport**. Perioden kan være fra 1 til 366 dager; utenfor det er **Kjør rapport** deaktivert, og rapporten viser "Velg en periode på 1 til 366 dager."

Overskriften viser perioden, etterfulgt av "Sammenlignet med de samme antall dagene som starter" og startdatoen for sammenligningsperioden. For eksempel sammenlignes en periode på 28 dager med de 28 dagene rett før. Hver person telles én gang per dato, selv om de møtte opp på flere gudstjenester samme dag.

## Sammendragskort {#summary-cards}

Øverst viser en rad med kort antallet for perioden. Klikk på et kort for å liste personene det teller.

| Kort | Hvem det teller |
|---|---|
| **Møtt opp** | Alle som møtte opp minst én gang i perioden. Kortet viser også hvor mange som møtte opp i forrige periode. |
| **Første registrerte besøk** | Personer hvis første registrerte oppmøte faller i perioden ("Ingen tidligere besøk registrert"). |
| **Kom tilbake** | Førstegangsbesøkende som møtte opp på mer enn én dato i perioden, med prosentandelen av førstegangsbesøkende som kom tilbake. |
| **Fraværende denne perioden** | Personer som møtte opp i forrige periode men ikke i denne. |
| **Frivillige** | Personer med en godkjent tjenesteoppgave på en plan datert i perioden, i en tjeneste som ikke er konfidensiell. Vises bare for personer med **Rediger planer**. |

Under kortene står en linje om husstander: hvor mange husstander som hadde et første registrerte besøk i perioden, og hvor mange av dem som møtte opp på en annen dato. Ulike medlemmer av en husstand kan ha kommet ved forskjellige besøk.

Personer som er fjernet fra katalogen din er utelatt fra alle tellinger.

## Ukentlig oppmøte {#weekly-attendance}

Diagrammet **Ukentlig oppmøte** viser antallet unike personer i hver syv-dagersperiode, telt fra datoen **Fra** (ikke fra søndag). Den siste perioden kan være kortere enn syv dager. Klikk **Eksporter uker** for å laste ned startdatoen og antallet for hver uke.

## Personliste {#people-list}

Under diagrammet viser listen for det valgte kortet hver persons navn, **Dager møtt opp** i perioden, **Tidligere dager** med oppmøte i sammenligningsperioden, og **Siste besøk i perioden eller sammenligningen**. Navnene er sortert alfabetisk og lenker til personens post.

- Skriv i **Finn en person** for å snevre inn listen etter navn.
- Listen viser 25 personer om gangen; klikk **Vis mer** for de neste 25.
- Klikk **Eksporter personer** for å laste ned listen du ser på, inkludert eventuelt navnefilter, som en CSV-fil.

## Frivillige i tjenestene {#ministry-volunteers}

Personer med **Rediger planer** ser også tabellen **Frivillige i tjenestene**. For hver tjeneste lister den **Frivillige** (personer med en godkjent oppgave i perioden), **Forrige** (det samme antallet for sammenligningsperioden), og **Endring**, med de største økningene først. Hver person telles én gang per tjeneste. Konfidensielle tjenester er utelatt. Klikk **Eksporter tjenester** for å laste ned tabellen.

## Gruppedeltakelse {#group-participation}

Tabellen **Gruppedeltakelse** lister hver gruppe som hadde oppmøtesamlinger i en av periodene:

- **Personer** -- unike personer som møtte opp på en samling i perioden.
- **Forrige** -- det samme antallet for sammenligningsperioden.
- **Endring** -- forskjellen, med de største økningene først.
- **Toppsamling** -- flest personer på én samling i perioden.
- **Kapasitet** -- gruppens kapasitet, hvis en er satt. Når toppsamlingen nådde 80 % av kapasiteten eller mer, merkes den **Nær eller over grensen**.

Gruppenavn lenker til gruppen. Konfidensielle grupper er utelatt. Klikk **Eksporter grupper** for å laste ned tabellen.

:::tip
Bruk **Fraværende denne perioden** for å lage en oppfølgingsliste over personer som har sluttet å komme, og **Kom tilbake** for å se om førstegangsgjester kommer tilbake.
:::

## Relaterte artikler {#related-articles}

- [Oppmøterapporter](./attendance-reports.md) -- Oppmøtetrend, Gruppeoppmøte og Gruppeoppmøte per dag
- [Registrere oppmøte](../attendance/tracking-attendance.md) -- hvordan oppmøtedata samles inn
- [Roller og tillatelser](../settings/roles-permissions.md) -- gi tillatelsene rapporten trenger
