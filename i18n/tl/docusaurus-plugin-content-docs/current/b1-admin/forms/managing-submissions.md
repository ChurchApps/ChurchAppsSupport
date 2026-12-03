---
title: "Pamamahala ng Mga Submission"
description: "Suriin, i-print, at ilipat sa ibang tao ang mga form submission sa B1 Admin, ihatid ang mga sagot sa tamang tao at i-follow up ang mga visitor card at prayer request."
---

# Pamamahala ng Mga Submission

<div class="article-intro">

Kapag live na ang iyong form, magsisimulang dumating ang mga submission. Hinahayaan ka ng tab na **Form Submissions** na suriin ang bawat sagot, subaybayan kung sino ang nagsumite, at gamitin ang datos para ma-follow up ang iyong kongregasyon sa tamang oras.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Gumawa ng form](./creating-forms.md) na may kahit isang tanong
- Ibahagi ang form sa pamamagitan ng public URL nito o i-embed ito sa iyong [website](../website/managing-pages.md)

</div>

## Pagtingin sa Mga Submission {#viewing-submissions}

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas ng B1 Admin), i-expand ang **People**, at i-click ang **Forms**.
2. I-click ang form na gusto mong suriin.
3. Pumunta sa tab na **Form Submissions**.

May dalawang card ang tab:

