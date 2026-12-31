---
title: "Lots de dons"
description: "Regroupez les offrandes en lots de dons dans B1 Admin, puis fermez, imprimez ou exportez chacun d'eux pour que les totaux correspondent à vos dépôts bancaires."
---

# Lots de dons

<div class="article-intro">

Les lots regroupent vos dons pour faciliter le suivi et le rapprochement. Un lot type correspond à une seule collecte, comme une offrande du dimanche ou un événement spécial. Utiliser des lots vous aide à rester organisé et permet de vérifier facilement que vos registres correspondent aux dépôts réels.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Assurez-vous d'avoir [configuré vos fonds](funds.md) pour qu'ils soient disponibles lors de la saisie des dons
- Vous aurez besoin de l'autorisation **Voir les résumés des dons**, **Modifier les dons** ou **Saisir des dons** pour voir la page Lots (voir [Qui peut modifier un lot](#who-can-change-a-batch))

</div>

## La page Lots

Lorsque vous accédez à **Dons > Lots**, vous voyez la liste de vos lots. Chaque ligne affiche :

- **Nom** -- le libellé que vous avez donné au lot
- **Date** -- la date de la collecte
- **Dons** -- le nombre de dons individuels dans le lot
- **Total** -- le montant total en dollars
- **Statut** -- **Ouvert** ou **Fermé** (voir [Fermer et rouvrir un lot](#closing-and-reopening-a-batch))

Au-dessus de la liste, des boutons d'année vous permettent d'afficher uniquement les lots d'une année, ou **Tous** les lots. À côté, les boutons de statut **Tous**, **Ouverts** et **Fermés** filtrent la liste par statut. La page s'ouvre sur **Ouverts**, pour voir les lots encore en cours de traitement, et les lots terminés sont accessibles en un clic sous **Fermés** ou **Tous**. Si tous les lots sont fermés, la liste l'indique et vous oriente vers **Tous**. Un résumé d'une ligne indique le nombre de lots, le nombre de dons et le montant total des lots affichés.

Sur un téléphone, chaque lot apparaît sous forme de carte empilée dont les champs sont étiquetés (par exemple **Dons** et **Total**), et les commandes de tri de la liste restent au-dessus des cartes.

## Créer un nouveau lot

1. Cliquez sur **Ajouter un lot** en haut de la page.
2. Saisissez un nom descriptif (par exemple « Offrande du dimanche - 9 févr. »). Le nom est facultatif, mais un nom clair facilite la recherche du lot plus tard.
3. Sélectionnez la date de la collecte. Elle commence à la date du jour.
4. Cliquez sur **Enregistrer**.

Votre nouveau lot apparaît dans la liste, prêt à recevoir des dons.

Pour créer plusieurs lots hebdomadaires à la suite, cliquez sur **Enregistrer et en ajouter un autre** au lieu de **Enregistrer**. B1 enregistre le lot et laisse le formulaire ouvert avec le lot suivant déjà rempli :

- La date est reportée d'une semaine.
- Un nom qui se termine par un nombre est incrémenté, ainsi *Semaine 1* devient *Semaine 2*.
- Un nom qui se termine par la date propre au lot est reporté avec elle, ainsi *Offrande du dimanche - 3 janv.* devient *Offrande du dimanche - 10 janv.*. Tout autre nom reste tel que vous l'avez saisi.

Modifiez l'une ou l'autre case si nécessaire, puis enregistrez à nouveau. Lorsque vous avez terminé, cliquez sur **Enregistrer** pour le dernier lot, ou sur **Annuler** si vous ne voulez pas de celui qui est rempli.

## Travailler avec les lots

- **Voir les dons** -- cliquez sur le nom d'un lot pour l'ouvrir et voir tous les dons individuels qu'il contient. Vous pouvez alors ajouter, modifier ou retirer des dons, ou cliquer sur **Importer un CSV** pour ajouter de nombreux dons d'un coup depuis un tableur (voir [Importer des dons depuis un fichier CSV](recording-donations.md#importing-donations-from-a-csv-file)).
- **Modifier les détails du lot** -- cliquez sur le bouton **Modifier** d'une ligne de lot (ou sur **Modifier le lot** en haut d'un lot ouvert) pour changer son nom ou sa date. Seules les personnes disposant de **Modifier les dons** voient **Supprimer** à cet endroit ; supprimer un lot supprime les dons qu'il contient, et si vous le supprimez depuis sa propre page, vous revenez à la liste des Lots.
- **Trier** -- utilisez les en-têtes de colonnes pour trier les lots par nom ou par date.
- **Exporter** -- cliquez sur **Exporter** en haut de la page pour télécharger les lots affichés sous forme de tableur (CSV).
- **Événements en échec** -- si votre passerelle de paiement a signalé des problèmes, un bouton **Événements en échec** (avec le nombre d'événements non résolus) apparaît en haut de la page. Cliquez dessus pour afficher ou masquer la liste des événements sous les lots, où vous pouvez marquer chacun comme résolu. Voir [Événements de passerelle en échec sur la page Lots](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Importer les dons manquants** -- cliquez sur **Importer les dons manquants** en haut de la page pour ouvrir l'outil [Importer les dons manquants](stripe-import.md). Le lien n'apparaît que lorsque la passerelle de dons de votre église est Stripe ou Kingdom Funding.

## Qui a saisi chaque don

Chaque don saisi dans un lot affiche **Saisi par** et le nom de la personne sous le nom du donateur, pour savoir qui l'a saisi sans feuille de signatures. B1 l'enregistre automatiquement à partir de la personne connectée, et modifier le don plus tard ne change pas cette information. Les dons importés avec **Importer un CSV** affichent la personne qui a lancé l'import.

Les dons en ligne, les dons ajoutés par l'outil [Importer les dons manquants](stripe-import.md), et les dons saisis avant l'ajout de cette fonctionnalité en novembre 2026 n'affichent aucun nom.

Sous la date de chaque don, **Saisi** indique la date et l'heure auxquelles le don a été enregistré dans B1, par exemple lorsqu'un don daté du dimanche a été saisi le lundi matin. Le lot imprimé affiche la même ligne.

## Fermer et rouvrir un lot {#closing-and-reopening-a-batch}

Une fois qu'un lot a été compté et déposé, fermez-le pour que ses dons restent exactement tels qu'ils étaient à la fermeture.

1. Ouvrez le lot.
2. Cliquez sur **Fermer le lot** en haut de la page.

L'étiquette de statut à côté du nom du lot passe de **Ouvert** à **Fermé**, le lot affiche **Fermé** dans la colonne **Statut** de la page Lots, et un avis en haut du lot indique qu'il est fermé. Tant qu'un lot est fermé, les personnes qui n'ont que l'autorisation **Saisir des dons** ne le voient plus du tout : il disparaît de leur page Lots, elles ne peuvent pas l'ouvrir, ajouter, modifier ou supprimer ses dons, ni changer son nom ou sa date. Fermer chaque lot compté est la façon de limiter une équipe de comptage à l'offrande qu'elle a devant elle.

Pour apporter à nouveau des modifications, ouvrez le lot et cliquez sur **Rouvrir le lot**. Les nouveaux lots commencent toujours ouverts.

:::info
Seules les personnes disposant de **Modifier les dons** voient les boutons **Fermer le lot** et **Rouvrir le lot**. Elles peuvent aussi modifier les dons d'un lot fermé si une correction est nécessaire, sans rouvrir le lot.
:::

## Qui peut modifier un lot {#who-can-change-a-batch}

Deux [autorisations de rôle](../settings/roles-permissions.md) permettent de travailler sur les lots :

- **Modifier les dons** -- accès complet : ajouter et supprimer des lots, les fermer et les rouvrir, et ajouter, modifier ou supprimer n'importe quel don, que le lot soit ouvert ou fermé.
- **Saisir des dons** -- pour les équipes de comptage et les bénévoles qui saisissent les offrandes. Ils peuvent ajouter des lots et ajouter, modifier ou supprimer des dons, mais uniquement tant que le lot est ouvert. Ils ne peuvent pas supprimer de lots, les fermer ou les rouvrir, ni modifier les dons reçus via les dons en ligne.

**Saisir des dons** fonctionne seul. Une personne qui n'a que cette autorisation voit **Dons** dans le menu de B1 Admin, qui mène directement à la page Lots. Elle n'y voit que les lots ouverts -- ni boutons de statut **Ouvert** / **Fermé**, ni **Imprimer** ni **Exporter** -- et peut cliquer sur le nom d'un lot pour l'ouvrir, voir les dons qu'il contient, et saisir, modifier ou supprimer des dons. Les lots fermés, **Résumé**, **Fonds**, **Campagnes**, **Relevés de dons**, l'impression de tous les lots et l'historique de dons de chaque donateur restent cachés pour elle. Ajoutez **Voir les dons** uniquement pour le personnel qui a besoin de cet historique, des lots fermés, et des boutons **Imprimer** et **Exporter** de la page Lots.

:::tip
Une configuration courante consiste à créer un rôle « Équipe de comptage » avec uniquement **Saisir des dons**, et un trésorier avec **Modifier les dons** qui ferme chaque lot une fois le dépôt rapproché. Une fois le lot fermé, l'équipe de comptage ne le voit plus.
:::

## Imprimer un lot

Ouvrez un lot et cliquez sur **Imprimer** au-dessus de la liste des dons pour imprimer une copie papier destinée à votre équipe de comptage ou à vos registres de dépôt. L'impression comprend :

- L'en-tête de votre église -- votre logo (le **Logo sur fond clair** de [Site web > Apparence](../website/appearance.md), si vous en avez téléversé un) avec le nom de votre église en dessous -- puis le nom du lot et la date du lot
- Chaque don du lot, avec le nom du donateur, la personne qui l'a saisi, le mode de paiement, les notes, la date (avec l'heure de saisie) et le montant (les dons remboursés sont barrés et marqués comme remboursés, et ne sont pas inclus dans les sous-totaux)
- **Sous-totaux par fonds** -- le total donné à chaque fonds dans le lot
- **Total du lot** -- le montant combiné de l'ensemble du lot

Le bouton **Imprimer** n'apparaît qu'une fois que le lot contient au moins un don.

### Imprimer plusieurs lots à la fois

Pour imprimer tous les lots d'une période en une seule fois -- par exemple, tous les dépôts du mois dernier -- cliquez sur **Imprimer** en haut de la page **Lots**, à côté d'**Exporter**. La page **Imprimer les lots** s'ouvre avec une **Date de début** et une **Date de fin** correspondant aux lots affichés à l'écran : du 1er janvier au 31 décembre de l'année choisie, ou de la plus ancienne à la plus récente date de lot lorsque **Tous** est sélectionné. Modifiez l'une de ces dates pour choisir une autre plage.

Chaque lot daté dans la plage (y compris les dates de début et de fin) s'imprime par ordre de date, un lot par page, selon la même mise en page qu'une impression de lot unique. Les lots sans dons sont omis ; si aucun lot de la plage ne contient de dons, vous verrez « Aucun lot avec des dons dans cette plage de dates. » Cliquez sur **Imprimer** pour ouvrir la boîte de dialogue d'impression de votre navigateur, ou sur **Fermer** pour revenir à la liste des lots.

## Exporter un lot vers QuickBooks Online

Ouvrez un lot et cliquez sur **Exporter pour QuickBooks** pour télécharger le lot sous forme d'écriture comptable que QuickBooks Online peut importer (**Paramètres > Importer des données > Écritures de journal**). Le fichier contient un débit sur **Fonds non déposés** pour le total du lot et un crédit par fonds, en utilisant le nom de chaque fonds comme nom de compte. QuickBooks vous demande de faire correspondre ces noms à votre plan comptable lors de l'import ; nommez donc vos fonds comme votre comptable nomme les comptes de produits, ou faites la correspondance une fois lors de l'import.

:::tip
Nommez vos lots de manière cohérente pour les retrouver facilement plus tard. Inclure la date et le type de collecte (par exemple « Dimanche matin - 2025-02-09 ») garde votre liste organisée à mesure qu'elle s'allonge.
:::

## Étapes suivantes

Une fois que vous avez un lot, consultez [Enregistrer des dons](recording-donations.md) pour apprendre à ajouter des dons individuels. Vous pouvez aussi [importer les dons manquants](stripe-import.md) depuis Stripe ou Kingdom Funding.

Vous cherchez la page **Lots** sous **Paramètres** ? Celle-ci suit les modifications et importations groupées de personnes et de groupes, qui peuvent être annulées ; consultez [Lots (Paramètres)](../settings/batches.md).
