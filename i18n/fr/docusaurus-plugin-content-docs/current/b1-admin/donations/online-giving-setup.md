---
title: "Configuration des dons en ligne"
description: "Connectez Stripe, Kingdom Funding, Paystack ou PawaPay à B1 Admin pour que vos membres puissent donner en ligne via votre site B1.church et que les dons soient synchronisés avec vos registres."
---

# Configuration des dons en ligne

<div class="article-intro">

B1 Admin s'intègre à **Stripe**, **Kingdom Funding**, **Paystack** (pour les églises en Afrique) et **PawaPay** (argent mobile en Afrique) afin que vos membres puissent donner en ligne via votre site B1.church. Une fois configurés, les dons en ligne apparaissent automatiquement dans vos registres de dons, aux côtés des dons saisis manuellement, ce qui garde toutes les informations dans un seul système.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez vos [fonds de dons](funds.md) pour que les donateurs puissent affecter leurs dons
- Créez un compte Stripe sur [stripe.com](https://stripe.com) et activez-le (sortez-le du mode test)
- Ayez à portée de main vos identifiants de connexion à B1 Admin

</div>

## Configurer Stripe

1. Créez un compte sur [stripe.com](https://stripe.com) si vous n'en avez pas déjà un. Assurez-vous d'**activer votre compte** et de le sortir du mode test.
2. Dans Stripe, allez dans **Développeurs > Clés API**.
3. Copiez votre **Clé publiable**.
4. Connectez-vous à [B1 Admin](https://admin.b1.church/).
5. Allez dans **Paramètres** et ouvrez la section **Dons**.
6. Cliquez sur **Modifier** dans la section **Dons**.
7. Définissez le **Fournisseur** sur **Stripe**.
8. Collez votre Clé publiable dans le champ **Clé publique**.
9. Retournez dans Stripe et révélez votre **Clé secrète** (vous ne pouvez la voir qu'une seule fois, enregistrez-la donc dans un endroit sûr).
10. Collez la Clé secrète dans le champ **Clé secrète** et cliquez sur **Enregistrer**.

:::warning
Votre Clé secrète Stripe n'est affichée qu'une seule fois. Copiez-la dans un endroit sûr avant de quitter le tableau de bord Stripe. Si vous la perdez, vous devrez générer une nouvelle clé.
:::

:::info
Toute personne pouvant modifier les paramètres de votre église reçoit un courriel lorsque les dons en ligne sont configurés ou que leur compte change. Voir [Courriel lors d'une modification des paramètres de dons](giving-settings.md#change-alerts).
:::

## Choisir votre devise {#choosing-your-currency}

Après avoir sélectionné Stripe comme fournisseur, une liste déroulante **Devise** apparaît à côté de vos clés API. Choisissez la devise qui correspond à la devise de règlement de votre compte Stripe afin que les dons soient débités correctement.

Si vous n'avez pas encore enregistré de devise, la liste déroulante affiche par défaut la devise du pays de votre église, indiquée lors de l'inscription, au lieu du dollar américain. Vérifiez qu'elle correspond à votre compte Stripe avant d'enregistrer.

Si votre église n'accepte pas de dons en ligne, laissez le **Fournisseur** sur **Aucun** et choisissez tout de même une **Devise** -- la liste comprend alors toutes les devises, avec la mention « La devise dans laquelle votre église enregistre les dons. » Les dons saisis à la main par lots sont enregistrés dans cette devise, et les totaux des dons sont affichés dans cette devise.

Les devises prises en charge incluent USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL et PHP. Vous pouvez confirmer ou modifier la devise par défaut de votre compte dans votre [tableau de bord Stripe](https://dashboard.stripe.com/settings/currencies).

:::info
La devise que vous sélectionnez ici est utilisée pour les dons ponctuels, les abonnements récurrents, le calcul des frais et les rapports de dons. Si vous changez de devise plus tard, seuls les nouveaux dons et abonnements utiliseront la nouvelle devise -- les dons récurrents existants continuent dans la devise dans laquelle ils ont été créés.
:::

:::warning
Assurez-vous que votre compte Stripe est configuré pour accepter la devise choisie. Si votre compte Stripe ne prend pas en charge la devise sélectionnée, les dons échoueront lors du paiement.
:::

## Apple Pay et Google Pay

Les églises qui utilisent Stripe obtiennent automatiquement les boutons Apple Pay et Google Pay sur la page de dons publique. Les boutons apparaissent au-dessus des champs de carte pour les dons ponctuels, une fois que le donateur a choisi un fonds et un montant, et uniquement si le navigateur ou l'appareil du donateur dispose d'un portefeuille configuré. Les dons récurrents utilisent toujours les champs de carte ou de compte bancaire.

Google Pay ne nécessite aucune configuration. Apple Pay exige que le domaine de votre page de dons soit enregistré auprès de Stripe ; B1 l'enregistre la première fois que la page de dons se charge sur votre domaine. Si le bouton Apple Pay n'apparaît pas sur un iPhone, vérifiez **Paramètres > Domaines des méthodes de paiement** dans votre tableau de bord Stripe et confirmez que votre domaine `votresousdomaine.b1.church` (ou personnalisé) figure dans la liste et est vérifié.

## Dons anonymes

Les donateurs sur la page de dons publique peuvent cocher **Donner anonymement**. Un don anonyme est enregistré sans donateur associé, il est tout de même affecté au fonds choisi par le donateur, et il apparaît comme **Anonyme** dans vos lots et vos rapports. L'adresse e-mail du donateur reste obligatoire afin que le reçu puisse être envoyé, mais aucune fiche de personne n'est créée. Les dons anonymes sont uniquement ponctuels et n'apparaissent sur aucun relevé de dons.

## Dons récurrents échoués {#failed-recurring-gifts}

Lorsqu'un don récurrent sur Stripe ou Kingdom Funding échoue (par exemple, une carte expirée ou refusée), le paiement échoué apparaît sous **Dons > Dons échoués** avec le donateur, le montant, la date et la raison donnée par la passerelle. Cliquez sur **Réessayer** pour tenter à nouveau le prélèvement une fois que le donateur a mis à jour son moyen de paiement.

B1 envoie aussi un e-mail au donateur lorsque le prélèvement échoue, puis de nouveau trois et sept jours plus tard si le paiement n'a toujours pas abouti, avec un lien pour mettre à jour son moyen de paiement dans B1.church. Consultez [Dons échoués](failed-gifts.md) pour la page, les e-mails et le panneau **Événements en échec** de la page Lots.

:::info
Si votre église a configuré Stripe avant l'existence de cette fonctionnalité, ouvrez **Paramètres** > **Dons**, cliquez sur modifier, puis cliquez une fois sur **Enregistrer**. Cela actualise le webhook Stripe afin que les paiements échoués soient signalés à B1. Pour Kingdom Funding, vérifiez que le webhook dans le panneau de contrôle de Kingdom Funding envoie aussi les transactions échouées, et pas seulement celles qui réussissent.
:::

## Litiges de carte perdus (Stripe)

Si un donateur conteste un don par carte auprès de sa banque et que Stripe indique que l'église a **perdu** le litige, B1 marque le don comme **Remboursé**, comme pour un remboursement. Il disparaît alors des relevés de dons, des totaux et des rapports. Les litiges que l'église gagne, ou qui se terminent autrement, laissent le don inchangé.

:::info
Si votre église a configuré Stripe avant novembre 2026, ouvrez **Paramètres** > **Dons**, cliquez sur modifier, puis cliquez une fois sur **Enregistrer**. Cela actualise le webhook Stripe afin que B1 soit informé de la clôture d'un litige.
:::

## Moyens de paiement utilisés par un don récurrent

Une carte ou un compte bancaire enregistré ne peut pas être supprimé tant qu'un des dons récurrents actifs du donateur est prélevé dessus. Une tentative affiche : « Ce moyen de paiement est utilisé par un don récurrent. Déplacez le don vers un autre moyen de paiement, puis supprimez celui-ci. » Cela s'applique au personnel qui gère les moyens de paiement d'un donateur comme aux membres. Modifiez d'abord le don récurrent pour utiliser un autre moyen, ou annulez-le, puis supprimez l'ancien moyen.

Cette vérification fonctionne pour Stripe, Kingdom Funding et Paystack. Pour PayPal, B1 ne peut pas savoir quel moyen de paiement utilise un don récurrent, la suppression se poursuit donc comme auparavant.

## Ajouter une page de dons à votre site B1.church

1. Allez sur [b1.church](https://b1.church/) et connectez-vous.
2. Cliquez sur l'icône **Paramètres**.
3. Cliquez sur **Ajouter un onglet**.
4. Choisissez **Don** comme type.
5. Saisissez un nom pour l'onglet (par exemple « Donner ») et cliquez sur **Enregistrer**.
6. Vous pouvez éventuellement modifier l'icône de l'onglet -- saisissez « Don » dans la recherche d'icônes pour trouver une icône liée aux dons.

Votre page de dons est maintenant en ligne. Les membres peuvent la consulter à l'adresse `votresousdomaine.b1.church/donate`.

## Partager votre lien de dons {#sharing-your-giving-link}

Pour trouver votre URL de dons, allez dans **B1 Admin** et cliquez sur l'icône **Paramètres** pour voir votre sous-domaine. Votre lien de dons suit ce format :

`https://votresousdomaine.b1.church/donate`

Partagez ce lien sur votre site web, dans vos e-mails ou dans votre bulletin afin que les membres sachent où donner en ligne. Pour intégrer le formulaire de dons lui-même sur un site web que vous hébergez hors de B1, consultez [Intégrer B1 sur votre propre site web](../website/embedding.md).

Vous pouvez aussi cliquer sur **Lien de la page de dons** en haut de **Dons > Fonds** pour copier ce lien ou le télécharger sous forme de code QR (**Télécharger le PNG**).

### Liens avec un fonds et un montant prédéfinis {#links-with-a-preset-fund-and-amount}

Pour envoyer les donateurs directement vers un fonds précis, allez dans **Dons > Fonds** et cliquez sur **Lien de don** sur le fonds. Vous pouvez éventuellement saisir un montant, puis copier le lien. La boîte de dialogue affiche aussi un code QR pour le même lien ; cliquez sur **Télécharger le PNG** pour l'enregistrer pour un bulletin, une diapositive ou une affiche. Lorsqu'un donateur ouvre le lien ou scanne le code, le fonds et le montant sont déjà sélectionnés sur la page de dons. Le lien prend la forme suivante :

`https://votresousdomaine.b1.church/donate?fundId=FUND_ID&amount=25`

Les mêmes paramètres fonctionnent dans l'élément **Lien de don** du créateur de site web.

### Liens qui démarrent sur un don récurrent {#links-that-start-on-a-recurring-gift}

Les boîtes de dialogue **Lien de don** et **Lien de la page de dons** comportent une case **Démarrer en don récurrent**. Si vous la cochez, le lien (et son code QR) reçoit `recurring=1`, par exemple :

`https://votresousdomaine.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

Le formulaire de don s'ouvre alors avec **Récurrent** sélectionné au lieu de ponctuel. Les donateurs voient toujours les deux options et peuvent passer à un don ponctuel avant de donner. Utilisez cela pour un bouton « Donner chaque mois » ou un code QR sur une fiche d'engagement.

:::info
Les membres déjà connectés sont redirigés depuis `/donate` vers leur propre page **Dons**. Le fonds, le montant et le choix récurrent du lien sont conservés, et le formulaire de don s'ouvre prêt à être complété.
:::

Si un fonds a une **Description** (définie sur la page [Fonds](funds.md#fund-descriptions-on-the-giving-form)), elle s'affiche sous le fonds lorsqu'un donateur ouvre le lien de ce fonds.

## Notifications de dons

Stripe envoie une notification par e-mail à chaque don reçu. Pour changer l'adresse e-mail de notification, allez dans le tableau de bord Stripe, cliquez sur votre profil en haut à droite, choisissez **Profil** et mettez à jour votre adresse e-mail.

## E-mails aux donateurs {#donor-emails}

B1 envoie ses propres e-mails aux donateurs, au nom de votre église et avec votre **Logo sur fond clair** en haut, de sorte que vous n'avez pas besoin d'un processus séparé de reçus pour les dons en ligne :

- **Merci pour votre don** -- envoyé à l'adresse e-mail associée au don dès qu'un don ponctuel réussit ou qu'un don récurrent est configuré. Il liste chaque **Fonds** et **Montant** ; lorsque le donateur a couvert les frais de traitement, il ajoute une ligne **Frais de transaction** et le **Total**. Pour un don récurrent, il indique aussi l'**Intervalle** et la date de début, et contient un lien « Modifiez votre abonnement ici ! » vers la page Dons du donateur dans B1.church. Les donateurs anonymes le reçoivent aussi, puisqu'ils saisissent tout de même un e-mail.
- **Votre don récurrent nécessite votre attention** et **Votre don récurrent a été annulé** -- envoyés lorsqu'un prélèvement récurrent échoue et si Stripe finit par annuler le calendrier. Consultez [Dons échoués](failed-gifts.md#what-the-donor-receives).

Les dons que vous enregistrez à la main dans un lot n'envoient aucun e-mail ; imprimez un [reçu](recording-donations.md#printing-a-receipt-for-one-gift) pour ces dons si le donateur le souhaite. Pour remercier les donateurs avec vos propres mots, utilisez un [flux de travail](../serving/workflows.md#triggers) **Don · Créé** avec un modèle d'e-mail.

## Options de frais de traitement

Les donateurs voient toujours sur le formulaire de don une case proposant de couvrir les frais de traitement afin que votre église reçoive le montant intégral : « Je veux bien ajouter ... pour couvrir les frais de transaction afin que vous puissiez garder 100 % de mon don. » Pour rendre la couverture des frais *obligatoire* au lieu d'optionnelle, allez dans **Paramètres > Dons**, cliquez sur modifier et activez l'interrupteur **Frais de transaction** à côté de vos clés (son texte d'aide indique « Oblige automatiquement les utilisateurs à couvrir les frais de transaction »). Le formulaire affiche alors « Des frais de transaction de ... sont appliqués. » et les frais sont toujours ajoutés au total.

Les taux utilisés pour calculer les frais se trouvent sous **Frais et relevés** : **Taux forfaitaire [ Carte de crédit ]** et **Frais de transaction [ Carte de crédit ]** pour les cartes, pour les dons par prélèvement bancaire (ACH) Stripe en dollars américains **Taux forfaitaire [ ACH ]** (un pourcentage) et **Plafond [ ACH ]**, et pour les dons bancaires Kingdom Funding **Taux forfaitaire [ Kingdom Funding ACH ]** et **Frais de transaction [ Kingdom Funding ACH ]** (laissés vides, les dons bancaires utilisent les taux carte). Ils commencent sur les tarifs standard de votre fournisseur ; modifiez-les si vos tarifs négociés diffèrent, puis cliquez sur **Enregistrer**. Chaque champ est décrit dans la [Référence des paramètres de dons](giving-settings.md#processing-fee-rates).

:::tip
Une fois la configuration terminée, effectuez un petit don test pour vérifier que tout fonctionne avant d'annoncer les dons en ligne à votre communauté.
:::

## Configurer Kingdom Funding

Kingdom Funding est un processeur de paiement chrétien qui prend en charge les cartes de crédit et de débit ainsi que les virements bancaires ACH. Si votre église est inscrite auprès de Kingdom Funding, vous pouvez le connecter comme passerelle de dons.

:::info
L'intégration de Kingdom Funding est actuellement en bêta. Contactez votre représentant de compte B1 pour l'activer pour votre église.
:::

1. Inscrivez-vous ou connectez-vous sur [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Obtenez votre **Clé de tokenisation** et votre **Clé source** depuis le tableau de bord Kingdom Funding.
3. Dans B1 Admin, allez dans **Paramètres**, ouvrez la section **Dons** et cliquez sur modifier.
4. Définissez le **Fournisseur** sur **Kingdom Funding**.
5. Collez les clés dans les champs **Clé de tokenisation** et **Clé source**.
6. Saisissez la **Clé du webhook** (le secret de signature du webhook depuis le panneau de contrôle de Kingdom Funding), et copiez l'URL du webhook affichée sous le fournisseur dans vos paramètres Kingdom Funding afin que Kingdom Funding puisse informer B1 des transactions terminées. Activez les événements de transactions réussies et échouées, afin que les dons récurrents refusés apparaissent dans [Dons échoués](failed-gifts.md).
7. Cliquez sur **Enregistrer**.

Une fois connectés, les membres verront un bouton carte/compte bancaire sur la page de dons et pourront donner par carte de crédit ou virement ACH. Les dons bancaires peuvent entraîner des frais de traitement différents de ceux des dons par carte ; voir [Frais de virement bancaire (ACH) Kingdom Funding](giving-settings.md#kingdom-funding-ach-fees). Si un don apparaît dans Kingdom Funding mais pas dans B1, utilisez [Importer les dons manquants](stripe-import.md) pour l'importer.

## Boutons PayPal et Venmo

PayPal n'est plus proposé dans la liste **Fournisseur** pour les nouvelles configurations. Les églises déjà connectées à **PayPal** obtiennent les boutons **PayPal** et **Venmo** au-dessus des champs de carte sur la page de dons, pour les dons ponctuels. Les donateurs qui cliquent sur l'un d'eux finalisent le paiement dans une fenêtre PayPal, et le don est enregistré comme n'importe quel autre don en ligne. Venmo n'apparaît que pour les donateurs situés aux États-Unis sur des appareils que PayPal considère éligibles. Les dons récurrents utilisent toujours les champs de carte.

## Configurer Paystack (Afrique)

Stripe n'ouvre pas de comptes pour les églises au Ghana, au Nigeria, au Kenya, en Afrique du Sud ou en Côte d'Ivoire. [Paystack](https://paystack.com) le fait, et accepte les cartes locales, l'**argent mobile** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), les virements bancaires et l'USSD -- les donateurs paient dans votre devise locale (GHS, NGN, KES, ZAR, XOF).

1. Inscrivez-vous sur [paystack.com](https://paystack.com) avec le certificat d'enregistrement de votre entreprise et votre compte bancaire local, puis finalisez la revue d'activation (mise en production) de Paystack.
2. Dans le tableau de bord Paystack, ouvrez **Paramètres → Clés API et webhooks** et copiez la **Clé publique** et la **Clé secrète** (utilisez les clés en production, et non les clés de test).
3. Dans B1 Admin, allez dans **Paramètres**, ouvrez la section **Dons** et cliquez sur modifier.
4. Définissez le **Fournisseur** sur **Paystack**, collez la Clé publique et la Clé secrète, et choisissez votre **Devise**.
5. Copiez l'**URL du webhook** affichée sous le fournisseur, retournez dans le tableau de bord Paystack (**Paramètres → Clés API et webhooks**) et collez-la dans le champ **URL du webhook**. C'est ainsi que sont enregistrés les dons récurrents et les paiements par argent mobile.
6. Enregistrez.

Les donateurs finalisent leur paiement dans une fenêtre Paystack sécurisée et peuvent y choisir la carte, l'argent mobile ou le virement bancaire. Remarques :

- **Les dons récurrents** nécessitent une carte ; l'argent mobile ne peut pas être prélevé automatiquement à nouveau, donc Paystack n'autorise que les dons ponctuels par argent mobile.
- Les dons récurrents Paystack peuvent être annulés depuis B1, mais pas suspendus ni modifiés -- annulez-en un et créez-en un nouveau pour changer le montant.
- Les valeurs par défaut des **Frais de traitement** reflètent les tarifs Paystack pour les cartes locales dans votre devise ; modifiez-les si vos tarifs négociés diffèrent.

## Configurer PawaPay (argent mobile) {#pawapay}

[PawaPay](https://pawapay.io) accepte l'**argent mobile** dans une vingtaine de pays africains grâce à un seul compte, notamment M-Pesa, MTN MoMo, Airtel Money, Orange Money et Wave. Les donateurs saisissent leur numéro de téléphone sur votre page de dons et approuvent le don avec le code PIN de leur compte d'argent mobile. Aucune carte ni aucun compte bancaire n'est nécessaire. Les réseaux que vous pouvez utiliser dépendent de ceux que PawaPay a activés pour votre compte.

1. Créez un compte sur [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Vous commencez dans leur tableau de bord de test (le sandbox) ; le tableau de bord en production s'ouvre une fois que PawaPay a approuvé votre église.
2. Dans B1 Admin, allez dans **Settings**, ouvrez la section **Giving** et cliquez sur modifier. Réglez le **Provider** sur **PawaPay** et copiez l'**URL de webhook** affichée dessous.
3. Dans le tableau de bord PawaPay, ouvrez **System Configuration → Callback URLs** et collez cette adresse pour les **deposits** et les **refunds**. PawaPay demande cela avant de vous laisser créer un jeton.
4. Toujours dans **System Configuration**, ouvrez **API Tokens**, générez un jeton et copiez-le. PawaPay ne l'affiche qu'une seule fois.
5. De retour dans B1 Admin, collez-le dans **API Token**, réglez **Mode** pour correspondre au tableau de bord d'où il provient (**Test (sandbox)** ou **Live**), et choisissez votre **Currency**.
6. Saisissez vos tarifs PawaPay sous **Fees & Statements** si vous voulez que les donateurs puissent prendre les frais à leur charge.
7. Enregistrez. B1 vérifie le jeton auprès de PawaPay et vous indique s'il n'est pas accepté, ou si votre compte ne peut pas recevoir la devise choisie.

Remarques :

- **Passer en production** nécessite un nouveau jeton depuis le tableau de bord en production, avec les URL de callback configurées là aussi. Passez **Mode** sur **Live** et collez le nouveau jeton.
- Les **dons récurrents** ne sont pas disponibles, car chaque paiement par argent mobile doit être approuvé sur le téléphone du donateur.
- **Une seule devise à la fois.** Les donateurs voient les réseaux qui acceptent la devise choisie.
- Certains réseaux n'acceptent que des montants entiers, et chacun a son propre montant minimum et maximum. Le formulaire de don l'indique au donateur.
- Laissez **only accept signed requests** désactivé dans PawaPay. B1 ne signe pas ses requêtes et refusera l'enregistrement si l'option est activée.
- Les **remboursements** lancés dans B1 peuvent prendre du temps. Si PawaPay renvoie encore l'argent, le don passe à **Refunded** une fois que PawaPay le confirme.

## Étapes suivantes

- Consultez chaque champ de **Paramètres > Dons** dans la [Référence des paramètres de dons](giving-settings.md)
- Utilisez [Importer les dons manquants](stripe-import.md) pour récupérer les transactions Stripe ou Kingdom Funding dans B1 Admin si elles ne se synchronisent pas automatiquement
- Consultez vos [Rapports de dons](donation-reports.md) pour vérifier que les dons en ligne apparaissent correctement
- Générez des [Relevés de dons](giving-statements.md) qui incluent les dons en ligne et hors ligne
