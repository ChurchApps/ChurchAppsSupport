---
title: "Paramètres d'administration et NIP de la borne"
sidebar_label: "Paramètres d'administration"
description: "Ouvrez les paramètres d'administration cachés d'une borne B1 Checkin, protégez-les par un NIP, passez entre les modes libre-service et poste avec personnel, et déconnectez la tablette."
---

# Paramètres d'administration et NIP de la borne

<div class="article-intro">

Chaque tablette B1 Church Checkin dispose d'un écran **Paramètres d'administration** caché, destiné au bénévole ou au membre du personnel qui en a la charge. Depuis cet écran, vous modifiez le service ou l'imprimante, protégez la borne par un NIP, activez les outils des postes avec personnel, faites démarrer la tablette sur le scanneur de caméra, envoyez une diffusion d'urgence ou vous déconnectez. Ces paramètres résident sur la tablette elle-même ; chaque borne peut donc être configurée différemment.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Connectez-vous](./logging-in.md) à la borne et sélectionnez votre église
- Si un NIP de borne a déjà été défini, connaissez-le -- il n'est pas possible de le réinitialiser depuis l'application

</div>

## Ouvrir les paramètres d'administration

Les paramètres d'administration sont volontairement cachés afin que les familles qui utilisent la borne ne puissent pas en modifier la configuration.

1. Touchez le **logo de l'église** dans l'en-tête **sept fois** de suite rapidement. Attendez plus de deux secondes et le compte recommence à zéro.
2. Si un NIP de borne est défini, la fenêtre **Saisir le NIP d'administration** apparaît. Saisissez le NIP sur le pavé numérique et touchez **OK**.
3. L'écran **Paramètres d'administration** s'ouvre.

Touchez **Retour à la borne** en bas pour revenir à l'écran d'où vous venez.

:::tip
Lorsqu'une imprimante est sélectionnée, un petit voyant d'état apparaît à droite de l'en-tête. Toucher ce voyant ouvre directement les [paramètres de l'imprimante](./printer-setup.md) ; la demande de NIP s'affiche d'abord si un NIP est défini.
:::

## Les options des paramètres d'administration

