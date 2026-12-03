---
title: "连接内容提供方"
description: "在电视上通过二维码、一次性代码或无需登录，将 FreePlay 连接到内容提供方，然后调整其提供方设置或断开连接。"
---

# 连接内容提供方

<div class="article-intro">

在浏览提供方的内容之前，您需要先在电视上连接到该提供方。公共提供方只需按一次即可连接。拥有您自己的文件或付费课程的提供方，则需要您用手机或电脑登录，因此您无需用遥控器输入密码。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装并启动 FreePlay -- 参见[入门指南](../getting-started/index.md)
- 准备好电视遥控器以便导航
- 对于需要登录的提供方，请准备好手机并知道账户登录信息

</div>

:::tip 同时设置 B1 Admin 和 FreePlay？
我们的**<a href="/guides/freeplay-b1admin" target="_blank">分步指南</a>**将在一处介绍如何关联 B1 Admin、排定课程并连接 FreePlay。请在新标签页中打开，以便边看边操作。
:::

## 浏览可用的提供方

1. 在屏幕底部的侧边栏中打开**设置**，然后选择**提供方**，进入**内容提供方**屏幕
2. 您将看到一个提供方卡片网格，每张卡片显示该提供方的标志和名称
3. 已连接的提供方会在其名称下方显示绿色的**已连接**标记
4. 尚未开放的提供方会显示**即将推出**标签

连接方式取决于提供方：

| 提供方 | 连接方式 |
|---|---|
| **Lessons.church**、**Bible Project**、**Jesus Film Project** | 无需登录。选择卡片后即刻连接 |
| **SignPresenter**、**B1.Church** | 扫描二维码或访问网址，然后输入电视上显示的短代码 |
| **Dropbox**、**OneDrive**、**GO! Curriculum** | 扫描二维码，并在手机上登录您的账户。无需输入代码 |

## 无需身份验证的连接

Lessons.church、Bible Project 和 Jesus Film Project 不需要登录。选择卡片后，FreePlay 会立即连接，将该提供方添加到侧边栏的**浏览**列表中，并打开其内容浏览器。

## 设备流身份验证（二维码） {#device-flow-authentication-qr-code}

SignPresenter 和 B1.Church 使用设备流，类似于您在电视上登录流媒体应用的方式：

1. 在**内容提供方**屏幕上选择提供方卡片
2. FreePlay 会显示**连接到**屏幕，其中包含提供方名称、二维码和网址，并附有提示 **Scan the QR code with your phone, or visit**（用手机扫描二维码，或访问）该网址 **and enter the code below**（并在下方输入代码）
3. 用手机扫描二维码，或在任意设备上访问该网址
4. 输入电视上 **Enter this code:**（输入此代码：）下方显示的代码
5. 在手机或电脑上完成登录
6. FreePlay 检测到批准后会显示**连接成功！**，然后显示**正在加载您的内容...**
7. 内容浏览器会自动打开

:::info
闪烁的**等待确认**指示器以及 **Check your phone to confirm**（请在手机上确认）一行文字，表示 FreePlay 正在等待您的批准。**Code expires in N minutes**（代码将在 N 分钟后过期）会显示剩余时间。如果时间用完，您会看到 **Authentication code expired. Please try again.**（身份验证代码已过期，请重试。）。选择**生成新代码**可获取新代码，或选择**取消**返回。
:::

连接 **B1.Church** 时，您在 B1 Admin 中的批准也可以为此电视分配计划类型。此时，FreePlay 会打开计划下载屏幕而非浏览器，侧边栏中会出现**今日计划**。请参阅[播放今日计划](../plan-mode/playing-todays-plan.md)。

## 手机登录（仅二维码） {#phone-sign-in-qr-code-only}

**Dropbox**、**OneDrive** 和 **GO! Curriculum** 使用二维码登录，无需输入代码：

1. 在**内容提供方**屏幕上选择提供方卡片
2. FreePlay 会显示**连接到**屏幕，其中包含提供方名称和二维码：**Scan the QR code with your phone to authorize access. Your TV will connect automatically once you approve.**（用手机扫描二维码以授权访问。批准后，电视会自动连接。）
3. 用手机扫描二维码，并使用该提供方的账户登录（Dropbox 账户、OneDrive 使用您的 Microsoft 账户，或 GO! Curriculum 使用您的 gocurriculum.com 账户）
4. 批准访问权限。电视会显示 **Connecting...**（正在连接...），然后显示**连接成功！**，并打开内容浏览器

**Code expires in N minutes**（代码将在 N 分钟后过期）会显示您完成登录还剩的时间。如果登录被拒绝或时间用完，屏幕会说明原因（例如 **Authorization session expired. Please try again.**（授权会话已过期，请重试。）），并提供**重试**选项。选择**取消**可返回**内容提供方**屏幕。

:::tip
GO! Curriculum 只会显示您的 Go 会员资格所包含的年龄组和视频。请使用持有教会会员资格的账户登录。
:::

