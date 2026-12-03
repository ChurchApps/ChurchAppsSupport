---
title: "La page du groupe"
description: "Trouvez votre chemin sur la page d'un groupe dans B1 Admin : ses détails et indicateurs d'état, les actions Modifier, Courriel, Texto, Notifier, Partager et Dupliquer, ainsi que les sections Membres, Séances, Calendrier, Formulaires liés, Notes du responsable et Santé."
---

# La page du groupe

<div class="article-intro">

Chaque groupe de B1 Admin possède sa propre page. La partie gauche indique ce qu'est le groupe et ce qu'il a activé ; la partie droite résume ses membres, ses séances de présence, son calendrier, ses formulaires liés, ses notes de responsable et sa santé, chacun avec un lien vers la vue complète. Cette page explique ce que vous trouverez à quel endroit, quels boutons apparaissent selon les autorisations, et en quoi les équipes de service et les groupes confidentiels diffèrent.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'au moins un groupe. Voir [Créer des groupes](./creating-groups.md).
- Pour ouvrir la liste complète des groupes, vous avez besoin de **Modifier les groupes**, **Voir les membres du groupe** ou **Voir les personnes** (ou **Voir les noms des personnes seulement** avec **Voir la présence** ou **Modifier la présence**). Les responsables de groupe sans ces autorisations ouvrent leurs groupes depuis **Mes groupes** sur le [Tableau de bord](../dashboard.md#my-tasks-and-my-groups). Voir [Rôles et autorisations](../people/roles-permissions.md).

</div>

## Ouvrir un groupe {#opening-a-group}

Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Personnes**, cliquez sur **Groupes**, puis sur le nom du groupe. Les groupes s'ouvrent aussi depuis **Mes groupes** sur le Tableau de bord, depuis la section **Groupes** de la fiche d'une personne, depuis la liste des **Salles** de la page [Présence](../attendance/index.md), et depuis le tableau [Santé des groupes](./groups-health.md). Chaque groupe a une adresse web de la forme **/groups/** suivie de son identifiant, que vous pouvez donc mettre en favori.

## Les détails du groupe {#the-groups-details}

La colonne de gauche présente l'identité du groupe :

- La **photo** du groupe (ou une icône générique lorsqu'il n'y en a pas), le **nom** du groupe et sa **catégorie**. Une équipe de service affiche ici **Équipe** au lieu d'une catégorie.
- L'**heure de réunion** en gros caractères et le **lieu de réunion** en dessous, lorsqu'ils sont renseignés.
- La **description** du groupe, affichée en texte brut.
- Une rangée de pastilles d'état, chacune avec une coche verte lorsque le paramètre est activé et une croix grise lorsqu'il est désactivé : **Suivre la présence**, **Imprimer l'étiquette nominative**, **Récupération par un parent**, **Discussions** et **Annonces**. Les états désactivés restent visibles, afin que vous puissiez voir d'un coup d'œil qu'un fil de discussion ou une option d'enregistrement a été désactivé.
- Les **étiquettes** du groupe, suivies des **heures de service** auxquelles il est affecté.

Tout cela provient des paramètres du groupe. Voir [Configurer les paramètres du groupe](./creating-groups.md#configuring-group-settings) pour la signification de chacun et la façon de les modifier.

## Actions {#actions}

Sous les détails se trouvent les actions du groupe. B1 Admin n'affiche que celles que vos autorisations permettent :

| Action | Ce qu'elle fait | Qui la voit |
|--------|--------------|-------------|
| **Modifier** | Ouvre le formulaire **Détails du groupe**, où vous pouvez aussi **Archiver** ou **Supprimer** le groupe. Voir [Configurer les paramètres du groupe](./creating-groups.md#configuring-group-settings). | **Modifier les groupes** |
| **Courriel** | Envoie un courriel à chaque membre qui a une adresse courriel. Voir [Envoyer un courriel aux membres du groupe](./group-members.md#emailing-group-members). | **Modifier les membres du groupe** |
| **Texto** | Envoie un texto à chaque membre ayant un numéro de mobile qui n'a pas refusé les textos. Voir [Envoyer des textos aux membres du groupe](./group-members.md#texting-group-members). | **Envoyer des messages texte**, et seulement lorsqu'un [fournisseur de messagerie texte](../settings/church-settings.md#texting) est connecté |
| **Notifier** | Envoie une notification push aux membres qui utilisent l'application B1.church. Voir [Envoyer des notifications push aux membres du groupe](./group-members.md#sending-push-notifications-to-group-members). | **Modifier les membres du groupe** |
| **Partager** | Affiche un lien et un code QR vers la page du groupe sur votre site B1.church. Voir [Partager le lien d'un groupe](./creating-groups.md#sharing-a-group-link). | Tout le monde, pour les groupes réguliers qui ne sont ni confidentiels ni archivés |
| **Dupliquer** | Copie les paramètres du groupe dans un nouveau groupe. Voir [Dupliquer un groupe](./creating-groups.md#duplicating-a-group). | **Modifier les groupes** |

Pendant que vous modifiez le groupe, les boutons d'action sont masqués jusqu'à ce que vous enregistriez ou annuliez.

## Sections {#sections}

La partie droite de la page comporte un court résumé par domaine. Chaque résumé se termine par un lien tel que **Tous les membres** qui ouvre la vue complète au même endroit ; cliquez sur le lien **Retour à** suivi du nom du groupe, en haut, pour revenir aux résumés. (La barre d'adresse change à mesure que vous passez d'une vue à l'autre, de sorte que vous pouvez mettre en favori ou partager un lien menant directement à la liste des membres ou aux séances d'un groupe.)

### Membres {#members}

Affiche jusqu'à six noms de membres sous forme de pastilles, avec **Responsable** après le nom de chaque responsable, puis le nombre de membres et de responsables et, lorsque des personnes attendent pour se joindre au groupe, le nombre de demandes en attente (par exemple « 2 en attente »). Les noms sont des liens vers les fiches des personnes si vous pouvez les consulter. Cliquez sur **Tous les membres** pour ouvrir la liste des membres, où vous ajoutez et retirez des membres, désignez des responsables, approuvez des demandes d'adhésion, écrivez aux membres, imprimez et exportez. Voir [Membres du groupe](./group-members.md) et [Demandes d'adhésion aux groupes](./group-join-requests.md).

Vous avez besoin de **Voir les membres du groupe**, **Voir la présence** ou **Modifier la présence** pour voir les noms ; sinon, seul le lien **Tous les membres** apparaît.

### Séances {#sessions}

Pour les groupes qui suivent la présence, affiche la date de la dernière séance (« Dernière le 3 mars 2026 ») et le nombre de séances du groupe. Cliquez sur **Toutes les séances** pour ouvrir la liste des séances et enregistrer la présence. Voir [Enregistrer la présence](../attendance/recording-attendance.md).

Si **Suivre la présence** est désactivé, la section indique « Activez le suivi de la présence pour enregistrer les séances et les enregistrements pour ce groupe. » Les personnes disposant de **Modifier les groupes** peuvent cliquer sur **Activer la présence** directement à cet endroit pour l'activer sans ouvrir les paramètres du groupe. Voir [Activer le suivi de la présence depuis la page du groupe](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Calendrier {#calendar}

Affiche le titre et la date du prochain événement du groupe (étiqueté **Prochain**), ou de son événement le plus récent (**Dernier**) lorsque rien n'est planifié. Cliquez sur **Tous les événements** pour voir les événements du groupe et ajouter d'un coup une série de réunions. Voir [Calendrier du groupe](./group-calendar.md).

### Formulaires liés {#linked-forms}

N'apparaît que lorsqu'au moins un formulaire autonome est [lié au groupe](../forms/creating-forms.md#linking-a-form-to-a-group), et seulement pour les responsables du groupe et les personnes disposant de **Administrateur des formulaires**. Chaque formulaire affiche **Ouvert** ou **Fermé**. Les administrateurs de formulaires peuvent cliquer sur un formulaire pour l'ouvrir, ou sur **Tous les formulaires** pour accéder à la page Formulaires. Voir [Formulaires liés](./group-members.md#linked-forms).

### Notes du responsable {#leader-notes}

N'apparaît que si vous êtes responsable de ce groupe. Affiche la note la plus récente et leur nombre ; cliquez sur **Toutes les notes** pour lire et rédiger des notes que seuls les responsables du groupe peuvent voir. Voir [Notes du responsable](./group-members.md#leader-notes).

### Santé {#health}

Affiche « 12 membres · 3 ajoutés · 1 parti en 90 jours ». Cliquez sur **Voir la santé** pour les graphiques d'appartenance, de présence, d'âge et de genre du groupe. Voir [La santé d'un groupe](./groups-health.md#one-groups-health). Cette section nécessite **Voir les membres du groupe**.

## Équipes de service et ministères {#serving-teams-and-ministries}

Les équipes de service et les ministères du secteur [Service](../serving/index.md) sont enregistrés comme des groupes et s'ouvrent sur la même page, mais ils ne comportent pas les résumés :

- Une **équipe** s'ouvre directement sur sa liste de membres, suivie d'une carte **Dates de blocage** où le personnel disposant de **Modifier les plans** enregistre les dates où les bénévoles ne peuvent pas servir. Voir [Dates de blocage](../serving/plans.md#block-out-dates). La colonne d'identité affiche **Équipe** au lieu d'une catégorie, et seul le **Lieu de réunion** apparaît (ni heure de réunion, ni description, ni pastilles d'état). La modification d'une équipe ne propose que son **Nom du groupe** et son **Lieu de réunion**.
- Un **ministère** s'ouvre directement sur sa liste de membres.

Les équipes et les ministères n'ont pas de sections Séances, Calendrier ou Santé, et ils ne figurent pas sur la page principale des Groupes ; gérez-les depuis **Service**.

## Groupes confidentiels {#confidential-groups}

Un groupe marqué **Groupe confidentiel** est exclu de la liste des Groupes, et sa page redirige vers le Tableau de bord pour quiconque n'en est pas membre, à moins que la personne ait **Voir les membres du groupe**, **Modifier les groupes** ou **Voir les personnes**. Les membres du groupe peuvent toujours l'ouvrir. Voir [Configurer les paramètres du groupe](./creating-groups.md#configuring-group-settings).

## Qui peut faire quoi {#who-can-do-what}

| Pour faire ceci | Il vous faut |
|------------|----------|
| Ouvrir la liste des groupes et les pages de groupes | **Modifier les groupes**, **Voir les membres du groupe** ou **Voir les personnes** ; ou **Voir les noms des personnes seulement** avec **Voir la présence** ou **Modifier la présence** ; ou être membre (pour vos propres groupes) |
| Ajouter un groupe, le modifier, le dupliquer, l'archiver, le restaurer ou le supprimer, afficher les groupes archivés, exporter la liste des groupes, activer **Activer la présence** | **Modifier les groupes** |
| Voir les noms des membres, la santé des groupes, le nombre de demandes en attente d'un groupe et imprimer les listes | **Voir les membres du groupe** (les noms des membres s'affichent aussi aux personnes qui peuvent prendre la présence ; les responsables peuvent imprimer la liste de leur propre groupe) |
| Ajouter et retirer des membres, nommer ou retirer des responsables, approuver ou refuser des demandes d'adhésion, écrire par courriel ou notifier le groupe, envoyer un message in-app aux membres, voir le bouton **demandes en attente** sur la page des Groupes | **Modifier les membres du groupe** |
| Envoyer un texto au groupe | **Envoyer des messages texte** et un fournisseur de messagerie texte connecté |
| Ouvrir la fiche d'un membre à partir du groupe | **Voir les personnes** |
| Ajouter des séances et enregistrer la présence | **Modifier la présence** |
| Voir qui a assisté à chaque séance et les totaux de présence | **Voir la présence**, ou diriger le groupe |
| Ajouter des événements pour le groupe dans B1 Admin | **Modifier le contenu**, ou diriger le groupe |
| Supprimer un événement du groupe dans B1 Admin | **Modifier le contenu** |
| Lire et rédiger les notes du responsable, voir les formulaires liés | Diriger le groupe (les formulaires liés s'affichent aussi aux **Administrateur des formulaires**) |

Les noms des autorisations sont ceux du panneau **Modifier les autorisations**. Voir [Configurer les autorisations](../settings/roles-permissions.md#configuring-permissions).

## Articles connexes {#related-articles}

- [Créer des groupes](./creating-groups.md) -- créer un groupe et ses paramètres
- [Membres du groupe](./group-members.md) -- ajouter des membres, des responsables et communiquer avec le groupe
- [Calendrier du groupe](./group-calendar.md) -- planifier les réunions du groupe
- [Enregistrer la présence](../attendance/recording-attendance.md) -- séances et présence depuis la page du groupe
- [Santé des groupes](./groups-health.md) -- tendances d'appartenance et de présence
