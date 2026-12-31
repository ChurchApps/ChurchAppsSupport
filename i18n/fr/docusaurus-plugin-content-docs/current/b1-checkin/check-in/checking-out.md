---
title: "Départ et sécurité des enfants"
description: "Faites sortir les enfants sur un poste B1 Checkin en mode enregistrement assisté ou sortie, avec codes de sécurité, personnes autorisées vérifiées, confirmation de récupération et réimpression d'étiquettes."
---

# Départ et sécurité des enfants

<div class="article-intro">

Le départ referme la boucle de l'enregistrement des enfants : un parent présente le code de sécurité de son étiquette de retrait (ou le personnel retrouve la famille par nom ou par téléphone), la borne vérifie qui vient chercher l'enfant, et les enfants sont sortis après une confirmation finale. Les postes de sortie vérifient aussi les personnes autorisées à récupérer les enfants et réimpriment les étiquettes de sécurité. L'appel d'un parent et la diffusion d'urgence sont envoyés depuis [Pointage en direct](../../b1-admin/attendance/live-check-in.md) dans B1 Admin.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Le départ est disponible sur les postes en mode **Enregistrement assisté** ou **Sortie** dans les [paramètres d'administration](../getting-started/admin-settings.md#self-service-and-manned-stations) de la borne
- Les enfants doivent avoir été [enregistrés](./completing-checkin.md) aujourd'hui, ou au cours des 12 dernières heures pour un événement qui se prolonge après minuit. Une étiquette de retrait imprimée portant le code de sécurité est la façon habituelle d'y parvenir, mais le personnel peut aussi retrouver la famille par nom ou par téléphone

</div>

## Démarrage d'un départ

1. Sur un poste d'enregistrement assisté, tapez **Départ** sur l'écran de recherche. Un poste de sortie s'ouvre déjà sur le clavier **Départ**.
2. Entrez le code de sécurité à 4 caractères de l'étiquette de retrait de la famille. Vous pouvez le taper, utiliser le clavier à l'écran ou scanner le code-barres de l'étiquette avec un scanner USB ou Bluetooth -- le code se soumet automatiquement une fois tous les 4 caractères entrés.
   - Pas de scanner ? Tapez **Analyser** sous le champ de code pour utiliser plutôt la caméra de la tablette. Tenez le code QR ou le code-barres de l'étiquette de retrait face à la caméra dans la fenêtre **Analyser le code de retrait** et le code est saisi pour vous. La caméra choisie sous **Caméra du scanner** dans les paramètres d'administration est utilisée (la caméra frontale, sauf si vous l'avez modifiée) ; tapez le bouton de retournement pour basculer les caméras, ou tapez **Annuler** pour revenir à la saisie.
3. Le kiosque affiche les enfants enregistrés sous ce code.

### Retrouver une famille sans le code

Si le parent a perdu l'étiquette de retrait ou s'est enregistré sans en imprimer une, le personnel peut plutôt rechercher la famille :

1. Sur l'écran **Départ**, tapez **Rechercher par nom**.
2. Entrez au moins 2 lettres du nom de famille et tapez **Rechercher**. Pour utiliser un numéro de téléphone à la place, tapez **Utiliser le numéro de téléphone** et entrez au moins 4 chiffres.
3. Tapez une personne dans les résultats. Le kiosque trouve tous les membres du foyer de cette personne qui sont enregistrés et pas encore partis.

Si personne du foyer n'est enregistré, le kiosque affiche **Personne de ce foyer n'est enregistré pour le moment.** Tapez **Nouvelle recherche** pour réessayer, ou **Entrer un code** pour revenir au clavier de code.

Si un code est mal saisi, le kiosque affiche **Aucun enregistrement actif ne correspond à ce code. Veuillez réessayer.** et vide le champ ; un problème de connexion affiche **Impossible de rechercher ce code. Veuillez réessayer.** Vous voyez ce même message, pour un code ou pour un nom, lorsque le kiosque ne peut pas charger la liste de retrait du foyer ou l'un des enfants. Il s'arrête là afin qu'aucun enfant marqué **Non autorisé** ne soit manqué. Réessayez et, si le problème persiste, recherchez la famille dans B1 Admin et suivez la procédure de sécurité des enfants de votre église. Le clavier de code n'offre que les caractères qu'un code peut contenir (chiffres 2 à 9 et consonnes), de sorte qu'un code ne peut jamais comporter de voyelle, ni de 0 ou de 1.

:::warning
La recherche d'une famille par nom contourne la correspondance du code de sécurité. Suivez donc la procédure de sécurité des enfants de votre église, comme vérifier une pièce d'identité ou confirmer la personne auprès de la liste de prise en charge de confiance du foyer, avant de faire partir des enfants de cette façon.
:::

## Choisir les enfants à faire partir

Sous **Départ en cours**, chaque enfant apparaît avec une case à cocher, et chaque enfant est coché au départ. Décochez tout enfant qui reste, par exemple lorsqu'un parent vient chercher un tout-petit pendant qu'un frère ou une sœur plus âgé reste pour un service ultérieur. Seuls les enfants cochés sont retirés ; les autres demeurent enregistrés et peuvent partir plus tard avec le même code.

Si vous décochez tout le monde, la borne affiche « Sélectionnez au moins un enfant à faire partir. » et les boutons de retrait ainsi que **Réimprimer les étiquettes** restent désactivés tant que vous n'avez pas coché au moins un enfant.

## Vérifier qui vient chercher {#verifying-who-is-picking-up}

L'écran de départ demande qui vient chercher les enfants :

- Les **personnes de prise en charge de confiance** pour le ménage apparaissent comme des cartes tapables avec leur photo et relation -- tapez la personne devant vous.
- Les **adultes du ménage** apparaissent également dans une grille de photos.
- Les personnes marquées **Non autorisé** ne sont jamais proposées dans aucune des deux listes.
- **Autre** vous permet de taper un nom (au moins 2 caractères) pour quelqu'un ne figurant pas sur la liste, puis de taper **Faire partir**.

Si un nom saisi correspond à une personne marquée **Non Autorisée** pour ce foyer -- la correspondance tolère les différences de majuscules, l'ordre des mots et les petites fautes de frappe, et fonctionne dans n'importe quel alphabet tant que les deux noms sont écrits dans le même alphabet -- la borne bloque la sortie avec un avertissement **Non autorisé à récupérer l'enfant** : *Rick Sanders est signalé comme non autorisé à récupérer un enfant. Suivez votre procédure de sécurité des enfants.* Un membre du personnel peut choisir **Passer outre** pour continuer quand même. Le même avertissement peut apparaître après que vous appuyez sur **Confirmer la sortie**, car B1 vérifie à nouveau la liste actuelle des personnes autorisées à récupérer les enfants du foyer à ce moment-là. Cela permet de détecter une personne que le personnel a marquée **Non Autorisée** après le chargement de la famille par la borne. La fiche de présence d'une dérogation affiche la personne qui vient chercher sous la forme « OVERRIDE: » suivi du nom saisi et de l'identifiant du poste ou du compte du personnel qui l'a enregistrée, afin que l'exception reste visible plus tard. Un poste partagé ne peut pas indiquer quel bénévole l'utilisait ; suivez la procédure de votre église pour noter qui a approuvé une dérogation.

Taper une personne de retrait (ou saisir un nom sous **Autre** puis taper **Départ**) ouvre **Confirmer le retrait**, qui liste les enfants sélectionnés et *Retrait par — Nom* (*Passer outre • Retrait par — Nom* après une dérogation). Vérifiez les noms par rapport à la personne devant vous, puis tapez **Confirmer le départ**, ou **Annuler** pour revenir. La borne affiche **Départ enregistré** et revient à son écran de démarrage : l'écran de recherche sur un poste d'enregistrement assisté, ou le clavier de codes sur un poste de sortie. L'heure de départ et le nom de la personne qui vient chercher sont enregistrés avec la fiche de présence de chaque enfant, et le personnel peut les voir dans B1 Admin sous **Sorti à** et **Récupéré par**. Voir [Détails de l'enregistrement](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Les personnes de prise en charge de confiance et non autorisées sont gérées par le personnel de l'église sur la page de chaque personne dans B1 Admin -- consultez [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Appeler un parent {#paging-a-parent}

Besoin d'un parent pendant le service -- un changement de couche, un enfant qui pleure ? L'appel n'est plus sur la borne. Le personnel disposant de **Modifier les présences** envoie les appels depuis [Pointage en direct](../../b1-admin/attendance/live-check-in.md#paging-a-parent) dans B1 Admin : trouvez l'enfant dans une salle ou sous **Familles récentes**, cliquez sur **Appeler un parent**, saisissez le message, puis cliquez sur **Envoyer l'appel**.

## Réimprimer les étiquettes {#reprinting-labels}

Si une étiquette de nom ou une étiquette de retrait est perdue ou endommagée, le personnel d'un poste d'enregistrement assisté ou de sortie peut réimprimer les étiquettes de la famille depuis l'écran de départ : saisissez le code de sécurité (ou retrouvez la famille par nom), assurez-vous que les enfants dont vous avez besoin des étiquettes sont cochés, puis tapez **Réimprimer les étiquettes**. Seules les étiquettes des enfants cochés sont réimprimées. La réimpression utilise la même imprimante, les mêmes modèles d'étiquette et le même code de sécurité que l'enregistrement d'origine, et la borne confirme avec **Étiquettes envoyées à l'imprimante**. La réimpression ne fait sortir personne.

Après que le personnel a [déplacé un enfant vers une autre salle](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) dans Pointage en direct, réimprimez les étiquettes de l'enfant de cette façon afin que le badge affiche la nouvelle salle. Si les groupes de la famille n'impriment pas d'étiquettes, la borne indique **Aucune étiquette à imprimer.**

Lorsque vous retrouvez une famille par son nom et que les enfants ont été enregistrés à des moments différents, chaque étiquette conserve le code de son propre enregistrement. **Réimprimer les étiquettes** est désactivé si l'un des enregistrements sélectionnés n'a pas de code de sécurité à 4 caractères.

Si les étiquettes ne peuvent pas être envoyées, la fenêtre **Étiquettes à vérifier** propose **Réessayer l'impression** ou **Continuer sans imprimer**.

## Diffusion d'urgence {#emergency-broadcast}

La diffusion d'urgence, qui envoie un texto aux adultes de chaque ménage enregistré à un service, a quitté les paramètres d'administration de la borne pour [Pointage en direct](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) dans B1 Admin. Gardez B1 Admin ouvert sur un téléphone ou un ordinateur au bureau d'enregistrement pour que le personnel puisse y accéder rapidement. La même page contient une [liste d'évacuation](../../b1-admin/attendance/live-check-in.md#evacuation-roster) que vous pouvez figer et imprimer.

## Articles connexes

- [Fin de l'enregistrement](./completing-checkin.md) -- d'où proviennent les codes de sécurité et les étiquettes de retrait
- [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md) -- configuration des capacités, ratios, personnes de prise en charge et exigence du fournisseur de texte
- [Pointage en direct](../../b1-admin/attendance/live-check-in.md) — appel des parents, diffusion d'urgence et historique des récupérations dans B1 Admin
- [Configuration de l'imprimante](../getting-started/printer-setup.md) -- configuration de l'imprimante d'étiquettes
- [Paramètres d'administration et NIP de la borne](../getting-started/admin-settings.md) — choisir le mode de poste Enregistrement assisté ou Sortie
