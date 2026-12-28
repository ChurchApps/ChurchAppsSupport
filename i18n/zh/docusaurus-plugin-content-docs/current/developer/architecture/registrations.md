---
title: "活动报名"
description: "活动报名在 B1 Admin 和 B1App 中的工作方式：参与者类型、定金、付费附加项、折扣码、网关与线下付款、退款、候补名单递补以及取消。"
---

# 活动报名

<div class="article-intro">

原生活动报名功能位于内容模块中，并且自付费报名版本推出后，具备完整的商业功能：带价格的参与者类型、带价格的附加选项、折扣码、通过教会现有的奉献网关收款，以及由状态驱动的候补名单。资金通道有意复用奉献技术栈——报名控制器通过与[奉献](./giving.md)中描述的相同的 `GatewayService` / `IGatewayProvider` 抽象进行扣款，因此内容模块中不包含任何卡片数据或网关 SDK 相关的知识。本页梳理了数据模型、定价与容量规则，以及报名、付款、退款、候补名单和取消的流程。

</div>

## 概览

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App（成员门户）              │            │ Api —— content 模块                         │
│  报名向导 ·                    │   HTTPS    │  RegistrationController                     │
│  我的报名                      │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper（服务端定价）      │
│ B1Admin（工作人员）             │            │  RegistrationHelper（邮件）                  │
│  活动报名设置                   │            └───────────────┬─────────────────────────────┘
│  · 名单 · CSV 导出              │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ 共享网关抽象（giving）                        │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

整个技术栈遵循三条规则：

1. **价格由服务端决定。** 客户端提交类型 ID、选项 ID 和数量；`RegistrationPricingHelper.computeTotal()` 在服务端计算总额，优惠券在扣款时会重新校验。客户端提交的金额永远不被信任。
2. **容量在插入时原子性地强制执行。** 每一次受容量限制的插入，都将计数直接放入 `INSERT … SELECT … FROM dual WHERE …` 语句本身，因此两个同时进行的报名不可能都抢到最后一个名额。活动容量按**人数**计算，而非报名数。计数由状态（`pending`/`confirmed`）推导得出，从不单独存储。
3. **付款走奉献通道。** `RegistrationController` 使用教会配置的网关调用共享的 `GatewayService.processCharge`——与奉献使用相同的服务商抽象、令牌化模型和 SCA 处理。

## 数据模型（`Api/src/modules/content`）

模型位于 `models/Registration.ts`；数据表映射位于 `db/DatabaseTypes.ts`；每张数据表在 `repositories/` 下都有一个对应的仓储。

| 数据表 | 含义 | 关键字段 |
|-------|---------|-----------|
| `registrations` | 一条报名（某活动的一个家庭/团体） | eventId、personId、householdId、**status**（`pending` / `confirmed` / `waitlisted` / `cancelled`）、totalAmount、amountPaid、couponId、waitlistNotifiedDate、registeredDate、cancelledDate |
| `registrationMembers` | 某条报名中的一位参与者 | registrationId、personId、firstName、lastName、**registrationTypeId** |
| `registrationTypes` | 每个活动的参与者类型（例如成人 / 儿童） | eventId、name、description、**price**、**depositAmount**（可为空；结账时按每位参与者收取，替代价格）、**capacity**、minAgeYears、maxAgeYears、formId、sort、active |
| `registrationSelections` | 带价格的附加选项（例如 T 恤） | eventId、name、description、**price**、**capacity**、**maxQuantity**（每条报名的上限）、sort、active |
| `registrationSelectionChoices` | 某条报名/某位成员所选的某项附加选项的数量 | registrationId、registrationMemberId、selectionId、**quantity** |
| `registrationPayments` | 付款明细账：某条报名上每一笔资金变动对应一行 | registrationId、gatewayId、provider、transactionId、method、amount、currency、**kind**（`charge` 在线 / `payment` 工作人员记录的线下付款 / `refund` 退款）、**status**（`succeeded`，或在网关退款处理中为 `pending`）、personId |
| `registrationCoupons` | 每个活动的折扣码 | eventId、code、**discountType**（`percent` / `amount`）、**value**、startDate、endDate、**minMembers**、**maxUses**、active |

