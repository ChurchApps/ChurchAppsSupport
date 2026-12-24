---
title: "Lokale API-Einrichtung"
description: "Richten Sie die ChurchApps-API lokal ein: Repo klonen, Abhängigkeiten installieren, den Hot-Reload-Entwicklungsserver mit integriertem SQLite-Speicher starten und Beispieldaten laden."
---

# Lokale API-Einrichtung

<div class="article-intro">

Diese Anleitung führt Sie durch die lokale Einrichtung der ChurchApps-API für die Entwicklung. Sie klonen das Repository, installieren die Abhängigkeiten und starten den Entwicklungsserver mit Hot Reload. Die API legt ihre eigene SQLite-Datenbank an, daher muss kein Datenbankserver installiert werden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie **Node.js 24+** und **Git** -- siehe [Voraussetzungen](../setup/prerequisites.md)
- Lesen Sie die Referenz [Umgebungsvariablen](../setup/environment-variables.md) für die API-Konfiguration

</div>

## Schritt für Schritt einrichten

### 1. Repository klonen

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Abhängigkeiten installieren

Das Projekt verwendet Yarn (eine Sperre blockiert `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Entwicklungsserver starten {#3-start-the-dev-server}

```bash
yarn dev
```

Die API startet mit Hot Reload unter [http://localhost:8084](http://localhost:8084). Beim ersten Start legt sie leere SQLite-Dateien und ihre eigenen Schlüssel unter `.storage/development` an. Es werden keine `.env`-Datei und keine AWS-Anmeldedaten benötigt.

### 4. Beispieldaten laden (optional) {#4-load-sample-data-optional}

Beenden Sie den Entwicklungsserver und führen Sie dann aus:

```bash
yarn reset-demo
yarn dev
```

Dies erstellt drei Beispielgemeinden. Melden Sie sich als `demo@b1.church` mit dem Passwort `password` an. Ihre bisherigen lokalen Daten werden in einem Ordner mit Zeitstempel neben dem neuen aufbewahrt.

:::warning
Diese Konten sind nur für die lokale Nutzung gedacht. Stellen Sie den Entwicklungsserver niemals ins Internet.
:::

### 5. Optionale Einstellungen hinzufügen {#5-add-optional-settings}

`yarn dev` liest keine `.env`-Datei. Um eine Funktion auszuprobieren, die einen Schlüssel benötigt (zum Beispiel `YOUTUBE_API_KEY`), exportieren Sie die Variable in Ihrer Shell, bevor Sie den Server starten. `.env.sample` listet die verfügbaren Einstellungen auf. Datenbankeinstellungen aus einer älteren Einrichtung, etwa `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL` oder alles, was mit `MYSQL_` beginnt, verhindern den Start der API. Entfernen Sie sie daher aus Ihrer Shell.

## Wichtige Befehle

| Befehl | Beschreibung |
|---------|-------------|
| `yarn dev` | Entwicklungsserver mit Hot Reload starten (tsx watch) |
| `yarn initdb` | Lokale Datenbankdateien erstellen oder aktualisieren, ohne den Server zu starten |
| `yarn populateDemo` | Beispieldaten in ein leeres Entwicklungsverzeichnis einfügen |
| `yarn reset-demo` | Aktuelle Daten beiseitelegen und mit Beispieldaten neu beginnen |
| `yarn build` | Bereinigen, TypeScript kompilieren und Assets kopieren |
| `yarn test` | Tests mit dem integrierten Node-Testrunner (`node:test`) ausführen |
| `yarn test:sqlite` | Die API-Routen gegen einen temporären Server und Beispieldaten prüfen |
| `yarn test:watch` | Tests im Watch-Modus ausführen |
| `yarn test:coverage` | Tests mit Testabdeckung ausführen |
| `yarn lint` | ESLint mit automatischer Korrektur ausführen (ESLint ist der einzige Formatierer) |

Beenden Sie den Entwicklungsserver, bevor Sie einen Befehl ausführen, der dieselben Daten öffnet. Jeweils nur ein Prozess kann sie verwenden.

## Ein Token für Befehlszeilen-Tools abrufen {#cli-token}

Um die gehostete API aus einem Skript oder Terminal aufzurufen, enthält das Api-Repository einen eigenständigen Helfer, der sich über den Browser anmeldet und ein Zugriffstoken ausgibt. Er benötigt Node 20 oder neuer und keine Pakete.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Nennen Sie die [Bereiche](./api-keys.md#scopes), die Ihr Tool benötigt, oder übergeben Sie `--full-access` für alles, was Sie in dieser Gemeinde tun können. Mit `--no-browser` wird der Anmelde-Link ausgegeben, statt ihn zu öffnen. Das Token ist ein Geheimnis, also schreiben Sie es nicht in ein Protokoll oder eine Datei. Für etwas, das unbeaufsichtigt läuft, verwenden Sie stattdessen einen [API-Schlüssel](./api-keys.md).

## Deployment

Die Staging-Umgebung wurde eingestellt. Die API wird bei jedem Push auf `main` in die Demo-Umgebung deployt und über den manuellen Workflow **Deploy Prod** in die Produktion. Beide aktualisieren zuerst die Datenbank-Worker, wenn eine Version das Schema ändert. Details finden Sie unter [API-Deployment](../deployment/apis.md).

## Lokale Bibliotheksentwicklung

Wenn Sie eine gemeinsam genutzte Bibliothek (`@churchapps/helpers` oder `@churchapps/apihelper`) zusammen mit der API entwickeln möchten, bauen Sie sie im Workspace [Packages](https://github.com/ChurchApps/Packages) und fügen Sie in der API ein temporäres Yarn-Portal hinzu:

```bash
# Im Packages-Workspace
yarn build

# Im API-Verzeichnis
yarn link ../Packages/helpers
# ... testen ...
yarn unlink ../Packages/helpers && yarn install
```

So testen Sie Bibliotheksänderungen mit der API, ohne sie auf npm zu veröffentlichen. Siehe [Gemeinsam genutzte Bibliotheken](../shared-libraries/index.md#local-development-against-a-consuming-app) für Details – und committen Sie niemals die Portal-Auflösung, die der Link in `package.json` schreibt.

## Verwandte Artikel

- **[Datenbank](./database.md)** -- Das gemeinsame Verzeichnis, Gemeindedateien und Schemaänderungen
- **[Modulstruktur](./module-structure.md)** -- Wie Controller, Repositories und Modelle organisiert sind
- **[Gemeinsam genutzte Bibliotheken](../shared-libraries/index.md)** -- Mit `@churchapps/helpers` und `@churchapps/apihelper` arbeiten
