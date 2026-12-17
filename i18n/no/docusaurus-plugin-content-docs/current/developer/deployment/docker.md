---
title: "Selvhosting med Docker"
description: "Installer en privat B1 Admin, medlemsportal og API på din egen maskin med Docker og innebygd SQLite-lagring, og oppgrader og sikkerhetskopier den med b1-kommandoen."
---

# Selvhosting med Docker

<div class="article-intro">

Kjør din egen private instans av B1 Admin, B1-medlemsportalen og nettstedet, og API-et på en hvilken som helst maskin med Docker — en hjemmeserver, en liten VPS eller en lokal boks. Én kommando installerer den, én kommando oppgraderer den, og hver oppgradering tar først en sikkerhetskopi. Data lagres i SQLite-filer, så det er ingen databasetjener å kjøre. Egenhosting er i beta.

</div>

## Hurtigstart

<div class="prereqs">
<h4>Hva du trenger</h4>

- En Linux-maskin (eller macOS / Windows med WSL eller Git Bash — `b1`-hjelperen er et bash-skript) med [Docker Engine](https://docs.docker.com/engine/install/) og Compose v2.24.4 eller nyere (inkludert i Docker Desktop)
- Omtrent 2 GB RAM og 5 GB diskplass for å kjøre den, og mer av begge mens imagene bygges
- Utgående HTTPS-tilgang. Bibellesing og -søk bruker ChurchApps API
- For et offentlig nettsted: et domenenavn peker mot maskinen, med port 80 og 443 tilgjengelige

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Utelat `--domain` for å kjøre på `http://localhost`. Installasjonsprogrammet oppretter en mappe `b1church`, skriver en `.env`, bygger API-, B1 Admin- og B1App-imagene fra kildekoden på GitHub, og venter til API-et rapporterer som friskt. Kjør det fra en mappe som ikke allerede har en `b1church`-mappe. API-et oppretter databasefilene og de private nøklene sine ved første oppstart.

Når en tilsvarende SQLite-utgivelse er publisert, kan du installere ferdigbygde images i stedet for å bygge dem ved å legge til `--version X.Y.Z`. De eldre `stable`-imagene tilhører den forrige MySQL-versjonen og fungerer ikke med dette installasjonsprogrammet.

Når det er ferdig:

1. Åpne **https://church.example.org/admin** (eller http://localhost/admin) og klikk **Register**.
2. Følg veiledningene i appen for å opprette din første menighet. Du eier den menigheten. Dens nettsted og medlemsportal er live på **https://church.example.org/** så snart den finnes.
3. Hvis du trenger verktøyene for **Server Admin**, [gi deg selv serverilgang](#grant-server-admin-access).

:::warning
Helt til du setter opp [e-post](#configuration), kan alle som når nettstedet registrere seg med en hvilken som helst adresse, fordi serveren ikke kan sende en melding for å sjekke den. Hold en ny server bak en brannmur mens du setter opp e-post og tilgang.
:::

Alt kjører bak ett domene:

| Sti | Tjeneste |
|------|----------|
| `/` | B1App — kirkens nettsted og medlemsportal |
| `/admin` | B1Admin — personalets dashbord |
| `/api` | API, opplastede filer og websocket for direkteoppdateringer |

HTTPS er automatisk: den medfølgende [Caddy](https://caddyserver.com/)-proxyen henter og fornyer et Let's Encrypt-sertifikat for domenet i `.env`. Bare port 80 og 443 er eksponert. En `localhost`-installasjon godtar tilkoblinger fra bare samme maskin.

### Gi serveradministrator-tilgang {#grant-server-admin-access}

Registrering gjør aldri noen til serveradministrator, heller ikke den første kontoen. Gi det fra maskinen som kjører Docker, ved hjelp av personens bruker-ID og e-postadresse. List først kontoene for å finne ID-en, og bekreft direkte med personen at kontoen er deres:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Gi deretter tilgang:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Be dem logge av og logge inn igjen. Siden **Server Admin** vises da for dem.

## `b1`-kommandoen

Installasjonsprogrammet legger et skript `deploy/b1` ved siden av `docker-compose.yml`. Det er det eneste du trenger i daglig bruk:

| Kommando | Hva den gjør |
|---------|--------------|
| `./deploy/b1 upgrade` | Ta en sikkerhetskopi, bygg den nyeste kildekoden (eller hent den konfigurerte utgivelsen), start på nytt, og bekreft at API-et er friskt |
| `./deploy/b1 upgrade X.Y.Z` | Samme, for en bestemt publisert utgivelse. Ikke for installasjoner bygget fra kildekode |
| `./deploy/b1 backup` | Lagre databasene, opplastede filer, nøkler og `.env` i `backups/<timestamp>-<id>/`. API-et stopper kort |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Erstatt alle gjeldende data, filer, nøkler og innstillinger med en sikkerhetskopi |
| `./deploy/b1 rollback` | Gjenopprett den nyeste sikkerhetskopien, inkludert utgivelsen den ble tatt på |
| `./deploy/b1 status` | Installert versjon og helsetilstand for containerne |
| `./deploy/b1 logs api` | Følg en tjenestes logger |

Publiserte utgivelser er ett versjonert knippe, slik at de tre imagene alltid samsvarer. Utgivelsesnotater ligger under [B1Admin-utgivelser](https://github.com/ChurchApps/B1Admin/releases).

## Konfigurasjon {#configuration}

Alle innstillinger ligger i `.env` ved siden av `docker-compose.yml`. Installasjonsprogrammet fyller inn de obligatoriske:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # det Caddy serverer; http://localhost for en lokal installasjon
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # hvordan nettlesere og e-poster når nettstedet

# E-post — sterkt anbefalt; uten den kan ikke medlemmer tilbakestille egne passord
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Etter at du har redigert `.env`, bruk den med `docker compose up -d --no-build`. Nettappene finner ut hvilket API de skal snakke med ut fra adressen i nettleseren, så når du bytter domene holder det å oppdatere `SITE_ADDRESS` og `PUBLIC_URL` og starte på nytt — ingen ombygging.

:::warning
API-et oppbevarer sine innlogging- og krypteringsnøkler på `api-keys`-volumet, ikke i `.env`. Krypteringsnøkkelen beskytter lagrede legitimasjoner for betalingsgatewayer og lagring, og ingenting kan lese dem hvis den går tapt. `./deploy/b1 backup` inkluderer nøklene og din `.env`, så behandle hver sikkerhetskopi som en hemmelighet.
:::

### Flytte til et domene senere

Hvis du installerte på `localhost` og senere vil ha den offentlig: pek DNS mot maskinen, sett `DOMAIN`, `SITE_ADDRESS` (det rene domenet), `PUBLIC_URL` (`https://` + domene) og `B1_BIND_ADDRESS=0.0.0.0` i `.env`, og kjør deretter `docker compose up -d --no-build`. Caddy henter et sertifikat ved første forespørsel.

## E-post, gaver, flere nettsteder og integrasjoner

Disse bruker de samme miljøvariablene som en Railway-installasjon, satt i `.env` i stedet for Railway-dashbordet:

- **[E-post / SMTP](./railway-template.md#1-email-highly-recommended)** — leverandørgjennomganger for Resend, Brevo og Gmail
- **[Flere nettsteder](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — ubegrenset antall kirker per instans. `/` serverer kirken hvis slug er `DEFAULT_CHURCH_SLUG` (den første kirken er `church`); pek ekstra domener mot boksen og koble dem under **Settings → Domains** i B1Admin
- **[Nettbasert giving](./railway-template.md#4-online-giving-stripe--paypal)** — konfigureres per kirke i admin-grensesnittet
- **[Valgfrie integrasjoner](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Bibelsøk trenger ingen nøkkel; serveren leser dem fra ChurchApps API
- **[Push-varsler](#push-notifications)** — `WEB_PUSH_*`; installasjonsprogrammet lar disse stå tomme, så push er av til du legger dem til

Invitasjoner og annen e-post sendt av kirken aktiveres automatisk på en selvhostet instans (den hostede tjenesten låser disse bak en manuell gjennomgang for å beskytte avsenderomdømmet).

## Push-varsler {#push-notifications}

Nettlesere- og mobil-webpush er av til serveren har et VAPID-nøkkelpar. Installasjonsprogrammet lager ikke et. Helt til du legger det til, sier varslingssiden i mobilwebappen at push ikke er slått på for nettstedet.

1. Generer et nøkkelpar. Dette krever bare Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Legg de to verdiene til i `.env`. `WEB_PUSH_SUBJECT` er valgfri, og er kontaktadressen push-tjenestene ser:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Bruk dem:

   ```bash
   docker compose up -d --no-build
   ```

4. For å bekrefte, åpne **Server Admin → Server Health** i B1Admin (dette krever [serveradministrator-tilgang](#grant-server-admin-access)). Begge Web Push-nøklene skal vises som konfigurert. Medlemmer kan deretter slå på varsler fra mobilwebappen.

:::warning
Behold de samme nøklene når medlemmer først har registrert seg. Å endre dem ugyldiggjør hvert eneste abonnement, og hver enhet må registrere seg på nytt.
:::

## Data, sikkerhetskopier og fillagring {#data-backups-and-file-storage}

Fire navngitte Docker-volumer holder all tilstand:

| Volum | Innhold |
|--------|----------|
| `b1church_api-data` | Den felles databasen, én databasefil per menighet, og lokale øyeblikksbilder |
| `b1church_api-keys` | Genererte innloggings- og krypteringsnøkler |
| `b1church_api-content` | Opplastede filer — bilder, dokumenter, nettstedbilder |
| `b1church_caddy-data` | TLS-sertifikater |

`./deploy/b1 backup` skriver en konsistent kopi av de tre første pluss `.env` til en ny mappe under `backups/`, med kontrollsummer. API-et stopper et øyeblikk mens den kjører. Planlegg den med cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Kopier sikkerhetskopimappene bort fra maskinen, og krypter dem først. De inneholder medlemmenes data og nøklene som låser opp lagrede legitimasjoner. Gamle sikkerhetskopier fjernes ikke automatisk, så slett dem du ikke lenger trenger.

Opplastede filer lagres alltid på `api-content`-volumet, så sørg for at disken har plass til mediene dine.

:::warning
Kjør aldri `docker compose down -v` på en live installasjon. `-v` sletter volumene og alt i dem.
:::

### Gjenoppretting på en ny maskin {#restoring-on-a-new-machine}

Kopier distribusjonsmappen og sikkerhetskopien til den nye maskinen, bygg eller hent samme versjon av imagene, og kjør `./deploy/b1 restore backups/<timestamp>-<id>` med samme Compose-prosjektnavn. Caddy ber om sine egne sertifikater. Kontroller deretter at du kan logge inn, velge menigheten din og åpne en opplastet fil. Gjenopprett bare sikkerhetskopier du stoler på.

## Oppdatering

```bash
./deploy/b1 upgrade
```

I rekkefølge: tar en sikkerhetskopi, bygger eller henter de nye imagene, starter containerne på nytt, og venter på helsesjekken. Hvis noe mislykkes, stopper den og ber deg kjøre `./deploy/b1 rollback`, som gjenoppretter den sikkerhetskopien. Alt som er lagt inn etter sikkerhetskopien, går tapt når du ruller tilbake.

API-et oppgraderer sine egne databasefiler. Den felles databasen oppgraderes når API-et starter, og hver menighets fil oppgraderes før den menigheten betjenes. Det er ingen egen databasekommando å kjøre.

Hvis du bygger fra kildekode, bruker en tilbakerulling imagene som allerede står på maskinen. Noter hvilke kildeversjoner du kjørte, så du kan bygge dem på nytt hvis du må gå tilbake.

## Hvis du installerte MySQL-versjonen {#mysql-installations}

Installasjoner gjort før 16. desember 2026 beholder dataene sine i MySQL. Den nåværende versjonen kan ikke lese dem, og det finnes ingen automatisk konvertering.

- Behold den eksisterende mappen, Docker-volumene og sikkerhetskopiene som de er. Ikke erstatt `docker-compose.yml` eller `deploy`-mappen med de nåværende filene.
- Hvis du gjør det, stopper den nye `b1`-kommandoen med «Legacy MySQL installation detected» og endrer ingenting.
- For å prøve SQLite-versjonen, installer den på en annen maskin som en ny, tom server.

## Bygge fra lokal kildekode {#building-from-source}

For å bygge fra dine egne kopier i stedet for GitHub, klon B1Admin, Api og B1App side om side, og kjør dette fra B1Admin-mappen:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Legg deretter til `API_CONTEXT` og `B1APP_CONTEXT` i den genererte `.env`-filen, så senere oppgraderinger bruker de samme mappene. Hver av dem kan også være en git-ref. For å kjøre bare API-et, se [Kjør API-et på din egen server](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Feilsøking

| Symptom | Sannsynlig årsak | Løsning |
|---------|--------------|-----------|
| `api`-containeren starter på nytt i en løkke | en mislykket databaseoppgradering, manglende nøkkelfiler, eller gamle databaseinnstillinger i miljøet | `./deploy/b1 logs api` viser årsaken. Behold de opprinnelige filene og sikkerhetskopiene dine før du endrer noe |
| `api` logger «does not match the persistent key» | `JWT_SECRET` eller `ENCRYPTION_KEY` ble lagt til i miljøet med en annen verdi | fjern innstillingen; API-et bruker nøklene det genererte |
| Nettleseren viser en sertifikatadvarsel | DNS peker ikke hit ennå, eller port 80/443 er blokkert | fiks DNS / brannmur; Caddy prøver igjen av seg selv |
| `/` viser et dashbord i stedet for nettstedet | ingen kirke ennå, eller `DEFAULT_CHURCH_SLUG` stemmer ikke | opprett kirken, eller sett slugen fra **Settings → Church** |
| «Check your email», men ingen e-post kommer | `MAIL_SYSTEM=SMTP` med feil legitimasjon | fiks legitimasjonen, eller fjern `MAIL_SYSTEM` for å slå av e-post |
| Mobilwebappen sier at push-varsler ikke er slått på | ingen VAPID-nøkler på serveren | legg dem til som beskrevet i [Push-varsler](#push-notifications) |
| Chat / live-funksjoner er stille | websocket blokkert av en annen proxy foran | socketen ligger på `/api/` over samme port; tillat `Upgrade`-headere |
| `install` avviser: «Existing SQLite data» | en tidligere installasjon etterlot datavolumet sitt | legg tilbake den tilsvarende `.env`-filen og bruk `./deploy/b1 upgrade`, eller velg et nytt prosjektnavn |
| `b1` avviser: «Legacy MySQL installation detected» | mappen eller prosjektet tilhører en MySQL-installasjon | se [Hvis du installerte MySQL-versjonen](#mysql-installations) |
| Bibellesing eller -søk feiler | serveren kan ikke nå `api.churchapps.org` | tillat utgående HTTPS |

Fortsatt fast? Åpne en sak på [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) med utdata fra `./deploy/b1 logs`.

## Relaterte artikler

- **[Selvhosting på Railway](./railway-template.md)** — de delte veiledningene for e-post, domene, flere nettsteder og giving
- **[Første oppsett](../../getting-started/initial-setup.md)** — første steg etter at kirken din er opprettet
- **[Lokalt API-oppsett](../api/local-setup.md)** — kjøre stacken direkte for utvikling
