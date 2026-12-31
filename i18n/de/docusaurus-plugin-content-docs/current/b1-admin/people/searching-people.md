---
title: "Personen suchen"
description: "Durchsuchen Sie das Personenverzeichnis in B1 Admin nach Namen, sortieren und wählen Sie Spalten in der Tabellenansicht, erstellen Sie Filter mit der erweiterten Suche und exportieren Sie Treffer als CSV."
---

# Personen suchen

<div class="article-intro">

Die Seite **People** zeigt Ihr Gemeindeverzeichnis als durchsuchbare Liste von Haushalten oder als sortierbare Tabelle einzelner Personen. Sie finden schnell jede Person in Ihrer Gemeinde, bestimmen, welche Informationen angezeigt werden, und exportieren Ihre Ergebnisse. Effizientes Suchen ist für alltägliche Verwaltungsaufgaben wie das Nachverfolgen von Gästen, das Erstellen von Kontaktlisten und die Pflege von Mitgliederdatensätzen unverzichtbar.

</div>

## Schulungsvideo

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, Personen anzuzeigen. Falls Sie sich über Ihre Zugriffsebene nicht sicher sind, lesen Sie [Rollen & Berechtigungen](roles-permissions.md).
- Ihr Gemeindeverzeichnis sollte Personen enthalten. Wenn Sie noch niemanden hinzugefügt haben, lesen Sie [Personen hinzufügen](adding-people.md) oder [Daten importieren](importing-data.md).

</div>

## Haushalte und Tabellenansichten

Die Seite People listet Ihr Verzeichnis nach **Haushalten** alphabetisch gruppiert auf. Jede Zeile zeigt die Fotos des Haushalts, seinen Namen (zum Beispiel „The Smith Family“) und die Namen aller Mitglieder. Klicken Sie auf einen Haushalt, um das Profil des Haushaltsvorstands zu öffnen, oder auf den Namen eines Mitglieds, um diese Person zu öffnen. Eine Anzeige oberhalb der Liste zeigt, wie viele Haushalte und Personen angezeigt werden.

Nutzen Sie den Umschalter **View as** oberhalb der Liste, um zwischen **Households** und **Table** zu wechseln. Die Ansicht **Table** zeigt eine Person pro Zeile und ist der Ort, an dem Sie sortieren und Spalten auswählen können (siehe unten). B1 merkt sich Ihre Auswahl auf diesem Gerät.

