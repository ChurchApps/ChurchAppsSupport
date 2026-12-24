---
title: "Lecture planifiée sur la TV"
description: "Une TV FreePlay jumelée télécharge la semaine à venir et lit selon l'horloge, même hors ligne. Couvre le panneau d'informations, les boutons de la télécommande et l'épinglage d'une liste de lecture."
---

# Lecture planifiée sur la TV

<div class="article-intro">

Une fois qu'une TV est jumelée à un calendrier, FreePlay la fait fonctionner pour vous. Elle télécharge la semaine à venir, change de contenu aux heures prévues et continue de lire depuis son propre stockage si la connexion Internet est coupée. Un enseignant ou un bénévole peut toujours mettre en pause, passer et naviguer avec la télécommande de la TV.

</div>

## Vidéo de formation

<YouTube id="HZNTH9RD40I" title="Lecture planifiée sur la TV" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Jumeler la TV à un calendrier](./pairing-a-screen.md)
- [Placer du contenu sur le calendrier](./scheduling-the-calendar.md), ou définir une boucle par défaut pour le calendrier de l'écran

</div>

## Ce que fait la TV d'elle-même

- **S'ouvre directement sur le planning** - Lorsqu'une TV jumelée démarre FreePlay, elle va directement au lecteur planifié
- **Télécharge à l'avance** - FreePlay télécharge chaque fichier prévu pour les 7 prochains jours, ainsi que la boucle par défaut, et lit depuis ces téléchargements. La boucle par défaut et les trois jours suivants passent en premier
- **Lit selon l'horloge** - À chaque heure de début prévue, l'écran passe à ce contenu. Lorsque rien n'est prévu, il lit la boucle par défaut du calendrier
- **Vérifie les changements** - FreePlay vérifie dans FreePlay Admin les modifications du calendrier, des listes de lecture et des plans environ toutes les 5 minutes. Le contenu des fournisseurs tiers connectés est actualisé au démarrage de l'application, au réveil, toutes les 15 minutes pendant la lecture active d'un dossier de fournisseur planifié (comme un dossier de signalétique Dropbox), toutes les 4 heures lorsqu'elle est inactive ou lit des listes de lecture ou des plans, ou à la demande via **Synchroniser maintenant** dans FreePlay Admin. Elle télécharge tout nouveau fichier et supprime les fichiers qui ne figurent plus au calendrier
- **Continue lorsqu'un fournisseur est hors service** - Si un fournisseur de contenu ne peut pas être joint, le téléviseur continue de lire les fichiers qu'il possède déjà pour cet événement. Lorsqu'un fichier est remplacé sur Lessons.church ou ChurchApps, l'ancienne copie est lue jusqu'à ce que la nouvelle ait été téléchargée
- **Passe ce qui n'est pas encore prêt** - Un élément dont le fichier n'a pas fini de se télécharger est sauté jusqu'à son arrivée
- **Corrige les fichiers défectueux** - Si un fichier téléchargé ne peut pas être lu, FreePlay le retire de la rotation et le télécharge à nouveau
- **Rend compte** - Après chaque vérification, la TV indique à FreePlay Admin ce qu'elle lit, la quantité téléchargée et l'espace de stockage libre, ce qu'affiche la page **Écrans**

Une TV cesse de télécharger lorsque moins d'environ 300 Mo de stockage sont libres. Consultez [Téléchargements et stockage](../getting-started/downloads-and-storage.md).

Avant l'arrivée des premiers fichiers, l'écran affiche **Chargement du planning...** ou **Téléchargement de X fichiers sur Y**. Si rien n'est prévu et que le calendrier n'a pas de boucle par défaut, il affiche **Rien n'est prévu pour le moment. Ajoutez un événement ou une boucle par défaut à ce calendrier sur freeplay.church.**

## Le panneau d'informations

Appuyez sur **Retour** sur la télécommande pour ouvrir le panneau d'informations. Il se ferme automatiquement après environ 8 secondes, ou appuyez de nouveau sur **Retour** pour le fermer plus tôt. Le panneau affiche :

- **En haut à droite** - **Prêt jusqu'au** suivi d'une date lorsque tout ce qui précède cette date est téléchargé, ou **Téléchargement en cours** tant que des fichiers arrivent encore. En dessous, **N fichiers sur M téléchargés** et une barre de progression
- **En bas à gauche** - Le nom de ce qui est lu (ou **Boucle par défaut**), **élément X sur Y**, et **suivant :** le titre et l'heure de ce qui arrive ensuite
- **Dernière vérification** - Une ligne telle que **Planning vérifié il y a 3 min**, qui indique quand FreePlay a vérifié pour la dernière fois les modifications du planning

Le panneau comporte aussi trois boutons :

