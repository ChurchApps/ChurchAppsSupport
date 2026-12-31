---
title: "Pangkalahatang-ideya ng Plans"
description: "Tingnan nang buo ang mga assignment ng volunteer sa maraming petsa ng serbisyo sa B1 Admin, tukuyin ang mga hindi napunang posisyon, at punan o i-email ang iyong team mula sa iisang grid."
---

# Pangkalahatang-ideya ng Plans

<div class="article-intro">

Binibigyan ka ng Plans Overview ng buong tanaw sa lahat ng assignment ng iyong volunteer sa maraming petsa ng serbisyo nang sabay-sabay. Sa halip na buksan ang bawat plan nang isa-isa, makikita mo kung sino ang naglilingkod sa bawat posisyon sa mga paparating na linggo sa iisang grid -- at mabilis mong matutukoy ang anumang puwang na kailangang punan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Gumawa ng kahit isang Ministry at Plan Type sa Serving area
- Gumawa ng [mga service plan](./plans.md) na may mga petsa at assignment ng volunteer
- Tiyaking naidagdag ang iyong mga volunteer sa iyong [people directory](../people/adding-people.md)

</div>

## Pag-access sa Overview {#accessing-the-overview}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Serving**, at i-click ang **Plans**.
2. Piliin ang isang **ministry tab** sa itaas ng pahina.
3. I-click ang **Overview** sa tabi ng plan type sa listahan ng **Plan Types**, o buksan ang plan type at i-click ang **Overview** sa itaas ng pahina.

Ang overview ay sumasaklaw sa plan type kung saan mo ito binuksan. I-click ang pangalan ng plan type sa itaas ng overview para bumalik sa listahan ng mga plan nito.

:::info
Sinumang makapagbubukas ng plan type ay makakabasa ng grid, pero ang mga tool sa pag-edit ng overview -- pag-click sa cell para mag-assign, **Auto-schedule**, **Email Volunteers**, at **Text Volunteers** -- ay nangangailangan ng permiso na **Plans Edit** (tingnan ang [Roles & Permissions](../settings/roles-permissions.md)). Ang mga leader ng ministry na namamahala ng mga plan nang walang permisong iyon ay makakakita ng overview bilang read-only at mag-a-assign mula sa sariling serving team page ng plan. Gumagana ang **Export CSV** para sa lahat ng makakakita ng grid.
:::

## Pagbasa sa Overview Grid {#reading-the-overview-grid}

Ipinapakita ng overview ang isang grid kung saan:

- **Mga row** ang kumakatawan sa bawat posisyon (hal., "Music: Guitar", "Tech: Projection") na pinagpangkat ayon sa kategorya
- **Mga column** ang kumakatawan sa paparating na petsa ng serbisyo (hal., "Apr 14", "Apr 21")
- **Mga cell** ang nagpapakita ng pangalan ng volunteer na naitalaga sa posisyong iyon sa petsang iyon

Ang mga cell na may **pulang** highlight ay hindi pa napupunan -- wala pang naitatalagang volunteer. Dahil dito, madaling makita ang mga puwang sa staffing sa isang tingin nang hindi binubuksan ang bawat plan.

Ipinapakita rin ng mga pangalan kung paano sumagot ang bawat volunteer, na ipinaliwanag sa legend sa itaas ng grid:

- Ang icon na hourglass sa tabi ng pangalan ay nangangahulugang **Pending**: hindi pa sumasagot ang volunteer.
- Ang pulang icon at naka-strikethrough na pangalan ay nangangahulugang **Declined**: tumanggi ang volunteer, at muling ituturing na bakante ang puwesto, kaya mamarkahang hindi napunan ang cell kung walang ibang sasaklaw dito.
- Ang pulang icon ng calendar sa tabi ng pangalan ay nangangahulugang na-block out ng volunteer ang petsang iyon. I-hover ito para makita ang mga petsang na-block out.

Walang marka ang mga pangalan ng tumanggap. Kapag na-click mo ang isang cell, ipinapakita ng panel ang parehong status bilang badge na **Pending** o **Declined** (at badge na **Unavailable** para sa mga volunteer na na-block out) sa tabi ng bawat pangalan.

:::tip
Ipinapakita ang mga pangalan ng volunteer sa pinaikling format (unang pangalan at inisyal ng apelyido, hal., "John D.") para manatiling compact ang grid kapag maraming posisyon.
:::

## Pag-assign ng Volunteer Mismo mula sa Overview {#assigning-volunteers-directly-from-the-overview}

Hindi mo kailangang buksan ang bawat plan para punan ang mga bakanteng puwesto. I-click ang alinmang cell sa grid para buksan ang assignment panel para sa posisyon at petsang iyon. Mula roon, maaari kang:

- I-click ang pangalan ng miyembro ng team para i-assign siya sa posisyon (o, para sa posisyong walang Volunteer Group, maghanap ng sinuman sa simbahan mo)
- I-click ang icon na **Remove** (X) sa tabi ng sinumang naitalaga na, at kumpirmahin, para alisin siya sa puwestong iyon
- I-click ang **Done** para isara ang panel nang hindi umaalis sa overview

Dahil dito, posible nang punan ang buong iskedyul sa isang pagdaan lang -- magtrabaho sa maraming linggo at posisyon nang hindi pumapasok at lumalabas sa bawat indibidwal na plan.

