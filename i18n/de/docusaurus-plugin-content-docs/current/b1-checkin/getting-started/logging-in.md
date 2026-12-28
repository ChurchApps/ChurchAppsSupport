---
title: "Anmeldung bei B1 Church Checkin"
sidebar_label: "Anmeldung"
description: "Melden Sie sich mit Ihrem ChurchApps-Konto in der Kiosk-App B1 Church Checkin an, geben Sie bei Bedarf einen Zwei-Faktor-Code ein, wählen Sie Ihre Kirche aus und erfahren Sie mehr über die automatische Anmeldung am Check-in-Tablet."
---

# Anmeldung

<div class="article-intro">

Bevor der Kiosk für den Check-in genutzt werden kann, müssen Sie sich mit einem ChurchApps-Konto anmelden, das Zugriff auf Ihre Kirche hat. Diese Seite behandelt den Anmeldevorgang beim ersten Mal, Zwei-Faktor-Codes, die Kirchenauswahl, das Verhalten der automatischen Anmeldung und den Link zur Datenschutzerklärung.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie B1 Church Checkin auf Ihrem iPad oder Android-Tablet (siehe [Erste Schritte](./index.md))
- Halten Sie Ihre E-Mail-Adresse und Ihr Passwort für das ChurchApps-Konto bereit
- Das Konto benötigt die Berechtigung **Checkin** (oder **Anwesenheit bearbeiten**) in Ihrer Kirche. Ein Administrator fügt sie in B1 Admin unter **Einstellungen > Rollen** hinzu – siehe [Check-in-Kiosk-Konten](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Erstmalige Anmeldung

1. Öffnen Sie die App B1 Church Checkin. Nach dem Startbildschirm sehen Sie die Karte **Willkommen zurück** mit dem Logo von B1 Church Checkin.
2. Geben Sie Ihre **E-Mail-Adresse** in das Feld **E-Mail** ein.
3. Geben Sie Ihr **Passwort** in das Feld **Passwort** ein. Tippen Sie auf das Augensymbol, um Ihre Eingabe ein- oder auszublenden.
4. Tippen Sie auf **Login**.

Die App überprüft Ihre Zugangsdaten und meldet Sie an. Ist ein Feld leer oder die E-Mail-Adresse ungültig, zeigt das Feld eine Meldung wie **Bitte geben Sie Ihre E-Mail-Adresse ein**. Wenn E-Mail-Adresse oder Passwort falsch sind, erscheint der Hinweis **Anmeldung fehlgeschlagen.**, und die Karte wackelt.

### Zwei-Faktor-Codes

Wenn für das Konto die [Zwei-Faktor-Anmeldung](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktiviert ist, wechselt die Karte zu **Geben Sie den 6-stelligen Code aus Ihrer Authenticator-App oder einen Ihrer Backup-Codes ein.** Geben Sie den Code in das Feld **Code oder Backup-Code** ein und tippen Sie erneut auf **Login**. Ein falscher Code zeigt **Dieser Code hat nicht funktioniert. Bitte versuchen Sie es erneut.**; tippen Sie auf **Zurück**, um zu den Feldern für E-Mail-Adresse und Passwort zurückzukehren.

Diesen Code benötigen Sie nur bei der ersten Anmeldung; danach bleibt der Kiosk angemeldet.

:::info
Dies sind dieselbe E-Mail-Adresse und dasselbe Passwort, die Sie für B1 Admin oder ein anderes ChurchApps-Produkt verwenden. Für den Check-in-Kiosk benötigen Sie kein separates Konto, auch wenn viele Kirchen ein eigenes Kiosk-Konto mit nur der Berechtigung **Checkin** anlegen.
:::

### Datenschutzerklärung

Unterhalb der Schaltfläche **Login** steht auf der Karte **Mit der Anmeldung bestätige ich, dass ich die Datenschutzerklärung gelesen habe**. Tippen Sie auf **Datenschutzerklärung**, um die Datenschutzerklärung von ChurchApps in der App zu öffnen; tippen Sie auf den Zurück-Pfeil, um zur Anmeldeseite zurückzukehren. Die Versionsnummer der App wird unter der Karte angezeigt.

## Kirche auswählen {#selecting-your-church}

Nach einer erfolgreichen Anmeldung listet der Bildschirm **Kirche auswählen** die Kirchen, in denen Ihr Konto die Berechtigung **Checkin** oder **Anwesenheit bearbeiten** besitzt. Kirchen, in denen Sie nur andere Berechtigungen haben, werden ausgeblendet. Jede Kirche wird mit Namen und Logo angezeigt (sofern in B1 Admin ein Logo hinterlegt wurde).

- Wenn Ihr Konto nur **mit einer Kirche** verknüpft ist, sehen Sie trotzdem den Auswahlbildschirm. Tippen Sie auf Ihre Kirche, um fortzufahren.
- Wenn Ihr Konto mit **mehreren Kirchen** verknüpft ist, tippen Sie auf die Kirche, die dieser Kiosk bedienen soll. Bei mehr als acht Kirchen erscheint über der Liste ein Suchfeld **Suchen**, mit dem Sie nach Namen filtern können.
- Qualifiziert sich **keine Kirche**, zeigt der Bildschirm **Kein Check-in-Zugriff** – *Ihr Konto benötigt die Berechtigung Check-in, um diesen Kiosk zu betreiben. Bitten Sie Ihren Kirchenadministrator, sie einer Ihrer Rollen hinzuzufügen.* Tippen Sie auf **Logout**, lassen Sie die Berechtigung hinzufügen und melden Sie sich erneut an.

Sobald Sie eine Gemeinde auswählen, lädt die App das Logo und die Erscheinungsbild-Einstellungen dieser Gemeinde. Hat dieses Tablet noch keine Kiosk-PIN, fragt der Bildschirm **Admin-PIN festlegen** nach einer 4- bis 6-stelligen PIN (siehe [Das Terminal mit einer PIN schützen](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Danach öffnet die App die [Gottesdienst-Auswahl](../check-in/selecting-service.md). Das Logo Ihrer Gemeinde erscheint danach in der Kopfzeile aller weiteren Bildschirme; siehe [Kioskanzeige, Ruhebildschirm und Sprache](./kiosk-display.md).

Schlägt das Laden der Kirche fehl, erscheint die Meldung **Gottesdienste konnten nicht geladen werden.**; prüfen Sie die Verbindung und tippen Sie erneut auf die Kirche.

## Automatische Anmeldung bei späteren Besuchen

Nach der ersten erfolgreichen Anmeldung speichert die App ein sicheres Anmeldetoken und Ihre gewählte Kirche auf dem Tablet. Ihr Passwort wird nicht gespeichert. Beim Start zeigt der Startbildschirm seinen Fortschritt an – **Suche nach Updates...**, **Anmeldung...**, **Kirchendaten werden geladen...** –, danach gilt Folgendes:

- Die App meldet Sie mit dem gespeicherten Token wieder an.
- Die gespeicherte Kirche wird wiederhergestellt und Sie gelangen direkt zum **Gottesdienst-Bildschirm** (oder zuerst zu **Admin-PIN festlegen**, wenn das Tablet keine PIN hat).
- Haben Sie sich früher angemeldet, aber nie eine Kirche gewählt, kehrt die App zum Bildschirm **Kirche auswählen** zurück.
- Ist die gespeicherte Anmeldung nicht mehr gültig oder hat das Tablet keine Verbindung, kehrt die App zur **Anmeldeseite** zurück. Sobald die Verbindung wieder steht, meldet Sie das Schließen und erneute Öffnen der App in der Regel ohne erneute Eingabe an.

Ein Tablet, das [als verwaltete Station registriert](./admin-settings.md#registering-a-managed-station) ist, meldet sich mit seiner Stationsregistrierung an statt mit einem Mitarbeiterkonto. Wurde die Station in B1 Admin widerrufen, öffnet die App den Anmeldebildschirm; melden Sie sich mit einem Mitarbeiterkonto an und registrieren Sie das Tablet erneut, wenn es weiter als Station laufen soll.

:::tip
Da sich der Kiosk automatisch anmeldet, müssen Sie Ihre Zugangsdaten nur einmal bei der Ersteinrichtung eingeben. Danach können Sie das Tablet einschalten und es ist sofort einsatzbereit.
:::

## Eigenen B1-Server verwenden {#using-your-own-b1-server}

Überspringen Sie diesen Abschnitt, sofern Ihre Gemeinde nicht [einen eigenen B1-Server betreibt](../../developer/deployment/docker.md). Die App verbindet sich mit den Standardservern von ChurchApps, sofern Sie das nicht ändern.

1. Tippen Sie auf dem Anmeldebildschirm unter der Anmeldekarte auf **Server**. Auf einem bereits angemeldeten Tablet öffnen Sie die [Admin-Einstellungen](./admin-settings.md) und tippen auf **Server**.
2. Geben Sie Ihre **Server address** ein, zum Beispiel `https://church.example.org/api`. Sie muss eine `https://`-Adresse mit einem Zertifikat sein, dem das Tablet vertraut. Sie können `https://` weglassen; wenn Sie nur die Adresse Ihrer Website eingeben, versucht die App zusätzlich, sie mit `/api` am Ende zu verwenden.
3. Tippen Sie auf **Connect**. Die App prüft, ob unter dieser Adresse ein B1-Server antwortet.
4. Wenn das Tablet angemeldet war oder noch eine PIN hat, warnt ein Fenster **Change servers?**, dass *This station will sign out and clear its PIN and waiting lists.* Tippen Sie auf **Change server**, um fortzufahren.
5. Melden Sie sich mit einem Konto auf Ihrem eigenen Server an.

Die verwendete Adresse wird auf dem Anmeldebildschirm neben **Server** angezeigt. Um zurückzugehen, öffnen Sie denselben Bildschirm und tippen Sie auf **Use the standard server**.

| Meldung | Was zu tun ist |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | Die Adresse ist ungültig oder beginnt mit `http://`. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | Es hat niemand geantwortet. Prüfen Sie die Adresse, den Server und das WLAN des Tablets. |
| **That address answered, but it isn't a B1 server.** | Eine Website hat geantwortet, aber nicht die B1-API. Geben Sie den Pfad zur API an, meist `/api`. |

:::info
- Der [QR-Code zur Gästeregistrierung](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) wird auf einem Tablet mit einer eigenen Serveradresse nicht angezeigt, da die App die Adresse Ihrer Mitgliederseite nicht kennt. Ehrenamtliche können trotzdem am Kiosk [Gäste hinzufügen](../check-in/adding-guests.md).
- Wenn Sie **Server** nicht sehen, aktualisieren Sie B1 Church Checkin über den App Store.
:::

## Administratoreinstellungen

Die Administratoreinstellungen sind hinter dem Kirchenlogo verborgen: Tippen Sie **siebenmal** schnell hintereinander auf das **Kirchenlogo** und geben Sie die Kiosk-PIN ein, falls eine festgelegt ist. Von dort aus können Sie den Stationsmodus wählen (Selbst-Check-in, Assistierter Check-in oder Auschecken), den Gottesdienst oder den Drucker ändern, Stationsdiagnosen ausführen, die PIN ändern, die Scanner-Kamera wählen, mit dem Scanner beginnen, das Tablet als verwaltete Station registrieren, den Server ändern oder sich abmelden. Alle Optionen finden Sie unter [Admin-Einstellungen und Kiosk-PIN](./admin-settings.md).

:::warning
Beim Abmelden werden die gespeicherte Anmeldung, die Kirchenauswahl und die Kiosk-PIN gelöscht. Um den Kiosk erneut zu nutzen, müssen Sie E-Mail-Adresse und Passwort erneut eingeben. Melden Sie sich nur ab, wenn Sie das Konto wechseln oder den Kiosk neu konfigurieren möchten.
:::

## Nächste Schritte

Nach der Anmeldung können Sie einen [Drucker einrichten](./printer-setup.md), eine [Kiosk-PIN festlegen](./admin-settings.md#protecting-the-kiosk-with-a-pin) oder direkt zum [Check-in-Ablauf](../check-in/index.md) übergehen.

## Verwandte Artikel

- [Admin-Einstellungen und Kiosk-PIN](./admin-settings.md)
- [Check-in-Kiosk-Konten](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Fehlerbehebung und Offline-Verhalten](./troubleshooting.md)