| Option | Ce qu'elle fait |
|---|---|
| **Changer de service** | Revient à l'[écran des services](../check-in/selecting-service.md) pour choisir un autre service pour cette borne. |
| **Changer d'imprimante** | Ouvre les [paramètres de l'imprimante](./printer-setup.md) pour rechercher, sélectionner et tester une imprimante d'étiquettes. |
| **Définir le NIP d'administration** / **Modifier le NIP d'administration** | Crée ou modifie le NIP qui protège les paramètres d'administration. L'option affiche **Définir le NIP d'administration** tant qu'aucun NIP n'existe. Voir [Protéger la borne par un NIP](#protecting-the-kiosk-with-a-pin). |
| **Diffusion d'urgence** | Envoie un texto aux tuteurs de chaque foyer enregistré à un service. Voir [Diffusion d'urgence](../check-in/checking-out.md#emergency-broadcast). |
| **Mode poste avec personnel** | Interrupteur. Ajoute l'enregistrement de sortie, l'appel, la réimpression et la modification des profils à ce poste. Voir [Libre-service et postes avec personnel](#self-service-and-manned-stations). |
| **Démarrer sur le scanneur** | Interrupteur. Ouvre le scanneur de caméra au lieu du clavier, et y revient après chaque enregistrement. Voir [Démarrer sur le scanneur](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Déconnexion** | Déconnecte la tablette du compte de la borne. Voir [Se déconnecter](#logging-out). |

La version de l'application est affichée en bas de l'écran. Gardez-la sous la main si vous contactez le support.

## Protéger la borne par un NIP {#protecting-the-kiosk-with-a-pin}

Sans NIP, toute personne qui connaît le geste des sept touches peut ouvrir les paramètres d'administration. Un NIP est fortement recommandé sur toute tablette laissée dans un hall.

### Définir un NIP

1. Ouvrez les paramètres d'administration et touchez **Définir le NIP d'administration**.
2. Sous **Saisissez un NIP**, tapez **de 4 à 6 chiffres** sur le pavé numérique. Les six cercles au-dessus du clavier se remplissent à mesure que vous tapez ; les deux derniers sont en pointillés parce qu'ils sont facultatifs. Touchez **Continuer**. Un NIP de moins de quatre chiffres affiche **Le NIP doit comporter au moins 4 chiffres**.
3. Sous **Confirmez votre NIP**, saisissez de nouveau les mêmes chiffres et touchez **Confirmer votre NIP**. Si les deux saisies diffèrent, l'application affiche **Les NIP ne correspondent pas. Veuillez réessayer.** et efface la seconde saisie.

Le NIP prend effet immédiatement. Dès lors, le geste des sept touches et le voyant d'état de l'imprimante le demandent tous les deux.

### Modifier le NIP

1. Ouvrez les paramètres d'administration (en saisissant le NIP actuel) et touchez **Modifier le NIP d'administration**.
2. Saisissez le **NIP actuel** et touchez **OK**.
3. Saisissez le **nouveau NIP** et touchez **Continuer**, puis confirmez-le.

### Mauvais NIP et verrouillage

Chaque saisie erronée affiche **NIP incorrect. Veuillez réessayer.** avec le nombre de tentatives restantes. Après **trois** mauvaises tentatives, le clavier se verrouille pendant **30 secondes** avec un compte à rebours et le message **Trop de tentatives échouées. Veuillez patienter.** Le compteur se réinitialise à la fin du verrouillage ou lorsqu'un NIP correct est saisi.

:::warning
Il n'existe pas d'option « NIP oublié ». Le NIP n'est enregistré que sur la tablette ; si personne ne s'en souvient, le seul moyen de revenir aux paramètres d'administration est d'effacer les données de l'application, ou de la désinstaller puis de la réinstaller, de [vous connecter](./logging-in.md) et de reconfigurer la borne. Notez le NIP à un endroit où votre équipe d'enregistrement pourra le retrouver.
:::

### Retirer le NIP

Le NIP ne peut pas être retiré seul. La [déconnexion](#logging-out) efface le NIP avec la sélection de l'église ; après une nouvelle connexion, la borne est déverrouillée jusqu'à ce que vous définissiez un nouveau NIP.

## Libre-service et postes avec personnel {#self-service-and-manned-stations}

Chaque borne démarre en mode **libre-service**, où les familles effectuent elles-mêmes tout l'enregistrement. Activer le **Mode poste avec personnel** ajoute des outils destinés à un poste où se tient un bénévole :

- Un bouton **Enregistrer la sortie** sur l'[écran de recherche](../check-in/looking-up-members.md), qui ouvre le [parcours de sortie](../check-in/checking-out.md) avec saisie du code de sécurité, numérisation et recherche par nom ou téléphone.
- Une **icône de crayon** sur la carte de chaque membre du foyer pour [modifier le profil de la personne](../check-in/household-review.md#editing-a-profile-manned-stations) -- nom, date de naissance, téléphone mobile, courriel et notes de l'étiquette.
- Les boutons **Parent de garde** et **Réimprimer les étiquettes** sur l'écran de sortie.

L'interrupteur ne s'applique qu'à cette tablette et il est conservé d'un redémarrage à l'autre. Touchez la ligne ou l'interrupteur pour le basculer ; le changement prend effet la prochaine fois que l'écran de recherche s'affiche.

:::tip
Une configuration courante consiste à avoir une ou deux bornes en libre-service dans le hall, plus un poste avec personnel au bureau d'enregistrement des enfants pour les sorties, les questions et les étiquettes perdues.
:::

## Démarrer sur le scanneur

Activez **Démarrer sur le scanneur** sur un poste où la plupart des familles [s'enregistrent d'abord sur leur téléphone](../../b1-church/checkin/self-checkin.md) et ont seulement besoin que leurs étiquettes soient imprimées. L'écran de recherche s'ouvre directement sur le scanneur de caméra et y reste après l'impression des étiquettes de chaque famille. Les détails figurent dans [Numériser un code d'enregistrement téléphonique](../check-in/scanning-codes.md#starting-on-the-scanner).

## Se déconnecter {#logging-out}

1. Ouvrez les paramètres d'administration et touchez **Déconnexion**.
2. Une confirmation du **Menu secret** demande **Voulez-vous vraiment vous déconnecter ?** Touchez **Déconnexion** pour confirmer, ou **Annuler** pour rester connecté.

La déconnexion supprime la connexion enregistrée, la sélection de l'église et le NIP de la borne, puis renvoie à l'[écran de connexion](./logging-in.md). Les réglages de l'imprimante, du **Mode poste avec personnel** et de **Démarrer sur le scanneur** restent sur la tablette ; après une nouvelle connexion, vous n'avez donc pas à reconfigurer l'imprimante.

:::warning
Ne vous déconnectez que lorsque vous devez changer de compte ou d'église. Une borne déconnectée a besoin du courriel du compte, du mot de passe et de tout code à deux facteurs avant de pouvoir enregistrer qui que ce soit.
:::

## Ce qui est conservé sur la tablette

| Élément | Où il est défini | Effacé par |
|---|---|---|
| Jeton de connexion (pas votre mot de passe) | [Connexion](./logging-in.md) | Déconnexion |
| Église sélectionnée et son logo | Sélection de l'église | Déconnexion |
| NIP de la borne et verrouillage | Paramètres d'administration | Déconnexion |
| Imprimante sélectionnée | [Paramètres de l'imprimante](./printer-setup.md) | Choix de **Aucune imprimante** |
| Mode poste avec personnel, Démarrer sur le scanneur | Paramètres d'administration | Désactivation de l'interrupteur |
| Modèles d'étiquettes en cache et thème de la borne | Téléchargés automatiquement | Actualisés à chaque chargement |

## Articles connexes

- [Se connecter](./logging-in.md) -- se connecter et sélectionner une église
- [Configuration de l'imprimante](./printer-setup.md) -- choisir et tester une imprimante d'étiquettes
- [Sortie et sécurité des enfants](../check-in/checking-out.md) -- les outils des postes avec personnel
- [Affichage de la borne, écran de veille et langue](./kiosk-display.md) -- les paramètres à l'échelle de l'église que cette borne respecte
