---
title: "Mga Custom Person Field"
description: "Sanggunian ng API para sa mga custom person field sa B1: mag-define ng mga field, magbasa at magsulat ng value ng bawat tao, at mag-filter ng mga tao at naka-save na listahan ayon sa mga ito."
---

# Mga Custom Person Field

<div class="article-intro">

Nagdaragdag ang mga simbahan ng sarili nilang field sa mga record ng tao sa B1 Admin, gaya ng petsa ng pag-expire ng background check, laki ng shirt, o status ng klase (tingnan ang [Custom Fields](../../b1-admin/settings/custom-fields.md)). Inilalantad ng API ang mga ito bilang dalawang resource: ang **field** ay ang definition (isang pangalan at isang uri), at ang **field value** ay ang nakaimbak para sa isang tao sa isang field. Bawat value ay nakaimbak bilang string, anuman ang uri ng field.

</div>

:::info
Mula noong Nobyembre 2026, gumagawa ang mga simbahan ng custom field sa B1 Admin gamit ang [customization packs](../../b1-admin/settings/customizations.md), at maaaring mapabilang ang mga field sa mga grupo, pondo, donasyon at iba pang record bukod sa tao. Gumagana pa rin ang mga person resource sa pahinang ito: binabasa at isinusulat ng mga ito ang parehong person field. Para sa ibang uri ng bagay, at para sa sariling field ng isang pack, gamitin ang [Custom Fields and Custom Field Values endpoints](./endpoints/membership.md#custom-fields). Ang field na pag-aari ng isang pack ay mababago lamang sa pamamagitan ng pack, kaya kailangan ng permiso na **Edit Church Settings** para baguhin o burahin ito rito, at ang pagbura ay nag-a-archive nito.
:::

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Magpadala ng JWT o isang [API key](./api-keys.md) sa header na `Authorization: Bearer` sa bawat request
- Kailangan ng `People.View` na permiso para magbasa ng mga field at value
- Kailangan ng `People.Edit` para gumawa, magpalit, o magburá ng mga field at magsulat ng value

</div>

## Mga Pahintulot at Scope {#permissions-and-scopes}

Parehong nasa Membership module ang dalawang resource at sinusuri ang parehong people permission gaya ng iba pang bahagi ng record ng isang tao.

| Aksyon | Permiso | Scope sa API key o OAuth token |
|---|---|---|
| Ilista ang mga field, basahin ang mga value | `People.View` | `people:read` (kasama rin sa `people:write`) |
| Gumawa, mag-update, o magburá ng field; mag-set o mag-clear ng value | `People.Edit` | `people:write` |

Pinapaliit lamang ng [scope](./api-keys.md#scopes) ang isang credential. Dapat ding taglay ng taong nasa likod ng key o token ang permiso.

Ang request na walang permiso ay sinasagot ng **401** at walang lamang JSON object (`{}`). Limitado ang lahat sa simbahang kinabibilangan ng credential. Binabalewala ang `churchId` na ipinadala sa body ng request.

## Mga Field {#fields}

| Method at Path | Layunin |
|---|---|
| `GET /membership/personfields` | Ilista ang mga field ng simbahan, nakaayos ayon sa `sort` at pagkatapos ayon sa `name` |
| `POST /membership/personfields` | Gumawa (walang `id`) o mag-update (may `id`) ng isa o higit pang field. Array ang body |
| `DELETE /membership/personfields/:id` | Burahin ang isang field at bawat value na nakaimbak para dito |

May mga property ang isang field na ito:

| Property | Uri | Mga tala |
|---|---|---|
| `id` | string | Itinatalaga ng API kapag nagawa ang field. Ipadala ito para mag-update ng field |
| `churchId` | string | Laging itinatakda mula sa credential |
| `name` | string | Ang label na nakikita ng staff sa B1 Admin. Hanggang 100 karakter |
| `fieldType` | string | Isa sa anim na [uri ng field](#field-types) |
| `choices` | string | `Multiple Choice` lamang. Isang **string** na JSON na naglalaman ng array ng mga object na `{ "value": "...", "text": "..." }`. Wala sa response kapag walang choice ang field |
| `sort` | number | Opsyonal na buong numero na ginagamit para mag-ayos ng listahan |

Gumawa ng dalawang field:

```http
POST /membership/personfields
Authorization: Bearer <token>
Content-Type: application/json

[
  { "name": "Background check expires", "fieldType": "Date" },
  {
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Ang response ay ang mga nai-save na field, sa pagkakasunod na ipinadala mo, bawat isa ay may `id` nito:

```json
[
  { "id": "a1B2c3D4e5F", "churchId": "AbC123XyZ90", "name": "Background check expires", "fieldType": "Date" },
  {
    "id": "g6H7i8J9k0L",
    "churchId": "AbC123XyZ90",
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Mga dapat tandaan sa pag-save ng mga field:

- **Walang validation.** Iniimbak ng API ang `name`, `fieldType`, at `choices` ayon sa ipinadala. Hindi nito sinusuri kung isa sa anim na uri ang `fieldType` o kung wastong JSON ang `choices`, kaya suriin ang dalawa bago mag-post.
- **Ipadala ang buong field sa pag-update.** Sa partikular, ang pag-iwan ng `choices` sa update ay nagbubura nito.
- **Hindi kinokonberte ng pagpalit ng `fieldType` ang nakaimbak na value.** Pinananatili ng mga value na na-save na ang string na mayroon sila.

Ang `DELETE /membership/personfields/:id` ay inaalis muna ang mga value ng field at pagkatapos ang field mismo, at nagbabalik ng `{}`. Walang undo.

## Mga Uri ng Field {#field-types}

Ang `fieldType` ay isa sa mga pangalang iniaalok ng B1 Admin kapag nagagawa ang isang field. Hindi sinusuri ng API ang isang value laban sa uri ng field nito. Ang mga format sa ibaba ay ang mga isinusulat ng B1 Admin at ang inaasahan ng mga screen nitong profile, search, at list, kaya isulat din ang mga ito nang ganoon.

| `fieldType` | Nakaimbak na `value` | Halimbawa |
|---|---|---|
| `Textbox` | Ang teksto gaya ng inilagay | `"Blue"` |
| `Whole Number` | Ang numero bilang string | `"3"` |
| `Decimal` | Ang numero bilang string | `"12.5"` |
| `Date` | Ang petsa bilang `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` o `False`, naka-capital ang unang letra | `"True"` |
| `Multiple Choice` | Ang `value` ng napiling choice, hindi ang `text` nito | `"M"` |

- Ipinapakita ng B1 Admin ang value na `True` ng `Yes/No` bilang Yes at `False` bilang No, at walang ipinapakita para sa anumang ibang string.
- Ipinapakita ng B1 Admin ang value ng `Multiple Choice` bilang `text` ng katugmang choice, o ang raw value kapag walang tumugmang choice.
- Hanggang 4,000 karakter ang maaaring laman ng isang value.

## Mga Field Value {#field-values}

| Method at Path | Layunin |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Bawat value na nakaimbak para sa isang tao |
| `GET /membership/personfieldvalues/field/:fieldId` | Ang value ng isang field para sa bawat taong mayroon nito |
| `POST /membership/personfieldvalues` | Mag-set o mag-clear ng value. Array ng `{ personId, fieldId, value }` ang body |

May `id`, `churchId`, `personId`, `fieldId`, at `value` ang isang value. Hindi hihigit sa isang value bawat tao bawat field, at ang taong hindi pa nagkaroon ng field na napunan ay walang row para dito. Ituring na blangko ang nawawalang value.

Mag-set ng isang value at mag-clear ng isa pa para sa parehong tao:

```http
POST /membership/personfieldvalues
Authorization: Bearer <token>
Content-Type: application/json

[
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" },
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "g6H7i8J9k0L", "value": "" }
]
```

```json
[
  { "id": "m1N2o3P4q5R", "churchId": "AbC123XyZ90", "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" }
]
```

- **Tinutugma ang mga value ayon sa tao at field.** Hindi mo kailanman ipinapadala ang `id` ng isang value. Ang pag-post ng value para sa isang tao at field na mayroon na nito ay pumapalit dito.
- **Binubura ng walang-lamang value ang row.** Magpadala ng `""` o `null`, o iwan sa labas ang `value`, para i-clear ang isang field. Walang `DELETE` route para sa mga value.
- **Ang response ay buong set ng value ng tao.** Para sa bawat taong binanggit sa request, ibinabalik ng API ang lahat ng value na mayroon sila ngayon, kasama ang mga field na hindi mo ipinadala.
- **Hindi sinusuri ang mga id.** Hindi kinukumpirma ng API na umiiral ang `personId` at `fieldId` bago ito mag-imbak ng value.

## Pag-filter ng mga Tao at Naka-save na Listahan {#filtering-people-and-saved-lists}

Maaaring mag-filter ng mga tao ang mga custom field sa dalawang lugar. Parehong nagkukumpara sa nakaimbak na string, kaya gamitin ang mga format sa ilalim ng [Mga Uri ng Field](#field-types).

**People search.** Ang `POST /membership/people/advancedSearch` ay tumatanggap ng array ng mga kondisyon (tingnan ang [Membership Endpoints](./endpoints/membership.md#people)). Ang kondisyong ang `field` ay `personField_` kasunod ng id ng isang field ay nagsasala ayon sa field na iyon:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Pinagsasama ang mga kondisyon ng custom field gamit ang AND, kasama ng anumang karaniwang kondisyon sa parehong request. Ang kondisyong nagpapangalan ng field na hindi umiiral ay walang ibabalik na tao.

**Mga naka-save na listahan.** Iniimbak ng isang [naka-save na listahan](../../b1-admin/people/lists.md) ang filter nito bilang `rules` tree sa `/membership/lists`. Ang kondisyon ng custom field sa tree na iyon ay gumagamit ng `field` provider at inilalagay ang id ng field sa `entityId`:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Mag-post ng `{ "rules": ... }` sa `/membership/lists/preview` (kailangan ng `People.View`) para makuha ang mga tugmang tao nang hindi nagse-save ng listahan.

Nakadepende sa uri ng field ang mga operator:

| `fieldType` | Mga operator |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Parehong panig ay binabasa bilang numero |
| `Date` | `equals` (parehong araw ng kalendaryo), `greaterThan` (pagkatapos), `lessThan` (bago) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, hindi sensitibo sa malaki o maliit na letra. Ang `contains` ang default |

Mga nakaimbak na value lamang ang inihahambing, kaya ang taong walang value para sa field ay hindi kailanman tumutugma, anuman ang operator. Hindi rin tumutugma ang numero o petsang hindi mabasa.

## Mga Set Field Action {#set-field-actions}

Dalawang automation ang maaaring magsulat ng custom field nang hindi tinatawag ang mga endpoint sa itaas: ang aksyong **Set Field** sa isang hakbang ng workflow (tingnan ang [Setting a field](../../b1-admin/serving/workflows.md#setting-a-field)) at ang aksyong `setField` sa isang naka-save na listahan, na tumatakbo para sa bawat taong idinaragdag ng nightly refresh sa listahan. Pinangalanan ng dalawa ang target nila sa property na `field`. Tinutugunan ang custom field bilang `personField_` kasunod ng id ng field, ang parehong anyo na ginagamit ng people search:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **Ang value ay iniimbak ayon sa ibinigay.** Sinusunod nito ang parehong patakaran ng `POST /membership/personfieldvalues`: hindi ito sinusuri laban sa uri ng field, at ang walang-lamang value ay nagbubura ng dating value ng tao.
- **Tinatanggihan ang hindi kilalang id ng field.** Kung walang field ang simbahan na may ganoong id (halimbawa, dahil nabura ang field), walang isinusulat. Nagla-log ang workflow ng pumalpak na aksyon sa history ng card at nagpapatuloy sa natitirang aksyon ng hakbang. Nagla-log ang refresh ng listahan ng error at nagpapatuloy sa natitirang bahagi ng refresh.
- **Maaari ring dalhin ng workflow action ang `fieldLabel`.** Isinasave doon ng B1 Admin ang pangalan ng field, at ipinapakita ito ng history ng card sa halip na ang susi na `personField_`.
- Ang `field` na walang prefix ay nagpapangalan sa isa sa mga built-in na person field.

## Mga Kaugnay na Pahina {#related-pages}

- [Custom Fields](../../b1-admin/settings/custom-fields.md) -- Paano nagde-define ang staff ng simbahan ng mga field at pinupunan ang mga ito mula sa B1 Admin
- [API Keys](./api-keys.md) -- Paggawa ng key at pagpili ng mga scope nito
- [Membership Endpoints](./endpoints/membership.md) -- Ang mga people endpoint na kinakabitan ng mga field na ito
