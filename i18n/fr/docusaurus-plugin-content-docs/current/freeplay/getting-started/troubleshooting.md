---
title: "Dépannage de FreePlay"
description: "Résolvez les problèmes courants de l'application TV FreePlay : un écran Hors ligne, une vidéo qui ne se lance pas, un code d'association ou de connexion expiré, un dossier vide, ou une TV qui a perdu son horaire."
---

# Dépannage de FreePlay

<div class="article-intro">

La plupart des problèmes de FreePlay se résument à la connexion Internet, à un code expiré ou à un fichier qui ne s'est pas téléchargé. Cette page répertorie les messages que vous pouvez voir sur le téléviseur, ce que chacun signifie et ce qu'il faut faire.

</div>

## Le téléviseur affiche « Vous êtes hors ligne » {#the-tv-says-youre-offline}

Cet écran apparaît dans le [mode Plan](../plan-mode/index.md) lorsque FreePlay ne peut pas accéder à Internet pour charger le plan actuel, ou lorsque le chargement prend plus de quelques secondes.

- Si le plan a été téléchargé plus tôt, l'écran indique **Vous pouvez encore lire ce qui a été téléchargé à l'avance.** Appuyez sur **Lire le contenu téléchargé** pour le lire depuis le stockage.
- Si rien n'a été téléchargé, il indique **Rien n'a encore été téléchargé pour une lecture hors ligne. Veuillez vérifier votre connexion et réessayer.** Reconnectez le téléviseur au Wi-Fi, puis appuyez sur **Retour** pour revenir à l'application et ouvrir de nouveau **Plan du jour** depuis la barre latérale.

:::tip
Téléchargez le contenu de la semaine lorsque le bâtiment dispose d'une bonne connexion. Tout ce que vous téléchargez se lit sans Internet le dimanche. Voir [Téléchargements et stockage](./downloads-and-storage.md).
:::

## « Impossible de se connecter à ... » {#cant-connect}

Lorsque vous ouvrez un fournisseur qui ne répond pas, le téléviseur affiche **Impossible de se connecter à (provider)** et **Vérifiez la connexion Internet de ce téléviseur. Si les autres applications fonctionnent, (provider) est peut-être en panne. Réessayez dans quelques minutes.**

- Sélectionnez **Réessayer** une fois la connexion rétablie.
- Sélectionnez **Ouvrir les téléchargements** pour lire un contenu déjà enregistré sur le téléviseur. Ce bouton n'apparaît que lorsque le téléviseur dispose de téléchargements.

Une leçon déjà téléchargée s'ouvre toujours depuis le stockage du téléviseur.

Sur un [téléviseur associé à un calendrier](../scheduled-mode/scheduled-playback.md), le message est **Impossible de se connecter pour charger ce qui est programmé en ce moment. Ce téléviseur continuera d'essayer.** Vous n'avez rien à appuyer ; il reprend dès que la connexion revient.

## « Impossible de vérifier la présence d'un plan plus récent » {#couldnt-check-for-a-newer-plan}

Le téléviseur n'a pas pu joindre le plan ; il propose donc celui qui est déjà enregistré. Vous pouvez lire ce plan normalement. Il peut ne pas inclure les modifications apportées depuis la dernière vérification du téléviseur.

## Certains fichiers n'ont pas été téléchargés {#some-files-didnt-download}

Lorsque des fichiers ne parviennent pas à se télécharger, l'écran du plan ou du contenu indique combien. Sélectionnez **Réessayer le téléchargement** pour les télécharger à nouveau, ou **Lire quand même** pour commencer maintenant. Les fichiers manquants sont diffusés en continu ; ils ont donc besoin d'une connexion.

## « Échec du chargement de la vidéo » ou « Échec du chargement de l'image » {#video-failed-to-load-or-image-failed-to-load}

Pendant la lecture, un fichier qui ne s'ouvre pas affiche ce message avec **Passage à l'élément suivant...** pendant quelques secondes, puis FreePlay passe tout seul à la suite. Une vidéo qui ne démarre pas dans les 15 secondes est traitée de la même façon.

