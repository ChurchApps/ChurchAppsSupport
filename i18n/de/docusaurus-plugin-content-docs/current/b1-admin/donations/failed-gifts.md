---
title: "Fehlgeschlagene Gaben"
description: "Finden Sie in B1 Admin wiederkehrende und einmalige Banküberweisungs-Gaben, bei denen das Zahlungs-Gateway den Betrag nicht einziehen konnte, versuchen Sie erneut die Belastung, verfolgen Sie die Erinnerungs-E-Mails für Spender und bereinigen Sie fehlgeschlagene Gateway-Ereignisse."
---

# Fehlgeschlagene Gaben

<div class="article-intro">

Kann die planmäßige Gabe eines Spenders nicht belastet werden oder wird eine einmalige Banküberweisung zurückgegeben – etwa wegen einer abgelaufenen Karte, einer abgelehnten Zahlung oder eines leeren Kontos –, erfasst B1 sie als fehlgeschlagene Gabe, statt sie stillschweigend zu verwerfen. Auf der Seite **Fehlgeschlagene Gaben** sind diese Gaben an einem Ort gesammelt, sodass Sie die Belastung erneut versuchen oder dem Spender nachgehen können. Solange die Gabe unbezahlt ist, schreibt B1 dem Spender in Ihrem Namen E-Mails.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **View Donations**, um **Failed Gifts** zu öffnen, und **Edit Donations**, um **Retry** zu verwenden
- Fehlgeschlagene Belastungen werden über den Webhook Ihres Gateways (Stripe oder Kingdom Funding) gemeldet. Hat Ihre Gemeinde Stripe verbunden, bevor es diese Funktion gab, öffnen Sie **Settings**, klicken Sie bei **Giving** auf Bearbeiten und einmal auf **Save**, um den Webhook zu aktualisieren. Bei Kingdom Funding stellen Sie sicher, dass der Webhook im Kontrollpanel von Kingdom Funding auch fehlgeschlagene Transaktionen sendet und nicht nur erfolgreiche (siehe [Einrichtung der Online-Spenden](online-giving-setup.md#failed-recurring-gifts))

</div>

## Wie eine Gabe hier landet

Jedes Mal, wenn Stripe oder Kingdom Funding versucht, eine wiederkehrende Gabe einzuziehen, und die Zahlung fehlschlägt, meldet dies der Anbieter an B1, und B1 speichert für diesen Versuch eine Spende mit dem Status **Failed**. Fehlgeschlagene Gaben bleiben aus den Stapelsummen, dem Übersichts-Dashboard, den Fondssummen, dem Fortschritt von Kampagnen und den Zuwendungsbestätigungen heraus, sodass Ihre Berichte nur Geld zählen, das tatsächlich eingegangen ist. Nur Stripe und Kingdom Funding melden fehlgeschlagene wiederkehrende Belastungen an B1. Eine einmalige Gabe per Banküberweisung wird hier ebenfalls aufgeführt, wenn die Bank sie nach dem Bezahlvorgang zurückweist; einmalige Gaben, die beim Bezahlen abgelehnt werden, entstehen nie als Datensatz. Bei Kingdom Funding wird eine fehlgeschlagene Belastung nur erfasst, wenn B1 erkennen kann, welche gespeicherte Zahlungsmethode des Spenders verwendet wurde, denn ohne Spender gibt es niemanden, dem man eine E-Mail schreiben oder dessen Zahlung man wiederholen könnte.

## Die Seite Failed Gifts

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu), klappen Sie **Donations** auf und klicken Sie auf **Fehlgeschlagene Gaben** (oder rufen Sie **/donations/failed** auf). Der Untertitel unter dem Seitentitel fasst die Liste zusammen: „3 failed · $275 at risk“. Der Betrag wird in Ihre Gemeindewährung umgerechnet, wenn die Gaben in einer anderen Währung gemacht wurden.

Jede Zeile zeigt:

- **Person** -- den Spender, verlinkt mit seinem Datensatz, sofern Sie Personen einsehen dürfen, oder **Anonymous**
- **Amount** -- in der Währung, in der die Gabe versucht wurde
- **Date** -- das Datum des fehlgeschlagenen Versuchs
- **Gateway Message** -- der Grund, den das Gateway angegeben hat, etwa die Ablehnungsmeldung des Kartenausstellers. Lange Meldungen werden gekürzt; fahren Sie mit der Maus darüber, um den vollständigen Text zu lesen
- **Retry** -- eine Schaltfläche für Personen mit **Edit Donations**, angezeigt, wenn Ihr Gateway einen erneuten Versuch unterstützt (Stripe oder Kingdom Funding)

Wenn nichts offen ist, zeigt die Seite „No failed gifts.“

## Eine Belastung erneut versuchen

Sobald der Spender das Problem behoben hat — er hat seine Karte in B1.church aktualisiert oder Sie haben ihm eine neue Zahlungsmethode hinzugefügt (siehe [Zahlungsmethoden eines Spenders verwalten](person-giving.md#managing-a-donors-payment-methods)) —, klicken Sie in der Zeile auf **Retry**. Bei Stripe bittet B1 Stripe, die offene Rechnung erneut einzuziehen. Bei Kingdom Funding belastet B1 die gespeicherte Karte oder das Bankkonto des Spenders einmal mit dem Betrag der Gabe.

- Geht die Belastung durch, wechselt der Status der Gabe zu **Complete**, sie verschwindet aus dieser Liste und zählt wie jede andere Gabe in Summen und Bestätigungen.
- Wird die Belastung erneut abgelehnt, bleibt die Zeile bestehen, und oben auf der Seite erscheint eine Meldung: „The retry was declined.  Ask the donor to update their payment method.“ (oder die eigene Fehlermeldung des Gateways).

Nur Gaben mit noch dem Status **Failed** lassen sich erneut versuchen, und nur über ein Gateway, das dies unterstützt. Betrag oder Zahlungsmethode können Sie auf dieser Seite nicht ändern; die wiederkehrende Gabe des Spenders selbst bearbeiten Sie in seinem Personendatensatz unter **Recurring**.

## Was der Spender erhält {#what-the-donor-receives}

B1 schreibt dem Spender automatisch an die E-Mail-Adresse seines Personendatensatzes, sodass Sie dem ersten Fehlschlag in der Regel nicht selbst nachgehen müssen:

| Wann | E-Mail |
|------|--------|
| Am Tag, an dem die Belastung fehlschlägt | „We couldn't process your recurring gift“ |
| 3 Tage später, falls noch unbezahlt | „Your recurring gift still hasn't gone through“ |
| 7 Tage später, falls noch unbezahlt | „Last reminder about your recurring gift“ |

Jede E-Mail trägt den Betreff „Your Recurring Donation Needs Attention“, nennt den Betrag und das Datum des Versuchs, erklärt, dass Bank oder Kartenaussteller die Zahlung abgelehnt haben, und enthält einen Link **Update your payment method**, der die Seite **Giving** des Spenders auf Ihrer B1.church-Website öffnet. Jede Erinnerung wird pro fehlgeschlagener Gabe nur einmal gesendet. Spender ohne hinterlegte E-Mail-Adresse erhalten nichts; prüfen Sie daher die **Gateway Message** und kontaktieren Sie sie auf anderem Wege.

Bricht Stripe nach seinen eigenen Wiederholungsversuchen die wiederkehrende Gabe ab, erhält der Spender noch eine E-Mail, „Your Recurring Donation Was Canceled“, die erklärt, dass keine weiteren Belastungen erfolgen, und ihn einlädt, die Gabe erneut einzurichten. Eine wiederkehrende Gabe, die Sie oder der Spender absichtlich abbrechen, löst keine E-Mail aus.

:::tip
Ein [Workflow-Auslöser](../serving/workflows.md#triggers) **Recurring gift · Created** kann einen Spender auf einer Nachfass-Liste ergänzen, sobald er einen neuen Zeitplan einrichtet. Das ist eine gute Möglichkeit zu prüfen, ob eine nach wiederholten Fehlschlägen abgebrochene Gabe ersetzt wurde.
:::

## Fehlgeschlagene Gateway-Ereignisse auf der Seite Batches {#failed-gateway-events-on-the-batches-page}

Getrennt von den fehlgeschlagenen Gaben führt B1 ein Protokoll von Problemereignissen, die Ihr Zahlungs-Gateway meldet. Sind welche vorhanden, erscheint oben auf **Donations > Batches** die Schaltfläche **Failed events (2)**; die Zahl zählt die Ereignisse, die noch nicht als gelöst markiert sind. Ein Klick blendet das Panel **Failed Donations** unter der Stapelliste ein oder aus.

Jedes Ereignis zeigt den Ereignistyp und das Datum, die **Person**, um die es geht (verlinkt, wenn Sie Personen einsehen dürfen), den Namen des **Event** (verlinkt mit dem Ereignis im Dashboard des Gateways, sofern der Anbieter dies unterstützt) und die **Message** des Gateways. Haben Sie sich um ein Ereignis gekümmert, klicken Sie auf **Mark as Resolved**; der Eintrag wechselt von Rot zu normalem Text und fällt aus der Zählung heraus. Mit **Mark as Unresolved** öffnen Sie ihn wieder. Diese Änderung zu speichern erfordert **Edit Donations**.

## Ausstehende Gaben

Banküberweisungen (ACH) brauchen einige Tage, bis sie verbucht sind. Solange Stripe wartet, erscheint die Gabe in ihrem Stapel mit einem Abzeichen **Pending** und ihrem Betrag in Orange; sie ist bereits in der Stapelsumme enthalten. Sobald die Zahlung verbucht ist, wird sie ohne Ihr Zutun **Complete**. Lehnt die Bank sie ab, wird sie zur fehlgeschlagenen Gabe und erscheint auf dieser Seite.

## Verwandte Artikel

- [Einrichtung der Online-Spenden](online-giving-setup.md) -- Anbindung von Stripe oder Kingdom Funding und Einrichtung des Webhooks
- [Spenden einer Person](person-giving.md) -- wiederkehrende Gabe oder Zahlungsmethoden eines Spenders ändern
- [Spendenstapel](batches.md) -- wo das Panel **Failed events** zu finden ist
- [Spenden erfassen](recording-donations.md#gift-statuses) -- was **Pending**, **Refunded** und **Failed** bei einer Gabe bedeuten
