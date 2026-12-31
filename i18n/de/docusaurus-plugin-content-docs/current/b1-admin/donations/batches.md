---
title: "Spendenstapel"
description: "Fassen Sie Kollekten in Spendenstapeln in B1 Admin zusammen und schließen, drucken oder exportieren Sie jeden Stapel, damit die Summen mit Ihren Bankeinzahlungen übereinstimmen."
---

# Spendenstapel

<div class="article-intro">

Stapel fassen Ihre Spenden zur leichteren Nachverfolgung und zum Abgleich zusammen. Ein typischer Stapel steht für eine einzelne Kollekte, etwa die Sonntagskollekte oder eine besondere Veranstaltung. Mit Stapeln behalten Sie den Überblick und können leicht prüfen, ob Ihre Aufzeichnungen mit den tatsächlichen Einzahlungen übereinstimmen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Stellen Sie sicher, dass Sie [Ihre Fonds eingerichtet haben](funds.md), damit sie beim Erfassen von Spenden verfügbar sind
- Sie benötigen die Berechtigung **View Donation Summaries**, **Edit Donations** oder **Enter Donations**, um die Seite Batches zu sehen (siehe [Wer einen Stapel ändern darf](#who-can-change-a-batch))

</div>

## Die Seite Batches

Wenn Sie zu **Donations > Batches** navigieren, sehen Sie eine Liste Ihrer Stapel. Jede Zeile zeigt:

- **Name** -- die Bezeichnung, die Sie dem Stapel gegeben haben
- **Date** -- das Datum der Kollekte
- **Donations** -- die Anzahl der einzelnen Spenden im Stapel
- **Total** -- der zusammengerechnete Betrag
- **Status** -- **Open** oder **Closed** (siehe [Stapel schließen und wieder öffnen](#closing-and-reopening-a-batch))

Oberhalb der Liste können Sie mit den Jahresschaltflächen nur die Stapel eines Jahres anzeigen oder mit **All** alle. Daneben grenzen die Statusschaltflächen **All**, **Open** und **Closed** die Liste nach Status ein. Die Seite öffnet sich auf **Open**, sodass Sie die Stapel sehen, an denen noch gearbeitet wird; abgeschlossene Stapel erreichen Sie mit einem Klick unter **Closed** oder **All**. Sind alle Stapel geschlossen, weist die Liste darauf hin und verweist auf **All**. Eine Übersichtszeile nennt die Anzahl der Stapel, die Anzahl der Gaben und den Gesamtbetrag der angezeigten Stapel.

Auf einem Telefon wird jeder Stapel als Karte mit beschrifteten Feldern angezeigt (zum Beispiel **Donations** und **Total**), und die Sortierfunktionen der Liste bleiben über den Karten.

## Einen neuen Stapel anlegen

1. Klicken Sie oben auf der Seite auf **Add Batch**.
2. Geben Sie einen aussagekräftigen Namen ein (z. B. „Sunday Offering - Feb 9“). Der Name ist optional, aber ein klarer Name erleichtert das spätere Wiederfinden.
3. Wählen Sie das Datum der Kollekte. Es beginnt mit dem heutigen Datum.
4. Klicken Sie auf **Save**.

Ihr neuer Stapel erscheint in der Liste und ist bereit für die Spenden.

Um mehrere wöchentliche Stapel nacheinander anzulegen, klicken Sie auf **Speichern und weiteren hinzufügen** statt auf **Speichern**. B1 speichert den Stapel und lässt das Formular mit dem nächsten, bereits ausgefüllten Stapel geöffnet:

- Das Datum wird um eine Woche nach hinten verschoben.
- Ein Name, der auf eine Zahl endet, zählt hoch, sodass *Woche 1* zu *Woche 2* wird.
- Ein Name, der auf das Datum des Stapels endet, wandert mit diesem mit, sodass *Sonntagsopfer - 3. Jan.* zu *Sonntagsopfer - 10. Jan.* wird. Jeder andere Name bleibt so, wie Sie ihn eingegeben haben.

Ändern Sie bei Bedarf eines der beiden Felder und speichern Sie anschließend erneut. Wenn Sie fertig sind, klicken Sie beim letzten Stapel auf **Speichern**, oder auf **Abbrechen**, wenn Sie den vorausgefüllten Stapel nicht anlegen möchten.

## Mit Stapeln arbeiten

- **Spenden anzeigen** -- klicken Sie auf einen Stapelnamen, um ihn zu öffnen und alle enthaltenen einzelnen Spenden zu sehen. Dort können Sie Spenden hinzufügen, bearbeiten oder entfernen oder auf **Import CSV** klicken, um viele Spenden auf einmal aus einer Tabelle hinzuzufügen (siehe [Spenden aus einer CSV-Datei importieren](recording-donations.md#importing-donations-from-a-csv-file)).
- **Stapeldetails bearbeiten** -- klicken Sie auf die Schaltfläche **Edit** in einer Stapelzeile (oder auf **Edit Batch** oben bei einem offenen Stapel), um Name oder Datum zu ändern. Nur Personen mit **Edit Donations** sehen dort **Delete**; das Löschen eines Stapels entfernt die darin enthaltenen Spenden, und wenn Sie von der Seite des Stapels aus löschen, kehren Sie zur Liste der Stapel zurück.
- **Sortieren** -- verwenden Sie die Spaltenüberschriften, um Stapel nach Name oder Datum zu sortieren.
- **Exportieren** -- klicken Sie oben auf der Seite auf **Export**, um die angezeigten Stapel als Tabelle (CSV) herunterzuladen.
- **Failed events** -- meldet Ihr Zahlungsdienstleister Probleme, erscheint oben auf der Seite die Schaltfläche **Failed events** (mit der Anzahl ungelöster Ereignisse). Ein Klick blendet die Liste der Ereignisse unter den Stapeln ein oder aus, wo Sie jedes Ereignis als gelöst markieren können. Siehe [Fehlgeschlagene Gateway-Ereignisse auf der Seite Batches](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Fehlende Gaben importieren** -- klicken Sie oben auf der Seite auf **Import missing gifts**, um das Werkzeug [Fehlende Gaben importieren](stripe-import.md) zu öffnen. Der Link erscheint nur, wenn das Spenden-Gateway Ihrer Gemeinde Stripe oder Kingdom Funding ist.

## Wer welche Gabe erfasst hat

Jede in einen Stapel eingegebene Gabe zeigt unter dem Namen des Spenders **Entered by** und den Namen der Person, sodass Sie erkennen, wer sie erfasst hat, ohne eine Unterschriftenliste. B1 erfasst dies automatisch anhand der angemeldeten Person, und spätere Bearbeitungen der Gabe ändern es nicht. Gaben, die mit **Import CSV** hineinkamen, zeigen die Person, die den Import ausgeführt hat.

Online-Gaben, Gaben aus dem Werkzeug [Fehlende Gaben importieren](stripe-import.md) und Gaben, die vor der Einführung dieser Anzeige im November 2026 erfasst wurden, zeigen keinen Namen.

Unter dem Datum jeder Gabe zeigt **Entered** das Datum und die Uhrzeit, zu der die Gabe in B1 gespeichert wurde, etwa wenn eine auf Sonntag datierte Gabe am Montagmorgen eingetragen wurde. Der gedruckte Stapel zeigt dieselbe Zeile.

## Einen Stapel schließen und wieder öffnen {#closing-and-reopening-a-batch}

Sobald ein Stapel gezählt und eingezahlt ist, schließen Sie ihn, damit seine Spenden genau so bleiben, wie sie beim Schließen waren.

1. Öffnen Sie den Stapel.
2. Klicken Sie oben auf der Seite auf **Close Batch**.

Der Statusbutton neben dem Stapelnamen wechselt von **Open** auf **Closed**, der Stapel zeigt in der Spalte **Status** der Seite Batches **Closed**, und ein Hinweis oben im Stapel erklärt, dass er geschlossen ist. Solange ein Stapel geschlossen ist, sehen Personen, die nur **Enter Donations** haben, ihn gar nicht mehr: Er verschwindet aus ihrer Seite Batches, und sie können ihn nicht öffnen, keine Spenden darin hinzufügen, bearbeiten oder löschen und auch nicht den Namen oder das Datum des Stapels ändern. Indem Sie jeden gezählten Stapel schließen, halten Sie ein Zählteam bei der Kollekte, die vor ihm liegt.

Um wieder Änderungen vorzunehmen, öffnen Sie den Stapel und klicken Sie auf **Reopen Batch**. Neue Stapel beginnen immer offen.

:::info
Nur Personen mit **Edit Donations** sehen die Schaltflächen **Close Batch** und **Reopen Batch**. Sie können Spenden in einem geschlossenen Stapel auch dann noch ändern, wenn eine Korrektur nötig ist, ohne den Stapel wieder zu öffnen.
:::

## Wer einen Stapel ändern darf {#who-can-change-a-batch}

Zwei [Rollenberechtigungen](../settings/roles-permissions.md) erlauben die Arbeit mit Stapeln:

- **Edit Donations** -- voller Zugriff: Stapel anlegen und löschen, sie schließen und wieder öffnen sowie jede Spende hinzufügen, bearbeiten oder löschen, unabhängig davon, ob der Stapel offen oder geschlossen ist.
- **Enter Donations** -- für Zählteams und Ehrenamtliche, die Kollekten eintragen. Sie können Stapel anlegen und Spenden hinzufügen, bearbeiten oder löschen, aber nur, solange der Stapel offen ist. Sie können keine Stapel löschen, sie nicht schließen oder wieder öffnen und keine Gaben ändern, die über Online-Spenden eingegangen sind.

**Enter Donations** funktioniert für sich allein. Wer nur diese Berechtigung hat, sieht im B1-Admin-Menü **Donations**, das direkt zur Seite Batches führt. Dort sieht die Person nur die offenen Stapel — ohne die Statusschaltflächen **Open** / **Closed**, ohne **Print** oder **Export** — und kann einen Stapelnamen anklicken, um die darin enthaltenen Gaben zu sehen und sie zu erfassen, bearbeiten oder löschen. Geschlossene Stapel, **Summary**, **Funds**, **Campaigns**, **Giving Statements**, das Drucken aller Stapel und die Spendenhistorie jedes Spenders bleiben für sie verborgen. Geben Sie **View Donations** nur Mitarbeitenden, die diese Historie, geschlossene Stapel sowie **Print** und **Export** auf der Seite Batches benötigen.

:::tip
Eine übliche Einrichtung ist eine Rolle „Zählteam“ mit nur **Enter Donations** und einem Kassenwart mit **Edit Donations**, der jeden Stapel nach dem Abgleich der Einzahlung schließt. Sobald der Stapel geschlossen ist, sieht das Zählteam ihn nicht mehr.
:::

## Einen Stapel drucken

Öffnen Sie einen Stapel und klicken Sie oberhalb der Spendenliste auf **Print**, um eine Papierkopie für Ihr Zählteam oder Ihre Einzahlungsunterlagen zu drucken. Der Ausdruck enthält:

- Den Briefkopf Ihrer Gemeinde — Ihr Logo (das **Light Background Logo** aus [Website > Appearance](../website/appearance.md), sofern Sie eines hochgeladen haben) mit dem Namen Ihrer Gemeinde darunter — danach den Stapelnamen und das Stapeldatum
- Jede Spende im Stapel mit dem Namen des Spenders, der Person, die sie erfasst hat, der Methode, Notizen, dem Datum (mit dem Zeitpunkt der Erfassung) und dem Betrag (erstattete Gaben sind durchgestrichen und als erstattet markiert und fließen nicht in die Zwischensummen ein)
- **Fund Subtotals** -- die Summe, die jedem Fonds im Stapel zugeflossen ist
- **Batch Total** -- der Gesamtbetrag des ganzen Stapels

Die Schaltfläche **Print** erscheint erst, wenn der Stapel mindestens eine Spende enthält.

### Mehrere Stapel auf einmal drucken

Um alle Stapel eines Zeitraums auf einmal zu drucken — zum Beispiel alle Einzahlungen des letzten Monats —, klicken Sie oben auf der Seite **Batches** neben **Export** auf **Print**. Die Seite **Print Batches** öffnet sich mit einem **Start Date** und einem **End Date**, die zu den angezeigten Stapeln passen: vom 1. Januar bis zum 31. Dezember des gewählten Jahres oder, wenn **All** gewählt ist, vom frühesten bis zum spätesten Stapeldatum. Ändern Sie eines der Daten, um einen anderen Zeitraum zu wählen.

Jeder Stapel, dessen Datum im Zeitraum liegt (einschließlich Anfangs- und Enddatum), wird in Datumsreihenfolge gedruckt, jeweils ein Stapel pro Seite, im selben Layout wie ein einzelner Stapel-Ausdruck. Stapel ohne Spenden werden ausgelassen; wenn keiner der Stapel im Zeitraum Spenden enthält, sehen Sie „No batches with donations in this date range.“ Klicken Sie auf **Print**, um den Druckdialog Ihres Browsers zu öffnen, oder auf **Close**, um zur Stapelliste zurückzukehren.

## Einen Stapel nach QuickBooks Online exportieren

Öffnen Sie einen Stapel und klicken Sie auf **Export for QuickBooks**, um den Stapel als Journalbuchung herunterzuladen, die QuickBooks Online importieren kann (**Settings > Import Data > Journal Entries**). Die Datei enthält eine Soll-Buchung auf **Undeposited Funds** über die Gesamtsumme des Stapels und je eine Haben-Buchung pro Fonds, wobei der Name jedes Fonds als Kontenname verwendet wird. QuickBooks bittet Sie beim Import, diese Namen den Konten Ihres Kontenplans zuzuordnen. Benennen Sie Ihre Fonds daher so, wie Ihr Buchhalter die Ertragskonten benennt, oder ordnen Sie sie beim Import einmal zu.

:::tip
Benennen Sie Ihre Stapel einheitlich, damit Sie sie später leicht finden. Das Datum und die Art der Kollekte (z. B. „Sunday AM - 2025-02-09“) halten Ihre Liste übersichtlich, während sie wächst.
:::

## Nächste Schritte

Haben Sie einen Stapel angelegt, lesen Sie unter [Spenden erfassen](recording-donations.md), wie Sie einzelne Spenden hinzufügen. Sie können außerdem [fehlende Gaben importieren](stripe-import.md) aus Stripe oder Kingdom Funding.

Die Seite **Batches** unter **Settings** erfasst dagegen Massenänderungen und Importe bei Personen und Gruppen, die rückgängig gemacht werden können; siehe [Stapel (Einstellungen)](../settings/batches.md).
