---
title: "身份验证与权限"
description: "ChurchApps API 的 JWT 登录、登录验证码、单点登录、两步验证、OAuth 2.0 流程、API 密钥和权限模型参考，供开发者使用。"
---

# 身份验证与权限

<div class="article-intro">

ChurchApps API 使用基于 JWT 的身份验证。用户登录后会获得一个令牌，该令牌编码了其身份、教会归属和权限。本页涵盖登录流程（密码、邮件验证码、单点登录、两步验证）、权限模型、OAuth、电视应用使用的服务商中继，以及 API 密钥管理。

</div>

## 登录流程

### 标准登录

```
POST /membership/users/login
```

**Auth：** Public（公开）

接受以下三种凭据类型之一：

| 字段 | 说明 |
|-------|-------------|
| `email` + `password` | 标准的电子邮件/密码登录 |
| `jwt` | 使用现有的 JWT 重新进行身份验证 |
| `authGuid` | 一次性的身份验证 GUID，来自 `verifyCode`、邀请邮件链接，或服务器未配置邮件时的 `register` |

**响应：**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

响应中没有顶层令牌。每个 `userChurches` 条目都带有一个限定于该教会的 `jwt`；后续请求中应以 `Authorization: Bearer <jwt>` 的形式发送。`user.jwt` 仅标识用户（不包含教会和权限），每个 `apis` 条目都有自己的 `jwt`，其声明与教会令牌相同，另外还包含 `apiName`。以上所有令牌都会在 2 天后过期；此后 `user.jwt` 仍可在 30 天内作为 `jwt` 回传至该端点，以获取新的响应。

