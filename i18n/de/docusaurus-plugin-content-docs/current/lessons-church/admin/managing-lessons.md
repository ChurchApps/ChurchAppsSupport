---
title: "Lektionen verwalten"
description: "Legen Sie in der Lessons.church-Administration eine Lektion mit Name, Titel, Slug, Beschreibung, Elternhinweis für zu Hause und Trailer an und fügen Sie danach die Veranstaltungsorte hinzu, die ihre Inhalte enthalten."
---

# Lektionen verwalten

<div class="article-intro">

Lektionen sind die einzelnen Unterrichtseinheiten innerhalb einer Studie. Jede Lektion steht für das, was bei einem einzelnen Klassentreffen geschieht. Diese Anleitung behandelt die Details und Veranstaltungsorte der Lektion; die Abschnitte, Rollen und Aktionen innerhalb eines Veranstaltungsorts werden unter [Inhalte von Veranstaltungsorten aufbauen](./sections-roles-actions.md) beschrieben.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Erstellen Sie ein Programm](./managing-programs.md) und [fügen Sie ihm eine Studie hinzu](./managing-studies.md)
- Sie benötigen Administratorrechte für Lessons.church (siehe die [Übersicht zur Administration](./index.md))

</div>

## Eine Lektion erstellen

1. Öffnen Sie **Admin**, klicken Sie auf das Programm und klappen Sie die Studienkarte auf, um deren Lektionen anzuzeigen.
2. Klicken Sie auf **Lektion zu dieser Studie hinzufügen**.
3. Füllen Sie das Formular **Lektion hinzufügen** aus:
   - **Lektionsbild** -- Klicken Sie auf das Feld, um eine Vorschau im Format 16:9 hochzuladen und zuzuschneiden.
   - **Live** -- **Nein** blendet die Lektion auf der öffentlichen Website aus; **Ja** veröffentlicht sie.
   - **Reihenfolge** -- Position innerhalb der Studie.
   - **Lektionsname** -- Pflichtfeld. Die kurze Bezeichnung, meist „Lektion 1“, „Lektion 2“ und so weiter.
   - **Titel** -- Der beschreibende Titel, etwa „Jesus speist 5.000“. Auf den Lektionskarten werden beide angezeigt.
   - **URL Slug** -- Geben Sie einen Slug ein und klicken Sie vor dem Speichern auf **Prüfen**. Nach der Prüfung wird die vollständige Adresse der Lektion angezeigt. Verwendet eine andere Lektion bereits diesen Slug, wird eine Warnung mit ihrem Namen angezeigt; ändern Sie den Slug oder klicken Sie erneut auf **Save**, um ihn beizubehalten.
   - **Beschreibung** -- Katalogtext für Lehrende, die lessons.church durchsuchen. Er wird auf der Lektionskarte und unter dem Titel auf der Lektionsseite angezeigt.
   - **Elternhinweis für zu Hause** -- siehe unten.
   - **Video-Einbettungs-URL** -- Optionale Adresse zum Einbetten des Trailers.
4. Klicken Sie auf **Speichern**. Die Lektion erscheint in der Liste der Studie; klicken Sie erneut darauf, um Veranstaltungsorte hinzuzufügen.

## Elternhinweis für zu Hause

Jede Lektion hat eine optionale Gruppe von Feldern **Elternhinweis für zu Hause** unter der Beschreibung. Diese erscheinen für die Eltern nach dem Unterricht in ihrer B1-Gruppe und auf der öffentlichen Seite des Klassenraums. Es handelt sich nicht um eine zweite Lektionsbeschreibung.

| Feld | Zweck |
|---|---|
| **Kernaussage** | Ein Satz. „Gott hält seine Versprechen.“ |
| **Vers** | Angabe der Memorierverse und kurzer Text. |
| **Frage** | Eine Frage für die Autofahrt, die Eltern ohne PDF stellen können. |
| **Optionaler Hinweis** | Zusätzliches (Gebetsimpuls, Familienaktivität). Markdown. Bei leerem Feld ausgeblendet. |

