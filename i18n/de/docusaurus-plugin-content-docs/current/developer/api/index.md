---
title: "API"
description: "Erklärt das modulare Monolith-Design der ChurchApps-API, ihre sechs Datenmodule, den Technologie-Stack, Ports und Lambda-Funktionen, mit Links zu Einrichtung, Datenbank, Authentifizierung und Endpunkt-Dokumentation für Entwickler."
---

# API

<div class="article-intro">

Die ChurchApps-API ist ein **modularer Monolith** -- eine einzige Codebasis, die sechs Datenmodule bedient, wobei jedes seine eigene Datenbank hat. Diese Architektur bietet die organisatorischen Vorteile von Microservices (klare Grenzen, unabhängige Datenspeicher) bei der betrieblichen Einfachheit einer einzigen Bereitstellung.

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
- **Datenbank:** MySQL -- eine Datenbank pro Modul, jeweils mit eigenem Verbindungspool
- **Authentifizierung:** JWT-basierte Authentifizierung über `CustomAuthProvider`
- **Bereitstellung:** AWS Lambda über eine CloudFormation-Vorlage (`deploy/template.json`)

## Ports

| Protokoll | Port | Beschreibung |
|----------|------|-------------|
| HTTP | `8084` | Haupt-REST-API |
| WebSocket | `8087` | Echtzeit-Socket-Verbindungen |

## Lambda-Funktionen

Wenn die API in AWS bereitgestellt wird, läuft sie als sechs Lambda-Funktionen:

- **`web`** -- Verarbeitet alle HTTP-Anfragen
- **`socket`** -- Verwaltet WebSocket-Verbindungen
- **`timer15Min`** -- Läuft alle 30 Minuten für E-Mail-Benachrichtigungen (der Name ist historisch bedingt)
- **`timerMidnight`** -- Läuft täglich für Übersichts-E-Mails und Wartungsaufgaben
- **`timerScheduledTasks`** -- Läuft täglich für fällige Automatisierungen und überfällige Workflow-Verarbeitung
- **`timerWebhooks`** -- Läuft jede Minute, um wartende ausgehende Webhooks zuzustellen

## Gemeinsame Bibliotheken

Die API hängt von zwei gemeinsamen ChurchApps-Paketen ab:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Basis-Hilfsfunktionen (DateHelper, ApiHelper usw.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Hilfsfunktionen für den Express-Server, einschließlich Authentifizierung, Datenbank-Helfer und AWS-Integrationen

:::info
Die API verwendet ES-Module (`"type": "module"` in `package.json`). Achten Sie darauf, dass Ihre Importe die ES-Modul-Syntax verwenden.
:::

## In diesem Bereich

- **[Lokale Einrichtung](./local-setup.md)** -- Die API lokal klonen, konfigurieren und ausführen
- **[Datenbank](./database.md)** -- Architektur mit einer Datenbank pro Modul, Schema-Skripte und Muster für den Datenzugriff
- **[Modulstruktur](./module-structure.md)** -- Controller, Repositories, Modelle und Authentifizierung
- **[API-Schlüssel](./api-keys.md)** -- Persönliche Zugriffstoken für Skripte und Konnektoren
- **[Verbundene Apps (OAuth)](./connected-apps.md)** -- Mandantenfähiger OAuth-Ablauf für Drittanbieter-Apps
- **[Webhooks](./webhooks.md)** -- Ereignisbenachrichtigungen an externe Systeme senden
- **[MCP-Server](./mcp.md)** -- Model-Context-Protocol-Endpunkt, der die API KI-Assistenten zugänglich macht
- **[Benutzerdefinierte Personenfelder](./custom-fields.md)** -- Felddefinitionen, die Werte jeder Person und das Filtern von Personen und Listen nach diesen Feldern
- **[Endpunkt-Referenz](./endpoints/index.md)** -- Vollständige REST-API-Dokumentation für alle Module
