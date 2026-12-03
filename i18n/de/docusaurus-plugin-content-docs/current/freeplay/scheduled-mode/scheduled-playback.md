---
title: "Geplante Wiedergabe auf dem Fernseher"
description: "Gekoppelter FreePlay-TV lädt die kommende Woche und spielt nach Uhrzeit ab, auch offline. Mit Infopanel, Fernbedienungstasten und angepinnter Playlist."
---

# Geplante Wiedergabe auf dem Fernseher

<div class="article-intro">

Sobald ein Fernseher mit einem Kalender gekoppelt ist, betreibt FreePlay ihn für Sie. Es lädt die kommende Woche herunter, wechselt die Inhalte zu den geplanten Zeiten und spielt weiter von seinem eigenen Speicher, falls das Internet ausfällt. Eine Lehrkraft oder ein Freiwilliger kann mit der Fernbedienung des Fernsehers trotzdem pausieren, überspringen und zwischen Inhalten springen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Den Fernseher mit einem Kalender koppeln](./pairing-a-screen.md)
- [Etwas in den Kalender eintragen](./scheduling-the-calendar.md) oder eine Standard-Schleife für die Gruppe des Bildschirms festlegen

</div>

## Was der Fernseher selbstständig macht

- **Öffnet direkt den Zeitplan** — Wenn ein gekoppelter Fernseher FreePlay startet, wechselt er direkt zum geplanten Player
- **Lädt im Voraus herunter** — FreePlay lädt jede Datei herunter, die für die nächsten 7 Tage geplant ist, sowie die Standard-Schleife, und spielt von diesen Downloads ab. Zuerst kommen die Standard-Schleife und die nächsten drei Tage
- **Spielt nach der Uhr** — Zu jeder geplanten Startzeit wechselt der Bildschirm zu den entsprechenden Inhalten. Wenn nichts geplant ist, spielt er die Standard-Schleife der Gruppe ab
- **Prüft auf Änderungen** — Während der Wiedergabe prüft FreePlay etwa alle 10 Minuten FreePlay Admin auf Kalenderänderungen und außerdem jedes Mal, wenn die App startet. Es lädt alles Neue herunter und löscht Dateien, die nicht mehr im Kalender stehen
- **Überspringt, was noch nicht da ist** — Ein Element, dessen Datei noch nicht vollständig heruntergeladen ist, wird übersprungen, bis sie eintrifft
- **Behebt fehlerhafte Dateien** — Wenn sich eine heruntergeladene Datei nicht abspielen lässt, nimmt FreePlay sie aus der Wiedergabe und lädt sie erneut herunter
- **Meldet sich zurück** — Nach jeder Prüfung teilt der Fernseher FreePlay Admin mit, was er gerade abspielt, wie viel heruntergeladen ist und wie viel Speicher frei ist. Das zeigt die Seite **Bildschirme**

Ein Fernseher beendet das Herunterladen, sobald weniger als etwa 300 MB Speicher frei sind. Siehe [Downloads und Speicher](../getting-started/downloads-and-storage.md).

Bevor die ersten Dateien eintreffen, zeigt der Bildschirm **Zeitplan wird geladen...** oder **Lade Datei X von Y herunter** an. Wenn nichts geplant ist und die Gruppe keine Standard-Schleife hat, zeigt er **Derzeit ist nichts geplant** an.

## Die Infoleiste

Drücken Sie auf der Fernbedienung auf **Auswahl**, um die Infoleiste zu öffnen. Sie schließt sich nach etwa 8 Sekunden von selbst; mit **Zurück** schließen Sie sie früher. Die Leiste zeigt:

- **Oben rechts** — **Bereit bis** gefolgt von einem Datum, bis zu dem alles heruntergeladen ist, oder **Lade herunter**, solange noch Dateien eingehen. Darunter steht **X von Y Dateien heruntergeladen** sowie ein Fortschrittsbalken
- **Unten links** — Der Name des gerade laufenden Inhalts (oder **Standard-Schleife**), **Element X von Y** und **als Nächstes:** der Titel und die Uhrzeit des kommenden Inhalts
- **Zuletzt geprüft** — Eine Zeile wie **Manifest #12 · zuletzt geprüft vor 3 Min.**, die zeigt, wann FreePlay zuletzt auf Änderungen im Zeitplan geprüft hat

Die Leiste enthält außerdem drei Schaltflächen:

- **Playlist anheften** — Den aktuellen Inhalt in einer Schleife weiter abspielen und den Kalender ignorieren. Wählen Sie **Anheften aufheben**, um zum Zeitplan zurückzukehren. Ein angehefteter Fernseher prüft außerdem nicht mehr die Uhr, heben Sie das Anheften daher auf, wenn Sie fertig sind
- **Inhalte durchsuchen** — Verlässt den geplanten Player und öffnet die Bibliothek Ihres ersten verbundenen Anbieters oder den Bildschirm **Inhalte-Anbieter**, falls keiner verbunden ist
- **Einstellungen** — FreePlay-Einstellungen öffnen, wo Sie [die Kopplung aufheben oder mit einem anderen Kalender koppeln](./pairing-a-screen.md#changing-or-unpairing-from-the-tv) können

Die Wiedergabe läuft hinter der Leiste weiter.

:::tip
Um nach dem Durchsuchen zum Zeitplan zurückzukehren, drücken Sie auf dem Bildschirm **Inhaltsanbieter** auf der Fernbedienung die Taste **Zurück**. Alternativ öffnen Sie die **Einstellungen**, wählen **Mit einem Kalender koppeln** und dann **Zurück zum Zeitplan**. Ein gekoppelter Fernseher kehrt außerdem immer dann zum geplanten Player zurück, wenn FreePlay wieder in den Vordergrund tritt, und öffnet sich immer direkt im geplanten Player.
:::

## Fernbedienung

| Taste der Fernbedienung | Aktion |
|---|---|
| **Auswahl** | Die Infoleiste öffnen |
| **Wiedergabe/Pause** | Pausieren oder fortsetzen. Solange pausiert ist, wird ein Play-Symbol angezeigt |
| **Rechtspfeil** | Nächste Folie oder nächstes Video |
| **Linkspfeil** | Vorherige Folie oder vorheriges Video |
| **Pfeil nach oben** | Die Folienübersicht öffnen, um zu jeder Folie zu springen |
| **Vorspulen** | 10 Sekunden in einem Video vorspringen |
| **Zurückspulen** | 10 Sekunden in einem Video zurückspringen |
| **Zurück** | Die Folienübersicht oder die Infoleiste schließen oder die Infoleiste öffnen |

Weiter und Zurück bleiben innerhalb des Inhalts, der gerade läuft. Sie springen nur dann vom letzten Element zum ersten, wenn der Zeitplan auf Schleife eingestellt ist. Vorspulen und Zurückspulen funktionieren nur während eines Videos. Auf einer Folie haben sie keine Wirkung.

### Zu einer Folie springen

Drücken Sie **Nach oben**, um die Folienübersicht zu öffnen. Sie zeigt jedes Element der aktuellen Playlist oder Lektion, wobei das gerade auf dem Bildschirm laufende mit **NOW PLAYING** markiert ist. Wechseln Sie zu dem gewünschten Element und drücken Sie **Auswahl**, um direkt dorthin zu springen, oder drücken Sie **Zurück**, um die Übersicht zu schließen. Elemente, deren Dateien noch nicht heruntergeladen sind, können nicht angesprungen werden. Das Element auf dem Bildschirm beginnt beim Schließen der Übersicht wieder von vorn.

## Vom Lehrer bestimmte Lektionen

Wenn ein Zeitplan auf **Vom Lehrer gesteuert** eingestellt ist, wechseln Bildfolien nicht von allein weiter. Die Lehrkraft geht mit dem **Rechtspfeil** vorwärts. Ein Video wird bis zum Ende abgespielt und dann mit dem nächsten Element fortgesetzt.

Eine vom Lehrer gesteuerte Lektion bleibt über ihr geplantes Ende hinaus auf dem Bildschirm, bis die Lehrkraft die letzte Folie erreicht und sie abgeschlossen ist. Danach wechselt der Bildschirm zum nächsten geplanten Inhalt. So wird verhindert, dass eine Klasse, die länger dauert, mitten in der Lektion abgeschnitten wird.

## Präsentation aus einem Browser {#presenting-from-a-browser}

Sie können den Kalender eines Bildschirms auch in einem Webbrowser abspielen. Öffnen Sie in FreePlay Admin den Bildschirm über die Seite **Bildschirme** und klicken Sie auf **Im Browser präsentieren**, oder klicken Sie in der Zeile des Bildschirms auf **Präsentieren**. Der Browser folgt dem Kalender dieses Bildschirms genauso wie der Fernseher: Er wechselt die Inhalte zu den geplanten Zeiten, wiederholt oder spielt einmal ab, wie es der Zeitplan vorsieht, und greift auf die Standard-Schleife der Gruppe zurück. Vom Lehrer gesteuerte Lektionen warten auf die Taste **→**, und die Leiste zeigt **Letzte Folie wird gehalten**, sobald die letzte erreicht ist.

Bewegen Sie die Maus, um die Steuerleiste einzublenden. Dort steht **Folgt dem Kalender von Lobby left · als Nächstes:** mit dem Namen und der Uhrzeit des nächsten Zeitplans, und das Element auf dem Bildschirm wird als **2 von 8 — Titel** benannt. Sie blendet sich nach einigen Sekunden wieder aus. Mit **Leertaste** pausieren Sie, mit **←** / **→** überspringen Sie, mit **F** wechseln Sie in den Vollbildmodus und mit **Esc** beenden Sie. Beim Streamen über das Internet lädt der Browser nicht im Voraus herunter wie der Fernseher, daher braucht er die ganze Zeit eine Verbindung.

## Verwandte Artikel

- **[Den Kalender planen](./scheduling-the-calendar.md)** — Festlegen, was abgespielt wird und was passiert, wenn eine Lektion früher endet
- **[Bildschirme und Gruppen verwalten](./managing-screens.md)** — Die Downloads jedes Bildschirms in FreePlay Admin prüfen
- **[Downloads und Speicher](../getting-started/downloads-and-storage.md)** — Wie FreePlay Platz schafft, wenn ein Fernseher voll ist
- **[Inhalte abspielen](../content-providers/playing-content.md)** — Player-Steuerung, wenn Sie Inhalte selbst abspielen
