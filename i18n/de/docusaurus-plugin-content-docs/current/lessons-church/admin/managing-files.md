---
title: "Dateien und Medien verwalten"
description: "Laden Sie Videos, Folien und Druckvorlagen in ein Lessons.church-Programm, eine Studie oder eine Lektion hoch – mit Paketen, Ressourcen, Varianten, Assets und externen Vimeo-Videos."
---

# Dateien und Medien verwalten

<div class="article-intro">

Jedes Video, jede Foliensammlung und jede Druckvorlage, die eine Lektion verwendet, befindet sich im Reiter **Dateien** eines Programms, einer Studie oder einer Lektion. Dateien sind in Pakete (die ZIP-Datei, die eine Gemeinde herunterlädt), Ressourcen (ein logisches Element, etwa „Lektion 1 Video“) sowie Varianten und Assets gegliedert, die die eigentlichen Dateien enthalten. Diese Anleitung erklärt den Aufbau und zeigt, wie Sie auf jeder Ebene hochladen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen Administratorrechte für Lessons.church (siehe die [Übersicht zur Administration](./index.md))
- Halten Sie die Dateien bereit: MP4 oder WebM für Videos, JPEG oder PNG für Folien, PDF für Druckvorlagen

</div>

## Den Reiter Dateien öffnen

1. Wählen Sie unter **Admin** in der linken Spalte ein Programm aus. Um auf Studien- oder Lektionsebene zu arbeiten, klicken Sie auf die Studienkarte bzw. die Zeile der Lektion.
2. Klicken Sie im rechten Bereich auf den Reiter **Dateien**. Die Überschrift zeigt den Namen des Elements, gefolgt von **Dateien** (zum Beispiel „Dateien Lektion 1“).

Dateien, die auf Programmebene angehängt sind, stehen jeder Lektion im Programm zur Verfügung; Dateien auf Studienebene jeder Lektion in der Studie. Hängen Sie eine Datei auf der niedrigsten Ebene an, die sinnvoll ist.

## So sind Dateien gegliedert

- **Paket** -- Eine benannte Gruppe von Ressourcen, zum Beispiel „Medien Lektion 1“ oder „Druckvorlagen“. Lessons.church erstellt für jedes Paket eine ZIP-Datei, und genau diese ZIP-Datei erscheint in der Liste **Downloads** des Veranstaltungsorts auf der Lektionsseite.
- **Ressource** -- Ein Element innerhalb eines Pakets, etwa „Countdown-Video“ oder „Folien zum Memorievers“. Die Aktionen **Abspielen** und **Herunterladen** verweisen auf Ressourcen.
- **Variante** -- Eine herunterladbare Version einer Ressource, etwa die MP4 in voller Auflösung oder das PDF. Varianten werden zum Download angeboten und vom Player verwendet, wenn keine Assets vorhanden sind.
- **Asset** -- Eine einzelne Folie oder ein einzelner Clip, der nur vom Player verwendet wird. Eine Ressource mit mehreren Bild-Assets wird im [Präsentationsmodus](../presenting/presenter-mode.md) als Diashow abgespielt; eine Aktion **Abspielen** kann ein einzelnes Asset oder **Alle** ansprechen.
- **Externes Video** -- Ein Vimeo-Video, das über seine ID verknüpft wird, statt hochgeladen zu werden. Lessons.church streamt es und hält die Download-Links aktuell.

## Ein Paket hinzufügen

1. Klicken Sie im Kopfbereich von Dateien auf das Symbol **+** (**Paket oder externes Video hinzufügen**) und wählen Sie **Paket hinzufügen**.
2. Geben Sie einen **Paketnamen** ein und klicken Sie auf **Speichern**.

Das Paket erscheint unter **Pakete** mit einer Statuszeile: **Noch keine ZIP-Datei**, solange es keine Dateien enthält, **Neuerstellung eingereiht**, während die ZIP-Datei erzeugt wird, und **ZIP-Datei bereit** mit dem Zeitpunkt der Erstellung, der Größe und einem Link **Herunterladen**, sobald sie fertig ist.

## Eine Ressource hinzufügen

