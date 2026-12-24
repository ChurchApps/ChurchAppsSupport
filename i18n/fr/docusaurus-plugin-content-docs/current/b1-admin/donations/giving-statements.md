---
title: "Relevés de dons"
description: "Créez les relevés de dons de fin d'année pour chaque donateur dans B1 Admin, puis téléchargez-les en fichiers CSV ou imprimez-les pour l'envoi postal avec les totaux déductibles d'impôt."
---

# Relevés de dons

<div class="article-intro">

À la fin de chaque année, vos donateurs ont besoin d'un résumé de leurs dons déductibles d'impôt pour leurs dossiers. B1 Admin vous permet de générer facilement ces relevés pour tous les donateurs à la fois, ce qui vous fait gagner des heures de travail manuel.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vérifiez que vos [fonds](funds.md) sont correctement marqués comme **Déductibles d'impôt** -- seuls les dons versés à des fonds déductibles apparaissent sur les relevés
- Assurez-vous que tous les dons ont été [enregistrés](recording-donations.md) et que les transactions en ligne ont été [importées depuis Stripe](stripe-import.md)
- Vous avez besoin de la permission **View Donation Summaries** pour ouvrir la page et de **View Donations** pour que les dons de l'année se chargent ; modifier les paramètres des relevés exige **Edit Settings**

</div>

## Accéder aux relevés de dons {#accessing-giving-statements}

1. Dans **B1 Admin**, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche) et développez **Dons**.
2. Cliquez sur **Relevés de dons**. La page **Relevés de dons par lot** s'ouvre.

## Générer les relevés {#generating-statements}

