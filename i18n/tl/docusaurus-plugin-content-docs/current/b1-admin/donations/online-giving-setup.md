---
title: "Pag-setup ng Online Giving"
description: "Ikonekta ang Stripe, Kingdom Funding, Paystack, o PawaPay sa B1 Admin para makapag-donate online ang mga miyembro sa iyong B1.church site at mag-sync ang mga handog sa iyong mga talaan."
---

# Pag-setup ng Online Giving

<div class="article-intro">

Nakikipag-integrate ang B1 Admin sa **Stripe**, **Kingdom Funding**, **Paystack** (para sa mga simbahan sa Africa), at **PawaPay** (mobile money sa Africa) para makapag-donate online ang iyong mga miyembro sa pamamagitan ng iyong B1.church site. Kapag na-configure na, awtomatikong lumalabas sa iyong donation records ang mga online donasyon kasama ng mga manwal na itinalang handog, kaya nananatili ang lahat sa iisang sistema.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up ang iyong [donation funds](funds.md) para maitalaga ng mga donor ang kanilang handog
- Gumawa ng Stripe account sa [stripe.com](https://stripe.com) at i-activate ito (alisin sa test mode)
- Ihanda ang iyong B1 Admin login credentials

</div>

## Pag-setup ng Stripe

1. Gumawa ng account sa [stripe.com](https://stripe.com) kung wala ka pa nito. Siguraduhing **i-activate ang iyong account** at alisin ito sa test mode.
2. Sa Stripe, pumunta sa **Developers > API Keys**.
3. Kopyahin ang iyong **Publishable Key**.
4. Mag-log in sa [B1 Admin](https://admin.b1.church/).
5. Pumunta sa **Settings** at buksan ang seksyong **Giving**.
6. I-click ang **Edit** sa seksyong **Giving**.
7. Itakda ang **Provider** sa **Stripe**.
8. I-paste ang iyong Publishable Key sa **Public Key** field.
9. Bumalik sa Stripe at ipakita ang iyong **Secret Key** (isang beses lamang ito makikita, kaya i-save ang backup).
10. I-paste ang Secret Key sa **Secret Key** field at i-click ang **Save**.

:::warning
Isang beses lamang ipinapakita ang iyong Stripe Secret Key. Kopyahin ito sa ligtas na lugar bago umalis sa Stripe dashboard. Kapag nawala ito, kakailanganin mong gumawa ng bagong key.
:::

:::info
Lahat ng may pahintulot mag-edit ng settings ng simbahan mo ay nakakatanggap ng email kapag na-set up ang online giving o nagbago ang account nito. Tingnan ang [Email Kapag Nagbago ang Giving Settings](giving-settings.md#change-alerts).
:::

## Pagpili ng Iyong Currency {#choosing-your-currency}

Pagkatapos mong piliin ang Stripe bilang provider, lalabas ang **Currency** dropdown sa tabi ng iyong API keys. Piliin ang currency na tumutugma sa settlement currency ng iyong Stripe account para tama ang pagsingil sa mga donasyon.

Kung wala ka pang nai-save na currency, magsisimula ang dropdown sa currency ng bansa ng simbahan mo mula sa sign-up sa halip na US dollars. Tiyakin na tumutugma ito sa iyong Stripe account bago i-save.

Kung hindi tumatanggap ng online na handog ang simbahan mo, iwan ang **Provider** sa **None** at pumili pa rin ng **Currency** -- kasama na ngayon sa listahan ang lahat ng currency, na may tala na "The currency your church records gifts in." Ang mga handog na manwal mong ipinasok sa batch ay itatala sa currency na iyon, at ipapakita sa currency na iyon ang mga kabuuan ng handog.

Kabilang sa mga suportadong currency ang USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL, at PHP. Maaari mong kumpirmahin o baguhin ang default na currency ng iyong account sa iyong [Stripe Dashboard](https://dashboard.stripe.com/settings/currencies).

:::info
Ang currency na pipiliin mo rito ay ginagamit para sa one-time na donasyon, recurring na subscription, pagkalkula ng bayarin, at donation report. Kung magpapalit ka ng currency sa hinaharap, ang mga bagong donasyon at subscription lamang ang gagamit ng bagong currency -- ang mga umiiral nang recurring na handog ay patuloy sa currency na ginamit noong gawin ang mga ito.
:::

:::warning
Siguraduhing tumatanggap ang iyong Stripe account ng currency na pipiliin mo. Kung hindi sinusuportahan ng iyong Stripe account ang napiling currency, mabibigo ang mga donasyon sa checkout.
:::

## Apple Pay at Google Pay

Ang mga simbahang nasa Stripe ay awtomatikong nakakakuha ng Apple Pay at Google Pay button sa public giving page. Lumalabas ang mga button sa itaas ng card fields para sa one-time na handog kapag napili na ng donor ang fund at halaga, at lumalabas lamang kapag may naka-set up na wallet ang browser o device ng donor. Gumagamit pa rin ng card o bank fields ang recurring na handog.

Hindi kailangan ng setup para sa Google Pay. Kailangang nakarehistro sa Stripe ang domain ng iyong giving page para sa Apple Pay; nire-register ito ng B1 sa unang pagkarga ng giving page sa iyong domain. Kung hindi lumalabas ang Apple Pay button sa iPhone, tingnan ang **Settings > Payment method domains** sa iyong Stripe Dashboard at kumpirmahing nakalista at beripikado ang iyong `yoursubdomain.b1.church` (o custom) na domain.

## Anonymous na Handog

Maaaring i-check ng mga donor sa public giving page ang **Give anonymously**. Ang anonymous na handog ay itinatala nang walang nakakabit na donor, pupunta pa rin sa fund na pinili ng donor, at lalabas bilang **Anonymous** sa iyong batch at report. Kinakailangan pa rin ang email ng donor para maipadala ang resibo, pero walang person record na gagawin. Ang anonymous na handog ay one-time lamang at hindi lumalabas sa anumang giving statement.

## Pumalyang Recurring na Handog {#failed-recurring-gifts}

Kapag pumalya ang isang recurring na handog sa Stripe o Kingdom Funding (halimbawa, dahil sa expired o tinanggihang card), lalabas ang pumalyang singil sa ilalim ng **Donations > Failed Gifts** kasama ang donor, halaga, petsa, at dahilan na ibinigay ng gateway. I-click ang **Retry** para subukang singilin muli kapag na-update na ng donor ang kanilang payment method.

Nagpapadala rin ang B1 ng email sa donor kapag pumalya ang singil, at muli pagkalipas ng tatlo at pitong araw kung hindi pa rin ito nakakalusot, kasama ang link para i-update ang payment method sa B1.church. Tingnan ang [Failed Gifts](failed-gifts.md) para sa page, mga email, at ang **Failed events** panel sa Batches page.

:::info
Kung na-set up mo ang Stripe bago umiral ang feature na ito, buksan ang **Settings** > **Giving**, i-click ang edit, at i-click ang **Save** nang isang beses. Magre-refresh ito ng Stripe webhook para maiulat sa B1 ang mga pumalyang singil. Sa Kingdom Funding, tiyaking ipinapadala rin ng webhook sa Kingdom Funding control panel ang mga pumalyang transaksyon, hindi lamang ang matagumpay.
:::

## Mga Dispute sa Nawalang Card (Stripe)

Kapag kinuwestiyon ng donor ang handog gamit ang card sa kanilang bangko at inulat ng Stripe na **natalo** ng simbahan ang dispute, mamarkahan ng B1 ang handog bilang **Refunded**, gaya ng refund. Mawawala na ito sa giving statements, kabuuan, at report. Ang mga dispute na napanalunan ng simbahan, o nagsara sa ibang paraan, ay nananatiling pareho ang handog.

:::info
Kung na-set up mo ang Stripe bago ang Nobyembre 2026, buksan ang **Settings** > **Giving**, i-click ang edit, at i-click ang **Save** nang isang beses. Magre-refresh ito ng Stripe webhook para maabisuhan ang B1 kapag nagsara ang isang dispute.
:::

## Mga Payment Method na Ginagamit ng Recurring na Handog

Hindi maaaring burahin ang naka-save na card o bank account habang may aktibong recurring na handog ng donor na sinisingil dito. Kapag sinubukan, lalabas ang: "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one." Nalalapat ito sa staff na namamahala ng payment method ng donor gayundin sa mga miyembro. I-edit muna ang recurring na handog para gumamit ng ibang paraan, o kanselahin ito, saka burahin ang lumang paraan.

Gumagana ang pagsusuring ito para sa Stripe, Kingdom Funding, at Paystack. Para sa PayPal, hindi matingnan ng B1 kung aling paraan ang ginagamit ng recurring na handog, kaya itutuloy pa rin ang pagbura gaya ng dati.

## Pagdaragdag ng Donation Page sa Iyong B1.church Site

1. Pumunta sa [b1.church](https://b1.church/) at mag-log in.
2. I-click ang **Settings** icon.
3. I-click ang **Add Tab**.
4. Piliin ang **Donation** bilang uri.
5. Maglagay ng pangalan para sa tab (hal., "Give") at i-click ang **Save**.
6. Opsyonal, palitan ang icon ng tab -- i-type ang "Giv" sa icon search para sa icon na may kinalaman sa pagbibigay.

Live na ngayon ang iyong donation page. Maaaring bisitahin ito ng mga miyembro sa `yoursubdomain.b1.church/donate`.

## Pagbabahagi ng Iyong Giving Link {#sharing-your-giving-link}

Para mahanap ang iyong giving URL, pumunta sa **B1 Admin** at i-click ang **Settings** icon para makita ang iyong subdomain. Ganito ang format ng iyong donation link:

`https://yoursubdomain.b1.church/donate`

Ibahagi ang link na ito sa iyong website, sa email, o sa iyong bulletin para malaman ng mga miyembro kung saan sila maaaring magbigay online. Para ilagay ang mismong giving form sa website na hino-host mo sa labas ng B1, tingnan ang [Pag-embed ng B1 sa Sarili Mong Website](../website/embedding.md).

Maaari ka ring i-click ang **Giving Page Link** sa itaas ng **Donations > Funds** para kopyahin ang link na ito o i-download ito bilang QR code (**Download PNG**).

### Mga Link na May Nakatakdang Fund at Halaga {#links-with-a-preset-fund-and-amount}

Para diretsong dalhin ang mga donor sa isang partikular na fund, pumunta sa **Donations > Funds** at i-click ang **Giving Link** sa fund. Opsyonal, maglagay ng halaga, saka kopyahin ang link. Ipinapakita rin ng dialog ang QR code para sa parehong link; i-click ang **Download PNG** para i-save ito para sa bulletin, slide, o poster. Kapag binuksan ng donor ang link o na-scan ang code, nakapili na ang fund at halaga sa giving page. Ganito ang format ng link:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

Gumagana rin ang parehong parameter sa **Donate Link** element ng website builder.

### Mga Link na Nagsisimula sa Recurring na Handog {#links-that-start-on-a-recurring-gift}

Ang mga dialog ng **Giving Link** at **Giving Page Link** ay may checkbox na **Start as a recurring gift**. Kapag na-check ito, idaragdag sa link (at sa QR code nito) ang `recurring=1`, halimbawa:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

Magbubukas ang donation form na naka-piling **Recurring** sa halip na one-time. Makikita pa rin ng mga donor ang parehong opsyon at maaaring lumipat sa one-time na handog bago sila magbigay. Gamitin ito para sa "Give monthly" na button o QR code sa pledge card.

:::info
Ang mga naka-sign in nang miyembro ay dinadala mula sa `/donate` papunta sa sarili nilang **Giving** page. Dala-dala ang fund, halaga, at recurring na pagpili mula sa link, at handa nang sagutan ang donation form.
:::

Kung may **Description** ang isang fund (itinakda sa [Funds](funds.md#fund-descriptions-on-the-giving-form) page), lumalabas ito sa ilalim ng fund kapag binuksan ng donor ang link ng fund na iyon.

## Mga Notification ng Donasyon

Nagpapadala ang Stripe ng email notification sa bawat matatanggap na donasyon. Para baguhin ang email address ng notification, pumunta sa Stripe dashboard, i-click ang iyong profile sa kanang itaas, piliin ang **Profile**, at i-update ang iyong email address.

## Mga Email para sa Donor {#donor-emails}

Nagpapadala ang B1 ng sarili nitong mga email sa donor, mula sa pangalan ng iyong simbahan at may iyong **Light Background Logo** sa itaas, kaya hindi mo na kailangan ng hiwalay na proseso ng resibo para sa mga online na handog:

- **Thank You For Donating** -- ipinapadala sa email address na nakakabit sa handog sa sandaling magtagumpay ang one-time na handog o maitakda ang recurring na handog. Nakalista rito ang bawat **Fund** at **Amount**; kapag sinagot ng donor ang processing fee, nagdaragdag ito ng linyang **Transaction Fee** at ang **Total**. Para sa recurring na handog, ipinapakita rin nito ang **Interval** at petsa ng simula, at may link na "Modify your subscription here!" papunta sa Giving page ng donor sa B1.church. Nakakatanggap din nito ang mga anonymous na donor, dahil naglalagay pa rin sila ng email.
- **Your Recurring Donation Needs Attention** at **Your Recurring Donation Was Canceled** -- ipinapadala kapag pumalya ang singil sa recurring na handog at kung sa huli ay kanselahin ng Stripe ang iskedyul. Tingnan ang [Failed Gifts](failed-gifts.md#what-the-donor-receives).

Ang mga handog na manwal mong itinala sa batch ay hindi nagpapadala ng email; mag-print ng [resibo](recording-donations.md#printing-a-receipt-for-one-gift) para sa mga iyon kung gusto ito ng donor. Para magpasalamat sa mga donor gamit ang sarili mong mga salita, gumamit ng **Donation · Created** [workflow](../serving/workflows.md#triggers) na may email template.

## Mga Opsyon sa Processing Fee

Laging nakakakita ang mga donor ng checkbox sa giving form na nag-aalok na sagutin ang processing fee para makuha ng simbahan ang buong halaga: "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation." Para gawing *kinakailangan* ang pagsagot sa fee sa halip na opsyonal, pumunta sa **Settings > Giving**, i-click ang edit, at i-on ang **Transaction Fee** switch sa tabi ng iyong mga key (ang help text nito ay nagsasabing "Automatically forces users to cover the transaction fees"). Ipapakita ng form ang "Transaction fees of ... are applied." at palaging idinaragdag ang fee sa kabuuan.

Ang mga rate na ginagamit sa pagkuwenta ng fee ay nasa ilalim ng **Fees & statements**: ang **Flat Rate [ Credit Card ]** at **Transaction Fee [ Credit Card ]** para sa card; para sa Stripe bank (ACH) na handog sa US dollars, ang **Flat Rate [ ACH ]** (isang porsyento) at **Hard limit [ ACH ]**; at para sa Kingdom Funding bank gift, ang **Flat Rate [ Kingdom Funding ACH ]** at **Transaction Fee [ Kingdom Funding ACH ]** (kapag walang laman, ginagamit ng bank gift ang mga card rate). Nagsisimula ang mga ito sa karaniwang rate ng iyong provider; baguhin ang mga ito kung iba ang napagkasunduan mong rate, saka i-click ang **Save**. Inilalarawan ang bawat field sa [Giving Settings Reference](giving-settings.md#processing-fee-rates).

:::tip
Pagkatapos ng setup, gumawa ng maliit na test na donasyon para makumpirmang gumagana ang lahat bago ianunsyo ang online giving sa iyong kongregasyon.
:::

## Pag-setup ng Kingdom Funding

Ang Kingdom Funding ay isang Kristiyanong payment processor na sumusuporta sa credit/debit card at ACH bank transfer. Kung nakarehistro ang iyong simbahan sa Kingdom Funding, maaari mo itong ikonekta bilang iyong giving gateway.

:::info
Kasalukuyang beta ang integrasyon sa Kingdom Funding. Makipag-ugnayan sa iyong B1 account representative para ito ma-enable para sa iyong simbahan.
:::

1. Mag-sign up o mag-log in sa [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Kunin ang iyong **Tokenization Key** at **Source Key** mula sa Kingdom Funding dashboard.
3. Sa B1 Admin, pumunta sa **Settings**, buksan ang seksyong **Giving** at i-click ang edit.
4. Itakda ang **Provider** sa **Kingdom Funding**.
5. I-paste ang mga key sa **Tokenization Key** at **Source Key** field.
6. Ilagay ang **Webhook Key** (ang webhook signing secret mula sa Kingdom Funding control panel), at kopyahin ang webhook URL na nakalagay sa ilalim ng provider papunta sa iyong Kingdom Funding settings para maabisuhan ng Kingdom Funding ang B1 tungkol sa mga natapos na transaksyon. I-on ang parehong successful at failed transaction events, para lumabas sa [Failed Gifts](failed-gifts.md) ang mga recurring na handog na tinanggihan.
7. I-click ang **Save**.

Kapag nakakonekta na, makikita ng mga miyembro ang card/bank toggle sa donation page at makakapagbigay sila sa pamamagitan ng credit card o ACH transfer. Maaaring iba ang processing fee ng bank gift kaysa sa card gift; tingnan ang [Bayad sa Kingdom Funding Bank (ACH)](giving-settings.md#kingdom-funding-ach-fees). Kung may handog na lumabas sa Kingdom Funding pero hindi sa B1, gamitin ang [Import Missing Gifts](stripe-import.md) para maidala ito.

## PayPal at Venmo Buttons

Hindi na inaalok ang PayPal sa **Provider** list para sa bagong setup. Ang mga simbahang nakakonekta na sa **PayPal** ay nakakakuha ng **PayPal** at **Venmo** button sa itaas ng card fields sa giving page para sa one-time na handog. Kapag na-click ito ng donor, tinatapos nila ang bayad sa PayPal window, at itinatala ang handog gaya ng ibang online na donasyon. Lumalabas ang Venmo para lamang sa mga donor sa United States sa mga device na itinuturing ng PayPal na karapat-dapat. Gumagamit pa rin ng card fields ang recurring na handog.

## Pag-setup ng Paystack (Africa)

Hindi nagbubukas ang Stripe ng account para sa mga simbahan sa Ghana, Nigeria, Kenya, South Africa, o Côte d'Ivoire. Nagbubukas ang [Paystack](https://paystack.com) para sa kanila, at tumatanggap ito ng lokal na card, **mobile money** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), bank transfer, at USSD -- nagbabayad ang mga donor sa lokal mong currency (GHS, NGN, KES, ZAR, XOF).

1. Magparehistro sa [paystack.com](https://paystack.com) gamit ang sertipiko ng rehistro ng negosyo ng simbahan mo at lokal na bank account, at kumpletuhin ang activation (go-live) review ng Paystack.
2. Sa Paystack Dashboard, buksan ang **Settings → API Keys & Webhooks** at kopyahin ang **Public Key** at **Secret Key** (gamitin ang live keys, hindi ang test keys).
3. Sa B1 Admin, pumunta sa **Settings**, buksan ang seksyong **Giving** at i-click ang edit.
4. Itakda ang **Provider** sa **Paystack**, i-paste ang Public Key at Secret Key, at piliin ang iyong **Currency**.
5. Kopyahin ang **webhook URL** na nakalagay sa ilalim ng provider, bumalik sa Paystack Dashboard (**Settings → API Keys & Webhooks**), at i-paste ito sa **Webhook URL** field. Sa ganitong paraan naitatala ang mga recurring na handog at mobile money na bayad.
6. I-save.

Nagbabayad ang mga donor sa ligtas na Paystack window at maaaring pumili doon ng card, mobile money, o bank transfer. Mga tala:

- **Kailangan ng card ang mga recurring na handog**; hindi awtomatikong masisingil muli ang mobile money, kaya pinapayagan lamang ng Paystack ang one-time na mobile money na handog.
- Maaaring kanselahin mula sa B1 ang mga recurring na handog sa Paystack pero hindi mapapausad o mababago -- kanselahin at gumawa ng bago para baguhin ang halaga.
- Ang mga default ng **Processing Fee** ay sumasalamin sa lokal na card rate ng Paystack para sa iyong currency; i-edit ang mga ito kung iba ang napagkasunduan mong rate.

## Pag-set Up ng PawaPay (Mobile Money) {#pawapay}

Tumatanggap ang [PawaPay](https://pawapay.io) ng **mobile money** sa humigit-kumulang 20 bansa sa Africa sa pamamagitan ng iisang account, kabilang ang M-Pesa, MTN MoMo, Airtel Money, Orange Money at Wave. Ilalagay ng mga donor ang kanilang numero ng telepono sa iyong giving page at aaprubahan ang handog gamit ang kanilang mobile money PIN. Hindi kailangan ng card o bank account. Ang mga network na maaari mong gamitin ay nakadepende sa kung ano ang na-enable ng PawaPay para sa iyong account.

1. Gumawa ng account sa [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Sa test dashboard nila (ang sandbox) ka magsisimula; bubukas ang live dashboard pagkatapos maaprubahan ng PawaPay ang iyong simbahan.
2. Sa B1 Admin, pumunta sa **Settings**, buksan ang seksyong **Giving** at i-click ang edit. Itakda ang **Provider** sa **PawaPay** at kopyahin ang **webhook URL** na nakalagay sa ilalim nito.
3. Sa PawaPay Dashboard, buksan ang **System Configuration → Callback URLs** at i-paste ang address na iyon para sa parehong **deposits** at **refunds**. Hinihingi ito ng PawaPay bago ka nito payagang gumawa ng token.
4. Nasa **System Configuration** pa rin, buksan ang **API Tokens**, gumawa ng token at kopyahin ito. Ipinapakita ito ng PawaPay nang isang beses lamang.
5. Bumalik sa B1 Admin, i-paste ito sa **API Token**, itakda ang **Mode** para tumugma sa dashboard na pinanggalingan nito (**Test (sandbox)** o **Live**), at piliin ang iyong **Currency**.
6. Ilagay ang iyong mga rate ng PawaPay sa ilalim ng **Fees & Statements** kung gusto mong masakop ng mga donor ang bayad.
7. I-save. Sinusuri ng B1 ang token sa PawaPay at sinasabi sa iyo kung hindi ito tinanggap, o kung hindi makatanggap ng napiling currency ang iyong account.

Mga tala:

- **Kapag mag-live na** kailangan ng bagong token mula sa live dashboard, na may callback URL na nakatakda rin doon. Palitan ang **Mode** sa **Live** at i-paste ang bagong token.
- **Hindi available ang recurring na regalo**, dahil kailangang aprubahan ng telepono ng donor ang bawat mobile money na bayad.
- **Isang currency sa bawat pagkakataon.** Makikita ng mga donor ang mga network na tumatanggap ng currency na pinili mo.
- Ang ilang network ay tumatanggap lamang ng buong halaga, at may kani-kaniyang pinakamaliit at pinakamalaking bayad. Sinasabi ito sa donor ng giving form.
- Iwanang naka-off ang **only accept signed requests** sa PawaPay. Hindi pumipirma ng kanilang mga request ang B1, at tatanggi itong mag-save kapag naka-on ito.
- Maaaring tumagal ang **mga refund** na sinimulan sa B1. Kung ibinabalik pa rin ng PawaPay ang pera, magiging **Refunded** ang handog kapag nakumpirma na ito ng PawaPay.

## Mga Susunod na Hakbang

- Tingnan ang anumang field sa **Settings > Giving** sa [Giving Settings Reference](giving-settings.md)
- Gamitin ang [Import Missing Gifts](stripe-import.md) para hilahin ang mga transaksyon ng Stripe o Kingdom Funding papunta sa B1 Admin kung hindi awtomatikong nagsi-sync
- Tingnan ang iyong [Donation Reports](donation-reports.md) para makumpirmang tama ang paglabas ng mga online na donasyon
- Gumawa ng [Giving Statements](giving-statements.md) na kasama ang parehong online at offline na donasyon
