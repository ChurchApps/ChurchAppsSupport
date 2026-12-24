---
title: "Gestion des inscriptions"
description: "Utilisez les pages Inscriptions de B1 Admin pour trouver les événements avec inscriptions, consulter la liste, la filtrer, ajouter des participants, voir les réponses, exporter un CSV, partager le lien de l'événement, et annuler, rétablir, promouvoir ou supprimer des inscriptions."
---

# Gestion des inscriptions

<div class="article-intro">

Une fois les inscriptions activées pour un événement, les pages **Inscriptions** de B1 Admin vous permettent de suivre les inscriptions qui arrivent et de gérer la liste des inscrits. La page de liste affiche chaque événement qui accepte les inscriptions, avec son taux de remplissage ; la page propre à un événement présente chaque inscription avec ses personnes, types de participants, paiements et statut, ainsi que les actions nécessaires le jour de l'événement et dans les semaines qui précèdent.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Activez les inscriptions pour au moins un événement -- voir [Activer les inscriptions à un événement](./creating-calendars.md#enabling-event-registration)
- Vous avez besoin de l'autorisation **Voir les inscriptions** pour ouvrir les pages Inscriptions et voir la liste des inscrits. Pour modifier quoi que ce soit (ajouter des participants, annuler, rétablir, promouvoir, supprimer, enregistrer des paiements, envoyer des rappels de solde, ou modifier les types de participants, les choix et les codes de réduction), il vous faut aussi **Modifier les inscriptions**. **Modifier le contenu** ouvre également les pages et permet de modifier les paramètres d'inscription d'un événement, mais n'affiche pas la liste à lui seul. Ces trois autorisations se trouvent dans la section **Contenu** de [Rôles et autorisations](../settings/roles-permissions.md). Un responsable du groupe de l'événement peut lire la liste sans **Voir les inscriptions**.

</div>

## La liste des inscriptions {#the-registrations-list}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Calendriers**, puis cliquez sur **Inscriptions** (ou accédez à **/registrations**).
2. La page **Inscriptions aux événements** répertorie chaque événement dont les inscriptions sont activées, dans un tableau avec les colonnes **Événement**, **Date**, **Inscriptions** et **Étiquettes**. La colonne **Inscriptions** affiche le nombre de personnes inscrites, ou une barre `personnes / capacité` lorsque l'événement a une **Capacité** ; la barre passe au rouge lorsqu'elle atteint ou dépasse la capacité.
3. Cliquez sur **À venir** (par défaut, le plus proche en premier) ou **Passés** (le plus récent en premier) pour changer de liste. Un événement passe dans **Passés** une fois terminé ; un événement récurrent reste à venir tant qu'une autre date est prévue. La ligne au-dessus du tableau indique le nombre d'événements affichés.
4. Saisissez dans **Rechercher des événements** pour filtrer par titre ou étiquette, et cliquez sur **Effacer** pour réinitialiser.
5. Cliquez sur le nom d'un événement pour ouvrir sa page d'inscriptions.

Le bouton **Activer les inscriptions** en haut (et le lien **Calendriers** à côté) vous mène à vos calendriers, car les inscriptions s'activent depuis l'événement lui-même : cliquez sur l'événement dans un calendrier et choisissez **Gérer les inscriptions**. Si aucun événement n'a encore d'inscriptions, la page indique « Aucun événement n'a encore d'inscriptions activées. » avec le même raccourci.

## La page d'inscriptions d'un événement {#the-events-registration-page}

La page de l'événement (**/registrations/** suivi de l'identifiant de l'événement) comporte deux zones.

La **colonne de gauche** affiche le titre et la date de l'événement, ainsi que ces commandes :

- **Modifier les paramètres** -- Affiche la carte **Paramètres d'inscription** à la place de la liste. C'est ici que vous activez ou désactivez les inscriptions et que vous définissez la capacité, les dates, les questions et les tarifs ; voir [Activer les inscriptions à un événement](./creating-calendars.md#enabling-event-registration) et [Inscriptions payantes](./paid-registrations.md). Cliquez sur **Inscriptions** (ou sur le lien de retour) pour revenir à la liste.
- **Liste des inscriptions** -- Revient à la page de liste.
- Un compteur **personnes inscrites** : l'inscrit principal plus chaque personne de chaque inscription en attente ou confirmée, de sorte qu'une famille de quatre compte pour quatre. Avec une **Capacité**, il affiche `personnes / capacité` avec une barre de progression qui passe au rouge lorsqu'elle est pleine. Si des personnes sont en liste d'attente, une ligne indique leur nombre, par exemple *3 en liste d'attente*.
- Les **Étiquettes** de l'événement, lorsqu'il en a.
- La section **Rappels** de l'événement, où vous pouvez configurer et envoyer des [rappels d'événement](./event-reminders.md) sans ouvrir l'éditeur d'événement.

