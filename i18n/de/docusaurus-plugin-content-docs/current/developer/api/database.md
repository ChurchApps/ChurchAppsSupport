---
title: "Datenbank"
description: "So speichert die ChurchApps-API Daten in SQLite: ein gemeinsames Verzeichnis-Datenbankfile plus eine Datei pro Gemeinde, wie die Dateien aktualisiert werden und wie Repositories sie abfragen."
---

# Datenbank

<div class="article-intro">

Die ChurchApps-API speichert alles in **SQLite**. Eine gemeinsame Verzeichnisdatenbank enthält Konten und die Liste der Gemeinden, und jede Gemeinde hat eine eigene Datenbankdatei. Lokale Entwicklung, selbst gehostete Installationen, die Demo-Seite und die Produktion arbeiten alle so. Es muss kein Datenbankserver installiert werden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren Sie **Node.js 24** -- siehe [Voraussetzungen](../setup/prerequisites.md). SQLite ist in Node eingebaut, daher ist nichts weiter nötig
- Richten Sie die API ein -- siehe [Lokale API-Einrichtung](./local-setup.md)

</div>

:::info
Vor Dezember 2026 verwendete die API eine MySQL-Datenbank pro Modul. MySQL wird nicht mehr unterstützt, und die `*_CONNECTION_STRING`-Einstellungen, `tools/migrations/` und die Befehle `yarn migrate` sind entfallen.
:::

## Architekturübersicht

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

In einer Gemeindedatei beginnt der Name jeder Tabelle mit ihrem Modul:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Wichtige Designentscheidungen

