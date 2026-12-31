---
title: "Sécurité des données"
description: "Découvrez comment ChurchApps protège les données de votre église dans B1 Admin, ce qui est stocké, quels services externes les reçoivent, combien de temps les copies sont conservées, et les outils de données RGPD."
---

# Sécurité des données

<div class="article-intro">

Aucun système n'est parfaitement sûr, mais ChurchApps prend la sécurité des données très au sérieux. Cette page explique les mesures prises pour protéger toutes les données saisies dans B1.church Admin et dans les autres produits ChurchApps.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Consultez cette page pour comprendre comment les données de votre église sont protégées
- Configurez les [rôles et autorisations](./roles-permissions.md) pour contrôler qui peut accéder aux informations sensibles
- Familiarisez-vous avec la [politique de confidentialité](https://churchapps.org/privacy)

</div>

## Limiter les données sensibles stockées {#limiting-sensitive-data-stored}

Nous ne stockons jamais les numéros complets de carte ou de compte bancaire utilisés pour les dons. Avec Stripe, les données de carte sont envoyées directement du navigateur ou du téléphone du donateur à Stripe et n'atteignent jamais nos serveurs. Pour un moyen de paiement enregistré, nous pouvons conserver une brève description, comme le type de carte et les quatre derniers chiffres.

Nous ne stockons jamais non plus les mots de passe. Chaque mot de passe est soumis à un hachage à sens unique, de sorte que personne ne peut le relire dans la base de données, nous compris.

## Ce qui est stocké {#what-is-stored}

Ce que B1 contient dépend de ce que votre église saisit. Une grande partie est privée, et une partie est sensible :

- **Personnes :** noms, coordonnées, dates de naissance, sexe, situation matrimoniale, photos, foyers, ainsi que les champs personnalisés, notes et documents que votre église ajoute
- **Enfants :** les mêmes informations que pour les autres personnes, ainsi que les enregistrements d'arrivée et les personnes autorisées à venir les chercher
- **Données de santé :** notes des étiquettes de nom, qui contiennent souvent les allergies d'un enfant, et toute information sur la santé que votre église place dans un formulaire, une note ou un champ personnalisé
- **Dons :** qui a donné, quand, combien et à quel fonds
- **Présences, groupes et service**
- **Messages :** courriels, messages textes, conversations de groupe et messages privés envoyés via B1
- **Connexions :** courriels de connexion, heures de connexion et adresses internet

Le fait d'être inscrit dans les registres d'une église peut aussi révéler la religion d'une personne, que le droit britannique et européen considère comme une donnée sensible.

:::warning
Si quelqu'un s'introduisait dans les registres d'une église, toutes les informations ci-dessus pourraient être exposées. Les numéros complets de carte et de compte bancaire ainsi que les mots de passe lisibles ne le seraient pas, car nous ne les stockons pas. Ne saisissez que ce dont votre église a besoin, et utilisez [Rôles et autorisations](./roles-permissions.md) pour limiter qui peut les voir.
:::

## Appliquer les bonnes pratiques standard {#using-standard-best-practices}

Les données sont chiffrées lors de leur transit vers nos serveurs et depuis ceux-ci avec HTTPS, et chiffrées lorsqu'elles sont stockées sur Amazon Web Services (AWS). Les bases de données ne sont pas accessibles directement depuis Internet.

Vous pouvez activer la [connexion en deux étapes](../profile/managing-profile.md#two-factor-sign-in) pour votre propre compte, et les administrateurs de domaine peuvent consulter les modifications dans le [journal d'audit](../reports/audit-log.md).

## Sauvegardes {#backups}

Le fichier de chaque église est copié sur un stockage AWS distinct, généralement dans les 15 minutes suivant une modification. Nous conservons aussi des copies plus anciennes, généralement jusqu'à deux semaines, au cas où un problème ne serait pas remarqué immédiatement. Les copies réalisées avant une maintenance des serveurs sont conservées jusqu'à 30 jours. Les sauvegardes sont chiffrées et ne sont pas publiques.

Lorsque vous supprimez ou anonymisez une personne, la modification est immédiate dans B1, mais les copies plus anciennes conservent encore cette personne jusqu'à leur remplacement ou leur suppression, ce qui peut prendre jusqu'à 30 jours.

## Séparation des données {#data-segregation}

Les données de chaque église sont stockées dans son propre fichier de base de données. Vos personnes, groupes, dons, présences, messages, tâches et contenus de site web sont conservés dans un fichier qui n'appartient qu'à votre église, et ce fichier n'accepte aucun enregistrement provenant d'une autre église. Dans le fichier d'une église, chaque partie de B1 (Membres, Dons, Présences, Messagerie, Travail et Contenu) conserve son propre ensemble de tables.

Une base de données partagée distincte contient ce qui est nécessaire avant le choix d'une église, comme les comptes de connexion avec mots de passe hachés, la liste des églises et les églises auxquelles appartient chaque compte.

:::info
Chaque église disposant de son propre fichier, ses enregistrements sont séparés de ceux de toutes les autres églises. Vos rôles et autorisations déterminent qui, au sein de votre église, peut voir chaque type de données.
:::

## Accès limité {#limited-access}

Seuls les administrateurs de serveurs qui en ont besoin peuvent se connecter aux serveurs de production. Il s'agit actuellement de deux personnes, également membres du conseil d'administration. Les développeurs, les bénévoles et les autres membres du conseil n'y ont pas accès. Des tâches automatisées accèdent aussi aux serveurs pour publier les mises à jour et entretenir les bases de données.

## Politique de confidentialité {#privacy-policy}

Vos données vous appartiennent, et nous ne les vendons jamais. Nous en partageons toutefois une partie avec les services qui nous aident à faire fonctionner B1, listés sous [Sous-traitants ultérieurs](#sub-processors). Vous pouvez lire notre politique de confidentialité complète [ici](https://churchapps.org/privacy).

## Conformité au RGPD {#gdpr-compliance}

ChurchApps soutient la conformité au RGPD pour les églises ayant des membres au Royaume-Uni ou dans l'Union européenne. Voici comment nous répondons aux principales exigences :

### Droits des personnes concernées {#data-subject-rights}

ChurchApps fournit des outils pour aider les églises à répondre aux demandes des personnes concernées :

- **Droit d'accès (article 15)** — Les membres peuvent demander une copie de leurs données personnelles en contactant leur église. Les **Domain Admins** peuvent exporter les données de toute personne avec **Exporter les données** sur la fiche de la personne, ou depuis la section **Gestion des données** du formulaire de modification de la personne, dans B1.church Admin.
- **Droit à l'effacement (article 17)** — Les membres peuvent demander eux-mêmes la suppression de leur compte depuis leur page de profil (voir [Examiner les demandes de suppression de compte](../profile/account-deletion.md)), ou en contactant directement leur église. Les **Domain Admins** peuvent aussi anonymiser les données d'une personne dans tous les modules depuis la section **Gestion des données** de la page de détails de la personne. L'anonymisation remplace les informations personnelles par des valeurs génériques tout en conservant les données agrégées (totaux de dons, nombres de présences) nécessaires à la gestion financière de l'église.
- **Droit à la limitation du traitement (article 18)** — Les membres peuvent demander la limitation du traitement en contactant leur église, notamment pour se désabonner des communications.
- **Droit à la portabilité des données (article 20)** — Les **Domain Admins** peuvent exporter les données personnelles dans un format JSON structuré et lisible par machine, pour le compte des membres qui en font la demande.

### Utiliser les outils de gestion des données {#using-the-data-management-tools}

Seuls les **Domain Admins** peuvent utiliser ces outils. Pour accéder aux outils de données RGPD pour une personne :

1. Allez dans **Personnes** dans B1 Admin et ouvrez la fiche de la personne.
2. Cliquez sur **Modifier** pour passer en mode modification.
3. Faites défiler jusqu'à la section **Gestion des données** (repliée par défaut) et cliquez pour la développer.
4. Utilisez **Exporter les données** pour télécharger un fichier JSON de toutes les données stockées pour cette personne. Les messages privés ne sont pas inclus. (Le même lien **Exporter les données** figure aussi parmi les actions sous le nom de la personne, sans ouvrir le formulaire de modification.)
5. Utilisez **Anonymiser** pour remplacer les informations personnelles par des valeurs génériques. Il vous sera demandé de saisir `ANONYMIZE` pour confirmer — cette action est irréversible.

:::warning
L'anonymisation est définitive. Les totaux de dons et les nombres de présences sont conservés à des fins de gestion financière, mais tous les identifiants personnels (nom, courriel, adresse, etc.) sont supprimés et ne peuvent pas être récupérés.
:::

### Traitement des données {#data-processing}

ChurchApps agit en tant que **sous-traitant de données** pour le compte de votre église (le **responsable du traitement**). Pour nos propres registres des églises et des responsables qui s'inscrivent, ChurchApps est le responsable du traitement. Notre [accord de traitement des données](https://churchapps.org/terms) définit les responsabilités de chaque partie, notamment le recours à des sous-traitants ultérieurs, les procédures de notification de violation et le traitement des données à la résiliation.

### Transferts internationaux de données {#international-data-transfers}

Les données de ChurchApps sont hébergées sur Amazon Web Services (AWS) aux États-Unis. Les transferts vers AWS depuis le Royaume-Uni ou l'UE sont couverts par ses clauses contractuelles types (CCT), dans le cadre de l'[addendum sur le traitement des données d'AWS](https://aws.amazon.com/compliance/data-processing-addendum/). L'addendum DPA d'AWS est automatiquement intégré aux conditions de service d'AWS pour tous les clients. Les autres services listés ci-dessous ont leurs propres conditions.

Pour plus de détails sur l'évaluation des risques liés aux transferts, voir l'[évaluation des risques de transfert](./transfer-risk-assessment.md).

### Sous-traitants ultérieurs {#sub-processors}

Ces services reçoivent certaines données afin que B1 puisse fonctionner sur les serveurs de churchapps.org :

| Service | Utilisation | Ce qu'il peut recevoir |
|---|---|---|
| **Amazon Web Services (AWS)** | Fait fonctionner nos serveurs, stocke les données, envoie les courriels | Toutes les données de B1 |
| **Vercel** | Fait fonctionner les sites b1.church et l'application pour membres | Pages consultées, adresse internet et détails du navigateur. Lorsqu'une personne est connectée, son navigateur envoie aussi son nom, son courriel et son jeton de connexion |
| **Sentry** | Nous signale lorsqu'une erreur survient | Détails des erreurs, qui peuvent inclure ce qui était en cours d'enregistrement à ce moment-là, adresses de pages, adresse internet et appareil. Il enregistre aussi les étapes à l'écran de certaines visites, le texte étant masqué et les images bloquées |
| **Google Analytics** | Compte l'utilisation de B1 | Pages consultées, appareil, localisation approximative et site de l'église concernée |
| **HubSpot** et **Mautic** | Notre contact avec les églises qui s'inscrivent | Le nom et l'adresse de l'église, et le nom et le courriel de la personne qui l'a enregistrée. Mautic reçoit aussi l'adresse courriel utilisée à la connexion, pour compter les connexions des responsables d'églises |
| **OpenRouter**, **Vercel**, **OpenAI** et les entreprises d'IA auxquelles ils se connectent | Chat d'aide, recherche de personnes assistée par IA, outils d'IA pour les sites web et les sermons | Ce que vous saisissez dans l'outil, qui peut inclure un nom, du texte et des images de site web, et des légendes de sermons. La recherche de personnes assistée par IA n'envoie pas votre liste de membres |
| **Expo**, **Apple**, **Google** et les éditeurs de navigateurs | Livrent les notifications aux téléphones et aux navigateurs | Le texte de la notification et l'adresse de l'appareil pour les notifications |
| **Google** | Détecte les robots lorsqu'une personne fait un don, s'inscrit ou envoie un formulaire sans se connecter, et affiche les cartes sur les sites des églises | Adresse internet, détails du navigateur et adresse affichée |
| **OpenStreetMap** | Localise une église sur la carte | L'adresse de l'église |

Ces services ne reçoivent des données que si votre église ou la personne qui se connecte choisit de les utiliser :

| Service | Ce qu'il peut recevoir |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** ou **ePayMints** | Le nom du donateur, ses coordonnées, le don et les détails de paiement |
| Connexion avec **Google** ou **Microsoft** | Le fait que la personne se connecte à B1. Ils nous transmettent son nom, son courriel et sa photo |
| **Services de messagerie texte et WhatsApp**, comme Twilio ou Clearstream | Numéros de téléphone et texte des messages |
| **Google Drive**, **Dropbox**, **OneDrive** et d'autres fournisseurs de stockage et de contenu de fichiers | Les fichiers que votre église y lie ou y stocke |
| **Applications que vous connectez vous-même** avec une clé d'API, un webhook ou un assistant IA | Tout ce que vous autorisez l'application à lire |

Si vous faites fonctionner B1 sur votre propre serveur, les services que vous configurez remplacent ceux-ci.

:::info
Pour tous les détails sur la façon dont nous traitons les données personnelles, consultez notre [politique de confidentialité](https://churchapps.org/privacy) et nos [conditions d'utilisation](https://churchapps.org/terms). Si vous avez des questions sur la conformité au RGPD, écrivez-nous à support@churchapps.org.
:::
