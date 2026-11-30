---
title: "Connexion aux fournisseurs"
description: "Connecter FreePlay à un fournisseur de contenu sur la télévision avec un code QR, un code à usage unique ou sans aucune connexion, puis ajuster ses paramètres de fournisseur ou le déconnecter."
---

# Connexion aux fournisseurs

<div class="article-intro">

Avant de pouvoir parcourir le contenu d'un fournisseur, vous devez vous y connecter sur la télévision. Les fournisseurs publics se connectent en une seule pression. Les fournisseurs qui hébergent vos propres fichiers ou un programme payant vous demandent de vous connecter depuis votre téléphone ou votre ordinateur, afin de ne jamais avoir à saisir un mot de passe avec la télécommande.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez et lancez FreePlay -- voir [Premiers pas](../getting-started/index.md)
- Ayez votre télécommande de télévision à portée de main pour la navigation
- Pour les fournisseurs qui exigent une connexion, ayez votre téléphone à portée de main et connaissez l'identifiant du compte

</div>

:::tip Vous configurez B1 Admin et FreePlay ensemble ?
Notre **<a href="/guides/freeplay-b1admin" target="_blank">guide pas à pas</a>** explique comment lier B1 Admin, planifier une leçon et connecter FreePlay, le tout au même endroit. Ouvrez-le dans un nouvel onglet pour le suivre.
:::

## Parcourir les fournisseurs disponibles

1. Ouvrez **Paramètres** en bas de la barre latérale, puis sélectionnez **Fournisseurs** pour ouvrir l'écran **Fournisseurs de contenu**
2. Vous verrez une grille de cartes de fournisseurs, chacune affichant le logo et le nom du fournisseur
3. Les fournisseurs connectés affichent un badge vert **Connecté** sous leur nom
4. Les fournisseurs pas encore disponibles affichent l'étiquette **Bientôt disponible**

La manière de se connecter dépend du fournisseur :

| Fournisseur | Mode de connexion |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Aucune connexion. Connexion dès que vous sélectionnez la carte |
| **SignPresenter**, **B1.Church** | Scannez un code QR ou visitez une adresse web, puis saisissez un court code affiché sur la télévision |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | Scannez un code QR et connectez-vous à votre compte sur votre téléphone. Aucun code à saisir |

## Se connecter sans authentification

Lessons.church, Bible Project et Jesus Film Project ne demandent pas de connexion. Sélectionnez la carte : FreePlay se connecte immédiatement, ajoute le fournisseur à la liste **Parcourir** de la barre latérale et ouvre son navigateur de contenu.

## Authentification par appareil (code QR) {#device-flow-authentication-qr-code}

SignPresenter et B1.Church utilisent un flux d'appareil, comparable à la façon dont vous vous connectez aux applications de streaming sur une télévision :

1. Sélectionnez la carte du fournisseur sur l'écran **Fournisseurs de contenu**
2. FreePlay affiche un écran **Se connecter à** avec le nom du fournisseur, un code QR et une adresse web, avec l'instruction **Scannez le code QR avec votre téléphone, ou rendez-vous sur** l'adresse **et saisissez le code ci-dessous**
3. Scannez le code QR avec votre téléphone, ou rendez-vous à l'adresse affichée sur n'importe quel appareil
4. Saisissez le code affiché sous **Saisissez ce code :** sur la télévision
5. Terminez la connexion sur votre téléphone ou votre ordinateur
6. FreePlay détecte l'approbation et affiche **Connecté !**, puis **Chargement de votre contenu...**
7. Le navigateur de contenu s'ouvre automatiquement

:::info
Un indicateur pulsant **En attente de confirmation** et la ligne **Vérifiez votre téléphone pour confirmer** montrent que FreePlay vérifie votre approbation. **Code expire dans N minutes** indique le temps qu'il vous reste. Si le délai est écoulé, vous voyez **Code d'authentification expiré. Veuillez réessayer.** Sélectionnez **Générer un nouveau code** pour en obtenir un nouveau, ou **Annuler** pour revenir en arrière.
:::

