---
title: "Départ et sécurité des enfants"
description: "Faites sortir les enfants sur un poste B1 Checkin : codes de sécurité, personnes autorisées vérifiées, appel des parents et diffusions d'urgence."
---

# Départ et sécurité des enfants

<div class="article-intro">

Le départ ferme la boucle sur l'enregistrement des enfants : un parent présente le code de sécurité de son étiquette de retrait (ou le personnel retrouve la famille par nom ou par téléphone), le kiosque vérifie qui vient chercher, et les enfants sont enregistrés comme partis. Les stations avec personnel obtiennent également des outils de sécurité -- vérification de la prise en charge de confiance, textes de page-un-parent, réimpressions d'étiquette de sécurité et diffusion d'urgence.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Le départ est disponible sur les stations définies en mode **manned** dans les paramètres d'administration du kiosque
- Les enfants doivent avoir été [enregistrés](./completing-checkin.md) aujourd'hui. Une étiquette de retrait imprimée portant le code de sécurité est la façon habituelle d'y parvenir, mais le personnel peut aussi retrouver la famille par nom ou par téléphone
- La pagination et les diffusions d'urgence nécessitent que votre église ait un fournisseur de texte connecté dans B1 Admin

</div>

## Démarrage d'un départ

1. Sur une station avec personnel, tapez **Départ** sur l'écran de recherche.
2. Entrez le code de sécurité à 4 caractères de l'étiquette de retrait de la famille. Vous pouvez le taper, utiliser le clavier à l'écran ou scanner le code-barres de l'étiquette avec un scanner USB ou Bluetooth -- le code se soumet automatiquement une fois tous les 4 caractères entrés.
   - Pas de scanner ? Tapez **Analyser** sous le champ de code pour utiliser plutôt la caméra de la tablette. Tenez le code QR ou le code-barres de l'étiquette de retrait face à la caméra dans la fenêtre **Analyser le code de retrait** et le code est entré pour vous. La caméra arrière est utilisée par défaut ; tapez le bouton de retournement pour basculer les caméras, ou tapez **Annuler** pour revenir à la saisie.
3. Le kiosque affiche les enfants enregistrés sous ce code.

### Retrouver une famille sans le code

Si le parent a perdu l'étiquette de retrait ou s'est enregistré sans en imprimer une, le personnel peut plutôt rechercher la famille :

1. Sur l'écran **Départ**, tapez **Rechercher par nom**.
2. Entrez au moins 2 lettres du nom de famille et tapez **Rechercher**. Pour utiliser un numéro de téléphone à la place, tapez **Utiliser le numéro de téléphone** et entrez au moins 4 chiffres.
3. Tapez une personne dans les résultats. Le kiosque trouve tous les membres du foyer de cette personne qui sont enregistrés aujourd'hui et pas encore partis.

Si personne du foyer n'est enregistré, le kiosque affiche **Personne de ce foyer n'est enregistré pour le moment.** Tapez **Nouvelle recherche** pour réessayer, ou **Entrer un code** pour revenir au clavier de code.

Si un code est mal saisi, le kiosque affiche **Aucun enregistrement actif ne correspond à ce code. Veuillez réessayer.** et vide le champ ; un problème de connexion affiche **Impossible de rechercher ce code. Veuillez réessayer.** Vous voyez ce même message, pour un code ou pour un nom, lorsque le kiosque ne peut pas charger la liste de retrait du foyer ou l'un des enfants. Il s'arrête là afin qu'aucun enfant marqué **Non autorisé** ne soit manqué. Réessayez et, si le problème persiste, recherchez la famille dans B1 Admin et suivez la procédure de sécurité des enfants de votre église. Le clavier de code n'offre que les caractères qu'un code peut contenir (chiffres 2 à 9 et consonnes), de sorte qu'un code ne peut jamais comporter de voyelle, ni de 0 ou de 1.

:::warning
La recherche d'une famille par nom contourne la correspondance du code de sécurité. Suivez donc la procédure de sécurité des enfants de votre église, comme vérifier une pièce d'identité ou confirmer la personne auprès de la liste de prise en charge de confiance du foyer, avant de faire partir des enfants de cette façon.
:::

## Choisir les enfants à faire partir

Sous **Départ en cours**, chaque enfant apparaît avec une case à cocher, et chaque enfant est coché au départ. Décochez tout enfant qui reste, par exemple lorsqu'un parent vient chercher un tout-petit pendant qu'un frère ou une sœur plus âgé reste pour un service ultérieur. Seuls les enfants cochés sont retirés ; les autres demeurent enregistrés et peuvent partir plus tard avec le même code.

Si vous décochez tout le monde, le kiosque affiche « Sélectionnez au moins un enfant à faire partir. » et les boutons de prise en charge sont désactivés tant que vous n'avez pas coché au moins un enfant.

## Vérifier qui vient chercher

L'écran de départ demande qui vient chercher les enfants :

- Les **personnes de prise en charge de confiance** pour le ménage apparaissent comme des cartes tapables avec leur photo et relation -- tapez la personne devant vous.
- Les **adultes du ménage** apparaissent également dans une grille de photos.
- **Autre** vous permet de taper un nom (au moins 2 caractères) pour quelqu'un ne figurant pas sur la liste, puis de taper **Faire partir**.

