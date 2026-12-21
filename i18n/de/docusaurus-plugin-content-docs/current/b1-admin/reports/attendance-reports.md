---
title: "Anwesenheitsberichte"
description: "Die drei Anwesenheitsberichte in B1 Admin (Anwesenheitstrend, Gruppenanwesenheit, tägliche Gruppenanwesenheit) mit Anleitung zum Ausführen und Exportieren."
---

# Anwesenheitsberichte

<div class="article-intro">

B1 Admin bietet drei Anwesenheitsberichte, die Ihnen helfen zu verstehen, wie Menschen sich in Ihren Gottesdiensten und Gruppen engagieren. Jeder Bericht bietet eine andere Sicht auf Ihre Anwesenheitsdaten – von übergreifenden Trends bis zu täglichen Aufschlüsselungen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Stellen Sie sicher, dass die Anwesenheit für Ihre Gottesdienste und Gruppen [durchgehend erfasst](../attendance/tracking-attendance.md) wird
- Vergewissern Sie sich, dass Ihre [Gruppen](../groups/creating-groups.md) und Gottesdienste in B1 Admin eingerichtet sind
- Sie benötigen die passenden [Berechtigungen](../settings/roles-permissions.md), um auf Berichte zuzugreifen

</div>

## Anwesenheitstrend {#attendance-trend}

Der Bericht Anwesenheitstrend zeigt, wie sich die Anwesenheit bei Ihren Gottesdiensten im Zeitverlauf verändert.

1. Rufen Sie in Ihrem Browser direkt **admin.b1.church/reports/attendanceTrend** auf (Berichte haben keinen Eintrag im Navigationsmenü – am einfachsten finden Sie sie wieder, wenn Sie die Adresse als Lesezeichen speichern). Derselbe Bericht befindet sich auch auf der Seite Anwesenheit: Klicken Sie auf **Alle Jahre** und wählen Sie dann die Registerkarte **Anwesenheitstrend**.
2. Wählen Sie optional einen **Standort**, einen **Gottesdienst**, eine **Gottesdienstzeit** oder eine **Gruppe**, um die Ergebnisse zu filtern.
3. Legen Sie das **Startdatum** und das **Enddatum** fest. Standardmäßig deckt der Bericht das vergangene Jahr ab, von vor einem Jahr bis heute, und das Enddatum ist vollständig enthalten. Klicken Sie auf **Bericht ausführen**.
4. Der Bericht zeigt ein Balkendiagramm und eine Tabelle mit den Gesamtbesuchen pro Woche. Jede Woche ist mit dem Datum des Sonntags dieser Woche beschriftet, und die Spalte **Sitzungsdaten** in der Tabelle listet die tatsächlichen Daten dieser Woche auf, an denen Anwesenheit erfasst wurde (zum Beispiel „27.9., 30.9.“).

Dieser Bericht ist hilfreich, um Muster zu erkennen, etwa saisonale Einbrüche, Wachstumstrends oder die Wirkung besonderer Veranstaltungen.

:::tip
Die Ansicht **Alle Jahre** der Seite Anwesenheit hat zwischen den beiden anderen Registerkarten außerdem eine Registerkarte **Besucherzahlentrend**. Sie zeigt die Gesamtzahlen der Besucher, die Sie von Hand eingeben (statt einzelner Check-ins), für jede Woche als Diagramm. Sie hat dieselben Filter **Standort**, **Gottesdienst**, **Gottesdienstzeit** und **Gruppe**.
:::

## Gruppenanwesenheit {#group-attendance}

Der Bericht Gruppenanwesenheit zeigt, wer an den einzelnen Gruppensitzungen in einem Datumsbereich teilgenommen hat.

1. Rufen Sie in Ihrem Browser direkt **admin.b1.church/reports/groupAttendance** auf oder klicken Sie auf der Seite Anwesenheit auf **Alle Jahre** und wählen Sie die Registerkarte **Gruppenanwesenheit**.
2. Wählen Sie optional einen **Standort** und einen **Gottesdienst**.
3. Legen Sie das **Startdatum** und das **Enddatum** fest. Standardmäßig deckt der Bericht den letzten Sonntag bis heute ab, und das Enddatum ist vollständig enthalten.
4. Klicken Sie auf **Bericht ausführen**.

