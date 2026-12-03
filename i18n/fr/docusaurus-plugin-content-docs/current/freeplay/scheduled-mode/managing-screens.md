---
title: "Gérer les écrans et les groupes"
description: "Vérifier les TV FreePlay en ligne et prêtes pour dimanche, modifier leurs réglages et créer des groupes partageant un calendrier dans FreePlay Admin."
---

# Gérer les écrans et les groupes

<div class="article-intro">

La page **Screens** (Écrans) de FreePlay Admin répertorie chaque téléviseur associé à votre église, avec ce qu'il diffuse actuellement et s'il est prêt pour le dimanche. Vous y gérez aussi les **screen groups** (groupes d'écrans). Les écrans d'un même groupe partagent un seul calendrier et une seule boucle par défaut.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Connectez-vous à FreePlay Admin sur [admin.freeplay.church](https://admin.freeplay.church)
- [Associez au moins un écran](./pairing-a-screen.md)

</div>

## La page Screens

En haut de la page, trois chiffres vous donnent un aperçu rapide de l'état :

- **Online now** (En ligne maintenant) — Écrans ayant envoyé un signal de présence au cours des 15 dernières minutes
- **Ready for Sunday** (Prêts pour dimanche) — Nombre d'écrans programmés dont tous les contenus sont téléchargés jusqu'à ce dimanche inclus
- **Needs attention** (Nécessite une attention) — Écrans hors ligne ou dont des fichiers sont manquants

Le sous-titre sous le titre de la page résume la situation, par exemple **4 screens in 2 groups · First Church** (4 écrans dans 2 groupes · First Church).

Ci-dessous, utilisez **Search screens** (Rechercher des écrans) pour trouver un écran par son libellé, son groupe ou ce qu'il diffuse. Les puces de filtre limitent la liste à **All** (Tous), **Scheduled** (Programmés), **Manual** (Manuels), **Needs attention** (Nécessite une attention) ou à un seul groupe. Basculez entre les vues **Table** (Tableau) et **Grid** (Grille) grâce au commutateur à droite ; FreePlay Admin mémorise votre choix dans ce navigateur.

Chaque écran affiche :

- Son **Label** (Libellé) — Le nom que vous lui avez donné, avec le modèle d'appareil et la version de FreePlay en dessous. Un écran associé sans libellé affiche **Unnamed screen** (Écran sans nom)
- Son **Group** (Groupe)
- Son **Mode** — **Scheduled** (Programmé) ou **Manual** (Manuel)
- **Now playing** (En cours de lecture) — Ce qui est affiché à l'écran en ce moment. Les écrans manuels affichent **Classroom · teacher presses Start** (Salle de classe · l'enseignant appuie sur Démarrer)
- **Ready through** (Prêt jusqu'au) — La date jusqu'à laquelle l'écran a tout téléchargé. Si des fichiers n'ont pas été téléchargés, il affiche **N files missing** (N fichiers manquants) à la place. Un nouvel écran affiche **Waiting for first sync** (En attente de la première synchronisation), et les écrans manuels affichent **n/a** (non applicable)
- **Last seen** (Vu pour la dernière fois) — Dernière fois que l'écran a envoyé un signal de présence, par exemple **3 min ago** (il y a 3 min). Un écran qui ne s'est pas manifesté depuis 15 minutes affiche **Offline** (Hors ligne), et un écran qui ne s'est jamais connecté affiche **Never seen** (Jamais vu)

Utilisez **Present** (Présenter, écrans programmés uniquement) pour lire le calendrier de l'écran dans votre navigateur, ou **Edit** (Modifier) pour changer ses paramètres. Cliquez sur le libellé pour ouvrir la page propre à l'écran.

## Afficher un écran

Cliquez sur le libellé d'un écran pour ouvrir sa page. À gauche :

- Le libellé de l'écran, le modèle d'appareil et la version de FreePlay, avec des pastilles pour son groupe et son mode
- Une ligne d'état : **Online · last seen 2 min ago** (En ligne · vu pour la dernière fois il y a 2 min), **Offline · last seen 3 hr ago** (Hors ligne · vu pour la dernière fois il y a 3 h) ou **N files missing · last seen ...** (N fichiers manquants · vu pour la dernière fois ...)
- **Present in browser** (Présenter dans le navigateur, écrans programmés uniquement) — Lit le calendrier de cet écran en plein écran dans votre navigateur, comme il apparaîtrait sur le téléviseur. Voir [Présenter depuis un navigateur](./scheduled-playback.md#presenting-from-a-browser)
- **Edit** (Modifier) — Change le libellé, le groupe ou le mode
- **More** (Plus) > **Unpair** (Dissocier) — Déconnecte le téléviseur. Il revient alors à l'affichage d'un code d'association
- **Paired** (Associé) — La date d'association du téléviseur

Le reste de la page comporte ces sections :

- **Now and next** (Maintenant et ensuite) (écrans programmés) — Ce qui est diffusé maintenant et jusqu'à quand, suivi d'au plus six éléments à venir dans les 7 prochains jours. S'il n'y a rien de programmé, il affiche la boucle par défaut et le début du prochain calendrier, ou **Nothing (screen is dark)** (Rien (l'écran est éteint)). Cliquez sur **Open calendar** (Ouvrir le calendrier) pour accéder au calendrier de ce groupe
- **Manual mode** (Mode manuel) (écrans manuels) — Un rappel indiquant que quelqu'un choisit le contenu avec la télécommande, et que **Edit** (Modifier) fait passer l'écran en **Scheduled** (Programmé)
- **Downloads** (Téléchargements) (écrans programmés) — **Ready through** (Prêt jusqu'au) une date où tout est téléchargé, ou un tableau des fichiers manquants. Un écran qui ne s'est pas encore manifesté affiche **This screen hasn't reported its downloads yet** (Cet écran n'a pas encore signalé ses téléchargements)
- **Device** (Appareil) — **Device ID** (ID de l'appareil), **Platform** (Plateforme), **Model** (Modèle), **App version** (Version de l'application), **IP address** (Adresse IP), **Polls** (Interrogations, fréquence à laquelle le téléviseur se manifeste), **Storage** (Stockage, utilisé et libre), **Last seen** (Vu pour la dernière fois) et **Mode**
- **Recent** (Récent) — Les dernières activités signalées par l'écran, jusqu'à dix entrées

:::tip
Si un écran affiche des fichiers manquants, assurez-vous qu'il est en ligne et dispose d'espace de stockage libre. Le téléviseur télécharge lui-même les fichiers manquants la prochaine fois qu'il envoie un signal de présence.
:::

## Modifier un écran

1. Cliquez sur **Edit** (Modifier) à côté de l'écran, ou sur sa page.
2. Modifiez le **Label** (Libellé), le **Group** (Groupe) ou le **Mode** (**Scheduled** (Programmé) ou **Manual** (Manuel)).
3. Cliquez sur **Save** (Enregistrer).

Déplacer un écran vers un autre groupe le fait passer au calendrier de ce groupe. Choisir **Manual** (Manuel) désactive le champ **Group** (Groupe), car un écran manuel ne suit aucun calendrier. Vous pouvez aussi créer un groupe ici avec **＋ New group…** (Nouveau groupe…).

## Groupes d'écrans {#screen-groups}

Un groupe d'écrans est un ensemble d'écrans qui diffusent la même chose au même moment, comme « Hall » ou « Espace enfants ». Chaque groupe possède son propre calendrier et peut avoir une **default loop** (boucle par défaut) qui se lance lorsque rien n'est programmé.

Pour gérer les groupes, cliquez sur **Groups** (Groupes) en haut de la page **Screens**. La liste **Screen groups** (Groupes d'écrans) indique le **Name** (Nom) de chaque groupe, le nombre d'**Screens** (Écrans) qu'il contient et sa **Default loop** (boucle par défaut), ou **None — screen goes dark** (Aucune — l'écran s'éteint). Cliquez sur **Screens** (Écrans) pour revenir.

### Ajouter un groupe

1. Dans la vue **Screen groups**, cliquez sur **Add group** (Ajouter un groupe).
2. Saisissez un **Name** (Nom), par exemple « Hall ».
3. Choisissez une playlist pour la **Default loop** (Boucle par défaut), ou laissez **None — screen goes dark** (Aucune — l'écran s'éteint).
4. Cliquez sur **Save** (Enregistrer).

Vous pouvez aussi créer un groupe pendant l'association d'un écran en choisissant **＋ New group…** (Nouveau groupe…) dans le champ **Group** (Groupe).

### Modifier ou supprimer un groupe

1. Cliquez sur **Edit** (Modifier) à côté du groupe.
2. Modifiez le nom ou la boucle par défaut, puis cliquez sur **Save** (Enregistrer).
3. Pour supprimer le groupe, cliquez sur **Delete** (Supprimer) et confirmez.

:::warning
Supprimer un groupe supprime aussi son calendrier. Les écrans de ce groupe s'éteignent jusqu'à ce que vous les déplaciez vers un autre groupe.
:::

## Articles associés

- **[Associer un écran](./pairing-a-screen.md)** - Ajouter un nouveau téléviseur
- **[Programmer le calendrier](./scheduling-the-calendar.md)** - Définir ce que diffuse chaque groupe et sa boucle par défaut
- **[Lecture programmée sur le téléviseur](./scheduled-playback.md)** - Ce que signifie la date « Ready through » sur le téléviseur lui-même
