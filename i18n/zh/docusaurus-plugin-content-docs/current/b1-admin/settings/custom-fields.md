---
title: "自定义字段"
description: "在 B1 Admin 中追踪额外的人员信息，如背景调查到期日期或 T 恤尺码。自定义字段在自定义配置包中定义，然后据此进行搜索和筛选。"
---

# 自定义字段

<div class="article-intro">

**Custom Fields**（自定义字段）让你可以在每份人员记录上追踪自己的信息 -- 包括 B1 没有内置字段的内容，例如背景调查到期日期、T 恤尺码或洗礼班状态。你可以在[自定义配置包](./customizations.md)中定义人员字段，然后在每位人员的资料中填写数值，并据此进行搜索或建立列表。这取代了过去为了保存单条自定义数据而专门创建人员表单的变通做法。

</div>

## 培训视频

<YouTube id="yUfDEbp2HQ4" title="在 B1 中使用自定义字段、批量编辑和导出" next="在 B1 中创建小组并添加成员" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info 自定义字段已移入自定义配置
B1 Admin 的设置中不再有单独的 **Custom Fields**（自定义字段）部分，因此视频中展示的是旧版界面。人员字段现在改在 **Customizations**（自定义配置）部分中定义，与群组、基金、奉献及其他记录上的字段方式相同。教会在旧界面中创建的字段，连同其数值，已为你移入一个名为 **Custom Person Fields**（自定义人员字段）的配置包。旧的 **/settings/custom-fields** 链接会打开自定义配置部分。
:::

<div class="prereqs">
<h4>开始之前</h4>

- 你需要拥有 **Edit Church Settings**（编辑教会设置）权限才能打开设置页面、发布自定义配置包以及保存职称列表。填写人员的数值则需要 **People**（人员）编辑权限，拥有人员查看权限的人都可以看到这些数值。参见[角色与权限](./roles-permissions.md)。
- 在开始之前，请先确定你想追踪的内容，以及最适合的字段类型（文本、数字、日期、是/否或选择列表）。

</div>

## 打开自定义配置

在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），选择 **Settings > Settings**（设置 > 设置），然后在左侧列表中点击 **Customizations**（自定义配置），即可滚动到该部分。这里列出了你教会的自定义配置包，并显示每个配置包的版本、**Enabled**（启用）开关，以及用于编辑、查看历史、下载或删除的按钮。列表下方是 **Titles**（职称）卡片和 **Safe Mode**（安全模式）开关。

## 职称

自定义配置部分中的 **Titles**（职称）卡片列出了在 B1 Admin 和 B1 应用（个人资料编辑器和访客注册表单）中添加或编辑人员时，**Title**（职称）输入框中提供的选项。列表初始包含 Mr、Mrs、Miss、Ms、Dr、Prof、Rev 和 Pastor。

1. 在 **New title**（新职称）中输入职称（最多 10 个字符），例如 *Deacon*（执事）或 *Elder*（长老），然后点击 **Add Title**（添加职称）。
2. 若要从列表中移除某个职称，请点击其标签上的 **×**。
3. 点击 **Save**（保存）。随后会显示 *Titles saved.*（职称已保存。）消息以确认更改。如果添加的职称已在列表中，则会显示 *That title is already in the list.*（该职称已在列表中。）

:::tip
职称输入框仍然允许手动输入，因此工作人员和会员可以输入列表中没有的职称。从列表中移除某个职称，不会更改已经使用该职称的人员。
:::

## 添加或更改字段

人员字段保存在配置包的 JSON 中的 `objects.person.fields` 下。每个字段都有一个永久的 `key`（键）、一个 `label`（标签，即工作人员看到的名称）和一个 `type`（类型）：

| 类型 | 保存的内容 | 旧自定义字段类型 |
|---|---|---|
| `text` | 自由输入的短文本 | Textbox |
| `number` | 整数 | Whole Number |
| `decimal` | 可包含小数的数字 | Decimal |
| `date` | 日历日期 | Date |
| `boolean` | 是或否的回答 | Yes/No |
| `select` | 选择列表（在 `choices` 中提供其选项） | Multiple Choice |

仅声明字段只会创建它。配置包还必须指定该字段的显示位置（例如人员联系方式旁的详细信息），以及编辑位置（人员的 **Edit** 表单）。[自定义配置](./customizations.md)中说明了具体做法，并附有可直接复制的完整示例。

要为从旧界面移入的字段添加新字段：

1. 在自定义配置部分中，点击 **Custom Person Fields**（自定义人员字段）配置包上的 **Edit JSON**（编辑 JSON）（铅笔）按钮。如果你的教会从未有过自定义字段，请改为点击 **Add Pack**（添加配置包），然后从入门配置包或某个示例开始。
2. 将字段添加到 `objects.person.fields` 中；然后按照现有字段的列出方式，将其添加到 `person.overview` 的 `identity.details` 插槽，以及 `person.edit` 的 `custom.sections` 插槽中。
3. 修正编辑器显示的所有错误（每个错误都会指出 JSON 中的确切位置），然后点击 **Publish**（发布）。随后会显示消息确认新版本。

若要重命名字段，请更改其 `label`，而不是 `key`：数值是按键保存的，新的键会从空白开始。

