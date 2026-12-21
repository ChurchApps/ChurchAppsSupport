---
title: "Rechercher des membres"
description: "Retrouvez votre famille sur la borne B1 Checkin en tapant les chiffres du téléphone ou un nom de famille, voyez les résultats pendant la saisie, numérisez un code d'enregistrement téléphonique et inscrivez-vous comme invité si vous visitez l'église pour la première fois."
---

# Rechercher des membres

<div class="article-intro">

Après avoir sélectionné un service, vous arrivez à l'écran de recherche des membres -- l'écran sur lequel la borne reste entre deux familles. Il vous accueille avec **Bienvenue ! Enregistrons votre arrivée.** et un pavé numérique. Recherchez par numéro de téléphone ou par nom de famille, touchez votre nom, et la borne charge votre foyer.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Sélectionnez un service](./selecting-service.md) depuis l'écran des services
- Assurez-vous que votre foyer a été [ajouté au système](../../b1-admin/people/adding-people.md) par un administrateur de l'église

</div>

## Rechercher par numéro de téléphone {#searching-by-phone-number}

L'écran de recherche s'ouvre en mode téléphone, avec un grand pavé numérique à l'écran.

1. Saisissez au moins les **4 derniers chiffres** d'un numéro de téléphone enregistré pour l'un des membres de votre foyer. Les chiffres apparaissent au-dessus du pavé, mis en forme comme un numéro de téléphone au fur et à mesure ; la borne accepte jusqu'à 10 chiffres. L'indication **Votre numéro complet fonctionne aussi** vous rappelle qu'il est possible de saisir davantage.
2. Les personnes correspondantes apparaissent au-dessus du pavé peu après que vous avez cessé de taper (voir [Résultats pendant la saisie](#results-as-you-type)). Touchez votre nom pour continuer, ou touchez **Rechercher** pour afficher l'écran complet des résultats.

Si vous saisissez exactement 4 chiffres, la borne les compare aux **4 derniers chiffres** des numéros enregistrés. Si vous en saisissez davantage, elle compare le numéro complet. Utilisez la touche de retour arrière pour corriger un chiffre, ou la touche d'effacement pour recommencer.

## Rechercher par nom {#searching-by-name}

1. Touchez **Rechercher par nom** (la touche du clavier en bas à gauche du pavé).
2. Dans la zone **Saisissez le nom de famille**, tapez au moins **2 lettres** du nom de famille. L'écran vous le rappelle : **Veuillez saisir au moins deux lettres du nom de famille.**
3. Les personnes correspondantes apparaissent sous la zone pendant que vous tapez. Touchez votre nom, ou touchez **Rechercher** (ou la touche de recherche du clavier) pour afficher l'écran complet des résultats.

Pour revenir au pavé, touchez **Utiliser le numéro de téléphone**.

## Résultats pendant la saisie {#results-as-you-type}

Il n'est pas nécessaire de toucher **Rechercher**. Dès que vous avez saisi au moins 4 chiffres ou 2 lettres, les personnes correspondantes apparaissent sous le pavé ou sous la zone de nom peu après que vous avez cessé de taper, et la liste se met à jour au fil de votre saisie. Touchez une personne de la liste pour continuer. Si rien ne correspond encore, la liste indique **Aucune correspondance trouvée** ; continuez à taper ou vérifiez le numéro.

Toucher **Rechercher** affiche plutôt l'écran complet des résultats, avec en titre le nombre de résultats (par exemple **3 résultats**) et un bouton **Retour au clavier**. Chaque résultat affiche le **nom** et la **photo** de la personne (si une photo est enregistrée).

## Sélectionner une personne {#selecting-a-person}

Touchez la ligne d'une personne. La borne charge tous les membres du foyer de cette personne et ouvre l'[écran de vérification du foyer](./household-review.md). La ligne affiche un indicateur de chargement pendant le chargement.

Si aucun résultat n'est trouvé, l'écran affiche **Aucune correspondance trouvée** avec une suggestion d'essayer un autre numéro de téléphone ou un autre nom de famille. Touchez **Réessayer** pour effacer la recherche, ou **Rechercher par nom** / **Utiliser le numéro de téléphone** pour changer de mode. Si la recherche elle-même échoue -- généralement parce que la tablette a perdu sa connexion -- la borne affiche **Impossible de terminer la recherche. Veuillez réessayer.**

:::tip
Rechercher par les 4 derniers chiffres d'un numéro de téléphone est le moyen le plus rapide de retrouver votre famille. Encouragez les membres à utiliser cette méthode pour un enregistrement plus rapide.
:::

:::warning
Le téléphone mobile de chaque adulte doit figurer sur sa fiche de personne pour que la recherche par téléphone le trouve. Si une famille ne peut pas être trouvée par téléphone, recherchez par nom de famille, ou demandez à un bénévole de l'aider à faire [ajouter son numéro de téléphone](../../b1-admin/people/adding-people.md). Les visiteurs qui viennent pour la première fois peuvent utiliser [S'inscrire comme invité](#registering-as-a-guest) lorsque cette option est activée.
:::

## Autres boutons de l'écran de recherche {#other-buttons-on-the-lookup-screen}

Sous le pavé, vous pouvez voir jusqu'à trois autres actions, selon la configuration de l'église et de cette tablette :

- **Scanner un code** -- pour les familles qui ont déjà [pointé leur arrivée sur leur téléphone](./scanning-codes.md) et ont besoin que leurs étiquettes soient imprimées.
- **S'inscrire comme invité** -- affiché lorsque l'église a activé l'inscription des invités par code QR (voir plus bas).
- **Enregistrer la sortie** -- affiché uniquement sur les [postes d'enregistrement assisté](../getting-started/admin-settings.md#self-service-and-manned-stations) ; ouvre le [parcours de sortie](./checking-out.md). Sur un poste de sortie, le parcours s'ouvre sur le clavier de codes de sortie au lieu de cet écran.
- **Liste d'arrivée** -- affichée uniquement sur les postes d'enregistrement assisté ; une liste d'attente des quatre derniers chiffres de téléphone, pour les familles qui arrivent pendant que le kiosque est hors ligne. Voir [Tenir une liste d'attente pendant une panne](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Si la borne reste inutilisée sur cet écran assez longtemps, le diaporama de l'[écran de veille](../getting-started/kiosk-display.md#idle-screen) de l'église démarre (lorsqu'un écran de veille est configuré). Touchez n'importe où pour revenir au pavé.

## S'inscrire comme invité {#registering-as-a-guest}

Si votre église a activé l'inscription des invités par code QR, un lien **S'inscrire comme invité** apparaît sous le pavé. Les visiteurs qui viennent pour la première fois peuvent l'utiliser pour ajouter leur famille au système de l'église avant de pointer leur arrivée.

1. Touchez **S'inscrire comme invité**. Une fenêtre s'ouvre avec un code QR et le message **Numérisez pour vous inscrire comme invité.**
2. Choisissez comment remplir le [formulaire d'inscription des invités](../../b1-church/checkin/guest-registration.md) :
   - **Sur votre téléphone** -- Numérisez le code QR, remplissez le formulaire sur votre téléphone, puis touchez **OK** pour fermer la fenêtre.
   - **Sur la borne** -- Touchez **S'inscrire ici** pour ouvrir le même formulaire directement sur la tablette. Remplissez-le et touchez **S'inscrire**, puis touchez **Terminé** (ou la flèche de retour) pour revenir à l'écran de recherche. Lorsque le kiosque fonctionne dans un navigateur web, ce bouton affiche **Afficher le code QR en grand** et ouvre un code QR plein écran à scanner à la place du formulaire.
3. Une fois inscrit, recherchez votre famille par nom ou par numéro de téléphone pour pointer votre arrivée.

:::info
Le formulaire ouvert avec **S'inscrire ici** reste sur la page d'inscription des invités -- les visiteurs ne peuvent pas naviguer vers d'autres parties du site web de l'église depuis la borne. Si personne ne touche ni ne saisit dans le formulaire pendant 2 minutes, la borne le ferme et revient à l'écran de recherche. Chaque fois que le formulaire se ferme, tout ce qui y a été saisi est effacé afin que la famille suivante commence avec un formulaire vierge.
:::

Les responsables de l'église activent cette option et choisissent les champs du formulaire dans B1 Admin ; voir [Inscription des invités par code QR](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code).

## Imprimer les étiquettes pour un pointage par téléphone {#printing-labels-for-a-phone-check-in}

Les familles qui ont déjà pointé leur arrivée sur leur téléphone via le [pointage autonome de B1 Church](../../b1-church/checkin/self-checkin.md) peuvent imprimer leurs étiquettes nominatives à la borne sans se rechercher elles-mêmes : touchez **Scanner un code** et présentez le code QR du téléphone devant la caméra. Un poste peut aussi être configuré pour s'ouvrir directement sur le scanneur. Les deux cas sont détaillés dans [Numériser un code d'enregistrement téléphonique](./scanning-codes.md).

## Étape suivante {#next-step}

Après avoir sélectionné une personne, vous allez [vérifier votre foyer](./household-review.md) et gérer les affectations aux groupes.

## Articles connexes {#related-articles}

- [Numériser un code d'enregistrement téléphonique](./scanning-codes.md)
- [Vérifier votre foyer](./household-review.md)
- [Sortie et sécurité des enfants](./checking-out.md)
- [Affichage de la borne, écran de veille et langue](../getting-started/kiosk-display.md)
