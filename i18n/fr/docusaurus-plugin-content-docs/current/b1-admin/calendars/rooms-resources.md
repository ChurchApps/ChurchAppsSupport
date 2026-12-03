---
title: "Salles, ressources et planification"
description: "Configurez les salles, l'équipement, les blocages et les modèles d'événements dans B1 Admin afin que les groupes puissent demander des réservations et que vous puissiez les approuver pour éviter les doubles réservations."
---

# Salles, ressources et planification

<div class="article-intro">

Les salles et les ressources vous permettent de suivre les espaces et l'équipement réservables de votre église. Lorsqu'un groupe ou une équipe souhaite utiliser une salle ou emprunter une ressource pour un événement, il peut en faire la demande via B1 -- et vous pouvez approuver ou refuser ces demandes pour éviter les doubles réservations.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer de l'autorisation **Modifier le contenu**
- Configurez les [groupes](../groups/creating-groups.md) dont les membres soumettront des demandes de réservation

</div>

## Ouvrir Salles et ressources {#opening-rooms--resources}

Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Calendriers** et cliquez sur **Salles et ressources** (ou accédez à **/calendars/rooms**). La page comporte quatre onglets : **Salles**, **Ressources**, **Blocages** et **Modèles**. Le bouton d'ajout en haut de la page change selon l'onglet sélectionné (**Ajouter une salle**, **Ajouter une ressource**, **Ajouter un blocage** ou **Ajouter un modèle**), et une zone **Rechercher** filtre la liste en cours : les salles et ressources par nom ou catégorie, les blocages par ce qu'ils visent ou leur motif, et les modèles par nom de modèle ou titre d'événement. Une ligne comme *3 sur 12 salles* indique le nombre de résultats, avec un bouton **Effacer** pour réinitialiser la recherche et tout filtre de catégorie.

Cliquer sur **Ajouter** ouvre le formulaire sous la liste ; cliquer sur **Modifier** sur une ligne l'ouvre au-dessus de la liste. Chaque formulaire comporte les boutons **Enregistrer** et **Annuler**, et les éléments enregistrés disposent aussi de **Supprimer**, qui demande une confirmation.

## Salles {#rooms}

Les salles sont des espaces physiques qui peuvent être réservés en même temps que les événements du calendrier -- un sanctuaire, une salle de fraternité, une salle de classe, etc.

### Ajouter une salle {#adding-a-room}

1. Dans l'onglet **Salles**, cliquez sur **Ajouter une salle** en haut de la page.
2. Saisissez un **Nom de la salle**.
3. Vous pouvez éventuellement définir une **Capacité** (nombre maximal de personnes) et une **Description**. Ces deux informations s'affichent à côté de la salle lorsque les personnes choisissent des salles pour un événement. Vous pouvez aussi choisir ou saisir une **Catégorie** (par exemple Sanctuaire, Cuisine ou Audiovisuel). Les salles d'une même catégorie sont regroupées sous un titre lorsque les personnes choisissent des salles pour un événement, et la catégorie devient un filtre sur cette page.
4. Définissez un **Groupe d'approbation** si les réservations doivent être validées. Les réservations faites par les membres de ce groupe sont approuvées automatiquement ; toutes les autres attendent avec le statut **En attente** jusqu'à leur approbation sur la page [Approbations](./approvals.md), et les membres du groupe reçoivent un courriel au sujet des nouvelles demandes. Laissez sur **Aucune approbation requise** pour approuver automatiquement chaque réservation.
5. Cliquez sur **Enregistrer**.

La liste des salles affiche le **Nom de la salle**, la **Catégorie**, la **Capacité** et le **Groupe d'approbation** de chacune. Lorsqu'une salle a une catégorie, une puce de filtre pour chaque catégorie apparaît sous les onglets avec son nombre, par exemple *Salle de classe (6)*, les plus utilisées en premier ; cliquez sur l'une d'elles pour n'afficher que les salles de cette catégorie, et cliquez à nouveau pour toutes les afficher. Changer d'onglet efface le filtre de catégorie. Les salles désactivées affichent un badge **Inactive** à côté de leur nom.

### Modifier ou supprimer une salle {#editing-or-deleting-a-room}

Passez la souris sur une salle et cliquez sur **Modifier**, apportez vos changements, puis cliquez sur **Enregistrer**. Utilisez **Supprimer** pour retirer définitivement une salle. La suppression d'une salle retire aussi ses demandes de réservation, qui n'apparaissent plus sur la page [Approbations](./approvals.md).

Si une salle est fermée pendant un certain temps -- rénovation, saison ou absence de date de retour prévue -- désactivez son interrupteur **Active** et cliquez sur **Enregistrer** plutôt que de la supprimer. Une salle inactive conserve ses détails et toutes ses réservations passées, mais elle n'apparaît plus dans les listes de salles lorsqu'une personne planifie un événement ou demande une salle. Réactivez l'interrupteur pour la rendre à nouveau réservable. Un blocage est préférable lorsque la salle est fermée à des dates précises, car il conserve la salle dans la liste et avertit des réservations pendant ces dates.

