---
title: "Intégrer B1 sur votre propre site web"
description: "Affichez votre formulaire de dons B1, un formulaire Autonome ou un calendrier dans un site web que vous hébergez ailleurs, en listant ce site et en collant un code d'intégration."
---

# Intégrer B1 sur votre propre site web

<div class="article-intro">

Si votre église conserve son site web principal ailleurs que sur B1, vous pouvez tout de même y placer trois pages B1 : votre formulaire de dons, n'importe quel formulaire Autonome et n'importe quel calendrier. Les visiteurs peuvent donner, remplir un formulaire ou consulter vos événements sans quitter votre site. Vous indiquez à B1 quel site vous appartient, vous copiez un court extrait de code et vous le collez dans une page.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Votre site web doit se charger en `https`, et vous devez pouvoir coller du HTML dedans. La plupart des outils de création de sites disposent d'un bloc HTML, de code ou d'intégration pour cela.
- Vous avez besoin de l'autorisation **Modifier le contenu** pour ouvrir l'écran Pages du site web et les pages de calendrier, et de l'autorisation **Modifier les paramètres de l'église** pour enregistrer la liste des sites. Voir [Rôles et autorisations](../settings/roles-permissions.md).
- Configurez les [dons en ligne](../donations/online-giving-setup.md) avant d'intégrer le formulaire de dons.

</div>

## Quand l'utiliser {#when-to-use-it}

Utilisez une intégration lorsque votre site d'église est construit avec un autre outil et que vous voulez que les dons, un formulaire d'inscription ou votre calendrier d'événements apparaissent dans la page.

- Si votre site est un site B1, vous n'avez pas besoin de cette page. Ajoutez plutôt l'élément **Don**, **Formulaire** ou **Calendrier** dans l'[éditeur de pages](./page-editor.md).
- Un lien simple ou un code QR fonctionne toujours sur n'importe quel site. Voir [Partager votre lien de dons](../donations/online-giving-setup.md#sharing-your-giving-link) et [Partager un formulaire avec un code QR](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Étape 1 : inscrire votre site web {#step-1-list-your-website}

B1 n'affiche vos pages dans un cadre que sur les sites que vous avez listés. Tant que votre site n'est pas dans la liste, une intégration reste vide à cet endroit. Cela empêche d'autres sites d'afficher votre formulaire de dons dans leurs propres pages.

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Site web**, puis cliquez sur **Pages**.
2. Dans le panneau de droite, sous les interrupteurs **Afficher la connexion** et **Désactiver le site public**, repérez **Intégrer sur votre site web**.
3. Dans **Sites web autorisés à intégrer vos pages**, saisissez l'adresse de votre site, par exemple `votreeglise.org`. Mettez chaque site sur sa propre ligne.
4. Cliquez sur **Enregistrer**. La note *Enregistré. Les intégrations peuvent prendre une minute pour tenir compte du changement.* le confirme.

Ce que vous pouvez saisir :

- **Seulement le domaine.** Si vous collez une adresse complète comme `https://www.votreeglise.org/give`, B1 ne conserve que `votreeglise.org`.
- **Les sous-domaines sont inclus.** Lister `votreeglise.org` couvre aussi `www.votreeglise.org` et toute autre adresse qui se termine par `.votreeglise.org`.
- **Jusqu'à 10 sites web.** Les entrées supplémentaires sont listées sous *Seuls 10 sites web peuvent être listés. Non enregistrés :*.
- **Adresses de sites web uniquement.** Tout le reste, comme une adresse IP ou un nom sans point, est listé sous *Ce n'est pas une adresse de site web, donc non enregistrée :*.

Pour désactiver l'intégration, videz la zone et cliquez sur **Enregistrer**.

