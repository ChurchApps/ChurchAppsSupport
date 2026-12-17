---
title: "Self-Hosting with Docker"
description: "Install a private B1 Admin, member portal, and API on your own machine with Docker and built-in SQLite storage, then upgrade and back it up with the b1 command."
---

# Self-Hosting with Docker

<div class="article-intro">

Run your own private instance of B1 Admin, the B1 member portal and website, and the API on any machine with Docker — a home server, a small VPS, or an on-prem box. One command installs it, one command upgrades it, and every upgrade takes a backup first. Data is stored in SQLite files, so there is no database server to run. Self-hosting is in beta.

</div>

## Quick Start

<div class="prereqs">
<h4>What You Need</h4>

- A Linux machine (or macOS / Windows with WSL or Git Bash — the `b1` helper is a bash script) with [Docker Engine](https://docs.docker.com/engine/install/) and Compose v2.24.4 or newer (included in Docker Desktop)
- About 2 GB of RAM and 5 GB of disk to run it, and more of both while the images build
- Outbound HTTPS access. Bible reading and search use the ChurchApps API
- For a public site: a domain name pointed at the machine, with ports 80 and 443 reachable

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Leave out `--domain` to run on `http://localhost`. The installer creates a `b1church` folder, writes a `.env`, builds the API, B1 Admin, and B1App images from the source on GitHub, and waits until the API reports healthy. Run it from a directory that doesn't already have a `b1church` folder. The API creates its database files and private keys on the first start.

Once a matching SQLite release is published, you can install prebuilt images instead of building them by adding `--version X.Y.Z`. The older `stable` images belong to the previous MySQL version and don't work with this installer.

When it finishes:

1. Open **https://church.example.org/admin** (or http://localhost/admin) and click **Register**.
2. Follow the in-app prompts to create your first church. You own that church. Its website and member portal are live at **https://church.example.org/** as soon as it exists.
3. If you need the **Server Admin** tools, [grant yourself server access](#grant-server-admin-access).

:::warning
Until you set up [email](#configuration), anyone who can reach the site can register with any address, because the server can't send a message to check it. Keep a new server behind a firewall while you set up mail and access.
:::

Everything runs behind one domain:

| Path | Service |
|------|---------|
| `/` | B1App — church website and member portal |
| `/admin` | B1Admin — staff dashboard |
| `/api` | API, uploaded files, and the live-updates websocket |

HTTPS is automatic: the bundled [Caddy](https://caddyserver.com/) proxy obtains and renews a Let's Encrypt certificate for the domain in `.env`. Only ports 80 and 443 are exposed. A `localhost` install accepts connections from the same machine only.

### Grant Server Admin Access {#grant-server-admin-access}

Registering never makes someone a server admin, not even the first account. Grant it from the machine that runs Docker, using the person's user ID and email address. First list the accounts to find the ID, and confirm directly with the person that the account is theirs:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Then grant access:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Have them sign out and sign in again. The **Server Admin** page then appears for them.

## The `b1` command

The installer leaves a `deploy/b1` script next to `docker-compose.yml`. It is the only thing you need day to day:

| Command | What it does |
|---------|--------------|
| `./deploy/b1 upgrade` | Take a backup, build the latest source (or pull the configured release), restart, and verify the API is healthy |
| `./deploy/b1 upgrade X.Y.Z` | Same, for a specific published release. Not for installs built from source |
| `./deploy/b1 backup` | Save the databases, uploaded files, keys, and `.env` into `backups/<timestamp>-<id>/`. The API stops briefly |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Replace all current data, files, keys, and settings with a backup |
| `./deploy/b1 rollback` | Restore the newest backup, including the release it was taken on |
| `./deploy/b1 status` | Installed version and container health |
| `./deploy/b1 logs api` | Follow a service's logs |

Published releases are one versioned bundle, so the three images always match. Release notes live under [B1Admin releases](https://github.com/ChurchApps/B1Admin/releases).

## Configuration

All settings live in `.env` next to `docker-compose.yml`. The installer fills in the required ones:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # what Caddy serves; http://localhost for a local install
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # how browsers and emails reach the site

# Email — strongly recommended; without it members can't reset their own passwords
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

After editing `.env`, apply it with `docker compose up -d --no-build`. The web apps work out which API to talk to from the address in the browser, so changing the domain only needs `SITE_ADDRESS` and `PUBLIC_URL` updated and a restart — no rebuild.

:::warning
The API keeps its sign-in and encryption keys on the `api-keys` volume, not in `.env`. The encryption key protects stored payment-gateway and storage credentials, and nothing can read them if it is lost. `./deploy/b1 backup` includes the keys and your `.env`, so treat every backup as a secret.
:::

### Moving to a domain later

If you installed on `localhost` and later want it public: point DNS at the machine, set `DOMAIN`, `SITE_ADDRESS` (the bare domain), `PUBLIC_URL` (`https://` + domain), and `B1_BIND_ADDRESS=0.0.0.0` in `.env`, then `docker compose up -d --no-build`. Caddy fetches a certificate on the first request.

## Email, Giving, Multi-Site, and Integrations

These use the same environment variables as a Railway install, set in `.env` instead of the Railway dashboard:

- **[Email / SMTP](./railway-template.md#1-email-highly-recommended)** — provider walkthroughs for Resend, Brevo, and Gmail
- **[Multi-site](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — unlimited churches per instance. `/` serves the church whose slug is `DEFAULT_CHURCH_SLUG` (the first church is `church`); point extra domains at the box and map them under **Settings → Domains** in B1Admin
- **[Online giving](./railway-template.md#4-online-giving-stripe--paypal)** — configured per church in the admin UI
- **[Optional integrations](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Bible lookups need no key; the server reads them from the ChurchApps API
- **[Push notifications](#push-notifications)** — `WEB_PUSH_*`; the installer leaves these blank, so push is off until you add them

Invitations and other church-sent email are enabled automatically on a self-hosted instance (the hosted service gates these behind a manual review to protect its sender reputation).

## Push Notifications

Browser and mobile web push stay off until the server has a VAPID key pair. The installer does not create one. Until you add it, the mobile web app's Notifications page says push isn't turned on for the site.

1. Generate a key pair. This only needs Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Add the two values to `.env`. `WEB_PUSH_SUBJECT` is optional, and is the contact address push services see:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Apply them:

   ```bash
   docker compose up -d --no-build
   ```

4. To confirm, open **Server Admin → Server Health** in B1Admin (this needs [server admin access](#grant-server-admin-access)). Both Web Push keys should show as configured. Members can then turn on notifications from the mobile web app.

:::warning
Keep the same keys once members have enrolled. Changing them invalidates every existing subscription, and each device has to register again.
:::

## Data, Backups, and File Storage {#data-backups-and-file-storage}

Four named Docker volumes hold all state:

| Volume | Contents |
|--------|----------|
| `b1church_api-data` | The shared database, one database file per church, and local snapshots |
| `b1church_api-keys` | Generated sign-in and encryption keys |
| `b1church_api-content` | Uploaded files — photos, documents, website images |
| `b1church_caddy-data` | TLS certificates |

`./deploy/b1 backup` writes a consistent copy of the first three plus `.env` to a new folder under `backups/`, with checksums. The API stops for a moment while it runs. Schedule it with cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Copy the backup folders off the machine, and encrypt them first. They contain your members' data and the keys that unlock stored credentials. Old backups aren't removed for you, so delete the ones you no longer need.

Uploaded files are always stored on the `api-content` volume, so make sure the disk has room for your media.

:::warning
Never run `docker compose down -v` on a live installation. The `-v` deletes the volumes and everything in them.
:::

### Restoring on a new machine

Copy the deployment folder and the backup to the new machine, build or pull the same version of the images, and run `./deploy/b1 restore backups/<timestamp>-<id>` with the same Compose project name. Caddy requests its own certificates. Then check that you can sign in, choose your church, and open an uploaded file. Only restore backups you trust.

## Updating

```bash
./deploy/b1 upgrade
```

In order: takes a backup, builds or pulls the new images, restarts the containers, and waits for the health check. If anything fails it stops and tells you to run `./deploy/b1 rollback`, which restores that backup. Anything entered after the backup is lost when you roll back.

The API upgrades its own database files. The shared database is upgraded as the API starts, and each church's file is upgraded before that church is served. There is no separate database command to run.

If you build from source, a rollback uses the images currently on the machine. Note which source versions you were running so you can rebuild them if you need to go back.

## If You Installed the MySQL Version {#mysql-installations}

Installs made before December 16, 2026 keep their data in MySQL. The current version can't read it, and there is no automatic conversion.

- Keep your existing folder, Docker volumes, and backups as they are. Don't replace `docker-compose.yml` or the `deploy` folder with the current files.
- If you do, the new `b1` command stops with "Legacy MySQL installation detected" and changes nothing.
- To try the SQLite version, install it on another machine as a new, empty server.

## Building from local source {#building-from-source}

To build from your own checkouts instead of GitHub, clone B1Admin, Api, and B1App side by side and run this from the B1Admin folder:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Then add `API_CONTEXT` and `B1APP_CONTEXT` to the generated `.env` so later upgrades use the same folders. Each can also be a git ref. To run only the API, see [Run the API on your own server](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `api` container restarts in a loop | a failed database upgrade, missing key files, or old database settings in the environment | `./deploy/b1 logs api` shows the cause. Keep the original files and your backups before you change anything |
| `api` logs "does not match the persistent key" | `JWT_SECRET` or `ENCRYPTION_KEY` was added to the environment with a different value | remove the setting; the API uses the keys it generated |
| Browser shows a certificate warning | DNS not pointing here yet, or port 80/443 blocked | fix DNS / firewall; Caddy retries on its own |
| `/` shows a dashboard instead of the website | no church yet, or `DEFAULT_CHURCH_SLUG` doesn't match | create the church, or set the slug from **Settings → Church** |
| "Check your email" but no email arrives | `MAIL_SYSTEM=SMTP` with bad credentials | fix credentials, or unset `MAIL_SYSTEM` to disable email |
| Mobile web app says push notifications aren't turned on | no VAPID keys on the server | add them as described in [Push Notifications](#push-notifications) |
| Chat / live features silent | websocket blocked by another proxy in front | the socket is on `/api/` over the same port; allow `Upgrade` headers |
| `install` refuses: "Existing SQLite data" | an earlier install left its data volume behind | put the matching `.env` back and use `./deploy/b1 upgrade`, or choose a new project name |
| `b1` refuses: "Legacy MySQL installation detected" | the folder or project belongs to a MySQL install | see [If You Installed the MySQL Version](#mysql-installations) |
| Bible reading or search fails | the server can't reach `api.churchapps.org` | allow outbound HTTPS |

Still stuck? Open an issue at [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) with the output of `./deploy/b1 logs`.

## Related Articles

- **[Self-Hosting on Railway](./railway-template.md)** — the shared email, domain, multi-site, and giving guides
- **[Initial Setup](../../getting-started/initial-setup.md)** — first steps after your church is created
- **[Local API Setup](../api/local-setup.md)** — running the stack directly for development
