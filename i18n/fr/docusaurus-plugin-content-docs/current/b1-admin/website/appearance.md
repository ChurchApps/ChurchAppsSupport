---
title: "Apparence"
description: "Définissez les couleurs, les polices, l'espacement, le logo et la navigation de votre site web d'église dans B1 Admin, ainsi que les widgets, l'analytique GA4, les redirections et le CSS personnalisé."
---

# Apparence

<div class="article-intro">

La page Apparence vous permet de personnaliser l'allure générale de votre site web d'église. Des couleurs et polices à l'espacement et au CSS personnalisé, vous contrôlez chaque aspect visuel de votre site depuis un seul endroit.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Terminez la [configuration initiale](./initial-setup.md) de votre site web
- Ayez le logo de votre église au format PNG, avec un arrière-plan transparent et un rapport d'aspect de 4:1
- Connaissez les couleurs de marque de votre église (valeurs hexadécimales) si vous disposez d'un guide de style

</div>

## Accéder aux paramètres d'apparence {#accessing-appearance-settings}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche) et développez **Site web**.
2. Cliquez sur **Apparence**.
3. La page **Styles du site** s'ouvre. La carte **Thème, polices et pied de page** affiche la liste **Paramètres de style** à gauche et un aperçu d'un site exemple à droite. Comme l'indique la page, il s'agit d'un site exemple avec vos couleurs, polices et logos, et non de votre contenu réel ; il applique aussi votre CSS personnalisé pour que vous puissiez en vérifier l'effet. Sous elle se trouvent les cartes **Annonce et widgets** et **Redirections et analytique**.

Si votre église dispose de plusieurs sites web, utilisez le sélecteur de site dans l'en-tête pour choisir le site dont vous modifiez les styles. Voir [Apparence et plusieurs sites web](#appearance-and-multiple-websites).

## Palette de couleurs {#color-palette}

