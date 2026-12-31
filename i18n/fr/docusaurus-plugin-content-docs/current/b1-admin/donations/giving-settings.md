---
title: "Référence des paramètres de dons"
description: "Chaque champ de la section Paramètres > Dons de B1 Admin expliqué : fournisseur de paiement et clés, interrupteur des frais de transaction, devise, taux des frais de traitement, options des relevés et confidentialité des dons."
---

# Référence des paramètres de dons

<div class="article-intro">

Toute la configuration des dons de votre église se trouve dans une seule section des **Paramètres**. Cette page parcourt chaque champ de **Paramètres > Dons** et de la section **Confidentialité des dons** qui s'y rattache, explique ce que fait chacun, et vous renvoie à l'article qui le couvre en profondeur. Consultez-la lorsque vous ne savez pas ce qu'un paramètre modifie avant de le toucher.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les paramètres** sous **Dons**. La section **Dons** n'apparaît pas sur la page Paramètres sans elle
- Ayez les clés API de votre fournisseur à portée de main si vous connectez une passerelle (voir [Configuration des dons en ligne](online-giving-setup.md))

</div>

## Ouvrir la section {#opening-the-section}

Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu), cliquez sur **Paramètres**, puis sur **Dons** dans la liste de gauche (le bouton **Format du relevé** de la page Relevés de dons vous y mène aussi). La vue en lecture seule affiche votre fournisseur et votre devise, par exemple « Stripe · USD ». Cliquez sur **Modifier** pour changer quoi que ce soit. Chaque champ ci-dessous est enregistré en même temps lorsque vous cliquez sur **Enregistrer** ; **Annuler** abandonne les modifications.

## Courriel lors d'une modification des paramètres de dons {#change-alerts}

Lorsqu'une modification pourrait affecter la destination de vos dons, B1 envoie un courriel à toutes les personnes pouvant modifier les paramètres de votre église. Le courriel, intitulé « Vos paramètres de dons en ligne ont été modifiés », indique qui a fait la modification et en quoi elle consistait : dons configurés ou supprimés, nouveau fournisseur, nouvelles clés de compte, mode différent ou autres paramètres du fournisseur. Il ne contient jamais les clés. La modification des seuls frais ou de la devise, ou un enregistrement sans modification, n'envoie rien.

Si vous recevez ce courriel sans vous y attendre, vérifiez la section **Dons** et interrogez la personne qui y est mentionnée.

## Passerelle de paiement {#payment-gateway}

### Fournisseur {#provider}

L'entreprise qui traite vos dons en ligne : **Aucun**, **Stripe**, **Kingdom Funding**, **Paystack**, ou **PawaPay** (argent mobile). **PayPal** n'apparaît que si votre église y était déjà connectée ; il n'est pas proposé pour les nouvelles configurations. Le choix d'un fournisseur affiche sa phrase de configuration avec un lien vers son tableau de bord et les champs clés ci-dessous.

Choisissez **Aucun** pour désactiver les dons en ligne. B1 supprime la passerelle enregistrée (clés comprises), et la page publique de dons cesse d'accepter des dons. Vos dons enregistrés ne sont pas touchés, et vous pouvez toujours choisir une **Devise** pour les dons que vous saisissez à la main.

### Champs clés {#key-fields}

Les champs dépendent du fournisseur :

| Fournisseur | Champs |
|----------|--------|
| Stripe | **Clé publique**, **Clé secrète** |
| Kingdom Funding | **Clé de tokenisation**, **Clé source**, **Clé de webhook** |
| Paystack | **Clé publique**, **Clé secrète** |
| PawaPay | **Mode** (**Live** ou **Test (sandbox)**), **API Token** |
| PayPal (églises existantes) | **ID client**, **Secret client** |

Les champs secrets ne sont plus jamais affichés après l'enregistrement ; ils apparaissent sous la forme `********`. Laissez un champ secret vide pour conserver la valeur enregistrée, ou collez une nouvelle clé pour la remplacer. La première fois que vous choisissez un fournisseur, et chaque fois que vous passez d'un fournisseur à un autre, la clé secrète est obligatoire, et B1 refuse d'enregistrer avec le message « Veuillez saisir la clé secrète/privée de ce fournisseur avant d'enregistrer. »

