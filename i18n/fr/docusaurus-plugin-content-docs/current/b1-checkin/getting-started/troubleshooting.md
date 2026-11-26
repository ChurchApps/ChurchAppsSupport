---
title: "Dépannage et comportement hors connexion"
sidebar_label: "Dépannage"
description: "Résolvez les problèmes courants de la borne B1 Checkin : aucun service, recherches échouées, étiquettes non imprimées, accès à la caméra, NIP oubliés, et ce que la borne peut ou ne peut pas faire sans Internet."
---

# Dépannage et comportement hors connexion

<div class="article-intro">

La plupart des problèmes de borne se ramènent à l'un de ces trois cas : la tablette a perdu sa connexion Internet, l'imprimante est injoignable, ou quelque chose n'est pas encore configuré dans B1 Admin. Cette page répertorie les messages affichés par la borne, ce que signifie chacun d'eux et ce qu'il convient de faire.

</div>

## La borne a besoin d'une connexion Internet

B1 Church Checkin communique avec les serveurs ChurchApps pour chaque étape : chargement des services, recherche des familles, enregistrement des arrivées et envoi de textos aux parents. Elle ne met **pas** les enregistrements en file d'attente hors connexion. Si le Wi-Fi tombe pendant un service, les familles ne peuvent pas s'enregistrer tant qu'il n'est pas rétabli, et rien de ce qu'elles ont touché pendant la coupure n'est enregistré.

Ce que la borne conserve sur la tablette pour se rétablir sans problème :

- Le **jeton de connexion**, l'église sélectionnée, l'imprimante, le NIP et les paramètres de poste, afin qu'elle redémarre sans rien demander.
- Le **logo**, les **couleurs** et les paramètres d'**écran de veille** de l'église, afin qu'elle reste correctement présentée pendant la reconnexion.
- Les **modèles d'étiquettes** téléchargés le plus récemment, afin que les étiquettes s'impriment toujours avec votre conception si le téléchargement du modèle échoue lors d'un chargement donné.

Si la tablette démarre sans connexion, l'écran d'accueil ne peut pas se connecter et revient à l'écran de connexion. Rétablissez la connexion et rouvrez l'application plutôt que de ressaisir le mot de passe ; la connexion enregistrée est toujours sur la tablette.

## Messages au démarrage

L'écran d'accueil indique ce qu'il fait : **Initialisation...**, **Recherche de mises à jour...**, **Téléchargement de la mise à jour...**, **Connexion...** et **Chargement des données de l'église...**.

- L'application vérifie à chaque démarrage s'il existe une mise à jour à distance et l'installe avant de continuer. Si la vérification échoue (par exemple, faute de connexion), elle poursuit avec la version déjà installée.
- Si la connexion enregistrée n'est plus valide, la borne revient à l'[écran de connexion](./logging-in.md).

## Messages affichés sur la borne et que faire

| Message | Où | Cause et solution |
|---|---|---|
| **Aucun accès à l'enregistrement** | Sélection de l'église | Le compte n'a aucune église où il détient l'autorisation **Enregistrement** ou **Modifier les présences**. Demandez à un administrateur de l'ajouter sous **Paramètres > Rôles** -- voir [Comptes des bornes d'enregistrement](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Touchez **Déconnexion** et reconnectez-vous une fois l'autorisation ajoutée. |
| **Impossible de charger les services.** | Écran des services | La tablette n'a pas pu joindre le serveur. Vérifiez le Wi-Fi et touchez **Réessayer**. |
| **Aucun service configuré pour l'instant** | Écran des services | Aucun service n'existe dans B1 Admin. Voir le [guide de configuration des présences](../../b1-admin/attendance/setup.md). |
| **L'enregistrement pour ce service ouvre ...** / **L'enregistrement n'est pas ouvert pour ce service pour le moment.** | Écran des services | Chaque horaire de service a un [calendrier d'enregistrement](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) et toutes les plages sont fermées. Attendez, choisissez un autre service, ou demandez à un administrateur d'élargir la plage. Vérifiez que l'heure et le fuseau horaire de la tablette sont corrects. |
| **Impossible de terminer la recherche. Veuillez réessayer.** | Recherche | La requête de recherche a échoué. Vérifiez la connexion et touchez **Réessayer**. |
| **Aucune correspondance trouvée** | Recherche | Aucune personne ne correspond aux chiffres ou aux lettres saisis. Essayez l'autre mode de recherche, ou ajoutez la famille dans B1 Admin. Les visiteurs qui viennent pour la première fois peuvent utiliser [S'inscrire comme invité](../check-in/looking-up-members.md#registering-as-a-guest) si cette option est activée. |
| **Aucun membre du foyer trouvé** | Foyer | Le foyer de la personne s'est chargé vide. Vérifiez le foyer de la personne dans B1 Admin. |
| **Aucun groupe disponible pour cette heure** | Sélection du groupe | Aucun groupe n'est lié à cet horaire de service. Voir la [configuration des présences](../../b1-admin/attendance/setup.md). |
| **Impossible d'enregistrer pour le moment** | Enregistrement terminé | Une salle est pleine, fermée, à court de bénévoles, ou sa plage est terminée. Touchez **Changer de salles** et choisissez-en une autre. Voir [Salles pleines et ratios de bénévoles](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Quelque chose n'a pas abouti -- veuillez consulter un bénévole.** | Enregistrement terminé | L'enregistrement ou l'impression des étiquettes a échoué, généralement parce que la connexion a été interrompue. La borne revient à l'écran de recherche ; recherchez de nouveau la famille et enregistrez-la une fois de plus. Toute personne effectivement enregistrée apparaît avec **Déjà enregistré**. |
| **Impossible d'ajouter l'invité. Veuillez réessayer.** | Ajouter un invité | La fiche de la personne n'a pas pu être enregistrée. Vérifiez la connexion et touchez de nouveau **Ajouter un invité**. |
| **Aucune arrivée active ne correspond à ce code.** | Numérisation / Sortie | Le code n'a pas été trouvé parmi les enregistrements actifs d'aujourd'hui. Voir [Numériser un code d'enregistrement téléphonique](../check-in/scanning-codes.md). |
| **Aucun fournisseur de SMS configuré** | Appel du parent / Diffusion d'urgence | Aucun fournisseur de messages texte n'est connecté pour l'église. Voir [Appel d'un parent et diffusion d'urgence](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast). |

