---
title: "搜索人员"
description: "按姓名搜索 B1 Admin 的人员通讯录，在表格视图中排序和选择列，使用高级搜索构建筛选条件，并将结果导出为 CSV。"
---

# 搜索人员

<div class="article-intro">

**People** 页面以可搜索的家庭列表形式显示你的教会通讯录，也可以以可排序的表格形式显示各个人员。你可以快速找到教会中的任何人，自定义显示的信息，并导出搜索结果。高效的搜索对于日常教会管理工作至关重要，例如跟进访客、准备联系人名单以及管理成员记录。

</div>

## 培训视频

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>开始之前</h4>

- 你需要一个拥有查看人员权限的 B1 Admin 账户。如果你不确定自己的访问级别，请参阅[角色与权限](roles-permissions.md)。
- 你的教会通讯录中应该已有人员。如果你还没有添加任何人，请参阅[添加人员](adding-people.md)或[导入数据](importing-data.md)。

</div>

## 家庭视图与表格视图

People 页面按**家庭**列出你的通讯录，并按字母顺序分组。每一行显示该家庭的照片、家庭名称（例如“The Smith Family”）以及家庭中每个人的姓名。点击某个家庭可打开户主的档案，或点击任何成员的姓名以打开该人员的档案。列表上方的计数会显示当前显示了多少个家庭和多少人。

使用列表上方的 **View as** 切换按钮，可在 **Households** 和 **Table** 之间切换。**Table** 视图每行列出一个人，并可在此进行排序和选择列（见下文）。B1 会在该设备上记住你的选择。

