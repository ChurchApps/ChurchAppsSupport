---
title: "Approbations du calendrier"
description: "Examinez les demandes de réservation de salles et de ressources en attente dans B1 Admin, vérifiez les conflits, approuvez ou refusez-les, et consultez les décisions passées dans l'historique."
---

# Approbations du calendrier

<div class="article-intro">

La page Approbations est l'endroit où les administrateurs examinent les demandes de réservation de salles et de ressources en attente, ainsi que les événements du calendrier qui doivent être approuvés avant d'être publiés.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez des salles ou des ressources avec un **Groupe d'approbation** dans [Salles et ressources](./rooms-resources.md)
- Vous devez disposer de l'autorisation **Modifier le contenu**, ou de **Résoudre les conflits et approbations du calendrier** (les deux se trouvent dans la section **Contenu** de [Rôles et autorisations](../settings/roles-permissions.md)). Sans **Modifier le contenu**, le menu **Calendriers** n'est pas affiché — ouvrez alors Approbations depuis le lien des approbations en attente du **Tableau de bord** ou depuis le courriel d'approbation.

</div>

## Ouvrir les approbations {#opening-approvals}

Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Calendriers** et cliquez sur **Approbations**. Les demandes de réservation en attente et les événements en attente d'examen sont listés ici. Utilisez les boutons **En attente** et **Historique** en haut pour passer des demandes qui nécessitent encore une décision à celles qui ont déjà été tranchées.

## Demandes de réservation {#booking-requests}

Lorsqu'une personne réserve une salle ou une ressource qui possède un **Groupe d'approbation**, et qu'elle ne fait pas partie de ce groupe, la demande apparaît dans la section **Demandes de salles et ressources**. (Les réservations faites par les membres du Groupe d'approbation sont approuvées automatiquement.) Les membres du Groupe d'approbation reçoivent aussi un courriel récapitulatif listant les nouvelles demandes en attente de leur groupe, avec un lien vers cette page ; ces récapitulatifs partent environ toutes les demi-heures, de sorte qu'un seul courriel peut couvrir plusieurs demandes. Chaque ligne affiche :

- Le nom et la date/heure de l'événement
- La salle ou la ressource demandée (avec la quantité pour les ressources à plusieurs unités)
- **Demandé par**, la personne qui l'a demandée, avec un lien vers sa fiche
- Un badge de statut indiquant si la demande comporte des conflits

### Indicateurs de conflit {#conflict-indicators}

Si une demande chevauche une autre réservation ou un blocage pour la même salle ou la même ressource, son statut affiche un badge **Conflits** ; passez la souris dessus pour voir les détails. Les demandes sans chevauchement affichent **Aucun conflit**. Examinez attentivement les demandes en conflit avant d'en approuver une.

### Approuver ou refuser {#approving-or-rejecting}

