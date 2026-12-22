---
title: "Référence des éléments"
description: "Chaque élément de l'éditeur de pages de B1 Admin avec chacun de ses réglages : disposition, texte, médias, données de l'église, dons, formulaires, calendriers et intégrations avancées."
---

# Référence des éléments

<div class="article-intro">

Les éléments sont les blocs de construction que vous déposez dans une section de l'[éditeur de pages](./page-editor.md). Cette page liste chaque élément du panneau **Ajouter des éléments** et chaque réglage de son groupe **Contenu**, afin que vous sachiez ce que fait chaque champ avant de le remplir. Les groupes **Style** et **Animation** sont identiques pour la plupart des éléments et sont décrits une seule fois à la fin.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier le contenu** (content.edit) pour ouvrir l'éditeur
- Lisez d'abord [Utiliser l'éditeur de pages](./page-editor.md) pour apprendre à ajouter, sélectionner, déplacer et mettre en forme les éléments
- Téléversez les photos et documents que vous prévoyez utiliser dans [Fichiers](./files.md) ; les boutons **Sélectionner une photo** ci-dessous ouvrent la même galerie. Son onglet **Banque de photos** vous permet aussi de rechercher des photos Pexels gratuites et, sous **Modèles de site · images générées par IA**, les douze images générées par IA qu'utilisent les [modèles de site](./site-templates.md) (taper un terme de recherche les filtre aussi). Choisir une photo recherchée ou de modèle ouvre l'outil de recadrage pour que vous la cadriez d'abord.

</div>

## Fonctionnement des réglages d'un élément {#how-element-settings-work}

Cliquez sur un élément pour le sélectionner : une barre d'outils flottante apparaît au-dessus de lui et ses réglages s'ouvrent dans le panneau de droite (un double-clic ouvre aussi les réglages). Le panneau comporte :

