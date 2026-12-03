---
title: "Format de leçon ouvert"
description: "Spécification du format pour les fournisseurs de curriculum tiers sur Lessons.church : l'arborescence du fournisseur et les champs JSON des flux de lieux, les actions et les fichiers médias."
---

# Format de leçon ouvert

<div class="article-intro">

Le format de leçon ouvert est un schéma JSON normalisé qui permet aux fournisseurs de contenu tiers de publier du curriculum pour Lessons.church. Toute organisation qui héberge un flux dans ce format peut être ajoutée par une église comme fournisseur externe, ce qui rend ses leçons planifiables et lisibles aux côtés de la bibliothèque intégrée.

</div>

## Fonctionnement {#how-it-works}

Un fournisseur héberge deux types de points de terminaison :

1. **Arborescence du fournisseur** -- Une seule URL qui renvoie le catalogue complet des programmes, des études, des leçons et des lieux. Chaque lieu comprend une URL de flux qui pointe vers le contenu détaillé de la leçon.
2. **Flux de lieu** -- Une URL par lieu, qui renvoie le contenu complet de la leçon (sections, actions et fichiers médias).

Lorsqu'une église ajoute l'URL de votre fournisseur dans Lessons.church, la plateforme récupère votre arborescence pour découvrir le contenu disponible, puis récupère les flux de lieux individuels à la demande.

## Arborescence du fournisseur {#provider-tree}

L'URL de votre fournisseur doit renvoyer un objet JSON ayant cette structure :

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Champs de l'arborescence {#tree-fields}

| Champ | Type | Description |
|-------|------|-------------|
| `programs[].id` | chaîne | Identifiant unique du programme |
| `programs[].name` | chaîne | Nom d'affichage |
| `programs[].slug` | chaîne | Nom convivial pour une URL |
| `programs[].image` | chaîne | URL de l'image du programme (facultatif) |
| `programs[].about` | chaîne | Description (facultatif) |
| `studies[].id` | chaîne | Identifiant unique de l'étude |
| `studies[].name` | chaîne | Nom d'affichage |
| `studies[].slug` | chaîne | Nom convivial pour une URL |
| `studies[].image` | chaîne | URL de l'image de l'étude (facultatif) |
| `lessons[].id` | chaîne | Identifiant unique de la leçon |
| `lessons[].name` | chaîne | Nom d'affichage |
| `lessons[].slug` | chaîne | Nom convivial pour une URL |
| `lessons[].title` | chaîne | Titre complet |
| `lessons[].image` | chaîne | URL de l'image de la leçon (facultatif) |
| `lessons[].description` | chaîne | Résumé de la leçon (facultatif). Texte du catalogue destiné aux enseignants qui parcourent la bibliothèque, et non à la fiche à emporter pour les parents. |
| `lessons[].bottomLine` | chaîne | Une phrase à emporter pour les parents (facultatif) |
| `lessons[].verse` | chaîne | Référence du verset à mémoriser et courte citation (facultatif) |
| `lessons[].parentQuestion` | chaîne | Une question à poser aux parents à la maison (facultatif) |
| `lessons[].parentNote` | chaîne | Note supplémentaire facultative pour les parents (markdown) |
| `venues[].id` | chaîne | Identifiant unique du lieu |
| `venues[].name` | chaîne | Nom du lieu (par ex. « Kids », « Adults », « Youth ») |
| `venues[].apiUrl` | chaîne | URL renvoyant le flux du lieu (voir ci-dessous) |

Les quatre champs « à emporter pour les parents » (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) sont facultatifs, dans l'arborescence comme dans le flux de lieu. S'ils sont omis, ils sont traités comme vides. Ne copiez pas `description` dans ces champs.

**Les lieux** représentent différentes versions d'une même leçon adaptées à différents publics (groupes d'âge, contextes, etc.).

## Flux de lieu {#venue-feed}