## Ressources {#resources}

Les ressources sont des articles qui peuvent être réservés en même temps qu'un événement -- équipement audiovisuel, projecteurs, chaises, fourgonnette, etc.

### Ajouter une ressource {#adding-a-resource}

1. Cliquez sur l'onglet **Ressources**, puis sur **Ajouter une ressource**.
2. Saisissez un **Nom de la ressource** et, éventuellement, une **Description** et une **Catégorie**. Une catégorie regroupe la ressource sous un titre lorsque les personnes choisissent des ressources pour un événement, de la même façon que pour les salles.
3. Définissez la **Quantité** que vous possédez (par exemple 3 projecteurs). Un événement en réserve un par défaut ; lorsqu'une ressource compte plus d'une unité, l'éditeur d'événements affiche une zone **Quantité** pour qu'un événement puisse en réserver plusieurs, et B1 vous avertit lorsque des événements simultanés en réservent plus que vous n'en avez.
4. Définissez un **Groupe d'approbation** si quelqu'un doit valider les prêts de ressources. Cela fonctionne de la même façon que pour les salles.
5. Cliquez sur **Enregistrer**.

La liste des ressources affiche le **Nom de la ressource**, la **Catégorie**, la **Quantité** et le **Groupe d'approbation**, avec les mêmes puces de catégorie que pour les salles. Modifiez ou supprimez une ressource de la même façon qu'une salle. Une ressource possède aussi un interrupteur **Active** : désactivez-le pour la retirer des listes de ressources sans perdre ses détails ni ses réservations passées.

## Blocages {#blockouts}

Les blocages empêchent de réserver des salles ou des ressources pendant certaines périodes -- pour des travaux de rénovation, des périodes réservées ou de l'entretien.

### Ajouter un blocage {#adding-a-blockout}

1. Cliquez sur l'onglet **Blocages**, puis sur **Ajouter un blocage**.
2. Dans **S'applique à**, choisissez une salle, une ressource ou **Toutes les salles et ressources**.
3. Définissez la date et l'heure de **Début** et de **Fin** du blocage. **Enregistrer** reste désactivé tant que la fin n'est pas postérieure au début.
4. Vous pouvez éventuellement ajouter un **Motif**. Il s'affiche dans le calendrier de [Disponibilité](./availability.md) sous la forme *Bloquée : motif* (sans motif, le nom de la salle ou de la ressource s'affiche à la place).
5. Cliquez sur **Enregistrer**.

La liste des blocages affiche **S'applique à**, **Début**, **Fin** et **Motif**. Les événements qui réservent une salle ou une ressource bloquée affichent un avertissement de conflit dans l'éditeur d'événements, et les demandes en attente pour cette période affichent un badge **Conflits** sur la page [Approbations](./approvals.md). Un blocage avertit sans empêcher l'enregistrement.

## Modèles d'événements {#event-templates}

Les modèles vous permettent d'enregistrer une configuration d'événement réutilisable -- titre, description, durée, salles et ressources -- afin que les événements que vous créez souvent soient configurés de la même façon à chaque fois.

### Ajouter un modèle {#adding-a-template}

1. Cliquez sur l'onglet **Modèles**, puis sur **Ajouter un modèle**.
2. Saisissez un **Nom du modèle** (affiché lors du choix d'un modèle).
3. Renseignez le **Titre de l'événement**, la **Description de l'événement** et la **Durée (minutes)** à utiliser pour les nouveaux événements.
4. Vous pouvez éventuellement cocher les **Salles** et les **Ressources** à réserver. Les deux listes sont regroupées par catégorie et n'affichent que les salles et ressources actives. Les ressources sont réservées à raison d'une unité chacune.
5. Cliquez sur **Enregistrer**.

La liste des modèles affiche le **Nom du modèle**, le **Titre de l'événement** et la **Durée (minutes)**.

Lors de la création d'un nouvel événement, choisissez le modèle dans la liste **Modèle** de l'éditeur d'événements pour remplir le titre, la description, les salles et les ressources, et pour définir l'heure de fin à partir de la durée du modèle (définissez d'abord le **Début** ; la durée est ignorée pour un événement de toute la journée). Vous choisissez toujours le **Groupe** de l'événement, et vous pouvez modifier tout ce que le modèle a renseigné avant d'enregistrer. La liste **Modèle** n'apparaît qu'une fois qu'au moins un modèle existe.

## Articles connexes {#related-articles}

- [Calendrier de disponibilité](./availability.md) -- voir toutes les réservations d'un coup d'œil et réserver directement des salles ou des ressources
- [Approbations du calendrier](./approvals.md) -- approuver ou refuser les demandes de réservation de salles et de ressources
- [Création de calendriers](./creating-calendars.md) -- configurer les calendriers d'événements
- [Création de groupes](../groups/creating-groups.md) -- configurer les groupes pouvant réserver des salles et des ressources
