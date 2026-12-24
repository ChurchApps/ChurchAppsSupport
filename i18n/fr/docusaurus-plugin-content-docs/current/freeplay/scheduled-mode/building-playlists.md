---
title: "Connecter les fournisseurs et créer des listes de lecture"
description: "Configurez les fournisseurs de contenu connectés dans FreePlay Admin, puis créez, organisez et prévisualisez des listes de lecture pour les écrans de télévision planifiés."
---

# Connecter les fournisseurs et créer des listes de lecture

<div class="article-intro">

Une liste de lecture est une boucle d'images et de vidéos que vous placez dans le calendrier. Dans FreePlay Admin, vous connectez vos fournisseurs de contenu une seule fois pour toute l'église. Vous créez ensuite vos listes de lecture en choisissant des fichiers parmi ces fournisseurs.

</div>

## Vidéo de formation

<YouTube id="YPWR51ZOubc" title="Connecter les fournisseurs et créer des listes de lecture dans FreePlay" next="Associer et gérer les écrans dans FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Connectez-vous à FreePlay Admin sur [admin.freeplay.church](https://admin.freeplay.church)
- Ayez l'identifiant de tout compte fournisseur que vous souhaitez lier, comme Dropbox ou OneDrive

</div>

## Connecter les fournisseurs {#connecting-providers}

La page **Fournisseurs** répertorie vos sources de contenu par sections :

