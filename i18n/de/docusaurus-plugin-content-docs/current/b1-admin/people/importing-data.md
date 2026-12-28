---
title: "Daten importieren"
description: "Übernehmen Sie in B1 Admin bestehende Personen-, Gruppen-, Anwesenheits- und Spendendaten mit dem Werkzeug B1 Transfer oder exportieren Sie jederzeit eine Sicherung Ihrer Daten."
---

# Daten importieren

<div class="article-intro">

Das Werkzeug B1 Transfer macht es einfach, Ihre vorhandenen Daten in B1 zu übernehmen -- ob Sie mit einer Tabelle neu beginnen, von einer anderen Software für Gemeindeverwaltung wechseln oder Spendendaten importieren. Sie können es außerdem jederzeit nutzen, um Ihre Daten zu exportieren oder zu sichern.

</div>

## Einführungsvideo

<YouTube id="5oxL7aHosrw" title="Ihre Personendatenbank in B1 importieren" next="Personen suchen und Listen in B1 erstellen" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit Zugriff auf **Einstellungen**.
- Exportieren Sie Ihre Daten aus dem bisherigen System und halten Sie sie bereit, bevor Sie beginnen.
- Dieses Werkzeug ist für die erste Datenübernahme gedacht. Wenn Sie B1 bereits seit einiger Zeit nutzen, kann ein erneuter Import doppelte Datensätze erzeugen.

</div>

## Auf das Transfer-Werkzeug zugreifen

