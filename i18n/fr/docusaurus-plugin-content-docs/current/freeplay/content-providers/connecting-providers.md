---
title: "Connexion aux fournisseurs"
description: "Connectez FreePlay à un fournisseur de contenu sur le téléviseur avec un code QR, un code à usage unique ou sans aucune connexion, puis ajustez ses paramètres ou déconnectez-le."
---

# Connexion aux fournisseurs

<div class="article-intro">

Avant de pouvoir parcourir le contenu d'un fournisseur, vous devez vous y connecter sur le téléviseur. Les fournisseurs publics se connectent d'une simple pression. Les fournisseurs qui hébergent vos propres fichiers ou un programme payant vous demandent de vous connecter depuis votre téléphone ou votre ordinateur, de sorte que vous n'avez jamais à saisir un mot de passe avec la télécommande.

</div>

## Vidéo de formation

<YouTube id="tvGF47kPBks" title="Connexion aux fournisseurs de contenu sur le téléviseur" next="Parcourir, télécharger et lire du contenu" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez et lancez FreePlay -- voir [Premiers pas](../getting-started/index.md)
- Ayez votre télécommande de téléviseur à portée de main pour naviguer
- Pour les fournisseurs qui demandent une connexion, ayez votre téléphone à portée de main et connaissez l'identifiant du compte

</div>

:::tip Vous configurez B1 Admin et FreePlay ensemble ?
Notre **<a href="/guides/freeplay-b1admin" target="_blank">guide pas à pas</a>** explique comment relier B1 Admin, planifier une leçon et connecter FreePlay, le tout au même endroit. Ouvrez-le dans un nouvel onglet pour le suivre.
:::

## Parcourir les fournisseurs disponibles

1. Ouvrez **Paramètres** en bas de la barre latérale, puis sélectionnez **Fournisseurs** pour ouvrir l'écran **Fournisseurs**
2. Vous verrez une grille de cartes de fournisseurs, chacune affichant le logo et le nom du fournisseur
3. Les fournisseurs connectés affichent un badge vert **Connecté** sous leur nom
4. Les fournisseurs qui ne sont pas encore disponibles affichent l'étiquette **Bientôt disponible**

La méthode de connexion dépend du fournisseur :

| Fournisseur | Mode de connexion |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Aucune connexion. Connexion dès que vous sélectionnez la carte |
| **SignPresenter**, **B1.Church** | Scannez un code QR ou visitez une adresse web, puis saisissez un code court affiché sur le téléviseur |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | Scannez un code QR et connectez-vous à votre compte sur votre téléphone. Aucun code à saisir |

## Connexion sans authentification

Lessons.church, Bible Project et Jesus Film Project n'exigent aucune connexion. Sélectionnez la carte et FreePlay se connecte immédiatement, ajoute le fournisseur à la liste **Parcourir** de la barre latérale, et ouvre son navigateur de contenu.

## Authentification par flux d'appareil (code QR) {#device-flow-authentication-qr-code}

SignPresenter et B1.Church utilisent un flux d'appareil, semblable à la façon dont vous vous connectez aux applications de diffusion en continu sur un téléviseur :

1. Sélectionnez la carte du fournisseur sur l'écran **Fournisseurs**
2. FreePlay affiche un écran **Se connecter à** avec le nom du fournisseur, un code QR et une adresse web, accompagnés de l'instruction **Scannez le code QR avec votre téléphone, ou visitez** l'adresse **et saisissez le code ci-dessous**
3. Scannez le code QR avec votre téléphone, ou visitez l'adresse depuis n'importe quel appareil
4. Saisissez le code affiché sous **Saisissez ce code :** sur le téléviseur
5. Terminez la connexion sur votre téléphone ou votre ordinateur
6. FreePlay détecte l'approbation et affiche **Connecté !**, puis **Chargement de votre contenu...**
7. Le navigateur de contenu s'ouvre automatiquement

:::info
Un indicateur pulsant **En attente de confirmation** et la ligne **Vérifiez votre téléphone pour confirmer** indiquent que FreePlay vérifie votre approbation. **Le code expire dans N minutes** affiche le temps restant. Si le délai est dépassé, vous voyez **Code d'authentification expiré. Veuillez réessayer.** Sélectionnez **Générer un nouveau code** pour en obtenir un autre, ou **Annuler** pour revenir en arrière.
:::

