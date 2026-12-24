---
title: "Créer des formulaires"
description: "Créez des formulaires personnalisés dans B1 Admin pour les inscriptions aux événements, les sondages et les fiches de visiteurs, puis partagez-les par lien, code QR ou impression."
---

# Créer des formulaires

<div class="article-intro">

Créez des formulaires personnalisés pour recueillir des informations auprès de votre communauté. Vous pouvez créer des formulaires pour les inscriptions aux événements, les sondages, les fiches de visiteurs, les demandes d'adhésion, et plus encore. Les formulaires peuvent être liés aux personnes de votre base de données ou utilisés comme pages autonomes disposant de leur propre URL publique.

</div>

## Vidéo de formation

<YouTube id="ZoJgln8E_wU" title="Créer des formulaires et gérer les soumissions dans B1" next="Lancer le site web de votre église dans B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Pour les formulaires **Personnes** (liés aux fiches de personnes), vous devez d'abord avoir [des personnes dans votre base de données](../people/adding-people.md).
- Pour les formulaires qui collectent des **paiements**, vous devez avoir [configuré Stripe pour les dons en ligne](../donations/online-giving-setup.md).

</div>

## Créer un nouveau formulaire

1. Ouvrez le [menu de raccourcis](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Personnes** et cliquez sur **Formulaires**.
2. Cliquez sur **Ajouter un formulaire**.
3. Saisissez un **nom** pour votre formulaire.
4. Choisissez le type de formulaire dans la liste déroulante **Associer à** (le texte d'aide indique « Les formulaires Personnes sont remplis à partir de la fiche d'une personne. Choisissez Autonome pour obtenir un lien partageable. ») :
   - **Personnes** — Associe les soumissions aux [fiches de personnes](../people/adding-people.md) de votre base de données. Les formulaires Personnes sont remplis à partir de la fiche d'une personne, ils ne reçoivent donc pas de lien partageable.
   - **Autonome** — Crée un formulaire indépendant avec sa propre URL publique, idéal pour les inscriptions externes. Seuls les formulaires Autonomes proposent une [photo d'en-tête](#adding-a-header-photo), un [code QR](#sharing-a-form-with-a-qr-code), un [groupe lié](#linking-a-form-to-a-group) et **Créer une fiche de personne à partir des soumissions**.
5. Pour un formulaire Autonome, vous pouvez renseigner dès maintenant le reste de ses [propriétés](#configuring-form-properties), ou plus tard.
6. Cliquez sur **Enregistrer** pour créer le formulaire.

Votre nouveau formulaire apparaît dans la liste. Cliquez dessus pour commencer à ajouter des questions.

## Imprimer un formulaire vierge {#printing-a-blank-form}

Besoin d'une copie papier à distribuer -- pour une fiche de visiteur au bureau d'accueil, ou un formulaire qu'une personne sans accès à Internet peut remplir à la main ? Cliquez sur **Imprimer** à côté d'un formulaire dans la liste principale des Formulaires pour ouvrir un aperçu **Imprimer le formulaire**, puis cliquez sur **Imprimer**. Les champs vierges s'impriment avec un trait ou une case pour chaque question afin que les personnes puissent les remplir à la main : une case pour les questions **Zone de texte**, les cases **Oui** et **Non** pour les questions **Oui/Non**, un petit rond par choix pour **Choix multiple**, et un carré par choix pour **Case à cocher**. Les questions obligatoires sont marquées d'un astérisque, et les questions **Paiement** sont omises de la version papier puisqu'elles ne peuvent être payées qu'en ligne. En haut de la page figurent le logo de votre église (le **Logo sur fond clair** de [Site web > Apparence](../website/appearance.md), si vous en avez téléversé un), suivi du nom de votre église, puis du nom du formulaire. Il n'existe aucune autre option d'impression -- imprimez tout le formulaire ou rien.

## Partager un formulaire avec un code QR {#sharing-a-form-with-a-qr-code}

Les formulaires Autonomes ont un lien **Code QR** à côté d'eux dans la liste principale des Formulaires (les formulaires archivés n'en ont pas). Cliquez dessus pour ouvrir un code QR pour l'URL publique du formulaire, avec le lien affiché dessous. Cliquez sur **Télécharger le PNG** pour enregistrer le code en image que vous pourrez imprimer sur les bulletins ou afficher sur les diapositives. Toute personne qui le scanne ouvre le formulaire sur son téléphone.

Pour afficher un formulaire Autonome dans un site web que vous hébergez hors de B1, ouvrez le formulaire, cliquez sur **Code d'intégration** et suivez [Intégrer B1 sur votre propre site web](../website/embedding.md).

## Ajouter des questions {#adding-questions}

1. Ouvrez votre formulaire et allez à l'onglet **Questions**.
2. Cliquez sur **Ajouter une question**.
3. Sélectionnez un **Type de champ** :
   - **Titre** — Un titre de section qui découpe un long formulaire en parties (voir [Ajouter des titres de section](#adding-section-headings))
   - **Zone de texte** — Pour de courtes réponses textuelles
   - **Nombre entier** et **Décimal** — Pour les nombres
   - **Date** — Pour les sélections de date
   - **Oui/Non** — Pour une réponse par oui ou par non
   - **E-mail** — Pour les adresses e-mail
   - **Numéro de téléphone** — Pour la saisie d'un téléphone
   - **Zone de texte longue** — Pour les réponses plus longues
   - **Choix multiple** — Pour choisir une option parmi plusieurs
   - **Case à cocher** — Pour cocher un nombre quelconque d'options
   - **Paiement** — Pour collecter des paiements
   - **Téléversement de fichier** — Pour un document ou une photo, par exemple un permis de conduire (voir [Collecter des fichiers](#collecting-files)). N'apparaît qu'une fois que votre église a connecté son propre stockage.
4. Saisissez un **Titre** et une **Description** facultative pour la question. La description apparaît sous la question lorsque les personnes remplissent le formulaire, utilisez-la donc pour des indications comme « Indiquez les allergies que nous devrions connaître. » Les descriptions peuvent contenir jusqu'à 255 caractères et prennent en charge le Markdown : `**gras**`, `*italique*`, des listes et des liens tels que `[notre politique](https://example.com)`.
5. Renseignez les champs supplémentaires du type choisi :
   - Pour les questions de texte, de nombre, de date, d'e-mail et de téléphone, un **Texte indicatif** facultatif affiche un exemple de texte dans la case vide.
   - Pour **Choix multiple** et **Case à cocher**, ajoutez chaque option sous **Choix** : saisissez une **Valeur** (ce qui est enregistré) et un **Texte** (ce que voient les personnes), puis cliquez sur le bouton d'ajout. Cliquez sur l'icône de suppression pour retirer une option. Les options s'affichent dans l'ordre de la liste : utilisez les flèches haut et bas d'une ligne pour la déplacer, ou, dès qu'il y en a au moins deux, cliquez sur **Trier de A à Z** en haut de la liste pour les classer par ordre alphabétique de leur texte (les nombres sont triés numériquement, donc 2 vient avant 10). Le nouvel ordre est enregistré avec la question.
   - Pour **Paiement**, choisissez le **Fonds** qui reçoit l'argent et le **Montant**. Cochez **Laisser la personne choisir le montant** pour faire de ce montant une suggestion que la personne remplissant le formulaire peut modifier ; si elle saisit 0, le formulaire est soumis sans paiement.
6. Cochez **Exiger une réponse pour cette question** si le champ est obligatoire. (Les questions de paiement n'ont pas cette option.)
7. Cliquez sur **Enregistrer**.
8. Répétez pour ajouter d'autres questions.

L'onglet **Questions** répertorie chaque question avec son type et indique si elle est obligatoire. Cliquez sur le titre d'une question pour la modifier, ou cliquez sur **Supprimer** dans le formulaire de la question et confirmez pour la retirer. Utilisez les flèches **Monter** et **Descendre** d'une ligne pour changer l'ordre d'affichage des questions.

Pour ajouter une question semblable à une question existante, cliquez sur l'icône de copie (**Dupliquer la question**) sur sa ligne. La copie, avec le même type, la même description et les mêmes choix, est placée juste sous l'original avec « (copie) » après son titre, et s'ouvre en modification pour que vous puissiez changer ce dont vous avez besoin.

:::warning
Le type de champ **Paiement** nécessite que Stripe soit configuré. Si vous n'avez pas encore configuré les dons en ligne, consultez [Configuration des dons en ligne](../donations/online-giving-setup.md) avant d'ajouter des champs de paiement. Les personnes qui paient sur un formulaire sans se connecter doivent cocher la case **Je ne suis pas un robot** avant que la carte ne soit acceptée.
:::

### Afficher une question seulement lorsqu'elle s'applique {#conditional-questions}

Vous pouvez garder un formulaire court en n'affichant une question qu'après une réponse donnée, par exemple en demandant « Quelles sont les allergies ? » seulement lorsque « Votre enfant a-t-il des allergies ? » reçoit la réponse **Oui**.

1. Placez d'abord la question qui détermine la suite. Seules les questions situées plus haut dans la liste peuvent servir de condition.
2. Cliquez sur le titre de la question que vous voulez masquer jusqu'à ce qu'elle soit nécessaire (ou ajoutez-en une nouvelle).
3. Sous **Condition**, choisissez la question précédente. Les questions de type **Titre**, **Paiement** et **Téléversement de fichier** ne peuvent pas être choisies.
4. Sous **Réponse**, choisissez la réponse qui doit faire apparaître cette question. Pour les questions **Oui/Non**, **Choix multiple** et **Case à cocher**, vous pouvez choisir une réponse précise ou laisser « toute réponse ». Pour les autres types, comme une zone de texte, la question apparaît dès que quelque chose a été saisi.
5. Cliquez sur **Enregistrer**.

Les conditions peuvent s'enchaîner : une question elle-même conditionnelle peut déterminer si une question ultérieure s'affiche. Si une question est masquée, toutes les questions qui en dépendent le sont aussi.

### Collecter des fichiers {#collecting-files}

Une question **Téléversement de fichier** permet à la personne qui remplit le formulaire de joindre un seul fichier **PDF**, **JPG** ou **PNG** de 10 Mo maximum, par exemple une copie de permis de conduire ou une attestation de travail auprès d'enfants pour une demande de bénévolat. Cela ne fonctionne que si votre église a connecté son propre **Google Drive**, **Dropbox** ou **OneDrive** dans [Paramètres > Stockage des fichiers](../settings/church-settings.md#file-storage), de sorte que le type **Téléversement de fichier** apparaisse dans la liste **Type de champ** une fois le stockage connecté. Les fichiers sont enregistrés de manière privée dans ce stockage et ne sont jamais partagés publiquement. Les visiteurs non connectés peuvent aussi téléverser des fichiers, après la même vérification **Je ne suis pas un robot** que le formulaire demande déjà. Après **Soumettre**, le bouton affiche un indicateur de chargement et indique **Envoi en cours…**, et chaque question **Téléversement de fichier** affiche une barre de progression avec le pourcentage envoyé jusqu'à la fin du téléversement de son fichier.

Dans le tableau des soumissions et sur une soumission, la réponse affiche le nom du fichier sous forme de lien. Le personnel qui gère le formulaire peut cliquer dessus pour ouvrir le fichier : avec Dropbox ou OneDrive, il s'ouvre via un lien à courte durée de validité ; avec Google Drive, il s'ouvre dans Drive, donc connectez-vous avec le compte Google qui a connecté le stockage (ou un compte avec lequel le dossier **B1 Files** a été partagé). L'export CSV affiche le nom du fichier, et les questions **Téléversement de fichier** sont omises du [formulaire imprimé](#printing-a-blank-form). Les fichiers restent dans votre stockage jusqu'à la suppression de la soumission. Si votre église déconnecte ensuite son stockage, les personnes voient « Les téléversements de fichiers ne sont pas disponibles pour ce formulaire pour le moment. » lorsqu'elles soumettent un formulaire comportant une question Téléversement de fichier.

### Ajouter des titres de section {#adding-section-headings}

Choisissez le type de champ **Titre** pour découper un long formulaire en sections, comme « Coordonnées » ou « Informations médicales ». Saisissez le **Titre** du titre et, si vous le souhaitez, une **Description** avec des instructions pour cette section. Les titres n'ont pas de texte indicatif et ne peuvent pas être obligatoires.

Sur le formulaire, un titre s'affiche comme un intertitre de section avec sa description dessous, et sur le [formulaire imprimé](#printing-a-blank-form) il s'imprime comme un titre souligné d'un trait. Les titres ne collectent aucune réponse, ils sont donc omis du tableau des soumissions, du résumé et de l'export CSV.

## Gérer les membres du formulaire {#managing-form-members}

Les formulaires Autonomes disposent d'un onglet **Membres du formulaire** permettant de donner accès à ce seul formulaire.

1. Ouvrez votre formulaire et allez à l'onglet **Membres du formulaire**.
2. Dans **Ajouter une personne**, recherchez une personne et cliquez sur l'icône d'ajout à côté de son nom. Les nouveaux membres commencent en **Lecture seule**.
3. Dans la colonne **Autorisation**, cliquez sur le rôle souhaité :
   - **Administrateur** — Peut modifier le formulaire et voir toutes les soumissions.
   - **Lecture seule** — Peut voir les soumissions mais ne peut pas modifier le formulaire.
4. Activez **Notification par e-mail** pour toute personne qui doit recevoir un e-mail à chaque soumission du formulaire.

Pour retirer quelqu'un du formulaire, cliquez sur **Retirer** sur sa ligne et confirmez. Pour comprendre comment les membres du formulaire se comparent aux autorisations générales **Administrateur de formulaires** et **Modifier les formulaires** de l'église, et ce que chacun peut voir, lisez [Accès et autorisations des formulaires](./form-access.md).

## Lier un formulaire à un groupe {#linking-a-form-to-a-group}

Vous pouvez lier n'importe quel formulaire Autonome à un groupe -- par exemple, un formulaire de demande de prière pour un petit groupe, ou une autorisation médicale pour un voyage de jeunes :

1. Ouvrez le formulaire et cliquez sur **Modifier le formulaire** (ou cliquez sur **Modifier** à côté du formulaire dans la liste des Formulaires).
2. Sous **Groupe lié**, sélectionnez le groupe, ou laissez-le sur **Aucun**.
3. Cliquez sur **Enregistrer**.

Une fois un formulaire lié :

- **Les membres du groupe** voient le formulaire dans une section **Formulaires** sur la page du groupe dans B1.church tant que le formulaire est ouvert, avec un bouton **Remplir** qui l'ouvre (voir [Détails du groupe](../../b1-church/groups/group-details.md#linked-forms)).
- **Les responsables de groupe** voient aussi les formulaires fermés, et peuvent lire les réponses de chaque soumission et les imprimer (une soumission ou **Tout imprimer**). Les responsables peuvent seulement consulter les réponses -- ils ne peuvent pas modifier le formulaire, sauf s'ils sont aussi [membres du formulaire](#managing-form-members).
- **Dans B1 Admin**, la page du groupe affiche une section **Formulaires liés** listant chaque formulaire lié comme **Ouvert** ou **Fermé**. Elle apparaît pour les responsables du groupe et pour les personnes pouvant administrer les formulaires. Consultez [Membres du groupe](../groups/group-members.md#linked-forms).

Un formulaire est fermé lorsqu'il est en dehors de sa période de disponibilité. Les formulaires archivés ne sont pas affichés sur la page du groupe.

### Ajouter automatiquement les personnes qui soumettent au groupe {#automatically-adding-submitters-to-a-group}

Lier un formulaire à un groupe n'y ajoute personne à lui seul. Pour ajouter chaque personne ayant soumis le formulaire à la liste du groupe lié, cochez aussi **Créer une fiche de personne à partir des soumissions** dans les paramètres du formulaire et cliquez sur **Enregistrer**.

Chaque fois qu'une personne soumet le formulaire, la personne correspondante ou nouvellement créée est ajoutée au groupe (les membres déjà présents sont ignorés). C'est utile, par exemple, pour un formulaire d'inscription à un camp qui doit construire automatiquement la liste du groupe du camp.

### Envoyer un e-mail de suivi {#sending-a-follow-up-email}

Avec **Créer une fiche de personne à partir des soumissions** coché, vous pouvez aussi envoyer un e-mail à chaque personne qui soumet le formulaire. Renseignez **Objet de l'e-mail de suivi** et **Corps de l'e-mail de suivi** dans les paramètres du formulaire. Vous pouvez utiliser les jetons `{firstName}` et `{churchName}` dans les deux. L'e-mail n'est envoyé que lorsque les deux champs sont renseignés.

Ajoutez le jeton `{answers}` au corps pour y inclure une copie de ce que la personne a soumis : un tableau avec chaque question et sa réponse. Les questions Oui/Non affichent **Oui** ou **Non**, les réponses à choix multiple et case à cocher affichent le texte du choix tel que vu par les personnes, et les titres ainsi que les questions laissées vides sont ignorés. `{answers}` ne fonctionne que dans le corps ; dans l'objet, il est omis.

:::info
Les e-mails de suivi ne sont envoyés qu'une fois que votre église a été approuvée pour envoyer des e-mails de groupe, et ils comptent dans la limite quotidienne d'e-mails de votre église. Consultez [Activer les e-mails de groupe pour votre église](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Dupliquer un formulaire {#duplicating-a-form}

Pour réutiliser un formulaire comme point de départ d'un nouveau, cliquez sur **Dupliquer** à côté du formulaire dans la liste des Formulaires et confirmez. Un message **Formulaire dupliqué** apparaît, et B1 crée une copie exacte du formulaire -- y compris toutes les questions -- que vous pouvez ensuite renommer et modifier indépendamment.

:::tip
La duplication est pratique pour les événements récurrents dont les questions d'inscription restent les mêmes d'une année à l'autre. Dupliquez le formulaire de l'année précédente, mettez à jour le nom et les dates, et vous êtes prêt.
:::

## Configurer les propriétés du formulaire {#configuring-form-properties}

Vous pouvez modifier le nom et les paramètres de votre formulaire à tout moment : ouvrez le formulaire et cliquez sur **Modifier le formulaire** à gauche de la page, ou cliquez sur **Modifier** à côté du formulaire dans la liste des Formulaires. Le côté gauche de la page du formulaire indique son type (**Personnes** ou **Autonome**) et, pour les formulaires Autonomes, s'il est **Public** ou **Restreint** ainsi que son **URL publique** unique que vous pouvez partager avec quiconque.

Les paramètres **Modifier le formulaire** sont :

- **Nom du formulaire** -- Le nom affiché dans B1 Admin et en haut du formulaire.
- **Description** *(Autonome)* -- Texte affiché au-dessus des questions sur la page publique du formulaire, utile pour expliquer à quoi sert le formulaire avant que les personnes ne commencent à le remplir. Il prend en charge le Markdown, vous pouvez donc utiliser `**gras**`, `*italique*`, des listes et des liens. La mise en forme s'affiche sur la page publique du formulaire, sur la page du formulaire dans B1 Admin, et sur le formulaire imprimé. Un texte brut avec des sauts de ligne s'affiche comme auparavant.
- **Photo d'en-tête** *(Autonome)* -- Consultez [Ajouter une photo d'en-tête](#adding-a-header-photo).
- **Accès au formulaire** *(Autonome)* -- **Public** permet à toute personne disposant du lien de remplir le formulaire ; **Restreint** exige que les personnes se connectent au site de votre église avant de pouvoir l'ouvrir. Consultez [Qui peut remplir un formulaire](./form-access.md#who-can-fill-in-a-form).
- **Définir une période de disponibilité du formulaire** *(Autonome)* -- Choisissez **Oui** et définissez une **Date de début de disponibilité** et une **Date de fin de disponibilité** pour n'accepter les soumissions qu'entre ces dates (la date de fin est incluse). En dehors de ces dates, le formulaire est fermé, bien que les personnes qui gèrent le formulaire puissent toujours le soumettre.
- **Message de remerciement** -- Ce que voient les personnes après avoir soumis (voir ci-dessous).
- **Mode d'affichage** -- **Standard** affiche toutes les questions sur une seule page ; **Conversationnel (une question à la fois)** passe les questions une par une.
- **Créer une fiche de personne à partir des soumissions** *(Autonome)*, **Groupe lié** et les champs de l'e-mail de suivi -- Consultez [Lier un formulaire à un groupe](#linking-a-form-to-a-group) et [Envoyer un e-mail de suivi](#sending-a-follow-up-email).

Cliquez sur **Enregistrer** pour conserver vos modifications. Pour supprimer définitivement un formulaire, cliquez sur **Supprimer** dans les paramètres du formulaire et confirmez ; pour le conserver tout en le masquant de la liste, [archivez-le](./index.md#what-you-can-do) à la place.

### Ajouter une photo d'en-tête {#adding-a-header-photo}

Les formulaires Autonomes peuvent afficher une **Photo d'en-tête** en haut du formulaire. Dans les détails du formulaire, cliquez sur la zone photo ou sur **Ajouter une photo**, puis choisissez ou téléversez une image (elle est recadrée au format 16:9). Cliquez sur **Enregistrer**. La photo apparaît sous le nom du formulaire, au-dessus de la description, sur la page de l'URL publique du formulaire et partout où le formulaire est intégré avec l'élément **Formulaire** du site web. Utilisez **Changer la photo** pour la remplacer ou **Supprimer** pour la retirer.

Utilisez le champ **Message de remerciement** pour définir ce que voient les personnes après avoir soumis le formulaire, y compris sur la page de l'URL publique du formulaire. Si vous le laissez vide, elles voient « Merci d'avoir soumis le formulaire ! ». Pour savoir ce que voient les membres lorsqu'ils ouvrent un formulaire Public ou Restreint, et où apparaissent leurs soumissions passées, consultez [Remplir des formulaires](../../b1-church/getting-started/filling-out-forms.md) et [Mes formulaires](../../b1-church/getting-started/my-forms.md).

:::tip
Les formulaires Autonomes sont parfaits pour les inscriptions aux événements. Partagez l'URL publique par e-mail, sur les réseaux sociaux, ou intégrez directement le formulaire sur le site web de votre église.
:::

:::info
Pour intégrer un formulaire sur votre site web B1, ouvrez l'éditeur de votre site, ajoutez une nouvelle section et sélectionnez l'élément **Formulaire**. Choisissez ensuite le formulaire à afficher. Consultez [Gérer les pages](../website/managing-pages.md) pour plus de détails sur la modification de votre site web.
:::
