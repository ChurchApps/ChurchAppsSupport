---
title: "Personalizações"
description: "Escreva um pacote de personalização do B1 Admin: um arquivo JSON que adiciona campos personalizados a qualquer objeto da ChurchApps e os posiciona em telas, formulários e tabelas."
---

# Personalizações

<YouTube id="F22CIuyo8zg" title="Criando suas próprias personalizações no B1" />

Uma personalização da igreja é **um único arquivo JSON** (um "pacote"). Nesse arquivo você define:

1. **Campos personalizados** em qualquer objeto da ChurchApps (pessoas, grupos, fundos, doações, campanhas, eventos e outros), em `objects.<objectType>.fields`.
2. **Todos os lugares em que esses campos aparecem**: selos, detalhes e cards nas telas de registro, campos nos formulários de edição, formulários em linha e caixas de diálogo, colunas de tabelas e botões que abrem links ou copiam valores.

Escrever um pacote não exige código, implantação nem atualização do aplicativo. Você cola ou envia o JSON em **Configurações → Personalizações** (ou carrega um pacote inicial e o edita). O B1Admin valida o pacote com `@churchapps/customizations` e não o publica enquanto houver erros, informando cada um com o caminho exato no JSON. Os pacotes são armazenados no banco de dados da igreja, com histórico de versões e reversão com um clique.

A seção Personalizações substituiu a antiga seção **Campos personalizados**, e os campos de pessoa já existentes em cada igreja foram movidos para um pacote chamado **Campos personalizados de pessoa** (`legacy-person-fields`). A mesma seção também contém a lista de **Títulos**; veja [Campos personalizados](./custom-fields.md) para ambos.

> ### A regra central: campos definidos em JSON nunca aparecem automaticamente
>
> Declarar um campo em `objects.<entity>.fields` apenas cria o armazenamento dele. Nada aparece até que você o posicione. Coloque cada campo explicitamente onde quiser vê-lo ou editá-lo:
>
> | Para... | Posicione o campo em... |
> |---|---|
> | Mostrá-lo em um registro | Um slot de tela de visão geral, por exemplo `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Editá-lo junto com o registro | Um slot de tela de edição: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Editá-lo diretamente na página do registro | Um bloco `form` dentro de um card, um bloco `inlineEdit` ou uma ação `openModal` que contenha um formulário |
> | Mostrá-lo em uma lista | Uma coluna em `tables.<tableId>`, por exemplo `people.directory`, `funds.list`, `groups.list` |
> | Usá-lo em um link ou botão | Um modelo `{custom.<key>}` em uma `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Um campo que você declara mas nunca posiciona é armazenado e mantido, mas fica invisível. Isso é intencional: você decide exatamente o que cada tela mostra.

