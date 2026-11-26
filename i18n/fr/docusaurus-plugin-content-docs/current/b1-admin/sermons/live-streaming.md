---
title: "Horaires de diffusion en direct et configuration dans B1 Admin"
sidebar_label: "Diffusion en direct"
description: "Planifiez des services de diffusion en direct hebdomadaires ou ponctuels, réglez le moment d'activation du clavardage et de la vidéo, choisissez le contenu diffusé, connectez une chaîne YouTube et résolvez les problèmes d'intégration dans B1 Admin."
---

# Diffusion en direct

<div class="article-intro">

La page Horaires de diffusion en direct vous permet de configurer le calendrier de diffusion de votre église et l'expérience des spectateurs autour de chaque service. Définissez des services hebdomadaires récurrents ou des événements ponctuels, choisissez le moment où le clavardage s'ouvre et se ferme, démarrez la vidéo en avance pour un compte à rebours, et choisissez la prédication ou l'URL en direct à diffuser. Les onglets affichés à côté de la diffusion se règlent sur la page [Paramètres de diffusion](./stream-settings.md) distincte.

</div>

## Vidéo de formation {#training-video}

<YouTube id="tpEY-sEYW6A" title="Configurer la diffusion en direct dans B1" next="Personnaliser l'application membre de votre église dans B1" nextUrl="/docs/b1-admin/settings/mobile-app" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Ayez à portée de main l'identifiant de votre chaîne YouTube si vous prévoyez d'utiliser la diffusion en direct automatisée
- Ajoutez au moins une [prédication](./managing-sermons.md) ou une URL de diffusion en direct permanente pour servir de source à votre diffusion

</div>

La diffusion en direct se gère depuis deux pages de la section **Prédications** du menu de navigation rapide : **Horaires de diffusion en direct** (**/sermons/times**) pour votre calendrier, et **Paramètres** (**/sermons/settings**) pour les onglets de votre page de diffusion.

## Gérer les services {#managing-services}

### Consulter vos services {#viewing-your-services}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Prédications** et cliquez sur **Horaires de diffusion en direct**.
2. Vos services sont listés dans un tableau comportant les colonnes **Service** (le nom, avec un repère **Hebdomadaire** pour les services récurrents), **Heure**, **Fournisseur** et **Durée**. Les colonnes fournisseur et durée sont indicatives : chaque service affiche **YouTube Live** et **60 min**, et aucune ne peut être modifiée dans le formulaire ; ce qui est réellement diffusé est défini par la liste déroulante **Prédication** décrite ci-dessous.
3. Survolez une ligne et cliquez sur l'icône de modification pour changer un service. Si vous n'en avez encore aucun, la page indique « Aucun service pour l'instant. Ajoutez-en un pour planifier votre diffusion en direct. »

### Ajouter un service {#adding-a-service}

1. Cliquez sur le bouton **Ajouter un service** en haut de la page. Le formulaire **Ajouter un nouveau service** remplace le tableau.
2. Sous **Informations de base**, saisissez un **nom de service** (par exemple, « Dimanche matin »). Les nouveaux services commencent par « Dimanche matin ». Le nom est obligatoire.
3. Définissez l'**heure du service** -- choisissez la date et l'heure de début de votre service. Les nouveaux services commencent à 9 h 00 le dimanche suivant, dans le fuseau horaire de votre ordinateur. L'heure est obligatoire.
4. Réglez **Récurrence hebdomadaire** sur **Oui** (**Hebdomadaire**) pour les services hebdomadaires réguliers, ou sur **Non** (**Ponctuel**) pour un événement ponctuel.

### Configurer le clavardage et la vidéo {#configuring-chat-and-video-settings}

