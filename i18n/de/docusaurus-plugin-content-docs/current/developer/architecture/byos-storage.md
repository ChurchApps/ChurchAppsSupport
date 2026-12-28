---
title: "Eigener Speicher (BYOS)"
description: "Verbinden Sie in B1 Admin Ihr eigenes Google Drive, Dropbox, OneDrive oder einen S3-kompatiblen Bucket, damit Datei-Uploads der Gemeinde das Plattform-Limit von 100 MB umgehen."
---

# Eigener Speicher (BYOS)

Gemeinden erhalten etwa 100 MB kostenlosen gehosteten Dateispeicher (die Oberflächen `/content/files`: Dateien der Website, Gruppenressourcen). BYOS erlaubt es einer Gemeinde, ihren eigenen Cloud-Speicher zu verknüpfen — **Google Drive, Dropbox, OneDrive oder einen beliebigen S3-kompatiblen Bucket (AWS S3, Cloudflare R2, Backblaze B2)** —, sodass neue Uploads ohne Plattform-Obergrenze im eigenen Konto der Gemeinde landen. ChurchApps bleibt kostenlos; das Konto der Gemeinde ist die Grenze.

## Die Anbieter-Schnittstelle {#the-provider-seam}

BYOS nutzt die Speicherschnittstelle wieder, die für [MinistryStuff](./ministrystuff.md) gebaut wurde: `IStorageProvider` (`Packages/apihelper`), der pro Gemeinde von `StorageResolver` anhand der Tabelle `content.storageProviders` aufgelöst wird. Anders als die Einzelinstanz-Anbieter `churchapps`/`ministrystuff` halten BYOS-Anbieter Zugangsdaten pro Gemeinde; daher erstellt `StorageResolver.forChurch` pro Anfrage eine Instanz aus der Zeile der Gemeinde. Die Implementierungen liegen neben dem Resolver in `Api/src/modules/content/helpers/`: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider` sowie `ByosAuth` (OAuth-Token-Austausch und Aktualisierung mit single-flight — Dropbox rotiert Refresh-Tokens, daher werden Aktualisierungen auf dieselbe Weise dedupliziert wie bei `ProviderProxyController`).

`storageProviders` enthält die Zugangsdaten: `accessToken`/`refreshToken`/`tokenExpiresAt` (verschlüsselt, OAuth-Trio) oder `apiKey`/`apiSecret` + `settings`-JSON (`{endpoint, region, bucket, publicBase}`, S3). Tokens erreichen nie den Client — `GET /content/storage/providers` maskiert Geheimnisse und liefert einen booleschen Wert `connected`.

## Upload-Ablauf {#upload-flow}

Derselbe dreistufige Vertrag wie zuvor, mit einer erweiterten Presign-Form. `POST /content/files/postUrl` gibt `PresignedPostData` zurück, das nun optional `method`, `rawBody`, `headers`, `chunkSize` und `externalIdField` enthält:

| Anbieter | Presign | Client sendet die Bytes |
|---|---|---|
| churchapps (Standard) | S3-Presigned-POST | Multipart-Formular (veraltet) |
| Google Drive | resumable Upload-Sitzung (`drive.file`-Scope) | einzelnes PUT an die Sitzungs-URI |
| Dropbox | `files/get_temporary_upload_link` (4 h) | rohes POST |
| OneDrive | `createUploadSession` (approot) | chunked PUT (20 MiB, Vielfaches von 320 KiB laut Graph) |
| S3-kompatibel | Presigned PUT (B2 hat keine POST-Policies) | rohes PUT |

`FileHelper.uploadPresignedFile` (`@churchapps/helpers`) verarbeitet alle Formen und gibt die Datei-ID des Anbieters zurück, wenn die Antwort eine enthält (Drive). Der Client übergibt sie als `externalId` bei der Registrierung `POST /content/files`; `files.provider` + `files.externalId` halten fest, wo die Bytes liegen (Drive-Datei-ID; bei den anderen der Pfad). Die Kontingentprüfung von 100 MB gilt nur, wenn der aufgelöste Anbieter `churchapps` ist.

## Öffentliche Downloads {#public-downloads}

Verbraucher-Clouds können nicht per Hotlink eingebunden werden (Drive-Links sind über dem Kontingent, Dropbox- und OneDrive-Links laufen ab). Für das OAuth-Trio zeigt `contentPath` deshalb auf eine stabile Api-Route: `GET /content/files/download/:id` (anonym) lädt die Dateizeile, erzeugt über `getDownloadUrl` des Anbieters (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`) einen kurzlebigen direkten Link, speichert ihn 30 Minuten im Speicher und leitet mit 302 weiter, mit `Cache-Control: max-age=300`. Der Datenverkehr läuft zwischen Browser und Anbieter, nie über die Api. S3-kompatible Anbieter überspringen die Weiterleitung vollständig — `contentPath` ist dort die stabile URL `publicBase + key` (der Bucket muss öffentliches Lesen und CORS-PUT erlauben).

Löschungen und Downloads werden über `files.provider` geroutet (`StorageResolver.forFile`); Altzeilen ohne diesen Wert fallen auf das Routing über das URL-Präfix zurück. Umbenennungen betreffen bei BYOS-Dateien nur die Datenbank (die Bytes werden über `externalId` adressiert, nicht über den Namen). Trennt man einen Anbieter, bei dem noch Dateien liegen, wird die Zeile weich deaktiviert (die Tokens bleiben erhalten, damit Downloads und Löschungen weiter funktionieren), statt sie zu löschen.

## Verbinden (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

Das OAuth-Trio nutzt denselben Relay-Ablauf wie die Inhalts-Anbieter: Popup → Zustimmung beim Anbieter → `{membershipApi}/oauth/relay/callback` → B1Admin fragt die Relay-Sitzung ab → `POST /content/storage/exchange` führt den serverseitigen Austausch von Code gegen Token durch (Client-Geheimnisse verlassen nie den Server; Google `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive `ONEDRIVE_CLIENT_SECRET`, Dropbox ist ein PKCE-Public-Client). Client-IDs stehen in `B1Admin/src/settings/components/byosProviders.ts` und `Api .../ByosAuth.ts`. Die Scopes sind bewusst minimal gehalten: Google `drive.file` (nur von der App erstellte Dateien — keine Prüfung eingeschränkter Scopes), OneDrive `Files.ReadWrite.AppFolder`, Dropbox Zugriff auf den App-Ordner. S3 ist ein einfaches Formular für Zugangsdaten.

Hinweis zum Umfang: BYOS betrifft nur die Oberflächen `/content/files`. Galeriebilder, Vorschaubilder, Logos und Personenfotos bleiben beim Standardanbieter (klein, über CDN ausgeliefert, bildoptimiert). Ein Client kann im `postUrl`-Body außerdem `platformStorage: true` übergeben, um einen Upload unabhängig von der BYOS-Einstellung der Gemeinde auf den Standardanbieter `churchapps` festzulegen. FreeShow nutzt dies für den Synchronisationsstand `files/group/{teamId}/current.zip`, der direkt vom öffentlichen Content-Host gelesen und nie als Dateizeile registriert wird.
