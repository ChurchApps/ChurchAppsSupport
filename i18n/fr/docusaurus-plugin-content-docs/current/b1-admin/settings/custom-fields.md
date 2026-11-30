---
title: "Champs personnalisés"
description: "Suivez des informations supplémentaires sur les personnes dans B1 Admin, comme les dates d'expiration des vérifications d'antécédents ou les tailles de chandails, avec des champs personnalisés définis dans un pack de personnalisation, puis effectuez des recherches et des filtres sur ces champs."
---

# Champs personnalisés

<div class="article-intro">

Les **champs personnalisés** vous permettent de suivre vos propres informations sur chaque fiche de personne — des éléments pour lesquels B1 ne dispose pas de champ intégré, comme une date d'expiration de vérification d'antécédents, une taille de chandail ou l'état d'un cours de baptême. Vous définissez les champs de personne dans un [pack de personnalisation](./customizations.md), vous saisissez une valeur sur le profil de chaque personne, puis vous effectuez des recherches ou créez des listes à partir de ces champs. Cela remplace l'ancienne solution de contournement qui consistait à créer un formulaire de personne uniquement pour stocker une seule donnée personnalisée.

</div>

## Vidéo de formation

<YouTube id="yUfDEbp2HQ4" title="Champs personnalisés, modification en lot et exportation dans B1" next="Créer des groupes et ajouter des membres dans B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Les champs personnalisés ont été intégrés aux Personnalisations
B1 Admin ne dispose plus d'une section **Champs personnalisés** distincte dans les Paramètres ; la vidéo montre donc un ancien écran. Les champs de personne sont désormais définis dans la section **Personnalisations**, de la même manière que les champs des groupes, des fonds, des dons et des autres fiches. Les champs créés par votre église dans l'ancien écran ont été transférés pour vous, avec leurs valeurs, dans un pack nommé **Champs personnalisés des personnes**. Les anciens liens vers **/settings/custom-fields** ouvrent la section Personnalisations.
:::

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** pour ouvrir la page Paramètres, publier des packs de personnalisation et enregistrer la liste des titres. La saisie des valeurs sur une personne exige l'autorisation de modification des **Personnes**, et toute personne disposant de l'autorisation de consultation des Personnes peut voir les valeurs. Voir [Rôles et autorisations](./roles-permissions.md).
- Décidez ce que vous voulez suivre et quel type convient le mieux (texte, nombre, date, oui/non ou liste de choix) avant de commencer.

</div>

## Ouvrir les Personnalisations

Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), choisissez **Paramètres > Paramètres**, puis cliquez sur **Personnalisations** dans la liste de gauche pour atteindre cette section. Elle énumère les packs de personnalisation de votre église, avec la version de chaque pack, un interrupteur **Activé** et des boutons pour le modifier, consulter son historique, le télécharger ou le supprimer. Sous la liste se trouvent la carte **Titres** et l'interrupteur **Mode sécurisé**.

## Titres

La carte **Titres** de la section Personnalisations énumère les titres proposés dans la case **Titre** lorsqu'une personne est ajoutée ou modifiée, dans B1 Admin et dans l'application B1 (l'éditeur de profil et le formulaire d'inscription des visiteurs). La liste contient au départ : M., Mme, Mlle, Mme, Dr, Prof., Rév. et Pasteur.

