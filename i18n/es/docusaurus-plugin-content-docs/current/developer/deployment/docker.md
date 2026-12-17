---
title: "Autoalojamiento con Docker"
description: "Instale en su propia máquina una pila privada de B1 Admin, portal de miembros, API y almacenamiento SQLite integrado con Docker, y luego actualícela y haga copias de seguridad con el comando b1."
---

# Autoalojamiento con Docker

<div class="article-intro">

Ejecute su propia instancia privada de B1 Admin, del portal de miembros y sitio web de B1, y de la API en cualquier equipo con Docker: un servidor doméstico, un VPS pequeño o un equipo local. Un comando la instala, un comando la actualiza, y cada actualización toma primero una copia de seguridad. Los datos se guardan en archivos SQLite, así que no hay ningún servidor de base de datos que ejecutar. El autohospedaje está en beta.

</div>

## Inicio rápido

<div class="prereqs">
<h4>Lo que necesita</h4>

- Una máquina Linux (o macOS / Windows con WSL o Git Bash; el asistente `b1` es un script de bash) con [Docker Engine](https://docs.docker.com/engine/install/) y Compose v2.24.4 o posterior (incluido en Docker Desktop)
- Unos 2 GB de RAM y 5 GB de disco para ejecutarla, y más de ambos mientras se compilan las imágenes
- Acceso HTTPS saliente. La lectura y la búsqueda de la Biblia usan la API de ChurchApps
- Para un sitio público: un nombre de dominio que apunte a la máquina, con los puertos 80 y 443 accesibles

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Omita `--domain` para ejecutarla en `http://localhost`. El instalador crea una carpeta `b1church`, escribe un `.env`, compila las imágenes de la API, B1 Admin y B1App a partir del código fuente en GitHub, y espera hasta que la API informe que está saludable. Ejecútelo desde un directorio que todavía no tenga una carpeta `b1church`. La API crea sus archivos de base de datos y sus claves privadas en el primer arranque.

Cuando se publique una versión de SQLite compatible, puede instalar imágenes precompiladas en lugar de compilarlas agregando `--version X.Y.Z`. Las imágenes `stable` anteriores pertenecen a la versión de MySQL anterior y no funcionan con este instalador.

Cuando termine:

1. Abra **https://church.example.org/admin** (o http://localhost/admin) y haga clic en **Register**.
2. Siga las indicaciones de la aplicación para crear su primera iglesia. Usted es propietario de esa iglesia. Su sitio web y su portal de miembros estarán en línea en **https://church.example.org/** en cuanto exista.
3. Si necesita las herramientas de **Server Admin**, [otórguese acceso de servidor](#grant-server-admin-access).

:::warning
Hasta que configure el [correo electrónico](#configuration), cualquiera que pueda llegar al sitio puede registrarse con cualquier dirección, porque el servidor no puede enviar un mensaje para verificarla. Mantenga un servidor nuevo detrás de un cortafuegos mientras configura el correo y el acceso.
:::

Todo funciona detrás de un solo dominio:

| Ruta | Servicio |
|------|----------|
| `/` | B1App: sitio web de la iglesia y portal de miembros |
| `/admin` | B1Admin: panel del personal |
| `/api` | API, archivos subidos y el websocket de actualizaciones en vivo |

HTTPS es automático: el proxy [Caddy](https://caddyserver.com/) incluido obtiene y renueva un certificado de Let's Encrypt para el dominio definido en `.env`. Solo se exponen los puertos 80 y 443. Una instalación en `localhost` acepta conexiones solo desde la misma máquina.

### Conceder acceso de administrador del servidor {#grant-server-admin-access}

El registro nunca convierte a nadie en administrador del servidor, ni siquiera la primera cuenta. Conceda el acceso desde el equipo que ejecuta Docker, usando el ID de usuario y la dirección de correo de la persona. Primero liste las cuentas para encontrar el ID y confirme directamente con la persona que la cuenta es suya:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Luego conceda el acceso:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Pídale que cierre sesión y vuelva a iniciarla. Después aparecerá para ella la página **Server Admin**.

## El comando `b1`

El instalador deja un script `deploy/b1` junto a `docker-compose.yml`. Es lo único que necesita en el día a día:

| Comando | Qué hace |
|---------|----------|
| `./deploy/b1 upgrade` | Haga una copia de seguridad, compile el código fuente más reciente (o descargue la versión configurada), reinicie y verifique que la API esté saludable |
| `./deploy/b1 upgrade X.Y.Z` | Igual, para una versión publicada específica. No aplica a instalaciones compiladas desde el código fuente |
| `./deploy/b1 backup` | Guarde las bases de datos, los archivos subidos, las claves y `.env` en `backups/<timestamp>-<id>/`. La API se detiene brevemente |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Reemplaza todos los datos, archivos, claves y ajustes actuales con una copia de seguridad |
| `./deploy/b1 rollback` | Restaura la copia más reciente, incluida la versión con la que se tomó |
| `./deploy/b1 status` | Versión instalada y estado de los contenedores |
| `./deploy/b1 logs api` | Sigue los registros de un servicio |

Las versiones publicadas se entregan como un solo paquete con número de versión, así que las tres imágenes siempre coinciden. Las notas de cada versión están en [las versiones de B1Admin](https://github.com/ChurchApps/B1Admin/releases).

## Configuración {#configuration}

Toda la configuración está en `.env`, junto a `docker-compose.yml`. El instalador completa las obligatorias:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org         # lo que sirve Caddy; http://localhost para una instalación local
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org   # cómo llegan a su sitio los navegadores y los correos

# Correo electrónico: muy recomendado; sin él, los miembros no pueden restablecer sus propias contraseñas
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Después de editar `.env`, aplique los cambios con `docker compose up -d --no-build`. Las aplicaciones web determinan a qué API conectarse según la dirección del navegador, así que cambiar el dominio solo requiere actualizar `SITE_ADDRESS` y `PUBLIC_URL` y reiniciar; no hace falta recompilar.

:::warning
La API guarda sus claves de inicio de sesión y de cifrado en el volumen `api-keys`, no en `.env`. La clave de cifrado protege las credenciales almacenadas de la pasarela de pagos y del almacenamiento, y nada puede leerlas si se pierde. `./deploy/b1 backup` incluye las claves y su `.env`, así que trate cada copia de seguridad como un secreto.
:::

### Pasar a un dominio más adelante

Si instaló en `localhost` y después quiere publicarla: apunte el DNS a la máquina, establezca `DOMAIN`, `SITE_ADDRESS` (solo el dominio), `PUBLIC_URL` (`https://` + dominio) y `B1_BIND_ADDRESS=0.0.0.0` en `.env`, y luego ejecute `docker compose up -d --no-build`. Caddy obtiene un certificado con la primera solicitud.

## Correo, donaciones, multisitio e integraciones

Estas funciones usan las mismas variables de entorno que una instalación en Railway, configuradas en `.env` en lugar del panel de Railway:

- **[Correo electrónico / SMTP](./railway-template.md#1-email-highly-recommended)**: guías por proveedor para Resend, Brevo y Gmail
- **[Multisitio](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)**: iglesias ilimitadas por instancia. `/` sirve la iglesia cuyo identificador es `DEFAULT_CHURCH_SLUG` (la primera iglesia es `church`); apunte los dominios adicionales al equipo y asígnelos en **Settings → Domains** dentro de B1Admin
- **[Donaciones en línea](./railway-template.md#4-online-giving-stripe--paypal)**: se configuran por iglesia en la interfaz de administración
- **[Integraciones opcionales](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Las búsquedas de la Biblia no necesitan clave; el servidor las lee de la API de ChurchApps
- **[Notificaciones push](#push-notifications)**: `WEB_PUSH_*`; el instalador las deja en blanco, así que las push permanecen desactivadas hasta que las agregue

Las invitaciones y otros correos enviados por la iglesia están habilitados automáticamente en una instancia autoalojada (el servicio alojado los limita con una revisión manual para proteger su reputación de envío).

## Notificaciones push {#push-notifications}

Las notificaciones push del navegador y de la web móvil permanecen desactivadas hasta que el servidor tenga un par de claves VAPID. El instalador no lo crea. Mientras no lo agregue, la página de Notificaciones de la aplicación web móvil indica que las notificaciones push no están activadas para el sitio.

1. Genere un par de claves. Esto solo necesita Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Agregue los dos valores a `.env`. `WEB_PUSH_SUBJECT` es opcional y es la dirección de contacto que ven los servicios de push:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Aplique los cambios:

   ```bash
   docker compose up -d --no-build
   ```

4. Para confirmar, abra **Server Admin → Server Health** en B1Admin (esto requiere [acceso de administrador del servidor](#grant-server-admin-access)). Ambas claves de Web Push deben aparecer como configuradas. Después, los miembros pueden activar las notificaciones desde la aplicación web móvil.

:::warning
Mantenga las mismas claves una vez que los miembros se hayan inscrito. Si las cambia, se invalida cada suscripción existente y cada dispositivo tiene que registrarse de nuevo.
:::

## Datos, copias de seguridad y almacenamiento de archivos {#data-backups-and-file-storage}

Cuatro volúmenes de Docker con nombre guardan todo el estado:

| Volumen | Contenido |
|---------|-----------|
| `b1church_api-data` | La base de datos compartida, un archivo de base de datos por iglesia y las copias instantáneas locales |
| `b1church_api-keys` | Las claves de inicio de sesión y de cifrado generadas |
| `b1church_api-content` | Archivos subidos: fotos, documentos, imágenes del sitio web |
| `b1church_caddy-data` | Certificados TLS |

`./deploy/b1 backup` escribe una copia consistente de los primeros tres volúmenes, más `.env`, en una carpeta nueva dentro de `backups/`, con sumas de verificación. La API se detiene un momento mientras se ejecuta. Programe la ejecución con cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Copie las carpetas de copia de seguridad fuera de la máquina, y cífrelas antes. Contienen los datos de sus miembros y las claves que desbloquean las credenciales almacenadas. Las copias antiguas no se eliminan por usted, así que borre las que ya no necesite.

Los archivos subidos siempre se guardan en el volumen `api-content`, así que asegúrese de que el disco tenga espacio para sus archivos multimedia.

:::warning
Nunca ejecute `docker compose down -v` en una instalación en producción. El `-v` borra los volúmenes y todo lo que contienen.
:::

### Restaurar en una máquina nueva {#restoring-on-a-new-machine}

Copie la carpeta de despliegue y la copia de seguridad a la máquina nueva, compile o descargue la misma versión de las imágenes, y ejecute `./deploy/b1 restore backups/<timestamp>-<id>` con el mismo nombre de proyecto de Compose. Caddy solicita sus propios certificados. Luego compruebe que puede iniciar sesión, elegir su iglesia y abrir un archivo subido. Restaure solo copias de seguridad en las que confíe.

## Actualizar

```bash
./deploy/b1 upgrade
```

En orden: toma una copia de seguridad, compila o descarga las imágenes nuevas, reinicia los contenedores y espera la comprobación de salud. Si algo falla, se detiene y le indica ejecutar `./deploy/b1 rollback`, que restaura esa copia de seguridad. Cualquier cosa ingresada después de la copia se pierde al revertir.

La API actualiza sus propios archivos de base de datos. La base de datos compartida se actualiza al iniciar la API, y el archivo de cada iglesia se actualiza antes de atender a esa iglesia. No hay un comando de base de datos aparte que ejecutar.

Si compila desde el código fuente, una reversión usa las imágenes que están actualmente en la máquina. Anote qué versiones del código fuente estaba ejecutando para poder recompilarlas si necesita volver atrás.

## Si instaló la versión MySQL {#mysql-installations}

Las instalaciones hechas antes del 16 de diciembre de 2026 guardan sus datos en MySQL. La versión actual no puede leerlos, y no hay conversión automática.

- Mantenga su carpeta existente, los volúmenes de Docker y las copias de seguridad tal como están. No reemplace `docker-compose.yml` ni la carpeta `deploy` por los archivos actuales.
- Si lo hace, el nuevo comando `b1` se detiene con "Legacy MySQL installation detected" y no cambia nada.
- Para probar la versión SQLite, instálela en otro equipo como un servidor nuevo y vacío.

## Compilar desde el código fuente local {#building-from-source}

Para compilar desde sus propias copias de trabajo en lugar de GitHub, clone B1Admin, Api y B1App en la misma carpeta y ejecute esto desde la carpeta de B1Admin:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Luego agregue `API_CONTEXT` y `B1APP_CONTEXT` al `.env` generado para que las actualizaciones posteriores usen las mismas carpetas. Cada uno también puede ser una referencia de git. Para ejecutar solo la API, consulte [Ejecute la API en su propio servidor](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Solución de problemas

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| El contenedor `api` se reinicia en bucle | Falla en una actualización de la base de datos, archivos de clave que faltan o ajustes de base de datos antiguos en el entorno | `./deploy/b1 logs api` muestra la causa. Conserve los archivos originales y sus copias de seguridad antes de cambiar algo |
| `api` registra "does not match the persistent key" | Se agregó `JWT_SECRET` o `ENCRYPTION_KEY` al entorno con un valor diferente | Elimine el ajuste; la API usa las claves que generó |
| El navegador muestra una advertencia de certificado | El DNS aún no apunta aquí, o los puertos 80/443 están bloqueados | Corrija el DNS o el firewall; Caddy reintenta por su cuenta |
| `/` muestra un panel en lugar del sitio web | Todavía no hay iglesia, o `DEFAULT_CHURCH_SLUG` no coincide | Cree la iglesia, o establezca el identificador en **Settings → Church** |
| "Revise su correo", pero no llega ningún correo | `MAIL_SYSTEM=SMTP` con credenciales incorrectas | Corrija las credenciales, o quite `MAIL_SYSTEM` para desactivar el correo |
| La aplicación web móvil dice que las notificaciones push no están activadas | No hay claves VAPID en el servidor | Agréguelas como se describe en [Notificaciones push](#push-notifications) |
| El chat o las funciones en vivo no responden | Un proxy adicional bloquea el websocket | El socket está en `/api/` sobre el mismo puerto; permita las cabeceras `Upgrade` |
| `install` se niega: "Existing SQLite data" | Una instalación anterior dejó su volumen de datos | Vuelva a poner el `.env` correspondiente y use `./deploy/b1 upgrade`, o elija un nuevo nombre de proyecto |
| `b1` se niega: "Legacy MySQL installation detected" | La carpeta o el proyecto pertenece a una instalación de MySQL | Consulte [Si instaló la versión MySQL](#mysql-installations) |
| La lectura o búsqueda de la Biblia falla | El servidor no puede acceder a `api.churchapps.org` | Permita HTTPS saliente |

¿Sigue atascado? Abra un issue en [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) con la salida de `./deploy/b1 logs`.

## Artículos relacionados

- **[Autoalojamiento en Railway](./railway-template.md)** — las guías compartidas de correo electrónico, dominio, varios sitios y donaciones
- **[Configuración inicial](../../getting-started/initial-setup.md)**: primeros pasos después de crear su iglesia
- **[Configuración local de la API](../api/local-setup.md)**: ejecute el stack directamente para desarrollo
