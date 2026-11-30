---
title: "Admin-Einstellungen und Kiosk-PIN"
sidebar_label: "Admin-Einstellungen"
description: "Öffnen Sie die verborgenen Admin-Einstellungen eines B1-Checkin-Terminals, schützen Sie sie mit einer PIN, wechseln Sie zwischen Selbstbedienungs- und besetzten Stationen und melden Sie das Tablet ab."
---

# Admin-Einstellungen und Kiosk-PIN

<div class="article-intro">

Jedes B1-Church-Checkin-Tablet hat einen verborgenen Bildschirm **Admin-Einstellungen** für die ehrenamtlich tätige Person oder den Mitarbeitenden, der sich darum kümmert. Von dort aus ändern Sie den Gottesdienst oder den Drucker, schützen das Terminal mit einer PIN, schalten die Werkzeuge für besetzte Stationen ein, lassen das Tablet mit dem Kamera-Scanner starten, senden eine Notfall-Rundnachricht oder melden sich ab. Diese Einstellungen liegen auf dem Tablet selbst, sodass jedes Terminal anders eingerichtet werden kann.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Melden Sie sich](./logging-in.md) am Terminal an und wählen Sie Ihre Gemeinde
- Falls bereits eine Kiosk-PIN festgelegt wurde, kennen Sie die PIN – sie lässt sich in der App nicht zurücksetzen

</div>

## Admin-Einstellungen öffnen

Die Admin-Einstellungen sind absichtlich verborgen, damit Familien am Terminal die Konfiguration nicht ändern können.

1. Tippen Sie in der Kopfzeile **siebenmal** schnell hintereinander auf das **Logo der Gemeinde**. Warten Sie mehr als zwei Sekunden, beginnt die Zählung von vorn.
2. Ist eine Kiosk-PIN festgelegt, erscheint das Fenster **Admin-PIN eingeben**. Geben Sie die PIN auf dem Zahlenfeld ein und tippen Sie auf **OK**.
3. Der Bildschirm **Admin-Einstellungen** öffnet sich.

Tippen Sie unten auf **Zurück zum Kiosk**, um zum Bildschirm zurückzukehren, von dem Sie gekommen sind.

:::tip
Ist ein Drucker ausgewählt, erscheint am rechten Rand der Kopfzeile ein kleiner Statuspunkt. Ein Tipp darauf öffnet direkt die [Druckereinstellungen](./printer-setup.md); ist eine PIN festgelegt, erscheint zuerst die Abfrage der PIN.
:::

## Die Optionen der Admin-Einstellungen