报名设置保存在 `events` 记录中：`registrationEnabled`、`capacity`、`registrationOpenDate` / `registrationCloseDate`、`formId`、`waitlistEnabled`、**`allowSelfCancel`**（bit，默认 1）、**`allowPayLater`**（bit，默认 0），以及 **`confirmationMessage`**（可为空的 VARCHAR(2000)，纯文本）。后三项于 2026 年 11 月加入，同时还有 `registrationTypes.depositAmount`（可为空的 decimal），以及活动上一个无关的自由文本 `location` 字段。

说明：

- **没有候补名单表。** 候补的团体就是 `status = 'waitlisted'` 的 `registrations` 行；整个候补生命周期就是该表上的状态转换。
- **没有存储计数器。** "已售"/"已使用"的数量（活动容量、各类型容量、各选项容量、优惠券使用次数）都通过对状态属于 `('pending','confirmed')` 的记录进行相关子查询计算得出（`RegistrationTypeRepo.loadActiveWithUsage`、`RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`）。因此，取消一条报名会释放容量，无需任何额外的记账操作。
- 价格为 decimal 栏位，在定价辅助函数内部通过 `Number()` 转换。
- **`amountPaid` 是账本的净额。** 扣款和线下付款会增加它，退款会减少它，应付余额始终为 `totalAmount − amountPaid`（`RegistrationPaymentHelper.balanceDue`）。退款从不改变 `status`。

## REST 接口

所有接口都位于 `/content/registrations` 下（`controllers/RegistrationController.ts`），由 `Permissions.registrations`（`view` / `edit`）控制访问：

