---
title: "Gérer les écrans"
description: "Vérifiez quels téléviseurs FreePlay sont en ligne et prêts pour dimanche, puis renommez les écrans, déplacez-les vers un autre calendrier ou synchronisez-les dans FreePlay Admin."
---

# Gérer les écrans

<div class="article-intro">

La page **Screens** de FreePlay Admin répertorie chaque téléviseur associé à votre église, avec ce qu'il diffuse actuellement et s'il est prêt pour dimanche. Chaque écran planifié suit un calendrier, et plusieurs écrans peuvent partager un même calendrier. Vous ajoutez et modifiez les calendriers sur la [page Calendars](./scheduling-the-calendar.md).

</div>

## Vidéo de formation

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Connectez-vous à FreePlay Admin sur [admin.freeplay.church](https://admin.freeplay.church)
- [Associez au moins un écran](./pairing-a-screen.md)

</div>

## La page Screens

En haut, trois chiffres vous donnent un aperçu rapide de l'état de vos écrans :

- **Online now** - Écrans qui se sont signalés au cours des 15 dernières minutes
- **Ready for Sunday** - Nombre d'écrans planifiés qui ont tout téléchargé jusqu'au dimanche à venir
- **Needs attention** - Écrans hors ligne ou dont des fichiers sont manquants, ou qui lisent un contenu plus ancien parce qu'un fournisseur n'a pas pu être joint. Ces derniers indiquent combien d'événements **n'ont pas pu être mis à jour**

Le sous-titre sous le titre de la page résume la situation, par exemple **4 screens · 2 calendars · First Church**.

Sous ce sous-titre, utilisez **Search screens** pour trouver un écran par son libellé, son calendrier ou ce qu'il diffuse. Les puces de filtre restreignent la liste à **All**, **Scheduled**, **Manual**, **Needs attention** ou à un seul calendrier. Basculez entre les vues **Table** et **Grid** à l'aide du bouton à droite ; FreePlay Admin mémorise votre choix dans ce navigateur.

Chaque écran affiche :

- **Label** - Le nom que vous lui avez donné, avec le modèle d'appareil et la version de FreePlay en dessous. Un écran associé sans libellé s'affiche **Unnamed screen**
- **Calendar** - Le calendrier suivi par un écran planifié. Les écrans manuels affichent **—**
- **Mode** - **Scheduled** ou **Manual**
- **Now playing** - Ce qui est affiché à l'écran en ce moment. Les écrans manuels affichent **Manual · controlled with TV remote**
- **Ready through** - La date jusqu'à laquelle l'écran a téléchargé son contenu. Si des fichiers n'ont pas été téléchargés, il affiche **N files missing** à la place. Un nouvel écran affiche **Waiting for first sync**, et les écrans manuels affichent **—**
- **Last seen** - Le moment où l'écran s'est signalé pour la dernière fois, par exemple **3 min ago**. Un écran qui ne s'est pas signalé depuis 15 minutes affiche **Offline · 3 hr ago**, et un écran qui ne s'est jamais connecté affiche **Never seen**

Utilisez **Present** (écrans planifiés uniquement) pour diffuser le calendrier de l'écran dans votre navigateur, ou **Edit** pour modifier ses paramètres. Cliquez sur le libellé pour ouvrir la page propre à l'écran.

## Le courriel du samedi {#the-saturday-email}

FreePlay peut vous envoyer un courriel le samedi lorsqu'un écran sur un calendrier n'est pas prêt pour le dimanche. Cette option est désactivée jusqu'à ce que vous l'activiez :

1. Sur la page **Screens**, cliquez sur **Saturday email**.
2. Activez **Send the email**.
3. Sous **Who gets it**, choisissez les personnes. Seules les personnes qui peuvent gérer les écrans sont listées.
4. Cliquez sur **Save**.

Rien n'est envoyé lorsque tous les écrans sont prêts.

## Consulter un écran

Cliquez sur le libellé d'un écran pour ouvrir sa page. À gauche :

- Le libellé de l'écran, le modèle d'appareil et la version de FreePlay, avec des pastilles pour son calendrier (par exemple **Lobby calendar**, qui ouvre ce calendrier) et son mode
- Une ligne d'état : **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, ou **N files missing · last seen ...**
- **Present in browser** (écrans planifiés uniquement) - Diffuser le calendrier de cet écran en plein écran dans votre navigateur, tel qu'il apparaîtrait sur le téléviseur. Voir [Présenter depuis un navigateur](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (écrans planifiés uniquement) - Demander au téléviseur de récupérer du contenu récent auprès des fournisseurs tiers connectés (comme des fichiers Dropbox ou Google Drive ajoutés récemment) lors de sa prochaine vérification de 5 minutes
- **Edit** - Modifier le libellé, le calendrier ou le mode
- **More** > **Unpair** - Déconnecter le téléviseur. Il revient alors à l'affichage d'un code d'association
- **Paired** - La date à laquelle le téléviseur a été associé

Le reste de la page comporte les sections suivantes :

- **Now and next** (écrans planifiés) - Ce qui est diffusé maintenant et jusqu'à quand, suivi d'un maximum de six éléments à venir dans les 7 prochains jours. Si rien n'est planifié, la page affiche la boucle par défaut et le moment où le prochain planning commence, ou **Nothing (screen is dark)**. Cliquez sur **Open Lobby calendar** (nommé d'après le calendrier de l'écran) pour y accéder
- **Manual mode** (écrans manuels) - Un rappel indiquant que quelqu'un choisit le contenu avec la télécommande, et que **Edit** fait passer l'écran en **Scheduled**
- **Downloads** (écrans planifiés) - **Ready through** suivi d'une date lorsque tout est téléchargé, ou un tableau des fichiers manquants. Un écran qui ne s'est pas encore signalé affiche **This screen hasn't reported its downloads yet**
- **Device** - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (la fréquence de vérification du téléviseur et la révision actuelle de son manifeste), **Storage** (utilisé et libre), **Last seen** et **Mode**
- **Recent** - Les dernières activités signalées par l'écran, jusqu'à dix entrées

:::tip
Si un écran affiche des fichiers manquants, vérifiez qu'il est en ligne et qu'il dispose d'espace de stockage libre. Le téléviseur télécharge lui-même les fichiers manquants lors de sa prochaine vérification.
:::

## Modifier un écran {#editing-a-screen}

1. Cliquez sur **Edit** à côté de l'écran, ou sur sa page.
2. Modifiez le **Label**, le **Calendar** ou le **Mode** (**Scheduled** ou **Manual**).
3. Cliquez sur **Save**.

Choisir un autre calendrier déplace l'écran vers celui-ci. Choisir **Manual** désactive le champ **Calendar**, car un écran manuel ne suit pas de calendrier. Vous pouvez aussi créer un calendrier depuis ce formulaire avec **＋ New calendar…** et un **New calendar name**.

## Articles connexes

- **[Associer un écran](./pairing-a-screen.md)** - Ajouter un nouveau téléviseur
- **[Planifier le calendrier](./scheduling-the-calendar.md)** - Ajouter des calendriers, définir ce que chacun diffuse et sa boucle par défaut
- **[Lecture planifiée sur le téléviseur](./scheduled-playback.md)** - Ce que signifie la date « Ready through » sur le téléviseur lui-même