- **Connectés** - Les fournisseurs que vous pouvez utiliser immédiatement. Les fournisseurs publics qui ne demandent pas de connexion, comme Lessons.church et Bible Project, figurent toujours ici avec la mention **Public · aucune connexion requise**. Les comptes liés affichent **Compte lié** et la date d'expiration du lien.
- **Disponibles** - Les fournisseurs cloud qui demandent une connexion avant de pouvoir être utilisés.
- **Réseau local** - Les fournisseurs réservés au réseau local, comme **FreeShow** (**Sur votre réseau d'église · chaque téléviseur le trouve lui-même**), qui ne nécessitent pas de connexion via FreePlay Admin.
- **Personnalisés** - Les fichiers `.json` de fournisseurs personnalisés de votre église.

Pour connecter un fournisseur :

1. Rendez-vous sur **Fournisseurs**.
2. Trouvez le fournisseur dans **Disponibles** et cliquez sur **Connecter**.
3. Connectez-vous à votre compte auprès de ce fournisseur :
   - **Dropbox**, **Google Drive**, **OneDrive** et **GO! Curriculum** ouvrent une fenêtre de connexion. La ligne l'indique, par exemple **Se connecter avec Google · ouvre une fenêtre**. Si rien n'apparaît, autorisez les fenêtres surgissantes pour admin.freeplay.church. Fermer la fenêtre annule la connexion.
   - **SignPresenter** et **B1.Church** affichent un lien et un code. Visitez le lien, saisissez le code (un bouton de copie se trouve à côté) et approuvez l'accès. La boîte de dialogue indique **En attente de votre autorisation...** et se met à jour toute seule lorsque vous avez terminé.
4. Lorsque vous voyez **Compte lié avec succès !**, le fournisseur passe dans **Connectés**.

Les fournisseurs connectés proposent jusqu'à trois actions :

- **Parcourir** - Explorer les dossiers du fournisseur dans une boîte de dialogue, la même vue que lorsque vous ajoutez des éléments à une liste de lecture
- **Actualiser** - Renouveler la connexion au fournisseur et confirmer par un message d'état. Affiché uniquement pour les comptes liés
- **Délier** - Déconnecter le compte après confirmation. Les listes de lecture qui utilisent ses fichiers restent telles quelles, mais les écrans ne peuvent plus récupérer ces fichiers tant que vous ne le reconnectez pas

Si un fournisseur affiche **Connexion expirée · reconnectez-vous pour que les écrans puissent continuer de se mettre à jour**, cliquez sur **Reconnect** et reconnectez-vous. Les écrans continuent de lire ce qu'ils ont déjà téléchargé entre-temps.

Les fournisseurs publics ne proposent que **Parcourir**, car il n'y a rien à connecter.

:::info
Les connexions aux fournisseurs dans FreePlay Admin appartiennent à toute l'église, et non à une personne ou à un téléviseur en particulier. Les écrans planifiés obtiennent leurs fichiers grâce à ces connexions ; vous n'avez donc pas besoin de vous connecter à chaque fournisseur sur chaque téléviseur.
:::

### Fournisseurs personnalisés {#custom-providers}

Si votre église publie sa propre médiathèque sous forme de fichier de fournisseur (un fichier `.json` à une adresse `https://`), ajoutez-le dans la section **Personnalisés** au bas de la page **Fournisseurs**. Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** pour ajouter, actualiser ou supprimer un fournisseur personnalisé.

1. Cliquez sur **Ajouter un fournisseur personnalisé**.
2. Collez l'adresse du fichier dans **URL JSON du fournisseur** et cliquez sur **Ajouter le fournisseur**. FreePlay Admin charge et vérifie d'abord le fichier, et vous indique s'il ne peut pas le faire. Le lien **Comment en créer un** ouvre le [guide des fournisseurs personnalisés](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Le fournisseur apparaît dans les listes de fournisseurs avec une étiquette **Personnalisé**. Connectez-le comme tout autre fournisseur. Un fournisseur qui ne demande aucune connexion est prêt à être parcouru immédiatement.

Chaque fournisseur personnalisé de la section **Personnalisés** affiche son nom et son adresse. **Actualiser** récupère les modifications après que vous avez édité le fichier, et **Retirer** le supprime après confirmation. Les écrans planifiés pour l'un de ses dossiers cessent de le charger. **Impossible d'atteindre cette URL · la dernière copie enregistrée est utilisée** signifie que le fichier n'a pas pu être chargé la dernière fois que FreePlay Admin a essayé.

La liste est partagée avec B1 Admin : un fournisseur personnalisé ajouté ici apparaît aussi dans les paramètres des fournisseurs de contenu de B1 Admin, et un fournisseur ajouté là-bas apparaît ici. Voir [Ajouter un fournisseur personnalisé](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La page Listes de lecture

La page **Listes de lecture** répertorie chaque liste de lecture dans un tableau avec son **Nom**, le nombre d'**Éléments**, la **Durée** totale, **Utilisée par** (**Boucle par défaut · Hall d'accueil** pour un calendrier, **2 événements de calendrier**, ou **Pas dans un calendrier**), et la date de sa dernière **Mise à jour**. Utilisez **Rechercher des listes de lecture** pour filtrer la liste. Chaque ligne propose ces actions :

- **Présenter** - Lire la liste de lecture en plein écran dans votre navigateur. Affiché uniquement lorsque la liste contient des éléments
- **Modifier** - Ouvrir l'éditeur de liste de lecture. Cliquer sur le nom fait la même chose
- **Dupliquer** - Créer une copie nommée « (copie) » et l'ouvrir

## Créer une liste de lecture

1. Rendez-vous dans **Listes de lecture** et cliquez sur **Ajouter une liste de lecture**.
2. Saisissez un **Nom**, par exemple « Boucle d'accueil ».
3. Cliquez sur **Ajouter une liste de lecture**. L'éditeur de liste de lecture s'ouvre.

## Ajouter des éléments

L'éditeur de liste de lecture affiche les **Éléments** de votre liste à gauche et **Ajouter depuis un fournisseur** à droite.

1. À droite, choisissez un onglet de fournisseur. Seuls les fournisseurs connectés sont listés. Pour ajouter une autre source, cliquez sur **Connecter un autre**, ce qui ouvre la page **Fournisseurs**.
2. Cliquez sur les dossiers pour les ouvrir. Utilisez le fil d'Ariane pour remonter. Un dossier vide affiche **Rien dans ce dossier.**
3. Cliquez sur un fichier pour l'ajouter à la fin de la liste de lecture. Chaque carte de fichier indique **Image**, **Vidéo** ou **Audio**, avec la durée lorsque le fournisseur la fournit. Les fichiers déjà présents dans la liste sont marqués d'une coche.
4. Pour ajouter d'un coup tout le contenu du dossier actuel, cliquez sur **Tout ajouter**. Le bouton indique combien de fichiers ne sont pas encore dans la liste, par exemple **Tout ajouter (6)**.
5. Cliquez sur **Enregistrer** en haut de l'éditeur. Le résumé affiche **Éléments · 8 · 2:30**.

:::warning
Les modifications ne sont pas enregistrées tant que vous ne cliquez pas sur **Enregistrer**. Lorsque des modifications ne sont pas enregistrées, le résumé affiche **Modifications non enregistrées**. Cliquez sur **Annuler les modifications** pour remettre la liste de lecture dans l'état de son dernier enregistrement.
:::

## Organiser les éléments

Dans la liste **Éléments** à gauche :

- **Réorganiser** - Faites glisser un élément par sa poignée à gauche
- **Durée des images** - Les images restent affichées 10 secondes par défaut. Modifiez le nombre de secondes à côté d'une image (1 seconde est le minimum)
- **Vidéos** - Les vidéos affichent **Lecture jusqu'à la fin** (ou **En boucle** pour les vidéos d'arrière-plan en boucle), avec la durée à la suite lorsque le fournisseur la fournit
- **Retirer** - Supprimer un élément de la liste de lecture

