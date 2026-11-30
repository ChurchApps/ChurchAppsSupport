---
title: "Lots"
description: "Examinez les importations en masse et les actions groupées sur les personnes exécutées dans B1 Admin, voyez quelles fiches chacune a touchées, et annulez un lot dans les 30 jours."
---

# Lots

<div class="article-intro">

Chaque modification en masse dans B1 Admin est enregistrée comme un **lot** : une importation depuis l'outil de transfert B1, une mise à jour ou une suppression en masse de personnes, ou l'ajout et le retrait de nombreux membres de groupe à la fois. La page **Lots** les répertorie, indique exactement quelles fiches chacun a touchées, et vous permet d'annuler un lot qui a mal tourné en rétablissant les fiches concernées dans leur état antérieur.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les paramètres de l'église** (dans la section **Contenu** des autorisations d'un rôle). Elle ouvre le menu **Paramètres**, y compris **Lots**. Voir [Rôles et autorisations](./roles-permissions.md).
- Il ne s'agit pas des lots de dons. Les lots de dons et de dépôts se trouvent sous **Dons > Lots** ; voir [Lots de dons](../donations/batches.md).

</div>

## Ouvrir la page Lots {#opening-the-batches-page}

1. Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin) et développez **Paramètres**.
2. Cliquez sur **Lots**. Vous pouvez aussi y aller directement à **/settings/batches**, ou taper « tâches par lots » ou « modifications en masse » dans la recherche du menu Jump.

La page s'intitule **Lots**, avec le sous-titre *Examiner et annuler les importations et actions en masse*. Elle répertorie les 500 lots les plus récents, du plus récent au plus ancien. Tant qu'aucune action en masse ou importation n'a été exécutée, elle affiche **Aucun lot trouvé**.

## Ce qui crée un lot {#what-creates-a-batch}

| Où | Ce que vous avez fait | Libellé du lot | Source |
|---|---|---|---|
| [Transfert B1](../people/importing-data.md) | Importé des personnes, des groupes, des dons, des présences ou des formulaires dans votre **base de données B1** | *Import depuis `<source>` `<date>`* (par exemple, *Import depuis Breeze 24/11/2026*) | `import` |
| [Actions en masse sur les personnes](../people/bulk-editing.md) | **Définir le statut d'appartenance**, **Définir la situation matrimoniale**, **Définir le genre**, **Définir le retrait de l'annuaire** ou **Définir le campus** | *Mise à jour en masse de N personnes* | `bulk-update` |
| [Actions en masse sur les personnes](../people/bulk-editing.md) | **Supprimer** les personnes sélectionnées | *Suppression en masse de N personnes* | `bulk-delete` |
| [Actions en masse sur les personnes](../people/bulk-editing.md) | **Ajouter à un groupe** | *Ajout de N membres de groupe* | `bulk-add` |
| [Actions en masse sur les personnes](../people/bulk-editing.md) | **Retirer d'un groupe** | *Retrait de N membres de groupe* | `bulk-remove` |

