---
title: "Live-Check-in"
description: "Den Check-in während eines Gottesdienstes in B1 Admin überwachen: Raumbelegung und Personalbesetzung im Blick behalten, Eltern benachrichtigen, Kinder in andere Räume verlegen, Abholungen prüfen, eine Evakuierungsliste drucken und registrierte Check-in-Stationen verwalten."
---

# Live-Check-in

<div class="article-intro">

**Live-Check-in** ist der Überwachungsplatz für einen laufenden Gottesdienst. Er zeigt für einen Gottesdienst die Personenzahl, die Kapazität und die Helferbesetzung jedes Raums an, aktualisiert sich alle 15 Sekunden und ermöglicht es Mitarbeitenden, einen Elternteil zu benachrichtigen, ein Kind in einen anderen Raum zu verlegen, einen Check-in-Typ zu korrigieren, eine Notfall-Durchsage zu senden, die heutigen Abholungen zu prüfen und eine Evakuierungsliste zu drucken. Auf dem Reiter **Stationen** verwalten Sie die Check-in-Tablets, die für Ihre Gemeinde registriert sind.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie Ihre [Gottesdienste, Gottesdienstzeiten und Räume](setup.md) sowie Ihre [Check-in-Kioske](check-in.md) ein
- Zum Öffnen von Live-Check-in benötigen Sie **Personen anzeigen** sowie **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten**. Benachrichtigungen, Raumwechsel, Typkorrekturen und die Notfall-Durchsage erfordern **Anwesenheit bearbeiten**. Der Reiter **Stationen** erfordert **Kirchen-Einstellungen bearbeiten**. Siehe [Rollen & Berechtigungen](../settings/roles-permissions.md)
- Benachrichtigungen und die Notfall-Durchsage benötigen einen verbundenen SMS-Anbieter -- siehe [Eltern benachrichtigen und Notfall-Durchsage](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Live-Check-in öffnen {#opening-live-check-in}

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Personen** auf und klicken Sie auf **Anwesenheit**.
2. Klicken Sie in der linken Spalte auf **Live-Check-in**.
3. Wählen Sie im Dropdown **Gottesdienst** den Gottesdienst aus. Gottesdienste mit einem Standort zeigen diesen nach dem Namen an (z. B. „Sonntagmorgen · Campus Nord"). Beim Öffnen der Seite ist der erste Gottesdienst ausgewählt.

Die Zeile neben dem Dropdown zeigt an, wann die Daten zuletzt **aktualisiert** wurden. Die Seite aktualisiert sich alle 15 Sekunden von selbst; klicken Sie auf **Aktualisieren**, um sie sofort zu aktualisieren. Klicken Sie auf den Zurück-Link **Anwesenheit**, um zur Wochenübersicht zurückzukehren.

Die Reiter oben auf der Seite sind **Räume**, **Letzte Familien**, **Abholverlauf**, **Evakuierungsliste** und **Stationen**. Alle Reiter außer **Stationen** zeigen nur den ausgewählten Gottesdienst für heute an.

:::warning
Wenn die Seite nicht geladen werden kann, erscheint **Anwesenheit nicht verfügbar. Vor der Verwendung dieser Liste aktualisieren.** Verlassen Sie sich im Notfall nicht auf eine alte Liste -- klicken Sie auf **Aktualisieren** oder verwenden Sie Ihre Papiersicherung.
:::

## Räume {#rooms}

Der Reiter **Räume** öffnet sich mit der Anzahl der Personen, die **anwesend** sind (alle für den Gottesdienst eingecheckten Personen, die noch nicht abgeholt wurden, jeweils einmal gezählt), und einem Chip mit der Anzahl der **Helfenden**. Darunter steht eine Karte für jeden Raum, der für den Gottesdienst eingeplant ist:

- **N hier** -- Personen in diesem Raum für den ausgewählten Gottesdienst, die noch nicht abgeholt wurden.
- **Geschlossen**, **Voll**, **N Plätze frei** oder **Kein Limit** -- der Status des Raums in Bezug auf seine [Kapazität](checkin-safety.md#room-capacity-and-closing-a-room). Ein Balken füllt sich, wenn der Raum sich seiner Kapazität nähert, und wird rot, wenn er voll ist.
- Eine Besetzungszeile wie „14 insgesamt / 15 · 2 Helfende · 1:5 · 1 weitere benötigt". **Insgesamt** zählt alle Personen, die heute über alle Gottesdienste hinweg für den Raum eingecheckt wurden; diese Zahl wird für das Kapazitätslimit verwendet. **1:5** ist das [Helfer-Verhältnis](checkin-safety.md#volunteer-ratios) des Raums, und **N weitere benötigt** erscheint rot, wenn dem Raum sein Verhältnis oder die Mindestzahl an Helfenden fehlt.

Klicken Sie auf eine Raumkarte, um deren Liste zu sehen. Geben Sie unter **Person suchen** einen Namen ein, um zu filtern, klicken Sie auf **Gruppeneinstellungen**, um die Gruppe des Raums zu öffnen, oder klicken Sie auf **Alle Räume**, um zurückzukehren.

Jede Personenzeile zeigt den Namen, den Raum und die Gottesdienstzeit, den Check-in-Typ und die Check-in-Zeit. Personen mit **Anwesenheit bearbeiten** sehen außerdem in jeder Zeile drei Schaltflächen: **Eltern benachrichtigen**, **Raum wechseln** und **Typ korrigieren**.

### Eltern benachrichtigen {#paging-a-parent}

1. Klicken Sie in der Zeile des Kindes auf **Eltern benachrichtigen**.
2. Geben Sie eine **Nachricht** ein (bis zu 480 Zeichen). Die Nachricht geht an die berechtigten Erwachsenen im Haushalt des Kindes.
3. Klicken Sie auf **Nachricht senden**.

Ein Hinweis oben auf der Seite meldet das Ergebnis, z. B. „An 2 Telefone gesendet · 0 fehlgeschlagen · 1 übersprungen". Personen, die sich von Textnachrichten abgemeldet haben oder keine Mobilnummer haben, werden übersprungen. Wenn die Seite **Zustellung nicht bestätigt. Prüfen Sie den Status des SMS-Anbieters, bevor Sie erneut senden.** anzeigt, prüfen Sie Ihren SMS-Anbieter, bevor Sie erneut senden, damit Eltern keine doppelten Nachrichten erhalten.

### Ein Kind in einen anderen Raum verlegen {#moving-a-child-to-another-room}

1. Klicken Sie in der Zeile der Person auf **Raum wechseln**.
2. Wenn die Person zu mehr als einer Gottesdienstzeit eingecheckt ist, wählen Sie unter **Aktueller Raum** aus, welche geändert werden soll.
3. Wählen Sie das **Ziel**. Es werden nur Räume aufgelistet, die zur selben Gottesdienstzeit stattfinden; Räume mit dem Status **Geschlossen** oder **Voll** können nicht ausgewählt werden.
4. Prüfen Sie Alter und Klasse des Kindes im Vergleich zum Zielraum und klicken Sie dann auf **Verlegung bestätigen**.

Die Verlegung behält den ursprünglichen Check-in- und Abholcode bei. Die Seite bestätigt mit **Raum aktualisiert. Korrigiertes Etikett an der Station neu drucken.** -- drucken Sie die Etiketten des Kindes an einer Station für Begleitetes Check-in oder Check-out neu (siehe [Etiketten neu drucken](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

Der Server prüft die Kapazität und Helferbesetzung des Ziels vor dem Speichern erneut. Wenn der Raum inzwischen voll ist oder die Helferzahl nicht mehr ausreicht, zeigt der Dialog **Änderung nicht bestätigt. Liste aktualisieren und Kapazität sowie Besetzung prüfen.** an, und nichts ändert sich.

### Check-in-Typ korrigieren {#correcting-a-check-in-type}

Wenn jemand als falscher [Typ](checkin-safety.md#check-in-types) eingecheckt wurde -- z. B. ein Helfender, der sich als Mitglied eingecheckt hat -- klicken Sie auf **Typ korrigieren**, wählen Sie unter **Typ korrigieren** den richtigen Typ (**Mitglied**, **Gast** oder **Helfender**) und klicken Sie auf **Korrektur speichern**. Der Typ beeinflusst die Helferbesetzung und die Gastzahlen des Raums.

Sie können nur Personen ändern, die noch eingecheckt sind. Wurde die Person abgeholt, während der Dialog geöffnet war, erscheint **Dieser Besuch ist nicht mehr aktiv.**

## Notfall-Durchsage {#emergency-broadcast}

Die Schaltfläche **Notfall-Durchsage** oben auf der Seite (rot) sendet eine Textnachricht an alle berechtigten Erwachsenen aller Haushalte mit aktiven Check-ins im ausgewählten Gottesdienst. Sie erfordert **Anwesenheit bearbeiten** und ist nur auf den Reitern **Räume**, **Letzte Familien** und **Evakuierungsliste** verfügbar, solange jemand eingecheckt ist.

1. Prüfen Sie, ob im Dropdown **Gottesdienst** der richtige Gottesdienst ausgewählt ist.
2. Klicken Sie auf **Notfall-Durchsage**.
3. Geben Sie die **Nachricht** ein (bis zu 480 Zeichen).
4. Geben Sie **SEND** in das Feld **Zur Bestätigung SEND eingeben** ein. Die Schaltfläche **Durchsage senden** bleibt deaktiviert, bis Sie das tun.
5. Klicken Sie auf **Durchsage senden**. Die Seite meldet, an wie viele Telefone gesendet wurde, wie viele fehlgeschlagen sind und wie viele übersprungen wurden.

:::warning
Verwenden Sie die Durchsage nur für echte Notfälle, etwa eine Evakuierung, einen Lockdown oder schweres Wetter. Sie geht an jeden Haushalt, dessen Mitglied noch für den Gottesdienst eingecheckt ist.
:::

## Letzte Familien {#recent-families}

Der Reiter **Letzte Familien** listet alle auf, die noch für den Gottesdienst eingecheckt sind, nach Haushalt gruppiert, mit den neuesten Check-ins zuerst. Verwenden Sie **Person suchen**, um nach Namen zu filtern. Auf jeder Zeile erscheinen dieselben Schaltflächen **Eltern benachrichtigen**, **Raum wechseln** und **Typ korrigieren**.

## Abholverlauf {#pickup-history}

Der Reiter **Abholverlauf** listet alle auf, die aus dem ausgewählten Gottesdienst abgeholt wurden, die neueste zuerst. Jede Zeile enthält zusätzlich **Abgeholt von** mit dem Namen der abholenden erwachsenen Person und der Abholzeit. Abholungen, die mit einer Außerkraftsetzung durch Mitarbeitende erfasst wurden, zeigen vor dem Namen **ÜBERSCHRIEBEN:** an (siehe [Prüfen, wer abholt](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Geben Sie unter **Kind oder abholende Person suchen** ein, um nach dem Namen des Kindes oder der erwachsenen Person zu suchen.
- Wählen Sie ein **Abholdatum**, um einen früheren Tag anzusehen. Die Liste aktualisiert sich nicht automatisch, solange Sie ein gewähltes Datum ansehen.

## Evakuierungsliste {#evacuation-roster}

Der Reiter **Evakuierungsliste** listet alle auf, die für den ausgewählten Gottesdienst eingecheckt und noch nicht abgeholt sind, sortiert nach Raum und dann nach Name, mit Raum, Gottesdienstzeit und Check-in-Typ jeder Person. Die Überschrift zeigt die Anzahl, z. B. „42 Personen · Sonntagmorgen".

- Klicken Sie auf **Liste einfrieren**, um zu verhindern, dass sich die Liste ändert, während Sie sie durchgehen. Die Zeile neben dem Dropdown **Gottesdienst** wechselt zu **Eingefroren**. Klicken Sie auf **Live fortsetzen**, um zur Live-Liste zurückzukehren.
- Klicken Sie auf **Liste drucken**, um nur die Liste zu drucken, mit einem Kontrollkästchen neben jedem Namen und einer Kopfzeile mit Gottesdienst, Uhrzeit und Personenzahl.

Gleichen Sie jede Person mit der physischen Zählung ab. Die Liste umfasst nur den ausgewählten Gottesdienst, drucken Sie daher für jeden laufenden Gottesdienst eine eigene.

## Stationen {#stations}

Der Reiter **Stationen** erscheint für Personen mit **Kirchen-Einstellungen bearbeiten**. Er listet jedes Check-in-Tablet auf, das in B1 Checkin als [verwaltete Station registriert](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) wurde, mit Name, Modus (**Selbst-Check-in**, **Begleitetes Check-in** oder **Check-out**), ID und der Zeit **Letzter Kontakt**. Die Liste aktualisiert sich alle 30 Sekunden. Wenn kein Tablet registriert ist, wird **Keine registrierten Stationen.** angezeigt.

- **Konfigurieren** -- öffnet **Station konfigurieren**, wo Sie den **Stationsnamen** (bis zu 60 Zeichen) und den **Stationsmodus** ändern. Klicken Sie auf **Speichern**. Das Tablet übernimmt die Änderung beim nächsten Kontakt mit dem Server, etwa alle 15 Sekunden, und kehrt für seinen neuen Modus zum Startbildschirm zurück.
- **Widerrufen** -- fragt „*Stationsname* widerrufen?" und warnt: **Dieses Gerät verliert den Zugriff und muss erneut registriert werden.** Klicken Sie auf **Zugriff widerrufen**. Das Tablet meldet sich beim nächsten Kontakt mit dem Server ab.

:::tip
Schließen Sie laufende Check-ins ab und leeren Sie die Warteliste des Tablets, bevor Sie den Modus einer Station ändern. Widerrufen Sie eine Station, wenn Sie das Tablet außer Betrieb nehmen oder ersetzen -- das Abmelden nur auf dem Tablet entfernt die Registrierung nicht.
:::

Wenn eine Änderung nicht bestätigt werden kann, zeigt der Dialog **Änderung konnte nicht bestätigt werden. Liste aktualisieren.** an.

## Verwandte Artikel {#related-articles}

- [Anwesenheit](index.md) -- die Wochenübersicht und die Raumlisten für **Heute**
- [Check-in-Sicherheit](checkin-safety.md) -- Kapazitäten, Helfer-Verhältnisse, Check-in-Typen und abholberechtigte Personen
- [Admin-Einstellungen und Kiosk-PIN](../../b1-checkin/getting-started/admin-settings.md) -- Stationsmodi und Registrierung einer Station am Tablet
- [Check-out & Kindersicherheit](../../b1-checkin/check-in/checking-out.md) -- die Kioskseite der Abholung
- [Leitfaden für den Kinder-Check-in](../guides/childrens-checkin.md)
