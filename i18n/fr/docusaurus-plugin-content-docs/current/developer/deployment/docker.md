---
title: "Auto-hébergement avec Docker"
description: "Installez et gérez B1Admin, le portail des membres et l'API sur votre propre serveur Linux."
---

# Auto-hébergement avec Docker

Exécutez B1Admin, le portail des membres et l'API sur un ordinateur Linux que vous administrez, comme un serveur domestique, un serveur de bureau ou un VPS. L'installateur configure Docker, les applications, le HTTPS automatique et les sauvegardes nocturnes. La pile utilise SQLite et n'a pas besoin de serveur de base de données distinct.

## Installation {#install}

Le chemin d'installation simple prend en charge **Omarchy** et **Ubuntu 24.04**. Ouvrez un terminal sur le serveur et exécutez :

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

L'installateur détecte le système d'exploitation et installe Docker ainsi que les services ChurchApps. Sur tout autre système Linux, son exécution avec `sudo` s'arrête sur **Automatic setup supports Omarchy and Ubuntu.** Sur ces autres systèmes, installez vous-même Docker Engine avec Compose v2.24.4 ou plus récent et suivez les étapes manuelles du [guide B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Il place l'installation dans `/opt/b1church`. Les ports 80 et 443 sont ouverts sur toutes les interfaces IPv4 par défaut. Utilisez votre pare-feu pour contrôler les appareils qui peuvent atteindre le serveur.

Une fois l'installation terminée, elle affiche un lien de configuration privé. Ouvrez ce lien dans un navigateur sur le même ordinateur que celui où vous avez lancé l'installateur, puis inscrivez-vous dans les 30 minutes. Le premier compte créé via ce lien devient l'administrateur du serveur. Gardez le lien complet privé, y compris tout ce qui suit `#`. Si le lien expire avant l'inscription, exécutez `sudo b1 setup-link` sur le serveur pour en créer un autre.

Vous pouvez vous inscrire avec une adresse courriel telle que `alex@gmail.com` sans configurer de serveur de messagerie. Cette adresse sert de nom de connexion. Sans courriel sortant, les courriels de réinitialisation de mot de passe, les invitations et la vérification d'adresse ne sont pas disponibles. Les alertes dans l'application fonctionnent toujours. Configurez plus tard votre propre service SMTP si vous avez besoin de l'envoi de courriels.

L'installateur a besoin d'un accès Internet sortant pour télécharger la version et les images Docker. La lecture et la recherche bibliques utilisent l'API ChurchApps. Une clé API ou un compte n'est pas requis pour l'installation.

### Accorder l'accès d'administrateur du serveur {#grant-server-admin-access}

Si vous vous êtes inscrit via la page d'inscription ordinaire, créer une église ne vous donne pas l'accès serveur. Pour accorder un accès complet à toutes les églises, confirmez l'identifiant du compte et l'adresse de connexion sur la page Profil de l'administrateur prévu. Remplacez les deux espaces réservés dans la commande ci-dessous, puis demandez-lui de se reconnecter.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Utiliser un domaine {#use-a-domain}

Vous pouvez commencer à utiliser le serveur sur votre réseau local. Pour un accès depuis Internet, attribuez-lui une adresse IP publique stable, créez un enregistrement DNS **A** tel que `church.example.org` pointant vers cette adresse, et autorisez les ports TCP 80 et 443 sur votre routeur et votre pare-feu. Ajoutez un enregistrement AAAA seulement si IPv6 est configuré et accessible. Le service Caddy inclus obtient et renouvelle automatiquement les certificats HTTPS une fois que le DNS pointe vers le serveur et que les ports sont accessibles.

**Pour une nouvelle installation**, remplacez le domaine d'exemple et utilisez cette commande au lieu de la commande d'installation de base.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Pour une installation existante**, modifiez les entrées suivantes dans `/opt/b1church/.env`. Gardez ce fichier privé, car il contient des secrets.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Exécutez `sudo docker compose up -d --no-build` depuis `/opt/b1church` pour appliquer les modifications. Vérifiez le certificat et connectez-vous à `https://church.example.org/admin/` depuis un autre appareil.

