---
title: "Clés d'API, webhooks et applications connectées"
sidebar_label: "Paramètres développeur"
description: "Utilisez la section Développeur des paramètres de B1 Admin pour créer des clés d'API à portée limitée, configurer des webhooks avec des connecteurs Slack, Discord, Mailchimp ou JSON brut, consulter les livraisons et révoquer les applications connectées."
---

# Clés d'API, webhooks et applications connectées

<div class="article-intro">

Chaque intégration de cette section s'active depuis un seul endroit dans B1 Admin : la section **Développeur** des **Paramètres**. Ses trois onglets vous permettent de créer des **clés d'API** pour les outils qui appellent B1, de créer des **webhooks** qui envoient les événements de B1 vers d'autres outils, et de consulter les **applications connectées** qui ont reçu l'accès à votre église. Cette page passe en revue chaque onglet champ par champ ; les détails techniques des charges utiles et des signatures se trouvent dans la [référence développeur](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** (l'autorisation **Paramètres** > **Modifier** dans [Rôles et autorisations](../settings/roles-permissions.md)). Chaque onglet de la section Développeur, et chaque action qui s'y trouve, vérifie cette autorisation.
- Sachez quelle intégration vous configurez : les pages sous [Intégrations](./index.md) indiquent si elle nécessite une clé d'API, un webhook, ou aucun des deux.

</div>

## Ouvrir la section Développeur {#opening-the-developer-section}

1. Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Paramètres** et cliquez sur **Paramètres**.
2. Dans la liste **Configuration**, cliquez sur **Développeur**. La section s'ouvre avec trois onglets en forme de pastilles : **Clés d'API**, **Webhooks** et **Applications connectées**.

Vous pouvez aussi y aller directement : **/settings/developer** ouvre la section sur l'onglet **Clés d'API**, et **/settings/webhooks** l'ouvre sur l'onglet **Webhooks**. Ces deux adresses redirigent vers la page Paramètres avec la section Développeur sélectionnée.

## Clés d'API {#api-keys}

Une clé d'API permet à un autre programme d'agir dans B1 en votre nom. Utilisez-en une pour [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude avec une clé](./claude.md) ou vos propres scripts.

L'onglet **Clés d'API** liste chaque clé avec son **Nom**, sa **Clé** (le préfixe `cak_` suivi des premiers caractères et de points de suspension ; la clé complète n'est jamais affichée à nouveau), ses **Portées** (une pastille par portée), sa **Dernière utilisation** et son **Expiration**. Un tiret signifie que la clé n'a jamais été utilisée ou n'expire jamais. Lorsque vous n'avez encore aucune clé, la carte indique *Aucune clé d'API pour le moment.*

### Créer une clé {#creating-a-key}

1. Cliquez sur **Nouvelle clé d'API**.
2. Remplissez le formulaire :
   - **Nom** -- Une étiquette qui indique à quoi sert la clé, comme *Intégration Zapier*. Obligatoire.
   - **Expire le** -- Une date facultative après laquelle la clé cesse de fonctionner. *Laissez vide pour une clé qui n'expire jamais.*
   - **Portées** -- Cochez au moins une portée. Les portées sont regroupées par ressource (**personnes**, **groupes**, **dons**, **présences**, **formulaires**, **contenu**, **messagerie**, **rôles**, **paramètres**, **flux de travail**). Une portée `write` comprend la portée `read` correspondante. Voir [Choisir les portées](#choosing-scopes).
3. Cliquez sur **Enregistrer**. Si le nom est manquant ou si aucune portée n'est cochée, vous voyez *Le nom est obligatoire* ou *Sélectionnez au moins une portée*.
4. Une boîte de dialogue **Clé d'API** affiche la clé complète avec la note *Copiez votre clé d'API maintenant -- elle ne sera plus jamais affichée.* Cliquez sur **Copier** (le bouton devient **Copié**), collez la clé dans l'outil que vous connectez, puis cliquez sur **Fermer**.

:::warning
B1 ne conserve qu'une empreinte de la clé ; il est donc impossible de la revoir après la fermeture de la boîte de dialogue. Si vous la perdez, supprimez la clé et créez-en une nouvelle.
:::

Une clé est liée à la personne qui l'a créée. Elle ne peut jamais faire plus que ce que le rôle de cette personne permet, et les portées la restreignent davantage. Si le créateur perd une autorisation, toutes les clés qu'il a créées la perdent aussi.

### Choisir les portées {#choosing-scopes}

| Portée | Permet à la clé de... |
|---|---|
| `people:read` / `people:write` | Consulter / ajouter et modifier des personnes et des foyers |
| `groups:read` / `groups:write` | Consulter / modifier des groupes et leurs membres |
| `donations:read` / `donations:write` | Consulter / enregistrer des dons |
| `attendance:read` / `attendance:write` | Consulter / enregistrer des présences, des séances et des pointages |
| `forms:write` | Gérer les formulaires et leurs soumissions (il n'existe pas de portée de lecture distincte) |
| `content:read` / `content:write` | Consulter / modifier le contenu du site web, les inscriptions et les paramètres de diffusion |
| `messaging:read` / `messaging:write` | Lire les messages / aussi envoyer des textos |
| `roles:read` / `roles:write` | Consulter / modifier les rôles |
| `settings:read` / `settings:write` | Consulter / modifier les paramètres de l'église. **Obligatoire** pour Zapier, qui enregistre les webhooks à votre place |
| `workflows:read` / `workflows:write` | Consulter / exécuter et modifier les [flux de travail](../serving/workflows.md) |

Donnez à chaque clé uniquement les portées dont son intégration a besoin. Un script qui ne fait que lire votre répertoire a besoin de `people:read`, pas de `settings:write` ; un Zap qui se déclenche à l'arrivée de nouvelles personnes a besoin de `settings:write` plus `people:read`.

### Supprimer une clé {#deleting-a-key}

Cliquez sur l'icône de suppression à la fin de la ligne de la clé et confirmez *Supprimer la clé d'API « nom » ? Toute intégration qui l'utilise cessera de fonctionner.* L'accès prend fin immédiatement ; rien d'autre dans B1 ne change. Il n'existe pas de formulaire de modification pour les clés -- pour changer les portées ou l'expiration d'une clé, créez-en une nouvelle et supprimez l'ancienne.

## Webhooks {#webhooks}

Un webhook envoie un message hors de B1 chaque fois que quelque chose que vous avez choisi se produit : une personne est ajoutée, un don arrive, un formulaire est soumis, et ainsi de suite. B1 le livre à une URL que vous fournissez ou, avec un connecteur, directement dans Slack, Discord ou Mailchimp.

L'onglet **Webhooks** liste chaque webhook avec son **Nom**, son **URL**, le nombre d'**Événements** et son **Statut** (**Actif** ou **Désactivé**). Cliquez sur une ligne, ou sur son icône de modification, pour l'ouvrir ; l'icône de suppression le retire après confirmation de *Supprimer le webhook « nom » ?*. Lorsqu'aucun n'est configuré, la carte indique *Aucun webhook pour le moment -- Créez un webhook pour avertir des outils externes lorsque des personnes, des groupes ou des foyers changent.*

### Créer un webhook {#creating-a-webhook}

1. Cliquez sur **Nouveau webhook**.
2. Saisissez un **Nom**, par exemple *Zapier -- nouveaux membres*. Obligatoire.
3. Choisissez un **Type de connecteur**. Ce choix détermine ce que B1 envoie et les champs qui apparaissent ensuite :
   - **Standard (JSON brut)** -- Un message JSON signé vers n'importe quelle adresse HTTPS. Utilisez-le pour votre propre serveur ou pour tout outil d'automatisation qui accepte les webhooks entrants. Saisissez l'**URL de la charge utile**.
   - **Slack** -- Des messages de discussion lisibles publiés dans un canal Slack. Collez l'URL du webhook entrant du canal dans **URL de la charge utile**. Voir [Slack et Discord](./slack-discord.md).
   - **Discord** -- Idem pour l'URL du webhook entrant d'un canal Discord.
   - **Mailchimp** -- Aucune URL. Saisissez votre **Clé d'API Mailchimp** (*Disponible dans Mailchimp sous Compte > Extras > Clés d'API. Stockée chiffrée.*) et votre **ID d'audience** (*Disponible dans Mailchimp sous Audience > Paramètres > Nom et valeurs par défaut de l'audience*). Choisir Mailchimp présélectionne aussi les événements de personne, de membre de groupe et de membre de liste qu'il peut synchroniser, et masque les autres. Voir [Mailchimp](./services/mailchimp.md).
4. Laissez **Actif** coché. Désactivez-le pour conserver la configuration du webhook sans continuer l'envoi.
5. Sous **Événements**, cochez chaque événement que le webhook doit recevoir (au moins un). Voir [Événements auxquels vous pouvez vous abonner](#webhook-events).
6. Cliquez sur **Enregistrer**. B1 vérifie le formulaire (*Le nom est obligatoire*, *L'URL est obligatoire*, *La clé d'API est obligatoire*, *L'ID d'audience est obligatoire*, *Sélectionnez au moins un événement*) et, pour une **URL de charge utile**, refuse les adresses qui n'utilisent pas `https`, qui pointent vers `localhost` ou un réseau privé, ou qui ne se résolvent pas. Pour Mailchimp, B1 vérifie la clé et l'audience auprès de Mailchimp avant l'enregistrement.
7. Pour un webhook **Standard**, **Slack** ou **Discord**, une boîte de dialogue **Secret de signature** apparaît une seule fois : *Copiez votre secret de signature maintenant -- il ne sera plus jamais affiché. Utilisez-le pour vérifier l'en-tête X-B1-Signature de chaque livraison.* Cliquez sur **Copier**, conservez le secret avec votre intégration, puis cliquez sur **Fermer**. Slack, Discord et la plupart des outils d'automatisation ignorent la signature ; vous n'avez donc besoin du secret que si votre propre code vérifie les livraisons (voir [Vérifier les signatures](/docs/developer/api/webhooks#verifying-signatures)). Les webhooks Mailchimp n'ont pas de secret.

:::info
Zapier crée ses propres webhooks ici lorsque vous activez un Zap (nommés comme *Zapier -- person.created*) et les supprime lorsque vous le désactivez. Vous n'avez pas à les ajouter à la main, mais ils apparaissent dans cette liste et vous pouvez consulter leurs livraisons comme les autres.
:::

### Événements auxquels vous pouvez vous abonner {#webhook-events}

Les événements sont regroupés selon l'enregistrement qu'ils décrivent :

| Groupe | Événements |
|---|---|
| Personnes | `person.created`, `person.updated`, `person.destroyed` |
| Groupes | `group.created`, `group.updated`, `group.destroyed` |
| Membres de groupe | `group.member.added`, `group.member.removed`, `group.member.requested` (quelqu'un demande à rejoindre un groupe) |
| Foyers | `household.created`, `household.updated`, `household.destroyed` |
| Dons | `donation.created`, `donation.updated`, `donation.completed` (un don en attente est encaissé), `donation.refunded` |
| Dons récurrents | `subscription.created`, `subscription.cancelled` |
| Présences | `attendance.recorded`, `attendance.checkout` |
| Séances | `session.created` |
| Formulaires | `form.submission.created` |
| Événements du calendrier | `event.created`, `event.updated`, `event.destroyed` |
| Inscriptions | `registration.created`, `registration.cancelled` |
| Listes enregistrées | `list.member.added`, `list.member.removed` |

Un webhook **Mailchimp** ne peut utiliser que les événements de personne, de membre de groupe et de membre de liste. Pour le contenu de chaque charge utile, voir la [référence développeur des webhooks](/docs/developer/api/webhooks#event-catalog).

### Tester, secrets et livraisons {#testing-secrets-and-deliveries}

Ouvrez un webhook existant pour voir deux boutons supplémentaires sous les événements, ainsi qu'une liste **Livraisons récentes** sous le formulaire :

- **Envoyer un événement test** (le bouton affiche **Envoi…** pendant le traitement) -- Envoie un exemple de charge utile pour le premier événement coché, en utilisant l'adresse, le format et la signature réels du webhook, et ajoute le résultat à **Livraisons récentes** pour que vous puissiez voir la réponse. Pour un webhook **Mailchimp**, le test vérifie plutôt votre clé et votre audience auprès de Mailchimp (aucun faux abonné n'est donc écrit dans votre audience) et n'ajoute pas de ligne.
- **Régénérer le secret** (non affiché pour Mailchimp) -- Après confirmation de *Régénérer le secret de signature ? Le secret actuel cesse de fonctionner immédiatement.*, une nouvelle boîte de dialogue **Secret de signature** affiche le remplaçant une seule fois. Mettez votre intégration à jour immédiatement.
- **Livraisons récentes** -- Les 50 dernières livraisons avec leur **Événement**, leur **Statut**, leurs **Tentatives**, leur **Réponse** (le code de statut HTTP renvoyé par votre point de terminaison, ou un tiret) et leur **Date**. Tant que rien n'a été envoyé, la liste indique *Aucune livraison pour le moment.* Cliquez sur une ligne pour ouvrir le **Détail de la livraison**, qui affiche la **Charge utile** exacte envoyée par B1 et le **Corps de la réponse** reçu. Cliquez sur **Renvoyer** sur une ligne pour remettre en file d'attente la même charge utile, par exemple après avoir corrigé votre point de terminaison.

Statuts de livraison :

| Statut | Signification |
|---|---|
| **en attente** | En file d'attente ; un processus en arrière-plan l'envoie dans environ une minute |
| **réussie** | Votre point de terminaison a répondu avec un statut 2xx |
| **échouée** | La dernière tentative n'a pas obtenu de 2xx (ou a expiré après 10 secondes) ; B1 réessaiera à intervalles de plus en plus longs, d'une minute à quelques jours |
| **épuisée** | Toutes les nouvelles tentatives ont échoué, ou le webhook a été désactivé avant l'envoi de la livraison ; B1 a abandonné cette livraison |

:::warning
Trois livraisons épuisées d'affilée font passer le webhook à **Désactivé** automatiquement, afin qu'un point de terminaison défaillant n'échoue pas indéfiniment. Corrigez le point de terminaison, ouvrez le webhook, réactivez **Actif**, puis enregistrez. Toute livraison réussie réinitialise le compteur d'échecs.
:::

### Modifier ou supprimer un webhook {#editing-or-deleting-a-webhook}

Ouvrez le webhook, modifiez n'importe quel champ (y compris le **Type de connecteur** ou les événements cochés), puis cliquez sur **Enregistrer**. Cliquez sur **Supprimer** dans le formulaire, ou sur l'icône de suppression dans la liste, pour le retirer ; les livraisons cessent immédiatement. Supprimer un webhook créé par Zapier interrompra ce Zap jusqu'à ce que vous le désactiviez puis le réactiviez.

## Applications connectées {#connected-apps}

L'onglet **Applications connectées** liste les applications auxquelles vous vous êtes connecté avec votre compte B1, comme [Claude](./claude.md) connecté par son connecteur B1. Chaque ligne affiche le nom de l'**Application**, les **Portées** que vous avez approuvées lors de la connexion, la date d'**Autorisation** et la date d'**Expiration** de son accès. Les connexions expirées disparaissent de la liste d'elles-mêmes ; tant qu'aucune application n'est connectée, l'onglet indique *Aucune application n'a encore été autorisée.*

Pour couper l'accès à une application, cliquez sur **Révoquer** et confirmez *Révoquer l'accès de « nom » ?*. L'application cesse de fonctionner à sa prochaine requête ; pour l'utiliser de nouveau, vous vous reconnectez à B1 depuis l'application.

:::tip
Les applications connectées ne listent que les applications qui se sont connectées avec votre compte. Une application à laquelle vous avez donné une **clé d'API** n'apparaît pas ici -- supprimez plutôt sa clé dans l'onglet **Clés d'API**.
:::

## Articles connexes {#related-articles}

- [Intégrations](./index.md) -- Quelle intégration nécessite une clé, un webhook, ou aucun des deux
- [Slack et Discord](./slack-discord.md) -- Notifications de discussion par un webhook avec connecteur Slack ou Discord
- [Mailchimp](./services/mailchimp.md) -- Synchronisation d'audience par le connecteur Mailchimp
- [Zapier](./zapier.md) -- Une plateforme d'automatisation qui utilise une clé d'API et enregistre les webhooks à votre place
- [Rôles et autorisations](../settings/roles-permissions.md) -- Accorder l'autorisation Modifier les paramètres de l'église
- [Clés d'API](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks) et [Applications connectées et OAuth](/docs/developer/api/connected-apps) -- Référence développeur des charges utiles, en-têtes, signatures et points de terminaison REST derrière ces onglets
