---
title: "表单访问与权限"
description: "了解在 B1 Admin 中谁可以构建、管理、填写和读取每个表单：全教会表单权限、每个表单的成员、公开与受限访问、可用日期，以及关联小组的负责人。"
---

# 表单访问与权限

<div class="article-intro">

表单访问分两个层级。角色上的全教会权限决定谁可以打开表单页面并总体管理表单；每个独立表单还可以拥有自己的 **Form Members**（表单成员），仅对该表单拥有 **Admin** 或 **View Only** 访问权限。此外，表单的 **Form Access**（表单访问）和可用日期决定谁可以填写它。本页将这些规则整合在一起，以便您为每个人精确授予所需的访问权限。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 权限授予 **Settings > Roles**（设置 > 角色）下的角色。请参阅[配置权限](../settings/roles-permissions.md#configuring-permissions)。
- 每个表单的访问权限在独立表单的 **Form Members** 标签中设置。请参阅[管理表单成员](./creating-forms.md#managing-form-members)。

</div>

## 全教会权限 {#church-wide-permissions}

角色的 **Forms and Plans**（表单与计划）部分中有两项权限，控制全教会的表单：

- **Form Admin**（表单管理员）-- 完全控制每个表单，包括 People 表单和独立表单：创建、编辑设置、构建问题、管理表单成员、读取和导出提交内容、复制、归档、恢复和删除。表单管理员还可以看到每个已归档的表单，以及[小组页面](../groups/group-page.md#linked-forms)上的 **Linked forms**（已关联的表单）部分。
- **Edit Forms**（编辑表单）-- 完全控制 **People** 表单（从人员记录中填写的表单），并可添加新表单。对于独立表单，拥有 **Edit Forms** 的人员只能看到并管理他们已被添加为[表单成员](#per-form-members)的表单；其他独立表单不会出现在他们的列表中。

要打开表单页面，人员至少需要这两项权限之一。两者都没有的人员，即使是某个表单的成员，也只会看到权限提示，而不是列表。

:::tip
将员工或志愿者添加为表单成员时，也请为其角色授予 **Edit Forms**，以便他们能进入表单页面并找到该表单。若没有此权限，他们只能通过表单的直接链接打开它。
:::

## 每个表单的成员 {#per-form-members}

独立表单有一个 **Form Members** 标签，您可以在其中授予个别人员对该表单的访问权限。每位成员都拥有以下两种角色之一：

- **Admin**（管理员）-- 可以在该表单上执行表单管理员能做的一切：编辑其设置（**Edit Form**）、添加和重新排列问题、管理其成员、读取、导出和打印提交内容，以及复制或归档该表单。
- **View Only**（仅查看）-- 只能在 **Form Submissions** 标签上读取、导出和打印该表单的提交内容，其他一概不能。新成员默认为 **View Only**。

每位成员还有一个 **Email Notification**（电子邮件通知）开关。开启后，该人员每次收到表单提交时都会收到一封电子邮件，这对访客卡或代祷请求表单很有用。

People 表单没有 **Form Members** 标签；访问这些表单只能通过上述全教会权限。

## 每个人看到的内容 {#what-each-person-sees}

表单页面最多显示三个标签，具体取决于您获得访问权限的方式：

| 标签或操作 | Form Admin | Edit Forms（People 表单） | 表单成员：Admin | 表单成员：View Only |
|---------------|------------|---------------------------|--------------------|------------------------|
| **Questions** 标签 | 是 | 是 | 是 | 否 |
| **Form Members** 标签（仅限独立表单） | 是 | -- | 是 | 否 |
| **Form Submissions** 标签 | 是 | 否（应从该人员的记录中读取其回答） | 是 | 是 |
| **Edit Form** 设置、**Edit**、**Duplicate**、**Archive**、**Restore** | 是 | 是 | 是 | 否 |
| **Print** 空白表单并显示 **QR Code** | 是 | 是 | 是 | 是 |

当只有一个标签可用时，标签栏会隐藏，该标签直接显示。列表操作请参阅[表单页面](./index.md#the-forms-page)，提交内容标签请参阅[管理提交内容](./managing-submissions.md)。

:::info
拥有 **Edit Forms** 但没有 **Form Admin** 的人员，在 People 表单上不会获得 **Form Submissions** 标签。他们应改为从该人员记录的 **Forms**（表单）部分读取每个人的回答。请参阅[处理表单](../people/adding-people.md#working-with-forms)。
:::

## 关联小组的负责人 {#leaders-of-a-linked-group}

当独立表单[关联到小组](./creating-forms.md#linking-a-form-to-a-group)时，小组负责人可以在 B1.church 的小组页面上读取和打印其提交内容，而无需成为表单成员，也无需任何表单权限。在 B1 Admin 中，他们会在小组的 **Linked forms** 部分看到该表单，但除非他们同时拥有上述任一权限，否则无法打开或更改它。负责人永远不能编辑已关联的表单；若要让负责人管理表单本身，请将其添加为 **Admin** 表单成员。

## 谁可以填写表单 {#who-can-fill-in-a-form}

谁可以提交表单，与谁可以管理表单是两个不同的问题：

- **People 表单**由工作人员在 B1 Admin 中从人员记录填写。它们没有公开链接。
- **独立表单**有公开网址。其 **Form Access**（表单访问）设置决定谁可以打开它：
  - **Public**（公开）-- 任何拥有链接的人，无论是否登录。在公开表单上未登录付款的人员必须通过 **I'm not a robot**（我不是机器人）验证。
  - **Restricted**（受限）-- 此人必须先登录您教会的 B1.church 网站。已登录的教会成员可以提交；任何有权管理该表单的人也可以提交。
- **Set Form Availability Timeframe**（设置表单可用时段）-- 选择 **Yes** 并设置 **Availability Start Date**（可用开始日期）和 **Availability End Date**（可用结束日期）后，表单只会在这些日期之间接受提交（结束日期整天计入）。在此之外，表单即为关闭：公开页面不会接受提交，小组页面会将该表单显示为 **Closed**（已关闭）。有权管理该表单的人员在关闭期间仍可提交，例如录入逾期的纸质报名表。已归档的表单会从小组页面中消失。
- 通过 **Form** 元素嵌入您网站的表单，遵循与公开网址相同的访问和可用性规则。

这些设置的位置请参阅[配置表单属性](./creating-forms.md#configuring-form-properties)。

## 相关文章

- [创建表单](./creating-forms.md)——构建表单、将其关联到小组并管理表单成员
- [管理提交内容](./managing-submissions.md)——读取、导出和重新分配回复
- [角色与权限](../settings/roles-permissions.md)——向角色授予 **Form Admin** 和 **Edit Forms**
