---
title: "Rechercher des personnes"
description: "Recherchez dans l'annuaire des personnes de B1 Admin par nom, triez et choisissez les colonnes dans la vue tableau, créez des filtres avec la recherche avancée et exportez les résultats au format CSV."
---

# Rechercher des personnes

<div class="article-intro">

La page **People** affiche l'annuaire de votre église sous la forme d'une liste consultable de foyers, ou d'un tableau triable de personnes. Vous pouvez rapidement retrouver n'importe quel membre de votre communauté, personnaliser les informations affichées et exporter vos résultats. Une recherche efficace est essentielle pour les tâches quotidiennes d'administration d'une église, comme le suivi des visiteurs, la préparation de listes de contacts et la gestion des fiches des membres.

</div>

## Vidéo de formation

<YouTube id="-hl-gpqbYLk" title="Rechercher des personnes et créer des listes dans B1" next="Champs personnalisés, modification en lot et exportation dans B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'un compte B1 Admin actif, avec l'autorisation de consulter les personnes. Consultez [Rôles et autorisations](roles-permissions.md) si vous ne connaissez pas votre niveau d'accès.
- L'annuaire de votre église doit contenir des personnes. Si vous n'avez encore ajouté personne, consultez [Ajouter des personnes](adding-people.md) ou [Importer des données](importing-data.md).

</div>

## Foyers et vues tableau

La page People présente votre annuaire par **foyer**, classé par ordre alphabétique. Chaque ligne affiche les photos du foyer, son nom (par exemple « The Smith Family ») et les noms de toutes les personnes qui le composent. Cliquez sur un foyer pour ouvrir la fiche du chef de famille, ou cliquez sur le nom d'un membre pour ouvrir sa fiche. Un compteur au-dessus de la liste indique le nombre de foyers et de personnes affichés.

Utilisez le bouton **View as** au-dessus de la liste pour basculer entre **Households** et **Table**. La vue **Table** affiche une personne par ligne ; c'est là que vous pouvez trier et choisir les colonnes (voir ci-dessous). B1 mémorise votre choix sur cet appareil.

Dans la vue **Table**, le statut de membre de chaque personne apparaît sous son nom ; chacun des sept statuts a sa propre couleur, identique à celle utilisée sur la fiche de la personne. Toute personne dont le rôle dans le foyer est défini sur **Child** affiche également une étiquette **Child** à côté de son statut. Pour désigner quelqu'un comme enfant, définissez son rôle dans le [panneau du foyer](./adding-people.md#managing-households) sur sa fiche.

Par défaut, la page charge la première partie de votre annuaire. Si vous avez davantage de personnes, cliquez sur **Show All Members** sous la liste pour charger tout le monde.

### Personnes inactives et décédées

Les personnes dont le statut de membre est **Inactive** ou **Deceased** ne figurent pas sur la page People par défaut, afin que la liste ne présente que les personnes avec lesquelles vous travaillez actuellement. Pour les afficher, activez **Include inactive and deceased** à côté du bouton **View as**. B1 mémorise ce paramètre sur cet appareil.

Lorsqu'une recherche exclut des personnes inactives ou décédées qui correspondent, une ligne au-dessus des résultats le signale, par exemple **3 inactive or deceased people also match**. Cliquez sur **Show** pour les inclure. Une recherche ou une liste enregistrée qui filtre elle-même sur le statut de membre, comme une liste **Inactive**, affiche toujours les statuts qu'elle demande.

## Recherche rapide

La zone **Find a household or person**, en haut de la page People, vous permet de retrouver des membres en temps réel :

