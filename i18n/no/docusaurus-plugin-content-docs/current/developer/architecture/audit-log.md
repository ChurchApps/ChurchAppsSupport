---
title: "Revisjonslogg og omgjørbare batcher"
description: "Dekker API-ets revisjonslogg, som registrerer hver brukerendring på tvers av moduler, og hvordan importbatcher kan angres rad for rad i B1 Admin."
---

# Revisjonslogg og omgjørbare batcher

<div class="article-intro">

Hver brukerinitiert endring i Api blir registrert -- hvem, hva, når og hvorfra -- på tvers av alle moduler, uten noen kontrollerspesifikk kobling. Oppå dette ligger et batchlag: en import eller masseoperasjon kan merkes som en batch og senere **angres** rad for rad, Planning-Center-stil. Begge deler ligger i én enkelt `auditLogs`-tabell i medlemsdatabasen og styres helt fra ett kontrollpunkt, `BaseController.actionWrapper`. Denne siden viser hva som blir revisjonsloggført, hvor dataene ligger, ytelseskompromissene som former dem, og hvordan angring reverserer en batch trygt uten transaksjoner på tvers av databaser.

</div>

## Oversikt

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

To strukturelle forhold ligger til grunn for alt under:

1. **Kontrollerlaget er det eneste stedet som kjenner aktøren.** Repositories ser aldri `AuthenticatedUser`; bare kontrollere har `au`. Alle modulers kontrollere går allerede gjennom `BaseController.actionWrapper`, så det er der revisjonslogging kobles inn -- ingen repo-signaturer endres noe sted.
2. **Én tabell betjener alle moduler.** Revisjonsrader for giving, oppmøte, innhold osv. skrives alle til medlemsdatabasens `auditLogs` via `RepoManager.getRepos("membership")`, også fra en kontroller som ikke er en medlemskontroller. «Alt Jane endret i dag» forblir én enkelt spørring.

## Hva som blir revisjonsloggført

Revisjonslogging er **på som standard for hvert endrende verb på hver rute**. `actionWrapper` utleder revisjonsfeltene fra forespørselen uten noen konfigurasjon per rute:

| Felt | Utledet fra |
|-------|--------------|
| `module` | `this.moduleName` (modulen som eier ruten) |
| `entityType` | entallsformen av siste segment i `req.baseUrl` (f.eks. `/membership/people` → `person`) |
| `category` | standard er `entityType` |
| `action` | `${entityType}_saved` for `POST /`, `${entityType}_deleted` for `DELETE /:id`, ellers `${entityType}_${method}:${routePath}`, slik at ikke-CRUD-underruter (f.eks. `task_post:/:id/move`) fanges opp automatisk |

`BaseController.AUDIT_REGISTRY` er **kun for overstyringer og avmeldinger** -- det er ikke en tillatelsesliste. En rute står der for å gi nytt navn til kategorien/entityType, for å deklarere `{ dbModule, table }` (som gjør den batch- og angrekapabel), for å merke den `sensitive` (revisjonslogg av anonyme endringer), eller for å slå den av med `optOut: true`.

**Avmeldingsliste** (skrivebaner med høyt volum som ville drukne loggen): oppmøte `visits` / `visitsessions` / `sessions` / `checkin` (søndagens innsjekkingsstorm) og meldinger `messages` / `connections` / `devices` (chat og tilstedeværelse). Alt annet logges.

**Bulk-endepunkter** (`people/bulk-delete`, `people/bulk-update`, `groupmembers/bulk-add`, `groupmembers/bulk-remove`) er registrert i `BULK_ROUTES` og sender **én revisjonsrad per berørt id**, så en import av 10 000 personer gir 10 000 rader -- det er nettopp denne granulariteten per entitet som gjør batchen omgjørbar.

**Anonyme endringer** (`actionWrapperAnon` -- gjestegaver, gjesteregistrering, skjemainnsendinger) revisjonsloggføres bare for ruter som er merket `sensitive` i registeret, og skrives med `userId="anonymous"` pluss klientens IP-adresse. Donasjoner står øverst på listen; denne banen har en reell regresjonshistorikk.

### Sladding av hemmeligheter og størrelsesgrenser

Før en `details`-nyttelast lagres, kjører `AuditLogHelper.capDetails()` `sanitizeAuditValue()` (`membership/helpers/AuditRedaction.ts`) over den:

