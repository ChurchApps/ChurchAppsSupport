---
title: "Audit Log at mga Batch na Maaaring I-undo"
description: "Sakop ang audit log ng Api na nagtatala ng bawat pagbabagong ginawa ng user sa lahat ng module, at kung paano maibabalik ang mga import batch row by row sa B1 Admin."
---

# Audit Log at mga Batch na Maaaring I-undo

<div class="article-intro">

Bawat mutation na sinimulan ng user sa Api ay naitatala -- sino, ano, kailan, at saan galing -- sa lahat ng module, nang walang anumang per-controller wiring. Sa ibabaw ng ledger na ito ay may batch layer: ang isang import o bulk action ay maaaring i-tag bilang batch at pagkatapos ay **i-undo** row by row, sa estilo ng Planning Center. Pareho silang nakatira sa iisang table na `auditLogs` sa membership database at pinapatakbo nang buo mula sa iisang choke point, ang `BaseController.actionWrapper`. Inilalarawan ng pahinang ito kung ano ang naa-audit, kung saan nakaimbak ang datos, ang mga trade-off sa performance na humubog dito, at kung paano ligtas na binabaligtad ng undo ang isang batch nang walang cross-database transaction.

</div>

## Pangkalahatang-ideya

```
every mutating request (POST/PUT/PATCH/DELETE)
        │
        ▼
BaseController.actionWrapper ──▶ derive {module, entityType, category, action}
        │                         from req.baseUrl + method  (AUDIT_REGISTRY = overrides/opt-outs only)
        │
        ├─ normal mode ─────────▶ run action ─▶ await AuditLogHelper.log(after-values)  ──┐
        │                                        (deletes also capture a before-image)     │
        │                                                                                  ▼
        └─ X-Batch-Id present ──▶ snapshot before-images (strict) ─▶ run action ─▶ audit rows tagged batchId
                                                                                           │
                                                                                           ▼
                                                             auditLogs  (membership DB, one table, all modules)
                                                                                           │
   POST /membership/batches/:id/undo ──▶ BatchUndoHelper ──▶ walk rows reverse, per entity ┘
                                          conflict guard → restore / delete / re-insert
```

Dalawang estruktural na katotohanan ang nagtutulak sa lahat ng nasa ibaba:

1. **Ang controller layer lamang ang lugar na nakakaalam ng actor.** Hindi nakikita ng mga repository ang `AuthenticatedUser`; ang mga controller lamang ang may hawak ng `au`. Dumadaan ang bawat controller ng bawat module sa `BaseController.actionWrapper`, kaya doon kumakabit ang audit -- walang pagbabago sa mga signature ng repo kahit saan.
2. **Iisang table ang para sa lahat ng module.** Ang mga audit row para sa giving, attendance, content, at iba pa ay lahat isinusulat sa `auditLogs` ng membership DB sa pamamagitan ng `RepoManager.getRepos("membership")`, kahit mula sa isang non-membership controller. Nananatiling iisang query ang "Lahat ng binago ni Jane ngayong araw."

## Ano ang naa-audit

**Naka-on bilang default ang audit para sa bawat mutating verb sa bawat route**. Kinukuha ng `actionWrapper` ang mga audit field mula sa request nang walang per-route config:

| Field | Nagmula sa |
|-------|--------------|
| `module` | `this.moduleName` (ang module na may-ari) |
| `entityType` | singularized na huling segment ng `req.baseUrl` (hal. `/membership/people` → `person`) |
| `category` | default ay `entityType` |
| `action` | `${entityType}_saved` para sa `POST /`, `${entityType}_deleted` para sa `DELETE /:id`, kung hindi ay `${entityType}_${method}:${routePath}` para awtomatikong makuha ang mga non-CRUD sub-route (hal. `task_post:/:id/move`) |

Ang `BaseController.AUDIT_REGISTRY` ay **para lamang sa mga override at opt-out** -- hindi ito allowlist. Lumalabas ang isang route dito para palitan ang category/entityType nito, para ideklara ang `{ dbModule, table }` (na nagpapagana ng batch at undo), para markahan itong `sensitive` (i-audit ang mga anonymous na mutation), o para patayin ito gamit ang `optOut: true`.

