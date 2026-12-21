---
title: "Rôles et autorisations"
description: "Configurez des rôles dans B1 Admin pour contrôler ce que le personnel et les bénévoles peuvent voir et modifier, des dons et présences jusqu'aux personnes et aux groupes."
---

# Rôles et autorisations

<div class="article-intro">

Les rôles vous permettent de contrôler ce que chaque utilisateur peut consulter dans votre compte ChurchApps. Vous pouvez créer des rôles personnalisés pour le personnel, les bénévoles et les autres membres de votre équipe, chacun avec son propre niveau d'accès afin de protéger vos données.

</div>

## Vidéo de formation

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'accès Domain Admin ou d'un rôle disposant de l'autorisation de gérer les rôles
- Préparez une liste des membres de votre équipe et des domaines auxquels ils doivent accéder
- Consultez les catégories d'autorisations disponibles ci-dessous pour planifier vos rôles

</div>

## Accéder aux rôles

1. Dans B1 Admin, ouvrez le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche) et développez **Settings**.
2. Cliquez sur **Roles**.
3. La page Roles affiche tous les rôles actuellement définis pour votre église. La colonne **Members** indique le nombre d'utilisateurs dans chaque rôle, et la ligne **(Everyone)** affiche **All users**.

Les pages Roles nécessitent l'autorisation **View Roles and Users** ; toute modification exige **Edit Roles and Users** (toutes deux dans la section **People and Groups**). Une personne disposant de **View Roles and Users** sans **Edit Church Settings** voit toujours **Settings** dans le menu Accès rapide, mais celui-ci s'ouvre directement sur cette page Roles. Le bouton **Add role** et la ligne **(Everyone)** n'apparaissent que pour les personnes pouvant modifier les rôles, et le lien **Edit** sur la ligne d'un rôle exige également l'autorisation de consulter les personnes.

## Créer un rôle

Cliquez sur **Add role** en haut de la page Roles. Le menu propose :

- **Add Custom Role** -- Ouvre un formulaire **Edit Role** au-dessus de la liste. Saisissez un **Role Name** et cliquez sur **Save**. Le nouveau rôle commence sans aucune autorisation.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role** et **Add "Lessons Admin" Role** -- Rôles prêts à l'emploi avec un ensemble cohérent d'autorisations déjà cochées. B1 vous demande de confirmer, puis crée le rôle. Vous pouvez ensuite modifier ses autorisations comme pour n'importe quel autre rôle.

## Renommer ou supprimer un rôle

Passez la souris sur la ligne d'un rôle et cliquez sur **Edit**. Dans le formulaire **Edit Role**, modifiez le **Role Name** et cliquez sur **Save**, ou cliquez sur **Delete** et confirmez pour supprimer le rôle. Le rôle **Domain Admins** ne peut pas être supprimé.

## Comprendre la page d'un rôle

Cliquez sur le nom d'un rôle pour ouvrir sa page. Elle comporte deux panneaux :

- **Members** (à gauche) -- Les personnes du rôle, avec leur nom et leur e-mail.
- **Edit Permissions** (à droite) -- Les autorisations que vous pouvez accorder au rôle.

La ligne **(Everyone)** ouvre une page pour les autorisations qui s'appliquent à tous les utilisateurs de votre église ; elle ne comporte pas de liste de membres.

## Ajouter des utilisateurs à un rôle {#adding-users-to-a-role}

1. Ouvrez le rôle et cliquez sur **Add** dans le panneau **Members**. Un formulaire **Add To** pour ce rôle s'ouvre.
2. Saisissez un nom ou une adresse e-mail dans la zone de recherche et cliquez sur le bouton de recherche.
3. Cliquez sur le bouton d'ajout à côté de la personne. Elle est immédiatement ajoutée au rôle, et B1 propose de lui envoyer un e-mail d'invitation pour qu'elle puisse se connecter.
4. Si la personne ne fait pas encore partie de votre église, cliquez sur **Create New User** sous les résultats de recherche, saisissez son **First Name**, son **Last Name** et son **Email**, puis cliquez sur **Save**.

Pour modifier le nom ou l'e-mail d'un membre, cliquez sur l'icône de modification de sa ligne.

## Retirer des utilisateurs d'un rôle

1. Ouvrez le rôle contenant l'utilisateur à retirer.
2. Repérez la personne dans la liste **Members**.
3. Cliquez sur l'icône de suppression de sa ligne et confirmez.

