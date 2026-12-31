---
title: "Flux de travail"
description: "Créez des tableaux de type Kanban dans B1 Admin pour faire progresser les personnes à travers les étapes de suivi, avec des courriels, des textos et des déclencheurs automatiques qui ajoutent les personnes automatiquement."
---

# Flux de travail

<div class="article-intro">

Les flux de travail font progresser les personnes à travers une série d'étapes sur un tableau visuel. Chaque personne devient une carte qui passe d'une étape à la suivante -- du suivi d'un premier visiteur à un processus d'adhésion, en passant par un remerciement pour un premier don, ou tout autre cas où vous devez suivre de nombreuses personnes à travers les mêmes étapes. Une étape peut demander à un bénévole de faire quelque chose (passer un appel, avoir une conversation) **et** exécuter elle-même des actions automatisées -- envoyer un courriel ou un texto, attendre quelques jours, ajouter la personne à un groupe -- de sorte que les flux de travail prennent en charge à la fois le suivi humain et les tâches répétitives qui l'entourent. Les flux de travail étendent les [tâches](./tasks.md) en un tableau Kanban glisser-déposer afin que personne ne passe à travers les mailles du filet.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Assurez-vous que les personnes que vous souhaitez suivre existent dans B1 Admin
- Familiarisez-vous avec le fonctionnement des [tâches](./tasks.md), puisque chaque carte d'un tableau est une tâche
- Pour utiliser l'action **Envoyer un courriel**, créez d'abord les modèles de courriel que vous souhaitez envoyer (gérés sous **Paramètres → Modèles de courriel**)
- Pour utiliser l'action **Envoyer un texto**, connectez d'abord un [fournisseur de messagerie texte](../settings/church-settings.md#texting)
- Vous devez disposer de l'autorisation Tâches appropriée. Consulter, modifier des cartes et gérer les flux de travail sont des niveaux d'autorisation distincts (voir [Rôles et autorisations](../settings/roles-permissions.md))

</div>

## Consulter les flux de travail

Ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Service**, puis cliquez sur **Flux de travail**. Vos flux de travail sont affichés dans un tableau indiquant la **Catégorie** et l'**État** de chacun (**Actif** ou **Inactif**). Si vous utilisez des catégories, des onglets au-dessus de la liste vous permettent de la filtrer par catégorie. Cliquez sur un flux de travail pour ouvrir son tableau.

## Créer un flux de travail

1. Sur la page Flux de travail, cliquez sur **Ajouter un flux de travail**.
2. Choisissez comment commencer :
   - **Flux de travail vierge** -- partez de zéro et créez vos propres étapes.
   - **À partir d'un modèle** -- partez d'un ensemble d'étapes prêtes à l'emploi que vous pouvez modifier. Les modèles intégrés comprennent :
     - **Suivi d'un nouveau visiteur** -- Envoyer un courriel de bienvenue → Appel téléphonique personnel → Inviter à l'étape suivante → Connecté
     - **Cours d'adhésion** -- Exprimer son intérêt → S'inscrire au cours → Assister au cours → Terminer l'adhésion
     - **Remerciement pour un premier don** -- Envoyer une note de remerciement → Partager l'impact du don → Intendance
     - **Confirmation d'affectation au service** -- Demander et attendre une réponse → Appeler le bénévole pour une demande sans réponse (voir [Confirmations d'affectation au service](#serving-assignment-confirmations))

   La création des étapes d'un modèle peut prendre un moment. Pendant ce temps, le bouton **Ajouter un flux de travail** affiche **Création...** et ne peut pas être cliqué à nouveau, ce qui évite les doublons. Si quelque chose ne fonctionne pas, la page affiche *« Le flux de travail n'a pas pu être créé. Veuillez réessayer. »*
3. Donnez un **Nom** au flux de travail.
4. Vous pouvez éventuellement attribuer une **Catégorie** pour regrouper les flux de travail apparentés. Choisissez **+ Ajouter une catégorie** au bas de la liste déroulante pour en créer une immédiatement (saisissez le **Nom de la nouvelle catégorie** et cliquez sur la coche), ou cliquez sur le crayon à côté d'une catégorie existante dans la liste pour la renommer. Les flux de travail sans catégorie sont listés sous **Non catégorisé**.
   Pour un flux de travail vierge, vous choisissez également sa **Finalité du flux de travail** : **Suivi des personnes** (le cas habituel) ou **Confirmation d'affectation au service**. La finalité ne peut pas être modifiée après la création du flux de travail.
5. Laissez le flux de travail **Actif** pour que des personnes puissent y être ajoutées, ou définissez-le comme **Inactif** pour le masquer des listes d'ajout à un flux de travail.
6. Cliquez sur **Enregistrer**.

:::tip
Utilisez le bouton **Dupliquer** dans la liste des flux de travail pour copier un flux de travail existant -- y compris ses étapes, ses actions automatisées et son acheminement -- comme point de départ d'un nouveau flux de travail.
:::

## Construire le tableau avec des étapes {#building-the-board-with-steps}

Chaque tableau de flux de travail est composé d'**étapes**, affichées sous forme de colonnes de gauche à droite. Ouvrez un flux de travail et utilisez **Ajouter une étape** pour créer chaque phase de votre processus.

Lorsque vous ajoutez ou modifiez une étape, vous pouvez configurer :

- **Nom de l'étape** -- l'en-tête de la colonne (par exemple « Appel de bienvenue » ou « En attente d'inscription »).
- **Instructions** -- indications facultatives pour la personne qui traite la carte, comme un script téléphonique ou une liste de contrôle. Elles apparaissent en haut de chaque carte de cette étape (voir [Utiliser le tableau](#working-the-board)). Laissez vide si vous n'en voulez pas. La duplication d'un flux de travail copie les instructions de chaque étape.
- **Échéance (en jours)** -- définit automatiquement une date d'échéance lorsqu'une carte entre dans cette étape. Les cartes dont la date d'échéance est dépassée sont signalées comme **En retard**.
- **Responsable par défaut** -- la personne ou le groupe auquel les nouvelles cartes de cette étape sont automatiquement assignées. Lorsque le responsable par défaut est une personne, elle reçoit une notification et un [courriel](#assignment-emails) indiquant qu'une carte lui a été assignée.
- **Actions automatisées** -- ce que le système fait de lui-même lorsqu'une carte arrive (voir ci-dessous).
- **Acheminement** -- la destination de la carte lorsqu'elle quitte l'étape (voir [Acheminement](#routing-cards-with-outcomes-and-conditions)).

Faites glisser les colonnes d'étapes pour les mettre dans l'ordre de votre processus. L'ordre définit également le chemin par défaut emprunté par une carte lorsqu'aucun autre acheminement ne s'applique.

:::info
Enregistrez d'abord une nouvelle étape. Les actions automatisées et l'acheminement sont rattachés à l'étape, donc l'éditeur ne déverrouille ces sections qu'une fois l'étape créée.
:::

## Actions automatisées

Chaque étape peut comporter une liste d'**actions automatisées** qui s'exécutent d'elles-mêmes au moment où une carte **entre** dans l'étape -- avant que quiconque n'y touche. C'est ainsi qu'une étape à la fois sollicite un bénévole *et* prend en charge les tâches courantes entourant le suivi.

Dans l'éditeur d'étape, ouvrez **Actions automatisées**, cliquez sur **Ajouter une action**, choisissez un type et remplissez ses paramètres. Ajoutez autant d'actions que nécessaire ; elles s'exécutent **de haut en bas, dans l'ordre**. Cliquez sur **Enregistrer** pour l'étape afin d'enregistrer l'étape et toutes ses actions ensemble. La suppression d'une action avec son icône de corbeille prend effet immédiatement.

| Action | Ce qu'elle fait |
|---|---|
| **Attendre** | Met la carte en pause pendant un nombre de jours avant de continuer (voir ci-dessous). |
| **Envoyer un courriel** | Envoie à la personne un modèle de courriel que vous choisissez. Vous pouvez remplacer l'objet. |
| **Envoyer un texto** | Envoie à la personne un message que vous rédigez, via le [fournisseur de messagerie texte](../settings/church-settings.md#texting) de votre église. |
| **Ajouter à un groupe** | Ajoute la personne à un [groupe](../groups/index.md) que vous choisissez. |
| **Retirer d'un groupe** | Retire la personne d'un groupe que vous choisissez. |
| **Enregistrer la présence** | Marque la personne présente au moment de service en cours d'un groupe (voir ci-dessous). |
| **Ajouter à un flux de travail** | Démarre la personne sur un autre flux de travail -- utile pour passer d'un processus à l'autre. |
| **Ajouter une note** | Enregistre une note dans l'historique de la carte. |
| **Définir un champ** | Met à jour un champ de la fiche de la personne : un champ intégré ou l'un des [champs personnalisés](../settings/custom-fields.md) de votre église (voir [Définir un champ](#setting-a-field)). |
| **Appeler un webhook** | Envoie les détails de la carte à une adresse web (URL) que vous fournissez, pour la connexion à d'autres systèmes (voir [Appeler un webhook](#calling-a-webhook)). |
| **Créer une tâche** | Crée une [tâche](./tasks.md) avec le **Titre de la tâche** et la description facultative que vous saisissez, assignée à la personne de votre choix. Renseignez **Échéance de la tâche (en jours)** pour lui donner une date d'échéance. |
| **Notifier une personne** | Envoie à un membre du personnel ou à un bénévole que vous choisissez un courriel et une notification B1 concernant la carte (voir ci-dessous). |

Certaines actions exigent aussi l'autorisation de faire manuellement la même chose. La liste des types d'action ne présente pas celles que vous ne pouvez pas ajouter :

| Action | Autorisation également requise |
|---|---|
| **Envoyer un courriel**, **Ajouter au groupe**, **Retirer du groupe** | **Modifier les membres du groupe** |
| **Envoyer un texto** | **Envoyer des textos** |
| **Enregistrer les présences** | **Modifier les présences** ou **Checkin** |
| **Appeler un webhook** | **Modifier les paramètres de l'église** |
| **Définir un champ** | L'autorisation de modification propre au champ, s'il en a une |

Vous pouvez encore enregistrer une étape qui contient déjà l'une de ces actions, tant que vous ne modifiez pas cette action. Pour dupliquer un flux de travail, vous avez besoin de l'autorisation pour chaque action qu'il contient.

Le tableau des actions suit l'ordre de la liste des types d'action. Une nouvelle action commence par **Attendre** jusqu'à ce que vous choisissiez un autre type. Les flux de travail de [confirmation d'affectation au service](#serving-assignment-confirmations) proposent une liste légèrement différente, avec **Envoyer une demande de service** à la place de **Envoyer un courriel**, **Envoyer un texto** et **Ajouter à un flux de travail**.

Une fois toutes les actions d'une étape terminées, la carte **reste sur cette étape** pour qu'une personne puisse la traiter -- sauf si l'étape comporte un acheminement automatique qui la fait avancer (voir [Étapes entièrement automatisées](#fully-automated-steps)).

:::info
Les actions automatisées ne s'exécutent que lorsqu'une carte arrive par le flux normal -- lorsqu'elle est ajoutée pour la première fois, lorsqu'un résultat ou un acheminement automatique la fait entrer, ou après la fin d'une attente. Elles **ne** se réexécutent **pas** lorsqu'un membre du personnel fait glisser manuellement une carte vers l'étape ou la renvoie, de sorte qu'une personne ne reçoit pas deux fois le même courriel.
:::

### Envoyer un courriel {#sending-email}

Choisissez **Envoyer un courriel**, sélectionnez l'un de vos modèles de courriel et, si vous le souhaitez, saisissez un objet personnalisé. Lorsqu'une carte entre dans l'étape, la personne reçoit ce courriel automatiquement. (Si la personne n'a pas d'adresse courriel enregistrée, l'étape ignore simplement cette action, sauf si vous activez le [repli vers le chef de famille](#head-of-household-fallback).) Les [champs de fusion](../settings/email-templates.md#merge-fields) du modèle, comme `{{firstName}}` ou `{{donorNumber}}`, sont remplacés par les renseignements propres à la personne. Si un déclencheur **Don · Créé** a lancé le flux de travail, les champs de don `{{amount}}`, `{{giftDate}}`, `{{fund}}` et `{{receipt}}` sont remplis à partir de ce don, même dans les étapes exécutées après une attente. Voir [Champs de fusion des dons](../settings/email-templates.md#gift-merge-fields).

Lorsque le courriel est envoyé, l'historique de la carte enregistre **Courriel envoyé**. S'il ne peut pas être envoyé -- par exemple parce que le courriel de votre église n'est pas encore approuvé ou que la limite quotidienne a été atteinte -- aucune entrée « Courriel envoyé » n'est ajoutée.

:::info
Les courriels de flux de travail ne sont envoyés qu'après l'approbation de votre église pour l'envoi de courriels de groupe, et ils comptent dans la limite quotidienne de courriels de votre église. Voir [Activer le courriel de groupe pour votre église](../groups/group-members.md#turning-on-group-email-for-your-church). L'action **Envoyer un courriel** vous avertit dans l'éditeur d'étape lorsque ces courriels ne seront pas envoyés : *« Le courriel de votre église n'a pas encore été approuvé... »* si l'approbation est en attente, ou *« Le courriel de votre église est suspendu... »* si des messages récents ont été rejetés ou signalés comme pourriel.
:::

### Enregistrer la présence

Choisissez **Enregistrer la présence** et cliquez sur **Choisir le groupe** pour sélectionner le groupe dont la présence doit être enregistrée. Lorsque l'action s'exécute, la personne est marquée présente pour le moment de service en cours de ce groupe -- exactement comme si elle s'était enregistrée. C'est utile avec un déclencheur qui ajoute les personnes au flux de travail à mesure qu'elles arrivent, afin qu'elles soient comptées sans enregistrement séparé.

- La présence est mesurée au moment où la carte a été **créée**, donc une **Attente** située plus tôt dans le flux de travail ne la fera pas dépasser le service.
- Seuls les moments de service comportant un jour et une heure de début sont pris en compte. Si aucun des moments de service du groupe n'est en cours à ce moment-là, rien n'est enregistré et l'historique de la carte indique **Aucun service planifié en cours -- présence non enregistrée**.
- Lorsque la présence est enregistrée, l'historique de la carte affiche **Présence enregistrée** suivi du nom du groupe. Relancer l'action pour le même service ne compte pas la personne une deuxième fois.

### Notifier une personne

Choisissez **Notifier une personne**, cliquez sur **Choisir une personne** et, si vous le souhaitez, saisissez un **Message**. Lorsqu'une carte entre dans l'étape, cette personne reçoit un courriel et une notification B1 contenant le nom de la personne figurant sur la carte, les noms du flux de travail et de l'étape, votre message et un lien pour ouvrir la carte. Utilisez-la pour prévenir un membre du personnel ou un responsable de ministère -- par exemple, *« Prévenir le pasteur lorsqu'une personne atteint l'étape Entretien d'adhésion. »* L'historique de la carte enregistre **Notifié** suivi du nom de la personne.

### Envoyer un texto {#sending-a-text}

Choisissez **Envoyer un texto** et saisissez le **Message texte** (jusqu'à 1 600 caractères). Si votre église a enregistré des [modèles de texte](../settings/email-templates.md), une liste **Partir d'un modèle** apparaît au-dessus de la zone de saisie. En en choisissant un, le texte du modèle est copié dans le message, et vous pouvez toujours le modifier. L'étape conserve sa propre copie, donc les modifications ultérieures du modèle ne changent pas l'étape. Lorsqu'une carte entre dans l'étape, la personne reçoit ce texto sur son téléphone mobile. Pour personnaliser le message, cliquez sur une puce sous la zone de message -- **Prénom**, **Nom**, **Nom d'affichage**, **Nom de l'église** ou **Numéro de donateur** -- pour insérer `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` ou `{{donorNumber}}` à l'emplacement de votre curseur. Chacun est remplacé par les renseignements de la personne lors de l'envoi du texto. Le **Numéro de donateur** est le numéro figurant sur la fiche de la personne ; il reste vide si la personne n'en a pas. Les puces **Montant**, **Date du don**, **Fonds** et **Reçu** insèrent les champs de don, qui ne se remplissent que lorsqu'un déclencheur **Don · Créé** a lancé le flux de travail. Par exemple : `Merci {{firstName}} pour votre don de {{amount}} au {{fund}} !`

- Si la personne n'a pas de téléphone mobile enregistré, aucun texto n'est envoyé et l'historique de la carte indique **Texto ignoré : aucun téléphone mobile**.
- Si la personne s'est désabonnée, aucun texto n'est envoyé et l'historique de la carte indique **Texto ignoré : désabonné**.
- Lorsque le texto est envoyé, l'historique de la carte indique **Texto envoyé**. Si l'envoi échoue -- par exemple parce qu'aucun fournisseur de messagerie texte n'est connecté ou que votre église n'a plus de crédits de messagerie texte -- l'échec est consigné dans l'historique de la carte et les autres actions de l'étape s'exécutent tout de même.

:::warning
Les textos sont envoyés via le [fournisseur de messagerie texte](../settings/church-settings.md#texting) propre à votre église. Si aucun fournisseur n'est connecté, l'éditeur d'action affiche *« Aucun fournisseur de messagerie texte n'est configuré »* et les textos ne seront pas envoyés. Avec WhatsApp, le texte est limité à environ 900 caractères et part dans un modèle approuvé par Meta. Voir [Envoi de messages WhatsApp](../settings/whatsapp.md#sending-messages).
:::

### Envoyer au chef de famille {#head-of-household-fallback}

Les enfants et les autres membres de la famille n'ont souvent ni adresse courriel ni téléphone mobile à eux, de sorte qu'un message d'anniversaire ou d'anniversaire de mariage ne leur parviendrait jamais. **Envoyer un courriel** et **Envoyer un texto** comportent chacun une case à cocher, **Si la personne n'a ni courriel ni mobile, envoyer au chef de famille**. Elle est désactivée par défaut.

Lorsqu'elle est activée et que la personne figurant sur la carte n'a **ni** adresse courriel **ni** téléphone mobile, le courriel ou le texto est envoyé à la personne marquée **Chef** dans son foyer. Les champs de fusion comme `{{firstName}}` utilisent toujours le nom du membre de la famille, de sorte que le message semble lui être destiné.

- L'historique de la carte enregistre **Courriel envoyé au chef de famille** ou **Texto envoyé au chef de famille**, suivi du nom du chef.
- Si la personne a une adresse courriel mais pas de téléphone mobile (ou l'inverse), rien ne change : elle reçoit ce qu'elle peut recevoir, et l'autre action est ignorée comme d'habitude.
- Si le foyer n'a pas de chef, ou si le chef n'a pas d'adresse courriel (pour le courriel) ou de téléphone mobile (pour le texto), l'historique de la carte enregistre **Courriel ignoré : aucune adresse courriel** ou **Texto ignoré : aucun téléphone mobile**. Un chef qui s'est désabonné des textos est ignoré avec **Texto ignoré : désabonné**.
- La carte du chef de famille ne bascule jamais vers quelqu'un d'autre.

Ce paramètre s'applique action par action : vous pouvez l'activer pour un message d'anniversaire et le laisser désactivé pour les messages destinés uniquement à la personne, comme un remerciement pour un don.

### Définir un champ {#setting-a-field}

Choisissez **Définir un champ**, sélectionnez le **Champ**, puis saisissez la **Valeur** à enregistrer sur la fiche de la personne de la carte.

- Les **champs intégrés** sont listés en premier, sous leur nom enregistré : `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` et `zip`. Tout ce que vous saisissez dans **Valeur** est enregistré tel quel ; utilisez donc l'orthographe que B1 utilise (par exemple *Member* ou *Regular Attendee*).
- Les **champs personnalisés** viennent après les champs intégrés et sont listés par leur nom. Lorsque votre église a des champs personnalisés, la liste est divisée sous les titres **Champs de personne** et **Champs personnalisés**. La saisie **Valeur** correspond au type du champ : une liste des options pour les choix multiples, **Oui** ou **Non** pour Oui/Non, un sélecteur de date pour les dates, une case de nombre pour les nombres entiers et décimaux, et une zone de texte pour le texte libre.

Passer d'un champ personnalisé à un autre, ou en sortir, efface la valeur, car la valeur d'un champ personnalisé ne convient qu'à son propre type. Lorsque l'action s'exécute, l'historique de la carte enregistre **Défini** suivi du champ : le nom d'un champ personnalisé ou le nom enregistré d'un champ intégré.

Si un champ personnalisé est supprimé alors qu'une action l'utilise encore, l'éditeur d'étape affiche *Ce champ personnalisé n'existe plus, donc rien ne sera défini. Choisissez un autre champ.* Tant que vous ne choisissez pas un autre champ, l'action échoue à chaque exécution. L'échec est consigné dans l'historique de la carte et les autres actions de l'étape s'exécutent tout de même.

### Appeler un webhook {#calling-a-webhook}

Choisissez **Appeler un webhook** et collez l'adresse de l'autre système dans **URL du webhook (https)**. Lorsqu'une carte entre dans l'étape, B1 envoie une requête HTTP `POST` unique à cette adresse, avec un en-tête `Content-Type: application/json` et ce corps JSON :

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` et `stepId` identifient la carte et l'étape sur laquelle elle se trouve. `personId` et `personName` sont l'identifiant et le nom de la personne concernée par la carte. (Sur la rare carte qui concerne autre chose, comme le groupe d'un déclencheur **Groupe · Créé**, ils contiennent l'identifiant et le nom de cet enregistrement.) Ces cinq champs sont tout ce que B1 envoie.

:::warning
Cette requête **n'est pas signée**. Elle ne contient ni en-tête de signature ni secret partagé, de sorte que le système récepteur ne peut pas prouver que l'appel provient de B1. Si vous avez besoin d'une livraison signée et relancée en cas d'échec, créez plutôt un webhook sous **Paramètres → Développeur → Webhooks**. Voir [Paramètres du développeur](../integrations/developer-settings.md#webhooks). Ces webhooks se déclenchent lorsque des enregistrements changent dans B1 (une personne est ajoutée, un formulaire est soumis, etc.), et non lorsqu'une carte entre dans une étape.
:::

- L'adresse doit commencer par `https` et être accessible depuis Internet public. B1 n'appellera pas `localhost`, les noms d'hôte se terminant par `.local` ou `.internal`, ni aucune adresse qui correspond à une IP privée, de bouclage, de liaison locale ou de métadonnées cloud. Une adresse qui échoue à cette vérification est ignorée : rien n'est envoyé et rien n'est ajouté à l'historique de la carte.
- B1 envoie la requête une seule fois et attend jusqu'à 10 secondes qu'elle se termine. Elle ne suit pas les redirections et ne réessaie pas.
- Lorsque la requête se termine, l'historique de la carte enregistre **Webhook envoyé**, quel que soit le code de statut renvoyé par l'autre système. Si la requête ne peut pas être menée à terme (par exemple si la connexion échoue ou expire), l'échec est consigné dans l'historique de la carte et les autres actions de l'étape s'exécutent tout de même.

### Attendre quelques jours (séquences de relance)

L'action **Attendre** maintient une carte pendant le nombre de jours que vous définissez. Pendant l'attente, la carte apparaît comme **Reportée**. B1 vérifie les attentes terminées toutes les 30 minutes ; une carte reprend donc dans la demi-heure suivant la fin de son attente. Lorsque l'attente est terminée :

1. Toutes les **actions restantes de la même étape** s'exécutent -- vous pouvez ainsi construire une relance du type **Envoyer un courriel → Attendre 3 jours → Envoyer un courriel de rappel**.
2. Ensuite, si l'étape comporte un acheminement automatique, la carte avance ; sinon elle reste sur l'étape pour qu'une personne la prenne en charge.

:::tip
Une **Attente** en tout début d'étape est un moyen simple de « retenir » une carte avant qu'elle ne soit présentée à un bénévole -- par exemple, *Attendre 7 jours, puis un coach prend contact*.
:::

## Ajouter des personnes comme cartes

Il existe plusieurs façons de placer des personnes sur un tableau :

- **Depuis le tableau** -- Cliquez sur **Ajouter une carte** au bas d'une colonne d'étape et choisissez une personne. La recherche de personnes commence dès que vous tapez. Si aucune personne ne correspond et que vous êtes autorisé à modifier les personnes, la recherche affiche **Aucun enregistrement trouvé** avec un lien **Ajouter une nouvelle personne**, afin que vous puissiez créer la personne et ajouter sa carte en une seule étape. Vous pouvez aussi choisir un groupe, et chaque membre de ce groupe est ajouté comme carte.
- **Depuis la fiche d'une personne** -- Utilisez **Ajouter à un flux de travail** sur la page d'une personne pour la placer sur un flux de travail.
- **Depuis la recherche de personnes** -- Sélectionnez plusieurs personnes et utilisez l'action groupée **Ajouter à un flux de travail** pour toutes les ajouter en une fois.
- **Automatiquement avec un déclencheur** -- Ajoutez des personnes lorsqu'un événement se produit, comme la soumission d'un formulaire ou un premier don (voir [Déclencheurs](#triggers) ci-dessous).

Ajouter quelqu'un à la main, ou avec une action d'étape **Ajouter à un flux de travail**, ne lui donne jamais une seconde carte ouverte sur le même flux de travail. Si elle a déjà une carte ouverte, elle est ignorée (lors d'un ajout groupé, seules les personnes qui n'en ont pas reçoivent une nouvelle carte). Une fois leur carte fermée, vous pouvez les ajouter à nouveau. Les déclencheurs suivent plutôt leur propre paramètre **Une seule fois par personne**.

## Utiliser le tableau {#working-the-board}

Ouvrez un flux de travail pour voir son tableau. Chaque carte affiche le nom de la personne, la personne à qui elle est assignée, et une pastille d'échéance ou d'état (**En retard** ou **Reportée**). Une colonne d'étape affiche aussi de petits badges pour les actions automatisées qu'elle exécute, et des annotations pour son acheminement, ce qui vous donne un aperçu immédiat de la circulation des cartes. Dans chaque colonne, la carte arrivée le plus récemment dans l'étape se trouve en haut.

Une fois le tableau rempli de cartes, deux menus au-dessus changent ce que vous voyez :

- Le menu de tri -- **Plus récent en premier** (par défaut), **Plus ancien en premier**, **Prénom** ou **Nom**. Le tri s'applique dans chaque colonne.
- Le filtre par responsable -- **Toutes les cartes** (par défaut), **Mes cartes** (cartes qui vous sont assignées), **Non assignées**, ou une personne ou un groupe ayant des cartes sur ce tableau. Modifier ce filtre désélectionne les cartes que vous aviez sélectionnées.

- **Déplacer une carte** -- Faites glisser une carte d'une colonne à la suivante à mesure que la personne progresse.
- **Ouvrir une carte** -- Double-cliquez sur une carte (ou cliquez dessus) pour ouvrir son tiroir de détails, où vous pouvez changer d'étape, la réassigner, ajouter des notes et consulter ce qui s'est déjà passé.

Si l'étape de la carte comporte des [instructions](#building-the-board-with-steps), elles apparaissent dans une zone grisée en haut du tiroir, afin que la personne qui a la carte sache quoi faire à cette étape. Une carte ajoutée par un [déclencheur](#triggers) affiche aussi **Ajouté par le déclencheur :** suivi du nom du déclencheur.

Depuis le tiroir de la carte, vous pouvez :

- **Assigner** la carte à une autre personne ou un autre groupe. Lorsque le nouveau responsable est une personne, elle reçoit une notification et un [courriel](#assignment-emails), sauf si vous vous l'assignez à vous-même.
- **Reporter** la carte de 1 jour, 3 jours ou 1 semaine pour masquer temporairement sa date d'échéance, ou choisir **Choisir une date…** et sélectionner un jour dans la fenêtre **Reporter jusqu'au** (demain ou plus tard), puis cliquer sur **Reporter**. La carte réapparaît au début de ce jour.
- **Renvoyer** à l'étape précédente ou **Passer** à l'étape suivante.
- **Épingler l'assignation** -- conserver le même responsable sur la carte même lorsqu'elle passe d'une étape à l'autre. Par défaut, déplacer une carte vers une nouvelle étape la réassigne au responsable par défaut de cette étape ; l'épingler garde la personne actuelle responsable tout au long du processus.
- **Terminer** la carte pour la clore, ou choisir un bouton **Résultat** si l'étape a des résultats configurés (voir [Acheminement](#routing-cards-with-outcomes-and-conditions)).
- **Retirer la carte** -- Retirez une carte du tableau sans la terminer, par exemple lorsqu'une personne a été ajoutée par erreur. Après confirmation, la carte est fermée et retirée de la liste de tout le monde. Aucun résultat, acheminement ni action d'étape ne s'exécute, et son historique est conservé avec une entrée **Retirée**. Pour une carte de [confirmation d'affectation au service](#serving-assignment-confirmations), la retirer ferme la demande de la même façon.
- **Ajouter des notes** et consulter l'**Activité** de la carte -- un journal des actions automatisées exécutées (courriels envoyés, attentes, etc.), chacune avec la date et l'heure de son exécution.

Pour une carte concernant une personne, le tiroir affiche aussi le téléphone mobile et l'adresse courriel de cette personne sous forme de liens sur lesquels vous pouvez cliquer pour lui téléphoner ou lui écrire, ainsi qu'un lien **Voir le profil** si vous êtes autorisé à consulter les personnes. La personne à qui la carte est assignée voit le téléphone et le courriel même sans accès aux Personnes. Si vous pouvez modifier les membres d'un groupe, cliquer sur l'adresse courriel ouvre la fenêtre **Courriel**, où vous pouvez charger un modèle enregistré et envoyer depuis B1 (voir [Envoyer un courriel à une personne](../people/adding-people.md#emailing-a-person)) ; sinon, elle ouvre votre propre application de messagerie.

Les notes sont enregistrées avec la carte. Toute personne qui peut ouvrir la carte -- y compris la personne ou le groupe auquel elle est assignée -- peut lire les notes et ajouter les siennes. Les personnes qui ne peuvent pas ouvrir la carte ne voient pas ses notes. Lorsqu'une personne ajoute une note, la personne à qui la carte est assignée (ou tous les membres du groupe assigné) est avertie, ainsi que toute personne ayant déjà écrit une note sur la carte. L'auteur de la note n'est pas averti.

### Courriels d'assignation {#assignment-emails}

Lorsqu'une carte est assignée à une personne, B1 lui envoie immédiatement un courriel. Ce courriel indique à qui concerne la carte, le flux de travail et l'étape, les dates de création et d'échéance, et la personne à qui elle est assignée. Son bouton **Ouvrir la carte** ouvre la carte dans l'application web mobile B1. Voir [Mes tâches](../../b1-church/getting-started/my-tasks.md).

Les personnes qui ont désactivé les courriels pour **Tâches et suivis** dans leurs [préférences de notification](../../b1-church/getting-started/notification-preferences.md) ne reçoivent pas ce courriel. Les cartes assignées à un groupe n'en envoient pas.

### Actions groupées

Cochez les cases de plusieurs cartes pour agir sur elles ensemble. Pour sélectionner toutes les cartes d'une étape d'un seul coup, cochez la case **Tout sélectionner** dans l'en-tête de la colonne de cette étape ; cochez-la à nouveau pour tout désélectionner. Une barre d'outils apparaît vous permettant de **Terminer**, **Reporter** (y compris **Choisir une date…**), **Assigner** (réassigner) ou **Déplacer vers…** une autre étape pour toutes les cartes sélectionnées à la fois.

## Acheminer les cartes avec des résultats et des conditions {#routing-cards-with-outcomes-and-conditions}

L'acheminement détermine où va une carte lorsqu'elle quitte une étape. Ouvrez l'éditeur d'une étape pour configurer deux types d'acheminement.

### Boutons de résultat

Les résultats sont des boutons affichés dans le tiroir de la carte lorsque vous terminez une carte à cette étape. Au lieu d'un seul bouton **Terminer**, vous pouvez proposer des choix comme « A rejoint un groupe » ou « Pas intéressé ». Chaque résultat peut :

- Envoyer la carte à **une autre étape** de ce flux de travail,
- **Transférer la carte** à un flux de travail différent, ou
- **Fermer** la carte.

Cela permet à une seule décision d'orienter la personne vers différents chemins.

### Acheminement automatique (conditionnel) {#automatic-routing-conditional}

Les routes automatiques font avancer une carte **dès qu'elle entre dans une étape** (et après la fin de ses actions automatisées), sans que personne ne clique, si la personne correspond à un ensemble de conditions. Ajoutez une route, choisissez l'étape cible et définissez une ou plusieurs **conditions** (par exemple le campus, l'âge ou l'état d'adhésion d'une personne). Les champs texte peuvent être comparés de façon exacte ou avec **contient**, **commence par** ou **se termine par**. Une route sans condition correspond à tout le monde.

Les conditions de date (Date du jour, Date de naissance ou Date d'anniversaire de mariage) peuvent comparer la date complète ou seulement une partie -- le jour de la semaine, le **Jour du mois**, le **Mois** ou le nombre d'années écoulées. Pour la date de naissance ou d'anniversaire de mariage d'une personne, **Jour du mois** propose une option relative **Aujourd'hui**, de sorte qu'une condition comme *Date de naissance · Jour du mois = Aujourd'hui* correspond aux personnes dont l'anniversaire tombe le jour du mois actuel. **Mois** propose **Mois précédent**, **Mois en cours** et **Mois suivant**. Les valeurs relatives de ce type sont calculées selon le fuseau horaire de votre église, afin qu'elles correspondent au jour du calendrier de votre église et non à celui du serveur.

Le groupe de conditions **Dons** comporte **Donneur régulier ayant cessé**, qui repère les personnes qui donnaient régulièrement puis ont cessé. Définissez trois nombres : *A donné au moins* **3** *fois sur les* **12** *dernières semaines, puis rien au cours des* **3** *dernières semaines* (ce sont les valeurs par défaut). Les semaines sont comptées à rebours à partir d'aujourd'hui, selon le fuseau horaire de votre église, et un don remboursé ne compte pas. Cette condition est surtout utile avec un [déclencheur planifié](#schedule-triggers) -- par exemple une règle hebdomadaire qui ajoute les donneurs ayant cessé à un tableau de suivi pastoral. La condition ne tient compte que des dates de dons, jamais des montants, et les cartes et alertes n'affichent jamais de montants. Comme elle révèle qui a cessé de donner, seules les personnes autorisées à consulter les dons voient cette option et peuvent l'ajouter, la modifier ou la retirer.

Si les conditions d'une route ne peuvent pas être vérifiées pour une raison quelconque, cette route est considérée comme ne correspondant pas. La carte reste sur l'étape (ou suit une autre route qui correspond) au lieu de rester bloquée.

:::info
Sur le tableau, chaque colonne d'étape affiche de petites annotations décrivant son acheminement -- par exemple un libellé de résultat ou « si correspond » suivi d'une flèche vers l'étape ou le flux de travail de destination.
:::

## Étapes entièrement automatisées {#fully-automated-steps}

Vous pouvez faire fonctionner une étape entièrement de manière autonome, sans que personne ne la traite. Donnez-lui ses **actions automatisées** et ajoutez une **route automatique** (sans conditions) pointant vers l'étape suivante. Lorsqu'une carte entre, les actions s'exécutent, puis la route la fait avancer immédiatement -- la carte traverse directement l'étape.

:::tip
Combinez cela avec **Attendre** : *Envoyer le courriel de bienvenue → Attendre 3 jours → avancer automatiquement vers l'étape « Appel personnel ».* Le courriel et le calendrier sont gérés pour vous, et un bénévole ne voit la carte que lorsque le moment du contact humain est venu.
:::

## Déclencheurs {#triggers}

Les déclencheurs ajoutent automatiquement des personnes à un flux de travail lorsqu'un événement se produit, de sorte que vous n'avez jamais à ajouter de cartes à la main. Sur un tableau de flux de travail, cliquez sur l'onglet **Déclencheurs**, puis sur **Ajouter un déclencheur**. Donnez un **Nom** au déclencheur (il apparaît sur chaque carte qu'il crée sous **Ajouté par le déclencheur :**), puis choisissez l'un des deux types à l'aide de la bascule en haut -- **Lorsque quelque chose se produit** ou **Selon un calendrier**. Le type ne peut plus être modifié une fois le déclencheur enregistré. Ajouter, modifier, suspendre et supprimer des déclencheurs nécessite l'autorisation de gérer les flux de travail (voir [Qui peut faire quoi](#who-can-do-what)).

### Déclencheurs d'événement

Ils se déclenchent dès qu'un enregistrement change dans B1. Sous **Lorsque ceci se produit**, choisissez l'événement :

| Événement | La carte concerne | Champs sur lesquels vous pouvez filtrer |
|---|---|---|
| **Personne · Créée** / **Personne · Modifiée** | la personne | **État d'adhésion**, **Genre**, **État civil** |
| **Don · Créé** | le donateur | **Montant**, **Mode de paiement**, **Premier don** (Oui/Non), **État d'adhésion du donateur**, **Fonds** |
| **Don récurrent · Créé** | le donateur | **Montant**, **Fonds**, **Fréquence** (**Hebdomadaire**, **Toutes les 2 semaines**, **Mensuelle**, **Trimestrielle**, **Annuelle**) |
| **Groupe · Membre ajouté** / **Groupe · Membre retiré** / **Groupe · Demande d'adhésion** | le membre | **Groupe**, **Nom du groupe** |
| **Groupe · Créé** | le groupe | **Nom du groupe**, **Catégorie** |
| **Formulaire · Soumis** | la personne concernée par le formulaire, ou sinon la personne connectée qui l'a soumis. Une soumission liée à personne reçoit une carte au nom de l'auteur ou du formulaire | **Formulaire**, **État d'adhésion de l'auteur** |
| **Enregistrement d'arrivée · Effectué** | la personne enregistrée | **Groupe**, **État d'adhésion** |
| **Événement · Inscription créée** / **Événement · Inscription annulée** | la personne inscrite | **Événement**, **État d'adhésion de l'inscrit** |
| **Liste · Membre ajouté** / **Liste · Membre retiré** | la personne | **Liste**, **Nom de la liste** |

Quelques exemples : ajouter toute personne dont l'état passe à *Visiteur* ou *Invité* (l'état attribué aux personnes qui s'inscrivent elles-mêmes) avec **Personne · Modifiée** ; ajouter un premier don ou un don important à un flux de remerciement avec **Don · Créé** ; remercier un donateur qui s'engage dans un don régulier avec **Don récurrent · Créé** (il se déclenche une seule fois, lorsque le don récurrent est mis en place pour la première fois, et non lorsqu'il est modifié ensuite) ; ou transformer un formulaire « Je suis nouveau » en suivi avec **Formulaire · Soumis**.

Un déclencheur **Don · Créé** démarre pour un don qui a un donateur et un paiement effectué :

- Un don **Anonyme** ne démarre rien. Si vous le modifiez ensuite et choisissez le donateur, le déclencheur démarre à ce moment-là.
- Un don en ligne encore en attente (un paiement par virement en attente de règlement) ou refusé ne démarre rien. Il démarre le déclencheur lorsque le paiement est effectué, y compris pour un don refusé puis réussi lors d'une nouvelle tentative.
- Pour un don réparti entre plusieurs fonds, **Fonds** *est* (ou *est l'un de*) correspond lorsqu'un des fonds du don correspond, **Fonds** *n'est pas* (ou *n'est pas l'un de*) ne correspond que si aucun de ses fonds ne correspond, et **Montant** compare le total du don, et non la part d'un seul fonds.

Sous **Seulement si**, ajoutez des conditions pour que seuls les enregistrements correspondants démarrent une carte. Chaque ligne de condition comporte un **Champ**, un **Opérateur** et une **Valeur** : les champs texte proposent *est*, *n'est pas*, *contient*, *est l'un de* et *n'est pas l'un de* ; les nombres proposent *est*, *n'est pas*, *supérieur à*, *inférieur à*, *au moins* et *au plus* ; et les champs à choix comme Fonds, Groupe ou État d'adhésion proposent *est*, *n'est pas*, *est l'un de* et *n'est pas l'un de*, avec une liste déroulante des valeurs de votre église. Choisissez **Respecter TOUTES les conditions** ou **Respecter N'IMPORTE QUELLE condition** pour déterminer la façon dont plusieurs lignes se combinent. Sans aucune ligne, le déclencheur indique *« S'exécute pour chaque événement correspondant. »*

Ajouter un déclencheur **Don** ou **Don récurrent**, ou en faire pointer un vers un autre flux de travail, exige aussi l'autorisation de voir les dons, car chaque carte indique qui a donné.

### Déclencheurs planifiés {#schedule-triggers}

Ils s'exécutent de façon récurrente -- choisissez **Quotidien**, **Hebdomadaire**, **Mensuel** ou **Annuel** sous **Répétition** -- selon un ensemble de conditions. Utilisez-les pour des démarches liées au temps, comme *toutes les personnes dont l'anniversaire est aujourd'hui* (Date de naissance · Jour du mois = **Aujourd'hui**, avec le mois correspondant au **Mois en cours**) ou un suivi *mensuel*. Même sans **Une seule fois par personne**, un déclencheur planifié n'ajoute pas à nouveau la même personne au cours d'une même période de répétition (un jour, une semaine, un mois ou une année, selon sa fréquence d'exécution).

Les conditions planifiées utilisent le même éditeur de conditions que [l'acheminement automatique](#automatic-routing-conditional), y compris les conditions de date, de dons et d'attributs personnels. Enregistrez d'abord le déclencheur ; la zone **Conditions** propose alors **Ajouter une condition**, et chaque condition enregistrée apparaît sous forme de puce que vous pouvez retirer. Un déclencheur planifié sans condition ne correspond à personne, ajoutez donc toujours au moins une condition.

Les déclencheurs planifiés s'exécutent tôt chaque jour, dans le [fuseau horaire](../settings/church-settings.md#time-zone) de votre église, dans les deux heures suivant minuit. Une règle quotidienne pour les anniversaires ajoute donc les personnes le jour de leur anniversaire selon le calendrier local, et non la veille.

### Paramètres communs à tous les déclencheurs

- L'**Étape de départ** sur laquelle la nouvelle carte atterrit (par défaut **Première étape**).
- **Une seule fois par personne** -- afin que la même personne ne soit pas ajoutée deux fois au flux de travail par le déclencheur. Lorsque ce paramètre est activé, toute personne ayant déjà une carte sur ce flux de travail est ignorée. Il est activé par défaut pour tout nouveau déclencheur, sauf **Don · Créé**, pour lequel il est désactivé afin qu'un donateur soit remercié pour chaque don ; activez-le pour ce déclencheur dans le cas d'un flux de travail ponctuel, comme un accueil pour le premier don.
  - **Ajouter à nouveau après la fermeture de sa carte** -- apparaît lorsque **Une seule fois par personne** est activé. Cochez-le pour permettre au déclencheur d'ajouter à nouveau une personne une fois sa carte précédente sur ce flux de travail fermée. Une personne n'aura jamais deux cartes ouvertes sur le flux de travail en même temps. Utilisez ce paramètre pour des situations qui peuvent se répéter, comme un visiteur de retour ou un processus annuel.
- **Active** -- activer ou désactiver le déclencheur sans le supprimer.

:::tip
Associez un déclencheur **Formulaire · Soumis** au modèle **Suivi d'un nouveau visiteur** pour transformer votre formulaire « Carte de contact » ou « Je suis nouveau » en un pipeline de suivi automatique.
:::

### Gérer les déclencheurs

L'onglet **Déclencheurs** liste chaque déclencheur avec son événement (ou **Selon un calendrier · Hebdomadaire**, etc.) et un résumé de ses conditions, comme *Respecter TOUTES les conditions (2)*. Cliquez sur un déclencheur pour le modifier. Les icônes de chaque ligne vous permettent de :

- **Exécuter maintenant** -- appliquer le déclencheur aux personnes qui correspondent déjà, au lieu d'attendre le prochain événement. Pour un déclencheur planifié, cela exécute la règle immédiatement. Pour **Personne · Créée** ou **Personne · Modifiée**, cela vérifie toutes les personnes de votre annuaire par rapport aux conditions. Pour **Groupe · Membre ajouté** ou **Liste · Membre ajouté**, cela ajoute les membres actuels du groupe ou de la liste nommés dans une condition **Groupe** ou **Liste** (le déclencheur doit en avoir une). Les autres types d'événements ne peuvent pas être exécutés à la demande. Une fois terminé, un message indique *« Appliqué à 12 personnes ; 3 ignorées (déjà dans le flux de travail). »* Les règles **Une seule fois par personne** et de période de répétition s'appliquent toujours.
- **Suspendre l'automatisation** -- arrêter le déclencheur sans le supprimer. La suspension met également en attente les exécutions encore en cours, et la ligne affiche un badge **Suspendu**. **Reprendre l'automatisation** le réactive et permet aux exécutions en attente de continuer.
- L'icône de corbeille supprime le déclencheur. Les cartes qu'il a déjà créées restent sur le tableau, étiquetées *(déclencheur supprimé)*.

### Historique des exécutions

Sous la liste des déclencheurs, **Historique des exécutions** enregistre chaque fois qu'un déclencheur s'est activé, avec **Quand**, le **Déclencheur** concerné, la **Personne** concernée, un **État** et le nombre de **Tentatives** nécessaires. Cliquez sur **Actualiser** pour mettre la liste à jour. Les états sont :

- **Réussi** -- la carte a été créée.
- **En attente** -- la première tentative a échoué et B1 réessaiera ; les nouvelles tentatives ont lieu environ 5 minutes, 30 minutes, 2 heures, 12 heures et 24 heures plus tard.
- **Échoué** -- six tentatives ont échoué. Passez la souris sur l'état pour voir la dernière erreur, puis cliquez sur **Réessayer** une fois la cause corrigée.
- **Suspendu** -- l'exécution est en attente parce que son déclencheur est suspendu (ou que vous avez suspendu cette exécution). Utilisez **Reprendre** pour la laisser continuer, **Réessayer** pour la tenter immédiatement, ou **Suspendre** sur une exécution en attente pour la mettre en pause.

Une exécution relancée ne crée jamais une seconde carte pour la même personne : si la carte existe déjà, l'exécution est marquée comme réussie et rien n'est ajouté.

## Confirmations d'affectation au service {#serving-assignment-confirmations}

Un type particulier de flux de travail peut relancer des [demandes de service](./plans.md#assigning-team-members) jusqu'à ce que chaque bénévole accepte ou refuse. Au lieu de personnes, chaque carte de ce tableau suit **une affectation** -- une personne à un poste précis pour un plan précis. Deux rôles ou deux services pour la même personne donnent lieu à deux cartes distinctes. Cette fonction est facultative : rien ne change pour un plan tant que vous ne sélectionnez pas un flux de travail de confirmation dans ses paramètres.

### Le configurer

1. Sur la page Flux de travail, cliquez sur **Ajouter un flux de travail** et choisissez le modèle **Confirmation d'affectation au service**. (Ou commencez par un **Flux de travail vierge** et définissez sa **Finalité du flux de travail** sur **Confirmation d'affectation au service**.) La création à partir du modèle nécessite l'autorisation d'envoyer des textos, car il comprend une étape de texto.
2. Examinez les étapes. Le modèle commence par :
   - **Demander et attendre une réponse** -- envoie la demande de service par courriel et par texto, attend 2 jours, envoie un courriel de rappel, attend 1 jour de plus, puis fait avancer la carte automatiquement.
   - **Appeler le bénévole pour une demande sans réponse** -- une étape où une personne appelle le bénévole, à échéance dans 1 jour. Définissez un **Responsable par défaut** pour cette étape. Si aucun n'est défini, la carte revient au responsable du ministère, ou à l'équipe du ministère s'il n'y en a pas.
3. Modifiez les attentes, les messages et les étapes pour les adapter à votre église.
4. Ouvrez les [paramètres d'un plan](./plans.md#plan-settings) et choisissez ce flux de travail sous **Flux de confirmation**.

Ces flux de travail utilisent une action **Envoyer une demande de service** à la place de **Envoyer un courriel** et **Envoyer un texto**. Choisissez **Courriel** ou **Message texte** et, si vous le souhaitez, rédigez un **Message de demande**. La demande comprend toujours le rôle, le plan, la date du service et un lien pour répondre ; vous pouvez utiliser `{{planName}}`, `{{positionName}}` et `{{serviceDate}}` dans votre message. Laissez le message vide pour utiliser la demande par défaut. Les préférences de notification des bénévoles, leur consentement aux textos, votre fournisseur de messagerie texte et l'approbation du courriel de votre église s'appliquent tous, et toute tentative ignorée ou bloquée est enregistrée sur la carte. **Envoyer un courriel**, **Envoyer un texto** et **Ajouter à un flux de travail** ne sont pas disponibles sur ces tableaux.

L'onglet **Déclencheurs** d'un flux de travail de confirmation explique comment les cartes sont lancées plutôt que de proposer des déclencheurs, et ces flux de travail n'apparaissent pas dans les listes **Ajouter à un flux de travail** des personnes.

### Comment les cartes sont lancées et fermées

- Les cartes démarrent lorsque vous **Notifiez** les bénévoles d'un plan publié (voir [Notifier les bénévoles](./plan-validation.md#notifying-volunteers)). Chaque nouvelle affectation sans réponse reçoit une seule carte. Enregistrer, publier, copier ou remplir automatiquement un plan ne contacte personne par lui-même, et les plans à l'état de brouillon n'envoient rien.
- Les bénévoles reçoivent toujours l'alerte habituelle dans l'application. Le suivi par courriel et par texto provient du flux de travail.
- Lorsque le bénévole est un enfant, ses parents reçoivent aussi la demande, et l'historique de la carte indique chaque message envoyé à un parent. Voir [Lorsqu'un bénévole est un enfant](./plans.md#child-volunteers).
- Lorsque le bénévole **accepte ou refuse**, sa carte se ferme automatiquement, ainsi que les tâches de suivi qui y sont liées.
- Le tiroir de la carte affiche le poste, la date du service et un lien vers le plan. Au lieu de **Terminer**, le bouton indique **Enregistrer le suivi effectué**. Cliquer dessus indique qu'un suivi a été fait, mais la carte reste ouverte et assignée (affichée comme **En attente de réponse**) jusqu'à ce que le bénévole réponde ou que la date limite de réponse soit dépassée.
- La date limite de réponse correspond à la fin du dernier moment de service auquel l'équipe du poste participe. Si le plan ne comporte aucun moment correspondant, c'est la fin de la journée de service. Si personne n'a répondu à ce moment-là, la carte se ferme avec **Date limite de réponse dépassée**, et une tâche **Examiner la demande de service sans réponse** est envoyée au responsable actuel de la carte ou au responsable du ministère afin que quelqu'un décide comment couvrir le poste. L'affectation reste **Non confirmée**.
- Retirer l'affectation, modifier sa personne, son poste ou la date du plan, remettre le plan à l'état de brouillon, ou changer le plan pour un autre flux de confirmation ferme la carte. Une carte fermée n'est jamais rouverte par une autre **Notification** ; ajoutez une nouvelle affectation pour envoyer une nouvelle demande.

:::info
Pour les demandes envoyées par un flux de travail de confirmation, les [rappels aux bénévoles](./plans.md#volunteer-reminders) ne sont envoyés qu'aux bénévoles qui ont **accepté**, afin que les personnes en attente de réponse ne reçoivent pas de rappels en plus des relances du flux de travail.
:::

## Mes cartes

Les bénévoles et le personnel n'ont pas besoin de parcourir tous les tableaux pour trouver leur travail. La liste **Mes cartes** de la page **Mon travail** affiche chaque carte assignée à l'utilisateur actuel dans tous les flux de travail. Pour y accéder, cliquez sur **Mes cartes** en haut de la page Flux de travail, ou ouvrez **Service > Mon travail** dans le menu de navigation rapide. Cliquer sur une carte ouvre son panneau de détails directement sur la page Mon travail, où vous pouvez traiter la carte ou la retirer sans quitter la page. Si vous pouvez consulter les flux de travail, le panneau comporte aussi un lien **Ouvrir le tableau du flux de travail** vers le tableau auquel appartient la carte.

## Rapports

Ouvrez un flux de travail et cliquez sur **Rapports** pour voir les statistiques de ce flux de travail :

- **En retard** -- le nombre de cartes dont la date d'échéance est dépassée.
- **Cartes par étape** -- le nombre de cartes actuellement sur chaque étape, affiché sous forme de graphique en colonnes.
- **Terminées (30 jours)** -- le débit sur les 30 derniers jours, affiché sous forme de graphique linéaire.

Utilisez ces éléments pour repérer les goulets d'étranglement -- par exemple une étape où les cartes s'accumulent sans jamais avancer.

## Qui peut faire quoi {#who-can-do-what}

L'accès aux flux de travail provient de la section **Tâches** des autorisations d'un rôle (voir [Rôles et autorisations](../settings/roles-permissions.md)), selon trois niveaux :

| Vous voulez... | Nécessite |
|---|---|
| Traiter les cartes qui vous sont assignées (ou à vos groupes) depuis **Mon travail**, ajouter des notes, les terminer | Rien de plus -- tout membre du personnel connecté a **Mon travail** |
| Ouvrir la liste **Flux de travail**, ouvrir des tableaux, lire des cartes, voir les déclencheurs et les rapports | Autorisation **Consulter** les tâches et flux de travail |
| Glisser-déposer et modifier toute carte, ajouter des cartes, utiliser les actions groupées, renommer ou supprimer des tâches | Autorisation **Modifier** les tâches et flux de travail (cartes et tâches) |
| Ajouter, modifier, dupliquer ou supprimer des flux de travail et des étapes, configurer des actions et l'acheminement, gérer les déclencheurs, exécuter ou suspendre l'automatisation | Autorisation **Administrer** (gérer) les tâches et flux de travail |

Sans le niveau de consultation, la page Flux de travail affiche *« Vous n'avez pas accès à cette section. »*, et une carte ouverte depuis **Mon travail** n'a ni lien **Ouvrir le tableau du flux de travail** ni liste d'étapes. La création d'un flux de travail **Confirmation d'affectation au service** à partir de son modèle nécessite aussi l'autorisation d'envoyer des textos, car le modèle comprend une étape de texto.

## Articles connexes

- [Tâches](./tasks.md) -- les actions individuelles sur lesquelles reposent les cartes de flux de travail
- [Formulaires](../forms/index.md) -- créez les formulaires qui peuvent déclencher des flux de travail
- [Groupes](../groups/index.md) -- les groupes dans lesquels une action **Ajouter à un groupe** peut placer des personnes
- [Plans de service](./plans.md) -- choisissez un flux de travail de confirmation pour les demandes de service d'un plan
- [Rôles et autorisations](../settings/roles-permissions.md) -- contrôlez qui peut consulter, modifier et gérer les flux de travail