Lorsque vous connectez **B1.Church**, l'approbation dans B1 Admin peut aussi attribuer un type de plan à ce téléviseur. Dans ce cas, FreePlay ouvre l'écran de téléchargement du plan au lieu du navigateur, et **Plan du jour** apparaît dans la barre latérale. Voir [Lire le plan du jour](../plan-mode/playing-todays-plan.md).

## Connexion par téléphone (code QR uniquement) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** et **GO! Curriculum** utilisent une connexion par code QR sans code à saisir :

1. Sélectionnez la carte du fournisseur sur l'écran **Fournisseurs**
2. FreePlay affiche un écran **Se connecter à** avec le nom du fournisseur et un code QR : **Scannez le code QR avec votre téléphone pour autoriser l'accès. Votre téléviseur se connectera automatiquement dès que vous aurez approuvé.**
3. Scannez le code QR avec votre téléphone et connectez-vous à votre compte auprès de ce fournisseur (votre compte Dropbox, votre compte Google pour Google Drive, votre compte Microsoft pour OneDrive, ou votre compte gocurriculum.com pour GO! Curriculum)
4. Approuvez l'accès. Le téléviseur affiche **Connexion...**, puis **Connecté !**, et ouvre le navigateur de contenu

**Le code expire dans N minutes** indique le temps dont vous disposez pour terminer la connexion. Si la connexion est refusée ou expire, l'écran explique ce qui s'est passé (par exemple **Session d'autorisation expirée. Veuillez réessayer.**) et propose **Réessayer**. Sélectionnez **Annuler** pour revenir à l'écran **Fournisseurs**.

:::tip
GO! Curriculum n'affiche que les groupes d'âge et les vidéos inclus dans votre abonnement Go. Connectez-vous avec le compte qui détient l'abonnement de votre église.
:::

## Paramètres du fournisseur {#provider-settings}

Sélectionner une carte de fournisseur affichant le badge **Connecté** ouvre son écran **Paramètres du fournisseur**, avec le logo et le nom du fournisseur en en-tête. Chaque ligne est un commutateur que vous activez avec **Sélectionner** :

- **Bibliothèque de navigation** -- *Afficher la bibliothèque de contenu de ce fournisseur dans le menu.* Désactivez-le pour masquer le fournisseur de la liste **Parcourir** de la barre latérale sans le déconnecter. C'est pratique pour un fournisseur que vous n'utilisez que pour les annonces. Réactivez-le pour parcourir à nouveau
- **Téléchargement automatique du cours du jour** -- *Utiliser ce fournisseur comme source du cours du jour et pré-télécharger les fichiers.* Affiché uniquement pour **B1.Church**. Voir [Lire le plan du jour](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Utiliser pour les annonces** -- *Choisir un dossier de ce fournisseur à faire défiler depuis le menu Annonces.* Une fois un dossier choisi, la ligne affiche **Boucle « nom du dossier » — N diapositives téléchargées**. Voir [Annonces](./announcements.md)
- **Vérifier les mises à jour des annonces** -- Affiché une fois un dossier d'annonces choisi. *Télécharge les nouvelles diapositives et supprime les diapositives retirées. S'exécute aussi à chaque démarrage de l'application.* Pendant l'exécution, la ligne affiche **Vérification…**, puis **À jour — N diapositives** ou **Impossible de mettre à jour**
- **Mettre à jour la configuration du fournisseur** -- Uniquement pour un [fournisseur personnalisé](#adding-a-custom-provider). Affiche l'adresse du fichier ; sélectionnez-la pour télécharger la dernière version du fichier. La ligne affiche **Vérification des mises à jour de configuration…**, puis **Configuration du fournisseur mise à jour** ou **Impossible d'actualiser la configuration du fournisseur. Vérifiez votre connexion et l'URL.**
- **Déconnecter** -- Supprimer la connexion. Voir ci-dessous
- **Supprimer le fournisseur personnalisé** -- Uniquement pour un fournisseur personnalisé. Le retire immédiatement de ce téléviseur et revient à l'écran **Fournisseurs**

Appuyez sur **Retour** pour revenir à l'écran **Fournisseurs**.

## Ajouter un fournisseur personnalisé {#adding-a-custom-provider}

Une église ou un ministère peut publier sa propre médiathèque sous forme de fichier de configuration de fournisseur : un fichier `.json` hébergé à une adresse `https://`. Le [guide des fournisseurs personnalisés](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) décrit le format.

1. Sur l'écran **Fournisseurs**, sélectionnez la carte **Ajouter un fournisseur** (*Depuis une URL .json*) à la fin de la liste
2. Saisissez l'adresse du fichier dans **URL JSON de la configuration du fournisseur** et sélectionnez **Ajouter un fournisseur**
3. FreePlay charge et vérifie le fichier. S'il ne peut pas le faire, il indique pourquoi (par exemple *Impossible de charger la configuration du fournisseur depuis cette URL.*) pour que vous puissiez corriger l'adresse et réessayer
4. Un fournisseur qui ne demande aucune connexion se connecte immédiatement et ouvre son contenu. Sinon, FreePlay vous mène à l'écran de connexion du fournisseur, comme pour un fournisseur intégré

FreePlay enregistre le fichier sur le téléviseur, de sorte que le fournisseur continue de fonctionner hors ligne. Les fournisseurs personnalisés affichent une étiquette **Personnalisé** sur leur carte. L'écran **Ajouter un fournisseur** les répertorie aussi sous **Fournisseurs personnalisés ajoutés**, chacun avec un bouton **Retirer** qui vous demande de confirmer avant de supprimer le fournisseur de ce téléviseur.

:::tip
Les fournisseurs personnalisés ajoutés dans FreePlay ne concernent que ce téléviseur. Pour rendre l'un d'eux disponible pour les plans de service de tous les ministères dans B1 Admin, ajoutez le même fichier dans les paramètres de B1 Admin. Voir [Ajouter un fournisseur personnalisé](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Déconnecter un fournisseur

Pour vous déconnecter d'un fournisseur auquel vous êtes déjà connecté :

1. Rendez-vous à l'écran **Fournisseurs** (**Paramètres** > **Fournisseurs**)
2. Sélectionnez la carte du fournisseur affichant le badge **Connecté**
3. Sur l'écran **Paramètres du fournisseur**, sélectionnez **Déconnecter**

FreePlay demande **Déconnecter** suivi du nom du fournisseur, et explique que le téléviseur cessera d'afficher son contenu, y compris les annonces provenant de ce fournisseur, jusqu'à ce que vous vous reconnectiez. Sélectionnez **Déconnecter** pour confirmer, ou **Annuler** pour conserver la connexion. FreePlay revient ensuite à l'écran **Fournisseurs**. Le fournisseur quitte la liste **Parcourir** de la barre latérale. Si vous utilisiez l'un de ses dossiers pour les annonces, ces diapositives sont également supprimées, et si B1.Church était la source du **Plan du jour**, cela cesse également.

:::warning
La déconnexion supprime la connexion enregistrée de votre appareil. Vous devrez vous reconnecter si vous souhaitez vous reconnecter plus tard. Le contenu que vous avez téléchargé depuis le fournisseur reste sous **Paramètres > Téléchargements** jusqu'à ce que vous le supprimiez.
:::

:::info
Les fournisseurs que vous connectez sur le téléviseur ne concernent que ce téléviseur. Si vos écrans suivent un calendrier, connectez plutôt les fournisseurs une seule fois dans FreePlay Admin, et chaque écran pourra lire depuis eux. Voir [Connecter des fournisseurs et créer des listes de lecture](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Articles connexes

- **[Parcourir et télécharger du contenu](./browsing-content.md)** - Naviguer dans les dossiers et lire le contenu après la connexion
- **[Annonces](./announcements.md)** - Faire défiler un dossier de diapositives d'un fournisseur connecté
- **[Vue d'ensemble des fournisseurs de contenu](./index.md)** - Voir tous les fournisseurs disponibles
