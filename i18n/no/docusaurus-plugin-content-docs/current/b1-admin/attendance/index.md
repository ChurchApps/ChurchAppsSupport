---
title: "Oppmøte"
description: "Gjennomgå ukentlig oppmøte, rom og gjester i B1 Admin, og sett deretter opp menigheter, gudstjenestetidspunkter, antallsregistreringer og kioskinnsjekking fra siden Attendance."
---

# Oppmøte

<div class="article-intro">

Seksjonen Attendance i B1 Admin gir deg et fullstendig bilde av hvem som kommer til menigheten din, og hvordan gruppene dine vokser over tid. Fra oppsett av menigheter og gudstjenestetidspunkter til gjennomgang av trender og oppsett av selvinnsjekking, administreres alt du trenger for å følge og forstå oppmøte fra denne siden.

</div>

## Sideoversikt {#page-overview}

For å åpne siden åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **People** og klikker **Attendance**. Siden åpnes med et sammendrag for **denne uken** (søndag til lørdag).

I venstre kolonne vises datoene for uken og det totale antallet personer **i rommet** – ditt totale antall fra antallsregistreringer dersom det er registrert antall denne uken, ellers antall personer som har sjekket inn. Under totalen ser du hvor mange som har sjekket inn, telt og gjester, pluss en fordeling per gudstjeneste dersom du har mer enn én. Hvis ingen har sjekket inn ennå denne uken, står det det, og siste dato for registrert oppmøte vises (for eksempel «Last recorded Jan 25, 2026: 10»).

Hovedområdet på siden viser:

- **Rooms** – hver gruppe folk har sjekket inn til denne uken, med antall innsjekkede (og en kapasitetslinje for grupper med innsjekkingskapasitet). Klikk på en gruppe for å åpne den, eller klikk på **Today** ved siden av for å se hvem som er i rommet i dag.
- **Guests** – personer som har sjekket inn som gjester denne uken. Klikk på et navn for å åpne posten deres.
- **Last 13 weeks** – et lite søylediagram over ukentlige innsjekkinger, med hvor mange av ukene som hadde innsjekkinger. Lenken **All years** åpner rapportene.
- **Headcounts this week** – antall som er registrert for denne ukens gudstjenester.

### Se hvem som er i et rom i dag {#seeing-who-is-in-a-room-today}

Klikk på **Today** ved siden av et rom i listen **Rooms** for å åpne et vindu med navnet på rommet (for eksempel «Kids Room 1 today»). Det viser alle som har sjekket inn til rommets økter datert i dag, med den tidligste innsjekkingen først, og en oppsummering som «12 checked in, 3 not picked up yet» øverst.

