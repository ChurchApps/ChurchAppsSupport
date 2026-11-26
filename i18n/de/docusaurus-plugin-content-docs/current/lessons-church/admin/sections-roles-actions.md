---
title: "Venue-Inhalte aufbauen"
description: "Fügen Sie einem Lessons.church-Venue Abschnitte, Rollen und Aktionen vom Typ Sagen, Tun, Spielen, Herunterladen, Notiz oder Zusatzmodul hinzu, kopieren Sie Abschnitte zwischen Venues und hängen Sie Medien an Aktionen zum Spielen an."
---

# Venue-Inhalte aufbauen

<div class="article-intro">

Ein Venue ist eine Version einer Lektion für eine Altersgruppe, und ihr Inhalt ist ein Baum aus Abschnitten, Rollen und Aktionen. Auf dieser Seite schreiben Sie die eigentliche Lektion: was die Leitung sagt, was die Kinder tun und welches Video abgespielt wird. Sie öffnet sich über den Reiter **Venues** einer Lektion in der **Programmverwaltung**.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Legen Sie die Lektion an](./managing-lessons.md) und fügen Sie ihr mindestens ein Venue hinzu
- Laden Sie zuerst alle Videos, Folien oder Druckvorlagen hoch, die die Lektion verwendet, unter dem Reiter **Dateien**, damit Sie sie beim Hinzufügen von Aktionen zum Spielen auswählen können (siehe [Dateien und Medien verwalten](./managing-files.md))

</div>

## Die Seite des Venues öffnen

1. Wählen Sie unter **Admin** das Programm, klicken Sie auf die Studie und dann auf die Lektion, um deren Detailbereich zu öffnen.
2. Klicken Sie auf den Reiter **Venues** und dann auf den Namen des Venues.
3. Der Seitentitel zeigt die Lektion und das Venue (zum Beispiel „Lektion 1: Grundschule“). Das Feld **Aufbau der Lektion** listet die Abschnitte auf; ihre Rollen sind darunter eingerückt, und die Aktionen jeder Rolle stehen wiederum darunter.

Klicken Sie auf einen Abschnitt, eine Rolle oder eine Aktion, um deren Bearbeitungsformular über dem Baum zu öffnen.

## Wie die Teile zusammenpassen

- **Abschnitt** -- Ein Block der Unterrichtszeit, etwa „Begrüßung“, „Lobpreis“, „Bibelgeschichte“ oder „Kleingruppe“. Abschnitte erscheinen als Karten auf der Lektionsseite und als Reiter in der B1-App.
- **Rolle** -- Wer innerhalb eines Abschnitts handelt, etwa „Leitung“, „Gastgeber“ oder „Leitung der Kleingruppe“. Rollen fassen die Aktionen darunter zusammen und bestimmen deren Reihenfolge. Rollennamen werden auf der öffentlichen Lektionsseite und in der B1-App nicht angezeigt; Gemeinden sehen sie auf der Seite **Lektion anpassen**, wo sie alle Aktionen einer Rolle auf einmal entfernen können. Formulieren Sie die ersten Worte einer Aktion vom Typ Sagen oder Tun so, dass klar ist, wer handelt, wenn das wichtig ist.
- **Aktion** -- Eine einzelne Anweisung. Ihr **Aktionstyp** legt fest, wie sie angezeigt wird und ob sie Medien enthält.

Jede Ebene hat eine Nummer **Reihenfolge**. Niedrigere Nummern kommen zuerst. Neue Elemente erhalten automatisch die nächste Nummer.

## Einen Abschnitt hinzufügen

1. Klicken Sie in der Kopfzeile der Seite auf die Schaltfläche **+** und wählen Sie **Neuen Abschnitt erstellen**.
2. Füllen Sie das Formular **Abschnitt erstellen** aus:
   - **Reihenfolge** -- Position unter den Abschnitten des Venues.
   - **Name des Abschnitts** -- Pflichtfeld. Halten Sie ihn kurz; er wird auf Telefonen zur Bezeichnung eines Reiters.
   - **Benötigte Materialien** -- Optional. Wird unter dem Namen des Abschnitts als **Materialien:** angezeigt, damit Ehrenamtliche die Hilfsmittel zusammensuchen können.
3. Klicken Sie auf **Speichern**. Für den neuen Abschnitt öffnet sich sofort ein Formular **Rolle erstellen**.

Um einen Abschnitt später zu bearbeiten, klicken Sie auf seinen Namen im Baum. Das Bearbeitungsformular hat dieselben Felder sowie eine Schaltfläche zum Löschen (Papierkorb).

## Einen Abschnitt aus einem anderen Venue kopieren

Braucht das Venue für Vorschulkinder denselben Block „Lobpreis“ wie das Venue für Grundschulkinder, kopieren Sie ihn, statt ihn neu zu tippen.

