---
title: "Exporter des données"
description: "Exportez les personnes au format CSV, les listes de membres de groupes ou une sauvegarde complète de la base B1 depuis B1 Admin, et découvrez le contenu du fichier de sauvegarde B1."
---

# Exporter des données

<div class="article-intro">

B1 Admin vous permet d'exporter les données de votre église pour les utiliser dans des tableurs, les partager avec votre équipe ou conserver une sauvegarde. Que vous ayez besoin d'une liste rapide de noms et de courriels ou d'un export complet de la base de données, plusieurs options sont disponibles.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'un compte B1 Admin actif avec l'autorisation de consulter les données que vous souhaitez exporter. Consultez [Rôles et autorisations](roles-permissions.md) si vous ne savez pas à quel niveau d'accès vous vous trouvez.
- Pour un export complet de la base de données, vous devez avoir accès à la section **Paramètres**.

</div>

## Exporter depuis la page Personnes {#exporting-from-the-people-page}

Le moyen le plus rapide d'exporter votre annuaire est directement depuis la page **Personnes** :

1. Ouvrez le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Personnes**, puis cliquez sur **Personnes**.
2. Utilisez la barre de recherche ou les filtres pour réduire les résultats à exporter (ou laissez la liste sans filtre pour exporter tout le monde). Consultez [Rechercher des personnes](searching-people.md) pour des conseils de filtrage.
3. Cliquez sur le bouton **Exporter** dans l'en-tête de la page Personnes.
4. Un fichier CSV nommé `people.csv` sera téléchargé sur votre ordinateur, avec les personnes figurant actuellement dans vos résultats, incluant leur nom, leurs coordonnées, leur adresse, leur niveau et leur école, et les autres champs standard. Si vous n'avez pas effectué de recherche, l'export contient l'ensemble de votre annuaire, même si la page n'en affiche que la première partie.

