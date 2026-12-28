---
title: "Importer des données"
description: "Intégrez les personnes, groupes, présences et dossiers de dons existants dans B1 Admin à l'aide de l'outil B1 Transfer, ou exportez une sauvegarde de vos données à tout moment."
---

# Importer des données

<div class="article-intro">

L'outil B1 Transfer facilite l'intégration de vos données existantes dans B1, que vous partiez d'un tableur vierge, que vous migriez depuis une autre plateforme de gestion d'église ou que vous importiez des enregistrements de dons. Il peut aussi servir à exporter ou sauvegarder vos données à tout moment.

</div>

## Vidéo de formation

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer d'un compte B1 Admin actif avec accès aux **Paramètres**.
- Exportez et préparez vos données depuis votre ancien système avant de commencer.
- Cet outil est destiné à la migration initiale des données. Si vous utilisez déjà B1 depuis un certain temps, une nouvelle importation risque de créer des doublons.

</div>

## Accéder à l'outil de transfert

1. Connectez-vous à **B1 Admin**.
2. Ouvrez le [menu Aller à](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Paramètres**, puis cliquez sur **Paramètres**.
3. Cliquez sur le lien **Import/Export** sous le nom de votre église, en haut du menu des paramètres à gauche.
4. L'outil **B1 Transfer** s'ouvre dans un nouvel onglet, à l'adresse [transfer.b1.church](https://transfer.b1.church).

L'outil de transfert vous guide en quatre étapes : Source, Aperçu, Destination et Transfert.

---

## Étape 1 - Choisir la source

Sélectionnez l'origine de vos données, ou cliquez sur **Detect format from file** pour que l'outil en suggère une.

- **Base de données B1** — Lit directement depuis une église B1. Choisissez **Hosted B1** ou **My own server**, connectez-vous, puis cliquez sur **Load this church's data**. Voir [Passer de Hosted B1 à votre propre serveur](#moving-servers).
- **Sauvegarde B1** — Le fichier `.sqlite` issu d'une exportation de sauvegarde B1. Son chargement dans la **Base de données B1** restaure le contenu de la sauvegarde, à l'exception des dons récurrents (voir [Contenu de la sauvegarde](./exporting-data.md#b1-backup-contents)). Si le fichier est endommagé ou n'est pas une sauvegarde B1, l'outil l'indique et rien n'est importé. Pour essayer l'outil d'abord, utilisez le lien pour télécharger une église d'exemple.
- **CSV / Excel personnalisé** — Tout fichier CSV ou Excel contenant des données de personnes. Après le téléversement, vous devrez faire correspondre vos colonnes aux champs B1 avant que l'importation ne se poursuive.
- **Archive ZIP B1** : un fichier zip de CSV au format plus ancien de B1. Utilisez-le pour restaurer une exportation réalisée avant que les sauvegardes deviennent un fichier `.sqlite` unique, le 23 décembre 2026. Ces archives ne contiennent ni notes, ni campagnes, ni engagements, ni dons récurrents.
- **Breeze** — Personnes, étiquettes (sous forme de groupes), contributions et notes.
- **Planning Center** — Personnes, foyers et dons.
- **Tithe.ly** — Personnes, transactions et groupes.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** et **TouchPoint** — Personnes et dons.

Vous pouvez glisser-déposer vos fichiers dans la zone de téléversement, ou cliquer pour les rechercher. Pour les autres plateformes, choisissez les fichiers de personnes et de dons **ensemble** ; il n'est pas nécessaire de les compresser au préalable. Si un fichier ne peut pas être lu, l'outil affiche l'erreur au lieu de recommencer.

---

## Étape 1b - Faire correspondre les champs (CSV / Excel personnalisé uniquement)

Si vous avez sélectionné **CSV / Excel personnalisé**, après le téléversement de votre fichier, l'outil affiche un écran de correspondance des champs avant de passer à l'aperçu.

Chaque colonne de votre fichier est listée avec une valeur d'exemple. Pour chaque colonne, utilisez la liste déroulante pour choisir le champ B1 correspondant. L'outil détecte automatiquement les noms de colonnes courants comme « Prénom », « E-mail » ou « Code postal », mais vous devez vérifier chaque ligne et corriger ce qu'il a pu manquer.

Les champs B1 disponibles comprennent :

- Prénom, Nom, Deuxième prénom, Surnom, Nom d'affichage, Titre/Civilité, Suffixe
- E-mail, Téléphone domicile, Téléphone portable, Téléphone professionnel
- Adresse ligne 1, Adresse ligne 2, Ville, Région/État, Code postal
- Date de naissance, Date d'anniversaire de mariage, Genre, Situation matrimoniale, Statut d'adhésion
- Rôle dans le foyer (Chef de famille, Conjoint, Enfant), Niveau scolaire
- Notes pour badge -- allergies et autres courtes notes imprimées sur les badges, jusqu'à 20 caractères. Les notes plus longues sont tronquées ; l'aperçu vous en avertit et montre ce qui restera.
- Nom du foyer/de la famille — les personnes ayant la même valeur ici sont regroupées dans un même foyer. Associez cette colonne si vous voulez garder les familles ensemble ; partager un même nom de famille ne suffit pas, et toute personne sans valeur reçoit son propre foyer
- Nom du groupe : rattache la personne à un groupe selon son nom
- **Champ personnalisé (correspondance par nom)** : enregistre la colonne dans l'un de vos [champs personnalisés de personne](../settings/custom-fields.md). Une zone **Nom du champ B1** apparaît, pré-remplie avec l'en-tête de la colonne. Modifiez-la pour saisir le nom exact du champ tel qu'il apparaît dans B1 (la casse n'a pas d'importance).
- **Réponse de formulaire (champ personnalisé)** : enregistre la valeur de cette colonne comme champ personnalisé rattaché à la fiche de la personne. Si vous utilisez cette option, il vous sera demandé de donner un nom au formulaire.

Les dates peuvent être saisies dans des formats courants tels que `17/09/1994` et sont converties automatiquement. Pour les champs personnalisés, les champs Oui/Non acceptent des valeurs telles que Oui, Non, O, N, Vrai, Faux, 1 et 0, et les champs à choix multiple acceptent soit le texte du choix, soit sa valeur.

:::info
Créez vos champs personnalisés de personne dans B1 Admin (dans un [pack de personnalisation](../settings/customizations.md)) avant l'importation. Une fois l'importation terminée, l'étape **Champs personnalisés** répertorie les noms de colonnes qui ne correspondent à aucun champ B1 et compte les valeurs qui ne correspondent pas au type du champ. Ces valeurs sont ignorées, et le reste de l'importation se termine normalement.
:::

Les colonnes que vous ne souhaitez pas importer peuvent être réglées sur **(Ignorer)**. Au moins un champ de nom (Prénom ou Nom) doit être associé avant de pouvoir continuer.

Cliquez sur **Confirmer la correspondance et importer** pour passer à l'aperçu.

---

## Étape 2 - Aperçu des données

Après le téléversement, l'outil affiche un aperçu de tout ce qui sera importé. Utilisez les onglets pour examiner chaque type de données :

- **Personnes** : classées par foyer, avec les photos si elles sont incluses.
- **Groupes** : organisés par campus, service, horaire et catégorie.
- **Présence** : dates des sessions, groupes et nombre de visites.
- **Dons** : lots, fonds, donateurs et montants.
- **Formulaires** : noms des formulaires et types de contenu.

Au-dessus des onglets, l'outil compte les **Personnes**, **Ménages**, **Groupes**, **Dons**, **Présences** et **Formulaires** qu'il a lus, et exécute une série de vérifications. Une case verte signifie que rien n'empêche le transfert ; une case jaune liste les vérifications qui demandent votre attention (par exemple, des dons dont le donateur n'est pas dans le fichier) et le nombre de personnes qui ressemblent à des doublons possibles. Un don posant problème, comme un montant manquant ou des montants de fonds qui ne correspondent pas au total du don, est désigné par son montant, sa date, son donateur, son lot et son fonds afin que vous puissiez le retrouver. Si les dons proviennent de la **Base de données B1**, corrigez-les dans B1 Admin, puis recommencez depuis la première étape. Elle signale aussi les colonnes qui contiennent des données que B1 n'enregistrera pas, gardez donc votre fichier d'origine. Si le fichier contient des dons, **Sommaire des dons** affiche les totaux par devise afin que vous puissiez les comparer avec votre ancien système.

Ouvrez **Vérifier et corriger les fiches** pour corriger les problèmes sans modifier votre fichier. Les modifications ici ne concernent que ce transfert :

- **Rechercher une personne** recherche par nom, courriel ou identifiant. Cliquez sur **Doublons possibles** pour ne lister que les personnes qui ressemblent à quelqu'un d'autre du fichier.
- Modifiez le **Prénom**, le **Nom**, le **Courriel** ou la **Clé de ménage** d'une personne (les personnes ayant la même clé sont regroupées dans un même ménage), ou cliquez sur **Exclure** pour les laisser de côté. Exclure une personne laisse aussi de côté ses dons, présences, appartenances aux groupes et soumissions de formulaires.
- **Nettoyer les espaces des courriels et téléphones** supprime les espaces superflus et met les adresses courriel en minuscules.
- Si le fichier contient des campus, choisissez un **Campus** et cliquez sur **Garder uniquement les personnes et fiches liées de ce campus** pour transférer un seul campus. Les dons anonymes sont laissés de côté ; les paramètres partagés, comme les fonds, sont conservés.
- Pour les dons dont le donateur n'est pas dans le fichier, choisissez une personne sous **Attribuer tous les dons du donateur manquant** pour lui attribuer ces dons.
- **Réinitialiser les modifications de vérification** annule tout ce qui précède.

Pour une très grande église, chaque onglet n'affiche que le début des enregistrements. Tous sont toutefois inclus dans le transfert.

Pour vérifier que les données survivront au transfert, cliquez sur **Tester la sauvegarde B1**. L'outil écrit un fichier de sauvegarde B1 dans votre navigateur, le relit et signale toute différence de nombres ou de totaux de dons. Cliquez sur **Télécharger la sauvegarde de test** pour conserver ce fichier.

Vérifiez attentivement avant de poursuivre. Si quelque chose semble incorrect, cliquez sur **Recommencer** et corrigez votre fichier source.

---

## Étape 3 - Choisir la destination

Sous **Données à inclure**, décochez ce que vous ne voulez pas transférer : **Personnes et ménages**, **Groupes et membres**, **Présences**, **Dons** ou **Formulaires et soumissions**. Puis, sous **Envoyer vers**, sélectionnez la destination des données :

- **Base de données B1** — Importe directement dans une église B1, sur Hosted B1 ou sur votre propre serveur. Une fois connecté, l'outil vérifie vos dossiers B1 actuels et affiche **Vérifier les modifications apportées à** le nom de votre église (voir [Vérifier les correspondances avec les personnes existantes](#reviewing-matches)), puis le nombre final d'enregistrements à ajouter. Cliquez sur **Démarrer le transfert** pour confirmer.
- **Sauvegarde B1** : télécharge vos données, photos comprises, dans un seul fichier `.sqlite` qui pourra être restauré plus tard. Le fichier n'est pas chiffré ; gardez-le donc privé. Voir [Exporter les données](./exporting-data.md#full-data-export-from-settings).
- **Archive ZIP d'exportation Breeze** : convertit vos données au format Breeze.
- **Archive ZIP Planning Center** : convertit vos données au format Planning Center.
- **Tithe.ly Export** et **CCB / Pushpay Export** — Convertissez vos données au format utilisé par ces systèmes.

Un don réparti sur plusieurs fonds est écrit sous forme d'une ligne par fonds dans les fichiers Breeze, Tithe.ly et CCB / Pushpay, chacune avec le montant de ce fonds.

### Vérifier les correspondances avec les personnes existantes {#reviewing-matches}

Lorsque vous importez dans la **Base de données B1**, l'outil compare chaque personne entrante avec les personnes déjà présentes dans B1 et liste les correspondances probables sous **Examiner les doublons possibles**. Chacune affiche la personne entrante et la personne existante côte à côte (nom, courriel, téléphones, adresse, anniversaire et ménage), ainsi que les critères de correspondance. Un anniversaire qui ne concorde pas est signalé en orange. Pour chaque personne entrante, choisissez :

- **Garder les deux** (par défaut) — ajoute la personne entrante comme nouvelle personne.
- **Lier la personne existante** — utilise la personne et le ménage existants dans B1 au lieu d'en créer un nouveau. Ses dons, présences et autres dossiers sont rattachés à cette personne, et les nouveaux proches et contacts de récupération du fichier rejoignent le foyer de cette personne. Si des proches liés se trouvent dans des foyers B1 différents, choisissez celui à utiliser.
- **Fusionner les champs vides** — lie comme **Lier la personne existante**, et complète aussi le téléphone, le courriel ou l'anniversaire de la personne existante lorsque B1 n'en a pas. Rien de déjà présent dans B1 n'est écrasé, et les valeurs des champs personnalisés ne sont pas modifiées.
- **Ignorer et exclure les dossiers liés** — laisse la personne de côté, ainsi que ses dons et autres dossiers.

**Lier toutes les correspondances uniques de nom et de coordonnées** lie chaque personne dont le nom et les coordonnées correspondent exactement à une seule personne de B1. **Tout réinitialiser** revient à **Garder les deux** pour tout le monde. Une ligne sous la liste totalise ce qui sera lié, mis à jour et ignoré, ainsi que le nombre de dons exclus. Si des personnes doivent être fusionnées, cochez **Appliquer les mises à jour de profil vérifiées. Sauvegardez B1 d'abord.** avant que **Démarrer le transfert** ne devienne disponible.

:::warning
Copier une église sur elle-même dupliquerait tout. Lorsque les données proviennent d'une église B1, l'outil vous demande de choisir un autre serveur ou une autre église comme destination.
:::

---

## Étape 4 - Transfert {#step-4---run}

L'outil traite le transfert et affiche la progression de chaque étape :

- Campus, services et horaires
- Personnes
- Photos, ainsi que les images des groupes, des contacts de retrait et des formulaires
- Notes
- Groupes et membres de groupes
- Dons, campagnes et engagements
- Présence
- Formulaires, questions, réponses et réponses aux formulaires
- Champs personnalisés (si vous avez associé des colonnes de champs personnalisés)
- Finalisation du fichier ou Compression (lorsque la destination est un fichier)

Lorsque la destination est la **Base de données B1**, la carte de progression s'intitule **Progression de l'importation** et se termine par **Importation terminée !** (ou **Importation terminée avec des erreurs**). Pour les destinations en fichier, les mêmes messages utilisent le mot **Exportation**.

:::info
Lors de la restauration d'une **Sauvegarde B1** ou d'une **Archive ZIP B1**, les enregistrements qui renvoient à un élément absent du fichier sont ignorés au lieu d'interrompre l'importation : adhésions aux groupes de personnes ou de groupes absents du fichier, présences pour des groupes ou des personnes supprimés, et liens entre des groupes et des horaires de service supprimés. Les sessions de présence qui n'étaient pas rattachées à un horaire de service sont tout de même restaurées. De même, lors d'une exportation, une photo qui ne peut pas être téléchargée ou lue est omise afin que l'étape **Photos** puisse se poursuivre.
:::

Une fois un import dans la **Base de données B1** terminé, **Vérifier le transfert** compare ce qui se trouve maintenant dans B1 avec ce qui s'y trouvait auparavant et avec ce que vous avez sélectionné. Cliquez sur **Vérifier les nombres de la base de données** pour voir le nombre attendu et actuel pour chaque type d'enregistrement, ainsi que les totaux de dons par devise, année, donateur, fonds, lot et statut. Un résultat vert signifie que les nombres, les relations et les totaux de dons concordent ; sinon, examinez les différences avant de modifier autre chose. **Télécharger le rapport de comptage** enregistre la comparaison dans un fichier JSON ; il contient des identifiants d'enregistrements et des totaux de dons, gardez-le donc privé.

**Activité récente sur ce navigateur** liste jusqu'à 20 transferts récents (format, heure et résultat). Ce n'est qu'un historique : il ne peut ni reprendre ni annuler un transfert.

Si une étape échoue, le transfert s'arrête à cet endroit. Pour un import, le message indique que certains enregistrements ont peut-être été sauvegardés et quel lot vérifier. Consultez ce lot sous **Paramètres > Lots** dans B1 Admin, et annulez-le si nécessaire, avant de relancer l'import. Sinon, vous risqueriez d'importer des personnes ou des dons en double. **Annuler l'importation** est aussi proposé à l'écran pour les enregistrements que B1 a confirmés avant l'échec.

:::warning
Ne fermez pas votre navigateur pendant le transfert. Attendez que toutes les étapes affichent la mention terminée.
:::

---

## Passer de Hosted B1 à votre propre serveur {#moving-servers}

Vous pouvez déplacer une église de Hosted B1 vers un serveur que vous gérez, ou inversement :

1. Sous **Choisir une source de données**, cliquez sur **Base de données B1** et indiquez où se trouve l'église actuellement : **Hosted B1** ou **My own server**.
2. Pour votre propre serveur, saisissez son **API address**, généralement l'adresse de votre site B1 suivie de `/api`, puis cliquez sur **Connect**. Le serveur doit utiliser HTTPS.
3. Connectez-vous avec votre compte sur ce serveur, puis cliquez sur **Load this church's data**.
4. Vérifiez l'aperçu et cliquez sur **Continue to Destination**.
5. Cliquez de nouveau sur **Base de données B1**, choisissez l'autre serveur et connectez-vous-y. L'église doit déjà exister sur ce serveur.
6. Vérifiez la revue, puis cliquez sur **Start Transfer**. Laissez l'onglet ouvert jusqu'à la fin du transfert.

Les photos des personnes ainsi que les images des groupes, des contacts de retrait et des formulaires sont copiées sur le nouveau serveur. Les identifiants de connexion, les rôles, les paramètres de paiement, les cartes enregistrées, les pages du site, les messages et les plans ne sont pas transférés, et les donateurs ayant des dons récurrents doivent les configurer à nouveau.

Si vous ouvrez l'outil depuis votre propre serveur, les choix s'intitulent **This server**, **Hosted B1** et **Another server**.

---

## Préparer les fichiers des autres plateformes {#preparing-files-from-other-platforms}

Exportez chaque type de données en CSV ou Excel, puis choisissez tous les fichiers en une seule fois à l'étape 1. Les colonnes peuvent être dans n'importe quel ordre, mais conservez la ligne d'en-tête et les colonnes d'identifiants. Pour importer des photos, ajoutez une archive zip d'images nommées d'après l'identifiant de chaque personne.

| Plateforme | Quoi exporter |
|---|---|
| Breeze | **Personnes**, **Étiquettes**, **Contributions** et **Notes**, depuis la page d'exportation dans **Settings**. Conservez les noms de fichiers de Breeze, car les étiquettes sont reconnues grâce à eux. |
| Planning Center | Une liste de personnes (ou toutes les personnes) en CSV, avec les colonnes **Person ID** et **Household**. Les dons en CSV, avec le **Person ID** du donateur. |
| Tithe.ly | Les personnes, et les transactions avec les colonnes nom, e-mail, date, montant et fonds affichées. |
| CCB / Pushpay | Les individus et le rapport **Transaction Detail**, chacun avec les identifiants de l'individu et de la famille. Depuis Pushpay Giving, exportez les **Transactions** avec les noms et e-mails des payeurs. |
| Elvanto | Un rapport de personnes avec **Member ID** et les colonnes de famille, et le rapport **Transactions** sous **Reports > Financial**. Ses donateurs sont associés par leur nom. |
| FellowshipOne | Rapport **P9400** pour les personnes et **G1050** pour les dons. |
| Realm | Une requête personnalisée en **Individual List (.csv)** avec **Individual Id** et **Family Id**, et le rapport **Detailed Giving**. |
| Servant Keeper | Les personnes et les contributions en Excel, avec **Individual ID** dans chacun et **Family ID** pour les personnes. Conservez **Account Name**, **Pay Type** et **Batch Date** pour les contributions. |
| ACS | **Advanced Export** pour les personnes, avec **Individual ID** et **Family ID**, et le rapport **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** avec l'option de champs **Full**, et les dons avec **User Id**. |
| Subsplash | **Transactions** depuis **Giving**. Les donateurs sont ajoutés à partir de ce fichier. |
| TouchPoint | L'export Excel standard pour les personnes, avec **PeopleId** et **FamilyId**, et les détails des donateurs ou des contributions. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch et autres | Un tableur de personnes, en utilisant **CSV / Excel personnalisé**. ChurchTrac omet les noms de colonnes, ajoutez donc d'abord une ligne d'en-tête. |

Les dons sont associés aux personnes par identifiant, ou par nom et e-mail lorsqu'il n'y a pas d'identifiant. Un donateur nommé qui ne figure pas dans le fichier des personnes est ajouté. Les paiements échoués, annulés et remboursés sont ignorés. L'aperçu répertorie tout ce qui a été laissé de côté.

:::warning
Ces plateformes vous permettent de choisir les colonnes à exporter et peuvent les modifier à tout moment. Comparez le nombre de personnes et le **Sommaire des dons** de l'aperçu avec votre ancien système avant de transférer.
:::

---

## Après l'importation

Une fois le transfert terminé, prenez quelques minutes pour vérifier vos données :

1. Parcourez la page [Personnes](../people/adding-people.md) et contrôlez quelques fiches au hasard.
2. Vérifiez que les noms, e-mails, numéros de téléphone et adresses sont correctement importés.
3. Vérifiez que les liens entre les membres d'un même foyer sont intacts. Le rôle de chaque personne dans le foyer (Chef de famille, Conjoint, Enfant ou Autre) est repris lorsque la source en contient un : une sauvegarde B1, la colonne **householdRole** dans une archive ZIP B1, **Family Role** dans Breeze ou Tithe.ly, **Family Position** dans CCB / Pushpay, et la colonne que vous associez à **Household Role** dans un fichier CSV / Excel personnalisé. Des rôles tels que « Head of Household », « Primary », « Wife » ou « Son » sont convertis en rôle B1 correspondant. Les personnes sans rôle dans le fichier sont définies comme **Autre**, sauf qu'un enfant marqué comme tel dans l'export reste un enfant ; vous pouvez modifier un rôle depuis le foyer de la personne sur la page [Personnes](../people/adding-people.md#managing-households).
4. Vérifiez les groupes et les enregistrements de dons importés.

Si vous constatez des problèmes, vous pouvez modifier les fiches individuelles depuis la page Personnes. Vous pouvez aussi relancer l'outil de transfert pour [exporter vos données](exporting-data.md) à titre de sauvegarde.

Si l'importation elle-même a mal tourné -- mauvais fichier, colonne mal associée, personnes entrées en double --, vous pouvez annuler l'ensemble de l'importation dans les 30 jours. Chaque importation vers la **base de données B1** est enregistrée comme un lot nommé *Import from `<source>` `<date>`* sous **Settings > Batches** dans B1 Admin ; cliquez sur **Undo** pour supprimer tout ce que l'importation a créé, puis corrigez votre fichier et relancez l'importation. Les enregistrements que quelqu'un a modifiés depuis l'importation sont conservés. Voir [Lots](../settings/batches.md).

Tant que les résultats d'un import restent affichés à l'écran, B1 Transfer propose aussi un bouton **Annuler l'import**, qui supprime les enregistrements créés par l'import, y compris ceux que vous avez modifiés depuis. Si l'import a fusionné des champs dans des personnes existantes, le bouton indique **Annuler les modifications** ; ces champs ne reprennent leurs anciennes valeurs que si personne ne les a modifiés depuis. N'annulez pas aussi le lot de ce même import sous **Paramètres > Lots**. Si B1 ne peut pas confirmer la suppression de certains d'entre eux, l'outil indique leur nombre. Cliquez de nouveau sur **Annuler l'import** pour ne réessayer que ceux-là.
