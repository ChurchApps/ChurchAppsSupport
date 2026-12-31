---
title: "Configuration de l'imprimante"
description: "Configurez une imprimante d'étiquettes réseau Brother QL, Zebra ou une autre pour les bornes B1 Checkin : trouvez-la sur votre Wi-Fi ou saisissez son adresse IP, lancez une impression test, lisez le journal de diagnostic et enregistrez la sélection."
---

# Configuration de l'imprimante

<div class="article-intro">

B1 Church Checkin peut imprimer des étiquettes nominatives et des bordereaux de retrait des parents sur une imprimante d'étiquettes réseau. La configuration de l'imprimante est facultative -- vous pouvez utiliser l'application sans imprimante pour le suivi de la présence uniquement.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Connectez-vous](./logging-in.md) à l'application B1 Church Checkin et sélectionnez votre église
- Connectez une imprimante d'étiquettes réseau compatible au même réseau Wi-Fi que la tablette

</div>

## Modèles d'imprimantes et étiquettes prises en charge {#supported-printers-and-labels}

Le kiosque imprime sur le réseau local (Wi-Fi) vers ces imprimantes :

- Les imprimantes d'étiquettes **Brother QL** avec prise en charge réseau, comme les QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W et QL-580N.
- Les imprimantes d'étiquettes **Zebra** avec prise en charge réseau.
- **Autres imprimantes d'étiquettes réseau** qui comprennent le langage ZPL ou TSPL, à 203 ou 300 dpi. La plupart des autres marques utilisent l'un des deux.
- **Imprimantes de reçus réseau** qui comprennent ESC/POS et utilisent des rouleaux de 80 mm. Chaque étiquette s'imprime en bande sur le rouleau.

L'analyse trouve les imprimantes Brother QL et Zebra. Ajoutez toute autre imprimante en [saisissant son adresse IP](#entering-a-printer-by-ip-address). Le manuel de votre imprimante indique le langage qu'elle comprend et sa résolution (dpi).

Les imprimantes qui ne fonctionnent qu'en USB ou qu'en Bluetooth ne sont pas prises en charge ; l'imprimante doit avoir une adresse IP sur le même réseau que la tablette.

Le modèle d'étiquette par défaut de B1 Checkin est dimensionné pour les étiquettes **1,1" x 3,5"**. Si vous utilisez une imprimante **Brother QL**, vous devez utiliser les étiquettes **Brother DK-1201** (1,1" x 3,5"). Les imprimantes Brother détectent la taille des étiquettes du rouleau physique chargé dans l'imprimante -- si le rouleau ne correspond pas à la taille du modèle, l'imprimante n'imprimera pas. Ne remplacez pas par une taille différente.

Pour une imprimante Zebra ou une autre imprimante d'étiquettes, chargez des étiquettes de 1,1 po x 3,5 po et lancez la calibration des étiquettes propre à l'imprimante avant la première impression, afin qu'elle sache où commence chaque étiquette.

