---
title: "端点参考"
description: "按模块查找所有 ChurchApps API 端点，查看每条路由的 HTTP 方法、路径、认证和权限，并在调用 API 之前了解批量保存和错误处理约定。"
---

# 端点参考

<div class="article-intro">

本节记录了 ChurchApps API 暴露的所有 REST 端点。每个模块页面列出了每个路由的 HTTP 方法、路径、认证要求和所需权限。

</div>

## 基础 URL

| 环境 | URL |
|-------------|-----|
| 本地开发 | `http://localhost:8084` |
| 生产环境 | `https://api.churchapps.org` |

[Lessons API](./lessons.md) 是一个独立的服务，拥有自己的基础 URL（`https://api.lessons.church`）；它接受相同的 JWT。

## 请求约定

- **Content-Type：** 所有请求和响应体使用 `application/json`
- **多租户：** 每个认证请求都限定到从 JWT 令牌中提取的 `churchId` — 你不需要在 URL 中传递 `churchId`
- **批量保存：** 大多数 `POST` 端点接受**对象数组**。API 将在单次调用中插入新记录（无 `id` 字段）和更新现有记录（有 `id` 字段）
- **ID：** 实体 ID 为 API 生成的 11 个字符的字符串（字母、数字、`-` 和 `_`）。创建记录时不要传 `id`；更新记录时传入 `id`

### 示例：批量保存

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

第一个对象被创建（新建）；第二个被更新（有 `id`）。

## 响应格式

成功的响应返回 JSON — 单个对象或数组。错误响应使用标准 HTTP 状态码：

| 状态码 | 含义 |
|------|---------|
| `200` | 成功 |
| `400` | 请求错误（验证错误） |
| `401` | 未授权（缺少/无效令牌或权限不足） |
| `404` | 未找到 |
| `500` | 服务器错误 |

验证错误返回：

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## 如何阅读端点表

每个模块页面按控制器组织端点。表格使用以下列：

| 列 | 描述 |
|--------|-------------|
| **方法** | HTTP 方法（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`） |
| **路径** | 相对于控制器基础路径的路由路径 |
| **认证** | **JWT** = 需要请求头 `Authorization` 中的 Bearer 令牌（登录 JWT、OAuth 访问令牌或 [API 密钥](../api-keys.md)），**公开** = 无需认证，**内部** = 服务器间路由，由共享密钥而非用户令牌保护 |
| **权限** | 所需权限（如 `People.Edit`）。`—` 表示任何已认证用户 |
| **描述** | 端点的功能说明 |

大多数资源遵循相同的四路由结构：`GET /`（列出全部）、`GET /:id`（按 ID 获取）、`POST /`（以批次方式创建或更新）和 `DELETE /:id`（删除）。每个路由在各自的控制器中声明，因此不同资源的权限可能不同；各模块页面会逐一列出每个路由及其执行的权限检查。

## 报表模块

报表模块的工作方式与其他模块不同。它不使用数据库支持的资源，而是从 API 随附的 JSON 文件中加载报表定义，并执行其中的参数化 SQL 查询。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | 按键名加载报表定义（显示名称、参数、查询和输出）。`keyName` 只能包含字母、数字、`_` 和 `-`（否则返回 400）。没有对应键名的报表返回 404 |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | 运行报表并返回 `{ displayName, description, outputs, table }`，其中 `table` 为结果行。调用者缺少报表所需权限时返回 401，没有对应键名的报表返回 404 |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | 运行小组出席下载。响应结构相同，但 `table` 为每位小组成员或已签到小组的参与者一行（`displayName`、`groupName`、`personId`、`groupId`），并为每个已记录日期的场次提供一列 `present` / `absent`（同名场次会加上 ` #2` 后缀） |

报表参数以查询字符串的值传递（如 `?startDate=2024-01-01&endDate=2024-12-31`）；未提供的参数会以空字符串传给查询。`churchId` 参数从 JWT 令牌中自动注入。

### 可用报表

