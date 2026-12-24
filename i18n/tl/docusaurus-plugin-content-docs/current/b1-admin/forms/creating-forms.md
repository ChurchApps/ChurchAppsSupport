---
title: "Paggawa ng mga Form"
description: "Gumawa ng custom na form sa B1 Admin para sa mga event registration, survey, at visitor card, pagkatapos ibahagi ang mga ito sa pamamagitan ng link, QR code, o print."
---

# Paggawa ng mga Form

<div class="article-intro">

Gumawa ng custom na form para mangalap ng impormasyon mula sa iyong kongregasyon. Maaari kang gumawa ng form para sa event registration, survey, visitor card, membership application, at iba pa. Maaaring i-link ang mga form sa mga tao sa iyong database, o gamitin bilang mga standalone na page na may sariling public URL.

</div>

## Video ng Pagsasanay

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Para sa mga **People** form (naka-link sa person records), kailangan mo muna ng [mga tao sa iyong database](../people/adding-people.md).
- Para sa mga form na nangongolekta ng **payment**, dapat ay may [Stripe na naka-configure para sa online giving](../donations/online-giving-setup.md) ka.

</div>

## Paggawa ng Bagong Form

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas ng B1 Admin), i-expand ang **People**, at i-click ang **Forms**.
2. I-click ang **Add Form**.
3. Maglagay ng **name** para sa iyong form.
4. Piliin ang uri ng form mula sa **Associate With** dropdown (ang helper text ay nagsasabing "People forms are filled in from a person's record. Choose Stand Alone to get a shareable link."):
   - **People** -- Iniuugnay ang mga submission sa [people records](../people/adding-people.md) sa iyong database. Pinupunan ang People forms mula sa record ng isang tao, kaya hindi sila nakakakuha ng shareable link.
   - **Stand Alone** -- Gumagawa ng hiwalay na form na may sariling public URL, mainam para sa mga external registration. Ang Stand Alone forms lamang ang may [header photo](#adding-a-header-photo), [QR code](#sharing-a-form-with-a-qr-code), [naka-link na grupo](#linking-a-form-to-a-group), at **Create a person record from submissions**.
5. Para sa Stand Alone form, maaari mong punan ngayon ang iba pang [properties](#configuring-form-properties) nito, o mamaya na.
6. I-click ang **Save** para gawin ang form.

Lalabas ang bago mong form sa listahan. I-click ito para simulang magdagdag ng mga tanong.

## Pag-iimprenta ng Blangkong Form {#printing-a-blank-form}

Kailangan ng papel na kopya na ipamimigay -- para sa visitor card sa welcome desk, o para sa form na sasagutan nang sulat-kamay ng taong walang internet? I-click ang **Print** sa tabi ng form sa pangunahing Forms list para buksan ang **Print Form** preview, saka i-click ang **Print**. Ang mga blangkong field ay iimprenta na may salungguhit o checkbox para sa bawat tanong para masagutan nang sulat-kamay: isang kahon para sa **Text Area** na tanong, mga checkbox na **Yes** at **No** para sa **Yes/No** na tanong, bilog na marker para sa bawat pagpipilian sa **Multiple Choice**, at parisukat para sa bawat pagpipilian sa **Checkbox**. Minarkahan ng asterisk ang mga kinakailangang tanong, at inaalis sa papel na kopya ang mga **Payment** na tanong dahil online lamang sila mababayaran. Sa itaas ng page ay ang logo ng iyong simbahan (ang **Light Background Logo** mula sa [Website > Appearance](../website/appearance.md), kung nag-upload ka na nito), kasama ang pangalan ng simbahan sa ilalim, at pagkatapos ang pangalan ng form. Walang ibang print option -- i-print ang buong form o wala.

## Pagbabahagi ng Form gamit ang QR Code {#sharing-a-form-with-a-qr-code}

Ang mga Stand Alone form ay may **QR Code** link sa tabi nila sa pangunahing Forms list (hindi ito lumalabas sa mga archived na form). I-click ito para buksan ang QR code ng public URL ng form, na may link sa ilalim. I-click ang **Download PNG** para i-save ang code bilang larawang maaaring iprint sa bulletin o ipakita sa slides. Sinumang mag-scan nito ay magbubukas ng form sa kanilang telepono.

Para ipakita ang isang Stand Alone form sa loob ng website na hino-host mo sa labas ng B1, buksan ang form, i-click ang **Embed code**, at sundin ang [Pag-embed ng B1 sa Sarili Mong Website](../website/embedding.md).

## Pagdaragdag ng mga Tanong {#adding-questions}

1. Buksan ang iyong form at pumunta sa **Questions** tab.
2. I-click ang **Add Question**.
3. Piliin ang **Field Type**:
   - **Heading** -- Pamagat ng seksyon na naghahati sa mahabang form sa mga bahagi (tingnan ang [Pagdaragdag ng mga Section Heading](#adding-section-headings))
   - **Textbox** -- Para sa maiikling sagot na teksto
   - **Whole Number** at **Decimal** -- Para sa mga numero
   - **Date** -- Para sa pagpili ng petsa
   - **Yes/No** -- Para sa sagot na oo o hindi
   - **Email** -- Para sa mga email address
   - **Phone Number** -- Para sa pag-input ng telepono
   - **Text Area** -- Para sa mas mahahabang sagot
   - **Multiple Choice** -- Para pumili ng isa sa ilang opsyon
   - **Checkbox** -- Para mag-check ng kahit ilang opsyon
   - **Payment** -- Para sa pangongolekta ng bayad
   - **File Upload** -- Para sa dokumento o larawan, gaya ng driver's licence (tingnan ang [Pangongolekta ng mga File](#collecting-files)). Lumalabas lamang kapag nakakonekta na ng simbahan mo ang sarili nitong storage.
4. Maglagay ng **Title** at opsyonal na **Description** para sa tanong. Lumalabas ang description sa ilalim ng tanong kapag sinasagutan ng mga tao ang form, kaya gamitin ito para sa mga paalala gaya ng "Include any allergies we should know about." Hanggang 255 character ang mga description at sumusuporta sa Markdown: `**bold**`, `*italic*`, mga listahan, at mga link gaya ng `[our policy](https://example.com)`.
5. Punan ang mga dagdag na field para sa uring pinili mo:
   - Para sa teksto, numero, petsa, email, at telepono na tanong, maaaring maglagay ng opsyonal na **Placeholder** na nagpapakita ng halimbawang teksto sa loob ng walang lamang kahon.
   - Para sa **Multiple Choice** at **Checkbox**, magdagdag ng bawat opsyon sa ilalim ng **Choices**: maglagay ng **Value** (ang ise-save) at **Text** (ang nakikita ng mga tao), saka i-click ang add button. I-click ang remove icon para alisin ang isang opsyon. Ipinapakita ang mga opsyon ayon sa pagkakasunod na nakalista: gamitin ang pataas at pababang arrow sa isang row para ilipat ito, o, kapag may dalawa o higit pa, i-click ang **Sort A–Z** sa itaas ng listahan para ayusin ayon sa alpabeto ng kanilang text (ang mga numero ay sinusunod ayon sa halaga, kaya mauuna ang 2 sa 10). Ise-save kasama ng tanong ang bagong pagkakasunod.
   - Para sa **Payment**, piliin ang **Fund** kung saan mapupunta ang pera at ang **Amount**. I-tick ang **Let the respondent choose the amount** para gawing mungkahi ang halagang iyon na maaaring baguhin ng taong nagsasagot ng form; kapag nag-enter sila ng 0, ipapasa ang form nang walang bayad.
6. I-check ang **Require an answer for this question** kung kinakailangan ang field. (Walang ganitong opsyon ang mga Payment na tanong.)
7. I-click ang **Save**.
8. Ulitin para magdagdag pa ng tanong.

Inililista ng **Questions** tab ang bawat tanong kasama ang uri nito at kung kinakailangan ito. I-click ang pamagat ng tanong para i-edit ito, o i-click ang **Delete** sa form ng tanong at kumpirmahin para alisin ito. Gamitin ang **Move up** at **Move down** arrow sa isang row para baguhin ang pagkakasunod ng pagkakalabas ng mga tanong.

Para magdagdag ng tanong na kahawig ng mayroon ka na, i-click ang copy icon (**Duplicate question**) sa row nito. Ang kopya, na may parehong uri, description, at mga pagpipilian, ay ilalagay sa ibaba mismo ng orihinal na may "(copy)" pagkatapos ng pamagat nito, at bubukas para i-edit para mabago mo ang kailangan mo.

:::warning
Kailangan ng uring **Payment** na naka-configure ang Stripe. Kung hindi mo pa naise-set up ang online giving, tingnan ang [Online Giving Setup](../donations/online-giving-setup.md) bago magdagdag ng payment field. Ang mga taong nagbabayad sa form nang hindi naka-sign in ay kailangang i-tick muna ang check na **I'm not a robot** bago tanggapin ang card.
:::

### Pagpapakita ng Tanong Kapag Kailangan Lamang {#conditional-questions}

Maaari mong panatilihing maikli ang form sa pamamagitan ng pagpapakita ng tanong lamang pagkatapos sumagot ang isang tao ng tiyak na sagot, halimbawa ang pagtatanong ng "Ano ang mga allergy?" kapag sinagot ng **Yes** ang "May allergy ba ang anak mo?"

1. Ilagay muna ang tanong na magpapasya. Tanging ang mga tanong na nasa unahan ng listahan ang maaaring gamitin bilang kondisyon.
2. I-click ang pamagat ng tanong na gusto mong itago hanggang kailanganin (o magdagdag ng bago).
3. Sa ilalim ng **Condition**, piliin ang naunang tanong. Hindi maaaring piliin ang mga tanong na **Heading**, **Payment**, at **File Upload**.
4. Sa ilalim ng **Answer**, piliin ang sagot na dapat magpalabas sa tanong na ito. Para sa mga tanong na **Yes/No**, **Multiple Choice**, at **Checkbox**, maaari kang pumili ng tiyak na sagot o iwanan ito sa anumang sagot. Para sa ibang uri, gaya ng text box, lalabas ang tanong kapag may nailagay na kahit ano.
5. I-click ang **Save**.

Maaaring nakabatay sa isa't isa ang mga kondisyon: ang tanong na may sarili ring kondisyon ay maaaring magpasya kung lilitaw ang isa pang tanong sa dakong huli. Kapag nakatago ang isang tanong, nakatago rin ang bawat tanong na nakadepende rito.

### Pangongolekta ng mga File {#collecting-files}

Hinahayaan ng **File Upload** na tanong ang taong nagsasagot ng form na mag-attach ng isang **PDF**, **JPG** o **PNG** na file na hanggang 10 MB, gaya ng kopya ng driver's licence o working-with-children card para sa volunteer application. Gumagana lamang ito kapag nakakonekta na ng simbahan mo ang sarili nitong **Google Drive**, **Dropbox** o **OneDrive** sa ilalim ng [Settings > File Storage](../settings/church-settings.md#file-storage), kaya lumalabas ang uring **File Upload** sa **Field Type** list kapag nakakonekta na ang storage. Pribadong sine-save ang mga file sa storage na iyon at hindi kailanman ibinabahagi sa publiko. Maaari ring mag-upload ang mga bisitang hindi naka-sign in, pagkatapos ng parehong **I'm not a robot** check na hinihingi na ng form. Pagkatapos ng **Submit**, magpapakita ng spinner ang button at mababasa itong **Submitting…**, at may progress bar na nagpapakita ng porsyento ng naipadala ang bawat File Upload na tanong hanggang sa ma-upload ang file nito.

Sa submissions table at sa isang submission, ang sagot ay nagpapakita ng pangalan ng file bilang link. Maaaring i-click ng staff na namamahala sa form ang link para buksan ang file: sa Dropbox o OneDrive, bumubukas ito sa pamamagitan ng panandaliang link; sa Google Drive, bumubukas ito sa Drive, kaya mag-sign in gamit ang Google account na nag-connect ng storage (o isa na pinagbahagian ng **B1 Files** folder). Ipinapakita ng CSV export ang pangalan ng file, at inaalis sa [naprint na form](#printing-a-blank-form) ang mga **File Upload** na tanong. Nananatili ang mga file sa iyong storage hanggang mabura ang submission. Kapag na-disconnect ng simbahan mo ang storage nito sa hinaharap, makikita ng mga tao ang "File uploads are not available for this form right now." kapag nagsumite sila ng form na may File Upload na tanong.

### Pagdaragdag ng mga Section Heading {#adding-section-headings}

Piliin ang uring **Heading** para hatiin ang mahabang form sa mga seksyon, gaya ng "Contact Information" o "Medical Details." Ilagay ang **Title** ng heading at, opsyonal, isang **Description** na may tagubilin para sa seksyong iyon. Walang placeholder ang mga heading at hindi maaaring gawing kinakailangan.

Sa form, lumalabas ang heading bilang pamagat ng seksyon na may description sa ilalim, at sa [naprint na form](#printing-a-blank-form) ay iimprenta ito bilang pamagat na may linya sa ilalim. Hindi nangongolekta ng sagot ang mga heading, kaya inaalis ang mga ito sa submissions table, sa summary, at sa CSV export.

## Pamamahala ng mga Miyembro ng Form {#managing-form-members}

May **Form Members** tab ang mga Stand Alone form para magbigay ng access sa partikular na form na iyon.

1. Buksan ang iyong form at pumunta sa **Form Members** tab.
2. Sa **Add Person**, hanapin ang isang tao at i-click ang add icon sa tabi ng pangalan nila. Nagsisimula ang mga bagong miyembro bilang **View Only**.
3. Sa column na **Permission**, i-click ang role na gusto mo:
   - **Admin** -- Puwedeng i-edit ang form at tingnan ang lahat ng submission.
   - **View Only** -- Puwedeng tingnan ang mga submission pero hindi maaaring i-edit ang form.
4. I-on ang **Email Notification** para sa sinumang dapat makatanggap ng email sa bawat pagsusumite ng form.

Para alisin ang isang tao sa form, i-click ang **Remove** sa kanilang row at kumpirmahin. Para sa paghahambing ng mga miyembro ng form sa mga permission na **Form Admin** at **Edit Forms** ng buong simbahan, at kung ano ang nakikita ng bawat isa, basahin ang [Form Access & Permissions](./form-access.md).

## Pag-link ng Form sa Grupo {#linking-a-form-to-a-group}

Maaari mong i-link ang anumang Stand Alone form sa isang grupo -- halimbawa, prayer request form para sa maliit na grupo, o medical release para sa youth trip:

1. Buksan ang form at i-click ang **Edit Form** (o i-click ang **Edit** sa tabi ng form sa Forms list).
2. Sa ilalim ng **Linked group**, piliin ang grupo, o iwan sa **None**.
3. I-click ang **Save**.

Kapag naka-link na ang form:

- Makikita ng **mga miyembro ng grupo** ang form sa **Forms** na seksyon sa page ng grupo sa B1.church habang bukas ang form, kasama ang **Fill out** button na nagbubukas nito (tingnan ang [Group Details](../../b1-church/groups/group-details.md#linked-forms)).
- Nakikita rin ng **mga lider ng grupo** ang mga sarado nang form, at mababasa nila ang sagot ng bawat submission at mapi-print ang mga ito (isang submission o **Print all**). Mga tingin lamang ang magagawa ng mga lider -- hindi nila maaaring i-edit ang form maliban kung sila rin ay [mga miyembro ng form](#managing-form-members).
- **Sa B1 Admin**, ipinapakita ng page ng grupo ang seksyong **Linked forms** na naglilista ng bawat naka-link na form bilang **Open** o **Closed**. Lumalabas ito para sa mga lider ng grupo at para sa mga taong maaaring mangasiwa ng form. Tingnan ang [Group Members](../groups/group-members.md#linked-forms).

Sarado ang isang form kapag nasa labas ito ng availability timeframe nito. Hindi ipinapakita sa page ng grupo ang mga archived na form.

### Awtomatikong Pagdaragdag ng mga Nagsumite sa Grupo {#automatically-adding-submitters-to-a-group}

Hindi nagdadagdag ng sinuman sa grupo ang pag-link ng form sa grupo nang mag-isa. Para idagdag ang bawat nagsumite sa roster ng naka-link na grupo, i-check din ang **Create a person record from submissions** sa settings ng form at i-click ang **Save**.

Sa tuwing may magsusumite ng form, ang tugmang tao o bagong likhang tao ay idinaragdag sa grupo (nilalaktawan ang mga umiiral nang miyembro ng grupo). Kapaki-pakinabang ito para sa mga bagay gaya ng camp sign-up form na dapat awtomatikong bumuo ng roster ng grupo ng camp.

### Pagpapadala ng Follow-up Email {#sending-a-follow-up-email}

Kapag naka-check ang **Create a person record from submissions**, maaari mo ring i-email ang bawat taong magsusumite ng form. Punan ang **Follow-up Email Subject** at **Follow-up Email Body** sa settings ng form. Maaari mong gamitin ang mga token na `{firstName}` at `{churchName}` sa parehong field. Ipinapadala lamang ang email kapag napunan ang dalawang field.

Idagdag ang token na `{answers}` sa body para isama ang kopya ng isinumite ng tao: isang talahanayan na may bawat tanong at sagot nito. Ang mga Yes/No na tanong ay nagpapakita ng **Yes** o **No**, ang mga sagot sa multiple choice at checkbox ay nagpapakita ng teksto ng pagpipiliang nakita ng mga tao, at nilalaktawan ang mga heading at tanong na walang sagot. Gumagana lamang ang `{answers}` sa body; inaalis ito sa subject.

:::info
Lalabas lamang ang mga follow-up email pagkatapos maaprubahan ang simbahan mo na magpadala ng group email, at binibilang ang mga ito sa araw-araw na limitasyon ng email ng simbahan mo. Tingnan ang [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Pagkopya ng Form {#duplicating-a-form}

Para gamitin muli ang isang form bilang panimulang punto ng bago, i-click ang **Duplicate** sa tabi ng form sa Forms list at kumpirmahin. Lalabas ang mensaheng **Form duplicated**, at gagawa ang B1 ng eksaktong kopya ng form -- kasama ang lahat ng tanong -- na maaari mong palitan ng pangalan at i-edit nang hiwalay.

:::tip
Nakakatulong ang pagkopya para sa mga paulit-ulit na event kung saan nananatiling pareho ang mga tanong sa registration taon-taon. Kopyahin ang form ng nakaraang taon, i-update ang pangalan at mga petsa, at handa ka na.
:::

## Pag-configure ng Form Properties {#configuring-form-properties}

Maaari mong i-update ang pangalan at settings ng iyong form anumang oras: buksan ang form at i-click ang **Edit Form** sa kaliwang bahagi ng page, o i-click ang **Edit** sa tabi ng form sa Forms list. Ipinapakita ng kaliwang bahagi ng form page ang uri ng form (**People** o **Stand Alone**) at, para sa Stand Alone na form, kung **Public** o **Restricted** ito at ang natatangi nitong **public URL** na maibabahagi sa sinuman.

Ito ang mga settings ng **Edit Form**:

- **Form Name** -- Ang pangalang lumalabas sa B1 Admin at sa itaas ng form.
- **Description** *(Stand Alone)* -- Tekstong nakikita sa itaas ng mga tanong sa public na form page, kapaki-pakinabang para sabihin sa mga tao kung para saan ang form bago sila magsimulang magsagot. Sumusuporta ito sa Markdown, kaya maaari kang gumamit ng `**bold**`, `*italic*`, mga listahan, at link. Lumalabas ang formatting sa public form page, sa page ng form sa B1 Admin, at sa naprint na form. Ang plain text na may line break ay magkapareho pa rin ng dati.
- **Header Photo** *(Stand Alone)* -- Tingnan ang [Pagdaragdag ng Header Photo](#adding-a-header-photo).
- **Form Access** *(Stand Alone)* -- Ang **Public** ay nagpapahintulot sa sinumang may link na sagutan ang form; ang **Restricted** ay nangangailangan na mag-sign in muna ang mga tao sa site ng iyong simbahan bago nila ito mabuksan. Tingnan ang [Who Can Fill In a Form](./form-access.md#who-can-fill-in-a-form).
- **Set Form Availability Timeframe** *(Stand Alone)* -- Piliin ang **Yes** at itakda ang **Availability Start Date** at **Availability End Date** para tumanggap lamang ng submission sa pagitan ng mga petsang iyon (bilang buo ang end date). Sa labas ng mga ito, sarado ang form, bagaman maaari pa ring magsumite ang mga taong namamahala ng form.
- **Thank You Message** -- Ang makikita ng mga tao pagkatapos magsumite (tingnan sa ibaba).
- **Display Mode** -- Ang **Standard** ay nagpapakita ng lahat ng tanong sa iisang page; ang **Conversational (one question at a time)** ay isa-isang hinahakbang ang mga tanong.
- **Create a person record from submissions** *(Stand Alone)*, **Linked group**, at ang mga field ng follow-up email -- Tingnan ang [Pag-link ng Form sa Grupo](#linking-a-form-to-a-group) at [Pagpapadala ng Follow-up Email](#sending-a-follow-up-email).

I-click ang **Save** para panatilihin ang mga pagbabago mo. Para permanenteng burahin ang form, i-click ang **Delete** sa settings ng form at kumpirmahin; kung gusto mo itong panatilihin pero itago sa listahan, [i-archive](./index.md#what-you-can-do) na lang ito.

### Pagdaragdag ng Header Photo {#adding-a-header-photo}

Maaaring magpakita ng **Header Photo** sa itaas ng form ang mga Stand Alone form. Sa mga detalye ng form, i-click ang photo box o ang **Add Photo**, saka pumili o mag-upload ng larawan (puputulin ito sa 16:9 na hugis). I-click ang **Save**. Lalabas ang larawan sa ilalim ng pangalan ng form, sa itaas ng description, sa page ng public URL ng form, at saanman naka-embed ang form gamit ang website na **Form** element. Gamitin ang **Change Photo** para palitan ito o ang **Remove** para alisin.

Gamitin ang field na **Thank You Message** para itakda ang makikita ng mga tao pagkatapos nilang isumite ang form, kasama na sa page ng public URL ng form. Kung iiwan itong blangko, makikita nila ang "Thank you for submitting the form!" Para sa nakikita ng mga miyembro kapag binuksan nila ang Public o Restricted na form, at kung saan lumalabas ang kanilang mga nakaraang submission, tingnan ang [Filling Out Forms](../../b1-church/getting-started/filling-out-forms.md) at [My Forms](../../b1-church/getting-started/my-forms.md).

:::tip
Mahusay ang Stand Alone na mga form para sa event registration. Ibahagi ang public URL sa pamamagitan ng email, social media, o i-embed ang form direkta sa website ng iyong simbahan.
:::

:::info
Para i-embed ang form sa iyong B1 website, pumunta sa website editor, magdagdag ng bagong section, at piliin ang **Form** element. Pagkatapos, piliin ang form na nais mong ipakita. Tingnan ang [Managing Pages](../website/managing-pages.md) para sa mga detalye sa pag-edit ng iyong website.
:::
