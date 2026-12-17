---
title: "Auto-hébergement avec Docker"
description: "Installez une instance privée de B1 Admin, du portail des membres et de l'API sur votre propre machine avec Docker et un stockage SQLite intégré, puis mettez-la à jour et sauvegardez-la avec la commande b1."
---

# Auto-hébergement avec Docker

<div class="article-intro">

Faites tourner votre propre instance privée de B1 Admin, du portail des membres et du site web B1, ainsi que de l'API, sur n'importe quelle machine dotée de Docker — un serveur domestique, un petit VPS ou un serveur sur place. Une seule commande l'installe, une seule commande la met à niveau, et chaque mise à niveau commence par une sauvegarde. Les données sont stockées dans des fichiers SQLite, il n'y a donc aucun serveur de base de données à faire tourner. L'auto-hébergement est en bêta.

</div>

## Démarrage rapide

<div class="prereqs">
<h4>Ce dont vous avez besoin</h4>

- Une machine Linux (ou macOS / Windows avec WSL ou Git Bash — l'utilitaire `b1` est un script bash) avec [Docker Engine](https://docs.docker.com/engine/install/) et Compose v2.24.4 ou plus récent (inclus dans Docker Desktop)
- Environ 2 Go de RAM et 5 Go d'espace disque pour l'exécuter, et davantage de l'un comme de l'autre pendant la compilation des images
- Accès HTTPS sortant. La lecture et la recherche bibliques utilisent l'API ChurchApps
- Pour un site public : un nom de domaine pointant vers la machine, avec les ports 80 et 443 accessibles

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Omettez `--domain` pour fonctionner sur `http://localhost`. Le programme d'installation crée un dossier `b1church`, écrit un `.env`, compile les images de l'API, de B1 Admin et de B1App à partir des sources sur GitHub, et attend que l'API signale qu'elle est en bon état. Lancez-le depuis un répertoire qui ne contient pas déjà de dossier `b1church`. L'API crée ses fichiers de base de données et ses clés privées au premier démarrage.

Une fois qu'une version SQLite correspondante est publiée, vous pouvez installer des images précompilées au lieu de les compiler en ajoutant `--version X.Y.Z`. Les anciennes images `stable` appartiennent à la version MySQL précédente et ne fonctionnent pas avec ce programme d'installation.

Une fois terminé :

1. Ouvrez **https://church.example.org/admin** (ou http://localhost/admin) et cliquez sur **S'inscrire**.
2. Suivez les invites de l'application pour créer votre première église. Vous en êtes le propriétaire. Son site web et son portail des membres sont en ligne à **https://church.example.org/** dès qu'elle existe.
3. Si vous avez besoin des outils **Administration du serveur**, [accordez-vous l'accès serveur](#grant-server-admin-access).

:::warning
Tant que vous n'avez pas configuré le [courriel](#configuration), toute personne pouvant atteindre le site peut s'inscrire avec n'importe quelle adresse, car le serveur ne peut pas envoyer de message pour la vérifier. Gardez un nouveau serveur derrière un pare-feu le temps de configurer la messagerie et les accès.
:::

Tout fonctionne derrière un seul domaine :

| Chemin | Service |
|------|---------|
| `/` | B1App — site web de l'église et portail des membres |
| `/admin` | B1Admin — tableau de bord du personnel |
| `/api` | API, fichiers téléversés et websocket des mises à jour en direct |

HTTPS est automatique : le proxy [Caddy](https://caddyserver.com/) inclus obtient et renouvelle un certificat Let's Encrypt pour le domaine indiqué dans `.env`. Seuls les ports 80 et 443 sont exposés. Une installation sur `localhost` n'accepte les connexions que depuis la même machine.

### Accorder l'accès d'administrateur du serveur {#grant-server-admin-access}

L'inscription ne fait jamais de quelqu'un un administrateur du serveur, pas même le premier compte. Accordez-le depuis la machine qui exécute Docker, en utilisant l'identifiant utilisateur et l'adresse courriel de la personne. Listez d'abord les comptes pour trouver l'identifiant, et confirmez directement avec la personne que le compte lui appartient :

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Accordez ensuite l'accès :

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Demandez-lui de se déconnecter puis de se reconnecter. La page **Administration du serveur** apparaît alors pour elle.

## La commande `b1`

Le programme d'installation laisse un script `deploy/b1` à côté de `docker-compose.yml`. C'est la seule chose dont vous avez besoin au quotidien :

| Commande | Ce qu'elle fait |
|---------|--------------|
| `./deploy/b1 upgrade` | Prend une sauvegarde, compile la dernière source (ou télécharge la version configurée), redémarre et vérifie que l'API est en bon état |
| `./deploy/b1 upgrade X.Y.Z` | Identique, pour une version publiée précise. Non valable pour les installations compilées à partir des sources |
| `./deploy/b1 backup` | Enregistre les bases de données, les fichiers téléversés, les clés et `.env` dans `backups/<timestamp>-<id>/`. L'API s'arrête brièvement |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Remplace toutes les données, fichiers, clés et paramètres actuels par une sauvegarde |
| `./deploy/b1 rollback` | Restaure la sauvegarde la plus récente, y compris la version sur laquelle elle a été prise |
| `./deploy/b1 status` | Version installée et état de santé des conteneurs |
| `./deploy/b1 logs api` | Suit les journaux d'un service |

Les versions publiées forment un seul ensemble versionné, de sorte que les trois images correspondent toujours. Les notes de version se trouvent sous [Versions de B1Admin](https://github.com/ChurchApps/B1Admin/releases).

## Configuration

Tous les paramètres se trouvent dans `.env`, à côté de `docker-compose.yml`. Le programme d'installation remplit les paramètres obligatoires :

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # ce que Caddy sert ; http://localhost pour une installation locale
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # comment les navigateurs et les courriels atteignent le site

# Courriel — fortement recommandé ; sans lui, les membres ne peuvent pas réinitialiser leur mot de passe
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Après avoir modifié `.env`, appliquez-le avec `docker compose up -d --no-build`. Les applications web déterminent quelle API interroger à partir de l'adresse dans le navigateur ; changer de domaine ne demande donc que la mise à jour de `SITE_ADDRESS` et de `PUBLIC_URL`, puis un redémarrage — aucune recompilation.

:::warning
L'API conserve ses clés de connexion et de chiffrement sur le volume `api-keys`, et non dans `.env`. La clé de chiffrement protège les identifiants enregistrés de passerelle de paiement et de stockage, et personne ne peut les lire si elle est perdue. `./deploy/b1 backup` inclut les clés et votre `.env` ; traitez donc chaque sauvegarde comme un secret.
:::

### Passer plus tard à un domaine

Si vous avez installé l'instance sur `localhost` et voulez la rendre publique ensuite : pointez le DNS vers la machine, définissez `DOMAIN`, `SITE_ADDRESS` (le domaine nu), `PUBLIC_URL` (`https://` + domaine) et `B1_BIND_ADDRESS=0.0.0.0` dans `.env`, puis lancez `docker compose up -d --no-build`. Caddy obtient un certificat à la première requête.

## Courriel, dons, multi-sites et intégrations

Ces éléments utilisent les mêmes variables d'environnement qu'une installation Railway, définies dans `.env` au lieu du tableau de bord Railway :

- **[Courriel / SMTP](./railway-template.md#1-email-highly-recommended)** — guides des fournisseurs Resend, Brevo et Gmail
- **[Multi-site](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — un nombre illimité d'églises par instance. `/` sert l'église dont le slug est `DEFAULT_CHURCH_SLUG` (la première église est `church`) ; pointez les domaines supplémentaires vers la machine et associez-les sous **Paramètres → Domaines** dans B1Admin
- **[Dons en ligne](./railway-template.md#4-online-giving-stripe--paypal)** — configurés par église dans l'interface d'administration
- **[Intégrations facultatives](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. Les recherches bibliques ne nécessitent aucune clé ; le serveur les lit depuis l'API ChurchApps
- **[Notifications push](#push-notifications)** — `WEB_PUSH_*` ; le programme d'installation les laisse vides, donc le push est désactivé jusqu'à ce que vous les ajoutiez

Les invitations et les autres courriels envoyés par l'église sont activés automatiquement sur une instance auto-hébergée (le service hébergé les soumet à un examen manuel pour protéger la réputation de son expéditeur).

## Notifications push {#push-notifications}

Les notifications push web (navigateur et mobile) restent désactivées tant que le serveur ne dispose pas d'une paire de clés VAPID. Le programme d'installation n'en crée pas. Tant que vous ne les ajoutez pas, la page Notifications de l'application web mobile indique que le push n'est pas activé pour le site.

1. Générez une paire de clés. Cela ne nécessite que Docker :

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Ajoutez les deux valeurs dans `.env`. `WEB_PUSH_SUBJECT` est facultatif et correspond à l'adresse de contact que voient les services de push :

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Appliquez-les :

   ```bash
   docker compose up -d --no-build
   ```

4. Pour vérifier, ouvrez **Administration du serveur → Santé du serveur** dans B1Admin (cela nécessite [l'accès administrateur du serveur](#grant-server-admin-access)). Les deux clés Web Push doivent apparaître comme configurées. Les membres peuvent alors activer les notifications depuis l'application web mobile.

:::warning
Gardez les mêmes clés une fois que les membres se sont inscrits. Les modifier invalide tous les abonnements existants, et chaque appareil doit s'enregistrer à nouveau.
:::

## Données, sauvegardes et stockage des fichiers {#data-backups-and-file-storage}

Quatre volumes Docker nommés contiennent tout l'état :

| Volume | Contenu |
|--------|----------|
| `b1church_api-data` | La base de données partagée, un fichier de base de données par église, et les instantanés locaux |
| `b1church_api-keys` | Clés de connexion et de chiffrement générées |
| `b1church_api-content` | Fichiers téléversés — photos, documents, images du site web |
| `b1church_caddy-data` | Certificats TLS |

`./deploy/b1 backup` écrit une copie cohérente des trois premiers ainsi que de `.env` dans un nouveau dossier sous `backups/`, avec des sommes de contrôle. L'API s'arrête un moment pendant l'opération. Planifiez-la avec cron :

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Copiez les dossiers de sauvegarde hors de la machine, et chiffrez-les d'abord. Ils contiennent les données de vos membres et les clés qui déverrouillent les identifiants enregistrés. Les anciennes sauvegardes ne sont pas supprimées automatiquement ; supprimez celles dont vous n'avez plus besoin.

Les fichiers téléversés sont toujours stockés sur le volume `api-content` ; assurez-vous donc que le disque a assez de place pour vos médias.

:::warning
Ne lancez jamais `docker compose down -v` sur une installation en service. L'option `-v` supprime les volumes et tout ce qu'ils contiennent.
:::

### Restauration sur une nouvelle machine {#restoring-on-a-new-machine}

Copiez le dossier de déploiement et la sauvegarde sur la nouvelle machine, compilez ou téléchargez la même version des images, et exécutez `./deploy/b1 restore backups/<timestamp>-<id>` avec le même nom de projet Compose. Caddy demande ses propres certificats. Vérifiez ensuite que vous pouvez vous connecter, choisir votre église et ouvrir un fichier téléversé. Ne restaurez que des sauvegardes de confiance.

## Mise à jour

```bash
./deploy/b1 upgrade
```

Dans l'ordre : prend une sauvegarde, compile ou télécharge les nouvelles images, redémarre les conteneurs et attend le contrôle de santé. En cas d'échec, il s'arrête et vous indique d'exécuter `./deploy/b1 rollback`, qui restaure cette sauvegarde. Tout ce qui a été saisi après la sauvegarde est perdu lors d'un retour en arrière.

L'API met à niveau ses propres fichiers de base de données. La base partagée est mise à niveau au démarrage de l'API, et le fichier de chaque église est mis à niveau avant que cette église ne soit servie. Il n'y a aucune commande de base de données distincte à exécuter.

Si vous compilez à partir des sources, un retour en arrière utilise les images actuellement présentes sur la machine. Notez les versions des sources que vous utilisiez afin de pouvoir les recompiler si vous devez revenir en arrière.

## Si vous avez installé la version MySQL {#mysql-installations}

Les installations effectuées avant le 16 décembre 2026 conservent leurs données dans MySQL. La version actuelle ne peut pas les lire, et il n'existe aucune conversion automatique.

- Conservez votre dossier existant, vos volumes Docker et vos sauvegardes tels quels. Ne remplacez pas `docker-compose.yml` ni le dossier `deploy` par les fichiers actuels.
- Si vous le faites, la nouvelle commande `b1` s'arrête avec « Legacy MySQL installation detected » et ne modifie rien.
- Pour essayer la version SQLite, installez-la sur une autre machine, en tant que nouveau serveur vide.

## Compiler à partir du code source local {#building-from-source}

Pour compiler à partir de vos propres copies de travail au lieu de GitHub, clonez B1Admin, Api et B1App côte à côte, puis exécutez ceci depuis le dossier B1Admin :

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Ajoutez ensuite `API_CONTEXT` et `B1APP_CONTEXT` au `.env` généré afin que les mises à niveau ultérieures utilisent les mêmes dossiers. Chacun peut aussi être une référence git. Pour ne lancer que l'API, voir [Exécuter l'API sur votre propre serveur](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Dépannage

| Symptôme | Cause probable | Correction |
|---------|--------------|-----------|
| Le conteneur `api` redémarre en boucle | Échec d'une mise à niveau de la base de données, fichiers de clés manquants, ou anciens paramètres de base de données dans l'environnement | `./deploy/b1 logs api` indique la cause. Conservez les fichiers d'origine et vos sauvegardes avant de modifier quoi que ce soit |
| `api` journalise « does not match the persistent key » | `JWT_SECRET` ou `ENCRYPTION_KEY` a été ajouté à l'environnement avec une valeur différente | supprimez ce paramètre ; l'API utilise les clés qu'elle a générées |
| Le navigateur affiche un avertissement de certificat | Le DNS ne pointe pas encore ici, ou les ports 80/443 sont bloqués | Corrigez le DNS ou le pare-feu ; Caddy réessaie automatiquement |
| `/` affiche un tableau de bord au lieu du site web | Aucune église encore, ou `DEFAULT_CHURCH_SLUG` ne correspond pas | Créez l'église, ou définissez le slug dans **Paramètres → Église** |
| « Vérifiez votre courriel » mais aucun courriel n'arrive | `MAIL_SYSTEM=SMTP` avec de mauvais identifiants | Corrigez les identifiants, ou retirez `MAIL_SYSTEM` pour désactiver le courriel |
| L'application web mobile indique que les notifications push ne sont pas activées | Aucune clé VAPID sur le serveur | Ajoutez-les comme décrit dans [Notifications push](#push-notifications) |
| Clavardage / fonctions en direct silencieuses | Websocket bloqué par un autre proxy placé devant | Le socket est sur `/api/` sur le même port ; autorisez les en-têtes `Upgrade` |
| `install` refuse : « Existing SQLite data » | une installation antérieure a laissé son volume de données | remettez le `.env` correspondant et utilisez `./deploy/b1 upgrade`, ou choisissez un nouveau nom de projet |
| `b1` refuse : « Legacy MySQL installation detected » | le dossier ou le projet appartient à une installation MySQL | voir [Si vous avez installé la version MySQL](#mysql-installations) |
| La lecture ou la recherche biblique échoue | le serveur ne peut pas joindre `api.churchapps.org` | autorisez le HTTPS sortant |

Vous êtes toujours bloqué ? Ouvrez un ticket sur [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) avec la sortie de `./deploy/b1 logs`.

## Articles connexes

- **[Auto-hébergement sur Railway](./railway-template.md)** — les guides partagés sur la messagerie, le domaine, les multisites et les dons
- **[Configuration initiale](../../getting-started/initial-setup.md)** — premières étapes après la création de votre église
- **[Configuration locale de l'API](../api/local-setup.md)** — faire tourner la pile directement pour le développement
