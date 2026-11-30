---
title: "Zapier"
description: "Conecte o B1 Admin ao Zapier para iniciar automações com novas pessoas, doações e membros de grupos, e gravar registros de volta no B1 sem programar."
---

# Zapier

<div class="article-intro">

O aplicativo oficial do B1.church no Zapier permite que um Zap reaja a eventos da sua igreja (nova pessoa, nova doação, novo membro de grupo, …) e grave registros de volta no B1. Sem programação, sem infraestrutura -- você monta tudo no editor de arrastar e soltar do Zapier, cola uma chave de API e ativa o Zap.

</div>

:::caution Aguardando a aprovação do Zapier
O aplicativo B1.church está pronto e funcionando, mas ainda aguarda a revisão do Zapier antes de aparecer publicamente no diretório de apps do editor de Zaps. Até ser aprovado, somente contas convidadas podem usá-lo. Tudo o que está abaixo descreve como ele funcionará depois da aprovação.
:::

<div class="prereqs">
<h4>Antes de começar</h4>

- Uma conta no [Zapier](https://zapier.com) (o plano gratuito basta para alguns Zaps)
- Um administrador da igreja com a permissão **Editar configurações** no B1Admin (você criará uma chave de API)
- Uma ideia do que você quer fazer -- por exemplo, "quando uma pessoa for adicionada no B1, incluí-la na minha lista do Mailchimp"

</div>

## Gatilhos, ações e buscas {#triggers-and-actions}

### Gatilhos

Há um gatilho para cada [evento de webhook](../../developer/api/webhooks.md#event-catalog) do B1, 25 no total. Todo gatilho exige o escopo **`settings:write`**, porque ativar o Zap registra um webhook para ele. A última coluna mostra o escopo extra que permite ao Zapier carregar registros reais da sua igreja ao testar o gatilho. Sem esse escopo, ou quando a coluna diz *somente exemplo*, o teste usa um exemplo integrado e o gatilho continua funcionando.

| Gatilho | Evento do B1 | Dispara quando | Escopo para registros reais de teste |
|---|---|---|---|
| Nova pessoa | `person.created` | Uma pessoa é adicionada | `people:read` |
| Pessoa atualizada | `person.updated` | Um cadastro de pessoa é alterado | `people:read` |
| Pessoa excluída | `person.destroyed` | Uma pessoa é excluída ou anonimizada | Somente exemplo |
| Novo grupo | `group.created` | Um grupo é criado | Não é necessário |
| Grupo atualizado | `group.updated` | As configurações de um grupo são alteradas | Não é necessário |
| Grupo excluído | `group.destroyed` | Um grupo é excluído | Somente exemplo |
| Novo membro de grupo | `group.member.added` | Uma pessoa é adicionada a um grupo | `groups:read` |
| Membro de grupo removido | `group.member.removed` | Uma pessoa é removida de um grupo | Somente exemplo |
| Nova solicitação para entrar no grupo | `group.member.requested` | Uma pessoa pede para entrar em um grupo que exige aprovação | Somente exemplo |
| Nova família | `household.created` | Uma família é criada | `people:read` |
| Família atualizada | `household.updated` | Uma família é editada | `people:read` |
| Família excluída | `household.destroyed` | Uma família é excluída | Somente exemplo |
| Nova doação | `donation.created` | Uma contribuição é registrada, por lançamento manual ou por doações online | `donations:read` |
| Doação atualizada | `donation.updated` | Uma doação existente é editada | `donations:read` |
| Novo registro de presença | `attendance.recorded` | A presença de uma pessoa é registrada, por check-in ou por marcação como presente | Somente exemplo |
| Nova saída de presença | `attendance.checkout` | Uma pessoa tem a saída registrada de um culto ou aula | Somente exemplo |
| Nova sessão de presença | `session.created` | Uma sessão de presença (uma reunião de grupo ou culto em uma data) é criada | Somente exemplo |
| Novo envio de formulário | `form.submission.created` | Um formulário é enviado | `forms:write` |
| Novo evento | `event.created` | Um evento do calendário é criado | Somente exemplo |
| Evento atualizado | `event.updated` | Um evento do calendário é alterado | Somente exemplo |
| Evento excluído | `event.destroyed` | Um evento do calendário é excluído | Somente exemplo |
| Nova inscrição | `registration.created` | Alguém se inscreve em um evento | Somente exemplo |
| Inscrição cancelada | `registration.cancelled` | Uma inscrição em evento é cancelada | Somente exemplo |
| Novo membro de lista | `list.member.added` | A atualização noturna acrescenta uma pessoa a uma lista salva | Somente exemplo |
| Membro de lista removido | `list.member.removed` | A atualização noturna remove uma pessoa de uma lista salva | Somente exemplo |

Dois destes se comportam de forma diferente do que o nome sugere:

- **Nova doação** dispara uma vez, quando a contribuição é registrada pela primeira vez. Ele não dispara de novo quando uma contribuição pendente (uma transferência bancária que ainda está sendo compensada, por exemplo) é concluída depois.
- **Novo membro de lista** e **Membro de lista removido** só disparam para uma [lista salva](../people/lists.md#nightly-refresh) com **Atualizar todas as noites** marcado, e disparam durante essa atualização noturna, e não no momento em que uma pessoa passa a corresponder ou deixa de corresponder.

### Ações

| Ação | O que faz | Escopo |
|---|---|---|
| Criar pessoa | Adiciona uma nova pessoa a partir de nome, sobrenome e, opcionalmente, e-mail e celular | `people:write` |
| Atualizar pessoa | Altera o nome, o sobrenome, o e-mail, o celular ou o status de membro de uma pessoa. Os campos deixados em branco mantêm o valor atual | `people:write` |
| Adicionar doação | Registra uma doação, com um fundo opcional. Deixe **Pessoa** em branco para uma contribuição anônima | `donations:write` |
| Adicionar membro ao grupo | Adiciona uma pessoa a um grupo | `groups:write` |
| Remover membro do grupo | Remove uma pessoa de um grupo. Interrompe o Zap se ela não estiver no grupo | `groups:write` |
| Encontrar pessoa | Busca uma pessoa por ID, e-mail ou nome. Interrompe o Zap se ninguém corresponder | `people:read` |

O app não tem uma ação para adicionar uma pessoa a uma lista salva, criar uma família ou registrar presença.

### Buscas

| Busca | O que faz | Escopo |
|---|---|---|
| Encontrar pessoa | Encontra uma pessoa por ID, e-mail ou nome | `people:read` |
| Encontrar grupo | Encontra um grupo pelo nome exato, ignorando maiúsculas e minúsculas | Não é necessário |
| Encontrar ou criar pessoa | Executa Encontrar pessoa e, se ninguém corresponder, cria a pessoa | `people:write` |

**Encontrar pessoa** usa o primeiro entre ID, e-mail e nome que você preencher. Um e-mail precisa corresponder ao endereço inteiro (sem considerar maiúsculas), enquanto um nome pode corresponder a parte de um nome; quando várias pessoas correspondem a um nome, é usada a primeira pelo sobrenome. Ela existe tanto como busca quanto como ação. A busca não retorna nada quando ninguém corresponde, e a ação interrompe o Zap com um erro. Use **Encontrar ou criar pessoa** quando alguém que ainda não está no B1 deve ser adicionado.

Combine-os livremente com qualquer um dos mais de 7.000 apps compatíveis com o Zapier.

## Configuração {#setup}

### 1. Crie uma chave de API do B1 {#1-create-a-b1-api-key}

1. No B1Admin, acesse **Configurações → Desenvolvedor → Chaves de API**.
2. Clique em **Nova chave de API**, dê um nome como "Zapier" e selecione os escopos de que o Zap precisa.
3. **Importante:** inclua sempre o escopo **`settings:write`**. O Zapier verifica a chave contra a lista de webhooks do B1 quando você a conecta, e os gatilhos do B1 registram um webhook em seu nome quando o Zap é ativado -- ambos exigem `settings:write`. Uma chave sem ele falha no teste de conexão, mesmo que os seus Zaps usem apenas ações do B1.
4. Conceda também os escopos que os seus gatilhos, ações e buscas precisam. As tabelas acima os listam. Por exemplo, Adicionar doação precisa de `donations:write` e Criar pessoa precisa de `people:write`.
5. Salve. A chave completa `cak_…` é exibida **uma única vez** -- copie-a.

### 2. Conecte o Zapier ao B1 {#2-connect-zapier-to-b1}

1. No Zapier, crie um novo Zap.
2. Quando você escolher um gatilho ou uma ação do B1 pela primeira vez, o Zapier pedirá que você **faça login no B1.church**.
3. Cole a chave de API da etapa 1 no campo **API Key** (deixe **API URL** em branco) e clique em **Yes, Continue**. O Zapier valida a chave com a sua igreja.

A conexão fica salva no Zapier e é reutilizada por todos os Zaps da sua conta.

### 3. Monte o Zap {#3-build-the-zap}

Escolha um gatilho e depois adicione uma ou mais etapas de ação. Os exemplos abaixo mostram como.

## Receitas comuns {#common-recipes}

### Adicionar novas pessoas do B1 ao Mailchimp {#add-new-b1-people-to-mailchimp}

- **Gatilho** -- B1: Nova pessoa
- **Ação** -- Mailchimp: Adicionar/atualizar assinante. Mapeie `name__first`, `name__last` e `contactInfo__email` do B1 para os campos Nome, Sobrenome e E-mail do Mailchimp.

### Publicar doações em um canal do Slack com um cartão mais completo do que o conector integrado {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Gatilho** -- B1: Nova doação
- **Ação** -- Slack: Enviar mensagem no canal. Componha qualquer layout -- botões, anexos etc. -- que o [conector Slack integrado](./slack-discord.md) não consegue fazer.

### Adicionar novos membros de grupos a um Grupo do Google {#add-new-group-members-to-a-google-group}

- **Gatilho** -- B1: Novo membro de grupo
- **Ação** -- Filtro pelo Zapier: continue somente se o `groupId` do gatilho for o grupo do B1 que você deseja
- **Ação** -- B1: Encontrar pessoa (use o `personId` do gatilho para buscar o e-mail)
- **Ação** -- Grupos do Google: Adicionar membro

### Encaminhar envios de formulários para um gerenciador de projetos {#forward-form-submissions-to-a-project-tracker}

- **Gatilho** -- B1: Novo envio de formulário
- **Ação** -- Notion / Linear / Asana / Trello: Criar página / issue / tarefa

## Como os gatilhos funcionam por dentro {#how-triggers-work-under-the-hood}

Os gatilhos são **REST hooks**, e não consultas periódicas -- o Zapier não consulta o B1 a cada 15 minutos. Quando você ativa o Zap, o Zapier pede ao B1 que registre um webhook apontando para uma URL privada do Zapier; quando o evento acontece, o B1 envia o envelope para o Zapier e o seu Zap começa **em poucos segundos**. Ao desativar o Zap, o Zapier pede ao B1 que exclua o webhook -- sem assinaturas órfãs.

Isso significa que o gatilho só dispara para eventos que acontecem **depois** de o Zap ser ativado. Não há retroação: ativar um Zap não reprocessa as doações de ontem.

## Limites e observações {#limits--notes}

- **Vários Zaps com o mesmo gatilho** registram, cada um, o seu próprio webhook no B1 -- não há conflito, mas vale saber caso você esteja olhando **Configurações → Desenvolvedor → Webhooks** e estranhe as três linhas idênticas `Zapier — donation.created`.
- **Dados de teste na configuração do Zap.** Ao montar um Zap, o Zapier pede dados de exemplo para mapear os campos. Para pessoas, grupos, membros de grupos, famílias, doações e envios de formulários, ele busca registros recentes da sua igreja, desde que a chave tenha o escopo de leitura indicado na tabela de gatilhos. Para todos os outros gatilhos, e quando a chave não tem esse escopo, ele usa um exemplo integrado.
- **Falhas de ação aparecem como erros do Zap** no histórico de tarefas do Zapier. Causa comum: uma chave de API sem o escopo certo (por exemplo, a ação "Adicionar doação" precisa de `donations:write`). Gere a chave novamente com os escopos corretos e reconecte no Zapier.
- **Cotas de chamadas de API de saída** -- cada chamada à API do B1 feita por uma ação conta para a sua cota de tarefas do Zapier, e não para nada do lado do B1.

## Solução de problemas {#troubleshooting}

- **"Authentication failed"** ao conectar -- a chave de API está errada, foi excluída ou não tem `settings:write`. Crie uma nova chave no B1Admin com `settings:write` e os escopos de recursos que o Zap usa (os escopos não podem ser alterados em uma chave existente) e, em seguida, atualize a conexão.
- **O gatilho nunca dispara** -- confirme se o webhook foi realmente registrado: no B1Admin, **Configurações → Desenvolvedor → Webhooks** deve mostrar uma linha chamada "Zapier — &lt;evento&gt;". Se ela não aparecer, a chave de API provavelmente não tinha `settings:write` quando você ativou o Zap. Corrija a chave, desligue o Zap e ligue-o novamente.
- **O gatilho dispara duas vezes** -- o Zapier ocasionalmente reenvia um evento se a confirmação de recebimento foi perdida. Use uma etapa "Filter by Zapier" sobre um ID exclusivo (por exemplo, o `id` da pessoa) se precisar de deduplicação estrita.

## Veja também {#see-also}

- [Slack e Discord](./slack-discord.md) -- notificações de chat mais simples, sem o Zapier
- [Webhooks (referência para desenvolvedores)](/docs/developer/api/webhooks)
