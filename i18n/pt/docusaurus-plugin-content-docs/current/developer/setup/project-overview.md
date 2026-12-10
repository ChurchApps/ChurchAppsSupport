---
title: "Visão geral do projeto"
description: "Mapeie todos os repositórios da ChurchApps por categoria, com frameworks, portas de desenvolvimento, bancos de dados e como os pacotes @churchapps compartilhados conectam todos, na documentação de configuração para desenvolvedores."
---

# Visão geral do projeto

<div class="article-intro">

A ChurchApps consiste em aproximadamente 20 repositórios independentes, cada um publicado sob a organização [ChurchApps no GitHub](https://github.com/ChurchApps). Esta página apresenta um inventário completo de todos os projetos organizados por categoria, junto com seus frameworks, portas e relações.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale os [pré-requisitos](./prerequisites.md) da categoria de projeto em que você quer trabalhar

</div>

## APIs de back-end

Todas as APIs são construídas com Node.js, Express e TypeScript, e são implantadas no AWS Lambda com um template do CloudFormation e um script de implantação.

| Projeto | Finalidade | Porta de desenvolvimento | Banco de dados |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | Monolito modular principal que abrange membresia, presença, conteúdo, contribuições, mensagens e atividades | 8084 | Banco MySQL separado por módulo (6 no total) |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Back-end do Lessons.church | -- | Banco MySQL único `lessons` |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | Ferramenta de consulta com IA baseada na OpenAI | -- | -- |

:::info
O projeto principal **Api** é um monolito modular. Cada módulo (membresia, presença, conteúdo, contribuições, mensagens, atividades) tem seu próprio banco de dados e é acessível em um subcaminho como `/membership` ou `/giving`. Em produção, eles são expostos como funções Lambda separadas atrás do API Gateway.
:::

## Aplicações web

| Projeto | Framework | Porta de desenvolvimento | Finalidade |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | Painel de administração da igreja |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | Aplicativo público para membros da igreja |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Front-end do Lessons.church |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | Utilitário de importação/exportação de dados |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Estático | -- | Sites de brochura estáticos para igrejas |

## Aplicativos móveis

Todos os aplicativos móveis usam React Native com Expo.

| Projeto | Finalidade | Versões principais |
|---------|--------------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | Aplicativo de quiosque de check-in | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Exibição de lições para Android TV | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | Reprodução de conteúdo (incluindo sistemas operacionais de TV) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | Controle remoto móvel para o FreeShow | Expo |

## Desktop

| Projeto | Stack | Finalidade |
|---------|-------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | Software de apresentação e culto |

## Bibliotecas compartilhadas

O código compartilhado é publicado no npm sob o escopo `@churchapps` e consumido como dependências npm comuns pelos projetos acima. Todos os pacotes compartilhados vivem em um único repositório -- [Packages](https://github.com/ChurchApps/Packages) -- gerenciado como um workspace do Yarn e lançado com changesets.

| Pacote | Finalidade | Usado por |
|---------|---------|---------|
| `@churchapps/helpers` | Utilitários base e interfaces TypeScript compartilhadas (DateHelper, ApiHelper, CurrencyHelper etc.) | Todos os projetos |
| `@churchapps/apihelper` | Utilitários de servidor Express (autenticação, controladores base, acesso ao banco de dados, integrações AWS) | Todas as APIs |
| `@churchapps/apphelper` | Biblioteca de componentes React com módulos em subcaminhos para login, doações, formulários, markdown e criação de sites | Todas as aplicações web |
| `@churchapps/content-providers` | Abstração de provedores de conteúdo de terceiros (Lessons.church, Planning Center, Dropbox e outros) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | Kit de integração do B1.church: webhooks, cliente REST, OAuth | Desenvolvedores externos de integrações |
| `@churchapps/texting` | Abstração de provedores de SMS | Api |

Veja [Bibliotecas compartilhadas](../shared-libraries/index.md) para a configuração do workspace e o fluxo de lançamento.

## Relações entre projetos

```
Aplicações web             Bibliotecas compartilhadas  APIs de back-end
--------------             --------------------------  -----------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      LessonsApi
FreeShow     ──────┘                                   AskApi
                           @churchapps/apihelper ◄────┘
```

Todas as aplicações de front-end dependem de `@churchapps/helpers`. As aplicações web dependem adicionalmente dos pacotes de `@churchapps/apphelper`. Todas as APIs de back-end dependem de `@churchapps/helpers` e de `@churchapps/apihelper`.

## Próximos passos

- **[Variáveis de ambiente](./environment-variables.md)** -- Configure seus arquivos `.env` para se conectar às APIs
- **[Configuração local da API](../api/local-setup.md)** -- Configure a API de back-end localmente
