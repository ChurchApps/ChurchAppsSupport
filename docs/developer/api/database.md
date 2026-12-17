---
title: "Database"
description: "Learn how the ChurchApps API stores data in SQLite: a shared directory database plus one file per church, how the files are upgraded, and how repositories query them."
---

# Database

<div class="article-intro">

The ChurchApps API stores everything in **SQLite**. A shared directory database holds accounts and the list of churches, and every church has a database file of its own. Local development, self-hosted installs, the demo site, and production all work this way. There is no database server to install.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Install **Node.js 24** -- see [Prerequisites](../setup/prerequisites.md). SQLite is built into Node, so nothing else is needed
- Set up the API -- see [Local API Setup](./local-setup.md)

</div>

:::info
Before December 2026 the API used one MySQL database per module. MySQL is no longer supported, and the `*_CONNECTION_STRING` settings, `tools/migrations/`, and the `yarn migrate` commands are gone.
:::

## Architecture Overview

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Inside a church file, each table's name starts with its module:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Key Design Decisions

- **One file per church** -- A church's data sits in a file named for its church ID. Every table also has a `churchId` column, and the file rejects rows that belong to another church.
- **A shared directory** -- `shared.sqlite` holds what has to be found before a church is chosen, or that belongs to no single church: users and their church links, churches, sign-in and OAuth records, public domain and subdomain routes, Bible and song catalogs, and the [Content Commons](../architecture/commons.md).
- **Exclusive ownership by module** -- A module's tables are read and written only by that module's own code. When another module needs the data, it calls the owning module's gateway rather than querying the tables itself -- see [Cross-Module Communication](./module-structure.md#cross-module-communication).
- **Repository pattern without an ORM** -- All data access goes through repository classes that build typed SQL with the Kysely query builder.

### How a query reaches its file

Repositories use the plain table name (`people`, not `membership_people`). The module's `getDb()` returns a Kysely instance from `KyselyPool`, which sends the query to either the shared directory or the current church's file and adds the module prefix on the way.

Repositories still write MySQL-flavored SQL, which the API translates to SQLite before running it. Run `yarn test:sqlite` and `yarn test` after changing a query, especially one with raw SQL.

In production and demo, the API runs on AWS Lambda and a private worker server owns the files. Locally and on a self-hosted server, one Node process does everything.

## Set Up Local Data

`yarn dev` creates an empty database under `.storage/development` the first time it runs. These commands manage it. Stop the dev server first:

| Command | What it does |
|---------|--------------|
| `yarn initdb` | Create the local files, or upgrade existing ones, without starting the server |
| `yarn populateDemo` | Add sample data to an empty development directory |
| `yarn reset-demo` | Set the current data aside and start over with fresh sample data |

`yarn reset-demo` doesn't delete anything. It renames the old folder to `.storage/development.previous-<timestamp>`.

:::warning
Keep the whole folder together, including its keys. Only one API process can open it at a time.
:::

## Schema Changes

There is no migration command to run. The API brings files up to date itself:

- The shared directory is upgraded when the API starts.
- A church's file is upgraded before the API serves that church.

Each upgrade runs in a transaction and is recorded in the file, and the API saves a copy of a church's file first. If an upgrade fails, the original data stays in place.

Where a change goes depends on the table:

| Change | File in the Api repo |
|--------|------|
| Tables in a church's file | Add an entry to `schemaMigrations` in `deploy/church-store/lifecycle.cjs` |
| Tables in the shared directory | Add a step in `tools/shared-trial/schema.mjs` |
| TypeScript types | The module's `src/modules/<module>/db/DatabaseTypes.ts` |

Never edit a step, or a baseline layout, that has already been released. Read [Shipping a church schema change](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) before you write one. It covers the entry format, tests, and how to rename or convert a column safely.

## Data Access Pattern

Repositories build queries with the Kysely query builder against the module's typed database schema, obtained through the module's `getDb()` function. A typical repository method looks like this:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Repositories are obtained via `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Always include `churchId` in your queries to maintain multi-tenant isolation. Never query across tenants unless you have a specific, authorized reason to do so.
:::

## Cross-Module References

There are no foreign keys or SQL joins across module boundaries, even though a church's modules share a file. A record that relates to another module's data stores that record's id -- for example, a donation in the giving module carries the `personId` of a person in the membership module -- and any cross-module composition happens in application code.

This constraint is what makes the module boundaries real: each module's schema can change without untangling shared tables or cross-module queries.

## Related Articles

- **[Module Structure](./module-structure.md)** -- How controllers and repositories are organized within each module
- **[Local API Setup](./local-setup.md)** -- Full step-by-step setup guide
- **[Self-Hosting with Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Backing up and restoring the files on your own server
