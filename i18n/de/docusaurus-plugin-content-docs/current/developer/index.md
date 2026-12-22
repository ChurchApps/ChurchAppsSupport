---
title: "Entwicklerdokumentation"
description: "Finden Sie sich in der Entwicklerdokumentation von ChurchApps zurecht: lokale Einrichtung, Leitfäden für API und Web-Apps, gemeinsam genutzte Bibliotheken, mobile Builds und Deployment für die Open-Source-Projekte."
---

# Entwicklerdokumentation

<div class="article-intro">

ChurchApps ist eine Sammlung von etwa 20 Open-Source-Projekten, die zusammen eine vollständige Plattform für die Gemeindeverwaltung bilden. Die Projekte umfassen Backend-APIs, Web-Anwendungen, mobile Apps, eine Desktop-Anwendung und gemeinsam genutzte Bibliotheken – alle in TypeScript geschrieben. Dieser Bereich enthält alles, was Sie brauchen, um eine lokale Entwicklungsumgebung einzurichten und mitzuarbeiten.

</div>

## Die Architektur im Überblick

Die Projekte sind **eigenständige Repositories** (kein Monorepo). Gemeinsam genutzter Code wird unter dem Scope `@churchapps/*` auf npm veröffentlicht und als gewöhnliche Abhängigkeit eingebunden. Das heißt, Sie können an einem einzelnen Projekt arbeiten, ohne das gesamte Ökosystem zu klonen.

Wichtige Merkmale:

- **Sprache:** durchgängig TypeScript
- **Backend:** Node.js / Express-APIs, die über CloudFormation auf AWS Lambda deployt werden
- **Web:** React 19 (Vite und Next.js), Material-UI 7
- **Mobil:** React Native mit Expo
- **Datenbank:** SQLite, eine Datei pro Gemeinde plus ein gemeinsames Verzeichnis

## Was dieser Bereich behandelt

- **[Einrichtung](./setup/index.md)** -- Lokale Entwicklungsumgebung, Voraussetzungen und Konfiguration
  - [Voraussetzungen](./setup/prerequisites.md) -- Benötigte Werkzeuge und Software
  - [Projektübersicht](./setup/project-overview.md) -- Alle Projekte auf einen Blick
  - [Umgebungsvariablen](./setup/environment-variables.md) -- Konfiguration der `.env`-Dateien
- **[API](./api/index.md)** -- Lokale Einrichtung der Kern-API, Datenbankspeicher und Modulstruktur
- **[Web-Apps](./web-apps/index.md)** -- B1Admin, B1App und LessonsApp lokal ausführen
- **[Mobile Apps](./mobile/index.md)** -- B1Checkin und weitere Expo-Apps bauen
- **[Gemeinsam genutzte Bibliotheken](./shared-libraries/index.md)** -- Mit Helpers, ApiHelper und AppHelper arbeiten
- **[Deployment](./deployment/index.md)** -- APIs, Web-Apps und mobile Apps deployen
- **[FreePlay-Inhaltsanbieter](./freeplay-content-provider.md)** -- Ihre Lektionsbibliothek in FreePlay integrieren

## Community und Ressourcen

| Ressource | Link |
|----------|------|
| GitHub-Organisation | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Issue-Tracker | [ChurchAppsSupport Issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Slack-Community | [Join Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
Der schnellste Einstieg in die Mitarbeit: Wählen Sie eine Web-App (etwa B1Admin), verbinden Sie sie mit den gemeinsamen **Demo-APIs** und beginnen Sie mit Änderungen am Frontend. Es ist keine Datenbank- oder API-Einrichtung nötig.
:::
