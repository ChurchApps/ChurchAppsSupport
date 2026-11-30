---
title: "Champs personnalisés des personnes"
description: "Référence de l'API pour les champs personnalisés des personnes dans B1 : définir des champs, lire et écrire les valeurs de chaque personne, et filtrer les personnes et les listes enregistrées selon ces valeurs."
---

# Champs personnalisés des personnes

<div class="article-intro">

Les églises ajoutent leurs propres champs aux fiches des personnes dans B1 Admin, comme une date d'expiration de vérification d'antécédents, une taille de chemise ou un statut de classe (voir [Champs personnalisés](../../b1-admin/settings/custom-fields.md)). L'API les expose sous deux ressources : un **champ** est la définition (un nom et un type), et une **valeur de champ** est ce qu'une personne a enregistré pour un champ. Chaque valeur est stockée sous forme de chaîne, quel que soit le type du champ.

</div>

:::info
Depuis novembre 2026, les églises définissent les champs personnalisés dans B1 Admin à l'aide de [packs de personnalisation](../../b1-admin/settings/customizations.md), et les champs peuvent appartenir aux groupes, aux fonds, aux dons et à d'autres fiches, en plus des personnes. Les ressources de personne de cette page fonctionnent toujours : elles lisent et écrivent les mêmes champs de personne. Pour les autres types d'objets, et pour les champs propres à un pack, utilisez les [points de terminaison Champs personnalisés et Valeurs des champs personnalisés](./endpoints/membership.md#custom-fields). Un champ possédé par un pack ne peut être modifié que par le pack : la modification ou la suppression d'un tel champ ici exige donc l'autorisation **Modifier les paramètres de l'église**, et la suppression l'archive au lieu de le supprimer.
:::

<div class="prereqs">
<h4>Avant de commencer</h4>

- Envoyez un JWT ou une [clé API](./api-keys.md) dans l'en-tête `Authorization: Bearer` à chaque requête
- La lecture des champs et des valeurs exige l'autorisation `People.View`
- La création, la modification ou la suppression de champs ainsi que l'écriture de valeurs exigent `People.Edit`

</div>

## Autorisations et périmètres

Les deux ressources se trouvent dans le module Membership et vérifient les mêmes autorisations sur les personnes que le reste de la fiche d'une personne.

| Action | Autorisation | Périmètre sur une clé API ou un jeton OAuth |
|---|---|---|
| Lister les champs, lire les valeurs | `People.View` | `people:read` (également inclus dans `people:write`) |
| Créer, modifier ou supprimer un champ ; définir ou effacer des valeurs | `People.Edit` | `people:write` |

