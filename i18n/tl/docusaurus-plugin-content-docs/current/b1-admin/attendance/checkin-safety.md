---
title: "Kaligtasan sa Check-In"
description: "I-configure sa B1 Admin ang kaligtasan ng bata: kapasidad ng silid, ratio ng volunteer, listahan ng sumusundo, text sa magulang, at emergency broadcast para sa check-in."
---

# Kaligtasan sa Check-In

<div class="article-intro">

May kasamang mga kontrol sa kaligtasan ng mga bata ang B1 para sa check-in: limitasyon sa kapasidad ng silid at ratio ng volunteer sa bata, gabay sa edad at grade sa kiosk, mga uri ng check-in na nagbubukod sa miyembro, bisita, at volunteer, at isang listahan ng mapagkakatiwalaang sumusundo para sa bawat sambahayan na bine-verify sa check-out. Tinatalakay ng pahinang ito kung paano i-configure ang bawat tampok pangkaligtasan sa B1 Admin.

</div>

<div class="prereqs">
<h4>Bago Magsimula</h4>

- I-set up ang inyong [attendance structure](setup.md) at [mga check-in kiosk](check-in.md)
- Ang mga silid ay [mga grupo](../groups/creating-groups.md) na naka-link sa mga oras ng serbisyo — nasa grupo ang mga setting pangkaligtasan sa ibaba
- Ang page-a-parent at emergency broadcast ay nangangailangan ng nakakonektang texting provider ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md), o Mutual Ministry)

</div>

## Kapasidad ng Silid at Pagsasara ng Silid {#room-capacity-and-closing-a-room}

Maaaring magpatupad ng sariling limitasyon ang bawat check-in room (grupo). Buksan ang grupo, i-click ang **Edit** para i-edit ang mga setting nito, at hanapin ang seksyong **Check-In Capacity**:

- **Capacity** -- Ang pinakamaraming taong maaaring naka-check in sa silid na ito nang sabay-sabay. Kapag puno na ang silid, hinaharangan ang check-in dito at pinangangalanan ng kiosk ang punong silid. Minamarkahan din ng room picker ng kiosk ang bawat silid bilang **Open** o **Full**, at nire-refresh ito tuwing 30 segundo.
- **Guest Capacity** -- Opsyonal na hiwalay na limitasyon sa dami ng bisitang kayang tanggapin ng silid.
- **Closed for Check-In** -- Itakda sa **Yes** para agad na ihinto ang lahat ng check-in sa silid na ito (halimbawa, kapag kanselado ang klase o hindi magagamit ang silid). Gumagana pa rin ang mga check-out.

## Mga Ratio ng Volunteer {#volunteer-ratios}

Ang parehong seksyong **Check-In Capacity** sa grupo ay may kasamang mga patakaran sa staffing:

- **Children per Volunteer** -- Ang pinakamaraming batang maaaring bantayan ng bawat naka-check in na volunteer (hal. ang 5 ay nangangahulugang isang volunteer sa bawat limang bata).
- **Minimum Volunteers** -- Ang pinakamaliit na bilang ng volunteer na dapat naka-check in bago makapag-check in ang mga bata sa silid.