:::info
La liste appartient à toute votre église, et non à un seul site. Si vous avez [plusieurs sites B1](./managing-pages.md#multiple-websites), vous ne gardez qu'une seule liste, et le code d'intégration pointe toujours vers l'adresse B1 principale de votre église.
:::

## Étape 2 : copier le code d'intégration {#step-2-copy-the-embed-code}

Chaque intégration a son propre code. Ouvrez-le depuis l'endroit qui correspond à ce que vous voulez afficher :

| Pour intégrer | Où trouver le code |
|---|---|
| Votre formulaire de dons | Sur l'écran **Site web > Pages**, cliquez sur **Code d'intégration du formulaire de dons** à côté du titre **Intégrer sur votre site web** |
| Un formulaire | Ouvrez le formulaire depuis **Formulaires** et cliquez sur **Code d'intégration** à gauche de sa page. Seuls les formulaires Autonomes non archivés l'ont |
| Un calendrier | Ouvrez le calendrier depuis **Calendriers** et cliquez sur **Code d'intégration**, à côté de **Importer .ics** et **Imprimer** |

La fenêtre **Code d'intégration** affiche le code de cet élément seul. Cliquez sur **Copier** (le bouton devient **Copié**), puis sur **Fermer**.

Si vous n'avez pas encore listé de site web, la fenêtre vous avertit : *Votre site web n'est pas encore dans la liste autorisée, donc cette intégration restera vide à cet endroit.* Cliquez sur **Ajouter votre site web** pour aller directement à la zone de l'étape 1.

## Étape 3 : coller le code dans votre site web {#step-3-paste-it-into-your-website}

Dans l'éditeur de votre site web, ajoutez un bloc HTML ou d'intégration à l'endroit où doivent apparaître le formulaire de dons, le formulaire ou le calendrier, collez le code, puis publiez la page.

Le code comporte deux parties : une `<iframe>` qui affiche la page B1, et un court `<script>` qui redimensionne le cadre pour qu'il s'adapte à son contenu. Collez les deux, sans les modifier.

- Si votre outil de création de site supprime les scripts, l'intégration fonctionne tout de même. Le cadre conserve sa hauteur de départ (900 pixels pour les dons, 800 pour un formulaire, 720 pour un calendrier) et défile lorsque le contenu est plus haut.
- Vous pouvez placer plusieurs intégrations sur la même page.

### Préremplir le formulaire de dons {#presetting-the-giving-form}

Le formulaire de dons accepte les mêmes options qu'un [lien de don](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Ajoutez-les à la fin de l'adresse dans le `src` du code :

`https://votresousdomaine.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` choisit le fonds, `amount` remplit le montant, et `recurring=1` ouvre le formulaire sur un don récurrent. Utilisez l'une d'elles, ou les trois.

## Ce que montre chaque intégration {#what-each-embed-shows}

Chaque intégration utilise les couleurs et polices de votre église sur fond blanc, sans le reste de votre site B1 autour : pas d'en-tête, de pied de page, de bannière ni d'analytique. Les pages intégrées ne sont pas indexées par les moteurs de recherche.

Les visiteurs sont toujours traités comme des invités. Une intégration ne connecte jamais personne et n'affiche jamais les informations d'un membre, même pour une personne connectée à votre site B1 dans le même navigateur. Un lien qui mène hors de l'intégration s'ouvre dans un nouvel onglet, afin que votre site reste affiché.

- **Formulaire de dons** -- Le formulaire de dons pour invités, le même que celui qu'un visiteur non connecté voit à `/donate`. Les modes de paiement enregistrés et l'historique des dons restent sur votre site B1.
- **Formulaire** -- Le nom du formulaire, sa photo d'en-tête, sa description et ses questions, suivis de son message de remerciement une fois soumis. Les [dates de disponibilité](../forms/form-access.md) s'appliquent toujours. Intégrez des formulaires **Publics** : un formulaire **Restreint** affiche un lien de connexion à la place de ses questions, et ce lien ouvre votre site B1 dans un nouvel onglet.
- **Calendrier** -- Le calendrier et ses événements. Un clic sur un événement ouvre ses détails dans une fenêtre à l'intérieur du cadre.

## Si votre site public est désactivé {#if-your-public-website-is-disabled}

Les églises qui activent [Désactiver le site public](./managing-pages.md#what-disabling-the-public-website-does) peuvent tout de même intégrer. Dès qu'au moins un site web figure sur votre liste, les intégrations du formulaire de dons, du formulaire et du calendrier sont servies aux visiteurs non connectés. Jusque-là, elles sont envoyées à l'écran de connexion comme toutes les autres pages masquées, et l'intégration reste vide.

## Dépannage {#troubleshooting}

- **Le cadre est vide.** Votre site web n'est pas dans la liste, ou vous l'avez ajouté il y a moins d'une minute. Vérifiez l'orthographe dans **Sites web autorisés à intégrer vos pages** par rapport à l'adresse dans la barre d'adresse de votre navigateur, attendez une minute, puis rechargez. Vérifiez aussi que votre page se charge en `https`.
- **Le cadre n'est vide que dans votre outil de création de site.** Certains outils affichent le HTML collé dans un cadre à eux, servi depuis un domaine différent de celui de votre site. Si l'intégration fonctionne sur votre page publiée mais pas dans l'outil, ou pas du tout, essayez d'ajouter aussi à votre liste le domaine depuis lequel l'outil sert ce cadre.
- **Le cadre ne se redimensionne pas, ou il a sa propre barre de défilement.** Votre outil de création de site a supprimé le script, de sorte que le cadre reste à sa hauteur de départ. Utilisez un bloc qui autorise les scripts, ou modifiez le nombre `height` dans le code pour l'adapter à votre page.
- **Le cadre est vide et votre site public est désactivé.** Listez au moins un site web. Voir [Si votre site public est désactivé](#if-your-public-website-is-disabled).
- **Un formulaire affiche un lien de connexion.** Le formulaire est **Restreint**. Changez **Accès au formulaire** en **Public** dans les paramètres du formulaire pour permettre aux visiteurs de le remplir depuis l'intégration.
- **Il n'y a pas de lien Code d'intégration sur un formulaire.** Seuls les formulaires Autonomes en ont un, et les formulaires archivés n'en ont pas.

## Articles connexes {#related-articles}

- [Gérer les pages](./managing-pages.md) -- L'écran Pages du site web, y compris l'interrupteur **Désactiver le site public**
- [Configuration des dons en ligne](../donations/online-giving-setup.md) -- Liens de dons, fonds préremplis et dons récurrents
- [Créer des formulaires](../forms/creating-forms.md) -- Créer des formulaires Autonomes et les partager
- [Calendrier personnalisé](../calendars/curated-calendar.md) -- Autres façons de partager un calendrier
