---
title: "Choisir un service"
description: "Choisissez le culte auquel vous participez dans l'écran des services de B1 Checkin : il définit horaires et groupes affichés pour la suite."
---

# Choisir un service

<div class="article-intro">

La première étape de tout enregistrement consiste à choisir le service auquel vous participez. L'écran des services apparaît juste après le chargement de l'application et détermine les créneaux de culte et les groupes disponibles pour la suite du parcours d'enregistrement.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Connectez-vous](../getting-started/logging-in.md) à l'application B1 Church Checkin et sélectionnez votre église
- Vérifiez que votre administrateur d'église a [configuré les services et les créneaux de culte](../../b1-admin/attendance/setup.md) dans B1 Admin

</div>

## Fonctionnement

1. Après la connexion (ou après la connexion automatique lors des visites suivantes), l'application affiche l'**écran des services**.
2. Vous voyez la liste de tous les services configurés pour votre église. Chaque service apparaît sous forme de ligne affichant son nom (par exemple « Culte du dimanche matin » ou « Soirée du mercredi ») et, en dessous, le **campus** auquel il appartient.
3. Appuyez sur le service auquel vous participez. La ligne affiche un indicateur de chargement pendant le chargement du service.

L'application charge les créneaux de culte et les groupes associés à ce service, puis vous mène à l'[écran de recherche des membres](./looking-up-members.md), ou au [clavier de codes de sortie](./checking-out.md) sur un poste de sortie.

Sur un poste d'enregistrement assisté, un service dont la [liste d'attente](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage) contient encore des entrées affiche **Reprendre la liste d'attente** ainsi que le nombre sous son nom.

## Lorsque l'enregistrement n'est pas ouvert

Si votre administrateur a attribué à un créneau de culte un [calendrier d'enregistrement](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule), l'application ne permet aux familles de choisir ce créneau que lorsque sa fenêtre d'enregistrement est ouverte. Les créneaux dont la fenêtre est fermée actuellement restent visibles sur [l'écran du foyer](./household-review.md), mais sont marqués **Fermé** (par exemple **Fermé · ouvre dim. 9:30**) au lieu de proposer un bouton de groupe.

Si tous les créneaux de culte du service que vous avez touché sont fermés, l'application vous indique quand l'enregistrement ouvre, par exemple **« L'enregistrement pour ce service ouvre dim. 9:30. »** (Si aucune heure d'ouverture ne peut être affichée, le message indique **« L'enregistrement n'est pas ouvert pour ce service actuellement. »**) Appuyez sur **Retour** pour revenir à la liste des services et en choisir un autre, ou attendez l'ouverture de la fenêtre et réessayez. Un [poste de sortie](../getting-started/admin-settings.md#self-service-and-manned-stations) ignore l'horaire, puisqu'il ne fait que des sorties.

:::info
Les fenêtres d'enregistrement suivent le fuseau horaire du site du service. Si ce site n'a pas de fuseau horaire défini, c'est celui de votre église qui est utilisé. Si un créneau de culte semble s'ouvrir à la mauvaise heure, demandez à votre administrateur de vérifier le fuseau horaire dans les paramètres du site ou de l'église. Sur l'écran du foyer, la borne utilise également l'horloge de la tablette pour ouvrir et fermer les créneaux : assurez-vous donc que la tablette est réglée sur la bonne heure et le bon fuseau horaire.
:::

:::info
Les services sont configurés par l'administrateur de votre église dans B1 Admin, dans la section Présence. Si vous ne voyez pas le service attendu, demandez à votre administrateur de vérifier qu'il a bien été créé dans la [configuration de la présence](../../b1-admin/attendance/setup.md).
:::

## Si la liste est vide ou ne se charge pas

- **Aucun service configuré** -- aucun service n'existe dans B1 Admin. Créez-les en suivant le [guide de configuration de la présence](../../b1-admin/attendance/setup.md), puis touchez **Réessayer**.
- **Impossible de charger les services.** -- la tablette n'a pas pu joindre le serveur. Vérifiez la connexion Wi-Fi et touchez **Réessayer**. Voir [Dépannage et fonctionnement hors ligne](../getting-started/troubleshooting.md).

## Changer de service plus tard

La borne reste sur le service choisi jusqu'à ce que quelqu'un le modifie. Pour changer -- par exemple, passer du culte du matin à un événement du soir -- ouvrez les [Paramètres d'administration](../getting-started/admin-settings.md) (sept touchés sur le logo de l'en-tête, plus le NIP s'il en est défini) et touchez **Changer de service**.

## Ce qui se passe en coulisses

Lorsque vous sélectionnez un service, l'application récupère tout ce dont le reste du parcours a besoin :

- les **créneaux de culte** de ce service (par exemple, un même service peut comporter un créneau à 9:00 et un autre à 11:00), y compris leurs fenêtres d'enregistrement ;
- les **groupes** disponibles à chaque créneau de culte (par exemple Crèche, Maternelle, Élémentaire), avec leurs tranches d'âge et de niveau, leur capacité et leur état fermé ;
- les **liens groupe-créneau** qui déterminent quels groupes sont disponibles à quels créneaux ;
- l'**annonce d'enregistrement** de l'église et la **date de passage au niveau supérieur** ;
- les **modèles d'étiquettes** du [Concepteur d'étiquettes](../../b1-admin/attendance/labels.md). La dernière copie est aussi enregistrée sur la tablette afin que les étiquettes continuent de s'imprimer avec votre conception si ce téléchargement échoue plus tard.

Ces données sont conservées en mémoire afin que la suite du processus d'enregistrement soit rapide et réactive. Elles sont actualisées à chaque sélection d'un service ; après avoir modifié des groupes ou des étiquettes dans B1 Admin, utilisez **Changer de service** sur la borne pour récupérer les changements.

:::tip
Si votre église n'a configuré qu'un seul service, vous devez tout de même le toucher pour continuer. L'application ne sélectionne pas automatiquement un service unique.
:::

## Étape suivante

Après avoir sélectionné un service, vous [rechercherez votre famille](./looking-up-members.md) par numéro de téléphone ou par nom.

## Articles connexes {#related-articles}

- [Configuration de la présence](../../b1-admin/attendance/setup.md) -- créer les services
- [Paramètres d'administration et NIP de la borne](../getting-started/admin-settings.md) -- changer de service
- [Rechercher des membres](./looking-up-members.md)
