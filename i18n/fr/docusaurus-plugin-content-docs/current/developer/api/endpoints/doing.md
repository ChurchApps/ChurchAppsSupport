---
title: "Points de terminaison Doing"
description: "Référence de l’API Doing : plans de service, affectations, tâches, flux de travail et écrans d’affichage, avec chemins, authentification et permissions."
---

# Points de terminaison Doing

<div class="article-intro">

Le module Doing gère la planification des services, la planification des bénévoles, les tâches, les flux de travail et les écrans d'affichage. Il fournit des outils pour créer des plans de service avec des horaires et des postes, affecter des bénévoles, gérer les dates d'indisponibilité et les préférences de planification, construire les éléments de l'ordre de service et se connecter à des fournisseurs de contenu externes. Les flux de travail font avancer les cartes dans des étapes ordonnées, avec des déclencheurs, des conditions et des actions d'étape qui automatisent le suivi. Les points de terminaison des écrans planifient des listes de lecture, des types de plans et des dossiers de fournisseurs sur des groupes d'écrans d'affichage.

</div>

**Chemin de base :** `/doing`

Dans la colonne Autorisation, **Modification du ministère** signifie que l'appelant a Plans.Edit ou est responsable du ministère (le groupe auquel appartient un plan ou un type de plan, marqué `ministry`), et **Modification du plan** signifie la même vérification à l'égard du ministère propriétaire du plan. Un appelant qui échoue à une vérification indiquée reçoit un 401.

## Plans