1. Dans le panneau **Choisir l'année**, sélectionnez l'**Année** dans la liste déroulante. Vous pouvez choisir l'année en cours ou l'une des cinq années précédentes. Si l'année de votre relevé ne commence pas en janvier (voir [Mois de début de l'année des relevés](#statement-year-start-month)), chaque option affiche la période complète, par exemple « juillet 2025 – juin 2026 ».
2. La page ne charge que les dons datés de cette année de relevé (du 1er janvier au 31 décembre, à moins que vous n'ayez modifié le mois de début), de sorte qu'elle s'ouvre rapidement même si votre église compte de nombreuses années d'historique de dons. Lorsque vous choisissez une autre année, le résumé se met à jour avec les dons de cette année. Le panneau **Résumé** sous l'année affiche des statistiques pour cette année, en comptant les mêmes dons que ceux inclus dans les relevés (les dons versés uniquement à des fonds non déductibles sont exclus) :
   - **Nombre total de donateurs** -- le nombre de personnes ayant donné
   - **Nombre total de dons** -- le nombre d'enregistrements de dons individuels
   - **Montant total** -- le montant cumulé de leurs dons

## Télécharger les relevés {#downloading-statements}

Le panneau **Options de téléchargement** vous offre deux façons de transmettre les relevés à vos donateurs :

### Télécharger en fichiers CSV {#download-as-csv-files}

Sous **Fichiers CSV individuels**, cliquez sur **Télécharger le ZIP** (le bouton indique le nombre de fichiers) pour télécharger un fichier ZIP contenant un fichier CSV individuel pour chaque donateur. C'est utile si vous voulez envoyer les relevés individuellement par courriel ou les importer dans un autre système.

Le ZIP se nomme `giving_statements_2026.zip`. À l'intérieur, chaque fichier se nomme `Nom_Prénom_<id de la personne>_2026_donations.csv` et comporte une ligne par fonds auquel le donateur a donné pour chaque don, avec les colonnes `amount`, `donationDate`, `fundName`, `method`, `methodDetails` et `memo`. Les notes internes ne sont pas incluses. Les dons anonymes n'ont pas de donateur et ne figurent pas dans le ZIP.

### Imprimer tous les relevés {#print-all-statements}

Sous **Relevés imprimables**, cliquez sur **Tout imprimer** (le bouton indique le nombre de relevés) pour ouvrir dans votre navigateur une version imprimable du relevé de chaque donateur pour l'année choisie. Pendant le chargement, vous voyez « Chargement des relevés... » ; cliquez ensuite sur **Imprimer** en haut à droite (ou utilisez la fonction d'impression de votre navigateur) pour les envoyer à une imprimante, ou sur **Fermer** pour revenir. Chaque relevé commence sur une nouvelle page afin d'être prêt à être plié et posté, et les relevés sont classés par nom de famille, puis par prénom du donateur. Une fois la boîte de dialogue d'impression fermée, la page revient automatiquement aux Relevés de dons.

Si vous avez téléversé un **logo pour fond clair** dans [Site web > Apparence](../website/appearance.md), il s'imprime centré en haut de chaque relevé, au-dessus du titre du relevé. Cela s'applique à **Tout imprimer**, au relevé d'un seul donateur imprimé depuis sa fiche, ainsi qu'aux relevés que les membres impriment eux-mêmes depuis la page **Dons** de B1.church.

:::tip
Générez vos relevés tôt en janvier, pendant que vos registres sont encore frais. Vérifiez à deux reprises que vos fonds sont correctement marqués comme déductibles d'impôt avant de générer les relevés -- seuls les dons versés à des fonds déductibles sont inclus.
:::

:::info
Les relevés de dons ne comprennent que les dons attribués à des fonds dont le paramètre **Déductible d'impôt** est activé. Si un fonds n'est pas marqué comme déductible d'impôt, ses dons n'apparaîtront pas sur le relevé. Vous pouvez gérer ce paramètre sur la page [Fonds](funds.md).
:::

## Contenu d'un relevé {#whats-on-a-statement}

Chaque relevé -- qu'il provienne de **Tout imprimer**, du **Relevé** d'un seul donateur sur sa [fiche personne](person-giving.md#the-giving-view), ou de celui qu'un membre imprime dans B1.church -- suit la même mise en page :

1. Le logo de votre église (s'il a été téléversé) et le titre **2026 Annual Giving Statement** (relevé annuel des dons 2026), la ligne de période (« Période : 1er janv. 2026 - 31 déc. 2026 », ou les dates exactes pour une année de relevé qui ne commence pas en janvier), ainsi que la date et l'heure d'émission.
2. **Donor Information** (Renseignements sur le donateur) -- le nom du donateur, son adresse, son téléphone mobile, son courriel et son **Donor Number** (numéro de donateur) lorsqu'il en a un -- à côté de **Organization** (Organisme), le nom et l'adresse de votre église (ou l'**Organization Address** et le **Tax ID** des paramètres du relevé).
3. Pour les formats du Canada, de l'Australie et de la Nouvelle-Zélande, le bloc officiel du reçu.
4. **Statement Summary** (Résumé du relevé) -- le total de **Total Contributions** (contributions totales) et un tableau **Fund Breakdown** (ventilation par fonds) du total donné à chaque fonds.
5. **Contribution Details** (Détails des contributions) -- chaque don avec sa **Date**, son **Method** (mode de paiement), son **Fund** (fonds), son **Memo** (mémo, seulement lorsqu'au moins un don en comporte un) et son **Amount** (montant), se terminant par une ligne **Total Contributions**.
6. **Pledge Progress** (Progression des engagements) -- seulement pour les donateurs ayant un engagement de [campagne](campaigns.md) ou des dons à un fonds de campagne : chaque **Campaign** (campagne) avec le montant **Pledged** (engagé), le montant **Given** (donné) et le **Status** (statut) de l'engagement.
7. Une **Note** indiquant que le relevé résume les contributions reçues pendant l'année, la mention fiscale, et votre **Giving Note** (note sur les dons) si vous en avez défini une.

Un don qui n'est allé qu'à des fonds non déductibles est entièrement omis. Un don réparti entre un fonds déductible et un fonds non déductible figure avec ses deux lignes, et sur les formats des pays, la partie non déductible est présentée séparément sous « Gifts not eligible for a tax receipt » (dons non admissibles à un reçu fiscal).

## Paramètres des relevés {#statement-settings}

Cliquez sur **Statement format** (Format du relevé) en haut de la page Relevés de dons, ou allez dans **Paramètres** et cliquez sur modifier dans la section **Dons**. Les champs des relevés se trouvent sous **Fees & statements** (Frais et relevés). Cliquez sur **Save** (Enregistrer) lorsque vous avez terminé. Ces paramètres s'appliquent à **Tout imprimer**, au relevé d'un seul donateur imprimé depuis sa fiche, aux reçus d'un seul don, et aux relevés que les membres impriment depuis B1.church.

### Numéro d'identification fiscale et adresse de l'organisme {#tax-id-and-organization-address}

Sur le format **Standard**, renseignez le **Tax ID** (votre numéro d'identification fiscale ou autre numéro fiscal) et l'**Organization Address** (adresse de l'organisme) pour les imprimer sur chaque relevé et reçu :

- L'**Organization Address** remplace l'adresse de l'église figurant dans votre profil d'église, dans la zone Organization en haut du relevé. Laissez-la vide pour continuer à utiliser l'adresse du profil.
- Le **Tax ID** s'imprime sous l'adresse, sous la forme « Tax ID : ... ». Laissez-le vide et aucune ligne de numéro fiscal n'est imprimée.

Pour les formats du Canada, de l'Australie et de la Nouvelle-Zélande, la même zone porte le libellé du numéro d'enregistrement de votre pays, et les deux valeurs s'impriment plutôt dans le bloc officiel du reçu (voir plus bas).

### Mention fiscale {#tax-disclaimer}

Chaque relevé se termine par une phrase standard indiquant que votre église est un organisme sans but lucratif enregistré et qu'aucun bien ni service n'a été offert en échange des dons, à l'exception d'avantages religieux intangibles. Pour utiliser votre propre texte, saisissez-le dans **Tax Disclaimer** (mention fiscale). Votre texte remplace la phrase standard sur les relevés et les reçus. Saisissez `{churchName}` à l'endroit où le nom de votre église doit apparaître. Laissez la zone vide pour conserver la formulation standard.

La mention s'imprime en texte brut, et les sauts de ligne sont conservés. Sur un reçu d'un seul don, elle suit la même règle que la phrase standard : elle est omise lorsqu'une partie du don est allée à un fonds non déductible d'impôt.

### Mois de début de l'année des relevés {#statement-year-start-month}

Si votre année fiscale ou financière ne suit pas l'année civile, réglez **Statement Year Starts In** (L'année des relevés commence en) sur son premier mois, par exemple **July** (juillet) pour une année de juillet à juin. Elle commence en **January** (janvier) ; les églises qui la laissent ainsi ne constatent aucun changement.

Lorsqu'un autre mois est choisi :

- Une année de relevé porte le nom de l'année où elle commence. Avec un début en juillet, « 2025 » couvre du 1er juillet 2025 au 30 juin 2026, et s'affiche « 2025–2026 ».
- Le titre du relevé devient « 2025–2026 Annual Giving Statement » et la ligne de période affiche les dates exactes, par exemple « Période : 1 juill. 2025 - 30 juin 2026 ».
- La liste **Année** de cette page, les boutons d'année de la vue des dons d'une personne dans **Personnes**, la liste **Member Giving History** (historique des dons des membres), ainsi que l'historique et les relevés des membres dans B1.church utilisent tous ces années de relevé.

Les reçus d'un seul don ne sont pas touchés, puisqu'ils ne couvrent qu'un seul don.

## Numéros de donateur sur les relevés {#donor-numbers-on-statements}

Si une personne a un **Donor Number** (numéro de donateur) dans sa [fiche personne](../people/adding-people.md), il s'imprime sous son nom et son adresse sous la forme « Donor Number : ... » sur son relevé, dans **Tout imprimer** et sur les reçus d'un seul don. Les membres le voient aussi sur les relevés qu'ils impriment depuis B1.church. Les personnes sans numéro de donateur s'impriment comme auparavant.

## Mémos de dons sur les relevés {#gift-memos-on-statements}

Chaque relevé énumère chaque don avec sa date, son mode de paiement, son fonds et son montant. Lorsqu'au moins un don figurant sur un relevé comporte un **Mémo**, une colonne **Mémo** est ajoutée après le fonds afin que le donateur puisse voir à quoi servait chaque don. Les relevés sans mémo conservent la mise en page à quatre colonnes. Les **Notes** d'un don sont internes et n'apparaissent jamais sur un relevé. Les fichiers CSV du ZIP incluent le mémo comme dernière colonne.

Pour indiquer une affectation sur le relevé, saisissez-la comme **Mémo** du don lors de [l'enregistrement du don](recording-donations.md), ou attribuez-lui son propre [fonds](funds.md) si vous souhaitez en obtenir le total séparément.

## Dons en nature sur les relevés {#in-kind-gifts}

Un don en nature [enregistré sans montant](recording-donations.md#in-kind-gifts) figure avec son article dans la colonne **Méthode** (« En nature - Piano droit ») et une cellule **Montant** vide. Il n'ajoute rien au **Total des contributions**, et un fonds n'ayant reçu que de tels dons est exclu de la **Répartition par fonds**. Les reçus d'un seul don et le relevé qu'un membre imprime dans B1.church fonctionnent de la même manière. Dans les fichiers CSV de l'archive ZIP, le montant vaut 0 et l'article figure dans la colonne `methodDetails`. Un don en nature enregistré avec un montant affiche ce montant et entre dans les totaux.

## Formats de reçus pour le Canada, l'Australie et la Nouvelle-Zélande {#receipt-formats-for-canada-australia-and-new-zealand}

Les églises situées hors des États-Unis peuvent faire passer le relevé à la mise en page officielle de reçu de leur pays. Ouvrez les [paramètres des relevés](#statement-settings) et réglez le **Format du relevé** (qui commence sur **Standard**) sur **Canada - reçu officiel de l'ARC**, **Australie** ou **Nouvelle-Zélande**, puis remplissez les champs de ce format : votre numéro d'enregistrement (**Numéro d'enregistrement ARC**, **ABN** ou **Numéro d'enregistrement d'organisme de bienfaisance NZ**), l'**Adresse de l'organisation**, le **Nom du signataire autorisé** et, pour le Canada, la **Ville de délivrance**. Cliquez sur **Enregistrer**.

Les relevés comportent alors la formulation qu'attend votre autorité fiscale (pour le Canada, « Reçu officiel aux fins de l'impôt sur le revenu » avec la référence de l'ARC), un numéro de reçu sous la forme `YEAR-DONORID`, le montant admissible compté uniquement à partir des fonds déductibles d'impôt, ainsi qu'une ligne distincte pour les dons versés à des fonds non déductibles. Les donateurs voient le même bloc de reçu lorsqu'ils impriment leur propre relevé depuis B1.church.

## Ce que voient les membres dans B1.church {#what-members-see-in-b1church}

La même section **Dons** des paramètres contrôle ce que les membres voient sur leur propre page de dons dans B1.church :

- **Historique des dons des membres** détermine les années visibles par les membres. **Toutes les années** est la valeur par défaut. **Jusqu'en 2025** (ou toute autre année, affichée comme **Jusqu'en 2025–2026** lorsque votre [année de relevé](#statement-year-start-month) ne commence pas en janvier) s'arrête à cette année, de sorte que les membres ne peuvent ni consulter ni imprimer une année ultérieure tant que vous ne l'avez pas autorisée. Utilisez cette option pour retenir l'année en cours pendant que vous terminez les corrections et les remboursements. **Masqué** supprime complètement l'historique des dons, les totaux annuels et l'impression des relevés. Les membres peuvent toujours donner.
- **Note sur les dons** est un court message affiché sur la page de dons du membre et dans son historique, et imprimé au bas de chaque relevé de dons, y compris les relevés que vous imprimez ici. Utilisez-la pour des éléments comme votre politique de remboursement.

Ces paramètres ne modifient que ce que voient les membres. Vous pouvez toujours imprimer n'importe quelle année depuis cette page.

## Étapes suivantes {#next-steps}

Si vous devez vérifier les détails des dons avant de générer les relevés, consultez la page [Rapports sur les dons](donation-reports.md) ou examinez les [lots](batches.md) individuels. Pour imprimer ou réimprimer le relevé d'un seul donateur, ouvrez sa fiche et utilisez **Statement** dans la vue des dons -- voir [Dons sur la fiche d'une personne](person-giving.md). Tous les paramètres des relevés figurent aussi dans la [Référence des paramètres de dons](giving-settings.md#statement-fields).
