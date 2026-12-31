---
title: "Authentification et autorisations"
description: "Référence de l’API ChurchApps pour la connexion JWT, les codes de connexion, le SSO, la double authentification, les flux OAuth 2.0, les clés d’API et le modèle de permissions pour les développeurs."
---

# Authentification et autorisations

<div class="article-intro">

L'API ChurchApps utilise une authentification fondée sur JWT. Les utilisateurs se connectent pour recevoir un jeton qui encode leur identité, leur appartenance à une église et leurs autorisations. Cette page décrit les flux de connexion (mot de passe, code envoyé par courriel, authentification unique, double authentification), le modèle d'autorisations, OAuth, le relais de fournisseurs utilisé par les applications de téléviseur, et la gestion des clés d'API.

</div>

## Flux de connexion

### Connexion standard

```
POST /membership/users/login
```

**Auth :** Publique

Accepte l'un de trois types d'identifiants :

| Champ | Description |
|-------|-------------|
| `email` + `password` | Connexion standard par courriel et mot de passe |
| `jwt` | Réauthentification avec un JWT existant |
| `authGuid` | GUID d'authentification à usage unique, obtenu par `verifyCode`, par le lien d'une invitation par courriel, ou par `register` lorsque le serveur n'a pas de courriel configuré |

**Réponse :**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

Il n'y a pas de champ `token` au niveau supérieur. Chaque entrée de `userChurches` contient un `jwt` limité à cette église ; envoyez-le sous la forme `Authorization: Bearer <jwt>` dans les requêtes suivantes. `user.jwt` n'identifie que l'utilisateur (sans église ni autorisations), et chaque entrée de `apis` a son propre `jwt`, avec les mêmes revendications que le jeton de l'église plus `apiName`. Tous expirent après 2 jours ; `user.jwt` peut toutefois être renvoyé à ce point de terminaison sous la forme `jwt` pendant 30 jours après cette échéance pour obtenir une nouvelle réponse.

