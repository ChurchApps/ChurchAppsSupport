---
title: "Selbst-Hosting mit Docker"
description: "Installieren und verwalten Sie B1Admin, das Mitgliederportal und die API auf Ihrem eigenen Linux-Server."
---

# Selbst-Hosting mit Docker

Betreiben Sie B1Admin, das Mitgliederportal und die API auf einem Linux-Rechner, den Sie selbst verwalten, etwa einem Heimserver, Büroserver oder VPS. Der Installer richtet Docker, die Anwendungen, automatisches HTTPS und nächtliche Sicherungen ein. Der Stack verwendet SQLite und benötigt keinen separaten Datenbankserver.

## Installation {#install}

Der einfache Installationsweg unterstützt **Omarchy** und **Ubuntu 24.04**. Öffnen Sie auf dem Server ein Terminal und führen Sie aus:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

Der Installer erkennt das Betriebssystem und installiert Docker und die ChurchApps-Dienste. Auf jedem anderen Linux-System stoppt er bei Ausführung mit `sudo` mit **Die automatische Einrichtung unterstützt Omarchy und Ubuntu.** Auf diesen Systemen installieren Sie Docker Engine mit Compose v2.24.4 oder neuer selbst und folgen den manuellen Schritten im [B1Admin-Leitfaden](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Die Installation wird in `/opt/b1church` abgelegt. Die Ports 80 und 443 sind standardmäßig auf allen IPv4-Schnittstellen offen. Verwenden Sie Ihre Firewall, um festzulegen, welche Geräte den Server erreichen können.

Wenn die Installation abgeschlossen ist, gibt sie einen privaten Einrichtungslink aus. Öffnen Sie diesen Link in einem Browser auf demselben Computer, auf dem Sie den Installer ausgeführt haben, und registrieren Sie sich innerhalb von 30 Minuten. Das erste Konto, das über diesen Link erstellt wird, wird zum Serveradministrator. Bewahren Sie den vollständigen Link privat auf, einschließlich alles nach `#`. Läuft der Link ab, bevor die Registrierung erfolgt, führen Sie auf dem Server `sudo b1 setup-link` aus, um einen neuen zu erstellen.

Sie können sich mit einer E-Mail-Adresse wie `alex@gmail.com` registrieren, ohne einen Mailserver einzurichten. Die Adresse dient als Anmeldename. Ohne ausgehende E-Mail sind Passwort-Zurücksetzungs-E-Mails, Einladungen und die Adressbestätigung nicht verfügbar. In-App-Benachrichtigungen funktionieren weiterhin. Richten Sie bei Bedarf später einen eigenen SMTP-Dienst für den E-Mail-Versand ein.

Der Installer benötigt ausgehenden Internetzugang, um die Version und die Docker-Images herunterzuladen. Bibellesen und -suche nutzen die ChurchApps-API. Zum Installieren ist kein API-Schlüssel und kein Konto erforderlich.

### Serveradministratorzugriff erteilen {#grant-server-admin-access}

Wenn Sie sich über die normale Anmeldeseite registriert haben, gewährt Ihnen das Anlegen einer Gemeinde keinen Serverzugriff. Um vollen Zugriff auf alle Gemeinden zu erteilen, bestätigen Sie die Konto-ID und die Anmeldeadresse auf der Profilseite des vorgesehenen Administrators. Ersetzen Sie beide Platzhalter im folgenden Befehl und lassen Sie den Administrator sich erneut anmelden.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Eine Domain verwenden {#use-a-domain}

Sie können den Server bereits im lokalen Netzwerk nutzen. Für den Zugriff aus dem Internet benötigen Sie eine feste öffentliche IP-Adresse, einen DNS-**A**-Eintrag wie `church.example.org`, der auf diese Adresse zeigt, und Sie müssen die TCP-Ports 80 und 443 an Router und Firewall freigeben. Einen AAAA-Eintrag fügen Sie nur hinzu, wenn IPv6 konfiguriert und erreichbar ist. Der mitgelieferte Caddy-Dienst besorgt und erneuert HTTPS-Zertifikate automatisch, sobald das DNS auf den Server zeigt und die Ports erreichbar sind.

**Bei einer neuen Installation** ersetzen Sie die Beispieldomain und verwenden Sie stattdessen diesen Befehl anstelle des Basis-Installationsbefehls.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Bei einer bestehenden Installation** bearbeiten Sie die folgenden Einträge in `/opt/b1church/.env`. Bewahren Sie die Datei privat auf, da sie Geheimnisse enthält.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Führen Sie `sudo docker compose up -d --no-build` in `/opt/b1church` aus, um die Änderungen zu übernehmen. Prüfen Sie das Zertifikat und melden Sie sich von einem anderen Gerät unter `https://church.example.org/admin/` an.

## Push-Benachrichtigungen {#push-notifications}

Um Web-Push zu aktivieren, erzeugen Sie auf dem Server ein VAPID-Schlüsselpaar.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Speichern Sie beide Schlüssel in den Web-Push-Einstellungen und halten Sie den privaten Schlüssel geheim. Clients müssen den passenden öffentlichen Schlüssel verwenden. Andere Integrationen wie SMTP, Pexels, YouTube, Vimeo und reCAPTCHA sind optional. Verwenden Sie beim Eingeben von Zugangsdaten HTTPS oder localhost.

## Daten, Sicherungen und Dateispeicher {#data-backups-and-file-storage}

Die Installation bewahrt Anwendungsdaten, hochgeladene Dateien, Geheimnisse und Sicherungen in Docker-Volumes und im privaten Installationsverzeichnis auf. Der Befehl `sudo b1 backup` erstellt einen prüfsummengesicherten Snapshot mit Datenbanken, Dateien, Schlüsseln und Einstellungen. Bewahren Sie eine verschlüsselte Kopie außerhalb des Servers auf. Anleitungen zu Sicherung und Wiederherstellung finden Sie im [B1Admin-Leitfaden](https://github.com/ChurchApps/B1Admin/blob/main/README.md).

## Den Server verwalten {#manage-the-server}

Öffnen Sie in Ihrer eigenen B1Admin-Website **Server Admin → Host-Verwaltung**, um den Status zu prüfen, Integrationen zu konfigurieren, Sicherungen zu planen oder auszuführen, einen Snapshot wiederherzustellen, ein Upgrade durchzuführen oder zurückzusetzen. Wenn Admin während der Wartung die Verbindung verliert, verbinden Sie sich erneut und prüfen Sie den Status, bevor Sie es erneut versuchen. Wiederherstellen oder Zurücksetzen verwirft Änderungen, die nach dem Snapshot vorgenommen wurden.

Sie können diese Befehle auch in einem Terminal auf dem Server ausführen.

| Aufgabe | Befehl |
| --- | --- |
| Zustand, Speicherplatz und Sicherungen prüfen | `sudo b1 doctor` |
| Version und laufende Dienste prüfen | `sudo b1 status` |
| Auf die aktuelle stabile Version aktualisieren | `sudo b1 update` |
| Dienste neu starten | `sudo b1 restart` |
| Ein Passwort lokal zurücksetzen | `sudo b1 reset-password` |
| Vor der Registrierung durch andere einen neuen Einrichtungslink erstellen | `sudo b1 setup-link` |
| Eine Sicherung erstellen | `sudo b1 backup` |
| Auf den neuesten Snapshot zurücksetzen | `sudo b1 rollback` |
| Eine Sicherung wiederherstellen | `sudo b1 restore` |
| ChurchApps deinstallieren und Ihre Daten behalten | `sudo b1 uninstall` |

Ein Upgrade erstellt zuerst eine Sicherung. Nächtliche Sicherungen laufen standardmäßig um 3 Uhr morgens Serverzeit. Ihren Status prüfen Sie mit `sudo b1 doctor`. Für eine zweite Kopie binden Sie ein verschlüsseltes Laufwerk ein und erstellen ein privates Verzeichnis, das root gehört, mit den Berechtigungen `700`. Führen Sie `sudo b1 backup-target /mnt/backup/churchapps` mit Ihrem Verzeichnispfad aus und danach `sudo b1 backup`. Die Verschlüsselung übernimmt das Ziel.

Die Deinstallation fragt `Continue with uninstall? [y/N]`. Drücken Sie die Eingabetaste, um abzubrechen, oder geben Sie `y` oder `yes` ein, um fortzufahren. Dabei werden ChurchApps gestoppt und deren Container und Systemdienste entfernt. Ihre Daten, hochgeladenen Dateien, Einstellungen und Sicherungen bleiben erhalten.

### Auf einem neuen Server wiederherstellen {#restore-on-a-new-server}

Binden Sie eine vertrauenswürdige Sicherung auf einem neuen Server mit leerem Docker-Speicher ein. Ersetzen Sie den Beispielpfad durch das Snapshot-Verzeichnis. Verwenden Sie nur Sicherungen, denen Sie vertrauen, da sie ausführbare Dateien und Zugangsdaten enthalten.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Richten Sie auf dem neuen Server einen eigenen Sicherungsplan oder ein externes Ziel erneut ein. Prüfen Sie Anmeldung und hochgeladene Dateien, bevor Sie den Datenverkehr auf den neuen Server umleiten.

## Bestehende Installationen {#mysql-installations}

**MySQL-Installationen** benötigen eine separate Migration. Der aktuelle Installer konvertiert keine MySQL-Datenbanken. Lassen Sie die alte Bereitstellung, die Volumes und die Sicherungen unverändert.

Für eine **frühere Standard-SQLite-Installation** in `/opt/b1church` erstellen Sie vor der Migration eine unabhängige Sicherung. Individuelle Compose-Overlays erfordern einen eigenen Plan.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Optionale Check-in- und Transfer-Websites {#optional-clients}

Ein Quellcode-Build kann auch den Web-Kiosk B1Checkin und das Import-/Export-Werkzeug B1Transfer als eigene Websites auf demselben Server ausführen. Fügen Sie `--checkin`, `--transfer` oder beides dem Installationsbefehl hinzu. Diese Optionen schalten die Installation auf einen Quellcode-Build um, der mehr Zeit und Speicher benötigt (der Installer warnt unterhalb von etwa 6 GB RAM), und sie lassen sich nicht mit `--version` kombinieren.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Option | Lokale Adresse | Mit `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Erstellen Sie für jede aktivierte Subdomain einen DNS-Eintrag, der auf denselben Server zeigt. Der Installer gibt die Adresse jeder Website am Ende aus. In B1Admin zeigt **Einstellungen** danach Links zu **Import/Export** und **B1Checkin** für die aktivierten Websites an. Jede Website hat ihre eigene Anmeldung; Links übertragen Ihre B1Admin-Sitzung nicht. Alle Daten bleiben in den bestehenden API-Volumes. Um die Websites einer bestehenden Installation hinzuzufügen, siehe die [Anleitung für optionale Clients](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer kann auch eigenständig gebaut und gehostet werden, und zwar gegen jede beliebige ChurchApps-API. Siehe [B1Transfer selbst hosten](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

Die App B1 Church Checkin aus den App-Stores kann ohne separaten Build ebenfalls Ihren Server nutzen. Geben Sie auf dem Tablet Ihre API-Adresse ein, etwa `https://church.example.org/api`. Siehe [Eigenen B1-Server verwenden](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Absturzberichte der App gehen weiterhin an ChurchApps, und Updates kommen weiterhin aus den App-Stores und von ChurchApps. Nutzen Sie daher die Seite `--checkin` oder einen eigenen Build, wenn eine Station ausschließlich Ihr Netzwerk kontaktieren darf.

## Lessons.church-API {#lessons-api}

Der Installer enthält Lessons.church nicht. Um Ihre eigene LessonsApi zu betreiben, bauen Sie deren Docker-Image aus dem [LessonsApi-Repository](https://github.com/ChurchApps/LessonsApi) und geben ihm dieselben Schlüsseldateien `jwt` und `encryption`, die Ihre ChurchApps-API verwendet, damit Anmeldungen über beide funktionieren. Sie speichert ihre SQLite-Datenbank und hochgeladenen Dateien auf einem dauerhaften `/data`-Volume; beim ersten Start wird eine leere Datenbank angelegt, bei späteren Starts aktualisiert. Betreiben Sie je Datenbank einen Container, stoppen Sie ihn, bevor Sie das Volume für eine Sicherung kopieren, und setzen Sie `CONTENT_ROOT` auf die öffentliche HTTPS-Adresse ihres `/content`-Pfads, wenn sie hinter einem Reverse-Proxy steht. Das Image enthält keine Lehrplan- oder Bibeldaten; laden Sie abspielbereite Videodateien hoch. Die Befehle finden Sie in der README des Repositorys.

## Aus einem lokalen Quellcode bauen {#building-from-source}

Für Entwicklungsbuilds siehe den [B1Admin-Betriebsleitfaden](https://github.com/ChurchApps/B1Admin/blob/main/README.md) und die [Anleitung für optionale Clients](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Notieren Sie die Quellrevisionen, die Sie bauen, damit Sie die Images bei einer Wiederherstellung neu erstellen können.

## Fehlerbehebung

- Meldet der Installer, dass Ports belegt sind, ermitteln Sie mit `sudo ss -ltnp` den Dienst auf den Ports 80 oder 443.
- Startet HTTPS nicht, prüfen Sie, ob der DNS-Eintrag auf den Server zeigt und ob die TCP-Ports 80 und 443 ihn erreichen. Protokolle prüfen Sie mit `sudo b1 logs caddy`.
- Prüfen Sie den Status von Diensten und Sicherungen mit `sudo b1 doctor` und sehen Sie aktuelle Protokolle mit `sudo b1 logs` ein.
- Schlägt ein Upgrade fehl, prüfen Sie `sudo b1 status`. Stellen Sie bei Bedarf den neuesten Snapshot mit `sudo b1 rollback` wieder her.
