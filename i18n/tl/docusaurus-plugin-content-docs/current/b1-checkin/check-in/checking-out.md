---
title: "Pag-check Out at Kaligtasan ng Bata"
description: "Mag-check out ng mga bata sa manned na B1 Checkin station gamit ang security code o paghahanap ng pamilya, beripikadong sundo, paging sa magulang, reprint ng label, at emergency broadcast."
---

# Pag-check Out at Kaligtasan ng Bata

<div class="article-intro">

Ang check-out ang nagtatapos sa proseso ng check-in ng bata: iprinisenta ng magulang ang security code mula sa kanyang pickup label (o hinahanap ng staff ang pamilya sa pangalan o telepono), bini-verify ng kiosk kung sino ang susundo, at saka naka-check out ang mga bata. May mga kasangkapan din sa kaligtasan ang mga manned station — pag-verify ng mga pinagkakatiwalaang sundo, page-a-parent na mga text, muling pag-print ng mga security label, at emergency broadcast.

</div>

<div class="prereqs">
<h4>Bago Magsimula</h4>

- Available ang check-out sa mga station na nakatakda sa **manned** mode sa admin settings ng kiosk
- Dapat ay na-[check in](./completing-checkin.md) na ngayong araw ang mga bata. Ang karaniwang paraan ay ang naka-print na pickup label na may security code, pero maaari ring hanapin ng staff ang pamilya gamit ang pangalan o telepono
- Para sa paging at emergency broadcast, kailangang may nakakonektang texting provider ang inyong simbahan sa B1 Admin

</div>

## Pagsisimula ng Check-Out

1. Sa isang manned station, i-tap ang **Check Out** sa lookup screen.
2. Ilagay ang 4-na-karakter na **security code** mula sa pickup label ng pamilya. Maaari mo itong i-type, gamitin ang on-screen keypad, o i-scan ang barcode ng label gamit ang USB o Bluetooth scanner — kusang isusumite ang code kapag naipasok na ang lahat ng 4 na karakter.
   - Walang scanner? I-tap ang **Scan** sa ibaba ng code field para gamitin ang camera ng tablet. Itapat ang QR code o barcode ng pickup label sa camera sa window na **Scan pickup code** at awtomatikong maipapasok ang code. Ang likurang camera ang default na gamit; i-tap ang flip button para magpalit ng camera, o i-tap ang **Cancel** para bumalik sa pag-type.
3. Ipinapakita ng kiosk ang mga batang naka-check in sa ilalim ng code na iyon.

### Paghahanap ng Pamilya Nang Walang Code

Kung nawala ng magulang ang pickup label o nag-check in nang hindi nagpi-print nito, maaaring hanapin ng staff ang pamilya sa halip:

1. Sa screen na **Check Out**, i-tap ang **Search by name**.
2. Ilagay ang hindi bababa sa 2 letra ng apelyido ng pamilya at i-tap ang **Search**. Para gumamit ng numero ng telepono, i-tap ang **Use phone number** at maglagay ng hindi bababa sa 4 na digit.
3. I-tap ang isang tao sa resulta. Hahanapin ng kiosk ang lahat ng nasa sambahayan ng taong iyon na naka-check in ngayong araw at hindi pa naka-check out.

Kung walang nasa sambahayan na naka-check in, sasabihin ng kiosk na **No one in this household is checked in right now.** I-tap ang **New search** para subukan muli, o ang **Enter code instead** para bumalik sa code keypad.

Kung mali ang na-type na code, ipapakita ng kiosk ang **No active check-ins match that code. Please try again.** at buburahin ang field; ang problema sa koneksyon ay nagpapakita ng **Couldn't look up that code. Please try again.** Makikita mo ang parehong mensahe, sa pamamagitan man ng code o pangalan, kapag hindi mai-load ng kiosk ang pickup list ng sambahayan o ang isa sa mga bata. Hihinto ito roon para walang makaligtaang may markang **Not Authorized**. Subukang muli, at kung patuloy itong nangyayari, hanapin ang pamilya sa B1 Admin at sundin ang child-safety procedure ng simbahan mo. Ang code keypad ay nag-aalok lamang ng mga karakter na maaaring nasa code (mga digit 2-9 at mga katinig), kaya hindi kailanman magkakaroon ng patinig o 0 o 1 ang code.

:::warning
Nilalaktawan ng paghahanap ng pamilya sa pangalan ang pagtutugma ng security code, kaya sundin ang child-safety procedure ng iyong simbahan, gaya ng pagsuri ng ID o pagkumpirma sa tao laban sa listahan ng pinagkakatiwalaang sundo ng sambahayan, bago mag-check out ng mga bata sa ganitong paraan.
:::

## Pagpili Kung Aling mga Bata ang Ila-check Out

Sa ilalim ng **Checking out**, may checkbox ang bawat bata, at naka-check na ang lahat sa simula. I-uncheck ang sinumang bata na mananatili, halimbawa kapag isang magulang ang susundo sa sanggol habang ang nakatatandang kapatid ay mananatili para sa susunod na serbisyo. Ang mga naka-check na bata lamang ang ila-check out; mananatiling naka-check in ang iba at maaaring i-check out sa ibang pagkakataon gamit ang parehong code.

Kung i-uncheck mo ang lahat, sasabihin ng kiosk ang "Select at least one child to check out." at made-disable ang mga pickup button hanggang may isang batang naka-check.

## Pag-verify Kung Sino ang Susundo

Itinatanong ng check-out screen kung sino ang susundo sa mga bata:

