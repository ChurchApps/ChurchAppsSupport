---
title: "Spenden erfassen"
description: "Erfassen Sie Kirchenspenden in B1 Admin, indem Sie einen Stapel anlegen, Gaben einzeln eingeben, eine CSV-Datei importieren oder eine Gabe aus dem Profil einer spendenden Person erfassen."
---

# Spenden erfassen

<div class="article-intro">

Spenden erfassen Sie in B1 Admin über das System der Stapel. Sie legen einen Stapel für eine Kollekte an (etwa eine Sonntagskollekte) und fügen dann einzelne Spenden zu diesem Stapel hinzu. So bleiben Ihre Gebeunterlagen übersichtlich und lassen sich leicht abgleichen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie Ihre [Fonds](funds.md) ein, damit Sie Spenden den richtigen Kategorien zuordnen können
- Legen Sie einen [Stapel](batches.md) an, der die Spenden aufnimmt, die Sie gleich eingeben
- Stellen Sie sicher, dass die Spendenden im [Personenverzeichnis](../people/adding-people.md) stehen, damit Sie sie beim Erfassen der Gaben finden können
- Sie benötigen **Spenden bearbeiten** oder **Spenden erfassen** für einen Stapel, der noch offen ist, um Gaben in einen Stapel einzutragen (siehe [Wer einen Stapel ändern kann](batches.md#who-can-change-a-batch))

</div>

## Einen Stapel anlegen und Spenden hinzufügen {#creating-a-batch-and-adding-donations}

1. Öffnen Sie in **B1 Admin** das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Spenden** auf und klicken Sie auf **Stapel**.
2. Klicken Sie oben auf der Seite auf **Stapel hinzufügen**.
3. Geben Sie einen Namen für den Stapel ein (z. B. „Sonntagskollekte – 5. Jan.“) und wählen Sie das Datum. Klicken Sie auf **Speichern**.
4. Ihr neuer Stapel erscheint in der Liste mit null Spenden und $0.00.
5. Klicken Sie auf den **Stapelnamen**, um ihn zu öffnen.

## Einzelne Spenden eingeben {#entering-individual-donations}

1. Auf der Detailseite des Stapels erscheint das Eingabefeld für Spenden neben der Liste der Spenden. Geben Sie unter **Person oder anonym auswählen** den Namen des Spendenden in das Suchfeld ein, um ihn zu finden, oder klicken Sie auf **Anonym**. (Ein Klick auf **Spende hinzufügen** oben auf der Seite springt zu diesem Feld.)
2. Nachdem Sie eine Person gewählt haben, zeigt das Formular die Felder **Datum** (beginnt mit dem Datum des Stapels), **Art** (Scheck, Bargeld, Karte, Mobile Money oder Sachspende), **Fonds** (wird angezeigt, wenn Ihre Kirche mehr als einen Fonds hat), **Memo (wird auf der Bescheinigung gedruckt)**, **Notizen (intern)**, **Betrag** sowie **Scheck-Nr.** (bzw. **Letzte 4 Ziffern** bei Kartengaben oder **Gegenstand** zur Beschreibung einer Sachspende; Bargeldgaben haben kein Detailfeld). Klicken Sie neben dem Namen des Spendenden auf **Ändern**, um eine andere Person zu wählen.
3. Füllen Sie die Angaben aus und klicken Sie auf **Spende hinzufügen** (oder drücken Sie die Eingabetaste). Ist der Betrag leer oder null, fordert das Formular einen Betrag größer als null, statt zu speichern. Die einzige Ausnahme ist eine [Sachspende](#in-kind-gifts), die ohne Betrag gespeichert werden kann.
4. Die Spende wird der Liste hinzugefügt, und das Formular wird zurückgesetzt, damit Sie die nächste eingeben können. Datum, Art, Fonds, Memo und Notizen bleiben so, wie Sie sie eingestellt haben. Bei einem Stapel ähnlicher Schecks müssen Sie nur noch Spendenden, Betrag und Schecknummer eingeben.

Die erste Gabe, die Sie erfassen, beginnt mit dem Datum des Stapels. Ändern Sie das Datum, beginnt die nächste Gabe mit dem von Ihnen verwendeten Datum, egal ob Sie sie im Schnelleingabefeld oder im vollständigen Spendeneditor erfassen, bis Sie den Stapel verlassen.

### Sachspenden ohne Betrag {#in-kind-gifts}

Wenn jemand statt Geld einen Gegenstand gibt, etwa ein Klavier oder ein Auto, müssen Sie ihm keinen Wert zuordnen. Stellen Sie die **Methode** auf **In-Kind**, beschreiben Sie die Gabe im Feld **Gegenstand** und lassen Sie den Betrag leer. Das funktioniert im Eingabebereich, im vollständigen Spendeneditor und bei **Gabe erfassen**. Sind Gegenstand und Betrag beide leer, fordert das Formular auf: „Beschreiben Sie den Gegenstand oder geben Sie einen Betrag ein.“

Auf dem [Spendenauszug](giving-statements.md#in-kind-gifts) des Spenders wird die Gabe als „In-Kind - Upright piano“ mit leerem Betrag gedruckt, und sie trägt nichts zu seinen Summen bei. Ihre eigenen Stapel- und Gabenlisten zeigen sie als $0.00. Wenn Sie doch einen Betrag eingeben, wird die Gabe wie jede andere erfasst und summiert.

Um einen Schätzwert von einer bereits erfassten Gabe zu entfernen, klicken Sie bei der Gabe auf **Bearbeiten**, achten Sie darauf, dass das Feld **Gegenstand** ausgefüllt ist, leeren Sie den Betrag und klicken Sie auf **Speichern**.

### Einen Spendenden hinzufügen, der noch nicht in der Datenbank ist

Findet die Suche nach Spendenden niemanden, zeigt das Feld **Keine Einträge gefunden** einen Link **Neue Person hinzufügen**.

1. Klicken Sie auf **Neue Person hinzufügen**.
2. Geben Sie **Vorname** und **Nachname** des Spendenden sowie optional die **E-Mail** ein und klicken Sie auf **Hinzufügen**. Findet B1 Personen, die dieser Spendende sein könnten, listet es sie auf, damit Sie **Vorhandene verwenden** oder **Trotzdem erstellen** wählen können.
3. Die neue Person wird sofort als Spendender ausgewählt, sodass Sie die Gabe fertig erfassen können, ohne den Stapel zu verlassen.

Derselbe Link erscheint in der Spendendensuche des vollständigen Spendeneditors. Er wird nur Personen angeboten, die Personendatensätze bearbeiten können; andere können weiterhin nach vorhandenen Spendenden suchen.

:::tip Memo oder Notizen?
Das **Memo** wird auf der Spendenbescheinigung und der Quittung neben der Gabe gedruckt. Verwenden Sie es für das, was der Spendende sehen soll, etwa den Zweck einer zweckgebundenen Gabe („Jugendreise“). **Notizen** sind nur für Ihre Mitarbeitenden bestimmt und werden nie gedruckt. Wenn jemand online gibt, wird alles, was er im Memo-Feld des Gabenformulars eingibt, als Memo der Gabe gespeichert.
:::

:::info
Ist der Stapel [geschlossen](batches.md#closing-and-reopening-a-batch), sind das Eingabefeld und die Links **Bearbeiten** für alle ausgeblendet, die nicht **Spenden bearbeiten** haben, und ein Hinweis oben im Stapel zeigt, dass er geschlossen ist. Bitten Sie jemanden mit **Spenden bearbeiten**, ihn wieder zu öffnen.
:::

:::tip
Sie können mehrere Spenden hintereinander erfassen, ohne die Stapelseite zu verlassen. Das Formular wird nach jeder Eingabe zurückgesetzt, sodass Sie einen Stapel Schecks oder Umschläge zügig durchgehen können.
:::

## Spenden aus einer CSV-Datei importieren {#importing-donations-from-a-csv-file}

Wenn Ihre Spenden bereits in einer Tabelle vorliegen – zum Beispiel als Export aus einem anderen System für Gaben oder als Zählliste eines Zählteams –, können Sie sie in einen Stapel importieren, statt jede einzeln einzutippen.

1. Öffnen Sie den Stapel und klicken Sie oben auf der Seite auf **CSV importieren**. (Die Schaltfläche erscheint, wenn Sie den Stapel ändern dürfen und Ihre Kirche mindestens einen [Fonds](funds.md) hat.)
2. Klicken Sie auf **CSV-Datei auswählen** und wählen Sie Ihre Datei. Die Datei braucht eine Kopfzeile, und die Spalten können in beliebiger Reihenfolge stehen:
   - **Betrag** (erforderlich; `Total` funktioniert ebenfalls) – Währungssymbole und Kommas werden ignoriert, daher ist `$1,250.00` in Ordnung. Der Betrag muss größer als null sein, auch bei Sachspenden.
   - **Datum** – Verwenden Sie ein Format wie `2026-10-25` oder `10/25/2026`. Ist das Feld leer, wird das Datum des Stapels verwendet.
   - **Fonds** – Der Name des Fonds, ohne Berücksichtigung der Groß- und Kleinschreibung. Ist das Feld leer, wird Ihr erster Fonds verwendet.
   - **Art** – **Scheck**, **Bargeld**, **Karte**, **Mobile Money** oder **Sachspende**. Ist das Feld leer, wird **Scheck** verwendet.
   - **Scheck-Nr.** – Die Schecknummer (oder ein anderes Zahlungsdetail).
   - **Notizen**
   - **E-Mail**, **Name** oder **Vorname** und **Nachname** – dienen dazu, den Spendenden einer Person in Ihrer Datenbank zuzuordnen. Ein Name in der Form „Smith, John“ wird als „John Smith“ gelesen.
3. Prüfen Sie die Vorschau. Jede Zeile zeigt ihre Zeilennummer, den Spendenden aus der Datei, die **Zuordnung**, den Fonds und den Betrag:
   - Der Name einer Person bedeutet, dass der Spendende zugeordnet wurde. B1 ordnet zuerst nach E-Mail-Adresse und dann nach dem genauen Namen zu, und nur wenn genau eine Person passt.
   - **Nicht gefunden – anonym** bedeutet, dass keine eindeutige Zuordnung gefunden wurde. Die Gabe wird als anonym importiert, und „Importiert als:“ mit dem Namen des Spendenden wird ihren Notizen hinzugefügt, damit Sie sie später zuordnen können.
   - Eine rote Meldung wie **Ungültiger Betrag**, **Unbekannter Fonds**, **Unbekannte Art** oder **Ungültiges Datum** bedeutet, dass diese Zeile übersprungen wird. Korrigieren Sie die Datei und wählen Sie sie erneut aus, um die Zeile einzuschließen.
4. Klicken Sie auf **Importieren** (die Schaltfläche zeigt, wie viele Zeilen importiert werden). Die Spenden werden dem Stapel hinzugefügt.

:::tip
Verwenden Sie nach dem Import **Bearbeiten** bei einer anonymen Spende, um die richtige Person zu wählen. Die Notiz „Importiert als:“ zeigt Ihnen, von wem die Datei sie angegeben hat. Sobald Sie die Person wählen, startet außerdem der [Workflow-Auslöser](../serving/workflows.md#triggers) **Donation · Created** für diese Gabe, was bei einer anonymen Gabe nicht möglich ist.
:::

## Eine Gabe aus dem Datensatz einer Person erfassen {#logging-a-gift-from-a-persons-record}

Um eine einzelne Gabe zu erfassen, ohne einen Stapel zu öffnen, öffnen Sie den Datensatz des Spendenden unter **Personen** und klicken Sie auf **Gabe erfassen** (in der Übersicht der Gaben oder in der Gabenansicht der Person).

1. Legen Sie **Datum** und **Betrag** fest. (Eine [Sachspende](#in-kind-gifts) kann ohne Betrag gespeichert werden.)
2. Wählen Sie **Fonds** und **Art** (Scheck, Bargeld, Karte, Mobile Money oder Sachspende) und geben Sie bei Bedarf die **Scheck-Nr.**, die **Letzten 4 Ziffern** oder den **Gegenstand** (bei Sachspenden) ein.
3. Fügen Sie optional **Notizen** hinzu und klicken Sie dann auf **Speichern**.

Die Gabe wird für dieses Datum im Stapel gespeichert. Gibt es für dieses Datum noch keinen Stapel, wird automatisch einer angelegt, der nach dem Datum benannt ist.

## Eine Spende auf mehrere Fonds aufteilen {#splitting-a-donation-across-multiple-funds}

Manchmal gibt ein Spendender in einer Transaktion an mehr als einen Fonds. So gehen Sie dabei vor:

1. Klicken Sie unterhalb des Eingabefelds auf den Link zum **vollständigen Spendeneditor** (oder auf **Bearbeiten** in einer bestehenden Spendenzeile). Die gewählte Person sowie alles, was Sie bereits im Eingabefeld eingetragen haben (Betrag, Fonds, Methode, Schecknummer, Verwendungszweck und Notizen), werden in den Editor übernommen. Eine neue Gabe beginnt mit dem Datum des Stapels oder, wenn Sie das Datum der zuletzt erfassten Gabe geändert haben, mit diesem Datum.
2. Geben Sie im vollständigen Editor einen Betrag und einen Fonds ein und klicken Sie dann auf **Weitere hinzufügen**, um einen weiteren Fonds und Betrag hinzuzufügen. Die Summe wird aus den einzelnen Fondsbeträgen berechnet.
3. Klicken Sie auf **Speichern**. Eine Gabe ohne Betrag in einem Fonds wird nicht gespeichert, es sei denn, es handelt sich um eine [Sachspende](#in-kind-gifts); andernfalls fordert der Editor einen Betrag größer als null.

:::info
Das Aufteilen von Spenden auf mehrere Fonds ist üblich, wenn ein Spendender einen einzigen Scheck für mehrere Zwecke ausstellt, etwa Allgemeiner Fonds und Mission.
:::

## Spenden bearbeiten oder entfernen {#editing-or-removing-donations}

Um eine Spende zu bearbeiten, klicken Sie in ihrer Zeile im Stapel auf die Schaltfläche **Bearbeiten**. Sie können Datum, Betrag, Fonds, Zahlungsart (Scheck, Bargeld, Karte, Mobile Money oder Sachspende) oder andere Angaben ändern, einschließlich des **Memos** und der **Notizen**. Bei einer Sachspende beschriftet der Editor das Detailfeld als **Gegenstand**, damit Sie beschreiben können, was gegeben wurde. Klicken Sie auf **Speichern**, wenn Sie fertig sind.

:::tip
Die Zeile unter dem Stapelnamen oben auf der Seite aktualisiert sich automatisch und zeigt das Datum des Stapels, die Anzahl der Gaben und den kombinierten Geldbetrag, während Sie Einträge hinzufügen oder ändern. Nutzen Sie sie, um mit Ihrem Einzahlungsbeleg abzugleichen.
:::

### Eine Gabe in einen anderen Stapel verschieben

Wurde eine Gabe im falschen Stapel erfasst, müssen Sie sie nicht löschen und neu eingeben. Klicken Sie bei der Gabe auf **Bearbeiten** und verwenden Sie das Auswahlfeld **Stapel** im Editor. Es listet jeden offenen Stapel auf, den neuesten zuerst, etwa als „1. Nov. 2025 – Sonntagskollekte“ (oder nur das Datum bei einem unbenannten Stapel), dazu den aktuellen Stapel der Gabe, auch wenn dieser geschlossen ist. Wählen Sie den richtigen Stapel und klicken Sie auf **Speichern**. Beide Stapelsummen werden aktualisiert, und da es sich um eine Bearbeitung und nicht um eine neue Gabe handelt, wird kein Workflow [**Spende · Erstellt**](../serving/workflows.md#triggers) erneut ausgelöst.

Personen mit **Spenden erfassen** können eine Gabe nur zwischen zwei offenen Stapeln verschieben; **Spenden bearbeiten** kann sie überall hin verschieben.

## Gabenstatus {#gift-statuses}

Die meisten Gaben haben kein Abzeichen: Sie sind vollständig und zählen überall. Online-Gaben können eines dieser Abzeichen in der Stapelliste und auf dem Stapelausdruck tragen:

- **Ausstehend** -- eine Bankgabe (ACH), die Stripe noch verbucht. Der Betrag erscheint orange und ist bereits in der Stapelsumme enthalten. Sie wird von selbst vollständig, sobald die Zahlung eingeht.
- **Erstattet** -- die Gabe wurde über das Gateway erstattet (siehe unten) oder der Spendende hat eine Kartenrückbuchung gewonnen. Der Betrag ist durchgestrichen und fließt nicht in die Stapelsumme, die Fondssummen, Berichte und Bescheinigungen ein.
- **Partly refunded** -- Ein Teil der Gabe wurde online erstattet. Der angezeigte Betrag ist der verbleibende Rest, und mit diesem Betrag rechnen Summen und Auszüge.
- **Failed** -- Der Zahlungsanbieter konnte die Gabe nicht einziehen. Sie wird aus den Stapelsummen, den Fondssummen, dem QuickBooks-Export und dem gedruckten Stapel ausgelassen.

Fehlgeschlagene Gaben werden außerdem auf [Fehlgeschlagene Gaben](failed-gifts.md) aufgeführt, wo Sie sie erneut versuchen können.

## Eine Spende erstatten {#refunding-a-donation}

Wenn jemand versehentlich belastet wurde oder das Geld zurückverlangt, können Sie eine abgeschlossene Spende direkt aus ihrem Bearbeitungsbildschirm erstatten – ohne zum Dashboard Ihres Zahlungsgateways zu wechseln. Erstattungen über B1 Admin sind für **Stripe** verfügbar; bei anderen Anbietern erstatten Sie die Zahlung im Dashboard des Anbieters (siehe [Erstattungen im Dashboard Ihres Anbieters](#refunds-in-provider-dashboard)).

1. Öffnen Sie die Spende und klicken Sie auf **Bearbeiten**.
2. Klicken Sie unten im Formular neben **Löschen** auf die Schaltfläche **Erstatten**.
3. Bestätigen Sie den Dialog: „Diese Spende vollständig über das Zahlungsgateway erstatten? Dies kann nicht rückgängig gemacht werden.“

Die Spende wird vollständig über das ursprüngliche Zahlungsgateway erstattet und in Ihren Spendenlisten als **Erstattet** markiert. Lehnt Stripe die Erstattung ab (etwa weil die Belastung bereits im Stripe-Dashboard erstattet wurde), erscheint die Meldung des Gateways oben im Formular in Rot, und die Gabe bleibt unverändert.

:::warning
Die Schaltfläche **Refund** erstattet immer alles, was von der Gabe übrig ist – eine Teilerstattung ist in B1 Admin nicht möglich. Um nur einen Teil einer Gabe zurückzugeben, nehmen Sie die Erstattung im Dashboard Ihres Anbieters vor. Eine Erstattung kann nach der Bestätigung nicht rückgängig gemacht werden.
:::

:::info
Die Schaltfläche **Erstatten** erscheint nur für Personen mit **Spenden bearbeiten**, und nur bei Spenden, die online bezahlt wurden (sie haben eine Transaktion im Gateway) und sich noch im Status **Abgeschlossen** befinden. Manuell erfasste Spenden (Bargeld, Scheck) haben keine Gateway-Transaktion, die erstattet werden könnte – bearbeiten oder löschen Sie diese stattdessen.
:::

Rückerstattungen per Mobile Money über **PawaPay** können länger dauern als Kartenrückerstattungen. Ist das Geld noch unterwegs, zeigt B1 dies an, und die Gabe wechselt auf **Refunded**, sobald PawaPay dies bestätigt.

### Erstattungen im Dashboard Ihres Anbieters {#refunds-in-provider-dashboard}

Wenn Sie eine Gabe im Dashboard von **Stripe**, **PayPal** oder **Paystack** erstatten, aktualisiert B1 die Gabe für Sie:

- Eine **vollständige** Erstattung setzt die Gabe auf **Refunded**.
- Eine **teilweise** Erstattung setzt sie auf **Partly refunded** und verringert den Betrag auf den verbleibenden Rest. Wurde die Gabe auf mehrere Fonds aufgeteilt, wird jeder Fonds um seinen Anteil verringert.

:::info
**PayPal:** Hat Ihre Gemeinde PayPal vor Dezember 2026 verbunden, öffnen Sie Ihre [Spendeneinstellungen](online-giving-setup.md) und klicken Sie einmal auf **Speichern**, damit PayPal B1 über Erstattungen zu informieren beginnt.

**Kingdom Funding:** B1 wird nur informiert, wenn eine Zahlung storniert wird, bevor sie verrechnet ist, und nur, wenn das Ereignis `transaction.void.success` in Ihrem Händlerportal aktiviert ist. Eine Erstattung nach der Verrechnung tragen Sie von Hand ein, indem Sie die Gabe bearbeiten.

**PawaPay:** B1 kennt nur Erstattungen, die Sie in B1 Admin starten. Wenn Sie eine Gabe im PawaPay-Dashboard erstatten, bearbeiten Sie die Gabe in B1 von Hand.
:::

## Eine Quittung für eine einzelne Gabe drucken {#printing-a-receipt-for-one-gift}

Wenn jemand einen Scheck abgibt, für eine Veranstaltung oder ein T-Shirt bezahlt oder eine Gastorganisation eine Spende mitbringt, können Sie eine Quittung nur für diese Gabe drucken – statt für einen ganzen Stapel oder eine Jahresbescheinigung.

1. Öffnen Sie den Stapel, der die Spende enthält.
2. Klicken Sie in der Zeile der Spende neben **Bearbeiten** auf **Quittung**. Wer den Stapel öffnen kann, sieht **Quittung**, auch wenn er Gaben nicht bearbeiten kann. Sie können auch unten im Formular „Spende bearbeiten“ auf **Quittung** klicken.
3. Klicken Sie auf **Drucken** oder auf **Schließen**, um zurückzukehren.

Die Quittung verwendet dasselbe Layout wie die Spendenbescheinigung: Ihre Kirche und den Spendenden (oder „Anonym“), Datum und Art der Gabe, jeden Fonds und Betrag, das Memo der Gabe (falls vorhanden), die **Spendernummer** des Spendenden (falls vorhanden), Ihren Gebehinweis und den offiziellen Belegblock, sofern Sie ein **Bescheinigungsformat** festgelegt haben (siehe [Spendenbescheinigungen](giving-statements.md)). Die Belegnummer in diesem Block ist die ID der Spende. Im Format **Standard** werden Ihre **Steuernummer** und Ihre **Organisationsadresse** im Kasten Organisation gedruckt, sobald Sie sie ausgefüllt haben (siehe [Bescheinigungseinstellungen](giving-statements.md#statement-settings)).

:::info
Der Hinweis „keine Waren oder Dienstleistungen“ (oder Ihr eigener **Steuerhinweis**, falls Sie einen festgelegt haben) wird nur gedruckt, wenn alle Fonds der Gabe als steuerlich absetzbar markiert sind. Ist ein Teil der Gabe an einen nicht absetzbaren Fonds gegangen, etwa für eine Veranstaltungsgebühr oder einen Kauf, lässt die Quittung diesen Hinweis weg, damit sie als Zahlung und nicht als Spende gelesen wird.
:::

:::tip
Online-Gaben erhalten bereits automatisch eine Dankes-E-Mail; die Quittung ist vor allem für manuell eingetragene Gaben nützlich.
:::

## Wie es weitergeht {#next-steps}

- Prüfen Sie Ihre Einträge mit den [Spendenberichten](donation-reports.md), um die Richtigkeit zu kontrollieren
- Öffnen Sie den Datensatz eines Spendenden, um alles zu sehen, was er gegeben hat, und einen einzelnen Bescheid zu drucken – siehe [Spenden im Datensatz einer Person](person-giving.md)
- Erstellen Sie zum Jahresende [Spendenbescheinigungen](giving-statements.md) für Ihre Spendenden
