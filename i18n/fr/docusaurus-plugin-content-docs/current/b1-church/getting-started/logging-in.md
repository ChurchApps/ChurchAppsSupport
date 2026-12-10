---
title: "Se connecter à B1.church et au portail membre"
sidebar_label: "Se connecter"
description: "Connectez-vous à votre portail membre B1.church avec un mot de passe, une authentification unique ou un code envoyé par courriel, utilisez les codes de double authentification, réinitialisez un mot de passe oublié et déconnectez-vous."
---

# Se connecter

<div class="article-intro">

Se connecter à B1.church vous donne accès au portail membre, où vous pouvez voir ce qui vous attend, gérer vos groupes, donner en ligne et utiliser tous les outils mis en place par votre église. Cet article explique comment vous connecter (avec un mot de passe, une authentification unique ou un code envoyé par courriel), naviguer dans votre menu utilisateur et vous déconnecter.

</div>

## Vidéo de formation

<YouTube id="Y5dVC9D6cLs" title="Logging In and Installing the B1.church App" next="Updating Your Profile and Notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer d'un compte ChurchApps. Consultez [Premiers pas](./index.md) pour en créer un.
- Vous devez connaître l'adresse B1.church de votre église (par exemple, `https://nomdevotreeglise.b1.church`).

</div>

## Comment se connecter

