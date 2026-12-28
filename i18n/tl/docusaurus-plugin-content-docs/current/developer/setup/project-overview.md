---
title: "Pangkalahatang-tanaw ng Proyekto"
description: "Ilista ang bawat ChurchApps repository ayon sa kategorya, kasama ang mga framework, dev port, database, at kung paano kumokonekta ang mga shared na @churchapps package sa mga ito, sa mga developer setup doc."
---

# Pangkalahatang-tanaw ng Proyekto

<div class="article-intro">

Ang ChurchApps ay binubuo ng humigit-kumulang 20 independent na repository, bawat isa ay nai-publish sa ilalim ng [ChurchApps GitHub organization](https://github.com/ChurchApps). Ibinibigay ng pahinang ito ang kumpletong listahan ng lahat ng proyekto ayon sa kategorya, kasama ang kanilang mga framework, port, at ugnayan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang [prerequisites](./prerequisites.md) para sa kategorya ng proyekto na gusto mong pagtrabahuhan

</div>

## Backend APIs

Lahat ng API ay binuo gamit ang Node.js, Express, at TypeScript, at dine-deploy sa AWS Lambda gamit ang CloudFormation template at deploy script.

| Proyekto | Layunin | Dev Port | Database |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | Core modular monolith na sumasaklaw sa membership, attendance, content, giving, messaging, at doing | 8084 | SQLite: isang file bawat simbahan, kasama ang isang shared directory |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Backend ng Lessons.church | 8090 | Iisang SQLite database |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | AI query tool na pinapatakbo ng OpenAI | -- | -- |

:::info
Ang pangunahing proyektong **Api** ay isang modular monolith. Bawat module (membership, attendance, content, giving, messaging, doing) ay may sariling mga table at naaabot sa isang subpath gaya ng `/membership` o `/giving`. Sa production, iisang Lambda function sa likod ng API Gateway ang naglilingkod sa lahat ng ito.
:::

## Web Apps

| Proyekto | Framework | Dev Port | Layunin |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | Dashboard ng administrasyon ng simbahan |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | Public-facing na app para sa miyembro ng simbahan |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Frontend ng Lessons.church |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | Utility sa pag-import/pag-export ng datos |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Static | -- | Mga static na brochure website ng simbahan |

## Mobile Apps

Lahat ng mobile app ay gumagamit ng React Native kasama ang Expo.

| Proyekto | Layunin | Mahahalagang Bersyon |
|---------|---------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | App ng check-in kiosk | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Display ng aralin para sa Android TV | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | Pag-playback ng content (kasama ang TV OS) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | Mobile remote control para sa FreeShow | Expo |

## Desktop

| Proyekto | Stack | Layunin |
|---------|-------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | Software para sa presentasyon at pagsamba |

## Shared Libraries

Ang shared code ay nai-publish sa npm sa ilalim ng scope na `@churchapps` at ginagamit bilang regular na npm dependency ng mga proyektong nasa itaas. Nasa iisang repository ang lahat ng shared package -- [Packages](https://github.com/ChurchApps/Packages) -- na pinamamahalaan bilang Yarn workspace at inilalabas gamit ang changesets.

| Package | Layunin | Ginagamit ng |
|---------|---------|--------------|
| `@churchapps/helpers` | Mga pangunahing utility at shared na TypeScript interface (DateHelper, ApiHelper, CurrencyHelper, atbp.) | Lahat ng proyekto maliban sa LessonsApi |
| `@churchapps/apihelper` | Mga utility ng Express server (auth, base controller, database access, AWS integration) | Api, AskApi |
| `@churchapps/apphelper` | React component library na may subpath module para sa login, donasyon, form, markdown, at pagbuo ng website | Lahat ng web app |
| `@churchapps/content-providers` | Abstraksyon ng third-party content provider (Lessons.church, Planning Center, Dropbox, at iba pa) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | Toolkit ng integration ng B1.church: webhook, REST client, OAuth | Mga external integration developer |
| `@churchapps/texting` | Abstraksyon ng SMS provider | Api |

Tingnan ang [Shared Libraries](../shared-libraries/index.md) para sa workspace setup at sa release workflow.

## Ugnayan ng mga Proyekto

```
Frontend Apps              Shared Libraries           Backend APIs
--------------             ----------------           ------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      AskApi
FreeShow     ──────┘
                           @churchapps/apihelper ◄────┘
```

Lahat ng frontend app ay nakadepende sa `@churchapps/helpers`. Karagdagang nakadepende ang mga web app sa mga package ng `@churchapps/apphelper`. Nakadepende ang Api at AskApi sa parehong `@churchapps/helpers` at `@churchapps/apihelper`. Walang ginagamit na shared package ang LessonsApi.

## Mga Susunod na Hakbang

- **[Environment Variables](./environment-variables.md)** -- I-configure ang iyong mga `.env` file para kumonekta sa mga API
- **[API Local Setup](../api/local-setup.md)** -- I-set up nang lokal ang backend API