Este guia é autossuficiente: as [regras](#rules), [três exemplos completos](#example-1-background-checks) que você pode copiar e uma [referência](#top-level-manifest-customizationmanifest) completa de todas as telas, slots, tabelas, blocos, campos de entrada, ações, ícones e funções. Um JSON Schema para o preenchimento automático no editor é publicado em `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Escrevendo um pacote

1. **Escolha um id e um nome.** `id` é um slug permanente (`grace-child-safety`). `name` é o que os administradores veem.
2. **Declare seus campos** em `objects.<objectType>.fields`, cada um com uma `key` permanente (`bg_check_status`), um `label` e um `type`.
3. **Posicione todos os campos.** Para cada um, decida onde ele é **editado** (um slot de tela de edição ou um `form` em linha) e onde ele é **mostrado** (selos, detalhes, cards, colunas de tabelas). Veja a tabela acima.
4. **Valide.** Cole o JSON em **Configurações → Personalizações → Adicionar pacote**. Erros e avisos aparecem enquanto você digita, cada um com o caminho no JSON. Você também pode executar `npx churchapps-customizations validate my-pack.json --strict`.
5. **Publique** e depois abra um registro para conferir. Edite e publique novamente quando quiser; todas as versões são mantidas, e **Histórico** reverte com um clique. Se um pacote algum dia quebrar uma tela, ative o **Modo seguro** em Configurações → Personalizações para pausar todos os pacotes no seu navegador.

Comece por um dos exemplos abaixo ou por um pacote inicial integrado (**Carregar pacote inicial** no editor), em vez de um arquivo em branco.

### Usando um assistente de IA

Como os pacotes seguem um esquema estrito e totalmente documentado, um assistente de IA pode escrever ou atualizar um pacote para você. Forneça a ele esta página (copie o texto, ou o endereço, se o assistente puder navegar na web) e descreva o que você quer em linguagem simples, por exemplo: *"Usando este guia, escreva um pacote de personalização do B1Admin que adicione um campo de tamanho de camiseta às pessoas, permita editá-lo no formulário de edição de pessoa e o mostre como uma coluna no diretório de pessoas."* Para alterar um pacote existente, use **Baixar .json** em Configurações → Personalizações e envie também esse arquivo ao assistente.

Cole a resposta no editor. O B1Admin a valida como qualquer outro pacote, então, se o assistente errar algo, você verá exatamente qual caminho corrigir (ou pode colar os erros de volta para o assistente). Lembre-o da regra central se algum campo que ele declarou não aparecer em lugar nenhum.

---

## Exemplo 1: verificação de antecedentes {#example-1-background-checks}

Campos de pessoa para o status da verificação de antecedentes, a data e o id do candidato. Um selo de status no registro da pessoa, um botão que abre a verificação no Protect My Ministry, um card **Segurança infantil** com um formulário em linha para atualizar os valores e uma coluna **Verificação de antecedentes** no diretório de pessoas.

```json
{
  "engine": 1,
  "id": "grace-background-checks",
  "name": "Background Checks",
  "description": "Track each person's background check, show its status, and link to Protect My Ministry.",
  "version": "1.0.0",
  "allowedHosts": ["app.protectmyministry.com"],
  "objects": {
    "person": {
      "fields": [
        {
          "key": "bg_check_status",
          "label": "Background Check",
          "type": "select",
          "choices": [
            { "value": "Not Started", "color": "default" },
            { "value": "Pending", "color": "warning" },
            { "value": "Cleared", "color": "success" },
            { "value": "Expired", "color": "error" }
          ]
        },
        { "key": "bg_check_date", "label": "Background Check Date", "type": "date", "helperText": "Date the most recent check cleared" },
        { "key": "pmm_applicant_id", "label": "PMM Applicant ID", "type": "text", "validation": { "maxLength": 50 } }
      ]
    }
  },
  "screens": {
    "person.overview": {
      "sections": { "order": ["attendance", "giving", "groups", "custom:safety"] },
      "slots": {
        "identity.badges": [
          {
            "type": "badge",
            "bind": "custom.bg_check_status",
            "showIf": "isNotEmpty(custom.bg_check_status)",
            "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" }
          }
        ],
        "identity.actions": [
          {
            "type": "action",
            "label": "View Background Check",
            "icon": "VerifiedUser",
            "variant": "outlined",
            "action": "openUrl",
            "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
            "target": "_blank",
            "showIf": "isNotEmpty(custom.pmm_applicant_id)"
          }
        ],
        "summary.top": [
          {
            "type": "alert",
            "severity": "error",
            "title": "Background Check Expired",
            "text": "{person.name.first} shouldn't serve with children until a new check clears.",
            "showIf": "custom.bg_check_status == 'Expired'"
          }
        ],
        "summary.sections": [
          {
            "id": "safety",
            "type": "card",
            "title": "Child Safety",
            "icon": "Shield",
            "children": [
              {
                "type": "form",
                "submitLabel": "Update Screening",
                "permissions": ["MembershipApi.People.Edit"],
                "fields": [
                  { "bind": "custom.bg_check_status", "input": "select", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.bg_check_date", "input": "date", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.pmm_applicant_id", "input": "text", "grid": { "xs": 12, "sm": 4 } }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "people.directory": {
      "mode": "patch",
      "columns": [
        {
          "id": "bgStatus",
          "label": "BG Check",
          "bind": "custom.bg_check_status",
          "display": "badge",
          "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" },
          "after": "membershipStatus",
          "sortable": true
        },
        { "id": "bgDate", "label": "BG Check Date", "bind": "custom.bg_check_date", "display": "date", "after": "bgStatus", "defaultVisible": false }
      ]
    }
  }
}
```

Onde cada campo fica:

| Campo | Editado em | Mostrado em |
|---|---|---|
| `bg_check_status` | O formulário do card Segurança infantil | O selo de identidade, o alerta de verificação vencida, a coluna **BG Check** |
| `bg_check_date` | O formulário do card Segurança infantil | A coluna **BG Check Date** (desativada por padrão; os usuários a ativam no seletor de colunas) |
| `pmm_applicant_id` | O formulário do card Segurança infantil | O link do botão **View Background Check** |

## Exemplo 2: códigos contábeis dos fundos {#example-2-fund-gl-account-codes}

Campos de fundo para um código do razão geral, um departamento e um sinalizador de fundo restrito. Campos no formulário de edição do fundo, uma grade de detalhes e selos na página do fundo, um botão **Copiar código contábil** e três colunas na lista de fundos.

```json
{
  "engine": 1,
  "id": "grace-gl-codes",
  "name": "Fund GL Account Codes",
  "description": "Map each fund to a general-ledger account code and department, and flag restricted funds.",
  "version": "1.0.0",
  "objects": {
    "fund": {
      "fields": [
        {
          "key": "gl_account_code",
          "label": "GL Account Code",
          "type": "text",
          "placeholder": "4010-100",
          "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use the format 4010-100" }
        },
        { "key": "department", "label": "Department", "type": "select", "choices": ["General", "Missions", "Youth", "Children", "Facilities"] },
        { "key": "restricted_fund", "label": "Restricted Fund", "type": "boolean", "defaultValue": false, "helperText": "Donor-restricted gifts" }
      ]
    }
  },
  "screens": {
    "fund.edit": {
      "slots": {
        "fields.extra": [
          { "input": "heading", "text": "Accounting" },
          { "bind": "custom.gl_account_code", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.department", "input": "select", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.restricted_fund", "input": "switch", "grid": { "xs": 12 } }
        ]
      }
    },
    "fund.overview": {
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Restricted'", "showIf": "custom.restricted_fund == true", "defaultColor": "warning" },
          { "type": "badge", "bind": "custom.department", "showIf": "isNotEmpty(custom.department)", "defaultColor": "info" }
        ],
        "header.actions": [
          {
            "type": "action",
            "label": "Copy GL Code",
            "icon": "ContentCopy",
            "variant": "text",
            "action": "copyToClipboard",
            "text": "{custom.gl_account_code}",
            "showIf": "isNotEmpty(custom.gl_account_code)"
          }
        ],
        "overview.details": [
          {
            "type": "keyValueGrid",
            "columns": 3,
            "items": [
              { "type": "text", "label": "GL Account Code", "bind": "custom.gl_account_code", "variant": "monospace", "emptyText": "Not set" },
              { "type": "text", "label": "Department", "bind": "custom.department", "emptyText": "Not set" },
              { "type": "boolean", "label": "Restricted", "bind": "custom.restricted_fund", "trueLabel": "Restricted", "falseLabel": "Unrestricted" }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "funds.list": {
      "mode": "patch",
      "columns": [
        { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
        { "id": "department", "label": "Department", "bind": "custom.department", "display": "badge", "defaultColor": "info", "after": "glCode", "sortable": true },
        { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "trueLabel": "Restricted", "falseLabel": "", "after": "department", "align": "center" }
      ],
      "defaultSort": { "column": "name", "direction": "asc" }
    }
  }
}
```

## Exemplo 3: detalhes do pequeno grupo {#example-3-small-group-details}

Campos de grupo para sala de reunião, berçário e um link para o material de estudo. Campos no formulário de edição do grupo, um selo e um card **Detalhes do grupo** na página do grupo (posicionado antes da lista de membros) e uma coluna **Sala** na lista de grupos.

```json
{
  "engine": 1,
  "id": "grace-small-groups",
  "name": "Small Group Details",
  "description": "Record each small group's room, childcare and curriculum.",
  "version": "1.0.0",
  "objects": {
    "group": {
      "fields": [
        { "key": "room", "label": "Meeting Room", "type": "text", "validation": { "maxLength": 40 } },
        { "key": "childcare_provided", "label": "Childcare Provided", "type": "boolean", "defaultValue": false },
        { "key": "curriculum_url", "label": "Curriculum Link", "type": "url", "placeholder": "https://" }
      ]
    }
  },
  "screens": {
    "group.edit": {
      "slots": {
        "fields.extra": [
          { "bind": "custom.room", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.childcare_provided", "input": "switch", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.curriculum_url", "input": "url", "grid": { "xs": 12 } }
        ]
      }
    },
    "group.overview": {
      "sections": { "order": ["custom:group-details", "members"] },
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Childcare'", "showIf": "custom.childcare_provided == true", "defaultColor": "success" }
        ],
        "overview.sections": [
          {
            "id": "group-details",
            "type": "card",
            "title": "Group Details",
            "icon": "MenuBook",
            "children": [
              {
                "type": "keyValueGrid",
                "columns": 3,
                "items": [
                  { "type": "text", "label": "Room", "bind": "custom.room", "emptyText": "Not set" },
                  { "type": "boolean", "label": "Childcare", "bind": "custom.childcare_provided", "trueLabel": "Provided", "falseLabel": "Not provided" },
                  { "type": "link", "label": "Curriculum", "bind": "custom.curriculum_url", "target": "_blank", "emptyText": "None linked" }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "groups.list": {
      "mode": "patch",
      "columns": [
        { "id": "room", "label": "Room", "bind": "custom.room", "after": "name", "sortable": true }
      ]
    }
  }
}
```

### Pacotes iniciais integrados

`STARTER_PACKS` traz doze pacotes completos. Cada um valida sem erros e sem avisos, e cada um posiciona todos os campos que declara. Carregue um deles em **Carregar pacote inicial** no editor para ler ou adaptar:

| Id do pacote | O que faz |
|---|---|
| `background-checks` | Campos de pessoa `bg_check_status`, `bg_check_date` e `pmm_applicant_id`. Adiciona um selo de status, botões condicionais **View** e **Order Background Check**, um alerta de renovação após 700 dias, um card de formulário em linha **Child Safety & Screening** e uma coluna **BG Check** no diretório de pessoas. |
| `accounting-gl-codes` | Campos de fundo `gl_account_code`, `restricted_fund` e `department`. Adiciona campos no formulário de edição do fundo, selos e detalhes na página do fundo e colunas na lista de fundos. |
| `small-group-details` | Campos de grupo `childcare_provided`, `curriculum_url` e `meeting_notes`. Adiciona campos no formulário de edição do grupo, um selo, um botão para copiar o link e um card de detalhes na página do grupo, além de colunas na lista de grupos. |
| `pastoral-care` | Campos de pessoa `baptism_date`, `salvation_date`, `care_priority` e `pastoral_shepherd`. Adiciona campos no formulário de edição de pessoa, um selo de prioridade de cuidado e um card **Cuidado pastoral** na página da pessoa. |
| `kids-medical` | Campos de pessoa `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` e `emergency_contact_phone`. Adiciona campos no formulário de edição de pessoa, um selo e um alerta de **Alergias**, um botão **Ligar para contato de emergência**, um card **Médico e emergência** e colunas de alergias e telefone de emergência no diretório de pessoas. |
| `guest-follow-up` | Campos de pessoa `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` e `next_steps`. Adiciona campos nos formulários de adicionar pessoa e de edição, um menu **Acompanhamento** (ligar, enviar e-mail e uma caixa de diálogo **Registrar acompanhamento**), um alerta de lembrete, um card **Acompanhamento de visitantes** e colunas de primeira visita e acompanhamento no diretório de pessoas. |
| `volunteer-onboarding` | Campos de pessoa `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` e `volunteer_agreement_signed`. Adiciona campos no formulário de edição de pessoa, um card de progresso da integração, uma visualização personalizada **Perfil do voluntário** com um formulário de edição rápida e colunas de habilidades e tamanho de camiseta no diretório de pessoas. |
| `membership-leadership` | Campos de pessoa `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` e `leadership_term_end`. Renomeia o prefixo do nome para **Título**, adiciona campos no formulário de edição de pessoa, um selo de função, alertas de fim de mandato, um card **Membresia e liderança** e colunas de membro desde e função no diretório de pessoas. |
| `giving-statements` | Campos de pessoa `statement_delivery`, `statement_email` e `statement_addressee` e campos de doação `in_kind_item` e `receipt_requested`. Adiciona campos nos formulários de edição de pessoa e de doação, preferências de extratos e ações de número de doador na página de doações da pessoa, e colunas no diretório de pessoas e nas tabelas de doações de lotes e de doações da pessoa. |
| `batch-deposits` | Campos de lote de doações `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` e `reconciled`. Adiciona uma caixa de diálogo **Registrar contagem e depósito**, estatísticas de contado/lançado/diferença e alertas de divergência na página do lote, colunas de depósito na lista de lotes e um card **Lista de conferência das ofertas** ordenado após Doações no painel. |
| `service-plan-production` | Campos de plano `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` e `production_notes`. Adiciona selos, uma caixa de diálogo **Detalhes da produção**, um card **Sermão** com edição em linha e um card **Notas de produção** no plano de culto, além de colunas de sermão na lista de planos. |
| `task-event-tracking` | Campos de tarefa `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` e `estimated_hours`, e campos de evento `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` e `room_condition_notes`. Adiciona campos de tarefa, selos de prioridade, um switch **Ciente** em linha e colunas de prioridade na lista de tarefas, além de uma caixa de diálogo **Verificação de montagem e sala**, detalhes de montagem, uma avaliação do estado da sala e um indicador de público esperado nos eventos. |

---

## Regras {#rules}

`validateCustomizationManifest` aplica todas estas regras:

1. **Dados, não código.** Não há JavaScript, HTML nem CSS em lugar nenhum. Todo valor dinâmico é uma **expressão** isolada (`showIf`, `expr`) ou um **modelo** com partes `{expressão}`.
   - Use **`==` e `!=`**. **`===` e `!==` são erros de sintaxe.** `==` é estrito, exceto que `null` e um valor ausente são iguais (`custom.x == null` é verdadeiro quando `x` nunca foi definido).
   - **Sem chamadas de método.** Escreva `lower(s)`, não `s.toLowerCase()`; `map(list, x => x.id)`, não `list.map(...)`. Existem apenas as [funções integradas](#built-in-functions).
2. **Chaves desconhecidas são erros, em todos os lugares.** O validador sugere a chave válida mais próxima (`unknown field "colour". Did you mean "color"?`).
3. **Apenas ids do catálogo.** Ids de tela, nomes de slot, ids de seção, ids de tabela, ids de coluna integrados, ícones, tipos de widget, de campo de entrada e de ação e funções devem vir dos [catálogos](#catalogs). Erros de digitação são erros, não operações silenciosamente ignoradas.
4. **Declare os campos personalizados e depois posicione-os.** Coloque cada campo em `objects.<objectType>.fields` e leia-o como `custom.<key>`. Um campo declarado não aparece em **lugar nenhum** no B1 Admin até que um slot, formulário, coluna de tabela ou ação o use; por isso, posicione cada campo onde ele é editado e onde é mostrado. (`memberApp` é separado: ele coloca um campo de pessoa no perfil do próprio membro no aplicativo B1.) Um `custom.<key>` não declarado é um **aviso**, e não um erro, porque outro pacote pode declará-lo.
5. **As chaves dos campos são permanentes.** `key` deve corresponder a `/^[a-z][a-z0-9_]*$/` (por exemplo, `bg_check_status`). Os valores são armazenados pela chave, então renomear uma chave deixa os dados existentes órfãos. Altere o `label` em vez disso.
6. **URLs seguras apenas.** As ações `openUrl` e os modelos de `url` de `link`/`image` devem **começar com um literal** `https://<host>`, `mailto:`, `tel:` ou um `/caminho` do aplicativo. `http://`, `javascript:`, `data:`, `vbscript:`, `file:` e `//host` com protocolo relativo são rejeitados. O host deve ser escrito literalmente (não `https://{custom.host}/`).
7. **Lista de permissões para hosts externos.** Todo host `https://` que um modelo abre deve estar listado em `allowedHosts` como nome de host simples (`"app.protectmyministry.com"`, sem protocolo, caminho ou curinga).
8. **Toda `{expressão}` em uma URL é codificada para URL automaticamente.** Um valor como `a/b?c` vira `a%2Fb%3Fc`, então os dados de um campo nunca podem alterar o destino. Não envolva valores com `urlEncode()` dentro de modelos de URL; isso os codificaria duas vezes.
9. **Todo bloco tem um `type`, exceto os campos de entrada em formulários.** Dentro do `fields` de um bloco de formulário e diretamente nos slots de **tela de edição**, um campo de entrada pode ser escrito como `{ "bind": "custom.key", "input": "select" }`. Em qualquer outro lugar, os campos de entrada devem estar dentro de `{ "type": "form", "fields": [...] }`. Nunca coloque um bloco de formulário em uma tela de edição, pois ela já tem um formulário.
10. **Opções.** Os campos `select` e `multiSelect` precisam de `choices`. Os campos de entrada `select`, `multiSelect` e `radio` precisam de `choices`, a menos que vinculem um campo de seleção que já as declare.
11. **Cards de seção precisam de ids.** Um card em um slot de seção (por exemplo, `summary.sections` em `person.overview`) precisa de um `id` antes que `sections.order` possa posicioná-lo como `"custom:<id>"`.
12. **As permissões** são strings `"<Api>.<ContentType>.<Action>"` de `KNOWN_PERMISSIONS`, por exemplo `"MembershipApi.People.Edit"`. Um bloco com `permissions` aparece apenas para usuários que possuam todas elas. Uma permissão desconhecida é um aviso, pois nenhum usuário a teria. `"MembershipApi.Domain.Admin"` é expandida nas permissões individuais no login e nunca aparece nas permissões de um usuário; por isso, use a específica de que você precisa.
13. **`id` válido.** O `id` do pacote deve corresponder a `/^[a-z0-9][a-z0-9-]*$/`, e `engine` deve ser `1`.

---

## Manifesto de nível superior (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Campo | Obrigatório | Tipo | Descrição |
|---|---|---|---|
| `engine` | Sim | `1` | Versão do motor (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Sim | `string` | Slug do pacote, `/^[a-z0-9][a-z0-9-]*$/`. Permanece o mesmo entre as versões do pacote. |
| `name` | Sim | `string` | Exibido em Configurações → Personalizações. |
| `description` | Não | `string` | O que o pacote faz. |
| `version` | Não | `string` | Seu próprio rótulo (por exemplo, `"1.2.0"`). O B1Admin também numera cada versão publicada. |
| `allowedHosts` | Não | `string[]` | Nomes de host simples que os modelos de URL `https://` podem abrir. |
| `objects` | Não | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Campos personalizados por tipo de objeto. |
| `screens` | Não | `{ [screenId]: ScreenCustomization }` | Blocos de slot, layout de seções, substituições de campos e visualizações personalizadas por tela. |
| `tables` | Não | `{ [tableId]: TableCustomization }` | Alterações de colunas por tabela. |
| `$schema` | Não | `string` | URL do JSON Schema para editores. O motor ignora este campo. |

---

## Campos personalizados (`objects`)

```json
"objects": {
  "fund": {
    "fields": [
      { "key": "gl_account_code", "label": "GL Account Code", "type": "text", "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use ####-###" } },
      { "key": "department", "label": "Department", "type": "select", "choices": ["General", { "value": "Missions", "color": "info" }] }
    ]
  }
}
```

| Chave do campo | Obrigatório | Descrição |
|---|---|---|
| `key` | Sim | Slug estável, `/^[a-z][a-z0-9_]*$/`. Deve ser única por tipo de objeto. |
| `label` | Sim | Rótulo padrão em todos os lugares em que o campo aparece. |
| `type` | Sim | Um dos tipos de campo abaixo. |
| `choices` | `select` / `multiSelect` | Cada opção é `"Texto"` ou `{ "value": "Armazenado", "label"?: "Exibido", "color"?: "<color>" }`. Os valores devem ser únicos. |
| `placeholder`, `helperText` | Não | Dicas para o campo de entrada. |
| `defaultValue` | Não | Valor inicial para novos registros. Deve corresponder ao tipo: um booleano, um número, um valor de opção ou uma lista para `multiSelect`. |
| `required` | Não | O campo deve ser preenchido nas telas de edição. |
| `validation` | Não | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` é o código-fonte de uma expressão regular (sem barras), com no máximo 200 caracteres. |
| `permissions` | Não | `{ view?, edit? }`. São mais restritivas que as [permissões padrão](#objects-and-native-fields) do objeto e são aplicadas pela API. |
| `memberApp` | Não | Somente campos de pessoa. `"view"` mostra o campo no perfil do próprio membro no aplicativo B1; `"edit"` também permite que o membro o altere, pelo Grupo de aprovação do diretório quando a igreja tem um. Sem ele, somente a equipe vê o campo. O membro vê o próprio valor independentemente do que `permissions` define. Não permitido em campos `personRef`, `groupRef`, `fundRef` ou `file`. Veja [Mostrando um campo aos membros](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Não | Ordem nas listas genéricas de campos. |

**Tipos de campo:** `text`, `textarea`, `number` (inteiro), `decimal`, `currency`, `boolean`, `date` (armazenado como `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (armazenam o id de um registro) e `file`.

**Tipos legados de campos de pessoa** são convertidos para estes tipos na migração (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** é o código-fonte de uma expressão regular do JavaScript (sem barras nem flags, com no máximo 200 caracteres). Padrões que podem sofrer retrocesso catastrófico são rejeitados: um grupo com repetição que contém outra repetição ou `|`, como `(a+)+`, `([a-z]+)*` ou `(\w+\s?)+`. Escreva `^\w+(\s\w+)*$` em vez de `^(\w+\s?)+$`.

Publicar um pacote cria ou atualiza os seus campos. Eles só aparecem onde o pacote os posiciona (veja [a regra central](#a-regra-central-campos-definidos-em-json-nunca-aparecem-automaticamente)). Remover um campo de um pacote o arquiva. Seus valores armazenados nunca são excluídos.

---

## Telas (`screens`)

```json
"screens": {
  "person.overview": {
    "sections": { "order": ["custom:safety", "attendance"], "hidden": ["deliveryProblems"], "labels": { "giving": "Donations" } },
    "slots": { "identity.badges": [ ... ], "summary.sections": [ ... ] },
    "customViews": [{ "id": "safety", "label": "Safety", "icon": "Shield", "blocks": [ ... ] }]
  },
  "person.edit": {
    "fieldOverrides": { "person.membershipStatus": { "label": "Status" } }
  }
}
```

- **`slots`**: associa um nome de slot a uma lista de blocos. Slots que um manifesto não preenche não renderizam nada. Veja [Telas, slots e seções](#screens-slots-and-sections) para todos os slots.
- **`sections`**: `order` lista os ids de seções integradas e os ids `custom:<cardId>` na ordem em que devem aparecer. Seções que você não lista mantêm a ordem nativa depois das listadas. `hidden` remove seções e `labels` as renomeia. Apenas `person.overview`, `group.overview` e `dashboard` têm seções; `sections` em qualquer outro lugar é um erro.
- **`fieldOverrides`** (**apenas telas de edição**, por exemplo `person.edit`): indexado por um caminho de campo nativo (`"person.membershipStatus"`) ou por `"custom.<key>"`. Cada substituição é `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Um campo não pode ser ao mesmo tempo oculto e obrigatório. Telas de visão geral não têm formulário nativo para alterar, então `fieldOverrides` nelas é um erro.
- **`customViews`**: páginas de detalhe abertas em `?view=custom:<id>`, cada uma com `{ id, label, icon?, permissions?, blocks }`. Estão disponíveis em `person.overview` e `group.overview`.

**Telas de edição** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) colocam os campos de entrada dos slots dentro do formulário nativo, então eles são salvos junto com ele. Nas telas de visão geral, colete valores com um bloco `form`, um bloco `inlineEdit` ou uma ação `openModal` que contenha um formulário.

---

## Blocos

Todo bloco aceita estas **chaves comuns**:

| Chave | Descrição |
|---|---|
| `id` | Letras, dígitos, `-` e `_`. Deve ser único dentro de uma tela. Obrigatório para cards que `sections.order` posiciona. |
| `showIf` | Expressão. O bloco é renderizado apenas quando é verdadeiro. |
| `permissions` | `string[]`. O usuário deve possuir todas elas. |
| `grid` | `{ xs?, sm?, md?, lg? }`, cada um de 1 a 12 (colunas do MUI Grid). |

### Widgets de exibição

`{ "type": "<widget>", "bind": "<path>" }` ou `{ "type": "<widget>", "expr": "<expression>" }`. É obrigatório exatamente um entre `bind` e `expr`. `link` e `image` podem usar apenas `url`.

| Widget | Mostra | Chaves extras |
|---|---|---|
| `text` | Texto simples | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Um chip colorido | `colorMap` (valor → cor), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Uma data localizada | |
| `relativeDate` | "há 3 dias" / "em 2 semanas" | |
| `age` | Idade em anos a partir de uma data | |
| `currency` | Um valor monetário | |
| `number` | Um número formatado | |
| `percent` | Pontos percentuais: `42` aparece como `42%` (não como uma fração de 0 a 1) | |
| `boolean` | Sim / Não | `trueLabel`, `falseLabel` |
| `email` | Um link `mailto:` | `copyable` |
| `phone` | Um link `tel:` | `copyable` |
| `link` | Um link | `url` (modelo de URL) ou um valor `url` vinculado; `target` |
| `tagList` | Chips para uma lista ou texto separado por vírgulas | `colorMap`, `defaultColor`, `variant` |
| `rating` | Estrelas | `max` |
| `progress` | Uma barra de progresso | `max` (padrão 100) |
| `image` | Uma imagem | `url` ou um valor vinculado. Um endereço de imagem vindo de uma `expr` só carrega a partir de um `/caminho` do aplicativo ou de um host `https://` em `allowedHosts`. |
| `markdown` | Markdown renderizado (higienizado) | |
| `entityLink` | Um link para um registro pelo id | `entityType` (obrigatório) |

Todo widget também aceita `label` (exibido como legenda ou como chave em um `keyValueGrid`) e `emptyText` (exibido quando o valor está vazio). Um campo `file` aparece como um link para o arquivo enviado (seu widget padrão é `link`). Um `link` que **vincula** um campo personalizado `url` (em vez de um modelo `url`) abre qualquer endereço `https://` que o campo contenha. A lista de hosts permitidos se aplica apenas aos modelos de URL escritos no manifesto, e o B1Admin ainda rejeita valores que não sejam https em tempo de execução.

**Cores:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Blocos de layout

| Tipo | Chaves | Observações |
|---|---|---|
| `card` | `title`?, `subtitle`? (modelos), `icon`?, `children` | Um card com título. Em um slot de seção, dê a ele um `id`. |
| `grid` | `spacing`?, `children` | Os filhos usam os próprios vãos de `grid`. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` contém widgets de exibição. O `label` de cada item é a chave. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Um painel de indicador (KPI). |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` e `text` são modelos. |
| `divider` | `label`? | |

### Blocos interativos

| Tipo | Chaves | Observações |
|---|---|---|
| `action` | Veja [Ações](#actions-links--buttons). | Um botão ou link. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Uma linha de botões ou um menu. |
| `form` | `title`?, `submitLabel`?, `fields` | Um formulário em linha que salva os valores vinculados do registro atual. `fields` pode conter apenas campos de entrada. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Mostra um valor com um botão de lápis para editá-lo no próprio lugar. |

### Campos de entrada

`{ "bind": "custom.key", "input": "<input>" }` dentro de `form.fields` ou de um slot de tela de edição. Escreva `{ "type": "input", ... }` para um bloco de entrada explícito.

| Chave | Descrição |
|---|---|
| `input` | Um dos tipos de entrada abaixo. Pode ser omitido quando `bind` aponta para um campo declarado no pacote ou um campo nativo: nesse caso, o padrão depende do tipo do campo (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... veja `DEFAULT_INPUT_FOR_FIELD_TYPE`). Obrigatório para `heading`, `divider`, `infoText` e campos não declarados. |
| `bind` | O caminho do valor que o campo edita: `custom.<key>` ou um campo nativo editável, como `person.contactInfo.email`. Não é usado por `heading`, `divider` ou `infoText`. Campos nativos somente leitura não podem ser vinculados. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Usam por padrão a definição do campo vinculado. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Modelo para `heading` e `infoText`, ou o texto completo do consentimento de um `consentCheckbox` (separado do seu `label` curto). |
| `min`, `max`, `step` | Para `number`, `slider` e `rating`. |

**Tipos de campo de entrada:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, e os apenas de layout `heading`, `divider` e `infoText`.

Um campo de entrada que não combina com o tipo do seu campo é um aviso, por exemplo um campo `date` vinculado a um campo `boolean`. Campos booleanos aceitam `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` ou `radio`. Campos `personRef` aceitam `personLookup`, `groupRef` aceita `groupLookup` e `fundRef` aceita `fundLookup`.

---

## Ações (links e botões) {#actions-links--buttons}

```json
{
  "type": "action",
  "label": "View Background Check",
  "icon": "VerifiedUser",
  "variant": "outlined",
  "color": "primary",
  "action": "openUrl",
  "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
  "target": "_blank",
  "showIf": "isNotEmpty(custom.pmm_applicant_id)",
  "permissions": ["MembershipApi.People.View"],
  "confirm": { "title": "Leave B1Admin?", "message": "Open {person.name.display} in PMM?", "confirmLabel": "Open" }
}
```

| `action` | Chaves obrigatórias | Comportamento |
|---|---|---|
| `openUrl` | `url` | Preenche o modelo de URL (cada `{expr}` é codificada para URL), verifica com `isSafeActionUrl` e abre. `target` é `_blank` (aberto com `rel="noopener noreferrer"`) ou `_self`. |
| `navigate` | `to` | Navegação interna para um modelo de caminho que começa com uma única `/`, por exemplo `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Copia o modelo preenchido e mostra uma confirmação. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Abre uma caixa de diálogo com quaisquer blocos, inclusive um `form`. |
| `startWorkflow` | `workflowId` | Inscreve a pessoa atual em um fluxo de trabalho. Funciona apenas em telas e tabelas de pessoas. |
| `triggerWebhook` | `webhookKey` | Envia um evento `customization.action` com o registro atual para o webhook cujo id ou nome é `webhookKey` (**Configurações → Desenvolvedor → Webhooks**). Ele passa pelo servidor, então nenhum segredo chega ao navegador. Precisa de um registro, por isso não é permitido em `dashboard`. |

Outras chaves: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` exige `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (de [Ícones](#icons)) e `confirm` (`{ title, message, confirmLabel? }`, em que `message` é um modelo). Uma chave que pertence a outro tipo de ação é um erro, por exemplo `to` em um `openUrl`.

**Regras de URL:**

| A URL começa com | Permitida? |
|---|---|
| `https://<host literal>` | Sim, se o host estiver em `allowedHosts` |
| `mailto:`, `tel:` | Sim |
| `/caminho` (do aplicativo) | Sim |
| `{expressão}` (sem prefixo literal) | Não. O destino não pode ser verificado. |
| `https://{expressão}` | Não. O host deve ser literal. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, qualquer outra coisa | Não |
| Qualquer coisa que contenha `\` (por exemplo `/\evil.com`, `/foo\bar`) | Não. Os navegadores leem `\` como `/`. |
| `https://usuario:senha@host` | Não |

---

## Tabelas (`tables`)

```json
"tables": {
  "funds.list": {
    "mode": "patch",
    "columns": [
      { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
      { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "after": "glCode" },
      { "id": "taxDeductible", "label": "Tax Status" }
    ],
    "defaultSort": { "column": "name", "direction": "asc" },
    "rowActions": [
      { "type": "action", "label": "Ledger", "icon": "Receipt", "variant": "icon", "action": "navigate", "to": "/donations/funds/{row.id}" }
    ]
  }
}
```

- **`mode: "patch"`** (o padrão) mantém as colunas integradas. Liste um **id de coluna integrada** para substituir o seu `label`, `display`, `width`, `align`, `sortable` ou `hidden`, ou para movê-la. Liste um **id novo** com `bind` ou `expr` para adicionar uma coluna. Novas colunas são inseridas antes das colunas de sistema finais (`edit`, `actions`, `deleteOption`), a menos que `before`/`after` as posicione. As movimentações são executadas na ordem da lista e podem referenciar colunas adicionadas mais adiante na lista.
- **`mode: "replace"`** mostra exatamente as colunas listadas, na ordem listada. Um id integrado listado mantém a renderização nativa. `before` e `after` são ignorados.
- **Chaves de coluna:** `id`, `label`, `bind` | `expr`, `display` (qualquer widget de exibição; por padrão é o widget do campo vinculado, então um `select` vinculado é um `badge` e um `boolean` vinculado é `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (pixels ou um valor CSS como `"120px"` ou `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (remove a coluna por completo), `defaultVisible` (`false` significa que ela é oferecida no seletor de colunas, mas desativada por padrão), `before` / `after`, `permissions` e `exportable` (incluída na exportação CSV; o padrão é verdadeiro).
- **Escopo da linha:** `row` (e o nome do objeto, por exemplo `person`, que é o mesmo registro), `custom` (os valores personalizados da linha), `user` e `church`.
- Os usuários ainda podem mostrar e ocultar colunas por conta própria. **Restaurar padrão da igreja** os devolve ao layout do manifesto.

---

## Expressões e modelos

### Nomes disponíveis

| Onde | Nomes |
|---|---|
| Tela com um registro (por exemplo `person.overview`) | `<objectType>` (por exemplo `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tabelas (colunas, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` é o usuário conectado (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` é a igreja atual (`church.id`, `church.name`, `church.subDomain`). Ler um nome desconhecido é um erro. Ler um caminho nativo desconhecido (por exemplo `person.contactInfo.emial`) é um aviso.

### Sintaxe

- Literais: `'texto'`, `"texto"`, `12`, `1.5`, `true`, `false`, `null`, listas `[a, ...b]` e objetos `{ a: 1, ...c }`.
- Caminhos: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Operadores: `!`, `-` unário, `*`, `/`, `%`, `+` (soma números; caso contrário, concatena textos), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :` e parênteses. `<`, `>`, `<=` e `>=` são `false` quando um dos lados está vazio (`null`, ausente, `''`), então `age(person.birthDate) < 18` é falso para quem não tem data de nascimento.
- Funções anônimas: `x => x.id` e `(x, i) => i`. Funcionam apenas como argumentos de `map`, `filter` e `find`.
- Não permitido: `===`, `!==`, `=`, chamadas de método, `__proto__`, `prototype` e `constructor`. As expressões são limitadas a 200 níveis de aninhamento e 2.000 caracteres.
- Toda avaliação tem um orçamento: 10.000 passos, 200 níveis de aninhamento em tempo de execução (incluindo recursão por meio de funções anônimas), 50.000 caracteres de texto construído e listas de 5.000 itens. Uma expressão que excede o limite falha, o que oculta um bloco `showIf` em vez de travar a tela.

### Modelos

Propriedades de texto incorporam expressões entre chaves: `"Última verificação em {formatDate(custom.bg_check_date)}."`. Essas propriedades são modelos: `title` e `text` de alertas, `title` e `subtitle` de cards, `helperText` de estatísticas, o `text` de `heading` / `infoText` / `copyToClipboard`, `title` de caixas de diálogo, `message` de confirmações, `url` e `to`. Valores ausentes aparecem como texto vazio. Em `url` e `to`, todo valor é codificado para URL.

### Funções integradas {#built-in-functions}

| Função | Descrição |
|---|---|
| `daysSince(date)` | Dias inteiros desde `date` até hoje (`null` se vazio). |
| `daysUntil(date)` | Dias inteiros de hoje até `date`. |
| `age(date)` | Anos inteiros desde `date`, por exemplo `age(person.birthDate)`. `null` se vazio, inválido ou no futuro. |
| `yearsSince(date)` | Anos inteiros decorridos desde `date`, por exemplo `yearsSince(custom.baptism_date)`. `null` se vazio; negativo para datas futuras. |
| `today()` | A data local de hoje como `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (padrão), `long`, `iso`, `monthDay`, `monthYear` ou `dateTime`. Valores `YYYY-MM-DD` (e a forma da API à meia-noite UTC, `YYYY-MM-DDT00:00:00.000Z`) são datas locais, então nunca mudam de dia. |
| `formatCurrency(amount, code?)` | Por exemplo `$1,234.50` (padrão `USD`). |
| `formatNumber(n, decimals?)` | Por exemplo `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Caixa do texto e espaços em branco. |
| `concat(a, b, ...)` | Texto unido. Se o primeiro argumento for uma lista, retorna uma única lista combinada. |
| `coalesce(a, b, ...)` | O primeiro valor que não seja `null`, ausente ou `''`. |
| `includes(listOrText, value)` | Teste de pertencimento ou de substring. |
| `len(v)` | Tamanho de uma lista ou texto, ou o número de chaves de um objeto. As funções de lista também aceitam uma lista codificada em JSON, como um valor bruto de multiSelect `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Auxiliares de lista. `find` retorna `null` quando nada corresponde. |
| `join(list, sep?)`, `split(text, sep?)` | O separador padrão é `', '` para `join` e `','` para `split` (as partes são aparadas). |
| `replace(text, search, replacement)` | Substitui todas as ocorrências. Texto simples, não expressão regular. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` e `max` também aceitam uma lista. |
| `toNumber(v)`, `toString(v)` | `toNumber` retorna `null` quando o valor não é um número. `toString` transforma `null` em `''`. |
| `urlEncode(v)` | `encodeURIComponent`. Não é necessária dentro de modelos de URL. |
| `isEmpty(v)`, `isNotEmpty(v)` | Vazio significa `null`, ausente, texto em branco, `[]` ou `{}`. |

### Padrões comuns

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Combinando pacotes

Uma igreja pode ativar vários pacotes, por exemplo *Verificação de antecedentes*, *Códigos contábeis* e um pacote de ajustes específico da igreja. `mergeCustomizationManifests` os combina na ordem em que estão armazenados, e os pacotes posteriores vencem os conflitos:

- `allowedHosts` são combinados (união).
- **Campos** são mesclados pela `key`, e a definição posterior substitui a anterior.
- **Slots** são concatenados: os blocos de cada pacote são acrescentados.
- **`sections`**: um `order` posterior substitui o anterior, as listas `hidden` são combinadas e os `labels` são mesclados.
- **`fieldOverrides`** são mesclados propriedade por propriedade.
- **`customViews`** são mesclados pelo `id`.
- **Tabelas** em modo `patch` são compostas coluna por coluna, então um pacote posterior pode ocultar ou mover uma coluna que um pacote anterior adicionou. Uma tabela `replace` posterior descarta as colunas anteriores. `defaultSort` assume o último valor informado. `rowActions` se acumulam e são substituídas pelo `id`.

---

## Catálogos {#catalogs}

### Objetos e campos nativos {#objects-and-native-fields}

| Tipo de objeto | Rótulo | Permissão padrão de visualização / edição | Campos nativos (`*` = somente leitura) |
|---|---|---|---|
| `person` | Pessoa | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Família | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Grupo | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Membro do grupo | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fundo | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Doação | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Lote de doações | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campanha | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Evento | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plano | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Tarefa | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Música | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Telas, slots e seções {#screens-slots-and-sections}

| Id da tela | Tela | Registro | Tela de edição | Slots | Seções integradas |
|---|---|---|---|---|---|
| `person.overview` | Registro de pessoa | `person` | Não | `identity.header` — Abaixo do nome da pessoa no cartão de identidade<br />`identity.badges` — Chips ao lado do status de membresia no cartão de identidade<br />`identity.details` — Linhas extras nos dados de contato do cartão de identidade<br />`identity.actions` — Botões na parte inferior do cartão de identidade<br />`summary.top` — Acima dos cards de resumo (alertas, faixas)<br />`summary.sections` (slot de seção) — Cards entre as seções de resumo; dê a cada card um id para ordená-lo com `custom:<id>`<br />`summary.bottom` — Abaixo dos cards de resumo | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Aceita `customViews` |
| `person.edit` | Editar pessoa | `person` | Sim | `before.name` — Campos acima dos campos de nome<br />`after.contact` — Campos após os campos de contato<br />`after.demographics` — Campos após status de membresia, data de nascimento, gênero e outros dados demográficos<br />`custom.sections` — Cards extras de campos no fim do formulário<br />`actions` — Botões ao lado de Salvar / Cancelar | — |
| `person.create` | Adicionar pessoa | `person` | Sim | `fields.extra` — Campos após os campos integrados de nome e e-mail | — |
| `person.giving` | Doações da pessoa | `person` | Não | `header.actions` — Botões no cabeçalho de doações<br />`summary.top` — Acima da lista de doações<br />`summary.bottom` — Abaixo da lista de doações | — |
| `group.overview` | Registro de grupo | `group` | Não | `header.badges` — Chips ao lado do título do registro<br />`header.actions` — Botões no cabeçalho do registro<br />`overview.top` — Acima da visão geral do grupo<br />`overview.sections` (slot de seção) — Cards entre as seções da visão geral; dê a cada card um id para ordená-lo com `custom:<id>`<br />`overview.bottom` — Abaixo da visão geral do grupo | `members`, `sessions`, `calendar`, `health`, `notes`<br />Aceita `customViews` |
| `group.edit` | Editar grupo | `group` | Sim | `fields.extra` — Campos após os campos integrados do grupo<br />`custom.sections` — Cards extras de campos no fim do formulário | — |
| `fund.overview` | Registro de fundo | `fund` | Não | `header.badges` — Chips ao lado do título do registro<br />`header.actions` — Botões no cabeçalho do registro<br />`overview.top` — Acima das doações do fundo<br />`overview.details` — Detalhes chave/valor abaixo do nome do fundo<br />`overview.bottom` — Abaixo das doações do fundo | — |
| `fund.edit` | Editar fundo | `fund` | Sim | `fields.extra` — Campos após os campos integrados do fundo | — |
| `donationBatch.overview` | Lote de doações | `donationBatch` | Não | `header.actions` — Botões no cabeçalho do lote<br />`summary.top` — Acima das doações do lote<br />`summary.bottom` — Abaixo das doações do lote | — |
| `donation.edit` | Editar doação | `donation` | Sim | `fields.extra` — Campos após os campos integrados da doação | — |
| `campaign.overview` | Registro de campanha | `campaign` | Não | `header.badges` — Chips ao lado do título do registro<br />`header.actions` — Botões no cabeçalho do registro<br />`overview.top` — Acima do progresso das promessas<br />`overview.bottom` — Abaixo do progresso das promessas | — |
| `campaign.edit` | Editar campanha | `campaign` | Sim | `fields.extra` — Campos após os campos integrados da campanha | — |
| `plan.overview` | Plano de culto | `plan` | Não | `header.badges` — Chips ao lado do título do registro<br />`header.actions` — Botões no cabeçalho do registro<br />`overview.top` — Acima dos itens e equipes do plano<br />`overview.bottom` — Abaixo dos itens e equipes do plano | — |
| `task.overview` | Tarefa | `task` | Não | `header.badges` — Chips ao lado do título do registro<br />`header.actions` — Botões no cabeçalho do registro<br />`details.extra` — Linhas extras nos detalhes da tarefa<br />`overview.bottom` — Abaixo da conversa da tarefa | — |
| `task.edit` | Editar tarefa | `task` | Sim | `fields.extra` — Campos após os campos integrados da tarefa | — |
| `dashboard` | Painel | — | Não | `top` — Acima dos cards do painel<br />`sections` (slot de seção) — Cards entre os cards do painel; dê a cada card um id para ordená-lo com `custom:<id>`<br />`bottom` — Abaixo dos cards do painel | `plans`, `tasks`, `groups` |
| `event.overview` | Evento | `event` | Não | `header.actions` — Botões no cabeçalho do evento<br />`details.extra` — Linhas extras nos detalhes do evento<br />`overview.bottom` — Abaixo dos detalhes do evento | — |
| `registrations.overview` | Inscrições do evento | `event` | Não | `header.actions` — Botões no cabeçalho das inscrições<br />`summary.top` — Acima da lista de inscrições<br />`summary.bottom` — Abaixo da lista de inscrições | — |

Somente telas com seções integradas (ou um slot de seção) aceitam `sections`; nas demais, isso é um erro e não é ignorado silenciosamente.

### Tabelas

| Id da tabela | Tabela | Linhas | Ids de colunas integradas |
|---|---|---|---|
| `people.directory` | Diretório de pessoas | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Grupos | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Membros do grupo | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fundos | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Doações do fundo | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Lotes de doações | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Doações do lote | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Doações da pessoa | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Campanhas | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Tarefas | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Planos de culto | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Inscrições em eventos | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Ícones {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Validação e testes

Valide antes de publicar (ou antes de entregar a um administrador um JSON escrito por IA). Corrija todos os **erros** (a publicação fica bloqueada) e todos os **avisos**.

```bash
# CLI (installed with the package)
npx churchapps-customizations validate my-pack.json            # human-readable, exits 1 on errors
npx churchapps-customizations validate my-pack.json --strict   # also fails on warnings
npx churchapps-customizations validate my-pack.json --json     # full result + impact summary
```

```ts
import { validateCustomizationManifest, summarizeManifestImpact } from "@churchapps/customizations";

const result = validateCustomizationManifest(JSON.parse(text));
// { valid, errors: [{ path, message, severity }], warnings: [...] }
for (const e of result.errors) console.log(`${e.path}: ${e.message}`);
// e.g. screens['person.overview'].slots['identity.actions'][0].url: host "evil.com" isn't in allowedHosts; add "evil.com" to the manifest's "allowedHosts"

console.log(summarizeManifestImpact(manifest, previousVersion).summaryLines);
// ["+3 custom fields on Person", "Customizes Person record (10 blocks in 4 slots, section layout)", "People directory table: +2 columns", ...]
```
