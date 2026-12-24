---
title: "Chansons"
description: "Gérez votre bibliothèque de chansons de louange dans B1 Admin : recherchez et ajoutez des chansons, joignez les paroles ChordPro et les arrangements, téléversez l'audio de répétition et les PDF de grilles d'accords, et exportez l'utilisation des chansons pour CCLI."
---

# Chansons

<div class="article-intro">

La page Chansons gère votre bibliothèque de chansons de louange. Gardez tous les détails de vos chansons, leurs paroles et leurs arrangements au même endroit, afin que votre équipe de louange puisse facilement préparer les prochains services et maintenir un répertoire cohérent.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Dans le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) de B1 Admin, choisissez **Service > Chansons** pour accéder à la page Chansons
- Facultativement, configurez vos [plans de service](./plans.md) afin de pouvoir intégrer directement les chansons dans l'[ordre de service](./service-order.md)
- Ajouter, modifier, exporter et supprimer des chansons nécessite l'autorisation **Modifier le contenu** dans la section **Contenu** d'un rôle (voir [Rôles et autorisations](../settings/roles-permissions.md)) ; les autres personnes peuvent parcourir la bibliothèque et ouvrir les chansons en lecture seule

</div>

## Parcourir votre bibliothèque de chansons {#browsing-your-song-library}

Lorsque vous ouvrez la page **Chansons**, vos chansons sont listées dans un tableau. Chaque ligne affiche la vignette de la chanson, son titre, son artiste, sa durée et sa catégorie (si elle en a une). Utilisez les commandes de pagination sous la liste pour parcourir une grande bibliothèque (10, 25 ou 50 chansons par page), ou effectuez une recherche pour trouver ce dont vous avez besoin.

## Rechercher des chansons {#searching-for-songs}

1. Cliquez dans la case **Rechercher des chansons** en haut de la page Chansons.
2. Saisissez le **titre** d'une chanson ou le nom de l'**artiste**.
3. La liste se filtre au fur et à mesure de votre saisie et affiche les chansons correspondantes de votre bibliothèque ainsi que leur nombre. Cliquez sur **Effacer** pour afficher de nouveau toutes les chansons.

### Filtrer par catégorie {#filtering-by-category}

Dès qu'une chanson possède une [catégorie](#song-categories), une rangée de puces de catégories apparaît sous la zone de recherche. Cliquez sur une catégorie pour n'afficher que ses chansons, ou sur **Toutes** pour afficher de nouveau toutes les chansons. Les cinq catégories les plus utilisées ont leur propre puce ; les autres se trouvent sous **Plus de catégories**. Le filtre par catégorie fonctionne avec la zone de recherche, et **Effacer** réinitialise les deux.

## Ajouter une chanson {#adding-a-song}