Le `apiUrl` de chaque lieu doit renvoyer un objet JSON conforme à ce schéma :

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Champs du flux de lieu {#venue-feed-fields}

#### Objet racine {#root-object}

| Champ | Type | Description |
|-------|------|-------------|
| `id` | chaîne | Identifiant du lieu |
| `name` | chaîne | Nom du lieu |
| `lessonId` | chaîne | Identifiant de la leçon |
| `lessonName` | chaîne | Nom d'affichage de la leçon (Lessons.church envoie ici le titre de la leçon) |
| `lessonImage` | chaîne | URL de l'image de la leçon |
| `lessonDescription` | chaîne | Résumé de la leçon (texte du catalogue) |
| `bottomLine` | chaîne | Une phrase à emporter pour les parents (facultatif) |
| `verse` | chaîne | Référence du verset à mémoriser et courte citation (facultatif) |
| `parentQuestion` | chaîne | Une question à poser aux parents à la maison (facultatif) |
| `parentNote` | chaîne | Note supplémentaire facultative pour les parents, en markdown (facultatif) |
| `studyName` | chaîne | Nom de l'étude parente |
| `studySlug` | chaîne | Nom convivial de l'étude parente |
| `programName` | chaîne | Nom du programme parent |
| `programSlug` | chaîne | Nom convivial du programme parent |
| `programAbout` | chaîne | Description du programme |
| `downloads` | tableau | Ensembles de fichiers téléchargeables, affichés sous **Téléchargements** dans la barre latérale de la leçon |
| `sections` | tableau | Sections de la leçon, dans l'ordre |

#### Section {#section}

| Champ | Type | Description |
|-------|------|-------------|
| `id` | chaîne | Identifiant de la section |
| `name` | chaîne | Titre de la section |
| `sort` | nombre | Ordre d'affichage |
| `materials` | chaîne | Matériel ou notes de préparation (facultatif) |
| `actions` | tableau | Actions ordonnées de cette section |

#### Action {#action}

| Champ | Type | Description |
|-------|------|-------------|
| `id` | chaîne | Identifiant de l'action |
| `actionType` | chaîne | L'un de : `say`, `do`, `note`, `play` (voir Types d'actions ci-dessous) |
| `content` | chaîne | Contenu texte ou libellé du média |
| `sort` | nombre | Ordre d'affichage |
| `role` | chaîne | Nom du rôle, par ex. « Leader », « Host » (facultatif) ; à indiquer là où le rôle change |
| `roleId` | chaîne | Identifiant du rôle (facultatif) |
| `files` | tableau | Fichiers médias pour les actions `play` (facultatif) |

#### Fichier {#file}

| Champ | Type | Description |
|-------|------|-------------|
| `id` | chaîne | Identifiant du fichier |
| `name` | chaîne | Nom du fichier |
| `url` | chaîne | URL de téléchargement direct |
| `streamUrl` | chaîne | URL de diffusion, par ex. un lien Vimeo (facultatif) |
| `fileType` | chaîne | Type MIME (par ex. `video/mp4`, `image/jpeg`) |
| `seconds` | nombre | Durée en secondes pour l'audio ou la vidéo (facultatif) |
| `bytes` | nombre | Taille du fichier en octets (facultatif) |
| `thumbnail` | chaîne | URL de la vignette (facultatif) |
| `loop` | booléen | Indique si le média doit être lu en boucle (facultatif, `false` par défaut) |

#### Téléchargement {#download}

| Champ | Type | Description |
|-------|------|-------------|
| `name` | chaîne | Nom de l'ensemble de téléchargement (par ex. « Printable Materials ») |
| `files` | tableau | Fichiers de cet ensemble (mêmes champs que Fichier ci-dessus) |

## Types d'actions {#action-types}

| Type | Rôle |
|------|---------|
| `say` | Texte que l'animateur lit ou paraphrase. Affiché sous forme de bulles de dialogue. Markdown. |
| `do` | Une consigne ou une activité à réaliser. Affichée sous forme de liste de contrôle. Markdown. |
| `note` | Contexte ou rappel pour le bénévole, non lu à voix haute. Markdown. |
| `play` | Lecture de média -- une vidéo, une image ou un diaporama. Doit comporter `files`. `content` est le nom affiché. |

Ce sont les quatre types que rendent la page de leçon de Lessons.church, l'application B1 et FreePlay. Toute autre valeur est ignorée par la visionneuse ; restez donc à ces quatre types. Définissez `role` sur la première action de chaque nouveau groupe de rôle à l'intérieur d'une section. La page de leçon n'imprime pas les noms de rôles ; le contenu lui-même doit donc indiquer clairement qui agit.

Lorsque Lessons.church publie son propre contenu sous forme de flux, les actions `Say`, `Do`, `Note` et `Play` deviennent ces types en minuscules, les actions `Add-on` deviennent `play`, et les actions `Download` sont retirées de `sections` (leurs ensembles figurent alors dans `downloads`).

## Construire un flux sans écrire de JSON {#building-a-feed-without-writing-json}

Le [générateur du format de leçon ouvert](./open-lesson-tools.md) à l'adresse `lessons.church/tools/olf` produit un flux de lieu à partir d'un formulaire, et le générateur de listes de leçons ouvertes à l'adresse `lessons.church/tools/oll` produit l'arborescence du fournisseur. Les deux téléchargent le JSON pour que vous l'hébergiez.

:::tip
Pour voir un exemple fonctionnel du flux en action, vous pouvez consulter l'arborescence du contenu intégré de Lessons.church à l'adresse `https://api.lessons.church/lessons/public/tree` et récupérer n'importe quelle URL de flux de lieu à partir de celle-ci.
:::

## Articles connexes {#related-articles}

- [Outils du format de leçon ouvert](./open-lesson-tools.md) -- Créer et prévisualiser des flux dans le navigateur
- [Fournisseurs tiers](./third-party-providers.md) -- Comment une église relie votre flux
- [Fournisseurs externes](../browsing/external-providers.md) -- Ce que voient les églises une fois connectées