- **Eine Datei pro Gemeinde** -- Die Daten einer Gemeinde liegen in einer Datei, die nach ihrer Gemeinde-ID benannt ist. Jede Tabelle hat außerdem eine `churchId`-Spalte, und die Datei weist Zeilen ab, die zu einer anderen Gemeinde gehören.
- **Ein gemeinsames Verzeichnis** -- `shared.sqlite` enthält, was gefunden werden muss, bevor eine Gemeinde ausgewählt ist, oder was zu keiner einzelnen Gemeinde gehört: Benutzer und ihre Gemeindeverknüpfungen, Gemeinden, Anmelde- und OAuth-Datensätze, öffentliche Domain- und Subdomain-Routen, Bibel- und Liedkataloge sowie die [Content Commons](../architecture/commons.md).
- **Exklusiver Besitz durch Module** -- Die Tabellen eines Moduls werden nur vom eigenen Code dieses Moduls gelesen und beschrieben. Wenn ein anderes Modul die Daten benötigt, ruft es das Gateway des besitzenden Moduls auf, anstatt die Tabellen selbst abzufragen -- siehe [Modulübergreifende Kommunikation](./module-structure.md#cross-module-communication).
- **Repository-Muster ohne ORM** -- Der gesamte Datenzugriff erfolgt über Repository-Klassen, die mit dem Kysely-Query-Builder typisiertes SQL erstellen.

### So gelangt eine Abfrage zu ihrer Datei {#how-a-query-reaches-its-file}

Repositories verwenden den einfachen Tabellennamen (`people`, nicht `membership_people`). Die Methode `getDb()` des Moduls liefert eine Kysely-Instanz aus `KyselyPool`, die die Abfrage entweder an das gemeinsame Verzeichnis oder an die Datei der aktuellen Gemeinde schickt und dabei das Modulpräfix ergänzt.

Repositories schreiben weiterhin SQL im MySQL-Stil, den die API vor der Ausführung in SQLite übersetzt. Führen Sie `yarn test:sqlite` und `yarn test` aus, nachdem Sie eine Abfrage geändert haben, besonders eine mit Roh-SQL.

In Produktion und Demo läuft die API auf AWS Lambda, und ein privater Worker-Server besitzt die Dateien. Lokal und auf einem selbst gehosteten Server führt ein einziger Node-Prozess alles aus.

## Lokale Daten einrichten {#set-up-local-data}

`yarn dev` erstellt beim ersten Start eine leere Datenbank unter `.storage/development`. Die folgenden Befehle verwalten sie. Beenden Sie zuerst den Entwicklungsserver:

| Befehl | Funktion |
|---------|--------------|
| `yarn initdb` | Lokale Dateien erstellen oder vorhandene aktualisieren, ohne den Server zu starten |
| `yarn populateDemo` | Beispieldaten in ein leeres Entwicklungsverzeichnis einfügen |
| `yarn reset-demo` | Die aktuellen Daten beiseitelegen und mit frischen Beispieldaten neu beginnen |

`yarn reset-demo` löscht nichts. Der alte Ordner wird in `.storage/development.previous-<timestamp>` umbenannt.

:::warning
Halten Sie den gesamten Ordner zusammen, einschließlich seiner Schlüssel. Jeweils nur ein API-Prozess kann ihn öffnen.
:::

## Schemaänderungen {#schema-changes}

Es gibt keinen Migrationsbefehl, der ausgeführt werden muss. Die API aktualisiert die Dateien selbst:

- Das gemeinsame Verzeichnis wird beim Start der API aktualisiert.
- Die Datei einer Gemeinde wird aktualisiert, bevor die API diese Gemeinde bedient.

Jede Aktualisierung läuft in einer Transaktion und wird in der Datei vermerkt. Außerdem speichert die API vorher eine Kopie der Datei einer Gemeinde. Schlägt eine Aktualisierung fehl, bleiben die ursprünglichen Daten erhalten.

Wohin eine Änderung gehört, hängt von der Tabelle ab:

| Änderung | Datei im Api-Repo |
|--------|------|
| Tabellen in der Datei einer Gemeinde | Einen Eintrag zu `schemaMigrations` in `deploy/church-store/lifecycle.cjs` hinzufügen |
| Tabellen im gemeinsamen Verzeichnis | Einen Schritt in `tools/shared-trial/schema.mjs` hinzufügen |
| TypeScript-Typen | Die Datei `src/modules/<module>/db/DatabaseTypes.ts` des Moduls |

Bearbeiten Sie nie einen bereits veröffentlichten Schritt oder ein veröffentlichtes Basis-Layout. Lesen Sie [Eine Schemaänderung für Gemeinden ausliefern](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md), bevor Sie eine schreiben. Dort stehen das Eintragsformat, Tests und wie Sie eine Spalte sicher umbenennen oder umwandeln.

## Datenzugriffsmuster

Repositories erstellen Abfragen mit dem Kysely-Query-Builder gegen das typisierte Datenbankschema des Moduls, das über die `getDb()`-Funktion des Moduls bezogen wird. Eine typische Repository-Methode sieht so aus:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Repositories werden über `RepoManager` bezogen:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Nehmen Sie immer `churchId` in Ihre Abfragen auf, um die Multi-Tenant-Isolation aufrechtzuerhalten. Fragen Sie niemals mandantenübergreifend ab, es sei denn, Sie haben einen konkreten, autorisierten Grund dafür.
:::

## Modulübergreifende Referenzen

Es gibt keine Fremdschlüssel oder SQL-Joins über Modulgrenzen hinweg, auch wenn sich die Module einer Gemeinde eine Datei teilen. Ein Datensatz, der sich auf Daten eines anderen Moduls bezieht, speichert die ID dieses Datensatzes -- zum Beispiel trägt eine Spende im Giving-Modul die `personId` einer Person aus dem Membership-Modul -- und jede modulübergreifende Zusammensetzung erfolgt im Anwendungscode.

Diese Einschränkung macht die Modulgrenzen real: Das Schema jedes Moduls kann sich ändern, ohne gemeinsame Tabellen oder modulübergreifende Abfragen entwirren zu müssen.

## Verwandte Artikel

- **[Modulstruktur](./module-structure.md)** -- Wie Controller und Repositories innerhalb jedes Moduls organisiert sind
- **[Lokale API-Einrichtung](./local-setup.md)** -- Vollständige Schritt-für-Schritt-Anleitung zur Einrichtung
- **[Selbst-Hosting mit Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Sichern und Wiederherstellen der Dateien auf Ihrem eigenen Server
