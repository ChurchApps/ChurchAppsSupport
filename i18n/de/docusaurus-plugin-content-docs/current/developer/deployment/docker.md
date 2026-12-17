---
title: "Selbst-Hosting mit Docker"
description: "Installieren Sie eine private Instanz von B1 Admin, des Mitgliederportals und der API auf Ihrem eigenen Rechner mit Docker und integriertem SQLite-Speicher und aktualisieren und sichern Sie sie anschließend mit dem Befehl b1."
---

# Selbst-Hosting mit Docker

<div class="article-intro">

Betreiben Sie Ihre eigene, private Instanz von B1 Admin, des B1-Mitgliederportals und der Website sowie der API auf jedem Rechner mit Docker -- einem Heimserver, einem kleinen VPS oder einem Gerät vor Ort. Ein Befehl installiert alles, ein Befehl aktualisiert es, und jede Aktualisierung legt zuerst eine Sicherung an. Die Daten werden in SQLite-Dateien gespeichert, daher muss kein Datenbankserver betrieben werden. Das Selbst-Hosting befindet sich in der Beta.

</div>

## Schnellstart

<div class="prereqs">
<h4>Was Sie benötigen</h4>

- Ein Linux-Rechner (oder macOS / Windows mit WSL oder Git Bash -- der Helfer `b1` ist ein Bash-Skript) mit [Docker Engine](https://docs.docker.com/engine/install/) und Compose v2.24.4 oder neuer (in Docker Desktop enthalten)
- Etwa 2 GB RAM und 5 GB Speicherplatz für den Betrieb; mehr von beidem, während die Images gebaut werden
- Ausgehender HTTPS-Zugriff. Bibellesen und -suche nutzen die ChurchApps-API
- Für eine öffentliche Website: einen Domainnamen, der auf den Rechner zeigt, wobei die Ports 80 und 443 erreichbar sein müssen

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Lassen Sie `--domain` weg, um auf `http://localhost` zu laufen. Der Installer legt einen Ordner `b1church` an, schreibt eine `.env`, baut die Images für die API, B1 Admin und B1App aus dem Quellcode auf GitHub und wartet, bis die API meldet, dass sie gesund ist. Führen Sie ihn aus einem Verzeichnis aus, das noch keinen Ordner `b1church` enthält. Die API legt beim ersten Start ihre Datenbankdateien und privaten Schlüssel an.

Sobald eine passende SQLite-Version veröffentlicht ist, können Sie vorgefertigte Images installieren, statt sie zu bauen, indem Sie `--version X.Y.Z` angeben. Die älteren `stable`-Images gehören zur vorherigen MySQL-Version und funktionieren mit diesem Installer nicht.

Wenn der Vorgang abgeschlossen ist:

1. Öffnen Sie **https://church.example.org/admin** (oder http://localhost/admin) und klicken Sie auf **Register**.
2. Folgen Sie den Hinweisen in der Anwendung, um Ihre erste Gemeinde anzulegen. Ihnen gehört diese Gemeinde. Ihre Website und das Mitgliederportal sind unter **https://church.example.org/** live, sobald die Gemeinde existiert.
3. Wenn Sie die Werkzeuge des **Server Admin** benötigen, [erteilen Sie sich selbst Serverzugriff](#grant-server-admin-access).

:::warning
Solange Sie [E-Mail](#configuration) nicht eingerichtet haben, kann jeder, der die Seite erreicht, sich mit einer beliebigen Adresse registrieren, weil der Server keine Nachricht zur Prüfung senden kann. Halten Sie einen neuen Server hinter einer Firewall, während Sie E-Mail und Zugriff einrichten.
:::

Alles läuft hinter einer einzigen Domain:

| Pfad | Dienst |
|------|--------|
| `/` | B1App — Website der Gemeinde und Mitgliederportal |
| `/admin` | B1Admin — Dashboard für Mitarbeitende |
| `/api` | API, hochgeladene Dateien und der Live-Updates-WebSocket |

HTTPS ist automatisch: Der mitgelieferte [Caddy](https://caddyserver.com/)-Proxy besorgt und erneuert ein Let's-Encrypt-Zertifikat für die Domain aus `.env`. Nur die Ports 80 und 443 sind nach außen geöffnet. Eine Installation auf `localhost` akzeptiert Verbindungen nur vom selben Rechner.

### Serveradministratorzugriff erteilen {#grant-server-admin-access}

Durch die Registrierung wird niemand Serveradministrator, auch nicht das erste Konto. Erteilen Sie den Zugriff auf dem Rechner, auf dem Docker läuft, mit der Benutzer-ID und E-Mail-Adresse der Person. Listen Sie zuerst die Konten auf, um die ID zu finden, und bestätigen Sie direkt bei der Person, dass das Konto ihr gehört:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Erteilen Sie dann den Zugriff:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Die Person meldet sich ab und wieder an. Danach erscheint für sie die Seite **Server Admin**.

## Der Befehl `b1`

Der Installer legt ein Skript `deploy/b1` neben `docker-compose.yml` ab. Im täglichen Betrieb brauchen Sie nur dieses:

| Befehl | Was er tut |
|---------|--------------|
| `./deploy/b1 upgrade` | Ein Backup erstellen, den neuesten Quellcode bauen (oder die konfigurierte Version laden), neu starten und prüfen, ob die API gesund ist |
| `./deploy/b1 upgrade X.Y.Z` | Dasselbe für eine bestimmte veröffentlichte Version. Nicht für Installationen aus dem Quellcode |
| `./deploy/b1 backup` | Datenbanken, hochgeladene Dateien, Schlüssel und `.env` in `backups/<timestamp>-<id>/` speichern. Die API hält dabei kurz an |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Alle aktuellen Daten, Dateien, Schlüssel und Einstellungen durch eine Sicherung ersetzen |
| `./deploy/b1 rollback` | Stellt die neueste Sicherung wieder her, einschließlich der Version, zu der sie gehört |
| `./deploy/b1 status` | Installierte Version und Zustand der Container |
| `./deploy/b1 logs api` | Protokolle eines Dienstes live verfolgen |

Veröffentlichte Versionen sind ein einziges, nummeriertes Paket, sodass die drei Images immer zusammenpassen. Die Versionshinweise finden Sie unter [B1Admin-Versionen](https://github.com/ChurchApps/B1Admin/releases).

## Konfiguration {#configuration}

Alle Einstellungen stehen in `.env` neben `docker-compose.yml`. Der Installer füllt die Pflichtwerte aus:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # Was Caddy ausliefert; http://localhost bei einer lokalen Installation
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # Wie Browser und E-Mails die Seite erreichen

# E-Mail — dringend empfohlen; ohne sie können Mitglieder ihre Passwörter nicht selbst zurücksetzen
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Nach dem Bearbeiten der `.env` wenden Sie sie mit `docker compose up -d --no-build` an. Die Web-Apps ermitteln, welche API sie ansprechen sollen, anhand der Adresse im Browser. Ein Wechsel der Domain erfordert daher nur die Aktualisierung von `SITE_ADDRESS` und `PUBLIC_URL` und einen Neustart -- kein neues Bauen.

:::warning
Die API bewahrt ihre Anmelde- und Verschlüsselungsschlüssel auf dem Volume `api-keys` auf, nicht in `.env`. Der Verschlüsselungsschlüssel schützt die gespeicherten Zugangsdaten für Zahlungsgateways und Speicher; geht er verloren, lassen sie sich nicht mehr lesen. `./deploy/b1 backup` enthält die Schlüssel und Ihre `.env`, behandeln Sie daher jede Sicherung als geheim.
:::

### Später auf eine Domain umziehen

Wenn Sie auf `localhost` installiert haben und die Instanz später öffentlich machen möchten: Zeigen Sie das DNS auf den Rechner, setzen Sie in `.env` `DOMAIN`, `SITE_ADDRESS` (die blanke Domain), `PUBLIC_URL` (`https://` + Domain) und `B1_BIND_ADDRESS=0.0.0.0`, und führen Sie danach `docker compose up -d --no-build` aus. Caddy holt das Zertifikat bei der ersten Anfrage.

## E-Mail, Spenden, Multi-Site und Integrationen

Diese verwenden dieselben Umgebungsvariablen wie eine Railway-Installation, gesetzt in `.env` statt im Railway-Dashboard:

- **[E-Mail / SMTP](./railway-template.md#1-email-highly-recommended)** — Anleitungen für die Anbieter Resend, Brevo und Gmail
- **[Multi-Site](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — beliebig viele Gemeinden pro Instanz. `/` liefert die Gemeinde, deren Slug `DEFAULT_CHURCH_SLUG` ist (die erste Gemeinde heißt `church`); richten Sie zusätzliche Domains auf den Rechner und ordnen Sie sie in B1Admin unter **Einstellungen → Domains** zu
- **[Online-Spenden](./railway-template.md#4-online-giving-stripe--paypal)** — pro Gemeinde in der Administrationsoberfläche konfiguriert
- **[Optionale Integrationen](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Bibelabfragen benötigen keinen Schlüssel; der Server liest sie von der ChurchApps-API
- **[Push-Benachrichtigungen](#push-notifications)** — `WEB_PUSH_*`; der Installer lässt diese leer, sodass Push deaktiviert bleibt, bis Sie sie ergänzen

Einladungen und andere E-Mails, die von der Gemeinde versendet werden, sind auf einer selbst betriebenen Instanz automatisch aktiviert (der gehostete Dienst schaltet sie erst nach einer manuellen Prüfung frei, um seinen Ruf als Absender zu schützen).

## Push-Benachrichtigungen {#push-notifications}

Browser- und mobile Web-Push bleiben aus, bis der Server ein VAPID-Schlüsselpaar hat. Der Installer erzeugt keines. Bis Sie es ergänzen, zeigt die Seite Benachrichtigungen der mobilen Web-App an, dass Push für die Website nicht aktiviert ist.

1. Erzeugen Sie ein Schlüsselpaar. Dafür genügt Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Tragen Sie die beiden Werte in `.env` ein. `WEB_PUSH_SUBJECT` ist optional und ist die Kontaktadresse, die die Push-Dienste sehen:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Übernehmen Sie die Werte:

   ```bash
   docker compose up -d --no-build
   ```

4. Zur Kontrolle öffnen Sie in B1Admin **Server Admin → Server Health** (dafür ist [Serveradministratorzugriff](#grant-server-admin-access) nötig). Beide Web-Push-Schlüssel sollten als konfiguriert angezeigt werden. Mitglieder können danach in der mobilen Web-App Benachrichtigungen aktivieren.

:::warning
Behalten Sie dieselben Schlüssel bei, sobald Mitglieder sich angemeldet haben. Eine Änderung macht jedes bestehende Abonnement ungültig, und jedes Gerät muss sich erneut registrieren.
:::

## Daten, Sicherungen und Dateispeicher {#data-backups-and-file-storage}

Vier benannte Docker-Volumes enthalten den gesamten Zustand:

| Volume | Inhalt |
|--------|----------|
| `b1church_api-data` | Die gemeinsame Datenbank, eine Datenbankdatei pro Gemeinde und lokale Snapshots |
| `b1church_api-keys` | Erzeugte Anmelde- und Verschlüsselungsschlüssel |
| `b1church_api-content` | Hochgeladene Dateien — Fotos, Dokumente, Bilder der Website |
| `b1church_caddy-data` | TLS-Zertifikate |

`./deploy/b1 backup` schreibt eine konsistente Kopie der ersten drei sowie von `.env` in einen neuen Ordner unter `backups/`, mit Prüfsummen. Die API hält dabei kurz an. Planen Sie die Sicherung mit cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Kopieren Sie die Sicherungsordner von dem Rechner weg, und verschlüsseln Sie sie vorher. Sie enthalten die Daten Ihrer Mitglieder und die Schlüssel, mit denen gespeicherte Zugangsdaten entsperrt werden. Alte Sicherungen werden nicht automatisch entfernt, löschen Sie daher die, die Sie nicht mehr benötigen.

Hochgeladene Dateien werden immer auf dem Volume `api-content` gespeichert. Achten Sie daher darauf, dass die Festplatte genug Platz für Ihre Medien hat.

:::warning
Führen Sie niemals `docker compose down -v` auf einer laufenden Installation aus. Das `-v` löscht die Volumes und alles darin.
:::

### Wiederherstellung auf einem neuen Rechner {#restoring-on-a-new-machine}

Kopieren Sie den Bereitstellungsordner und die Sicherung auf den neuen Rechner, bauen oder laden Sie dieselbe Version der Images und führen Sie `./deploy/b1 restore backups/<timestamp>-<id>` mit demselben Compose-Projektnamen aus. Caddy fordert eigene Zertifikate an. Prüfen Sie danach, ob Sie sich anmelden, Ihre Gemeinde auswählen und eine hochgeladene Datei öffnen können. Stellen Sie nur Sicherungen wieder her, denen Sie vertrauen.

## Aktualisierung

```bash
./deploy/b1 upgrade
```

Der Ablauf in dieser Reihenfolge: Er erstellt ein Backup, baut oder lädt die neuen Images, startet die Container neu und wartet auf die Gesundheitsprüfung. Schlägt ein Schritt fehl, bricht er ab und weist Sie an, `./deploy/b1 rollback` auszuführen; das stellt dieses Backup wieder her. Alles, was nach dem Backup eingegeben wurde, geht beim Zurücksetzen verloren.

Die API aktualisiert ihre eigenen Datenbankdateien. Die gemeinsame Datenbank wird beim Start der API aktualisiert, und die Datei jeder Gemeinde wird aktualisiert, bevor diese Gemeinde bedient wird. Ein separater Datenbankbefehl muss nicht ausgeführt werden.

Wenn Sie aus dem Quellcode bauen, verwendet ein Rollback die Images, die aktuell auf dem Rechner liegen. Notieren Sie, welche Quellversionen Sie verwendet haben, damit Sie sie bei Bedarf neu bauen können.

## Wenn Sie die MySQL-Version installiert haben {#mysql-installations}

Installationen vor dem 16. Dezember 2026 speichern ihre Daten in MySQL. Die aktuelle Version kann sie nicht lesen, und eine automatische Umwandlung gibt es nicht.

- Lassen Sie Ihren bestehenden Ordner, die Docker-Volumes und Sicherungen unverändert. Ersetzen Sie `docker-compose.yml` und den Ordner `deploy` nicht durch die aktuellen Dateien.
- Tun Sie es doch, bricht der neue Befehl `b1` mit „Legacy MySQL installation detected“ ab und ändert nichts.
- Um die SQLite-Version auszuprobieren, installieren Sie sie auf einem anderen Rechner als neuen, leeren Server.

## Aus einem lokalen Quellcode bauen {#building-from-source}

Um aus Ihren eigenen Checkouts statt von GitHub zu bauen, klonen Sie B1Admin, Api und B1App nebeneinander und führen Sie dies aus dem Ordner B1Admin aus:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Ergänzen Sie danach `API_CONTEXT` und `B1APP_CONTEXT` in der erzeugten `.env`, damit spätere Aktualisierungen dieselben Ordner verwenden. Jeder kann auch ein Git-Ref sein. Um nur die API auszuführen, siehe [Die API auf Ihrem eigenen Server ausführen](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Fehlerbehebung

| Symptom | Wahrscheinliche Ursache | Lösung |
|---------|--------------|-----|
| Der Container `api` startet ständig neu | ein fehlgeschlagenes Datenbank-Update, fehlende Schlüsseldateien oder alte Datenbankeinstellungen in der Umgebung | `./deploy/b1 logs api` zeigt die Ursache. Bewahren Sie die ursprünglichen Dateien und Ihre Sicherungen auf, bevor Sie etwas ändern |
| `api` meldet „does not match the persistent key“ | `JWT_SECRET` oder `ENCRYPTION_KEY` wurde mit einem anderen Wert in die Umgebung aufgenommen | Entfernen Sie die Einstellung; die API verwendet die Schlüssel, die sie selbst erzeugt hat |
| Der Browser zeigt eine Zertifikatswarnung | DNS zeigt noch nicht hierher oder die Ports 80/443 sind blockiert | DNS bzw. Firewall korrigieren; Caddy versucht es selbstständig erneut |
| `/` zeigt ein Dashboard statt der Website | Es gibt noch keine Gemeinde oder `DEFAULT_CHURCH_SLUG` stimmt nicht überein | Legen Sie die Gemeinde an oder setzen Sie den Slug unter **Einstellungen → Gemeinde** |
| „Check your email“, aber keine E-Mail kommt an | `MAIL_SYSTEM=SMTP` mit falschen Zugangsdaten | Zugangsdaten korrigieren oder `MAIL_SYSTEM` entfernen, um E-Mail zu deaktivieren |
| Die mobile Web-App meldet, dass Push-Benachrichtigungen nicht aktiviert sind | Keine VAPID-Schlüssel auf dem Server | Ergänzen Sie sie wie unter [Push-Benachrichtigungen](#push-notifications) beschrieben |
| Chat-/Live-Funktionen reagieren nicht | Der WebSocket wird von einem anderen Proxy davor blockiert | Der Socket liegt unter `/api/` auf demselben Port; erlauben Sie die Header `Upgrade` |
| `install` lehnt ab: „Existing SQLite data“ | Eine frühere Installation hat ihr Datenvolume hinterlassen | Stellen Sie die passende `.env` wieder her und verwenden Sie `./deploy/b1 upgrade`, oder wählen Sie einen neuen Projektnamen |
| `b1` lehnt ab: „Legacy MySQL installation detected“ | Der Ordner oder das Projekt gehört zu einer MySQL-Installation | Siehe [Wenn Sie die MySQL-Version installiert haben](#mysql-installations) |
| Bibellesen oder -suche schlägt fehl | Der Server kann `api.churchapps.org` nicht erreichen | Ausgehendes HTTPS erlauben |

Sie kommen nicht weiter? Eröffnen Sie ein Issue unter [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) und fügen Sie die Ausgabe von `./deploy/b1 logs` bei.

## Verwandte Artikel

- **[Selbst-Hosting auf Railway](./railway-template.md)** — die gemeinsamen Anleitungen zu E-Mail, Domain, Mehrfach-Websites und Spenden
- **[Ersteinrichtung](../../getting-started/initial-setup.md)** — erste Schritte, nachdem Ihre Gemeinde angelegt wurde
- **[Lokale API-Einrichtung](../api/local-setup.md)** — den Stack für die Entwicklung direkt ausführen
