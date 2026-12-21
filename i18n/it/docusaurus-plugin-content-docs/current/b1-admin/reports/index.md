---
title: "Report"
description: "Trova ed esegui i report integrati di B1 Admin su compleanni, andamento presenze, donazioni e registro di controllo, in base alla sezione in cui ti trovi."
---

# Report

<div class="article-intro">

B1 Admin ti offre diversi modi per estrarre dati sulla tua comunità, sulle presenze e sulle donazioni. La reportistica è integrata nelle sezioni pertinenti dell'app anziché in un'unica pagina Report.

</div>

## Video di formazione {#training-video}

<YouTube id="vn5SonVe94Q" title="Eseguire report in B1" next="Collegare le integrazioni in B1" nextUrl="/docs/b1-admin/integrations" />

## Dove trovare i report {#where-to-find-reports}

### Persone {#people}
- **[Elenchi di compleanni e anniversari](./birthday-report.md)** -- Filtra per Mese di nascita o Mese dell'anniversario in **Persone → Ricerca avanzata** per ottenere un elenco dei prossimi compleanni o anniversari, oppure esegui i report **Compleanni per mese** e **Anniversari per mese** per indirizzo (vedi più sotto).

### Presenze {#attendance}
- **[Report sulle presenze](./attendance-reports.md)** -- Le tendenze delle presenze e i dati sulle presenze per gruppo si trovano nella sezione **Presenze**.
- **[Report sul coinvolgimento](./engagement-report.md)** -- Confronta un periodo con quello precedente: i primi visitatori tornati, le persone che hanno smesso di partecipare e la partecipazione di gruppi e volontari. Si trova nella scheda **Coinvolgimento** sotto **Presenze > Tutti gli anni**.

### Donazioni {#donations}
- **[Riepilogo delle donazioni](./donation-summary.md)** -- I totali delle offerte e la suddivisione per fondo si trovano nella sezione **Donazioni**.

### Impostazioni {#settings}
- **[Registro di controllo](./audit-log.md)** -- Tieni traccia di tutte le modifiche e le azioni nel tuo sistema di gestione della chiesa (si trova in **Impostazioni → Registro di controllo**).

## Eseguire un report tramite indirizzo {#running-a-report-by-address}

I report integrati di B1 si aprono all'indirizzo **admin.b1.church/reports/`<nome>`**. Non hanno una voce nei menu, quindi salva tra i preferiti quelli che usi. Ogni pagina di report mostra il titolo e la descrizione del report, un riquadro **Filtra report** a destra con i menu a tendina e le date del report, e un pulsante **Esegui report**; i risultati compaiono a sinistra come tabella o grafico, con stampa e **Opzioni di download** dove il report le offre. Un report si carica solo per chi ha il permesso di cui ha bisogno.

| Indirizzo | Report | Filtri | Richiede |
|---|---|---|---|
| `/reports/birthdays` | **Compleanni per mese** -- tutte le persone con un compleanno nel mese scelto | **Mese**, **Gruppo** | Visualizza persone |
| `/reports/anniversaries` | **Anniversari per mese** -- tutte le persone con un anniversario nel mese scelto | **Mese**, **Gruppo** | Visualizza persone |
| `/reports/attendanceTrend` | [Andamento presenze](./attendance-reports.md#attendance-trend) -- visite per settimana | Sede, Culto, Orario del culto, Gruppo, date | Visualizza presenze |
| `/reports/headcountTrend` | **Andamento conteggio presenze** -- i totali del [conteggio presenze](../attendance/headcount-entry.md) inseriti a mano per settimana, come grafico a linee e tabella | Sede, Culto, Orario del culto, Gruppo | Visualizza presenze |
| `/reports/groupAttendance` | [Presenze gruppo](./attendance-reports.md#group-attendance) -- chi ha partecipato a ogni sessione del gruppo | Sede, Culto, date | Visualizza presenze |
| `/reports/dailyGroupAttendance` | [Presenze giornaliere gruppo](./attendance-reports.md#daily-group-attendance) -- il conteggio di un gruppo per giorno | Sede, Culto, Orario del culto, Gruppo | Visualizza presenze |
| `/reports/donationSummary` | [Riepilogo delle donazioni](./donation-summary.md) -- totali delle offerte per fondo | Fondo, date | Visualizza riepiloghi donazioni |
| `/reports/lapsedGivers` | [Donatori inattivi](../donations/donation-reports.md#lapsed-givers) -- persone che hanno donato in un periodo ma non da allora | Date del periodo | Visualizza donazioni |

Il [Report sul coinvolgimento](./engagement-report.md) non ha un indirizzo proprio; aprilo da **Presenze > Tutti gli anni > Coinvolgimento**. I report su presenze e donazioni sono raggiungibili anche dalle rispettive sezioni (**Presenze > Tutti gli anni** e **Donazioni > Riepilogo**), che è il modo più comune di eseguirli.

:::info
I dati dei report dipendono da un inserimento costante. Assicurati che il tuo team [registri le presenze](../attendance/tracking-attendance.md), [registri le donazioni](../donations/recording-donations.md) e mantenga aggiornate le [schede delle persone](../people/adding-people.md) per ottenere risultati il più accurati possibile.
:::