1. Saisissez un titre dans **Nouveau titre** (jusqu'à 10 caractères), par exemple *Diacre* ou *Ancien*, puis cliquez sur **Ajouter le titre**.
2. Pour retirer un titre de la liste, cliquez sur le **×** de sa puce.
3. Cliquez sur **Enregistrer**. Un message *Titres enregistrés.* confirme la modification. Si vous ajoutez un titre déjà présent dans la liste, le message *Ce titre figure déjà dans la liste.* apparaît.

:::tip
La case Titre accepte toujours la saisie libre, de sorte que le personnel et les membres peuvent saisir un titre qui ne figure pas dans la liste. Retirer un titre de la liste ne modifie pas les personnes qui le possèdent déjà.
:::

## Ajouter ou modifier un champ

Les champs de personne se trouvent dans le JSON d'un pack, sous `objects.person.fields`. Chaque champ possède une `key` permanente, un `label` (le nom que voit le personnel) et un `type` :

| Type | Ce qu'il contient | Ancien type de champ personnalisé |
|---|---|---|
| `text` | Texte court libre | Zone de texte |
| `number` | Un nombre entier | Nombre entier |
| `decimal` | Un nombre pouvant comporter des décimales | Décimal |
| `date` | Une date du calendrier | Date |
| `boolean` | Une réponse oui ou non | Oui/Non |
| `select` | Une liste de choix (indiquez ses options dans `choices`) | Choix multiple |

Déclarer un champ ne fait que le créer. Le pack doit aussi placer le champ à l'endroit où il s'affiche (par exemple les détails à côté des coordonnées de la personne) et à l'endroit où il se modifie (le formulaire **Modifier** de la personne). [Personnalisations](./customizations.md) explique comment faire, avec des exemples complets que vous pouvez copier.

Pour ajouter un champ à ceux qui ont été transférés depuis l'ancien écran :

1. Dans la section Personnalisations, cliquez sur le bouton **Modifier le JSON** (crayon) du pack **Champs personnalisés des personnes**. Si votre église n'a jamais eu de champs personnalisés, cliquez plutôt sur **Ajouter un pack** et partez d'un pack de démarrage ou de l'un des exemples.
2. Ajoutez le champ dans `objects.person.fields`, puis ajoutez-le à l'emplacement `identity.details` de `person.overview` et à l'emplacement `custom.sections` de `person.edit`, de la même manière que les champs existants y sont listés.
3. Corrigez les erreurs affichées par l'éditeur (chacune indique l'endroit exact dans le JSON), puis cliquez sur **Publier**. Un message confirme la nouvelle version.

Pour renommer un champ, modifiez son `label`, et non sa `key` : les valeurs sont enregistrées par clé, donc une nouvelle clé commence vide.

:::tip
Vous n'avez pas besoin d'écrire le JSON vous-même. Cliquez sur **Télécharger .json** sur le pack, donnez le fichier et la page [Personnalisations](./customizations.md) à un assistant IA, puis décrivez le champ souhaité. Collez sa réponse dans l'éditeur, qui la vérifie avant toute publication.
:::

## Supprimer un champ

Supprimez le champ du pack (ainsi que les emplacements où il est affiché), puis publiez. Le champ est archivé : il disparaît des profils, des formulaires et de la recherche, mais ses valeurs enregistrées sont conservées. La suppression d'un pack entier fonctionne de la même manière : les champs définis uniquement par ce pack sont archivés, et leurs valeurs sont conservées. Chaque pack conserve son historique de versions, de sorte que **Historique / Restaurer** permet de revenir à une version antérieure.

## Saisir des valeurs pour une personne

Chaque champ s'affiche à l'endroit où son pack le place. Les champs transférés depuis l'ancien écran Champs personnalisés se trouvent avec les informations intégrées de la fiche de chaque personne.

1. Ouvrez la fiche d'une personne dans **Personnes**.
2. Cliquez sur le bouton **Modifier** à gauche du profil, sous les coordonnées de la personne.
3. Faites défiler jusqu'au bas du formulaire de modification et saisissez une valeur pour chaque champ. Chaque champ affiche le contrôle correspondant à son type : un sélecteur de date pour les champs date, un choix oui/non pour les champs oui/non, une liste de choix pour les champs à liste, etc.
4. Cliquez sur **Enregistrer**. Les valeurs de vos champs personnalisés sont enregistrées avec le reste des informations de la personne.

De retour sur le profil, tout champ ayant une valeur s'affiche sous les coordonnées de la personne. Les champs laissés vides sont masqués.

:::tip
Le cas d'usage classique concerne la sécurité des bénévoles : créez un champ **date** nommé *Vérification d'antécédents expire le*, saisissez la date de chaque bénévole, puis créez une [liste enregistrée](../people/lists.md) qui signale toute personne dont la date est dépassée.
:::