## Notifications push {#push-notifications}

Pour activer le push web, générez une paire de clés VAPID sur le serveur.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Enregistrez les deux clés dans les paramètres Web Push et gardez la clé privée secrète. Les clients doivent utiliser la clé publique correspondante. Les autres intégrations, comme SMTP, Pexels, YouTube, Vimeo et reCAPTCHA, sont facultatives. Utilisez HTTPS ou localhost pour saisir des identifiants.

## Données, sauvegardes et stockage des fichiers {#data-backups-and-file-storage}

L'installation conserve les données de l'application, les fichiers téléversés, les secrets et les sauvegardes dans des volumes Docker et dans le répertoire d'installation privé. La commande `sudo b1 backup` crée un instantané avec sommes de contrôle contenant les bases de données, les fichiers, les clés et les paramètres. Conservez une copie chiffrée à l'extérieur du serveur. Consultez le [guide B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) pour les instructions de sauvegarde et de restauration.

## Gérer le serveur {#manage-the-server}

Dans votre propre site B1Admin, ouvrez **Administration du serveur → Gestion de l'hôte** pour vérifier l'état, configurer les intégrations, planifier ou effectuer des sauvegardes, restaurer un instantané, mettre à niveau ou revenir en arrière. Si Admin se déconnecte pendant une opération de maintenance, reconnectez-vous et vérifiez l'état avant de réessayer. La restauration ou le retour en arrière supprime les modifications effectuées après l'instantané.

Vous pouvez aussi exécuter ces commandes dans un terminal sur le serveur.

| Tâche | Commande |
| --- | --- |
| Vérifier l'état de santé, l'espace disque et les sauvegardes | `sudo b1 doctor` |
| Vérifier la version et les services en cours d'exécution | `sudo b1 status` |
| Mettre à niveau vers la version stable actuelle | `sudo b1 update` |
| Redémarrer les services | `sudo b1 restart` |
| Réinitialiser un mot de passe localement | `sudo b1 reset-password` |
| Créer un nouveau lien de configuration avant que quiconque s'inscrive | `sudo b1 setup-link` |
| Créer une sauvegarde | `sudo b1 backup` |
| Revenir à l'instantané le plus récent | `sudo b1 rollback` |
| Restaurer une sauvegarde | `sudo b1 restore` |
| Désinstaller ChurchApps et conserver vos données | `sudo b1 uninstall` |

Une mise à niveau commence par une sauvegarde. Les sauvegardes nocturnes s'exécutent à 3 h, heure du serveur, par défaut. Vérifiez leur état avec `sudo b1 doctor`. Pour une deuxième copie, montez un disque chiffré et créez un répertoire privé appartenant à root, avec les permissions `700`. Exécutez `sudo b1 backup-target /mnt/backup/churchapps` en utilisant le chemin de votre répertoire, puis `sudo b1 backup`. La destination assure le chiffrement.

La désinstallation demande `Continue with uninstall? [y/N]`. Appuyez sur Entrée pour annuler, ou tapez `y` ou `yes` pour continuer. Elle arrête ChurchApps et supprime ses conteneurs et services système. Vos données, fichiers téléversés, paramètres et sauvegardes sont conservés.

### Restaurer sur un nouveau serveur {#restore-on-a-new-server}

Montez une sauvegarde de confiance sur un nouveau serveur avec un stockage Docker vide. Remplacez le chemin d'exemple par le répertoire de l'instantané. Utilisez uniquement des sauvegardes de confiance, car elles incluent des fichiers exécutables et des identifiants.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Réappliquez toute planification de sauvegarde personnalisée ou toute destination externe. Vérifiez la connexion et les fichiers téléversés avant de transférer le trafic vers le nouveau serveur.

## Installations existantes {#mysql-installations}

**Les installations MySQL** nécessitent une migration distincte. L'installateur actuel ne convertit pas les bases MySQL. Conservez intacts l'ancien déploiement, les volumes et les sauvegardes.

