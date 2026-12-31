---
title: "Champs personnalisés"
description: "Suivez des informations supplémentaires sur les personnes dans B1 Admin, comme les dates d'expiration des vérifications d'antécédents ou les tailles de t-shirts, avec des champs personnalisés définis dans un pack de personnalisation, puis effectuez des recherches et des filtres sur ces champs."
---

# Champs personnalisés

<div class="article-intro">

Les **champs personnalisés** vous permettent de suivre vos propres informations sur chaque fiche de personne -- des éléments pour lesquels B1 n'a pas de champ intégré, comme une date d'expiration de vérification d'antécédents, une taille de t-shirt ou l'état d'un cours de baptême. Vous définissez les champs de personne dans un [pack de personnalisation](./customizations.md), vous renseignez une valeur sur le profil de chaque personne, puis vous effectuez des recherches ou créez des listes à partir de ces valeurs. Cela remplace l'ancienne solution de contournement consistant à créer un formulaire de personne uniquement pour stocker une seule donnée personnalisée.

</div>

## Vidéo de formation

<YouTube id="yUfDEbp2HQ4" title="Champs personnalisés, modification en masse et exportation dans B1" next="Créer des groupes et ajouter des membres dans B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Les champs personnalisés ont été déplacés dans Personnalisations
B1 Admin n'a plus de section distincte **Champs personnalisés** dans les Paramètres ; la vidéo montre donc un ancien écran. Les champs de personne sont désormais définis dans la section **Personnalisations**, de la même façon que les champs des groupes, des fonds, des dons et d'autres enregistrements. Les champs créés par votre église sur l'ancien écran ont été transférés pour vous, avec leurs valeurs, dans un pack nommé **Champs personnalisés de personne**. Les anciens liens vers **/settings/custom-fields** ouvrent la section Personnalisations.
:::

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** pour ouvrir la page Paramètres, publier des packs de personnalisation et enregistrer la liste des Titres. Renseigner des valeurs sur une personne nécessite l'autorisation de **modification** des **Personnes**, et toute personne ayant l'autorisation de consultation des Personnes peut voir les valeurs. Voir [Rôles et autorisations](./roles-permissions.md).
- Décidez ce que vous souhaitez suivre et quel type convient le mieux (texte, nombre, date, oui/non ou liste de choix) avant de commencer.

</div>

## Ouvrir Personnalisations

Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), choisissez **Paramètres > Paramètres**, puis cliquez sur **Personnalisations** dans la liste de gauche pour atteindre cette section. Elle répertorie les packs de personnalisation de votre église, avec la version de chaque pack, un commutateur **Activé** et des boutons pour modifier, afficher l'historique, télécharger ou supprimer le pack. Sous la liste se trouvent la carte **Titres**, la carte **États d'adhésion** et le commutateur **Mode sécurisé**.

## Titres

La carte **Titres** de la section Personnalisations répertorie les titres proposés dans la zone **Titre** lorsqu'une personne est ajoutée ou modifiée, dans B1 Admin et dans l'application B1 (l'éditeur de profil et le formulaire d'inscription des visiteurs). La liste contient au départ Mr, Mme, Mlle, M., Dr, Pr, Pasteur et Révérend.

