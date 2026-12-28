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

B1 Church Checkin communique avec les serveurs ChurchApps pour chaque étape : chargement des services, recherche des familles, enregistrement des arrivées et enregistrement des récupérations. Elle ne met **pas** les enregistrements en file d'attente hors connexion. Si le Wi-Fi tombe pendant un service, les familles ne peuvent pas s'enregistrer tant qu'il n'est pas rétabli, et rien de ce qu'elles ont touché pendant la coupure n'est enregistré. Un poste d'enregistrement assisté peut tenir une [liste d'attente](#keeping-a-waiting-list-during-an-outage) pour que le personnel sache qui enregistrer dès le retour de la connexion.

La borne n'affiche **Tout est prêt !** et n'imprime les étiquettes qu'après confirmation du serveur, de sorte qu'une famille ne repart jamais avec des étiquettes pour un enregistrement non sauvegardé.

Ce que la borne conserve sur la tablette pour se rétablir sans problème :

- Le **jeton de connexion**, l'église sélectionnée, l'imprimante, le NIP et les paramètres de poste, afin qu'elle redémarre sans rien demander.
- Le **logo**, les **couleurs** et les paramètres d'**écran de veille** de l'église, afin qu'elle reste correctement présentée pendant la reconnexion.
- Les **modèles d'étiquettes** téléchargés le plus récemment, afin que les étiquettes s'impriment toujours avec votre conception si le téléchargement du modèle échoue lors d'un chargement donné.

Si la tablette démarre sans connexion, l'écran d'accueil ne peut pas se connecter et revient à l'écran de connexion. Rétablissez la connexion et rouvrez l'application plutôt que de ressaisir le mot de passe ; la connexion enregistrée est toujours sur la tablette.

### Tenir une liste d'attente pendant une panne {#keeping-a-waiting-list-during-an-outage}

Sur un poste d'[enregistrement assisté](./admin-settings.md#self-service-and-manned-stations), l'écran de recherche comporte un bouton **Liste d'arrivée** qui indique aussi si la borne peut joindre le serveur. Lorsque la borne ne peut pas joindre le serveur, le bouton affiche **Hors ligne** ; une fois que le serveur répond à nouveau, il affiche **Connecté**. Lorsque des familles attendent, il affiche le nombre, par exemple **Hors ligne · 3 en attente**.

1. Gardez la tablette connectée ouverte, et gardez les enfants avec leurs responsables.
2. Touchez **Liste d'arrivée**. La fenêtre **En attente d'enregistrement** s'ouvre.
3. Saisissez les **quatre derniers chiffres du téléphone** de chaque famille qui arrive et touchez **Ajouter à la liste d'attente**. La liste affiche l'heure de chaque entrée et l'heure à laquelle elle expire.
4. Lorsque la borne affiche **Connecté**, touchez **Rechercher** sur une entrée. La borne lance une recherche par téléphone avec ces chiffres. Vérifiez que vous avez la bonne famille et si quelqu'un est déjà enregistré, puis enregistrez-les comme d'habitude.
5. Touchez **Retirer** sur l'entrée une fois la famille enregistrée.

La liste d'attente n'est qu'un rappel. Elle n'enregistre personne, n'imprime ni étiquettes ni codes de récupération, et ne permet pas la sortie. Elle ne conserve que les quatre derniers chiffres du téléphone, sur cette tablette, pendant deux heures au maximum, et contient jusqu'à 50 entrées. Plusieurs familles peuvent partager les mêmes quatre derniers chiffres ; confirmez donc toujours le foyer. Si la liste ne peut pas être enregistrée, la fenêtre affiche **Impossible de mettre la liste à jour. Vérifiez le stockage de l'appareil ou utilisez une liste papier.**

Si le poste redémarre, reconnectez-vous, connectez-vous sur la même tablette avec le même compte du personnel et choisissez l'église. Sur l'écran des services, un service comportant des entrées affiche **Reprendre la liste d'attente** avec le nombre ; choisissez-le et ouvrez de nouveau la **Liste d'arrivée**. La déconnexion efface la liste d'attente de tous les services ; terminez-la donc d'abord. Passer le poste en Enregistrement libre-service masque la liste.

## Messages au démarrage

L'écran d'accueil indique ce qu'il fait : **Initialisation...**, **Recherche de mises à jour...**, **Téléchargement de la mise à jour...**, **Connexion...** et **Chargement des données de l'église...**.

- L'application vérifie à chaque démarrage s'il existe une mise à jour à distance et l'installe avant de continuer. Si la vérification échoue (par exemple, faute de connexion), elle poursuit avec la version déjà installée.
- Si la tablette démarre avant que le Wi-Fi soit prêt, elle affiche **Connexion impossible. Nouvelle tentative...** et réessaie toutes les 5 secondes. Elle conserve sa connexion et sa configuration de poste ; vous n'avez donc rien d'autre à faire qu'attendre.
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
| **Enregistrement non confirmé** | Enregistrement terminé | La borne n'a pas pu confirmer l'enregistrement auprès du serveur, généralement parce que la connexion a été interrompue. Aucune étiquette n'est imprimée. Gardez les enfants avec la famille, touchez **Retour à la recherche**, recherchez de nouveau la famille et vérifiez si quelqu'un affiche déjà **Déjà enregistré** avant de l'enregistrer une nouvelle fois. Voir [En cas de problème](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Étiquettes à vérifier** | Après l'enregistrement, la réimpression ou l'impression de test | L'enregistrement a été sauvegardé, mais les étiquettes n'ont pas pu être envoyées à l'imprimante. Vérifiez l'imprimante, puis touchez **Réessayer l'impression** (cela renvoie tout le lot, de sorte que certaines étiquettes peuvent s'imprimer deux fois) ou **Continuer sans imprimer**. Dans un navigateur web, le message indique que l'impression nécessite un poste natif. |
| **Impossible d'ajouter l'invité. Veuillez réessayer.** | Ajouter un invité | La fiche de la personne n'a pas pu être enregistrée. Vérifiez la connexion et touchez de nouveau **Ajouter un invité**. |
| **Aucune arrivée active ne correspond à ce code.** | Numérisation / Sortie | Le code n'a pas été trouvé parmi les enregistrements actifs d'aujourd'hui. Voir [Numériser un code d'enregistrement téléphonique](../check-in/scanning-codes.md). |
| **Échec de l'enregistrement. Vérifiez la connexion et l'autorisation Modifier les paramètres.** | Enregistrer le poste | La borne n'a pas pu s'enregistrer comme poste géré. Le compte connecté doit disposer de l'autorisation **Modifier les paramètres de l'église**. Voir [Enregistrer un poste géré](./admin-settings.md#registering-a-managed-station). |

## Les étiquettes ne s'impriment pas {#labels-are-not-printing}

1. Regardez l'**état de l'imprimante** à droite de l'en-tête, par exemple **Dernière impression OK**, **Non détectée** ou **Erreur d'impression**. **Aucune imprimante** signifie qu'**Aucune imprimante** est sélectionnée sur cette tablette. Voir [État de l'imprimante dans l'en-tête](./printer-setup.md#the-printer-status-dot).
2. Ouvrez les [paramètres de l'imprimante](./printer-setup.md) (touchez l'état de l'imprimante, ou **Changer d'imprimante** dans les [paramètres d'administration](./admin-settings.md)) et touchez **Impression de test**, ou utilisez **Imprimer une étiquette de test** dans les [diagnostics du poste](./admin-settings.md#station-diagnostics). Une étiquette de test doit s'imprimer en quelques secondes.
3. Si le test échoue :
   - Vérifiez que l'imprimante est sous tension et sur le **même réseau Wi-Fi** que la tablette. La borne imprime par le réseau, et non par USB ou Bluetooth.
   - Touchez **Rechercher à nouveau**. Si l'imprimante n'est pas trouvée, [saisissez-la par son adresse IP](./printer-setup.md#entering-a-printer-by-ip-address). Les imprimantes qui reçoivent une nouvelle adresse du routeur à chaque mise sous tension cesseront d'imprimer jusqu'à ce que vous les sélectionniez à nouveau ; donnez donc à l'imprimante une adresse réservée.
   - Les imprimantes Brother QL n'impriment que lorsque le rouleau chargé correspond au format d'étiquette, **DK-1201 (1,1" x 3,5")**. Un mauvais rouleau échoue silencieusement.
   - Si une imprimante ZPL, TSPL ou ESC/POS imprime des lignes de code, rien, ou une étiquette de la mauvaise taille, choisissez un autre langage ou une autre résolution. Voir [Saisir une imprimante par adresse IP](./printer-setup.md#entering-a-printer-by-ip-address).
   - Après avoir modifié la sélection, touchez **Enregistrer et redémarrer**.
4. Développez **Diagnostic** au bas des paramètres de l'imprimante pour voir le journal de l'imprimante. Il enregistre chaque tâche d'impression, le nombre d'étiquettes produites et toute erreur renvoyée par le pilote de l'imprimante. Touchez **Partager** pour envoyer le journal à votre contact de support, ou **Effacer** pour repartir de zéro.

Si l'enregistrement est terminé mais qu'aucune étiquette n'est sortie et que la famille est déjà partie, un [poste d'enregistrement assisté ou de sortie](../check-in/checking-out.md#reprinting-labels) peut réimprimer ses étiquettes depuis l'écran de sortie à l'aide du code de sécurité.

Si un enregistrement n'a produit **aucune étiquette** alors que l'imprimante fonctionne, les groupes choisis n'ont probablement pas **Imprimer l'étiquette de nom** ou **Récupération par les parents** activé. Une numérisation d'enregistrement téléphonique affiche alors **Vous êtes enregistré ! Aucune étiquette nécessaire.** Voir [Impression des étiquettes](../check-in/completing-checkin.md#label-printing).

## Problèmes de caméra

Le scanneur a besoin d'un accès à la caméra. La première fois qu'il s'ouvre, la tablette demande l'autorisation ; touchez **Autoriser**. Si la borne affiche **L'accès à la caméra est nécessaire pour numériser les codes d'enregistrement.**, touchez **Autoriser la caméra**. Si ce bouton est absent, l'autorisation a été refusée de façon permanente : ouvrez les paramètres système de la tablette, trouvez l'application B1 Checkin et autorisez-y la caméra.

Si la caméra est orientée dans le mauvais sens, touchez le bouton de **retournement** dans le coin de la vue de la caméra. Le scanneur de recherche et le scanneur de sortie démarrent tous deux sur la caméra choisie sous **Caméra du scanneur** dans les [paramètres d'administration](./admin-settings.md#the-admin-settings-options) -- **Avant** par défaut, pour une tablette tournée vers la famille. Pour vérifier la caméra avant un service, utilisez **Tester la caméra** dans les [diagnostics du poste](./admin-settings.md#station-diagnostics).

## NIP de borne oublié

Il n'existe pas de réinitialisation du NIP dans l'application. Effacez les données de l'application, ou désinstallez-la puis réinstallez-la, puis [connectez-vous](./logging-in.md) et configurez-la à nouveau. Voir [Protéger la borne par un NIP](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Un poste enregistré s'est déconnecté de lui-même {#a-registered-station-signed-itself-out}

Un [poste géré](./admin-settings.md#registering-a-managed-station) revient à l'écran de connexion lorsque son enregistrement a été révoqué dans B1 Admin, sous **Enregistrement en direct > Postes**. Connectez-vous avec un compte du personnel et enregistrez de nouveau la tablette si elle doit continuer à fonctionner. Si son mode a changé tout seul, quelqu'un l'a modifié dans l'onglet **Postes** ; le poste bascule dans les 15 secondes environ.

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