Pour une **installation SQLite standard antérieure** dans `/opt/b1church`, effectuez une sauvegarde indépendante avant de migrer. Les superpositions Compose personnalisées nécessitent un plan distinct.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Sites facultatifs d'enregistrement et de transfert {#optional-clients}

Une compilation à partir des sources peut aussi exécuter le kiosque web B1Checkin et l'outil d'importation et d'exportation B1Transfer comme sites distincts sur le même serveur. Ajoutez `--checkin`, `--transfer`, ou les deux à la commande d'installation. Ces options font passer l'installation à une compilation à partir des sources, qui demande davantage de temps et de mémoire (l'installateur avertit ci-dessous à partir d'environ 6 Go de RAM) et ne peut pas être combinée avec `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Option | Adresse locale | Avec `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Créez des enregistrements DNS pour chaque sous-domaine que vous activez, pointant vers le même serveur. L'installateur affiche l'adresse de chaque site à la fin. Dans B1Admin, **Paramètres** affiche ensuite les liens **Import/Export** et **B1Checkin** vers les sites activés. Chaque site a sa propre connexion ; les liens ne transportent pas votre session B1Admin. Toutes les données restent dans les volumes API existants. Pour ajouter les sites à une installation existante, consultez les [instructions des clients facultatifs](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

B1Transfer peut aussi être compilé et hébergé seul, avec n'importe quelle API ChurchApps. Voir [Héberger B1Transfer vous-même](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

L'application B1 Church Checkin disponible dans les boutiques d'applications peut aussi utiliser votre serveur, sans build séparé. Saisissez votre adresse d'API, par exemple `https://church.example.org/api`, sur la tablette. Voir [Utiliser votre propre serveur B1](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Les rapports de plantage de l'application continuent d'être envoyés à ChurchApps, et les mises à jour proviennent toujours des boutiques d'applications et de ChurchApps ; utilisez donc le site `--checkin` ou votre propre build si un poste doit ne contacter que votre réseau.

## API Lessons.church {#lessons-api}

L'installateur n'inclut pas Lessons.church. Pour exécuter votre propre LessonsApi, compilez son image Docker depuis le [dépôt LessonsApi](https://github.com/ChurchApps/LessonsApi) et donnez-lui les mêmes fichiers de clés `jwt` et `encryption` que votre API ChurchApps, afin que les connexions fonctionnent sur les deux. Elle stocke sa base de données SQLite et ses fichiers téléversés sur un seul volume persistant `/data` : elle crée une base vide au premier démarrage et la met à niveau aux démarrages suivants. Exécutez un conteneur par base de données, arrêtez-le avant de copier le volume pour une sauvegarde, et définissez `CONTENT_ROOT` sur l'adresse HTTPS publique de son chemin `/content` lorsqu'il se trouve derrière un proxy inverse. L'image ne contient aucun programme d'études ni texte biblique ; téléversez des fichiers vidéo prêts à être lus. Consultez le README du dépôt pour les commandes.

## Compiler à partir du code source local {#building-from-source}

Pour les compilations de développement, consultez le [guide de l'opérateur B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) et les [instructions des clients facultatifs](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Notez les révisions des sources que vous compilez afin de pouvoir recréer les images lors d'une récupération.

## Dépannage

- Si l'installateur signale que des ports sont occupés, utilisez `sudo ss -ltnp` pour identifier le service qui utilise les ports 80 ou 443.
- Si HTTPS ne démarre pas, vérifiez que l'enregistrement DNS pointe vers le serveur et que les ports TCP 80 et 443 peuvent l'atteindre. Consultez les journaux avec `sudo b1 logs caddy`.
- Vérifiez l'état des services et des sauvegardes avec `sudo b1 doctor`, et consultez les journaux récents avec `sudo b1 logs`.
- Si une mise à niveau échoue, inspectez `sudo b1 status`. Restaurez le dernier instantané avec `sudo b1 rollback` si nécessaire.
