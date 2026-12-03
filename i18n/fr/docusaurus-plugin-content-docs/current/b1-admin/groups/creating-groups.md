---
title: "Créer des groupes"
description: "Configurez un nouveau groupe dans B1 Admin, du choix d'une catégorie et de son nom jusqu'au paramétrage de la politique d'adhésion, des étiquettes, de la messagerie et des présences."
---

# Créer des groupes

<div class="article-intro">

Créer un groupe dans B1 Admin est simple. Vous définissez une catégorie, nommez votre groupe, puis configurez ses paramètres. Les groupes vous aident à organiser votre église en unités utiles, comme les petits groupes, les comités et les classes.

</div>

## Vidéo de formation {#training-video}

<YouTube id="uG93pXVreNo" title="Créer des groupes et ajouter des membres dans B1" next="Demandes d'adhésion aux groupes et calendriers de groupe dans B1" nextUrl="/docs/b1-admin/groups/group-join-requests" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer d'un compte B1 Admin actif avec l'autorisation de gérer les groupes. Voir [Rôles et autorisations](../people/roles-permissions.md) si vous ne savez pas quel est votre niveau d'accès.
- Décidez d'une structure de catégories pour vos groupes (par exemple « Petits groupes », « Ministères », « Comités »). Les catégories permettent de garder les groupes apparentés organisés.

</div>

## Ajouter un nouveau groupe {#adding-a-new-group}

1. Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Personnes** et cliquez sur **Groupes**.
2. Cliquez sur **Ajouter un groupe** dans l'en-tête de la page. Un formulaire **Nouveau groupe** s'ouvre sous la liste. Saisissez un **Nom de catégorie**. Les catégories vous permettent de regrouper les groupes apparentés (par exemple « Petits groupes », « Ministères » ou « Comités »). Si une catégorie existe déjà, vous pouvez la sélectionner dans la liste.
3. Saisissez le **Nom** du groupe.
4. Cliquez sur **Ajouter** (ou sur **Annuler** pour fermer le formulaire). Votre nouveau groupe apparaîtra dans la liste, avec sa catégorie affichée sous son nom.

## Configurer les paramètres du groupe {#configuring-group-settings}

Une fois le groupe créé, vous pouvez compléter ses informations :

