---
title: "服务器管理"
description: "仅限 Server.Admin 用户：在 B1 Admin 中重置双重验证登录、模拟账户登录、管理 Commons 内容，以及审核教会电子邮件。"
---

# 服务器管理

<div class="article-intro">

ChurchApps 的服务器管理功能仅对拥有 **Server.Admin** 权限的用户开放。这些工具用于平台运维、支持以及跨系统内所有教会的故障排查。

</div>

:::warning 访问受限
本页所述功能需要 **Server.Admin** 权限，普通教会管理员无法使用。它们仅供平台运营人员和支持人员使用。
:::

## 访问服务器管理

拥有 Server.Admin 权限的用户可以从 B1 Admin 进入服务器管理面板：

1. 登录 [admin.b1.church](https://admin.b1.church)
2. 打开[快速跳转菜单](../b1-admin/introduction.md#getting-around-with-the-jump-menu)，展开 **Settings**，然后点击 **Server Admin**。（你也可以直接访问 `admin.b1.church/admin`。）
3. 服务器管理面板左侧按三组列出各个板块：**Directory**（目录：Churches、Users、Impersonate User）、**Operations**（运维：Today、Background Jobs、Commons、Scorecard）和 **System**（系统：Translation Lookups、Server Health、Database Migrations）

## 今日 {#today}

**今日**板块显示当前需要人员处理的事项。目前其六个方框中仅使用了一个：**Scheduled jobs**。其余方框显示 **Not watched yet**。

**Scheduled jobs** 显示 **All ran on time**，或需要关注的作业数量。已停止或持续失败的作业会列在方框下方，每项都标明其运行位置（**AWS** 或 **GitHub**）及其最后一次成功时间。如果检查本身失败，方框会显示 **Couldn't check** 或 **Couldn't check GitHub**，因此检查失败不会被误认为正常。页面每 5 分钟刷新一次。

GitHub 作业仅在 ChurchApps 生产服务器上进行检查，该服务器还会在其中一项作业停止成功时向支持人员发送一次电子邮件。数据来自 [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health)。

## 重置两步登录

如果某位用户开启了[两步登录](../b1-admin/profile/managing-profile.md#two-factor-sign-in)，并且同时丢失了手机和备用代码，服务器管理员可以为其关闭两步登录：

1. 打开服务器管理面板的 **Users** 板块，查找该用户。
2. 开启两步登录的用户会显示 **Two-factor on**（已开启两步验证）标记。点击其旁边的 **Reset 2FA**（重置 2FA）。
3. 确认提示。只有在确认对方身份之后才能执行此操作。

此后，该用户只需输入密码即可登录，并可在个人资料中重新设置两步登录。重置操作会以 `mfa_reset` 的形式写入审计日志。该端点为 `POST /membership/users/mfa/reset/:userId`，需要 Server.Admin 权限。

## 用户模拟

模拟功能允许服务器管理员以其他用户的身份登录，用于支持和故障排查。这在调查用户报告的问题或帮助教会配置系统时非常有用。

### 如何模拟用户

1. 打开服务器管理面板的 **Impersonate User**（模拟用户）板块
2. 在搜索框中输入用户的姓名或电子邮件地址
3. 点击 **Search**（搜索）或按 Enter
4. 在搜索结果中点击你要模拟的用户
5. 在弹出的对话框中确认模拟
6. 你将以该用户的身份登录，并被重定向到其账号

### 重要说明

- 模拟会创建一个具有目标用户权限和教会访问范围的新会话
- 模拟其他用户时，你原有的管理员会话会结束
- 在模拟身份下执行的所有操作都会记录在审计日志中
- 若要返回你的管理员账号，请退出登录后，使用你自己的凭据重新登录
- 仅在支持确有必要时才使用模拟，并且在为支持而访问用户账号时，务必告知用户

### API 端点

模拟功能由 Membership API 中的 `/users/:userId/impersonate` 端点支持。技术细节请参阅 [Membership 端点](/docs/developer/api/endpoints/membership#users)。

### 安全注意事项

- 模拟需要 Server.Admin 权限——该权限应谨慎授予，且仅授予值得信赖的平台运营人员
- 所有模拟事件都会记录管理员用户 ID 和目标用户 ID
- 模拟发生时不会通知教会，因此应事先制定关于何时、如何使用该功能的明确政策
- 建议在支持工单系统中记录模拟事件，以便追溯责任

## Commons 审核

Commons 是跨产品共享的用户提交内容审核队列——WorshipCommons 歌曲、Lessons.church 课程、FreeShow 模板以及 B1 网站构建器模板，全部汇入同一个队列，而不是各产品使用各自独立的审核工具。

### 访问 Commons

1. 在服务器管理面板左侧列表中选择 **Commons**。
2. 你会看到三个子标签页：**Queue**（队列）、**Reports**（举报）和 **Assets**（资源）。

具有受限**音乐编辑**角色的用户同样可以看到 Queue 标签页，但无法批准会更改歌曲版权或授权的提交。

### 队列

Queue 列出所有产品中待处理的提交，可按产品和资源类型筛选。每一行会显示该提交是新资源、原作者的编辑，还是第三方的编辑，同时显示提交者的审批记录，以及提交已等待了多久（超过 72 小时会被标记）。

点击 **Review**（审核），即可打开一个抽屉，其中包含字段级差异、文件预览以及该条目的只读嵌入预览。使用 **a** / **r** 快捷键批准或拒绝，使用 **j** / **k** 在不离开抽屉的情况下切换到下一个或上一个提交。拒绝时需要选择原因（例如质量、重复、授权、CCLI、AI 或偏离主题）并填写备注。

### 举报

Reports 标签页处理针对已发布资源提交的版权及政策/质量举报，分为独立的 Copyright（版权）和 Policy & Other（政策及其他）队列，另有 Resolved（已处理）历史记录。认领举报即可开始处理，然后以处理结果（维持、驳回或重复）和处理操作（无、下架或移除）进行结案。

### 资源

Assets 标签页是一个可搜索的已发布内容浏览器，提供以下操作：**Feature**（设为推荐，在产品首页突出显示）、**Unpublish**（下架）/**Republish**（重新发布），或 **Remove**（移除，并需注明版权或政策原因）。

具体到歌曲，这也是歌曲成为**主日就绪（Sunday-ready）**的环节，教会在 B1 Admin 的歌曲搜索中会看到此徽章：审核员打开资源，在听完并确认乐谱、和弦和幻灯片齐全之后，将每个已发布的调性标记为 **Listened**（已听过）。只有当所有调性都被勾选后，歌曲才会成为主日就绪。

:::info
Commons 审核仅限工作人员使用——各个教会永远看不到这个队列。各教会的 B1 Admin 唯一会接触 Commons 数据的地方，是[歌曲搜索](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons)中的“WorshipCommons — free”板块，该板块只会展示已发布的歌曲。
:::

### 作者 {#writers}

“Writers”标签页将词曲作者的 ChurchApps 账户与其 WorshipCommons 作者页面关联起来。搜索作者，然后点击 **Link account** 并选择账户，或点击 **Unlink** 取消关联。已关联的账户可以编辑作者页面的简介、链接和支持链接。此功能适用于合作作者：尚无作者记录的人，可以通过其完整署名进行关联。

底层数据模型和提交生命周期，请参阅 [Content Commons 架构](/docs/developer/architecture/commons)页面。

## 小组邮件审批

在服务器管理员批准之前，教会无法发送由教会撰写的电子邮件（小组邮件、表单跟进、工作流邮件以及账号邀请）。这可以防止被机器人注册的教会利用共享的 ChurchApps 发信地址发送垃圾邮件。

1. 在服务器管理面板左侧列表中选择 **Churches**。
2. 每个教会都会显示一个 **Group Email**（小组邮件）标签：**Approved**（已批准，绿色）或 **Not approved**（未批准，空心样式）。
3. 点击该标签并确认，即可批准教会，或撤销批准。

教会工作人员可以在 B1 Admin 的发送电子邮件对话框中点击 **Request review**（请求审核）来申请批准。该请求会以电子邮件形式发送到支持邮箱，并列出教会名称、ID、注册日期、所在地以及申请人。每个教会每周可以提交一次请求。每日配额以及退信和投诉自动暂停的规则，请参阅[教会撰写邮件的限制](/docs/developer/architecture/notifications#church-authored-email-limits)。

## 记分卡 {#scorecard}

**记分卡**板块取代了 Usage Trends。它为最近 12 个完整月份各提供一行：

- **Signed In** -- 某人登录 B1 Admin、B1、Lessons.church 或 FreePlay 的教会，并按产品分别计数。FreePlay 电视也计入。
- **FreeShow** -- 估算值，因为 FreeShow 没有登录功能：根据 Google Analytics，当月打开过它的电脑数量除以 3。
- **Active Churches** -- 已登录的教会加上 FreeShow 估算值。
- **Countries** -- 已登录教会所在的国家。
- **New That Stayed** -- 在该月注册的教会中，其前 90 天内有 5 天或以上登录过的教会数量。在所有教会都满 90 天之前，此项为空。
- **Cost Per Church** 和 **Equivalent Per Church** -- 服务每个活跃教会的成本，以及一个普通教会为类似工具所需支付的费用。

将鼠标指向带下划线的数字，即可查看其计算方式。表格下方的 **What the numbers mean** 会解释每一列的含义。依赖 FreeShow 的列在 Google Analytics 连接到服务器之前将保持为空。

## 新教会报告 {#new-churches-report}

要查看有多少新教会持续使用 B1，请在 B1 Admin 中打开 `/admin/report/newChurches`。该报告没有菜单入口。选择 **Start Date**（开始日期）和 **Application**（应用），报告会按月显示以下内容：

- 注册的教会数量
- 在另一天回来使用的教会数量
- 登录天数达到 5 天或以上的教会数量
- 在之后某个月登录过的教会数量

最近一个月的数字总是偏低，因为这些教会回来使用的时间还很短。

## 数据库迁移 {#database-migrations}

**Database Migrations** 标签页已无需管理任何内容。API 将数据存储在 SQLite 文件中，并会自行升级（参见[架构变更](/docs/developer/api/database#schema-changes)）。该标签页仅显示以下说明："SQLite databases are upgraded automatically when the server opens them. No manual migration is required."

`GET /membership/serverHealth/migrations` 仍会回应，返回 `storage: "sqlite"` 和空的 `modules` 列表。执行、检测或记录迁移的路由已被移除。

## 向已连接的应用委派服务器管理权限 {#oauth-delegation}

通过 OAuth 连接的应用（例如 [Claude 连接器](/docs/b1-admin/integrations/claude)）默认绝不会获得您的 **Server.Admin** 权限。当服务器管理员连接一个自行注册的应用时，B1 Admin 授权页面会新增一个 **Grant full server admin access** 复选框。勾选后，该应用将获得您在教会中的全部权限，以及服务器范围的管理权限，包括影响其他教会的更改。其访问令牌最多有效 15 分钟，而一旦您失去 **Server.Admin** 权限，续期便会失败。请仅为您信任的应用启用此选项。完整规则请参阅[服务器管理员委派](/docs/developer/api/connected-apps#server-admin-delegation)。

## 相关页面

- [身份验证与权限](/docs/developer/api/endpoints/authentication) —— 权限模型与 JWT 身份验证
- [Membership 端点](/docs/developer/api/endpoints/membership) —— 用户与教会管理 API
- [审计日志](/docs/b1-admin/reports/audit-log) —— 查看某教会的活动日志
- [Content Commons 架构](/docs/developer/architecture/commons) —— 共享资源模型与审核生命周期