5. Sous **Paramètres du clavardage**, définissez **Activer le clavardage - minutes avant** et **Activer le clavardage - minutes après** -- le nombre de minutes avant et après le service pendant lesquelles le clavardage doit être activé (10 chacune pour un nouveau service). Cela permet aux visiteurs de commencer à discuter avant le service et de continuer après. L'heure affichée à côté de chaque case indique quand le clavardage s'ouvre et se ferme.
6. Sous **Paramètres vidéo**, définissez **Démarrer la vidéo en avance** (« Facultatif : pour les vidéos de compte à rebours ou le contenu avant le service ») -- le nombre de minutes d'avance avec lequel démarrer le flux vidéo (10 pour un nouveau service). L'heure affichée à côté indique quand la vidéo commencera. Le clavardage s'ouvre ce nombre de minutes *avant* le début anticipé de la vidéo ; l'heure affichée à côté du réglage des minutes avant le clavardage tient donc compte des deux valeurs. Par exemple, pour un service à 10 h avec 15 minutes de clavardage avant et un démarrage anticipé de 5 minutes, le clavardage s'ouvre à 9 h 40.
7. Choisissez le contenu à diffuser dans la liste déroulante **Prédication** :
   - **Dernière prédication** (**Automatique**) -- Diffuse automatiquement la prédication de votre bibliothèque dont la **Date de publication** est la plus récente, de sorte qu'un service hebdomadaire présente toujours le message le plus récent sans modifier le service.
   - Vos [URL de diffusion en direct permanentes](#setting-up-your-youtube-live-stream), listées ensuite -- chacune diffuse le direct en cours de votre chaîne YouTube, à partir de votre identifiant de chaîne. Une nouvelle URL s'appelle **Service en direct actuel** à moins que vous ne la renommiez.
   - Sous une ligne de séparation, toute prédication précise que vous avez déjà enregistrée.
8. Cliquez sur **Enregistrer** pour planifier votre service, ou sur **Annuler** pour fermer le formulaire. Si le nom ou l'heure manque, une boîte « Veuillez corriger les erreurs suivantes : » indique ce qu'il faut corriger.

Pour supprimer un service, modifiez-le, cliquez sur **Supprimer** et confirmez « Êtes-vous sûr de vouloir supprimer ce service ? ».

:::info
Un service récurrent passe à la semaine suivante une fois qu'il est passé, en restant à la même heure locale lors du début ou de la fin de l'heure d'été. Un service ponctuel est retiré automatiquement de la liste environ six heures après son heure de début ; il n'y a donc rien à nettoyer après un événement spécial. Vous pouvez ajouter autant de services que nécessaire ; les visiteurs voient le prochain service planifié lorsqu'ils consultent votre page de diffusion.
:::

:::tip
Si la prédication précise vers laquelle pointe un service est supprimée plus tard, le service revient à la diffusion de la dernière prédication au lieu de n'afficher rien.
:::

## Paramètres de la page de diffusion {#streaming-page-settings}

Les onglets affichés à côté de votre diffusion en direct -- les onglets intégrés **Clavardage** et **Prière**, et vos propres liens **URL externe** -- se gèrent sur la page **Paramètres** sous **Prédications**. Voir [Paramètres de diffusion](./stream-settings.md) pour ajouter, réordonner et supprimer des onglets.

### Prévisualiser votre diffusion {#previewing-your-stream}

Sur la page **Horaires de diffusion en direct**, cliquez sur **Voir votre diffusion** en haut de la page pour ouvrir votre page de diffusion publique (`https://yourchurch.b1.church/stream`) dans un nouvel onglet du navigateur et voir exactement son apparence pour les visiteurs, y compris votre logo, vos horaires de service et les onglets configurés. Voir [Diffusion en direct (membres)](../../b1-church/content/live-streaming.md) pour le point de vue des spectateurs.

## Configurer votre diffusion YouTube en direct {#setting-up-your-youtube-live-stream}

Pour connecter votre chaîne YouTube à la diffusion en direct automatique :

1. Allez dans **Prédications**, cliquez sur **Ajouter une prédication**, puis sélectionnez **Ajouter une URL de diffusion en direct permanente**. Le formulaire **Modifier l'URL de diffusion en direct permanente** s'ouvre.
2. Le **fournisseur vidéo** est **Diffusion YouTube en direct actuelle** par défaut. Saisissez votre **identifiant de chaîne YouTube** (et non l'URL de votre chaîne ; cliquez sur **Obtenir votre identifiant de chaîne** pour obtenir de l'aide).
3. Le titre commence par **Service en direct actuel**. Modifiez-le si vous le souhaitez, ajoutez une description, puis cliquez sur **Enregistrer**. Les URL de diffusion en direct permanentes n'ont ni playlist ni date de publication, et elles sont exclues de votre flux de balado, car elles pointent vers un lecteur en direct plutôt que vers un fichier média.
4. Dans **Horaires de diffusion en direct**, créez un service et sélectionnez votre URL de diffusion en direct permanente dans la liste déroulante **Prédication**.

:::tip
Pour trouver l'identifiant de votre chaîne YouTube, ouvrez YouTube Studio, allez dans **Paramètres > Chaîne > Paramètres avancés** et copiez la valeur **Identifiant de chaîne** (elle commence par `UC`).
:::

## Personnaliser les couleurs et le logo {#customizing-colors-and-logo}

Votre page de diffusion en direct utilise les paramètres d'[apparence](../website/appearance.md) de votre site web :

- La **couleur d'accent claire** avec un texte foncé est utilisée pour l'en-tête.
- La **couleur d'accent foncée** avec un texte clair est utilisée pour la barre latérale.
- Votre **logo pour fond clair** apparaît sur la page de diffusion. Utilisez une image au fond transparent et au format 4:1.

Pour modifier ces éléments, allez dans **Site web** puis **Apparence** et mettez à jour vos paramètres de [palette de couleurs](../website/appearance.md#color-palette) et de [logo](../website/appearance.md#logo-and-branding).

## Ajouter des animateurs de diffusion {#adding-streaming-hosts}

Pour donner aux membres de l'équipe l'accès au clavardage réservé aux animateurs, en plus du clavardage public :

1. Dans le menu de navigation rapide, choisissez **Paramètres > Rôles**.
2. Cliquez sur **Ajouter un rôle** et sélectionnez **Ajouter un rôle personnalisé**.
3. Nommez le rôle « Animateur de diffusion » et cliquez sur **Enregistrer**.
4. Cliquez sur le nouveau rôle, puis recherchez des personnes dans sa liste de membres et ajoutez-les (voir [Ajouter des utilisateurs à un rôle](../settings/roles-permissions.md#adding-users-to-a-role)).
5. Faites défiler jusqu'à **Modifier les autorisations**, développez la section **Contenu** et cochez **Clavardage des animateurs**.

Lorsque les animateurs se connectent à la page de diffusion en direct, un onglet privé **Clavardage des animateurs** apparaît à côté du clavardage public, pour les échanges réservés au personnel pendant la diffusion. Le rôle **Administrateur de contenu** prêt à l'emploi comprend déjà le **Clavardage des animateurs**, ainsi que **Modifier les services** et **Modifier le contenu**.

:::info
Pour plus de détails sur la création de rôles et la gestion des autorisations, voir [Rôles et autorisations](../settings/roles-permissions.md).
:::

## Dépannage {#troubleshooting}

Si votre diffusion YouTube automatisée ne s'affiche pas correctement avec l'option « Diffusion YouTube en direct actuelle » et votre identifiant de chaîne, essayez les étapes suivantes :

**Symptômes :**
- L'intégration de la diffusion affiche « Vidéo indisponible »
- La page se charge mais aucune vidéo n'apparaît
- Les intégrations YouTube directes fonctionnent, mais la diffusion automatique de la chaîne ne fonctionne pas

**Solution :**
Vérifiez votre chaîne YouTube pour repérer d'anciennes diffusions en direct ou des diffusions à venir programmées, puis supprimez-les :

1. Accédez à votre YouTube Studio.
2. Allez dans **Contenu** puis **Direct**.
3. Repérez les anciens directs programmés ou les diffusions à venir.
4. Supprimez ces anciens directs ou diffusions programmées.
5. Testez à nouveau votre page de diffusion en direct.

:::warning
L'intégration automatique de la diffusion en direct de la chaîne YouTube peut être bloquée lorsque votre chaîne contient plusieurs diffusions en direct programmées ou passées. Les supprimer permet à YouTube d'identifier correctement votre diffusion en cours et de la diffuser.
:::

**Autres exigences :**
- Votre diffusion en direct doit être **Publique** (et non Non répertoriée ou Privée).
- L'intégration doit être autorisée dans les paramètres de diffusion de votre chaîne YouTube.
- Assurez-vous d'utiliser le fournisseur **Diffusion YouTube en direct actuelle** (avec l'identifiant de chaîne), et non le fournisseur **YouTube** (avec l'identifiant de vidéo).

## Articles connexes {#related-articles}

- [Paramètres de diffusion](./stream-settings.md) -- Choisir les onglets affichés à côté de votre diffusion
- [Gérer les prédications](./managing-sermons.md) -- Ajouter des prédications à votre bibliothèque
- [Playlists](./playlists.md) -- Organiser les prédications en séries
- [Diffusion en direct (membres)](../../b1-church/content/live-streaming.md) -- Ce que voient les spectateurs
