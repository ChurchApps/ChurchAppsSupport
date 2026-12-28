---
title: "Self-Hosting gamit ang Docker"
description: "I-install at pamahalaan ang B1Admin, ang member portal, at ang API sa sarili mong Linux server."
---

# Self-Hosting gamit ang Docker

Patakbuhin ang B1Admin, ang member portal, at ang API sa isang Linux computer na ikaw ang namamahala, gaya ng home server, office server, o VPS. Ini-install ng installer ang Docker, ang mga application, awtomatikong HTTPS, at nightly backup. Gumagamit ang stack ng SQLite at hindi nangangailangan ng hiwalay na database server.

## I-install {#install}

Sinusuportahan ng simpleng installation path ang **Omarchy** at **Ubuntu 24.04**. Magbukas ng terminal sa server at patakbuhin ang:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

Dine-detect ng installer ang operating system at nag-i-install ng Docker at ng mga serbisyo ng ChurchApps. Sa anumang ibang Linux system, hihinto ang pagpapatakbo nito gamit ang `sudo` at magpapakita ng **Automatic setup supports Omarchy and Ubuntu.** Sa mga sistemang iyon, i-install nang mag-isa ang Docker Engine na may Compose v2.24.4 o mas bago, at sundin ang mga manual na hakbang sa [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Inilalagay nito ang installation sa `/opt/b1church`. Bukas sa lahat ng IPv4 interface ang mga port 80 at 443 bilang default. Gamitin ang iyong firewall para kontrolin kung aling mga device ang makakaabot sa server.

Kapag natapos ang installation, magpi-print ito ng pribadong setup link. Buksan ang link na iyon sa browser sa parehong computer kung saan mo pinatakbo ang installer, saka magparehistro sa loob ng 30 minuto. Ang unang account na ginawa sa pamamagitan ng link na ito ang magiging server administrator. Panatilihing pribado ang buong link, kasama ang anumang nasa likod ng `#`. Kung mag-expire ang link bago makapagparehistro, patakbuhin ang `sudo b1 setup-link` sa server para gumawa ng bago.

Maaari kang magparehistro gamit ang email address gaya ng `alex@gmail.com` nang hindi kino-configure ang mail server. Ginagamit ang address bilang login name. Kapag walang outgoing email, hindi available ang mga password reset email, imbitasyon, at pag-verify ng address. Gumagana pa rin ang mga in-app alert. Mag-set up ng sarili mong SMTP service sa susunod kung kailangan mo ng pagpapadala ng email.

Kailangan ng installer ng outbound internet access para i-download ang release at mga Docker image. Gumagamit ang pagbabasa at paghahanap ng Bible ng ChurchApps API. Hindi kailangan ng API key o account para mag-install.

### Bigyan ng Server Admin Access {#grant-server-admin-access}

Kung nagparehistro ka sa karaniwang sign-up page, hindi ka binibigyan ng server access ng paggawa ng simbahan. Para magbigay ng buong access sa lahat ng simbahan, kumpirmahin ang account ID at sign-in address sa Profile page ng nilalayong administrator. Palitan ang dalawang placeholder sa command sa ibaba, at ipaalam sa administrator na mag-sign in muli.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Gumamit ng domain {#use-a-domain}

Maaari mo nang simulang gamitin ang server sa iyong lokal na network. Para ma-access mula sa internet, bigyan ito ng stable na public IP address, gumawa ng DNS **A** record gaya ng `church.example.org` na nakaturo sa address na iyon, at payagan ang TCP port 80 at 443 sa iyong router at firewall. Magdagdag ng AAAA record lamang kung naka-configure at naaabot ang IPv6. Awtomatikong kumukuha at nagre-renew ng HTTPS certificate ang kasamang Caddy service kapag nakaturo na ang DNS sa server at naaabot ang mga port.

**Para sa bagong installation**, palitan ang halimbawang domain at gamitin ang command na ito sa halip na ang basic install command.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Para sa umiiral na installation**, i-edit ang mga sumusunod na entry sa `/opt/b1church/.env`. Panatilihing pribado ang file dahil naglalaman ito ng mga sikreto.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Patakbuhin ang `sudo docker compose up -d --no-build` mula sa `/opt/b1church` para ilapat ang mga pagbabago. Suriin ang certificate at mag-sign in sa `https://church.example.org/admin/` mula sa ibang device.

## Mga push notification {#push-notifications}

Para i-enable ang web push, gumawa ng VAPID key pair sa server.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

I-save ang parehong key sa Web Push settings at panatilihing sikreto ang private key. Dapat gamitin ng mga client ang tugmang public key. Opsyonal ang ibang integration gaya ng SMTP, Pexels, YouTube, Vimeo, at reCAPTCHA. Gumamit ng HTTPS o localhost kapag naglalagay ng mga credential.

## Data, Backup, at File Storage {#data-backups-and-file-storage}

Itinatago ng installation ang application data, mga na-upload na file, sikreto, at backup sa mga Docker volume at sa pribadong installation directory. Gumagawa ang command na `sudo b1 backup` ng checksummed na snapshot na naglalaman ng mga database, file, key, at setting. Itabi ang isang naka-encrypt na kopya sa labas ng server. Tingnan ang [B1Admin guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) para sa mga tagubilin sa backup at restore.

## Pamahalaan ang server {#manage-the-server}

Sa sarili mong B1Admin site, buksan ang **Server Admin → Host management** para tingnan ang status, i-configure ang mga integration, mag-iskedyul o kumuha ng backup, mag-restore ng snapshot, at mag-upgrade o mag-rollback. Kung mawalan ng koneksyon ang Admin habang may maintenance, muling kumonekta at tingnan ang status bago subukang muli. Ang pag-restore o rollback ay nagtatapon ng mga pagbabagong ginawa pagkatapos ng snapshot.

Maaari mo ring patakbuhin ang mga command na ito sa terminal sa server.

| Gawain | Command |
| --- | --- |
| Tingnan ang kalusugan, disk space, at mga backup | `sudo b1 doctor` |
| Tingnan ang bersyon at mga tumatakbong serbisyo | `sudo b1 status` |
| Mag-upgrade sa kasalukuyang stable na release | `sudo b1 update` |
| I-restart ang mga serbisyo | `sudo b1 restart` |
| Mag-reset ng password nang lokal | `sudo b1 reset-password` |
| Gumawa ng bagong setup link bago magparehistro ang sinuman | `sudo b1 setup-link` |
| Gumawa ng backup | `sudo b1 backup` |
| Mag-rollback sa pinakabagong snapshot | `sudo b1 rollback` |
| Mag-restore ng backup | `sudo b1 restore` |
| I-uninstall ang ChurchApps at panatilihin ang iyong data | `sudo b1 uninstall` |

Kumukuha muna ng backup ang upgrade. Bilang default, tumatakbo ang nightly backup nang 3 a.m. server time. Tingnan ang status ng mga ito gamit ang `sudo b1 doctor`. Para sa ikalawang kopya, i-mount ang isang naka-encrypt na drive at gumawa ng pribadong directory na pagmamay-ari ng root na may permission na `700`. Patakbuhin ang `sudo b1 backup-target /mnt/backup/churchapps` gamit ang sarili mong directory path, at pagkatapos ang `sudo b1 backup`. Ang destinasyon ang nagbibigay ng encryption.

Nagtatanong ang uninstall ng `Continue with uninstall? [y/N]`. Pindutin ang Enter para kanselahin, o i-type ang `y` o `yes` para magpatuloy. Hihinto ang ChurchApps at tatanggalin ang mga container at system service nito. Mananatili ang iyong data, mga na-upload na file, settings, at backup.

### I-restore sa bagong server {#restore-on-a-new-server}

Mag-mount ng pinagkakatiwalaang backup sa bagong server na may walang lamang Docker storage. Palitan ang halimbawang path ng snapshot directory. Gumamit lamang ng mga backup na pinagkakatiwalaan mo, dahil kasama sa mga ito ang mga executable file at credential.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

I-reapply ang anumang custom na backup schedule o external destination. Suriin ang sign-in at mga na-upload na file bago ilipat ang trapiko sa bagong server.

## Mga umiiral na installation {#mysql-installations}

**Ang mga MySQL installation** ay nangangailangan ng hiwalay na migration. Hindi kino-convert ng kasalukuyang installer ang mga MySQL database. Panatilihing buo ang lumang deployment, volume, at backup.

Para sa **naunang standard SQLite installation** sa `/opt/b1church`, gumawa ng hiwalay na backup bago mag-migrate. Kailangan ng hiwalay na plano ang mga custom na Compose overlay.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Mga opsyonal na check-in at transfer site {#optional-clients}

Maaari ring patakbuhin ng source build ang B1Checkin web kiosk at ang B1Transfer import/export tool bilang sarili nilang site sa parehong server. Idagdag ang `--checkin`, `--transfer`, o pareho sa install command. Pinapalitan ng mga opsyong ito ang installation tungo sa source build, na nangangailangan ng mas maraming oras at memory (binababalaan ng installer sa ibaba tungkol sa RAM na mas mababa sa mga 6 GB) at hindi maaaring pagsamahin sa `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Opsyon | Local na address | Kasama ang `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Gumawa ng DNS record para sa bawat subdomain na ie-enable mo, na nakaturo sa parehong server. Ipi-print ng installer ang address ng bawat site kapag natapos ito. Sa B1Admin, lalabas sa **Settings** ang mga link na **Import/Export** at **B1Checkin** para sa mga naka-enable na site. May sarili-sariling sign-in ang bawat site; hindi dala ng mga link ang iyong B1Admin session. Nananatili sa umiiral na API volume ang lahat ng data. Para magdagdag ng mga site sa umiiral na installation, tingnan ang [optional client instructions](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

Maaari ring i-build at i-host nang mag-isa ang B1Transfer laban sa anumang ChurchApps API. Tingnan ang [I-host mismo ang B1Transfer](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

Maaari ring gamitin ng B1 Church Checkin app mula sa mga app store ang iyong server, nang walang hiwalay na build. Ilagay ang iyong API address, gaya ng `https://church.example.org/api`, sa tablet. Tingnan ang [Using Your Own B1 Server](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Ang mga crash report mula sa app ay napupunta pa rin sa ChurchApps, at ang mga update ay galing pa rin sa mga app store at sa ChurchApps, kaya gamitin ang site na `--checkin` o sarili mong build kung kailangang makipag-ugnayan ng isang station sa network mo lamang.

## Lessons.church API {#lessons-api}

Hindi kasama sa installer ang Lessons.church. Para patakbuhin ang sarili mong LessonsApi, i-build ang Docker image nito mula sa [LessonsApi repository](https://github.com/ChurchApps/LessonsApi) at bigyan ito ng parehong `jwt` at `encryption` key file na ginagamit ng iyong ChurchApps API, para gumana ang sign-in sa dalawa. Iniimbak nito ang SQLite database at mga na-upload na file sa iisang persistent na `/data` volume, gumagawa ng walang lamang database sa unang pagsisimula, at ina-upgrade ito sa mga susunod na pagsisimula. Magpatakbo ng isang container bawat database, ihinto ito bago kopyahin ang volume para sa backup, at itakda ang `CONTENT_ROOT` sa public HTTPS address ng `/content` path nito kapag nasa likod ito ng reverse proxy. Walang curriculum o Scripture data ang image; mag-upload ng mga handa nang i-play na video file. Tingnan ang README ng repository para sa mga command.

## Pagbuo mula sa lokal na source {#building-from-source}

Para sa development build, tingnan ang [B1Admin operator guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) at [optional client instructions](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Itala ang mga source revision na ginamit mo sa pag-build para maibalik mo ang mga image sa panahon ng recovery.

## Troubleshooting

- Kung sinasabi ng installer na occupied ang mga port, gamitin ang `sudo ss -ltnp` para matukoy ang serbisyo sa port 80 o 443.
- Kung hindi nagsisimula ang HTTPS, tiyakin na nakaturo sa server ang DNS record at naaabot ito ng TCP port 80 at 443. Tingnan ang logs gamit ang `sudo b1 logs caddy`.
- Suriin ang status ng serbisyo at backup gamit ang `sudo b1 doctor`, at tingnan ang mga kamakailang log gamit ang `sudo b1 logs`.
- Kung pumalpak ang upgrade, tingnan ang `sudo b1 status`. I-restore ang pinakabagong snapshot gamit ang `sudo b1 rollback` kung kinakailangan.
