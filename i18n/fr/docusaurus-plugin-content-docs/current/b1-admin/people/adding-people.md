---
title: "Ajouter des personnes"
description: "Ajoutez une personne à la base de données de votre église dans B1 Admin, renseignez ses informations et reliez les membres de sa famille en foyers pour le pointage et les rapports."
---

# Ajouter des personnes

<div class="article-intro">

La section Personnes est la base de B1 Admin : c'est la base de données des membres de votre église. Toutes les autres fonctionnalités (groupes, présences, dons, formulaires) s'appuient sur les fiches personnes. Ce guide vous explique comment ajouter quelqu'un à votre base de données, modifier ses informations et relier les membres d'une famille en foyers.

</div>

## Vidéo de formation

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'un compte B1 Admin actif, avec l'autorisation de gérer les personnes. Consultez [Rôles et autorisations](roles-permissions.md) si vous ne connaissez pas votre niveau d'accès.
- Si vous devez ajouter plus d'une poignée de personnes, pensez à utiliser plutôt l'outil [Import CSV](importing-data.md).

</div>

## Ajouter une personne

1. Accédez au tableau de bord B1.church Admin.
2. Ouvrez le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **People** et cliquez sur **People**.
3. Cliquez sur le bouton **Add Person** dans l'en-tête de la page. La page défile jusqu'au formulaire **Add a New Person** situé sous l'annuaire.
4. Renseignez le **First Name** et le **Last Name** de la personne (les deux sont obligatoires). Vous pouvez ajouter facultativement un **Title**, un **Email** et un **Mobile Phone**, puis cliquer sur **Add** (ou appuyer sur **Entrée**).

B1 crée un nouveau foyer pour la personne, nommé d'après son nom de famille.

La fiche de la personne s'ouvre, prête pour que vous y ajoutiez d'autres détails.

:::tip
Si vous migrez depuis un autre système de gestion d'église, la fonctionnalité [Import Data](importing-data.md) vous permet d'importer tout votre annuaire à partir d'un fichier CSV, ce qui est bien plus rapide que d'ajouter les personnes une par une.
:::

### Avertissements de doublons {#duplicate-warnings}

