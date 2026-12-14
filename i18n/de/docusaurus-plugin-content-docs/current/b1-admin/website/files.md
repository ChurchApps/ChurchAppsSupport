---
title: "Dateien"
description: "Laden Sie Bilder und Dokumente für die Website Ihrer Gemeinde in B1 Admin hoch, durchsuchen und verwalten Sie sie, und verbinden Sie bei Bedarf externen Speicher für mehr Platz."
---

# Dateien

<div class="article-intro">

Die Seite Dateien ist die zentrale Ablage für alle Medien und Dokumente, die auf der Website Ihrer Gemeinde verwendet werden. Von hier aus laden Sie jedes Bild, Dokument und jede Mediendatei hoch, die Ihre Website benötigt, durchsuchen und verwalten sie.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Schließen Sie die [Ersteinrichtung](./initial-setup.md) für Ihre Website ab
- Optimieren Sie Bilder vor dem Hochladen, damit Seiten schneller laden
- Bereiten Sie Ihre Dateien in gängigen Webformaten vor (PNG, JPG, PDF usw.)

</div>

## Dateien hochladen {#uploading-files}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Website** auf und klicken Sie auf **Dateien**.
2. Klicken Sie oben auf der Seite auf **Dateien hochladen** oder im Bereich **Dateien hochladen** rechts auf **Datei auswählen** und wählen Sie eine oder mehrere Dateien von Ihrem Computer.
3. Die Dateien werden hochgeladen, sobald Sie sie auswählen, eine nach der anderen (ein Fortschrittsbalken zeigt die gerade gesendete Datei), und erscheinen in der Dateitabelle. Schlägt eine fehl, etwa weil der Speicher voll ist, bricht der Upload dort mit dem Namen der Datei und dem Grund ab; bereits gesendete Dateien bleiben in der Tabelle, und die übrigen bleiben aufgelistet, damit Sie es erneut versuchen können. Eine einzelne Datei darf bis zu 25 MB groß sein; eine größere wird mit einem Upload-Fehler abgelehnt.

Der Bereich Dateien hochladen zeigt außerdem, wie viel Speicher Sie belegen. 100 MB sind kostenlos enthalten; ist dieser Platz voll, sind die Upload-Schaltflächen ausgeblendet, bis Sie Dateien löschen oder mehr Speicher hinzufügen. Um mehr Platz zu bekommen, verbinden Sie unter **Einstellungen** im Abschnitt **Dateispeicher** Ihr eigenes Google Drive, Dropbox oder einen S3-kompatiblen Bucket. Dateien landen dann in Ihrem verbundenen Konto, und der Bereich zeigt **In Ihrem verbundenen Konto gespeichert**.

:::tip
Optimieren Sie Bilder für beste Ergebnisse vor dem Hochladen. Kleinere Dateigrößen sorgen dafür, dass Ihre Website für Besucher schneller lädt. Werkzeuge wie TinyPNG oder Squoosh können Bilder ohne deutlichen Qualitätsverlust komprimieren.
:::

## Dateien durchsuchen {#browsing-files}

Die Dateitabelle listet jede hochgeladene Datei mit ihrem **Namen** und ihrer **Größe** auf. Klicken Sie auf den Namen einer Datei, um sie in einem neuen Tab zu öffnen. Vergeben Sie vor dem Hochladen klare, aussagekräftige Dateinamen, damit Ihr Team sie schnell findet.

## Dateien auf Ihrer Website verwenden {#using-files-on-your-website}

1. Suchen Sie die Datei in der Dateitabelle.
2. Klicken Sie auf **Link kopieren**, um die URL der Datei zu kopieren (die Schaltfläche wechselt zu **Link kopiert**). Sie können diese URL in Bildelemente, Download-Links oder überall dort einfügen, wo eine Datei-URL akzeptiert wird.
3. Hier hochgeladene Dateien stehen auf allen Seiten und in allen Inhaltsblöcken Ihrer Website zur Verfügung.

:::info
Beim Erstellen von Seiten unter [Seiten verwalten](./managing-pages.md) können Sie jede hier hochgeladene Datei über ihre URL referenzieren. So bleiben alle Ihre Medien an einem zentralen Ort geordnet.
:::

## Dateien löschen {#deleting-files}

1. Suchen Sie die Datei, die Sie entfernen möchten, in der Dateitabelle.
2. Klicken Sie daneben auf **Löschen** und bestätigen Sie, um sie dauerhaft aus Ihrer Bibliothek zu entfernen.
3. Vergewissern Sie sich vor dem Löschen, dass die Datei auf keiner Seite mehr verwendet wird, da sonst alle Links oder Bilder, die darauf verweisen, nicht mehr funktionieren.

:::warning
Gelöschte Dateien lassen sich nicht wiederherstellen. Prüfen Sie genau, ob eine Datei auf keiner Seite mehr verwendet wird, bevor Sie sie entfernen.
:::

## Nächste Schritte {#next-steps}

- [Seiten verwalten](./managing-pages.md) -- Hochgeladene Dateien auf Website-Seiten einfügen
- [Erscheinungsbild](./appearance.md) -- Das visuelle Design Ihrer Website anpassen
