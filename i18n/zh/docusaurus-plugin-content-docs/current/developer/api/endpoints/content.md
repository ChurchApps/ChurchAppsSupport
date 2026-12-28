---
title: "内容接口"
description: "ChurchApps 内容 API 的端点参考：网站页面、博客文章、讲道、活动、报名、房间和资源预订、文件、存储、圣经查询和诗歌。"
---

# 内容接口

<div class="article-intro">

内容模块负责管理网站页面、板块、元素、区块、链接、博客文章、重定向、讲道、播放列表、直播服务、活动、活动 RSVP、活动报名及其付款、带审批流程的房间和资源预订、精选日历、文件、自带存储服务商、图库、圣经译本与经文查询、诗歌、编排、全局样式、素材图片和设置。它是 API 中规模最大的模块，为所有 ChurchApps 应用中的 CMS、媒体/直播、日历与活动报名、崇拜策划和圣经功能提供支持。

</div>

**基础路径：** `/content`

## 页面

基础路径：`/content/pages`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | 按 URL 或 ID 加载完整页面树（板块、元素、区块）。通过 URL 获取时会去除内部 ID。基于 URL 的获取会校验 `pages.visibility`：受限页面会返回 `{ restricted: true, visibility }`，除非（可选的）JWT 满足访问条件 |
| GET | `/public/:churchId` | Public | — | 列出公开页面（`url`、`title`、`metaDescription`）；仅包含 `visibility = everyone` 的页面 |
| GET | `/:id` | JWT | — | 按 ID 获取页面 |
| GET | `/` | JWT | — | 列出教会的所有页面 |
| POST | `/duplicate/:id` | JWT | Content.Edit | 复制页面及其所有板块和元素 |
| POST | `/temp/ai` | JWT | Content.Edit | 保存 AI 生成的页面（一次调用中包含页面、板块和元素） |
| POST | `/importTree` | JWT | Content.Edit | 根据嵌套树结构创建页面（`title`、`url`、`sections[].elements[]…`）。始终插入调用者所属教会下；请求体中的 ID 会被忽略。行数据必须包含其 `column` 子项。最多 30 个板块 / 500 个元素 |
| POST | `/` | JWT | Content.Edit | 创建或更新页面（批量） |
| POST | `/:id/publish` | JWT | Content.Edit | 发布页面：保存其当前板块和元素的快照。之后公开的树请求将返回该快照，而编辑者仍看到工作副本。返回 `{ publishedAt }`。若页面不存在则返回 `404` |
| POST | `/:id/discard` | JWT | Content.Edit | 放弃未发布的更改：用已发布的快照替换页面的工作板块和元素。返回 `{ success: true }`。若页面没有已发布版本则返回 `400` |
| DELETE | `/:id` | JWT | Content.Edit | 删除页面 |
| DELETE | `/:id/published` | JWT | Content.Edit | 删除页面的已发布快照（清除 `publishedAt`），使公开的树请求重新返回工作副本 |

### 示例：加载页面树

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## 板块

基础路径：`/content/sections`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取板块 |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | 复制板块，或将其转换为可复用的区块 |
| POST | `/` | JWT | Content.Edit | 创建或更新板块（批量）。自动更新排序 |
| POST | `/tree` | JWT | Content.Edit | 在一次调用中创建一个板块及其完整的嵌套元素树。请求体：`{ section }`，其中 `section` 包含 `pageId` 或 `blockId` 以及嵌套的 `elements[]`。始终在调用者所属教会下插入新记录；请求体中的 ID 会被忽略。返回保存后的板块，并自动更新排序。当 `pageId` 和 `blockId` 均缺失、`answersJSON`、`stylesJSON` 或 `animationsJSON` 的值不是有效 JSON，或某个元素的答案未通过校验时，返回 `400` 及 `errors[]` |
| DELETE | `/:id` | JWT | Content.Edit | 删除板块（自动更新排序） |

## 元素

基础路径：`/content/elements`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取元素 |
| POST | `/duplicate/:id` | JWT | Content.Edit | 复制元素及其所有子项 |
| POST | `/` | JWT | Content.Edit | 创建或更新元素（批量）。自动管理行列和轮播幻灯片 |
| DELETE | `/:id` | JWT | Content.Edit | 删除元素 |

## 区块

基础路径：`/content/blocks`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取区块 |
| GET | `/` | JWT | — | 列出所有区块 |
| GET | `/:churchId/tree/:id` | Public | — | 加载包含板块和元素的完整区块树 |
| GET | `/blockType/:blockType` | JWT | — | 按类型加载区块（例如 footerBlock、elementBlock） |
| GET | `/public/footer/:churchId` | Public | — | 加载某教会的页脚区块树 |
| POST | `/` | JWT | Content.Edit | 创建或更新区块 |
| DELETE | `/:id` | JWT | Content.Edit | 删除区块 |

## 链接

基础路径：`/content/links`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | 根据 ID 获取链接。属于 `personLink` 分类的链接（即人员记录上的链接）在没有 People.View 时返回 `401` |
| GET | `/` | JWT | — (People.View for person links) | 列出所有链接。可选 `?category=` 筛选。除非请求 `?category=personLink&linkData=`（人员 ID），否则会排除人员链接；请求人员链接需要 People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | 按可见性加载链接（everyone、visitors、members、staff、groups） |
| GET | `/church/:churchId?category=` | Public | — | 按分类加载某教会的链接（公开） |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | 创建或更新链接（批量）。按分类自动排序。`personLink` 链接的批次需要 People.Edit，且每个链接都必须带有 `linkData`（人员 ID）。人员链接不能与其他链接混放在同一批次中，已有链接也不能移入或移出 `personLink` 分类（返回 `401`） |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | 删除链接 |

## 全局样式

