---
title: "Umgebungsvariablen"
description: "Richten Sie .env-Dateien für ChurchApps-Projekte ein, wählen Sie die gemeinsame Demo-API oder eine lokale API und tragen Sie Variablen für B1 Admin, B1.church, B1 Checkin und weitere ein."
---

# Umgebungsvariablen

<div class="article-intro">

Jedes ChurchApps-Projekt verwendet eine `.env`-Datei für die lokale Konfiguration. Jedes Projekt enthält eine Beispieldatei, die Sie kopieren und anpassen. Diese Seite beschreibt die Umgebungsvariablen für APIs, Web-Apps und mobile Apps, einschließlich der Auswahl zwischen dem Demo- und dem lokalen API-Ziel.

</div>

<div class="prereqs">
<h4>Vor dem Start</h4>

- Installieren Sie die [Voraussetzungen](./prerequisites.md) für Ihr Projekt
- Klonen Sie das Projekt-Repository, mit dem Sie arbeiten möchten
- Lesen Sie die [Projektübersicht](./project-overview.md), um zu verstehen, welche API-Module Ihr Projekt benötigt

</div>

## Allgemeines Vorgehen

1. Suchen Sie im Projektstammverzeichnis nach `dotenv.sample.txt` oder `.env.sample`.
2. Kopieren Sie die Datei nach `.env`.
3. Passen Sie die Werte bei Bedarf an.

```bash
# Beispiel für ein Projekt mit .env.sample
cp .env.sample .env

# Beispiel für ein Projekt mit dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**Committen Sie `.env`-Dateien niemals in die Versionsverwaltung.** Sie enthalten Geheimnisse wie Datenbank-Zugangsdaten, API-Schlüssel und JWT-Secrets. Alle ChurchApps-Projekte nehmen `.env` in die `.gitignore` auf, prüfen Sie dennoch vor jedem Commit noch einmal.
:::

## Auswahl des API-Ziels

Die wichtigste Entscheidung ist, wohin Ihr Frontend API-Aufrufe sendet. Es gibt zwei Optionen:

### Option 1: Demo-APIs (empfohlen für die Frontend-Entwicklung)

Verwenden Sie die gemeinsame Demo-Umgebung. Es ist keine lokale API- oder Datenbankeinrichtung nötig. Sie führt den neuesten Code aus `main` aus, und ihre Beispieldaten werden jede Nacht neu eingespielt.

```bash
# Muster der Basis-URL
https://api.demo.churchapps.org/{module}

