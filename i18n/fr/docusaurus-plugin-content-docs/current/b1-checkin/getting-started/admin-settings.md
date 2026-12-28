---
title: "Paramètres d'administration et NIP de la borne"
sidebar_label: "Paramètres d'administration"
description: "Ouvrez les paramètres d'administration cachés d'une borne B1 Checkin, protégez-les par un NIP, choisissez les modes Enregistrement libre-service, Enregistrement assisté ou Sortie, enregistrez un poste géré, lancez les diagnostics du poste et déconnectez la tablette."
---

# Paramètres d'administration et NIP de la borne

<div class="article-intro">

Chaque tablette B1 Church Checkin dispose d'un écran **Paramètres d'administration** caché, destiné au bénévole ou au membre du personnel qui en a la charge. Depuis cet écran, vous choisissez le mode de poste, modifiez le service ou l'imprimante, testez le poste, protégez la borne par un NIP, choisissez la caméra du scanneur, faites démarrer la tablette sur le scanneur de caméra, enregistrez-la comme poste géré ou vous déconnectez. Ces paramètres résident sur la tablette elle-même ; chaque borne peut donc être configurée différemment.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Connectez-vous](./logging-in.md) à la borne et sélectionnez votre église
- Connaissez le NIP de la borne -- il n'est pas possible de le réinitialiser depuis l'application

</div>

## Ouvrir les paramètres d'administration

Les paramètres d'administration sont volontairement cachés afin que les familles qui utilisent la borne ne puissent pas en modifier la configuration.

1. Touchez le **logo de l'église** dans l'en-tête **sept fois** de suite rapidement. Attendez plus de deux secondes et le compte recommence à zéro. Ce geste ne fonctionne qu'une fois une église sélectionnée.
2. Si un NIP de borne est défini, la fenêtre **Saisir le NIP d'administration** apparaît. Saisissez le NIP sur le pavé numérique et touchez **OK**.
3. L'écran **Paramètres d'administration** s'ouvre.

Touchez **Retour à la borne** en bas pour quitter. La borne efface toute famille en cours et revient à l'écran de démarrage de son mode de poste (l'écran de recherche, ou le clavier de codes de sortie sur un poste de sortie), ou à l'écran des services si aucun service n'est encore sélectionné.

