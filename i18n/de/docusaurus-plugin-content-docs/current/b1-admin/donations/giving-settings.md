---
title: "Referenz der Spendeneinstellungen"
description: "Jedes Feld im Bereich Einstellungen > Spenden in B1 Admin erklärt: Zahlungsanbieter und Schlüssel, der Schalter für Transaktionsgebühren, Währung, Sätze für Bearbeitungsgebühren, Bescheinigungsoptionen und Spendenschutz."
---

# Referenz der Spendeneinstellungen

<div class="article-intro">

Die gesamte Spendenkonfiguration Ihrer Kirche befindet sich in einem Bereich der **Einstellungen**. Diese Seite geht jedes Feld unter **Einstellungen > Spenden** und dem zugehörigen Bereich **Spendenschutz** durch, erklärt, was jedes bewirkt, und verweist auf den Artikel, der es ausführlich behandelt. Nutzen Sie sie, wenn Sie vor einer Änderung nicht sicher sind, was eine Einstellung verändert.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Einstellungen bearbeiten** unter **Spenden**. Ohne sie erscheint der Bereich **Spenden** auf der Seite Einstellungen nicht
- Halten Sie die API-Schlüssel Ihres Anbieters bereit, wenn Sie ein Zahlungsgateway verbinden (siehe [Einrichtung der Online-Spenden](online-giving-setup.md))

</div>

## Den Bereich öffnen

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu), klicken Sie auf **Einstellungen** und dann links in der Liste auf **Spenden** (auch die Schaltfläche **Bescheinigungsformat** auf der Seite Spendenbescheinigungen führt hierher). Die Nur-Lese-Ansicht zeigt Ihren Anbieter und Ihre Währung, zum Beispiel „Stripe · USD“. Klicken Sie auf **Bearbeiten**, um etwas zu ändern. Alle unten genannten Felder werden gemeinsam gespeichert, wenn Sie auf **Speichern** klicken; **Abbrechen** verwirft die Änderungen.

## E-Mail bei Änderung der Spendeneinstellungen {#change-alerts}

Wenn eine Änderung betreffen könnte, wohin Ihre Spenden fließen, sendet B1 eine E-Mail an alle, die die Einstellungen Ihrer Gemeinde bearbeiten dürfen. Die E-Mail mit dem Betreff „Ihre Online-Spendeneinstellungen wurden geändert“ nennt, wer die Änderung vorgenommen hat und worum es ging: Spenden eingerichtet oder entfernt, ein neuer Anbieter, neue Kontoschlüssel, ein anderer Modus oder andere Anbietereinstellungen. Die Schlüssel sind nie enthalten. Wenn nur Gebühren oder die Währung geändert werden oder ohne Änderungen gespeichert wird, wird nichts gesendet.

Wenn Sie diese E-Mail erhalten und sie nicht erwartet haben, prüfen Sie den Bereich **Giving** und fragen Sie die darin genannte Person nach.

## Zahlungsgateway

### Anbieter

Welches Unternehmen Ihre Online-Gaben verarbeitet: **Keiner**, **Stripe**, **Kingdom Funding**, **Paystack** oder **PawaPay** (Mobile Money). **PayPal** erscheint nur, wenn Ihre Kirche bereits damit verbunden war; für neue Einrichtungen wird es nicht angeboten. Die Auswahl eines Anbieters zeigt dessen Einrichtungssatz mit einem Link zu seinem Dashboard und den unten genannten Schlüsselfeldern.

Wählen Sie **Keiner**, um Online-Spenden abzuschalten. B1 entfernt das gespeicherte Gateway (einschließlich der Schlüssel), und die öffentliche Spendenseite nimmt keine Gaben mehr an. Ihre erfassten Spenden bleiben unberührt, und Sie können weiterhin eine **Währung** für die Gaben wählen, die Sie von Hand eintragen.

### Schlüsselfelder

Die Felder hängen vom Anbieter ab:

| Anbieter | Felder |
|----------|--------|
| Stripe | **Öffentlicher Schlüssel**, **Geheimer Schlüssel** |
| Kingdom Funding | **Tokenisierungsschlüssel**, **Quellschlüssel**, **Webhook-Schlüssel** |
| Paystack | **Öffentlicher Schlüssel**, **Geheimer Schlüssel** |
| PawaPay | **Mode** (**Live** oder **Test (sandbox)**), **API Token** |
| PayPal (bestehende Kirchen) | **Client-ID**, **Client-Geheimnis** |

Geheime Felder werden nach dem Speichern nie wieder angezeigt; sie erscheinen als `********`. Lassen Sie ein geheimes Feld leer, um den gespeicherten Wert zu behalten, oder fügen Sie einen neuen Schlüssel ein, um ihn zu ersetzen. Beim ersten Auswählen eines Anbieters und jedes Mal, wenn Sie von einem Anbieter zu einem anderen wechseln, ist der geheime Schlüssel erforderlich; B1 speichert nicht und meldet „Bitte geben Sie den geheimen/privaten Schlüssel für diesen Anbieter ein, bevor Sie speichern.“