1. Cliquez sur la **zone de recherche** en haut de la page People.
2. Commencez à taper un nom.
3. Les résultats se filtrent automatiquement pendant la saisie (avec un bref délai d'environ une demi-seconde, pour que la recherche ne se lance pas à chaque frappe).
4. La liste ci-dessous se met à jour pour n'afficher que les résultats correspondants.

Cliquez sur **Clear** (sous la zone de recherche) pour réinitialiser la recherche et afficher à nouveau l'ensemble de votre annuaire.

:::tip
Inutile d'appuyer sur Entrée. La recherche se lance automatiquement dès que vous arrêtez de taper.
:::

## Trier les résultats

Dans la vue **Table**, les personnes sont listées par nom de famille, puis par prénom. Vous pouvez trier l'annuaire différemment en cliquant sur l'en-tête de n'importe quelle colonne :

1. Cliquez sur un **en-tête de colonne** (par exemple **Name** ou **Email**) pour trier selon cette colonne.
2. Cliquez à nouveau sur le même en-tête pour inverser l'ordre de tri.

Le premier clic trie la colonne par ordre croissant (de A à Z, du plus jeune au plus âgé, date la plus ancienne en premier), et la flèche à côté de l'en-tête indique le sens du tri. Les personnes sans valeur dans cette colonne sont toujours listées en dernier. Cela facilite la recherche par ordre alphabétique, par âge ou selon n'importe quelle autre colonne visible. B1 mémorise le tri sur cet appareil : le tableau reste trié de la même façon après un rechargement de la page ou une visite ultérieure.

## Personnaliser les colonnes {#customizing-columns}

Toutes les informations n'ont pas besoin d'être visibles en même temps. Vous pouvez choisir les colonnes qui apparaissent dans le tableau :

1. Cliquez sur l'icône **Select columns** dans l'en-tête de la page People. (Les colonnes s'appliquent à la vue **Table** : cocher une colonne fait donc aussi basculer la page en vue **Table**.)
2. Cochez ou décochez des colonnes pour les afficher ou les masquer. L'onglet **Standard** propose :
   - **Photo** et **Display Name** (affichées par défaut)
   - **Last Name**, **First Name** et **Middle Name**
   - **Address**, **City**, **State/Province** et **Zip/Postal**
   - **Primary Email** et **Primary Phone** (le numéro mobile, ou le numéro du domicile ou du travail à défaut de mobile)
   - **Birth Date**, **Birthday (No Year)** et **Age**
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status** et **Anniversary**
   - **Name Tag Notes**
   - **Date Added** -- date de création de la fiche de la personne
   - **Has Login**, **Login Email** et **Login Created** -- si la personne possède un compte B1, l'adresse courriel avec laquelle elle se connecte, et la date de création de son compte, qui peut être antérieure au jour où elle a rejoint votre église (proposé uniquement si vous pouvez consulter les personnes)
   - **Delete Option** -- ajoute une icône de suppression à chaque ligne (proposée uniquement si vous pouvez modifier les personnes)
   **Donor Number** est décochée par défaut. Activez-la si votre église numérote ses donateurs, puis cliquez sur son en-tête pour trier par cette colonne.
3. Le tableau se met à jour immédiatement en fonction de vos choix. Cliquez sur **Done** (ou **Close**) pour fermer la boîte de dialogue **Select Columns**. B1 mémorise vos colonnes sur cet appareil.

### Afficher des champs personnalisés en colonnes {#showing-custom-fields-as-columns}

Le sélecteur de colonnes comporte deux onglets : **Standard** regroupe les colonnes intégrées énumérées ci-dessus, et **Custom** regroupe vos [champs personnalisés](../settings/custom-fields.md) ainsi que les questions des formulaires destinés aux personnes. Cochez un champ personnalisé dans l'onglet **Custom** pour l'ajouter comme colonne : la valeur de chaque personne pour ce champ apparaît alors dans le tableau. Les valeurs sont affichées de la même façon que sur la fiche de la personne : les champs Oui/Non affichent *Yes* ou *No*, les champs à choix multiple affichent le libellé de l'option, et les dates sont affichées au format court. Les personnes sans valeur pour le champ ont une cellule vide.

## Exporter les résultats de recherche

Vous pouvez à tout moment télécharger vos résultats de recherche actuels au format CSV :

1. Appliquez les recherches ou les filtres souhaités.
2. Cliquez sur le bouton **Export** dans l'en-tête de la page People.
3. Un fichier CSV est téléchargé sur votre ordinateur, prêt à être ouvert dans Excel, Google Sheets ou tout autre tableur.

Pour plus de détails sur l'export, consultez [Exporter des données](./exporting-data.md).

:::tip
Pour des requêtes plus avancées (par exemple retrouver toutes les personnes absentes depuis trois mois), essayez la fonctionnalité [AI Search](./ai-search.md), qui permet de rechercher à l'aide de questions formulées en langage courant.
:::

## Recherche avancée {#advanced-search}

La recherche avancée vous permet de créer des filtres précis en combinant des conditions. Ouvrez-la en cliquant sur **Advanced** sous la zone de recherche de la page People, puis développez une catégorie et cochez les champs sur lesquels filtrer (vous pouvez cliquer sur le nom du champ ou sur sa case), en choisissant un opérateur et une valeur pour chacun. Les catégories comprennent **Names**, **Demographics** (y compris **Grade** et **School**), **Contact Information**, **Membership & Groups** (statut de membre, campus, date d'ajout, compte de connexion, appartenance à un groupe et catégorie de groupe), **Activity** (dons et présences) et **Custom Fields**.

Il n'y a pas de bouton de recherche : les résultats se mettent à jour automatiquement environ une demi-seconde après chaque modification d'un filtre, et les personnes doivent satisfaire à tous les filtres cochés. Les filtres activés apparaissent sous forme de puces au-dessus des catégories : cliquez sur le **x** d'une puce pour retirer ce filtre, ou sur **Clear All** pour tous les retirer. Cliquez à nouveau sur **Advanced** pour masquer le panneau.

**Membership Status** vous permet de choisir plusieurs statuts à la fois. Sélectionnez **is any of** pour trouver les personnes ayant l'un des statuts cochés (par exemple, Members et Regular Attendees ensemble), ou **is none of** pour trouver toutes les personnes sauf celles de ces statuts (par exemple, toutes les personnes qui ne sont pas des Visitors). **Grade** fonctionne de la même façon, avec **is any of** / **is none of** et une liste de classes ; **School** est un filtre textuel.

**Group Category** (sous **Membership & Groups**, juste après **Group Member**) trouve toutes les personnes appartenant à un groupe d'une catégorie. Choisissez une catégorie, comme Homegroups, avec **is member of**, ou utilisez **is not member of** pour trouver les personnes qui ne sont dans aucun de ces groupes. Ce filtre n'apparaît que si vous pouvez voir les membres des groupes et si les groupes de votre église ont des catégories. Les équipes de ministère ne sont pas listées comme catégories.

**Birth Month** et **Anniversary Month** comportent une option **This month**. Une [liste enregistrée](./lists.md) qui utilise cette option suit toujours le calendrier : une liste « Birthdays this month » affiche donc les anniversaires de décembre en décembre, sans avoir à être modifiée.

Pour retrouver les nouvelles personnes, ouvrez **Membership & Groups** et cochez **Date Added**. Le filtre commence sur **in the last N days** avec 30 renseigné, ce qui permet de trouver en un clic toutes les personnes ajoutées au cours du dernier mois ; modifiez le nombre de jours, ou passez à *equals / after / before* pour choisir une date. **Birth Date** et **Anniversary** proposent également **in the last N days**. La date d'ajout n'est enregistrée que pour les personnes créées depuis fin octobre 2026 : les personnes ajoutées auparavant n'ont pas de date, et ce filtre ne les trouve donc pas.

**Has Login** (sous **Membership & Groups**) trouve les personnes qui ont un compte B1 (**Oui**) ou qui n'en ont pas encore (**Non**). Enregistrez la recherche **Non** comme une [Liste](./lists.md) pour suivre les personnes qui ont encore besoin d'une invitation. Elle n'apparaît que si vous pouvez consulter les personnes.

### Trouver les personnes qui n'ont pas donné

Sous **Activity**, cochez **Member Donations** puis cliquez sur **Configure**. Dans la zone **Type**, choisissez :

- **has donated (in general)** ou **has donated to** (en sélectionnant un **Fund**) pour trouver les donateurs, ou
- **has not donated (in general)** ou **has not donated to** (en sélectionnant un **Fund**) pour trouver les personnes sans don sur la période.

Renseignez les dates **From** et **To**, puis cliquez sur **Save**. La puce de filtre affiche *Not donated: ...* pour les choix « has not ». Vous pouvez l'enregistrer comme [liste](./lists.md) dynamique, par exemple « Regular attendees who haven't given this year ». **Member Donations** n'apparaît que pour le personnel autorisé à consulter les dons.

La catégorie **Custom Fields** répertorie les [champs personnalisés](../settings/custom-fields.md) de votre église, c'est-à-dire les champs de personne que votre église définit dans un [pack de personnalisation](../settings/customizations.md) pour suivre ses propres informations (par exemple une date d'expiration de vérification d'antécédents). Les opérateurs proposés correspondent au type de chaque champ : les champs texte proposent *contains / equals / starts with / ends with*, les champs numériques proposent les opérateurs de comparaison, les champs date proposent *equals / after / before*, et les champs Oui/Non et à choix multiple vous permettent de choisir une valeur. Tout champ sur lequel vous pouvez filtrer ici peut être enregistré comme [liste](./lists.md) dynamique.

## Doublons possibles {#possible-duplicates}

Le personnel autorisé à modifier les personnes voit un bouton **Possible duplicates** dans la ligne des listes enregistrées, à côté de **Everyone**. Cliquez dessus pour voir les paires de fiches qui correspondent peut-être à la même personne. B1 considère deux personnes comme des doublons possibles lorsqu'elles ont le même prénom et le même e-mail ou numéro de téléphone, ou le même prénom, nom et date de naissance. (Un téléphone fixe ou un e-mail partagé ne suffit pas à lui seul, afin que les conjoints et les enfants ne soient pas listés.)

Chaque paire affiche le nom, l'e-mail, le téléphone, la date de naissance et la date d'**Added** des deux personnes, ainsi que le critère de correspondance (par exemple *Same email, phone*). Cliquez sur un nom pour ouvrir la fiche de cette personne.

1. Cliquez sur **Merge** à côté d'une paire.
2. La boîte de dialogue de fusion s'ouvre, la fiche ajoutée en premier étant définie comme celle à conserver (si l'une des deux est votre propre fiche, c'est la vôtre qui est conservée).
3. Résolvez les champs dont les deux fiches diffèrent, puis cliquez sur **Confirm**.

La fusion transfère tout ce qui provient de l'autre fiche sur celle que vous conservez. La liste se recharge à la fin de la fusion. Si aucune paire n'est trouvée, la page indique « No possible duplicates found ». Cliquez sur **Everyone** pour revenir à votre annuaire.

:::tip
Après un [import](./importing-data.md) important, consultez **Possible duplicates** pour repérer les personnes entrées deux fois. Pour empêcher la création de nouveaux doublons au moment de leur ajout, consultez [Avertissements de doublons](./adding-people.md#duplicate-warnings).
:::

## Enregistrer des recherches comme listes

Après une recherche qui renvoie au moins une personne, un bouton **Save as List** apparaît dans l'en-tête de la page People (pour le personnel autorisé à modifier les personnes). Cliquez dessus pour enregistrer votre requête actuelle sous un nom et une catégorie facultative, afin de la recharger instantanément lors de vos prochaines sessions. Consultez [Listes enregistrées](./lists.md) pour tous les détails.
