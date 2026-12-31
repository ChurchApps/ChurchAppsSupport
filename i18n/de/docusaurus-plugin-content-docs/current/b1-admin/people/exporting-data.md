---
title: "Daten exportieren"
description: "Exportieren Sie Personen als CSV, Gruppenmitgliederlisten oder ein vollständiges B1-Datenbank-Backup aus B1 Admin und erfahren Sie, was die B1-Backup-Datei enthält."
---

# Daten exportieren

<div class="article-intro">

Mit B1 Admin können Sie Ihre Gemeindedaten exportieren, um sie in Tabellen zu verwenden, mit Ihrem Team zu teilen oder ein Backup aufzubewahren. Ob Sie eine schnelle Liste mit Namen und E-Mail-Adressen oder einen vollständigen Datenbankexport brauchen – es gibt Optionen für Ihren Bedarf.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, die Daten einzusehen, die Sie exportieren möchten. Siehe [Rollen & Berechtigungen](roles-permissions.md), wenn Sie sich bei Ihrer Zugriffsstufe nicht sicher sind.
- Für einen vollständigen Datenbankexport benötigen Sie Zugriff auf den Bereich **Einstellungen**.

</div>

## Export von der Seite Personen {#exporting-from-the-people-page}

Der schnellste Weg, Ihr Verzeichnis zu exportieren, führt direkt über die Seite **Personen**:

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin), klappen Sie **Personen** auf und klicken Sie auf **Personen**.
2. Nutzen Sie die Suchleiste oder Filter, um die Ergebnisse einzugrenzen, die Sie exportieren möchten (oder lassen Sie sie ungefiltert, um alle Personen zu exportieren). Tipps zum Filtern finden Sie unter [Personen suchen](searching-people.md).
3. Klicken Sie im Seitenkopf der Seite Personen auf die Schaltfläche **Exportieren**.
4. Eine CSV-Datei namens `people.csv` wird auf Ihren Computer heruntergeladen. Sie enthält die Personen aus Ihren aktuellen Ergebnissen mit Name, Kontaktdaten, Adresse, Klassenstufe und Schule sowie anderen Standardfeldern. Haben Sie nicht gesucht, enthält der Export Ihr gesamtes Verzeichnis, auch wenn die Seite nur den ersten Teil anzeigt.