**Opt-out list** (mga firehose write path na magpapalunod sa ledger): ang `visits` / `visitsessions` / `sessions` / `checkin` ng attendance (ang Sunday check-in storm) at ang `messages` / `connections` / `devices` ng messaging (chat at presence). Lahat ng iba ay nag-log.

**Mga bulk endpoint** (`people/bulk-delete`, `people/bulk-update`, `groupmembers/bulk-add`, `groupmembers/bulk-remove`) ay nakarehistro sa `BULK_ROUTES` at naglalabas ng **isang audit row bawat naapektuhang id**, kaya ang import na 10k tao ay gumagawa ng 10k row -- ang ganitong granularity bawat entity ang eksaktong nagpapagana sa pag-undo ng batch.

**Mga anonymous na mutation** (`actionWrapperAnon` -- guest giving, guest registration, form submission) ay naa-audit lamang para sa mga route na minarkahang `sensitive` sa registry, isinusulat na may `userId="anonymous"` kasama ang client IP. Nangunguna ang mga donasyon sa listahan; ang path na ito ay may tunay na kasaysayan ng regression.

### Pagtatago ng sikreto at mga limitasyon sa laki

Bago i-store ang anumang `details` payload, pinapatakbo ng `AuditLogHelper.capDetails()` ang `sanitizeAuditValue()` (`membership/helpers/AuditRedaction.ts`) dito:

- **Tinatakpan ang mga sikretong key.** Inihahambing ng `isSensitiveName()` ang mga pangalan ng field nang walang case o separator, kaya magkapareho ang `api_key`, `apiKey`, at `API-KEY`. Anumang pangalang naglalaman ng sensitibong bahagi (`password`, `secret`, `token`, `credential`, `privatekey`, `accountnumber`, `cvv`, ...), nagtatapos sa code gaya ng `authCode` o `securityCode`, o eksaktong `pin`, `otp`, o `auth` ay pinapalitan ng `"[redacted]"`. Kung magdadagdag ka ng field na may hawak na sikreto, pangalanan ito para tumugma rito, o palawakin ang pattern.
- **Tinatakpan ang mga sikretong setting ayon sa key nila.** Pinapangalanan ng settings row ang sikreto sa `keyName` at iniimbak ito sa `value`, kaya tinatakpan ang `value` kapag sensitibo ang `keyName`.
- **Ang log ng account route ay mga id lamang.** Ang password, email, at MFA route ay lumalabas sa awtomatikong row at nagsusulat ng sarili nilang security row, kaya hindi kailanman umaabot sa generic na landas ang mga credential.
- **Nililinis ang mas lumang row.** Ang nightly na `scrubCredentials()` job ay nag-aaplay ng parehong patakaran sa mga row na naisulat bago ang mga ito. Nilalaktawan ng undo ang anumang `[redacted]` na value sa halip na isulat itong muli.
- **Inaalis ang malalaking scalar.** Anumang `data:` URI o string na higit sa 4 KB (base64 na larawan, blob) ay nagiging `"[stripped]"`.
- **Nilalimitahan ang sobrang laking row.** Kung lumampas sa ~64 KB ang serialized JSON, pinapalitan ang buong payload ng `{ truncated: true }`. Nakikita pa rin ang mga truncated na row -- pero **hindi na ma-undo** (walang before/after image na mapagbabalikan).

## Saan nakaimbak ang datos

Iisang table na `auditLogs`, pag-aari ng **membership** module, ang sumusuporta sa lahat ng module. Mga column: `id, churchId, userId, category, action, entityType, entityId, details (JSON string), ipAddress, module, batchId, created`. Naka-index ito ayon sa batch at entity, at nasa tabi nito ang table na `batches`. Gaya ng bawat church table, parehong nasa sariling SQLite file ng simbahan ang mga ito (tingnan ang [Database](../api/database.md)). Umiiral ang column na `module` para manatiling mafi-filter ang mga banggaan ng `entityType` sa iba't ibang module (may `note` at `setting` sa ilang module), at ang entity index ang nagpapagana sa parehong per-entity history at sa conflict guard ng undo.

