---
title: "Intégrations"
description: "Connectez B1 Admin à Slack, Discord, Zapier, Mailchimp et aux assistants IA comme Claude et ChatGPT, avec les étapes de configuration et les portées de clé API requises pour chacun."
---

# Intégrations

<div class="article-intro">

B1 s'intègre aux outils que votre équipe utilise déjà. Connectez Slack ou Discord pour les notifications du personnel, automatisez des flux de travail avec Zapier, ou posez à un assistant IA comme Claude des questions sur les données de votre église — sans payer une plateforme d'intégration distincte et sans que ChurchApps héberge quoi que ce soit de plus. Chaque intégration fonctionne sur l'infrastructure du tiers et communique avec votre église par les webhooks ou l'API REST de B1.

</div>

## Vidéo de formation {#training-video}

<YouTube id="wT3C-lFCxMc" title="Connecter des intégrations dans B1" next="Qu'est-ce que B1.church ?" nextUrl="/docs/b1-admin/introduction" />

## Ce qui est disponible {#whats-available}

| Intégration | Ce qu'elle fait | Sens | Effort de configuration |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Publie des notifications lisibles (nouvelles personnes, dons, inscriptions, …) dans un canal Slack | B1 → Slack | 2 minutes |
| **[Discord](./slack-discord.md)** | Identique, dans un canal Discord | B1 → Discord | 2 minutes |
| **[Zapier](./zapier.md)** | Utilise les événements B1 comme déclencheurs et les actions B1 dans l'une des plus de 7 000 applications de Zapier | Les deux | 5 à 10 min par Zap |
| **[Claude](./claude.md)** | Posez à Claude d'Anthropic des questions sur les données de votre église, limitées à vos autorisations — gratuit pour essayer, recommandé | Les deux | Moins de 3 minutes |
| **[ChatGPT](./chatgpt.md)** | Même principe avec ChatGPT d'OpenAI (nécessite un forfait ChatGPT payant) | Les deux | 10 minutes |
| **[Mailchimp](./services/mailchimp.md)** | Maintient une audience Mailchimp synchronisée avec vos personnes, vos groupes et vos listes enregistrées — intégré à B1 | B1 → Mailchimp | 5 minutes |
| **[Intégrer sur votre site web](../website/embedding.md)** | Affiche votre formulaire de don B1, un formulaire ou un calendrier dans un site web que vous hébergez ailleurs | B1 → votre site web | 5 minutes |
| **[Services connectés](./services/index.md)** | Recettes sélectionnées pour Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message | Variable | 5 à 10 min chacun |

## Comment choisir {#how-to-pick}

