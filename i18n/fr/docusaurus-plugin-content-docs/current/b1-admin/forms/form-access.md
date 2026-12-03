---
title: "Accès et autorisations des formulaires"
description: "Comprenez qui peut créer, gérer, remplir et lire chaque formulaire dans B1 Admin : autorisations de formulaires à l'échelle de l'église, membres par formulaire, accès Public et Restreint, dates de disponibilité et responsables de groupe liés."
---

# Accès et autorisations des formulaires

<div class="article-intro">

L'accès aux formulaires fonctionne à deux niveaux. Les autorisations à l'échelle de l'église, accordées à un rôle, déterminent qui peut ouvrir la page Formulaires et gérer les formulaires en général, tandis que chaque formulaire Autonome peut aussi avoir ses propres **Membres du formulaire** avec un accès **Administrateur** ou **Consultation seulement** pour ce seul formulaire. Par-dessus, l'**Accès au formulaire** et les dates de disponibilité d'un formulaire contrôlent qui peut le remplir. Cette page réunit ces règles afin que vous puissiez donner à chaque personne exactement l'accès dont elle a besoin.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Les autorisations sont accordées aux rôles sous **Paramètres > Rôles**. Voir [Configurer les autorisations](../settings/roles-permissions.md#configuring-permissions).
- L'accès par formulaire se définit dans l'onglet **Membres du formulaire** d'un formulaire Autonome. Voir [Gérer les membres du formulaire](./creating-forms.md#managing-form-members).

</div>

## Autorisations à l'échelle de l'église {#church-wide-permissions}

Deux autorisations de la section **Formulaires et plans** d'un rôle contrôlent les formulaires pour toute l'église :

- **Administration des formulaires** -- Contrôle total de chaque formulaire, qu'il s'agisse de formulaires Personnes ou Autonomes : créer, modifier les paramètres, concevoir les questions, gérer les membres du formulaire, lire et exporter les soumissions, dupliquer, archiver, restaurer et supprimer. Les administrateurs de formulaires voient aussi chaque formulaire archivé, ainsi que la section **Formulaires liés** de la [page d'un groupe](../groups/group-page.md#linked-forms).
- **Modifier les formulaires** -- Contrôle total des formulaires **Personnes** (ceux qui se remplissent depuis la fiche d'une personne), et la possibilité d'ajouter de nouveaux formulaires. Pour les formulaires Autonomes, les personnes disposant de **Modifier les formulaires** ne voient et ne gèrent que les formulaires auxquels elles ont été ajoutées comme [membre de formulaire](#per-form-members) ; les autres formulaires Autonomes n'apparaissent pas dans leur liste.

Pour ouvrir la page Formulaires, une personne a besoin de l'une de ces deux autorisations. Une personne qui n'en a aucune voit un message d'autorisation à la place de la liste, même si elle est membre d'un formulaire.

:::tip
Lorsque vous ajoutez un membre du personnel ou un bénévole comme membre de formulaire, accordez aussi à son rôle **Modifier les formulaires** afin qu'il puisse accéder à la page Formulaires et trouver le formulaire. Sans cela, il ne peut ouvrir le formulaire que par son lien direct.
:::

## Membres par formulaire {#per-form-members}

Les formulaires Autonomes ont un onglet **Membres du formulaire** où vous donnez à des personnes individuelles accès à ce seul formulaire. Chaque membre a l'un de deux rôles :

- **Administrateur** -- Peut tout faire sur ce formulaire qu'un administrateur de formulaires peut faire : modifier ses paramètres (**Modifier le formulaire**), ajouter et réordonner les questions, gérer ses membres, lire, exporter et imprimer les soumissions, ainsi que dupliquer ou archiver le formulaire.
- **Consultation seulement** -- Peut lire, exporter et imprimer les soumissions du formulaire dans l'onglet **Soumissions du formulaire**, et rien d'autre. Les nouveaux membres commencent en **Consultation seulement**.

Chaque membre dispose aussi d'un interrupteur **Notification par courriel**. Lorsqu'il est activé, cette personne reçoit un courriel à chaque soumission du formulaire, ce qui est pratique pour une carte de visiteur ou un formulaire de demande de prière.

Les formulaires Personnes n'ont pas d'onglet **Membres du formulaire** ; l'accès à ceux-ci provient uniquement des autorisations à l'échelle de l'église ci-dessus.

## Ce que voit chaque personne {#what-each-person-sees}

La page d'un formulaire affiche jusqu'à trois onglets, selon la façon dont vous avez obtenu votre accès :

| Onglet ou action | Administration des formulaires | Modifier les formulaires (formulaires Personnes) | Membre du formulaire : Administrateur | Membre du formulaire : Consultation seulement |
|---------------|------------|---------------------------|--------------------|------------------------|
| Onglet **Questions** | Oui | Oui | Oui | Non |
| Onglet **Membres du formulaire** (Autonomes uniquement) | Oui | -- | Oui | Non |
| Onglet **Soumissions du formulaire** | Oui | Non (lisez les réponses d'une personne depuis sa fiche) | Oui | Oui |
| Paramètres du formulaire **Modifier le formulaire**, **Modifier**, **Dupliquer**, **Archiver**, **Restaurer** | Oui | Oui | Oui | Non |
| **Imprimer** un formulaire vierge et afficher le **code QR** | Oui | Oui | Oui | Oui |

Lorsqu'un seul onglet est disponible, la barre d'onglets est masquée et cet onglet s'affiche seul. Voir [La page Formulaires](./index.md#the-forms-page) pour les actions de la liste et [Gérer les soumissions](./managing-submissions.md) pour l'onglet des soumissions.

:::info
Une personne disposant de **Modifier les formulaires** mais pas de **Administration des formulaires** n'a pas d'onglet **Soumissions du formulaire** sur les formulaires Personnes. Elle lit les réponses de chaque personne dans la section **Formulaires** de la fiche de cette personne. Voir [Travailler avec les formulaires](../people/adding-people.md#working-with-forms).
:::

## Responsables d'un groupe lié {#leaders-of-a-linked-group}

Lorsqu'un formulaire Autonome est [lié à un groupe](./creating-forms.md#linking-a-form-to-a-group), les responsables du groupe peuvent lire et imprimer ses soumissions sur la page du groupe dans B1.church, sans être membres du formulaire ni avoir aucune autorisation de formulaire. Dans B1 Admin, ils voient le formulaire dans la section **Formulaires liés** du groupe, mais ne peuvent pas l'ouvrir ni le modifier, sauf s'ils disposent aussi de l'une des autorisations ci-dessus. Les responsables ne peuvent jamais modifier un formulaire lié ; pour qu'un responsable gère le formulaire lui-même, ajoutez-le comme membre **Administrateur** du formulaire.

## Qui peut remplir un formulaire {#who-can-fill-in-a-form}

Savoir qui peut soumettre un formulaire est une question distincte de savoir qui le gère :

- Les **formulaires Personnes** sont remplis depuis la fiche d'une personne dans B1 Admin, par le personnel. Ils n'ont pas de lien public.
- Les **formulaires Autonomes** ont une URL publique. Leur paramètre **Accès au formulaire** détermine qui peut l'ouvrir :
  - **Public** -- Toute personne disposant du lien, connectée ou non. Les personnes qui paient sur un formulaire public sans être connectées doivent réussir la vérification **Je ne suis pas un robot**.
  - **Restreint** -- La personne doit d'abord se connecter au site B1.church de votre église. Les membres connectés de votre église peuvent soumettre ; tout comme les personnes ayant accès pour gérer le formulaire.
- **Définir une période de disponibilité du formulaire** -- Avec **Oui** et une **Date de début de disponibilité** et une **Date de fin de disponibilité**, le formulaire n'accepte les soumissions qu'entre ces dates (la date de fin compte en entier). En dehors de ces dates, il est fermé : la page publique n'accepte plus de soumissions et la page du groupe affiche le formulaire comme **Fermé**. Les personnes qui peuvent gérer le formulaire peuvent toujours le soumettre lorsqu'il est fermé, par exemple pour saisir une inscription papier tardive. Les formulaires archivés disparaissent des pages de groupe.
- Les formulaires intégrés à votre site web avec l'élément **Formulaire** suivent les mêmes règles d'accès et de disponibilité que l'URL publique.

Voir [Configurer les propriétés du formulaire](./creating-forms.md#configuring-form-properties) pour savoir où se trouvent ces paramètres.

## Articles connexes {#related-articles}

- [Créer des formulaires](./creating-forms.md) -- créer des formulaires, les lier à des groupes et gérer leurs membres
- [Gérer les soumissions](./managing-submissions.md) -- lire, exporter et réassigner les réponses
- [Rôles et autorisations](../settings/roles-permissions.md) -- accorder **Administration des formulaires** et **Modifier les formulaires** aux rôles
