---
title: "Kostenpflichtige Anmeldungen"
description: "Richten Sie kostenpflichtige Veranstaltungsanmeldungen in B1 Admin ein: Teilnehmertypen mit Preisen, Anzahlungen, Zusatzoptionen, Rabattcodes, Zahlung später, Wartelisten sowie die Erfassung von Zahlungen und Erstattungen."
---

# Kostenpflichtige Anmeldungen

<div class="article-intro">

Veranstaltungsanmeldungen können über eine einfache Teilnehmerzahl hinausgehen. Sie können Teilnehmertypen mit Preisen definieren (etwa Erwachsene und Kinder) mit optionalen Anzahlungen und Altersbereichen, optionale Zusatzoptionen mit eigenen Preisen und Mengen anbieten, Rabattcodes anlegen und die Zahlung bei der Anmeldung über den bestehenden Spendenanbieter Ihrer Gemeinde abwickeln. Mitglieder können, wenn Sie es erlauben, später bar oder per Scheck bezahlen; Mitarbeitende können diese Zahlungen über die Teilnehmerliste erfassen und Erstattungen ausstellen. Wenn eine Veranstaltung ausgebucht ist, hält eine optionale Warteliste interessierte Mitglieder auf dem Laufenden und rückt sie automatisch nach, sobald Plätze frei werden.

</div>