1. Klicken Sie in der Kopfzeile auf die Schaltfläche **+** und wählen Sie **Vorhandenen Abschnitt kopieren**.
2. Wählen Sie unter **Abschnitt kopieren von** das Quell-**Venue** (ein anderes Venue dieser Lektion) und den zu kopierenden **Abschnitt**.
3. Klicken Sie auf **Abschnitt kopieren**. Der Abschnitt, seine Rollen und seine Aktionen werden in dieses Venue kopiert.

## Eine Rolle hinzufügen

1. Klicken Sie in der Zeile eines Abschnitts auf das Symbol **Rolle hinzufügen** (+) oder speichern Sie einen neuen Abschnitt.
2. Geben Sie die **Reihenfolge** und den **Rollennamen** ein (zum Beispiel „Leitung“).
3. Klicken Sie auf **Speichern**. Für die neue Rolle öffnet sich ein Formular **Aktion erstellen**.

Rollen gehören jeweils zu einem Abschnitt. Hat eine Lektion in jedem Abschnitt eine „Leitung“, gibt es in jedem Abschnitt eine eigene Rolle Leitung.

## Aktionen hinzufügen

1. Klicken Sie in der Zeile einer Rolle auf das Symbol **Aktion hinzufügen** (+).
2. Wählen Sie den **Aktionstyp**:

   | Typ | Was Ehrenamtliche sehen | Inhalt |
   |---|---|---|
   | **Sagen** | Ein Text im Stil einer Sprechblase, den man vorliest oder sinngemäß wiedergibt | Markdown-Text |
   | **Tun** | Eine Anweisung oder Aktivität | Markdown-Text |
   | **Notiz** | Hintergrund oder eine Erinnerung, nicht laut vorgelesen | Markdown-Text |
   | **Spielen** | Ein anklickbares Medienelement, das ein Video oder eine Folie öffnet, und eine Folie im Präsentationsmodus | Eine Datei, die unter **Ressource** ausgewählt wird |
   | **Herunterladen** | Nichts innerhalb des Abschnitts; das Paket mit der Datei wird in der Liste **Downloads** des Venues angeboten | Eine Datei, die unter **Ressource** ausgewählt wird |
   | **Zusatzmodul** | Wird wie eine Aktion zum Spielen abgespielt | Ein Element aus der gemeinsamen Bibliothek der [Zusatzmodule](./managing-add-ons.md) |

3. Bei **Sagen**, **Tun** und **Notiz** tippen Sie den Inhalt in den Markdown-Editor. Der Inhalt ist erforderlich.
4. Bei **Spielen** und **Herunterladen** wählen Sie eine **Ressource**. Die Liste ist unter **Lektion**, **Studie** und **Programm** gruppiert und enthält sowohl hochgeladene Ressourcen als auch externe Videos (Vimeo). Hat die Ressource Assets (einzelne Folien), erscheint ein Auswahlfeld **Asset**; wählen Sie eine Folie oder lassen Sie es auf **Alle**, um alle Assets in ihrer Reihenfolge abzuspielen. Der Anzeigetext der Aktion wird aus dem Namen der Ressource übernommen; Sie können ihn ändern.
5. Bei **Zusatzmodul** wählen Sie das **Zusatzmodul**. Sein Name wird zum Anzeigetext.
6. Klicken Sie auf **Speichern**. Ein weiteres Formular **Aktion erstellen** öffnet sich, damit Sie derselben Rolle weitere Aktionen hinzufügen können; klicken Sie auf **Abbrechen**, wenn Sie fertig sind.

:::tip
Lessons.church wandelt Aktionen im öffentlichen Feed in Kleinbuchstaben-Typen um (`say`, `do`, `note`, `play`), und Aktionen des Zusatzmoduls werden zu `play`. Aktionen zum Herunterladen erscheinen im Abschnitt überhaupt nicht; sie speisen nur die Liste Downloads.
:::

## Umordnen und Löschen

- Ändern Sie das Feld **Reihenfolge** eines Elements und speichern Sie, um es zu verschieben. Die Nummern müssen nicht fortlaufend sein.
- Öffnen Sie ein Element und klicken Sie auf die Schaltfläche zum Löschen (Papierkorb), um es zu entfernen. Das Löschen eines Abschnitts entfernt seine Rollen und Aktionen.

## Änderungen veröffentlichen

Öffentliche Lektionsseiten werden zwischengespeichert. Klicken Sie nach dem Bearbeiten in der Kopfzeile der Seite auf **Cache leeren**, damit die Änderung sofort auf lessons.church erscheint. Beim Speichern eines Elements wird der Cache für Sie ebenfalls geleert.

## Verwandte Artikel

- [Lektionen verwalten](./managing-lessons.md) -- Details der Lektion und Venues
- [Dateien und Medien verwalten](./managing-files.md) -- Die Dateien hochladen, die Aktionen zum Spielen und Herunterladen verwenden
- [Zusatzmodule verwalten](./managing-add-ons.md) -- Gemeinsame Lobpreislieder und Spiele für Aktionen des Zusatzmoduls
- [Lektionen ansehen](../browsing/viewing-lessons.md) -- Wie das fertige Venue für eine Gemeinde aussieht
