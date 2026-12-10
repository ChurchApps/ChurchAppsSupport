---
title: "下载与存储"
description: "查看 FreePlay 在电视上保存的内容，在设置中播放或删除下载的内容，并了解 FreePlay 在存储空间不足时如何自动释放空间。"
---

# 下载与存储

<div class="article-intro">

FreePlay 离线播放的所有内容都保存在电视的存储空间中。**设置**下的 **Downloads**（下载）屏幕会列出您保存的课程和文件夹，让您无需网络连接即可再次播放，也可以删除它们以释放空间。当设备存储空间不足时，FreePlay 还会自动清理旧的下载内容。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装 FreePlay 并启动它。请参阅[入门指南](./index.md)
- 先下载一些内容，例如来自某个提供商的课程。请参阅[浏览和下载内容](../content-providers/browsing-content.md)

</div>

## 打开下载屏幕

1. 在侧边栏底部打开 **Settings**（设置）。
2. 选择 **Downloads**（行上显示为 **Play or delete content saved on this device**，即“播放或删除保存在本设备上的内容”）。

**Downloads** 屏幕以网格形式显示卡片，每行三张。每张卡片都有封面图（如果没有图片则显示下载图标）、标题，以及可选的描述。已下载的 Lessons.church 课程会显示课程的封面和名称，其下方为班级名称。最新下载的内容排在最前面。

如果本电视上没有保存任何内容，屏幕会显示 **No downloads yet**（尚无下载内容）。

## 此处列出的内容

下载屏幕会列出您有意保存的内容：

- **提供商下载** - 您通过内容提供商的 **Download** 按钮下载的课程或文件夹
- **计划** - 在[计划模式](../plan-mode/index.md)中下载的当前服务计划

另外两类已保存的文件在其他地方管理，不会出现在此列表中：

- **定时内容** - 与[定时模式](../scheduled-mode/index.md)下的电视为其日历下载的文件。FreePlay 会随着日历的变化自动添加和移除这些文件
- **公告幻灯片** - 通过提供商的 **Provider Settings**（提供商设置）管理。请参阅[公告](../content-providers/announcements.md)

:::info
FreePlay 会在屏幕打开时检查每项下载内容。如果某项下载的任何文件在存储中缺失，该下载就会从列表中移除。请从提供商重新下载即可恢复。
:::

## 播放下载的内容

1. 用遥控器高亮某张卡片并按 **Select**。
2. 播放器会从存储中播放该内容，因此无需网络连接即可使用。
3. 按 **Back** 返回 **Downloads** 屏幕。

播放期间的遥控器操作请参阅[播放内容](../content-providers/playing-content.md)。

## 删除下载的内容

1. 高亮您想要删除的卡片。卡片右上角会出现一个垃圾桶图标，并带有 **Hold OK to delete**（按住 OK 删除）提示。
2. 在卡片上按住 **Select**（OK）。如果是触摸屏，您也可以直接点击垃圾桶图标。
3. FreePlay 会要求您确认。选择 **Delete** 即可删除该下载的文件，或选择 **Cancel** 保留。删除后，卡片会立即消失。

已删除的课程可以随时从其提供商重新下载。

## FreePlay 如何自动释放空间

当可用空间降至约 500 MB 以下时，FreePlay 会移除您最久未播放的下载内容，直到约 1 GB 可用空间为止。它会整节课地移除，绝不会只删除一节课的一部分，并且永远不会删除它当前正在下载的课程。

每当 FreePlay 开始新的下载时都会运行此检查，包括处于定时模式的电视获取其日历内容时。因此，与日历配对的电视可以清理旧的提供商下载内容，为已排定的内容腾出空间。

:::warning
当可用空间少于约 300 MB 且无法再移除其他内容时，定时模式下的电视将停止下载日历内容。在 FreePlay Admin 中，此类屏幕会显示 **N files missing**（缺少 N 个文件）。请删除您不再需要的下载内容，或改用存储空间更大的设备。请参阅[选择设备](./choosing-a-device.md)。
:::

## 查看可用空间

FreePlay 不会在电视上显示存储空间数据。您可以在设备自身的设置中查看，例如在 Fire TV 上，位于 **Settings > My Fire TV > About**（设置 > 我的 Fire TV > 关于）下。

对于与日历配对的电视，FreePlay Admin 也会显示存储空间。从 **Screens** 页面打开该屏幕，并在 **Device**（设备）板块中查看 **Storage**（存储），其显示为 **N GB free**（剩余 N GB）。请参阅[管理屏幕](../scheduled-mode/managing-screens.md)。

## 相关文章

- **[浏览和下载内容](../content-providers/browsing-content.md)** - 在周日之前下载课程
- **[选择设备](./choosing-a-device.md)** - 购买设备时为什么存储容量很重要
- **[电视端定时播放](../scheduled-mode/scheduled-playback.md)** - 已配对的电视如何下载未来一周的内容
