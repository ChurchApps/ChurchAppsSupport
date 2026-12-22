---
title: "Database"
description: "Alamin kung paano iniimbak ng ChurchApps API ang datos sa SQLite: isang shared directory database kasama ang isang file para sa bawat simbahan, kung paano ina-upgrade ang mga file, at kung paano nagqu-query ang mga repository sa mga ito."
---

# Database

<div class="article-intro">

Iniimbak ng ChurchApps API ang lahat sa **SQLite**. May hawak ang isang shared directory database ng mga account at listahan ng mga simbahan, at bawat simbahan ay may sariling database file. Gumagana sa ganitong paraan ang lokal na development, mga self-hosted na install, ang demo site, at ang production. Walang database server na kailangang i-install.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang **Node.js 24** -- tingnan ang [Prerequisites](../setup/prerequisites.md). Built-in sa Node ang SQLite, kaya wala nang kailangan pa
- I-set up ang API -- tingnan ang [Local API Setup](./local-setup.md)

</div>

:::info
Bago ang Disyembre 2026, gumagamit ang API ng isang MySQL database bawat module. Hindi na suportado ang MySQL, at wala na ang mga setting na `*_CONNECTION_STRING`, ang `tools/migrations/`, at ang mga command na `yarn migrate`.
:::

## Pangkalahatang-ideya ng Arkitektura

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Sa loob ng file ng simbahan, ang pangalan ng bawat table ay nagsisimula sa module nito:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Mga Pangunahing Desisyon sa Disenyo

- **Isang file bawat simbahan** -- Nasa file na pinangalanan ayon sa church ID ang datos ng isang simbahan. May column na `churchId` ang bawat table, at tinatanggihan ng file ang mga row na kabilang sa ibang simbahan.
- **Isang shared directory** -- Nasa `shared.sqlite` ang mga bagay na kailangang mahanap bago mapili ang simbahan, o hindi kabilang sa iisang simbahan lamang: mga user at ang kanilang koneksyon sa simbahan, mga simbahan, sign-in at OAuth record, mga public domain at subdomain route, mga catalog ng Bible at awit, at ang [Content Commons](../architecture/commons.md).
- **Eksklusibong pagmamay-ari ng module** -- Binabasa at isinusulat lamang ang mga table ng isang module ng sariling code ng module na iyon. Kapag kailangan ng ibang module ang datos, tinatawagan nito ang gateway ng module na may-ari sa halip na direktang mag-query sa mga table nito -- tingnan ang [Cross-Module Communication](./module-structure.md#cross-module-communication).
- **Repository pattern nang walang ORM** -- Dumadaan ang lahat ng data access sa mga repository class na bumubuo ng typed SQL gamit ang Kysely query builder.

### Paano naaabot ng query ang file nito {#how-a-query-reaches-its-file}

Gumagamit ang mga repository ng plain na pangalan ng table (`people`, hindi `membership_people`). Ibinabalik ng `getDb()` ng module ang isang Kysely instance mula sa `KyselyPool`, na nagpapadala ng query sa shared directory o sa file ng kasalukuyang simbahan, at dinaragdagan ang module prefix sa daan.

Sumusulat pa rin ang mga repository ng SQL na nakaayon sa MySQL, at isinasalin ito ng API sa SQLite bago patakbuhin. Patakbuhin ang `yarn test:sqlite` at `yarn test` pagkatapos baguhin ang isang query, lalo na kung may raw SQL ito.

Sa production at demo, tumatakbo ang API sa AWS Lambda at ang isang pribadong worker server ang may hawak ng mga file. Sa lokal at sa self-hosted na server, iisang Node process ang gumagawa ng lahat.

## I-set up ang Lokal na Datos {#set-up-local-data}

Gumagawa ang `yarn dev` ng walang lamang database sa ilalim ng `.storage/development` sa unang pagtakbo nito. Pinamamahalaan ng mga sumusunod na command ang datos na ito. Ihinto muna ang dev server:

| Command | Ano ang ginagawa nito |
|---------|--------------|
| `yarn initdb` | Gumawa ng mga lokal na file, o i-upgrade ang mga umiiral na, nang hindi sinisimulan ang server |
| `yarn populateDemo` | Magdagdag ng sample data sa walang lamang development directory |
| `yarn reset-demo` | Itabi ang kasalukuyang datos at magsimulang muli gamit ang bagong sample data |

Hindi nagbubura ng anuman ang `yarn reset-demo`. Pinapalitan lamang nito ang pangalan ng lumang folder bilang `.storage/development.previous-<timestamp>`.

:::warning
Panatilihing magkakasama ang buong folder, kasama ang mga key nito. Isang API process lamang ang maaaring magbukas nito sa isang pagkakataon.
:::

## Mga Pagbabago sa Schema {#schema-changes}

Walang migration command na kailangang patakbuhin. Ina-upgrade ng API ang mga file nang mag-isa:

- Ina-upgrade ang shared directory kapag nagsimula ang API.
- Ina-upgrade ang file ng isang simbahan bago ito pagsilbihan ng API.

Tumatakbo ang bawat upgrade sa isang transaction at naitatala sa file, at nagse-save muna ang API ng kopya ng file ng simbahan. Kung pumalya ang isang upgrade, mananatili sa lugar ang orihinal na datos.

Nakadepende sa table kung saan napupunta ang isang pagbabago:

| Pagbabago | File sa Api repo |
|--------|------|
| Mga table sa file ng isang simbahan | Magdagdag ng entry sa `schemaMigrations` sa `deploy/church-store/lifecycle.cjs` |
| Mga table sa shared directory | Magdagdag ng hakbang sa `tools/shared-trial/schema.mjs` |
| TypeScript types | Ang `src/modules/<module>/db/DatabaseTypes.ts` ng module |

Huwag kailanman i-edit ang isang hakbang, o baseline layout, na nailabas na. Basahin ang [Shipping a church schema change](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) bago ka magsulat ng isa. Sakop nito ang format ng entry, mga test, at kung paano ligtas na palitan ang pangalan o i-convert ang isang column.

## Pattern ng Data Access

Bumubuo ang mga repository ng mga query gamit ang Kysely query builder laban sa typed database schema ng module, na kinukuha sa pamamagitan ng function na `getDb()` ng module. Ganito ang hitsura ng isang tipikal na repository method:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Kinukuha ang mga repository sa pamamagitan ng `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Palaging isama ang `churchId` sa iyong mga query upang mapanatili ang multi-tenant isolation. Huwag kailanman mag-query sa buong tenant maliban kung mayroon kang partikular at awtorisadong dahilan upang gawin ito.
:::

## Mga Cross-Module Reference

Walang foreign key o SQL join sa kabuuan ng mga hangganan ng module, kahit na nasa iisang file ang mga module ng simbahan. Ang isang record na may kaugnayan sa datos ng ibang module ay nag-iimbak ng id ng record na iyon -- halimbawa, may dalang `personId` ng isang tao sa membership module ang isang donasyon sa giving module -- at ang anumang cross-module na komposisyon ay nangyayari sa application code.

Ito ang constraint na gumagawa sa mga hangganan ng module na totoo: maaaring mag-evolve ang schema ng bawat module nang hindi kinakailangang tanggalin ang mga shared table o cross-module query.

## Mga Kaugnay na Artikulo

- **[Module Structure](./module-structure.md)** -- Kung paano nakaayos ang mga controller at repository sa loob ng bawat module
- **[Local API Setup](./local-setup.md)** -- Kumpletong hakbang-hakbang na gabay sa setup
- **[Self-Hosting with Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Pag-back up at pag-restore ng mga file sa sarili mong server