Ang mga cross-module write ay dumadaan sa `RepoManager.getRepos("membership")` mula sa loob ng wrapper. Sinadya ang pagkakasunod: **nagko-commit muna ang pangunahing write, at pangalawa ang audit insert.** Sa normal mode, nilalamon ang error ng audit insert (`console.error`, kinukuha ng Sentry) -- advisory ang audit at hindi dapat magpabigo sa request ng user. Sa **batch mode** ay mahigpit ito (tingnan sa ibaba).

:::info Bakit hindi trigger, CDC, o per-module table?
- **Hindi alam ng database trigger kung sinong user ang gumagawa** (walang `au` ang connection), at mangangailangan ng pagpapanatili ng trigger set sa file ng bawat simbahan.
- **Ang change data capture** ay isang buong proyekto sa imprastruktura na may parehong problema sa pagkakakilanlan ng actor.
- **Ang pag-thread ng `userId` sa bawat repo** ay gagalaw sa daan-daang file para ilipat ang impormasyong mayroon na ang controller layer.
- **Ang per-module audit table** ay magdudulot ng 7× na plumbing at fan-out query para sa anumang tanong na cross-module. Ang isang table sa controller choke point ang pinakamaliit na disenyong nakakakuha pa rin ng actor.
:::

## Performance

Sinadyang mura ang hot path; binabayaran lamang ang gastos kung saan ito may silbi.

- **Walang read-before-write sa normal na update.** Hindi nilo-load ng regular na save ang lumang record. Ang **mga after-value na ipinasa** ay nakaimbak sa `details.after`; binubuo ng UI ang luma→bago sa *oras ng pagtingin* sa pamamagitan ng pag-diff sa nakaraang audit row ng entity. Isang query sa oras ng pagtingin, zero na gastos sa oras ng pagsulat. Ang mga field na hindi pa nagagalaw mula nang ilunsad ay walang ipinapakitang "lumang" value -- katanggap-tanggap ito.
- **May before-image ang mga delete.** Ang `DELETE /:id` sa isang registry route na may `{ dbModule, table }` ay unang naglo-load ng row nang generic at iniimbak ito sa `details.before`. Bihira ang mga delete at ang before-image ang buong forensic value nito.
- **Ang batch mode lamang ang sistematikong read-before-write**, at opt-in ito -- ang bulk/import operation ay mahal na sa simula, kaya ang N snapshot read ang bayad para sa undo.
- **Hinihintay ang mga audit insert.** Kinokolekta ng `actionWrapper` ang mga log promise at `await Promise.allSettled(...)` bago bumalik. Ito ang pinakamahalagang invariant: sa Lambda, nagfi-freeze ang container sa sandaling bumalik ang response, kaya nawawala nang tahimik ang insert na hindi hinihintay. Ang "fire and forget" dito ay nangangahulugang *hindi nagpapabagsak ng request ang mga error*, hindi *huwag itong hintayin* -- at ang isang insert sa mainit nang membership pool ay ~1–3 ms.

## Mga batch at undo

Ang **batch** ay nagpapangkat ng hanay ng mutation para masuri at mabaligtad nang sabay. May dalawang paraan para magbukas nito:

- **Tahasan:** `POST /membership/batches { label, source }` ay nagbabalik ng `batchId`. Ipinapadala ng client (B1Transfer, isang B1Admin import UI) ang `X-Batch-Id: <id>` sa bawat kasunod na save/delete. Isinasara ng `POST /membership/batches/:id/complete` ang batch at itinatala ang `itemCount`.
- **Hindi tahasan:** ang apat na bulk endpoint ay nagbubukas, pumupuno, at nagko-complete ng sarili nilang batch sa loob ng iisang request, at ibinabalik ang `batchId` sa response.

Ang table na `batches` (membership DB): `id, churchId, userId, label, source, status (open|completed|undone|partial|failed), itemCount, created, completedAt, undoneAt`.

### Mahigpit ang batch mode

Kapag may `X-Batch-Id`, hinihigpitan ng `actionWrapper` ang bawat guard (`writeBatchAuditRows`):