:::tip
你无需自己编写 JSON。在配置包上点击 **Download .json**（下载 .json），将该文件和[自定义配置](./customizations.md)页面提供给 AI 助手，并描述你想要的字段。将其回复粘贴到编辑器中，编辑器会在发布前进行检查。
:::

## 删除字段

从配置包中删除该字段（以及它的显示位置），然后发布。该字段会被归档：它会从个人资料、表单和搜索中消失，但其存储的数值会被保留。删除整个配置包的方式相同：仅由该配置包定义的字段会被归档，其数值会被保留。每个配置包都保留其版本历史，因此可以使用 **History / Rollback**（历史 / 回滚）恢复较早的版本。

## 为人员填写数值

每个字段都会显示在其配置包所指定的位置。从旧的自定义字段界面移入的字段，与每位人员记录上的内置信息显示在一起。

1. 在 **People**（人员）中打开某位人员的记录。
2. 点击个人资料左侧、人员联系方式下方的 **Edit**（编辑）按钮。
3. 滚动到编辑表单底部，为每个字段填写数值。每个字段都会显示与其类型相符的输入控件 -- 日期字段为日期选择器，是/否字段为是/否选项，选择列表字段为选择列表，依此类推。
4. 点击 **Save**（保存）。你的自定义字段数值会与该人员的其他信息一同保存。

回到个人资料页面后，任何已有数值的字段都会显示在人员联系方式下方。留空的字段会被隐藏。

:::tip
经典用途是志愿者安全：创建一个名为 *Background check expires*（背景调查到期）的**日期**字段，记录每位志愿者的日期，然后建立一个[已保存列表](../people/lists.md)，用于标记日期已过的人员。
:::

## 基于自定义字段进行搜索和建立列表

自定义字段完全支持搜索：

1. 在 **People** 页面上，打开[高级搜索](../people/searching-people.md)。
2. 展开 **Custom Fields** 类别。
3. 勾选你要筛选的字段，选择运算符并输入数值。提供的运算符与字段类型相匹配：
   - **Textbox**（文本框）-- contains（包含）、equals（等于）、starts with（以……开头）、ends with（以……结尾）。
   - **Whole Number / Decimal**（整数 / 小数）-- equals（等于）、greater than（大于）、greater than or equal（大于或等于）、less than（小于）、less than or equal（小于或等于）。
   - **Date**（日期）-- equals（等于）、after（晚于，即大于）、before（早于，即小于）。
   - **Yes/No**（是/否）-- equals Yes（等于是）或 equals No（等于否）。
   - **Multiple Choice**（多项选择）-- equals（等于）或 contains（包含）其中一个选项。

你可以将任何自定义字段搜索保存为[列表](../people/lists.md)。列表是实时查询，因此基于 *Background check expires is before today*（背景调查到期早于今天）建立的列表，每次打开时都会重新检查每位人员 -- 无需手动维护。

## 将自定义字段显示为列

若要一次查看所有人的某个字段数值，可以将其添加为 **People** 页面上的一列。将 **View as**（查看方式）切换为 **Table**（表格），点击页面标题中的 **Select columns**（选择列）图标，切换到 **Custom**（自定义）标签页，然后勾选该字段。每个人的数值都会显示在内置列旁边的独立一列中。参见[将自定义字段显示为列](../people/searching-people.md#showing-custom-fields-as-columns)。

## 导出自定义字段

**People** 页面上的 **Export**（导出）按钮会包含你的自定义字段。`people.csv` 文件会为每个字段添加一列，位于标准列之后，列标题为字段名称。日期以短日期格式写入，是/否回答写为 *Yes* 或 *No*，多项选择的答案写为选项的标签。参见[从人员页面导出](../people/exporting-data.md#exporting-from-the-people-page)。

## 通过工作流设置自定义字段

[工作流](../serving/workflows.md)的步骤可以为你填写自定义字段。在该步骤中添加 **Set Field**（设置字段）操作，在 **Custom fields**（自定义字段）下选择字段，然后选择数值。数值框与字段类型相匹配，因此是/否字段会提供 **Yes** 和 **No**，多项选择字段会提供其选项。参见[设置字段](../serving/workflows.md#setting-a-field)。

如果你删除了某个被 **Set Field** 操作使用的自定义字段，该操作将不再设置任何内容。步骤编辑器会标记提示：*This custom field no longer exists, so nothing will be set. Pick another field.*（此自定义字段已不存在，因此不会设置任何内容。请选择其他字段。）

## 合并时的处理

当你[合并两份人员记录](../people/adding-people.md)时，自定义字段的数值会自动转移。保留的那位人员会保留其自身的数值；对于仅被删除的那位人员有数值的字段，该数值会被复制过来，因此不会丢失任何信息。

## 相关文章

- [搜索人员](../people/searching-people.md) -- 高级搜索（包括自定义字段类别），以及将自定义字段显示为列
- [已保存列表](../people/lists.md) -- 保存自定义字段搜索并实时重新运行
- [自定义配置](./customizations.md) -- 编写用于定义和放置字段的配置包
- [角色与权限](./roles-permissions.md) -- 谁可以定义字段和编辑数值
- [创建表单](../forms/creating-forms.md) -- 适用于需要收集多个问题的数据，此时完整表单比单个字段更合适