Les actions en masse **Définir un champ personnalisé** et **Ajouter à un flux de travail** ne créent pas de lot, pas plus que les modifications que vous faites fiche par fiche. Celles-ci apparaissent dans le [Journal d'audit](../reports/audit-log.md) comme des entrées ordinaires.

:::info
Une importation n'est enregistrée comme lot que si l'outil de transfert peut joindre B1 au début de l'importation. Sinon, l'importation s'exécute quand même, mais elle n'apparaîtra pas ici et ne peut pas être annulée depuis cette page.
:::

## Lire la liste {#reading-the-list}

Chaque ligne affiche :

- **Libellé** -- ce que le lot a fait, comme indiqué ci-dessus.
- **Source** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add` ou `bulk-remove`.
- **Statut** -- **ouvert** tant que l'action est en cours, **terminé** une fois celle-ci achevée, **annulé** après une annulation réussie, **partiel** lorsqu'une annulation a rétabli certaines fiches mais en a ignoré ou échoué d'autres, ou **échoué**.
- **Éléments** -- le nombre de fiches touchées par le lot.
- **Créé** -- la date et l'heure de son exécution.
- **Créateur** -- l'identifiant du compte utilisateur qui l'a exécuté.
- **Actions** -- **Voir les résultats**, et **Annuler** pour les lots dont le statut est **terminé**.

## Voir ce qu'un lot a modifié {#viewing-what-a-batch-changed}

Cliquez sur **Voir les résultats** sur une ligne. La boîte de dialogue **Résultats du lot** liste chaque entrée d'audit écrite par le lot, une ligne par fiche, avec la **Date**, l'**Action** (comme *Personne enregistrée* ou *Membre de groupe supprimé*), le **Type d'entité** et l'**ID de l'entité**. Si le lot n'a rien écrit, la boîte de dialogue indique **Aucun enregistrement dans ce lot**. Cliquez sur **Fermer** lorsque vous avez terminé.

Pour voir les anciennes et les nouvelles valeurs de l'une de ces fiches, ouvrez le [Journal d'audit](../reports/audit-log.md) et développez l'entrée correspondante.

## Annuler un lot {#undoing-a-batch}

L'annulation remet chaque fiche touchée par le lot dans l'état qu'elle avait juste avant son exécution : les fiches créées par le lot sont supprimées, celles qu'il a modifiées retrouvent leurs valeurs antérieures, et celles qu'il a supprimées sont rétablies.

1. Sur la ligne du lot, cliquez sur **Annuler**. Ce bouton n'est proposé que pour les lots au statut **terminé**, et seulement dans les **30 jours** suivant leur exécution.
2. Lisez l'avertissement : *Les fiches modifiées depuis la création de ce lot seront ignorées. Cette action est irréversible.* La boîte de dialogue demande ensuite *Annuler le lot « `<libellé>` » ? Cela rétablira les fiches concernées dans leur état antérieur au lot.*
3. Cliquez sur **Annuler**. Le bouton affiche **Annulation en cours...** pendant le traitement ; laissez la boîte de dialogue ouverte jusqu'à la fin.

Une fois l'opération terminée, la boîte de dialogue indique ce qui s'est passé :

- **N fiche(s) rétablie(s).** -- affiché en vert lorsque tout a été rétabli, ou en orange lorsque certaines fiches ont été ignorées ou ont échoué.
- **Ignorées (N)** -- fiches modifiées par quelqu'un après l'exécution du lot. B1 les laisse intactes pour que l'annulation n'écrase pas la modification plus récente. Chacune est listée par type d'entité et ID afin que vous puissiez la vérifier à la main.
- **Échouées (N)** -- fiches que B1 n'a pas pu rétablir, avec la raison. Les causes habituelles sont une entrée d'audit dont les détails étaient trop volumineux pour être conservés (elle affiche *instantané tronqué* ; le Journal d'audit marque ces entrées *Les détails ont été tronqués et cette entrée ne peut pas être annulée*), ou un type de fiche qui ne peut pas être restauré.

Cliquez sur **Fermer**. Le statut du lot passe à **annulé** lorsque tout a été rétabli, ou à **partiel** lorsque quelque chose a été ignoré ou a échoué. Chaque fiche rétablie reçoit aussi sa propre entrée *annulée* dans le Journal d'audit, de sorte que l'annulation elle-même reste traçable.

:::warning
L'annulation est elle-même définitive : il n'y a pas de « rétablir ». Utilisez d'abord **Voir les résultats** pour confirmer qu'il s'agit du bon lot, et rappelez-vous qu'une fiche modifiée par quelqu'un depuis le lot est ignorée au lieu d'être rétablie.
:::

:::tip
Après une grosse importation qui s'est mal passée (personnes en double, mauvais statut d'appartenance, colonne mal associée), annulez le lot d'importation ici, corrigez le fichier source et relancez l'importation, plutôt que de supprimer les personnes à la main. Pour les personnes entrées deux fois à partir d'importations distinctes, utilisez plutôt [Doublons possibles](../people/searching-people.md#possible-duplicates).
:::

## Articles connexes {#related-articles}

- [Journal d'audit](../reports/audit-log.md) -- l'historique complet des modifications d'où proviennent les entrées de chaque lot
- [Modification en masse des personnes](../people/bulk-editing.md) -- les actions qui créent des lots de mise à jour, de suppression, d'ajout et de retrait en masse
- [Importation de données](../people/importing-data.md) -- les importations du transfert B1 qui créent des lots d'importation
- [Lots de dons](../donations/batches.md) -- les lots de dons sous Dons, qui sont une tout autre chose