1. Saisissez un titre dans **Nouveau titre** (jusqu'à 10 caractères), par exemple *Diacre* ou *Ancien*, puis cliquez sur **Ajouter un titre**.
2. Pour retirer un titre de la liste, cliquez sur le **×** de sa puce.
3. Cliquez sur **Enregistrer**. Un message *Titres enregistrés.* confirme la modification. Ajouter un titre déjà présent dans la liste affiche *Ce titre figure déjà dans la liste.*

:::tip
La zone Titre accepte toujours la saisie libre, de sorte que le personnel et les membres peuvent saisir un titre qui ne figure pas dans la liste. Retirer un titre de la liste ne modifie pas les personnes qui le possèdent déjà.
:::

## États d'adhésion

Chaque personne possède un **État d'adhésion**. B1 en fournit sept : Visiteur, Invité, Participant régulier, Membre, Personnel, Inactif et Décédé. Ces états intégrés déterminent qui apparaît dans l'annuaire des membres, qui peut ouvrir les pages réservées aux membres ou au personnel, et dont les coordonnées sont visibles par les autres membres. La carte **États d'adhésion** de la section Personnalisations vous permet d'ajouter vos propres états et de masquer les états intégrés que votre église n'utilise pas.

**Ajouter votre propre état**

1. Saisissez un nom dans **Nouvel état** (jusqu'à 30 caractères), par exemple *Bénévole de la friperie* ou *Diacre*.
2. Choisissez son **Se comporte comme** : Invité, Visiteur, Participant régulier, Membre, Personnel ou Inactif. Le nouvel état respecte toutes les règles de l'état choisi. Par exemple, un état qui se comporte comme Membre figure dans l'annuaire des membres et peut ouvrir les pages réservées aux membres ; un état qui se comporte comme Invité n'apparaît jamais dans l'annuaire.
3. Cliquez sur **Ajouter un état**, puis sur **Enregistrer**. Un message *États d'adhésion enregistrés.* confirme la modification.

Vos états apparaissent ensuite dans la zone **État d'adhésion** du formulaire de modification d'une personne, dans la modification en masse, dans la recherche avancée, dans les conditions des listes et des automatisations, et comme puce d'état sur la fiche de la personne et dans la liste des Personnes (dans la couleur de l'état auquel il correspond).

**Renommer ou supprimer votre état**

- Modifiez le nom dans sa ligne et cliquez sur **Enregistrer**. Toutes les personnes ayant cet état sont transférées vers le nouveau nom.
- Modifiez **Se comporte comme** et cliquez sur **Enregistrer** pour changer son traitement. Les personnes connectées reçoivent les nouvelles règles à leur prochaine connexion.
- Cliquez sur l'icône de corbeille pour supprimer un état. Un état que des personnes possèdent encore affiche *En utilisation* avec un nombre et ne peut pas être supprimé ; renommez-le, ou utilisez la [modification en masse](../people/bulk-editing.md) pour attribuer d'abord un autre état à ces personnes.

**Masquer les états intégrés**

Désactivez le commutateur situé à côté d'un état intégré pour le masquer. Un état masqué n'est pas proposé lors du choix de l'état d'une personne (formulaire de modification et modification en masse), mais :

- Les personnes qui le possèdent déjà le conservent, et leur formulaire de modification l'affiche toujours, de sorte que l'enregistrement d'une personne ne modifie jamais son état.
- La recherche avancée et les conditions de listes et d'automatisations le proposent toujours, afin que vous puissiez retrouver ces personnes.
- Il continue de fonctionner partout ailleurs (annuaire, pages réservées aux membres, coordonnées).

Invité et Visiteur ne peuvent pas être masqués, car B1 les attribue automatiquement aux nouvelles personnes. Les états intégrés ne peuvent pas être renommés ni supprimés.

## Ajouter ou modifier un champ

Les champs de personne sont enregistrés dans le JSON d'un pack, sous `objects.person.fields`. Chaque champ possède une `key` permanente, un `label` (le nom que voit le personnel) et un `type` :

| Type | Ce qu'il contient | Ancien type de champ personnalisé |
|---|---|---|
| `text` | Texte court libre | Zone de texte |
| `number` | Un nombre entier | Nombre entier |
| `decimal` | Un nombre pouvant comporter des décimales | Décimal |
| `date` | Une date du calendrier | Date |
| `boolean` | Une réponse oui ou non | Oui/Non |
| `select` | Une liste de choix (indiquez ses options dans `choices`) | Choix multiple |

Déclarer un champ ne fait que le créer. Le pack doit aussi indiquer où il est affiché (par exemple dans les détails situés à côté des coordonnées de la personne) et où il est modifié (le formulaire **Modifier** de la personne). [Personnalisations](./customizations.md) explique comment faire, avec des exemples complets que vous pouvez copier.

Pour ajouter un champ aux champs transférés depuis l'ancien écran :

1. Dans la section Personnalisations, cliquez sur le bouton **Modifier le JSON** (crayon) du pack **Champs personnalisés de personne**. Si votre église n'a jamais eu de champs personnalisés, cliquez plutôt sur **Ajouter un pack** et partez d'un pack de démarrage ou de l'un des exemples.
2. Ajoutez le champ à `objects.person.fields`, puis ajoutez-le au slot `identity.details` de `person.overview` et au slot `custom.sections` de `person.edit`, de la même façon que les champs existants y sont listés.
3. Corrigez les erreurs affichées par l'éditeur (chacune indique l'emplacement exact dans le JSON), puis cliquez sur **Publier**. Un message confirme la nouvelle version.

