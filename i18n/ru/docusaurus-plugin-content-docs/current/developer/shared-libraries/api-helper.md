---
title: "API Helper"
description: "Справочник по @churchapps/apihelper для Express API ChurchApps в рабочей области Packages: локальная сборка, тесты через Yarn portal, публикация changesets."
---

# API Helper

<div class="article-intro">

Пакет `@churchapps/apihelper` предоставляет серверные утилиты для Express.js API ChurchApps. В него входят базовый класс контроллера, аутентификация JWT, утилиты для баз данных и интеграции с AWS.

</div>

<div class="prereqs">
<h4>Перед началом работы</h4>

- Установите **Node.js** и **Git** — см. [Требования](../setup/prerequisites.md)
- Ознакомьтесь с настройкой [рабочей области Packages](./index.md) и процессом выпуска
- Этот пакет зависит от [`@churchapps/helpers`](./helpers.md) (как peer-зависимость) и реэкспортирует его

</div>

## Что входит в состав

- **CustomBaseController** — базовый класс для контроллеров API, построенный на `inversify-express-utils`
- **Auth** — аутентификация JWT через `CustomAuthProvider`, `AuthenticatedUser` и `Principal`
- **Утилиты для баз данных** — `DB.query` / `DB.queryOne` и класс `Pool` для управления подключениями MySQL, а также `MySqlHelper` и `DBCreator` для настройки схемы. Api хранит данные в SQLite и не использует их. Начиная с 2.0.0, `mysql2` является необязательной peer-зависимостью: приложение, которое использует `Pool`, `DB` или `DBCreator`, должно добавить `mysql2` в свои зависимости, иначе `Pool.initPool()` выдаёт ошибку, которая об этом сообщает
- **Интеграции с AWS** — `AwsHelper` для хранения файлов в S3 и чтения из SSM Parameter Store
- **Email** — `EmailHelper`, поддерживающий транспорты SES и SMTP
- **Загрузка конфигурации** — `EnvironmentBase` читает строки подключения и секреты из переменных окружения или Parameter Store
- **Логирование** — `LoggingHelper` пишет одну строку JSON на сообщение в stdout. В Lambda строки попадают в собственную группу логов CloudWatch функции; до 2.0.0 они шли в отдельную группу `<appName>_<appEnv>`
- **Прочее** — `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Настройка для локальной разработки

Этот пакет находится в рабочей области [Packages](https://github.com/ChurchApps/Packages) вместе с другими общими библиотеками:

1. Клонируйте рабочую область:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Установите зависимости в корне рабочей области:

   ```bash
   cd Packages && yarn install
   ```

3. Соберите пакет (компилирует TypeScript в `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   Или выполните `yarn build` в корне, чтобы собрать все пакеты в порядке зависимостей.

Чтобы проверить изменения внутри использующего их API, используйте временный Yarn portal — см. [Локальная разработка с использующим приложением](./index.md#local-development-against-a-consuming-app).

## Публикация

Выпуски проходят через changesets: при каждом изменении выполняйте `yarn changeset` в корне рабочей области, а когда всё готово к выпуску, — `yarn publish-all`. Полный процесс описан в [обзоре общих библиотек](./index.md#releasing-with-changesets).

:::info
Основной Api и AskApi зависят от этого пакета (AskApi всё ещё использует более старую версию 0.x). LessonsApi больше его не использует и хранит собственные небольшие вспомогательные функции в `src/shared/` и `src/http/`. Перед публикацией проверяйте изменения на основном Api локально.
:::

## Связанные статьи

- **[Helpers](./helpers.md)** — базовый пакет утилит, от которого зависит этот пакет
- **[Структура модуля](../api/module-structure.md)** — как контроллеры и промежуточное ПО аутентификации используются в модулях API
- **[Локальная настройка API](../api/local-setup.md)** — настройка API для локальной разработки
