---
title: "导入数据"
description: "使用 B1 Transfer 工具将现有人员、小组、考勤和奉献记录导入 B1 Admin，或随时导出数据备份。"
---

# 导入数据

<div class="article-intro">

B1 Transfer 工具可以轻松地将您现有的数据导入 B1，无论您是从电子表格开始全新建立，还是从其他教会管理平台迁移，抑或是导入奉献记录。它也可以随时用于导出或备份您的数据。

</div>

## 培训视频

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>开始之前</h4>

- 您需要有效的 B1 Admin 账户，并且有权访问 **Settings**。
- 开始之前，请先从您之前的系统中导出数据并准备好。
- 此工具适用于初始数据迁移。如果您已经使用 B1 一段时间，再次导入可能会产生重复记录。

</div>

## 访问 Transfer 工具

1. 登录 **B1 Admin**。
2. 打开 [Jump 菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Settings**，然后点击 **Settings**。
3. 点击设置左侧菜单顶部、教会名称下方的 **Import/Export** 链接。
4. 这将在新标签页中打开 **B1 Transfer** 工具，网址为 [transfer.b1.church](https://transfer.b1.church)。

转移工具会引导您完成四个步骤：Source（来源）、Preview（预览）、Destination（目标）和 Transfer（转移）。

---

## 第 1 步：选择来源

选择您的数据来源，或点击 **Detect format from file**（从文件检测格式），让工具为您推荐一个。

- **B1 Database** ——直接从 B1 教会读取。选择 **Hosted B1** 或 **My own server**（我自己的服务器），登录后点击 **Load this church's data**。参见[在 Hosted B1 与您自己的服务器之间切换](#moving-servers)。
- **B1 Backup** —— 由 B1 备份导出生成的 `.sqlite` 文件。加载到 **B1 Database** 后，除定期奉献外，会恢复备份中的内容（参见[备份包含的内容](./exporting-data.md#b1-backup-contents)）。若文件已损坏或并非 B1 备份，工具会予以说明，且不会导入任何内容。若想先试用该工具，请使用链接下载示例教会。
- **Custom CSV / Excel** —— 任何包含人员数据的 CSV 或 Excel 文件。上传后，在导入继续之前，您需要将列映射到 B1 字段。
- **B1 Import Zip** —— B1 旧格式的 CSV 文件 zip 压缩包。用于恢复在 2026 年 12 月 23 日备份改为单一 `.sqlite` 文件之前制作的导出文件。这些 zip 文件不包含备注、筹款活动、认捐或定期奉献。
- **Breeze** ——人员、标签（作为小组）、奉献和备注。
- **Planning Center** ——人员、住户和捐款。
- **Tithe.ly** ——人员、交易和小组。
- **CCB / Pushpay**、**Elvanto**、**FellowshipOne**、**Realm**、**Servant Keeper**、**ACS**、**ShelbyNext**、**Subsplash** 和 **TouchPoint** ——人员和奉献。

您可以将文件拖放到上传区域，也可以点击后浏览选择。对于其他平台，请**同时**选择人员和奉献文件；无需先压缩。如果无法读取某个文件，工具会显示错误，而不是重新开始。

---

## 第 1b 步：映射字段（仅限 Custom CSV / Excel）

如果您选择了 **Custom CSV / Excel**，上传文件后，工具会先显示字段映射界面，然后才进入预览。

文件中的每一列都会与一个示例值一同列出。对于每一列，请使用下拉菜单选择对应的 B1 字段。工具会自动识别常见的列名，例如 "First Name"（名字）、"Email"（电子邮件）或 "Zip Code"（邮政编码），但您应当检查每一行，并更正工具遗漏的任何内容。

可用的 B1 字段包括：

- First Name（名字）、Last Name（姓氏）、Middle Name（中间名）、Nickname（昵称）、Display Name（显示名称）、Title/Prefix（头衔/称谓）、Suffix（后缀）
- Email（电子邮件）、Home Phone（家庭电话）、Mobile Phone（手机）、Work Phone（工作电话）
- Address Line 1（地址第 1 行）、Address Line 2（地址第 2 行）、City（城市）、State（州/省）、Zip Code（邮政编码）
- Birth Date（出生日期）、Anniversary（纪念日）、Gender（性别）、Marital Status（婚姻状况）、Membership Status（会员状态）
- 家庭角色（Head、Spouse、Child），年级
- 姓名牌备注 —— 打印在姓名牌上的过敏信息及其他简短备注，最多 20 个字符。较长的备注会被截断，预览会发出警告并显示将保留的内容
- 家庭/家族名称 —— 此栏位值相同的人员会被归入同一个家庭。如果希望家人归在一起，请对应此栏位；仅姓氏相同并不足够，未填写此值的人员则各自单独成为一个家庭。
- Group Name（小组名称）：按名称将人员分配到小组
- **Custom Field (match by name)**（自定义字段（按名称匹配））：将该列保存到您教会的某个[自定义人员字段](../settings/custom-fields.md)中。会出现一个 **B1 field name**（B1 字段名称）输入框，并自动填入列标题。请将其更改为 B1 中完全一致的字段名称（大小写不影响匹配）。
- **Form Answer (custom field)**（表单回答（自定义字段））：将该列的值保存为附加到人员记录上的自定义字段。如果您使用此选项，系统会要求您为该表单命名。

日期可以使用常见格式，例如 `9/17/1994`，并会自动转换。对于自定义字段，是/否字段接受 Yes、No、Y、N、True、False、1 和 0 等值；多选字段则接受选项文本或其值。

:::info
在导入之前，请先在 B1 Admin 中（于[自定义配置包](../settings/customizations.md)内）创建您的自定义人员字段。导入完成后，**Custom Fields** 步骤会列出所有与 B1 字段不匹配的列名，并统计不符合字段类型的值的数量。这些值将被跳过，其余导入内容仍会正常完成。
:::

您不想导入的列可以设置为 **(Skip)**（跳过）。在继续之前，必须至少映射一个姓名字段（First Name 或 Last Name）。

点击 **Confirm Mapping & Import**（确认映射并导入）以进入预览。

---

## 第 2 步：预览数据

上传后，工具会显示将要导入的所有内容的预览。使用各个标签页来查看每种数据类型：

- **People**（人员）：按家庭分组列出，如有包含照片则一并显示。
- **Groups**（小组）：按校区、礼拜、时间和类别组织。
- **Attendance**（考勤）：礼拜日期、小组和到访次数。
- **Donations**（奉献）：奉献批次、基金、捐赠者和金额。
- **Forms**（表单）：表单名称和内容类型。

在标签页上方，工具会统计已读取的 **People**、**Households**、**Groups**、**Gifts**、**Attendance** 和 **Forms** 数量，并运行一组检查。绿色框表示没有任何内容阻碍转移；黄色框列出需要注意的检查项（例如，捐赠者不在文件中的奉献），以及可能彼此重复的人员数量。有问题的奉献（例如缺少金额，或基金金额之和与奉献总额不符）会按其金额、日期、捐赠者、批次和基金予以列出，方便您查找。若奉献来自 **B1 Database**，请在 B1 Admin 中更正后，从第一步重新开始。它还会指出包含 B1 不会保存的数据的栏位，因此请保留原始文件。若文件中包含奉献记录，**Giving summary** 会按货币显示总额，方便您与旧系统进行比较。

若要在不编辑文件的情况下修复问题，请打开**Review and repair records**。此处的更改仅影响本次转移：

- **Find a person** 可按姓名、电子邮件或 ID 搜索。点击**Possible duplicates**，即可仅列出与文件中其他人员相似的人员。
- 编辑人员的**First name**、**Last name**、**Email**或**Household key**（具有相同家庭键的人员会归入同一家庭），或点击**Exclude**将其排除在外。排除某人员时，其奉献、考勤、小组成员身份和表单提交记录也会一并排除。
- **Clean email and phone spacing** 会去除多余空格，并将电子邮件地址转为小写。
- 如果文件中包含堂区，请选择一个**Campus**，然后点击**Keep only this campus's people and related records**，以仅转移一个堂区的数据。匿名奉献将被排除；基金等共享设置则保留。
- 对于捐赠者不在文件中的奉献，请在**Assign all gifts for missing donor**下选择一名人员，将这些奉献归属于其名下。
- **Reset review edits** 可撤销以上所有操作。

对于规模很大的教会，每个标签页只列出记录的开头部分。所有记录仍会包含在转移中。

要确认数据在转移过程中不会丢失，请点击 **Test B1 backup**。工具会在浏览器中生成一个 B1 备份文件，将其读回，并报告数量或奉献总额的任何差异。点击 **Download test backup** 即可保留该文件。

请仔细检查这些内容后再继续。如果某些地方看起来有误，请点击 **Start Over**（重新开始），并修正您的源文件。

---

## 第 3 步：选择目标

在 **Data to include**（包含的数据）下，取消勾选不希望转移的内容：**People & Households**（人员与住户）、**Groups & Members**（小组与成员）、**Attendance**（考勤）、**Donations**（奉献）或 **Forms & Submissions**（表单与提交内容）。然后在 **Send it to**（发送至）下，选择数据的目标位置：

- **B1 Database** ——直接导入 B1 教会，可用于 Hosted B1 或您自己的服务器。登录后，工具会检查您当前的 B1 记录，并显示 **Review changes to**（审查对以下对象的更改）加上您教会的名称（参见[与现有人员的匹配审查](#reviewing-matches)），然后显示即将添加的记录的最终数量。点击 **Start Transfer**（开始转移）以确认。
- **B1 Backup** —— 将您的数据（包括照片）下载为一个可日后恢复的 `.sqlite` 文件。该文件未加密，请妥善保管。请参阅[导出数据](./exporting-data.md#full-data-export-from-settings)。
- **Breeze Export Zip**：将您的数据转换为 Breeze 格式。
- **Planning Center Zip**：将您的数据转换为 Planning Center 格式。
- **Tithe.ly 汇出**和 **CCB / Pushpay 汇出** —— 将您的数据转换为这些系统所使用的格式。

在 Breeze、Tithe.ly 和 CCB / Pushpay 文件中，分配到多个基金的奉献会按每个基金各写一行，每行注明该基金的金额。

### 与现有人员的匹配审查 {#reviewing-matches}

汇入 **B1 Database** 时，工具会将每位汇入人员与 B1 中已有的人员进行比较，并在**Review possible duplicates**下列出可能的匹配项。每项会并排显示汇入人员和现有人员（姓名、电子邮件、电话、地址、生日和家庭），以及匹配依据。生日不一致时会以橙色标示。对于每位汇入人员，请选择：

- **Keep both**（默认）-- 将汇入人员作为新人员添加。
- **Link existing** —— 使用 B1 中现有的人员和住户，而不是新建。其奉献、考勤和其他记录将关联到该人员；文件中新增的亲属和接送联络人会加入该人员所在的住户。若已关联的亲属分属 B1 中不同的住户，请选择使用哪一个。
- **Merge blank fields** -- 与 **Link existing** 相同，同时在 B1 中没有电话、电子邮件或生日的情况下，为现有人员补充这些信息。B1 中已有的内容不会被覆盖，自定义字段的值也不会更改。
- **Skip and exclude related records** -- 不汇入该人员，同时排除其奉献和其他记录。

**Link all unique name and contact matches** 会关联每位与唯一一位 B1 人员的姓名和联系方式完全匹配的人员。**Reset all** 会将所有人员恢复为 **Keep both**。列表下方的一行文字会汇总将要关联、更新、跳过的人员数量，以及被排除的奉献数量。如果有人员将被合并，请先勾选 **Apply the reviewed profile updates. Back up B1 first.**，然后才能使用 **Start Transfer**。

:::warning
将教会复制到其自身会使所有内容重复。当数据来自某个 B1 教会时，工具会要求您选择其他服务器或教会作为目标。
:::

---

## 第 4 步 - 转移 {#step-4---run}

工具会处理转移，并显示每个步骤的进度：

- 校区、礼拜和时间
- 人员
- 照片，以及小组、接送和表单的图片
- 备注
- 小组和小组成员
- 奉献、筹款活动与认捐
- 考勤
- 表单、问题、回答和表单提交记录
- 自定义字段（当您映射了任何自定义字段列时）
- 完成文件或压缩（当目标为文件时）

当目标为 **B1 Database** 时，进度卡片标题为 **Import Progress**（导入进度），完成时显示 **Import Complete!**（导入完成！）或 **Import Completed with Errors**（导入已完成，但有错误）。对于文件目标，相同的提示会改为显示 **Export**（导出）。

:::info
恢复 **B1 Backup** 或 **B1 Import Zip** 时，如果记录指向文件中已不存在的内容，这些记录会被跳过，而不会中止导入。例如：文件中不存在的人员或小组的小组成员关系、已删除的小组或人员的考勤记录，以及小组与已删除礼拜时间之间的关联。从未关联到某个礼拜时间的考勤记录仍会被恢复。同样，在导出时，如果某张照片无法下载或读取，则会将其排除在外，以便**照片**步骤能够继续进行。
:::

汇入 **B1 Database** 完成后，**Verify the transfer** 会将 B1 中现在的内容与汇入前的内容以及您选择的内容进行比较。点击 **Check database counts**，可查看每类记录的预期数量和当前数量，以及按货币、年份、捐赠者、基金、批次和状态划分的奉献总额。若结果为绿色，表示数量、关系和奉献总额一致；否则，请在进行其他更改之前先检查差异。**Download count report** 会将比较结果保存为 JSON 文件；该文件包含记录 ID 和奉献总额，请妥善保管。

**Recent activity on this browser** 最多列出 20 条近期转移记录（格式、时间和结果）。它仅作为记录，无法恢复或撤销运行。

若某个步骤失败，汇入会在该处停止。对于汇入，讯息会告知您部分记录可能已被储存，以及需要检查哪一个批次。请在 B1 Admin 的**设置 > 批次**中检查该批次，如有需要请先将其撤销，然后再重新执行汇入。否则您可能会重复汇入人员或奉献记录。对于失败前 B1 已确认的记录，屏幕上也会提供 **Undo Import**（撤销导入）选项。

:::warning
转移进行期间请勿关闭浏览器。请等待所有步骤都显示为已完成。
:::

---

## 在 Hosted B1 与您自己的服务器之间切换 {#moving-servers}

您可以将教会从 Hosted B1 迁移到您自己运行的服务器，也可以反向迁移：

1. 在 **Choose a data source** 下，点击 **B1 Database**，并选择教会目前所在的位置：**Hosted B1** 或 **My own server**。
2. 若使用您自己的服务器，请输入其 **API address**（通常为您的 B1 网站地址加上 `/api`），然后点击 **Connect**。服务器必须使用 HTTPS。
3. 使用您在该服务器上的账户登录，然后点击 **Load this church's data**。
4. 查看预览，然后点击 **Continue to Destination**。
5. 再次点击 **B1 Database**，选择另一台服务器并在该处登录。该教会必须已存在于该服务器上。
6. 检查审查内容，然后点击 **Start Transfer**。在完成之前请保持该标签页打开。

人员照片以及小组、接送联系人和表单的图片会被复制到新服务器。登录账户、角色、付款设置、已保存的银行卡、网站页面、消息和计划不会被迁移；有定期奉献的捐赠人需要重新设置。

如果您从自己的服务器打开该工具，选项将显示为 **This server**、**Hosted B1** 和 **Another server**。

---

## 准备其他平台的文件 {#preparing-files-from-other-platforms}

将每类数据分别导出为 CSV 或 Excel，然后在第 1 步中一次性选择所有文件。列的顺序可以任意，但须保留标题行和 ID 列。若要导入照片，请添加一个以每位人员的 ID 命名的图片 zip 文件。

| 平台 | 需要导出的内容 |
|---|---|
| Breeze | 来自 **Settings** 中导出页面的 **People**、**Tags**、**Contributions** 和 **Notes**。请保留 Breeze 的文件名，因为标签是通过文件名识别的。 |
| Planning Center | 以 CSV 格式导出人员列表（或全部人员），须包含 **Person ID** 和 **Household** 列。以 CSV 格式导出捐款，须包含捐赠人的 **Person ID**。 |
| Tithe.ly | 人员，以及包含 name、email、date、amount 和 fund 列的交易记录。 |
| CCB / Pushpay | 个人以及 **Transaction Detail** 报表，每份均须包含个人和家庭 ID。从 Pushpay Giving 中导出 **Transactions**，并包含付款人姓名和电子邮件。 |
| Elvanto | 包含 **Member ID** 和家庭列的人员报表，以及 **Reports > Financial** 下的 **Transactions** 报表。捐赠者通过姓名匹配。 |
| FellowshipOne | 人员使用 **P9400** 报表，奉献使用 **G1050** 报表。 |
| Realm | 以 **Individual List (.csv)** 形式导出的自定义查询（包含 **Individual Id** 和 **Family Id**），以及 **Detailed Giving** 报表。 |
| Servant Keeper | 将人员和奉献导出为 Excel，每份均包含 **Individual ID**，人员还须包含 **Family ID**。奉献须保留 **Account Name**、**Pay Type** 和 **Batch Date**。 |
| ACS | 人员使用 **Advanced Export**（须包含 **Individual ID** 和 **Family ID**），以及 **Gift Detail Listing** 报表。 |
| ShelbyNext | 使用 **Full** 字段选项的 **Export People to CSV**，以及包含 **User Id** 的奉献导出。 |
| Subsplash | 来自 **Giving** 的 **Transactions**。捐赠者将从此文件中添加。 |
| TouchPoint | 人员的标准 Excel 导出（包含 **PeopleId** 和 **FamilyId**），以及捐赠人详情或奉献记录。 |
| ChurchTrac、Rock RMS、Shelby v5、Church Windows、PowerChurch 及其他 | 人员电子表格，使用 **Custom CSV / Excel**。ChurchTrac 不包含列名，因此请先添加标题行。 |

奉献会按 ID 与人员匹配；若没有 ID，则按姓名和电子邮件匹配。文件中不存在的已命名捐赠人会被添加。失败、作废和已退款的付款会被略过。预览会列出所有被略过的项目。

:::warning
这些平台允许您选择要导出的列，并且可能随时更改。转移前，请将预览中的人员数量和 **Giving summary** 与旧系统进行比较。
:::

---

## 导入之后

转移完成后，请花几分钟时间核对您的数据：

1. 浏览 [People](../people/adding-people.md) 页面，抽查几份个人资料。
2. 确认姓名、电子邮件、电话号码和地址已正确导入。
3. 检查家庭关系是否完整。若来源数据中包含家庭角色信息，则会保留每位人员的家庭角色（Head（户主）、Spouse（配偶）、Child（子女）或 Other（其他））。来源包括：B1 Backup 备份文件、B1 Import Zip 中的 **householdRole** 列、Breeze 或 Tithe.ly 中的 **Family Role**、CCB / Pushpay 中的 **Family Position**，以及自定义 CSV / Excel 文件中您映射为 **Household Role** 的那一列。"Head of Household"（户主）、"Primary"（主要）、"Wife"（妻子）或 "Son"（儿子）等角色会被转换为对应的 B1 角色。文件中没有角色的人员会被设置为 **Other**，但导出文件中标记为子女的人仍会保持为子女；您可以在人员的住户信息中，于 [People](../people/adding-people.md#managing-households) 页面更改其角色。
4. 检查导入的小组和奉献记录。

如果您发现问题，可以在 People 页面中编辑单个个人资料。您也可以再次运行转移工具，将[导出您的数据](exporting-data.md)作为备份。

如果导入本身出了问题——例如文件错误、列映射错误，或有人员被重复导入——您可以在 30 天内撤销整次导入。每次导入到 **B1 Database** 都会在 B1 Admin 的 **Settings > Batches** 下记录为一个名为 *Import from `<source>` `<date>`* 的批次；点击其上的 **Undo**（撤销），即可移除该次导入创建的所有内容，然后修正文件并重新导入。导入之后有人编辑过的记录会保留。参见[批次](../settings/batches.md)。

在汇入结果仍显示在屏幕上时，B1 Transfer 还提供**Undo Import**（撤销汇入）按钮，可删除汇入时建立的记录，包括之后您编辑过的记录。如果汇入将字段合并到了现有人员中，该按钮会显示**Undo changes**（撤销更改）；只有在这些字段此后未被任何人更改的情况下，才会恢复为旧值。请勿同时在 **Settings > Batches** 下撤销同一次汇入的批次。若 B1 无法确认其中部分记录已被删除，该工具会告知数量。再次点击**撤销汇入**即可仅重试那些记录。