:::tip
Une fois un service sélectionné, un petit indicateur d'état de l'imprimante se trouve à droite de l'en-tête. Toucher cet indicateur ouvre directement les [paramètres de l'imprimante](./printer-setup.md) ; la demande de NIP s'affiche d'abord si un NIP est défini. Voir [État de l'imprimante dans l'en-tête](./printer-setup.md#the-printer-status-dot).
:::

## Les options des paramètres d'administration {#the-admin-settings-options}

L'écran comporte deux parties : **Mode de poste** en haut et **Paramètres de l'appareil** en dessous.

| Option | Ce qu'elle fait |
|---|---|
| **Mode de poste** | Choisissez **Enregistrement libre-service**, **Enregistrement assisté** ou **Sortie**. Voir [Modes de poste](#self-service-and-manned-stations). |
| **Changer de service** | Revient à l'[écran des services](../check-in/selecting-service.md) pour choisir un autre service pour cette borne. |
| **Changer d'imprimante** | Ouvre les [paramètres de l'imprimante](./printer-setup.md) pour rechercher, sélectionner et tester une imprimante d'étiquettes. |
| **Diagnostics du poste** | Vérifie la connexion, le service, la caméra et l'imprimante. Voir [Diagnostics du poste](#station-diagnostics). |
| **Définir le NIP d'administration** / **Modifier le NIP d'administration** | Crée ou modifie le NIP qui protège les paramètres d'administration. Voir [Protéger la borne par un NIP](#protecting-the-kiosk-with-a-pin). |
| **Caméra du scanneur** | Affiche **Avant** ou **Arrière**. Touchez pour changer la caméra avec laquelle les scanneurs de codes s'ouvrent. La caméra avant est la valeur par défaut, pour une tablette tournée vers la famille. |
| **Démarrer sur le scanneur** | Interrupteur. Ouvre le scanneur de caméra au lieu du clavier, et y revient après chaque enregistrement. Non affiché en mode Sortie. Voir [Démarrer sur le scanneur](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Enregistrer le poste** | Fait de cette tablette un poste géré doté de sa propre connexion d'appareil. Affiché seulement tant que la tablette n'est pas enregistrée. Voir [Enregistrer un poste géré](#registering-a-managed-station). |
| **Server** | Affiche **Standard server**, ou l'adresse du serveur B1 propre à votre église. Ne la modifiez que si votre église exploite son propre serveur ; la modifier déconnecte la tablette. Voir [Utiliser votre propre serveur B1](./logging-in.md#using-your-own-b1-server). |
| **Déconnexion** | Déconnecte la tablette. Voir [Se déconnecter](#logging-out). |

La version de l'application est affichée en bas de l'écran. Gardez-la sous la main si vous contactez le support.

:::info
L'option **Diffusion d'urgence** a été retirée de la borne. Le personnel envoie désormais les diffusions d'urgence et les appels aux parents depuis [Enregistrement en direct](../../b1-admin/attendance/live-check-in.md) dans B1 Admin.
:::

## Protéger la borne par un NIP {#protecting-the-kiosk-with-a-pin}

Le kiosque demande un NIP dans le cadre de la configuration : juste après que vous avez [sélectionné votre église](./logging-in.md#selecting-your-church), et chaque fois que l'application démarre sur une tablette sans NIP, l'écran **Définir le NIP d'administration** vous demande de *créer un NIP de 4 à 6 chiffres pour protéger les paramètres d'administration* avant l'ouverture de l'écran des services.

### Définir un NIP

1. Sur l'écran **Définir le NIP d'administration** (ou dans les paramètres d'administration, **Définir le NIP d'administration**), saisissez **4 à 6 chiffres** sur le pavé numérique sous **Saisissez un NIP**. Les six cercles au-dessus du clavier se remplissent à mesure que vous tapez ; les deux derniers sont en pointillés parce qu'ils sont facultatifs. Touchez **Continuer**. Un NIP de moins de quatre chiffres affiche **Le NIP doit comporter au moins 4 chiffres**.
2. Sous **Confirmez votre NIP**, saisissez de nouveau les mêmes chiffres et touchez **Confirmer votre NIP**. Si les deux saisies diffèrent, l'application affiche **Les NIP ne correspondent pas. Veuillez réessayer.** et efface la seconde saisie.

Le NIP prend effet immédiatement. Dès lors, le geste des sept touches et l'indicateur d'état de l'imprimante le demandent tous les deux.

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

Le NIP ne peut pas être retiré seul. La [déconnexion](#logging-out) efface le NIP avec la sélection de l'église ; après une nouvelle connexion et le choix de l'église, la borne demande un nouveau NIP.

## Modes de poste {#self-service-and-manned-stations}

Dans **Mode de poste**, touchez l'un des trois modes. Le choix ne s'applique qu'à cette tablette et il est conservé d'un redémarrage à l'autre.

| Mode | Affiché sur la tablette comme | Ce que fait le poste |
|---|---|---|
| **Enregistrement libre-service** | *Les familles s'enregistrent elles-mêmes et impriment les étiquettes.* | Le mode par défaut. Les familles recherchent ou scannent, choisissent les salles et impriment leurs propres étiquettes. Il n'y a pas de sortie sur ce poste. |
| **Enregistrement assisté** | *Aider les familles, gérer les arrivées en attente et traiter les récupérations.* | Pour un bureau où se tient un bénévole. Ajoute les outils de sortie, la modification des profils et la liste d'attente (voir ci-dessous). |
| **Sortie** | *Vérifier les récupérations et revenir au clavier de codes.* | Un bureau de récupération seulement. Le poste s'ouvre sur le [clavier de codes de sortie](../check-in/checking-out.md) au lieu de l'écran de recherche et y revient après chaque récupération. Il ne peut pas enregistrer quelqu'un. |

**L'enregistrement assisté** ajoute ces outils :

- Un bouton **Enregistrer la sortie** sur l'[écran de recherche](../check-in/looking-up-members.md), qui ouvre le [parcours de sortie](../check-in/checking-out.md) avec saisie du code de sécurité, numérisation et recherche par nom ou téléphone.
- Une **icône de crayon** sur la carte de chaque membre du foyer pour [modifier le profil de la personne](../check-in/household-review.md#editing-a-profile-manned-stations) -- nom, date de naissance, téléphone mobile, courriel et notes de l'étiquette. Les postes enregistrés n'affichent pas le crayon.
- **Réimprimer les étiquettes** sur l'écran de sortie.
- La **liste d'arrivée**, une liste d'attente pour les familles qui arrivent pendant que le kiosque ne peut pas joindre le serveur. Voir [Tenir une liste d'attente pendant une panne](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Un poste **Sortie** dispose aussi des outils de sortie, de réimpression, de scannage et de recherche par nom. Comme il n'enregistre jamais personne, il ignore l'horaire d'enregistrement du service et reste ouvert même lorsque la fenêtre d'enregistrement de tous les créneaux est fermée.

:::tip
Une configuration courante consiste à avoir une ou deux bornes en enregistrement libre-service dans le hall, un poste d'enregistrement assisté au bureau des enfants pour les questions et les étiquettes perdues, et un poste de sortie près des portes des salles au moment des récupérations.
:::

Une fois une tablette [enregistrée](#registering-a-managed-station), son mode est géré depuis B1 Admin et les options de mode sur la tablette sont grisées. L'écran affiche **Géré dans B1Admin** et le nom du poste.

## Diagnostics du poste {#station-diagnostics}

Touchez **Diagnostics du poste** pour tester le poste avant d'ouvrir l'enregistrement. L'écran vérifie :

- **API Membership** et **API Attendance** -- **Connecté**, ou **Vérifiez la connexion ou les autorisations** si la tablette ne peut pas joindre le serveur ou si le compte n'a pas l'accès. Touchez **Relancer les vérifications** pour les répéter.
- **Service** -- les noms des créneaux du service sélectionné, ou **Sélectionnez un service**.
- **Caméra** -- touchez **Tester la caméra** pour ouvrir un aperçu avec la caméra du scanneur sélectionnée. Elle indique **Aperçu ouvert**, **Autorisation refusée** ou **Caméra indisponible**.
- **Imprimante d'étiquettes** -- le modèle d'imprimante sélectionné, ou **Aucune imprimante sélectionnée**. Touchez **Imprimer une étiquette de test** pour imprimer une courte étiquette de test, puis vérifiez l'étiquette elle-même : **Pilote confirmé · vérifiez l'étiquette** signifie que l'imprimante l'a acceptée. Dans un navigateur web, cette ligne affiche **Nécessite l'application native**.

## Enregistrer un poste géré {#registering-a-managed-station}

Par défaut, une borne reste connectée avec le compte du membre du personnel qui s'est connecté, et elle peut faire tout ce que les autorisations de ce compte permettent. Enregistrer la tablette remplace cette connexion par une connexion d'appareil qui lui est propre et qui ne peut effectuer que les tâches de borne autorisées par son mode de poste. Les postes enregistrés sont listés, renommés, changés de mode et révoqués dans l'onglet **Postes** d'[Enregistrement en direct](../../b1-admin/attendance/live-check-in.md#stations) dans B1 Admin.

Le compte connecté à la borne doit disposer de l'autorisation **Modifier les paramètres de l'église** pour enregistrer un poste.

1. Terminez les enregistrements en cours et videz la liste d'attente.
2. Dans **Mode de poste**, choisissez le mode que ce poste doit utiliser.
3. Touchez **Enregistrer le poste**.
4. Saisissez un **Nom du poste** (jusqu'à 60 caractères), comme « Sortie de la garderie », puis touchez **Enregistrer l'appareil**.

La borne remplace la connexion du personnel par celle du poste et revient à son écran de démarrage. Si l'enregistrement échoue, elle affiche **Échec de l'enregistrement. Vérifiez la connexion et l'autorisation Modifier les paramètres.**

Après l'enregistrement :

- L'application native conserve l'enregistrement d'un redémarrage à l'autre et se connecte automatiquement avec lui. Dans un navigateur web, l'enregistrement ne dure que jusqu'au rechargement de la page.
- Le poste vérifie auprès du serveur environ toutes les 15 secondes. Lorsque quelqu'un modifie son mode dans B1 Admin, le poste efface la famille à l'écran et passe à l'écran de démarrage du nouveau mode. Lorsque le poste est révoqué, il se déconnecte et revient à l'écran de connexion.
- Le poste peut encore rechercher des familles, les enregistrer, ajouter des invités et noter les récupérations selon son mode, mais il ne peut pas modifier les profils.
- Se reconnecter sur la tablette avec un compte du personnel supprime l'enregistrement du poste de la tablette. Révoquez l'ancien enregistrement dans B1 Admin pour qu'il ne reste pas listé.

:::warning
La déconnexion d'une tablette enregistrée ne révoque pas son enregistrement sur le serveur. Lorsque vous mettez une tablette au rebut ou la remplacez, révoquez-la dans l'onglet **Postes** d'Enregistrement en direct.
:::

## Démarrer sur le scanneur

Activez **Démarrer sur le scanneur** sur un poste où la plupart des familles [s'enregistrent d'abord sur leur téléphone](../../b1-church/checkin/self-checkin.md) et ont seulement besoin que leurs étiquettes soient imprimées. L'écran de recherche s'ouvre directement sur le scanneur de caméra et y reste après l'impression des étiquettes de chaque famille. Les détails figurent dans [Numériser un code d'enregistrement téléphonique](../check-in/scanning-codes.md#starting-on-the-scanner).

## Se déconnecter {#logging-out}

1. Ouvrez les paramètres d'administration et touchez **Déconnexion**.
2. Une fenêtre demande **Voulez-vous vraiment vous déconnecter ?** et avertit : *Se déconnecter efface vos listes d'attente sur ce poste pour tous les services. Terminez d'abord les enregistrements en attente.* Touchez **Déconnexion** pour confirmer, ou **Annuler** pour rester connecté.

La déconnexion supprime la connexion enregistrée (ou l'enregistrement du poste), la sélection de l'église, le NIP de la borne et toute liste d'attente, remet le mode de poste sur **Enregistrement libre-service**, puis renvoie à l'[écran de connexion](./logging-in.md). Les réglages de l'imprimante, de **Caméra du scanneur**, de **Démarrer sur le scanneur** et de **Server** restent sur la tablette ; après une nouvelle connexion, vous n'avez donc pas à reconfigurer l'imprimante.

:::warning
Ne vous déconnectez que lorsque vous devez changer de compte ou d'église. Une borne déconnectée a besoin du courriel du compte, du mot de passe et de tout code à deux facteurs avant de pouvoir enregistrer qui que ce soit.
:::

## Ce qui est conservé sur la tablette

| Élément | Où il est défini | Effacé par |
|---|---|---|
| Jeton de connexion (pas votre mot de passe), ou l'enregistrement du poste | [Connexion](./logging-in.md) ou **Enregistrer le poste** | Déconnexion |
| Église sélectionnée et son logo | Sélection de l'église | Déconnexion |
| NIP de la borne et verrouillage | Paramètres d'administration | Déconnexion |
| Mode de poste | Paramètres d'administration (ou B1 Admin pour un poste enregistré) | Déconnexion, qui le remet sur Enregistrement libre-service |
| Liste d'attente (quatre derniers chiffres du téléphone seulement, pendant deux heures au maximum) | Liste d'arrivée sur un poste d'enregistrement assisté | Suppression de chaque entrée, expiration ou déconnexion |
| Imprimante sélectionnée | [Paramètres de l'imprimante](./printer-setup.md) | Choix de **Aucune imprimante** |
| Caméra du scanneur, Démarrer sur le scanneur | Paramètres d'administration | Modification du réglage |
| Adresse du serveur, si votre église en exploite un | Écran de connexion ou Paramètres d'administration | **Use the standard server** |
| Modèles d'étiquettes en cache et thème de la borne | Téléchargés automatiquement | Actualisés à chaque chargement |

## Articles connexes

- [Se connecter](./logging-in.md) -- se connecter et sélectionner une église
- [Configuration de l'imprimante](./printer-setup.md) -- choisir et tester une imprimante d'étiquettes
- [Sortie et sécurité des enfants](../check-in/checking-out.md) -- les outils des postes d'enregistrement assisté et de sortie
- [Enregistrement en direct](../../b1-admin/attendance/live-check-in.md) -- superviser les salles et gérer les postes enregistrés dans B1 Admin
- [Affichage de la borne, écran de veille et langue](./kiosk-display.md) -- les paramètres à l'échelle de l'église que cette borne respecte
