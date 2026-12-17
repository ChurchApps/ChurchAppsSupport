---
title: "Mode planifié"
description: "Configurez les téléviseurs FreePlay pour lire des listes de lecture selon un calendrier dans FreePlay Admin, afin que les écrans démarrent et s'arrêtent seuls et continuent de fonctionner malgré les coupures Wi-Fi."
---

# Mode planifié

<div class="article-intro">

Le mode planifié permet à un téléviseur FreePlay de fonctionner de manière autonome. Vous créez des listes de lecture et les placez sur un calendrier dans **FreePlay Admin**, à l'adresse [admin.freeplay.church](https://admin.freeplay.church). Chaque téléviseur associé à ce calendrier télécharge la semaine à venir et lit ce qui est planifié, à l'heure prévue, sans que personne n'appuie sur Démarrer. Comme les fichiers sont déjà téléchargés, la lecture continue même si le Wi-Fi tombe.

</div>

:::tip
FreePlay Admin utilise votre identifiant ChurchApps, le même que celui de B1 Admin. Il n'y a pas de compte distinct à créer. Voir [Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md) pour vous connecter et vous orienter.
:::

## Fonctionnement global

FreePlay Admin compte quatre pages principales, listées en haut du site :

- **[Écrans](./managing-screens.md)** - Les téléviseurs que vous avez associés et leur état
- **[Calendriers](./scheduling-the-calendar.md)** - Ce qui se lit, et quand. Chaque calendrier est un horaire hebdomadaire, généralement pour un seul lieu comme le Hall d'accueil, et chaque écran associé à ce calendrier lit ce qui y figure
- **[Listes de lecture](./building-playlists.md)** - Des boucles d'images et de vidéos que vous choisissez parmi vos fournisseurs de contenu
- **[Fournisseurs](./building-playlists.md#connecting-providers)** - Les sources de contenu dont vos listes de lecture sont issues. Vous connectez chacune une seule fois pour toute l'église

Lorsque rien n'est planifié, les écrans d'un calendrier lisent sa **boucle par défaut**. Si le calendrier n'a pas de boucle par défaut, les écrans s'éteignent.

## Différence avec le mode Plan

- **Le [mode Plan](../plan-mode/index.md)** suit un type de plan de service de B1 Admin. Quelqu'un appuie sur **Démarrer le plan** sur le téléviseur, et la leçon se lance à ce moment-là
- **Le mode planifié** suit un calendrier. Le contenu démarre et s'arrête aux heures que vous définissez ; il convient donc bien à la signalétique du hall, aux boucles d'annonces et aux salles de classe où la leçon doit être affichée avant l'arrivée de quiconque

Une entrée de calendrier peut aussi lire un plan de service. Choisissez le type de plan sous **Plans de service** lorsque vous ajoutez un événement, et l'écran lit le plan de la semaine depuis B1 Admin. Cela inclut les leçons GO! Curriculum, même celles que vous avez personnalisées dans le plan. L'écran utilise l'identifiant GO! Curriculum lié au ministère du type de plan dans B1 Admin, ou la connexion GO! Curriculum de l'église si le ministère n'en a pas.

## Démarrer {#getting-started}

Tant que vous n'avez pas effectué chacune de ces étapes, la page **Écrans** affiche une liste de **Pour commencer** avec un lien pour chaque étape :

1. **Connecter un fournisseur** - Liez Dropbox, OneDrive, Lessons.church ou une autre source sur la page **Fournisseurs**
2. **Créer une liste de lecture** - Choisissez des images et des vidéos chez un fournisseur
3. **Placer sur le calendrier** - Ajoutez un calendrier, puis choisissez ce qui se lit à quel moment ou définissez sa boucle par défaut
4. **Associer un écran** - Saisissez le code de quatre lettres affiché sur le téléviseur et choisissez son calendrier

Cliquez sur **Masquer** pour fermer la liste.

:::tip
Appuyez sur **Ctrl+K** (**⌘K** sur Mac), appuyez sur **/**, ou cliquez sur la zone de recherche de l'en-tête pour ouvrir la palette de commandes. Vous pouvez alors aller à n'importe quelle page ou lancer une action comme **Associer un écran**, **Ajouter une liste de lecture**, **Ajouter un événement de calendrier** ou **Ajouter un calendrier**. Voir [Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## Dans cette section

- **[Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md)** - Se connecter, trouver les quatre pages et utiliser la palette de commandes
- **[Associer un écran](./pairing-a-screen.md)** - Afficher le code sur le téléviseur et l'associer dans FreePlay Admin
- **[Gérer les écrans](./managing-screens.md)** - Vérifier l'état et les téléchargements, et déplacer les écrans d'un calendrier à l'autre
- **[Connecter les fournisseurs et créer des listes de lecture](./building-playlists.md)** - Lier les sources de contenu et créer des boucles d'images et de vidéos
- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Ajouter des calendriers, décider ce qui se lit quand, et ce qui se passe lorsqu'il se termine plus tôt
- **[Lecture planifiée sur le téléviseur](./scheduled-playback.md)** - Ce que fait le téléviseur de lui-même, et comment utiliser la télécommande pendant la lecture
