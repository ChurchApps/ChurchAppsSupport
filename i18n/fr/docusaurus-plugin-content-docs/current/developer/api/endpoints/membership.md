---
title: "Points de terminaison Membership"
description: "Référence des points d’accès de l’API Membership : personnes, foyers, groupes, listes, champs personnalisés, rôles, formulaires, paramètres, domaines, webhooks et journaux d’audit, avec règles d’accès."
---

# Points de terminaison Membership

<div class="article-intro">

Le module Membership gère les personnes, les églises, les campus, les groupes, les foyers, les listes enregistrées, les champs personnalisés des personnes, les rôles, les autorisations, les formulaires et les paramètres. C'est le plus volumineux des modules ; il fournit la couche centrale d'identité et d'autorisation pour tous les autres modules. Il regroupe aussi les outils d'administration de l'église : domaines et sites, webhooks, journal d'audit, lots annulables, export et effacement RGPD, et contrôles de santé du serveur.

</div>

**Chemin de base :** `/membership`

## Personnes {#people}

Chemin de base : `/membership/people`

Lorsqu'une ligne indique **Member**, un appelant sans People.View est admis selon le paramètre `directoryVisibility` de l'église : `Members` (par défaut) admet un statut de membre Member ou Staff, `Regular Attendees` ajoute Regular Attendee, `Everyone` ajoute Visitor, et `Staff` n'admet personne.

