---
title: "Pagbibigay ng Donasyon sa B1.church Member Portal"
sidebar_label: "Pagbibigay ng Donasyon"
description: "Magbigay ng isahan o paulit-ulit na regalo sa iyong simbahan sa pamamagitan ng B1.church, may account man o wala, at suriin ang iyong kasaysayan ng pagbibigay pagkatapos."
---

# Pagbibigay ng Donasyon

<div class="article-intro">

May dalawang paraan para magbigay ng donasyon sa pamamagitan ng site ng B1.church ng iyong simbahan: ang pampublikong donate page (hindi kailangan ng login) at ang donate page ng miyembro (kailangan ng login). Parehong gumagamit ng ligtas na donation form mula sa payment provider ng iyong simbahan (karamihan ng simbahan ay gumagamit ng Stripe).

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Para sa mga pampublikong donasyon, hindi kailangan ng account -- bisitahin lamang ang pahinang **Donate** ng iyong simbahan.
- Para sa mga donasyon ng miyembro na may pagsubaybay sa kasaysayan at mga naka-save na paraan ng pagbabayad, [mag-log in](../getting-started/logging-in.md) muna sa iyong account.

</div>

## Pampublikong Donate Page (Hindi Kailangan ng Login) {#public-donation-page-no-login-required}

Sinuman ay maaaring magbigay ng donasyon nang hindi gumagawa ng account:

1. Pumunta sa pahinang **Donate** ng iyong simbahan.
2. Ipinapakita ang donation form sa kaliwang bahagi ng pahina. Kung nasa Stripe ang simbahan mo, piliin muna kung paano ka magbabayad: **Credit/Debit Card** o **Bank Account (ACH)** (**Bank Account (PAD)** para sa mga simbahan sa Canada). Pagkatapos, piliin ang **Make a Donation** para sa isahang regalo, o **Make a Recurring Donation** para magbigay ayon sa iskedyul, at piliin ang **Frequency** (**Weekly**, **Bi-Weekly**, **Monthly**, **Quarterly**, o **Annually**) at **Start Date**. Isahan lamang ang mga regalo sa bank account, kaya nawawala ang mga button na iyon kapag pumili ka ng bank account.
3. Ilagay ang iyong **First Name**, **Last Name**, at **Email**, at kumpletuhin ang check na **I'm not a robot**. Para sa regalong card, ilagay ang detalye ng iyong card; para sa bank account, mag-sign in ka sa iyong bangko sa pamamagitan ng Stripe para ikonekta ito ("You'll log in to your bank to authorize the connection. Your credentials are never shared.").
4. Sa ilalim ng **Funds**, maglagay ng **Amount** at piliin ang **Fund**. Kung nagdagdag ang simbahan mo ng description para sa pondo, lalabas ito sa ilalim nito. I-click ang **Add More** para hatiin ang iyong regalo sa ilang pondo, at ang pulang remove icon para alisin ang isang pondo.
5. Opsyonal na magdagdag ng **Memo (optional)**. Kung hinahayaan ng simbahan mo ang mga donor na sagutin ang gastos sa pagproseso, lagyan ng check ang "I'll generously add" ang bayad "to cover the transaction fees so you can keep 100% of my donation." Nag-a-update ang **Total Donation Amount** sa ibaba. Ang ilang simbahan ay awtomatikong nagdadagdag ng bayad sa halip at nagpapakita ng "Transaction fees of" ang halaga "are applied."
6. I-click ang **Donate** para makumpleto ang iyong donasyon. Papalitan ng berdeng mensaheng "Thank you for your donation!" ang form.

Para sa isahang regalong card na hindi bababa sa $0.50, maaaring lumitaw ang button na **Apple Pay** o **Google Pay** sa itaas ng mga field ng card kapag sinusuportahan ito ng device mo, kasunod ang **Or pay with** at ang karaniwang mga field.

Para magbigay nang hindi ipinapakita ang iyong pangalan sa regalo, lagyan ng check ang **Give anonymously (one-time gifts only)**. Mawawala ang mga field ng pangalan at ang opsyon ng paulit-ulit na regalo.

