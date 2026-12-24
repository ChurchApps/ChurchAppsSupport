---
title: "Lire le plan du jour"
description: "Utilisez l'écran Plan du jour sur un téléviseur FreePlay : téléchargez le plan de service en cours, appuyez sur Démarrer le plan, comprenez comment il s'actualise et désactivez le mode Plan lorsque vous avez terminé."
---

# Lire le plan du jour

<div class="article-intro">

Une fois qu'un téléviseur suit un type de plan de B1 Admin, un élément **Plan du jour** apparaît en haut de la barre latérale. Il ouvre l'écran de téléchargement du plan, où FreePlay récupère les médias du plan en cours et où un bénévole appuie sur **Démarrer le plan** au début du cours. Cette page couvre cet écran, la façon dont le plan reste à jour, et comment cesser de suivre un plan.

</div>

## Vidéo de formation

<YouTube id="bmcNuFINZNs" title="Lire le plan du jour avec le mode Plan" next="Lecture planifiée sur le téléviseur" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Associez le téléviseur à un type de plan dans B1 Admin. Voir [Associer votre appareil](./device-pairing.md)
- Assurez-vous qu'un plan est planifié pour ce type de plan dans B1 Admin

</div>

## L'écran Plan du jour

Sélectionnez **Plan du jour** en haut de la barre latérale. FreePlay charge le plan en cours pour le type de plan du téléviseur et affiche :

- L'image de couverture du plan, si elle en a une
- Le **titre** du plan (ou **Plan de service** s'il n'en a pas) et sa **date de service**
- **Téléchargement de l'élément X sur Y** pendant que les fichiers du plan sont enregistrés sur le téléviseur
- Le bouton **Démarrer le plan** une fois tous les fichiers téléchargés
- Le numéro de version de FreePlay en petits caractères sous le plan

La barre latérale est masquée pendant que cet écran est ouvert afin que le plan occupe tout le téléviseur. Appuyez sur **Retour** pour l'afficher.

:::tip
FreePlay télécharge également le plan en cours en arrière-plan à chaque démarrage de l'application, de sorte que les fichiers sont généralement prêts avant que vous n'ouvriez **Plan du jour**.
:::

## Démarrer la lecture

1. Attendez que **Démarrer le plan** apparaisse.
2. Appuyez sur **Sélectionner** sur votre télécommande.
3. Le lecteur s'ouvre avec les éléments du plan dans l'ordre. Utilisez la télécommande comme décrit dans [Lire du contenu](../content-providers/playing-content.md). Appuyez sur **Haut** pour aller à n'importe quel élément, et sur **Retour** pour revenir à l'écran de téléchargement du plan.

## Comment le plan reste à jour

- Pendant que l'écran **Plan du jour** est ouvert, FreePlay vérifie à nouveau le plan toutes les heures et télécharge tout ce qui a changé.
- Chaque semaine, lorsque B1 Admin dispose d'un nouveau plan en cours pour le type de plan, le téléviseur le récupère automatiquement. Personne n'a besoin de réassocier le téléviseur.
- Les plans téléchargés sont aussi listés sous **Paramètres > Téléchargements**, afin que vous puissiez rejouer un plan ou le supprimer. Voir [Téléchargements et stockage](../getting-started/downloads-and-storage.md).

## Si le plan ne se charge pas

- Si le téléviseur a déjà un plan enregistré, il propose celui-ci avec la note **Impossible de vérifier la présence d'un plan plus récent. C'est celui enregistré sur ce téléviseur.**
- **Le plan n'a pas pu être chargé** avec **Vérifiez qu'un plan est planifié pour ce type de plan** signifie que B1 Admin n'a pas de plan en cours pour ce type de plan. Planifiez-en un, puis sélectionnez **Réessayer**.
- **Vous êtes hors ligne** (**L'accès à Internet est actuellement indisponible**) signifie que le téléviseur ne peut pas accéder à Internet. Si le plan a été téléchargé plus tôt, appuyez sur **Lire le contenu téléchargé** pour le lire quand même. Voir [Dépannage de FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## Connecter B1.Church comme fournisseur {#connecting-b1church-as-a-provider}

Le fournisseur de contenu B1.Church propose le même plan en cours sans le flux de code d'association :

1. Ouvrez **Paramètres > Fournisseurs** et sélectionnez **B1.Church**.
2. Suivez les étapes **Se connecter à B1.Church** à l'écran (scannez le code QR ou visitez l'adresse affichée, puis saisissez le code). Voir [Connexion aux fournisseurs](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Si l'approbation dans B1 Admin attribue aussi un type de plan à ce téléviseur, FreePlay affiche **Connecté !** et ouvre l'écran de téléchargement du plan. **Plan du jour** apparaît ensuite dans la barre latérale.

Une fois B1.Church connecté, son écran **Paramètres du fournisseur** comporte un commutateur **Téléchargement automatique du cours du jour** (*Utiliser ce fournisseur comme source du cours du jour et pré-télécharger les fichiers*). L'activer fait de B1.Church la source de **Plan du jour** et télécharge immédiatement le plan en cours. Ce commutateur n'apparaît que pour B1.Church, car c'est le seul fournisseur du téléviseur capable de fournir un plan.

## Désactiver le mode Plan

Il n'existe pas de bouton de dissociation pour le mode Plan sur le téléviseur ; la ligne **Associer à un calendrier** dans **Paramètres** continue d'afficher **Non associé** pendant que le téléviseur suit un plan. Pour cesser de suivre un plan :

- **Dans B1 Admin**, retirez l'écran de **Profil > Appareils**. Le téléviseur ne reçoit plus de plans pour ce type de plan.
- **Sur le téléviseur**, si B1.Church est connecté comme fournisseur, ouvrez **Paramètres > Fournisseurs > B1.Church** et désactivez **Téléchargement automatique du cours du jour**. FreePlay oublie le plan en cours et **Plan du jour** disparaît de la barre latérale.
- **Associez plutôt le téléviseur à un calendrier.** Un téléviseur associé à un calendrier s'ouvre toujours sur le lecteur planifié. Voir [Associer un écran](../scheduled-mode/pairing-a-screen.md).

## Articles connexes

- **[Associer votre appareil](./device-pairing.md)** - Associer le téléviseur à un type de plan avec le code de quatre lettres
- **[Lire du contenu](../content-providers/playing-content.md)** - Télécommandes pendant la lecture
- **[Planifier le calendrier](../scheduled-mode/scheduling-the-calendar.md)** - Lire le plan en cours à une heure définie, sans que personne n'appuie sur Démarrer