Lorsque vous connectez **B1.Church**, l'approbation dans B1 Admin peut aussi attribuer un type de plan à cette télévision. Dans ce cas, FreePlay ouvre l'écran de téléchargement du plan au lieu du navigateur, et **Plan du jour** apparaît dans la barre latérale. Voir [Lecture du plan du jour](../plan-mode/playing-todays-plan.md).

## Connexion par téléphone (code QR uniquement) {#phone-sign-in-qr-code-only}

**Dropbox**, **OneDrive** et **GO! Curriculum** utilisent une connexion par code QR, sans code à saisir :

1. Sélectionnez la carte du fournisseur sur l'écran **Fournisseurs de contenu**
2. FreePlay affiche un écran **Se connecter à** avec le nom du fournisseur et un code QR : **Scannez le code QR avec votre téléphone pour autoriser l'accès. Votre télévision se connectera automatiquement une fois que vous aurez approuvé.**
3. Scannez le code QR avec votre téléphone et connectez-vous à votre compte auprès de ce fournisseur (votre compte Dropbox, votre compte Microsoft pour OneDrive, ou votre compte gocurriculum.com pour GO! Curriculum)
4. Autorisez l'accès. La télévision affiche **Connexion...**, puis **Connecté !**, et ouvre le navigateur de contenu