Si un nom tapé correspond à quelqu'un marqué comme **Non autorisé** pour ce ménage -- la correspondance tolère les différences de majuscules, l'ordre des mots et les petites fautes de frappe -- le kiosque bloque le départ avec un avertissement **Non autorisé à récupérer l'enfant** : *Rick Sanders est signalé comme non autorisé à récupérer un enfant. Suivez votre procédure de sécurité des enfants.* Un membre du personnel peut choisir **Passer outre** pour continuer quand même ; le dossier de participation affiche alors la personne qui vient chercher comme « PASSER OUTRE : » suivi du nom tapé, afin que l'exception reste visible plus tard.

Taper une personne de prise en charge (ou entrer un nom sous **Autre** puis taper **Faire partir**) fait partir les enfants sélectionnés. L'heure de départ et le nom de la personne qui vient chercher sont enregistrés avec le dossier de participation de chaque enfant, et le personnel peut les voir dans B1 Admin sous **Sorti** et **Récupéré par**. Voir [Détails de l'enregistrement](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Les personnes de prise en charge de confiance et non autorisées sont gérées par le personnel de l'église sur la page de chaque personne dans B1 Admin -- consultez [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Appeler un parent

Vous avez besoin d'un parent pendant le service -- un changement de couche, un enfant qui pleure ? À partir de l'écran de départ sur une station avec personnel, le personnel peut envoyer une **page** : un message texte aux parents ou tuteurs de l'enfant via le fournisseur de texte de l'église.

1. Entrez le code de sécurité de l'enfant (ou retrouvez la famille par nom) pour que son enregistrement soit à l'écran.
2. Tapez **Appeler un parent**.
3. Tapez le message prédéfini -- **Veuillez venir à la garderie.** (en utilisant la salle de retrait de l'enfant) ou **Veuillez venir à l'enregistrement.** lorsqu'aucune salle ne s'applique -- ou tapez un **Message personnalisé** puis tapez **Envoyer le message personnalisé**.
4. Le kiosque indique **Envoyé à 2 téléphone(s). 0 ignoré(s).** Les parents qui ont refusé les textes ou qui n'ont pas de numéro de mobile sont ignorés. Tapez **OK** pour fermer.

Si l'église n'a pas de fournisseur de texte, le kiosque affiche **Aucun fournisseur SMS configuré -- configurez-en un dans les paramètres de messagerie texte de B1Admin.**

## Réimprimer les étiquettes {#reprinting-labels}

Si une étiquette de nom ou une étiquette de retrait est perdue ou endommagée, le personnel d'une station avec personnel peut réimprimer les étiquettes de la famille depuis l'écran de départ : entrez le code de sécurité (ou retrouvez la famille par nom), puis tapez **Réimprimer les étiquettes**. La réimpression utilise la même imprimante, les mêmes modèles d'étiquette et le même code de sécurité que l'enregistrement d'origine, et le kiosque confirme avec **Étiquettes envoyées à l'imprimante**. Si les groupes de la famille n'impriment pas d'étiquettes, il affiche **Aucune étiquette à imprimer.**

Lorsque vous retrouvez une famille par son nom et que les enfants ont été enregistrés à des moments différents, chaque étiquette conserve le code de son propre enregistrement. **Réimprimer les étiquettes** est désactivé si l'un des enregistrements affichés n'a pas de code de sécurité à 4 caractères.

## Diffusion d'urgence {#emergency-broadcast}

En cas d'urgence, le personnel peut envoyer un message texte aux tuteurs de **chaque enfant enregistré** pour le service actuel en une seule fois :

1. Ouvrez les [paramètres d'administration](../getting-started/admin-settings.md) du kiosque (7 appuis rapides sur le logo d'en-tête, plus le code PIN le cas échéant).
2. Tapez **Diffusion d'urgence**. Cette option fonctionne sur toutes les stations, pas seulement sur celles avec personnel.
3. Tapez le **service** auquel diffuser. Le service actuel du kiosque est présélectionné ; le message va aux tuteurs de toutes les personnes enregistrées à ce service aujourd'hui.
4. Tapez le **Message** (au moins 2 caractères), puis tapez **URGENCE** dans le champ **Tapez URGENCE pour confirmer** -- le bouton **Envoyer la diffusion** reste désactivé tant que vous ne le faites pas.
5. Le kiosque indique **Envoyé à 42 téléphone(s). 3 ignoré(s).** -- « ignoré » signifie qu'il a refusé les textes ou qu'aucun numéro de mobile n'est au dossier. Tapez **OK** pour fermer.

:::warning
La diffusion va à chaque ménage enregistré pour le service sélectionné. Utilisez-le pour les urgences réelles -- évacuations, confinement, intempéries graves.
:::

## Articles connexes

- [Fin de l'enregistrement](./completing-checkin.md) -- d'où proviennent les codes de sécurité et les étiquettes de retrait
- [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md) -- configuration des capacités, ratios, personnes de prise en charge et exigence du fournisseur de texte
- [Configuration de l'imprimante](../getting-started/printer-setup.md) -- configuration de l'imprimante d'étiquettes
- [Paramètres d'administration et NIP du kiosque](../getting-started/admin-settings.md) -- activer le mode station avec personnel