在 **Table** 视图中，每个人的会籍状态会显示在其姓名下方。七种状态各有一种颜色，与该人员档案中使用的颜色相同。家庭角色被设为 **Child** 的人员，还会在状态旁边显示一个 **Child** 标签。若要将某人标记为儿童，请在其档案的[家庭面板](./adding-people.md#managing-households)中设置其角色。

默认情况下，页面只加载通讯录的前一部分。如果人数较多，请点击列表下方的 **Show All Members** 以加载所有人员。

### 不活跃及已故人员

会籍状态为 **Inactive** 或 **Deceased** 的人员默认不会显示在 People 页面中，以便列表只显示你当前正在服务的人员。若要显示他们，请开启 **View as** 切换按钮旁的 **Include inactive and deceased**。B1 会在该设备上记住此设置。

当搜索结果中排除了符合条件的不活跃或已故人员时，结果上方会显示一行提示，例如 **3 inactive or deceased people also match**。点击 **Show** 即可将他们包括在内。如果搜索或已保存的列表本身就按会籍状态进行筛选（例如 **Inactive** 列表），则始终会显示其所要求的状态。

## 快速搜索

People 页面顶部的 **Find a household or person** 搜索框可让你实时查找成员：

1. 点击 People 页面顶部的**搜索框**。
2. 开始输入姓名。
3. 结果会在你输入时自动筛选（有大约半秒的短暂延迟，以避免每次按键都触发搜索）。
4. 下方列表会更新，只显示匹配的结果。

点击搜索框下方的 **Clear**，即可重置搜索并重新显示整个通讯录。

:::tip
你无需按 Enter。停止输入后搜索会自动执行。
:::

## 排序结果

在 **Table** 视图中，人员默认按姓氏、再按名字排列。你可以点击任意列标题，以其他方式对通讯录进行排序：

1. 点击某个**列标题**（例如 **Name** 或 **Email**），即可按该列排序。
2. 再次点击同一标题，即可反转排序顺序。

第一次点击会按升序排列该列（A 到 Z、从年轻到年长、最早的日期在前），标题旁的箭头会显示排序方向。该列没有值的人员始终排在最后。这样便于按字母顺序、年龄或任何其他可见列查找人员。B1 会在该设备上记住排序方式，因此刷新页面或稍后返回时，表格仍保持相同的排序。

## 自定义列 {#customizing-columns}

并非所有信息都需要同时显示。你可以选择表格中显示哪些列：

1. 点击 People 页面标题中的 **Select columns** 图标。（列只适用于 **Table** 视图，因此勾选某一列也会将页面切换到 **Table** 视图。）
2. 勾选或取消勾选列，以显示或隐藏它们。**Standard** 选项卡提供以下列：
   - **Photo** 和 **Display Name**（默认显示）
   - **Last Name**、**First Name** 和 **Middle Name**
   - **Address**、**City**、**State/Province** 和 **Zip/Postal**
   - **Primary Email** 和 **Primary Phone**（手机号码；若没有手机号码，则显示家庭或工作电话）
   - **Birth Date**、**Birthday (No Year)** 和 **Age**
   - **Gender**、**Grade**、**School**、**Membership Status**、**Donor Number**、**Campus**、**Marital Status** 和 **Anniversary**
   - **Name Tag Notes**
   - **Date Added**——人员记录的创建时间
   - **Has Login**、**Login Email** 和 **Login Created** -- 该人员是否拥有 B1 账户、其用于登录的电子邮件，以及账户的创建日期（该日期可能早于其加入教会的日期）（仅在你有权查看人员时提供）
   - **Delete Option**——在每一行添加一个删除图标（仅当你有编辑人员的权限时才提供）
   **Donor Number** 默认未勾选。如果你的教会为奉献者编号，请开启此列，并点击其标题按该编号排序。
3. 表格会立即根据你的选择更新。点击 **Done**（或 **Close**）即可关闭 **Select Columns** 对话框。B1 会在该设备上记住你的列设置。

### 将自定义字段显示为列 {#showing-custom-fields-as-columns}

列选择器有两个选项卡：**Standard** 包含上面列出的内置列，**Custom** 则包含你教会的[自定义字段](../settings/custom-fields.md)，以及任何人员表单中的问题。在 **Custom** 选项卡中勾选某个自定义字段，即可将其添加为一列，每个人在该字段上的值都会显示在表格中。显示方式与人员档案上的相同：是/否字段显示 *Yes* 或 *No*，多项选择字段显示该选项的标签，日期则以简短日期格式显示。没有该字段值的人员，单元格会显示为空白。


## 导出搜索结果

你随时都可以将当前搜索结果下载为 CSV 文件：

1. 应用你想要的任何搜索或筛选条件。
2. 点击 People 页面标题中的 **Export** 按钮。
3. 系统会将 CSV 文件下载到你的电脑上，可直接在 Excel、Google Sheets 或任何电子表格应用中打开。

有关导出的更多详情，请参阅[导出数据](./exporting-data.md)。

:::tip
对于更高级的查询，例如查找过去三个月内未到访的所有人，可以尝试 [AI 搜索](./ai-search.md)功能，它允许你使用自然语言提问进行搜索。
:::

## 高级搜索 {#advanced-search}

高级搜索允许你通过组合多个条件来构建精确的筛选器。点击 People 页面搜索框下方的 **Advanced** 即可打开它，然后展开一个类别，勾选你想要筛选的字段（点击字段名称或其复选框均可），并为每个字段选择运算符和值。类别包括 **Names**、**Demographics**（包括 **Grade** 和 **School**）、**Contact Information**、**Membership & Groups**（会籍状态、校区、添加日期、是否拥有登录账户、小组成员资格和小组类别）、**Activity**（奉献和考勤）以及 **Custom Fields**。

没有搜索按钮：你更改筛选条件后，结果会在大约半秒后自动更新，并且人员必须符合你勾选的所有筛选条件。已开启的筛选条件会以标签的形式显示在类别上方——点击标签上的 **x** 即可移除该筛选条件，或点击 **Clear All** 全部移除。再次点击 **Advanced** 即可隐藏面板。

**Membership Status** 允许你同时选择多个状态。选择 **is any of** 可查找符合任一已勾选状态的人员（例如同时包括 Members 和 Regular Attendees），选择 **is none of** 则可查找除这些状态之外的所有人（例如所有不是 Visitor 的人）。**Grade** 的用法相同，提供 **is any of** / **is none of** 以及年级列表；**School** 则是文本筛选。

**Group Category**（位于 **Membership & Groups** 下，紧接在 **Group Member** 之后）可查找属于某类别中任一小组的人员。选择一个类别（例如 Homegroups）并使用 **is member of**，或使用 **is not member of** 查找不属于这些小组中任何一个的人员。只有当你可以查看小组成员，并且你的教会的小组设有类别时，此选项才会出现。事工团队不作为类别列出。

**Birth Month** 和 **Anniversary Month** 包括 **This month** 选项。使用此选项的[已保存列表](./lists.md)会始终按照日历运作，因此“本月生日”列表无需编辑即可在 12 月显示 12 月的生日。

若要查找新加入的人员，请打开 **Membership & Groups** 并勾选 **Date Added**。它默认为 **in the last N days**，并已填入 30，因此只需一次点击即可找到上个月添加的所有人员；你可以更改天数，或切换为 *equals / after / before* 以选择某个日期。**Birth Date** 和 **Anniversary** 同样提供 **in the last N days**。Date Added 仅会为 2026 年 10 月下旬之后创建的人员记录；更早加入的人员没有此日期，因此此筛选器无法找到他们。

按 **Has Login**（位于 **Membership & Groups** 之下）可找到拥有 B1 账户（**Yes**）或尚未拥有账户（**No**）的人。将 **No** 搜索结果保存为[列表](./lists.md)，以便跟踪哪些人仍需邀请。仅当你有权查看人员时，此选项才会出现。

### 查找未奉献的人员

在 **Activity** 下，勾选 **Member Donations** 并点击 **Configure**。在 **Type** 框中选择：

- **has donated (in general)** 或 **has donated to**（选择一个 **Fund**），以查找奉献者；或
- **has not donated (in general)** 或 **has not donated to**（选择一个 **Fund**），以查找在该时间范围内没有奉献的人员。

设置 **From** 和 **To** 日期，然后点击 **Save**。对于“has not”类选项，筛选标签会显示为 *Not donated: ...*。你可以将其保存为实时[列表](./lists.md)，例如“今年尚未奉献的常规出席者”。**Member Donations** 仅对有权查看奉献的员工可见。

**Custom Fields** 类别列出你教会的[自定义字段](../settings/custom-fields.md)——即你的教会在[自定义包](../settings/customizations.md)中定义的、用于追踪自身信息的人员字段（例如背景调查到期日）。所提供的运算符与每个字段的类型相匹配：文本字段支持 *contains / equals / starts with / ends with*，数字字段支持比较运算符，日期字段支持 *equals / after / before*，是/否和多项选择字段则让你选择一个值。你可以在此筛选的任何字段，都可以保存为实时[列表](./lists.md)。

## 可能的重复项 {#possible-duplicates}

有编辑人员权限的员工会在已保存列表的行中、**Everyone** 旁边看到 **Possible duplicates** 按钮。点击它即可查看可能是同一人的记录对。B1 会在以下情况将两人列为可能的重复项：名字相同，且电子邮件或电话号码相同；或者名字、姓氏和出生日期都相同。（仅共享家庭电话或电子邮件不足以构成匹配，因此配偶和子女不会被列出。）

每一对记录都会显示两人的姓名、电子邮件、电话、出生日期以及 **Added** 日期，并注明匹配的依据（例如 *Same email, phone*）。点击姓名即可打开该人员的记录。

1. 点击某一对旁边的 **Merge**。
2. 合并对话框会打开，并将较早添加的记录设为要保留的记录（如果其中一人是你自己的记录，则保留你自己的记录）。
3. 处理两条记录有差异的字段，然后点击 **Confirm**。

合并会将另一条记录的所有内容转移到你保留的那条记录上。合并完成后，列表会重新加载。如果未找到任何重复项，页面会显示“No possible duplicates found”。点击 **Everyone** 即可返回你的通讯录。

:::tip
在大规模[导入](./importing-data.md)之后，请检查 **Possible duplicates**，以找出重复录入的人员。若要在新增人员时防止产生重复记录，请参阅[重复项提醒](./adding-people.md#duplicate-warnings)。
:::

## 将搜索保存为列表

运行一次返回至少一位人员的搜索后，People 页面标题中会出现 **Save as List** 按钮（对有编辑人员权限的员工可见）。点击它即可以指定名称和可选类别保存当前查询，以便将来在任何会话中快速重新加载。详情请参阅[已保存列表](./lists.md)。
