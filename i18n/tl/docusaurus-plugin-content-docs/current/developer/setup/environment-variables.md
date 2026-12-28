---
title: "Mga Environment Variable"
description: "I-set up ang mga .env file para sa mga proyekto ng ChurchApps, piliin ang shared demo API o lokal na API, at punan ang mga variable para sa B1 Admin, B1.church, B1 Checkin, at iba pa."
---

# Mga Environment Variable

<div class="article-intro">

Gumagamit ang bawat proyekto ng ChurchApps ng `.env` file para sa lokal na configuration. May kasamang sample file ang bawat proyekto na kokopyahin mo at ia-adjust. Tinatalakay ng pahinang ito ang mga environment variable para sa mga API, web app, at mobile app, kasama kung paano pipiliin ang pagitan ng demo at lokal na API target.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang [mga prerequisite](./prerequisites.md) para sa proyektong gusto mong gamitin
- I-clone ang project repository na gusto mong pagtrabahuhan
- Basahin ang [Project Overview](./project-overview.md) para maunawaan kung aling mga API module ang kailangan ng iyong proyekto

</div>

## Pangkalahatang Pattern

1. Hanapin ang `dotenv.sample.txt` o `.env.sample` sa root ng proyekto.
2. Kopyahin ito bilang `.env`.
3. I-edit ang mga value ayon sa kailangan.

```bash
# Halimbawa para sa proyektong may .env.sample
cp .env.sample .env

# Halimbawa para sa proyektong may dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**Huwag na huwag mag-commit ng `.env` file sa version control.** Naglalaman ang mga ito ng mga sensitibong impormasyon gaya ng database credentials, API key, at JWT secret. Kasama sa `.gitignore` ng lahat ng proyekto ng ChurchApps ang `.env`, pero siguraduhin pa rin na tama ang lahat bago mag-commit.
:::

## Pagpili ng API Target

Ang pinakamahalagang desisyon ay kung saang API ituturo ng frontend ang mga tawag nito. May dalawang opsyon:

### Opsyon 1: Demo API (Inirerekomenda para sa Frontend Development)

Gamitin ang shared demo environment. Hindi na kailangan ng lokal na API o database setup. Pinapatakbo nito ang pinakabagong code mula sa `main`, at nire-reload ang sample data nito tuwing gabi.

```bash
# Pattern ng base URL
https://api.demo.churchapps.org/{module}

