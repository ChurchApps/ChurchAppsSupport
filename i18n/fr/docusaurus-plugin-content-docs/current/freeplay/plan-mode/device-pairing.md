---
title: "Coupler votre appareil"
description: "Appairer une TV FreePlay à un type de plan dans B1 Admin avec le code à quatre lettres affiché, puis télécharger les médias pour le mode Plan."
---

# Coupler votre appareil

<div class="article-intro">

Pour utiliser le mode Plan, vous couplez votre téléviseur à un type de plan dans B1 Admin. FreePlay affiche un court code de couplage sur le téléviseur. Vous saisissez ce code dans B1 Admin et choisissez le type de plan à suivre ; le téléviseur reçoit alors automatiquement le contenu de ce plan chaque semaine.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Installez et lancez FreePlay. Voir [Démarrer](../getting-started/index.md)
- Ayez accès à **B1 Admin** sur un ordinateur ou un téléphone pour effectuer le couplage

</div>

## Générer le code de couplage

1. Sur le téléviseur, ouvrez **Paramètres** en bas de la barre latérale.
2. Sélectionnez **Coupler à un calendrier**.
3. FreePlay affiche un code de couplage de quatre lettres en gros caractères, à côté d'un code QR.
4. Sous le code, un indicateur **En attente de confirmation** clignotant indique que FreePlay attend que vous terminiez le couplage.

Le même code fonctionne pour le [mode programmé](../scheduled-mode/index.md) dans FreePlay Admin et pour le mode Plan dans B1 Admin. Le code QR et l'adresse **freeplay.church/pair** affichés à l'écran ouvrent FreePlay Admin. Pour le mode Plan, ignorez-les et saisissez le code dans B1 Admin comme décrit ci-dessous.

## Saisir le code dans B1 Admin

1. Dans B1 Admin, allez dans **Profil** > **Appareils** et cliquez sur **Ajouter un écran**.
2. Saisissez les quatre lettres affichées sur le téléviseur dans **Code de couplage**.
3. Sous **Afficher les plans pour**, choisissez le type de plan que cet écran doit suivre, par exemple « Culte du dimanche ».
4. Enregistrez.

FreePlay vérifie toutes les quelques secondes si le couplage est terminé. Une fois que B1 Admin l'a confirmé, le téléviseur affiche **Connecté !** et passe à l'écran de téléchargement du plan.

## Télécharger le contenu du plan

Après le couplage, FreePlay charge le plan en cours pour ce type de plan. Il affiche :

- Le nom du plan et la date du culte
- Le nom de la leçon, si le plan comprend du contenu de leçon
- Un indicateur de progression affichant **Téléchargement de l'élément X sur Y**

Lorsque tous les fichiers multimédias sont téléchargés, le bouton **Démarrer le plan** apparaît. Appuyez sur **OK** de votre télécommande pour lancer la diffusion.

:::tip
Le plan est actualisé automatiquement toutes les heures tant que cet écran est ouvert, et à nouveau à chaque démarrage de FreePlay. Si quelqu'un met à jour le plan dans la journée, FreePlay récupère les modifications seul. Consultez [Lecture du plan du jour](./playing-todays-plan.md) pour le reste de cet écran.
:::

Si le téléviseur ne peut pas accéder à Internet, FreePlay affiche à la place **Hors ligne : l'accès à Internet est actuellement indisponible**. Lorsque le plan a déjà été téléchargé, un bouton **Démarrer** vous permet de le lire malgré tout.

## Si le couplage échoue

Si FreePlay ne parvient pas à générer un code de couplage (par exemple à cause d'un problème réseau), un message d'erreur s'affiche avec un bouton **Réessayer**. Vérifiez que le téléviseur est connecté à Internet, puis réessayez.

:::warning
Les codes de couplage expirent au bout de 15 minutes. FreePlay affiche automatiquement un nouveau code lorsque l'ancien expire, et vous pouvez sélectionner **Générer un nouveau code** à tout moment. Si le code que vous avez saisi ne fonctionne pas, utilisez celui qui est affiché sur le téléviseur en ce moment.
:::

## Articles connexes

- **[Vue d'ensemble du mode Plan](./index.md)** -- En quoi le mode Plan diffère du mode programmé
- **[Lecture du plan du jour](./playing-todays-plan.md)** -- Démarrer le plan, le maintenir à jour et désactiver le mode Plan
- **[Coupler un écran](../scheduled-mode/pairing-a-screen.md)** -- Coupler le même téléviseur à un calendrier dans FreePlay Admin à la place
- **[Lecture du contenu](../content-providers/playing-content.md)** -- Commandes du lecteur pour la lecture d'un plan
