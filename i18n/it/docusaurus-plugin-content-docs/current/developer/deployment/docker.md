---
title: "Self-hosting con Docker"
description: "Installa e gestisci B1Admin, il portale membri e l'API sul tuo server Linux."
---

# Self-hosting con Docker

Esegui B1Admin, il portale membri e l'API su un computer Linux che gestisci, come un server domestico, un server d'ufficio o un VPS. L'installer configura Docker, le applicazioni, l'HTTPS automatico e i backup notturni. Lo stack usa SQLite e non richiede un server di database separato.

## Installazione {#install}

La procedura di installazione semplice supporta **Omarchy** e **Ubuntu 24.04**. Apri un terminale sul server ed esegui:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

L'installer rileva il sistema operativo e installa Docker e i servizi ChurchApps. Su qualsiasi altro sistema Linux, eseguirlo con `sudo` si interrompe con **Automatic setup supports Omarchy and Ubuntu.** In quel caso, installa tu stesso Docker Engine con Compose v2.24.4 o successivo e segui i passaggi manuali nella [guida di B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md). L'installazione viene collocata in `/opt/b1church`. Le porte 80 e 443 sono aperte su tutte le interfacce IPv4 per impostazione predefinita. Usa il firewall per controllare quali dispositivi possono raggiungere il server.

Al termine dell'installazione viene stampato un link di configurazione privato. Apri quel link in un browser sullo stesso computer su cui hai eseguito l'installer, poi registrati entro 30 minuti. Il primo account creato tramite questo link diventa amministratore del server. Tieni riservato l'intero link, incluso tutto ciò che segue `#`. Se il link scade prima della registrazione, esegui `sudo b1 setup-link` sul server per crearne un altro.

Puoi registrarti con un indirizzo email come `alex@gmail.com` senza configurare un server di posta. L'indirizzo viene usato come nome di accesso. Senza posta in uscita non sono disponibili le email di reimpostazione della password, gli inviti e la verifica dell'indirizzo. Gli avvisi nell'app continuano a funzionare. Configura più avanti un tuo servizio SMTP se ti serve la consegna delle email.

L'installer ha bisogno di accesso a internet in uscita per scaricare la release e le immagini Docker. La lettura e la ricerca della Bibbia usano l'API ChurchApps. Per installare non sono richiesti una chiave API o un account.

### Concedere l'accesso di amministratore del server {#grant-server-admin-access}

