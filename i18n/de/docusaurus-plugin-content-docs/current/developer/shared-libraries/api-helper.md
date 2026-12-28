---
title: "ApiHelper"
description: "Referenz für @churchapps/apihelper (Packages-Workspace), die von den ChurchApps Express APIs verwendet wird: lokaler Build, Tests über ein Yarn-Portal und Veröffentlichung mit Changesets."
---

# ApiHelper

<div class="article-intro">

Das Paket `@churchapps/apihelper` bietet Server-seitige Dienstprogramme für ChurchApps Express.js APIs. Es beinhaltet die Basis-Controller-Klasse, JWT-Authentifizierung, Datenbankdienstprogramme und AWS-Integrationen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie **Node.js** und **Git** -- siehe [Voraussetzungen](../setup/prerequisites.md)
- Machen Sie sich mit dem Setup und dem Release-Fluss des [Packages-Arbeitsbereichs](./index.md) vertraut
- Dieses Paket hängt von [`@churchapps/helpers`](./helpers.md) (als Peer-Abhängigkeit) ab und exportiert es erneut

</div>

## Was ist enthalten

- **CustomBaseController** -- Basis-Klasse für API-Controller, auf `inversify-express-utils` gebaut
- **Auth** -- JWT-Authentifizierung über `CustomAuthProvider`, `AuthenticatedUser` und `Principal`
- **Datenbankdienstprogramme** -- `DB.query` / `DB.queryOne` und die Klasse `Pool` für die MySQL-Verbindungsverwaltung, plus `MySqlHelper` und `DBCreator` für das Schema-Setup. Api speichert ihre Daten in SQLite und verwendet diese nicht. Seit 2.0.0 ist `mysql2` eine optionale Peer-Abhängigkeit: Eine App, die `Pool`, `DB` oder `DBCreator` verwendet, muss `mysql2` in ihre eigenen Abhängigkeiten aufnehmen, andernfalls wirft `Pool.initPool()` einen Fehler, der dies angibt
- **AWS-Integrationen** -- `AwsHelper` für S3-Dateispeicherung und SSM-Parameter Store-Lesevorgänge
- **E-Mail** -- `EmailHelper` unterstützt SES und SMTP-Transporte
- **Konfiguration laden** -- `EnvironmentBase` liest Verbindungszeichenfolgen und Geheimnisse aus Umgebungsvariablen oder Parameter Store
- **Logging** -- `LoggingHelper` schreibt eine JSON-Zeile pro Meldung auf stdout. Auf Lambda gehen die Zeilen in die eigene CloudWatch-Log-Gruppe der Funktion; vor 2.0.0 gingen sie in eine separate Gruppe `<appName>_<appEnv>`
- **Sonstiges** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Setup für lokale Entwicklung

Dieses Paket lebt im [Packages](https://github.com/ChurchApps/Packages) Arbeitsbereich neben anderen gemeinsamen Bibliotheken:

1. Klonen Sie den Arbeitsbereich:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Installieren Sie Abhängigkeiten an der Arbeitsbereich-Root:

   ```bash
   cd Packages && yarn install
   ```

3. Bauen (kompiliert TypeScript zu `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   Oder führen Sie `yarn build` an der Root aus, um jedes Paket in Abhängigkeitsreihenfolge zu bauen.

Zum Testen von Änderungen innerhalb einer verbrauchenden API verwenden Sie ein temporäres Yarn-Portal – siehe [Lokale Entwicklung gegen eine verbrauchende App](./index.md#local-development-against-a-consuming-app).

## Veröffentlichung

Releases gehen durch Changesets: Führen Sie `yarn changeset` an der Arbeitsbereich-Root mit jeder Änderung durch, dann `yarn publish-all`, wenn Sie bereit sind zu veröffentlichen. Siehe [Shared Libraries Overview](./index.md#releasing-with-changesets) für den vollständigen Fluss.

:::info
Die Core Api und AskApi hängen von diesem Paket ab (AskApi nutzt noch eine ältere Version 0.x). LessonsApi verwendet es nicht mehr und behält seine kleinen eigenen Hilfsfunktionen in `src/shared/` und `src/http/`. Testen Sie Änderungen vor dem Veröffentlichen lokal gegen die Core Api.
:::

## Verwandte Artikel

- **[Helpers](./helpers.md)** – Das Basis-Utility-Paket, von dem dieses Paket abhängt
- **[Modulstruktur](../api/module-structure.md)** – Wie Controller und Auth-Middleware in API-Modulen verwendet werden
- **[Lokales API-Setup](../api/local-setup.md)** – Setup der API für lokale Entwicklung
