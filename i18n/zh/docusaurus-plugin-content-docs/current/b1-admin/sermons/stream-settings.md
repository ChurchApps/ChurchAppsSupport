---
title: "直播设置"
description: "选择在 B1 Admin 中显示在直播旁边的内容标签页：内置的聊天和祷告标签页，以及外部网址标签页，并可设置图标、排序和删除。"
---

# 直播设置

<div class="article-intro">

直播设置页面用于控制教会直播页面中视频旁边出现的**内容标签页**（**Content Tabs**）。你可以用它开启内置的**聊天**（**Chat**）和**祷告**（**Prayer**）标签页，也可以添加**外部网址**（**External URL**）标签页，将观众引导至周报、讲道笔记、奉献页面或其他任何链接。标签页会按你在此处设置的顺序显示给观众。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要在角色的 **Content**（内容）部分拥有 **Edit Services**（编辑礼拜）权限。如果你没有访问权限，请参阅[角色与权限](../settings/roles-permissions.md)。
- 准备好你想在直播旁边显示的任何链接的网址。

</div>

## 打开直播设置 {#opening-stream-settings}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Sermons**（讲道），然后点击 **Settings**（设置）。你也可以直接前往 **/sermons/settings**。
2. 页面标题为 **Stream Settings**（直播设置）（"选择直播旁边显示的标签页"），其中包含一个框 **Content Tabs**（内容标签页），按观众看到的顺序列出你的标签页。每一行显示标签页的图标和 **Tab Text**（标签文字）；外部网址标签页的名称是一个链接，点击后会在新的浏览器标签页中打开其网址，方便你进行检查。
3. 将鼠标悬停在某一行上，即可显示其 **Move up**（上移）、**Move down**（下移）和 **Edit**（编辑）按钮。

如果你还没有添加任何标签页，列表将为空，直播页面只会显示视频和礼拜时间。

## 标签页类型 {#tab-types}

每个标签页都有一个 **Link Type**（链接类型）：

- **External URL**（外部网址）——打开你输入的网址。对话框会注明"External URL will open in a new tab"（外部网址将在新标签页中打开），因此观众在查看链接时仍可保持直播画面开启。这是新标签页的默认类型。
- **Chat**（聊天）——内置的实时聊天。聊天会根据[直播时间](./live-streaming.md#configuring-chat-and-video-settings)中该礼拜的 **Enable Chat - Minutes Before**（提前启用聊天 - 礼拜前分钟数）和 **Enable Chat - Minutes After**（提前启用聊天 - 礼拜后分钟数）设置，在每场礼拜前后开启和关闭。拥有 **Host Chat**（主持人聊天）权限的主持人还会获得一个私密的 **Host Chat** 标签页；参见[添加直播主持人](./live-streaming.md#adding-streaming-hosts)。
- **Prayer**（祷告）——内置的祷告请求功能。

聊天和祷告标签页不需要网址；为其输入的任何网址都会在保存时被清除。

## 添加标签页 {#adding-a-tab}

1. 在 **Content Tabs** 框中，点击 **Add**（添加）。随即打开 **Create New Tab**（创建新标签页）对话框（"配置直播侧边栏标签页设置"）。
2. 在 **Tab Display**（标签页显示）下，于 **Tab Text**（标签文字）中输入观众将看到的名称（例如"周报"或"聊天"）。点击 **Icon**（图标）框以打开图标选择器并选择一个图标；新标签页默认使用链接图标。
3. 在 **Link Configuration**（链接配置）下，选择 **Link Type**（链接类型）：**External URL**（外部网址）、**Chat**（聊天）或 **Prayer**（祷告）。
4. 对于 **External URL** 标签页，在出现的 **External URL**（外部网址）框中输入完整网址（例如 `https://example.com`）。
5. 点击 **Save Tab**（保存标签页）。标签页保存期间按钮会显示 **Saving...**（保存中...），随后对话框关闭，新标签页会出现在列表末尾。

如果 **Tab Text** 留空，对话框会显示"Please enter valid text"（请输入有效文字）；外部网址标签页若没有网址，则会显示"Enter a valid URL"（请输入有效的网址）。点击 **Cancel**（取消）或右上角的关闭按钮，即可离开而不保存。

:::tip
为每个标签页设置简短清晰的名称。在窄屏幕上，直播侧边栏的空间有限，因此一到两个字（例如"笔记"、"奉献"、"聊天"）效果最好。
:::

## 编辑标签页 {#editing-a-tab}

1. 将鼠标悬停在该标签页上，然后点击 **Edit**（编辑，铅笔图标）。随即打开 **Edit Tab**（编辑标签页）对话框，并显示该标签页当前的设置。
2. 按需更改 **Tab Text**、**Icon**、**Link Type** 或 **External URL**。
3. 点击 **Save Tab**。

## 重新排序标签页 {#reordering-tabs}

标签页会按列表中的顺序显示给观众。将鼠标悬停在某个标签页上，然后点击 **Move up**（上移）或 **Move down**（下移）即可更改其位置。新的顺序会立即保存，没有单独的保存按钮。第一个标签页没有 **Move up** 箭头，最后一个标签页没有 **Move down** 箭头。

## 删除标签页 {#deleting-a-tab}

1. 将鼠标悬停在该标签页上，然后点击 **Edit**。
2. 点击对话框左下角的 **Delete**（删除）。**Delete Tab**（删除标签页）窗口会询问"Are you sure you want to delete this tab? This action cannot be undone."（你确定要删除此标签页吗？此操作无法撤销。）
3. 点击 **Delete** 确认（操作进行中，按钮会显示 **Deleting...**（删除中...）），或点击 **Cancel** 保留该标签页。

:::info
删除聊天或祷告标签页，只会将其从侧边栏中移除；不会删除聊天记录，也不会更改任何礼拜的聊天设置。你随时都可以重新添加该标签页。
:::

## 检查结果 {#checking-the-result}

打开 **Live Stream Times**（直播时间），然后点击 **View Your Stream**（查看你的直播），即可在新的浏览器标签页中打开你的公开直播页面（`https://yourchurch.b1.church/stream`）。你的标签页会按你设置的顺序显示在播放器旁边。会员应用的 **Stream** 画面也会在播放器下方列出相同的标签页。关于观众所见的内容，请参阅[在线直播（会员）](../../b1-church/content/live-streaming.md)。

## 相关文章 {#related-articles}

- [在线直播](./live-streaming.md)——安排礼拜，并设置聊天和提前开始的时间
- [管理讲道](./managing-sermons.md)——添加你的礼拜所播放的讲道和永久直播网址
- [外观](../website/appearance.md)——你的直播页面所使用的颜色和徽标
- [角色与权限](../settings/roles-permissions.md)——授予 **Edit Services** 和 **Host Chat** 权限
