---
title: "Admin-Einstellungen und Kiosk-PIN"
sidebar_label: "Admin-Einstellungen"
description: "Öffnen Sie die verborgenen Admin-Einstellungen eines B1-Checkin-Terminals, schützen Sie sie mit einer PIN, wählen Sie den Modus Selbst-Check-in, Assistierter Check-in oder Auschecken, registrieren Sie eine verwaltete Station, führen Sie Stationsdiagnosen aus und melden Sie das Tablet ab."
---

# Admin-Einstellungen und Kiosk-PIN

<div class="article-intro">

Jedes B1-Church-Checkin-Tablet hat einen verborgenen Bildschirm **Admin-Einstellungen** für die ehrenamtlich tätige Person oder den Mitarbeitenden, der sich darum kümmert. Von dort aus wählen Sie den Stationsmodus, ändern den Gottesdienst oder den Drucker, testen die Station, schützen das Terminal mit einer PIN, wählen die Scanner-Kamera, lassen das Tablet mit dem Kamera-Scanner starten, registrieren es als verwaltete Station oder melden sich ab. Diese Einstellungen liegen auf dem Tablet selbst, sodass jedes Terminal anders eingerichtet werden kann.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Melden Sie sich](./logging-in.md) am Terminal an und wählen Sie Ihre Gemeinde
- Kennen Sie die Kiosk-PIN -- sie lässt sich in der App nicht zurücksetzen

</div>

## Admin-Einstellungen öffnen

Die Admin-Einstellungen sind absichtlich verborgen, damit Familien am Terminal die Konfiguration nicht ändern können.

1. Tippen Sie in der Kopfzeile **siebenmal** schnell hintereinander auf das **Logo der Gemeinde**. Warten Sie mehr als zwei Sekunden, beginnt die Zählung von vorn. Die Geste funktioniert erst, nachdem eine Gemeinde ausgewählt wurde.
2. Ist eine Kiosk-PIN festgelegt, erscheint das Fenster **Admin-PIN eingeben**. Geben Sie die PIN auf dem Zahlenfeld ein und tippen Sie auf **OK**.
3. Der Bildschirm **Admin-Einstellungen** öffnet sich.

Tippen Sie unten auf **Zurück zum Kiosk**, um den Bereich zu verlassen. Der Kiosk entfernt eine laufende Familie und kehrt zum Startbildschirm seines Stationsmodus zurück (zum Suchbildschirm bzw. an einer Auscheck-Station zum Auscheck-Tastenfeld) oder zum Gottesdienst-Bildschirm, wenn noch kein Gottesdienst ausgewählt ist.

