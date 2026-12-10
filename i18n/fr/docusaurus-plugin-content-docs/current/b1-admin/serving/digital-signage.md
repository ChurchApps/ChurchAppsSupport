---
title: "Affichage dynamique"
description: "Envoyez le contenu des leçons vers une TV de hall ou de couloir dans B1 Admin grâce à une URL de flux d'affichage dynamique qui affiche toujours le plan en cours, ou utilisez des TV FreePlay."
---

# Affichage dynamique

<div class="article-intro">

Envoyez le contenu de vos leçons vers une TV du hall ou du couloir à l'aide d'un flux d'affichage dynamique. Chaque type de plan dispose d'une URL de flux qui diffuse toujours le contenu du plan en cours, de sorte que vous n'avez rien à mettre à jour d'une semaine à l'autre. Si vos TV fonctionnent avec FreePlay, vous pouvez plutôt planifier le type de plan sur elles dans FreePlay Admin.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez un [type de plan](./plans.md) avec [Lessons.church](../../b1-church/content/lessons.md) ou un autre contenu de leçon planifié
- Disposez d'un compte [SignPresenter](https://www.signpresenter.com) et d'un appareil configuré pour l'afficher, ou d'une TV fonctionnant avec [FreePlay](../../freeplay/index.md)

</div>

## Obtenir l'URL du flux

1. Allez dans **Service**, sélectionnez le ministère contenant votre type de plan, puis cliquez sur le type de plan pour l'ouvrir.
2. Cliquez sur **Affichage dynamique** (l'icône de TV) en haut de la page du type de plan.
3. Dans la boîte de dialogue **Flux d'affichage dynamique**, cliquez sur le bouton de copie à côté de **URL du flux**.

:::info
L'URL du flux est liée au type de plan, et non à un plan unique. Elle suit automatiquement le plan programmé comme plan en cours pour ce type de plan ; il vous suffit donc de la configurer une seule fois.
:::

## Se connecter à SignPresenter

Le flux est conçu pour fonctionner avec [SignPresenter](https://www.signpresenter.com), une application tierce d'affichage dynamique. Collez l'URL copiée dans SignPresenter comme flux externe pour afficher votre contenu de leçon actuel sur un écran connecté.

Pour la configuration pas à pas dans SignPresenter, consultez le [guide Lessons.church de SignPresenter](https://support.signpresenter.com/topics/lessons-dot-church.html). La boîte de dialogue renvoie aussi vers ces instructions.

## Utiliser plutôt des TV FreePlay

Si vos écrans fonctionnent avec [FreePlay](../../freeplay/index.md), vous n'avez pas besoin de l'URL du flux. La boîte de dialogue **Flux d'affichage dynamique** renvoie vers **admin.freeplay.church/calendar**, où vous pouvez planifier ce type de plan sur vos TV FreePlay :

1. Cliquez sur le lien **admin.freeplay.church/calendar** dans la boîte de dialogue. FreePlay Admin utilise le même identifiant que B1 Admin.
2. Choisissez le calendrier que suivent vos TV et cliquez sur **Ajouter un événement**.
3. Sous **Lecture**, choisissez votre type de plan dans **Plans de service**. Il est marqué **(plan en cours)**.
4. Définissez les jours et les heures, puis cliquez sur **Enregistrer**.

Les TV diffusent chaque semaine le plan en cours de ce type de plan, aux horaires que vous avez définis. Cela fonctionne aussi avec les leçons GO! Curriculum, y compris les plans que vous avez personnalisés. FreePlay se connecte avec le compte GO! Curriculum lié au ministère sous **Fournisseurs de contenu** (voir [Planifier les leçons](./scheduling-lessons.md)), ou avec la connexion GO! Curriculum de l'église si le ministère n'en a pas. Voir [Planifier le calendrier](../../freeplay/scheduled-mode/scheduling-the-calendar.md) pour toutes les options, et [Associer un écran](../../freeplay/scheduled-mode/pairing-a-screen.md) pour ajouter une TV.

:::note
L'URL du flux n'inclut pas les médias GO! Curriculum, car ce contenu nécessite la connexion GO! Curriculum de votre église. Pour afficher une leçon GO! Curriculum sur une TV de hall ou de classe, utilisez FreePlay.
:::

## Étapes suivantes

- Gérez les plans qui alimentent cet affichage sur la page [Plans](./plans.md)
- Planifiez le contenu avec [Lessons.church](./scheduling-lessons.md)
- Placez les TV FreePlay sur un calendrier avec le [mode planifié](../../freeplay/scheduled-mode/index.md)
