---
title: "在 B1 Admin 中从 Lessons.church 安排课程"
sidebar_label: "安排课程"
description: "将 Lessons.church 连接到 B1 Admin，然后安排课程、批量安排一个系列，或将年度计划应用于某个事工的服事计划。"
---

# 从 Lessons.church 安排课程

<div class="article-intro">

B1 Admin 与 [Lessons.church](https://lessons.church) 直接集成，因此你可以直接在服事计划中为教室安排课程内容。这使所有内容（志愿者、分派和课程内容）都集中在同一个地方。

</div>

## 培训视频 {#training-video}

<YouTube id="weuZJQwA6w0" title="在 B1 中为每周重复使用课程裁剪" next="在 B1 中使用计划模板、任务和工作流" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>开始之前</h4>

- 在服事区设置好你的事工
- 拥有一个有效的 [Lessons.church](https://lessons.church) 账户；如果你的教会还没有账户，请先在该网站注册

</div>

:::tip 按照分步指南操作
想从头到尾了解完整的设置过程吗？我们的 **<a href="/guides/freeplay-b1admin" target="_blank">分步指南</a>** 涵盖了链接提供商、安排课程，以及将 FreePlay 连接到教室电视的全过程，配有简短视频和书面步骤，你可以边做边勾选完成。
:::

## 第 1 步 — 链接你的 Lessons.church 账户 {#link-your-lessonschurch-account}

每个事工只需进行一次此设置。在浏览和安排内容之前，你需要先连接你的 Lessons.church 账户。

1. 登录 [B1 Admin](https://admin.b1.church/)，进入 **Serving**（服事）
2. 打开你要连接的事工（例如儿童事工）
3. 向下滚动到 **Content Providers**（内容提供商）部分
4. 点击 **Link New Provider**（链接新提供商）
5. 从列表中选择 **Lessons.church**
6. 随后会出现一个带有代码的设备授权界面
7. 前往 [lessons.church](https://lessons.church)，登录并输入该代码以授权连接
8. 获得批准后，你将在 B1 Admin 中的 Lessons.church 下看到 **Linked**（已链接）

:::info
内容提供商部分是按事工划分的。如果你管理多个事工（例如儿童和青少年），则需要为每个事工分别链接 Lessons.church。
:::

Lessons.church 并非唯一选择。同一 **Link New Provider** 列表还提供其他课程和文件来源，包括 SignPresenter、The Bible Project、Jesus Film Project、GO! Curriculum、Dropbox、Google Drive 和 OneDrive。链接它们的方式相同，选择课程时它们会作为可切换的提供商出现。需要登录的提供商有两种登录流程：一种是在提供商网站上输入设备代码（如上文的 Lessons.church），另一种是弹出的登录窗口（如果对话框提示 *"Failed to open popup. Please allow popups for this site."*，请允许 B1 Admin 的弹出窗口）。无需账户的提供商在你选择后会立即链接。

### 管理已链接的提供商

每个已链接的提供商都会列在 **Content Providers**（内容提供商）卡片中，显示其标志、文字 **Linked**（已链接），以及对于会过期的账户，显示 **Expires:**（到期）日期。当登录已失效时，该行会改为显示 **Token expired - please re-link**（令牌已过期，请重新链接），在你修复之前，该提供商的课程将无法加载。

- 点击 **Refresh**（刷新）图标，可在不取消链接的情况下重新登录提供商。当你看到 **Token expired** 或该提供商的内容不再出现时，请使用此功能。
- 点击 **Unlink**（取消链接）可将该提供商从此事工中断开。已包含其课程的计划会保留其崇拜程序顺序，但在重新链接之前，无法浏览新的课程。
- **Link New Provider**（链接新提供商）仅列出尚未链接的提供商。

### 添加自定义提供商 {#adding-a-custom-provider}

如果你的教会以提供商配置文件（托管在 `https://` 地址的 `.json` 文件）的形式发布了自己的媒体库，你可以将它添加到每个事工的 **Link New Provider**（链接新提供商）列表中。你需要 **Edit Church Settings**（编辑教会设置）权限。

1. 打开设置中的内容提供商部分。可以点击 **Link New Provider** 窗口底部的 **Custom Providers**（自定义提供商），也可以从[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)中选择 **Settings > Settings**，然后在左侧列表中点击 **Content Providers**（内容提供商）。
2. 点击 **Add Provider**（添加提供商）。
3. 在 **Config URL**（配置网址）中输入文件的地址，然后点击 **Add Provider**。B1 Admin 会先加载并检查该文件。若地址不以 `https://` 开头，或文件不是有效的提供商配置，则会被拒绝，并显示原因。

该提供商随后会出现在每个事工的 **Link New Provider** 列表中，链接后也会出现在其 **Content Providers** 卡片中，并带有 **Custom**（自定义）标签。链接方式与其他提供商相同。

回到设置中的 Content Providers 部分，每个自定义提供商都会列出其名称和地址。**Could not reach URL**（无法访问网址）标签表示 B1 Admin 上次尝试时无法加载该文件。修改文件后，点击 **Refresh config**（刷新配置）让 B1 Admin 获取新版本；或点击 **Delete**（删除）将该提供商从你的教会中移除。

:::info
提供商文件的格式说明见[自定义提供商指南](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md)（添加表单中的 **Learn how to create one** 链接）。同一文件也可以添加到 FreePlay TV；参见 FreePlay 文档中的[添加自定义提供商](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider)。在此添加的自定义提供商也会出现在 FreePlay Admin 的 **Providers** 页面，反之亦然（参见[自定义提供商](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)）。
:::

## 第 2 步 — 安排课程 {#step-2--schedule-a-lesson}

链接完成后，你可以直接从计划中安排课程。

1. 在 B1 Admin 中，进入 **Serving → Plans**（服事 → 计划）
2. 选择你的事工标签页，然后点击 **Add Plan Type**（添加计划类型）（如果该事工还没有任何计划类型，则点击 **Create Plan Type**（创建计划类型））。为计划类型命名，例如 Children's Church（儿童礼拜）或 Sunday School（主日学）
3. 点击你刚创建的计划类型，然后点击 **Schedule Lesson**（安排课程）。在该菜单中，你可以安排单个课程、批量安排一个系列，或者 **Apply Year Plan**（应用年度计划），以从 Lessons.church 导入已发布的年度课程序列。
4. 为课程选择 **Scheduled Date**（安排日期）（默认为即将到来的主日）
5. 点击 **Select Lesson**（选择课程）-- 随即打开内容浏览对话框
6. 对话框会默认选中 **Lessons.church** 作为提供商（或此计划类型之前课程所使用的提供商）。如果你已链接其他提供商，可在对话框顶部切换
7. 浏览内容：
   - 选择一个 **Program**（课程项目），例如 "Bible Stories for Kids"（儿童圣经故事）
   - 在该课程项目中选择一个 **Study**（学习单元），例如 "Creation and Early Stories"（创世与早期故事）
   - 选择具体的 **Lesson**（课程）
   - 选择 **Venue**（适用年龄段）-- 即该课程的年龄段版本

   其他提供商的内容组织方式有所不同。例如，**GO! Curriculum** 先选择 **Elementary**（小学）或 **Preschool**（学前），然后选择系列，最后才是课程本身 -- 没有适用年龄段可供选择。
8. 点击 **Associate Lesson**（关联课程）以确认
9. 为志愿者选择 **copy option**（复制选项）：
   - **Nothing**（不复制）-- 全新计划，不沿用志愿者
   - **Positions Only**（仅岗位）-- 从上一份计划复制志愿者岗位，但不复制已分派的人员
   - **Positions and Assignments**（岗位和分派）-- 同时复制岗位和已分派的志愿者 *（最常用）*
10. 点击 **Save**（保存）

计划会自动创建并命名（例如 "Feb 23 - Elementary"）。志愿者可以打开该计划，查看自己的分派，并在主日前查阅课程内容。

:::warning
请务必为你教室的年龄段选择正确的 **Venue**。选错适用年龄段，会导致志愿者看到的内容面向其他年龄层的孩子。
:::

## 批量安排一个系列 {#bulk-schedule-a-series}

若要一次安排同一系列中的多节课程，请点击 **Schedule Lesson → Bulk Schedule**（批量安排）：

1. 在 **Starting Lesson**（起始课程）下，点击 **Select Lesson**，然后选择你想要安排的第一节课程
2. 设置 **Start Date**（开始日期），并选择 **Interval**（间隔）（**Weekly**（每周）或 **Bi-Weekly**（每两周））
3. 选择要从上一份计划复制的内容（**Nothing**（不复制）、**Positions Only**（仅岗位）或 **Positions and Assignments**（岗位和分派））
4. 检查列表 -- 起始课程及其系列中的其余课程，每节课都带有日期。取消勾选任何你想跳过的课程
5. 点击 **Save**，为每节课程各创建一份计划

对于 Lessons.church，列表还会显示每节课程将使用的 **Venue**（适用年龄段），系统会按名称与你为起始课程所选的适用年龄段进行匹配（如果某节课程没有该适用年龄段，则会改用其他年龄段，并标记为 **substituted**（已替换））。像 GO! Curriculum 这样课程没有适用年龄段层级的提供商，会直接安排课程，此时 Venue 列将被隐藏。

## 仅保留每节课程的一部分 {#keeping-only-part-of-every-lesson}

如果你的教室每节课都使用相同的部分（例如开场视频、背诵经文和故事问题），而其余部分则现场进行，你可以每个计划类型只保存一次该裁剪设置，而无需逐个编辑每份计划：

1. 打开某节已安排课程的计划，点击 **Edit order of service**（编辑崇拜程序），然后点击 **Customize**（自定义）
2. 像平常一样删除你不使用的部分。如果只想保留某个部分中的一个步骤（例如背诵经文视频），请展开该部分的各个步骤，并删除其余步骤
3. 在崇拜程序下方，点击 **Use this for every lesson in Elementary**（将此用于 Elementary 中的每节课程）（链接中会显示你的计划类型名称）
4. 检查要保留的部分列表。保持勾选 **Also trim the upcoming lessons already scheduled**（同时裁剪已安排的即将到来的课程），即可将该计划类型中已安排的课程也进行裁剪（这会替换它们的崇拜程序）
5. 点击 **Save**

此后，凡是通过 **Schedule Lesson**、**Bulk Schedule**、**Apply Year Plan**，或（在计划的崇拜程序中）**Associate Lesson** 安排到该计划类型的每节课程，都会已经裁剪为相同的部分，因此 FreePlay 在教室电视上只会播放这些部分。部分内容按名称匹配，因此名称略有改动的部分（例如 "Bible Story Questions" 而非 "Big Bible Story Questions"）仍可被找到。在名称每周都会变化的部分中（例如以经文命名的背诵经文视频），其中的步骤则按其在该部分中的位置保留。

当某节课程不符合该模式时（某个部分缺失、该周没有视频或图片，或者按位置而非名称保留了该步骤），该计划仍会按匹配到的内容进行裁剪，并被标记：计划列表中该计划下方以及计划页面顶部会出现警告，事工的负责人也会收到通知。请在主日前检查该计划的崇拜程序。编辑崇拜程序或点击 **Dismiss**（忽略）后，警告会消失。如果某节课程中没有任何内容匹配，则该课程保持完整并被标记。

已有崇拜程序的计划在安排时不会被更改。若要更改已保存的裁剪设置，请自定义另一份计划，然后点击 **Replace the saved trim for Elementary**（替换 Elementary 已保存的裁剪设置）（同样会以你的计划类型命名）。若要停止裁剪，请打开计划类型的 **Edit** 对话框，然后点击 **Lesson trim**（课程裁剪）旁边的 **Clear**（清除）。

## 为 GO! Curriculum 使用领导指南 {#go-curriculum-leader-guides}

安排 GO! Curriculum 课程时，计划的崇拜程序会根据该课程的 **Large Group**（大组）领导指南生成：指南的每个部分都会成为一个章节，其中的每个步骤都会列出其类型（例如 say（讲述）、do（操作）、play（播放）或 note（注意））及其文字。播放视频或其他媒体的步骤会附带相应文件，因此会按顺序播放。（没有大组指南的课程则会退回为其媒体文件的简单列表。）

每个包含小组材料的系列也会以 **Small Group Guides**（小组指南）文件夹开头。打开该文件夹并选择一节课程，即可安排该课程的 **Small Group**（小组）指南，其名称类似 "Lesson Name - Small Group"（课程名称 - 小组）-- 适用于单独的小组计划类型。小组指南主要是讨论步骤，通常没有媒体。由于该文件夹排在最前面，因此从其中的某节课程批量安排系列时，不会误将其纳入。
## 应用年度计划 {#apply-a-year-plan}

如果某课程出版商已在 Lessons.church 上发布了年度计划，你可以一步将整个序列加载到此计划类型中：

1. 点击 **Schedule Lesson → Apply Year Plan**（应用年度计划）
2. 选择已发布的年度计划
3. 如果该计划以日历为基准（例如 Ark Kids），请选择**目标年份**。复活节和圣诞节的主题会落在该年的相应日期上。如果你只安排一年中的一部分，请调整第一个和最后一个课堂日期。
4. 如果该计划不以日历为基准，请设置第一个课堂日期（第 1 周落在该日期；之后各周相隔七天），并选择要生成的周数（12、24、44 或 52）
5. 可选择从上一份计划复制志愿者岗位
6. 预览列表。取消勾选你不想要的周次 -- 该时段之后的课程会顺延到下一个空闲的主日，而不会留下空缺。对于以日历为基准的计划，已有计划的日期同样会被跳过。
7. 保存。每一周都会成为一份服事计划，你可以像平常一样编辑 -- 更改课程、志愿者或日期 -- 而 FreePlay 将播放该周计划中的任何内容。

:::tip
**提前规划** -- 你可以一次安排多周的课程，让团队提前做好准备。使用计划视图中的过往课程列表，可避免不小心重复相同的内容。
:::

## 自定义课程内容 {#customizing-lesson-content}

安排课程后，你可以针对具体的教室进行调整 -- 删除不适用的部分、隐藏教室不使用的角色，或重新排列内容以符合你偏好的流程。自定义设置可以仅保存给某一个教室，也可以应用于教会的所有教室。

分步说明请参阅[自定义课程](/docs/lessons-church/customization/customizing-lessons)指南。

## 使用 FreePlay 在教室电视上播放课程 {#playing-lessons-on-a-classroom-tv-with-freeplay}

在 B1 Admin 中安排课程与 **[FreePlay](/docs/freeplay/)** 完美搭配。FreePlay 是 ChurchApps 为教室电视和 Fire Stick 推出的免费媒体播放器。设置好计划后，FreePlay 可以直接从 Lessons.church 提取课程内容，并在教室中全屏播放。教师可以使用电视遥控器控制进度，随着课程的推进切换视频和幻灯片。

这意味着志愿者可以在手机上查看计划，而内容则在教室的电视上播放 -- 无需额外设置，无需 U 盘，也不必临时手忙脚乱。

[了解如何将 FreePlay 连接到内容提供商 →](/docs/freeplay/content-providers/connecting-providers)

## 没有看到你的课程提供商？ {#dont-see-your-curriculum-provider}

可用的提供商列表仍在不断增加。如果你的教会使用的课程提供商尚未在 B1 Admin 中显示，请与我们联系，我们会努力将其添加进来。

你可以直接复制下面的消息并发送给你的课程提供商。他们与我们取得联系后，我们便会着手设置集成：

---

> **主题：ChurchApps 集成请求**
>
> 您好，[课程提供商团队]：
>
> 我们非常喜欢你们的课程，每周都在孩子们身上使用。我们也使用 ChurchApps 来管理志愿者和服事计划，并使用 FreePlay（freeplay.church）在教室电视上直接播放课程内容。它对我们的老师来说堪称一大变革。
>
> 目前我们必须单独管理你们的课程，但如果你们能与 ChurchApps 集成，我们便可以直接在服事计划中安排你们的课程，并通过 FreePlay 在教室屏幕上播放 -- 无需离开我们已在使用的工具。
>
> ChurchApps 已与多家课程提供商合作，其团队也已准备好与你们合作。能否请你们联系 **support@churchapps.org**，以便开始沟通？我们非常希望促成此事！
>
> 谢谢！

---

## 相关文章 {#related-articles}

- [服事计划](./plans.md)
- [崇拜程序](./service-order.md)
- [自定义课程](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay -- 在教室电视上播放课程](/docs/freeplay/content-providers/playing-content)
- [Lessons.church 安排指南](/docs/lessons-church/classrooms/scheduling-lessons)
- [在 B1 应用程序中授课](/docs/lessons-church/presenting/b1-teacher-view)
- [教室页面、订阅源与 B1 小组](/docs/lessons-church/classrooms/sharing-and-feeds)
