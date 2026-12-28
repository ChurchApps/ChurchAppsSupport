---
title: "Premiers pas avec B1 Checkin"
sidebar_label: "Premiers pas"
description: "Installez l'app de borne B1 Checkin sur une tablette iPad ou Android : installation, connexion, choix de votre église, imprimante d'étiquettes et verrouillage des paramètres d'administration."
---

# Premiers pas avec B1 Church Checkin

<div class="article-intro">

La mise en place de B1 Church Checkin ne prend que quelques minutes. Cette section vous guide à travers l'installation de l'application sur une tablette iPad ou Android, la connexion avec votre compte ChurchApps, la configuration facultative d'une imprimante d'étiquettes réseau et la protection des paramètres d'administration du kiosque par un NIP.

</div>

## Ce dont vous avez besoin

- **Une tablette iPad ou Android** -- Une tablette de 10 pouces est idéale pour l'expérience kiosque. L'application fonctionne en orientation portrait.
- **Un compte ChurchApps avec accès à l'enregistrement** -- L'adresse courriel et le mot de passe que vous utilisez pour B1 Admin ou d'autres produits ChurchApps, avec l'autorisation **Enregistrement** dans votre église (voir [Comptes de kiosque d'enregistrement](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)).
- **Wi-Fi** -- Le kiosque a besoin d'une connexion Internet pour chaque enregistrement ; voir [Dépannage et fonctionnement hors ligne](./troubleshooting.md).
- **Une imprimante d'étiquettes réseau** (facultatif) -- Une imprimante Brother QL, Zebra ou une autre [imprimante d'étiquettes prise en charge](./printer-setup.md#supported-printers-and-labels) sur le même réseau Wi-Fi, pour imprimer les étiquettes nominatives et les coupons de récupération parentale. L'application peut analyser votre réseau local pour trouver les modèles Brother QL et Zebra.

## Installation

1. Ouvrez la boutique d'applications de votre tablette : l'[App Store d'Apple](https://apps.apple.com/us/app/b1-church-check-in/id6775081998) sur iPad, le [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) sur Android, ou l'[Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/) sur une tablette Fire.
2. Recherchez **B1 Church Check-In**.
3. Appuyez sur **Installer** (ou **Obtenir**) et attendez la fin du téléchargement.
4. Ouvrez l'application. Vous verrez un écran de démarrage pendant l'initialisation et la vérification des mises à jour.

## Configuration initiale

Lorsque vous lancez l'application pour la première fois, vous passerez par ces étapes :

1. **[Connexion](./logging-in.md)** -- Saisissez votre adresse courriel et votre mot de passe (et un code de vérification en deux étapes si le compte en utilise un).
2. **[Sélection de votre église](./logging-in.md#selecting-your-church)** -- Choisissez l'église que ce kiosque doit desservir.
3. **[Définir un NIP pour le kiosque](./admin-settings.md#protecting-the-kiosk-with-a-pin)** -- L'application demande un NIP de 4 à 6 chiffres qui verrouille les paramètres d'administration pour que les familles ne puissent pas modifier la configuration du kiosque.
4. **[Configuration d'une imprimante](./printer-setup.md)** -- Ouvrez les paramètres d'administration cachés, choisissez une imprimante réseau et faites une impression test. Ignorez cette étape si vous n'avez pas besoin d'étiquettes.
5. **Choisir le mode de poste** -- Laissez le kiosque sur **Enregistrement libre-service**, ou passez à l'[enregistrement assisté ou à la sortie](./admin-settings.md#self-service-and-manned-stations) pour un bureau tenu par des bénévoles. Vous pouvez aussi l'[enregistrer comme poste géré](./admin-settings.md#registering-a-managed-station) pour qu'il ne fonctionne plus avec un compte du personnel.
6. **[Lancer les diagnostics du poste](./admin-settings.md#station-diagnostics)** -- Vérifiez la connexion, la caméra et l'imprimante avant le premier service.

Après la première connexion, l'application enregistre votre connexion et la sélection de votre église. Lors des prochains lancements, elle accédera directement à l'écran des cultes.

:::info
L'application vérifie les mises à jour automatiques à chaque démarrage. Si une mise à jour est disponible, elle est téléchargée et appliquée automatiquement avant que vous n'atteigniez l'écran de connexion ou des cultes.
:::

:::tip
Assurez-vous que l'administrateur de votre église a configuré les cultes, les horaires de culte et les groupes dans B1 Admin avant de mettre en place le kiosque. Consultez le [guide de configuration de la présence](../../b1-admin/attendance/setup.md) pour plus de détails.
:::

## Dans cette section

- [Connexion](./logging-in.md) -- Connexion, codes de vérification en deux étapes, sélection de l'église, connexion automatique et politique de confidentialité.
- [Configuration de l'imprimante](./printer-setup.md) -- Comment découvrir, sélectionner et tester votre imprimante d'étiquettes, et lire le journal de diagnostic de l'imprimante.
- [Paramètres d'administration et NIP du kiosque](./admin-settings.md) -- Le menu d'administration caché, le NIP du kiosque, les modes de poste, les postes gérés, les diagnostics et la déconnexion.
- [Affichage du kiosque, écran de veille et langue](./kiosk-display.md) -- Les paramètres de marque, d'économiseur d'écran et de langue que le kiosque respecte.
- [Dépannage et fonctionnement hors ligne](./troubleshooting.md) -- Ce que signifie chaque message et ce que fait le kiosque sans connexion.

## Prochaines étapes

Une fois votre kiosque configuré, découvrez le parcours complet dans le [processus d'enregistrement](../check-in/index.md).
