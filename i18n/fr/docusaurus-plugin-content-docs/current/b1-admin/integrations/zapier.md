---
title: "Zapier"
description: "Reliez B1 Admin à Zapier pour lancer des automatisations sur les nouvelles personnes, les dons et les membres de groupe, et réécrire des enregistrements dans B1 sans programmation."
---

# Zapier

<div class="article-intro">

L'application officielle B1.church sur Zapier permet à un Zap de réagir aux événements de votre église (nouvelle personne, nouveau don, nouveau membre de groupe, …) et d'écrire des enregistrements dans B1. Aucune programmation, aucune infrastructure : vous la configurez dans l'éditeur glisser-déposer de Zapier, collez une clé API, puis activez le Zap.

</div>

:::caution En attente de l'approbation de Zapier
L'application B1.church est construite et fonctionnelle, mais elle attend encore l'examen de Zapier avant d'apparaître publiquement dans le répertoire d'applications de l'éditeur de Zaps. Tant qu'elle n'est pas approuvée, seuls les comptes invités peuvent l'utiliser. Tout ce qui suit décrit son fonctionnement une fois approuvée.
:::

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un compte [Zapier](https://zapier.com) (l'offre gratuite suffit pour quelques Zaps)
- Un administrateur d'église disposant de l'autorisation **Modifier les paramètres** dans B1Admin (vous y créerez une clé API)
- Une idée de ce que vous voulez faire — par exemple « quand une personne est ajoutée dans B1, l'ajouter à ma liste Mailchimp »

</div>

## Déclencheurs, actions et recherches {#triggers-and-actions}

### Déclencheurs

Il existe un déclencheur pour chaque [événement de webhook B1](../../developer/api/webhooks.md#event-catalog), soit 25 au total. Chaque déclencheur nécessite la portée **`settings:write`**, car l'activation du Zap enregistre un webhook pour lui. La dernière colonne indique la portée supplémentaire qui permet à Zapier de charger de vrais enregistrements de votre église lors du test du déclencheur. Sans cette portée, ou lorsque la colonne indique *exemple uniquement*, le test utilise un exemple intégré et le déclencheur fonctionne quand même.

| Déclencheur | Événement B1 | Se déclenche lorsque | Portée pour les enregistrements de test réels |
|---|---|---|---|
| Nouvelle personne | `person.created` | Une personne est ajoutée | `people:read` |
| Personne mise à jour | `person.updated` | Une fiche de personne est modifiée | `people:read` |
| Personne supprimée | `person.destroyed` | Une personne est supprimée ou anonymisée | Exemple uniquement |
| Nouveau groupe | `group.created` | Un groupe est créé | Aucune nécessaire |
| Groupe mis à jour | `group.updated` | Les paramètres d'un groupe sont modifiés | Aucune nécessaire |
| Groupe supprimé | `group.destroyed` | Un groupe est supprimé | Exemple uniquement |
| Nouveau membre de groupe | `group.member.added` | Une personne est ajoutée à un groupe | `groups:read` |
| Membre de groupe retiré | `group.member.removed` | Une personne est retirée d'un groupe | Exemple uniquement |
| Nouvelle demande d'adhésion à un groupe | `group.member.requested` | Une personne demande à rejoindre un groupe qui exige une approbation | Exemple uniquement |
| Nouveau foyer | `household.created` | Un foyer est créé | `people:read` |
| Foyer mis à jour | `household.updated` | Un foyer est modifié | `people:read` |
| Foyer supprimé | `household.destroyed` | Un foyer est supprimé | Exemple uniquement |
| Nouveau don | `donation.created` | Un don est enregistré, par saisie manuelle ou par don en ligne | `donations:read` |
| Don mis à jour | `donation.updated` | Un don existant est modifié | `donations:read` |
| Nouvel enregistrement de présence | `attendance.recorded` | La présence d'une personne est enregistrée, par pointage ou en la marquant présente | Exemple uniquement |
| Nouveau départ de présence | `attendance.checkout` | Une personne est pointée à la sortie d'un culte ou d'un cours | Exemple uniquement |
| Nouvelle session de présence | `session.created` | Une session de présence (une réunion de groupe ou de culte à une date) est créée | Exemple uniquement |
| Nouvelle soumission de formulaire | `form.submission.created` | Un formulaire est soumis | `forms:write` |
| Nouvel événement | `event.created` | Un événement de calendrier est créé | Exemple uniquement |
| Événement mis à jour | `event.updated` | Un événement de calendrier est modifié | Exemple uniquement |
| Événement supprimé | `event.destroyed` | Un événement de calendrier est supprimé | Exemple uniquement |
| Nouvelle inscription | `registration.created` | Quelqu'un s'inscrit à un événement | Exemple uniquement |
| Inscription annulée | `registration.cancelled` | Une inscription à un événement est annulée | Exemple uniquement |
| Nouveau membre de liste | `list.member.added` | L'actualisation nocturne ajoute une personne à une liste enregistrée | Exemple uniquement |
| Membre de liste retiré | `list.member.removed` | L'actualisation nocturne retire une personne d'une liste enregistrée | Exemple uniquement |

Deux de ces déclencheurs se comportent autrement que ce que leur nom laisse penser :

- **Nouveau don** ne se déclenche qu'une fois, lorsque le don est enregistré pour la première fois. Il ne se déclenche pas de nouveau lorsqu'un don en attente (un virement bancaire encore en cours de règlement, par exemple) se complète plus tard.
- **Nouveau membre de liste** et **Membre de liste retiré** ne se déclenchent que pour une [liste enregistrée](../people/lists.md#nightly-refresh) dont **Actualiser chaque nuit** est coché, et ils se déclenchent pendant cette actualisation nocturne plutôt qu'au moment où une personne commence ou cesse de correspondre.

### Actions

| Action | Ce qu'elle fait | Portée |
|---|---|---|
| Créer une personne | Ajoute une nouvelle personne à partir d'un prénom, d'un nom, et éventuellement d'un courriel et d'un téléphone mobile | `people:write` |
| Mettre à jour une personne | Modifie le prénom, le nom, le courriel, le téléphone mobile ou le statut d'appartenance d'une personne. Les champs laissés vides conservent leur valeur actuelle | `people:write` |
| Ajouter un don | Enregistre un don, avec un fonds facultatif. Laissez **Personne** vide pour un don anonyme | `donations:write` |
| Ajouter un membre de groupe | Ajoute une personne à un groupe | `groups:write` |
| Retirer un membre de groupe | Retire une personne d'un groupe. Fait échouer le Zap si elle ne fait pas partie du groupe | `groups:write` |
| Rechercher une personne | Recherche une personne par identifiant, courriel ou nom. Fait échouer le Zap si personne ne correspond | `people:read` |

L'application n'a pas d'action pour ajouter une personne à une liste enregistrée, créer un foyer ou enregistrer une présence.

### Recherches

| Recherche | Ce qu'elle fait | Portée |
|---|---|---|
| Rechercher une personne | Trouve une personne par identifiant, courriel ou nom | `people:read` |
| Rechercher un groupe | Trouve un groupe par son nom exact, sans tenir compte des majuscules | Aucune nécessaire |
| Rechercher ou créer une personne | Exécute Rechercher une personne et, si personne ne correspond, crée la personne | `people:write` |

**Rechercher une personne** utilise le premier élément parmi l'identifiant, le courriel et le nom que vous renseignez. Un courriel doit correspondre à l'adresse complète (aux majuscules près), alors qu'un nom peut correspondre à une partie d'un nom ; lorsque plusieurs personnes correspondent à un nom, la première selon le nom de famille est utilisée. Elle existe à la fois comme recherche et comme action. La recherche ne renvoie rien lorsque personne ne correspond, et l'action arrête le Zap avec une erreur. Utilisez **Rechercher ou créer une personne** lorsqu'une personne qui n'est pas encore dans B1 doit être ajoutée.

Combinez-les librement avec les plus de 7 000 applications prises en charge par Zapier.

## Configuration {#setup}

### 1. Créer une clé API B1 {#1-create-a-b1-api-key}

1. Dans B1Admin, allez dans **Paramètres → Développeur → Clés API**.
2. Cliquez sur **Nouvelle clé API**, donnez-lui un nom tel que « Zapier », et sélectionnez les portées dont le Zap a besoin.
3. **Important :** incluez toujours la portée **`settings:write`**. Zapier vérifie la clé par rapport à la liste des webhooks de B1 lors de la connexion, et les déclencheurs B1 enregistrent un webhook en votre nom lorsque le Zap est activé — les deux exigent `settings:write`. Une clé sans cette portée échoue au test de connexion, même si vos Zaps n'utilisent que des actions B1.
4. Accordez aussi les portées que vos déclencheurs, actions et recherches nécessitent. Les tableaux ci-dessus les indiquent. Par exemple, Ajouter un don nécessite `donations:write` et Créer une personne nécessite `people:write`.
5. Enregistrez. La clé complète `cak_…` n'est affichée **qu'une seule fois** — copiez-la.

### 2. Connecter Zapier à B1 {#2-connect-zapier-to-b1}

1. Dans Zapier, créez un nouveau Zap.
2. Lorsque vous choisissez pour la première fois un déclencheur ou une action B1, Zapier vous demande de **vous connecter à B1.church**.
3. Collez la clé API de l'étape 1 dans **Clé API** (laissez **URL de l'API** vide) et cliquez sur **Oui, continuer**. Zapier la valide auprès de votre église.

La connexion est enregistrée dans Zapier et réutilisée par tous les Zaps de votre compte.

### 3. Créer le Zap {#3-build-the-zap}

Choisissez un déclencheur, puis ajoutez une ou plusieurs étapes d'action. Exemples ci-dessous.

## Recettes courantes {#common-recipes}

### Ajouter les nouvelles personnes de B1 dans Mailchimp {#add-new-b1-people-to-mailchimp}

- **Déclencheur** — B1 : Nouvelle personne
- **Action** — Mailchimp : Ajouter / mettre à jour un abonné. Associez `name__first`, `name__last` et `contactInfo__email` de B1 aux champs Prénom / Nom / Courriel de Mailchimp.

### Publier les dons dans un canal Slack avec une carte plus riche que le connecteur intégré {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Déclencheur** — B1 : Nouveau don
- **Action** — Slack : Envoyer un message dans le canal. Composez la mise en page de votre choix — boutons, pièces jointes, etc. — que le [connecteur Slack intégré](./slack-discord.md) ne permet pas.

### Ajouter les nouveaux membres de groupe à un groupe Google {#add-new-group-members-to-a-google-group}

- **Déclencheur** — B1 : Nouveau membre de groupe
- **Action** — Filtre Zapier : ne poursuivre que si le `groupId` du déclencheur correspond au groupe B1 qui vous intéresse
- **Action** — B1 : Rechercher une personne (utilisez le `personId` du déclencheur pour récupérer le courriel)
- **Action** — Google Groupes : Ajouter un membre

### Transmettre les soumissions de formulaires à un outil de suivi de projets {#forward-form-submissions-to-a-project-tracker}

- **Déclencheur** — B1 : Nouvelle soumission de formulaire
- **Action** — Notion / Linear / Asana / Trello : Créer une page / un ticket / une tâche

## Fonctionnement interne des déclencheurs {#how-triggers-work-under-the-hood}

Les déclencheurs sont des **REST hooks**, et non de l'interrogation périodique — Zapier n'interroge pas B1 toutes les 15 minutes. Lorsque vous activez le Zap, Zapier demande à B1 d'enregistrer un webhook pointant vers une URL Zapier privée ; lorsque l'événement se produit, B1 envoie l'enveloppe à Zapier et votre Zap démarre **en quelques secondes**. Désactiver le Zap amène Zapier à demander à B1 de supprimer le webhook — aucun abonnement orphelin.

Cela signifie que le déclencheur ne se déclenche que pour les événements qui surviennent **après** l'activation du Zap. Il n'y a pas de rattrapage : activer un Zap ne rejoue pas les dons d'hier.

## Limites et remarques {#limits--notes}

- **Plusieurs Zaps avec le même déclencheur** enregistrent chacun leur propre webhook B1 — il n'y a pas de conflit, mais il est utile de le savoir si vous consultez **Paramètres → Développeur → Webhooks** et que vous vous demandez pourquoi trois lignes identiques `Zapier — donation.created` apparaissent.
- **Données de test lors de la configuration du Zap.** Lorsque vous créez un Zap, Zapier demande des exemples de données pour associer les champs. Pour les personnes, les groupes, les membres de groupe, les foyers, les dons et les soumissions de formulaires, il récupère les enregistrements récents de votre église, à condition que la clé dispose de la portée de lecture indiquée dans le tableau des déclencheurs. Pour tous les autres déclencheurs, et lorsque la clé n'a pas cette portée, il utilise un exemple intégré.
- **Les échecs d'action apparaissent comme erreurs de Zap** dans l'historique des tâches de Zapier. Cause fréquente : une clé API sans la bonne portée (par exemple, une action « Ajouter un don » requiert `donations:write`). Créez de nouveau la clé avec les bonnes portées et reconnectez-la dans Zapier.
- **Quotas d'appels d'API sortants** — chaque appel d'API B1 effectué par une action est décompté de votre quota de tâches Zapier, et non de quoi que ce soit côté B1.

## Dépannage {#troubleshooting}

- **« Authentication failed »** lors de la connexion — la clé API est erronée, supprimée, ou ne comporte pas `settings:write`. Créez une nouvelle clé dans B1Admin avec `settings:write` ainsi que les portées de ressources utilisées par le Zap (les portées ne peuvent pas être modifiées sur une clé existante), puis mettez à jour la connexion.
- **Le déclencheur ne se déclenche jamais** — vérifiez que le webhook a bien été enregistré : dans B1Admin, **Paramètres → Développeur → Webhooks** doit maintenant afficher une ligne nommée « Zapier — &lt;événement&gt; ». Si elle est absente, la clé API ne comportait probablement pas `settings:write` au moment de l'activation du Zap. Corrigez la clé, puis désactivez et réactivez le Zap.
- **Le déclencheur se déclenche deux fois** — Zapier renvoie parfois un événement si son accusé de réception a été perdu. Utilisez une étape « Filtre Zapier » sur un identifiant unique (par exemple l'`id` de la personne) si vous avez besoin d'une déduplication stricte.

## Voir aussi {#see-also}

- [Slack et Discord](./slack-discord.md) — notifications de discussion plus simples, sans Zapier
- [Webhooks (référence développeur)](/docs/developer/api/webhooks)