1. Cliquez sur **Ajouter une chanson** en haut de la page Chansons.
2. Dans **Rechercher une chanson**, saisissez un **titre ou un artiste** et appuyez sur **Entrée** (ou cliquez sur l'icône de recherche). Les résultats proviennent du catalogue PraiseCharts (la boîte de dialogue indique **Propulsé par : PraiseCharts**) et peuvent être complétés par une section **WorshipCommons -- gratuit** (voir ci-dessous).
3. Cliquez sur la chanson souhaitée. B1 l'ajoute à votre bibliothèque avec son titre, son artiste, sa tonalité et sa durée renseignés, crée un premier arrangement nommé **(Par défaut)** avec une tonalité **Par défaut** dans la tonalité de la chanson, puis ouvre la page de la chanson.
4. Si la chanson n'apparaît pas, cliquez sur **Créer manuellement**, saisissez le **Titre de la chanson** et l'**Artiste** dans le formulaire **Créer une chanson**, puis cliquez sur **Enregistrer**. Vous pourrez renseigner le reste des détails sur la page de la chanson.

:::info
Ajouter une chanson déjà présente dans votre bibliothèque ouvre la chanson existante au lieu de créer un doublon.
:::

:::tip
Après avoir ajouté une chanson, cliquez dessus pour vérifier et mettre à jour ses détails, ajouter des arrangements ou joindre des liens externes, comme des vidéos YouTube ou des grilles d'accords.
:::

### Chansons libres de WorshipCommons {#free-songs-from-worshipcommons}

Vos résultats de recherche peuvent aussi comprendre une section **WorshipCommons -- gratuit** à côté des résultats habituels. Il s'agit de chansons publiées provenant de [WorshipCommons](https://worshipcommons.org), sous licence pour un usage en culte. Jusqu'à 20 sont affichées, les correspondances de titre en premier. Chaque résultat affiche un insigne d'examen tel que **Prête pour le dimanche** et un insigne de licence -- **Gratuit pour le culte** ou **Domaine public** -- afin que vous connaissiez les conditions avant de l'ajouter.

- Cliquez sur un résultat WorshipCommons pour l'ajouter à votre bibliothèque, comme pour un résultat de recherche habituel. Ses paroles, accords et crédits sont copiés dans l'arrangement, et la chanson reçoit un lien externe **WorshipCommons** vers sa fiche. Si la partition ne peut pas être lue, rien n'est ajouté et vous voyez « Cette chanson n'a pas pu être ajoutée. Veuillez réessayer. »
- Cliquez sur **Voir sur WorshipCommons** pour ouvrir la fiche d'origine dans un nouvel onglet.
- Si vous suivez un lien de WorshipCommons vers B1 Admin pour ajouter un chant, la page **Chants** ouvre la boîte de recherche avec ce seul chant. Lorsque le lien indique une tonalité, le résultat l'affiche afin que vous puissiez la vérifier avant de cliquer sur le chant pour l'ajouter, et l'arrangement est ajouté dans cette tonalité. Rien n'est ajouté tant que vous ne cliquez pas dessus.

Le badge indique le degré de complétude des documents d'un chant. Tous les chants ne sont pas **Prêts pour le dimanche** ; vérifiez donc les paroles et les accords des autres avant de les utiliser.

Pour parcourir l'ensemble de la bibliothèque WorshipCommons, imprimer des grilles ou exporter des diapositives, voir la [documentation WorshipCommons](../../worship-commons/index.md).

## Supprimer des chansons {#deleting-songs}

Cochez la case d'une ou plusieurs chansons (ou la case de l'en-tête pour sélectionner toutes les chansons de la page affichée), puis cliquez sur **Supprimer la sélection** dans la barre qui apparaît et confirmez. Cliquez sur **Effacer** pour tout désélectionner. La suppression d'une chanson retire ses arrangements, ses tonalités et ses fichiers téléversés ; les plans qui l'utilisaient conservent le nom de la chanson dans leur ordre de service, mais perdent le lien vers sa grille.

## Exporter vos chansons {#exporting-your-songs}

Deux exports en haut de la page Chansons téléchargent des tableurs (fichiers CSV). Vous devez avoir l'autorisation de modifier les chansons pour les voir.

- **Exporter** télécharge toute votre bibliothèque de chansons, avec le **Titre**, l'**Artiste**, le **numéro CCLI**, le **lien CCLI** et les **Tonalités** de chaque chanson.
- **Exporter l'utilisation des chansons** liste les chansons utilisées dans vos plans sur une plage de dates, pour votre rapport CCLI :
  1. Cliquez sur **Exporter l'utilisation des chansons**.
  2. Définissez la **Date de début** et la **Date de fin**. La plage commence par les six derniers mois.
  3. Cliquez sur **Exporter le CSV**.

  Le fichier liste le **Titre**, l'**Artiste**, le **numéro CCLI**, les **Nombre d'utilisations** et les **Dates des plans** de chaque chanson. Si aucune chanson n'a été utilisée dans les plans de cette plage, la boîte de dialogue l'indique au lieu de télécharger un fichier vide.