**Code expire dans N minutes** indique le temps dont vous disposez pour terminer la connexion. Si la connexion est refusée ou si le délai expire, l'écran explique ce qui s'est passé (par exemple **Session d'autorisation expirée. Veuillez réessayer.**) et propose **Réessayer**. Sélectionnez **Annuler** pour revenir à l'écran **Fournisseurs de contenu**.

:::tip
GO! Curriculum n'affiche que les groupes d'âge et les vidéos inclus dans votre abonnement Go. Connectez-vous avec le compte qui détient l'abonnement de votre église.
:::

## Paramètres du fournisseur {#provider-settings}

Sélectionner une carte de fournisseur affichant le badge **Connecté** ouvre son écran **Paramètres du fournisseur**, dont l'en-tête affiche le logo et le nom du fournisseur. Chaque ligne est un interrupteur que vous activez avec **OK** :

- **Parcourir la bibliothèque** -- *Afficher la bibliothèque de contenu de ce fournisseur dans le menu.* Désactivez-le pour masquer le fournisseur de la liste **Parcourir** de la barre latérale sans le déconnecter. Pratique pour un fournisseur que vous n'utilisez que pour les annonces. Réactivez-le pour parcourir à nouveau
- **Téléchargement automatique de la leçon du jour** -- *Utiliser ce fournisseur comme source de la leçon du jour et précharger les fichiers.* Affiché uniquement pour **B1.Church**. Voir [Lecture du plan du jour](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Utiliser pour les annonces** -- *Choisir un dossier de ce fournisseur à faire défiler depuis le menu Annonces.* Une fois un dossier choisi, la ligne affiche **Boucle « nom du dossier » — N diapositives téléchargées**. Voir [Annonces](./announcements.md)
- **Rechercher les mises à jour des annonces** -- Affiché une fois qu'un dossier d'annonces est choisi. *Télécharge les nouvelles diapositives et supprime celles qui ont été retirées. S'exécute aussi à chaque démarrage de l'application.* Pendant l'exécution, la ligne affiche **Vérification…**, puis **À jour — N diapositives** ou **Impossible de mettre à jour**
- **Mettre à jour la configuration du fournisseur** -- Uniquement pour un [fournisseur personnalisé](#adding-a-custom-provider). Affiche l'adresse du fichier ; sélectionnez-la pour télécharger la dernière version du fichier. La ligne affiche **Recherche de mises à jour de la configuration…**, puis **Configuration du fournisseur mise à jour** ou **Impossible d'actualiser la configuration du fournisseur. Vérifiez votre connexion et l'URL.**
- **Déconnecter** -- Supprimer la connexion. Voir ci-dessous
- **Retirer le fournisseur personnalisé** -- Uniquement pour un fournisseur personnalisé. Le retire immédiatement de ce téléviseur et revient à l'écran **Fournisseurs de contenu**

Appuyez sur **Retour** pour revenir à l'écran **Fournisseurs de contenu**.

## Ajouter un fournisseur personnalisé {#adding-a-custom-provider}

Une église ou un ministère peut publier sa propre médiathèque sous forme de fichier de configuration de fournisseur : un fichier `.json` hébergé à une adresse `https://`. Le [guide des fournisseurs personnalisés](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) décrit le format.

1. Sur l'écran **Fournisseurs de contenu**, sélectionnez la carte **Ajouter un fournisseur** (*Depuis une URL .json*) à la fin de la liste
2. Saisissez l'adresse du fichier dans **URL JSON de configuration du fournisseur** et sélectionnez **Ajouter un fournisseur**
3. FreePlay charge et vérifie le fichier. S'il n'y parvient pas, il indique la raison (par exemple *Impossible de charger la configuration du fournisseur depuis cette URL.*) afin que vous corrigiez l'adresse et réessayiez
4. Un fournisseur qui ne nécessite aucune connexion se connecte immédiatement et ouvre son contenu. Sinon, FreePlay passe à l'écran de connexion du fournisseur, comme pour un fournisseur intégré

FreePlay enregistre le fichier sur le téléviseur, de sorte que le fournisseur continue de fonctionner hors ligne. Les fournisseurs personnalisés affichent une étiquette **Personnalisé** sur leur carte. L'écran **Ajouter un fournisseur** les énumère aussi sous **Fournisseurs personnalisés ajoutés**, chacun avec un bouton **Retirer** qui demande une confirmation avant de retirer le fournisseur de ce téléviseur.

:::tip
Les fournisseurs personnalisés ajoutés dans FreePlay ne concernent que ce téléviseur. Pour qu'un fournisseur soit disponible pour les plans de service de chaque ministère dans B1 Admin, ajoutez le même fichier dans les paramètres de B1 Admin. Voir [Ajouter un fournisseur personnalisé](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Déconnecter un fournisseur

Pour vous déconnecter d'un fournisseur auquel vous êtes déjà connecté :

1. Ouvrez l'écran **Fournisseurs de contenu** (**Paramètres** > **Fournisseurs**)
2. Sélectionnez la carte du fournisseur affichant le badge **Connecté**
3. Sur l'écran **Paramètres du fournisseur**, sélectionnez **Déconnecter**

FreePlay se déconnecte immédiatement, sans étape de confirmation, et revient à l'écran **Fournisseurs de contenu**. Le fournisseur disparaît de la liste **Parcourir** de la barre latérale. Si vous utilisiez l'un de ses dossiers pour les annonces, ces diapositives sont aussi supprimées, et si B1.Church était la source du **Plan du jour**, cela s'arrête aussi.

:::warning
La déconnexion supprime la connexion enregistrée sur votre appareil. Vous devrez vous reconnecter si vous souhaitez vous reconnecter plus tard. Le contenu téléchargé depuis le fournisseur reste sous **Paramètres > Téléchargements** jusqu'à ce que vous le supprimiez.
:::

:::info
Les fournisseurs que vous connectez sur la télévision ne concernent que cette télévision. Si vos écrans suivent un calendrier, connectez plutôt les fournisseurs une seule fois dans FreePlay Admin : chaque écran pourra alors lire depuis eux. Voir [Connecter les fournisseurs et créer des listes de lecture](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Articles connexes

- **[Parcourir et télécharger du contenu](./browsing-content.md)** - Naviguer dans les dossiers et lire le contenu après la connexion
- **[Annonces](./announcements.md)** - Faire défiler un dossier de diapositives d'un fournisseur connecté
- **[Vue d'ensemble des fournisseurs de contenu](./index.md)** - Voir tous les fournisseurs disponibles