Une entrée peut aussi comporter `actFor`, les enfants que la personne peut représenter, sous la forme `[{ id, name }]`. Utilisez-le uniquement pour décider de ce qu'il faut afficher : l'API vérifie elle-même chaque requête (voir [Agir pour un enfant](./doing.md#acting-for-a-child)).

Si les données d'une église ne peuvent pas être lues pendant la connexion, cette église est exclue de `userChurches` et son identifiant figure dans `unavailableChurchIds`. Ce champ et `incompleteChurchRoleLookup` (`true` lorsque certaines recherches de rôles ont échoué) n'apparaissent que lorsqu'il y a un problème.

L'exemple est abrégé. Chaque `church` contient aussi `archivedDate`, ses champs d'adresse et un tableau `settings` contenant les paramètres de son logo ; chaque groupe a aussi `tags` ; chaque autorisation a aussi `contentId` ; et `apis` peut inclure une entrée `ReportingApi` avec une liste `permissions` vide. Une connexion échouée répond `401` avec `{ "errors": ["Login failed"] }`, et un trop grand nombre de tentatives échouées répond `429`.

### Connexion à deux facteurs {#two-factor-sign-in}

Les utilisateurs peuvent activer la connexion à deux facteurs par application d'authentification (TOTP). Pour ces utilisateurs, une connexion par `email` + `password`, par `authGuid` ou par SSO ne renvoie pas de jeton. Elle répond plutôt par un défi :

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

Le jeton de défi est valide 5 minutes. Renvoyez-le au même point de terminaison avec le code :

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` peut être le code actuel à 6 chiffres de l'application d'authentification ou l'un des dix codes de secours à usage unique de l'utilisateur. Un mauvais code renvoie `Invalid code`, et les échecs répétés sont limités en débit par compte. Une reconnexion par `jwt` n'est jamais soumise au défi, de sorte que les sessions existantes continuent de se renouveler. La réponse de connexion n'indique pas si la connexion à deux facteurs est activée ; un utilisateur connecté le lit dans `GET /status`, décrit ci-dessous.

Les points de terminaison ci-dessous gèrent la connexion à deux facteurs. Les quatre premiers agissent sur le compte de l'utilisateur connecté ; la réinitialisation est réservée aux administrateurs du serveur.

Chemin de base : `/membership/users/mfa`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | L'état de l'utilisateur lui-même : `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Lance (ou relance) la configuration ; renvoie `{ secret, otpauthUrl }` pour le code QR. Rien n'est imposé tant que `/enable` n'a pas réussi. 400 si la connexion à deux facteurs est déjà activée |
| POST | `/enable` | JWT | — | Corps : `{ code }`, le code actuel de l'application d'authentification pour le secret obtenu depuis `/setup`. L'active et renvoie `{ backupCodes }` une seule fois. 400 pour un mauvais code (`Invalid code`) ou lorsqu'aucune configuration n'est en attente (`Start setup again`) ; 429 après 10 mauvais codes en 15 minutes |
| POST | `/disable` | JWT | — | Corps : `{ code }` (code de l'application ou code de secours). La désactive et renvoie `{ enabled: false }`. 400 `Invalid code` ; 429 après 10 mauvais codes en 15 minutes, budget partagé avec le défi de connexion |
| POST | `/reset/:userId` | JWT | Server.Admin | Désactive la connexion à deux facteurs d'un autre utilisateur en supprimant son enregistrement à deux facteurs. Aucun code de cet utilisateur n'est requis. Renvoie `{ enabled: false }` |

Les secrets sont stockés chiffrés et les codes de secours sont stockés sous forme de condensés. L'activation, la désactivation et la réinitialisation sont consignées dans le journal d'audit.

### Codes de connexion par courriel

Un utilisateur peut aussi se connecter avec un code à 6 chiffres envoyé à son adresse courriel, au lieu d'un mot de passe. Un code est valide 10 minutes et ne fonctionne qu'une fois. Le serveur doit avoir un envoi de courriels configuré.

Chemin de base : `/membership/users`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | Envoie un code de connexion par courriel. Corps : `{ email }`. Répond toujours `{ emailed: true }`, de sorte que la réponse ne révèle pas si l'adresse a un compte. Un nouveau code remplace tout code de connexion ou de réinitialisation de mot de passe émis plus tôt. 400 pour une adresse invalide ou lorsque le serveur n'a pas de courriel configuré ; 429 après 10 demandes pour une même adresse en 15 minutes (budget partagé avec `/forgot`) |
| POST | `/loginWithCode` | Public | — | Connexion avec le code. Corps : `{ email, code, appName? }`. Renvoie la même réponse que `POST /login`, ou le défi `{ mfaRequired, mfaToken }` lorsque l'utilisateur a la connexion à deux facteurs activée. Un code erroné, expiré ou déjà utilisé renvoie 400 `Invalid or expired code`. Chaque code permet 5 tentatives, puis il est rejeté ; 429 après 10 échecs pour une même adresse en 15 minutes (budget partagé avec `/verifyCode`) |

Un plafond par adresse IP de 50 tentatives comptées en 15 minutes, partagé avec les autres points de terminaison de connexion, s'applique aussi.

### Authentification unique (SSO)

La connexion avec Google et Microsoft se fait par un flux de redirection dans le navigateur. Un fournisseur n'est proposé que lorsque le serveur a un identifiant client et un secret configurés pour lui.

Chemin de base : `/membership/users/sso`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | Liste les fournisseurs configurés, par exemple `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Démarre la connexion : définit un cookie `sso_state` valide 10 minutes et redirige (302) vers le sélecteur de compte du fournisseur. `returnUrl` est l'adresse où le navigateur arrive ensuite. Elle doit être une URL `https` sur `b1.church` ou l'un de ses sous-domaines, une URL située exactement sur `https://admin.freeplay.church` ou `https://lessons.church` (FreePlay Admin et Lessons.church ; les sous-domaines de ces adresses ne sont pas acceptés), ou une origine ou un hôte que le serveur liste dans `SSO_ALLOWED_ORIGINS` ; `localhost` n'est accepté que sur les serveurs de développement. 400 pour un fournisseur inconnu ou non configuré, ou pour un `returnUrl` non autorisé |
| GET | `/callback/:provider?code=&state=` | Public | — | Point de retour du navigateur vers le fournisseur ; les clients ne l'appellent pas directement. Vérifie le `state` signé (valide 10 minutes) par rapport au cookie, vérifie le jeton d'identité du fournisseur et exige une adresse courriel que le fournisseur a vérifiée, puis trouve l'utilisateur avec cette adresse ou en crée un. Redirige (302) vers `returnUrl` avec le résultat dans le fragment de l'URL : `#jwt=` (un jeton utilisateur valide 10 minutes ; envoyez-le à `/membership/users/login` sous la forme `jwt`), `#mfaToken=` (le défi de double authentification, lorsque l'utilisateur l'a activée) ou `#loginError=` (un message). 400 lorsque `state` est invalide ou expiré |

### Contenu du jeton

Un `jwt` d'église encode :
- `id` — ID de l'utilisateur (avec `email`, `firstName` et `lastName`)
- `churchId` — L'église à laquelle le jeton est limité
- `personId` — Fiche de personne pour cette église
- `permissions` — Les autorisations de l'utilisateur dans cette église, sous forme d'une seule liste
- `groupIds`, `leaderGroupIds` et `membershipStatus` — Les groupes de la personne, les groupes qu'elle dirige et son statut de membre

### Sélection de l'église

Les utilisateurs peuvent appartenir à plusieurs églises. La réponse de connexion contient une entrée `userChurches` par église, chacune avec ses autorisations et son propre `jwt`. Pour changer d'église, le client envoie le `jwt` de l'entrée de cette église ; il ne génère pas lui-même de jetons.

Un utilisateur qui appartient à de nombreuses églises obtient une connexion plus rapide si le client demande une église à la fois. Ajoutez ces champs facultatifs au corps de `POST /membership/users/login` ou `POST /membership/users/loginWithCode` :

| Champ | Description |
|-------|-------------|
| `churchMode` | `"selected"` charge les autorisations et les jetons uniquement pour `churchId` |
| `churchId` | L'église à laquelle se connecter. Omettez-le pour obtenir seulement la liste, par exemple pour un sélecteur d'église |

Les autres églises de l'utilisateur sont renvoyées avec `deferred: true`, avec seulement les champs `id`, `name` et `subDomain` de l'église, une liste `apis` vide et aucun `jwt`. Vérifiez toujours `deferred` avant d'utiliser une entrée. Lorsque l'utilisateur choisit l'une de ces églises, renvoyez `user.jwt` sous la forme `jwt` avec `churchMode: "selected"` et le `churchId` de cette église. Demander une église à laquelle l'utilisateur n'appartient pas ne l'y ajoute jamais.

Sans `churchMode`, chaque église est chargée comme auparavant.

## Inscription des utilisateurs

### Inscrire un nouvel utilisateur

```
POST /membership/users/register
```

**Auth :** Publique

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Crée un utilisateur avec un mot de passe temporaire aléatoire et envoie par courriel un code de vérification à 6 chiffres valable 15 minutes. Le client transmet ce code à `POST /membership/users/verifyCode` pour obtenir un `authGuid`, puis définit un mot de passe avec `setPasswordGuid` (voir [Gestion des mots de passe](#password-management)). La réponse contient le nouvel utilisateur et `mailConfigured`. Lorsque le serveur n'a pas de courriel configuré, aucun code n'est envoyé : la réponse contient `mailConfigured: false` et un `authGuid`, valable 15 minutes, à utiliser directement. Une adresse qui possède déjà un compte renvoie 400 `user already exists`. L'inscription n'accorde jamais l'accès d'administrateur du serveur ; sur un serveur auto-hébergé, le propriétaire [l'accorde depuis l'hôte](../../deployment/docker.md#grant-server-admin-access).

Un champ facultatif de piégeage de robots est accepté : `fillMs`, la durée d'ouverture du formulaire, en millisecondes. Si `fillMs` est un nombre inférieur à 2000, aucun compte n'est créé, mais le point de terminaison renvoie tout de même un `200` d'apparence normale afin que les robots ne puissent pas savoir qu'ils ont été rejetés. Les clients qui omettent ce champ s'inscrivent normalement. Il n'y a pas de champ pot de miel ; une valeur `website` est ignorée.

L'inscription est limitée à 20 demandes par adresse IP et par heure. Les demandes suivantes renvoient `429`.

### Inscrire une nouvelle église

```
POST /membership/churches/add
```

**Auth :** JWT

Après avoir inscrit un utilisateur, appelez ce point de terminaison pour créer une église et y associer l'utilisateur.

### Vérifier si une adresse courriel possède un compte

Les formulaires de connexion et d'inscription peuvent demander si une adresse appartient déjà à un utilisateur avant de choisir l'étape à afficher.

Chemin de base : `/membership/users`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | Corps : `{ email }`. Renvoie `{ exists, peopleMatches }` : `exists` indique si un compte utilisateur possède cette adresse, et `peopleMatches` est toujours un tableau vide. 400 pour une adresse invalide ; 429 après 60 appels depuis une même IP en 10 minutes |

## Gestion des mots de passe {#password-management}

| Méthode | Chemin | Auth | Description |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | Envoie un courriel de réinitialisation du mot de passe. Corps : `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Vérifie le code à 6 chiffres d'un courriel de réinitialisation de mot de passe ou d'inscription (valide 15 minutes). Corps : `{ "email": "...", "code": "..." }`. Renvoie `{ "authGuid": "..." }`, valide 15 minutes, à transmettre à `setPasswordGuid`. Les codes de connexion ne sont pas acceptés ici. 400 `invalid code` ou `code expired` ; 429 `too many attempts` à la sixième tentative sur un même code, qui est alors rejeté ; 429 après 10 mauvais codes pour une même adresse en 15 minutes (budget partagé avec `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Définit un nouveau mot de passe à l'aide d'un GUID d'authentification. Le GUID provient de `verifyCode` (après un code de réinitialisation ou d'inscription), de la réponse de `register` lorsque le serveur n'a pas de courriel configuré, ou du lien d'un courriel d'invitation. Corps : `{ "authGuid": "...", "newPassword": "..." }` ; `newPassword` doit comporter au moins 6 caractères (400 sinon). Renvoie `{ "success": true, "email": "..." }` et efface le GUID, ou `{ "success": false }` (toujours un 200) lorsque le GUID est inconnu ou expiré |
| POST | `/membership/users/updatePassword` | JWT | Modifie le mot de passe de l'utilisateur actuel. Corps : `{ "currentPassword": "...", "newPassword": "..." }`. Les deux champs sont obligatoires, et `newPassword` doit comporter au moins 6 caractères (400 sinon). Un `currentPassword` erroné renvoie 401 `Incorrect password` |

## Modèle d'autorisations

Les autorisations sont organisées par module et attribuées aux utilisateurs par l'intermédiaire de rôles. Chaque autorisation a un **type de contenu** et une **action**.

### Référence des autorisations

| Section affichée | Type de contenu | Action | Description |
|----------------|--------------|--------|-------------|
| **Présences** | Attendance | Checkin | Pointer les membres aux services |
| | Attendance | Edit | Modifier les registres de présence |
| | Services | Edit | Gérer les services et les horaires de service |
| | Attendance | View | Consulter les registres de présence |
| | Attendance | View Summary | Consulter les résumés et rapports de présence |
| **Dons** | Donations | Edit | Créer et modifier les registres de dons |
| | Donations | Enter | Ajouter ou modifier des dons dans des lots encore ouverts ; les paiements par passerelle restent réservés à Edit |
| | Settings | Edit | Modifier les paramètres de dons et de paiement |
| | Donations | View Summary | Consulter les rapports sommaires des dons |
| | Donations | View | Consulter les registres de dons individuels |
| **Personnes et groupes** | Forms | Admin | Administration complète des formulaires |
| | Forms | Edit | Modifier les définitions de formulaires |
| | Plans | Edit | Modifier les plans de service |
| | Group Members | Edit | Ajouter ou retirer des membres de groupe |
| | Groups | Edit | Créer et modifier des groupes |
| | Households | Edit | Modifier les affectations de foyers |
| | People | Edit | Modifier n'importe quelle fiche de personne |
| | People | Edit Self | Modifier uniquement sa propre fiche |
| | Roles | Edit | Gérer les rôles et les affectations d'utilisateurs |
| | Group Members | View | Consulter les listes de membres des groupes |
| | People | View Members | Consulter les membres seulement (pas les visiteurs) |
| | People | View Names | Consulter les noms seulement ; les recherches de personnes renvoient la fiche de base |
| | People | View | Consulter toutes les personnes |
| | People | View Confidential Notes | Consulter les notes confidentielles d'une personne |
| | Roles | View | Consulter les rôles et les affectations |
| | Settings | Edit | Modifier les paramètres de l'église |
| **Contenu** | Content | Edit | Modifier les pages, sections et éléments |
| | Settings | Edit | Modifier les paramètres de contenu |
| | StreamingServices | Edit | Gérer la configuration des services de diffusion |
| | Chat | Host | Animer et modérer les sessions de clavardage |
| | Registrations | View | Consulter les inscriptions aux événements et leurs paiements |
| | Registrations | Edit | Gérer les inscriptions aux événements : types, sélections, coupons, paiements et remboursements |
| | Calendars | Admin | Résoudre les conflits de calendrier et les approbations ; accepté à la place de Content Edit sur les points de terminaison d'événements |
| **Messagerie** | Texting | Send | Envoyer des messages texte SMS |
| | Messaging | Admin | Administration de la messagerie : journaux de livraison, ainsi que les appareils et notifications d'autres personnes |
| **Tâches** | Tasks | View | Consulter les flux de travail et les cartes |
| | Tasks | Edit | Modifier toutes les cartes et tâches |
| | Tasks | Admin | Gérer les flux de travail et les automatisations |
| **Leçons** | Schedules | Edit | Modifier les horaires de leçons (API Lessons) |
| | Content | Edit | Modifier le contenu (API Lessons) |

### Vérification des autorisations

Chaque gestionnaire vérifie ses propres autorisations. `actionWrapper` transmet au gestionnaire l'appelant sous la forme `au`, et le gestionnaire appelle `au.checkAccess()` avec l'autorisation dont il a besoin :

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Exiger une autorisation précise
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...enregistrer les campus, limités à au.churchId
  });
}
```

Il n'existe pas de couche CRUD générique : chaque gestionnaire appelle `checkAccess` pour l'autorisation dont il a besoin, et les tableaux de points de terminaison affichent cette autorisation dans la colonne Autorisation (`—` lorsqu'une route n'exige aucune autorisation particulière). `checkAccess` ne renvoie `true` que lorsque le jeton de l'appelant porte ce type de contenu et cette action ; un échec de vérification répond normalement `401` avec un corps JSON vide.

### Administrateur du serveur {#server-admin}

L'autorisation `Server.Admin` donne un accès complet à toutes les églises. Elle découle de l'appartenance au rôle d'administrateur du serveur. Sur un serveur auto-hébergé, le propriétaire [l'accorde depuis l'hôte](../../deployment/docker.md#grant-server-admin-access).

## Outils d'administration du serveur pour les utilisateurs

Points de terminaison d'assistance permettant d'inspecter un compte utilisateur et de se connecter en tant que cet utilisateur. Les deux répondent 401 sauf si l'appelant a `Server.Admin`. La recherche d'utilisateurs (`GET /membership/users/search`) est décrite sous [Membership : Utilisateurs](./membership.md#users), et la réinitialisation de la double authentification sous [Connexion à deux facteurs](#two-factor-sign-in).

Chemin de base : `/membership/users`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Résumé du compte de n'importe quel utilisateur : `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Chaque église est `{ id, name, subDomain, viaMembership, viaRoles }`, où les deux indicateurs précisent si l'utilisateur y est lié par un enregistrement d'appartenance à l'église, par un rôle, ou les deux. 404 si l'utilisateur n'existe pas |
| GET | `/:id/impersonate` | JWT | Server.Admin | Renvoie `{ jwt }`, un jeton utilisateur pour l'utilisateur cible. Il est valide 2 heures et ne peut pas être renouvelé une fois expiré. Envoyez-le à `/login` sous la forme `jwt` pour obtenir la réponse de connexion de cet utilisateur. Chaque appel est consigné dans le journal d'audit avec l'ID de l'administrateur et son adresse IP. 404 si l'utilisateur n'existe pas |

## OAuth 2.0

L'API prend en charge OAuth 2.0 pour les intégrations tierces. Deux types d'octroi sont disponibles.

### Flux du code d'autorisation

1. **Autoriser :** `POST /membership/oauth/authorize` (JWT requis)
   - Corps : `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, `S256` seulement) sont obligatoires pour les clients publics sans secret
   - Renvoie : `{ "code": "...", "state": "..." }`

2. **Échanger le code contre un jeton :** `POST /membership/oauth/token` (Publique)
   - Corps : `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Envoyez `code_verifier` lorsque l'étape d'autorisation a utilisé un `code_challenge` ; les clients publics omettent `client_secret`. Les corps en JSON ou encodés en formulaire sont acceptés
   - Renvoie : `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Renouveler le jeton :** `POST /membership/oauth/token` (Publique)
   - Corps : `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Les jetons d'accès expirent après **7 jours** par défaut (`expires_in` vaut `604800` secondes). Une API auto-hébergée peut modifier cette durée avec la variable d'environnement `OAUTH_ACCESS_TOKEN_SECONDS`. Les jetons de rafraîchissement expirent après **90 jours**. Voir [Applications connectées](../connected-apps.md#refresh-token) pour savoir comment les jetons de rafraîchissement tournent.

### Flux du code d'appareil (RFC 8628)

Pour les appareils sans navigateur (applications de téléviseur, bornes) :

1. **Demander un code d'appareil :** `POST /membership/oauth/device/authorize` (Publique)
   - Corps : `{ "client_id": "...", "scope": "..." }`
   - Renvoie : `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` est composé de 6 lettres et chiffres, sans trait d'union. `verification_uri` est l'adresse de B1Admin du serveur suivie de `/device`, et `verification_uri_complete` est la même adresse avec le code déjà saisi

2. **L'utilisateur saisit le code** à l'URI de vérification et approuve ou refuse

3. **Interroger pour obtenir le jeton :** `POST /membership/oauth/token` (Publique)
   - Corps : `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Renvoie `authorization_pending` jusqu'à l'approbation, puis renvoie le jeton d'accès

### Points de terminaison d'autorisation et de jeton

Les points de terminaison qu'utilisent les deux flux ci-dessus. Les erreurs sont renvoyées avec le statut 400 et un corps au format OAuth, comme `{ "error": "invalid_grant" }`.

Chemin de base : `/membership/oauth`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | Émet un code d'autorisation pour l'utilisateur connecté et l'église présente dans son JWT. Corps : `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` doit correspondre exactement à une adresse enregistrée pour le client, `response_type` doit valoir `code`, et un client sans secret doit envoyer un `code_challenge` `S256`. Renvoie `{ code, state }` ; le code ne fonctionne qu'une fois et expire après 10 minutes. 400 avec `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` ou `access_denied` (l'appelant n'a pas d'enregistrement d'appartenance à cette église) |
| POST | `/token` | Public | — | Échange un octroi contre des jetons. Le corps (JSON ou encodé en formulaire) contient `client_id` et un `grant_type` valant `authorization_code` (avec `code`, plus `code_verifier` lorsque le code a été émis avec un défi), `refresh_token` (avec `refresh_token`), ou `urn:ietf:params:oauth:grant-type:device_code` (avec `device_code`). Un client qui a un secret doit aussi envoyer `client_secret`, sauf pour l'octroi par appareil. Renvoie `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, ainsi que `plan_type_id` lorsqu'un type de plan a été choisi à l'approbation de l'appareil. 400 avec `invalid_client`, `invalid_request`, `invalid_grant` ou `unsupported_grant_type` ; pour l'octroi par appareil, `authorization_pending` signifie de continuer à interroger, et `expired_token` ou `access_denied` mettent fin au flux |
| POST | `/device/authorize` | Public | — | Démarre le flux d'appareil. Corps : `{ client_id, scope? }` ; `scope` vaut par défaut `content offline_access`. Renvoie `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }` : un `user_code` de 6 caractères, un `expires_in` de 900 secondes et un `interval` d'interrogation de 5 secondes. 400 `invalid_request` sans `client_id` ; 400 `invalid_client` pour un client inconnu ou auto-enregistré |

### Gestion des clients OAuth

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Lister tous les clients OAuth |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Obtenir un client par ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Obtenir un client par identifiant client (secret masqué) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Créer ou mettre à jour un client |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Supprimer un client |
| POST | `/membership/oauth/register` | Public | — | Enregistrement dynamique de client (RFC 7591) pour les clients publics comme les connecteurs MCP. Voir [Applications connectées](../connected-apps.md#dynamic-client-registration) |

### Points de terminaison d'approbation des appareils

| Méthode | Chemin | Auth | Description |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Obtenir les informations du code d'appareil en attente pour l'interface d'approbation |
| POST | `/membership/oauth/device/approve` | JWT | Approuver une autorisation d'appareil. Corps : `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Refuser une autorisation d'appareil. Corps : `{ "user_code": "..." }` |

### Applications connectées

Les applications qu'un utilisateur a autorisées, telles qu'elles figurent dans B1Admin sous **Paramètres → Développeur → Applications connectées**. Voir [Applications connectées et OAuth](../connected-apps.md#connected-apps-user-facing) pour les concepts.

Chemin de base : `/membership/oauth`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Liste les connexions actives de l'appelant dans l'église actuelle : `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Les jetons expirés sont exclus, de même que les jetons remplacés conservés uniquement pendant la période de grâce de rafraîchissement |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Révoque l'une des connexions de l'appelant par l'ID de son jeton. Supprime le jeton stocké et les jetons remplacés encore dans la période de grâce, de sorte que son jeton de rafraîchissement ne peut plus être utilisé. 404 si l'ID est inconnu ; 403 si le jeton n'appartient pas à l'appelant dans l'église actuelle |

## Relais de fournisseurs

Une application de téléviseur ne peut pas recevoir une redirection OAuth ; l'API relaie donc la connexion aux fournisseurs de contenu externes (disques en nuage, bibliothèques de programmes d'études) en son nom. L'appareil crée une session de relais, envoie l'utilisateur à la page de connexion du fournisseur avec le `redirectUri` de la session comme URI de redirection et le code de session comme `state`, puis interroge jusqu'à ce que le fournisseur ait rappelé l'API. Aucune de ces routes ne prend une connexion B1 : le code de session, le vérificateur PKCE ou le jeton propre au fournisseur sert d'identifiant. Une session dure 15 minutes.

Chemin de base : `/membership/oauth/relay`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | Crée une session de relais. Corps : `{ provider, codeChallenge? }` : `provider` est l'ID du fournisseur de contenu, et `codeChallenge` est un défi PKCE S256, nécessaire si l'appareil appellera `/exchange`. Renvoie `{ sessionCode, redirectUri, expiresIn, interval }` : un code de 8 caractères, l'URL de rappel à donner au fournisseur, 900 secondes, et un intervalle d'interrogation de 5 secondes. 400 `invalid_request` si `provider` manque ou si le défi est mal formé |
| GET | `/sessions/:sessionCode` | Public | — | Interroge une session. Renvoie `{ status, expiresIn }` tant qu'elle est en attente. Une fois que le fournisseur a rappelé l'API, renvoie `{ status: "completed", authCode }` une seule fois et supprime la session ; l'appareil échange ensuite le code avec le fournisseur lui-même. 404 si le code est inconnu ou expiré |
| GET | `/callback?code=&state=` | Public | — | Cible de redirection vers laquelle le fournisseur envoie le navigateur de l'utilisateur, avec `state` égal au code de session. Enregistre le code d'autorisation dans la session en attente et affiche une page HTML de confirmation. Une erreur `error` du fournisseur, un paramètre manquant, ou une session expirée ou déjà terminée affiche plutôt une page d'erreur HTML |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Interroge et échange en un seul appel, pour les fournisseurs dont le serveur détient le secret client (`onedrive`, `googledrive`). Corps : `{ codeVerifier }`, qui doit correspondre au `codeChallenge` avec lequel la session a été créée. Renvoie `{ status, expiresIn }` tant qu'elle est en attente. Une fois que le fournisseur a rappelé l'API, supprime la session, échange le code avec le fournisseur et renvoie `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 pour une session inconnue ou expirée ; 400 `unsupported_provider`, `invalid_request` (vérificateur mal formé, ou session créée sans défi) ou `invalid_grant` (le vérificateur ne correspond pas, ou le fournisseur a refusé le code) ; 500 si le secret du fournisseur n'est pas configuré |
| POST | `/refresh` | Public | — | Renouvelle les jetons du fournisseur pour `onedrive` ou `googledrive`. Corps : `{ provider, refreshToken }`. Renvoie `{ access_token, refresh_token, token_type, expires_in, scope, created_at }` ; lorsque le fournisseur n'émet pas de nouveau jeton de rafraîchissement, celui qui a été envoyé est renvoyé. 400 `unsupported_provider`, `invalid_request` ou `invalid_grant` ; 500 si le secret du fournisseur n'est pas configuré |
| POST | `/gocurriculum/catalog` | Public | — | Charge le catalogue privé d'un groupe Go Curriculum. Corps : `{ groupId, accessToken }`, où `accessToken` est le jeton Go Curriculum de l'utilisateur ; il est vérifié auprès du fournisseur avant que quoi que ce soit ne soit renvoyé. 400 `invalid_request` si l'un des champs manque ; 404 `not_found` pour une connexion invalide ou un groupe inconnu ; 429 `too_many_requests` après 300 appels depuis une même IP en une heure |

## Clés d'API

Points de terminaison de gestion des clés d'API d'une église (jetons porteurs `cak_`). Voir [Clés d'API](../api-keys.md) pour le format des clés, le catalogue des portées et la façon d'utiliser une clé.

Chemin de base : `/membership/apiKeys`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Liste les clés de l'église, de la plus récente à la plus ancienne. Les clés des bornes d'enregistrement sont exclues. Le condensé stocké n'est jamais renvoyé ; chaque entrée contient `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` et `createdAt`, ainsi que les `churchId`, `personId` et `userId` auxquels la clé est liée |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }` : tous les noms de portée qu'une clé peut recevoir |
| POST | `/` | JWT | Settings.Edit | Crée une clé liée à l'utilisateur, à la personne et à l'église de l'appelant. Corps : `{ name, scopes, expiresAt? }` (un seul objet, pas un tableau). `scopes` est un tableau ou une chaîne séparée par des espaces ou des virgules ; laisser la liste vide donne à la clé toutes les autorisations de l'appelant. La réponse est l'enregistrement de la clé plus `key`, la valeur brute `cak_<prefix>.<secret>`, renvoyée une seule fois. `400` pour un nom de portée inconnu ; `403` lorsque l'identifiant qui fait la requête est lui-même limité et que la nouvelle clé aurait plus d'accès que lui |
| GET | `/stations` | JWT | Settings.Edit | Les bornes d'enregistrement de l'église : `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Enregistrer une borne d'enregistrement, ou renommer ou modifier une borne existante en envoyant son `id`. Corps : `{ id?, name, mode }`. La réponse d'une nouvelle borne inclut `key` (`b1s_<prefix>.<secret>`), renvoyée une seule fois. `400` pour un nom manquant ou trop long (60 caractères) ou un mode inconnu ; `403` lorsque l'identifiant de l'appelant est limité par des portées |
| GET | `/station` | Station key | — | La borne à laquelle appartient la clé : `{ id, name, mode, churchId }`. `403` pour tout autre identifiant |
| DELETE | `/:id` | JWT | Settings.Edit | Supprime une clé de l'église. Renvoie `{}`, que l'ID corresponde ou non à une clé |

### Routes qui exigent une vraie connexion {#session-only-routes}

Certaines routes de compte n'acceptent qu'un jeton issu d'une connexion B1 normale. Une clé API ou un jeton d'accès OAuth reçoit `403` avec `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, quelles que soient ses portées. Il s'agit de : modifier votre nom d'affichage, votre courriel ou votre mot de passe ; supprimer un compte ou se faire passer pour un compte ; configurer, désactiver ou réinitialiser la vérification en deux étapes ; choisir une église ou se faire passer pour une église ; et approuver une application OAuth ou un appareil. Un jeton OAuth ne peut pas non plus être échangé contre un jeton de connexion.

## Points de terminaison publics et authentifiés

Les fonctions d'enveloppe de l'API déterminent les exigences d'authentification :

- **`actionWrapper`** (et sa variante `actionWrapperAuth`) — Pour les routes qui attendent un JWT. L'objet utilisateur authentifié (`au`) est disponible avec `churchId`, `id` et les vérifications d'autorisations.
- **`actionWrapperAnon`** — Aucune authentification requise. Utilisé pour la connexion, l'inscription, les consultations de contenu public et les récepteurs de webhooks.

Dans les tableaux de points de terminaison de cette documentation, ceux-ci sont indiqués respectivement comme **JWT** et **Publique** dans la colonne Auth.

## Pages connexes

- [Clés d'API](../api-keys.md) — Format des clés, portées et utilisation d'une clé
- [Applications connectées et OAuth](../connected-apps.md) — Clients OAuth, flux d'octroi, jetons de rafraîchissement et révocation d'accès
- [Serveur MCP](../mcp.md) — Découverte OAuth et connexion pour les clients MCP
- [Structure des modules](../module-structure.md) — Comment les contrôleurs, les référentiels et les modèles sont organisés
- [Configuration locale](../local-setup.md) — Exécuter l'API localement pour le développement