条目还可以带有 `actFor`，即该人可以代为行事的子女，格式为 `[{ id, name }]`。这仅用于决定显示内容：API 会自行检查每个请求（参见[代子女行事](./doing.md#acting-for-a-child)）。

若教会的数据在登录过程中无法读取，该教会会被排除在 `userChurches` 之外，其 ID 会列于 `unavailableChurchIds` 中。该字段与 `incompleteChurchRoleLookup`（当部分角色查询失败时为 `true`）仅在出现问题时才会出现。

该示例做了简化。每个 `church` 还包含 `archivedDate`、地址字段以及保存其标志设置的 `settings` 数组；每个小组还包含 `tags`；每项权限还包含 `contentId`；`apis` 中可能包含一个 `ReportingApi` 条目，其 `permissions` 列表为空。登录失败时返回 `401` 及 `{ "errors": ["Login failed"] }`；失败次数过多时返回 `429`。

### 两步登录 {#two-factor-sign-in}

用户可以开启基于身份验证器应用（TOTP）的两步登录。对于这些用户，使用 `email` + `password`、`authGuid` 或 SSO 登录时不会返回令牌，而是返回一个挑战：

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

挑战令牌的有效期为 5 分钟。请将其连同验证码一并回传至同一端点：

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` 可以是当前的 6 位身份验证器验证码，也可以是用户十个一次性备用代码之一。错误的验证码返回 `Invalid code`，且对每个账号的重复失败会进行速率限制。使用 `jwt` 重新登录时永远不会要求验证，因此现有会话可以继续刷新。登录响应不会说明是否开启了两步登录；已登录用户可通过下文的 `GET /status` 读取该信息。

以下端点用于管理两步登录。前四个操作针对已登录用户自己的账号；重置操作供服务器管理员使用。

基础路径：`/membership/users/mfa`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | 调用者本人的状态：`{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | 开始（或重新开始）设置；返回用于二维码的 `{ secret, otpauthUrl }`。在 `/enable` 成功之前不会强制执行任何规则。若两步登录已开启则返回 400 |
| POST | `/enable` | JWT | — | 请求体：`{ code }`，即 `/setup` 所返回密钥的当前身份验证器验证码。开启两步登录，并仅返回一次 `{ backupCodes }`。验证码错误（`Invalid code`）或没有待处理的设置（`Start setup again`）时返回 400；15 分钟内输错 10 次后返回 429 |
| POST | `/disable` | JWT | — | 请求体：`{ code }`（身份验证器验证码或备用代码）。关闭两步登录，并返回 `{ enabled: false }`。`Invalid code` 时返回 400；15 分钟内输错 10 次后返回 429，该次数与登录验证挑战共享同一配额 |
| POST | `/reset/:userId` | JWT | Server.Admin | 通过删除该用户的两步验证记录，为其他用户关闭两步登录。无需该用户提供验证码。返回 `{ enabled: false }` |

密钥以加密形式存储，备用代码以哈希形式存储。开启、关闭和重置操作都会写入审计日志。

### 邮件登录验证码

用户也可以不使用密码，而是通过发送到其电子邮件地址的 6 位验证码登录。验证码有效期为 10 分钟，且只能使用一次。服务器必须已配置外发邮件。

基础路径：`/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | 发送登录验证码至邮件。请求体：`{ email }`。始终返回 `{ emailed: true }`，因此响应不会泄露该地址是否有账号。新验证码会替换之前签发的所有登录或密码重置验证码。邮箱地址无效或服务器未配置邮件时返回 400；同一地址在 15 分钟内请求超过 10 次时返回 429（与 `/forgot` 共享配额） |
| POST | `/loginWithCode` | Public | — | 使用验证码登录。请求体：`{ email, code, appName? }`。返回与 `POST /login` 相同的响应；若用户开启了两步登录，则返回 `{ mfaRequired, mfaToken }` 挑战。验证码错误、过期或已使用时返回 400 `Invalid or expired code`。每个验证码允许 5 次尝试，之后即作废；同一地址在 15 分钟内失败超过 10 次时返回 429（与 `/verifyCode` 共享配额） |

同时适用每个 IP 在 15 分钟内 50 次计入的尝试次数上限，该上限与其他登录端点共享。

### 单点登录

Google 和 Microsoft 登录以浏览器重定向流程运行。只有当服务器为某服务商配置了客户端 ID 和密钥时，才会提供该服务商的登录选项。

基础路径：`/membership/users/sso`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------|-------------|
| GET | `/providers` | Public | — | 列出已配置的服务商，例如 `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | 公开 | — | 开始登录：设置一个有效期为 10 分钟的 `sso_state` Cookie，并重定向（302）到服务商的账号选择页面。`returnUrl` 为浏览器之后最终到达的地址。它必须是 `b1.church` 或其子域名上的 `https` URL，或恰好为 `https://admin.freeplay.church` 或 `https://lessons.church` 上的 URL（FreePlay Admin 和 Lessons.church；不接受其子域名），或服务器在 `SSO_ALLOWED_ORIGINS` 中列出的来源或主机；`localhost` 仅在开发服务器上被接受。对于未知或未配置的服务商，或不被允许的 `returnUrl`，返回 400 |
| GET | `/callback/:provider?code=&state=` | Public | — | 服务商将浏览器送回的地址；客户端不会直接调用它。根据 Cookie 校验已签名的 `state`（有效期为 10 分钟），验证服务商的 ID 令牌，并要求服务商已验证的电子邮件地址，然后查找具有该邮箱的用户或创建新用户。重定向（302）至 `returnUrl`，并将结果放在 URL 片段中：`#jwt=`（有效期为 10 分钟的用户令牌；可作为 `jwt` 回传至 `/membership/users/login`）、`#mfaToken=`（用户开启了两步验证时的挑战），或 `#loginError=`（错误信息）。`state` 无效或已过期时返回 400 |

### 令牌内容

教会 `jwt` 编码了以下内容：
- `id` —— 用户 ID（以及 `email`、`firstName` 和 `lastName`）
- `churchId` —— 该令牌所限定的教会
- `personId` —— 该教会中的人员记录
- `permissions` —— 用户在该教会中的权限，为一个扁平列表
- `groupIds`、`leaderGroupIds` 和 `membershipStatus` —— 人员所属的小组、所负责的小组，以及其会籍状态

### 教会选择

用户可以同时属于多个教会。登录响应中每个教会对应一个 `userChurches` 条目，每个条目都包含其权限及其自身的 `jwt`。要切换教会，客户端需发送该教会条目中的 `jwt`；客户端不会自行生成令牌。

若客户端一次只请求一个教会，拥有多个教会的使用者登录速度会更快。请在 `POST /membership/users/login` 或 `POST /membership/users/loginWithCode` 的请求体中加入以下可选字段：

| 字段 | 说明 |
|-------|-------------|
| `churchMode` | `"selected"` 仅为 `churchId` 载入权限与令牌 |
| `churchId` | 要登录的教会。若省略，则仅返回列表，供教会选择器使用 |

使用者的其他教会会以 `deferred: true` 返回，仅包含教会的 `id`、`name` 和 `subDomain`，`apis` 列表为空，且没有 `jwt`。使用某个条目前，请务必先检查 `deferred`。当使用者选择其中某个教会时，请以 `churchMode: "selected"` 及该教会的 `churchId` 将 `user.jwt` 作为 `jwt` 回传。请求使用者并不隶属的教会，不会将其加入该教会。

若不提供 `churchMode`，则会如以往一样载入每间教会。

## 用户注册

### 注册新用户

```
POST /membership/users/register
```

**Auth：** Public（公开）

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

此接口会建立一个带有随机临时密码的使用者，并发送一封有效期为 15 分钟的 6 位验证码邮件。客户端将该验证码传给 `POST /membership/users/verifyCode` 以获取 `authGuid`，然后使用 `setPasswordGuid` 设置密码（参见[密码管理](#password-management)）。响应包含新使用者以及 `mailConfigured`。当服务器未配置邮件时，不会发送验证码：响应中会有 `mailConfigured: false`，并附带一个有效期为 15 分钟、可直接使用的 `authGuid`。邮箱已有账号时返回 400 `user already exists`。注册永远不会授予服务器管理员权限；在自托管服务器上，拥有者需[从主机授予](../../deployment/docker.md#grant-server-admin-access)。

接口接受一个可选的机器人陷阱字段：`fillMs`，即表单打开的时长（毫秒）。如果 `fillMs` 为小于 2000 的数字，则不会创建账号，但接口仍会返回一个看似正常的 `200`，使机器人无法判断自己已被拒绝。省略该字段的客户端会正常注册。此接口没有蜜罐字段；`website` 值会被忽略。

同一 IP 地址每小时注册请求的上限为 20 次，超出后返回 `429`。

### 注册新教会

```
POST /membership/churches/add
```

**Auth：** JWT

注册用户后，调用此端点即可创建教会，并将该用户与之关联。

### 检查邮箱是否已有账号

登录和注册表单在选择显示哪个步骤之前，可以先询问某地址是否已属于某个用户。

基础路径：`/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | 请求体：`{ email }`。返回 `{ exists, peopleMatches }`：`exists` 表示是否有用户账号使用该地址，`peopleMatches` 始终为空数组。地址无效时返回 400；同一 IP 在 10 分钟内调用超过 60 次时返回 429 |

## 密码管理 {#password-management}

| 方法 | 路径 | 身份验证 | 说明 |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | 发送密码重置邮件。请求体：`{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | 校验密码重置或注册邮件中的 6 位验证码（有效期为 15 分钟）。请求体：`{ "email": "...", "code": "..." }`。返回 `{ "authGuid": "..." }`，有效期为 15 分钟，用于传给 `setPasswordGuid`。登录验证码在此不被接受。返回 400 `invalid code` 或 `code expired`；同一验证码第六次尝试时返回 429 `too many attempts`，并将该验证码作废；同一地址在 15 分钟内输错 10 次后返回 429（与 `loginWithCode` 共享配额） |
| POST | `/membership/users/setPasswordGuid` | Public | 使用 auth GUID 设置新密码。GUID 来自密码重置或注册验证码后的 `verifyCode`、服务器未配置邮件时的 `register` 响应，或邀请邮件中的链接。请求体：`{ "authGuid": "...", "newPassword": "..." }`；`newPassword` 至少为 6 个字符（否则返回 400）。返回 `{ "success": true, "email": "..." }` 并清除该 GUID；若 GUID 未知或已过期，则返回 `{ "success": false }`（仍为 200） |
| POST | `/membership/users/updatePassword` | JWT | 更改当前用户的密码。请求体：`{ "currentPassword": "...", "newPassword": "..." }`。两者均为必填项，且 `newPassword` 至少为 6 个字符（否则返回 400）。`currentPassword` 错误时返回 401 `Incorrect password` |

## 权限模型

权限按模块组织，并通过角色分配给用户。每项权限都有一个**内容类型（content type）**和一个**操作（action）**。

### 权限参考

| 显示分组 | 内容类型 | 操作 | 说明 |
|----------------|--------------|--------|-------------|
| **Attendance**（出勤） | Attendance | Checkin | 在礼拜中为成员签到 |
| | Attendance | Edit | 编辑出勤记录 |
| | Services | Edit | 管理礼拜和礼拜时间 |
| | Attendance | View | 查看出勤记录 |
| | Attendance | View Summary | 查看出勤汇总和报表 |
| **Donations**（奉献） | Donations | Edit | 创建和编辑奉献记录 |
| | Donations | Enter | 在仍处于开放状态的批次中添加或更改奉献；网关付款仅限 Edit |
| | Settings | Edit | 编辑奉献/付款设置 |
| | Donations | View Summary | 查看奉献汇总报表 |
| | Donations | View | 查看单笔奉献记录 |
| **People and Groups**（人员与小组） | Forms | Admin | 完整的表单管理 |
| | Forms | Edit | 编辑表单定义 |
| | Plans | Edit | 编辑服事计划 |
| | Group Members | Edit | 添加/移除小组成员 |
| | Groups | Edit | 创建和编辑小组 |
| | Households | Edit | 编辑家庭分配 |
| | People | Edit | 编辑任何人员记录 |
| | People | Edit Self | 仅编辑你自己的人员记录 |
| | Roles | Edit | 管理角色和用户分配 |
| | Group Members | View | 查看小组成员名单 |
| | People | View Members | 仅查看会员（不含访客） |
| | People | View Names | 仅查看姓名；人员搜索返回基础记录 |
| | People | View | 查看所有人员 |
| | People | View Confidential Notes | 查看某人员的保密备注 |
| | Roles | View | 查看角色和分配情况 |
| | Settings | Edit | 编辑教会设置 |
| **Content**（内容） | Content | Edit | 编辑页面、板块、元素 |
| | Settings | Edit | 编辑内容设置 |
| | StreamingServices | Edit | 管理直播服务配置 |
| | Chat | Host | 主持/管理聊天会话 |
| | Registrations | View | 查看活动报名及其付款 |
| | Registrations | Edit | 管理活动报名：类型、选项、优惠码、付款和退款 |
| | Calendars | Admin | 处理日历冲突和审批；在活动端点上可代替 Content Edit |
| **Messaging**（消息） | Texting | Send | 发送短信 |
| | Messaging | Admin | 消息管理：投递日志，以及其他人的设备和通知 |
| **Tasks**（任务） | Tasks | View | 查看工作流和卡片 |
| | Tasks | Edit | 编辑所有卡片和任务 |
| | Tasks | Admin | 管理工作流和自动化 |
| **Lessons**（课程） | Schedules | Edit | 编辑课程排期（Lessons API） |
| | Content | Edit | 编辑内容（Lessons API） |

### 权限如何检查

每个处理器都会检查自己的权限。`actionWrapper` 将调用者作为 `au` 传给处理器，处理器再以其所需的权限调用 `au.checkAccess()`：

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Require a specific permission
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...save the campuses, scoped to au.churchId
  });
}
```

没有通用的 CRUD 层：每个处理器都会针对其所需的权限调用 `checkAccess`，端点表格的权限列即显示该权限（路由不需要特定权限时为 `—`）。只有当调用者的令牌包含该内容类型和操作时，`checkAccess` 才返回 `true`；检查失败通常返回 `401` 及空的 JSON 响应体。

### 服务器管理员 {#server-admin}

`Server.Admin` 权限会授予跨所有教会的完整访问权限。该权限来自服务器管理员角色的成员资格。在自托管服务器上，拥有者需[从主机授予](../../deployment/docker.md#grant-server-admin-access)。

## 服务器管理员用户工具

用于查看用户账号以及以该用户身份登录的支持端点。除非调用者具有 `Server.Admin`，否则两者均返回 401。用户搜索（`GET /membership/users/search`）列于[会员：用户](./membership.md#users)下，两步验证重置列于[两步登录](#two-factor-sign-in)下。

基础路径：`/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | 任何用户的账号摘要：`{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`。每个教会为 `{ id, name, subDomain, viaMembership, viaRoles }`，其中两个标志表示该用户是通过用户与教会的关联记录、通过角色，还是两者同时与该教会相关联。用户不存在则返回 404 |
| GET | `/:id/impersonate` | JWT | Server.Admin | 返回 `{ jwt }`，即目标用户的用户令牌。有效期为 2 小时，过期后无法刷新。将其作为 `jwt` 回传至 `/login`，即可获得该用户的登录响应。每次调用都会连同管理员的用户 ID 和 IP 地址写入审计日志。用户不存在则返回 404 |

## OAuth 2.0

API 支持 OAuth 2.0，用于第三方集成。提供两种授权类型。

### 授权码流程

1. **授权：** `POST /membership/oauth/authorize`（需要 JWT）
   - 请求体：`{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - 对于没有密钥的公开客户端，`code_challenge` / `code_challenge_method`（PKCE，仅支持 `S256`）为必填项
   - 返回：`{ "code": "...", "state": "..." }`

2. **用授权码换取令牌：** `POST /membership/oauth/token`（Public）
   - 请求体：`{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - 若授权步骤使用了 `code_challenge`，则需发送 `code_verifier`；公开客户端省略 `client_secret`。接受 JSON 或表单编码的请求体
   - 返回：`{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **刷新令牌：** `POST /membership/oauth/token`（Public）
   - 请求体：`{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

默认情况下，访问令牌在 **7 天**后过期（`expires_in` 为 `604800` 秒）。自托管的 API 可通过 `OAUTH_ACCESS_TOKEN_SECONDS` 环境变量修改此时长。刷新令牌在 **90 天**后过期。关于刷新令牌如何轮换，参见[已连接的应用](../connected-apps.md#refresh-token)。

### 设备码流程（RFC 8628）

适用于没有浏览器的设备（电视应用、自助机）：

1. **请求设备码：** `POST /membership/oauth/device/authorize`（Public）
   - 请求体：`{ "client_id": "...", "scope": "..." }`
   - 返回：`{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` 为 6 个字母和数字，不含连字符。`verification_uri` 为服务器的 B1Admin 地址加上 `/device`，`verification_uri_complete` 则是同一地址，且验证码已预先填入

2. **用户在验证地址输入验证码**，并选择批准或拒绝

3. **轮询获取令牌：** `POST /membership/oauth/token`（Public）
   - 请求体：`{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - 在批准之前返回 `authorization_pending`，批准后返回访问令牌

### 授权和令牌端点

上述两种流程所使用的端点。错误以状态码 400 返回，响应体为 OAuth 风格的内容，例如 `{ "error": "invalid_grant" }`。

基础路径：`/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | 为已登录用户及其 JWT 中的教会签发授权码。请求体：`{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`。`redirect_uri` 必须与为该客户端注册的某一地址完全一致，`response_type` 必须为 `code`，且没有密钥的客户端必须发送 `S256` 的 `code_challenge`。返回 `{ code, state }`；该授权码只能使用一次，并于 10 分钟后过期。返回 400，错误码为 `invalid_client`、`invalid_redirect_uri`、`unsupported_response_type`、`invalid_request` 或 `access_denied`（调用者在该教会没有用户与教会的关联记录） |
| POST | `/token` | Public | — | 将授权兑换为令牌。请求体（JSON 或表单编码）包含 `client_id` 以及 `grant_type`，其值为 `authorization_code`（附带 `code`，若签发该授权码时使用了 challenge，还需附带 `code_verifier`）、`refresh_token`（附带 `refresh_token`），或 `urn:ietf:params:oauth:grant-type:device_code`（附带 `device_code`）。拥有密钥的客户端还必须发送 `client_secret`，设备授权类型除外。返回 `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`；若在设备批准时选择了计划类型，还会返回 `plan_type_id`。返回 400，错误码为 `invalid_client`、`invalid_request`、`invalid_grant` 或 `unsupported_grant_type`；在设备授权类型中，`authorization_pending` 表示继续轮询，`expired_token` 或 `access_denied` 则结束流程 |
| POST | `/device/authorize` | Public | — | 开始设备流程。请求体：`{ client_id, scope? }`；`scope` 默认为 `content offline_access`。返回 `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`：`user_code` 为 6 个字符，`expires_in` 为 900 秒，轮询 `interval` 为 5 秒。缺少 `client_id` 时返回 400 `invalid_request`；客户端未知或为自注册客户端时返回 400 `invalid_client` |

### OAuth 客户端管理

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | 列出所有 OAuth 客户端 |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | 根据 ID 获取客户端 |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | 根据客户端 ID 获取客户端（密钥已隐去） |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | 创建或更新客户端 |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | 删除客户端 |
| POST | `/membership/oauth/register` | Public | — | 为 MCP 连接器等公开客户端提供动态客户端注册（RFC 7591）。参见[已连接的应用](../connected-apps.md#dynamic-client-registration) |

### 设备批准端点

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | 获取待批准设备码的信息，供批准界面使用 |
| POST | `/membership/oauth/device/approve` | JWT | 批准设备授权。请求体：`{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | 拒绝设备授权。请求体：`{ "user_code": "..." }` |

### 已连接的应用

用户已授权的应用，在 B1Admin 的 **Settings → Developer → Connected Apps**（设置 → 开发者 → 已连接的应用）中列出。概念说明参见[已连接的应用与 OAuth](../connected-apps.md#connected-apps-user-facing)。

基础路径：`/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | 列出调用者在当前教会中自己的有效连接：`[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`。已过期的令牌会被排除，仅为保留刷新宽限期而保存的已轮换令牌同样被排除 |
| DELETE | `/connections/:id` | JWT | Settings.Edit | 根据令牌 ID 撤销调用者自己的某个连接。删除所存储的令牌，以及仍处于刷新宽限期内的任何已轮换前身令牌，使其刷新令牌无法再被使用。ID 未知时返回 404；若该令牌不属于调用者在当前教会的令牌，则返回 403 |

## 服务商中继

电视应用无法接收 OAuth 重定向，因此 API 会代为将登录中继到外部内容服务商（云盘、课程资料库）。设备创建一个中继会话，并将用户引导至服务商的登录页面，将会话的 `redirectUri` 作为重定向地址，会话代码作为 `state`，然后轮询，直到服务商回调。这些路由均不接受 B1 登录：凭据是会话代码、PKCE 验证器或服务商自身的令牌。会话有效期为 15 分钟。

基础路径：`/membership/oauth/relay`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | 创建中继会话。请求体：`{ provider, codeChallenge? }`：`provider` 为内容服务商的 ID，若设备将调用 `/exchange`，则需要 `codeChallenge`，即 PKCE S256 challenge。返回 `{ sessionCode, redirectUri, expiresIn, interval }`：一个 8 个字符的代码、提供给服务商的回调 URL、900 秒，以及 5 秒的轮询间隔。缺少 `provider` 或 challenge 格式错误时返回 400 `invalid_request` |
| GET | `/sessions/:sessionCode` | Public | — | 轮询会话。会话待处理时返回 `{ status, expiresIn }`。服务商回调之后，会返回一次 `{ status: "completed", authCode }` 并删除该会话；设备随后自行与服务商交换该授权码。代码未知或已过期时返回 404 |
| GET | `/callback?code=&state=` | Public | — | 服务商将用户浏览器重定向到的目标地址，`state` 设为会话代码。将授权码存储在待处理会话上，并显示一个 HTML 确认页面。服务商返回 `error`、参数缺失，或会话已过期或已完成时，显示 HTML 错误页面 |
| POST | `/sessions/:sessionCode/exchange` | Public | — | 在一次调用中完成轮询和交换，适用于服务器持有其客户端密钥的服务商（`onedrive`、`googledrive`）。请求体：`{ codeVerifier }`，必须与创建会话时的 `codeChallenge` 匹配。会话待处理时返回 `{ status, expiresIn }`。服务商回调之后，将删除该会话，与服务商交换授权码，并返回 `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`。会话未知或已过期返回 404；`unsupported_provider`、`invalid_request`（验证器格式错误，或会话创建时未附带 challenge）或 `invalid_grant`（验证器不匹配，或服务商拒绝了授权码）返回 400；服务商密钥未配置时返回 500 |
| POST | `/refresh` | Public | — | 为 `onedrive` 或 `googledrive` 刷新服务商令牌。请求体：`{ provider, refreshToken }`。返回 `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`；若服务商未签发新的刷新令牌，则返回所发送的那一个。返回 400，错误码为 `unsupported_provider`、`invalid_request` 或 `invalid_grant`；服务商密钥未配置时返回 500 |
| POST | `/gocurriculum/catalog` | Public | — | 加载 Go Curriculum 小组的私有目录。请求体：`{ groupId, accessToken }`，其中 `accessToken` 为用户的 Go Curriculum 令牌；返回任何内容前会先向服务商验证。缺少任一字段时返回 400 `invalid_request`；登录无效或小组未知时返回 404 `not_found`；同一 IP 在一小时内调用超过 300 次时返回 429 `too_many_requests` |

## API 密钥

用于管理教会 API 密钥（`cak_` 格式的 Bearer 令牌）的端点。密钥格式、范围目录及使用方法参见 [API 密钥](../api-keys.md)。

基础路径：`/membership/apiKeys`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | 列出教会的密钥，按最新在前排序。不包括签到站点密钥。存储的哈希值从不返回；每项包含 `id`、`name`、`prefix`、`scopes`、`lastUsedAt`、`expiresAt` 和 `createdAt`，以及该密钥绑定的 `churchId`、`personId` 和 `userId` |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`：可分配给密钥的所有范围名称 |
| POST | `/` | JWT | Settings.Edit | 创建一个绑定到调用者的用户、人员和教会的密钥。请求体：`{ name, scopes, expiresAt? }`（单个对象，而非数组）。`scopes` 为数组，或以空格或逗号分隔的字符串；留空则密钥拥有调用者的全部权限。响应为密钥记录，另加 `key`，即原始的 `cak_<prefix>.<secret>` 值，仅返回这一次。范围名称未知时返回 400；若发出请求的凭据本身受到限制，而新密钥的权限会超过它，则返回 403 |
| GET | `/stations` | JWT | Settings.Edit | 教会的签到站点：`[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | 登记签到站点，或通过发送其 `id` 重命名或修改站点。请求体：`{ id?, name, mode }`。新站点的响应包含 `key`（`b1s_<prefix>.<secret>`），仅返回这一次。名称缺失或超过 60 个字符，或模式未知时返回 400；调用者的凭据受范围限制时返回 403 |
| GET | `/station` | 站点密钥 | — | 该密钥所属的站点：`{ id, name, mode, churchId }`。其他任何凭据返回 403 |
| DELETE | `/:id` | JWT | Settings.Edit | 删除教会的某个密钥。无论该 ID 是否匹配到密钥，都返回 `{}` |

### 需要真实登录的路由 {#session-only-routes}

部分账户路由只接受来自普通 B1 登录的令牌。API 密钥或 OAuth 访问令牌无论拥有何种范围，都会收到 `403`，并返回 `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`。这些路由包括：修改显示名称、邮箱或密码；删除账户或冒充账户；设置、关闭或重置两步验证；选择或冒充教会；以及批准 OAuth 应用或设备。OAuth 令牌也无法换取登录令牌。

## 公开端点与需身份验证的端点

API 的包装函数决定身份验证要求：

- **`actionWrapper`**（及其变体 `actionWrapperAuth`）—— 用于需要 JWT 的路由。已通过身份验证的用户对象（`au`）可用，包含 `churchId`、`id` 以及权限检查。
- **`actionWrapperAnon`** —— 无需身份验证。用于登录、注册、公开内容查询以及 Webhook 接收端。

在本文档的各个端点表格中，这些分别在 Auth 列中标注为 **JWT** 和 **Public**。

## 相关页面

- [API 密钥](../api-keys.md) —— 密钥格式、范围，以及如何使用密钥
- [已连接的应用与 OAuth](../connected-apps.md) —— OAuth 客户端、授权流程、刷新令牌及撤销访问
- [MCP 服务器](../mcp.md) —— MCP 客户端的 OAuth 发现与登录
- [模块结构](../module-structure.md) —— 控制器、仓储和模型的组织方式
- [本地设置](../local-setup.md) —— 在本地运行 API 进行开发
