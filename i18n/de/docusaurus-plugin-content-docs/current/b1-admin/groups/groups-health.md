---
title: "Gesundheit der Gruppen"
description: "Prüfen Sie die Gesundheit der Gruppen in B1 Admin mit einer Tabelle für 90 Tage mit Mitgliedern, Beitritten, Austritten, Fluktuation und durchschnittlicher Anwesenheit, um Gruppen zu finden, die Nachfassen brauchen."
---

# Gesundheit der Gruppen

<div class="article-intro">

Das Dashboard Gesundheit der Gruppen gibt Ihnen eine Gesamtübersicht darüber, wie es allen Ihren Gruppen geht: Entwicklung der Mitgliederzahlen, durchschnittliche Anwesenheit sowie Wachstum oder Schwund in den vergangenen 90 Tagen – alles in einer sortierbaren Tabelle.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen mindestens einige Gruppen mit Mitgliedern, um aussagekräftige Daten zu sehen. Siehe [Gruppen erstellen](./creating-groups.md).
- Sie benötigen **Gruppenmitglieder anzeigen**, um die Gruppen-Gesundheit zu öffnen. Die Spalte **Ø Anwesenheit** und das Diagramm **Anwesenheitsverlauf** einer Gruppe benötigen außerdem **Anwesenheitsübersicht anzeigen**; ohne diese Berechtigung steht dort ein Strich. Siehe [Rollen & Berechtigungen](../people/roles-permissions.md).
- Die Anwesenheitsdaten stammen aus erfassten Sitzungen. Siehe den Bereich [Anwesenheit](../attendance/index.md).

</div>

## Gesundheit der Gruppen öffnen {#opening-groups-health}

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Personen** auf, klicken Sie auf **Gruppen** und dann im Seitenkopf auf die Schaltfläche **Gruppen-Gesundheit**. Das Dashboard lädt eine Tabelle mit einer Zeile pro Gruppe.

## Spalten {#columns}

| Spalte | Was sie zeigt |
|--------|--------------|
| **Name** | Der Gruppenname, verknüpft mit der Detailseite der Gruppe |
| **Kategorie** | Die Kategorie der Gruppe |
| **Mitglieder** | Aktuelle Anzahl aktiver Mitglieder |
| **Beigetreten (90 T.)** | Mitglieder, die in den letzten 90 Tagen beigetreten sind |
| **Ausgetreten (90 T.)** | Mitglieder, die in den letzten 90 Tagen ausgetreten sind |
| **Fluktuation (90 T.)** | Die Mitglieder, die in den letzten 90 Tagen ausgetreten sind, als Prozentsatz der Gruppengröße vor 90 Tagen (heutige Mitglieder minus Beigetretene plus Ausgetretene), auf eine Nachkommastelle gerundet. Eine Gruppe mit 20 Personen, die 2 verloren hat, zeigt 10 %. |
| **Ø Anwesenheit** | Die durchschnittliche Anzahl der Personen, die pro Sitzung als anwesend erfasst wurden, in den letzten 13 Wochen, auf eine Nachkommastelle gerundet, oder „-“, falls die Gruppe in diesem Zeitraum keine Sitzungen hatte (oder Ihnen **Anwesenheitsübersicht anzeigen** fehlt) |
| **Ø Alter** | Durchschnittsalter der Mitglieder mit hinterlegtem Geburtsdatum, auf ganze Jahre gerundet, oder „-“, falls keines hinterlegt ist |
| **Weiblich** / **Männlich** | Wie viele Mitglieder weiblich bzw. männlich sind |

Nur reguläre Gruppen werden aufgelistet; Dienstteams und Arbeitsbereiche sind ausgenommen. Die Tabelle ist zunächst nach Name sortiert. Klicken Sie auf eine beliebige Spaltenüberschrift, um die Tabelle nach dieser Spalte zu sortieren. Ein erneuter Klick kehrt die Sortierrichtung um. Klicken Sie oben auf der Seite auf **Gruppen**, um zur Liste der Gruppen zurückzukehren.

## Die Gesundheit einer einzelnen Gruppe {#one-groups-health}

Die Seite jeder Gruppe hat einen Bereich **Gesundheit** mit einer einzeiligen Zusammenfassung (Mitglieder, Beitritte und Austritte in den letzten 90 Tagen). Klicken Sie auf **Gesundheit ansehen**, um die Gesundheitsansicht der Gruppe zu öffnen: ihre Zahlen **Mitglieder**, **Beigetreten (90 T.)**, **Ausgetreten (90 T.)** und **Fluktuation (90 T.)**, ein Säulendiagramm **Mitgliederveränderungen (12 Monate)** mit den Personen, die jeden Monat **beigetreten** und **ausgetreten** sind, ein Liniendiagramm **Anwesenheitsverlauf** mit der wöchentlichen Anwesenheit für Gruppen, die Anwesenheit erfassen, sowie Diagramme **Alter** und **Geschlecht** ihrer Mitglieder. Diagramme ohne Daten zeigen „Keine Daten“. Der Bereich und die Ansicht erscheinen für Personen mit **Gruppenmitglieder anzeigen**; siehe [Die Gruppenseite](./group-page.md#health).

## Die Gesundheitsdaten nutzen {#using-health-data}

- **Hohe Fluktuation + wenige Beitritte** – eine Gruppe, die schrumpft und verlorene Mitglieder nicht ersetzt. Ein Gespräch mit der Gruppenleitung lohnt sich.
- **Viele Beitritte + geringe Anwesenheit** – Personen melden sich an, kommen aber nicht. Erwägen Sie eine Nachfassaktion zur Einbindung.
- **Hohe durchschnittliche Anwesenheit** – eine gesunde, aktive Gruppe. Ein mögliches Vorbild für andere Gruppen.

:::tip
Ein Klick auf einen Gruppennamen führt Sie direkt zur Detailseite der Gruppe, wo Sie einzelne Mitglieder, Anwesenheitseinträge und Kalendertermine prüfen können.
:::

## Verwandte Artikel {#related-articles}

- [Gruppen erstellen](./creating-groups.md) – Gruppen einrichten
- [Gruppenmitglieder](./group-members.md) – Gruppenmitgliedschaften verwalten
- [Anwesenheit verfolgen](../attendance/tracking-attendance.md) – Anwesenheitssitzungen erfassen, die dieses Dashboard speisen
