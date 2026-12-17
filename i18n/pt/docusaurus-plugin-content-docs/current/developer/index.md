---
title: "Documentação para desenvolvedores"
description: "Encontre o seu caminho na documentação do ChurchApps para desenvolvedores: configuração local, guias de API e aplicativos web, bibliotecas compartilhadas, builds para celular e implantação dos projetos de código aberto."
---

# Documentação para desenvolvedores

<div class="article-intro">

O ChurchApps é uma coleção de cerca de 20 projetos de código aberto que, juntos, formam uma plataforma completa de gestão de igrejas. Os projetos abrangem APIs de backend, aplicativos web, aplicativos móveis, um aplicativo de desktop e bibliotecas compartilhadas -- todos escritos em TypeScript. Esta seção reúne tudo o que você precisa para configurar um ambiente de desenvolvimento local e começar a contribuir.

</div>

## Visão geral da arquitetura

Os projetos são **repositórios independentes** (não um monorepo). O código compartilhado é publicado no npm sob o escopo `@churchapps/*` e consumido como dependências comuns. Isso significa que você pode trabalhar em um único projeto sem clonar todo o ecossistema.

Características principais:

- **Linguagem:** TypeScript em todos os projetos
- **Backend:** APIs Node.js / Express implantadas no AWS Lambda por meio do CloudFormation
- **Web:** React 19 (Vite e Next.js), Material-UI 7
- **Mobile:** React Native com Expo
- **Banco de dados:** SQLite, um arquivo por igreja mais um diretório compartilhado

## O que esta seção aborda

- **[Configuração](./setup/index.md)** -- Ambiente de desenvolvimento local, pré-requisitos e configuração
  - [Pré-requisitos](./setup/prerequisites.md) -- Ferramentas e softwares necessários
  - [Visão geral dos projetos](./setup/project-overview.md) -- Todos os projetos de relance
  - [Variáveis de ambiente](./setup/environment-variables.md) -- Como configurar os arquivos `.env`
- **[API](./api/index.md)** -- Configuração local da API principal, armazenamento de banco de dados e estrutura dos módulos
- **[Aplicativos web](./web-apps/index.md)** -- Como executar o B1Admin, o B1App e o LessonsApp localmente
- **[Aplicativos móveis](./mobile/index.md)** -- Como criar o B1Checkin e outros aplicativos Expo
- **[Bibliotecas compartilhadas](./shared-libraries/index.md)** -- Como trabalhar com Helpers, ApiHelper e AppHelper
- **[Implantação](./deployment/index.md)** -- Como implantar APIs, aplicativos web e aplicativos móveis
- **[Provedor de conteúdo para o FreePlay](./freeplay-content-provider.md)** -- Como integrar a sua biblioteca de lições ao FreePlay

## Comunidade e recursos

| Recurso | Link |
|---------|------|
| Organização no GitHub | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Rastreador de problemas | [Issues do ChurchAppsSupport](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Comunidade no Slack | [Entrar no Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
A forma mais rápida de começar a contribuir é escolher um aplicativo web (como o B1Admin), apontá-lo para as **APIs de demonstração** compartilhadas e começar a fazer alterações no frontend. Não é necessário configurar banco de dados nem API.
:::
