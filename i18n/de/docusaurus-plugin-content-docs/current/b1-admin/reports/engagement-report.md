---
title: "Engagement-Bericht"
description: "Verwenden Sie den Engagement-Bericht in B1 Admin, um die Anwesenheit mit dem vorherigen Zeitraum zu vergleichen, Erstbesuchende zu sehen, die wiederkamen, Personen zu erkennen, die nicht mehr kommen, und die Teilnahme in Gruppen und ehrenamtlichen Diensten zu verfolgen."
---

# Engagement-Bericht

<div class="article-intro">

Der Engagement-Bericht vergleicht einen Datumsbereich mit der gleichen Anzahl von Tagen direkt davor. Er zeigt, wer anwesend war, wer zum ersten Mal zu Besuch kam und wiederkehrte, wer im letzten Zeitraum, aber nicht in diesem anwesend war, wie sich die Gruppenteilnahme verändert hat und (für Personen mit Planbearbeitung) wie viele Personen in jedem Dienstbereich mitgewirkt haben. Jede Liste lässt sich öffnen, um die Personen hinter der Zahl zu sehen, und in eine Tabelle exportieren.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen sowohl **Anwesenheit anzeigen** als auch **Personen anzeigen** als [Berechtigungen](../settings/roles-permissions.md). Ohne eine davon erscheint der Reiter **Engagement** nicht.
- Die Anzahl **Helfende** und die Tabelle **Helfende je Dienstbereich** erfordern außerdem **Pläne bearbeiten**.
- Der Bericht wird aus Check-ins und erfasster Anwesenheit erstellt. Achten Sie daher darauf, dass die Anwesenheit [einheitlich erfasst wird](../attendance/tracking-attendance.md).

</div>

## Bericht erstellen {#running-the-report}

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) und wählen Sie **Personen > Anwesenheit**.
2. Klicken Sie auf **Alle Jahre** und wählen Sie dann den Reiter **Engagement** (nach **Gruppenanwesenheit**).
3. Der Bericht öffnet sich mit den letzten 28 Tagen bis heute. Um den Zeitraum zu ändern, legen Sie **Von** und **Bis** fest und klicken Sie auf **Bericht ausführen**. Der Zeitraum kann 1 bis 366 Tage lang sein; außerhalb davon ist **Bericht ausführen** deaktiviert und der Bericht zeigt „Wählen Sie einen Zeitraum von 1 bis 366 Tagen."

Die Überschrift zeigt den Zeitraum, gefolgt von „Verglichen mit der gleichen Anzahl von Tagen ab" und dem Beginn des Vergleichszeitraums. Ein 28-Tage-Zeitraum wird z. B. mit den 28 Tagen direkt davor verglichen. Jede Person zählt pro Datum nur einmal, auch wenn sie an diesem Tag mehr als einen Gottesdienst besucht hat.

## Übersichtskarten {#summary-cards}

Oben zeigt eine Reihe von Karten die Zahlen für den Zeitraum. Klicken Sie auf eine Karte, um die Personen aufzulisten, die sie zählt.

