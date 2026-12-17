---
title: "Self-Hosting gamit ang Docker"
description: "I-install ang pribadong B1 Admin, B1 member portal, at API sa sarili mong makina gamit ang Docker at built-in na SQLite storage, saka i-upgrade at i-backup gamit ang b1 command."
---

# Self-Hosting gamit ang Docker

<div class="article-intro">

Patakbuhin ang sarili mong pribadong instance ng B1 Admin, ng B1 member portal at website, at ng API sa anumang makina na may Docker -- isang home server, maliit na VPS, o on-prem na box. Iisang command ang nag-i-install nito, iisang command ang nag-a-upgrade, at kumukuha muna ng backup ang bawat upgrade. Nakaimbak ang datos sa mga SQLite file, kaya walang database server na kailangang patakbuhin. Beta pa ang self-hosting.

</div>

## Mabilisang Simula

<div class="prereqs">
<h4>Ano ang Kailangan Mo</h4>

- Isang Linux na makina (o macOS / Windows na may WSL o Git Bash -- ang helper na `b1` ay isang bash script) na may [Docker Engine](https://docs.docker.com/engine/install/) at Compose v2.24.4 o mas bago (kasama sa Docker Desktop)
- Mga 2 GB na RAM at 5 GB na disk para patakbuhin ito, at higit pa sa dalawa habang bumubuo ang mga image
- Outbound na HTTPS access. Gumagamit ang pagbabasa at paghahanap ng Bible ng ChurchApps API
- Para sa pampublikong site: isang domain name na nakaturo sa makina, at naaabot ang mga port 80 at 443

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Huwag isama ang `--domain` para tumakbo sa `http://localhost`. Gumagawa ang installer ng folder na `b1church`, nagsusulat ng `.env`, nagbu-build ng mga image ng API, B1 Admin, at B1App mula sa source sa GitHub, at naghihintay hanggang iulat ng API na healthy. Patakbuhin ito mula sa direktoryong walang folder na `b1church` pa. Ginagawa ng API ang mga database file at pribadong key nito sa unang pagsisimula.

Kapag nailabas na ang katugmang SQLite release, maaari mong i-install ang mga prebuilt na image sa halip na buuin ang mga ito sa pamamagitan ng pagdagdag ng `--version X.Y.Z`. Ang mas lumang `stable` na image ay para sa nakaraang bersyon ng MySQL at hindi gumagana sa installer na ito.

Kapag natapos na:

1. Buksan ang **https://church.example.org/admin** (o http://localhost/admin) at i-click ang **Register**.
2. Sundin ang mga prompt sa loob ng app para gumawa ng unang simbahan mo. Ikaw ang may-ari ng simbahang iyon. Live na ang website at member portal nito sa **https://church.example.org/** sa sandaling mabuo ito.
3. Kung kailangan mo ang mga tool ng **Server Admin**, [bigyan ang sarili mo ng server access](#grant-server-admin-access).

:::warning
Hangga't hindi mo pa naise-set up ang [email](#configuration), sinumang makaabot sa site ay maaaring magparehistro gamit ang kahit anong address, dahil hindi kayang magpadala ng server ng mensahe para i-verify ito. Ilagay sa likod ng firewall ang bagong server habang inaayos mo ang mail at access.
:::

Lahat ay tumatakbo sa likod ng iisang domain:

| Path | Serbisyo |
|------|---------|
| `/` | B1App -- website ng simbahan at member portal |
| `/admin` | B1Admin -- dashboard ng staff |
| `/api` | API, mga na-upload na file, at ang websocket ng live na update |

Awtomatiko ang HTTPS: kumukuha at nagre-renew ang kasamang proxy na [Caddy](https://caddyserver.com/) ng Let's Encrypt na certificate para sa domain sa `.env`. Tanging ang mga port 80 at 443 ang nakalantad. Ang `localhost` install ay tumatanggap lamang ng koneksyon mula sa parehong makina.

### Bigyan ng Server Admin Access {#grant-server-admin-access}

Hindi kailanman nagiging server admin ang isang tao sa pagpaparehistro, kahit ang unang account. Ibigay ito mula sa makinang nagpapatakbo ng Docker, gamit ang user ID at email address ng tao. Una, ilista ang mga account para mahanap ang ID, at kumpirmahin nang direkta sa tao na sa kanya ang account:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Pagkatapos, ibigay ang access:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Ipasa sa kanila na mag-sign out at mag-sign in muli. Lalabas na sa kanila ang pahinang **Server Admin**.

## Ang command na `b1`

Nag-iiwan ang installer ng script na `deploy/b1` sa tabi ng `docker-compose.yml`. Ito ang tanging kailangan mo araw-araw:

| Command | Ano ang ginagawa nito |
|---------|--------------|
| `./deploy/b1 upgrade` | Kumuha ng backup, buuin ang pinakabagong source (o hilahin ang naka-configure na release), i-restart, at i-verify na healthy ang API |
| `./deploy/b1 upgrade X.Y.Z` | Pareho, para sa partikular na nailabas na release. Hindi para sa mga install na binuo mula sa source |
| `./deploy/b1 backup` | I-save ang mga database, mga na-upload na file, key, at `.env` sa `backups/<timestamp>-<id>/`. Saglit na hihinto ang API |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Palitan ang lahat ng kasalukuyang datos, file, key, at setting ng backup |
| `./deploy/b1 rollback` | Ibalik ang pinakabagong backup, kasama ang release kung saan ito kinuha |
| `./deploy/b1 status` | Naka-install na bersyon at kalusugan ng container |
| `./deploy/b1 logs api` | Sundan ang logs ng isang serbisyo |

Ang mga nailabas na release ay iisang bundle na may bersyon, kaya laging magkakatugma ang tatlong image. Nasa ilalim ng [B1Admin releases](https://github.com/ChurchApps/B1Admin/releases) ang mga release note.

## Configuration

Nasa `.env` sa tabi ng `docker-compose.yml` ang lahat ng setting. Pinupunan ng installer ang mga kailangan:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # ano ang ihahain ng Caddy; http://localhost para sa lokal na install
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # paano nakakarating ang mga browser at email sa site

# Email -- lubos na inirerekomenda; kung wala, hindi makakapag-reset ng sariling password ang mga miyembro
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Pagkatapos i-edit ang `.env`, ilapat ito gamit ang `docker compose up -d --no-build`. Tinutukoy ng mga web app kung aling API ang kakausapin mula sa address sa browser, kaya ang pagpapalit ng domain ay kailangan lang i-update ang `SITE_ADDRESS` at `PUBLIC_URL` at mag-restart -- walang rebuild.

:::warning
Nasa `api-keys` volume ang mga sign-in at encryption key ng API, hindi sa `.env`. Pinoprotektahan ng encryption key ang mga naka-store na credential ng payment gateway at storage, at walang makakabasa sa mga ito kapag nawala ito. Kasama sa `./deploy/b1 backup` ang mga key at ang iyong `.env`, kaya ituring na sikreto ang bawat backup.
:::

### Paglipat sa domain sa hinaharap

Kung nag-install ka sa `localhost` at gusto mo itong gawing pampubliko sa bandang huli: ituro ang DNS sa makina, itakda ang `DOMAIN`, `SITE_ADDRESS` (ang bare na domain), `PUBLIC_URL` (`https://` + domain), at `B1_BIND_ADDRESS=0.0.0.0` sa `.env`, pagkatapos `docker compose up -d --no-build`. Kukuha ng certificate ang Caddy sa unang request.

## Email, Giving, Multi-Site, at mga Integration

Gumagamit ang mga ito ng parehong environment variable gaya ng Railway install, itinakda sa `.env` sa halip na sa Railway dashboard:

- **[Email / SMTP](./railway-template.md#1-email-highly-recommended)** -- mga gabay ng provider para sa Resend, Brevo, at Gmail
- **[Multi-site](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** -- walang limitasyong simbahan kada instance. Ang `/` ay naghahain ng simbahang ang slug ay `DEFAULT_CHURCH_SLUG` (ang unang simbahan ay `church`); ituro ang mga dagdag na domain sa box at i-map ang mga ito sa ilalim ng **Settings → Domains** sa B1Admin
- **[Online giving](./railway-template.md#4-online-giving-stripe--paypal)** -- naka-configure kada simbahan sa admin UI
- **[Mga opsyonal na integration](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Hindi nangangailangan ng key ang Bible lookup; binabasa ito ng server mula sa ChurchApps API
- **[Push notifications](#push-notifications)** -- `WEB_PUSH_*`; blangko ang iniiwan ng installer, kaya naka-off ang push hangga't hindi mo idinadagdag ang mga ito

Awtomatikong naka-enable sa self-hosted na instance ang mga imbitasyon at iba pang email na ipinapadala ng simbahan (ginagawang manual na review muna ng hosted na serbisyo ang mga ito para protektahan ang reputasyon ng sender nito).

## Push Notifications {#push-notifications}

Nananatiling naka-off ang browser at mobile web push hangga't walang VAPID key pair ang server. Hindi gumagawa ng isa ang installer. Hangga't hindi mo ito idinadagdag, sinasabi ng pahina ng Notifications ng mobile web app na hindi naka-on ang push para sa site.

1. Gumawa ng key pair. Docker lang ang kailangan nito:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Idagdag ang dalawang halaga sa `.env`. Opsyonal ang `WEB_PUSH_SUBJECT`, at ito ang contact address na nakikita ng mga push service:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Ilapat ang mga ito:

   ```bash
   docker compose up -d --no-build
   ```

4. Para makumpirma, buksan ang **Server Admin → Server Health** sa B1Admin (kailangan nito ng [server admin access](#grant-server-admin-access)). Dapat ipakitang naka-configure ang parehong Web Push key. Maaari nang i-on ng mga miyembro ang notification mula sa mobile web app.

:::warning
Panatilihin ang parehong key kapag nakapag-enroll na ang mga miyembro. Kapag binago ang mga ito, mawawalan ng bisa ang bawat umiiral na subscription, at kailangang magparehistro muli ang bawat device.
:::

## Data, Backup, at File Storage {#data-backups-and-file-storage}

Apat na pinangalanang Docker volume ang naglalaman ng lahat ng estado:

| Volume | Nilalaman |
|--------|----------|
| `b1church_api-data` | Ang shared database, isang database file bawat simbahan, at mga lokal na snapshot |
| `b1church_api-keys` | Mga nabuong sign-in at encryption key |
| `b1church_api-content` | Mga na-upload na file -- mga larawan, dokumento, website image |
| `b1church_caddy-data` | Mga TLS certificate |

Ang `./deploy/b1 backup` ay sumusulat ng pare-parehong kopya ng unang tatlo kasama ang `.env` sa bagong folder sa ilalim ng `backups/`, may checksum. Saglit na humihinto ang API habang tumatakbo ito. Mag-iskedyul gamit ang cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Kopyahin ang mga backup folder sa labas ng makina, at i-encrypt muna ang mga ito. Naglalaman ang mga ito ng datos ng mga miyembro mo at ng mga key na nagbubukas ng mga naka-store na credential. Hindi awtomatikong tinatanggal ang mga lumang backup, kaya burahin ang mga hindi mo na kailangan.

Laging naka-store sa `api-content` volume ang mga na-upload na file, kaya tiyaking may espasyo ang disk para sa media mo.

:::warning
Huwag kailanman patakbuhin ang `docker compose down -v` sa isang live na installation. Binubura ng `-v` ang mga volume at lahat ng nasa loob ng mga ito.
:::

### Pag-restore sa bagong makina {#restoring-on-a-new-machine}

Kopyahin ang deployment folder at ang backup sa bagong makina, buuin o hilahin ang parehong bersyon ng mga image, at patakbuhin ang `./deploy/b1 restore backups/<timestamp>-<id>` gamit ang parehong Compose project name. Kumukuha ng sarili nitong certificate ang Caddy. Pagkatapos, tiyakin na makakapag-sign in ka, mapipili ang simbahan mo, at mabubuksan ang isang na-upload na file. I-restore lamang ang mga backup na pinagkakatiwalaan mo.

## Pag-update

```bash
./deploy/b1 upgrade
```

Sa pagkakasunod: kumukuha ng backup, bumubuo o humihila ng mga bagong image, nire-restart ang mga container, at naghihintay sa health check. Kapag may pumalpak, hihinto ito at sasabihin sa iyong patakbuhin ang `./deploy/b1 rollback`, na nagbabalik sa backup na iyon. Mawawala ang anumang nailagay pagkatapos ng backup kapag nag-rollback ka.

Ang API mismo ang nag-u-upgrade ng sarili nitong mga database file. Ina-upgrade ang shared database kapag nagsisimula ang API, at ina-upgrade ang file ng bawat simbahan bago pagsilbihan ang simbahang iyon. Walang hiwalay na database command na kailangang patakbuhin.

Kung bumuo ka mula sa source, ang rollback ay gumagamit ng mga image na nasa makina sa kasalukuyan. Itala kung aling mga bersyon ng source ang tumatakbo sa iyo para mabuo mo muli ang mga ito kung kailangan mong bumalik.

## Kung Na-install Mo ang Bersyon ng MySQL {#mysql-installations}

Ang mga install na ginawa bago ang Disyembre 16, 2026 ay nananatili ang datos sa MySQL. Hindi ito mabasa ng kasalukuyang bersyon, at walang awtomatikong conversion.

- Panatilihin ang umiiral mong folder, Docker volume, at backup gaya ng mga ito. Huwag palitan ang `docker-compose.yml` o ang folder na `deploy` ng mga kasalukuyang file.
- Kung palitan mo ang mga ito, hihinto ang bagong command na `b1` na may "Legacy MySQL installation detected" at walang babaguhin.
- Para subukan ang bersyon ng SQLite, i-install ito sa ibang makina bilang bagong, walang lamang server.

## Pagbuo mula sa lokal na source {#building-from-source}

Para buuin mula sa sarili mong checkout sa halip na sa GitHub, i-clone ang B1Admin, Api, at B1App nang magkatabi, at patakbuhin ito mula sa folder ng B1Admin:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Pagkatapos, idagdag ang `API_CONTEXT` at `B1APP_CONTEXT` sa nabuong `.env` para magamit ng mga susunod na upgrade ang parehong folder. Maaari ring maging git ref ang bawat isa. Para patakbuhin lamang ang API, tingnan ang [Run the API on your own server](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Troubleshooting

| Sintomas | Malamang na sanhi | Ayos |
|---------|--------------|-----|
| `api` container paulit-ulit na nagre-restart | pumalpak na upgrade ng database, nawawalang key file, o lumang setting ng database sa environment | `./deploy/b1 logs api` ang nagpapakita ng dahilan. Itabi ang orihinal na mga file at ang mga backup mo bago ka magbago ng anuman |
| Nagsasabi ang `api` logs ng "does not match the persistent key" | idinagdag ang `JWT_SECRET` o `ENCRYPTION_KEY` sa environment na may ibang halaga | alisin ang setting; ginagamit ng API ang mga key na ginawa nito |
| Nagpapakita ang browser ng babala sa certificate | Hindi pa nakaturo rito ang DNS, o nakaharang ang port 80/443 | Ayusin ang DNS / firewall; awtomatikong sumusubok muli ang Caddy |
| Dashboard ang lumalabas sa `/` sa halip na website | Walang simbahan pa, o hindi tumutugma ang `DEFAULT_CHURCH_SLUG` | Gumawa ng simbahan, o itakda ang slug mula sa **Settings → Church** |
| "Check your email" pero walang dumarating na email | `MAIL_SYSTEM=SMTP` na may maling credential | Ayusin ang credential, o alisin ang `MAIL_SYSTEM` para i-disable ang email |
| Sinasabi ng mobile web app na hindi naka-on ang push notification | Walang VAPID key ang server | Idagdag ang mga ito gaya ng inilarawan sa [Push Notifications](#push-notifications) |
| Tahimik ang chat / live feature | Hinaharangan ng ibang proxy sa harap ang websocket | Nasa `/api/` ang socket sa parehong port; payagan ang mga header na `Upgrade` |
| Tumatanggi ang `install`: "Existing SQLite data" | may iniwang data volume ang naunang install | ibalik ang katugmang `.env` at gamitin ang `./deploy/b1 upgrade`, o pumili ng bagong project name |
| Tumatanggi ang `b1`: "Legacy MySQL installation detected" | pag-aari ng MySQL install ang folder o project | tingnan ang [Kung Na-install Mo ang Bersyon ng MySQL](#mysql-installations) |
| Pumalya ang pagbabasa o paghahanap ng Bible | hindi maabot ng server ang `api.churchapps.org` | payagan ang outbound HTTPS |

Natigil pa rin? Magbukas ng issue sa [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) kasama ang output ng `./deploy/b1 logs`.

## Mga Kaugnay na Artikulo

- **[Self-Hosting sa Railway](./railway-template.md)** — ang shared na gabay sa email, domain, multi-site, at giving pagkatapos ng deploy
- **[Initial Setup](../../getting-started/initial-setup.md)** -- mga unang hakbang pagkatapos malikha ang iyong simbahan
- **[Local API Setup](../api/local-setup.md)** -- pagpapatakbo ng stack nang direkta para sa development
