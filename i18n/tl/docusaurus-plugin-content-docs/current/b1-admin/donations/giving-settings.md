---
title: "Sanggunian sa Mga Giving Setting"
description: "Bawat field sa seksyong Settings > Giving ng B1 Admin: payment provider at mga key, ang Transaction Fee switch, currency, mga rate ng processing fee, mga opsyon ng statement, at giving privacy."
---

# Sanggunian sa Mga Giving Setting

<div class="article-intro">

Nasa iisang seksyon ng **Settings** ang lahat ng configuration ng giving ng iyong simbahan. Dinadaanan ng pahinang ito ang bawat field sa **Settings > Giving** at sa kaugnay na seksyong **Giving privacy**, sinasabi kung ano ang ginagawa ng bawat isa, at tinuturo ka sa artikulong sumasaklaw dito nang mas malalim. Gamitin ito kapag hindi ka sigurado kung ano ang mababago ng isang setting bago mo ito galawin.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng pahintulot na **Edit Settings** sa ilalim ng **Donations**. Hindi lumalabas ang seksyong **Giving** sa pahina ng Settings kung wala ito
- Ihanda ang API key ng iyong provider kung ikokonekta mo ang isang gateway (tingnan ang [Online Giving Setup](online-giving-setup.md))

</div>

## Pagbubukas ng Seksyon

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu), i-click ang **Settings**, at i-click ang **Giving** sa listahan sa kaliwa (dinadala ka rin dito ng button na **Statement format** ng pahina ng Giving Statements). Ipinapakita ng read-only na view ang iyong provider at currency, halimbawa "Stripe · USD". I-click ang **Edit** para baguhin ang anuman. Sabay-sabay na sine-save ang bawat field sa ibaba kapag na-click mo ang **Save**, at tinatapon ng **Cancel** ang mga pagbabago.

## Email Kapag Nagbago ang Giving Settings {#change-alerts}

Kapag may pagbabagong maaaring makaapekto sa kung saan mapupunta ang iyong mga regalo, nagpapadala ang B1 ng email sa lahat ng may pahintulot mag-edit ng settings ng simbahan mo. Nakasaad sa email, na "Your online giving settings changed", kung sino ang gumawa ng pagbabago at ano ito: naitakda o naalis ang giving, bagong provider, bagong account key, ibang mode, o iba pang setting ng provider. Hindi kailanman kasama sa email ang mga key. Ang pagbabago lamang sa fees o currency, o pag-save nang walang anumang pagbabago, ay hindi nagpapadala ng anuman.

Kung makatanggap ka ng email na ito at hindi mo ito inaasahan, tingnan ang seksyong **Giving** at tanungin ang taong binanggit doon.

## Payment Gateway

### Provider

Kumpanyang nagpoproseso ng iyong mga online na regalo: **None**, **Stripe**, **Kingdom Funding**, **Paystack**, o **PawaPay** (mobile money). Lumalabas lamang ang **PayPal** kung dati nang nakakonekta rito ang iyong simbahan; hindi ito inaalok para sa mga bagong setup. Kapag pumili ka ng provider, lalabas ang pangungusap ng setup ng provider na iyon kasama ang link sa dashboard nito at ang mga key field sa ibaba.

Piliin ang **None** para i-off ang online giving. Tinatanggal ng B1 ang nakaimbak na gateway (kasama ang mga key), at hihinto sa pagtanggap ng regalo ang public giving page. Hindi naaapektuhan ang mga naitala mong donasyon, at maaari ka pa ring pumili ng **Currency** para sa mga regalong manual mong itatala.

### Mga Key Field

Nakadepende sa provider ang mga field:

| Provider | Mga field |
|----------|-----------|
| Stripe | **Public Key**, **Secret Key** |
| Kingdom Funding | **Tokenization Key**, **Source Key**, **Webhook Key** |
| Paystack | **Public Key**, **Secret Key** |
| PawaPay | **Mode** (**Live** o **Test (sandbox)**), **API Token** |
| PayPal (mga umiiral na simbahan) | **Client ID**, **Client Secret** |

Hindi na ipinapakita ang mga secret field pagkatapos i-save; lumalabas ang mga ito bilang `********`. Iwanang blangko ang isang secret field para mapanatili ang naka-save na halaga, o mag-paste ng bagong key para palitan ito. Sa unang pagpili mo ng provider, at tuwing lumilipat ka mula sa isang provider patungo sa iba, kailangan ang secret key, at tatanggihan ng B1 ang pag-save na may mensaheng "Please enter the secret/private key for this provider before saving."