1. Cliquez sur **Palette de couleurs** dans le panneau Paramètres de style.
2. Sous **Valeurs de couleur**, vous verrez les cinq **couleurs de base** -- **Claire** (la nuance la plus claire, pour les arrière-plans de section), **Accent clair** (accent doux pour les arrière-plans discrets), **Accent** (accent principal pour les boutons et les mises en évidence), **Accent foncé** (accent profond pour les titres et les liens) et **Foncée** (la nuance la plus sombre, pour le texte) -- ainsi que les **couleurs sémantiques** : **Principale** (boutons et liens principaux), **Secondaire**, **Succès**, **Avertissement** et **Erreur**. Les couleurs de base sont les pastilles proposées partout dans l'éditeur de pages ; les couleurs sémantiques régissent les choix de **Couleur** de l'élément **Bouton lien** et les messages d'état. **Principale** colore aussi les boutons intégrés de votre site public et des pages intégrées (par exemple les boutons des formulaires de don, d'inscription et d'inscription aux activités) ; si aucune couleur Principale n'est enregistrée, ils utilisent votre couleur **Accent**.
3. Cliquez sur n'importe quelle pastille de couleur pour ouvrir le sélecteur de couleurs. Faites glisser le curseur ou saisissez une valeur hexadécimale pour choisir votre couleur.
4. L'**aperçu des combinaisons de couleurs** montre chaque association de vos couleurs de base en arrière-plan et en texte, afin de voir lesquelles se lisent bien ensemble.
5. Utilisez les **palettes suggérées** (seize schémas prêts à l'emploi, de **Palette 1** à **Palette 16**) pour partir d'un schéma de couleurs prédéfini. Cliquer sur une palette charge simplement ses cinq couleurs de base dans l'éditeur ; vos couleurs sémantiques sont conservées.
6. Cliquez sur **Enregistrer la palette** pour appliquer vos couleurs au site, ou sur **Annuler** pour les abandonner.

## Typographie {#typography}

1. Cliquez sur **Polices** dans le panneau Paramètres de style.
2. Cliquez sur le bouton **Police des titres** ou **Police du texte** pour ouvrir le navigateur **Choisir une police**, qui liste les Google Fonts par popularité, dix par page, chacune avec une ligne **Exemple** dans cette police. Saisissez dans **Rechercher** pour trouver une police par son nom, ou utilisez le **Filtre par catégorie** (**Empattement**, **Sans empattement**, **Décorative**, **Manuscrite** ou **Chasse fixe**). Cliquez sur une police pour la choisir. Vous pouvez aussi cliquer sur l'une des **combinaisons de polices populaires** -- associations d'Open Sans, Montserrat, Oswald, Roboto, Poppins, Playfair Display, Lato, Raleway et Inter -- pour définir les deux polices en une fois. L'**Aperçu typographique** montre les titres et le texte avec vos choix actuels.
3. Cliquez sur **Enregistrer les polices** pour appliquer vos choix de polices.
4. Pour ajuster la hiérarchie des tailles des titres 1 à 4, cliquez sur **Échelle typographique** dans le panneau Paramètres de style. Réglez la **Taille de base (px)** du texte courant (de 12 à 24, 16 par défaut), le **multiplicateur d'échelle** appliqué à chaque niveau de titre (de 1,1 à 2, 1,25 par défaut) et la **hauteur de ligne** du texte courant (de 1 à 2,5, 1,6 par défaut). L'**aperçu** affiche la taille en pixels obtenue pour chaque titre et pour le petit texte. Cliquez sur **Enregistrer la typographie**.

## Espacement {#spacing}

1. Cliquez sur **Échelle d'espacement** dans le panneau Paramètres de style.
2. Ajustez les six **valeurs d'espacement** en pixels : **Très petit** (4 par défaut), **Petit** (8), **Moyen** (16), **Grand** (24), **Très grand** (32) et **2X grand** (48). Les **exemples pratiques** ci-dessous -- une rangée d'icônes, une carte, une section d'accueil et une bannière pleine largeur -- se redessinent pendant que vous saisissez afin de voir l'effet de chaque valeur sur la mise en page.
3. Cliquez sur **Enregistrer l'espacement** pour appliquer les valeurs à l'ensemble de votre site. Ce sont aussi les pas auxquels les poignées d'espacement de l'éditeur de pages s'accrochent.

## Logo et image de marque {#logo-and-branding}

1. Cliquez sur **Logo** dans le panneau Paramètres de style.
2. Sous **Logos principaux**, cliquez sur **Téléverser le logo pour fond clair** et **Téléverser le logo pour fond foncé** (ou **Modifier ...** pour en remplacer un). Chacun ouvre un outil de recadrage verrouillé sur un rapport 4:1 et enregistré en 1280 x 320 pixels ; utilisez donc un logo horizontal au fond transparent.
3. Sous **SEO et ressources du navigateur**, téléversez une **image pour les réseaux sociaux** pour les aperçus de liens (recadrée en 1200 x 630) et une **icône de site (favicon)** pour l'icône de l'onglet du navigateur (carrée, enregistrée en 400 x 400 ; une copie de 16 x 16 est créée automatiquement). L'image pour les réseaux sociaux est celle qui apparaît lorsqu'une personne partage un lien vers votre site sur Facebook, par SMS ou dans une autre application. Vous la recadrez selon une forme large de 1200 x 630 pixels, et elle est enregistrée exactement telle que recadrée, remplissant tout l'aperçu sans bordure.
4. Vous pouvez facultativement saisir un **nom court PWA** (jusqu'à 12 caractères) -- le nom affiché sous l'icône de votre église lorsqu'une personne l'ajoute à l'écran d'accueil de son téléphone.
5. Cliquez sur **Enregistrer les modifications**. Les images téléversées ne sont pas conservées tant que vous n'avez pas enregistré ; si vous tentez de fermer ou de recharger l'onglet du navigateur avant, celui-ci vous avertit que des modifications ne sont pas enregistrées.

Les logos sont partagés par tous les sites web de votre église, ainsi que par votre application et vos documents imprimés, comme les feuilles de présence.

:::tip
Pour de meilleurs résultats, utilisez un logo au fond transparent, au format PNG. Vous vous assurez ainsi qu'il s'affiche bien sur les fonds clairs comme sur les fonds foncés, sur votre site web comme dans votre [application mobile](../settings/mobile-app.md).
:::

## Styles de navigation {#navigation-styles}

Personnalisez les couleurs de la barre de navigation de votre site pour les modes plein et transparent :

1. Cliquez sur **Navigation** dans le panneau Paramètres de style
2. Configurez les couleurs de **l'en-tête (plein)** et de **l'en-tête au-dessus de la bannière (transparent)**
3. Cliquez sur **Enregistrer la navigation** pour appliquer vos couleurs de navigation

Pour des instructions détaillées, voir [Styles de navigation](./navigation-styles.md).

## Pied de page du site {#site-footer}

Cliquez sur **Pied de page du site** dans le panneau Paramètres de style pour ouvrir votre pied de page dans l'éditeur de blocs (la première fois, B1 crée pour vous un bloc vide nommé **Pied de page du site**). Construisez-le comme une section de page -- par exemple, votre adresse, vos horaires de service et vos réseaux sociaux -- puis cliquez sur **Quitter** lorsque vous avez terminé. Le pied de page apparaît au bas de chaque page utilisant la mise en page **En-tête et pied de page** ; tant que vous n'y avez rien ajouté, les visiteurs voient un pied de page par défaut avec le logo pour fond foncé, le nom de l'église et l'adresse. Chacun de vos sites web a son propre pied de page. Vous pouvez aussi l'atteindre depuis n'importe quelle page de l'éditeur via **Plus** (⋮) > **Modifier le pied de page du site**. Voir [Votre pied de page du site est un bloc](./blocks.md#your-site-footer-is-a-block).

## Annonce et widgets {#announcement--widgets}

Les widgets du site apparaissent sur chaque page de votre site, flottant au-dessus du contenu de la page :

- **Bandeau d'annonce** -- Une barre amovible en haut de votre site pour les messages urgents, comme un événement à venir ou un changement de service.
- **Lanceur** -- Un bouton flottant qui ouvre un menu d'accès rapide, par exemple des liens vers les dons, le pointage ou le bulletin.

1. Repérez la carte **Annonce et widgets** sous les Paramètres de style.
2. Pour le **Bandeau d'annonce**, cochez **Activé** et renseignez le **texte**, un **URL du lien** et un **texte du lien** facultatifs, ainsi que la **couleur d'arrière-plan** et la **couleur du texte**. Définissez une **date de début** et une **date de fin** pour n'afficher le bandeau que pendant cette période. Cochez **Faire défiler le texte sur le bandeau** pour garder le bandeau sur une seule ligne et faire défiler le message (et son lien) de droite à gauche. Le défilement se met en pause lorsqu'un visiteur survole le bandeau, appuie dessus ou passe au lien avec la touche Tab ; les visiteurs dont l'appareil est configuré pour réduire les animations voient le bandeau habituel, sur plusieurs lignes.
3. Pour le **Lanceur**, cochez **Activé**, puis cliquez sur **Ajouter une action** pour chaque lien (jusqu'à cinq) et donnez-lui un **libellé**, une **URL** et une **icône**. Choisissez sa **position** (en bas à droite ou en bas à gauche) et sa **couleur**.
4. Cliquez sur **Enregistrer**.

Décochez **Activé** puis cliquez sur **Enregistrer** pour désactiver un widget. Ces widgets s'appliquent à tous les sites web de votre église.

## Redirections et analytique {#redirects--analytics}

La carte **Redirections et analytique** (sous les Paramètres de style) regroupe deux paramètres distincts mais souvent nécessaires :

- **Analytique** -- Ajoutez votre **identifiant de mesure GA4** (format `G-XXXXXXXXXX`) et cliquez sur **Enregistrer** pour suivre la fréquentation de votre site web. Le même identifiant suit aussi les pages vues dans l'application B1 de votre église (le portail des membres à `/mobile`, y compris l'application installée), avec un `display_mode` valant `installed` ou `browser` afin de distinguer les visites depuis l'application installée des visites depuis le navigateur dans Google Analytics.
- **Redirections** -- Associez un ancien chemin d'URL à un nouveau, afin que les liens vers une page déplacée ou renommée continuent de fonctionner au lieu de produire une erreur 404. Saisissez l'ancien **chemin source** et le nouveau **chemin cible**, puis cliquez sur **Ajouter**. Les deux chemins sont obligatoires, ils ne peuvent pas être identiques, et une église peut avoir jusqu'à 200 redirections. La redirection est enregistrée immédiatement et listée au-dessus des champs ; cliquez sur son icône de suppression pour la retirer. Les chemins sont enregistrés en minuscules, avec une barre oblique initiale et sans barre oblique finale. Une redirection a aussi priorité sur les pages intégrées de B1 (`/sermons`, `/stream`, `/donate`, `/bible` et `/votd`), ce qui vous permet d'envoyer cette adresse ailleurs (par exemple, vers votre propre page de prédications ou une chaîne YouTube). Elle ne remplace pas une page que vous avez créée vous-même à la même adresse. Supprimez d'abord cette page si vous voulez que la redirection s'applique.

## CSS et JavaScript personnalisés {#custom-css-and-javascript}

1. Cliquez sur **CSS et JavaScript** dans le panneau Paramètres de style.
2. Ajoutez du **CSS personnalisé** pour remplacer les styles par défaut dans le cadre d'une personnalisation avancée. Pour cibler une section ou un élément, donnez-lui une **classe CSS** dans l'[éditeur de pages](./page-editor.md#section-styles) et écrivez ici une règle pour cette classe.
3. Ajoutez du **HTML personnalisé** pour les codes de suivi ou d'autres scripts. Ces scripts se chargent aussi dans l'application mobile de votre église, sauf si vous avez enregistré des scripts distincts pour l'application sous [JavaScript de l'application](../settings/mobile-app.md#app-theme). Par exemple, si vous ajoutez Logos RefTagger ici, les références bibliques des articles [Actualités](/docs/b1-church/content/news) ouverts dans l'application sont également balisées.
4. Utilisez les sections **Exemples de CSS courants** et **Exemples de JavaScript courants** pour des extraits prêts à l'emploi, puis cliquez sur **Enregistrer les modifications**.

:::warning
Le CSS personnalisé est puissant, mais il peut casser la mise en page de votre site s'il est mal utilisé. La plupart des églises peuvent obtenir l'apparence souhaitée avec les commandes intégrées de couleurs, de polices et d'espacement. N'utilisez le CSS personnalisé que si vous êtes à l'aise avec le développement web.
:::

:::info
Votre site applique une politique de sécurité du contenu (CSP) qui bloque les scripts en ligne provenant de toute autre source. Le champ **HTML personnalisé** ici, ainsi que l'[élément HTML](./page-editor.md#using-the-html-element) sur les pages individuelles, sont les exceptions de confiance -- le code que vous y enregistrez s'exécute tel quel ; ne collez donc que des scripts provenant de sources de confiance (balises d'analytique, widgets de clavardage et intégrations similaires).
:::

## Thèmes de style {#style-themes}

Si vous voulez un point de départ rapide, les **palettes suggérées** de la section Palette de couleurs proposent des thèmes prédéfinis aux couleurs coordonnées. Cliquez sur l'une d'elles pour la charger, ajustez les couleurs de votre choix, puis cliquez sur **Enregistrer la palette**. Un [modèle de site](./site-templates.md) définit aussi une paire palette et polices, mais uniquement sur un site qui n'a jamais enregistré de palette.

## Apparence et plusieurs sites web {#appearance-and-multiple-websites}

Si votre église gère [plus d'un site web](./managing-pages.md#multiple-websites), les paramètres **Palette de couleurs**, **Polices**, **Échelle typographique**, **Échelle d'espacement**, **Navigation**, **CSS et JavaScript** et **Pied de page du site** appartiennent au site sélectionné dans le sélecteur de site. Un nouveau site affiche d'abord les styles du site principal ; la première fois que vous enregistrez l'un de ces paramètres pour lui, il obtient sa propre copie et les deux sites peuvent diverger à partir de ce moment.

Les paramètres **Logo**, **Annonce et widgets** et **Redirections et analytique** sont partagés par tous les sites web de votre église.

## Étapes suivantes {#next-steps}

- [Gérer les pages](./managing-pages.md) -- Créer et organiser les pages de votre site web
- [Fichiers](./files.md) -- Téléverser les ressources médias de votre site