Si les [colonnes](searching-people.md#customizing-columns) **Has Login**, **Login Email** ou **Login Created** sont cochées sur la page People, le fichier les inclut également.

Le fichier comporte aussi une colonne pour chacun des [champs personnalisés](../settings/custom-fields.md) de votre église, placée après les colonnes standard et intitulée du nom du champ :

- Les textes et les nombres apparaissent tels qu'ils ont été saisis, les dates au format court, les champs Oui/Non sous la forme *Yes* ou *No*, et les champs à choix multiple sous le libellé de l'option.
- La cellule est vide pour les personnes qui n'ont aucune valeur, et un champ que personne n'a rempli obtient tout de même sa colonne.
- Un champ personnalisé portant le même nom qu'une colonne standard reçoit " (custom)" ajouté à son en-tête. Par exemple, un champ personnalisé nommé *Grade* est exporté sous le nom *Grade (custom)*.
- Une valeur qui commence par `=` ou `@`, ou par `+` ou `-` lorsqu'elle n'est pas un nombre, reçoit une apostrophe simple (`'`) devant elle, afin qu'Excel et Google Sheets l'affichent comme du texte au lieu de l'exécuter comme une formule. Les numéros de téléphone comme *+1 555 0100* ne sont pas modifiés. Les autres boutons **Export** de B1 Admin font de même.
- Si B1 ne peut pas charger les valeurs d'un champ, cette colonne est omise et vous voyez le message *Some custom fields could not be loaded and were left out of the export.*

:::tip
L'export contient toutes les personnes de vos résultats actuels. Effectuez une recherche, chargez une [liste enregistrée](./lists.md) ou utilisez d'abord la recherche **Avancée** pour n'exporter que les personnes dont vous avez besoin.
:::

## Export complet des données depuis les Paramètres {#full-data-export-from-settings}

Pour un export complet de toutes vos données B1 (pas seulement les personnes), utilisez l'outil d'export des Paramètres :

1. Dans le menu Accès rapide, choisissez **Paramètres > Paramètres**.
2. Cliquez sur le lien **Importer/Exporter** sous le nom de votre église, en haut du menu de paramètres à gauche.
3. Sous **Choisir une source de données**, cliquez sur la carte **Base de données B1**. Choisissez **Hosted B1** ou votre propre serveur, connectez-vous si on vous le demande, et cliquez sur **Load this church's data**.
4. Vérifiez l'aperçu des données, puis cliquez sur **Continuer vers la destination**.
5. Sous **Données à inclure**, laissez toutes les cases cochées pour une sauvegarde complète.
6. Sous **Envoyer vers**, cliquez sur **Sauvegarde B1**, puis cliquez sur **Démarrer l'export**.
7. Suivez la progression de l'export jusqu'à ce que toutes les étapes soient terminées.
8. La sauvegarde se télécharge automatiquement sous la forme d'un seul fichier nommé d'après la date, par exemple `B1Backup-2026-12-24.sqlite`. Recherchez-le dans votre dossier de téléchargements.

:::warning
Le fichier de sauvegarde n'est pas chiffré. Il contient les coordonnées, les enregistrements de dons et les notes confidentielles que vous pouvez lire. Conservez-le avec le même soin que vos registres de dons.
:::

### Contenu de la sauvegarde {#b1-backup-contents}

- les personnes (avec leurs photos) et les foyers, y compris les contacts de récupération des enfants
- notes sur les personnes
- les campus, les cultes et les horaires de culte
- les groupes et leurs membres
- images pour les groupes, les contacts de retrait et les formulaires
- les fonds et les dons, y compris les dons répartis sur plusieurs fonds
- campagnes et engagements
- dons récurrents, à titre d'historique seulement
- la fréquentation
- les formulaires, les questions, les soumissions et les réponses
- les champs personnalisés et leurs valeurs
- les listes de personnes enregistrées

Elle ne contient pas les identifiants de connexion, les rôles, les moyens de paiement enregistrés, les paramètres de l'église et des paiements, les messages, les plans et horaires de service, les tâches, les calendriers, les pages du site web, les fichiers téléversés, les groupes et formulaires archivés, ni les listes privées créées par d'autres personnes.

**La sauvegarde ne contient que ce que vous êtes autorisé à voir.** Si votre rôle ne couvre pas certains éléments, B1 Transfer les répertorie sous **Exclus** avant l'exportation, puis de nouveau à l'ouverture du fichier. Pour une sauvegarde complète, faites-la réaliser par une personne disposant de l'accès complet. Une photo ou une image qui ne peut pas être téléchargée est ignorée et signalée dans le fichier.

### Restaurer une sauvegarde {#restoring-a-backup}

Choisissez **Sauvegarde B1** comme source et **Base de données B1** comme destination (voir [Importer des données](./importing-data.md)). Les foyers, les contacts de récupération et les listes enregistrées sont reconstruits avec les personnes. Les filtres des listes enregistrées sont redirigés vers les groupes, fonds, campus et champs personnalisés restaurés. Certains éléments reviennent différemment :

- **Les dons récurrents ne sont jamais importés.** Les calendriers existants continuent de fonctionner chez le fournisseur de paiement. Les donateurs qui passent à un nouveau compte d'église ou à un nouveau fournisseur doivent reconfigurer leur don.
- **Les notes** sont restaurées au nom de la personne qui effectue l'importation, avec l'auteur et la date d'origine sur la première ligne.

:::info
Les exportations réalisées avant le 23 décembre 2026 étaient des fichiers zip de CSV. Vous pouvez toujours les restaurer en choisissant **Archive ZIP B1** comme source.
:::

### Obtenir des feuilles de calcul à la place {#getting-spreadsheets-instead}

La sauvegarde est un fichier de base de données, que Excel et Google Sheets ne peuvent pas ouvrir. Pour des fichiers que vous pouvez ouvrir dans un tableur, choisissez **Archive ZIP d'exportation Breeze** (personnes, étiquettes et dons), **Exportation Tithe.ly** (personnes, groupes et dons) ou **Exportation CCB / Pushpay** (personnes et dons) sous **Envoyer vers**. Si vous n'avez besoin que des personnes, [exportez depuis la page Personnes](#exporting-from-the-people-page).

## Exporter le dossier d'une personne {#exporting-one-persons-record}

La fiche d'une personne comporte deux actions d'export dans la rangée de liens sous son foyer, à côté de **Flux de travail** et **Fusionner**. Elles n'ont pas le même rôle :

### Exporter (détails et réponses aux formulaires en CSV)

**Exporter** crée une feuille de calcul contenant les détails d'une personne ainsi que les réponses qu'elle a données dans vos [formulaires Personnes](../forms/creating-forms.md). Elle apparaît pour le personnel qui peut modifier ou administrer les formulaires.

1. Ouvrez la fiche de la personne et cliquez sur **Exporter** sous son foyer.
2. La boîte de dialogue **Exporter** liste chaque formulaire Personnes soumis par la personne. Sous **Formulaires**, décochez les formulaires à exclure, ou utilisez **Tous les formulaires** pour tous les basculer. Le tableau de droite prévisualise chaque **Formulaire**, **Question** et **Réponse** qui seront inclus ; saisissez dans **Rechercher** pour trouver une question ou une réponse, et les pastilles au-dessus du tableau comptent les *réponses correspondantes* et les *formulaires sélectionnés*.
3. Cliquez sur **Exporter**. Si vous avez décoché tous les formulaires, le bouton indique **Exporter sans formulaires** et le fichier ne contient que les détails personnels.

Le téléchargement porte le nom de la personne (par exemple `Jane_Smith_details.csv`). Il commence par une section **Personne** -- nom d'affichage, prénom, deuxième prénom, nom, surnom, courriel, notes pour l'étiquette, numéro de donateur, statut d'appartenance, genre, état civil, date de naissance, anniversaire de mariage, adresse, téléphones domicile, travail et mobile (avec postes), et indication si la personne est masquée du répertoire des membres -- suivie d'une section par formulaire comportant une ligne pour chaque question et sa réponse. Les questions de titre et de paiement sont omises. Les réponses Oui/Non s'affichent *Yes* ou *No*, et les dates sont écrites au format court.

### Exporter les données (ce que B1 détient, en JSON) {#export-data-what-b1-holds-as-json}

**Exporter les données** télécharge un seul fichier JSON contenant les données conservées pour la personne dans B1 : sa fiche, son foyer, ses appartenances à des groupes, ses présences, ses dons, ses notes, ses documents et ses soumissions de formulaires. Il est destiné aux demandes d'accès aux données au titre du RGPD et à la remise d'une copie complète de ses données à un membre. Les messages privés sont exclus, car seules les personnes d'une conversation peuvent les lire. Il n'apparaît que pour les **Domain Admins**, et le même bouton **Exporter les données** figure aussi dans la section **Gestion des données** du formulaire de modification de la personne. Le fichier se nomme `person-data-<id>.json`. Voir [Utiliser les outils de gestion des données](../settings/data-security.md#using-the-data-management-tools).

:::tip
Utilisez **Exporter** lorsqu'un responsable de ministère a besoin des réponses d'inscription ou d'accueil d'une personne dans un tableur. Utilisez **Exporter les données** lorsque la personne elle-même demande ses données.
:::

## Exporter les données d'un groupe {#exporting-group-data}

Vous pouvez aussi exporter les listes de membres de groupes individuels. Depuis la page **Groupes**, ouvrez un groupe et cliquez sur l'**icône de téléchargement** pour exporter la liste des membres de ce groupe. Consultez [Membres du groupe](../groups/group-members.md) pour plus de détails.

:::info
Les fichiers CSV exportés fonctionnent avec toutes les principales applications de tableur, dont Microsoft Excel, Google Sheets et Apple Numbers.
:::
