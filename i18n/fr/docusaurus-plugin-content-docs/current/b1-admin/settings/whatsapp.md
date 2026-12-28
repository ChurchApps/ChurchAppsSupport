---
title: "Textos WhatsApp"
description: "Envoyez des textos B1 via WhatsApp : connectez le numéro propre à votre église, faites approuver les modèles de messages par Meta, et découvrez en quoi l'envoi diffère des SMS."
---

# Textos WhatsApp

<div class="article-intro">

Si vos membres utilisent WhatsApp au lieu des SMS, vous pouvez choisir WhatsApp comme fournisseur de textos de votre église. Les textos de groupe et individuels, les rappels, les demandes de service, les textos de flux de travail et les messages d'enregistrement partent alors du numéro WhatsApp propre à votre église. La configuration se fait en partie dans B1 Admin et en partie sur le site de Meta, la société qui possède WhatsApp.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un numéro de téléphone pour l'église qui peut recevoir un SMS ou un appel vocal et qui **n'est pas utilisé sur WhatsApp**. Un numéro déjà présent sur WhatsApp doit d'abord y être supprimé, et il ne peut pas être utilisé dans l'application WhatsApp ou WhatsApp Business tant qu'il est connecté à B1.
- Un compte Facebook pour la personne qui effectue la configuration
- Une carte de paiement pour les frais de messages de Meta
- L'adresse web de la politique de confidentialité de votre église, que Meta demande lors de la publication de votre application
- Un utilisateur de B1 Admin qui peut modifier les paramètres de l'église et envoyer des textos
- L'autorisation des personnes à qui vous enverrez des messages (voir [Obtenir l'autorisation](#getting-permission))

</div>

## En quoi WhatsApp diffère des SMS {#how-whatsapp-differs-from-sms}

- **Meta approuve d'abord la formulation.** B1 envoie chaque message WhatsApp à l'aide d'un **modèle**, c'est-à-dire une formulation que Meta a examinée. Un modèle peut comporter des champs vides que vous remplissez à chaque envoi. B1 vous propose deux modèles généraux à soumettre, afin que vous puissiez commencer sans rédiger les vôtres.
- **Meta facture directement votre église.** Le prix dépend du type de message et du pays du destinataire. Les messages marketing, qui comprennent les annonces générales, coûtent généralement plus cher que les messages utilitaires comme les rappels. Voir [les tarifs de Meta](https://business.whatsapp.com/products/platform-pricing).
- **Les nouveaux comptes ont une limite quotidienne.** Vous pouvez commencer des conversations avec jusqu'à 250 personnes différentes en 24 heures. La vérification de votre organisation auprès de Meta est un moyen de porter cette limite à 2 000.
- **La livraison n'est pas garantie.** Meta peut limiter le nombre de messages marketing qu'une personne reçoit, et il ne les livre pas aux numéros des États-Unis.
- **Les messages sont plus courts.** Un message que vous rédigez vous-même peut comporter jusqu'à 900 caractères, et ses sauts de ligne sont supprimés.

## Configurer votre compte Meta {#set-up-your-meta-account}

Gardez une note privée ouverte pendant le travail. Vous allez recueillir trois valeurs pour B1 : un **jeton d'accès** (access token), un **WhatsApp Business Account ID** et un **identifiant de numéro de téléphone** (phone number ID).

:::info
Meta modifie souvent ses écrans, donc un bouton peut porter un nom légèrement différent de celui indiqué ici. Le [guide de démarrage de Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) contient les étapes les plus récentes.
:::

### 1. Créer une application Meta {#create-a-meta-app}

1. Allez sur le [tableau de bord des applications Meta](https://developers.facebook.com/apps/), connectez-vous, puis cliquez sur **Create App**.
2. Saisissez un nom, comme celui de votre église, et une adresse e-mail de contact.
3. Choisissez **Connect with customers through WhatsApp**, puis cliquez sur **Next**.
4. Choisissez le portefeuille commercial de votre église, ou créez-en un si vous n'en avez pas encore.
5. Terminez les écrans restants et cliquez sur **Create app**.
6. Cliquez sur **Start using the API**. Dans **API Setup**, sélectionnez votre compte ou cliquez sur **Create a WhatsApp Business account**.
7. Copiez l'identifiant du compte. C'est votre **WhatsApp Business Account ID**. Meta l'appelle désormais **Messaging account ID** sur certains écrans.

### 2. Ajouter votre numéro de téléphone {#add-your-phone-number}

1. Dans **API Setup**, ajoutez le numéro de téléphone de votre église. Meta vous fournit aussi un numéro de test, mais ne l'utilisez pas dans B1.
2. Saisissez le nom de votre église comme nom d'affichage. C'est le nom que les personnes voient dans WhatsApp.
3. Saisissez le code que Meta envoie au numéro par SMS ou par appel vocal.
4. Sélectionnez votre numéro dans la liste **From** et copiez son **Phone number ID**. C'est un long identifiant, et non le numéro de téléphone lui-même.
5. Dans [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), ajoutez un moyen de paiement au compte.

### 3. Créer un jeton d'accès permanent {#create-a-permanent-access-token}

Le jeton proposé par **API Setup** sert aux tests et cesse de fonctionner rapidement. Créez plutôt un jeton permanent :

1. Ouvrez [Meta Business Settings](https://business.facebook.com/settings/) et cliquez sur **System users**.
2. Cliquez sur **Add**, saisissez un nom comme *B1*, et choisissez le rôle **Admin**.
3. Sélectionnez le nouvel utilisateur système et cliquez sur **Assign assets**.
4. Sélectionnez votre application et activez **Manage app**. Sélectionnez ensuite votre compte WhatsApp et activez le contrôle total. Si Meta liste séparément un compte WhatsApp et un compte de messagerie, faites-le pour les deux.
5. Cliquez sur **Assign assets**. La modification peut mettre quelques minutes à apparaître.
6. Cliquez sur **Generate token**, sélectionnez votre application, puis choisissez l'option d'un jeton qui n'expire jamais.
7. Sélectionnez les autorisations **whatsapp_business_messaging** et **whatsapp_business_management**.
8. Cliquez sur **Generate token** et copiez le jeton.

:::warning
Quiconque détient ce jeton peut envoyer des messages que votre église paie. Ne l'envoyez pas par e-mail et ne le partagez pas dans une conversation.
:::

## Connecter WhatsApp dans B1 Admin {#connect-whatsapp-in-b1-admin}

1. Sur la page **Settings**, cliquez sur **Texting** dans la liste de gauche, puis cliquez sur **Modifier** dans la section **Texting**.
2. Réglez **Provider** sur **WhatsApp**.
3. Saisissez votre **Access Token**, votre **WhatsApp Business Account ID** et votre **Phone Number ID**.
4. Cliquez sur **Enregistrer**.

L'enregistrement remplace votre fournisseur de textos précédent. Si vous revenez plus tard à ce fournisseur, vous devez saisir à nouveau ses clés.

### Enregistrer votre numéro {#register-the-number}

Meta n'envoie pas de messages depuis votre numéro tant qu'il n'est pas enregistré. Ajoutez et vérifiez d'abord le numéro auprès de Meta, comme décrit dans [Ajouter votre numéro de téléphone](#add-your-phone-number).

1. Après avoir enregistré vos informations WhatsApp, ouvrez à nouveau la section **Texting** avec **Modifier**. Repérez **WhatsApp number**, qui affiche votre numéro, son nom d'affichage, et s'il est **Connected** ou **Not connected**.
2. S'il est **Not connected**, saisissez un **NIP à 6 chiffres**. Si le numéro possède déjà un NIP de vérification en deux étapes, saisissez celui-là. Sinon, choisissez-en un nouveau : il devient le NIP du numéro.
3. Cliquez sur **Register number**. Lorsque cela fonctionne, vous voyez *The number is registered with Meta.*

B1 n'enregistre pas le NIP ; conservez-le donc avec les autres mots de passe de votre église.

Si Meta approuve plus tard un nouveau nom d'affichage pour le numéro, cliquez sur **Register again** pour que le nouveau nom prenne effet. Vous n'en avez besoin à aucun autre moment.

:::warning
Meta bloque un numéro pendant 72 heures après 10 tentatives d'enregistrement. Si vous obtenez une erreur, lisez-la avant de réessayer.
:::

### Connecter les réponses et les résultats de livraison {#connect-replies}

Cela permet à B1 d'enregistrer les réponses STOP et de marquer les messages qui n'ont pas pu être livrés. Votre église en a besoin avant d'envoyer des messages aux membres.

1. Dans B1 Admin, revenez à la section **Texting**. Si elle est fermée, cliquez sur **Modifier**. Copiez les deux champs en lecture seule : **Inbound (STOP) webhook URL** et **Webhook verify token**.
2. Dans le [tableau de bord des applications Meta](https://developers.facebook.com/apps/), ouvrez votre application. Allez dans **Use cases**, cliquez sur **Customize** à côté du cas d'utilisation WhatsApp, et ouvrez **Configuration**.
3. Collez l'URL entrante dans **Callback URL** et le jeton de vérification dans **Verify token**, puis cliquez sur **Verify and save**.
4. Dans la liste des champs de webhook, abonnez-vous à **messages**.
5. Cliquez sur **Publish** dans le menu de l'application et complétez ce que Meta demande, comme une icône d'application et l'adresse de votre politique de confidentialité. Tant que l'application n'est pas publiée, Meta peut n'envoyer à B1 que des événements de test, et les vraies réponses STOP seraient manquées.

Vous devez aussi soumettre au moins un modèle général depuis B1 Admin, comme décrit ci-dessous. Cette étape indique à Meta d'envoyer les réponses de votre compte à votre application.

## Faire approuver vos modèles {#get-your-templates-approved}

Une fois WhatsApp enregistré, une zone **Message templates** apparaît dans la section **Texting**. Elle contient deux modèles généraux :

| Modèle | Utilisé pour | Catégorie Meta |
|---|---|---|
| **Reminder** | Rappels d'événements, de service et de tâches, demandes de bénévoles et messages d'enregistrement | Utility |
| **General announcement** | Tout ce que votre personnel rédige lui-même, y compris les textos de groupe et les textos de flux de travail | Marketing |

1. Choisissez une **Language** : English, Français, Português ou Kiswahili.
2. Sous chaque modèle, cliquez sur **Submit to Meta**. Le nom de votre église est ajouté à la formulation pour vous.
3. Rouvrez la section plus tard pour vérifier l'état : **In review**, **Approved** ou **Rejected**. L'examen peut prendre jusqu'à 24 heures.

Par exemple, le rappel en anglais se lit ainsi :

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Soumettez chaque modèle général dans une seule langue, celle que la plupart de vos membres lisent. B1 ne choisit pas une langue pour chaque personne. Le mot de réponse est STOP dans toutes les langues.

Si seul **General announcement** est approuvé, les rappels partent avec lui. L'inverse n'est pas vrai : tant que **General announcement** n'est pas approuvé, le personnel ne peut envoyer que les modèles que votre église a rédigés.

:::info
Meta décide de la catégorie finale et peut refuser un modèle ou modifier sa catégorie plus tard. S'il le refuse, la raison apparaît sous le modèle.
:::

### Rédiger vos propres modèles {#writing-your-own-templates}

Pour les messages que vous envoyez souvent, comme un message d'accueil pour les visiteurs, rédigez un modèle dans [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Une formulation précise est plus claire pour Meta qu'une annonce générale, et elle conserve ses sauts de ligne.

- Marquez chaque champ vide avec des doubles accolades, comme `{{first_name}}` ou `{{1}}`, et n'utilisez chaque champ qu'une seule fois.
- Placez du texte avant le premier champ et après le dernier. Meta n'accepte pas un modèle qui commence ou se termine par un champ vide.
- Gardez les champs dans le corps du message. B1 ne peut pas utiliser de modèles avec une image, une vidéo ou un document en haut, ni avec des champs dans l'en-tête ou les boutons.

Les modèles approuvés apparaissent sous **Your own templates** dans la section **Texting** et dans la fenêtre Texto.

## Envoyer un message test {#send-a-test-message}

Essayez avec votre propre numéro avant d'écrire aux membres :

1. Ouvrez votre propre fiche dans B1 Admin et vérifiez que votre numéro de mobile est correct.
2. Cliquez sur **Envoyer un message texte**, rédigez un message court, puis cliquez sur **Envoyer**.
3. Lorsque le message arrive dans WhatsApp, répondez **STOP**. Après un moment, B1 devrait indiquer que vous vous êtes désabonné des textos.
4. Répondez **START** pour recevoir à nouveau des messages.

Si le message arrive mais que STOP n'a aucun effet, reprenez [Connecter les réponses et les résultats de livraison](#connect-replies).

## Envoyer des messages {#sending-messages}

Le bouton **Texto** fonctionne aux mêmes endroits qu'avec [d'autres fournisseurs de textos](./church-settings.md#texting). Dans la fenêtre Texto :

- **Pour utiliser l'un de vos propres modèles**, choisissez-le sous **WhatsApp template** et remplissez chaque **Blank**. Le message final s'affiche sous les champs. Cliquez sur une puce comme **First Name** pour placer un champ de fusion dans un champ vide.
- **Pour rédiger vous-même un message**, laissez **Write your own message** sélectionné. Il part à l'intérieur du modèle **General announcement**, sur une seule ligne, avec jusqu'à 900 caractères.

Les [textos de flux de travail](../serving/workflows.md#sending-a-text) n'ont pas de liste de modèles. Si le texte final correspond mot pour mot à l'un de vos modèles approuvés, à l'exception des champs vides, B1 utilise ce modèle. Sinon, il utilise **General announcement**. Les rappels et les messages d'enregistrement fonctionnent de la même manière, mais utilisent **Reminder**.

Les réponses autres que STOP et START n'apparaissent pas dans B1.

:::warning
Ne comptez pas uniquement sur WhatsApp pour joindre les parents en cas d'urgence. Un message peut être retardé, voire ne jamais être livré ; prévoyez donc toujours un second moyen de les joindre.
:::

### Numéros de téléphone {#phone-numbers}

Il est préférable d'enregistrer les numéros avec l'indicatif du pays, comme +234 803 123 4567. Si un numéro n'a pas d'indicatif, B1 utilise le pays du numéro WhatsApp de votre église. Pour une église ayant un numéro nigérian, 0803 123 4567 devient +234 803 123 4567.

## Obtenir l'autorisation {#getting-permission}

Meta exige que les personnes acceptent avant que vous ne leur écriviez. La personne doit vous donner son numéro de mobile et confirmer qu'elle souhaite recevoir des messages de votre église, et le nom de votre église doit être clair au moment de l'acceptation. Un formulaire papier ou un formulaire sur votre site convient. Conservez une trace de qui a accepté, et respectez les lois sur la confidentialité de votre pays.

Les membres activent eux-mêmes les rappels avec **WhatsApp messages** dans leurs [Préférences de notification](../../b1-church/getting-started/notification-preferences.md).

Toute personne peut répondre **STOP** pour se désabonner. L'exception est une personne qui masque son numéro de téléphone derrière un nom d'utilisateur WhatsApp. B1 ne peut pas savoir qui a envoyé ce STOP ; si quelqu'un vous dit qu'il reçoit toujours des messages, retirez son numéro de mobile de sa fiche dans B1 Admin.

## Dépannage {#troubleshooting}

- **"Your templates could not be loaded"** -- Le jeton d'accès ou le WhatsApp Business Account ID est incorrect, ou le jeton n'a pas l'autorisation **whatsapp_business_management**. Vérifiez que vous n'avez pas saisi le phone number ID dans le mauvais champ.
- **Meta can't verify the callback URL** -- Copiez à nouveau l'**Inbound (STOP) webhook URL** et le **Webhook verify token** depuis B1 Admin. Les deux doivent correspondre exactement.
- **"The template was submitted, but Meta did not connect replies"** -- Votre modèle est correct, mais les réponses STOP n'atteindront pas B1. Vérifiez que l'utilisateur système a le contrôle total de l'application et du compte WhatsApp. Soumettez ensuite à nouveau un modèle général, dans une autre langue si besoin.
- **"Meta has not approved any of your WhatsApp templates yet"** -- Soumettez les modèles généraux, ou attendez que Meta termine son examen.
- **"No approved WhatsApp template fits this message"** -- **General announcement** n'est pas encore approuvé, et le message ne correspond à aucun de vos propres modèles.
- **"Your number could not be loaded"** -- Vérifiez le jeton d'accès et le **Phone Number ID**.
- **L'enregistrement échoue avec l'erreur 133005** -- Le NIP est incorrect. Si vous l'avez oublié, ouvrez les paramètres du numéro dans WhatsApp Manager et modifiez-le sous **Two-step verification**.
- **L'enregistrement échoue avec l'erreur 133016** -- Il y a eu trop de tentatives. Attendez 72 heures, puis réessayez.
- **Chaque message échoue** -- Vérifiez que le numéro apparaît comme [**Connected**](#register-the-number), que le compte a un moyen de paiement, et que le **Phone Number ID** dans B1 correspond à votre propre numéro et non au numéro de test de Meta.
- **Certains messages échouent** -- La personne n'utilise peut-être pas WhatsApp sur ce numéro, vous avez peut-être atteint votre limite quotidienne, ou Meta a pu retenir un message marketing.

## Articles connexes {#related-articles}

- [Paramètres de l'église : textos](./church-settings.md#texting) -- Autres fournisseurs de textos
- [Envoyer un texto aux membres d'un groupe](../groups/group-members.md#texting-group-members) -- Écrire à un groupe entier
- [Rappels d'événements](../calendars/event-reminders.md) -- Rappeler aux personnes les événements à venir
- [Préférences de notification](../../b1-church/getting-started/notification-preferences.md) -- Ce que les membres peuvent contrôler
