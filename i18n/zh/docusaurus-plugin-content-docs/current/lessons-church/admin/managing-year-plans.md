---
title: "管理年度计划"
description: "在 Lessons.church 中创建每周课程的年度计划，将周次与复活节或圣诞节对齐，并发布供教会在 B1 Admin 中应用。"
---

# 管理年度计划

<div class="article-intro">

年度计划是一个有序的课程列表 — 第 1 周、第 2 周、第 3 周 — 教会在 B1 Admin 中应用。您可以为库中的任何课程发布计划。计划存储在数据库中，不与日历年份相关联。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 拥有 Lessons.church 的管理员权限
- 至少拥有一个[项目](./managing-programs.md)与发布的课程

</div>

## 创建计划

1. 打开**Admin**，然后在二级菜单中点击**Year Plans**（年度计划）。**Plans**（计划）列表会将每个计划显示为**Published**（已发布）或**Draft**（草稿）。
2. 单击**Add**（添加）。**New Plan**（新计划）表单会在列表旁边打开。
3. 输入**Name**（名称）（例如"初等部 2026–27"或"高压年份 1"）和可选的**Slug**（网址标识）。
4. 可选设置**Default venue preference**（默认地点偏好）— 逗号分隔的地点名称；添加周时，与课程场地相匹配的第一个名称会被预先选中。
5. 可选设置**Year starts in**（年份开始于）（例如一月），使教会可以按真实的日历年份应用计划。若计划从任意日期开始，请保持为 **Not calendar-anchored**（不与日历对齐）。
6. 当教会应当在 B1 Admin 中看到计划时，勾选 **Publish (visible to churches in B1 Admin)**（发布（教会可在 B1 Admin 中看到））。若为草稿，请保持关闭。
7. 在 **Add a week from any curriculum**（从任意课程添加一周）下，选择**Source**（来源）（Lessons.church 或您的某个外部提供商），然后选择**Program**（课程系列）、**Study**（学习单元）、**Lesson**（课程）和 **Venue**（地点），并单击**Add**。单个计划可以混合不同的课程系列和提供商。每一周都会在表格中显示其周次、课程和地点；使用箭头重新排序，使用垃圾桶图标删除。
8. 对于季节性学习单元，将某一周的 **Anchor**（锚点）设置为 **Easter**（复活节）或 **Christmas**（圣诞节）。将学习单元的最后一周设为锚点，使该系列恰好落在该节日之前的主日。
9. 单击**Save**（保存）。

之后要编辑计划，请点击 **Plans** 列表中的计划名称；要删除，请点击其 **Delete** 图标并确认。

教会从 **B1 Admin → 服务 → 计划 → 安排课程 → 应用年度计划** 应用已发布的计划。与日历对齐的计划会要求输入目标年份和日期范围；其他计划仍使用第一周日期和周数。之后，教会在那里编辑各个周；FreePlay 播放计划上的任何内容。

## 相关文章

- [安排课程](../../b1-admin/serving/scheduling-lessons.md) -- 教会如何在 B1 Admin 中应用年度计划
