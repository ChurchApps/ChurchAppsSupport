---
title: "Vérification de votre foyer"
description: "Vérifiez votre foyer dans B1 Checkin après avoir choisi une personne, puis attribuez des groupes pour chaque horaire de service et indiquez les invités ou bénévoles avant l'enregistrement."
---

# Vérification de votre foyer

<div class="article-intro">

Après avoir sélectionné une personne dans les résultats de recherche, l'application charge l'ensemble de votre foyer et l'affiche sur l'écran de vérification du foyer. C'est le centre névralgique du processus d'enregistrement : vous pouvez y voir tous les membres de votre famille et gérer leurs attributions de groupes avant de les enregistrer.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Sélectionner un service](./selecting-service.md) depuis l'écran des services
- [Rechercher un membre](./looking-up-members.md) et le sélectionner dans les résultats de recherche

</div>

## Annonce d'enregistrement {#check-in-announcement}

Si votre église a défini une annonce d'enregistrement, une fenêtre **Annonce** apparaît d'abord, avant l'écran du foyer. Lisez le message et touchez **OK** pour continuer. Chaque famille la voit une seule fois ; elle ne revient pas lorsque vous revenez à cet écran après avoir ajouté un invité ou changé de salle. Le personnel de l'église rédige le message dans B1 Admin ; voir [Annonce d'enregistrement](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Afficher les membres du foyer

L'écran est intitulé **Qui s'enregistre ?** avec un indicateur d'étapes **Rechercher / Sélectionner / Terminé** au-dessus ; vous êtes à l'étape **Sélectionner**. Chaque membre du foyer apparaît sous forme de carte. Les membres dont le statut de membre est **Décédé** sont retirés de la liste ; les membres inactifs restent affichés, car ils peuvent revenir. Chaque carte comporte :

- Sa **photo** (ou une icône de substitution si aucune photo n'est enregistrée)
- Son **nom d'affichage**
- Un **résumé de ses attributions de groupes actuelles** (affiché sous forme de petites puces sous le nom lorsque la carte est réduite)
- Un badge **Déjà enregistré** s'il ou elle s'est déjà enregistré(e) pour ce service aujourd'hui
- Un **badge d'avertissement** jaune affichant ses **notes de badge** (allergies ou autres alertes) lorsqu'il en existe
- Une **icône crayon** sur les [postes d'enregistrement assisté](../getting-started/admin-settings.md#self-service-and-manned-stations) pour [modifier la fiche de la personne](#editing-a-profile-manned-stations)
- Une **flèche d'expansion/réduction** à droite

Une carte reçoit une bande colorée sur son bord gauche dès que la personne a au moins un groupe sélectionné. Si le foyer se charge sans aucun membre, l'écran affiche **Aucun membre du foyer trouvé**.

## Développer un membre

Touchez la carte d'un membre pour la développer. Si la personne a des notes de badge, elles sont répétées dans une alerte jaune en haut de la carte développée. Vous verrez ensuite une ligne pour chaque **horaire de service** du service sélectionné, du plus tôt au plus tard. Les horaires sont classés selon leur jour et leur heure de début programmés lorsqu'ils sont définis ; sinon, ils sont classés selon l'heure figurant dans leur nom (ainsi « 9:00 AM » précède « 10:30 AM »). Les horaires dont le nom ne contient aucune heure apparaissent en dernier, par ordre alphabétique. Chaque ligne affiche :

- Le **nom de l'horaire de service** (par exemple « 9:00 AM » ou « 11:00 AM »)
- Les **groupes proposés** à cet horaire, listés sous le nom (par exemple « Crèche, Maternelle, Classe biblique pour adultes »), afin que vous puissiez voir quelles classes sont disponibles avant de faire votre choix
- Un **bouton** indiquant le groupe actuellement attribué, ou « Sélectionner un groupe » si aucun groupe n'a encore été attribué

Si un horaire de service dispose d'un [calendrier d'enregistrement](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) et que sa plage horaire est actuellement fermée, la ligne affiche **Fermé** à la place du bouton, accompagné de la prochaine heure d'ouverture lorsqu'il y en a une, par exemple **Fermé · ouvre dim. 9:30**. Si la personne est déjà enregistrée pour cet horaire de service, la ligne affiche plutôt son groupe accompagné d'une coche (par exemple **Salle enfants 1 · Enregistré**), afin que vous sachiez où elle se trouve même si la plage horaire est fermée.

Touchez le bouton du groupe pour accéder à l'[écran de sélection des groupes](./group-assignment.md), où vous pouvez choisir ou modifier le groupe de cette personne pour cet horaire de service.

La carte développée affiche également les puces **Membre**, **Invité** et **Bénévole**. Touchez l'une d'elles pour définir le mode d'enregistrement de cette personne. Membre est la valeur par défaut, sauf qu'une personne enregistrée comme **Bénévole** la fois précédente démarre sur **Bénévole**, afin que les bénévoles réguliers n'aient pas à la modifier chaque semaine. Un invité que vous venez d'ajouter démarre sur **Invité**. Ce choix compte pour les salles d'enfants : les bénévoles comptent dans le ratio bénévoles/enfants de la salle, et les invités comptent dans la capacité réservée aux invités si votre église en a défini une.

Touchez de nouveau la carte du membre pour la réduire.

## Modifier une fiche (postes d'enregistrement assisté) {#editing-a-profile-manned-stations}

Sur un poste en [mode enregistrement assisté](../getting-started/admin-settings.md#self-service-and-manned-stations), chaque carte de membre comporte une **icône crayon** (sauf sur un [poste enregistré](../getting-started/admin-settings.md#registering-a-managed-station), qui ne peut pas modifier les fiches). Un bénévole peut la toucher pour corriger une fiche sur-le-champ, sans ouvrir B1 Admin :

1. Touchez le **crayon** sur la carte du membre. La fenêtre **Modifier la fiche** charge les informations actuelles de la personne.
2. Modifiez l'un des champs **Prénom**, **Nom**, **Date de naissance** (saisie au format `YYYY-MM-DD`), **Téléphone mobile**, **Courriel** ou **Notes de badge**. Une date de naissance qui n'est pas un jour réel, ou qui est dans le futur, affiche **Enter a real date as YYYY-MM-DD.** et n'est pas enregistrée.
3. Touchez **Enregistrer**. **Enregistrer** reste désactivé tant que les deux noms ne sont pas renseignés. Touchez **Annuler** pour fermer sans enregistrer.

Seuls ces champs sont modifiés ; tout le reste de la fiche de la personne est laissé tel quel. Une date de naissance corrigée affecte immédiatement les [indications d'âge](./group-assignment.md#age-and-grade-guidance) et l'âge imprimé, et les notes de badge s'impriment sur les étiquettes. Si la fiche ne peut pas être chargée ou enregistrée, la fenêtre affiche **Impossible de charger cette personne. Veuillez réessayer.** ou **Impossible d'enregistrer. Veuillez réessayer.**

:::tip
Les notes de badge sont l'endroit pour les allergies et les alertes médicales. Elles s'affichent sous forme de badge d'avertissement sur l'écran du foyer et s'impriment sur le badge de l'enfant et sur le coupon de récupération.
:::

:::tip
Vous n'êtes pas obligé d'attribuer chaque membre de la famille à un groupe. Les adultes qui assistent au culte principal peuvent rester sans attribution de groupe. Attribuez des groupes uniquement aux membres qui doivent être enregistrés dans une classe ou un programme spécifique.
:::

## Naviguer depuis cet écran

Depuis l'écran de vérification du foyer, vous disposez de trois options :

- **Développer un membre** et toucher le bouton d'un horaire de service pour [attribuer ou modifier un groupe](./group-assignment.md).
- **Toucher Ajouter un invité** sous la liste des membres pour [ajouter un invité](./adding-guests.md) à votre foyer.
- **Toucher Enregistrer** au bas de l'écran pour [finaliser l'enregistrement](./completing-checkin.md) de tous les membres du foyer. Le bouton indique le nombre de personnes sélectionnées -- par exemple **Enregistrer -- 3** -- et reste désactivé, avec l'indication **Choisissez un groupe pour au moins une personne**, tant que personne n'a de groupe.

Touchez la **flèche de retour** à côté du titre pour revenir à l'écran de recherche et recommencer avec une autre famille.

:::info
Les attributions de groupes issues d'un enregistrement précédent pour le même service sont préchargées automatiquement. Si vos enfants fréquentent les mêmes groupes chaque semaine, il se peut que vous n'ayez rien à modifier : il vous suffit de vérifier et d'enregistrer.
:::

## Étapes suivantes

- [Attribuer des groupes](./group-assignment.md) aux membres de la famille qui doivent être enregistrés dans une classe ou un programme spécifique.
- [Ajouter un invité](./adding-guests.md) si quelqu'un vient en visite avec votre famille.
- [Finaliser l'enregistrement](./completing-checkin.md) lorsque les attributions de chacun vous semblent correctes.
