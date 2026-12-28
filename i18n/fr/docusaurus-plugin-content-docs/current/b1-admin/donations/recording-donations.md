---
title: "Enregistrer des dons"
description: "Enregistrez les dons de votre église dans B1 Admin en créant un lot, en saisissant les dons un à un, en important un CSV ou en consignant un don depuis le profil d'un donateur."
---

# Enregistrer des dons

<div class="article-intro">

L'enregistrement des dons dans B1 Admin se fait par le système de lots. Vous créez un lot qui représente une collecte (comme une offrande du dimanche), puis vous ajoutez les dons individuels à ce lot. Cela garde vos registres de dons organisés et faciles à rapprocher.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Configurez vos [fonds](funds.md) afin de pouvoir affecter les dons aux bonnes catégories
- Créez un [lot](batches.md) pour accueillir les dons que vous allez saisir
- Assurez-vous que les donateurs figurent dans votre [répertoire des personnes](../people/adding-people.md) afin de pouvoir les retrouver lors de la saisie des dons
- Vous devez disposer de **Modifier les dons**, ou de **Saisir des dons** pour un lot encore ouvert, pour saisir des dons dans un lot (voir [Qui peut modifier un lot](batches.md#who-can-change-a-batch))

</div>

## Créer un lot et ajouter des dons {#creating-a-batch-and-adding-donations}

1. Dans **B1 Admin**, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Dons** et cliquez sur **Lots**.
2. Cliquez sur **Ajouter un lot** en haut de la page.
3. Saisissez un nom pour le lot (par exemple « Offrande du dimanche - 5 janv. ») et sélectionnez la date. Cliquez sur **Enregistrer**.
4. Votre nouveau lot apparaît dans la liste, avec zéro don et 0,00 $.
5. Cliquez sur le **nom du lot** pour l'ouvrir.

## Saisir les dons individuels {#entering-individual-donations}

1. Sur la page de détail du lot, le panneau de saisie des dons apparaît à côté de la liste des dons. Sous **Sélectionner une personne ou anonyme**, saisissez le nom du donateur dans le champ de recherche pour le trouver, ou cliquez sur **Anonyme**. (Cliquer sur **Ajouter un don** en haut de la page vous amène directement à ce panneau.)
2. Après avoir sélectionné une personne, le formulaire de saisie affiche les champs **Date** (qui commence à la date du lot), **Mode** (Chèque, Espèces, Carte, Argent mobile ou En nature), **Fonds** (affiché lorsque votre église a plus d'un fonds), **Mémo (imprimé sur le relevé)**, **Notes (interne)**, **Montant** et **N° de chèque** (ou **4 derniers chiffres** pour les dons par carte, ou **Article** pour décrire un don en nature ; les dons en espèces n'ont pas de champ de détail). Cliquez sur **Changer** à côté du nom du donateur pour choisir quelqu'un d'autre.
3. Remplissez les détails et cliquez sur **Ajouter le don** (ou appuyez sur Entrée). Si le montant est vide ou égal à zéro, le formulaire vous demande de saisir un montant supérieur à zéro au lieu d'enregistrer. La seule exception est un [don en nature](#in-kind-gifts), qui peut être enregistré sans montant.
4. Le don est ajouté à la liste des dons, et le formulaire se réinitialise pour que vous puissiez saisir le suivant. La date, le mode, le fonds, le mémo et les notes restent tels que vous les avez définis ; une pile de chèques semblables ne nécessite donc que le donateur, le montant et le numéro de chèque.

Le premier don que vous saisissez commence à la date du lot. Si vous modifiez la date, le don suivant commence à la date utilisée, que vous le saisissiez dans le panneau de saisie rapide ou dans l'éditeur de don complet, jusqu'à ce que vous quittiez le lot.

### Dons en nature sans montant {#in-kind-gifts}

Lorsqu'une personne donne un article au lieu d'argent, comme un piano ou une voiture, vous n'avez pas à lui attribuer une valeur. Réglez la **Méthode** sur **En nature**, décrivez le don dans la zone **Article**, et laissez le montant vide. Cela fonctionne dans le panneau de saisie, dans l'éditeur de don complet et dans **Enregistrer un don**. Si l'article et le montant sont tous deux vides, le formulaire vous demande de « Décrire l'article, ou saisir un montant. »

Sur le [relevé de dons](giving-statements.md#in-kind-gifts) du donateur, le don s'imprime sous la forme « En nature - Piano droit » avec un montant vide, et il n'ajoute rien à ses totaux. Vos propres listes de lots et de dons l'affichent comme 0,00 $. Si vous saisissez un montant, le don est enregistré et totalisé comme les autres.

Pour retirer une estimation d'un don déjà saisi, cliquez sur **Modifier** sur le don, assurez-vous que la zone **Article** est remplie, effacez le montant, puis cliquez sur **Enregistrer**.

### Ajouter un donateur qui n'est pas encore dans la base de données

Si la recherche de donateurs ne trouve personne, le panneau affiche **Aucun enregistrement trouvé** avec un lien **Ajouter une nouvelle personne**.

1. Cliquez sur **Ajouter une nouvelle personne**.
2. Saisissez le **Prénom** et le **Nom** du donateur, et éventuellement son **Courriel**, puis cliquez sur **Ajouter**. Si B1 trouve des personnes qui pourraient déjà être ce donateur, il les liste pour que vous puissiez choisir **Utiliser l'existant** ou **Créer quand même**.
3. La nouvelle personne est immédiatement sélectionnée comme donateur, afin que vous puissiez terminer la saisie du don sans quitter le lot.

Le même lien apparaît dans la recherche de donateurs de l'éditeur de don complet. Il n'est proposé qu'aux personnes autorisées à modifier les fiches de personnes ; les autres peuvent toujours rechercher les donateurs existants.

:::tip Mémo ou Notes ?
Le **Mémo** est imprimé sur le relevé de dons et le reçu du donateur, à côté du don. Utilisez-le pour ce que le donateur doit voir, comme l'affectation d'un don destiné à un usage précis (« Voyage des jeunes »). Les **Notes** sont réservées à votre personnel et ne sont jamais imprimées. Lorsqu'une personne donne en ligne, tout ce qu'elle saisit dans la zone mémo du formulaire de don est enregistré comme mémo du don.
:::

:::info
Si le lot a été [fermé](batches.md#closing-and-reopening-a-batch), le panneau de saisie et les liens **Modifier** sont masqués pour quiconque ne dispose pas de **Modifier les dons**, et un avis en haut du lot indique qu'il est fermé. Demandez à une personne disposant de **Modifier les dons** de le rouvrir.
:::

:::tip
Vous pouvez saisir rapidement plusieurs dons à la suite sans quitter la page du lot. Le formulaire se réinitialise après chaque saisie, ce qui vous permet de parcourir efficacement une pile de chèques ou d'enveloppes.
:::

## Importer des dons depuis un fichier CSV {#importing-donations-from-a-csv-file}

Si vos dons figurent déjà dans un tableur -- par exemple un export d'un autre système de dons ou la feuille de comptage d'une équipe de comptage -- vous pouvez les importer dans un lot au lieu de les saisir un par un.

1. Ouvrez le lot et cliquez sur **Importer un CSV** en haut de la page. (Le bouton apparaît lorsque vous pouvez modifier le lot et que votre église dispose d'au moins un [fonds](funds.md).)
2. Cliquez sur **Choisir un fichier CSV** et sélectionnez votre fichier. Le fichier doit comporter une ligne d'en-tête, et les colonnes peuvent être dans n'importe quel ordre :
   - **Montant** (obligatoire ; `Total` fonctionne aussi) -- Les symboles monétaires et les virgules sont ignorés, de sorte que `$1,250.00` convient. Le montant doit être supérieur à zéro, y compris pour les dons en nature.
   - **Date** -- Utilisez un format comme `2026-10-25` ou `10/25/2026`. Si elle est vide, la date du lot est utilisée.
   - **Fonds** -- Le nom du fonds, sans tenir compte des majuscules. S'il est vide, votre premier fonds est utilisé.
   - **Mode** -- **Chèque**, **Espèces**, **Carte**, **Argent mobile** ou **En nature**. S'il est vide, **Chèque** est utilisé.
   - **Numéro de chèque** -- Le numéro du chèque (ou un autre détail de paiement).
   - **Notes**
   - **Courriel**, **Nom**, ou **Prénom** et **Nom** -- Utilisés pour associer le donateur à quelqu'un de votre base de données. Un nom écrit « Tremblay, Jean » est lu comme « Jean Tremblay ».
3. Vérifiez l'aperçu. Chaque ligne affiche son numéro, le donateur tel qu'il figure dans le fichier, la **Correspondance**, le fonds et le montant :
   - Le nom d'une personne signifie que le donateur a été associé. B1 fait d'abord la correspondance par courriel, puis par nom exact, et seulement lorsqu'une seule personne correspond.
   - **Introuvable — anonyme** signifie qu'aucune correspondance unique n'a été trouvée. Le don est importé comme anonyme, et « Importé comme : » suivi du nom du donateur est ajouté à ses notes afin que vous puissiez l'attribuer plus tard.
   - Un message en rouge comme **Montant invalide**, **Fonds inconnu**, **Mode inconnu** ou **Date invalide** signifie que cette ligne sera ignorée. Corrigez le fichier et sélectionnez-le de nouveau pour l'inclure.
4. Cliquez sur **Importer** (le bouton indique le nombre de lignes qui seront importées). Les dons sont ajoutés au lot.

:::tip
Après l'importation, utilisez **Modifier** sur tout don anonyme pour choisir la bonne personne. La note « Importé comme : » vous indique de qui le fichier disait qu'il provenait. Choisir la personne démarre aussi tout [déclencheur de flux de travail](../serving/workflows.md#triggers) **Don · Créé** pour ce don, ce qu'un don anonyme ne peut pas faire.
:::

## Consigner un don depuis la fiche d'une personne {#logging-a-gift-from-a-persons-record}

Pour enregistrer un seul don sans ouvrir de lot, ouvrez la fiche du donateur dans **Personnes** et cliquez sur **Consigner un don** (dans le résumé des dons, ou dans la vue des dons de la personne).

1. Définissez la **Date** et le **Montant**. (Un [don en nature](#in-kind-gifts) peut être enregistré sans montant.)
2. Choisissez le **Fonds** et le **Mode** (Chèque, Espèces, Carte, Argent mobile ou En nature), puis saisissez le **N° de chèque**, les **4 derniers chiffres** ou l'**Article** (pour les dons en nature) si nécessaire.
3. Ajoutez éventuellement des **Notes**, puis cliquez sur **Enregistrer**.

Le don est enregistré dans le lot de cette date. Si aucun lot n'existe encore pour cette date, un lot est créé automatiquement, nommé d'après la date.

## Répartir un don entre plusieurs fonds {#splitting-a-donation-across-multiple-funds}

Il arrive qu'un même donateur donne à plus d'un fonds dans une seule transaction. Pour gérer ce cas :

1. Sous le panneau de saisie, cliquez sur le lien vers l'**éditeur de don complet** (ou cliquez sur **Modifier** sur la ligne d'un don existant). Le donateur que vous avez choisi et ce que vous avez déjà saisi dans le panneau de saisie (montant, fonds, méthode, numéro de chèque, mémo et notes) sont repris dans l'éditeur. Un nouveau don commence à la date du lot, ou à la date du dernier don saisi si vous l'avez modifiée.
2. Dans l'éditeur complet, saisissez un montant et un fonds, puis cliquez sur **Ajouter** pour ajouter un autre fonds et un autre montant. Le total est calculé à partir des montants de chaque fonds.
3. Cliquez sur **Enregistrer**. Un don sans montant dans aucun fonds n'est pas enregistré, sauf s'il s'agit d'un [don en nature](#in-kind-gifts) ; l'éditeur demande un montant supérieur à zéro.

:::info
La répartition d'un don entre plusieurs fonds est courante lorsqu'un donateur rédige un seul chèque affecté à plusieurs fins, comme le Fonds général et les Missions.
:::

## Modifier ou retirer des dons {#editing-or-removing-donations}

Pour modifier un don, cliquez sur le bouton **Modifier** sur sa ligne dans le lot. Vous pouvez changer la date, le montant, le fonds, le mode de paiement (Chèque, Espèces, Carte, Argent mobile ou En nature) ou tout autre détail, y compris le **Mémo** et les **Notes**. Pour un don en nature, l'éditeur intitule le champ de détail **Article** afin que vous puissiez décrire ce qui a été donné. Cliquez sur **Enregistrer** lorsque vous avez terminé.

:::tip
La ligne sous le nom du lot, en haut de la page, se met à jour automatiquement pour afficher la date du lot, le nombre de dons et le montant total en dollars à mesure que vous ajoutez ou modifiez des saisies. Utilisez-la pour rapprocher les montants de votre bordereau de dépôt.
:::

### Déplacer un don vers un autre lot

Si un don a été saisi dans le mauvais lot, inutile de le supprimer puis de le ressaisir. Cliquez sur **Modifier** pour le don et utilisez la liste déroulante **Lot** dans l'éditeur. Elle liste chaque lot ouvert, du plus récent au plus ancien, sous la forme « 1 nov. 2025 – Offrande du dimanche » (ou seulement la date pour un lot sans nom), ainsi que le lot actuel du don même s'il est fermé. Choisissez le bon lot et cliquez sur **Enregistrer**. Les deux totaux de lots sont mis à jour et, comme il s'agit d'une modification et non d'un nouveau don, aucun [flux de travail](../serving/workflows.md#triggers) « Don · Créé » n'est relancé.

Les personnes disposant de **Saisir des dons** ne peuvent déplacer un don qu'entre deux lots ouverts ; **Modifier les dons** permet de le déplacer n'importe où.

## Statuts des dons {#gift-statuses}

La plupart des dons n'affichent aucun badge : ils sont complets et comptent partout. Les dons en ligne peuvent porter l'un de ces badges dans la liste des lots et sur l'impression du lot :

- **En attente** -- un don par prélèvement bancaire (ACH) que Stripe est encore en train de régler. Le montant s'affiche en orange et est déjà inclus dans le total du lot. Il passe à l'état complet automatiquement lorsque le paiement est encaissé.
- **Remboursé** -- le don a été remboursé via la passerelle (voir ci-dessous) ou le donateur a gagné un litige sur sa carte. Le montant est barré et exclu du total du lot, des totaux par fonds, des rapports et des relevés.
- **Partiellement remboursé** -- une partie du don a été remboursée en ligne. Le montant affiché est celui qui reste, et c'est celui que prennent en compte les totaux et les relevés.
- **Échoué** -- la passerelle n'a pas pu encaisser le don. Il est exclu des totaux de lots, des sous-totaux par fonds, de l'exportation QuickBooks et du lot imprimé.

Les dons échoués figurent aussi sur [Dons échoués](failed-gifts.md), où vous pouvez les relancer.

## Rembourser un don {#refunding-a-donation}

Si un donateur a été débité par erreur ou demande le remboursement de son argent, vous pouvez rembourser un don complété directement depuis son écran de modification -- inutile de passer par le tableau de bord de votre passerelle de paiement. Les remboursements depuis B1 Admin sont disponibles pour **Stripe** ; pour les autres fournisseurs, remboursez le paiement depuis le tableau de bord du fournisseur (voir [Remboursements effectués dans le tableau de bord du fournisseur](#refunds-in-provider-dashboard)).

1. Ouvrez le don et cliquez sur **Modifier**.
2. Cliquez sur le bouton **Rembourser**, à côté de Supprimer, au bas du formulaire.
3. Confirmez la boîte de dialogue : « Rembourser ce don intégralement par la passerelle de paiement ? Cette action est irréversible. »

Le don est remboursé intégralement par la passerelle de paiement d'origine et marqué **Remboursé** dans vos listes de dons. Si Stripe refuse le remboursement (par exemple, le paiement a déjà été remboursé dans le tableau de bord Stripe), le message de la passerelle apparaît en rouge en haut du formulaire et le don reste inchangé.

:::warning
Le bouton **Rembourser** rembourse toujours tout ce qui reste du don -- il n'est pas possible de rembourser un montant partiel depuis B1 Admin. Pour ne rendre qu'une partie d'un don, effectuez le remboursement dans le tableau de bord de votre fournisseur. Un remboursement ne peut pas être annulé une fois confirmé.
:::

:::info
Le bouton **Rembourser** n'apparaît qu'aux personnes disposant de **Modifier les dons**, et seulement pour les dons payés en ligne (ils ont une transaction sur la passerelle) et qui sont encore au statut **Complété**. Les dons saisis manuellement (espèces, chèque) n'ont pas de transaction sur une passerelle à rembourser -- modifiez-les ou supprimez-les à la place.
:::

Les remboursements en argent mobile via **PawaPay** peuvent prendre plus de temps qu'un remboursement par carte. Si l'argent est encore en route, B1 le signale et le don passe à **Refunded** une fois que PawaPay le confirme.

### Remboursements effectués dans le tableau de bord de votre fournisseur {#refunds-in-provider-dashboard}

Lorsque vous remboursez un don dans le tableau de bord **Stripe**, **PayPal** ou **Paystack**, B1 met le don à jour pour vous :

- Un remboursement **intégral** fait passer le don à **Remboursé**.
- Un remboursement **partiel** le fait passer à **Partiellement remboursé** et ramène le montant à ce qui reste. Si le don était réparti entre plusieurs fonds, chaque fonds est réduit de sa part.

:::info
**PayPal :** si votre église a connecté PayPal avant décembre 2026, ouvrez vos [paramètres de dons en ligne](online-giving-setup.md) et cliquez une fois sur **Enregistrer** pour que PayPal commence à informer B1 des remboursements.

**Kingdom Funding :** B1 n'est informé que lorsqu'un paiement est annulé avant son règlement, et seulement si l'événement `transaction.void.success` est activé dans votre portail marchand. Saisissez à la main un remboursement effectué après le règlement en modifiant le don.

**PawaPay :** B1 ne connaît que les remboursements que vous lancez dans B1 Admin. Si vous remboursez un don dans le tableau de bord PawaPay, modifiez le don dans B1 à la main.
:::

## Imprimer un reçu pour un seul don {#printing-a-receipt-for-one-gift}

Lorsqu'une personne remet un chèque, paie un événement ou un t-shirt, ou qu'un organisme visiteur apporte un don, vous pouvez imprimer un reçu pour ce seul don, au lieu de tout un lot ou d'un relevé de fin d'année.

1. Ouvrez le lot qui contient le don.
2. Cliquez sur **Reçu** à côté de **Modifier** sur la ligne du don. Toute personne qui peut ouvrir le lot voit **Reçu**, même si elle ne peut pas modifier les dons. Vous pouvez aussi cliquer sur **Reçu** au bas du formulaire Modifier le don.
3. Cliquez sur **Imprimer**, ou sur **Fermer** pour revenir en arrière.

Le reçu utilise la même mise en page que le relevé de dons : votre église et le donateur (ou « Anonyme »), la date et le mode du don, chaque fonds et son montant, le mémo du don (s'il en a un), le **Numéro de donateur** du donateur (s'il en a un), votre Note sur les dons, et le bloc de reçu officiel si vous avez défini un **Format du relevé** (voir [Relevés de dons](giving-statements.md)). Le numéro de reçu de ce bloc correspond à l'identifiant du don. Sur le format **Standard**, votre **Tax ID** et votre **Adresse de l'organisme** s'impriment dans la boîte de l'organisme lorsque vous les avez renseignés (voir [Paramètres des relevés](giving-statements.md#statement-settings)).

:::info
La mention « aucun bien ni service fourni » (ou votre propre **Mention fiscale**, si vous en avez défini une) n'est imprimée que lorsque chaque fonds du don est marqué comme déductible d'impôt. Si une partie du don est allée à un fonds non déductible, comme des frais d'événement ou un achat, le reçu omet cette mention afin de se lire comme un paiement plutôt que comme un don de bienfaisance.
:::

:::tip
Les dons en ligne reçoivent déjà automatiquement un courriel de remerciement ; le reçu n'est donc surtout utile pour les dons saisis à la main.
:::

## Étapes suivantes {#next-steps}

- Vérifiez vos saisies à l'aide des [Rapports sur les dons](donation-reports.md) pour en confirmer l'exactitude
- Ouvrez la fiche d'un donateur pour voir tout ce qu'il a donné et imprimer un seul relevé -- voir [Dons sur la fiche d'une personne](person-giving.md)
- En fin d'année, générez les [Relevés de dons](giving-statements.md) de vos donateurs