1. Dapat umiiral ang batch, `open`, at kabilang sa `au.churchId` -- kung hindi, **403**.
2. Dapat batch-capable ang route (`{ dbModule, table }` sa registry) -- kung hindi, **400**.
3. Bago tumakbo ang action, nilo-load ang before-image ng lahat ng apektadong id sa **isang** query na `WHERE id IN (...) AND churchId = ?`. Kapag pumalya ang snapshot read na ito, **mabibigo ang request sa 500 at hindi tatakbo ang action** -- hindi dapat gumawa ng ledger na hindi ma-undo nang tahimik ang batch mode. (Sa normal mode, sa kabilang banda, best-effort ito at nilalamon ang mga error sa snapshot.)
4. Pagkatapos magtagumpay ang action, isang audit row bawat entity ang isinusulat na may `batchId`, `details.before`, at `details.after`, kasama ang tahasang **create marker** para sa mga row na ginawa ng batch.

### Undo

`POST /membership/batches/:id/undo` (pahintulot: ang gumawa ng batch o `Permissions.server.admin`). Tumatanggi ito kung hindi `completed` ang batch o kung mas luma ito sa **30-araw na undo window**. Pagkatapos, ginagawa ng `BatchUndoHelper.undo()` ang sumusunod:

1. Ina-load ang mga audit row ng batch at **pinapangkat ayon sa `(module, entityType, entityId)`.** Ang entity na ginalaw nang ilang beses sa loob ng iisang batch ay binabaligtad **nang minsan**, pabalik sa tunay nitong estado bago ang batch -- ang pinakaunang before-image, o isang delete kung ginawa ito ng batch. Dahil dito hindi basta inuulit ng undo ang bawat row: ang pagbabalik sa intermediate na snapshot sa kalagitnaan ng batch ay mali.
2. Para sa bawat entity, pinapatakbo muna ang **conflict guard**: tinatanong ng `auditLog.hasLaterModification()` kung may *mas bagong* audit entry para sa parehong `(module, entityType, entityId)` sa labas ng batch na ito. Kung mayroon, na-edit ang entity pagkatapos ng import -- **nilalaktawan at iniuulat ito**, hindi kailanman sinusulatan. Ginagamit nito ang mismong audit log bilang detector ng pagbabago; walang kailangang `modifiedAt` column sa anumang table.
3. Binabaligtad ayon sa naitalang op, kinukuha ang `{ dbModule, table }` mula sa registry at gumagamit ng generic na Kysely write:
   - **created** → hard-delete ang row.
   - **updated** → isulat pabalik ang `details.before`.
   - **deleted** → ibalik ang `details.before` (update-or-insert kung may row na muling lumitaw na may ganoong id).
4. Ina-audit din ang bawat pagbabalik (`action: "<entityType>_undone"`, walang `batchId` -- ang undo ng undo ay labas sa saklaw).

Pinipili ang op mula sa tahasang **create marker**, hindi hinuhulaan mula sa kawalan ng before-image -- ang legitimately na walang lamang before-image o truncated na row ay hindi dapat mapagkamalang create.

Ang resulta ay `{ restored, skippedConflicts: [...], failed: [...], status }`; lilipat ang batch sa `undone` (malinis) o `partial`. **Walang transaction na nakabalot sa buong undo** -- best-effort ang undo bawat row, ang parehong limitasyong idinodokumento ng Planning Center para sa mga merged profile.

:::warning Kailangan ng mga side-effect entity ng `onUndo` hook
Ang pagbabaligtad ng create ng `groupMember` ay dapat ding magsulat ng `groupMemberHistory` ("left"), kung hindi ay tahimik na masisira ang churn analytics -- isang standing na invariant ng workspace. Ang ganitong entity ay nagre-rehistro ng `onUndo` callback sa `AUDIT_REGISTRY` na nagbabalik ng `true` kapag ganap na nitong nahawakan ang pagbabaligtad, para lampasan ang generic na path. Ang `groupMembers` ang pangunahing halimbawa (naka-key sa row id sa tahasang path pero sa `personId` sa bulk endpoint, at sinusubaybayan ang history sa bawat add at remove).
:::

## Mga surface ng consumer

Parehong **ginagawa pa** ang dalawang admin surface; ito ang layunin:

