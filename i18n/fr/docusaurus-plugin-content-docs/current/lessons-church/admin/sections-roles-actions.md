---
title: "Créer le contenu d'un lieu"
description: "Ajoutez des sections, des rôles et des actions Dire, Faire, Lecture, Téléchargement, Note ou Module complémentaire à un lieu de Lessons.church, copiez des sections entre les lieux et joignez des médias aux actions Lecture."
---

# Créer le contenu d'un lieu

<div class="article-intro">

Un lieu est une version d'une leçon adaptée à une tranche d'âge, et son contenu est un arbre de sections, de rôles et d'actions. Cette page est celle où vous rédigez la leçon proprement dite : ce que dit l'animateur, ce que font les enfants, quelle vidéo est lue. Elle s'ouvre depuis l'onglet **Lieux** d'une leçon dans la **Gestion des programmes**.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Créez la leçon](./managing-lessons.md) et ajoutez-y au moins un lieu
- Téléversez d'abord, sous l'onglet **Fichiers**, les vidéos, diapositives ou documents à imprimer que la leçon utilisera, afin qu'ils soient disponibles au moment d'ajouter des actions Lecture (voir [Gérer les fichiers et médias](./managing-files.md))

</div>

## Ouvrir la page du lieu

1. Dans **Admin**, sélectionnez le programme, cliquez sur l'étude, puis sur la leçon pour ouvrir son panneau.
2. Cliquez sur l'onglet **Lieux**, puis sur le nom du lieu.
3. Le titre de la page indique la leçon et le lieu (par exemple « Leçon 1 : Élémentaire »). La zone **Structure de la leçon** liste les sections, avec leurs rôles en retrait dessous et les actions de chaque rôle en dessous.

Cliquez sur une section, un rôle ou une action pour ouvrir son formulaire de modification au-dessus de l'arbre.

## Comment les éléments s'articulent

- **Section** -- Un bloc du temps de classe, comme « Accueil », « Louange », « Récit biblique » ou « Petit groupe ». Les sections apparaissent sous forme de cartes sur la page de la leçon et sous forme d'onglets dans l'application B1.
- **Rôle** -- Qui agit au sein d'une section, comme « Animateur », « Accueillant » ou « Animateur de petit groupe ». Les rôles regroupent les actions qui se trouvent dessous et en fixent l'ordre. Les noms de rôles ne sont pas imprimés sur la page publique de la leçon ni dans l'application B1 ; les églises les voient sur la page **Personnaliser la leçon**, où elles peuvent retirer d'un coup toutes les actions d'un rôle. Lorsque c'est important, formulez clairement dès les premiers mots d'une action Dire ou Faire qui agit.
- **Action** -- Une consigne. Son **Type d'action** détermine la façon dont elle est présentée et si elle comporte un média.

Chaque niveau a un numéro d'**Ordre**. Les numéros les plus petits viennent en premier. Les nouveaux éléments reçoivent automatiquement le numéro suivant.

## Ajouter une section

1. Cliquez sur le bouton **+** dans l'en-tête de la page et choisissez **Créer une nouvelle section**.
2. Remplissez le formulaire **Créer une section** :
   - **Ordre** -- Position parmi les sections du lieu.
   - **Nom de la section** -- Obligatoire. Gardez-le court ; il devient une étiquette d'onglet sur les téléphones.
   - **Matériel nécessaire** -- Facultatif. Affiché sous la forme **Matériel :** sous le nom de la section pour que les bénévoles puissent rassembler les fournitures.
3. Cliquez sur **Enregistrer**. Un formulaire **Créer un rôle** s'ouvre aussitôt pour la nouvelle section.

Pour modifier une section plus tard, cliquez sur son nom dans l'arbre. Le formulaire de modification comporte les mêmes champs, ainsi qu'un bouton de suppression (corbeille).

## Copier une section depuis un autre lieu

Si le lieu de la maternelle a besoin du même bloc « Louange » que le lieu élémentaire, copiez-le au lieu de le ressaisir.

