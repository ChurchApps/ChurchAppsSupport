---
title: "Analyser un code de pointage par téléphone"
sidebar_label: "Analyse des codes"
description: "Imprimez les étiquettes de nom à une borne B1 Checkin pour une famille qui a déjà pointé son arrivée sur son téléphone, en analysant le code QR de l'application B1 Église."
---

# Analyser un code de pointage par téléphone

<div class="article-intro">

Les familles qui pointent leur arrivée depuis leur téléphone grâce au [pointage autonome B1 Église](../../b1-church/checkin/self-checkin.md) ont tout de même besoin d'étiquettes de nom et d'un coupon de récupération. Plutôt que de se rechercher à nouveau à la borne, elles présentent le code QR de leur téléphone devant la caméra de la tablette, et la borne imprime les étiquettes de ce pointage.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- La famille a terminé le [pointage autonome](../../b1-church/checkin/self-checkin.md) dans l'application B1 Église pour le culte du jour et a l'écran **Vous êtes enregistré !** avec son code QR ouvert
- La borne a une [imprimante sélectionnée](../getting-started/printer-setup.md) -- l'analyse ne fait qu'imprimer des étiquettes
- La tablette a accordé à l'application l'accès à la caméra (elle le demande la première fois)

</div>

## Ce que lit la borne {#what-the-kiosk-scans}

Le code QR de l'écran de confirmation du téléphone contient le **code de sécurité à 4 caractères** de la famille -- le même code que celui qui figure sur ses étiquettes de nom et son coupon de récupération. La borne recherche ce code parmi les pointages actifs du jour et imprime les étiquettes de toutes les personnes concernées, exactement comme elle l'aurait fait après un enregistrement à la borne : une étiquette de nom pour chaque personne d'un groupe dont **Imprimer l'étiquette nominative** est activé, et un coupon de récupération lorsqu'une personne se trouve dans un groupe **Récupération par un parent**. Le code imprimé sur les étiquettes correspond à celui du téléphone, de sorte que la récupération fonctionne de la même façon.

Seuls les codes QR sont lus par le lecteur de recherche. Le code-barres de l'étiquette imprimée peut être analysé plutôt au [départ](./checking-out.md).

## Analyser un code {#scanning-a-code}

1. Sur l'[écran de recherche](./looking-up-members.md), appuyez sur **Analyser le code** (l'icône QR sous le clavier).
2. L'écran **Analyser le code** s'ouvre avec la vue de la caméra et l'indication **Tenez le code QR de votre téléphone devant la caméra**. La caméra **avant** est utilisée par défaut, de sorte qu'une tablette fixée au mur fait face à la personne (vous pouvez modifier cette valeur par défaut sous **Caméra du scanneur** dans les [paramètres d'administration](../getting-started/admin-settings.md#the-admin-settings-options)) ; appuyez sur le bouton **inverser la caméra** dans le coin de la vue de la caméra pour passer à la caméra arrière.
3. Tenez le téléphone immobile à quelques centimètres de la caméra. La tablette vibre lorsqu'elle lit le code.
4. La borne affiche **Impression de vos étiquettes...** avec les photos et les prénoms des personnes trouvées, puis envoie les étiquettes à l'imprimante.
5. Une fois l'impression terminée, le message **Étiquettes envoyées à l'imprimante** apparaît et la borne revient à l'écran de recherche, prête pour la famille suivante.

Appuyez à tout moment sur la **flèche de retour** en haut de l'écran d'analyse pour revenir au clavier sans analyser.

:::info
L'analyse n'enregistre jamais une présence -- cela s'est fait lorsque la famille a pointé son arrivée sur son téléphone. Elle ne peut pas non plus modifier leurs salles. Pour déplacer un enfant vers un autre groupe, recherchez la famille par [numéro de téléphone ou nom](./looking-up-members.md) et enregistrez-la à nouveau ; la borne signale qu'elle est **Déjà enregistrée** et vous permet de **Enregistrer à nouveau** avec les nouveaux groupes.
:::

## Messages que vous pouvez voir {#messages-you-may-see}

| Message | Signification |
|---|---|
| **Aucun pointage actif ne correspond à ce code. Enregistrez-vous d'abord sur votre téléphone.** | Le code ne figure pas parmi les pointages actifs du jour. La famille n'a peut-être pas terminé le pointage autonome, a pointé pour une autre église, ou a déjà été sortie. Analysez à nouveau, ou recherchez-la par téléphone ou nom et enregistrez-la à la borne. |
| **Impossible de rechercher ce code. Veuillez réessayer.** | La demande de recherche a échoué, généralement parce que la tablette a perdu sa connexion. Vérifiez le Wi-Fi et analysez à nouveau. |
| **Vous êtes enregistré ! Aucune imprimante n'est configurée sur ce poste.** | Le code a été trouvé, mais cette tablette a **Aucune imprimante** sélectionnée. Rien n'est imprimé. Sélectionnez une imprimante dans les [paramètres de l'imprimante](../getting-started/printer-setup.md) ou dirigez la famille vers une borne dotée d'une imprimante. |
| **Vous êtes enregistré ! Aucune étiquette nécessaire.** | Le code a été trouvé, mais aucun des groupes de la famille n'a **Imprimer l'étiquette nominative** ou **Récupération par un parent** activé ; il n'y a donc rien à imprimer. |
| **L'accès à la caméra est requis pour analyser les codes de pointage.** | L'application n'a pas l'autorisation d'utiliser la caméra. Appuyez sur **Autoriser la caméra**, ou accordez-la dans les paramètres système de la tablette. |

Après un message d'erreur, la caméra reste active afin que la famille puisse simplement réessayer. Le même code est ignoré pendant quelques secondes après sa lecture, de sorte que tenir le téléphone devant la caméra n'imprime pas les étiquettes deux fois.

## Démarrer sur le lecteur {#starting-on-the-scanner}

Si la plupart des familles d'un poste pointent leur arrivée sur leur téléphone, ouvrez les [paramètres d'administration](../getting-started/admin-settings.md) et activez **Démarrer sur le lecteur**. L'écran de recherche s'ouvre alors directement sur la caméra, et après l'impression des étiquettes de chaque famille, la borne reste sur le lecteur au lieu de revenir au clavier.

Une famille sans pointage par téléphone peut tout de même utiliser le clavier : appuyez sur la **flèche de retour** de l'écran d'analyse pour accéder à la recherche par téléphone et par nom. La prochaine fois que l'écran de recherche se chargera (une fois l'enregistrement de cette famille terminé), le lecteur s'ouvrira de nouveau.

Le paramètre est enregistré uniquement sur cette tablette ; vous pouvez donc avoir un poste axé sur le lecteur à côté d'une borne en libre-service ordinaire.

## Articles connexes {#related-articles}

- [Pointage autonome](../../b1-church/checkin/self-checkin.md) -- comment les familles s'enregistrent depuis l'application B1 Église
- [Rechercher des membres](./looking-up-members.md) -- le clavier et la recherche par nom
- [Finaliser l'enregistrement](./completing-checkin.md#label-printing) -- quelles étiquettes sont imprimées et pourquoi
- [Départ et sécurité des enfants](./checking-out.md) -- analyser l'étiquette imprimée au moment de la récupération
- [Configuration de l'imprimante](../getting-started/printer-setup.md)
