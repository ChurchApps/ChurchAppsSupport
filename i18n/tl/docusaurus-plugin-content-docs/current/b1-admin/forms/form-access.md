---
title: "Access at Mga Permiso ng Form"
description: "Alamin kung sino ang maaaring gumawa, mamahala, magpuno, at magbasa ng bawat form sa B1 Admin: mga permiso ng form sa buong simbahan, mga miyembro ng bawat form, Public at Restricted na access, mga petsa ng availability, at mga lider ng naka-link na grupo."
---

# Access at Mga Permiso ng Form

<div class="article-intro">

Dalawang antas ang access sa mga form. Ang mga permiso sa buong simbahan sa isang role ang nagpapasya kung sino ang maaaring magbukas ng pahina ng Forms at mamahala ng mga form sa pangkalahatan, habang ang bawat Stand Alone form ay maaari ring magkaroon ng sarili nitong **Form Members** na may access na **Admin** o **View Only** sa form na iyon lamang. Bukod dito, kinokontrol ng **Form Access** ng form at ng mga petsa ng availability nito kung sino ang maaaring magpuno nito. Pinagsasama-sama ng pahinang ito ang mga patakarang iyon para mabigyan mo ang bawat tao ng eksaktong access na kailangan niya.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Ibinibigay ang mga permiso sa mga role sa ilalim ng **Settings > Roles**. Tingnan ang [Configuring Permissions](../settings/roles-permissions.md#configuring-permissions).
- Itinatakda ang access kada form sa tab na **Form Members** ng isang Stand Alone form. Tingnan ang [Managing Form Members](./creating-forms.md#managing-form-members).

</div>

## Mga Permiso sa Buong Simbahan {#church-wide-permissions}

Dalawang permiso sa seksyong **Forms and Plans** ng isang role ang kumokontrol sa mga form para sa buong simbahan:

- **Form Admin** -- Buong kontrol sa bawat form, People man o Stand Alone: gumawa, mag-edit ng settings, bumuo ng mga tanong, mamahala ng mga miyembro ng form, magbasa at mag-export ng mga submission, mag-duplicate, mag-archive, mag-restore, at magbura. Nakikita rin ng mga form admin ang bawat na-archive na form, at ang seksyong **Linked forms** sa [pahina ng grupo](../groups/group-page.md#linked-forms).
- **Edit Forms** -- Buong kontrol sa mga form na **People** (ang mga pinupunan mula sa record ng isang tao), at ang kakayahang magdagdag ng bagong form. Para sa Stand Alone na form, ang mga may **Edit Forms** lamang ay nakikita at napamamahalaan ang mga form na idinagdag sila bilang [form member](#per-form-members); hindi lumalabas sa listahan nila ang ibang Stand Alone na form.

Para mabuksan ang pahina ng Forms, kailangan ng isang tao ng isa sa dalawang permisong ito. Ang walang alinman ay makakakita ng mensahe ng permiso sa halip na listahan, kahit miyembro siya ng isang form.

:::tip
Kapag nagdagdag ka ng staff o volunteer bilang miyembro ng form, bigyan din ang role nila ng **Edit Forms** para maabot nila ang pahina ng Forms at mahanap ang form. Kung wala ito, direktang link lamang ang magagamit nila para mabuksan ang form.
:::

## Mga Miyembro ng Bawat Form {#per-form-members}

May tab na **Form Members** ang Stand Alone forms kung saan mo binibigyan ng access ang mga indibidwal na tao sa form na iyon. May isa sa dalawang role ang bawat miyembro:

- **Admin** -- Magagawa ang lahat ng magagawa ng Form Admin sa form na ito: i-edit ang settings nito (**Edit Form**), magdagdag at mag-ayos ng mga tanong, pamahalaan ang mga miyembro nito, magbasa, mag-export, at mag-print ng mga submission, at mag-duplicate o mag-archive nito.
- **View Only** -- Makakabasa, makakapag-export, at makakapag-print ng mga submission ng form sa tab na **Form Submissions**, at wala nang iba. Nagsisimula ang mga bagong miyembro bilang **View Only**.

May switch na **Email Notification** din ang bawat miyembro. Kapag naka-on ito, nakakatanggap ang taong iyon ng email sa bawat pagsusumite ng form, na kapaki-pakinabang para sa visitor card o prayer request form.

Walang tab na **Form Members** ang People forms; ang access sa mga ito ay nagmumula lamang sa mga permiso sa buong simbahan sa itaas.

## Ano ang Nakikita ng Bawat Tao {#what-each-person-sees}

Hanggang tatlong tab ang ipinapakita ng pahina ng isang form, depende sa paraan ng pagkakakuha mo ng access:

| Tab o aksyon | Form Admin | Edit Forms (People forms) | Miyembro ng form: Admin | Miyembro ng form: View Only |
|---------------|------------|---------------------------|--------------------|------------------------|
| Tab na **Questions** | Oo | Oo | Oo | Hindi |
| Tab na **Form Members** (Stand Alone lamang) | Oo | -- | Oo | Hindi |
| Tab na **Form Submissions** | Oo | Hindi (basahin ang sagot ng isang tao sa kanyang record) | Oo | Oo |
| Mga setting ng **Edit Form**, **Edit**, **Duplicate**, **Archive**, **Restore** | Oo | Oo | Oo | Hindi |
| **Print** ng blangkong form at pagpapakita ng **QR Code** | Oo | Oo | Oo | Oo |

Kapag isang tab lamang ang available, nakatago ang tab bar at ang tab na iyon ang lilitaw nang mag-isa. Tingnan ang [The Forms Page](./index.md#the-forms-page) para sa mga aksyon sa listahan at [Managing Submissions](./managing-submissions.md) para sa tab ng mga submission.

:::info
Ang may **Edit Forms** pero walang **Form Admin** ay walang tab na **Form Submissions** sa People forms. Binabasa nila ang sagot ng bawat tao mula sa seksyong **Forms** ng record ng taong iyon. Tingnan ang [Working with Forms](../people/adding-people.md#working-with-forms).
:::

## Mga Lider ng Naka-link na Grupo {#leaders-of-a-linked-group}

Kapag [naka-link sa isang grupo](./creating-forms.md#linking-a-form-to-a-group) ang isang Stand Alone form, maaaring magbasa at mag-print ng mga submission nito ang mga lider ng grupo sa pahina ng grupo sa B1.church nang hindi nagiging miyembro ng form o nagkakaroon ng anumang permiso sa form. Sa B1 Admin, nakikita nila ang form sa seksyong **Linked forms** ng grupo, pero hindi nila ito mabubuksan o mababago maliban kung mayroon din silang isa sa mga permisong nasa itaas. Hindi kailanman nakakapag-edit ng naka-link na form ang mga lider; para mapamahalaan ng lider ang mismong form, idagdag sila bilang **Admin** na miyembro ng form.

## Sino ang Maaaring Magpuno ng Form {#who-can-fill-in-a-form}

Hiwalay na tanong kung sino ang maaaring magsumite ng form mula sa kung sino ang namamahala nito:

- **People forms** ay pinupunan mula sa record ng isang tao sa B1 Admin ng staff. Walang public link ang mga ito.
- **Stand Alone forms** ay may public URL. Ang setting nilang **Form Access** ang nagpapasya kung sino ang maaaring magbukas nito:
  - **Public** -- Sinumang may link, naka-sign in man o hindi. Kailangang dumaan sa check na **I'm not a robot** ang mga taong nagbabayad sa public form nang hindi naka-sign in.
  - **Restricted** -- Dapat munang mag-sign in ang tao sa site ng B1.church ng simbahan mo. Maaaring magsumite ang mga naka-sign in na miyembro ng simbahan mo; gayundin ang sinumang may access sa pamamahala ng form.
- **Set Form Availability Timeframe** -- Kapag **Yes** at may **Availability Start Date** at **Availability End Date**, tumatanggap lamang ang form ng mga submission sa pagitan ng mga petsang iyon (buo ang bilang ng end date). Sa labas ng mga ito, sarado ito: hindi tumatanggap ng submission ang public page at ipinapakita ng pahina ng grupo ang form bilang **Closed**. Maaari pa ring isumite ng mga may kakayahang mamahala ng form ang sarado nang form, halimbawa para maglagay ng late na paper registration. Nawawala sa mga pahina ng grupo ang mga na-archive na form.
- Ang mga form na naka-embed sa iyong website gamit ang elementong **Form** ay sumusunod sa parehong access at availability rules ng public URL.

Tingnan ang [Configuring Form Properties](./creating-forms.md#configuring-form-properties) para malaman kung saan matatagpuan ang mga setting na ito.

## Mga Kaugnay na Artikulo {#related-articles}

- [Creating Forms](./creating-forms.md) -- gumawa ng mga form, i-link ang mga ito sa grupo, at mamahala ng mga miyembro ng form
- [Managing Submissions](./managing-submissions.md) -- basahin, i-export, at ilipat ang mga sagot
- [Roles & Permissions](../settings/roles-permissions.md) -- bigyan ang mga role ng **Form Admin** at **Edit Forms**
