---
title: "Geplante Wiedergabe auf dem Fernseher"
description: "Ein gekoppelter FreePlay-Fernseher lädt die kommende Woche herunter und spielt nach der Uhr ab, auch offline. Behandelt das Info-Panel, die Fernbedienungstasten und das Anheften einer Playlist."
---

# Geplante Wiedergabe auf dem Fernseher

<div class="article-intro">

Sobald ein Fernseher mit einem Kalender gekoppelt ist, betreibt FreePlay ihn für Sie. Er lädt die kommende Woche herunter, wechselt die Inhalte zu den geplanten Zeiten und spielt aus dem eigenen Speicher weiter, falls das Internet ausfällt. Ein Lehrer oder Ehrenamtlicher kann mit der Fernbedienung des Fernsehers trotzdem pausieren, überspringen und springen.

</div>

## Schulungsvideo

<YouTube id="HZNTH9RD40I" title="Scheduled Playback on the TV" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Den Fernseher mit einem Kalender koppeln](./pairing-a-screen.md)
- [Etwas in den Kalender legen](./scheduling-the-calendar.md) oder eine Standard-Schleife für den Kalender des Bildschirms festlegen

</div>

## Was der Fernseher selbst tut

- **Öffnet direkt den Zeitplan** - Wenn ein gekoppelter Fernseher FreePlay startet, geht er direkt zum Zeitplan-Player
- **Lädt im Voraus** - FreePlay lädt jede Datei herunter, die für die nächsten 7 Tage geplant ist, dazu die Standard-Schleife, und spielt aus diesen Downloads ab. Die Standard-Schleife und die nächsten drei Tage kommen zuerst
- **Spielt nach der Uhr ab** - Zu jeder geplanten Startzeit wechselt der Bildschirm auf diesen Inhalt. Ist nichts geplant, spielt er die Standard-Schleife des Kalenders
- **Prüft auf Änderungen** - FreePlay prüft etwa alle 5 Minuten im FreePlay Admin auf Änderungen an Kalender, Playlist und Plan. Inhalte bei verbundenen Drittanbietern werden beim Start der App, beim Aufwachen, alle 15 Minuten während der Wiedergabe eines geplanten Anbieter-Ordners (etwa eines Dropbox-Ordners für Beschilderung), alle 4 Stunden im Leerlauf oder bei der Wiedergabe von Playlists/Plänen sowie auf Abruf über **Sync now** im FreePlay Admin aktualisiert. Neues wird heruntergeladen, und Dateien, die nicht mehr im Kalender stehen, werden gelöscht
- **Läuft weiter, wenn ein Anbieter nicht erreichbar ist** - Ist ein Inhaltsanbieter nicht erreichbar, spielt der Fernseher weiter die Dateien ab, die er für diesen Termin bereits hat. Wird eine Datei bei Lessons.church oder ChurchApps ersetzt, läuft die alte Kopie weiter, bis die neue heruntergeladen ist.
- **Überspringt, was noch nicht da ist** - Ein Element, dessen Datei noch nicht vollständig heruntergeladen ist, wird übersprungen, bis sie ankommt
- **Repariert fehlerhafte Dateien** - Lässt sich eine heruntergeladene Datei nicht abspielen, nimmt FreePlay sie aus der Rotation und lädt sie erneut herunter
- **Meldet zurück** - Nach jeder Prüfung teilt der Fernseher dem FreePlay Admin mit, was er gerade spielt, wie viel heruntergeladen ist und wie viel Speicher frei ist; das zeigt die Seite **Screens**

Ein Fernseher hört auf, Inhalte herunterzuladen, wenn weniger als etwa 300 MB Speicher frei sind. Siehe [Downloads und Speicher](../getting-started/downloads-and-storage.md).

Bevor die ersten Dateien ankommen, zeigt der Bildschirm **Loading schedule...** oder **Downloading X of Y files**. Ist nichts geplant und der Kalender hat keine Standard-Schleife, zeigt er **Nothing is scheduled right now. Add an event or a default loop to this calendar at freeplay.church.**

