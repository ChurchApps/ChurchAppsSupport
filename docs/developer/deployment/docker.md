---
title: "Self-Hosting with Docker"
description: "Install and manage B1Admin, the member portal, and API on your own Linux server."
---

# Self-Hosting with Docker

Run B1Admin, the member portal, and the API on a Linux computer you manage, such as a home server, office server, or VPS. The installer sets up Docker, the applications, automatic HTTPS, and nightly backups. The stack uses SQLite and does not need a separate database server.

## Install

The simple installation path supports **Omarchy** and **Ubuntu 24.04**. Open a terminal on the server and run:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

The installer detects the operating system and installs Docker and the ChurchApps services. On any other Linux system, running it with `sudo` stops with **Automatic setup supports Omarchy and Ubuntu.** On those systems, install Docker Engine with Compose v2.24.4 or newer yourself and follow the manual steps in the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md). It places the installation in `/opt/b1church`. Ports 80 and 443 are open on all IPv4 interfaces by default. Use your firewall to control which devices can reach the server.

When installation finishes, it prints a private setup link. Open that link in a browser on the same computer where you ran the installer, then register within 30 minutes. The first account created through this link becomes the server administrator. Keep the full link private, including anything after `#`. If the link expires before registration, run `sudo b1 setup-link` on the server to create another.

You can register with an email address such as `alex@gmail.com` without configuring a mail server. The address is used as the login name. Without outgoing email, password reset emails, invitations, and address verification are unavailable. In-app alerts still work. Set up your own SMTP service later if you need email delivery.

The installer needs outbound internet access to download the release and Docker images. Bible reading and search use the ChurchApps API. An API key or account is not required to install.

### Grant Server Admin Access {#grant-server-admin-access}

If you registered through the ordinary sign-up page, creating a church does not give you server access. To grant full access across all churches, confirm the account ID and sign-in address on the intended administrator’s Profile page. Replace both placeholders in the command below and have the administrator sign in again.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Use a domain

You can start using the server on your local network. For access from the internet, give it a stable public IP address, create a DNS **A** record such as `church.example.org` pointing to that address, and allow TCP ports 80 and 443 through your router and firewall. Add an AAAA record only if IPv6 is configured and reachable. The bundled Caddy service obtains and renews HTTPS certificates automatically once DNS points to the server and the ports are reachable.

**For a new installation**, replace the example domain and use this command instead of the basic install command.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**For an existing installation**, edit the following entries in `/opt/b1church/.env`. Keep the file private because it contains secrets.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Run `sudo docker compose up -d --no-build` from `/opt/b1church` to apply the changes. Check the certificate and sign in at `https://church.example.org/admin/` from another device.

## Push notifications {#push-notifications}

To enable web push, generate a VAPID key pair on the server.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Save both keys in the Web Push settings and keep the private key secret. Clients must use the matching public key. Other integrations such as SMTP, Pexels, YouTube, Vimeo and reCAPTCHA are optional. Use HTTPS or localhost when entering credentials.

## Data, Backups, and File Storage {#data-backups-and-file-storage}

The installation keeps application data, uploaded files, secrets, and backups in Docker volumes and the private installation directory. The `sudo b1 backup` command creates a checksummed snapshot containing the databases, files, keys, and settings. Keep an encrypted copy away from the server. See the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) for backup and restore instructions.

## Manage the server

In your own B1Admin site, open **Server Admin → Host management** to check status, configure integrations, schedule or take backups, restore a snapshot, upgrade or roll back. If Admin disconnects during maintenance, reconnect and check status before retrying. Restoring or rolling back discards changes made after the snapshot.

You can also run these commands in a terminal on the server.

