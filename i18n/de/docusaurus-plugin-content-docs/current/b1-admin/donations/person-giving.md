---
title: "Spenden im Personendatensatz"
description: "Sehen Sie in B1 Admin die vollständige Spendenhistorie eines Spenders, drucken und exportieren Sie seine Bescheinigung und verwalten Sie direkt im Personendatensatz seine wiederkehrenden Gaben und gespeicherten Zahlungsmethoden."
---

# Spenden im Personendatensatz

<div class="article-intro">

Jeder Personendatensatz in B1 Admin hat einen Bereich für Spenden. Er zeigt, was die Person (und ihr Haushalt) in diesem Jahr gegeben hat, öffnet sich zu einem vollständigen Verzeichnis aller hinterlegten Gaben und erlaubt dem Team, eine Bescheinigung zu drucken, den Verlauf zu exportieren, im Namen des Spenders zu geben und dessen wiederkehrende Gaben und gespeicherte Zahlungsmethoden zu betreuen – alles, ohne den Datensatz zu verlassen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Spenden anzeigen**, um Spenden überhaupt im Personendatensatz zu sehen. **Eine Gabe erfassen** erfordert zusätzlich **Spenden bearbeiten** (siehe [Wer was sehen kann](index.md#who-can-see-what))
- Online-Spenden müssen [eingerichtet](online-giving-setup.md) sein, damit die Werkzeuge **Geben**, **Wiederkehrend** und **Zahlungsmethoden** funktionieren; Verlauf, Bescheinigung und CSV-Export funktionieren auch für Bar- und Scheckspenden

</div>

## Die Karte Spenden {#the-donations-card}

Öffnen Sie eine Person unter **Personen**. Unter den Karten ihres Datensatzes befindet sich **Spenden**. Sie zeigt:

- Die Summe dieses Jahres, gefolgt von „in 2026 · 12 Gaben“. Lebt die Person in einem Haushalt mit anderen Personen, umfasst die Summe alle Haushaltsmitglieder, und die Zeile ergänzt „gesamter Haushalt“.
- Eine kurze Tabelle mit den letzten Gaben dieses Jahres (höchstens fünf) mit **Datum**, **Fonds** und **Betrag**. Haben mehrere Haushaltsmitglieder gegeben, nennt eine Spalte **Gegeben von** den Spender. Unter der Tabelle zeigt „zeige die neuesten 5“, ob es mehr gibt.
- Links zu **Gabe erfassen** (wenn Sie **Spenden bearbeiten** haben; siehe [Eine Gabe aus dem Personendatensatz erfassen](recording-donations.md#logging-a-gift-from-a-persons-record)), zu **Alle Jahre** und zu **Bescheinigung 2026**, die die Bescheinigung dieses Jahres in der Druckansicht öffnet.

Hat in diesem Jahr niemand im Haushalt gegeben, lautet die Karte „Keine Gaben für 2026 erfasst.“ (oder „Keine Haushaltsgaben für 2026 erfasst.“). Liegt älteres Geben vor, erscheint außerdem „Letzte Gabe am 3. März 2025.“, damit Sie einen Spender, der nicht mehr gibt, von jemandem unterscheiden können, der noch nie gegeben hat.

:::info
Haben Sie [Datenschutz bei Spenden](../settings/church-settings.md#giving-privacy) eingeschaltet, sagt die Karte „Spenden sind in Personendatensätzen ausgeblendet.“ und zeigt statt der Beträge einen Link **Spenden anzeigen**. Ein Klick lädt das Geben dieser Person; es wird wieder ausgeblendet, sobald Sie einen anderen Datensatz öffnen.
:::

## Die Ansicht Spenden {#the-giving-view}

Klicken Sie auf **Alle Jahre**, um die vollständige Spendenansicht der Person zu öffnen. Ein Link **Zurück** oben führt zurück zum Datensatz, und daneben steht **Gabe erfassen** für Personen mit **Spenden bearbeiten**.

Das Verzeichnis **Spenden** zeigt:

- Eine Hauptsumme für das gewählte Jahr und eine Zusammenfassung wie „14 Gaben in 2026 · 8.450,00 $ seit 2019“ – die zweite Zahl umfasst alles, was für diese Person hinterlegt ist.
- Schaltflächen **Jahr** für jedes Jahr, in dem die Person gegeben hat, dazu das laufende Jahr und **Alle Jahre**. Die Ansicht öffnet sich auf dem laufenden Jahr oder, wenn in diesem Jahr keine Gaben vorliegen, auf dem neuesten Jahr mit Gaben. Beginnt Ihr Bescheinigungsjahr nicht im Januar, verwenden die Schaltflächen Bescheinigungsjahre wie **2025–2026** (siehe [Beginn des Bescheinigungsjahres](giving-statements.md#statement-year-start-month)).
- Die Gaben dieses Jahres, eine Zeile je Fonds, in den die Gabe geflossen ist, mit **Charge** (ein Link **Charge anzeigen**, der den Stapel öffnet, in dem die Gabe erfasst wurde), **Datum**, **Zahlungsart** (mit Scheck-Nummer bzw. Kartenziffern), **Fonds**, **Notizen** und **Betrag**. Gaben an nicht abzugsfähige Fonds sind hier enthalten, auch wenn sie in den Bescheinigungen fehlen.

Neben der Hauptsumme stehen die Aktionen:

- **Bescheinigung** – druckt die Spendenbescheinigung für das gewählte Jahr (bei **Alle Jahre** ausgeblendet). Die Bescheinigung öffnet sich in einer Druckansicht mit den Schaltflächen **Drucken** und **Schließen** und kehrt nach dem Drucken zum Datensatz zurück. Sie hat dasselbe Layout wie [Spendenbescheinigungen](giving-statements.md#whats-on-a-statement).
- **CSV** – lädt die angezeigten Gaben als `2026_donations.csv` (oder `all_donations.csv`) herunter, mit den Spalten amount, donationDate, fundName, method, methodDetails und notes.
- **Geben** – Gabe im Namen des Spenders erfassen (nur angezeigt, wenn ein Zahlungsanbieter verbunden ist).
- **Wiederkehrend** – die geplanten Gaben des Spenders.
- **Zahlungsmethoden** – die gespeicherten Karten und Bankkonten des Spenders.

Jede der letzten drei Aktionen öffnet sich anstelle des Verzeichnisses und hat einen Rücklink **Spenden**, um zurückzukehren.

## Im Namen eines Spenders geben {#giving-on-a-donors-behalf}

Verwenden Sie **Geben**, wenn ein Spender telefonisch eine Kartengabe macht oder Sie bittet, eine hinterlegte Karte zu belasten.

1. Klicken Sie auf **Geben**. Wählen Sie **Spende erfassen** für eine einmalige Gabe oder **Wiederkehrende Spende erfassen** für einen Zeitplan.
2. Wählen Sie eine gespeicherte Zahlungsmethode oder geben Sie eine neue Karte ein. Ist das Kästchen **Diese Karte für künftige Spenden speichern** angehakt, wird die neue Karte beim Spender im Datensatz für das nächste Mal aufbewahrt.
3. Bei einer wiederkehrenden Gabe legen Sie das **Startdatum** und den **Rhythmus** fest (**Wöchentlich**, **Alle zwei Wochen**, **Monatlich**, **Vierteljährlich** oder **Jährlich**).
4. Geben Sie unter **Fonds** den Betrag für jeden Fonds ein; mit **Weitere hinzufügen** teilen Sie die Gabe auf. Hier werden nur Fonds angeboten, die als **Für Spender sichtbar** markiert sind – wie auf der Seite Geben.
5. Möchte der Spender die Bearbeitungsgebühr übernehmen, setzen Sie den Haken im Kästchen, das lautet: „Ich übernehme gern … die Transaktionsgebühren, damit Sie 100 % meiner Spende behalten können.“ (Erzwingt Ihre Gemeinde Gebühren, zeigt das Formular stattdessen „Transaktionsgebühren von … werden berechnet.“; siehe [Spendeneinstellungen](giving-settings.md#transaction-fee-switch).) Die **Gesamtsumme der Spende** aktualisiert sich laufend.
6. Ergänzen Sie gegebenenfalls **Notizen** und klicken Sie dann auf **Spendenvorschau**. Die Vorschau listet den Spender, die **Spendenart**, das **Spendendatum** bzw. **Beginn am**, die **Fonds**, die **Zahlungsart**, eine etwaige **Transaktionsgebühr** und die **Summe**. Klicken Sie auf **Spenden**, um die Karte zu belasten.

Die Gabe wird über Ihren Anbieter belastet und wie jede andere Online-Gabe unter dem Spender erfasst; die E-Mail-Adresse des Spenders erhält die automatische Dankesmail (siehe [E-Mails an Spender](online-giving-setup.md#donor-emails)).

:::warning
Im Namen einer anderen Person zu geben, erfordert **Spenden bearbeiten**. Ohne diese Berechtigung erfasst B1 die Gabe unter *Ihrem eigenen* Personendatensatz statt unter dem des Spenders, obwohl Sie das Formular von dessen Seite aus geöffnet haben. Der Betrag muss in Ihrer Währung mindestens 0,50 betragen.
:::

## Wiederkehrende Gaben eines Spenders verwalten {#managing-a-donors-recurring-gifts}

Klicken Sie auf **Wiederkehrend**, um **Wiederkehrende Spenden** zu öffnen. Jede geplante Gabe zeigt ihr **Startdatum**, den **Betrag** (jeden Fonds und die **Summe**), das **Intervall** („Alle 1 Monat“, „Alle 2 Wochen“ und so weiter) und die **Zahlungsart** (Karte oder Bank mit den letzten vier Ziffern; „Zahlungsart nicht gefunden.“, wenn die Zahlungsart, mit der belastet wird, entfernt wurde).

Die Symbole in jeder Zeile hängen von Ihrem Anbieter ab:

- **Bearbeiten** (Stift) – bei Stripe angezeigt, wenn der Spender mindestens eine gespeicherte Zahlungsmethode hat. Das Formular **Wiederkehrende Spende bearbeiten** lässt Sie die **Zahlungsart** (welche gespeicherte Karte oder welches Bankkonto belastet wird) und den **Rhythmus** ändern. Klicken Sie auf **Speichern** oder auf **Löschen**, um die Gabe von hier aus zu beenden. Betrag und Fonds lassen sich nicht ändern; um sie zu ändern, beenden Sie die Gabe und richten Sie mit **Geben** eine neue ein.
- **Pausieren** / **Fortsetzen** – nur bei Stripe. Pausieren stoppt die Belastungen, bis Sie fortsetzen; eine pausierte Gabe ist als **Pausiert** markiert. Beide Aktionen verlangen eine Bestätigung.
- **Beenden** (Papierkorb) – für jeden Anbieter verfügbar. Bestätigen Sie „Möchten Sie diese wiederkehrende Spende wirklich beenden?“, dann wird der Zeitplan beim Anbieter beendet und aus der Liste entfernt.

Das Ändern, Pausieren oder Beenden einer wiederkehrenden Gabe einer anderen Person erfordert **Spenden bearbeiten**. Zeitpläne von Kingdom Funding und Paystack lassen sich beenden, aber nicht bearbeiten oder pausieren. Ein Stripe-Zeitplan, den Stripe selbst nach wiederholt fehlgeschlagenen Belastungen beendet, verschwindet ebenfalls aus dieser Liste; siehe [Fehlgeschlagene wiederkehrende Gaben](failed-gifts.md).

## Zahlungsmethoden eines Spenders verwalten {#managing-a-donors-payment-methods}

Klicken Sie auf **Zahlungsmethoden**, um **Zahlungsmethoden** zu öffnen, eine Liste der gespeicherten Karten und Bankkonten des Spenders mit den letzten vier Ziffern („Keine gespeicherten Zahlungsmethoden.“, wenn keine vorhanden sind). Die Liste erscheint nur, wenn Ihr Anbieter Zahlungsmethoden speichern kann (Stripe, Kingdom Funding oder Paystack); bei PayPal bleibt die Ansicht leer.

- Klicken Sie auf die Schaltfläche **+** und wählen Sie **Karte hinzufügen** oder **Bankkonto hinzufügen** (Bankkonten werden für Stripe und Kingdom Funding angeboten). Geben Sie die Angaben im geöffneten Formular ein und speichern Sie.
- Ein Bankkonto, das ohne sofortige Verifizierung hinzugefügt wurde, zeigt einen Link **Konto verifizieren**, bis die Kleinbeträge des Spenders eingegeben wurden.
- Klicken Sie bei einer Methode auf **Bearbeiten** (Stift), um sie zu aktualisieren (Stripe), oder auf **Löschen**. Das Löschen verlangt eine Bestätigung.

Die Schaltflächen zum Hinzufügen und Bearbeiten erscheinen für Personen mit der Berechtigung **Einstellungen bearbeiten** (und für eine Person, die ihren eigenen Datensatz ansieht); das Speichern oder Löschen einer Methode im Namen einer anderen Person erfordert zusätzlich **Spenden bearbeiten**.

:::info
Eine Karte oder ein Bankkonto, mit dem eine aktive wiederkehrende Gabe des Spenders belastet wird, lässt sich nicht löschen. Sie sehen dann: „Diese Zahlungsmethode wird von einer wiederkehrenden Gabe verwendet. Verschieben Sie die Gabe auf eine andere Zahlungsmethode und löschen Sie danach diese.“ Ändern Sie zuerst die **Zahlungsart** der wiederkehrenden Gabe oder beenden Sie sie. Bei PayPal kann B1 dies nicht prüfen, und das Löschen wird ausgeführt.
:::

## Verwandte Artikel

- [Spenden erfassen](recording-donations.md) – Bar-, Scheck- und Sachspenden erfassen, einschließlich **Gabe erfassen** aus dem Personendatensatz
- [Spendenbescheinigungen](giving-statements.md) – Jahresbescheinigungen für jeden Spender und was eine Bescheinigung enthält
- [Fehlgeschlagene wiederkehrende Gaben](failed-gifts.md) – wiederkehrende Belastungen, die der Zahlungsanbieter nicht einziehen konnte
- [Einrichtung der Online-Spenden](online-giving-setup.md) – einen Anbieter verbinden, damit Mitglieder online geben können
- [Spendenverlauf in B1.church](../../b1-church/giving/donation-history.md) – was der Spender auf seiner eigenen Seite Geben sieht
