---
title: "Fehlende Gaben importieren"
description: "Holen Sie Stripe- oder Kingdom-Funding-Gaben, die nie in B1 Admin angekommen sind, mit einem Import zur Vorschau in Ihre Unterlagen. Jede Gabe wird als neu, bereits importiert oder übersprungen markiert."
---

# Fehlende Gaben importieren

<div class="article-intro">

Wenn Sie Online-Spenden über Stripe oder Kingdom Funding annehmen, können Sie mit dem Werkzeug Fehlende Gaben importieren Gaben übernehmen, die Ihr Zahlungsdienst erhalten, B1 Admin aber nie erfasst hat. So liegen alle Ihre Spendendaten an einem Ort. Das ist besonders nützlich, um Transaktionen zu finden, die nicht automatisch synchronisiert wurden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie die [Online-Spenden](online-giving-setup.md) ein, um Stripe oder Kingdom Funding mit B1 Admin zu verbinden. Der Menüpunkt **Fehlende Gaben importieren** und der Link auf der Seite Stapel erscheinen nur, wenn der Zahlungsdienst Ihrer Gemeinde Stripe oder Kingdom Funding ist, und nur für Personen, die Spenden bearbeiten dürfen.
- Prüfen Sie, ob in Ihrem Stripe- oder Kingdom-Funding-Dashboard Spenden für den Zeitraum vorhanden sind, den Sie importieren möchten.

</div>

## So funktioniert es

Der Import verläuft in zwei Schritten: Zuerst sehen Sie eine Vorschau dessen, was importiert würde, dann bestätigen Sie den Import. Dieses Vorgehen als Probelauf erlaubt Ihnen, alles zu prüfen, bevor Daten entstehen.

## Transaktionen importieren

1. Gehen Sie in **B1 Admin** zu **Spenden > Fehlende Gaben importieren**. Sie können auch oben auf der Seite **Stapel** auf **Fehlende Gaben importieren** klicken.
2. Die Seite **Fehlende Gaben importieren** öffnet sich.
3. Legen Sie unter **Zeitraum auswählen** das **Startdatum** und das **Enddatum** für die Transaktionen fest, die Sie importieren möchten. Der Zeitraum beginnt am 1. Januar dieses Jahres und reicht bis heute.
4. Klicken Sie auf **Vorschau**, um einen Probelauf zu starten. **Fehlende importieren** bleibt deaktiviert, bis eine Vorschau neue Transaktionen findet. Wenn Sie eines der beiden Datumsfelder ändern, wird die Vorschau gelöscht, damit Sie den neuen Zeitraum zuerst in der Vorschau prüfen.

## Die Vorschau prüfen

Die Vorschau listet jede Transaktion mit ihrer **Ereignis-ID** (das Stripe-Ereignis oder die Transaktions-ID von Kingdom Funding), **Typ**, **Betrag**, **Datum** und einem **Status**:

- **Neu** -- Diese Transaktion wurde noch nicht importiert und wird übernommen, wenn Sie fortfahren.
- **Bereits importiert** -- Diese Transaktion existiert bereits in B1 Admin und wird übersprungen. B1 erkennt sie auf drei Wegen: Das Ereignis oder die Transaktion wurde bereits verarbeitet, die Transaktions-ID steht bereits bei einer Gabe (so werden Banküberweisungen erkannt, die erst Tage später gutgeschrieben werden; die Spalte **Notizen** sagt dann „Mit vorhandener Spende über Transaktions-ID abgeglichen“), oder es gibt bereits eine Gabe mit gleichem Betrag, Datum und Spender („Mit vorhandener Spende nach Betrag/Datum/Person abgeglichen“).
- **Übersprungen** -- (nur Stripe) Eine Abbuchung, die zu einer wiederkehrenden Spende gehört. Stripe meldet diese zweimal, einmal als Abbuchung und einmal als bezahlte Rechnung. B1 erfasst die Rechnung, daher wird die Abbuchung mit der Notiz „Abonnement-Ereignis – wird durch invoice.paid behandelt“ übersprungen. Kingdom Funding meldet jede wiederkehrende Abbuchung nur einmal, daher wird dort nichts übersprungen. Rückerstattungen und fehlgeschlagene Abbuchungen werden gar nicht aufgeführt.

Eine Zusammenfassung oben zeigt die **Gesamtzahl** der Ereignisse sowie wie viele **neu**, **bereits importiert** und **übersprungen** sind. Konnte ein Ereignis nicht gelesen werden, erscheint eine Anzahl **Fehler**, und die Zeile des Ereignisses zeigt die Meldung in der Spalte **Notizen**.

:::info
Der Schritt Vorschau legt keine Datensätze an. Es ist eine reine Leseprüfung, damit Sie kontrollieren können, was passieren wird, bevor Sie sich festlegen.
:::

## Den Import abschließen

1. Prüfen Sie die Ergebnisse der Vorschau und die Summen in der Zusammenfassung.
2. Klicken Sie auf **Fehlende importieren**, um alle Transaktionen zu übernehmen, die als **Neu** markiert sind.
3. Nach dem Import wird die Liste zu **Importergebnisse**. Jede hinzugefügte Transaktion zeigt **Importiert**, und die Zusammenfassung erhält eine Anzahl **Importiert**. Eine Transaktion, die nicht gespeichert werden konnte, zeigt **Fehler** mit dem Grund in **Notizen**. Die übrigen werden trotzdem importiert.

Importierte Gaben werden der Person zugeordnet, die mit dem Stripe-Kunden oder der gespeicherten Zahlungsmethode von Kingdom Funding verknüpft ist. Gibt es keine solche Person, werden sie als anonym erfasst, sodass Sie den Spender danach zuweisen können. Sie landen im aktuellen Stapel und ohne Namen unter **Erfasst von**. Eine Gabe von Kingdom Funding geht an die Fonds der wiederkehrenden Spende des Spenders, sofern er eine hat, andernfalls in den Allgemeinen Fonds.

## Tipps zur Nutzung von Fehlende Gaben importieren

- Führen Sie den Import regelmäßig aus (wöchentlich oder monatlich), damit Ihre Unterlagen aktuell bleiben.
- Zeigt eine Transaktion **Bereits importiert**, existiert in B1 Admin bereits ein passender Eintrag. Sie müssen nichts tun.
- Nutzen Sie den Filter des Datumsbereichs, um sich auf einen bestimmten Zeitraum zu konzentrieren, wenn Sie nach bestimmten Transaktionen suchen.

:::tip
Prüfen Sie nach dem Import die Seite [Stapel](batches.md), ob die importierten Spenden korrekt erscheinen und die Summen mit Ihrem Stripe- oder Kingdom-Funding-Dashboard übereinstimmen.
:::

## Nächste Schritte

- Sehen Sie sich die [Spendenberichte](donation-reports.md) an, um die importierten Transaktionen zusammen mit Ihren übrigen Spendendaten zu prüfen
- Stellen Sie sicher, dass importierte Spenden den richtigen [Fonds](funds.md) zugeordnet sind, damit die [Spendenbescheinigungen](giving-statements.md) stimmen
