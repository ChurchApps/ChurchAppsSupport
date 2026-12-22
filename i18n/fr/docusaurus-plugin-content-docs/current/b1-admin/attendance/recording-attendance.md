---
title: "Enregistrer les présences"
description: "Enregistrez la présence à chaque réunion de groupe dans B1 Admin : créez une séance, indiquez les participants, enregistrez des notes et imprimez les feuilles d'appel ou exportez-les vers un tableur."
---

# Enregistrer les présences

<div class="article-intro">

Une fois vos campus, horaires de services et groupes configurés, vous pouvez enregistrer manuellement les présences après chaque rassemblement. B1 Admin organise les présences autour des **séances** -- une séance par groupe et par date de rencontre. Vous créez la séance, marquez les personnes présentes, et les données alimentent directement vos rapports de présence.

</div>

## Vidéo de formation

<YouTube id="gS8h2rhyMys" title="Enregistrer et suivre les présences dans B1" next="Créer des plans et planifier les bénévoles dans B1" nextUrl="/docs/b1-admin/serving/plans" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vos campus, horaires de services et groupes doivent être configurés. Voir [Configuration des présences](setup.md) si vous ne l'avez pas encore fait.
- Les groupes que vous souhaitez suivre doivent avoir **Suivre les présences** activé. Voir [Configuration des présences](setup.md) pour plus de détails.
- Vous avez besoin de l'autorisation **Modifier les présences** pour ajouter des séances et enregistrer les présences dans B1 Admin. **Voir les présences** vous permet d'ouvrir les séances et de voir qui était présent sans rien modifier. Les bénévoles qui ont seulement **Voir les noms des personnes uniquement** pour les personnes peuvent tout de même prendre les présences de cette façon -- ils ouvrent les classes depuis **Groupes** et voient les membres par nom seulement. Voir [Noms des personnes uniquement](../settings/roles-permissions.md#people-names-only).

</div>

:::info
Les responsables de groupe peuvent voir les séances et les présences de leur propre groupe dans B1 Admin sans aucune autorisation liée aux présences. Pour enregistrer eux-mêmes les présences et rédiger les notes de rencontre, les responsables utilisent la page du groupe sur B1.church. Voir [Détails du groupe](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).
:::

## Activer le suivi des présences depuis la page du groupe {#turning-on-attendance-tracking-from-the-group-page}

Les séances ne sont disponibles que pour les groupes dont le **Suivre les présences** est activé. Lorsqu'il est désactivé, la section **Séances** de la [page du groupe](../groups/group-page.md#sessions) indique « Activez le suivi des présences pour enregistrer les séances et les enregistrements pour ce groupe », et cliquer sur **Toutes les séances** affiche **Le suivi des présences n'est pas activé**. Les personnes qui ont l'autorisation **Modifier les groupes** peuvent cliquer sur **Activer les présences** à l'un ou l'autre de ces endroits pour l'activer immédiatement, sans ouvrir les paramètres du groupe ; la liste des séances apparaît dès l'enregistrement. Pour le désactiver à nouveau, remettez **Suivre les présences** sur **Non** dans les paramètres du groupe. Voir [Configurer les paramètres du groupe](../groups/creating-groups.md#configuring-group-settings).

## Créer une séance

Une séance représente une occurrence d'une rencontre de groupe -- par exemple, votre classe de la maternelle à la 3e année un dimanche précis.

1. Ouvrez **B1 Admin**, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Personnes**, et cliquez sur **Groupes**.
2. Sélectionnez le groupe pour lequel vous voulez enregistrer les présences.
3. Dans la section **Séances** de la page du groupe, cliquez sur **Toutes les séances**.
4. Cliquez sur **Nouveau** pour créer une nouvelle séance.
5. Si le groupe est associé à un horaire de service, choisissez l'**horaire de service**. S'il s'agit d'un groupe non planifié, ce champ n'apparaît pas.
6. Sélectionnez la **date de la séance** -- il peut s'agir d'aujourd'hui, d'une date passée ou d'une date future.
7. Cliquez sur **Enregistrer**.

### Ajouter des séances pour chaque classe d'un horaire de service {#adding-sessions-for-every-class-in-a-service-time}

Si d'autres groupes se réunissent au même horaire de service (par exemple, toutes les classes de vos enfants à 9 h le dimanche), vous pouvez créer leurs séances en une seule étape au lieu de visiter chaque groupe.

1. Suivez les étapes ci-dessus et choisissez un **horaire de service**.
2. Cochez **Ajouter aussi pour les autres _N_ groupes de _horaire de service_**. La case indique combien d'autres groupes sont associés à cet horaire de service. Elle n'apparaît que lors de l'ajout d'une nouvelle séance et si au moins un autre groupe se réunit à ce moment.
3. Cliquez sur **Enregistrer**.

Une séance est créée pour le groupe actuel et pour chacun des autres groupes ayant le même horaire de service à la même date. Les groupes qui ont déjà une séance pour cette date et cet horaire de service sont ignorés, afin d'éviter les doublons.

:::tip
Vous pouvez créer des séances pour des dates passées afin de rattraper les présences que vous n'avez pas encore enregistrées, ou les créer à l'avance pour qu'elles soient prêtes lorsque votre groupe se réunira.
:::

## Parcourir les séances {#browsing-sessions}

La liste **Séances** à gauche de la vue affiche les séances du groupe, de la plus récente à la plus ancienne, avec le nombre de séances listées :

- **Boutons d'année** au-dessus de la liste pour la filtrer sur une seule année. L'année la plus récente est sélectionnée à l'ouverture de la liste ; lorsque le groupe a des séances sur plusieurs années, cliquez sur **Toutes les années** pour toutes les voir.
- Chaque ligne affiche la **date** de la séance et le jour de la semaine, son horaire de service lorsqu'il en a un, et, à droite, le nombre de personnes enregistrées comme présentes. Les séances dont la date est future affichent **à venir** au lieu d'un nombre, et la séance sélectionnée est marquée **Active**. Les nombres s'affichent pour les personnes qui peuvent voir les présences et pour les responsables du groupe.
- Les longues listes sont réparties en pages de 25 ; utilisez les numéros de page au bas de la liste.
- À l'ouverture de la vue, la séance la plus récente qui n'est pas dans le futur est sélectionnée pour vous. Cliquez sur une autre ligne pour ouvrir la liste de présences de cette séance à droite.

Le bouton **Nouveau** au bas de la liste (affiché avec l'autorisation **Modifier les présences**) ajoute une séance, comme décrit ci-dessus. Si le groupe n'a pas encore de séance, la liste vous rappelle de l'associer à un horaire de service sous **Personnes > Présences > Configuration** ; cette association est facultative, mais elle vous permet de choisir un **horaire de service** pour chaque séance.

## Modifier ou supprimer une séance {#editing-or-deleting-a-session}

1. Dans la liste **Séances**, cliquez sur l'icône **Modifier** (crayon) sur la ligne de la séance. Le formulaire **Modifier la séance** s'ouvre au-dessus de la liste de présences.
2. Modifiez l'**horaire de service** (pour les groupes qui en ont un), la **date de la séance** ou les **notes**, puis cliquez sur **Enregistrer**. La liste des séances et la liste de présences se mettent à jour en conséquence.
3. Pour supprimer la séance à la place, cliquez sur **Supprimer** au bas du formulaire et confirmez. La séance disparaît du groupe et sa présence ne compte plus dans les rapports ; [exportez-la](#exporting-attendance-to-a-spreadsheet) d'abord si vous avez besoin d'un registre.

La modification et la suppression de séances exigent l'autorisation **Modifier les présences**.

## Notes de séance {#session-notes}

Chaque séance peut comporter des notes -- un résumé de ce qui a été vu, des annonces ou des demandes de prière.

1. Lors de l'ajout d'une séance, ou après avoir cliqué sur l'icône **Modifier** (crayon) à côté d'une séance dans la liste, saisissez du texte dans la case **Notes (ce qui a été vu, annonces, demandes de prière)** sous la date. La barre d'outils vous permet d'ajouter du gras, des listes et des liens.
2. Cliquez sur **Enregistrer**.

Les notes apparaissent en haut de la liste de présences de la séance. Ce sont aussi les notes de rencontre que les membres du groupe lisent dans la section **Rencontres** de la page du groupe sur B1.church, où les responsables de groupe peuvent aussi les rédiger et les modifier. Voir [Détails du groupe](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).

## Marquer les présences

Sélectionnez une séance pour voir sa liste de présences, intitulée **Présences pour** le nom du groupe, avec la date de la séance et son horaire de service dessous. Le nombre de personnes déjà enregistrées comme présentes apparaît à côté du titre, accompagné du nombre de **bénévoles** enregistrés à la borne le cas échéant. Chaque membre du groupe figure dans la liste avec une case à cocher, triée par nom de famille, et les personnes déjà enregistrées comme présentes sont cochées. Une colonne **Type** affiche une étiquette **Bénévole** ou **Visiteur** pour les enregistrements faits à la borne, et une étiquette **Visiteur** pour toute personne qui n'est pas membre du groupe.

1. Cochez la case à côté de chaque personne présente. Utilisez **Tout sélectionner** ou **Tout désélectionner** pour modifier tout le monde en une fois.
2. Le compteur au-dessus de la liste (par exemple, « 12 présents sur 15 ») se met à jour au fur et à mesure que vous cochez des cases.
3. Cliquez sur **Enregistrer les présences**. Rien n'est enregistré avant que vous ne sauvegardiez, et un message confirme la fin de l'enregistrement. Si vous essayez de fermer ou de recharger l'onglet du navigateur pendant qu'un enregistrement est en cours, votre navigateur vous en avertit d'abord afin que les modifications ne soient pas perdues.

Décocher une personne déjà enregistrée comme présente puis enregistrer la retire de la séance. Le bouton **Enregistrer les présences** reste désactivé tant que vous n'avez pas modifié au moins une case, et les cases sont en lecture seule pour les personnes qui n'ont pas l'autorisation **Modifier les présences**.

### Ajouter des visiteurs

Pour enregistrer une personne qui n'est pas membre du groupe, recherchez-la dans la zone **Ajouter une personne** sous la liste de présences. Si elle n'est pas encore dans votre base de données, vous pouvez la créer depuis la recherche. Dans les deux cas, elle est ajoutée à la liste déjà cochée. Cliquez sur **Enregistrer les présences** pour l'enregistrer.

## Détails de l'enregistrement {#check-in-details}

Lorsque des personnes s'enregistrent sur une [borne B1 Checkin](check-in.md) ou par [enregistrement en libre-service](../../b1-church/checkin/self-checkin.md), la liste de présences de la séance affiche des colonnes supplémentaires à côté de chaque nom :

| Colonne | Ce qu'elle affiche |
|---------|--------------------|
| **Enregistré à** | L'heure à laquelle la personne s'est enregistrée. Toujours affichée. |
| **Enregistré par** | L'adulte qui a enregistré la famille. Sur la borne, il s'agit de l'adulte dont le nom ou le numéro de téléphone a été recherché ; pour l'enregistrement en libre-service, il s'agit du membre connecté. Vide lorsqu'aucun adulte clairement identifié n'a fait la recherche (par exemple, lorsque le nom d'un enfant a été recherché). |
| **Sorti à** | L'heure à laquelle l'enfant a été sorti à un poste d'enregistrement assisté ou de sortie. |
| **Récupéré par** | Le nom choisi sur l'écran de sortie de la borne. Une récupération non autorisée validée par le personnel s'affiche sous la forme « OVERRIDE: » suivi du nom et, entre crochets, de l'identifiant du poste ou du compte du personnel qui l'a enregistrée. |

Les colonnes **Enregistré par**, **Sorti à** et **Récupéré par** n'apparaissent qu'une fois qu'au moins une personne de la séance a une valeur. Les personnes marquées présentes à la main affichent un tiret.

Les mêmes colonnes apparaissent dans l'historique complet de présence d'une personne : ouvrez son profil, repérez le résumé **Présences**, puis cliquez sur **Toutes les années**. Voir [Ajouter des personnes](../people/adding-people.md) pour le reste du profil.

:::tip
Pour voir tout le monde dans une salle aujourd'hui, avec la liste des personnes pas encore récupérées, cliquez sur **Aujourd'hui** à côté de la salle sur la [page Présences](index.md#seeing-who-is-in-a-room-today).
:::

## Vérifier les groupes qui attendent encore leurs présences

Lorsque plusieurs classes se réunissent au même horaire de service, vous pouvez voir d'un coup d'œil celles qui doivent encore avoir leurs présences saisies pour cette date.

1. Ouvrez une séance associée à un horaire de service.
2. Cliquez sur **Qui doit encore saisir les présences** en haut de la liste de présences.
3. Une boîte de dialogue affiche chaque groupe associé à cet horaire de service, avec un résumé tel que « 5 groupes sur 8 saisis » en haut.

Les groupes sans personne marquée présente pour cette date affichent une étiquette **Non saisi** et apparaissent en premier. Les groupes ayant des présences affichent **Saisi** avec le nombre de personnes présentes (par exemple, « Saisi (12) »). Cliquez sur le nom d'un groupe pour ouvrir ses séances avec la séance de la même date déjà sélectionnée, afin de saisir ses présences immédiatement. Si le groupe n'a pas encore de séance pour cette date, sa liste de séances s'ouvre pour que vous en ajoutiez une.

:::tip
Associez cette fonction à **Imprimer toutes les classes** et à [l'ajout de séances pour chaque classe d'un horaire de service](#adding-sessions-for-every-class-in-a-service-time) : créez les séances, distribuez les feuilles d'appel, puis utilisez **Qui doit encore saisir les présences** pour voir quelles feuilles n'ont pas encore été saisies.
:::

## Imprimer une feuille d'appel {#printing-a-roll-sheet}

Une feuille d'appel est une liste de classe imprimable que les enseignants peuvent marquer à la main et vous remettre pour la saisir plus tard. Chaque feuille affiche le logo de votre église (le **logo pour fond clair** de [Site web > Apparence](../website/appearance.md), si vous en avez téléversé un) avec le nom de l'église en dessous, la classe, une grande ligne **Date** sous le nom de la classe, et l'horaire de service. Les membres sont listés en deux colonnes (lecture de haut en bas dans la colonne de gauche, puis dans celle de droite) afin que davantage de noms tiennent sur une page, et chaque membre dispose de cases **Présent** et **Absent**. Des lignes vierges sont prévues pour les visiteurs ainsi qu'une zone **Enseignant / Notes**.

- **Depuis une séance** -- Cliquez sur l'icône **Imprimer la feuille d'appel** (imprimante) en haut de la liste de présences de la séance. La feuille porte la date de la séance et indique l'horaire de service de cette séance. L'icône apparaît pour les personnes qui ont l'autorisation **Voir les membres du groupe** et pour les responsables du groupe.
- **Toutes les classes d'un service** -- Si la séance a un horaire de service, cliquez sur **Imprimer toutes les classes** pour imprimer une feuille par classe associée à cet horaire de service. Chaque classe s'imprime sur sa propre page. Cette action exige l'autorisation **Voir les membres du groupe**.
- **Depuis la liste des membres** -- Sur la page du groupe, cliquez sur **Tous les membres**, puis cliquez sur l'icône **Imprimer la feuille d'appel** au-dessus de la liste des membres et choisissez **Feuille de présence** pour imprimer une feuille sans date. Le même menu propose une mise en page **Liste de contacts** avec le téléphone, le courriel et l'adresse de chaque membre -- voir [Imprimer la liste des membres](../groups/group-members.md#printing-the-member-list).

La feuille s'ouvre dans un nouvel onglet et la boîte de dialogue d'impression de votre navigateur apparaît automatiquement.

## Exporter les présences vers un tableur {#exporting-attendance-to-a-spreadsheet}

Vous pouvez télécharger un registre de la séance sous forme de fichier CSV pour l'utiliser dans Excel, Numbers ou Google Sheets.

1. Ouvrez la séance que vous voulez exporter.
2. Cliquez sur le bouton **Exporter** en haut de la liste de présences. Il apparaît dès que la séance compte au moins une personne enregistrée, pour les personnes qui ont l'autorisation **Voir les présences**.
3. Ouvrez le fichier téléchargé (nommé d'après le groupe, par exemple `Kids Room 1_visits.csv`) dans votre application de tableur.

Le fichier contient une ligne par membre du groupe, avec son nom et s'il était présent ou absent, ainsi que la date de la séance et ses notes. Pour les personnes qui se sont enregistrées à la borne ou sur leur téléphone, il contient aussi les détails de l'enregistrement : **checkinTime**, **checkedInBy**, **checkoutTime**, **pickedUpBy** et **checkinType** (member, guest ou volunteer).

## Consulter les présences enregistrées

Après avoir enregistré des séances, les données apparaissent dans vos rapports de présence.

- **Onglet Tendance des présences** (sous **Toutes les années** sur la page Présences) -- affiche les tendances de l'église dans son ensemble au fil du temps. Voir [Suivi des présences](tracking-attendance.md).
- **Onglet Présences par groupe** -- affiche les présences ventilées par groupe. Voir [Rapports de présence](../reports/attendance-reports.md#group-attendance).

:::tip
Si une séance que vous venez de créer n'apparaît pas tout de suite dans les rapports, assurez-vous que la date de la séance se situe dans la plage de dates sélectionnée dans les filtres du rapport.
:::
