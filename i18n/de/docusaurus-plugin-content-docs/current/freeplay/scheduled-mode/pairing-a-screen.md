---
title: "Einen Bildschirm koppeln"
description: "Koppeln Sie einen FreePlay-Fernseher in FreePlay Admin mit einem Kalender, indem Sie den vierstelligen Code auf dem Fernseher eingeben. So spielt er geplante Inhalte selbstständig ab."
---

# Einen Bildschirm koppeln

<div class="article-intro">

Um einen Fernseher an einen Kalender zu binden, koppeln Sie ihn mit **FreePlay Admin**. Der Fernseher zeigt einen vierstelligen Code. Sie geben diesen Code unter [admin.freeplay.church](https://admin.freeplay.church) ein und wählen den Kalender aus, dem der Fernseher folgen soll. Das müssen Sie nur einmal pro Fernseher tun.

</div>

## Schulungsvideo

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren und starten Sie FreePlay auf dem Fernseher. Siehe [Erste Schritte](../getting-started/index.md)
- Sie benötigen eine ChurchApps-Anmeldung für Ihre Gemeinde, um sich bei FreePlay Admin anzumelden
- Optional: Erstellen Sie zuerst eine [Playlist](./building-playlists.md) und [planen Sie sie](./scheduling-the-calendar.md), damit der Fernseher sofort etwas abspielen kann

</div>

## Den Code auf dem Fernseher anzeigen

1. Öffnen Sie auf dem Fernseher unten in der Seitenleiste **Einstellungen**.
2. Wählen Sie **Mit einem Kalender koppeln**. Die Zeile zeigt **Nicht gekoppelt**, solange der Fernseher noch nicht gekoppelt ist.
3. Der Bildschirm **Diesen Bildschirm mit einem Kalender koppeln** zeigt einen QR-Code und einen vierstelligen Kopplungscode mit der Meldung **Mit Ihrem Telefon scannen oder auf freeplay.church/pair gehen und diesen Code eingeben**.
4. Unter dem Code blinkt **Warte auf Bestätigung**, solange FreePlay darauf wartet, dass Sie die Kopplung abschließen.

Der Code ist 15 Minuten gültig. Ein Countdown darunter zeigt die verbleibende Zeit. Ist die Zeit abgelaufen, zeigt FreePlay automatisch einen neuen Code an. Sie können auch **Neuen Code erzeugen** wählen, um einen frischen Code zu bekommen, oder **Abbrechen**, um zu den Einstellungen zurückzukehren.

## Kopplung in FreePlay Admin

1. Scannen Sie den QR-Code mit Ihrem Telefon oder gehen Sie auf einem beliebigen Computer oder Telefon auf **freeplay.church/pair**. Melden Sie sich an, falls Sie dazu aufgefordert werden. FreePlay Admin öffnet das Formular **Bildschirm koppeln** mit bereits eingetragenem Code.
   - Sie können das Formular auch selbst öffnen. Gehen Sie in FreePlay Admin zu **Bildschirme** und klicken Sie auf **Bildschirm koppeln**.
2. Prüfen Sie den **Kopplungscode**. Es sind die vier Buchstaben auf dem Fernseher.
3. Geben Sie ein **Label** ein, damit Sie diesen Fernseher von anderen unterscheiden können, zum Beispiel „Foyer links“. Das ist optional.
4. Wählen Sie unter **Kalender** den Kalender, dem dieser Fernseher folgen soll. Mehrere Bildschirme können denselben Kalender nutzen. Um einen neuen anzulegen, wählen Sie **＋ Neuer Kalender…** und geben einen **Namen des neuen Kalenders** ein. Haben Sie das Formular über **Bildschirm koppeln** bei einem Kalender geöffnet, ist dieser Kalender bereits ausgewählt.
5. Lassen Sie unter **Modus** **Geplant** ausgewählt. Der Fernseher spielt dann seinen Kalender selbstständig ab.
6. Klicken Sie auf **Koppeln**.

Der Fernseher zeigt **Verbunden!** und danach **Dein Zeitplan wird geladen...**. Er lädt das Geplante herunter und beginnt mit der Wiedergabe. Siehe [Geplante Wiedergabe auf dem Fernseher](./scheduled-playback.md).

:::info
Meldet FreePlay Admin **Dieser Code passt zu keinem Fernseher**, prüfen Sie den Code auf dem Bildschirm. Ist er abgelaufen, verwenden Sie den neuen Code, den der Fernseher jetzt anzeigt.
:::

### Geplant oder manuell

Der Eintrag **Modus** hat zwei Optionen:

- **Geplant** -- Spielt seinen Kalender selbstständig ab. Niemand muss auf Start drücken.
- **Manuell** -- Jemand durchsucht Inhalte und spielt sie mit der Fernbedienung des Fernsehers ab, statt einem Kalender zu folgen. Ein manueller Bildschirm erscheint weiterhin in Ihrer Liste **Bildschirme** (mit ausgeschaltetem Feld **Kalender**). Auf dem Fernseher öffnet er Ihre verbundene Inhaltsbibliothek des Anbieters (oder die Seite **Anbieter**) statt des geplanten Players. Wenn Sie einen geplanten Bildschirm unter **Bearbeiten** auf **Manuell** umstellen, wird er aus dem Kalender genommen, ohne seine Kopplung mit Ihrer Gemeinde zu lösen.

Den Modus eines Bildschirms können Sie später unter **Bearbeiten** auf der Seite [Bildschirme](./managing-screens.md) ändern.

## An einen Dienstplan statt an einen Kalender koppeln

Der Code auf dem Bildschirm **Diesen Bildschirm mit einem Kalender koppeln** funktioniert auch in B1 Admin. Wenn Sie ihn dort eingeben und unter **Pläne anzeigen für** eine Planart wählen, folgt der Fernseher dieser Planart im [Planmodus](../plan-mode/index.md) statt einem Kalender. Siehe [Ihr Gerät koppeln](../plan-mode/device-pairing.md).

## Am Fernseher ändern oder die Kopplung lösen {#changing-or-unpairing-from-the-tv}

Sobald der Fernseher gekoppelt ist, zeigt die Zeile **Mit einem Kalender koppeln** unter **Einstellungen** den Namen des Kalenders, dem er folgt. Tippen Sie auf die Zeile, um das Dialogfeld **Dieser Bildschirm folgt** zu öffnen (zum Beispiel **Dieser Bildschirm folgt Foyer**). Es hat drei Optionen:

- **Zurück zum Zeitplan** -- Schließt das Dialogfeld und kehrt zum geplanten Player zurück. An der Kopplung ändert sich nichts.
- **Kopplung lösen** -- Beendet das Folgen eines Zeitplans. FreePlay öffnet die Seite **Anbieter**.
- **Mit einem anderen Kalender koppeln** -- Löst die Kopplung und zeigt einen neuen Kopplungscode, damit Sie den Fernseher erneut koppeln können.

:::warning
Beim Lösen der Kopplung werden die Dateien entfernt, die FreePlay für diesen Kalender heruntergeladen hat.
:::

## Kopplung in FreePlay Admin lösen

1. Gehen Sie zu **Bildschirme** und klicken Sie auf die Bezeichnung des Bildschirms.
2. Klicken Sie auf **Mehr** und dann auf **Kopplung lösen**.
3. Klicken Sie zur Bestätigung noch einmal auf **Kopplung lösen**.

Der Fernseher zeigt danach wieder einen Kopplungscode. Koppeln Sie ihn erneut, wann immer Sie ihn wieder nutzen möchten.

## Verwandte Artikel

- **[Bildschirme verwalten](./managing-screens.md)** -- einen Bildschirm umbenennen, in einen anderen Kalender verschieben oder seine Downloads prüfen
- **[Den Kalender planen](./scheduling-the-calendar.md)** -- festlegen, was die Bildschirme des Kalenders abspielen
- **[Einen Kopplungsmodus wählen](../getting-started/pairing-modes.md)** -- den Geplanten Modus mit dem Planmodus und dem eigenen Durchsuchen von Anbietern vergleichen
