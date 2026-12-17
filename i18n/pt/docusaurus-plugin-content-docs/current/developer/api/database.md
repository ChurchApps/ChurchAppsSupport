---
title: "Banco de Dados"
description: "Saiba como a API da ChurchApps armazena dados em SQLite: um banco de dados de diretório compartilhado mais um arquivo por igreja, como os arquivos são atualizados e como os repositórios consultam esses arquivos."
---

# Banco de Dados

<div class="article-intro">

A API da ChurchApps armazena tudo em **SQLite**. Um banco de dados de diretório compartilhado guarda contas e a lista de igrejas, e cada igreja tem um arquivo de banco de dados próprio. O desenvolvimento local, as instalações auto-hospedadas, o site de demonstração e a produção funcionam dessa forma. Não há nenhum servidor de banco de dados para instalar.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Instale o **Node.js 24** -- veja [Pré-requisitos](../setup/prerequisites.md). O SQLite já vem incluído no Node, então não é preciso mais nada
- Configure a API -- veja [Configuração local da API](./local-setup.md)

</div>

:::info
Antes de dezembro de 2026, a API usava um banco de dados MySQL por módulo. O MySQL não é mais suportado, e as configurações `*_CONNECTION_STRING`, `tools/migrations/` e os comandos `yarn migrate` foram removidos.
:::

## Visão Geral da Arquitetura

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Dentro do arquivo de uma igreja, o nome de cada tabela começa com o seu módulo:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Principais Decisões de Design

- **Um arquivo por igreja** -- os dados de uma igreja ficam em um arquivo com o nome do ID da igreja. Todas as tabelas também têm uma coluna `churchId`, e o arquivo rejeita linhas que pertencem a outra igreja.
- **Um diretório compartilhado** -- `shared.sqlite` guarda o que precisa ser encontrado antes de uma igreja ser escolhida, ou o que não pertence a uma única igreja: usuários e seus vínculos com igrejas, igrejas, registros de login e OAuth, rotas públicas de domínio e subdomínio, catálogos da Bíblia e de músicas, e o [Content Commons](../architecture/commons.md).
- **Propriedade exclusiva por módulo** -- As tabelas de um módulo são lidas e escritas apenas pelo código do próprio módulo. Quando outro módulo precisa dos dados, ele chama o gateway do módulo proprietário em vez de consultar as tabelas diretamente -- veja [Comunicação entre módulos](./module-structure.md#cross-module-communication).
- **Padrão de repositório sem ORM** -- Todo acesso a dados passa por classes de repositório que constroem SQL tipado com o construtor de consultas Kysely.

### Como uma consulta chega ao seu arquivo {#how-a-query-reaches-its-file}

Os repositórios usam o nome simples da tabela (`people`, não `membership_people`). O `getDb()` do módulo retorna uma instância Kysely do `KyselyPool`, que envia a consulta para o diretório compartilhado ou para o arquivo da igreja atual, e adiciona o prefixo do módulo no caminho.

Os repositórios ainda escrevem SQL no estilo MySQL, que a API converte para SQLite antes de executar. Execute `yarn test:sqlite` e `yarn test` depois de alterar uma consulta, especialmente uma com SQL puro.

Em produção e na demonstração, a API roda no AWS Lambda e um servidor privado de workers é dono dos arquivos. Localmente e em um servidor auto-hospedado, um único processo Node faz tudo.

## Configurar dados locais {#set-up-local-data}

`yarn dev` cria um banco de dados vazio em `.storage/development` na primeira vez que é executado. Estes comandos o gerenciam. Pare o servidor de desenvolvimento antes:

| Comando | O que faz |
|---------|--------------|
| `yarn initdb` | Cria os arquivos locais ou os atualiza, sem iniciar o servidor |
| `yarn populateDemo` | Adiciona dados de exemplo a um diretório de desenvolvimento vazio |
| `yarn reset-demo` | Guarda os dados atuais e recomeça com dados de exemplo novos |

`yarn reset-demo` não apaga nada. Ele renomeia a pasta antiga para `.storage/development.previous-<timestamp>`.

:::warning
Mantenha a pasta inteira junta, inclusive suas chaves. Apenas um processo da API pode abri-la por vez.
:::

## Alterações de esquema {#schema-changes}

Não há nenhum comando de migração para executar. A própria API atualiza os arquivos:

- O diretório compartilhado é atualizado quando a API inicia.
- O arquivo de uma igreja é atualizado antes de a API atender essa igreja.

Cada atualização é executada em uma transação e registrada no arquivo, e a API salva antes uma cópia do arquivo da igreja. Se uma atualização falhar, os dados originais permanecem no lugar.

Onde uma alteração deve ser feita depende da tabela:

| Alteração | Arquivo no repositório Api |
|--------|------|
| Tabelas no arquivo de uma igreja | Adicione uma entrada em `schemaMigrations` em `deploy/church-store/lifecycle.cjs` |
| Tabelas no diretório compartilhado | Adicione uma etapa em `tools/shared-trial/schema.mjs` |
| Tipos TypeScript | O `src/modules/<module>/db/DatabaseTypes.ts` do módulo |

Nunca edite uma etapa, ou um layout de base, que já tenha sido lançada. Leia [Como enviar uma alteração de esquema de igreja](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) antes de escrever uma. Ele trata do formato das entradas, dos testes e de como renomear ou converter uma coluna com segurança.

## Padrão de Acesso a Dados

Os repositórios constroem consultas com o construtor de consultas Kysely sobre o esquema de banco de dados tipado do módulo, obtido por meio da função `getDb()` do módulo. Um método típico de repositório se parece com isto:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Os repositórios são obtidos via `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Sempre inclua `churchId` em suas consultas para manter o isolamento multi-inquilino. Nunca consulte entre inquilinos a menos que tenha uma razão específica e autorizada para fazê-lo.
:::

## Referências Entre Módulos

Não há chaves estrangeiras nem junções SQL entre limites de módulos, mesmo que os módulos de uma igreja compartilhem um arquivo. Um registro que se relaciona com dados de outro módulo armazena o ID desse registro -- por exemplo, uma doação no módulo de doações carrega o `personId` de uma pessoa no módulo de membresia -- e qualquer composição entre módulos acontece no código da aplicação.

Essa restrição é o que torna os limites entre módulos reais: o esquema de cada módulo pode mudar sem desemaranhar tabelas compartilhadas nem consultas entre módulos.

## Artigos Relacionados

- **[Estrutura do Módulo](./module-structure.md)** -- Como controladores e repositórios são organizados dentro de cada módulo
- **[Configuração Local da API](./local-setup.md)** -- Guia de configuração completo, passo a passo
- **[Auto-hospedagem com Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Fazer backup e restaurar os arquivos no seu próprio servidor
