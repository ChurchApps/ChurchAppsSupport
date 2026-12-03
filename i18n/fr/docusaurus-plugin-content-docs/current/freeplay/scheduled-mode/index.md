---
title: "Mode programmé"
description: "Programmer les TV FreePlay selon un calendrier dans FreePlay Admin : démarrage et arrêt automatiques, lecture maintenue en cas de coupure Wi-Fi."
---

# Mode programmé

<div class="article-intro">

Le mode programmé permet à un téléviseur FreePlay de fonctionner tout seul. Vous créez des listes de lecture et les placez sur un calendrier dans **FreePlay Admin**, à l'adresse [admin.freeplay.church](https://admin.freeplay.church). Chaque téléviseur associé à ce calendrier télécharge la semaine à venir et diffuse ce qui est programmé, à l'heure prévue, sans que personne n'appuie sur Démarrer. Comme les fichiers sont déjà téléchargés, la lecture continue même si le Wi-Fi est coupé.

</div>

:::tip
FreePlay Admin utilise votre identifiant ChurchApps, le même que celui de B1 Admin. Il n'y a pas de compte distinct à créer. Voir [Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md) pour vous connecter et vous orienter.
:::

## Comment les éléments s'articulent

FreePlay Admin comporte quatre pages principales, listées en haut du site :

- **[Écrans](./managing-screens.md)** - Les téléviseurs que vous avez associés, leur état et les **groupes d'écrans** auxquels ils appartiennent. Les écrans d'un même groupe partagent un calendrier et une boucle par défaut
- **[Listes de lecture](./building-playlists.md)** - Des boucles d'images et de vidéos que vous choisissez parmi vos fournisseurs de contenu
- **[Calendrier](./scheduling-the-calendar.md)** - Ce que chaque groupe d'écrans diffuse, et à quel moment
- **[Fournisseurs](./building-playlists.md#connecting-providers)** - Les sources de contenu dont vos listes de lecture sont alimentées. Vous connectez chacune d'elles une seule fois pour toute l'église

Lorsque rien n'est programmé, les écrans d'un groupe diffusent sa **boucle par défaut**. Si le groupe n'a pas de boucle par défaut, les écrans restent éteints.

## En quoi il diffère du mode plan

- **[Mode plan](../plan-mode/index.md)** suit un type de plan de culte depuis B1 Admin. Quelqu'un appuie sur **Start Plan** sur le téléviseur, et la leçon démarre à ce moment-là
- **Le mode programmé** suit un calendrier. Le contenu démarre et s'arrête aux heures que vous définissez, ce qui convient bien aux écrans d'accueil, aux boucles d'annonces et aux salles de classe où la leçon doit être affichée avant l'arrivée de tout le monde

Une entrée du calendrier peut aussi diffuser un plan de culte. Choisissez le type de plan sous **Service plans** lorsque vous ajoutez une programmation, et l'écran diffuse le plan en cours dans B1 Admin cette semaine-là. Cela inclut les leçons GO! Curriculum, même celles que vous avez personnalisées dans le plan. L'écran utilise l'identifiant GO! Curriculum lié au ministère du type de plan dans B1 Admin, ou la connexion GO! Curriculum de l'église si le ministère n'en a pas.

## Premiers pas {#getting-started}

Tant que vous n'avez pas effectué chacune de ces étapes, la page **Screens** affiche une liste de contrôle **Get started** avec un lien pour chaque étape :

1. **Connecter un fournisseur** - Reliez Dropbox, OneDrive, Lessons.church ou une autre source sur la page **Providers**
2. **Créer une liste de lecture** - Choisissez des images et des vidéos chez un fournisseur
3. **Ajouter au calendrier** - Choisissez ce qui est diffusé et quand, ou définissez une boucle par défaut pour le groupe
4. **Associer un écran** - Saisissez le code à quatre lettres affiché sur le téléviseur

Cliquez sur **Hide** pour masquer la liste de contrôle.

:::tip
Appuyez sur **Ctrl+K** (**⌘K** sur Mac), appuyez sur **/**, ou cliquez sur la zone de recherche dans l'en-tête, pour ouvrir la palette de commandes. Vous pouvez y accéder à n'importe quelle page ou lancer une action comme **Pair screen**, **Add playlist** ou **Add schedule**. Voir [Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## Dans cette section

- **[Se repérer dans FreePlay Admin](./getting-around-freeplay-admin.md)** - Se connecter, trouver les quatre pages et utiliser la palette de commandes
- **[Associer un écran](./pairing-a-screen.md)** - Afficher le code sur le téléviseur et l'associer dans FreePlay Admin
- **[Gérer les écrans et les groupes](./managing-screens.md)** - Consulter l'état et les téléchargements, et organiser les écrans en groupes
- **[Connecter les fournisseurs et créer des listes de lecture](./building-playlists.md)** - Relier des sources de contenu et créer des boucles d'images et de vidéos
- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Décider ce qui est diffusé et quand, et ce qui se passe lorsque le contenu se termine plus tôt
- **[Lecture programmée sur le téléviseur](./scheduled-playback.md)** - Ce que fait le téléviseur de lui-même, et comment utiliser la télécommande pendant la lecture
