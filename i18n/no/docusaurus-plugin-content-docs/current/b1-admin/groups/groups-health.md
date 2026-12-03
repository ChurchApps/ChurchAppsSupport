---
title: "Gruppenes helse"
description: "Sjekk gruppenes helse i B1 Admin med en 90-dagers tabell over medlemmer, nye medlemmer, avganger, frafall og gjennomsnittlig oppmøte, for å finne grupper som trenger oppfølging."
---

# Gruppenes helse

<div class="article-intro">

Oversikten Groups Health gir deg et helhetsbilde av hvordan alle gruppene dine har det – medlemstrender, gjennomsnittlig oppmøte, og vekst eller frafall de siste 90 dagene – alt i én tabell du kan sortere.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger minst noen få grupper med medlemmer for å se meningsfulle data. Se [Opprette grupper](./creating-groups.md).
- Du trenger **View Group Members** for å åpne Group Health. Kolonnen **Avg Attendance** og diagrammet **Attendance Trend** for en gruppe krever også **View Attendance Summary**; uten den vises en strek. Se [Roller og tillatelser](../people/roles-permissions.md).
- Oppmøtedata hentes fra registrerte samlinger. Se seksjonen [Oppmøte](../attendance/index.md).

</div>

## Åpne Groups Health {#opening-groups-health}

I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **People**, klikker **Groups** og klikker deretter knappen **Group Health** i sidetoppen. Oversikten laster en tabell med én rad per gruppe.

## Kolonner {#columns}

| Kolonne | Hva den viser |
|--------|--------------|
| **Name** | Gruppens navn, lenket til gruppens detaljside |
| **Category** | Gruppens kategori |
| **Members** | Nåværende antall aktive medlemmer |
| **Joined (90d)** | Medlemmer som ble med de siste 90 dagene |
| **Left (90d)** | Medlemmer som forlot gruppen de siste 90 dagene |
| **Churn (90d)** | Medlemmene som forlot gruppen de siste 90 dagene, som prosent av gruppens størrelse for 90 dager siden (dagens medlemmer, minus de som ble med, pluss de som forlot), med én desimal. En gruppe på 20 som mistet 2 viser 10 %. |
| **Avg Attendance** | Gjennomsnittlig antall personer registrert til stede per samling de siste 13 ukene, med én desimal, eller «-» hvis gruppen ikke hadde samlinger i den perioden (eller du mangler **View Attendance Summary**) |
| **Avg Age** | Gjennomsnittlig alder for medlemmer med fødselsdato registrert, avrundet til et helt år, eller «-» hvis ingen har en |
| **Female** / **Male** | Hvor mange medlemmer som er kvinner og menn |

Bare vanlige grupper vises; tjenesteteam og ministerier utelates. Tabellen er som standard sortert etter navn. Klikk på en kolonneoverskrift for å sortere tabellen etter den kolonnen. Klikk igjen for å snu sorteringsretningen. Klikk **Groups** øverst på siden for å gå tilbake til listen over grupper.

## Helsen til én gruppe {#one-groups-health}

Hver gruppes egen side har en seksjon **Health** med et sammendrag på én linje (medlemmer, nye og avgåtte de siste 90 dagene). Klikk **See health** for å åpne gruppens helsevisning: tallene for **Members**, **Joined (90d)**, **Left (90d)** og **Churn (90d)**, et søylediagram for **Membership Changes (12 months)** med personer som er **Joined** og **Left** hver måned, et linjediagram for **Attendance Trend** med ukentlig oppmøte for grupper som fører oppmøte, og diagrammer for **Age** og **Gender** for gruppens medlemmer. Diagrammer uten data viser «No data». Seksjonen og visningen vises for personer med **View Group Members**; se [Gruppesiden](./group-page.md#health).

## Bruke helsedata {#using-health-data}

- **Høyt frafall + lave nye medlemmer** – en gruppe som krymper og ikke erstatter tapte medlemmer. Verdt en samtale med gruppelederen.
- **Mange nye medlemmer + lavt oppmøte** – folk melder seg på, men møter ikke opp. Vurder oppfølging for å øke engasjementet.
- **Høyt gjennomsnittlig oppmøte** – en sunn, aktiv gruppe. Kan være en modell for andre grupper.

:::tip
Ved å klikke på et gruppenavn går du rett til gruppens detaljside, der du kan se over enkeltmedlemmer, oppmøteregistreringer og kalenderhendelser.
:::

## Relaterte artikler {#related-articles}

- [Opprette grupper](./creating-groups.md) — sett opp grupper
- [Gruppemedlemmer](./group-members.md) — administrer gruppemedlemskap
- [Følge oppmøte](../attendance/tracking-attendance.md) — før inn oppmøtesamlinger som mater denne oversikten
