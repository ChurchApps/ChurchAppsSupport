---
title: "Configuração local da API"
description: "Configure a API do ChurchApps localmente: clone o repositório, instale as dependências, inicie o servidor de desenvolvimento com recarga automática e armazenamento SQLite integrado, e carregue dados de exemplo."
---

# Configuração local da API

<div class="article-intro">

Este guia orienta você na configuração da API do ChurchApps para desenvolvimento local. Você vai clonar o repositório, instalar suas dependências e iniciar o servidor de desenvolvimento com recarga automática. A API cria o próprio banco de dados SQLite, então não há nenhum servidor de banco de dados para instalar.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale o **Node.js 24+** e o **Git** -- veja [Pré-requisitos](../setup/prerequisites.md)
- Revise a referência de [Variáveis de ambiente](../setup/environment-variables.md) para a configuração da API

</div>

## Passo a passo da configuração

### 1. Clone o repositório

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Instale as dependências

O projeto usa o Yarn (uma proteção bloqueia o `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Inicie o servidor de desenvolvimento {#3-start-the-dev-server}

```bash
yarn dev
```

A API inicia com recarga automática em [http://localhost:8084](http://localhost:8084). Na primeira execução, ela cria arquivos SQLite vazios e suas próprias chaves em `.storage/development`. Não são necessários arquivo `.env` nem credenciais da AWS.

### 4. Carregue dados de exemplo (opcional) {#4-load-sample-data-optional}

Pare o servidor de desenvolvimento e execute:

```bash
yarn reset-demo
yarn dev
```

Isso cria três igrejas de exemplo. Entre com `demo@b1.church` e a senha `password`. Seus dados locais anteriores são mantidos em uma pasta com carimbo de data e hora ao lado da nova.

:::warning
Essas contas são apenas para uso local. Nunca exponha o servidor de desenvolvimento à internet.
:::

### 5. Adicione configurações opcionais {#5-add-optional-settings}

`yarn dev` não lê um arquivo `.env`. Para testar um recurso que precisa de uma chave (por exemplo, `YOUTUBE_API_KEY`), exporte a variável no seu shell antes de iniciar o servidor. O `.env.sample` lista as configurações disponíveis. Configurações de banco de dados de uma configuração antiga, como `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL` ou qualquer coisa que comece com `MYSQL_`, impedem a API de iniciar, então remova-as do seu shell.

## Comandos principais

| Comando | Descrição |
|---------|-----------|
| `yarn dev` | Inicia o servidor de desenvolvimento com recarga automática (tsx watch) |
| `yarn initdb` | Cria ou atualiza os arquivos de banco de dados locais, sem iniciar o servidor |
| `yarn populateDemo` | Adiciona dados de exemplo a um diretório de desenvolvimento vazio |
| `yarn reset-demo` | Guarda os dados atuais e recomeça com dados de exemplo |
| `yarn build` | Limpa, compila o TypeScript e copia os recursos |
| `yarn test` | Executa os testes com o executor de testes nativo do Node (`node:test`) |
| `yarn test:sqlite` | Verifica as rotas da API em um servidor temporário com dados de exemplo |
| `yarn test:watch` | Executa os testes em modo de observação |
| `yarn test:coverage` | Executa os testes com cobertura |
| `yarn lint` | Executa o ESLint com correção automática (o ESLint é o único formatador) |

Pare o servidor de desenvolvimento antes de executar um comando que abre os mesmos dados. Apenas um processo pode usá-los por vez.

## Obtendo um token para ferramentas de linha de comando {#cli-token}

Para chamar a API hospedada a partir de um script ou terminal, o repositório Api tem um auxiliar independente que faz login pelo navegador e exibe um token de acesso. Ele precisa do Node 20 ou superior e não precisa de pacotes.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Informe os [escopos](./api-keys.md#scopes) de que sua ferramenta precisa, ou passe `--full-access` para tudo o que você pode fazer naquela igreja. Adicione `--no-browser` para exibir o link de login em vez de abri-lo. O token é um segredo, então não o grave em um log ou arquivo. Para algo que roda sem supervisão, use uma [chave de API](./api-keys.md) em vez disso.

## Implantação

O ambiente de homologação foi desativado. A API é implantada no ambiente de demonstração a cada push para a `main` e, em produção, pelo fluxo de trabalho manual **Deploy Prod**. Ambos atualizam primeiro os workers do banco de dados quando uma versão altera o esquema. Consulte [Implantação da API](../deployment/apis.md) para mais detalhes.

## Desenvolvimento de bibliotecas locais

Se você precisar desenvolver uma biblioteca compartilhada (`@churchapps/helpers` ou `@churchapps/apihelper`) junto com a API, compile-a no workspace [Packages](https://github.com/ChurchApps/Packages) e adicione um portal temporário do Yarn na API:

```bash
# No workspace Packages
yarn build

# No diretório da API
yarn link ../Packages/helpers
# ... teste ...
yarn unlink ../Packages/helpers && yarn install
```

Isso permite testar as alterações nas bibliotecas com a API sem publicá-las no npm. Consulte [Bibliotecas compartilhadas](../shared-libraries/index.md#local-development-against-a-consuming-app) para mais detalhes -- e nunca faça commit da resolução de portal que o link grava no `package.json`.

## Artigos relacionados

- **[Banco de dados](./database.md)** -- O diretório compartilhado, os arquivos das igrejas e as alterações de esquema
- **[Estrutura dos módulos](./module-structure.md)** -- Como controladores, repositórios e modelos são organizados
- **[Bibliotecas compartilhadas](../shared-libraries/index.md)** -- Como trabalhar com `@churchapps/helpers` e `@churchapps/apihelper`