Pour renommer un champ, modifiez son `label`, et non sa `key` : les valeurs sont enregistrées par clé, donc une nouvelle clé commence vide.

:::tip
Vous n'êtes pas obligé d'écrire le JSON vous-même. Cliquez sur **Télécharger .json** sur le pack, donnez le fichier et la page [Personnalisations](./customizations.md) à un assistant IA, puis décrivez le champ souhaité. Collez sa réponse dans l'éditeur, qui la vérifie avant toute publication.
:::

## Afficher un champ aux membres {#showing-a-field-to-members}

Les champs personnalisés sont réservés au personnel, sauf si vous les ouvrez aux membres. Pour afficher un champ de personne sur le profil de chaque membre dans l'application B1, ajoutez `memberApp` au champ dans le lot :

- `"memberApp": "view"` -- les membres peuvent voir leur propre valeur.
- `"memberApp": "edit"` -- les membres peuvent aussi la modifier.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Publiez le lot, et le champ apparaît sous **Informations supplémentaires** sur le [profil](../../b1-church/getting-started/editing-your-profile.md#additional-info) du membre. Si votre église a un [groupe d'approbation du répertoire](../profile/approving-profile-changes.md), les modifications des membres vont d'abord à ce groupe. Sinon, elles sont enregistrées immédiatement.

:::warning
Un membre voit toujours sa propre valeur dans un champ que vous marquez ainsi, même si vous avez limité les membres du personnel pouvant le consulter. Ne marquez pas les champs qui contiennent des notes privées du personnel.
:::

## Supprimer un champ

Supprimez le champ du pack (ainsi que les emplacements où il est affiché) puis publiez. Le champ est archivé : il disparaît des profils, des formulaires et des recherches, mais ses valeurs enregistrées sont conservées. La suppression d'un pack entier fonctionne de la même façon : les champs définis uniquement par ce pack sont archivés, et leurs valeurs sont conservées. Chaque pack conserve son historique de versions ; **Historique / Restaurer** permet donc de revenir à une version antérieure.

## Renseigner les valeurs d'une personne

Chaque champ s'affiche à l'endroit où son pack le place. Les champs transférés depuis l'ancien écran Champs personnalisés se trouvent avec les détails intégrés sur la fiche de chaque personne.

1. Ouvrez la fiche d'une personne dans **Personnes**.
2. Cliquez sur le bouton **Modifier** à gauche du profil, sous les coordonnées de la personne.
3. Faites défiler jusqu'au bas du formulaire de modification et renseignez une valeur pour chaque champ. Chaque champ affiche la saisie correspondant à son type -- un sélecteur de date pour les champs de date, un choix oui/non pour les champs oui/non, une liste de choix pour les champs à liste, etc.
4. Cliquez sur **Enregistrer**. Les valeurs de vos champs personnalisés sont enregistrées avec le reste des renseignements de la personne.

Sur le profil, tout champ ayant une valeur s'affiche sous les coordonnées de la personne. Les champs laissés vides sont masqués.

:::tip
L'usage classique concerne la sécurité des bénévoles : créez un champ de **date** nommé *Vérification d'antécédents expire le*, saisissez la date de chaque bénévole, puis créez une [liste enregistrée](../people/lists.md) qui signale toute personne dont la date est dépassée.
:::

## Rechercher et créer des listes à partir des champs personnalisés

Les champs personnalisés sont entièrement consultables :

1. Sur la page **Personnes**, ouvrez la [recherche avancée](../people/searching-people.md).
2. Développez la catégorie **Champs personnalisés**.
3. Cochez le champ à filtrer, choisissez un opérateur et saisissez une valeur. Les opérateurs proposés correspondent au type du champ :
   - **Zone de texte** -- contient, est égal à, commence par, se termine par.
   - **Nombre entier / Décimal** -- est égal à, supérieur à, supérieur ou égal à, inférieur à, inférieur ou égal à.
   - **Date** -- est égale à, postérieure à (supérieure à), antérieure à (inférieure à).
   - **Oui/Non** -- est égal à Oui ou Non.
   - **Choix multiple** -- est égal à ou contient l'un des choix.

Enregistrez toute recherche sur un champ personnalisé comme [liste](../people/lists.md). Les listes sont des requêtes dynamiques : une liste créée sur *Vérification d'antécédents expire le est antérieur à aujourd'hui* réévalue chaque personne à chaque ouverture, sans aucune mise à jour manuelle.

## Afficher un champ personnalisé en colonne

Pour voir les valeurs d'un champ pour tout le monde à la fois, ajoutez-le comme colonne sur la page **Personnes**. Passez **Afficher sous forme** à **Tableau**, cliquez sur l'icône **Sélectionner les colonnes** dans l'en-tête de la page, passez à l'onglet **Personnalisé** et cochez le champ. La valeur de chaque personne apparaît dans sa propre colonne, à côté des colonnes intégrées. Voir [Afficher les champs personnalisés en colonnes](../people/searching-people.md#showing-custom-fields-as-columns).

## Exporter les champs personnalisés

Le bouton **Exporter** de la page **Personnes** inclut vos champs personnalisés. Le fichier `people.csv` comporte une colonne par champ, placée après les colonnes standard et portant le nom du champ en en-tête. Les dates sont écrites au format court, les réponses Oui/Non sont écrites *Oui* ou *Non*, et les réponses à choix multiple sont écrites avec le libellé de l'option. Voir [Exporter depuis la page Personnes](../people/exporting-data.md#exporting-from-the-people-page).

## Définir un champ personnalisé depuis un flux de travail

Une étape de [flux de travail](../serving/workflows.md) peut renseigner un champ personnalisé à votre place. Ajoutez une action **Définir un champ** à l'étape, choisissez le champ sous **Champs personnalisés** et sélectionnez la valeur. La zone de valeur correspond au type du champ : un champ Oui/Non propose **Oui** et **Non**, et un champ à choix multiple propose ses options. Voir [Définir un champ](../serving/workflows.md#setting-a-field).

Si vous supprimez un champ personnalisé utilisé par une action **Définir un champ**, cette action ne définit plus rien. L'éditeur d'étape le signale avec *Ce champ personnalisé n'existe plus, donc rien ne sera défini. Choisissez un autre champ.*

## Ce qui se passe lors d'une fusion

Lorsque vous [fusionnez deux fiches de personnes](../people/adding-people.md), les valeurs des champs personnalisés sont automatiquement conservées. La personne que vous gardez conserve ses propres valeurs ; pour tout champ où seule la personne supprimée avait une valeur, cette valeur est copiée afin que rien ne soit perdu.

## Articles connexes

- [Rechercher des personnes](../people/searching-people.md) -- la recherche avancée, y compris la catégorie Champs personnalisés, et l'affichage des champs personnalisés en colonnes
- [Listes enregistrées](../people/lists.md) -- enregistrez une recherche sur un champ personnalisé et relancez-la en direct
- [Personnalisations](./customizations.md) -- rédigez le pack qui définit et place vos champs
- [Rôles et autorisations](./roles-permissions.md) -- qui peut définir des champs et modifier les valeurs
- [Créer des formulaires](../forms/creating-forms.md) -- pour la collecte de données en plusieurs questions, lorsqu'un formulaire complet convient mieux que des champs isolés
