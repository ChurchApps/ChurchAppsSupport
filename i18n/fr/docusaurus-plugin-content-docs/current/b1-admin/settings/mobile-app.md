---
title: "Paramètres de l'application mobile"
description: "Configurez les onglets de navigation, les tuiles de l'écran d'accueil, l'invitation à la connexion, les instructions de demande d'événement, les couleurs de l'application, les notifications push et la confidentialité de l'annuaire des membres pour l'application des membres B1.church dans B1 Admin."
---

# Paramètres de l'application mobile

<div class="article-intro">

La page Paramètres de l'application mobile vous permet de configurer les onglets de navigation qui apparaissent dans l'**expérience mobile B1.church (PWA)** pour vos membres. Vous contrôlez quels onglets sont visibles, vers quoi ils mènent et comment ils sont affichés.

</div>

## Vidéo de formation

<YouTube id="7x2CQG_pH6o" title="Personnaliser l'application de vos membres dans B1" next="Connecter des intégrations dans B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Les onglets configurés ici apparaissent dans l'application B1, que les membres peuvent [installer en tant qu'application web progressive (PWA)](../../b1-church/getting-started/installing-pwa.md). Partagez la page d'installation de votre église — `https://yourchurchname.b1.church/mobile/install` — avec vos membres ; elle les guide pour installer l'application sur leur appareil, sans téléchargement depuis l'App Store ou Google Play. La case **Lien d'installation** en haut de la page Portail membre vous donne ce lien ainsi qu'un code QR (voir [Partager le lien d'installation](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Avant de commencer</h4>

- Les **Navigation** et **Notifications push** nécessitent l'autorisation **Modifier le contenu** ; **Thème de l'application**, **Portail membre** et **B1 CheckIn** nécessitent **Modifier les paramètres de l'église** ; **Étiquettes** nécessite **Modifier la présence**. Consultez [Rôles et autorisations](./roles-permissions.md) si vous n'y avez pas accès.
- Configurez d'abord vos [Paramètres de l'église](./church-settings.md), y compris le nom de votre église et son image de marque

</div>

## Accéder aux paramètres de navigation

1. Dans B1 Admin, ouvrez le [menu de raccourcis](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche) et développez **Mobile**.
2. Cliquez sur **Navigation** (`/mobile/navigation`). Vous devez disposer de l'autorisation **Modifier le contenu** pour la voir. L'ouverture de `/mobile` seule vous amène ici si vous avez cette autorisation, et sur **Thème de l'application** sinon.
3. La liste **Onglets de l'application** affiche vos onglets actuels dans l'ordre. Chaque ligne indique l'icône ou la photo de l'onglet, son nom, un badge de visibilité, et ce qu'il ouvre : l'adresse pour un onglet **URL externe**, le type pour les autres onglets, ou **Dossier · 3 onglets** (le nombre d'onglets qu'il contient) pour un dossier. Les onglets situés dans un dossier sont décalés sous celui-ci. La note au-dessus de la liste rappelle que les trois premiers onglets apparaissent dans la barre d'onglets du téléphone et que les autres se trouvent sous **Plus**.