- **Une image téléchargée qui échoue** est supprimée du stockage afin que le prochain téléchargement récupère une copie fraîche. Téléchargez de nouveau la leçon depuis son fournisseur.
- **Une vidéo diffusée qui perd sa connexion** affiche **Reconnexion...** et reprend là où elle s'était arrêtée. FreePlay continue d'essayer pendant une minute ou deux avant de passer à la suite.
- **Une vidéo diffusée qui ne démarre jamais** signifie généralement une connexion lente. Téléchargez le contenu au lieu de le diffuser.
- **Sur un téléviseur associé à un calendrier**, FreePlay retire le fichier défectueux de la rotation et le télécharge de nouveau de lui-même.

## « Échec de la lecture - Appuyez sur retour pour revenir »

Le lecteur a rencontré une erreur dont il ne peut pas se remettre. Appuyez sur **Retour** pour quitter le lecteur, puis ouvrez de nouveau le contenu. Si le même élément échoue à chaque fois, supprimez le téléchargement dans **Paramètres > Téléchargements** et téléchargez-le à nouveau.

## « Le plan n'a pas pu être chargé »

En mode Plan, cela signifie que le téléviseur est associé, mais qu'il n'y a aucun plan à afficher. L'écran ajoute **Vérifiez qu'un plan est planifié pour ce type de plan.** Créez ou planifiez un plan pour ce type de plan dans B1 Admin, puis appuyez sur **Réessayer**.

## Un code d'association ou de connexion a expiré

- Les codes de **Associer cet écran à un calendrier** durent 15 minutes. FreePlay affiche automatiquement un nouveau code lorsque l'ancien expire, et vous pouvez sélectionner **Générer un nouveau code** à tout moment. Saisissez toujours le code que le téléviseur affiche actuellement. Voir [Associer un écran](../scheduled-mode/pairing-a-screen.md).
- Les **codes de connexion aux fournisseurs** expirent également. L'écran **Se connecter à** affiche **Le code expire dans N minutes**. Si le délai est dépassé, vous voyez **Code d'authentification expiré. Veuillez réessayer.** Sélectionnez **Générer un nouveau code** ou **Réessayer**. Voir [Connexion aux fournisseurs](../content-providers/connecting-providers.md).
- **Échec de la génération du code d'association** signifie que le téléviseur n'a pas pu accéder à Internet. Vérifiez la connexion et sélectionnez **Réessayer**.

## « Votre connexion à ... a expiré » {#connection-expired}

Lorsque le téléviseur ouvre un fournisseur et que celui-ci refuse de renouveler sa connexion, FreePlay affiche **Votre connexion (fournisseur) a expiré** et **Associez à nouveau ce téléviseur pour continuer à afficher son contenu.** Sélectionnez **Associer à nouveau** pour aller directement à l'écran de connexion de ce fournisseur et le reconnecter. Voir [Connexion aux fournisseurs](../content-providers/connecting-providers.md).

## « Ce code ne correspond à aucun téléviseur » dans FreePlay Admin

Les quatre lettres que vous avez saisies ne correspondent à aucun téléviseur en attente d'association. Vérifiez le code affiché à l'écran et assurez-vous qu'il n'a pas expiré. Si le téléviseur est déjà passé à un nouveau code, utilisez celui-ci.

## « Aucun contenu disponible » dans un dossier

Le dossier est vide, ou le fournisseur n'a rien renvoyé. L'écran indique **Ce dossier est vide. Appuyez sur Retour pour en choisir un autre.** Appuyez sur **Retour** pour remonter d'un niveau et choisir un autre dossier. Si un fournisseur qui demande une connexion affiche des dossiers vides partout, déconnectez-le et reconnectez-vous depuis **Paramètres > Fournisseurs**.

