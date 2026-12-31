---
title: "Administração do servidor"
description: "Apenas para usuários Server.Admin: redefinir o login em duas etapas, personificar contas, moderar a Commons e aprovar e-mails da igreja no B1 Admin."
---

# Administração do servidor

<div class="article-intro">

Os recursos de administração do servidor no ChurchApps estão disponíveis somente para usuários com a permissão **Server.Admin**. Essas ferramentas são usadas para operações da plataforma, suporte e solução de problemas em todas as igrejas do sistema.

</div>

:::warning Acesso restrito
Os recursos descritos nesta página exigem a permissão **Server.Admin** e não estão disponíveis para os administradores comuns das igrejas. Eles são destinados apenas a operadores da plataforma e à equipe de suporte.
:::

## Acessando a administração do servidor

Usuários com a permissão Server.Admin podem acessar o painel de administração do servidor a partir do B1 Admin:

1. Entre em [admin.b1.church](https://admin.b1.church)
2. Abra o [menu Jump](../b1-admin/introduction.md#getting-around-with-the-jump-menu), expanda **Configurações** e clique em **Administração do servidor**. (Você também pode ir direto para `admin.b1.church/admin`.)
3. O painel de Administração do servidor lista suas seções do lado esquerdo, em três grupos: **Diretório** (Igrejas, Usuários, Assumir usuário), **Operações** (Hoje, Tarefas em segundo plano, Commons, Painel de indicadores) e **Sistema** (Consultas de tradução, Saúde do servidor, Migrações do banco de dados)

## Hoje {#today}

A seção **Hoje** mostra o que precisa de uma pessoa agora. Até agora, uma das suas seis caixas está em uso: **Tarefas agendadas**. As outras dizem **Ainda não monitorado**.

**Tarefas agendadas** mostra **Todas executadas no horário**, ou quantas tarefas precisam de atenção. As tarefas que pararam ou continuam falhando aparecem listadas abaixo das caixas, cada uma com onde é executada (**AWS** ou **GitHub**) e seu último sucesso. Se a própria verificação falhar, a caixa diz **Não foi possível verificar** ou **Não foi possível verificar o GitHub**, para que uma verificação com falha nunca pareça uma boa notícia. A página é atualizada a cada 5 minutos.

As tarefas do GitHub são verificadas somente no servidor de produção da ChurchApps, que também envia por e-mail ao suporte uma vez quando alguma delas deixa de ter sucesso. Os dados vêm de [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Redefinindo a verificação em duas etapas

Se um usuário tiver a [verificação em duas etapas](../b1-admin/profile/managing-profile.md#two-factor-sign-in) ativada e tiver perdido o celular e os códigos de backup, um administrador do servidor pode desativá-la:

1. Abra a seção **Usuários** do painel de Administração do servidor e procure o usuário.
2. Usuários com a verificação em duas etapas mostram um selo **Verificação em duas etapas ativada**. Clique em **Redefinir 2FA** ao lado dele.
3. Confirme o aviso. Faça isso somente depois de confirmar com quem você está falando.

Depois disso, o usuário pode entrar apenas com a senha e configurar a verificação em duas etapas novamente pelo perfil. As redefinições são gravadas no log de auditoria como `mfa_reset`. O endpoint é `POST /membership/users/mfa/reset/:userId` e exige Server.Admin.

## Assumindo a identidade de um usuário (impersonação)

O recurso de impersonação permite que administradores do servidor entrem como outro usuário para fins de suporte e solução de problemas. É útil ao investigar problemas relatados por usuários ou ao ajudar igrejas a configurar seus sistemas.

### Como assumir a identidade de um usuário

1. Abra a seção **Assumir usuário** do painel de Administração do servidor
2. Digite o nome ou o e-mail do usuário no campo de busca
3. Clique em **Pesquisar** ou pressione Enter
4. Nos resultados da busca, clique no usuário que você quer impersonar
5. Confirme a impersonação na janela que aparecer
6. Você será conectado como esse usuário e redirecionado para a conta dele

### Observações importantes

- A impersonação cria uma nova sessão com as permissões e o acesso às igrejas do usuário-alvo
- Sua sessão administrativa original termina quando você assume a identidade de outro usuário
- Todas as ações feitas durante a impersonação são registradas na trilha de auditoria
- Para voltar à sua conta de administrador, saia e entre novamente com as suas credenciais
- Use a impersonação somente quando necessário para suporte e sempre informe os usuários quando acessar as contas deles para suporte

### Endpoint da API

O recurso de impersonação é sustentado pelo endpoint `/users/:userId/impersonate` da API de Membership. Veja [Endpoints de Membership](/docs/developer/api/endpoints/membership#users) para os detalhes técnicos.

### Considerações de segurança

- A impersonação exige a permissão Server.Admin — essa permissão deve ser concedida com moderação e somente a operadores da plataforma de confiança
- Todos os eventos de impersonação são registrados com o ID do administrador e o ID do usuário-alvo
- As igrejas não são notificadas quando a impersonação ocorre, então estabeleça políticas claras sobre quando e como esse recurso deve ser usado
- Considere registrar os eventos de impersonação no seu sistema de chamados de suporte para garantir a responsabilização

## Moderação do Commons

O Commons é a fila de moderação compartilhada para conteúdo enviado por usuários em vários produtos — músicas do WorshipCommons, lições do Lessons.church, modelos do FreeShow e modelos do criador de sites do B1 passam todos pela mesma fila, em vez de ferramentas de revisão separadas por produto.

### Acessando o Commons

1. Escolha **Commons** na lista à esquerda do painel de Administração do servidor.
2. Você verá três subabas: **Fila**, **Denúncias** e **Recursos**.

Uma função limitada de **editor de músicas** também pode ver a aba Fila, mas fica impedida de aprovar envios que alterem os direitos ou o licenciamento de uma música.

### Fila

A Fila lista todos os envios pendentes de todos os produtos, filtráveis por produto e tipo de recurso. Cada linha mostra se o envio é um recurso novo, uma edição feita pelo autor original ou uma edição feita por terceiros, além do histórico de aprovações de quem enviou e há quanto tempo o envio está esperando (sinalizado quando passa de 72 horas).

Clique em **Revisar** para abrir uma gaveta com as diferenças campo a campo, as prévias dos arquivos e uma prévia somente leitura do item. Use os atalhos de teclado **a**/**r** para aprovar ou rejeitar, e **j**/**k** para ir ao envio seguinte ou anterior sem sair da gaveta. Para rejeitar, é preciso selecionar um motivo (por exemplo, qualidade, duplicata, licenciamento, ccli, ia ou fora do tema) e escrever uma observação.

### Denúncias

A aba Denúncias trata das denúncias de direitos autorais e de política/qualidade feitas contra recursos já publicados, divididas em filas separadas de Direitos autorais e de Política e outros, além de um histórico de Resolvidas. Assuma uma denúncia para começar a trabalhar nela e depois a resolva com um desfecho (mantida, arquivada ou duplicata) e uma ação (nenhuma, despublicar ou remover).

### Recursos

A aba Recursos é um navegador pesquisável de conteúdo publicado, com ações para **Destacar** um recurso (ele aparece em destaque na página inicial do produto), **Despublicar**/**Republicar** ou **Remover** (com um motivo de direitos autorais ou de política).

Para as músicas especificamente, é também aqui que uma música se torna **pronta para o domingo**, o selo que as igrejas veem nela na busca de músicas do B1 Admin: o revisor abre o recurso e marca cada tom publicado como **Ouvido** depois de ouvi-lo por completo e confirmar que a partitura, os acordes e os slides estão todos presentes. Uma música só fica pronta para o domingo quando todos os tons estiverem marcados.

:::info
A moderação do Commons é restrita à equipe — as igrejas individuais nunca veem essa fila. O único lugar em que o B1 Admin de uma igreja toca nos dados do Commons é a seção "WorshipCommons — gratuitas" da [busca de músicas](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), que mostra apenas músicas publicadas.
:::

### Escritores {#writers}

A aba Escritores conecta a conta ChurchApps de um compositor à sua página de escritor no WorshipCommons. Pesquise o escritor e clique em **Vincular conta** para escolher a conta, ou em **Desvincular** para remover a conexão. A conta vinculada pode editar a biografia, os links e os links de apoio da página do escritor. Use isto para coautores: quem ainda não tem registro de escritor pode ser vinculado pelo seu nome completo de crédito.

Veja a página [Arquitetura de conteúdo do Commons](/docs/developer/architecture/commons) para o modelo de dados subjacente e o ciclo de vida dos envios.

## Aprovação de e-mail de grupo

As igrejas não podem enviar e-mails escritos por elas (e-mail de grupo, acompanhamentos de formulários, e-mails de fluxos de trabalho e convites de contas) até que um administrador do servidor as aprove. Isso impede que igrejas cadastradas por robôs usem o endereço de envio compartilhado do ChurchApps para spam.

1. Escolha **Igrejas** na lista à esquerda do painel de Administração do servidor.
2. Cada igreja mostra um selo **E-mail de grupo**: **Aprovado** (verde) ou **Não aprovado** (contorno).
3. Clique no selo e confirme para aprovar a igreja ou para revogar uma aprovação.

A equipe da igreja pede a aprovação com o botão **Solicitar análise** na janela Enviar e-mail do B1 Admin. A solicitação é enviada por e-mail ao endereço de suporte e lista o nome da igreja, o ID, a data de cadastro, a localização e quem fez o pedido. Uma igreja pode enviar um pedido por semana. Veja [Limites de e-mail escrito pela igreja](/docs/developer/architecture/notifications#church-authored-email-limits) para a cota diária e a pausa automática em caso de devoluções e reclamações.

## Painel de indicadores {#scorecard}

A seção **Painel de indicadores** substituiu Tendências de Uso. Ela tem uma linha para cada um dos últimos 12 meses completos:

- **Login realizado** -- igrejas em que alguém fez login no B1 Admin, no B1, no Lessons.church ou no FreePlay, com uma contagem para cada produto. Os TVs do FreePlay também contam.
- **FreeShow** -- uma estimativa, porque o FreeShow não tem login: computadores que o abriram naquele mês, segundo o Google Analytics, divididos por 3.
- **Igrejas ativas** -- igrejas com login realizado mais a estimativa do FreeShow.
- **Países** -- onde estão as igrejas com login realizado.
- **Novas que continuaram** -- das igrejas que se cadastraram naquele mês, quantas fizeram login em 5 ou mais dias nos primeiros 90. Fica vazio até que todas tenham completado seus 90 dias.
- **Custo por igreja** e **Equivalente por igreja** -- quanto custa atender cada igreja ativa, ao lado do que uma igreja média pagaria por ferramentas semelhantes.

Passe o cursor sobre um número sublinhado para ver como ele foi calculado. **O que os números significam**, abaixo da tabela, explica cada coluna. As colunas que dependem do FreeShow ficam vazias até que o Google Analytics esteja conectado no servidor.

## Relatório de novas igrejas {#new-churches-report}

Para ver quantas igrejas novas continuam usando o B1, abra `/admin/report/newChurches` no B1 Admin. Não há item de menu para ele. Escolha uma **Data inicial** e um **Aplicativo**, e o relatório mostra, para cada mês:

- quantas igrejas se cadastraram
- quantas voltaram em outro dia
- quantas fizeram login em 5 ou mais dias
- quantas fizeram login em um mês posterior

O mês mais recente sempre parece baixo, porque essas igrejas tiveram pouco tempo para voltar.

## Migrações do banco de dados {#database-migrations}

A aba **Migrações do banco de dados** não tem mais nada para gerenciar. A Api armazena seus dados em arquivos SQLite e os atualiza sozinha (veja [Alterações de esquema](/docs/developer/api/database#schema-changes)). A aba mostra apenas a nota: "Os bancos de dados SQLite são atualizados automaticamente quando o servidor os abre. Nenhuma migração manual é necessária."

`GET /membership/serverHealth/migrations` ainda responde, com `storage: "sqlite"` e uma lista `modules` vazia. As rotas que executavam, detectavam ou registravam migrações foram removidas.

## Delegar acesso de administrador do servidor a aplicativos conectados {#oauth-delegation}

Aplicativos conectados por OAuth (como o [conector do Claude](/docs/b1-admin/integrations/claude)) nunca recebem sua permissão **Server.Admin** por padrão. Quando um administrador do servidor conecta um aplicativo cadastrado por conta própria, a página de consentimento do B1 Admin adiciona a caixa de seleção **Conceder acesso total de administrador do servidor**. Marcá-la concede ao aplicativo todas as suas permissões na igreja, mais os direitos de administrador em todo o servidor, incluindo alterações que afetam outras igrejas. Seus tokens de acesso duram no máximo 15 minutos, e a renovação falha assim que você perde **Server.Admin**. Ative essa opção somente para um aplicativo em que você confia. Veja [Delegação de administração do servidor](/docs/developer/api/connected-apps#server-admin-delegation) para as regras completas.

## Páginas relacionadas

- [Autenticação e permissões](/docs/developer/api/endpoints/authentication) — Modelo de permissões e autenticação JWT
- [Endpoints de Membership](/docs/developer/api/endpoints/membership) — API de gerenciamento de usuários e igrejas
- [Log de auditoria](/docs/b1-admin/reports/audit-log) — Veja os registros de atividade de uma igreja
- [Arquitetura de conteúdo do Commons](/docs/developer/architecture/commons) — Modelo de recursos compartilhados e ciclo de vida da moderação
