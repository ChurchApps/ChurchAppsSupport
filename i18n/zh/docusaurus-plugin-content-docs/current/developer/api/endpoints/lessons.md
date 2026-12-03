---
title: "Lessons API 端点"
description: "Lessons.church 背后 Lessons API 的端点参考：项目、学习单元、课程、场地数据源、播放列表、文件、教室和排期。"
---

# Lessons API 端点

<div class="article-intro">

Lessons API（LessonsApi）是 [Lessons.church](https://lessons.church) 的后端。它保存课程库（项目、学习单元、课程及其场地）、附于其上的文件和视频，以及每个教会的教室和排期。它是独立于主 ChurchApps API 的服务：拥有自己的基础 URL 和数据库，其路由不带模块前缀（使用 `/programs`，而非 `/lessons/programs`）。

</div>

## 基础 URL

| 环境 | URL |
|-------------|-----|
| 本地开发 | `http://localhost:8090` |
| 生产环境 | `https://api.lessons.church` |

本页的路径直接追加到基础 URL 之后，例如 `https://api.lessons.church/programs/public`。此服务没有托管的演示或预发布实例。

主 API 不提供这些路由。唯一的桥接是其 [MCP 服务器](../mcp.md)：以 `/lessons/` 开头的 `api_call` 会被转发到本服务，并去掉该前缀（`/lessons/programs/public` 会访问 `/programs/public`），使用为调用用户签发的、有效期 15 分钟的 JWT。

## 认证与权限

本服务接受主 API 签发的相同 JWT。它使用共享的 JWT 密钥验证 `Authorization: Bearer` 令牌，并直接从令牌中读取用户、教会、小组 ID 和权限。本服务没有自己的登录端点，因此请通过主 API 登录（参见[认证与权限](./authentication.md)），再将该令牌发送到这里。API 密钥（`cak_...`）不能直接使用；对于这些密钥，请使用上面的 MCP 桥接。

**认证**列的含义如下：

- **公开**：处理程序以匿名方式运行，无需令牌。
- **JWT**：将 JWT 作为 Bearer 令牌发送。处理程序从令牌中读取调用者，并将其工作限定在令牌所属的教会范围内。

系统检查两项权限。它们都是对令牌权限列表的普通字符串匹配；不存在域管理员的捷径，因此令牌本身必须具备相应权限。

| 权限 | 存储形式（API / 内容类型 / 操作） | 用途 |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | 课程编写：项目、学习单元、课程、场地、段落、角色、动作、资源包、资源、文件、视频、附加项、年度计划、提供方 |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | 教会自己的教室、排期、自定义设置和外部提供方。在角色编辑器中显示为 **Lessons** 分组下的 **Edit Schedules**（编辑排期） |

权限检查失败时返回 `401` 及空对象。本服务不使用 `403`。

## 请求约定

- **Content-Type：** 请求和响应体均为 `application/json`
- **教会范围：** 需要认证的路由从令牌中获取教会。需要教会的 `public` 路由则在路径中传入（`/classrooms/public/church/:churchId`）
- **批量保存：** 每个保存资源的 `POST` 都接受一个**数组**。不带 `id` 的项目会被创建，并获得 11 个字符的生成 ID；带 `id` 的项目会被更新。更新只会作用于属于调用者教会的记录
- **图片：** 项目、学习单元、课程和附加项上的 `image` 字段在保存时接受 `data:image/...` URL。服务器会将图片存储为 `.png` 文件，并将该字段替换为其 URL
- **错误：** 未处理的错误和未知路由返回 `{ error: { message, status, timestamp, path } }`。处理程序若读取必填查询参数（如 `ids`）却未找到，会以 `500` 形式失败

## 内容层级

课程是嵌套结构的。**提供方**（发布机构，归某个教会所有）拥有**项目**；项目包含**学习单元**；学习单元包含**课程**。课程有**场地**，即课程的命名变体，每个场地各自保存其内容。场地被划分为**段落**，段落又划分为命名的**角色**，角色则由有序的**动作**组成。动作带有 `actionType`（代码对 `Say`、`Do`、`Play`、`Download`、`Add-on` 有特殊处理），并且可以指向一项资源、一项素材、一个外部视频或一个附加项。这种嵌套结构是大多数路由以父级 ID 为键的原因：`/studies/program/:programId`、`/lessons/study/:studyId`、`/venues/lesson/:lessonId`、`/sections/venue/:venueId`、`/roles/section/:sectionId`、`/actions/role/:roleId`。

媒体也挂载在同一棵树上。**资源包**附加于某个内容项（如项目、学习单元或课程，由 `contentType` 加 `contentId` 指定），并被压缩为一个下载包。资源包包含**资源**；资源拥有**变体**（整个资源的替代版本，例如为播放器生成的 `WEBM` 副本）和**素材**（其中有序的单个文件），每个素材指向一条**文件**记录。**外部视频**是由外部视频提供商托管的视频（代码对接了 Vimeo），**附加项**则是一组共享目录，其中包含动作可以引用的额外内容。

在使用方一侧，教会拥有**教室**；每间教室有带日期的**排期**，指向某个场地，或指向来自**外部提供方**（教会已登记的第三方目录 URL）的某节课。**自定义设置**允许教会隐藏或重新排序某个场地的段落、角色和动作，而无需更改发布者的内容。**年度计划**是发布者的有序周列表，每一周指向一节课。

## "公开"的含义

路径中带有 `public` 的路由以匿名方式运行，并跳过教会过滤。它们是否还会按已上线标记进行过滤，取决于所属层级：

- **项目、学习单元、课程和年度计划**带有 `live` 标记，其 `public` 路由只返回 `live` 为 true 的记录（`GET /lessons/public/tree` 上有一个例外，已在该处说明）。从完整项目列表开始的路由（项目列表本身、资料库和目录树，以及搜索导出）还要求项目的提供方已上线。
- **场地、段落、角色、动作、附加项、外部视频、提供方、教室、排期和自定义设置**不按已上线标记过滤。它们的 `public` 路由按 ID 或父级 ID 原样返回记录。订阅源和播放列表路由是例外：它们会检查父级课程（对于订阅源，还包括学习单元）是否已上线，具体见每一行的说明。

以下各节按顺序介绍：应用匿名读取的路由（从项目到动作，然后是附加项、年度计划、提供方和搜索），接着是编写类资源（资源包、资源、文件、视频、下载），然后是教会侧的资源（教室、排期、自定义设置、外部提供方），最后是内部和维护路由。

## 项目

基础路径：`/programs`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | 列出提供方也已上线的已上线项目，按 `sort` 排序 |
| GET | `/public/:id` | Public | — | 根据 ID 获取已上线的项目 |
| GET | `/public/slug/:slug` | Public | — | 根据 slug 获取已上线的项目。没有已上线项目使用该 slug 时返回 `{}` |
| GET | `/public/tree` | Public | — | 整个已上线资料库，以树形结构供播放器使用：`{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`。每个节点为 `{ id, name, description, image, children }`；底部的场地节点则携带 `apiUrl`（`/venues/playlistNew/:venueId`），而不是子节点 |
| GET | `/` | JWT | Lessons.Edit | 列出教会的项目，无论是否已上线 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某个项目 |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | 列出教会某一提供方的项目 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新项目（批量）。每项：`{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`。新项目会自动挂到教会的提供方下；请求体中的 `providerId` 会被忽略。若已有的 `id` 配上新图片但不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除项目。不属于该教会时返回 404；仍包含学习单元或文件时返回 400 及 `{ errors }`。返回 `{ id }` |

### 示例：列出公开项目

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## 学习单元

基础路径：`/studies`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | 列出所有已上线的学习单元 |
| GET | `/public/:id` | Public | — | 根据 ID 获取已上线的学习单元 |
| GET | `/public/ids?ids=` | Public | — | 按逗号分隔的 ID 获取已上线的学习单元。`ids` 为必填 |
| GET | `/public/program/:programId` | Public | — | 某项目中已上线的学习单元，按 `sort` 排序。每行带有 `lessonCount`，计入该学习单元中的每节课，无论是否已上线 |
| GET | `/public/programs?ids=` | Public | — | 按逗号分隔的项目 ID 获取已上线的学习单元，按 `sort` 排序。缺少 `ids` 时返回 `[]` |
| GET | `/public/slug/:programId/:slug` | Public | — | 根据项目 ID 和 slug 获取已上线的学习单元。没有匹配项时返回 `{}` |
| GET | `/` | JWT | Lessons.Edit | 列出教会的学习单元，按 `sort` 排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某个学习单元 |
| GET | `/program/:programId` | JWT | Lessons.Edit | 教会在某项目中的学习单元，无论是否已上线，按 `sort` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新学习单元（批量）。每项：`{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`。若 `programId`，或若已有的 `id` 配上新图片但不属于该教会，返回 404。`programId` 仅在创建时保存；更新不会移动学习单元 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除学习单元。不属于该教会时返回 404；仍包含课程或文件时返回 400 及 `{ errors }`。返回 `{ id }` |

## 学习单元分类

基础路径：`/studyCategories`

分类行将项目的学习单元归入带名称的标题之下。每行为 `{ id, programId, studyId, categoryName, sort }`。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | 某项目的所有分类行，按 `sort` 排序。不应用 `live` 过滤 |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | 某项目中使用的不重复分类名称，为排序后的字符串数组 |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | 某项目中某一分类的行，按 `sort` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新分类行（批量）。每个 `programId` 和 `studyId` 都必须属于该教会，否则返回 404。保存后，第一项中的分类会按其当前顺序从 0 开始重新编号 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除分类行。该行不存在或其项目不属于该教会时返回 404 |

## 课程

基础路径：`/lessons`

下文中的"展开的课程数据"指 `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`，其中每个场地携带其 `sections`，每个段落携带其 `roles`，每个角色携带其 `actions`；资源包和附加项携带其 `file`，资源则携带其 `variants` 和带有文件的 `assets`。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | 以嵌套 JSON 形式返回目录：`{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`。课程名称为 `name: title`，课程还带有 `bottomLine`、`verse`、`parentQuestion` 和 `parentNote`，每个场地的 `apiUrl` 为其 `/venues/public/feed/:id` 的绝对 URL。仅包含已上线的学习单元和课程。不带 `providerId` 时，项目为提供方也已上线的已上线项目；带 `providerId` 时，返回该提供方的每个项目，且不检查项目的 `live` 标记 |
| GET | `/public/actionTree?providerId=` | Public | — | 与 `/public/tree` 相同，但细化到动作：项目、学习单元、课程、场地、段落，然后是 `actions`，格式为 `{ id, name, actionType, roleName }`（`name` 为动作内容的前 50 个字符）。没有动作的分支会被省略。`providerId` 的行为与 `/public/tree` 相同 |
| GET | `/public/:id` | Public | — | 已上线课程的展开课程数据。课程或其学习单元未上线时返回 404 |
| GET | `/public/ids?ids=` | Public | — | 按逗号分隔的 ID 获取已上线的课程。`ids` 为必填 |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | 通过三个 slug 查找的展开课程数据。项目、学习单元或课程缺失或未上线时返回 `{}` |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | 相同的查找，但返回 `{ venues }`，其中每个场地都采用订阅源格式（参见 `/venues/public/feed/:id`）。过期的视频链接会先被刷新。没有已上线的匹配项时返回 `{}` |
| GET | `/public/studies?ids=` | Public | — | 按逗号分隔的学习单元 ID 获取已上线的课程，按 `sort` 排序。缺少 `ids` 时返回 `[]` |
| GET | `/public/study/:studyId` | Public | — | 某学习单元中已上线的课程，按 `sort` 排序 |
| GET | `/` | JWT | Lessons.Edit | 列出教会的课程，按 `sort` 排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某节课程 |
| GET | `/study/:studyId` | JWT | Lessons.Edit | 教会在某学习单元中的课程，无论是否已上线，按 `sort` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新课程（批量）。每项：`{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`。若 `studyId`，或若已有的 `id` 配上新图片但不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除课程。不属于该教会时返回 404；仍包含文件时返回 400 及 `{ errors }`。返回 `{ id }` |

### 示例：加载公开目录

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## 场地

基础路径：`/venues`

场地承载播放器使用的两种格式。**订阅源**（`/public/feed/:id`）是包含文件的完整教学脚本。**播放列表**（`/playlist/:venueId`、`/playlistNew/:venueId`）只保存屏幕上播放的内容：按顺序排列的 `Play` 和 `Add-on` 动作。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | 一个场地，包含其 `sections`，每个段落包含 `roles`，每个角色包含 `actions`。场地不存在时返回 404。不检查课程的 `live` 标记 |
| GET | `/public/lesson/:lessonId` | Public | — | 某课程的每个场地，按 `sort` 排序，嵌套结构相同。不检查课程的 `live` 标记 |
| GET | `/public/feed/:id` | Public | — | 场地订阅源：`{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`。每个段落为 `{ id, name, sort, materials, actions }`，每个动作为 `{ id, actionType, content, sort, roleId, role, files }`。动作类型转为小写，`Download` 动作不出现在段落中，`Add-on` 动作则被报告为 `play`。场地不存在或其课程或学习单元未上线时返回 404 |
| GET | `/public/actions/:id` | Public | — | 供选择器使用的摘要：`{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`。`name` 为动作内容的前 50 个字符，`seconds` 为估算时长，没有动作的段落会被省略。场地不存在时返回 404 |
| GET | `/public/planItems/:id` | Public | — | 将场地转为服务计划条目：`{ venueName, items }`，其中有一个 `header` 条目，其 `children` 为每个段落对应的一个 `lessonSection` 条目，每个条目带有估算的 `seconds`。场地不存在时返回 404 |
| GET | `/public/images?ids=` | Public | — | 按逗号分隔的场地 ID 返回 `[{ venueId, lessonImage }]`。缺少 `ids` 时返回 `[]` |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | 按段落分组的播放列表：`{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`。`resolution=1080` 选择 1080p 视频链接（否则为 720p）；`mode=web` 则将视频以 `provider:videoId` 引用的形式返回，而非文件链接。循环播放的文件以及长度未知的文件，其 `seconds` 为 `3600`。场地不存在或其课程未上线时返回 404。会为该课程记录一次播放列表下载，每个 IP 地址每天最多计一次 |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | 相同内容，但采用幻灯片格式：`{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`，每个可播放动作对应一条消息。参数、404 规则和下载记录与 `/playlist/:venueId` 相同 |
| GET | `/` | JWT | Lessons.Edit | 列出教会的场地，按 `sort` 排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某个场地 |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | 教会某课程的场地，按 `sort` 排序 |
| GET | `/names/classroom/:classroomId` | JWT | — | 教会某间教室中已排期课程的不重复场地名称，为排序后的字符串数组 |
| GET | `/timeline?venueIds=` | JWT | — | 按逗号分隔的场地 ID 返回时间线卡片：`[{ postType: "venue", postId, studyName, name, description, image, slug }]`，其中 `slug` 为该课程的 `/program/study/lesson` 路径。不限于调用者所在的教会。缺少 `venueIds` 时返回 `[]` |
| POST | `/` | JWT | Lessons.Edit | 创建或更新场地（批量）。每项：`{ id?, lessonId, name, sort }`。若 `lessonId` 不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除场地及其段落、角色和动作。返回 `{}` |

## 段落

基础路径：`/sections`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | 某场地的段落，按 `sort` 排序 |
| GET | `/public/lesson/:lessonId` | Public | — | 某课程中每个场地的段落，按 `sort` 排序 |
| GET | `/public/feed/:id` | Public | — | 订阅源格式的单个段落：`{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`，其中 `section` 包含其动作及动作的文件。段落不存在时返回空响应体。若段落的课程、学习单元或项目未上线，则以 `500` 失败 |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | 教会某场地的段落，按 `sort` 排序 |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | 将一个段落连同其角色和动作复制到另一个场地。这是一个会写入数据的 `GET`。只有源段落和目标场地都属于该教会时才会执行；否则返回 401 及 `{ errors }`。返回 `[]` |
| POST | `/` | JWT | Lessons.Edit | 创建或更新段落（批量）。每项：`{ id?, lessonId, venueId, name, sort, materials }`。若 `venueId` 或 `lessonId` 不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除段落及其角色和角色下的动作。返回 `{}` |

## 角色

基础路径：`/roles`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | 某课程中每个段落的角色，按 `sort` 排序 |
| GET | `/:id` | Public | — | 根据 ID 获取角色。此路由为匿名访问，且不限定教会，尽管其路径中没有 `public` 段 |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | 教会某段落的角色，按 `sort` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新角色（批量）。每项：`{ id?, lessonId, sectionId, name, sort }`。若 `sectionId` 或 `lessonId` 不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除角色。其动作不会随之删除。返回 `{}` |

## 动作

基础路径：`/actions`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | 某课程中的每个动作，按 `sort` 排序 |
| GET | `/public/feed/:id` | Public | — | 订阅源格式的单个动作：`{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`，其中 `action` 带有其可播放的 `files`。动作、其角色或其段落不存在时返回空响应体。若课程、学习单元或项目未上线，则以 `500` 失败 |
| GET | `/:id` | JWT | — | 根据 ID 获取动作。动作不存在或属于其他教会时返回 404 |
| GET | `/role/:roleId` | JWT | Lessons.Edit | 教会某角色的动作，按 `sort` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新动作（批量）。每项：`{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`。若 `roleId`、`lessonId`、`resourceId`、`assetId` 或 `externalVideoId` 不属于该教会，返回 404。不检查 `addOnId`，因为附加项是共享目录 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除动作。返回 `{}` |

## 附加项

基础路径：`/addOns`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | 所有教会的每个附加项，按 `category`，再按 `name` 排序。带有视频的附加项还会携带其 `seconds` |
| GET | `/public/:id` | Public | — | 单个附加项，包含其 `video`（外部视频记录）、`seconds`，以及（若有）`file`。附加项不存在时返回空响应体 |
| GET | `/` | JWT | Lessons.Edit | 列出教会的附加项，按 `category`，再按 `name` 排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取附加项。不限于调用者所在的教会 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新附加项（批量）。每项：`{ id?, providerId, category, name, image, addOnType, fileId }`。若已有的 `id` 配上新图片但不属于该教会，返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除附加项。返回 `{}` |

## 年度计划

基础路径：`/yearPlans`

年度计划的结构为 `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`。每一周为 `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`。读取时，空白的 `programId`、`studyId`、`studyName`、`lessonName`、`venueId` 和 `venueName` 会根据课程补全。空白的场地会从课程的场地中挑选：先是名称与 `venuePreference`（以逗号分隔的名称列表，先尝试精确匹配，再尝试部分匹配）匹配的第一个场地，否则为课程的第一个场地。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | 已上线的年度计划及其各周，按 `sort`，再按 `name` 排序。名称仅根据已上线的课程和学习单元补全 |
| GET | `/public/:id` | Public | — | 一个已上线的年度计划及其各周。不存在或未上线时返回 404 |
| GET | `/` | JWT | Lessons.Edit | 教会的年度计划及其各周，无论是否已上线 |
| GET | `/:id` | JWT | Lessons.Edit | 教会的某个年度计划及其各周。不属于该教会时返回 404 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新年度计划（批量）。当某项包含 `weeks` 时，该计划原有的周会被删除，并替换为该列表；若不传 `weeks`，则保留原有的周。已有的 `id` 不属于该教会时返回 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除年度计划及其各周。返回 `{}` |

## 提供方

基础路径：`/providers`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | 列出所有提供方。此处不应用提供方的 `live` 标记 |
| GET | `/public/:id` | Public | — | 根据 ID 获取提供方。此处不应用提供方的 `live` 标记 |
| GET | `/stats` | Public | — | 资料库总计：`{ providers, studies, lessons }`，分别统计所有提供方、已上线的学习单元和已上线的课程 |
| GET | `/` | JWT | — | 列出教会的提供方 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某个提供方 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新提供方（批量）。只保存 `name`；`live` 无法通过此路由设置 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除提供方。返回 `{}` |

## 搜索

基础路径：`/search`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | 一个扁平数组，每个已上线项目（提供方也已上线）、每个已上线学习单元和每个已上线课程各对应一条搜索文档，用于构建客户端搜索索引。每条文档：`{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`。`type` 为 `program`、`study` 或 `lesson`，`id` 以其为前缀（`lesson-...`）。`categories` 为学习单元的分类名称，以逗号连接 |

## 资源包

基础路径：`/bundles`

资源包附加于一个内容项（由 `contentType` 加 `contentId` 指定，例如项目、学习单元或课程），并以一个 zip 文件的形式交付。保存资源包，或更改其中的任何内容，都会将其标记为 `pendingUpdate`；一个每五分钟运行一次的计划任务会重新生成已标记资源包的 zip。下方的队列路由让作者可以检查该任务并为自己的教会推动其执行。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | 根据 ID 获取教会的某个资源包 |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | 教会附加于指定项目或学习单元的资源包，用于选择资源的存放位置。两个参数都会被读取；将 `studyId=` 留空则仅按项目匹配 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 教会附加于某一内容项的资源包，按 `name` 排序 |
| GET | `/zip` | JWT | Lessons.Edit | 立即为教会最多五个已标记的资源包重新生成 zip，而无需等待计划任务。返回 `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | 教会的 zip 队列状态：`{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`。当某个已标记的资源包被视为卡住（其 `dateModified` 缺失或超过一小时）时，`status` 为 `WARNING`；已标记数量超过 10 个时为 `HIGH_LOAD`，否则为 `HEALTHY`。最多检查 50 个已标记的资源包 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新资源包（批量）。每项：`{ id?, contentType, contentId, name }`。每个保存的资源包都会被标记为待打包 zip |
| POST | `/:id/rezip` | JWT | Lessons.Edit | 将教会的某个资源包标记为待打包 zip。返回 `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | 清除教会卡住资源包的 `pendingUpdate` 标记（判断标准同 `/queue/health`，每次最多 100 个），但不重新打包。返回 `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除资源包及其资源、变体、素材和已存储的文件。返回 `{}` |

## 资源

基础路径：`/resources`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | 根据 ID 获取教会的某个资源 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 教会资源包中属于某一内容项的资源，按 `name` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新资源（批量）。每项：`{ id?, bundleId, name, category, loopVideo }`。若 `bundleId` 不属于该教会，返回 404。将资源移到不同内容项的资源包中时，会同时移动其已存储的文件，并将相关资源包标记为待打包 zip |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除资源及其变体、素材和已存储的文件，并将其所属资源包标记为待打包 zip。返回 `{}` |

## 变体

基础路径：`/variants`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | 根据 ID 获取教会的某个变体 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 教会某一内容项上每个资源的变体，按 `name` 排序 |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | 教会某资源的变体，按 `name` 排序 |
| GET | `/createWebms` | JWT | Lessons.Edit | 维护操作。为任意教会中每个拥有 MP4 变体但尚无 `WEBM` 变体的资源启动 WEBM 转码。返回 `{}` |
| POST | `/` | JWT | Lessons.Edit | 创建或更新变体（批量）。每项：`{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`。若 `resourceId` 不属于该教会，返回 404。将资源包标记为待打包 zip；若资源有 MP4 而没有 `WEBM` 变体，则启动 WEBM 转码 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除变体及其已存储的文件，并将资源包标记为待打包 zip。返回 `{}` |

## 素材

基础路径：`/assets`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | 根据 ID 获取教会的某个素材 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 教会某一内容项上每个资源的素材，按 `sort` 排序 |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | 教会某资源的素材，按 `sort` 排序 |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | 按逗号分隔的资源 ID 返回教会的素材，按 `sort` 排序。`resourceIds` 为必填 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新素材（批量）。每项：`{ id?, resourceId, fileId, name, sort }`。若 `resourceId` 不属于该教会，返回 404。将资源包标记为待打包 zip |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除素材及其已存储的文件，并将资源包标记为待打包 zip。返回 `{}` |

## 文件

基础路径：`/files`

文件记录的结构为 `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`。`contentPath` 为文件的 URL，由服务器设置。添加文件有两种方式：将其内容内联发送到 `POST /`，或使用某个 `postUrl` 路由请求上传目标，直接上传到存储中，然后在 `POST /` 时发送不带 `fileContents` 的记录。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的文件记录 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某条文件记录 |
| GET | `/cleanup` | JWT | Lessons.Edit | 维护操作。删除教会中没有任何资源包、素材或变体指向的文件记录，然后删除教会文件夹中没有任何剩余记录指向的已存储对象。返回 `{ paths }`，即已删除的存储路径 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新文件记录（批量）。每项：`{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`。若带有 `resourceId`，文件会归入该资源之下；否则归入 `contentType` 和 `contentId`，且二者必须指向教会拥有的内容（`program`、`study`、`lesson` 或 `addOn`），否则调用返回 401。`fileContents` 为可选的 base64 data URL，会被写入存储 |
| POST | `/postUrl` | JWT | Lessons.Edit | 为属于某资源的文件获取预签名上传目标。请求体：`{ resourceId, fileName }`。返回 `{ url, fields, key }`，有效期一小时；若服务在本地磁盘存储文件，则返回 `{}` |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | 对直接附加于某内容项的文件执行相同操作。请求体：`{ fileName }`。内容不属于该教会时返回 401 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除文件记录。此路由不会删除已存储的对象。返回 `{}` |

## 外部视频

基础路径：`/externalVideos`

外部视频的结构为 `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`。播放和下载链接来自视频提供商，且会过期，因此当 `downloadsExpire` 已过时，公开路由会刷新这些链接。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | 根据 ID 获取外部视频，并附带刷新后的链接。视频不存在时返回 404 |
| GET | `/download/:id` | Public | — | 重定向到该视频的 1080p 下载链接，若无 1080p 链接则重定向到 720p 链接。视频不存在或两个链接都没有时返回 404。订阅源使用此 URL 下载视频 |
| GET | `/:id` | JWT | Lessons.Edit | 根据 ID 获取教会的某个外部视频 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 教会某一内容项的外部视频，按 `name` 排序 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新外部视频（批量）。`contentType` 和 `contentId` 必须指向教会拥有的内容（`program`、`study`、`lesson` 或 `addOn`），否则返回 404。设置了 `videoId` 时，时长、播放和下载链接以及缩略图会从视频提供商加载，并覆盖所发送的值 |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除外部视频。返回 `{}` |

## 附加项播放列表

基础路径：`/addOnPlaylists`

一组命名的附加项列表：`{ id, providerId, name }`。源代码将这些路由以及下方的播放列表条目路由标记为当前未在使用。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取附加项播放列表。不限于调用者所在的教会 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新附加项播放列表（批量） |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除附加项播放列表。返回 `{}` |

## 附加项播放列表条目

基础路径：`/addOnPlaylistItems`

某个附加项在播放列表中的位置：`{ id, playlistId, addOnId, sort }`。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取附加项播放列表条目。不限于调用者所在的教会 |
| POST | `/` | JWT | Lessons.Edit | 创建或更新附加项播放列表条目（批量） |
| DELETE | `/:id` | JWT | Lessons.Edit | 删除附加项播放列表条目。返回 `{}` |

## 下载

基础路径：`/downloads`

发布者统计数据背后的下载日志。播放列表路由也会写入此日志。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | 记录下载（批量）。每项：`{ lessonId, fileId, fileName }`。令牌可选：若发送了令牌，教会和用户从令牌中获取；否则下载以无教会、无用户的方式记录。IP 地址和日期由服务器设置。若存在教会，其下载总数还会被推送到服务配置的营销系统中 |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | 在日期范围内从某项目下载过内容的不重复教会，格式为 `[{ churchId }]`。若该项目不属于调用者所在的教会，返回 401 及 `{ errors }`。两个日期均为必填，且 `endDate` 包含当天 |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | 按地理位置统计某项目的下载次数：`[{ lat, lon, city, state, country, totalDownloads }]`。仅统计其 IP 地址已完成地理定位的下载。访问规则和日期参数相同 |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | 某项目按学习单元统计的下载次数：`[{ id, studyName, downloadCount }]`，其中 `downloadCount` 为不重复 IP 地址的数量。访问规则和日期参数相同 |

## 教室

基础路径：`/classrooms`

教室的结构为 `{ id, name, recentGroupId, upcomingGroupId }`。这两个小组 ID 是主 API 中的小组 ID；`GET /person` 会将其与调用者所在的小组进行匹配。

下文的"当前排期"指教室中最早的、日期晚于 `date` 前一天的排期，即今天的课程或即将到来的下一节课。`date` 默认为固定 UTC-6 偏移的当前时间。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | 根据 ID 获取教室。此路由为匿名访问，且不限定教会，尽管其路径中没有 `public` 段 |
| GET | `/public/church/:churchId` | Public | — | 某教会的教室，按 `name` 排序 |
| GET | `/public/tree/:churchId` | Public | — | 某教会的教室，以播放器菜单形式返回：`{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`。每个 `apiUrl` 为该教室 `/playlistNew/:classroomId` 的生产环境 URL |
| GET | `/player/:churchId?classrooms=` | Public | — | 与上一菜单相同，但不含 `description`，并可选择仅限于 `classrooms` 中以逗号分隔的教室 ID |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | 教室当前排期的播放列表，采用 `/venues/playlist/:venueId` 的段落格式（文件没有 `thumbnail`），并应用排期教会的自定义设置（删除的项目被去掉，使用自定义顺序）。指向外部提供方的排期则根据该提供方的订阅源生成。`resolution=1080` 选择 1080p 视频链接。没有排期时返回 404 及 `{ error }`。会为该教会记录一次播放列表下载，每个 IP 地址每天最多计一次 |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | 与 `/venues/playlistNew/:venueId` 的幻灯片格式相同的内容。没有排期时返回 404 及 `{ error }`。此路由不处理指向外部提供方的排期：场地查找会以 `500` 失败 |
| GET | `/` | JWT | — | 列出教会的教室，按 `name` 排序 |
| GET | `/person` | JWT | — | 教会中 `recentGroupId` 或 `upcomingGroupId` 为调用者所在小组（取自令牌）之一的教室。调用者不在任何小组中时返回 `[]` |
| POST | `/` | JWT | Schedules.Edit | 创建或更新教室（批量） |
| DELETE | `/:id` | JWT | Schedules.Edit | 删除教室。其排期不会随之删除。返回 `{}` |

## 排期

基础路径：`/schedules`

排期的结构为 `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`。`scheduledDate` 以不含时间的日期形式存储。对于来自外部提供方的课程，`externalProviderId`、`programId`、`studyId`、`lessonId` 和 `venueId` 保存的是该提供方的 ID。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | 某教室的每条排期，按 `scheduledDate` 排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取排期。排期不存在或属于其他教会时返回 404 |
| GET | `/classroom/:classroomId` | JWT | — | 教会某教室的排期，按 `scheduledDate` 排序 |
| POST | `/` | JWT | Schedules.Edit | 创建或更新排期（批量）。若某 `classroomId` 不是教会的教室之一，返回 404。不检查 `venueId`，因为教室会排期其他教会发布的课程 |
| DELETE | `/:id` | JWT | Schedules.Edit | 删除排期。返回 `{}` |

## 自定义设置

基础路径：`/customizations`

自定义设置的结构为 `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`。`contentId` 是场地中某个段落、角色或动作的 ID。播放列表路由会读取两个 `action` 值：`remove` 会去掉该项目，`sort` 则使用 `actionContent` 作为排序号，取代发布者原本的排序号。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | 某教会对某场地的自定义设置。带有 `classroomId` 时，仅返回没有教室的行以及该教室的行 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某条自定义设置 |
| GET | `/venue/:venueId?classroomId=` | JWT | — | 教会对某场地的自定义设置，可使用相同的可选 `classroomId` 筛选 |
| POST | `/` | JWT | Schedules.Edit | 创建或更新自定义设置（批量） |
| DELETE | `/:id` | JWT | Schedules.Edit | 删除自定义设置。返回 `{}` |

## 外部提供方

基础路径：`/externalProviders`

外部提供方的结构为 `{ id, name, apiUrl }`：即教会已登记的第三方课程目录。`apiUrl` 必须返回结构与 `GET /lessons/public/tree` 相同的目录（项目、学习单元、课程、场地），且每个场地自己的 `apiUrl` 必须返回结构与 `GET /venues/public/feed/:id` 相同的场地订阅源。下方的公开路由代表调用者获取这些 URL。提供方 URL 必须是公开主机名上的 `https`（不允许 IP 地址或私有主机）；场地订阅源必须位于提供方自己的主机上（或 `lessons.church` 上）；不跟随重定向；每次获取在 10 秒后超时。提供方 ID 未知、获取失败或场地不在目录中，都会导致 `500`。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | 提供方的目录，从其 `apiUrl` 获取并原样返回 |
| GET | `/:id/venue/:venueId` | Public | — | 某个场地的订阅源，通过 ID 在整个目录中查找。若订阅源留空，则 `bottomLine`、`verse`、`parentQuestion` 和 `parentNote` 会从目录中的课程补全 |
| GET | `/:id/venue/:venueId/actions` | Public | — | 该场地的动作摘要，格式与 `/venues/public/actions/:id` 相同 |
| GET | `/:id/venue/:venueId/planItems` | Public | — | 该场地的服务计划条目，格式与 `/venues/public/planItems/:id` 相同 |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | 该场地的播放列表：`{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`。仅包含 `play` 动作。通过在目录中依次查找这四个 ID 来定位该场地 |
| GET | `/` | JWT | — | 列出教会的外部提供方 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会的某个外部提供方 |
| POST | `/` | JWT | Schedules.Edit | 创建或更新外部提供方（批量）。每项：`{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | 删除外部提供方。返回 `{}` |

## 内部与维护

这些路由供运维使用，而非供客户端应用调用。它们都不受共享密钥保护，因此**认证**和**权限**两列即为其全部保护。属于某个资源的维护路由会与该资源一同列出：`GET /bundles/zip`、`GET /bundles/queue/health`、`POST /bundles/queue/clear-stuck`、`GET /files/cleanup` 和 `GET /variants/createWebms`。

### 健康检查

基础路径：`/`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | 服务横幅：`{ name, version, status, timestamp }`。不访问数据库 |
| GET | `/favicon.ico` | Public | — | 始终返回 `204` 且无响应体 |
| GET | `/health` | Public | — | 健康检查。运行一个简单的数据库查询，并返回 `{ status, environment, modules: { loaded }, timestamp }`。HTTP 状态始终为 `200`；查询正常时 `status` 为 `healthy`，查询失败时为 `degraded`，因此应读取响应体而非状态码 |

### 转码回调

基础路径：`/pingback`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | 不执行任何操作。处理程序为空：它接受任何请求体，不做任何处理，也不返回任何数据。视频转码结果以通知事件的形式到达本服务，由单独的后台函数处理，而不是通过此路由 |

### IP 详情

基础路径：`/ipDetails`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | 按需运行 IP 地理位置回填。使用外部地理定位服务查询最多 10 个尚无位置信息的下载 IP 地址，并存储 `GET /downloads/:programId/geo` 所报告的城市、地区、国家、坐标和 ISP。适用于所有教会，不需要请求体，若未配置地理定位密钥则不执行任何操作。返回 `{}` |

### 临时

基础路径：`/temp`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | 扁平化的场地导出，保存在源代码中名为 `TempController` 的控制器中：`{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`。`Download` 动作被省略，且只有 `Play` 动作携带 `files`。它没有未找到的处理：场地不存在，或其课程、学习单元或项目未上线，都会以 `500` 失败。`/venues/public/feed/:id` 覆盖相同范围，但会返回 404 |

## 相关页面

- [端点参考](./index.md) —— 请求约定和主 API 的各模块
- [认证与权限](./authentication.md) —— 登录流程，以及本服务接受的 JWT
- [MCP 服务器](../mcp.md) —— `/lessons/...` 路径如何转发到本服务
- [LessonsApp](../../web-apps/lessons-app.md) —— 调用这些路由的 Lessons.church 网络应用
