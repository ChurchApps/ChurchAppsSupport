---
title: "Downloads und Speicher"
description: "Sehen, was FreePlay auf einem Fernseher gespeichert hat, Downloads aus den Einstellungen abspielen oder löschen und erfahren, wie FreePlay bei knappem Speicher selbst Platz schafft."
---

# Downloads und Speicher

<div class="article-intro">

Alles, was FreePlay offline abspielt, liegt im Speicher des Fernsehers. Der Bildschirm **Downloads** unter **Einstellungen** listet die Lektionen und Ordner auf, die Sie gespeichert haben, lässt Sie sie ohne Verbindung erneut abspielen und löschen, um Platz zu schaffen. FreePlay räumt außerdem alte Downloads selbstständig auf, wenn das Gerät voll wird.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren und starten Sie FreePlay. Siehe [Erste Schritte](./index.md)
- Laden Sie zuerst etwas herunter, zum Beispiel eine Lektion eines Anbieters. Siehe [Inhalte durchsuchen und herunterladen](../content-providers/browsing-content.md)

</div>

## Den Bildschirm Downloads öffnen

1. Öffnen Sie **Einstellungen** unten in der Seitenleiste.
2. Wählen Sie **Downloads** (die Zeile lautet **Auf diesem Gerät gespeicherte Inhalte abspielen oder löschen**).

Der Bildschirm **Downloads** zeigt ein Raster aus Karten, drei pro Zeile. Jede Karte hat ein Titelbild (oder ein Download-Symbol, wenn kein Bild vorhanden ist), einen Titel und, falls vorhanden, eine Beschreibung. Der neueste Download steht zuerst.

Ist auf diesem Fernseher nichts gespeichert, steht auf dem Bildschirm **Noch keine Downloads**.

## Was hier aufgeführt wird

Der Bildschirm Downloads listet die Inhalte auf, die Sie bewusst gespeichert haben:

- **Anbieter-Downloads** -- Eine Lektion oder ein Ordner, die Sie mit der Schaltfläche **Herunterladen** von einem Inhaltsanbieter geladen haben
- **Pläne** -- Der aktuelle Gottesdienstplan, der im [Plan-Modus](../plan-mode/index.md) heruntergeladen wurde

Zwei Arten gespeicherter Dateien werden anderswo verwaltet und erscheinen nicht in dieser Liste:

- **Geplante Inhalte** -- Dateien, die ein Fernseher im [Geplanten Modus](../scheduled-mode/index.md) für seinen Kalender herunterlädt. FreePlay fügt sie selbstständig hinzu und entfernt sie, wenn sich der Kalender ändert
- **Ankündigungsfolien** -- Werden über die **Anbietereinstellungen** des Anbieters verwaltet. Siehe [Ankündigungen](../content-providers/announcements.md)

:::info
FreePlay prüft jeden Download, wenn der Bildschirm geöffnet wird. Fehlt im Speicher eine der Dateien eines Downloads, wird dieser Download aus der Liste entfernt. Laden Sie ihn erneut vom Anbieter herunter, um ihn zurückzuholen.
:::

## Einen Download abspielen

1. Markieren Sie eine Karte mit Ihrer Fernbedienung und drücken Sie **Auswahl**.
2. Der Player öffnet sich und spielt den Inhalt aus dem Speicher ab, sodass es auch ohne Internetverbindung funktioniert.
3. Drücken Sie **Zurück**, um zum Bildschirm **Downloads** zurückzukehren.

Die Fernbedienung während der Wiedergabe erklärt [Inhalte abspielen](../content-providers/playing-content.md).

## Einen Download löschen

1. Markieren Sie die Karte, die Sie entfernen möchten. In ihrer oberen rechten Ecke erscheint ein Papierkorb-Symbol.
2. Bewegen Sie sich zum Papierkorb-Symbol und drücken Sie **Auswahl**. Sie können auch **Auswahl** auf der Karte gedrückt halten.
3. Die Dateien des Downloads werden sofort entfernt und die Karte verschwindet. Es gibt keinen Bestätigungsschritt.

Eine gelöschte Lektion können Sie jederzeit erneut vom Anbieter herunterladen.

## Wie FreePlay selbst Platz schafft

Sinkt der freie Speicher unter etwa 500 MB, entfernt FreePlay die Downloads, die am längsten nicht abgespielt wurden, bis wieder etwa 1 GB frei ist. Es entfernt ganze Lektionen, niemals die Hälfte einer Lektion, und es entfernt nie die Lektion, die gerade heruntergeladen wird.

Diese Prüfung läuft jedes Mal, wenn FreePlay einen neuen Download startet, auch dann, wenn ein Fernseher im Geplanten Modus seine Kalenderinhalte abruft. Ein Fernseher, der mit einem Kalender verbunden ist, kann daher alte Anbieter-Downloads löschen, um Platz für das Geplante zu schaffen.

:::warning
Ein Fernseher im Geplanten Modus beendet das Herunterladen von Kalenderinhalten, wenn weniger als etwa 300 MB frei sind und nichts anderes entfernt werden kann. Im FreePlay Admin zeigt ein solcher Bildschirm **N Dateien fehlen**. Löschen Sie Downloads, die Sie nicht mehr brauchen, oder wechseln Sie zu einem Gerät mit mehr Speicher. Siehe [Das richtige Gerät wählen](./choosing-a-device.md).
:::

## Freien Speicher prüfen

FreePlay zeigt auf dem Fernseher keine Speicherangaben. Die eigenen Einstellungen Ihres Geräts tun das, zum Beispiel unter **Einstellungen > Mein Fire TV > Info** bei einem Fire TV.

Bei einem Fernseher, der mit einem Kalender verbunden ist, zeigt auch der FreePlay Admin den Speicher. Öffnen Sie den Bildschirm über die Seite **Bildschirme** und sehen Sie im Abschnitt **Gerät** unter **Speicher** nach, dort steht **N GB frei**. Siehe [Bildschirme und Gruppen verwalten](../scheduled-mode/managing-screens.md).

## Verwandte Artikel

- **[Inhalte durchsuchen und herunterladen](../content-providers/browsing-content.md)** - Lektionen vor dem Sonntag herunterladen
- **[Das richtige Gerät wählen](./choosing-a-device.md)** - Warum die Speichergröße beim Kauf eines Geräts wichtig ist
- **[Geplante Wiedergabe auf dem Fernseher](../scheduled-mode/scheduled-playback.md)** - Wie ein verbundener Fernseher die kommende Woche herunterlädt