Un [périmètre](./api-keys.md#scopes) ne fait que restreindre un identifiant. La personne derrière la clé ou le jeton doit également détenir l'autorisation.

Une requête sans l'autorisation reçoit la réponse **401** avec un objet JSON vide (`{}`). Tout est limité à l'église à laquelle appartient l'identifiant. Un `churchId` envoyé dans le corps d'une requête est ignoré.

## Champs

| Méthode et chemin | Objet |
|---|---|
| `GET /membership/personfields` | Lister les champs de l'église, triés par `sort` puis par `name` |
| `POST /membership/personfields` | Créer (sans `id`) ou modifier (avec `id`) un ou plusieurs champs. Le corps est un tableau |
| `DELETE /membership/personfields/:id` | Supprimer un champ et toutes les valeurs enregistrées pour lui |

Un champ possède les propriétés suivantes :

| Propriété | Type | Remarques |
|---|---|---|
| `id` | chaîne | Attribué par l'API à la création du champ. Envoyez-le pour modifier un champ |
| `churchId` | chaîne | Toujours défini à partir de l'identifiant |
| `name` | chaîne | Le libellé que le personnel voit dans B1 Admin. 100 caractères au maximum |
| `fieldType` | chaîne | L'un des six [types de champs](#field-types) |
| `choices` | chaîne | `Multiple Choice` uniquement. Une **chaîne** JSON contenant un tableau d'objets `{ "value": "...", "text": "..." }`. Omise de la réponse lorsque le champ n'en a aucun |
| `sort` | nombre | Nombre entier facultatif utilisé pour ordonner la liste |

Créez deux champs :

```http
POST /membership/personfields
Authorization: Bearer <token>
Content-Type: application/json

[
  { "name": "Background check expires", "fieldType": "Date" },
  {
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

La réponse contient les champs enregistrés, dans l'ordre où vous les avez envoyés, chacun avec son `id` :

```json
[
  { "id": "a1B2c3D4e5F", "churchId": "AbC123XyZ90", "name": "Background check expires", "fieldType": "Date" },
  {
    "id": "g6H7i8J9k0L",
    "churchId": "AbC123XyZ90",
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Points à connaître lors de l'enregistrement des champs :

- **Rien n'est validé.** L'API enregistre `name`, `fieldType` et `choices` tels qu'envoyés. Elle ne vérifie ni que `fieldType` est l'un des six types, ni que `choices` est un JSON valide ; vérifiez donc ces deux points avant l'envoi.
- **Envoyez le champ entier lors d'une modification.** En particulier, omettre `choices` dans une modification l'efface.
- **Modifier `fieldType` ne convertit pas les valeurs enregistrées.** Les valeurs déjà enregistrées conservent la chaîne qu'elles avaient.

`DELETE /membership/personfields/:id` supprime d'abord les valeurs du champ, puis le champ, et renvoie `{}`. Il n'y a pas d'annulation possible.

## Types de champs {#field-types}

`fieldType` est l'un des noms que B1 Admin propose lors de la création d'un champ. L'API ne vérifie pas une valeur par rapport au type de son champ. Les formats ci-dessous sont ceux qu'écrit B1 Admin et que ses écrans de profil, de recherche et de liste attendent ; utilisez donc les mêmes.

| `fieldType` | `value` stockée | Exemple |
|---|---|---|
| `Textbox` | Le texte tel que saisi | `"Blue"` |
| `Whole Number` | Le nombre sous forme de chaîne | `"3"` |
| `Decimal` | Le nombre sous forme de chaîne | `"12.5"` |
| `Date` | La date au format `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` ou `False`, avec une majuscule initiale | `"True"` |
| `Multiple Choice` | La `value` du choix sélectionné, et non son `text` | `"M"` |

- B1 Admin affiche une valeur `Yes/No` égale à `True` comme Oui, et `False` comme Non ; il n'affiche rien pour toute autre chaîne.
- B1 Admin affiche une valeur `Multiple Choice` comme le `text` du choix correspondant, ou comme la valeur brute lorsqu'aucun choix ne correspond.
- Une valeur peut contenir jusqu'à 4 000 caractères.

## Valeurs de champs {#field-values}

| Méthode et chemin | Objet |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Chaque valeur enregistrée pour une personne |
| `GET /membership/personfieldvalues/field/:fieldId` | La valeur d'un champ pour chaque personne qui en a une |
| `POST /membership/personfieldvalues` | Définir ou effacer des valeurs. Le corps est un tableau de `{ personId, fieldId, value }` |

Une valeur possède un `id`, un `churchId`, un `personId`, un `fieldId` et une `value`. Il existe au plus une valeur par personne et par champ, et une personne qui n'a jamais eu un champ renseigné n'a pas de ligne pour lui. Traitez une valeur absente comme vide.

Définissez une valeur et effacez-en une autre pour la même personne :

```http
POST /membership/personfieldvalues
Authorization: Bearer <token>
Content-Type: application/json

[
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" },
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "g6H7i8J9k0L", "value": "" }
]
```

```json
[
  { "id": "m1N2o3P4q5R", "churchId": "AbC123XyZ90", "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" }
]
```

- **Les valeurs sont associées à la personne et au champ.** Vous n'envoyez jamais l'`id` d'une valeur. Publier une valeur pour une personne et un champ qui en ont déjà une la remplace.
- **Une valeur vide supprime la ligne.** Envoyez `""` ou `null`, ou omettez `value`, pour effacer un champ. Il n'existe pas de route `DELETE` pour les valeurs.
- **La réponse est l'ensemble complet des valeurs de la personne.** Pour chaque personne nommée dans la requête, l'API renvoie toutes les valeurs qu'elle possède désormais, y compris celles des champs que vous n'avez pas envoyés.
- **Les identifiants ne sont pas vérifiés.** L'API ne confirme pas que `personId` et `fieldId` existent avant d'enregistrer une valeur.

## Filtrer les personnes et les listes enregistrées {#filtering-people-and-saved-lists}

Les champs personnalisés peuvent filtrer les personnes à deux endroits. Les deux comparent à la chaîne enregistrée ; utilisez donc les formats décrits dans [Types de champs](#field-types).

**Recherche de personnes.** `POST /membership/people/advancedSearch` accepte un tableau de conditions (voir [Points de terminaison Membership](./endpoints/membership.md#people)). Une condition dont `field` est `personField_` suivi de l'identifiant d'un champ filtre sur ce champ :

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Les conditions sur les champs personnalisés sont combinées avec ET, avec les conditions standard éventuelles de la même requête. Une condition qui nomme un champ inexistant ne renvoie personne.

**Listes enregistrées.** Une [liste enregistrée](../../b1-admin/people/lists.md) stocke son filtre sous forme d'arborescence `rules` sur `/membership/lists`. Une condition sur un champ personnalisé dans cette arborescence utilise le fournisseur `field` et place l'identifiant du champ dans `entityId` :

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Envoyez `{ "rules": ... }` à `/membership/lists/preview` (nécessite `People.View`) pour obtenir les personnes correspondantes sans enregistrer de liste.

Les opérateurs dépendent du type du champ :

| `fieldType` | Opérateurs |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Les deux côtés sont lus comme des nombres |
| `Date` | `equals` (le même jour civil), `greaterThan` (après), `lessThan` (avant) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, sans tenir compte de la casse. `contains` est la valeur par défaut |

Seules les valeurs enregistrées sont comparées ; une personne sans valeur pour le champ ne correspond donc jamais, quel que soit l'opérateur. Un nombre ou une date qui ne peut pas être lu ne correspond pas non plus.

## Actions Définir le champ

Deux automatisations peuvent écrire un champ personnalisé sans appeler les points de terminaison ci-dessus : l'action **Définir le champ** d'une étape de flux de travail (voir [Définir un champ](../../b1-admin/serving/workflows.md#setting-a-field)) et l'action `setField` d'une liste enregistrée, qui s'exécute pour chaque personne que l'actualisation nocturne ajoute à la liste. Les deux désignent leur cible dans une propriété `field`. Un champ personnalisé est désigné par `personField_` suivi de l'identifiant du champ, la même forme que celle utilisée par la recherche de personnes :

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **La valeur est enregistrée telle quelle.** Elle suit les mêmes règles que `POST /membership/personfieldvalues` : elle n'est pas vérifiée par rapport au type du champ, et une valeur vide efface ce que la personne avait.
- **Un identifiant de champ inconnu est rejeté.** Si l'église n'a aucun champ portant cet identifiant (par exemple parce que le champ a été supprimé), rien n'est écrit. Un flux de travail consigne l'action en échec dans l'historique de la carte et passe aux actions restantes de l'étape. Une actualisation de liste consigne l'erreur et poursuit le reste de l'actualisation.
- **Une action de flux de travail peut aussi porter `fieldLabel`.** B1 Admin y enregistre le nom du champ, et l'historique de la carte l'affiche à la place de la clé `personField_`.
- Un `field` sans préfixe désigne plutôt l'un des champs de personne intégrés.

## Pages connexes

- [Champs personnalisés](../../b1-admin/settings/custom-fields.md) -- Comment le personnel de l'église définit les champs et les remplit depuis B1 Admin
- [Clés API](./api-keys.md) -- Créer une clé et choisir ses périmètres
- [Points de terminaison Membership](./endpoints/membership.md) -- Les points de terminaison des personnes auxquels ces champs se rattachent
