---
title: "Environment Variables"
description: "Set up .env files for ChurchApps projects, pick the shared demo API or a local one, and fill in variables for B1 Admin, B1.church, B1 Checkin, and more."
---

# Environment Variables

<div class="article-intro">

Every ChurchApps project uses a `.env` file for local configuration. Each project includes a sample file that you copy and customize. This page covers the environment variables for APIs, web apps, and mobile apps, including how to choose between the demo and local API targets.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Install the [prerequisites](./prerequisites.md) for your project
- Clone the project repository you want to work on
- Review the [Project Overview](./project-overview.md) to understand which API modules your project needs

</div>

## General Pattern

1. Look for `dotenv.sample.txt` or `.env.sample` in the project root.
2. Copy it to `.env`.
3. Edit the values as needed.

```bash
# Example for a project with .env.sample
cp .env.sample .env

# Example for a project with dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**Never commit `.env` files to version control.** They contain secrets such as database credentials, API keys, and JWT secrets. All ChurchApps projects include `.env` in `.gitignore`, but always double-check before committing.
:::

## Choosing an API Target

The most important decision is where your frontend points for API calls. There are two options:

### Option 1: Demo APIs (Recommended for Frontend Development)

Use the shared demo environment. No local API or database setup needed. It runs the latest code from `main`, and its sample data is repopulated nightly.

```bash
# Base URL pattern
https://api.demo.churchapps.org/{module}

# Example module URLs
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
The staging environment (`api.staging.churchapps.org`, `api.staging.lessons.church`, and related hosts) has been retired. Some sample `.env` files may still contain staging URLs; replace them with the demo or local values shown on this page. There is no shared non-production Lessons API -- run [LessonsApi](https://github.com/ChurchApps/LessonsApi) locally (it listens on port `8090`) when you need one.
:::

### Option 2: Local API

Run the Api project on your machine. It creates its own SQLite database, so there is nothing else to install. See the [API local setup](../api/local-setup.md) guide.

```bash
# Base URL pattern
http://localhost:8084/{module}

# Example module URLs
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## API Environment Variables

The core **Api** project runs locally with no configuration. `.env.sample` lists the optional settings. `yarn dev` does not read a `.env` file, so export the ones you need in your shell before you start it. Here are the key variables:

### Shared Settings

| Variable | Description | Example |
|----------|-------------|---------|
| `SERVER_PORT` | HTTP port for the local dev server | `8084` |
| `CORS_ORIGIN` | Allowed CORS origins (`*` for local dev) | `*` |

The API generates its JWT secret and encryption key the first time it starts and keeps them with its data. Uploaded files are stored on disk.

### Database Storage

The database needs no settings for local development. The files are in `.storage/development` inside the Api folder (see [Database](../api/database.md)).

On a server you host yourself, these choose where the data goes:

| Variable | Description | Example |
|----------|-------------|---------|
| `API_SQLITE_HOME` | Folder for the database files | `/data` |
| `API_KEYS_DIR` | Folder for the generated keys | `/keys` |

Don't set these two for `yarn dev`, which refuses to start with them.

:::warning
MySQL is no longer supported. The API won't start while `DATABASE_URL`, a `*_CONNECTION_STRING` variable, or a variable starting with `MYSQL_` is set.
:::

### WebSocket Settings

| Variable | Description | Example |
|----------|-------------|---------|
| `SOCKET_URL` | WebSocket URL for clients to connect | `ws://localhost:8084` |

WebSocket connections share the HTTP port. The web apps still look for a local WebSocket on port `8087`, so when you run one against a local API, point it at `8084` or chat and other live features won't connect:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Web App Environment Variables

### B1Admin (React + Vite)

Sample file: `.env.sample`

| Variable | Description | Example (Demo) |
|----------|-------------|----------------|
| `REACT_APP_STAGE` | Environment name | `demo` |
| `PORT` | Dev server port | `3101` |
| `REACT_APP_API_BASE` | Single base URL for all ChurchApps APIs (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` are appended automatically) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | Content delivery URL | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google Analytics ID (optional) | `UA-123456789-1` |

For local API development, point the base URL at your local stack:

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

Sample file: `.env.sample`

| Variable | Description | Example (Demo) |
|----------|-------------|----------------|
| `NEXT_PUBLIC_API_BASE` | Single base URL for all ChurchApps APIs (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` are appended automatically) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | Content delivery URL | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google Analytics ID (optional) | `UA-123456789-1` |

:::info
Next.js requires the `NEXT_PUBLIC_` prefix for any environment variable that needs to be available in the browser. Server-only variables do not need this prefix.
:::

### LessonsApp (Next.js)

Sample file: `dotenv.sample.txt`

| Variable | Description | Example (Local LessonsApi) |
|----------|-------------|----------------------------|
| `STAGE` | Environment stage (leave unset or `dev` for local development) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | Lessons API URL | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | Content delivery URL | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | ChurchApps API base used for sign-in (only honored when `STAGE` is unset or `dev`) | `https://api.demo.churchapps.org` |

---

## Mobile App Environment Variables

### B1Checkin (React Native / Expo)

Sample file: `dotenv.sample.txt`

| Variable | Description | Example |
|----------|-------------|---------|
| `EXPO_PUBLIC_STAGE` | Picks the API set the app connects to: `dev` (local API at `http://127.0.0.1:8084`), `staging`, `selfhost`, or empty for production | `dev` |
| `EXPO_PUBLIC_API_ROOT` | `selfhost` only: base address of your API | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | `selfhost` only: base address of uploaded files | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | `selfhost` only: address of the church's B1App site | `https://church.example.org` |

B1Checkin uses only the Membership and Attendance API modules plus the content delivery URL; their addresses for each stage are set in `src/helpers/EnvironmentHelper.ts`. A server address entered on the tablet (`src/helpers/ServerHelper.ts`) overrides the stage.

:::info
Expo inlines only variables prefixed with `EXPO_PUBLIC_` into the app bundle. Restart the dev server with `yarn start --clear` after changing `.env`.
:::

---

## Quick Reference: Sample File Locations

| Project | Sample File |
|---------|-------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
