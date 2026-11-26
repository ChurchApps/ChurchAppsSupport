---
title: "Se connecter à B1.church et au portail des membres"
sidebar_label: "Se connecter"
description: "Connectez-vous à votre portail des membres B1.church avec un mot de passe, la connexion unique ou un code envoyé par courriel, utilisez les codes de double authentification, réinitialisez un mot de passe oublié et déconnectez-vous."
---

# Se connecter

<div class="article-intro">

Se connecter à B1.church vous donne accès au portail des membres, où vous pouvez voir ce qui vous attend, gérer vos groupes, faire des dons en ligne et utiliser tous les outils mis en place par votre église. Cet article explique comment vous connecter (avec un mot de passe, la connexion unique ou un code envoyé par courriel), naviguer dans votre menu utilisateur et vous déconnecter.

</div>

## Vidéo de formation {#training-video}

<YouTube id="Y5dVC9D6cLs" title="Se connecter et installer l'application B1.church" next="Mettre à jour votre profil et vos notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'un compte ChurchApps. Consultez [Premiers pas](./index.md) pour en créer un.
- Vous avez besoin de l'adresse B1.church de votre église (par exemple, `https://yourchurchname.b1.church`).

</div>

## Comment vous connecter {#how-to-log-in}

1. Rendez-vous à l'adresse B1.church de votre église (par exemple, `https://yourchurchname.b1.church`).
2. Cliquez sur le bouton **Connexion** dans le coin supérieur droit de l'en-tête. Si votre église n'a pas activé le bouton **Connexion** sur son site, accédez plutôt à `https://yourchurchname.b1.church/login`.
3. Saisissez votre **adresse courriel** et votre **mot de passe**, ou cliquez sur **Continuer avec Google** ou **Continuer avec Microsoft** lorsque la connexion unique est proposée. Si vous préférez ne pas utiliser de mot de passe, cliquez plutôt sur **Recevoir un code par courriel** (voir [Se connecter avec un code envoyé par courriel](#signing-in-with-an-emailed-code)).
4. Cliquez sur **Se connecter**.

Si vous avez activé la [connexion en deux étapes](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), l'écran suivant vous demande un code. Saisissez le code à 6 chiffres de votre application d'authentification, ou l'un de vos codes de secours, puis cliquez sur **Vérifier le code**. Le portail des membres demande le code de la même façon, sur un écran **Connexion en deux étapes** avec un bouton **Vérifier le code** (et **Retour à la connexion** si vous devez recommencer).

Après la connexion, vous serez redirigé vers la page que vous consultiez avant de cliquer sur connexion. Si vous êtes allé directement sur une page du portail des membres sans être connecté, vous y serez ramené automatiquement après la connexion.

## Se connecter depuis le portail des membres {#signing-in-from-the-member-portal}

Le portail des membres (`/mobile`) dispose de son propre écran de connexion. Appuyez sur **Se connecter** sur l'accueil, sur la page **Plus**, ou sur tout écran nécessitant un compte, saisissez votre courriel et votre mot de passe (l'icône en forme d'œil affiche ou masque ce que vous avez saisi), puis appuyez sur **Se connecter**. Vous pouvez aussi appuyer sur **Recevoir un code par courriel** pour vous connecter sans mot de passe, sur **Mot de passe oublié ?** pour réinitialiser votre mot de passe, ou sur **Créer un compte** si vous n'en avez pas encore. La connexion avec Google et Microsoft n'est proposée que sur la page de connexion du site web. Partout où un écran demande un code à 6 chiffres, celui-ci est envoyé automatiquement dès que vous avez saisi ou collé les six chiffres.

Si vous saisissez un mot de passe pour un courriel qui n'a pas de compte, le portail affiche « Nous n'avons pas trouvé de compte avec ce courriel. Voulez-vous en créer un ? » avec un bouton **S'inscrire** qui ouvre l'inscription avec votre courriel déjà rempli. Lors de l'inscription, le portail vérifie votre courriel dès que vous quittez le champ : si votre église vous a déjà enregistré, votre nom est rempli et il indique « Nous avons trouvé votre fiche à » votre église -- « Terminez l'inscription pour lier votre compte. » Si un compte existe déjà, il indique « Un compte existe déjà pour ce courriel. Veuillez plutôt vous connecter. »

## Se connecter avec un code envoyé par courriel {#signing-in-with-an-emailed-code}

Si vous ne vous souvenez plus de votre mot de passe, ou si vous ne voulez simplement pas le saisir, vous pouvez vous connecter avec un code à usage unique envoyé à votre courriel. Cela fonctionne sur la page de connexion du site web de votre église, dans le portail des membres et sur la page de connexion de B1 Admin.

1. Sur l'écran de connexion, cliquez sur **Recevoir un code par courriel**.
2. Saisissez l'adresse courriel de votre compte ChurchApps et cliquez sur **Envoyer le code** (**Envoyer le code** dans le portail des membres).
3. Consultez votre courriel pour trouver un **code à 6 chiffres** et saisissez-le.
4. Cliquez sur **Se connecter** (**Vérifier le code** dans le portail des membres). Vous êtes connecté.

Si le code n'est pas arrivé, vous pouvez en demander un autre avec **Renvoyer le code** après 30 secondes. Pour revenir à votre mot de passe, cliquez sur **Se connecter avec le mot de passe** (**Retour à la connexion** dans le portail des membres). Si vous avez activé la [connexion en deux étapes](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), vous devrez quand même saisir ensuite le code de votre application d'authentification.

:::info
Le code ne fonctionne qu'une fois et expire après 10 minutes ; après cinq tentatives erronées, vous devez en demander un nouveau. Si le code est incorrect ou expiré, un message vous l'indique. Les codes envoyés par courriel ne permettent de se connecter qu'à un compte existant ; si vous n'en avez pas encore, [créez d'abord un compte](./index.md). Pour votre sécurité, l'écran n'indique jamais si une adresse courriel possède un compte : si aucun code n'arrive, vérifiez votre dossier de courriels indésirables et l'adresse que vous avez saisie.
:::

## Rester connecté {#staying-signed-in}

Vous restez connecté sur le même navigateur ou la même application installée jusqu'à ce que vous vous déconnectiez, même si vous ne venez pas pendant un certain temps — votre session est conservée pendant environ 30 jours d'inactivité. Une seule connexion vous maintient également connecté lorsque vous passez du site web de votre église au portail des membres (`/mobile`), de sorte que vous n'avez pas à vous reconnecter à chaque endroit.

## Accéder au portail des membres {#accessing-the-member-portal}

Une fois connecté, vous pouvez accéder au portail des membres en cliquant sur votre **nom** dans le coin supérieur droit de la page et en sélectionnant **Portail des membres** dans le menu. Le portail des membres regroupe tous vos outils personnels de l'église, y compris votre [tableau de bord d'accueil](./navigating.md), votre [page Moi](./me-page.md), vos [groupes](../groups/index.md), vos [dons](../giving/index.md), et plus encore.

## Votre menu utilisateur {#your-user-menu}

Après la connexion, votre nom apparaît sous forme de pastille dans le coin supérieur droit. Cliquez dessus pour ouvrir un menu avec les options suivantes :

- **Portail des membres** -- Accédez à votre tableau de bord personnel du portail des membres.
- **Modifier le profil** -- Ouvre deux choix supplémentaires : **Modifier le compte** (votre courriel de connexion, votre mot de passe et vos paramètres de double authentification, dans B1 Admin) et **Modifier le profil d'église** (votre profil dans l'[annuaire](../community/member-directory.md) du portail des membres).
- **Déconnexion** -- Déconnectez-vous de votre compte.

## Accès administrateur {#admin-access}

Si vous êtes administrateur de l'église avec les autorisations appropriées, vous verrez également une option **Portail d'administration** dans votre menu utilisateur. En cliquant dessus, vous accédez à B1 Admin, où vous pouvez gérer les paramètres, les personnes, les groupes et le contenu de votre église.

## Mot de passe oublié {#forgot-your-password}

Si vous ne vous souvenez plus de votre mot de passe :

1. Cliquez sur **Mot de passe oublié** sur la page de connexion (dans le portail des membres, appuyez sur **Mot de passe oublié ?**).
2. Saisissez l'adresse courriel associée à votre compte ChurchApps et cliquez sur **Réinitialiser** (**Envoyer le code** dans le portail des membres).
3. Consultez votre courriel pour trouver un message contenant un **code de vérification à 6 chiffres**. Le code est valide pendant 15 minutes.
4. Saisissez le code et cliquez sur **Vérifier le code**. S'il n'est pas arrivé, vous pouvez appuyer sur **Renvoyer le code** après 30 secondes.
5. Choisissez un nouveau mot de passe (au moins 8 caractères), saisissez-le une deuxième fois pour le confirmer, puis cliquez sur **Se connecter** (**Enregistrer et se connecter** dans le portail des membres). Vous êtes connecté avec votre nouveau mot de passe.

:::tip
Si le code n'arrive pas dans les deux minutes, vérifiez votre dossier de courriels indésirables. Après cinq tentatives incorrectes, le code est verrouillé — demandez-en un nouveau depuis la page Mot de passe oublié si cela se produit.
:::

## Se déconnecter {#logging-out}

Pour vous déconnecter, cliquez sur votre **nom** dans le coin supérieur droit et sélectionnez **Déconnexion**. Vous serez déconnecté et redirigé vers le site public.
