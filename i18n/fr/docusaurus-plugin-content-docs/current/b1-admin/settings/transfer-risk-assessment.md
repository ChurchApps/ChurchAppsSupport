---
title: "Évaluation des Risques de Transfert"
description: "Dossier de conformité ChurchApps pour les transferts de données UK/EEE vers les États-Unis dans B1 Admin : garanties, sous-traitants, contrôle d'accès."
---

# Évaluation des Risques de Transfert

<div class="article-intro">

Ce document enregistre l'évaluation de ChurchApps des risques associés aux transferts internationaux de données personnelles du Royaume-Uni/EEA vers les États-Unis, comme l'exige le Règlement Général sur la Protection des Données (RGPD) du Royaume-Uni et le Règlement Général sur la Protection des Données (RGPD) de l'UE. Il s'agit d'un dossier de conformité interne maintenu par ChurchApps en tant que processeur de données.

</div>

**Dernière révision :** Décembre 2026

## 1. Détails du Transfert

| Élément | Détail |
|---|---|
| **Exportateur de Données** | Églises utilisant ChurchApps (Contrôleurs de Données) situées au Royaume-Uni/EEA |
| **Importateur de Données** | ChurchApps (Processeur de Données), opérant depuis les États-Unis |
| **Catégories de Sujets de Données** | Membres d'église, participants, visiteurs, donateurs, bénévoles, enfants (gérés par les parents/administrateurs) |
| **Catégories de Données Personnelles** | Noms, adresses courriel, numéros de téléphone, adresses postales, dates de naissance, sexe, statut marital, photos de profil, dossiers de dons, dossiers de présence, adhésions à des groupes, affectations de bénévoles, historique de messagerie, historiques de connexion, ainsi que tous les champs personnalisés, notes, formulaires et documents qu'une église ajoute |
| **Données Sensibles** | L'appartenance à une église et la présence peuvent révéler une conviction religieuse (article 9 du RGPD). Les églises peuvent aussi saisir des données de santé, le plus souvent les allergies des enfants dans les notes des étiquettes de nom. Les dossiers de dons et les messages privés sont également stockés. Les numéros complets de carte et de compte bancaire ne sont jamais stockés. |
| **Objectif du Transfert** | Fournir des services de logiciel de gestion d'église (gestion des membres, dons, suivi de la présence, communications, planification du volontariat, inscription aux événements) |
| **Pays de Destination** | États-Unis |
| **Mécanisme de Transfert** | Clauses Contractuelles Types de l'Union Européenne (CCT) et Supplément au Transfert International de Données (STID) du Royaume-Uni, intégrés via l'Addendum de Traitement des Données AWS. Les autres sous-traitants s'appuient sur leurs propres accords, listés ci-dessous |

## 2. Sous-Processeurs

| Sous-Processeur | Rôle | Emplacement | Mécanisme de Transfert |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Hébergement d'infrastructure, stockage de données, livraison de contenu (région us-east-2) | États-Unis | AWS DPA avec CCT (automatiquement inclus dans les Conditions de Service AWS) |
| **Vercel** | Hébergement des sites b1.church et de l'application pour membres, et outils d'IA pour les sites web | États-Unis | En cours de confirmation |
| **Sentry** | Rapports d'erreurs et enregistrements de certaines visites, avec texte masqué | États-Unis | En cours de confirmation |
| **Google** (Analytics, reCAPTCHA, Maps, notifications push) | Comptages d'utilisation, vérifications de robots, cartes, notifications | États-Unis | En cours de confirmation |
| **HubSpot** | Fiches de contact des églises qui s'inscrivent | États-Unis | En cours de confirmation |
| **Mautic** | Fiches de contact des églises qui s'inscrivent, et comptes de connexion des responsables d'églises | En cours de confirmation | En cours de confirmation |
| **OpenRouter** et **OpenAI**, ainsi que les entreprises d'IA auxquelles OpenRouter se connecte | Chat d'aide, recherche de personnes assistée par IA, outils d'IA pour les sites web et les sermons | États-Unis | En cours de confirmation |
| **Expo** et **Apple** | Notifications push | États-Unis | En cours de confirmation |
| **OpenStreetMap** | Localise l'adresse d'une église sur la carte (aucune donnée de membre) | Royaume-Uni et UE | Non nécessaire pour les données de membres |
| **Stripe**, si l'église l'utilise | Traitement des paiements pour les dons | États-Unis | Stripe DPA avec CCT |

Les églises peuvent aussi connecter d'autres services de paiement, de messagerie texte et de stockage de fichiers, selon leur propre accord avec ce service. Voir [Sécurité des données](./data-security.md#sub-processors) pour la liste et ce que chacun reçoit.

Avec Stripe, les données de carte sont envoyées directement du navigateur ou du téléphone du donateur à Stripe. ChurchApps ne stocke jamais les numéros complets de carte ou de compte bancaire.

