---
title: "Dépannage de FreePlay"
description: "Résolvez les problèmes courants de l'application FreePlay TV : un écran Hors ligne, une vidéo qui ne se lit pas, un code de couplage ou de connexion expiré, un dossier vide, ou un téléviseur qui a perdu son horaire."
---

# Dépannage de FreePlay

<div class="article-intro">

La plupart des problèmes de FreePlay se ramènent à la connexion Internet, à un code expiré ou à un fichier qui ne s'est pas téléchargé. Cette page répertorie les messages que vous pouvez voir à l'écran du téléviseur, ce que signifie chacun d'eux et ce qu'il convient de faire.

</div>

## Le téléviseur affiche « Hors ligne : l'accès à Internet est actuellement indisponible » {#the-tv-says-offline-internet-access-is-currently-unavailable}

Cet écran apparaît en [mode Plan](../plan-mode/index.md) lorsque FreePlay ne peut pas joindre Internet pour charger le plan en cours, ou lorsque le chargement dépasse quelques secondes.

- Si le plan a été téléchargé auparavant, l'écran indique **Vous pouvez quand même lire ce qui a été téléchargé à l'avance.** Appuyez sur **Démarrer** pour le lire depuis le stockage.
- Si rien n'a été téléchargé, il indique **Aucun contenu n'a encore été téléchargé pour une lecture hors ligne. Vérifiez votre connexion et réessayez.** Reconnectez le téléviseur au Wi-Fi, puis appuyez sur **Retour** pour revenir à l'écran **Fournisseurs de contenu** et ouvrir de nouveau **Plan du jour**.

:::tip
Téléchargez le contenu de la semaine pendant que le bâtiment dispose d'une bonne connexion. Tout ce qui est téléchargé se lit sans Internet le dimanche. Voir [Téléchargements et stockage](./downloads-and-storage.md).
:::

## « Échec du chargement de la vidéo » ou « Échec du chargement de l'image » {#video-failed-to-load-or-image-failed-to-load}

Pendant la lecture, un fichier qui ne s'ouvre pas affiche ce message avec **Passage à l'élément suivant...** pendant quelques secondes, puis FreePlay passe seul à la suite. Une vidéo qui n'a pas démarré dans les 15 secondes est traitée de la même façon.

- **Une image téléchargée qui échoue** est supprimée du stockage afin que le prochain téléchargement récupère une copie fraîche. Téléchargez de nouveau la leçon depuis son fournisseur.
- **Une vidéo diffusée en continu qui échoue** signale généralement une connexion lente. Téléchargez le contenu au lieu de le diffuser.
- **Sur un téléviseur couplé à un calendrier**, FreePlay retire le fichier défectueux de la rotation et le télécharge de nouveau de lui-même.

## « Échec de la lecture - Appuyez sur Retour pour revenir »

Le lecteur a rencontré une erreur dont il n'a pas pu se remettre. Appuyez sur **Retour** pour quitter le lecteur, puis ouvrez de nouveau le contenu. Si le même élément échoue à chaque fois, supprimez le téléchargement depuis **Paramètres > Téléchargements** et téléchargez-le à nouveau.

## « Le plan n'a pas pu être chargé »

En mode Plan, cela signifie que le téléviseur est couplé mais qu'il n'y a aucun plan à afficher. L'écran ajoute **Assurez-vous qu'un plan est programmé pour ce type de plan.** Créez ou programmez un plan pour ce type de plan dans B1 Admin, puis appuyez sur **Réessayer**.

## Un code de couplage ou de connexion au fournisseur a expiré

- Les codes **Coupler cet écran** valent 15 minutes. FreePlay affiche seul un nouveau code lorsque l'ancien expire, et vous pouvez sélectionner **Générer un nouveau code** à tout moment. Saisissez toujours le code que le téléviseur affiche en ce moment. Voir [Coupler un écran](../scheduled-mode/pairing-a-screen.md).
- Les **codes de connexion aux fournisseurs** expirent aussi. L'écran **Se connecter à** affiche **Le code expire dans N minutes**. S'il expire, vous voyez **Code d'authentification expiré. Veuillez réessayer.** Sélectionnez **Générer un nouveau code** ou **Réessayer**. Voir [Se connecter aux fournisseurs](../content-providers/connecting-providers.md).
- **Échec de la génération du code de couplage** signifie que le téléviseur n'a pas pu joindre Internet. Vérifiez la connexion et sélectionnez **Réessayer**.

## « Votre ... connexion a expiré » {#connection-expired}