- **Garder ceci en lecture** - Garde le contenu actuel en boucle et ignore le calendrier. Sélectionnez **Reprendre le planning** pour revenir au planning. Une TV figée sur un élément cesse aussi de vérifier l'horloge, pensez donc à reprendre le planning une fois terminé
- **Parcourir le contenu** - Quitte le lecteur planifié et ouvre la bibliothèque de votre premier fournisseur connecté, ou l'écran **Fournisseurs** si aucun n'est connecté
- **Paramètres** - Ouvre les paramètres de FreePlay, où vous pouvez [dissocier ou jumeler à un autre calendrier](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

La lecture continue derrière le panneau.

:::tip
Pour revenir au planning après avoir parcouru le contenu, appuyez sur **Retour** sur la télécommande depuis l'écran **Fournisseurs**, ou ouvrez **Paramètres**, sélectionnez **Jumeler à un calendrier** et choisissez **Retour au planning**. Une TV jumelée revient aussi au lecteur planifié chaque fois que FreePlay repasse au premier plan, et elle s'ouvre toujours sur le lecteur planifié.
:::

## Télécommande

| Bouton de la télécommande | Action |
|---|---|
| **Sélectionner** (centre/OK) | Mettre en pause ou reprendre, comme **Lecture/Pause** |
| **Lecture/Pause** (ou **Pause** / **Lecture**) | Mettre en pause ou reprendre (fonctionne avec les boutons Lecture/Pause combinés ou séparés sur Google TV et les télécommandes HDMI-CEC). Une icône de lecture s'affiche pendant la pause |
| **Flèche droite** | Diapositive ou vidéo suivante |
| **Flèche gauche** | Diapositive ou vidéo précédente |
| **Flèche haut** | Ouvrir l'aperçu des diapositives pour passer à n'importe quelle diapositive |
| **Avance rapide** | Avancer de 10 secondes dans une vidéo |
| **Retour arrière** | Reculer de 10 secondes dans une vidéo |
| **Retour** | Fermer l'aperçu des diapositives ou le panneau d'informations, ou ouvrir le panneau d'informations |

Suivant et précédent restent dans le contenu en cours de lecture. Ils ne reviennent du dernier élément au premier que lorsque le planning est défini en boucle. Avance rapide et Retour arrière ne fonctionnent que pendant une vidéo. Ils ne font rien sur une diapositive.

### Aller à une diapositive

Appuyez sur **Haut** pour ouvrir l'aperçu des diapositives. Il affiche chaque élément de la liste de lecture ou de la leçon en cours, celui à l'écran étant marqué **LECTURE EN COURS**. Déplacez-vous vers celui souhaité et appuyez sur **Sélectionner** pour y aller directement, ou appuyez sur **Retour** pour le fermer. Les éléments dont les fichiers n'ont pas encore été téléchargés ne peuvent pas être atteints. L'élément à l'écran recommence depuis le début à la fermeture de l'aperçu.

Si **Afficher les titres des diapositives** est activé dans **Paramètres**, un bref bandeau de titre apparaît dans le coin supérieur gauche chaque fois qu'une nouvelle diapositive ou vidéo se charge. La première fois que vous ouvrez le lecteur planifié, une carte d'astuce de télécommande **Lecture planifiée** apparaît aussi brièvement en bas de l'écran.

## Leçons à rythme de l'enseignant

Lorsqu'un planning est défini sur **Rythme de l'enseignant**, les diapositives d'image ne passent pas à la suivante toutes seules. L'enseignant avance avec la **flèche droite**. Une vidéo se joue jusqu'à la fin puis passe à l'élément suivant.

Une leçon à rythme de l'enseignant reste à l'écran au-delà de son heure de fin prévue jusqu'à ce que la dernière vidéo se termine -- ou, si le dernier élément est une diapositive d'image, jusqu'à ce que l'enseignant appuie sur **flèche droite** pour la terminer. L'écran passe alors à ce qui est prévu ensuite. Cela évite qu'un cours qui dépasse soit coupé en plein milieu.

## Présenter depuis un navigateur {#presenting-from-a-browser}

Vous pouvez aussi lire le calendrier d'un écran dans un navigateur web. Dans FreePlay Admin, ouvrez l'écran depuis la page **Écrans** et cliquez sur **Présenter dans le navigateur**, ou cliquez sur **Présenter** dans la ligne de l'écran. Le navigateur suit le calendrier de l'écran de la même façon que la TV : il change de contenu aux heures prévues, boucle ou joue une seule fois selon le planning, et revient à la boucle par défaut du calendrier. Les leçons à rythme de l'enseignant attendent la touche **→** (ou le bouton Suivant), et la barre affiche **En pause sur la dernière diapositive** lorsque la dernière est atteinte.

Déplacez la souris pour afficher la barre de commandes. Elle indique **Suit le calendrier de Lobby left · suivant :** avec le nom et l'heure du prochain planning, et nomme l'élément à l'écran sous la forme **2 sur 8 — titre**. Elle comporte des boutons cliquables pour Précédent, Lecture/Pause, Suivant, Plein écran et Quitter, et se masque de nouveau après quelques secondes. Vous pouvez aussi utiliser **Espace** pour mettre en pause, **←** / **→** pour passer, **F** pour le plein écran, et **Échap** pour quitter. En diffusion via Internet, le navigateur ne télécharge pas à l'avance comme le fait la TV, il a donc besoin d'une connexion pendant toute la durée. S'il ne peut pas charger un événement, il affiche **Impossible de se connecter pour charger cet événement. Nouvel essai…** et réessaie toutes les 30 secondes. L'ordinateur reste éveillé pendant la présentation. Le contenu FreeShow ne se lit que sur un téléviseur.

## Articles connexes

- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Définir ce qui est lu et ce qui se passe lorsque cela se termine plus tôt
- **[Gérer les écrans](./managing-screens.md)** - Vérifier les téléchargements de chaque écran depuis FreePlay Admin
- **[Téléchargements et stockage](../getting-started/downloads-and-storage.md)** - Comment FreePlay libère de l'espace lorsqu'une TV se remplit
- **[Lire du contenu](../content-providers/playing-content.md)** - Contrôles du lecteur lorsque vous lisez vous-même du contenu