| 路由 | 访问方式 | 用途 |
|-------|--------|---------|
| `POST /register` | 匿名 | 完整提交：访客、会员，或工作人员的"添加参与者"；服务端定价、容量检查、可选扣款 |
| `GET /types/event/:eventId`、`GET /selections/event/:eventId` | 公开 | 为向导提供带有推导出的 `used` / `remainingCapacity` 的类型/选项 |
| `POST /types`、`DELETE /types/:id`（`/selections`、`/coupons` 同理） | `registrations.edit` | 工作人员设置的增删改查 |
| `POST /coupons/validate` | 公开 | 向导中的优惠码即时校验 |
| `GET /coupons/event/:eventId` | 工作人员 | 带使用次数统计的优惠券 |
| `GET /event/:eventId` · `GET /event/:eventId/count` | 工作人员 · 公开 | 名单；`{ count }`，即有效报名中的人数，用于容量显示 |
| `GET /event/:eventId/household` | 已授权 | `{ personIds }`：调用者本人家庭成员中，哪些已在该活动的有效报名中（用于驱动向导中的**已报名**标记） |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | 向每位仍有欠款的有效报名人发送邮件；返回 `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | 已授权 | 我的报名、详情、付款记录 |
| `PUT /:id` | 所有者/工作人员 | 提交后的编辑——以新的原子容量检查替换参与者和选项选择（若编辑导致人数超出活动容量，则返回 409 `status: "full"`），并重新计算 `totalAmount`；从不自动扣款或退款。仅包含 `formSubmissionId` 或 `notes` 的请求体不会重新定价（由**回答问题**使用） |
| `POST /:id/pay` | 所有者/工作人员 | "完成付款"：扣除 `totalAmount − amountPaid`（候补中时返回 409），全额付清后将 `pending` 的报名确认 |
| `POST /:id/payments` | `registrations.edit` | 记录线下付款（`cash` / `check` / `other`） |
| `POST /:id/refunds` | `registrations.edit` | 记录线下退款（不调用网关） |
| `POST /payments/:paymentId/refund` | `registrations.edit` | 通过网关对在线扣款进行全额或部分退款 |
| `POST /:id/promote` | 工作人员 | 手动候补转正 |
| `POST /:id/cancel` | 所有者/工作人员 | 取消；当活动的 `allowSelfCancel` 关闭时，所有者会收到 403；触发候补自动转正 |
| `POST /:id/restore` | `registrations.edit` | 恢复已取消的报名，并重新检查容量、类型、优惠券和重复报名 |
| `DELETE /:id` | `registrations.edit` | 硬删除；若存在任何账本记录，返回 409 `registration-has-payments`；触发候补自动转正 |

**服务端会阻止重复的参与者。** `register`（非访客提交）、`PUT /:id` 和 `restore` 会对报名人以及每位关联成员的 `personId` 调用 `RegistrationRepo.loadRegisteredPersonIds`；若其中任何一人已在该活动的另一条有效报名中，则以 409 `already-registered`（并附带有问题的 `personIds`）拒绝。这同样适用于工作人员的"添加参与者"。每条新建的报名都会通过 `WebhookDispatcher` 触发 `registration.created` webhook；每次真正的取消都会触发 `registration.cancelled`（参见[取消、恢复与删除](#cancellation-restore-and-delete)）。

## 定价与优惠码

`helpers/RegistrationPricingHelper.ts` 是唯一的金额计算权威：

- `computeTotal()` 将每位参与者的类型价格，加上每项选项选择的 `价格 × 数量`，进行求和。
- `validateCoupon()` 会检查：是否启用、日期范围（`startDate`/`endDate`）、提交的团体人数是否满足 `minMembers`，以及基于状态推导出的兑换次数是否未超过 `maxUses`。
- `applyDiscount()`——`percent` 减去 `总额 × value/100`；`amount` 减去 `value`；两者结果均不低于零。
- `computeDueNow()`——结账时当天实际收取的金额：与 `computeTotal()` 的求和相同，但每个类型的价格会替换为其定金（`depositFor()` 仅在定金大于零且低于价格时才返回定金），选项仍按全价计算，并以打折后的总额为上限。`isValidDeposit()` 支持 `POST /types`，若定金小于等于零或高于价格，则以 400 拒绝。

向导会调用 `POST /coupons/validate` 以提供即时反馈，但 `register` 会在服务端重新校验并重新应用优惠券——客户端显示的总额仅供参考。

## 原子容量惯用法

每一次受容量限制的插入，都将容量检查本身放入 `INSERT` 语句中。活动容量按人数计算：每个参会人记录，再加上报名人本人（若没有任何参会人记录可能是报名人本人）（`helpers/registrationPeople.ts`，`RegistrationRepo` 中的 SQL 也采用相同规则）。参会人记录与报名在同一个 `withChurchTransaction` 中保存，因为它们构成了下一次报名时用于核对的人数。活动级别（`RegistrationRepo.atomicInsertWithCapacityCheck`）：

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

受影响行数为零即表示整个团体都放不下。已超出容量的活动会保留所有现有人员，直到人数减少之前不再接纳新人。同样的惯用法也用于保护按类型插入（`RegistrationMemberRepo.atomicInsertWithTypeCapacity`，统计与有效报名关联的成员）以及按选项数量插入（`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`，使用 `COALESCE(SUM(quantity),0) + ? <= capacity`）。如果在报名过程中某个成员或选项插入失败，控制器会通过 `deleteCascade()` 回滚部分报名，并报告哪个类型或选项已售罄。

## 付款流程 {#payment-flow}

`processRegistrationCharge`（位于控制器中）是报名唯一涉及资金的地方，它只是奉献技术栈的一个薄客户端：

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  （Stripe / PayPal / Kingdom Funding）
```

令牌化与奉献完全一致，发生在浏览器中（参见[奉献](./giving.md)）——向导复用了 apphelper 的支付 provider 注册表，因此已登录的会员可以使用已保存的银行卡付款，访客则令牌化一张新卡。控制器会镜像 `DonateController` 的服务商特殊处理（Kingdom Funding 的 `pm-{id}` 支付方式 ID，以及 Stripe 的 SCA `requires_action` 响应——这些响应会返回给客户端，且不记录付款）。扣款成功时，会写入一行 `registrationPayments`（kind 为 `charge`），增加 `amountPaid`，并确认报名。

**每笔付款只入账一次。** 收费会标记报名 ID 及其类型（`signup` 或 `balance`），并附带幂等键发送。随后 `RegistrationCreditHelper.credit` 会按 `transactionId` 认领一条账本记录，因此无论结账响应还是网关 webhook 先到达，只有其中一方会为报名入账，另一方不做任何操作。对于需要 3-D Secure 验证、或浏览器过早关闭的付款，也正是通过这一机制完成报名。未完成的认领若超过 2 分钟，可由其他请求接管。

`pay` 在收费期间会保留一个占位：第二次尝试会收到 409 错误（“Another payment on this registration is in progress”），已在其他地方使用过的付款同样会被以 409 拒绝。币种始终取自教会的网关，而从不取自请求。

