---
title: "Kostenpflichtige Anmeldungen"
description: "Richten Sie in B1 Admin kostenpflichtige Veranstaltungsanmeldungen ein: Teilnehmerarten mit Preisen, Anzahlungen, Zusatzleistungen, Rabattcodes, Später bezahlen, Wartelisten sowie das Erfassen von Zahlungen und Rückerstattungen."
---

# Kostenpflichtige Anmeldungen

<div class="article-intro">

Die Anmeldung zu Veranstaltungen kann über eine einfache Personenzahl hinausgehen. Sie können kostenpflichtige Teilnehmerarten festlegen (etwa Erwachsene und Kinder) – optional mit Anzahlungen und Altersbereichen –, optionale Zusatzleistungen mit eigenen Preisen und Mengen anbieten, Rabattcodes erstellen und die Zahlung bei der Anmeldung über den bestehenden Zahlungsanbieter Ihrer Kirche einziehen. Mitglieder können, wenn Sie es erlauben, später bar oder per Scheck bezahlen, und Mitarbeitende können diese Zahlungen über die Teilnehmerliste erfassen und Rückerstattungen auslösen. Ist ein Ereignis ausgebucht, hält eine optionale Warteliste interessierte Mitglieder in der Reihenfolge und rückt sie automatisch nach, sobald Plätze frei werden.

</div>

## Schulungsvideo {#training-video}

