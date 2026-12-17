---
title: "Self-hosting con Docker"
description: "Installa B1 Admin, il portale membri e l'API privati sulla tua macchina con Docker e archiviazione SQLite integrata, poi aggiornali e fai il backup con il comando b1."
---

# Self-hosting con Docker

<div class="article-intro">

Esegui la tua istanza privata di B1 Admin, del portale membri e del sito web B1 e dell'API su qualsiasi macchina con Docker -- un server domestico, un piccolo VPS o un server locale. Un solo comando la installa, un solo comando la aggiorna, e ogni aggiornamento crea prima un backup. I dati sono archiviati in file SQLite, quindi non c'è alcun server di database da eseguire. Il self-hosting è in beta.

</div>

## Avvio rapido

<div class="prereqs">
<h4>Di cosa hai bisogno</h4>

- Una macchina Linux (oppure macOS / Windows con WSL o Git Bash -- l'helper `b1` è uno script bash) con [Docker Engine](https://docs.docker.com/engine/install/) e Compose v2.24.4 o successivo (incluso in Docker Desktop)
- Circa 2 GB di RAM e 5 GB di spazio su disco per eseguirlo, e di più di entrambi mentre le immagini vengono compilate
- Accesso HTTPS in uscita. La lettura e la ricerca della Bibbia usano l'API ChurchApps
- Per un sito pubblico: un nome di dominio che punti alla macchina, con le porte 80 e 443 raggiungibili

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Ometti `--domain` per eseguire su `http://localhost`. L'installer crea una cartella `b1church`, scrive un `.env`, compila le immagini di API, B1 Admin e B1App dal sorgente su GitHub, e attende che l'API risulti in salute. Esegui il comando da una directory che non abbia già una cartella `b1church`. L'API crea i suoi file di database e le chiavi private al primo avvio.

Quando sarà pubblicata una release SQLite corrispondente, potrai installare immagini precompilate invece di compilarle aggiungendo `--version X.Y.Z`. Le immagini `stable` più vecchie appartengono alla versione MySQL precedente e non funzionano con questo installer.

Al termine:

1. Apri **https://church.example.org/admin** (oppure http://localhost/admin) e clicca su **Registrati**.
2. Segui le istruzioni dell'app per creare la tua prima chiesa. Ne sei il proprietario. Il suo sito web e il portale membri sono online su **https://church.example.org/** non appena esiste.
3. Se ti servono gli strumenti di **Amministrazione server**, [concedi a te stesso l'accesso al server](#grant-server-admin-access).

:::warning
Finché non configuri la [email](#configuration), chiunque possa raggiungere il sito può registrarsi con qualsiasi indirizzo, perché il server non può inviare un messaggio per verificarlo. Tieni un nuovo server dietro un firewall mentre configuri la posta e l'accesso.
:::

Tutto funziona dietro un unico dominio:

| Percorso | Servizio |
|------|---------|
| `/` | B1App — sito web della chiesa e portale dei membri |
| `/admin` | B1Admin — dashboard dello staff |
| `/api` | API, file caricati e websocket per gli aggiornamenti in tempo reale |

L'HTTPS è automatico: il proxy [Caddy](https://caddyserver.com/) incluso ottiene e rinnova un certificato Let's Encrypt per il dominio in `.env`. Solo le porte 80 e 443 sono esposte. Un'installazione su `localhost` accetta connessioni solo dalla stessa macchina.

### Concedere l'accesso di amministratore del server {#grant-server-admin-access}

La registrazione non rende mai qualcuno amministratore del server, nemmeno il primo account. Concedilo dalla macchina che esegue Docker, usando l'ID utente e l'indirizzo email della persona. Prima elenca gli account per trovare l'ID, e conferma direttamente con la persona che l'account è suo:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Poi concedi l'accesso:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Chiedi di uscire e di accedere di nuovo. La pagina **Amministrazione server** compare allora per loro.

## Il comando `b1`

L'installer lascia uno script `deploy/b1` accanto a `docker-compose.yml`. È l'unica cosa di cui hai bisogno quotidianamente:

| Comando | Cosa fa |
|---------|--------------|
| `./deploy/b1 upgrade` | Esegue un backup, compila l'ultimo sorgente (oppure scarica la release configurata), riavvia e verifica che l'API sia in salute |
| `./deploy/b1 upgrade X.Y.Z` | Uguale, per una release pubblicata specifica. Non per le installazioni compilate dal sorgente |
| `./deploy/b1 backup` | Salva i database, i file caricati, le chiavi e `.env` in `backups/<timestamp>-<id>/`. L'API si ferma brevemente |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Sostituisce tutti i dati, i file, le chiavi e le impostazioni attuali con un backup |
| `./deploy/b1 rollback` | Ripristina il backup più recente, inclusa la release su cui è stato creato |
| `./deploy/b1 status` | Versione installata e stato di salute dei container |
| `./deploy/b1 logs api` | Segue i log di un servizio |

Le release pubblicate sono un unico pacchetto versionato, quindi le tre immagini corrispondono sempre. Le note di rilascio si trovano in [release di B1Admin](https://github.com/ChurchApps/B1Admin/releases).

## Configurazione {#configuration}

Tutte le impostazioni si trovano in `.env`, accanto a `docker-compose.yml`. L'installer compila quelle obbligatorie:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # ciò che serve Caddy; http://localhost per un'installazione locale
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # come browser ed email raggiungono il sito

# Email — fortemente consigliata; senza, i membri non possono reimpostare la propria password
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Dopo aver modificato `.env`, applicale con `docker compose up -d --no-build`. Le app web capiscono a quale API connettersi dall'indirizzo nel browser, quindi cambiare dominio richiede solo l'aggiornamento di `SITE_ADDRESS` e `PUBLIC_URL` e un riavvio -- nessuna ricompilazione.

:::warning
L'API conserva le proprie chiavi di accesso e di crittografia nel volume `api-keys`, non in `.env`. La chiave di crittografia protegge le credenziali memorizzate dei gateway di pagamento e dell'archiviazione, e nulla può leggerle se viene persa. `./deploy/b1 backup` include le chiavi e il tuo `.env`, quindi tratta ogni backup come un segreto.
:::

### Passare a un dominio in un secondo momento

Se hai installato su `localhost` e in seguito vuoi renderlo pubblico: punta il DNS alla macchina, imposta `DOMAIN`, `SITE_ADDRESS` (il dominio nudo), `PUBLIC_URL` (`https://` + dominio) e `B1_BIND_ADDRESS=0.0.0.0` in `.env`, poi `docker compose up -d --no-build`. Caddy ottiene un certificato alla prima richiesta.

## Email, donazioni, multi-sito e integrazioni

Queste usano le stesse variabili d'ambiente di un'installazione su Railway, impostate in `.env` anziché nella dashboard di Railway:

- **[Email / SMTP](./railway-template.md#1-email-highly-recommended)** — guide per i provider Resend, Brevo e Gmail
- **[Multi-sito](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — chiese illimitate per istanza. `/` serve la chiesa il cui slug è `DEFAULT_CHURCH_SLUG` (la prima chiesa è `church`); punta i domini aggiuntivi alla macchina e mappali in **Impostazioni → Domini** di B1Admin
- **[Donazioni online](./railway-template.md#4-online-giving-stripe--paypal)** — configurate per chiesa nell'interfaccia di amministrazione
- **[Integrazioni opzionali](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Le ricerche bibliche non richiedono chiavi; il server le legge dall'API ChurchApps
- **[Notifiche push](#push-notifications)** — `WEB_PUSH_*`; l'installer lascia questi valori vuoti, quindi il push è disattivato finché non li aggiungi

Gli inviti e le altre email inviate dalla chiesa sono abilitati automaticamente su un'istanza self-hosted (il servizio ospitato li subordina a una revisione manuale per proteggere la reputazione del mittente).

## Notifiche push {#push-notifications}

Il push web per browser e app mobile resta disattivato finché il server non dispone di una coppia di chiavi VAPID. L'installer non ne crea una. Finché non la aggiungi, la pagina Notifiche dell'app web mobile indica che il push non è attivo per il sito.

1. Genera una coppia di chiavi. Serve solo Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Aggiungi i due valori a `.env`. `WEB_PUSH_SUBJECT` è facoltativo, ed è l'indirizzo di contatto che vedono i servizi push:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Applicali:

   ```bash
   docker compose up -d --no-build
   ```

4. Per verificare, apri **Amministrazione server → Stato del server** in B1Admin (questo richiede [l'accesso di amministratore del server](#grant-server-admin-access)). Entrambe le chiavi Web Push devono risultare configurate. I membri possono quindi attivare le notifiche dall'app web mobile.

:::warning
Mantieni le stesse chiavi una volta che i membri si sono iscritti. Cambiarle invalida ogni iscrizione esistente, e ogni dispositivo deve registrarsi di nuovo.
:::

## Dati, backup e archiviazione dei file {#data-backups-and-file-storage}

Quattro volumi Docker con nome contengono tutto lo stato:

| Volume | Contenuto |
|--------|----------|
| `b1church_api-data` | Il database condiviso, un file di database per ogni chiesa e gli snapshot locali |
| `b1church_api-keys` | Chiavi di accesso e di crittografia generate |
| `b1church_api-content` | File caricati -- foto, documenti, immagini del sito web |
| `b1church_caddy-data` | Certificati TLS |

`./deploy/b1 backup` scrive una copia coerente dei primi tre più `.env` in una nuova cartella sotto `backups/`, con checksum. L'API si ferma per un momento mentre l'operazione è in corso. Pianificalo con cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Copia le cartelle di backup fuori dalla macchina, e cifrale prima. Contengono i dati dei tuoi membri e le chiavi che sbloccano le credenziali memorizzate. I backup vecchi non vengono rimossi per te, quindi elimina quelli che non ti servono più.

I file caricati sono sempre archiviati nel volume `api-content`, quindi assicurati che il disco abbia spazio per i tuoi contenuti multimediali.

:::warning
Non eseguire mai `docker compose down -v` su un'installazione in uso. Il `-v` elimina i volumi e tutto ciò che contengono.
:::

### Ripristino su una nuova macchina {#restoring-on-a-new-machine}

Copia la cartella di deploy e il backup sulla nuova macchina, compila o scarica la stessa versione delle immagini ed esegui `./deploy/b1 restore backups/<timestamp>-<id>` con lo stesso nome di progetto Compose. Caddy richiede i propri certificati. Poi verifica che tu possa accedere, scegliere la tua chiesa e aprire un file caricato. Ripristina solo backup di cui ti fidi.

## Aggiornamento

```bash
./deploy/b1 upgrade
```

In sequenza: esegue un backup, compila o scarica le nuove immagini, ricrea i container e attende il controllo di salute. Se qualcosa fallisce, si ferma e ti indica di eseguire `./deploy/b1 rollback`, che ripristina quel backup. Tutto ciò che è stato inserito dopo il backup va perso quando esegui il rollback.

L'API aggiorna da sola i propri file di database. Il database condiviso viene aggiornato all'avvio dell'API, e il file di ogni chiesa viene aggiornato prima che quella chiesa venga servita. Non c'è alcun comando separato per il database da eseguire.

Se compili dal sorgente, un rollback usa le immagini attualmente presenti sulla macchina. Annota quali versioni del sorgente stavi eseguendo, così potrai ricompilarle se dovrai tornare indietro.

## Se hai installato la versione MySQL {#mysql-installations}

Le installazioni fatte prima del 16 dicembre 2026 conservano i propri dati in MySQL. La versione attuale non riesce a leggerli, e non esiste una conversione automatica.

- Mantieni la cartella esistente, i volumi Docker e i backup così come sono. Non sostituire `docker-compose.yml` o la cartella `deploy` con i file attuali.
- Se lo fai, il nuovo comando `b1` si interrompe con "Legacy MySQL installation detected" e non modifica nulla.
- Per provare la versione SQLite, installala su un'altra macchina come server nuovo e vuoto.

## Compilare da un sorgente locale {#building-from-source}

Per compilare dai tuoi checkout locali invece che da GitHub, clona B1Admin, Api e B1App affiancati ed esegui questo comando dalla cartella B1Admin:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Poi aggiungi `API_CONTEXT` e `B1APP_CONTEXT` al file `.env` generato, così gli aggiornamenti successivi useranno le stesse cartelle. Ciascuno può anche essere un ref git. Per eseguire solo l'API, vedi [Eseguire l'API sul tuo server](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Risoluzione dei problemi

| Sintomo | Causa probabile | Soluzione |
|---------|--------------|-----------|
| Il container `api` si riavvia in loop | un aggiornamento del database non riuscito, file delle chiavi mancanti o vecchie impostazioni del database nell'ambiente | `./deploy/b1 logs api` mostra la causa. Conserva i file originali e i tuoi backup prima di modificare qualsiasi cosa |
| `api` registra "does not match the persistent key" | `JWT_SECRET` o `ENCRYPTION_KEY` sono stati aggiunti all'ambiente con un valore diverso | rimuovi l'impostazione; l'API usa le chiavi che ha generato |
| Il browser mostra un avviso sul certificato | DNS non ancora puntato qui, oppure porte 80/443 bloccate | correggi DNS / firewall; Caddy riprova da solo |
| `/` mostra una dashboard invece del sito web | nessuna chiesa ancora, oppure `DEFAULT_CHURCH_SLUG` non corrisponde | crea la chiesa, oppure imposta lo slug da **Impostazioni → Chiesa** |
| "Controlla la tua email" ma nessuna email arriva | `MAIL_SYSTEM=SMTP` con credenziali errate | correggi le credenziali, oppure rimuovi `MAIL_SYSTEM` per disattivare l'email |
| L'app web mobile dice che le notifiche push non sono attive | nessuna chiave VAPID sul server | aggiungile come descritto in [Notifiche push](#push-notifications) |
| Chat / funzioni live silenziose | websocket bloccato da un altro proxy davanti | il socket si trova su `/api/` sulla stessa porta; consenti gli header `Upgrade` |
| `install` rifiuta: "Existing SQLite data" | un'installazione precedente ha lasciato il proprio volume dati | rimetti il `.env` corrispondente e usa `./deploy/b1 upgrade`, oppure scegli un nuovo nome di progetto |
| `b1` rifiuta: "Legacy MySQL installation detected" | la cartella o il progetto appartiene a un'installazione MySQL | vedi [Se hai installato la versione MySQL](#mysql-installations) |
| La lettura o la ricerca della Bibbia non funziona | il server non può raggiungere `api.churchapps.org` | consenti l'HTTPS in uscita |

Ancora bloccato? Apri una segnalazione su [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) allegando l'output di `./deploy/b1 logs`.

## Articoli correlati

- **[Self-Hosting su Railway](./railway-template.md)** — le guide condivise per email, dominio, multi-sito e donazioni
- **[Configurazione iniziale](../../getting-started/initial-setup.md)** — primi passi dopo la creazione della chiesa
- **[Setup locale dell'API](../api/local-setup.md)** — eseguire lo stack direttamente per lo sviluppo