- **Hemmelige nøkler slettes.** `isSensitiveName()` sammenligner feltnavn uten store/små bokstaver eller skilletegn, så `api_key`, `apiKey` og `API-KEY` er det samme feltet. Ethvert navn som inneholder en sensitiv del (`password`, `secret`, `token`, `credential`, `privatekey`, `accountnumber`, `cvv`, …), som slutter på en kode som `authCode` eller `securityCode`, eller som er nøyaktig `pin`, `otp` eller `auth`, erstattes med `"[redacted]"`. Hvis du legger til et felt som holder en hemmelighet, gi det et navn som samsvarer med dette, eller utvid mønsteret.
- **Hemmelige innstillinger slettes etter nøkkelen.** En innstillingsrad angir hemmeligheten i `keyName` og holder den i `value`, så `value` slettes når `keyName` er sensitiv.
- **Kontoruter logger bare id-er.** Passord-, e-post- og MFA-ruter hopper over den automatiske raden og skriver sine egne sikkerhetsrader, slik at legitimasjon aldri når den generiske veien.
- **Eldre rader ryddes.** Den nattlige `scrubCredentials()`-jobben bruker de samme reglene på rader skrevet før dem. Angre hopper over enhver `[redacted]`-verdi i stedet for å skrive den tilbake.
- **Store skalarverdier fjernes.** Enhver `data:`-URI eller streng over 4 KB (base64-bilder, blobs) blir til `"[stripped]"`.
- **For store rader kuttes.** Hvis den serialiserte JSON-en overstiger ca. 64 KB, erstattes hele nyttelasten med `{ truncated: true }`. Kuttede rader kan fortsatt vises -- men **kan ikke angres** (det finnes ingen før-/etterbilde å gjenopprette fra).

## Hvor dataene ligger

Én enkelt `auditLogs`-tabell, som eies av **membership**-modulen, støtter alle moduler. Kolonner: `id, churchId, userId, category, action, entityType, entityId, details (JSON string), ipAddress, module, batchId, created`. Den er indeksert på batch og på entitet, og `batches`-tabellen ligger ved siden av. Som alle menighetstabeller ligger begge i menighetens egen SQLite-fil (se [Database](../api/database.md)). `module`-kolonnen finnes nettopp for at kollisjoner i `entityType` på tvers av moduler (`note`, `setting` finnes i flere) skal kunne filtreres, og entitetsindeksen er det som driver både historikk per entitet og angringens konfliktvakt.

Skrivinger på tvers av moduler går via `RepoManager.getRepos("membership")` fra innsiden av wrapperen. Rekkefølgen er bevisst: **hovedskrivingen committes først, revisjonsinnsettingen deretter.** I normalmodus blir en feil i revisjonsinnsettingen svelget (`console.error`, Sentry plukker den opp) -- revisjon er rådgivende og må aldri feile en brukers forespørsel. I **batchmodus er den streng** (se under).

:::info Hvorfor ikke triggere, CDC eller tabeller per modul?
- **Databasetriggere** kjenner ikke til brukeren som utfører endringen (tilkoblingen har ingen `au`), og det ville bety å vedlikeholde triggersett i hver menighets fil.
- **Change data capture** er et helt infrastrukturprosjekt med samme problem med aktøridentitet.
- **Å sende `userId` gjennom hvert repo** ville berørt hundrevis av filer for å flytte informasjon kontrollerlaget allerede har.
- **Revisjonstabeller per modul** ville gitt 7 ganger så mye rørlegging og spørringer som måtte spres ut for ethvert spørsmål på tvers av moduler. Én tabell ved kontrollerens flaskehals er den designen med minst kode som likevel fanger aktøren.
:::

## Ytelsesholdning

Den varme banen er bevisst billig; kostnaden betales bare der den gir noe igjen.

- **Ingen lesing før skriving ved vanlige oppdateringer.** En vanlig lagring laster **ikke** den gamle posten. De **innsendte etter-verdiene** lagres i `details.after`; grensesnittet rekonstruerer gammel→ny ved *visning* ved å sammenligne med entitetens forrige revisjonsrad. Én spørring ved visning, null kostnad ved skriving. Felter som ikke er rørt siden lansering, viser ganske enkelt ingen «gammel» verdi -- det er akseptabelt.
- **Slettinger får et før-bilde.** `DELETE /:id` på en registerrute med `{ dbModule, table }` laster raden generisk først og lagrer den i `details.before`. Sletting er sjelden, og før-bildet er hele den rettsmedisinske verdien.
- **Batchmodus er den eneste systematiske lesingen før skriving**, og den er valgfri -- en masse-/importoperasjon er allerede kostbar, så N snapshot-lesinger er prisen for å kunne angre.
- **Revisjonsinnsettinger blir ventet på.** `actionWrapper` samler loggløftene og kjører `await Promise.allSettled(...)` før den returnerer. Dette er den viktigste invarianten: på Lambda **fryses containeren i det øyeblikket svaret returneres**, så en innsetting som ikke venter blir stille borte. «Fire and forget» betyr her at *feil aldri feiler forespørselen*, ikke at *man ikke skal vente* -- en enkelt innsetting i den allerede varme medlemspoolen tar ca. 1–3 ms.

