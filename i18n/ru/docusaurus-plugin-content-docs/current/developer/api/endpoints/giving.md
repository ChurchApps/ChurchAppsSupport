---
title: "Эндпоинты Giving"
description: "Справочник эндпоинтов Giving API ChurchApps: пожертвования, пакеты, фонды, кампании и обещания, шлюзы, подписки и способы оплаты, с правилами доступа и разрешений."
---

# Эндпоинты Giving

<div class="article-intro">

Модуль Giving управляет пожертвованиями, фондами, кампаниями обещаний, обработкой платежей, подписками и связанными финансовыми операциями. Он поддерживает несколько платёжных шлюзов (Stripe, PayPal), обрабатывает разовые и регулярные пожертвования, ведёт учёт пакетов пожертвований, фиксирует обещания в рамках кампаний и обрабатывает вебхуки для асинхронных платёжных событий.

</div>

**Базовый путь:** `/giving`

## Пожертвования

Базовый путь: `/giving/donations`

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Список всех пожертвований. Фильтры: `?batchId=` или `?personId=`. Donations.Enter без Donations.View может использовать `?batchId=` только для открытого пакета (`401` для закрытого или любого другого фильтра). При `?personId=` подарки в фонды, не облагаемые налогом, не возвращаются (как и в выписках о пожертвованиях), если только вызывающий с правом Donations.View не добавит `&includeNonDeductible=1` -- так делает запись человека в B1Admin. С параметрами `?startDate=&endDate=` (только для Donations.View) возвращаются пожертвования, датированные внутри диапазона (включительно); обе даты обязательны в формате `YYYY-MM-DD`, иначе `400`. Страницы выписок о пожертвованиях в B1Admin запрашивают так один календарный год вместо всей истории церкви |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Получить пожертвование по ID. Donations.Enter без Donations.View получает `401`, если пакет пожертвования не открыт |
| GET | `/my` | JWT | — | Получить пожертвования текущего пользователя |
| GET | `/my/summary?year=` | JWT | — | Сумма пожертвований текущего пользователя за год (по умолчанию текущий год): `{ year, total, count, currency, isConverted }`, суммы пересчитаны в валюту церкви. Используется для превью пожертвований на домашней странице участника |
| GET | `/summary` | JWT | Donations.ViewSummary | Сводка по пожертвованиям. Фильтры: `?startDate=&endDate=&type=`. Используйте `type=person` для разбивки по людям |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Итоги панели за период (если даты не указаны -- всё время с 2000 года до текущего момента), при необходимости по одному фонду: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Учитываются только пожертвования со статусом `complete` или без статуса. Суммы пересчитываются в валюту церкви по курсам сервера |
| GET | `/exchange-rates` | JWT | — | Валюта церкви и таблица курсов обмена сервера для неё: `{ base, rates, asOf }`. `base` -- валюта первого шлюза, иначе настройка `currency` церкви, иначе `usd`; `rates` пуст, если курсы недоступны. Курсы никогда не принимаются от клиента |
| GET | `/failed` | JWT | Donations.View | Список пожертвований со статусом `failed`, сначала новые. Каждая строка дополнена полями `gatewayMessage` (последнее сообщение об ошибке, записанное для клиента шлюза этого донора) и `canRetry` (true, если один из шлюзов церкви поддерживает повторные попытки). Повторить попытку для одного пожертвования можно через `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Создать или обновить пожертвования (пакетно). Только с Donations.Enter: и целевой пакет, и (при обновлении) текущий пакет пожертвования должны быть открыты, а подарки от шлюза (с `transactionId`) изменить нельзя; иначе `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Удалить пожертвование. Только для Donations.Enter: пожертвование должно находиться в открытом пакете и не быть подарком от шлюза, иначе `403` |

