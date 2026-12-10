---
title: "Téléchargements et stockage"
description: "Consultez ce que FreePlay a enregistré sur une TV, lisez ou supprimez les téléchargements depuis Paramètres, et découvrez comment FreePlay libère de l'espace seul lorsque le stockage est presque plein."
---

# Téléchargements et stockage

<div class="article-intro">

Tout ce que FreePlay lit hors ligne se trouve dans le stockage de la TV. L'écran **Téléchargements** sous **Paramètres** répertorie les leçons et dossiers que vous avez enregistrés, vous permet de les relire sans connexion et de les supprimer pour libérer de l'espace. FreePlay nettoie aussi les anciens téléchargements tout seul lorsque l'appareil est plein.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez FreePlay et lancez-le. Consultez [Premiers pas](./index.md)
- Téléchargez d'abord quelque chose, par exemple une leçon d'un fournisseur. Consultez [Parcourir et télécharger du contenu](../content-providers/browsing-content.md)

</div>

## Ouvrir l'écran Téléchargements

1. Ouvrez **Paramètres** en bas de la barre latérale.
2. Sélectionnez **Téléchargements** (la ligne indique **Lire ou supprimer le contenu enregistré sur cet appareil**).

L'écran **Téléchargements** affiche une grille de cartes, trois par ligne. Chaque carte comporte une image de couverture (ou une icône de téléchargement en l'absence d'image), un titre et une description lorsqu'il y en a une. Une leçon Lessons.church téléchargée affiche la couverture et le nom de la leçon, avec la classe en dessous. Le téléchargement le plus récent figure en premier.

Si rien n'a été enregistré sur cette TV, l'écran indique **Aucun téléchargement pour l'instant**.

## Ce qui figure ici

L'écran Téléchargements répertorie le contenu que vous avez enregistré volontairement :

- **Téléchargements des fournisseurs** - Une leçon ou un dossier que vous avez téléchargé avec le bouton **Télécharger** depuis un fournisseur de contenu
- **Plans** - Le plan de service actuel téléchargé en [mode plan](../plan-mode/index.md)

Deux types de fichiers enregistrés sont gérés ailleurs et n'apparaissent pas dans cette liste :

- **Contenu planifié** - Fichiers qu'une TV en [mode planifié](../scheduled-mode/index.md) télécharge pour son calendrier. FreePlay les ajoute et les supprime seul à mesure que le calendrier change
- **Diapositives d'annonces** - Gérées depuis les **Paramètres du fournisseur**. Consultez [Annonces](../content-providers/announcements.md)

:::info
FreePlay vérifie chaque téléchargement à l'ouverture de l'écran. Si certains fichiers d'un téléchargement sont absents du stockage, ce téléchargement est retiré de la liste. Téléchargez-le à nouveau depuis le fournisseur pour le récupérer.
:::

## Lire un téléchargement

1. Mettez en surbrillance une carte avec votre télécommande et appuyez sur **Sélectionner**.
2. Le lecteur s'ouvre et lit le contenu depuis le stockage, il fonctionne donc sans connexion Internet.
3. Appuyez sur **Retour** pour revenir à l'écran **Téléchargements**.

Consultez [Lire du contenu](../content-providers/playing-content.md) pour les commandes de la télécommande pendant la lecture.

## Supprimer un téléchargement

1. Mettez en surbrillance la carte que vous voulez retirer. Une icône de corbeille accompagnée de **Maintenir OK pour supprimer** apparaît dans son coin supérieur droit.
2. Appuyez sur **Sélectionner** (OK) et maintenez-le enfoncé sur la carte. Sur un écran tactile, vous pouvez aussi toucher la corbeille.
3. FreePlay vous demande de confirmer. Choisissez **Supprimer** pour effacer les fichiers du téléchargement, ou **Annuler** pour le garder. La carte disparaît une fois supprimée.

Une leçon supprimée peut être téléchargée à nouveau depuis son fournisseur à tout moment.

## Comment FreePlay libère de l'espace seul

Lorsque l'espace libre descend sous environ 500 Mo, FreePlay supprime les téléchargements que vous n'avez pas lus depuis le plus longtemps, jusqu'à ce qu'environ 1 Go soit de nouveau libre. Il supprime des leçons entières, jamais la moitié d'une leçon, et ne supprime jamais la leçon qu'il est en train de télécharger.

Cette vérification s'exécute à chaque fois que FreePlay démarre un nouveau téléchargement, y compris lorsqu'une TV en mode planifié récupère le contenu de son calendrier. Une TV jumelée à un calendrier peut donc effacer d'anciens téléchargements de fournisseurs pour faire de la place à ce qui est prévu.

:::warning
Une TV en mode planifié arrête de télécharger le contenu du calendrier lorsque moins d'environ 300 Mo sont libres et qu'aucun autre élément ne peut être retiré. Dans FreePlay Admin, un tel écran affiche **N fichiers manquants**. Supprimez les téléchargements dont vous n'avez plus besoin, ou passez à un appareil disposant de plus de stockage. Consultez [Choisir un appareil](./choosing-a-device.md).
:::

## Vérifier l'espace libre

FreePlay n'affiche pas les chiffres de stockage sur la TV. Les paramètres de votre appareil les indiquent, par exemple sous **Paramètres > Mon Fire TV > À propos** sur un Fire TV.

Pour une TV jumelée à un calendrier, FreePlay Admin affiche aussi le stockage. Ouvrez l'écran depuis la page **Écrans** et regardez **Stockage** dans la section **Appareil**, qui indique **N Go libres**. Consultez [Gérer les écrans](../scheduled-mode/managing-screens.md).

## Articles connexes

- **[Parcourir et télécharger du contenu](../content-providers/browsing-content.md)** - Téléchargez les leçons avant dimanche
- **[Choisir un appareil](./choosing-a-device.md)** - Pourquoi la taille du stockage compte lorsque vous achetez un appareil
- **[Lecture planifiée sur la TV](../scheduled-mode/scheduled-playback.md)** - Comment une TV jumelée télécharge la semaine à venir