Sa kanang bahagi ng pahina, sa ilalim ng **Manage Donations**, makikita mo ang link na **Instructions for ACH Payment** kung mas gusto mong magbigay sa pamamagitan ng bank transfer. May button ding **Login** (at link na **Login to manage existing donations** sa ilalim ng form) kung gusto mong mag-sign in para ma-access ang karagdagang feature gaya ng kasaysayan ng donasyon.

Ipinapakita ng screen na **Giving** sa member portal (`/mobile/donate`) ang parehong form kapag naka-sign out ka, may heading na "Support" your church, at sa ilalim nito ang "Already have an account? **Sign in to manage recurring gifts and view history.**" Kung hindi pa nakakonekta ng simbahan mo ang anumang payment provider, ang mensaheng "Giving is not yet set up for this church" ang makikita ng mga bisitang naka-sign out.

:::tip
Kung naka-log in ka na kapag binisita mo ang pampublikong donate page, awtomatiko kang ire-redirect sa donate page ng miyembro kung saan may access ka sa buo mong kasaysayan ng pagbibigay at mga naka-save na paraan ng pagbabayad. Kung sumunod ka sa isang giving link, agad bubukas ang donation form, na may **Recurring** na nakapili na kapag hiningi ito ng link.
:::

## Mga Giving Link at QR Code

Maaaring magbahagi ang simbahan mo ng link o QR code na magbubukas sa giving page na may napiling pondo at halaga na, o may nakapiling **Recurring** para sa appeal na "give monthly." Kapag itinatakda ng link ang pondo, nakakandado ang ibang pondo at nakatago ang **Add More**; kapag itinatakda nito ang halaga, nakakandado rin ang field na **Amount** -- kaya eksakto ang ibibigay mo sa hinihingi ng appeal. Maaari ka pa ring lumipat sa pagitan ng isahan at paulit-ulit na regalo. Ang mga naka-sign in na miyembro ay didiretso sa Give form na dala ang pagpipiliang recurring; ang pondo at halagang galing sa link ay para lamang sa guest form.

## Donate Page ng Miyembro (Naka-log In) {#member-donation-page-logged-in}

Kapag naka-log in ka, ang pahinang **Giving** sa member portal ay nagpapakita ng button na **Give** at button na **Print Statement** sa itaas, kasunod ng mga seksyong ito:

