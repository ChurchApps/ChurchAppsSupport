---
title: "Archiviazione propria (BYOS)"
description: "Collega il tuo Google Drive, Dropbox, OneDrive o un bucket compatibile S3 in B1 Admin così i caricamenti di file della chiesa superano il limite di 100MB della piattaforma."
---

# Archiviazione propria (BYOS)

Le chiese ricevono circa 100MB di archiviazione file gratuita ospitata (le superfici `/content/files`: File del sito web, risorse dei gruppi). BYOS permette a una chiesa di collegare il proprio spazio cloud -- **Google Drive, Dropbox, OneDrive o qualsiasi bucket compatibile S3 (AWS S3, Cloudflare R2, Backblaze B2)** -- così i nuovi caricamenti finiscono nell'account della chiesa stessa, senza il limite della piattaforma. ChurchApps resta gratuito; il limite è quello dell'account della chiesa.

## Il punto di innesto dei provider {#the-provider-seam}

BYOS riutilizza il punto di innesto dell'archiviazione creato per [MinistryStuff](./ministrystuff.md): `IStorageProvider` (`Packages/apihelper`), risolto per ciascuna chiesa da `StorageResolver` a partire dalla tabella `content.storageProviders`. A differenza dei provider singleton `churchapps`/`ministrystuff`, i provider BYOS contengono credenziali per chiesa, quindi `StorageResolver.forChurch` costruisce un'istanza per ogni richiesta a partire dalla riga della chiesa. Le implementazioni si trovano accanto al resolver in `Api/src/modules/content/helpers/`: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, più `ByosAuth` (scambio dei token OAuth + rinnovo a istanza singola -- Dropbox ruota i refresh token, quindi i rinnovi vengono deduplicati nello stesso modo in cui lo fa `ProviderProxyController`).

`storageProviders` contiene le credenziali: `accessToken`/`refreshToken`/`tokenExpiresAt` (cifrati, il trio OAuth) oppure `apiKey`/`apiSecret` + il JSON `settings` (`{endpoint, region, bucket, publicBase}`, per S3). I token non raggiungono mai il client -- `GET /content/storage/providers` maschera i segreti e restituisce un booleano `connected`.

## Flusso di caricamento {#upload-flow}

Lo stesso contratto in tre passi di prima, con una forma di presign estesa. `POST /content/files/postUrl` restituisce `PresignedPostData`, che ora può includere facoltativamente `method`, `rawBody`, `headers`, `chunkSize` e `externalIdField`:

| Provider | Presign | Il client invia i byte |
|---|---|---|
| churchapps (predefinito) | S3 presigned POST | form multipart (legacy) |
| Google Drive | sessione di caricamento riprendibile (ambito `drive.file`) | singolo PUT all'URI della sessione |
| Dropbox | `files/get_temporary_upload_link` (4h) | POST grezzo |
| OneDrive | `createUploadSession` (approot) | PUT a blocchi (20MiB, multipli di 320KiB di Graph) |
| S3-compatibile | presigned PUT (B2 non ha policy POST) | PUT grezzo |

`FileHelper.uploadPresignedFile` (`@churchapps/helpers`) gestisce tutte le forme e restituisce l'ID file del provider quando la risposta lo include (Drive). Il client lo passa come `externalId` nella registrazione `POST /content/files`; `files.provider` + `files.externalId` registrano dove si trovano i byte (ID file di Drive; percorso per gli altri). Il controllo della quota di 100MB si applica solo quando il provider risolto è `churchapps`.

## Download pubblici {#public-downloads}

I cloud dei consumatori non possono essere collegati direttamente (i link di Drive superano la quota, quelli di Dropbox/OneDrive scadono), quindi per il trio OAuth `contentPath` punta a una route stabile dell'Api: `GET /content/files/download/:id` (anonima) carica la riga del file, genera un link diretto a breve durata tramite `getDownloadUrl` del provider (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`), lo memorizza in memoria per 30 minuti e reindirizza con 302 e `Cache-Control: max-age=300`. Il traffico passa direttamente tra il browser e il provider, mai attraverso l'Api. Il provider S3-compatibile salta del tutto il reindirizzamento: `contentPath` è l'URL stabile `publicBase + key` (il bucket deve consentire la lettura pubblica e il CORS PUT).

Eliminazioni e download vengono instradati in base a `files.provider` (`StorageResolver.forFile`); le righe legacy senza di esso ricadono sull'instradamento per prefisso dell'URL. Le rinomine riguardano solo il database per i file BYOS (i byte sono indirizzati tramite `externalId`, non tramite il nome). Scollegare un provider che ha ancora dei file disattiva in modo soft la riga (conserva i token, così download ed eliminazioni continuano a funzionare) invece di eliminarla.

## Collegamento (B1Admin → Impostazioni → Archiviazione file) {#connecting-b1admin--settings--file-storage}

Il trio OAuth usa lo stesso flusso di relay dei provider di contenuti: popup → consenso del provider → `{membershipApi}/oauth/relay/callback` → B1Admin interroga la sessione di relay → `POST /content/storage/exchange` esegue lo scambio codice→token lato server (i segreti dei client non lasciano mai il server; `GOOGLE_DRIVE_CLIENT_SECRET` per Google, `ONEDRIVE_CLIENT_SECRET` per OneDrive, Dropbox è un client pubblico PKCE). Gli ID client si trovano in `B1Admin/src/settings/components/byosProviders.ts` e `Api .../ByosAuth.ts`. Gli ambiti sono volutamente minimi: `drive.file` di Google (solo i file creati dall'app -- nessuna verifica per ambiti ristretti), `Files.ReadWrite.AppFolder` di OneDrive, accesso alla cartella dell'app di Dropbox. S3 è un semplice modulo per le credenziali.

Nota sull'ambito: BYOS riguarda solo le superfici `/content/files`. Immagini della galleria, miniature, loghi e foto delle persone restano sul provider predefinito (piccoli, serviti dalla CDN, ottimizzati per le immagini). Un client può anche passare `platformStorage: true` nel corpo di `postUrl` per fissare un caricamento al provider predefinito churchapps indipendentemente dall'impostazione BYOS della chiesa -- FreeShow lo usa per lo stato di sincronizzazione `files/group/{teamId}/current.zip`, che viene letto direttamente dall'host pubblico dei contenuti e non viene mai registrato come riga di file.
