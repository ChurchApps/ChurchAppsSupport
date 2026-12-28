---
title: "Faire un don dans le portail des membres B1.church"
sidebar_label: "Faire un don"
description: "Faites un don ponctuel ou récurrent à votre église via B1.church, avec ou sans compte, puis consultez votre historique de dons."
---

# Faire un don

<div class="article-intro">

Il existe deux façons de faire un don via le site B1.church de votre église : la page de dons publique (connexion non requise) et la page de dons pour les membres (connexion requise). Les deux utilisent un formulaire de don sécurisé fourni par le fournisseur de paiement de votre église (la plupart des églises utilisent Stripe).

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Pour les dons publics, aucun compte n'est nécessaire -- rendez-vous simplement sur la page **Donner** de votre église.
- Pour les dons de membres avec suivi de l'historique et modes de paiement enregistrés, [connectez-vous](../getting-started/logging-in.md) d'abord à votre compte.

</div>

## Page de dons publique (connexion non requise) {#public-donation-page-no-login-required}

Toute personne peut faire un don sans créer de compte :

1. Accédez à la page **Donner** de votre église.
2. Le formulaire de don s'affiche à gauche de la page. Si votre église utilise Stripe, choisissez d'abord votre mode de paiement : **Carte de crédit/débit** ou **Compte bancaire (ACH)** (**Compte bancaire (PAD)** pour les églises canadiennes). Ensuite, choisissez **Faire un don** pour un don ponctuel, ou **Faire un don récurrent** pour donner selon un calendrier, en choisissant la **Fréquence** (**Hebdomadaire**, **Aux deux semaines**, **Mensuelle**, **Trimestrielle** ou **Annuelle**) et la **Date de début**. Les dons par compte bancaire ne sont possibles qu'en version ponctuelle ; ces boutons disparaissent donc lorsque vous choisissez un compte bancaire.
3. Saisissez votre **prénom**, votre **nom** et votre **courriel**, puis complétez la vérification **Je ne suis pas un robot**. Pour un don par carte, saisissez les coordonnées de votre carte ; pour un compte bancaire, vous vous connecterez à votre banque par l'intermédiaire de Stripe pour le relier (« Vous vous connecterez à votre banque pour autoriser la connexion. Vos identifiants ne sont jamais partagés. »).
4. Sous **Fonds**, saisissez un **montant** et choisissez le **fonds**. Si votre église a ajouté une description pour le fonds, elle apparaît en dessous. Cliquez sur **Ajouter** pour répartir votre don entre plusieurs fonds, et sur l'icône rouge de retrait pour en retirer un.
5. Vous pouvez éventuellement ajouter une **note (facultatif)**. Si votre église permet aux donateurs de couvrir les frais de traitement, cochez « J'ajoute généreusement » les frais « pour couvrir les frais de transaction afin que vous conserviez 100 % de mon don. » Le **Montant total du don** se met à jour en dessous. Certaines églises ajoutent plutôt les frais automatiquement et affichent « Les frais de transaction de » le montant « sont appliqués. »
6. Cliquez sur **Donner** pour finaliser votre don. Un message vert « Merci pour votre don ! » remplace le formulaire.

Pour un don ponctuel par carte d'au moins 0,50 $, un bouton **Apple Pay** ou **Google Pay** peut apparaître au-dessus des champs de carte lorsque votre appareil le permet, suivi de **Ou payer avec** et des champs habituels.

Pour donner sans que votre nom apparaisse sur le don, cochez **Donner anonymement (dons ponctuels seulement)**. Les champs de nom et l'option récurrente disparaissent alors.