Pour Kingdom Funding, Paystack et PawaPay, une **URL de webhook** s'affiche sous la phrase du fournisseur, avec un bouton de copie ; collez-la dans le tableau de bord de votre fournisseur pour que B1 soit informé des paiements effectués et récurrents. Si la **Clé de webhook** Kingdom Funding est absente, un avertissement indique que les mises à jour de paiement sont rejetées : saisissez la clé et enregistrez, puis utilisez **Importer les dons manquants** pour récupérer les dons dont B1 n'a pas été informé. Stripe ne demande aucune étape manuelle de webhook : B1 enregistre son propre webhook auprès de Stripe à l'enregistrement, ce qui explique aussi qu'un nouvel enregistrement rafraîchit les événements que Stripe envoie (voir [Dons échoués](failed-gifts.md)).

### Interrupteur des frais de transaction {#transaction-fee-switch}

L'interrupteur **Frais de transaction** (son icône d'aide indique « Force automatiquement les utilisateurs à couvrir les frais de transaction ») détermine si la couverture des frais de traitement est un choix du donateur ou une obligation :

- **Désactivé** (par défaut) -- le formulaire de don affiche une case à cocher, « J'ajouterai généreusement ... pour couvrir les frais de transaction afin que vous puissiez garder 100 % de mon don. » Le donateur décide.
- **Activé** -- les frais sont toujours ajoutés. Le formulaire affiche « Des frais de transaction de ... s'appliquent. » sans case à cocher, et le **Montant total du don** comprend les frais.

