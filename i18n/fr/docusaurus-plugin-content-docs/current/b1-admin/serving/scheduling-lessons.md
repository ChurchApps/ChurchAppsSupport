---
title: "Planifier des leçons de Lessons.church dans B1 Admin"
sidebar_label: "Planifier les leçons"
description: "Reliez Lessons.church à B1 Admin, puis planifiez des leçons, planifiez une série en lot, ou appliquez un plan annuel aux plans de service d'un ministère."
---

# Planifier des leçons depuis Lessons.church

<div class="article-intro">

B1 Admin s'intègre directement à [Lessons.church](https://lessons.church) afin que vous puissiez planifier le programme de vos classes directement dans vos plans de service. Tout reste ainsi au même endroit : bénévoles, affectations et contenu des leçons.

</div>

## Vidéo de formation {#training-video}

<YouTube id="weuZJQwA6w0" title="Réutiliser un découpage de leçon pour chaque semaine dans B1" next="Modèles de plans, tâches et flux de travail dans B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez vos ministères dans l'espace Service
- Ayez un compte [Lessons.church](https://lessons.church) actif -- inscrivez-vous d'abord là-bas si votre église n'en a pas encore

</div>

:::tip Suivre un guide pas à pas
Vous voulez voir toute la configuration du début à la fin ? Notre **<a href="/guides/freeplay-b1admin" target="_blank">guide pas à pas</a>** couvre la liaison des fournisseurs, la planification d'une leçon et la connexion de FreePlay au téléviseur de votre classe, avec de courtes vidéos et des étapes écrites que vous pouvez cocher au fur et à mesure.
:::

## Étape 1 — Relier votre compte Lessons.church {#link-your-lessonschurch-account}

Cette configuration se fait une seule fois par ministère. Vous devez connecter votre compte Lessons.church avant de pouvoir parcourir et planifier du contenu.

1. Connectez-vous à [B1 Admin](https://admin.b1.church/) et allez dans **Service**
2. Ouvrez le ministère que vous voulez connecter (par exemple, Ministère des enfants)
3. Faites défiler jusqu'à la section **Fournisseurs de contenu**
4. Cliquez sur **Relier un nouveau fournisseur**
5. Sélectionnez **Lessons.church** dans la liste
6. Un écran d'autorisation d'appareil affiche un code
7. Allez sur [lessons.church](https://lessons.church), connectez-vous et saisissez le code pour autoriser la connexion
8. Une fois approuvée, la mention **Reliée** apparaît sous Lessons.church dans B1 Admin

:::info
La section Fournisseurs de contenu est propre à chaque ministère. Si vous gérez plusieurs ministères (par exemple, Enfants et Jeunes), vous devrez relier Lessons.church pour chacun d'eux séparément.
:::

Lessons.church n'est pas la seule option. La même liste **Relier un nouveau fournisseur** propose aussi d'autres sources de programmes et de fichiers, notamment SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive et OneDrive. Reliez-les de la même façon : ils apparaissent comme des fournisseurs auxquels vous pouvez passer lors de la sélection d'une leçon. Les fournisseurs qui exigent un compte utilisent l'une de deux méthodes : un code d'appareil à saisir sur le site du fournisseur (comme pour Lessons.church ci-dessus), ou une fenêtre de connexion pop-up (autorisez les pop-ups pour B1 Admin si la boîte de dialogue affiche *"Failed to open popup. Please allow popups for this site."*). Un fournisseur qui ne demande pas de compte est relié dès que vous le choisissez.

### Gérer les fournisseurs reliés {#managing-linked-providers}

Chaque fournisseur relié figure dans la carte **Fournisseurs de contenu** avec son logo, la mention **Relié** et, pour les comptes qui expirent, une date **Expire le :**. Lorsqu'une connexion a expiré, la ligne affiche plutôt **Jeton expiré - veuillez le relier à nouveau**, et les leçons de ce fournisseur cessent de se charger jusqu'à ce que vous corrigiez la situation.

- Cliquez sur l'icône **Actualiser** pour vous reconnecter au fournisseur sans le délier. Utilisez-la lorsque vous voyez **Jeton expiré** ou lorsque le contenu du fournisseur n'apparaît plus.
- Cliquez sur **Délier** pour déconnecter le fournisseur de ce ministère. Les plans qui contiennent déjà ses leçons conservent leur ordre de service, mais les nouvelles leçons ne peuvent plus être parcourues tant qu'il n'est pas relié à nouveau.
- **Relier un nouveau fournisseur** ne propose que les fournisseurs qui ne sont pas encore reliés.

### Ajouter un fournisseur personnalisé {#adding-a-custom-provider}

Si votre église publie sa propre médiathèque sous forme de fichier de configuration de fournisseur (un fichier `.json` hébergé à une adresse `https://`), vous pouvez l'ajouter à la liste **Relier un nouveau fournisseur** de chaque ministère de votre église. Vous avez besoin de l'autorisation **Modifier les paramètres de l'église**.

1. Ouvrez la section Fournisseurs de contenu des Paramètres. Cliquez soit sur **Fournisseurs personnalisés** en bas de la fenêtre **Relier un nouveau fournisseur**, soit choisissez **Paramètres > Paramètres** dans le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu), puis cliquez sur **Fournisseurs de contenu** dans la liste de gauche.
2. Cliquez sur **Ajouter un fournisseur**.
3. Saisissez l'adresse du fichier dans **URL de configuration** et cliquez sur **Ajouter un fournisseur**. B1 Admin charge et vérifie d'abord le fichier. Une adresse qui ne commence pas par `https://`, ou un fichier qui n'est pas une configuration de fournisseur valide, est refusée avec un message expliquant pourquoi.

Le fournisseur apparaît ensuite dans la liste **Relier un nouveau fournisseur** de chaque ministère, et dans sa carte **Fournisseurs de contenu** une fois relié, avec une étiquette **Personnalisé**. Reliez-le comme n'importe quel autre fournisseur.

Dans la section Fournisseurs de contenu des Paramètres, chaque fournisseur personnalisé figure avec son nom et son adresse. L'étiquette **Impossible d'atteindre l'URL** signifie que B1 Admin n'a pas pu charger le fichier la dernière fois qu'il a essayé. Cliquez sur **Actualiser la configuration** après avoir modifié le fichier pour que B1 Admin prenne la nouvelle version, ou sur **Supprimer** pour retirer le fournisseur de votre église.

:::info
Le format du fichier de fournisseur est décrit dans le [guide des fournisseurs personnalisés](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (le lien **Apprendre à en créer un** du formulaire d'ajout). Le même fichier peut aussi être ajouté à un FreePlay TV ; voir [Ajouter un fournisseur personnalisé](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) dans la documentation FreePlay. Les fournisseurs personnalisés que vous ajoutez ici apparaissent aussi sur la page **Fournisseurs** de FreePlay Admin, et ceux ajoutés là-bas apparaissent ici (voir [Fournisseurs personnalisés](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Étape 2 — Planifier une leçon {#step-2--schedule-a-lesson}

Une fois la connexion établie, vous pouvez planifier des leçons directement depuis les plans.

1. Dans B1 Admin, allez dans **Service → Plans**
2. Sélectionnez l'onglet de votre ministère et cliquez sur **Ajouter un type de plan** (ou **Créer un type de plan** si le ministère n'en a aucun encore) -- donnez au type de plan un nom tel que Église des enfants ou École du dimanche
3. Cliquez sur le type de plan que vous venez de créer, puis cliquez sur **Planifier une leçon**. Depuis ce menu, vous pouvez planifier une seule leçon, planifier une série en lot, ou **Appliquer un plan annuel** pour intégrer une séquence annuelle publiée depuis Lessons.church.
4. Sélectionnez la **date planifiée** de la leçon (par défaut, le prochain dimanche)
5. Cliquez sur **Sélectionner une leçon** -- une boîte de dialogue de navigation du contenu s'ouvre
6. La boîte de dialogue s'ouvre avec **Lessons.church** sélectionné comme fournisseur (ou le fournisseur utilisé pour les leçons précédentes de ce type de plan). Si vous avez relié d'autres fournisseurs, vous pouvez passer de l'un à l'autre en haut de la boîte de dialogue
7. Parcourez le contenu :
   - Sélectionnez un **Programme** (par exemple « Histoires bibliques pour enfants »)
   - Sélectionnez une **Étude** au sein de ce programme (par exemple « La création et les premiers récits »)
   - Sélectionnez la **Leçon** précise
   - Sélectionnez le **Public** -- il s'agit de la version de la leçon adaptée à la tranche d'âge

   Les autres fournisseurs organisent leur contenu différemment. Par exemple, **GO! Curriculum** commence par **Élémentaire** ou **Préscolaire**, puis une série, puis la leçon elle-même -- il n'y a aucun public à choisir.
8. Cliquez sur **Associer la leçon** pour confirmer
9. Choisissez votre **option de copie** pour les bénévoles :
   - **Rien** -- plan vierge, aucun bénévole reporté
   - **Postes seulement** -- copie les rôles de bénévoles du plan précédent, mais pas les personnes affectées
   - **Postes et affectations** -- copie à la fois les rôles et les bénévoles affectés *(le plus courant)*
10. Cliquez sur **Enregistrer**

Le plan est créé et nommé automatiquement (par exemple « 23 févr. - Élémentaire »). Les bénévoles peuvent ouvrir le plan pour voir leurs affectations et examiner le contenu de la leçon avant le dimanche.

:::warning
Assurez-vous de sélectionner le bon **Public** pour la tranche d'âge de votre classe. Choisir le mauvais public signifie que vos bénévoles verront un contenu conçu pour un autre niveau d'âge.
:::

## Planifier une série en lot {#bulk-schedule-a-series}

Pour planifier plusieurs leçons d'une même série à la fois, cliquez sur **Planifier une leçon → Planification en lot** :

1. Sous **Leçon de départ**, cliquez sur **Sélectionner une leçon** et choisissez la première leçon à planifier
2. Définissez la **date de début** et choisissez un **intervalle** (**Hebdomadaire** ou **Toutes les deux semaines**)
3. Choisissez ce qu'il faut copier depuis le plan précédent (**Rien**, **Postes seulement** ou **Postes et affectations**)
4. Vérifiez la liste -- la leçon de départ et le reste de sa série, chacune avec une date. Décochez celles que vous voulez sauter
5. Cliquez sur **Enregistrer** pour créer un plan par leçon

Pour Lessons.church, la liste affiche aussi le **Public** que chaque leçon utilisera, apparié par nom au public choisi pour la leçon de départ (si une leçon n'a pas ce public, une autre est utilisée et marquée **remplacée**). Les fournisseurs dont les leçons n'ont pas de niveau de public, comme GO! Curriculum, planifient les leçons directement et la colonne Public est masquée.

## Ne garder qu'une partie de chaque leçon {#keeping-only-part-of-every-lesson}

Si votre classe utilise les mêmes parties de chaque leçon (par exemple la vidéo d'ouverture, le verset à mémoriser et les questions sur l'histoire) et anime le reste en direct, vous pouvez enregistrer ce découpage une seule fois par type de plan au lieu de modifier chaque plan :

1. Ouvrez le plan d'une leçon planifiée, cliquez sur **Modifier l'ordre de service**, puis cliquez sur **Personnaliser**
2. Supprimez les sections que vous n'utilisez pas, comme vous le feriez normalement. Pour ne garder qu'une étape d'une section, comme la vidéo du verset à mémoriser, développez cette section en ses étapes et supprimez les autres
3. Sous l'ordre de service, cliquez sur **Utiliser ceci pour chaque leçon de Élémentaire** (le lien porte le nom de votre type de plan)
4. Vérifiez la liste des parties à conserver. Laissez cochée l'option **Découper aussi les leçons à venir déjà planifiées** pour découper les leçons déjà planifiées dans ce type de plan (cela remplace leur ordre de service)
5. Cliquez sur **Enregistrer**

Dès lors, chaque leçon planifiée dans ce type de plan avec **Planifier une leçon**, **Planification en lot**, **Appliquer un plan annuel** ou **Associer la leçon** (sur l'ordre de service d'un plan) sera déjà découpée aux mêmes parties, de sorte que FreePlay ne joue que ces parties sur le téléviseur de la classe. Les parties sont appariées par leur nom : une section légèrement renommée (« Questions sur l'histoire biblique » au lieu de « Grandes questions sur l'histoire biblique ») est donc toujours retrouvée. Une étape à l'intérieur d'une section dont le nom change chaque semaine, comme une vidéo de verset à mémoriser nommée d'après sa référence, est conservée selon sa place dans la section.

Lorsqu'une leçon ne correspond pas au modèle (une partie manque, n'a pas de vidéo ou d'image cette semaine-là, ou a été conservée selon sa place plutôt que selon son nom), ce plan est tout de même découpé à ce qui a correspondu, et il est signalé : un avertissement apparaît sous le plan dans la liste des plans et en haut de la page du plan, et les responsables du ministère reçoivent une notification. Vérifiez l'ordre de service de ce plan avant le dimanche. L'avertissement disparaît lorsque vous modifiez l'ordre de service ou cliquez sur **Ignorer**. Si rien dans une leçon ne correspond, la leçon est laissée entière et signalée.

Les plans qui ont déjà un ordre de service ne sont pas modifiés lors de leur planification. Pour changer le découpage enregistré, personnalisez un autre plan et cliquez sur **Remplacer le découpage enregistré pour Élémentaire** (à nouveau nommé d'après votre type de plan). Pour arrêter le découpage, ouvrez la boîte de dialogue **Modifier** du type de plan et cliquez sur **Effacer** à côté de **Découpage des leçons**.

## Guides du responsable GO! Curriculum {#go-curriculum-leader-guides}

Lorsque vous planifiez une leçon GO! Curriculum, l'ordre de service du plan est construit à partir du guide du responsable **Grand groupe** de la leçon : chaque partie du guide devient une section, et chaque étape qu'elle contient est listée avec son type (par exemple dire, faire, jouer ou note) et son texte. Les étapes qui lisent une vidéo ou un autre média portent ce fichier avec elles, afin qu'il soit lu dans l'ordre. (Une leçon sans guide de Grand groupe se rabat sur une simple liste de ses fichiers multimédias.)

Chaque série qui comporte du matériel pour petits groupes commence aussi par un dossier **Guides des petits groupes**. Ouvrez-le et choisissez une leçon pour planifier le guide **Petits groupes** de cette leçon, nommé « Nom de la leçon - Petits groupes » -- utile pour un type de plan distinct destiné aux petits groupes. Les guides des petits groupes comportent surtout des étapes de discussion et ne contiennent généralement aucun média. Comme le dossier est listé en premier, la planification en lot d'une série à partir de l'une de ses leçons ne le reprend jamais.
## Appliquer un plan annuel {#apply-a-year-plan}

Si un éditeur de programme a publié un plan annuel sur Lessons.church, vous pouvez charger toute la séquence dans ce type de plan en une seule étape :

1. Cliquez sur **Planifier une leçon → Appliquer un plan annuel**
2. Choisissez le plan annuel publié
3. Si le plan est ancré au calendrier (par exemple Ark Kids), choisissez l'**année cible**. Les études de Pâques et de Noël tombent aux dates de cette année. Ajustez les dates de première et de dernière classe si vous ne planifiez qu'une partie de l'année
4. Si le plan n'est pas ancré au calendrier, définissez la date de la première classe (la semaine 1 tombe à cette date ; les semaines suivantes sont espacées de sept jours) et le nombre de semaines à rédiger (12, 24, 44 ou 52)
5. Copiez facultativement les postes de bénévoles du plan précédent
6. Prévisualisez la liste. Décochez toute semaine que vous ne voulez pas -- les leçons suivantes de cette période passent alors au prochain dimanche libre au lieu de laisser un trou. Les dates qui ont déjà un plan sont sautées de la même façon pour les plans ancrés au calendrier
7. Enregistrez. Chaque semaine devient un plan de service que vous pouvez modifier comme d'habitude -- changer la leçon, les bénévoles ou la date -- et FreePlay jouera ce qui se trouve dans le plan de la semaine

:::tip
**Anticipez** -- Vous pouvez planifier plusieurs semaines de leçons à la fois afin que votre équipe puisse se préparer à l'avance. Utilisez la liste des leçons passées dans la vue du plan pour éviter de répéter accidentellement un contenu.
:::

## Personnaliser le contenu des leçons {#customizing-lesson-content}

Une fois une leçon planifiée, vous pouvez l'adapter à votre classe : retirer les sections qui ne s'appliquent pas, masquer les rôles que votre salle n'utilise pas, ou réordonner le contenu selon le déroulement que vous préférez. Les personnalisations peuvent être enregistrées pour une seule classe ou appliquées à toutes les classes de votre église.

Voir le guide [Personnaliser les leçons](/docs/lessons-church/customization/customizing-lessons) pour des instructions pas à pas.

## Jouer les leçons sur le téléviseur d'une classe avec FreePlay {#playing-lessons-on-a-classroom-tv-with-freeplay}

Planifier une leçon dans B1 Admin se combine parfaitement avec **[FreePlay](/docs/freeplay/)** -- le lecteur multimédia gratuit de ChurchApps pour les téléviseurs de classe et les Fire Stick. Une fois votre plan configuré, FreePlay peut récupérer le contenu de la leçon directement depuis Lessons.church et le jouer en plein écran dans la classe. Votre enseignant contrôle le rythme avec une télécommande de téléviseur, en passant d'une vidéo ou d'une diapositive à l'autre au fil de la leçon.

Vos bénévoles voient ainsi le plan sur leur téléphone pendant que le contenu s'affiche sur le téléviseur de la salle -- aucune configuration supplémentaire, aucune clé USB, aucune précipitation de dernière minute.

[Découvrez comment connecter FreePlay à un fournisseur de contenu →](/docs/freeplay/content-providers/connecting-providers)

## Votre fournisseur de programme n'apparaît pas ? {#dont-see-your-curriculum-provider}

La liste des fournisseurs disponibles s'allonge. Si votre église utilise un fournisseur de programme qui n'apparaît pas encore dans B1 Admin, contactez-nous et nous travaillerons à son ajout.

N'hésitez pas à copier et à envoyer directement le message ci-dessous à votre fournisseur de programme -- une fois qu'il nous aura contactés, nous mettrons en place l'intégration :

---

> **Objet : Demande d'intégration ChurchApps**
>
> Bonjour [équipe du fournisseur de programme],
>
> Nous aimons votre programme et l'utilisons chaque semaine avec nos enfants. Nous utilisons aussi ChurchApps pour gérer nos bénévoles et nos plans de service, et nous utilisons FreePlay (freeplay.church) pour diffuser le contenu des leçons directement sur les téléviseurs de nos classes. Cela a changé la donne pour nos enseignants.
>
> Pour l'instant, nous devons gérer votre programme séparément, mais si vous étiez intégrés à ChurchApps, nous pourrions planifier vos leçons directement dans nos plans de service et les jouer avec FreePlay sur les écrans de nos classes -- sans quitter les outils que nous utilisons déjà.
>
> ChurchApps fonctionne déjà avec plusieurs fournisseurs de programmes, et son équipe est prête à travailler avec vous également. Pourriez-vous contacter son équipe à **support@churchapps.org** pour lancer la discussion ? Nous serions ravis que cela se concrétise !
>
> Merci !

---

## Articles connexes {#related-articles}

- [Plans de service](./plans.md)
- [Ordre de service](./service-order.md)
- [Personnaliser les leçons](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay -- Jouer des leçons sur le téléviseur d'une classe](/docs/freeplay/content-providers/playing-content)
- [Guide de planification de Lessons.church](/docs/lessons-church/classrooms/scheduling-lessons)
- [Enseigner depuis l'application B1](/docs/lessons-church/presenting/b1-teacher-view)
- [Pages de classe, flux et groupes B1](/docs/lessons-church/classrooms/sharing-and-feeds)
