---
title: "Lire la Bible sur B1.church"
sidebar_label: "Bible"
description: "Lisez les Écritures dans le lecteur biblique de B1.church, avec des commandes de livre, de chapitre et de traduction, et une page Bible pour la lecture quotidienne."
---

# Bible

<div class="article-intro">

B1.church comprend un lecteur biblique intégré afin que vous puissiez lire les Écritures sans quitter le site. Le lecteur est intégré directement dans la page, ce qui vous donne un accès rapide à n'importe quel passage, à côté de vos autres outils d'église.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Aucune connexion n'est nécessaire pour utiliser le lecteur biblique. La page Bible est accessible à tous.
- Votre église doit avoir ajouté une page Bible à la navigation de son site.

</div>

## Lire la Bible {#reading-the-bible}

1. Accédez à la page **Bible** depuis la navigation du site de votre église.
2. Le lecteur s'ouvre par défaut sur la Genèse 1, ou sur le passage indiqué dans le lien.
3. Utilisez les commandes de navigation du lecteur pour passer à un autre livre, chapitre ou verset.

Le lecteur biblique est fourni par **YouVersion** et vous donne accès à un large choix de traductions bibliques dans de nombreuses langues.

## Naviguer dans les passages {#navigating-passages}

Le lecteur intégré propose des commandes pour parcourir les Écritures. Vous pouvez :

- Parcourir un livre précis de la Bible
- Aller directement à un chapitre donné
- Faire défiler les versets d'un chapitre
- Changer de traduction biblique à l'aide du sélecteur de version
- Sur le site web de votre église, utiliser les boutons **Chapitre précédent** et **Chapitre suivant** au-dessus du texte pour parcourir un livre

Le lecteur occupe toute la zone de contenu de la page, vous offrant un espace confortable pour lire.

:::tip
Dans le portail des membres (`/mobile/bible`), le livre, le chapitre et la traduction que vous avez sélectionnés sont mémorisés sur cet appareil, de sorte que le lecteur se rouvre là où vous vous étiez arrêté. Le lecteur du site web commence à la Genèse 1, sauf si le lien indique un passage (voir [Créer un lien vers un passage](#linking-to-a-passage)).
:::

Si le lecteur ne parvient pas à se charger, la page le signale et propose un bouton pour lire sur Bible.com à la place. Le portail des membres affiche le message « Le lecteur intégré n'a pas pu se charger. Vous pouvez toujours ouvrir la Bible dans votre navigateur. » avec les boutons **Ouvrir Bible.com** et **Ouvrir Biblia.com**, suit le thème clair ou sombre de l'application, et commence au chapitre 1 lorsqu'on choisit un nouveau livre.

:::tip
Vous pouvez ajouter la page Bible à vos favoris dans votre navigateur pour y revenir rapidement lors de votre lecture quotidienne. Associez-la au [Verset du jour](./verse-of-the-day.md) pour une inspiration quotidienne tirée des Écritures.
:::

## Créer un lien vers un passage {#linking-to-a-passage}

Vous pouvez créer un lien direct vers un passage depuis une page, un sermon, un événement ou une liste de versets à mémoriser. Ajoutez le passage à la fin du lien de la page Bible :

- Site web : `https://yourchurch.b1.church/bible?book=REV&chapter=21&verse=5-7`
- Portail des membres : `https://yourchurch.b1.church/mobile/bible?book=JHN&chapter=3&verse=16`

| Partie | Ce qu'elle fait |
| --- | --- |
| `book` | Le code à trois caractères du livre, tiré du tableau ci-dessous, comme `REV` ou `1CO`. |
| `chapter` | Le numéro du chapitre. Sans lui, le lecteur s'ouvre au chapitre 1. |
| `verse` | Facultatif. Un verset (`16`) ou une plage (`5-7`). Le lecteur fait défiler la page jusqu'au premier verset et met la plage en évidence. |
| `version` | Facultatif. Le numéro de traduction YouVersion, le nombre qui suit `/bible/` dans un lien Bible.com (par exemple `59` dans `bible.com/bible/59/REV.21.ESV`). Sans lui, le site web utilise sa traduction par défaut et le portail des membres conserve celle du membre. |

Dans le portail des membres, un passage ouvert par lien devient aussi le dernier passage lu par le membre sur cet appareil.

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| GEN Genèse | EXO Exode | LEV Lévitique | NUM Nombres | DEU Deutéronome | JOS Josué |
| JDG Juges | RUT Ruth | 1SA 1 Samuel | 2SA 2 Samuel | 1KI 1 Rois | 2KI 2 Rois |
| 1CH 1 Chroniques | 2CH 2 Chroniques | EZR Esdras | NEH Néhémie | EST Esther | JOB Job |
| PSA Psaumes | PRO Proverbes | ECC Ecclésiaste | SNG Cantique des cantiques | ISA Ésaïe | JER Jérémie |
| LAM Lamentations | EZK Ézéchiel | DAN Daniel | HOS Osée | JOL Joël | AMO Amos |
| OBA Abdias | JON Jonas | MIC Michée | NAM Nahum | HAB Habacuc | ZEP Sophonie |
| HAG Aggée | ZEC Zacharie | MAL Malachie | MAT Matthieu | MRK Marc | LUK Luc |
| JHN Jean | ACT Actes | ROM Romains | 1CO 1 Corinthiens | 2CO 2 Corinthiens | GAL Galates |
| EPH Éphésiens | PHP Philippiens | COL Colossiens | 1TH 1 Thessaloniciens | 2TH 2 Thessaloniciens | 1TI 1 Timothée |
| 2TI 2 Timothée | TIT Tite | PHM Philémon | HEB Hébreux | JAS Jacques | 1PE 1 Pierre |
| 2PE 2 Pierre | 1JN 1 Jean | 2JN 2 Jean | 3JN 3 Jean | JUD Jude | REV Apocalypse |

## Disponibilité {#availability}

La page Bible est une fonctionnalité de contenu intégrée à B1.church. Si vous ne voyez pas de lien **Bible** dans la navigation de votre église, l'administrateur de votre église ne l'a peut-être pas ajouté au menu du site. Contactez l'administrateur de votre église pour le demander.
