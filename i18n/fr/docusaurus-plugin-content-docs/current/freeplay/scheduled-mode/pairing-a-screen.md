---
title: "Associer un écran"
description: "Associez une TV FreePlay à un calendrier dans FreePlay Admin à l'aide du code à quatre lettres affiché sur la TV, afin qu'elle diffuse le contenu planifié de manière autonome."
---

# Associer un écran

<div class="article-intro">

Pour placer une TV sur un calendrier, associez-la à **FreePlay Admin**. La TV affiche un code à quatre lettres. Vous saisissez ce code sur [admin.freeplay.church](https://admin.freeplay.church) et choisissez le calendrier qu'elle doit suivre. Vous ne le faites qu'une seule fois par TV.

</div>

## Vidéo de formation

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez et lancez FreePlay sur la TV. Voir [Premiers pas](../getting-started/index.md)
- Disposez d'un identifiant ChurchApps pour votre église afin de vous connecter à FreePlay Admin
- Facultatif : [créez une liste de lecture](./building-playlists.md) et [planifiez-la](./scheduling-the-calendar.md) au préalable, afin que la TV ait quelque chose à diffuser immédiatement

</div>

## Afficher le code sur la TV

1. Sur la TV, ouvrez **Paramètres** en bas de la barre latérale.
2. Sélectionnez **Associer à un calendrier**. La ligne affiche **Non associé** tant que la TV n'est pas associée.
3. L'écran **Associer cet écran à un calendrier** affiche un code QR et un code d'association à quatre lettres, avec le message **Scannez avec votre téléphone, ou rendez-vous sur freeplay.church/pair et saisissez ce code**.
4. Sous le code, **En attente de confirmation** clignote pendant que FreePlay attend que vous terminiez l'association.

Le code est valide pendant 15 minutes, et un compte à rebours affiché en dessous indique le temps restant. Lorsque le délai expire, FreePlay affiche automatiquement un nouveau code. Vous pouvez aussi sélectionner **Générer un nouveau code** pour en obtenir un autre, ou **Annuler** pour revenir aux Paramètres.

## Associer dans FreePlay Admin

1. Scannez le code QR avec votre téléphone, ou rendez-vous sur **freeplay.church/pair** depuis n'importe quel ordinateur ou téléphone. Connectez-vous si on vous le demande. FreePlay Admin ouvre le formulaire **Associer un écran** avec le code déjà rempli.
   - Vous pouvez aussi ouvrir le formulaire vous-même. Allez dans **Écrans** dans FreePlay Admin et cliquez sur **Associer un écran**.
2. Vérifiez le **Code d'association**. Ce sont les quatre lettres affichées sur la TV.
3. Saisissez un **Libellé** pour distinguer cette TV des autres, par exemple « Hall gauche ». Ce champ est facultatif.
4. Sous **Calendrier**, choisissez le calendrier que cette TV doit suivre. Plusieurs écrans peuvent partager un même calendrier. Pour en créer un nouveau, choisissez **＋ Nouveau calendrier…** et saisissez un **Nom du nouveau calendrier**. Si vous avez ouvert le formulaire depuis **Associer un écran** sur un calendrier, celui-ci est déjà sélectionné.
5. Sous **Mode**, laissez **Planifié** sélectionné. La TV diffusera son calendrier de manière autonome.
6. Cliquez sur **Associer**.

La TV affiche **Connecté !** puis **Chargement de votre programme...**. Elle télécharge ce qui est planifié et commence la lecture. Voir [Lecture planifiée sur la TV](./scheduled-playback.md).

:::info
Si FreePlay Admin affiche **Ce code ne correspond à aucune TV**, vérifiez le code affiché à l'écran. S'il a expiré, utilisez le nouveau code que la TV affiche actuellement.
:::

### Planifié ou manuel

Le paramètre **Mode** comporte deux options :

- **Planifié** -- Diffuse son calendrier de manière autonome. Personne n'a besoin d'appuyer sur Démarrer.
- **Manuel** -- Une personne parcourt et lance le contenu avec la télécommande de la TV, au lieu de suivre un calendrier. Un écran en mode manuel apparaît toujours dans votre liste **Écrans** (avec le champ **Calendrier** désactivé), et sur la TV il ouvre la bibliothèque du fournisseur connecté (ou l'écran **Fournisseurs**) au lieu du lecteur planifié. Passer un écran planifié en **Manuel** sous **Modifier** le retire du calendrier sans le dissocier de votre église.

Vous pouvez changer le mode d'un écran plus tard depuis **Modifier** sur la [page Écrans](./managing-screens.md).

## Associer à un plan de service à la place

Le code affiché sur l'écran **Associer cet écran à un calendrier** fonctionne aussi dans B1 Admin. Si vous le saisissez là-bas et choisissez un type de plan sous **Afficher les plans pour**, la TV suit ce type de plan en [Mode Plan](../plan-mode/index.md) au lieu d'un calendrier. Voir [Associer votre appareil](../plan-mode/device-pairing.md).

## Modifier ou dissocier depuis la TV {#changing-or-unpairing-from-the-tv}

Une fois la TV associée, la ligne **Associer à un calendrier** dans **Paramètres** affiche le nom du calendrier suivi. Sélectionnez la ligne pour ouvrir la boîte de dialogue **Cet écran suit** (par exemple **Cet écran suit Hall**), qui propose trois options :

- **Retour au programme** -- Ferme la boîte de dialogue et revient au lecteur planifié. L'association ne change pas.
- **Dissocier** -- Arrête de suivre un calendrier. FreePlay ouvre l'écran **Fournisseurs**.
- **Associer à un autre calendrier** -- Dissocie, puis affiche un nouveau code d'association pour que vous puissiez réassocier la TV.

:::warning
Dissocier supprime les fichiers que FreePlay a téléchargés pour ce calendrier.
:::

## Dissocier depuis FreePlay Admin

1. Allez dans **Écrans** et cliquez sur le libellé de l'écran.
2. Cliquez sur **Plus**, puis sur **Dissocier**.
3. Cliquez à nouveau sur **Dissocier** pour confirmer.

La TV revient à l'affichage d'un code d'association. Associez-la à nouveau quand vous le souhaitez.

## Articles connexes

- **[Gérer les écrans](./managing-screens.md)** - Renommer un écran, le déplacer vers un autre calendrier ou vérifier ses téléchargements
- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Décider ce que diffusent les écrans du calendrier
- **[Choisir un mode d'association](../getting-started/pairing-modes.md)** - Comparer le mode planifié, le mode plan et la navigation dans les fournisseurs par vous-même
