---
title: "Lokale API-Einrichtung"
description: "Richten Sie die ChurchApps-API lokal ein: Repo klonen, sechs MySQL-Moduldatenbanken konfigurieren, das Schema initialisieren und den Hot-Reload-Entwicklungsserver starten."
---

# Lokale API-Einrichtung

<div class="article-intro">

Diese Anleitung führt Sie durch die lokale Einrichtung der ChurchApps-API für die Entwicklung. Sie klonen das Repository, konfigurieren Ihre Datenbankverbindungen, initialisieren das Schema und starten den Entwicklungsserver mit Hot Reload.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie **Node.js 24+**, **Git** und **MySQL 8.0+** -- siehe [Voraussetzungen](../setup/prerequisites.md)
- Legen Sie einen MySQL-Benutzer mit Berechtigung zum Anlegen von Datenbanken an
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
yarn install
```

### 3. Umgebungsvariablen konfigurieren

```bash
cp .env.sample .env
```

Öffnen Sie `.env` und konfigurieren Sie Ihre MySQL-Verbindungszeichenfolgen. Jedes Modul benötigt seine eigene Datenbankverbindung im folgenden Format:

```
mysql://root:password@localhost:3306/dbname
```

Sie benötigen Verbindungszeichenfolgen für alle sechs Moduldatenbanken (membership, attendance, content, giving, messaging, doing).

### 4. Datenbanken initialisieren

```bash
npm run initdb
```

Dies erstellt automatisch alle sechs Datenbanken und ihre Tabellen.

:::tip
Sie können die Datenbank eines einzelnen Moduls mit `npm run initdb -- --module=membership` initialisieren (oder mit `attendance`, `content`, `giving`, `messaging`, `doing`).
:::

### 5. Entwicklungsserver starten

```bash
npm run dev
```

Die API startet mit Hot Reload unter [http://localhost:8084](http://localhost:8084).

## Wichtige Befehle

| Befehl | Beschreibung |
|---------|-------------|
| `npm run dev` | Entwicklungsserver mit Hot Reload starten (tsx watch) |
| `npm run build` | Bereinigen, TypeScript kompilieren und Assets kopieren |
| `npm run test` | Tests mit dem integrierten Node-Testrunner (`node:test`) ausführen |
| `npm run test:watch` | Tests im Watch-Modus ausführen |
| `npm run test:coverage` | Tests mit Testabdeckung ausführen |
| `npm run lint` | ESLint mit automatischer Korrektur ausführen (ESLint ist der einzige Formatierer) |

## Deployment

Die Staging-Umgebung wurde eingestellt. Die API wird bei jedem Push auf `main` in die Demo-Umgebung deployt, und die Produktion über den manuellen Workflow **Deploy Prod**, der außerdem ausstehende Datenbankmigrationen anwendet. Details finden Sie unter [API-Deployment](../deployment/apis.md).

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

- **[Datenbank](./database.md)** -- Die Architektur mit einer Datenbank pro Modul verstehen
- **[Modulstruktur](./module-structure.md)** -- Wie Controller, Repositories und Modelle organisiert sind
- **[Gemeinsam genutzte Bibliotheken](../shared-libraries/index.md)** -- Mit `@churchapps/helpers` und `@churchapps/apihelper` arbeiten
