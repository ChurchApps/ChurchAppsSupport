---
title: "Benutzerdefinierte Felder"
description: "Erfassen Sie in B1 Admin zusätzliche Angaben zu Personen, etwa Ablaufdaten von Führungszeugnissen oder Shirt-Größen, mit benutzerdefinierten Feldern aus einem Anpassungspaket, und suchen und filtern Sie dann danach."
---

# Benutzerdefinierte Felder

<div class="article-intro">

Mit **benutzerdefinierten Feldern** erfassen Sie eigene Angaben in jedem Personendatensatz – Dinge, für die B1 kein eingebautes Feld hat, etwa ein Ablaufdatum des Führungszeugnisses, eine T-Shirt-Größe oder den Status eines Taufkurses. Sie definieren Personenfelder in einem [Anpassungspaket](./customizations.md), tragen danach auf dem Profil jeder Person einen Wert ein und suchen oder erstellen Listen darauf. Das ersetzt den früheren Umweg, ein Personenformular nur zum Speichern eines einzelnen eigenen Datums anzulegen.

</div>

## Schulungsvideo {#training-video}

<YouTube id="yUfDEbp2HQ4" title="Benutzerdefinierte Felder, Massenbearbeitung und Export in B1" next="Gruppen erstellen und Mitglieder hinzufügen in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Benutzerdefinierte Felder sind in Anpassungen übergegangen
B1 Admin hat in den Einstellungen keinen eigenen Bereich **Benutzerdefinierte Felder** mehr, deshalb zeigt das Video einen älteren Bildschirm. Personenfelder werden nun im Bereich **Anpassungen** definiert, genauso wie Felder für Gruppen, Fonds, Spenden und andere Datensätze. Felder, die Ihre Gemeinde auf dem alten Bildschirm angelegt hat, wurden samt ihren Werten für Sie in ein Paket namens **Benutzerdefinierte Personenfelder** übernommen. Alte Links auf **/settings/custom-fields** öffnen den Bereich Anpassungen.
:::

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Kircheneinstellungen bearbeiten**, um die Einstellungsseite zu öffnen, Anpassungspakete zu veröffentlichen und die Liste der Anreden zu speichern. Zum Eintragen von Werten bei einer Person benötigen Sie die Berechtigung **Personen bearbeiten**; wer die Personen anzeigen darf, sieht auch die Werte. Siehe [Rollen und Berechtigungen](./roles-permissions.md).
- Überlegen Sie vorab, was Sie erfassen möchten und welcher Typ am besten passt (Text, eine Zahl, ein Datum, eine Ja/Nein-Angabe oder eine Auswahlliste).

</div>

## Anpassungen öffnen {#opening-customizations}

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), wählen Sie **Einstellungen > Einstellungen** und klicken Sie in der linken Liste auf **Anpassungen**, um zu diesem Abschnitt zu scrollen. Er listet die Anpassungspakete Ihrer Gemeinde auf, mit der Version jedes Pakets, einem Schalter **Aktiviert** und Schaltflächen zum Bearbeiten, Verlauf anzeigen, Herunterladen oder Löschen. Darunter liegen die Karte **Anreden** und der Schalter **Sicherer Modus**.

## Anreden {#titles}

Die Karte **Anreden** im Bereich Anpassungen enthält die Anreden, die im Feld **Anrede** angeboten werden, wenn jemand eine Person anlegt oder bearbeitet – in B1 Admin und in der B1-App (dem Profil-Editor und dem Gästeanmeldeformular). Die Liste beginnt mit Mr, Mrs, Miss, Ms, Dr, Prof, Rev und Pastor.

1. Geben Sie eine Anrede in **Neue Anrede** ein (bis zu 10 Zeichen), etwa *Diakon* oder *Ältester*, und klicken Sie auf **Anrede hinzufügen**.
2. Um eine Anrede von der Liste zu nehmen, klicken Sie auf das **×** an ihrem Chip.
3. Klicken Sie auf **Speichern**. Eine Meldung *Anreden gespeichert.* bestätigt die Änderung. Wenn Sie eine Anrede hinzufügen, die bereits in der Liste steht, erscheint *Diese Anrede ist bereits in der Liste.*

:::tip
Das Feld Anrede akzeptiert weiterhin freie Eingaben, sodass Mitarbeitende und Mitglieder auch eine Anrede eingeben können, die nicht in der Liste steht. Wenn Sie eine Anrede aus der Liste entfernen, ändert sich nichts bei Personen, die sie bereits haben.
:::

## Ein Feld hinzufügen oder ändern {#adding-or-changing-a-field}

Personenfelder liegen im JSON eines Pakets unter `objects.person.fields`. Jedes Feld hat einen dauerhaften `key`, ein `label` (die Bezeichnung, die Mitarbeitende sehen) und einen `type`:

| Typ | Was er speichert | Früherer Typ im alten Bereich |
|---|---|---|
| `text` | Freier kurzer Text | Textfeld |
| `number` | Eine ganze Zahl | Ganze Zahl |
| `decimal` | Eine Zahl, die Nachkommastellen haben kann | Dezimalzahl |
| `date` | Ein Kalenderdatum | Datum |
| `boolean` | Eine Ja-oder-nein-Angabe | Ja/Nein |
| `select` | Eine Auswahlliste (ihre Optionen stehen in `choices`) | Auswahl |

Ein deklariertes Feld wird nur angelegt. Das Paket muss zusätzlich festlegen, wo das Feld angezeigt wird (zum Beispiel bei den Angaben neben den Kontaktdaten der Person) und wo es bearbeitet wird (im Formular **Bearbeiten** der Person). [Anpassungen](./customizations.md) erklärt das mit vollständigen Beispielen, die Sie übernehmen können.

Um ein Feld zu den aus dem alten Bereich übernommenen Feldern hinzuzufügen:

1. Klicken Sie im Bereich Anpassungen beim Paket **Benutzerdefinierte Personenfelder** auf die Schaltfläche **JSON bearbeiten** (Stift). Hatte Ihre Gemeinde nie benutzerdefinierte Felder, klicken Sie stattdessen auf **Paket hinzufügen** und beginnen Sie mit einem Startpaket oder einem der Beispiele.
2. Fügen Sie das Feld unter `objects.person.fields` hinzu und ergänzen Sie es im Slot `identity.details` von `person.overview` sowie im Slot `custom.sections` von `person.edit`, so wie die bestehenden Felder dort aufgeführt sind.
3. Beheben Sie Fehler, die der Editor anzeigt (jeder nennt die genaue Stelle im JSON), und klicken Sie dann auf **Veröffentlichen**. Eine Meldung bestätigt die neue Version.

Um ein Feld umzubenennen, ändern Sie sein `label`, nicht den `key`: Werte werden über den `key` gespeichert, ein neuer Schlüssel würde also leer beginnen.

:::tip
Sie müssen das JSON nicht selbst schreiben. Klicken Sie beim Paket auf **.json herunterladen**, geben Sie die Datei und die Seite [Anpassungen](./customizations.md) an einen KI-Assistenten und beschreiben Sie das gewünschte Feld. Fügen Sie dessen Antwort in den Editor ein; er prüft sie, bevor etwas veröffentlicht wird.
:::

## Ein Feld entfernen {#removing-a-field}

Entfernen Sie das Feld aus dem Paket (zusammen mit den Stellen, an denen es angezeigt wird) und veröffentlichen Sie es. Das Feld wird archiviert: Es verschwindet aus Profilen, Formularen und der Suche, aber seine gespeicherten Werte bleiben erhalten. Das Löschen eines ganzen Pakets funktioniert genauso: Felder, die nur dieses Paket definiert hat, werden archiviert, und ihre Werte bleiben erhalten. Jedes Paket behält seinen Versionsverlauf, sodass **Verlauf / Zurücksetzen** eine frühere Version wiederherstellt.

## Werte bei einer Person eintragen {#filling-in-values-on-a-person}

Jedes Feld wird dort angezeigt, wo sein Paket es platziert. Die aus dem alten Bereich Benutzerdefinierte Felder übernommenen Felder stehen bei den eingebauten Angaben im Datensatz jeder Person.

1. Öffnen Sie den Datensatz einer Person unter **Personen**.
2. Klicken Sie links im Profil unter den Kontaktdaten der Person auf die Schaltfläche **Bearbeiten**.
3. Scrollen Sie unten im Bearbeitungsformular und tragen Sie für jedes Feld einen Wert ein. Jedes Feld zeigt die Eingabe, die zu seinem Typ passt – eine Datumsauswahl bei Datumsfeldern, eine Ja/Nein-Auswahl bei Ja/Nein-Feldern, eine Auswahlliste bei Auswahlfeldern usw.
4. Klicken Sie auf **Speichern**. Die Werte der benutzerdefinierten Felder werden zusammen mit den übrigen Angaben der Person gespeichert.

Zurück im Profil erscheint jedes Feld mit einem Wert unter den Kontaktdaten der Person. Leere Felder bleiben ausgeblendet.

:::tip
Der klassische Anwendungsfall ist die Sicherheit Ehrenamtlicher: Legen Sie ein **Datumsfeld** namens *Führungszeugnis läuft ab* an, erfassen Sie für jede ehrenamtlich tätige Person das Datum und erstellen Sie dann eine [gespeicherte Liste](../people/lists.md), die alle markiert, deren Datum überschritten ist.
:::

## Nach benutzerdefinierten Feldern suchen und Listen erstellen {#searching-and-building-lists-on-custom-fields}

