---
title: "Jumeler votre appareil"
description: "Jumelez une TV FreePlay à un type de plan dans B1 Admin à l'aide d'un code de quatre lettres affiché à l'écran, puis téléchargez les médias du plan pour la lecture en mode plan."
---

# Jumeler votre appareil

<div class="article-intro">

Pour utiliser le mode plan, vous jumelez votre TV à un type de plan dans B1 Admin. FreePlay affiche un court code de jumelage sur la TV. Vous saisissez ce code dans B1 Admin et choisissez le type de plan à suivre ; la TV reçoit alors automatiquement le contenu de ce plan chaque semaine.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez FreePlay et lancez-le. Consultez [Premiers pas](../getting-started/index.md)
- Ayez accès à **B1 Admin** sur un ordinateur ou un téléphone pour terminer le jumelage

</div>

## Générer le code de jumelage

1. Sur la TV, ouvrez **Paramètres** en bas de la barre latérale.
2. Sélectionnez **Jumeler à un calendrier**.
3. FreePlay affiche un code de jumelage de quatre lettres en gros caractères, à côté d'un QR code.
4. Sous le code, un indicateur pulsant **En attente de confirmation** montre que FreePlay attend que vous terminiez le jumelage.

Le même code fonctionne pour le [mode planifié](../scheduled-mode/index.md) dans FreePlay Admin et pour le mode plan dans B1 Admin. Le QR code et l'adresse **freeplay.church/pair** affichés à l'écran ouvrent FreePlay Admin. Pour le mode plan, ignorez-les et saisissez le code dans B1 Admin comme décrit ci-dessous.

## Saisir le code dans B1 Admin

1. Dans B1 Admin, allez dans **Profil** > **Appareils** et cliquez sur **Ajouter un écran**.
2. Saisissez les quatre lettres affichées sur la TV dans **Code de jumelage**.
3. Sous **Afficher les plans pour**, choisissez le type de plan que cet écran doit suivre, par exemple « Culte du dimanche ».
4. Enregistrez.

FreePlay vérifie toutes les quelques secondes si le jumelage est terminé. Une fois que B1 Admin le confirme, la TV affiche **Connecté !** et passe à l'écran de téléchargement du plan.

## Télécharger le contenu du plan

Après le jumelage, FreePlay charge le plan en cours pour ce type de plan. Il affiche :

- Le nom du plan et la date du culte
- Le nom de la leçon, si le plan comprend du contenu de leçon
- Un indicateur de progression indiquant **Téléchargement de l'élément X sur Y**

Lorsque tous les fichiers médias sont téléchargés, le bouton **Démarrer le plan** apparaît. Appuyez sur **Sélectionner** sur votre télécommande pour lancer la lecture.

:::tip
Le plan s'actualise automatiquement toutes les heures tant que cet écran est ouvert, et à chaque démarrage de FreePlay. Si quelqu'un met à jour le plan dans la journée, FreePlay récupère les modifications de lui-même. Consultez [Lire le plan du jour](./playing-todays-plan.md) pour le reste de cet écran.
:::

Si la TV ne peut pas accéder à Internet, FreePlay affiche **Vous êtes hors ligne** et **L'accès à Internet est actuellement indisponible** à la place. Si le plan a été téléchargé plus tôt, un bouton **Lire le contenu téléchargé** vous permet de le lire quand même.

## En cas d'échec du jumelage

Si FreePlay ne peut pas générer de code de jumelage (par exemple à cause d'un problème réseau), un message d'erreur apparaît avec un bouton **Réessayer**. Assurez-vous que la TV est connectée à Internet, puis réessayez.

:::warning
Les codes de jumelage expirent au bout de 15 minutes. FreePlay affiche automatiquement un nouveau code lorsque l'ancien expire, et vous pouvez sélectionner **Générer un nouveau code** à tout moment. Si le code que vous avez saisi ne fonctionne pas, utilisez celui que la TV affiche actuellement.
:::

## Articles connexes

- **[Vue d'ensemble du mode plan](./index.md)** - En quoi le mode plan diffère du mode planifié
- **[Lire le plan du jour](./playing-todays-plan.md)** - Démarrer le plan, le maintenir à jour et désactiver le mode plan
- **[Jumeler un écran](../scheduled-mode/pairing-a-screen.md)** - Jumeler la même TV à un calendrier dans FreePlay Admin à la place
- **[Lire du contenu](../content-providers/playing-content.md)** - Commandes du lecteur pour la lecture de plan
