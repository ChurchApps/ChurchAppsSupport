---
title: "Отчёты"
description: "Найдите и запустите встроенные отчёты B1 Admin о днях рождения, тенденциях посещаемости, суммах пожертвований и журнале аудита в зависимости от раздела."
---

# Отчёты

<div class="article-intro">

B1 Admin предоставляет несколько способов получить данные о вашей общине, посещаемости и пожертвованиях. Отчёты встроены в соответствующие разделы приложения, а не собраны на одной странице Reports.

</div>

## Видеоурок {#training-video}

<YouTube id="vn5SonVe94Q" title="Запуск отчётов в B1" next="Подключение интеграций в B1" nextUrl="/docs/b1-admin/integrations" />

## Где найти отчёты {#where-to-find-reports}

### People {#people}
- **[Списки дней рождения и годовщин](./birthday-report.md)** — отфильтруйте по месяцу рождения или месяцу годовщины в **People → Advanced Search**, чтобы получить список предстоящих дней рождения или годовщин, или запустите отчеты **Birthdays by Month** и **Anniversaries by Month** по адресу (см. ниже).

### Attendance {#attendance}
- **[Отчёты о посещаемости](./attendance-reports.md)** — тенденции посещаемости и данные по группам находятся в разделе **Attendance**.
- **[Engagement Report](./engagement-report.md)** -- Сравнение периода с предыдущим: первые посетители, вернувшиеся обратно, люди, которые перестали приходить, а также участие групп и волонтёров. Находится на вкладке **Engagement** в разделе **Attendance > All years**.

### Donations {#donations}
- **[Сводка пожертвований](./donation-summary.md)** — итоги пожертвований и разбивка по фондам находятся в разделе **Donations**.

### Settings {#settings}
- **[Журнал аудита](./audit-log.md)** — отслеживание всех изменений и действий в системе управления церковью (находится в **Settings → Audit Log**).

## Запуск отчета по адресу {#running-a-report-by-address}

Встроенные отчеты B1 открываются по адресу **admin.b1.church/reports/`<name>`**. В меню их нет, поэтому добавьте в закладки те, которыми пользуетесь. На странице каждого отчета показаны его название и описание, панель **Filter Report** справа с выпадающими списками и датами отчета и кнопка **Run Report**; результаты появляются слева в виде таблицы или диаграммы, а там, где отчет это предусматривает, доступны печать и **Download Options**. Отчет загружается только тем, у кого есть нужное для него право.

| Адрес | Отчет | Фильтры | Нужно право |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month** — все, у кого день рождения в выбранном месяце | **Month**, **Group** | View People |
| `/reports/anniversaries` | **Anniversaries by Month** — все, у кого годовщина в выбранном месяце | **Month**, **Group** | View People |
| `/reports/attendanceTrend` | [Attendance Trend](./attendance-reports.md#attendance-trend) — посещения по неделям | Campus, Service, Service Time, Group, даты | View Attendance |
| `/reports/headcountTrend` | **Headcount Trend** — итоги [ручного подсчета](../attendance/headcount-entry.md) по неделям в виде линейного графика и таблицы | Campus, Service, Service Time, Group | View Attendance |
| `/reports/groupAttendance` | [Group Attendance](./attendance-reports.md#group-attendance) — кто присутствовал на каждой сессии группы | Campus, Service, даты | View Attendance |
| `/reports/dailyGroupAttendance` | [Group attendance by day](./attendance-reports.md#daily-group-attendance) — количество посетивших одну группу по дням | Campus, Service, Service Time, Group | View Attendance |
| `/reports/donationSummary` | [Donation Summary](./donation-summary.md) — итоги пожертвований по фондам | Fund, даты | View Donation Summaries |
| `/reports/lapsedGivers` | [Lapsed Givers](../donations/donation-reports.md#lapsed-givers) — люди, которые жертвовали в один период, но не жертвовали с тех пор | Даты периода | View Donations |

У [Engagement Report](./engagement-report.md) нет собственного адреса; откройте его через **Attendance > All years > Engagement**. Отчёты о посещаемости и пожертвованиях также доступны из их собственных разделов (**Attendance > All years** и **Donations > Summary**), это обычный способ их запускать.

:::info
Качество отчётов зависит от регулярного ввода данных. Чтобы результаты были максимально точными, убедитесь, что ваша команда [учитывает посещаемость](../attendance/tracking-attendance.md), [записывает пожертвования](../donations/recording-donations.md) и поддерживает в актуальном состоянии [записи о людях](../people/adding-people.md).
:::
