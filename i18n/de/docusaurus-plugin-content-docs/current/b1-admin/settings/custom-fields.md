---
title: "Benutzerdefinierte Felder"
description: "Erfassen Sie zusätzliche Personendaten in B1 Admin, etwa Ablaufdaten von Hintergrundüberprüfungen oder Shirt-Größen, mit benutzerdefinierten Feldern, die in einem Anpassungspaket definiert werden, und durchsuchen Sie sie anschließend und filtern Sie danach."
---

# Benutzerdefinierte Felder

<div class="article-intro">

Mit **Benutzerdefinierte Felder** können Sie eigene Informationen in jedem Personendatensatz erfassen -- Dinge, für die B1 kein integriertes Feld hat, wie ein Ablaufdatum der Hintergrundüberprüfung, eine T-Shirt-Größe oder den Status eines Taufkurses. Sie definieren Personenfelder in einem [Anpassungspaket](./customizations.md), füllen einen Wert im Profil jeder Person aus und durchsuchen oder erstellen Listen anhand dieser Felder. Das ersetzt den früheren Umweg, ein Personenformular nur zum Speichern eines einzelnen Datenfelds anzulegen.

</div>

## Schulungsvideo

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, and Exporting in B1" next="Creating Groups and Adding Members in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Benutzerdefinierte Felder wurden in die Anpassungen verschoben
B1 Admin hat keinen eigenen Abschnitt **Benutzerdefinierte Felder** mehr in den Einstellungen, daher zeigt das Video eine ältere Ansicht. Personenfelder werden jetzt im Bereich **Anpassungen** definiert, genauso wie Felder bei Gruppen, Fonds, Spenden und anderen Datensätzen. Felder, die Ihre Gemeinde auf dem alten Bildschirm angelegt hat, wurden zusammen mit ihren Werten für Sie in ein Paket mit dem Namen **Benutzerdefinierte Personenfelder** übernommen. Alte Links zu **/settings/custom-fields** öffnen den Bereich Anpassungen.
:::

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gemeindeeinstellungen bearbeiten**, um die Seite Einstellungen zu öffnen, Anpassungspakete zu veröffentlichen und die Liste der Anreden zu speichern. Das Ausfüllen von Werten bei einer Person erfordert die Berechtigung **Personen bearbeiten**, und wer die Berechtigung **Personen anzeigen** hat, kann die Werte sehen. Siehe [Rollen & Berechtigungen](./roles-permissions.md).
- Überlegen Sie vorab, was Sie erfassen möchten und welcher Typ am besten passt (Text, eine Zahl, ein Datum, eine Ja/Nein-Antwort oder eine Auswahlliste).

</div>

## Anpassungen öffnen

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), wählen Sie **Einstellungen > Einstellungen** und klicken Sie in der linken Liste auf **Anpassungen**, um zu diesem Bereich zu scrollen. Er listet die Anpassungspakete Ihrer Gemeinde auf, jeweils mit Version, einem Schalter **Aktiviert** und Schaltflächen zum Bearbeiten, Anzeigen des Verlaufs, Herunterladen oder Löschen. Darunter stehen die Karte **Anreden**, die Karte **Mitgliedschaftsstatus** und der Schalter **Sicherheitsmodus**.

## Anreden

Die Karte **Anreden** im Bereich Anpassungen listet die Anreden auf, die im Feld **Anrede** angeboten werden, wenn jemand eine Person hinzufügt oder bearbeitet -- in B1 Admin und in der B1-App (dem Profil-Editor und dem Gästeanmeldeformular). Die Liste beginnt mit Mr, Mrs, Miss, Ms, Dr, Prof, Rev und Pastor.

