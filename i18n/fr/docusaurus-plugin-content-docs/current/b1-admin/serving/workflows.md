---
title: "Flux de travail"
description: "Créez des tableaux de type Kanban dans B1 Admin pour accompagner les personnes à travers des étapes de suivi, avec des courriels et messages texte automatisés et des déclencheurs qui ajoutent les personnes automatiquement."
---

# Flux de travail

<div class="article-intro">

Les flux de travail font progresser les personnes à travers une série d'étapes sur un tableau visuel. Chaque personne devient une carte qui passe d'une étape à la suivante -- du suivi d'un premier visiteur à un processus d'adhésion, en passant par un remerciement à un premier donateur, et tout autre cas où vous devez suivre de nombreuses personnes à travers les mêmes étapes. Une étape peut demander à un bénévole de faire quelque chose (passer un appel, avoir une conversation) **et** exécuter elle-même des actions automatisées -- envoyer un courriel ou un message texte, attendre quelques jours, ajouter la personne à un groupe. Les flux de travail prennent donc en charge à la fois le suivi humain et les tâches routinières qui l'entourent. Ils étendent les [tâches](./tasks.md) à un tableau Kanban glisser-déposer afin que personne ne passe entre les mailles du filet.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Assurez-vous que les personnes que vous voulez suivre existent dans B1 Admin
- Familiarisez-vous avec le fonctionnement des [tâches](./tasks.md), puisque chaque carte d'un tableau est une tâche
- Pour utiliser l'action **Envoyer un courriel**, créez d'abord les modèles de courriel que vous voulez envoyer (gérés sous **Paramètres → Modèles de courriel**)
- Pour utiliser l'action **Envoyer un texto**, connectez d'abord un [fournisseur de messages texte](../settings/church-settings.md#texting)
- Vous aurez besoin de l'autorisation Tâches appropriée. Consulter, modifier les cartes et gérer les flux de travail sont des niveaux d'autorisation distincts (voir [Rôles et autorisations](../settings/roles-permissions.md))

</div>

## Consulter les flux de travail {#viewing-workflows}

Ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Service**, puis cliquez sur **Flux de travail**. Vos flux de travail sont listés dans un tableau qui affiche la **catégorie** et le **statut** de chacun (**Actif** ou **Inactif**). Si vous utilisez des catégories, des onglets au-dessus de la liste permettent de la filtrer par catégorie. Cliquez sur un flux de travail pour ouvrir son tableau.

## Créer un flux de travail {#creating-a-workflow}

1. Sur la page Flux de travail, cliquez sur **Ajouter un flux de travail**.
2. Choisissez comment démarrer :
   - **Flux de travail vierge** -- partez de zéro et construisez vos propres étapes.
   - **À partir d'un modèle** -- partez d'un ensemble d'étapes prêtes à l'emploi que vous pouvez modifier. Les modèles intégrés comprennent :
     - **Suivi d'un nouveau visiteur** -- Envoyer un courriel de bienvenue → Appel téléphonique personnel → Inviter à l'étape suivante → Connecté
     - **Cours d'adhésion** -- Exprimer son intérêt → S'inscrire au cours → Assister au cours → Terminer l'adhésion
     - **Remerciement au premier donateur** -- Envoyer une note de remerciement → Partager l'impact des dons → Intendance
     - **Confirmation d'affectation de service** -- Demander et attendre une réponse → Appeler le bénévole pour une demande sans réponse (voir [Confirmations d'affectation de service](#serving-assignment-confirmations))

   La construction des étapes d'un modèle peut prendre un moment. Pendant ce temps, le bouton **Ajouter un flux de travail** affiche **Création...** et ne peut pas être cliqué de nouveau, afin d'éviter tout doublon. Si quelque chose ne fonctionne pas, la page affiche *« Le flux de travail n'a pas pu être créé. Veuillez réessayer. »*
3. Donnez un **nom** au flux de travail.
4. Attribuez facultativement une **catégorie** pour regrouper des flux de travail liés. Choisissez **+ Ajouter une catégorie** au bas de la liste déroulante pour en créer une sur-le-champ (saisissez le **Nom de la nouvelle catégorie** puis cliquez sur la coche), ou cliquez sur le crayon à côté d'une catégorie existante dans la liste pour la renommer. Les flux de travail sans catégorie sont listés sous **Sans catégorie**.
   Pour un flux de travail vierge, vous choisissez aussi sa **finalité** : **Suivi des personnes** (le type habituel) ou **Confirmation d'affectation de service**. La finalité ne peut pas être modifiée après la création du flux de travail.
5. Laissez le flux de travail **Actif** pour pouvoir y ajouter des personnes, ou réglez-le sur **Inactif** pour le masquer des listes d'ajout à un flux de travail.
6. Cliquez sur **Enregistrer**.

:::tip
Utilisez le bouton **Dupliquer** de la liste des flux de travail pour copier un flux existant -- y compris ses étapes, ses actions automatisées et son acheminement -- comme point de départ d'un nouveau flux.
:::

## Construire le tableau avec des étapes {#building-the-board-with-steps}

Chaque tableau de flux de travail est composé d'**étapes**, affichées sous forme de colonnes de gauche à droite. Ouvrez un flux de travail et utilisez **Ajouter une étape** pour créer chaque phase de votre processus.

Lorsque vous ajoutez ou modifiez une étape, vous pouvez configurer :

- **Nom de l'étape** -- l'en-tête de la colonne (par exemple, « Appel de bienvenue » ou « En attente d'inscription »).
- **Instructions** -- indications facultatives pour la personne qui traite la carte, comme un script d'appel ou une liste de contrôle. Elles apparaissent en haut de chaque carte de cette étape (voir [Travailler le tableau](#working-the-board)). Laissez vide s'il n'y en a pas. Dupliquer un flux de travail copie les instructions de chaque étape.
- **Échéance dans (jours)** -- définit automatiquement une date d'échéance lorsqu'une carte entre dans cette étape. Les cartes dépassant leur date d'échéance sont signalées **En retard**.
- **Responsable par défaut** -- la personne ou le groupe auquel les nouvelles cartes de cette étape sont assignées automatiquement. Lorsque le responsable par défaut est une personne, elle reçoit une notification indiquant qu'une carte lui a été assignée.
- **Actions automatisées** -- ce que le système fait de lui-même lorsqu'une carte arrive (voir ci-dessous).
- **Acheminement** -- l'endroit où la carte va lorsqu'elle quitte l'étape (voir [Acheminement](#routing-cards-with-outcomes-and-conditions)).

Faites glisser les colonnes d'étapes dans l'ordre qui correspond à votre processus. L'ordre définit aussi le parcours par défaut d'une carte lorsqu'aucun autre acheminement ne s'applique.

:::info
Enregistrez d'abord une nouvelle étape. Les actions automatisées et l'acheminement sont rattachés à l'étape ; l'éditeur ne débloque donc ces sections qu'une fois l'étape créée.
:::

## Actions automatisées {#automated-actions}

Chaque étape peut comporter une liste d'**actions automatisées** qui s'exécutent d'elles-mêmes dès qu'une carte **entre** dans l'étape -- avant que quiconque n'y touche. C'est ainsi qu'une étape à la fois sollicite un bénévole *et* prend en charge le travail routinier qui entoure le suivi.

Dans l'éditeur de l'étape, ouvrez **Actions automatisées**, cliquez sur **Ajouter une action**, choisissez un type et renseignez ses paramètres. Ajoutez-en autant que nécessaire ; elles s'exécutent **de haut en bas, dans l'ordre**. Cliquez sur **Enregistrer** pour l'étape afin d'enregistrer l'étape et toutes ses actions ensemble. Supprimer une action avec son icône de corbeille prend effet immédiatement.

| Action | Ce qu'elle fait |
|---|---|
| **Attendre** | Met la carte en pause pendant un nombre de jours avant de continuer (voir ci-dessous). |
| **Envoyer un courriel** | Envoie à la personne un modèle de courriel de votre choix. Vous pouvez remplacer l'objet. |
| **Envoyer un texto** | Envoie à la personne un message que vous rédigez, par le [fournisseur de messages texte](../settings/church-settings.md#texting) de votre église. |
| **Ajouter au groupe** | Ajoute la personne à un [groupe](../groups/index.md) que vous choisissez. |
| **Retirer du groupe** | Retire la personne d'un groupe que vous choisissez. |
| **Enregistrer la présence** | Marque la personne présente au moment du service en cours d'un groupe (voir ci-dessous). |
| **Ajouter au flux de travail** | Inscrit la personne dans un autre flux de travail -- utile pour passer d'un processus à l'autre. |
| **Ajouter une note** | Consigne une note dans l'historique de la carte. |
| **Définir un champ** | Met à jour **un** champ de la fiche de la personne : un champ intégré ou l'un des [champs personnalisés](../settings/custom-fields.md) de votre église (voir [Définir un champ](#setting-a-field)). |
| **Appeler un webhook** | Envoie les détails de la carte à une adresse web (URL) que vous fournissez, pour la connexion à d'autres systèmes (voir [Appeler un webhook](#calling-a-webhook)). |
| **Créer une tâche** | Crée une [tâche](./tasks.md) avec le **Titre de la tâche** et la description facultative que vous saisissez, assignée à la personne de votre choix. Renseignez **Échéance de la tâche dans (jours)** pour lui donner une date d'échéance. |
| **Aviser une personne** | Envoie à un membre du personnel ou à un bénévole de votre choix un courriel et une notification B1 concernant la carte (voir ci-dessous). |

L'ordre du tableau suit celui de la liste des types d'actions. Une nouvelle action commence par **Attendre** jusqu'à ce que vous choisissiez un autre type. Les flux de travail de [confirmation d'affectation de service](#serving-assignment-confirmations) proposent une liste légèrement différente, avec **Envoyer une demande de service** à la place de **Envoyer un courriel**, **Envoyer un texto** et **Ajouter au flux de travail**.

Une fois toutes les actions d'une étape terminées, la carte **reste sur cette étape** afin qu'une personne puisse la traiter -- sauf si l'étape comporte un acheminement automatique qui la fait avancer (voir [Étapes entièrement automatisées](#fully-automated-steps)).

:::info
Les actions automatisées ne s'exécutent que lorsqu'une carte arrive par le flux normal -- lorsqu'elle est ajoutée pour la première fois, lorsqu'un résultat ou un acheminement automatique la fait entrer, ou lorsqu'une attente se termine. Elles **ne** se réexécutent **pas** lorsqu'un membre du personnel fait glisser manuellement une carte vers l'étape ou la renvoie, afin qu'une personne ne reçoive pas deux fois le même courriel.
:::

### Envoyer un courriel {#sending-email}

Choisissez **Envoyer un courriel**, sélectionnez l'un de vos modèles de courriel et, si vous le souhaitez, saisissez un objet personnalisé. Lorsqu'une carte entre dans l'étape, la personne reçoit ce courriel automatiquement. (Si la personne n'a pas d'adresse courriel au dossier, l'étape ignore simplement cette action.) Les [champs de fusion](../settings/email-templates.md#merge-fields) du modèle, comme `{{firstName}}` ou `{{donorNumber}}`, sont remplis avec les renseignements de la personne. Si un déclencheur **Don · Créé** a démarré le flux de travail, les champs de don `{{amount}}`, `{{giftDate}}`, `{{fund}}` et `{{receipt}}` sont remplis à partir de ce don, même sur les étapes exécutées après une attente. Voir [Champs de fusion des dons](../settings/email-templates.md#gift-merge-fields).

Lorsque le courriel part, l'historique de la carte enregistre **Courriel envoyé**. S'il ne peut pas être envoyé -- par exemple, parce que le courriel de votre église n'est pas encore approuvé ou que la limite quotidienne a été atteinte -- aucune entrée « Courriel envoyé » n'est ajoutée.

:::info
Les courriels des flux de travail ne partent qu'une fois votre église approuvée pour envoyer des courriels de groupe, et ils comptent dans la limite quotidienne de courriels de votre église. Voir [Activer les courriels de groupe pour votre église](../groups/group-members.md#turning-on-group-email-for-your-church). L'action **Envoyer un courriel** vous avertit dans l'éditeur d'étape lorsque ces courriels ne partiront pas : *« Le courriel de votre église n'a pas encore été approuvé... »* si l'approbation est en attente, ou *« Le courriel de votre église est suspendu... »* si des messages récents ont été rejetés ou signalés comme pourriel.
:::

### Enregistrer la présence {#recording-attendance}

Choisissez **Enregistrer la présence** et cliquez sur **Choisir un groupe** pour sélectionner le groupe dont la présence doit être enregistrée. Lorsque l'action s'exécute, la personne est marquée présente au moment du service en cours de ce groupe -- exactement comme si elle s'était pointée. C'est utile avec un déclencheur qui ajoute les personnes au flux à leur arrivée, afin qu'elles soient comptées sans pointage séparé.

- La présence est mesurée au moment où la carte a été **créée**, de sorte qu'une **attente** antérieure dans le flux ne la fera pas dépasser le service.
- Seuls les horaires de service comportant un jour et une heure de début sont pris en compte. Si aucun des horaires de service du groupe n'est en cours à ce moment-là, rien n'est enregistré et l'historique de la carte indique **Aucun service planifié en cours -- présence non enregistrée**.
- Lorsque la présence est enregistrée, l'historique de la carte affiche **Présence enregistrée** suivi du nom du groupe. Relancer l'action pour le même service ne compte pas la personne deux fois.

### Aviser une personne {#notifying-a-person}

Choisissez **Aviser une personne**, cliquez sur **Choisir une personne** et saisissez facultativement un **message**. Lorsqu'une carte entre dans l'étape, cette personne reçoit un courriel et une notification B1 contenant le nom de la personne sur la carte, les noms du flux de travail et de l'étape, votre message et un lien pour ouvrir la carte. Utilisez-le pour prévenir un membre du personnel ou un responsable de ministère -- par exemple, *« Avisez le pasteur lorsqu'une personne atteint l'étape Entrevue d'adhésion. »* L'historique de la carte enregistre **Avisé** suivi du nom de la personne.

### Envoyer un texto {#sending-a-text}

Choisissez **Envoyer un texto** et saisissez le **message texte** (jusqu'à 1 600 caractères). Si votre église a enregistré des [modèles de textes](../settings/email-templates.md), une liste **Démarrer à partir d'un modèle** apparaît au-dessus de la zone. En choisir un copie le texte du modèle dans le message, que vous pouvez encore modifier. L'étape conserve sa propre copie ; les modifications ultérieures du modèle ne changent donc pas l'étape. Lorsqu'une carte entre dans l'étape, la personne reçoit ce texte sur son téléphone mobile. Pour personnaliser le message, cliquez sur une puce sous la zone de message -- **Prénom**, **Nom**, **Nom d'affichage**, **Nom de l'église** ou **Numéro de donateur** -- pour insérer `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` ou `{{donorNumber}}` à l'emplacement de votre curseur. Chacun est rempli avec les renseignements de la personne au moment de l'envoi. **Numéro de donateur** est le numéro de la fiche de la personne, et reste vide si elle n'en a pas. Les puces **Montant**, **Date du don**, **Fonds** et **Reçu** insèrent les champs de don, qui ne se remplissent que lorsqu'un déclencheur **Don · Créé** a démarré le flux de travail. Par exemple : `Thanks {{firstName}} for your gift of {{amount}} to {{fund}}!`

- Si la personne n'a pas de téléphone mobile au dossier, aucun texte n'est envoyé et l'historique de la carte enregistre **Texto ignoré : aucun téléphone mobile**.
- Si la personne s'est désabonnée, aucun texte n'est envoyé et l'historique de la carte enregistre **Texto ignoré : désabonné**.
- Lorsque le texto part, l'historique de la carte enregistre **Texto envoyé**. Si l'envoi échoue -- par exemple, parce qu'aucun fournisseur de messages texte n'est connecté ou que votre église n'a plus de crédits de messages -- l'échec est consigné dans l'historique de la carte, et les autres actions de l'étape s'exécutent tout de même.

:::warning
Les textos sont envoyés par le [fournisseur de messages texte](../settings/church-settings.md#texting) de votre église. Si aucun fournisseur n'est connecté, l'éditeur d'action affiche *« Aucun fournisseur de messages texte n'est configuré »* et les textos ne partiront pas.
:::

### Définir un champ {#setting-a-field}

Choisissez **Définir un champ**, sélectionnez le **Champ**, puis saisissez la **Valeur** à enregistrer sur la personne de la carte.

- Les **champs intégrés** sont listés en premier, sous leurs noms enregistrés : `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` et `zip`. Ce que vous saisissez dans **Valeur** est enregistré tel quel ; respectez donc l'orthographe utilisée par B1 (par exemple *Member* ou *Regular Attendee*).
- Les **champs personnalisés** viennent après les champs intégrés et sont listés par nom. Lorsque votre église a des champs personnalisés, la liste se répartit sous les intitulés **Champs de la personne** et **Champs personnalisés**. La zone **Valeur** correspond au type du champ : une liste des options pour les choix multiples, **Oui** ou **Non** pour les champs Oui/Non, un sélecteur de date pour les dates, une zone numérique pour les nombres entiers et décimaux, et une zone de texte pour les champs texte.

Passer à un champ personnalisé, ou en changer, efface la valeur, car la valeur d'un champ personnalisé ne convient qu'à son propre type. Lorsque l'action s'exécute, l'historique de la carte enregistre **Défini** suivi du champ : le nom d'un champ personnalisé, ou le nom enregistré d'un champ intégré.

Si un champ personnalisé est supprimé alors qu'une action l'utilise encore, l'éditeur d'étape affiche *Ce champ personnalisé n'existe plus, donc rien ne sera défini. Choisissez un autre champ.* Tant que vous n'avez pas choisi un autre champ, l'action échoue à chaque exécution. L'échec est consigné dans l'historique de la carte, et les autres actions de l'étape s'exécutent tout de même.

### Appeler un webhook {#calling-a-webhook}

Choisissez **Appeler un webhook** et collez l'adresse de l'autre système dans **URL du webhook (https)**. Lorsqu'une carte entre dans l'étape, B1 envoie une seule requête HTTP `POST` à cette adresse, avec un en-tête `Content-Type: application/json` et ce corps JSON :

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` et `stepId` identifient la carte et l'étape où elle se trouve. `personId` et `personName` sont l'identifiant et le nom de la personne concernée par la carte. (Pour la rare carte qui concerne autre chose, comme le groupe d'un déclencheur **Groupe · Créé**, ces champs contiennent l'identifiant et le nom de cet enregistrement.) Ces cinq champs sont tout ce que B1 envoie.

:::warning
Cette requête **n'est pas signée**. Elle ne comporte ni en-tête de signature ni secret partagé ; le système destinataire ne peut donc pas vérifier que l'appel vient de B1. Si vous avez besoin d'une livraison signée et relancée en cas d'échec, créez plutôt un webhook sous **Paramètres → Développeur → Webhooks**. Voir [Paramètres du développeur](../integrations/developer-settings.md#webhooks). Ces webhooks se déclenchent lorsque des enregistrements changent dans B1 (une personne est ajoutée, un formulaire est soumis, etc.), et non lorsqu'une carte entre dans une étape.
:::

- L'adresse doit commencer par `https` et être accessible depuis Internet public. B1 n'appelle pas `localhost`, les noms d'hôte se terminant par `.local` ou `.internal`, ni toute adresse qui correspond à une IP privée, de boucle locale, de liaison locale ou de métadonnées cloud. Une adresse qui échoue à cette vérification est ignorée : rien n'est envoyé et rien n'est ajouté à l'historique de la carte.
- B1 envoie la requête une fois et attend jusqu'à 10 secondes qu'elle se termine. Il ne suit pas les redirections et ne réessaie pas.
- Lorsque la requête se termine, l'historique de la carte enregistre **Webhook envoyé**, quel que soit le code de statut renvoyé par l'autre système. Si la requête ne peut pas aboutir (par exemple, la connexion échoue ou expire), l'échec est consigné dans l'historique de la carte, et les autres actions de l'étape s'exécutent tout de même.

### Attendre quelques jours (séquences goutte-à-goutte) {#waiting-a-few-days-drip-sequences}

L'action **Attendre** retient une carte pendant le nombre de jours que vous définissez. Pendant l'attente, la carte apparaît comme **En veille**. B1 vérifie les attentes terminées toutes les 30 minutes, de sorte qu'une carte reprend son cours dans la demi-heure suivant la fin de son attente. Lorsque l'attente est terminée :

1. Toutes les **actions restantes de la même étape** s'exécutent -- vous pouvez ainsi construire une séquence goutte-à-goutte du type **Envoyer un courriel → Attendre 3 jours → Envoyer un courriel de rappel**.
2. Ensuite, si l'étape comporte un acheminement automatique, la carte avance ; sinon elle reste sur l'étape, en attente d'une personne qui la prendra en charge.

:::tip
Une **attente** au tout début d'une étape est un moyen simple de « retenir » une carte avant qu'elle ne parvienne à un bénévole -- par exemple, *Attendre 7 jours, puis un coach prend contact*.
:::

## Ajouter des personnes comme cartes {#adding-people-as-cards}

Plusieurs méthodes permettent de placer des personnes sur un tableau :

- **Depuis le tableau** -- Cliquez sur **Ajouter une carte** au bas d'une colonne d'étape et choisissez une personne. La recherche de personnes démarre dès que vous saisissez un nom. Si personne ne correspond et que vous pouvez modifier les personnes, la recherche affiche **Aucun enregistrement trouvé** avec un lien **Ajouter une nouvelle personne**, afin que vous puissiez créer la personne et ajouter sa carte en une seule étape. Vous pouvez aussi choisir un groupe ; chaque membre de ce groupe est alors ajouté comme carte.
- **Depuis la fiche d'une personne** -- Utilisez **Ajouter au flux de travail** sur la page d'une personne pour l'inscrire dans un flux.
- **Depuis la recherche de personnes** -- Sélectionnez plusieurs personnes et utilisez l'action groupée **Ajouter au flux de travail** pour toutes les ajouter d'un coup.
- **Automatiquement avec un déclencheur** -- Ajoutez des personnes lorsqu'un événement survient, comme la soumission d'un formulaire ou un premier don (voir [Déclencheurs](#triggers) ci-dessous).

Ajouter quelqu'un manuellement, ou avec une action d'étape **Ajouter au flux de travail**, ne lui crée jamais une deuxième carte ouverte dans le même flux de travail. Si la personne a déjà une carte ouverte, elle est ignorée (lors d'un ajout groupé, seules les personnes sans carte reçoivent une nouvelle carte). Une fois sa carte fermée, vous pouvez la réajouter. Les déclencheurs suivent plutôt leur propre paramètre **Une seule fois par personne**.

## Travailler le tableau {#working-the-board}

Ouvrez un flux de travail pour voir son tableau. Chaque carte affiche le nom de la personne, la personne à qui elle est assignée, et une puce d'échéance ou de statut (**En retard** ou **En veille**). Une colonne d'étape affiche aussi de petits badges pour les actions automatisées qu'elle exécute, ainsi que des annotations pour son acheminement, ce qui donne une vue d'ensemble du cheminement des cartes. Dans chaque colonne, la carte qui est entrée le plus récemment dans l'étape se trouve en haut.

Une fois le tableau alimenté, deux menus au-dessus de celui-ci modifient l'affichage :

- Le menu de tri -- **Plus récent d'abord** (par défaut), **Plus ancien d'abord**, **Prénom** ou **Nom**. Le tri s'applique dans chaque colonne.
- Le filtre par responsable -- **Toutes les cartes** (par défaut), **Mes cartes** (cartes qui vous sont assignées), **Non assignées**, ou une personne ou un groupe qui a des cartes sur ce tableau. Modifier ce filtre désélectionne toutes les cartes que vous aviez choisies.

- **Déplacer une carte** -- Faites glisser une carte d'une colonne à la suivante à mesure que la personne progresse.
- **Ouvrir une carte** -- Double-cliquez sur une carte (ou cliquez dessus) pour ouvrir son tiroir de détails, où vous pouvez changer d'étape, la réassigner, ajouter des notes et consulter ce qui s'est déjà passé.

Si l'étape de la carte comporte des [instructions](#building-the-board-with-steps), elles apparaissent dans un encadré grisé en haut du tiroir, afin que la personne qui a la carte voie quoi faire à cette étape. Une carte ajoutée par un [déclencheur](#triggers) affiche aussi **Ajouté par le déclencheur :** suivi du nom du déclencheur.

Depuis le tiroir de la carte, vous pouvez :

- **Assigner** la carte à une autre personne ou à un autre groupe. La nouvelle personne responsable reçoit une notification indiquant qu'une carte lui a été assignée, sauf si vous vous assignez la carte à vous-même.
- **Mettre en veille** la carte pendant 1 jour, 3 jours ou 1 semaine pour masquer temporairement son échéance, ou choisissez **Choisir une date…** et sélectionnez un jour dans la fenêtre **Mettre en veille jusqu'au** (demain ou plus tard), puis cliquez sur **Mettre en veille**. La carte se réveille au début de ce jour.
- **Renvoyer** à l'étape précédente ou **Passer** à l'étape suivante.
- **Épingler l'assignation** -- conserver le même responsable sur la carte même lorsqu'elle passe d'une étape à l'autre. Par défaut, déplacer une carte vers une nouvelle étape la réassigne au responsable par défaut de cette étape ; l'épingler maintient la personne actuelle responsable du début à la fin.
- **Terminer** la carte pour la clore, ou choisir un bouton de **Résultat** si l'étape en comporte (voir [Acheminement](#routing-cards-with-outcomes-and-conditions)).
- **Retirer la carte** -- la sortir du tableau sans la terminer, par exemple lorsqu'une personne a été ajoutée par erreur. Après confirmation, la carte est fermée et retirée de la liste de tout le monde. Aucun résultat, aucun acheminement ni aucune action d'étape ne s'exécute, et son historique est conservé avec une entrée **Retirée**. Pour une carte de [confirmation d'affectation de service](#serving-assignment-confirmations), la retirer ferme la demande de la même façon.
- **Ajouter des notes** et consulter l'**Activité** de la carte -- un journal des actions automatisées exécutées (courriels envoyés, attentes, etc.), chacune avec la date et l'heure où elle a eu lieu.

Pour une carte concernant une personne, le tiroir affiche aussi le téléphone mobile et le courriel de cette personne sous forme de liens sur lesquels vous pouvez cliquer pour lui téléphoner ou lui écrire, ainsi qu'un lien **Voir le profil** si vous avez l'autorisation de consulter les personnes. La personne à qui la carte est assignée voit le téléphone et le courriel même sans accès aux Personnes. Si vous pouvez modifier les membres de groupes, cliquer sur l'adresse courriel ouvre la fenêtre **Courriel**, où vous pouvez charger un modèle enregistré et envoyer depuis B1 (voir [Écrire un courriel à une personne](../people/adding-people.md#emailing-a-person)) ; sinon, cela ouvre votre propre application de courriel.

Les notes sont enregistrées avec la carte. Toute personne pouvant ouvrir la carte -- y compris la personne ou le groupe auquel elle est assignée -- peut lire les notes et ajouter les siennes. Les personnes qui ne peuvent pas ouvrir la carte ne voient pas ses notes.

### Actions groupées {#bulk-actions}

Cochez les cases de plusieurs cartes pour agir sur elles ensemble. Pour sélectionner toutes les cartes d'une étape d'un coup, cochez la case **Tout sélectionner** dans l'en-tête de la colonne de cette étape ; recochez-la pour tout désélectionner. Une barre d'outils apparaît et vous permet de **Terminer**, **Mettre en veille** (y compris **Choisir une date…**), **Assigner** (réassigner) ou **Déplacer vers…** une autre étape pour toutes les cartes sélectionnées à la fois.

## Acheminer les cartes avec des résultats et des conditions {#routing-cards-with-outcomes-and-conditions}

L'acheminement détermine où va une carte lorsqu'elle quitte une étape. Ouvrez l'éditeur d'une étape pour configurer deux types d'acheminement.

### Boutons de résultat {#outcome-buttons}

Les résultats sont des boutons affichés dans le tiroir de la carte lorsque vous terminez une carte à cette étape. Au lieu d'un seul bouton **Terminer**, vous pouvez proposer des choix comme « S'est joint à un groupe » ou « Pas intéressé ». Chaque résultat peut :

- Envoyer la carte vers **une autre étape** de ce flux de travail,
- **Transférer la carte** à un tout autre flux de travail, ou
- **Fermer** la carte.

Cela permet à une décision de diriger la personne vers différents parcours.

### Acheminement automatique (conditionnel) {#automatic-routing-conditional}

Les acheminements automatiques font avancer une carte **dès qu'elle entre dans une étape** (et après la fin de ses actions automatisées), sans que personne ne clique, si la personne répond à un ensemble de conditions. Ajoutez un acheminement, choisissez l'étape cible et définissez une ou plusieurs **conditions** (par exemple, le campus, l'âge ou le statut de membre d'une personne). Les champs texte peuvent être comparés exactement ou avec **contient**, **commence par** ou **se termine par**. Un acheminement sans condition s'applique à tout le monde.

Les conditions de date (Date du jour, Date de naissance ou Anniversaire de mariage) peuvent comparer la date complète ou seulement une partie -- le jour de la semaine, le **jour du mois**, le **mois** ou les années écoulées. Pour la date de naissance ou l'anniversaire de mariage d'une personne, **jour du mois** propose une option relative **Aujourd'hui**, de sorte qu'une condition comme *Date de naissance · Jour du mois = Aujourd'hui* s'applique aux personnes dont l'anniversaire tombe aujourd'hui. **Mois** propose **Mois précédent**, **Mois en cours** et **Mois suivant**. Les valeurs relatives de ce type sont calculées selon le fuseau horaire de votre église, afin de correspondre au jour du calendrier de votre église plutôt que de celui du serveur.

Le groupe de conditions **Dons** comprend **Donateur régulier ayant cessé**, qui repère les personnes qui donnaient régulièrement et ont ensuite cessé. Définissez trois nombres : *A donné au moins* **3** *fois sur les* **12** *dernières semaines, puis rien dans les* **3** *dernières semaines* (ce sont les valeurs par défaut). Les semaines sont comptées à rebours à partir d'aujourd'hui, selon le fuseau horaire de votre église, et un don remboursé ne compte pas. Cette condition est surtout utile avec un [déclencheur de calendrier](#schedule-triggers) -- par exemple, une règle hebdomadaire qui ajoute les donateurs ayant cessé à un tableau de suivi pastoral. La condition ne regarde que les dates de dons, jamais les montants, et les cartes et alertes n'affichent jamais de montants. Comme elle révèle qui a cessé de donner, seules les personnes autorisées à consulter les dons voient cette option et peuvent l'ajouter, la modifier ou la retirer.

Si les conditions d'un acheminement ne peuvent pas être vérifiées pour une raison quelconque, cet acheminement est considéré comme non applicable. La carte reste sur l'étape (ou suit un autre acheminement applicable) au lieu de rester bloquée.

:::info
Sur le tableau, chaque colonne d'étape affiche de petites annotations décrivant son acheminement -- par exemple, l'intitulé d'un résultat ou « si correspond » suivi d'une flèche vers l'étape ou le flux de destination.
:::

## Étapes entièrement automatisées {#fully-automated-steps}

Vous pouvez faire en sorte qu'une étape s'exécute entièrement seule, sans que personne ne la traite. Donnez à l'étape ses **actions automatisées** et ajoutez un **acheminement automatique** (sans condition) pointant vers l'étape suivante. Lorsqu'une carte entre, les actions s'exécutent, puis l'acheminement la fait avancer immédiatement -- la carte passe directement à travers.

:::tip
Combinez cela avec **Attendre** : *Envoyer un courriel de bienvenue → Attendre 3 jours → avancer automatiquement vers l'étape « Appel personnel ».* Le courriel et le calendrier sont pris en charge pour vous, et un bénévole ne voit la carte que lorsqu'il est temps d'intervenir personnellement.
:::

## Déclencheurs {#triggers}

Les déclencheurs ajoutent automatiquement des personnes à un flux de travail lorsqu'un événement survient, de sorte que vous n'avez jamais à ajouter les cartes à la main. Sur le tableau d'un flux de travail, cliquez sur l'onglet **Déclencheurs**, puis sur **Ajouter un déclencheur**. Donnez au déclencheur un **Nom** (il apparaît sur chaque carte qu'il crée sous **Ajouté par le déclencheur :**), puis choisissez l'un des deux types avec le commutateur en haut -- **Lorsque quelque chose se produit** ou **Selon un calendrier**. Le type ne peut pas être modifié une fois le déclencheur enregistré. Ajouter, modifier, suspendre et supprimer des déclencheurs nécessite l'autorisation de gérer les flux de travail (voir [Qui peut faire quoi](#who-can-do-what)).

### Déclencheurs d'événement {#event-triggers}

Ils se déclenchent dès qu'un enregistrement change dans B1. Sous **Lorsque cela se produit**, choisissez l'événement :

| Événement | La carte concerne | Champs sur lesquels vous pouvez filtrer |
|---|---|---|
| **Personne · Créée** / **Personne · Modifiée** | la personne | **Statut de membre**, **Genre**, **État civil** |
| **Don · Créé** | le donateur | **Montant**, **Mode de paiement**, **Premier don** (Oui/Non), **Statut de membre du donateur**, **Fonds** |
| **Don récurrent · Créé** | le donateur | **Montant**, **Fonds**, **Fréquence** (**Hebdomadaire**, **Toutes les 2 semaines**, **Mensuelle**, **Trimestrielle**, **Annuelle**) |
| **Groupe · Membre ajouté** / **Groupe · Membre retiré** / **Groupe · Demande d'adhésion** | le membre | **Groupe**, **Nom du groupe** |
| **Groupe · Créé** | le groupe | **Nom du groupe**, **Catégorie** |
| **Formulaire · Soumis** | la personne concernée par le formulaire, sinon la personne connectée qui l'a soumis. Une soumission liée à personne reçoit une carte portant le nom de l'auteur ou du formulaire | **Formulaire**, **Statut de membre de l'auteur** |
| **Présence · Enregistrée** | la personne pointée | **Groupe**, **Statut de membre** |
| **Événement · Inscription créée** / **Événement · Inscription annulée** | la personne inscrite | **Événement**, **Statut de membre de l'inscrit** |
| **Liste · Membre ajouté** / **Liste · Membre retiré** | la personne | **Liste**, **Nom de la liste** |

Quelques exemples : ajouter toute personne dont le statut devient *Visiteur* ou *Invité* (le statut attribué aux personnes qui s'inscrivent elles-mêmes) avec **Personne · Modifiée** ; ajouter un premier don ou un don important à un flux de remerciement avec **Don · Créé** ; remercier un donateur qui s'engage à donner régulièrement avec **Don récurrent · Créé** (il se déclenche une fois, lors de la configuration initiale du don récurrent, et non lorsqu'il est modifié ensuite) ; ou transformer un formulaire « Je suis nouveau » en suivi avec **Formulaire · Soumis**.

Sous **Uniquement si**, ajoutez des conditions afin que seuls les enregistrements correspondants démarrent une carte. Chaque ligne de condition comporte un **Champ**, un **Opérateur** et une **Valeur** : les champs texte proposent *est*, *n'est pas*, *contient*, *est l'un de* et *n'est aucun de* ; les nombres proposent *est*, *n'est pas*, *supérieur à*, *inférieur à*, *au moins* et *au plus* ; et les champs à choix comme Fonds, Groupe ou Statut de membre proposent *est*, *n'est pas*, *est l'un de* et *n'est aucun de*, avec une liste déroulante des valeurs de votre église. Choisissez **Respecter TOUTES les conditions** ou **Respecter AU MOINS UNE condition** pour déterminer la combinaison de plusieurs lignes. Sans ligne, le déclencheur *« S'exécute pour chaque événement correspondant. »*

### Déclencheurs de calendrier {#schedule-triggers}

Ils s'exécutent de façon récurrente -- choisissez **Quotidien**, **Hebdomadaire**, **Mensuel** ou **Annuel** sous **Se répète** -- selon un ensemble de conditions. Utilisez-les pour des démarches liées au temps, comme *toutes les personnes dont c'est l'anniversaire aujourd'hui* (Date de naissance · Jour du mois = **Aujourd'hui**, avec le mois réglé sur **Mois en cours**) ou un contrôle *mensuel*. Même sans **Une seule fois par personne**, un déclencheur de calendrier n'ajoutera pas la même personne à nouveau pendant une même période de répétition (un jour, une semaine, un mois ou une année, selon sa fréquence d'exécution).

Les conditions d'un déclencheur de calendrier utilisent le même éditeur de conditions que l'[acheminement automatique](#automatic-routing-conditional), y compris les conditions de date, de dons et d'attributs personnels. Enregistrez d'abord le déclencheur ; la zone **Conditions** propose alors **Ajouter une condition**, et chaque condition enregistrée apparaît comme une pastille que vous pouvez retirer. Un déclencheur de calendrier sans condition ne correspond à personne ; ajoutez donc toujours au moins une condition.

Les déclencheurs de calendrier s'exécutent tôt chaque jour, dans le [fuseau horaire](../settings/church-settings.md#time-zone) de votre église, dans les deux heures suivant minuit. Une règle quotidienne d'anniversaire ajoute donc les personnes le jour de leur anniversaire dans votre calendrier local, et non la veille.

### Paramètres de chaque déclencheur

- L'**Étape de départ** sur laquelle atterrit la nouvelle carte (par défaut, **Première étape**).
- **Une seule fois par personne** -- afin que la même personne ne soit pas ajoutée au flux deux fois par le déclencheur. Avec cette option activée (par défaut), toute personne ayant déjà une carte dans ce flux est ignorée.
  - **Ajouter à nouveau après la fermeture de sa carte** -- apparaît lorsque **Une seule fois par personne** est activé. Cochez-la pour que le déclencheur puisse ajouter de nouveau une personne une fois sa carte précédente dans ce flux fermée. Une personne n'a jamais deux cartes ouvertes dans le flux en même temps. Utilisez cette option pour des événements qui peuvent se produire plusieurs fois, comme un invité de retour ou un processus annuel.
- **Actif** -- activez ou désactivez le déclencheur sans le supprimer.

:::tip
Associez un déclencheur **Formulaire · Soumis** au modèle **Suivi d'un nouveau visiteur** pour transformer votre formulaire « Carte de contact » ou « Je suis nouveau » en un parcours de suivi automatique.
:::

### Gérer les déclencheurs {#managing-triggers}

L'onglet **Déclencheurs** répertorie chaque déclencheur avec son événement (ou **Selon un calendrier · Hebdomadaire**, etc.) et un résumé de ses conditions, comme *Respecter TOUTES les conditions (2)*. Cliquez sur un déclencheur pour le modifier. Les icônes de chaque ligne vous permettent de :

- **Exécuter maintenant** -- appliquer le déclencheur aux personnes qui correspondent déjà, au lieu d'attendre le prochain événement. Pour un déclencheur de calendrier, cela applique la règle immédiatement. Pour **Personne · Créée** ou **Personne · Modifiée**, il vérifie chaque personne de votre annuaire par rapport aux conditions. Pour **Groupe · Membre ajouté** ou **Liste · Membre ajouté**, il ajoute les membres actuels du groupe ou de la liste nommé dans une condition **Groupe** ou **Liste** (le déclencheur doit en avoir une). Les autres types d'événements ne peuvent pas être exécutés à la demande. Une fois terminé, un message indique *« Appliqué à 12 personnes ; 3 ignorées (déjà dans le flux). »* **Une seule fois par personne** et la règle de période de répétition s'appliquent toujours.
- **Suspendre l'automatisation** -- arrêter le déclencheur sans le supprimer. La suspension met aussi en attente les exécutions qui attendent encore, et la ligne affiche un badge **Suspendu**. **Reprendre l'automatisation** le réactive et laisse poursuivre les exécutions en attente.
- L'icône de corbeille supprime le déclencheur. Les cartes qu'il a déjà créées restent sur le tableau, marquées *(déclencheur supprimé)*.

### Historique d'exécution {#execution-history}

Sous la liste des déclencheurs, **Historique d'exécution** enregistre chaque fois qu'un déclencheur s'est déclenché, avec **Quand**, le **Déclencheur** concerné, la **Personne** visée, un **Statut** et le nombre de **Tentatives** nécessaires. Cliquez sur **Actualiser** pour mettre la liste à jour. Les statuts sont :

- **Réussi** -- la carte a été créée.
- **En attente** -- la première tentative a échoué et B1 réessaiera ; les nouvelles tentatives suivent environ 5 minutes, 30 minutes, 2 heures, 12 heures et 24 heures plus tard.
- **Échoué** -- six tentatives ont échoué. Passez la souris sur le statut pour voir la dernière erreur, puis cliquez sur **Réessayer** une fois la cause corrigée.
- **Suspendu** -- l'exécution est en attente parce que son déclencheur a été suspendu (ou que vous avez suspendu cette exécution). Utilisez **Reprendre** pour la laisser continuer, **Réessayer** pour la tenter immédiatement, ou **Suspendre** sur une exécution en attente pour la retenir.

Une exécution réessayée ne crée jamais une deuxième carte pour la même personne : si la carte existe déjà, l'exécution est marquée comme réussie et rien n'est ajouté.

## Confirmations d'affectation de service {#serving-assignment-confirmations}

Un type particulier de flux de travail peut assurer le suivi des [demandes de service](./plans.md#assigning-team-members) jusqu'à ce que chaque bénévole accepte ou refuse. Au lieu de personnes, chaque carte de ce tableau suit **une seule affectation** -- une personne, sur un poste, dans un plan. Deux rôles ou deux services pour la même personne donnent lieu à des cartes distinctes. Cette option est facultative : rien ne change pour un plan tant que vous ne sélectionnez pas un flux de confirmation dans ses paramètres.

### Mettre en place un flux {#setting-one-up}

1. Sur la page Flux de travail, cliquez sur **Ajouter un flux de travail** et choisissez le modèle **Confirmation d'affectation de service**. (Ou démarrez un **flux de travail vierge** et réglez sa **finalité** sur **Confirmation d'affectation de service**.) La création à partir du modèle exige l'autorisation d'envoyer des textos, puisqu'il comprend une étape de texto.
2. Examinez les étapes. Le modèle comprend :
   - **Demander et attendre la réponse** -- envoie la demande de service par courriel et par texto, attend 2 jours, envoie un courriel de rappel, attend encore 1 jour, puis fait avancer la carte automatiquement.
   - **Appeler le bénévole pour une demande sans réponse** -- une étape où une personne appelle le bénévole, avec une échéance dans 1 jour. Définissez un **Responsable par défaut** sur cette étape. S'il n'en a pas, la carte va au responsable du ministère, ou à l'équipe du ministère s'il n'y en a pas.
3. Modifiez les attentes, les messages et les étapes pour les adapter à votre église.
4. Ouvrez les [paramètres d'un plan](./plans.md#plan-settings) et choisissez ce flux de travail sous **Flux de confirmation**.

Ces flux utilisent une action **Envoyer une demande de service** au lieu de **Envoyer un courriel** et **Envoyer un texto**. Choisissez **Courriel** ou **Message texte** et, facultativement, rédigez un **message de demande**. La demande comprend toujours le rôle, le plan, la date du service et un lien pour répondre ; vous pouvez utiliser `{{planName}}`, `{{positionName}}` et `{{serviceDate}}` dans votre message. Laissez le message vide pour utiliser la demande par défaut. Les préférences de notification des bénévoles, leur consentement aux textos, votre fournisseur de messages texte et l'approbation de courriel de votre église s'appliquent tous, et toute tentative ignorée ou bloquée est consignée sur la carte. **Envoyer un courriel**, **Envoyer un texto** et **Ajouter au flux de travail** ne sont pas disponibles sur ces tableaux.

L'onglet **Déclencheurs** d'un flux de confirmation explique comment les cartes sont démarrées plutôt que d'offrir des déclencheurs, et ces flux n'apparaissent pas dans les listes **Ajouter au flux de travail** des personnes.

### Comment les cartes sont démarrées et fermées {#how-cards-are-started-and-closed}

- Les cartes démarrent lorsque vous **avisez** les bénévoles d'un plan publié (voir [Avis aux bénévoles](./plan-validation.md#notifying-volunteers)). Chaque nouvelle affectation sans réponse reçoit une seule carte. Enregistrer, publier, copier ou remplir automatiquement un plan ne contacte personne par soi-même, et les plans provisoires n'envoient rien.
- Les bénévoles reçoivent toujours l'alerte habituelle dans l'application. Le suivi par courriel et par texto provient du flux de travail.
- Lorsque le bénévole **accepte ou refuse**, sa carte se ferme automatiquement, ainsi que toutes les tâches de suivi qui y sont liées.
- Le tiroir de la carte affiche le poste, la date du service et un lien vers le plan. Au lieu de **Terminer**, le bouton indique **Enregistrer le suivi effectué**. Cliquer dessus consigne qu'un suivi a été fait, mais la carte reste ouverte et assignée (affichée comme **En attente de réponse**) jusqu'à ce que le bénévole réponde ou que la date limite de réponse soit dépassée.
- La date limite de réponse est la fin du dernier horaire de service auquel l'équipe du poste participe. Si le plan ne comporte aucun horaire correspondant, c'est la fin de la journée de service. Si personne n'a répondu à ce moment-là, la carte se ferme avec la mention **Date limite de réponse dépassée** et une tâche **Examiner la demande de service sans réponse** est transmise au responsable actuel de la carte ou au responsable du ministère, afin que quelqu'un décide comment couvrir le poste. L'affectation reste **Non confirmée**.
- Retirer l'affectation, changer sa personne, son poste ou la date du plan, repasser le plan en provisoire, ou faire passer le plan à un autre flux de confirmation ferme la carte. Une carte fermée n'est jamais rouverte par un autre **Avis** ; ajoutez une nouvelle affectation pour envoyer une nouvelle demande.

:::info
Pour les demandes envoyées par un flux de confirmation, les [rappels aux bénévoles](./plans.md#volunteer-reminders) ne sont envoyés qu'aux bénévoles ayant **accepté**, afin que les personnes en attente de réponse ne reçoivent pas de rappels en plus des relances du flux de travail.
:::

## Mes cartes {#my-cards}

Les bénévoles et le personnel n'ont pas besoin de fouiller tous les tableaux pour retrouver leur travail. La liste **Mes cartes**, sur la page **Mon travail**, affiche chaque carte assignée à l'utilisateur actuel, tous flux confondus. Pour y accéder, cliquez sur **Mes cartes** en haut de la page Flux de travail, ou ouvrez **Service > Mon travail** dans le menu de navigation rapide. Cliquer sur une carte ouvre son panneau de détails directement sur la page Mon travail, où vous pouvez traiter la carte ou la retirer sans quitter la page. Si vous pouvez consulter les flux de travail, le panneau comporte aussi un lien **Ouvrir le tableau du flux de travail** vers le tableau auquel appartient la carte.

## Rapports {#reports}

Ouvrez un flux de travail et cliquez sur **Rapports** pour voir les statistiques de ce flux :

- **En retard** -- le nombre de cartes ayant dépassé leur date d'échéance.
- **Cartes par étape** -- le nombre de cartes actuellement sur chaque étape, affiché sous forme de graphique en colonnes.
- **Terminées (30 jours)** -- le débit des 30 derniers jours, affiché sous forme de graphique linéaire.

Utilisez-les pour repérer les goulets d'étranglement -- par exemple, une étape où les cartes s'accumulent sans jamais avancer.

## Qui peut faire quoi {#who-can-do-what}

L'accès aux flux de travail provient de la section **Tâches** des autorisations d'un rôle (voir [Rôles et autorisations](../settings/roles-permissions.md)), selon trois niveaux :

| Vous voulez... | Nécessite |
|---|---|
| Traiter les cartes qui vous sont assignées (ou à vos groupes) depuis **Mon travail**, ajouter des notes, les terminer | Rien de plus -- tout membre du personnel connecté dispose de **Mon travail** |
| Ouvrir la liste des **Flux de travail**, ouvrir les tableaux, lire les cartes, voir les déclencheurs et les rapports | Autorisations **Consulter** les tâches et flux de travail |
| Glisser et modifier n'importe quelle carte, ajouter des cartes, utiliser les actions groupées, renommer ou supprimer des tâches | Autorisations **Modifier** les tâches et flux de travail (cartes et tâches) |
| Ajouter, modifier, dupliquer ou supprimer des flux de travail et des étapes, configurer les actions et l'acheminement, gérer les déclencheurs, exécuter ou suspendre l'automatisation | Autorisation **Admin** (gestion) des tâches et flux de travail |

Sans le niveau de consultation, la page Flux de travail affiche *« Vous n'avez pas accès à cette section. »*, et une carte ouverte depuis **Mon travail** n'a ni lien **Ouvrir le tableau du flux de travail** ni liste d'étapes. Créer un flux de travail **Confirmation d'affectation de service** à partir de son modèle exige aussi l'autorisation d'envoyer des textos, car le modèle comprend une étape de texto.

## Articles connexes {#related-articles}

- [Tâches](./tasks.md) -- les actions individuelles sur lesquelles reposent les cartes des flux de travail
- [Formulaires](../forms/index.md) -- créez les formulaires qui peuvent déclencher des flux de travail
- [Groupes](../groups/index.md) -- les groupes dans lesquels une action **Ajouter au groupe** peut placer des personnes
- [Plans de service](./plans.md) -- choisissez un flux de confirmation pour les demandes de service d'un plan
- [Rôles et autorisations](../settings/roles-permissions.md) -- contrôlez qui peut consulter, modifier et gérer les flux de travail