Benutzerdefinierte Felder sind vollständig durchsuchbar:

1. Öffnen Sie auf der Seite **Personen** die [erweiterte Suche](../people/searching-people.md).
2. Klappen Sie die Kategorie **Benutzerdefinierte Felder** auf.
3. Aktivieren Sie das Feld, nach dem Sie filtern möchten, wählen Sie einen Operator und geben Sie einen Wert ein. Die angebotenen Operatoren richten sich nach dem Feldtyp:
   - **Textfeld** — enthält, ist gleich, beginnt mit, endet mit.
   - **Ganze Zahl / Dezimalzahl** — ist gleich, größer als, größer oder gleich, kleiner als, kleiner oder gleich.
   - **Datum** — ist gleich, nach (größer als), vor (kleiner als).
   - **Ja/Nein** — ist gleich Ja oder Nein.
   - **Auswahl** — ist gleich oder enthält eine der Auswahlmöglichkeiten.

Speichern Sie jede Suche über benutzerdefinierte Felder als [Liste](../people/lists.md). Listen sind Live-Abfragen: Eine Liste mit *Führungszeugnis läuft ab ist vor heute* prüft jede Person bei jedem Öffnen erneut – ganz ohne manuelle Pflege.

## Ein benutzerdefiniertes Feld als Spalte anzeigen {#showing-a-custom-field-as-a-column}

Um die Werte eines Feldes für alle auf einmal zu sehen, fügen Sie es als Spalte auf der Seite **Personen** hinzu. Stellen Sie **Anzeigen als** auf **Tabelle** um, klicken Sie im Seitenkopf auf das Symbol **Spalten auswählen**, wechseln Sie zum Reiter **Benutzerdefiniert** und aktivieren Sie das Feld. Der Wert jeder Person erscheint dann in einer eigenen Spalte neben den eingebauten Spalten. Siehe [Benutzerdefinierte Felder als Spalten anzeigen](../people/searching-people.md#showing-custom-fields-as-columns).

## Benutzerdefinierte Felder exportieren

Die Schaltfläche **Exportieren** auf der Seite **Personen** enthält Ihre benutzerdefinierten Felder. Die Datei `people.csv` erhält für jedes Feld eine Spalte, nach den Standardspalten und mit dem Namen des Feldes als Überschrift. Daten werden als Kurzdatum geschrieben, Ja/Nein-Antworten als *Ja* oder *Nein* und Auswahlantworten als Bezeichnung der Option. Siehe [Exportieren von der Seite Personen](../people/exporting-data.md#exporting-from-the-people-page).

## Ein benutzerdefiniertes Feld über einen Workflow setzen

Ein [Workflow-Schritt](../serving/workflows.md) kann ein benutzerdefiniertes Feld für Sie ausfüllen. Fügen Sie dem Schritt die Aktion **Feld setzen** hinzu, wählen Sie unter **Benutzerdefinierte Felder** das Feld und legen Sie den Wert fest. Das Wertfeld passt sich dem Typ des Feldes an: Ein Ja/Nein-Feld bietet **Ja** und **Nein**, ein Auswahlfeld seine Optionen. Siehe [Ein Feld setzen](../serving/workflows.md#setting-a-field).

Wenn Sie ein benutzerdefiniertes Feld löschen, das eine Aktion **Feld setzen** verwendet, setzt diese Aktion nichts mehr. Der Schritt-Editor markiert sie mit *Dieses benutzerdefinierte Feld existiert nicht mehr, daher wird nichts gesetzt. Wählen Sie ein anderes Feld.*

## Was beim Zusammenführen geschieht {#what-happens-on-merge}

Wenn Sie [zwei Personendatensätze zusammenführen](../people/adding-people.md), werden die Werte benutzerdefinierter Felder automatisch übernommen. Die Person, die Sie behalten, behält ihre eigenen Werte; bei jedem Feld, für das nur die entfernte Person einen Wert hatte, wird dieser Wert übertragen, damit nichts verloren geht.

## Verwandte Artikel {#related-articles}

- [Personen suchen](../people/searching-people.md) — erweiterte Suche, einschließlich der Kategorie Benutzerdefinierte Felder, und das Anzeigen benutzerdefinierter Felder als Spalten
- [Gespeicherte Listen](../people/lists.md) — eine Suche über benutzerdefinierte Felder speichern und live erneut ausführen
- [Anpassungen](./customizations.md) — das Paket schreiben, das Ihre Felder definiert und platziert
- [Rollen und Berechtigungen](./roles-permissions.md) — wer Felder definieren und Werte bearbeiten darf
- [Formulare erstellen](../forms/creating-forms.md) — für die Erfassung mehrerer Fragen, wenn ein vollständiges Formular besser passt als einzelne Felder