Bei Kingdom Funding, Paystack und PawaPay wird unter dem Anbietersatz eine **Webhook-URL** mit einer Kopierschaltfläche angezeigt; fügen Sie sie im Dashboard Ihres Anbieters ein, damit B1 von abgeschlossenen und wiederkehrenden Zahlungen erfährt. Fehlt der **Webhook Key** von Kingdom Funding, warnt eine Meldung, dass Zahlungsaktualisierungen abgelehnt werden: Geben Sie den Schlüssel ein und speichern Sie, und verwenden Sie danach **Import Missing Gifts**, um nachträglich alles zu importieren, worüber B1 nicht informiert wurde. Stripe braucht keinen manuellen Webhook-Schritt: B1 registriert beim Speichern seinen eigenen Webhook bei Stripe. Deshalb aktualisiert ein erneutes Speichern auch die Ereignisse, die Stripe sendet (siehe [Fehlgeschlagene Gaben](failed-gifts.md)).

### Schalter für Transaktionsgebühren {#transaction-fee-switch}

Der Schalter **Transaktionsgebühr** (sein Hilfesymbol lautet „Zwingt Nutzer automatisch, die Transaktionsgebühren zu übernehmen“) bestimmt, ob die Übernahme der Bearbeitungsgebühr dem Spender überlassen oder verpflichtend ist:

- **Aus** (Standard) -- Das Spendenformular zeigt ein Kontrollkästchen „Ich füge großzügig ... hinzu, um die Transaktionsgebühren zu decken, damit Sie 100 % meiner Spende behalten können.“ Die Spender entscheiden selbst.
- **Ein** -- Die Gebühr wird immer hinzugefügt. Das Formular zeigt „Transaktionsgebühren von ... werden angewendet.“ ohne Kontrollkästchen, und der **Gesamtbetrag der Spende** enthält die Gebühr.

