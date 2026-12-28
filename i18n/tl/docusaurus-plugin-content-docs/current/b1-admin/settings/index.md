---
title: "Settings"
description: "Alamin ang pasikot-sikot ng Settings ng B1 Admin: impormasyon ng simbahan, branding, campus, custom field, user role, at ang navigation ng B1.church app."
---

# Settings

<div class="article-intro">

Ang seksyong Settings ang kinaroroonan para i-configure ang account, branding, at mga opsyong pang-administrasyon ng iyong simbahan sa B1 Admin. Mula rito, maaari mong pamahalaan ang lahat, mula sa pangalan ng simbahan at subdomain hanggang sa mga permiso ng user at configuration ng mobile app.

</div>

## Ano ang Makikita Dito {#what-you-will-find-here}

Nakaayos ang lugar ng Settings sa mga sumusunod na sub-section:

1. **Settings** -- I-configure ang pangunahing impormasyon ng simbahan, subdomain, rehiyon (format ng petsa at telepono), giving, texting provider, file storage, at iba pa. Tingnan ang [Church Settings](./church-settings.md) para sa mga detalye. Para gamitin ang sarili mong domain name (hal. yourchurch.org), tingnan ang [Custom Domain](./custom-domain.md).
2. **Campuses** -- Magdagdag at mamahala ng maraming pisikal na lokasyon ng simbahan. Kapag nagawa na, lumalabas ang mga campus sa mga profile ng tao, sa attendance setup, at sa Demographics dashboard. Mapupuntahan ito bilang seksyon sa pangunahing Settings page, hindi bilang hiwalay na navigation item. Tingnan ang [Campuses](./campuses.md) para sa mga detalye.
3. **Customizations** -- Magdagdag ng mga custom field sa mga tao, grupo, pondo, donasyon at iba pang record gamit ang JSON customization pack, at piliin kung saan ipapakita ang bawat field. Dito rin matatagpuan ang listahan ng **Titles** at ang **Safe Mode**. Pumalit ito sa lumang seksyong **Custom Fields**, at inilipat ang mga field nito sa isang pack para sa iyo. Tingnan ang [Customizations](./customizations.md) at, para sa person field, ang [Custom Fields](./custom-fields.md).
4. **Roles** -- Kontrolin kung ano ang nakikita at mababago ng bawat staff at volunteer. Tingnan ang [Roles & Permissions](./roles-permissions.md).
5. **Email Templates** -- Mag-save ng reusable na email content para sa manwal na pagpapadala o mula sa workflow. Tingnan ang [Email Templates](./email-templates.md) para sa mga detalye.
6. **Audit Log** at **Batches** -- Suriin ang mga pagbabagong ginawa sa buong account ([Audit Log](../reports/audit-log.md)), at suriin o i-undo ang mga bulk import at bulk people action sa loob ng 30 araw ([Batches](./batches.md)).
7. **Server Admin** -- Mga advanced na tool sa administrasyon, para lamang sa mga server administrator ng ChurchApps.

:::info
Ang configuration ng **Mobile Apps** at **Forms** ay may sarili nang top-level na navigation item -- ang **Mobile** at **Forms** (makikita sa ilalim ng **People**) -- sa halip na nasa loob ng Settings. Tingnan ang [Mobile App Settings](./mobile-app.md) at [Creating Forms](/docs/b1-admin/forms/creating-forms) para sa mga detalye.
:::

## Ang Pangunahing Settings Page {#the-main-settings-page}

Kapag binuksan mo ang pahinang Settings sa unang pagkakataon, ipinapakita ng panel sa kaliwa ang **pangalan ng simbahan**, **subdomain**, at address mo, kasama ang link na **Import/Export** na nagbubukas sa tool para sa paglilipat ng datos sa pagitan ng mga sistema.