1. Cliquez sur le bouton **+** dans l'en-tête et choisissez **Copier une section existante**.
2. Dans **Copier la section depuis**, choisissez le **Lieu** source (un autre lieu de cette leçon) et la **Section** à copier.
3. Cliquez sur **Copier la section**. La section, ses rôles et ses actions sont dupliqués dans ce lieu.

## Ajouter un rôle

1. Cliquez sur l'icône **Ajouter un rôle** (+) sur une ligne de section, ou enregistrez une nouvelle section.
2. Saisissez l'**Ordre** et le **Nom du rôle** (par exemple « Animateur »).
3. Cliquez sur **Enregistrer**. Un formulaire **Créer une action** s'ouvre pour le nouveau rôle.

Les rôles sont propres à chaque section. Une leçon qui comporte un « Animateur » dans chaque section a donc un rôle Animateur dans chacune d'elles.

## Ajouter des actions

1. Cliquez sur l'icône **Ajouter une action** (+) sur une ligne de rôle.
2. Choisissez le **Type d'action** :

   | Type | Ce que voient les bénévoles | Contenu |
   |---|---|---|
   | **Dire** | Un texte de type bulle de dialogue à lire ou à reformuler | Texte Markdown |
   | **Faire** | Une consigne ou une activité | Texte Markdown |
   | **Note** | Un contexte ou un rappel, non lu à voix haute | Texte Markdown |
   | **Lecture** | Un élément média cliquable qui ouvre une vidéo ou une diapositive, et une diapositive en mode Présentateur | Un fichier choisi dans **Ressource** |
   | **Téléchargement** | Rien dans la section ; l'ensemble de fichiers qui contient le fichier est proposé dans la liste **Téléchargements** du lieu | Un fichier choisi dans **Ressource** |
   | **Module complémentaire** | Se lit comme une action Lecture | Un élément de la bibliothèque partagée des [modules complémentaires](./managing-add-ons.md) |

3. Pour **Dire**, **Faire** et **Note**, saisissez le contenu dans l'éditeur Markdown. Le contenu est obligatoire.
4. Pour **Lecture** et **Téléchargement**, choisissez une **Ressource**. La liste est regroupée sous **Leçon**, **Étude** et **Programme** et comprend à la fois les ressources téléversées et les vidéos externes (Vimeo). Si la ressource comporte des éléments (diapositives individuelles), une liste déroulante **Élément** apparaît ; choisissez une diapositive ou laissez sur **Tous** pour lire chaque élément dans l'ordre. Le texte affiché de l'action est rempli à partir du nom de la ressource ; vous pouvez le modifier.
5. Pour **Module complémentaire**, choisissez le **Module complémentaire**. Son nom devient le texte affiché.
6. Cliquez sur **Enregistrer**. Un autre formulaire **Créer une action** s'ouvre pour vous permettre de continuer à ajouter au même rôle ; cliquez sur **Annuler** lorsque vous avez terminé.

:::tip
Lessons.church convertit les actions en types en minuscules (`say`, `do`, `note`, `play`) dans le flux public, et les actions Module complémentaire deviennent `play`. Les actions Téléchargement n'apparaissent pas du tout dans la section ; elles alimentent seulement la liste Téléchargements.
:::

## Réordonner et supprimer

- Modifiez le champ **Ordre** de n'importe quel élément puis enregistrez pour le déplacer. Les numéros n'ont pas besoin de se suivre.
- Ouvrez un élément et cliquez sur le bouton de suppression (corbeille) pour le retirer. Supprimer une section retire ses rôles et ses actions.

## Publier les modifications

Les pages publiques des leçons sont mises en cache. Après une modification, cliquez sur **Vider le cache** dans l'en-tête de la page pour que le changement apparaisse immédiatement sur lessons.church. L'enregistrement d'un élément vide aussi le cache automatiquement.

## Articles connexes

- [Gérer les leçons](./managing-lessons.md) -- Détails des leçons et lieux
- [Gérer les fichiers et médias](./managing-files.md) -- Téléverser les fichiers qu'utilisent les actions Lecture et Téléchargement
- [Gérer les modules complémentaires](./managing-add-ons.md) -- Chants de louange et jeux partagés pour les actions Module complémentaire
- [Consulter les leçons](../browsing/viewing-lessons.md) -- L'apparence du lieu terminé pour une église