Se ti sei registrato tramite la normale pagina di registrazione, creare una chiesa non ti dà l'accesso al server. Per concedere l'accesso completo a tutte le chiese, verifica l'ID account e l'indirizzo di accesso nella pagina Profilo dell'amministratore previsto. Sostituisci entrambi i segnaposto nel comando seguente e fai accedere di nuovo l'amministratore.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Usare un dominio {#use-a-domain}

Puoi iniziare a usare il server sulla tua rete locale. Per l'accesso da internet, assegnagli un indirizzo IP pubblico stabile, crea un record DNS di tipo **A**, come `church.example.org`, che punti a quell'indirizzo, e consenti le porte TCP 80 e 443 attraverso il router e il firewall. Aggiungi un record AAAA solo se IPv6 è configurato e raggiungibile. Il servizio Caddy incluso ottiene e rinnova automaticamente i certificati HTTPS non appena il DNS punta al server e le porte sono raggiungibili.

**Per una nuova installazione**, sostituisci il dominio di esempio e usa questo comando al posto del comando di installazione base.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Per un'installazione esistente**, modifica le seguenti voci in `/opt/b1church/.env`. Tieni il file riservato perché contiene segreti.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Esegui `sudo docker compose up -d --no-build` da `/opt/b1church` per applicare le modifiche. Verifica il certificato e accedi a `https://church.example.org/admin/` da un altro dispositivo.

## Notifiche push {#push-notifications}

Per attivare il push web, genera una coppia di chiavi VAPID sul server.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Salva entrambe le chiavi nelle impostazioni di Web Push e mantieni segreta la chiave privata. I client devono usare la chiave pubblica corrispondente. Altre integrazioni come SMTP, Pexels, YouTube, Vimeo e reCAPTCHA sono facoltative. Usa HTTPS o localhost quando inserisci le credenziali.

## Dati, backup e archiviazione dei file {#data-backups-and-file-storage}

L'installazione conserva i dati delle applicazioni, i file caricati, i segreti e i backup nei volumi Docker e nella directory privata di installazione. Il comando `sudo b1 backup` crea uno snapshot con checksum che contiene database, file, chiavi e impostazioni. Conserva una copia cifrata lontano dal server. Per le istruzioni di backup e ripristino, consulta la [guida di B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md).

## Gestire il server {#manage-the-server}

Nel tuo sito B1Admin, apri **Amministrazione server → Gestione host** per controllare lo stato, configurare le integrazioni, pianificare o eseguire backup, ripristinare uno snapshot, aggiornare o eseguire il rollback. Se Admin si disconnette durante la manutenzione, riconnettiti e controlla lo stato prima di riprovare. Il ripristino o il rollback elimina le modifiche apportate dopo lo snapshot.

Puoi anche eseguire questi comandi da un terminale sul server.

| Attività | Comando |
| --- | --- |
| Controlla lo stato, lo spazio su disco e i backup | `sudo b1 doctor` |
| Controlla la versione e i servizi in esecuzione | `sudo b1 status` |
| Aggiorna alla release stabile attuale | `sudo b1 update` |
| Riavvia i servizi | `sudo b1 restart` |
| Reimposta una password in locale | `sudo b1 reset-password` |
| Crea un nuovo link di configurazione prima che qualcuno si registri | `sudo b1 setup-link` |
| Crea un backup | `sudo b1 backup` |
| Esegui il rollback all'ultimo snapshot | `sudo b1 rollback` |
| Ripristina un backup | `sudo b1 restore` |
| Disinstalla ChurchApps e conserva i tuoi dati | `sudo b1 uninstall` |

Un aggiornamento esegue prima un backup. Per impostazione predefinita, i backup notturni vengono eseguiti alle 3 di notte, all'ora del server. Controlla il loro stato con `sudo b1 doctor`. Per una seconda copia, monta un disco cifrato e crea una directory privata di proprietà di root con permessi `700`. Esegui `sudo b1 backup-target /mnt/backup/churchapps` usando il percorso della tua directory, poi `sudo b1 backup`. È la destinazione a fornire la cifratura.

La disinstallazione chiede `Continue with uninstall? [y/N]`. Premi Invio per annullare, oppure digita `y` o `yes` per continuare. Arresta ChurchApps e rimuove i suoi container e i servizi di sistema. I tuoi dati, i file caricati, le impostazioni e i backup vengono conservati.

### Ripristino su un nuovo server {#restore-on-a-new-server}

Monta un backup attendibile su un server nuovo con archiviazione Docker vuota. Sostituisci il percorso di esempio con la directory dello snapshot. Usa solo backup di cui ti fidi, perché includono file eseguibili e credenziali.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Riapplica qualsiasi pianificazione di backup personalizzata o destinazione esterna. Verifica l'accesso e i file caricati prima di spostare il traffico sul nuovo server.

## Installazioni esistenti {#mysql-installations}

Le **installazioni MySQL** richiedono una migrazione separata. L'installer attuale non converte i database MySQL. Mantieni intatti il vecchio deployment, i volumi e i backup.

Per una **installazione SQLite standard precedente** in `/opt/b1church`, crea un backup indipendente prima di migrare. Gli overlay Compose personalizzati richiedono un piano separato.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Siti opzionali di check-in e trasferimento {#optional-clients}

Una build da sorgente può eseguire anche il chiosco web B1Checkin e lo strumento di importazione/esportazione B1Transfer come siti propri sullo stesso server. Aggiungi `--checkin`, `--transfer` o entrambi al comando di installazione. Queste opzioni fanno passare l'installazione a una build da sorgente, che richiede più tempo e memoria (l'installer avvisa sotto i 6 GB di RAM) e non può essere combinata con `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Opzione | Indirizzo locale | Con `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Crea record DNS per ogni sottodominio che abiliti, che puntino allo stesso server. L'installer stampa l'indirizzo di ciascun sito al termine. In B1Admin, **Impostazioni** mostra poi i link **Import/Export** e **B1Checkin** ai siti abilitati. Ogni sito ha un proprio accesso; i link non trasportano la tua sessione di B1Admin. Tutti i dati restano nei volumi API esistenti. Per aggiungere i siti a un'installazione esistente, consulta le [istruzioni per i client opzionali](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer può anche essere compilato e ospitato autonomamente su qualsiasi API ChurchApps. Vedi [Ospitare B1Transfer da sé](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

L'app B1 Church Checkin negli store delle app può anche usare il tuo server, senza una build separata. Inserisci il tuo indirizzo API, ad esempio `https://church.example.org/api`, sul tablet. Vedi [Usare il proprio server B1](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). I report di arresto anomalo dell'app continuano ad andare a ChurchApps, e gli aggiornamenti arrivano ancora dagli store delle app e da ChurchApps, quindi usa il sito `--checkin` o una tua build se una postazione deve contattare solo la tua rete.

## API di Lessons.church {#lessons-api}

L'installer non include Lessons.church. Per eseguire la tua LessonsApi, compila la sua immagine Docker dal [repository LessonsApi](https://github.com/ChurchApps/LessonsApi) e fornisci gli stessi file di chiave `jwt` e `encryption` che usa la tua API ChurchApps, così gli accessi funzionano su entrambe. Archivia il suo database SQLite e i file caricati su un unico volume persistente `/data`, creando un database vuoto al primo avvio e aggiornandolo ai successivi. Esegui un container per database, arrestalo prima di copiare il volume per un backup e imposta `CONTENT_ROOT` sull'indirizzo HTTPS pubblico del suo percorso `/content` quando si trova dietro un reverse proxy. L'immagine non contiene dati di curriculum o della Scrittura; carica file video pronti per la riproduzione. Per i comandi, consulta il README del repository.

## Compilare da un sorgente locale {#building-from-source}

Per le build di sviluppo, consulta la [guida operativa di B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) e le [istruzioni per i client opzionali](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Registra le revisioni dei sorgenti che compili, così potrai ricreare le immagini durante il ripristino.

## Risoluzione dei problemi

- Se l'installer segnala che le porte sono occupate, usa `sudo ss -ltnp` per identificare il servizio sulle porte 80 o 443.
- Se HTTPS non si avvia, verifica che il record DNS punti al server e che le porte TCP 80 e 443 lo raggiungano. Controlla i log con `sudo b1 logs caddy`.
- Controlla lo stato dei servizi e dei backup con `sudo b1 doctor`, e consulta i log recenti con `sudo b1 logs`.
- Se un aggiornamento fallisce, controlla `sudo b1 status`. Se necessario, ripristina l'ultimo snapshot con `sudo b1 rollback`.