- **Form Submission Summary** -- Para sa bawat Multiple Choice, Checkbox, at Yes/No na tanong, isang tally kung ilang tao ang pumili ng bawat sagot.
- **Form Submission Results** -- Isang table ng bawat sagot, kasama ang bilang ng mga submission. Ipinapakita ng bawat row kung para kanino ang submission (**Submitted For** sa People forms, **Submitted By** sa Stand Alone forms, o **Anonymous**) at ang **Submission Date**, kasunod ang isang column para sa bawat tanong sa form, ayon sa pagkakasunod sa form. [Mga section heading](./creating-forms.md#adding-section-headings) ay hindi nangongolekta ng sagot, kaya wala silang column dito o sa export. Kung maraming tanong ang iyong form, i-scroll nang pahalang ang table para makita ang iba pang column. I-click ang pangalan ng isang tao para buksan ang kanyang record.

I-click ang **Export** sa alinmang card para i-download ang mga sagot bilang CSV file, na may isang row kada submission. I-click ang icon na **Print** (printer) para i-print ang buod at ang results table, na may pamagat na pangalan ng iyong simbahan.

## Pagrepaso ng Indibidwal na Submission {#reviewing-individual-submissions}

Para basahin o i-print ang sagot ng isang tao, buksan ang record ng taong iyon sa [People](../people/adding-people.md#working-with-forms) at i-click ang form sa kanyang seksyong **Forms**. Makikita mo ang lahat ng sagot niya, isang tanong kada linya.

I-click ang **print icon** sa tabi ng submission para i-print ang napunan na sagot ng taong iyon -- kapaki-pakinabang para sa papel na file o pirmadong release na kailangan mong itago. Ipinapakita ng printout ang logo ng iyong simbahan (ang **Light Background Logo** mula sa [Website > Appearance](../website/appearance.md), kung nag-upload ka nito) na nakasentro sa itaas, kasama ang pangalan ng iyong simbahan sa ilalim. Laging madilim ang teksto sa puting pahina ng printout, kahit naka-dark mode ka sa B1 Admin. Hiwalay ito sa [pag-print ng blangkong form](./creating-forms.md#printing-a-blank-form); ang iniimprenta nito ay ang mga sagot na naisumite na ng isang tao, hindi isang blangkong kopya.

## Pagpalit ng Tao sa Isang Submission {#changing-the-person-on-a-submission}

Kung ang isang submission ay naka-link sa maling tao -- halimbawa, may iisang email address ang dalawang miyembro ng pamilya -- maaari mo itong ilipat sa tamang tao o i-unlink.

1. Sa tab na **Form Submissions**, i-click ang icon na **Change person** (dalawang arrow) sa tabi ng pangalan ng tao. Ang parehong icon ay lumalabas din sa tabi ng submission sa [profile ng tao](../people/adding-people.md#working-with-forms).
2. Sa dialog na **Change person**, hanapin ang tamang tao at i-click ang **Move to this person**.
3. O i-click ang **Unlink (Anonymous)** para ihiwalay ang submission sa sinumang tao. Lalabas ito bilang **Anonymous**.

Ang link lamang ang nagbabago. Nananatiling pareho ang mga sagot, at walang muling ipapadalang follow-up email.

:::info
Sa mga form na nakatakdang gumawa ng person record, kapag naka-sign in ang isang tao sa site ng iyong simbahan habang nagsusumite, naka-link ang submission sa sarili niyang record, kahit may ibang tao sa iyong database na may kaparehong email address. Kapag [pinagsama mo ang dalawang person record](../people/adding-people.md), ang mga form submission ng tinanggal na tao ay mapupunta sa taong pinanatili mo.
:::

## Paano Kinokolekta ang Mga Submission {#how-submissions-are-collected}

Maaaring pumasok ang mga submission sa iba't ibang channel:

- **Public URL** -- Kung may public URL ang iyong form (Stand Alone forms), sinumang may link ay maaaring magsumite ng sagot. Ibahagi ang URL sa pamamagitan ng email, social media, o text message.
- **Naka-embed sa iyong website** -- Ang mga form na naka-embed sa iyong B1 website ay awtomatikong nangongolekta ng submission kapag pinunan ito ng mga bisita.
- **Panloob na gamit** -- Maaaring punan ng staff ang People forms para sa isang tao mula sa record ng taong iyon sa B1 Admin. Tingnan ang [Working with Forms](../people/adding-people.md#working-with-forms).

:::tip
Regular na tingnan ang tab na **Form Submissions** para sa mga form gaya ng visitor card o prayer request, para maagap mo silang ma-follow up.
:::

## Paggamit ng Datos ng Submission {#using-submission-data}

Makakatulong ang datos na nakolekta sa pamamagitan ng mga form para:

- Subaybayan ang mga event registration at magplano nang naaayon
- Ma-follow up ang mga bisita o bagong miyembro
- Mangolekta ng feedback sa survey para sa pagpaplano ng ministry
- Iproseso ang bayad para sa mga event o programa

:::info
Lumalabas ang tab na **Form Submissions** para sa mga taong may **Form Admin** at para sa mga form member na may **Admin** o **View Only** na access sa form. Ang mga taong may **Edit Forms** lamang ay bumabasa ng sagot ng isang tao mula sa record ng taong iyon. Siguraduhing ang mga tamang tao sa iyong team ang may access sa mga form na kailangan nila, sa pamamagitan ng pamamahala ng mga role sa tab na **Form Members** -- tingnan ang [Form Access & Permissions](./form-access.md).
:::

:::info
Kung naka-[link sa isang grupo](./creating-forms.md#linking-a-form-to-a-group) ang isang Stand Alone form, maaaring basahin at i-print ng mga lider ng grupong iyon ang mga submission nito mula sa page ng grupo sa B1.church, nang hindi kinakailangang maging form member. Mababasa rin ng mga lider doon ang mga sagot sa registration question para sa mga event ng kanilang grupo. Tingnan ang [Group Details](../../b1-church/groups/group-details.md#linked-forms).
:::

:::tip
Kung nakatakdang gumawa ng person record ang isang **Stand Alone** na form, lalabas din sa seksyong **Forms** ng page ng taong iyon sa People ang anumang submission na naitugma sa umiiral na tao -- hindi lamang ang People-type na form.
:::

## Mga Susunod na Hakbang {#next-steps}

- Alamin kung paano gumawa at mag-customize ng mga form sa [Creating Forms](./creating-forms.md)
- Magpasya kung sino ang dapat magbasa ng mga submission gamit ang [Form Access & Permissions](./form-access.md)
- Idagdag ang mga tao mula sa mga form submission sa iyong [people directory](../people/adding-people.md) para sa tuloy-tuloy na follow-up
- [I-link ang isang form sa grupo](./creating-forms.md#linking-a-form-to-a-group) para mabasa ng mga lider nito ang mga sagot, o [awtomatikong idagdag ang mga nagsumite sa grupo](./creating-forms.md#automatically-adding-submitters-to-a-group) para bumuo ang isang stand-alone na sign-up form ng sarili nitong roster