À droite de la page, sous **Gérer les dons**, vous trouverez un lien **Instructions pour le paiement ACH** si vous préférez donner par virement bancaire. Un bouton **Connexion** est aussi disponible (ainsi qu'un lien **Connectez-vous pour gérer les dons existants** sous le formulaire) si vous souhaitez vous connecter pour accéder à des fonctionnalités supplémentaires, comme l'historique des dons.

L'écran **Dons** du portail des membres (`/mobile/donate`) affiche le même formulaire lorsque vous êtes déconnecté, sous le titre « Soutenir » votre église, avec « Vous avez déjà un compte ? **Connectez-vous pour gérer les dons récurrents et consulter l'historique.** » en dessous. Si votre église n'a encore connecté aucun fournisseur de paiement, les visiteurs déconnectés voient plutôt « Les dons ne sont pas encore configurés pour cette église ».

:::tip
Si vous êtes déjà connecté lorsque vous visitez la page publique de dons, vous serez automatiquement redirigé vers la page de dons des membres, où vous avez accès à tout votre historique de dons et à vos moyens de paiement enregistrés. Si vous avez suivi un lien de don, le formulaire de don s'ouvre immédiatement, avec **Récurrent** présélectionné lorsque le lien le demandait.
:::

## Liens de don et codes QR {#giving-links-and-qr-codes}

Votre église peut partager un lien ou un code QR qui ouvre la page de dons avec un fonds et un montant déjà choisis, ou avec **Récurrent** déjà sélectionné pour un appel de dons « donner chaque mois ». Lorsque le lien définit le fonds, les autres fonds sont verrouillés et **Ajouter** est masqué ; lorsqu'il définit le montant, le champ **Montant** est aussi verrouillé -- vous donnez ainsi exactement ce que l'appel demandait. Vous pouvez toujours passer d'un don ponctuel à un don récurrent. Les membres connectés arrivent sur le formulaire de don avec le choix récurrent reporté ; le fonds et le montant du lien ne s'appliquent qu'au formulaire pour les invités.

## Page de dons des membres (connecté) {#member-donation-page-logged-in}

Lorsque vous êtes connecté, la page **Dons** du portail des membres affiche un bouton **Donner** et un bouton **Imprimer un relevé** en haut, suivis de ces sections :

- **Cette année** (intitulée avec l'année en cours) -- Le total de vos dons de l'année et le nombre de dons, avec un lien **Tout l'historique**. Voir [Historique des dons](./donation-history.md) pour plus de détails.
- **Récurrent** -- Vos dons programmés, avec un lien **Gérer**.
- **Activité récente** -- Vos trois derniers dons, avec un lien **Répéter le dernier don** qui ouvre le formulaire de don.
- **Moyens de paiement** -- Vos cartes et comptes bancaires enregistrés (chacun avec sa date d'expiration, ou le courriel pour un compte PayPal), avec un lien **Gérer** pour ajouter une carte ou un compte bancaire et pour modifier ou retirer ceux qui sont enregistrés. « Aucun moyen de paiement enregistré. » tant que vous n'en ajoutez pas.
- Une carte de progression de campagne, si votre église a une campagne active -- voir [Engagements de campagne](#campaign-pledges) ci-dessous.

**Répéter le dernier don** n'apparaît qu'une fois que vous avez donné au moins une fois, et le bouton **Donner** seulement lorsque votre église accepte les dons en ligne.

Pour donner :

1. Ouvrez la page de dons depuis l'onglet **Donner** de votre église, depuis le bouton **Donner** de la section **Dons** de votre [tableau de bord d'accueil](../getting-started/navigating.md#home), ou depuis **Historique** dans la section **Dons** de votre [page Moi](../getting-started/me-page.md). Sur la page Dons, touchez **Donner** pour ouvrir le formulaire de don.
2. **Faire un don** (ponctuel) est sélectionné à l'ouverture du formulaire ; touchez **Faire un don récurrent** pour donner plutôt selon un calendrier, puis choisissez la **Date de début** et la **Fréquence**. Toucher de nouveau le choix sélectionné replie le formulaire.
3. Choisissez votre moyen de paiement. La liste déroulante **Mode** affiche vos cartes et comptes bancaires enregistrés (par exemple « Visa ****4242 »). Si vous n'en avez encore aucun, les champs de carte apparaissent plutôt sous **Saisir les coordonnées de la carte** -- avec Stripe, la carte est enregistrée automatiquement dans votre compte, donc elle figure dans la liste la prochaine fois ; pour payer par compte bancaire avec Stripe, ajoutez-le d'abord sous **Moyens de paiement** (voir [Gérer les moyens de paiement](./donation-history.md#managing-payment-methods)). Les églises qui utilisent Paystack ou Kingdom Funding offrent aussi **Saisir une nouvelle carte** dans la liste déroulante, une case **Enregistrer cette carte pour les dons futurs** et un bouton **Utiliser plutôt un moyen de paiement enregistré**.
4. Sous **Fonds**, choisissez le fonds auquel vous souhaitez donner et saisissez le **Montant** (d'au moins 0,50 $) ; cliquez sur **Ajouter** pour donner à plusieurs fonds. Une brève description du fonds apparaît en dessous lorsque votre église en a ajouté une. La liste n'affiche que les fonds que votre église propose aux donateurs, même si vous êtes membre du personnel et pouvez voir d'autres fonds dans B1 Admin. Ajoutez une **note (facultatif)** si vous le souhaitez, et cochez la case pour couvrir les frais de transaction lorsque votre église les propose.
5. Cliquez sur **Aperçu du don**. L'**Aperçu du don** indique votre nom, le moyen de paiement, le type de don, la date (ou la date de début et la fréquence pour un don récurrent), votre note, chaque fonds et son montant, les frais de transaction si vous les couvrez, et le total. Cliquez sur **Donner** pour finaliser, ou sur **Annuler** pour revenir modifier quelque chose. Pour quitter le formulaire complètement, touchez **Retour aux dons**.

Une fois votre don traité, « Merci pour votre don. » (ou « Don récurrent créé. Merci pour votre don. ») apparaît quelques secondes, et votre don s'affiche dans votre [historique des dons](./donation-history.md). Les églises qui utilisent PayPal affichent ici aussi des boutons **PayPal** pour les dons ponctuels ; après avoir approuvé dans PayPal, choisissez **Donner** pour terminer.

Si votre église n'a encore créé aucun fonds, le formulaire indique « Aucun fonds de don n'a été configuré pour cette église. Veuillez communiquer avec votre administrateur. »

:::info
Si les dons que vous avez faits ont été enregistrés dans plus d'une devise, votre total de l'année et le total de l'historique sont convertis dans la devise de votre église, avec une note **Converti aux taux de change actuels** en dessous. Les dons individuels de votre historique affichent toujours leur devise d'origine.
:::

## Moyens de paiement {#payment-methods}

Les dons sont traités en toute sécurité par le fournisseur de paiement connecté par votre église. Les moyens de paiement disponibles dépendent de ce fournisseur :

- **Stripe** -- carte de crédit ou de débit (y compris Apple Pay et Google Pay pour les dons ponctuels), ou compte bancaire (ACH aux États-Unis, débit pré-autorisé au Canada).
- **Kingdom Funding** -- carte de crédit ou de débit, ou compte bancaire (ACH), au choix avec le commutateur **Carte** / **Banque (ACH)**. Votre église peut appliquer des frais de traitement différents pour les dons bancaires ; les frais proposés à couvrir sont donc mis à jour lorsque vous passez de **Carte** à **Banque (ACH)**.
- **Paystack** (églises d'Afrique) -- cartes locales, argent mobile et virement bancaire, dans votre devise locale ; le paiement se termine dans une fenêtre Paystack sécurisée.
- **PawaPay** (argent mobile en Afrique) -- choisissez votre **réseau d'argent mobile**, saisissez votre **numéro de téléphone d'argent mobile**, et approuvez le don avec votre NIP sur ce téléphone. Voir [Donner avec l'argent mobile](#mobile-money).
- **PayPal et Venmo** -- les églises qui avaient déjà configuré PayPal affichent ici des boutons **PayPal** et **Venmo** au-dessus des champs de carte pour les dons ponctuels. Les dons récurrents utilisent les champs de carte.

Lorsque vous êtes connecté, vos moyens de paiement peuvent être enregistrés pour une utilisation future, ce qui facilite les dons la prochaine fois.

### Donner avec l'argent mobile {#mobile-money}

Lorsque votre église utilise PawaPay, le formulaire de don demande un **réseau d'argent mobile** et un **numéro de téléphone d'argent mobile** au lieu d'une carte :

1. Choisissez votre réseau et saisissez votre numéro comme vous le dites habituellement, avec ou sans l'indicatif du pays.
2. Certains réseaux demandent d'abord un code à usage unique. Le formulaire vous indique quoi composer, et vous saisissez le code sous **Code from your network**.
3. Cliquez sur **Donate**. **Approve the payment** s'affiche, et votre téléphone demande votre NIP d'argent mobile. Avec Wave, cliquez sur **Open Wave** et approuvez-le là-bas.
4. Gardez la page ouverte jusqu'à ce que « Thank you for your donation. » apparaisse.

Si vous cliquez sur **Stop waiting** et approuvez le paiement ensuite, appuyez de nouveau sur le bouton de don avec les mêmes informations. Le paiement déjà effectué est utilisé, et vous n'êtes pas invité à payer deux fois. Les dons en argent mobile sont uniquement ponctuels.

:::info Donner par compte bancaire sans se connecter
Si vous donnez en tant qu'invité (sans vous connecter) par compte bancaire, le compte doit être vérifié instantanément en vous connectant à votre banque. Si ce n'est pas possible, vous verrez « Ce compte bancaire n'a pas pu être vérifié instantanément. Veuillez donner par carte, ou connectez-vous et ajoutez le compte bancaire sous votre profil de dons. » Les comptes bancaires qui nécessitent quelques jours de vérification ne peuvent être ajoutés qu'après votre connexion.
:::

:::warning
Si votre don n'aboutit pas, vérifiez à nouveau vos coordonnées de paiement et réessayez. Si le problème persiste, communiquez avec le bureau de votre église pour obtenir de l'aide.
:::

## Engagements de campagne {#campaign-pledges}

Lorsque votre église mène une campagne de dons, une carte de campagne apparaît sur la page Dons (et sur la page publique de dons). Elle affiche le nom, les dates et la description de la campagne, une barre de progression indiquant le pourcentage atteint, et « *montant* donné sur un objectif de *objectif* • *montant* engagé ».

Si votre église permet aux membres de s'engager, les membres connectés voient aussi un bouton **S'engager** :

1. Touchez **S'engager**. La boîte de dialogue explique « Engagez un montant que vous avez l'intention de donner à cette campagne. »
2. Saisissez votre **montant d'engagement** et touchez **Enregistrer** (ou **Annuler**).

La carte affiche alors « Vous vous êtes engagé à » votre montant, la part déjà donnée, et un statut -- **Non commencé**, **En cours**, **Réalisé** ou **Au-delà de l'engagement**. Touchez **Mettre à jour l'engagement** pour modifier le montant. Les engagements sont une déclaration d'intention ; les dons faits au fonds de la campagne comptent envers eux au fur et à mesure que vous donnez.

## Étapes suivantes {#next-steps}

- [Historique des dons](./donation-history.md) -- Consulter vos dons passés et imprimer des relevés de dons