## Das Info-Panel

Drücken Sie auf der Fernbedienung **Back**, um das Info-Panel zu öffnen. Es schließt sich nach etwa 8 Sekunden von selbst, oder drücken Sie erneut **Back**, um es früher zu schließen. Das Panel zeigt:

- **Oben rechts** - **Ready through** gefolgt von einem Datum, bis zu dem alles heruntergeladen ist, oder **Downloading**, solange noch Dateien eintreffen. Darunter **N of M files downloaded** und ein Fortschrittsbalken
- **Unten links** - Der Name dessen, was gerade läuft (oder **Default loop**), **item X of Y** und **next:** der Titel und die Uhrzeit des nächsten Elements
- **Last checked** - Eine Zeile wie **Schedule checked 3 min ago**, die anzeigt, wann FreePlay zuletzt auf Änderungen am Zeitplan geprüft hat

Das Panel hat außerdem drei Schaltflächen:

- **Keep Playing This** - Lässt den aktuellen Inhalt in einer Schleife weiterlaufen und ignoriert den Kalender. Wählen Sie **Resume Schedule**, um zum Zeitplan zurückzukehren. Ein Fernseher, der auf einem Element festgehalten wird, prüft auch die Uhr nicht mehr; setzen Sie den Zeitplan daher fort, wenn Sie fertig sind
- **Browse Content** - Verlässt den Zeitplan-Player und öffnet die Bibliothek Ihres ersten verbundenen Anbieters oder den Bildschirm **Providers**, falls keiner verbunden ist
- **Settings** - Öffnet die FreePlay-Einstellungen, wo Sie [die Kopplung aufheben oder mit einem anderen Kalender koppeln](./pairing-a-screen.md#changing-or-unpairing-from-the-tv) können

Die Wiedergabe läuft hinter dem Panel weiter.

:::tip
Um nach dem Durchsuchen zum Zeitplan zurückzukehren, drücken Sie auf der Fernbedienung im Bildschirm **Providers** **Back**, oder öffnen Sie **Settings**, wählen Sie **Pair to a calendar** und dann **Back to schedule**. Ein gekoppelter Fernseher kehrt außerdem immer dann zum Zeitplan-Player zurück, wenn FreePlay wieder in den Vordergrund kommt, und er öffnet sich immer zum Zeitplan-Player.
:::

## Fernbedienung

| Fernbedienungstaste | Aktion |
|---|---|
| **Select** (Mitte/OK) | Pausieren oder fortsetzen, wie **Play/Pause** |
| **Play/Pause** (oder **Pause** / **Play**) | Pausieren oder fortsetzen (funktioniert sowohl mit kombinierten als auch mit getrennten Tasten Play/Pause auf Google-TV- und HDMI-CEC-Fernbedienungen). Während der Pause wird ein Play-Symbol angezeigt |
| **Rechtspfeil** | Nächste Folie oder nächstes Video |
| **Linkspfeil** | Vorherige Folie oder vorheriges Video |
| **Aufwärtspfeil** | Die Folienübersicht öffnen, um zu jeder Folie zu springen |
| **Fast Forward** | In einem Video 10 Sekunden vorspringen |
| **Rewind** | In einem Video 10 Sekunden zurückspringen |
| **Back** | Die Folienübersicht oder das Info-Panel schließen oder das Info-Panel öffnen |

Weiter und zurück bleiben innerhalb der Inhalte, die gerade laufen. Sie springen nur dann vom letzten zum ersten Element, wenn der Zeitplan auf Schleife eingestellt ist. Fast Forward und Rewind funktionieren nur bei einem Video. Bei einer Folie bewirken sie nichts.

### Zu einer Folie springen

Drücken Sie **Up**, um die Folienübersicht zu öffnen. Sie zeigt jedes Element der aktuellen Playlist oder Lektion, wobei das gerade auf dem Bildschirm laufende mit **NOW PLAYING** markiert ist. Wechseln Sie zu dem gewünschten Element und drücken Sie **Select**, um direkt dorthin zu springen, oder **Back**, um sie zu schließen. Elemente, deren Dateien noch nicht heruntergeladen sind, können nicht angesprungen werden. Das Element auf dem Bildschirm beginnt von vorn, wenn die Übersicht geschlossen wird.

Ist in den **Settings** die Option **Show Slide Titles** aktiviert, erscheint oben links ein kurzer Titel-Hinweis, sobald eine neue Folie oder ein neues Video geladen wird. Beim ersten Öffnen des Zeitplan-Players erscheint außerdem kurz unten auf dem Bildschirm eine Hinweiskarte **Scheduled Playback** zur Fernbedienung.

## Von Lehrenden getaktete Lektionen

Ist ein Zeitplan auf **Teacher paced** eingestellt, rücken Bildfolien nicht von selbst weiter. Die lehrende Person schaltet mit dem **Rechtspfeil** vor. Ein Video läuft bis zum Ende und geht dann zum nächsten Element über.

Eine vom Lehrenden getaktete Lektion bleibt über ihre geplante Endzeit hinaus auf dem Bildschirm, bis das letzte Video zu Ende ist — oder, wenn das letzte Element eine Bildfolie ist, bis die lehrende Person **Rechtspfeil** drückt, um sie abzuschließen. Danach geht der Bildschirm zum nächsten geplanten Inhalt über. So wird eine Klasse, die länger dauert, nicht mitten in der Lektion abgeschnitten.

## Aus einem Browser präsentieren {#presenting-from-a-browser}

Sie können den Kalender eines Bildschirms auch in einem Webbrowser abspielen. Öffnen Sie im FreePlay Admin den Bildschirm über die Seite **Screens** und klicken Sie auf **Present in browser**, oder klicken Sie in der Zeile des Bildschirms auf **Present**. Der Browser folgt dem Kalender dieses Bildschirms genauso wie der Fernseher: Er wechselt die Inhalte zu den geplanten Zeiten, läuft als Schleife oder einmal, je nach Zeitplan, und greift auf die Standard-Schleife des Kalenders zurück. Lektionen mit Lehrertakt warten auf die Taste **→** (oder die Schaltfläche Weiter), und die Leiste zeigt **Paused on last slide**, wenn die letzte Folie erreicht ist.

Bewegen Sie die Maus, um die Steuerleiste einzublenden. Sie zeigt **Following Lobby left's calendar · next:** mit dem Namen und der Uhrzeit des nächsten Zeitplans und benennt das Element auf dem Bildschirm als **2 of 8 — title**. Sie enthält anklickbare Schaltflächen für Zurück, Play/Pause, Weiter, Vollbild und Beenden und blendet sich nach einigen Sekunden wieder aus. Außerdem können Sie **Leertaste** zum Pausieren, **←** / **→** zum Überspringen, **F** für Vollbild und **Esc** zum Beenden verwenden. Beim Streamen über das Internet lädt der Browser nicht im Voraus herunter wie der Fernseher, daher braucht er die ganze Zeit eine Verbindung. Kann er ein Ereignis nicht laden, zeigt er **Can't connect to load this event. Trying again…** und versucht es alle 30 Sekunden erneut. Der Computer bleibt während der Präsentation wach. FreeShow-Inhalte werden nur auf einem Fernseher abgespielt.

## Verwandte Artikel

- **[Den Kalender planen](./scheduling-the-calendar.md)** - Festlegen, was abgespielt wird und was geschieht, wenn es früher endet
- **[Bildschirme verwalten](./managing-screens.md)** - Die Downloads jedes Bildschirms im FreePlay Admin prüfen
- **[Downloads und Speicher](../getting-started/downloads-and-storage.md)** - Wie FreePlay Speicherplatz freigibt, wenn ein Fernseher voll wird
- **[Inhalte abspielen](../content-providers/playing-content.md)** - Player-Steuerung, wenn Sie Inhalte selbst abspielen