- **Vous voulez simplement une notification dans une messagerie ?** Utilisez **Slack** ou **Discord** — pas de compte tiers, pas de Zap à entretenir. Configuré entièrement dans B1Admin.
- **Vous voulez automatiser quelque chose entre plusieurs applications** (par exemple « quand quelqu'un donne, l'ajouter à ma liste Mailchimp et publier dans #dons sur Slack ») ? Utilisez **Zapier**.
- **Vous avez besoin d'une extraction de données ponctuelle ?** Utilisez les exportations CSV intégrées à B1. Le bouton **Exporter** de la page Personnes télécharge votre répertoire ou toute recherche, et **Importer/Exporter** dans les Paramètres télécharge toutes les données de votre église. Voir [Exporter des données](../people/exporting-data.md). Pour un rapport qui doit se mettre à jour selon un calendrier, faites appeler par un script l'[API REST](../../developer/api/index.md) avec une [clé API](../../developer/api/api-keys.md).
- **Vous voulez poser des questions en langage courant** (« combien de visiteurs venus pour la première fois dimanche dernier ? », « résume les dons de ce mois-ci ») ? Commencez par **[Claude](./claude.md)** — il est gratuit à essayer et se configure en moins de 3 minutes. **[ChatGPT](./chatgpt.md)** fonctionne aussi avec un forfait payant. Claude se connecte en utilisant votre compte B1 ; ChatGPT utilise une clé API B1.
- **Vous créez votre propre intégration sur mesure ?** Aucune des options ci-dessus — communiquez directement avec l'[API REST](/docs/developer/api) à l'aide d'une [clé API](/docs/developer/api/api-keys), ou abonnez un serveur que vous contrôlez aux [webhooks](/docs/developer/api/webhooks).

## Points communs {#what-they-have-in-common}

Tout se configure dans B1Admin sous **Paramètres → Développeur**, qui comporte trois onglets : **Clés API**, **Webhooks** et **Applications connectées**. [Paramètres développeur](./developer-settings.md) détaille chaque champ de ces onglets, y compris la liste des événements des webhooks, le journal des envois et les portées des clés API.

- **Slack, Discord et Mailchimp** sont des webhooks que vous créez vous-même dans l'onglet **Webhooks** (en choisissant le **Type de connecteur** correspondant). Ils n'ont pas besoin de clé API.
- **Claude** (connexion avec votre compte B1) apparaît dans l'onglet **Applications connectées**, où vous pouvez le révoquer.
- **Zapier, ChatGPT et Claude avec une clé** s'authentifient avec une **clé API B1**, créée dans l'onglet **Clés API**. La clé :

  - Est liée à la personne qui l'a créée et hérite de ses autorisations
  - Peut être restreinte à l'aide de **portées** — par exemple, un script qui ne fait que lire votre répertoire n'a besoin que de `people:read`, et non de `settings:write`
  - Peut être supprimée à tout moment, ce qui coupe instantanément l'accès de l'intégration sans rien affecter d'autre

Zapier enregistre également un [webhook](/docs/developer/api/webhooks) en votre nom lorsqu'un Zap est activé, et le supprime lorsque vous désactivez le Zap : vous ne gérez pas vous-même l'URL du webhook.

:::tip
Pour que Zapier enregistre automatiquement les webhooks, la clé API doit avoir la portée **`settings:write`** (ainsi que les portées de ressources pour tout ce que l'intégration utilise). Zapier vérifie aussi la clé auprès de la liste des webhooks de B1 lorsque vous la connectez ; une clé sans `settings:write` échoue donc au test de connexion, même si vos Zaps n'utilisent que des actions B1.
:::

## Coût {#cost}

ChurchApps est gratuit et open source. Slack/Discord, le [`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk) et le connecteur officiel Zapier sont également gratuits de notre côté. Les tiers peuvent facturer leurs propres plateformes (Zapier propose une offre gratuite généreuse ; Slack et Discord sont gratuits pour cet usage).

## Créer votre propre intégration {#building-your-own}

Si aucune des options ci-dessus ne convient, chaque surface de B1 est ouverte :

- **[API REST](/docs/developer/api)** — appelez B1 depuis n'importe quel langage avec un en-tête `Authorization: Bearer cak_…`
- **[Webhooks](/docs/developer/api/webhooks)** — abonnez un point de terminaison HTTPS public à un ou plusieurs types d'événements et recevez des charges utiles JSON signées
- **[OAuth + Applications connectées](/docs/developer/api/connected-apps)** — si vous développez un produit SaaS utilisé par de nombreuses églises

## Prochaines étapes {#next-steps}

- [Paramètres développeur](./developer-settings.md) — les onglets Clés API, Webhooks et Applications connectées, champ par champ
- [Slack et Discord](./slack-discord.md) — publier des notifications dans les messageries
- [Zapier](./zapier.md) — se connecter à plus de 7 000 applications
- [Claude](./claude.md) — interroger Claude d'Anthropic sur les données de votre église
- [ChatGPT](./chatgpt.md) — interroger ChatGPT d'OpenAI sur les données de votre église
- [Services connectés](./services/index.md) — recettes par service (Mailchimp, Donorbox, Clearstream, …)