Chaque élément affiche sa vignette, son titre et sa provenance, par exemple **Dropbox · Accueil / bienvenue.jpg**. Le résumé en haut indique le nombre d'éléments et la durée totale de la liste, en tenant compte de la durée signalée pour chaque vidéo lorsqu'elle est disponible.

## Renommer, dupliquer et supprimer

Le panneau de gauche de l'éditeur affiche une pile des trois premières vignettes, le nombre d'éléments et la durée totale, ainsi que l'endroit où la liste est utilisée : une pastille **Boucle par défaut · Hall d'accueil** pour chaque calendrier qui la diffuse en boucle, **Utilisée par 2 événements de calendrier** ou **Pas encore dans un calendrier**, ainsi que la date de la dernière sauvegarde. Il propose aussi ces actions :

- **Présenter** - Lire la liste de lecture dans votre navigateur. Désactivé lorsque la liste est vide
- **Renommer** - Modifier le nom de la liste de lecture. Le nouveau nom est enregistré immédiatement
- **Dupliquer** - Créer une copie à modifier séparément
- **Supprimer** - Supprimer la liste de lecture après confirmation. S'il s'agit de la boucle par défaut d'un calendrier, la boîte de dialogue de confirmation vous prévient que ces écrans seront noirs entre les événements ; les événements du calendrier qui la lisent affichent à la place la boucle par défaut

## Présenter une liste de lecture dans votre navigateur

Cliquez sur **Présenter** pour lire la liste de lecture en plein écran dans votre navigateur. C'est pratique pour prévisualiser une liste de lecture, ou pour la lancer depuis un ordinateur portable connecté à un projecteur. La liste de lecture tourne en boucle. Déplacez la souris pour afficher la barre de commandes, qui indique par exemple **Boucle d'accueil · 2 sur 8 — Bienvenue.jpg** avec **Suivant :**, une barre de progression et des boutons cliquables Précédent, Lecture/Pause, Suivant, Plein écran et Quitter ; elle se masque à nouveau après quelques secondes. Vous pouvez aussi utiliser ces touches :

| Touche | Action |
|---|---|
| **Espace** | Mettre en pause ou reprendre |
| **←** / **→** | Élément précédent ou suivant |
| **F** | Activer ou désactiver le plein écran |
| **Échap** | Quitter |

## Articles connexes

- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Placez votre liste de lecture sur un calendrier
- **[Gérer les écrans](./managing-screens.md)** - Vérifiez que vos écrans ont téléchargé vos listes de lecture
- **[Fournisseurs de contenu](../content-providers/index.md)** - Les fournisseurs que vous pouvez connecter directement sur le téléviseur
