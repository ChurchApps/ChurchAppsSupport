---
title: "Téléchargements et stockage"
description: "Voyez ce que FreePlay a enregistré sur une télévision, lisez ou supprimez des téléchargements depuis Paramètres, et découvrez comment FreePlay libère lui-même de l'espace lorsque le stockage manque."
---

# Téléchargements et stockage

<div class="article-intro">

Tout ce que FreePlay lit hors connexion se trouve dans le stockage de la télévision. L'écran **Téléchargements** sous **Paramètres** répertorie les leçons et les dossiers que vous avez enregistrés, vous permet de les relire sans connexion et de les supprimer pour libérer de l'espace. FreePlay supprime aussi lui-même les anciens téléchargements lorsque l'appareil est plein.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez FreePlay et lancez-le. Voir [Premiers pas](./index.md)
- Téléchargez d'abord un élément, par exemple une leçon d'un fournisseur. Voir [Parcourir et télécharger du contenu](../content-providers/browsing-content.md)

</div>

## Ouvrir l'écran Téléchargements

1. Ouvrez **Paramètres** en bas de la barre latérale.
2. Sélectionnez **Téléchargements** (la ligne indique **Lire ou supprimer le contenu enregistré sur cet appareil**).

L'écran **Téléchargements** affiche une grille de cartes, trois par ligne. Chaque carte comporte une image de couverture (ou une icône de téléchargement lorsqu'il n'y a pas d'image), un titre, et une description lorsqu'il en existe une. Le téléchargement le plus récent figure en premier.

Si rien n'a été enregistré sur cette télévision, l'écran indique **Aucun téléchargement pour l'instant**.

## Ce qui figure ici

L'écran Téléchargements répertorie le contenu que vous avez enregistré volontairement :

- **Téléchargements des fournisseurs** - Une leçon ou un dossier que vous avez téléchargé avec le bouton **Télécharger** d'un fournisseur de contenu
- **Plans** - Le plan de service en cours, téléchargé en [Mode Plan](../plan-mode/index.md)

Deux types de fichiers enregistrés sont gérés ailleurs et n'apparaissent pas dans cette liste :

- **Contenu programmé** - Fichiers qu'une télévision en [Mode programmé](../scheduled-mode/index.md) télécharge pour son calendrier. FreePlay les ajoute et les retire lui-même au fur et à mesure que le calendrier change
- **Diapositives d'annonces** - Gérées depuis les **Paramètres du fournisseur**. Voir [Annonces](../content-providers/announcements.md)

:::info
FreePlay vérifie chaque téléchargement à l'ouverture de l'écran. Si certains fichiers d'un téléchargement sont absents du stockage, ce téléchargement disparaît de la liste. Téléchargez-le de nouveau depuis le fournisseur pour le récupérer.
:::

## Lire un téléchargement

1. Mettez une carte en surbrillance avec votre télécommande et appuyez sur **Select**.
2. Le lecteur s'ouvre et lit le contenu depuis le stockage ; cela fonctionne donc sans connexion Internet.
3. Appuyez sur **Back** (Retour) pour revenir à l'écran **Téléchargements**.

Voir [Lecture du contenu](../content-providers/playing-content.md) pour les commandes de la télécommande pendant la lecture.

## Supprimer un téléchargement

1. Mettez en surbrillance la carte que vous voulez retirer. Une icône de corbeille apparaît dans son coin supérieur droit.
2. Déplacez-vous jusqu'à l'icône de corbeille et appuyez sur **Select**. Vous pouvez aussi maintenir **Select** enfoncé sur la carte.
3. Les fichiers du téléchargement sont supprimés immédiatement et la carte disparaît. Il n'y a pas d'étape de confirmation.

Une leçon supprimée peut être téléchargée de nouveau depuis son fournisseur à tout moment.

## Comment FreePlay libère lui-même de l'espace

Lorsque l'espace libre descend sous environ 500 Mo, FreePlay supprime les téléchargements que vous n'avez pas lus depuis le plus longtemps, jusqu'à ce qu'environ 1 Go soit de nouveau libre. Il retire des leçons entières, jamais la moitié d'une leçon, et il ne supprime jamais la leçon qu'il est en train de télécharger.

Cette vérification s'exécute à chaque nouveau téléchargement lancé par FreePlay, y compris lorsqu'une télévision en Mode programmé récupère le contenu de son calendrier. Une télévision associée à un calendrier peut donc vider d'anciens téléchargements de fournisseurs pour faire de la place à ce qui est programmé.

:::warning
Une télévision en Mode programmé cesse de télécharger le contenu du calendrier lorsque moins d'environ 300 Mo sont libres et qu'aucun autre élément ne peut être retiré. Dans FreePlay Admin, un tel écran affiche **N fichiers manquants**. Supprimez les téléchargements dont vous n'avez plus besoin, ou passez à un appareil disposant de plus de stockage. Voir [Choisir un appareil](./choosing-a-device.md).
:::

## Vérifier l'espace libre

FreePlay n'affiche pas les données de stockage sur la télévision. Les paramètres de votre appareil les affichent, par exemple sous **Paramètres > Mon Fire TV > À propos** sur un Fire TV.

Pour une télévision associée à un calendrier, FreePlay Admin affiche aussi le stockage. Ouvrez l'écran depuis la page **Écrans** et regardez **Stockage** dans la section **Appareil**, qui indique **N Go libres**. Voir [Gérer les écrans et les groupes](../scheduled-mode/managing-screens.md).

## Articles connexes

- **[Parcourir et télécharger du contenu](../content-providers/browsing-content.md)** - Télécharger des leçons avant le dimanche
- **[Choisir un appareil](./choosing-a-device.md)** - Pourquoi la taille du stockage compte lors de l'achat d'un appareil
- **[Lecture programmée sur le téléviseur](../scheduled-mode/scheduled-playback.md)** - Comment une télévision associée télécharge la semaine à venir