## Batcher og angring

En **batch** samler et sett med endringer slik at de kan gjennomgås og reverseres samlet. Det finnes to måter å åpne en på:

- **Eksplisitt:** `POST /membership/batches { label, source }` returnerer en `batchId`. Klienten (B1Transfer, et importgrensesnitt i B1Admin) sender deretter `X-Batch-Id: <id>` på hver påfølgende lagring/sletting. `POST /membership/batches/:id/complete` lukker den og setter `itemCount`.
- **Implisitt:** de fire bulk-endepunktene åpner, fyller og fullfører sin egen batch innenfor den ene forespørselen, og returnerer `batchId` i responsen.

`batches`-tabellen (medlemsdatabasen): `id, churchId, userId, label, source, status (open|completed|undone|partial|failed), itemCount, created, completedAt, undoneAt`.

### Batchmodus er streng

Når `X-Batch-Id` er til stede, strammer `actionWrapper` inn hver vakt (`writeBatchAuditRows`):

1. Batchen må finnes, være `open`, og tilhøre `au.churchId` -- ellers **403**.
2. Ruten må være batchkapabel (`{ dbModule, table }` i registeret) -- ellers **400**.
3. Før handlingen kjøres, lastes før-bilder for alle berørte id-er inn i **én** `WHERE id IN (...) AND churchId = ?`-spørring. Hvis den snapshot-lesingen mislykkes, **feiler forespørselen med 500 og handlingen kjøres ikke** -- batchmodus må aldri stille produsere en logg som ikke kan angres. (Normalmodus er derimot best effort og svelger feil i snapshot.)
4. Etter at handlingen lykkes, skrives én revisjonsrad per entitet med `batchId`, `details.before` og `details.after`, pluss en eksplisitt **opprettelsesmarkør** for rader batchen opprettet.

### Angre

`POST /membership/batches/:id/undo` (tillatelse: batchens oppretter eller `Permissions.server.admin`). Den avviser hvis batchen ikke er `completed`, eller er eldre enn **30-dagers angringsvinduet**. `BatchUndoHelper.undo()` gjør deretter følgende:

1. Laster batchens revisjonsrader og **grupperer dem etter `(module, entityType, entityId)`.** En entitet som er berørt flere ganger i samme batch, reverseres **én gang**, tilbake til sin ekte tilstand før batchen -- det tidligste før-bildet, eller en sletting hvis batchen opprettet den. Dette er grunnen til at angring ikke naivt spiller av hver rad: å gjenopprette et mellomliggende øyeblikksbilde midt i batchen ville vært feil.
2. For hver entitet kjøres **konfliktvakten først**: `auditLog.hasLaterModification()` spør om det finnes en *senere* revisjonsoppføring for samme `(module, entityType, entityId)` utenfor denne batchen. Hvis det gjør det, er entiteten endret etter importen -- den **hoppes over og rapporteres**, og blir aldri overskrevet. Dette bruker selve revisjonsloggen som endringsdetektor; ingen tabell trenger `modifiedAt`-kolonner.
3. Reverserer etter den registrerte operasjonen, slår opp `{ dbModule, table }` i registeret og bruker generiske Kysely-skrivinger:
   - **created** → slett raden permanent.
   - **updated** → skriv `details.before` tilbake.
   - **deleted** → sett inn `details.before` på nytt (oppdater eller sett inn hvis en rad med den id-en har dukket opp igjen).
4. Hver reversering revisjonsloggføres i seg selv (`action: "<entityType>_undone"`, uten `batchId` -- angring av angring er utenfor omfanget).

Operasjonen velges ut fra den eksplisitte **opprettelsesmarkøren**, ikke utledet fra et manglende før-bilde -- et legitimt tomt før-bilde eller en kuttet rad må ikke forveksles med en opprettelse.

Resultatnyttelasten er `{ restored, skippedConflicts: [...], failed: [...], status }`; batchen går til `undone` (uten feil) eller `partial`. **Det finnes ingen transaksjon rundt hele angringen** -- angring er best effort per rad, den samme begrensningen Planning Center dokumenterer for sammenslåtte profiler.