### Пример: список пожертвований по пакету

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Пример: получение сводки по пожертвованиям

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Пакеты пожертвований {#donation-batches}

Базовый путь: `/giving/donationbatches`

Удаление пакета также удаляет все пожертвования внутри пакета.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Список всех пакетов пожертвований или, с `startDate` (`YYYY-MM-DD`, иначе `400`), только тех, что датированы этой датой или позже. Donations.Enter без Donations.ViewSummary, Donations.View или Donations.Edit получает только открытые пакеты |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Получить пакет пожертвований по ID. То же правило: закрытый пакет для одного только Donations.Enter даёт `404` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Создать или обновить пакеты пожертвований. Только для Donations.Enter: обновление существующего пакета требует, чтобы он был открыт, иначе `403 { "error": "This batch is closed." }`. Поле `status` здесь игнорируется, поэтому сохранение пакета не может его открыть повторно |
| POST | `/:id/close` | JWT | Donations.Edit | Закрыть пакет: устанавливает `status` в `closed`, `closedDate` в текущее время и `closedBy` в ID вызывающего пользователя. Возвращает пакет |
| POST | `/:id/reopen` | JWT | Donations.Edit | Открыть пакет повторно: устанавливает `status` в `open` и очищает `closedDate` и `closedBy`. Возвращает пакет |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить пакет и все его пожертвования |

Каждый пакет содержит `status` (`open` или `closed`; новые и уже существующие пакеты имеют `open`), `closedDate` и `closedBy`. Donations.Edit может изменять пожертвования в любом пакете; Donations.Enter (в редакторе ролей отображается как **Enter Donations**) может только читать, добавлять, изменять или удалять пожертвования и распределение по фондам, пока их пакет открыт, и сам по себе не видит закрытых пакетов.

## Пожертвование

Базовый путь: `/giving/donate`

Обрабатывает публичный поток пожертвований, включая списания, подписки, вебхуки и расчёт комиссий, а также действия сотрудников с уже совершённым подарком: повторную попытку неудачного платежа и возврат завершённого. [Архитектура Giving](../../architecture/giving.md) описывает весь поток от начала до конца.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Получить доступные платёжные шлюзы церкви (только публичные ключи) |
| POST | `/client-token` | JWT | — | Сгенерировать клиентский токен для инициализации шлюза |
| POST | `/create-order` | JWT | — | Создать платёжный заказ (checkout в стиле PayPal) |
| POST | `/charge` | JWT | — | Провести списание разового пожертвования |
| POST | `/subscribe` | JWT | — | Создать подписку на регулярное пожертвование |
| POST | `/log` | Public | — | Записать пожертвование в журнал. Тело: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Принимать события платежей через вебхуки (Stripe, PayPal). Требуется `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Повторить неудачный платёж через шлюз. Пожертвование должно иметь статус `failed` и `transactionId`, а у церкви должен быть шлюз, поддерживающий повторные попытки (Stripe, и только для неудачных счетов по подпискам, чьи ID транзакций начинаются с `in_`). Просит шлюз оплатить счёт повторно, что списывает деньги с донора; после оплаты статус пожертвования меняется на `complete`, и ответ -- `{ success: true }`. `404`, если пожертвование не найдено; `400` с `{ error }` для любого другого отказа или повтора, который не удался |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Вернуть остаток платежа шлюза. Частичный возврат выполняется в самом шлюзе и доходит до пожертвования через вебхук (см. [Возвраты](../../architecture/giving.md#refunds)). Пожертвование должно иметь статус `complete` (или без статуса) и `transactionId`, а у церкви должен быть шлюз, поддерживающий возвраты (Stripe, для ID транзакций, начинающихся с `ch_` или `pi_`). Создаёт возврат в шлюзе, который возвращает деньги донору, затем ставит пожертвованию статус `refunded` и возвращает `{ success: true, refundId }`. `404`, если пожертвование не найдено; `400` с `{ error }` для любого другого отказа или неудачного возврата |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Повторно обработать события Stripe за диапазон дат. Тело: `{ startDate, endDate, dryRun }`. Даты старше 30-дневной истории событий Stripe заполняются из его списаний, начиная с 1 февраля 2026 года; возвращённые и оспоренные платежи приходят как `skipped` |
| POST | `/fee` | Public | — | Рассчитать комиссии за транзакцию. Тело: `{ type, provider, gatewayId, amount, currency }`. Требуется `?churchId=`. С `provider` или `gatewayId` `type: "ach"` возвращает комиссию банковского перевода (ACH), а любой другой или отсутствующий `type` — комиссию по карте; без любого из них `type` должен быть `creditCard` или `ach` |
| POST | `/captcha-verify` | Public | — | Проверить токен reCAPTCHA. Тело: `{ token, churchId? }`. Ответ человека возвращает `{ response: "human", pass }`, где `pass` -- подписанный пропуск гостевого пожертвования, действительный 10 минут (и только для `churchId`, если он передан) |
| POST | `/register-domain` | Public | — | Зарегистрировать домен сайта в Stripe-шлюзе церкви как домен способа оплаты, что нужно для платежей через кошельки, например Apple Pay, на этом хосте. Тело: `{ churchId, domain }`. Домен должен быть собственным поддоменом церкви `b1.church` или пользовательским доменом, принадлежащим церкви, иначе `400`. Возвращает `{ registered: true, created }` или `{ registered: false, reason }`, где `reason` -- `local` (localhost) или `unsupported`. Повторный вызов для той же церкви и домена в течение часа возвращает `{ registered: true, created: false }` без обращения к шлюзу. `404`, если у церкви нет Stripe-шлюза; `502`, если вызов шлюза не удался |

Вызывающий, который не вошёл в систему или чей вход ещё не принадлежит церкви, является **гостем** в денежных маршрутах.

Если API запущен с `CAPTCHA_ENFORCE=true`, вызовы от гостей к `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` и `/giving/paymentmethods/ach-setup-intent-anon` (а также гостевые платные вызовы `POST /content/registrations/register`) должны включать `captchaPass` в тело запроса, иначе возвращается 403 `Captcha verification required`. Пропуск можно использовать повторно до истечения срока, поскольку гостевой поток Stripe делает два вызова (добавление карты, затем списание). На вызовы от вошедших участников церкви это не влияет. По умолчанию `CAPTCHA_ENFORCE` равен `false`; формы гостевых пожертвований из `@churchapps/apphelper` отправляют пропуск автоматически.

Эти маршруты `/giving` также возвращают `429` после слишком большого числа попыток за час. Вызывающие с Donations.Edit освобождаются от этого ограничения, кроме `create-order`. `ach-setup-intent-anon` всегда считается попыткой гостя.

| Вызывающий | Попыток в час | Отклонённых платежей в час |
|---|---|---|
| Гость | 60 с одного IP-адреса и 600 попыток гостей на всю церковь | 15 с одного IP-адреса |
| Вошедший участник | 200 с одного входа | 15 с одного входа |

### Пример: списание пожертвования

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Пример: создание регулярной подписки

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Фонды

Базовый путь: `/giving/funds`

Просмотр фондов не требует разрешений, но `GET /` включает скрытые фонды (с `visible` равным `false`) только для вызывающих с Donations.View или Donations.Edit.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Список всех фондов |
| GET | `/:id` | JWT | — | Получить фонд по ID |
| GET | `/churchId/:churchId` | Public | — | Получить все фонды конкретной церкви (публично) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Получить сумму пожертвований по фонду: `{ fundId, totalAmount, donationCount }`. Обслуживает элемент `campaignProgress` конструктора сайтов |
| POST | `/` | JWT | Donations.Edit | Создать или обновить фонды |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить фонд |

## Распределение пожертвований по фондам

Базовый путь: `/giving/funddonations`

Отслеживает, как отдельные пожертвования распределяются по фондам.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | Список распределений по фондам. Фильтры: `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` или `?fundName=`. Дополнительно можно указать `?startDate=&endDate=` для фильтрации по дате. Donations.Enter без Donations.View может использовать `?batchId=` или `?donationId=` только для подарка в открытом пакете |
| GET | `/:id` | JWT | Donations.View | Получить распределение по фонду по ID |
| GET | `/my` | JWT | — | Получить распределения по фондам текущего пользователя |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Общая сумма, переданная одному фонду, в валюте церкви: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` обязателен (иначе `400`); фильтр по датам применяется, только если отправлены обе даты. Учитываются только пожертвования со статусом `complete` или без статуса |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Создать или обновить распределения по фондам (пакетно). Только для Donations.Enter: родительское пожертвование должно находиться в открытом пакете и не быть подарком от шлюза, иначе `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Удалить распределение по фонду. Для Donations.Enter действует то же правило открытого пакета |

## Кампании

Базовый путь: `/giving/campaigns`

Кампания -- это сбор обещаний, привязанный к одному фонду. Поля: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (необязательное), `showPublic`, `allowSelfPledge`. Прогресс сравнивает обещания с пожертвованиями: внесённая сумма -- это сумма распределений по фонду кампании за пожертвования, датированные с `startDate` по `endDate` (без ограничения, если `endDate` не задан), со статусом `complete` или без статуса, сгруппированная по человеку.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Список кампаний церкви, сортировка по дате начала, затем по названию |
| GET | `/:id` | JWT | — | Получить кампанию по ID |
| GET | `/churchId/:churchId` | Public | — | Прогресс публичных кампаний церкви: те, у которых установлен `showPublic` и `endDate` ещё не прошла. Возвращает `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` без данных по отдельным людям |
| GET | `/progress` | JWT | Donations.ViewSummary | Итоги прогресса по каждой кампании: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Одна строка на каждого человека в каждой кампании по всем кампаниям: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` -- это `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` или `nonPledged` (дал, не дав обещания). Пожертвования без человека группируются под `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Итоги прогресса по одной кампании, а также `rows` с той же разбивкой по людям (без `campaignName`). `404`, если кампания не найдена |
| POST | `/` | JWT | Donations.Edit | Создать или обновить кампании (пакетно) |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить кампанию (мягкое удаление) и безвозвратно удалить её обещания |

## Обещания

Базовый путь: `/giving/pledges`

Обещание -- это сумма, которую один человек обязуется внести в кампанию: `{ campaignId, personId, amount }`. У человека одно обещание на кампанию. Маршруты `/my` позволяют вошедшему участнику управлять собственными обещаниями.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Список обещаний. Фильтры: `?campaignId=` (только для Donations.View) или `?personId=`. Без Donations.View вызывающий должен передать собственный `personId` |
| GET | `/:id` | JWT | Donations.View | Получить обещание по ID |
| GET | `/my` | JWT | — | Обещания текущего пользователя с прогрессом: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` -- это сумма, которую он уже внёс в направлении кампании, а `status` использует те же значения, что и прогресс кампании |
| POST | `/` | JWT | Donations.Edit | Создать или обновить обещания (пакетно). Новое обещание для человека, у которого уже есть обещание в этой кампании, обновляет существующее, а не добавляет второе |
| POST | `/my` | JWT | — | Создать или изменить обещание текущего пользователя для кампании. Тело: `{ campaignId, amount }`. `amount` должен быть больше нуля, а в кампании должен быть установлен `allowSelfPledge`, иначе `400`. Существующее обещание для этой кампании обновляется |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить обещание |
| DELETE | `/my/:id` | JWT | — | Удалить одно из собственных обещаний текущего пользователя. `401`, если обещание не его или не существует |

## Шлюзы

Базовый путь: `/giving/gateways`

Управляет конфигурациями платёжных шлюзов (Stripe, PayPal и др.). Секреты шлюзов хранятся в зашифрованном виде.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Список всех шлюзов церкви |
| GET | `/:id` | JWT | Settings.Edit | Получить шлюз по ID |
| GET | `/churchId/:churchId` | Public | — | Получить шлюзы церкви (только публичные ключи) |
| GET | `/configured/:churchId` | Public | — | Проверить, настроен ли платёжный шлюз у церкви |
| POST | `/` | JWT | Settings.Edit | Создать или обновить шлюзы (шифрует ключи, создаёт вебхуки и продукты) |
| PATCH | `/:id` | JWT | Settings.Edit | Частично обновить шлюз |
| DELETE | `/:id` | JWT | Settings.Edit | Удалить шлюз (также удаляет его вебхуки) |

### Пример: проверка настройки шлюза

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Клиенты

Базовый путь: `/giving/customers`

Связывает людей с записями клиентов в платёжном шлюзе.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Список всех клиентов |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Получить клиента по ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Получить подписки клиента в платёжном шлюзе |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить клиента |

## Подписки

Базовый путь: `/giving/subscriptions`

Управляет подписками на регулярные пожертвования.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Список всех подписок |
| GET | `/:id` | JWT | Donations.ViewSummary | Получить подписку по ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Обновить подписки в платёжном шлюзе |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Приостановить регулярное пожертвование в платёжном шлюзе. Необязательный `provider` (в строке запроса или в теле) выбирает шлюз; иначе используется провайдер клиента подписки, затем любой шлюз, поддерживающий подписки. В Stripe это устанавливает `pause_collection` с поведением `void`, поэтому счета, выставленные во время паузы, аннулируются, и донор не списывается. Сохранённая запись подписки не меняется. Возвращает `{ success: true }`. `400`, если шлюз не настроен; `500` с `{ error: "Subscription pause failed" }`, если шлюз отклоняет вызов, что происходит со всеми шлюзами, кроме Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Возобновить приостановленное регулярное пожертвование (в Stripe снимает `pause_collection`, и списания продолжаются). Тот же выбор шлюза, права и ответы, что и у `/pause`, с `500` `{ error: "Subscription resume failed" }` при сбое |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Отменить подписку и удалить её из базы данных. Тело: `{ provider, reason }` |

## Фонды подписок

Базовый путь: `/giving/subscriptionfunds`

Отслеживает распределение по фондам для регулярных подписок.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Список фондов подписок. Фильтр: `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Получить фонд подписки по ID |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить фонд подписки |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Удалить все фонды подписки |

## Способы оплаты

Базовый путь: `/giving/paymentmethods`

Управляет сохранёнными способами оплаты (картами, банковскими счетами) через API платёжных шлюзов.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Получить все сохранённые способы оплаты человека (карты, банковские счета) |
| POST | `/addcard` | JWT | — | Привязать карту как способ оплаты. Тело: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Обновить данные карты. Тело: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Создать Stripe ACH SetupIntent для привязки банковского счёта. Тело: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Создать анонимный ACH SetupIntent для гостевых пожертвований. Тело: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Добавить банковский счёт по токену (устарело; используйте `ach-setup-intent`). Тело: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Обновить данные банковского счёта. Тело: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Подтвердить банковский счёт микроплатежами. Тело: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Удалить способ оплаты (карту или банковский счёт). Возвращает `409` с `code: "payment_method_in_use"`, если его еще использует активное регулярное пожертвование; сначала отмените подписку или переназначьте ее |

## Журнал событий

Базовый путь: `/giving/eventLog`

Ведёт журнал событий вебхуков платёжных шлюзов для аудита и дедупликации.

| Метод | Путь | Auth | Права | Описание |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Список всех журналов событий |
| GET | `/:id` | JWT | Donations.ViewSummary | Получить запись журнала событий по ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Получить записи журнала по типу события |
| POST | `/` | JWT | Donations.Edit | Создать или обновить записи журнала событий |
| DELETE | `/:id` | JWT | Donations.Edit | Удалить запись журнала событий |

## Связанные страницы

- [Архитектура Giving](../../architecture/giving.md) — схема шлюзов, поток пожертвований, вебхуки и восстановление после неудачных платежей
- [Эндпоинты Membership](./membership.md) — люди, церкви, группы, роли и права
- [Аутентификация и права доступа](./authentication.md) — процесс входа, JWT, OAuth, модель прав
- [Структура модулей](../module-structure.md) — организация кода
