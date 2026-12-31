---
title: "Pag-check Out at Kaligtasan ng Bata"
description: "Mag-check out ng mga bata sa isang Assisted Check-in o Checkout station ng B1 Checkin gamit ang security code, mga beripikadong sundo, kumpirmasyon ng pickup, at reprint ng label."
---

# Pag-check Out at Kaligtasan ng Bata

<div class="article-intro">

Isinasara ng check-out ang siklo ng check-in ng bata: ipinapakita ng magulang ang security code mula sa kanilang pickup label (o hinahanap ng staff ang pamilya ayon sa pangalan o telepono), bini-verify ng kiosk kung sino ang susundo, at naka-check out ang mga bata pagkatapos ng huling kumpirmasyon. May kakayahan ding i-verify ng mga check-out station ang mga pinagkakatiwalaang sundo at mag-reprint ng security label. Ang pagpapadala ng page sa magulang at ang emergency broadcast ay ipinapadala mula sa [Live Check-in](../../b1-admin/attendance/live-check-in.md) sa B1 Admin.

</div>

<div class="prereqs">
<h4>Bago Magsimula</h4>

- Available ang check-out sa mga station na nakatakda sa **Assisted Check-in** o **Checkout** mode sa kiosk [Admin Settings](../getting-started/admin-settings.md#self-service-and-manned-stations)
- Dapat ay na-[check in](./completing-checkin.md) na ngayong araw ang mga bata, o sa loob ng nakaraang 12 oras para sa event na lumalampas sa hatinggabi. Ang karaniwang paraan ay ang naka-print na pickup label na may security code, pero maaari ring hanapin ng staff ang pamilya gamit ang pangalan o telepono

</div>

## Pagsisimula ng Check-Out

1. Sa isang Assisted Check-in station, i-tap ang **Check out** sa lookup screen. Awtomatikong bukas na ang isang Checkout station sa **Check Out** keypad.
2. Ilagay ang 4-na-karakter na **security code** mula sa pickup label ng pamilya. Maaari mo itong i-type, gamitin ang on-screen keypad, o i-scan ang barcode ng label gamit ang USB o Bluetooth scanner — kusang isusumite ang code kapag naipasok na ang lahat ng 4 na karakter.
   - Walang scanner? I-tap ang **Scan** sa ibaba ng code field para gamitin ang camera ng tablet sa halip. Itapat ang QR code o barcode ng pickup label sa camera sa window na **Scan pickup code**, at awtomatikong ilalagay ang code. Ginagamit ang camera na pinili sa ilalim ng **Scanner camera** sa Admin Settings (ang front camera maliban kung binago mo ito); i-tap ang flip button para magpalit ng camera, o i-tap ang **Cancel** para bumalik sa pag-type.
3. Ipinapakita ng kiosk ang mga batang naka-check in sa ilalim ng code na iyon.

### Paghahanap ng Pamilya Nang Walang Code

Kung nawala ng magulang ang pickup label o nag-check in nang hindi nagpi-print nito, maaaring hanapin ng staff ang pamilya sa halip:

1. Sa screen na **Check Out**, i-tap ang **Search by name**.
2. Ilagay ang hindi bababa sa 2 letra ng apelyido ng pamilya at i-tap ang **Search**. Para gumamit ng numero ng telepono, i-tap ang **Use phone number** at maglagay ng hindi bababa sa 4 na digit.
3. I-tap ang isang tao sa resulta. Hahanapin ng kiosk ang lahat ng nasa sambahayan ng taong iyon na naka-check in at hindi pa naka-check out.

Kung walang nasa sambahayan na naka-check in, sasabihin ng kiosk na **No one in this household is checked in right now.** I-tap ang **New search** para subukan muli, o ang **Enter code instead** para bumalik sa code keypad.

Kung mali ang na-type na code, ipapakita ng kiosk ang **No active check-ins match that code. Please try again.** at buburahin ang field; ang problema sa koneksyon ay nagpapakita ng **Couldn't look up that code. Please try again.** Makikita mo ang parehong mensahe, sa pamamagitan man ng code o pangalan, kapag hindi mai-load ng kiosk ang pickup list ng sambahayan o ang isa sa mga bata. Hihinto ito roon para walang makaligtaang may markang **Not Authorized**. Subukang muli, at kung patuloy itong nangyayari, hanapin ang pamilya sa B1 Admin at sundin ang child-safety procedure ng simbahan mo. Ang code keypad ay nag-aalok lamang ng mga karakter na maaaring nasa code (mga digit 2-9 at mga katinig), kaya hindi kailanman magkakaroon ng patinig o 0 o 1 ang code.

:::warning
Nilalaktawan ng paghahanap ng pamilya sa pangalan ang pagtutugma ng security code, kaya sundin ang child-safety procedure ng iyong simbahan, gaya ng pagsuri ng ID o pagkumpirma sa tao laban sa listahan ng pinagkakatiwalaang sundo ng sambahayan, bago mag-check out ng mga bata sa ganitong paraan.
:::

## Pagpili Kung Aling mga Bata ang Ila-check Out

Sa ilalim ng **Checking out**, may checkbox ang bawat bata, at naka-check na ang lahat sa simula. I-uncheck ang sinumang bata na mananatili, halimbawa kapag isang magulang ang susundo sa sanggol habang ang nakatatandang kapatid ay mananatili para sa susunod na serbisyo. Ang mga naka-check na bata lamang ang ila-check out; mananatiling naka-check in ang iba at maaaring i-check out sa ibang pagkakataon gamit ang parehong code.

Kung i-uncheck mo ang lahat, sasabihin ng kiosk ang "Select at least one child to check out." at made-disable ang mga pickup button at ang **Reprint labels** hanggang may isang batang naka-check.

## Pag-verify Kung Sino ang Susundo {#verifying-who-is-picking-up}

Itinatanong ng check-out screen kung sino ang susundo sa mga bata:

- Ang **mga pinagkakatiwalaang sundo** ng sambahayan ay lumalabas bilang mga card na maaaring i-tap, kasama ang kanilang larawan at relasyon — i-tap ang taong nasa harap mo.
- Lumalabas din sa isang photo grid ang **mga nasa hustong gulang ng sambahayan**.
- Ang mga taong minarkahang **Not Authorized** ay hindi kailanman inaalok sa alinmang listahan.
- Hinahayaan ka ng **Other** na mag-type ng pangalan (hindi bababa sa 2 karakter) ng taong wala sa listahan, pagkatapos ay i-tap ang **Check Out**.

Kung ang pangalang tinype ay tumutugma sa isang taong minarkahang **Not Authorized** para sa sambahayang iyon -- maluwag ang pagtutugma sa malaki/maliit na titik, ayos ng salita, at maliliit na typo, at gumagana sa anumang alpabeto basta parehong nakasulat sa iisang alpabeto ang dalawang pangalan -- haharangin ng kiosk ang check-out at magpapakita ng babalang **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* Maaaring piliin ng staff ang **Override** para ituloy pa rin. Maaaring lumabas ang parehong babala pagkatapos mong i-tap ang **Confirm checkout**, dahil muling sinusuri ng B1 ang kasalukuyang pickup list ng household sa puntong iyon. Nahuhuli nito ang taong minarkahan ng staff bilang **Not Authorized** pagkatapos mag-load ng pamilya sa kiosk. Ipinapakita ng attendance record ng isang override ang sundo bilang "OVERRIDE: " kasunod ng tinype na pangalan at ang ID ng station o staff account na nagtala nito, para makita pa rin ang eksepsiyon sa hinaharap. Hindi matukoy ng shared station kung aling boluntaryo ang gumamit nito, kaya sundin ang pamamaraan ng iyong simbahan sa pagtala kung sino ang nag-apruba ng override.

Ang pag-tap sa isang sundo (o pag-ilagay ng pangalan sa ilalim ng **Other** at pag-tap sa **Check Out**) ay nagbubukas ng **Confirm pickup**, na naglilista ng mga piniling bata at *Picking up — Name* (*Override • Picking up — Name* pagkatapos ng override). Itugma ang mga pangalan sa taong nasa harapan mo, pagkatapos i-tap ang **Confirm checkout**, o **Cancel** para bumalik. Ipinapakita ng kiosk ang **Checked out successfully** at bumabalik sa start screen nito: ang lookup screen sa Assisted Check-in station, o ang code keypad sa Checkout station. Ang oras ng check-out at pangalan ng sundo ay nakaimbak kasama ng attendance record ng bawat bata, at makikita ito ng staff sa B1 Admin bilang **Checked Out** at **Picked Up By**. Tingnan ang [Check-In Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Ang mga pinagkakatiwalaan at hindi awtorisadong sundo ay pinamamahalaan ng mga staff ng simbahan sa pahina ng bawat tao sa B1 Admin — tingnan ang [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Pag-page sa Magulang {#paging-a-parent}

Kailangan ng magulang habang may serbisyo -- palitan ang diaper, o umiiyak na bata? Wala na sa kiosk ang paging. Ang staff na may **Edit Attendance** ay nagpapadala ng page mula sa [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) sa B1 Admin: hanapin ang bata sa isang kuwarto o sa ilalim ng **Recent families**, i-click ang **Page parent**, i-type ang mensahe, at i-click ang **Send page**.

## Muling Pag-print ng mga Label {#reprinting-labels}

Kung nawala o nasira ang isang nametag o pickup label, maaaring i-reprint ng staff sa isang Assisted Check-in o Checkout station ang mga label ng pamilya mula sa check-out screen: ilagay ang security code (o hanapin ang pamilya ayon sa pangalan), tiyaking naka-check ang mga batang kailangan ng label, pagkatapos i-tap ang **Reprint labels**. Ang mga label ng mga naka-check na bata lamang ang ire-reprint. Ginagamit ng reprint ang parehong printer, label template, at security code tulad ng orihinal na check-in, at kukumpirmahin ito ng kiosk gamit ang **Labels sent to printer**. Hindi nito ina-check out ang sinuman.

Pagkatapos [ilipat ng staff ang bata sa ibang kuwarto](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) sa Live Check-in, i-reprint ang mga label ng bata sa ganitong paraan para ipakita ng nametag ang bagong kuwarto. Kung hindi nagpi-print ng label ang mga grupo ng pamilya, sasabihin nitong **No labels to print.**

Kapag hinanap mo ang pamilya ayon sa pangalan at magkakaiba ang oras ng check-in ng mga bata, pinapanatili ng bawat label ang code mula sa sarili nitong check-in. Naka-off ang **Reprint labels** kapag may alinmang napiling check-in na walang 4-character na security code.

Kung hindi maipadala ang mga label, nag-aalok ang window na **Labels need attention** ng **Retry printing** o **Continue without printing**.

## Emergency Broadcast {#emergency-broadcast}

Ang emergency broadcast, na nagte-text sa mga adult ng bawat sambahayang naka-check in sa isang serbisyo, ay inilipat mula sa Admin Settings ng kiosk patungo sa [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) sa B1 Admin. Panatilihing bukas ang B1 Admin sa telepono o computer sa check-in desk para mabilis itong maabot ng staff. Ang parehong pahina ay may [evacuation roster](../../b1-admin/attendance/live-check-in.md#evacuation-roster) na maaari mong i-freeze at i-print.

## Mga Kaugnay na Artikulo

- [Pagkumpleto ng Check-In](./completing-checkin.md) — kung saan nanggagaling ang mga security code at pickup label
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) — pag-configure ng mga kapasidad, ratio, mga sundo, at ng kinakailangang texting provider
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — pagtawag sa mga magulang, emergency broadcast, at pickup history sa B1 Admin
- [Pag-setup ng Printer](../getting-started/printer-setup.md) — configuration ng label printer
- [Admin Settings at Kiosk PIN](../getting-started/admin-settings.md) — pagpili ng Assisted Check-in o Checkout station mode