[Étiquettes compatibles Brother DK-1201 -- 12 rouleaux (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Les recommandations matérielles figurent dans [Enregistrement : matériel recommandé](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Accès aux paramètres de l'imprimante {#accessing-printer-settings}

Vous pouvez ouvrir l'écran **Sélectionner une imprimante** à tout moment via le menu **Paramètres d'administration** :

1. Appuyez sur le **logo de l'église** dans l'en-tête **sept fois** en succession rapide (en moins de deux secondes).
2. Si un code PIN de kiosque est défini, entrez le code PIN quand vous y êtes invité.
3. Sur l'écran Paramètres d'administration, appuyez sur **Changer l'imprimante**.

Une fois un service sélectionné, vous pouvez aussi toucher le petit **indicateur d'état de l'imprimante** à droite de l'en-tête (code PIN requis s'il est défini) pour accéder directement à cet écran.

:::info
Sur un iPad, la première analyse demande l'autorisation de trouver les appareils sur le **réseau local**. Appuyez sur **Autoriser** ; sans cela, l'analyse ne peut voir aucune imprimante.
:::

## Analyse des imprimantes {#scanning-for-printers}

Quand l'écran des paramètres de l'imprimante s'ouvre, l'application analyse automatiquement votre réseau local pour les imprimantes compatibles. Vous verrez un indicateur de chargement avec le message « Analyse des imprimantes... » pendant que l'analyse est en cours.

Une fois l'analyse terminée, vous verrez une liste des imprimantes découvertes. Chaque ligne affiche :

- Le nom du **modèle d'imprimante**, par exemple *Brother QL-820NWB*
- L'**adresse IP** de l'imprimante sur votre réseau

Une option **Aucune imprimante** est toujours incluse au bas de la liste. Appuyez sur **Relancer** en haut à droite pour lancer une nouvelle recherche, par exemple après avoir allumé une imprimante.

Si rien n'est trouvé, un avis **Aucune imprimante trouvée sur ce réseau** apparaît au-dessus de la liste, et la ligne **Saisir une adresse IP** explique que vous pouvez saisir l'adresse de l'imprimante à la place.

:::warning
La tablette et l'imprimante doivent être connectées au même réseau local pour que l'analyse découvre l'imprimante. Si votre imprimante n'apparaît pas, vérifiez que les deux appareils sont sur le même réseau Wi-Fi et que l'imprimante est allumée, ou [saisissez-la par adresse IP](#entering-a-printer-by-ip-address).
:::

## Saisir une imprimante par adresse IP {#entering-a-printer-by-ip-address}

Si l'analyse ne trouve pas votre imprimante (certains réseaux bloquent la découverte des imprimantes, et l'analyse ne cherche que les modèles Brother QL et Zebra), vous pouvez l'ajouter par son adresse IP. Vous trouverez cette adresse sur la feuille de configuration réseau de l'imprimante ou sur son afficheur.

1. Sous la liste des imprimantes, appuyez sur **Saisir une adresse IP**.
2. Saisissez l'**adresse IP** de l'imprimante, par exemple `192.168.1.50`.
3. Sous **Modèle d'imprimante**, appuyez sur votre modèle :
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W ou QL-580N
   - **Zebra Printer**
   - Pour une autre imprimante d'étiquettes, son langage et sa résolution : **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi** ou **TSPL 300 dpi**
   - Pour une imprimante de reçus, **ESC/POS 80 mm**
4. Appuyez sur **Utiliser cette imprimante**. Le bouton reste désactivé tant que l'adresse n'est pas une adresse IP valide.

L'imprimante est ajoutée à la liste et sélectionnée. Lancez une [impression de test](#test-printing), puis appuyez sur **Enregistrer et redémarrer**. Une imprimante saisie de cette façon reste dans la liste à la prochaine ouverture des paramètres de l'imprimante, même si l'analyse ne la trouve pas.

Les imprimantes ajoutées avec un choix ZPL, TSPL ou ESC/POS doivent accepter l'impression réseau brute sur le port 9100, qui est la valeur par défaut habituelle. Si l'étiquette de test sort à la mauvaise taille, essayez l'autre résolution. Si elle imprime des lignes de code ou rien du tout, essayez l'autre langage.

:::info
Les choix ZPL, TSPL et ESC/POS nécessitent une installation récente de B1 Church Checkin. Une installation plus ancienne peut ne pas les afficher, ou les afficher sans parvenir à imprimer. Dans les deux cas, mettez l'application à jour depuis la boutique d'applications.
:::

:::tip
Attribuez à l'imprimante une adresse IP réservée (statique) dans votre routeur afin que l'adresse ne change pas et que le kiosque continue d'imprimer.
:::

## Sélection d'une imprimante {#selecting-a-printer}

1. Appuyez sur l'imprimante que vous souhaitez utiliser. La ligne sélectionnée est mise en surbrillance avec une coche.
2. Pour imprimer sans imprimante physique (pour tester ou en mode présence uniquement), sélectionnez **Aucune imprimante**.

## Impression de test {#test-printing}

Avant d'enregistrer votre sélection, vérifiez que la connexion fonctionne :

1. Sélectionnez une imprimante dans la liste.
2. Appuyez sur **Impression de test** au bas de l'écran.
3. L'application enregistre la sélection et envoie une étiquette de test portant la mention **B1 Check-in · Étiquette de test**. Si l'imprimante est correctement connectée, elle imprime en quelques secondes. Vérifiez que le texte est aligné et lisible sur l'étiquette.

Si l'étiquette ne peut pas être envoyée, une fenêtre **Des étiquettes demandent une attention** apparaît. Vérifiez l'imprimante, puis touchez **Réessayer l'impression**, ou touchez **Continuer sans imprimer** pour la fermer.

**Impression de test** n'est pas disponible tant que **Aucune imprimante** est sélectionnée.

:::tip
Exécutez toujours une impression de test après avoir sélectionné une imprimante pour confirmer la connexion avant votre prochain service.
:::

## Lire le journal de diagnostic {#reading-the-diagnostics-log}

Sous la liste des imprimantes, appuyez sur **Diagnostic** pour développer le journal de l'imprimante. Il répertorie, du plus récent au plus ancien, chaque tâche d'impression que cette tablette a tentée -- impressions de test, enregistrements de familles, impressions après scan du code QR et réimpressions lors de la sortie -- avec le nombre d'étiquettes produites et tout état ou erreur signalé par le pilote de l'imprimante. Appuyez sur **Partager** pour envoyer le journal par courriel ou par message lorsque vous travaillez avec le support, ou sur **Effacer** pour le vider.

## Enregistrement de votre sélection {#saving-your-selection}

Quand vous êtes satisfait de votre choix d'imprimante :

1. Appuyez sur le bouton **Enregistrer et redémarrer** au bas de l'écran.
2. L'application enregistre votre sélection d'imprimante et redémarre pour appliquer les paramètres. Elle se reconnecte automatiquement et revient à l'écran des services.

Votre sélection d'imprimante est mémorisée lors des redémarrages de l'application et survit à la déconnexion. Vous n'avez pas besoin de la configurer à nouveau sauf si vous souhaitez changer d'imprimantes.

## État de l'imprimante dans l'en-tête {#the-printer-status-dot}

Une fois un service sélectionné, un petit voyant accompagné d'un bref état se trouve à droite de l'en-tête sur les écrans de la borne :

| État | Voyant | Signification |
|---|---|---|
| **Dernière impression OK** | Vert | La dernière tâche d'étiquettes a été imprimée avec succès. |
| **Détectée** | Vert | La borne a trouvé l'imprimante sélectionnée sur le réseau. Pendant l'affichage de l'écran de recherche (ou du clavier de codes de sortie sur un poste de sortie), la borne cherche l'imprimante environ une fois par minute. Les imprimantes saisies par adresse IP ne sont pas vérifiées de cette façon. |
| **Non détectée** | Orange | La dernière vérification réseau n'a pas trouvé l'imprimante à son adresse IP. |
| **Erreur d'impression** / **Échec de l'analyse** | Rouge | L'imprimante a signalé une erreur, ou la vérification réseau a échoué. |
| **Configurée** | Orange | Une imprimante est sélectionnée mais n'a pas encore été vérifiée ni utilisée. Une imprimante saisie par adresse IP affiche cet état jusqu'à l'impression de sa première étiquette. |
| **Aucune imprimante** | Orange | **Aucune imprimante** est sélectionnée sur cette tablette. |
| **Web · pas d'impression** | Orange | La borne fonctionne dans un navigateur web, qui ne peut pas imprimer d'étiquettes. |

Touchez le voyant pour ouvrir les paramètres de l'imprimante. Vous pouvez aussi tester l'imprimante depuis les [diagnostics du poste](./admin-settings.md#station-diagnostics). Si les étiquettes cessent de s'imprimer, commencez par là ; voir [Les étiquettes ne s'impriment pas](./troubleshooting.md#labels-are-not-printing).

:::info
Si vous déplacez le kiosque à un autre endroit ou changez votre configuration réseau, retournez aux paramètres de l'imprimante pour analyser les imprimantes à nouveau et mettre à jour votre sélection.
:::

## Prochaines étapes {#next-steps}

Avec votre imprimante configurée, vous êtes prêt à commencer l'enregistrement. Consultez le [flux de travail de l'enregistrement](../check-in/index.md) pour apprendre comment fonctionne le processus complet, en commençant par [la sélection d'un service](../check-in/selecting-service.md). Pour créer vos propres badges et coupons de récupération, consultez le [Concepteur d'étiquettes](../../b1-admin/attendance/labels.md).

## Articles connexes {#related-articles}

- [Terminer l'enregistrement](../check-in/completing-checkin.md#label-printing) -- quelles étiquettes s'impriment et ce qu'elles contiennent
- [Dépannage et fonctionnement hors ligne](./troubleshooting.md)
- [Paramètres d'administration et code PIN du kiosque](./admin-settings.md)