基础路径：`/content/globalStyles`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/church/:churchId` | Public | — | 加载某教会的全局样式（若未设置则返回默认值） |
| GET | `/:id` | JWT | — | 根据 ID 获取全局样式记录 |
| GET | `/` | JWT | — | 加载当前已认证教会的全局样式 |
| POST | `/` | JWT | Content.Edit | 创建或更新全局样式 |
| DELETE | `/:id` | JWT | Content.Edit | 删除全局样式 |

## 页面历史

基础路径：`/content/pageHistory`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | 列出某页面的历史记录 |
| GET | `/block/:blockId` | JWT | Content.Edit | 列出某区块的历史记录 |
| GET | `/:id` | JWT | Content.Edit | 根据 ID 获取历史记录 |
| POST | `/` | JWT | Content.Edit | 保存页面/区块快照。会定期清理超过 30 天的记录 |
| POST | `/restore/:id` | JWT | Content.Edit | 从历史快照恢复页面/区块（删除当前内容并根据快照重新创建） |
| POST | `/restoreSnapshot` | JWT | Content.Edit | 从内联快照对象恢复。请求体：`{ pageId, blockId, snapshot }` |

## 文章（博客）

基础路径：`/content/posts`

博客文章是独立的记录：`title`、`slug`（每个教会内唯一）、`excerpt`、`content`（Markdown 正文）、`authorId`、`photoUrl`、`publishDate`、`category` 和 `tags`。保存文章时会去除 `category` 首尾的空白。设置了 `publishDate` 且已过该时间后，文章即为已发布。读取接口会根据 `authorId` 为每篇文章补充 `authorName`。参见[网站构建器架构](../../architecture/website-builder.md#blog)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | 公开 | — | 分页列出已发布的文章（每页最多 50 篇）。可重复 `category` 参数（`?category=A&category=B`，最多 50 个），以返回属于所列任一分类的文章；匹配时忽略首尾空格 |
| GET | `/public/:churchId/categories` | 公开 | — | 已发布文章中所有不重复的分类，已去除空白并按字母顺序排序 |
| GET | `/public/:churchId/slug/:slug` | Public | — | 按 slug 获取已发布的文章 |
| GET | `/rss/:churchId?siteUrl=` | Public | — | 已发布文章的 RSS 2.0 订阅源（链接格式为 `{siteUrl}/blog/{slug}`） |
| GET | `/:id` | JWT | — | 根据 ID 获取文章。草稿或定时发布的文章返回 `null`，除非调用者具有 Content.Edit 权限 |
| GET | `/` | JWT | — | 列出教会的所有文章。不具有 Content.Edit 的调用者仅可获取其有权阅读的已发布文章 |
| POST | `/` | JWT | Content.Edit | 创建或更新文章（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除文章 |

## 重定向

基础路径：`/content/redirects`

每个教会的 URL 重定向（`fromPath` → `toPath`），每个教会最多 200 条。路径会被标准化（转为小写、以斜杠开头、末尾无斜杠），且 `fromPath` 在每个教会内唯一。B1App 会在可能出现 404 的情况下解析这些重定向，并返回 HTTP 308。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?path=` | Public | — | 解析某路径（省略 `path` 时列出所有重定向） |
| GET | `/:id` | JWT | — | 根据 ID 获取重定向 |
| GET | `/` | JWT | — | 列出教会的所有重定向 |
| POST | `/` | JWT | Content.Edit | 创建或更新重定向。拒绝 `fromPath = toPath` 的情况，并强制执行 200 条的上限 |
| DELETE | `/:id` | JWT | Content.Edit | 删除重定向 |

## 讲道

基础路径：`/content/sermons`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/freeshowSample` | JWT | — | 获取 FreeShow 播放列表结构示例 |
| GET | `/public/tvWrapper/:churchId` | JWT | — | 获取电视应用的封装数据，包含讲道、课程和 FreeShow 来源 |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | 将单个讲道获取为电视订阅源播放列表 |
| GET | `/public/tvFeed/:churchId` | Public | — | 将所有公开的播放列表/讲道获取为电视订阅源 |
| GET | `/public/:churchId` | Public | — | 列出某教会的所有公开讲道 |
| GET | `/public/download/:churchId/:sermonId` | Public | — | `302` 重定向到已发布讲道的媒体文件：其 `audioUrl`，或当 `videoUrl` 直接指向 `.mp3`、`.m4a` 或 `.mp4` 文件时为 `videoUrl`。上传到平台 S3 存储中该教会讲道文件的文件，会获得一个短期有效的签名链接，下载时以讲道标题命名。当讲道不存在、尚未发布或没有直接的媒体 URL 时返回 `404` |
| GET | `/rss/:churchId?siteUrl=` | Public | — | 教会已发布讲道的播客 RSS 2.0 订阅源（`application/rss+xml`，包含 iTunes 标签），仅包含具有直接媒体文件的讲道（与下载路由规则相同）。条目链接格式为 `{siteUrl}/sermons/{id}`。标题取自 `podcastTitle` 设置（未设置时使用教会名称），图片取自 `podcastImage`（未设置时使用教会标志） |
| GET | `/timeline?sermonIds=` | JWT | — | 加载讲道的时间线数据 |
| GET | `/lookup?videoType=&videoData=` | Public | — | 从 YouTube 或 Vimeo 查询讲道元数据 |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | 根据讲道字幕生成 AI 社交媒体帖子建议 |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | 根据 URL 生成 AI 课程大纲 |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | 从 YouTube 频道导入视频。YouTube 搜索 API 在标题和描述中使用的 HTML 实体（如 `&amp;` 和 `&#39;`）会被解码 |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | 从 Vimeo 频道导入视频 |
| GET | `/:id` | JWT | — | 根据 ID 获取讲道 |
| GET | `/` | JWT | — | 列出所有讲道 |
| POST | `/` | JWT | StreamingServices.Edit | 创建或更新讲道。接受数组或单个讲道对象（始终返回数组）；请求体为空时返回 400。支持 base64 缩略图上传 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 删除讲道 |

### 示例：查询 YouTube 讲道

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## 播放列表

基础路径：`/content/playlists`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取播放列表 |
| GET | `/` | JWT | — | 列出所有播放列表 |
| GET | `/public/:churchId` | Public | — | 列出某教会的所有公开播放列表 |
| POST | `/` | JWT | StreamingServices.Edit | 创建或更新播放列表（批量，支持 base64 缩略图上传） |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 删除播放列表 |

## 直播服务

基础路径：`/content/streamingServices`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | 获取某服务加密的主持人聊天室 ID |
| GET | `/` | JWT | — | 列出所有直播服务。自动清理已过期的非重复服务，并推进重复服务 |
| POST | `/` | JWT | StreamingServices.Edit | 创建或更新直播服务（批量） |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 删除直播服务（同时清除被封禁的 IP） |

## 播客订阅源

基础路径：`/content/podcast`

