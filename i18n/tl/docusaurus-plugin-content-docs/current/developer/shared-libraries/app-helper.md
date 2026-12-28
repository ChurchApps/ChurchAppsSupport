---
title: "AppHelper"
description: "Sanggunian sa @churchapps/apphelper na shared package sa Packages workspace: ang mga subpath entry point nito, aling mga app ang gumagamit ng bawat export, at mga hakbang sa lokal na dev at publishing."
---

# AppHelper

<div class="article-intro">

Nagbibigay ang package na `@churchapps/apphelper` ng mga shared React component at utility para sa lahat ng web application ng ChurchApps. Isa itong iisang package na inilalathala at naglalantad ng mga feature module sa pamamagitan ng mga subpath entry point — login, donasyon, form, markdown, at website/CMS na functionality — kasama ang isang pangunahing hanay ng mga shared component at helper.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- I-install ang **Node.js** at **Git** -- tingnan ang [Prerequisites](../setup/prerequisites.md)
- Pamilyarisin ang sarili mo sa setup at release flow ng [Packages workspace](./index.md)

</div>

## Mga Entry Point {#entry-points}

Tinutukoy ng package ang mga subpath export sa `package.json` nito, kaya maaaring i-import nang hiwalay ang bawat feature module:

| Entry point | Nilalaman |
|-------------|----------|
| `@churchapps/apphelper` | Mga pangunahing component, helper, at hook |
| `@churchapps/apphelper/login` | UI ng login at registration |
| `@churchapps/apphelper/donations` | Mga component ng giving at donasyon |
| `@churchapps/apphelper/forms` | Mga component ng pagsusumite ng form |
| `@churchapps/apphelper/markdown` | Mga markdown at HTML editor at renderer |
| `@churchapps/apphelper/website` | Mga component ng website builder at CMS |

## Sino ang Gumagamit ng Ano {#who-consumes-what}

Bago baguhin ang isang shared export, tingnan kung aling mga app ang nag-i-import nito:

| Export area | Ano ang ibinibigay | Ginagamit ng |
|---|---|---|
| Root -- mga pangunahing component at hook | `DisplayBox`, `InputBox`, `Loading`, `PageHeader`, `PersonAvatar`, `SmallButton`, `ErrorMessages`, `ExportLink`, `useMountedState`, kasama ang mga muling na-export na utility ng `@churchapps/helpers` (`ApiHelper`, `DateHelper`, `Locale`, `UserHelper`, atbp.) | B1Admin, B1App, B1Transfer, LessonsApp |
| Root -- site chrome | `SiteHeader` (nav, user menu, notification) | B1Admin, B1Transfer, LessonsApp |
| Root -- mga editor ng admin content | `ImageEditor`, `HelpIcon` | B1Admin |
| Root -- realtime plumbing | `SocketHelper`, `SubscriptionManager`, `NotificationService` | B1Admin, B1App |
| Root -- mga chat/presence store | `ConversationStore`, `PresenceStore` | B1App |
| Root -- notes at messaging UI | `Notes` (staff notes sa mga tao/task); `AddNote`, `SubscriptionToggle` (member messaging) | B1Admin (`Notes`), B1App (`AddNote`, `SubscriptionToggle`) |
| Root -- para sa Lessons | `AnalyticsHelper`, `FloatingSupport`, `SupportModal` | LessonsApp |
| `./login` | `LoginPage`, `LogoutPage` | B1Admin, B1App, B1Transfer, LessonsApp |
| `./markdown` | `MarkdownEditor`, `MarkdownPreviewLight` (shared); `MarkdownPreview`, `HtmlEditor` (pag-e-edit ng admin content) | B1Admin, B1App, LessonsApp |
| `./donations` | `MultiGatewayDonationForm`, `RecurringDonations`, `PaymentMethods`, `StripePaymentMethod`, `DonationHelper`/`getPaymentProvider` (shared); `FundDonations` (admin lamang) | B1Admin, B1App |
| `./forms` | `FormSubmissionEdit` (nagre-render ng `ConversationalForm` kapag ang `displayMode` ng form ay `conversational`) | B1Admin, B1App |
| `./website` | Core ng page-rendering na shared ng editor at renderer (`Element` + ang mga renderer bawat uri na nire-resolve sa pamamagitan ng `ElementRegistry`, `StyleHelper`, `DroppableArea`, `DraggableWrapper`, `Theme`, `YoutubeBackground`, `SectionDivider`/`parseDividerConfig`); mga widget na sakop ang buong site (`AnnouncementBanner`, `Launcher` at ang kanilang mga helper na `parse*Config`); `Animate`, `ElementBlock`, `NonAuthDonationWrapper`, `SermonElement` na ginagamit lamang ng public-facing renderer | B1Admin (editor), B1App (mga component ng editor + renderer) |

Ang B1Transfer at LessonsApp ay gumagamit lamang ng root at `login` na entry point -- ang mga subpath na `donations`, `forms`, at `website` ay eksklusibong ginagamit ng B1Admin at B1App sa ngayon.

## Pag-set Up para sa Lokal na Development {#setup-for-local-development}

Nasa [Packages](https://github.com/ChurchApps/Packages) workspace ang package na ito, kasama ng iba pang shared library:

1. I-clone ang workspace:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. I-install ang mga dependency sa root ng workspace:

   ```bash
   cd Packages && yarn install
   ```

3. Ilunsad ang Vite playground mula sa direktoryo ng package:

   ```bash
   cd apphelper && yarn dev
   ```

   Magsisimula ang playground dev server sa `http://localhost:3001`. Kopyahin muna ang `playground/dotenv.sample` sa `playground/.env` at punan ang mga kinakailangang value.

Para i-build ang package para magamit (nagko-compile sa `dist/` at kinokopya ang locale/CSS asset), patakbuhin ang `yarn workspace @churchapps/apphelper build` -- o `yarn build` sa root para i-build ang bawat package ayon sa pagkakasunod-sunod ng dependency. Para subukan ang hindi pa nailalathalang build sa loob ng app na gumagamit nito, gumamit ng pansamantalang Yarn portal -- tingnan ang [Local Development Against a Consuming App](./index.md#local-development-against-a-consuming-app).

:::tip
Ang playground ang pinakamabilis na paraan para mag-develop at subukan ang mga component ng AppHelper. Nagha-hot-reload ito sa Vite dev server para makita mo agad ang mga pagbabago.
:::

## Publishing {#publishing}

Dumadaan ang mga release sa changesets: patakbuhin ang `yarn changeset` sa root ng workspace para sa bawat pagbabago, pagkatapos `yarn publish-all` kapag handa nang i-release. Tingnan ang [Shared Libraries Overview](./index.md#releasing-with-changesets) para sa buong flow.

:::warning
Huwag kailanman tanggalin o palitan ang pangalan ng isang export hangga't hindi nailalathala ang kapalit nito at nailipat na ang bawat consumer -- i-grep ang lahat ng consuming repo bago i-merge ang isang pagtanggal.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- **[Helpers](./helpers.md)** -- Ang base utility package na ginagamit kasama ng AppHelper
- **[Web Apps](../web-apps/index.md)** -- Ang mga web application na gumagamit ng package na ito
- **[Shared Libraries Overview](./index.md)** -- Setup ng workspace, release flow, at local-link workflow