## Rechercher et créer des listes à partir des champs personnalisés

Les champs personnalisés sont entièrement consultables :

1. Sur la page **Personnes**, ouvrez la [recherche avancée](../people/searching-people.md).
2. Développez la catégorie **Champs personnalisés**.
3. Cochez le champ à filtrer, choisissez un opérateur et saisissez une valeur. Les opérateurs proposés correspondent au type du champ :
   - **Zone de texte** — contient, est égal à, commence par, se termine par.
   - **Nombre entier / Décimal** — est égal à, supérieur à, supérieur ou égal à, inférieur à, inférieur ou égal à.
   - **Date** — est égale à, postérieure à (supérieure à), antérieure à (inférieure à).
   - **Oui/Non** — est égal à Oui ou Non.
   - **Choix multiple** — est égal à ou contient l'un des choix.

Enregistrez toute recherche sur un champ personnalisé comme une [liste](../people/lists.md). Les listes sont des requêtes dynamiques : une liste construite sur *Vérification d'antécédents expire le est antérieur à aujourd'hui* revérifie chaque personne à chaque ouverture — aucun entretien manuel n'est nécessaire.

## Afficher un champ personnalisé comme colonne

Pour voir les valeurs d'un champ pour tout le monde à la fois, ajoutez-le comme colonne sur la page **Personnes**. Passez **Afficher sous forme** à **Tableau**, cliquez sur l'icône **Sélectionner les colonnes** dans l'en-tête de la page, passez à l'onglet **Personnalisé** et cochez le champ. La valeur de chaque personne apparaît dans sa propre colonne, à côté des colonnes intégrées. Voir [Afficher les champs personnalisés en colonnes](../people/searching-people.md#showing-custom-fields-as-columns).

## Exporter les champs personnalisés

Le bouton **Exporter** de la page **Personnes** inclut vos champs personnalisés. Le fichier `people.csv` reçoit une colonne pour chaque champ, placée après les colonnes standard et intitulée du nom du champ. Les dates sont écrites au format court, les réponses Oui/Non sous la forme *Oui* ou *Non*, et les réponses à choix multiple sous la forme du libellé de l'option. Voir [Exporter depuis la page Personnes](../people/exporting-data.md#exporting-from-the-people-page).

## Définir un champ personnalisé depuis un flux de travail

Une étape de [flux de travail](../serving/workflows.md) peut remplir un champ personnalisé à votre place. Ajoutez une action **Définir le champ** à l'étape, choisissez le champ sous **Champs personnalisés**, puis choisissez la valeur. La zone de valeur correspond au type du champ : un champ Oui/Non propose **Oui** et **Non**, et un champ à choix multiple propose ses options. Voir [Définir un champ](../serving/workflows.md#setting-a-field).

Si vous supprimez un champ personnalisé utilisé par une action **Définir le champ**, cette action ne définit plus rien. L'éditeur d'étapes signale le problème par le message *Ce champ personnalisé n'existe plus, donc rien ne sera défini. Choisissez un autre champ.*

## Ce qui se passe lors d'une fusion

Lorsque vous [fusionnez deux fiches de personnes](../people/adding-people.md), les valeurs des champs personnalisés sont reprises automatiquement. La personne que vous conservez garde ses propres valeurs ; pour tout champ où seule la personne retirée avait une valeur, cette valeur est copiée afin de ne rien perdre.

## Articles connexes

- [Rechercher des personnes](../people/searching-people.md) — recherche avancée, y compris la catégorie Champs personnalisés, et affichage des champs personnalisés en colonnes
- [Listes enregistrées](../people/lists.md) — enregistrer une recherche sur un champ personnalisé et la relancer en direct
- [Personnalisations](./customizations.md) — rédiger le pack qui définit et place vos champs
- [Rôles et autorisations](./roles-permissions.md) — qui peut définir des champs et modifier les valeurs
- [Créer des formulaires](../forms/creating-forms.md) — pour la collecte de données en plusieurs questions, lorsqu'un formulaire complet convient mieux que des champs isolés
