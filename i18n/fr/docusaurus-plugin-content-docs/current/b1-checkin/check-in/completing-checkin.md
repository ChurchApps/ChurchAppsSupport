---
title: "Finaliser l'enregistrement"
description: "Terminez l'enregistrement en borne d'une famille dans B1 Checkin : limites des salles, impression des étiquettes, codes de sécurité pour la récupération des enfants et ce que fait l'application ensuite."
---

# Finaliser l'enregistrement

<div class="article-intro">

Une fois que vous avez vérifié votre foyer et effectué les affectations de groupe nécessaires, vous êtes prêt à finaliser l'enregistrement. C'est la dernière étape du flux de travail en borne : l'application envoie la présence, imprime les étiquettes et se réinitialise pour la famille suivante.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Vérifiez votre foyer](./household-review.md) sur l'écran de vérification du foyer
- [Affectez des groupes](./group-assignment.md) aux membres de la famille qui doivent s'inscrire à une classe ou un programme particulier
- Facultatif : [ajoutez les invités](./adding-guests.md) qui accompagnent votre famille

</div>

## Comment enregistrer

1. Depuis l'**écran de vérification du foyer**, appuyez sur **Enregistrer** en bas de l'écran. Le bouton indique le nombre de personnes sélectionnées, par exemple **Enregistrer -- 3**.
2. L'application envoie les données de présence au serveur et affiche **Confirmation de l'enregistrement…** jusqu'à ce que le serveur le confirme. Elle affiche ensuite l'étape **Terminé** : une coche verte, **Tout est prêt !**, **Bon service.**, ainsi que les photos et les prénoms de toutes les personnes enregistrées.

C'est tout ce qu'il faut faire. La présence de votre famille a été enregistrée.

Si l'une des personnes sélectionnées s'est déjà enregistrée pour ce service aujourd'hui, une fenêtre **Déjà enregistré** s'affiche en premier et les nomme. Appuyez sur **Enregistrer à nouveau** pour sauvegarder leurs nouveaux choix de groupe, ou sur **Annuler** pour revenir à l'écran du foyer. Enregistrer à nouveau met à jour l'enregistrement qu'elles ont déjà, au lieu d'en ajouter un second.

Un enfant qui a déjà été récupéré revient sans salle sélectionnée. S'il revient, choisissez une salle pour l'enregistrer à nouveau. L'enregistrement et la récupération précédents restent enregistrés.

## Salles complètes et ratios de bénévoles {#full-rooms-and-volunteer-ratios}

Si votre église a configuré des [limites de sécurité](../../b1-admin/attendance/checkin-safety.md) pour ses salles, le serveur les vérifie avant d'enregistrer :

- Si une salle sélectionnée est **complète ou fermée**, l'enregistrement n'aboutit pas et l'application nomme la salle afin que vous puissiez en choisir une autre.
- Si l'heure de service comporte un [calendrier d'enregistrement](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) et que sa fenêtre d'enregistrement n'est pas ouverte en ce moment, l'enregistrement dans les salles de cette heure de service est également refusé. L'écran **Impossible d'enregistrer pour le moment** affiche la salle avec la raison « l'enregistrement n'est pas ouvert actuellement » ; appuyez sur **Changer de salles** pour choisir une autre heure de service ou un autre groupe. (Les heures de service déjà fermées apparaissent comme **Fermé** sur l'[écran du foyer](./household-review.md) et ne peuvent pas être sélectionnées ; vous ne verrez donc généralement ce message que si une fenêtre se ferme pendant un enregistrement.)
- Un foyer qui s'est enregistré pour une heure de service antérieure peut revenir plus tard et ajouter une heure de service ouverte, même après la fermeture de la fenêtre précédente. Leurs enregistrements existants sont conservés et n'empêchent pas le nouvel enregistrement. Il en va de même pour une salle que le personnel a fermée après l'enregistrement du foyer : les personnes déjà présentes dans cette salle aujourd'hui restent enregistrées, et seuls les nouveaux enregistrements dans cette salle sont refusés.
- Lorsqu'une famille s'enregistre, l'application préremplit les salles qu'elle a utilisées la fois précédente. Une salle que le personnel a fermée depuis pour l'enregistrement, ou une heure de service dont l'enregistrement n'est pas ouvert en ce moment, est exclue de ces choix préremplis ; choisissez donc une autre salle pour cette personne si nécessaire.
- Si une salle pour enfants manque de bénévoles pour son ratio, ce qui se passe dépend de la façon dont votre église a configuré le [respect des ratios](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block). Avec **Avertir**, une fenêtre **Avertissement de ratio de bénévoles** indique quelle salle est sous son ratio ; appuyez sur **Enregistrer quand même** pour continuer ou sur **Changer de salles** pour revenir en arrière. Avec **Bloquer**, la salle est listée sur l'écran **Impossible d'enregistrer pour le moment** comme « a besoin d'un autre bénévole ».