- **This year** (may pamagat na kasalukuyang taon) -- Ang kabuuan ng iyong pagbibigay ngayong taon at bilang ng mga regalo, kasama ang link na **All history**. Tingnan ang [Kasaysayan ng Donasyon](./donation-history.md) para sa mga detalye.
- **Recurring** -- Ang iyong mga nakaiskedyul na regalo, kasama ang link na **Manage**.
- **Recent Activity** -- Ang iyong huling tatlong regalo, kasama ang link na **Repeat last gift** na nagbubukas ng donation form.
- **Payment methods** -- Ang iyong mga naka-save na card at bank account (kasama ang expiry nito, o ang email para sa PayPal account), kasama ang link na **Manage** para magdagdag ng card o bank account at mag-edit o mag-alis ng mga naka-save. "No saved payment methods." hanggang may maidagdag ka.
- Isang campaign progress card, kung may aktibong campaign ang iyong simbahan -- tingnan ang [Campaign Pledges](#campaign-pledges) sa ibaba.

Lalabas lamang ang **Repeat last gift** kapag nakapagbigay ka na kahit isang beses, at ang button na **Give** kapag tumatanggap ng online na regalo ang iyong simbahan.

Para magbigay:

1. Buksan ang pahinang giving mula sa tab na **Donate** ng iyong simbahan, mula sa button na **Give** sa seksyong **Giving** ng iyong [Home dashboard](../getting-started/navigating.md#home), o mula sa **History** sa seksyong **Giving** ng iyong [Me page](../getting-started/me-page.md). Sa pahinang Giving, i-tap ang **Give** para buksan ang donation form.
2. Nakapili na ang **Make a Donation** (isahan) kapag nagbukas ang form; i-tap ang **Make a Recurring Donation** para magbigay ayon sa iskedyul, pagkatapos piliin ang **Start Date** at **Frequency**. Kapag in-tap mo muli ang napiling pagpipilian, titiklop ang form.
3. Pumili ng paraan ng pagbabayad. Inililista ng dropdown na **Method** ang iyong mga naka-save na card at bank account (halimbawa "Visa ****4242"). Kung wala ka pang anuman, lalabas sa halip ang mga field ng card sa ilalim ng **Enter card details** -- sa Stripe, awtomatikong nase-save ang card sa iyong account, kaya nasa dropdown na ito sa susunod; para magbayad mula sa bank account sa Stripe, idagdag muna ito sa ilalim ng **Payment methods** (tingnan ang [Pamamahala ng Mga Paraan ng Pagbabayad](./donation-history.md#managing-payment-methods)). Ang mga simbahang nasa Paystack o Kingdom Funding ay may **Enter new card** din sa dropdown, checkbox na **Save this card for future donations**, at button na **Use a saved payment method instead**.
4. Sa ilalim ng **Fund**, piliin ang pondong gusto mong pagbigyan at ilagay ang **Amount** (hindi bababa sa $0.50); i-click ang **Add More** para magbigay sa higit sa isang pondo. Lumalabas sa ilalim nito ang maikling paglalarawan ng pondo kapag nagdagdag ang simbahan ng isa. Ipinapakita ng listahan ang mga pondong inaalok ng iyong simbahan sa mga donor lamang, kahit staff ka na nakakakita ng ibang pondo sa B1 Admin. Magdagdag ng **Memo (optional)** kung gusto mo, at lagyan ng check ang kahon para sagutin ang transaction fee kapag inaalok ito ng simbahan.
5. I-click ang **Preview Donation**. Nakalista sa **Donation Preview** ang iyong pangalan, paraan ng pagbabayad, uri ng donasyon, petsa (o petsa ng pagsisimula at dalas para sa paulit-ulit na regalo), iyong memo, bawat pondo at halaga, ang transaction fee kung sinasagot mo ito, at ang kabuuan. I-click ang **Donate** para makumpleto ito, o ang **Cancel** para bumalik at baguhin ang isang bagay. Para tuluyang umalis sa form, i-tap ang **Back to Giving**.

Pagkatapos maproseso ang iyong donasyon, lalabas ang "Thank you for your donation." (o "Recurring donation created. Thank you for your donation.") sa loob ng ilang segundo, at lilitaw ang iyong donasyon sa iyong [kasaysayan ng donasyon](./donation-history.md). Ang mga simbahang nasa PayPal ay nagpapakita rin ng mga button na **PayPal** para sa isahang regalo dito; pagkatapos mag-approve sa PayPal, piliin ang **Donate** para tapusin.

Kung wala pang nagawang pondo ang simbahan mo, sinasabi ng form na "No donation funds have been configured for this church. Please contact your administrator."

:::info
Kung ang mga donasyong ibinigay mo ay naitala sa higit sa isang currency, iko-convert sa currency ng iyong simbahan ang iyong kabuuan para sa taon at ang kabuuan sa History, na may tala sa ilalim na **Converted at current exchange rates**. Ipinapakita pa rin ng mga indibidwal na donasyon sa iyong kasaysayan ang orihinal nilang currency.
:::

## Mga Paraan ng Pagbabayad {#payment-methods}

Ligtas na pinoproseso ang mga donasyon ng payment provider na ikinonekta ng iyong simbahan. Ang maaari mong bayaran ay nakadepende sa provider na iyon:

- **Stripe** -- credit o debit card (kasama ang Apple Pay at Google Pay para sa isahang regalo), o bank account (ACH sa US, pre-authorized debit sa Canada).
- **Kingdom Funding** -- credit o debit card, o bank account (ACH), pinipili gamit ang toggle na **Card** / **Bank (ACH)**. Maaaring magtakda ang iyong simbahan ng ibang processing fee para sa bank gift, kaya nag-iiba ang fee na iniaalok na saklawin sa tuwing lumilipat ka sa pagitan ng **Card** at **Bank (ACH)**.
- **Paystack** (mga simbahan sa Africa) -- lokal na card, mobile money, at bank transfer, sa lokal mong currency; natatapos ang bayad sa isang ligtas na window ng Paystack.
- **PawaPay** (mobile money sa Africa) -- piliin ang iyong **Mobile money network**, ilagay ang iyong **Mobile money phone number**, at aprubahan ang regalo gamit ang iyong PIN sa telepono na iyon. Tingnan ang [Giving with Mobile Money](#mobile-money).
- **PayPal at Venmo** -- ipinapakita ng mga simbahang dati nang may PayPal setup ang mga button na **PayPal** at **Venmo** sa itaas ng mga field ng card para sa isahang regalo. Gumagamit ng mga field ng card ang paulit-ulit na regalo.

Kapag naka-log in ka, maaaring i-save ang iyong mga paraan ng pagbabayad para sa susunod na paggamit, para mas mabilis magbigay sa susunod.

### Pagbibigay gamit ang Mobile Money {#mobile-money}

Kapag gumagamit ng PawaPay ang iyong simbahan, humihingi ang giving form ng **Mobile money network** at **Mobile money phone number** sa halip na card:

1. Piliin ang iyong network at ilagay ang iyong numero sa paraang karaniwan mong sinasabi, may o walang country code.
2. Kailangan ng ilang network ng isang beses na code muna. Sinasabi ng form kung ano ang idi-dial, at ilalagay mo ang code sa ilalim ng **Code from your network**.
3. I-click ang **Donate**. Lalabas ang **Approve the payment**, at hihingi ang iyong telepono ng iyong mobile money PIN. Sa Wave, i-click ang **Open Wave** at aprubahan doon.
4. Panatilihing bukas ang pahina hanggang lumabas ang "Thank you for your donation."

Kung i-click mo ang **Stop waiting** at pagkatapos ay aaprubahan ang bayad, pindutin muli ang donate button gamit ang parehong detalye. Gagamitin ang bayad na nagawa mo na, at hindi ka na sisingilin nang dalawang beses. Isang beses lamang ang mga regalong mobile money.

:::info Pagbibigay sa pamamagitan ng bank account nang hindi nag-sign in
Kung magbibigay ka bilang bisita (nang walang login) sa pamamagitan ng bank account, kailangang ma-verify agad ang account sa pamamagitan ng pag-sign in sa iyong bangko. Kung hindi ito maaaring i-verify, makikita mo ang "This bank account couldn't be verified instantly. Please give by card, or sign in and add the bank account under your giving profile." Ang mga bank account na nangangailangan ng ilang araw para ma-verify ay maaari lamang idagdag pagkatapos mong mag-sign in.
:::

:::warning
Kung hindi matuloy ang iyong donasyon, i-double-check ang iyong detalye sa pagbabayad at subukan muli. Kung magpapatuloy ang problema, makipag-ugnayan sa opisina ng iyong simbahan para sa tulong.
:::

## Campaign Pledges {#campaign-pledges}

Kapag nagpapatakbo ang simbahan mo ng giving campaign, may lalabas na campaign card sa pahinang Giving (at sa pampublikong donate page). Ipinapakita nito ang pangalan, petsa, at paglalarawan ng campaign, progress bar na may porsyentong naabot, at "*amount* given of *goal* goal • *amount* pledged".

Kung pinapayagan ng simbahan mo ang mga pledge, makikita rin ng mga naka-sign in na miyembro ang button na **Make a Pledge**:

1. I-tap ang **Make a Pledge**. Ipinapaliwanag ng dialog na "Pledge an amount you intend to give toward this campaign."
2. Ilagay ang iyong **Pledge Amount** at i-tap ang **Save** (o **Cancel**).

Pagkatapos, ipinapakita ng card ang "You pledged" at ang halagang iyon, kung magkano na ang naibigay mo mula rito, at isang status -- **Not started**, **In progress**, **Fulfilled**, o **Beyond pledged**. I-tap ang **Update Pledge** para baguhin ang halaga. Pahayag ng intensyon ang mga pledge; nabibilang ang mga regalong ibibigay mo sa pondo ng campaign tungo sa mga ito habang nagbibigay ka.

## Mga Susunod na Hakbang {#next-steps}

- [Kasaysayan ng Donasyon](./donation-history.md) -- Tingnan ang iyong mga nakaraang donasyon at mag-print ng giving statement