## Awtomatikong Pag-iskedyul mula sa Overview {#auto-scheduling-from-the-overview}

I-click ang **Auto-schedule** at kumpirmahin para punan nang sabay-sabay ang bawat bakante at hindi napunang puwesto sa kasalukuyang grid. Para sa bawat plan na nakikita, kumukuha ito ng mga kandidato mula sa grupong naka-link sa bawat posisyon at awtomatikong pinupunan ang mga bakanteng puwesto, at ipinapaalam kung ilan sa mga nakikitang plan ang napunan nito (halimbawa, "Auto-scheduled 3 of 4 plans"). Nilalaktawan ang mga posisyong walang Volunteer Group. Isa-isang pinupunan ang mga plan para hindi mai-double-book ang parehong volunteer sa dalawang petsa sa isang pagdaan.

:::info
Pinupunan lamang ng auto-schedule ang mga puwestong bakante na -- hindi nito kailanman pinapalitan ang umiiral na assignment.
:::

## Pag-email sa Lahat ng Naka-iskedyul {#emailing-everyone-scheduled}

I-click ang **Email Volunteers** at kumpirmahin para magpadala ng notification sa bawat volunteer na naitalaga kahit saan sa kasalukuyang na-filter na saklaw ng petsa at ministry, sa iisang aksyon, sa halip na mag-email plan-by-plan. Ipinapaalam ng B1 kung ilang email ang naipadala at ilan ang nabigo.

## Pag-text sa Lahat ng Naka-iskedyul {#texting-everyone-scheduled}

Kung may nakakabit na [texting provider](../settings/church-settings.md#texting) ang simbahan mo at may pahintulot kang mag-edit ng mga plan at magpadala ng text, lalabas ang button na **Text Volunteers** sa itaas ng overview.

1. I-click ang **Text Volunteers**.
2. Ipinapakita ng dialog kung ilang volunteer ang makakatanggap ng text (halimbawa, "12 of 14 volunteers will receive this text"), kasama kung ilan ang nag-opt out sa mga text at kung ilan ang walang phone number sa talaan.
3. I-type ang iyong **Message**. Maaari kang mag-click ng placeholder para ipasok ang pangalan ng bawat volunteer o pangalan ng simbahan mo.
4. I-click ang **Send**. Ipinapaalam ng B1 kung ilang text ang naipadala.

Bawat volunteer na naitalaga sa saklaw ng petsa ay makakatanggap ng isang text sa mobile number ng kanyang profile, kahit na naglilingkod siya sa ilang petsa. Ang mga taong may iisang phone number (gaya ng family phone) ay isang text lang ang natatanggap. Nilalaktawan ang mga volunteer na sumagot ng STOP sa naunang text. Kapag ang volunteer ay bata, makakatanggap din ng text ang mga magulang niya, at magsisimula ito sa pangalan ng bata (tingnan ang [Kapag Volunteer ang Bata](./plans.md#child-volunteers)).

:::info
Ipinapadala ang mga text sa sarili mong texting provider ng simbahan, kaya naaangkop ang presyo nito. Kung nauubusan ng texting credits ang simbahan mo, titigil ang pagpapadala at sasabihin ito ng dialog. Hanggang 200 volunteer lamang ang maaabot ng isang pagpapadala; paliitin ang saklaw ng petsa kung mas marami pa.
:::

## Pag-highlight sa Iskedyul ng Volunteer {#highlighting-a-volunteers-schedule}

Gamitin ang dropdown na **Highlight** para pumili ng tao mula sa iyong team -- lahat ng cell kung saan siya naitalaga ay mamarkahan sa grid, para makita mo kung saan na siya naglilingkod bago idagdag sa ibang puwesto. Piliin ang **Everyone** para i-off ang highlight.

## Pag-filter ng Overview {#filtering-the-overview}

Maaari mong baguhin ang ipinapakita ng overview gamit ang mga kontrol sa itaas ng grid. Agad na nag-a-update ang grid kapag binago mo ang mga ito.

- **All positions / Unfilled only** -- Piliin ang **Unfilled only** para itago ang mga row kung saan napuno na ang bawat petsa, para makapokus ka lamang sa mga posisyong kailangan pa ng volunteer.
- **Start Date / End Date** -- Bilang default, 12 linggo sa hinaharap ang ipinapakita ng overview. Maglagay ng sariling petsa para palawakin o paliitin ang saklaw.

## Pag-export sa CSV {#exporting-to-csv}

I-click ang **Export CSV** para i-download ang kasalukuyang grid bilang spreadsheet. Kasama sa export ang lahat ng posisyon at assignment ng volunteer para sa na-filter na saklaw ng petsa, kaya madali itong maibabahagi sa mga ministry leader o mai-print para sa mga planning meeting. Kasama rin sa export na minamarkahan ang mga volunteer na pending at declined, na may **(Pending)** o **(Declined)** pagkatapos ng kanilang pangalan.

:::info
Sinasalamin ng CSV export ang anumang filter na kasalukuyang nakalapat -- tanging ang mga petsa at plan type na nakikita sa grid ang kasama sa download.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Service Plans](./plans.md) -- Gumawa at pamahalaan ang mga indibidwal na service plan
- [Service Order](./service-order.md) -- Buuin ang order of service sa loob ng isang plan
- [Scheduling Lessons](./scheduling-lessons.md) -- Mag-iskedyul ng mga aralin kasama ng iyong mga service plan