1. Geben Sie eine Anrede in **Neue Anrede** ein (bis zu 10 Zeichen), zum Beispiel *Diakon* oder *Ältester*, und klicken Sie auf **Anrede hinzufügen**.
2. Um eine Anrede von der Liste zu nehmen, klicken Sie auf das **×** an ihrem Chip.
3. Klicken Sie auf **Speichern**. Eine Meldung *Anreden gespeichert.* bestätigt die Änderung. Wenn Sie eine Anrede hinzufügen, die bereits in der Liste steht, erscheint *Diese Anrede ist bereits in der Liste.*

:::tip
Das Feld Anrede akzeptiert weiterhin freie Eingaben, sodass Mitarbeitende und Mitglieder eine Anrede eingeben können, die nicht aufgelistet ist. Wenn Sie eine Anrede von der Liste entfernen, ändert das nichts an Personen, die sie bereits haben.
:::

## Mitgliedschaftsstatus

Jede Person hat einen **Mitgliedschaftsstatus**. B1 enthält sieben: Besucher, Gast, Regelmäßiger Teilnehmer, Mitglied, Mitarbeitende, Inaktiv und Verstorben. Diese integrierten Status bestimmen, wer im Mitgliederverzeichnis erscheint, wer Seiten für Mitglieder und Mitarbeitende öffnen kann und wessen Kontaktdaten andere Mitglieder sehen. Die Karte **Mitgliedschaftsstatus** im Bereich Anpassungen erlaubt es Ihnen, eigene Status hinzuzufügen und integrierte Status auszublenden, die Ihre Gemeinde nicht verwendet.

**Eigenen Status hinzufügen**

1. Geben Sie einen Namen in **Neuer Status** ein (bis zu 30 Zeichen), zum Beispiel *Op-Shop-Helfer* oder *Diakon*.
2. Wählen Sie, **Verhält sich wie**: Gast, Besucher, Regelmäßiger Teilnehmer, Mitglied, Mitarbeitende oder Inaktiv. Der neue Status folgt allen Regeln des gewählten Status. Ein Status, der sich wie Mitglied verhält, wird etwa im Mitgliederverzeichnis aufgeführt und kann Seiten für Mitglieder öffnen; einer, der sich wie Gast verhält, erscheint nie im Verzeichnis.
3. Klicken Sie auf **Status hinzufügen** und dann auf **Speichern**. Eine Meldung *Mitgliedschaftsstatus gespeichert.* bestätigt die Änderung.

Ihre Status erscheinen danach im Feld **Mitgliedschaftsstatus** im Bearbeitungsformular einer Person, bei der Massenbearbeitung, in der erweiterten Suche, in Bedingungen für Listen und Automatisierungen sowie als Statuschip bei der Person und in der Personenliste (in der Farbe des Status, dem er sich ähnlich verhält).

**Status umbenennen oder entfernen**

- Ändern Sie den Namen in seiner Zeile und klicken Sie auf **Speichern**. Alle Personen mit diesem Status werden auf den neuen Namen umgestellt.
- Ändern Sie **Verhält sich wie** und klicken Sie auf **Speichern**, um die Behandlung zu ändern. Angemeldete Personen erhalten die neuen Regeln bei ihrer nächsten Anmeldung.
- Klicken Sie auf das Papierkorbsymbol, um einen Status zu entfernen. Ein Status, den noch Personen haben, zeigt *In Verwendung* mit einer Anzahl und kann nicht entfernt werden; benennen Sie ihn um oder verwenden Sie die [Massenbearbeitung](../people/bulk-editing.md), um diesen Personen zuerst einen anderen Status zu geben.

**Integrierte Status ausblenden**

Schalten Sie den Schalter neben einem integrierten Status aus, um ihn auszublenden. Ein ausgeblendeter Status wird bei der Auswahl des Status einer Person ausgelassen (im Bearbeitungsformular und bei der Massenbearbeitung), aber:

