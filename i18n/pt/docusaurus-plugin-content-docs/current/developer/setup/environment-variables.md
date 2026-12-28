---
title: "Variáveis de Ambiente"
description: "Configure arquivos .env para os projetos ChurchApps, escolha a API de demonstração compartilhada ou uma API local e preencha as variáveis para B1 Admin, B1.church, B1 Checkin e outros."
---

# Variáveis de Ambiente

<div class="article-intro">

Todos os projetos ChurchApps usam um arquivo `.env` para a configuração local. Cada projeto inclui um arquivo de exemplo que você copia e personaliza. Esta página aborda as variáveis de ambiente para APIs, aplicativos web e aplicativos móveis, incluindo como escolher entre os destinos de API de demonstração e local.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Instale os [pré-requisitos](./prerequisites.md) do seu projeto
- Clone o repositório do projeto em que você quer trabalhar
- Revise a [Visão Geral do Projeto](./project-overview.md) para entender quais módulos de API o seu projeto precisa

</div>

## Padrão Geral

1. Procure por `dotenv.sample.txt` ou `.env.sample` na raiz do projeto.
2. Copie-o para `.env`.
3. Edite os valores conforme necessário.

```bash
# Exemplo para um projeto com .env.sample
cp .env.sample .env

# Exemplo para um projeto com dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**Nunca envie arquivos `.env` para o controle de versão.** Eles contêm segredos como credenciais de banco de dados, chaves de API e segredos JWT. Todos os projetos ChurchApps incluem `.env` no `.gitignore`, mas sempre verifique novamente antes de fazer commit.
:::

## Escolhendo um Destino de API

A decisão mais importante é para onde o seu frontend aponta as chamadas de API. Há duas opções:

### Opção 1: APIs de Demonstração (Recomendada para Desenvolvimento de Frontend)

Use o ambiente de demonstração compartilhado. Não é necessário configurar API ou banco de dados local. Ele executa o código mais recente da branch `main`, e seus dados de exemplo são recarregados todas as noites.

```bash
# Padrão de URL base
https://api.demo.churchapps.org/{module}