两个入口都走相同的代码路径：`register`（报名时付款）和 `pay`（支付余额 / 完成候补）。在报名时，`register` 收取的是 `computeDueNow()` 而非全额，因此含定金类型的报名会在仍有余额未付的情况下确认；之后 `pay` 会收取剩余的余额。

`register` 在以下三种情况下会跳过扣款，并将报名保存为 `pending`，`amountPaid = 0`，全部金额作为待付余额：

- **工作人员"添加参与者"。** 请求体携带的 `personId` 不是调用者本人，没有 `guestInfo`，并且调用者在该教会中拥有 `registrations.edit` 权限。该人员必须存在（否则返回 404），绕过家庭成员过滤，并且不会扣款。
- **没有网关。** 教会没有奉献网关（由 `gateway.loadAll` 检查 `hasGateway`）。B1App 的付款步骤会显示 **Register and Pay Later**（报名并稍后付款），而不是银行卡表单。
- **稍后付款。** 请求体发送 `payLater: true`，且活动的 `allowPayLater` 已开启。若存在网关但 `allowPayLater` 关闭，则 `payLater` 会以 400 被拒绝。仅当 `allowPayLater` 开启时，B1App 才会在银行卡表单旁显示 **Register and Pay Later** 按钮。

失败的收费会计入 `AnonymousRateLimiter`（每小时 15 次，教会会员按每次登录计算，访客按每个 IP 地址计算）。超过限制后，`register` 会回滚新报名并返回 429，而 `/:id/pay` 对没有 `registrations.edit` 的任何人都返回 429。以其他教会身份登录的调用者按访客计算，且只有调用者自己拥有或刚刚输入的付款方式才能被收费。

访客（没有 `au.id`，或已登录其他教会）的付费报名必须携带来自 `POST /giving/donate/captcha-verify` 的 `captchaPass`。`CaptchaPass.verify`（现位于 `shared/helpers`）会在扣款前立即运行，因此候补和免费报名不受影响。当 `CAPTCHA_ENFORCE=true` 且通行证缺失或无效时，新建的报名会通过 `deleteCascade()` 回滚，并返回 403。B1App 的 `RegistrationPaymentForm` 会向访客显示 reCAPTCHA 复选框，并在保存银行卡和提交报名时一并发送通行证。

## 线下付款与退款

工作人员在结账流程之外的资金变动，通过三个 `registrations.edit` 路由完成。`RegistrationPaymentHelper` 负责计算，使控制器与 B1Admin 的 `registrationCommerce.ts` 对允许的操作保持一致。

- **线下付款**（`POST /:id/payments`，请求体为 `{ amount, method, checkNumber? }`）。`method` 为 `cash`、`check` 或 `other`；支票号码保存在 `transactionId` 中。金额必须为正数，最多两位小数，且不得超过应付余额（超额付款从不记录）。对 `cancelled` 和 `waitlisted` 的报名会被拒绝。会写入一行 `kind: "payment"`，并应用 `statusAfterPayment()`，因此 `pending` 的报名在全额付清后会变为 `confirmed`。
- **线下退款**（`POST /:id/refunds`）。请求体相同；上限为 `amountPaid`；写入一行 `kind: "refund"`，不调用网关。
- **网关退款**（`POST /payments/:paymentId/refund`，请求体为 `{ amount }`）。仅适用于在线扣款（`isGatewayPayment`：不是退款，具有 `provider` 和 `transactionId`，且状态为成功）。金额上限由 `refundableForPayment()` 决定：即扣款金额减去同一 `transactionId` 之前已退的金额，且不超过净 `amountPaid`。控制器会为该服务商找到教会的网关，且该网关支持 `GatewayService.supportsRefund()`，原子地预留一行 `pending` 退款记录（`reservePendingRefund`，同时在 15 分钟内阻止第二笔处理中的退款），然后调用奉献所用的同一 `GatewayService.refundDonation` 路径，传入金额以及幂等键 `registration-refund-{rowId}`。失败时删除预留的行，不记录任何内容；成功时将该行标记为 `succeeded`，并通过比较并设置（`updatePaidIfUnchanged`）重试来降低 `amountPaid`。

