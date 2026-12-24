---
title: "奉献收据"
description: "在 B1 Admin 中为每位捐赠人生成年终奉献收据，然后以 CSV 文件下载或打印出来邮寄，并附上可免税的合计金额。"
---

# 奉献收据

<div class="article-intro">

每年年底，捐赠人都需要一份可免税奉献的摘要，用于留存记录。B1 Admin 让你可以一次性为所有捐赠人生成这些收据，为你节省大量手工操作的时间。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 核实你的[基金](funds.md)已正确标记为 **Tax Deductible**（可免税）——只有发给可免税基金的奉献才会出现在收据上
- 确保所有奉献都已[登记](recording-donations.md)，并且所有在线交易都已[从 Stripe 导入](stripe-import.md)
- 你需要具备 **View Donation Summaries**（查看奉献汇总）权限才能打开本页面，并需要 **View Donations**（查看奉献）权限才能加载当年的奉献数据；更改收据设置则需要 **Edit Settings**（编辑设置）权限

</div>

## 打开奉献收据 {#accessing-giving-statements}

1. 在 **B1 Admin** 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），并展开 **Donations**。
2. 点击 **Giving Statements**。随即打开 **Batch Giving Statements**（批次奉献收据）页面。

## 生成收据 {#generating-statements}

1. 在 **Select Year**（选择年份）面板中，从下拉菜单选择 **Year**（年份）。你可以选择当前年份或之前的五个年份。如果你的收据年度不是从一月开始（参见[收据年度起始月份](#statement-year-start-month)），每个选项会显示完整的期间，例如"July 2025 – June 2026"（2025 年 7 月至 2026 年 6 月）。
2. 页面只加载该收据年度（除非你更改了起始月份，否则为 1 月 1 日至 12 月 31 日）的奉献数据，因此即使教会有多年的奉献历史，页面也能快速打开。切换到其他年份时，摘要会刷新为该年份的奉献数据。年份下方的 **Summary**（摘要）面板会显示该年的统计信息，统计口径与收据所包含的奉献一致（仅发给不可免税基金的奉献不计入）：
   - **Total Donors**（奉献者总数）——奉献的人数
   - **Total Donations**（奉献总笔数）——单笔奉献记录的数量
   - **Total Amount**（总金额）——其奉献的合计金额

## 下载收据 {#downloading-statements}

**Download Options**（下载选项）面板提供两种将收据交给捐赠人的方式：

### 下载为 CSV 文件 {#download-as-csv-files}

在 **Individual CSV Files**（单独的 CSV 文件）下，点击 **Download ZIP**（下载 ZIP）（按钮上会显示文件数量），即可下载一个 ZIP 文件，其中包含每位捐赠人的单独 CSV 文件。如果你希望逐一通过电子邮件发送收据，或将其导入其他系统，此方式很有用。

ZIP 文件名为 `giving_statements_2026.zip`。其中每个文件的命名格式为 `LastName_FirstName_<person id>_2026_donations.csv`，每笔奉献中该捐赠人所捐的每个基金占一行，列包括 `amount`、`donationDate`、`fundName`、`method`、`methodDetails` 和 `memo`。内部备注不包含在内。匿名奉献没有捐赠人，因此不会包含在 ZIP 中。

### 打印全部收据 {#print-all-statements}

在 **Printable Statements**（可打印的收据）下，点击 **Print All**（全部打印）（按钮上会显示收据数量），即可在浏览器中打开所选年份每位捐赠人收据的可打印视图。加载期间会显示"Loading statements..."（正在加载收据……）；加载完成后，点击右上角的 **Print**（打印）（或使用浏览器的打印功能）将其发送到打印机，或点击 **Close**（关闭）返回。每份收据都从新的一页开始，便于折叠和邮寄；收据按捐赠人的姓氏、再按名字排序。打印对话框关闭后，页面会自动返回"奉献收据"页面。

如果你已在[网站 > 外观](../website/appearance.md)中上传了 **Light Background Logo**（浅色背景徽标），它会居中打印在每份收据的顶部、收据标题之上。这适用于 **Print All**、从人员记录中打印的单个捐赠人收据，以及成员在 B1.church 的**奉献**页面中自行打印的收据。

:::tip
请在一月初、记录仍然新鲜时就生成收据。在生成收据之前，请再次核实你的基金已正确标记为可免税——只有发给可免税基金的奉献才会被计入。
:::

:::info
奉献收据仅包含分配到已启用 **Tax Deductible** 设置的基金的奉献。如果某个基金未标记为可免税，其奉献将不会出现在收据上。你可以在[基金](funds.md)页面管理此设置。
:::

## 收据包含的内容 {#whats-on-a-statement}

每份收据——无论来自 **Print All**、某位捐赠人在其[人员记录](person-giving.md#the-giving-view)中的 **Statement**，还是成员在 B1.church 中自行打印的收据——都采用相同的版式：

1. 教会徽标（如已上传）以及标题 **2026 Annual Giving Statement**（2026 年度奉献收据）、期间行（"Period: Jan 1 - Dec 31, 2026"，若收据年度不是从一月开始，则显示具体日期）以及开具收据的日期和时间。
2. **Donor Information**（捐赠人信息）——捐赠人的姓名、地址、手机、电子邮件，以及在有的情况下显示 **Donor Number**（捐赠人编号），与 **Organization**（机构）信息并列；**Organization** 显示教会的名称和地址（或收据设置中的 **Organization Address**（机构地址）和 **Tax ID**（税号））。
3. 对于加拿大、澳大利亚和新西兰的格式，会显示官方收据信息块。
4. **Statement Summary**（收据摘要）——**Total Contributions**（奉献总额）数字，以及列出每个基金所获总额的 **Fund Breakdown**（基金明细）表。
5. **Contribution Details**（奉献明细）——每笔奉献的 **Date**（日期）、**Method**（方式）、**Fund**（基金）、**Memo**（备注，仅当至少有一笔奉献设有备注时显示）和 **Amount**（金额），最后是 **Total Contributions** 合计行。
6. **Pledge Progress**（认捐进度）——仅适用于有[活动](campaigns.md)认捐或向活动基金奉献的捐赠人：列出每个 **Campaign**（活动）、已认捐金额 **Pledged**、已奉献金额 **Given** 以及认捐 **Status**（状态）。
7. 一条**说明**，指出收据汇总的是当年收到的奉献；随后是税务免责声明，以及你设置的 **Giving Note**（奉献备注）（如已设置）。

仅发给不可免税基金的奉献会被完全排除在外。在可免税和不可免税基金之间拆分的一笔奉献，会以两行列出；在各国格式中，不可免税的部分会单独报告为"Gifts not eligible for a tax receipt"（不符合税务收据条件的奉献）。

## 收据设置 {#statement-settings}

点击奉献收据页面顶部的 **Statement format**（收据格式），或前往 **Settings**（设置）并点击 **Giving**（奉献）板块的编辑。收据相关字段位于 **Fees & statements**（费用与收据）下。完成后点击 **Save**。这些设置适用于 **Print All**、从人员记录中打印的单个捐赠人收据、单笔奉献收据，以及成员从 B1.church 打印的收据。

### 税号和机构地址 {#tax-id-and-organization-address}

在 **Standard**（标准）格式下，填写 **Tax ID**（税号，即你的 EIN 或其他税务编号）和 **Organization Address**（机构地址），即可将其印在每份收据和每张凭证上：

- **Organization Address** 会替换收据顶部 Organization 框中教会资料里的教会地址。如果留空，则继续使用教会资料中的地址。
- **Tax ID** 会以"Tax ID: ..."的形式印在地址下方。如果留空，则不会打印税号行。

对于加拿大、澳大利亚和新西兰的格式，同一方框会标注为你所在国家的注册号，两个值都会改为印在官方收据信息块中（见下文）。

### 税务免责声明 {#tax-disclaimer}

每份收据末尾都有一段标准说明，表明教会是注册非营利组织，除无形的宗教益处外，未因奉献而提供任何商品或服务。如果想使用自己的措辞，请在 **Tax Disclaimer**（税务免责声明）中输入。你的文字会替换收据和凭证上的标准说明。如需填入教会名称，请在所需位置输入 `{churchName}`。如果留空，则保留标准措辞。

免责声明以纯文本形式打印，并保留换行。在单笔奉献收据上，它遵循与标准说明相同的规则：只要奉献的任何部分发给了不可免税的基金，它就会被省略。

### 收据年度起始月份 {#statement-year-start-month}

如果你的税务年度或财政年度不是按日历年计算，请将 **Statement Year Starts In**（收据年度开始于）设置为其第一个月，例如对于 7 月至次年 6 月的年度，选择 **July**（七月）。默认为 **January**（一月），保持默认的教会将看不到任何变化。

选择其他月份后：

- 收据年度以其开始的年份命名。若从 7 月开始，"2025"涵盖 2025 年 7 月 1 日至 2026 年 6 月 30 日，并显示为"2025–2026"。
- 收据标题显示为"2025–2026 Annual Giving Statement"（2025–2026 年度奉献收据），期间行会显示具体日期，例如"Period: Jul 1, 2025 - Jun 30, 2026"。
- 本页面上的 **Year** 列表、**People**（人员）中某位人员奉献视图的年份按钮、**Member Giving History**（成员奉献历史）列表，以及成员在 B1.church 中的历史记录和收据，都使用这些收据年度。

单笔奉献收据不受影响，因为它们只涵盖一笔奉献。

## 收据上的捐赠人编号 {#donor-numbers-on-statements}

如果某人在其[人员记录](../people/adding-people.md)中设有 **Donor Number**（捐赠人编号），它会印在其姓名和地址下方，显示为"Donor Number: ..."，出现在其收据、**Print All** 以及单笔奉献收据上。成员在 B1.church 打印的收据上也会显示。没有捐赠人编号的人，打印效果与以前相同。

## 收据上的奉献备注 {#gift-memos-on-statements}

每份收据会列出每笔奉献的日期、方式、基金和金额。当收据上至少有一笔奉献设有 **Memo**（备注）时，基金栏之后会增加一个 **Memo** 列，让捐赠人看到每笔奉献的用途。没有备注的收据则保持四列版式。奉献的 **Notes**（备注）仅供内部使用，绝不会出现在收据上。ZIP 中的 CSV 文件会将 Memo 作为最后一列。

要在收据上注明用途，请在[登记奉献](recording-donations.md)时将其填入该笔奉献的 **Memo**；如果希望单独汇总，则可为其设置独立的[基金](funds.md)。

## 奉献对账单中的实物奉献 {#in-kind-gifts}

以实物形式[记录但未注明金额](recording-donations.md#in-kind-gifts)的奉献，会在 **Method** 列中与其物品一同列出（"In-Kind - Upright piano"），**Amount** 为空。它不计入 **Total Contributions**（奉献总额），而仅收到此类奉献的基金不会列入 **Fund Breakdown**（基金明细）。单笔奉献收据以及会员在 B1.church 中打印的对账单，处理方式相同。在 ZIP 文件内的 CSV 文件中，金额为 0，物品则位于 `methodDetails` 列。若实物奉献记录了金额，则会打印该金额并计入总额。

## 加拿大、澳大利亚和新西兰的收据格式 {#receipt-formats-for-canada-australia-and-new-zealand}

教会在美国以外地区，可以将收据切换为其所在国家的官方收据格式。打开[收据设置](#statement-settings)，将 **Statement Format**（收据格式）（默认为 **Standard**）设置为 **Canada - CRA official receipt**（加拿大 - CRA 官方收据）、**Australia**（澳大利亚）或 **New Zealand**（新西兰），然后填写该格式下出现的字段：你的注册号（**CRA Registration Number**（CRA 注册号）、**ABN**（澳大利亚商业编号）或 **NZ Charity Registration Number**（新西兰慈善注册号））、**Organization Address**（机构地址）、**Authorized Signatory Name**（授权签署人姓名），加拿大还需填写 **City of Issue**（签发城市）。点击 **Save**。

收据随后会采用税务机构要求的措辞（例如加拿大的"Official Receipt for Income Tax Purposes"（所得税用途官方收据），并附上 CRA 参考编号），收据编号格式为 `YEAR-DONORID`，可享受税务优惠的金额仅计入可免税基金的奉献，而发给不可免税基金的奉献则单独列为一行。当捐赠人从 B1.church 自行打印收据时，同样会看到该收据信息块。

## 成员在 B1.church 中看到的内容 {#what-members-see-in-b1church}

同一个 **Giving** 设置板块也控制成员在 B1.church 中自己的奉献页面所显示的内容：

- **Member Giving History**（成员奉献历史）用于选择成员可查看的年份。默认为 **All years**（所有年份）。选择 **Through 2025**（截至 2025 年）（或其他任何年份，若你的[收据年度](#statement-year-start-month)不是从一月开始，则显示为 **Through 2025–2026**（截至 2025–2026 年度））则会停在该年，因此在你允许之前，成员无法查看或打印更晚的年份。在你完成更正和退款处理期间，可以用此设置暂时隐藏当年的数据。选择 **Hidden**（隐藏）则会完全移除奉献历史、年度总额以及收据打印功能。成员仍可以进行奉献。
- **Giving Note**（奉献备注）是一段简短的信息，显示在成员的奉献页面和奉献历史上，并印在每份奉献收据的底部，包括你在此处打印的收据。可用于填写退款政策等内容。

这些设置只会改变成员所看到的内容。你仍可以在此页面打印任何年份的收据。

## 后续步骤 {#next-steps}

如果在生成收据之前需要检查奉献详情，请访问[奉献报表](donation-reports.md)页面，或查看各个[批次](batches.md)。若要打印或重新打印某位捐赠人的收据，请打开其记录并使用奉献视图中的 **Statement**——参见[人员记录中的奉献](person-giving.md)。所有收据设置也都列在[奉献设置参考](giving-settings.md#statement-fields)中。
