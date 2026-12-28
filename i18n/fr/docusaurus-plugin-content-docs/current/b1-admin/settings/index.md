---
title: "Paramètres"
description: "Trouvez votre chemin dans les Paramètres de B1 Admin : informations de l'église, image de marque, campus, champs personnalisés, rôles utilisateurs et navigation de l'application B1.church."
---

# Paramètres

<div class="article-intro">

La section Paramètres vous permet de configurer le compte de votre église, son image de marque et ses options administratives dans B1 Admin. Vous y gérez tout, du nom de votre église et de son sous-domaine aux autorisations des utilisateurs et à la configuration de l'application mobile.

</div>

## Ce que vous trouverez ici {#what-you-will-find-here}

La zone Paramètres est organisée en sous-sections suivantes :

1. **Paramètres** -- Configurez les informations de base de votre église, son sous-domaine, sa région (format des dates et des numéros de téléphone), les dons, le fournisseur de messages texte, le stockage des fichiers, et plus encore. Voir [Paramètres de l'église](./church-settings.md) pour les détails. Pour utiliser votre propre nom de domaine (par ex. yourchurch.org), voir [Domaine personnalisé](./custom-domain.md).
2. **Campus** -- Ajoutez et gérez plusieurs lieux physiques pour votre église. Une fois créés, les campus apparaissent dans les profils de personnes, la configuration des présences et le tableau de bord des données démographiques. On y accède comme section de la page principale des Paramètres plutôt que comme élément de navigation distinct. Voir [Campus](./campuses.md) pour les détails.
3. **Personnalisations** -- Ajoutez des champs personnalisés aux personnes, aux groupes, aux fonds, aux dons et à d'autres fiches à l'aide d'un pack de personnalisation au format JSON, et choisissez l'endroit où s'affiche chaque champ. Cette section contient aussi la liste des **Titres** et le **Mode sécurisé**. Elle a remplacé l'ancienne section **Champs personnalisés**, et ses champs ont été transférés pour vous dans un pack. Voir [Personnalisations](./customizations.md) et, pour les champs de personne, [Champs personnalisés](./custom-fields.md).
4. **Rôles** -- Contrôlez ce que chaque membre du personnel et chaque bénévole peut voir et modifier. Voir [Rôles et autorisations](./roles-permissions.md).
5. **Modèles de courriel** -- Enregistrez du contenu de courriel réutilisable, pour l'envoi manuel ou depuis un flux de travail. Voir [Modèles de courriel](./email-templates.md) pour les détails.
6. **Journal d'audit** et **Lots** -- Consultez les modifications apportées à votre compte ([Journal d'audit](../reports/audit-log.md)), et examinez ou annulez, dans les 30 jours, les importations et les actions groupées sur les personnes ([Lots](./batches.md)).
7. **Administration du serveur** -- Outils d'administration avancés, visibles uniquement pour les administrateurs de serveurs ChurchApps.

:::info
La configuration des **applications mobiles** et les **formulaires** disposent maintenant de leurs propres éléments de navigation de premier niveau -- **Mobile** et **Formulaires** (situés sous **Personnes**) -- au lieu de se trouver dans les Paramètres. Voir [Paramètres de l'application mobile](./mobile-app.md) et [Créer des formulaires](/docs/b1-admin/forms/creating-forms) pour plus de détails.
:::

## La page principale des Paramètres {#the-main-settings-page}

Lorsque vous ouvrez pour la première fois la page Paramètres, le panneau de gauche affiche le **nom de votre église**, son **sous-domaine** et son adresse, ainsi qu'un lien **Importer/Exporter** qui ouvre l'outil d'importation et d'exportation pour transférer des données entre systèmes.

En dessous, une liste **Configuration** renvoie vers chaque section de paramètres : **Informations sur l'église**, **Général**, **Région**, **Dons**, **Messagerie texte**, **Stockage des fichiers**, **Fournisseurs de contenu** (vos [fournisseurs de contenu personnalisés](../serving/scheduling-lessons.md#adding-a-custom-provider)), **Domaines**, **Passage au niveau supérieur**, **Pointage**, **Inscription des bénévoles**, **Confidentialité des dons**, **Campus**, **Personnalisations** et **Développeur**. Chaque élément affiche un résumé d'une ligne de son paramètre actuel, et les sections qui doivent encore être configurées (comme Dons, Messagerie texte ou Domaines) sont signalées par un petit point. **Dons** n'apparaît que pour les personnes pouvant modifier les paramètres de dons. Sur téléphone, la liste est masquée ; faites défiler la page pour atteindre chaque section. Toutes les sections se trouvent sur une seule page : cliquez sur un nom dans la liste pour y accéder, ou faites simplement défiler. Chaque section affiche ses paramètres actuels ; cliquez sur **Modifier** dans une section pour les changer.

La section **Développeur** comporte trois onglets : **Clés d'API**, **Webhooks** et **Applications connectées**. Voir [Clés d'API, Webhooks et Applications connectées](../integrations/developer-settings.md) pour le guide d'administration, et [Clés d'API](../../developer/api/api-keys.md), [Webhooks](../../developer/api/webhooks.md) et [Applications connectées](../../developer/api/connected-apps.md) dans la documentation pour développeurs.

**Modèles de courriel**, **Journal d'audit** et **Lots** sont des pages distinctes -- ouvrez-les depuis le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu), sous **Paramètres**. Un utilisateur dont le rôle comporte **Voir les rôles et les utilisateurs** mais pas **Modifier les paramètres de l'église** voit toujours **Paramètres** dans le menu Jump, mais celui-ci ouvre directement **Rôles**, et les autres pages de paramètres ne sont pas listées.

Commencez par la section **Informations sur l'église** pour modifier le nom, l'adresse et les coordonnées de votre église -- voir [Paramètres de l'église](./church-settings.md). Pour gérer les rôles des utilisateurs, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) et choisissez **Paramètres > Rôles** -- voir [Rôles et autorisations](./roles-permissions.md).

:::tip
Commencez par configurer le nom et l'image de marque de votre église sous **Informations sur l'église**, puis configurez les [rôles](./roles-permissions.md) pour inviter les membres de votre équipe avec le niveau d'accès approprié.
:::

:::info
Pour savoir comment vos données sont protégées, consultez la [sécurité des données](./data-security.md).
:::

## Étapes suivantes {#next-steps}

- [Paramètres de l'église](./church-settings.md) -- Configurer les informations de votre église et son image de marque
- [Textos WhatsApp](./whatsapp.md) -- Envoyez les textos de votre église via WhatsApp
- [Campus](./campuses.md) -- Ajouter des lieux pour les églises multisites
- [Personnalisations](./customizations.md) -- Ajouter des champs, des cartes, des boutons et des colonnes aux écrans de B1 Admin à l'aide d'un pack JSON
- [Rôles et autorisations](./roles-permissions.md) -- Configurer les rôles des utilisateurs et le contrôle d'accès
- [Modèles de courriel](./email-templates.md) -- Modèles de courriel et de texto réutilisables
- [Lots](./batches.md) -- Examiner et annuler les importations et actions groupées sur les personnes
- [Journal d'audit](../reports/audit-log.md) -- Qui a modifié quoi, et quand
- [Paramètres de l'application mobile](./mobile-app.md) -- Personnaliser les onglets de navigation et les couleurs du thème de la PWA B1.church
- [Notifications push](./mobile-app.md#push-notifications) -- Envoyer ou programmer des notifications push aux utilisateurs de votre application
- [Sécurité des données](./data-security.md) -- Découvrir comment vos données sont protégées