<YouTube id="eGSZv24Dlzk" title="Veranstaltungsanmeldung und kostenpflichtige Ereignisse in B1" next="Eine Gemeindewebsite in B1 starten" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Aktivieren Sie zuerst die Anmeldung für das Ereignis – siehe [Kalender erstellen](./creating-calendars.md#enabling-event-registration)
- Um Zahlungen online einzuziehen, muss Ihre Kirche [Online-Spenden eingerichtet haben](../donations/online-giving-setup.md) (Stripe, PayPal oder Kingdom Funding). Kostenlose Ereignisse benötigen keine Spendeneinrichtung. Ohne Online-Spenden funktionieren kostenpflichtige Anmeldungen trotzdem, die Personen zahlen dann aber direkt an die Kirche – siehe [Kirchen ohne Online-Spenden](#churches-without-online-giving).
- Sie benötigen die Berechtigung **Inhalte bearbeiten**, um die Seiten Anmeldungen zu öffnen, **Anmeldungen anzeigen**, um die Teilnehmerliste zu sehen, und **Anmeldungen bearbeiten**, um Teilnehmerarten, Auswahlmöglichkeiten und Rabattcodes zu speichern, Teilnehmende hinzuzufügen, Zahlungen und Rückerstattungen zu erfassen, Saldoerinnerungen zu senden sowie Anmeldungen nachrücken, stornieren, wiederherstellen oder löschen zu lassen. Alle drei finden Sie im Bereich **Inhalte** von [Rollen & Berechtigungen](../settings/roles-permissions.md).

</div>

## Die Anmeldeeinstellungen öffnen {#opening-registration-settings}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), wählen Sie **Kalender > Anmeldungen** und klicken Sie auf Ihr Ereignis (oder klicken Sie im Kalender auf das Ereignis und wählen Sie **Anmeldungen verwalten**).
2. Klicken Sie auf **Einstellungen bearbeiten**. Die Karte **Anmeldeeinstellungen** zeigt die Grundlagen – **Anmeldung aktivieren**, **Kapazität**, **Warteliste aktivieren**, **Mitglieder können ihre eigene Anmeldung stornieren**, **Später bezahlen erlauben (bar oder Scheck)**, **Anmeldung öffnet/schließt**, **Schlagwörter**, **Anmeldefragen** und **Bestätigungsnachricht** – mit der Schaltfläche **Einstellungen speichern**.
3. Unterhalb der Grundlagen gibt es drei aufklappbare Abschnitte: **Teilnehmerarten**, **Auswahlmöglichkeiten** und **Rabattcodes**. Jeder hat eine eigene Schaltfläche **Speichern**, getrennt von **Einstellungen speichern**; B1 warnt Sie, wenn Sie die Seite mit ungespeicherten Änderungen darin verlassen wollen. Klicken Sie auf **Zurück zu den Anmeldungen**, um zur Teilnehmerliste zurückzukehren.

## Setup von einem anderen Ereignis kopieren {#copying-setup-from-another-event}

Wenn Sie dieselbe Art von Ereignis erneut durchführen (eine jährliche Freizeit oder VBS jeden Sommer), kopieren Sie dessen Einrichtung, statt jeden Preis neu einzugeben.

1. Öffnen Sie die Anmeldeseite des neuen Ereignisses und klicken Sie auf **Einstellungen bearbeiten**.
2. Klicken Sie oben auf der Karte **Anmeldeeinstellungen** auf **Setup von einem anderen Ereignis kopieren**. Die Schaltfläche ist ausgegraut, solange Sie ungespeicherte Änderungen haben; speichern oder verwerfen Sie diese zuerst.
3. Wählen Sie unter **Kopieren von** das Ereignis aus. Die Liste zeigt jedes andere Ereignis mit aktivierter Anmeldung, das neueste zuerst, jeweils mit Datum. Gibt es keines, sagt der Dialog „Bei keinem anderen Ereignis ist die Anmeldung aktiviert.“
4. Klicken Sie auf **Setup kopieren**. Eine Meldung bestätigt „Setup kopiert von“ dem gewählten Ereignis, und die drei Abschnitte laden mit den kopierten Zeilen neu.

Die Kopie übernimmt die Einstellungen **Kapazität**, **Warteliste aktivieren**, **Schlagwörter** und **Anmeldefragen** sowie jede Teilnehmerart (mit Preis, Anzahlung, Kapazität und Altersbereich), jede Auswahlmöglichkeit und jeden Rabattcode. Anmeldungen werden nie kopiert. Hat dieses Ereignis bereits eine Teilnehmerart oder Auswahlmöglichkeit mit demselben Namen oder einen Rabattcode mit demselben Code, bleibt der vorhandene unverändert. Die Öffnungs- und Schließzeiten der Anmeldung, die Schalter für Später bezahlen und Selbststornierung sowie die Bestätigungsnachricht werden nicht kopiert; prüfen Sie diese also, bevor Sie die Anmeldung öffnen.

## Zahlungs- und Stornierungsoptionen {#payment-and-cancellation-options}

Diese Einstellungen in der Karte **Anmeldeeinstellungen** steuern, wie Mitglieder bezahlen, ob sie online stornieren können und was in ihrer Bestätigungs-E-Mail steht. Klicken Sie nach dem Ändern auf **Einstellungen speichern**.

- **Mitglieder können ihre eigene Anmeldung stornieren** -- Standardmäßig aktiviert. Schalten Sie es aus, erscheint der Link **Anmeldung stornieren** nicht mehr auf der Seite [Meine Anmeldungen](../../b1-church/events/my-registrations.md) des Mitglieds, sodass es sich an die Kirche wenden muss. Mitarbeitende können weiterhin jede Anmeldung über die Teilnehmerliste stornieren.
- **Später bezahlen erlauben (bar oder Scheck)** -- Standardmäßig deaktiviert. Ist es aktiviert, bietet der Zahlungsschritt eines kostenpflichtigen Ereignisses unter dem Kartenformular die Schaltfläche **Anmelden und später bezahlen** an, mit dem Hinweis „Oder jetzt anmelden und bar oder per Scheck bei der Veranstaltung bezahlen.“ Die Anmeldung wird als **ausstehend** mit dem vollen Betrag als offenem Saldo gespeichert. Kirchen ohne Online-Spenden erlauben das Später-Bezahlen immer (siehe [Kirchen ohne Online-Spenden](#churches-without-online-giving)).
- **Bestätigungsnachricht** -- Optionaler Klartext (bis zu 2.000 Zeichen), der der Bestätigungs-E-Mail der Anmeldung hinzugefügt wird, etwa eine Wegbeschreibung, was mitzubringen ist oder ein Link zu einem Treffen. Zeilenumbrüche bleiben erhalten. Personen, die auf die Warteliste kommen, erhalten die Nachricht nicht, da sie noch keinen Platz haben. Leeren Sie das Feld, um den Versand zu beenden.

## Teilnehmerarten {#attendee-types}

Teilnehmerarten ermöglichen es, für unterschiedliche Teilnehmende unterschiedliche Preise zu verlangen – und jede Art einzeln zu begrenzen.

1. Klappen Sie den Abschnitt **Teilnehmerarten** auf und klicken Sie auf **Art hinzufügen**.
2. Geben Sie einen **Namen** ein (z. B. „Erwachsene“, „Kind“, „Schüler“).
3. Legen Sie einen **Preis** fest. Verwenden Sie 0 für eine kostenlose Art.
4. Legen Sie optional eine **Anzahlung** fest, um bei der Anmeldung weniger als den vollen Preis zu berechnen (siehe [Anzahlungen](#deposits)).
5. Legen Sie optional eine **Kapazität** nur für diese Art fest (z. B. nur 20 Plätze für Kinder). Leer lassen für keine Begrenzung pro Art.
6. Legen Sie optional einen **Mindestalter** und ein **Höchstalter** fest. Die Altersangaben gelten in Jahren und sind inklusive: Eine Art „Kind“ mit 0 bis 12 Jahren umfasst also 12-Jährige. Wenn ein Mitglied ein Haushaltsmitglied auswählt, dessen Geburtsdatum in den Altersbereich einer Art passt, wählt die Anmeldeseite diese Art für die Person aus. Sie können trotzdem eine andere Art wählen.
7. Legen Sie optional unter **Sortierung** die Reihenfolge fest, in der die Arten aufgelistet werden.
8. Klicken Sie auf **Speichern**.

Um eine gespeicherte Art zu entfernen, klicken Sie auf ihr Löschsymbol und bestätigen Sie „Diesen Eintrag entfernen? Dies kann nicht rückgängig gemacht werden.“; sie wird sofort entfernt. Auswahlmöglichkeiten und Rabattcodes werden auf die gleiche Weise entfernt. Zum Speichern von Teilnehmerarten, Auswahlmöglichkeiten und Rabattcodes benötigen Sie die Berechtigung **Anmeldungen bearbeiten**.

Bei der Anmeldung wählt jede teilnehmende Person eine Art aus; ausverkaufte Arten werden als **Ausverkauft** angezeigt und können nicht gewählt werden. Die Teilnehmerliste zeigt die Art jeder teilnehmenden Person und die laufenden Zähler pro Art.

### Anzahlungen {#deposits}

Eine Anzahlung ermöglicht es Personen, sich einen Platz für einen Teil des Preises zu sichern und den Rest später zu bezahlen. Tragen Sie sie im Feld **Anzahlung** der Art ein. Sie muss größer als 0 und höchstens so hoch wie der Preis sein; B1 zeigt „Mehr als 0, bis zum Preis“ an und speichert eine Art mit ungültiger Anzahlung nicht.

Bezahlt jemand bei der Anmeldung online, wird für jede teilnehmende Person dieser Art die Anzahlung statt des vollen Preises berechnet. Auswahlmöglichkeiten werden weiterhin vollständig berechnet, und der berechnete Betrag ist nie höher als die Summe nach einem etwaigen Rabattcode. Der Zahlungsschritt zeigt unter der Gesamtsumme **Heute fällig** und **Restbetrag später** an, damit Anmeldende wissen, was sie schulden. Der Rest bleibt als offener Saldo auf der Anmeldung; das Mitglied kann ihn über [Meine Anmeldungen](../../b1-church/events/my-registrations.md) mit **Zahlung abschließen** begleichen, oder Sie erfassen ihn, wenn die Person persönlich bezahlt (siehe [Zahlungen und Rückerstattungen erfassen](#recording-payments-and-refunds)).

Entspricht die Anzahlung dem Preis, wird der volle Preis berechnet. Wählt die anmeldende Person **Anmelden und später bezahlen**, wird bei der Anmeldung nichts berechnet, und der volle Betrag ist fällig.

## Auswahlmöglichkeiten {#selections}

Auswahlmöglichkeiten sind optionale, kostenpflichtige Zusatzleistungen – T-Shirts, Verpflegungspakete, Aufwertungen für Aktivitäten.

1. Klappen Sie den Abschnitt **Auswahlmöglichkeiten** auf und klicken Sie auf **Auswahl hinzufügen**.
2. Geben Sie einen **Namen**, optional eine **Beschreibung** und einen **Preis** ein (0 wird als „Kostenlos“ angezeigt).
3. Legen Sie optional eine **Kapazität** (Gesamtzahl verfügbar über alle Anmeldungen) und eine **Höchstmenge** (die meisten Stück, die eine Anmeldung bestellen kann) fest.
4. Klicken Sie auf **Speichern**.

Anmeldende wählen die Mengen bei der Anmeldung, und die Summen werden auf die Kapazität angerechnet, sodass Sie nie mehr verkaufen, als vorhanden ist.

## Rabattcodes {#discount-codes}

1. Klappen Sie den Abschnitt **Rabattcodes** auf und klicken Sie auf **Rabattcode hinzufügen**.
2. Geben Sie den **Code** ein, den Anmeldende eingeben werden.
3. Wählen Sie den **Typ** – **Prozent** oder **Betrag** – und dessen **Wert**.
4. Schränken Sie den Code optional ein mit einem **Startdatum** / **Enddatum**, einer **Mindestanzahl Mitglieder** (Mindestzahl der Teilnehmenden auf der Anmeldung) und **Maximale Verwendungen**.
5. Klicken Sie auf **Speichern**.

Jeder Code zeigt einen Zähler **Verwendungen**, damit Sie sehen, wie oft er eingelöst wurde. Anmeldende erhalten sofortige Rückmeldung, wenn sie einen Code anwenden – einschließlich klarer Hinweise, wenn ein Code abgelaufen ist, noch nicht gültig ist oder mehr Teilnehmende erfordert.

## Warteliste {#waitlist}

Aktivieren Sie **Warteliste aktivieren** in der Karte Anmeldeeinstellungen. Wenn das Ereignis die Kapazität erreicht:

- Neue Anmeldende erhalten einen Platz auf der Warteliste statt einer Absage. Sie schließen dieselbe Anmeldung ab (die Zahlung entfällt, solange sie auf der Warteliste stehen).
- Wenn jemand absagt, rückt die älteste Anmeldung auf der Warteliste **automatisch nach** und erhält eine E-Mail, dass ein Platz frei geworden ist. Wenn sie noch einen Betrag schuldet, verlinkt die E-Mail auf [Meine Anmeldungen](../../b1-church/events/my-registrations.md) auf der B1-Seite Ihrer Kirche, wo sie die Zahlung abschließen kann.
- Sie können jemanden jederzeit manuell nachrücken lassen, mit der Aktion **Nachrücken** in einer Zeile auf der Warteliste – nützlich, nachdem Sie die Kapazität des Ereignisses erhöht haben.

:::info
Nachgerückte Anmeldungen bleiben *ausstehend*, bis ein offener Betrag bezahlt ist; mit der Zahlung (oder wenn nichts zu zahlen ist) werden sie bestätigt.
:::

## Die Teilnehmerliste {#the-registration-roster}

Dieser Abschnitt behandelt die finanzielle Seite der Teilnehmerliste. Die Listenseite, die Spalten der Teilnehmerliste, Filter, **Teilnehmende hinzufügen**, **CSV exportieren** sowie die Aktionen zum Stornieren, Wiederherstellen, Nachrücken und Löschen im Detail finden Sie unter [Anmeldungen verwalten](./managing-registrations.md).

Öffnen Sie ein Ereignis über die Seite Anmeldungen, um jede Anmeldung zu sehen. Der Kartentitel zeigt, wie viele Anmeldungen einen Platz gegen die Kapazität belegen (zum Beispiel *Anmeldungen (18 / 20)*). Nur ausstehende und bestätigte Anmeldungen zählen; sind Personen auf der Warteliste, ergänzt der Titel die Anzahl (zum Beispiel *· 3 auf der Warteliste*), und dieselbe Anzahl erscheint unter dem Auslastungsbalken. Die größere Zahl über dem Auslastungsbalken zählt **Personen** statt Anmeldungen – alle auf jeder ausstehenden oder bestätigten Anmeldung –, sodass eine Familie mit vier Personen als vier zählt. Die Kapazitätsgrenze selbst zählt weiterhin Anmeldungen. Die Tabelle zeigt **Name**, **Mitglieder**, **Art** (die Art jeder teilnehmenden Person), **Bezahlt / Gesamt** (mit einem Hinweis, wenn noch ein Betrag offen ist), **Status** und **Datum**, dazu oberhalb der Tabelle die Zähler pro Art.

- Klicken Sie in einer Zeile auf das Symbol für Details, um den Dialog **Anmeldedetails** zu öffnen – Mitglieder mit ihren Arten, Auswahlmöglichkeiten mit Mengen und Preisen, Bezahlt/Offen, eine Tabelle **Zahlungen** mit jeder Zahlung und Rückerstattung (**Betrag**, **Zahlungsart**, **Art**, **Datum**) sowie die Antworten der anmeldenden Person, wenn das Ereignis Fragen hat. Rückerstattungen werden als negative Beträge angezeigt, und „Keine Zahlungen erfasst.“ erscheint, bis eine vorhanden ist.
- **CSV exportieren** lädt die Teilnehmerliste herunter, mit Spalten für Mitglieder, Teilnehmerarten, Auswahlmöglichkeiten, Bezahlt/Gesamt/Offen, Status und eine Spalte pro Anmeldefrage. Sind Filter aktiviert, werden nur die sichtbaren Anmeldungen exportiert.
- **Teilnehmende hinzufügen** erfasst eine Anmeldung, die offline oder telefonisch erfolgt ist, für jede Person in Ihrer Kirche. Wählen Sie die Person und bei einem kostenpflichtigen Ereignis ihre Teilnehmerart. Ihr Konto wird nicht belastet: Eine kostenpflichtige Anmeldung wird als **ausstehend** mit dem vollen Betrag als offener Saldo gespeichert. Hat Ihre Kirche Online-Spenden, kann die Person den Betrag über [Meine Anmeldungen](../../b1-church/events/my-registrations.md) bezahlen; andernfalls ziehen Sie ihn persönlich ein und [erfassen die Zahlung](#recording-payments-and-refunds). Zum Hinzufügen von Teilnehmenden benötigen Sie die Berechtigung **Anmeldungen bearbeiten**. Eine Person, die bereits auf einer anderen aktiven Anmeldung für das Ereignis steht, kann nicht erneut hinzugefügt werden.
- **Saldoerinnerung senden** erscheint, wenn jemand Geld schuldet (siehe [Saldoerinnerungen senden](#sending-balance-reminders)).

### Die Teilnehmerliste filtern

Filter-Chips oberhalb der Tabelle engen die Liste ein. Klicken Sie auf einen Chip, um ihn einzuschalten, und erneut, um ihn auszuschalten; Sie können sie kombinieren.

- **Bestätigt**, **Ausstehend**, **Auf der Warteliste** und **Storniert** – Zeigt einen Status. Ein Chip erscheint nur, wenn mindestens eine Anmeldung diesen Status hat.
- Ein Chip pro Teilnehmerart – Wird angezeigt, wenn das Ereignis mehr als eine Art hat. Zeigt Anmeldungen mit mindestens einer teilnehmenden Person dieser Art.
- **Offener Saldo** – Zeigt Anmeldungen, die noch Geld schulden.
- **Nur unbeantwortete Fragen** – Wird angezeigt, wenn das Ereignis Anmeldefragen hat. Zeigt Anmeldungen ohne Antworten.

Passt nichts, lautet die Meldung der Teilnehmerliste „Keine Anmeldungen entsprechen diesen Filtern.“

### Eine Anmeldung bearbeiten {#editing-a-registration}

1. Klicken Sie auf das Symbol für Details in der Zeile, um **Anmeldedetails** zu öffnen, und klicken Sie dann auf **Bearbeiten**. (Stornierte Anmeldungen können nicht bearbeitet werden.)
2. Ändern Sie Vorname, Nachname oder **Art** jeder Person (jede Art zeigt ihren Preis; **Keine Art** wird ebenfalls angeboten). Klicken Sie auf das Entfernen-Symbol, um jemanden zu entfernen, oder auf **Person hinzufügen** und suchen Sie eine Person in Ihrer Kirche, um sie hinzuzufügen – Personen, die schon auf der Anmeldung stehen, werden in der Suche nicht angezeigt. Jede Person braucht einen Vor- und Nachnamen.
3. Hat das Ereignis Auswahlmöglichkeiten, ändern Sie die **Menge** jeder Auswahl, bis zur **Höchstmenge** der Auswahl.
4. Klicken Sie auf **Speichern**.

Die Gesamtsumme wird beim Speichern neu berechnet, aber es wird nichts berechnet oder erstattet. Hinterlässt die neue Summe einen Saldo, kann das Mitglied ihn über Meine Anmeldungen bezahlen, oder Sie erfassen eine Zahlung. Liegt sie unter dem bereits Bezahlten, erfassen Sie eine Rückerstattung über die Differenz. Die Kapazität von Art und Auswahl gilt weiterhin; B1 teilt Ihnen mit, wenn eine gewählte Art oder Auswahl voll ist.

### Stornieren, Wiederherstellen und Löschen

Die Symbole am Ende jeder Zeile (fahren Sie mit der Maus darüber, um ihre Namen zu sehen) umfassen:

- **Anmeldung stornieren** – Markiert die Anmeldung nach Bestätigung als storniert. Die anmeldende Person erhält eine E-Mail über die Stornierung, ihr Platz wird frei und, wenn das Ereignis eine Warteliste hat, rückt die nächste Person automatisch nach. Zahlungen bleiben erfasst.
- **Wiederherstellen** – Wird bei einer stornierten Anmeldung statt Stornieren angezeigt. Sie wird wieder **ausstehend**, wenn sie noch Geld schuldet, oder **bestätigt**, wenn nicht. Die Wiederherstellung wird mit einer Meldung abgelehnt, wenn das Ereignis inzwischen voll ist, eine seiner Teilnehmerarten voll ist, der Rabattcode keine Verwendungen mehr hat oder die Person sich inzwischen auf einer anderen Anmeldung erneut angemeldet hat.
- **Löschen** – Entfernt die Anmeldung nach Bestätigung dauerhaft. Eine Anmeldung mit Zahlungen kann nicht gelöscht werden: B1 zeigt „Diese Anmeldung hat Zahlungen, daher kann sie nicht gelöscht werden. Stornieren Sie sie stattdessen, um die Zahlungsbelege zu behalten.“

## Zahlungen und Rückerstattungen erfassen {#recording-payments-and-refunds}

Wenn jemand bar oder per Scheck bezahlt oder Sie Geld zurückgeben müssen, erfassen Sie es im Dialog **Anmeldedetails**, damit die Teilnehmerliste und der Saldo des Mitglieds korrekt bleiben. Sie benötigen die Berechtigung **Anmeldungen bearbeiten**, um diese Schaltflächen zu sehen.

### Eine Bar- oder Scheckzahlung erfassen

1. Klicken Sie in der Teilnehmerliste auf das Symbol für Details der Zeile, um **Anmeldedetails** zu öffnen.
2. Klicken Sie auf **Zahlung erfassen**. Die Schaltfläche erscheint nur, wenn die Anmeldung einen offenen Saldo hat und nicht storniert oder auf der Warteliste ist.
3. Geben Sie den **Betrag** ein. Er beginnt mit dem vollen offenen Saldo und kann nicht höher als der offene Saldo sein.
4. Wählen Sie die **Zahlungsart**: **Bar**, **Scheck** oder **Andere**. Bei einem Scheck können Sie die **Schecknummer** eingeben.
5. Klicken Sie auf **Zahlung erfassen**.

Die Zahlung erscheint in der Tabelle **Zahlungen**, und der Saldo sinkt. Eine **ausstehende** Anmeldung wird **bestätigt**, sobald sie vollständig bezahlt ist.

### Eine Online-Zahlung erstatten

Jede Online-Kartenzahlung in der Tabelle **Zahlungen** hat eine Schaltfläche **Erstatten**.

1. Klicken Sie bei der Zahlung auf **Erstatten**.
2. Geben Sie im Dialog **Zahlung erstatten** den **Betrag** ein. Sie können die gesamte Zahlung oder einen Teil erstatten, höchstens jedoch den noch nicht erstatteten Betrag.
3. Klicken Sie auf **Erstatten**.

Die Erstattung geht über Ihr Zahlungsgateway an die ursprüngliche Karte oder das ursprüngliche Bankkonto zurück und kann nicht rückgängig gemacht werden. Lehnt das Gateway sie ab, wird nichts erfasst, und B1 zeigt den Fehler an.

### Eine Bar- oder Scheckerstattung erfassen

Verwenden Sie **Erstattung erfassen**, wenn Sie Geld außerhalb Ihres Zahlungsgateways zurückgeben (zum Beispiel Bargeld an der Tür oder ein Scheck der Kirche).

1. Klicken Sie in **Anmeldedetails** auf **Erstattung erfassen**. Die Schaltfläche erscheint, sobald die Anmeldung einen bezahlten Betrag hat.
2. Geben Sie den **Betrag** ein (er beginnt leer; der Dialog zeigt **Höchstens** den bezahlten Betrag an), wählen Sie die **Zahlungsart** und geben Sie bei einem Scheck eine **Schecknummer** ein.
3. Klicken Sie auf **Erstattung erfassen**.

:::info
Eine Erstattung senkt den bezahlten Betrag. Senken Sie nicht zusätzlich die Gesamtsumme der Anmeldung, steigt der offene Saldo um den erstatteten Betrag. Erstattungen ändern nie den Status einer Anmeldung: Stornieren Sie die Anmeldung separat, wenn die Person nicht kommt.
:::

## Saldoerinnerungen senden {#sending-balance-reminders}

Wenn Anmeldende noch Geld schulden, erscheint oberhalb der Teilnehmerliste die Schaltfläche **Saldoerinnerung senden**.

1. Klicken Sie auf **Saldoerinnerung senden**.
2. Bestätigen Sie die Abfrage, die angibt, wie viele Anmeldende eine E-Mail erhalten.

Jede ausstehende oder bestätigte anmeldende Person mit offenem Saldo erhält eine E-Mail mit dem Ereignis, ihrer Gesamtsumme, dem bereits Bezahlten und dem offenen Saldo sowie einem Link, um über [Meine Anmeldungen](../../b1-church/events/my-registrations.md) zu bezahlen. Warteliste- und stornierte Anmeldungen werden übersprungen, und Personen ohne E-Mail-Adresse können nicht erreicht werden. Eine Meldung zeigt, wie viele Erinnerungen gesendet wurden. B1 speichert frühere Erinnerungen nicht, daher erreicht jeder Klick alle, die noch etwas schulden.

## So funktioniert die Zahlung {#how-payment-works}

Zahlungen laufen über dasselbe Zahlungsgateway, das Ihre Kirche bereits für Spenden nutzt – Kartendaten gehen direkt an den Anbieter und berühren nie die Server von B1. Preise werden immer auf dem Server aus Ihren konfigurierten Arten, Auswahlmöglichkeiten und Rabattcodes berechnet, sodass Anmeldende die Summe nicht manipulieren können. Angemeldete Mitglieder können mit einer gespeicherten Karte bezahlen. Gäste geben beim Bezahlvorgang eine Karte ein und müssen vor der Zahlung das Kontrollkästchen **Ich bin kein Roboter** aktivieren.

### Kirchen ohne Online-Spenden {#churches-without-online-giving}

Hat Ihre Kirche keinen Zahlungsanbieter eingerichtet, können kostenpflichtige Ereignisse trotzdem Anmeldungen annehmen. Der Zahlungsschritt teilt Anmeldenden mit, dass die Online-Zahlung nicht verfügbar ist und sie direkt an die Kirche zahlen können; die Schaltfläche **Anmelden und später bezahlen** speichert die Anmeldung. Sie wird als **ausstehend** mit dem vollen Betrag als offenem Saldo gespeichert und erscheint in der Teilnehmerliste mit einem Hinweis auf den offenen Saldo. Zahlt die Person, nutzen Sie im Dialog Anmeldedetails **Zahlung erfassen** (siehe [Zahlungen und Rückerstattungen erfassen](#recording-payments-and-refunds)); sobald der Saldo vollständig bezahlt ist, wird die Anmeldung bestätigt.

## Verwandte Artikel {#related-articles}

- [Kalender erstellen](./creating-calendars.md#enabling-event-registration) — Anmeldung und Grundeinstellungen aktivieren
- [Anmeldungen verwalten](./managing-registrations.md) — die Liste der Anmeldungen, Spalten der Teilnehmerliste, Filter, Exporte und Zeilenaktionen
- [Einrichtung der Online-Spenden](../donations/online-giving-setup.md) — das beim Bezahlen verwendete Zahlungsgateway konfigurieren
- [Für Veranstaltungen anmelden](../../b1-church/events/registering.md) — was Mitglieder sehen, wenn sie sich anmelden
- [Meine Anmeldungen](../../b1-church/events/my-registrations.md) — wie Mitglieder Salden bezahlen, Fragen beantworten sowie Anmeldungen bearbeiten oder stornieren