Hver rad viser personens navn og [detaljene for innsjekking](recording-attendance.md#check-in-details): **Checked In**, og når noen har verdier for dem, **Checked In By**, **Checked Out** og **Picked Up By**. Hvis rommet har samling på mer enn ett gudstjenestetidspunkt i dag, legges det til en kolonne **Service Time**. Klikk på et navn for å åpne personens post (hvis du kan se personer). Hvis ingen har sjekket inn til rommet i dag, står det «No one has checked in to this room today» i vinduet.

:::tip
Bruk dette under en gudstjeneste for å se med ett blikk hvem som fortsatt er i barnehagen: alle uten et tidspunkt for **Checked Out** er ikke hentet ennå.
:::

## Handlinger {#actions}

I venstre kolonne finner du også sidens handlinger. Hver enkelt åpnes i hovedområdet; klikk på tilbakelenken **Attendance** for å gå tilbake til ukesammendraget.

### Live Check-in {#live-check-in}

Klikk på **Live Check-in** for å føre tilsyn med innsjekking under en gudstjeneste som pågår: antall i rommene, kapasitet og bemanning av frivillige oppdateres hvert 15. sekund, tilkalling av foreldre, flytting av et barn til et annet rom, dagens hentinger, en evakueringsliste du kan fryse og skrive ut, og nødvarslingen. Personer med **Edit Church Settings** får også fanen **Stations** for å administrere registrerte innsjekkingsnettbrett. Se [Live Check-in](live-check-in.md).

### Setup {#setup}

Klikk **Setup** for å konfigurere byggeklossene i oppmøtesporingen (den vises bare for personer med tillatelsen **Edit Services** for oppmøte). Her definerer du menighetene dine, legger til gudstjenester og gudstjenestetidspunkter på hver menighet (inkludert en valgfri innsjekkingstidsplan for hvert gudstjenestetidspunkt), og ser hvilke [grupper](../groups/creating-groups.md) som er tilordnet disse gudstjenestetidspunktene. Antall menigheter, gudstjenestetidspunkter, grupper med og uten tidsplan, og totalt antall grupper vises øverst. Dette trenger du bare å gjøre én gang, men du kan oppdatere det når planen endrer seg. Se [oppmøteoppsett](setup.md) for en fullstendig gjennomgang.

### All years (rapporter) {#all-years-reports}

Klikk **All years** for å åpne oppmøterapportene. Fanene øverst bytter mellom **Attendance Trend** (trender for hele menigheten over tid), **Headcount Trend** (antallstotaler per uke) og **Group Attendance** (oppmøte fordelt på hver enkelt gruppe). Bruk filtrene for å snevre inn resultatene etter datoperiode, menighet eller gudstjenestetidspunkt. Se [Følge oppmøte](tracking-attendance.md) for detaljer om bruk av rapporter og filtre.

### Enter headcount {#enter-headcount}

Klikk **Enter headcount** for å registrere et enkelt samlet antall for en gudstjeneste, et gudstjenestetidspunkt eller en gruppe i stedet for en navngitt deltakerliste. Se [Registrering av antall og trend](headcount-entry.md) for detaljer.

### Kiosk {#kiosk}

Klikk **Kiosk** for å åpne innstillingene for **Kiosk Theme**, der du angir bakgrunnsbildet og hvilemodusen for innsjekkingskiosken. En lenke **Check-in kiosk, QR, and labels** tar deg til de fullstendige [innstillingene for B1 CheckIn](check-in.md), som også dekker QR-registrering av gjester og [etikettdesigneren](labels.md). Fargene på kiosken hentes fra **Mobile > App Theme**.

## Hvem som ser hva {#who-sees-what}

Siden Attendance viser hver del bare til personer hvis rolle tillater det:

| Del av siden | Nødvendig tillatelse |
|------------------|-------------------|
| Ukens totale antall, **Rooms**, **Guests**, **Headcounts this week** og romlistene for **Today** | **View Attendance** |
| Diagrammet **Last 13 weeks** og rapportene under **All years** | **View Attendance Summary** for diagrammet; **View Attendance** for **All years** |
| **Live Check-in** | **View People** pluss **View Attendance** eller **Edit Attendance**. Tilkalling, flytting mellom rom, retting av typer og nødvarslingen krever **Edit Attendance**; fanen **Stations** krever **Edit Church Settings** |
| **Enter headcount** | **Edit Attendance** |
| **Setup** | **Edit Services** |
| **Kiosk** | **Edit Attendance** eller **Edit Church Settings** |

Uten **View Attendance** viser siden bare tittelen og handlingene du har lov til å bruke. Registrering av hvem som har deltatt skjer på hver gruppes side og krever **Edit Attendance** – se [Registrering av oppmøte](recording-attendance.md). Tillatelsesnavnene er slik de står i panelet **Edit Permissions**; se [Konfigurering av tillatelser](../settings/roles-permissions.md#configuring-permissions).

## Neste steg {#next-steps}

- [Oppmøteoppsett](setup.md) – konfigurer menigheter, gudstjenestetidspunkter og grupper
- [Registrering av oppmøte](recording-attendance.md) – før inn oppmøte manuelt for en gruppesamling og skriv ut klasselister
- [Følge oppmøte](tracking-attendance.md) – se trender og filtrer rapporter
- [Registrering av antall og trend](headcount-entry.md) – registrer og lag diagram over samlede antall uten navngitt deltakerliste
- [Innsjekking](check-in.md) – sett opp selvinnsjekking til gudstjenester
- [Live Check-in](live-check-in.md) -- tilsyn med rom, hentinger og stasjoner under en gudstjeneste
- [Sikkerhet ved innsjekking](checkin-safety.md) – romkapasiteter, bemanningsforhold, hentepersoner og opprop
- [Etikettdesigner for innsjekking](labels.md) – design navnelapper og hentelapper som skrives ut ved innsjekking

:::tip
Hvis du setter opp oppmøte for første gang, start med veiledningen [Oppmøteoppsett](setup.md) for å definere menighetene og gudstjenestetidspunktene dine. Når det er på plass, kan du begynne å [registrere oppmøte](recording-attendance.md) manuelt eller sette opp [selvinnsjekking](check-in.md).
:::
