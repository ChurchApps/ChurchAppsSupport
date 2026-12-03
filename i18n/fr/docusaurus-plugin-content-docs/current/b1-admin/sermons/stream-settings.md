---
title: "Paramètres de diffusion"
description: "Choisissez les onglets de contenu affichés à côté de votre diffusion en direct dans B1 Admin : les onglets intégrés Clavardage et Prière et les onglets URL externe, avec icônes, ordre et suppression."
---

# Paramètres de diffusion

<div class="article-intro">

La page Paramètres de diffusion contrôle les **onglets de contenu** qui apparaissent à côté de la vidéo sur la page de diffusion en direct de votre église. Utilisez-la pour activer les onglets intégrés **Clavardage** et **Prière**, et pour ajouter des onglets **URL externe** qui renvoient les spectateurs vers un bulletin, des notes de prédication, une page de dons ou tout autre lien. Les onglets apparaissent aux spectateurs dans l'ordre que vous définissez ici.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Ayez prêtes les adresses web de tous les liens que vous souhaitez afficher à côté de la diffusion.

</div>

## Ouvrir les paramètres de diffusion

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Prédications** et cliquez sur **Paramètres**. Vous pouvez aussi aller directement à **/sermons/settings**.
2. La page s'intitule **Paramètres de diffusion** (« Choisissez les onglets affichés à côté de votre diffusion en direct ») et contient une seule zone, **Onglets de contenu**, qui liste vos onglets dans l'ordre où les spectateurs les voient. Chaque ligne affiche l'icône de l'onglet et son **Texte de l'onglet** ; le nom d'un onglet URL externe est un lien qui ouvre son adresse dans un nouvel onglet du navigateur afin que vous puissiez la vérifier.
3. Survolez une ligne pour afficher ses boutons **Monter**, **Descendre** et **Modifier**.

Si vous n'avez encore ajouté aucun onglet, la liste est vide et la page de diffusion n'affiche que la vidéo et les horaires de service.

## Types d'onglets

Chaque onglet possède un **Type de lien** :

- **URL externe** -- Ouvre une adresse web que vous saisissez. La boîte de dialogue indique « L'URL externe s'ouvrira dans un nouvel onglet », de sorte que les spectateurs gardent la diffusion ouverte pendant qu'ils consultent le lien. C'est la valeur par défaut d'un nouvel onglet.
- **Clavardage** -- Le clavardage en direct intégré. Le clavardage s'ouvre et se ferme autour de chaque service selon les paramètres **Activer le clavardage - minutes avant** et **Activer le clavardage - minutes après** du service, dans [Horaires de diffusion en direct](./live-streaming.md#configuring-chat-and-video-settings). Les animateurs disposant de l'autorisation **Clavardage des animateurs** reçoivent aussi un onglet privé **Clavardage des animateurs** ; voir [Ajouter des animateurs de diffusion](./live-streaming.md#adding-streaming-hosts).
- **Prière** -- La fonction intégrée de demandes de prière.

Les onglets Clavardage et Prière n'ont pas besoin d'URL ; toute adresse saisie pour l'un d'eux est effacée lors de l'enregistrement.

## Ajouter un onglet

1. Dans la zone **Onglets de contenu**, cliquez sur **Ajouter**. La boîte de dialogue **Créer un nouvel onglet** s'ouvre (« Configurer les paramètres de l'onglet de la barre latérale de diffusion »).
2. Sous **Affichage de l'onglet**, saisissez l'étiquette que verront les spectateurs dans **Texte de l'onglet** (par exemple « Bulletin » ou « Clavardage »). Cliquez sur la case **Icône** pour ouvrir le sélecteur d'icônes et choisissez-en une ; un nouvel onglet commence avec l'icône de lien.
3. Sous **Configuration du lien**, choisissez le **Type de lien** : **URL externe**, **Clavardage** ou **Prière**.
4. Pour un onglet **URL externe**, saisissez l'adresse complète (par exemple `https://example.com`) dans la case **URL externe** qui apparaît.
5. Cliquez sur **Enregistrer l'onglet**. Le bouton affiche **Enregistrement...** pendant le stockage de l'onglet, puis la boîte de dialogue se ferme et le nouvel onglet apparaît à la fin de la liste.

Si vous laissez **Texte de l'onglet** vide, la boîte de dialogue affiche « Veuillez saisir un texte valide » ; un onglet URL externe sans adresse affiche « Saisissez une URL valide ». Cliquez sur **Annuler** (ou sur le bouton de fermeture dans le coin) pour quitter sans enregistrer.

:::tip
Donnez à chaque onglet une étiquette courte et claire. Sur les petits écrans, la barre latérale de diffusion dispose de peu de place ; un ou deux mots (« Notes », « Dons », « Clavardage ») fonctionnent mieux.
:::

## Modifier un onglet

1. Survolez l'onglet et cliquez sur **Modifier** (le crayon). La boîte de dialogue **Modifier l'onglet** s'ouvre avec les paramètres actuels de l'onglet.
2. Modifiez le **Texte de l'onglet**, l'**Icône**, le **Type de lien** ou l'**URL externe** selon vos besoins.
3. Cliquez sur **Enregistrer l'onglet**.

## Réordonner les onglets

Les onglets sont présentés aux spectateurs dans l'ordre de la liste. Survolez un onglet et cliquez sur **Monter** ou **Descendre** pour changer sa position. Le nouvel ordre est enregistré immédiatement ; il n'y a pas de bouton Enregistrer distinct. Le premier onglet n'a pas de flèche **Monter** et le dernier n'a pas de flèche **Descendre**.

## Supprimer un onglet

1. Survolez l'onglet et cliquez sur **Modifier**.
2. Cliquez sur **Supprimer** en bas à gauche de la boîte de dialogue. La fenêtre **Supprimer l'onglet** demande « Êtes-vous sûr de vouloir supprimer cet onglet ? Cette action est irréversible. »
3. Cliquez sur **Supprimer** pour confirmer (le bouton affiche **Suppression...** pendant le traitement), ou sur **Annuler** pour conserver l'onglet.

:::info
Supprimer un onglet Clavardage ou Prière le retire seulement de la barre latérale ; cela ne supprime pas l'historique du clavardage et ne modifie pas les paramètres de clavardage d'un service. Vous pouvez ajouter de nouveau l'onglet à tout moment.
:::

## Vérifier le résultat

Ouvrez **Horaires de diffusion en direct** et cliquez sur **Voir votre diffusion** pour ouvrir votre page de diffusion publique (`https://yourchurch.b1.church/stream`) dans un nouvel onglet du navigateur. Vos onglets apparaissent à côté du lecteur, dans l'ordre que vous avez défini. L'écran **Diffusion** de l'application membre affiche les mêmes onglets sous le lecteur. Voir [Diffusion en direct (membres)](../../b1-church/content/live-streaming.md) pour ce que voient les spectateurs.

## Articles connexes

- [Diffusion en direct](./live-streaming.md) -- Planifier les services et régler les heures de clavardage et de démarrage anticipé
- [Gérer les prédications](./managing-sermons.md) -- Ajouter les prédications et les URL de diffusion en direct permanentes que vos services diffusent
- [Apparence](../website/appearance.md) -- Les couleurs et le logo qu'utilise votre page de diffusion
- [Rôles et autorisations](../settings/roles-permissions.md) -- Accorder **Modifier les services** et **Clavardage des animateurs**