# Exemplos de URLs de módulos
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
O ambiente de staging (`api.staging.churchapps.org`, `api.staging.lessons.church` e hosts relacionados) foi desativado. Alguns arquivos `.env` de exemplo ainda podem conter URLs de staging; substitua-as pelos valores de demonstração ou locais mostrados nesta página. Não existe uma API Lessons compartilhada de não produção -- execute o [LessonsApi](https://github.com/ChurchApps/LessonsApi) localmente (ele escuta na porta `8090`) quando precisar dela.
:::

### Opção 2: API Local

Execute o projeto Api na sua máquina. Ele cria o próprio banco de dados SQLite, então não há mais nada para instalar. Veja o guia de [configuração local da API](../api/local-setup.md).

```bash
# Padrão de URL base
http://localhost:8084/{module}

# Exemplos de URLs de módulos
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## Variáveis de Ambiente da API

O projeto principal **Api** funciona localmente sem configuração. O `.env.sample` lista as configurações opcionais. O `yarn dev` não lê um arquivo `.env`, então exporte as que você precisar no seu shell antes de iniciá-lo. Estas são as variáveis principais:

### Configurações Compartilhadas

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `SERVER_PORT` | Porta HTTP do servidor de desenvolvimento local | `8084` |
| `CORS_ORIGIN` | Origens CORS permitidas (`*` para desenvolvimento local) | `*` |

A API gera seu segredo JWT e sua chave de criptografia na primeira vez que inicia e os mantém junto com os dados. Os arquivos enviados são armazenados em disco.

### Armazenamento de banco de dados {#database-storage}

O banco de dados não precisa de configurações para o desenvolvimento local. Os arquivos ficam em `.storage/development` dentro da pasta da Api (veja [Banco de dados](../api/database.md)).

Em um servidor que você mesmo hospeda, estas configurações escolhem para onde os dados vão:

| Variável | Descrição | Exemplo |
|----------|-------------|---------|
| `API_SQLITE_HOME` | Pasta dos arquivos do banco de dados | `/data` |
| `API_KEYS_DIR` | Pasta das chaves geradas | `/keys` |

Não defina estas duas para o `yarn dev`, que se recusa a iniciar com elas.

:::warning
O MySQL não é mais suportado. A API não inicia enquanto `DATABASE_URL`, uma variável `*_CONNECTION_STRING` ou uma variável que começa com `MYSQL_` estiver definida.
:::

### Configurações do WebSocket

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `SOCKET_URL` | URL do WebSocket para os clientes se conectarem | `ws://localhost:8084` |

As conexões WebSocket compartilham a porta HTTP. Os aplicativos web ainda procuram um WebSocket local na porta `8087`, então, ao executar um contra uma API local, aponte-o para `8084`; caso contrário, o chat e outros recursos ao vivo não se conectam:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Variáveis de Ambiente dos Aplicativos Web

### B1Admin (React + Vite)

Arquivo de exemplo: `.env.sample`

| Variável | Descrição | Exemplo (Demonstração) |
|----------|-----------|------------------------|
| `REACT_APP_STAGE` | Nome do ambiente | `demo` |
| `PORT` | Porta do servidor de desenvolvimento | `3101` |
| `REACT_APP_API_BASE` | URL base única para todas as APIs ChurchApps (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` são adicionados automaticamente) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | URL de entrega de conteúdo | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | ID do Google Analytics (opcional) | `UA-123456789-1` |

Para o desenvolvimento com API local, aponte a URL base para a sua stack local:

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

Arquivo de exemplo: `.env.sample`

| Variável | Descrição | Exemplo (Demonstração) |
|----------|-----------|------------------------|
| `NEXT_PUBLIC_API_BASE` | URL base única para todas as APIs ChurchApps (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` são adicionados automaticamente) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL de entrega de conteúdo | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | ID do Google Analytics (opcional) | `UA-123456789-1` |

:::info
O Next.js exige o prefixo `NEXT_PUBLIC_` para qualquer variável de ambiente que precise estar disponível no navegador. Variáveis usadas somente no servidor não precisam desse prefixo.
:::

### LessonsApp (Next.js)

Arquivo de exemplo: `dotenv.sample.txt`

| Variável | Descrição | Exemplo (LessonsApi local) |
|----------|-----------|----------------------------|
| `STAGE` | Estágio do ambiente (deixe sem definir ou use `dev` para desenvolvimento local) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | URL da API Lessons | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL de entrega de conteúdo | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | Base da API ChurchApps usada para login (considerada somente quando `STAGE` não está definido ou é `dev`) | `https://api.demo.churchapps.org` |

---

## Variáveis de Ambiente dos Aplicativos Móveis

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

Arquivo de exemplo: `dotenv.sample.txt`

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `EXPO_PUBLIC_STAGE` | Define o conjunto de APIs ao qual o aplicativo se conecta: `dev` (API local em `http://127.0.0.1:8084`), `staging`, `selfhost`, ou vazio para produção | `dev` |
| `EXPO_PUBLIC_API_ROOT` | Somente `selfhost`: endereço base da sua API | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | Somente `selfhost`: endereço base dos arquivos enviados | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | Somente `selfhost`: endereço do site B1App da igreja | `https://church.example.org` |

O B1Checkin usa apenas os módulos de API Membership e Attendance, além da URL de entrega de conteúdo; os endereços de cada estágio são definidos em `src/helpers/EnvironmentHelper.ts`. Um endereço de servidor informado no tablet (`src/helpers/ServerHelper.ts`) substitui o estágio.

:::info
O Expo incorpora ao pacote do aplicativo apenas as variáveis com prefixo `EXPO_PUBLIC_`. Reinicie o servidor de desenvolvimento com `yarn start --clear` após alterar o `.env`.
:::

---

## Referência Rápida: Locais dos Arquivos de Exemplo

| Projeto | Arquivo de Exemplo |
|---------|--------------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
