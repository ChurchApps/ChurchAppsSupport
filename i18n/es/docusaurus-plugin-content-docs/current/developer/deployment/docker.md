---
title: "Autoalojamiento con Docker"
description: "Instale y administre B1Admin, el portal de miembros y la API en su propio servidor Linux."
---

# Autoalojamiento con Docker

Ejecute B1Admin, el portal de miembros y la API en un equipo Linux que usted administre, como un servidor doméstico, un servidor de oficina o un VPS. El instalador configura Docker, las aplicaciones, HTTPS automático y copias de seguridad nocturnas. La pila usa SQLite y no necesita un servidor de base de datos separado.

## Instalación {#install}

La instalación sencilla es compatible con **Omarchy** y **Ubuntu 24.04**. Abra una terminal en el servidor y ejecute:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

El instalador detecta el sistema operativo e instala Docker y los servicios de ChurchApps. En cualquier otro sistema Linux, si lo ejecuta con `sudo`, se detiene con el mensaje **Automatic setup supports Omarchy and Ubuntu.** En esos sistemas, instale usted mismo Docker Engine con Compose v2.24.4 o posterior y siga los pasos manuales de la [guía de B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Coloca la instalación en `/opt/b1church`. Los puertos 80 y 443 están abiertos en todas las interfaces IPv4 de forma predeterminada. Use su cortafuegos para controlar qué dispositivos pueden llegar al servidor.

Cuando termine la instalación, se imprime un enlace de configuración privado. Abra ese enlace en un navegador del mismo equipo donde ejecutó el instalador y regístrese en un plazo de 30 minutos. La primera cuenta creada a través de este enlace se convierte en el administrador del servidor. Mantenga el enlace completo en privado, incluido todo lo que aparece después de `#`. Si el enlace vence antes del registro, ejecute `sudo b1 setup-link` en el servidor para crear otro.

Puede registrarse con una dirección de correo como `alex@gmail.com` sin configurar un servidor de correo. La dirección se usa como nombre de inicio de sesión. Sin correo saliente, no están disponibles los correos para restablecer la contraseña, las invitaciones ni la verificación de direcciones. Las alertas dentro de la aplicación siguen funcionando. Configure su propio servicio SMTP más adelante si necesita envío de correo.

El instalador necesita acceso saliente a Internet para descargar la versión y las imágenes de Docker. La lectura y la búsqueda de la Biblia usan la API de ChurchApps. No se requiere una clave de API ni una cuenta para instalar.

### Conceder acceso de administrador del servidor {#grant-server-admin-access}

Si se registró a través de la página de registro normal, crear una iglesia no le da acceso al servidor. Para conceder acceso completo a todas las iglesias, confirme el ID de la cuenta y la dirección de inicio de sesión en la página de Perfil del administrador previsto. Reemplace los dos marcadores de posición en el comando siguiente y pida al administrador que vuelva a iniciar sesión.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Usar un dominio {#use-a-domain}

Puede empezar a usar el servidor en su red local. Para acceder desde Internet, asígnele una dirección IP pública estable, cree un registro DNS **A**, como `church.example.org`, que apunte a esa dirección, y permita los puertos TCP 80 y 443 en su router y cortafuegos. Agregue un registro AAAA solo si IPv6 está configurado y es accesible. El servicio Caddy incluido obtiene y renueva automáticamente los certificados HTTPS cuando el DNS apunta al servidor y los puertos son accesibles.

**Para una instalación nueva**, reemplace el dominio de ejemplo y use este comando en lugar del comando de instalación básico.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Para una instalación existente**, edite las siguientes entradas en `/opt/b1church/.env`. Mantenga el archivo en privado porque contiene secretos.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Ejecute `sudo docker compose up -d --no-build` desde `/opt/b1church` para aplicar los cambios. Compruebe el certificado e inicie sesión en `https://church.example.org/admin/` desde otro dispositivo.

## Notificaciones push {#push-notifications}

Para habilitar las notificaciones push web, genere un par de claves VAPID en el servidor.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Guarde ambas claves en la configuración de Web Push y mantenga la clave privada en secreto. Los clientes deben usar la clave pública correspondiente. Otras integraciones, como SMTP, Pexels, YouTube, Vimeo y reCAPTCHA, son opcionales. Use HTTPS o localhost al ingresar credenciales.

## Datos, copias de seguridad y almacenamiento de archivos {#data-backups-and-file-storage}

La instalación guarda los datos de la aplicación, los archivos subidos, los secretos y las copias de seguridad en volúmenes de Docker y en el directorio privado de instalación. El comando `sudo b1 backup` crea una instantánea con sumas de verificación que contiene las bases de datos, los archivos, las claves y la configuración. Mantenga una copia cifrada fuera del servidor. Consulte la [guía de B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) para las instrucciones de copia de seguridad y restauración.

## Administrar el servidor {#manage-the-server}

En su propio sitio de B1Admin, abra **Server Admin → Host management** para revisar el estado, configurar integraciones, programar o realizar copias de seguridad, restaurar una instantánea, actualizar o revertir. Si Admin se desconecta durante el mantenimiento, vuelva a conectarse y revise el estado antes de reintentar. Restaurar o revertir descarta los cambios realizados después de la instantánea.

También puede ejecutar estos comandos en una terminal del servidor.

| Tarea | Comando |
| --- | --- |
| Verificar el estado, el espacio en disco y las copias de seguridad | `sudo b1 doctor` |
| Verificar la versión y los servicios en ejecución | `sudo b1 status` |
| Actualizar a la versión estable actual | `sudo b1 update` |
| Reiniciar los servicios | `sudo b1 restart` |
| Restablecer una contraseña localmente | `sudo b1 reset-password` |
| Crear un enlace de configuración nuevo antes de que alguien se registre | `sudo b1 setup-link` |
| Crear una copia de seguridad | `sudo b1 backup` |
| Revertir a la instantánea más reciente | `sudo b1 rollback` |
| Restaurar una copia de seguridad | `sudo b1 restore` |
| Desinstalar ChurchApps y conservar sus datos | `sudo b1 uninstall` |

Una actualización realiza primero una copia de seguridad. Por defecto, las copias nocturnas se ejecutan a las 3 a. m. según la hora del servidor. Revise su estado con `sudo b1 doctor`. Para una segunda copia, monte una unidad cifrada y cree un directorio privado propiedad de root con permisos `700`. Ejecute `sudo b1 backup-target /mnt/backup/churchapps` con la ruta de su directorio y luego `sudo b1 backup`. El destino proporciona el cifrado.

Uninstall pregunta `Continue with uninstall? [y/N]`. Presione Enter para cancelar, o escriba `y` o `yes` para continuar. Detiene ChurchApps y elimina sus contenedores y servicios del sistema. Sus datos, archivos subidos, configuración y copias de seguridad se conservan.

### Restaurar en un servidor nuevo {#restore-on-a-new-server}

Monte una copia de seguridad de confianza en un servidor nuevo con almacenamiento Docker vacío. Reemplace la ruta de ejemplo por el directorio de la instantánea. Use solo copias de seguridad de confianza, porque incluyen archivos ejecutables y credenciales.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Vuelva a aplicar cualquier programación personalizada de copias de seguridad o destino externo. Revise el inicio de sesión y los archivos subidos antes de mover el tráfico al servidor nuevo.

## Instalaciones existentes {#mysql-installations}

**Las instalaciones de MySQL** requieren una migración separada. El instalador actual no convierte bases de datos MySQL. Mantenga intactos la implementación anterior, los volúmenes y las copias de seguridad.

Para una **instalación estándar anterior de SQLite** en `/opt/b1church`, haga una copia de seguridad independiente antes de migrar. Las superposiciones personalizadas de Compose requieren un plan aparte.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Sitios opcionales de registro de entrada y de transferencia {#optional-clients}

Una compilación desde el código fuente también puede ejecutar el quiosco web B1Checkin y la herramienta de importación y exportación B1Transfer como sus propios sitios en el mismo servidor. Agregue `--checkin`, `--transfer` o ambos al comando de instalación. Estas opciones cambian la instalación a una compilación desde el código fuente, que necesita más tiempo y memoria (el instalador advierte más abajo sobre menos de 6 GB de RAM) y no se puede combinar con `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Opción | Dirección local | Con `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Cree registros DNS para cada subdominio que habilite, apuntando al mismo servidor. El instalador muestra la dirección de cada sitio al terminar. En B1Admin, **Settings** muestra después los enlaces **Import/Export** y **B1Checkin** a los sitios habilitados. Cada sitio tiene su propio inicio de sesión; los enlaces no transportan su sesión de B1Admin. Todos los datos permanecen en los volúmenes de API existentes. Para agregar los sitios a una instalación existente, consulte las [instrucciones de clientes opcionales](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer también se puede compilar y alojar por separado con cualquier API de ChurchApps. Consulte [Hospede B1Transfer usted mismo](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

La app B1 Church Checkin de las tiendas de aplicaciones también puede usar su servidor, sin una compilación aparte. Introduzca su dirección de API, por ejemplo `https://church.example.org/api`, en la tableta. Consulte [Uso de su propio servidor B1](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Los informes de fallos de la app siguen yendo a ChurchApps, y las actualizaciones siguen llegando desde las tiendas de aplicaciones y ChurchApps, así que use el sitio `--checkin` o su propia compilación si una estación debe comunicarse solo con su red.

## API de Lessons.church {#lessons-api}

El instalador no incluye Lessons.church. Para ejecutar su propia LessonsApi, compile su imagen de Docker desde el [repositorio de LessonsApi](https://github.com/ChurchApps/LessonsApi) y asígnele los mismos archivos de clave `jwt` y `encryption` que usa su API de ChurchApps, para que los inicios de sesión funcionen en ambas. Almacena su base de datos SQLite y los archivos subidos en un único volumen persistente `/data`; crea una base de datos vacía en el primer inicio y la actualiza en los inicios posteriores. Ejecute un contenedor por base de datos, deténgalo antes de copiar el volumen para una copia de seguridad, y configure `CONTENT_ROOT` con la dirección HTTPS pública de su ruta `/content` cuando esté detrás de un proxy inverso. La imagen no incluye datos de currículo ni de las Escrituras; suba archivos de video listos para reproducirse. Consulte el README del repositorio para ver los comandos.

## Compilar desde el código fuente local {#building-from-source}

Para compilaciones de desarrollo, consulte la [guía del operador de B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) y las [instrucciones de clientes opcionales](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Registre las revisiones del código fuente que compile para poder volver a crear las imágenes durante la recuperación.

## Solución de problemas

- Si el instalador informa de que los puertos están ocupados, use `sudo ss -ltnp` para identificar el servicio que usa los puertos 80 o 443.
- Si HTTPS no se inicia, confirme que el registro DNS apunta al servidor y que los puertos TCP 80 y 443 pueden llegar a él. Revise los registros con `sudo b1 logs caddy`.
- Revise el estado de los servicios y de las copias de seguridad con `sudo b1 doctor`, y vea los registros recientes con `sudo b1 logs`.
- Si una actualización falla, revise `sudo b1 status`. Restaure la instantánea más reciente con `sudo b1 rollback` si es necesario.
