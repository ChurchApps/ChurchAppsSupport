---
title: "整合"
description: "将 B1 Admin 连接到 Slack、Discord、Zapier、Mailchimp，以及 Claude 和 ChatGPT 等 AI 助手，并提供设置步骤与每项整合所需的 API 密钥权限范围。"
---

# 整合

<div class="article-intro">

B1 可以与你的团队已经在使用的工具相连。你可以连接 Slack 或 Discord 以向员工发送通知，在 Zapier 中自动化工作流程，或让 Claude 等 AI 助手查询你教会的资料——无需另外购买整合平台，ChurchApps 也不会托管任何额外的服务。每项整合都运行在第三方自己的基础设施上，并通过 B1 的 webhook 或 REST API 与你的教会通信。

</div>

## 培训视频 {#training-video}

<YouTube id="wT3C-lFCxMc" title="在 B1 中连接整合" next="什么是 B1.church？" nextUrl="/docs/b1-admin/introduction" />

## 可用的整合 {#whats-available}

| 整合 | 功能 | 方向 | 设置所需时间 |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | 将易读的通知（新增人员、奉献、报名等……）发布到 Slack 频道 | B1 → Slack | 2 分钟 |
| **[Discord](./slack-discord.md)** | 同上，发布到 Discord 频道 | B1 → Discord | 2 分钟 |
| **[Zapier](./zapier.md)** | 将 B1 事件用作触发器，并在 Zapier 的 7,000 多个应用中使用 B1 操作 | 双向 | 每个 Zap 5–10 分钟 |
| **[Claude](./claude.md)** | 向 Anthropic 的 Claude 询问有关你教会资料的问题，权限范围与你的权限一致——可免费试用，推荐使用 | 双向 | 不到 3 分钟 |
| **[ChatGPT](./chatgpt.md)** | 同样的思路，使用 OpenAI 的 ChatGPT（需要付费的 ChatGPT 套餐） | 双向 | 10 分钟 |
| **[Mailchimp](./services/mailchimp.md)** | 让 Mailchimp 受众名单与你的人员、小组和已保存的名单保持同步——已内置于 B1 | B1 → Mailchimp | 5 分钟 |
| **[嵌入你的网站](../website/embedding.md)** | 在你自己托管的其他网站中展示你的 B1 奉献表单、表单或日历 | B1 → 你的网站 | 5 分钟 |
| **[已连接的服务](./services/index.md)** | 为 Donorbox、Subsplash、VOMO、Clearstream、Text In Church、Mobile Message 提供的精选方案 | 各不相同 | 每项 5–10 分钟 |

## 如何选择 {#how-to-pick}

- **只想在聊天中收到通知**？使用 **Slack** 或 **Discord**——无需第三方账户，也无需维护 Zap。完全在 B1Admin 中设置即可。
- **想跨应用程序自动化某项工作**（例如"当有人奉献时，将其加入我的 Mailchimp 名单并发送到 Slack #donations 频道"）？请使用 **Zapier**。
- **需要一次性的资料提取？**请使用 B1 内置的 CSV 导出功能。人员页面上的 **Export** 按钮可下载你的名录或任何搜索结果，设置中的 **Import/Export** 则可下载教会的全部数据。参见[导出数据](../people/exporting-data.md)。若需要按计划刷新的报表，可让脚本调用 [REST API](../../developer/api/index.md)，并使用 [API 密钥](../../developer/api/api-keys.md)。
- **想用日常语言提问**（例如"上周日有多少位初次到访的访客？"、"总结本月的奉献情况"）？请从 **[Claude](./claude.md)** 开始。它可以免费试用，不到 3 分钟即可设置完成。**[ChatGPT](./chatgpt.md)** 也可以使用，但需要付费套餐。Claude 通过登录你的 B1 账户进行连接；ChatGPT 则使用 B1 API 密钥。
- **想建立你自己的自定义整合**？以上皆非也没关系——你可以使用 [API 密钥](/docs/developer/api/api-keys)，直接调用 [REST API](/docs/developer/api)，或将你控制的服务器订阅到 [webhook](/docs/developer/api/webhooks)。

## 共同点 {#what-they-have-in-common}

所有整合都在 B1Admin 的 **Settings → Developer** 中设置，该页面有三个标签页：**API Keys**、**Webhooks** 和 **Connected Apps**。[开发者设置](./developer-settings.md)逐一说明了这些标签页上的每个字段，包括 webhook 事件列表、投递日志和 API 密钥权限范围。

- **Slack、Discord 和 Mailchimp** 是你在 **Webhooks** 标签页中自行建立的 webhook（选择对应的 **Connector Type**）。它们不需要 API 密钥。
- **Claude**（使用你的 B1 账户登录）会显示在 **Connected Apps** 标签页中，你可以在该处撤销授权。
- **Zapier、ChatGPT，以及使用密钥的 Claude**都通过 **B1 API 密钥**进行身份验证，该密钥在 **API Keys** 标签页中建立。这个密钥：

  - 与建立它的人员绑定，并继承该人员的权限
  - 可以通过**权限范围**（scopes）进一步缩小——例如，只读取名录的脚本只需要 `people:read`，不需要 `settings:write`
  - 可以随时删除，立即切断该整合的访问权限，而不影响其他任何内容

Zapier 也会在你开启 Zap 时代你注册一个 [webhook](/docs/developer/api/webhooks)，并在你关闭 Zap 时将其移除，因此你无需自己管理 webhook 网址。

:::tip
要让 Zapier 自动注册 webhook，API 密钥需要 **`settings:write`** 权限范围（以及该整合所涉及资源的权限范围）。连接 Zapier 时，它还会根据 B1 的 webhook 列表检查密钥，因此没有 `settings:write` 的密钥即使你的 Zap 只使用 B1 操作，也会在连接测试中失败。
:::

## 费用 {#cost}

ChurchApps 是免费且开源的。Slack/Discord、[`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk)，以及官方的 Zapier 应用，从我们这一端来看也都是免费的。第三方平台可能会就其自身服务收费（Zapier 提供相当慷慨的免费方案；Slack 和 Discord 用于此用途时则是免费的）。

## 自行建立 {#building-your-own}

如果以上选项都不符合你的需求，B1 的每个接口都是开放的：

- **[REST API](/docs/developer/api)**——以任何语言调用 B1，只需加上 `Authorization: Bearer cak_…` 标头
- **[Webhook](/docs/developer/api/webhooks)**——将一个公开的 HTTPS 端点订阅到一种或多种事件类型，并接收经过签名的 JSON 数据
- **[OAuth + Connected Apps](/docs/developer/api/connected-apps)**——如果你正在开发供许多教会使用的 SaaS 产品

## 后续步骤 {#next-steps}

- [开发者设置](./developer-settings.md)：逐字段说明 API Keys、Webhooks 和 Connected Apps 标签页
- [Slack 与 Discord](./slack-discord.md)：发布聊天通知
- [Zapier](./zapier.md)：连接 7,000 多个应用程序
- [Claude](./claude.md)：向 Anthropic 的 Claude 询问有关你教会资料的问题
- [ChatGPT](./chatgpt.md)：向 OpenAI 的 ChatGPT 询问有关你教会资料的问题
- [已连接的服务](./services/index.md)：各项服务的专属设置（Mailchimp、Donorbox、Clearstream 等）
