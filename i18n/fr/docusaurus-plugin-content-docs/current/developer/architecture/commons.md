---
title: "Contenu Commons"
description: "Comment les chants, leçons et modèles soumis par les utilisateurs passent par la file de modération partagée dans Server Admin de B1 Admin, de la soumission à la publication."
---

# Contenu Commons — Bibliothèque d'actifs partagée et modération

Le contenu soumis par les utilisateurs et partagé entre les produits (chants WorshipCommons, leçons Lessons.church, modèles FreeShow, modèles de site web B1) passe par une seule file de modération plutôt que par un flux d'examen propre à chaque produit. Cette page décrit le cycle de vie des soumissions et des approbations, le modèle de données des actifs partagés et l'emplacement de la modération.

## L'ossature des actifs

Deux tables portent chaque élément des commons, quel que soit le produit :

- **`assets`** — la ligne d'identité publique. `status` : `pending` | `published` | `unpublished` | `removed`. Les données propres à chaque type (détails des chants, auteurs) se trouvent dans des tables satellites reliées par `assetId`.
- **`assetFiles`** — chaque fichier attaché à un actif (audio, images, documents), qui remplace les anciennes colonnes `path` et `files` (séparées par des virgules) des tables de contenu individuelles.
- **`submissions`** — l'unité de modération. Cycle de vie : `draft → pending → approved | rejected | withdrawn`. Une soumission peut être un tout nouvel actif ou une modification d'un actif déjà publié, par son auteur d'origine ou par un tiers.

L'approbation d'une soumission déclenche un **hook de publication** propre au produit (`Api/src/modules/commons/helpers/publishHooks/`, par ex. `song.ts`), qui développe la soumission dans les enregistrements propres au produit.

## Déroulement de la soumission

`CommonsSubmissionController` (`Api/src/modules/commons/`) est l'API destinée aux utilisateurs finaux : créer un brouillon, pré-signer et joindre des fichiers, soumettre pour examen ou retirer une soumission. Ses véritables clients sont les sites producteurs externes (le site WorshipCommons, Lessons.church, FreeShow, la galerie de modèles de site web B1), et non B1Admin.

## Utilisation côté église

Au-delà de la modération, B1Admin lit aussi directement l'ossature des commons : la recherche « Add Song » de Serving → Songs couvre chaque chant WorshipCommons publié, en plus de la base de chants externe existante, et affiche chacun avec un badge de confiance (les chants prêts pour le dimanche ont franchi la porte d'écoute décrite ci-dessous) et un badge de licence. Sélectionner un chant copie sa fiche dans le nouvel arrangement et relie le nouveau `SongDetail` à sa source via `songDetailLinks`. C'est le seul cas où le B1Admin d'une église touche directement aux données des commons, plutôt que par les outils Server Admin réservés au personnel. Voir la section [Chants gratuits de WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) de la documentation d'aide pour la description destinée aux églises.

## File de modération

La file se trouve dans **B1Admin → Server Admin → Commons** (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`), protégée par la permission `Permissions.server.admin`, la même qui protège Churches, Impersonate et Jobs sur cette page. Il s'agit d'un outil interne réservé au personnel de ChurchApps, que les églises individuelles ne voient pas.

Trois sous-onglets :

- **Queue** — chaque soumission en attente, tous produits confondus, filtrable par produit ou type d'actif. Chaque ligne affiche un badge indiquant s'il s'agit d'un nouvel actif, d'une modification par l'auteur ou d'une modification par un tiers, le bilan des approbations de l'auteur de la soumission, un résumé des différences de champs et de fichiers, et son âge (signalé au-delà de 72 h). **Review** ouvre un panneau avec les différences champ par champ, les aperçus des fichiers et un aperçu en lecture seule du produit ; Approve et Reject disposent de raccourcis clavier (j/k pour naviguer, a/r pour agir).
- **Reports** — signalements de droits d'auteur et de politique ou de qualité concernant les actifs publiés, répartis en deux files et en un historique des signalements traités. Un membre du personnel prend en charge un signalement, puis le résout avec une décision (maintenu, rejeté ou doublon) et une action (aucune, dépublier ou supprimer).
- **Assets** — un navigateur consultable du contenu publié, avec des actions par actif : mettre en avant, dépublier ou republier, ou supprimer (motif : droits d'auteur ou politique). Pour les chants, la **porte d'écoute** est ce qui fait d'un chant un chant « prêt pour le dimanche » : le personnel le marque une fois qu'il a écouté chaque tonalité publiée et confirmé que la partition, les accords et les diapositives sont tous présents.

Chaque point de terminaison sous `/commons/admin/*` (`CommonsAdminController.ts`) revérifie de façon indépendante la permission server-admin.

:::info
Cette conception n'a volontairement qu'une seule file : l'interface de modération `/admin` propre à WorshipCommons a été retirée au profit de l'acheminement des soumissions de chaque produit vers les outils Server Admin de B1Admin.
:::

## Périmètre

Le module commons de l'Api, B1Admin (Server Admin) et les sites producteurs externes : WorshipCommons, Lessons.church, FreeShow, et les modèles du créateur de site web B1.
