---
title: "Créer des calendriers"
description: "Créez un calendrier dans B1 Admin, connectez des groupes ou importez des fichiers .ics, et gérez ses événements, inscriptions et notes depuis un seul endroit."
---

# Créer des calendriers

<div class="article-intro">

Créer un calendrier dans B1 Admin vous permet de construire une vue organisée des événements en connectant un ou plusieurs groupes. Les événements sont gérés par les responsables de groupe au sein de leurs groupes, et votre calendrier les affiche au même endroit. Les administrateurs disposant d'un accès en modification peuvent ajouter ou modifier des événements pour n'importe quel groupe. Les responsables de groupe qui ne sont pas administrateurs ne peuvent gérer que les événements des groupes qu'ils dirigent.

</div>

## Vidéo de formation

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez les [groupes](../groups/creating-groups.md) dont vous voulez inclure les événements dans votre calendrier
- Vous devez disposer de l'autorisation **Modifier le contenu**

</div>

## Créer un nouveau calendrier

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Calendriers**, puis cliquez sur **Calendriers**.
2. Cliquez sur **Ajouter un calendrier** en haut de la page. Le formulaire de nouveau calendrier s'ouvre sous la liste des calendriers.
3. Saisissez un **Nom du calendrier** (par exemple, « Événements du ministère jeunesse » ou « Calendrier principal de l'église »).
4. Cliquez sur **Créer** pour enregistrer votre nouveau calendrier.

Pour renommer ou supprimer un calendrier plus tard, survolez sa ligne sur la page Calendriers et cliquez sur **Modifier** (ou cliquez sur **Modifier** sur la page de détails du calendrier).

## La page de détails du calendrier {#the-calendar-detail-page}

Après avoir créé un calendrier, cliquez sur son nom (ou survolez sa ligne et cliquez sur **Gérer les événements**) pour ouvrir la page de détails. Cette page comporte deux zones principales :

- **Colonne de gauche** -- Le nom du calendrier avec ses actions (**Nouvel événement**, **Modifier**, **Importer un .ics**, **Imprimer** et **Code d'intégration**), un lien vers les approbations en attente, et la liste **Groupes dans le calendrier** indiquant les groupes inclus dans ce calendrier. Cliquez sur **Retirer** à côté d'un groupe pour le retirer du calendrier.
- **Zone principale** -- La vue **Événements du calendrier** affichant les événements provenant des groupes connectés, avec les boutons **S'abonner** et **Ajouter un groupe** au-dessus. Utilisez **Aujourd'hui**, **Précédent**, **Suivant** et les vues **Mois**, **Semaine**, **Jour** et **Agenda** pour naviguer. Chaque événement est affiché dans la couleur de son groupe. Les couleurs sont choisies automatiquement, et un groupe garde la même couleur sur chaque calendrier.

Cliquez sur **Imprimer** pour obtenir un mois imprimable. L'impression commence par le logo de l'église sur fond clair (issu de [Apparence](../website/appearance.md), si vous en avez défini un), le nom de l'église et le nom du calendrier. Les noms d'événements passent à la ligne au lieu d'être coupés, et les couleurs des groupes sont conservées.

## Connecter des groupes

Les groupes qui ont des événements dans le calendrier apparaissent automatiquement dans la liste **Groupes dans le calendrier**, à gauche de la page de détails.

1. Cliquez sur **Ajouter un groupe** au-dessus du calendrier pour associer un groupe à votre calendrier.
2. Choisissez le groupe dans **Sélectionner un groupe**. La liste comprend tous les groupes réguliers de votre église (les groupes créés sur la page [Groupes](../groups/creating-groups.md)), et pas seulement ceux dont vous faites partie. Les équipes de service ne sont pas listées.
3. Choisissez **Ajouter tous les événements du groupe**, ou **Ajouter des événements précis** puis cliquez sur chaque événement souhaité dans le petit calendrier qui apparaît (« Cliquer pour ajouter » ; un événement sélectionné devient vert, et cliquer à nouveau le désélectionne). Seuls les événements **publics** du groupe sont proposés ici. Si le groupe n'a aucun événement public, la boîte de dialogue indique « Aucun événement trouvé ».
4. Cliquez sur **Enregistrer**.

Chaque événement n'apparaît qu'une seule fois dans le calendrier. Si vous ajoutez un groupe entier, les événements de ce groupe que vous aviez déjà ajoutés un par un sont regroupés dans l'entrée du groupe, et sélectionner des événements précis d'un groupe déjà présent dans le calendrier n'ajoute rien de nouveau. Seuls les groupes ajoutés en entier sont listés sous **Groupes dans le calendrier**.

### Importer un fichier .ics

Utilisez **Importer un .ics** pour importer des événements depuis Google Agenda, Outlook, Calendrier Apple, Planning Center ou tout autre logiciel capable d'exporter un fichier `.ics`.

1. Exportez le calendrier depuis l'autre logiciel au format de fichier `.ics`.
2. Sur la page de détails du calendrier, cliquez sur **Importer un .ics**. La boîte de dialogue **Importer un calendrier .ics** s'ouvre.
3. Choisissez le **Groupe** auquel doivent appartenir les événements importés. Seuls les groupes réguliers sont listés.
4. Cliquez sur **Choisir un fichier .ics** et sélectionnez le fichier, ou collez le contenu du fichier dans **Ou collez le contenu .ics ici**.
5. Cliquez sur **Importer**. Un message tel que « 42 événements importés. » confirme le résultat. Le bouton **Importer** est alors désactivé pour ce fichier afin d'éviter un double import ; choisissez un autre fichier ou un autre groupe pour importer à nouveau.
6. Cliquez sur **Fermer**.

Chaque événement conserve son titre, sa description, son lieu, ses dates et heures de début et de fin, son indicateur « Toute la journée » et sa règle de répétition issus du fichier. Les événements sans titre sont nommés « (sans titre) », et jusqu'à 500 événements peuvent être importés d'un seul fichier. Les événements importés sont créés en **Public** dans le groupe choisi, et le groupe est ajouté à ce calendrier (comme entrée de groupe entier) afin que les événements apparaissent immédiatement. Si le fichier ne contient aucun événement, vous voyez « Aucun événement trouvé dans le fichier. » ; s'il est illisible, « Échec de l'importation. Vérifiez le contenu du fichier. »

:::info
Importer crée de vrais événements dans le groupe, exactement comme si un responsable les avait saisis. Pour intégrer un calendrier qui évolue sans cesse, indiquez plutôt aux personnes un [lien d'abonnement](./curated-calendar.md#sharing-your-calendar) et n'importez qu'une seule fois.
:::

### Retirer un événement du calendrier

Cliquez sur un événement du calendrier, puis cliquez sur **Retirer du calendrier**. Cela retire seulement l'événement de ce calendrier -- l'événement reste dans son groupe. Si l'événement se trouve dans le calendrier parce que tout son groupe a été ajouté, le retirer retire tous les événements de ce groupe de ce calendrier (les événements restent dans le groupe). Pour supprimer définitivement un événement, supprimez-le depuis le [calendrier du groupe](../groups/group-calendar.md).

:::tip
Connecter des groupes à votre calendrier est un excellent moyen de regrouper automatiquement les événements. Lorsqu'un responsable de groupe ajoute un événement à son [groupe](../groups/creating-groups.md), celui-ci peut apparaître dans le calendrier général de l'église sans aucun travail supplémentaire de votre part.
:::

:::info
Si vous souhaitez créer un calendrier unique qui regroupe les événements de nombreux groupes de votre église, consultez [Calendrier organisé](./curated-calendar.md) pour une méthode simplifiée.
:::

## Ajouter et modifier des événements {#adding-and-editing-events}

Cliquez sur **Nouvel événement** sur la page de détails du calendrier pour ajouter un événement, ou cliquez sur un événement du calendrier puis sur **Modifier** pour le changer. Le formulaire **Nouvel événement** / **Modifier l'événement** comporte les champs suivants :

- **Groupe** -- Le groupe auquel appartient l'événement. Les groupes réguliers sont listés ; les équipes de service ne le sont pas. Si votre église a des [modèles d'événement](./rooms-resources.md#event-templates), une zone **Modèle** apparaît également : choisissez-en un pour remplir le **Titre**, la **Description**, les **Salles** et les **Ressources**, et pour définir la **Fin** à partir de la durée du modèle (définissez d'abord le **Début** ; la durée est ignorée pour un événement de toute la journée). Choisissez **(aucun modèle)** pour laisser le formulaire tel quel.
- **Titre**
- **Photo de l'événement** -- Cliquez sur **Ajouter une photo** (ou sur la case vide) pour choisir ou téléverser une image, recadrée au format large 16:9. Cliquez sur **Changer la photo** pour la remplacer, ou sur **Supprimer la photo** pour la retirer. La photo s'affiche en haut de la page de l'événement sur votre site web et comme vignette lorsqu'un élément Calendrier affiche les **Événements à venir** (voir [Afficher les événements sur votre site web](#showing-events-on-your-website)).
- **Description** -- Affichée sur la page de l'événement sur votre site web. Le gras, les listes et les liens sont pris en charge.
- **Lieu** -- Facultatif. Où se déroule l'événement lorsqu'il ne se tient pas dans l'une de vos salles réservées, par exemple « Parc municipal, abri 3 ». Il est affiché dans la boîte de dialogue de l'événement sur le calendrier, sous **Où** sur la page de l'événement sur votre site web, ainsi que dans les flux de calendrier et le fichier de calendrier de l'événement.
- **Début** et **Fin**, **Répétition** et **Visibilité** (**Public** ou **Privé**).
- **Toute la journée** -- Activez cette option pour un événement sans horaire précis. **Début** et **Fin** deviennent des sélecteurs de date, et l'événement court du début de sa première date à la fin de sa dernière date.
- **Étiquettes** -- Libellés séparés par des virgules, par exemple `jeunesse, étudiants`. Un élément Calendrier de votre site web peut être configuré pour n'afficher que les événements portant une certaine étiquette. Il s'agit du même champ **Étiquettes** que celui des paramètres d'inscription de l'événement.
- **Qui peut voir les notes** et **Qui peut publier des notes** -- Qui peut lire et ajouter des notes à l'événement (voir [Notes de l'événement](#event-notes)). Choisissez **Personnel uniquement** (par défaut), **Responsables de groupe** (responsables du groupe de l'événement) ou **Membres du groupe** (toutes les personnes du groupe de l'événement, y compris ses responsables).
- **Salles** et **Ressources** -- Réservez l'espace et le matériel nécessaires à l'événement. Chaque liste n'affiche que les salles ou ressources actives, regroupées sous leurs rubriques de catégorie ; une salle affiche ses places et sa description sous son nom (par exemple *120 places · Projecteur et piano*). Cochez autant d'éléments que nécessaire. Pour une ressource dont votre église possède plusieurs exemplaires, une case **Quantité** apparaît sous la liste avec une mention telle que *3 disponibles* ; saisissez le nombre nécessaire à l'événement (jamais plus que ce que vous possédez). Une fois une salle ou une ressource choisie, vous pouvez aussi ajouter **Installation (min avant)** et **Rangement (min après)**, ou activer **Fenêtre de réservation personnalisée** -- voir [Réserver une salle ou une ressource](./availability.md#booking-a-room-or-resource). Un avertissement signale les conflits avec d'autres réservations ou blocages avant l'enregistrement. Voir [Salles, ressources et planification](./rooms-resources.md) pour configurer les salles et les ressources.
- **Rappels** -- Développez cette section pour envoyer des rappels avant l'événement. Voir [Rappels d'événement](./event-reminders.md).

**Groupe**, **Titre**, **Début** et **Fin** sont obligatoires pour un nouvel événement, et la fin doit être postérieure au début. Cliquez sur **Enregistrer**. Pour supprimer un événement, ouvrez-le dans l'éditeur et cliquez sur **Supprimer** (la suppression d'un événement récurrent demande de confirmer que toute la série sera supprimée).

Un événement demandé par un membre via **Demander un événement** dans l'application B1 n'a pas de groupe. Lorsque vous le modifiez (par exemple depuis [Approbations](./approvals.md)), **Groupe** affiche **(aucun groupe)** et vous pouvez enregistrer sans en choisir un, ou choisir un groupe s'il en fait partie.

### Événements récurrents {#repeating-events}

Cochez **Répétition** pour que l'événement se reproduise. Définissez d'abord le **Début**, car les options de répétition en dépendent. Les champs de récurrence apparaissent sous **Étiquettes** :

- **Intervalle** et **Fréquence** -- La fréquence de répétition : tous les *n* **jours**, **semaines** ou **mois**. Par exemple, 2 et **semaine** signifie une semaine sur deux.
- Hebdomadaire -- Boutons pour les jours de la semaine (**D L M M J V S**). Le jour de la semaine de la date de début est sélectionné pour vous ; cliquez sur d'autres jours pour les ajouter.
- Mensuel -- La zone **Le** propose **Le jour *N*** de chaque mois (la même date chaque mois) ou **Le *deuxième mardi*** du mois (le même jour de la semaine chaque mois, calculé à partir de la date de début).
- **Fin** -- **Jamais**, **Le** une **date de fin**, ou **Après** un nombre d'**occurrences**.

Le calendrier affiche chaque date de la série, et les réservations de salles et de ressources sont vérifiées pour détecter les conflits à chaque date. Pour modifier ou retirer une seule date plus tard, consultez [Modifier une date d'un événement récurrent](#changing-one-date-of-a-recurring-event).

### Dupliquer un événement {#duplicating-an-event}

Pour créer un événement semblable sans tout ressaisir, cliquez sur l'événement dans le calendrier puis sur **Dupliquer**. Un formulaire **Nouvel événement** s'ouvre, prérempli à partir de l'original :

- Le titre reçoit « (Copie) » à la fin.
- Le début et la fin sont déplacés à la date sur laquelle vous avez cliqué. Pour un événement récurrent, il s'agit de l'occurrence sur laquelle vous avez cliqué, et non de la première date de la série.
- La description, la photo, le lieu, le groupe, **Toute la journée**, la visibilité, les étiquettes et les paramètres de notes sont copiés.
- Les mêmes salles et ressources sont choisies, avec leurs quantités, ainsi que les minutes d'installation et de rangement ou la fenêtre de réservation personnalisée éventuelles.

La copie ne se répète pas et n'a ni rappels ni paramètres d'inscription. Modifiez ce dont vous avez besoin et cliquez sur **Enregistrer**. Ses réservations de salles et de ressources sont de nouvelles demandes, donc celles qui nécessitent une approbation vont dans [Approbations](./approvals.md) comme toute autre réservation. Rien n'est enregistré si vous fermez le formulaire sans enregistrer.



### Modifier une date d'un événement récurrent {#changing-one-date-of-a-recurring-event}

Lorsque vous cliquez sur une date d'un événement récurrent dans le calendrier, puis sur **Modifier**, l'enregistrement ou la suppression demande quelles dates modifier :

- **Cette date uniquement** -- Seule la date sur laquelle vous avez cliqué. À l'enregistrement, cette date devient un événement ponctuel distinct avec vos modifications, et le reste de la série reste inchangé. À la suppression, seule cette date est retirée, et les salles et ressources réservées par la série sont libérées pour cette date, afin que d'autres événements puissent les réserver et que le calendrier de [Disponibilités](./availability.md) ne les affiche plus comme occupées.
- **Cette date et toutes les suivantes** -- La série se termine la veille de la date sur laquelle vous avez cliqué. À l'enregistrement, vos modifications démarrent une nouvelle série à partir de cette date ; à la suppression, les dates restantes sont retirées.
- **Toutes les dates** -- La série entière, comme auparavant.

Le formulaire affiche la première date de la série, mais **Cette date uniquement** et **Cette date et toutes les suivantes** appliquent vos changements d'horaire à la date sur laquelle vous avez cliqué. Une date détachée conserve les salles et ressources de la série, obtient ses propres réservations, et ne copie pas les rappels de la série. Si vous ouvrez un événement récurrent sans choisir de date (par exemple depuis **Approbations**), B1 vous demande plutôt de confirmer, car l'enregistrement met à jour chaque date de la série.

### Notes de l'événement {#event-notes}

Chaque événement dispose de son propre fil de notes pour la planification et le suivi. Cliquez sur un événement sur la page de détails du calendrier ; la boîte de dialogue affiche les détails de l'événement (y compris son **Lieu**, s'il en a un), ses rappels, et ses **Notes** en dessous, avec les boutons **Modifier**, **Dupliquer**, **Partager**, **Gérer les inscriptions** et **Retirer du calendrier**. Saisissez une note et publiez-la pour l'ajouter au fil.

Le personnel disposant de l'autorisation de modifier le contenu ou d'administrer les calendriers peut toujours lire et publier des notes d'événement. Les paramètres **Qui peut voir les notes** et **Qui peut publier des notes** de l'événement déterminent si les responsables ou les membres du groupe de l'événement peuvent le faire aussi.

### Afficher les événements sur votre site web {#showing-events-on-your-website}

Pour afficher un calendrier sur votre site web, ajoutez un élément **Calendrier** à une page et choisissez ce calendrier. L'élément peut afficher un calendrier mensuel ou une grille de vignettes d'événements à venir, et peut être limité aux événements portant une seule étiquette. Les visiteurs qui cliquent sur un événement ouvrent sa page dédiée. Voir [Utiliser l'élément Calendrier](../website/page-editor.md#using-the-calendar-element).

## Activer les inscriptions aux événements {#enabling-event-registration}

Vous pouvez activer les inscriptions pour n'importe quel événement du calendrier afin que les membres puissent s'inscrire via le site web B1 ou l'application mobile.

1. Cliquez sur un événement existant du calendrier (créez-le d'abord si nécessaire) puis cliquez sur **Gérer les inscriptions**. La page d'inscription de l'événement s'ouvre. (Le bouton **Activer les inscriptions** de la page **Inscriptions** vous mène à vos calendriers pour choisir un événement.)
2. Cliquez sur **Modifier les paramètres**, puis activez **Activer les inscriptions** dans la carte **Paramètres d'inscription**.
3. Configurez les paramètres d'inscription :
   - **Capacité** (facultatif) -- Définissez le nombre maximum de personnes. Chaque personne d'une inscription compte, donc une famille de quatre prend quatre places. Laissez vide pour un nombre illimité.
   - **Ouverture des inscriptions** -- La date et l'heure à partir desquelles les inscriptions sont disponibles.
   - **Fermeture des inscriptions** -- La date et l'heure de fermeture des inscriptions.
   - **Étiquettes** -- Libellés séparés par des virgules (par exemple « jeunesse, retraite, VBS ») pour classer les événements avec inscription.
   - **Questions d'inscription** -- Vous pouvez facultativement joindre un [formulaire](../forms/creating-forms.md) afin que les inscrits répondent à des questions supplémentaires (régime alimentaire, taille de t-shirt, contact d'urgence, etc.) lors de leur inscription. Choisissez **Aucun** pour ne pas poser de questions.
   - **Activer la liste d'attente** -- Lorsque l'événement est complet, permet aux personnes supplémentaires de rejoindre une liste d'attente au lieu d'être refusées. Voir [Inscriptions payantes](./paid-registrations.md#waitlist).
   - **Les membres peuvent annuler leur propre inscription** -- Activé par défaut. Désactivez-le si les membres doivent contacter l'église pour annuler.
   - **Autoriser le paiement différé (espèces ou chèque)** -- Permet aux membres de s'inscrire à un événement payant maintenant et de payer sur place. Voir [Options de paiement et d'annulation](./paid-registrations.md#payment-and-cancellation-options).
   - **Message de confirmation** -- Texte brut facultatif ajouté au courriel de confirmation d'inscription, par exemple un itinéraire ou ce qu'il faut apporter.
4. Cliquez sur **Enregistrer les paramètres**.

:::tip
Vous configurez à nouveau le même événement ? Cliquez sur **Copier la configuration depuis un autre événement** en haut de la carte des paramètres pour copier la capacité, la liste d'attente, les étiquettes, les questions, les types de participants, les options et les codes de réduction d'un événement antérieur. Voir [Copier la configuration d'un autre événement](./paid-registrations.md#copying-setup-from-another-event).
:::

Pour les événements payants, la même page de paramètres vous permet de définir des **Types de participants** avec tarif, des **Options** facultatives (suppléments) et des **Codes de réduction**, le paiement étant encaissé via le prestataire de dons de votre église. Voir [Inscriptions payantes](./paid-registrations.md) pour le guide complet.

Une fois les inscriptions activées, les membres verront un bouton **S'inscrire à cet événement** lorsqu'ils consulteront l'événement sur [B1.church ou dans l'application B1](../../b1-church/events/registering.md). Si vous avez joint un formulaire, les inscrits voient une étape **Questions** pendant l'inscription, et leurs réponses sont enregistrées avec leur inscription.

:::info
Les questions d'inscription ne fonctionnent qu'avec les formulaires qui **ne** sont **pas** marqués comme Restreints. Un formulaire restreint est ignoré automatiquement pendant l'inscription au lieu d'être affiché ; utilisez donc un formulaire non restreint lorsque vous joignez des questions à un événement.
:::

### Partager le lien d'un événement {#sharing-an-event-link}

Pour inviter des personnes qui ne figurent pas dans la base de données de votre église, partagez la page propre de l'événement. Cliquez sur l'événement dans le calendrier puis sur **Partager**, ou cliquez sur **Partager** sur la page d'inscription de l'événement. Une boîte de dialogue affiche le lien de l'événement et un code QR : cliquez sur l'icône de copie pour copier le lien, ou cliquez sur **Télécharger le PNG** pour enregistrer le code QR destiné à un prospectus ou une diapositive. Toute personne disposant du lien peut voir l'événement, l'ajouter à son calendrier et, lorsque les inscriptions sont activées, s'inscrire en tant qu'invité avec seulement un nom et un courriel.

Un événement **Privé** reste hors du calendrier de votre site, mais peut tout de même être partagé une fois les inscriptions activées. Un événement privé sans inscription n'a pas de page publique, donc pas de bouton **Partager**.

Dans l'application B1, les événements du calendrier d'un groupe ont un lien **Partager** qui ouvre la feuille de partage du téléphone avec le même lien.

### Gérer les inscriptions

Dans le menu de navigation rapide, choisissez **Calendriers > Inscriptions** pour voir tous les événements avec inscriptions activées et le taux de remplissage de chacun, puis cliquez sur un événement pour gérer sa liste : ajouter des participants, filtrer par statut ou type, consulter les réponses, exporter un CSV, et annuler, rétablir, promouvoir ou supprimer des inscriptions. La consultation de la liste nécessite l'autorisation **Voir les inscriptions**, et la modifier nécessite **Modifier les inscriptions**. Voir [Gérer les inscriptions](./managing-registrations.md) pour le guide complet et [Inscriptions payantes](./paid-registrations.md) pour les paiements et les remboursements.

:::tip
Utilisez la barre de progression de la capacité sur la page Inscriptions pour suivre la vitesse de remplissage des événements. La barre devient rouge lorsqu'un événement atteint ou dépasse sa capacité.
:::

## Étapes suivantes

- [Calendrier organisé](./curated-calendar.md) -- Créer un calendrier qui regroupe plusieurs groupes
- [Gérer les inscriptions](./managing-registrations.md) -- Gérer la liste : ajouter des participants, filtrer, exporter, annuler, rétablir et promouvoir
- [Inscriptions payantes](./paid-registrations.md) -- Types de participants, options supplémentaires, codes de réduction, paiements et listes d'attente
- [Rappels d'événement](./event-reminders.md) -- Rappeler aux membres du groupe ou aux inscrits avant l'événement
- [Guide d'inscription aux événements](../guides/event-registration.md) -- Guide pas à pas pour configurer les inscriptions aux événements
- [Vue d'ensemble des calendriers](./index.md) -- Revenir à la vue d'ensemble des calendriers
