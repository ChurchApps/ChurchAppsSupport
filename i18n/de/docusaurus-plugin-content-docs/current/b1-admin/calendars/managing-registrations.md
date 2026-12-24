---
title: "Anmeldungen verwalten"
description: "Verwenden Sie die Seiten Anmeldungen im B1 Admin, um Veranstaltungen mit Anmeldung zu finden, die Teilnehmerliste zu lesen, zu filtern, Teilnehmende hinzuzufügen, Antworten anzusehen, eine CSV zu exportieren, den Veranstaltungslink zu teilen und Anmeldungen abzubrechen, wiederherzustellen, nachrücken zu lassen oder zu löschen."
---

# Anmeldungen verwalten

<div class="article-intro">

Sobald die Anmeldung für eine Veranstaltung aktiviert ist, sind die Seiten **Anmeldungen** im B1 Admin der Ort, an dem Sie eingehende Anmeldungen verfolgen und die Teilnehmerliste pflegen. Die Listenseite zeigt jede Veranstaltung mit Anmeldung und ihren Füllstand; die eigene Seite einer Veranstaltung zeigt jede Anmeldung mit ihren Personen, Teilnehmertypen, Zahlungen und Status sowie die Aktionen, die Sie am Veranstaltungstag und in den Wochen davor brauchen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Aktivieren Sie die Anmeldung für mindestens eine Veranstaltung – siehe [Anmeldung für Veranstaltungen aktivieren](./creating-calendars.md#enabling-event-registration)
- Sie benötigen die Berechtigung **Anmeldungen anzeigen**, um die Seiten Anmeldungen zu öffnen und die Teilnehmerliste zu sehen. Um daran etwas zu ändern (Teilnehmende hinzufügen, abbrechen, wiederherstellen, nachrücken lassen, löschen, Zahlungen erfassen, Restzahlungserinnerungen senden oder Teilnehmertypen, Auswahlen und Rabattcodes bearbeiten), benötigen Sie außerdem **Anmeldungen bearbeiten**. **Inhalte bearbeiten** öffnet die Seiten ebenfalls und ermöglicht es Ihnen, die Anmeldeeinstellungen einer Veranstaltung zu ändern, zeigt die Teilnehmerliste aber nicht von selbst an. Alle drei finden Sie im Abschnitt **Inhalt** von [Rollen & Berechtigungen](../settings/roles-permissions.md). Eine Leitung der Gruppe der Veranstaltung kann die Teilnehmerliste ohne **Anmeldungen anzeigen** lesen.

</div>

## Die Liste der Anmeldungen

1. Öffnen Sie im B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Kalender** auf und klicken Sie auf **Anmeldungen** (oder rufen Sie **/registrations** auf).
2. Die Seite **Veranstaltungsanmeldungen** listet jede Veranstaltung mit aktivierter Anmeldung in einer Tabelle mit den Spalten **Veranstaltung**, **Datum**, **Anmeldungen** und **Schlagwörter** auf. Die Spalte **Anmeldungen** zeigt, wie viele Personen angemeldet sind, oder eine Leiste `people / capacity`, wenn die Veranstaltung eine **Kapazität** hat; die Leiste wird bei Erreichen oder Überschreiten der Kapazität rot.
3. Klicken Sie auf **Kommend** (Standard, das nächste zuerst) oder **Vergangen** (das neueste zuerst), um die Liste zu wechseln. Eine Veranstaltung wechselt zu **Vergangen**, sobald sie beendet ist; eine wiederkehrende Veranstaltung bleibt kommend, solange ein weiterer Termin bevorsteht. Die Zeile über der Tabelle zeigt, wie viele Veranstaltungen angezeigt werden.
4. Geben Sie in **Veranstaltungen suchen** einen Titel oder Schlagwort ein, um zu filtern, und klicken Sie auf **Zurücksetzen**, um den Filter zurückzusetzen.
5. Klicken Sie auf den Namen einer Veranstaltung, um deren Anmeldeseite zu öffnen.

Die Schaltfläche **Anmeldung aktivieren** oben (und der Link **Kalender** daneben) führt Sie zu Ihren Kalendern, denn die Anmeldung wird in der Veranstaltung selbst aktiviert: Klicken Sie im Kalender auf die Veranstaltung und wählen Sie **Anmeldungen verwalten**. Hat noch keine Veranstaltung eine Anmeldung, steht auf der Seite „Für noch keine Veranstaltung ist die Anmeldung aktiviert.“ mit derselben Verknüpfung.

## Die Anmeldeseite einer Veranstaltung

Die Seite der Veranstaltung (**/registrations/** gefolgt von der Veranstaltungs-ID) hat zwei Bereiche.

Die **linke Spalte** zeigt Titel und Datum der Veranstaltung sowie diese Bedienelemente:

- **Einstellungen bearbeiten** -- Öffnet die Karte **Anmeldeeinstellungen** anstelle der Teilnehmerliste. Hier schalten Sie die Anmeldung ein oder aus und legen Kapazität, Zeiträume, Fragen und Preise fest; siehe [Anmeldung für Veranstaltungen aktivieren](./creating-calendars.md#enabling-event-registration) und [Kostenpflichtige Anmeldungen](./paid-registrations.md). Klicken Sie auf **Anmeldungen** (oder den Rücklink), um zur Teilnehmerliste zurückzukehren.
- **Veranstaltungsanmeldungen** -- Führt zurück zur Listenseite.
- Eine Zählung **Personen angemeldet**: die anmeldende Person plus alle auf jeder ausstehenden oder bestätigten Anmeldung, sodass eine Familie mit vier Personen als vier zählt. Mit einer **Kapazität** lautet sie `people / capacity` mit einem Fortschrittsbalken, der bei Erreichen rot wird. Steht jemand auf der Warteliste, zeigt eine Zeile die Anzahl, zum Beispiel *3 auf der Warteliste*.
- Die **Schlagwörter** der Veranstaltung, sofern vorhanden.
- Der Bereich **Erinnerungen** der Veranstaltung, in dem Sie [Veranstaltungserinnerungen](./event-reminders.md) einrichten und senden können, ohne den Veranstaltungseditor zu öffnen.

Der **Hauptbereich** ist die Karte **Anmeldungen**. Ihr Titel zählt die **Anmeldungen**, zum Beispiel *Anmeldungen (18)*. Eine Anmeldung kann mehrere Personen umfassen, daher vergleichen Sie stattdessen die Zählung **Personen angemeldet** mit der Kapazität. Nur ausstehende und bestätigte Anmeldungen zählen; sind Anmeldungen auf der Warteliste, ergänzt der Titel *· 3 auf der Warteliste*.

## Die Teilnehmerliste lesen

Jede Zeile ist eine Anmeldung:

| Spalte | Bedeutung |
|--------|-----------|
| **Name** | Alle Personen der Anmeldung, durch Kommas getrennt. Eine Anmeldung, deren Personen nicht geladen werden konnten, zeigt **Unbekannt**. |
| **Mitglieder** | Wie viele Personen auf der Anmeldung stehen. |
| **Typ** | Die [Teilnehmertypen](./paid-registrations.md#attendee-types) der Personen auf der Anmeldung, sofern die Veranstaltung sie verwendet. |
| **Bezahlt / Gesamt** | Bei kostenpflichtigen Veranstaltungen, was gegen die Gesamtsumme bezahlt wurde; ein offener Restbetrag steht in einem Warnabzeichen, solange noch Geld geschuldet wird. |
| **Status** | **Bestätigt**, **Ausstehend** (hält einen Platz, schuldet aber noch Geld), **Auf der Warteliste** oder **Storniert**. Eine Anmeldung auf der Warteliste zeigt außerdem ihren Platz in der Reihe, zum Beispiel *#2*. |
| **Datum** | Der Tag, an dem die Anmeldung erfolgte. |

Wenn Sie „Sie haben keine Berechtigung, um zu sehen, wer sich angemeldet hat.“ sehen, bitten Sie eine Person mit Administratorrechten um die Berechtigung, Anmeldungen anzuzeigen; siehe [Rollen & Berechtigungen](../settings/roles-permissions.md).

Hat die Veranstaltung Teilnehmertypen, zeigen Chips über der Tabelle, wie viele aktive Teilnehmende jeden Typ haben, zum Beispiel *Erwachsene: 14* und *Kinder: 9*.

### Filtern

Geben Sie unter **Namen suchen** einen Namen ein, um eine Person auf der Teilnehmerliste zu finden. Filter-Chips über der Tabelle grenzen die Liste ein. Klicken Sie auf einen Chip, um ihn zu aktivieren, und erneut, um ihn zu deaktivieren; Sie können sie kombinieren.

- **Bestätigt**, **Ausstehend**, **Auf der Warteliste** und **Storniert** -- Zeigen einen Status an. Ein Chip erscheint nur, wenn mindestens eine Anmeldung diesen Status hat.
- Ein Chip pro Teilnehmertyp -- Wird angezeigt, wenn die Veranstaltung mehr als einen Typ hat. Zeigt Anmeldungen mit mindestens einer Person dieses Typs.
- **Offener Betrag** -- Zeigt Anmeldungen, die noch Geld schulden. Wird nur angezeigt, wenn jemand etwas schuldet.
- **Nur unbeantwortete Fragen** -- Wird angezeigt, wenn die Veranstaltung **Anmeldefragen** hat. Zeigt Anmeldungen, die noch nicht beantwortet wurden.

Passt nichts, lautet die Liste „Keine Anmeldungen entsprechen diesen Filtern.“

## Aktionen für die Teilnehmerliste

Die Schaltflächen oben auf der Karte **Anmeldungen**:

- **Restzahlungserinnerung senden** -- Erscheint, sobald jemand Geld schuldet. Sendet allen ausstehenden oder bestätigten Anmeldenden mit offenem Betrag eine E-Mail. Siehe [Restzahlungserinnerungen senden](./paid-registrations.md#sending-balance-reminders).
- **Teilnehmende hinzufügen** -- Erfasst jemanden, der offline oder telefonisch angemeldet wurde. Bei einer Veranstaltung mit Teilnehmertypen wählen Sie zuerst den **Typ** (die Seite zeigt „Wählen Sie einen Teilnehmertyp, um fortzufahren.“, bis Sie das tun), dann suchen Sie die Person und klicken sie an. Ihre Anmeldung wird sofort gespeichert: Bei kostenlosen Veranstaltungen als **Bestätigt**, bei kostenpflichtigen als **Ausstehend** mit dem vollen Betrag als offenem Saldo (es wird nichts abgebucht). Ist die Veranstaltung voll, wird die Person auf **Warteliste** gesetzt, sofern die Veranstaltung eine Warteliste hat (und per E-Mail informiert); andernfalls sehen Sie „Diese Veranstaltung ist ausgebucht. Für alle auf dieser Anmeldung ist kein Platz mehr frei.“ Eine Person, die bereits eine andere aktive Anmeldung für die Veranstaltung hat, kann nicht erneut hinzugefügt werden.
- **Teilen** -- Öffnet den öffentlichen Link und QR-Code der Veranstaltung, damit Personen außerhalb Ihrer Datenbank sich anmelden können. Siehe [Den Veranstaltungslink teilen](./creating-calendars.md#sharing-an-event-link).
- **CSV exportieren** -- Lädt eine Datei mit dem Namen `registrations-` gefolgt vom Veranstaltungstitel herunter. Jede Zeile hat **Name**, **Mitglieder**, **Teilnehmertypen**, **Auswahlen** (mit Mengen), **Bezahlt**, **Gesamt**, **Saldo**, **Status**, **Datum** und eine Spalte pro Anmeldefrage. Es werden nur die gerade angezeigten Anmeldungen exportiert, stellen Sie daher zuerst Ihre Filter ein. Gäste, die ohne Personendatensatz angemeldet wurden, werden als **Gast** aufgeführt.

Die Symbole am Ende jeder Zeile (fahren Sie mit der Maus darüber, um ihre Namen zu sehen):

- **Anmeldedetails** -- Öffnet einen Dialog mit den Personen der Anmeldung und ihren Typen, den Auswahlen mit Mengen und Preisen, **Bezahlt** und **Saldo**, einer Tabelle **Zahlungen** und den Antworten der anmeldenden Person, wenn die Veranstaltung Fragen hat. Von hier aus können Sie die Anmeldung **bearbeiten**, eine **Zahlung erfassen**, eine **Rückerstattung erfassen** oder eine Online-Zahlung **erstatten**; siehe [Eine Anmeldung bearbeiten](./paid-registrations.md#editing-a-registration) und [Zahlungen und Rückerstattungen erfassen](./paid-registrations.md#recording-payments-and-refunds).
- **Antworten anzeigen** -- Wird angezeigt, wenn die Veranstaltung **Anmeldefragen** hat und diese Anmeldung sie beantwortet hat. Öffnet das eingereichte Formular.
- **Nachrücken lassen** -- Wird in Zeilen auf der Warteliste angezeigt. Bestätigen Sie „Diese Person von der Warteliste als bestätigt übernehmen?“, um ihr einen Platz zu geben. Die Person erhält eine E-Mail, dass ein Platz frei wurde; schuldet sie Geld, bleibt sie **Ausstehend**, bis bezahlt wird. Ist für alle auf der Anmeldung nicht genug Platz vorhanden, sehen Sie „Kein Platz zum Nachrücken verfügbar“ – erhöhen Sie zuerst die **Kapazität**.
- **Anmeldung stornieren** -- Fragt „Diese Anmeldung stornieren?“ und setzt sie auf **Storniert**. Die anmeldende Person erhält eine Stornierungs-E-Mail, die Plätze werden freigegeben, und hat die Veranstaltung eine Warteliste, rücken automatisch die nächsten Anmeldungen nach, die hineinpassen. Zahlungen bleiben erfasst.
- **Wiederherstellen** -- Wird anstelle von Stornieren bei einer stornierten Zeile angezeigt. Die Anmeldung wird **Ausstehend**, wenn sie noch Geld schuldet, oder **Bestätigt**, wenn nicht. B1 verweigert mit einer Meldung, wenn für alle auf der Anmeldung nicht mehr genug Platz auf der Veranstaltung vorhanden ist, ein Teilnehmertyp darauf ausgebucht ist, der Rabattcode keine Verwendungen mehr hat oder die Person seitdem auf einer anderen Anmeldung erneut angemeldet wurde.
- **Löschen** -- Fragt „Diese Anmeldung endgültig löschen?“ und entfernt sie dauerhaft. Eine Anmeldung mit Zahlungen kann nicht gelöscht werden: B1 zeigt „Diese Anmeldung hat Zahlungen, daher kann sie nicht gelöscht werden. Stornieren Sie sie stattdessen, um die Zahlungsbelege zu behalten.“ Das Löschen gibt außerdem einen Platz für die Warteliste frei.

:::tip
Filtern Sie am Veranstaltungstag nach **Bestätigt** und **Ausstehend** und nutzen Sie **CSV exportieren** für eine Check-in-Liste, oder lassen Sie diese Seite geöffnet und nutzen Sie **Teilnehmende hinzufügen** für spontane Gäste.
:::

## Verwandte Artikel

- [Anmeldung für Veranstaltungen aktivieren](./creating-calendars.md#enabling-event-registration) -- Anmeldung einschalten und Kapazität, Zeiträume, Fragen und die Bestätigungsnachricht festlegen
- [Kostenpflichtige Anmeldungen](./paid-registrations.md) -- Teilnehmertypen, Auswahlen, Rabattcodes, Zahlungen, Rückerstattungen und Restzahlungserinnerungen
- [Veranstaltungserinnerungen](./event-reminders.md) -- Angemeldete vor der Veranstaltung erinnern
- [Für Veranstaltungen anmelden](../../b1-church/events/registering.md) -- was Mitglieder sehen, wenn sie sich anmelden
- [Meine Anmeldungen](../../b1-church/events/my-registrations.md) -- wie Mitglieder Restbeträge bezahlen und stornieren