Wenn auf der Seite People die [Spalten](searching-people.md#customizing-columns) **Has Login**, **Login Email** oder **Login Created** aktiviert sind, enthält die Datei diese ebenfalls.

Die Datei enthält außerdem eine Spalte für jedes [Eigene Feld](../settings/custom-fields.md) Ihrer Gemeinde. Sie steht nach den Standardspalten und trägt den Namen des Feldes als Überschrift:

- Text und Zahlen erscheinen so, wie sie eingegeben wurden, Datumsangaben als Kurzdatum, Ja/Nein-Felder als *Ja* oder *Nein* und Auswahlfelder als Bezeichnung der gewählten Option.
- Die Zelle ist leer, wenn eine Person keinen Wert hat; ein Feld, das niemand ausgefüllt hat, erhält trotzdem seine Spalte.
- Ein eigenes Feld mit demselben Namen wie eine Standardspalte erhält in der Überschrift den Zusatz " (custom)". Ein eigenes Feld namens *Grade* wird zum Beispiel als *Grade (custom)* exportiert.
- Ein Wert, der mit `=` oder `@` beginnt, oder mit `+` oder `-`, wenn es keine Zahl ist, erhält ein einfaches Anführungszeichen (`'`) davor, damit Excel und Google Tabellen ihn als Text anzeigen statt ihn als Formel auszuführen. Telefonnummern wie *+1 555 0100* werden nicht verändert. Die anderen **Export**-Schaltflächen in B1 Admin funktionieren ebenso.
- Kann B1 die Werte eines Feldes nicht laden, wird diese Spalte weggelassen, und Sie sehen die Meldung *Some custom fields could not be loaded and were left out of the export.*

:::tip
Der Export umfasst alle Personen in Ihren aktuellen Ergebnissen. Führen Sie zuerst eine Suche aus, laden Sie eine [gespeicherte Liste](./lists.md) oder nutzen Sie die **erweiterte** Suche, um nur die Personen zu exportieren, die Sie benötigen.
:::

## Vollständiger Datenexport aus den Einstellungen {#full-data-export-from-settings}

Für einen vollständigen Export aller Ihrer B1-Daten (nicht nur der Personen) nutzen Sie das Exportwerkzeug in den Einstellungen:

1. Wählen Sie im Sprungmenü **Einstellungen > Einstellungen**.
2. Klicken Sie im linken Einstellungsmenü oben unter dem Namen Ihrer Gemeinde auf den Link **Import/Export**.
3. Klicken Sie unter **Choose a data source** auf die Karte **B1 Database**. Wählen Sie **Hosted B1** oder Ihren eigenen Server, melden Sie sich an, falls Sie dazu aufgefordert werden, und klicken Sie auf **Load this church's data**.
4. Prüfen Sie die Vorschau der Daten und klicken Sie auf **Weiter zum Ziel**.
5. Lassen Sie unter **Data to include** alle Kästchen aktiviert, um ein vollständiges Backup zu erstellen.
6. Klicken Sie unter **Send it to** auf **B1 Backup** und dann auf **Start Export**.
7. Verfolgen Sie den Fortschritt des Exports, bis alle Schritte abgeschlossen sind.
8. Das Backup wird automatisch als eine Datei heruntergeladen, die nach dem Datum benannt ist, zum Beispiel `B1Backup-2026-12-24.sqlite`. Suchen Sie sie in Ihrem Downloadordner.

:::warning
Die Backup-Datei ist nicht verschlüsselt. Sie enthält Kontaktdaten, Spendenunterlagen und vertrauliche Notizen, die Sie lesen können. Bewahren Sie sie so sorgfältig auf wie Ihre Spendenunterlagen.
:::

### Was das Backup enthält {#b1-backup-contents}

- Personen (mit Fotos) und Haushalte, einschließlich der Kontakte für die Abholung von Kindern im Haushalt
- Notizen zu Personen
- Standorte, Gottesdienste und Gottesdienstzeiten
- Gruppen und Gruppenmitglieder
- Bilder für Gruppen, Abholkontakte und Formulare
- Fonds und Spenden, einschließlich Gaben, die auf mehrere Fonds aufgeteilt wurden
- Kampagnen und Zusagen
- wiederkehrende Gaben, nur als Aufzeichnung
- Anwesenheit
- Formulare, Fragen, Einsendungen und Antworten
- Eigene Felder und deren Werte
- Gespeicherte Personenlisten

Es enthält keine Anmeldedaten, Rollen, gespeicherten Zahlungsmethoden, Kirchen- und Zahlungseinstellungen, Nachrichten, Pläne und Dienstpläne, Aufgaben, Kalender, Website-Seiten, hochgeladene Dateien, archivierte Gruppen und Formulare oder private Listen anderer Personen.

**Das Backup enthält nur, was Sie einsehen dürfen.** Wenn Ihre Rolle etwas nicht abdeckt, listet B1 Transfer es vor dem Export unter **Left out** auf und erneut, wenn die Datei geöffnet wird. Für ein vollständiges Backup lassen Sie es von einer Person mit vollem Zugriff erstellen. Ein Foto oder Bild, das nicht heruntergeladen werden kann, wird übersprungen und in der Datei vermerkt.

### Ein Backup wiederherstellen {#restoring-a-backup}

Wählen Sie **B1 Backup** als Quelle und **B1 Database** als Ziel (siehe [Daten importieren](./importing-data.md)). Haushalte, Abholkontakte und gespeicherte Listen werden zusammen mit den Personen wiederhergestellt. Die Filter gespeicherter Listen verweisen anschließend auf die wiederhergestellten Gruppen, Fonds, Standorte und Eigenfelder. Einige Dinge kommen anders zurück:

- **Wiederkehrende Gaben** werden nie importiert. Bestehende Zeitpläne laufen beim Zahlungsanbieter weiter. Spender, die zu einem neuen Gemeindekonto oder Anbieter wechseln, müssen ihre Gabe neu einrichten.
- **Notizen** werden unter dem Namen der Person wiederhergestellt, die den Import ausführt, mit dem ursprünglichen Verfasser und Datum in der ersten Zeile.

:::info
Exporte, die vor dem 23. Dezember 2026 erstellt wurden, waren ZIP-Dateien mit CSV-Dateien. Sie können sie weiterhin wiederherstellen, indem Sie **B1 Import Zip** als Quelle wählen.
:::

### Stattdessen Tabellen erhalten {#getting-spreadsheets-instead}

Das Backup ist eine Datenbankdatei, daher können Excel und Google Tabellen sie nicht öffnen. Für Dateien, die Sie in einer Tabellenkalkulation öffnen können, wählen Sie unter **Send it to** **Breeze Export Zip** (Personen, Tags und Spenden), **Tithe.ly Export** (Personen, Gruppen und Spenden) oder **CCB / Pushpay Export** (Personen und Spenden). Wenn Sie nur Personen benötigen, [exportieren Sie von der Seite „Personen“](#exporting-from-the-people-page).

## Den Datensatz einer Person exportieren {#exporting-one-persons-record}

Das Profil einer Person hat zwei Exportaktionen in der Linkreihe unter ihrem Haushalt, neben **Workflow** und **Zusammenführen**. Sie erfüllen unterschiedliche Aufgaben.

### Exportieren (Details und Formularantworten als CSV)

**Exportieren** erstellt eine Tabelle mit den Angaben einer Person sowie den Antworten, die sie in Ihren [Personenformularen](../forms/creating-forms.md) gegeben hat. Sie erscheint für Mitarbeitende, die Formulare bearbeiten oder verwalten können.

1. Öffnen Sie den Datensatz der Person und klicken Sie unter ihrem Haushalt auf **Exportieren**.
2. Der Dialog **Exportieren** listet jedes Personenformular auf, das die Person eingereicht hat. Entfernen Sie unter **Formulare** den Haken bei Formularen, die Sie auslassen möchten, oder nutzen Sie **Alle Formulare**, um alle umzuschalten. Die Tabelle rechts zeigt eine Vorschau jeder **Formular**-, **Frage**- und **Antwort**-Zeile, die enthalten sein wird; geben Sie unter **Suche** einen Begriff ein, um eine Frage oder Antwort zu finden. Die Chips über der Tabelle zählen die *passenden Antworten* und die *ausgewählten Formulare*.
3. Klicken Sie auf **Exportieren**. Haben Sie alle Formulare abgewählt, lautet die Schaltfläche **Ohne Formulare exportieren**, und die Datei enthält nur die persönlichen Angaben.

Die Datei wird nach der Person benannt (zum Beispiel `Jane_Smith_details.csv`). Sie beginnt mit einem Abschnitt **Person** – Anzeigename, Vorname, zweiter Vorname, Spitzname, E-Mail, Notizen für Namensschilder, Spendernummer, Mitgliedschaftsstatus, Geschlecht, Familienstand, Geburtsdatum, Jubiläum, Adresse, Privat-, Geschäfts- und Mobiltelefon (mit Durchwahlen) sowie ob die Person im Mitgliederverzeichnis ausgeblendet ist. Danach folgt ein Abschnitt pro Formular mit einer Zeile für jede Frage und ihre Antwort. Überschriften- und Zahlungsfragen werden weggelassen. Ja/Nein-Antworten lauten *Ja* oder *Nein*, und Datumsangaben werden als Kurzdatum geschrieben.

### Daten exportieren (was B1 speichert, als JSON) {#export-data-what-b1-holds-as-json}

**Daten exportieren** lädt eine einzelne JSON-Datei mit den Daten herunter, die B1 über die Person speichert: ihren Datensatz, Haushalt, Gruppenmitgliedschaften, Anwesenheit, Spenden, Notizen, Dokumente und Formulareinsendungen. Sie ist für Auskunftsanfragen nach der DSGVO gedacht und um Mitgliedern eine vollständige Kopie ihrer Daten zu geben. Private Nachrichten sind nicht enthalten, da nur die Personen in einer Unterhaltung sie lesen können. Die Schaltfläche erscheint nur für **Domain Admins**, und dieselbe Schaltfläche **Daten exportieren** befindet sich auch im Bereich **Datenverwaltung** des Bearbeitungsformulars der Person. Die Datei heißt `person-data-<id>.json`. Siehe [Die Werkzeuge zur Datenverwaltung nutzen](../settings/data-security.md#using-the-data-management-tools).

:::tip
Verwenden Sie **Exportieren**, wenn eine Ministeriumsleitung die Anmelde- oder Aufnahmeantworten einer Person in einer Tabelle braucht. Verwenden Sie **Daten exportieren**, wenn die Person selbst um ihre Daten bittet.
:::

## Gruppendaten exportieren {#exporting-group-data}

Sie können auch Mitgliederlisten einzelner Gruppen exportieren. Öffnen Sie auf der Seite **Gruppen** eine Gruppe und klicken Sie auf das **Download-Symbol**, um die Mitgliederliste dieser Gruppe zu exportieren. Weitere Details finden Sie unter [Gruppenmitglieder](../groups/group-members.md).

:::info
Exportierte CSV-Dateien funktionieren mit allen gängigen Tabellenkalkulationsprogrammen, darunter Microsoft Excel, Google Tabellen und Apple Numbers.
:::