In der Ansicht **Table** erscheint der Mitgliedschaftsstatus jeder Person unter ihrem Namen; jeder der sieben Status hat seine eigene Farbe, dieselbe, die auch im Profil der Person verwendet wird. Wer als Haushaltsrolle **Child** hat, zeigt neben dem Status zusätzlich ein Schlagwort **Child**. Um jemanden als Kind zu kennzeichnen, legen Sie seine Rolle im [Haushaltspanel](./adding-people.md#managing-households) auf seinem Profil fest.

Standardmäßig lädt die Seite den ersten Teil Ihres Verzeichnisses. Haben Sie mehr Personen, klicken Sie unterhalb der Liste auf **Show All Members**, um alle zu laden.

### Inaktive und verstorbene Personen

Personen mit dem Mitgliedschaftsstatus **Inactive** oder **Deceased** werden standardmäßig nicht auf der Seite People angezeigt, damit die Liste die Personen zeigt, mit denen Sie heute arbeiten. Um sie zu sehen, aktivieren Sie **Include inactive and deceased** neben dem Umschalter **View as**. B1 merkt sich diese Einstellung auf diesem Gerät.

Lässt eine Suche passende inaktive oder verstorbene Personen aus, weist eine Zeile oberhalb der Ergebnisse darauf hin, zum Beispiel **3 inactive or deceased people also match**. Klicken Sie auf **Show**, um sie einzubeziehen. Eine Suche oder gespeicherte Liste, die selbst nach dem Mitgliedschaftsstatus filtert, etwa eine Liste **Inactive**, zeigt immer die Status, die sie anfordert.

## Schnellsuche

Das Feld **Find a household or person** oben auf der Seite People hilft Ihnen, Mitglieder in Echtzeit zu finden:

1. Klicken Sie oben auf der Seite People in das **Suchfeld**.
2. Beginnen Sie, einen Namen einzugeben.
3. Die Ergebnisse werden während der Eingabe automatisch gefiltert (es gibt eine kurze Verzögerung von etwa einer halben Sekunde, damit die Suche nicht bei jedem Tastendruck ausgelöst wird).
4. Die Liste darunter aktualisiert sich und zeigt nur die passenden Ergebnisse.

Klicken Sie auf **Clear** (unterhalb des Suchfelds), um die Suche zurückzusetzen und wieder Ihr gesamtes Verzeichnis anzuzeigen.

:::tip
Sie müssen nicht die Enter-Taste drücken. Die Suche läuft automatisch, sobald Sie aufhören zu tippen.
:::

## Ergebnisse sortieren

In der Ansicht **Table** sind Personen nach Nachname und dann Vorname sortiert. Sie können das Verzeichnis anders sortieren, indem Sie auf eine beliebige Spaltenüberschrift klicken:

1. Klicken Sie auf eine **Spaltenüberschrift** (zum Beispiel **Name** oder **Email**), um nach dieser Spalte zu sortieren.
2. Klicken Sie erneut auf dieselbe Überschrift, um die Sortierreihenfolge umzukehren.

Der erste Klick sortiert die Spalte aufsteigend (A bis Z, vom Jüngsten zum Ältesten, frühestes Datum zuerst), und der Pfeil neben der Überschrift zeigt die Richtung an. Personen ohne Wert in dieser Spalte stehen immer am Ende. So finden Sie Personen leicht alphabetisch, nach Alter oder nach einer anderen sichtbaren Spalte. B1 merkt sich die Sortierung auf diesem Gerät, sodass die Tabelle nach einem Neuladen oder späteren Aufrufen der Seite gleich sortiert bleibt.

## Spalten anpassen {#customizing-columns}

Nicht jede Information muss gleichzeitig sichtbar sein. Sie können festlegen, welche Spalten in der Tabelle erscheinen:

1. Klicken Sie im Seitenkopf von People auf das Symbol **Select columns**. (Spalten gelten für die Ansicht **Table**, daher wechselt die Seite beim Aktivieren einer Spalte auch zur Ansicht **Table**.)
2. Aktivieren oder deaktivieren Sie Spalten, um sie ein- oder auszublenden. Der Reiter **Standard** bietet:
   - **Photo** und **Display Name** (standardmäßig angezeigt)
   - **Last Name**, **First Name** und **Middle Name**
   - **Address**, **City**, **State/Province** und **Zip/Postal**
   - **Primary Email** und **Primary Phone** (die Mobilnummer oder, wenn keine Mobilnummer vorhanden ist, die Festnetz- oder Geschäftsnummer)
   - **Birth Date**, **Birthday (No Year)** und **Age**
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status** und **Anniversary**
   - **Name Tag Notes**
   - **Date Added** -- wann der Datensatz der Person angelegt wurde
   - **Has Login**, **Login Email** und **Login Created** -- ob die Person ein B1-Konto hat, die E-Mail-Adresse, mit der sie sich anmeldet, und das Datum, an dem sie das Konto erstellt hat, das früher liegen kann als der Tag, an dem sie Ihrer Gemeinde beigetreten ist (nur verfügbar, wenn Sie Personen einsehen dürfen)
   - **Delete Option** -- fügt jeder Zeile ein Löschsymbol hinzu (wird nur angeboten, wenn Sie Personen bearbeiten dürfen)
   **Donor Number** ist standardmäßig deaktiviert. Aktivieren Sie es, wenn Ihre Gemeinde ihre Geber nummeriert, und klicken Sie auf die Überschrift, um danach zu sortieren.
3. Die Tabelle aktualisiert sich sofort entsprechend Ihrer Auswahl. Klicken Sie auf **Done** (oder **Close**), um den Dialog **Select Columns** zu schließen. B1 merkt sich Ihre Spalten auf diesem Gerät.

### Benutzerdefinierte Felder als Spalten anzeigen {#showing-custom-fields-as-columns}

Die Spaltenauswahl hat zwei Reiter: **Standard** enthält die oben aufgeführten integrierten Spalten, und **Custom** enthält Ihre [benutzerdefinierten Felder](../settings/custom-fields.md) der Gemeinde sowie die Fragen aus allen Formularen für Personen. Aktivieren Sie auf dem Reiter **Custom** ein benutzerdefiniertes Feld, um es als Spalte hinzuzufügen; der Wert jeder Person für dieses Feld erscheint dann in der Tabelle. Werte werden genauso dargestellt wie im Profil der Person: Ja/Nein-Felder zeigen *Yes* oder *No*, Multiple-Choice-Felder zeigen die Bezeichnung der Option, und Datumswerte werden als Kurzdatum angezeigt. Personen ohne Wert für das Feld haben eine leere Zelle.

## Suchergebnisse exportieren

Sie können Ihre aktuellen Suchergebnisse jederzeit als CSV-Datei herunterladen:

1. Wenden Sie die gewünschten Suchen oder Filter an.
2. Klicken Sie im Seitenkopf von People auf die Schaltfläche **Export**.
3. Eine CSV-Datei wird auf Ihren Computer heruntergeladen, die Sie in Excel, Google Sheets oder einer anderen Tabellenkalkulation öffnen können.

Weitere Details zum Exportieren finden Sie unter [Daten exportieren](./exporting-data.md).

:::tip
Für komplexere Abfragen – etwa alle, die in den letzten drei Monaten nicht anwesend waren – probieren Sie die Funktion [AI Search](./ai-search.md), mit der Sie in einfacher Sprache suchen können.
:::

## Erweiterte Suche {#advanced-search}

Die erweiterte Suche ermöglicht präzise Filter durch die Kombination mehrerer Bedingungen. Öffnen Sie sie, indem Sie auf der Seite People unterhalb des Suchfelds auf **Advanced** klicken, dann eine Kategorie aufklappen und die Felder aktivieren, nach denen Sie filtern möchten (Sie können auf den Feldnamen oder sein Kontrollkästchen klicken), und für jedes Feld einen Operator und einen Wert wählen. Zu den Kategorien gehören **Names**, **Demographics** (einschließlich **Grade** und **School**), **Contact Information**, **Membership & Groups** (Mitgliedschaftsstatus, Campus, Erfassungsdatum, Has Login, Gruppenmitgliedschaft und Gruppenkategorie), **Activity** (Spenden und Anwesenheit) und **Custom Fields**.

Es gibt keine Suchschaltfläche: Die Ergebnisse aktualisieren sich etwa eine halbe Sekunde, nachdem Sie einen Filter ändern, und Personen müssen jeden aktivierten Filter erfüllen. Die aktivierten Filter erscheinen als Chips oberhalb der Kategorien – klicken Sie auf das **x** eines Chips, um diesen Filter zu entfernen, oder auf **Clear All**, um alle zu entfernen. Klicken Sie erneut auf **Advanced**, um das Panel auszublenden.

**Membership Status** erlaubt es, mehrere Status gleichzeitig auszuwählen. Wählen Sie **is any of**, um Personen mit einem der markierten Status zu finden (zum Beispiel Mitglieder und regelmäßige Teilnehmer zusammen), oder **is none of**, um alle außer diesen Status zu finden (zum Beispiel alle, die kein Gast sind). **Grade** funktioniert genauso, mit **is any of** / **is none of** und einer Liste der Klassenstufen; **School** ist ein Textfilter.

**Group Category** (unter **Membership & Groups**, direkt nach **Group Member**) findet alle, die in einer Gruppe einer Kategorie sind. Wählen Sie eine Kategorie, etwa Homegroups, mit **is member of**, oder verwenden Sie **is not member of**, um Personen zu finden, die in keiner dieser Gruppen sind. Dieser Filter erscheint nur, wenn Sie Gruppenmitglieder sehen können und die Gruppen Ihrer Gemeinde Kategorien haben. Dienstteams werden nicht als Kategorien aufgeführt.

**Birth Month** und **Anniversary Month** enthalten die Option **This month**. Eine [gespeicherte Liste](./lists.md), die sie nutzt, folgt immer dem Kalender; eine Liste „Birthdays this month“ zeigt also Dezember-Geburtstage im Dezember, ohne dass sie bearbeitet werden muss.

Um neue Personen zu finden, öffnen Sie **Membership & Groups** und aktivieren Sie **Date Added**. Der Filter beginnt mit **in the last N days** und dem Wert 30, sodass Sie mit einem Klick alle finden, die im letzten Monat hinzugefügt wurden; ändern Sie die Anzahl der Tage oder wechseln Sie zu *equals / after / before*, um ein Datum auszuwählen. **Birth Date** und **Anniversary** bieten ebenfalls **in the last N days** an. Date Added wird nur für Personen erfasst, die seit Ende Oktober 2026 angelegt wurden; Personen, die früher hinzugefügt wurden, haben kein Datum, daher findet dieser Filter sie nicht.

**Has Login** (unter **Membership & Groups**) findet Personen, die ein B1-Konto haben (**Yes**), oder solche, die noch keines haben (**No**). Speichern Sie die Suche **No** als [Liste](./lists.md), um festzuhalten, wer noch eine Einladung braucht. Sie erscheint nur, wenn Sie Personen einsehen dürfen.

### Personen finden, die nicht gespendet haben

Aktivieren Sie unter **Activity** das Feld **Member Donations** und klicken Sie auf **Configure**. Wählen Sie im Feld **Type**:

- **has donated (in general)** oder **has donated to** (wählen Sie einen **Fund**), um Geber zu finden, oder
- **has not donated (in general)** oder **has not donated to** (wählen Sie einen **Fund**), um Personen ohne Spenden im Zeitraum zu finden.

Legen Sie die Zeiträume **From** und **To** fest und klicken Sie auf **Save**. Der Filter-Chip lautet bei den Optionen „has not“ *Not donated: ...*. Sie können ihn als dauerhaft aktualisierte [Liste](./lists.md) speichern, zum Beispiel „Regelmäßige Teilnehmer, die dieses Jahr nicht gegeben haben“. **Member Donations** erscheint nur für Mitarbeitende, die Spenden einsehen können.

Die Kategorie **Custom Fields** listet die [benutzerdefinierten Felder](../settings/custom-fields.md) Ihrer Gemeinde auf – die Personenfelder, die Ihre Gemeinde in einem [Anpassungspaket](../settings/customizations.md) definiert, um eigene Informationen zu erfassen (etwa ein Ablaufdatum einer Hintergrundprüfung). Die angebotenen Operatoren richten sich nach dem Typ jedes Feldes: Textfelder unterstützen *contains / equals / starts with / ends with*, Zahlenfelder die Vergleichsoperatoren, Datumsfelder *equals / after / before*, und Ja/Nein- sowie Multiple-Choice-Felder lassen Sie einen Wert auswählen. Jedes Feld, nach dem Sie hier filtern können, lässt sich als dauerhaft aktualisierte [Liste](./lists.md) speichern.

## Mögliche Duplikate {#possible-duplicates}

Mitarbeitende, die Personen bearbeiten dürfen, sehen eine Schaltfläche **Possible duplicates** in der Zeile der gespeicherten Listen, neben **Everyone**. Klicken Sie darauf, um Datensatzpaare zu sehen, die dieselbe Person sein könnten. B1 führt zwei Personen als mögliche Duplikate auf, wenn sie denselben Vornamen und dieselbe E-Mail-Adresse oder Telefonnummer haben oder denselben Vornamen, Nachnamen und dasselbe Geburtsdatum. (Eine gemeinsame Festnetznummer oder E-Mail-Adresse allein reicht nicht, daher werden Ehepartner und Kinder nicht aufgeführt.)

Jedes Paar zeigt Name, E-Mail-Adresse, Telefonnummer, Geburtsdatum und das Datum der **Added** beider Personen sowie das Merkmal der Übereinstimmung (zum Beispiel *Same email, phone*). Klicken Sie auf einen Namen, um den Datensatz dieser Person zu öffnen.

1. Klicken Sie neben einem Paar auf **Merge**.
2. Der Zusammenführungsdialog öffnet sich, wobei der zuerst angelegte Datensatz als zu behaltender festgelegt ist (wenn eine der beiden Personen Ihr eigener Datensatz ist, wird stattdessen Ihrer behalten).
3. Lösen Sie alle Felder, in denen sich beide Datensätze unterscheiden, und klicken Sie dann auf **Confirm**.

Beim Zusammenführen wird alles aus dem anderen Datensatz auf den behaltenen übertragen. Die Liste wird nach Abschluss der Zusammenführung neu geladen. Werden keine Paare gefunden, zeigt die Seite „No possible duplicates found“. Klicken Sie auf **Everyone**, um zu Ihrem Verzeichnis zurückzukehren.

:::tip
Prüfen Sie nach einem großen [Import](./importing-data.md) **Possible duplicates**, um Personen zu finden, die doppelt erfasst wurden. Um neue Duplikate beim Hinzufügen zu verhindern, siehe [Warnungen bei Duplikaten](./adding-people.md#duplicate-warnings).
:::

## Suchen als Listen speichern

Nach einer Suche mit mindestens einem Ergebnis erscheint im Seitenkopf von People die Schaltfläche **Save as List** (für Mitarbeitende, die Personen bearbeiten dürfen). Klicken Sie darauf, um Ihre aktuelle Abfrage unter einem Namen und optional einer Kategorie zu speichern, damit Sie sie in künftigen Sitzungen sofort wieder laden können. Weitere Details finden Sie unter [Gespeicherte Listen](./lists.md).
