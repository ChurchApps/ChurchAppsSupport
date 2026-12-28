---
title: "Egen lagring (BYOS)"
description: "Koble til din egen Google Drive, Dropbox, OneDrive eller S3-kompatible bøtte i B1 Admin, slik at menighetens filopplastinger hopper over plattformens grense på 100 MB."
---

# Egen lagring (BYOS)

Menigheter får rundt 100 MB gratis vertslagring for filer (`/content/files`-flatene: Files på nettsiden, grupperessurser). BYOS lar en menighet koble til sin egen skylagring — **Google Drive, Dropbox, OneDrive eller en hvilken som helst S3-kompatibel bøtte (AWS S3, Cloudflare R2, Backblaze B2)** — slik at nye opplastinger havner på menighetens egen konto uten plattformgrense. ChurchApps forblir gratis; menighetens egen konto er grensen.

## Leverandørsømmen {#the-provider-seam}

BYOS gjenbruker lagringssømmen som ble bygget for [MinistryStuff](./ministrystuff.md): `IStorageProvider` (`Packages/apihelper`) løses opp per menighet av `StorageResolver` fra tabellen `content.storageProviders`. I motsetning til de enkeltstående `churchapps`/`ministrystuff`-leverandørene har BYOS-leverandører legitimasjon per menighet, så `StorageResolver.forChurch` oppretter en instans per forespørsel fra menighetens rad. Implementasjonene ligger ved siden av resolveren i `Api/src/modules/content/helpers/`: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, pluss `ByosAuth` (OAuth-tokenutveksling og single-flight-fornyelse — Dropbox roterer oppdateringstokener, så fornyelser dedupliseres på samme måte som `ProviderProxyController` gjør).

`storageProviders` inneholder legitimasjonen: `accessToken`/`refreshToken`/`tokenExpiresAt` (kryptert, OAuth-trioen) eller `apiKey`/`apiSecret` + `settings`-JSON (`{endpoint, region, bucket, publicBase}`, S3). Tokener når aldri klienten — `GET /content/storage/providers` maskerer hemmeligheter og returnerer en `connected`-boolsk verdi.

## Opplastingsflyt {#upload-flow}

Samme tretrinnskontrakt som før, med en utvidet presign-form. `POST /content/files/postUrl` returnerer `PresignedPostData`, som nå valgfritt inneholder `method`, `rawBody`, `headers`, `chunkSize` og `externalIdField`:

| Leverandør | Presign | Klienten sender bytene |
|---|---|---|
| churchapps (standard) | S3 presigned POST | multipart-skjema (eldre) |
| Google Drive | resumable upload session (`drive.file`-scope) | én PUT til session-URI-en |
| Dropbox | `files/get_temporary_upload_link` (4 t) | rå POST |
| OneDrive | `createUploadSession` (approot) | delt PUT (20 MiB, Graph 320 KiB-multipler) |
| S3-kompatibel | presigned PUT (B2 har ingen POST-policyer) | rå PUT |

`FileHelper.uploadPresignedFile` (`@churchapps/helpers`) håndterer alle formene og returnerer leverandørens fil-ID når svaret inneholder en (Drive). Klienten sender den som `externalId` i registreringen `POST /content/files`; `files.provider` + `files.externalId` registrerer hvor bytene ligger (Drive-fil-ID; sti for de andre). 100 MB-kvotesjekken gjelder bare når den løste leverandøren er `churchapps`.

## Offentlige nedlastinger {#public-downloads}

Forbrukerskyer kan ikke hotlinkes (Drive-lenker går tom for kvote, Dropbox- og OneDrive-lenker utløper), så for OAuth-trioen peker `contentPath` på en stabil Api-rute: `GET /content/files/download/:id` (anonym) laster filraden, lager en kortlevd direkte lenke via leverandørens `getDownloadUrl` (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`), cacher den i minnet i 30 minutter, og sender en 302-omdirigering med `Cache-Control: max-age=300`. Båndbredden går mellom nettleser og leverandør, aldri gjennom Api-et. S3-kompatibel hopper over omdirigeringen helt — `contentPath` er den stabile `publicBase + key`-URL-en (bøtten må tillate offentlig lesing og CORS PUT).

Sletting og nedlasting rutes etter `files.provider` (`StorageResolver.forFile`); eldre rader uten den faller tilbake til ruting etter URL-prefiks. Omdøping skjer bare i databasen for BYOS-filer (bytene adresseres med `externalId`, ikke navn). Å koble fra en leverandør som fortsatt har filer, deaktiverer raden mykt (beholder tokener slik at nedlastinger og slettinger fortsetter å fungere) i stedet for å slette den.

## Koble til (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

OAuth-trioen bruker samme relé-flyt som innholdsleverandører: popup → samtykke hos leverandøren → `{membershipApi}/oauth/relay/callback` → B1Admin spør relé-sesjonen → `POST /content/storage/exchange` utfører kode-til-token-utvekslingen på serversiden (klienthemmeligheter forlater aldri serveren; Google `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive `ONEDRIVE_CLIENT_SECRET`, Dropbox er en PKCE-offentlig klient). Klient-ID-ene ligger i `B1Admin/src/settings/components/byosProviders.ts` og `Api .../ByosAuth.ts`. Scopene er bevisst minimale: Google `drive.file` (bare app-opprettede filer — ingen verifisering av begrensede scopes), OneDrive `Files.ReadWrite.AppFolder`, Dropbox app-mappetilgang. S3 er et vanlig legitimasjonsskjema.

Merknad om omfang: BYOS dekker bare `/content/files`-flatene. Galleribilder, miniatyrbilder, logoer og personbilder blir på standardleverandøren (små, CDN-servert, bildeoptimalisert). En klient kan også sende `platformStorage: true` i `postUrl`-kroppen for å feste en opplasting til standard churchapps-leverandøren uavhengig av menighetens BYOS-innstilling — FreeShow bruker dette for sin `files/group/{teamId}/current.zip`-synkroniseringstilstand, som leses direkte fra den offentlige innholdsverten og aldri registreres som en filrad.
