---
title: "Mga Report"
description: "Hanapin at patakbuhin ang mga built-in na report sa B1 Admin para sa mga kaarawan, attendance trend, kabuuan ng donasyon, at audit log, depende sa seksyong kinaroroonan mo."
---

# Mga Report

<div class="article-intro">

Maraming paraan ang B1 Admin para kumuha ng datos tungkol sa iyong kongregasyon, attendance, at giving. Naka-built-in ang pag-uulat sa mga kaugnay na seksyon ng app sa halip na sa iisang Reports page.

</div>

## Training Video {#training-video}

<YouTube id="vn5SonVe94Q" title="Pagpapatakbo ng mga Report sa B1" next="Pagkonekta ng mga Integration sa B1" nextUrl="/docs/b1-admin/integrations" />

## Saan Makikita ang mga Report {#where-to-find-reports}

### People {#people}
- **[Mga Listahan ng Kaarawan at Anibersaryo](./birthday-report.md)** -- I-filter ayon sa Birth Month o Anniversary Month sa **People → Advanced Search** para makakuha ng listahan ng mga paparating na kaarawan o anibersaryo, o patakbuhin ang mga report na **Birthdays by Month** at **Anniversaries by Month** ayon sa address (tingnan sa ibaba).

### Attendance {#attendance}
- **[Mga Ulat ng Attendance](./attendance-reports.md)** -- Makikita sa seksyong **Attendance** ang attendance trend at datos ng attendance ng grupo.
- **[Engagement Report](./engagement-report.md)** -- Ihambing ang isang panahon sa nauna rito: mga unang beses na bisitang bumalik, mga taong huminto sa pagdalo, at partisipasyon ng grupo at volunteer. Makikita ito sa tab na **Engagement** sa ilalim ng **Attendance > All years**.

### Donations {#donations}
- **[Donation Summary](./donation-summary.md)** -- Makikita sa seksyong **Donations** ang kabuuan ng giving at breakdown ayon sa fund.

### Settings {#settings}
- **[Audit Log](./audit-log.md)** -- Subaybayan ang lahat ng pagbabago at aksyon sa iyong church management system (makikita sa ilalim ng **Settings → Audit Log**).

## Pagpapatakbo ng Report ayon sa Address {#running-a-report-by-address}

Nagbubukas ang mga built-in na report ng B1 sa **admin.b1.church/reports/`<pangalan>`**. Wala silang entry sa mga menu, kaya i-bookmark ang mga ginagamit mo. Ipinapakita ng bawat report page ang pamagat at paglalarawan ng report, isang panel na **Filter Report** sa kanan na may mga dropdown at petsa ng report, at button na **Run Report**; lumalabas ang mga resulta sa kaliwa bilang table o chart, kasama ang print at **Download Options** kung inaalok ng report. Hindi lumalabas ang report para sa mga taong walang permission na kailangan nito.

| Address | Report | Mga filter | Kailangan |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month** -- lahat ng may kaarawan sa napiling buwan | **Month**, **Group** | View People |
| `/reports/anniversaries` | **Anniversaries by Month** -- lahat ng may anibersaryo sa napiling buwan | **Month**, **Group** | View People |
| `/reports/attendanceTrend` | [Attendance Trend](./attendance-reports.md#attendance-trend) -- mga pagbisita kada linggo | Campus, Service, Service Time, Group, mga petsa | View Attendance |
| `/reports/headcountTrend` | **Headcount Trend** -- ang mga kabuuang [headcount](../attendance/headcount-entry.md) na inilagay nang manu-mano kada linggo, bilang line chart at table | Campus, Service, Service Time, Group | View Attendance |
| `/reports/groupAttendance` | [Group Attendance](./attendance-reports.md#group-attendance) -- sino ang dumalo sa bawat session ng grupo | Campus, Service, mga petsa | View Attendance |
| `/reports/dailyGroupAttendance` | [Group attendance by day](./attendance-reports.md#daily-group-attendance) -- bilang ng isang grupo kada araw | Campus, Service, Service Time, Group | View Attendance |
| `/reports/donationSummary` | [Donation Summary](./donation-summary.md) -- kabuuang giving ayon sa fund | Fund, mga petsa | View Donation Summaries |
| `/reports/lapsedGivers` | [Lapsed Givers](../donations/donation-reports.md#lapsed-givers) -- mga nagbigay sa isang panahon pero hindi na mula noon | Mga petsa ng panahon | View Donations |

Walang sariling address ang [Engagement Report](./engagement-report.md); buksan ito mula sa **Attendance > All years > Engagement**. Maaari ring maabot ang mga attendance at giving report mula sa sarili nilang seksyon (**Attendance > All years** at **Donations > Summary**), na karaniwang paraan ng pagpapatakbo sa mga ito.

:::info
Nakadepende ang datos ng report sa tuloy-tuloy na pag-encode. Siguraduhing [sinusubaybayan ng iyong team ang attendance](../attendance/tracking-attendance.md), [nire-record ang mga donasyon](../donations/recording-donations.md), at napapanatiling updated ang [mga talaan ng tao](../people/adding-people.md) para sa pinakatumpak na resulta.
:::