| Surface | Repo | Layunin |
|---------|------|---------|
| **Audit Log page** | B1Admin (ManageChurch → Audit Log) | I-filter ayon sa module/category/user/entity at ipakita ang luma→bagong diff -- para sa mga edit, sa pag-diff sa nakaraang entry ng entity; para sa mga delete, mula sa `details.before`. Pinapagana ng `GET /membership/auditlogs`, at pinoprotektahan ng `Permissions.server.admin`. |
| **Batches page** | B1Admin (parehong Settings hub) | Ilista ang mga batch kasama ang status at bilang, **View Results** (ang audit row ng batch sa pamamagitan ng `GET /membership/batches/:id/results`), at isang **Undo** button na nagpapakita ng ulat ng mga nilaktawang conflict / pumalpak na item. |
| **Import batches** | B1Transfer | Magbukas ng batch, ipadala ang `X-Batch-Id` sa normal nitong save call, at i-complete sa dulo -- nagiging maaaring i-undo ang mga import nang walang bagong import endpoint. Nananatili ang legacy na `importKey` bilang creates-only na lineage marker, at napalitan na ito para sa undo. |

## Mga paalala na hindi dapat masira ng susunod na pagbabago

- **Dapat manatiling hinihintay ang mga audit insert.** Ang hindi hinihintay na `AuditLogHelper.log(...)` ay nawawala sa Lambda freeze. Kolektahin ang mga promise at `await Promise.allSettled` bago bumalik.
- **Inaalis ng Kysely ang `undefined` sa `.set()`/`.values()`.** Sa restore, ang column na nilinis ay mananatiling hindi nagbabago. Ginagawang tahasang `null` ng `BatchUndoHelper` ang bawat absent na field (`nullify`) -- huwag itong lampasan para sa "mas mabilis" na direktang write.
- **Dapat manatiling mas malayo ang retention sa undo window.** Tumatakbo ang `AuditLogRepo.deleteOld()` sa nightly timer (default na 365-araw na retention); 30 araw ang undo window. Kung bumaba kailanman ang retention patungo sa window, mabubura ang undo ledger sa ilalim ng mga bukas na batch.
- **Hindi maaaring i-undo ang mga truncated na row.** Walang before/after image ang payload na `{ truncated: true }`; iniuulat ito ng undo bilang `failed`, at hindi ito nanghuhula.
- **Ang pagkakasunod ay module-write-then-audit.** Huwag kailanman ilipat ang audit insert sa unahan ng totoong write, at panatilihin itong mahigpit-sa-batch / advisory-sa-normal.

## Imbentaryo ng mga file

| Bahagi | Mga file |
|------|------|
| Wrapper / registry | `Api/src/shared/infrastructure/BaseController.ts` (`AUDIT_REGISTRY`, `BULK_ROUTES`, `actionWrapper`, `actionWrapperAnon`, snapshot + write-rows) |
| Undo engine | `Api/src/shared/infrastructure/BatchUndoHelper.ts` |
| Audit helper | `Api/src/modules/membership/helpers/AuditLogHelper.ts` (`log`, `capDetails`/`sanitizeValue`, `diffFields`, `getClientIp`) |
| Mga controller | `Api/src/modules/membership/controllers/AuditLogController.ts`, `BatchController.ts` |
| Mga model / repo | `Api/src/modules/membership/models/AuditLog.ts`, `Batch.ts`; `repositories/AuditLogRepo.ts` (`loadFiltered`, `loadForBatch`, `hasLaterModification`, `deleteOld`), `BatchRepo.ts` |
| Admin UI (ginagawa pa) | B1Admin Audit Log + Batches pages; B1Transfer import-batch header |

## Mga Kaugnay na Pahina

- [Module Structure](../api/module-structure.md) -- kung paano naaabot ng non-membership controller ang membership repo sa pamamagitan ng `RepoManager`
- [Giving](./giving.md) -- ang mga donation write path na naa-audit bilang `sensitive` kahit anonymous
- [Membership Endpoints](../api/endpoints/membership.md) -- ang REST surface na may dalang `X-Batch-Id` at naglalantad ng `/auditlogs` at `/batches`