- **Visibilité** : les commutateurs en haut -- **Masquer sur ordinateur** et **Masquer sur mobile** -- qui masquent l'élément sur cette taille d'écran seulement.
- **Contenu** -- les champs propres à l'élément, listés ci-dessous pour chacun.
- **Style** -- les ajustements d'espacement, de taille, de bordure, de couleur et de police propres à l'élément (voir le [groupe Style](#style-group)).
- **Animation** -- un effet joué lorsque l'élément arrive dans la vue lors du défilement (voir le [groupe Animation](#animation-group)).
- **Avancé** -- une zone **Classe CSS** (voir le [groupe Avancé](#advanced-group)).

Cliquez sur **Enregistrer** au bas du panneau pour conserver vos modifications, ou sur **Annuler** pour les abandonner. **Supprimer** retire l'élément ; le lien **Dupliquer** dans l'en-tête du panneau en crée une copie juste après. Si vous cliquez sur un autre élément pendant que le panneau contient des modifications non enregistrées, l'éditeur demande **Abandonner les modifications ?** -- choisissez **Continuer la modification** ou **Abandonner**.

Les champs marqués « texte enrichi » ouvrent une barre de mise en forme pour les titres, le gras et l'italique, les listes, les liens et l'alignement. Tout ce que vous saisissez là est enregistré en HTML.

:::info
Le panneau **Ajouter des éléments** classe les éléments dans des onglets : **Courants** (éléments de disposition et de contenu), **Médias**, **Église** (éléments qui tirent leurs données du reste de B1) et **Avancé**. **Tous** affiche tout, et un onglet **Blocs** apparaît dès que vous avez au moins un [bloc réutilisable](./blocks.md). Les titres ci-dessous suivent ces onglets.
:::

## Courants : éléments de disposition {#common-layout-elements}

### Rangée {#row}

Divise une section en colonnes côte à côte. Déposez d'autres éléments dans chaque colonne.

- **Options courantes** -- **Moitiés** (deux colonnes égales), **Tiers**, **Quarts**, **Cinquièmes** (cinq colonnes égales) ou **Personnalisé**.
- **Personnalisé** -- un tableau avec une ligne par colonne. La **Largeur** de chaque colonne s'exprime en douzièmes de la page (de **1 - 1/12e** à **12 - Pleine**). Cliquez sur **Ajouter une colonne** ou **Retirer** pour changer le nombre de colonnes. Les largeurs doivent totaliser 12 ; le tableau affiche **Total : 12/12** en vert lorsque c'est le cas, et la rangée ne peut être enregistrée qu'à ce moment-là.
- **Rendre toutes les colonnes de même largeur** -- affiché avec **Personnalisé**. Cochez-la pour que toutes les colonnes aient la même largeur sur ordinateur, quelles que soient les largeurs choisies. C'est pratique pour cinq ou sept colonnes, que les douzièmes ne permettent pas de répartir uniformément.
- **Aperçu** -- une barre colorée qui montre la largeur résultante des colonnes.
- **Afficher les tailles mobiles** -- ouvre le tableau **Personnaliser la disposition mobile**, avec une **Largeur mobile** pour chaque colonne (**12 - pleine** par défaut, de sorte que les colonnes s'empilent sur les téléphones). Les largeurs mobiles n'ont pas à totaliser 12 ; par exemple, deux colonnes réglées à 6 se placent côte à côte sur un téléphone.
- **Afficher l'ordre mobile** -- ouvre le tableau **Personnaliser l'ordre mobile**, où vous attribuez à chaque colonne sa position **Ordre mobile**, afin que, par exemple, une colonne de photo s'affiche au-dessus de son texte sur les téléphones, même si elle se trouve à droite sur ordinateur.

Changer le nombre de colonnes ajoute ou retire des colonnes sur la page ; le contenu d'une colonne retirée est supprimé.

### Boîte {#box}

Un conteneur stylisé qui regroupe d'autres éléments. Déposez des éléments dans la boîte.

- **Coins arrondis** -- arrondit les coins de la boîte.
- **Translucide** -- rend l'arrière-plan de la boîte partiellement transparent pour que la section située derrière reste visible.
- Dans le groupe **Style**, une boîte dispose aussi du même sélecteur **Couleurs actuelles** qu'une section : un onglet **Suggérées** avec les paires de la palette, et un onglet **Personnalisé** avec le **Type d'arrière-plan** (**Couleur**, **Image** ou **Vidéo Youtube**), la **Couleur des titres**, la **Couleur du texte** et la **Couleur des liens**. Avec un arrière-plan image, vous pouvez aussi cliquer sur l'image pour définir son **Point focal**, puis régler une **Opacité de l'arrière-plan** et une **Couleur de superposition**. Voir [Styles de section](./page-editor.md#section-styles) pour l'effet de chacun de ces réglages.

### Carrousel {#carousel}

Fait défiler une série de diapositives pleine largeur. Chaque diapositive est un conteneur : utilisez les points sous le carrousel dans l'éditeur pour passer à une diapositive, puis déposez-y des éléments.

- **Hauteur (px)** -- la hauteur du carrousel (250 par défaut).
- **Diapositives** -- le nombre de diapositives. Augmenter ce nombre ajoute des diapositives vides ; le diminuer supprime les dernières diapositives et leur contenu.
- **Animation** -- **Fondu** ou **Glissement** entre les diapositives.
- **Lecture automatique** -- fait avancer le carrousel automatiquement. Lorsqu'elle est activée, réglez l'**Intervalle entre les diapositives (secondes)** (4 par défaut).

### Espace blanc {#white-space}

Un espaceur vide.

- **Hauteur (px)** -- la hauteur de l'espace (25 par défaut).

## Courants : éléments de contenu {#common-content-elements}

### Texte {#text}

Un bloc de texte mis en forme.

- **Alignement du texte** -- **Gauche**, **Centre** ou **Droite**.
- L'éditeur de texte enrichi pour le contenu lui-même. Utilisez ici les styles de titre pour les titres de votre page ; le [vérificateur d'accessibilité](./accessibility-checker.md) examine ces titres lorsqu'il vérifie l'ordre des titres.

### Texte avec photo {#text-with-photo}

Du texte à côté (ou au-dessus, ou en dessous) d'une image.

- **Sélectionner une photo** -- choisissez une image dans votre galerie ou téléversez-en une.
- **Étiquette de la photo** -- le texte alternatif de l'image, lu par les lecteurs d'écran et affiché si l'image ne peut pas se charger. Exigé par le vérificateur d'accessibilité dès qu'une photo est définie.
- **Position de la photo** -- **Gauche**, **Droite**, **Haut** ou **Bas** du texte.
- **Alignement du texte** -- **Gauche**, **Centre** ou **Droite**.
- L'éditeur de texte enrichi pour le texte.

### Carte {#card}

Une carte titrée avec une image, du texte et un lien facultatif.

- **Sélectionner une photo** et **Étiquette de la photo** -- l'image de la carte et son texte alternatif.
- **URL du lien (facultatif)** -- la destination vers laquelle la photo et le titre mènent. Le vérificateur d'accessibilité signale une carte qui a un lien mais pas de titre ni de texte.
- **Alignement du titre** -- alignement du titre (centré par défaut).
- **Titre** -- le titre de la carte.
- **Alignement du texte** et l'éditeur de texte enrichi pour le corps de la carte.

### Extensible {#expandable}

Une question qui se déploie pour afficher sa réponse, pour du contenu de type FAQ. Ajoutez un élément Extensible par question.

- **Type de titre** -- **Titre** affiche le titre comme un petit titre avec une flèche ; **Lien** l'affiche comme un lien centré.
- **Titre** -- la question ou l'intitulé sur lequel les visiteurs cliquent.
- L'éditeur de texte enrichi pour la réponse.
- **Couleur de l'icône** -- la couleur de la flèche d'ouverture.

### Élément d'icône {#icon-feature}

Une icône avec un court titre et une description, pour mettre en valeur un ministère ou une fonctionnalité.

- **Choisir une icône** -- ouvre le sélecteur d'icônes.
- **Titre** -- le gros titre.
- L'éditeur de texte enrichi pour la description.
- **Couleur de l'icône**.
- **Taille de l'icône** -- **Petite**, **Moyenne** ou **Grande**.
- **Alignement du texte**.

### Témoignage {#testimonial}

Une ou plusieurs citations avec leur attribution.

- **Mode d'affichage** -- **Tout afficher** liste chaque citation ; **Alterner** montre une citation à la fois et passe à la suivante en fondu toutes les quelques secondes (il reste immobile pour les visiteurs qui ont demandé à leur appareil de réduire les animations).
- **Citations** -- cliquez sur **Ajouter une citation** pour chacune, puis remplissez **Sélectionner une photo** (facultatif), **Citation**, **Auteur** et **Rôle** (par exemple « Membre depuis 2015 »). Utilisez l'icône de corbeille pour retirer une citation.

### Icônes de réseaux sociaux {#social-icons}

Des icônes liées aux profils de réseaux sociaux de votre église. Seuls les réseaux que vous remplissez sont affichés.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Balado** -- un lien pour chacun. Pour **WhatsApp**, utilisez un lien `https://wa.me/` avec votre numéro ou un lien d'invitation à un groupe.
- **Style de l'icône** -- **Plein** (cercle coloré avec une icône blanche) ou **Contour** (cercle bordé).
- **Taille** -- **Petite**, **Moyenne** ou **Grande**.
- **Alignement** -- **Gauche**, **Centre** ou **Droite**.
- **Couleur** -- la couleur du cercle (plein) ou de l'icône et de la bordure (contour).

### Compte à rebours {#countdown}

Un minuteur qui décompte jusqu'à une date ou jusqu'à votre prochain culte hebdomadaire.

- **Mode** -- **Culte hebdomadaire** décompte jusqu'à la prochaine occurrence d'un **Jour de la semaine** et d'une **Heure** (dimanche 10 h par défaut) dans le fuseau horaire local du visiteur, puis recommence pour la semaine suivante environ une heure après le début du culte. **Date précise** décompte jusqu'à une **Date cible** et une heure.
- **Titre** -- un titre facultatif au-dessus du minuteur.
- **Texte de fin** -- affiché lorsque l'heure arrive (« Début maintenant ! » par défaut).
- **Afficher les jours** et **Afficher les heures** -- décochez pour masquer ces cases et ne compter que dans les unités plus petites.

### Statistiques {#stats}

Une rangée de grands chiffres accompagnés d'étiquettes.

- **Colonnes** -- 2, 3 ou 4 par rangée.
- **Statistiques** -- cliquez sur **Ajouter une statistique** pour chaque chiffre, puis remplissez le **Préfixe** (par exemple `$`), la **Valeur**, le **Suffixe** (par exemple `+` ou `%`) et l'**Étiquette** (par exemple « Membres »).

### Tableau {#table}

Des lignes et des colonnes de données simples.

- **Lignes** et **Colonnes** -- la taille de la grille. Saisissez un nombre puis appuyez sur Entrée ou cliquez ailleurs pour la redimensionner ; les nouvelles cellules commencent vides, et les cellules retirées sont supprimées.
- **La première ligne est un en-tête** -- **Oui** met en forme la première ligne comme des en-têtes de colonne.
- **Mise en forme du texte** -- **Oui** vous permet de mettre en forme les cellules (gras, liens, listes). Cliquez sur une cellule pour ouvrir son éditeur et sur **Terminé** pour le fermer. **Non** donne des zones de texte simples.
- **Taille** -- hauteur de ligne **Moyenne** ou **Petite**.
- La grille de cellules sous les réglages est l'endroit où vous saisissez le contenu.

### Bouton lien {#button-link}

Un bouton d'appel à l'action.

- **Texte** -- l'étiquette du bouton. Le vérificateur d'accessibilité signale un bouton qui a une URL mais pas de texte.
- **URL** -- la destination (un chemin de page comme `/visit` ou une adresse complète).
- **Variante** -- **Plein** (plein), **Contour** ou **Texte seul** (sans fond ni bordure).
- **Couleur** -- **Principale**, **Secondaire**, **Erreur**, **Avertissement**, **Info** ou **Succès**, tirées des [couleurs sémantiques de votre palette](./appearance.md#color-palette).
- **Forme** -- **Par défaut du thème**, **Carrée**, **Arrondie** ou **Pilule**.
- **Alignement** -- **Par défaut**, **Gauche**, **Centre** ou **Droite** dans la colonne.
- **Choisir une icône** -- ajoute une icône à côté du libellé, choisie dans le sélecteur d'icônes ; **Aucune icône** la retire.
- **Ouvrir dans un nouvel onglet**.
- **Pleine largeur** -- étire le bouton sur toute sa colonne.
- **Deuxième bouton (facultatif)** -- un **Texte** et une **URL** pour un deuxième bouton affiché à côté du premier, avec la même couleur et la même forme. Dès que vous remplissez l'un des deux champs, vous pouvez aussi choisir sa propre **Variante** (**Contour** par défaut), **Choisir une icône** et **Ouvrir dans un nouvel onglet**. Laissez les deux champs vides pour un seul bouton.

## Médias {#media}

### Image {#image}

Une seule image, facultativement liée.

- **Sélectionner une photo** -- choisissez dans votre galerie ou téléversez.
- **Étiquette de la photo** -- le texte alternatif. Exigé par le vérificateur d'accessibilité.
- **URL du lien (facultatif)** -- fait de l'image un lien.
- **Ouvrir le lien dans un nouvel onglet**.
- **Ne pas redimensionner l'image** -- affiche l'image à sa taille naturelle au lieu de la mettre à l'échelle de la colonne.
- **Activer la visionneuse** -- cliquer sur l'image l'ouvre en plein écran. Cette option est désactivée automatiquement tant qu'une **URL du lien** est définie.
- **Alignement de l'image** -- **Gauche**, **Centre** ou **Droite**.

### Vidéo {#video}

Un lecteur vidéo intégré.

- **Type** -- **YouTube** ou **Vimeo**.
- **ID** -- uniquement l'identifiant de la vidéo, pas l'adresse complète. Pour YouTube, c'est la partie qui suit `watch?v=` (par exemple `dQw4w9WgXcQ`) ; pour Vimeo, c'est le nombre qui suit `vimeo.com/`.

### Galerie {#gallery}

Une grille de photos.

- **Disposition** -- **Grille** (les photos gardent leur forme), **Maçonnerie** (une disposition en colonnes décalées), **Carré** (chaque photo recadrée en carré) ou **Large** (chaque photo recadrée en rectangle large).
- **Colonnes** -- 2, 3 ou 4.
- **Espacement** -- des intervalles **Petit**, **Moyen** ou **Grand**.
- **Photos** -- cliquez sur **Ajouter une photo**, puis sur **Sélectionner une image** (ou collez une **URL de l'image**), et remplissez le **Texte alternatif** et une **Légende** facultative. Le vérificateur d'accessibilité signale les photos de galerie sans texte alternatif. Utilisez l'icône de corbeille pour retirer une photo.

### Emplacement {#location}

Une carte centrée sur une adresse.

- **Adresse** -- le lieu à géocoder et sur lequel centrer la carte (par exemple `Hôtel de ville, New York, NY`).
- **Étiquette** -- un libellé de repère, comme le nom de votre église ; le repère n'apparaît que si ce champ est rempli.
- **Niveau de zoom** -- un curseur de 8 (ville) à 20 (bâtiment) ; le curseur démarre à 15.

## Église {#church}

### Logo {#logo}

Le logo de votre église, tiré d'[Apparence](./appearance.md#logo-and-branding). Il n'y a rien à téléverser ici.

- **URL du lien (facultatif)** -- la destination du logo, comme `/`.

### Prédications {#sermons}

Votre bibliothèque de prédications.

- **Disposition** -- **Parcourir (listes de lecture)** est le navigateur interactif complet (liste de lecture, puis prédication, puis vidéo). **Grille** et **Liste** affichent un ensemble plat de prédications, et **Dernière mise en avant** affiche une grande carte pour votre prédication la plus récente.
- Pour **Grille**, **Liste** et **Dernière mise en avant** : **Liste de lecture** limite les prédications à une [liste de lecture](../sermons/playlists.md) (**Toutes les listes de lecture** par défaut) ; **Nombre de prédications** (grille et liste seulement, 6 par défaut) ; **Afficher les titres** et **Afficher les dates**.

### Balado {#podcast}

Des épisodes tirés d'un flux de balado, chacun avec un lecteur audio, un lien **Télécharger** et un bouton **Partager** qui envoie la page de l'épisode (ou son fichier audio lorsque le flux ne comporte pas de lien vers une page).

- **URL du flux RSS du balado** -- l'adresse du flux fournie par Apple Podcasts, Spotify for Creators, Buzzsprout ou un service semblable. Rien ne s'affiche tant que ce champ n'est pas rempli.
- **Épisodes à afficher** -- 10 par défaut.
- **Afficher les dates** et **Afficher les descriptions**.

Cet élément sert à mettre en avant n'importe quel balado sur votre site. Pour publier vos propres prédications sous forme de balado, voir [Gérer les prédications](../sermons/managing-sermons.md#your-podcast-feed).

### Diffusion {#stream}

Le lecteur de votre [diffusion en direct](../sermons/live-streaming.md).

- **Mode** -- **Vidéo seulement**, ou **Vidéo et interaction** pour inclure le clavardage à côté de la vidéo.
- **Contenu hors ligne** -- ce qu'il faut afficher lorsque vous n'êtes pas en direct : **Prochain horaire de culte** (un compte à rebours jusqu'au prochain culte), **Masquer** (rien) ou **Bloc** (un [bloc réutilisable](./blocks.md) que vous choisissez dans la liste **Bloc** qui apparaît).

### Don {#donation}

Un formulaire de don complet sur la page. Exige que les [dons en ligne](../donations/online-giving-setup.md) soient configurés.

- **Options de don** -- **Autoriser les dons uniques (ponctuels)** et **Autoriser les dons récurrents**. Décochez l'une pour n'offrir que l'autre.
- **Options de fonds** -- **Afficher le sélecteur de fonds aux donateurs** ; **Limiter à certains fonds** (choisissez les [fonds](../donations/funds.md) que les donateurs peuvent sélectionner ; laissez vide pour tout autoriser) ; **Fonds par défaut** (présélectionné au chargement de la page). Masquez le sélecteur de fonds et définissez un fonds par défaut pour envoyer chaque don de cette page vers un seul fonds.

### Lien de don {#donate-link}

Des boutons qui ouvrent votre page de dons avec un montant et un fonds déjà choisis.

- **URL** -- la page qui contient votre élément **Don**, généralement `/donate`.
- **Texte** -- le titre au-dessus des boutons (« DONNER MAINTENANT » par défaut).
- **Fonds** -- le fonds auquel chaque bouton donne.
- **Montants de don** -- saisissez un **Montant** et cliquez sur **Ajouter** pour chaque montant suggéré, jusqu'à cinq. Cliquez sur le x d'une puce pour la retirer.

### Formulaire {#form}

Intègre l'un de vos [formulaires](../forms/creating-forms.md).

- **Sélectionner** -- le formulaire à afficher. Seuls les formulaires autonomes apparaissent (les formulaires rattachés à des personnes ou à des groupes sont exclus). Si vous n'en avez encore aucun, le panneau renvoie à **Créer un nouveau formulaire**. Si le formulaire a une [photo d'en-tête](../forms/creating-forms.md#adding-a-header-photo), elle s'affiche au-dessus des questions.

### Calendrier {#calendar}

Des événements provenant d'un calendrier de groupe ou d'un calendrier organisé. Voir [Utiliser l'élément Calendrier](./page-editor.md#using-the-calendar-element) pour le guide complet.

- **Sélectionner** -- **Calendrier de groupe** ou **Calendrier organisé**, puis **Sélectionner le calendrier**.
- **Affichage** -- **Calendrier mensuel** ou **Événements à venir**.
- Pour **Événements à venir** : **Disposition** (**Grille** ou **Défilement (automatique)**), **Nombre d'événements** (12 par défaut) et, pour un calendrier organisé, **Badge de groupe** (**Masqué** ou **Afficher le groupe sur chaque événement**).
- **Seulement les événements étiquetés** -- n'affiche que les événements portant cette étiquette ; laissez vide pour afficher tous les événements.

### Liste des groupes {#group-list}

Des tuiles pour vos groupes publics.

- **Étiquette** -- n'affiche que les groupes portant cette étiquette (par exemple `Petits groupes`) ; laissez vide pour tous les groupes publics.
- **Disposition** -- **Grille** ou **Défilement (automatique)** (voir [Dispositions défilantes](./page-editor.md#scrolling-layouts)).

### Répertoire des groupes {#groups-browser}

Un répertoire de vos groupes avec recherche et filtres.

- **Titre (facultatif)** -- affiché au-dessus de la rangée de filtres, par exemple « Trouver un groupe ».
- **Pré-filtre de catégorie (facultatif)** -- limite le répertoire à une seule catégorie ; cela masque aussi la liste déroulante des catégories.
- **Pré-filtre d'étiquette (facultatif)** -- le limite aux groupes portant une étiquette (**Toute étiquette** par défaut).
- **Afficher la zone de recherche** et **Afficher la liste déroulante des catégories** -- **Oui** ou **Non**.
- **Disposition** -- **Grille** ou **Défilement (automatique)**.

### Progression de campagne {#campaign-progress}

Une barre de progression en direct pour un objectif de dons.

- **Fonds** -- le fonds dont les dons comptent pour l'objectif.
- **Montant de l'objectif** -- la cible. Le pourcentage n'apparaît que lorsqu'un objectif est défini.
- **Titre** -- titre facultatif.
- **Date de début** et **Date de fin** -- ne comptent que les dons à l'intérieur de cette période ; laissez vide pour tout compter.
- **Afficher les montants** -- décochez pour n'afficher que le pourcentage, sans les montants recueillis et l'objectif.
- **URL de don** -- ajoute un bouton **Donner** sous la barre qui ouvre cette adresse.

### Grille du personnel {#staff-grid}

Des cartes avec photos pour les membres d'un groupe.

- **Groupe** -- le groupe à afficher. Son réglage **Afficher la liste des membres sur le site web** doit être **Oui** (voir [Configurer les paramètres du groupe](../groups/creating-groups.md#configuring-group-settings)) ; sinon, rien ne s'affiche.
- **Colonnes** -- 2, 3 ou 4.
- **Afficher les rôles** -- affiche la pastille du rôle de chaque responsable.

### Horaires de service {#service-times}

L'horaire des services de vos campus, tiré de votre configuration des présences.

- **Titre** -- le titre (« Horaires des cultes » par défaut).
- **Afficher le campus** -- décochez pour masquer les noms de campus, par exemple pour une église à campus unique.

## Avancé {#advanced}

### HTML {#html}

Votre propre balisage, pour des widgets et intégrations tiers.

- **Contenu HTML** -- le balisage à afficher. Toute balise `<script>` ici s'exécute sur le site en ligne.
- **JavaScript (sans la balise script)** -- du code de script qui s'exécute au chargement de la page. Voir [Utiliser l'élément HTML](./page-editor.md#using-the-html-element) pour l'avertissement qui apparaît si vous collez une adresse web seule ici.

### Page intégrée {#embedded-page}

Une autre page web affichée dans un cadre.

- **Source** -- l'adresse complète de la page.
- **Hauteur (px)** -- la hauteur du cadre (1000 par défaut).

## Blocs {#blocks}

Un élément **Bloc** est un [bloc réutilisable](./blocks.md) placé sur une page. Son seul réglage est **Bloc**, le bloc à afficher. Modifiez le bloc lui-même depuis **Site web > Blocs** pour changer ce qui apparaît partout où il est utilisé.

## Groupe Style {#style-group}

Le groupe **Style** vous permet de modifier l'apparence d'un seul élément sans toucher au reste du site. Les styles sont listés sous trois plateformes -- **Tous**, **Ordinateur seulement** et **Mobile seulement** -- et vous cliquez sur **Ajouter un style** sous la plateforme voulue. Chaque style est une **Propriété** et une valeur ; cliquez sur un style existant pour le modifier, et utilisez **Supprimer** dans le formulaire de style pour le retirer.

Les propriétés proposées dépendent de l'élément. La liste complète est :

| Propriété | Valeur |
|---|---|
| **Couleur de bordure**, **Couleur d'arrière-plan**, **Couleur** | Une couleur du sélecteur |
| **Rayon de bordure**, **Épaisseur de bordure** | Pixels |
| **Style de bordure** | aucun, plein, pointillé, tireté, double, rainuré, en crête, incrusté, en relief |
| **Famille de police** | Un nom de police, comme `Roboto` |
| **Taille de police**, **Hauteur de ligne** | Pixels |
| **Style de police** | normal ou italique |
| **Hauteur**, **Largeur**, **Largeur minimale**, **Hauteur minimale**, **Largeur maximale**, **Hauteur maximale** | Pixels |
| **Marge**, **Marge haut**, **Marge droite**, **Marge bas**, **Marge gauche** | Pixels d'espace à l'extérieur de l'élément |
| **Rembourrage**, **Rembourrage haut**, **Rembourrage droite**, **Rembourrage bas**, **Rembourrage gauche** | Pixels d'espace à l'intérieur de l'élément |
| **Ombre du texte** | **Décalage X - px**, **Décalage Y - px**, **Rayon de flou - px**, et une couleur (réglez le flou à 0 pour retirer l'ombre) |

Les éléments de type texte (Texte, Élément d'icône, Icônes de réseaux sociaux) n'offrent que la police, la couleur, l'espacement et l'ombre du texte ; les éléments de disposition et de médias proposent aussi des options de taille et de bordure. **Lien de don** n'offre que des styles de bordure.

:::tip
Vous pouvez aussi faire glisser les marges et les rembourrages d'un élément directement sur la page. Sélectionnez l'élément et faites glisser les poignées bleues (marge) ou orange (rembourrage) sur ses bords ; la valeur s'aligne sur les paliers d'espacement (xs, sm, md, lg, xl, xxl) et une info-bulle affiche le palier et ses pixels. Pour les modifications à l'échelle du site, utilisez [Apparence](./appearance.md) plutôt que de mettre en forme les éléments un par un.
:::

## Groupe Animation {#animation-group}

- **Animation à l'apparition** -- **Aucune**, **Glisser vers la gauche**, **Glisser vers la droite**, **Glisser vers le haut**, **Glisser vers le bas**, **Apparition en fondu**, **Agrandir**, **Rétrécir**, **Pulsation**, **Coloriser** ou **Mise au point**. L'effet se joue lorsque l'élément arrive dans la vue lors du défilement.
- **Vitesse d'apparition** -- **Lente**, **Normale** ou **Rapide**.

Cliquez sur **Mettre à jour** dans le formulaire d'animation pour l'appliquer, puis **Enregistrer** l'élément.

## Groupe Avancé {#advanced-group}

Chaque élément possède un groupe **Avancé** avec un seul champ, **Classe CSS** : des noms de classes séparés par des espaces, ajoutés à l'élément sur votre site. Écrivez les règles correspondantes dans **CSS personnalisé** sous [Apparence](./appearance.md#custom-css-and-javascript) pour styliser cet élément, ou plusieurs éléments qui partagent une classe, d'une façon que le groupe **Style** n'offre pas. Les sections ont le même champ **Classe CSS** (voir [Styles de section](./page-editor.md#section-styles)).

## Articles connexes {#related-articles}

- [Utiliser l'éditeur de pages](./page-editor.md) -- Ajouter, déplacer et mettre en forme les sections et les éléments
- [Blocs réutilisables](./blocks.md) -- Créer un contenu une fois et le placer sur plusieurs pages
- [Vérificateur d'accessibilité](./accessibility-checker.md) -- Ce que l'éditeur vérifie avant la publication
- [Fichiers](./files.md) -- Téléverser les photos et documents qu'utilisent vos éléments
