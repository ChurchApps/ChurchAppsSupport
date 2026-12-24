---
title: "Mga Commons Endpoint"
description: "Hanapin ang bawat Commons API route sa likod ng WorshipCommons: mag-browse ng mga kanta at asset, magsumite ng gawa para sa review, mag-file ng ulat, at mag-moderate ng queue."
---

# Mga Commons Endpoint

<div class="article-intro">

Ang Commons module ang backend ng [WorshipCommons](https://worshipcommons.org), isang shared na library ng mga kanta at iba pang worship asset. Pinaglilingkuran nito ang pampublikong catalog, ang sariling naka-save na library at writer page ng bawat user, ang daloy ng pagsusumite at review, mga ulat tungkol sa nalathalang nilalaman, at ang mga kagamitan sa moderasyon.

</div>

**Base path:** `/commons`

## Authentication at Access {#authentication-and-access}

Iba ang gumagana ng Commons kumpara sa ibang module sa tatlong paraan.

**Hindi nakatali sa simbahan ang library.** Iisa ang catalog para sa lahat. Ang mga record ay kabilang sa user na naglathala o nagsumite ng mga ito (ang user `id` sa token), hindi sa `churchId` ng token, kaya anumang wastong ChurchApps token ay nakikilala ang tumatawag. Ang mga Commons ID ay 11-character na string, hindi UUID.

**Nagpapasya ang bawat ruta kung pinapayagan ang anonymous na access.** Sa mga talahanayan ng pahinang ito:

- Ang **Public** ay nangangahulugang walang kailangang token. Kapag sinasabi sa paglalarawan na opsyonal ang token, ang pagpapadala nito ay nagdaragdag ng data para sa tumatawag.
- Ang **JWT** ay nangangahulugang kailangan ng naka-sign in na user. Ang nawawala o hindi wastong token ay nakakakuha ng `401`.

**Hindi permiso ng simbahan ang moderasyon.** Ginagamit ng column na Permission ang mga halagang ito:

| Permission | Sino ang nakakapasa |
|------------|------------|
| — | Sinumang nasa Public na ruta, anumang naka-sign in na user sa JWT na ruta |
| Asset publisher | Ang pangunahing publisher ng asset o isa sa mga co-publisher nito. Ang sinumang iba ay nakakakuha ng `404` |
| Submitter or reviewer | Ang user na gumawa ng submission, o isang reviewer. Ang sinumang iba ay nakakakuha ng `404` |
| Reviewer | Isang server admin o isang music editor. Ang sinumang iba ay nakakakuha ng `401` |
| Server.Admin | Server admin lang. Ang music editor ay nakakakuha ng `403` na may `{ errors: ["Server admin required"] }`, ang sinumang iba ay `401` |

- Ang **server admin** ay ang permiso na `Server.Admin` (tingnan ang [Authentication & Permissions](./authentication.md#server-admin)), na hawak ng mga taong nagpapatakbo ng server: mga staff ng ChurchApps sa hosted API. Hindi ito ang sariling admin role ng isang simbahan, at walang Commons permission na maibibigay ng simbahan. Binabasa ng pagsusuri ang listahan ng permiso sa loob ng JWT, kaya dapat church-scoped ang token at taglay nito ang `Server.Admin`, gaya ng token na ginagamit ng B1Admin. Ang WorshipCommons site ay nag-sign in ng mga user sa antas ng user, at walang permiso ng simbahan ang token na iyon. Kasama nito, itinuturing na ordinaryong user ang server admin, may dalawang eksepsiyon na tumitingin ng permiso sa membership sa halip: ang `GET /commons/admin/status` ay nag-uulat ng `admin: true`, at ang `POST /commons/songs/:id/abc` at `POST /commons/submissions/:id/submit` ay nag-aaplay ng exemption ng reviewer para sa mga kantang sarado sa community edits.
- Ang **music editor** ay user na ang id o email ay nakalista sa setting ng server na `COMMONS_MUSIC_EDITORS`. Maaaring mag-asikaso ng review queue at magtala ng listen gate ang mga music editor, pero ang pag-apruba na nagbabago ng karapatan ay nangangailangan ng server admin: ang unang publish ng bagong asset, pagbabago sa `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer`, o `detail.masterLicense`, o pagdaragdag ng demo, stems, master, o accompaniment recording.
- Ang **reviewer** ay alinman sa dalawa.

Ibinabalik ang mga validation error bilang `{ errors: ["message"] }` na may plain na string. Maraming tugon ng not-found at not-allowed ay walang lamang object na may status code.

## Mga Kanta

Base path: `/commons/songs`

Mga song-shaped na view sa ibabaw ng mga asset table, ginagamit ng WorshipCommons site at ng paghahanap ng kanta sa B1Admin. Ang `GET /library`, ang dalawang `/:id/library` na ruta, ang `POST /:id/abc`, at ang `POST /` ay mga shim sa ibabaw ng mas bago na [Mga Asset](#assets) at [Mga Submission](#submissions) na mga ruta, na pinanatili para sa mga client na nauna sa mga ito.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Ilista ang mga nalathalang kanta, pinakasikat muna. Ang `sundayReady=true` ay nagtitira lang ng mga Sunday-ready na kanta at nag-o-override sa `confidence` (eksaktong confidence tier); ang `language` ay eksaktong pangalan ng wika gaya ng `English`; ang `q` ay hindi case-sensitive na tugma sa title, unang linya, o writer. Compact ang mga row: wala ang mga walang lamang field, at lumalabas ang mga file bilang flag (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) at isang `packageDir` sa halip na mga URL |
| GET | `/lyric-index` | Public | — | Ang lyrics ng bawat nai-publish na awit para sa client-side na paghahanap: `[{ id, lyrics }]`, na tinanggalan ng chords, directives, at section label. Naka-cache nang 5 minuto |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Pagsusuri ng duplicate bago magsumite: hanggang 5 nalathalang kanta na tumutugma ang title o unang sinasabing linya, bilang `[{ id, title, writer }]`. Ang tumutugmang `writer` ay nagpapataas lang ng ranggo ng tugma. Nagbabalik ng `[]` kapag parehong walang laman ang `title` at `firstLine` |
| GET | `/mine` | JWT | — | Mga kantang inilalathala ng tumatawag (bilang pangunahin o co-publisher) sa anumang status, pinakabago muna, bawat isa ay may `status` at `fileUrls` |
| GET | `/library` | JWT | — | Ang mga naka-save na kanta ng tumatawag (nalathala lang), pinakahuling na-save muna. Song-shaped na view ng `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Isang nalathalang kanta: ang mga field nito at ChordPro text, `fileUrls` (file role hanggang public URL), rights (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors`, at ang listen-gate na mga field. 404 kapag wala ang kanta o hindi ito nalathala |
| GET | `/:id/page` | Public | — | Lahat ng kailangan ng pahina ng kanta sa isang tawag: `{ song, history, family, similar }`. Ang `song` ang payload ng `GET /:id`, ang `history` ang timeline ng naaprubahang submission, ang `family` ang magulang, kapatid, at anak na kanta na naka-link sa pamamagitan ng `parentSongId`, at ang `similar` ay hanggang 6 na kanta sa parehong wika, bawat isa ay may isang pangungusap na `reason`. 404 kapag hindi nalathala |
| GET | `/:id/chordpro` | Public | — | I-download ang nalathalang kanta bilang ChordPro text file (isang `.cho` attachment na ipinangalan sa title). Binibilang bilang download, hanggang isa lang bawat IP address kada araw. 404 kapag hindi nalathala |
| GET | `/:id/lyrics` | Public | — | I-download ang lyrics ng nalathalang kanta nang walang chord bilang `.txt` attachment. Binibilang bilang download sa parehong paraan. 404 kapag hindi nalathala |
| POST | `/` | JWT | — | Isang tawag na pagsusumite ng kanta (shim). Body: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, kung saan ang `files` ay maaaring maglaman ng `demoAudio`, `sheetPdf`, at `stemsZip`, bawat isa bilang `{ name, contentType, base64 }`. Ang default ng `language` ay `English` at ng `license` ay `WC`. Gumagawa ng draft na submission, iniimbak ang mga file, at isinusumite ito para sa review; kung pumalya iyon, itinatapon ang draft. Nagbabalik ng `{ id, submissionId, title, status: "pending" }`. 400 kapag kulang ang `title`, `chordPro`, o `certified`, o pumalya ang validation; 409 at 429 gaya ng sa `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | I-save ang nalathalang kanta sa library ng tumatawag (shim para sa `PUT /commons/assets/:id/saved`). Nagbabalik ng `{ inLibrary: true }`. 404 kapag ang id ay hindi nalathalang kanta |
| POST | `/:id/abc` | JWT | — | Magmungkahi ng ABC transcription ng tono ng nalathalang kanta. Body: `{ abc }` (text, kailangan, hanggang 100,000 karakter; 400 kung hindi). Gumagawa ng `additionalFile` na submission na may dalang `tune.abc` at isinusumite ito, at nagbabalik ng `{ id, status: "pending" }` kasama ang submission id. 403 kapag pinapanatili ng license ng kanta sa writer nito ang lahat ng pagbabago at ang tumatawag ay hindi isa sa mga publisher nito o reviewer; 404 kapag ang id ay hindi nalathalang kanta; 409 at 429 gaya ng sa `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Alisin ang kanta sa library ng tumatawag. Nagbabalik ng `{ inLibrary: false }`. 404 kapag ang id ay hindi nalathalang kanta |

## Mga Asset {#assets}

Base path: `/commons/assets`

Ang asset ay ang pampublikong record ng isang library item ng anumang uri; ang kanta ay asset na may dagdag na field ng kanta. Ang `status` ng asset ay `pending` (hindi pa nalalathala), `published`, `unpublished`, o `removed`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Maghanap ng mga nalathalang asset. Pinaghihiwalay ng kuwit ang `tags` at dapat tumugma ang bawat tag; tumutugma ang `q` sa pangalan o paglalarawan; tinitira ng `featured=true` ang mga featured na asset; ang `sort` ay `downloads`, `saves`, o `featured` (default: pinakabagong nalathala muna); ang `pageSize` ay default na 50 (pinakamataas na 200). Nagbabalik ng `{ assets, total, page, pageSize }`. Bawat asset ay may dalang `publisherName`, `files` (bawat isa ay may `role`), at `fileUrls` (file role hanggang public URL) |
| GET | `/saved` | JWT | — | Ang mga naka-save na asset ng tumatawag (nalathala lang), pinakahuling na-save muna, sa parehong hugis ng mga resulta ng paghahanap |
| GET | `/mine` | JWT | — | Mga asset na inilalathala ng tumatawag (bilang pangunahin o co-publisher) sa anumang status, pinakabago muna, bawat isa ay may `hasPendingSubmission` |
| GET | `/:id` | Public | — | Kunin ang isang asset na may `version` (bilang ng naaprubahang submission), `hasPendingSubmission`, at, para sa kanta, ang mga field ng kanta sa `detail`. Opsyonal ang token: kapag may token, nagdaragdag ang tugon ng `mySaved`, at makakabasa rin nito ang mga publisher ng asset at ang Server.Admin habang ito ay `pending` o `unpublished` (ang iba ay 404). Ang asset na `removed` ay nagbabalik ng 410 na may `{ removedReason }` |
| GET | `/:id/history` | Public | — | Ang timeline ng naaprubahang submission ng asset, pinakalumang muna: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 kapag wala ang asset o pending pa rin ito |
| GET | `/:id/editable` | JWT | — | Ang snapshot para simulan ang isang edit, sa hugis ng `payload` ng submission: `{ name, description, tags, language, license, detail }`. 404 para sa asset na `pending` o `removed`; ibinabalik lang ang asset na `unpublished` sa mga publisher at reviewer nito |
| POST | `/:id/download` | Public | — | Bilangin ang isang download (hanggang isa lang bawat IP address kada araw) at ibalik ang `{ url, downloadCount }`, kung saan ang `url` ay ang public URL ng `content` file ng asset. Ang asset na walang `content` file ay nagbabalik lang ng `{ downloadCount }`. 404 kapag hindi nalathala |
| POST | `/:id/files/:name/download` | Public | — | Bilangin ang download sa parehong paraan at ibalik ang `{ url, downloadCount }` para sa isang live na file. Ang `:name` ay ang naka-imbak na file name (i-URL-encode ang anumang slash) o ang base name lang nito. 404 kapag hindi nalathala ang asset o walang ganoong file |
| POST | `/:id/unpublish` | JWT | Asset publisher | Itago ang sariling asset ng tumatawag: nagiging `unpublished` ang `published`, nananatili ang mga file at history. Nagbabalik ng `{ status: "unpublished" }`. 404 kapag wala ang asset o hindi publisher ang tumatawag; 400 kapag hindi ito `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Ibalik ang sariling asset ng tumatawag: nagiging `published` ang `unpublished`. Nagbabalik ng `{ status: "published" }`. 404 at 400 gaya ng sa unpublish |
| PUT | `/:id/saved` | JWT | — | I-save o alisin sa naka-save ang nalathalang asset para sa tumatawag. Body: `{ saved }` (boolean). Nagbabalik ng `{ saved }`. 404 kapag hindi nalathala |

## Mga May-akda

Base path: `/commons/authors`

Ang author ay ang pampublikong pahina ng isang writer. Maaaring i-edit ng user ang pahinang naka-link sa kanyang account.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | Ang pahina ng author na naka-link sa tumatawag: `{ id, name, bio, portraitUrl, links, supportLinks }`. Nagbabalik ng `{}` kapag wala ang tumatawag nito |
| GET | `/by-name?name=` | Public | — | Ang pahina ng author na may eksaktong pangalang iyon, sa parehong hugis ng `/mine`. Nagbabalik ng `{}` kapag wala |
| GET | `/:id` | Public | — | Isang pahina ng author kasama ang `songs`, ang mga nalathalang kanta ng author bilang `[{ id, title, year, language, license }]`. 404 kapag wala ang author |
| PUT | `/mine` | JWT | — | Palitan ang `bio` at `links` ng tumatawag. Body: `{ bio, links, supportLinks }`; hanggang 2,000 karakter ang `bio`, at ang `links` at `supportLinks` ay listahan ng hanggang 5 na `{ label, url }` entry na may `http` o `https` URL. Huwag isama ang `supportLinks` para mapanatili ang mga naka-imbak. Nagbabalik ng pahinang na-save. 400 sa validation error; 404 kapag walang pahina ng author na naka-link sa tumatawag |

## Mga Submission {#submissions}

Base path: `/commons/submissions`

Ang submission ay isang mungkahi laban sa isang asset: bagong asset, o pagbabago sa nalathalang asset na ginawa ng publisher nito o ng sinuman. Ang `type` nito ay `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording`, o `removal`, kinukuha mula sa `payload.type` o hinuhulaan. Ang lifecycle na ipinapatupad ng code:

1. **Draft.** Ginagawa ng `POST /` ang submission bilang `draft`. Para sa bagong asset, ginagawa rin nito ang asset bilang `pending`, kasama ang tumatawag bilang publisher. Ine-edit ng `PUT /:id` ang draft.
2. **Mag-upload ng mga file.** Bawat file ay kailangang may karaniwang pangalan para sa role nito sa uri ng asset, gaya ng `demoAudio.mp3` o `tune.abc`. Tawagin ang `POST /:id/postUrl` gamit ang pangalan. Kapag S3 storage ang gamit ng server, ang sagot ay presigned form post: ipadala ang `fields` nito at ang file sa `url` nito, saka itala ang file gamit ang `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Kapag sa disk nag-iimbak ang server, ang sagot ay tumuturo sa `POST /:id/upload/:name` na may `authRequired: true`: ipadala ang parehong multipart form doon gamit ang bearer token, at ang API ang mag-iimbak at magtatala ng file sa iisang hakbang. Ang file na hanggang 1 MB ay maaaring lumaktaw sa dalawa at ipadala nang inline bilang `base64` sa `POST /:id/files`. Nananatiling pribado ang mga upload hanggang maaprubahan.
3. **Isumite.** Vinavalidate ng `POST /:id/submit` ang payload at mga file laban sa uri ng asset at ginagawang `pending` ang submission. Isang pending na submission lang bawat asset, maaaring may 5 pending ang isang user nang sabay, at maaaring magpadala ng 20 submission na lumilikha ng bagong asset (`new`, `translation`, `arrangement`) ang isang user sa kabuuan, maliban kung magtakda ang server ng ibang limitasyon para sa user na iyon.
4. **Review.** Umaaprubahan, humihiling ng pagbabago, o tumatanggi ang reviewer (tingnan ang [Admin (Moderasyon)](#admin-moderation)). Itinatakda ng approve ang `approved`, ginagawang live ang iminungkahing field at mga file, at nilalathala ang asset; ang naaprubahang `removal` ay nag-a-unpublish nito, at ang edit sa unpublished na asset ay nananatili itong unpublished. Ibinabalik ng request changes ang submission sa `draft` na may tala ng reviewer sa `reviewNote`, nananatili ang mga file, para i-edit at isumite muli. Itinatakda ng reject ang `rejected` at binubura ang iminungkahing file, kasama ang asset kung hindi pa ito nalalathala kailanman.
5. **Bawiin.** Ibinabalik ng `POST /:id/withdraw` ang pending na submission sa `draft`, at binubura ng `DELETE /:id` ang draft. Ang status na `withdrawn` ay itinatakda lang ng system, sa mga bukas na submission ng asset na tinanggal sa publiko.

Pinapadalhan ng email ang nagsumite kapag natanggap, naaprubahan, ibinalik para sa pagbabago, o tinanggihan ang submission. Binubura ng nightly job ang mga draft na ginawa nang mahigit 14 na araw na ang nakalipas.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | Ang mga submission ng tumatawag, pinakabago muna, opsyonal na sinasala ayon sa `status`. Nagdaragdag ang bawat row ng `assetType`, `assetName`, at `assetStatus` ng asset, kasama ang `isNewAsset` at `isThirdParty` (ang tumatawag ay hindi isa sa mga publisher ng asset) |
| GET | `/licenses` | JWT | — | Mga license ID na ibinigay sa tumatawag bukod sa karaniwang listahan ng uri ng asset, bilang array ng string (`[]` kapag walang ibinigay sa tumatawag) |
| GET | `/:id` | JWT | Submitter or reviewer | Kunin ang submission sa anumang status, kasama ang `submittedByName`, ang `assetType`, `assetName`, at `assetStatus` ng asset, `isNewAsset`, `isThirdParty`, `files` (ang iminungkahing file, bawat isa ay may naka-sign na `url` na valid nang 2 oras maliban kung nagmumungkahi ng pagtanggal), at `live` (ang kasalukuyang asset na may `files`, `fileUrls`, at editable na `payload`). 404 kapag wala ito o pag-aari ng iba |
| GET | `/:id/preview?token=` | Public | — | Ang parehong payload ng `GET /:id`, para sa product preview na nakapaloob sa review screen, na hindi nagpapadala ng session. Kailangan ang naka-sign na `token` mula sa `previewUrl` na ibinalik ng `GET /commons/admin/submissions/:id` (valid nang 2 oras); 404 kung walang wastong token |
| POST | `/` | JWT | — | Magsimula ng draft. Body: `{ assetType, payload, note }` para sa bagong asset, o `{ assetId, payload, note }` para magmungkahi ng pagbabago sa umiiral na asset. Ang `payload` ay `{ name, description, tags, language, license, type, detail }`, kung saan ang `detail` ay naglalaman ng sariling field ng uri ng asset. Nagbabalik ng `{ submissionId, assetId, status: "draft" }`. 400 kapag walang `assetId` o kilalang `assetType` na ipinadala; 404 kapag wala ang asset o `removed` ito |
| PUT | `/:id` | JWT | Submitter or reviewer | I-update ang draft. Body: `{ payload, note }`; ang `payload` na ipinadala ay ganap na pumapalit sa naka-imbak. Nagbabalik ng 204. 400 kapag hindi `draft` ang submission |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Kunin ang instruksyon sa pag-upload para sa isang file ng draft. Body: `{ name, contentType }`; ang `name` ay dapat pangalan ng file na tinatanggap ng uri ng asset (400 kung hindi). Nagbabalik ng `{ url, fields, method: "POST" }`: kapag S3 storage, presigned form post na nag-e-expire sa loob ng 1 oras at nakatali sa size limit ng file na iyon; kapag disk storage, ang `upload/:name` URL at `authRequired: true`. 400 kapag hindi `draft` ang submission |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | I-upload ang isang file ng draft sa pamamagitan ng API: multipart form data na may iisang `file` field, hanggang 50 MB (413 kapag higit doon). Iniimbak ang file bilang pending at tinatalâ ito, at ibinabalik ang file record. 400 kapag walang laman o kulang ang `file`, hindi tinatanggap ng uri ng asset ang `:name`, o hindi `draft` ang submission |
| POST | `/:id/files` | JWT | Submitter or reviewer | Itala ang iminungkahing file sa isang draft. Body: `{ name, sizeBytes, contentHash }` pagkatapos ng presigned upload, `{ name, action: "remove" }` para magmungkahi ng pagtanggal ng live na file, o `{ name, contentType, base64 }` para mag-upload nang inline (limitasyong 1 MB). Ang naka-imbak na `action` ay `replace` kapag may live na file ng ganoong pangalan, kung hindi ay `add`. Nagbabalik ng file record na `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 para sa pangalang hindi tinatanggap ng uri ng asset, pagtanggal ng file na hindi live, o submission na hindi `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Ipadala ang draft para sa review: nagiging `pending` ang `draft`. Nagbabalik ng `{ status: "pending" }`. 400 na may bawat problema sa validation na nakalista sa `errors` (kinakailangang field, license, attestation, mga patakaran sa file, isang naitalang file na hindi kailanman na-upload); 409 kapag may identical na file na nalathala na sa ilalim ng ibang asset, o may pending na ibang submission para sa parehong asset; 429 kapag may 5 pending na submission na ang nagsumite o naabot na nito ang limitasyon ng bagong asset |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Ibalik ang pending na submission sa `draft` para maaari itong i-edit o burahin. Nagbabalik ng `{ status: "draft" }`. 400 kapag hindi `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Alisin ang iminungkahing file sa draft, pareho ang record at ang pending na upload. Nagbabalik ng 204. 400 kapag hindi `draft` ang submission |
| DELETE | `/:id` | JWT | Submitter or reviewer | Burahin ang draft at ang iminungkahing file nito. Kung hindi kailanman nalathala ang asset at walang ibang bukas na submission, nabubura rin ang asset. Nagbabalik ng 204. 400 kapag hindi `draft` ang submission |

## Mga Ulat

Base path: `/commons/reports`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Mag-file ng ulat tungkol sa nilalaman ng library. Opsyonal ang token. Body: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. Kinakailangan ang `contentText` (ang iniuulat) at `details`; ang `reason` ay `copyright` (default), `ai`, `policy`, `quality`, o `other`; ang ulat sa copyright ay nangangailangan din ng `name`, `email`, `signature`, at `reporterRole`. Kapag ang naka-sign in na tumatawag ay nagpadala ng `reporterRole: "writer"`, naghahain ito ng writer request: `assetId` at `details` lang ang kailangan, at `copyright` ang `reason` maliban kung `other` ang ipinadala. Nagbabalik ng `{ id }` at nagpapadala ng email ng kumpirmasyon sa address ng ulat. 400 kapag may kulang na kinakailangang field; 429 pagkatapos ng 3 ulat sa loob ng isang oras mula sa isang IP address o isang email (hindi ipinatutupad kapag tumatakbo ang API sa `dev` environment nito) |

Nililista, kinukuha, at nireresolba ng mga server admin ang mga ulat sa pamamagitan ng mga admin route sa ibaba.

## Admin (Moderasyon) {#admin-moderation}

Base path: `/commons/admin`

Ang moderation API sa likod ng Commons tab ng Server Admin page ng B1Admin. Pinangkat ang mga row ayon sa ayos ng screen na iyon: ang review queue, mga ulat, mga asset, saka maintenance. Tingnan ang [Pagpapatunay at Access](#authentication-and-access) para sa kahulugan ng Reviewer at Server.Admin, at kung bakit pampubliko ang ilang ruta rito.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | Sinasabi sa client kung aling mga kagamitan sa moderasyon ang ipapakita nang hindi nagdudulot ng 401. Nagbabalik ng `{ admin: false, musicEditor: false }` sa mga anonymous na tumatawag at ordinaryong user, at `{ admin, musicEditor, pendingCount }` sa server admin o music editor |
| GET | `/types` | Public | — | Ang registry ng uri ng asset: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | Ang review queue sa bawat uri ng asset: mga submission sa `status` (default na `pending`), pinakamataas ang triage score muna at saka pinakamatanda, 100 bawat pahina. Sinasala ayon sa `product` o `assetType`. Hindi kasama sa mga row ang `payload` at nagdaragdag ng `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate`, at, para sa mga kanta, isang `song` na buod |
| GET | `/submissions/:id` | JWT | Reviewer | Detalye ng review para sa isang submission: ang submission kasama ang iminungkahing `files` (naka-sign na URL), ang `live` na asset (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` laban sa live na bersyon), `qualityDetail`, `submitterStats`, ang `detailFields` at `attestations` ng uri ng asset, at `previewUrl` kapag may product preview ang uri. 404 kapag wala ang submission o ang asset nito |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Aprubahan ang pending na submission at ilathala ito. Opsyonal na body: `{ note, declineFiles }`, kung saan ang `declineFiles` ay `[{ name, reason }]` na nagpapangalan sa iminungkahing file na iiwanan. Nagbabalik ng `{ status: "approved", assetId, declined }`. 400 kapag hindi `pending` ang submission, tinanggal na ang asset, o di-wasto ang `declineFiles`; 403 kapag inaprubahan ng music editor ang pagbabago sa karapatan |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Ibalik ang pending na submission sa `draft` na may tala para sa nagsumite. Body: `{ note }` (kinakailangan; ang unang 500 karakter ang itinatago). Walang nilalathala o itinatapon. Nagbabalik ng `{ status: "draft" }`. 400 kapag walang tala; 404 para sa hindi kilalang submission; 409 kapag hindi `pending` ang submission |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Tanggihan ang pending na submission. Body: `{ reason, note }`, kapwa kinakailangan; ang `reason` ay `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete`, o `other`. Binubura ang iminungkahing file at, kapag wala pang nalathala kailanman, ang asset. Nagbabalik ng `{ status: "rejected" }`. 400 kapag may kulang na field o hindi `pending` ang submission |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Ihatid ang isang pending na upload sa mga review player at image tag, na hindi nagpapadala ng token. Gumagana lang sa `exp` at `sig` na mga value ng naka-sign na file `url` (ibinibigay kapag disk ang storage ng server, valid nang 2 oras) at habang `draft` o `pending` ang submission; kung hindi, 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Ilista ang mga ulat, pinakamatanda muna, opsyonal na sinasala ayon sa `status` (`open`, `reviewing`, `resolved`) at `reason`. Nagdaragdag ang bawat row ng `assetName` at `assetStatus` ng naka-link na asset |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Kunin ang bukas na ulat: nagiging `reviewing` ang `open`, na ang tumatawag ang `reviewedBy`. Nagbabalik ng `{ status: "reviewing" }`. 400 kapag hindi `open` ang ulat |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Resolbahin ang ulat. Body: `{ resolution, action, note }`; ang `resolution` ay `upheld`, `dismissed`, o `duplicate`, at ang `action` ay `none` (default), `unpublish`, o `remove`, na ipinapatupad sa naka-link na asset. Nagpapadala ng email sa nag-ulat, at sa mga publisher ng asset kapag tinanggal ito sa publiko. Nagbabalik ng `{ status: "resolved" }`. 400 para sa hindi kilalang value, ulat na nareresolba na, o aksyon sa ulat na walang naka-link na asset |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Mag-browse ng mga asset sa anumang status, pinakahuling nabago muna, 100 bawat pahina. Tumutugma ang `q` sa bahagi ng pangalan o eksaktong asset id. Nagdaragdag ang bawat row ng `publishers` (`[{ id, name }]`), `publisherName`, at `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Palitan ang mga publisher ng asset. Body: `{ userIds }`, listahan ng hanggang 20 user id; ang una ang nagiging pangunahing publisher, at ang iba ang co-publisher. Nagbabalik ng `{ publishers: [{ id, name }] }`. 400 para sa maling listahan |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Itago ang nalathalang asset: nagiging `unpublished` ang `published` na may reason na `policy`, nananatili ang mga file at history. Nagbabalik ng `{ status: "unpublished" }`. 400 kapag hindi `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Ibalik ang unpublished na asset: nagiging `published` ang `unpublished`. Nagbabalik ng `{ status: "published" }`. 400 kapag hindi `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Tanggalin nang tuluyan sa publiko ang asset. Body: `{ reason }`, `copyright` o `policy`. Binubura ang mga file nito, minamarkahang `withdrawn` ang mga bukas nitong submission, at itinatakda ang status sa `removed`; pinananatili ang id para sumagot ang `GET /commons/assets/:id` ng 410 na may reason. Nagbabalik ng `{ status: "removed" }`. 400 para sa ibang reason o asset na tinanggal na |
| POST | `/assets/:id/feature` | JWT | Server.Admin | I-toggle ang `featured` flag ng asset. Nagbabalik ng `{ featured }` na may bagong value |
| GET | `/authors?q=` | JWT | Server.Admin | Maghanap ng mga manunulat ayon sa pangalan: `[{ id, name, userId, userName }]`, kung saan ang `userId` ay ang naka-link na account o null. Kailangan ng `q` ng hindi bababa sa 2 character, kung hindi ay `[]` |
| POST | `/authors/link` | JWT | Server.Admin | I-link ang isang account sa isang manunulat para maiedit ng taong iyon ang pahina ng manunulat, o i-unlink ito. Body: `{ name, userId }`, na may `userId: null` para mag-unlink. Nagbabalik ng `{ id, name, userId, userName }`. `400` para sa nawawalang pangalan o maling id, `404` kapag hindi nahanap ang manunulat o account, `409` kapag sumasalungat ang link sa umiiral na link |
| POST | `/songs/:id/listen` | JWT | Reviewer | Itala ang listen gate para sa kanta. Body: `{ keys }`, listahan ng hanggang 12 pangalan ng key gaya ng `G`, `Bb`, o `F#m`. Nagiging `sunday-ready` ang kanta kapag sinasaklaw ng mga key ang bawat nalathalang key at may score, chord, at slide ang kanta; ang walang lamang listahan ay nagbubura ng record at ibinabalik ang kinuwentang tier. Nagbabalik ng detalye ng kanta. 400 para sa maling listahan; 404 kapag wala o tinanggal na ang kanta |
| POST | `/sync-audio` | JWT | Server.Admin | Maintenance, walang body. Para sa bawat nalathalang kanta na mayroon nang nakarehistrong audio output, inililista ang folder na `output/audio` ng kanta sa storage at inirerehistro ang anumang `.zip` o `.m4a` na file doon na wala pang file record. Nagbabalik ng `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Maintenance, para sa publish job ng content pipeline pagkatapos nitong i-upload ang nabuong mga file ng kanta. Body: `{ ids }`, 1 hanggang 20 song id (400 kung hindi). Para sa bawat kanta, inirerehistro nito ang nabuong mga file na makikita sa `output/` folder ng package, binubura ang record ng nabuong mga file na wala na, at pinupunan mula sa mga ito ang `scoreSource`, `confidence`, `singTimeSeconds`, at blangkong `bpm` o `songKey`. Nagbabalik ng mapa ng song id hanggang `{ added, removed }`, o `null` para sa kantang walang package na mababasa. Sa unang pagrehistro ng nabuong mga file ng isang kanta, natatanggap ng nagsumite ang approval email na pinigil ng approve |
| POST | `/score-missing` | JWT | Server.Admin | Maintenance, walang body. Pinapatakbo ang LLM quality scorer sa hanggang 8 kanta na walang quality score, o may completeness-heuristic lang na score, at iniimbak ang resulta bilang triage score na para sa reviewer lang. Nagbabalik ng `{ scored, remaining }`; ang `remaining` ay 1 habang may kantang naghihintay, kaya ulitin ang tawag hanggang maging 0. 503 kapag walang naka-configure na LLM API key ang server |

Ang tatlong maintenance route ay nag-aayos o nagpupuno ng data at hindi bahagi ng normal na moderasyon. Server admin lang ang makakapagpatakbo nito, at 403 ang makukuha ng music editor. Walang tawag sa API ang nag-iiskedyul ng `sync-audio` o `score-missing`; ligtas na ulitin ang dalawa. Ang `sync-output` ay tumatakbo rin nang walang tawag: isang timer ang nagpapatupad ng parehong sync kada 30 minuto sa mga nalathalang kanta na naaprubahan sa nakaraang 7 araw.

## Mga Kaugnay na Pahina

- [Content Commons](../../architecture/commons.md) — Ang data model ng asset, ang lifecycle ng submission, at kung nasaan ang moderasyon
- [Endpoint Reference](./index.md) — Base URL, mga kumbensyon sa request, at index ng module
- [Authentication & Permissions](./authentication.md) — Daloy ng login, JWT, at modelo ng permiso
- [WorshipCommons Overview](../../../worship-commons/index.md) — Kung ano ang hitsura ng library para sa mga simbahan at writer
