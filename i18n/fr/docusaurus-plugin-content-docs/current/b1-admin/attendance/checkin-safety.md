---
title: "Sécurité du Pointage"
description: "Configurez les contrôles de sécurité des enfants dans B1 Admin : capacité des salles, ratios de bénévoles, listes de personnes autorisées à récupérer les enfants, SMS d'appel aux parents et diffusions d'urgence pour l'enregistrement."
---

# Sécurité du Pointage

<div class="article-intro">

B1 comprend un ensemble de contrôles de sécurité pour enfants lors du pointage : les limites de capacité des salles et les ratios bénévole-enfant, les conseils d'âge et de niveau à la borne, les types de pointage qui distinguent les membres, les invités et les bénévoles, et une liste de personnes autorisées à récupérer par ménage qui est vérifiée au départ. Cette page explique comment configurer chaque fonction de sécurité dans B1 Admin.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez votre [structure de participation](setup.md) et vos [bornes de pointage](check-in.md)
- Les salles sont des [groupes](../groups/creating-groups.md) liés aux heures de service — les paramètres de sécurité ci-dessous se trouvent sur le groupe
- L'appel aux parents et la diffusion d'urgence nécessitent un fournisseur de textos connecté ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md), ou Mutual Ministry)

</div>

## Capacité de la Salle et Fermeture d'une Salle {#room-capacity-and-closing-a-room}

Chaque salle de pointage (groupe) peut imposer ses propres limites. Ouvrez le groupe, cliquez sur **Modifier** pour modifier ses paramètres, et trouvez la section **Capacité de Pointage** :

- **Capacité** -- Le nombre maximal de personnes qui peuvent être pointées dans cette salle à la fois. Lorsque la salle est pleine, le pointage y est bloqué et la borne nomme la salle pleine. Le sélecteur de salles de la borne indique aussi chaque salle **Ouverte** ou **Pleine**, actualisé toutes les 30 secondes.
- **Capacité des Invités** -- Un plafond facultatif séparé sur le nombre d'invités que la salle peut accueillir.
- **Fermée pour le Pointage** -- Réglez sur **Oui** pour arrêter immédiatement tous les pointages dans cette salle (par exemple, lorsqu'un cours est annulé ou qu'une salle n'est pas disponible). Les départs continuent à fonctionner.

## Ratios de Bénévoles {#volunteer-ratios}

La même section **Capacité de Pointage** sur le groupe inclut les règles de personnel :

- **Enfants par Bénévole** -- Le nombre maximal d'enfants que chaque bénévole pointé peut couvrir (par ex. 5 signifie un bénévole pour cinq enfants).
- **Bénévoles Minimum** -- Le plus petit nombre de bénévoles qui doivent être pointés avant que les enfants puissent être pointés dans la salle.

Les bénévoles comptent pour ces règles lorsqu'ils pointent avec le type **Bénévole** à la borne (voir [Types de Pointage](#check-in-types) ci-dessous).

### Choisir Avertir vs. Bloquer {#choosing-warn-vs-block}

La façon dont les ratios sont appliqués est un paramètre au niveau de l'église :

1. Dans B1 Admin, allez à **Paramètres** et ouvrez la section **Pointage**.
2. Réglez l'**Application des Ratios de Bénévoles** :
   - **Avertir (autoriser avec confirmation)** -- La borne affiche un avertissement lorsqu'une salle est hors ratio ou en deçà de ses bénévoles minimum, et un membre du personnel peut confirmer pour continuer quand même. C'est la valeur par défaut.
   - **Bloquer (empêcher le pointage)** -- Le pointage dans la salle est refusé jusqu'à ce que suffisamment de bénévoles soient pointés.

:::info
La capacité et la fermeture pour le pointage sont toujours des limites strictes — le choix avertir/bloquer s'applique uniquement aux ratios de bénévoles.
:::

## Types de Pointage {#check-in-types}

Chaque pointage enregistre si la personne est un **Membre**, un **Invité** ou un **Bénévole**. Le type est choisi avec des jetons sur l'écran du ménage de la borne (Membre est la valeur par défaut) ; sur un [poste d'enregistrement assisté](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations), c'est le bénévole qui fait fonctionner la borne qui le choisit. Si un type a été mal choisi, le personnel peut le corriger pendant le service depuis [Pointage en direct](live-check-in.md#correcting-a-check-in-type). Les types alimentent les règles de sécurité — les bénévoles fournissent une couverture de ratio, et les invités comptent pour la capacité des invités de la salle.

## Conseils d'Âge et de Niveau pour les Salles {#age-and-grade-room-guidance}

Vous pouvez donner à chaque salle des limites d'âge ou de niveau pour que la borne guide les familles vers les salles appropriées :