Kernaussage und eine Frage sind wichtiger als eine Übersicht. Lassen Sie alle vier Felder leer, wenn Sie für die Eltern in dieser Woche nichts haben; dann wird nichts angezeigt.

Schreiben Sie keinen Elterntext in die **Beschreibung**. Die Beschreibung ist Katalogtext für Lehrende.

## Eine Lektion bearbeiten oder löschen

Klicken Sie auf die Zeile der Lektion, um **Lektion bearbeiten** zu öffnen, ändern Sie beliebige Felder und klicken Sie auf **Speichern**. Um eine Lektion zu entfernen, klicken Sie auf die Schaltfläche **Lektion löschen** (Papierkorb) und bestätigen Sie.

## Den Aufbau einer Lektion verstehen

Jede Lektion ist in mehrere Ebenen gegliedert:

- **Veranstaltungsorte** -- Unterschiedliche Fassungen der Lektion für verschiedene Altersgruppen oder Situationen. Beispielsweise könnten Sie für dieselbe Lektion einen Veranstaltungsort „Vorschule“ und einen Veranstaltungsort „Grundschule“ haben. Gemeinden wählen beim Planen einen Veranstaltungsort aus.
- **Abschnitte** -- Die Teile innerhalb eines Veranstaltungsorts, etwa „Begrüßung“, „Video“, „Bibelgeschichte“ und „Aktivität“. Die Abschnitte steuern den Ablauf der Unterrichtszeit.
- **Rollen und Aktionen** -- Innerhalb jedes Abschnitts weisen Sie Rollen zu (zum Beispiel „Leitung“ oder „Leitung der Kleingruppe“) und geben jeder Rolle bestimmte Aktionen.

## Einen Veranstaltungsort hinzufügen

1. Öffnen Sie die Lektion und klicken Sie in ihrem Bereich auf den Reiter **Veranstaltungsorte**. (Der Reiter ist verfügbar, sobald die Lektion gespeichert wurde.)
2. Klicken Sie auf **Veranstaltungsort hinzufügen**.
3. Geben Sie die **Reihenfolge** und einen **Veranstaltungsortnamen** ein (z. B. „Vorschule“ oder „Grundschule“) und klicken Sie dann auf **Speichern**.
4. Der Veranstaltungsort erscheint in der Liste **Veranstaltungsorte**. Klicken Sie auf das Stiftsymbol **Veranstaltungsort bearbeiten**, um ihn umzubenennen, neu anzuordnen oder zu löschen, oder klicken Sie auf den Namen des Veranstaltungsorts, um seine Strukturseite zu öffnen und Abschnitte hinzuzufügen. Siehe [Inhalte von Veranstaltungsorten aufbauen](./sections-roles-actions.md).

## Dateien auf Lektionsebene

Klicken Sie auf den Reiter **Dateien**, um die Medien und Druckvorlagen der Woche anzuhängen – das Lehrvideo, Folien, ein Aktivitätsblatt oder eine Malvorlage. Hier angehängte Dateien werden den Aktionen **Abspielen** und **Herunterladen** dieser Lektion in der Gruppe **Lektion** angeboten. Siehe [Dateien und Medien verwalten](./managing-files.md).

:::tip
Bauen Sie Ihre Lektion aus der Sicht der Ehrenamtlichen auf. Gehen Sie die Abschnitte und Aktionen der Reihe nach durch und fragen Sie sich, ob eine Ehrenamtliche oder ein Ehrenamtlicher, die oder der zum ersten Mal dabei ist, ohne weitere Vorbereitung folgen könnte.
:::

## Verwandte Artikel

- [Inhalte von Veranstaltungsorten aufbauen](./sections-roles-actions.md) -- Einen Veranstaltungsort mit Abschnitten, Rollen und Aktionen füllen
- [Dateien und Medien verwalten](./managing-files.md) -- Die Videos und Druckvorlagen der Lektion hochladen
- [Studien verwalten](./managing-studies.md) -- Lektionen in Studiengruppen ordnen
- [Statistik](./statistics.md) -- Nachverfolgen, wie Ihre Lektionen genutzt werden
