---
title: "Campi personalizzati delle persone"
description: "Riferimento API per i campi personalizzati delle persone in B1: definire i campi, leggere e scrivere i valori di ciascuna persona, e filtrare persone ed elenchi salvati in base a essi."
---

# Campi personalizzati delle persone

<div class="article-intro">

Le chiese aggiungono i propri campi alle schede persona in B1 Admin, come la data di scadenza del controllo dei precedenti penali, la taglia della maglietta o lo stato in classe (vedi [Campi personalizzati](../../b1-admin/settings/custom-fields.md)). L'API li espone come due risorse: un **campo** è la definizione (un nome e un tipo), mentre un **valore del campo** è ciò che una persona ha memorizzato per un campo. Ogni valore viene memorizzato come stringa, qualunque sia il tipo del campo.

</div>

:::info
Dal novembre 2026, le chiese definiscono i campi personalizzati in B1 Admin con i [pacchetti di personalizzazione](../../b1-admin/settings/customizations.md), e i campi possono appartenere a gruppi, fondi, donazioni e altri record oltre che alle persone. Le risorse delle persone descritte in questa pagina continuano a funzionare: leggono e scrivono gli stessi campi delle persone. Per gli altri tipi di oggetto, e per i campi di un pacchetto, usa gli [endpoint Custom Fields e Custom Field Values](./endpoints/membership.md#custom-fields). Un campo di proprietà di un pacchetto può essere modificato solo tramite il pacchetto, quindi modificarlo o eliminarlo da qui richiede il permesso **Modifica impostazioni della chiesa**, e l'eliminazione lo archivia.
:::

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Invia un JWT o una [chiave API](./api-keys.md) nell'intestazione `Authorization: Bearer` di ogni richiesta
- Leggere campi e valori richiede il permesso `People.View`
- Creare, modificare o eliminare campi e scrivere valori richiede `People.Edit`

</div>

## Permessi e ambiti {#permissions-and-scopes}

Entrambe le risorse si trovano nel modulo Membership e verificano gli stessi permessi sulle persone del resto della scheda di una persona.

| Azione | Permesso | Ambito su una chiave API o un token OAuth |
|---|---|---|
| Elencare i campi, leggere i valori | `People.View` | `people:read` (incluso anche in `people:write`) |
| Creare, aggiornare o eliminare un campo; impostare o cancellare valori | `People.Edit` | `people:write` |

Un [ambito](./api-keys.md#scopes) limita soltanto una credenziale. Anche la persona dietro la chiave o il token deve avere il permesso.

Una richiesta senza il permesso riceve **401** con un oggetto JSON vuoto (`{}`). Tutto è limitato alla chiesa a cui appartiene la credenziale. Un `churchId` inviato nel corpo della richiesta viene ignorato.

## Campi {#fields}

| Metodo e percorso | Scopo |
|---|---|
| `GET /membership/personfields` | Elenca i campi della chiesa, ordinati per `sort` e poi per `name` |
| `POST /membership/personfields` | Crea (senza `id`) o aggiorna (con `id`) uno o più campi. Il corpo è un array |
| `DELETE /membership/personfields/:id` | Elimina un campo e tutti i valori memorizzati per esso |

Un campo ha queste proprietà:

| Proprietà | Tipo | Note |
|---|---|---|
| `id` | stringa | Assegnato dall'API quando il campo viene creato. Invialo per aggiornare un campo |
| `churchId` | stringa | Sempre impostato dalla credenziale |
| `name` | stringa | L'etichetta che lo staff vede in B1 Admin. Fino a 100 caratteri |
| `fieldType` | stringa | Uno dei sei [tipi di campo](#field-types) |
| `choices` | stringa | Solo per `Multiple Choice`. Una **stringa** JSON che contiene un array di oggetti `{ "value": "...", "text": "..." }`. Omessa nella risposta quando il campo non ne ha |
| `sort` | numero | Numero intero facoltativo usato per ordinare l'elenco |

Crea due campi:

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

La risposta contiene i campi salvati, nell'ordine in cui li hai inviati, ciascuno con il suo `id`:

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

Cose da sapere quando salvi i campi:

- **Nulla viene validato.** L'API memorizza `name`, `fieldType` e `choices` così come inviati. Non verifica che `fieldType` sia uno dei sei tipi né che `choices` sia JSON valido, quindi controllali prima di inviare.
- **Invia l'intero campo in un aggiornamento.** In particolare, omettere `choices` in un aggiornamento lo cancella.
- **Cambiare `fieldType` non converte i valori memorizzati.** I valori già salvati mantengono la stringa che avevano.

`DELETE /membership/personfields/:id` rimuove prima i valori del campo e poi il campo, e restituisce `{}`. Non c'è modo di annullare.

## Tipi di campo {#field-types}

`fieldType` è uno dei nomi che B1 Admin offre quando si crea un campo. L'API non verifica un valore rispetto al tipo del suo campo. I formati qui sotto sono quelli che scrive B1 Admin e che si aspettano le sue schermate di profilo, ricerca ed elenco, quindi scrivi allo stesso modo.

| `fieldType` | `value` memorizzato | Esempio |
|---|---|---|
| `Textbox` | Il testo così come inserito | `"Blue"` |
| `Whole Number` | Il numero come stringa | `"3"` |
| `Decimal` | Il numero come stringa | `"12.5"` |
| `Date` | La data come `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` o `False`, con la maiuscola iniziale | `"True"` |
| `Multiple Choice` | Il `value` della scelta selezionata, non il suo `text` | `"M"` |

- B1 Admin mostra un valore `Yes/No` di `True` come Sì e `False` come No, e non mostra nulla per qualsiasi altra stringa.
- B1 Admin mostra un valore `Multiple Choice` come il `text` della scelta corrispondente, oppure come valore grezzo quando nessuna scelta corrisponde.
- Un valore può contenere fino a 4.000 caratteri.

## Valori dei campi {#field-values}

| Metodo e percorso | Scopo |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Ogni valore memorizzato per una persona |
| `GET /membership/personfieldvalues/field/:fieldId` | Il valore di un campo per ogni persona che ne ha uno |
| `POST /membership/personfieldvalues` | Imposta o cancella valori. Il corpo è un array di `{ personId, fieldId, value }` |

Un valore ha un `id`, `churchId`, `personId`, `fieldId` e `value`. C'è al massimo un valore per persona per campo, e una persona che non ha mai compilato un campo non ha una riga per esso. Tratta un valore mancante come vuoto.

Imposta un valore e cancellane un altro per la stessa persona:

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

- **I valori vengono abbinati per persona e campo.** Non invii mai l'`id` di un valore. Inviare un valore per una persona e un campo che ne hanno già uno lo sostituisce.
- **Un valore vuoto elimina la riga.** Invia `""` o `null`, oppure ometti `value`, per cancellare un campo. Non esiste una rotta `DELETE` per i valori.
- **La risposta è l'insieme completo dei valori della persona.** Per ogni persona nominata nella richiesta, l'API restituisce tutti i valori che la persona ha ora, compresi i campi che non hai inviato.
- **Gli id non vengono verificati.** L'API non conferma che `personId` e `fieldId` esistano prima di memorizzare un valore.

## Filtrare persone ed elenchi salvati {#filtering-people-and-saved-lists}

I campi personalizzati possono filtrare le persone in due punti. Entrambi confrontano la stringa memorizzata, quindi usa i formati descritti in [Tipi di campo](#field-types).

**Ricerca di persone.** `POST /membership/people/advancedSearch` accetta un array di condizioni (vedi [Endpoint di Membership](./endpoints/membership.md#people)). Una condizione il cui `field` è `personField_` seguito dall'id di un campo filtra su quel campo:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Le condizioni sui campi personalizzati si combinano con AND, insieme a eventuali condizioni standard nella stessa richiesta. Una condizione che indica un campo inesistente non restituisce nessuno.

**Elenchi salvati.** Un [elenco salvato](../../b1-admin/people/lists.md) memorizza il suo filtro come albero `rules` su `/membership/lists`. Una condizione su un campo personalizzato in quell'albero usa il provider `field` e inserisce l'id del campo in `entityId`:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Invia `{ "rules": ... }` a `/membership/lists/preview` (richiede `People.View`) per ottenere le persone corrispondenti senza salvare un elenco.

Gli operatori dipendono dal tipo del campo:

| `fieldType` | Operatori |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Entrambi i lati vengono letti come numeri |
| `Date` | `equals` (lo stesso giorno di calendario), `greaterThan` (dopo), `lessThan` (prima) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, senza distinguere maiuscole e minuscole. `contains` è il predefinito |

Vengono confrontati solo i valori memorizzati, quindi una persona senza un valore per il campo non corrisponde mai, qualunque sia l'operatore. Anche un numero o una data che non possono essere letti non corrispondono.

## Azioni Imposta campo {#set-field-actions}

Due automazioni possono scrivere un campo personalizzato senza chiamare gli endpoint sopra: l'azione **Imposta campo** di un passaggio di flusso di lavoro (vedi [Impostare un campo](../../b1-admin/serving/workflows.md#setting-a-field)) e l'azione `setField` di un elenco salvato, che viene eseguita per ogni persona che l'aggiornamento notturno aggiunge all'elenco. Entrambe indicano il loro obiettivo in una proprietà `field`. Un campo personalizzato è indicato come `personField_` seguito dall'id del campo, la stessa forma usata dalla ricerca di persone:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **Il valore viene memorizzato così come dato.** Segue le stesse regole di `POST /membership/personfieldvalues`: non viene verificato rispetto al tipo del campo, e un valore vuoto cancella ciò che la persona aveva.
- **Un id di campo sconosciuto viene rifiutato.** Se la chiesa non ha un campo con quell'id (ad esempio perché il campo è stato eliminato), non viene scritto nulla. Un flusso di lavoro registra l'azione non riuscita nella cronologia della scheda e prosegue con le restanti azioni del passaggio. L'aggiornamento di un elenco registra l'errore e prosegue con il resto dell'aggiornamento.
- **Un'azione di flusso di lavoro può anche contenere `fieldLabel`.** B1 Admin vi salva il nome del campo, e la cronologia della scheda lo mostra al posto della chiave `personField_`.
- Un `field` senza il prefisso indica invece uno dei campi persona predefiniti.

## Pagine correlate {#related-pages}

- [Campi personalizzati](../../b1-admin/settings/custom-fields.md) -- Come lo staff della chiesa definisce i campi e li compila da B1 Admin
- [Chiavi API](./api-keys.md) -- Creare una chiave e scegliere i suoi ambiti
- [Endpoint di Membership](./endpoints/membership.md) -- Gli endpoint delle persone a cui questi campi sono collegati
