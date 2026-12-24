---
title: "Rapporter"
description: "Finn og kjør de innebygde rapportene i B1 Admin for bursdager, oppmøtetrender, gavesummer og revisjonsloggen, avhengig av hvilken del av appen du er i."
---

# Rapporter

<div class="article-intro">

B1 Admin gir deg flere måter å hente data om menigheten, oppmøte og giving. Rapportering er bygget inn i de relevante delene av appen i stedet for å være én samlet rapportside.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="WGhXBPTf_Ac" title="Kjøre rapporter i B1" next="Koble til integrasjoner i B1" nextUrl="/docs/b1-admin/integrations" />

## Hvor du finner rapporter {#where-to-find-reports}

### Personer {#people}
- **[Lister over bursdager og jubileer](./birthday-report.md)** -- Filtrer etter Fødselsmåned eller Jubileumsmåned under **Personer → Avansert søk** for å få en liste over kommende bursdager eller jubileer, eller kjør rapportene **Birthdays by Month** og **Anniversaries by Month** etter adresse (se nedenfor).

### Oppmøte {#attendance}
- **[Oppmøterapporter](./attendance-reports.md)** -- Oppmøtetrender og oppmøtedata for grupper finner du i delen **Oppmøte**.
- **[Engagement-rapporten](./engagement-report.md)** -- Sammenlign en periode med den foregående: førstegangsbesøkende som kom tilbake, personer som sluttet å komme, og deltakelse i grupper og blant frivillige. Finnes på fanen **Engagement** under **Attendance > All years**.

### Gaver {#donations}
- **[Gavesammendrag](./donation-summary.md)** -- Gavesummer og fordeling per fond finner du i delen **Gaver**.

### Innstillinger {#settings}
- **[Revisjonslogg](./audit-log.md)** -- Følg med på alle endringer og handlinger i kirkeadministrasjonssystemet ditt (finnes under **Innstillinger → Revisjonslogg**).

## Kjøre en rapport etter adresse {#running-a-report-by-address}

Den innebygde rapportene i B1 åpnes på **admin.b1.church/reports/`<name>`**. De har ingen oppføring i menyene, så legg de du bruker til som bokmerke. Hver rapportside viser rapportens tittel og beskrivelse, et panel **Filter Report** til høyre med rapportens nedtrekkslister og datoer, og en knapp **Run Report**. Resultatene vises til venstre som tabell eller diagram, med utskrift og **Download Options** der rapporten tilbyr det. En rapport lastes bare for personer med tillatelsen den trenger.

| Adresse | Rapport | Filtre | Krever |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month** -- alle med bursdag i valgt måned | **Month**, **Group** | View People |
| `/reports/anniversaries` | **Anniversaries by Month** -- alle med jubileum i valgt måned | **Month**, **Group** | View People |
| `/reports/attendanceTrend` | [Attendance Trend](./attendance-reports.md#attendance-trend) -- besøk per uke | Campus, Service, Service Time, Group, datoer | View Attendance |
| `/reports/headcountTrend` | **Headcount Trend** -- de manuelt førte [antallstellingene](../attendance/headcount-entry.md) per uke, som linjediagram og tabell | Campus, Service, Service Time, Group | View Attendance |
| `/reports/groupAttendance` | [Group Attendance](./attendance-reports.md#group-attendance) -- hvem som deltok på hver gruppeøkt | Campus, Service, datoer | View Attendance |
| `/reports/dailyGroupAttendance` | [Group attendance by day](./attendance-reports.md#daily-group-attendance) -- én gruppes antall per dag | Campus, Service, Service Time, Group | View Attendance |
| `/reports/donationSummary` | [Donation Summary](./donation-summary.md) -- givertotaler per fond | Fund, datoer | View Donation Summaries |
| `/reports/lapsedGivers` | [Lapsed Givers](../donations/donation-reports.md#lapsed-givers) -- personer som ga i én periode, men ikke siden | Datoer for periode | View Donations |

[Engagement-rapporten](./engagement-report.md) har ingen egen adresse; åpne den fra **Attendance > All years > Engagement**. Oppmøte- og giverapportene er også tilgjengelige fra sine egne seksjoner (**Attendance > All years** og **Donations > Summary**), og det er vanligvis den måten du kjører dem på.

:::info
Rapportdata avhenger av konsekvent registrering. Sørg for at teamet ditt [registrerer oppmøte](../attendance/tracking-attendance.md), [registrerer gaver](../donations/recording-donations.md) og holder [personregistreringene](../people/adding-people.md) oppdatert for de mest nøyaktige resultatene.
:::
