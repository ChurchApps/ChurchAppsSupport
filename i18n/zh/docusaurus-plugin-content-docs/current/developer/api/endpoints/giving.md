---
title: "Giving 端点"
description: "ChurchApps 奉献 API 端点参考：捐款、批次、基金、募捐活动和认捐、网关、订阅和支付方式，并说明认证和权限规则。"
---

# Giving 端点

<div class="article-intro">

Giving 模块负责管理奉献、基金、募捐活动、支付处理、订阅以及相关的财务操作。它支持多种支付网关（Stripe、PayPal），处理一次性和定期奉献，追踪奉献批次，记录针对募捐活动的认捐，并为异步付款事件提供 webhook 处理。

</div>

**基础路径：** `/giving`

## 奉献

基础路径：`/giving/donations`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | 列出所有奉献。可按 `?batchId=` 或 `?personId=` 筛选。仅有 Donations.Enter 而没有 Donations.View 的调用者，只能对开放中的批次使用 `?batchId=`（对已关闭的批次或其他筛选条件返回 `401`）。使用 `?personId=` 时，不可抵税基金的奉献会被排除（与奉献报表一致），除非具有 Donations.View 权限的调用者添加 `&includeNonDeductible=1`（B1Admin 的人员记录会这样做）。改用 `?startDate=&endDate=`（仅限 Donations.View）时，返回日期在范围内（含首尾）的奉献；两个日期均为必填，格式为 `YYYY-MM-DD`，否则返回 `400`。B1Admin 的奉献报表页面以此方式请求一个自然年，而不是整个教会的全部历史 |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | 根据 ID 获取奉献。仅有 Donations.Enter 而没有 Donations.View 的调用者，除非该奉献所属批次处于开放状态，否则返回 `401` |
| GET | `/my` | JWT | — | 获取当前用户的奉献 |
| GET | `/my/summary?year=` | JWT | — | 当前用户某一年的奉献总额（默认为今年）：`{ year, total, count, currency, isConverted }`，金额已换算为教会货币。为成员主页上的奉献预览提供数据 |
| GET | `/summary` | JWT | Donations.ViewSummary | 获取奉献汇总。可按 `?startDate=&endDate=&type=` 筛选。使用 `type=person` 可按人员细分 |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | 日期范围内的仪表板总计（省略时为 2000 年至今的全部数据），可选择限定某一基金：`{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`。仅统计状态为 `complete` 或未设置的奉献。金额使用服务器的汇率换算为教会货币 |
| GET | `/exchange-rates` | JWT | — | 教会货币及服务器的汇率表：`{ base, rates, asOf }`。`base` 为第一个网关的货币，否则为教会的 `currency` 设置，再否则为 `usd`；无可用汇率时 `rates` 为空。汇率永远不接受来自客户端的值 |
| GET | `/failed` | JWT | Donations.View | 列出状态为 `failed` 的奉献，最新的在前。每行额外包含 `gatewayMessage`（为该捐款人的网关客户记录的最近一次失败信息）和 `canRetry`（教会的某个网关支持重试时为 true）。使用 `POST /giving/donate/retry/:donationId` 重试其中一笔 |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 创建或更新奉献（批次）。仅具有 Donations.Enter 时，目标批次以及（更新时）奉献当前所属的批次都必须是开放的，且网关奉献（带有 `transactionId` 的）不可更改；否则返回 `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | 删除奉献。仅具有 Donations.Enter 时：奉献必须位于开放的批次中，且不能是网关奉献，否则返回 `403` |

### 示例：按批次列出奉献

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

### 示例：获取奉献汇总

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

## 奉献批次 {#donation-batches}

基础路径：`/giving/donationbatches`

删除批次时，也会删除批次内的所有奉献。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | 列出所有奉献批次；若提供 `startDate`（`YYYY-MM-DD`，否则返回 `400`），则仅列出日期在其当天或之后的批次。仅有 Donations.Enter 而没有 Donations.ViewSummary、Donations.View 或 Donations.Edit 的调用者，只能看到开放中的批次 |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | 根据 ID 获取奉献批次。规则相同：对于仅有 Donations.Enter 的调用者，已关闭的批次返回 `404` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 创建或更新奉献批次。仅具有 Donations.Enter 时：更新已有批次需要该批次处于开放状态，否则返回 `403 { "error": "This batch is closed." }`。此处会忽略 `status`，因此保存批次无法将其重新开放 |
| POST | `/:id/close` | JWT | Donations.Edit | 关闭批次：将 `status` 设为 `closed`，`closedDate` 设为当前时间，`closedBy` 设为调用者的用户 ID。返回该批次 |
| POST | `/:id/reopen` | JWT | Donations.Edit | 重新开放批次：将 `status` 设为 `open`，并清除 `closedDate` 和 `closedBy`。返回该批次 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除批次及其所有奉献 |

每个批次都包含 `status`（`open` 或 `closed`；新建批次和已有批次均为 `open`）、`closedDate` 和 `closedBy`。Donations.Edit 可以更改任何批次中的奉献；Donations.Enter（在角色编辑器中显示为 **Enter Donations**（录入奉献））只能在批次处于开放状态时读取、添加、更改或删除奉献及基金拆分，并且仅凭该权限时看不到已关闭的批次。

## 捐献（Donate）

基础路径：`/giving/donate`

处理面向公众的捐献流程，包括扣款、订阅、webhook 和手续费计算，并提供事后对某笔奉献的工作人员操作：重试失败的付款和退款已完成的付款。[Giving 架构](../../architecture/giving.md)完整描述了整个流程。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | 获取某教会可用的支付网关（仅公钥） |
| POST | `/client-token` | JWT | — | 生成用于初始化网关的客户端令牌 |
| POST | `/create-order` | JWT | — | 创建支付订单（PayPal 风格的结账） |
| POST | `/charge` | JWT | — | 处理一次性奉献扣款 |
| POST | `/subscribe` | JWT | — | 创建定期奉献订阅 |
| POST | `/log` | Public | — | 记录一笔奉献。请求体：`{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | 接收支付 webhook 事件（Stripe、PayPal）。需要 `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | 重试失败的网关付款。奉献状态必须为 `failed` 且有 `transactionId`，并且教会需要配置支持重试的网关（Stripe，且仅适用于失败的订阅账单，其交易 ID 以 `in_` 开头）。请求网关再次支付该账单，这会向捐款人扣款；付款成功后，奉献状态设为 `complete`，响应为 `{ success: true }`。奉献不存在时返回 `404`；其他拒绝情况或重试未成功时返回 `400` 及 `{ error }` |
| POST | `/refund/:donationId` | JWT | Donations.Edit | 退还网关奉献的剩余全部金额。部分退款在网关本身完成，并通过 webhook 反映到奉献记录上（参见 [退款](../../architecture/giving.md#refunds)）。奉献状态必须为 `complete`（或未设置）且有 `transactionId`，并且教会需要配置支持退款的网关（Stripe，适用于以 `ch_` 或 `pi_` 开头的交易 ID）。在网关创建退款，款项退还给捐款人，然后将奉献状态设为 `refunded`，并返回 `{ success: true, refundId }`。奉献不存在时返回 `404`；其他拒绝情况或退款失败时返回 `400` 及 `{ error }` |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | 重放某日期范围内的 Stripe 事件。请求体：`{ startDate, endDate, dryRun }`。超出 Stripe 30 天事件历史范围的日期，将根据其收费记录补充填入，可回溯至 2026 年 2 月 1 日；已退款和有争议的付款会以 `skipped` 形式返回 |
| POST | `/fee` | 公开 | — | 计算交易手续费。请求体：`{ type, provider, gatewayId, amount, currency }`。需要 `?churchId=`。若提供 `provider` 或 `gatewayId`，则 `type: "ach"` 返回银行（ACH）手续费，其他或缺失的 `type` 返回信用卡手续费；两者均未提供时，`type` 必须为 `creditCard` 或 `ach` |
| POST | `/captcha-verify` | Public | — | 验证 reCAPTCHA 令牌。请求体：`{ token, churchId? }`。通过人机验证时返回 `{ response: "human", pass }`，其中 `pass` 是一个有效期为 10 分钟的已签名访客奉献通行证（若发送了 `churchId`，则仅对该教会有效） |
| POST | `/register-domain` | Public | — | 将网站域名注册为教会 Stripe 网关的付款方式域名，Apple Pay 等钱包付款需要在该主机上完成此注册。请求体：`{ churchId, domain }`。域名必须是教会自己的 `b1.church` 子域名，或属于该教会的自定义域名，否则返回 `400`。返回 `{ registered: true, created }`，或 `{ registered: false, reason }`，其中 `reason` 为 `local`（localhost）或 `unsupported`。同一教会和域名在一小时内重复调用时，返回 `{ registered: true, created: false }`，且不会联系网关。教会没有 Stripe 网关时返回 `404`；网关调用失败时返回 `502` |

未登录或其登录账户尚不属于任何教会的调用者，在资金相关路由上均为**访客**。

当 API 以 `CAPTCHA_ENFORCE=true` 运行时，访客调用 `/giving/donate/create-order`、`/charge`、`/subscribe`、`/giving/paymentmethods/addcard` 和 `/giving/paymentmethods/ach-setup-intent-anon`（以及访客的付费 `POST /content/registrations/register` 调用）时，请求体中必须包含该 `captchaPass`，否则将返回 403 `Captcha verification required`。由于 Stripe 访客流程会进行两次调用（先添加银行卡，再扣款），通行证在过期前可以重复使用。已登录的教会成员的调用不受影响。`CAPTCHA_ENFORCE` 默认为 `false`；`@churchapps/apphelper` 的访客奉献表单会自动发送该通行证。

这些 `/giving` 路由在一小时内尝试次数过多时也会返回 `429`。具有 Donations.Edit 的调用者豁免，但 `create-order` 除外。`ach-setup-intent-anon` 始终计为访客尝试。

| 调用者 | 每小时尝试次数 | 每小时被拒付款次数 |
|---|---|---|
| 访客 | 每个 IP 地址 60 次，且整个教会的访客尝试共 600 次 | 每个 IP 地址 15 次 |
| 已登录的会员 | 每次登录 200 次 | 每次登录 15 次 |

### 示例：处理一次性奉献扣款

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

### 示例：创建定期订阅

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

## 基金

基础路径：`/giving/funds`

查看基金无需权限，但 `GET /` 仅对具有 Donations.View 或 Donations.Edit 的调用者返回隐藏基金（`visible` 设为 `false`）。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有基金 |
| GET | `/:id` | JWT | — | 根据 ID 获取基金 |
| GET | `/churchId/:churchId` | Public | — | 获取某特定教会的所有基金（公开） |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | 获取某基金的奉献总额：`{ fundId, totalAmount, donationCount }`。为网站构建器的 `campaignProgress` 元素提供数据 |
| POST | `/` | JWT | Donations.Edit | 创建或更新基金 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除基金 |

## 基金奉献

基础路径：`/giving/funddonations`

追踪单笔奉献如何分配到各个基金。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | 列出基金奉献。可按 `?batchId=`、`?donationId=`、`?personId=`、`?fundId=` 或 `?fundName=` 筛选。可选择添加 `?startDate=&endDate=` 进行日期筛选。仅有 Donations.Enter 而没有 Donations.View 的调用者，只能对开放中的批次使用 `?batchId=` 或 `?donationId=` |
| GET | `/:id` | JWT | Donations.View | 根据 ID 获取基金奉献 |
| GET | `/my` | JWT | — | 获取当前用户的基金奉献 |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | 某一基金的捐款总额，以教会货币计：`{ totalAmount, currency, isConverted, amountsByCurrency }`。`fundId` 为必填（否则返回 `400`）；仅当同时发送两个日期时才应用日期范围。仅统计状态为 `complete` 或未设置的奉献 |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 创建或更新基金奉献（批次）。仅具有 Donations.Enter 时：所属的父级奉献必须位于开放的批次中，且不能是网关奉献，否则返回 `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | 删除基金奉献。对于 Donations.Enter，适用相同的开放批次规则 |

## 募捐活动

基础路径：`/giving/campaigns`

募捐活动是与一个基金绑定的认捐活动。字段包括：`fundId`、`name`、`description`、`goalAmount`、`startDate`、`endDate`（可选）、`showPublic` 和 `allowSelfPledge`。进度通过比较认捐与奉献得出：已捐金额为募捐活动基金在 `startDate` 至 `endDate` 期间（若无 `endDate` 则不设结束日期）的奉献总和，仅统计状态为 `complete` 或未设置的奉献，并按人员分组。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的募捐活动，按开始日期排序，再按名称排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取募捐活动 |
| GET | `/churchId/:churchId` | Public | — | 某教会公开募捐活动的进度：设置了 `showPublic` 且 `endDate` 尚未过去的活动。返回 `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`，不包含任何按人员划分的数据 |
| GET | `/progress` | JWT | Donations.ViewSummary | 所有募捐活动的进度总计：`[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | 所有募捐活动中，每个活动每人一行：`[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`。`status` 为 `notStarted`、`inProgress`、`fulfilled`、`beyondPledged` 或 `nonPledged`（未认捐但已奉献）。没有对应人员的奉献归入 `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | 某一募捐活动的进度总计，另加 `rows`，其中包含相同的按人员明细（不含 `campaignName`）。募捐活动不存在时返回 `404` |
| POST | `/` | JWT | Donations.Edit | 创建或更新募捐活动（批次） |
| DELETE | `/:id` | JWT | Donations.Edit | 删除募捐活动（软删除），并永久删除其认捐记录 |

## 认捐

基础路径：`/giving/pledges`

认捐是某人为某一募捐活动承诺的金额：`{ campaignId, personId, amount }`。每人在每个募捐活动中只能有一笔认捐。`/my` 路由允许已登录的成员管理自己的认捐。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | 列出认捐。可按 `?campaignId=`（仅限 Donations.View）或 `?personId=` 筛选。没有 Donations.View 权限时，调用者必须传入自己的 `personId` |
| GET | `/:id` | JWT | Donations.View | 根据 ID 获取认捐 |
| GET | `/my` | JWT | — | 当前用户的认捐及其进度：`[{ pledge, campaign, givenAmount, status }]`。`givenAmount` 为其已向该募捐活动奉献的金额，`status` 与募捐活动进度使用相同的值 |
| POST | `/` | JWT | Donations.Edit | 创建或更新认捐（批次）。若某人在该募捐活动中已有认捐，则新的认捐会更新现有记录，而不是新增一条 |
| POST | `/my` | JWT | — | 创建或修改当前用户对某一募捐活动的认捐。请求体：`{ campaignId, amount }`。`amount` 必须大于零，且该募捐活动须设置了 `allowSelfPledge`，否则返回 `400`。该活动已有认捐时会被更新 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除认捐 |
| DELETE | `/my/:id` | JWT | — | 删除当前用户自己的一笔认捐。认捐不属于该用户或不存在时返回 `401` |

## 网关

基础路径：`/giving/gateways`

管理支付网关配置（Stripe、PayPal 等）。网关密钥在存储时会被加密。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的所有网关 |
| GET | `/:id` | JWT | Settings.Edit | 根据 ID 获取网关 |
| GET | `/churchId/:churchId` | Public | — | 获取某教会的网关（仅公钥） |
| GET | `/configured/:churchId` | Public | — | 检查某教会是否已配置支付网关 |
| POST | `/` | JWT | Settings.Edit | 创建或更新网关（加密密钥，并配置 webhook 和产品） |
| PATCH | `/:id` | JWT | Settings.Edit | 部分更新网关 |
| DELETE | `/:id` | JWT | Settings.Edit | 删除网关（同时删除其 webhook） |

### 示例：检查网关配置

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## 客户

基础路径：`/giving/customers`

将人员与其支付网关的客户记录相关联。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | 列出所有客户 |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | 根据 ID 获取客户 |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | 获取某客户在网关中的订阅 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除客户 |

## 订阅

基础路径：`/giving/subscriptions`

管理定期奉献订阅。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | 列出所有订阅 |
| GET | `/:id` | JWT | Donations.ViewSummary | 根据 ID 获取订阅 |
| POST | `/` | JWT | Donations.Edit or own subscription | 在支付网关中更新订阅 |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | 在支付网关暂停一笔定期奉献。可选的 `provider`（查询参数或请求体）用于指定网关；否则使用该订阅客户所属的提供方，再否则使用任一支持订阅的网关。在 Stripe 上，此操作会设置行为为 `void` 的 `pause_collection`，因此暂停期间生成的账单会作废，捐款人不会被扣款。已保存的订阅记录不会更改。返回 `{ success: true }`。未配置网关时返回 `400`；网关拒绝该调用时返回 `500` 及 `{ error: "Subscription pause failed" }`（除 Stripe 外的所有网关都会如此） |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | 恢复已暂停的定期奉献（在 Stripe 上，清除 `pause_collection`，使扣款继续）。网关选择、权限和响应与 `/pause` 相同，失败时返回 `500` 及 `{ error: "Subscription resume failed" }` |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | 取消订阅并从数据库中删除。请求体：`{ provider, reason }` |

## 订阅基金

基础路径：`/giving/subscriptionfunds`

追踪定期订阅的基金分配。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | 列出订阅基金。可按 `?subscriptionId=` 筛选 |
| GET | `/:id` | JWT | Donations.ViewSummary | 根据 ID 获取订阅基金 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除订阅基金 |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | 删除某订阅的所有基金 |

## 付款方式

基础路径：`/giving/paymentmethods`

通过支付网关 API 管理已保存的付款方式（银行卡、银行账户）。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | 获取某人已保存的所有付款方式（银行卡、银行账户） |
| POST | `/addcard` | JWT | — | 绑定银行卡付款方式。请求体：`{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | 更新银行卡信息。请求体：`{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | 为绑定银行账户创建 Stripe ACH SetupIntent。请求体：`{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | 为访客奉献创建匿名 ACH SetupIntent。请求体：`{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | 通过令牌添加银行账户（已弃用；请使用 `ach-setup-intent`）。请求体：`{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | 更新银行账户信息。请求体：`{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | 通过小额测试打款验证银行账户。请求体：`{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | 删除付款方式（银行卡或银行账户）。当仍有有效的定期奉献在使用该付款方式时，返回 `409` 及 `code: "payment_method_in_use"`；请先取消或更改订阅所指向的付款方式 |

## 事件日志

基础路径：`/giving/eventLog`

追踪支付网关 webhook 事件，用于审计和去重。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | 列出所有事件日志 |
| GET | `/:id` | JWT | Donations.ViewSummary | 根据 ID 获取事件日志 |
| GET | `/type/:type` | JWT | Donations.ViewSummary | 按事件类型获取事件日志 |
| POST | `/` | JWT | Donations.Edit | 创建或更新事件日志 |
| DELETE | `/:id` | JWT | Donations.Edit | 删除事件日志 |

## 相关页面

- [Giving 架构](../../architecture/giving.md) —— 网关、奉献流程、webhook 和付款失败恢复的系统概览
- [会员端点](./membership.md) —— 人员、教会、小组、角色和权限
- [身份验证与权限](./authentication.md) —— 登录流程、JWT、OAuth、权限模型
- [模块结构](../module-structure.md) —— 代码组织模式
