---
title: "房间、资源与排期"
description: "在 B1 Admin 中设置房间、设备、封锁时段和活动模板，让小组可以申请预订，由你审批以避免重复预订。"
---

# 房间、资源与排期

<div class="article-intro">

房间和资源功能让你跟踪教会可预订的场地和设备。当某个小组或团队希望为活动使用房间或借用资源时，可以通过 B1 提出申请，而你则可以批准或拒绝这些申请，以避免重复预订。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要 **Edit Content** 权限
- 设置好将提交预订申请的[小组](../groups/creating-groups.md)

</div>

## 打开房间与资源 {#opening-rooms--resources}

在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Calendars**，然后点击 **Rooms & Resources**（或前往 **/calendars/rooms**）。该页面有四个标签：**Rooms**、**Resources**、**Blockouts** 和 **Templates**。页面顶部的添加按钮会随所选标签变化（**Add Room**、**Add Resource**、**Add Blockout** 或 **Add Template**），**Find** 框可用于筛选当前列表：房间和资源按名称或类别筛选，封锁时段按其适用对象或原因筛选，模板按模板名称或活动标题筛选。*3 of 12 rooms* 之类的文字显示有多少项匹配，并附有 **Clear** 按钮，用于重置搜索及任何类别筛选。

点击 **Add** 会在列表下方打开表单；点击某一行的 **Edit** 则在列表上方打开。每个表单都有 **Save** 和 **Cancel** 按钮，已保存的项目还有 **Delete** 按钮，删除前会要求确认。

## 房间 {#rooms}

房间是可与日历活动一同预留的实体空间——例如礼拜堂、团契厅、教室等。

### 添加房间 {#adding-a-room}

1. 在 **Rooms** 标签中，点击页面顶部的 **Add Room**。
2. 输入 **Room Name**（房间名称）。
3. 可选择设置 **Capacity**（容纳人数，即最多可容纳的人数）和 **Description**（说明）。人们为活动选择房间时，这两项都会显示在房间旁边。你也可以选择或输入 **Category**（类别），例如 Sanctuary、Kitchen 或 AV。同一类别的房间在人们为活动选择房间时会归入同一标题下，并且该类别会成为本页面的一个筛选条件。
4. 如果预订需要审批，请设置 **Approval Group**（审批小组）。该小组成员提交的预订会自动获得批准；其他人的预订会显示为 **Pending**（待处理），直到在[审批](./approvals.md)页面获得批准，并且该小组的成员会收到关于新申请的电子邮件。若希望所有预订都自动批准，请保持为 **No approval needed**（无需审批）。
5. 点击 **Save**。

房间列表会显示每个房间的 **Room Name**、**Category**、**Capacity** 和 **Approval Group**。当任一房间设有类别时，标签下方会出现每个类别的筛选标签及其数量，例如 *Classroom (6)*，并按使用频率从高到低排列；点击某个标签即可只显示该类别的房间，再次点击则显示全部。切换标签会清除类别筛选。已关闭的房间会在其名称旁显示 **Inactive** 标记。

### 编辑或删除房间 {#editing-or-deleting-a-room}

将鼠标悬停在某个房间上并点击 **Edit**，进行修改后点击 **Save**。若要永久删除房间，请使用 **Delete**。删除房间也会同时删除其预订申请，因此它们不再显示在[日历审批](./approvals.md)页面中。

若某个房间因一段时间内关闭（例如装修、某个季节，或没有确定的恢复日期）而暂停使用，请关闭其 **Active** 开关并点击 **Save**，而不是将其删除。停用的房间会保留其详细信息和所有过往预订，但当有人安排活动或申请房间时，它不再出现在房间列表中。重新开启该开关即可使其再次可供预订。若房间只是在特定日期关闭，则使用封锁时段更为合适，因为它会保留在列表中，并在这些日期内有预订时发出警告。

## 资源 {#resources}

资源是可与活动一同预订的物品——例如音响设备、投影仪、椅子、面包车等。

### 添加资源 {#adding-a-resource}

1. 点击 **Resources** 标签，然后点击 **Add Resource**。
2. 输入 **Resource Name**（资源名称），并可选择填写 **Description**（说明）和 **Category**（类别）。类别会像房间一样，在人们为活动选择资源时将资源归入同一标题下。
3. 设置你拥有的 **Quantity**（数量）（例如 3 台投影仪）。每个活动默认预订一件；当资源有多件时，活动编辑器会显示 **Quantity** 框，以便一个活动预订多件。如果同一时段预订该资源的活动多于你拥有的数量，B1 会发出警告。
4. 如果资源外借需要有人签批，请设置 **Approval Group**（审批小组）。其运作方式与房间相同。
5. 点击 **Save**。

资源列表会显示 **Resource Name**、**Category**、**Quantity** 和 **Approval Group**，并带有与房间相同的类别标签。编辑或删除资源的方法与房间相同。资源也有一个 **Active** 开关：关闭它即可将资源移出资源列表，同时保留其详细信息和过往预订。

## 封锁时段 {#blockouts}

封锁时段可在特定时间内阻止房间或资源被预订——例如用于装修、保留时段或维护。

### 添加封锁时段 {#adding-a-blockout}

1. 点击 **Blockouts** 标签，然后点击 **Add Blockout**。
2. 在 **Applies To**（适用于）中，选择一个房间、一项资源，或 **All rooms & resources**（所有房间和资源）。
3. 设置封锁的 **Start** 和 **End** 日期/时间。在结束时间晚于开始时间之前，**Save** 保持禁用。
4. 可选择填写 **Reason**（原因）。它会在[可用性](./availability.md)日历上显示为 *Blocked: 原因*（若未填写原因，则改为显示房间或资源名称）。
5. 点击 **Save**。

封锁时段列表会显示 **Applies To**、**Start**、**End** 和 **Reason**。预订了被封锁房间或资源的活动，会在活动编辑器中显示冲突警告；该时段内的待处理申请，则会在[审批](./approvals.md)页面显示 **Conflicts** 标记。封锁时段只会发出警告，不会阻止保存。

## 活动模板 {#event-templates}

模板让你保存可重复使用的活动设置——包括标题、说明、时长、房间和资源——使你经常创建的活动每次都以相同的方式设置。

### 添加模板 {#adding-a-template}

1. 点击 **Templates** 标签，然后点击 **Add Template**。
2. 输入 **Template Name**（模板名称）（在选择模板时显示）。
3. 填写 **Event Title**（活动标题）、**Event Description**（活动说明）和 **Duration (minutes)**（时长，单位为分钟），用于新活动。
4. 可选择勾选要预订的 **Rooms**（房间）和 **Resources**（资源）。两个列表都按类别分组，且只显示启用中的房间和资源。每项资源每次预订一件。
5. 点击 **Save**。

模板列表会显示 **Template Name**、**Event Title** 和 **Duration (minutes)**。

创建新活动时，在活动编辑器的 **Template** 框中选择模板，即可填入标题、说明、房间和资源，并根据模板的时长设置结束时间（请先设置 **Start**；全天活动会忽略时长）。你仍需选择活动所属的 **Group**（小组），并且可以在保存前更改模板填入的任何内容。只有在至少存在一个模板后，**Template** 框才会出现。

## 相关文章 {#related-articles}

- [可用性日历](./availability.md)——一览所有预订，并直接预订房间或资源
- [日历审批](./approvals.md)——批准或拒绝房间和资源的预订申请
- [创建日历](./creating-calendars.md)——设置活动日历
- [创建小组](../groups/creating-groups.md)——设置可预订房间和资源的小组
