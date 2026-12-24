---
title: "Planifier le calendrier"
description: "Ajoutez des calendriers dans FreePlay Admin, associez-leur des écrans et planifiez des événements hebdomadaires ou uniques qui diffusent des listes de lecture, des plans de service ou des dossiers de fournisseur, avec une boucle par défaut entre les événements."
---

# Planifier le calendrier

<div class="article-intro">

La page **Calendars** de FreePlay Admin détermine ce que vos écrans diffusent et à quel moment. Chaque calendrier est un planning hebdomadaire, généralement destiné à un seul lieu, comme le hall d'accueil ou l'espace enfants, et chaque écran associé diffuse ce qui figure dans ce calendrier. Ajoutez un événement pour une liste de lecture, un plan de service ou un dossier de fournisseur, et réglez-le pour qu'il se répète chaque semaine ou ne soit diffusé qu'une fois. Entre les événements, la boucle par défaut du calendrier est diffusée.

</div>

## Vidéo de formation

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Connectez-vous à FreePlay Admin sur [admin.freeplay.church](https://admin.freeplay.church)
- [Créez une liste de lecture](./building-playlists.md), ou configurez un type de planning dans B1 Admin

</div>

## Ajouter un calendrier

1. Accédez à **Calendars**.
2. Si vous n'avez pas encore de calendrier, cliquez sur **Add calendar**. Sinon, cliquez sur l'onglet **Add calendar** placé à la fin des onglets de calendriers.
3. Saisissez un **Name**, généralement un lieu, comme « Lobby » ou « Kids Wing ».
4. Choisissez une liste de lecture pour la **Default loop**, ou laissez **None — screens go dark** (aucun : les écrans s'éteignent). La boucle par défaut est diffusée lorsque rien n'est planifié.
5. Cliquez sur **Add calendar**.

Vous pouvez aussi ajouter un calendrier pendant l'association ou la modification d'un écran en choisissant **＋ New calendar…** dans le champ **Calendar**, ou en choisissant **Add calendar** dans la palette de commandes (**Ctrl+K** ou **⌘K**).

:::info
Les calendriers s'appelaient auparavant **screen groups** et étaient gérés depuis une vue **Groups** de la page **Screens**. Chaque groupe est désormais un calendrier de la page **Calendars**, avec les mêmes écrans, la même planification et la même boucle par défaut. Les anciens liens vers le calendrier ou la vue des groupes ouvrent la page **Calendars**.
:::

## Lire un calendrier

1. Accédez à **Calendars**.
2. Sélectionnez un calendrier dans les onglets en haut.
3. Sous les onglets, un résumé affiche :
   - **Screens on this calendar** - Chaque écran associé à ce calendrier. Cliquez sur l'un d'eux pour l'ouvrir. S'il n'y en a aucun, cliquez sur **Pair a screen** pour ouvrir le formulaire d'association avec ce calendrier déjà sélectionné
   - **Between events** - **Plays** suivi du nom de la boucle par défaut, ou **Screens go dark**. Cliquez sur **Change** ou **Set a default loop** pour en choisir une
   - **Sync screens** - Affiché lorsque des écrans sont associés au calendrier. Voir [Comment les écrans prennent en compte les modifications](#how-screens-pick-up-changes)
   - **Settings** - Renommer le calendrier, modifier sa boucle par défaut ou le supprimer
4. La vue semaine va du lundi au dimanche, par tranches d'une demi-heure, de 6 h à 22 h. Si un événement commence plus tôt ou se termine plus tard, la grille s'agrandit pour l'afficher. Une ligne rouge indique l'heure actuelle, et la colonne du jour est mise en évidence.
5. Utilisez les flèches pour passer à la semaine précédente ou suivante, ou cliquez sur **Today** pour revenir à la semaine en cours.

Le sous-titre de la page indique le fuseau horaire utilisé pour le calendrier. Les événements suivent le fuseau horaire de votre église, que vous définissez dans B1 Admin sous [Informations sur l'église](../../b1-admin/settings/church-settings.md#time-zone). Si votre église n'a pas de fuseau horaire défini, FreePlay utilise celui de votre campus. Le calendrier et vos téléviseurs utilisent le même fuseau horaire : un bloc placé à 9 h 00 dans le calendrier est donc diffusé à 9 h 00 sur l'écran, même si l'ordinateur est réglé sur un autre fuseau horaire.

Les événements sont codés par couleur selon leur type. Une légende explique les couleurs :

- **Default loop** - Fond hachuré, affiché derrière tout le reste lorsque le calendrier dispose d'une boucle par défaut
- **Playlist** (liste de lecture)
- **Service plan** (plan de service)
- **Provider folder** (dossier de fournisseur)

Chaque bloc affiche son nom ; les blocs les plus hauts affichent aussi les horaires, la répétition (**weekly** ou **once**) et ce qui se passe lorsque le contenu se termine plus tôt. Les dossiers de fournisseur affichent le nom du dossier.

## Ajouter un événement

Il existe trois façons de créer un nouvel événement :

- Cliquez sur un emplacement vide du calendrier. Le formulaire s'ouvre avec ce jour et cette demi-heure comme **Start**, et une **End** à une heure plus tard.
- Cliquez sur **Add event** dans l'en-tête. Le formulaire s'ouvre pour aujourd'hui, de 9 h 00 à 10 h 00.
- Choisissez **Add calendar event** dans la palette de commandes (**Ctrl+K** ou **⌘K**).

Le titre du formulaire indique le calendrier, par exemple **Add event · Lobby**. La première liste de lecture est présélectionnée, le jour de la semaine cliqué est activé, et **Loop until the end time** est sélectionné.

Remplissez ensuite le formulaire :

1. **Play** - Choisissez ce qui doit être diffusé :
   - **Playlists** - Toute liste de lecture que vous avez créée
   - **Service plans** - Un type de planning de B1 Admin, marqué **(current plan)**. L'écran diffuse le plan de la semaine pour ce type de planning, y compris les leçons GO! Curriculum (y compris celles personnalisées), qui utilisent l'identifiant Go lié au ministère du type de planning
   - **Provider folder…** - Ouvre **Choose a provider folder**. Parcourez jusqu'à un dossier et cliquez sur **Use this folder**. Pour choisir un autre dossier plus tard, cliquez sur **Change**
2. **Repeats every week on** - Sélectionnez les jours de la semaine où cet événement doit être diffusé. Pour une date unique, activez **One time only** (le titre devient **Happens once**) et choisissez la **Date**.
3. **Start** et **End** - Les heures de début et de fin, par pas de 5 minutes. Si l'heure de fin est antérieure à l'heure de début, l'événement se poursuit après minuit jusqu'au lendemain, et le formulaire affiche **Runs past midnight into the next day.**
4. **How it plays** - Comment les diapositives avancent et ce qui se passe lorsque le contenu se termine :
   - **Loop until the end time** - Recommence depuis le début. Idéal pour les affichages en boucle, les annonces et les compte à rebours
   - **Teacher paced** - Les diapositives attendent la télécommande de l'enseignant. La leçon reste affichée au-delà de l'heure de fin jusqu'à la dernière diapositive
   - **Play once, then go back to the default loop**
5. Pour les événements récurrents, définissez **Starts** à la première date. Sous **Ends**, choisissez **Never** ou **On date** et saisissez une **End date**.
6. Cliquez sur **Save**.

:::info
**Teacher paced** remplace l'ancienne option « hold the last slide ». Les événements enregistrés avec cette option sont désormais diffusés en mode teacher paced.
:::

Si quelque chose manque, le formulaire indique ce qu'il faut corriger, par exemple **Pick at least one day, or turn on One time only.** ou **End time can't be the same as start time.**

## Modifier ou supprimer un événement

1. Cliquez sur le bloc de l'événement dans le calendrier. Le formulaire **Edit event** s'ouvre.
2. Modifiez un champ puis cliquez sur **Save**, ou cliquez sur **Delete** pour supprimer l'événement.
3. Pour un événement qui se répète, FreePlay Admin vous demande si vous voulez supprimer cet événement, ou modifier ce qui est lu, ses horaires ou sa lecture, pour **This week only** ou **Every week**. Les modifications de ses jours ou de ses dates s'appliquent toujours à l'événement entier.

## Événements qui se chevauchent

Si deux événements se chevauchent, le formulaire affiche un avertissement : **Overlaps another event. The one that starts later wins.** Pendant que l'événement le plus tardif est en cours, les écrans le diffusent. Lorsqu'il se termine, les écrans reviennent à l'événement précédent s'il est toujours en cours.

## Renommer ou supprimer un calendrier

1. Sélectionnez l'onglet du calendrier et cliquez sur **Settings**. La boîte de dialogue **Calendar settings** s'ouvre.
2. Modifiez le **Name** ou la **Default loop**, puis cliquez sur **Save**.
3. Pour supprimer le calendrier, cliquez sur **Delete** puis confirmez.

:::warning
La suppression d'un calendrier supprime également ses événements. Les écrans qui lui sont associés s'éteignent jusqu'à ce que vous les déplaciez vers un autre calendrier. La confirmation indique combien d'écrans sont concernés.
:::

Pour déplacer un écran vers un autre calendrier, modifiez l'écran. Voir [Modifier un écran](./managing-screens.md#editing-a-screen).

## Comment les écrans prennent en compte les modifications {#how-screens-pick-up-changes}

Les écrans associés téléchargent tout ce qui est planifié pour les 7 prochains jours. Ils vérifient dans FreePlay Admin les modifications de calendrier, de liste de lecture et de plan environ toutes les 5 minutes. Le contenu des fournisseurs tiers connectés est actualisé à chaque démarrage ou réveil de FreePlay, toutes les 15 minutes pendant la diffusion active d'un dossier de fournisseur planifié (comme un dossier de signalétique Dropbox ou Google Drive), et toutes les 4 heures lorsque l'écran est inactif ou diffuse des listes de lecture ou des plans.

Pour récupérer plus tôt le nouveau contenu d'un fournisseur, cliquez sur **Sync screens** dans le calendrier. Chaque écran du calendrier vérifie la présence de nouveau contenu dans les 5 minutes. Pour synchroniser un seul écran, cliquez sur **Sync now** sur sa page. Vous n'avez pas besoin de toucher au téléviseur après avoir modifié le calendrier. Pour savoir quand un écran dispose de tout ce dont il a besoin, consultez **Ready through** sur la [page Screens](./managing-screens.md).

## Articles connexes

- **[Créer des listes de lecture](./building-playlists.md)** - Créez les listes de lecture que vous planifiez
- **[Associer un écran](./pairing-a-screen.md)** - Associez un téléviseur à un calendrier
- **[Lecture planifiée sur le téléviseur](./scheduled-playback.md)** - Fonctionnement des leçons teacher paced et de la télécommande sur le téléviseur
- **[Gérer les écrans](./managing-screens.md)** - Déplacer un écran vers un autre calendrier et vérifier ses téléchargements
- **[Ne garder qu'une partie de chaque leçon](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Réduire chaque leçon planifiée d'un type de planning aux seules parties diffusées dans votre salle
