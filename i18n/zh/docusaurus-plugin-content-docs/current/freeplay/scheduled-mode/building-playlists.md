---
title: "连接提供商与构建播放列表"
description: "先在 FreePlay Admin 中设置已连接的内容提供方，然后为定时播放的电视屏幕构建、排列和预览播放列表。"
---

# 连接提供商与构建播放列表

<div class="article-intro">

播放列表是一组循环播放的图片和视频，您可以将其放到日程表上。在 FreePlay Admin 中，您只需为整个教会连接一次内容提供商。然后，通过从这些提供商中选择文件来构建播放列表。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 登录 [admin.freeplay.church](https://admin.freeplay.church) 上的 FreePlay Admin
- 准备好您要关联的任何提供商账户的登录信息，例如 Dropbox 或 OneDrive

</div>

## 连接提供商 {#connecting-providers}

**Providers（提供商）** 页面将您的内容来源分为两个部分：

- **Connected（已连接）** —— 您可以立即使用的提供商。无需登录的公共提供商（例如 Lessons.church 和 Bible Project）始终显示在此处，并标注为 **Public · no sign-in needed（公共 · 无需登录）**。已关联的账户会显示 **Account linked（账户已关联）** 以及链接的到期时间。
- **Available（可用）** —— 需要您先登录才能使用的提供商。

连接提供商的步骤：

1. 进入 **Providers（提供商）**。
2. 在 **Available（可用）** 下找到该提供商，然后点击 **Connect（连接）**。
3. 使用该提供商的账户登录：
   - **Dropbox**、**Google Drive**、**OneDrive** 和 **GO! Curriculum** 会打开登录弹窗。该行会显示相应提示，例如 **Sign in with Google · opens a popup（使用 Google 登录 · 将打开弹窗）**。如果没有出现任何内容，请允许 admin.freeplay.church 弹出窗口。关闭弹窗会取消登录。
   - **SignPresenter** 和 **B1.Church** 会显示一个链接和一个代码。访问该链接，输入代码（旁边有复制按钮），然后批准访问。对话框会显示 **Waiting for you to authorize...（等待您授权...）**，完成后会自动更新。
4. 当您看到 **Account linked successfully!（账户关联成功！）** 时，该提供商就会移至 **Connected（已连接）**。

已连接的提供商最多有三项操作：

- **Browse（浏览）** —— 在对话框中浏览该提供商的文件夹，视图与添加播放列表项目时相同
- **Refresh（刷新）** —— 续期该提供商的登录状态。仅对已关联的账户显示
- **Unlink（取消关联）** —— 立即断开账户连接，无需确认。使用其文件的播放列表保持不变，但在您重新连接之前，屏幕将无法获取这些文件

公共提供商只有 **Browse（浏览）**，因为无需登录。

:::info
FreePlay Admin 中的提供商连接属于整个教会，而不属于某个人或某台电视。定时播放的屏幕通过这些连接获取文件，因此您无需在每台电视上分别登录各个提供商。
:::

**FreeShow** 显示为 **On your church network · each TV finds it itself（在教会网络中 · 每台电视自行查找）**。在 FreePlay Admin 中无需为它进行任何连接设置。

### 自定义提供商 {#custom-providers}

如果您的教会发布了自己的媒体库，并以提供商文件的形式提供（一个地址以 `https://` 开头的 `.json` 文件），请在 **Providers**（提供商）页面底部的 **Custom**（自定义）部分中添加它。您需要 **Edit Church Settings**（编辑教会设置）权限才能添加、重新加载或移除自定义提供商。

1. 点击 **Add custom provider**（添加自定义提供商）。
2. 将文件的地址粘贴到 **Provider JSON URL**（提供商 JSON 网址）中，然后点击 **Add provider**（添加提供商）。FreePlay Admin 会先加载并检查该文件，若无法加载会告知您。**How to make one**（如何制作）链接会打开[自定义提供商指南](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md)。
3. 该提供商会出现在提供商列表中，并带有 **Custom**（自定义）标签。连接方式与其他提供商相同。无需登录的提供商可立即浏览。

**Custom**（自定义）部分中的每个自定义提供商都会显示其名称和地址。修改文件后，点击 **Reload**（重新加载）即可获取更改；点击 **Remove**（移除）并确认后即可将其删除。使用其文件夹的屏幕将停止加载这些内容。**Couldn't reach this URL · the last saved copy is in use**（无法访问此网址 · 正在使用上次保存的副本）表示 FreePlay Admin 上次尝试加载该文件时失败。

该列表与 B1 Admin 共享：在此添加的自定义提供商也会出现在 B1 Admin 的内容提供商设置中，反之亦然。参见[添加自定义提供商](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider)。

## 播放列表页面

**Playlists（播放列表）** 页面以表格形式列出每个播放列表，包括其 **Name（名称）**、**Items（项目）** 数量、总 **Duration（时长）**、**Used by（使用位置）**（小组的 **Default loop · Lobby（默认循环 · 大厅）**、**2 schedules（2 个日程）**或 **Not scheduled（未排定）**），以及最后 **Updated（更新）** 时间。使用 **Search playlists（搜索播放列表）** 可筛选列表。每一行都有以下操作：

- **Present（演示）** —— 在浏览器中全屏播放该播放列表。仅当播放列表包含项目时显示
- **Edit（编辑）** —— 打开播放列表编辑器。点击名称也可执行相同操作
- **Duplicate（复制）** —— 创建一个名为"(copy)"的副本并打开它

## 创建播放列表

1. 进入 **Playlists（播放列表）**，然后点击 **Add playlist（添加播放列表）**。
2. 输入 **Name（名称）**，例如"欢迎循环"。
3. 点击 **Add playlist（添加播放列表）**。播放列表编辑器随即打开。

## 添加项目

播放列表编辑器的左侧显示播放列表的 **Items（项目）**，右侧为 **Add from provider（从提供商添加）**。

1. 在右侧选择一个提供商标签。仅列出已连接的提供商。若要添加其他来源，请点击 **Connect another（连接其他）**，这会打开 **Providers（提供商）** 页面。
2. 点击文件夹即可逐级进入。使用面包屑导航可返回上一级。空文件夹会显示 **Nothing in this folder.（此文件夹中没有内容。）**
3. 点击某个文件，即可将其添加到播放列表末尾。每张文件卡片会标明 **Image（图片）**、**Video（视频）** 或 **Audio（音频）**，并在提供商提供时显示时长。已在播放列表中的文件会标记为勾选。
4. 若要一次性添加当前文件夹中的所有内容，请点击 **Add all（全部添加）**。该按钮会显示尚未加入播放列表的文件数量，例如 **Add all (6)（全部添加 (6)）**。
5. 点击编辑器顶部的 **Save（保存）**。那里的摘要会显示 **Items · 8 · 2:30（项目 · 8 · 2:30）**。

:::warning
只有点击 **Save（保存）** 后更改才会生效。若要不保存直接离开，请点击 **Cancel（取消）**。
:::

## 整理项目

在左侧的 **Items（项目）** 列表中：

- **重新排序** —— 通过左侧的拖动手柄拖动项目
- **图片时长** —— 图片默认显示 10 秒。您可以更改图片旁边的秒数（最少 1 秒）
- **视频** —— 视频显示为 **Plays to end（播放至结束）**，并完整播放其全部时长；若提供商提供了时长，则会在其后显示
- **移除** —— 将项目从播放列表中移除

每个项目都会显示其缩略图、标题以及来源，例如 **Dropbox · Lobby / welcome.jpg**。顶部的摘要会显示项目数量以及播放列表的总时长；对于提供了时长的视频，会计入其报告的时长。

## 重命名、复制和删除

编辑器左侧的面板会显示前三张缩略图的堆叠、项目数量和总时长，以及该播放列表的使用位置：每个循环播放它的小组会显示一个 **Default loop · Lobby（默认循环 · 大厅）** 标签，另有 **Used by 2 schedules（被 2 个日程使用）** 或 **Not on a schedule yet（尚未排定）**，以及最后保存的时间。它还提供以下操作：

- **Present（演示）** —— 在浏览器中播放该播放列表。播放列表为空时此按钮不可用
- **Rename（重命名）** —— 更改播放列表的名称。新名称会立即保存
- **Duplicate（复制）** —— 创建一个副本，以便单独编辑
- **Delete（删除）** —— 确认后删除该播放列表。播放它的日程将回退到小组的默认循环

## 在浏览器中演示播放列表

点击 **Present（演示）**，即可在浏览器中全屏播放该播放列表。这便于预览播放列表，或从连接到投影仪的笔记本电脑上运行。播放列表会循环播放。移动鼠标即可显示控制栏，例如显示 **Welcome loop · 2 of 8 — Welcome.jpg（欢迎循环 · 第 2 项，共 8 项 — Welcome.jpg）**，并附有 **Next:（下一项：）** 和进度条；几秒钟后控制栏会再次隐藏。使用以下按键：

| 按键 | 操作 |
|---|---|
| **空格** | 暂停或继续 |
| **←** / **→** | 上一项或下一项 |
| **F** | 切换全屏 |
| **Esc** | 退出 |

## 相关文章

- **[安排日程](./scheduling-the-calendar.md)** —— 将您的播放列表放到屏幕组的日程上
- **[管理屏幕与小组](./managing-screens.md)** —— 将某个播放列表设置为小组的默认循环
- **[内容提供商](../content-providers/index.md)** —— 您可以直接在电视上连接的提供商