Para sa Kingdom Funding, Paystack at PawaPay, may ipinapakitang **webhook URL** sa ilalim ng pangungusap ng provider, na may copy button; i-paste ito sa dashboard ng iyong provider para malaman ng B1 ang tungkol sa mga nakumpletong bayad at recurring na bayad. Kung nawawala ang Kingdom Funding **Webhook Key**, may babalang nagsasabing tinatanggihan ang mga update ng bayad: ilagay ang key at i-save, pagkatapos gamitin ang **Import Missing Gifts** para kunin ang anumang hindi naipaalam sa B1. Hindi nangangailangan ng manual na hakbang sa webhook ang Stripe: nagrerehistro ang B1 ng sarili nitong webhook sa Stripe kapag nag-save ka, at dahil dito rin nire-refresh ng muling pag-save ang mga event na ipinapadala ng Stripe (tingnan ang [Failed Gifts](failed-gifts.md)).

### Transaction Fee Switch {#transaction-fee-switch}

Kinokontrol ng switch na **Transaction Fee** (ang help icon nito ay nagsasabing "Automatically forces users to cover the transaction fees") kung ang pagbabayad ng processing fee ay pagpipilian ng donor o kinakailangan:

- **Off** (default) -- ang giving form ay nagpapakita ng checkbox, "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation." Ang donor ang nagpapasya.
- **On** -- laging idinadagdag ang fee. Ipinapakita ng form ang "Transaction fees of ... are applied." nang walang checkbox, at kasama sa **Total Donation Amount** ang fee.

