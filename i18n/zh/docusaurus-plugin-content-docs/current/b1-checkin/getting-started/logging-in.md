---
title: "登录 B1 Church Checkin"
sidebar_label: "登录"
description: "使用 ChurchApps 帐户登录 B1 Church Checkin 自助签到应用，如有需要输入两步验证码，选择教会，并了解签到平板上的自动登录。"
---

# 登录

<div class="article-intro">

在自助签到终端用于签到之前，您需要使用一个有权访问贵教会的 ChurchApps 账户登录。本页介绍首次登录流程、两步验证码、教会选择、自动登录行为以及隐私政策链接。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 在您的 iPad 或 Android 平板上安装 B1 Church Checkin（参见[入门指南](./index.md)）
- 准备好您的 ChurchApps 账户邮箱和密码
- 该账户需要在贵教会拥有 **Checkin** 权限（或 **Edit Attendance**）。管理员可以在 B1 Admin 中通过 **Settings > Roles**（设置 > 角色）添加该权限 -- 参见[签到终端账户](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## 首次登录

1. 打开 B1 Church Checkin 应用。启动画面结束后，您将看到带有 B1 Church Checkin 标志的 **Welcome Back**（欢迎回来）登录卡片。
2. 在 **Email**（电子邮件）输入框中输入您的**电子邮件地址**。
3. 在 **Password**（密码）输入框中输入您的**密码**。点击眼睛图标可显示或隐藏您输入的内容。
4. 点击 **Login**（登录）。

应用会验证您的凭据并让您登录。若某个字段为空或电子邮件格式不正确，该字段会显示例如 **Please enter your email address**（请输入您的电子邮件地址）之类的提示。若邮箱或密码不正确，则会出现 **Login failed.**（登录失败。）横幅，卡片也会晃动。

### 两步验证码

如果该账户开启了[两步登录](../../b1-admin/profile/managing-profile.md#two-factor-sign-in)，卡片会变为 **Enter the 6-digit code from your authenticator app, or one of your backup codes.**（请输入验证器应用中的 6 位数字验证码，或其中一个备用代码。）请在 **Code or backup code**（验证码或备用代码）输入框中输入验证码，然后再次点击 **Login**（登录）。验证码错误时会显示 **That code didn't work. Please try again.**（验证码无效，请重试。）；点击 **Back**（返回）即可回到电子邮件与密码输入框。

仅首次登录需要验证码，之后签到终端会保持登录状态。

:::info
这与您用于 B1 Admin 或其他任何 ChurchApps 产品的邮箱和密码相同。您无需为签到终端单独申请账户，不过许多教会会为签到终端建立专用账户，且该账户只拥有 **Checkin** 权限。
:::

### 隐私政策

在 **Login** 按钮下方的卡片上写着 **By logging in, I confirm that I have read the privacy policy**（登录即表示我确认已阅读隐私政策）。点击 **privacy policy**（隐私政策）即可在应用内打开 ChurchApps 隐私政策；点击返回箭头即可回到登录界面。应用的版本号会显示在卡片下方。

## 选择您的教会 {#selecting-your-church}

登录成功后，**Select a Church**（选择教会）界面会列出您的账户拥有 **Checkin** 或 **Edit Attendance** 权限的教会。仅拥有其他权限的教会将不会显示。每个教会会以其名称和标志（如果已在 B1 Admin 中设置）显示。

- 如果您的账户只关联了**一个教会**，您仍会看到选择界面。点击您的教会即可继续。
- 如果您的账户关联了**多个教会**，请点击您希望此签到终端服务的教会。若教会超过八个，列表上方会出现 **Search**（搜索）框，可按名称筛选。
- 如果**没有任何教会**符合条件，该界面会显示 **No check-in access**（无签到权限）-- *您的账户需要签到权限才能运行此终端。请请教会管理员将其添加到您的某个角色中。*点击 **Logout**（退出登录），待权限添加完成后再重新登录。

选择教会后，应用会加载该教会的标志与外观设置。若此平板尚未设置终端 PIN，则会显示 **Set Admin PIN** 界面，要求您创建 4 至 6 位数字的 PIN 码（参见[使用 PIN 码保护登记机](./admin-settings.md#protecting-the-kiosk-with-a-pin)）。随后，应用会打开[服务界面](../check-in/selecting-service.md)。此后所有界面的页眉都会显示您教会的标志；参见[终端显示、待机画面与语言](./kiosk-display.md)。

如果加载教会失败，会出现 **Couldn't load services.**（无法加载服务。）提示；请检查网络连接，然后再次点击该教会。

## 再次使用时自动登录

首次成功登录后，应用会在平板上保存安全的登录令牌和您选择的教会。它不会保存您的密码。之后每次启动时，启动画面会显示进度 -- **Checking for updates...**（正在检查更新...）、**Logging in...**（正在登录...）、**Loading church data...**（正在加载教会资料...），然后：

- 使用已保存的令牌自动为您登录。
- 恢复已保存的教会选择，并直接进入**服务界面**（若平板尚无 PIN 码，则先进入 **Set Admin PIN**）。
- 如果您之前已登录但从未选择教会，则返回**选择教会**界面。
- 如果已保存的登录信息已失效，或平板没有网络连接，则返回**登录界面**。网络恢复后，关闭并重新打开应用通常即可自动登录，无需重新输入。

注册为[受管站点](./admin-settings.md#registering-a-managed-station)的平板会使用其站点注册信息登录，而不是工作人员账户。若该站点已在 B1 Admin 中被撤销，应用会打开登录界面；如果它应继续作为站点运行，请使用工作人员账户登录并重新注册该平板。

:::tip
由于签到终端会自动登录，您只需在初始设置时输入一次凭据。之后只要开启平板电源，即可直接使用。
:::

## 使用您自己的 B1 服务器 {#using-your-own-b1-server}

除非您的教会[运行自有 B1 服务器](../../developer/deployment/docker.md)，否则请跳过本节。除非您进行更改，否则应用会连接到标准的 ChurchApps 服务器。

1. 在登录界面上，点击登录卡片下方的 **Server**。若平板电脑已登录，请打开[管理员设置](./admin-settings.md)并点击 **Server**。
2. 输入您的 **Server address**（服务器地址），例如 `https://church.example.org/api`。它必须是平板电脑信任证书的 `https://` 地址。您可以省略 `https://`；若您只输入网站地址，应用还会尝试在其末尾加上 `/api`。
3. 点击 **Connect**。应用会检查该地址上是否有 B1 服务器响应。
4. 若平板电脑已登录或仍设有 PIN，**Change servers?** 窗口会提示：*This station will sign out and clear its PIN and waiting lists.*（此站点将退出登录，并清除其 PIN 和等候名单。）点击 **Change server** 以继续。
5. 使用您自己服务器上的账户登录。

正在使用的地址会显示在登录界面的 **Server** 旁边。若要返回，请打开同一界面并点击 **Use the standard server**（使用标准服务器）。

| 消息 | 应采取的操作 |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | 地址无效或以 `http://` 开头。 |
| **Couldn't reach that address. Check the spelling and that the server is running.** | 无人响应。请检查地址、服务器以及平板电脑的 Wi-Fi。 |
| **That address answered, but it isn't a B1 server.** | 该地址有响应，但不是 B1 服务器。网站响应了，但并非 B1 API。请包含 API 的路径，通常为 `/api`。 |

:::info
- 使用自有服务器地址的平板电脑不会显示[访客报名二维码](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code)，因为应用不知道您会员网站的地址。志愿者仍可在签到亭上[添加访客](../check-in/adding-guests.md)。
- 如果您看不到 **Server**，请从应用商店更新 B1 Church Checkin。
:::

## 管理员设置

管理员设置隐藏在页眉标志之后：快速连续点击**教会标志七次**，若已设置终端 PIN，则请输入该 PIN。在这里，您可以选择站点模式（自助签到、协助签到或签出）、更改服务或打印机、运行站点诊断、更改 PIN 码、选择扫描器摄像头、从扫描器开始、将平板注册为受管站点、更改服务器，或退出登录。每个选项的说明请参见[管理员设置与终端 PIN](./admin-settings.md)。

:::warning
退出登录会清除已保存的登录信息、教会选择以及终端 PIN。若要再次使用签到终端，您需要重新输入邮箱和密码。请仅在需要切换账户或重新配置签到终端时退出登录。
:::

## 后续步骤

登录后，请[设置打印机](./printer-setup.md)、[设置终端 PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)，或直接前往[签到流程](../check-in/index.md)。

## 相关文章

- [管理员设置与终端 PIN](./admin-settings.md)
- [签到终端账户](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [故障排除与离线行为](./troubleshooting.md)