:::tip
Le numéro CCLI provient du lien externe **CCLI** de la chanson. Ajoutez un lien CCLI à chaque chanson (voir [Liens externes](#external-links) ci-dessous) pour que votre rapport d'utilisation soit prêt à être copié dans CCLI. Une chanson compte une fois par plan où elle apparaît, même si elle a été chantée à plusieurs horaires de culte ; les chansons dont la tonalité a été supprimée depuis apparaissent toujours sous le nom qu'elles avaient dans le plan.
:::

## Afficher et modifier une chanson {#viewing-and-editing-a-song}

Cliquez sur le titre d'une chanson pour ouvrir sa page de détails. Le titre, l'artiste et les détails de la chanson, comme l'album, la tonalité, la durée, le tempo (BPM), la mesure et la langue, apparaissent à gauche, avec ses arrangements et ses liens externes. L'arrangement sélectionné, avec ses paroles et ses tonalités, occupe le reste de la page. Depuis cette page, vous pouvez :

- **Modifier les détails de la chanson** -- Cliquez sur **Modifier** pour changer l'**Album**, la **Langue**, la **Date de sortie**, le **BPM**, la **Tonalité** et la durée en **secondes**, puis cliquez sur **Enregistrer**. Le titre et l'artiste proviennent de la fiche du catalogue à partir de laquelle la chanson a été ajoutée et ne peuvent pas être modifiés ici ; pour corriger un mauvais titre, ajoutez de nouveau la chanson à partir de la bonne fiche du catalogue (ou avec **Créer manuellement**), puis supprimez celle-ci. Cliquez sur **Terminé** pour quitter la vue de modification. Pour retirer la chanson de votre bibliothèque, cliquez sur **Modifier**, puis sur **Supprimer la chanson**.
- **Définir une catégorie** -- Cliquez sur **Modifier**, puis dans la carte **Catégorie** saisissez ou choisissez une catégorie, comme « Dimanche », « Noël » ou « Jeunes » (50 caractères au maximum), et cliquez sur **Enregistrer**. La liste suggère les catégories déjà utilisées par votre église. Effacez la zone et enregistrez pour retirer la catégorie. Voir [Catégories de chansons](#song-categories).
- **Gérer les arrangements** -- Chaque chanson peut avoir plusieurs arrangements (par exemple, différentes tonalités ou versions). Cliquez sur **Ajouter un arrangement** pour en créer un nommé « Nouvel arrangement », avec une tonalité **Par défaut** dans la tonalité de la chanson, et cliquez sur le nom d'un arrangement sous **Arrangements** pour l'ouvrir. Pour démarrer un nouvel arrangement à partir d'un existant, cliquez sur **Dupliquer** à côté du nom de l'arrangement (voir [Dupliquer un arrangement](#duplicating-an-arrangement)).
- **Ajouter des paroles** -- Cliquez sur **Modifier** à côté du nom de l'arrangement pour changer son **Nom de l'arrangement**, son **BPM**, sa **Mesure**, sa **Durée** (en secondes), sa **Séquence** et ses **Paroles**. Saisissez les paroles avec la notation ChordPro (par exemple, `[G]Amazing grace`, avec des en-têtes de section comme `[Couplet 1]`). Un aperçu en direct à côté de l'éditeur affiche la grille d'accords mise en forme pendant que vous tapez, afin que vous voyiez exactement ce que verra votre équipe. Le même formulaire comporte un bouton **Supprimer** qui retire l'arrangement.
- **Définir la tonalité** -- Indiquez la tonalité musicale de chaque arrangement à l'aide du sélecteur **Tonalité** au-dessus des paroles. Le sélecteur liste les tonalités telles que les musiciens les écrivent habituellement (Do, Ré♭, Ré, Mi♭, Mi, Fa, Fa♯, Sol, La♭, La, Si♭, Si). Lorsque la tonalité du chant est mineure (par exemple **Lam** ou **Fa♯m**), le sélecteur liste à la place des tonalités mineures (Dom, Do♯m, Rém, Mi♭m, Mim, Fam, Fa♯m, Solm, Sol♯m, Lam, Si♭m, Sim), afin qu'un chant mineur reste mineur lorsque vous changez sa tonalité. Modifier la tonalité transpose immédiatement les accords affichés, à la fois sur la page de l'arrangement et lorsque la chanson est ouverte depuis un plan de service, afin que votre équipe voie toujours les accords dans la tonalité réellement jouée. Les accords sont écrits selon la tonalité : les tonalités bémolisées comme Si♭ ou Mi♭, et les tonalités mineures comme Rém, Solm ou Dom, affichent des noms d'accords avec bémols (Si♭, Mi♭, La♭) plutôt que des dièses. Les accords étendus comme **Do6/9** suivent le reste de la grille. Le sélecteur n'apparaît que lorsque la chanson a une tonalité enregistrée dans ses détails.
- **Ajouter des liens externes** -- Voir [Liens externes](#external-links) ci-dessous. Les liens vers des grilles d'accords ou des partitions hébergées ailleurs se placent plutôt sous une tonalité (voir **Gérer les tonalités**).
- **Gérer les tonalités** -- Sous **Tonalités**, cliquez sur **Ajouter une tonalité** pour ajouter une tonalité dans laquelle l'arrangement est joué : saisissez l'**Armure** et un **Libellé (facultatif)**, comme « Tonalité de Jean », puis cliquez sur **Enregistrer**. Les tonalités apparaissent sous forme d'onglets portant le libellé et la tonalité (par exemple, « Par défaut · Sol »). Sélectionnez une tonalité et cliquez sur **Modifier** à côté du titre **Tonalités** pour la changer ou la supprimer, ou cliquez sur **Ajouter des fichiers** pour **Importer des fichiers depuis PraiseCharts**, **Ajouter un lien externe** pour cette tonalité (comme une grille d'accords dans cette tonalité), ou **Téléverser l'audio ou un PDF de grille**.

### Catégories de chansons {#song-categories}

Les catégories vous permettent de classer votre bibliothèque en groupes comme « Dimanche », « Noël », « Hymnes » ou « Jeunes ». Chaque chanson peut avoir une seule catégorie. Elle s'affiche dans les détails de la chanson sur sa page, et à côté de l'artiste et de la durée dans la liste des chansons ; vous pouvez [filtrer la liste par catégorie](#filtering-by-category). Les catégories appartiennent à l'exemplaire de la chanson de votre église, elles ne modifient donc pas les détails du catalogue. Il n'y a pas de liste distincte à configurer : une catégorie existe tant qu'au moins une chanson l'utilise.

### Liens externes {#external-links}

Les liens externes dirigent votre équipe vers la chanson sur les services de diffusion et de licence. Ils appartiennent à la chanson (et non à un seul arrangement) et apparaissent sous forme de vignettes de logos sous **Liens externes** sur la page de la chanson.

1. Cliquez sur **Modifier** à côté de **Liens externes** (ou sur **Ajouter le premier lien** lorsque la chanson n'en a aucun).
2. Cliquez sur l'icône **+**, choisissez le **Service** -- **Apple**, **CCLI**, **Genius**, **Hymnary**, **MusicBrainz**, **Spotify** ou **YouTube** -- et collez l'**Identifiant** de la chanson pour ce service. Le texte indicatif montre à quoi ressemble l'identifiant : un numéro de chanson CCLI comme `6016351`, un identifiant de vidéo YouTube comme `XtwIT8JjddM`, un identifiant de piste Spotify, la fin d'une adresse d'album Apple Music, et ainsi de suite. B1 construit le lien complet à partir du service et de l'identifiant.
3. Cliquez sur **Enregistrer**. Cliquez sur le nom du service d'un lien existant pour le modifier, ou sur **Supprimer**.
4. Cliquez sur l'icône de validation (**Terminé**) pour revenir à la chanson.

Une chanson ajoutée depuis PraiseCharts reçoit aussi automatiquement une vignette **PraiseCharts**. Le lien **CCLI** est particulier : son identifiant est le numéro CCLI de la chanson, que les [exports](#exporting-your-songs) utilisent pour votre rapport CCLI.

### Importer depuis PraiseCharts {#importing-from-praisecharts}

Les chansons ajoutées depuis le catalogue PraiseCharts peuvent récupérer les grilles, paroles et fichiers audio de PraiseCharts :

- **Paroles** -- lorsqu'un arrangement n'a pas encore de paroles et que la chanson provient de PraiseCharts, une bannière au-dessus des paroles demande *« Voulez-vous importer les paroles textuelles depuis PraiseCharts ? »*. Cliquez sur **Importer** pour remplir les paroles de l'arrangement avec les sections de la chanson (vous pouvez ensuite ajouter les accords en notation ChordPro).
- **Grilles et audio** -- sélectionnez une tonalité et choisissez **Ajouter des fichiers > Importer des fichiers depuis PraiseCharts**. La boîte de dialogue **Ajouter des produits depuis PraiseCharts** liste les produits disponibles pour cette tonalité -- grilles d'accords, lead sheets, partitions vocales, pistes de répétition, etc. -- avec le type de fichier et le prix à côté de chacun. Développez un ensemble pour voir son contenu. Cliquez sur **Télécharger** pour les produits que vous possédez déjà, sur **Gratuit** pour les produits gratuits, ou sur le bouton de prix pour en acheter un ; les achats ouvrent PraiseCharts dans une fenêtre contextuelle, et la liste se met à jour à votre retour. Cliquez sur **Fermer** lorsque vous avez terminé.
- Tout ce que vous avez téléchargé pour une tonalité apparaît ensuite sous **Téléchargements disponibles** dans l'onglet de cette tonalité, dans la boîte de dialogue de la chanson sur les plans, et sous **Fichiers** lorsque votre équipe ouvre la chanson depuis un plan dans l'application des membres.

:::info
Les produits PraiseCharts sont liés à votre propre compte PraiseCharts. Si la boîte de dialogue indique *« Vous n'avez pas de compte PraiseCharts lié »*, suivez son lien **profil** et connectez d'abord votre identifiant PraiseCharts depuis votre [profil](../profile/managing-profile.md).
:::

## Arrangements {#arrangements}

Un arrangement représente une version distincte d'une chanson -- par exemple, une version moderne plus rapide par opposition à une interprétation acoustique plus lente, ou la même chanson dans une autre tonalité pour une autre équipe. Chaque arrangement d'une même chanson partage le titre et l'artiste, mais possède ses propres réglages indépendants :

- **Tonalité** -- la tonalité musicale dans laquelle l'arrangement est interprété
- **BPM** -- tempo en battements par minute
- **Durée** -- durée en secondes
- **Mesure** -- signature rythmique (par exemple, 4/4, 3/4, 6/8)
- **Séquence** -- la structure des accords et des sections (par exemple, Introduction → Couplet → Refrain → Pont)
- **Paroles** -- pour l'affichage ou la projection
- **Liens externes** -- grilles d'accords, enregistrements YouTube, partitions ou autres ressources

Lorsque vous ajoutez une chanson à un [ordre de service](./service-order.md), vous pouvez choisir l'arrangement à utiliser pour ce service précis, afin que votre équipe répète et joue toujours la bonne version.

### Dupliquer un arrangement {#duplicating-an-arrangement}

Pour créer une nouvelle version d'un arrangement sans le retaper, ouvrez l'arrangement et cliquez sur **Dupliquer** à côté de son nom. B1 crée un nouvel arrangement de la même chanson, nommé d'après l'original avec « (copie) » ajouté (ou « (copie 2) » et ainsi de suite si ce nom est déjà pris), et l'ouvre. La copie reçoit le BPM, la mesure, la durée, la séquence, les paroles, les tonalités et les liens externes de chaque tonalité de l'original. Les pistes audio et les PDF de grilles téléversés restent avec l'arrangement d'origine. Cliquez sur **Modifier** sur la copie pour la renommer et apporter vos modifications.

### Audio de répétition et PDF de grilles {#rehearsal-audio-and-chart-pdfs}

Les administrateurs de la louange peuvent joindre une piste audio de répétition ou un PDF de grille d'accords à un arrangement afin que l'équipe puisse l'écouter et le lire avant la répétition :

1. Ouvrez la chanson et sélectionnez l'arrangement.
2. Sous **Tonalités**, sélectionnez une tonalité (cliquez d'abord sur **Ajouter une tonalité** si l'arrangement n'en a pas), cliquez sur **Ajouter des fichiers**, puis choisissez **Téléverser l'audio ou un PDF de grille**.
3. Choisissez un fichier audio MP3, M4A ou AAC (jusqu'à 25 Mo -- le WAV n'est pas accepté, afin de limiter l'espace de stockage utilisé), ou un PDF de grille (jusqu'à 4 Mo).
4. Cliquez sur **Enregistrer**.

Les pistes audio se lisent directement partout où cet arrangement apparaît -- sur la page de l'arrangement dans B1 Admin et dans le plan de service lorsqu'un membre de l'équipe ouvre la chanson dans le portail de membre B1.church. Les éléments de plan avec audio affichent une icône de note de musique au lieu d'une vignette.

Les PDF de grilles sont listés sous **PDF de grilles** dans le panneau **Tonalités**. Cliquez sur l'un d'eux pour l'ouvrir dans un nouvel onglet, ou cliquez sur son icône de corbeille pour le supprimer. Les membres de l'équipe voient la grille sous **Fichiers** lorsqu'ils ouvrent la chanson depuis un plan dans le portail des membres (voir [Afficher les paroles et les accords d'une chanson](../../b1-church/plans/service-order.md#viewing-song-lyrics-and-chords)).

Les fichiers téléversés appartiennent à l'arrangement, et non à une seule tonalité ; ils apparaissent donc sur chaque onglet de tonalité. La suppression de l'arrangement supprime aussi ses fichiers téléversés.

:::info
Si le téléversement est refusé, le message vous indique la raison : le fichier n'est pas d'un type pris en charge, **Ce fichier n'est pas un PDF valide.**, ou **Le PDF est trop volumineux. La taille maximale est de 4 Mo.**
:::

Pour imprimer la grille d'accords de chaque chanson avec le plan, cochez **Inclure les grilles d'accords** lors de l'impression (voir [Imprimer les plans](./plans.md#printing-plans)).

:::info
Les chansons de votre bibliothèque peuvent être ajoutées directement à un [ordre de service](./service-order.md) dans un plan, en reliant les détails de la chanson et l'arrangement choisi à ce service précis.
:::

## Étapes suivantes {#next-steps}

- Ajoutez des chansons à votre [ordre de service](./service-order.md) lorsque vous construisez un [plan de service](./plans.md)
- Imprimez les grilles d'accords de toutes les chansons d'un plan avec [Imprimer les plans](./plans.md#printing-plans)
- Coordonnez-vous avec votre équipe de louange à l'aide des [tâches](./tasks.md) pour la préparation et la pratique des chansons