Rien n'est enregistré tant qu'un enregistrement est refusé ; vous pouvez donc changer de salles et réessayer sans créer de doublons.

## Impression des étiquettes {#label-printing}

Si une imprimante réseau est configurée, l'application imprime automatiquement les étiquettes une fois que le serveur a confirmé l'enregistrement. L'écran de confirmation affiche **Impression de vos badges...** pendant le travail, puis **Badges imprimés** lorsque les étiquettes ont été envoyées à l'imprimante.

- Les **étiquettes de nom** sont imprimées pour chaque personne affectée à un groupe dont le paramètre **Imprimer le badge** est activé. Elles comprennent le nom de la personne, son affectation de groupe et, s'il y en a, les informations sur les allergies ou les remarques.
- Les **coupons de récupération parent** sont imprimés lorsqu'une personne enregistrée figure dans un groupe dont le paramètre **Récupération parent** est activé. Les personnes enregistrées comme **Bénévole** sont ignorées : un employé de garderie qui sert dans une salle de récupération parent ne reçoit donc pas de coupon. Le coupon répertorie les enfants, leurs affectations de groupe et un **code de sécurité unique de 4 caractères**.

:::info
Le même code de sécurité apparaît sur l'étiquette de nom de l'enfant et sur le coupon de récupération du parent. Au moment de la récupération, les bénévoles comparent les codes pour vérifier que le bon adulte vient chercher chaque enfant.
:::

Le code de sécurité est généré à nouveau pour chaque enregistrement et n'utilise que des consonnes et des chiffres (les voyelles sont exclues afin d'éviter la formation de mots inappropriés).

Si votre église conçoit ses propres badges avec le [concepteur d'étiquettes](../../b1-admin/attendance/labels.md), ceux-ci peuvent aussi imprimer l'**âge**, le **niveau scolaire** et la **date de naissance** de l'enfant, son **type d'enregistrement** (Membre, Invité ou Bénévole), ainsi que le nom et le numéro de téléphone de l'adulte qui l'a enregistré.

:::warning
Si les étiquettes ne s'impriment pas, ouvrez les paramètres d'administration en appuyant sept fois sur le **logo de l'église**, puis appuyez sur **Changer d'imprimante** pour vérifier la connexion à l'imprimante. Consultez [Configuration de l'imprimante](../getting-started/printer-setup.md) pour les étapes de dépannage.
:::

## Jalons de présence

Le serveur compte le nombre de semaines consécutives pendant lesquelles chaque personne a assisté au service. Lorsqu'une personne atteint un multiple de cinq -- 5, 10, 15 semaines, et ainsi de suite -- l'écran de confirmation célèbre l'occasion avec des confettis et une bannière **Semaines consécutives !**, et reste affiché un peu plus longtemps pour que la famille le voie. Rien n'a besoin d'être configuré ; cela se fait automatiquement.

## En cas de problème {#if-something-goes-wrong}

