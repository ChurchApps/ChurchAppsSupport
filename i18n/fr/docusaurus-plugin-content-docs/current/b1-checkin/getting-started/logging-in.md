---
title: "Se connecter à B1 Church Checkin"
sidebar_label: "Connexion"
description: "Connectez-vous à l'application de borne B1 Church Checkin avec votre compte ChurchApps, saisissez un code de vérification en deux étapes si nécessaire, choisissez votre église et comprenez la connexion automatique sur la tablette d'enregistrement."
---

# Connexion

<div class="article-intro">

Avant de pouvoir utiliser la borne pour l'enregistrement, vous devez vous connecter avec un compte ChurchApps ayant accès à votre église. Cette page explique la procédure de première connexion, les codes de vérification en deux étapes, la sélection de l'église, le comportement de la connexion automatique et le lien vers la politique de confidentialité.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez B1 Church Checkin sur votre tablette iPad ou Android (voir [Premiers pas](./index.md))
- Ayez à portée de main l'adresse courriel et le mot de passe de votre compte ChurchApps
- Le compte doit disposer de l'autorisation **Checkin** (ou **Edit Attendance**) pour votre église. Un administrateur l'ajoute dans B1 Admin, sous **Paramètres > Rôles** — voir [Comptes de borne d'enregistrement](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Première connexion

1. Ouvrez l'application B1 Church Checkin. Après l'écran de démarrage, la carte de connexion **Bon retour** avec le logo B1 Church Checkin s'affiche.
2. Saisissez votre **adresse courriel** dans le champ **Courriel**.
3. Saisissez votre **mot de passe** dans le champ **Mot de passe**. Touchez l'icône en forme d'œil pour afficher ou masquer ce que vous avez tapé.
4. Touchez **Connexion**.

L'application valide vos identifiants et vous connecte. Si un champ est vide ou si le courriel n'est pas valide, le champ affiche un message tel que **Veuillez saisir votre adresse courriel**. Si le courriel ou le mot de passe est incorrect, une bannière **Échec de la connexion.** apparaît et la carte tremble.

### Codes de vérification en deux étapes

Si le compte a activé la [connexion en deux étapes](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), la carte affiche **Saisissez le code à 6 chiffres de votre application d'authentification, ou l'un de vos codes de secours.** Tapez le code dans le champ **Code ou code de secours** et touchez de nouveau **Connexion**. Un mauvais code affiche **Ce code ne fonctionne pas. Veuillez réessayer.** ; touchez **Retour** pour revenir aux champs courriel et mot de passe.

Vous n'avez besoin du code que pour cette première connexion ; ensuite, le kiosque reste connecté.

:::info
Il s'agit du même courriel et du même mot de passe que ceux que vous utilisez pour B1 Admin ou tout autre produit ChurchApps. Vous n'avez pas besoin d'un compte distinct pour la borne d'enregistrement, même si de nombreuses églises créent un compte de kiosque dédié avec la seule autorisation **Checkin**.
:::

### Politique de confidentialité

Sous le bouton **Connexion**, la carte indique **En me connectant, je confirme avoir lu la politique de confidentialité**. Touchez **politique de confidentialité** pour ouvrir la politique de confidentialité de ChurchApps dans l'application ; touchez la flèche de retour pour revenir à l'écran de connexion. Le numéro de version de l'application apparaît sous la carte.

## Sélectionner votre église {#selecting-your-church}

Après une connexion réussie, l'écran **Sélectionner une église** répertorie les églises où votre compte a l'autorisation **Checkin** ou **Edit Attendance**. Les églises où vous n'avez que d'autres autorisations sont exclues. Chaque église s'affiche avec son nom et son logo (s'il a été configuré dans B1 Admin).

- Si votre compte est lié à **une seule église**, vous verrez tout de même l'écran de sélection. Touchez votre église pour continuer.
- Si votre compte est lié à **plusieurs églises**, touchez l'église que ce kiosque doit desservir. Lorsqu'il y a plus de huit églises, une zone **Rechercher** apparaît au-dessus de la liste pour filtrer par nom.
- Si **aucune église** ne convient, l'écran affiche **Aucun accès à l'enregistrement** -- *Votre compte a besoin de l'autorisation Checkin pour utiliser ce kiosque. Demandez à l'administrateur de votre église de l'ajouter à l'un de vos rôles.* Touchez **Déconnexion**, faites ajouter l'autorisation, puis reconnectez-vous.

