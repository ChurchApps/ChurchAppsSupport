---
title: "Programme verwalten"
description: "Lehrplanprogramme im Lessons.church-Admin anlegen und bearbeiten: Bild, Live-Status, Slug, Beschreibungen, Info-Bereich, Trailer, Kategorien, Dateien, Statistiken und Cache."
---

# Programme verwalten

<div class="article-intro">

Programme sind die übergeordneten Container für Lehrpläne in Lessons.church. Ein Programm repräsentiert eine gesamte Lehrplanreihe -- zum Beispiel „Ark Kids" oder „Youth Foundations". Diese Anleitung behandelt das Erstellen, Bearbeiten und Organisieren von Programmen im Administrationsbereich.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Verfügen Sie über Administratorberechtigungen für Lessons.church (siehe [Administrationsübersicht](./index.md))
- Bereiten Sie einen Programmnamen, Beschreibungen und ein Vorschaubild im Format 16:9 vor

</div>

## Ein Programm erstellen

1. Öffnen Sie **Admin**. Die Seite **Program Management** öffnet sich auf **Programme**.
2. Klicken Sie im Seitenkopf auf **Add Program** (oder auf das Symbol **+** oben in der Spalte **Programme**).
3. Füllen Sie das Formular **Add Program** im rechten Bereich aus:
   - **Programmbild** -- Klicken Sie auf das Bildfeld, dann auf **Upload**, wählen Sie ein Bild, passen Sie den Zuschnitt im Format 16:9 an und klicken Sie auf **Update**. Das zugeschnittene Bild wird beim Speichern des Programms mit 1280x720 gespeichert.
   - **Live** -- **No** hält das Programm auf der öffentlichen Webseite verborgen, während Sie es aufbauen; wechseln Sie auf **Yes**, um es zu veröffentlichen.
   - **Program Name** -- Pflichtfeld. Der Anzeigename (z.B. „Ark Kids").
   - **URL-Slug** -- Eine URL-freundliche Kennung (z.B. „ark-kids“). Die Vorschau **Program URL** darunter zeigt die daraus entstehende Adresse. Verwendet ein anderes Programm bereits diesen Slug, wird eine Warnung mit dessen Namen angezeigt; ändern Sie den Slug oder klicken Sie erneut auf **Save**, um ihn beizubehalten.
   - **One-Line Description** -- Die Kurzzusammenfassung, die in Listen und auf dem Startseitenband angezeigt wird.
   - **Description** -- Die vollständige Beschreibung, die über den Studienreihen auf der Programmseite angezeigt wird. Markdown wird unterstützt.
   - **About Section** -- Informationen über den Anbieter. Sie erscheinen unter **About** in der Seitenleiste jeder Lektion des Programms.
   - **Video Embed URL** -- Eine Einbettungsadresse wie `https://www.youtube.com/embed/...` oder `https://player.vimeo.com/video/...`. Ist sie gesetzt, zeigt die Programmseite eine Schaltfläche **Watch Trailer**.
4. Klicken Sie auf **Speichern**.

Ihr neues Programm erscheint in der Spalte **Programme** und, sobald es live ist und live geschaltete Studienreihen und Lektionen enthält, auf der öffentlichen Webseite.

## Ein Programm bearbeiten

1. Klicken Sie in der Spalte **Programme** auf das Programm. Sein Formular **Edit Program** öffnet sich im Bereich.
2. Aktualisieren Sie beliebige Felder und klicken Sie auf **Speichern**, oder auf **Abbrechen**, um die Änderungen zu verwerfen.
3. Um das Programm zu entfernen, klicken Sie auf die Schaltfläche **Delete program** (Papierkorb) und bestätigen Sie. Ein Programm, das noch Studienreihen oder Dateien enthält, kann nicht entfernt werden; löschen Sie diese zuerst.

## Studienreihen innerhalb eines Programms organisieren

Ist ein Programm ausgewählt, listet die mittlere Spalte seine Studienreihen als Karten mit ihrer Anzahl an Lektionen auf. Klicken Sie auf **Add Study**, um eine anzulegen, oder klicken Sie auf eine Karte, um ihre Lektionen aufzuklappen und sie zu bearbeiten. Siehe [Studienreihen verwalten](./managing-studies.md) für Details.

## Studienkategorien

Hat Ihr Programm viele Studienreihen, gruppieren Sie sie in **Kategorien**, die als Reiter auf der öffentlichen Programmseite erscheinen. Klicken Sie im Kopf von **Edit Program** auf **Edit Categories**, um die Seite der Kategorien zu öffnen. Siehe [Studienkategorien](./study-categories.md).

## Dateien auf Programmebene

Klicken Sie im Bereich des Programms auf den Reiter **Files**, um Pakete, Ressourcen und externe Videos anzuhängen, die für das gesamte Programm gelten -- ein Umfangs- und Ablaufdokument, ein Handbuch für Freiwillige oder ein Countdown-Video, das jede Lektion abspielt. Jeder Venue im Programm kann sie verwenden. Siehe [Dateien und Medien verwalten](./managing-files.md).

## Statistiken

Klicken Sie auf das Symbol **View Stats** neben **Add Study**, um die Download-Statistiken des Programms zu öffnen. Siehe [Statistiken](./statistics.md).

## Cache leeren

Öffentliche Seiten werden bis zu einer Stunde zwischengespeichert. Das Speichern eines Programms leert den Cache automatisch; zeigt sich eine Änderung trotzdem nicht, klicken Sie im Seitenkopf auf **Clear Cache**. Eine Meldung bestätigt **Cache cleared**.

:::tip
Wählen Sie einen aussagekräftigen Programmnamen und schreiben Sie eine klare einzeilige Beschreibung. Dies ist das Erste, was Gemeinden beim Durchsuchen der Lehrplanbibliothek sehen, daher hilft eine gute Zusammenfassung bei der Entscheidung, ob das Programm für ihre Bedürfnisse geeignet ist.
:::

## Verwandte Artikel

- [Studienkategorien](./study-categories.md) -- Studienreihen in Reiter gruppieren
- [Studienreihen verwalten](./managing-studies.md) -- Studienreihen zum Programm hinzufügen
- [Dateien und Medien verwalten](./managing-files.md) -- Dateien auf Programmebene
