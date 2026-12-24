---
title: "Tarefas"
description: "Crie, atribua e conclua tarefas no B1 Admin, encontre-as em Servindo > Meu trabalho e configure lembretes de data de vencimento para que os itens de acompanhamento nunca sejam esquecidos."
---

# Tarefas

<div class="article-intro">

As tarefas permitem atribuir itens de ação a pessoas ou grupos da sua igreja. Seja uma pendência única ou uma responsabilidade recorrente, as tarefas ajudam a acompanhar o que precisa ser feito e quem é responsável, para que nada passe despercebido.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Certifique-se de que as pessoas ou os [grupos](../groups/creating-groups.md) aos quais deseja atribuir tarefas existem no B1 Admin
- No [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu), escolha **Servindo > Meu trabalho** para ver as tarefas

</div>

## Visualizando tarefas {#viewing-tasks}

No menu de atalhos, escolha **Servir > Meu Trabalho** (ou pesquise por "Meu Trabalho"). A lista de **Tarefas** mostra o título e o número de cada tarefa (por exemplo, "#42"), a quem ela está associada, para quem foi atribuída, quando e por quem foi aberta, quando vence e seu status. Uma tarefa com data de vencimento passada é marcada como **Atrasada**. Seus cards de [fluxo de trabalho](./workflows.md) aparecem ao lado, em **Meus cards**. Um link **Fluxos de trabalho** no topo da página abre a lista de fluxos de trabalho. Os responsáveis também podem ver e trabalhar nos seus cards e tarefas abertas pela tela **Eu** no aplicativo B1.