## Schulungsvideo

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Aktivieren Sie zuerst die Anmeldung für die Veranstaltung – siehe [Kalender erstellen](./creating-calendars.md#enabling-event-registration)
- Sie benötigen die Berechtigung **Edit Content**, um die Seiten für Anmeldungen zu öffnen, **View Registrations**, um die Teilnehmerliste einzusehen, und **Edit Registrations**, um Teilnehmertypen, Auswahlmöglichkeiten und Rabattcodes zu speichern, Teilnehmer hinzuzufügen, Zahlungen und Erstattungen zu erfassen, Saldoerinnerungen zu versenden sowie Anmeldungen hochzustufen, abzubrechen, wiederherzustellen oder zu löschen. Alle drei finden Sie im Bereich **Content** der [Rollen & Berechtigungen](../settings/roles-permissions.md).
- Um Zahlungen online anzunehmen, muss Ihre Gemeinde [Online-Spenden eingerichtet](../donations/online-giving-setup.md) haben (Stripe, PayPal oder Kingdom Funding). Kostenlose Veranstaltungen benötigen keine Einrichtung für Spenden. Ohne Online-Spenden funktionieren kostenpflichtige Anmeldungen trotzdem, Personen zahlen dann direkt an die Gemeinde – siehe [Gemeinden ohne Online-Spenden](#churches-without-online-giving).

</div>

## Anmeldeeinstellungen öffnen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links), wählen Sie **Calendars > Registrations** und klicken Sie auf Ihre Veranstaltung (oder klicken Sie auf die Veranstaltung in ihrem Kalender und wählen Sie **Manage Registrations**).
2. Klicken Sie auf **Edit settings**. Die Karte **Registration Settings** zeigt die Grundeinstellungen – **Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions** und **Confirmation Message** – mit einer Schaltfläche **Save Settings**.
3. Unterhalb der Grundeinstellungen finden Sie drei Akkordeons: **Attendee Types**, **Selections** und **Discount Codes**. Jedes hat eine eigene Schaltfläche **Save**, getrennt von **Save Settings**; B1 warnt Sie, wenn Sie die Seite mit ungespeicherten Änderungen verlassen wollen. Klicken Sie auf **Back to Registrations**, um zur Teilnehmerliste zurückzukehren.

## Einrichtung aus einer anderen Veranstaltung kopieren {#copying-setup-from-another-event}

Wenn Sie dieselbe Art von Veranstaltung erneut durchführen (eine jährliche Freizeit oder VBS jeden Sommer), kopieren Sie deren Einrichtung, statt jeden Preis neu einzugeben.

1. Öffnen Sie die Anmeldeseite der neuen Veranstaltung und klicken Sie auf **Edit settings**.
2. Klicken Sie oben auf der Karte **Registration Settings** auf **Copy setup from another event**. Die Schaltfläche ist ausgegraut, solange Sie ungespeicherte Änderungen haben; speichern oder verwerfen Sie diese zuerst.
3. Wählen Sie die Veranstaltung unter **Copy from**. Die Liste zeigt jede andere Veranstaltung mit aktivierter Anmeldung, die neueste zuerst, jeweils mit ihrem Datum. Gibt es keine, meldet der Dialog: „No other events have registration turned on.“
4. Klicken Sie auf **Copy Setup**. Eine Meldung bestätigt „Setup copied from“ mit der gewählten Veranstaltung, und die drei Akkordeons werden mit den kopierten Zeilen neu geladen.

Die Kopie übernimmt die Einstellungen **Capacity**, **Enable Waitlist**, **Tags** und **Registration Questions** sowie jeden Teilnehmertyp (mit Preis, Anzahlung, Kapazität und Altersbereich), jede Auswahlmöglichkeit und jeden Rabattcode. Anmeldungen werden nie kopiert. Hat diese Veranstaltung bereits einen Teilnehmertyp oder eine Auswahlmöglichkeit mit demselben Namen oder einen Rabattcode mit demselben Code, bleibt der vorhandene unverändert. Die Anmelde-Start- und -Endtermine, die Schalter für Zahlung später und Selbststornierung sowie die Bestätigungsnachricht werden nicht kopiert; prüfen Sie diese daher, bevor Sie die Anmeldung öffnen.

## Zahlungs- und Stornierungsoptionen {#payment-and-cancellation-options}

Diese Einstellungen in der Karte **Registration Settings** steuern, wie Mitglieder bezahlen, ob sie online stornieren können und was in ihrer Bestätigungs-E-Mail steht. Klicken Sie nach einer Änderung auf **Save Settings**.

- **Members can cancel their own registration** -- Standardmäßig aktiviert. Wenn Sie es deaktivieren, erscheint der Link **Cancel Registration** nicht mehr auf der Seite [Meine Anmeldungen](../../b1-church/events/my-registrations.md) des Mitglieds, und es muss die Gemeinde kontaktieren. Mitarbeitende können jede Anmeldung weiterhin über die Teilnehmerliste stornieren.
- **Allow pay later (cash or check)** -- Standardmäßig deaktiviert. Ist es aktiviert, bietet der Zahlungsschritt bei einer kostenpflichtigen Veranstaltung unterhalb des Kartenformulars die Schaltfläche **Register and Pay Later** an, mit dem Hinweis „Or register now and pay by cash or check at the event.“ Die Anmeldung wird als **pending** mit dem vollen Betrag als offenem Saldo gespeichert. Gemeinden ohne Online-Spenden erlauben die Zahlung später immer (siehe [Gemeinden ohne Online-Spenden](#churches-without-online-giving)).
- **Confirmation Message** -- Optionaler Klartext (bis zu 2.000 Zeichen), der der Bestätigungs-E-Mail zur Anmeldung hinzugefügt wird, etwa Wegbeschreibung, was mitzubringen ist oder ein Besprechungslink. Zeilenumbrüche bleiben erhalten. Personen, die auf die Warteliste kommen, erhalten die Nachricht nicht, da sie noch keinen Platz haben. Leeren Sie das Feld, um den Versand zu beenden.

## Teilnehmertypen {#attendee-types}

Teilnehmertypen ermöglichen es Ihnen, für verschiedene Arten von Teilnehmern unterschiedliche Preise zu verlangen – und jede Art separat zu begrenzen.

1. Klappen Sie das Akkordeon **Attendee Types** auf und klicken Sie auf **Add Type**.
2. Geben Sie einen **Name** ein (z. B. „Adult“, „Child“, „Student“).
3. Legen Sie einen **Price** fest. Verwenden Sie 0 für einen kostenlosen Typ.
4. Legen Sie optional eine **Deposit** fest, um bei der Anmeldung weniger als den vollen Preis zu verlangen (siehe [Anzahlungen](#deposits)).
5. Legen Sie optional eine **Capacity** nur für diesen Typ fest (z. B. nur 20 Plätze für Kinder). Lassen Sie das Feld leer, wenn es kein Limit für diesen Typ geben soll.
6. Legen Sie optional ein **Min age** und ein **Max age** fest. Die Angaben erfolgen in Jahren und sind inklusive: Ein Typ „Child“ mit 0 bis 12 Jahren umfasst also 12-Jährige. Wenn ein Mitglied ein Haushaltsmitglied einchecken lässt, dessen Geburtsdatum in den Altersbereich eines Typs passt, wählt die Anmeldeseite diesen Typ für die Person aus. Das Mitglied kann trotzdem einen anderen Typ wählen.
7. Legen Sie optional **Sort** fest, um die Reihenfolge der Typen in der Liste zu bestimmen.
8. Klicken Sie auf **Save**.

Um einen gespeicherten Typ zu entfernen, klicken Sie auf sein Löschsymbol und bestätigen Sie „Remove this item? This cannot be undone.“; er wird sofort entfernt. Auswahlmöglichkeiten und Rabattcodes werden auf dieselbe Weise entfernt. Zum Speichern von Teilnehmertypen, Auswahlmöglichkeiten und Rabattcodes benötigen Sie die Berechtigung **Edit Registrations**.

Bei der Anmeldung wählt jeder Teilnehmer einen Typ; ausverkaufte Typen werden als **Sold out** angezeigt und können nicht ausgewählt werden. Die Teilnehmerliste zeigt den Typ jedes Teilnehmers sowie die laufenden Zähler pro Typ.

### Anzahlungen {#deposits}

Eine Anzahlung ermöglicht es Personen, einen Platz gegen einen Teil des Preises zu reservieren und den Rest später zu bezahlen. Tragen Sie sie in das Feld **Deposit** des Typs ein. Sie muss größer als 0 und höchstens so hoch wie der Preis sein; B1 zeigt „More than 0, up to the price“ an und speichert keinen Typ mit einer ungültigen Anzahlung.

Zahlt jemand bei der Anmeldung online, wird für jeden Teilnehmer dieses Typs die Anzahlung statt des vollen Preises berechnet. Auswahlmöglichkeiten werden weiterhin vollständig berechnet, und der berechnete Betrag übersteigt nie die Summe nach einem Rabattcode. Der Zahlungsschritt zeigt unterhalb der Bestellsumme **Due today** und **Balance due later**, damit der Anmeldende weiß, was er schuldet. Der Rest bleibt als offener Saldo bei der Anmeldung bestehen; das Mitglied kann ihn über **Complete payment** auf der Seite [Meine Anmeldungen](../../b1-church/events/my-registrations.md) bezahlen, oder Sie können die Zahlung erfassen, wenn die Person persönlich bezahlt (siehe [Zahlungen und Erstattungen erfassen](#recording-payments-and-refunds)).

Entspricht die Anzahlung dem Preis, wird der volle Preis berechnet. Wählt der Anmeldende **Register and Pay Later**, wird bei der Anmeldung nichts berechnet und der volle Betrag ist fällig.

## Auswahlmöglichkeiten

Auswahlmöglichkeiten sind optionale, kostenpflichtige Zusatzoptionen – T-Shirts, Verpflegungspakete, Upgrades für Aktivitäten.

1. Klappen Sie das Akkordeon **Selections** auf und klicken Sie auf **Add Selection**.
2. Geben Sie einen **Name**, optional eine **Description** und einen **Price** ein (0 wird als „Free“ angezeigt).
3. Legen Sie optional eine **Capacity** (insgesamt verfügbar über alle Anmeldungen) und eine **Max Qty** (die höchste Menge, die eine Anmeldung bestellen kann) fest.
4. Klicken Sie auf **Save**.

Anmeldende wählen bei der Anmeldung die Mengen aus, und die Summen werden auf die Kapazität angerechnet, sodass Sie nie überbuchen.

## Rabattcodes

1. Klappen Sie das Akkordeon **Discount Codes** auf und klicken Sie auf **Add Discount Code**.
2. Geben Sie den **Code** ein, den die Anmeldenden eintippen.
3. Wählen Sie den **Type** – **Percent** oder **Amount** – und dessen **Value**.
4. Begrenzen Sie den Code optional über ein **Start Date** / **End Date**, eine **Min Members** (Mindestzahl der Teilnehmer in der Anmeldung) und **Max Uses**.
5. Klicken Sie auf **Save**.

Jeder Code zeigt einen Zähler **Uses**, damit Sie sehen, wie oft er eingelöst wurde. Anmeldende erhalten sofortiges Feedback, wenn sie einen Code anwenden – einschließlich klarer Meldungen, wenn ein Code abgelaufen ist, noch nicht begonnen hat oder mehr Teilnehmer erfordert.

## Warteliste {#waitlist}

Aktivieren Sie **Enable Waitlist** in der Karte Registration Settings. Hat die Veranstaltung nicht genug Platz für alle Personen auf einer neuen Anmeldung:

- Neue Anmeldende erhalten einen Wartelistenplatz statt einer Absage. Sie durchlaufen dieselbe Anmeldung (die Zahlung entfällt, solange sie auf der Warteliste stehen).
- Wenn jemand storniert, wird die am längsten wartende Anmeldung, die in die freien Plätze passt, **automatisch nachgerückt** und erhält eine E-Mail, dass ein Platz frei geworden ist. Schuldet die Person einen Betrag, verlinkt die E-Mail auf [Meine Anmeldungen](../../b1-church/events/my-registrations.md) auf der B1-Website Ihrer Gemeinde, wo sie die Zahlung abschließen kann.
- Sie können jemanden jederzeit manuell nachrücken lassen, indem Sie in einer Zeile der Warteliste die Aktion **Promote** wählen – nützlich, nachdem Sie die Kapazität der Veranstaltung erhöht haben.

:::info
Nachgerückte Anmeldungen bleiben *pending*, bis der Saldo bezahlt ist; mit der Zahlung (oder wenn nichts zu zahlen ist) werden sie bestätigt.
:::

## Die Teilnehmerliste {#the-registration-roster}

Dieser Abschnitt behandelt die finanzielle Seite der Teilnehmerliste. Für die Listenseite, die Spalten der Teilnehmerliste, Filter, **Add Attendee**, **Export CSV** sowie die Aktionen Stornieren, Wiederherstellen, Nachrücken und Löschen im Detail siehe [Anmeldungen verwalten](./managing-registrations.md).

Öffnen Sie eine Veranstaltung auf der Seite Registrations, um jede Anmeldung zu sehen. Der Kartentitel zeigt, wie viele Anmeldungen einen Platz belegen (zum Beispiel *Registrations (18)*). Nur ausstehende und bestätigte Anmeldungen zählen; sind Personen auf der Warteliste, ergänzt der Titel die Anzahl (zum Beispiel *· 3 waitlisted*), und dieselbe Anzahl erscheint unter der Kapazitätsanzeige. Die größere Zahl über der Kapazitätsanzeige zählt **Personen** – alle Personen auf jeder ausstehenden oder bestätigten Anmeldung –, sodass eine vierköpfige Familie als vier zählt. Die Kapazität begrenzt Personen, daher ist dies die Zahl, die Sie damit vergleichen. Die Tabelle zeigt **Name**, **Members**, **Type** (den Typ jedes Teilnehmers), **Paid / Total** (mit einer Saldowarnung, solange noch Geld offen ist), **Status** und **Date** sowie Zähler-Chips pro Typ über der Tabelle.

- Klicken Sie auf das Detailsymbol einer Zeile, um den Dialog **Registration Details** zu öffnen – Mitglieder mit ihren Typen, Auswahlmöglichkeiten mit Mengen und Preisen, bezahlt/Saldo, eine Tabelle **Payments** mit jeder Zahlung und Erstattung (**Amount**, **Method**, **Kind**, **Date**) und die Antworten des Anmeldenden, wenn die Veranstaltung Fragen hat. Erstattungen werden als negative Beträge angezeigt, und „No payments recorded.“ erscheint, solange keine Zahlung vorhanden ist.
- **Export CSV** lädt die Teilnehmerliste mit Spalten für Mitglieder, Teilnehmertypen, Auswahlmöglichkeiten, bezahlt/gesamt/Saldo, Status und einer Spalte pro Anmeldefrage herunter. Sind Filter aktiv, werden nur die für Sie sichtbaren Anmeldungen exportiert.
- **Add Attendee** erfasst eine Anmeldung, die offline oder telefonisch erfolgt, für jede Person in Ihrer Gemeinde. Wählen Sie die Person und bei einer kostenpflichtigen Veranstaltung ihren Teilnehmertyp. Ihre Karte wird nicht belastet: Eine kostenpflichtige Anmeldung wird als **pending** mit dem vollen Betrag als offenem Saldo gespeichert. Hat Ihre Gemeinde Online-Spenden, kann die Person den Betrag über [Meine Anmeldungen](../../b1-church/events/my-registrations.md) bezahlen; andernfalls kassieren Sie persönlich und [erfassen die Zahlung](#recording-payments-and-refunds). Zum Hinzufügen von Teilnehmern benötigen Sie die Berechtigung **Edit Registrations**. Eine Person, die bereits auf einer anderen aktiven Anmeldung für die Veranstaltung steht, kann nicht erneut hinzugefügt werden.
- **Send Balance Reminder** erscheint, sobald jemand Geld schuldet (siehe [Saldoerinnerungen versenden](#sending-balance-reminders)).

### Die Teilnehmerliste filtern

Filter-Chips über der Tabelle grenzen die Liste ein. Klicken Sie auf einen Chip, um ihn zu aktivieren, und erneut, um ihn zu deaktivieren; Sie können sie kombinieren.

- **Confirmed**, **Pending**, **Waitlisted** und **Cancelled** -- Zeigt einen Status an. Ein Chip erscheint nur, wenn mindestens eine Anmeldung diesen Status hat.
- Ein Chip pro Teilnehmertyp -- wird angezeigt, wenn die Veranstaltung mehr als einen Typ hat. Zeigt Anmeldungen mit mindestens einem Teilnehmer dieses Typs.
- **Balance due** -- Zeigt Anmeldungen, die noch Geld schulden.
- **Unanswered questions only** -- wird angezeigt, wenn die Veranstaltung Anmeldefragen hat. Zeigt Anmeldungen ohne Antworten.

Passt nichts, zeigt die Liste „No registrations match these filters.“

### Eine Anmeldung bearbeiten {#editing-a-registration}

1. Klicken Sie auf das Detailsymbol der Zeile, um **Registration Details** zu öffnen, und klicken Sie dann auf **Edit**. (Stornierte Anmeldungen können nicht bearbeitet werden.)
2. Ändern Sie Vorname, Nachname oder den **Type** jeder Person (jeder Typ zeigt seinen Preis; **No type** wird ebenfalls angeboten). Klicken Sie auf das Entfernen-Symbol, um jemanden zu entfernen, oder auf **Add Person** und suchen Sie eine Person Ihrer Gemeinde, um sie hinzuzufügen – Personen, die bereits auf der Anmeldung stehen, sind aus der Suche ausgeschlossen. Jede Person braucht Vor- und Nachnamen.
3. Hat die Veranstaltung Auswahlmöglichkeiten, ändern Sie die **Qty** jeder einzelnen, bis zur **Max Qty** der Auswahlmöglichkeit.
4. Klicken Sie auf **Save**.

Die Summe wird beim Speichern neu berechnet, aber es wird nichts berechnet oder erstattet. Ergibt die neue Summe einen offenen Saldo, kann das Mitglied ihn über Meine Anmeldungen bezahlen, oder Sie erfassen eine Zahlung. Liegt sie unter dem bereits Bezahlten, erfassen Sie eine Erstattung für die Differenz. Kapazitätsgrenzen für Typen und Auswahlmöglichkeiten gelten weiterhin, daher teilt B1 Ihnen mit, wenn ein gewählter Typ oder eine Auswahlmöglichkeit voll ist.

### Stornieren, Wiederherstellen und Löschen

Die Symbole am Ende jeder Zeile (fahren Sie mit der Maus darüber, um ihre Namen zu sehen) umfassen:

- **Cancel Registration** -- Markiert die Anmeldung nach Ihrer Bestätigung als storniert. Der Anmeldende erhält eine E-Mail über die Stornierung, sein Platz wird freigegeben und, falls die Veranstaltung eine Warteliste hat, rückt automatisch die nächste Person nach. Zahlungen bleiben erfasst.
- **Restore** -- Erscheint anstelle von Cancel bei einer stornierten Anmeldung. Sie wird wieder **Pending**, wenn noch ein Betrag offen ist, oder **Confirmed**, wenn nicht. Die Wiederherstellung wird mit einer Meldung abgelehnt, wenn die Veranstaltung inzwischen voll ist, einer ihrer Teilnehmertypen voll ist, der Rabattcode keine Verwendungen mehr hat oder die Person sich inzwischen auf einer anderen Anmeldung erneut angemeldet hat.
- **Delete** -- Entfernt die Anmeldung nach Bestätigung endgültig. Eine Anmeldung mit Zahlungen kann nicht gelöscht werden: B1 zeigt „This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records.“

## Zahlungen und Erstattungen erfassen {#recording-payments-and-refunds}

Wenn jemand bar oder per Scheck zahlt oder Sie Geld zurückgeben müssen, erfassen Sie dies im Dialog **Registration Details**, damit die Teilnehmerliste und der Saldo des Mitglieds korrekt bleiben. Um diese Schaltflächen zu sehen, benötigen Sie die Berechtigung **Edit Registrations**.

### Eine Bar- oder Scheckzahlung erfassen

1. Klicken Sie in der Teilnehmerliste auf das Detailsymbol der Zeile, um **Registration Details** zu öffnen.
2. Klicken Sie auf **Record Payment**. Die Schaltfläche erscheint nur, wenn die Anmeldung einen offenen Saldo hat und weder storniert noch auf der Warteliste ist.
3. Geben Sie den **Amount** ein. Er beginnt mit dem vollen offenen Saldo und darf nicht höher als der offene Saldo sein.
4. Wählen Sie die **Method**: **Cash**, **Check** oder **Other**. Bei einem Scheck können Sie die **Check Number** eingeben.
5. Klicken Sie auf **Record Payment**.

Die Zahlung erscheint in der Tabelle **Payments**, und der Saldo sinkt. Eine **pending**-Anmeldung wird **confirmed**, sobald sie vollständig bezahlt ist.

### Eine Online-Zahlung erstatten

Jede Online-Kartenzahlung in der Tabelle **Payments** hat eine Schaltfläche **Refund**.

1. Klicken Sie bei der Zahlung auf **Refund**.
2. Geben Sie im Dialog **Refund Payment** den **Amount** ein. Sie können die Zahlung ganz oder teilweise erstatten, höchstens jedoch bis zum noch nicht erstatteten Betrag.
3. Klicken Sie auf **Refund**.

Die Erstattung geht über Ihren Zahlungsdienstleister zurück auf die ursprüngliche Karte oder das Bankkonto und kann nicht rückgängig gemacht werden. Lehnt der Zahlungsdienstleister sie ab, wird nichts erfasst und B1 zeigt den Fehler an.

### Eine Bar- oder Scheck-Erstattung erfassen

Verwenden Sie **Record Refund**, wenn Sie Geld außerhalb Ihres Zahlungsdienstleisters zurückgeben (zum Beispiel Bargeld an der Tür oder ein Scheck der Gemeinde).

1. Klicken Sie im Dialog **Registration Details** auf **Record Refund**. Die Schaltfläche erscheint, sobald die Anmeldung einen bezahlten Betrag hat.
2. Geben Sie den **Amount** ein (das Feld ist zu Beginn leer; der Dialog zeigt **Up to** den bezahlten Betrag), wählen Sie die **Method** und geben Sie bei einem Scheck eine **Check Number** ein.
3. Klicken Sie auf **Record Refund**.

:::info
Eine Erstattung senkt den bezahlten Betrag. Senken Sie nicht zugleich die Gesamtsumme der Anmeldung, steigt der offene Saldo um den erstatteten Betrag. Erstattungen ändern nie den Status einer Anmeldung: Stornieren Sie die Anmeldung separat, wenn die Person nicht kommt.
:::

## Saldoerinnerungen versenden {#sending-balance-reminders}

Wenn Anmeldende noch Geld schulden, erscheint oberhalb der Teilnehmerliste eine Schaltfläche **Send Balance Reminder**.

1. Klicken Sie auf **Send Balance Reminder**.
2. Bestätigen Sie die Abfrage, die angibt, wie viele Anmeldende eine E-Mail erhalten.

Jeder Anmeldende mit ausstehender oder bestätigter Anmeldung, der Geld schuldet, erhält eine E-Mail mit der Veranstaltung, seiner Gesamtsumme, dem bereits Bezahlten und dem offenen Saldo sowie einem Link, über den er über [Meine Anmeldungen](../../b1-church/events/my-registrations.md) bezahlen kann. Anmeldungen auf der Warteliste und stornierte Anmeldungen werden übersprungen, und Personen ohne E-Mail-Adresse können nicht erreicht werden. Eine Meldung zeigt, wie viele Erinnerungen versendet wurden. B1 speichert keine früheren Erinnerungen, daher erhält bei jedem Klick jeder, der noch etwas schuldet, eine E-Mail.

## So funktioniert die Zahlung

Zahlungen laufen über denselben Spendendienst, den Ihre Gemeinde bereits für Spenden nutzt – Kartendaten gehen direkt an den Anbieter und berühren nie die Server von B1. Preise werden immer auf dem Server aus Ihren eingerichteten Typen, Auswahlmöglichkeiten und Rabattcodes berechnet, sodass ein Anmeldender die Summe nicht manipulieren kann. Angemeldete Mitglieder können mit einer gespeicherten Karte bezahlen. Gäste geben beim Bezahlvorgang eine Karte ein und müssen vor der Zahlung das Kästchen **I'm not a robot** ankreuzen.

### Gemeinden ohne Online-Spenden {#churches-without-online-giving}

Hat Ihre Gemeinde keinen Spendenanbieter eingerichtet, können kostenpflichtige Veranstaltungen trotzdem Anmeldungen annehmen. Der Zahlungsschritt teilt den Anmeldenden mit, dass Online-Zahlung nicht verfügbar ist und sie direkt an die Gemeinde zahlen können; eine Schaltfläche **Register and Pay Later** speichert die Anmeldung. Sie wird als **pending** mit dem vollen Betrag als offenem Saldo gespeichert und erscheint mit einer Saldowarnung in der Teilnehmerliste. Wenn die Person zahlt, nutzen Sie **Record Payment** im Dialog Registration Details (siehe [Zahlungen und Erstattungen erfassen](#recording-payments-and-refunds)); sobald der Saldo vollständig bezahlt ist, wird die Anmeldung bestätigt.

## Verwandte Artikel

- [Kalender erstellen](./creating-calendars.md#enabling-event-registration) – Anmeldung aktivieren und die Grundeinstellungen
- [Anmeldungen verwalten](./managing-registrations.md) – die Liste der Anmeldungen, Spalten der Teilnehmerliste, Filter, Exporte und Zeilenaktionen
- [Online-Spenden einrichten](../donations/online-giving-setup.md) – den beim Bezahlvorgang genutzten Zahlungsdienst konfigurieren
- [Für Veranstaltungen anmelden](../../b1-church/events/registering.md) – was Mitglieder bei der Anmeldung sehen
- [Meine Anmeldungen](../../b1-church/events/my-registrations.md) – wie Mitglieder Salden bezahlen, Fragen beantworten sowie Anmeldungen bearbeiten oder stornieren
