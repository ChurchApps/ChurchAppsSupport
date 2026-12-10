---
title: "Downloads und Speicher"
description: "Sehen Sie, was FreePlay auf einem Fernseher gespeichert hat, spielen Sie Downloads ab oder löschen Sie sie in den Einstellungen, und erfahren Sie, wie FreePlay bei wenig Speicher selbstständig Platz schafft."
---

# Downloads und Speicher

<div class="article-intro">

Alles, was FreePlay offline abspielt, liegt im Speicher des Fernsehers. Der Bildschirm **Downloads** unter **Settings** listet die Lektionen und Ordner auf, die Sie gespeichert haben, lässt Sie sie ohne Verbindung erneut abspielen und löschen, um Platz zu schaffen. FreePlay räumt außerdem von selbst alte Downloads weg, wenn das Gerät voll wird.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- FreePlay installieren und starten. Siehe [Erste Schritte](./index.md)
- Laden Sie zuerst etwas herunter, zum Beispiel eine Lektion von einem Anbieter. Siehe [Inhalte durchsuchen und herunterladen](../content-providers/browsing-content.md)

</div>

## Den Bildschirm Downloads öffnen

1. Öffnen Sie **Settings** am unteren Ende der Seitenleiste.
2. Wählen Sie **Downloads** (die Zeile lautet **Play or delete content saved on this device**).

Der Bildschirm **Downloads** zeigt ein Raster aus Karten, drei pro Reihe. Jede Karte hat ein Titelbild (oder ein Download-Symbol, wenn kein Bild vorhanden ist), einen Titel und, falls vorhanden, eine Beschreibung. Eine heruntergeladene Lektion von Lessons.church zeigt Titelbild und Namen der Lektion, mit dem Klassenraum darunter. Der neueste Download steht ganz oben.

Wurde auf diesem Fernseher noch nichts gespeichert, zeigt der Bildschirm **No downloads yet**.

## Was hier aufgelistet ist

Der Bildschirm Downloads listet die Inhalte auf, die Sie bewusst gespeichert haben:

- **Provider downloads** - Eine Lektion oder ein Ordner, den Sie mit der Schaltfläche **Download** von einem Inhaltsanbieter heruntergeladen haben
- **Plans** - Der aktuelle Gottesdienstplan, heruntergeladen im [Plan-Modus](../plan-mode/index.md)

Zwei Arten gespeicherter Dateien werden an anderer Stelle verwaltet und erscheinen in dieser Liste nicht:

- **Scheduled content** - Dateien, die ein Fernseher im [Scheduled Mode](../scheduled-mode/index.md) für seinen Kalender herunterlädt. FreePlay fügt sie hinzu und entfernt sie selbstständig, wenn sich der Kalender ändert
- **Announcement slides** - Werden über die **Provider Settings** des Anbieters verwaltet. Siehe [Ankündigungen](../content-providers/announcements.md)

:::info
FreePlay prüft jeden Download, sobald der Bildschirm geöffnet wird. Fehlt eine der Dateien eines Downloads im Speicher, wird dieser Download aus der Liste entfernt. Laden Sie ihn erneut vom Anbieter herunter, um ihn zurückzuholen.
:::

## Einen Download abspielen

1. Markieren Sie mit der Fernbedienung eine Karte und drücken Sie **Select**.
2. Der Player öffnet sich und spielt den Inhalt aus dem Speicher ab, funktioniert also auch ohne Internetverbindung.
3. Drücken Sie **Back**, um zum Bildschirm **Downloads** zurückzukehren.

Die Fernbedienungstasten während der Wiedergabe finden Sie unter [Inhalte abspielen](../content-providers/playing-content.md).

## Einen Download löschen

1. Markieren Sie die Karte, die Sie entfernen möchten. In ihrer oberen rechten Ecke erscheint ein Papierkorbsymbol mit **Hold OK to delete**.
2. Drücken Sie **Select** (OK) auf der Karte und halten Sie die Taste gedrückt. Auf einem Touchscreen können Sie stattdessen auf den Papierkorb tippen.
3. FreePlay bittet um Bestätigung. Wählen Sie **Delete**, um die Dateien des Downloads zu entfernen, oder **Cancel**, um sie zu behalten. Die Karte verschwindet, sobald sie gelöscht ist.

Eine gelöschte Lektion können Sie jederzeit erneut vom Anbieter herunterladen.

## Wie FreePlay selbstständig Speicherplatz freigibt

Fällt der freie Speicher unter etwa 500 MB, entfernt FreePlay die Downloads, die am längsten nicht abgespielt wurden, bis wieder etwa 1 GB frei ist. Dabei entfernt es ganze Lektionen, niemals die Hälfte einer Lektion, und es entfernt niemals die Lektion, die gerade heruntergeladen wird.

Diese Prüfung läuft jedes Mal, wenn FreePlay einen neuen Download startet, einschließlich dann, wenn ein Fernseher im Scheduled Mode die Inhalte seines Kalenders abruft. Ein Fernseher, der mit einem Kalender gekoppelt ist, kann daher alte Anbieter-Downloads entfernen, um Platz für das Geplante zu schaffen.

:::warning
Ein Fernseher im Scheduled Mode hört auf, Kalenderinhalte herunterzuladen, wenn weniger als etwa 300 MB frei sind und nichts anderes mehr entfernt werden kann. Im FreePlay Admin zeigt ein solcher Bildschirm **N files missing**. Löschen Sie Downloads, die Sie nicht mehr brauchen, oder wechseln Sie zu einem Gerät mit mehr Speicher. Siehe [Ein Gerät auswählen](./choosing-a-device.md).
:::

## Freien Speicher prüfen

FreePlay zeigt die Speicherwerte nicht auf dem Fernseher an. Die Angaben finden Sie in den Geräteeinstellungen, zum Beispiel unter **Settings > My Fire TV > About** auf einem Fire TV.

Für einen mit einem Kalender gekoppelten Fernseher zeigt auch der FreePlay Admin den Speicher an. Öffnen Sie den Bildschirm über die Seite **Screens** und sehen Sie sich **Storage** im Bereich **Device** an, dort steht **N GB free**. Siehe [Bildschirme verwalten](../scheduled-mode/managing-screens.md).

## Verwandte Artikel

- **[Inhalte durchsuchen und herunterladen](../content-providers/browsing-content.md)** - Lektionen vor dem Sonntag herunterladen
- **[Ein Gerät auswählen](./choosing-a-device.md)** - Warum die Speichergröße beim Kauf eines Geräts wichtig ist
- **[Geplante Wiedergabe auf dem Fernseher](../scheduled-mode/scheduled-playback.md)** - Wie ein gekoppelter Fernseher die kommende Woche herunterlädt