Votre église doit toujours compter au moins un Domain Admin : le dernier membre de **Domain Admins** ne peut donc pas être retiré. B1 affiche « At least one Domain Admin is required. Add another Domain Admin before removing this one. » Le seul Domain Admin ne peut pas non plus quitter l'église ni supprimer son propre compte tant qu'une autre personne n'a pas été ajoutée à **Domain Admins**.

## Configurer les autorisations {#configuring-permissions}

Chaque rôle peut recevoir l'accès à des domaines précis de B1 Admin. Dans le panneau **Edit Permissions**, les autorisations sont regroupées en sections que vous pouvez développer, comme **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups** et **Tasks**. Saisissez du texte dans la zone **Filter permissions** pour n'afficher que les autorisations correspondantes.

Cochez ou décochez une autorisation pour l'accorder ou la retirer au rôle. Chaque modification est enregistrée immédiatement ; il n'y a pas de bouton Save. Notez que **Edit Church Settings**, qui ouvre la page Settings, se trouve dans la section **Content**. L'en-tête de chaque section indique combien de ses autorisations le rôle possède, par exemple **2 of 5**, et ce compteur se met à jour à mesure que vous cochez ou décochez des cases.

### Autorisations Dons

La section **Donations** comprend les autorisations suivantes :

- **View Donation Summaries** -- Consulter la section Donations, y compris les pages Summary, Batches, Funds, Campaigns et Giving Statements.
- **View Donations** -- Consulter les dons individuels, comme les dons contenus dans un lot, ainsi que la page [Failed Gifts](../donations/failed-gifts.md).
- **Edit Donations** -- Contrôle total : ajouter, modifier et supprimer des dons et des lots, [clôturer et rouvrir des lots](../donations/batches.md#closing-and-reopening-a-batch), relancer les dons échoués et exécuter [Import Missing Gifts](../donations/stripe-import.md).
- **Enter Donations** -- Ajouter des lots, les ouvrir, et saisir, modifier ou supprimer des dons, mais uniquement dans les lots encore ouverts. Les personnes qui ne disposent que de cette autorisation ne voient pas les lots clôturés, ne peuvent pas supprimer de lots, les clôturer ou les rouvrir, imprimer ou exporter la liste des lots, ni modifier les dons reçus via les dons en ligne.
- **Edit Settings** -- Gérer les paramètres des dons.

Une personne disposant de **Enter Donations** sans **View Donation Summaries** ne voit que la page **Batches** sous **Donations**, avec les lots ouverts. **Enter Donations** seul suffit à une équipe de comptage pour ouvrir un lot et voir les dons qu'elle a saisis ; laissez **View Donations** désactivé pour qu'elle ne voie pas les lots clôturés ni l'historique des dons de quiconque. Consultez [Qui peut modifier un lot](../donations/batches.md#who-can-change-a-batch) pour plus de détails, et [Qui voit quoi](../donations/index.md#who-can-see-what) pour chaque page Donations.

### Autorisations Contenu

La section **Content** couvre le site web, les sermons, les calendriers et les inscriptions :

- **Edit Content** -- Modifier les pages du site web, les blocs et l'apparence, les calendriers et les événements, la navigation du portail membre et les notifications push. La plupart des pages Calendars et Website nécessitent cette autorisation.
- **Edit Services** -- Gérer les horaires de diffusion en direct et les paramètres de diffusion sous Sermons. Il s'agit d'une autorisation différente de **Edit Services** de la section **Attendance**, qui contrôle la configuration des présences (campus, services et horaires de service) ; vérifiez le nom de la section lorsque vous l'accordez.
- **View Registrations** et **Edit Registrations** -- Consulter la liste des inscrits à un événement, ou aussi enregistrer des paiements, des remboursements et des annulations. Voir [Gérer les inscriptions](../calendars/managing-registrations.md).
- **Resolve Calendar Conflicts & Approvals** -- Approuver ou rejeter les demandes de salles, de ressources et d'événements sur la page [Approvals](../calendars/approvals.md).
- **Edit Church Settings** -- Ouvre la page Settings, y compris les campus, les [packs de personnalisation](./customizations.md) (champs personnalisés) et les [Batches](./batches.md).

### Où sont expliquées les autorisations de chaque domaine

Plusieurs sections de ce site indiquent précisément les boutons débloqués par chaque autorisation :

- [La page du groupe -- Qui peut faire quoi](../groups/group-page.md#who-can-do-what)
- [Accès aux formulaires et autorisations](../forms/form-access.md)
- [Présences -- Qui voit quoi](../attendance/index.md#who-sees-what)
- [Dons -- Qui peut voir quoi](../donations/index.md#who-can-see-what)
- [Ministères, équipes et types de planning](../serving/ministries-and-teams.md) pour Serving, ainsi que les niveaux view/edit/admin des [Workflows](../serving/workflows.md)

### Noms des personnes uniquement {#people-names-only}

La section **People and Groups** comprend **View People Names Only**. Utilisez-la pour les bénévoles qui doivent rechercher des personnes par nom -- par exemple pour en sélectionner une dans une zone de recherche -- sans accéder à l'annuaire complet. Avec cette seule autorisation, une personne :

- Peut rechercher des personnes par nom et voir la liste des personnes récemment ajoutées, mais ne voit que le nom, la photo et le statut de membre de chacune
- Ne peut pas rechercher par e-mail, voir les coordonnées ni ouvrir l'annuaire **People**

Associez **View People Names Only** à **View Attendance** ou **Edit Attendance** pour les bénévoles qui font l'appel dans les classes. Le menu **People** de leur interface ouvre alors **Groups**, où ils peuvent ouvrir la liste **All groups** et voir les noms des membres et les séances de chaque classe. Avec **Edit Attendance**, ils peuvent aussi [enregistrer les présences](../attendance/recording-attendance.md) et ajouter des visiteurs en recherchant leur nom. Les noms ne sont pas des liens vers les fiches des personnes, et les groupes confidentiels restent masqués sauf si le bénévole en est membre.

B1 Admin masque les liens et les boutons qui exigent des autorisations qu'un rôle ne possède pas. Par exemple, la liste **All groups** n'est accessible qu'aux personnes pouvant modifier les groupes, consulter les membres des groupes ou consulter les personnes, ou disposant de **View People Names Only** avec **View Attendance** ou **Edit Attendance** (les autres sont renvoyées vers le tableau de bord) ; la configuration des présences n'apparaît qu'avec **Edit Services** ; le bouton **Email** d'un groupe n'apparaît que pour les personnes disposant de **Edit Group Members** (l'autorisation nécessaire pour envoyer des e-mails de groupe) ; l'impression de la liste d'un groupe exige **View Group Members** ou la direction de ce groupe ; et la suppression d'un événement du calendrier exige **Edit Content** (ou le retrait de votre propre demande en attente).

### Comptes de borne de pointage {#check-in-kiosk-accounts}

Le compte qui se connecte à une borne [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) doit disposer de l'autorisation **Checkin** dans la section **Attendance** (ou **Edit Attendance**). Avec **Checkin** seul, la borne peut rechercher des familles par nom ou par téléphone, les pointer et les dépointer, et afficher les personnes autorisées à récupérer un enfant, sans accéder à l'annuaire People.

L'autorisation Checkin n'est plus accordée via la ligne **(Everyone)**. Le fait d'appartenir à un rôle disposant d'autres autorisations ne permet pas de faire fonctionner la borne ; ajoutez **Checkin** à un rôle tel que « Check-In Volunteers » et placez-y les comptes des bornes.

Le personnel qui supervise l'enregistrement depuis [Pointage en direct](../attendance/live-check-in.md) a besoin de **Voir les personnes** plus **Voir les présences** ou **Modifier les présences** ; l'appel des parents, le changement de salle, la correction des types d'enregistrement et la diffusion d'urgence nécessitent **Modifier les présences**. L'enregistrement et la gestion des postes d'enregistrement dans l'onglet **Postes** nécessitent **Modifier les paramètres de l'église**.

:::warning
Les **Domain Admins** disposent d'un accès complet à tous les domaines de votre compte ChurchApps. Leurs autorisations ne peuvent être ni modifiées ni restreintes. Réservez ce rôle à vos administrateurs les plus fiables.
:::

:::tip
Créez des rôles précis, comme « Treasurer » avec le seul accès **Donations**, « Counting Team » avec uniquement **Enter Donations**, ou « Check-In Volunteer » avec uniquement l'accès **Attendance**. Cela applique le principe du moindre privilège et protège vos données. Consultez [Sécurité des données](./data-security.md) pour en savoir plus sur la façon dont ChurchApps protège vos informations.
:::
