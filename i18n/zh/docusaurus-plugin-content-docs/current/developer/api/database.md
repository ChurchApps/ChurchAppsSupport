---
title: "数据库"
description: "了解 ChurchApps API 如何将数据储存在 SQLite 中：一个共享目录数据库加上每间教会一个文件，文件如何升级，以及存储库如何查询这些文件。"
---

# 数据库

<div class="article-intro">

ChurchApps API 将所有数据都储存在 **SQLite** 中。共享目录数据库保存帐户及教会列表，每间教会则拥有自己的数据库文件。本地开发、自托管安装、示范网站以及正式环境均采用此方式运作。无需安装任何数据库服务器。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装 **Node.js 24** -- 请参见[前置条件](../setup/prerequisites.md)。SQLite 已内置于 Node 中，因此无需其他任何组件
- 设置 API -- 请参见[本地 API 设置](./local-setup.md)

</div>

:::info
2026 年 12 月之前，API 为每个模块使用一个 MySQL 数据库。现已不再支持 MySQL，`*_CONNECTION_STRING` 设置、`tools/migrations/` 以及 `yarn migrate` 指令均已移除。
:::

## 架构概览

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

在教会的文件中，每个数据表的名称都以其所属模块开头：

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### 关键设计决策

- **每间教会一个文件** -- 教会的数据存放在以其教会 ID 命名的文件中。每个数据表也都包含 `churchId` 栏位，文件会拒绝属于其他教会的记录。
- **共享目录** -- `shared.sqlite` 保存须在选定教会之前即可查得的资料，或不属于任何单一教会的资料：使用者及其教会关联、教会、登录与 OAuth 记录、公开网域与子网域路由、圣经与诗歌目录，以及[内容共享库](../architecture/commons.md)。
- **模块独占所有权** -- 某模块的数据表只能由该模块自身的代码读取与写入。当其他模块需要这些数据时，应调用拥有该数据的模块的网关，而不是直接查询这些数据表——请参见[跨模块通信](./module-structure.md#cross-module-communication)。
- **不使用 ORM 的存储库模式** -- 所有数据访问都通过存储库类完成，这些类使用 Kysely 查询构建器构建带类型的 SQL。

### 查询如何到达其文件 {#how-a-query-reaches-its-file}

存储库使用纯数据表名称（`people`，而非 `membership_people`）。模块的 `getDb()` 会从 `KyselyPool` 返回一个 Kysely 实例，它会将查询发送至共享目录或当前教会的文件，并在过程中加上模块前缀。

存储库仍会编写 MySQL 风格的 SQL，API 会在执行前将其转换为 SQLite。修改查询后，请执行 `yarn test:sqlite` 与 `yarn test`，特别是包含原生 SQL 的查询。

在正式环境与示范环境中，API 运行于 AWS Lambda，由一台私有的工作服务器负责管理文件。在本地及自托管服务器上，则由单一 Node 进程处理所有工作。

## 设置本地数据 {#set-up-local-data}

`yarn dev` 首次运行时会在 `.storage/development` 下建立一个空的数据库。以下指令用于管理该数据库。请先停止开发服务器：

| 指令 | 作用 |
|---------|--------------|
| `yarn initdb` | 在不启动服务器的情况下建立本地文件，或升级既有文件 |
| `yarn populateDemo` | 将范例数据加入空的开发目录 |
| `yarn reset-demo` | 将现有数据保留一旁，并以全新的范例数据重新开始 |

`yarn reset-demo` 不会删除任何内容。它会将旧文件夹重新命名为 `.storage/development.previous-<timestamp>`。

:::warning
请将整个文件夹（包括其密钥）保持在一起。同一时间只有一个 API 进程可以开启它。
:::

## 模式变更 {#schema-changes}

无需执行任何迁移指令。API 会自行将文件更新至最新状态：

- 共享目录会在 API 启动时升级。
- 教会的文件会在 API 为该教会提供服务之前升级。

每次升级都会在事务中执行并记录在文件中，且 API 会先为教会的文件保存一份副本。若升级失败，原始数据将保持不变。

变更应放在哪里取决于数据表：

| 变更 | API 仓库中的文件 |
|--------|------|
| 教会文件中的数据表 | 在 `deploy/church-store/lifecycle.cjs` 的 `schemaMigrations` 中新增一项 |
| 共享目录中的数据表 | 在 `tools/shared-trial/schema.mjs` 中新增一个步骤 |
| TypeScript 类型 | 该模块的 `src/modules/<module>/db/DatabaseTypes.ts` |

切勿修改已发布的步骤或基线结构。编写之前，请先阅读[发布教会架构变更](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md)。该文档涵盖条目格式、测试，以及如何安全地重命名或转换栏位。

## 数据访问模式

仓储类通过模块的 `getDb()` 函数获取模块的带类型数据库模式，并使用 Kysely 查询构建器构建查询。一个典型的仓储方法大致如下：

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

仓储类通过 `RepoManager` 获取：

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
请始终在查询中包含 `churchId`，以维护多租户隔离。除非有明确、经授权的理由，否则切勿跨租户查询数据。
:::

## 跨模块引用

即使教会的各个模块共享同一个文件，模块边界之间仍不存在外键或 SQL 联接。与其他模块数据相关的记录只会储存该记录的 id——例如，giving 模块中的一笔奉献会带有 membership 模块中某个人员的 `personId`——任何跨模块的数据组合都在应用程序代码中完成。

正是这一约束让模块边界真正具有意义：每个模块的架构都可以在不理清共享数据表或跨模块查询的情况下独立变更。

## 相关文章

- **[模块结构](./module-structure.md)** -- 每个模块内部控制器和仓储的组织方式
- **[本地 API 环境搭建](./local-setup.md)** -- 完整的分步搭建指南
- **[使用 Docker 自托管](../deployment/docker.md#data-backups-and-file-storage)** -- 在您自己的服务器上备份与还原文件