三种操作都会将 60 秒内重复提交的相同记录视为重复提交（409），通过比较并设置更新 `amountPaid`，并返回报名及其刷新后的付款记录。退款从不改变 `status`。奉献 webhook 的 `charge.refunded` 处理程序从不写入 `registrationPayments`，因此报名退款不会被记录两次。

## 邮件与余额提醒

`RegistrationHelper` 通过 `TransactionalEmailHelper` 发送所有报名相关邮件：

- **确认邮件**（`sendConfirmationEmail`）在报名时发送，包括候补报名。当活动设有 `confirmationMessage` 时，`confirmationMessageHtml()` 会将其经过 HTML 转义后追加，并将换行转换为 `<br>`，但候补报名除外。在匿名的公开活动响应中不包含该消息。
- **余额提醒**（`sendBalanceReminderEmail`）由 `POST /event/:eventId/balance-reminders` 发送。收件人为具有 `personId` 且余额为正数的 `pending` 或 `confirmed` 报名；人员的邮箱通过会员网关加载，没有邮箱的人员会被跳过。邮件会列出教会货币单位下的总额、已付金额和余额，并链接到"我的报名"（教会 B1 网站上的 `/mobile/registrations`）。系统不会记录提醒已发送；响应为 `{ sent }`。
- **取消邮件**（`sendCancellationEmail`）在取消时发送，**候补空位通知**在转正时发送（见下文）。

## 取消、恢复与删除 {#cancellation-restore-and-delete}

- **取消**（`POST /:id/cancel`）。由报名人或拥有 `registrations.edit` 权限的工作人员执行；当活动的 `allowSelfCancel` 为 `false` 时，报名人会收到 403。已取消的行会返回 400，因此状态转换只会发生一次：状态变为 `cancelled`，设置 `cancelledDate`，通过 `WebhookDispatcher` 触发 `registration.cancelled`（其结构与 `registration.created` 相同，同时在 `EventTriggerHelper` 中作为工作流触发器“Event · Registration Cancelled”提供），发送取消邮件，并将候补报名转入空出的名额。付款记录会被保留。
- **恢复**（`POST /:id/restore`，需要 `registrations.edit`）。仅限从 `cancelled` 状态恢复。依次检查：报名中的任何人是否已在另一条有效报名中（409 `already-registered`）；通过 `RegistrationRepo.restoreWithCapacityCheck` 检查活动容量，这是一个与插入惯用法相同风格的原子更新（409 `event-full`）；然后检查各类型容量和优惠券的 `maxUses`，若任一项已超出，则撤销恢复并返回 409 `type-full` 或 `coupon-max-uses`。若仍有余额未付，恢复后的状态为 `pending`，否则为 `confirmed`，并清除 `cancelledDate`。恢复操作不会触发转正，也不发送邮件。
- **删除**（`DELETE /:id`，需要 `registrations.edit`）。若报名存在任何 `registrationPayments` 记录，则以 409 `registration-has-payments` 拒绝，以确保账本永远不会被抹除；工作人员应改为取消。否则执行 `deleteCascade()` 并进行候补转正。

## 候补名单生命周期

当活动容纳不下整个团体、且活动的 `waitlistEnabled` 标志开启时，`register` 会将该团体保存为 `waitlisted`（跳过容量检查），并发送标注为候补名额的常规确认邮件。候补转正发生在 `cancel`、`delete`、移除人员的编辑操作，以及工作人员的 `promote` 接口上，这些操作最终都汇入 `RegistrationRepo.promoteFromWaitlist`，它会选取等待时间最长且能放下的报名，并以原子方式将其翻转。取消、删除以及移除人员的编辑操作，会持续转正候补，直到转入的人数与离开的人数一样多为止：

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

`status='waitlisted'` 的守卫条件确保并发的转正不会重复转正同一行，而容量子查询则保证转正不会导致超售。转正的记录会落在 `pending` 而非 `confirmed` 状态，因为可能仍有余额未付；`RegistrationHelper.sendWaitlistAvailabilityEmail` 会通知报名人其名额已空出，并且当 `totalAmount − amountPaid > 0` 时，附上指向教会 B1 `/mobile/registrations` 页面（我的报名）的链接，该链接由 `B1AppRoot` 和教会子域名构建。付款（或无余额）后即确认报名。