Une fois l'église sélectionnée, l'application charge le logo et les paramètres d'apparence de cette église. Si cette tablette n'a pas encore de NIP de borne, l'écran **Définir le NIP d'administration** vous demande de créer un NIP de 4 à 6 chiffres (voir [Protéger la borne par un NIP](./admin-settings.md#protecting-the-kiosk-with-a-pin)). L'application ouvre ensuite l'[écran des services](../check-in/selecting-service.md). Le logo de votre église apparaît dans l'en-tête de tous les écrans suivants ; voir [Affichage du kiosque, écran de veille et langue](./kiosk-display.md).

Si le chargement de l'église échoue, le message **Impossible de charger les services.** apparaît ; vérifiez la connexion et touchez de nouveau l'église.

## Connexion automatique lors des visites suivantes

Après la première connexion réussie, l'application conserve sur la tablette un jeton de connexion sécurisé ainsi que l'église sélectionnée. Elle ne stocke pas votre mot de passe. Lors des lancements suivants, l'écran de démarrage affiche sa progression -- **Recherche de mises à jour...**, **Connexion...**, **Chargement des données de l'église...** -- puis :

- Vous reconnecte avec le jeton enregistré.
- Restaure l'église enregistrée et vous mène directement à l'**écran des services** (ou d'abord à **Définir le NIP d'administration** si la tablette n'a pas de NIP).
- Revient à l'écran de **sélection de l'église** si vous vous êtes déjà connecté sans jamais choisir d'église.
- Revient à l'**écran de connexion** si la connexion enregistrée n'est plus valide ou si la tablette n'a pas de connexion. Une fois la connexion rétablie, fermer et rouvrir l'application vous reconnecte généralement sans rien ressaisir.

Une tablette [enregistrée comme poste géré](./admin-settings.md#registering-a-managed-station) se connecte avec l'enregistrement de son poste au lieu d'un compte du personnel. Si le poste a été révoqué dans B1 Admin, l'application s'ouvre sur l'écran de connexion ; connectez-vous avec un compte du personnel et enregistrez de nouveau la tablette si elle doit continuer à fonctionner comme poste.

:::tip
Comme le kiosque se connecte automatiquement, vous n'avez besoin de saisir vos identifiants qu'une seule fois lors de la configuration initiale. Ensuite, il suffit d'allumer la tablette pour qu'elle soit prête à l'emploi.
:::

## Utiliser votre propre serveur B1 {#using-your-own-b1-server}

Ignorez cette section sauf si votre église [exploite son propre serveur B1](../../developer/deployment/docker.md). L'application se connecte aux serveurs ChurchApps standard, sauf si vous modifiez ce réglage.

1. Sur l'écran de connexion, touchez **Server** sous la carte de connexion. Sur une tablette déjà connectée, ouvrez [Paramètres d'administration](./admin-settings.md) et touchez **Server**.
2. Saisissez votre **Server address**, par exemple `https://church.example.org/api`. Il doit s'agir d'une adresse `https://` avec un certificat approuvé par la tablette. Vous pouvez omettre `https://` ; si vous ne saisissez que l'adresse de votre site, l'application l'essaie aussi avec `/api` à la fin.
3. Touchez **Connect**. L'application vérifie qu'un serveur B1 répond à cette adresse.
4. Si la tablette était connectée ou possède encore un NIP, une fenêtre **Change servers?** vous avertit que *This station will sign out and clear its PIN and waiting lists.* Touchez **Change server** pour continuer.
5. Connectez-vous avec un compte de votre propre serveur.

L'adresse utilisée est affichée à côté de **Server** sur l'écran de connexion. Pour revenir en arrière, ouvrez le même écran et touchez **Use the standard server**.

| Message | Que faire |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | L'adresse n'est pas valide ou commence par `http://`. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | Rien n'a répondu. Vérifiez l'adresse, le serveur et le Wi-Fi de la tablette. |
| **That address answered, but it isn't a B1 server.** | Un site a répondu, mais pas l'API B1. Incluez le chemin de l'API, généralement `/api`. |

:::info
- La [fiche d'inscription des visiteurs par code QR](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) n'est pas affichée sur une tablette qui utilise sa propre adresse de serveur, car l'application ne connaît pas l'adresse de votre site membre. Les bénévoles peuvent quand même [ajouter des visiteurs](../check-in/adding-guests.md) sur la borne.
- Si vous ne voyez pas **Server**, mettez à jour B1 Church Checkin depuis la boutique d'applications.
:::

## Paramètres d'administration

Les paramètres d'administration sont cachés derrière le logo de l'en-tête : touchez le **logo de l'église sept fois** de suite, rapidement, et saisissez le NIP du kiosque s'il est défini. Vous pouvez alors choisir le mode de poste (Enregistrement libre-service, Enregistrement assisté ou Sortie), changer le service ou l'imprimante, lancer les diagnostics du poste, modifier le NIP, choisir la caméra du scanneur, commencer par le scanneur, enregistrer la tablette comme poste géré, changer le serveur ou vous déconnecter. Consultez [Paramètres d'administration et NIP du kiosque](./admin-settings.md) pour toutes les options.

:::warning
La déconnexion efface la connexion enregistrée, la sélection de l'église et le NIP du kiosque. Vous devrez ressaisir votre courriel et votre mot de passe pour utiliser de nouveau le kiosque. Ne vous déconnectez que lorsque vous devez changer de compte ou reconfigurer le kiosque.
:::

## Prochaines étapes

Une fois connecté, [configurez une imprimante](./printer-setup.md), [définissez un NIP pour le kiosque](./admin-settings.md#protecting-the-kiosk-with-a-pin) ou passez directement au [parcours d'enregistrement](../check-in/index.md).

## Articles connexes

- [Paramètres d'administration et NIP du kiosque](./admin-settings.md)
- [Comptes de kiosque d'enregistrement](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Dépannage et fonctionnement hors ligne](./troubleshooting.md)