La **zone principale** est la carte **Inscriptions**. Son titre compte les **inscriptions**, par exemple *Inscriptions (18)*. Une inscription peut regrouper plusieurs personnes ; comparez donc plutôt le compteur **personnes inscrites** à la capacité. Seules les inscriptions en attente et confirmées sont comptées ; lorsque des inscriptions sont en liste d'attente, le titre ajoute *· 3 en liste d'attente*.

## Lire la liste {#reading-the-roster}

Chaque ligne correspond à une inscription :

| Colonne | Signification |
|--------|---------|
| **Nom** | Toutes les personnes de l'inscription, séparées par des virgules. Une inscription dont les personnes n'ont pas pu être chargées affiche **Inconnu**. |
| **Membres** | Le nombre de personnes sur l'inscription. |
| **Type** | Les [types de participants](./paid-registrations.md#attendee-types) des personnes inscrites, si l'événement les utilise. |
| **Payé / Total** | Pour les événements payants, le montant payé par rapport au total, avec le solde restant dans un badge d'avertissement lorsqu'il reste dû. |
| **Statut** | **Confirmée**, **En attente** (réserve une place mais doit encore de l'argent), **En liste d'attente** ou **Annulée**. Une inscription en liste d'attente affiche aussi sa position dans la file, par exemple *n° 2*. |
| **Date** | Le jour où l'inscription a été faite. |

Si vous voyez le message « Vous n'avez pas l'autorisation de voir qui s'est inscrit. », demandez à un administrateur l'autorisation de voir les inscriptions ; voir [Rôles et autorisations](../settings/roles-permissions.md).

Lorsque l'événement a des types de participants, des pastilles au-dessus du tableau indiquent le nombre de participants actifs de chaque type, par exemple *Adulte : 14* et *Enfant : 9*.

### Filtrer {#filtering}

Saisissez dans **Rechercher des noms** pour trouver une personne dans la liste. Les pastilles de filtre au-dessus du tableau restreignent la liste. Cliquez sur une pastille pour l'activer et de nouveau pour la désactiver ; vous pouvez les combiner.

- **Confirmée**, **En attente**, **En liste d'attente** et **Annulée** -- Affichent un statut. Une pastille n'apparaît que si au moins une inscription a ce statut.
- Une pastille par type de participant -- Affichée lorsque l'événement a plus d'un type. Affiche les inscriptions comportant au moins un participant de ce type.
- **Solde dû** -- Affiche les inscriptions qui doivent encore de l'argent. Affiché uniquement lorsque quelqu'un doit.
- **Questions sans réponse uniquement** -- Affichée lorsque l'événement a des **Questions d'inscription**. Affiche les inscriptions qui n'ont pas encore répondu.

Si rien ne correspond, la liste indique « Aucune inscription ne correspond à ces filtres. »

## Actions sur la liste {#roster-actions}

Les boutons en haut de la carte **Inscriptions** :

- **Envoyer un rappel de solde** -- Apparaît lorsque quelqu'un doit de l'argent. Envoie un courriel à chaque inscrit en attente ou confirmé ayant un solde. Voir [Envoyer des rappels de solde](./paid-registrations.md#sending-balance-reminders).
- **Ajouter un participant** -- Inscrit une personne qui s'est inscrite hors ligne ou par téléphone. Sur un événement avec types de participants, choisissez d'abord le **Type** (la page indique « Sélectionnez un type de participant pour continuer. » tant que vous ne l'avez pas fait), puis recherchez la personne et cliquez sur elle. Son inscription est enregistrée immédiatement : pour un événement gratuit, elle est **Confirmée** ; pour un événement payant, elle est **En attente** avec le montant total comme solde dû (rien n'est débité). Si l'événement est complet, la personne est **En liste d'attente** lorsque l'événement a une liste d'attente (et un courriel lui est envoyé à ce sujet) ; sinon, vous voyez « Cet événement a atteint sa capacité. Il n'y a pas de place pour tout le monde sur cette inscription. » Une personne déjà inscrite à un autre événement actif ne peut pas être ajoutée de nouveau.
- **Partager** -- Ouvre le lien public de l'événement et le code QR pour que des personnes extérieures à votre base puissent s'inscrire. Voir [Partager le lien d'un événement](./creating-calendars.md#sharing-an-event-link).
- **Exporter en CSV** -- Télécharge un fichier nommé `registrations-` suivi du titre de l'événement. Chaque ligne comporte **Nom**, **Membres**, **Types de participants**, **Choix** (avec quantités), **Payé**, **Total**, **Solde**, **Statut**, **Date**, et une colonne par question d'inscription. Seules les inscriptions actuellement affichées sont exportées ; définissez donc vos filtres au préalable. Les invités inscrits sans fiche de personne sont listés comme **Invité**.

Les icônes à la fin de chaque ligne (survolez-les pour voir leur nom) :

- **Détails de l'inscription** -- Ouvre une fenêtre avec les personnes de l'inscription et leurs types, les choix avec quantités et prix, **Payé** et **Solde**, un tableau des **Paiements**, et les réponses de l'inscrit lorsque l'événement a des questions. Depuis ici, vous pouvez **Modifier** l'inscription, **Enregistrer un paiement**, **Enregistrer un remboursement**, ou **Rembourser** un paiement en ligne -- voir [Modifier une inscription](./paid-registrations.md#editing-a-registration) et [Enregistrer des paiements et des remboursements](./paid-registrations.md#recording-payments-and-refunds).
- **Voir les réponses** -- Affichée lorsque l'événement a des **Questions d'inscription** et que cette inscription y a répondu. Ouvre le formulaire soumis.
- **Promouvoir** -- Affichée sur les lignes en liste d'attente. Confirmez « Promouvoir cet inscrit en liste d'attente au statut confirmé ? » pour lui attribuer une place. La personne reçoit un courriel indiquant qu'une place s'est libérée ; si elle doit de l'argent, elle reste **En attente** jusqu'au paiement. S'il n'y a pas assez de place pour tout le monde sur l'inscription, vous voyez « Aucune place disponible pour la promotion » -- augmentez d'abord la **Capacité**.
- **Annuler l'inscription** -- Demande « Annuler cette inscription ? » et la marque **Annulée**. L'inscrit reçoit un courriel d'annulation, les places sont libérées, et si l'événement a une liste d'attente, les inscriptions suivantes qui tiennent dans les places libérées sont promues automatiquement. Les paiements restent enregistrés.
- **Rétablir** -- Affiché à la place d'Annuler sur une ligne annulée. L'inscription devient **En attente** si elle doit encore de l'argent, ou **Confirmée** sinon. B1 refuse, avec un message, lorsque l'événement n'a plus de place pour tout le monde, qu'un type de participant est complet, que son code de réduction n'a plus d'utilisations, ou que la personne s'est réinscrite depuis sur une autre inscription.
- **Supprimer** -- Demande « Supprimer définitivement cette inscription ? » et la retire pour de bon. Une inscription comportant des paiements ne peut pas être supprimée : B1 affiche « Cette inscription a des paiements, elle ne peut donc pas être supprimée. Annulez-la plutôt pour conserver les traces de paiement. » La suppression libère aussi une place pour la liste d'attente.

:::tip
Le jour de l'événement, filtrez par **Confirmée** et **En attente** et utilisez **Exporter en CSV** pour obtenir une feuille d'enregistrement, ou gardez cette page ouverte et utilisez **Ajouter un participant** pour les personnes qui arrivent sans inscription.
:::

## Articles connexes {#related-articles}

- [Activer les inscriptions à un événement](./creating-calendars.md#enabling-event-registration) -- activer les inscriptions et définir la capacité, les dates, les questions et le message de confirmation
- [Inscriptions payantes](./paid-registrations.md) -- types de participants, choix, codes de réduction, paiements, remboursements et rappels de solde
- [Rappels d'événement](./event-reminders.md) -- rappeler aux inscrits avant l'événement
- [S'inscrire à un événement](../../b1-church/events/registering.md) -- ce que voient les membres lorsqu'ils s'inscrivent
- [Mes inscriptions](../../b1-church/events/my-registrations.md) -- comment les membres règlent leur solde et annulent