1. Rendez-vous à l'adresse B1.church de votre église (par exemple, `https://nomdevotreeglise.b1.church`).
2. Cliquez sur le bouton **Connexion** dans le coin supérieur droit de l'en-tête. Si votre église n'a pas activé le bouton **Connexion** pour son site web, rendez-vous plutôt à l'adresse `https://nomdevotreeglise.b1.church/login`.
3. Saisissez votre **adresse courriel** et votre **mot de passe**, ou cliquez sur **Continuer avec Google** ou **Continuer avec Microsoft** lorsque l'authentification unique est proposée. Si vous préférez ne pas utiliser de mot de passe, cliquez plutôt sur **M'envoyer un code** (voir [Se connecter avec un code envoyé par courriel](#signing-in-with-an-emailed-code)).
4. Cliquez sur **Se connecter**.

Si vous avez activé la [connexion en deux étapes](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), l'écran suivant demande un code. Saisissez le code à 6 chiffres de votre application d'authentification, ou l'un de vos codes de secours, puis cliquez sur **Vérifier le code**. Le portail membre demande le code de la même façon, sur un écran **Connexion en deux étapes** avec un bouton **Vérifier le code** (et **Retour à la connexion** si vous devez recommencer).

Après la connexion, vous revenez à la page où vous étiez avant de cliquer sur connexion. Si vous êtes allé directement sur une page du portail membre sans être connecté, vous y serez automatiquement renvoyé après la connexion.

## Se connecter depuis le portail membre

Le portail membre (`/mobile`) dispose de son propre écran de connexion. Touchez **Se connecter** sur l'accueil, la page **Plus** ou tout écran nécessitant un compte, saisissez votre courriel et votre mot de passe (l'icône en forme d'œil affiche ou masque ce que vous avez tapé), puis touchez **Se connecter**. Vous pouvez aussi toucher **M'envoyer un code** pour vous connecter sans mot de passe, **Mot de passe oublié ?** pour le réinitialiser, ou **Créer un compte** si vous n'en avez pas encore. L'authentification avec Google et Microsoft n'est proposée que sur la page de connexion du site web. Partout où un écran demande un code à 6 chiffres, il se soumet automatiquement dès que vous saisissez ou collez les six chiffres.

Si vous essayez un mot de passe, demandez un code de connexion, ou demandez un code de réinitialisation de mot de passe pour une adresse courriel sans compte, le portail affiche « Nous n'avons pas trouvé de compte avec cette adresse. Voulez-vous en créer un ? » avec un bouton **S'inscrire** qui ouvre l'inscription avec votre adresse déjà saisie. Lors de l'inscription, le portail vérifie votre adresse dès que vous quittez le champ : si votre église vous a déjà enregistré, votre nom est rempli et le message indique « Nous avons trouvé votre dossier à » votre église -- « Terminez l'inscription pour lier votre compte. » Si un compte existe déjà, le message indique « Un compte existe déjà pour cette adresse. Veuillez plutôt vous connecter. »

## Se connecter avec un code envoyé par courriel {#signing-in-with-an-emailed-code}

Si vous ne vous souvenez plus de votre mot de passe, ou si vous ne voulez simplement pas le saisir, vous pouvez vous connecter avec un code à usage unique envoyé à votre adresse courriel. Cela fonctionne sur la page de connexion du site web de votre église, dans le portail membre et sur la page de connexion de B1 Admin.

1. Sur l'écran de connexion, cliquez sur **M'envoyer un code**.
2. Saisissez l'adresse courriel associée à votre compte ChurchApps et cliquez sur **Envoyer le code** (**Envoyer le code** dans le portail membre).
3. Consultez votre boîte de réception pour trouver un **code à 6 chiffres** et saisissez-le.
4. Cliquez sur **Se connecter** (**Vérifier le code** dans le portail membre). Vous êtes connecté.

Si le code n'arrive pas, vous pouvez en demander un autre avec **Renvoyer le code** après 30 secondes. Pour revenir à votre mot de passe, cliquez sur **Se connecter avec le mot de passe** (**Retour à la connexion** dans le portail membre). Si vous avez activé la [connexion en deux étapes](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), vous devrez ensuite saisir le code de votre application d'authentification.

:::info
Le code ne fonctionne qu'une fois et expire au bout de 10 minutes ; après cinq saisies incorrectes, vous devez en demander un nouveau. Si le code est erroné ou expiré, un message vous l'indique. Les codes envoyés par courriel ne permettent de se connecter qu'à un compte existant. Si l'adresse saisie n'a pas de compte, aucun code n'est envoyé et l'écran indique « Aucun compte trouvé avec cette adresse courriel. Veuillez vous inscrire pour continuer. » (dans le portail membre, vous voyez l'invitation **S'inscrire** décrite plus haut). [Créez un compte](./index.md) d'abord, ou vérifiez l'adresse saisie. Si aucun code n'arrive pour une adresse qui dispose d'un compte, vérifiez votre dossier des indésirables.
:::

## Rester connecté

Vous restez connecté sur le même navigateur ou la même application installée jusqu'à votre déconnexion, même si vous ne vous connectez pas pendant un certain temps -- votre session est conservée pendant environ 30 jours d'inactivité. Une seule connexion vous maintient aussi connecté lorsque vous passez du site web de votre église au portail membre (`/mobile`), de sorte que vous n'avez pas à vous reconnecter à chaque endroit.

## Accéder au portail membre

Une fois connecté, vous accédez au portail membre en cliquant sur votre **nom** dans le coin supérieur droit de la page et en sélectionnant **Portail membre** dans le menu. Le portail membre regroupe tous vos outils personnels d'église, y compris votre [tableau de bord d'accueil](./navigating.md), votre [page Moi](./me-page.md), vos [groupes](../groups/index.md), vos [dons](../giving/index.md), et bien plus encore.

## Votre menu utilisateur

Après la connexion, votre nom apparaît sous forme de bouton dans le coin supérieur droit. Cliquez dessus pour ouvrir un menu comportant les options suivantes :

- **Portail membre** -- Accédez à votre tableau de bord personnel du portail membre.
- **Modifier le profil** -- Affiche deux choix supplémentaires : **Modifier le compte** (votre courriel de connexion, votre mot de passe et vos paramètres de double authentification, dans B1 Admin) et **Modifier le profil d'église** (votre profil dans le [répertoire](../community/member-directory.md) du portail membre).
- **Déconnexion** -- Déconnectez-vous de votre compte.

## Accès administrateur

Si vous êtes administrateur d'église avec les autorisations appropriées, vous verrez aussi une option **Portail administrateur** dans votre menu utilisateur. Cliquer dessus vous mène à B1 Admin, où vous pouvez gérer les paramètres, les personnes, les groupes et le contenu de votre église.

## Mot de passe oublié

Si vous ne vous souvenez plus de votre mot de passe :

1. Cliquez sur **Mot de passe oublié** sur la page de connexion (dans le portail membre, touchez **Mot de passe oublié ?**).
2. Saisissez l'adresse courriel associée à votre compte ChurchApps et cliquez sur **Réinitialiser** (**Envoyer le code** dans le portail membre).
3. Consultez votre boîte de réception pour trouver un message contenant un **code de vérification à 6 chiffres**. Le code est valide pendant 15 minutes.
4. Saisissez le code et cliquez sur **Vérifier le code**. S'il n'est pas arrivé, vous pouvez toucher **Renvoyer le code** après 30 secondes.
5. Choisissez un nouveau mot de passe (au moins 8 caractères), saisissez-le une seconde fois pour confirmer, puis cliquez sur **Se connecter** (**Enregistrer et se connecter** dans le portail membre). Vous êtes connecté avec votre nouveau mot de passe.

:::tip
Si l'adresse courriel n'a pas de compte, aucun code n'est envoyé et l'écran l'indique. Si le code n'arrive pas dans les deux minutes, vérifiez votre dossier des indésirables. Après cinq tentatives incorrectes, le code est bloqué -- demandez-en un nouveau depuis la page Mot de passe oublié si cela se produit.
:::

## Se déconnecter

Pour vous déconnecter, cliquez sur votre **nom** dans le coin supérieur droit et sélectionnez **Déconnexion**. Vous serez déconnecté et renvoyé vers le site public.
