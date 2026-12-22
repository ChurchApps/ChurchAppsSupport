---
title: "B1.church 成员门户中的歌曲库"
sidebar_label: "歌曲库"
description: "在 B1.church 成员门户中浏览教会的歌曲库，按曲名或演唱者搜索，并打开任意调性查看歌词、和弦、乐谱和排练音轨。"
---

# 歌曲库

<div class="article-intro">

**Songs**（歌曲）页面会列出敬拜团队在 B1 Admin 中添加的每首歌曲，以及每首歌曲已编排的所有调性。按曲名或演唱者搜索，点击某个调性，即可打开与服事计划中相同的歌谱 -- 包括可转调的带和弦歌词、和弦谱 PDF、排练音频，以及在流媒体服务上收听该歌曲的链接。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 您必须[已登录](../getting-started/logging-in.md)。未登录时，页面会显示"Sign in to see the song library"（请登录以查看歌曲库）-- 该歌曲库向教会中所有已登录的人员开放，而不仅限于敬拜团队成员。
- 您的教会必须已在 B1 Admin 中为成员门户添加 **Songs** 标签页（**Mobile → Navigation**）。如果您在标签栏或 **More**（更多）页面上看不到它，请请教会开启此功能。
- 歌曲来自 B1 Admin 中的 **Serving › Songs**（服事 › 歌曲）。在敬拜团队添加歌曲之前，页面会显示"No songs yet. Songs added in B1 Admin under Serving › Songs appear here."（尚无歌曲。在 B1 Admin 的服事 › 歌曲中添加的歌曲会显示在这里。）

</div>

## 打开歌曲库 {#opening-the-library}

点击标签栏中的 **Songs**，或点击[更多页面](../getting-started/navigating.md#the-more-page)上的 **Songs**（它会打开 `/mobile/songs`）。每首歌曲都会列出其曲名，以及（若已知）演唱者。曲名下方是一排标签，每个调性对应一个标签，例如 **Key of G** 或 **Key of D**。当一首歌曲有多种编排时，标签还会注明编排名称（例如"Acoustic"），或显示敬拜领导为该调性提供的简短描述，以便您加以区分。

列表会一次显示整个歌曲库（最多 500 个调性），并依曲名、再依演唱者排序。

## 搜索 {#searching}

在页面顶部的 **Search songs**（搜索歌曲）中输入关键字。输入时，列表会缩小范围，只显示曲名或演唱者包含您所输入文字的歌曲（不论顺序），并在每个结果中高亮匹配的文字。清空搜索框即可再次显示全部内容。如果没有符合的结果，页面会显示"No songs match your search."（没有符合搜索条件的歌曲。）

## 打开歌曲 {#opening-a-song}

点击调性标签即可打开歌谱。这与您在计划的[崇拜程序](./service-order.md#viewing-song-lyrics-and-chords)中点击歌曲时打开的歌谱相同，因此您看到的内容取决于敬拜团队填写了哪些信息：

- 歌曲名称，下方为演唱者。
- **Sequence**（段落顺序）-- 编排各部分的顺序（例如"Intro, Verse 1, Chorus, Verse 2, Chorus, Bridge, Chorus"），若已设置。
- **Key Signature**（调号）-- 一排涵盖全部十二个调的标签，书写方式与音乐人通常的写法一致（C、Db、D、Eb、E、F、F#、G、Ab、A、Bb、B），并选中该编排本身的调。若歌曲为小调，则标签改为小调（Cm、C#m、Dm ... Bbm、Bm）。点击其他调即可即时转调歌词中的每个和弦；降号调会显示降号和弦名（Bb、Eb）而非升号，**C6/9** 等扩展和弦也会随之转调 -- 当您的乐器或嗓音需要与原定调性不同时非常有用。仅在歌曲有歌词且调性已知时显示。
- **Lyrics**（歌词）-- 歌词，其上方标有和弦。
- **Files**（文件）-- 敬拜领导为该编排上传的和弦谱 PDF、添加到该调性的链接（音频文件链接会直接在歌谱中播放），以及在歌曲连接到 PraiseCharts 时，该调性可用的 PraiseCharts 产品。点击其中一项即可打开或下载。
- **Audio Tracks**（音频音轨）-- 为该编排上传的排练录音，每个都有自己的播放器。
- 歌曲信息 -- 封面图片，以及（若已知）**Artist**（演唱者）、**Release Date**（发行日期）、**Album**（专辑）、**Language**（语言）、**BPM**（速度）、**Key Signature**（调号）、**Keys**（调性）、**Meter**（拍号）和 **Length**（时长，分:秒）。
- **Links**（链接）-- 指向 Spotify、Apple Music、YouTube、CCLI、Genius、Hymnary、MusicBrainz 和 PraiseCharts 等服务上该歌曲的标志。链接会在新标签页中打开。

点击 **Close**（关闭）即可返回列表。

:::tip
此歌曲库适合在两次礼拜之间练习。以您将演奏的调性打开歌曲，必要时进行转调，然后在跟随和弦的同时播放 **Audio Tracks** 中的排练音轨。
:::

:::info
成员可以在此查看和播放所有内容，但无法更改。歌词、调性、和弦谱和音频均由敬拜团队在 B1 Admin 中管理 -- 请参阅[歌曲（B1 Admin）](../../b1-admin/serving/songs.md)。
:::

## 相关文章

- [崇拜程序](./service-order.md)——从服事计划打开相同的歌谱
- [查看计划](./viewing-plans.md)——您的服事任务
- [歌曲（B1 Admin）](../../b1-admin/serving/songs.md)——敬拜团队如何建立歌曲库
