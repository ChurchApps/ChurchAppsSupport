---
title: "Geplanter Modus"
description: "FreePlay-TVs nach Kalender Playlists abspielen lassen: Bildschirme starten und stoppen selbstständig und laufen auch bei WLAN-Abbrüchen weiter."
---

# Geplanter Modus

<div class="article-intro">

Mit dem geplanten Modus kann ein FreePlay-TV selbstständig laufen. Sie erstellen Playlists und legen sie in **FreePlay Admin** unter [admin.freeplay.church](https://admin.freeplay.church) in einen Kalender. Jeder TV, der mit diesem Kalender gekoppelt ist, lädt die kommende Woche herunter und spielt zur geplanten Uhrzeit ab, was dafür vorgesehen ist – ohne dass jemand auf Start drückt. Da die Dateien bereits heruntergeladen sind, läuft die Wiedergabe auch dann weiter, wenn das WLAN ausfällt.

</div>

:::tip
FreePlay Admin verwendet Ihren ChurchApps-Login, denselben, den Sie auch für B1 Admin nutzen. Es muss kein separates Konto angelegt werden. Wie Sie sich anmelden und sich zurechtfinden, erfahren Sie unter [FreePlay Admin im Überblick](./getting-around-freeplay-admin.md).
:::

## So greift alles ineinander

FreePlay Admin hat vier Hauptseiten, die oben auf der Website aufgelistet sind:

- **[Bildschirme](./managing-screens.md)** – Die TVs, die Sie gekoppelt haben, ihr Status und die **Bildschirmgruppen**, zu denen sie gehören. Bildschirme in einer Gruppe teilen sich einen Kalender und eine Standard-Schleife
- **[Playlists](./building-playlists.md)** – Schleifen aus Bildern und Videos, die Sie aus Ihren Inhaltsanbietern auswählen
- **[Kalender](./scheduling-the-calendar.md)** – Was jede Bildschirmgruppe wann abspielt
- **[Anbieter](./building-playlists.md#connecting-providers)** – Die Inhaltsquellen, aus denen Ihre Playlists schöpfen. Sie verbinden jeden Anbieter einmal für die gesamte Gemeinde

Wenn nichts geplant ist, spielen die Bildschirme einer Gruppe ihre **Standard-Schleife** ab. Hat die Gruppe keine Standard-Schleife, bleiben die Bildschirme dunkel.

## Unterschied zum Planmodus

- **[Planmodus](../plan-mode/index.md)** folgt einem Gottesdienstplantyp aus B1 Admin. Jemand drückt auf dem TV auf **Start Plan**, und die Lektion beginnt, sobald diese Person es tut
- **Geplanter Modus** folgt einem Kalender. Inhalte beginnen und enden zu den von Ihnen festgelegten Zeiten, daher eignet er sich gut für Eingangsbereich-Beschilderung, Ansage-Schleifen und Klassenräume, in denen die Lektion schon laufen soll, bevor jemand hereinkommt

Ein Kalendereintrag kann trotzdem einen Gottesdienstplan abspielen. Wählen Sie beim Hinzufügen eines Termins unter **Service plans** den Plantyp aus, und der Bildschirm spielt den Plan ab, der in B1 Admin in dieser Woche aktuell ist. Dazu gehören auch GO! Curriculum-Lektionen, selbst wenn Sie sie im Plan angepasst haben. Der Bildschirm verwendet den GO! Curriculum-Login, der dem Dienstbereich des Plantyps in B1 Admin zugeordnet ist, oder die GO! Curriculum-Verbindung der Gemeinde, falls der Dienstbereich keine hat.

## Erste Schritte {#getting-started}

Solange Sie keinen dieser Schritte abgeschlossen haben, zeigt die Seite **Bildschirme** eine Checkliste **Get started** mit einem Link für jeden Schritt:

1. **Anbieter verbinden** – Verknüpfen Sie Dropbox, OneDrive, Lessons.church oder eine andere Quelle auf der Seite **Anbieter**
2. **Playlist erstellen** – Wählen Sie Bilder und Videos von einem Anbieter aus
3. **In den Kalender eintragen** – Legen Sie fest, was wann gespielt wird, oder setzen Sie eine Standard-Schleife für die Gruppe
4. **Bildschirm koppeln** – Geben Sie den vierstelligen Code ein, der auf dem TV angezeigt wird

Klicken Sie auf **Hide**, um die Checkliste auszublenden.

:::tip
Drücken Sie **Strg+K** (**⌘K** auf dem Mac), drücken Sie **/**, oder klicken Sie auf das Suchfeld in der Kopfzeile, um die Befehlspalette zu öffnen. Von dort aus können Sie zu jeder Seite springen oder eine Aktion starten, etwa **Pair screen**, **Add playlist** oder **Add schedule**. Siehe [FreePlay Admin im Überblick](./getting-around-freeplay-admin.md#the-command-palette).
:::

## In diesem Bereich

- **[FreePlay Admin im Überblick](./getting-around-freeplay-admin.md)** – Anmelden, die vier Seiten finden und die Befehlspalette nutzen
- **[Bildschirm koppeln](./pairing-a-screen.md)** – Den Code auf dem TV anzeigen und in FreePlay Admin koppeln
- **[Bildschirme und Gruppen verwalten](./managing-screens.md)** – Status und Downloads prüfen sowie Bildschirme in Gruppen organisieren
- **[Anbieter verbinden und Playlists erstellen](./building-playlists.md)** – Inhaltsquellen verknüpfen und Schleifen aus Bildern und Videos aufbauen
- **[Den Kalender planen](./scheduling-the-calendar.md)** – Festlegen, was wann läuft und was passiert, wenn ein Inhalt früher endet
- **[Geplante Wiedergabe auf dem TV](./scheduled-playback.md)** – Was der TV selbstständig tut und wie Sie die Fernbedienung während der Wiedergabe verwenden
