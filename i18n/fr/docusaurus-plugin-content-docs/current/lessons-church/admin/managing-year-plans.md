---
title: "Gestion des Plans Annuels"
description: "Créer un plan annuel de leçons hebdomadaires dans Lessons.church, ancrer les semaines à Pâques ou Noël et le publier pour B1 Admin."
---

# Gestion des Plans Annuels

<div class="article-intro">

Un plan annuel est une liste ordonnée de leçons — semaine 1, semaine 2, semaine 3 — que les églises appliquent dans B1 Admin. Vous pouvez publier un plan pour n'importe quel curriculum de la bibliothèque. Les plans sont stockés dans la base de données et ne sont pas liés à une année civile.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Avoir les permissions d'administrateur pour Lessons.church
- Avoir au moins un [programme](./managing-programs.md) avec des leçons publiées

</div>

## Création d'un Plan

1. Ouvrez **Admin** et cliquez sur **Plans Annuels** dans le menu secondaire. La liste **Plans** affiche chaque plan avec la mention **Publié** ou **Brouillon**.
2. Cliquez sur **Ajouter**. Le formulaire **Nouveau plan** s'ouvre à côté de la liste.
3. Saisissez un **Nom** (par exemple, "Élémentaire 2026–27" ou "High Voltage Année 1") et un **Slug** facultatif.
4. Définissez éventuellement une **Préférence de lieu par défaut** — noms de lieu séparés par des virgules ; le premier qui correspond aux lieux d'une leçon est présélectionné lorsque vous ajoutez des semaines.
5. Définissez éventuellement **L'année commence en** (par exemple janvier) afin que les églises appliquent le plan à une véritable année civile. Laissez sur **Non ancré au calendrier** pour un plan qui peut commencer à n'importe quelle date.
6. Cochez **Publier (visible par les églises dans B1 Admin)** lorsque les églises doivent voir le plan. Laissez décoché pour un brouillon.
7. Sous **Ajouter une semaine depuis n'importe quel curriculum**, choisissez une **Source** (Lessons.church ou l'un de vos fournisseurs externes), puis le **Programme**, l'**Étude**, la **Leçon** et le **Lieu**, et cliquez sur **Ajouter**. Un seul plan peut mélanger programmes et fournisseurs. Chaque semaine apparaît dans le tableau avec son numéro, sa leçon et son lieu ; utilisez les flèches pour réorganiser et la corbeille pour supprimer.
8. Pour les études saisonnières, définissez l'**Ancrage** d'une semaine sur **Pâques** ou **Noël**. Ancrez la dernière semaine de l'étude pour que la série tombe sur les dimanches précédant cette fête.
9. Cliquez sur **Enregistrer**.

Pour modifier un plan plus tard, cliquez sur son nom dans la liste **Plans** ; pour le supprimer, cliquez sur son icône **Supprimer** et confirmez.

Les églises appliquent un plan publié à partir de **B1 Admin → Serving → Plans → Programmer une Leçon → Appliquer un Plan Annuel**. Cela remplit les 12–52 prochaines semaines sur leur horaire de service. Elles modifient les semaines individuelles là-bas après; FreePlay joue ce qui est sur le plan.

## Articles Connexes

- [Programmation des Leçons](../../b1-admin/serving/scheduling-lessons.md) -- Comment les églises appliquent un plan annuel dans B1 Admin