1. Klappen Sie ein Paket auf und klicken Sie auf dessen Symbol **Ressource hinzufügen** (+).
2. Wählen Sie das **Paket** (eine Ressource können Sie auf dieser oder einer höheren Ebene in ein anderes Paket verschieben), geben Sie einen **Ressourcennamen** ein und setzen Sie **Endlosvideo** nur bei Hintergrundschleifen auf **Ja**, die sich wiederholen sollen, bis die leitende Person weiterschaltet.
3. Klicken Sie auf **Speichern**. Die Ressource erscheint innerhalb des Pakets.

## Varianten und Assets hinzufügen

Klappen Sie eine Ressource auf und klicken Sie auf deren Symbol **Variante oder Asset hinzufügen** (+). Das Menü bietet:

- **Variante hinzufügen (für Download/Player)** -- Öffnet **Variante bearbeiten**. Geben Sie einen **Variantennamen** ein (zum Beispiel „PDF“ oder „1080p“), setzen Sie **Versteckt** auf **Ja**, wenn die Datei vom Player verwendet, aber nicht zum Download aufgelistet werden soll, klicken Sie auf **Datei auswählen**, wählen Sie die Datei und klicken Sie auf **Speichern**. Der Fortschrittsbalken des Uploads läuft, danach wird die Variante gespeichert.
- **Asset hinzufügen (nur für den Player)** -- Öffnet **Asset bearbeiten**. Geben Sie die **Reihenfolge** und den **Asset-Namen** ein, wählen Sie die Datei und speichern Sie. Das Formular öffnet sich erneut, damit Sie die nächste Folie hinzufügen können; klicken Sie danach auf **Abbrechen**.
- **Assets als Massenimport hinzufügen** -- Öffnet **Assets massenhaft hinzufügen**. Klicken Sie auf **Dateien auswählen**, wählen Sie viele Bilder auf einmal aus und klicken Sie auf **Speichern**. Jede Datei wird zu einem Asset, das nach ihrem Dateinamen benannt ist und hinter die vorhandenen Assets nummeriert wird.

Klicken Sie auf den Namen einer Variante oder eines Assets, um es umzubenennen, seine Datei zu ersetzen oder es zu löschen.

:::tip
Exportieren Sie für eine Foliensammlung die Folien als nummerierte JPEG-Dateien und verwenden Sie **Assets als Massenimport hinzufügen**. Lessons.church sortiert sie nach der Reihenfolge, die Sie gewählt haben; benennen Sie sie daher vor dem Hochladen 01, 02, 03.
:::

## Ein externes Video hinzufügen

1. Klicken Sie im Kopfbereich von Dateien auf das Symbol **+** und wählen Sie **Externes Video hinzufügen (Beta)**.
2. Geben Sie einen **Videonamen** ein, belassen Sie **Anbieter** auf **Vimeo**, fügen Sie die **Video-ID** von Vimeo ein (die Zahl in der URL des Videos) und setzen Sie **Endlosvideo**, wenn es sich wiederholen soll.
3. Klicken Sie auf **Speichern**. Das Video erscheint unter **Externe Videos** und kann als **Ressource** für Aktionen **Abspielen** gewählt werden; dabei wird es von Vimeo gestreamt.

## Eine ZIP-Datei neu erstellen

Die ZIP-Datei eines Pakets wird im Hintergrund neu erstellt, wenn sich seine Dateien ändern. Meldet eine Gemeinde einen veralteten Download, klicken Sie auf das Symbol **ZIP-Datei neu erstellen** (Aktualisieren) des Pakets. Eine Meldung bestätigt, dass die Neuerstellung eingereiht wurde; sie ist meist in wenigen Minuten abgeschlossen.

## Löschen

Öffnen Sie ein Paket, eine Ressource, eine Variante oder ein Asset und verwenden Sie dessen Löschschaltfläche. Beim Löschen eines Pakets oder einer Ressource wird alles darin entfernt; daher warnt die Bestätigung, bevor es weitergeht.

## Verwandte Artikel

- [Inhalte von Veranstaltungsorten aufbauen](./sections-roles-actions.md) -- Aktionen **Abspielen** und **Herunterladen** auf diese Ressourcen ausrichten
- [Downloads und Materialien](../presenting/downloads.md) -- Wie Gemeinden die von Ihnen veröffentlichten Pakete sehen
- [Add-ons verwalten](./managing-add-ons.md) -- Medien, die allen Programmen gemeinsam zur Verfügung stehen