- Dans les paramètres du groupe, utilisez la section **Âge & Niveau** pour définir l'âge minimum/maximum (années et mois) et/ou le niveau pour la salle.
- À la borne, les salles pour lesquelles un enfant se qualifie sont mises en évidence et les salles pour lesquelles il ne se qualifie pas sont estompées. Une salle estompée peut toujours être choisie avec une confirmation du personnel — les conseils ne bloquent jamais. La borne attribue à chaque salle l'étiquette **Admissible**, **Hors tranche d'âge** ou **Fermée** ; voir [Conseils d'âge et de niveau](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

Les niveaux se déroulent à la **date de promotion de niveau** de votre église :

1. Dans B1 Admin, allez à **Paramètres** et ouvrez la section **Promotion de niveau**.
2. Définissez le mois et le jour où votre église promeut les étudiants (par exemple, 1er août). Les âges et niveaux à la borne sont calculés à partir de la date de promotion la plus récente.

## Personnes Autorisées et Non Autorisées à Récupérer {#trusted-and-not-authorized-pickup-people}

Chaque ménage peut avoir une liste de personnes qui sont — ou ne sont pas — autorisées à récupérer ses enfants.

1. Ouvrez la page d'une personne dans **Personnes** et trouvez la carte **Récupération**.
2. Cliquez sur **Ajouter**. Recherchez une personne existante, ou ajoutez quelqu'un ne figurant pas dans le système en entrant son **Nom**, sa **Relation**, et une photo.
3. Réglez le **Statut** :
   - **Autorisée** -- À la sortie, cette personne apparaît comme une carte de récupération tapable avec sa photo, ce qui rend la vérification rapide.
   - **Non Autorisée** -- Si quelqu'un tente de récupérer sous ce nom, la borne bloque la sortie avec un avertissement. Un membre du personnel peut passer outre, et cette dérogation est enregistrée dans le relevé de présence. La liste est vérifiée à nouveau lorsque la sortie est confirmée ; une modification faite ici prend donc effet immédiatement, même si la borne a déjà ouvert la famille.

Cliquez sur le jeton de statut d'une personne sur la carte pour basculer entre Autorisée et Non Autorisée.

Lorsqu'une personne de récupération a été ajoutée à partir de la recherche de personnes (elle est donc liée à une fiche personne), son numéro de téléphone s'affiche sous son nom sur la carte **Récupération** : le numéro de mobile, ou le numéro de domicile ou du travail s'il n'y a pas de mobile. Cliquez dessus pour appeler. Les personnes ajoutées uniquement par leur nom n'affichent pas de téléphone.

:::tip
Ajoutez des photos aux personnes autorisées à récupérer autant que possible — l'écran de sortie affiche la photo pour que les bénévoles puissent vérifier visuellement la personne qui se tient devant eux.
:::

## Appel aux Parents et Diffusion d'Urgence {#page-a-parent-and-emergency-broadcast}

Ces deux fonctions envoient des messages texte via le fournisseur de textos connecté de votre église — il n'y a pas de service SMS intégré, donc l'un des fournisseurs pris en charge doit être configuré en premier. Si le vôtre est [WhatsApp](../settings/whatsapp.md), prévoyez un second moyen de joindre les parents, car la livraison n'est pas garantie.

- **Appeler un parent** -- Depuis [Pointage en direct](live-check-in.md#paging-a-parent) dans B1 Admin, le personnel clique sur **Appeler un parent** sur la ligne d'un enfant pointé pour envoyer un texto aux adultes du ménage de l'enfant (par exemple, « Veuillez venir à la pouponnière »).
- **Diffusion d'urgence** -- Depuis [Pointage en direct](live-check-in.md#emergency-broadcast), le personnel peut envoyer un texto aux adultes de tous les ménages pointés pour le service sélectionné en une seule fois. L'envoi nécessite de taper **SEND** pour confirmer.

Ces deux fonctions nécessitent l'autorisation **Modifier les présences**. Les personnes qui se sont désinscrites des textos, ou qui n'ont pas de numéro mobile au dossier, sont ignorées automatiquement -- B1 Admin indique combien de messages ont été envoyés, combien ont échoué et combien ont été ignorés.

:::info
L'appel aux parents et la diffusion d'urgence ne sont plus sur la borne B1 Checkin. Le personnel les envoie depuis Pointage en direct sur un téléphone, une tablette ou un ordinateur connecté à B1 Admin.
:::

## Consultation des Sorties {#reviewing-check-outs}

Sur une borne de poste d'enregistrement assisté ou de sortie, le personnel retrouve la famille grâce au code de sécurité, ou par le nom de famille ou le numéro de téléphone lorsque l'étiquette de récupération est manquante, et peut faire sortir certains enfants pendant que d'autres restent. Chaque sortie enregistre l'heure et la personne qui a récupéré l'enfant. Le personnel peut consulter ces informations dans B1 Admin :

- **Pendant le service** -- [Pointage en direct](live-check-in.md) affiche la liste de chaque salle, et son onglet **Historique des récupérations** indique qui a été récupéré, par qui et à quelle heure, pour une date quelconque.
- **Aujourd'hui, par salle** -- Sur la page Participation, cliquez sur **Aujourd'hui** à côté d'une salle pour voir qui est toujours présent et qui a été récupéré. Voir [Voir qui est dans une salle aujourd'hui](index.md#seeing-who-is-in-a-room-today).
- **Par séance ou personne** -- La liste de participation de la séance et l'historique de participation de chaque personne affichent **Pointé par**, **Sorti** et **Récupéré par**. Voir [Détails du pointage](recording-attendance.md#check-in-details).

## Articles Connexes

- [Pointage](check-in.md) — configuration et matériel de la borne
- [Pointage en direct](live-check-in.md) — supervision des salles, appel des parents et diffusion d'urgence pendant un service
- [Sortie et Sécurité des Enfants](../../b1-checkin/check-in/checking-out.md) — les flux de sortie à la borne et de vérification de récupération
- [Création de Groupes](../groups/creating-groups.md) — où vivent les paramètres de salle
- [Configuration de la Participation](setup.md) — services, heures de service et affectations de salles
- [Âge Minimum pour les Messages Privés](../settings/mobile-app.md#member-directory--messaging-settings) — bloque les nouvelles conversations de messages privés avec les enfants tout en les gardant dans le répertoire
