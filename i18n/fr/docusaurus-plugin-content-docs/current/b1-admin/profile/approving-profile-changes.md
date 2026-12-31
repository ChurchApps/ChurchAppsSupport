---
title: "Approuver les modifications de profil"
description: "Examinez et approuvez les demandes de modification de profil des membres dans B1 Admin, et configurez le groupe d'approbation de l'annuaire qui les reçoit."
---

# Approuver les modifications de profil

<div class="article-intro">

Lorsque votre église exige l'approbation d'un administrateur pour les mises à jour de profil, les membres soumettent leurs modifications depuis l'application B1, et ces demandes apparaissent sous forme de tâches dans B1 Admin. Ce guide explique comment les examiner et les approuver.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez être membre du groupe désigné comme **Groupe d'approbation de l'annuaire** dans **Mobile &rarr; Portail membre**
- Si aucun groupe d'approbation n'a été configuré, les modifications de profil sont appliquées immédiatement, sans examen, et les parents ne peuvent pas envoyer de modifications pour leurs enfants depuis l'application

</div>

## Où trouver les demandes en attente {#where-to-find-pending-requests}

Lorsqu'un membre soumet une modification de profil, celle-ci apparaît sous forme de tâche assignée à votre groupe d'approbation. Vous pouvez la trouver à deux endroits :

**Depuis le Tableau de bord (votre page d'accueil) :**
1. Connectez-vous à B1 Admin -- le Tableau de bord se charge automatiquement.
2. Dans la section **Mes tâches**, cliquez sur **Toutes les tâches**. (Mes tâches ne répertorie que les tâches ouvertes qui vous sont assignées personnellement.)
3. Cliquez sur l'onglet **Assignées à mes groupes**. Les demandes de modification de profil en attente y seront répertoriées.

**Depuis Service &rarr; Mon travail :**
1. Ouvrez le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin) et développez **Service**.
2. Cliquez sur **Mon travail**.
3. Cliquez sur l'onglet **Assignées à mes groupes** sous Tâches.

## Notification à la réception d'une demande {#request-notification}