Die Ergebnisse sind nach Sitzungsdatum, dann Gottesdienstzeit, dann Gruppe gruppiert, wobei die teilnehmenden Personen unter jeder Gruppe aufgelistet sind. Gottesdienstzeiten, Gruppen und Namen sind alphabetisch sortiert. Neben dem Namen jeder Person zeigt die Spalte **Eingecheckt** die Uhrzeit, zu der ihre Anwesenheit erfasst wurde (leer, wenn keine Uhrzeit hinterlegt ist), und die Spalte **Mitgliedsstatus** ihren Status, etwa Mitglied oder Besucher. Sitzungen von Gruppen, die sich nicht zu einer Gottesdienstzeit treffen, sind ebenfalls enthalten; sie erscheinen ohne Gottesdienstzeit.

Um eine Tabelle herunterzuladen, klicken Sie auf **Download-Optionen** und wählen Sie **Zusammenfassung**. Die CSV-Datei enthält:

- Eine Zeile pro Mitglied jeder Gruppe, die sich im Datumsbereich getroffen hat, zuzüglich einer Zeile für jede Person, die in der Gruppe eingecheckt war, aber kein Mitglied ist (zum Beispiel ein Gast), sortiert nach Gruppe und dann Name. Jede Person erscheint pro Gruppe nur einmal.
- Den Namen der Person und den Gruppennamen in den ersten Spalten.
- Eine Spalte pro datierter Sitzung, benannt nach Gottesdienst, Gottesdienstzeit und Datum (zum Beispiel „Sonntag - 9:00 Uhr (2026-09-27)“), wobei jede Person als **anwesend** oder **abwesend** markiert ist. Eine Sitzung ohne Gottesdienstzeit wird nur nach ihrem Datum benannt. Haben zwei Gottesdienstzeiten am selben Datum denselben Namen, bekommt die zweite Spalte den Zusatz „ #2“, damit keine von beiden verloren geht.

Nutzen Sie diesen Bericht, um die Anwesenheit verschiedener Gruppen zu vergleichen und zu erkennen, welche Gruppen wachsen oder Aufmerksamkeit brauchen.

## Tägliche Gruppenanwesenheit {#daily-group-attendance}

Der Bericht Tägliche Gruppenanwesenheit (mit dem Titel **Gruppenanwesenheit nach Tag**) zeigt die Anzahl der Teilnehmenden einer einzelnen Gruppe Tag für Tag.

1. Rufen Sie in Ihrem Browser direkt **admin.b1.church/reports/dailyGroupAttendance** auf.
2. Verwenden Sie die Auswahllisten **Standort**, **Gottesdienst** und **Gottesdienstzeit**, um die Liste einzugrenzen, und wählen Sie dann die **Gruppe** aus, die Sie prüfen möchten.
3. Führen Sie den Bericht aus. Er listet jeden Tag auf, an dem sich die Gruppe getroffen hat, den ältesten zuerst, mit dem **Datum** und der Anzahl der **Teilnehmenden**, die an diesem Tag erfasst wurden.

Dieser Bericht bietet feine Details, die hilfreich sind, um Schwankungen von Woche zu Woche zu verstehen oder bestimmte Tage mit ungewöhnlich hoher oder niedriger Anwesenheit zu erkennen.

:::tip
Nutzen Sie den Bericht Anwesenheitstrend für einen Überblick und den Bericht Tägliche Gruppenanwesenheit, wenn Sie bestimmte Termine genauer untersuchen müssen.
:::

:::info
Die Ansicht **All years** hat außerdem einen Tab **Engagement**, der einen Zeitraum mit dem davor vergleicht, einschließlich Erstbesucher, die zurückgekommen sind, und Personen, die nicht mehr teilnehmen. Siehe den [Engagement-Bericht](./engagement-report.md).
:::

## Praktische Anwendungen {#practical-uses}

- **Planung** – Nutzen Sie Anwesenheitstrends, um Sitzplätze, Personal und Ressourcen für kommende Gottesdienste zu planen.
- **Aufsuchende Arbeit** – Erkennen Sie frühzeitig sinkende Anwesenheit, damit Sie Mitglieder nachfassen können.
- **Berichte an den Vorstand** – Nehmen Sie Anwesenheitsdaten in Ihre regelmäßigen Berichte an die Leitung auf, um die Gesundheit des Dienstes zu zeigen.
- **Auswertung von Veranstaltungen** – Vergleichen Sie die Anwesenheit vor und nach besonderen Veranstaltungen, um deren Wirkung zu messen.

:::warning
Anwesenheitsdaten werden über Ihre Gruppen- und Gottesdienst-Check-in-Prozesse erfasst. Wird die Anwesenheit nicht durchgehend erfasst, bilden Ihre Berichte die tatsächliche Teilnahme nicht genau ab. Anleitungen zur Einrichtung finden Sie unter [Anwesenheit auswerten](../attendance/tracking-attendance.md).
:::