Sa ibaba nito, may listahang **Configuration** na nagli-link sa bawat seksyon ng settings: **Church Information**, **General**, **Region**, **Giving**, **Texting**, **File Storage**, **Content Providers** (ang [custom content providers](../serving/scheduling-lessons.md#adding-a-custom-provider) ng simbahan), **Domains**, **Grade Promotion**, **Check-In**, **Volunteer Signup**, **Giving privacy**, **Campuses**, **Customizations**, at **Developer**. Bawat item ay nagpapakita ng isang linyang buod ng kasalukuyang setting nito, at ang mga seksyong kailangan pang i-set up (gaya ng Giving, Texting, o Domains) ay minamarkahan ng maliit na tuldok. Ang **Giving** ay lumalabas lamang para sa mga taong maaaring mag-edit ng giving settings. Sa telepono, nakatago ang listahan; mag-scroll ng pahina para marating ang bawat seksyon. Nasa iisang pahina ang lahat ng seksyon -- i-click ang pangalan sa listahan para mag-scroll dito, o mag-scroll lang pababa. Ipinapakita ng bawat seksyon ang kasalukuyang settings nito; i-click ang **Edit** sa seksyon para baguhin ang mga ito.

May tatlong tab ang seksyong **Developer**: **API Keys**, **Webhooks**, at **Connected Apps**. Tingnan ang [API Keys, Webhooks & Connected Apps](../integrations/developer-settings.md) para sa walkthrough ng admin, at ang [API Keys](../../developer/api/api-keys.md), [Webhooks](../../developer/api/webhooks.md), at [Connected Apps](../../developer/api/connected-apps.md) sa developer docs.

Ang **Email Templates**, **Audit Log**, at **Batches** ay magkakahiwalay na pahina -- buksan ang mga ito mula sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu) sa ilalim ng **Settings**. Ang sinumang may role na may **View Roles and Users** pero walang **Edit Church Settings** ay makikita pa rin ang **Settings** sa Jump menu, pero para sa kanila ay diretsong bubukas ito sa **Roles**, at hindi nakalista ang iba pang Settings page.

Simulan sa seksyong **Church Information** para i-edit ang pangalan, address, at contact information ng simbahan mo -- tingnan ang [Church Settings](./church-settings.md). Para pamahalaan ang mga user role, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) at piliin ang **Settings > Roles** -- tingnan ang [Roles & Permissions](./roles-permissions.md).

:::tip
Simulan sa pag-configure ng pangalan at branding ng simbahan mo sa ilalim ng **Church Information**, pagkatapos i-set up ang [Roles](./roles-permissions.md) para maimbitahan ang mga miyembro ng team mo na may tamang antas ng access.
:::

:::info
Para sa impormasyon kung paano pinoprotektahan ang iyong datos, tingnan ang [Data Security](./data-security.md).
:::

## Mga Susunod na Hakbang {#next-steps}

- [Church Settings](./church-settings.md) -- I-configure ang impormasyon at branding ng simbahan
- [WhatsApp Texting](./whatsapp.md) -- Ipadala ang mga text ng iyong simbahan sa WhatsApp
- [Campuses](./campuses.md) -- Magdagdag ng mga lokasyon para sa mga simbahang may maraming site
- [Customizations](./customizations.md) -- Magdagdag ng mga field, card, button at column sa mga screen ng B1 Admin gamit ang JSON pack
- [Roles & Permissions](./roles-permissions.md) -- I-set up ang mga user role at access control
- [Email Templates](./email-templates.md) -- Mga reusable na email at text template
- [Batches](./batches.md) -- Suriin at i-undo ang mga bulk import at bulk people action
- [Audit Log](../reports/audit-log.md) -- Sino ang nagbago ng ano, at kailan
- [Mobile App Settings](./mobile-app.md) -- I-customize ang mga navigation tab at kulay ng tema ng B1.church PWA
- [Push Notifications](./mobile-app.md#push-notifications) -- Magpadala o mag-iskedyul ng push notification sa mga user ng iyong app
- [Data Security](./data-security.md) -- Alamin kung paano pinoprotektahan ang iyong datos
