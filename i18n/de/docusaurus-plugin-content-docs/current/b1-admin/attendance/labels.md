---
title: "Check-In-Etikettengestalter"
description: "Passen Sie die Vorlagen für Namensschilder und Abholzettel an, die beim Check-in in B1 Admin gedruckt werden, einschließlich Feldern, Positionierung sowie Bedingungen für Geburtstag oder Notizen."
---

# Check-In-Etikettengestalter

<div class="article-intro">

Mit dem Etikettengestalter erstellen und bearbeiten Sie die Vorlagen für Namensschilder und Abholzettel, die gedruckt werden, wenn Familien ihre Kinder einchecken. Sie bestimmen genau, welche Informationen auf jedem Etikett erscheinen, wo sie positioniert werden und wie sie aussehen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie die [Anwesenheit](./setup.md) ein und konfigurieren Sie mindestens eine Gottesdienstzeit mit aktiviertem Check-in
- Richten Sie den [Check-In](./check-in.md) ein, damit Etiketten gedruckt werden
- Sie benötigen die Berechtigung **Anwesenheit bearbeiten**

</div>

## Den Etikettengestalter öffnen {#opening-the-label-designer}

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Mobil** auf und klicken Sie auf **Etiketten**. Alternativ klicken Sie auf **B1 CheckIn** und dann auf der Karte **Check-in-Etiketten** auf **Etiketten gestalten**.

Die Seite **Check-in-Etiketten** listet Ihre gespeicherten Vorlagen mit ihrem **Namen**, dem **Typ** (**Namensschild** oder **Abholzettel**) und der **Größe** auf. Wenn Sie noch keine erstellt haben, steht dort **Keine Etikettenvorlagen**, und B1 Checkin druckt sein eingebautes Namensschild und den eingebauten Abholzettel.

## Etikettentypen {#label-types}

- **Namensschild** – wird gedruckt und dem Kind angeheftet. Enthält in der Regel den Namen des Kindes, seine Klasse bzw. Sitzung und einen Sicherheitscode.
- **Abholzettel** – wird den Eltern oder Erziehungsberechtigten gegeben. Enthält in der Regel den Sicherheitscode und eine Liste der Kinder, die sie eingecheckt haben.

Beide Startvorlagen sind für standardmäßige thermische Etiketten im Format 3,5 × 1,1 Zoll (Brother DK-1201) ausgelegt.

## Eine Etikettenvorlage erstellen {#creating-a-label-template}

1. Klicken Sie auf **Etikett hinzufügen** und wählen Sie einen Ausgangspunkt: **Namensschild 3,5" x 1,1"**, **Abholzettel 3,5" x 1,1"** oder **Leer**.
2. Die Vorlage öffnet sich im Etiketteneditor, mit einer Vorschau des Etiketts, das mit Beispieldaten gefüllt ist.

### Etiketteneditor {#label-editor}

Oben im Editor können Sie Folgendes festlegen:

- **Name** – der Name der Vorlage (nur zu Ihrer Information; Pflichtfeld)
- **Typ** – Namensschild oder Abholzettel
- **Breite (in)** / **Höhe (in)** – Größe des Etiketts in Zoll

### Blöcke hinzufügen {#adding-blocks}

Ein Etikett besteht aus Blöcken – einzelnen Inhaltselementen, die auf dem Etikett platziert werden. Klicken Sie im Bereich **Block hinzufügen** auf eine Schaltfläche, um einen Block hinzuzufügen:

- **Felder** – übernehmen beim Drucken einen Wert. Namensschilder und Abholzettel bieten unterschiedliche Felder (siehe [Felder für Namensschilder und Abholzettel](#nametag-and-pickup-slip-fields) unten).
- **Text** – fester Text, den Sie eingeben (für Überschriften, Beschriftungen oder Anweisungen)
- **Barcode** – ein Barcode nach Code 128 oder Code 39 eines Feldes, etwa des Sicherheitscodes
- **QR-Code** – ein QR-Code eines Feldes
- **Rahmen** – ein Rechteck mit optionaler Füllfarbe und Umrandung

### Felder für Namensschilder und Abholzettel {#nametag-and-pickup-slip-fields}

Namensschilder bieten diese Felder:

| Feld | Was gedruckt wird |
|-------|-------------|
| **Anzeigename**, **Vorname**, **Nachname**, **Spitzname** | Der Name der Person aus ihrem Datensatz |
| **Notizen für Namensschild** | Die **Notizen für Namensschild** im Datensatz der Person, etwa Allergien |
| **Geburtstag diese Woche** | `true`, wenn der Geburtstag der Person innerhalb von 3 Tagen vor oder nach dem Check-in-Datum liegt (nützlich in einer Bedingung) |
| **Alter** | Das Alter der Person in vollen Jahren. Kinder unter 2 Jahren werden stattdessen in Monaten gedruckt, zum Beispiel `18 Mo.`. Leer, wenn kein Geburtsdatum hinterlegt ist. |
| **Klassenstufe** | Die Klassenstufe im Datensatz der Person, etwa `PreK` oder `3` |
| **Geburtsdatum** | Das Geburtsdatum der Person im Datumsformat des Kiosk-Tablets |
| **Check-in-Art** | **Mitglied**, **Gast** oder **Freiwilliger**, wie auf dem Haushaltsbildschirm des Kiosks gewählt |
| **Eingecheckt von Name** | Der Name des Erwachsenen, der die Familie am Kiosk eingecheckt hat |
| **Eingecheckt von Telefon** | Die Telefonnummer dieses Erwachsenen (Mobil, dann privat, dann geschäftlich) |
| **Sitzungen** | Die Gottesdienstzeiten und Räume, in die die Person eingecheckt wurde |
| **Sicherheitscode**, **Datum**, **Name der Kirche** | Der Sicherheitscode für die Abholung, das heutige Datum und der Name Ihrer Kirche |

Abholzettel bieten **Kinder**, **Kinder & Allergien**, **Sicherheitscode**, **Datum** und **Name der Kirche**.

Die eingebaute Namensschild-Vorlage, die gedruckt wird, solange Sie keine Vorlagen haben, enthält kein Alter, keine Klassenstufe, kein Geburtsdatum, keine Check-in-Art und kein Eingecheckt von. Um diese Felder zu drucken, fügen Sie sie einer eigenen Vorlage hinzu.

**Eingecheckt von** ist die Person, deren Name oder Telefonnummer die Familie am Kiosk gesucht hat, aber nur, wenn diese Person eindeutig ein Erwachsener ist: nicht im Haushalt als **Kind** markiert und entweder 18 Jahre oder älter laut Geburtsdatum oder, wenn kein Geburtsdatum hinterlegt ist, Haushaltsvorstand bzw. Ehepartner. Wurde nach einem Kind gesucht oder zeigt nichts, dass die Person erwachsen ist, bleiben diese beiden Felder leer. Fügen Sie eine **Bedingung** **ist nicht leer** hinzu, damit keine leere Zeile „Eingecheckt von“ gedruckt wird.

:::tip
Verwenden Sie **Check-in-Art**, um Freiwilligen-Abzeichen anders aussehen zu lassen. Fügen Sie zum Beispiel einen Rahmen oder einen Textblock „FREIWILLIGER“ mit der Bedingung **Check-in-Art** **gleich** **Freiwilliger** hinzu oder zeigen Sie einen Block „Willkommen!“ nur für Gäste an.
:::

### Blöcke positionieren und gestalten {#positioning-and-styling-blocks}

Ziehen Sie einen Block auf dem Etikett, um ihn zu verschieben, oder klicken Sie darauf und verwenden Sie den Bereich **Eigenschaften**. **X**, **Y**, **B** und **H** sind Prozentwerte des Etiketts (0–100). Je nach Block können Sie außerdem festlegen:

- **Schriftgröße** – Textgröße, bezogen auf die Höhe des Etiketts
- **Fett** und **Kursiv**
- **Ausrichtung** – Links, Zentriert oder Rechts
- **Symbologie** und **Wert** – für Barcodes und QR-Codes
- **Füllung** und **Umrandung** – für Rahmen
- **Bedingung** – **Immer** zeigt den Block an. Wählen Sie ein Feld, um den Block nur anzuzeigen, wenn dieses Feld **nicht leer ist**, **leer ist**, **gleich** oder **ungleich** einem Wert ist. Zum Beispiel: Notizen nur anzeigen, wenn sie ausgefüllt sind, oder eine Geburtstagsgrafik nur anzeigen, wenn **Geburtstag diese Woche** gleich `true` ist. Wenn das Feld der Bedingung **Check-in-Art** ist, ist der **Wert** eine Auswahl aus **Mitglied**, **Gast** und **Freiwilliger** statt eines Textfelds, und er passt unabhängig davon, in welcher Sprache der Kiosk läuft.

Klicken Sie auf **Block entfernen**, um den ausgewählten Block zu löschen.

### Speichern {#saving}

Klicken Sie auf **Speichern**, um die Vorlage zu sichern, oder auf **Abbrechen**, um Ihre Änderungen zu verwerfen. B1 Checkin verwendet die aktualisierte Vorlage, sobald es das nächste Mal seine Einstellungen lädt.

## Die Standardvorlage festlegen {#choosing-the-default-template}

Wenn Sie mehr als eine Vorlage eines Typs haben, klicken Sie bei der Vorlage, die B1 Checkin drucken soll, auf **Als Standard festlegen**. Sie erhält dann ein Abzeichen **Standard**, und jede andere Vorlage dieses Typs ist nicht mehr die Standardvorlage. Wenn keine Vorlage eines Typs als Standard markiert ist, verwendet der Kiosk die erste.

## Eine Vorlage löschen {#deleting-a-template}

Klicken Sie in der Zeile der Vorlage auf **Löschen** und bestätigen Sie. Wenn Sie alle Vorlagen eines Typs löschen, kehrt B1 Checkin für diesen Typ zu seinem eingebauten Etikett zurück.

:::tip
Drucken Sie nach dem Bearbeiten einer Vorlage ein Testexemplar, um vor dem nächsten Gottesdienst zu prüfen, ob das Layout stimmt.
:::

## Verwandte Artikel {#related-articles}

- [Anwesenheitseinrichtung](./setup.md) – Gottesdienste und Gruppen für den Check-in konfigurieren
- [Check-In](./check-in.md) – den Kiosk von B1 Checkin einrichten
- [B1 Checkin – Erste Schritte](../../b1-checkin/getting-started/index.md) – die Kiosk-App Checkin
