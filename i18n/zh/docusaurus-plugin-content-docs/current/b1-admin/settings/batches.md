---
title: "批次"
description: "检视在 B1 Admin 中执行的批量导入与批量人员操作，查看每次操作影响了哪些记录，并可在 30 天内撤销批次。"
---

# 批次

<div class="article-intro">

B1 Admin 中的每项批量更改都会被记录为一个**批次**：从 B1 Transfer 工具进行的导入、人员的批量更新或批量删除，或是一次新增或移除多位小组成员。**批次**页面会列出这些批次，准确显示每个批次影响了哪些记录，并让你撤销出错的批次，将受影响的记录恢复为之前的状态。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要 **Edit Church Settings**（编辑教会设置）权限（位于角色权限的 **Content** 部分）。它会开启**设置**菜单，其中包括**批次**。请参阅[角色与权限](./roles-permissions.md)。
- 这里不是奉献批次。奉献与存款批次位于 **Donations > Batches**（奉献 > 批次）下；请参阅[奉献批次](../donations/batches.md)。

</div>

## 打开批次页面

1. 打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），并展开 **Settings**（设置）。
2. 点击 **Batches**（批次）。你也可以直接前往 **/settings/batches**，或在跳转菜单的搜索中输入"batch jobs"或"bulk edits"。

页面标题为 **Batches**，副标题为 *Review and undo bulk imports and actions*（检视并撤销批量导入与操作）。它会列出最近的 500 个批次，最新的排在最前。在执行任何批量操作或导入之前，页面会显示 **No batches found**（找不到批次）。

## 什么会建立批次

| 位置 | 你所执行的操作 | 批次标签 | 来源 |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | 将人员、小组、奉献、出勤或表单导入你的 **B1 Database** | *Import from `<source>` `<date>`*（例如 *Import from Breeze 11/24/2026*） | `import` |
| [人员批量操作](../people/bulk-editing.md) | **Set Membership Status**（设置会员状态）、**Set Marital Status**（设置婚姻状况）、**Set Gender**（设置性别）、**Set Directory Opt-Out**（设置通讯录退出）或 **Set Campus**（设置校区） | *Bulk update N people* | `bulk-update` |
| [人员批量操作](../people/bulk-editing.md) | 对所选人员执行 **Delete**（删除） | *Bulk delete N people* | `bulk-delete` |
| [人员批量操作](../people/bulk-editing.md) | **Add to Group**（加入小组） | *Add N group members* | `bulk-add` |
| [人员批量操作](../people/bulk-editing.md) | **Remove from Group**（从小组移除） | *Remove N group members* | `bulk-remove` |

批量 **Set Custom Field**（设置自定义栏位）和 **Add to Workflow**（加入工作流程），以及你逐笔更改记录的操作，都不会建立批次。这些操作会以一般条目的形式显示在[审计日志](../reports/audit-log.md)中。

:::info
只有当导入开始时转移工具能够连接到 B1，导入才会被记录为批次。如果无法连接，导入仍会执行，但不会出现在此页面上，也无法在此撤销。
:::

## 阅读列表

每一行会显示：

- **Label**（标签）——该批次所执行的操作，如上表所列。
- **Source**（来源）——`import`、`bulk-update`、`bulk-delete`、`bulk-add` 或 `bulk-remove`。
- **Status**（状态）——操作仍在进行时为 **open**（进行中），完成后为 **completed**（已完成），成功撤销后为 **undone**（已撤销），撤销时若恢复了部分记录但跳过或失败了其他记录，则为 **partial**（部分完成），或为 **failed**（失败）。
- **Items**（项目）——该批次影响的记录数量。
- **Created**（建立时间）——执行的日期与时间。
- **Creator**（建立者）——执行该批次的用户账户 ID。
- **Actions**（操作）——**View Results**（查看结果），以及状态为 **completed** 的批次可使用的 **Undo**（撤销）。

## 查看批次更改了什么

在某一行点击 **View Results**（查看结果）。**Batch Results**（批次结果）对话框会列出该批次写入的每一笔审计条目，每条记录一行，包括 **Date**（日期）、**Action**（操作，例如 *Person Saved* 或 *Group Member Deleted*）、**Entity Type**（实体类型），以及 **Entity ID**（实体 ID）。若该批次未写入任何内容，对话框会显示 **No records in this batch**（此批次没有记录）。完成后点击 **Close**（关闭）。

若要查看其中某笔记录的旧值与新值，请打开[审计日志](../reports/audit-log.md)并展开对应的条目。

## 撤销批次

撤销会将该批次影响的每笔记录恢复为批次执行前的状态：由该批次建立的记录会被删除，被更改的记录会恢复先前的值，而被删除的记录则会被还原。

1. 在该批次的那一行，点击 **Undo**（撤销）。只有状态为 **completed** 的批次才会提供此操作，且仅限批次执行后 **30 天**之内。
2. 阅读警告：*Records modified since this batch was created will be skipped. This cannot be reversed.*（自此批次建立后被修改的记录将被跳过。此操作无法逆转。）对话框接着会询问 *Undo batch "`<label>`"? This will restore affected records to their state before the batch.*（要撤销批次"`<label>`"吗？这会将受影响的记录恢复为批次执行前的状态。）
3. 点击 **Undo**。处理期间按钮会显示 **Undoing...**（撤销中...）；请保持对话框开启，直到完成为止。

完成后，对话框会报告结果：

- **Restored N record(s).**（已恢复 N 笔记录。）——全部恢复时以绿色显示；若有任何记录被跳过或失败，则以琥珀色显示。
- **Skipped (N)**（已跳过 (N)）——批次执行后被他人编辑过的记录。B1 会保留这些记录，以免撤销覆盖较新的更改。每一笔都会依实体类型与 ID 列出，方便你人工检视。
- **Failed (N)**（失败 (N)）——B1 无法恢复的记录，并附有原因。常见原因是审计条目的详细信息过大而无法保存（会显示 *truncated snapshot*（已截断的快照）；审计日志会将其标记为 *Details were truncated and this entry cannot be undone*（详细信息已截断，此条目无法撤销）），或是某种无法回滚的记录类型。

点击 **Close**（关闭）。全部恢复时，批次状态会变为 **undone**；若有任何记录被跳过或失败，则变为 **partial**。每笔被恢复的记录，也会在审计日志中获得各自的 *undone* 条目，因此撤销操作本身也可以追溯。

:::warning
撤销本身同样是永久性的：没有"重做"。请先使用 **View Results** 确认这就是你要撤销的批次；并请记住，自批次执行后被任何人触碰过的记录会被跳过，而不会被恢复。
:::

:::tip
如果一次大型导入的结果有误（人员重复、会员状态错误、栏位映射错误），请在此撤销该导入批次，修正来源文件后再重新导入，而不要手动逐一删除人员。对于从不同导入中重复进入的人员，请改用[可能的重复项](../people/searching-people.md#possible-duplicates)。
:::

## 相关文章

- [审计日志](../reports/audit-log.md)——每个批次条目所来自的完整更改历史
- [批量编辑人员](../people/bulk-editing.md)——会建立批量更新、批量删除、批量新增与批量移除批次的操作
- [导入资料](../people/importing-data.md)——会建立导入批次的 B1 Transfer 导入
- [奉献批次](../donations/batches.md)——奉献下的奉献批次，这是另一回事
