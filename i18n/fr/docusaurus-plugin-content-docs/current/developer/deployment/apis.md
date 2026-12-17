---
title: "Déploiement des API"
description: "Déployez l'API ChurchApps sur AWS Lambda avec CloudFormation, en couvrant les workflows de démo et de production, les aperçus de jeux de modifications, les retours en arrière, les mises à niveau du schéma de base de données et la configuration SSM."
---

# Déploiement des API

<div class="article-intro">

Les API ChurchApps sont déployées sous forme de fonctions AWS Lambda par un modèle CloudFormation et un script de déploiement du dépôt Api (`deploy/template.json` et `deploy/deploy.mjs`). Cette page couvre les workflows de déploiement, les aperçus et les retours en arrière, les modifications d'infrastructure, ainsi que la configuration des environnements de démonstration et de production.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez l'API en local -- voir [Configuration locale de l'API](../api/local-setup.md)
- Ayez l'autorisation d'exécuter les workflows **Deploy Demo**, **Deploy Prod** et **Rollback Prod** dans le dépôt Api. Les identifiants de déploiement se trouvent dans les secrets GitHub Actions du dépôt

</div>

## Fonctionnement d'un déploiement

L'Api n'est déployée que par GitHub Actions : **Deploy Demo** s'exécute à chaque push sur `main`, et **Deploy Prod** est lancé manuellement (workflow dispatch). Il n'existe pas d'environnement de préproduction, et il n'y a plus de script `deploy-demo` ou `deploy-prod` à exécuter depuis votre machine.

Chaque workflow :

1. Vérifie si la version modifie le schéma de base de données ou le code de stockage, et met d'abord à jour les workers SQLite le cas échéant (voir [Mise à niveau du schéma de base de données](#database-migrations)).
2. Compile le code (`yarn build`) et la couche Lambda des dépendances d'exécution (`yarn build-layer`).
3. Exécute `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Cela met à jour la pile CloudFormation `api-<Stage>` à partir de `deploy/template.json` via un jeu de modifications. Le Serverless Framework et `serverless.yml` ne sont plus utilisés.
4. Vérifie que chaque fonction est en cours d'exécution et que l'API signale un bon état.

Le jeu de modifications est affiché et vérifié avant d'être appliqué. Toute opération autre que les mises à jour du code et de la configuration Lambda (ainsi que la rotation habituelle des versions Lambda, des versions de couche et du déploiement API Gateway) arrête la tâche avant que quoi que ce soit ne change. Après la mise à jour, le script compare la configuration en direct de chaque fonction avec le modèle.

- **Aperçu** - Exécutez le workflow manuellement avec `plan` coché, depuis n'importe quelle branche. Il crée, affiche puis supprime le jeu de modifications, et montre en quoi les fonctions en direct diffèrent de la version compilée. Rien ne change.
- **Revenir en arrière** - Chaque déploiement enregistre `recorded release <id>`, et les 10 dernières versions par environnement sont conservées. Pour la production, exécutez **Rollback Prod** (`releases_back`, par défaut 1, ou un `release_id` exact ; cochez `plan` pour prévisualiser). Pour la démonstration, exécutez **Deploy Demo** avec `rollback_release` renseigné. Un retour en arrière redéploie le modèle, le code et la couche de cette version.
- **Empaqueter sans AWS** - `yarn deploy-package` compile et écrit les archives zip, le modèle et `.deploy/resolved-template.json` (chaque valeur d'environnement renseignée, les valeurs SSM affichées sous la forme `<ssm:/path>`) sans accéder à AWS.

## Modifier l'infrastructure

Pour ajouter une fonction, une minuterie, une route REST ou un paramètre SSM, modifiez directement `deploy/template.json` en copiant un bloc existant. Le `README.md` de l'Api répertorie les ressources dont chaque type de modification a besoin.

Comme la vérification du jeu de modifications bloque toute nouveauté, testez la modification en exécutant le workflow de l'environnement avec `plan` coché depuis votre branche. Le plan répertorie les nouvelles ressources. Après la fusion, déployez avec `allow_changes` défini exactement sur ces entrées, séparées par des virgules, au format `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (par exemple `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Seules les modifications listées passent, et une entrée qui ne correspond à rien fait échouer l'exécution. Demo se déploie à la fusion : le premier déploiement démo d'une telle modification s'arrête à la vérification sans rien changer. Relancez alors **Deploy Demo** manuellement depuis `main` avec `allow_changes`, puis **Deploy Prod** de la même façon.

## Mise à niveau du schéma de base de données {#database-migrations}

Les environnements de production et de démonstration stockent leurs données dans des fichiers SQLite sur des serveurs de travail privés (voir [Base de données](../api/database.md)). Les workers mettent eux-mêmes les fichiers à niveau ; un déploiement n'a donc pas d'étape de migration distincte à exécuter :

- Le workflow de déploiement compare le code de stockage à la dernière version vérifiée. S'il a changé, le workflow met à jour et vérifie les workers avant de déployer l'API. Les autres versions laissent les workers tranquilles.
- **Deploy Prod** ne livre une modification de stockage qu'après le déploiement réussi du même commit en démonstration.
- Le fichier d'une église reçoit toute mise à niveau nécessaire avant que l'API ne serve cette église.

**Rollback Prod** ne revient que sur le code Lambda. Les fichiers mis à niveau restent mis à niveau ; rédigez donc les modifications de schéma que la version précédente de l'API peut encore utiliser. Exécuter un workflow avec `plan` coché ne touche jamais au stockage.

Pour les opérations hébergées, comme les sauvegardes, les vérifications et la récupération, voir [Opérations SQLite hébergées](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) dans le dépôt Api.

## Ce qui est créé

Chaque déploiement d'API crée ou met à jour les fonctions AWS Lambda suivantes :

| Fonction | Rôle |
|----------|---------|
| `web` | Gestionnaire des requêtes HTTP via API Gateway |
| `mcpAuthorizer` | Vérification préalable du jeton pour les requêtes `/mcp` |
| `socket` | Gestionnaire des connexions WebSocket |
| `timer15Min` | Notifications par courriel individuelles, toutes les 30 minutes (le nom est historique) |
| `timerMidnight` | Courriels de synthèse quotidiens |
| `timerScheduledTasks` | Tâches planifiées quotidiennes |
| `timerWebhooks` | Envois de webhooks et envois planifiés, chaque minute |
| `migrate` | Confirme que le répertoire SQLite est configuré. Il ne modifie plus le schéma |
| `sesFeedback` | Notifications de rebonds et de plaintes SES depuis SNS |

## Configuration de l'environnement

Dans les environnements déployés, la configuration provient d'**AWS SSM Parameter Store** plutôt que de fichiers `.env`. Le script de déploiement lit les valeurs SSM listées sous `Metadata.SsmParameters` dans `deploy/template.json` (chemins comme `/demo/...` et `/prod/...`) et les transmet aux fonctions comme variables d'environnement via des paramètres de pile NoEcho ; elles ne sont donc jamais affichées. Comme les valeurs sont lues au moment du déploiement, redéployez (ou revenez en arrière, ce qui les relit) après en avoir modifié une.

:::warning
Ne committez jamais d'identifiants de production dans le dépôt. Toute configuration sensible doit être stockée dans AWS SSM Parameter Store et lue à l'exécution.
:::

:::tip
Chaque fusion dans `main` déploie d'abord dans l'environnement de démonstration. Vérifiez votre modification là-bas (par exemple sur [demo.b1.church](https://demo.b1.church)) avant d'exécuter Deploy Prod.
:::

## Articles connexes

- **[Configuration locale de l'API](../api/local-setup.md)** -- Configurer l'API pour le développement
- **[Structure des modules](../api/module-structure.md)** -- Comprendre l'architecture des fonctions Lambda
- **[Déploiement de l'application web](./web-apps.md)** -- Déployer les applications frontend
