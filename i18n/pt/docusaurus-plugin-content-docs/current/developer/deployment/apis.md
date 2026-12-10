---
title: "Implantação da API"
description: "Implante a API da ChurchApps no AWS Lambda com CloudFormation, abrangendo os fluxos de implantação de demo e produção, prévias por change set, reversões, migrações de banco de dados e configuração via SSM."
---

# Implantação da API

<div class="article-intro">

As APIs da ChurchApps são implantadas como funções AWS Lambda por um template do CloudFormation e um script de implantação no repositório Api (`deploy/template.json` e `deploy/deploy.mjs`). Esta página aborda os fluxos de implantação, as prévias e reversões, as alterações de infraestrutura e a configuração dos ambientes de demo e produção.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Configure a API localmente -- veja [Configuração local da API](../api/local-setup.md)
- Tenha permissão para executar os fluxos **Deploy Demo**, **Deploy Prod** e **Rollback Prod** no repositório Api. As credenciais de implantação ficam nos segredos do GitHub Actions do repositório

</div>

## Como uma implantação é executada

A Api é implantada somente pelo GitHub Actions: **Deploy Demo** é executado a cada push na `main`, e **Deploy Prod** é iniciado manualmente (workflow dispatch). Não há ambiente de staging, e não há mais um script `deploy-demo` ou `deploy-prod` para executar na sua máquina.

Cada fluxo:

1. Compila o código (`yarn build`) e a camada Lambda de dependências de execução (`yarn build-layer`).
2. Executa `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Isso atualiza a stack do CloudFormation `api-<Stage>` a partir de `deploy/template.json` por meio de um change set. O Serverless Framework e o `serverless.yml` não são mais usados.
3. Invoca a função `migrate` (veja abaixo) e depois verifica se cada função está executando a nova build.

O change set é exibido e verificado antes de ser executado. Qualquer coisa que não seja atualização de código e configuração do Lambda (e a rotação habitual de versão do Lambda, de versão da camada e de implantação do API Gateway) interrompe o job antes que algo mude. Após a atualização, o script compara a configuração ativa de cada função com o template.

- **Prévia** - Execute o fluxo manualmente com `plan` marcado, a partir de qualquer branch. Ele cria, exibe e exclui o change set e mostra como as funções ativas diferem da build. Nada muda.
- **Reverter** - Cada implantação registra `recorded release <id>`, e as últimas 10 versões por ambiente são mantidas. Para produção, execute **Rollback Prod** (`releases_back`, padrão 1, ou um `release_id` exato; marque `plan` para visualizar antes). Para o demo, execute **Deploy Demo** com `rollback_release` preenchido. Uma reversão reimplanta o template, o código e a camada daquela versão.
- **Empacotar sem AWS** - `yarn deploy-package` compila e grava os zips, o template e `.deploy/resolved-template.json` (com todos os valores de cada ambiente preenchidos, e os valores do SSM mostrados como `<ssm:/path>`) sem acessar a AWS.

## Alterando a infraestrutura

Para adicionar uma função, um temporizador, uma rota REST ou uma configuração SSM, edite `deploy/template.json` diretamente, copiando um bloco existente. O `README.md` da Api lista os recursos que cada tipo de alteração exige.

Como o controle por change set bloqueia qualquer coisa nova, teste a alteração executando o fluxo do ambiente com `plan` marcado a partir do seu branch. O plano lista os novos recursos. Depois de fazer o merge, implante com `allow_changes` definido exatamente com essas entradas, separadas por vírgula, no formato `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (por exemplo `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Somente as alterações listadas passam, e uma entrada que não corresponda a nada faz a execução falhar. O Demo é implantado no merge, então a primeira implantação demo de uma alteração desse tipo para no controle sem alterar nada: execute **Deploy Demo** manualmente a partir de `main` com `allow_changes`, depois **Deploy Prod** da mesma forma.

## Migrações de banco de dados

**Deploy Prod** aplica as migrações de banco de dados pendentes como parte da implantação. Os bancos de produção só aceitam conexões de dentro da VPC, então logo após a atualização da stack o fluxo invoca a Lambda `migrate` (`api-Prod-migrate`), que executa as migrações pendentes de cada módulo e retorna `{ ok, environment, modules }`. Se algum módulo falhar ou for recusado (por exemplo, um banco sem histórico de migrações), o job falha para que o esquema nunca fique para trás do código. **Rollback Prod** reverte somente o código da Lambda; as migrações permanecem aplicadas, então mantenha-as aditivas. Veja [Administração do servidor -- Migrações de banco de dados](../server-admin.md#database-migrations) para verificar o status ou executar migrações manualmente.

## O que é criado

Cada implantação da API cria ou atualiza as seguintes funções AWS Lambda:

| Função | Finalidade |
|----------|---------|
| `web` | Manipulador de requisições HTTP via API Gateway |
| `mcpAuthorizer` | Pré-verificação de token para requisições `/mcp` |
| `socket` | Manipulador de conexões WebSocket |
| `timer15Min` | Notificações individuais por e-mail, a cada 30 minutos (o nome é histórico) |
| `timerMidnight` | E-mails de resumo diário |
| `timerScheduledTasks` | Tarefas agendadas diárias |
| `timerWebhooks` | Entregas de webhooks e envios agendados, a cada minuto |
| `migrate` | Aplica as migrações de banco de dados pendentes; invocada pelos fluxos de implantação |
| `sesFeedback` | Notificações de bounce e reclamação do SES a partir do SNS |

## Configuração do ambiente

Em ambientes implantados, a configuração vem do **AWS SSM Parameter Store** em vez de arquivos `.env`. O script de implantação lê os valores do SSM listados em `Metadata.SsmParameters` em `deploy/template.json` (caminhos como `/demo/...` e `/prod/...`) e os passa às funções como variáveis de ambiente por meio de parâmetros de stack NoEcho, para que nunca sejam exibidos. Como os valores são lidos no momento da implantação, faça uma nova implantação (ou uma reversão, que os lê novamente) depois de alterar algum deles.

:::warning
Nunca faça commit de credenciais de produção no repositório. Toda configuração sensível deve ser armazenada no AWS SSM Parameter Store e acessada em tempo de execução.
:::

:::tip
Cada merge na `main` implanta primeiro no ambiente de demo. Verifique sua alteração ali (por exemplo em [demo.b1.church](https://demo.b1.church)) antes de executar Deploy Prod.
:::

## Artigos relacionados

- **[Configuração local da API](../api/local-setup.md)** -- Configurando a API para desenvolvimento
- **[Estrutura de módulos](../api/module-structure.md)** -- Entendendo a arquitetura de funções Lambda
- **[Implantação de aplicações web](./web-apps.md)** -- Implantando as aplicações de front-end
