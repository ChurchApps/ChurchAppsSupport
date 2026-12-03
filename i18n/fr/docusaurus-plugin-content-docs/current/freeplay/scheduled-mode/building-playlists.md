---
title: "Connecter les fournisseurs et créer des listes de lecture"
description: "Configurer les fournisseurs connectés dans FreePlay Admin, puis créer, ordonner et prévisualiser les listes de lecture des écrans programmés."
---

# Connecter les fournisseurs et créer des listes de lecture

<div class="article-intro">

Une liste de lecture est une boucle d'images et de vidéos que vous placez dans le calendrier. Dans FreePlay Admin, vous connectez vos fournisseurs de contenu une seule fois pour toute l'église. Ensuite, vous créez des listes de lecture en choisissant des fichiers parmi ces fournisseurs.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Connectez-vous à FreePlay Admin sur [admin.freeplay.church](https://admin.freeplay.church)
- Ayez les identifiants de tout compte fournisseur que vous souhaitez lier, par exemple Dropbox ou OneDrive

</div>

## Connecter les fournisseurs {#connecting-providers}

La page **Fournisseurs** répertorie vos sources de contenu dans deux sections :

- **Connectés** -- Fournisseurs que vous pouvez utiliser immédiatement. Les fournisseurs publics qui ne nécessitent pas de connexion, comme Lessons.church et Bible Project, figurent toujours ici avec la mention **Public · aucune connexion requise**. Les comptes liés affichent **Compte lié** ainsi que la date d'expiration de la liaison.
- **Disponibles** -- Fournisseurs qui nécessitent une connexion avant de pouvoir être utilisés.

Pour connecter un fournisseur :

1. Allez dans **Fournisseurs**.
2. Repérez le fournisseur dans **Disponibles** et cliquez sur **Connecter**.
3. Connectez-vous à votre compte auprès de ce fournisseur :
   - **Dropbox**, **Google Drive**, **OneDrive** et **GO! Curriculum** ouvrent une fenêtre de connexion. La ligne l'indique, par exemple **Se connecter avec Google · ouvre une fenêtre**. Si rien n'apparaît, autorisez les fenêtres contextuelles pour admin.freeplay.church. Fermer la fenêtre annule la connexion.
   - **SignPresenter** et **B1.Church** affichent un lien et un code. Visitez le lien, saisissez le code (un bouton de copie se trouve à côté) et approuvez l'accès. La boîte de dialogue affiche **En attente de votre autorisation...** et se met à jour toute seule une fois l'opération terminée.
4. Lorsque vous voyez **Compte lié avec succès !**, le fournisseur passe dans **Connectés**.

Les fournisseurs connectés proposent jusqu'à trois actions :

- **Parcourir** -- Naviguer dans les dossiers du fournisseur, dans une boîte de dialogue identique à celle qui s'ouvre lors de l'ajout d'éléments à une liste de lecture
- **Actualiser** -- Renouveler la connexion au fournisseur. Affiché uniquement pour les comptes liés
- **Délier** -- Déconnecter le compte immédiatement, sans confirmation. Les listes de lecture qui utilisent ses fichiers restent telles quelles, mais les écrans ne peuvent plus récupérer ces fichiers tant que vous ne reconnectez pas le compte

Les fournisseurs publics ne proposent que **Parcourir**, car il n'y a rien à connecter.

:::info
Les connexions aux fournisseurs dans FreePlay Admin appartiennent à toute l'église, et non à une personne ou à une seule télévision. Les écrans planifiés obtiennent leurs fichiers via ces connexions : vous n'avez donc pas à vous connecter à chaque fournisseur sur chaque télévision.
:::

**FreeShow** figure dans la liste avec la mention **Sur le réseau de votre église · chaque télévision le trouve elle-même**. Il n'y a rien à connecter pour celui-ci dans FreePlay Admin.

### Fournisseurs personnalisés {#custom-providers}

Si votre église publie sa propre médiathèque sous forme de fichier de fournisseur (un fichier `.json` à une adresse `https://`), ajoutez-le dans la section **Personnalisés**, en bas de la page **Fournisseurs**. Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** pour en ajouter, en recharger ou en retirer un.

1. Cliquez sur **Ajouter un fournisseur personnalisé**.
2. Collez l'adresse du fichier dans **URL JSON de configuration du fournisseur** et cliquez sur **Ajouter le fournisseur**. FreePlay Admin charge et vérifie d'abord le fichier, et vous indique s'il ne peut pas le faire. Le lien **Comment en créer un** ouvre le [guide des fournisseurs personnalisés](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Le fournisseur apparaît dans les listes de fournisseurs avec une étiquette **Personnalisé**. Connectez-le comme n'importe quel autre fournisseur. Celui qui ne demande aucune connexion est prêt à être parcouru immédiatement.

Chaque fournisseur personnalisé de la section **Personnalisés** affiche son nom et son adresse. **Recharger** prend en compte les modifications apportées au fichier, et **Retirer** le supprime après confirmation. Les écrans planifiés sur l'un de ses dossiers cessent de les charger. **Impossible d'atteindre cette URL · la dernière copie enregistrée est utilisée** signifie que le fichier n'a pas pu être chargé la dernière fois que FreePlay Admin a essayé.

La liste est partagée avec B1 Admin : un fournisseur personnalisé ajouté ici apparaît aussi dans les paramètres des fournisseurs de contenu de B1 Admin, et celui qui est ajouté là-bas apparaît ici. Voir [Ajouter un fournisseur personnalisé](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La page Listes de lecture

La page **Listes de lecture** répertorie chaque liste de lecture dans un tableau avec son **Nom**, son nombre d'**Éléments**, sa **Durée** totale, son **Utilisée par** (**Boucle par défaut · Accueil** pour un groupe, **2 planifications**, ou **Non planifiée**) et sa date de **Mise à jour**. Utilisez **Rechercher des listes de lecture** pour filtrer la liste. Chaque ligne propose ces actions :

- **Présenter** -- Lire la liste de lecture en plein écran dans votre navigateur. Uniquement affiché lorsque la liste comporte des éléments
- **Modifier** -- Ouvrir l'éditeur de liste de lecture. Cliquer sur le nom a le même effet
- **Dupliquer** -- Créer une copie nommée « (copie) » et l'ouvrir

## Créer une liste de lecture

1. Allez dans **Listes de lecture** et cliquez sur **Ajouter une liste de lecture**.
2. Saisissez un **Nom**, par exemple « Boucle d'accueil ».
3. Cliquez sur **Ajouter une liste de lecture**. L'éditeur de liste de lecture s'ouvre.

## Ajouter des éléments

L'éditeur de liste de lecture affiche les **Éléments** de votre liste à gauche et **Ajouter depuis un fournisseur** à droite.

1. À droite, choisissez un onglet de fournisseur. Seuls les fournisseurs connectés sont listés. Pour ajouter une autre source, cliquez sur **Connecter un autre**, ce qui ouvre la page **Fournisseurs**.
2. Cliquez sur les dossiers pour y entrer. Utilisez le fil d'Ariane pour remonter. Un dossier vide affiche **Rien dans ce dossier.**
3. Cliquez sur un fichier pour l'ajouter à la fin de la liste de lecture. Chaque carte de fichier indique **Image**, **Vidéo** ou **Audio**, avec la durée lorsque le fournisseur la communique. Les fichiers déjà présents dans la liste sont marqués d'une coche.
4. Pour ajouter d'un seul coup tout le contenu du dossier actuel, cliquez sur **Tout ajouter**. Le bouton indique le nombre de fichiers qui ne sont pas encore dans la liste, par exemple **Tout ajouter (6)**.
5. Cliquez sur **Enregistrer** en haut de l'éditeur. Le résumé affiche **Éléments · 8 · 2:30**.

:::warning
Les modifications ne sont enregistrées qu'après un clic sur **Enregistrer**. Cliquez sur **Annuler** pour quitter sans enregistrer.
:::

## Organiser les éléments

Dans la liste **Éléments** à gauche :

- **Réordonner** -- Faites glisser un élément par sa poignée à gauche
- **Durée d'affichage des images** -- Les images restent affichées 10 secondes par défaut. Modifiez le nombre de secondes à côté d'une image (1 seconde est le minimum)
- **Vidéos** -- Les vidéos affichent **Lecture jusqu'à la fin** et durent leur longueur complète, avec la durée indiquée après lorsque le fournisseur la communique
- **Retirer** -- Supprimer un élément de la liste de lecture

Chaque élément affiche sa miniature, son titre et sa provenance, par exemple **Dropbox · Accueil / bienvenue.jpg**. Le résumé en haut indique le nombre d'éléments et la durée totale de la liste de lecture, en comptant la durée communiquée de chaque vidéo lorsqu'elle est disponible.

## Renommer, dupliquer et supprimer

Le panneau à gauche de l'éditeur affiche une pile des trois premières miniatures, le nombre d'éléments et la durée totale, ainsi que l'endroit où la liste de lecture est utilisée : une pastille **Boucle par défaut · Accueil** pour chaque groupe qui la diffuse en boucle, et **Utilisée par 2 planifications** ou **Pas encore planifiée**, ainsi que la date de dernier enregistrement. Il propose aussi ces actions :

- **Présenter** -- Lire la liste de lecture dans votre navigateur. Désactivé tant que la liste est vide
- **Renommer** -- Modifier le nom de la liste de lecture. Le nouveau nom est enregistré immédiatement
- **Dupliquer** -- Créer une copie à modifier séparément
- **Supprimer** -- Retirer la liste de lecture après confirmation. Les planifications qui la diffusent reviennent à la boucle par défaut du groupe

## Présenter une liste de lecture dans votre navigateur

Cliquez sur **Présenter** pour lire la liste de lecture en plein écran dans votre navigateur. C'est pratique pour prévisualiser une liste ou pour la diffuser depuis un ordinateur portable connecté à un projecteur. La liste boucle. Déplacez la souris pour afficher la barre de commandes, qui indique par exemple **Boucle d'accueil · 2 sur 8 — Bienvenue.jpg** avec **Suivant :** et une barre de progression, puis se masque après quelques secondes. Utilisez ces touches :

| Touche | Action |
|---|---|
| **Espace** | Mettre en pause ou reprendre |
| **←** / **→** | Élément précédent ou suivant |
| **F** | Activer ou désactiver le plein écran |
| **Échap** | Quitter |

## Articles connexes

- **[Planifier le calendrier](./scheduling-the-calendar.md)** -- Placer votre liste de lecture dans le calendrier d'un groupe d'écrans
- **[Gérer les écrans et les groupes](./managing-screens.md)** -- Définir une liste de lecture comme boucle par défaut d'un groupe
- **[Fournisseurs de contenu](../content-providers/index.md)** -- Fournisseurs que vous pouvez connecter directement sur la télévision
