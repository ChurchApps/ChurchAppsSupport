---
title: "Selvhosting med Docker"
description: "Installer og administrer B1Admin, medlemsportalen og API-et på din egen Linux-server."
---

# Selvhosting med Docker

Kjør B1Admin, medlemsportalen og API-et på en Linux-maskin du selv administrerer, for eksempel en hjemmeserver, kontorserver eller VPS. Installasjonsprogrammet setter opp Docker, applikasjonene, automatisk HTTPS og nattlige sikkerhetskopier. Stakken bruker SQLite og trenger ingen egen databasetjener.

## Installer {#install}

Det enkle installasjonsløpet støtter **Omarchy** og **Ubuntu 24.04**. Åpne en terminal på serveren og kjør:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

Installasjonsprogrammet oppdager operativsystemet og installerer Docker og ChurchApps-tjenestene. På andre Linux-systemer stopper det når det kjøres med `sudo`, med **Automatic setup supports Omarchy and Ubuntu.** På disse systemene installerer du Docker Engine med Compose v2.24.4 eller nyere selv, og følger de manuelle trinnene i [B1Admin-veiledningen](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Den legger installasjonen i `/opt/b1church`. Port 80 og 443 er åpne på alle IPv4-grensesnitt som standard. Bruk brannmuren til å styre hvilke enheter som kan nå serveren.

Når installasjonen er ferdig, skriver den ut en privat oppsettslenke. Åpne den lenken i en nettleser på samme datamaskin som du kjørte installasjonsprogrammet på, og registrer deg innen 30 minutter. Den første kontoen som opprettes via denne lenken blir serveradministrator. Hold hele lenken privat, også det som står etter `#`. Hvis lenken utløper før registrering, kjør `sudo b1 setup-link` på serveren for å lage en ny.

Du kan registrere deg med en e-postadresse som `alex@gmail.com` uten å sette opp en e-postserver. Adressen brukes som innloggingsnavn. Uten utgående e-post er tilbakestilling av passord, invitasjoner og adressebekreftelse ikke tilgjengelig. Varsler i appen fungerer fortsatt. Sett opp din egen SMTP-tjeneste senere hvis du trenger e-postlevering.

Installasjonsprogrammet trenger utgående internettilgang for å laste ned utgivelsen og Docker-imagene. Bibellesing og -søk bruker ChurchApps API. Du trenger ingen API-nøkkel eller konto for å installere.

### Gi serveradministrator-tilgang {#grant-server-admin-access}

Hvis du registrerte deg via den vanlige registreringssiden, gir det ikke serverilgang å opprette en kirke. For å gi full tilgang på tvers av alle kirker, bekreft konto-ID-en og innloggingsadressen på profilsiden til den tiltenkte administratoren. Erstatt begge plassholderne i kommandoen nedenfor, og be administratoren logge inn på nytt.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Bruk et domene {#use-a-domain}

Du kan begynne å bruke serveren på ditt lokale nettverk. For tilgang fra internett, gi den en stabil offentlig IP-adresse, opprett en DNS-**A**-post, for eksempel `church.example.org`, som peker til den adressen, og tillat TCP-port 80 og 443 gjennom ruteren og brannmuren. Legg bare til en AAAA-post hvis IPv6 er konfigurert og tilgjengelig. Den medfølgende Caddy-tjenesten henter og fornyer HTTPS-sertifikater automatisk når DNS peker til serveren og portene er tilgjengelige.

**For en ny installasjon** erstatter du eksempeldomenet og bruker denne kommandoen i stedet for den grunnleggende installasjonskommandoen.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**For en eksisterende installasjon** redigerer du følgende oppføringer i `/opt/b1church/.env`. Hold filen privat, fordi den inneholder hemmeligheter.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Kjør `sudo docker compose up -d --no-build` fra `/opt/b1church` for å bruke endringene. Sjekk sertifikatet og logg inn på `https://church.example.org/admin/` fra en annen enhet.

## Push-varsler {#push-notifications}

For å aktivere web-push, lag et VAPID-nøkkelpar på serveren.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Lagre begge nøklene i Web Push-innstillingene, og hold den private nøkkelen hemmelig. Klienter må bruke den tilsvarende offentlige nøkkelen. Andre integrasjoner, som SMTP, Pexels, YouTube, Vimeo og reCAPTCHA, er valgfrie. Bruk HTTPS eller localhost når du legger inn legitimasjon.

## Data, sikkerhetskopier og fillagring {#data-backups-and-file-storage}

Installasjonen lagrer applikasjonsdata, opplastede filer, hemmeligheter og sikkerhetskopier i Docker-volumer og den private installasjonsmappen. Kommandoen `sudo b1 backup` lager et kontrollsumsikret øyeblikksbilde som inneholder databasene, filene, nøklene og innstillingene. Oppbevar en kryptert kopi borte fra serveren. Se [B1Admin-veiledningen](https://github.com/ChurchApps/B1Admin/blob/main/README.md) for instruksjoner om sikkerhetskopiering og gjenoppretting.

## Administrer serveren {#manage-the-server}

I din egen B1Admin-side, åpne **Server Admin → Host management** for å sjekke status, konfigurere integrasjoner, planlegge eller ta sikkerhetskopier, gjenopprette et øyeblikksbilde, oppgradere eller rulle tilbake. Hvis Admin mister forbindelsen under vedlikehold, koble til igjen og sjekk status før du prøver på nytt. Gjenoppretting eller tilbakerulling forkaster endringer gjort etter øyeblikksbildet.

Du kan også kjøre disse kommandoene i en terminal på serveren.

| Oppgave | Kommando |
| --- | --- |
| Sjekk helse, diskplass og sikkerhetskopier | `sudo b1 doctor` |
| Sjekk versjon og kjørende tjenester | `sudo b1 status` |
| Oppgrader til gjeldende stabile utgivelse | `sudo b1 update` |
| Start tjenestene på nytt | `sudo b1 restart` |
| Tilbakestill et passord lokalt | `sudo b1 reset-password` |
| Lag en ny oppsettslenke før noen registrerer seg | `sudo b1 setup-link` |
| Lag en sikkerhetskopi | `sudo b1 backup` |
| Rull tilbake til siste øyeblikksbilde | `sudo b1 rollback` |
| Gjenopprett en sikkerhetskopi | `sudo b1 restore` |
| Avinstaller ChurchApps og behold dataene dine | `sudo b1 uninstall` |

En oppgradering tar først en sikkerhetskopi. Nattlige sikkerhetskopier kjører kl. 03:00 serverens tid som standard. Sjekk statusen med `sudo b1 doctor`. For en andre kopi, monter en kryptert disk og lag en privat mappe som eies av root med tillatelser `700`. Kjør `sudo b1 backup-target /mnt/backup/churchapps` med din mappesti, og deretter `sudo b1 backup`. Målet står for kryptering.

Avinstallering spør `Continue with uninstall? [y/N]`. Trykk Enter for å avbryte, eller skriv `y` eller `yes` for å fortsette. Den stopper ChurchApps og fjerner containerne og systemtjenestene. Dataene dine, opplastede filer, innstillinger og sikkerhetskopier beholdes.

### Gjenopprett på en ny server {#restore-on-a-new-server}

Monter en pålitelig sikkerhetskopi på en ny server med tom Docker-lagring. Erstatt eksempelstien med øyeblikksbilde-mappen. Bruk bare sikkerhetskopier du stoler på, fordi de inneholder kjørbare filer og legitimasjon.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Gjenbruk eventuelle egendefinerte sikkerhetskopiplaner eller eksterne mål. Kontroller innlogging og opplastede filer før du flytter trafikken til den nye serveren.

## Eksisterende installasjoner {#mysql-installations}

**MySQL-installasjoner** krever en egen migrering. Dagens installasjonsprogram konverterer ikke MySQL-databaser. Behold den gamle distribusjonen, volumene og sikkerhetskopiene intakt.

For en **tidligere standard SQLite-installasjon** i `/opt/b1church`, lag en uavhengig sikkerhetskopi før du migrerer. Egendefinerte Compose-overlegg krever en egen plan.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Valgfrie innsjekkings- og overføringssider {#optional-clients}

En kildebygging kan også kjøre B1Checkin-webkiosken og B1Transfer-import/eksport-verktøyet som egne sider på samme server. Legg til `--checkin`, `--transfer`, eller begge, i installasjonskommandoen. Disse alternativene bytter installasjonen til en kildebygging, som trenger mer tid og minne (installasjonsprogrammet advarer nedenfor om under 6 GB RAM), og kan ikke kombineres med `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Alternativ | Lokal adresse | Med `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Opprett DNS-poster for hvert underdomene du aktiverer, som peker til den samme serveren. Installasjonsprogrammet skriver ut adressen til hver side når det er ferdig. I B1Admin viser **Settings** da **Import/Export**- og **B1Checkin**-lenker til de aktiverte sidene. Hver side har sin egen innlogging; lenker bærer ikke med seg B1Admin-økten din. All data blir i de eksisterende API-volumene. For å legge til sidene i en eksisterende installasjon, se [instruksjonene for valgfrie klienter](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer kan også bygges og hostes alene mot ethvert ChurchApps API. Se [Host B1Transfer selv](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

B1 Church Checkin-appen fra appbutikkene kan også bruke din server, uten egen bygging. Skriv inn API-adressen din, for eksempel `https://church.example.org/api`, på nettbrettet. Se [Bruke din egen B1-server](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Krasjrapporter fra appen går fortsatt til ChurchApps, og oppdateringer kommer fortsatt fra appbutikkene og ChurchApps, så bruk `--checkin`-siden eller din egen bygging hvis en stasjon bare skal kontakte ditt nettverk.

## Lessons.church API {#lessons-api}

Installasjonsprogrammet inkluderer ikke Lessons.church. For å kjøre din egen LessonsApi, bygg Docker-imaget fra [LessonsApi-repositoryet](https://github.com/ChurchApps/LessonsApi) og gi det de samme `jwt`- og `encryption`-nøkkelfilene som din ChurchApps API bruker, slik at innlogginger fungerer på tvers av begge. Den lagrer sin SQLite-database og opplastede filer på ett vedvarende `/data`-volum, oppretter en tom database ved første oppstart og oppgraderer den ved senere oppstarter. Kjør én container per database, stopp den før du kopierer volumet for en sikkerhetskopi, og sett `CONTENT_ROOT` til den offentlige HTTPS-adressen til `/content`-stien når den står bak en revers proxy. Imaget har ingen læreplan- eller Bibeldata; last opp ferdige videofiler. Se repositoryets README for kommandoene.

## Bygge fra lokal kildekode {#building-from-source}

For utviklingsbygg, se [B1Admin-operatørveiledningen](https://github.com/ChurchApps/B1Admin/blob/main/README.md) og [instruksjonene for valgfrie klienter](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Noter kildeversjonene du bygger, slik at du kan gjenskape imagene under gjenoppretting.

## Feilsøking

- Hvis installasjonsprogrammet melder at portene er opptatt, bruk `sudo ss -ltnp` for å identifisere tjenesten på port 80 eller 443.
- Hvis HTTPS ikke starter, bekreft at DNS-posten peker til serveren og at TCP-port 80 og 443 kan nå den. Sjekk loggene med `sudo b1 logs caddy`.
- Sjekk status for tjenesten og sikkerhetskopien med `sudo b1 doctor`, og se nylige logger med `sudo b1 logs`.
- Hvis en oppgradering feiler, undersøk `sudo b1 status`. Gjenopprett det siste øyeblikksbildet med `sudo b1 rollback` hvis nødvendig.