:::info
仅提高容量并不会自动转正——工作人员需要在提高容量后，使用名单中的"转正（Promote）"操作。取消和删除操作则会自动转正。
:::

## 客户端界面

- **B1App 向导** —— 同一个 hook `B1App/src/components/registration/useEventRegistration.ts` 同时驱动网站组件（`components/registration/EventRegister.tsx`）和移动端门户页面（`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`），步骤依次为 `info → members → selections → questions → payment → confirm`（中间的步骤仅在活动设有选项、附加了表单或总额不为零时才会显示）。对于已登录用户，该 hook 会调用 `GET /event/:eventId/household`，并标记已报名的家庭成员（这些成员无法再被勾选，若用户本人已报名，信息步骤也会拒绝继续）。勾选家庭成员时，会根据其出生日期预先选中第一个年龄范围（`minAgeYears`/`maxAgeYears`）符合的类型；没有年龄范围的类型从不会被自动选中。信息和成员步骤会显示每种参与者类型的选择器，并附带实时剩余容量和售罄状态。该 hook 还会使用与服务端相同的定金规则计算 `dueNow`。付款步骤（`RegistrationPaymentForm.tsx`）会显示订单摘要；当 `dueNow` 低于总额时，还会显示**今日应付**和**稍后应付余额**，以及优惠码输入框；对于已登录会员，会通过 apphelper 的 provider 注册表显示已保存的支付方式，访客则令牌化一张新卡；银行卡按 `dueNow` 收费。当活动的 `allowPayLater` 开启时，**Register and Pay Later** 按钮会以 `payLater: true` 提交。**报名（Registrations）**移动端页面（`screens/RegistrationsPage.tsx`）即"我的报名"：显示状态、待付余额、完成付款（`POST /:id/pay`）、编辑（`PUT /:id`——联系人、成员类型、选项数量）、**回答问题**（当活动设有 `formId` 且报名没有 `formSubmissionId` 时显示；先保存提交内容，再通过仅携带 `formSubmissionId` 的 `PUT` 将其关联），以及取消（当活动的 `allowSelfCancel` 为 `false` 时隐藏）。
- **B1Admin 设置** —— `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` 包含活动级别的开关（Enable Waitlist、`allowSelfCancel`、`allowPayLater`）以及确认消息（Confirmation Message），还有参与者类型（含定金和最小/最大年龄）、选项和优惠码（`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`）的折叠面板，全部通过 `/types`、`/selections`、`/coupons` 路由进行增删改查。`CopyRegistrationSetupDialog.tsx` 会将另一个可报名活动的容量、候补标志、标签和表单复制到本活动，并将其类型、选项和优惠码作为新行提交，跳过名称（或代码）在此已存在的项目；整个过程完全在客户端进行，只调用现有路由。
- **B1Admin 名单** —— `B1Admin/src/registrations/RegistrationDetailsPage.tsx`：每位参与者的类型列、已付/总额列（附余额标签）、每种类型的人数标签、客户端筛选标签（状态、类型、待付余额、未回答），以及取消 / 恢复 / 删除 / 转正行操作、**发送余额提醒**，并可将筛选后的行导出为 CSV，内容包括参与者类型、选项、已付/总额/余额以及问题答案。`RegistrationDetailDialog.tsx` 从 `GET /:id` 显示账本，通过 `PUT /:id` 编辑成员和选项数量，并打开 `RegistrationPaymentDialog.tsx` 以进行**记录付款**、**记录退款**，以及对每笔扣款进行**退款**（经网关）。这些操作在客户端会根据 `Registrations Edit` 权限进行控制，与服务端保持一致。`RegistrationsPage.tsx` 在客户端将活动列表划分为即将举行和已结束两部分（若周期性活动的 RRULE 还有更晚的日期，则仍归入即将举行）。

跨模块查询（解析或创建访客人员、加载教会以发送邮件）都通过 `getMembershipModuleGateway()` 进行——内容模块从不直接读取会员数据表。

## 相关页面

- [奉献](./giving.md) —— 本功能复用的网关抽象、provider 注册表和令牌化模型
- [内容端点](../api/endpoints/content.md) —— 内容模块的 REST 接口
- [Webhooks](../api/webhooks.md) —— `registration.created` 和 `registration.cancelled` 事件
- [模块结构](../api/module-structure.md) —— 内容模块在服务端的组织方式