| Karte | Wen sie zählt |
|---|---|
| **Anwesend** | Alle, die im Zeitraum mindestens einmal anwesend waren. Die Karte zeigt außerdem, wie viele im vorherigen Zeitraum anwesend waren. |
| **Erster erfasster Besuch** | Personen, deren erste erfasste Anwesenheit in den Zeitraum fällt („Kein früherer Besuch erfasst"). |
| **Kam zurück** | Erstbesuchende, die im Zeitraum an mehr als einem Datum anwesend waren, mit dem Prozentsatz der Erstbesuchenden, die wiederkamen. |
| **Diesen Zeitraum abwesend** | Personen, die im vorherigen Zeitraum, aber nicht in diesem anwesend waren. |
| **Helfende** | Personen mit einer angenommenen Dienstzuweisung in einem Plan mit Datum im Zeitraum, in einem Dienstbereich, der nicht vertraulich ist. Wird nur Personen mit **Pläne bearbeiten** angezeigt. |

Unter den Karten steht eine Zeile zu Haushalten: wie viele Haushalte im Zeitraum einen ersten erfassten Besuch hatten und wie viele davon an einem anderen Datum anwesend waren. Verschiedene Mitglieder eines Haushalts können bei unterschiedlichen Besuchen gekommen sein.

Personen, die aus Ihrem Verzeichnis entfernt wurden, sind in keiner Zählung enthalten.

## Wöchentliche Anwesenheit {#weekly-attendance}

Das Diagramm **Wöchentliche Anwesenheit** zeigt die Anzahl eindeutiger Personen in jedem siebentägigen Abschnitt, gezählt ab dem Datum **Von** (nicht ab dem Sonntag). Der letzte Abschnitt kann kürzer als sieben Tage sein. Klicken Sie auf **Wochen exportieren**, um das Startdatum und die Anzahl für jede Woche herunterzuladen.

## Personenliste {#people-list}

Unter dem Diagramm zeigt die Liste für die ausgewählte Karte den Namen jeder Person, **Anwesenheitstage** im Zeitraum, **Vorherige Tage** im Vergleichszeitraum und **Letzter Besuch im Zeitraum oder Vergleich**. Die Namen sind alphabetisch sortiert und verlinken auf den Datensatz der Person.

- Geben Sie unter **Person suchen** einen Namen ein, um die Liste einzugrenzen.
- Die Liste zeigt jeweils 25 Personen; klicken Sie auf **Mehr anzeigen** für die nächsten 25.
- Klicken Sie auf **Personen exportieren**, um die gerade angezeigte Liste einschließlich eines Namensfilters als CSV-Datei herunterzuladen.

## Helfende je Dienstbereich {#ministry-volunteers}

Personen mit **Pläne bearbeiten** sehen außerdem die Tabelle **Helfende je Dienstbereich**. Für jeden Dienstbereich zeigt sie **Helfende** (Personen mit einer angenommenen Zuweisung im Zeitraum), **Vorher** (dieselbe Anzahl für den Vergleichszeitraum) und die **Veränderung**, wobei die größten Zugewinne zuerst stehen. Jede Person zählt pro Dienstbereich einmal. Vertrauliche Dienstbereiche bleiben außen vor. Klicken Sie auf **Dienstbereiche exportieren**, um die Tabelle herunterzuladen.

## Gruppenteilnahme {#group-participation}

Die Tabelle **Gruppenteilnahme** listet jede Gruppe auf, die in einem der beiden Zeiträume Anwesenheitssitzungen hatte:

- **Personen** -- eindeutige Personen, die im Zeitraum an einer Sitzung teilgenommen haben.
- **Vorher** -- dieselbe Anzahl für den Vergleichszeitraum.
- **Veränderung** -- die Differenz, wobei die größten Zugewinne zuerst aufgelistet werden.
- **Spitzen-Sitzung** -- die meisten Personen in einer einzelnen Sitzung im Zeitraum.
- **Kapazität** -- die Kapazität der Gruppe, falls festgelegt. Erreichte die Spitzen-Sitzung 80 % der Kapazität oder mehr, wird sie mit **Nahe am oder über dem Limit** markiert.

Gruppennamen verlinken auf die Gruppe. Vertrauliche Gruppen bleiben außen vor. Klicken Sie auf **Gruppen exportieren**, um die Tabelle herunterzuladen.

:::tip
Verwenden Sie **Diesen Zeitraum abwesend**, um eine Nachfassliste von Personen zu erstellen, die nicht mehr kommen, und **Kam zurück**, um zu sehen, ob Erstgäste wiederkommen.
:::

## Verwandte Artikel {#related-articles}

- [Anwesenheitsberichte](./attendance-reports.md) -- Anwesenheitstrend, Gruppenanwesenheit und Gruppenanwesenheit nach Tag
- [Anwesenheit erfassen](../attendance/tracking-attendance.md) -- wie Anwesenheitsdaten erfasst werden
- [Rollen & Berechtigungen](../settings/roles-permissions.md) -- die Berechtigungen gewähren, die der Bericht benötigt