| Option | Was sie tut |
|---|---|
| **Gottesdienst wechseln** | Kehrt zum [Bildschirm der Gottesdienste](../check-in/selecting-service.md) zurück, damit Sie für dieses Terminal einen anderen Gottesdienst wählen können. |
| **Drucker wechseln** | Öffnet die [Druckereinstellungen](./printer-setup.md), um einen Etikettendrucker zu suchen, auszuwählen und zu testen. |
| **Admin-PIN festlegen** / **Admin-PIN ändern** | Legt die PIN fest oder ändert sie, die die Admin-Einstellungen schützt. Die Beschriftung lautet **Admin-PIN festlegen**, solange noch keine PIN existiert. Siehe [Das Terminal mit einer PIN schützen](#protecting-the-kiosk-with-a-pin). |
| **Notfall-Rundnachricht** | Sendet eine Textnachricht an die Erziehungsberechtigten jedes Haushalts, der für einen Gottesdienst eingecheckt ist. Siehe [Notfall-Rundnachricht](../check-in/checking-out.md#emergency-broadcast). |
| **Besetzter Stationsmodus** | Schalter. Fügt dieser Station Auschecken, Eltern rufen, erneut drucken und Profilbearbeitung hinzu. Siehe [Selbstbedienung und besetzte Stationen](#self-service-and-manned-stations). |
| **Am Scanner starten** | Schalter. Öffnet den Kamera-Scanner statt des Tastenfelds und kehrt nach jedem Check-in dorthin zurück. Siehe [Am Scanner starten](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Abmelden** | Meldet das Tablet vom Kiosk-Konto ab. Siehe [Abmelden](#logging-out). |

Die Versionsnummer der App steht unten auf dem Bildschirm. Halten Sie sie bereit, falls Sie den Support kontaktieren.

## Das Terminal mit einer PIN schützen {#protecting-the-kiosk-with-a-pin}

Ohne PIN kann jeder, der die Siebenfach-Geste kennt, die Admin-Einstellungen öffnen. Eine PIN wird dringend für jedes Tablet empfohlen, das im Foyer liegt.

### Eine PIN festlegen

1. Öffnen Sie die Admin-Einstellungen und tippen Sie auf **Admin-PIN festlegen**.
2. Geben Sie unter **PIN eingeben** **4 bis 6 Ziffern** auf dem Zahlenfeld ein. Die sechs Kreise über dem Tastenfeld füllen sich während der Eingabe; die letzten beiden sind gestrichelt, weil sie optional sind. Tippen Sie auf **Weiter**. Eine PIN mit weniger als vier Ziffern zeigt **PIN muss mindestens 4 Ziffern haben**.
3. Geben Sie unter **Bestätigen Sie Ihre PIN** dieselben Ziffern noch einmal ein und tippen Sie auf **Bestätigen Sie Ihre PIN**. Weichen die beiden Eingaben ab, zeigt die App **PINs stimmen nicht überein. Bitte versuchen Sie es erneut.** und leert die zweite Eingabe.

Die PIN gilt sofort. Von nun an fragen sowohl die Siebenfach-Geste als auch der Statuspunkt in der Kopfzeile danach.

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

Die PIN lässt sich nicht allein entfernen. [Abmelden](#logging-out) löscht die PIN zusammen mit der Auswahl der Gemeinde; nach der erneuten Anmeldung ist der Kiosk entsperrt, bis Sie eine neue PIN festlegen.

## Selbstbedienung und besetzte Stationen {#self-service-and-manned-stations}

Jeder Kiosk startet im Modus **Selbstbedienung**, in dem Familien den gesamten Check-in selbst erledigen. Wird **Besetzter Stationsmodus** eingeschaltet, kommen Werkzeuge hinzu, die für eine Station gedacht sind, an der eine ehrenamtlich tätige Person steht:

- Eine Schaltfläche **Auschecken** auf dem [Suchbildschirm](../check-in/looking-up-members.md), die den [Ablauf zum Auschecken](../check-in/checking-out.md) mit Eingabe des Sicherheitscodes, Scannen sowie Suche nach Namen oder Telefonnummer öffnet.
- Ein **Stiftsymbol** auf jeder Karte eines Haushaltsmitglieds, um das [Profil der Person zu bearbeiten](../check-in/household-review.md#editing-a-profile-manned-stations) – Name, Geburtsdatum, Mobilnummer, E-Mail und Notizen für Namensschilder.
- Die Schaltflächen **Eltern rufen** und **Etiketten erneut drucken** auf dem Bildschirm zum Auschecken.

Der Schalter gilt nur für dieses Tablet und bleibt nach Neustarts erhalten. Tippen Sie auf die Zeile oder den Schalter, um ihn umzuschalten; die Änderung wirkt, sobald der Suchbildschirm das nächste Mal angezeigt wird.

:::tip
Eine übliche Einrichtung sind ein oder zwei Selbstbedienungs-Terminals im Foyer und eine besetzte Station am Check-in-Tisch der Kinder für das Auschecken, Fragen und verlorene Etiketten.
:::

## Am Scanner starten {#starting-on-the-scanner}

Schalten Sie **Am Scanner starten** an einer Station ein, an der die meisten Familien sich zuerst [auf ihrem Telefon einchecken](../../b1-church/checkin/self-checkin.md) und nur Etiketten gedruckt bekommen müssen. Der Suchbildschirm öffnet sich direkt mit dem Kamera-Scanner und bleibt dort, nachdem die Etiketten jeder Familie gedruckt wurden. Einzelheiten stehen unter [Einen Check-in-Code per Telefon scannen](../check-in/scanning-codes.md#starting-on-the-scanner).

## Abmelden {#logging-out}

1. Öffnen Sie die Admin-Einstellungen und tippen Sie auf **Abmelden**.
2. Eine Bestätigung **Geheimmenü** fragt **Sind Sie sicher, dass Sie sich abmelden möchten?** Tippen Sie auf **Abmelden**, um zu bestätigen, oder auf **Abbrechen**, um angemeldet zu bleiben.

Das Abmelden entfernt die gespeicherte Anmeldung, die Auswahl der Gemeinde und die Kiosk-PIN und führt zurück zum [Anmeldebildschirm](./logging-in.md). Die Auswahl des Druckers sowie die Einstellungen **Besetzter Stationsmodus** und **Am Scanner starten** bleiben auf dem Tablet erhalten, sodass Sie den Drucker nach der erneuten Anmeldung nicht neu einrichten müssen.

:::warning
Melden Sie sich nur ab, wenn Sie das Konto oder die Gemeinde wechseln müssen. Ein abgemeldeter Kiosk braucht die E-Mail-Adresse des Kontos, das Passwort und gegebenenfalls einen Zwei-Faktor-Code, bevor er jemanden einchecken kann.
:::

## Was auf dem Tablet gespeichert wird

| Element | Wo es festgelegt wird | Gelöscht durch |
|---|---|---|
| Anmeldetoken (nicht Ihr Passwort) | [Anmeldung](./logging-in.md) | Abmelden |
| Ausgewählte Gemeinde und ihr Logo | Auswahl der Gemeinde | Abmelden |
| Kiosk-PIN und Sperre | Admin-Einstellungen | Abmelden |
| Ausgewählter Drucker | [Druckereinstellungen](./printer-setup.md) | Auswahl von **Kein Drucker** |
| Besetzter Stationsmodus, Am Scanner starten | Admin-Einstellungen | Ausschalten des Schalters |
| Zwischengespeicherte Etikettenvorlagen und Kiosk-Design | Automatisch heruntergeladen | Bei jedem Laden aktualisiert |

## Verwandte Artikel

- [Anmeldung](./logging-in.md) -- Anmelden und eine Gemeinde auswählen
- [Druckereinrichtung](./printer-setup.md) -- Einen Etikettendrucker auswählen und testen
- [Auschecken & Kindersicherheit](../check-in/checking-out.md) -- Die Werkzeuge der besetzten Station
- [Kioskanzeige, Leerlaufbildschirm und Sprache](./kiosk-display.md) -- Die gemeindeweiten Einstellungen, die dieser Kiosk berücksichtigt
