---
title: "API"
description: "Erklärt das modulare Monolith-Design der ChurchApps-API, ihre sechs Datenmodule, den Technologie-Stack, Ports und Lambda-Funktionen, mit Links zu Einrichtung, Datenbank, Authentifizierung und Endpunkt-Dokumentation für Entwickler."
---

# API

<div class="article-intro">

Die ChurchApps-API ist ein **modularer Monolith** -- eine einzige Codebasis, die sechs Datenmodule bedient, wobei jedes seine eigenen Tabellen hat. Diese Architektur bietet die organisatorischen Vorteile von Microservices (klare Grenzen, getrennte Zuständigkeit für Daten) bei der betrieblichen Einfachheit einer einzigen Bereitstellung.

</div>

## Module

| Modul | Zweck |
|--------|---------|
| **Mitgliedschaft** | Personen, Gruppen, Haushalte, Berechtigungen |
| **Anwesenheit** | Gottesdienste, Sitzungen, Check-in-Einträge |
| **Inhalt** | Seiten, Abschnitte, Elemente, Streaming |
| **Spenden** | Spenden, Fonds, Zahlungsabwicklung |
| **Nachrichten** | Unterhaltungen, Benachrichtigungen, E-Mail |
| **Aufgaben** | Aufgaben, Pläne, Zuweisungen |

## Technologie-Stack

- **Laufzeitumgebung:** Node.js 24.x mit TypeScript (ES-Module)
- **Framework:** Express
- **Abhängigkeitsinjektion:** Inversify (routing auf Basis von Dekoratoren)
- **Datenbank:** SQLite -- eine Datei pro Gemeinde sowie ein gemeinsames Verzeichnis-Datenbankfile (siehe [Datenbank](./database.md))
- **Authentifizierung:** JWT-basierte Authentifizierung über `CustomAuthProvider`
- **Bereitstellung:** AWS Lambda über eine CloudFormation-Vorlage (`deploy/template.json`)

## Ports

| Protokoll | Port | Beschreibung |
|----------|------|-------------|
| HTTP | `8084` | Haupt-REST-API |
| WebSocket | `8084` | Echtzeit-Socket-Verbindungen, auf demselben Port wie HTTP |

## Lambda-Funktionen

Wenn die API in AWS bereitgestellt wird, läuft sie als neun Lambda-Funktionen:

- **`web`** -- Verarbeitet alle HTTP-Anfragen
- **`mcpAuthorizer`** -- Prüft das Token bei `/mcp`-Anfragen
- **`socket`** -- Verwaltet WebSocket-Verbindungen
- **`timer15Min`** -- Läuft alle 30 Minuten für E-Mail-Benachrichtigungen (der Name ist historisch bedingt)
- **`timerMidnight`** -- Läuft täglich für Übersichts-E-Mails und Wartungsaufgaben
- **`timerScheduledTasks`** -- Läuft täglich für fällige Automatisierungen und überfällige Workflow-Verarbeitung
- **`timerWebhooks`** -- Läuft jede Minute, um wartende ausgehende Webhooks zuzustellen
- **`migrate`** -- Bestätigt, dass das SQLite-Verzeichnis konfiguriert ist
- **`sesFeedback`** -- Verarbeitet E-Mail-Bounce- und Beschwerdemeldungen

## Gemeinsame Bibliotheken

Die API hängt von zwei gemeinsamen ChurchApps-Paketen ab:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Basis-Hilfsfunktionen (DateHelper, ApiHelper usw.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Hilfsfunktionen für den Express-Server, einschließlich Authentifizierung, Datenbank-Helfer und AWS-Integrationen

:::info
Die API verwendet ES-Module (`"type": "module"` in `package.json`). Achten Sie darauf, dass Ihre Importe die ES-Modul-Syntax verwenden.
:::

## In diesem Bereich

- **[Lokale Einrichtung](./local-setup.md)** -- Die API lokal klonen, konfigurieren und ausführen
- **[Datenbank](./database.md)** -- Das gemeinsame Verzeichnis, eine Datei pro Gemeinde, Schemaänderungen und Muster für den Datenzugriff
- **[Modulstruktur](./module-structure.md)** -- Controller, Repositories, Modelle und Authentifizierung
- **[API-Schlüssel](./api-keys.md)** -- Persönliche Zugriffstoken für Skripte und Konnektoren
- **[Verbundene Apps (OAuth)](./connected-apps.md)** -- Mandantenfähiger OAuth-Ablauf für Drittanbieter-Apps
- **[Webhooks](./webhooks.md)** -- Ereignisbenachrichtigungen an externe Systeme senden
- **[MCP-Server](./mcp.md)** -- Model-Context-Protocol-Endpunkt, der die API KI-Assistenten zugänglich macht
- **[Benutzerdefinierte Personenfelder](./custom-fields.md)** -- Felddefinitionen, die Werte jeder Person und das Filtern von Personen und Listen nach diesen Feldern
- **[Endpunkt-Referenz](./endpoints/index.md)** -- Vollständige REST-API-Dokumentation für alle Module
