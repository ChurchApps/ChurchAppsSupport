---
title: "Outils du format Open Lesson"
description: "Utilisez les créateurs OLF et OLL de Lessons.church pour rédiger, téléverser, prévisualiser, imprimer et télécharger les flux de lieux au format Open Lesson et les catalogues Open Lesson List."
---

# Outils du format Open Lesson

<div class="article-intro">

Lessons.church comprend deux outils dans le navigateur pour travailler avec le format Open Lesson sans écrire le JSON à la main. Le **créateur Open Lesson Format** modifie un flux de lieu unique (les sections et actions d'une leçon), et le **créateur Open Lesson List** modifie un catalogue de fournisseur de programmes, d'études, de leçons et de liens vers des lieux. Les églises accèdent aussi au créateur OLF en cliquant sur **Preview / Print** sur un horaire, ou sur **Export to OLF** sur une leçon.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Lisez la spécification [Open Lesson Format](./open-lesson-format.md) pour vous familiariser avec les noms de champs
- Connectez-vous à Lessons.church ; les outils se trouvent à `lessons.church/tools/olf` et `lessons.church/tools/oll`

</div>

## Créateur Open Lesson Format {#open-lesson-format-builder}

Ouvrez `https://lessons.church/tools/olf`. La page comporte trois zones.

### Détails du lieu {#venue-details}

Saisissez les champs d'en-tête du flux : **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (une URL), **Lesson Description** (markdown) et **Venue Name**.

### Sections {#sections}

1. Cliquez sur **+ Section**, saisissez un **Name**, puis cliquez sur **Save**.
2. Sur la ligne de la section, cliquez sur **+ Action**. Dans le formulaire d'action :
   - Choisissez le **Action Type** : **Say**, **Do**, **Play** ou **Note**.
   - Vous pouvez saisir un **Role (Optional)**, comme « Leader ». Le flux enregistre le rôle sur la première action où il change.
   - Pour Say, Do et Note, rédigez le contenu dans l'éditeur markdown. Pour Play, saisissez un **Display Name** et ajoutez des fichiers.
   - Pour les actions Play, cliquez sur **Add File** et renseignez le **Name**, l'**URL** (le lien direct vers le fichier) et, sous **Video Details**, les champs facultatifs **Thumbnail**, **Stream URL** (un lien Vimeo ou YouTube à lire dans le navigateur), **Loop Video** et **Seconds** (la durée, masquée lorsque la vidéo est en boucle). Enregistrez le fichier et répétez l'opération pour un diaporama.
3. Cliquez sur **Save** pour l'action. Elle apparaît sous la section avec son type, un aperçu de son contenu et le nombre de fichiers.
4. Utilisez les flèches haut et bas pour réordonner les sections et les actions. Cliquez sur le nom d'une section ou d'une action pour la modifier ou la supprimer.

### Fichier OLF {#olf-file}

- **Upload** -- Charge un flux `.json` existant depuis votre ordinateur dans le créateur.
- **Download** -- Enregistre le flux actuel sous le nom `olf.json`.
- **Print Preview** -- Ouvre la même boîte de dialogue d'impression qu'utilisent les églises, avec les formats **Lessons.church**, **Color Coded** et **Script**.
- **Play Media** -- Lance les fichiers de chaque action Play dans le Mode présentateur pour vérifier que les URL fonctionnent.

Le JSON du flux actuel s'affiche sous les boutons et se met à jour pendant que vous modifiez.

### Charger un flux par URL {#loading-a-feed-by-url}

Ajoutez `?feedUrl=` suivi d'une URL de flux encodée pour ouvrir directement un flux hébergé, par exemple `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. C'est ce que font l'élément **Export to OLF** du menu **Share** d'une leçon et le bouton **Preview / Print** d'un horaire. Modifier le flux chargé ne change pas la source ; téléchargez-le pour conserver vos changements.

## Créateur Open Lesson List {#open-lesson-list-builder}

Ouvrez `https://lessons.church/tools/oll` pour créer le catalogue qu'un fournisseur externe publie à son URL d'API.

1. Cliquez sur **+ Program** et saisissez l'**Id**, le **Name**, l'**Image** et la **Description** (markdown). Les identifiants doivent être uniques dans votre catalogue et stables dans le temps, car les horaires des églises les enregistrent.
2. Sur la ligne du programme, cliquez sur **+ Study** et remplissez les mêmes quatre champs.
3. Sur la ligne de l'étude, cliquez sur **+ Lesson**. En plus de **Id**, **Name**, **Image** et **Description**, une leçon comporte les champs **Parent take-home** : **Bottom line**, **Verse**, **Question** et **Optional note** (markdown). Laissez-les vides si vous n'avez rien à proposer aux parents.
4. Sur la ligne de la leçon, cliquez sur **+ Venue** et saisissez l'**Id**, le **Name** et l'**API Url** du lieu, c'est-à-dire l'adresse qui renvoie le flux OLF de ce lieu.
5. Réordonnez n'importe quel niveau avec les flèches ; cliquez sur un nom pour le modifier ou le supprimer.
6. Sous **OLL File**, cliquez sur **Download** pour enregistrer `lessons.json`, ou sur **Upload** pour poursuivre la modification d'un catalogue enregistré. `?feedUrl=` fonctionne aussi ici.

Hébergez le fichier téléchargé à une URL publique et donnez cette URL aux églises comme **URL de l'API** du fournisseur (voir [Fournisseurs tiers](./third-party-providers.md)).

:::warning
Les deux outils fonctionnent entièrement dans votre navigateur. Rien n'est enregistré dans Lessons.church ; recharger la page supprime le travail non enregistré, alors téléchargez souvent.
:::

## Articles connexes {#related-articles}

- [Format Open Lesson](./open-lesson-format.md) -- Spécification champ par champ
- [Fournisseurs tiers](./third-party-providers.md) -- Comment une église ajoute votre catalogue
- [Guides pour bénévoles](../presenting/volunteer-guides.md) -- Les formats d'impression de l'aperçu avant impression