# Mga halimbawang URL ng module
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
Wala na ang staging environment (`api.staging.churchapps.org`, `api.staging.lessons.church`, at mga kaugnay na host). Maaaring may staging URL pa rin ang ilang sample na `.env` file; palitan ang mga ito ng demo o lokal na value na nakalagay sa pahinang ito. Wala nang shared na non-production na Lessons API. Patakbuhin ang [LessonsApi](https://github.com/ChurchApps/LessonsApi) nang lokal (nakikinig ito sa port `8090`) kapag kailangan mo nito.
:::

### Opsyon 2: Lokal na API

Patakbuhin ang Api project sa makina mo. Gumagawa ito ng sarili nitong SQLite database, kaya walang kailangang i-install pa. Tingnan ang gabay na [API local setup](../api/local-setup.md).

```bash
# Pattern ng base URL
http://localhost:8084/{module}

# Mga halimbawang URL ng module
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## Mga Environment Variable ng API

Tumatakbo nang lokal ang core **Api** project nang walang configuration. Nakalista sa `.env.sample` ang mga opsyonal na setting. Hindi nagbabasa ng `.env` ang `yarn dev`, kaya i-export sa shell mo ang mga kailangan mo bago ito simulan. Narito ang mga pangunahing variable:

### Mga Shared na Setting

| Variable | Paglalarawan | Halimbawa |
|----------|-------------|-----------|
| `SERVER_PORT` | HTTP port para sa lokal na dev server | `8084` |
| `CORS_ORIGIN` | Mga pinapayagang CORS origin (`*` para sa lokal na dev) | `*` |

Ginagawa ng API ang JWT secret at encryption key nito sa unang pagsisimula, at iniingatan ang mga ito kasama ng datos nito. Nakaimbak sa disk ang mga na-upload na file.

### Storage ng Database {#database-storage}

Hindi nangangailangan ng anumang setting ang database para sa lokal na development. Nasa `.storage/development` sa loob ng folder ng Api ang mga file (tingnan ang [Database](../api/database.md)).

Sa server na ikaw mismo ang nagho-host, dito pinipili kung saan pupunta ang datos:

| Variable | Paglalarawan | Halimbawa |
|----------|-------------|---------|
| `API_SQLITE_HOME` | Folder para sa mga database file | `/data` |
| `API_KEYS_DIR` | Folder para sa mga nabuong key | `/keys` |

Huwag itakda ang dalawang ito para sa `yarn dev`, dahil tumatanggi itong magsimula kapag may mga ito.

:::warning
Hindi na suportado ang MySQL. Hindi magsisimula ang API habang nakatakda ang `DATABASE_URL`, alinmang `*_CONNECTION_STRING` variable, o variable na nagsisimula sa `MYSQL_`.
:::

### Mga Setting ng WebSocket

| Variable | Paglalarawan | Halimbawa |
|----------|-------------|-----------|
| `SOCKET_URL` | WebSocket URL na kokonektahan ng mga client | `ws://localhost:8084` |

Nagbabahagi ng HTTP port ang mga koneksyon ng WebSocket. Naghahanap pa rin ang mga web app ng lokal na WebSocket sa port na `8087`, kaya kapag pinatakbo mo ang isa laban sa lokal na API, ituro ito sa `8084` o hindi kokonekta ang chat at iba pang live na feature:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Mga Environment Variable ng Web App

### B1Admin (React + Vite)

Sample file: `.env.sample`

| Variable | Paglalarawan | Halimbawa (Demo) |
|----------|-------------|------------------|
| `REACT_APP_STAGE` | Pangalan ng environment | `demo` |
| `PORT` | Port ng dev server | `3101` |
| `REACT_APP_API_BASE` | Iisang base URL para sa lahat ng ChurchApps API (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` ay awtomatikong idinadagdag) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | URL ng content delivery | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google Analytics ID (opsyonal) | `UA-123456789-1` |

Para sa lokal na API development, ituro ang base URL sa lokal mong stack:

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

Sample file: `.env.sample`

| Variable | Paglalarawan | Halimbawa (Demo) |
|----------|-------------|------------------|
| `NEXT_PUBLIC_API_BASE` | Iisang base URL para sa lahat ng ChurchApps API (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` ay awtomatikong idinadagdag) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL ng content delivery | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google Analytics ID (opsyonal) | `UA-123456789-1` |

:::info
Kailangan ng Next.js ang prefix na `NEXT_PUBLIC_` para sa anumang environment variable na kailangang makita sa browser. Hindi kailangan ng prefix na ito ang mga variable na para sa server lang.
:::

### LessonsApp (Next.js)

Sample file: `dotenv.sample.txt`

| Variable | Paglalarawan | Halimbawa (Lokal na LessonsApi) |
|----------|-------------|---------------------------------|
| `STAGE` | Yugto ng environment (iwanang walang laman o gawing `dev` para sa lokal na development) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | URL ng Lessons API | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL ng content delivery | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | Base ng ChurchApps API na ginagamit sa sign-in (kinikilala lang kapag walang laman ang `STAGE` o `dev`) | `https://api.demo.churchapps.org` |

---

## Mga Environment Variable ng Mobile App

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

Sample file: `dotenv.sample.txt`

| Variable | Paglalarawan | Halimbawa |
|----------|-------------|-----------|
| `EXPO_PUBLIC_STAGE` | Pinipili kung aling set ng API ang kokonektahan ng app: `dev` (lokal na API sa `http://127.0.0.1:8084`), `staging`, `selfhost`, o walang laman para sa production | `dev` |
| `EXPO_PUBLIC_API_ROOT` | `selfhost` lamang: base address ng iyong API | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | `selfhost` lamang: base address ng mga na-upload na file | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | `selfhost` lamang: address ng B1App site ng simbahan | `https://church.example.org` |

Ang B1Checkin ay gumagamit lamang ng Membership at Attendance API module at ng URL ng content delivery; nakatakda ang kanilang mga address para sa bawat stage sa `src/helpers/EnvironmentHelper.ts`. Ang server address na inilagay sa tablet (`src/helpers/ServerHelper.ts`) ang nag-o-override sa stage.

:::info
Tanging mga variable na may prefix na `EXPO_PUBLIC_` lang ang isinasama ng Expo sa app bundle. I-restart ang dev server gamit ang `yarn start --clear` pagkatapos baguhin ang `.env`.
:::

---

## Mabilisang Sanggunian: Lokasyon ng Sample File

| Proyekto | Sample File |
|----------|-------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