:::info
**GO! Curriculum** ne répertorie que les groupes d'âge et les vidéos inclus dans votre abonnement Go. Un identifiant sans abonnement voit une médiathèque vide. Les guides de petits groupes sont uniquement textuels et ne sont pas inclus sur le téléviseur.
:::

## Une carte de fournisseur indique « Bientôt disponible »

Ce fournisseur n'est pas encore disponible dans cette version de FreePlay. Le sélectionner affiche seulement un message **Bientôt disponible**.

## Un téléviseur associé affiche « Rien n'est planifié pour le moment »

Le téléviseur est associé à un calendrier, mais rien n'est planifié pour ce moment et le calendrier n'a pas de boucle par défaut. Ajoutez un événement ou définissez une boucle par défaut dans FreePlay Admin. Voir [Planifier le calendrier](../scheduled-mode/scheduling-the-calendar.md). Le téléviseur prend la modification en compte dans environ 5 minutes, ou immédiatement si vous redémarrez FreePlay.

## Un téléviseur associé reste bloqué sur « Téléchargement de X sur Y fichiers »

Le téléviseur n'a pas fini de télécharger le contenu dont il a besoin. Assurez-vous qu'il est en ligne et dispose d'espace de stockage libre. Si FreePlay Admin affiche **N fichiers manquants** pour l'écran, consultez [Téléchargements et stockage](./downloads-and-storage.md) pour savoir à partir de quel niveau de stockage les téléchargements s'arrêtent.

## Un téléviseur associé est revenu à l'affichage d'un code d'association

Quelqu'un a dissocié l'écran dans FreePlay Admin, ou son association a été supprimée. Associez-le à nouveau depuis la page **Écrans**. Voir [Associer un écran](../scheduled-mode/pairing-a-screen.md).

## FreePlay s'est ouvert sur le mauvais écran

- Un téléviseur associé à un calendrier s'ouvre toujours sur le lecteur planifié, et y revient chaque fois que FreePlay repasse au premier plan. Pour parcourir du contenu à la place, appuyez sur **Sélectionner** dans le lecteur et choisissez **Parcourir le contenu**. Voir [Lecture planifiée sur le téléviseur](../scheduled-mode/scheduled-playback.md)
- Un téléviseur non associé s'ouvre sur la bibliothèque du premier fournisseur connecté, ou sur l'écran **Fournisseurs** lorsque rien n'est connecté

## Trouver votre version de FreePlay {#finding-your-freeplay-version}

Le support peut vous demander quelle version de FreePlay un téléviseur utilise. Ouvrez **Paramètres > Fournisseurs**. La version s'affiche en haut à droite de l'écran **Fournisseurs**, par exemple **v1.5.1**. En mode Plan, l'écran de téléchargement du plan l'affiche également. Pour un téléviseur associé à un calendrier, FreePlay Admin indique **Version de l'application** dans la section **Appareil** de l'écran.

## Lorsque FreePlay se met à jour lui-même {#when-freeplay-updates-itself}

La plupart des améliorations de FreePlay arrivent d'elles-mêmes. Le téléviseur vérifie les mises à jour chaque jour, les télécharge en arrière-plan, et ne les installe que lorsqu'il est inactif : personne ne l'a utilisé depuis quelques minutes, rien n'est lu ni téléchargé, rien n'est programmé dans les 30 prochaines minutes, et ce n'est pas le jour du plan auquel il est associé. FreePlay redémarre un instant et revient à son écran habituel. Un téléviseur qui n'est jamais inactif reçoit la mise à jour au prochain démarrage de FreePlay.

Les mises à jour plus importantes passent par la boutique d'applications de votre téléviseur ; laissez donc les mises à jour automatiques des applications activées dans celle-ci.

## Articles connexes

- **[Premiers pas](./index.md)** - Installation et télécommandes
- **[Téléchargements et stockage](./downloads-and-storage.md)** - Gérer ce qui est enregistré sur le téléviseur
- **[Connexion aux fournisseurs](../content-providers/connecting-providers.md)** - Se reconnecter à un fournisseur
