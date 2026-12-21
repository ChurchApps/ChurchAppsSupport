---
title: "Claude"
description: "将 B1 Admin 连接到 Claude，以便用日常语言询问考勤、奉献和小组情况，并可选择登录授权或使用权限受限的密钥。"
---

# Claude

<div class="article-intro">

用日常语言向 Claude 询问您的教会情况，它会根据您的 B1 数据作答，包括您的 FreePlay 课程和教室信息。您可以问"周日有多少首次到访的访客？"或"这个月谁加入了小组？"，也可以让它执行操作，例如"在我们的网站上新增一个名为活动的页面"。设置只需不到 3 分钟，无需任何技术技能，也无需安装软件。

</div>

<div class="prereqs">
<h4>您需要准备</h4>

- **一个 Claude 账户。** **免费版即可使用**，是尝试的好方法。不过免费账户有每日消息次数限制，而在 B1 中查询信息会快速消耗消息次数，因此如果您经常使用，我们建议订阅 **Claude Pro**（约 每月 20 美元）。
- **您的 B1 登录账户** -- 与您登录 B1 Admin 时使用的相同。

</div>

:::tip 推荐——可免费试用
Claude 是将 B1 连接到 AI 最简单的方式，并且支持 Claude 的**免费版**，非常适合您的教会在付费前先行试用。
:::

连接方式有两种。**方式 1 最简单**——无需密钥，也无需安装任何东西。

## 方式 1 — 使用 B1 登录（最简单）

适用于 Claude 网站、Claude 桌面应用和 Claude 手机应用——只需设置一次，即可在所有这些设备上使用。

### 第 1 步 — 打开 Claude 的连接器设置