Passez la souris sur une demande de réservation et cliquez sur **Approuver** ou **Refuser**. Le demandeur est informé de la décision (voir [Refuser avec un motif](#rejecting-with-a-reason)), et un message « Réservation approuvée. » ou « Réservation refusée. » le confirme. Les réservations approuvées bloquent la salle ou la ressource pour l'événement ; les réservations refusées libèrent le créneau pour d'autres.

Chaque demande de réservation comporte aussi **Modifier**, qui ouvre l'événement auquel appartient la réservation, et **Supprimer**, qui retire uniquement la demande de salle ou de ressource après confirmation (l'événement lui-même reste). Supprimer exige l'autorisation **Modifier le contenu**. Les deux actions sont aussi disponibles dans **Historique**.

Lorsque vous cliquez sur **Approuver**, une boîte de dialogue **Approuver la réservation** s'ouvre afin que vous puissiez aussi publier l'événement à la même étape :

1. Cochez **Publier dans le calendrier public** pour rendre l'événement public sur le calendrier de son groupe. Laissez la case décochée pour approuver la réservation sans modifier la visibilité de l'événement.
2. Une fois **Publier dans le calendrier public** coché, vous pouvez éventuellement choisir un calendrier organisé dans **Ajouter aussi au calendrier** pour ajouter l'événement à l'un de vos [calendriers organisés](./curated-calendar.md). Laissez sur **Aucun** pour ignorer cette étape. (Cette case n'apparaît que si vous avez l'autorisation **Modifier le contenu** ; **Résoudre les conflits et approbations du calendrier** seule permet de publier, mais pas d'ajouter à un calendrier organisé.)
3. Cliquez sur **Approuver**.

## Refuser avec un motif {#rejecting-with-a-reason}

Cliquer sur **Refuser** pour une réservation ou une demande d'événement ouvre la boîte de dialogue **Refuser la demande**, qui demande « Êtes-vous sûr de vouloir refuser cette demande ? » et propose une case **Motif (facultatif)** (jusqu'à 500 caractères).

1. Saisissez le motif si vous voulez que le demandeur sache pourquoi, par exemple « La salle est en cours de réfection ce semestre-là ; essayez la chapelle. » Laissez vide pour n'envoyer que la décision.
2. Cliquez sur **Refuser**.

Le demandeur reçoit une notification dans l'application B1. Sans motif, elle indique par exemple *Votre demande pour la salle communautaire pour « Soirée jeunes » a été refusée.* ; avec un motif, le texte que vous avez saisi suit la décision après deux-points. Les approbations envoient la même notification avec le mot *approuvée*. La notification renvoie à la page **Mes demandes** du membre.

## Événements en attente {#pending-events}

Les événements demandés par les membres (par exemple depuis **Demander un événement** dans l'application B1) apparaissent dans la section **Demandes d'événements** avec leur date, leur **Description** et **Demandé par**. Cliquez sur **Approuver** pour publier l'événement : sa **Visibilité** passe à **Publique** afin qu'il apparaisse sur le calendrier de son groupe. Cliquez sur **Refuser** pour le rejeter ; l'événement est conservé mais passe à **Privé**, et le membre en est informé, avec votre motif si vous en donnez un (voir [Refuser avec un motif](#rejecting-with-a-reason)). Cliquez sur **Modifier** pour corriger les détails de la demande avant de décider, ou sur **Supprimer** pour la retirer complètement (après confirmation).

Lorsqu'un membre soumet une demande, les personnes autorisées à l'approuver reçoivent une notification dans B1, par exemple *Donald Clark a demandé un événement : « Youth Retreat »*, qui ouvre cette page. Il s'agit des personnes qui ont l'autorisation **Modifier le contenu** ou **Résoudre les conflits et approbations du calendrier** (ou de vos administrateurs de domaine, si personne d'autre n'a ces autorisations), à l'exclusion du membre qui a fait la demande.

Les demandes des membres n'appartiennent pas à un groupe ; l'éditeur affiche donc **(aucun groupe)** dans **Groupe**. Vous pouvez enregistrer vos modifications sans choisir de groupe, ou en choisir un si l'événement appartient à un ministère. Les membres peuvent aussi saisir un **Lieu** facultatif pour les événements qui ne se déroulent pas dans le bâtiment de l'église ; il apparaît dans le champ **Lieu** de l'éditeur.

:::tip
Configurez un Groupe d'approbation sur une salle dans [Salles et ressources](./rooms-resources.md) pour exiger une approbation pour cette salle. Les groupes qui y ont accès peuvent alors demander la salle lors de la création d'événements, et ces demandes arrivent sur cette page.
:::

## Discuter d'une demande avec le demandeur {#discussing-a-request}

Pour poser une question ou discuter des détails avant de décider, cliquez sur **Discuter** sur une demande d'événement (dans **En attente** ou **Historique**). La fenêtre **Discuter de la demande** affiche le titre de l'événement et le nom du demandeur, et contient un fil de messages entre le personnel du calendrier et ce membre. Saisissez votre message et envoyez-le. Le membre voit le fil sous **Mes demandes** dans l'application B1 et reçoit une notification lorsque vous répondez. Une fois qu'une demande comporte des messages, son lien indique leur nombre, par exemple **Discuter (3)**.

- Seuls le demandeur et le personnel ayant l'autorisation **Modifier le contenu** ou **Résoudre les conflits et approbations du calendrier** peuvent lire le fil ou y écrire. Il est distinct des notes internes de l'événement, qui ne sont donc jamais montrées au membre.
- Lorsque le membre répond, le personnel ayant écrit dans le fil, ainsi que la personne qui a approuvé ou refusé la demande, reçoivent une notification. Celle-ci ouvre cette page avec le fil de la demande déjà affiché.
- Discuter d'une demande ne l'approuve ni ne la refuse. Utilisez **Approuver** et **Refuser** lorsque vous êtes prêt.

## Rédiger vos propres instructions de demande {#request-instructions}

En haut de la page **Demander un événement** de l'application B1, on lit « Le personnel approuve chaque salle et chaque élément. » par défaut. Vous pouvez remplacer cette ligne par vos propres consignes de réservation, délais de préavis ou conditions.

1. Dans le [menu Jump](../introduction.md#getting-around-with-the-jump-menu), développez **Mobile** et cliquez sur **Portail des membres** (la page **Paramètres du portail**). Vous avez besoin de l'autorisation **Modifier les paramètres de l'église**.
2. Sous **Page de demande d'événement**, saisissez votre texte dans **Instructions de demande d'événement** (jusqu'à 1 000 caractères). Les sauts de ligne sont conservés.
3. Cliquez sur **Enregistrer** au bas de la page.

Les membres voient votre texte en haut de la page la prochaine fois qu'ils l'ouvrent. Effacez la case et enregistrez pour revenir à la ligne par défaut. Voir [Demander des événements et des salles](../../b1-church/events/requesting-events.md) pour ce que voient les membres.

## Changer le demandeur d'une demande {#changing-who-a-request-is-for}

Si vous avez saisi une demande au nom d'un membre, par exemple lorsqu'il a appelé le bureau, elle est listée à votre nom. Cliquez sur l'icône d'échange à côté du nom sous **Demandé par** (dans l'une ou l'autre section, sur **En attente** ou **Historique**), recherchez le membre et cliquez sur **Déplacer vers cette personne**. La demande entière est déplacée : la demande d'événement et chaque réservation de salle et de ressource qui s'y rattache. Le membre reçoit alors la notification d'approbation ou de refus, voit la demande sous **Mes demandes** dans l'application B1, et elle apparaît dans la section des demandes de sa fiche personne. Déplacer une demande ne change pas son statut d'approbation.

## Historique {#history}

Les demandes approuvées et refusées restent sur la page. Cliquez sur **Historique** en haut des Approbations pour les voir ; cliquez sur **En attente** pour revenir aux demandes ouvertes.

- **Demandes de salles et ressources** liste chaque réservation tranchée avec l'événement, la salle ou la ressource, **Demandé par**, un badge **Approuvé** ou **Refusé**, et **Décidé**, qui indique qui a pris la décision et à quelle date. Les demandes tranchées le plus récemment sont listées en premier.
- **Demandes d'événements** liste chaque événement tranché avec sa description, **Demandé par**, un badge **Approuvé** ou **Refusé**, et **Décidé**, qui indique qui a pris la décision et à quelle date. Les anciennes demandes d'événements, tranchées avant que B1 ne commence à l'enregistrer, affichent un tiret à la place.

Vous pouvez changer d'avis depuis l'historique : une demande approuvée comporte une action **Refuser** et une demande refusée comporte une action **Approuver**. Refuser une demande d'événement que vous aviez approuvée la retire du calendrier public. Les demandes d'événements peuvent aussi être modifiées ou supprimées ici.

Cliquez sur un nom sous **Demandé par** pour ouvrir la fiche de cette personne.

## Articles connexes {#related-articles}

- [Salles, ressources et planification](./rooms-resources.md) — configurer les salles et ressources réservables
- [Création de calendriers](./creating-calendars.md) — gérer les calendriers et les événements
- [Demander des événements et des salles](../../b1-church/events/requesting-events.md) — comment les membres soumettent leurs demandes