| Task | Command |
| --- | --- |
| Check health, disk space, and backups | `sudo b1 doctor` |
| Check version and running services | `sudo b1 status` |
| Upgrade to the current stable release | `sudo b1 update` |
| Restart services | `sudo b1 restart` |
| Reset a password locally | `sudo b1 reset-password` |
| Create a new setup link before anyone registers | `sudo b1 setup-link` |
| Create a backup | `sudo b1 backup` |
| Roll back to the latest snapshot | `sudo b1 rollback` |
| Restore a backup | `sudo b1 restore` |
| Uninstall ChurchApps and keep your data | `sudo b1 uninstall` |

An upgrade takes a backup first. Nightly backups run at 3 a.m. server time by default. Check their status with `sudo b1 doctor`. For a second copy, mount an encrypted drive and create a private directory owned by root with permissions `700`. Run `sudo b1 backup-target /mnt/backup/churchapps` using your directory path, then `sudo b1 backup`. The destination provides the encryption.

Uninstall asks `Continue with uninstall? [y/N]`. Press Enter to cancel, or type `y` or `yes` to continue. It stops ChurchApps and removes its containers and system services. Your data, uploaded files, settings, and backups are preserved.

### Restore on a new server

Mount a trusted backup on a fresh server with empty Docker storage. Replace the example path with the snapshot directory. Only use backups you trust because they include executable files and credentials.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Reapply any custom backup schedule or external destination. Check sign-in and uploaded files before moving traffic to the new server.

## Existing installations {#mysql-installations}

**MySQL installations** require a separate migration. The current installer does not convert MySQL databases. Keep the old deployment, volumes and backups intact.

For an **earlier standard SQLite installation** in `/opt/b1church`, make an independent backup before migrating. Custom Compose overlays require a separate plan.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Optional check-in and transfer sites {#optional-clients}

A source build can also run the B1Checkin web kiosk and the B1Transfer import/export tool as their own sites on the same server. Add `--checkin`, `--transfer`, or both to the install command. These options switch the install to a source build, which needs more time and memory (the installer warns below about 6 GB of RAM) and can't be combined with `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Option | Local address | With `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Create DNS records for each subdomain you enable, pointing to the same server. The installer prints each site's address when it finishes. In B1Admin, **Settings** then shows **Import/Export** and **B1Checkin** links to the enabled sites. Each site has its own sign-in; links don't carry your B1Admin session. All data stays in the existing API volumes. To add the sites to an existing installation, see the [optional client instructions](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer can also be built and hosted on its own against any ChurchApps API. See [Host B1Transfer yourself](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

The B1 Church Checkin app from the app stores can also use your server, with no separate build. Enter your API address, such as `https://church.example.org/api`, on the tablet. See [Using Your Own B1 Server](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Crash reports from the app still go to ChurchApps, and updates still come from the app stores and ChurchApps, so use the `--checkin` site or your own build if a station must contact only your network.

## Lessons.church API {#lessons-api}

The installer doesn't include Lessons.church. To run your own LessonsApi, build its Docker image from the [LessonsApi repository](https://github.com/ChurchApps/LessonsApi) and give it the same `jwt` and `encryption` key files your ChurchApps API uses, so sign-ins work across both. It stores its SQLite database and uploaded files on one persistent `/data` volume, creating an empty database on first start and upgrading it on later starts. Run one container per database, stop it before copying the volume for a backup, and set `CONTENT_ROOT` to the public HTTPS address of its `/content` path when it sits behind a reverse proxy. The image has no curriculum or Scripture data; upload ready-to-play video files. See the repository's README for the commands.

## Building from local source {#building-from-source}

For development builds, see the [B1Admin operator guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) and [optional client instructions](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Record the source revisions you build so you can recreate the images during recovery.

## Troubleshooting

- If the installer reports that ports are occupied, use `sudo ss -ltnp` to identify the service on ports 80 or 443.
- If HTTPS does not start, confirm the DNS record points to the server and that TCP ports 80 and 443 can reach it. Check logs with `sudo b1 logs caddy`.
- Check the service and backup status with `sudo b1 doctor`, and see recent logs with `sudo b1 logs`.
- If an upgrade fails, inspect `sudo b1 status`. Restore the latest snapshot with `sudo b1 rollback` if needed.