1. 前往 [claude.ai](https://claude.ai)，登录（或创建一个免费账户）。
2. 点击左下角的您的名字，然后点击**自定义** → **连接器**。如果您没有看到该选项，请改为点击左侧菜单中的**插件**。

### 第 2 步 — 添加 B1

1. 点击**添加**，然后点击**添加自定义连接器**。
2. **名称：**输入 `B1`。
3. **网址：**粘贴 `https://api.churchapps.org/mcp`
4. 其他选项保持不变，然后点击**添加**。

### 第 3 步 — 登录 B1

1. 点击**连接**。将打开一个 B1 登录页面。
2. 使用您的 B1 账户登录。如果您属于多个教会，请确认页面上显示的是正确的教会（"您是否要允许访问以下来自*您的教会*的数据？"）。
3. B1 会列出 Claude 所请求的内容（**您在该教会中的全部权限**），说明该应用已向 B1 注册了自己，并确认您将被送回 **claude.ai**。点击**允许**。
   如果您是 ChurchApps 服务器管理员，还会看到一个**授予完整服务器管理员权限**复选框。除非您希望 Claude 执行服务器范围的操作（包括影响其他教会的更改），否则请保持未勾选。勾选后，Claude 的权限每 15 分钟更新一次，一旦您不再是服务器管理员，权限即会停止。

您将返回 Claude，并且 B1 会显示为已连接。

### 第 4 步 — 向它提问

开始一个**新对话**，并尝试以下问题：

- *"我们教会有多少人？"*
- *"列出我们活跃的小组。"*
- *"按基金汇总本月的奉献。"*
- *"过去 30 天内谁加入了教会？"*

首次使用时，Claude 会请求使用 B1 的权限——点击**允许**即可。

## 方式 2 — 带 B1 密钥的桌面扩展

如果您希望为 Claude 提供一个权限受限的密钥（例如仅限查看），请使用此方式。它适用于 Mac 或 Windows 上的 Claude 桌面应用，并且您需要在 B1 中拥有管理教会设置的权限才能创建密钥。

### 第 1 步 — 获取 Claude 应用

从 [claude.com/download](https://claude.com/download) 下载 Claude 应用，安装、打开并登录。

### 第 2 步 — 创建您的 B1 密钥

该密钥允许 Claude 进入*您的*教会的 B1——可以把它理解为专门供 Claude 使用的密码。

1. 登录 [B1 Admin](https://admin.b1.church)，然后前往[设置 → 开发者](https://admin.b1.church/settings/developer)。
2. 在 **API 密钥**选项卡上，点击**新建 API 密钥**。
3. **名称：**输入 `Claude`。
4. **权限范围：**勾选 Claude 可以执行的操作。大多数功能区域都有一个**读取**复选框（仅查看）和一个**写入**复选框（进行更改）；表单仅有 **forms:write**。不确定时，先只勾选**读取**复选框即可——您以后可以再创建一个权限更多的新密钥。
5. 点击**保存**，然后点击**复制**密钥。密钥只会显示一次，因此请直接进入第 3 步。

### 第 3 步 — 将 B1 添加到 Claude

1. [下载 B1 扩展](https://github.com/mbyrdLCS/b1-claude-connect/releases/latest/download/b1-churchapps.mcpb)。
2. **双击**下载的文件（`b1-churchapps.mcpb`）。Claude 会打开并显示 **B1 (ChurchApps)**。
3. 点击**安装**。
4. 当它要求您输入 **B1 API 密钥**时，粘贴第 2 步中的密钥并保存。
5. **完全退出 Claude**（Mac：**Cmd+Q** · Windows：在任务栏中右键点击 Claude 图标 → **退出**），然后重新打开它。

如果双击后无法打开 Claude，请在 Claude 中前往**设置 → 扩展 → 高级设置 → 安装扩展…**，然后选择下载的文件。之后开始一个新对话，并向它提问即可。

:::tip 已经安装过扩展？
无需任何操作——FreePlay 通过同一连接工作。唯一的例外是 1.1.0 版本，它要求输入 B1 邮箱和密码：请重新下载并安装扩展以进行更新。您的密钥会保持不变。
:::

## 安全吗？

- Claude 只能看到**您教会**的数据。
- **使用登录方式（方式 1）：**Claude 的权限永远不会超过您自己的 B1 登录账户。B1 登录页面会在您点击**允许**之前，显示 Claude 所请求的内容。
- **使用密钥（方式 2）：**Claude 只能执行密钥在 B1 中允许的操作——只勾选了**读取**的密钥只能查看，永远无法做出更改。FreePlay 以相同的方式工作，使用同一密钥。
- **如何关闭：**在 B1 Admin 中前往**设置 → 开发者**，在**已连接的应用**下撤销该应用（方式 1），或在 **API 密钥**下删除该密钥（方式 2）。访问会立即停止。您也可以在 Claude 中点击 B1 连接器上的**断开连接**。

## 费用是多少？

B1 连接是免费的——它是 ChurchApps 的一部分。Claude 本身提供免费版；Claude Pro（约 每月 20 美元）则提供更多使用额度。参见 [claude.com/pricing](https://claude.com/pricing)。

## 技术详情

本页的其余部分面向技术用户和 AI 助手：权限范围、其他连接方式以及工作原理。

### 权限范围

Claude 通过 B1 API 内置的 **模型上下文协议（MCP）服务器**（`https://api.churchapps.org/mcp`）与 B1 通信。每次调用都会经过与 B1 Admin 请求相同的身份验证、权限和教会范围规则。Claude 仅限于 API 密钥的**权限和权限范围**，无法访问支付服务商 Webhook、OAuth 客户端管理端点，或登录和密码端点。

常见的入门权限范围组合：

- **只读助手：**`people:read`、`groups:read`、`attendance:read`、`donations:read`、`content:read`
- **读取 + 添加备注/任务：**添加 `people:write`
- **完整的运营助手：**添加您想要的相应 `:write` 权限范围

`donations:read` 密钥可让 Claude 汇总奉献情况，但无法记录一笔奉献。`people:write` 密钥可以添加一个人，但无法查看奉献。有关每个权限范围允许的操作，参见 [API 密钥](/docs/developer/api/api-keys)。

### 其他连接方式

#### Claude Code（CLI）

在终端中：

```bash
claude mcp add --scope user --transport http b1 https://api.churchapps.org/mcp \
  --header "Authorization: Bearer cak_<prefix>.<secret>"
```

就是这样。在任何 Claude Code 会话中，输入 `/mcp` 即可确认 `b1` 服务器已连接，然后询问 Claude 任何关于您教会的问题。

#### Claude Desktop — 手动配置（高级）

如果您不想使用扩展，可以编辑 Claude Desktop 的配置文件：

- **macOS：**`~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows：**`%APPDATA%\Claude\claude_desktop_config.json`

添加一个 `b1` 服务器条目，通过 `mcp-remote` 桥接到 B1（需要 [Node.js](https://nodejs.org)）：

```json
{
  "mcpServers": {
    "b1": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.churchapps.org/mcp",
        "--header", "Authorization:Bearer cak_<prefix>.<secret>"
      ]
    }
  }
}
```

重启 Claude Desktop。聊天输入框中的连接器菜单将显示 `b1` 及其工具。

#### Claude.ai（网页版）— 自定义连接器

请参见上方的**方式 1**。该连接器使用 OAuth 2.1：Claude 会从 `https://api.churchapps.org/.well-known/oauth-protected-resource` 发现 B1 的授权服务器，通过动态客户端注册（Dynamic Client Registration）自行注册，并使用 PKCE 登录。在 Team 和 Enterprise 方案中，组织所有者可能需要先为组织添加该连接器。Claude 不会请求特定的权限范围，因此授权页面会提供该教会中已登录用户的全部权限。除非服务器管理员在授权页面上勾选**授予完整服务器管理员权限**，否则绝不会包含服务器范围（**Server.Admin**）的访问权限——请参阅[服务器管理员授权](/docs/developer/api/connected-apps#server-admin-delegation)。如需撤销，请在 B1 Admin 中前往**设置 → 开发者 → 已连接的应用**。

### 工作原理

B1 API 在 `/mcp` 上提供一个单一的 MCP 端点。Claude 连接到该端点，使用您的 `cak_…` 密钥进行身份验证，并获得四个工具的访问权限：

| 工具 | 功能 |
|---|---|
| `list_endpoints` | 列出 Claude 可以调用的 REST 端点，可按路径筛选。用于发现。 |
| `describe_endpoint` | 返回特定端点的简短摘要以及请求/响应示例。 |
| `api_call` | 以已认证用户的身份实际调用 REST 端点。 |
| `describe_page_builder` | 关于构建和编辑教会网站页面的指南，Claude 在处理网站内容前会先阅读它。 |

这与您的 B1 Admin 所使用的 `/membership/people`、`/giving/donations`、`/attendance/visits` 等接口是同一套；所有授权规则都完全相同。FreePlay（lessons.church）的端点列在 `/lessons/*` 下；Claude 对它们的调用会以同一用户、同样的权限转发给 FreePlay。

### 安全与限制

- **按教会隔离。**API 密钥只对应一个教会。Claude 无法看到其他教会的数据。
- **权限范围限制。**如果您在 B1 Admin 中移除了创建该密钥的人员的某项权限，Claude 会在下一次调用时立即失去该权限。
- **可撤销。**在**设置 → 开发者 → API 密钥**中删除该密钥，Claude 的访问会立即终止。
- **黑名单。**支付服务商 Webhook 端点、OAuth 客户端管理端点，以及登录、注册、密码和两步验证端点都无法通过 MCP 调用。
- **响应大小上限。**单个工具响应上限为 64 KB，以免长列表占满 Claude 的上下文——发生这种情况时，Claude 会使用筛选条件缩小查询范围。
- **审计记录。**数据变更会经过与 B1Admin 操作相同的审计日志；您可以在**设置 → 审计日志**中查看。

### 故障排除

**Claude 要求输入 B1 邮箱和密码才能使用 FreePlay：**您使用的是桌面扩展的 1.1.0 版本。请重新下载并安装以进行更新——较新的版本只需使用您的密钥。

**Claude 报告"Unauthorized"或 401：**Bearer 令牌缺失、格式错误，或密钥已被撤销。如果您使用的是扩展，请在 Claude 中打开**设置 → 扩展 → B1 (ChurchApps)**，然后重新粘贴密钥。否则，请重新检查 `Authorization: Bearer cak_…` 请求头（注意空格和字面上的 `Bearer`）。

**工具调用返回 403：**API 密钥没有该端点所需的权限范围。请在**设置 → 开发者 → API 密钥**中添加权限范围（您需要创建一个新密钥——权限范围无法原地更改），并将新密钥粘贴到扩展设置或 Claude 的配置中。

**Claude 找不到某个端点：**请让它使用筛选条件调用 `list_endpoints`，例如*"使用 list_endpoints 并筛选 'donations'，找到正确的路径"*。路由清单是从实时 API 生成的，因此您能用 `curl` 访问的任何接口都在其中。

**本地开发：**将 `https://api.churchapps.org/mcp` 替换为 `http://localhost:8084/mcp`——认证方式和工具完全相同。

## 相关内容

- [API 密钥](/docs/developer/api/api-keys) — 完整的权限范围参考
- [MCP 服务器（开发者参考）](/docs/developer/api/mcp) — 协议详情和工具架构
- [ChatGPT](./chatgpt.md) — 相同的思路，适用于 OpenAI 的模型
