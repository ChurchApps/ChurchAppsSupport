---
title: "Annuaire imprimé"
description: "Générez depuis B1 Admin un annuaire des membres imprimable, regroupé par foyer, avec photos, coordonnées et anniversaires, au format lettre."
---

# Annuaire imprimé

<div class="article-intro">

La fonctionnalité Annuaire imprimé génère un annuaire des membres mis en forme et imprimable pour votre église. Il regroupe les membres par foyer, comprend les coordonnées et les photos, et est conçu pour un rendu professionnel sur du papier format lettre standard.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'un compte B1 Admin actif avec l'autorisation de consulter les personnes.
- Pour un meilleur résultat, les personnes de votre annuaire doivent avoir une photo et des coordonnées renseignées.

</div>

## Ouvrir l'annuaire imprimé {#opening-the-print-directory}

1. Accédez à **Personnes** dans B1 Admin.
2. Cliquez sur **Annuaire imprimé** dans l'en-tête de la page Personnes.
3. L'annuaire imprimé s'ouvre dans un nouvel onglet du navigateur et charge les données de votre annuaire.
4. Choisissez les informations à inclure (voir ci-dessous), puis cliquez sur **Imprimer** dans la barre en haut de la page pour ouvrir la boîte de dialogue d'impression de votre navigateur. Cliquez sur **Fermer** pour revenir à la page Personnes sans imprimer.

:::tip
L'annuaire s'ouvre dans un onglet distinct afin que vous puissiez l'imprimer sans quitter la page Personnes. Une fois la boîte de dialogue d'impression fermée, cet onglet revient à la page Personnes : vous pouvez le fermer ou continuer à travailler dedans.
:::

### Choisir ce qui est inclus {#choosing-what-to-include}

La barre en haut de l'annuaire comporte une case **Inclure** pour chaque type d'information : **Photos**, **Adresse**, **Téléphone**, **Courriel**, **Anniversaires** et **Anniversaire de mariage**. Elles sont toutes cochées la première fois. Décochez celles que vous voulez omettre, et l'aperçu ci-dessous se met à jour immédiatement. La barre elle-même n'est pas imprimée.

B1 mémorise vos choix dans ce navigateur, de sorte que le prochain annuaire imprimé commence avec les mêmes champs.

## Ce qui est inclus {#what-gets-included}

L'annuaire imprimé comprend l'ensemble des **membres actifs** de votre église. Plus précisément :

- Les personnes ayant le statut d'appartenance **Inactif**, **Visiteur** ou **Décédé** sont automatiquement exclues.
- Les personnes qui se sont **retirées** de l'annuaire sont exclues.
- Toutes les autres personnes sont regroupées par **foyer**.

### Imprimer uniquement vos résultats de recherche {#printing-only-your-search-results}

Après avoir effectué une recherche sur la page Personnes -- une recherche rapide, une [recherche avancée](./searching-people.md#advanced-search), une [liste enregistrée](./lists.md) ou une [recherche IA](./ai-search.md) -- le bouton **Annuaire imprimé** devient **Imprimer les résultats**. En cliquant dessus, vous imprimez un annuaire ne contenant que les personnes de vos résultats plutôt que l'ensemble de l'église, avec la même mise en page.

Lors de l'impression des résultats de recherche, le filtre de statut d'appartenance ci-dessus ne s'applique pas : toutes les personnes recherchées sont incluses, même les visiteurs ou les personnes inactives. Les personnes qui se sont retirées de l'annuaire restent exclues. Pour revenir à l'impression de l'annuaire complet, effacez d'abord votre recherche.

## Mise en page de l'annuaire {#directory-layout}

L'annuaire imprimé comprend deux parties :

### Page de couverture {#cover-page}

La première page comprend :
- Le logo de votre église, s'il est défini
- Le nom de votre église
- Le titre « Annuaire des membres »
- L'année en cours
- La ville et la province ou l'État de votre église
- La date d'impression et le nombre de foyers inclus

### Fiches des membres {#member-listings}

Les pages suivantes répertorient les foyers par ordre alphabétique de nom de famille. Chaque fiche de foyer affiche :

- **Nom d'affichage du foyer** -- Par exemple, « La famille Martin », « Jean et Julie Dupont », ou simplement le nom de la personne pour les personnes seules. Si le foyer a un nom enregistré dans B1, ce nom sert de nom de famille. Un parent et un enfant du même foyer s'impriment comme une famille (« La famille Martin ») ; « Jean et Julie Dupont » n'est utilisé que pour deux adultes.
- **Photos** -- Vignettes circulaires de chaque membre du foyer, avec son prénom en dessous. Un membre dont le nom de famille diffère de celui du foyer affiche aussi son propre nom de famille (par exemple « Emma Jones » dans « La famille Martin »).
- **Adresse** -- Adresse postale, ville, province ou état, et code postal
- **Téléphone** -- Tous les numéros du foyer : domicile, mobile et travail. Lorsque plusieurs personnes vivent dans le foyer, chaque numéro est suivi du prénom du membre auquel il appartient (par exemple « Jeanne : 555-0142 »). Un numéro partagé par plusieurs membres n'est imprimé qu'une fois, sans nom.
- **Courriel** -- Le courriel de chaque membre, identifié de la même façon
- **Anniversaires** -- Le prénom et la date d'anniversaire (mois et jour) de chaque membre
- **Anniversaire de mariage** -- S'il est renseigné

Les membres sont listés dans l'ordre du foyer : le **Chef de famille**, puis le **Conjoint**, puis les **Enfants** (du plus âgé au plus jeune), puis les autres personnes du foyer. Si vous désactivez **Photos**, les noms des membres sont listés sous le nom du foyer, sauf si ce nom les contient déjà (comme dans « Jean et Julie Dupont »).

Les foyers sont organisés en **sections alphabétiques** (A, B, C, ...), avec un en-tête de section décoratif avant chaque groupe de lettre. Deux fiches de foyer apparaissent côte à côte sur chaque ligne.

## Paramètres d'impression {#print-settings}

L'annuaire est mis en forme pour du **papier format lettre** (8,5 po × 11 po) avec des marges de 0,5 pouce. Lorsque la boîte de dialogue d'impression du navigateur apparaît :

- Laissez le format de papier réglé sur **Lettre**
- Activez les **Graphiques d'arrière-plan** (parfois appelés « Imprimer les arrière-plans ») dans les paramètres d'impression de votre navigateur si vous voulez que les en-têtes de section s'impriment avec leur couleur
- L'orientation portrait est recommandée

:::info
L'annuaire respecte les sauts de page. Les fiches de foyer sont imprimées deux par ligne, et une ligne n'est jamais coupée entre deux pages : la fiche d'une famille reste donc toujours sur une même page. L'en-tête d'une lettre alphabétique s'imprime toujours sur la même page que les premiers foyers de cette lettre.
:::

## Articles connexes {#related-articles}

- [Rechercher des personnes](./searching-people.md) -- Filtrer votre annuaire avant l'impression
- [Exporter des données](./exporting-data.md) -- Exporter les données de l'annuaire sous forme de tableur à la place
- [Ajouter des personnes](./adding-people.md) -- Ajouter ou mettre à jour les fiches des membres
