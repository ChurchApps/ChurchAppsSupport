---
title: "Fournisseur de contenu FreePlay"
description: "Ce que doit fournir un fournisseur de contenu pour relier une bibliothèque de leçons à FreePlay : logo, modèle de connexion, points de terminaison du catalogue et des listes de lecture, et formats des médias."
---

# Fournisseur de contenu FreePlay

<div class="article-intro">

FreePlay est le lecteur multimédia de ChurchApps pour la diffusion en continu des leçons et d'autres contenus vidéo sur les téléphones, les tablettes et les téléviseurs. Si vous disposez d'une bibliothèque de contenus de leçons et souhaitez la rendre disponible dans FreePlay, ce guide présente tout ce que vous devez fournir.

</div>

## Image de marque

Avant de pouvoir commencer l'intégration, nous avons besoin :

- **Logo** -- Une image de logo au format **16:9** (utilisée pour les cartes de fournisseur dans l'interface FreePlay)
- **Nom de marque** -- Le nom privilégié à afficher pour votre organisation dans FreePlay

## Points de terminaison de l'API

FreePlay communique avec votre service par un petit ensemble de points de terminaison REST. Nous écrivons un adaptateur personnalisé pour chaque fournisseur, de sorte que la structure exacte des URL est flexible, mais les informations ci-dessous sont celles dont nous avons besoin.

### Authentification

Choisissez le modèle qui convient à votre contenu :

| Modèle | Quand l'utiliser | Ce dont nous avons besoin |
|-------|-------------|--------------|
| **Aucun** | Contenu public, aucune connexion requise | Rien -- nous appelons directement vos points de terminaison du catalogue |
| **OAuth (PKCE)** | Connexion web/mobile | URL d'autorisation, point de terminaison d'échange de jetons, identifiant client, portées |
| **Flux d'appareil** | Recommandé pour les applications TV (l'utilisateur saisit un court code sur son téléphone) | Point de terminaison d'autorisation d'appareil, point de terminaison d'interrogation des jetons, identifiant client |

:::tip
Si votre contenu nécessite une authentification, le point de terminaison d'authentification renvoie un **jeton utilisateur** que FreePlay transmet aux points de terminaison de navigation et de leçons pour autoriser l'accès.
:::

### Navigation / Catalogue

Un point de terminaison (ou un ensemble de points de terminaison) qui renvoie une **arborescence de dossiers** de toutes les leçons disponibles.

- Il peut s'agir d'un **appel unique** qui renvoie l'arborescence complète, ou de **plusieurs appels** où chacun renvoie un niveau à mesure que l'utilisateur descend dans l'arborescence.
- Chaque élément de l'arborescence doit comprendre :

| Champ | Obligatoire | Description |
|-------|-------------|-------------|
| `id` | Oui | Un identifiant unique du dossier |
| `name` | Oui | Nom d'affichage du dossier |
| `thumbnail` | Recommandé | Une URL de vignette au format **16:9** |

### Liste de lecture de la leçon

Un point de terminaison qui renvoie la **liste de lecture des fichiers multimédias** d'une seule leçon.

Chaque élément de la liste de lecture doit comprendre :

| Champ | Obligatoire | Description |
|-------|-------------|-------------|
| `title` | Oui | Titre d'affichage de l'élément multimédia |
| `mediaType` | Oui | `video` ou `image` |
| `url` | Oui | Lien de téléchargement direct vers le fichier (voir [Formats des médias](#media-formats) ci-dessous) |
| `thumbnail` | Recommandé | Une image de vignette pour l'élément |
| `duration` | Recommandé | Durée en secondes (pour les vidéos) |

## Formats des médias {#media-formats}

FreePlay télécharge les fichiers directement ; chaque élément multimédia doit donc disposer d'un **lien direct** (pas de lecteurs intégrés ni de redirections de page).

| Type | Formats acceptés |
|------|-----------------|
| Vidéo | **MP4** (obligatoire pour une lecture multiplateforme sur les appareils Apple et Android) |
| Image | JPG, PNG ou GIF |

## Remarques

- Une **API REST renvoyant du JSON** est le modèle d'intégration habituel, mais comme nous écrivons un adaptateur personnalisé pour chaque fournisseur, nous pouvons travailler avec à peu près n'importe quel format d'API.
- Si vous souhaitez devenir fournisseur de contenu FreePlay, contactez-nous sur [Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) ou ouvrez un ticket sur [GitHub](https://github.com/ChurchApps/ChurchAppsSupport/issues).