Lorsque vous saisissez une adresse e-mail dans le formulaire **Add a New Person**, B1 vérifie les doublons avant l'enregistrement. Si l'adresse e-mail (ou, lors de la création d'une personne depuis le formulaire complet de modification, le numéro de téléphone ou la combinaison prénom + nom + date de naissance) correspond à une personne déjà présente dans votre base, une boîte de dialogue **Possible Duplicate** apparaît avant l'enregistrement de la nouvelle fiche. Elle affiche chaque personne correspondante avec son e-mail, son téléphone et sa date de naissance pour que vous puissiez comparer.

- Cliquez sur **Use Existing** à côté d'une correspondance pour utiliser la fiche de cette personne au lieu d'en créer une nouvelle.
- Cliquez sur **Create Anyway** pour ajouter la nouvelle personne malgré la correspondance possible.

La vérification des doublons ne s'effectue que lorsque vous créez une toute nouvelle personne : la modification d'une fiche existante ne la déclenche jamais. Elle empêche seulement la création de nouveaux doublons ; elle ne fusionne pas deux fiches déjà existantes. Pour trouver et fusionner des fiches déjà dupliquées, utilisez [Possible Duplicates](./searching-people.md#possible-duplicates) sur la page People.

## Modifier les détails {#editing-details}

1. Sur la fiche de la personne, cliquez sur le bouton **Edit** à gauche, sous la section **Household**.
2. Dans le formulaire **Personal Details**, renseignez les informations complémentaires telles que le **Title** (choisissez Mr, Mrs, Miss, Ms, Dr, Prof, Rev ou Pastor dans la liste, ou saisissez le vôtre, jusqu'à 10 caractères), le deuxième prénom, le surnom, les **Name Tag Notes** (imprimées sur les badges de pointage et affichées sous forme d'étiquette d'avertissement sur la fiche), le **Donor Number**, le statut de membre (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive** ou **Deceased**), le genre, la situation matrimoniale, la date de naissance et d'anniversaire de mariage, le campus, l'adresse, les numéros de téléphone avec leurs extensions et, pour les enfants et les étudiants, la classe et l'école. Cochez **Hide me from the member directory** pour exclure la personne du [répertoire imprimé](./print-directory.md) ainsi que de l'annuaire des membres de l'application. Cochez **Disable private messages** pour empêcher la personne de commencer ou de recevoir de nouveaux messages privés individuels dans l'application B1 ; elle peut toujours participer aux conversations de groupe, et les conversations privées existantes ne sont pas affectées. Seul le personnel peut modifier ce paramètre. Il fonctionne en parallèle du paramètre à l'échelle de l'église [Minimum Age for Private Messages](../settings/mobile-app.md). Les [champs personnalisés](../settings/custom-fields.md) apparaissent à l'emplacement défini par le pack de personnalisation de votre église (les champs repris de l'ancien écran Custom Fields se trouvent en bas du formulaire).
3. Cliquez sur **Save** pour enregistrer les informations personnelles, ou sur **Cancel** pour fermer le formulaire sans enregistrer.

Si vous modifiez l'adresse ou le téléphone fixe d'une personne qui partage son foyer avec d'autres, B1 demande si la nouvelle valeur doit être appliquée à l'ensemble du foyer. La boîte de dialogue s'intitule **Update Address**, **Update Home Phone** ou **Update Address and Home Phone**, selon ce qui a été modifié. Cliquez sur **Yes** pour la copier à tous les membres du foyer, ou sur **No** pour ne modifier que cette personne. Les numéros de téléphone que vous ne touchez pas sont conservés tels quels : modifier un autre champ ne les reformate jamais. La fiche affiche tous les numéros dans un même style : les numéros américains sous la forme (555) 123-4567, et les autres numéros avec leur indicatif pays suivi d'un espace. Si votre église utilise le format de téléphone **Local (as typed)** dans les [paramètres régionaux](../settings/church-settings.md#region-date-and-phone-format), les numéros sont affichés exactement tels qu'ils ont été enregistrés.

Le formulaire comporte aussi un bouton **Delete** (pour supprimer la personne) et une section **Data Management**, affichée uniquement aux **Domain Admins**, permettant d'exporter ou d'anonymiser les données de la personne (voir [Data Security](../settings/data-security.md#using-the-data-management-tools)).

Le côté gauche de la fiche affiche la photo, le nom, l'âge, le genre, la situation matrimoniale, le campus, le statut de membre, les coordonnées, les valeurs des [champs personnalisés](../settings/custom-fields.md) éventuels et le foyer de la personne. Des étiquettes sous le nom indiquent si la personne **Has login** (un compte B1), si elle est **Hidden from directory**, si elle a **Opted out of texts**, si elle a **Private messages off** ou si elle a des notes pour l'étiquette de nom. **Opted out of texts** signifie que la personne a répondu STOP à l'un des SMS de votre église ; ce statut est distinct du fait de la masquer de l'annuaire, et seule la personne peut le lever en répondant START. Si le dernier e-mail envoyé à l'adresse actuelle de la personne a été rejeté, une petite icône d'avertissement apparaît à côté de son e-mail ; passez la souris dessus pour lire « The last email to this address bounced. » (Seul le personnel autorisé à consulter ou modifier les personnes la voit.) Dans le foyer, les membres dont le statut est **Inactive** ou **Deceased** affichent ce statut sous leur photo. Au-dessus du foyer, **Added** indique la date de création de la fiche (uniquement pour les personnes ajoutées depuis fin octobre 2026). Cliquez sur la photo pour la modifier. Sous le foyer se trouvent les boutons **Edit**, **Email** et **Text** (voir ci-dessous) ainsi que d'autres actions : **Workflow** (ajouter la personne à un [workflow](../serving/workflows.md)), **Merge** (voir [Fusionner des fiches en double](#merging-duplicate-records)), **Export** (un CSV de ses informations et de ses réponses aux formulaires) et **Export Data** (une copie JSON de toutes les données que B1 détient sur elle). Consultez [Exporter la fiche d'une personne](./exporting-data.md#exporting-one-persons-record) pour ces deux exports. Si la personne appartient à un foyer, une section **Pickup** répertorie les personnes autorisées à récupérer les enfants au [pointage](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Le reste de la fiche affiche une section récapitulative pour chaque type d'information associée :

- **Attendance** : indique les semaines récentes auxquelles la personne a participé et ses dernières visites. Cliquez sur **All years** pour afficher l'historique complet de ses visites, y compris le campus, le service, l'heure du service, le groupe et une colonne **Checked In** avec l'heure de pointage au kiosque (affichée sous forme de tiret pour les visites enregistrées sans pointage au kiosque). Les visites effectuées via un kiosque ou un pointage en libre-service peuvent aussi afficher **Checked In By**, **Checked Out** et **Picked Up By** (voir [Détails du pointage](../attendance/recording-attendance.md#check-in-details)). Cliquez sur **Print** pour l'imprimer (l'impression affiche le logo et le nom de votre église, centrés en haut, au-dessus du nom de la personne). Pour les tendances de l'ensemble de l'église plutôt que l'historique d'une seule personne, consultez [Suivi des présences](../attendance/tracking-attendance.md)
- **Donations** : affiche les dons de l'année en cours, y compris ceux destinés à des fonds non déductibles. Cliquez sur **All years** pour afficher l'ensemble de son [historique de dons](../donations/person-giving.md), ou sur **Log a gift** pour en enregistrer un nouveau. Le personnel peut également donner au nom de la personne et gérer ses dons récurrents et ses moyens de paiement depuis cette vue ; voir [Dons sur la fiche d'une personne](../donations/person-giving.md). Si votre église a activé la [Confidentialité des dons](../settings/church-settings.md#giving-privacy), les montants restent masqués jusqu'à ce que vous cliquiez sur **Show giving**
- **Groups** : répertorie les [appartenances aux groupes](../groups/group-members.md) de la personne (chaque nom ouvre [la page du groupe](../groups/group-page.md)), avec **Joined** et la date d'adhésion à chaque groupe lorsqu'elle est enregistrée
- **Notes** : affiche les notes récentes concernant la personne (suivi pastoral, relances, etc.). Cliquez sur **All notes** pour lire et ajouter des notes. Chaque note indique son auteur ainsi que la date et l'heure de publication. Pour mettre en forme une note, sélectionnez du texte dans la zone de note puis choisissez **Bold**, **Italic**, **Bulleted list** ou **Numbered list** dans la petite fenêtre contextuelle (ou appuyez sur **Ctrl+B** / **Ctrl+I**, **Cmd** sur Mac) ; la mise en forme est visible une fois la note publiée. La suppression d'une note demande d'abord une confirmation, car l'action est irréversible. Pour voir les notes récentes de l'ensemble des personnes à la fois, utilisez la page [Notes](./notes.md)
- **Delivery problems** : répertorie les e-mails, SMS et notifications de l'application qui ont échoué le plus récemment pour la personne, avec la **Date**, le **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text** ou **App notification**), l'**Address** à laquelle le message a été envoyé et l'**Error**. Le contenu du message n'est jamais affiché. La section n'apparaît que pour le personnel autorisé à modifier les personnes, et uniquement lorsqu'un envoi a échoué. Voir [Problèmes de distribution](#delivery-problems) ci-dessous
- **Documents** : fichiers privés et liens conservés sur la fiche de la personne, comme un certificat de baptême. Voir [Documents](#documents) ci-dessous
- **Forms** : répertorie les formulaires de la personne et indique si chacun a été soumis (voir [Utiliser les formulaires](#working-with-forms) ci-dessous)
- **Requests & registrations** : répertorie les [demandes de salles et de ressources](../calendars/approvals.md) de la personne (avec les salles ou ressources demandées et **Pending**, **Approved** ou **Rejected** ; si vous êtes administrateur de la messagerie, une demande rejetée affiche aussi le motif donné par le personnel lors du rejet, par exemple *Rejected: Fellowship Hall is being painted*) ainsi que ses [inscriptions à des événements](../calendars/paid-registrations.md) (avec le nombre de personnes inscrites et **Registered**, **Pending**, **Waitlisted** ou **Cancelled**), de la plus récente à la plus ancienne. Les cinq dernières sont affichées ; cliquez sur **All requests** pour la liste complète. Vous voyez les demandes d'événements si vous pouvez utiliser la page [Approvals](../calendars/approvals.md), et les inscriptions si vous pouvez consulter les inscriptions ; sans l'un ni l'autre, la section est masquée
- **Tasks** : les trois [tâches](../serving/tasks.md) les plus récentes concernant la personne, ouvertes et fermées, y compris les cartes de [workflow](../serving/workflows.md). Chaque ligne indique la date d'ouverture, le titre de la tâche (cliquez dessus pour l'ouvrir), la personne à qui elle est assignée, une étiquette **Workflow** pour les cartes de workflow, ainsi que **Open** ou **Closed**. Lorsqu'il y en a davantage, « showing latest 3 » apparaît ; cliquez sur **All tasks** pour voir toutes les tâches concernant la personne. La section n'apparaît que pour le personnel disposant de l'autorisation d'affichage des tâches (Tasks view)

Lorsque vous ouvrez l'une de ces vues complètes, cliquez sur le lien **Back to** accompagné du nom de la personne, en haut, pour revenir à la fiche.

## Ajouter une personne à un workflow

Le personnel autorisé à modifier les personnes voit un lien **Workflow** sous le foyer, sur la fiche d'une personne. Cliquez dessus pour ouvrir la boîte de dialogue **Add to Workflow**, choisissez un workflow dans la liste **Workflows** (seuls les workflows actifs sont proposés ; le workflow intégré de confirmation d'affectation est exclu) et cliquez sur **Add**. Une carte pour la personne est créée sur le tableau de ce workflow, et la boîte de dialogue le confirme. Pour ajouter plusieurs personnes à la fois, sélectionnez-les sur la page People et utilisez **Actions > Add to Workflow** ; voir [Modification en masse](./bulk-editing.md#add-to-workflow). Les workflows eux-mêmes se configurent sous **Serving** ; voir [Workflows](../serving/workflows.md).

## Fusionner des fiches en double {#merging-duplicate-records}

Si la même personne possède deux fiches, fusionnez-les depuis la fiche que vous souhaitez conserver. (Pour rechercher des doublons dans l'ensemble de l'annuaire, utilisez plutôt [Possible Duplicates](./searching-people.md#possible-duplicates) sur la page People.)

1. Ouvrez la fiche que vous voulez **conserver** et cliquez sur **Merge** sous le foyer (vous devez être autorisé à modifier les personnes). Un panneau **Find person to merge** s'ouvre au-dessus de la fiche.
2. Saisissez le nom de l'autre personne et lancez la recherche, puis cliquez sur **merge** à côté de la fiche à supprimer.
3. La boîte de dialogue de fusion demande *Merge `<this person>` with `<other person>`?* Lorsque les deux fiches diffèrent (e-mail, téléphone, adresse, date de naissance, photo, foyer, etc.), la boîte de dialogue affiche le champ concerné sous *Please resolve field conflicts:* avec les deux valeurs. Choisissez la valeur à conserver pour chaque conflit ; vous ne pouvez pas continuer tant qu'un choix n'a pas été fait pour chacun.
4. Cliquez sur **Confirm**. Le bouton affiche **Merging...** pendant le traitement, puis B1 vous ramène à la page People.

Tout ce qui provient de la fiche supprimée est transféré sur celle que vous conservez : les membres de l'autre foyer rejoignent ce foyer, les appartenances aux groupes sont ajoutées (un groupe commun aux deux fiches n'est conservé qu'une fois), et les présences, dons, réponses aux formulaires, notes, documents et valeurs des [champs personnalisés](../settings/custom-fields.md) sont tous repris. La fiche supprimée est ensuite effacée. Vous ne pouvez pas fusionner votre propre fiche. Cliquez sur **Close** dans le panneau pour annuler sans fusionner.

## Envoyer un e-mail à une personne {#emailing-a-person}

Si la personne a une adresse e-mail enregistrée, un bouton **Email** apparaît à côté de **Edit**, sous le foyer, à gauche de la fiche.

1. Sur la fiche de la personne, cliquez sur **Email**.
2. Une boîte de dialogue **Email** portant le nom de la personne s'ouvre, avec **Sending to** et l'adresse de la personne.
3. Vous pouvez éventuellement choisir un modèle enregistré dans **Load Template (optional)**.
4. Saisissez un **Subject** et rédigez le message.
5. Cliquez sur **Send Email**.

Pour rédiger le message dans votre propre logiciel de messagerie, cliquez plutôt sur **Open in my email app**.

:::info
L'envoi depuis B1 est soumis aux mêmes limites d'approbation et quotidiennes que l'e-mail de groupe. Si votre église n'a pas encore été approuvée, la boîte de dialogue vous invite à demander un examen ; vous pouvez toujours cliquer sur **Open in my email app** en attendant. Voir [Activer l'e-mail de groupe pour votre église](../groups/group-members.md#turning-on-group-email-for-your-church). Les utilisateurs qui n'ont pas l'autorisation de modifier les membres des groupes passent directement à leur logiciel de messagerie lorsqu'ils cliquent sur **Email**.
:::

## Envoyer un SMS à une personne

Si votre église a connecté un [fournisseur de SMS](../settings/church-settings.md#texting), que vous êtes autorisé à envoyer des SMS et que la personne a un numéro de téléphone mobile, un bouton **Text** apparaît à côté d'**Email**. Cliquez dessus, saisissez votre **Message** et cliquez sur **Send**. La boîte de dialogue affiche le numéro destinataire du SMS. Consultez [Envoyer des SMS aux membres d'un groupe](../groups/group-members.md#texting-group-members) pour le fonctionnement de l'envoi de SMS.

### Rappels par SMS {#text-reminders}

Les rappels de tâches, d'événements et de service ne sont envoyés par SMS qu'aux personnes qui ont activé les messages texte. Avec le même fournisseur de SMS, la même autorisation et le même numéro mobile, la fiche de la personne affiche **Text reminders** sous son numéro mobile, avec **On** ou **Off**. Cliquez sur **Turn on** pour commencer à envoyer les rappels par SMS, ou sur **Turn off** pour les arrêter. Il s'agit du même interrupteur que **Text messages** dans les [Préférences de notification](../../b1-church/getting-started/notification-preferences.md) de la personne elle-même ; chacun peut donc le modifier. Une personne qui a répondu STOP aux SMS de votre église ne reçoit aucun rappel par SMS, même si **Text reminders** est activé ; sa fiche affiche **Opted out of texts** jusqu'à ce qu'elle réponde START.

## Problèmes de distribution {#delivery-problems}

Lorsqu'un e-mail, un SMS ou une notification d'application destiné à une personne échoue, B1 l'enregistre. Le personnel autorisé à modifier les personnes voit une section **Delivery problems** sur la fiche de la personne, qui répertorie les 25 échecs les plus récents, du plus récent au plus ancien. Utilisez-la pour repérer une adresse e-mail mal saisie, un numéro qui ne peut pas recevoir de SMS ou une adresse qui a été rejetée, puis corrigez les coordonnées avec **Edit**. Les notifications d'application n'affichent pas d'adresse, car il s'agit uniquement d'un code d'appareil.

La section est masquée lorsqu'aucun envoi n'a échoué.

## Documents {#documents}

La section **Documents** de la fiche d'une personne contient des fichiers et des liens privés la concernant, comme un certificat de baptême, une fiche de cours d'adhésion ou un lien vers une vérification d'antécédents. Le personnel autorisé à consulter les personnes peut voir la liste et télécharger les fichiers. L'ajout, l'ajout de liens et la suppression exigent l'autorisation de modifier les personnes.

**Pour importer un fichier :**

1. Sur la fiche de la personne, repérez **Documents** et cliquez sur **Upload**.
2. Choisissez le fichier et cliquez sur **Upload**.

**Pour ajouter un lien :**

1. Cliquez sur **Add link**.
2. Saisissez un **Name** et l'**Web address** (elle doit commencer par `http://` ou `https://`).
3. Cliquez sur **Add link**.

Chaque fichier affiche son **Name**, sa **Size** et la date d'**Added**, avec une action **Download** ; les liens affichent **Open**. Cliquez sur **Delete** pour supprimer un fichier ou un lien (une confirmation vous sera demandée, et l'action est irréversible). Une ligne sous la liste indique la part de la limite de 100 Mo par personne qui est utilisée.

:::info
Les documents personnels sont privés. Ils sont toujours stockés dans l'espace de stockage de ChurchApps, même si votre église utilise son propre fournisseur de [stockage de fichiers](../settings/church-settings.md), et chaque téléchargement utilise un lien qui expire au bout de quelques minutes. Les documents et liens d'une personne sont inclus lorsque vous exportez ses données depuis **Data Management**.
:::

## Utiliser les formulaires {#working-with-forms}

Vous pouvez remplir des formulaires personnalisés directement depuis la fiche d'une personne. Il s'agit de formulaires définis par l'utilisateur que vous pouvez créer en suivant le guide [Créer des formulaires](../forms/creating-forms.md).

1. Sur la fiche de la personne, repérez la section **Forms**. Elle répertorie chaque formulaire et indique s'il a été **Submitted** ou **Not submitted**.
2. Cliquez sur le nom d'un formulaire pour l'ouvrir (ou cliquez sur **All forms** pour voir la liste complète).
3. Cliquez sur l'**icône de modification** (crayon) du formulaire, renseignez les informations et cliquez sur **Save**.

Une fois un formulaire soumis, cliquez sur l'**icône d'impression** à côté de celui-ci pour imprimer les réponses renseignées de la personne. Lorsque la personne n'a qu'une seule soumission pour un formulaire, celui-ci affiche **Submitted** avec la date au-dessus des réponses.

Si une soumission a été rattachée à la mauvaise personne, cliquez sur l'icône **Change person** (deux flèches) à côté de celle-ci pour la transférer à une autre personne ou la dissocier. Voir [Modifier la personne d'une soumission](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Les formulaires liés à la fiche d'une personne utilisent le type de formulaire **People**. Si vous avez besoin d'un formulaire autonome (comme une inscription à un événement), consultez l'option [Stand Alone form](../forms/creating-forms.md) dans le guide des formulaires.
:::

:::tip
Si vous n'avez besoin de suivre qu'une ou deux informations supplémentaires sur les personnes (une date, un nombre, une réponse oui/non), utilisez plutôt les [Champs personnalisés](../settings/custom-fields.md) au lieu d'un formulaire. Ils sont plus rapides à remplir et peuvent être recherchés directement dans la recherche avancée.
:::

## Gérer les foyers {#managing-households}

Les foyers vous permettent de relier les membres d'une famille entre eux. C'est particulièrement utile pour le [pointage](../attendance/check-in.md), où un parent peut pointer tous ses enfants en une seule fois.

1. Sur la fiche d'une personne, cliquez sur **Edit** à côté du titre **Household**, à gauche.
2. L'éditeur de foyer s'ouvre. Sélectionnez le **household role** de la personne actuelle (par exemple, Head, Spouse, Child ou Other).
3. Cliquez sur l'icône **Add** pour ajouter un autre membre du foyer.
4. Sous **Add Household Member**, saisissez le nom de la personne dans la zone de recherche et appuyez sur **Entrée** ou cliquez sur l'icône de recherche. (Avant de saisir quoi que ce soit, une courte liste de **Recent people** s'affiche : les personnes que vous avez sélectionnées le plus récemment dans une recherche de personne, puis les personnes les plus récemment ajoutées dans B1.)
5. Lorsque la personne apparaît dans les résultats, cliquez sur son nom ou sur l'icône d'ajout à côté. La recherche reste ouverte avec les mêmes résultats, ce qui vous permet d'ajouter plusieurs membres de la famille à partir d'une seule recherche sur le nom de famille. Les personnes déjà présentes dans le foyer sont exclues des résultats.
6. Choisissez le rôle dans le foyer de chaque nouveau membre et cliquez sur **Save** pour finaliser la configuration du foyer. Rien n'est enregistré tant que vous n'avez pas cliqué sur **Save**.

Si la personne n'est pas encore dans B1, cliquez sur **Add New Person** sous la recherche à la place. En plus du nom, du titre, de l'e-mail et du téléphone mobile, la boîte de dialogue demande son **Household Role** (Head, Spouse, Child ou Other). La nouvelle personne est créée et placée dans ce foyer avec ce rôle ; cliquez sur **Save** pour terminer.

:::info Ce que contrôlent les rôles dans le foyer
Une personne ayant le rôle **Chef de famille** ou **Conjoint** peut agir pour les membres du foyer ayant le rôle **Enfant** dans l'application B1 : répondre à leurs [demandes de service](../../b1-church/plans/viewing-plans.md#your-childs-schedule), définir leurs dates de blocage et voir leurs tâches. Elle reçoit également les demandes de service et les rappels de l'enfant. Cela cesse lorsque la date de naissance de l'enfant indique qu'il a 18 ans, et ne s'applique jamais à un chef de famille ou conjoint dont la date de naissance indique moins de 18 ans. Vérifiez les rôles si un parent ne voit pas son enfant, ou si quelqu'un ne devrait pas avoir cet accès.
:::
