---
title: "Berichte"
description: "Finden und führen Sie die integrierten Berichte in B1 Admin aus – für Geburtstage, Anwesenheitstrends, Spendensummen und das Änderungsprotokoll, je nachdem, in welchem Bereich Sie sich befinden."
---

# Berichte

<div class="article-intro">

B1 Admin bietet mehrere Möglichkeiten, Daten zu Ihrer Gemeinde, zur Anwesenheit und zu Spenden abzurufen. Die Berichte sind in die jeweiligen Bereiche der App eingebaut, statt auf einer einzigen Berichtsseite zu liegen.

</div>

## Schulungsvideo {#training-video}

<YouTube id="vn5SonVe94Q" title="Berichte in B1 ausführen" next="Integrationen in B1 verbinden" nextUrl="/docs/b1-admin/integrations" />

## Wo Sie Berichte finden {#where-to-find-reports}

### Personen {#people}
- **[Geburtstags- und Jubiläumslisten](./birthday-report.md)** -- Filtern Sie unter **Personen → Erweiterte Suche** nach Geburtsmonat oder Jubiläumsmonat, um eine Liste anstehender Geburtstage oder Jubiläen zu erhalten, oder führen Sie die Berichte **Geburtstage nach Monat** und **Jubiläen nach Monat** nach Adresse aus (siehe unten).

### Anwesenheit {#attendance}
- **[Anwesenheitsberichte](./attendance-reports.md)** -- Anwesenheitstrends und Daten zur Gruppenanwesenheit finden Sie im Bereich **Anwesenheit**.
- **[Engagement-Bericht](./engagement-report.md)** – Vergleicht einen Zeitraum mit dem davor: Erstbesucher, die zurückgekommen sind, Personen, die nicht mehr teilnehmen, sowie Teilnahme an Gruppen und Mitarbeit von Freiwilligen. Zu finden im Tab **Engagement** unter **Anwesenheit > Alle Jahre**.

### Spenden {#donations}
- **[Spendenübersicht](./donation-summary.md)** -- Spendensummen und Aufschlüsselungen nach Fonds finden Sie im Bereich **Spenden**.

### Einstellungen {#settings}
- **[Änderungsprotokoll](./audit-log.md)** -- Erfassen Sie alle Änderungen und Aktionen in Ihrem Gemeindeverwaltungssystem (zu finden unter **Einstellungen → Änderungsprotokoll**).

## Einen Bericht nach Adresse ausführen

Die eingebauten Berichte von B1 öffnen sich unter **admin.b1.church/reports/`<name>`**. Sie haben keinen Eintrag in den Menüs, daher legen Sie die von Ihnen genutzten als Lesezeichen an. Jede Berichtsseite zeigt den Titel und die Beschreibung des Berichts, rechts ein Feld **Bericht filtern** mit den Auswahlfeldern und Daten des Berichts sowie die Schaltfläche **Bericht ausführen**; die Ergebnisse erscheinen links als Tabelle oder Diagramm, mit Druck- und **Download-Optionen**, wo der Bericht sie anbietet. Ein Bericht lädt nur für Personen mit der Berechtigung, die er benötigt.

| Adresse | Bericht | Filter | Benötigt |
|---|---|---|---|
| `/reports/birthdays` | **Geburtstage nach Monat** -- alle mit Geburtstag im gewählten Monat | **Monat**, **Gruppe** | Personen anzeigen |
| `/reports/anniversaries` | **Jubiläen nach Monat** -- alle mit Jubiläum im gewählten Monat | **Monat**, **Gruppe** | Personen anzeigen |
| `/reports/attendanceTrend` | [Anwesenheitstrend](./attendance-reports.md#attendance-trend) -- Besuche pro Woche | Campus, Gottesdienst, Gottesdienstzeit, Gruppe, Daten | Anwesenheit anzeigen |
| `/reports/headcountTrend` | **Personenzahltrend** -- die manuell erfassten [Personenzahlen](../attendance/headcount-entry.md) pro Woche als Liniendiagramm und Tabelle | Campus, Gottesdienst, Gottesdienstzeit, Gruppe | Anwesenheit anzeigen |
| `/reports/groupAttendance` | [Gruppenanwesenheit](./attendance-reports.md#group-attendance) -- wer jede Gruppensitzung besucht hat | Campus, Gottesdienst, Daten | Anwesenheit anzeigen |
| `/reports/dailyGroupAttendance` | [Gruppenanwesenheit nach Tag](./attendance-reports.md#daily-group-attendance) -- die Zahl einer Gruppe pro Tag | Campus, Gottesdienst, Gottesdienstzeit, Gruppe | Anwesenheit anzeigen |
| `/reports/donationSummary` | [Spendenübersicht](./donation-summary.md) -- Gabensummen nach Fonds | Fonds, Daten | Spendenübersichten anzeigen |
| `/reports/lapsedGivers` | [Inaktive Spendende](../donations/donation-reports.md#lapsed-givers) -- Personen, die in einem Zeitraum gegeben, seitdem aber nicht mehr | Zeitraumdaten | Spenden anzeigen |

Der [Engagement-Bericht](./engagement-report.md) hat keine eigene Adresse; öffnen Sie ihn unter **Anwesenheit > Alle Jahre > Engagement**. Die Berichte zu Anwesenheit und Spenden sind auch über ihre eigenen Bereiche erreichbar (**Anwesenheit > Alle Jahre** und **Spenden > Übersicht**), was der übliche Weg ist, sie auszuführen.

:::info
Die Aussagekraft der Berichte hängt von einer durchgehend sorgfältigen Datenerfassung ab. Achten Sie darauf, dass Ihr Team die [Anwesenheit erfasst](../attendance/tracking-attendance.md), [Spenden einträgt](../donations/recording-donations.md) und die [Personendatensätze](../people/adding-people.md) aktuell hält, damit die Ergebnisse möglichst genau sind.
:::