## Les étiquettes ne s'impriment pas {#labels-are-not-printing}

1. Regardez le **voyant d'état de l'imprimante** à droite de l'en-tête. Vert signifie que l'imprimante a signalé qu'elle est prête, rouge qu'elle a signalé une erreur, et orange qu'elle n'a pas encore répondu. Aucun voyant du tout signifie qu'**Aucune imprimante** est sélectionnée sur cette tablette.
2. Ouvrez les [paramètres de l'imprimante](./printer-setup.md) (touchez le voyant, ou **Changer d'imprimante** dans les [Paramètres d'administration](./admin-settings.md)) et touchez **Impression de test**. Une étiquette de test doit s'imprimer en quelques secondes.
3. Si le test échoue :
   - Vérifiez que l'imprimante est sous tension et sur le **même réseau Wi-Fi** que la tablette. La borne imprime par le réseau, et non par USB ou Bluetooth.
   - Touchez **Rechercher à nouveau**. Si l'imprimante n'est pas trouvée, [saisissez-la par son adresse IP](./printer-setup.md#entering-a-printer-by-ip-address). Les imprimantes qui reçoivent une nouvelle adresse du routeur à chaque mise sous tension cesseront d'imprimer jusqu'à ce que vous les sélectionniez à nouveau ; donnez donc à l'imprimante une adresse réservée.
   - Les imprimantes Brother QL n'impriment que lorsque le rouleau chargé correspond au format d'étiquette, **DK-1201 (1,1" x 3,5")**. Un mauvais rouleau échoue silencieusement.
   - Après avoir modifié la sélection, touchez **Enregistrer et redémarrer**.
4. Développez **Diagnostic** au bas des paramètres de l'imprimante pour voir le journal de l'imprimante. Il enregistre chaque tâche d'impression, le nombre d'étiquettes produites et toute erreur renvoyée par le pilote de l'imprimante. Touchez **Partager** pour envoyer le journal à votre contact de support, ou **Effacer** pour repartir de zéro.

Si l'enregistrement est terminé mais qu'aucune étiquette n'est sortie et que la famille est déjà partie, un [poste avec personnel](../check-in/checking-out.md#reprinting-labels) peut réimprimer ses étiquettes depuis l'écran de sortie à l'aide du code de sécurité.

Si un enregistrement n'a produit **aucune étiquette** alors que l'imprimante fonctionne, les groupes choisis n'ont probablement pas **Imprimer l'étiquette de nom** ou **Récupération par les parents** activé. Une numérisation d'enregistrement téléphonique affiche alors **Vous êtes enregistré ! Aucune étiquette nécessaire.** Voir [Impression des étiquettes](../check-in/completing-checkin.md#label-printing).

## Problèmes de caméra

Le scanneur a besoin d'un accès à la caméra. La première fois qu'il s'ouvre, la tablette demande l'autorisation ; touchez **Autoriser**. Si la borne affiche **L'accès à la caméra est nécessaire pour numériser les codes d'enregistrement.**, touchez **Autoriser la caméra**. Si ce bouton est absent, l'autorisation a été refusée de façon permanente : ouvrez les paramètres système de la tablette, trouvez l'application B1 Checkin et autorisez-y la caméra.

Si la caméra est orientée dans le mauvais sens, touchez le bouton de **retournement** dans le coin de la vue de la caméra. Le scanneur de recherche démarre sur la caméra **avant** (pour une tablette tournée vers la famille) ; le scanneur de sortie démarre sur la caméra **arrière**.

## NIP de borne oublié

Il n'existe pas de réinitialisation du NIP dans l'application. Effacez les données de l'application, ou désinstallez-la puis réinstallez-la, puis [connectez-vous](./logging-in.md) et configurez-la à nouveau. Voir [Protéger la borne par un NIP](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## La borne affiche le mauvais service, la mauvaise église ou la mauvaise identité visuelle

- **Mauvais service** -- ouvrez les [Paramètres d'administration](./admin-settings.md) et touchez **Changer de service**.
- **Mauvaise église** -- touchez **Déconnexion** dans les Paramètres d'administration, connectez-vous, et choisissez la bonne église.
- **Ancien logo ou anciennes couleurs** -- touchez **Changer de service** ou redémarrez l'application pour que la borne recharge le thème. Voir [Quand les modifications d'apparence prennent effet](./kiosk-display.md#when-appearance-changes-take-effect).

## Obtenir de l'aide

Écrivez à [support@churchapps.org](mailto:support@churchapps.org) en indiquant le **numéro de version** de l'application (affiché en bas de l'écran de connexion et de l'écran des Paramètres d'administration), le modèle de la tablette, le modèle de l'imprimante, et une copie du journal **Diagnostic** si le problème concerne l'impression.

## Articles connexes

- [Configuration de l'imprimante](./printer-setup.md)
- [Paramètres d'administration et NIP de la borne](./admin-settings.md)
- [Terminer l'enregistrement](../check-in/completing-checkin.md)
- [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md)
