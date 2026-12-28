---
title: "Stockage fourni par l'église (BYOS)"
description: "Connectez votre propre Google Drive, Dropbox, OneDrive ou compartiment compatible S3 dans B1 Admin afin que les téléversements de fichiers de l'église contournent la limite de 100 Mo de la plateforme."
---

# Stockage fourni par l'église (BYOS)

Les églises bénéficient d'environ 100 Mo de stockage de fichiers hébergé gratuitement (les surfaces `/content/files` : fichiers du site web, ressources de groupe). BYOS permet à une église de relier son propre stockage cloud — **Google Drive, Dropbox, OneDrive ou tout compartiment compatible S3 (AWS S3, Cloudflare R2, Backblaze B2)** — afin que les nouveaux téléversements aboutissent dans le compte de l'église, sans plafond de la plateforme. ChurchApps reste gratuit ; le compte de l'église constitue la seule limite.

## Le point d'intégration des fournisseurs {#the-provider-seam}

BYOS réutilise le point d'intégration de stockage créé pour [MinistryStuff](./ministrystuff.md) : `IStorageProvider` (`Packages/apihelper`), résolu pour chaque église par `StorageResolver` à partir de la table `content.storageProviders`. Contrairement aux fournisseurs singletons `churchapps`/`ministrystuff`, les fournisseurs BYOS détiennent des identifiants propres à chaque église ; `StorageResolver.forChurch` construit donc une instance à chaque requête à partir de la ligne de l'église. Les implémentations se trouvent à côté du résolveur dans `Api/src/modules/content/helpers/` : `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, ainsi que `ByosAuth` (échange de jetons OAuth + rafraîchissement en vol unique — Dropbox fait tourner les jetons de rafraîchissement, donc les rafraîchissements sont dédoublonnés de la même façon que `ProviderProxyController`).

`storageProviders` contient les identifiants : `accessToken`/`refreshToken`/`tokenExpiresAt` (chiffrés, trio OAuth) ou `apiKey`/`apiSecret` + JSON `settings` (`{endpoint, region, bucket, publicBase}`, S3). Les jetons n'atteignent jamais le client — `GET /content/storage/providers` masque les secrets et renvoie un booléen `connected`.

## Flux de téléversement {#upload-flow}

Même contrat en trois étapes qu'auparavant, avec une forme de pré-signature étendue. `POST /content/files/postUrl` renvoie `PresignedPostData`, qui porte désormais optionnellement `method`, `rawBody`, `headers`, `chunkSize` et `externalIdField` :

| Fournisseur | Pré-signature | Ce que le client envoie |
|---|---|---|
| churchapps (par défaut) | POST pré-signé S3 | formulaire multipart (ancien) |
| Google Drive | session de téléversement reprenable (portée `drive.file`) | un seul PUT vers l'URI de la session |
| Dropbox | `files/get_temporary_upload_link` (4 h) | POST brut |
| OneDrive | `createUploadSession` (approot) | PUT par morceaux (20 Mio, multiple de 320 Kio pour Graph) |
| Compatible S3 | PUT pré-signé (B2 n'a pas de politiques POST) | PUT brut |

`FileHelper.uploadPresignedFile` (`@churchapps/helpers`) gère toutes les formes et renvoie l'identifiant de fichier du fournisseur lorsque la réponse le contient (Drive). Le client le transmet comme `externalId` dans l'enregistrement `POST /content/files` ; `files.provider` + `files.externalId` indiquent où se trouvent les octets (identifiant de fichier Drive ; chemin pour les autres). Le contrôle de quota de 100 Mo ne s'applique que lorsque le fournisseur résolu est `churchapps`.

## Téléchargements publics {#public-downloads}

Les clouds grand public ne peuvent pas être liés directement (les liens Drive dépassent leur quota, les liens Dropbox/OneDrive expirent) ; pour le trio OAuth, `contentPath` pointe donc vers une route stable de l'Api : `GET /content/files/download/:id` (anonyme) charge la ligne du fichier, génère un lien direct de courte durée via `getDownloadUrl` du fournisseur (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`), le met en cache en mémoire pendant 30 minutes, puis redirige en 302 avec `Cache-Control: max-age=300`. La bande passante circule entre le navigateur et le fournisseur, jamais par l'Api. Le compatible S3 ignore entièrement la redirection — `contentPath` est l'URL stable `publicBase + key` (le compartiment doit autoriser la lecture publique et le CORS PUT).

Les suppressions et les téléchargements sont routés par `files.provider` (`StorageResolver.forFile`) ; les anciennes lignes sans cette valeur reviennent au routage par préfixe d'URL. Les renommages ne touchent que la base de données pour les fichiers BYOS (les octets sont adressés par `externalId`, et non par nom). Déconnecter un fournisseur qui contient encore des fichiers désactive la ligne en douceur (les jetons sont conservés pour que les téléchargements et suppressions continuent de fonctionner) au lieu de la supprimer.

## Connexion (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

Le trio OAuth utilise le même flux de relais que les fournisseurs de contenu : fenêtre popup → consentement du fournisseur → `{membershipApi}/oauth/relay/callback` → B1Admin interroge la session de relais → `POST /content/storage/exchange` effectue côté serveur l'échange code→jeton (les secrets client ne quittent jamais le serveur ; Google `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive `ONEDRIVE_CLIENT_SECRET`, Dropbox est un client public PKCE). Les identifiants client se trouvent dans `B1Admin/src/settings/components/byosProviders.ts` et `Api .../ByosAuth.ts`. Les portées sont volontairement minimales : Google `drive.file` (fichiers créés par l'application uniquement — pas de vérification de portée restreinte), OneDrive `Files.ReadWrite.AppFolder`, accès au dossier de l'application Dropbox. S3 est un simple formulaire d'identifiants.

Remarque sur la portée : BYOS ne couvre que les surfaces `/content/files`. Les images de galerie, les vignettes, les logos et les photos de personnes restent chez le fournisseur par défaut (petites, servies par CDN, optimisées pour l'image). Un client peut aussi passer `platformStorage: true` dans le corps de `postUrl` pour forcer un téléversement vers le fournisseur churchapps par défaut, quel que soit le réglage BYOS de l'église — FreeShow utilise cette option pour son état de synchronisation `files/group/{teamId}/current.zip`, lu directement depuis l'hôte de contenu public et jamais enregistré comme ligne de fichier.
