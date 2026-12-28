---
title: "Vue d'ensemble de B1 Church Checkin"
description: "Configurez l'app B1 Church Checkin sur iPad ou tablette Android : auto-enregistrement des familles, affectation aux groupes, étiquettes et bons."
---

# Vue d'ensemble de B1 Church Checkin

<div class="article-intro">

B1 Church Checkin est une application de borne en libre-service pour iPad et tablettes Android. Elle permet aux membres de l'église de rechercher leur famille, d'attribuer les enfants à des groupes ou à des classes, et d'imprimer des étiquettes de nom et des fiches de remise aux parents -- le tout sans qu'un bénévole soit nécessaire au comptoir. Passez une tablette en mode **Enregistrement assisté** pour qu'elle gère aussi la sortie, la vérification de la remise et la réimpression des étiquettes, ou utilisez le mode **Sortie** pour un bureau de remise seulement. Les responsables supervisent les salles, appellent les parents et envoient des diffusions d'urgence depuis [Enregistrement en direct](../b1-admin/attendance/live-check-in.md) dans B1 Admin.

</div>

## Vidéo de présentation

<YouTube id="fNZsJi9F-jc" title="Visite guidée de B1 Check-In" next="Configurer les services et les présences dans B1" nextUrl="/docs/b1-admin/attendance/setup" />

## Fonctionnement

Placez une tablette iPad ou Android dans le hall ou le coin d'accueil de votre église. Les membres s'approchent, recherchent leur foyer par numéro de téléphone ou par nom de famille, passent en revue leur famille, choisissent le groupe que chaque personne doit fréquenter et appuient sur **Pointer**. L'application imprime automatiquement les étiquettes de nom et les fiches de remise, puis se réinitialise pour la famille suivante.

## Fonctionnalités principales

- **Recherche de membres en libre-service** -- Recherchez par numéro de téléphone ou par nom de famille pour trouver rapidement votre foyer ; les résultats apparaissent au fur et à mesure que vous tapez.
- **Pointage par numérisation du téléphone** -- Les familles qui se sont pointées sur leur téléphone présentent leur code QR, et la borne imprime leurs étiquettes. Un poste peut être configuré pour démarrer sur le scanner.
- **Annonce d'enregistrement** -- Montrez aux familles un message de l'église avant qu'elles choisissent qui pointer.
- **Vérification du foyer** -- Voyez d'un coup d'œil tous les membres de la famille, avec leurs photos, leurs notes d'allergies et leurs affectations de groupe actuelles.
- **Affectation aux groupes** -- Affectez chaque membre de la famille à la bonne classe ou au bon groupe pour l'horaire de service sélectionné, avec des indications d'âge et de niveau et des avertissements pour les salles fermées.
- **Pointage des visiteurs** -- Ajoutez un visiteur à votre foyer sur place, avec un prénom et un nom, et un courriel facultatif.
- **Inscription des visiteurs par code QR** -- Affichez un code QR que les visiteurs peuvent scanner pour [s'inscrire eux-mêmes](../b1-church/checkin/guest-registration.md) sur leur propre téléphone avant de pointer, ou laissez-les appuyer sur **S'inscrire ici** pour remplir le même formulaire sur la borne.
- **Impression d'étiquettes** -- Imprimez des étiquettes de nom pour les enfants et des fiches de remise aux parents, avec des codes de sécurité uniques, en utilisant la mise en page par défaut ou des étiquettes conçues dans B1 Admin.
- **Limites de sécurité des salles** -- La capacité, les ratios de bénévoles et les fenêtres de pointage définis dans B1 Admin sont appliqués au moment du pointage.
- **Jalons de présence** -- Des confettis célèbrent la 5e, la 10e, la 15e... semaine consécutive d'une personne.
- **Sortie et sécurité des enfants** -- les postes d'enregistrement assisté et de sortie vérifient le code de sécurité ou retrouvent une famille par son nom, affichent les personnes de confiance et celles non autorisées à récupérer un enfant, confirment chaque récupération et réimpriment les étiquettes. Les enregistrements inachevés se nettoient d'eux-mêmes après deux minutes sans contact.
- **Postes gérés** -- Enregistrez une tablette pour qu'elle fonctionne avec sa propre connexion d'appareil limitée au lieu d'un compte du personnel, et gérez son mode depuis B1 Admin. Voir [Enregistrer un poste géré](./getting-started/admin-settings.md#registering-a-managed-station).
- **Prise en charge des imprimantes réseau** -- Découvrez les imprimantes d'étiquettes Brother QL et Zebra sur votre Wi-Fi directement depuis l'application, ou saisissez-en une par adresse IP, puis lancez une impression test. D'autres imprimantes d'étiquettes réseau qui comprennent ZPL ou TSPL, ainsi que les imprimantes de reçus ESC/POS, fonctionnent aussi par adresse IP.
- **NIP de la borne** -- Protégez les paramètres d'administration cachés par un NIP de 4 à 6 chiffres.
- **Connexion automatique** -- Après la première connexion, l'application se souvient de votre connexion et va directement à l'écran des services lors des lancements suivants.
- **Prise en charge de plusieurs églises** -- Si votre compte est lié à plus d'une église, vous pouvez choisir celle où pointer.
- **Image de marque de l'église et écran de veille** -- L'application affiche le logo de votre église et les couleurs de l'application, une image de fond facultative, et un diaporama d'économiseur d'écran lorsque la borne est inactive.
- **Seize langues** -- La borne suit la langue des réglages de la tablette.

## Sections de la documentation

- **[Pour commencer](./getting-started/index.md)** -- Installer l'application, se connecter, configurer votre imprimante, les paramètres d'administration, les options d'affichage et le dépannage.
  - [Se connecter](./getting-started/logging-in.md)
  - [Configuration de l'imprimante](./getting-started/printer-setup.md)
  - [Paramètres d'administration et NIP de la borne](./getting-started/admin-settings.md)
  - [Affichage de la borne, écran d'attente et langue](./getting-started/kiosk-display.md)
  - [Dépannage et fonctionnement hors ligne](./getting-started/troubleshooting.md)
- **[Flux de pointage](./check-in/index.md)** -- Le flux complet de pointage, de la sélection d'un service à l'impression des étiquettes et au départ.
  - [Choisir un service](./check-in/selecting-service.md)
  - [Rechercher des membres](./check-in/looking-up-members.md)
  - [Scanner un code de pointage par téléphone](./check-in/scanning-codes.md)
  - [Vérifier votre foyer](./check-in/household-review.md)
  - [Affecter des groupes](./check-in/group-assignment.md)
  - [Ajouter des invités](./check-in/adding-guests.md)
  - [Terminer le pointage](./check-in/completing-checkin.md)
  - [Départ et sécurité des enfants](./check-in/checking-out.md)

:::tip
B1 Church Checkin fonctionne mieux sur une tablette de 10 pouces (iPad ou Android) montée en orientation paysage à un endroit où les familles peuvent facilement l'atteindre. Obtenez l'application sur l'[Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998), le [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) ou l'[Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/).
:::

:::info
Avant d'utiliser B1 Church Checkin, l'administrateur de votre église doit configurer les services, les horaires de service et les groupes dans B1 Admin. Consultez le [guide de configuration des présences](../b1-admin/attendance/setup.md) pour plus de détails. Le compte qui se connecte à la borne doit avoir l'autorisation de présences **Pointage** ; voir [Comptes des bornes de pointage](../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts).
:::

Pour obtenir de l'aide, écrivez à [support@churchapps.org](mailto:support@churchapps.org).