Nabibilang ang mga volunteer sa mga patakarang ito kapag nag-check in sila gamit ang uri na **Volunteer** sa kiosk (tingnan ang [Mga Uri ng Check-In](#check-in-types) sa ibaba).

### Pagpili sa Warn o Block {#choosing-warn-vs-block}

Ang higpit ng pagpapatupad ng mga ratio ay isang setting para sa buong simbahan:

1. Sa B1 Admin, pumunta sa **Settings** at buksan ang seksyong **Check-In**.
2. I-set ang **Volunteer Ratio Enforcement**:
   - **Warn (allow with confirmation)** -- Nagpapakita ang kiosk ng babala kapag sobra na ang ratio ng silid o kulang ito sa minimum na volunteer, at maaaring kumpirmahin ng staff na magpatuloy pa rin. Ito ang default.
   - **Block (prevent check-in)** -- Tatanggihan ang check-in sa silid hangga't hindi sapat ang mga naka-check in na volunteer.

:::info
Ang Capacity at Closed for Check-In ay palaging mahigpit na limitasyon — ang pagpili ng warn/block ay para lamang sa mga ratio ng volunteer.
:::

## Mga Uri ng Check-In {#check-in-types}

Itinatala ng bawat check-in kung ang tao ay **Member**, **Guest**, o **Volunteer**. Pinipili ang uri gamit ang mga chip sa household screen ng kiosk (ang Member ang default); sa isang [Assisted Check-in station](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations), ang volunteer na nagpapatakbo ng kiosk ang pumipili nito. Kung mali ang napiling uri, maaaring itama ito ng staff habang may serbisyo mula sa [Live Check-in](live-check-in.md#correcting-a-check-in-type). Nakakaapekto ang mga uri sa mga patakarang pangkaligtasan — ang mga volunteer ang nagbibigay ng saklaw sa ratio, at ang mga bisita ay nabibilang sa Guest Capacity ng silid.

## Gabay sa Edad at Grade ng Silid {#age-and-grade-room-guidance}

Maaari kayong magtakda ng saklaw ng edad o grade sa bawat silid para magabayan ng kiosk ang mga pamilya sa angkop na silid:

- Sa mga setting ng grupo, gamitin ang seksyong **Age & Grade** para itakda ang minimum/maximum na edad (taon at buwan) at/o grade para sa silid.
- Sa kiosk, naka-highlight ang mga silid na akma sa bata at malabo ang mga hindi. Maaari pa ring piliin ang malabong silid kung may kumpirmasyon ng staff — hindi kailanman ganap na humaharang ang gabay na ito. Minamarkahan ng kiosk ang bawat silid bilang **Eligible**, **Outside age range**, o **Closed**; tingnan ang [Age and Grade Guidance](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

Nagpapalit ang mga grade sa **grade promotion date** ng inyong simbahan:

1. Sa B1 Admin, pumunta sa **Settings** at buksan ang seksyong **Grade Promotion**.
2. Itakda ang buwan at araw kung kailan nagpo-promote ng mga estudyante ang inyong simbahan (halimbawa, Agosto 1). Kinakalkula ang mga edad at grade sa kiosk batay sa pinakahuling promotion date.

## Mga Mapagkakatiwalaan at Hindi Awtorisadong Sumusundo {#trusted-and-not-authorized-pickup-people}

Maaaring magkaroon ang bawat sambahayan ng listahan ng mga taong pinapayagan — o hindi pinapayagan — na sumundo sa mga anak nito.

1. Buksan ang pahina ng isang tao sa **People** at hanapin ang card na **Pickup**.
2. I-click ang **Add**. Maghanap ng kasalukuyang tao, o magdagdag ng taong wala pa sa sistema sa pamamagitan ng paglalagay ng kanyang **Name**, **Relationship**, at larawan.
3. Itakda ang **Status**:
   - **Trusted** -- Sa check-out, lalabas ang taong ito bilang pickup card na maaaring i-tap, kasama ang kanyang larawan, para mabilis ang na-verify na pagsundo.
   - **Not Authorized** -- Kung may magtangkang sumundo gamit ang pangalang ito, haharangin ng kiosk ang check-out at magpapakita ng babala. Maaaring mag-override ang isang staff, at naitatala ang override sa attendance record. Muling sinusuri ang listahan kapag kinumpirma ang check-out, kaya agad na may epekto ang anumang pagbabagong gagawin mo rito, kahit bukas na sa kiosk ang pamilya.

I-click ang status chip ng isang tao sa card para magpalit sa pagitan ng Trusted at Not Authorized.

Kapag ang isang pickup person ay idinagdag mula sa people search (kaya naka-link sa record ng tao), lalabas ang phone number niya sa ilalim ng pangalan niya sa card na **Pickup**: ang mobile number, o ang home o work number kung walang mobile. I-click ito para tumawag. Ang mga idinagdag sa pangalan lamang ay walang lalabas na phone.

:::tip
Magdagdag ng mga larawan sa mga mapagkakatiwalaang sumusundo hangga't maaari — ipinapakita ng check-out screen ang larawan para makumpirma ng mga volunteer sa pamamagitan ng paningin ang taong nasa harap nila.
:::

## Page-a-Parent at Emergency Broadcast {#page-a-parent-and-emergency-broadcast}

Parehong nagpapadala ng text message ang dalawang tampok sa pamamagitan ng nakakonektang texting provider ng inyong simbahan — walang built-in na SMS service, kaya dapat munang i-configure ang isa sa mga sinusuportahang provider. Kung [WhatsApp](../settings/whatsapp.md) ang sa inyo, magkaroon ng pangalawang paraan para maabot ang mga magulang, dahil hindi garantisado ang paghahatid.

- **Page a parent** -- Mula sa [Live Check-in](live-check-in.md#paging-a-parent) sa B1 Admin, ini-click ng staff ang **Page parent** sa row ng batang naka-check in para i-text ang mga adult sa sambahayan ng bata (halimbawa, "Pakipuntahan po ang nursery").
- **Emergency broadcast** -- Mula sa [Live Check-in](live-check-in.md#emergency-broadcast), maaaring i-text ng staff nang sabay-sabay ang mga adult ng bawat naka-check in na sambahayan para sa napiling serbisyo. Kailangang i-type ang **SEND** para makumpirma ang pagpapadala.

Kailangan ng dalawa ang permiso na **Edit Attendance**. Awtomatikong nilalaktawan ang mga taong nag-opt out sa mga text, o walang mobile number na nakatala -- iuulat ng B1 Admin kung ilang mensahe ang naipadala, ilan ang pumalya, at ilan ang nalaktawan.

:::info
Wala na sa B1 Checkin kiosk ang paging at ang emergency broadcast. Ipinapadala ito ng staff mula sa Live Check-in sa telepono, tablet, o computer na naka-sign in sa B1 Admin.
:::

## Pagrepaso ng mga Check-Out {#reviewing-check-outs}

Sa isang Assisted Check-in o Checkout kiosk station, hinahanap ng staff ang pamilya sa pamamagitan ng security code, o sa apelyido o phone number kapag nawawala ang pickup label, at maaaring i-check out ang ilan sa mga bata habang nananatili ang iba. Itinatala ng bawat check-out ang oras at kung sino ang sumundo sa bata. Maaaring suriin ito ng staff sa B1 Admin:

- **Habang may serbisyo** -- Ipinapakita ng [Live Check-in](live-check-in.md) ang roster ng bawat kuwarto, at inililista ng tab nitong **Pickup history** kung sino ang sinundo, ng sino, at kailan, para sa anumang petsa.
- **Today, by room** -- Sa pahina ng Attendance, i-click ang **Today** sa tabi ng kuwarto para makita kung sino ang naroon pa at sino na ang nasundo. Tingnan ang [Seeing Who Is in a Room Today](index.md#seeing-who-is-in-a-room-today).
- **By session or person** -- Ipinapakita ng attendance list ng session at ng attendance history ng bawat tao ang **Checked In By**, **Checked Out**, at **Picked Up By**. Tingnan ang [Check-In Details](recording-attendance.md#check-in-details).

## Mga Kaugnay na Artikulo

- [Check-In](check-in.md) — setup ng kiosk at hardware
- [Live Check-in](live-check-in.md) — pagbabantay sa mga kuwarto, pagtawag sa mga magulang, at emergency broadcast habang may serbisyo
- [Check-Out at Kaligtasan ng Bata](../../b1-checkin/check-in/checking-out.md) — ang check-out sa kiosk at ang mga daloy ng pag-verify ng sumusundo
- [Paglikha ng mga Grupo](../groups/creating-groups.md) — kung nasaan ang mga setting ng silid
- [Attendance Setup](setup.md) — mga serbisyo, oras ng serbisyo, at pagtatalaga ng silid
- [Minimum na Edad para sa Private Message](../settings/mobile-app.md#member-directory--messaging-settings) — hinaharangan ang bagong private-message na usapan sa mga bata habang nananatili sila sa directory
