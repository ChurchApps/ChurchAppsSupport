---
title: "Almacenamiento propio (BYOS)"
description: "Conecte su propio Google Drive, Dropbox, OneDrive o bucket compatible con S3 en B1 Admin para que las subidas de archivos de la iglesia no tengan el límite de 100 MB de la plataforma."
---

# Almacenamiento propio (BYOS)

Las iglesias tienen ~100 MB de almacenamiento de archivos alojado gratuito (las superficies `/content/files`: archivos del sitio web, recursos de grupos). BYOS permite que una iglesia vincule su propio almacenamiento en la nube — **Google Drive, Dropbox, OneDrive o cualquier bucket compatible con S3 (AWS S3, Cloudflare R2, Backblaze B2)** — para que las nuevas subidas se guarden en la cuenta propia de la iglesia sin límite de plataforma. ChurchApps sigue siendo gratuito; el límite es la cuenta propia de la iglesia.

## El punto de integración de proveedores {#the-provider-seam}

BYOS reutiliza el punto de integración de almacenamiento creado para [MinistryStuff](./ministrystuff.md): `IStorageProvider` (`Packages/apihelper`), resuelto por iglesia mediante `StorageResolver` a partir de la tabla `content.storageProviders`. A diferencia de los proveedores singleton `churchapps`/`ministrystuff`, los proveedores BYOS guardan credenciales por iglesia, así que `StorageResolver.forChurch` crea una instancia por solicitud a partir de la fila de la iglesia. Las implementaciones están junto al resolver en `Api/src/modules/content/helpers/`: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, además de `ByosAuth` (intercambio de tokens OAuth y renovación de vuelo único: Dropbox rota los refresh tokens, así que las renovaciones se deduplican del mismo modo en que lo hace `ProviderProxyController`).

`storageProviders` guarda las credenciales: `accessToken`/`refreshToken`/`tokenExpiresAt` (cifrados, el trío OAuth) o `apiKey`/`apiSecret` + el JSON `settings` (`{endpoint, region, bucket, publicBase}`, S3). Los tokens nunca llegan al cliente: `GET /content/storage/providers` enmascara los secretos y devuelve un booleano `connected`.

## Flujo de subida {#upload-flow}

El mismo contrato de tres pasos de antes, con una forma de presign ampliada. `POST /content/files/postUrl` devuelve `PresignedPostData`, que ahora puede incluir opcionalmente `method`, `rawBody`, `headers`, `chunkSize` y `externalIdField`:

| Proveedor | Presign | El cliente envía los bytes |
|---|---|---|
| churchapps (predeterminado) | POST prefirmado de S3 | formulario multipart (heredado) |
| Google Drive | sesión de subida reanudable (ámbito `drive.file`) | un solo PUT a la URI de la sesión |
| Dropbox | `files/get_temporary_upload_link` (4 h) | POST sin procesar |
| OneDrive | `createUploadSession` (approot) | PUT fragmentado (20 MiB, múltiplos de 320 KiB de Graph) |
| Compatible con S3 | PUT prefirmado (B2 no tiene políticas POST) | PUT sin procesar |

`FileHelper.uploadPresignedFile` (`@churchapps/helpers`) gestiona todas las formas y devuelve el id del archivo del proveedor cuando la respuesta lo incluye (Drive). El cliente lo pasa como `externalId` en el registro `POST /content/files`; `files.provider` + `files.externalId` registran dónde están los bytes (id de archivo de Drive; ruta para los demás). La comprobación de cuota de 100 MB solo se aplica cuando el proveedor resuelto es `churchapps`.

## Descargas públicas {#public-downloads}

Las nubes de consumo no se pueden enlazar directamente (los enlaces de Drive superan la cuota, los de Dropbox/OneDrive caducan), así que para el trío OAuth `contentPath` apunta a una ruta estable de la Api: `GET /content/files/download/:id` (anónima) carga la fila del archivo, genera un enlace directo de corta duración mediante el `getDownloadUrl` del proveedor (`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`), lo guarda en caché en memoria durante 30 minutos y redirige con 302 con `Cache-Control: max-age=300`. El tráfico circula entre el navegador y el proveedor, nunca por la Api. El compatible con S3 omite la redirección por completo: `contentPath` es la URL estable `publicBase + key` (el bucket debe permitir lectura pública y CORS PUT).

Las eliminaciones y descargas se enrutan según `files.provider` (`StorageResolver.forFile`); las filas heredadas sin él recurren al enrutamiento por prefijo de URL. Los cambios de nombre solo afectan a la base de datos para los archivos BYOS (los bytes se direccionan por `externalId`, no por nombre). Desconectar un proveedor que todavía tiene archivos desactiva de forma suave la fila (conserva los tokens para que las descargas y eliminaciones sigan funcionando) en lugar de borrarla.

## Conexión (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

El trío OAuth usa el mismo flujo de relay que los proveedores de contenido: ventana emergente → consentimiento del proveedor → `{membershipApi}/oauth/relay/callback` → B1Admin consulta la sesión del relay → `POST /content/storage/exchange` realiza en el servidor el intercambio de código por token (los secretos de cliente nunca salen del servidor; Google `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive `ONEDRIVE_CLIENT_SECRET`; Dropbox es un cliente público con PKCE). Los ids de cliente están en `B1Admin/src/settings/components/byosProviders.ts` y `Api .../ByosAuth.ts`. Los ámbitos son deliberadamente mínimos: Google `drive.file` (solo archivos creados por la app, sin verificación de ámbito restringido), OneDrive `Files.ReadWrite.AppFolder`, acceso a la carpeta de la app de Dropbox. S3 es un formulario de credenciales sencillo.

Nota sobre el alcance: BYOS cubre solo las superficies `/content/files`. Las imágenes de galería, las miniaturas, los logotipos y las fotos de personas se quedan en el proveedor predeterminado (son pequeños, se sirven desde CDN y están optimizados para imágenes). Un cliente también puede pasar `platformStorage: true` en el cuerpo de `postUrl` para fijar una subida al proveedor churchapps predeterminado, sin importar la configuración BYOS de la iglesia; FreeShow lo usa para su estado de sincronización `files/group/{teamId}/current.zip`, que se lee directamente desde el host público de contenido y nunca se registra como fila de archivo.