Un appelant admis en tant que **Member** qui n'a pas non plus People.Edit ne reçoit des champs de répertoire que par les routes qui listent ou recherchent des personnes : `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` et `allowDirectMessages`. `contactInfo` exclut tout ce que la personne masque, et une recherche par courriel ou téléphone ne correspond pas à une valeur que l'appelant ne peut pas voir.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | Lister toutes les personnes de l'église. Les appelants sans People.View ni People.Edit ne reçoivent que les champs de l'annuaire. Chaque personne qui a un foyer porte aussi `householdOrder`, sa place dans celui-ci en comptant à partir de 0 : chef de famille, conjoint, enfants, puis toutes les autres personnes, chacune du plus âgé au plus jeune, puis par nom. Il est calculé à partir des personnes renvoyées et n'est jamais enregistré, afin que les clients puissent trier une famille sans dates de naissance |
| GET | `/list?pageSize=` | JWT | People.View or Member | Personnes par ordre alphabétique (nom de famille, puis prénom). `pageSize` limite le nombre de résultats ; omettez-le ou envoyez `0` pour tout obtenir. Les appelants sans People.View ont besoin d'un accès au répertoire et obtiennent la vue du répertoire : les personnes désabonnées et celles hors du palier `directoryVisibility` de l'église sont exclues, et les champs de contact que l'appelant ne peut pas voir sont retirés |
| GET | `/:id` | JWT | People.View or own record | Obtenir une personne par ID (inclut les soumissions de formulaires) |
| GET | `/:id/household` | JWT | People.View or Member | Le foyer de la personne tel que l'annuaire le présente : `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` lorsque la personne n'a pas de foyer ou n'est pas listée dans l'annuaire |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Obtenir plusieurs personnes par ID séparés par des virgules. Les appelants People.ViewNames sans People.View obtiennent le modèle de base, les personnes désabonnées étant exclues (sauf l'appelant) |
| GET | `/basic?ids=` | JWT | — | Obtenir les renseignements de base (nom seulement) pour plusieurs personnes |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, trié par nom de famille puis prénom, pour des identifiants séparés par des virgules que l'appelant possède déjà, afin que les rôles sans People.View (dons, présences) puissent identifier les personnes. Ni recherche ni filtre de répertoire |
| POST | `/names` | JWT | Any church permission | Identique à `GET /names`. Corps : `{ peopleIds }` (ou `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Personnes récemment ajoutées. Les appelants People.ViewNames sans People.View (même les membres ayant accès au répertoire) obtiennent le modèle de base (`id`, `name.display`, `photo`, `membershipStatus`) avec les personnes désabonnées exclues |
| GET | `/guest-register/options?churchId=` | Public | — | Liste de contrôle de l'inscription des visiteurs par code QR : renvoie `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, chacun valant `"off"`, `"optional"` ou `"required"` (lu à partir du paramètre public `guestRegistrationFields` ; les valeurs manquantes ou mal formées reviennent à courriel et téléphone facultatifs, le reste désactivé). Exige `enableQRGuestRegistration`, sauf si la requête porte un jeton de site ou d'église correspondant ; limité en débit (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Rechercher des personnes par nom ou par courriel (jusqu'à 100, triées par nom de famille puis prénom). Les appelants People.ViewNames sans People.View (même les membres ayant accès au répertoire) obtiennent une recherche par nom renvoyant le modèle de base ; une recherche par `email` renvoie `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Rechercher par numéro de téléphone |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Obtenir les personnes d'un groupe précis. `401` sauf si l'appelant a GroupMembers.View ou appartient au groupe |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Obtenir toutes les personnes d'un foyer. Un appelant qui a Attendance.Checkin mais aucune des deux autorisations sur les personnes obtient le modèle d'enregistrement à l'arrivée (nom, photo, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Toute autre personne sans People.View ni People.Edit ne peut lire que son propre foyer (401 sinon) |
| GET | `/attendance` | JWT | People.Edit | Charger les participants avec filtres (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Totaux des personnes de l'église : `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` contient une entrée `{ group, female, male, unassigned }` par tranche d'âge (`0-3` à `65+`, en ne comptant que les personnes ayant une date de naissance). Les autres sont des listes `{ name, count }` (`campus` porte aussi l'`id` du campus), les valeurs vides étant comptées comme `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Recherche à l'échelle de l'église des fiches probablement en double. Renvoie jusqu'à 100 paires sous la forme `{ person1, person2, matchedOn }`, où `matchedOn` liste `email`, `phone` et/ou `nameBirthDate` (même prénom, même nom de famille et même date de naissance). Les correspondances par courriel et par téléphone exigent aussi le même prénom, et une valeur partagée par plus de six personnes est ignorée |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Charger les données de chronologie pour des personnes et des groupes. Sans People.View, les personnes sont renvoyées au modèle de base, sans celles qui se sont désinscrites. Sans GroupMembers.View, les groupes confidentiels dont l'appelant ne fait pas partie sont exclus |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Obtenir une personne pour la vue du répertoire (respecte les préférences de visibilité). Envoyez `all` comme ID pour l'ensemble du répertoire. Avec People.View, l'appelant obtient la fiche complète avec les soumissions de formulaires, ou toutes les personnes pour `all`. Un appelant qui demande sa propre fiche obtient aussi la fiche complète. Tout autre appelant doit avoir accès au répertoire (401 sinon) et obtient le nom, la photo, `membershipStatus` et les champs de contact que les règles de visibilité lui permettent de voir ; pour `all`, il obtient le modèle de base des personnes du palier `directoryVisibility` de l'église, sans celles qui se sont désabonnées |
| GET | `/claim/:churchId` | JWT | — | Revendiquer une fiche de personne pour l'utilisateur actuel dans une église |
| POST | `/` | JWT | People.Edit or EditSelf | Créer ou mettre à jour des personnes (lot) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Rechercher des personnes (variante POST). Corps : `{ term }` ou `{ email }` ; mêmes règles de noms seulement que `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Recherche à plusieurs conditions (âge, birthMonth, membershipStatus, etc.). Une condition `hasLogin` (`"true"` ou `"false"`) nécessite People.View et renvoie 403 sans cette autorisation. Le corps est un tableau de conditions ; un corps vide signifie aucune condition, et tout autre corps qui n'est pas un tableau renvoie 400 |
| POST | `/loadOrCreate` | Public | — | Trouver ou créer une personne par courriel. Corps : `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | Inscription des visiteurs par code QR. Corps : `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (1 à 10 membres ; email, phone et maritalStatus s'appliquent seulement au premier membre). Les champs désactivés par l'église sont retirés ; les valeurs obligatoires manquantes ou invalides renvoient 400. D'abord, réutilise les personnes existantes : un membre correspond lorsqu'exactement une personne non supprimée a le même prénom (sans tenir compte de la casse) et le même courriel ou les mêmes chiffres de téléphone (domicile, travail ou mobile) ; un membre sans courriel ni téléphone correspond par prénom au sein du foyer correspondant. Les personnes correspondantes ne sont jamais modifiées. Les membres non associés rejoignent le foyer correspondant, ou sinon un nouveau foyer (nommé d'après le nom de famille du premier membre), avec `membershipStatus: "Visitor"` et l'`address` partagée. Enregistre `comments` comme note sur le premier membre, ajoute tout le monde au groupe privé `guestRegistrationGroupId` s'il est défini, et — lorsque `guestRegistrationRecordAttendance` vaut `"true"` — enregistre la présence aux horaires planifiés de ce groupe dont la fenêtre de pointage est ouverte à ce moment. Renvoie `{ householdId, people: [{ id, name }] }`, en reprenant les noms soumis plutôt que les noms enregistrés. Mêmes règles d'option d'inscription, de jeton et de limitation de débit que l'appel des options |
| POST | `/household/:householdId` | JWT | People.Edit | Mettre à jour les affectations des membres du foyer |
| POST | `/public/email` | Public | — | Envoyer un courriel à une personne. Corps : `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Comparer un ensemble de renseignements aux personnes existantes, par exemple avant de créer une fiche. Corps : `{ email, phone, firstName, lastName, birthDate }` (tous facultatifs). Renvoie jusqu'à 25 personnes dont le courriel correspond, dont le numéro de domicile, de travail ou mobile a les mêmes chiffres, ou qui partagent le prénom, le nom de famille et la date de naissance. Renvoie `[]` lorsque le corps n'a ni courriel, ni téléphone, ni nom complet et date de naissance. Les appelants sans People.View n'obtiennent que les personnes listées dans le répertoire |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | Fusionner deux fiches. Corps : `{ winnerId, loserId, person? }`, où `person` contient les valeurs de champs à conserver. Les appartenances aux groupes, les présences, les dons, les formulaires, les notes et le reste sont transférés vers `winnerId`, et `loserId` est supprimé, tout ou rien. L'appelant doit aussi avoir un accès en consultation aux membres de groupes, aux présences et aux dons, l'accès aux formulaires, et un accès en modification partout où la personne supprimée a des dossiers ; sinon `401` avec la raison dans `error`. `400` lorsqu'un identifiant manque, que les deux sont identiques ou que `loserId` est la fiche de l'appelant ; `404` lorsque l'une des deux personnes est introuvable. Renvoie `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Station key | Attendance.Checkin | Ajouter un invité à un foyer existant depuis une borne d'enregistrement. Corps : `{ first, last, email, householdId }`. Renvoie `{ id }`. `403` pour tout autre type d'identifiant ; `400` lorsqu'un champ manque ou que le foyer n'existe pas |
| POST | `/familyMember` | JWT | People.EditSelf | Ajouter une personne au foyer de l'appelant. Corps : `{ first, last, prefix, mobilePhone, email, photo, householdRole }` ; seul `first` est obligatoire (400 sans lui). `last` prend par défaut le nom de famille de l'appelant, et `householdRole` (`Head`, `Spouse`, `Child` ou `Other`) prend par défaut la valeur `Other`. Un appelant qui n'est pas le chef de famille ou le conjoint du foyer (ou qui est connu pour avoir moins de 18 ans) ne peut pas ajouter de `Head` ou de `Spouse` ; le rôle est enregistré comme `Other`. `photo` est une URL de données PNG d'au plus 5 Mo ; tout autre format est ignoré. Renvoie 403 lorsque l'église a un groupe d'approbation du répertoire (le paramètre `directoryApprovalGroupId`), et 401 lorsque l'appelant n'a pas de fiche de personne ni de foyer. Envoie `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Définir les mêmes valeurs sur plusieurs personnes. Corps : `{ personIds, updates }`, où `updates` peut contenir `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` et `school` ; les autres clés sont ignorées. Renvoie 400 lorsque `personIds` est vide ou que `updates` ne contient aucune de ces clés, et 404 (avec `missingIds`) lorsqu'un identifiant n'appartient pas à l'église, auquel cas rien n'est modifié. Renvoie `{ success, updatedIds, count, batchId }` et envoie `person.updated` pour chaque personne. Le `batchId` peut être annulé par l'intermédiaire de [Lots](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Supprimer plusieurs personnes à la fois. Corps : `{ personIds }`. Renvoie 400 lorsque la liste est vide, et 404 (avec `missingIds`) lorsqu'un identifiant n'appartient pas à l'église, auquel cas rien n'est supprimé. Renvoie `{ success, deletedIds, count, batchId }` et envoie `person.destroyed` pour chaque personne. Le `batchId` peut être annulé par l'intermédiaire de [Lots](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Supprimer une personne |

### Exemple : rechercher des personnes

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Exemple : créer une personne

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Utilisateurs {#users}

Chemin de base : `/membership/users`

Voir [Authentification et autorisations](./authentication.md) pour les points de terminaison de connexion, d'inscription et de gestion des mots de passe.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | Se connecter (courriel et mot de passe, renouvellement JWT ou authGuid) |
| POST | `/register` | Public | — | Inscrire un nouvel utilisateur |
| POST | `/forgot` | Public | — | Envoyer un courriel de réinitialisation du mot de passe |
| POST | `/setPasswordGuid` | Public | — | Définir le mot de passe à l'aide du GUID d'authentification du lien courriel |
| POST | `/verifyCredentials` | Public | — | Vérifier le courriel et le mot de passe, et renvoyer les églises associées |
| POST | `/loadOrCreate` | JWT | — | Trouver ou créer un utilisateur par courriel ou userId |
| POST | `/setDisplayName` | JWT | — | Mettre à jour le prénom et le nom de l'utilisateur |
| POST | `/updateEmail` | JWT | — | Changer l'adresse courriel d'un utilisateur. Corps : `{ email, userId?, code? }`. Lorsque les appelants modifient leur propre adresse et que le serveur peut envoyer des courriels, une requête sans `code` envoie un code à 6 chiffres à la nouvelle adresse et renvoie l'utilisateur inchangé avec `codeSent: true` ; la répéter avec `code` dans les 15 minutes effectue la modification. 400 pour un code incorrect ou expiré, 429 après trop de codes ou de tentatives |
| POST | `/updatePassword` | JWT | — | Changer le mot de passe de l'utilisateur (6 caractères minimum) |
| POST | `/updateOptedOut` | JWT | — | Régler le statut de désabonnement d'une personne |
| POST | `/sendInviteEmail` | JWT | People.Edit | Envoyer un courriel d'invitation à une personne de cette église (`email`, `personName`, `contextName`). Le bouton affiche **Sign Up** (S'inscrire) pour une personne sans compte, et **Log In** (Se connecter) pour un utilisateur existant. Un utilisateur qui ne s'est jamais connecté reçoit plutôt un lien **Set Your Password** (Définir votre mot de passe) valable 7 jours. Modèle fixe, donc il ne compte pas dans la limite quotidienne de courriels de l'église. Il a ses propres limites : 5 invitations par jour à une même adresse et 300 par jour pour l'église (`429` au-delà) |
| GET | `/search?term=` | JWT | Server.Admin | Rechercher tous les utilisateurs par nom ou courriel |
| DELETE | `/` | JWT | — | Supprimer le compte de l'utilisateur actuel |

## Églises

Chemin de base : `/membership/churches`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Charger toutes les églises de l'utilisateur actuel |
| GET | `/current` | JWT | — | L'église de l'appelant sous la forme `{ id, name, subDomain }`, pour les clients qui ne détiennent qu'un jeton. 404 si l'église n'existe plus |
| GET | `/:id` | JWT | — | Obtenir une église par ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Obtenir l'utilisateur administrateur de domaine d'une église |
| GET | `/:id/impersonate` | JWT | Server.Admin | Se faire passer pour une église (administrateur du serveur seulement) |
| GET | `/all?term=` | JWT | Server.Admin | Rechercher toutes les églises (administration) |
| GET | `/search/?name=` | Public | — | Rechercher des églises par nom |
| GET | `/lookup/?subDomain=&id=` | Public | — | Trouver une église par sous-domaine ou ID |
| POST | `/` | JWT | Settings.Edit | Mettre à jour les renseignements de l'église |
| POST | `/add` | JWT | — | Inscrire une nouvelle église. Champs obligatoires : name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Rechercher des églises par nom (variante POST) |
| POST | `/select` | JWT | — | Sélectionner ou changer d'église. Corps : `{ churchId }` ou `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Archiver ou désarchiver une église |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Autoriser une église à envoyer ses propres courriels (modèles de courriel, suivis de formulaires, courriels de flux de travail), ou retirer cette autorisation. Corps : `{ approved }`. Définit ou efface `emailApprovedDate` de l'église et renvoie l'église. 404 si l'église n'existe pas |
| POST | `/byIds` | Public | — | Charger plusieurs églises par IDs |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Supprimer les églises abandonnées depuis 7 jours ou plus |

## Campus

Chemin de base : `/membership/campuses`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister les campus de l'église, triés par nom |
| GET | `/:id` | JWT | — | Obtenir un campus par ID |
| GET | `/public/:churchId` | Public | — | Les campus d'une église, sous la forme `{ id, name }` seulement, pour les filtres publics par campus comme le répertoire des groupes |
| POST | `/` | JWT | Settings.Edit | Créer ou mettre à jour des campus (lot). Champs : `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer un campus. La ligne est marquée supprimée et n'apparaît plus dans aucune des lectures ci-dessus |

## Groupes

Chemin de base : `/membership/groups`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les groupes |
| GET | `/:id` | JWT | — | Obtenir un groupe par ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Rechercher des groupes par filtres de service |
| GET | `/my` | JWT | — | Obtenir les groupes de l'utilisateur actuel |
| GET | `/my/:tag` | JWT | — | Obtenir les groupes de l'utilisateur actuel filtrés par étiquette |
| GET | `/tag/:tag` | JWT | — | Obtenir tous les groupes ayant une étiquette précise |
| GET | `/public/:churchId/:id` | Public | — | Obtenir un groupe public par église et ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Obtenir les groupes publics par étiquette |
| GET | `/public/:churchId/label?label=` | Public | — | Obtenir les groupes publics par libellé |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtenir un groupe public par slug |
| GET | `/public/:churchId/list` | Public | — | Lister les groupes d'une église étiquetés `standard`, à l'exclusion des groupes archivés et confidentiels. Triés par catégorie puis par nom, chacun avec son `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | Une ligne par groupe `standard` : `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` et `leaves90` comptent les 90 derniers jours, et `churnRate90` est le nombre de départs exprimé en pourcentage de l'effectif du groupe au début de cette période |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Détail de santé d'un groupe : `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` contient `{ month, joins, leaves }` pour chacun des 12 derniers mois civils, et `demographics` contient les répartitions `gender` et `ageGroups` des membres |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Plans de service auxquels le groupe est lié par l'intermédiaire de [Groupes associés](#associated-groups) de type de contenu `planType`, les dates de service les plus récentes en premier. Un lien dont `settings` vaut `past` ou `future` limite ses plans à ce côté d'aujourd'hui. Renvoie 403 pour un appelant qui n'est pas membre et n'a aucune des deux autorisations, et `[]` lorsqu'aucun type de plan n'est lié |
| POST | `/` | JWT | Groups.Edit | Créer ou mettre à jour des groupes (génère automatiquement le slug). Le corps est un tableau ; `400` s'il ne l'est pas, ou lorsqu'un groupe n'a ni `name` ni `slug` |
| DELETE | `/:id` | JWT | Groups.Edit | Supprimer un groupe (supprime aussi les équipes enfants pour les groupes de ministère) |

## Membres de groupe

Chemin de base : `/membership/groupmembers`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Obtenir un membre de groupe par ID |
| GET | `/` | JWT | GroupMembers.View* | Lister les membres de groupe. Filtrer par `?groupId=`, `?groupIds=` ou `?personId=`. *Aussi permis si l'utilisateur fait partie du groupe ou demande son propre personId, et pour `?groupId=` de tout groupe non confidentiel lorsque l'utilisateur a Attendance.View ou Attendance.Edit (les membres de moins de 13 ans sont inclus pour eux) |
| GET | `/my` | JWT | — | Obtenir les appartenances aux groupes de l'utilisateur actuel |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Obtenir la liste de base des membres d'un groupe (`id`, `groupId`, `personId`, `displayName`). Pour un groupe confidentiel, l'appelant doit en faire partie ou avoir GroupMembers.View (401 sinon). Les membres connus pour avoir moins de 13 ans sont exclus, sauf si l'appelant a GroupMembers.View, Attendance.View ou Attendance.Edit, ou dirige le groupe |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Obtenir les responsables d'un groupe (public) |
| GET | `/public/:churchId/:groupId` | Public | — | Obtenir la liste publique d'un groupe (champs minimaux : `personId`, `displayName`, `leader`, photo). Seulement lorsque le groupe accepte via `publicRoster` et qu'il n'est ni archivé ni confidentiel ; alimente l'élément `staffGrid` du générateur de site web |
| POST | `/` | JWT | GroupMembers.Edit | Ajouter ou mettre à jour des membres de groupe |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Ajouter plusieurs personnes à un même groupe. Corps : `{ groupId, personIds }`. Les personnes déjà dans le groupe sont ignorées, et les autres y entrent comme non-responsables. Renvoie `{ success, addedIds, count, batchId }` (`addedIds` sont des ID de personnes) et envoie `group.member.added` pour chacune. 400 lorsque `groupId` ou `personIds` manque. Le `batchId` peut être annulé par l'intermédiaire de [Lots](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Retirer plusieurs personnes d'un même groupe. Corps : `{ groupId, personIds }`. Les identifiants qui ne sont pas dans le groupe sont ignorés. Renvoie `{ success, removedIds, count, batchId }` (`removedIds` sont des ID de personnes) et envoie `group.member.removed` pour chacune. 400 lorsque `groupId` ou `personIds` manque. Le `batchId` peut être annulé par l'intermédiaire de [Lots](#batches) |
| POST | `/self` | JWT | — | Rejoindre un groupe au nom de la personne connectée. Corps : `{ groupId }` (400 sans lui). Ne fonctionne que lorsque le `joinPolicy` du groupe est `open`, valeur par défaut. Renvoie 409 avec `{ redirect: "request" }` lorsque le groupe accepte les demandes d'adhésion (utilisez [Demandes d'adhésion à un groupe](#group-join-requests)), 403 lorsque le groupe est `closed`, est un ministère (marqué `ministry`, quel que soit son `joinPolicy`) ou est un groupe confidentiel qui n'accepte pas de demandes, 404 lorsqu'il est introuvable ou archivé, et 401 lorsque l'appelant n'a pas de fiche de personne. Un appelant qui en fait déjà partie reçoit l'appartenance existante. Envoie `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Retirer un membre de groupe |

## Demandes d'adhésion à un groupe {#group-join-requests}

Chemin de base : `/membership/groupjoinrequests`

Demandes pour rejoindre un groupe dont le `joinPolicy` est `request`. Le `status` d'une demande est `pending`, `approved`, `declined` ou `cancelled`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Les demandes de la personne connectée, les plus récentes en premier, chacune avec l'`id` et le `name` du groupe dans `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Demandes en attente pour un groupe, les plus anciennes en premier, chacune avec le nom, la photo et le courriel du demandeur dans `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Toutes les demandes en attente de l'église, les plus anciennes en premier, avec `person` et `group` |
| POST | `/` | JWT | — | Demander à rejoindre un groupe au nom de la personne connectée. Corps : `{ groupId, message }` (un seul objet ; `message` est facultatif et tronqué à 1 000 caractères). Renvoie 400 sans `groupId` ou lorsque le groupe n'accepte pas de demandes, 404 lorsque le groupe est introuvable ou archivé, et 409 lorsque l'appelant en est déjà membre. Une deuxième demande pendant qu'une demande est en attente renvoie la demande existante. Avertit les responsables du groupe et envoie `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Approuver une demande en attente : ajoute la personne au groupe comme non-responsable, marque la demande `approved`, avertit le demandeur et envoie `group.member.added`. 404 si introuvable, 400 si elle n'est plus en attente |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Refuser une demande en attente et avertir le demandeur. Corps : `{ declineReason }` (facultatif, tronqué à 500 caractères, et inclus dans la notification). 404 si introuvable, 400 si elle n'est plus en attente |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Annuler une demande. Une demande en attente est marquée `cancelled` plutôt que supprimée, et une demande déjà tranchée est laissée telle quelle. 404 si introuvable |

## Groupes associés {#associated-groups}

Chemin de base : `/membership/associatedGroups`

Lie un groupe à un autre enregistrement par `contentType` et `contentId`. Les types de plans de service s'en servent (`contentType` `planType`) pour déterminer quels groupes voient leurs plans ; voir `GET /membership/groups/:id/plans`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | Les groupes liés à un enregistrement, sous forme de lignes `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | Les enregistrements liés à un groupe. `contentType` est facultatif et limite le résultat à un seul type |
| POST | `/` | JWT | Plans.Edit | Créer ou mettre à jour des liens (lot). Chaque élément : `{ contentType, contentId, groupId, settings }`. Sur un lien `planType`, un `settings` valant `past` ou `future` limite les plans que voit le groupe |
| DELETE | `/:id` | JWT | Plans.Edit | Supprimer un lien |

## Foyers

Chemin de base : `/membership/households`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | Lister tous les foyers |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Obtenir un foyer par ID |
| POST | `/` | JWT | People.Edit | Créer ou mettre à jour des foyers |
| DELETE | `/:id` | JWT | People.Edit | Supprimer un foyer |

## Retrait du foyer {#household-pickup}

Chemin de base : `/membership/householdpickup`

Les personnes figurant sur la liste de retrait d'un foyer, chacune avec un `status` de `trusted` ou `notAuthorized`. L'enregistrement à l'arrivée lit cette liste afin qu'une borne puisse indiquer qui peut venir chercher l'enfant au départ.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Lister les personnes de retrait d'un foyer, triées par `status` puis par `name` |
| POST | `/` | JWT | People.Edit | Créer ou mettre à jour des personnes de retrait (lot). Chaque élément : `{ householdId, name, status, personId, relationship, photoUrl, notes }` ; `personId`, `relationship`, `photoUrl` et `notes` sont facultatifs |
| DELETE | `/:id` | JWT | People.Edit | Supprimer une personne de retrait |

## Listes

Chemin de base : `/membership/lists`

Listes de personnes enregistrées. Une liste conserve un arbre `rules`, `{ match, conditions, groups }`, que le serveur évalue pour trouver ses personnes : `match` vaut `all`, `any` ou `none`, et chaque condition nomme un `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` ou `list`). Voir [Champs personnalisés des personnes](../custom-fields.md#filtering-people-and-saved-lists) pour les conditions sur les champs personnalisés. Une liste dont le `scope` est `private` appartient à la personne qui l'a créée ; tous les autres reçoivent 404 pour celle-ci.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Lister les listes enregistrées, triées par catégorie puis par nom, chacune avec `createdByPersonName`. Les listes privées d'autres personnes sont exclues |
| GET | `/:id` | JWT | People.View | Obtenir une liste par ID. 404 si elle n'existe pas ou si c'est la liste privée d'une autre personne |
| GET | `/:id/people` | JWT | People.View | Évaluer les règles de la liste et renvoyer les personnes correspondantes. 400 si la liste n'a pas de `rules`. Une liste dont les règles filtrent sur les dons exige aussi Donations.View (401 sans elle) |
| POST | `/preview` | JWT | People.View | Évaluer des règles sans enregistrer de liste et renvoyer les personnes correspondantes. Corps : `{ rules, householdInclusion }` ; `rules` est obligatoire (400). Les règles qui filtrent sur les dons exigent aussi Donations.View (401 sans elle) |
| POST | `/` | JWT | People.Edit | Créer ou mettre à jour des listes (lot). Champs : `name`, `category`, `rules`, `conditions`, `scope` (`org` par défaut, ou `private`), `householdInclusion` (`none` par défaut, `children` ou `household`), `autoRefresh`, `notifyOnChange` et `actions`. Le créateur est défini à la création de la liste et ne change pas. Les règles qui filtrent sur les dons exigent aussi Donations.View (401 sans elle), et la mise à jour d'une liste que l'appelant ne peut pas voir renvoie 404 |
| DELETE | `/:id` | JWT | People.Edit | Supprimer une liste et ses membres enregistrés. 404 pour la liste privée d'une autre personne |

## Champs de personne {#person-fields}

Chemin de base : `/membership/personfields`

Les définitions des champs personnalisés des personnes d'une église. Voir [Champs personnalisés des personnes](../custom-fields.md) pour les types de champs, les formats de valeurs et la façon de filtrer les personnes selon ces champs.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Lister les champs personnalisés des personnes de l'église, classés par `sort` puis par `name`. Les champs dont la propre `permissions.view` n'est pas satisfaite par l'appelant sont exclus |
| POST | `/` | JWT | People.Edit | Créer ou mettre à jour des champs (lot). Chaque élément : `{ name, fieldType, choices, sort }`. Une mise à jour remplace toutes les propriétés, donc omettre `choices` l'efface. La modification d'un champ qu'un lot de personnalisation possède, ou d'un champ ayant ses propres autorisations, exige Settings.Edit (403 sinon) |
| DELETE | `/:id` | JWT | People.Edit | Supprimer un champ et toutes les valeurs qui y sont stockées. Un champ qu'un lot de personnalisation possède est plutôt archivé (valeurs conservées), et exige Settings.Edit |

Depuis novembre 2026, ces champs de personne sont stockés sous forme de [champs personnalisés](#custom-fields) dont `entityType` vaut `person` ; cette ressource et `/personfieldvalues` continuent donc de fonctionner à côté des nouveaux champs.

## Valeurs des champs de personne

Chemin de base : `/membership/personfieldvalues`

La valeur stockée pour chaque personne et chaque champ personnalisé, toujours sous forme de chaîne. Voir [Champs personnalisés des personnes](../custom-fields.md#field-values).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | Chaque valeur de champ personnalisé stockée pour une personne |
| GET | `/field/:fieldId` | JWT | People.View | La valeur d'un champ pour chaque personne qui en a une |
| POST | `/` | JWT | People.Edit | Définir ou effacer des valeurs (lot). Chaque élément : `{ personId, fieldId, value }`. Les valeurs sont associées par personne et par champ : une valeur existante est remplacée, et une `value` vide la supprime. Renvoie chaque valeur désormais stockée pour chacune des personnes nommées dans la requête |

## Personnalisations

Chemin de base : `/membership/customizations`

Les lots de personnalisation d'une église : des manifestes JSON qui déclarent des champs personnalisés et les placent sur les écrans de B1 Admin. Voir [Personnalisations](../../../b1-admin/settings/customizations.md) pour le format du manifeste.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | Les lots activés de l'église, dans l'ordre, pour l'affichage. Envoie un ETag faible, de sorte qu'un ensemble inchangé revient avec un 304 |
| GET | `/` | JWT | Settings.Edit | Chaque lot avec sa dernière version, son état d'activation et son ordre |
| GET | `/:packId/history` | JWT | Settings.Edit | Chaque version enregistrée d'un lot |
| POST | `/validate` | JWT | Settings.Edit | Vérifier un manifeste sans l'enregistrer. Corps : `{ manifest }` (un objet) ou `{ manifestJson }` (une chaîne), plus un `packId` facultatif. Renvoie `{ valid, errors, warnings, impact }`, où `impact` résume ce que la publication modifierait par rapport à la dernière version du lot |
| POST | `/publish` | JWT | Settings.Edit | Valider et enregistrer une nouvelle version. Corps comme pour `/validate`, plus `name` et `sort` facultatifs. 400 avec les erreurs si le manifeste est invalide. La publication crée ou met à jour les champs du lot et archive les champs qu'il ne déclare plus (les valeurs sont conservées). Renvoie `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Définir l'ordre des lots. Corps : `{ packIds }`. Les lots les plus tardifs l'emportent lorsque deux lots définissent la même chose |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Activer ou désactiver un lot. Corps : `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Enregistrer une version antérieure comme la plus récente du lot |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Déclencher l'action webhook d'un lot pour un enregistrement. Corps : `{ webhookKey, entityType, entityId, packId? }`. Envoie un événement `customization.action` au [webhook](#webhooks) actif de l'église portant cette clé. 403 lorsqu'aucun lot activé n'a l'action sur les écrans de cet objet, 404 lorsqu'aucun webhook correspondant n'est configuré |
| DELETE | `/:packId` | JWT | Settings.Edit | Supprimer un lot et son historique. Les champs définis seulement par ce lot sont archivés ; leurs valeurs sont conservées |

## Champs personnalisés {#custom-fields}

Chemin de base : `/membership/customfields`

Définitions de champs personnalisés sur n'importe quel type d'objet (`person`, `group`, `fund`, `donation`, `campaign` et les autres listés dans [Personnalisations](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). L'accès suit les autorisations de consultation et de modification propres à l'objet, et les `config.permissions` d'un champ peuvent le restreindre davantage.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Les champs de l'église, pour un type d'objet ou pour chaque type que l'appelant peut consulter. Les champs archivés sont exclus, sauf si `includeArchived=true`. 400 pour un `entityType` inconnu |
| POST | `/` | JWT | Object edit | Créer ou mettre à jour un champ ou un tableau de champs. Un élément sans `id` correspond à un champ existant par `entityType` et par clé. Les champs qu'un lot possède, ainsi que les `config.permissions` ou `config.memberApp` d'un champ, exigent Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Archiver un champ (valeurs conservées). `purge=true` (Settings.Edit) supprime le champ et toutes les valeurs |

## Valeurs des champs personnalisés

Chemin de base : `/membership/customfieldvalues`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | Les valeurs propres à la personne connectée pour les champs de personne marqués `memberApp` : `{ fields, values }`. Chaque champ comporte `key`, `label`, `type`, `mode` (`view` ou `edit`) et ses paramètres de saisie ; `values` associe une clé de champ à son texte enregistré. 401 lorsque la connexion n'est liée à aucune personne |
| POST | `/self` | JWT | People.EditSelf | Définir les valeurs propres à la personne connectée. Corps : `[{ fieldKey, value }]`, pour les champs marqués `edit` uniquement. Chaque élément est vérifié avant toute écriture (400 au premier problème). 403 lorsque l'église a un groupe d'approbation du répertoire ; envoyez plutôt une tâche `directoryUpdate` avec des lignes `custom.<key>`. Renvoie la même structure que `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Chaque valeur que l'appelant peut voir pour un enregistrement |
| POST | `/query` | JWT | Object view | Valeurs de nombreux enregistrements à la fois. Corps : `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Définir ou effacer des valeurs (un élément ou un tableau). Chaque élément est vérifié par rapport à l'autorisation de modification de l'objet et du champ avant qu'une écriture ne soit faite |

## Rôles

Chemin de base : `/membership/roles`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | Obtenir un rôle par ID |
| GET | `/church/:churchId` | JWT | Roles.View | Obtenir tous les rôles d'une église. Chaque rôle comprend `memberCount`, le nombre d'utilisateurs distincts qui en font partie |
| POST | `/` | JWT | Roles.Edit | Créer ou mettre à jour des rôles |
| DELETE | `/:id` | JWT | Roles.Edit | Supprimer un rôle (supprime aussi ses autorisations et ses membres) |

## Membres de rôle

Chemin de base : `/membership/rolemembers`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Obtenir les membres d'un rôle. Ajoutez `?include=users` pour inclure les détails des utilisateurs |
| POST | `/` | JWT | Roles.Edit | Ajouter des membres à un rôle (crée l'utilisateur si le courriel n'existe pas) |
| DELETE | `/:id` | JWT | Roles.View | Retirer un membre de rôle |
| DELETE | `/self/:churchId/:userId` | JWT | — | Se retirer d'une église |

## Autorisations de rôle

Chemin de base : `/membership/rolepermissions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Obtenir les autorisations d'un rôle (utilisez `null` comme ID pour le rôle « Tout le monde ») |
| POST | `/` | JWT | Roles.Edit | Créer ou mettre à jour des autorisations de rôle. `400` pour une autorisation `Lessons` (modification du catalogue Lessons.church) sauf si l'appelant est administrateur du serveur ; l'autorisation `Schedules` propre à une église est permise |
| DELETE | `/:id` | JWT | Roles.Edit | Supprimer une autorisation de rôle |

## Autorisations

Chemin de base : `/membership/permissions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Obtenir la liste complète des autorisations disponibles |

Chaque entrée comporte `apiName`, `section` (type de contenu), `action`, ainsi que les libellés `displaySection` et `displayAction` affichés par l'éditeur de rôles de B1Admin. Ajouts récents : `MembershipApi` / `People` / `View Names` (**Voir les noms des personnes uniquement**, sous Personnes et groupes) et `GivingApi` / `Donations` / `Enter` (**Saisir les dons**, sous Dons ; voir [Lots de dons](./giving.md#donation-batches)).

## Formulaires

Chemin de base : `/membership/forms`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lister tous les formulaires (l'administrateur voit tout ; les éditeurs voient ceux qui leur sont assignés et les formulaires non réservés aux membres) |
| GET | `/:id` | JWT | Form access | Obtenir un formulaire par ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Lister les formulaires archivés |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Formulaires autonomes liés au groupe (`forms.groupId`), à l'exclusion des archivés, triés par nom. Renvoie `id`, `name`, `description` et `open` (dans la fenêtre de disponibilité). Les membres n'obtiennent que les formulaires ouverts ; les responsables et les administrateurs de formulaires obtiennent aussi les fermés. Alimente la section des formulaires liés de la page du groupe |
| GET | `/standalone/:id?churchId=` | JWT | — | Obtenir un formulaire autonome (les formulaires restreints exigent une authentification) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Créer ou mettre à jour des formulaires. Les formulaires autonomes acceptent un `photoUrl` facultatif (photo d'en-tête affichée au-dessus du formulaire) et un `groupId` facultatif (groupe lié) |
| POST | `/duplicate/:id` | JWT | Form access | Copier un formulaire et ses questions, puis renvoyer le nouveau formulaire. La copie prend le nom de l'original auquel on ajoute ` (Copy)`, n'est pas archivée, et la condition `showIf` de chaque question copiée pointe vers la question copiée dont elle dépend |
| DELETE | `/:id` | JWT | Form access | Supprimer un formulaire |

## Soumissions de formulaires

Chemin de base : `/membership/formsubmissions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lister les soumissions. Filtrer par `?personId=` ou `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Portée personnelle : jusqu'à 50 soumissions de formulaires autonomes (pas de formulaires de personnes) que le membre connecté a soumises ou qui sont liées à sa personne (`contentType` `person`, `contentId` = son ID de personne, par exemple après un changement de personne effectué par un administrateur), les plus récentes en premier, chacune avec `form.name`. `include` joint les questions de chaque formulaire et les réponses de la soumission. Renvoie `401` si l'utilisateur n'est pas lié à une personne. Alimente la section **Mes formulaires** de la page Moi de B1 |
| GET | `/group/:groupId` | JWT | Leader of the group | Réponses destinées aux responsables du groupe : une entrée par formulaire lié et par événement de groupe avec un formulaire d'inscription, chacune avec `form`, `event` (`id`, `title`, `start` ; entrées d'événement seulement), `questions` et `submissions` (avec `answers` et `personName`, `null` si anonyme) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Obtenir une soumission par ID. Ajoutez `?include=form,questions,answers`. Les responsables du groupe lié au formulaire, et les responsables du groupe auquel appartient une inscription à un événement, peuvent aussi la lire |
| GET | `/formId/:formId` | JWT | Form access (view) | Obtenir toutes les soumissions d'un formulaire (inclut le formulaire, les questions, les réponses et `personName` : la personne concernée par la soumission ou son auteur, null lorsqu'elle est inconnue). Les responsables du groupe lié au formulaire ont l'accès en consultation |
| POST | `/` | JWT | — | Soumettre des réponses de formulaire (gère les formulaires restreints et non restreints, envoie des notifications par courriel). Lorsque le formulaire a `autoCreatePerson`, trouve ou crée une personne Visiteur par courriel et lie la soumission ; lorsque le formulaire a aussi un `groupId`, ajoute cette personne au groupe ; lorsque `followUpSubject` ou `followUpBody` sont définis, envoie un courriel de suivi à partir d'un modèle à la personne qui a soumis. Sauf si l'appelant peut gérer le formulaire, `submittedBy` est toujours réglé sur la personne du membre connecté (ou laissé vide pour les soumissions anonymes) |
| POST | `/:id/person` | JWT | Form access | Lier une soumission à une personne, ou la délier. Corps : `{ personId }`. Avec un ID de personne (400 si cette personne n'est pas dans l'église), le `contentType` de la soumission devient `person` et son `contentId` devient l'ID de la personne. Avec `null`, la soumission revient à `contentType` `form` avec l'ID du formulaire comme `contentId`, et `submittedBy` est effacé. Dans les deux cas, l'appelant est enregistré comme `revisedBy`. Renvoie la soumission mise à jour ; 404 si elle n'existe pas |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Supprimer une soumission et ses réponses |

## Questions

Chemin de base : `/membership/questions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | Lister les questions d'un formulaire. Exige `?formId=` |
| GET | `/:id` | JWT | Form access | Obtenir une question par ID |
| GET | `/unrestricted?formId=` | JWT | — | Obtenir les questions d'un formulaire non restreint |
| GET | `/sort/:id/up` | JWT | — | Monter une question dans l'ordre de tri |
| GET | `/sort/:id/down` | JWT | — | Descendre une question dans l'ordre de tri |
| POST | `/` | JWT | Form access | Créer ou mettre à jour des questions (attribue automatiquement l'ordre de tri) |
| DELETE | `/:id?formId=` | JWT | Form access | Supprimer une question |

Le champ facultatif `showIf` d'une question (`{ questionId, value }`, ou `null`) la rend conditionnelle : le formulaire ne l'affiche que lorsque la question `questionId` a reçu une réponse ou, si `value` est défini, lorsqu'elle a reçu cette valeur (pour un déclencheur de type case à cocher, lorsque `value` figure parmi les choix cochés). Le moteur de rendu des formulaires de `@churchapps/apphelper` (`QuestionVisibility`) masque les questions non satisfaites, les ignore dans les vérifications des réponses obligatoires et des paiements, et retire leurs réponses de la soumission. Une condition qui pointe vers une question supprimée est ignorée.

## Réponses

Chemin de base : `/membership/answers`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lister les réponses. Filtrer par `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Créer ou mettre à jour des réponses |

## Autorisations des membres

Chemin de base : `/membership/memberpermissions`

Contrôle l'accès de chaque membre à des formulaires précis.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | Obtenir une autorisation de membre par ID |
| GET | `/member/:id` | JWT | Form access | Obtenir toutes les autorisations de formulaires d'un membre |
| GET | `/form/:id` | JWT | Form access | Obtenir toutes les autorisations de membres d'un formulaire |
| GET | `/form/:id/my` | JWT | Form access | Obtenir l'autorisation de l'utilisateur actuel pour un formulaire |
| POST | `/` | JWT | Form access | Créer ou mettre à jour des autorisations de membres |
| DELETE | `/:id?formId=` | JWT | Form access | Supprimer une autorisation de membre |
| DELETE | `/member/:id?formId=` | JWT | Form access | Supprimer toutes les autorisations d'un membre sur un formulaire |

## Paramètres

Chemin de base : `/membership/settings`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Obtenir tous les paramètres de l'église |
| GET | `/public/:churchId` | Public | — | Obtenir les paramètres publics d'une église |
| GET | `/public/:churchId/app-theme` | Public | — | Le thème de l'application de l'église : la valeur de son paramètre public `appTheme`, lue comme JSON. Renvoie `{}` lorsque le paramètre est absent, non public ou n'est pas du JSON valide |
| GET | `/public/:churchId/checkin-theme` | Public | — | Le thème d'enregistrement à l'arrivée de l'église : la valeur de son paramètre public `checkinTheme`, lue comme JSON. Renvoie `{}` lorsque le paramètre est absent, non public ou n'est pas du JSON valide |
| POST | `/` | JWT | Settings.Edit | Enregistrer les paramètres (prend en charge le téléversement d'images en base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer un paramètre par ID |

## Domaines

Chemin de base : `/membership/domains`

Les routes `authorize`, `hostmap`, `caddy` et `caddy/init` existent pour le mandataire des domaines personnalisés et pour les personnes qui l'exploitent, et non pour les applications clientes. Voir [Mandataire Caddy pour domaines personnalisés](../../deployment/caddy-proxy.md) pour savoir comment le mandataire les utilise.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les domaines |
| GET | `/:id` | JWT | — | Obtenir un domaine par ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Trouver un domaine par nom. Renvoie `{}` lorsque le domaine n'est pas enregistré, et aussi lorsqu'il appartient à une autre église, sauf si l'appelant a Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | Recherche publique d'un domaine par nom |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Vérification oui ou non qu'un domaine appartient à une église : `{ owned: true }` lorsque le domaine est enregistré pour `churchId`, sinon `{ owned: false }`. Ne renvoie jamais l'église propriétaire |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Lancer une vérification de santé sur les domaines non vérifiés. Exige un en-tête `x-internal-key` correspondant à la clé d'API interne du serveur, ou un JWT avec Server.Admin (401 sinon) |
| GET | `/authorize?domain=` | Public | — | Appelé par le mandataire Caddy pour savoir si un nom d'hôte est un domaine personnalisé enregistré. Renvoie 200 `{ authorized: true }` lorsque l'hôte (ou, pour un hôte `www.`, son domaine nu) figure dans la table des domaines, et 404 sinon. Caddy ne lit que le code d'état |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Appelé par la tâche de synchronisation du mandataire, qui n'a pas de JWT. Renvoie `text/plain` : une ligne triée et dédoublonnée par domaine enregistré, indiquant le domaine et l'hôte qui le sert. Exige un en-tête `x-internal-key` correspondant à la clé d'API interne du serveur, ou un JWT avec Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Pour les exploitants. Reconstruit la liste des routes du mandataire à partir des domaines enregistrés, la transmet à l'API d'administration de Caddy lorsque le serveur en a une configurée, et renvoie la configuration générée en JSON. Exige un en-tête `x-internal-key` correspondant ou un JWT avec Server.Admin (401 sinon) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Pour les exploitants. Écrit la configuration de base de Caddy (stockage des certificats, politique TLS, serveur mandataire HTTPS et serveur de redirection HTTP) par l'intermédiaire de son API d'administration, et renvoie `{ success, results }`, avec `error` et `step` ajoutés en cas d'échec. Ne fait rien lorsque le serveur n'a pas d'API d'administration Caddy configurée. Même garde que `/caddy` |
| POST | `/` | JWT | Settings.Edit | Créer ou mettre à jour des domaines (déclenche la mise à jour de Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer un domaine |

## Sites

Chemin de base : `/membership/sites`

Sites web supplémentaires d'une église, chacun avec son propre sous-domaine. Un domaine pointe vers un site par son `siteId`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister les sites de l'église, triés par nom |
| POST | `/` | JWT | Settings.Edit | Créer ou mettre à jour des sites (lot). Chaque élément exige un `name` et un `subDomain` composé uniquement de lettres minuscules et de chiffres (il est mis en minuscules et épuré d'abord). Les sous-domaines des églises et des sites partagent un même espace de noms : un sous-domaine déjà utilisé par une église ou par un autre site est refusé. Si un élément échoue, rien n'est enregistré et la réponse est 400 avec un tableau `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer un site avec le contenu web qui lui appartient (pages, blocs, liens et styles globaux), et effacer `siteId` des domaines qui le pointaient |

## Église de l'utilisateur

Chemin de base : `/membership/userchurch`

Gère l'association entre les utilisateurs et les églises.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | Obtenir l'enregistrement utilisateur-église par ID utilisateur |
| GET | `/personid/:personId` | JWT | — | Obtenir le courriel de l'utilisateur lié à une personne |
| GET | `/logins` | JWT | People.View | Chaque connexion liée à une personne de l'église, du compte le plus ancien au plus récent : `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Charger toutes les églises d'un utilisateur |
| POST | `/` | JWT | — | Créer une association utilisateur-église |
| PATCH | `/:userId` | JWT | — | Mettre à jour l'heure du dernier accès et consigner l'accès |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Supprimer un enregistrement utilisateur-église |

## Préférences de visibilité

Chemin de base : `/membership/visibilityPreferences`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Obtenir les préférences de visibilité de l'utilisateur actuel |
| POST | `/` | JWT | — | Enregistrer les préférences de visibilité (visibilité de l'adresse, du téléphone et du courriel) |

## Requête

Chemin de base : `/membership/query`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | Recherche de membres en langage naturel à l'aide de l'IA. Corps : `{ text, subDomain, siteUrl }` |

## Palette

Chemin de base : `/membership/palette`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | L'index de recherche derrière la palette de commandes de B1Admin : `{ items }`, où chaque élément est `{ n, a, t, u }` (nom, alias facultatifs, type et chemin cible). `t` vaut `do` (une action), `jump` (une page), `person`, `group`, `plan` ou `fund`. Seul ce que l'appelant peut ouvrir est inclus : les personnes exigent People.View, les plans exigent Plans.Edit ou l'appartenance à un groupe de ministère, les fonds exigent Donations.ViewSummary, et les entrées d'action et de page suivent les autres autorisations de l'appelant. Les groupes sont toujours inclus |

## Erreurs côté client

Chemin de base : `/membership/clientErrors`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | Consigner une erreur côté client |

## Webhooks {#webhooks}

Chemin de base : `/membership/webhooks`

Gérer les abonnements webhook sortants d'une église et consulter leurs envois. Voir [Webhooks](../webhooks.md) pour le catalogue des événements, le format des charges utiles, les signatures, les types de connecteurs et les règles de nouvelle tentative.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Lister les webhooks de l'église, les plus récents en premier. Le `secret` de signature est exclu |
| GET | `/events` | JWT | Settings.Edit | Les noms d'événements valides, sous la forme `{ groups, all }` : `groups` associe chaque entité à ses événements, et `all` est la liste à plat |
| GET | `/:id` | JWT | Settings.Edit | Obtenir un webhook, sans son `secret`. 404 s'il est introuvable |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Les 50 envois les plus récents du webhook, les plus récents en premier |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Un envoi, avec la charge utile transmise et la réponse reçue. 404 s'il est introuvable |
| POST | `/` | JWT | Settings.Edit | Créer (sans `id`) ou mettre à jour (avec `id`) un webhook. Le corps est un objet unique, et non un tableau : `{ name, url, events, active, connectorType, connectorConfig }`. `events` exige au moins un nom d'événement valide, et `url` doit être une adresse `https` publique (400 sinon). `connectorType` vaut `standard` (par défaut), `slack`, `discord` ou `mailchimp`. Le `secret` de signature n'apparaît dans la réponse qu'à la création du webhook, et jamais pour un webhook `mailchimp`. 404 lorsque la mise à jour vise un webhook inexistant |
| POST | `/:id/test` | JWT | Settings.Edit | Envoyer maintenant un événement d'exemple et renvoyer l'envoi avec son `responseStatus` et son `responseBody`. Corps : `{ event }` (facultatif ; s'il ne fait pas partie des événements du webhook, le premier événement abonné est utilisé). Un webhook `mailchimp` voit plutôt vérifier ses identifiants enregistrés. 404 s'il est introuvable |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Remplacer le secret de signature et renvoyer `{ id, secret }`. C'est la seule fois où la nouvelle valeur est renvoyée. 404 s'il est introuvable |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Mettre en file un nouvel envoi avec le même événement et la même charge utile qu'un envoi précédent, et le renvoyer. 404 s'il est introuvable |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer un webhook |

## Journaux d'audit

Chemin de base : `/membership/auditlogs`

Le journal d'audit enregistre qui a modifié quoi. Chaque entrée contient `userId`, `category`, `action`, `entityType`, `entityId`, `details` (une chaîne JSON), `ipAddress`, `module`, `batchId` et `created`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Rechercher dans le journal d'audit de l'église, les plus récentes en premier. Chaque filtre est facultatif. Renvoie `{ logs, count, limit, offset }`, où `count` est le nombre total d'entrées correspondantes. `limit` vaut 100 par défaut et est plafonné à 1 000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Entrées pour un ID, les plus récentes en premier : celles dont `entityType` vaut `person` et dont `entityId` est cet ID, ainsi que celles dont `userId` est cet ID. `limit` vaut 100 par défaut et est plafonné à 1 000 |

## Lots {#batches}

Chemin de base : `/membership/batches`

Un lot regroupe une série de modifications afin qu'elles puissent être examinées et annulées ensemble. Ouvrez-en un avec `POST /`, envoyez son identifiant dans un en-tête `X-Batch-Id` à chaque enregistrement ou suppression, puis fermez-le. Tant que cet en-tête est présent, l'API enregistre une image avant et après de chaque enregistrement touché par la requête. Seules les routes qui peuvent être annulées acceptent l'en-tête (les autres renvoient 400 `Route is not batch-capable`), et un lot inconnu, fermé ou appartenant à une autre église renvoie 403. Les routes groupées pour les personnes et les membres de groupe ouvrent et ferment leur propre lot, et renvoient son `batchId`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Lister les lots de l'église, les plus récents en premier (jusqu'à 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }` : le lot et les entrées du journal d'audit enregistrées sous celui-ci, les plus anciennes en premier. 404 s'il est introuvable |
| POST | `/` | JWT | — | Ouvrir un lot appartenant à l'appelant. Corps : `{ label, source }` (les deux sont facultatifs). Renvoie le lot avec son `id` et un `status` de `open` |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Fermer un lot ouvert et enregistrer le nombre d'entrées qu'il a consignées. 400 si le lot n'est pas ouvert, 404 s'il est introuvable |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Annuler un lot terminé. Chaque enregistrement revient à son état antérieur au lot, et un enregistrement modifié depuis est ignoré. Renvoie `{ restored, skippedConflicts, failed, status }`, où `status` vaut `undone` ou `partial`. 400 si le lot n'est pas terminé ou a été créé il y a plus de 30 jours, 404 s'il est introuvable |

## RGPD

Chemin de base : `/membership/gdpr`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Tout ce qui est stocké au sujet d'une personne, dans tous les modules, sous la forme d'un seul objet JSON : la personne et son foyer, les groupes et les demandes d'adhésion, les préférences de visibilité, les valeurs des champs personnalisés, les autorisations de formulaires et les soumissions (avec réponses), les dons et les enregistrements de paiement, les visites, les appareils, les notifications, les notes, les affectations de service, les dates d'indisponibilité et les tâches, les inscriptions, les RSVP et réservations aux événements, et les documents. Les messages privés sont exclus. Les notes confidentielles ne sont incluses que si l'appelant a aussi People.ViewConfidentialNotes ; `confidentialNotesIncluded` indique si elles le sont |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Effacer les données personnelles d'une personne. La fiche reste mais est renommée (prénom `Anonymized`, nom de famille `User`), perd ses coordonnées et ses champs personnels, et est marquée supprimée et désabonnée. Les appartenances aux groupes, moyens de paiement et abonnements, appareils, notifications, messages privés, affectations de service, dates d'indisponibilité, inscriptions, documents et la photo sont supprimés. Les dons et visites sont conservés sans la personne, et le texte des messages publiés par la personne est effacé. Le compte de connexion de la personne est retiré de cette église, et supprimé lorsqu'aucune autre église ne l'utilise. Renvoie 400 lorsque la personne est le seul administrateur de domaine de l'église. Envoie `person.destroyed`. Cette opération est irréversible |

## Santé du serveur {#server-health}

Chemin de base : `/membership/serverHealth`

Diagnostics réservés à la personne qui exploite le serveur, utilisés par la page d'administration du serveur. Chaque route exige l'autorisation Server.Admin, que n'accordent ni un rôle d'église ni une portée de clé d'API.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | Liste de contrôle de la configuration : `{ environment, groups }`, où chaque groupe présente ses éléments sous la forme `{ key, label, configured, detail }`. Indique si chaque paramètre est présent (secrets, courriel, stockage, clés de tiers, URL des modules, connexions à la base de données) et ne renvoie jamais la valeur d'un secret. `detail` ne contient que des noms non secrets, comme l'environnement, le système de courriel et le magasin de fichiers |
| GET | `/jobs` | JWT | Server.Admin | État des tâches planifiées : `{ latest, recentFailures }`, la dernière exécution de chaque tâche et les 25 exécutions en échec les plus récentes |
| GET | `/today` | JWT | Server.Admin | Problèmes qui requièrent une intervention maintenant : `{ jobs: { problems, recorded, githubUnknown } }`. `problems` liste les tâches planifiées qui se sont arrêtées ou qui échouent sans cesse, sous la forme `{ job, runsOn, lastSuccess? }` (`runsOn` vaut `AWS` ou `GitHub`), `recorded` vaut `false` lorsqu'aucune tâche n'a encore été exécutée, et `githubUnknown` vaut `true` lorsque GitHub n'a pas pu être interrogé |
| GET | `/migrations` | JWT | Server.Admin | Conservée pour les clients existants. Renvoie `{ environment, storage: "sqlite", modules: [] }`. L'API met à niveau ses propres fichiers de base de données ; il n'y a donc rien à lister ni à exécuter |

## Pages connexes

- [Authentification et autorisations](./authentication.md) — Flux de connexion, JWT, OAuth, modèle d'autorisations
- [Points de terminaison Attendance](./attendance.md) — Suivi des services et des visites
- [Structure des modules](../module-structure.md) — Modèles d'organisation du code