- Ang **mga pinagkakatiwalaang sundo** ng sambahayan ay lumalabas bilang mga card na maaaring i-tap, kasama ang kanilang larawan at relasyon — i-tap ang taong nasa harap mo.
- Lumalabas din sa isang photo grid ang **mga nasa hustong gulang ng sambahayan**.
- Hinahayaan ka ng **Other** na mag-type ng pangalan (hindi bababa sa 2 karakter) ng taong wala sa listahan, pagkatapos ay i-tap ang **Check Out**.

Kung ang pangalang tinype ay tumutugma sa isang taong minarkahang **Not Authorized** para sa sambahayang iyon -- maluwag ang pagtutugma sa malaki/maliit na titik, ayos ng salita, at maliliit na typo -- haharangin ng kiosk ang check-out at magpapakita ng babalang **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* Maaaring piliin ng isang staff ang **Override** para ituloy pa rin; ipapakita ng attendance record ang sundo bilang "OVERRIDE: " kasunod ng tinype na pangalan, para makita pa rin ang eksepsiyon sa hinaharap.

Ang pag-tap sa isang sundo (o pag-ilagay ng pangalan sa ilalim ng **Other** at pag-tap sa **Check Out**) ay nagc-check out sa mga piniling bata. Ang oras ng check-out at pangalan ng sundo ay nakaimbak kasama ng attendance record ng bawat bata, at makikita ito ng staff sa B1 Admin bilang **Checked Out** at **Picked Up By**. Tingnan ang [Check-In Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Ang mga pinagkakatiwalaan at hindi awtorisadong sundo ay pinamamahalaan ng mga staff ng simbahan sa pahina ng bawat tao sa B1 Admin — tingnan ang [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Pag-page sa Magulang

Kailangan mo ba ng magulang habang may serbisyo — kailangang palitan ng diaper, o umiiyak ang bata? Mula sa check-out screen sa isang manned station, maaaring magpadala ang mga staff ng **page**: isang text message sa mga magulang o guardian ng bata sa pamamagitan ng texting provider ng simbahan.

1. Ilagay ang security code ng bata (o hanapin ang pamilya sa pangalan) para lumabas ang check-in nila sa screen.
2. I-tap ang **Page parent**.
3. I-tap ang nakahandang mensahe -- **Please come to Nursery.** (gamit ang pickup room ng bata) o **Please come to check-in.** kapag walang angkop na room -- o mag-type ng **Custom message** at i-tap ang **Send custom message**.
4. Ipapakita ng kiosk ang **Sent to 2 phone(s). 0 skipped.** Hindi isinasama ang mga magulang na nag-opt out sa mga text o walang mobile number. I-tap ang **OK** para isara.

Kung walang texting provider ang simbahan, sasabihin ng kiosk ang **No SMS provider configured -- set one up in B1Admin Texting settings.**

## Muling Pag-print ng mga Label {#reprinting-labels}

Kung nawala o nasira ang isang nametag o pickup label, maaaring i-reprint ng mga staff sa isang manned station ang mga label ng pamilya mula sa check-out screen: ilagay ang security code (o hanapin ang pamilya sa pangalan), pagkatapos i-tap ang **Reprint labels**. Ginagamit ng reprint ang parehong printer, label template, at security code tulad ng orihinal na check-in, at kukumpirmahin ito ng kiosk gamit ang **Labels sent to printer**. Kung hindi nagpi-print ng label ang mga grupo ng pamilya, sasabihin nitong **No labels to print.**

Kapag hinanap mo ang pamilya sa pangalan at magkakaiba ang oras ng check-in ng mga bata, pinapanatili ng bawat label ang code mula sa sarili nitong check-in. Naka-off ang **Reprint labels** kapag may check-in sa screen na walang 4-character na security code.

## Emergency Broadcast {#emergency-broadcast}

Sa oras ng emergency, maaaring mag-text ang mga staff sa mga guardian ng **bawat batang naka-check in** para sa kasalukuyang serbisyo nang sabay-sabay:

1. Buksan ang [Admin Settings](../getting-started/admin-settings.md) ng kiosk (7 mabilis na tap sa logo sa header, kasama ang PIN kung may nakatakda).
2. I-tap ang **Emergency broadcast**. Gumagana ang opsyong ito sa alinmang station, hindi lamang sa manned.
3. I-tap ang **service** na paglalabasan ng broadcast. Ang kasalukuyang serbisyo ng kiosk ang nakapili na; mapupunta ang mensahe sa mga guardian ng lahat ng naka-check in sa serbisyong iyon ngayong araw.
4. I-type ang **Message** (hindi bababa sa 2 karakter), pagkatapos i-type ang **EMERGENCY** sa field na **Type EMERGENCY to confirm** -- mananatiling disabled ang **Send broadcast** na button hangga't hindi mo ito nagagawa.
5. Ipapakita ng kiosk ang **Sent to 42 phone(s). 3 skipped.** -- ang skipped ay nangangahulugang nag-opt out sa mga text o walang mobile number sa talaan. I-tap ang **OK** para isara.

:::warning
Napupunta ang broadcast sa bawat sambahayang naka-check in para sa napiling serbisyo. Gamitin ito para lamang sa tunay na mga emergency — paglikas, lockdown, matinding panahon.
:::

## Mga Kaugnay na Artikulo

- [Pagkumpleto ng Check-In](./completing-checkin.md) — kung saan nanggagaling ang mga security code at pickup label
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) — pag-configure ng mga kapasidad, ratio, mga sundo, at ng kinakailangang texting provider
- [Pag-setup ng Printer](../getting-started/printer-setup.md) — configuration ng label printer
- [Admin Settings at Kiosk PIN](../getting-started/admin-settings.md) — pag-on ng manned station mode