**L'enregistrement ne peut pas être confirmé.** Si la borne perd sa connexion ou si le serveur ne répond pas, elle affiche **Enregistrement non confirmé** -- *Gardez les enfants avec vous. Demandez au personnel de vérifier les présences avant de réessayer.* -- et aucune étiquette n'est imprimée. Tapez **Retour à la recherche** (la borne y revient aussi d'elle-même). L'enregistrement a peut-être été sauvegardé ou non, donc recherchez à nouveau la famille : toute personne sauvegardée affiche **Déjà enregistré** sur l'écran du ménage. N'enregistrez que les personnes qui manquent. Voir [Dépannage et fonctionnement hors ligne](../getting-started/troubleshooting.md).

**Les étiquettes ne s'impriment pas.** Si l'enregistrement a été sauvegardé mais que les étiquettes ne peuvent pas être envoyées à l'imprimante, une fenêtre **Étiquettes à vérifier** apparaît : *Vérifiez l'imprimante avant de réessayer. Certaines étiquettes ont peut-être été imprimées. Réessayer renvoie tout le lot.* Tapez **Réessayer l'impression** après avoir réglé l'imprimante, ou **Continuer sans imprimer** pour terminer sans étiquettes -- l'enregistrement reste noté dans les deux cas. Suivez la procédure de votre église pour les étiquettes manquantes ou en double ; un bénévole peut [les réimprimer](./checking-out.md#reprinting-labels) plus tard depuis un poste d'enregistrement assisté ou de sortie. Lorsque la borne s'exécute dans un navigateur web, qui ne peut pas imprimer, la fenêtre indique que l'impression nécessite un poste natif.

## Ce qui se passe après l'enregistrement

- Si une imprimante est configurée, l'application imprime toutes les étiquettes puis revient automatiquement à l'**écran de recherche**, prêt pour la famille suivante.
- Si aucune imprimante n'est configurée, l'application revient également automatiquement à l'**écran de recherche**.

Dans les deux cas, l'écran de confirmation reste affiché pendant au moins 6 secondes à partir de son apparition (8 secondes lorsqu'il célèbre le jalon de présence d'une personne), afin que les familles puissent voir que l'enregistrement a réussi. Si l'impression prend plus de temps, l'application revient environ une seconde et demie après la fin de l'impression.

Une barre de progression **Retour au début...** en bas indique quand le kiosque se réinitialisera. Vous n'avez pas besoin de toucher l'écran pour revenir à l'écran de recherche : l'application gère la transition automatiquement. Une fois l'écran affiché depuis un moment, vous pouvez appuyer dessus pour revenir immédiatement ; un appui dans la première seconde et demie est ignoré, de sorte qu'un double appui rapide sur **Enregistrer** ne saute pas cette étape.

:::tip
L'application se réinitialise complètement après chaque enregistrement ; il n'y a donc aucun risque qu'une famille voie les informations d'une autre famille.
:::

## Ce qui est enregistré

Lorsque vous appuyez sur **Enregistrer**, l'application envoie au serveur les éléments suivants pour chaque membre du foyer qui a une affectation de groupe :

- La **personne** enregistrée
- Le **service** auquel elle participe
- L'**heure de service** et le **groupe** auxquels elle est affectée
- Son **type d'enregistrement** (Membre, Invité ou Bénévole) depuis l'écran du foyer
- **Qui a enregistré la famille** -- la personne dont le nom ou le numéro de téléphone a été recherché, lorsqu'il s'agit clairement d'un adulte (non marqué comme enfant dans le foyer, et âgé de 18 ans ou plus selon la date de naissance, ou le chef ou le conjoint du foyer lorsqu'aucune date de naissance n'est au dossier). Si le nom d'un enfant a été recherché, personne n'est enregistré.

L'heure d'enregistrement est aussi conservée. Le personnel voit ces détails, ainsi que l'heure de départ et la personne qui a récupéré l'enfant, sur la liste de participation de la séance dans B1 Admin. Voir [Détails de l'enregistrement](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Ces données apparaissent dans B1 Admin, sous la section Présence, où les administrateurs de votre église peuvent consulter et gérer les registres de présence. Consultez le [guide d'administration de l'enregistrement](../../b1-admin/attendance/check-in.md) pour plus de détails.

## Articles connexes

- [Vérifier votre foyer](./household-review.md)
- [Départ et sécurité des enfants](./checking-out.md) -- utiliser le code de sécurité au moment de la récupération
- [Numériser un code d'enregistrement par téléphone](./scanning-codes.md) -- imprimer des étiquettes pour un enregistrement par téléphone
- [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md) -- capacités, ratios et types d'enregistrement dans B1 Admin
- [Concepteur d'étiquettes](../../b1-admin/attendance/labels.md)