读取第三方播客订阅源，供网站的播客元素使用。教会自己的讲道播客订阅源为 `GET /content/sermons/rss/:churchId`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/feed?url=` | Public | — | 获取播客 RSS 订阅源并以 JSON 形式返回：`{ title, description, image, link, author, episodes }`，每个单集为 `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }`（`duration` 单位为秒；最多 200 集）。结果缓存 15 分钟。当 `url` 缺失、不是 `http`/`https`，或指向被封禁或私有主机时返回 `400`；当响应不是 RSS 订阅源时返回 `422`；当无法加载订阅源时返回 `502` |

## 活动 {#events}

基础路径：`/content/events`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | 加载某小组的时间线活动（包含例外日期，以便跳过已删除的场次） |
| GET | `/timeline?eventIds=` | JWT | — | 加载当前用户所在小组的时间线活动（包含例外日期） |
| GET | `/registerable` | JWT | — | 列出教会中设置了 `registrationEnabled` 的活动，按开始时间排序 |
| GET | `/requests/mine` | JWT | — | 列出调用者提交的活动申请（`requestedBy` 为调用者人员的活动），按最近开始的排在最前。每个活动都包含 `bookings` 数组，其中为其房间和资源预订（`roomName` / `resourceName`、`status`） |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | 与 `/requests/mine` 相同，但针对其他人员 |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | 列出等待审批的活动申请（`approvalStatus` 为 `pending`），按开始时间排序 |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | 列出已批准和已拒绝的活动申请，按最近开始的排在最前 |
| GET | `/subscribe/mine` | JWT | — | 获取调用者个人日历订阅源的凭据：`{ churchId, personId, token }`。将这三项全部传给 `GET /subscribe`（`?churchId=&personId=&token=`）即可返回该人员的 ICS 订阅源；令牌错误则返回 `401`。令牌是与教会和人员绑定的签名，没有有效期。若用户没有人员记录则返回 `400` |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | 以 ICS 日历订阅源（`text/calendar`）的形式订阅活动。必须提供 `churchId`（缺少则返回 `400`），并同时提供以下之一：`groupId`（该小组的公开活动）；`roomId`（已获批准预订该房间的活动，其中非公开的活动会以 "Reserved" 列出，且不包含描述或地点）；`curatedCalendarId`（该精选日历上的公开活动）；或者 `personId` 加上来自 `/subscribe/mine` 的 `token`（该人员所在小组即将举行和重复的活动，以及教会精选日历上的公开活动；令牌缺失或错误时返回 `401`）。若同时发送多个参数，则按上述顺序使用第一个 |
| GET | `/group/:groupId` | JWT | — | 获取某小组的活动（包含例外日期） |
| GET | `/public/tag/:churchId/:tag` | Public | — | 列出 `tags` 包含指定标签的公开活动，按开始时间排序。不包含 `confirmationMessage` |
| GET | `/public/registerable/:churchId` | Public | — | 列出教会中设置了 `registrationEnabled` 的活动，按开始时间排序。不包含 `confirmationMessage` |
| GET | `/public/group/:churchId/:groupId` | Public | — | 获取某小组的公开活动 |
| GET | `/public/:churchId/:id` | Public | — | 获取用于公开页面的单个活动，包含 `roomNames`（来自未被拒绝预订的房间）。对于待审批或已拒绝的活动，以及不接受报名的私人活动，返回 `null` |
| GET | `/public/:churchId/:id/ical` | Public | — | 将该单个活动下载为 `.ics` 文件（`text/calendar`，已应用例外日期）。若该活动因相同规则被隐藏，则返回 `404` |
| GET | `/holidays?start=&end=` | JWT | — | 列出日期范围内的节假日，格式为 `[{ date, name }]`（`date` 为 `YYYY-MM-DD`），数据来自固定的美国节假日集合。`start` 默认为今天，`end` 默认为 `start` 之后一年 |
| GET | `/:id` | JWT | — | 根据 ID 获取活动 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 创建或更新活动（批量）。若无 Content.Edit 或 Calendars.Admin，批次中的每个活动都必须带有调用者所负责小组的 `groupId`，而被更新的活动也必须已属于调用者所负责的小组（否则返回 `401`） |
| POST | `/conflicts` | JWT | — | 在保存之前，检查拟定的活动及其房间/资源预订是否存在冲突。请求体：`{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`。返回 `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }` 的数组，其中 `type` 为 `room`（已被预订）、`resource`（剩余数量不足）或 `blockout`；空数组表示没有冲突。已被拒绝的预订以及 `eventId` 本身的预订会被忽略，重复活动会检查未来约一年的情况 |
| POST | `/request` | JWT | — | 提交活动申请。请求体：`{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`。会创建一个私人活动，其 `approvalStatus` 为 `pending`，`requestedBy` 设为调用者，并为每个房间和资源各创建一条预订（每种最多 50 个；未知 ID 会被跳过）。仅当调用者属于该小组或具有 Content.Edit 时，才会保留 `groupId`。返回 `{ event, bookings }`。用户没有人员记录时返回 `401` |
| POST | `/ical` | JWT | Content.Edit | 从 iCalendar 文件批量创建活动。请求体：`{ ics, groupId, visibility? }`，其中 `ics` 为文件的文本内容，`visibility` 默认为 `public`。为每个 `VEVENT`（最多 500 个）在该小组中创建一个活动，包含其标题、描述、地点、开始、结束、全天标志和重复规则；没有可用 `TZID` 的时间按教会时区解读。返回已创建的活动。缺少 `ics` 或 `groupId` 时返回 `400` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | 批准活动申请：将 `approvalStatus` 设为 `approved`，记录 `resolvedBy` 和 `resolvedDate`，将活动设为公开，并通知申请人。若活动不存在则返回 `404` |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | 拒绝活动申请：将 `approvalStatus` 设为 `rejected`，将活动设为私人，并通知申请人。请求体：`{ reason? }`（可选，前 500 个字符会加入通知）。若活动不存在则返回 `404` |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | 将申请重新指派给其他人员。请求体：`{ personId }`。会在该活动的每条预订上设置 `requestedBy`，若该活动本身就是申请（具有 `approvalStatus`），还会在活动上设置。返回 `{ event, bookings }`。若活动不存在则返回 `404`；若缺少 `personId` 或该人员不属于教会，则返回 `400` |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | 删除活动及其预订。活动所属小组的负责人可以删除该活动，申请人也可撤回自己待处理的申请 |

活动记录包含 `photoUrl`（在公开活动页面和即将到来的活动卡片上显示的 16:9 活动图片）、`tags`（以逗号分隔，供网站日历元素的标签筛选器使用），以及 `notesViewRole` / `notesPostRole`（`null` 时为 `staff`，也可为 `leaders` 或 `members`），用于控制活动 `eventNote` 对话的访问权限，参见[小组和活动笔记访问控制](./messaging.md#group-and-event-notes-access-control)。公开的精选活动响应也会包含每个活动的 `photoUrl` 和 `tags`。

活动申请（`POST /request`）是一个 `approvalStatus` 为 `pending` 且 `requestedBy` 为某人员的活动。在有 Content.Edit 或 Calendars.Admin 权限的人批准或拒绝之前，它会一直保留在 `GET /pending` 中。批准或拒绝活动并不会更改其房间和资源预订，这些预订有各自的状态，参见[活动预订](#event-bookings)。

## 活动 RSVP

基础路径：`/content/events`

RSVP 属于小组活动，并按场次存储：每位人员针对每个 `occurrenceStart` 有一个回复（`yes`、`no` 或 `maybe`）。下文中的"小组成员"指活动所属小组的成员。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | 某小组活动在某日期范围内（默认为从现在起至未来 90 天）的 RSVP 人数。每个有回复的场次返回一条记录：`{ eventId, occurrenceStart, yes, no, maybe, mine }`，其中 `mine` 为调用者自己的回复，若无则为 `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | 列出某一场次的回复：`[{ id, personId, response, occurrenceStart }]`。缺少 `occurrenceStart` 时返回 `400`；活动不存在时返回 `404` |
| POST | `/:eventId/rsvp` | JWT | Group member | 设置调用者本人对某一场次的回复。请求体：`{ occurrenceStart, response }`。再次保存会替换之前的回复。当活动设置了 `rsvpDisabled`、缺少 `occurrenceStart`，或 `response` 不是 `yes`、`no` 或 `maybe` 时返回 `400`；活动不存在时返回 `404` |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | 删除调用者本人对某一场次的回复。缺少 `occurrenceStart` 时返回 `400`；活动不存在时返回 `404` |

## 活动例外

基础路径：`/content/eventExceptions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取活动例外 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 创建或更新活动例外（批量）。负责人只能为其所负责小组中的活动添加例外 |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | 删除活动例外 |

## 活动预订 {#event-bookings}

基础路径：`/content/eventBookings`

预订会为活动保留一个房间或某资源的一定数量，其 `status` 为 `pending`、`approved` 或 `rejected`。预订将 [活动](#events) 下的活动申请路由与下文的 [房间](#rooms)、[资源](#resources)、[日历不可用时段](#calendar-blockouts) 和 [活动模板](#event-templates) 各节连接起来。若房间或资源没有 `approvalGroupId`，或提交预订的人员属于该审批小组，则新预订会立即获批；否则保持 `pending`，直到审批小组的成员或具有 Content.Edit 或 Calendars.Admin 权限的人批准或拒绝。计划任务会将新的待审批预订以摘要形式发送邮件给审批小组的成员。不可用时段用于标记房间、资源或整个场地不可用的时间，冲突检查（`POST /content/events/conflicts`）会将其与重叠的预订一并报告。模板是新活动的预设（标题、描述、时长、可见性、房间和资源）；API 仅负责存储它们。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | — | 列出某活动的预订，每条都包含 `roomName` 或 `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | 列出未被拒绝的预订，用于可用性日历。每行增加 `eventTitle`、`eventStart`、`eventEnd`、`eventRecurrenceRule`、`roomName` 和 `resourceName`。一次性活动在与时间窗口重叠时返回（默认为从现在起至未来一年）；重复活动始终返回，由客户端展开。`roomId` 和 `resourceId` 为可选筛选条件 |
| GET | `/pending` | JWT | — | 审批收件箱：待处理的预订，按最早的申请在前排序，包含活动、房间和资源详情，以及 `conflicts` 数组（格式同 `POST /content/events/conflicts`）。具有 Content.Edit 或 Calendars.Admin 的调用者可以看到所有待处理预订；其他调用者只能看到其房间或资源的审批小组为其所属小组的预订 |
| GET | `/resolved` | JWT | — | 审批历史：已批准和已拒绝的预订，按最近做出决定的排在最前，范围与 `/pending` 相同 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 创建或更新预订（批量）。每项包含 `eventId`、`roomId` 或 `resourceId`（二者同时发送时返回 `400`）、`quantity`（默认为 1），以及可选的 `setupMinutes` / `teardownMinutes`（每场次前后的缓冲时间）或 `startTime` / `endTime`（替代活动时间的绝对时间窗口）。负责人只能为其所负责小组的活动预订。新预订会将调用者记录为 `requestedBy`，并根据上述审批小组规则确定其状态。更新时只保存 `quantity`、`status`、准备/收尾时间以及 `startTime` / `endTime`：预订的活动、房间和资源在创建后固定不变，只有具有 Content.Edit 或 Calendars.Admin 的调用者才能设置 `status`（对于负责人，该状态会被保留；但当数量、准备/收尾时间或 `startTime` / `endTime` 发生变化时会重新计算，因此已批准的预订可能会回到 `pending`）。若 `id` 不存在则返回 `404` |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | 批准预订：将 `status` 设为 `approved`，记录 `resolvedBy` 和 `resolvedDate`，并通知申请人。可选请求体：`{ publish?, curatedCalendarId? }`。`publish: true` 还会将该预订的活动设为公开，并需要 Content.Edit 或 Calendars.Admin；若提供 `curatedCalendarId`，该活动还会被添加到该精选日历，这需要 Content.Edit（若日历不存在则返回 `400`）。若预订不存在则返回 `404` |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | 拒绝预订：将 `status` 设为 `rejected`，记录 `resolvedBy` 和 `resolvedDate`，并通知申请人。请求体：`{ reason? }`（可选，前 500 个字符会加入通知）。若预订不存在则返回 `404` |
| DELETE | `/:id` | JWT | Content.Edit or own request | 删除预订。没有 Content.Edit 的调用者只能删除自己申请的预订。若预订不存在则返回 `404` |

## 房间 {#rooms}

基础路径：`/content/rooms`

可供活动预订的房间。字段：`name`、`description`、`capacity`、`categoryName`、`active`，以及 `approvalGroupId`（审批该房间预订的小组成员；为空则表示预订无需审批）。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取房间 |
| GET | `/` | JWT | — | 列出所有房间，按名称排序 |
| POST | `/` | JWT | Content.Edit | 创建或更新房间（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除房间。引用它的预订和不可用时段会保留 |

## 资源 {#resources}

基础路径：`/content/resources`

可按数量预订的活动物品。字段：`name`、`description`、`quantity`（教会拥有的数量；当重叠的预订需要超出该数量时，冲突检查会报告冲突）、`categoryName`、`active`，以及 `approvalGroupId`（含义与房间相同）。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取资源 |
| GET | `/` | JWT | — | 列出所有资源，按名称排序 |
| POST | `/` | JWT | Content.Edit | 创建或更新资源（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除资源。引用它的预订和不可用时段会保留 |

## 日历不可用时段 {#calendar-blockouts}

基础路径：`/content/calendarBlockouts`

不可用时段会将某一时间范围（`startTime` 至 `endTime`，可选 `reason`）标记为某一房间（`roomId`）、某一资源（`resourceId`）不可用；若两者均未设置，则标记所有房间和资源不可用。不可用时段不会阻止预订被保存，而是由冲突检查进行报告。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取不可用时段 |
| GET | `/` | JWT | — | 列出所有不可用时段，按开始时间排序 |
| POST | `/` | JWT | Content.Edit | 创建或更新不可用时段（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除不可用时段 |

## 活动模板 {#event-templates}

基础路径：`/content/eventTemplates`

用于创建活动的已保存预设。字段：`name`、`title`、`description`、`durationMinutes`、`visibility`、`roomIds` 和 `resourcesJson`（两者均按发送时的原样以字符串形式存储）。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取活动模板 |
| GET | `/` | JWT | — | 列出所有活动模板，按名称排序 |
| POST | `/` | JWT | Content.Edit | 创建或更新活动模板（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除活动模板 |

## 精选日历

基础路径：`/content/curatedCalendars`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取精选日历 |
| GET | `/` | JWT | — | 列出所有精选日历 |
| POST | `/` | JWT | Content.Edit | 创建或更新精选日历（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除精选日历 |

## 精选活动

基础路径：`/content/curatedEvents`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | 获取某日历的精选活动（包含活动详情和例外日期；若设置了 `?withoutEvents` 则不包含） |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | 获取某日历的公开精选活动 |
| GET | `/:id` | JWT | — | 根据 ID 获取精选活动 |
| GET | `/` | JWT | — | 列出所有精选活动 |
| POST | `/` | JWT | Content.Edit | 创建或更新精选活动。支持 `eventIds` 数组以添加特定小组的活动 |
| DELETE | `/:id` | JWT | Content.Edit | 删除精选活动 |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | 从精选日历中移除某个特定活动 |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | 从精选日历中移除某小组的所有活动 |

## 报名

基础路径：`/content/registrations`

活动报名，包含分价格的参与者类型、附加选项、优惠码、付款和候补名单。[活动报名](../../architecture/registrations.md)完整描述了数据模型和流程。以下规则适用于所有报名相关章节：

- 报名的 `status` 为 `pending`（待付款）、`confirmed`（已确认）、`waitlisted`（候补中）或 `cancelled`（已取消）。只有 `pending` 和 `confirmed` 的报名会计入活动的 `capacity`、参与者类型或选项的 `capacity`，以及优惠码的 `maxUses`。
- 价格由服务器根据请求中的类型 ID、选项 ID 和数量计算得出。`totalAmount` 为扣除折扣后的价格，`amountPaid` 为付款减去退款，应付余额为两者之差。
- 报名表单在未登录状态下运行，因此公开路由在查询字符串或请求体中接收 `churchId`。
- 报名人（报名所属的人员）可以读取、编辑、支付和取消自己的报名。其他人读取需要 Registrations.View，修改需要 Registrations.Edit。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | 列出某活动的所有报名（所有状态），按最早在前排序，每条都包含其 `members`。活动所属小组的负责人也可以调用 |
| GET | `/event/:eventId/count?churchId=` | Public | — | 返回 `{ count }`：该活动 `pending` 和 `confirmed` 报名的数量（按报名计，而非按参与者计）。缺少 `churchId` 时返回 `400` |
| GET | `/event/:eventId/household` | JWT | — | 返回 `{ personIds }`：调用者本人，以及调用者家庭中已在该活动的某份未取消报名中（作为报名人或参与者）的成员。若用户没有人员记录，则为空 |
| GET | `/person/:personId` | JWT | Registrations.View or own record | 列出某人员作为报名人提交的报名，按最新在前排序，每条都包含其 `event` 和 `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | 获取一条报名及其 `members`、`selectionChoices`、`payments` 和 `event`。若报名不存在则返回空对象 |
| POST | `/register` | Public | — | 以访客、已登录成员或为他人代报名的工作人员身份提交报名。请求体：`{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`，若需要付款，还需附带付款字段。返回包含 `members` 的报名（没有人员记录的调用者，其 `personId` 和 `householdId` 会被省略）。规则和状态码参见[报名流程](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | 编辑报名。请求体：`{ notes?, formSubmissionId?, members?, selections? }`。若发送了 `members` 和 `selections`，则会以与 `POST /register` 相同的检查替换已保存的内容（`400` 表示类型、选项或数量无效；`409` 并附带 `type-full` 或 `selection-full` 表示名额已满，此时报名保持不变；`409` 并附带 `already-registered` 表示已在其他报名中），且报名人只能关联其所在家庭的参与者。随后会重新计算 `totalAmount`，只要仍满足 `minMembers`，就会保留该报名的优惠码。不会进行收费或退款，因此总额变化会以余额的形式显示。若报名不存在则返回 `404` |
| POST | `/:id/promote` | JWT | Registrations.Edit | 若活动仍有名额，则将候补报名转出候补名单。若尚有余额，则变为 `pending`，否则变为 `confirmed`，并向报名人发送邮件。若没有名额或报名不在候补中，返回 `409`；报名不存在则返回 `404` |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | 取消报名：将 `status` 设为 `cancelled` 并记录 `cancelledDate`，发出 `registration.cancelled` Webhook，向报名人发送邮件，然后在活动仍有名额时将最早的候补报名转为正式报名。付款记录会保留，不做退款。当报名人取消而活动关闭了 `allowSelfCancel` 时返回 `403`；已取消则返回 `400`；报名不存在则返回 `404` |
| POST | `/:id/restore` | JWT | Registrations.Edit | 将已取消的报名恢复为 `pending`（尚有余额）或 `confirmed`。若报名未取消，返回 `400`。若报名已不再符合条件，返回 `409` 并附带 `code`：`already-registered`（其中某人已在另一份报名中，`personIds` 列出这些人）、`event-full`、`type-full`（附带 `registrationTypeId`）或 `coupon-max-uses`。报名不存在则返回 `404` |
| DELETE | `/:id` | JWT | Registrations.Edit | 永久删除报名及其参与者和选项选择，然后在活动仍有名额时将最早的候补报名转为正式报名。若该报名存有任何付款或退款记录，返回 `409` 并附带 `code: "registration-has-payments"`；此时应改为取消该报名 |

### 报名流程 {#registering}

`POST /register` 会应用以下规则。除非另有说明，任何失败都不会保存任何内容。

- **活动。** 活动不存在时返回 `404`。报名未开启、尚未开始（`registrationOpenDate`）或已截止（`registrationCloseDate`）时返回 `400`。
- **访客。** 未登录的调用者，或已登录其他教会的调用者，在以下规则中被视为访客。
- **速率限制。** 访客每个 IP 地址每小时超过 30 次报名，或每个访客邮箱每小时超过 5 次报名，将返回 `429`。失败的收费也受到限制：每小时超过 15 次即返回 `429`，已登录的会员按登录账户计算，访客则按 IP 地址计算。
- **报名人。** 提供 `guestInfo` 时，报名人为教会中拥有该邮箱的人员，若不存在则新建一位会籍状态为 `Guest` 的人员。未提供时，已登录成员通过发送自己的 `personId` 为自己报名。在该教会具有 Registrations.Edit 的调用者若发送了他人的 `personId`，则将该人员作为工作人员添加（若该人员不存在则返回 `404`），且该报名永远不会被收费。若报名人已有一份未取消的该活动报名，返回 `409`。
- **参与者和选项。** 对于不是该活动有效且启用的参与者类型或选项、数量不是 1 或更大的整数，以及（当活动设有分价格的参与者类型时）没有参与者或参与者没有类型的请求，返回 `400`。参与者的 `personId` 仅对报名人家庭中的人员保留；工作人员添加的人员不受此限制，而没有人员记录的调用者提交的访客报名无法关联任何人。除非发送了 `guestInfo`，否则当报名人或已关联的参与者已在另一份未取消的报名中时，调用会返回 `409` 并附带 `status: "already-registered"` 和 `personIds`。
- **价格。** 总额为每位参与者的类型 `price` 加上每个选项的 `price` 乘以其数量。此处会再次校验 `couponCode` 并应用其折扣；无效的优惠码返回 `400` 并附带 `reason`（列于[报名优惠码](#registration-coupons)下）。
- **容量。** 活动已满时，若活动启用了 `waitlistEnabled`，则报名保存为 `waitlisted`（不收取付款，响应中 `status` 为 `"waitlisted"`）；否则调用返回 `409` 并附带 `status: "full"`。参与者类型已满时返回 `409` 并附带 `status: "type-full"` 和 `registrationTypeId`；选项已满时返回 `409` 并附带 `status: "selection-full"` 和 `selectionId`。
- **付款。** 总额为零时立即变为 `confirmed`。其他报名开始时为 `pending`，并在同一次调用中收取费用；但若由工作人员添加、教会没有付款网关，或发送了 `payLater: true` 而活动允许稍后付款（`allowPayLater`），则不收费（若活动不允许，返回 `400`）。收费金额为当前应付的金额：具有 `depositAmount` 的参与者类型取其定金，其他项目取全额，且不超过折扣后的总额。付款字段包括 `provider` 或 `gatewayId`（二者必须提供其一）、`type`（默认为 `card`）、`token` 或 `id`、`customerId`、`paymentMethodId` 以及 `currency`。收费成功后会记录为付款，并确认报名，剩余部分作为余额保留。收费失败返回 `400`。当启用了验证码校验时，访客还必须提供来自 `POST /giving/donate/captcha-verify` 的 `captchaPass`，否则调用返回 `403`。
- **之后。** 保存成功的报名会发出 `registration.created` Webhook，并向报名人发送确认邮件。候补报名会收到邮件，但不会发出 Webhook。若网关要求进一步的客户身份验证，调用会返回仍为 `pending` 的报名及一个 `payment` 对象；此时不会记录付款，也不会发送 Webhook 或邮件。

## 报名付款

基础路径：`/content/registrations`

报名的每一笔资金变动都是其付款账本中的一行，带有 `kind`：`charge`（通过教会付款网关进行的在线付款）、`payment`（由工作人员记录）或 `refund`（退款）。`charge` 和 `payment` 会增加 `amountPaid`。退款会减少 `amountPaid`，且永远不会更改报名的 `status`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | 列出某报名的账本行，按最早在前排序：`{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`。报名不存在则返回 `404` |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | 通过教会付款网关收取全部应付余额。请求体：`POST /register` 的付款字段（`provider` 或 `gatewayId`、`type`、`token` 或 `id`、`customerId`、`paymentMethodId`、`currency`）。会记录一条 `charge` 行，并在全额付清后确认 `pending` 的报名；返回该报名。每小时超过 15 次失败的收费返回 `429`（与 `POST /register` 共用计数），但具有 Registrations.Edit 的调用者除外。若网关要求进一步的客户身份验证，则返回附带 `payment` 对象的报名，且不记录任何内容。报名处于 `waitlisted` 时返回 `409`；没有余额或收费失败时返回 `400`；报名不存在则返回 `404` |
| POST | `/:id/payments` | JWT | Registrations.Edit | 记录线下付款。请求体：`{ amount, method, checkNumber? }`，其中 `method` 为 `cash`、`check` 或 `other` 之一（`checkNumber` 仅用于支票）。`amount` 必须大于零、最多两位小数，且不超过应付余额，否则返回 `400`。全额付清后确认 `pending` 的报名。对于已取消或候补中的报名、60 秒内重复录入的相同付款，或保存期间报名发生变化的情况，返回 `409`。返回 `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | 记录线下退款；不调用网关。请求体与 `/:id/payments` 相同。当 `amount` 无效或大于 `amountPaid` 时返回 `400`；60 秒内重复录入相同退款，或保存期间报名发生变化时返回 `409`。返回 `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | 通过付款网关对在线收费进行全额或部分退款。请求体：`{ amount }`。当付款不是在线收费、`amount` 超过该笔收费在之前退款后的剩余金额或超过报名的 `amountPaid`、网关不支持退款或网关拒绝时返回 `400`。当该报名上另一笔退款正在处理中时返回 `409`。付款不存在则返回 `404`。返回 `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | 向该活动中仍有余额未付且有电子邮件地址的每位 `pending` 或 `confirmed` 报名人发送邮件，内容包括其总额、已付金额和余额，并附带付款链接。返回 `{ sent }`。活动不存在则返回 `404` |

## 报名类型

基础路径：`/content/registrations/types`

参与者类型（例如成人和儿童）用于设定每位参与者的价格。字段：`eventId`、`name`、`description`、`price`、`depositAmount`（可选；报名时按每位参与者收取，而非全额）、`capacity`、`minAgeYears`、`maxAgeYears`、`formId`、`sort` 和 `active`。年龄限制仅存储，供客户端应用；API 不强制执行。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | 列出某活动启用的参与者类型，按 `sort` 排序，每项包含 `used`（`pending` 或 `confirmed` 报名中该类型的参与者数）和 `remainingCapacity`（若该类型没有 `capacity` 则为 `null`）。缺少 `churchId` 时返回 `400` |
| POST | `/` | JWT | Registrations.Edit | 创建或更新参与者类型（批量）。当 `depositAmount` 为零或负数，或大于 `price` 时返回 `400` |
| DELETE | `/:id` | JWT | Registrations.Edit | 删除参与者类型 |

## 报名选项

基础路径：`/content/registrations/selections`

选项是按数量选择的分价格附加项目。字段：`eventId`、`name`、`description`、`price`、`capacity`（所有报名可用的总数量）、`maxQuantity`、`sort` 和 `active`。`maxQuantity` 仅存储，供客户端应用；API 不强制执行。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | 列出某活动启用的选项，按 `sort` 排序，每项包含 `used`（`pending` 或 `confirmed` 报名中所选的总数量）和 `remainingCapacity`（若该选项没有 `capacity` 则为 `null`）。缺少 `churchId` 时返回 `400` |
| POST | `/` | JWT | Registrations.Edit | 创建或更新选项（批量） |
| DELETE | `/:id` | JWT | Registrations.Edit | 删除选项 |

## 报名优惠码 {#registration-coupons}

基础路径：`/content/registrations/coupons`

某一活动的折扣码。字段：`eventId`、`code`（匹配时不区分大小写）、`discountType`（`percent` 或 `amount`）、`value`、`startDate`、`endDate`、`minMembers`（最少参与者人数）、`maxUses` 和 `active`。百分比折扣按 `value` 的百分比减免总额，金额折扣则减去 `value`；总额永远不会低于零。若优惠码因以下原因之一被拒绝，则返回对应原因：`not-found`、`inactive`、`not-started`、`expired`、`min-members` 或 `max-uses`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | 列出某活动的折扣码，每个都包含 `uses`（使用过该码的 `pending` 和 `confirmed` 报名数） |
| POST | `/validate` | Public | — | 在结账前检查折扣码。请求体：`{ churchId, eventId, code, memberCount? }`（`memberCount` 默认为 1）。返回 `{ valid: true, discountType, value }` 或 `{ valid: false, reason }`。缺少 `churchId` 时返回 `400`；每个 IP 地址每小时超过 30 次检查时返回 `429` |
| POST | `/` | JWT | Registrations.Edit | 创建或更新折扣码（批量） |
| DELETE | `/:id` | JWT | Registrations.Edit | 删除折扣码 |

## 文件

基础路径：`/content/files`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | 按内容类型和内容 ID 获取文件。内容类型为 `person`（人员记录上的文件，`contentId` 为人员 ID）需要 People.View（否则返回 `401`） |
| GET | `/` | JWT | — | 列出网站的所有文件 |
| GET | `/:id` | JWT | — (People.View for person files) | 根据 ID 获取文件。人员文件（内容类型为 `person`）需要 People.View（否则返回 `401`） |
| GET | `/download/:id` | Public | — | 根据 ID 下载文件。响应通常为 `302` 重定向至文件实际存储的位置；对于连接的 Google Drive、Dropbox 或 OneDrive 账户中的文件，则为短期有效的服务商链接，最长可复用 30 分钟。内容类型为 `website` 或 `arrangement` 的文件对任何人开放。其他文件需要该文件所属教会的 JWT（否则返回 `401`）。人员文件（内容类型为 `person`）需要由 `/download/:id/link` 签发的已签名 `exp` 和 `sig` 查询参数（缺失、错误或已过期时返回 `401`）。文件不存在时返回 `404` |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | 获取下载文件的 URL：`{ url }`。对于大多数文件，即文件的 `contentPath`。对于人员文件，则为有效期为 5 分钟的已签名 `/download/:id` 链接，且调用者需要 People.View（否则返回 `401`）。文件不存在时返回 `404` |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | 查找团队 FreeShow 同步归档的存储位置。`teamId` 为小组 ID，`fileName` 必须为 `current.zip` 或 `previous.zip`（否则返回 `400`）。若归档位于平台内容主机的常规路径，返回 `{ external: false }`；若归档保存在教会连接的 Google Drive 中，则返回 `{ external: true, url, md5, modified, size }`（在首次上传之前只返回 `external`） |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | 上传文件（base64）。*若用户是与 `contentId` 对应小组的成员，同样允许。Base64 内容解码后不得超过 25 MB（否则返回 `400` `file_too_large`）。包含人员文件（内容类型为 `person`）的批次需要 People.Edit：其中每个文件都必须是人员文件，且 `contentId` 为人员 ID，并带有 `fileName`（否则返回 `400` `invalid_file`），每个文件都始终保存为新文件，且一位人员的文件总量最多为 100 MB（否则返回 `400` `storage_quota_exceeded`） |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | 获取预签名的 S3 上传 URL。*小组成员同样允许。每个内容项最大 100MB。对于人员文件（内容类型为 `person`），调用者需要 People.Edit，`contentId` 必须为人员 ID，且必须提供 `fileName`（否则返回 `400` `invalid_file`），一位人员的文件总量最多为 100 MB（否则返回 `400` `storage_quota_exceeded`） |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | 删除文件并将其从存储中移除。*小组成员同样允许。删除人员文件（内容类型为 `person`）需要 People.Edit。文件不存在时返回 `404` |

## 存储服务商

基础路径：`/content/storage`

教会可以为通过 `/content/files` 上传的文件连接自己的存储：`googledrive`、`dropbox`、`onedrive`，或兼容 S3 的存储桶（`s3`）。同一时间只启用一个服务商；若未启用任何服务商，文件将保存到平台默认存储。上传和下载流程参见[自带存储](../../architecture/byos-storage.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | 列出教会的存储服务商记录，格式为 `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`。密钥从不返回：已设置时 `apiKey` 和 `apiSecret` 显示为 `********`，`connected` 表示是否已存储 OAuth 令牌 |
| GET | `/status` | JWT | — | 获取教会上传当前所使用的存储：`{ provider }`（`churchapps` 为平台默认存储），若服务商提供配额信息，还会返回 `usedBytes` 和 `quotaBytes`；若配额查询失败，则返回 `error: "unavailable"` |
| POST | `/providers` | JWT | Content.Edit | 创建或更新服务商记录（批量）。字段：`provider`、`enabled`、`apiKey`、`apiSecret` 和 `settings`（JSON 字符串；对于 `s3`，包含 `endpoint`、`region`、`bucket` 和 `publicBase`）。不带 `id` 的条目会更新教会中相同 `provider` 的现有记录。发送 `********` 会保留已存储的密钥或密码，且 OAuth 令牌无法通过此路由设置。启用某条记录会停用教会的其他记录。当 `settings` 不是有效 JSON，或其 `endpoint` 不是 `https` URL，或指向被封禁或私有主机时返回 `400` |
| POST | `/exchange` | JWT | Content.Edit | 完成 OAuth 连接。请求体：`{ provider, code, codeVerifier, redirectUri }`，其中 `provider` 为 `googledrive`、`dropbox` 或 `onedrive` 之一。用授权码换取令牌，加密后存储在教会该服务商的记录上，启用该服务商并停用其他服务商。返回已脱敏的记录。服务商未知或换取失败时返回 `400` |
| DELETE | `/providers/:id` | JWT | Content.Edit | 断开服务商连接。若仍有文件存储在该服务商中，则保留记录但将其停用，以便下载和删除仍可正常工作，响应为 `{ disabled: true, fileCount }`。否则删除该记录 |

## 图库

基础路径：`/content/gallery`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/stock/:folder` | Public | — | 列出某文件夹中的素材照片 |
| GET | `/:folder` | JWT | Content.Edit or group leader | 列出某文件夹中的图库图片。任何小组的负责人无需 Content.Edit 即可调用 |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | 获取图库图片的预签名 S3 上传 URL。请求体：`{ folder, fileName, contentType?, size? }`。任何小组的负责人无需 Content.Edit 即可调用，但仅限 `.jpg`、`.jpeg`、`.png`、`.webp` 或 `.gif` 文件，且若发送了 `contentType`，则必须为 `image/jpeg`、`image/png`、`image/webp` 或 `image/gif`（否则返回 `400`）；其图片会以随机化的文件名存储。当 API 不将文件存储在 S3 中时，返回空对象 |
| POST | `/upload` | JWT | Content.Edit or group leader | 在请求体中上传图库图片，适用于将文件保存在本地磁盘的自托管安装；当 API 将文件存储在 S3 中时返回 `400`，此时必须使用 `/requestUpload`。请求体：`{ folder, fileName, contentType, fileContents }`，其中 `fileContents` 为 base64（最大 25 MB，否则返回 `400`）。返回 `{ key }`。任何小组的负责人无需 Content.Edit 即可上传，但仅限 `.jpg`、`.jpeg`、`.png`、`.webp` 或 `.gif` 图片（否则返回 `400`），且图片会以随机化的文件名保存 |
| DELETE | `/:folder/:image` | JWT | Content.Edit | 删除图库图片 |

## 圣经

基础路径：`/content/bibles`

所有圣经接口均为公开接口（无需身份验证）。数据从外部来源获取并在本地缓存。对 api.bible 的请求在 15 秒后超时；超时会返回 **504**。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | 列出所有圣经译本（若缓存为空，则从来源获取） |
| GET | `/stats?startDate=&endDate=` | Public | — | 获取某日期范围内的圣经查询统计 |
| GET | `/availableTranslations/:source` | Public | — | 列出某来源（例如 api.bible）的可用译本 |
| GET | `/updateTranslations` | Public | — | 同步所有来源的所有译本 |
| GET | `/updateTranslations/:source` | Public | — | 同步某一特定来源的译本 |
| GET | `/updateCopyrights` | Public | — | 更新缺少版权信息的译本的版权信息 |
| GET | `/:translationKey/updateCopyright` | Public | — | 更新某一特定译本的版权信息 |
| GET | `/:translationKey/search?query=&limit=` | Public | — | 在某译本中搜索经文 |
| GET | `/:translationKey/books` | Public | — | 获取某译本的书卷列表（本地缓存） |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | 获取某书卷的章列表（本地缓存） |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | 获取某章的经节列表（本地缓存） |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | 获取某一范围的经文内容。记录查询日志。部分译本因授权原因不使用缓存 |

### 示例：获取经文内容

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## 诗歌

基础路径：`/content/songs`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/search?q=` | JWT | — | 按查询词搜索诗歌 |
| GET | `/categories` | JWT | — | 教会的诗歌类别名称，按使用次数从多到少排列 |
| GET | `/:id` | JWT | — | 根据 ID 获取诗歌 |
| GET | `/` | JWT | Content.Edit | 列出所有诗歌 |
| POST | `/` | JWT | Content.Edit | 创建或更新诗歌（批量）。`categoryName` 会被修剪并截断为 50 个字符；空值则清除它 |
| POST | `/import` | JWT | — | 从 FreeShow 导入诗歌（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除诗歌 |

## 诗歌详情

基础路径：`/content/songDetails`

诗歌详情是全局的（不限于教会范围）。它们代表跨教会共享的标准诗歌元数据。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取诗歌详情（全局） |
| GET | `/` | JWT | — | 列出该教会的诗歌详情。带有 `?limit=&offset=&search=&category=`（任一参数）时，返回 `{ songDetails, count }`，即一页数据，每行包含每首诗歌的 `songId` 和 `categoryName`；`category` 仅保留属于该类别的诗歌 |
| POST | `/create` | JWT | — | 根据 PraiseCharts ID 创建诗歌详情（若已创建则返回现有记录）。会自动从 PraiseCharts 和 MusicBrainz 获取元数据 |
| POST | `/` | JWT | — | 创建或更新诗歌详情（批量） |

## 诗歌详情链接

基础路径：`/content/songDetailLinks`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取诗歌详情链接 |
| GET | `/songDetail/:songDetailId` | JWT | — | 获取某诗歌详情的所有链接 |
| GET | `/church/:service` | JWT | Content.Edit | 列出某一服务（链接的 `service` 值，例如 `CCLI` 或 `Spotify`）下，教会曲库中每首诗歌的链接 |
| POST | `/` | JWT | Content.Edit | 创建或更新诗歌详情链接（批量）。若已关联，则自动获取 MusicBrainz 数据。当 `MusicBrainz` 链接的 `serviceKey` 不是录音 ID（UUID）时返回 `400`。诗歌详情在教会之间共享，因此对于不具有 Server.Admin 的调用者：仅当没有其他教会的诗歌使用该诗歌详情时，才能更改已有链接（否则返回 `403`，`id` 未知或 `songDetailId` 与已存储的链接不匹配时同样返回 `403`）；对于 API 所识别的服务（例如 `CCLI`、`Spotify` 和 `YouTube`），`url` 由服务器根据 `service` 和 `serviceKey` 重新生成；而对于其他服务的链接，或 `serviceKey` 为空或包含空白字符的链接，仅当该诗歌详情未被其他教会使用时才会被接受（否则返回 `400`） |
| DELETE | `/:id` | JWT | Content.Edit | 删除诗歌详情链接。没有 Server.Admin 时，若链接不存在，或其诗歌详情被其他教会的诗歌使用，则返回 `403` |

## 编排

基础路径：`/content/arrangements`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取编排 |
| GET | `/song/:songId` | JWT | Content.Edit | 获取某诗歌的编排 |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | 获取某诗歌详情的编排 |
| GET | `/` | JWT | Content.Edit | 列出所有编排。添加 `?summary=1` 可省略歌词（诗歌页面的导出使用此参数，因为大型曲库的完整列表可能超过 6 MB 的响应上限） |
| POST | `/` | JWT | Content.Edit | 创建或更新编排（批量） |
| POST | `/freeShow/missing` | JWT | — | 查找教会中不存在的 FreeShow ID。请求体：`{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | 删除编排（同时删除调号；若不再有任何编排，则同时删除诗歌） |

## 编排调号

基础路径：`/content/arrangementKeys`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | 获取用于演示视图的编排调号及完整诗歌数据 |
| GET | `/:id` | JWT | — | 根据 ID 获取编排调号 |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | 获取某编排的调号 |
| GET | `/` | JWT | Content.Edit | 列出所有编排调号 |
| POST | `/` | JWT | Content.Edit | 创建或更新编排调号（批量） |
| DELETE | `/:id` | JWT | Content.Edit | 删除编排调号 |

## 设置

基础路径：`/content/settings`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | 获取当前用户的设置 |
| GET | `/` | JWT | Settings.Edit | 获取教会的所有设置 |
| GET | `/public/:churchId` | Public | — | 获取某教会的公开设置（以键值对形式返回） |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | 列出教会的讲道自动导入设置。每个 `autoImportSermons` 设置以 `{ id, churchId, keyName, playlistId }` 的形式返回，并附带其频道，即 `youtubeChannelId` 或 `vimeoChannelId`。若同时提供 `playlistId` 和 `channelId`，则只返回该播放列表和频道的导入设置（若不存在则返回空数组）；此时 `type` 指明 `channelId` 是否为 `youtube` 频道，否则将其视为 Vimeo 频道 |
| POST | `/my` | JWT | — | 保存用户级设置（支持 base64 图片上传） |
| POST | `/` | JWT | Settings.Edit | 保存教会级设置（支持 base64 图片上传）。包含 `blogFooterHtml` 设置的批次还需要 Content.Edit（否则返回 `401`） |
| DELETE | `/my/:id` | JWT | — | 删除用户设置 |

## 预览

基础路径：`/content/preview`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/data/:key` | Public | — | 按子域名键加载某教会的直播预览数据（标签页、链接、服务、讲道） |

## 图库（素材图片）

基础路径：`/content/stock`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/search` | Public | — | 搜索 Pexels 素材图片。请求体：`{ term: "church" }` |

## PraiseCharts

基础路径：`/content/praiseCharts`

与 PraiseCharts 集成，用于诗歌发现和乐谱下载。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/raw/:id` | JWT | — | 获取某诗歌的原始 PraiseCharts 数据。PraiseCharts 无匹配项时返回 `{}` |
| GET | `/hasAccount` | JWT | — | 检查用户是否已关联 PraiseCharts 账户 |
| GET | `/search?q=` | JWT | — | 搜索 PraiseCharts 目录 |
| GET | `/products/:id?keys=` | JWT | — | 获取某诗歌的产品（已身份验证时从资料库获取，否则从目录获取）。无匹配项时返回 `[]` |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | 从资料库获取原始编排数据 |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | 从 PraiseCharts 下载文件（PDF 或 ZIP）。返回 `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | 获取 PraiseCharts 的 OAuth 授权 URL |
| GET | `/access?verifier=&token=&secret=` | JWT | — | 用 OAuth verifier 换取访问令牌，并保存到用户设置 |
| GET | `/library` | JWT | — | 浏览用户的 PraiseCharts 资料库 |

## 支持

基础路径：`/content/support`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/createAudio` | Public | — | 使用 AWS Polly 将 SSML 转换为 MP3 音频。请求体：`{ ssml: "<speak>...</speak>" }` |

## 相关页面

- [网站构建器架构](../../architecture/website-builder.md) —— 页面、板块、元素、文章和重定向在各应用之间如何协同工作
- [活动报名](../../architecture/registrations.md) —— 报名接口背后的数据模型、定价、容量、付款、退款和候补流程
- [自带存储](../../architecture/byos-storage.md) —— `/content/storage` 背后的存储服务商，以及文件上传和下载流程
- [会员端点](./membership.md) —— 人员、教会、小组、角色、权限
- [出勤端点](./attendance.md) —— 礼拜和到访追踪
- [身份验证与权限](./authentication.md) —— 登录流程、JWT、权限模型
- [模块结构](../module-structure.md) —— 代码组织模式