Sa alinmang kaso, kinukuwenta ang fee mula sa mga rate sa ilalim ng [Fees & Statements](#fees-and-statements), naitatala ang regalo sa halagang pinili ng donor, at lumalabas ang dagdag bilang **Transaction Fee** sa thank-you email ng donor. Walang kinukuhang bahagi ang B1 mismo.

### Currency

Ang currency na ginagamit ng iyong simbahan sa pagbibigay at pagtatala. Kapag may napiling provider, nakalista rito ang mga currency na sinusuportahan ng provider na iyon, at may paalalang i-enable ang parehong currency sa dashboard ng provider. Kapag **None**, nakalista ang bawat currency na may tala na "The currency your church records gifts in." Tingnan ang [Pagpili ng Iyong Currency](online-giving-setup.md#choosing-your-currency) at [Multi-Currency Support](multi-currency.md).

## Fees & Statements {#fees-and-statements}

### Mga Rate ng Processing Fee {#processing-fee-rates}

Ginagamit ang mga rate na ito para kalkulahin ang fee na ipinapakita sa mga donor (at sa mga bayad na event registration). Nakadepende sa provider ang mga field na ipinapakita:

| Provider | Mga field | Panimulang halaga |
|----------|-----------|-------------------|
| Stripe | **Flat Rate [ Credit Card ]**, **Transaction Fee [ Credit Card ]** (porsyento) | Karaniwang rate ng Stripe para sa iyong currency, halimbawa 0.30 at 2.9 sa USD |
| Stripe, USD lamang | **Flat Rate [ ACH ]** (porsyento), **Hard limit [ ACH ]** (halaga) | 0.8 at 5 |
| PayPal | **Flat Rate [ PayPal ]**, **Transaction Fee [ PayPal ]** | 0.30 at 2.9 |
| Kingdom Funding | **Flat Rate [ Kingdom Funding ]**, **Transaction Fee [ Kingdom Funding ]** | 0.30 at 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | Walang laman (walang bayad hangga't hindi mo inilalagay ang iyong mga rate) |
| Kingdom Funding, bank gifts | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | Walang laman (ginagamit ng bank gift ang mga card rate ng Kingdom Funding) |

Kinukuwenta ang card fee para matanggap ng iyong simbahan ang buong regalo pagkatapos kunin ng processor ang bahagi nito: `(gift + flat rate) / (1 − percent) − gift`. Para sa 100.00 na card gift sa 0.30 at 2.9%, hihingi ng 3.30 sa donor. Kinukuwenta ang Stripe ACH fee sa parehong paraan mula sa ACH percentage (walang flat amount), at pagkatapos ay nilalimitahan sa **Hard limit**: ang 100.00 na bank gift sa 0.8% ay hihingian ng 0.81. Kung nakipag-negosasyon ka ng mga rate sa iyong provider, ilagay ang mga ito dito para tumugma ang halagang hinihingi mo sa mga donor sa sinisingil sa iyo. Ang pagbura ng laman ng field ay ibinabalik ang default.

### Bayad sa Kingdom Funding Bank (ACH) {#kingdom-funding-ach-fees}

Sa Kingdom Funding, ginagamit ng card gift ang **Flat Rate [ Kingdom Funding ]** at **Transaction Fee [ Kingdom Funding ]**, at ginagamit ng bank account (ACH) gift ang **Flat Rate [ Kingdom Funding ACH ]** at **Transaction Fee [ Kingdom Funding ACH ]**. Ibinubuod ito ng help text sa ilalim ng mga field: "Leave the ACH fields empty to charge the card fee, or enter 0 for no fee."

- **Walang laman** (ang default) -- ginagamit ng bahaging iyon ng bank fee ang card value, na ipinapakitang kulay-abo sa walang lamang field. Bawat ACH field ay bumabalik sa sarili nitong default, kaya maaari mong itakda ang percentage lamang at panatilihin ang card flat rate.
- **0** -- walang bayad para sa bahaging iyon. Maglagay ng 0 sa parehong ACH field para hindi singilin ng bayad ang bank gift.
- **Anumang ibang value** -- ginagamit para sa bank gift sa halip na card value.

Ginagamit ng bank fee ang parehong formula ng card fee, kaya natatanggap ng simbahan ang buong regalo. Halimbawa, kapag ang **Transaction Fee [ Kingdom Funding ACH ]** ay 3 at ang **Flat Rate [ Kingdom Funding ACH ]** ay 0, hihingian ng 3.09 ang 100.00 na bank gift. Sa giving form, sinusunod ng fee ang pagpili ng donor na **Card** / **Bank (ACH)** at muling kinukuwenta kapag pinalitan nila ito.

:::info
Kapag binago mo ang **Currency**, muling pinupunan ang mga card fee field ng karaniwang rate ng provider para sa currency na iyon, pero kung hindi mo pa kailanman na-save ang sarili mong halaga lamang. Nananatili ang mga rate na na-save mo.
:::

### Mga Field ng Statement {#statement-fields}

Kinokontrol ng natitirang bahagi ng seksyon ang mga naka-print na giving statement at kung ano ang nakikita ng mga miyembro sa sarili nilang kasaysayan:

- **Statement Format** -- **Standard**, **Canada - CRA official receipt**, **Australia**, o **New Zealand**. Tingnan ang [Mga Format ng Resibo para sa Canada, Australia, at New Zealand](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Tax ID** (may label na **CRA Registration Number**, **ABN**, o **NZ Charity Registration Number** para sa mga format na iyon) at **Organization Address** -- tingnan ang [Tax ID at Organization Address](giving-statements.md#tax-id-and-organization-address).
- **Authorized Signatory Name** at, para sa Canada, **City of Issue** -- lumalabas lamang para sa mga format ng bansa.
- **Member Giving History** -- **All years**, **Through 2025** (o ibang taon), o **Hidden**. Tingnan ang [Ano ang Nakikita ng mga Miyembro sa B1.church](giving-statements.md#what-members-see-in-b1church).
- **Statement Year Starts In** -- ang unang buwan ng iyong statement year; **January** maliban kung iba ang tax year mo. Tingnan ang [Statement Year Start Month](giving-statements.md#statement-year-start-month).
- **Tax Disclaimer** -- sarili mong pananalita kapalit ng pangungusap na "no goods or services." Tingnan ang [Tax Disclaimer](giving-statements.md#tax-disclaimer).
- **Giving Note** -- inilalagay sa ibaba ng mga statement at ipinapakita sa mga giving page ng mga miyembro, halimbawa ang iyong patakaran sa refund.

## Giving Privacy

Ang **Giving privacy** ay sarili nitong seksyon sa listahan ng Settings, sa ibaba mismo ng **Giving**. Ang isa nitong switch, **Hide giving on person records until clicked**, ay nagpapanatili sa labas ng record ng tao ang mga halaga hanggang may mag-click ng **Show giving** na may access sa giving. Ang summary row ng seksyon ay nagsasabing **Shown** o **Hidden until clicked**. Tingnan ang [Giving Privacy](../settings/church-settings.md#giving-privacy) para sa paliwanag, at [Giving sa Record ng Tao](person-giving.md) para sa itsura ng card sa alinmang paraan.

## Mga Kaugnay na Artikulo

- [Online Giving Setup](online-giving-setup.md) -- hakbang-hakbang na pagkonekta ng provider
- [Giving Statements](giving-statements.md) -- ang mga setting ng statement nang mas malalim
- [Multi-Currency Support](multi-currency.md) -- kung paano naaapektuhan ng setting ng currency ang mga kabuuan
- [Church Settings](../settings/church-settings.md) -- ang iba pang bahagi ng pahina ng Settings