Le menu Mobile contient aussi **Thème de l'application**, **Portail membre**, **B1 CheckIn**, **Étiquettes** et **Notifications push**. Le thème de l'application et le portail membre sont décrits ci-dessous ; consultez [Notifications push](#push-notifications) pour la planification des notifications. **B1 CheckIn** regroupe les paramètres des bornes : l'inscription des visiteurs par QR code, l'[annonce d'enregistrement](../attendance/check-in.md#check-in-announcement) que les familles voient avant de choisir qui enregistrer, et le thème de la borne. Consultez [Enregistrement](../attendance/check-in.md).

## Ajouter un nouvel onglet {#adding-a-new-tab}

1. Cliquez sur le bouton **Ajouter un onglet** en haut de la page.
2. Remplissez les détails de l'onglet :
   - **Nom de l'onglet** -- Le libellé affiché sur l'onglet (par exemple « Sermons » ou « Don »).
   - **Icône** -- Cliquez sur le bouton d'icône à la fin de la case **Nom de l'onglet** (intitulé **Modifier**) pour ouvrir le sélecteur d'icônes et en choisir une. Un nouvel onglet commence avec une icône de lien ; choisissez-en une autre si vous le souhaitez.
   - **Image** -- Cliquez sur **Sélectionner une image** (ou **Modifier l'image**) pour attribuer une photo à l'onglet. La photo est recadrée au format 16:9 lors de sa sélection et enregistrée à 1280 × 720 pixels au maximum ; partez donc d'une image au moins aussi grande et tenez les textes et logos à l'écart des bords. Les onglets avec une photo apparaissent sous forme de tuiles photo sur l'écran d'accueil de l'application -- voir [Tuiles de l'écran d'accueil](#home-screen-tiles). Pour retirer la photo, cliquez sur **Supprimer l'image** puis enregistrez ; l'onglet apparaît alors comme un onglet simple, et non comme une tuile d'accueil.
   - **Type d'onglet** -- **Bible**, **Diffusion en direct**, **Verset du jour**, **Sermons**, **Enregistrement**, **Don**, **Annuaire des membres**, **Mes groupes**, **Opportunités de bénévolat**, **Plans de service**, **Chants**, **Inscriptions**, **Demandes**, **URL externe**, **Page interne** ou **Dossier**. **Chants** ouvre une liste consultable de tous les chants de votre bibliothèque (depuis **Service > Chants**) ; appuyer sur une tonalité affiche ses paroles et accords, ses fichiers et son audio, soit la même vue qu'un plan (voir [Bibliothèque de chants](/docs/b1-church/plans/songs) pour ce que voient les membres). **Inscriptions** affiche les inscriptions du membre à des événements ; **Demandes** ouvre Mes demandes, où un membre peut demander un événement et voir l'état de ses demandes passées. Réglez la visibilité sur Utilisateurs connectés ou Membres et personnel pour ces types, car ils nécessitent un membre connecté. Pour **Chants**, choisissez Membres de l'équipe de service ou Groupes spécifiques (comme votre équipe de louange) pour limiter qui voit la bibliothèque de chants.
   - **URL** -- Affiché pour les onglets **URL externe** : l'adresse web que l'onglet ouvre.
   - **Page** -- Affiché pour les onglets **Page interne** : choisissez l'une des pages de votre site web.
   - **Libellé de navigation court (facultatif)** -- Un nom plus court pour la barre d'onglets du téléphone et l'en-tête de l'ordinateur, jusqu'à 24 caractères, pour un **Nom de l'onglet** long qui serait coupé (par exemple « Groupes » pour « Mes petits groupes »). La case affiche un aperçu à la largeur d'un onglet de téléphone. La page **Plus** de l'application, ainsi que les lecteurs d'écran, utilisent toujours le **Nom de l'onglet** complet. Il apparaît pour les types d'onglets intégrés et les dossiers, mais pas pour les onglets **URL externe**, **Page interne** ou **Verset du jour**, ni pour les onglets à l'intérieur d'un dossier.
   - **Onglet parent** -- Placez l'onglet dans un onglet **Dossier**, ou laissez **Aucun (niveau supérieur)**. Consultez [Où apparaissent ces onglets](#where-these-tabs-appear).
   - **Visibilité** -- Qui peut voir cet onglet : **Tout le monde (y compris anonymes)**, **Utilisateurs connectés**, **Membres et personnel**, **Personnel uniquement**, **Membres de l'équipe de service**, ou **Groupes spécifiques...** (puis cochez les groupes sous **Sélectionner des groupes :**). Pour un onglet **Annuaire des membres**, cela ne contrôle que qui voit l'onglet lui-même ; qui peut ouvrir l'annuaire est défini par **Afficher dans l'annuaire** sur la page Portail membre (voir [Paramètres de l'annuaire des membres et de la messagerie](#member-directory--messaging-settings)).
3. Cliquez sur **Enregistrer l'onglet** pour l'ajouter à votre application (le bouton affiche **Enregistrement...** pendant le traitement), ou sur **Annuler** pour abandonner. Un onglet que vous déplacez dans un dossier ou hors de celui-ci est placé à la fin de sa nouvelle liste.

## Modifier un onglet existant

1. Cliquez sur l'icône de modification (crayon) d'un onglet dans la liste **Onglets de l'application**.
2. Mettez à jour le nom, l'icône, l'image, le type ou les paramètres de visibilité de l'onglet.
3. Cliquez sur **Enregistrer l'onglet** pour appliquer vos modifications. Pour supprimer l'onglet, cliquez sur **Supprimer l'onglet** en bas du formulaire et confirmez. Supprimer un dossier, ou changer le **Type d'onglet** d'un dossier en autre chose, remet ses onglets au niveau supérieur.

## Réorganiser les onglets

Vous pouvez modifier l'ordre dans lequel les onglets apparaissent dans l'application mobile. Utilisez les flèches **Monter** et **Descendre** de chaque onglet pour les réorganiser. Les onglets situés dans un dossier se déplacent au sein de ce dossier. L'ordre affiché sur cette page correspond à l'ordre que verront vos membres dans l'application.

:::info
Certains onglets peuvent apparaître automatiquement lorsque certaines conditions sont remplies -- par exemple, un onglet Diffusion en direct peut apparaître lorsqu'un flux est actif. Les onglets ajoutés manuellement vous donnent un contrôle total sur ce que voient vos membres à tout moment.
:::

:::tip
Gardez un nombre d'onglets raisonnable. Trois à cinq onglets conviennent à la plupart des églises. Trop d'onglets peuvent rendre la navigation confuse pour vos membres.
:::

## Thème de l'application {#app-theme}

**Mobile > Thème de l'application** (`/mobile/theme`) définit les couleurs utilisées par l'application B1, le portail membre et la borne d'enregistrement. Vous devez disposer de l'autorisation **Modifier les paramètres de l'église**.

1. Développez **Mode clair** ou **Mode sombre**.
2. Pour chaque couleur -- **Arrière-plan**, **Surface**, **Principale**, **Contraste principal** (texte sur les boutons et en-têtes de couleur principale), **Secondaire** et **Couleur du texte** -- cliquez sur le carré de couleur pour choisir une couleur, ou saisissez-la dans la case **Hex**. L'**Aperçu** ci-dessous montre un en-tête, une carte avec un texte secondaire, un bouton à côté d'un bouton **Désactivé**, et un **Onglet sélectionné** tel qu'il apparaît dans la barre d'onglets de l'application. Si une couleur est difficile à lire sur son arrière-plan (rapport de contraste inférieur à 4,5 pour 1), une note au-dessus de l'aperçu la signale, par exemple *Ajustez la couleur du texte ou son arrière-plan pour atteindre un rapport de contraste de 4,5 pour 1.* L'application elle-même remplace aussi, là où une couleur enregistrée serait trop difficile à lire sur son arrière-plan, par une couleur lisible (blanc, noir, ou une nuance plus foncée ou plus claire).
3. Cliquez sur **Enregistrer**.

Cliquez sur **Rétablir les valeurs par défaut** pour remettre les couleurs standard dans le formulaire, puis cliquez sur **Enregistrer** pour les conserver. Le thème **Personnalisé** de B1 Admin utilise aussi la couleur **Principale** du mode clair -- voir [Gérer votre profil](../profile/managing-profile.md). La borne B1 Checkin utilise toujours les couleurs du **Mode clair** -- voir [Affichage de la borne](../../b1-checkin/getting-started/kiosk-display.md#colors).

Pour styliser l'application mobile au-delà de ces couleurs, développez **CSS de l'application**, saisissez votre CSS et cliquez sur **Enregistrer**. Il ne s'applique qu'à l'intérieur de l'application mobile, pas sur votre site web ni sur la borne d'enregistrement. Le **CSS personnalisé** de votre site web (sous **Site web > Apparence**) ne s'applique pas dans l'application ; les styles de l'application vont donc ici. Commencez chaque règle par `.mobileAppRoot` (par exemple `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Videz la case et cliquez sur **Enregistrer** pour la supprimer. **Rétablir les valeurs par défaut** ne la vide pas.

Pour exécuter vos propres scripts dans l'application des membres, développez **JavaScript de l'application**. Tant que vous ne modifiez pas cette case et n'enregistrez pas, elle affiche le **HTML personnalisé** de votre site web (sous **Site web > Apparence**), et l'application continue de l'exécuter comme auparavant. Une fois la case modifiée et **Enregistrer** cliqué, l'application n'exécute que ce qui se trouve dans cette case et n'exécute plus le HTML personnalisé du site web ; les deux peuvent donc différer. Utilisez le même format que le HTML personnalisé, avec le code à l'intérieur de balises `<script>`. Il ne s'exécute que dans l'application des membres, pas sur votre site web. Si la case est vide, aucun script ne s'exécute dans l'application. Les scripts qui modifient les écrans de l'application dépendent de la façon dont ces écrans sont construits, ce qui peut changer à mesure que l'application évolue ; écrivez-les donc de manière à ne rien faire lorsqu'un élément est absent.

## Partager le lien d'installation {#sharing-the-install-link}

La page **Portail membre** (`/mobile/b1-mobile`) s'ouvre avec une case **Lien d'installation** contenant le lien de la page d'installation de l'application de votre église. Les membres l'ouvrent sur leur téléphone pour obtenir l'application.

1. Dans le menu de raccourcis, développez **Mobile** et cliquez sur **Portail membre**.
2. Dans la case **Lien d'installation** en haut, cliquez sur le lien pour ouvrir vous-même la page d'installation, ou cliquez sur **Copier** pour le copier (le bouton affiche brièvement **Copié**) et le coller dans un e-mail, un SMS ou une publication sur les réseaux sociaux.
3. Cliquez sur **Code QR** pour afficher un code QR pour le lien. Cliquez sur **Télécharger le PNG** pour l'enregistrer en image, ou cliquez sur l'icône de copie sous le code pour copier le lien. Cliquez sur **Fermer** lorsque vous avez terminé.

Toute personne qui scanne le code arrive sur la page d'installation de l'application de votre église.

:::tip
Placez le code QR dans votre bulletin ou sur une diapositive avant ou après le culte pour que les personnes puissent installer l'application sur-le-champ.
:::

## Paramètres de l'annuaire des membres et de la messagerie {#member-directory--messaging-settings}

L'élément **Portail membre** dans la même section Mobile (`/mobile/b1-mobile`, intitulé **Paramètres du portail**) regroupe les paramètres qui régissent l'annuaire des membres et la messagerie privée dans l'expérience B1.church. Vous devez disposer de l'autorisation **Modifier les paramètres de l'église**. Modifiez les paramètres ci-dessous puis cliquez sur **Enregistrer** en bas de la page :

- **Groupe d'approbation de l'annuaire** -- Le groupe qui examine les mises à jour de l'annuaire des membres, ainsi que les [demandes de suppression de compte](../profile/account-deletion.md), avant qu'elles ne prennent effet.
- **Afficher dans l'annuaire** -- Qui peut ouvrir l'annuaire des membres et qui y figure : **Administrateurs uniquement**, **Membres et au-dessus** (par défaut), **Participants réguliers et au-dessus** ou **Visiteurs et au-dessus**. Les personnes dont le statut d'adhésion est inférieur au niveau choisi ne voient pas l'annuaire et n'y figurent pas. **Administrateurs uniquement** ferme l'annuaire à tout le monde sauf au personnel disposant de l'autorisation Personnes > Voir (un statut d'adhésion Personnel seul ne suffit pas), qui peut toujours ouvrir l'annuaire et voir tout le monde, quel que soit ce paramètre. Les invités ne sont jamais inclus, car toute personne qui s'inscrit en ligne commence en tant qu'invité.
- **Le répertoire s'ouvre sur** -- Indique si le répertoire affiche d'abord les **Personnes** (par défaut) ou les **Ménages**. Les membres peuvent passer de l'un à l'autre.
- **Préférence de visibilité** -- Définit la valeur par défaut pour toute l'église, pour les membres qui n'ont pas encore choisi leur propre paramètre. **Adresse**, **Numéro de téléphone** et **E-mail** ont chacun leur liste déroulante (chacune commence sur **Membres**), avec les mêmes cinq niveaux disponibles partout où la visibilité est configurée :
  - **Tout le monde** -- visible par tous, y compris les visiteurs anonymes
  - **Membres** -- visible uniquement pour les personnes ayant une fiche Membre ou Personnel
  - **Groupes uniquement** -- visible uniquement pour les personnes qui partagent un groupe avec cette personne, ainsi que le personnel
  - **Mes responsables de groupe et le personnel** -- visible uniquement pour les responsables d'un groupe auquel cette personne appartient, ainsi que le personnel
  - **Personnel uniquement** -- visible uniquement pour le personnel (toute personne dont le statut d'adhésion est Personnel, ou qui dispose de l'autorisation Personnes > Voir), et pour la personne elle-même

  Le « personnel » dans ces niveaux désigne toute personne dont le statut d'adhésion est Personnel ou qui dispose de l'autorisation Personnes > Voir. Les modifications de groupe prennent effet immédiatement : une personne qui rejoint un groupe, ou qui en devient responsable, peut voir les détails **Groupes uniquement** ou **Mes responsables de groupe et le personnel** des membres de ce groupe, sans avoir à se déconnecter puis se reconnecter.

  Les membres peuvent remplacer ces valeurs par défaut pour leur propre fiche depuis l'onglet **Confidentialité** de leur profil dans la PWA B1.church -- voir [Modifier votre profil](/docs/b1-church/getting-started/me-page).
- **Âge minimum pour les messages privés** -- Une mesure de protection des enfants. B1 n'ouvrira **pas** de **nouvelle** conversation privée lorsqu'une des deux personnes est mineure en dessous de cet âge, selon sa date de naissance (le rôle dans le foyer sert de solution de repli lorsqu'aucune date de naissance n'est enregistrée). Les personnes en dessous de cet âge restent pleinement visibles dans l'annuaire -- seule la messagerie directe est bloquée, **dans les deux sens**, pour tout le monde, y compris le personnel. Les conversations de groupe et la messagerie avec les parents d'un enfant fonctionnent toujours. Les options sont Désactivé, 13, 16 ou 18 ; la valeur par défaut est **18**. Les conversations existantes ne sont pas affectées. Pour bloquer les messages privés d'une personne précise, quel que soit son âge, cochez **Désactiver les messages privés** dans le formulaire [Détails personnels](../people/adding-people.md#editing-details) de cette personne ; cela fonctionne même lorsque ce paramètre est désactivé.

:::tip
Comme la vérification de l'âge minimum repose sur les dates de naissance, assurez-vous que les dates de naissance sont renseignées pour les enfants de votre communauté. Ce paramètre fait partie de la même famille de mesures de protection des enfants que les [contrôles de sécurité de l'enregistrement](../attendance/checkin-safety.md).
:::

### Invitation à la connexion sur l'écran d'accueil {#home-screen-sign-in-prompt}

Les visiteurs qui ouvrent l'[écran d'accueil](/docs/b1-church/getting-started/navigating#home) de l'application sans se connecter voient une courte invitation -- par défaut, *« Connectez-vous pour voir vos groupes, vos dons et plus encore. »* -- à côté d'un bouton **Se connecter**. Les paramètres **Invitation à la connexion sur l'écran d'accueil** de la même page Portail membre (`/mobile/b1-mobile`) vous permettent de la modifier :

- **Afficher l'invitation à la connexion sur l'écran d'accueil** -- Désactivez ce paramètre pour masquer à la fois l'invitation et le bouton **Se connecter** de l'écran d'accueil. Les visiteurs peuvent toujours se connecter depuis le menu de l'application.
- **Texte de l'invitation à la connexion** -- Remplacez le texte par défaut par votre propre message (jusqu'à 150 caractères). Laissez vide pour utiliser le texte par défaut. Cette case est désactivée lorsque l'invitation est désactivée.

Cliquez sur **Enregistrer** pour appliquer. Un message **Enregistré** confirme la modification. L'enregistrement actualise les paramètres mis en cache de l'application, de sorte que la modification apparaît au prochain chargement de l'écran d'accueil.

### Instructions de demande d'événement {#event-request-instructions}

Les membres qui ouvrent **Demander un événement** dans l'application (voir [Demander des événements et des salles](../../b1-church/events/requesting-events.md)) voient une courte note en haut de la page. Par défaut, elle indique *« Le personnel approuvera chaque salle et chaque élément. »* Le paramètre **Page de demande d'événement** de la page Portail membre (`/mobile/b1-mobile`) vous permet de la remplacer :

- **Instructions de demande d'événement** -- Votre propre texte, jusqu'à 1 000 caractères, affiché à la place de la valeur par défaut. Utilisez-le pour les consignes de réservation, le préavis nécessaire ou les conditions que les membres acceptent en faisant une demande. Laissez vide pour conserver la phrase par défaut.

Cliquez sur **Enregistrer** pour appliquer. Les demandes elles-mêmes sont examinées dans le cadre des [Approbations du calendrier](../calendars/approvals.md).

### Tuiles de l'écran d'accueil {#home-screen-tiles}

Les onglets qui ont une photo (voir **Image** dans [Ajouter un nouvel onglet](#adding-a-new-tab)) apparaissent sur l'[écran d'accueil](/docs/b1-church/getting-started/navigating#home) de l'application sous forme de tuiles photo, dans une section intitulée du nom de votre église. Cela inclut un onglet Verset du jour, si vous lui donnez une photo. Les onglets avec photo apparaissent aussi dans la barre d'onglets.

Sur téléphone, les dispositions en grille et les onglets photo à l'intérieur d'un dossier affichent la photo 16:9 entière, comme l'aperçu dans B1 Admin. Les dispositions défilantes utilisent des vignettes légèrement plus étroites ; une petite partie est donc rognée à gauche et à droite. Les onglets présentés dans une liste ont une petite vignette carrée prise au centre de la photo.

Le paramètre **Tuiles de l'écran d'accueil** de la même page Portail membre (`/mobile/b1-mobile`) contrôle leur disposition. Choisissez une **Disposition** :

- **Grille** -- Deux tuiles par ligne (par défaut). Lorsque le nombre de tuiles est impair, la première tuile occupe toute la largeur.
- **Défilement horizontal** -- Une seule ligne de tuiles que les membres font défiler latéralement.
- **Défilement (automatique)** -- La même ligne défilante, mais qui avance aussi d'elle-même, en passant à une tuile environ toutes les quatre secondes et revenant à la première tuile après la dernière. Elle se met en pause lorsqu'un membre touche, survole ou tabule dans la ligne, puis reprend quelques secondes plus tard. Sur les appareils configurés pour réduire les animations, la ligne reste immobile et fonctionne comme **Défilement horizontal**.
- **Liste** -- Une liste avec une petite vignette photo à côté du nom de chaque onglet.
- **Grille et liste** -- Les trois premiers onglets avec photo en grille, la première tuile occupant toute la largeur, et les trois suivants listés en dessous avec une petite vignette à côté de chaque nom. Lorsqu'il y en a plus de trois, le titre de la section affiche un lien **Tout** qui ouvre la page **Plus** de l'application, listant chaque onglet.
- **Défilement (automatique) et liste** -- Chaque onglet avec photo dans la ligne à défilement automatique décrite ci-dessus, les trois premiers étant également listés en dessous, avec le même lien **Tout** lorsqu'il y en a plus de trois.

Dans les deux dispositions à défilement, lorsqu'il y a plus de tuiles que la largeur de l'écran ne peut en afficher, une rangée de points apparaît sous les tuiles, un point par tuile, le point de la tuile en cours étant plein. Les membres peuvent toucher un point pour aller directement à cette tuile.

Cliquez sur **Enregistrer** pour appliquer.

### Sections de l'écran d'accueil {#home-screen-sections}

Les membres connectés voient toujours leur propre historique de présence et leurs formulaires soumis sur la [page Moi](/docs/b1-church/getting-started/me-page). Les options **Sections de l'écran d'accueil** de la même page Portail membre (`/mobile/b1-mobile`) peuvent aussi les afficher sur l'écran d'accueil :

- **Afficher Ma présence sur l'accueil** -- Ajoute une section **Ma présence** indiquant combien de fois le membre a assisté au cours des 90 derniers jours, ses deux visites les plus récentes et un lien **Historique** vers sa liste complète de présences.
- **Afficher Mes formulaires sur l'accueil** -- Ajoute une section **Mes formulaires** avec les deux soumissions de formulaire les plus récentes du membre et un lien **Tous les formulaires**.

Les deux sont désactivées par défaut. Une section n'apparaît que pour les membres connectés qui ont au moins un élément à afficher.

- **Afficher les actualités sur l'accueil** -- Ajoute une section **Actualités** juste sous la salutation, qui affiche vos cinq derniers [articles de blog](../website/blog.md) publiés sous forme de cartes photo défilant d'elles-mêmes sur une ligne. Toucher une carte ouvre l'article complet dans l'application, et un lien **Toutes les actualités** répertorie vos articles récents (voir [Actualités](/docs/b1-church/content/news) pour la vue des membres). Une fois activée, **Seulement ces catégories** vous permet de cocher une ou plusieurs catégories de blog (par exemple, *Annonces* et *Événements*) afin que seuls les articles de ces catégories apparaissent ; choisissez **Tous les articles** pour décocher et tout afficher. Les actualités sont visibles par toute personne qui ouvre l'application, connectée ou non, car les articles de blog sont publics sur votre site web. Cette option est désactivée par défaut et n'apparaît que si vous avez au moins un article publié.

### Verset du jour {#verse-of-the-day}

Activez **Afficher le verset du jour sur une image à l'accueil** pour placer une image derrière le verset sur l'[écran d'accueil](/docs/b1-church/getting-started/navigating#home) de l'application, le verset apparaissant en blanc par-dessus. L'image change chaque jour pour accompagner le verset. Cette option est désactivée par défaut, ce qui affiche le verset en texte simple, et elle ne concerne que les applications dotées d'un onglet Verset du jour. Si l'image ne peut pas se charger, les membres voient le texte simple.

Activez **Ajouter le nom de l'église aux images partagées du Verset du jour** pour afficher le nom de votre église en bas de l'image du [Verset du jour](/docs/b1-church/content/verse-of-the-day) chaque fois qu'elle est partagée ou téléchargée depuis l'application ou votre site web. Cette option est désactivée par défaut.

Cliquez sur **Enregistrer** pour appliquer.

## Notifications push {#push-notifications}

**Mobile > Notifications push** (`/mobile/notifications`) envoie ou planifie une notification push aux personnes qui ont installé l'application B1 et activé les notifications. Vous avez besoin de **Modifier le contenu** pour envoyer à tout le monde, ou de **Modifier les membres du groupe** pour envoyer à un groupe.

1. Cliquez sur **Envoyer la notification**.
2. Choisissez le **Public** : **Tous ceux qui ont l'application**, ou l'un de vos groupes. B1 indique combien de personnes la notification atteindra et combien ont désactivé les notifications push ; vous êtes exclu de votre propre notification push.
3. Saisissez un **Titre** (jusqu'à 80 caractères) et un **Message** (jusqu'à 240 caractères), et éventuellement un **URL du lien ou du dépliant à ouvrir** (une adresse `https` ou un chemin dans l'application, comme `/groups`) et une **URL de l'image** (une adresse `https`), les mêmes champs qu'une [notification de groupe](../groups/group-members.md#sending-push-notifications-to-group-members). Un aperçu sous les champs montre comment la notification s'affichera.
4. Sous **Quand**, conservez **Envoyer maintenant**, ou choisissez **Planifier pour plus tard** et sélectionnez une heure d'**Envoi** future.
5. Cliquez sur **Envoyer la notification** (ou **Planifier la notification**).

La page liste les notifications **Planifiées** (avec **Modifier**, **Envoyer maintenant** et **Annuler** sur chacune ; lorsque vous modifiez l'une d'elles, vous pouvez changer son texte, ses liens et son heure, mais pas son **Public**, et le bouton affiche **Enregistrer les modifications**) ainsi que les notifications **Récentes** avec leur état, par exemple *Envoyée : 12 sur 15*, *Annulée* ou *Manquée (l'heure d'envoi est passée)*. Cliquez sur **Retirer** pour supprimer une notification terminée de la liste, ou sur **Tout effacer** pour retirer toutes les notifications envoyées, échouées et annulées. Les heures sont affichées dans le [fuseau horaire](./church-settings.md#time-zone) de votre église, ou celui de votre ordinateur si l'église n'en a pas défini. Les destinataires d'une notification planifiée sont recalculés au moment de l'envoi.

Une notification envoyée plus de 30 minutes après l'heure prévue est marquée *Manquée* et n'est pas envoyée ; une notification qui échoue trois fois affiche *Échec* avec l'erreur. Retirer une notification de la liste ne la retire pas des personnes qui l'ont déjà reçue. Lorsqu'une notification push n'a pas de lien, la toucher ouvre la liste des notifications de l'application pour une notification push à toute l'église, ou la page du groupe pour une notification de groupe. Les membres qui ont désactivé **Annonces de l'église** dans leurs [préférences de notification](../../b1-church/getting-started/notification-preferences.md) ne reçoivent pas ces notifications push, qu'elles soient destinées à tout le monde ou à un groupe.

## Où apparaissent ces onglets {#where-these-tabs-appear}

Les onglets que vous configurez ici s'affichent dans la **PWA B1.church** que vos membres installent depuis n'importe quelle page de `https://yourchurchname.b1.church`. Les modifications apportées sur cette page sont visibles la prochaine fois qu'un membre ouvre l'application.

Sur un téléphone, la barre d'onglets inférieure affiche **Accueil**, jusqu'à trois de vos onglets et **Plus** ; sur un ordinateur, l'en-tête affiche jusqu'à cinq onglets, autant qu'il en tient sur la fenêtre. Un onglet avec un **Libellé de navigation court** utilise ce libellé aux deux endroits. Les écrans intégrés (comme Sermons, Dons ou Groupes) obtiennent leurs emplacements en premier, et les onglets **Page interne** occupent les emplacements restants. Les onglets **URL externe** et **Verset du jour** n'obtiennent jamais d'emplacement. Chaque onglet, y compris ceux qui ne tiennent pas, est listé sur la page **Plus** de l'application.

Les onglets placés dans un onglet **Dossier** font exception : ils n'apparaissent que sur l'écran du dossier, que les membres ouvrent en touchant le dossier. Cet écran affiche chaque onglet ayant une image comme une bannière photo pleine largeur, les onglets sans image étant listés en dessous. Un dossier ne contenant aucun onglet visible par un membre lui est masqué. Consultez [Onglets de dossier](../../b1-church/getting-started/navigating.md#folder-tabs). Consultez [Navigation dans B1App](../../b1-church/getting-started/navigating.md) pour voir ce que voient les membres.

## Étapes suivantes

- [Paramètres de l'église](./church-settings.md) -- Configurer les informations et l'image de marque de votre église
- [Rôles et autorisations](./roles-permissions.md) -- Gérer les accès de votre équipe
- [Enregistrement](../attendance/check-in.md) -- La page **B1 CheckIn** : inscription des visiteurs par QR code, annonce d'enregistrement et thème de la borne
- [Étiquettes d'enregistrement](../attendance/labels.md) -- Concevoir les badges et les bons de retrait imprimés par la borne
- [Demander des événements et des salles](../../b1-church/events/requesting-events.md) -- Ce que voient les membres sur la page Demander un événement