:::tip
Sobald ein Gottesdienst ausgewählt ist, sitzt am rechten Rand der Kopfzeile ein kleiner Statusindikator des Druckers. Ein Tipp darauf öffnet direkt die [Druckereinstellungen](./printer-setup.md); ist eine PIN festgelegt, erscheint zuerst die Abfrage der PIN. Siehe [Druckerstatus in der Kopfzeile](./printer-setup.md#the-printer-status-dot).
:::

## Die Optionen der Admin-Einstellungen {#the-admin-settings-options}

Der Bildschirm besteht aus zwei Teilen: **Stationsmodus** oben und darunter **Geräteeinstellungen**.

| Option | Was sie tut |
|---|---|
| **Stationsmodus** | Wählen Sie **Selbst-Check-in**, **Assistierter Check-in** oder **Auschecken**. Siehe [Stationsmodi](#self-service-and-manned-stations). |
| **Gottesdienst wechseln** | Kehrt zum [Bildschirm der Gottesdienste](../check-in/selecting-service.md) zurück, damit Sie für dieses Terminal einen anderen Gottesdienst wählen können. |
| **Drucker wechseln** | Öffnet die [Druckereinstellungen](./printer-setup.md), um einen Etikettendrucker zu suchen, auszuwählen und zu testen. |
| **Stationsdiagnose** | Prüft die Verbindung, den Gottesdienst, die Kamera und den Drucker. Siehe [Stationsdiagnose](#station-diagnostics). |
| **Admin-PIN festlegen** / **Admin-PIN ändern** | Legt die PIN fest oder ändert sie, die die Admin-Einstellungen schützt. Siehe [Das Terminal mit einer PIN schützen](#protecting-the-kiosk-with-a-pin). |
| **Scanner-Kamera** | Zeigt **Vorne** oder **Hinten** an. Tippen Sie, um zu wechseln, mit welcher Kamera die Code-Scanner öffnen. Die Frontkamera ist der Standard, für ein Tablet, das der Familie zugewandt ist. |
| **Am Scanner starten** | Schalter. Öffnet den Kamera-Scanner statt des Tastenfelds und kehrt nach jedem Check-in dorthin zurück. Im Auscheck-Modus nicht angezeigt. Siehe [Am Scanner starten](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Station registrieren** | Macht dieses Tablet zu einer verwalteten Station mit eigener Geräteanmeldung. Nur angezeigt, bis das Tablet registriert ist. Siehe [Eine verwaltete Station registrieren](#registering-a-managed-station). |
| **Server** | Zeigt **Standard server** oder die Adresse des eigenen B1-Servers Ihrer Gemeinde. Ändern Sie dies nur, wenn Ihre Gemeinde einen eigenen Server betreibt; eine Änderung meldet das Tablet ab. Siehe [Eigenen B1-Server verwenden](./logging-in.md#using-your-own-b1-server). |
| **Abmelden** | Meldet das Tablet ab. Siehe [Abmelden](#logging-out). |

Die Versionsnummer der App steht unten auf dem Bildschirm. Halten Sie sie bereit, falls Sie den Support kontaktieren.

:::info
Die Option **Notfall-Rundnachricht** wurde vom Kiosk entfernt. Mitarbeitende senden Notfall-Rundnachrichten und Elternrufe nun über [Live Check-in](../../b1-admin/attendance/live-check-in.md) in B1 Admin.
:::

## Das Terminal mit einer PIN schützen {#protecting-the-kiosk-with-a-pin}

Der Kiosk fragt im Rahmen der Einrichtung nach einer PIN: direkt nachdem Sie [Ihre Gemeinde auswählen](./logging-in.md#selecting-your-church), und immer wenn die App auf einem Tablet ohne PIN startet, fordert der Bildschirm **Admin-PIN festlegen** Sie auf, *eine 4- bis 6-stellige PIN zum Schutz der Admin-Einstellungen anzulegen*, bevor der Gottesdienst-Bildschirm erscheint.

### Eine PIN festlegen

1. Auf dem Bildschirm **Admin-PIN festlegen** (oder in den Admin-Einstellungen unter **Admin-PIN festlegen**) geben Sie **4 bis 6 Ziffern** auf dem Zahlenfeld unter **PIN eingeben** ein. Die sechs Kreise über dem Tastenfeld füllen sich während der Eingabe; die letzten beiden sind gestrichelt, weil sie optional sind. Tippen Sie auf **Weiter**. Eine PIN mit weniger als vier Ziffern zeigt **PIN muss mindestens 4 Ziffern haben**.
2. Geben Sie unter **Bestätigen Sie Ihre PIN** dieselben Ziffern noch einmal ein und tippen Sie auf **Bestätigen Sie Ihre PIN**. Weichen die beiden Eingaben ab, zeigt die App **PINs stimmen nicht überein. Bitte versuchen Sie es erneut.** und leert die zweite Eingabe.

Die PIN gilt sofort. Von nun an fragen sowohl die Siebenfach-Geste als auch die Druckeranzeige in der Kopfzeile danach.

### Die PIN ändern

1. Öffnen Sie die Admin-Einstellungen (mit der aktuellen PIN) und tippen Sie auf **Admin-PIN ändern**.
2. Geben Sie die **aktuelle PIN** ein und tippen Sie auf **OK**.
3. Geben Sie die **neue PIN** ein und tippen Sie auf **Weiter**, dann bestätigen Sie sie.

### Falsche PIN und Sperre

Jede falsche Eingabe zeigt **Falsche PIN. Bitte versuchen Sie es erneut.** mit der Anzahl der verbleibenden Versuche. Nach **drei** falschen Versuchen ist das Tastenfeld **30 Sekunden** lang gesperrt, mit einem Countdown und der Meldung **Zu viele fehlgeschlagene Versuche. Bitte warten Sie.** Der Zähler wird zurückgesetzt, sobald die Sperre endet oder eine richtige PIN eingegeben wurde.

:::warning
Es gibt keine Option „PIN vergessen“. Die PIN wird nur auf dem Tablet gespeichert. Erinnert sich niemand daran, gelangen Sie nur zurück zu den Admin-Einstellungen, indem Sie die Daten der App löschen oder die App deinstallieren und neu installieren und dann [sich anmelden](./logging-in.md) und den Kiosk erneut einrichten. Schreiben Sie die PIN an einen Ort, den Ihr Check-in-Team findet.
:::

### Die PIN entfernen

Die PIN lässt sich nicht allein entfernen. [Abmelden](#logging-out) löscht die PIN zusammen mit der Auswahl der Gemeinde; nach der erneuten Anmeldung und der Auswahl der Gemeinde fragt der Kiosk nach einer neuen PIN.

## Stationsmodi {#self-service-and-manned-stations}

Tippen Sie unter **Stationsmodus** auf einen der drei Modi. Die Wahl gilt nur für dieses Tablet und bleibt nach Neustarts erhalten.

| Modus | Auf dem Tablet angezeigt als | Was die Station tut |
|---|---|---|
| **Selbst-Check-in** | *Familien checken sich selbst ein und drucken Etiketten.* | Der Standard. Familien suchen oder scannen, wählen Räume und drucken ihre eigenen Etiketten. An dieser Station gibt es kein Auschecken. |
| **Assistierter Check-in** | *Familien helfen, wartende Ankünfte verwalten und Abholungen abwickeln.* | Für einen Tisch, an dem eine ehrenamtlich tätige Person steht. Fügt die Auscheck-Werkzeuge, die Profilbearbeitung und die Warteliste hinzu (siehe unten). |
| **Auschecken** | *Abholungen prüfen und zum Code-Tastenfeld zurückkehren.* | Ein reiner Abholtisch. Die Station öffnet das [Auschecken](../check-in/checking-out.md)-Code-Tastenfeld statt des Suchbildschirms und kehrt nach jeder Abholung dorthin zurück. Sie kann niemanden einchecken. |

**Assistierter Check-in** fügt diese Werkzeuge hinzu:

- Eine Schaltfläche **Auschecken** auf dem [Suchbildschirm](../check-in/looking-up-members.md), die den [Ablauf zum Auschecken](../check-in/checking-out.md) mit Eingabe des Sicherheitscodes, Scannen sowie Suche nach Namen oder Telefonnummer öffnet.
- Ein **Stiftsymbol** auf jeder Karte eines Haushaltsmitglieds, um das [Profil der Person zu bearbeiten](../check-in/household-review.md#editing-a-profile-manned-stations) – Name, Geburtsdatum, Mobilnummer, E-Mail und Notizen für Namensschilder. Registrierte Stationen zeigen das Stiftsymbol nicht.
- **Etiketten erneut drucken** auf dem Bildschirm zum Auschecken.
- Die **Ankunftsliste**, eine Warteliste für Familien, die ankommen, während der Kiosk den Server nicht erreichen kann. Siehe [Warteliste während eines Ausfalls führen](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Eine Auscheck-Station hat außerdem Auschecken, Nachdrucken, Scannen und Namenssuche. Da sie nie jemanden eincheckt, ignoriert sie den Check-in-Zeitplan des Gottesdienstes und öffnet sich auch dann, wenn die Check-in-Fenster aller Gottesdienstzeiten geschlossen sind.

:::tip
Eine übliche Einrichtung sind ein oder zwei Selbst-Check-in-Kioske im Foyer, eine Station mit assistiertem Check-in am Kindertisch für Fragen und verlorene Etiketten sowie eine Auscheck-Station bei den Klassenzimmertüren zur Abholzeit.
:::

Sobald ein Tablet [registriert](#registering-a-managed-station) ist, wird sein Modus über B1 Admin verwaltet, und die Modusoptionen auf dem Tablet sind ausgegraut. Der Bildschirm zeigt **Verwaltet in B1Admin** und den Namen der Station.

## Stationsdiagnose {#station-diagnostics}

Tippen Sie auf **Stationsdiagnose**, um die Station vor dem Öffnen des Check-ins zu testen. Der Bildschirm prüft:

- **Membership-API** und **Attendance-API** -- **Verbunden**, oder **Verbindung oder Berechtigungen prüfen**, wenn das Tablet den Server nicht erreicht oder das Konto keinen Zugriff hat. Tippen Sie auf **Prüfungen erneut ausführen**, um sie zu wiederholen.
- **Gottesdienst** -- die Namen der Gottesdienstzeiten des ausgewählten Gottesdienstes oder **Gottesdienst auswählen**.
- **Kamera** -- tippen Sie auf **Kamera testen**, um eine Vorschau mit der ausgewählten Scanner-Kamera zu öffnen. Sie meldet **Vorschau geöffnet**, **Berechtigung verweigert** oder **Kamera nicht verfügbar**.
- **Etikettendrucker** -- das ausgewählte Druckermodell oder **Kein Drucker ausgewählt**. Tippen Sie auf **Testetikett drucken**, um ein kurzes Testetikett zu drucken, und prüfen Sie dann das Etikett selbst: **Treiber bestätigt · Etikett prüfen** bedeutet, dass der Drucker es angenommen hat. In einem Webbrowser lautet diese Zeile **Erfordert die native App**.

## Eine verwaltete Station registrieren {#registering-a-managed-station}

Standardmäßig bleibt ein Kiosk mit dem Mitarbeiterkonto angemeldet, das sich angemeldet hat, und kann alles, was die Berechtigungen dieses Kontos erlauben. Die Registrierung des Tablets ersetzt diese Anmeldung durch eine eigene Geräteanmeldung, die nur die Kiosk-Aufgaben ausführen kann, die ihr Stationsmodus erlaubt. Registrierte Stationen werden auf dem Reiter **Stationen** von [Live Check-in](../../b1-admin/attendance/live-check-in.md#stations) in B1 Admin aufgelistet, umbenannt, zwischen Modi umgeschaltet und widerrufen.

Das Konto, mit dem am Kiosk angemeldet ist, benötigt die Berechtigung **Kircheneinstellungen bearbeiten**, um eine Station zu registrieren.

1. Schließen Sie laufende Check-ins ab und leeren Sie die Warteliste.
2. Wählen Sie unter **Stationsmodus** den Modus, den diese Station verwenden soll.
3. Tippen Sie auf **Station registrieren**.
4. Geben Sie einen **Stationsnamen** ein (bis zu 60 Zeichen), etwa „Kinderbetreuung Abholung“, und tippen Sie auf **Gerät registrieren**.

Der Kiosk ersetzt die Mitarbeiter-Anmeldung durch die eigene Anmeldung der Station und kehrt zu seinem Startbildschirm zurück. Schlägt die Registrierung fehl, zeigt er **Registrierung fehlgeschlagen. Prüfen Sie die Verbindung und die Berechtigung „Einstellungen bearbeiten“.**

Nach der Registrierung:

- Die native App behält die Registrierung über Neustarts hinweg bei und meldet sich automatisch damit an. In einem Webbrowser gilt die Registrierung nur bis zum Neuladen der Seite.
- Die Station prüft etwa alle 15 Sekunden beim Server nach. Ändert jemand ihren Modus in B1 Admin, entfernt die Station die Familie auf dem Bildschirm und wechselt zum Startbildschirm des neuen Modus. Wird die Station widerrufen, meldet sie sich ab und kehrt zum Anmeldebildschirm zurück.
- Die Station kann Familien weiterhin suchen, einchecken, Gäste hinzufügen und Abholungen erfassen, soweit ihr Modus das erlaubt, kann Profile aber nicht bearbeiten.
- Eine erneute Anmeldung mit einem Mitarbeiterkonto am Tablet entfernt die Stationsregistrierung vom Tablet. Widerrufen Sie die alte Registrierung in B1 Admin, damit sie nicht weiter aufgelistet bleibt.

:::warning
Die Abmeldung von einem registrierten Tablet widerruft seine Registrierung auf dem Server nicht. Wenn Sie ein Tablet außer Betrieb nehmen oder ersetzen, widerrufen Sie es auf dem Reiter **Stationen** von Live Check-in.
:::

## Am Scanner starten {#starting-on-the-scanner}

Schalten Sie **Am Scanner starten** an einer Station ein, an der die meisten Familien sich zuerst [auf ihrem Telefon einchecken](../../b1-church/checkin/self-checkin.md) und nur Etiketten gedruckt bekommen müssen. Der Suchbildschirm öffnet sich direkt mit dem Kamera-Scanner und bleibt dort, nachdem die Etiketten jeder Familie gedruckt wurden. Einzelheiten stehen unter [Einen Check-in-Code per Telefon scannen](../check-in/scanning-codes.md#starting-on-the-scanner).

## Abmelden {#logging-out}

1. Öffnen Sie die Admin-Einstellungen und tippen Sie auf **Abmelden**.
2. Ein Fenster fragt **Sind Sie sicher, dass Sie sich abmelden möchten?** und warnt: *Das Abmelden löscht Ihre Wartelisten an dieser Station für alle Gottesdienste. Schließen Sie zuerst alle ausstehenden Check-ins ab.* Tippen Sie auf **Abmelden**, um zu bestätigen, oder auf **Abbrechen**, um angemeldet zu bleiben.

Das Abmelden entfernt die gespeicherte Anmeldung (bzw. die Stationsregistrierung), die Auswahl der Gemeinde, die Kiosk-PIN und alle Wartelisten, setzt den Stationsmodus auf **Selbst-Check-in** zurück und führt zurück zum [Anmeldebildschirm](./logging-in.md). Die Einstellungen für Drucker, **Scanner-Kamera**, **Am Scanner starten** und **Server** bleiben auf dem Tablet erhalten, sodass Sie den Drucker nach der erneuten Anmeldung nicht neu einrichten müssen.

:::warning
Melden Sie sich nur ab, wenn Sie das Konto oder die Gemeinde wechseln müssen. Ein abgemeldeter Kiosk braucht die E-Mail-Adresse des Kontos, das Passwort und gegebenenfalls einen Zwei-Faktor-Code, bevor er jemanden einchecken kann.
:::

## Was auf dem Tablet gespeichert wird

| Element | Wo es festgelegt wird | Gelöscht durch |
|---|---|---|
| Anmeldetoken (nicht Ihr Passwort) oder die Stationsregistrierung | [Anmeldung](./logging-in.md) oder **Station registrieren** | Abmelden |
| Ausgewählte Gemeinde und ihr Logo | Auswahl der Gemeinde | Abmelden |
| Kiosk-PIN und Sperre | Admin-Einstellungen | Abmelden |
| Stationsmodus | Admin-Einstellungen (oder B1 Admin für eine registrierte Station) | Abmelden, wodurch er auf Selbst-Check-in zurückgesetzt wird |
| Warteliste (nur die letzten vier Telefonziffern, bis zu zwei Stunden) | Ankunftsliste an einer Station mit assistiertem Check-in | Entfernen jedes Eintrags, Ablauf oder Abmelden |
| Ausgewählter Drucker | [Druckereinstellungen](./printer-setup.md) | Auswahl von **Kein Drucker** |
| Scanner-Kamera, Am Scanner starten | Admin-Einstellungen | Ändern der Einstellung |
| Serveradresse, falls Ihre Gemeinde einen eigenen Server betreibt | Anmeldebildschirm oder Admin-Einstellungen | **Use the standard server** |
| Zwischengespeicherte Etikettenvorlagen und Kiosk-Design | Automatisch heruntergeladen | Bei jedem Laden aktualisiert |

## Verwandte Artikel

- [Anmeldung](./logging-in.md) -- Anmelden und eine Gemeinde auswählen
- [Druckereinrichtung](./printer-setup.md) -- Einen Etikettendrucker auswählen und testen
- [Auschecken & Kindersicherheit](../check-in/checking-out.md) -- die Werkzeuge für Stationen mit assistiertem Check-in und Auscheck-Stationen
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) -- Räume überwachen und verwaltete Stationen in B1 Admin verwalten
- [Kioskanzeige, Leerlaufbildschirm und Sprache](./kiosk-display.md) -- Die gemeindeweiten Einstellungen, die dieser Kiosk berücksichtigt