Qualquer membro da equipe conectado pode abrir **Meu trabalho** e ver as tarefas atribuídas a ele, aos seus grupos ou que ele solicitou. Ver os painéis de fluxo de trabalho de outras pessoas, editar cards que não estão atribuídos a você e gerenciar fluxos de trabalho são permissões separadas de **Tarefas** (veja [Fluxos de trabalho](./workflows.md#who-can-do-what)).

Use as abas acima da lista para alternar entre as tarefas **Atribuídas a mim**, **Atribuídas aos meus grupos** e **Solicitadas por mim**. Quem pode ver fluxos de trabalho também tem uma aba **Todas abertas**, com todas as tarefas abertas da igreja. Cada aba mostra quantas tarefas contém. As tarefas e os **Meus cards** são listados do mais recente para o mais antigo, de modo que o que acabou de chegar fica no topo; clique no cabeçalho **Vencimento** para ordenar as tarefas pela data de vencimento, da mais próxima para a mais distante. A lista mostra há quanto tempo cada tarefa foi aberta, em forma abreviada, como "há 3d"; passe o mouse sobre ela para ver a data e a hora exatas.

:::tip
Por padrão, somente as tarefas abertas são exibidas. Escolha **Concluídas** acima da lista para ver as tarefas finalizadas.
:::

## Criando uma tarefa {#creating-a-task}

1. Na página **Meu trabalho**, clique em **Adicionar tarefa**. Abre-se um formulário **Nova tarefa**.
2. Opcionalmente, clique na caixa **Associar a** e escolha a pessoa ou o grupo ao qual a tarefa se refere. Deixe em branco para uma pendência simples que não se refira a ninguém, como um lembrete para você mesmo.
3. Clique na caixa **Atribuir a**. Na janela **Selecione pessoas ou um grupo**, digite um nome na aba **Pessoa** ou mude para a aba **Grupo** e digite o nome de um grupo, depois selecione o resultado. Os resultados aparecem conforme você digita; na aba **Pessoa** você também pode clicar no botão de pesquisa. A caixa **Associar a** usa a mesma janela.
4. Digite um **Título** para a tarefa.
5. Opcionalmente, escolha uma **Data de vencimento**.
6. Adicione **Observações** com quaisquer detalhes ou instruções para o responsável.
7. Clique em **Salvar**.

A tarefa passará a aparecer na lista de tarefas e ficará visível para o responsável no painel dele e no aplicativo móvel.

:::tip
Tanto **Associar a** quanto **Atribuir a** aceitam várias pessoas. Continue escolhendo pessoas na janela e depois clique em **Concluído**; elas aparecem como etiquetas abaixo da caixa. Na aba **Grupo**, marque **Criar uma tarefa separada para cada membro** para incluir todas as pessoas de um grupo. **Salvar** cria uma tarefa para cada pessoa, e quando as duas caixas têm várias pessoas, cada responsável recebe uma tarefa para cada pessoa associada (dois responsáveis e três pessoas resultam em seis tarefas). Editar uma tarefa que você já criou continua alterando uma pessoa por vez.
:::

## Gerenciando uma tarefa {#managing-a-task}

Clique em qualquer tarefa para abrir a página de detalhes. No topo da página aparecem o título da tarefa, quando ela foi criada e por quem (por exemplo, "Criada em 12 nov 2026 18:25 por Jane Smith") e, no caso de uma tarefa concluída, a data e a hora em que foi concluída. Os nomes em **Associada** e **Atribuída** são links: um grupo abre [a página do grupo](../groups/group-page.md), e uma pessoa abre o registro dela se você puder ver pessoas. Os mesmos links aparecem nas colunas **Associada** e **Atribuída** da lista de tarefas. Quando a tarefa é sobre uma pessoa, o celular e o e-mail dela aparecem ao lado de **Associada** como links que você pode clicar para ligar ou enviar e-mail. Somente quem pode ver a tarefa os vê. Se você pode editar membros de grupos, clicar no endereço de e-mail abre a janela **E-mail** para enviar pelo B1 (veja [Enviando e-mail a uma pessoa](../people/adding-people.md#emailing-a-person)); caso contrário, abre o seu próprio aplicativo de e-mail.

A partir daqui você pode:

- **Concluir ou reabrir a tarefa** -- Clique em **Concluir tarefa** quando o trabalho estiver feito, ou em **Reabrir tarefa** para abri-la novamente.
- **Reatribuir a tarefa** -- Clique em **Atribuir** para escolher outra pessoa ou grupo. O novo responsável recebe a mesma notificação de "Nova atribuição" que uma nova tarefa envia (no caso de um grupo, todos os membros do grupo são notificados). Nada é enviado se você escolher novamente o responsável atual.
- **Alterar a quem ela se refere** -- Clique em **Associar** para escolher outra pessoa ou grupo, ou escolha **Nenhuma pessoa ou grupo** para removê-la.
- **Alterar a data de vencimento** -- Escolha uma data no campo **Vencimento**; ela é salva quando você clica em outro lugar. (Tarefas criadas para uma [confirmação de escala de serviço](./workflows.md#serving-assignment-confirmations) mostram a data de vencimento, mas não podem ser alteradas aqui.)
- **Adicionar observações** -- Publique atualizações ou detalhes para o responsável nas observações da tarefa. Cada nova observação notifica o responsável (ou todos no grupo atribuído) e quem já tiver escrito uma observação na tarefa, mas não a pessoa que a escreveu.
- **Configurar lembretes** -- Veja [Lembretes de tarefas](#task-reminders) abaixo.
- **Renomear a tarefa** -- Clique no lápis (**Editar título**) ao lado do título, digite o novo título e clique em **Salvar** (ou pressione **Enter**). Clique em **Cancelar** (ou pressione **Esc**) para manter o título antigo.
- **Excluir a tarefa** -- Clique em **Excluir tarefa** e confirme "Excluir esta tarefa? Isso não pode ser desfeito." Você volta para **Meu trabalho**. Para manter um registro, conclua a tarefa.

Renomear e excluir estão disponíveis para pessoas com permissão para editar todos os cards e tarefas (a seção **Tarefas** das permissões de uma função; veja [Funções e permissões](../settings/roles-permissions.md)). [Solicitações de exclusão de conta](../profile/account-deletion.md) não podem ser excluídas dessa forma.

### Histórico da tarefa {#task-history}

Quando uma tarefa é reatribuída, uma lista **Histórico** abaixo dos detalhes da tarefa registra cada alteração com a data e a hora, por exemplo "Reatribuída de Jane Smith para Líderes de jovens." Isso permite ver quem já teve a tarefa antes, mesmo depois de ela mudar de mãos várias vezes.

## Lembretes de tarefas {#task-reminders}

Uma tarefa com data de vencimento pode lembrar o responsável antes do prazo.

1. Na página da tarefa, clique em **Editar** ao lado de **Lembretes**.
2. Ative **Enviar lembretes para esta tarefa**.
3. Em **Quando os lembretes devem ser enviados?**, escolha até três antecedências: **7 dias antes**, **3 dias antes**, **1 dia antes** ou **No dia**.
4. Defina a **Hora do dia** e, opcionalmente, uma **Mensagem**.
5. Em **Enviar por**, escolha **Notificação push**, **E-mail** e, se a sua igreja tiver um [provedor de SMS](../settings/church-settings.md#texting) conectado, **SMS**.
6. Clique em **Salvar lembretes**.

Se a tarefa não tiver data de vencimento, o B1 avisa que nenhum lembrete será enviado até que uma data seja definida no campo **Vencimento**. Os lembretes por SMS só chegam a quem ativou **Mensagens de texto** nas suas [Preferências de notificação](../../b1-church/getting-started/notification-preferences.md), e cada SMS pode gerar custos para a sua igreja. A equipe com permissão para enviar mensagens de texto pode ativar **Lembretes por SMS** para uma pessoa a partir do [registro](../people/adding-people.md#text-reminders) dela, na linha abaixo do número de celular.

Para enviar um lembrete salvo imediatamente, clique em **Enviar agora**. Quando o lembrete inclui **SMS**, o B1 mostra quantas pessoas foram lembradas e quantas receberam SMS e quantas foram ignoradas, por exemplo *Enviado para 2 pessoas · 1 recebeu SMS, 1 ignorada*. As pessoas são ignoradas quando têm **Mensagens de texto** desativadas, não têm número de celular ou responderam STOP.

## Ciclo de vida de uma tarefa {#task-lifecycle}

1. Uma nova tarefa começa com o status **Aberta**.
2. O responsável recebe uma notificação e pode ver a tarefa no painel dele, em **Servindo > Meu trabalho** ou no aplicativo móvel.
3. Quando o trabalho estiver concluído, o responsável (ou um administrador) clica em **Concluir tarefa**.
4. As tarefas concluídas saem da visualização padrão, mas ainda podem ser encontradas escolhendo **Concluídas** acima da lista de tarefas.

:::info
O B1 Admin não cria mais tarefas recorrentes em uma agenda. Para acompanhamentos repetidos com pessoas, use um [fluxo de trabalho](./workflows.md) com um [gatilho de agenda](./workflows.md#schedule-triggers).
:::

:::tip
Quando precisar levar muitas pessoas pelas mesmas etapas — como o acompanhamento de novos visitantes ou um processo de membresia —, use [Fluxos de trabalho](./workflows.md). Os fluxos de trabalho transformam as tarefas em cards em um quadro arrastar e soltar, com etapas, datas de vencimento e roteamento.
:::

:::info
Algumas tarefas são criadas automaticamente por outras partes do B1 e abrem um card especial de revisão em vez da visualização padrão de observação/reatribuição — [solicitações de entrada em grupos](../groups/group-join-requests.md#approving-from-the-tasks-page), [solicitações de alteração de perfil](../profile/approving-profile-changes.md) e [solicitações de exclusão de conta](../profile/account-deletion.md) funcionam dessa forma.
:::

## Próximos passos {#next-steps}

- Conduza pessoas por um processo de várias etapas com [Fluxos de trabalho](./workflows.md)
- Use [Fluxos de trabalho](./workflows.md) para movimentar pessoas por processos repetíveis automaticamente
- Use as tarefas junto com os [Planos de culto](./plans.md) para acompanhar os itens de ação da preparação dos cultos
