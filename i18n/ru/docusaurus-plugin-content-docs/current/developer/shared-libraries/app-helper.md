---
title: "AppHelper"
description: "Справочник по общему пакету @churchapps/apphelper в рабочей области Packages: его точки входа по подпутям, какие приложения использует каждый экспорт, а также шаги локальной разработки и публикации."
---

# AppHelper

<div class="article-intro">

Пакет `@churchapps/apphelper` предоставляет общие React-компоненты и утилиты для всех веб-приложений ChurchApps. Это один опубликованный пакет, который открывает функциональные модули через точки входа по подпутям — вход в систему, пожертвования, формы, markdown и функции сайта/CMS — наряду с основным набором общих компонентов и вспомогательных функций.

</div>

<div class="prereqs">
<h4>Перед началом</h4>

- Установите **Node.js** и **Git** -- см. [Требования](../setup/prerequisites.md)
- Ознакомьтесь с настройкой и процессом выпуска [рабочей области Packages](./index.md)

</div>

## Точки входа {#entry-points}

Пакет задаёт экспорты по подпутям в своём `package.json`, поэтому каждый функциональный модуль можно импортировать отдельно:

| Точка входа | Содержимое |
|-------------|----------|
| `@churchapps/apphelper` | Основные компоненты, вспомогательные функции и хуки |
| `@churchapps/apphelper/login` | Интерфейс входа и регистрации |
| `@churchapps/apphelper/donations` | Компоненты пожертвований |
| `@churchapps/apphelper/forms` | Компоненты отправки форм |
| `@churchapps/apphelper/markdown` | Редакторы и отображение Markdown и HTML |
| `@churchapps/apphelper/website` | Компоненты конструктора сайтов и CMS |

## Кто что использует {#who-consumes-what}

Перед изменением общего экспорта проверьте, какие приложения его импортируют:

| Область экспорта | Что предоставляет | Используется в |
|---|---|---|
| Root -- основные компоненты и хуки | `DisplayBox`, `InputBox`, `Loading`, `PageHeader`, `PersonAvatar`, `SmallButton`, `ErrorMessages`, `ExportLink`, `useMountedState`, а также повторно экспортируемые утилиты `@churchapps/helpers` (`ApiHelper`, `DateHelper`, `Locale`, `UserHelper` и др.) | B1Admin, B1App, B1Transfer, LessonsApp |
| Root -- оболочка сайта | `SiteHeader` (навигация, меню пользователя, уведомления) | B1Admin, B1Transfer, LessonsApp |
| Root -- редакторы контента администратора | `ImageEditor`, `HelpIcon` | B1Admin |
| Root -- инфраструктура реального времени | `SocketHelper`, `SubscriptionManager`, `NotificationService` | B1Admin, B1App |
| Root -- хранилища чата и присутствия | `ConversationStore`, `PresenceStore` | B1App |
| Root -- интерфейс заметок и сообщений | `Notes` (служебные заметки о людях и задачах); `AddNote`, `SubscriptionToggle` (сообщения участников) | B1Admin (`Notes`), B1App (`AddNote`, `SubscriptionToggle`) |
| Root -- специфичное для Lessons | `AnalyticsHelper`, `FloatingSupport`, `SupportModal` | LessonsApp |
| `./login` | `LoginPage`, `LogoutPage` | B1Admin, B1App, B1Transfer, LessonsApp |
| `./markdown` | `MarkdownEditor`, `MarkdownPreviewLight` (общие); `MarkdownPreview`, `HtmlEditor` (редактирование контента администратором) | B1Admin, B1App, LessonsApp |
| `./donations` | `MultiGatewayDonationForm`, `RecurringDonations`, `PaymentMethods`, `StripePaymentMethod`, `DonationHelper`/`getPaymentProvider` (общие); `FundDonations` (только для администратора) | B1Admin, B1App |
| `./forms` | `FormSubmissionEdit` (отображает `ConversationalForm`, когда `displayMode` формы равен `conversational`) | B1Admin, B1App |
| `./website` | Основа отображения страниц, общая для редактора и рендерера (`Element` и рендереры по типам, которые выбирает `ElementRegistry`, а также `StyleHelper`, `DroppableArea`, `DraggableWrapper`, `Theme`, `YoutubeBackground`, `SectionDivider`/`parseDividerConfig`); общесайтовые виджеты (`AnnouncementBanner`, `Launcher` и их вспомогательные функции `parse*Config`); `Animate`, `ElementBlock`, `NonAuthDonationWrapper`, `SermonElement`, которые использует только публичный рендерер | B1Admin (редактор), B1App (компоненты редактора и рендерер) |

B1Transfer и LessonsApp используют только корневую точку входа и `login` -- подпути `donations`, `forms` и `website` сегодня используются исключительно B1Admin и B1App.

## Настройка для локальной разработки {#setup-for-local-development}

Этот пакет находится в [рабочей области Packages](https://github.com/ChurchApps/Packages) вместе с другими общими библиотеками:

1. Клонируйте рабочую область:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Установите зависимости в корне рабочей области:

   ```bash
   cd Packages && yarn install
   ```

3. Запустите Vite-песочницу из каталога пакета:

   ```bash
   cd apphelper && yarn dev
   ```

   Сервер разработки песочницы стартует по адресу `http://localhost:3001`. Сначала скопируйте `playground/dotenv.sample` в `playground/.env` и заполните нужные значения.

Чтобы собрать пакет для использования (компилирует в `dist/` и копирует ассеты локали и CSS), выполните `yarn workspace @churchapps/apphelper build` -- или `yarn build` в корне, чтобы собрать все пакеты в порядке зависимостей. Чтобы проверить неопубликованную сборку внутри использующего её приложения, используйте временный Yarn portal -- см. [Локальная разработка с использующим приложением](./index.md#local-development-against-a-consuming-app).

:::tip
Песочница — самый быстрый способ разрабатывать и тестировать компоненты AppHelper. Она горячо перезагружает сервер разработки Vite, поэтому вы видите изменения сразу.
:::

## Публикация {#publishing}

Выпуски проходят через changesets: выполните `yarn changeset` в корне рабочей области для каждого изменения, а затем `yarn publish-all`, когда будете готовы к выпуску. Полный процесс см. в [обзоре общих библиотек](./index.md#releasing-with-changesets).

:::warning
Никогда не удаляйте и не переименовывайте экспорт, пока замена не опубликована и каждый потребитель не перенесён на неё. Перед слиянием удаления найдите все использования во всех репозиториях, которые подключают пакет.
:::

## Связанные статьи {#related-articles}

- **[Helpers](./helpers.md)** -- Базовый пакет утилит, который используется вместе с AppHelper
- **[Веб-приложения](../web-apps/index.md)** -- Веб-приложения, которые используют этот пакет
- **[Обзор общих библиотек](./index.md)** -- Настройка рабочей области, процесс выпуска и процесс локальных ссылок
