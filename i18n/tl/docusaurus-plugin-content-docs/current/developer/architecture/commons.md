---
title: "Content Commons"
description: "Paano dumadaan ang mga awit, aralin, at template na isinumite ng user sa iisang shared na moderation queue sa Server Admin ng B1 Admin, mula isumite hanggang mailathala."
---

# Content Commons — Shared na Asset Library at Moderation

Ang user-submitted na nilalaman na ibinabahagi sa mga produkto (mga awit ng WorshipCommons, aralin ng Lessons.church, FreeShow templates, at B1 website templates) ay dumadaan sa iisang moderation queue sa halip na hiwa-hiwalay na review flow para sa bawat produkto. Sakop ng pahinang ito ang lifecycle ng pagsusumite at pag-apruba, ang shared na asset data model, at kung saan matatagpuan ang moderation.

## Ang asset spine

Dalawang table ang nagdadala ng bawat commons item, anuman ang produkto:

- **`assets`** — ang pampublikong identity row. `status`: `pending` | `published` | `unpublished` | `removed`. Ang datos na partikular sa uri (detalye ng awit, mga author) ay nasa mga satellite table na naka-join sa pamamagitan ng `assetId`.
- **`assetFiles`** — bawat file na nakakabit sa isang asset (audio, mga larawan, mga dokumento), na pumapalit sa mas lumang `path` at comma-separated na `files` column sa mga indibidwal na content table.
- **`submissions`** — ang yunit ng moderation. Lifecycle: `draft → pending → approved | rejected | withdrawn`. Ang submission ay maaaring bagong asset o edit sa umiiral nang nai-publish na asset, alinman ng orihinal na author o ng third party.

Ang pag-apruba ng submission ay nagpapatakbo ng product-specific na **publish hook** (`Api/src/modules/commons/helpers/publishHooks/`, halimbawa `song.ts`) na nagpapalawak sa submission patungo sa sarili nitong mga record ng produkto.

## Daloy ng pagsusumite

`CommonsSubmissionController` (`Api/src/modules/commons/`) ang API na nakaharap sa end user: gumawa ng draft, mag-presign at mag-attach ng mga file, magsumite para sa review, o mag-withdraw. Ang aktwal nitong mga client ay mga external na producer site (ang WorshipCommons site, Lessons.church, FreeShow, at ang B1 website template gallery) — hindi ang B1Admin.

## Pagkonsumo na nakaharap sa simbahan

Bukod sa moderation, direktang binabasa rin ng B1Admin ang commons spine: ang "Add Song" search sa Serving → Songs nito ay sumasaklaw sa bawat nai-publish na awit ng WorshipCommons kasama ang umiiral na external na song database, at ipinapakita ang bawat isa na may confidence badge (ang mga Sunday-ready na awit ay pumasa sa listen gate sa ibaba) at license badge. Kapag may pinili, kinokopya ang chart sa bagong arrangement, at naka-link ang bagong `SongDetail` pabalik sa pinagmulan nito sa pamamagitan ng `songDetailLinks`. Ito ang isang daan kung saan direktang hinahawakan ng B1Admin ng indibidwal na simbahan ang commons data, sa halip na sa pamamagitan ng mga staff-only na tool ng Server Admin. Tingnan ang seksyong [Mga Libreng Awit mula sa WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) ng support doc para sa paglalarawang nakaharap sa simbahan.

## Moderation queue

Nasa **B1Admin → Server Admin → Commons** ang queue (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`), at pinoprotektahan ito ng permission na `Permissions.server.admin` — ang parehong permission na nagpoprotekta sa Churches, Impersonate, at Jobs sa pahinang iyon. Ito ay internal na tool para lamang sa staff ng ChurchApps; hindi ito nakikita ng mga indibidwal na simbahan.

Tatlong sub-tab:

- **Queue** — bawat pending na submission sa lahat ng produkto, nasasala ayon sa produkto at uri ng asset. Ipinapakita ng bawat row ang badge na new-asset, edit-by-author, o edit-by-third-party, ang track record ng pag-apruba ng nagsumite, buod ng field at file diff, at edad nito (minamarkahan kapag lampas na sa 72 oras). Binubuksan ng **Review** ang isang drawer na may field-level diff, preview ng file, at naka-embed na read-only na preview ng produkto; sinusuportahan ng Approve at Reject ang keyboard shortcut (j/k para mag-navigate, a/r para kumilos).
- **Reports** — mga copyright at policy/quality report sa nai-publish na asset, hinati sa dalawang queue, kasama ang kasaysayan ng mga nalutas na. Kumukuha ng report ang isang staff member, pagkatapos ay nireresolba ito gamit ang isang resolution (upheld, dismissed, o duplicate) at isang aksyon (none, unpublish, o remove).
- **Assets** — isang searchable na browser ng nai-publish na nilalaman na may per-asset na aksyon: feature, unpublish o republish, o remove (dahilan: copyright o policy). Para sa mga awit, ang **listen gate** dito ang paraan para maging "Sunday-ready" ang isang awit: minamarkahan ito ng staff kapag napakinggan na nila ang bawat nai-publish na key at nakumpirma na naroon ang score, chords, at slides.

Bawat endpoint sa ilalim ng `/commons/admin/*` (`CommonsAdminController.ts`) ay independiyenteng muling sinusuri ang server-admin permission.

:::info
Sadyang iisa ang queue ng disenyong ito: inalis na ang sariling moderation UI ng WorshipCommons sa `/admin`, para ang mga submission ng bawat produkto ay dumaan sa Server Admin tools ng B1Admin.
:::

## Mga span

Api (commons module), B1Admin (Server Admin), at ang mga external na producer site: WorshipCommons, Lessons.church, FreeShow, at B1 website builder templates.
