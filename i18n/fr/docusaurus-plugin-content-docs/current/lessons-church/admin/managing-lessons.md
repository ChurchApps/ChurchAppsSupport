---
title: "Gestion des leçons"
description: "Créez une leçon dans l'administration de Lessons.church avec son nom, son titre, son identifiant d'URL, sa description, le texte à emporter pour les parents et sa bande-annonce, puis ajoutez les lieux qui contiennent son contenu."
---

# Gestion des leçons

<div class="article-intro">

Les leçons sont les séances d'enseignement individuelles d'une étude. Chaque leçon représente ce qui se passe pendant une seule rencontre de classe. Ce guide couvre les détails et les lieux de la leçon ; les sections, les rôles et les actions à l'intérieur d'un lieu sont décrits dans [Créer le contenu d'un lieu](./sections-roles-actions.md).

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Créez un programme](./managing-programs.md) et [ajoutez-y une étude](./managing-studies.md)
- Vous devez disposer des autorisations d'administrateur pour Lessons.church (voir la [vue d'ensemble de l'administration](./index.md))

</div>

## Créer une leçon {#creating-a-lesson}

1. Ouvrez **Admin**, cliquez sur le programme, puis sur la carte de l'étude pour développer ses leçons.
2. Cliquez sur **Ajouter une leçon à cette étude**.
3. Remplissez le formulaire **Ajouter une leçon** :
   - **Image de la leçon** -- Cliquez sur la case pour téléverser et recadrer une miniature 16:9.
   - **En ligne** -- **Non** masque la leçon du site public ; **Oui** la publie.
   - **Ordre** -- Position dans l'étude.
   - **Nom de la leçon** -- Obligatoire. L'étiquette courte, généralement « Leçon 1 », « Leçon 2 », etc.
   - **Titre** -- Le titre descriptif, comme « Jésus nourrit 5 000 personnes ». Les cartes de leçon affichent les deux.
   - **URL Slug** -- Saisissez un identifiant et cliquez sur **Vérifier** avant d'enregistrer. L'adresse complète de la leçon s'affiche une fois la vérification effectuée. Si une autre leçon utilise déjà cet identifiant, un avertissement l'indique ; modifiez l'identifiant, ou appuyez de nouveau sur **Save** pour le conserver.
   - **Description** -- Texte de catalogue destiné aux enseignants qui parcourent Lessons.church. Affiché sur la carte de la leçon et sous le titre sur la page de la leçon.
   - **Texte à emporter pour les parents** -- Voir ci-dessous.
   - **URL d'intégration de la vidéo** -- Adresse d'intégration facultative de la bande-annonce.
4. Cliquez sur **Enregistrer**. La leçon apparaît dans la liste de l'étude ; cliquez à nouveau dessus pour ajouter des lieux.

## Texte à emporter pour les parents {#parent-take-home}

Chaque leçon comporte un groupe facultatif de champs **Texte à emporter pour les parents** sous la description. Ce sont ceux que voient les parents dans leur groupe B1 après la classe et sur la page publique de la classe. Il ne s'agit pas d'une deuxième description de la leçon.

| Champ | Rôle |
|---|---|
| **Idée principale** | Une phrase. « Dieu tient ses promesses. » |
| **Verset** | Référence du verset à mémoriser et court texte. |
| **Question** | Une question à poser pendant le trajet en voiture, sans PDF. |
| **Note facultative** | Un supplément (invitation à la prière, activité familiale). Markdown. Masqué lorsqu'il est vide. |

L'idée principale et une question comptent davantage qu'un aperçu. Laissez les quatre champs vides si vous n'avez rien à transmettre aux parents cette semaine ; rien ne s'affiche alors.

Ne mettez pas de texte destiné aux parents dans la **Description**. La description est un texte de catalogue pour les enseignants.

## Modifier ou supprimer une leçon {#editing-or-deleting-a-lesson}

Cliquez sur la ligne de la leçon pour ouvrir **Modifier la leçon**, modifiez n'importe quel champ, puis cliquez sur **Enregistrer**. Pour supprimer une leçon, cliquez sur le bouton **Supprimer la leçon** (corbeille) et confirmez.

## Comprendre la structure d'une leçon {#understanding-the-lesson-structure}

Chaque leçon est organisée en plusieurs couches :

- **Lieux** -- Différentes versions de la leçon pour différents groupes d'âge ou contextes. Par exemple, vous pourriez avoir un lieu « Prématernelle » et un lieu « Élémentaire » pour la même leçon. Les églises choisissent un lieu lorsqu'elles planifient.
- **Sections** -- Les segments d'un lieu, comme « Accueil », « Vidéo », « Récit biblique » et « Activité ». Les sections déterminent le déroulement du temps de classe.
- **Rôles et actions** -- Dans chaque section, vous attribuez des rôles (par exemple « Animateur » ou « Animateur de petit groupe ») et donnez à chaque rôle des actions précises.

## Ajouter un lieu {#adding-a-venue}

1. Ouvrez la leçon et cliquez sur l'onglet **Lieux** dans son panneau. (L'onglet est disponible une fois la leçon enregistrée.)
2. Cliquez sur **Ajouter un lieu**.
3. Saisissez l'**Ordre** et un **Nom du lieu** (par exemple « Prématernelle » ou « Élémentaire »), puis cliquez sur **Enregistrer**.
4. Le lieu apparaît dans la liste **Lieux**. Cliquez sur l'icône **Modifier le lieu** (crayon) pour le renommer, le réordonner ou le supprimer, ou cliquez sur le nom du lieu pour ouvrir sa page de structure et commencer à ajouter des sections. Voir [Créer le contenu d'un lieu](./sections-roles-actions.md).

## Fichiers au niveau de la leçon {#lesson-level-files}

Cliquez sur l'onglet **Fichiers** pour joindre les médias et documents imprimables de la semaine -- la vidéo d'enseignement, les diapositives, une fiche d'activité ou une page à colorier. Les fichiers joints ici sont proposés aux actions Lire et Télécharger de cette leçon, dans le groupe **Leçon**. Voir [Gérer les fichiers et les médias](./managing-files.md).

:::tip
Construisez votre leçon du point de vue du bénévole. Parcourez les sections et les actions dans l'ordre et demandez-vous si un bénévole qui en est à sa première fois pourrait suivre sans autre préparation.
:::

## Articles connexes {#related-articles}

- [Créer le contenu d'un lieu](./sections-roles-actions.md) -- Remplir un lieu de sections, de rôles et d'actions
- [Gérer les fichiers et les médias](./managing-files.md) -- Téléverser les vidéos et les documents imprimables de la leçon
- [Gérer les études](./managing-studies.md) -- Organiser les leçons en groupes d'étude
- [Statistiques](./statistics.md) -- Suivre l'utilisation de vos leçons