Lorsqu'un membre envoie une modification de profil, chaque membre du groupe d'approbation des répertoires (sauf la personne qui l'a envoyée) reçoit immédiatement une notification B1 et un courriel, sauf si ses [préférences de notification](../../b1-church/getting-started/notification-preferences.md) désactivent ce courriel. Les deux indiquent « Une demande de modification de profil attend votre examen. », et le lien **Voir les détails** du courriel ouvre la tâche dans B1 Admin.

Les examinateurs reçoivent une notification chaque fois que le membre enregistre, même si l'enregistrement contient plusieurs modifications. Si le membre a déjà une demande de modification de profil le concernant en attente d'examen, aucune nouvelle notification n'est envoyée ; la nouvelle demande apparaît tout de même dans la liste des tâches.

## Examiner et approuver une demande {#reviewing-and-approving-a-request}

1. Cliquez sur la tâche de modification du profil pour l'ouvrir. Son titre commence par *Modifications du profil de* suivi du nom de la personne.
2. Sous **Modifications demandées**, vous verrez chaque champ que le membre souhaite mettre à jour, avec la nouvelle valeur soumise. Si une personne autre que celle dont le profil est modifié a envoyé la demande, une ligne au-dessus de la liste indique **Soumise par** *demandeur* **pour** *personne* (par exemple, « Soumise par Jane Smith pour Emma Smith »).
3. Examinez les modifications.
4. Cliquez sur **Appliquer** pour approuver et enregistrer les modifications dans son profil.

Une demande d'ajout d'un membre de la famille affiche le titre, le nom, le rôle dans le foyer et le téléphone mobile de la nouvelle personne sur une même ligne (par exemple, *M. John Smith · Enfant · 555-0100*), ainsi que le courriel et la photo fournis par le membre, le cas échéant. L'application de la demande crée cette personne dans le foyer du membre avec ces informations, y compris le courriel et la photo.

Une demande peut comprendre le nom de la personne, sa photo, sa date de naissance, sa date d'anniversaire de mariage, son courriel, son adresse, et son téléphone personnel, mobile ou professionnel. Certains types de modifications apparaissent différemment dans la liste :

- **Nouvelle photo** affiche l'image téléversée. Son application remplace la photo de la personne.
- **Retirer la photo** apparaît lorsque le membre a appuyé sur **Retirer la photo** dans l'application. Son application supprime la photo de la personne, de sorte que sa fiche affiche l'image par défaut.
- **Anniversaire de mariage** affiche la nouvelle date. Son application enregistre cette date dans la fiche de la personne.
- **Les champs personnalisés de votre église** apparaissent sous leur propre nom lorsque l'église [permet aux membres de les modifier](../settings/custom-fields.md#showing-a-field-to-members). Une liste de choix est séparée par des virgules, et un champ oui/non affiche *Oui* ou *Non*. Pour les appliquer, vous devez avoir l'autorisation de modifier les personnes. Si un champ personnalisé ne peut pas être enregistré, un message indique pourquoi, rien de la demande n'est appliqué et la tâche reste ouverte.

La tâche se ferme automatiquement une fois les modifications appliquées.

## Demandes d'un parent pour un enfant {#requests-for-a-child}

Un parent peut demander des modifications au profil de son enfant depuis l'application B1 (voir [Modifier le profil d'un enfant](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Ces demandes sont toujours envoyées à votre groupe d'approbation de l'annuaire pour examen ; elles ne sont jamais enregistrées directement. Le titre de la tâche commence par *Modifications du profil de* suivi du nom de l'enfant *(soumises par* le nom du parent*)*, et le panneau **Modifications demandées** affiche **Soumise par** *parent* **pour** *enfant*. L'application de la demande met à jour la fiche de l'enfant.

B1 n'accepte ces demandes que lorsque :

- la personne qui les envoie est le **Chef** ou le **Conjoint** de son foyer (et n'est pas connue pour avoir moins de 18 ans),
- la personne dont le profil est modifié fait partie du même foyer avec le rôle **Enfant** (et n'est pas connue pour avoir 18 ans ou plus), et
- votre église a configuré un groupe d'approbation de l'annuaire.

Les parents peuvent ainsi modifier la photo, le nom et les coordonnées d'un enfant, mais ne peuvent pas ajouter de membres de la famille depuis le profil d'un enfant. Pour permettre à un parent de modifier le profil d'un enfant, assurez-vous que les rôles dans le foyer sont correctement définis dans le [panneau du foyer](../people/adding-people.md#managing-households).

## Configurer le groupe d'approbation {#setting-up-the-approval-group}

Si votre église souhaite que les modifications de profil soient soumises à approbation, un groupe d'approbation de l'annuaire doit d'abord être configuré.

1. Ouvrez le menu Accès rapide et développez **Mobile**.
2. Cliquez sur **Portail membre** (la page « Paramètres du portail »).
3. Sous **Groupe d'approbation de l'annuaire**, sélectionnez le groupe dont les membres doivent examiner les demandes de modification de profil.
4. Cliquez sur **Enregistrer**.

Tout membre de ce groupe verra les demandes de modification de profil entrantes sous **Assignées à mes groupes** sur son Tableau de bord, et sera averti lorsqu'une demande arrive (voir [Notification à la réception d'une demande](#request-notification)).

Le même groupe d'approbation de l'annuaire examine aussi les **demandes de suppression de compte** -- voir [Examiner les demandes de suppression de compte](./account-deletion.md).

:::tip
Assurez-vous que vos approbateurs sont bien membres du groupe configuré : seuls les membres du groupe verront les demandes.
:::

## Articles connexes {#related-articles}

- [Gérer votre profil](./managing-profile.md) -- Modifier les paramètres de votre propre compte
- [Examiner les demandes de suppression de compte](./account-deletion.md) -- Le même processus d'examen par le groupe d'approbation pour la suppression de compte
- [Modifier votre profil](../../b1-church/getting-started/editing-your-profile.md) -- Ce que voient les membres lorsqu'ils soumettent une modification de profil