- Personen, die ihn bereits haben, behalten ihn, und ihr Bearbeitungsformular zeigt ihn weiterhin an, sodass das Speichern einer Person ihren Status nie verändert.
- Die erweiterte Suche sowie die Bedingungen für Listen und Automatisierungen bieten ihn trotzdem an, sodass Sie diese Personen finden können.
- Er funktioniert überall sonst weiter (Verzeichnis, Seiten für Mitglieder, Kontaktdaten).

Gast und Besucher können nicht ausgeblendet werden, weil B1 sie neuen Personen automatisch zuweist. Integrierte Status können weder umbenannt noch entfernt werden.

## Ein Feld hinzufügen oder ändern

Personenfelder liegen im JSON eines Pakets unter `objects.person.fields`. Jedes Feld hat einen dauerhaften `key`, ein `label` (der Name, den die Mitarbeitenden sehen) und einen `type`:

| Typ | Was er enthält | Alter Typ bei Benutzerdefinierte Felder |
|---|---|---|
| `text` | Freier Kurztext | Textfeld |
| `number` | Eine ganze Zahl | Ganzzahl |
| `decimal` | Eine Zahl, die Dezimalstellen enthalten kann | Dezimalzahl |
| `date` | Ein Kalenderdatum | Datum |
| `boolean` | Eine Ja-oder-Nein-Antwort | Ja/Nein |
| `select` | Eine Auswahlliste (geben Sie die Optionen in `choices` an) | Mehrfachauswahl |

Ein deklariertes Feld wird nur angelegt. Das Paket muss außerdem festlegen, wo das Feld angezeigt wird (zum Beispiel bei den Angaben neben den Kontaktdaten der Person) und wo es bearbeitet wird (im Formular **Bearbeiten** der Person). [Anpassungen](./customizations.md) erklärt, wie das geht, mit vollständigen Beispielen zum Kopieren.

Um ein Feld zu den Feldern hinzuzufügen, die vom alten Bildschirm übernommen wurden:

1. Klicken Sie im Bereich Anpassungen auf die Schaltfläche **JSON bearbeiten** (Stift) des Pakets **Benutzerdefinierte Personenfelder**. Hatte Ihre Gemeinde nie benutzerdefinierte Felder, klicken Sie stattdessen auf **Paket hinzufügen** und beginnen Sie mit einem Startpaket oder einem der Beispiele.
2. Fügen Sie das Feld zu `objects.person.fields` hinzu und anschließend zum Slot `identity.details` von `person.overview` sowie zum Slot `custom.sections` von `person.edit`, so wie die bestehenden Felder dort aufgelistet sind.
3. Beheben Sie alle Fehler, die der Editor anzeigt (jeder nennt die genaue Stelle im JSON), und klicken Sie dann auf **Veröffentlichen**. Eine Meldung bestätigt die neue Version.

Um ein Feld umzubenennen, ändern Sie sein `label`, nicht seinen `key`: Werte werden über den Schlüssel gespeichert, daher wäre ein neuer Schlüssel leer.

:::tip
Sie müssen das JSON nicht selbst schreiben. Klicken Sie beim Paket auf **.json herunterladen**, geben Sie die Datei und die Seite [Anpassungen](./customizations.md) einem KI-Assistenten und beschreiben Sie das gewünschte Feld. Fügen Sie die Antwort in den Editor ein, der sie prüft, bevor etwas veröffentlicht wird.
:::

## Ein Feld für Mitglieder anzeigen {#showing-a-field-to-members}

Benutzerdefinierte Felder sind nur für Mitarbeitende bestimmt, sofern Sie sie nicht für Mitglieder öffnen. Um ein Personenfeld im eigenen Profil jedes Mitglieds in der B1-App anzuzeigen, fügen Sie `memberApp` im Paket zum Feld hinzu:

- `"memberApp": "view"` -- Mitglieder können ihren eigenen Wert sehen.
- `"memberApp": "edit"` -- Mitglieder können ihn auch ändern.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Veröffentlichen Sie das Paket, dann erscheint das Feld unter **Zusätzliche Informationen** im [Profil](../../b1-church/getting-started/editing-your-profile.md#additional-info) des Mitglieds. Wenn Ihre Gemeinde eine [Verzeichnis-Genehmigungsgruppe](../profile/approving-profile-changes.md) hat, gehen Änderungen der Mitglieder zuerst an diese Gruppe. Andernfalls werden sie sofort gespeichert.

:::warning
Ein Mitglied sieht immer seinen eigenen Wert in einem Feld, das Sie so markieren, selbst wenn Sie eingeschränkt haben, welche Mitarbeitenden es einsehen können. Markieren Sie keine Felder, die private Notizen von Mitarbeitenden enthalten.
:::

## Ein Feld entfernen

Löschen Sie das Feld aus dem Paket (zusammen mit den Stellen, an denen es angezeigt wird) und veröffentlichen Sie. Das Feld wird archiviert: Es verschwindet aus Profilen, Formularen und der Suche, aber seine gespeicherten Werte bleiben erhalten. Das Löschen eines ganzen Pakets funktioniert ebenso: Felder, die nur dieses Paket definiert hat, werden archiviert, und ihre Werte bleiben erhalten. Jedes Paket behält seinen Versionsverlauf, sodass **Verlauf / Zurücksetzen** eine frühere Version wiederherstellt.

## Werte bei einer Person ausfüllen

Jedes Feld wird dort angezeigt, wo sein Paket es platziert. Die Felder, die aus dem alten Bildschirm für benutzerdefinierte Felder übernommen wurden, stehen bei den integrierten Angaben im Datensatz jeder Person.

1. Öffnen Sie den Datensatz einer Person unter **Personen**.
2. Klicken Sie links im Profil, unterhalb der Kontaktdaten der Person, auf die Schaltfläche **Bearbeiten**.
3. Scrollen Sie zum Ende des Bearbeitungsformulars und füllen Sie einen Wert für jedes Feld aus. Jedes Feld zeigt die Eingabe, die zu seinem Typ passt -- eine Datumsauswahl bei Datumsfeldern, eine Ja/Nein-Auswahl bei Ja/Nein-Feldern, eine Auswahlliste bei Auswahlfeldern und so weiter.
4. Klicken Sie auf **Speichern**. Ihre Werte für benutzerdefinierte Felder werden zusammen mit den übrigen Angaben der Person gespeichert.

Zurück im Profil erscheint jedes Feld mit einem Wert unterhalb der Kontaktdaten der Person. Leere Felder bleiben ausgeblendet.

:::tip
Der klassische Anwendungsfall ist die Sicherheit ehrenamtlich Tätiger: Legen Sie ein **Datums**feld namens *Hintergrundüberprüfung läuft ab* an, erfassen Sie bei jeder ehrenamtlich tätigen Person das Datum und erstellen Sie dann eine [gespeicherte Liste](../people/lists.md), die jede Person markiert, deren Datum abgelaufen ist.
:::

## Nach benutzerdefinierten Feldern suchen und Listen erstellen

Benutzerdefinierte Felder sind vollständig durchsuchbar:

1. Öffnen Sie auf der Seite **Personen** die [erweiterte Suche](../people/searching-people.md).
2. Erweitern Sie die Kategorie **Benutzerdefinierte Felder**.
3. Aktivieren Sie das Feld, nach dem Sie filtern möchten, wählen Sie einen Operator und geben Sie einen Wert ein. Die angebotenen Operatoren richten sich nach dem Typ des Feldes:
   - **Textfeld** -- enthält, ist gleich, beginnt mit, endet mit.
   - **Ganzzahl / Dezimalzahl** -- ist gleich, größer als, größer oder gleich, kleiner als, kleiner oder gleich.
   - **Datum** -- ist gleich, nach (größer als), vor (kleiner als).
   - **Ja/Nein** -- ist gleich Ja oder Nein.
   - **Mehrfachauswahl** -- ist gleich einer der Optionen oder enthält eine davon.

Speichern Sie jede Suche über benutzerdefinierte Felder als [Liste](../people/lists.md). Listen sind Live-Abfragen, daher prüft eine Liste, die auf *Ablauf der Hintergrundüberprüfung ist vor heute* basiert, jede Person bei jedem Öffnen erneut -- ganz ohne manuelle Pflege.

## Ein benutzerdefiniertes Feld als Spalte anzeigen

Um die Werte eines Feldes für alle auf einmal zu sehen, fügen Sie es als Spalte auf der Seite **Personen** hinzu. Stellen Sie **Ansicht als** auf **Tabelle** um, klicken Sie im Seitenkopf auf das Symbol **Spalten auswählen**, wechseln Sie zum Reiter **Benutzerdefiniert** und aktivieren Sie das Feld. Der Wert jeder Person erscheint in einer eigenen Spalte neben den integrierten Spalten. Siehe [Benutzerdefinierte Felder als Spalten anzeigen](../people/searching-people.md#showing-custom-fields-as-columns).

## Benutzerdefinierte Felder exportieren

Die Schaltfläche **Exportieren** auf der Seite **Personen** enthält Ihre benutzerdefinierten Felder. Die Datei `people.csv` bekommt für jedes Feld eine Spalte, die nach den Standardspalten steht und deren Kopfzeile der Name des Feldes ist. Datumsangaben werden als Kurzdatum geschrieben, Ja/Nein-Antworten als *Ja* oder *Nein* und Antworten bei Mehrfachauswahl als Bezeichnung der Option. Siehe [Aus der Seite Personen exportieren](../people/exporting-data.md#exporting-from-the-people-page).

## Ein benutzerdefiniertes Feld aus einem Workflow setzen

Ein [Workflow](../serving/workflows.md)-Schritt kann ein benutzerdefiniertes Feld für Sie ausfüllen. Fügen Sie dem Schritt eine Aktion **Feld setzen** hinzu, wählen Sie das Feld unter **Benutzerdefinierte Felder** und legen Sie den Wert fest. Das Wertfeld passt sich dem Typ des Feldes an: Ein Ja/Nein-Feld bietet **Ja** und **Nein**, und ein Feld mit Mehrfachauswahl bietet seine Optionen an. Siehe [Ein Feld setzen](../serving/workflows.md#setting-a-field).

Wenn Sie ein benutzerdefiniertes Feld löschen, das eine Aktion **Feld setzen** verwendet, setzt diese Aktion nichts mehr. Der Schritteditor markiert sie mit *Dieses benutzerdefinierte Feld existiert nicht mehr, daher wird nichts gesetzt. Wählen Sie ein anderes Feld.*

## Was beim Zusammenführen passiert

Wenn Sie [zwei Personendatensätze zusammenführen](../people/adding-people.md), werden die Werte benutzerdefinierter Felder automatisch übernommen. Die Person, die Sie behalten, behält ihre eigenen Werte; bei jedem Feld, für das nur die entfernte Person einen Wert hatte, wird dieser Wert übernommen, damit nichts verloren geht.

## Verwandte Artikel

- [Personen suchen](../people/searching-people.md) -- erweiterte Suche, einschließlich der Kategorie Benutzerdefinierte Felder, und die Anzeige benutzerdefinierter Felder als Spalten
- [Gespeicherte Listen](../people/lists.md) -- eine Suche über benutzerdefinierte Felder speichern und live erneut ausführen
- [Anpassungen](./customizations.md) -- das Paket schreiben, das Ihre Felder definiert und platziert
- [Rollen & Berechtigungen](./roles-permissions.md) -- wer Felder definieren und Werte bearbeiten darf
- [Formulare erstellen](../forms/creating-forms.md) -- für Datenerfassung mit mehreren Fragen, bei der ein vollständiges Formular besser passt als einzelne Felder