1. Cliquez sur le **nom du groupe** dans la liste pour l'ouvrir (voir [La page du groupe](./group-page.md) pour un aperçu de ce que vous y trouverez).
2. Cliquez sur le bouton **Modifier** à gauche de la page du groupe, sous les détails du groupe. Le formulaire **Détails du groupe** s'ouvre. Le bouton n'apparaît que pour les personnes disposant de **Edit Groups**.
3. Configurez les options suivantes :
   - **Nom de catégorie** et **Nom du groupe** -- Changez la catégorie du groupe ou renommez-le.
   - **Heure de rencontre** et **Lieu de rencontre** -- Quand et où le groupe se réunit habituellement (par exemple « Mercredis à 19 h » dans la « Salle 204 »).
   - **Description** -- Un bref résumé de l'objet du groupe, rédigé dans l'éditeur de mise en forme. Elle est visible par les membres.
   - **Photo** -- Cliquez sur la case photo ou sur **Ajouter une photo** pour choisir ou téléverser une image pour le groupe.
   - **Slug (key name used for urls)** -- Le nom court utilisé dans l'adresse web du groupe sur le site de votre église (par exemple `young-adults`). Lorsqu'il est vide, l'identifiant du groupe est utilisé à la place.
   - **Étiquettes** -- Attribuez une ou plusieurs étiquettes descriptives au groupe (par exemple « En personne », « En ligne », « Nouveaux membres bienvenus »). Les étiquettes sont des mots-clés libres que vous définissez ; cochez celles qui s'appliquent, ou cliquez sur **Ajouter une nouvelle étiquette** pour en créer une. Les étiquettes peuvent servir à filtrer les groupes dans l'élément Répertoire des groupes du site web, et un élément Liste des groupes du site web peut n'afficher que les groupes portant une étiquette donnée.
   - **Campus** -- Le campus auquel appartient le groupe, si votre église en compte plusieurs. La page principale des Groupes peut alors être [filtrée par campus](./index.md#overview).
   - **Inscription** -- Choisissez qui peut rejoindre ce groupe :
     - **Ouvert (les membres peuvent rejoindre immédiatement)** -- Toute personne peut rejoindre sans approbation
     - **Demande d'adhésion (approbation du responsable requise)** -- Les personnes doivent soumettre une demande d'adhésion qui nécessite une approbation (voir [Demandes d'adhésion aux groupes](./group-join-requests.md))
     - **Fermé (ajout par l'administrateur seulement)** -- Les membres doivent être ajoutés manuellement par les responsables ou les administrateurs
   - **Discussions** -- Active ou désactive le fil de clavardage du groupe, où tout membre peut publier. Activé (**Oui**) par défaut.
   - **Annonces** -- Active un second fil de clavardage réservé aux responsables -- les membres peuvent lire et réagir, mais seuls les responsables peuvent publier. Activé (**Oui**) par défaut.
   - **Afficher la liste des membres sur le site web** -- Réglez sur **Oui** pour afficher les membres du groupe sur sa page du site web de votre église.
   - **Groupe confidentiel** -- Masque ce groupe et sa liste des membres des pages publiques, du répertoire des groupes et des personnes qui n'en font pas partie. Utilisez cette option pour les groupes sensibles, comme les ministères de rétablissement ou de counseling ; seuls les membres du groupe et le personnel de l'église peuvent le voir.
4. Pour les classes et les salles d'enfants, le formulaire comporte aussi ces sections :
   - **Âge et niveau scolaire** -- **Âge minimum** et **Âge maximum** (en années et en mois) ainsi que **Niveau minimum** et **Niveau maximum**, utilisés pour suggérer la bonne salle lors de l'enregistrement. Laissez-les vides (ou sur **Aucune limite**) pour ne fixer aucune limite. Voir [Sécurité de l'enregistrement](../attendance/checkin-safety.md#age-and-grade-room-guidance).
   - **Capacité d'enregistrement** -- **Capacité**, **Capacité pour les visiteurs**, **Enfants par bénévole**, **Nombre minimum de bénévoles** et **Fermé pour l'enregistrement**. Voir [Sécurité de l'enregistrement](../attendance/checkin-safety.md#room-capacity-and-closing-a-room).
   - **Présences** -- **Suivre les présences** (réglez sur **Oui** pour consigner les [présences](../attendance/tracking-attendance.md) de ce groupe ; vous pouvez aussi cliquer sur **Enable Attendance** dans la section **Sessions** de la page du groupe), **Courriels de rappel de présences** (rappelle aux responsables du groupe qu'un événement du calendrier du groupe a eu lieu hier sans qu'aucune présence n'ait été consignée), **Remise aux parents** et **Imprimer l'étiquette de nom** (options d'enregistrement pour les groupes d'enfants).
   - **Horaires de service (facultatif)** -- Choisissez un horaire de service dans **Ajouter un horaire de service** et cliquez sur le bouton plus pour associer le groupe à cet horaire ; cliquez sur l'icône de retrait à côté d'un horaire de service pour le supprimer. Voir [Configuration des présences](../attendance/setup.md) pour plus de détails sur les horaires de service.
5. Cliquez sur **Enregistrer** pour appliquer vos modifications, ou sur **Annuler** pour fermer le formulaire sans enregistrer.

Le côté gauche de la page du groupe affiche la catégorie, l'heure et le lieu de rencontre, la description, les étiquettes et les horaires de service du groupe, ainsi que des coches pour **Suivre les présences**, **Imprimer l'étiquette de nom**, **Remise aux parents**, **Discussions** et **Annonces**, afin que vous voyiez d'un coup d'œil ce qui est activé.

:::tip
Une description claire et une heure de rencontre précise aident les membres à savoir à quoi s'attendre lorsqu'ils rejoignent un groupe.
:::

:::info
Désactiver à la fois les Discussions et les Annonces retire complètement l'onglet Messages du groupe dans le portail des membres. Désactiver une seule de ces options masque son onglet ; les membres sont alors dirigés vers le fil encore activé. Les messages existants sont conservés dans tous les cas -- les interrupteurs ne contrôlent que la publication de nouveaux messages.
:::

## Partager un lien de groupe {#sharing-a-group-link}

Invitez des personnes à un groupe en partageant un lien ou un code QR qui ouvre la page du groupe sur le site B1.church de votre église. Depuis cette page, les personnes se connectent et rejoignent le groupe, ou demandent à le rejoindre, selon le paramètre **Inscription** du groupe.

1. Ouvrez le groupe.
2. Cliquez sur **Share** à gauche de la page du groupe, à côté des autres actions comme **Dupliquer**.
3. Une fenêtre **Share** s'ouvre avec un code QR et le lien du groupe. Cliquez sur l'icône de copie à côté du lien pour le copier, ou cliquez sur **Download PNG** pour enregistrer le code QR sous forme d'image que vous pouvez imprimer sur un feuillet ou afficher sur une diapositive.
4. Cliquez sur **Close** lorsque vous avez terminé.

Le bouton **Share** n'apparaît que pour les groupes ordinaires qui ont une page publique. Il est masqué pour les groupes [confidentiels](#configuring-group-settings), les groupes archivés et les autres types de groupes, comme les équipes de service.

Pour partager tous vos groupes à la fois, cliquez plutôt sur **Share** dans l'en-tête de la page principale des Groupes. Ce lien et ce code QR ouvrent la page publique des groupes de votre église, où les personnes peuvent parcourir vos groupes et demander à en rejoindre un.

::::tip
Les membres peuvent partager le même lien et le même code QR depuis la page du groupe sur B1.church. Voir [Détails du groupe](../../b1-church/groups/group-details.md#sharing-a-group).
::::

## Dupliquer un groupe {#duplicating-a-group}

Vous démarrez une nouvelle session d'un cours ou d'un ministère récurrent ? Au lieu de ressaisir tous les paramètres, dupliquez un groupe existant :

1. Ouvrez le groupe et cliquez sur **Dupliquer** (sous le bouton **Modifier**, à gauche de la page du groupe).
2. Confirmez la duplication.

La copie reprend les paramètres du groupe d'origine -- catégorie, description, photo, heure et lieu de rencontre, inscription, étiquettes, campus, fils de clavardage, confidentialité, **Afficher la liste des membres sur le site web**, limites d'âge et de niveau, capacité d'enregistrement et options de présences -- mais **pas** ses membres, ses horaires de service, son identifiant, ses événements de calendrier ni ses sessions. Le nouveau groupe s'ouvre immédiatement ; il porte le nom de l'original auquel « (Copie) » est ajouté. Renommez-le donc depuis les paramètres du groupe.

## Archiver un groupe {#archiving-a-group}

Lorsqu'un groupe n'est plus actif mais que vous voulez conserver son historique au lieu de le supprimer :

1. Ouvrez le groupe et cliquez sur **Modifier** pour modifier ses paramètres.
2. Cliquez sur **Archiver** et confirmez.

Les groupes archivés disparaissent de la liste principale des Groupes. Pour en retrouver un, cliquez sur le bouton **Afficher les archivés** à côté des boutons de catégories en haut de la page Groupes, puis cliquez sur **Restaurer** à côté du groupe et confirmez pour le remettre en service.

:::info
Archiver un groupe ne supprime ni ses membres, ni son historique de présences, ni ses événements de calendrier -- il masque seulement le groupe de la liste par défaut jusqu'à sa restauration.
:::

## Supprimer un groupe {#deleting-a-group}

Pour retirer définitivement un groupe, ouvrez-le, cliquez sur **Modifier**, cliquez sur **Supprimer** au bas du formulaire **Détails du groupe**, puis confirmez. La suppression est irréversible -- si vous pourriez avoir besoin de l'historique du groupe plus tard, [archivez-le](#archiving-a-group) plutôt.

## Étapes suivantes {#next-steps}

Une fois le groupe créé et configuré, vous pouvez :

- **Découvrir la page du groupe** -- Ses détails, ses pastilles d'état, ses actions et les sections Membres, Sessions, Calendrier et Santé. Voir [La page du groupe](./group-page.md).
- **Ajouter des membres** -- Recherchez des personnes et ajoutez-les au groupe. Utilisez l'icône en étoile (**Nommer responsable**) pour désigner les responsables du groupe. Voir [Membres du groupe](./group-members.md).
- **Configurer un calendrier** -- Créez des événements et des réunions récurrentes pour le groupe. Voir [Calendrier du groupe](./group-calendar.md).
- **Communiquer** -- Envoyez un courriel, un texto ou une notification push aux membres du groupe depuis la page du groupe. Voir [Membres du groupe](./group-members.md#emailing-group-members).
- **Exporter les données** -- Cliquez sur **Exporter** au-dessus de la liste des membres du groupe pour la télécharger. Pour télécharger la liste complète des groupes, cliquez sur **Exporter** dans l'en-tête de la page Groupes.

:::info
Chaque groupe appartient à une catégorie, et la page principale des Groupes vous permet de filtrer la liste par catégorie. Vous pouvez toujours réorganiser ou renommer les catégories à mesure que votre église grandit.
:::
