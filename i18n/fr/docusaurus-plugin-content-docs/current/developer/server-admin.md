---
title: "Administration du serveur"
description: "Réservé à Server.Admin : réinitialiser la double authentification, usurper un compte, modérer Commons et valider l'e-mail d'une église dans B1 Admin."
---

# Administration du serveur

<div class="article-intro">

Les fonctions d'administration du serveur de ChurchApps ne sont accessibles qu'aux utilisateurs disposant de l'autorisation **Server.Admin**. Ces outils servent aux opérations de la plateforme, au soutien et au dépannage pour toutes les églises du système.

</div>

:::warning Accès restreint
Les fonctions décrites sur cette page exigent l'autorisation **Server.Admin** et ne sont pas accessibles aux administrateurs d'église ordinaires. Elles sont destinées uniquement aux opérateurs de la plateforme et au personnel de soutien.
:::

## Accéder à l'administration du serveur

Les utilisateurs disposant de l'autorisation Server.Admin peuvent accéder au panneau d'administration du serveur depuis B1 Admin :

1. Connectez-vous à [admin.b1.church](https://admin.b1.church)
2. Ouvrez le [menu de navigation rapide](../b1-admin/introduction.md#getting-around-with-the-jump-menu), développez **Paramètres**, puis cliquez sur **Administration du serveur**. (Vous pouvez aussi aller directement à `admin.b1.church/admin`.)
3. Le panneau d'administration du serveur liste ses sections à gauche, en trois groupes : **Répertoire** (Églises, Utilisateurs, Se faire passer pour un utilisateur), **Opérations** (Aujourd'hui, Tâches en arrière-plan, Commons, Tableau de bord) et **Système** (Recherches de traduction, Santé du serveur, Migrations de base de données)

## Aujourd'hui {#today}

La section **Aujourd'hui** indique ce qui nécessite une intervention humaine maintenant. Pour l'instant, une seule de ses six cases est utilisée : **Tâches planifiées**. Les autres indiquent **Pas encore surveillé**.

**Tâches planifiées** affiche **Toutes exécutées à temps**, ou le nombre de tâches nécessitant une attention. Les tâches arrêtées ou qui échouent sans cesse sont listées sous les cases, chacune avec son lieu d'exécution (**AWS** ou **GitHub**) et sa dernière réussite. Si la vérification elle-même échoue, la case indique **Impossible de vérifier** ou **Impossible de vérifier GitHub**, afin qu'un échec de vérification ne ressemble jamais à une bonne nouvelle. La page se rafraîchit toutes les 5 minutes.

Les tâches GitHub ne sont vérifiées que sur le serveur de production de ChurchApps, qui envoie aussi un courriel au support une seule fois lorsque l'une d'elles cesse de réussir. Les données proviennent de [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Réinitialiser la connexion à deux facteurs

Si un utilisateur a activé la [connexion à deux facteurs](../b1-admin/profile/managing-profile.md#two-factor-sign-in) et a perdu à la fois son téléphone et ses codes de secours, un administrateur du serveur peut la désactiver :

1. Ouvrez la section **Utilisateurs** du panneau d'administration du serveur et recherchez l'utilisateur.
2. Les utilisateurs dotés de la connexion à deux facteurs affichent un badge **Deux facteurs activé**. Cliquez sur **Réinitialiser 2FA** à côté.
3. Confirmez l'invite. Ne le faites qu'après avoir confirmé l'identité de la personne avec qui vous communiquez.

L'utilisateur peut alors se connecter avec son seul mot de passe et configurer à nouveau la connexion à deux facteurs depuis son profil. Les réinitialisations sont consignées dans le journal d'audit sous `mfa_reset`. Le point de terminaison est `POST /membership/users/mfa/reset/:userId` et exige Server.Admin.

## Se faire passer pour un utilisateur

La fonction de substitution permet aux administrateurs du serveur de se connecter sous l'identité d'un autre utilisateur à des fins de soutien et de dépannage. C'est utile pour enquêter sur les problèmes signalés par les utilisateurs ou pour aider les églises à configurer leurs systèmes.

### Comment se faire passer pour un utilisateur

1. Ouvrez la section **Se faire passer pour un utilisateur** du panneau d'administration du serveur
2. Saisissez le nom ou l'adresse courriel de l'utilisateur dans le champ de recherche
3. Cliquez sur **Rechercher** ou appuyez sur Entrée
4. Dans les résultats de recherche, cliquez sur l'utilisateur à substituer
5. Confirmez la substitution dans la boîte de dialogue qui s'affiche
6. Vous serez connecté sous ce compte et redirigé vers son espace

### Remarques importantes

- La substitution crée une nouvelle session avec les autorisations et l'accès aux églises de l'utilisateur ciblé
- Votre session d'administrateur d'origine prend fin lorsque vous vous faites passer pour un autre utilisateur
- Toutes les actions effectuées pendant la substitution sont consignées dans la piste d'audit
- Pour revenir à votre compte d'administrateur, déconnectez-vous puis reconnectez-vous avec vos identifiants
- N'utilisez la substitution que lorsque c'est nécessaire à des fins de soutien, et informez toujours les utilisateurs lorsque vous accédez à leur compte pour le soutien

### Point de terminaison de l'API

La fonction de substitution repose sur le point de terminaison `/users/:userId/impersonate` de l'API Membership. Voir [Points de terminaison Membership](/docs/developer/api/endpoints/membership#users) pour les détails techniques.

### Considérations de sécurité

- La substitution exige l'autorisation Server.Admin — cette autorisation doit être accordée avec parcimonie et seulement à des opérateurs de plateforme de confiance
- Tous les événements de substitution sont consignés avec l'identifiant de l'administrateur et celui de l'utilisateur ciblé
- Les églises ne sont pas avisées lorsqu'une substitution a lieu ; établissez donc des règles claires sur le moment et la façon d'utiliser cette fonction
- Envisagez de consigner les événements de substitution dans votre système de tickets de soutien pour en garder la trace

## Modération de Commons

Commons est la file de modération partagée pour le contenu soumis par les utilisateurs, à travers les produits : les chants de WorshipCommons, les leçons de Lessons.church, les modèles FreeShow et les modèles du générateur de site web de B1 passent tous par la même file, au lieu d'outils de révision distincts pour chaque produit.

### Accéder à Commons

1. Choisissez **Commons** dans la liste de gauche du panneau d'administration du serveur.
2. Vous verrez trois sous-onglets : **File**, **Signalements** et **Ressources**.

Un rôle limité de **éditeur musical** peut aussi voir l'onglet File, mais ne peut pas approuver les soumissions qui modifient les droits ou la licence d'un chant.

### File

La file liste toutes les soumissions en attente de tous les produits, filtrables par produit et par type de ressource. Chaque ligne indique s'il s'agit d'une nouvelle ressource, d'une modification par son auteur initial ou d'une modification par un tiers, ainsi que les antécédents d'approbation de la personne qui a soumis et le temps d'attente de la soumission (signalé une fois qu'elle dépasse 72 heures).

Cliquez sur **Examiner** pour ouvrir un tiroir avec les différences champ par champ, les aperçus de fichiers et un aperçu intégré en lecture seule de l'élément. Utilisez les raccourcis clavier **a** / **r** pour approuver ou rejeter, et **j** / **k** pour passer à la soumission suivante ou précédente sans quitter le tiroir. Pour rejeter, il faut choisir un motif (par exemple qualité, doublon, licence, ccli, ia ou hors sujet) et ajouter une note.

### Signalements

L'onglet Signalements gère les signalements de droits d'auteur et de politique ou de qualité déposés contre des ressources déjà publiées, répartis entre les files séparées Droits d'auteur et Politique et autres, plus un historique des signalements réglés. Prenez en charge un signalement pour commencer à le traiter, puis réglez-le avec une résolution (maintenu, rejeté ou doublon) et une action (aucune, dépublier ou retirer).

### Ressources

L'onglet Ressources est un répertoire consultable des contenus publiés, avec des actions pour **Mettre en vedette** une ressource (la met en valeur sur la page d'accueil du produit), **Dépublier**/**Republier** ou **Retirer** (avec un motif de droits d'auteur ou de politique).

Pour les chants en particulier, c'est aussi ici qu'un chant devient **prêt pour le dimanche**, le badge que les églises voient dans la recherche de chants de B1 Admin : un réviseur ouvre la ressource et marque chaque tonalité publiée comme **Écouté** une fois qu'il l'a écoutée en entier et qu'il a confirmé que la partition, les accords et les diapositives sont tous présents. Un chant ne devient prêt pour le dimanche que lorsque chaque tonalité est cochée.

:::info
La modération de Commons est réservée au personnel — les églises individuelles ne voient jamais cette file. Le seul endroit où le B1 Admin d'une église touche aux données de Commons est la section « WorshipCommons — gratuit » de la [recherche de chants](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), qui n'affiche que les chants publiés.
:::

### Auteurs {#writers}

L'onglet **Writers** relie le compte ChurchApps d'un auteur-compositeur à sa page d'auteur sur WorshipCommons. Recherchez l'auteur, puis cliquez sur **Link account** et choisissez le compte, ou sur **Unlink** pour supprimer le lien. Le compte lié peut modifier la biographie, les liens et les liens d'aide de la page de l'auteur. Utilisez cette fonction pour les coauteurs : une personne qui n'a pas encore de fiche d'auteur peut être liée à partir de son nom complet tel qu'il figure au crédit.

Voir la page [Architecture de Commons pour le contenu](/docs/developer/architecture/commons) pour le modèle de données sous-jacent et le cycle de vie des soumissions.

## Approbation des courriels de groupe

Les églises ne peuvent pas envoyer de courriels rédigés par l'église (courriels de groupe, suivis de formulaires, courriels de flux de travail et invitations de comptes) tant qu'un administrateur du serveur ne les a pas approuvées. Cela empêche les églises inscrites par des robots d'utiliser l'adresse d'envoi partagée de ChurchApps pour le pourriel.

1. Choisissez **Églises** dans la liste de gauche du panneau d'administration du serveur.
2. Chaque église affiche une pastille **Courriel de groupe** : **Approuvée** (verte) ou **Non approuvée** (contour seulement).
3. Cliquez sur la pastille et confirmez pour approuver l'église, ou pour révoquer une approbation.

Le personnel des églises demande l'approbation avec le bouton **Demander un examen** de la boîte de dialogue Envoyer un courriel de B1 Admin. La demande est envoyée par courriel à l'adresse de soutien et indique le nom de l'église, son identifiant, sa date d'inscription, son emplacement et la personne qui a fait la demande. Une église peut envoyer une seule demande par semaine. Voir [Limites des courriels rédigés par l'église](/docs/developer/architecture/notifications#church-authored-email-limits) pour l'allocation quotidienne et la suspension automatique en cas de rebonds et de plaintes.

## Tableau de bord {#scorecard}

La section **Tableau de bord** a remplacé Tendances d'utilisation. Elle comporte une ligne pour chacun des 12 derniers mois complets :

- **Connectés** -- églises dont quelqu'un s'est connecté à B1 Admin, B1, Lessons.church ou FreePlay, avec un nombre pour chaque produit. Les téléviseurs FreePlay comptent aussi.
- **FreeShow** -- une estimation, car FreeShow n'a pas de connexion : les ordinateurs qui l'ont ouvert ce mois-là, selon Google Analytics, divisés par 3.
- **Églises actives** -- églises connectées plus l'estimation FreeShow.
- **Pays** -- où se trouvent les églises connectées.
- **Nouvelles qui sont restées** -- parmi les églises inscrites ce mois-là, celles qui se sont connectées au moins 5 jours sur leurs 90 premiers jours. Cette colonne reste vide tant que toutes n'ont pas écoulé leurs 90 jours.
- **Coût par église** et **Équivalent par église** -- ce que coûte chaque église active, à côté de ce qu'une église moyenne paierait pour des outils similaires.

Pointez sur un nombre souligné pour voir comment il a été calculé. **Ce que signifient les chiffres**, sous le tableau, explique chaque colonne. Les colonnes qui dépendent de FreeShow restent vides tant que Google Analytics n'est pas connecté sur le serveur.

## Rapport sur les nouvelles églises {#new-churches-report}

Pour voir combien de nouvelles églises continuent d'utiliser B1, ouvrez `/admin/report/newChurches` dans B1 Admin. Il n'existe pas d'élément de menu pour ce rapport. Choisissez une **Start Date** et une **Application** ; pour chaque mois, le rapport indique :

- le nombre d'églises inscrites
- le nombre d'églises revenues un autre jour
- le nombre d'églises connectées 5 jours ou plus
- le nombre d'églises connectées pendant un mois ultérieur

Le dernier mois paraît toujours faible, car ces églises ont eu peu de temps pour revenir.

## Migrations de base de données {#database-migrations}

L'onglet **Migrations de base de données** n'a plus rien à gérer. L'API stocke ses données dans des fichiers SQLite et les met elle-même à niveau (voir [Modifications du schéma](/docs/developer/api/database#schema-changes)). L'onglet n'affiche que la note « Les bases SQLite sont mises à niveau automatiquement lorsque le serveur les ouvre. Aucune migration manuelle n'est requise. »

`GET /membership/serverHealth/migrations` répond toujours, avec `storage: "sqlite"` et une liste `modules` vide. Les routes qui exécutaient, détectaient ou enregistraient des migrations ont été supprimées.

## Déléguer l'accès administrateur du serveur aux applications connectées {#oauth-delegation}

Les applications connectées via OAuth (comme le [connecteur Claude](/docs/b1-admin/integrations/claude)) ne reçoivent jamais votre permission **Server.Admin** par défaut. Lorsqu'un administrateur du serveur connecte une application autoenregistrée, la page de consentement de B1 Admin ajoute une case **Grant full server admin access**. La cocher donne à l'application toutes vos permissions dans l'église, ainsi que les droits d'administration à l'échelle du serveur, y compris les modifications qui touchent d'autres églises. Ses jetons d'accès durent au plus 15 minutes, et le renouvellement échoue dès que vous perdez **Server.Admin**. N'activez cette option que pour une application de confiance. Voir [Délégation de l'administration du serveur](/docs/developer/api/connected-apps#server-admin-delegation) pour les règles complètes.

## Pages connexes

- [Authentification et autorisations](/docs/developer/api/endpoints/authentication) — modèle d'autorisations et authentification JWT
- [Points de terminaison Membership](/docs/developer/api/endpoints/membership) — API de gestion des utilisateurs et des églises
- [Journal d'audit](/docs/b1-admin/reports/audit-log) — consulter l'activité d'une église
- [Architecture de Commons pour le contenu](/docs/developer/architecture/commons) — modèle de ressources partagées et cycle de modération