1. Melden Sie sich bei **B1 Admin** an.
2. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Einstellungen** auf und klicken Sie auf **Einstellungen**.
3. Klicken Sie im linken Einstellungsmenü unter dem Namen Ihrer Kirche auf den Link **Import/Export**.
4. Dies öffnet das Werkzeug **B1 Transfer** in einem neuen Tab unter [transfer.b1.church](https://transfer.b1.church).

Das Transfer-Werkzeug führt Sie durch vier Schritte: Quelle, Vorschau, Ziel und Übertragung.

---

## Schritt 1 -- Ihre Quelle wählen

Wählen Sie, woher Ihre Daten stammen, oder klicken Sie auf **Detect format from file**, und lassen Sie das Werkzeug ein Format vorschlagen.

- **B1-Datenbank** — Liest direkt aus einer B1-Kirche. Wählen Sie **Hosted B1** oder **My own server**, melden Sie sich an und klicken Sie dann auf **Load this church's data**. Siehe [Wechsel zwischen Hosted B1 und Ihrem eigenen Server](#moving-servers).
- **B1 Backup** — Die Datei `.sqlite` aus einem B1-Backup-Export. Wenn Sie sie in die **B1-Datenbank** laden, wird wiederhergestellt, was das Backup enthält, mit Ausnahme wiederkehrender Gaben (siehe [Was das Backup enthält](./exporting-data.md#b1-backup-contents)). Ist die Datei beschädigt oder kein B1-Backup, meldet das Werkzeug dies, und es wird nichts importiert. Um das Werkzeug zuerst auszuprobieren, nutzen Sie den Link, um eine Beispielkirche herunterzuladen.
- **Eigene CSV / Excel** — Jede CSV- oder Excel-Datei mit Personendaten. Nach dem Hochladen ordnen Sie Ihre Spalten den B1-Feldern zu, bevor der Import fortgesetzt wird.
- **B1 Import Zip** — Eine ZIP-Datei mit CSV-Dateien im älteren B1-Format. Verwenden Sie sie, um einen Export wiederherzustellen, der vor dem 23. Dezember 2026 erstellt wurde, als Backups zu einer einzigen `.sqlite`-Datei wurden. Diese ZIP-Dateien enthalten keine Notizen, Kampagnen, Zusagen oder wiederkehrenden Gaben.
- **Breeze** — Personen, Tags (als Gruppen), Spenden und Notizen.
- **Planning Center** — Personen, Haushalte und Spenden.
- **Tithe.ly** — Personen, Transaktionen und Gruppen.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** und **TouchPoint** — Personen und Spenden.

Sie können Ihre Dateien per Drag & Drop in den Upload-Bereich ziehen oder darauf klicken, um sie auszuwählen. Wählen Sie bei den anderen Plattformen die Dateien für Personen und Spenden **zusammen** aus; sie müssen nicht vorher gezippt werden. Kann eine Datei nicht gelesen werden, zeigt das Werkzeug die Fehlermeldung an, statt von vorne zu beginnen.

---

## Schritt 1b -- Felder zuordnen (nur bei eigener CSV / Excel)

Wenn Sie **Eigene CSV / Excel** gewählt haben, zeigt das Werkzeug nach dem Hochladen Ihrer Datei einen Bildschirm zur Feldzuordnung, bevor es zur Vorschau geht.

Jede Spalte Ihrer Datei ist zusammen mit einem Beispielwert aufgelistet. Wählen Sie für jede Spalte im Auswahlfeld das passende B1-Feld. Das Werkzeug erkennt gängige Spaltennamen wie "Vorname", "E-Mail" oder "Postleitzahl" automatisch, Sie sollten aber jede Zeile prüfen und alles korrigieren, was übersehen wurde.

Verfügbare B1-Felder sind unter anderem:

- Vorname, Nachname, zweiter Vorname, Rufname, Anzeigename, Anrede/Titel, Suffix
- E-Mail, Telefon (privat), Telefon (mobil), Telefon (geschäftlich)
- Adresszeile 1, Adresszeile 2, Ort, Bundesland, Postleitzahl
- Geburtsdatum, Hochzeitstag, Geschlecht, Familienstand, Mitgliedsstatus
- Haushaltsrolle (Haupt, Partner/in, Kind), Klassenstufe
- Hinweise für Namensschilder – Allergien und andere kurze Hinweise, die auf Namensschildern gedruckt werden, bis zu 20 Zeichen. Längere Hinweise werden gekürzt; die Vorschau warnt Sie und zeigt, was übrig bleibt.
- Haushalts-/Familienname — Personen mit demselben Wert hier werden in einem Haushalt zusammengefasst. Ordnen Sie diese Spalte zu, wenn Familien zusammenbleiben sollen; ein gemeinsamer Nachname reicht nicht aus, und wer keinen Wert hat, bekommt einen eigenen Haushalt
- Gruppenname -- ordnet die Person anhand des Namens einer Gruppe zu
- **Benutzerdefiniertes Feld (Zuordnung nach Name)** -- speichert die Spalte in einem Ihrer [benutzerdefinierten Personenfelder](../settings/custom-fields.md) der Kirche. Ein Feld **Name des B1-Felds** erscheint, das mit der Spaltenüberschrift vorausgefüllt ist. Ändern Sie es auf den Namen des Feldes, genau so, wie er in B1 erscheint (Groß- und Kleinschreibung spielt keine Rolle).
- **Formularantwort (benutzerdefiniertes Feld)** -- speichert den Wert dieser Spalte als benutzerdefiniertes Feld am Datensatz der Person. Wenn Sie diese Option verwenden, werden Sie aufgefordert, dem Formular einen Namen zu geben.

Datumsangaben können in gängigen Formaten wie `17.9.1994` vorliegen und werden automatisch umgewandelt. Bei benutzerdefinierten Feldern akzeptieren Ja/Nein-Felder Werte wie Ja, Nein, J, N, Wahr, Falsch, 1 und 0, und Auswahlfelder mit mehreren Optionen akzeptieren entweder den Text der Auswahl oder deren Wert.

:::info
Legen Sie Ihre benutzerdefinierten Personenfelder in B1 Admin (in einem [Anpassungspaket](../settings/customizations.md)) an, bevor Sie importieren. Wenn der Import abgeschlossen ist, listet der Schritt **Benutzerdefinierte Felder** alle Spaltennamen auf, die zu keinem B1-Feld passen, und zählt Werte, die nicht zum Typ des Feldes passen. Diese Werte werden übersprungen, der übrige Import wird trotzdem vollständig abgeschlossen.
:::

Spalten, die Sie nicht importieren möchten, können Sie auf **(Überspringen)** setzen. Mindestens ein Namensfeld (Vorname oder Nachname) muss zugeordnet sein, bevor Sie fortfahren können.

Klicken Sie auf **Zuordnung bestätigen & importieren**, um zur Vorschau zu gelangen.

---

## Schritt 2 -- Ihre Daten prüfen

Nach dem Hochladen zeigt das Werkzeug eine Vorschau aller Daten, die importiert werden. Nutzen Sie die Reiter, um jede Datenart zu prüfen:

- **Personen** -- nach Haushalt aufgelistet, mit Fotos, falls enthalten.
- **Gruppen** -- nach Standort, Gottesdienst, Zeit und Kategorie geordnet.
- **Anwesenheit** -- Sitzungsdaten, Gruppen und Besuchszahlen.
- **Spenden** -- Stapel, Fonds, Spender und Beträge.
- **Formulare** -- Formularnamen und Inhaltstypen.

Oberhalb der Reiter zählt das Werkzeug die gelesenen **People**, **Households**, **Groups**, **Gifts**, **Attendance** und **Forms** und führt eine Reihe von Prüfungen aus. Ein grünes Feld bedeutet, dass nichts die Übertragung blockiert; ein gelbes Feld listet die Prüfungen auf, die Aufmerksamkeit brauchen (zum Beispiel Gaben, deren Spender nicht in der Datei ist), und wie viele Personen möglichen Dubletten voneinander ähneln. Eine Gabe mit einem Problem, etwa einem fehlenden Betrag oder Fondsbeträgen, die nicht die Gesamtsumme ergeben, wird mit Betrag, Datum, Spender, Stapel und Fonds genannt, damit Sie sie finden. Stammen die Gaben aus der **B1-Datenbank**, korrigieren Sie sie in B1 Admin und beginnen Sie dann wieder beim ersten Schritt. Außerdem nennt es Spalten mit Daten, die B1 nicht speichert. Bewahren Sie deshalb Ihre Originaldatei auf. Enthält die Datei Gaben, zeigt **Giving summary** die Summen nach Währung, damit Sie sie mit Ihrem alten System vergleichen können.

Öffnen Sie **Review and repair records**, um Probleme zu beheben, ohne Ihre Datei zu bearbeiten. Änderungen hier betreffen nur diese Übertragung:

- **Find a person** sucht nach Name, E-Mail oder ID. Klicken Sie auf **Possible duplicates**, um nur Personen anzuzeigen, die jemandem in der Datei ähnlich sehen.
- Bearbeiten Sie den **First name**, **Last name**, **Email** oder **Household key** einer Person (Personen mit demselben Schlüssel werden in einen Haushalt gelegt) oder klicken Sie auf **Exclude**, um sie auszulassen. Das Ausschließen einer Person lässt auch ihre Gaben, Anwesenheiten, Gruppenmitgliedschaften und Formulareinreichungen aus.
- **Clean email and phone spacing** entfernt überflüssige Leerzeichen und schreibt E-Mail-Adressen klein.
- Wenn die Datei Standorte enthält, wählen Sie einen **Campus** und klicken Sie auf **Keep only this campus's people and related records**, um nur einen Standort zu übertragen. Anonyme Gaben werden ausgelassen; gemeinsame Einstellungen wie Fonds bleiben erhalten.
- Für Gaben, deren Spender nicht in der Datei ist, wählen Sie unter **Assign all gifts for missing donor** eine Person aus, um ihr diese Gaben zuzuordnen.
- **Reset review edits** macht alle oben genannten Änderungen rückgängig.

Bei einer sehr großen Gemeinde zeigt jeder Reiter nur den Anfang der Datensätze. Alle sind trotzdem in der Übertragung enthalten.

Um zu prüfen, dass die Daten die Übertragung unbeschadet überstehen, klicken Sie auf **Test B1 backup**. Das Werkzeug schreibt eine B1-Backup-Datei in Ihren Browser, liest sie wieder ein und meldet jede Abweichung bei Anzahlen oder Gabensummen. Klicken Sie auf **Download test backup**, um diese Datei zu behalten.

Prüfen Sie dies sorgfältig, bevor Sie fortfahren. Wenn etwas nicht stimmt, klicken Sie auf **Neu beginnen** und korrigieren Sie Ihre Quelldatei.

---

## Schritt 3 -- Ihr Ziel wählen

Entfernen Sie unter **Data to include** die Haken bei allem, was Sie nicht übertragen möchten: **People & Households**, **Groups & Members**, **Attendance**, **Donations** oder **Forms & Submissions**. Wählen Sie dann unter **Send it to**, wohin die Daten sollen:

- **B1-Datenbank** — Importiert direkt in eine B1-Kirche, auf Hosted B1 oder Ihrem eigenen Server. Nach der Anmeldung prüft das Werkzeug Ihre aktuellen B1-Datensätze und zeigt **Review changes to** mit dem Namen Ihrer Kirche (siehe [Abgleich mit vorhandenen Personen prüfen](#reviewing-matches)), dann eine abschließende Anzahl der Datensätze, die hinzugefügt werden. Klicken Sie auf **Start Transfer**, um zu bestätigen.
- **B1 Backup** — Lädt Ihre Daten, einschließlich Fotos, als eine `.sqlite`-Datei herunter, die sich später wiederherstellen lässt. Die Datei ist nicht verschlüsselt, bewahren Sie sie daher vertraulich auf. Siehe [Daten exportieren](./exporting-data.md#full-data-export-from-settings).
- **Breeze-Export-ZIP** -- Wandelt Ihre Daten in das Breeze-Format um.
- **Planning-Center-ZIP** -- Wandelt Ihre Daten in das Planning-Center-Format um.
- **Tithe.ly Export** und **CCB / Pushpay Export** — Konvertieren Sie Ihre Daten in das Format dieser Systeme.

Eine Spende, die auf mehrere Fonds aufgeteilt ist, wird in den Dateien für Breeze, Tithe.ly sowie CCB / Pushpay als eine Zeile pro Fonds geschrieben, jeweils mit dem Betrag dieses Fonds.

### Abgleich mit vorhandenen Personen prüfen {#reviewing-matches}

Wenn Sie in die **B1 Database** importieren, vergleicht das Werkzeug jede eingehende Person mit den Personen, die bereits in B1 sind, und listet wahrscheinliche Treffer unter **Review possible duplicates** auf. Jede Zeile zeigt die eingehende und die vorhandene Person nebeneinander (Name, E-Mail, Telefonnummern, Adresse, Geburtstag und Haushalt) sowie das, worüber sie übereinstimmen. Ein Geburtstag, der nicht übereinstimmt, wird orange markiert. Wählen Sie für jede eingehende Person:

- **Keep both** (der Standard) — fügt die eingehende Person als neue Person hinzu.
- **Link existing** — verwendet die vorhandene B1-Person und ihren Haushalt, statt eine neue anzulegen. Ihre Gaben, Anwesenheiten und anderen Datensätze werden dieser Person zugeordnet, und neue Verwandte und Abholkontakte in der Datei werden dem Haushalt dieser Person hinzugefügt. Sind verknüpfte Verwandte in verschiedenen B1-Haushalten, wählen Sie aus, welcher verwendet werden soll.
- **Merge blank fields** — verknüpft wie **Link existing** und ergänzt außerdem Telefon, E-Mail oder Geburtstag der vorhandenen Person, wo B1 keine hat. Nichts, was bereits in B1 steht, wird überschrieben, und Werte benutzerdefinierter Felder werden nicht verändert.
- **Skip and exclude related records** — lässt die Person zusammen mit ihren Gaben und anderen Datensätzen aus.

**Link all unique name and contact matches** verknüpft jede Person, deren Name und Kontaktdaten genau einer B1-Person entsprechen. **Reset all** setzt alle wieder auf **Keep both**. Eine Zeile unter der Liste zeigt die Summen dessen, was verknüpft, aktualisiert und übersprungen wird, sowie wie viele Gaben ausgeschlossen werden. Wenn Personen zusammengeführt werden, aktivieren Sie **Apply the reviewed profile updates. Back up B1 first.**, bevor **Start Transfer** verfügbar wird.

:::warning
Eine Kirche auf sich selbst zu kopieren würde alles doppelt anlegen. Stammen die Daten aus einer B1-Kirche, fragt das Werkzeug Sie nach einem anderen Server oder einer anderen Kirche als Ziel.
:::

---

## Schritt 4 -- Übertragung {#step-4---run}

Das Werkzeug verarbeitet die Übertragung und zeigt den Fortschritt für jeden Schritt an:

- Standorte, Gottesdienste und Zeiten
- Personen
- Fotos sowie Bilder für Gruppen, Abholkontakte und Formulare
- Notizen
- Gruppen und Gruppenmitglieder
- Spenden, Kampagnen und Zusagen
- Anwesenheit
- Formulare, Fragen, Antworten und Formulareinreichungen
- Benutzerdefinierte Felder (wenn Sie Spalten für benutzerdefinierte Felder zugeordnet haben)
- Fertigstellen der Datei oder Komprimieren (wenn das Ziel eine Datei ist)

Wenn das Ziel die **B1-Datenbank** ist, trägt die Fortschrittskarte den Titel **Import-Fortschritt** und endet mit **Import abgeschlossen!** (oder **Import mit Fehlern abgeschlossen**). Bei Dateien als Ziel lauten die Meldungen stattdessen **Export**.

:::info
Beim Wiederherstellen eines **B1-Backups** oder **B1-Import-ZIP** werden Datensätze, die auf etwas verweisen, das nicht mehr in der Datei enthalten ist, übersprungen, statt den Import zu stoppen: Gruppenmitgliedschaften von Personen oder Gruppen, die nicht in der Datei enthalten sind, Anwesenheit bei gelöschten Gruppen oder Personen sowie Verknüpfungen zwischen Gruppen und gelöschten Gottesdienstzeiten. Anwesenheitssitzungen, die nie einer Gottesdienstzeit zugeordnet waren, werden trotzdem wiederhergestellt. Ebenso wird beim Exportieren ein Foto, das nicht heruntergeladen oder gelesen werden kann, ausgelassen, damit der Schritt **Fotos** weiterläuft.
:::

Nach einem Import in die **B1 Database** vergleicht **Verify the transfer** den jetzigen Stand in B1 mit dem vorherigen Stand und Ihrer Auswahl. Klicken Sie auf **Check database counts**, um für jede Art von Datensatz die erwartete und die aktuelle Anzahl sowie die Gabensummen nach Währung, Jahr, Spender, Fonds, Stapel und Status zu sehen. Ein grünes Ergebnis bedeutet, dass Anzahlen, Beziehungen und Gabensummen übereinstimmen; andernfalls prüfen Sie die Abweichungen, bevor Sie etwas anderes ändern. **Download count report** speichert den Vergleich als JSON-Datei; sie enthält Datensatz-IDs und Gabensummen und sollte daher privat bleiben.

**Recent activity on this browser** listet bis zu 20 letzte Übertragungen auf (Format, Zeitpunkt und Ergebnis). Es ist nur ein Protokoll: Es kann einen Lauf nicht fortsetzen oder rückgängig machen.

Schlägt ein Schritt fehl, bricht die Übertragung an dieser Stelle ab. Bei einem Import nennt die Meldung, dass einige Datensätze möglicherweise gespeichert wurden, und welchen Batch Sie prüfen sollten. Sehen Sie sich diesen Batch unter **Settings > Batches** in B1 Admin an und machen Sie ihn bei Bedarf rückgängig, bevor Sie den Import erneut ausführen. Andernfalls könnten Personen oder Spenden doppelt übernommen werden. **Undo Import** wird auf dem Bildschirm außerdem für die Datensätze angeboten, die B1 vor dem Fehler bestätigt hat.

:::warning
Schließen Sie Ihren Browser nicht, während die Übertragung läuft. Warten Sie, bis alle Schritte als abgeschlossen angezeigt werden.
:::

---

## Wechsel zwischen Hosted B1 und Ihrem eigenen Server {#moving-servers}

Sie können eine Kirche von Hosted B1 auf einen Server übertragen, den Sie selbst betreiben, oder umgekehrt:

1. Klicken Sie unter **Choose a data source** auf **B1 Database** und wählen Sie, wo sich die Kirche gerade befindet: **Hosted B1** oder **My own server**.
2. Geben Sie bei Ihrem eigenen Server seine **API address** ein, meist die Adresse Ihrer B1-Website gefolgt von `/api`, und klicken Sie auf **Connect**. Der Server muss HTTPS verwenden.
3. Melden Sie sich auf diesem Server mit Ihrem Konto an und klicken Sie dann auf **Load this church's data**.
4. Prüfen Sie die Vorschau und klicken Sie auf **Continue to Destination**.
5. Klicken Sie erneut auf **B1 Database**, wählen Sie den anderen Server und melden Sie sich dort an. Die Kirche muss auf diesem Server bereits vorhanden sein.
6. Prüfen Sie die Übersicht und klicken Sie auf **Start Transfer**. Lassen Sie den Tab geöffnet, bis der Vorgang abgeschlossen ist.

Personenfotos sowie die Bilder für Gruppen, Abholkontakte und Formulare werden auf den neuen Server kopiert. Anmeldungen, Rollen, Zahlungseinstellungen, gespeicherte Karten, Website-Seiten, Nachrichten und Pläne werden nicht übertragen; Spendende mit wiederkehrenden Gaben müssen diese erneut einrichten.

Wenn Sie das Werkzeug von Ihrem eigenen Server aus öffnen, lauten die Optionen **This server**, **Hosted B1** und **Another server**.

---

## Dateien aus anderen Plattformen vorbereiten {#preparing-files-from-other-platforms}

Exportieren Sie jede Datenart als CSV oder Excel und wählen Sie dann in Schritt 1 alle Dateien auf einmal aus. Die Spalten können in beliebiger Reihenfolge stehen, aber behalten Sie die Kopfzeile und die ID-Spalten bei. Um Fotos zu übernehmen, fügen Sie eine ZIP-Datei mit Bildern hinzu, die nach der ID jeder Person benannt sind.

| Plattform | Was exportiert werden soll |
|---|---|
| Breeze | **People**, **Tags**, **Contributions** und **Notes** von der Exportseite unter **Settings**. Behalten Sie die Dateinamen von Breeze bei, da Tags daran erkannt werden. |
| Planning Center | Eine Personenliste (oder alle) als CSV mit den Spalten **Person ID** und **Household**. Spenden als CSV mit der **Person ID** der spendenden Person. |
| Tithe.ly | Personen sowie Transaktionen, bei denen die Spalten für Name, E-Mail, Datum, Betrag und Fonds sichtbar sind. |
| CCB / Pushpay | Einzelpersonen und den Bericht **Transaction Detail**, jeweils mit den IDs der Einzelperson und der Familie. Exportieren Sie aus Pushpay Giving **Transactions** mit den Namen und E-Mail-Adressen der Zahlenden. |
| Elvanto | Ein Personenbericht mit **Member ID** und den Familienspalten sowie der Bericht **Transactions** unter **Reports > Financial**. Die Gebenden werden anhand des Namens zugeordnet. |
| FellowshipOne | Bericht **P9400** für Personen und **G1050** für Spenden. |
| Realm | Eine benutzerdefinierte Abfrage als **Individual List (.csv)** mit **Individual Id** und **Family Id** sowie der Bericht **Detailed Giving**. |
| Servant Keeper | Personen und Beiträge als Excel, mit **Individual ID** in jeder Zeile und **Family ID** bei Personen. Behalten Sie **Account Name**, **Pay Type** und **Batch Date** für Beiträge bei. |
| ACS | **Advanced Export** für Personen mit **Individual ID** und **Family ID** sowie der Bericht **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** mit der Feldoption **Full** und Spenden mit **User Id**. |
| Subsplash | **Transactions** aus **Giving**. Die Gebenden werden aus dieser Datei hinzugefügt. |
| TouchPoint | Der Standard-Excel-Export für Personen mit **PeopleId** und **FamilyId** sowie die Angaben zu den Spendenden oder Beiträge. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch und andere | Eine Personentabelle über **Custom CSV / Excel**. ChurchTrac lässt die Spaltennamen weg, daher fügen Sie zuerst eine Kopfzeile hinzu. |

Gaben werden Personen über die ID zugeordnet, oder über Name und E-Mail, wenn keine ID vorhanden ist. Eine benannte spendende Person, die nicht in der Personendatei steht, wird hinzugefügt. Fehlgeschlagene, stornierte und erstattete Zahlungen werden übersprungen. Die Vorschau listet alles auf, was ausgelassen wurde.

:::warning
Diese Plattformen erlauben Ihnen, auszuwählen, welche Spalten exportiert werden, und können sie jederzeit ändern. Vergleichen Sie vor der Übertragung die Anzahl der Personen und die **Giving summary** in der Vorschau mit Ihrem alten System.
:::

---

## Nach dem Import

Nach Abschluss der Übertragung sollten Sie sich einige Minuten Zeit nehmen, Ihre Daten zu prüfen:

1. Sehen Sie sich die Seite [Personen](../people/adding-people.md) an und kontrollieren Sie einige Profile stichprobenartig.
2. Vergewissern Sie sich, dass Namen, E-Mail-Adressen, Telefonnummern und Adressen korrekt übernommen wurden.
3. Prüfen Sie, ob die Haushaltsverbindungen erhalten geblieben sind. Die Haushaltsrolle jeder Person (Haupt, Partner/in, Kind oder Sonstige) wird übernommen, wenn die Quelle eine solche enthält: ein B1-Backup, die Spalte **householdRole** in einer B1-Import-ZIP, **Family Role** bei Breeze oder Tithe.ly, **Family Position** bei CCB / Pushpay und die Spalte, die Sie in einer eigenen CSV- oder Excel-Datei **Household Role** zuordnen. Rollen wie „Haushaltsvorstand“, „Primary“, „Ehefrau“ oder „Sohn“ werden in die passende B1-Rolle umgewandelt. Personen ohne Rolle in der Datei werden auf **Sonstige** gesetzt; ein Kind, das im Export als solches markiert ist, bleibt jedoch ein Kind. Sie können eine Rolle im Haushalt der Person auf der Seite [Personen](../people/adding-people.md#managing-households) ändern.
4. Prüfen Sie importierte Gruppen und Spendendatensätze.

Falls Ihnen Probleme auffallen, können Sie einzelne Profile auf der Seite Personen bearbeiten. Sie können das Transfer-Werkzeug auch erneut ausführen, um Ihre Daten [als Sicherung zu exportieren](exporting-data.md).

Wenn der Import selbst schiefgegangen ist – die falsche Datei, eine falsch zugeordnete Spalte, Personen, die doppelt hinzugekommen sind –, können Sie den gesamten Import innerhalb von 30 Tagen rückgängig machen. Jeder Import in die **B1-Datenbank** wird als Stapel mit dem Namen *Import aus `<Quelle>` `<Datum>`* unter **Einstellungen > Stapel** in B1 Admin erfasst; klicken Sie dort auf **Rückgängig**, um alles zu entfernen, was der Import angelegt hat, korrigieren Sie dann Ihre Datei und führen Sie den Import erneut aus. Datensätze, die seit dem Import jemand bearbeitet hat, bleiben erhalten. Siehe [Stapel](../settings/batches.md).

Solange die Ergebnisse eines Imports noch angezeigt werden, bietet B1 Transfer außerdem die Schaltfläche **Undo Import**. Sie löscht die Datensätze, die der Import angelegt hat, einschließlich aller, die Sie seitdem bearbeitet haben. Hat der Import Felder in vorhandene Personen zusammengeführt, lautet die Schaltfläche **Undo changes**; diese Felder gehen nur dann auf ihre alten Werte zurück, wenn sie seitdem niemand geändert hat. Machen Sie nicht zusätzlich den Stapel desselben Imports unter **Settings > Batches** rückgängig. Kann B1 nicht bestätigen, dass einige davon gelöscht wurden, zeigt das Werkzeug an, wie viele. Klicken Sie erneut auf **Undo Import**, um nur diese erneut zu versuchen.
