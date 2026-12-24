---
title: "Spendenbescheinigungen"
description: "Erstellen Sie in B1 Admin am Jahresende Spendenbescheinigungen für jeden Spendenden und laden Sie sie dann als CSV-Dateien herunter oder drucken Sie sie zum Versand mit den steuerlich absetzbaren Summen aus."
---

# Spendenbescheinigungen

<div class="article-intro">

Am Ende jedes Jahres benötigen Ihre Spendenden eine Übersicht über ihre steuerlich absetzbaren Gaben für ihre Unterlagen. B1 Admin macht es einfach, diese Bescheinigungen für alle Spendenden auf einmal zu erstellen, und spart Ihnen so Stunden manueller Arbeit.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Prüfen Sie, ob Ihre [Fonds](funds.md) korrekt als **Steuerlich absetzbar** markiert sind – nur Spenden an steuerlich absetzbare Fonds erscheinen in den Bescheinigungen
- Stellen Sie sicher, dass alle Spenden [erfasst](recording-donations.md) sind und Online-Transaktionen [aus Stripe importiert](stripe-import.md) wurden
- Sie benötigen die Berechtigung **Spendenübersichten anzeigen**, um die Seite zu öffnen, und **Spenden anzeigen**, damit die Gaben des Jahres geladen werden; zum Ändern der Bescheinigungseinstellungen benötigen Sie **Einstellungen bearbeiten**

</div>

## Auf die Spendenbescheinigungen zugreifen {#accessing-giving-statements}

1. Öffnen Sie in **B1 Admin** das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links) und klappen Sie **Spenden** auf.
2. Klicken Sie auf **Spendenbescheinigungen**. Die Seite **Spendenbescheinigungen nach Stapel** öffnet sich.

## Bescheinigungen erstellen {#generating-statements}