:::warning Bivirkningsentiteter trenger en `onUndo`-hook
Å reversere en `groupMember`-opprettelse må også skrive `groupMemberHistory` («left»), ellers bryter analysene for frafall stille -- en varig invariant i arbeidsområdet. Slike entiteter registrerer en `onUndo`-callback i `AUDIT_REGISTRY` som returnerer `true` når den har håndtert reverseringen fullstendig, og dermed omgår den generiske banen. `groupMembers` er det klassiske eksempelet (nøklet på rad-id på den eksplisitte banen, men på `personId` i bulk-endepunktene, og historikkført ved hver innlegging og fjerning).
:::

## Forbrukerflater

Begge administrasjonsflatene er **under arbeid**; planen er:

| Flate | Repo | Formål |
|---------|------|---------|
| **Revisjonslogg-siden** | B1Admin (ManageChurch → Audit Log) | Filtrer på modul/kategori/bruker/entitet og vis gammel→ny-forskjeller -- for endringer ved å sammenligne med entitetens forrige oppføring, for slettinger fra `details.before`. Støttet av `GET /membership/auditlogs`, begrenset av `Permissions.server.admin`. |
| **Batch-siden** | B1Admin (samme innstillingshub) | Liste batcher med status og antall, **View Results** (batchens revisjonsrader via `GET /membership/batches/:id/results`), og en **Undo**-knapp som viser rapporten over hoppede konflikter / feil. |
| **Importbatcher** | B1Transfer | Åpne en batch, send `X-Batch-Id` på de vanlige lagringskallene, og fullfør den til slutt -- importer blir omgjørbare uten nye importendepunkter. Den eldre `importKey` består som en markør for bare opprettelser, og er erstattet for angring. |

## Fallgruver som en fremtidig endring ikke må regressere

- **Revisjonsinnsettinger må fortsatt ventes på.** En `AuditLogHelper.log(...)` som ikke ventes på, blir droppet av Lambda-frysingen. Samle løftene og `await Promise.allSettled` før du returnerer.
- **Kysely dropper `undefined` fra `.set()`/`.values()`.** Ved gjenoppretting ville en tømt kolonne bli stående urørt. `BatchUndoHelper` gjør hvert manglende felt til eksplisitt `null` (`nullify`) -- omgå det aldri for en «raskere» direkte skriving.
- **Oppbevaringstiden må holde seg godt over angringsvinduet.** `AuditLogRepo.deleteOld()` kjøres på den nattlige timeren (standard 365 dagers oppbevaring); angringsvinduet er 30 dager. Hvis oppbevaringen noen gang nærmer seg vinduet, blir angringsloggene slettet under åpne batcher.
- **Kuttede rader kan ikke angres.** En `{ truncated: true }`-nyttelast har ikke noe før-/etterbilde; angring rapporterer den som `failed` og gjetter aldri.
- **Rekkefølgen er modulskriving, deretter revisjon.** Flytt aldri revisjonsinnsettingen foran den egentlige skrivingen, og hold den streng i batch / rådgivende i normalmodus.

## Filoversikt

| Område | Filer |
|------|-------|
| Wrapper / register | `Api/src/shared/infrastructure/BaseController.ts` (`AUDIT_REGISTRY`, `BULK_ROUTES`, `actionWrapper`, `actionWrapperAnon`, snapshot + skriverader) |
| Angremotor | `Api/src/shared/infrastructure/BatchUndoHelper.ts` |
| Revisjonshjelper | `Api/src/modules/membership/helpers/AuditLogHelper.ts` (`log`, `capDetails`/`sanitizeValue`, `diffFields`, `getClientIp`) |
| Kontrollere | `Api/src/modules/membership/controllers/AuditLogController.ts`, `BatchController.ts` |
| Modeller / repos | `Api/src/modules/membership/models/AuditLog.ts`, `Batch.ts`; `repositories/AuditLogRepo.ts` (`loadFiltered`, `loadForBatch`, `hasLaterModification`, `deleteOld`), `BatchRepo.ts` |
| Admin-grensesnitt (under arbeid) | B1Admin-sidene Audit Log og Batches; B1Transfer-topptekst for importbatcher |

## Relaterte sider

- [Modulstruktur](../api/module-structure.md) — hvordan en kontroller som ikke er en medlemskontroller når medlemsrepositoriene via `RepoManager`
- [Giving](./giving.md) — donasjonsskrivebanene som revisjonsloggføres som `sensitive`, selv når de er anonyme
- [Medlemsendepunkter](../api/endpoints/membership.md) — REST-flaten som bærer `X-Batch-Id` og eksponerer `/auditlogs` og `/batches`
