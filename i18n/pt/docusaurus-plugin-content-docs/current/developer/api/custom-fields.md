---
title: "Campos personalizados de pessoas"
description: "Referência da API para os campos personalizados de pessoas no B1: defina campos, leia e grave o valor de cada pessoa e filtre pessoas e listas salvas por eles."
---

# Campos personalizados de pessoas

<div class="article-intro">

As igrejas adicionam os próprios campos aos cadastros de pessoas no B1 Admin, como a data de validade da verificação de antecedentes, o tamanho da camiseta ou a situação na turma (veja [Campos personalizados](../../b1-admin/settings/custom-fields.md)). A API os expõe como dois recursos: um **campo** é a definição (um nome e um tipo), e um **valor de campo** é o que uma pessoa tem armazenado para um campo. Todo valor é armazenado como texto, qualquer que seja o tipo do campo.

</div>

:::info
Desde novembro de 2026, as igrejas definem campos personalizados no B1 Admin com [pacotes de personalização](../../b1-admin/settings/customizations.md), e os campos podem pertencer a grupos, fundos, doações e outros registros, além de pessoas. Os recursos de pessoas desta página continuam funcionando: eles leem e gravam os mesmos campos de pessoas. Para outros tipos de objeto, e para os campos de um pacote, use os [endpoints de Campos personalizados e Valores de campos personalizados](./endpoints/membership.md#custom-fields). Um campo que pertence a um pacote só pode ser alterado pelo pacote; por isso, alterar ou excluir um deles aqui exige a permissão **Editar configurações da igreja**, e excluí-lo o arquiva.
:::

<div class="prereqs">
<h4>Antes de começar</h4>

- Envie um JWT ou uma [chave de API](./api-keys.md) no cabeçalho `Authorization: Bearer` em cada requisição
- Ler campos e valores exige a permissão `People.View`
- Criar, alterar ou excluir campos e gravar valores exige `People.Edit`

</div>

## Permissões e escopos

Os dois recursos ficam no módulo de Membership e verificam as mesmas permissões de pessoas que o restante do cadastro de uma pessoa.

| Ação | Permissão | Escopo em uma chave de API ou token OAuth |
|---|---|---|
| Listar campos, ler valores | `People.View` | `people:read` (também incluído em `people:write`) |
| Criar, alterar ou excluir um campo; definir ou limpar valores | `People.Edit` | `people:write` |

Um [escopo](./api-keys.md#scopes) apenas restringe uma credencial. A pessoa por trás da chave ou do token também precisa ter a permissão.

Uma requisição sem a permissão recebe **401** e um objeto JSON vazio (`{}`). Tudo fica limitado à igreja a que a credencial pertence. Um `churchId` enviado no corpo da requisição é ignorado.

## Campos

| Método e caminho | Finalidade |
|---|---|
| `GET /membership/personfields` | Lista os campos da igreja, ordenados por `sort` e depois por `name` |
| `POST /membership/personfields` | Cria (sem `id`) ou altera (com `id`) um ou mais campos. O corpo é um array |
| `DELETE /membership/personfields/:id` | Exclui um campo e todos os valores armazenados para ele |

Um campo tem estas propriedades:

| Propriedade | Tipo | Observações |
|---|---|---|
| `id` | string | Atribuído pela API quando o campo é criado. Envie-o para alterar um campo |
| `churchId` | string | Sempre definido a partir da credencial |
| `name` | string | O rótulo que a equipe vê no B1 Admin. Até 100 caracteres |
| `fieldType` | string | Um dos seis [tipos de campo](#field-types) |
| `choices` | string | Somente para `Multiple Choice`. Uma **string** JSON com um array de objetos `{ "value": "...", "text": "..." }`. Omitida na resposta quando o campo não tem opções |
| `sort` | number | Número inteiro opcional usado para ordenar a lista |

Crie dois campos:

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

A resposta são os campos salvos, na ordem em que você os enviou, cada um com o seu `id`:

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

Coisas a saber ao salvar campos:

- **Nada é validado.** A API armazena `name`, `fieldType` e `choices` como enviados. Ela não verifica se `fieldType` é um dos seis tipos nem se `choices` é um JSON válido, então confira os dois antes de enviar.
- **Envie o campo inteiro em uma alteração.** Em especial, deixar `choices` de fora de uma alteração o limpa.
- **Alterar `fieldType` não converte os valores armazenados.** Os valores já salvos mantêm o texto que tinham.

`DELETE /membership/personfields/:id` remove primeiro os valores do campo e depois o próprio campo, e retorna `{}`. Não há como desfazer.

## Tipos de campo {#field-types}

`fieldType` é um dos nomes que o B1 Admin oferece quando um campo é criado. A API não verifica um valor contra o tipo do seu campo. Os formatos abaixo são os que o B1 Admin grava e os que as telas de perfil, busca e lista esperam, então grave da mesma forma.

| `fieldType` | `value` armazenado | Exemplo |
|---|---|---|
| `Textbox` | O texto como foi digitado | `"Blue"` |
| `Whole Number` | O número como string | `"3"` |
| `Decimal` | O número como string | `"12.5"` |
| `Date` | A data como `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` ou `False`, com a inicial maiúscula | `"True"` |
| `Multiple Choice` | O `value` da opção escolhida, não o seu `text` | `"M"` |

- O B1 Admin mostra um valor `Yes/No` de `True` como Sim e `False` como Não, e não mostra nada para qualquer outra string.
- O B1 Admin mostra um valor `Multiple Choice` como o `text` da opção correspondente, ou como o valor bruto quando nenhuma opção corresponde.
- Um valor pode ter até 4.000 caracteres.

## Valores de campos {#field-values}

| Método e caminho | Finalidade |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Todos os valores armazenados para uma pessoa |
| `GET /membership/personfieldvalues/field/:fieldId` | O valor de um campo para cada pessoa que tem um |
| `POST /membership/personfieldvalues` | Define ou limpa valores. O corpo é um array de `{ personId, fieldId, value }` |

Um valor tem `id`, `churchId`, `personId`, `fieldId` e `value`. Há no máximo um valor por pessoa e por campo, e uma pessoa que nunca teve um campo preenchido não tem linha para ele. Trate um valor ausente como vazio.

Defina um valor e limpe outro para a mesma pessoa:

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

- **Os valores são identificados pela pessoa e pelo campo.** Você nunca envia o `id` de um valor. Enviar um valor para uma pessoa e um campo que já têm um o substitui.
- **Um valor vazio exclui a linha.** Envie `""` ou `null`, ou deixe `value` de fora, para limpar um campo. Não há rota `DELETE` para valores.
- **A resposta é o conjunto completo de valores da pessoa.** Para cada pessoa citada na requisição, a API retorna todos os valores que ela tem agora, inclusive os de campos que você não enviou.
- **Os ids não são verificados.** A API não confirma que `personId` e `fieldId` existem antes de armazenar um valor.

## Filtrando pessoas e listas salvas {#filtering-people-and-saved-lists}

Os campos personalizados podem filtrar pessoas em dois lugares. Ambos comparam com a string armazenada, então use os formatos de [Tipos de campo](#field-types).

**Busca de pessoas.** `POST /membership/people/advancedSearch` recebe um array de condições (veja [Endpoints de Membership](./endpoints/membership.md#people)). Uma condição cujo `field` é `personField_` seguido do id de um campo filtra por esse campo:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

As condições de campos personalizados são combinadas com E, junto com quaisquer condições padrão na mesma requisição. Uma condição que cita um campo inexistente não retorna ninguém.

**Listas salvas.** Uma [lista salva](../../b1-admin/people/lists.md) armazena seu filtro como uma árvore `rules` em `/membership/lists`. Uma condição de campo personalizado nessa árvore usa o provedor `field` e coloca o id do campo em `entityId`:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Envie `{ "rules": ... }` para `/membership/lists/preview` (exige `People.View`) para obter as pessoas correspondentes sem salvar uma lista.

Os operadores dependem do tipo do campo:

| `fieldType` | Operadores |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Os dois lados são lidos como números |
| `Date` | `equals` (o mesmo dia do calendário), `greaterThan` (depois), `lessThan` (antes) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, sem diferenciar maiúsculas. `contains` é o padrão |

Somente valores armazenados são comparados, então uma pessoa sem valor para o campo nunca corresponde, qualquer que seja o operador. Um número ou uma data que não puder ser lido também não corresponde.

## Ações Definir campo

Duas automações podem gravar um campo personalizado sem chamar os endpoints acima: a ação **Definir campo** de uma etapa de fluxo de trabalho (veja [Definindo um campo](../../b1-admin/serving/workflows.md#setting-a-field)) e a ação `setField` de uma lista salva, que roda para cada pessoa que a atualização noturna adiciona à lista. Ambas informam o alvo em uma propriedade `field`. Um campo personalizado é endereçado como `personField_` seguido do id do campo, na mesma forma que a busca de pessoas usa:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **O valor é armazenado como informado.** Ele segue as mesmas regras de `POST /membership/personfieldvalues`: não é verificado contra o tipo do campo, e um valor vazio limpa o que a pessoa tinha.
- **Um id de campo desconhecido é recusado.** Se a igreja não tem campo com esse id (por exemplo, porque o campo foi excluído), nada é gravado. Um fluxo de trabalho registra a ação com falha no histórico do card e segue para as demais ações da etapa. A atualização de uma lista registra o erro e segue com o restante da atualização.
- **Uma ação de fluxo de trabalho também pode trazer `fieldLabel`.** O B1 Admin salva ali o nome do campo, e o histórico do card o mostra no lugar da chave `personField_`.
- Um `field` sem o prefixo cita um dos campos de pessoa integrados.

## Páginas relacionadas

- [Campos personalizados](../../b1-admin/settings/custom-fields.md) -- Como a equipe da igreja define os campos e os preenche no B1 Admin
- [Chaves de API](./api-keys.md) -- Como criar uma chave e escolher os escopos
- [Endpoints de Membership](./endpoints/membership.md) -- Os endpoints de pessoas aos quais esses campos se associam