1. Wählen Sie im Bereich **Jahr auswählen** im Dropdown-Menü das **Jahr**. Sie können das laufende Jahr oder eines der fünf vorangegangenen Jahre wählen. Beginnt Ihr Bescheinigungsjahr nicht im Januar (siehe [Beginn des Bescheinigungsjahres](#statement-year-start-month)), zeigt jede Option den vollständigen Zeitraum, etwa „Juli 2025 – Juni 2026“.
2. Die Seite lädt nur die Spenden, die in diesem Bescheinigungsjahr datiert sind (1. Januar bis 31. Dezember, sofern Sie den Startmonat nicht geändert haben). Sie öffnet sich daher schnell, auch wenn Ihre Kirche viele Jahre an Gebedaten hat. Wenn Sie ein anderes Jahr wählen, wird die Übersicht mit den Spenden dieses Jahres aktualisiert. Der Bereich **Übersicht** unter dem Jahr zeigt Kennzahlen für dieses Jahr und zählt dieselben Gaben, die auch in den Bescheinigungen enthalten sind (Gaben, die nur an nicht absetzbare Fonds gingen, bleiben außen vor):
   - **Spendende insgesamt** – die Anzahl der Personen, die gegeben haben
   - **Spenden insgesamt** – die Anzahl der einzelnen Spendendatensätze
   - **Gesamtbetrag** – der kombinierte Betrag ihrer Gaben

## Bescheinigungen herunterladen {#downloading-statements}

Der Bereich **Download-Optionen** bietet zwei Möglichkeiten, Bescheinigungen an Ihre Spendenden zu übergeben:

### Als CSV-Dateien herunterladen {#download-as-csv-files}

Klicken Sie unter **Einzelne CSV-Dateien** auf **ZIP herunterladen** (die Schaltfläche zeigt die Anzahl der Dateien), um eine ZIP-Datei mit einer eigenen CSV-Datei für jeden Spendenden herunterzuladen. Das ist hilfreich, wenn Sie Bescheinigungen einzeln per E-Mail versenden oder in ein anderes System importieren möchten.

Die ZIP-Datei heißt `giving_statements_2026.zip`. Darin trägt jede Datei den Namen `Nachname_Vorname_<Personen-ID>_2026_donations.csv` und enthält eine Zeile pro Fonds, an den die spendende Person bei jeder Gabe gegeben hat, mit den Spalten `amount`, `donationDate`, `fundName`, `method`, `methodDetails` und `memo`. Interne Notizen sind nicht enthalten. Anonyme Gaben haben keine spendende Person und sind nicht in der ZIP-Datei enthalten.

### Alle Bescheinigungen drucken {#print-all-statements}

Klicken Sie unter **Druckbare Bescheinigungen** auf **Alle drucken** (die Schaltfläche zeigt die Anzahl der Bescheinigungen), um in Ihrem Browser eine druckbare Ansicht der Bescheinigung jedes Spendenden für das gewählte Jahr zu öffnen. Während sie lädt, sehen Sie „Bescheinigungen werden geladen ...“; klicken Sie danach oben rechts auf **Drucken** (oder verwenden Sie die Druckfunktion Ihres Browsers), um sie an einen Drucker zu senden, oder auf **Schließen**, um zurückzukehren. Jede Bescheinigung beginnt auf einer neuen Seite, sodass sie zum Falten und Versenden bereit ist. Die Bescheinigungen sind nach Nachname und dann Vorname der Spendenden sortiert. Sobald der Druckdialog geschlossen ist, kehrt die Seite von selbst zu den Spendenbescheinigungen zurück.

Wenn Sie unter [Website > Erscheinungsbild](../website/appearance.md) ein **Logo für helle Hintergründe** hochgeladen haben, wird es zentriert oben auf jeder Bescheinigung über dem Titel der Bescheinigung gedruckt. Das gilt für **Alle drucken**, für die Bescheinigung einer einzelnen Person, die aus ihrem Datensatz gedruckt wird, und für die Bescheinigungen, die Mitglieder selbst über die Seite **Spenden** von B1.church drucken.

:::tip
Erstellen Sie Ihre Bescheinigungen früh im Januar, solange Ihre Unterlagen noch aktuell sind. Prüfen Sie vor dem Erstellen genau, ob Ihre Fonds korrekt als steuerlich absetzbar markiert sind – nur Spenden an steuerlich absetzbare Fonds sind enthalten.
:::

:::info
Spendenbescheinigungen enthalten nur Spenden, die Fonds zugeordnet sind, bei denen die Einstellung **Steuerlich absetzbar** aktiviert ist. Ist ein Fonds nicht als steuerlich absetzbar markiert, erscheinen seine Spenden nicht in der Bescheinigung. Diese Einstellung verwalten Sie auf der Seite [Fonds](funds.md).
:::

## Was auf einer Bescheinigung steht {#whats-on-a-statement}

Jede Bescheinigung – aus **Alle drucken**, aus der **Bescheinigung** einer einzelnen spendenden Person in deren [Personendatensatz](person-giving.md#the-giving-view) oder aus der Bescheinigung, die ein Mitglied in B1.church druckt – verwendet dasselbe Layout:

1. Das Logo Ihrer Kirche (falls hochgeladen) und den Titel **2026 Jährliche Spendenbescheinigung**, die Zeitraumzeile („Zeitraum: 1. Jan. – 31. Dez. 2026“ bzw. die genauen Daten bei einem Bescheinigungsjahr, das nicht im Januar beginnt) sowie Datum und Uhrzeit der Ausstellung.
2. **Angaben zur spendenden Person** – Name, Adresse, Mobilnummer, E-Mail und **Spendernummer**, sofern vorhanden – neben **Organisation**, dem Namen und der Adresse Ihrer Kirche (oder der **Adresse der Organisation** und der **Steuernummer** aus den Bescheinigungseinstellungen).
3. Bei den Formaten für Kanada, Australien und Neuseeland der amtliche Belegblock.
4. **Zusammenfassung der Bescheinigung** – die Zahl **Gesamtbeiträge** und eine Tabelle **Aufschlüsselung nach Fonds** mit der Summe, die an jeden Fonds gegeben wurde.
5. **Details der Beiträge** – jede Gabe mit ihrem **Datum**, der **Art**, dem **Fonds**, dem **Memo** (nur wenn mindestens eine Gabe eines hat) und dem **Betrag**, abgeschlossen durch eine Zeile **Gesamtbeiträge**.
6. **Zusagenfortschritt** – nur für spendende Personen mit einer [Kampagnen](campaigns.md)-Zusage oder Gaben an einen Kampagnenfonds: jede **Kampagne** mit dem **zugesagten** Betrag, dem **gegebenen** Betrag und dem **Status** der Zusage.
7. Ein **Hinweis**, dass die Bescheinigung die im Jahr eingegangenen Beiträge zusammenfasst, der steuerliche Haftungsausschluss und Ihr **Gebehinweis**, sofern Sie einen festgelegt haben.

Eine Gabe, die ausschließlich an nicht absetzbare Fonds ging, wird vollständig weggelassen. Eine Gabe, die auf einen absetzbaren und einen nicht absetzbaren Fonds aufgeteilt ist, wird mit beiden Zeilen aufgeführt, und bei den Länderformaten wird der nicht absetzbare Teil gesondert als „Gaben, die nicht für eine Steuerquittung in Frage kommen“ ausgewiesen.

## Bescheinigungseinstellungen {#statement-settings}

Klicken Sie oben auf der Seite Spendenbescheinigungen auf **Bescheinigungsformat** oder gehen Sie zu **Einstellungen** und klicken Sie bei dem Bereich **Giving** auf Bearbeiten. Die Felder der Bescheinigung stehen unter **Gebühren & Bescheinigungen**. Klicken Sie auf **Speichern**, wenn Sie fertig sind. Diese Einstellungen gelten für **Alle drucken**, für die Bescheinigung einer einzelnen spendenden Person, die aus ihrem Datensatz gedruckt wird, für Einzelbelege sowie für die Bescheinigungen, die Mitglieder in B1.church drucken.

### Steuernummer und Adresse der Organisation {#tax-id-and-organization-address}

Füllen Sie im Format **Standard** die **Steuernummer** (Ihre EIN oder eine andere Steuernummer) und die **Adresse der Organisation** aus, damit sie auf jeder Bescheinigung und jedem Beleg gedruckt werden:

- Die **Adresse der Organisation** ersetzt die Kirchenadresse aus Ihrem Gemeindeprofil im Kasten Organisation oben auf der Bescheinigung. Lassen Sie das Feld leer, wenn Sie weiterhin die Adresse aus dem Gemeindeprofil verwenden möchten.
- Die **Steuernummer** wird unter der Adresse als „Steuernummer: ...“ gedruckt. Lassen Sie das Feld leer, wird keine Zeile für die Steuernummer gedruckt.

Bei den Formaten für Kanada, Australien und Neuseeland ist derselbe Kasten mit der Registrierungsnummer Ihres Landes beschriftet, und beide Werte werden stattdessen im amtlichen Belegblock gedruckt (siehe unten).

### Steuerlicher Haftungsausschluss {#tax-disclaimer}

Jede Bescheinigung endet mit einem Standardsatz, der besagt, dass Ihre Kirche eine eingetragene gemeinnützige Organisation ist und dass für die Gaben außer immateriellen religiösen Vorteilen keine Waren oder Dienstleistungen gewährt wurden. Wenn Sie einen eigenen Wortlaut verwenden möchten, tragen Sie ihn unter **Steuerlicher Haftungsausschluss** ein. Ihr Text ersetzt den Standardsatz auf Bescheinigungen und Belegen. Schreiben Sie `{churchName}`, wo der Name Ihrer Kirche eingesetzt werden soll. Lassen Sie das Feld leer, um den Standardwortlaut zu behalten.

Der Haftungsausschluss wird als reiner Text gedruckt, und Zeilenumbrüche bleiben erhalten. Bei einem Einzelbeleg gilt dieselbe Regel wie beim Standardsatz: Er wird weggelassen, sobald ein Teil der Gabe an einen Fonds ging, der nicht steuerlich absetzbar ist.

### Beginn des Bescheinigungsjahres {#statement-year-start-month}

Folgt Ihr Steuer- oder Geschäftsjahr nicht dem Kalender, legen Sie unter **Bescheinigungsjahr beginnt im** den ersten Monat fest, etwa **Juli** für ein Jahr von Juli bis Juni. Standardmäßig steht **Januar** eingestellt, und Kirchen, die das so belassen, sehen keine Änderung.

Mit einem anderen gewählten Monat gilt:

- Ein Bescheinigungsjahr wird nach dem Jahr benannt, in dem es beginnt. Mit einem Juli-Beginn umfasst „2025“ den Zeitraum vom 1. Juli 2025 bis 30. Juni 2026 und wird als „2025–2026“ angezeigt.
- Der Titel der Bescheinigung lautet „Jährliche Spendenbescheinigung 2025–2026“, und die Zeitraumzeile zeigt die genauen Daten, etwa „Zeitraum: 1. Juli 2025 – 30. Juni 2026“.
- Die Liste **Jahr** auf dieser Seite, die Jahresschaltflächen in der Gebeübersicht einer Person unter **Personen**, die Liste **Spendenverlauf für Mitglieder** sowie Verlauf und Bescheinigungen der Mitglieder in B1.church verwenden alle diese Bescheinigungsjahre.

Einzelbelege sind davon nicht betroffen, da sie nur eine einzelne Gabe abdecken.

## Spendernummern auf Bescheinigungen {#donor-numbers-on-statements}

Hat eine Person im [Personendatensatz](../people/adding-people.md) eine **Spendernummer**, wird sie unter Name und Adresse als „Spendernummer: ...“ auf ihrer Bescheinigung gedruckt, bei **Alle drucken** und auf Einzelbelegen. Auch Mitglieder sehen sie auf den Bescheinigungen, die sie selbst aus B1.church drucken. Personen ohne Spendernummer werden wie bisher gedruckt.

## Memos zu Gaben auf den Bescheinigungen {#gift-memos-on-statements}

Jede Bescheinigung listet jede Gabe mit Datum, Art, Fonds und Betrag auf. Hat mindestens eine Gabe einer Bescheinigung ein **Memo**, wird nach dem Fonds eine Spalte **Memo** hinzugefügt, damit Spendende sehen, wofür jede Gabe bestimmt war. Bescheinigungen ohne Memos behalten das Layout mit vier Spalten. Die **Notizen** einer Gabe sind intern und erscheinen nie auf einer Bescheinigung. Die CSV-Dateien im ZIP enthalten das Memo als letzte Spalte.

Um einen Verwendungszweck auf die Bescheinigung zu bringen, geben Sie ihn beim [Erfassen der Spende](recording-donations.md) als **Memo** der Gabe ein, oder geben Sie ihm einen eigenen [Fonds](funds.md), wenn er separat summiert werden soll.

## In-Kind-Gaben auf Auszügen {#in-kind-gifts}

Eine Sachspende, die [ohne Betrag erfasst](recording-donations.md#in-kind-gifts) wurde, wird mit ihrem Gegenstand in der Spalte **Method** aufgeführt („In-Kind - Upright piano“) und mit leerem **Amount**. Sie trägt nichts zu **Total Contributions** bei, und ein Fonds, der nur solche Gaben erhalten hat, wird aus der **Fund Breakdown** ausgelassen. Einzelbelege und der Auszug, den ein Mitglied in B1.church druckt, funktionieren genauso. In den CSV-Dateien im ZIP ist der Betrag 0, und der Gegenstand steht in der Spalte `methodDetails`. Eine Sachspende, die mit Betrag erfasst wurde, wird mit diesem Betrag gedruckt und zählt in den Summen mit.

## Belegformate für Kanada, Australien und Neuseeland {#receipt-formats-for-canada-australia-and-new-zealand}

Kirchen außerhalb der Vereinigten Staaten können die Bescheinigung auf das offizielle Belegformat ihres Landes umstellen. Öffnen Sie die [Bescheinigungseinstellungen](#statement-settings) und setzen Sie **Bescheinigungsformat** (das mit **Standard** beginnt) auf **Kanada – CRA-offizieller Beleg**, **Australien** oder **Neuseeland**. Füllen Sie dann die Felder für dieses Format aus: Ihre Registrierungsnummer (**CRA-Registrierungsnummer**, **ABN** oder **NZ-Registrierungsnummer für Wohltätigkeitsorganisationen**), **Adresse der Organisation**, **Name des Unterzeichnungsberechtigten** und für Kanada den **Ausstellungsort**. Klicken Sie auf **Speichern**.

Die Bescheinigungen enthalten dann den Wortlaut, den Ihre Steuerbehörde erwartet (für Kanada „Offizieller Beleg für Einkommensteuerzwecke“ mit dem CRA-Verweis), eine Belegnummer im Format `YEAR-DONORID`, den förderfähigen Betrag, der nur aus steuerlich absetzbaren Fonds berechnet wird, und eine eigene Zeile für Gaben an nicht absetzbare Fonds. Spendende sehen denselben Belegblock, wenn sie ihre eigene Bescheinigung über B1.church drucken.

## Was Mitglieder in B1.church sehen {#what-members-see-in-b1church}

Der gleiche Bereich **Spenden** in den Einstellungen steuert, was Mitglieder auf ihrer eigenen Gebeseite in B1.church sehen:

- **Spendenverlauf für Mitglieder** legt fest, welche Jahre Mitglieder sehen können. Standardmäßig ist **Alle Jahre** eingestellt. **Bis 2025** (oder ein anderes Jahr, angezeigt als **Bis 2025–2026**, wenn Ihr [Bescheinigungsjahr](#statement-year-start-month) nicht im Januar beginnt) beschränkt die Anzeige auf dieses Jahr, sodass Mitglieder ein späteres Jahr erst sehen oder drucken können, wenn Sie es freigeben. Damit können Sie das laufende Jahr zurückhalten, während Sie Korrekturen und Erstattungen abschließen. **Verborgen** entfernt den Spendenverlauf, die Jahressummen und das Drucken von Bescheinigungen vollständig. Mitglieder können trotzdem geben.
- **Gebehinweis** ist eine kurze Nachricht, die auf der Gebeseite und im Spendenverlauf des Mitglieds angezeigt und unten auf jeder Spendenbescheinigung gedruckt wird, einschließlich der Bescheinigungen, die Sie hier drucken. Verwenden Sie ihn für Dinge wie Ihre Erstattungsrichtlinie.

Diese Einstellungen ändern nur, was Mitglieder sehen. Sie können auf dieser Seite weiterhin jedes Jahr drucken.

## Nächste Schritte {#next-steps}

Wenn Sie Spendendetails prüfen möchten, bevor Sie Bescheinigungen erstellen, besuchen Sie die Seite [Spendenberichte](donation-reports.md) oder sehen Sie einzelne [Stapel](batches.md) an. Um die Bescheinigung einer einzelnen spendenden Person zu drucken oder erneut zu drucken, öffnen Sie deren Datensatz und verwenden Sie **Bescheinigung** in der Gebeübersicht – siehe [Giving im Personendatensatz](person-giving.md). Alle Einstellungen der Bescheinigung sind außerdem in der [Referenz der Giving-Einstellungen](giving-settings.md#statement-fields) aufgeführt.
