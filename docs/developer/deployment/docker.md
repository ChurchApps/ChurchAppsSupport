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

The installer detects the operating system and installs Docker and the ChurchApps services. It places the installation in `/opt/b1church`. Ports 80 and 443 are open on all IPv4 interfaces by default. Use your firewall to control which devices can reach the server.

When installation finishes, it prints a private setup link. Open that link in a browser on the same computer where you ran the installer, then register within 30 minutes. The first account created through this link becomes the server administrator. Keep the full link private, including anything after `#`. If the link expires before registration, run `sudo b1 setup-link` on the server to create another.

You can register with an email address such as `alex@gmail.com` without configuring a mail server. The address is used as the login name. Without outgoing email, password reset emails, invitations, and address verification are unavailable. In-app alerts still work. Set up your own SMTP service later if you need email delivery.

The installer needs outbound internet access to download the release and Docker images. Bible reading and search use the ChurchApps API. An API key or account is not required to install.

### Grant Server Admin Access {#grant-server-admin-access}

The private setup link grants server administrator access to the first account registered through it. For manual grants and recovery, follow the [B1Admin self-hosting guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md).

## Use a domain

You can start using the server on your local network. For access from the internet, give it a stable public IP address, create a DNS **A** record such as `church.example.org` pointing to that address, and allow TCP ports 80 and 443 through your router and firewall. Add an AAAA record only if IPv6 is configured and reachable. The bundled Caddy service obtains and renews HTTPS certificates automatically once DNS points to the server and the ports are reachable.

After DNS is set up, install with your domain using the command below. For an existing installation, configure `DOMAIN`, `SITE_ADDRESS`, and `PUBLIC_URL` in the private `.env` file, then restart the stack. See the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) for details. Do not share the `.env` file. It contains private settings and secrets.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

## Push notifications {#push-notifications}

Push notifications require an optional VAPID public and private key pair. Other optional integrations include SMTP, Pexels, YouTube, Vimeo, OpenAI/OpenRouter, and reCAPTCHA. Bible lookup and Lessons use existing ChurchApps services and do not require a key. Follow the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) to configure optional features.

## Data, Backups, and File Storage {#data-backups-and-file-storage}

The installation keeps application data, uploaded files, secrets, and backups in Docker volumes and the private installation directory. The `b1 backup` command creates a checksummed snapshot containing the databases, files, keys, and settings. Keep an encrypted copy away from the server. See the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) for backup and restore instructions.

## Manage the server

The system installer provides the `b1` command. Run these commands on the server:

| Task | Command |
| --- | --- |
| Check health, disk space, and backups | `sudo b1 doctor` |
| Check version and running services | `sudo b1 status` |
| Upgrade to the current stable release | `sudo b1 update` |
| Restart services | `sudo b1 restart` |
| Reset a password locally | `sudo b1 reset-password` |
| Create a new setup link before anyone registers | `sudo b1 setup-link` |
| Restore a backup | `sudo b1 restore` |
| Uninstall ChurchApps and keep your data | `sudo b1 uninstall` |

An upgrade takes a backup first. Nightly backups are scheduled automatically. Check their status with `sudo b1 doctor`. To make a separate encrypted copy, mount a private drive and configure a backup destination with `sudo b1 backup-target /path/to/backup`, then run `sudo b1 backup`. Keep a separate copy because backups on the server do not protect against disk failure or loss of the server.

Uninstall asks `Continue with uninstall? [y/N]`. Press Enter to cancel, or type `y` or `yes` to continue. It stops ChurchApps and removes its containers and system services. Your data, uploaded files, settings, and backups are preserved.

To restore a snapshot on the installed server, run `sudo b1 restore` and select it. The restore replaces current data, files, keys, and settings. For a new server, use `--recover` with the installer and a trusted managed snapshot. Follow the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) for recovery steps.

## Existing installations

**MySQL installations:** Do not run the current installer over an older MySQL installation. The current release uses SQLite and does not convert MySQL data. Keep the old deployment, volumes, and backups intact while planning a separate migration.

**Earlier SQLite installations:** Owners of an older standard SQLite installation in `/opt/b1church` can migrate it with:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

Make an independent backup first. MySQL and custom Compose overlays need a separate migration plan.

## Troubleshooting

- If the installer reports that ports are occupied, use `sudo ss -ltnp` to identify the service on ports 80 or 443.
- If HTTPS does not start, confirm the DNS record points to the server and that TCP ports 80 and 443 can reach it. Check logs with `sudo b1 logs caddy`.
- Check the service and backup status with `sudo b1 doctor`, and see recent logs with `sudo b1 logs`.
- If an upgrade fails, inspect `sudo b1 status`. Restore the latest snapshot with `sudo b1 rollback` if needed.
- For build-from-source installs, local code changes, or separate Checkin/Transfer sites, consult the [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md).
