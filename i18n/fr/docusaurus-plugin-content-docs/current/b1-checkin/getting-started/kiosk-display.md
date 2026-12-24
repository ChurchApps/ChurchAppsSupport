---
title: "Affichage de la borne, écran de veille et langue"
sidebar_label: "Affichage et langue"
description: "Comment B1 Checkin affiche le logo, les couleurs, l'image d'arrière-plan et l'écran de veille de votre église, et dans quelles langues la borne s'affiche."
---

# Affichage de la borne, écran de veille et langue

<div class="article-intro">

B1 Church Checkin reprend automatiquement l'identité visuelle de votre église : le logo dans l'en-tête, les couleurs de l'application, une image d'arrière-plan facultative, et un économiseur d'écran qui s'affiche lorsque personne n'utilise la tablette. Ces éléments se configurent une seule fois dans B1 Admin et s'appliquent à chaque borne. La langue de la borne suit le réglage de langue de la tablette.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Connectez-vous](./logging-in.md) à la borne et sélectionnez votre église
- L'identité visuelle est définie par un administrateur de l'église dans B1 Admin -- voir [Personnaliser l'apparence de la borne](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logo de l'église {#church-logo}

Une fois l'église sélectionnée, l'en-tête de chaque écran affiche le **logo clair** de l'église, tel que défini dans ses paramètres d'église dans B1 Admin. Si aucun logo n'a été téléversé, c'est le logo de B1 Church Checkin qui s'affiche à la place. Le même logo apparaît sur l'[écran de veille](#idle-screen) et dans la liste des églises lorsque vous [sélectionnez une église](./logging-in.md#selecting-your-church).

Le logo sert aussi de porte cachée vers les [paramètres d'administration](./admin-settings.md) : touchez-le sept fois rapidement.

## Couleurs {#colors}

La borne utilise les couleurs du **mode clair** du thème de l'application de votre église, défini dans B1 Admin sous **Mobile > Thème de l'application** (voir [Thème de l'application](../../b1-admin/settings/mobile-app.md#app-theme)) :

- La couleur **principale** remplit l'en-tête et les boutons principaux, comme **Pointer** et **Rechercher**.
- La couleur **secondaire** sert pour les accents.
- La couleur de **contraste** principale sert pour le texte de ces boutons.

Si l'église n'a pas défini de thème d'application, la borne utilise son bleu par défaut.

## Image d'arrière-plan {#background-image}

Si un administrateur a téléversé une **image d'arrière-plan** pour la borne, elle apparaît derrière chaque écran de la borne, adoucie par une légère superposition afin que le texte et les boutons restent lisibles. Supprimez l'image dans B1 Admin pour revenir à l'arrière-plan uni.

## Écran de veille {#idle-screen}

L'écran de veille est un économiseur d'écran qui se lance sur l'[écran de recherche](../check-in/looking-up-members.md) lorsque la borne reste sans être touchée.

- Il ne fonctionne que si un administrateur a activé **Activer l'écran de veille** et ajouté au moins une diapositive avec une image. Sans diapositives, rien ne se passe, quelle que soit la durée d'inactivité de la borne.
- Après le **Délai (secondes)** configuré sans toucher l'écran de recherche (120 secondes si aucun délai n'est défini), les diapositives apparaissent en fondu sur tout l'écran et font lentement un zoom. Chaque diapositive reste affichée pendant sa propre **Durée (s)** (10 secondes si aucune durée n'est définie), dans l'ordre défini dans B1 Admin, et la séquence tourne en boucle.
- Le logo de l'église et une invite pulsante **Touchez pour pointer** apparaissent en bas de l'écran.
- Touchez n'importe où pour masquer les diapositives et revenir à l'écran de recherche.

L'écran de veille n'apparaît pas sur les autres écrans. À la place, la borne protège une famille qui s'éloigne en cours d'enregistrement par un délai de confidentialité. Voir [Effacer un enregistrement inachevé](#clearing-an-unfinished-check-in) ci-dessous. Le [formulaire d'inscription d'invité](../check-in/looking-up-members.md#registering-as-a-guest) fait exception : il se ferme automatiquement après 2 minutes sans saisie ni contact.

:::tip
Utilisez l'écran de veille pour les visuels d'une série de prédications, les événements à venir, ou une diapositive « Bienvenue -- touchez pour pointer ». Les images s'affichent en plein écran ; les images en format paysage, adaptées au format de la tablette, rendent le mieux.
:::

## Effacer un enregistrement inachevé {#clearing-an-unfinished-check-in}

Sur les écrans de recherche, de foyer, de sélection de salle, d'ajout d'invité, de scannage, d'enregistrement terminé et de sortie, la borne surveille l'absence de contact pendant deux minutes. Pendant les 15 dernières secondes, elle affiche **Toujours là ?** -- *Effacement des coordonnées de la famille dans 15 secondes.* -- et toucher n'importe où (**Touchez pour continuer**) garde l'écran tel quel. Si personne ne touche l'écran, la borne efface les coordonnées de la famille et revient à l'écran de démarrage de son [mode de poste](./admin-settings.md#self-service-and-manned-stations) : l'écran de recherche, ou le clavier de codes de sortie sur un poste de sortie. Rien n'est enregistré ni récupéré lorsque la minuterie arrive à zéro.

Ce délai est intégré et fonctionne que l'écran de veille soit activé ou non.

## Quand les modifications d'apparence prennent effet {#when-appearance-changes-take-effect}

La borne télécharge les paramètres du logo, des couleurs, de l'arrière-plan et de l'écran de veille au démarrage, puis à chaque ouverture de l'[écran des services](../check-in/selecting-service.md). Après avoir modifié les paramètres dans B1 Admin, ouvrez les [paramètres d'administration](./admin-settings.md) sur la borne et touchez **Changer de service** (ou redémarrez l'application) pour appliquer la modification. Le dernier thème téléchargé est mis en cache sur la tablette ; la borne reste donc correctement présentée si elle démarre sans connexion.

## Langue {#language}

La borne affiche ses écrans dans la **langue de la tablette**. Il n'existe aucun réglage de langue dans l'application ; modifiez-le dans les paramètres système de la tablette, puis rouvrez l'application.

Les langues prises en charge sont le chinois, le tchèque, le néerlandais, l'anglais, le filipino (tagalog), le français, l'allemand, l'hindi, l'italien, le coréen, le norvégien, le portugais, le russe, l'espagnol, le swazi et le suédois. Une tablette réglée sur une autre langue affiche l'anglais.

Quelques points à connaître :

- Les noms, les noms de groupes, les noms de services et le texte des annonces proviennent de vos données B1 Admin et sont affichés tels que saisis, quelle que soit la langue de la borne.
- Les heures, comme **Fermé · ouvre dim. 9 h 30**, sont mises en forme selon la langue de la borne.
- Sur les étiquettes imprimées, le texte du **Type d'enregistrement** (Membre, Visiteur, Bénévole) et les âges de moins de deux ans (par exemple « 18 mois ») sont imprimés dans la langue de la borne. Les conditions du [Concepteur d'étiquettes](../../b1-admin/attendance/labels.md), comme « Type d'enregistrement égal à Visiteur », fonctionnent toujours quelle que soit la langue de la borne.

## Orientation {#orientation}

L'application s'utilise en mode **portrait**, sur les tablettes iPad comme Android. Fixez la tablette ou posez-la verticalement.

## Articles connexes {#related-articles}

- [Personnaliser l'apparence de la borne](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- le côté B1 Admin de ces paramètres
- [Paramètres d'administration et code PIN de la borne](./admin-settings.md) -- paramètres propres à chaque tablette
- [Rechercher des membres](../check-in/looking-up-members.md) -- l'écran sur lequel l'écran de veille s'affiche
