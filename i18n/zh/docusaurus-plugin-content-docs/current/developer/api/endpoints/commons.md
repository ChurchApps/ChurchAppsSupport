---
title: "Commons 端点"
description: "查阅 WorshipCommons 背后的每一条 Commons API 路由：浏览歌曲和资产、提交作品以供审核、举报内容，以及管理审核队列。"
---

# Commons 端点

<div class="article-intro">

Commons 模块是 [WorshipCommons](https://worshipcommons.org) 的后端，WorshipCommons 是共享的歌曲及其他敬拜资源库。它提供公开的目录、每位用户保存的资料库和作者页面、提交和审核流程、针对已发布内容的举报，以及审核工具。

</div>

**基础路径：** `/commons`

## 认证与访问 {#authentication-and-access}

Commons 在三个方面与其他模块不同。

**资料库不限定于某个教会。** 所有人看到的是同一份目录。记录归属于发布或提交它的用户（令牌中的用户 `id`），而不是令牌中的 `churchId`，因此任何有效的 ChurchApps 令牌都可以识别调用者。Commons 的 ID 是 11 个字符的字符串，而不是 UUID。

**匿名访问按路由单独决定。** 在本页的表格中：

- **公开**表示无需令牌。若描述中说明令牌是可选的，则发送令牌会为该调用者返回额外的数据。
- **JWT**表示需要已登录的用户。缺少或无效的令牌会返回 `401`。

**审核不是教会权限。** 权限列使用以下取值：

| 权限 | 哪些人可以通过 |
|------------|------------|
| — | 公开路由对任何人开放，JWT 路由对任何已登录用户开放 |
| 资产发布者 | 资产的主发布者或其联合发布者之一。其他人返回 `404` |
| 提交者或审核员 | 创建该提交的用户，或审核员。其他人返回 `404` |
| 审核员 | 服务器管理员或音乐编辑。其他人返回 `401` |
| Server.Admin | 仅服务器管理员。音乐编辑返回 `403` 及 `{ errors: ["Server admin required"] }`，其他人返回 `401` |

- **服务器管理员**是指 `Server.Admin` 权限（参见[认证与权限](./authentication.md#server-admin)），由运营服务器的人员持有：即托管 API 上的 ChurchApps 工作人员。它不是教会自己的管理员角色，教会也无法授予任何 Commons 权限。该检查读取 JWT 中的权限列表，因此令牌必须是包含 `Server.Admin` 的教会范围令牌，例如 B1Admin 使用的令牌。WorshipCommons 网站以用户级别为用户登录，该令牌不包含任何教会权限。使用该令牌时，服务器管理员会被视为普通用户，但有两个例外，它们会改为在成员资格中查找权限：`GET /commons/admin/status` 返回 `admin: true`；`POST /commons/songs/:id/abc` 和 `POST /commons/submissions/:id/submit` 对于禁止社区编辑的歌曲，会应用审核员豁免。
- **音乐编辑**是指其 ID 或电子邮件列在服务器 `COMMONS_MUSIC_EDITORS` 设置中的用户。音乐编辑可以处理审核队列并记录试听门槛，但会更改版权的审批需要服务器管理员：新资产的首次发布，对 `license`、`licenseVersion`、`detail.recordingOwned`、`detail.proAnswer` 或 `detail.masterLicense` 的修改，或添加演示、分轨、母带或伴奏录音。
- **审核员**是以上两者之一。

验证错误以 `{ errors: ["message"] }` 形式返回，其中为纯字符串。许多"未找到"和"不允许"的响应只返回状态码和空对象。

## 歌曲

基础路径：`/commons/songs`

基于资产表的歌曲视图，供 WorshipCommons 网站以及 B1Admin 中的歌曲搜索使用。`GET /library`、两个 `/:id/library` 路由、`POST /:id/abc` 和 `POST /` 是对较新的[资产](#assets)和[提交](#submissions)路由的兼容层，为早于这些路由的客户端保留。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | 列出已发布的歌曲，按热门程度排序。`sundayReady=true` 仅保留适合主日的歌曲，并覆盖 `confidence`（精确的可信度等级）；`language` 为精确的语言名称，如 `English`；`q` 对标题、首句或作者进行不区分大小写的匹配。返回的行较为精简：空字段会被省略，文件以标记（`hasScore`、`hasSlides`、`hasChords`、`hasCover`、`hasMidi`、`hasDemo`、`hasStems`）和 `packageDir` 的形式呈现，而非 URL |
| GET | `/lyric-index` | 公开 | — | 用于客户端搜索的所有已发布歌曲歌词：`[{ id, lyrics }]`，已去除和弦、指令和段落标签。缓存 5 分钟 |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | 提交前的重复检查：最多 5 首标题或首句演唱行匹配的已发布歌曲，以 `[{ id, title, writer }]` 形式返回。`writer` 匹配只会使结果排名更靠前。当 `title` 和 `firstLine` 都为空白时返回 `[]` |
| GET | `/mine` | JWT | — | 调用者以主要发布者或联合发布者身份发布的歌曲，任何状态均包括，最新的在前，每首都含 `status` 和 `fileUrls` |
| GET | `/library` | JWT | — | 调用者保存的歌曲（仅限已发布的），最近保存的在前。这是 `GET /commons/assets/saved` 的歌曲式视图 |
| GET | `/:id` | Public | — | 一首已发布的歌曲：其字段和 ChordPro 文本、`fileUrls`（文件角色到公开 URL）、权利信息（`rights`、`rightsMatrix`、`ccliReport`、`attribution`）、`form`、`publishedKeys`、`contributors` 以及试听门槛字段。歌曲不存在或未发布时返回 404 |
| GET | `/:id/page` | Public | — | 歌曲页面所需的全部内容，一次调用返回：`{ song, history, family, similar }`。`song` 为 `GET /:id` 的负载，`history` 为已批准提交的时间线，`family` 为通过 `parentSongId` 关联的父歌曲、同级歌曲和子歌曲，`similar` 为同语言的最多 6 首歌曲，每首附一句话的 `reason`。未发布时返回 404 |
| GET | `/:id/chordpro` | Public | — | 将已发布的歌曲下载为 ChordPro 文本文件（以标题命名的 `.cho` 附件）。计为一次下载，每个 IP 地址每天最多计一次。未发布时返回 404 |
| GET | `/:id/lyrics` | Public | — | 下载已发布歌曲的歌词（不含和弦），为 `.txt` 附件。计为下载的方式相同。未发布时返回 404 |
| POST | `/` | JWT | — | 一次调用完成歌曲提交（兼容层）。请求体：`{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`，其中 `files` 可包含 `demoAudio`、`sheetPdf` 和 `stemsZip`，每个均为 `{ name, contentType, base64 }`。`language` 默认为 `English`，`license` 默认为 `WC`。会创建草稿提交、保存文件，并将其提交审核；若失败，草稿将被丢弃。返回 `{ id, submissionId, title, status: "pending" }`。缺少 `title`、`chordPro` 或 `certified` 或验证失败时返回 400；409 和 429 的含义与 `POST /commons/submissions/:id/submit` 相同 |
| POST | `/:id/library` | JWT | — | 将已发布的歌曲保存到调用者的资料库（`PUT /commons/assets/:id/saved` 的兼容层）。返回 `{ inLibrary: true }`。该 ID 不是已发布歌曲时返回 404 |
| POST | `/:id/abc` | JWT | — | 为已发布歌曲的曲调提议一份 ABC 记谱。请求体：`{ abc }`（文本，必填，最多 100,000 个字符；否则返回 400）。创建一份携带 `tune.abc` 的 `additionalFile` 提交并提交审核，返回 `{ id, status: "pending" }`，其中为提交 ID。当歌曲的授权将所有更改权利保留给其作者，且调用者既不是其发布者之一也不是审核员时返回 403；该 ID 不是已发布歌曲时返回 404；409 和 429 的含义与 `POST /commons/submissions/:id/submit` 相同 |
| DELETE | `/:id/library` | JWT | — | 将歌曲从调用者的资料库中移除。返回 `{ inLibrary: false }`。该 ID 不是已发布歌曲时返回 404 |

## 资产 {#assets}

基础路径：`/commons/assets`

资产是任一类型资料库条目的公开记录；歌曲是带有额外歌曲字段的资产。资产的 `status` 为 `pending`（从未发布）、`published`（已发布）、`unpublished`（未发布/已下架）或 `removed`（已移除）。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | 搜索已发布的资产。`tags` 以逗号分隔，每个标签都必须匹配；`q` 匹配名称或描述；`featured=true` 保留精选资产；`sort` 可为 `downloads`、`saves` 或 `featured`（默认：最新发布的在前）；`pageSize` 默认为 50（最大 200）。返回 `{ assets, total, page, pageSize }`。每个资产都包含 `publisherName`、`files`（每个文件都带有 `role`）和 `fileUrls`（文件角色到公开 URL） |
| GET | `/saved` | JWT | — | 调用者保存的资产（仅限已发布的），最近保存的在前，格式与搜索结果相同 |
| GET | `/mine` | JWT | — | 调用者以主要发布者或联合发布者身份发布的资产，任何状态均包括，最新的在前，每个都带有 `hasPendingSubmission` |
| GET | `/:id` | Public | — | 获取一个资产，包含 `version`（已批准提交的数量）、`hasPendingSubmission`，若为歌曲，还包括 `detail` 中的歌曲字段。令牌可选：带令牌时，响应会额外包含 `mySaved`，资产的发布者和服务器管理员在其处于 `pending` 或 `unpublished` 状态时也可读取（其他人返回 404）。已 `removed` 的资产返回 410 及 `{ removedReason }` |
| GET | `/:id/history` | Public | — | 资产已批准提交的时间线，最早的在前：`[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`。资产不存在或仍为 `pending` 时返回 404 |
| GET | `/:id/editable` | JWT | — | 开始编辑所用的快照，结构与提交的 `payload` 相同：`{ name, description, tags, language, license, detail }`。`pending` 或 `removed` 的资产返回 404；`unpublished` 的资产仅返回给其发布者和审核员 |
| POST | `/:id/download` | Public | — | 计数一次下载（每个 IP 地址每天最多计一次），并返回 `{ url, downloadCount }`，其中 `url` 为资产 `content` 文件的公开 URL。没有 `content` 文件的资产只返回 `{ downloadCount }`。未发布时返回 404 |
| POST | `/:id/files/:name/download` | Public | — | 以相同方式计数一次下载，并为一个有效文件返回 `{ url, downloadCount }`。`:name` 为存储的文件名（斜杠需进行 URL 编码），或仅为其基本名称。资产未发布或没有该文件时返回 404 |
| POST | `/:id/unpublish` | JWT | Asset publisher | 隐藏调用者自己的资产：`published` 变为 `unpublished`，文件和历史记录保留。返回 `{ status: "unpublished" }`。资产不存在或调用者不是其发布者之一时返回 404；资产不是 `published` 时返回 400 |
| POST | `/:id/republish` | JWT | Asset publisher | 将调用者自己的资产重新发布：`unpublished` 变为 `published`。返回 `{ status: "published" }`。404 和 400 的情况与下架相同 |
| PUT | `/:id/saved` | JWT | — | 为调用者保存或取消保存一个已发布的资产。请求体：`{ saved }`（布尔值）。返回 `{ saved }`。未发布时返回 404 |

## 作者

基础路径：`/commons/authors`

作者即作词作曲者的公开页面。用户可以编辑与其账户关联的作者页面。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | 与调用者关联的作者页面：`{ id, name, bio, portraitUrl, links, supportLinks }`。调用者没有作者页面时返回 `{}` |
| GET | `/by-name?name=` | 公开 | — | 名称完全相同的作者页面，结构与 `/mine` 相同。若不存在则返回 `{}` |
| GET | `/:id` | Public | — | 作者页面，另加 `songs`，即该作者已发布的歌曲，格式为 `[{ id, title, year, language, license }]`。作者不存在时返回 404 |
| PUT | `/mine` | JWT | — | 替换调用者的 `bio` 和 `links`。请求体：`{ bio, links, supportLinks }`；`bio` 最多 2,000 个字符，`links` 和 `supportLinks` 为最多 5 个 `{ label, url }` 条目的列表，URL 须为 `http` 或 `https`。若要保留已存储的 `supportLinks`，请不要传入该字段。返回保存后的页面。验证错误返回 400；没有与调用者关联的作者页面时返回 404 |

## 提交 {#submissions}

基础路径：`/commons/submissions`

提交是针对一个资产的一项提议：可以是新资产，也可以是对已发布资产的修改（由其发布者或其他任何人提出）。其 `type` 为 `new`、`translation`、`arrangement`、`correction`、`additionalFile`、`recording` 或 `removal` 之一，取自 `payload.type` 或由系统推断。代码实现的生命周期如下：

1. **草稿。** `POST /` 将提交创建为 `draft`。若为新资产，还会创建状态为 `pending` 的资产，以调用者为发布者。`PUT /:id` 编辑草稿。
2. **上传文件。** 每个文件都需要使用该资产类型中其角色对应的惯用名称，例如 `demoAudio.mp3` 或 `tune.abc`。使用该名称调用 `POST /:id/postUrl`。当服务器使用 S3 存储时，返回的是预签名表单上传：将其 `fields` 和文件发送到其 `url`，然后通过 `POST /:id/files`（`name`、`sizeBytes`、`contentHash`）记录该文件。当服务器将文件存储在磁盘上时，返回的是指向 `POST /:id/upload/:name` 的地址，并带有 `authRequired: true`：将同一个 multipart 表单连同 Bearer 令牌发送到该地址，API 会一步完成存储和记录。1 MB 以内的文件可以跳过以上两步，直接以 `base64` 内联方式放入 `POST /:id/files`。上传的文件在批准前保持私有。
3. **提交。** `POST /:id/submit` 依据资产类型验证负载和文件，并将提交移至 `pending`。每个资产同一时间只能有一份待审核提交，用户可同时有 5 份待审核提交，且用户累计最多可发送 20 份用于创建新资产（`new`、`translation`、`arrangement`）的提交，除非服务器为该用户设置了其他限制。
4. **审核。** 审核员可以批准、要求修改或拒绝（参见[管理（审核）](#admin-moderation)）。批准会将提交设为 `approved`，使提议的字段和文件生效，并发布该资产；已批准的 `removal` 则会改为下架该资产，而对未发布资产的编辑会使其保持未发布状态。要求修改会将提交退回 `draft`，审核员的备注保存在 `reviewNote` 中，文件保留，供再次编辑和提交。拒绝会将提交设为 `rejected`，并删除提议的文件；若该资产从未发布，则一并删除资产。
5. **撤回。** `POST /:id/withdraw` 将待审核提交撤回为 `draft`；`DELETE /:id` 丢弃草稿。`withdrawn` 状态仅由系统设置，用于某资产被下架时其尚未结束的提交。

提交被接收、批准、退回修改或拒绝时，会向提交者发送电子邮件。每晚有一项任务会删除创建时间超过 14 天的草稿。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | 调用者的提交，最新的在前，可选按 `status` 筛选。每行额外包含资产的 `assetType`、`assetName` 和 `assetStatus`，以及 `isNewAsset` 和 `isThirdParty`（调用者不是该资产的发布者之一） |
| GET | `/licenses` | JWT | — | 在资产类型标准列表之外授予调用者的许可证 ID，为字符串数组（调用者没有授权时为 `[]`） |
| GET | `/:id` | JWT | Submitter or reviewer | 获取任意状态的提交，包含 `submittedByName`、资产的 `assetType`、`assetName` 和 `assetStatus`、`isNewAsset`、`isThirdParty`、`files`（提议的文件，每个都带有有效期为 2 小时的签名 `url`，提议删除的情况除外），以及 `live`（当前资产，包含其 `files`、`fileUrls` 和可编辑的 `payload`）。提交不存在或属于他人时返回 404 |
| GET | `/:id/preview?token=` | Public | — | 与 `GET /:id` 返回相同的负载，用于审核界面中嵌入的产品预览（该预览不发送会话）。需要来自 `GET /commons/admin/submissions/:id` 所返回 `previewUrl` 的签名 `token`（有效期 2 小时）；没有有效令牌时返回 404 |
| POST | `/` | JWT | — | 开始一份草稿。新资产的请求体：`{ assetType, payload, note }`；对已有资产提议修改的请求体：`{ assetId, payload, note }`。`payload` 为 `{ name, description, tags, language, license, type, detail }`，其中 `detail` 包含该资产类型自身的字段。返回 `{ submissionId, assetId, status: "draft" }`。既未发送 `assetId`，也未发送已知的 `assetType` 时返回 400；资产不存在或已移除时返回 404 |
| PUT | `/:id` | JWT | Submitter or reviewer | 更新草稿。请求体：`{ payload, note }`；发送的 `payload` 会整体替换已存储的内容。返回 204。提交不是 `draft` 时返回 400 |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | 获取草稿中某一文件的上传说明。请求体：`{ name, contentType }`；`name` 必须是该资产类型可接受的文件名（否则返回 400）。返回 `{ url, fields, method: "POST" }`：使用 S3 存储时，为有效期 1 小时的预签名表单上传，其大小上限为该文件的大小限制；使用磁盘存储时，返回 `upload/:name` 的 URL 及 `authRequired: true`。提交不是 `draft` 时返回 400 |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | 通过 API 上传草稿中的一个文件：multipart 表单数据，包含单个 `file` 字段，最大 50 MB（超过则返回 413）。将文件以待审核状态存储并记录，返回文件记录。`file` 缺失或为空、`:name` 不被该资产类型接受，或提交不是 `draft` 时返回 400 |
| POST | `/:id/files` | JWT | Submitter or reviewer | 在草稿上记录一个提议的文件。请求体：预签名上传后为 `{ name, sizeBytes, contentHash }`；提议删除一个已生效的文件时为 `{ name, action: "remove" }`；内联上传（1 MB 限制）时为 `{ name, contentType, base64 }`。若存在同名的已生效文件，则存储的 `action` 为 `replace`，否则为 `add`。返回文件记录 `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`。文件名不被该资产类型接受、要删除的文件并未生效，或提交不是 `draft` 时返回 400 |
| POST | `/:id/submit` | JWT | Submitter or reviewer | 将草稿提交审核：`draft` 变为 `pending`。返回 `{ status: "pending" }`。返回 400 时，`errors` 中会列出所有验证问题（必填字段、许可证、声明、文件规则，以及已记录但从未上传的文件）；当相同文件已在另一资产下发布，或同一资产的另一提交正在待审核时返回 409；提交者已有 5 份待审核提交或已达到新资产限额时返回 429 |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | 将待审核的提交撤回为 `draft`，以便编辑或删除。返回 `{ status: "draft" }`。提交不是 `pending` 时返回 400 |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | 从草稿中删除一个提议的文件，包括记录和待上传的内容。返回 204。提交不是 `draft` 时返回 400 |
| DELETE | `/:id` | JWT | Submitter or reviewer | 删除草稿及其提议的文件。若该资产从未发布，且没有其他未结束的提交，则资产也会被删除。返回 204。提交不是 `draft` 时返回 400 |

## 举报

基础路径：`/commons/reports`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | 对资料库内容提交举报。令牌可选。请求体：`{ contentText, details, reason, assetId, name, email, signature, reporterRole }`。`contentText`（被举报的内容）和 `details` 为必填；`reason` 为 `copyright`（默认）、`ai`、`policy`、`quality` 或 `other`；版权举报还需要 `name`、`email`、`signature` 和 `reporterRole`。已登录的调用者若发送 `reporterRole: "writer"`，则提交的是作者请求：仅需 `assetId` 和 `details`，除非发送了 `other`，否则 `reason` 为 `copyright`。返回 `{ id }`，并向举报的电子邮件地址发送确认邮件。缺少必填字段时返回 400；同一 IP 地址或同一电子邮件在一小时内提交 3 次举报后返回 429（当 API 在其 `dev` 环境中运行时不强制执行） |

服务器管理员通过下方的管理路由列出、认领和处理举报。

## 管理（审核） {#admin-moderation}

基础路径：`/commons/admin`

此为 B1Admin 服务器管理页面中 Commons 标签页背后的审核 API。各行的分组方式与该页面一致：审核队列、举报、资产，然后是维护。有关审核员和 Server.Admin 的含义，以及此处少数路由为何是公开的，请参阅[认证与访问](#authentication-and-access)。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | 告知客户端应显示哪些审核工具，且不会引发 401。对匿名调用者和普通用户返回 `{ admin: false, musicEditor: false }`，对服务器管理员或音乐编辑返回 `{ admin, musicEditor, pendingCount }` |
| GET | `/types` | Public | — | 资产类型注册表：`[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | 涵盖所有资产类型的审核队列：处于 `status`（默认为 `pending`）的提交，按最高分诊评分排序，同分时按最早的在前，每页 100 条。可按 `product` 或 `assetType` 筛选。各行省略 `payload`，并增加 `typeLabel`、`productLabel`、`submittedByName`、`publisherName`、`submitterStats`（`{ total, approved }`）、`isNewAsset`、`isThirdParty`、`filesChanged`、`qualityDetail`、`rightsFlag`、`possibleDuplicate`，以及歌曲的 `song` 摘要 |
| GET | `/submissions/:id` | JWT | Reviewer | 单份提交的审核详情：提交本身及其提议的 `files`（签名 URL）、`live` 资产（`files`、`fileUrls`、`payload`、`contributors`）、`diff`（相对于已生效版本的 `{ fields, files }`）、`qualityDetail`、`submitterStats`、资产类型的 `detailFields` 和 `attestations`，以及该类型提供产品预览时的 `previewUrl`。提交或其资产不存在时返回 404 |
| POST | `/submissions/:id/approve` | JWT | Reviewer | 批准待审核的提交并发布。可选请求体：`{ note, declineFiles }`，其中 `declineFiles` 为 `[{ name, reason }]`，列出要排除的提议文件。返回 `{ status: "approved", assetId, declined }`。提交不是 `pending`、资产已被移除，或 `declineFiles` 无效时返回 400；音乐编辑批准版权变更时返回 403 |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | 将待审核的提交退回 `draft`，并附上给提交者的备注。请求体：`{ note }`（必填；保留前 500 个字符）。不会发布或丢弃任何内容。返回 `{ status: "draft" }`。缺少备注时返回 400；提交不存在时返回 404；提交不是 `pending` 时返回 409 |
| POST | `/submissions/:id/reject` | JWT | Reviewer | 拒绝待审核的提交。请求体：`{ reason, note }`，两者均为必填；`reason` 为 `quality`、`duplicate`、`licensing`、`ccli`、`ai`、`offtopic`、`incomplete` 或 `other`。删除提议的文件，若从未发布过任何内容，则也删除资产。返回 `{ status: "rejected" }`。缺少字段或提交不是 `pending` 时返回 400 |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | 向审核播放器和图片标签提供一个待审核的上传文件，它们不发送令牌。仅当 `exp` 和 `sig` 值与文件签名 `url` 一致时有效（该 URL 在服务器将文件存储在磁盘上时签发，有效期 2 小时），并且仅在提交为 `draft` 或 `pending` 时有效；否则返回 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | 列出举报，最早的在前，可选按 `status`（`open`、`reviewing`、`resolved`）和 `reason` 筛选。每行额外包含关联资产的 `assetName` 和 `assetStatus` |
| POST | `/reports/:id/claim` | JWT | Server.Admin | 认领一份 `open` 的举报：状态变为 `reviewing`，调用者为 `reviewedBy`。返回 `{ status: "reviewing" }`。举报不是 `open` 时返回 400 |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | 处理举报。请求体：`{ resolution, action, note }`；`resolution` 为 `upheld`、`dismissed` 或 `duplicate`，`action` 为 `none`（默认）、`unpublish` 或 `remove`，并作用于关联资产。会向举报人发送邮件，资产被下架时也会通知其发布者。返回 `{ status: "resolved" }`。取值未知、举报已处理，或举报没有关联资产却指定了操作时返回 400 |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | 浏览任意状态的资产，最近修改的在前，每页 100 条。`q` 匹配名称的部分内容或精确的资产 ID。每行额外包含 `publishers`（`[{ id, name }]`）、`publisherName` 和 `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | 替换资产的发布者。请求体：`{ userIds }`，即最多 20 个用户 ID 的列表；第一个成为主要发布者，其余为联合发布者。返回 `{ publishers: [{ id, name }] }`。列表格式错误时返回 400 |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | 隐藏已发布的资产：`published` 变为 `unpublished`，原因为 `policy`，文件和历史记录保留。返回 `{ status: "unpublished" }`。资产不是 `published` 时返回 400 |
| POST | `/assets/:id/republish` | JWT | Server.Admin | 将已下架的资产重新发布：`unpublished` 变为 `published`。返回 `{ status: "published" }`。资产不是 `unpublished` 时返回 400 |
| POST | `/assets/:id/remove` | JWT | Server.Admin | 永久下架资产。请求体：`{ reason }`，为 `copyright` 或 `policy`。删除其文件，将其未结束的提交标记为 `withdrawn`，并将状态设为 `removed`；保留该 ID，因此 `GET /commons/assets/:id` 会返回 410 及原因。返回 `{ status: "removed" }`。原因为其他值或资产已被移除时返回 400 |
| POST | `/assets/:id/feature` | JWT | Server.Admin | 切换资产的 `featured` 标记。返回新值 `{ featured }` |
| GET | `/authors?q=` | JWT | Server.Admin | 按名称搜索作者：`[{ id, name, userId, userName }]`，其中 `userId` 为关联的账户，若无则为 null。`q` 至少需要 2 个字符，否则返回 `[]` |
| POST | `/authors/link` | JWT | Server.Admin | 将账户关联到作者，使该人员可以编辑作者页面；或取消关联。请求体：`{ name, userId }`，取消关联时 `userId` 设为 `null`。返回 `{ id, name, userId, userName }`。名称缺失或 ID 格式错误时返回 `400`，找不到作者或账户时返回 `404`，关联与现有关联冲突时返回 `409` |
| POST | `/songs/:id/listen` | JWT | Reviewer | 为歌曲记录试听门槛。请求体：`{ keys }`，即最多 12 个调式名称的列表，例如 `G`、`Bb` 或 `F#m`。当这些调式涵盖所有已发布的调式，且歌曲提供乐谱、和弦和幻灯片时，歌曲变为 `sunday-ready`；空列表会清除记录，并恢复计算得出的等级。返回歌曲详情。列表无效时返回 400；歌曲不存在或已移除时返回 404 |
| POST | `/sync-audio` | JWT | Server.Admin | 维护操作，无请求体。对每首已在存储中登记了音频输出的已发布歌曲，列出该歌曲的 `output/audio` 文件夹，并登记其中尚无文件记录的 `.zip` 或 `.m4a` 文件。返回 `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | 维护操作，供内容流水线在上传歌曲生成的文件后执行的发布任务使用。请求体：`{ ids }`，为 1 至 20 个歌曲 ID（否则返回 400）。对每首歌曲，登记其打包 `output/` 文件夹中找到的生成文件，删除已不存在的生成文件的记录，并根据这些文件填充 `scoreSource`、`confidence`、`singTimeSeconds`，以及空白的 `bpm` 或 `songKey`。返回歌曲 ID 到 `{ added, removed }` 的映射，若歌曲没有可读取的包则为 `null`。某首歌曲的生成文件首次登记时，提交者会收到原本被批准流程暂缓的批准邮件 |
| POST | `/score-missing` | JWT | Server.Admin | 维护操作，无请求体。对最多 8 首没有质量评分、或仅有完整性启发式评分的歌曲运行 LLM 质量评分器，并将结果存为仅审核员可见的分诊评分。返回 `{ scored, remaining }`；只要仍有歌曲在等待，`remaining` 即为 1，因此需重复调用直至其为 0。服务器未配置 LLM API 密钥时返回 503 |

这三个维护路由用于修复或补填数据，不属于日常审核。只有服务器管理员可以运行它们，音乐编辑会收到 `403`。API 中没有任何代码会按计划调用 `sync-audio` 或 `score-missing`；两者都可以安全地重复执行。`sync-output` 也会在无人调用的情况下运行：一个定时器每 30 分钟对过去 7 天内批准的已发布歌曲执行相同的同步。

## 相关页面

- [Content Commons](../../architecture/commons.md) —— 资产数据模型、提交生命周期，以及审核的所在位置
- [端点参考](./index.md) —— 基础 URL、请求约定和模块索引
- [认证与权限](./authentication.md) —— 登录流程、JWT 和权限模型
- [WorshipCommons 概览](../../../worship-commons/index.md) —— 教会和作者看到的资料库是什么样子