In beiden Fällen wird die Gebühr anhand der Sätze unter [Gebühren & Bescheinigungen](#fees-and-statements) berechnet, die Gabe wird mit dem vom Spender gewählten Fondsbetrag erfasst, und der Zusatzbetrag erscheint als **Transaktionsgebühr** in der Dankes-E-Mail des Spenders. B1 selbst nimmt keinen Anteil.

### Währung

Die Währung, in der Ihre Kirche Gaben annimmt und erfasst. Ist ein Anbieter ausgewählt, enthält die Liste die Währungen, die dieser Anbieter unterstützt, und ein Hinweis erinnert Sie, dieselbe Währung im Dashboard des Anbieters zu aktivieren. Bei **Keiner** sind alle Währungen aufgelistet, mit dem Hinweis „Die Währung, in der Ihre Kirche Gaben erfasst.“ Siehe [Währung wählen](online-giving-setup.md#choosing-your-currency) und [Unterstützung mehrerer Währungen](multi-currency.md).

## Gebühren & Bescheinigungen {#fees-and-statements}

### Sätze für Bearbeitungsgebühren {#processing-fee-rates}

Diese Sätze dienen zur Berechnung der Gebühr, die Spendern angezeigt wird (und bei kostenpflichtigen Veranstaltungsanmeldungen). Die angezeigten Felder hängen vom Anbieter ab:

| Anbieter | Felder | Ausgangswerte |
|----------|--------|-----------------|
| Stripe | **Fixbetrag [ Kreditkarte ]**, **Transaktionsgebühr [ Kreditkarte ]** (Prozent) | Der Standardsatz von Stripe für Ihre Währung, zum Beispiel 0,30 und 2,9 in USD |
| Stripe, nur USD | **Fixbetrag [ ACH ]** (Prozent), **Obergrenze [ ACH ]** (Betrag) | 0,8 und 5 |
| PayPal | **Fixbetrag [ PayPal ]**, **Transaktionsgebühr [ PayPal ]** | 0,30 und 2,9 |
| Kingdom Funding | **Fixbetrag [ Kingdom Funding ]**, **Transaktionsgebühr [ Kingdom Funding ]** | 0,30 und 2,9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | Leer (keine Gebühr wird angeboten, bis Sie Ihre Sätze eingeben) |
| Kingdom Funding, Bankgaben | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | Leer (Bankgaben verwenden die Kartensätze von Kingdom Funding) |

Die Kartengebühr wird so berechnet, dass Ihre Kirche die volle Gabe erhält, nachdem der Zahlungsdienst seinen Anteil abgezogen hat: `(gift + flat rate) / (1 − percent) − gift`. Bei einer Kartenspende von 100,00 mit 0,30 und 2,9 % wird der Spender um 3,30 gebeten. Die Stripe-ACH-Gebühr wird auf die gleiche Weise aus dem ACH-Prozentsatz berechnet (ohne Fixbetrag) und dann auf die **Obergrenze** begrenzt: Bei einer Banküberweisung von 100,00 mit 0,8 % wird ein Betrag von 0,81 verlangt. Haben Sie mit Ihrem Anbieter andere Sätze ausgehandelt, tragen Sie diese hier ein, damit der Betrag, den Sie von Spendern verlangen, dem entspricht, was Ihnen berechnet wird. Ein geleertes Feld stellt den Standardwert wieder her.

### Gebühren für Kingdom Funding Bank (ACH) {#kingdom-funding-ach-fees}

Bei Kingdom Funding verwenden Kartengaben **Flat Rate [ Kingdom Funding ]** und **Transaction Fee [ Kingdom Funding ]**, und Banküberweisungen (ACH) verwenden **Flat Rate [ Kingdom Funding ACH ]** und **Transaction Fee [ Kingdom Funding ACH ]**. Der Hilfetext unter den Feldern fasst es zusammen: "Leave the ACH fields empty to charge the card fee, or enter 0 for no fee."

- **Leer** (der Standard) – dieser Teil der Bankgebühr verwendet den Kartenwert, der im leeren Feld abgeblendet angezeigt wird. Jedes ACH-Feld greift für sich auf den Kartenwert zurück, sodass Sie nur den Prozentsatz festlegen und den Fixbetrag der Karte beibehalten können.
- **0** – kein Entgelt für diesen Teil. Geben Sie in beiden ACH-Feldern 0 ein, damit für Banküberweisungen gar keine Gebühr erhoben wird.
- **Anderer Wert** – wird für Banküberweisungen anstelle des Kartenwerts verwendet.

Die Bankgebühr verwendet dieselbe Formel wie die Kartengebühr, damit die Kirche die volle Gabe erhält. Beispiel: Bei **Transaction Fee [ Kingdom Funding ACH ]** von 3 und **Flat Rate [ Kingdom Funding ACH ]** von 0 wird bei einer Banküberweisung von 100,00 ein Betrag von 3,09 verlangt. Auf dem Gabenformular folgt die Gebühr der Auswahl des Spenders **Card** / **Bank (ACH)** und wird neu berechnet, wenn er umschaltet.

:::info
Wenn Sie die **Währung** ändern, werden die Kartengebühr-Felder mit den Standardsätzen des Anbieters für diese Währung neu befüllt, aber nur, wenn Sie nie eigene Werte gespeichert haben. Gespeicherte Sätze bleiben erhalten.
:::

### Bescheinigungsfelder {#statement-fields}

Der Rest des Bereichs steuert die gedruckten Spendenbescheinigungen und was Mitglieder von ihrer eigenen Historie sehen:

- **Bescheinigungsformat** -- **Standard**, **Kanada – CRA-Offizielle Quittung**, **Australien** oder **Neuseeland**. Siehe [Quittungsformate für Kanada, Australien und Neuseeland](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Steuernummer** (für diese Formate beschriftet als **CRA-Registrierungsnummer**, **ABN** oder **NZ-Wohltätigkeitsregistrierungsnummer**) und **Organisationsadresse** -- siehe [Steuernummer und Organisationsadresse](giving-statements.md#tax-id-and-organization-address).
- **Name des Bevollmächtigten** und für Kanada **Ausstellungsort** -- nur bei den Länderformaten sichtbar.
- **Spendenhistorie für Mitglieder** -- **Alle Jahre**, **Bis 2025** (oder ein anderes Jahr) oder **Ausgeblendet**. Siehe [Was Mitglieder in B1.church sehen](giving-statements.md#what-members-see-in-b1church).
- **Steuerjahr beginnt im** -- der erste Monat Ihres Bescheinigungsjahres; **Januar**, sofern Ihr Steuerjahr nicht abweicht. Siehe [Monat des Beginns des Bescheinigungsjahres](giving-statements.md#statement-year-start-month).
- **Steuerhinweis** -- Ihr eigener Wortlaut anstelle des Satzes „keine Waren oder Dienstleistungen“. Siehe [Steuerhinweis](giving-statements.md#tax-disclaimer).
- **Hinweis zur Gabe** -- wird unten auf den Bescheinigungen gedruckt und auf den Spendenseiten der Mitglieder angezeigt, etwa Ihre Erstattungsrichtlinie.

## Spendenschutz

**Spendenschutz** ist ein eigener Bereich in der Liste der Einstellungen, direkt unter **Spenden**. Der einzige Schalter, **Spenden auf Personendatensätzen ausblenden, bis angeklickt**, hält die Beträge vom Personendatensatz fern, bis jemand mit Zugriff auf Spenden auf **Spenden anzeigen** klickt. Die Übersichtszeile des Bereichs zeigt **Angezeigt** oder **Bis zum Klicken ausgeblendet**. Die Schritt-für-Schritt-Anleitung finden Sie unter [Spendenschutz](../settings/church-settings.md#giving-privacy), und wie die Karte in beiden Fällen aussieht, erfahren Sie unter [Spenden im Personendatensatz](person-giving.md).

## Verwandte Artikel

- [Einrichtung der Online-Spenden](online-giving-setup.md) -- Schritt-für-Schritt-Verbindung mit dem Anbieter
- [Spendenbescheinigungen](giving-statements.md) -- die Bescheinigungseinstellungen im Detail
- [Unterstützung mehrerer Währungen](multi-currency.md) -- wie die Währungseinstellung Summen beeinflusst
- [Kircheneinstellungen](../settings/church-settings.md) -- der Rest der Seite Einstellungen
