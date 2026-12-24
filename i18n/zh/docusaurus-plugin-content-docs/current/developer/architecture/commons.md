---
title: "内容公用库"
description: "用户提交的诗歌、课程和模板，如何通过 B1 Admin 服务器管理员中的共享审核队列，从提交流转到发布。"
---

# 内容公用库 — 共享资产库与审核

跨产品共享的用户提交内容（WorshipCommons 歌曲、Lessons.church 课程、FreeShow 模板、B1 网站模板）通过同一个审核队列处理，而非各产品各自的审核流程。本页介绍提交/批准的生命周期、共享的资产数据模型，以及审核功能所在的位置。

## 资产脊柱

无论属于哪个产品，每个公用库项目都由两张表承载：

- **`assets`** — 公开身份记录。`status`：`pending` | `published` | `unpublished` | `removed`。类型专属数据（歌曲详情、作者）保存在通过 `assetId` 关联的附属表中。
- **`assetFiles`** — 附加到资产上的每个文件（音频、图片、文档），取代了各内容表上较早的 `path` 加逗号分隔 `files` 列。
- **`submissions`** — 审核单元。生命周期：`draft → pending → approved | rejected | withdrawn`。提交可以是全新的资产，也可以是对已发布资产的编辑（由原作者或第三方提交）。

批准提交时会运行产品专属的**发布钩子**（`Api/src/modules/commons/helpers/publishHooks/`，例如 `song.ts`），将提交展开为该产品自身的记录。

## 提交流程

`CommonsSubmissionController`（`Api/src/modules/commons/`）是面向最终用户的 API：可创建草稿、预签名并附加文件、提交审核或撤回。其实际客户端是外部的内容提供网站（WorshipCommons 网站、Lessons.church、FreeShow、B1 网站模板库），而非 B1Admin。

## 面向教会的使用

除审核之外，B1Admin 还会直接读取公用库主干数据：其“服务 → 歌曲”中的“Add Song”搜索会将每首已发布的 WorshipCommons 歌曲与现有外部歌曲数据库一并列出，每首歌曲都会显示一个可信度徽章（主日就绪的歌曲已通过下文的试听关卡）和一个许可证徽章。选择某首歌曲会将其谱面复制到新的编排中，并通过 `songDetailLinks` 将新的 `SongDetail` 链接回其来源。这是各教会的 B1Admin 直接接触公用库数据的唯一途径，而非通过仅限员工使用的服务器管理工具。面向教会的说明，请参见支持文档中的 [来自 WorshipCommons 的免费歌曲](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) 一节。

## 审核队列

该队列位于 **B1Admin → 服务器管理员 → 公用库**（`B1Admin/src/serverAdmin/components/CommonsTab.tsx`），由 `Permissions.server.admin` 权限控制——与该页面上控制 Churches/Impersonate/Jobs 的权限相同。这是仅限 ChurchApps 员工使用的内部工具，各教会并不可见。

共有三个子标签页：

- **队列** — 所有产品中的每个待处理提交，可按产品/资产类型筛选。每行显示“新资产”、“作者编辑”或“第三方编辑”徽章、提交者的批准记录、字段/文件差异摘要，以及提交时长（超过 72 小时会被标记）。**审核**会打开一个抽屉，其中包含字段级差异、文件预览以及嵌入式只读产品预览；批准/拒绝支持键盘快捷键（j/k 导航，a/r 执行操作）。
- **报告** — 针对已发布资产的版权和政策/质量报告，分为两个队列，外加已解决历史记录。工作人员先认领一份报告，然后以处理结果（支持/驳回/重复）和处理措施（无/取消发布/删除）完成处理。
- **资产** — 可搜索的已发布内容浏览器，支持针对单个资产的操作：设为精选、取消发布/重新发布，或删除（原因：版权/政策）。对于歌曲，这里的**试听关卡**决定歌曲何时成为“主日就绪”：工作人员在试听完每个已发布调性并确认乐谱、和弦和幻灯片齐全后，将其标记为已完成。

`/commons/admin/*`（`CommonsAdminController.ts`）下的每个端点都会独立地重新检查服务器管理员权限。

:::info
此设计有意只保留一个队列：WorshipCommons 自身的 `/admin` 审核界面已弃用，改为将所有产品的提交统一路由到 B1Admin 的服务器管理员工具中。
:::

## 范围

Api（公用库模块）、B1Admin（服务器管理员）以及外部内容提供网站：WorshipCommons、Lessons.church、FreeShow、B1 网站生成器模板。