# Beispiele für Modul-URLs
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
Die Staging-Umgebung (`api.staging.churchapps.org`, `api.staging.lessons.church` und zugehörige Hosts) wurde stillgelegt. Einige Beispiel-`.env`-Dateien enthalten möglicherweise noch Staging-URLs; ersetzen Sie diese durch die Demo- oder lokalen Werte, die auf dieser Seite angegeben sind. Eine gemeinsame Nicht-Produktions-Lessons-API gibt es nicht. Wenn Sie eine benötigen, führen Sie [LessonsApi](https://github.com/ChurchApps/LessonsApi) lokal aus (sie lauscht auf Port `8090`).
:::

### Option 2: Lokale API

Führen Sie das Api-Projekt auf Ihrem Rechner aus. Es legt seine eigene SQLite-Datenbank an, daher muss nichts weiter installiert werden. Siehe die Anleitung [Lokale API-Einrichtung](../api/local-setup.md).

```bash
# Muster der Basis-URL
http://localhost:8084/{module}

# Beispiele für Modul-URLs
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## API-Umgebungsvariablen

Das Kernprojekt **Api** läuft lokal ohne Konfiguration. `.env.sample` listet die optionalen Einstellungen auf. `yarn dev` liest keine `.env`-Datei, daher exportieren Sie die benötigten Einstellungen in Ihrer Shell, bevor Sie es starten. Hier sind die wichtigsten Variablen:

### Gemeinsame Einstellungen

| Variable | Beschreibung | Beispiel |
|----------|-------------|----------|
| `SERVER_PORT` | HTTP-Port für den lokalen Entwicklungsserver | `8084` |
| `CORS_ORIGIN` | Erlaubte CORS-Ursprünge (`*` für die lokale Entwicklung) | `*` |

Die API erzeugt ihr JWT-Geheimnis und ihren Verschlüsselungsschlüssel beim ersten Start und bewahrt sie zusammen mit ihren Daten auf. Hochgeladene Dateien werden auf dem Datenträger gespeichert.

### Datenbankspeicher {#database-storage}

Für die lokale Entwicklung sind keine Datenbankeinstellungen nötig. Die Dateien liegen in `.storage/development` im Api-Ordner (siehe [Datenbank](../api/database.md)).

Auf einem selbst gehosteten Server bestimmen diese Einstellungen, wo die Daten gespeichert werden:

| Variable | Beschreibung | Beispiel |
|----------|-------------|---------|
| `API_SQLITE_HOME` | Ordner für die Datenbankdateien | `/data` |
| `API_KEYS_DIR` | Ordner für die erzeugten Schlüssel | `/keys` |

Setzen Sie diese beiden nicht für `yarn dev`, da der Start damit verweigert wird.

:::warning
MySQL wird nicht mehr unterstützt. Die API startet nicht, solange `DATABASE_URL`, eine Variable `*_CONNECTION_STRING` oder eine Variable, die mit `MYSQL_` beginnt, gesetzt ist.
:::

### WebSocket-Einstellungen

| Variable | Beschreibung | Beispiel |
|----------|-------------|----------|
| `SOCKET_URL` | WebSocket-URL, mit der sich Clients verbinden | `ws://localhost:8084` |

WebSocket-Verbindungen nutzen denselben HTTP-Port. Die Web-Apps suchen weiterhin einen lokalen WebSocket auf Port `8087`. Richten Sie sie daher bei einer lokalen API auf `8084` aus, sonst verbinden sich Chat und andere Live-Funktionen nicht:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Umgebungsvariablen der Web-Apps

### B1Admin (React + Vite)

Beispieldatei: `.env.sample`

| Variable | Beschreibung | Beispiel (Demo) |
|----------|-------------|-----------------|
| `REACT_APP_STAGE` | Name der Umgebung | `demo` |
| `PORT` | Port des Entwicklungsservers | `3101` |
| `REACT_APP_API_BASE` | Eine einzelne Basis-URL für alle ChurchApps-APIs (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` werden automatisch angehängt) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | URL der Inhaltsauslieferung | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google-Analytics-ID (optional) | `UA-123456789-1` |

Für die Entwicklung mit einer lokalen API richten Sie die Basis-URL auf Ihren lokalen Stack:

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

Beispieldatei: `.env.sample`

| Variable | Beschreibung | Beispiel (Demo) |
|----------|-------------|-----------------|
| `NEXT_PUBLIC_API_BASE` | Eine einzelne Basis-URL für alle ChurchApps-APIs (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` werden automatisch angehängt) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL der Inhaltsauslieferung | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google-Analytics-ID (optional) | `UA-123456789-1` |

:::info
Next.js erfordert das Präfix `NEXT_PUBLIC_` für jede Umgebungsvariable, die im Browser verfügbar sein soll. Variablen, die nur auf dem Server benötigt werden, brauchen dieses Präfix nicht.
:::

### LessonsApp (Next.js)

Beispieldatei: `dotenv.sample.txt`

| Variable | Beschreibung | Beispiel (lokale LessonsApi) |
|----------|-------------|------------------------------|
| `STAGE` | Stufe der Umgebung (leer lassen oder `dev` für die lokale Entwicklung) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | URL der Lessons-API | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL der Inhaltsauslieferung | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | Basis der ChurchApps-API für die Anmeldung (wird nur berücksichtigt, wenn `STAGE` nicht gesetzt oder `dev` ist) | `https://api.demo.churchapps.org` |

---

## Umgebungsvariablen der mobilen App

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

Beispieldatei: `dotenv.sample.txt`

| Variable | Beschreibung | Beispiel |
|----------|-------------|----------|
| `EXPO_PUBLIC_STAGE` | Legt fest, mit welchem API-Satz sich die App verbindet: `dev` (lokale API unter `http://127.0.0.1:8084`), `staging`, `selfhost` oder leer für Produktion | `dev` |
| `EXPO_PUBLIC_API_ROOT` | Nur `selfhost`: Basisadresse Ihrer API | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | Nur `selfhost`: Basisadresse hochgeladener Dateien | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | Nur `selfhost`: Adresse der B1App-Seite der Gemeinde | `https://church.example.org` |

B1Checkin verwendet nur die API-Module Membership und Attendance sowie die URL der Inhaltsauslieferung. Ihre Adressen für jede Stufe sind in `src/helpers/EnvironmentHelper.ts` festgelegt. Eine Serveradresse, die auf dem Tablet eingegeben wird (`src/helpers/ServerHelper.ts`), überschreibt die Stufe.

:::info
Expo fügt nur Variablen mit dem Präfix `EXPO_PUBLIC_` in das App-Bundle ein. Starten Sie den Entwicklungsserver nach einer Änderung an `.env` mit `yarn start --clear` neu.
:::

---

## Kurzübersicht: Speicherorte der Beispieldateien

| Projekt | Beispieldatei |
|---------|---------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
