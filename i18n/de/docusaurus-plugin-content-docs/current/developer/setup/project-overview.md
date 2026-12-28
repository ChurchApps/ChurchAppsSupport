---
title: "Projektübersicht"
description: "Alle ChurchApps-Repositories nach Kategorie erfasst, mit Frameworks, Entwicklungsports, Datenbanken und der Verbindung der gemeinsamen @churchapps-Pakete untereinander, in den Entwickler-Einrichtungsdokumenten."
---

# Projektübersicht

<div class="article-intro">

ChurchApps besteht aus etwa 20 unabhängigen Repositories, die jeweils unter der [ChurchApps-GitHub-Organisation](https://github.com/ChurchApps) veröffentlicht werden. Diese Seite bietet ein vollständiges Inventar aller Projekte nach Kategorien geordnet, zusammen mit ihren Frameworks, Ports und Beziehungen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie die [Voraussetzungen](./prerequisites.md) für die Projektkategorie, an der Sie arbeiten möchten

</div>

## Backend-APIs

Alle APIs sind mit Node.js, Express und TypeScript gebaut und werden mit einer CloudFormation-Vorlage und einem Bereitstellungsskript auf AWS Lambda ausgeliefert.

| Projekt | Zweck | Entwicklungs-Port | Datenbank |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | Zentraler modularer Monolith für Mitgliedschaft, Anwesenheit, Inhalte, Spenden, Nachrichten und Aufgaben | 8084 | SQLite: eine Datei pro Gemeinde sowie ein gemeinsames Verzeichnis |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Backend von Lessons.church | 8090 | Eine einzelne SQLite-Datenbank |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | KI-Abfragewerkzeug auf Basis von OpenAI | -- | -- |

:::info
Das Kernprojekt **Api** ist ein modularer Monolith. Jedes Modul (Mitgliedschaft, Anwesenheit, Inhalte, Spenden, Nachrichten, Aufgaben) besitzt seine eigenen Tabellen und ist unter einem Unterpfad wie `/membership` oder `/giving` erreichbar. In der Produktivumgebung stellt eine Lambda-Funktion hinter API Gateway alle bereit.
:::

## Web-Apps

| Projekt | Framework | Entwicklungs-Port | Zweck |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | Verwaltungsoberfläche der Gemeinde |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | Öffentlich zugängliche App für Gemeindemitglieder |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Frontend von Lessons.church |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | Dienstprogramm für Datenimport und -export |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Statisch | -- | Statische Broschüren-Websites für Gemeinden |

## Mobile Apps

Alle mobilen Apps verwenden React Native mit Expo.

| Projekt | Zweck | Wichtige Versionen |
|---------|---------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | Check-in-Kiosk-App | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Lektionsanzeige für Android TV | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | Inhaltswiedergabe (einschließlich TV-Betriebssystem) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | Mobile Fernbedienung für FreeShow | Expo |

## Desktop

| Projekt | Stack | Zweck |
|---------|-------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | Präsentations- und Gottesdienstsoftware |

## Gemeinsame Bibliotheken

Gemeinsamer Code wird unter dem Scope `@churchapps` in npm veröffentlicht und von den oben genannten Projekten als gewöhnliche npm-Abhängigkeiten verwendet. Alle gemeinsamen Pakete liegen in einem einzigen Repository -- [Packages](https://github.com/ChurchApps/Packages) -- das als Yarn-Workspace verwaltet und mit Changesets veröffentlicht wird.

| Paket | Zweck | Verwendet von |
|---------|---------|---------|
| `@churchapps/helpers` | Grundlegende Hilfsfunktionen und gemeinsame TypeScript-Schnittstellen (DateHelper, ApiHelper, CurrencyHelper usw.) | Alle Projekte außer LessonsApi |
| `@churchapps/apihelper` | Hilfsfunktionen für den Express-Server (Authentifizierung, Basis-Controller, Datenbankzugriff, AWS-Integrationen) | Api, AskApi |
| `@churchapps/apphelper` | React-Komponentenbibliothek mit Untermodulen für Anmeldung, Spenden, Formulare, Markdown und Website-Erstellung | Alle Web-Apps |
| `@churchapps/content-providers` | Abstraktion für Inhaltsanbieter von Drittanbietern (Lessons.church, Planning Center, Dropbox und andere) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | Integrationswerkzeugkasten für B1.church: Webhooks, REST-Client, OAuth | Externe Integrationsentwickler |
| `@churchapps/texting` | Abstraktion für SMS-Anbieter | Api |

Siehe [Gemeinsame Bibliotheken](../shared-libraries/index.md) für die Workspace-Einrichtung und den Veröffentlichungsablauf.

## Projektbeziehungen

```
Frontend-Apps              Gemeinsame Bibliotheken    Backend-APIs
--------------             -----------------------    ------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      AskApi
FreeShow     ──────┘
                           @churchapps/apihelper ◄────┘
```

Alle Frontend-Apps hängen von `@churchapps/helpers` ab. Web-Apps hängen zusätzlich von den Paketen `@churchapps/apphelper` ab. Api und AskApi hängen sowohl von `@churchapps/helpers` als auch von `@churchapps/apihelper` ab. LessonsApi verwendet keine gemeinsamen Pakete.

## Nächste Schritte

- **[Umgebungsvariablen](./environment-variables.md)** -- Konfigurieren Sie Ihre `.env`-Dateien, um sich mit den APIs zu verbinden
- **[Lokale API-Einrichtung](../api/local-setup.md)** -- Richten Sie die Backend-API lokal ein
