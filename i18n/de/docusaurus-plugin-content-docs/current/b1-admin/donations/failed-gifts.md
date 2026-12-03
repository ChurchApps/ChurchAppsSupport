---
title: "Fehlgeschlagene wiederkehrende Gaben"
description: "Finden Sie in B1 Admin wiederkehrende Gaben, die der Zahlungsdienstleister nicht einziehen konnte, versuchen Sie die Abbuchung erneut, verfolgen Sie die Erinnerungs-E-Mails nach, die Spendende erhalten, und bereinigen Sie fehlgeschlagene Ereignisse des Zahlungsdienstleisters."
---

# Fehlgeschlagene wiederkehrende Gaben

<div class="article-intro">

Wenn die geplante Gabe einer spendenden Person nicht abgebucht werden kann – etwa wegen einer abgelaufenen Karte, einer abgelehnten Zahlung oder eines leeren Kontos –, erfasst B1 dies als fehlgeschlagene Gabe, statt sie stillschweigend zu verwerfen. Auf der Seite **Fehlgeschlagene Gaben** sind diese an einer Stelle gesammelt, sodass Sie die Abbuchung erneut versuchen oder sich mit der spendenden Person in Verbindung setzen können. Solange die Gabe unbezahlt ist, sendet B1 der spendenden Person in Ihrem Auftrag E-Mails.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Spenden anzeigen**, um **Fehlgeschlagene Gaben** zu öffnen, und **Spenden bearbeiten**, um **Erneut versuchen** zu verwenden
- Fehlgeschlagene Abbuchungen werden über Stripe-Webhooks gemeldet. Hat Ihre Kirche Stripe verbunden, bevor es diese Funktion gab, öffnen Sie **Einstellungen**, klicken Sie bei **Giving** auf Bearbeiten und einmal auf **Speichern**, um den Webhook zu aktualisieren (siehe [Einrichtung von Online-Giving](online-giving-setup.md#failed-recurring-gifts))

</div>

## So gelangt eine Gabe hierher {#how-a-gift-ends-up-here}

Jedes Mal, wenn Stripe versucht, eine wiederkehrende Gabe einzuziehen, und die Zahlung fehlschlägt, meldet Stripe dies an B1, und B1 speichert für diesen Versuch eine Spende mit dem Status **Fehlgeschlagen**. Fehlgeschlagene Gaben werden aus Stapelsummen, dem Dashboard „Übersicht“, Fondssummen, Kampagnenfortschritt und Spendenbescheinigungen herausgehalten, sodass Ihre Berichte nur Geld zählen, das tatsächlich eingegangen ist. Nur Stripe meldet fehlgeschlagene wiederkehrende Abbuchungen an B1; einmalige Gaben, die an der Kasse abgelehnt werden, erzeugen keinen Datensatz.

## Die Seite Fehlgeschlagene Gaben {#the-failed-gifts-page}

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu), klappen Sie **Spenden** auf und klicken Sie auf **Fehlgeschlagene Gaben** (oder rufen Sie **/donations/failed** auf). Die Seite trägt den Titel **Fehlgeschlagene wiederkehrende Gaben**, und ihr Untertitel fasst die Liste zusammen: „3 fehlgeschlagen · 275 $ gefährdet“. Der Betrag wird in Ihre Kirchenwährung umgerechnet, falls die Gaben in einer anderen Währung getätigt wurden.

Jede Zeile zeigt:

- **Person** – die spendende Person, verknüpft mit ihrem Datensatz, wenn Sie Personen anzeigen dürfen, oder **Anonym**
- **Betrag** – in der Währung, in der die Abbuchung versucht wurde
- **Datum** – das Datum des fehlgeschlagenen Versuchs
- **Nachricht des Zahlungsdienstleisters** – der Grund, den der Dienstleister angegeben hat, etwa die Ablehnungsmeldung des Kartenausstellers. Lange Meldungen werden gekürzt; fahren Sie mit der Maus darüber, um den vollständigen Text zu lesen
- **Erneut versuchen** – eine Schaltfläche für Personen mit der Berechtigung **Spenden bearbeiten**, die angezeigt wird, wenn Ihr Zahlungsdienstleister einen erneuten Versuch unterstützt (Stripe)

Wenn nichts offen ist, zeigt die Seite „Keine fehlgeschlagenen wiederkehrenden Gaben.“

## Eine Abbuchung erneut versuchen {#retrying-a-charge}

Sobald die spendende Person das Problem behoben hat – sie hat ihre Karte in B1.church aktualisiert, oder Sie haben für sie eine neue Zahlungsmethode hinterlegt (siehe [Zahlungsmethoden einer spendenden Person verwalten](person-giving.md#managing-a-donors-payment-methods)) –, klicken Sie in der Zeile auf **Erneut versuchen**. B1 bittet Stripe, die offene Rechnung erneut einzuziehen.

- Geht die Abbuchung durch, ändert sich der Status der Gabe zu **Abgeschlossen**, sie verschwindet aus dieser Liste und zählt in Summen und Bescheinigungen wie jede andere Gabe.
- Wird die Abbuchung erneut abgelehnt, bleibt die Zeile bestehen, und oben auf der Seite erscheint eine Meldung: „Der erneute Versuch wurde abgelehnt. Bitten Sie die spendende Person, ihre Zahlungsmethode zu aktualisieren.“ (oder die eigene Fehlermeldung des Zahlungsdienstleisters).

Nur Gaben, deren Status noch **Fehlgeschlagen** ist, können erneut versucht werden, und nur über einen Zahlungsdienstleister, der dies unterstützt. Betrag oder Zahlungsmethode lassen sich auf dieser Seite nicht ändern; die wiederkehrende Gabe selbst bearbeiten Sie im Personendatensatz der spendenden Person unter **Wiederkehrend**.

## Was die spendende Person erhält {#what-the-donor-receives}

B1 sendet der spendenden Person automatisch eine E-Mail an die E-Mail-Adresse in ihrem Personendatensatz. Sie müssen dem ersten Fehlschlag daher meist nicht selbst nachgehen:

| Wann | E-Mail |
|------|--------|
| Am Tag, an dem die Abbuchung fehlschlägt | „Wir konnten Ihre wiederkehrende Gabe nicht verarbeiten“ |
| 3 Tage später, falls noch unbezahlt | „Ihre wiederkehrende Gabe ist noch nicht durchgegangen“ |
| 7 Tage später, falls noch unbezahlt | „Letzte Erinnerung zu Ihrer wiederkehrenden Gabe“ |

Jede E-Mail hat den Betreff „Ihre wiederkehrende Spende benötigt Aufmerksamkeit“, nennt den Betrag und das Datum des Versuchs, teilt mit, dass die Bank oder der Kartenaussteller die Zahlung abgelehnt hat, und enthält einen Link **Zahlungsmethode aktualisieren**, der die Seite **Giving** der spendenden Person auf Ihrer B1.church-Website öffnet. Jede Erinnerung wird pro fehlgeschlagener Gabe nur einmal gesendet. Spendende ohne hinterlegte E-Mail-Adresse erhalten nichts, prüfen Sie daher die **Nachricht des Zahlungsdienstleisters** und kontaktieren Sie sie auf anderem Weg.

Gibt Stripe nach eigenen Wiederholungsversuchen auf und beendet die wiederkehrende Gabe, erhält die spendende Person eine weitere E-Mail mit dem Betreff „Ihre wiederkehrende Spende wurde beendet“. Darin wird erklärt, dass keine weiteren Abbuchungen erfolgen, und sie wird eingeladen, die Gabe erneut einzurichten. Eine wiederkehrende Gabe, die Sie oder die spendende Person absichtlich beenden, löst keine E-Mail aus.

:::tip
Ein [Workflow-Auslöser](../serving/workflows.md#triggers) **Wiederkehrende Gabe · Erstellt** kann eine spendende Person auf eine Nachfass-Tafel setzen, sobald sie einen neuen Zahlungsplan einrichtet. Das ist ein guter Ort, um zu prüfen, ob eine Gabe, die nach wiederholten Fehlschlägen beendet wurde, ersetzt wurde.
:::

## Fehlgeschlagene Ereignisse des Zahlungsdienstleisters auf der Seite Stapel {#failed-gateway-events-on-the-batches-page}

Getrennt von fehlgeschlagenen Gaben führt B1 ein Protokoll über Problemereignisse, die Ihr Zahlungsdienstleister meldet. Sind welche vorhanden, erscheint oben auf **Spenden > Stapel** eine Schaltfläche **Fehlgeschlagene Ereignisse (2)**; die Zahl zählt die Ereignisse, die noch nicht als gelöst markiert sind. Klicken Sie darauf, um das Feld **Fehlgeschlagene Spenden** unter der Stapelliste ein- oder auszublenden.

Jedes Ereignis zeigt den Ereignistyp und das Datum, die betroffene **Person** (verknüpft, wenn Sie Personen anzeigen dürfen), den Namen des **Ereignisses** (verknüpft mit dem Ereignis im Dashboard Ihres Zahlungsdienstleisters, sofern der Anbieter dies unterstützt) und die **Nachricht** des Zahlungsdienstleisters. Haben Sie sich um ein Ereignis gekümmert, klicken Sie auf **Als gelöst markieren**; der Eintrag wechselt von Rot zu normalem Text und fällt aus der Zählung heraus. Klicken Sie auf **Als ungelöst markieren**, um ihn wieder zu öffnen. Zum Speichern dieser Änderung benötigen Sie die Berechtigung **Spenden bearbeiten**.

## Ausstehende Gaben {#pending-gifts}

Bankeinzüge (ACH) brauchen einige Tage, bis sie verbucht sind. Solange Stripe wartet, erscheint die Gabe in ihrem Stapel mit dem Abzeichen **Ausstehend** und ihrem Betrag in Orange; sie ist bereits in der Stapelsumme enthalten. Sobald die Zahlung verbucht ist, wird sie ohne Ihr Zutun **Abgeschlossen**. Lehnt die Bank sie ab, wird sie zu einer fehlgeschlagenen Gabe und erscheint auf dieser Seite.

## Verwandte Artikel {#related-articles}

- [Einrichtung von Online-Giving](online-giving-setup.md) – Verbinden von Stripe und Aktualisieren des Webhooks
- [Giving im Personendatensatz](person-giving.md) – wiederkehrende Gabe oder Zahlungsmethoden einer spendenden Person ändern
- [Spendenstapel](batches.md) – wo sich das Feld **Fehlgeschlagene Ereignisse** befindet
- [Spenden erfassen](recording-donations.md#gift-statuses) – was **Ausstehend**, **Erstattet** und **Fehlgeschlagen** bei einer Gabe bedeuten
