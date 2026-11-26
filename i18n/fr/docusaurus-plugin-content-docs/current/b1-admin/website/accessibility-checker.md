---
title: "Vérificateur d'accessibilité"
description: "Lancez la vérification d'accessibilité de l'éditeur de pages de B1 Admin pour repérer le texte de remplacement manquant, le faible contraste, l'ordre des titres et les liens vides avant de publier."
---

# Vérificateur d'accessibilité

<div class="article-intro">

L'éditeur de pages comprend une vérification d'accessibilité intégrée qui examine votre page pour repérer les problèmes les plus courants qui empêchent les visiteurs utilisant un lecteur d'écran ou ayant une basse vision de l'utiliser. Elle s'exécute sur le contenu de l'éditeur, vous indique la section à corriger et vous dit quoi modifier.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Ouvrez une page ou un bloc dans l'[éditeur de pages](./page-editor.md)
- Vous avez besoin de l'autorisation **Modifier le contenu** (content.edit)

</div>

## Lancer la vérification {#running-the-check}

1. Dans la barre d'outils de l'éditeur, cliquez sur l'icône **Vérifier l'accessibilité** (le personnage aux bras tendus, à droite de **Ajouter du contenu**). Lorsque la page comporte des problèmes, l'icône porte un badge orange indiquant le nombre, et son info-bulle affiche *N problèmes d'accessibilité à examiner*.
2. Le panneau **Accessibilité** s'ouvre à droite avec le sous-titre **Corrigez ces points avant de publier votre page**. La barre supérieure affiche les totaux sous la forme *N erreurs* et *N avertissements*.
3. Les problèmes sont regroupés sous **Page entière** (problèmes qui concernent la page dans son ensemble, comme un H1 manquant), puis sous **Section 1**, **Section 2**, et ainsi de suite, dans l'ordre de la page. Chaque problème affiche une étiquette de règle -- **Texte alternatif manquant**, **Contraste faible**, **Ordre des titres** ou **Texte de lien vide** -- et une phrase expliquant précisément ce qu'il faut corriger.
4. Cliquez sur l'icône **Afficher dans la page** (réticule) à côté du titre d'une section pour faire défiler l'éditeur jusqu'à cette section et la mettre en évidence.
5. Corrigez le problème dans les paramètres de la section ou de l'élément, puis cliquez sur **Enregistrer**. Le panneau revérifie la page au fur et à mesure ; lorsqu'il ne reste rien, il affiche **Aucun problème d'accessibilité détecté** avec la note *Les images ont un texte alternatif, les couleurs respectent les minimums de contraste, et les titres sont dans l'ordre.*

Cliquez sur le **X** dans l'en-tête du panneau pour le fermer. Le badge de l'icône de la barre d'outils continue d'afficher le nombre actuel pendant que vous modifiez.

## Ce qui est vérifié {#what-is-checked}

### Texte alternatif manquant (erreur) {#missing-alt-text-error}

Le texte alternatif est ce qu'un lecteur d'écran annonce à la place d'une image. La vérification signale :

- Un élément **Image**, **Texte avec photo** ou **Carte** qui comporte une photo mais une **Étiquette de la photo** vide. Message : *L'image n'a pas de texte alternatif. Ajoutez une description pour que les lecteurs d'écran puissent la transmettre.*
- Une photo de **Galerie** sans **Texte alternatif**. Message : *L'image 2 de la galerie n'a pas de texte alternatif.* (avec la position de la photo dans la galerie)

Pour corriger, ouvrez l'élément et décrivez l'image en une courte phrase -- ce qu'elle montre et pourquoi elle est là. Les photos de témoignages sont considérées comme décoratives et ne sont pas vérifiées.

### Contraste faible (avertissement) {#low-contrast-warning}

Le texte doit avoir un contraste suffisant avec son arrière-plan pour être lisible. Pour chaque section dont l'**Arrière-plan** est une couleur précise (une valeur hexadécimale comme `#336699`, et non une pastille de la palette), la vérification compare la **Couleur du texte** et la **Couleur des titres** de la section avec celui-ci. Tout rapport inférieur à 4,5:1 est signalé, par exemple *Le texte #EEEEEE sur l'arrière-plan #FFFFFF a un rapport de contraste de 1,17:1, inférieur au minimum de 4,5:1.*

Pour corriger, ouvrez les **Couleurs** de la section, choisissez une combinaison dans l'onglet **Suggérées** (ces associations sont choisies pour leur contraste), ou choisissez une couleur personnalisée plus foncée ou plus claire. Les sections qui utilisent des pastilles de la palette ou une image d'arrière-plan ne sont pas vérifiées ; assurez-vous donc vous-même qu'elles restent lisibles -- une **Couleur de superposition** foncée avec une **Opacité de l'arrière-plan** plus élevée aide le texte à se détacher sur les photos.

### Ordre des titres (avertissement) {#heading-order-warning}

Les titres donnent aux utilisateurs de lecteurs d'écran un plan de la page. La vérification lit les titres à l'intérieur des textes des éléments **Texte**, **Texte avec photo** et **Carte**, ainsi que des descriptions **Extensible**, dans l'ordre de la page, et signale :

- *Cette page n'a pas de titre H1. Ajoutez un titre de premier niveau comme titre de la page.* (listé sous **Page entière**)
- *Cette page comporte plus d'un titre H1. Utilisez un seul H1 comme titre de la page.*
- *Le niveau de titre passe de H2 à H4. Augmentez les niveaux de titre un à la fois.*

Pour corriger, ouvrez l'élément texte et modifiez le style de titre dans la barre d'outils de texte enrichi : un seul **Titre 1** pour le titre de la page, **Titre 2** pour chaque grande partie, **Titre 3** sous ceux-ci, et ainsi de suite. Les pages sans aucun titre ne sont pas signalées.

### Texte de lien vide (avertissement) {#empty-link-text-warning}

Un lien qui n'a rien à lire n'est annoncé que comme « lien ». La vérification signale :

- Un lien dans un texte enrichi sans texte, sans titre ni texte alternatif d'image à l'intérieur. Message : *Un lien n'a aucun texte lisible. Ajoutez du texte pour que son rôle soit clair.*
- Un **Lien de bouton** qui a une **URL** mais pas de **Texte**. Message : *Ce bouton mène à /visit mais n'a pas d'étiquette de texte.* (avec l'URL du bouton)
- Une **Carte** qui a une **URL de lien** mais pas de **Titre** ni de texte. Message : *Cette carte mène à /groups mais n'a ni titre ni texte.* (avec l'URL de la carte)

Pour corriger, donnez au bouton ou à la carte une étiquette qui indique où il mène (« Planifiez votre visite » plutôt que « Cliquez ici »), ou retirez le lien superflu du texte.

:::info
La vérification ne couvre que le contenu de vos pages. Votre barre de navigation, votre pied de page et les éléments qui affichent les données de l'église (sermons, groupes, calendriers) sont déjà conçus pour être accessibles. Pour les blocs, ouvrez le bloc dans l'éditeur et lancez la vérification à cet endroit.
:::

## Articles connexes {#related-articles}

- [Utiliser l'éditeur de pages](./page-editor.md) -- Où se trouve la vérification et comment modifier les sections et les éléments
- [Référence des éléments](./element-reference.md) -- Où se trouvent les champs de texte alternatif, de titre et de lien de chaque élément
- [Apparence](./appearance.md) -- Choisir une palette de couleurs du site avec des combinaisons lisibles
