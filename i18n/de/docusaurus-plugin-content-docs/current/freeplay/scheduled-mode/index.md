---
title: "Geplanter Modus"
description: "Richten Sie FreePlay-Fernseher so ein, dass sie Playlists nach einem Kalender im FreePlay-Admin abspielen. Bildschirme starten und stoppen dann von selbst und laufen auch bei Wi-Fi-Ausfällen weiter."
---

# Geplanter Modus

<div class="article-intro">

Der geplante Modus lässt einen FreePlay-Fernseher selbstständig laufen. Sie bauen Playlists und legen sie im **FreePlay-Admin** unter [admin.freeplay.church](https://admin.freeplay.church) in den Kalender. Jeder Fernseher, der mit diesem Kalender gekoppelt ist, lädt die kommende Woche herunter und spielt, was geplant ist, nach der Uhrzeit ab, ohne dass jemand auf Start drückt. Da die Dateien bereits heruntergeladen sind, läuft die Wiedergabe auch weiter, wenn das WLAN ausfällt.

</div>

:::tip
Das FreePlay-Admin verwendet Ihre ChurchApps-Anmeldung, dieselbe, die Sie für B1 Admin nutzen. Es ist kein separates Konto nötig. Siehe [Im FreePlay-Admin zurechtfinden](./getting-around-freeplay-admin.md) zur Anmeldung und Navigation.
:::

## So greift alles ineinander

Das FreePlay-Admin hat vier Hauptseiten, die oben auf der Website aufgelistet sind:

- **[Bildschirme](./managing-screens.md)** - Die Fernseher, die Sie gekoppelt haben, und ihr Status
- **[Kalender](./scheduling-the-calendar.md)** - Was wann abgespielt wird. Jeder Kalender ist ein Wochenplan, meist für einen Ort wie die Lobby, und jeder Bildschirm, der mit ihm gekoppelt ist, spielt, was darin steht
- **[Playlists](./building-playlists.md)** - Schleifen aus Bildern und Videos, die Sie aus Ihren Inhaltsanbietern auswählen
- **[Anbieter](./building-playlists.md#connecting-providers)** - Die Inhaltsquellen, aus denen Ihre Playlists schöpfen. Sie verbinden jede einmal für die ganze Gemeinde

Wenn nichts geplant ist, spielen die Bildschirme eines Kalenders dessen **Standardschleife**. Hat der Kalender keine Standardschleife, bleiben die Bildschirme dunkel.

## Unterschied zum Planmodus

- **[Planmodus](../plan-mode/index.md)** folgt einem Dienstplantyp aus B1 Admin. Jemand drückt **Plan starten** auf dem Fernseher, und die Lektion läuft, sobald er das tut
- **Geplanter Modus** folgt einem Kalender. Inhalte starten und stoppen zu den Zeiten, die Sie festlegen. Das eignet sich gut für Lobby-Beschilderung, Ankündigungsschleifen und Klassenräume, in denen die Lektion laufen soll, bevor jemand hereinkommt

Ein Kalendereintrag kann trotzdem einen Dienstplan abspielen. Wählen Sie den Planttyp unter **Dienstpläne**, wenn Sie ein Ereignis hinzufügen, und der Bildschirm spielt den Plan der jeweiligen Woche aus B1 Admin ab. Dazu gehören auch GO! Curriculum-Lektionen, selbst solche, die Sie im Plan angepasst haben. Der Bildschirm verwendet die GO! Curriculum-Anmeldung, die dem Dienstbereich des Planttyps in B1 Admin zugeordnet ist, oder die GO! Curriculum-Verbindung der Gemeinde, falls der Dienstbereich keine hat.

## Erste Schritte {#getting-started}

Bis Sie jeden dieser Schritte erledigt haben, zeigt die Seite **Bildschirme** eine Checkliste **Erste Schritte** mit einem Link für jeden Schritt:

1. **Anbieter verbinden** - Verknüpfen Sie Dropbox, OneDrive, Lessons.church oder eine andere Quelle auf der Seite **Anbieter**
2. **Playlist erstellen** - Wählen Sie Bilder und Videos von einem Anbieter aus
3. **In den Kalender legen** - Fügen Sie einen Kalender hinzu und wählen Sie, was wann abgespielt wird, oder legen Sie seine Standardschleife fest
4. **Einen Bildschirm koppeln** - Geben Sie den vierstelligen Code ein, der auf dem Fernseher angezeigt wird, und wählen Sie seinen Kalender

Klicken Sie auf **Ausblenden**, um die Checkliste zu schließen.

:::tip
Drücken Sie **Strg+K** (**⌘K** auf einem Mac), drücken Sie **/** oder klicken Sie auf das Suchfeld in der Kopfzeile, um die Befehlspalette zu öffnen. Von dort aus können Sie zu jeder Seite springen oder eine Aktion starten, etwa **Bildschirm koppeln**, **Playlist hinzufügen**, **Kalenderereignis hinzufügen** oder **Kalender hinzufügen**. Siehe [Im FreePlay-Admin zurechtfinden](./getting-around-freeplay-admin.md#the-command-palette).
:::

## In diesem Bereich

- **[Im FreePlay-Admin zurechtfinden](./getting-around-freeplay-admin.md)** - Anmelden, die vier Seiten finden und die Befehlspalette verwenden
- **[Einen Bildschirm koppeln](./pairing-a-screen.md)** - Den Code auf dem Fernseher anzeigen und im FreePlay-Admin koppeln
- **[Bildschirme verwalten](./managing-screens.md)** - Status und Downloads prüfen und Bildschirme zwischen Kalendern verschieben
- **[Anbieter verbinden und Playlists erstellen](./building-playlists.md)** - Inhaltsquellen verknüpfen und Schleifen aus Bildern und Videos erstellen
- **[Den Kalender planen](./scheduling-the-calendar.md)** - Kalender hinzufügen, festlegen, was wann abgespielt wird, und was passiert, wenn es früh endet
- **[Geplante Wiedergabe auf dem Fernseher](./scheduled-playback.md)** - Was der Fernseher selbstständig tut und wie Sie die Fernbedienung während der Wiedergabe verwenden