Chemin de base : `/doing/plans`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les plans de l'église |
| GET | `/:id` | JWT | — | Obtenir un plan par ID |
| GET | `/ids?ids=` | JWT | — | Obtenir plusieurs plans par ID séparés par des virgules |
| GET | `/types/:planTypeId` | JWT | — | Obtenir les plans d'un type de plan |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Aperçu des services pour les plans ayant une `serviceDate` dans la plage, éventuellement limité à un ministère ou à un type de plan. Une ligne par poste et par bénévole affecté : `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, triées par catégorie, poste, puis date. Seules les affectations Acceptées et Non confirmées sont incluses ; un poste sans affectation renvoie quand même une ligne, avec des champs d'affectation vides. `startDate` et `endDate` sont obligatoires |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Prévisualiser l'envoi **Textos aux bénévoles** de l'aperçu des services : `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` pour les bénévoles affectés dans la plage (une personne par bénévole, les personnes désabonnées et sans numéro sont ignorées, les numéros partagés sont dédoublonnés, limité à 200) |
| GET | `/presenter` | JWT | — | Obtenir les plans des 7 prochains jours (vue présentateur) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Flux de travail actifs de confirmation d'affectation de service (`workflowType = "assignmentConfirmation"`) qu'un plan peut sélectionner : `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Obtenir le plan actuel d'un type de plan |
| GET | `/public/signup/:churchId` | Public | — | Plans ouverts à l'inscription en libre-service, les plus proches en premier, chacun avec ses postes d'inscription libre-service (triés par `categoryName`, puis `name`, plus `filledCount` des affectations Acceptées et Non confirmées) et ses horaires. Aucun nom de bénévole. Lorsque le paramètre d'église `volunteerSignupNextOnly` vaut `"true"`, seul le premier plan de chaque type est renvoyé. Chaque `plan` comprend un `signupDeadline` calculé (instant ISO, ou `null`) : `signupDeadlineHours` avant l'horaire `service` le plus tôt du plan (n'importe quel horaire daté s'il n'y a pas d'horaire de service ; 9 h dans le fuseau horaire de l'église à `serviceDate` si le plan n'a aucun horaire) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` pour les postes d'inscription libre-service du plan (noms affichés des personnes assignées Acceptées ou Non confirmées). Renvoie `[]` sauf si `showVolunteerNames` du plan est activé |
| POST | `/` | JWT | Ministry edit | Créer ou mettre à jour des plans (accepte un objet unique ou un tableau). Définissez `confirmationWorkflowId` pour inscrire le plan à un flux de travail de confirmation de service, ou `null` pour le désinscrire des demandes futures. Envoyez `signupDeadlineHours: null` pour effacer une date limite ; omettre le champ conserve la valeur enregistrée |
| POST | `/copy/:id` | JWT | Ministry edit | Copier un plan avec ses postes, horaires, affectations et éléments d'ordre de service. Le corps comprend `ministryId`, `serviceDate`, `copyMode` (« none », « positions », « all ») et `copyServiceOrder` (booléen). Sans `targetPlanId`, un nouveau plan est créé, et `notes`, `signupDeadlineHours`, `showVolunteerNames` et `autoReplaceOnDecline` sont repris du plan source, sauf si le corps les fournit. Avec `targetPlanId`, la copie remplit ce plan existant à la place (l'appelant doit pouvoir le modifier). L'option **Répéter chaque semaine** de B1Admin appelle cette route une fois par semaine, en copiant chaque fois à partir du plan créé la semaine précédente |
| POST | `/notifyRange` | JWT | Ministry edit | Envoyer à chaque bénévole affecté dans une plage de dates une notification d'horaire de service, sous forme de courriel résumant ses affectations (plan, date et postes). Corps : `{ startDate, endDate, ministryId, planTypeId? }` ; les trois premiers sont obligatoires (400). Couvre les affectations Acceptées et Non confirmées, un message par personne, limité à 200 personnes. Renvoie `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Envoyer un texte à chaque bénévole affecté dans une plage de dates par le fournisseur de messages texte de l'église. Corps : `{ startDate, endDate, ministryId, planTypeId?, message }` (message jusqu'à 1600 caractères ; les champs de fusion sont résolus pour chaque destinataire). Renvoie les décomptes de prévisualisation ainsi que `recipientCount`, `successCount`, `failCount` et `error` (`no_provider` ou `insufficient_credits`) lorsque l'envoi s'arrête prématurément |
| POST | `/:id/issueRequests` | JWT | Plan edit | Émettre les nouvelles affectations Non confirmées et non encore notifiées du plan par son flux de travail de confirmation : marque chacune comme notifiée et démarre une carte de flux de travail par affectation. Corps vide ; renvoie `{ issued }`. Échoue sauf si le plan est publié (pas `prepared`), a un `confirmationWorkflowId` actif comportant au moins une étape, et que sa date limite de réponse n'est pas dépassée |
| POST | `/:id/sendRequests` | JWT | Plan edit | Avise toutes les personnes d'un plan publié qui n'ont pas encore été sollicitées, par une notification par personne listant tous ses postes. Le corps est ignoré, et les personnes qui ont refusé sont ignorées. Renvoie `{ sent, failed, unsaved }`. `400` lorsque le plan est provisoire ou utilise un flux de confirmation (utiliser `/:id/issueRequests`) ; `404` lorsque le plan n'existe pas |
| POST | `/autofill/:id` | JWT | Plan edit | Remplir automatiquement les affectations de bénévoles d'un plan. Corps : `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Annuler le remplissage automatique le plus récent du plan : supprime les affectations créées par cette exécution qui sont encore Non confirmées, et efface `lastAutofillRunId` du plan. Renvoie `{ removed }` (0 lorsqu'il n'y a aucune exécution à annuler) |
| DELETE | `/:id` | JWT | Plan edit | Supprimer un plan ainsi que tous ses horaires, affectations, postes et éléments de plan associés |

### Exemple : copier un plan

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Types de plans

Chemin de base : `/doing/planTypes`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les types de plans |
| GET | `/:id` | JWT | — | Obtenir un type de plan par ID |
| GET | `/ids?ids=` | JWT | — | Obtenir plusieurs types de plans par ID séparés par des virgules |
| GET | `/ministryId/:ministryId` | JWT | — | Obtenir les types de plans d'un ministère |
| POST | `/` | JWT | Ministry edit | Créer ou mettre à jour des types de plans. Déplacer un type de plan vers un autre ministère exige Ministry edit dans les deux |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Enregistrer la coupe de leçon du type de plan : les parties d'une leçon qu'un plan personnalisé a conservées dans son ordre de service, réappliquées aux leçons planifiées dans ce type de plan. Corps : `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` doit être un plan lié à une leçon de ce type de plan dont l'ordre de service contient encore des éléments de leçon (400 sinon). Avec `preview: true`, rien n'est enregistré et le résultat est `{ keep, upcoming: [{ planId, name, serviceDate }] }`, soit les leçons à venir auxquelles la coupe s'appliquerait. Sinon, renvoie `{ keep, applied }` ; `applyUpcoming: true` recoupe ces leçons à venir, en remplaçant leur ordre de service, et les liste dans `applied` sous la forme `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Effacer la coupe de leçon enregistrée du type de plan |
| DELETE | `/:id` | JWT | Ministry edit | Supprimer un type de plan |

## Modèles de plan

Chemin de base : `/doing/plantemplates`

Instantanés réutilisables d'un plan, stockés par ministère. `data` est une chaîne JSON contenant `{ notes, items, positions }` : les notes du plan, les éléments de l'ordre de service et les postes.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Lister les modèles de plan d'un ministère, triés par nom |
| GET | `/:id` | JWT | Ministry edit | Obtenir un modèle de plan par ID (404 s'il est introuvable) |
| POST | `/` | JWT | Ministry edit | Créer ou mettre à jour des modèles de plan (lot). Champs : `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Enregistrer un plan comme modèle : capture les notes, les éléments de l'ordre de service et les postes du plan dans `data`. Corps : `{ name, ministryId }` pour créer un modèle, ou `{ id }` pour actualiser l'instantané d'un modèle existant (son nom et son ministère sont conservés sauf indication contraire ; l'appelant doit avoir la Modification du ministère sur ce modèle ; 404 s'il est introuvable) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Appliquer un modèle à des plans. Corps : `{ planIds, serviceOrder?, positions? }`. Les notes du modèle, s'il en a, remplacent les notes de chaque plan. `serviceOrder` (par défaut true) remplace les éléments de l'ordre de service du plan ; `positions` (par défaut false) remplace ses postes et supprime ses affectations existantes. Renvoie `{ applied }`, soit le nombre de plans ; 404 si le modèle est introuvable |
| DELETE | `/:id` | JWT | Ministry edit | Supprimer un modèle de plan (404 s'il est introuvable) |

## Éléments de plan

Chemin de base : `/doing/planItems`

Gère les éléments de l'ordre de service (en-têtes, sections, chants, etc.) organisés dans une structure arborescente parent-enfant.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un élément de plan par ID |
| GET | `/ids?ids=` | JWT | — | Obtenir plusieurs éléments de plan par ID séparés par des virgules |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Éléments de chant (`itemType` `song` ou `arrangementKey`, avec un `relatedId`) des plans dont `serviceDate` tombe dans la plage, les plus anciens en premier : `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Les deux dates sont obligatoires, au format `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Obtenir tous les éléments d'un plan (renvoie une structure en arbre) |
| GET | `/presenter/:churchId/:planId` | Public | — | Obtenir les éléments du plan pour la vue présentateur (renvoie une structure en arbre) |
| POST | `/` | JWT | Plan edit | Créer ou mettre à jour des éléments de plan |
| POST | `/sort` | JWT | Plan edit | Mettre à jour l'ordre de tri d'un élément de plan (réordonne les frères et sœurs) |
| DELETE | `/:id` | JWT | Plan edit | Supprimer un élément de plan |

## Horaires des éléments de plan

Chemin de base : `/doing/planItemTimes`

Enregistrements par horaire de service pour les éléments de l'ordre de service. Chacun relie un élément de plan (`planItemId`) à l'un des horaires du plan (`timeId`), avec un indicateur `excluded` (l'élément est exclu de cet horaire de service) et un `positionId` facultatif.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | Obtenir les enregistrements de chaque élément d'un plan |
| GET | `/planItem/:planItemId` | JWT | — | Obtenir les enregistrements d'un élément de plan |
| POST | `/` | JWT | Plan edit | Créer ou mettre à jour des horaires d'éléments de plan (lot). Champs : `planItemId`, `timeId`, `excluded`, `positionId`. Renvoie 401 lorsqu'un `planItemId` n'existe pas |
| DELETE | `/:id` | JWT | Plan edit | Supprimer un horaire d'élément de plan |

## Flux du plan

Chemin de base : `/doing/planFeed`

Fournit les flux d'éléments de plan pour le présentateur. S'il n'existe aucun élément de plan, il se remplit automatiquement à partir du flux de lieu de Lessons.church à l'aide du `contentId` du plan.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Obtenir le flux du plan pour le présentateur (se remplit automatiquement à partir du flux de lieu s'il est vide) |
| GET | `/signage/:planTypeId` | Public | — | Flux d'affichage pour le plan actuel d'un type de plan (le premier plan daté d'hier ou d'une date ultérieure) : `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. Les messages proviennent des éléments de l'ordre de service du plan, ou du flux de lieu Lessons.church lié lorsque le plan n'en a aucun. Renvoie `{ messages: [] }` lorsque le type de plan n'a pas de plan actuel |

## Postes

Chemin de base : `/doing/positions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un poste par ID |
| GET | `/ids?ids=` | JWT | — | Obtenir plusieurs postes par ID séparés par des virgules |
| GET | `/plan/ids?planIds=` | JWT | — | Obtenir les postes de plusieurs plans par ID de plan séparés par des virgules |
| GET | `/plan/:planId` | JWT | — | Obtenir tous les postes d'un plan |
| POST | `/` | JWT | Plan edit | Créer ou mettre à jour des postes |
| DELETE | `/:id` | JWT | Plan edit | Supprimer un poste |

## Horaires

Chemin de base : `/doing/times`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | Liste les horaires de l'église. Avec `startDate` et `endDate` (horodatages ISO, les deux ou aucun), seuls les horaires qui chevauchent cette plage ; `400` lorsque l'un des deux est absent ou n'est pas une date |
| GET | `/:id` | JWT | — | Obtenir un horaire par ID |
| GET | `/plans?planIds=` | JWT | — | Obtenir les horaires de plusieurs plans par ID de plan séparés par des virgules |
| GET | `/plan/:planId` | JWT | — | Obtenir tous les horaires d'un plan |
| POST | `/` | JWT | Plan edit | Créer ou mettre à jour des horaires |
| DELETE | `/:id` | JWT | Plan edit | Supprimer un horaire |

## Agir pour un enfant {#acting-for-a-child}

Le chef de famille ou le conjoint d'un foyer peut travailler avec les dossiers de service des enfants du foyer tout en étant connecté en son propre nom. Un enfant est une personne ayant le rôle Enfant qui n'est pas connue pour avoir 18 ans ou plus ; un chef de famille ou un conjoint dont on sait qu'il a moins de 18 ans ne remplit pas cette condition. La règle est `HouseholdRole` dans `Api/src/shared/helpers/`, appliquée via `HouseholdAccess`.

- **Listes** : ajoutez `?personId=` avec l'identifiant de l'enfant à `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (uniquement les tâches assignées à l'enfant) ou `/doing/tasks/cards/my`. `401` lorsque l'appelant ne peut pas agir pour cette personne.
- **Modifications** : accepter ou refuser une affectation, enregistrer ou supprimer des dates de blocage et des préférences de planification (envoyez le `personId` de l'enfant), et `POST /doing/tasks/:id/complete` sur une carte assignée à l'enfant.

Les applications connectées et les clés d'API n'agissent que pour leur propriétaire ; elles sont donc refusées pour un enfant.

## Affectations

Chemin de base : `/doing/assignments`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Obtenir les affectations de l'utilisateur actuel |
| GET | `/my/upcoming` | JWT | — | Jusqu'à 20 affectations de l'utilisateur actuel sur des plans datés à partir d'hier (les plans en réserve, ou `prepared`, sont ignorés), les plus proches en premier : `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Alimente l'aperçu des services sur la page d'accueil du membre |
| GET | `/my/calendar` | JWT | — | Identifiants du flux de calendrier de service personnel de l'utilisateur actuel : `{ churchId, personId, token }`. Transmettez les trois en tant que chaîne de requête de `GET /public/calendar` pour créer un lien d'abonnement. 400 lorsque la connexion n'a pas de personne liée |
| GET | `/monthCounts?date=` | JWT | — | Nombre d'affectations non déclinées de chaque personne sur les plans du mois civil de `date` (par défaut, le mois en cours) : `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Contexte pour choisir un bénévole pour un poste, couvrant les membres du groupe du poste : `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` indique la dernière fois que chacun a servi avant la date de ce plan ; `sameDay` indique ce qu'il sert d'autre ce jour-là. Les deux sont vides lorsque le poste n'a pas de groupe ou que le plan n'a pas de date |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | Flux iCalendar (`text/calendar`) des affectations Acceptées d'une personne sur les plans publiés datés à partir de 60 jours en arrière (jusqu'à 500). Un événement par horaire de service qui s'applique à l'équipe du poste, ou à défaut par horaire de type `service` ; un plan sans horaire utilisable devient un événement de journée entière. Le `token` de `GET /my/calendar` est l'identifiant et doit correspondre à l'église et à la personne (401 sinon) |
| GET | `/public/respond?token=` | Public | — | Page de confirmation HTML derrière les liens Accepter et Refuser des courriels de demande de service. Affiche un bouton de confirmation (et, pour un refus, un champ facultatif de motif) ; rien ne change tant que le formulaire n'est pas envoyé. Le `token` signé et expirable est l'identifiant : 400 lorsqu'il est invalide ou expiré, ou lorsque la demande a changé depuis (autre personne, poste, plan ou date, ou plan revenu à l'état de brouillon) ; 404 lorsque l'affectation n'existe plus |
| GET | `/:id` | JWT | — | Obtenir une affectation par ID |
| GET | `/plan/ids?planIds=` | JWT | — | Obtenir les affectations de plusieurs plans par ID de plan séparés par des virgules |
| GET | `/plan/:planId` | JWT | — | Obtenir toutes les affectations d'un plan |
| POST | `/` | JWT | Plan edit | Créer ou mettre à jour des affectations (le statut est réglé par défaut sur « Unconfirmed », soit Non confirmé) |
| POST | `/accept/:id` | JWT | — | Accepter une affectation (doit être la personne assignée ou [son parent](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Refuser une affectation (doit être la personne assignée ou [son parent](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Émettre un nouveau jeton de calendrier pour l'utilisateur actuel, ce qui empêche tous les liens émis précédemment de fonctionner. Renvoie `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Appliquer la réponse portée par le jeton : fixe l'affectation à Acceptée ou Refusée, avertit les responsables du ministère et, en cas de refus, enregistre le champ de formulaire facultatif `reason` (jusqu'à 255 caractères) et pourvoit le poste d'un remplaçant lorsque le plan a `autoReplaceOnDecline`. Renvoie une page HTML ; mêmes règles et erreurs de jeton que le GET |
| POST | `/signup` | JWT | — | Inscription en libre-service à un poste. Corps : `{ positionId }`. Le poste doit autoriser l'inscription libre-service et avoir de la place ; crée une affectation Acceptée. Rejetée avec « Signup deadline has passed » (la date limite d'inscription est dépassée) une fois la date limite d'inscription du plan dépassée (décomptée à partir de son premier horaire de service, comme ci-dessus) |
| DELETE | `/signup/:id` | JWT | — | Retirer sa propre inscription en libre-service. Rejetée avec « Removal deadline has passed » (la date limite de retrait est dépassée) après la date limite d'inscription du plan |
| DELETE | `/:id` | JWT | Plan edit | Supprimer une affectation |

### Exemple : accepter une affectation

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Dates d'indisponibilité

Chemin de base : `/doing/blockoutDates`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une date d'indisponibilité par ID |
| GET | `/ids?ids=` | JWT | — | Obtenir plusieurs dates d'indisponibilité par ID séparés par des virgules |
| GET | `/my` | JWT | — | Obtenir les dates d'indisponibilité de l'utilisateur actuel |
| GET | `/upcoming` | JWT | — | Obtenir toutes les dates d'indisponibilité à venir de l'église |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Créer ou mettre à jour des dates de blocage (par défaut personId correspond à l'utilisateur actuel si non fourni) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Supprimer une date de blocage |

## Préférences de planification

Chemin de base : `/doing/schedulingPreferences`

Un enregistrement par personne, lu par le remplissage automatique des plans : `maxPerMonth` (les personnes ayant atteint leur plafond pour le mois civil du plan sont ignorées), `preferredTimes` (noms d'horaires de service ou heures comme `9:00`, séparés par des virgules ; une personne dont les préférences ne correspondent à aucun horaire du plan est choisie après les autres) et `householdScheduling` (`none`, `together` ou `apart` : indique si le remplissage automatique planifie la personne le même jour que d'autres membres de son foyer).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Obtenir la préférence de planification de l'utilisateur actuel |
| GET | `/people?ids=` | JWT | — | Obtenir les préférences de plusieurs personnes par ID de personne séparés par des virgules (`[]` sans `ids`) |
| GET | `/:id` | JWT | — | Obtenir une préférence de planification par ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Créer ou mettre à jour des préférences de planification (lot). `personId` prend par défaut l'utilisateur actuel. Une personne n'a qu'un enregistrement, donc l'enregistrer met à jour l'existant |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Supprimer une préférence de planification |

## Tâches {#tasks}

Chemin de base : `/doing/tasks`

Une tâche dotée d'un `workflowId` est une carte de flux de travail (voir [Flux de travail](#workflows)). Les cartes sont ajoutées à la main avec `/addToWorkflow` et modifiées avec les actions de carte `/bulk/...` et `/:id/...` ci-dessous. Les actions de carte, de `/:id/moveStep` à `/:id/snooze`, renvoient la carte mise à jour ; 404 si la carte n'existe pas, et 401 si l'appelant ne peut pas la modifier.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Obtenir les tâches ouvertes de l'utilisateur actuel |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Obtenir une tâche par ID |
| GET | `/:id/contact` | JWT | Can view the card | Coordonnées de la personne concernée par une carte de flux de travail : `{ personId, displayName, mobilePhone, email }`. Permet à un appelant assigné sans accès aux Personnes de joindre la personne |
| GET | `/open` | JWT | Tasks.View | Chaque tâche ouverte de l'église qui n'est pas une carte de flux de travail, par `taskNumber` |
| GET | `/closed` | JWT | — | Obtenir les tâches fermées de l'utilisateur actuel |
| GET | `/timeline?taskIds=` | JWT | — | Obtenir les données de chronologie des tâches par ID de tâche séparés par des virgules |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Obtenir la tâche de mise à jour de répertoire d'une personne |
| GET | `/person/:personId` | JWT | Tasks.View | Toutes les tâches et cartes de flux de travail concernant une personne, ouvertes et fermées, les plus récentes en premier |
| GET | `/cards/my` | JWT | — | Cartes de flux de travail ouvertes assignées à l'utilisateur actuel, triées par `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Tout ce dont un tableau de flux de travail a besoin en un seul appel : `{ workflow, steps, cards, routes, actions }`. `steps` sont dans l'ordre de `sort`, `cards` sont les cartes ouvertes du flux de travail (par `sort`, puis `taskNumber`), et `routes` et `actions` sont toutes les routes d'étape et toutes les actions d'étape du flux de travail |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Créer ou mettre à jour des tâches. Ajoutez `?type=directoryUpdate` pour traiter les tâches de mise à jour de répertoire (téléverse automatiquement les photos). Sans Tasks.Edit, une demande `directoryUpdate` ne peut que créer une tâche (un `id` renvoie 401), concernant l'appelant ou un membre du foyer ayant le rôle Child lorsque l'appelant est le Head ou le Spouse de ce foyer (401 sinon ; une date de naissance enregistrée ne doit pas montrer l'enfant comme ayant 18 ans ou plus, ni l'appelant comme ayant moins de 18 ans). Une demande `accountDeletion` concerne toujours l'appelant. Une tâche dotée d'un `workflowId` ou d'un `stepId` est refusée (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Joindre la conversation de notes à une carte. Corps : `{ conversationId }`. La première conversation jointe l'emporte ; les appels suivants renvoient la carte sans modification |
| POST | `/loadForGroups` | JWT | Tasks.View | Charger les tâches de groupes précis. Corps : `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Statuer sur la demande de suppression de compte d'un membre (une tâche dont `taskType` vaut `accountDeletion`). Corps : `{ outcome, reason? }`, où `outcome` vaut `approved` ou `rejected`. L'approbation anonymise la personne et retire son compte de connexion ; le refus exige un `reason` d'au moins 10 caractères. Dans les deux cas, la tâche est fermée et le demandeur est informé. 404 lorsque la tâche n'est pas une demande de suppression ; 400 lorsqu'elle est déjà fermée ou que le corps est invalide |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Ajouter un sujet à un flux de travail sous forme de carte. Corps : `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` vaut `person` par défaut). La carte commence à `stepId`, ou à la première étape du flux de travail, et les actions de cette étape ainsi que ses routes `onEnter` s'exécutent. Un sujet qui a déjà une carte ouverte dans le flux de travail reçoit cette carte au lieu d'une seconde. Renvoie la carte (`{}` lorsque le flux de travail n'a aucune étape) ; 400 pour un flux de travail de confirmation de service, dont les cartes sont émises à partir d'un plan |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Ajouter plusieurs personnes à un flux de travail. Corps : `{ workflowId, stepId?, people: [{ id, label }] }`. Les personnes qui ont déjà une carte ouverte dans le flux de travail sont ignorées. Renvoie les cartes créées ; 400 pour un flux de travail de confirmation de service |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Déplacer plusieurs cartes vers une étape, comme le fait `/:id/moveStep`. Corps : `{ ids, stepId }`. Renvoie `{ updated, skipped }` (tableaux d'ID) ; une carte est ignorée lorsqu'elle est introuvable, que l'appelant ne peut pas la modifier, ou que `stepId` ne fait pas partie de son flux de travail |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Terminer plusieurs cartes sans route de résultat, comme le fait `/:id/complete`. Corps : `{ ids }`. Renvoie `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Réassigner plusieurs cartes. Corps : `{ ids, assignedToType, assignedToId, assignedToLabel }`. Renvoie `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Reporter plusieurs cartes. Corps : `{ ids, days }` ou `{ ids, until }`, comme pour `/:id/snooze`. Renvoie `{ updated, skipped }` ; avec un report invalide, chaque ID revient dans `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Déplacer une carte vers une autre étape de son flux de travail. Corps : `{ stepId }` (400 lorsque l'étape ne fait pas partie du flux de travail de la carte). Il s'agit d'un déplacement manuel : les actions de l'étape et ses routes `onEnter` ne s'exécutent pas, mais sa date d'échéance et, pour une carte non assignée, son assigné par défaut s'appliquent toujours |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Déplacer manuellement une carte vers l'étape suivante dans l'ordre de `sort`. La carte est renvoyée sans modification lorsqu'il n'y a pas d'étape suivante |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Déplacer manuellement une carte vers l'étape précédente. La carte est renvoyée sans modification lorsqu'il n'y a pas d'étape précédente |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Terminer l'étape actuelle d'une carte. Corps : `{ routeId? }`. Avec l'ID d'une route de l'étape actuelle de la carte, la carte la suit : vers le `targetStepId` de la route (en exécutant les actions et les routes `onEnter` de cette étape), ou, pour un `targetWorkflowId`, la carte est fermée et une nouvelle carte pour le même sujet démarre dans ce flux de travail. Sans route, ou avec une route sans cible, la carte est fermée. Une carte de confirmation de service n'est pas fermée de cette manière : elle reste ouverte, reportée jusqu'à la date limite de réponse, jusqu'à ce que le bénévole réponde |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Fermer une carte sans exécuter de routes ni d'actions, et consigner `Removed` dans son historique. À utiliser pour retirer une carte d'un tableau ; `DELETE /:id` refuse les cartes de flux de travail |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Réassigner une carte. Corps : `{ assignedToType, assignedToId, assignedToLabel }`. Le changement est consigné dans l'historique de la carte, et une personne nouvellement assignée est avertie, sauf si elle s'est assigné la carte elle-même |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Épingler ou désépingler l'assignation d'une carte. Corps : `{ pinned }` (vaut true par défaut). Tant qu'elle est épinglée, l'assigné par défaut d'une étape n'est pas appliqué lorsque la carte y entre |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Reporter une carte. Corps : `{ days }` (un nombre positif) ou `{ until }` (une date-heure future, utilisée lorsque les deux sont envoyés) ; 400 `Invalid snooze date` sinon. Définit `snoozedUntil`, et la personne assignée est avertie lorsque le report prend fin |
| DELETE | `/:id` | JWT | Tasks.Edit | Supprimer définitivement une tâche simple (404 si elle est introuvable). Les cartes de flux de travail et les demandes de suppression de compte sont refusées avec 400 : fermez une carte avec `POST /:id/remove`, et réglez une demande de suppression avec `POST /:id/accountDeletionDecision` |

## Flux de travail {#workflows}

Chemin de base : `/doing/workflows`

Les flux de travail ont remplacé les anciennes automatisations : les points de terminaison `/doing/automations` et `/doing/actions` n'existent plus, et une automatisation planifiée est désormais un déclencheur de flux de travail de type `schedule`. Les éléments s'articulent ainsi :

- Un **flux de travail** est un tableau composé d'**étapes** ordonnées (ses colonnes). Les flux de travail peuvent être classés sous une **catégorie de flux de travail**.
- Une **carte** est une tâche dotée d'un `workflowId` et d'un `stepId`, concernant un sujet (généralement une personne, dans `associatedWithType` et `associatedWithId`). Les cartes sont ajoutées et déplacées avec les actions de carte décrites sous [Tâches](#tasks) ; `POST /doing/tasks` les refuse.
- Une étape a des **actions d'étape**, exécutées dans l'ordre de `sort` lorsqu'une carte entre dans l'étape (envoyer un courriel ou un texte, attendre quelques jours, ajouter la personne à un groupe, créer une tâche, appeler un webhook, etc.), et des **routes d'étape**, qui déterminent où la carte va ensuite. Les routes `onEnter` la font avancer automatiquement, toujours ou lorsque la personne correspond aux conditions de la route. Les routes `onComplete` sont les résultats qu'un appelant choisit en terminant la carte ; l'une mène à une autre étape, à un autre flux de travail, ou ferme la carte.
- Les **déclencheurs de flux de travail** ajoutent des cartes automatiquement. Un déclencheur `event` se déclenche à l'occasion d'une activité ailleurs dans l'API (une personne créée, un don, une soumission de formulaire, une adhésion à un groupe, et d'autres) et la filtre à l'aide d'un arbre de conditions stocké sur le déclencheur. Un déclencheur `schedule` est évalué peu après minuit, dans le fuseau horaire de l'église, et ajoute chaque personne qui correspond à ses **conditions**, lesquelles sont regroupées avec ET/OU par des **conjonctions**. Les routes d'étape `personMatch` utilisent les mêmes conditions et conjonctions.
- Chaque fois qu'un déclencheur ajoute une carte, il consigne une **exécution** (`pending`, `success`, `failed` ou `paused`). Une tentative échouée est relancée automatiquement, jusqu'à 6 tentatives au total, et les exécutions peuvent être relancées, suspendues et reprises manuellement.

Un flux de travail dont `workflowType` vaut `assignmentConfirmation` est un flux de travail de confirmation de service. Ses cartes sont émises à partir d'un plan, une par affectation (`POST /doing/plans/:id/issueRequests`), et elles se ferment lorsque le bénévole accepte ou refuse, lorsque la demande est modifiée ou retirée, ou lorsque sa date limite de réponse est dépassée.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Lister tous les flux de travail de l'église, par `sort` puis par nom |
| GET | `/:id` | JWT | Tasks.View | Obtenir un flux de travail par ID |
| GET | `/:id/report` | JWT | Tasks.View | Rapport du tableau : `{ stepCounts, overdue, throughput }`. `stepCounts` correspond aux cartes ouvertes par étape (`[{ stepId, count }]`), `overdue` aux cartes ouvertes dont la `dueDate` est dépassée et qui ne sont pas reportées (échéance la plus ancienne en premier), et `throughput` aux cartes fermées par jour au cours des 30 derniers jours (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Modèles de démarrage pour les nouveaux flux de travail : `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des flux de travail (lot). Champs : `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` doit être vide ou valoir `assignmentConfirmation`, et ne peut pas être modifié une fois le flux de travail créé (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Créer un flux de travail à partir d'un modèle de démarrage, avec les étapes, les actions d'étape et les routes du modèle. Corps : `{ templateKey, name? }`. 404 pour une clé inconnue. Le modèle `assignmentConfirmation` envoie des textos, il exige donc aussi Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Copier un flux de travail, nommé d'après l'original auquel on ajoute `(copy)`, avec ses étapes et ses actions d'étape. Les routes d'étape et leurs conditions ne sont copiées que pour un flux de travail de confirmation de service ; les déclencheurs et les cartes ne sont jamais copiés. Renvoie le nouveau flux de travail ; 404 si la source est introuvable, et 401 lorsque l'appelant n'a pas l'autorisation pour l'une de ses [actions d'étape](#workflow-step-actions) |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer un flux de travail avec ses déclencheurs, ses étapes, ses actions d'étape et ses routes d'étape. Ses cartes ouvertes sont fermées, et non supprimées |

## Catégories de flux de travail

Chemin de base : `/doing/workflowCategories`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Lister les catégories de flux de travail, par `sort` puis par nom |
| GET | `/:id` | JWT | Tasks.View | Obtenir une catégorie de flux de travail par ID |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des catégories de flux de travail (lot). Champs : `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer une catégorie de flux de travail. Les flux de travail qui la référencent restent tels quels |

## Étapes de flux de travail

Chemin de base : `/doing/workflowSteps`

Une étape appartient à un flux de travail (`workflowId`) et a un `name`, un `sort`, des `instructions` facultatives, un assigné par défaut (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) attribué à une carte non assignée qui entre dans l'étape, ainsi que `expectedResponseDays`, qui fixe la date d'échéance de la carte à son entrée.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lister les étapes d'un flux de travail, dans l'ordre de `sort` |
| GET | `/:id` | JWT | Tasks.View | Obtenir une étape par ID |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des étapes (lot) |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer une étape et ses actions d'étape. Les cartes ouvertes de l'étape passent à la première étape restante du flux de travail, ou sont fermées lorsqu'il ne reste aucune étape ; les cartes de confirmation de service de l'étape sont fermées |

## Routes d'étape de flux de travail

Chemin de base : `/doing/workflowStepRoutes`

Une route appartient à une étape (`stepId`, avec son `workflowId`) et a un `trigger` (`onEnter` ou `onComplete`), un `kind` (`always`, `personMatch` ou `outcome`), un `label` et un `sort`. Sa cible est `targetStepId` pour se déplacer dans le flux de travail, `targetWorkflowId` (`onComplete` uniquement) pour confier le sujet à un autre flux de travail, ou aucune des deux pour fermer la carte. Lorsqu'une carte entre dans une étape, ses routes `onEnter` sont vérifiées dans l'ordre de `sort`, et la première qui correspond est suivie.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Lister les routes d'une étape, dans l'ordre de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lister toutes les routes d'un flux de travail |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des routes (lot). L'enregistrement d'une route `personMatch` crée aussi sa conjonction racine (`groupType` `and`) lorsqu'elle n'en a pas, prête à recevoir des conditions |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer une route avec ses conditions et ses conjonctions |

## Actions d'étape de flux de travail {#workflow-step-actions}

Chemin de base : `/doing/workflowStepActions`

Une action appartient à une étape (`stepId`) et a un `sort`, un `actionType` et une `config`, une chaîne JSON dont les clés dépendent du type :

- `delay` : `days`. Met la carte en attente ; les actions restantes de l'étape s'exécutent à la fin de l'attente.
- `addNote` : `note`.
- `sendEmail` : `templateId`, `subject`. `sendText` : `message`. Les deux vont à la personne de la carte.
- `addToGroup`, `removeFromGroup`, `recordAttendance` : `groupId`, `groupLabel`.
- `addToWorkflow` : `workflowId`, `stepId`, `workflowLabel`.
- `setField` : `field`, `value`, `fieldLabel`.
- `createTask` : `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson` : `personId`, `personLabel`, `message`.
- `webhook` : `url`. Envoie `{ cardId, workflowId, stepId, personId, personName }` au format JSON.
- `sendAssignmentRequest` (flux de travail de confirmation de service uniquement) : `channel` (`email` ou `sms`), `message`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Lister les actions d'une étape, dans l'ordre de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lister les actions de chaque étape d'un flux de travail |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des actions d'étape (lot). 404 lorsque le `stepId` d'une action est introuvable ; 400 lorsque `config` n'est pas du JSON valide. `sendAssignmentRequest` n'est accepté que dans un flux de travail de confirmation de service, exige un `channel` valant `email` ou `sms` (400), et avec `sms` exige aussi Texting.Send (401). Ces flux de travail refusent `sendEmail`, `sendText` et `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer une action d'étape |

## Déclencheurs de flux de travail

Chemin de base : `/doing/workflowTriggers`

Un déclencheur a un `name`, un `triggerKind` (`event`, la valeur par défaut, ou `schedule`), le `workflowId` auquel il ajoute des cartes, et une `stepId` facultative où démarrer (sinon la première étape du flux de travail). Un déclencheur `event` a aussi un `eventType` et des `conditions`, une chaîne JSON contenant un arbre de filtres : des nœuds de groupe, `{ type: "group", conjunction, children }` avec une `conjunction` valant `AND` ou `OR`, et des nœuds de condition, `{ type: "condition", field, operator, value }`, dont l'`operator` est l'un de `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` ou `notIn`. `GET /fields` liste les types d'événements et les champs que chacun propose. Un déclencheur `schedule` a `recurs` (`daily`, `weekly`, `monthly` ou `yearly`), qui limite chaque personne à une carte du déclencheur par période, ou à une seule carte au total lorsqu'il est vide ; ses conditions sont des [Conditions](#conditions) regroupées par des [Conjonctions](#conjunctions). Avec `oncePerSubject` (vrai par défaut), un sujet qui a déjà eu une carte dans le flux de travail n'est pas de nouveau ajouté ; `allowRepeatAfterClose` (faux par défaut) restreint cela aux sujets ayant une carte ouverte. `active` vaut vrai par défaut.

Une exécution est `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, où `eventType` est l'événement d'origine, `schedule` ou `runNow`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Lister tous les déclencheurs de l'église, par nom |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lister les déclencheurs qui ajoutent des cartes à un flux de travail |
| GET | `/fields` | JWT | Tasks.View | Les types d'événements qu'un déclencheur `event` peut utiliser et les champs que ses conditions peuvent tester : `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | Les 100 exécutions les plus récentes d'un déclencheur, les plus récentes en premier |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | Les 200 exécutions les plus récentes d'un flux de travail, les plus récentes en premier |
| GET | `/check` | Internal | — | Exécuter maintenant chaque déclencheur `schedule` actif, pour toutes les églises. Un mécanisme de secours serveur à serveur pour la minuterie planifiée, protégé par l'en-tête de clé d'API interne (401 sans lui). Renvoie `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des déclencheurs (lot). Ajouter un déclencheur pour un événement `donation.` ou `subscription.`, ou en faire pointer un vers un autre flux de travail, exige aussi Donations.View (401 sans cette autorisation). L'enregistrement d'un déclencheur `schedule` crée aussi sa conjonction racine (`groupType` `and`) lorsqu'il n'en a pas |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Appliquer un déclencheur à toutes les personnes qui y correspondent dès maintenant. Un déclencheur `schedule` exécute ses conditions avec ses règles habituelles d'une fois par période et d'une fois par personne. Un déclencheur `event` est pris en charge pour `person.created` et `person.updated` (toutes les personnes qui correspondent à ses conditions) et pour `group.member.added` et `list.member.added` (membres actuels du groupe ou de la liste nommés dans ses conditions), en ignorant toute personne qui a déjà eu une carte dans le flux de travail. Renvoie `{ created, skipped }` ; 400 avec `{ error }` pour tout autre type d'événement ou une condition de groupe ou de liste manquante ; 404 si introuvable |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Désactiver un déclencheur et suspendre ses exécutions en attente. Renvoie le déclencheur ; 404 si introuvable |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Réactiver un déclencheur et remettre ses exécutions suspendues en attente, à exécuter immédiatement. Renvoie le déclencheur ; 404 si introuvable |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Relancer une exécution maintenant et la renvoyer avec son nouveau statut. 404 si introuvable ; 400 lorsqu'elle a déjà réussi ou que son déclencheur a été supprimé |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Suspendre une exécution en attente afin qu'elle ne soit pas relancée. 404 si introuvable ; 400 lorsqu'elle n'est pas en attente |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Remettre une exécution suspendue en attente, à exécuter immédiatement. 404 si introuvable ; 400 lorsqu'elle n'est pas suspendue |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer un déclencheur avec ses conditions et ses conjonctions |

## Conditions {#conditions}

Chemin de base : `/doing/conditions`

Une condition est un test dans l'arbre de conditions d'un déclencheur de flux de travail `schedule` ou d'une route d'étape `personMatch`. Elle appartient à une conjonction (`conjunctionId`) et a un `field`, un `fieldData`, un `operator`, une `value` et un `label`. `field` vaut `today` (un test sur la date actuelle de l'église ; `fieldData`, une chaîne JSON, peut définir `datePart` à `dayOfMonth`, `dayOfWeek` ou `month`), `giving` (donateurs réguliers ayant cessé de donner ; `fieldData` définit `regularWeeks`, `minWeeks` et `lapsedWeeks`), ou un champ de personne que le module Membership fait correspondre, où `value` peut être un jeton relatif comme `{currentMonth}`. L'enregistrement ou la suppression d'une condition dont le `field` vaut `giving` exige Donations.View en plus de Tasks.Admin.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Obtenir une condition par ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtenir toutes les conditions d'un déclencheur de flux de travail |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtenir toutes les conditions d'une route d'étape |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Créer ou mettre à jour des conditions |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Supprimer une condition |

## Conjonctions {#conjunctions}

Chemin de base : `/doing/conjunctions`

Les conjonctions regroupent les conditions en arbre. Chacune appartient à un seul propriétaire, un déclencheur de flux de travail (`triggerId`) ou une route d'étape (`stepRouteId`), et peut s'imbriquer sous une autre conjonction (`parentId` ; la racine n'en a pas). Un `groupType` valant `OR` correspond aux personnes qui remplissent l'une quelconque de ses conditions ou de ses groupes enfants ; toute autre valeur exige qu'elles les remplissent toutes.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Obtenir une conjonction par ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtenir toutes les conjonctions d'un déclencheur de flux de travail |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtenir toutes les conjonctions d'une route d'étape |
| POST | `/` | JWT | Tasks.Admin | Créer ou mettre à jour des conjonctions |
| DELETE | `/:id` | JWT | Tasks.Admin | Supprimer une conjonction |

## Authentifications des fournisseurs de contenu

Chemin de base : `/doing/contentProviderAuths`

Gère les enregistrements d'authentification OAuth pour les fournisseurs de contenu externes (par exemple les intégrations de logiciels de présentation).

`accessToken` et `refreshToken` sont chiffrés au repos avec `EncryptionHelper` et déchiffrés à la lecture. L'API renvoie `accessToken` comme jeton en clair et exclut `refreshToken` de toutes les réponses ; les clients le renouvellent par `POST /refresh`. Les lignes enregistrées avant le chiffrement contiennent du texte brut (qui ne contient jamais de `|`) ; elles sont lues telles quelles, et chiffrées la prochaine fois qu'elles sont enregistrées.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Lister toutes les authentifications de fournisseurs de contenu |
| GET | `/:id` | JWT | Plans.Edit | Obtenir une authentification de fournisseur de contenu par ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Obtenir plusieurs authentifications de fournisseurs de contenu par ID séparés par des virgules |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Obtenir toutes les authentifications de fournisseurs de contenu d'un ministère |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Obtenir l'enregistrement d'authentification d'un ministère et d'un fournisseur précis |
| GET | `/church` | JWT | Plans.Edit | Lister les connexions au niveau de l'église, c'est-à-dire les enregistrements sans `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Obtenir la connexion au niveau de l'église pour un fournisseur |
| POST | `/` | JWT | Plans.Edit | Créer ou mettre à jour des authentifications de fournisseurs de contenu |
| POST | `/church/:providerId` | JWT | Plans.Edit | Créer ou remplacer la connexion au niveau de l'église pour un fournisseur. Corps : `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` est obligatoire (400) ; un `refreshToken` omis conserve celui qui est stocké, et `tokenType` vaut `Bearer` par défaut |
| POST | `/exchange` | JWT | Plans.Edit | Terminer la connexion OAuth (PKCE) d'un fournisseur sur le serveur et stocker les jetons. Corps : `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Enregistre dans la connexion de ce ministère lorsque `ministryId` est envoyé, sinon dans la connexion au niveau de l'église, en remplaçant ce qui était stocké. 400 lorsqu'un paramètre manque, que le fournisseur ne prend pas en charge l'échange de code, ou que l'échange échoue |
| POST | `/refresh` | JWT | Plans.Edit | Renvoyer une connexion avec un jeton d'accès utilisable, en le renouvelant d'abord s'il a expiré. Corps : `{ providerId, ministryId? }`. Les clients renouvellent par cette route, car les réponses de ce contrôleur omettent `refreshToken`. 404 `Not linked` lorsqu'il n'y a aucune connexion ; 400 lorsqu'elle ne peut pas être renouvelée |
| DELETE | `/:id` | JWT | Plans.Edit | Supprimer une authentification de fournisseur de contenu |

## Mandataire de fournisseur

Chemin de base : `/doing/providerProxy`

Transmet les requêtes aux fournisseurs de contenu externes (par exemple ProPresenter, EasyWorship). Renouvelle automatiquement les jetons lorsqu'ils expirent.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Parcourir les fichiers du fournisseur de contenu. Corps : `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Obtenir les présentations d'un fournisseur de contenu. Corps : `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Obtenir une liste de lecture d'un fournisseur de contenu. Corps : `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Obtenir les instructions d'un élément de contenu. Corps : `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Obtenir les instructions détaillées d'un élément de contenu. Corps : `{ ministryId, providerId, path }` |

## Écrans

Chemin de base : `/doing/screens`

Les écrans d'affichage sont les appareils de l'église enregistrés auprès de l'application FreePlay. Un écran joue l'horaire du groupe d'écrans auquel il est assigné (le `contentType` de l'appareil est `freeplayScreen` et son `contentId` est l'ID du groupe d'écrans). Les deux routes d'appareil sont appelées par l'écran lui-même et s'authentifient avec le secret de l'appareil, dans l'en-tête `x-device-secret`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Lister les appareils FreePlay de l'église : `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` et `screenGroupName` sont définis pour un appareil assigné à un groupe d'écrans ; `status` est son dernier compte rendu envoyé à `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }` : le fuseau horaire dans lequel les heures des entrées d'horaire sont lues (celui de l'église, sinon celui de son campus, sinon `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | Le manifeste de lecture qu'un écran télécharge : `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` est l'horaire du groupe d'écrans pour les 7 prochains jours, les chevauchements étant résolus (`[{ id, title, start, end, endBehavior, items }]`), `fallback` contient les éléments de la liste de lecture par défaut du groupe, et `rev` est un condensé du contenu pour détecter les changements. Chaque élément a `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, des `headers` de requête facultatifs, et `resolve` (`url`, ou `lan` pour un média que l'écran trouve sur son réseau local). Exige l'en-tête `x-device-secret` (401) ; 404 lorsque l'appareil n'est assigné à aucun groupe d'écrans ou que le groupe n'existe plus |
| POST | `/status/:deviceId` | Public | — | Signaler l'état d'un écran. Le corps JSON est stocké comme `status` de l'appareil et sa `lastActiveDate` est mise à jour. Exige l'en-tête `x-device-secret` (401) |

## Disponibilité des écrans {#screen-readiness}

Chemin de base : `/doing/screenReadiness`

Paramètres de l'envoi facultatif du samedi par courriel qui liste les écrans non prêts pour le dimanche.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` liste les personnes qui peuvent être choisies, sous la forme `[{ id, displayName }]` : toutes les personnes ayant Plans.Edit, les administrateurs de l'église et l'appelant |
| POST | `/` | JWT | Plans.Edit | Enregistrer les paramètres. Corps : `{ enabled, personIds }`. Les ID absents de `people` sont retirés. Renvoie `{ enabled, personIds }` enregistrés ; `400` lorsque `enabled` est vrai et que personne ne reste |

## Groupes d'écrans

Chemin de base : `/doing/screenGroups`

Un groupe d'écrans est un ensemble d'écrans qui partagent un même horaire. `defaultPlaylistId` désigne la liste de lecture de repli du groupe, renvoyée comme `fallback` dans le manifeste de l'écran.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Lister les groupes d'écrans, par nom |
| GET | `/:id` | JWT | Plans.Edit | Obtenir un groupe d'écrans par ID |
| POST | `/` | JWT | Plans.Edit | Créer ou mettre à jour des groupes d'écrans (lot). Champs : `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Supprimer un groupe d'écrans et ses entrées d'horaire |

## Listes de lecture

Chemin de base : `/doing/playlists`

Une liste de lecture est une liste nommée et ordonnée d'`items` multimédias, chacun `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }`, avec un `mediaType` valant `video`, `image` ou `audio`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Lister les listes de lecture, par nom |
| GET | `/:id` | JWT | Plans.Edit | Obtenir une liste de lecture par ID |
| POST | `/` | JWT | Plans.Edit | Créer ou mettre à jour des listes de lecture (lot). Champs : `name`, `items` ; le serveur définit `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Supprimer une liste de lecture |

## Entrées d'horaire

Chemin de base : `/doing/scheduleEntries`

Une entrée d'horaire place du contenu sur le calendrier d'un groupe d'écrans (`screenGroupId`). `targetType` vaut `playlist` (`targetId` est un ID de liste de lecture), `planType` (`targetId` est un ID de type de plan, et l'écran joue le plan actuel de ce type), ou `providerFolder` (`providerId` et `providerPath`). `start` et `end` sont des heures murales dans le fuseau horaire de l'église, écrites `YYYY-MM-DDTHH:mm:ss` sans décalage. `recurrenceRule` est une chaîne RRULE iCalendar (une règle qui se répète plus souvent que chaque jour ne joue qu'une fois), et `exceptionDates` liste les dates à ignorer. `endBehavior` vaut `loop` (par défaut), `fallback` ou `teacherPaced` ; l'ancienne valeur `holdLast` est jouée comme `teacherPaced`. `enabled` vaut vrai par défaut. Lorsque des entrées se chevauchent, celle qui a commencé le plus tard est jouée.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Lister toutes les entrées d'horaire de l'église, par `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Lister les entrées d'horaire d'un groupe d'écrans, par `start` |
| GET | `/:id` | JWT | Plans.Edit | Obtenir une entrée d'horaire par ID |
| POST | `/` | JWT | Plans.Edit | Créer ou mettre à jour des entrées d'horaire (lot) |
| DELETE | `/:id` | JWT | Plans.Edit | Supprimer une entrée d'horaire |

## Pages connexes

- [Points de terminaison Membership](./membership.md) — Personnes, groupes, rôles et autorisations
- [Points de terminaison Attendance](./attendance.md) — Suivi des services et des visites
- [Structure des modules](../module-structure.md) — Modèles d'organisation du code
