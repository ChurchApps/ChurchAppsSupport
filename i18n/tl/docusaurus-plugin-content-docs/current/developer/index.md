---
title: "Dokumentasyon para sa Developer"
description: "Hanapin ang daan sa mga developer doc ng ChurchApps: lokal na setup, gabay sa API at web app, shared library, mobile build, at deployment para sa mga open-source na proyekto."
---

# Dokumentasyon para sa Developer

<div class="article-intro">

Ang ChurchApps ay koleksyon ng humigit-kumulang 20 open-source na proyekto na sama-samang nagbibigay ng kumpletong church management platform. Sakop ng mga proyekto ang mga backend API, web application, mobile app, desktop application, at shared library — lahat ay nakasulat sa TypeScript. Ibinibigay ng seksyong ito ang lahat ng kailangan mo para mag-set up ng lokal na development environment at magsimulang mag-ambag.

</div>

## Pangkalahatang-Tanaw ng Arkitektura

Ang mga proyekto ay **independent repository** (hindi monorepo). Ang shared na code ay nilalathala sa npm sa ilalim ng `@churchapps/*` scope at ginagamit bilang regular na dependency. Ibig sabihin nito, maaari kang magtrabaho sa iisang proyekto nang hindi kinukuha ang buong ecosystem.

Mga pangunahing katangian:

- **Wika:** TypeScript sa kabuuan
- **Backend:** Node.js / Express API na dine-deploy sa AWS Lambda sa pamamagitan ng CloudFormation
- **Web:** React 19 (Vite at Next.js), Material-UI 7
- **Mobile:** React Native gamit ang Expo
- **Database:** SQLite, isang file bawat simbahan kasama ang isang shared directory

## Ano ang Sakop ng Seksyong Ito

- **[Setup](./setup/index.md)** -- Lokal na development environment, mga prerequisite, at configuration
  - [Prerequisites](./setup/prerequisites.md) -- Mga kailangang tool at software
  - [Project Overview](./setup/project-overview.md) -- Lahat ng proyekto sa isang sulyap
  - [Environment Variables](./setup/environment-variables.md) -- Pag-configure ng mga `.env` file
- **[API](./api/index.md)** -- Lokal na setup ng core API, pag-iimbak ng database, at istruktura ng module
- **[Web Apps](./web-apps/index.md)** -- Pagpapatakbo ng B1Admin, B1App, at LessonsApp nang lokal
- **[Mobile Apps](./mobile/index.md)** -- Pag-build ng B1Checkin at iba pang Expo app
- **[Shared Libraries](./shared-libraries/index.md)** -- Pagtatrabaho sa Helpers, ApiHelper, at AppHelper
- **[Deployment](./deployment/index.md)** -- Pag-deploy ng mga API, web app, at mobile app
- **[FreePlay Content Provider](./freeplay-content-provider.md)** -- Pag-integrate ng iyong library ng aralin sa FreePlay

## Komunidad at Mga Mapagkukunan

| Mapagkukunan | Link |
|----------|------|
| GitHub Organization | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Issue Tracker | [ChurchAppsSupport Issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Slack Community | [Join Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
Ang pinakamabilis na paraan para magsimulang mag-ambag ay pumili ng web app (gaya ng B1Admin), ituro ito sa mga shared **demo API**, at magsimulang gumawa ng mga pagbabago sa frontend. Walang kailangang database o API setup.
:::