## 3. Évaluation des Risques

### 3.1 Chiffrement

- **En transit :** Toutes les données sont chiffrées en utilisant TLS/HTTPS pour toutes les communications entre les utilisateurs et les serveurs de ChurchApps.
- **Au repos :** Les données stockées sur AWS sont chiffrées au repos en utilisant le chiffrement géré par AWS.

### 3.2 Contrôles d'Accès

- L'accès au serveur de production est limité à deux individus qui sont membres du conseil d'administration de ChurchApps.
- Les développeurs, bénévoles et autres membres du conseil n'ont pas accès aux serveurs de production ou aux bases de données.
- Les serveurs de base de données sont derrière un pare-feu et ne sont pas directement accessibles depuis Internet.
- Des tâches automatisées accèdent aussi aux serveurs pour publier les mises à jour et entretenir les bases de données.
- Chaque église ne peut accéder qu'à ses propres données grâce aux contrôles d'accès au niveau de l'application.

### 3.3 Séparation des Données

Les données de chaque église sont stockées dans son propre fichier de base de données, distinct de celui de toutes les autres églises. Une base partagée contient les comptes de connexion (avec mots de passe hachés), la liste des églises et les églises auxquelles appartient chaque compte. Le fichier d'une église regroupe les enregistrements de membres, de dons, de présences, de messagerie, de tâches et de contenu de cette église.

### 3.4 Minimisation des Données

- Les numéros complets de carte et de compte bancaire ne sont pas stockés.
- Les mots de passe sont stockés en utilisant un hachage unidirectionnel et ne peuvent pas être récupérés.
- Les églises contrôlent quelles données elles collectent auprès de leurs membres.

### 3.5 Droits des Sujets de Données

ChurchApps fournit des outils techniques permettant aux églises de satisfaire les demandes des sujets de données :

- **Accès et Portabilité :** Exportation de données complètes en format JSON lisible par machine.
- **Suppression :** Anonymisation dans tous les modules, remplacement des données personnelles par des valeurs génériques tout en préservant les enregistrements agrégés requis pour les rapports financiers. Les copies de sauvegarde peuvent encore contenir la personne pendant jusqu'à 30 jours.
- **Restriction :** Le statut d'adhésion inactif exclut les individus de la recherche, du répertoire, des rapports et de la messagerie tout en conservant leur enregistrement.
- **Rectification :** Les membres et les administrateurs peuvent modifier les informations personnelles via l'application.

### 3.6 Notification de Violation

ChurchApps s'engage à notifier les églises affectées dans les 72 heures suivant le moment où elle apprend l'existence d'une violation de données personnelles, comme documenté dans les [Conditions d'Utilisation](https://churchapps.org/terms) (Section 11.6).

### 3.7 Risque d'Accès du Gouvernement des États-Unis

Le risque principal associé aux données hébergées aux États-Unis est l'accès potentiel par les autorités gouvernementales américaines selon l'article 702 du FISA ou l'Ordre Exécutif 12333. Ce risque est évalué comme **faible** pour les raisons suivantes :

- ChurchApps traite des registres d'églises, qui ont peu de valeur en matière de renseignement, bien qu'ils puissent révéler une conviction religieuse.
- Les sujets de données sont les membres d'église et les participants -- pas les catégories généralement ciblées par les programmes de surveillance.
- La DPA d'AWS comprend des engagements concernant les demandes d'accès du gouvernement et les rapports de transparence.
- Le Cadre de Confidentialité des Données États-Unis-UE (établi 2023) fournit des protections supplémentaires pour les transferts de données vers les organisations américaines certifiées.

## 4. Conclusion Générale du Risque

Les registres sont sensibles. Ils peuvent révéler une conviction religieuse, et ils comprennent les informations sur les enfants, certaines données de santé, les dons et les messages privés. Une violation pourrait causer un préjudice réel ; les garanties comptent donc davantage que la faible valeur de renseignement des données. Ce sont :

- Clauses contractuelles types pour le stockage des registres d'églises sur AWS
- Chiffrement en transit et au repos
- Connexion aux serveurs de production limitée à deux personnes autorisées
- Un fichier de base de données distinct pour chaque église
- Aucun stockage des numéros complets de carte ou de compte bancaire, ni de mots de passe lisibles
- Outils techniques pour exercer les droits des personnes concernées

Compte tenu de ces garanties, le risque résiduel lié au stockage des registres d'églises aux États-Unis est évalué comme **faible à moyen**. Les accords marqués « En cours de confirmation » dans la section 2 ne font pas encore partie de cette conclusion.

## 5. Calendrier d'Examen

Cette évaluation sera examinée annuellement ou lors d'un changement matériel au traitement des données, aux sous-processeurs ou au cadre juridique régissant les transferts internationaux de données.