## 提供方设置 {#provider-settings}

选择显示**已连接**标记的提供方卡片，会打开其**提供方设置**屏幕。屏幕顶部显示该提供方的标志和名称。每一行都是一个开关，使用**确定**切换：

- **浏览资料库** -- *在菜单中显示此提供方的内容资料库。* 关闭后，可在不断开连接的情况下，将该提供方从侧边栏的**浏览**列表中隐藏。如果您只为公告使用此提供方，这会很方便。重新开启即可再次浏览
- **自动下载今日课程** -- *将此提供方作为今日课程的来源，并预先下载文件。* 仅对 **B1.Church** 显示。请参阅[播放今日计划](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **用于公告** -- *从此提供方中选择一个文件夹，在公告菜单中循环播放。* 选择文件夹后，该行会显示 **Looping "文件夹名称" — N slides downloaded**（正在循环播放"文件夹名称" — 已下载 N 张幻灯片）。参见[公告](./announcements.md)
- **检查公告更新** -- 选择公告文件夹后显示。*下载新幻灯片，并删除已移除的幻灯片。应用每次启动时也会运行。* 运行期间，该行会显示 **Checking…**（正在检查…），然后显示 **Up to date — N slides**（已是最新 — N 张幻灯片）或 **Could not update**（无法更新）
- **Update Provider Config** -- 仅适用于[自定义提供方](#adding-a-custom-provider)。显示文件的地址；选择它即可下载该文件的最新版本。运行时该行会显示 **Checking for config updates…**（正在检查配置更新…），然后显示 **Provider config updated**（提供方配置已更新）或 **Could not refresh provider config. Check your connection and URL.**（无法刷新提供方配置。请检查连接和网址。）
- **断开连接** -- 移除此连接。请参阅下文
- **Remove Custom Provider** -- 仅适用于自定义提供方。立即将其从此电视中移除，并返回**内容提供方**屏幕。

按**返回**即可回到**内容提供方**屏幕。

## 添加自定义提供方 {#adding-a-custom-provider}

教会或事工可以将自己的媒体库发布为提供方配置文件：托管在 `https://` 地址的 `.json` 文件。[自定义提供商指南](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md)说明了该文件的格式。

1. 在**内容提供方**屏幕上，选择列表末尾的 **Add Provider**（添加提供方）卡片（*From .json URL*（从 .json 网址添加））
2. 在 **Provider Config JSON URL**（提供方配置 JSON 网址）中输入文件的地址，然后选择 **Add Provider**（添加提供方）
3. FreePlay 会加载并检查该文件。如果无法加载，它会显示原因（例如 *Could not load the provider config from that URL.*（无法从该网址加载提供方配置。）），以便你修正地址后重试
4. 无需登录的提供方会立即连接并打开其内容。否则，FreePlay 会转到该提供方的登录屏幕，与内置提供方相同

FreePlay 会将该文件保存在电视上，因此该提供方在离线时也能继续使用。自定义提供方的卡片上会显示 **Custom**（自定义）标签。**Add Provider** 屏幕还会在 **Added Custom Providers**（已添加的自定义提供方）下列出它们，每个都带有 **Remove**（移除）按钮，点击后会先要求确认，再将该提供方从此电视中移除。

:::tip
在 FreePlay 中添加的自定义提供方仅适用于该电视。若要让每个事工的服事计划都能在 B1 Admin 中使用它，请在 B1 Admin 的设置中添加同一文件。参见 [B1 Admin 中的添加自定义提供商](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider)。
:::

## 断开提供方连接

要断开您已连接的提供方：

1. 进入**内容提供方**屏幕（**设置** > **提供方**）
2. 选择显示**已连接**标记的提供方卡片
3. 在**提供方设置**屏幕上，选择**断开连接**

FreePlay 会立即断开连接，无需确认步骤，并返回**内容提供方**屏幕。该提供方会从侧边栏的**浏览**列表中移除。如果您曾将其某个文件夹用于公告，这些幻灯片也会被一并删除；如果 B1.Church 是**今日计划**的来源，该功能也会停止。

:::warning
断开连接会从您的设备中移除已保存的登录信息。如果日后想重新连接，您需要再次登录。您从该提供方下载的内容会保留在**设置 > 下载**中，直到您将其删除。
:::

:::info
在电视上连接的提供方仅适用于该电视。如果您的屏幕按日历运行，请改为在 FreePlay Admin 中连接一次提供方，这样每台屏幕都可以从中播放。参见[连接提供方与构建播放列表](../scheduled-mode/building-playlists.md#connecting-providers)。
:::

## 相关文章

- **[浏览和下载内容](./browsing-content.md)** - 连接后浏览文件夹并播放内容
- **[公告](./announcements.md)** - 循环播放来自已连接提供方的幻灯片文件夹
- **[内容提供方概览](./index.md)** - 查看所有可用的提供方