Dans les deux cas, les frais sont calculés à partir des taux présentés sous [Frais et relevés](#fees-and-statements), le don est enregistré au montant du fonds choisi par le donateur, et le supplément apparaît sous **Frais de transaction** dans le courriel de remerciement du donateur. B1 ne prélève lui-même aucune part.

### Devise {#currency}

La devise dans laquelle votre église reçoit et enregistre les dons. Lorsqu'un fournisseur est choisi, la liste contient les devises que ce fournisseur prend en charge, et une note vous rappelle d'activer la même devise dans le tableau de bord du fournisseur. Avec **Aucun**, toutes les devises sont listées avec la note « La devise dans laquelle votre église enregistre les dons. » Voir [Choisir votre devise](online-giving-setup.md#choosing-your-currency) et [Prise en charge multidevise](multi-currency.md).

## Frais et relevés {#fees-and-statements}

### Taux des frais de traitement {#processing-fee-rates}

Ces taux servent à calculer les frais affichés aux donateurs (et aux inscriptions payantes à des événements). Les champs affichés dépendent du fournisseur :

| Fournisseur | Champs | Valeurs de départ |
|----------|--------|-----------------|
| Stripe | **Taux fixe [ Carte de crédit ]**, **Frais de transaction [ Carte de crédit ]** (pourcentage) | Le taux standard de Stripe pour votre devise, par exemple 0,30 et 2,9 en USD |
| Stripe, USD seulement | **Taux fixe [ ACH ]** (pourcentage), **Plafond [ ACH ]** (montant) | 0,8 et 5 |
| PayPal | **Taux fixe [ PayPal ]**, **Frais de transaction [ PayPal ]** | 0,30 et 2,9 |
| Kingdom Funding | **Taux fixe [ Kingdom Funding ]**, **Frais de transaction [ Kingdom Funding ]** | 0,30 et 2,9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | Vide (aucun frais n'est proposé tant que vous n'avez pas saisi vos tarifs) |
| Kingdom Funding, dons bancaires | **Taux forfaitaire [ Kingdom Funding ACH ]**, **Frais de transaction [ Kingdom Funding ACH ]** | Vide (les dons bancaires utilisent les taux carte de Kingdom Funding) |

Les frais sur carte sont calculés de façon que votre église reçoive le don complet après la part prélevée par le processeur : `(gift + flat rate) / (1 − percent) − gift`. Pour un don de 100,00 par carte à 0,30 et 2,9 %, on demande 3,30 au donateur. Les frais ACH Stripe se calculent de la même façon à partir du pourcentage ACH (sans montant fixe), puis sont plafonnés au **Plafond** : un don bancaire de 100,00 à 0,8 % est facturé 0,81 au donateur. Si vous avez négocié des taux avec votre fournisseur, saisissez-les ici afin que le montant demandé aux donateurs corresponde à ce qui vous est facturé. Vider un champ rétablit la valeur par défaut.

### Frais de virement bancaire (ACH) Kingdom Funding {#kingdom-funding-ach-fees}

Avec Kingdom Funding, les dons par carte utilisent **Taux forfaitaire [ Kingdom Funding ]** et **Frais de transaction [ Kingdom Funding ]**, et les dons par compte bancaire (ACH) utilisent **Taux forfaitaire [ Kingdom Funding ACH ]** et **Frais de transaction [ Kingdom Funding ACH ]**. Le texte d'aide sous les champs résume la règle : « Laissez les champs ACH vides pour appliquer les frais sur carte, ou saisissez 0 pour aucun frais. »

- **Vide** (la valeur par défaut) -- cette partie des frais bancaires utilise la valeur carte, affichée en grisé dans le champ vide. Chaque champ ACH reprend sa propre valeur, de sorte que vous pouvez ne définir que le pourcentage et conserver le taux forfaitaire de la carte.
- **0** -- aucun frais pour cette partie. Saisissez 0 dans les deux champs ACH pour ne pas facturer de frais aux dons bancaires.
- **Toute autre valeur** -- utilisée pour les dons bancaires à la place de la valeur carte.

Les frais bancaires suivent la même formule que les frais sur carte, afin que l'église reçoive le don complet. Par exemple, avec **Frais de transaction [ Kingdom Funding ACH ]** à 3 et **Taux forfaitaire [ Kingdom Funding ACH ]** à 0, un don bancaire de 100,00 est facturé 3,09. Sur le formulaire de don, les frais suivent le choix **Carte** / **Compte bancaire (ACH)** du donateur et sont recalculés lorsqu'il change de choix.

:::info
Modifier la **Devise** remplit à nouveau les champs de frais sur carte avec les taux standard du fournisseur pour cette devise, mais seulement si vous n'avez jamais enregistré vos propres valeurs. Les taux que vous avez enregistrés sont conservés.
:::

### Champs des relevés {#statement-fields}

Le reste de la section contrôle les relevés de dons imprimés et ce que les membres voient de leur propre historique :

- **Format du relevé** -- **Standard**, **Canada - reçu officiel de l'ARC**, **Australie** ou **Nouvelle-Zélande**. Voir [Formats de reçus pour le Canada, l'Australie et la Nouvelle-Zélande](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Numéro d'identification fiscale** (intitulé **Numéro d'enregistrement ARC**, **ABN** ou **Numéro d'organisme de bienfaisance NZ** pour ces formats) et **Adresse de l'organisation** -- voir [Numéro d'identification fiscale et adresse de l'organisation](giving-statements.md#tax-id-and-organization-address).
- **Nom du signataire autorisé** et, pour le Canada, **Ville de délivrance** -- affichés seulement pour les formats propres à chaque pays.
- **Historique des dons des membres** -- **Toutes les années**, **Jusqu'en 2025** (ou une autre année), ou **Masqué**. Voir [Ce que voient les membres dans B1.church](giving-statements.md#what-members-see-in-b1church).
- **L'année du relevé commence en** -- le premier mois de votre année de relevé ; **Janvier**, sauf si votre année fiscale est différente. Voir [Mois de début de l'année du relevé](giving-statements.md#statement-year-start-month).
- **Mention fiscale** -- votre propre formulation à la place de la phrase « aucun bien ni service ». Voir [Mention fiscale](giving-statements.md#tax-disclaimer).
- **Note sur les dons** -- imprimée au bas des relevés et affichée sur les pages de dons des membres, par exemple votre politique de remboursement.

## Confidentialité des dons {#giving-privacy}

La **Confidentialité des dons** est une section distincte dans la liste des Paramètres, juste sous **Dons**. Son interrupteur unique, **Masquer les dons sur les fiches des personnes jusqu'au clic**, garde les montants hors de la fiche d'une personne jusqu'à ce qu'une personne ayant accès aux dons clique sur **Afficher les dons**. La ligne récapitulative de la section affiche **Affiché** ou **Masqué jusqu'au clic**. Voir [Confidentialité des dons](../settings/church-settings.md#giving-privacy) pour le détail, et [Dons sur la fiche d'une personne](person-giving.md) pour l'apparence de la carte dans les deux cas.

## Articles connexes {#related-articles}

- [Configuration des dons en ligne](online-giving-setup.md) -- connexion du fournisseur pas à pas
- [Relevés de dons](giving-statements.md) -- les paramètres des relevés en détail
- [Prise en charge multidevise](multi-currency.md) -- l'effet du paramètre de devise sur les totaux
- [Paramètres de l'église](../settings/church-settings.md) -- le reste de la page Paramètres