Lorsque le téléviseur ouvre un fournisseur et que celui-ci refuse de renouveler sa connexion, FreePlay affiche **Votre connexion (fournisseur) a expiré** et **Couplez à nouveau ce téléviseur pour continuer à afficher son contenu.** Sélectionnez **Coupler à nouveau** pour aller directement à l'écran de connexion de ce fournisseur et le reconnecter. Voir [Connexion aux fournisseurs](../content-providers/connecting-providers.md).

## « Ce code ne correspond à aucun téléviseur » dans FreePlay Admin

Les quatre lettres que vous avez saisies ne correspondent à aucun téléviseur en attente de couplage. Vérifiez le code à l'écran et assurez-vous qu'il n'a pas expiré. Si le téléviseur est déjà passé à un nouveau code, utilisez celui-ci.

## « Aucun contenu disponible » dans un dossier

Le dossier est vide, ou le fournisseur n'a rien renvoyé. L'écran suggère **Essayer un autre dossier**. Appuyez sur **Retour** pour remonter d'un niveau et choisir un autre dossier. Si un fournisseur qui exige une connexion affiche des dossiers vides partout, déconnectez-le et reconnectez-vous depuis **Paramètres > Fournisseurs**.

:::info
**GO! Curriculum** ne liste que les groupes d'âge et les vidéos inclus dans votre abonnement Go. Une connexion sans abonnement voit une bibliothèque vide. Les guides de petits groupes ne contiennent que du texte et sont exclus du téléviseur.
:::

## Une carte de fournisseur indique « Bientôt disponible »

Ce fournisseur n'est pas encore disponible dans cette version de FreePlay. Le sélectionner affiche seulement un message **Bientôt disponible**.

## Un téléviseur couplé affiche « Rien n'est programmé pour le moment »

Le téléviseur est couplé à un calendrier, mais rien n'est programmé pour ce moment et le groupe d'écrans n'a pas de boucle par défaut. Ajoutez un horaire ou définissez une boucle par défaut dans FreePlay Admin. Voir [Programmer le calendrier](../scheduled-mode/scheduling-the-calendar.md). Le téléviseur prend la modification en compte dans environ 10 minutes, ou immédiatement si vous redémarrez FreePlay.

## Un téléviseur couplé reste bloqué sur « Téléchargement de X fichiers sur Y »

Le téléviseur n'a pas fini de télécharger le contenu dont il a besoin. Assurez-vous qu'il est en ligne et qu'il dispose d'espace de stockage libre. Si FreePlay Admin affiche **N fichiers manquants** pour l'écran, consultez [Téléchargements et stockage](./downloads-and-storage.md) pour savoir à partir de quel niveau de stockage les téléchargements s'arrêtent.

## Un téléviseur couplé affiche de nouveau un code de couplage

Quelqu'un a dissocié l'écran dans FreePlay Admin, ou son couplage a été supprimé. Couplez-le de nouveau depuis la page **Écrans**. Voir [Coupler un écran](../scheduled-mode/pairing-a-screen.md).

## FreePlay s'ouvre sur le mauvais écran

- Un téléviseur couplé à un calendrier s'ouvre toujours sur le lecteur programmé, et y revient chaque fois que FreePlay repasse au premier plan. Pour parcourir le contenu à la place, appuyez sur **OK** dans le lecteur et choisissez **Parcourir le contenu**. Voir [Lecture programmée sur le téléviseur](../scheduled-mode/scheduled-playback.md)
- Un téléviseur non couplé s'ouvre sur la bibliothèque du premier fournisseur connecté, ou sur l'écran **Fournisseurs de contenu** lorsqu'aucun n'est connecté

## Trouver votre version de FreePlay {#finding-your-freeplay-version}

Le support peut vous demander quelle version de FreePlay un téléviseur utilise. Ouvrez **Paramètres > Fournisseurs**. La version s'affiche en haut à droite de l'écran **Fournisseurs de contenu**, par exemple **v1.5.1**. En mode Plan, l'écran de téléchargement du plan l'affiche aussi. Pour un téléviseur couplé à un calendrier, FreePlay Admin indique la **Version de l'application** dans la section **Appareil** de l'écran.

## Articles connexes

- **[Premiers pas](./index.md)** - Installation et télécommandes
- **[Téléchargements et stockage](./downloads-and-storage.md)** - Gérer ce qui est enregistré sur le téléviseur
- **[Se connecter aux fournisseurs](../content-providers/connecting-providers.md)** - Se reconnecter à un fournisseur