| 键名 | 报表 | 权限 | 查询参数 |
|----------|--------|------------|------------------|
| `activeChurches` | 活跃教会 | Server.Admin | `startDate`、`appName` |
| `anniversaries` | 按月纪念日 | People.View | `month`、`groupId` |
| `attendanceTrend` | 出席趋势 | Attendance.View | `campusId`、`serviceId`、`serviceTimeId`、`groupId`、`groupIds`、`startDate`、`endDate` |
| `birthdays` | 按月生日 | People.View | `month`、`groupId` |
| `dailyGroupAttendance` | 小组按日出席 | Attendance.View | `campusId`、`serviceId`、`serviceTime`、`groupId` |
| `donationDashboardWeekly` | 奉献仪表板（每周） | Donations.ViewSummary | `startDate`、`endDate`、`fundId` |
| `donationDashboardMonthly` | 奉献仪表板（每月） | Donations.ViewSummary | `startDate`、`endDate`、`fundId` |
| `donationDashboardQuarterly` | 奉献仪表板（每季度） | Donations.ViewSummary | `startDate`、`endDate`、`fundId` |
| `donationSummary` | 奉献汇总 | Donations.ViewSummary | `startDate`、`endDate` |
| `groupAttendance` | 小组出席 | Attendance.View | `campusId`、`serviceId`、`startDate`、`endDate`、`peopleIds` |
| `groupAttendanceDownload` | 小组出席下载 | Attendance.View | `campusId`、`serviceId`、`startDate`、`endDate`、`groupIds`、`peopleIds` |
| `headcountTrend` | 人数趋势 | Attendance.View | `campusId`、`serviceId`、`serviceTimeId`、`groupId` |
| `lapsedGivers` | 流失奉献者 | Donations.View | `prevStart`、`prevEnd`、`currStart`、`currEnd` |
| `scorecard` | 记分卡 | Server.Admin | — |
| `usageTrends` | 使用趋势（B1 Admin 已不再使用） | Server.Admin | — |

## 平台端点

这些路由位于模块前缀之外。它们报告服务本身的状态，并为 MCP 服务器提供支持。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | 服务描述：`{ name, version, description, modules }` |
| GET | `/modules` | Public | — | 模块列表：`{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | 存活检查：`{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | 报告每个模块的数据库配置是否已加载：`{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`。`status` 在正常时为 `healthy`（返回 200），当任一模块缺少配置时为 `degraded`（返回 503） |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP 服务器](../mcp.md)端点（JSON 响应，无会话状态）。Bearer 令牌可以是 JWT 或 `cak_` API 密钥。没有有效令牌时返回 401，并附带指向下方受保护资源元数据的 `WWW-Authenticate` 响应头 |
| GET | `/.well-known/oauth-protected-resource` | Public | — | MCP 服务器的 OAuth 受保护资源元数据：`{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | 与上方相同的文档，位于 MCP 客户端最先尝试的带路径后缀 URL 上 |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth 授权服务器元数据：颁发者、授权、令牌和注册端点，支持的范围、授权类型和 PKCE 方法。参见 [OAuth 发现](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | ChurchApps 图标，缓存一天。MCP 连接器页面会在其工具旁显示宿主的网站图标 |

## 模块索引

| 模块 | 基础路径 | 描述 |
|--------|-----------|-------------|
| [认证](./authentication.md) | `/membership/users`、`/membership/oauth`、`/membership/apiKeys` | 登录、登录验证码、单点登录、两步登录、OAuth、API 密钥、权限 |
| [成员管理](./membership.md) | `/membership/*` | 人员、家庭、小组、名单、自定义字段、角色、表单、设置、域名、Webhook、审计日志 |
| [出席](./attendance.md) | `/attendance/*` | 礼拜、礼拜时段、场次、访问、签到和签出、人数统计、标签模板 |
| [内容](./content.md) | `/content/*` | 页面、讲道、活动、报名、房间和资源预订、文件、图库、存储、圣经、流媒体 |
| [捐赠](./giving.md) | `/giving/*` | 奉献、基金、募捐活动和认捐、支付网关、订阅 |
| [消息](./messaging.md) | `/messaging/*` | 会话、通知、提醒、网页推送、短信、邮件模板、设备 |
| [事务](./doing.md) | `/doing/*` | 计划、分配、任务、工作流、标牌屏幕 |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons 的歌曲和资产、提交、报告、审核 |
| [Lessons API](./lessons.md) | 独立服务 | 项目、学习单元、课程、场地数据源、播放列表、教室、排期 |

报表和平台路由已在本页上方列出。
