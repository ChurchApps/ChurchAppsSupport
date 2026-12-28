---
title: "Sariling Storage (BYOS)"
description: "Ikonekta ang sarili mong Google Drive, Dropbox, OneDrive, o S3-compatible bucket sa B1 Admin para hindi maapektuhan ng 100MB na limitasyon ng platform ang mga file upload ng simbahan."
---

# Sariling Storage (Bring-Your-Own Storage, BYOS)

Nakakakuha ang mga simbahan ng humigit-kumulang 100MB na libreng hosted na file storage (ang mga surface na `/content/files`: website Files, group resources). Pinapayagan ng BYOS ang simbahan na ikonekta ang sarili nitong cloud storage — **Google Drive, Dropbox, OneDrive, o anumang S3-compatible bucket (AWS S3, Cloudflare R2, Backblaze B2)** — para ang mga bagong upload ay mapunta sa sarili nitong account ng simbahan nang walang limitasyon ng platform. Nananatiling libre ang ChurchApps; ang account ng simbahan mismo ang limitasyon.

## Ang provider seam {#the-provider-seam}

Ginagamit muli ng BYOS ang storage seam na ginawa para sa [MinistryStuff](./ministrystuff.md): ang `IStorageProvider` (`Packages/apihelper`), na nire-resolve bawat simbahan ng `StorageResolver` mula sa talahanayang `content.storageProviders`. Hindi tulad ng mga singleton na `churchapps`/`ministrystuff` provider, may credentials bawat simbahan ang mga BYOS provider, kaya gumagawa ang `StorageResolver.forChurch` ng instance bawat request mula sa row ng simbahan. Nasa tabi ng resolver sa `Api/src/modules/content/helpers/` ang mga implementasyon: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, at ang `ByosAuth` (palitan ng OAuth token + single-flight refresh — nagro-rotate ng refresh token ang Dropbox, kaya dinededuplicate ang mga refresh sa parehong paraan ng ginagawa ng `ProviderProxyController`).

Dala ng `storageProviders` ang mga credential: `accessToken`/`refreshToken`/`tokenExpiresAt` (naka-encrypt, tatlong OAuth field) o `apiKey`/`apiSecret` + `settings` JSON (`{endpoint, region, bucket, publicBase}`, para sa S3). Hindi kailanman umaabot sa client ang mga token — tinatakpan ng `GET /content/storage/providers` ang mga secret at nagbabalik ng boolean na `connected`.

## Daloy ng upload {#upload-flow}

Kapareho ng dating three-step contract, na may pinalawak na presign shape. Nagbabalik ang `POST /content/files/postUrl` ng `PresignedPostData` na ngayon ay opsyonal nang nagdadala ng `method`, `rawBody`, `headers`, `chunkSize`, at `externalIdField`:

| Provider | Presign | Ipinapadala ng client na bytes |
|---|---|---|
| churchapps (default) | S3 presigned POST | multipart form (legacy) |
| Google Drive | resumable upload session (`drive.file` scope) | isang PUT sa session URI |
| Dropbox | `files/get_temporary_upload_link` (4h) | raw POST |
| OneDrive | `createUploadSession` (approot) | chunked PUT (20MiB, Graph 320KiB-multiple) |
| S3-compatible | presigned PUT (walang POST policy ang B2) | raw PUT |

Hinahawakan ng `FileHelper.uploadPresignedFile` (`@churchapps/helpers`) ang lahat ng shape at ibinabalik ang provider file id kapag may dala nito ang response (Drive). Ipinapasa ito ng client bilang `externalId` sa `POST /content/files` registration; itinatala ng `files.provider` + `files.externalId` kung nasaan ang bytes (Drive file id; path para sa iba). Ang 100MB quota check ay nalalapat lamang kapag `churchapps` ang na-resolve na provider.

## Mga public download {#public-downloads}

Hindi maaaring i-hotlink ang mga consumer cloud (nauubos ang quota ng Drive links, nag-e-expire ang Dropbox/OneDrive links), kaya para sa OAuth trio, tumuturo ang `contentPath` sa isang stable na Api route: ang `GET /content/files/download/:id` (anonymous) ay naglo-load ng file row, gumagawa ng short-lived direct link sa pamamagitan ng `getDownloadUrl` ng provider (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`), kinakatas ito sa memorya nang 30 minuto, at nagre-redirect nang 302 na may `Cache-Control: max-age=300`. Ang bandwidth ay dumadaan sa browser↔provider, hindi kailanman sa Api. Nilalaktawan nang buo ng S3-compatible ang redirect — ang `contentPath` ay ang stable na `publicBase + key` URL (dapat payagan ng bucket ang public read at CORS PUT).

Ang mga delete at download ay ini-route ayon sa `files.provider` (`StorageResolver.forFile`); ang mga legacy row na walang ito ay bumabalik sa URL-prefix routing. DB lamang ang rename para sa mga BYOS file (ang bytes ay tinutukoy ng `externalId`, hindi ng pangalan). Ang pagdiskonekta ng provider na mayroon pang file ay nagso-soft-disable ng row (pinapanatili ang mga token para patuloy na gumana ang mga download/delete) sa halip na burahin ito.

## Pagkonekta (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

Ginagamit ng OAuth trio ang parehong relay flow gaya ng content providers: popup → pahintulot ng provider → `{membershipApi}/oauth/relay/callback` → nagpo-poll ang B1Admin sa relay session → ginagawa ng `POST /content/storage/exchange` ang server-side na code→token exchange (hindi kailanman umaalis sa server ang client secrets; Google `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive `ONEDRIVE_CLIENT_SECRET`, ang Dropbox ay PKCE public client). Nasa `B1Admin/src/settings/components/byosProviders.ts` at `Api .../ByosAuth.ts` ang client id. Sinadyang minimal ang mga scope: Google `drive.file` (mga file na ginawa ng app lamang — walang restricted-scope verification), OneDrive `Files.ReadWrite.AppFolder`, Dropbox app-folder access. Plain na credential form ang S3.

Tala sa saklaw: sakop lamang ng BYOS ang mga surface na `/content/files`. Nananatili sa default provider ang gallery images, thumbnails, logo, at person photos (maliit, CDN-served, image-optimized). Maaari ring magpasa ang client ng `platformStorage: true` sa `postUrl` body para i-pin ang isang upload sa default na churchapps provider anuman ang BYOS setting ng simbahan — ginagamit ito ng FreeShow para sa sync state nitong `files/group/{teamId}/current.zip`, na direktang binabasa mula sa public content host at hindi kailanman nire-register bilang file row.
