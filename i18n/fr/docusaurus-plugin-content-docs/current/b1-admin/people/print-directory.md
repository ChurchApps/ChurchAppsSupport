---
title: "Annuaire imprimé"
description: "Imprimez depuis B1 Admin un annuaire des membres regroupé par foyer, choisissez les champs à inclure et voyez la mise en page de chaque fiche familiale sur papier format lettre."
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
3. L'annuaire imprimé s'ouvre dans un nouvel onglet du navigateur et charge votre annuaire, avec une barre d'outils en haut.
4. Sous **Inclure**, cochez les champs que vous voulez voir sur chaque fiche de foyer (voir [Choisir ce qui est inclus](#choosing-what-to-include)).
5. Cliquez sur **Imprimer** pour ouvrir la boîte de dialogue d'impression de votre navigateur.

La barre d'outils n'apparaît qu'à l'écran ; elle n'est pas imprimée. Une fois la boîte de dialogue d'impression fermée, l'onglet revient à la page Personnes. Cliquez sur **Fermer** pour revenir à la page Personnes sans imprimer.

:::tip
L'annuaire s'ouvre dans un onglet distinct afin que vous puissiez l'imprimer sans quitter la page Personnes.
:::

## Choisir ce qui est inclus {#choosing-what-to-include}

La barre d'outils comporte une case à cocher pour chaque élément d'une fiche de foyer : **Photos**, **Address** (adresse), **Phone** (téléphone), **Email** (courriel), **Birthdays** (anniversaires) et **Anniversaries** (anniversaires de mariage). Toutes sont cochées la première fois que vous ouvrez l'annuaire. Décochez celles que vous ne voulez pas afficher ; l'aperçu se met à jour immédiatement, et le champ est omis de chaque fiche de foyer.

B1 mémorise vos choix dans ce navigateur, de sorte que le prochain annuaire que vous imprimerez utilisera les mêmes champs.

## Ce qui est inclus {#what-gets-included}

L'annuaire imprimé comprend l'ensemble des **membres actifs** de votre église. Plus précisément :

- Les personnes ayant le statut d'appartenance **Inactif**, **Visiteur** ou **Décédé** sont automatiquement exclues.
- Les personnes qui se sont **retirées** de l'annuaire (**Hide me from the member directory** -- Me masquer de l'annuaire des membres sur leur fiche) sont exclues. Se désabonner des textos en répondant STOP ne retire personne de l'annuaire.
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

- **Nom du foyer** -- Une personne seule affiche son propre nom. Deux adultes sans enfants apparaissent comme un couple, par exemple « Jean et Julie Dupont ». Les foyers plus nombreux, ainsi que tout foyer comptant un enfant (y compris un parent et un enfant), apparaissent sous la forme « La famille Martin ». Si le foyer a un nom enregistré dans B1, ce nom sert pour le nom de famille.
- **Photos** -- Vignettes circulaires de chaque membre du foyer, avec leur prénom en dessous. Un membre dont le nom de famille diffère de celui du foyer affiche son nom complet (par exemple « Emma Jones » dans le foyer Martin).
- **Noms** -- Lorsque **Photos** est décochée, une ligne sous le nom du foyer énumère les membres par prénom (et par nom de famille lorsqu'il diffère), à moins que le nom du foyer ne les nomme déjà tous.
- **Adresse** -- Adresse postale, ville, province ou état, et code postal
- **Téléphone** -- Les numéros de domicile, de cellulaire et de travail de chaque membre, un par ligne, précédés du prénom du membre (par exemple « Jane : (555) 123-4567 »). Un numéro partagé par plusieurs membres, comme un numéro de domicile, n'est imprimé qu'une fois, sans nom. Un foyer d'une seule personne imprime les numéros sans nom.
- **Courriel** -- L'adresse courriel de chaque membre, présentée de la même façon que les numéros de téléphone
- **Anniversaires** -- Le prénom et la date d'anniversaire (mois et jour) de chaque membre
- **Anniversaire de mariage** -- S'il est renseigné

Les membres sont listés dans le même ordre que dans le foyer de la fiche personne : Chef de famille, Conjoint, Enfants, puis les autres, les plus âgés en premier.

Les foyers sont organisés en **sections alphabétiques** (A, B, C, ...), avec un en-tête de section décoratif avant chaque groupe de lettre. Deux fiches de foyer apparaissent côte à côte sur chaque ligne.

## Paramètres d'impression {#print-settings}

L'annuaire est mis en forme pour du **papier format lettre** (8,5 po × 11 po) avec des marges de 0,5 pouce. Lorsque la boîte de dialogue d'impression du navigateur apparaît :

- Laissez le format de papier réglé sur **Lettre**
- Activez les **Graphiques d'arrière-plan** (parfois appelés « Imprimer les arrière-plans ») dans les paramètres d'impression de votre navigateur si vous voulez que les en-têtes de section s'impriment avec leur couleur
- L'orientation portrait est recommandée

:::info
L'annuaire respecte les sauts de page. Chaque ligne de deux fiches de foyer reste groupée sur une même page, et les en-têtes de section ne sont jamais séparés des foyers qui les suivent.
:::

## Articles connexes {#related-articles}

- [Rechercher des personnes](./searching-people.md) -- Filtrer votre annuaire avant l'impression
- [Exporter des données](./exporting-data.md) -- Exporter les données de l'annuaire sous forme de tableur à la place
- [Ajouter des personnes](./adding-people.md) -- Ajouter ou mettre à jour les fiches des membres
