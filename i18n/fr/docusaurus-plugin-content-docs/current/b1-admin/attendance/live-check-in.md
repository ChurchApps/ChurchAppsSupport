---
title: "Enregistrement en direct"
description: "Superviser l'enregistrement pendant un office dans B1 Admin : suivre les effectifs et le personnel des salles, appeler un parent, déplacer un enfant vers une autre salle, vérifier les départs, imprimer une liste d'évacuation et gérer les bornes d'enregistrement enregistrées."
---

# Enregistrement en direct

<div class="article-intro">

**Enregistrement en direct** est le poste de supervision d'un office en cours. Il affiche le nombre de personnes présentes dans chaque salle, leur capacité et le personnel bénévole pour un service donné, actualisé toutes les 15 secondes. Il permet au personnel d'appeler un parent, de déplacer un enfant vers une autre salle, de corriger un type d'enregistrement, d'envoyer une diffusion d'urgence, de consulter les départs du jour et d'imprimer une liste d'évacuation. Un onglet **Bornes** gère les tablettes d'enregistrement enregistrées auprès de votre église.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez vos [services, heures de service et salles](setup.md) ainsi que vos [bornes d'enregistrement](check-in.md)
- Ouvrir l'enregistrement en direct nécessite l'autorisation **Voir les personnes** ainsi que **Voir la présence** ou **Modifier la présence**. Appeler un parent, déplacer un enfant de salle, corriger les types et envoyer la diffusion d'urgence nécessitent **Modifier la présence**. L'onglet **Bornes** nécessite **Modifier les paramètres de l'église**. Voir [Rôles et autorisations](../settings/roles-permissions.md)
- Appeler un parent et la diffusion d'urgence nécessitent un fournisseur de messagerie texte connecté -- voir [Appeler un parent et diffusion d'urgence](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Ouvrir l'enregistrement en direct {#opening-live-check-in}

1. Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Personnes**, puis cliquez sur **Présence**.
2. Cliquez sur **Enregistrement en direct** dans la colonne de gauche.
3. Choisissez le service dans la liste déroulante **Service**. Les services associés à un campus affichent celui-ci après le nom (par exemple, « Dimanche matin · Campus Nord »). Le premier service est sélectionné à l'ouverture de la page.

La ligne à côté de la liste déroulante indique la date de la dernière **mise à jour** des données. La page s'actualise toutes les 15 secondes ; cliquez sur **Actualiser** pour la mettre à jour immédiatement. Cliquez sur le lien de retour **Présence** pour revenir au résumé hebdomadaire.

Les onglets en haut de la page sont **Salles**, **Familles récentes**, **Historique des départs**, **Liste d'évacuation** et **Bornes**. Tous les onglets, sauf **Bornes**, n'affichent que le service sélectionné, pour aujourd'hui.

:::warning
Si la page ne peut pas se charger, elle affiche **Présence indisponible. Actualisez avant d'utiliser cette liste.** Ne vous fiez pas à une ancienne liste en cas d'urgence -- cliquez sur **Actualiser** ou utilisez votre copie papier de secours.
:::

## Salles {#rooms}

L'onglet **Salles** s'ouvre sur le nombre de personnes **présentes** (toutes les personnes enregistrées au service et pas encore récupérées, comptées une seule fois) et une puce indiquant le nombre de **bénévoles**. En dessous, une carte pour chaque salle prévue pour le service :

- **N ici** -- personnes présentes dans cette salle pour le service sélectionné et qui n'ont pas encore été récupérées.
- **Fermée**, **Complète**, **N places restantes** ou **Sans limite** -- le statut de la salle par rapport à sa [capacité](checkin-safety.md#room-capacity-and-closing-a-room). Une barre se remplit à mesure que la salle approche de sa capacité et devient rouge lorsqu'elle est complète.
- Une ligne de personnel telle que « 14 au total / 15 · 2 bénévoles · 1:5 · Il en faut 1 de plus ». **Total** compte toutes les personnes enregistrées dans la salle aujourd'hui, tous services confondus, ce qui sert au calcul de la limite de capacité. **1:5** est le [ratio de bénévoles](checkin-safety.md#volunteer-ratios) de la salle, et **Il en faut N de plus** apparaît en rouge lorsque la salle n'atteint pas son ratio ou son nombre minimum de bénévoles.

Cliquez sur une carte de salle pour voir sa liste. Saisissez dans **Rechercher une personne** pour filtrer par nom, cliquez sur **Paramètres du groupe** pour ouvrir le groupe de la salle, ou sur **Toutes les salles** pour revenir en arrière.

Chaque ligne de personne affiche le nom, la salle et l'heure du service, le type d'enregistrement et l'heure d'enregistrement. Les personnes disposant de **Modifier la présence** voient également trois boutons sur chaque ligne : **Appeler un parent**, **Déplacer de salle** et **Corriger le type**.

### Appeler un parent {#paging-a-parent}

1. Cliquez sur **Appeler un parent** sur la ligne de l'enfant.
2. Saisissez un **Message** (480 caractères au maximum). Le message est envoyé aux adultes admissibles du foyer de l'enfant.
3. Cliquez sur **Envoyer l'appel**.

Une note en haut de la page indique le résultat, par exemple « Envoyé à 2 téléphones · 0 échec · 1 ignoré ». Les personnes qui ont refusé les SMS ou qui n'ont pas de numéro de portable sont ignorées. Si la page affiche **Livraison non confirmée. Vérifiez l'état de la messagerie avant d'envoyer à nouveau.**, vérifiez votre fournisseur de messagerie avant de renvoyer le message, afin que les parents ne reçoivent pas de SMS en double.

### Déplacer un enfant vers une autre salle {#moving-a-child-to-another-room}

1. Cliquez sur **Déplacer de salle** sur la ligne de la personne.
2. Si la personne est enregistrée à plusieurs heures de service, choisissez celle à modifier sous **Salle actuelle**.
3. Choisissez la **Destination**. Seules les salles qui se réunissent à la même heure de service sont proposées ; les salles marquées **Fermée** ou **Complète** ne peuvent pas être choisies.
4. Vérifiez l'âge et le niveau scolaire de l'enfant par rapport à la salle de destination, puis cliquez sur **Confirmer le déplacement**.

Le déplacement conserve l'enregistrement initial et le code de récupération d'origine. La page confirme avec **Salle mise à jour. Réimprimez l'étiquette corrigée à la borne.** -- réimprimez les étiquettes de l'enfant depuis une borne d'enregistrement assisté ou de départ (voir [Réimpression des étiquettes](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

Le serveur vérifie à nouveau la capacité et le personnel bénévole de la destination avant d'enregistrer. Si la salle s'est remplie entre-temps ou risque de manquer de bénévoles, la boîte de dialogue affiche **Modification non confirmée. Actualisez la liste et vérifiez la capacité et le personnel.** et rien ne change.

### Corriger un type d'enregistrement {#correcting-a-check-in-type}

Si quelqu'un s'est enregistré avec le mauvais [type](checkin-safety.md#check-in-types) -- par exemple un bénévole enregistré comme membre -- cliquez sur **Corriger le type**, choisissez le bon type (**membre**, **visiteur** ou **bénévole**) sous **Corriger le type**, puis cliquez sur **Enregistrer la correction**. Le type influe sur le personnel bénévole de la salle et sur le décompte des visiteurs.

Vous ne pouvez modifier que les personnes encore enregistrées. Si la personne a été récupérée pendant que la boîte de dialogue était ouverte, elle affiche **Cette visite n'est plus active.**

## Diffusion d'urgence {#emergency-broadcast}

Le bouton **Diffusion d'urgence** en haut de la page (rouge) envoie un SMS à chaque adulte admissible d'un foyer ayant des enregistrements actifs pour le service sélectionné. Il nécessite **Modifier la présence** et n'est disponible que dans les onglets **Salles**, **Familles récentes** et **Liste d'évacuation**, lorsqu'une personne est enregistrée.

1. Vérifiez que le bon service est sélectionné dans la liste déroulante **Service**.
2. Cliquez sur **Diffusion d'urgence**.
3. Saisissez le **Message** (480 caractères au maximum).
4. Saisissez **SEND** dans le champ **Saisissez SEND pour confirmer**. Le bouton **Envoyer la diffusion** reste désactivé tant que vous ne l'avez pas fait.
5. Cliquez sur **Envoyer la diffusion**. La page indique le nombre de téléphones auxquels le message a été envoyé, le nombre d'échecs et le nombre de messages ignorés.

:::warning
Utilisez la diffusion uniquement pour de véritables urgences, comme une évacuation, un confinement ou des conditions météorologiques dangereuses. Elle est envoyée à chaque foyer ayant quelqu'un encore enregistré au service.
:::

## Familles récentes {#recent-families}

L'onglet **Familles récentes** répertorie toutes les personnes encore enregistrées au service, regroupées par foyer, les enregistrements les plus récents en premier. Utilisez **Rechercher une personne** pour filtrer par nom. Les mêmes boutons **Appeler un parent**, **Déplacer de salle** et **Corriger le type** apparaissent sur chaque ligne.

## Historique des départs {#pickup-history}

L'onglet **Historique des départs** répertorie toutes les personnes récupérées du service sélectionné, les plus récentes en premier. Chaque ligne ajoute **Récupéré par** avec le nom de l'adulte qui a récupéré l'enfant et l'heure de départ. Les départs enregistrés avec une dérogation du personnel affichent **DÉROGATION :** avant le nom (voir [Vérifier qui vient récupérer l'enfant](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Saisissez dans **Rechercher un enfant ou un adulte qui récupère** pour chercher par nom d'enfant ou d'adulte.
- Choisissez une **Date de départ** pour consulter un jour antérieur. La liste cesse de s'actualiser automatiquement lorsque vous consultez une date choisie.

## Liste d'évacuation {#evacuation-roster}

L'onglet **Liste d'évacuation** répertorie toutes les personnes enregistrées au service sélectionné et qui n'ont pas encore été récupérées, triées par salle puis par nom, avec la salle, l'heure du service et le type d'enregistrement de chacun. L'en-tête indique le nombre, par exemple « 42 personnes · Dimanche matin ».

- Cliquez sur **Figer la liste** pour empêcher la liste de changer pendant que vous la parcourez. La ligne à côté de la liste déroulante **Service** passe à **Figée**. Cliquez sur **Reprendre en direct** pour revenir à la liste en temps réel.
- Cliquez sur **Imprimer la liste** pour n'imprimer que la liste, avec une case à cocher à côté de chaque nom et un en-tête indiquant le service, l'heure et le nombre de personnes.

Vérifiez chaque personne par rapport au décompte physique. La liste ne couvre que le service sélectionné ; imprimez-en une pour chaque service en cours.

## Bornes {#stations}

L'onglet **Bornes** apparaît pour les personnes disposant de **Modifier les paramètres de l'église**. Il répertorie chaque tablette d'enregistrement qui a été [enregistrée comme borne gérée](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) dans B1 Checkin, avec son nom, son mode (**Enregistrement libre**, **Enregistrement assisté** ou **Départ**), son identifiant et l'heure du **Dernier contact**. La liste s'actualise toutes les 30 secondes. Si aucune tablette n'est enregistrée, elle affiche **Aucune borne enregistrée.**

- **Configurer** -- ouvre **Configurer la borne**, où vous modifiez le **Nom de la borne** (60 caractères au maximum) et le **Mode de la borne**. Cliquez sur **Enregistrer**. La tablette prend le changement en compte à son prochain contact avec le serveur, environ toutes les 15 secondes, et revient à l'écran de démarrage dans son nouveau mode.
- **Révoquer** -- demande « Révoquer *nom de la borne* ? » et avertit que **Cet appareil perdra l'accès et devra être enregistré à nouveau.** Cliquez sur **Révoquer l'accès**. La tablette se déconnecte au prochain contact avec le serveur.

:::tip
Terminez les enregistrements en cours et videz la liste d'attente de la tablette avant de changer le mode d'une borne. Révoquez une borne lorsque vous mettez la tablette hors service ou la remplacez -- la déconnexion sur la tablette seule ne supprime pas son enregistrement.
:::

Si une modification ne peut pas être confirmée, la boîte de dialogue affiche **Impossible de vérifier la modification. Actualisez la liste.**

## Articles connexes {#related-articles}

- [Présence](index.md) -- le résumé hebdomadaire et les listes de salles du jour **Aujourd'hui**
- [Sécurité de l'enregistrement](checkin-safety.md) -- capacités, ratios de bénévoles, types d'enregistrement et personnes autorisées à récupérer un enfant
- [Paramètres d'administration et NIP de la borne](../../b1-checkin/getting-started/admin-settings.md) -- modes des bornes et enregistrement d'une borne sur la tablette
- [Départ et sécurité des enfants](../../b1-checkin/check-in/checking-out.md) -- le côté borne de la récupération
- [Guide d'enregistrement des enfants](../guides/childrens-checkin.md)
