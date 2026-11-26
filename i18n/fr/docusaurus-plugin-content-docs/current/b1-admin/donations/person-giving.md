---
title: "Dons sur la fiche d'une personne"
description: "Consultez l'historique complet des dons d'un donateur dans B1 Admin, imprimez son relevé, exportez-le, et gérez ses dons récurrents et ses moyens de paiement enregistrés depuis sa fiche personne."
---

# Dons sur la fiche d'une personne

<div class="article-intro">

Chaque fiche personne dans B1 Admin comporte une section consacrée aux dons. Elle indique ce que la personne (et son foyer) a donné cette année, s'ouvre sur un registre complet de chaque don enregistré, et permet au personnel d'imprimer un relevé, d'exporter l'historique, de donner au nom du donateur, et de gérer ses dons récurrents et ses moyens de paiement enregistrés -- le tout sans quitter la fiche.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Voir les dons** pour voir les dons sur une fiche personne. **Enregistrer un don** nécessite aussi **Modifier les dons** (voir [Qui peut voir quoi](index.md#who-can-see-what))
- Les dons en ligne doivent être [configurés](online-giving-setup.md) pour que les outils **Donner**, **Récurrent** et **Moyens de paiement** fonctionnent ; l'historique, le relevé et le CSV fonctionnent aussi pour les dons en espèces et par chèque

</div>

## La carte des dons {#the-donations-card}

Ouvrez une personne dans **Personnes**. Parmi les cartes de sa fiche se trouve **Dons**. Elle affiche :

- Le total de cette année, suivi de « en 2026 · 12 dons ». Si la personne vit dans un foyer avec d'autres personnes, le total couvre chaque membre du foyer et la ligne ajoute « tout le foyer ».
- Un court tableau des dons les plus récents de l'année (jusqu'à cinq) avec la **Date**, le **Fonds** et le **Montant**. Lorsque plusieurs membres du foyer ont donné, une colonne **Donné par** indique le donateur. Sous le tableau, « affichage des 5 derniers » vous indique qu'il y en a davantage.
- Des liens vers **Enregistrer un don** (si vous avez **Modifier les dons** ; voir [Enregistrer un don depuis la fiche d'une personne](recording-donations.md#logging-a-gift-from-a-persons-record)), **Toutes les années** et **Relevé 2026**, qui ouvre le relevé de cette année dans la vue d'impression.

Si personne dans le foyer n'a donné cette année, la carte indique « Aucun don enregistré en 2026. » (ou « Aucun don de foyer enregistré en 2026. ») et, lorsqu'il existe des dons plus anciens, « Dernier don le 3 mars 2025. », afin que vous puissiez distinguer un donateur inactif d'une personne qui n'a jamais donné.

:::info
Si votre église a activé la [confidentialité des dons](../settings/church-settings.md#giving-privacy), la carte indique « Les dons sont masqués sur les fiches personnes. » et affiche un lien **Afficher les dons** au lieu des montants. Cliquez dessus pour charger les dons de cette personne ; ils se masquent de nouveau lorsque vous ouvrez une autre fiche.
:::

## La vue des dons {#the-giving-view}

Cliquez sur **Toutes les années** pour ouvrir la vue complète des dons de la personne. Un lien **Retour** en haut ramène à la fiche, et **Enregistrer un don** se trouve à côté pour les personnes qui ont **Modifier les dons**.

Le registre des **Dons** affiche :

- Un total en tête pour l'année sélectionnée et une ligne récapitulative telle que « 14 dons en 2026 · 8 450,00 $ depuis 2019 » -- le second montant représente tout ce qui est enregistré pour cette personne.
- Des boutons **Année** pour chaque année où la personne a donné, plus l'année en cours et **Toutes les années**. La vue s'ouvre sur l'année en cours, ou sur l'année la plus récente comportant des dons s'il n'y en a aucun cette année. Si votre année de relevé ne commence pas en janvier, les boutons utilisent des années de relevé telles que **2025–2026** (voir [Mois de début de l'année de relevé](giving-statements.md#statement-year-start-month)).
- Les dons de cette année, une ligne par fonds recevant le don, avec **Lot** (un lien **Voir le lot** qui ouvre le lot dans lequel le don a été enregistré), **Date**, **Mode** (avec le numéro de chèque ou les quatre derniers chiffres de la carte), **Fonds**, **Notes** et **Montant**. Les dons aux fonds non déductibles y figurent, même s'ils sont exclus des relevés.

À côté du total figurent les actions :

- **Relevé** -- imprime le relevé de dons de l'année sélectionnée (masqué sur **Toutes les années**). Le relevé s'ouvre dans une vue d'impression avec les boutons **Imprimer** et **Fermer**, et revient à la fiche après l'impression. Il présente la même mise en page que [Relevés de dons](giving-statements.md#whats-on-a-statement).
- **CSV** -- télécharge les dons affichés sous forme de `2026_donations.csv` (ou `all_donations.csv`), avec les colonnes amount, donationDate, fundName, method, methodDetails et notes.
- **Donner** -- donne au nom du donateur (affiché uniquement lorsqu'un fournisseur de dons est connecté).
- **Récurrent** -- les dons programmés du donateur.
- **Moyens de paiement** -- les cartes et comptes bancaires enregistrés du donateur.

Chacun des trois derniers s'ouvre à la place du registre, avec un lien de retour **Dons** pour revenir.

## Donner au nom d'un donateur {#giving-on-a-donors-behalf}

Utilisez **Donner** lorsqu'un donateur téléphone pour un don par carte ou vous demande de débiter une carte qu'il a au dossier.

1. Cliquez sur **Donner**. Choisissez **Faire un don** pour un don ponctuel, ou **Faire un don récurrent** pour un calendrier.
2. Choisissez un moyen de paiement enregistré, ou saisissez une nouvelle carte. Si la case **Enregistrer cette carte pour les dons futurs** est cochée, la nouvelle carte est conservée sur la fiche du donateur pour la prochaine fois.
3. Pour un don récurrent, définissez la **Date de début** et la **Fréquence** (**Hebdomadaire**, **Aux deux semaines**, **Mensuelle**, **Trimestrielle** ou **Annuelle**).
4. Sous **Fonds**, saisissez le montant de chaque fonds, en utilisant **Ajouter** pour répartir le don. Seuls les fonds marqués **Visible pour les donateurs** sont proposés ici, comme sur la page de dons.
5. Si le donateur souhaite couvrir les frais de traitement, cochez la case qui indique « J'ajoute généreusement ... pour couvrir les frais de transaction afin que vous conserviez 100 % de mon don. » (Si votre église impose les frais, le formulaire affiche plutôt « Les frais de transaction de ... sont appliqués. » ; voir [Paramètres de dons](giving-settings.md#transaction-fee-switch).) Le **Montant total du don** se met à jour au fil de la saisie.
6. Ajoutez les **Notes** souhaitées, puis cliquez sur **Aperçu du don**. L'aperçu affiche le donateur, le **Type de don**, la **Date du don** ou **Débute le**, les **Fonds**, le **Mode de paiement**, les éventuels **Frais de transaction** et le **Total**. Cliquez sur **Donner** pour débiter la carte.

Le don est débité par votre fournisseur et enregistré sous le donateur comme tout autre don en ligne, et l'adresse courriel du donateur reçoit le courriel de remerciement automatique (voir [Courriels aux donateurs](online-giving-setup.md#donor-emails)).

:::warning
Donner au nom d'une autre personne nécessite **Modifier les dons**. Sans cette autorisation, B1 enregistre le don sous *votre propre* fiche personne, et non sous celle du donateur, même si vous avez ouvert le formulaire depuis sa page. Le montant doit être d'au moins 0,50 dans votre devise.
:::

## Gérer les dons récurrents d'un donateur {#managing-a-donors-recurring-gifts}

Cliquez sur **Récurrent** pour ouvrir **Dons récurrents**. Chaque don programmé affiche sa **Date de début**, son **Montant** (chaque fonds et le **Total**), son **Intervalle** (« Tous les 1 mois », « Toutes les 2 semaines », etc.) et son **Moyen de paiement** (carte ou nom de la banque et quatre derniers chiffres ; « Moyen de paiement introuvable. » si le moyen utilisé pour le débit a été retiré).

Les icônes de chaque ligne dépendent de votre fournisseur :

- **Modifier** (crayon) -- affiché pour Stripe lorsque le donateur a au moins un moyen de paiement enregistré. Le formulaire **Modifier le don récurrent** vous permet de changer le **Mode** (la carte ou le compte bancaire enregistré à débiter) et la **Fréquence**. Cliquez sur **Enregistrer**, ou sur **Supprimer** pour annuler le don depuis cet écran. Le montant et les fonds ne peuvent pas être modifiés ; pour les changer, annulez le don et créez-en un nouveau avec **Donner**.
- **Suspendre** / **Reprendre** -- Stripe uniquement. La suspension arrête les débits jusqu'à la reprise ; un don suspendu est marqué **Suspendu**. Les deux demandent une confirmation.
- **Annuler** (corbeille) -- disponible pour tous les fournisseurs. Confirmez « Êtes-vous sûr de vouloir annuler ce don récurrent ? » et le calendrier est annulé chez le fournisseur et retiré de la liste.

Modifier, suspendre ou annuler le don récurrent de quelqu'un d'autre nécessite **Modifier les dons**. Les calendriers Kingdom Funding et Paystack peuvent être annulés, mais ni modifiés ni suspendus. Un calendrier Stripe que Stripe annule lui-même après des débits échoués répétés disparaît aussi de cette liste ; voir [Dons récurrents échoués](failed-gifts.md).

## Gérer les moyens de paiement d'un donateur {#managing-a-donors-payment-methods}

Cliquez sur **Moyens de paiement** pour ouvrir **Moyens de paiement**, la liste des cartes et comptes bancaires enregistrés du donateur avec leurs quatre derniers chiffres (« Aucun moyen de paiement enregistré. » s'il n'y en a aucun). La liste n'apparaît que lorsque votre fournisseur peut enregistrer des moyens de paiement (Stripe, Kingdom Funding ou Paystack) ; avec PayPal, la vue est vide.

- Cliquez sur le bouton **+** et choisissez **Ajouter une carte** ou **Ajouter un compte bancaire** (les comptes bancaires sont proposés pour Stripe et Kingdom Funding). Saisissez les détails dans le formulaire qui s'ouvre, puis enregistrez.
- Un compte bancaire ajouté sans vérification instantanée affiche un lien **Vérifier le compte** jusqu'à ce que les montants des micro-dépôts du donateur aient été saisis.
- Cliquez sur **Modifier** (crayon) d'un moyen de paiement pour le mettre à jour (Stripe) ou pour le **Supprimer**. La suppression demande une confirmation.

Les commandes d'ajout et de modification apparaissent pour les personnes qui ont l'autorisation **Modifier les paramètres** (et pour une personne qui consulte sa propre fiche) ; enregistrer ou supprimer un moyen de paiement au nom d'une autre personne nécessite aussi **Modifier les dons**.

:::info
Une carte ou un compte bancaire auquel l'un des dons récurrents actifs du donateur est rattaché ne peut pas être supprimé. Vous verrez « Ce moyen de paiement est utilisé par un don récurrent. Déplacez le don vers un autre moyen de paiement, puis supprimez celui-ci. » Modifiez d'abord le **Mode** du don récurrent, ou annulez-le. Pour PayPal, B1 ne peut pas le vérifier et la suppression se poursuit.
:::

## Articles connexes {#related-articles}

- [Enregistrer des dons](recording-donations.md) -- enregistrer les dons en espèces, par chèque et en nature, y compris **Enregistrer un don** depuis la fiche personne
- [Relevés de dons](giving-statements.md) -- les relevés de fin d'année pour chaque donateur, et ce que contient un relevé
- [Dons récurrents échoués](failed-gifts.md) -- les débits récurrents que la passerelle n'a pas pu encaisser
- [Configuration des dons en ligne](online-giving-setup.md) -- connecter un fournisseur pour que les membres puissent donner en ligne
- [Historique des dons dans B1.church](../../b1-church/giving/donation-history.md) -- ce que le donateur voit sur sa propre page Dons
