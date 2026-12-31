---
title: "Fluxos de trabalho"
description: "Crie quadros estilo Kanban no B1 Admin para acompanhar pessoas em etapas de acompanhamento, com e-mails, mensagens de texto e gatilhos automáticos que adicionam pessoas automaticamente."
---

# Fluxos de trabalho

<div class="article-intro">

Os fluxos de trabalho movem pessoas por uma série de etapas em um quadro visual. Cada pessoa se torna um cartão que passa de uma etapa para a próxima -- desde o acompanhamento de um visitante de primeira vez, passando por um processo de membresia, até o agradecimento a um doador de primeira vez, e qualquer outra situação em que você precise acompanhar muitas pessoas pelas mesmas fases. Uma etapa pode pedir que um voluntário faça algo (ligar, ter uma conversa) **e** executar ações automáticas por conta própria -- enviar um e-mail ou mensagem de texto, esperar alguns dias, adicionar a pessoa a um grupo -- de modo que os fluxos de trabalho cuidam tanto do acompanhamento humano quanto das tarefas repetitivas ao redor dele. Os fluxos de trabalho estendem as [Tarefas](./tasks.md) para um quadro Kanban de arrastar e soltar, para que ninguém fique para trás.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Certifique-se de que as pessoas que você quer acompanhar existem no B1 Admin
- Familiarize-se com o funcionamento das [Tarefas](./tasks.md), já que cada cartão de um quadro é uma tarefa
- Para usar a ação **Enviar e-mail**, crie primeiro os modelos de e-mail que você quer enviar (gerenciados em **Configurações → Modelos de e-mail**)
- Para usar a ação **Enviar mensagem de texto**, conecte primeiro um [provedor de mensagens de texto](../settings/church-settings.md#texting)
- Você precisará da permissão adequada de Tarefas. Visualizar, editar cartões e gerenciar fluxos de trabalho são níveis de permissão separados (veja [Funções e permissões](../settings/roles-permissions.md))

</div>

## Visualizando os fluxos de trabalho

Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo do B1 Admin), expanda **Serviço** e clique em **Fluxos de trabalho**. Seus fluxos de trabalho são listados em uma tabela que mostra a **Categoria** e o **Status** de cada um (**Ativo** ou **Inativo**). Se você usa categorias, as abas acima da lista permitem filtrá-la por categoria. Clique em qualquer fluxo de trabalho para abrir o seu quadro.

## Criando um fluxo de trabalho

1. Na página Fluxos de trabalho, clique em **Adicionar fluxo de trabalho**.
2. Escolha como começar:
   - **Fluxo de trabalho em branco** -- comece do zero e crie suas próprias etapas.
   - **A partir de um modelo** -- comece com um conjunto pronto de etapas que você pode editar. Os modelos integrados incluem:
     - **Acompanhamento de novo visitante** -- Enviar e-mail de boas-vindas → Ligação pessoal → Convidar para a próxima etapa → Conectado
     - **Aula de membresia** -- Demonstrar interesse → Inscrever-se na aula → Participar da aula → Concluir a membresia
     - **Agradecimento a doador de primeira vez** -- Enviar bilhete de agradecimento → Compartilhar o impacto da contribuição → Apoiado
     - **Confirmação de designação de serviço** -- Solicitar e aguardar resposta → Ligar para o voluntário sobre a solicitação sem resposta (veja [Confirmações de designação de serviço](#serving-assignment-confirmations))

   A criação das etapas de um modelo pode levar um momento. Enquanto isso acontece, o botão **Adicionar fluxo de trabalho** exibe **Criando...** e não pode ser clicado novamente, para que você não crie uma duplicata. Se algo der errado, a página exibe *"Não foi possível criar o fluxo de trabalho. Tente novamente."*
3. Dê um **Nome** ao fluxo de trabalho.
4. Opcionalmente, atribua uma **Categoria** para agrupar fluxos de trabalho relacionados. Escolha **+ Adicionar categoria** na parte inferior da lista suspensa para criar uma na hora (digite o **Nome da nova categoria** e clique na marca de verificação), ou clique no lápis ao lado de uma categoria existente na lista para renomeá-la. Fluxos de trabalho sem categoria aparecem como **Sem categoria**.
   Para um fluxo de trabalho em branco, você também escolhe sua **Finalidade do fluxo de trabalho**: **Acompanhamento de pessoas** (o tipo mais comum) ou **Confirmação de designação de serviço**. A finalidade não pode ser alterada depois que o fluxo de trabalho for criado.
5. Deixe o fluxo de trabalho **Ativo** para que pessoas possam ser adicionadas a ele, ou defina-o como **Inativo** para ocultá-lo das listas de adicionar a fluxo de trabalho.
6. Clique em **Salvar**.

:::tip
Use o botão **Duplicar** na lista de Fluxos de trabalho para copiar um fluxo de trabalho existente -- incluindo suas etapas, ações automáticas e roteamento -- como ponto de partida para um novo.
:::

## Montando o quadro com etapas {#building-the-board-with-steps}

Cada quadro de fluxo de trabalho é formado por **etapas**, exibidas como colunas da esquerda para a direita. Abra um fluxo de trabalho e use **Adicionar etapa** para criar cada fase do seu processo.

Ao adicionar ou editar uma etapa, você pode configurar:

- **Nome da etapa** -- o título da coluna (por exemplo, "Ligação de boas-vindas" ou "Aguardando inscrição").
- **Instruções** -- orientações opcionais para quem trabalha no cartão, como um roteiro de ligação ou uma lista de verificação. Elas aparecem no topo de todos os cartões desta etapa (veja [Trabalhando no quadro](#working-the-board)). Deixe em branco se não houver. Duplicar um fluxo de trabalho copia as instruções de cada etapa.
- **Vence em (dias)** -- define automaticamente uma data de vencimento quando um cartão entra nesta etapa. Cartões que passam da data de vencimento são sinalizados como **Atrasado**.
- **Responsável padrão** -- a pessoa ou grupo ao qual os novos cartões desta etapa são atribuídos automaticamente. Quando o responsável padrão é uma pessoa, ela recebe uma notificação e um [e-mail](#assignment-emails) informando que um cartão foi atribuído a ela.
- **Ações automáticas** -- ações que o sistema executa por conta própria quando um cartão chega (veja abaixo).
- **Roteamento** -- para onde o cartão vai quando sai da etapa (veja [Roteamento](#routing-cards-with-outcomes-and-conditions)).

Arraste as colunas das etapas para a ordem que corresponde ao seu processo. A ordem também define o caminho padrão que um cartão percorre quando nenhuma outra regra de roteamento se aplica.

:::info
Salve primeiro a nova etapa. As ações automáticas e o roteamento são vinculados à etapa, então o editor só libera essas seções depois que a etapa existe.
:::

## Ações automáticas

Cada etapa pode conter uma lista de **ações automáticas** que são executadas sozinhas no momento em que um cartão **entra** na etapa -- antes que alguém toque nele. É assim que uma etapa tanto orienta um voluntário *quanto* cuida do trabalho rotineiro em torno do acompanhamento.

No editor da etapa, abra **Ações automáticas**, clique em **Adicionar ação**, escolha um tipo e preencha suas configurações. Adicione quantas forem necessárias; elas são executadas **de cima para baixo, em ordem**. Clique em **Salvar** na etapa para salvar a etapa e todas as suas ações juntas. Remover uma ação pelo ícone de lixeira tem efeito imediato.

| Ação | O que faz |
|---|---|
| **Aguardar** | Pausa o cartão por um número de dias antes de continuar (veja abaixo). |
| **Enviar e-mail** | Envia à pessoa um modelo de e-mail escolhido por você. Você pode substituir o assunto. |
| **Enviar mensagem de texto** | Envia à pessoa uma mensagem escrita por você, por meio do [provedor de mensagens de texto](../settings/church-settings.md#texting) da sua igreja. |
| **Adicionar ao grupo** | Adiciona a pessoa a um [grupo](../groups/index.md) escolhido por você. |
| **Remover do grupo** | Remove a pessoa de um grupo escolhido por você. |
| **Registrar presença** | Marca a pessoa como presente no horário de culto de um grupo que está em andamento (veja abaixo). |
| **Adicionar ao fluxo de trabalho** | Inicia a pessoa em outro fluxo de trabalho -- útil para transferir entre processos. |
| **Adicionar nota** | Registra uma nota no histórico do cartão. |
| **Definir campo** | Atualiza um campo do cadastro da pessoa: um campo integrado ou um dos [campos personalizados](../settings/custom-fields.md) da sua igreja (veja [Definindo um campo](#setting-a-field)). |
| **Chamar webhook** | Envia os detalhes do cartão para um endereço web (URL) informado por você, para conectar a outros sistemas (veja [Chamando um webhook](#calling-a-webhook)). |
| **Criar tarefa** | Cria uma [tarefa](./tasks.md) com o **Título da tarefa** e a descrição opcional que você informar, atribuída a quem você escolher. Preencha **Vence em (dias)** da tarefa para dar a ela uma data de vencimento. |
| **Notificar pessoa** | Envia a um membro da equipe ou voluntário escolhido por você um e-mail e uma notificação do B1 sobre o cartão (veja abaixo). |

Algumas ações também exigem a permissão para fazer a mesma coisa manualmente. A lista de tipos de ação deixa de fora as que você não pode adicionar:

| Ação | Também exige |
|---|---|
| **Enviar e-mail**, **Adicionar ao grupo**, **Remover do grupo** | **Editar membros do grupo** |
| **Enviar mensagem de texto** | **Enviar mensagens de texto** |
| **Registrar presença** | **Editar presença** ou **Check-in** |
| **Chamar webhook** | **Editar configurações da igreja** |
| **Definir campo** | A permissão de edição do próprio campo, se ele tiver uma |

Você ainda pode salvar uma etapa que já tenha uma dessas ações, desde que não altere essa ação. Para duplicar um fluxo de trabalho, você precisa da permissão para cada ação nele.

A tabela de ações segue a ordem da lista de tipos de ação. Uma nova ação começa como **Aguardar** até que você escolha outro tipo. Fluxos de trabalho de [confirmação de designação de serviço](#serving-assignment-confirmations) oferecem uma lista um pouco diferente, com **Enviar solicitação de serviço** no lugar de **Enviar e-mail**, **Enviar mensagem de texto** e **Adicionar ao fluxo de trabalho**.

Depois que todas as ações de uma etapa terminam, o cartão **permanece naquela etapa** para que uma pessoa possa trabalhá-lo -- a menos que a etapa tenha uma rota automática que o encaminhe adiante (veja [Etapas totalmente automatizadas](#fully-automated-steps)).

:::info
As ações automáticas só são executadas quando um cartão chega pelo fluxo normal -- quando é adicionado pela primeira vez, quando um resultado ou uma rota automática o traz, ou depois que uma Espera termina. Elas **não** são executadas novamente quando um membro da equipe arrasta manualmente um cartão para a etapa ou o devolve, então ninguém recebe o mesmo e-mail duas vezes.
:::

### Enviando e-mail {#sending-email}

Escolha **Enviar e-mail**, selecione um dos seus modelos de e-mail e, opcionalmente, digite um assunto personalizado. Quando um cartão entra na etapa, a pessoa recebe esse e-mail automaticamente. (Se a pessoa não tiver um endereço de e-mail cadastrado, a etapa simplesmente pula esta ação, a menos que você ative a [alternativa para o chefe da família](#head-of-household-fallback).) [Campos de mesclagem](../settings/email-templates.md#merge-fields) no modelo, como `{{firstName}}` ou `{{donorNumber}}`, são preenchidos com os dados da própria pessoa. Se um gatilho **Doação · Criada** iniciou o fluxo de trabalho, os campos da contribuição `{{amount}}`, `{{giftDate}}`, `{{fund}}` e `{{receipt}}` são preenchidos a partir dessa contribuição, mesmo em etapas que são executadas após uma Espera. Veja [Campos de mesclagem de contribuição](../settings/email-templates.md#gift-merge-fields).

Quando o e-mail é enviado, o histórico do cartão registra **E-mail enviado**. Se ele não puder ser enviado -- por exemplo, porque o e-mail da sua igreja ainda não foi aprovado ou porque o limite diário foi atingido -- nenhum registro de "E-mail enviado" é adicionado.

:::info
Os e-mails de fluxos de trabalho só são enviados depois que a sua igreja foi aprovada para enviar e-mails de grupo, e eles contam para o limite diário de e-mails da igreja. Veja [Ativando o e-mail de grupo para sua igreja](../groups/group-members.md#turning-on-group-email-for-your-church). A ação **Enviar e-mail** avisa no editor da etapa quando esses e-mails não serão enviados: *"O e-mail da sua igreja ainda não foi aprovado..."* se a aprovação estiver pendente, ou *"O e-mail da sua igreja está pausado..."* se mensagens recentes foram devolvidas ou denunciadas como spam.
:::

### Registrando presença

Escolha **Registrar presença** e clique em **Escolher grupo** para selecionar o grupo cuja presença deve ser registrada. Quando a ação é executada, a pessoa é marcada como presente no horário de culto desse grupo que está em andamento -- da mesma forma que se tivesse feito check-in. Isso é útil com um gatilho que adiciona pessoas ao fluxo de trabalho conforme elas chegam, para que sejam contadas sem um check-in separado.

- A presença é medida no momento em que o cartão foi **criado**, então uma **Espera** anterior no fluxo de trabalho não o empurra para depois do culto.
- Somente horários de culto com dia e hora de início são contados. Se nenhum dos horários do grupo estiver em andamento naquele momento, nada é registrado e o histórico do cartão indica **Nenhum culto agendado em andamento -- presença não registrada**.
- Quando a presença é registrada, o histórico do cartão mostra **Presença registrada** seguido do nome do grupo. Executar a ação novamente para o mesmo culto não conta a pessoa duas vezes.

### Notificando uma pessoa

Escolha **Notificar pessoa**, clique em **Escolher pessoa** e, opcionalmente, digite uma **Mensagem**. Quando um cartão entra na etapa, essa pessoa recebe um e-mail e uma notificação do B1 com o nome da pessoa no cartão, os nomes do fluxo de trabalho e da etapa, a sua mensagem e um link para abrir o cartão. Use isso para avisar um membro da equipe ou líder de ministério -- por exemplo, *"Avise o pastor quando alguém chegar à etapa Entrevista de membresia."* O histórico do cartão registra **Notificado** seguido do nome da pessoa.

### Enviando uma mensagem de texto {#sending-a-text}

Escolha **Enviar mensagem de texto** e digite a **Mensagem de texto** (até 1.600 caracteres). Se a sua igreja tiver [modelos de texto](../settings/email-templates.md) salvos, uma lista **Começar a partir de um modelo** aparece acima da caixa. Ao escolher um, o texto do modelo é copiado para a mensagem, e você ainda pode editá-lo. A etapa mantém sua própria cópia, então alterações posteriores no modelo não mudam a etapa. Quando um cartão entra na etapa, a pessoa recebe a mensagem no celular. Para personalizar a mensagem, clique em um chip abaixo da caixa de mensagem -- **Nome**, **Sobrenome**, **Nome de exibição**, **Nome da igreja** ou **Número do doador** -- para inserir `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` ou `{{donorNumber}}` na posição do cursor. Cada um é preenchido com os dados da pessoa quando a mensagem é enviada. **Número do doador** é o número do cadastro da pessoa e fica em branco se ela não tiver um. Os chips **Valor**, **Data da contribuição**, **Fundo** e **Recibo** inserem os campos da contribuição, que só são preenchidos quando um gatilho **Doação · Criada** iniciou o fluxo de trabalho. Por exemplo: `Obrigado {{firstName}} pela sua contribuição de {{amount}} para {{fund}}!`

- Se a pessoa não tiver um celular cadastrado, nenhuma mensagem é enviada e o histórico do cartão registra **Texto ignorado: sem celular**.
- Se a pessoa tiver cancelado o recebimento, nenhuma mensagem é enviada e o histórico do cartão registra **Texto ignorado: cancelou o recebimento**.
- Quando a mensagem é enviada, o histórico do cartão registra **Texto enviado**. Se o envio falhar -- por exemplo, porque nenhum provedor de mensagens está conectado ou porque a sua igreja ficou sem créditos de mensagens -- a falha é registrada no histórico do cartão e as ações restantes da etapa continuam sendo executadas.

:::warning
As mensagens são enviadas pelo [provedor de mensagens de texto](../settings/church-settings.md#texting) próprio da sua igreja. Se nenhum provedor estiver conectado, o editor de ações avisa *"Nenhum provedor de mensagens de texto está configurado"* e as mensagens não serão enviadas. Com o WhatsApp, o texto é limitado a cerca de 900 caracteres e é enviado em um modelo que a Meta aprovou. Veja [Envio de textos pelo WhatsApp](../settings/whatsapp.md#sending-messages).
:::

### Enviando para o chefe da família {#head-of-household-fallback}

Crianças e outros membros da família muitas vezes não têm um endereço de e-mail ou celular próprio, então uma saudação de aniversário ou de casamento nunca chegaria a eles. **Enviar e-mail** e **Enviar mensagem de texto** têm, cada um, uma caixa de seleção, **Se a pessoa não tiver e-mail ou celular, enviar para o chefe da família**. Ela vem desmarcada por padrão.

Quando ela está ativada e a pessoa no cartão **não tem** nem e-mail **nem** celular, o e-mail ou a mensagem vai para a pessoa marcada como **Chefe** em sua família. Os campos de mesclagem, como `{{firstName}}`, continuam usando o nome do próprio familiar, para que a saudação pareça dirigida a ele.

- O histórico do cartão registra **E-mail enviado ao chefe da família** ou **Mensagem de texto enviada ao chefe da família**, seguido do nome do chefe.
- Se a pessoa tiver e-mail mas não celular (ou o contrário), nada muda: ela recebe o que consegue receber, e a outra ação é ignorada como de costume.
- Se a família não tiver um chefe, ou se o chefe não tiver e-mail (para e-mail) ou celular (para mensagem de texto), o histórico do cartão registra **E-mail ignorado: sem e-mail** ou **Texto ignorado: sem celular**. Um chefe que cancelou o recebimento de mensagens é ignorado com **Texto ignorado: cancelou o recebimento**.
- O cartão do próprio chefe nunca recorre a outra pessoa.

A configuração é por ação, então você pode ativá-la para uma saudação de aniversário e deixá-la desativada para mensagens destinadas apenas à pessoa, como um agradecimento por contribuição.

### Definindo um campo {#setting-a-field}

Escolha **Definir campo**, selecione o **Campo** e digite o **Valor** a ser salvo no cadastro da pessoa do cartão.

- **Campos integrados** aparecem primeiro, com seus nomes armazenados: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` e `zip`. O que você digitar em **Valor** é salvo exatamente como está, então use a mesma grafia que o B1 usa (por exemplo *Member* ou *Regular Attendee*).
- **Campos personalizados** vêm depois dos integrados e são listados pelo nome. Quando a sua igreja tem campos personalizados, a lista é dividida sob os títulos **Campos da pessoa** e **Campos personalizados**. A caixa **Valor** corresponde ao tipo do campo: uma lista das opções para Múltipla escolha, **Sim** ou **Não** para Sim/Não, um seletor de data para Data, uma caixa numérica para Número inteiro e Decimal, e uma caixa de texto para Texto.

Trocar de ou para um campo personalizado limpa o valor, porque o valor de um campo personalizado só se encaixa no seu próprio tipo. Quando a ação é executada, o histórico do cartão registra **Definido** seguido do campo: o nome de um campo personalizado, ou o nome armazenado de um campo integrado.

Se um campo personalizado for excluído enquanto uma ação ainda o utiliza, o editor da etapa mostra *Este campo personalizado não existe mais, então nada será definido. Escolha outro campo.* Até que você escolha outro campo, a ação falha toda vez que é executada. A falha é registrada no histórico do cartão e as ações restantes da etapa continuam sendo executadas.

### Chamando um webhook {#calling-a-webhook}

Escolha **Chamar webhook** e cole o endereço do outro sistema em **URL do webhook (https)**. Quando um cartão entra na etapa, o B1 envia uma requisição HTTP `POST` para esse endereço, com um cabeçalho `Content-Type: application/json` e este corpo JSON:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` e `stepId` identificam o cartão e a etapa em que ele está. `personId` e `personName` são o identificador e o nome da pessoa à qual o cartão se refere. (No caso raro de um cartão que se refere a outra coisa, como o grupo em um gatilho **Grupo · Criado**, esses campos contêm o identificador e o nome desse registro.) Esses cinco campos são tudo o que o B1 envia.

:::warning
Esta requisição **não é assinada**. Ela não tem cabeçalho de assinatura nem segredo compartilhado, então o sistema receptor não consegue comprovar que a chamada veio do B1. Se você precisar de uma entrega assinada que seja repetida em caso de falha, crie um webhook em **Configurações → Desenvolvedor → Webhooks**. Veja [Configurações do desenvolvedor](../integrations/developer-settings.md#webhooks). Esses webhooks disparam quando registros mudam no B1 (uma pessoa é adicionada, um formulário é enviado etc.), não quando um cartão entra em uma etapa.
:::

- O endereço deve começar com `https` e ser acessível pela internet pública. O B1 não chamará `localhost`, nomes de host que terminam em `.local` ou `.internal`, nem qualquer endereço que resolva para um IP privado, de loopback, link-local ou de metadados de nuvem. Um endereço que não passa nessa verificação é ignorado: nada é enviado e nada é adicionado ao histórico do cartão.
- O B1 envia a requisição uma vez e aguarda até 10 segundos para que ela seja concluída. Ele não segue redirecionamentos e não tenta novamente.
- Quando a requisição é concluída, o histórico do cartão registra **Webhook enviado**, qualquer que seja o código de status que o outro sistema tenha respondido. Se a requisição não puder ser concluída (por exemplo, se a conexão falhar ou expirar), a falha é registrada no histórico do cartão e as ações restantes da etapa continuam sendo executadas.

### Aguardando alguns dias (sequências de envio programado)

A ação **Aguardar** mantém um cartão pelo número de dias que você definir. Enquanto espera, o cartão aparece como **Adiado**. O B1 verifica as esperas concluídas a cada 30 minutos, então um cartão volta a ser processado em até cerca de meia hora depois que a espera termina. Quando a espera acaba:

1. Quaisquer **ações restantes na mesma etapa** são executadas -- assim você pode montar um envio programado como **Enviar e-mail → Aguardar 3 dias → Enviar e-mail de lembrete**.
2. Em seguida, se a etapa tiver uma rota automática, o cartão avança; caso contrário, ele permanece na etapa para que uma pessoa o assuma.

:::tip
Uma **Espera** no início de uma etapa é uma forma simples de "segurar" um cartão antes que ele chegue a um voluntário -- por exemplo, *Aguardar 7 dias e depois um coordenador entra em contato*.
:::

## Adicionando pessoas como cartões

Há várias formas de colocar pessoas em um quadro:

- **Pelo quadro** -- Clique em **Adicionar cartão** na parte inferior de uma coluna de etapa e escolha uma pessoa. A busca de pessoas começa conforme você digita. Se ninguém corresponder e você puder editar pessoas, a busca mostra **Nenhum registro encontrado** com um link **Adicionar nova pessoa**, para que você possa criar a pessoa e adicionar seu cartão em um único passo. Você também pode escolher um grupo, e cada membro desse grupo será adicionado como cartão.
- **Pelo cadastro de uma pessoa** -- Use **Adicionar ao fluxo de trabalho** na página de uma pessoa para incluí-la em um fluxo de trabalho.
- **Pela pesquisa de Pessoas** -- Selecione várias pessoas e use a ação em massa **Adicionar ao fluxo de trabalho** para adicionar todas de uma vez.
- **Automaticamente com um gatilho** -- Adicione pessoas quando algo acontecer, como o envio de um formulário ou a primeira contribuição (veja [Gatilhos](#triggers) abaixo).

Adicionar alguém manualmente, ou com a ação de etapa **Adicionar ao fluxo de trabalho**, nunca cria um segundo cartão aberto para a mesma pessoa no mesmo fluxo de trabalho. Se ela já tiver um cartão aberto, é ignorada (em uma adição em massa, somente as pessoas sem cartão recebem novos cartões). Depois que o cartão for fechado, você pode adicioná-la novamente. Os gatilhos seguem a própria configuração **Apenas uma vez por pessoa**.

## Trabalhando no quadro {#working-the-board}

Abra um fluxo de trabalho para ver o seu quadro. Cada cartão mostra o nome da pessoa, a quem ele está atribuído e um marcador de data de vencimento ou status (**Atrasado** ou **Adiado**). Uma coluna de etapa também mostra pequenos selos para as ações automáticas que ela executa e anotações para o seu roteamento, dando um mapa rápido de como os cartões fluem. Dentro de cada coluna, o cartão que entrou na etapa mais recentemente fica no topo.

Quando o quadro tem cartões, dois menus acima dele mudam o que você vê:

- O menu de ordenação -- **Mais recentes primeiro** (o padrão), **Mais antigos primeiro**, **Nome** ou **Sobrenome**. A ordenação se aplica dentro de todas as colunas.
- O filtro de responsável -- **Todos os cartões** (o padrão), **Meus cartões** (cartões atribuídos a você), **Não atribuídos**, ou uma pessoa ou grupo que tenha cartões neste quadro. Alterar este filtro desmarca quaisquer cartões que você tenha selecionado.

- **Mover um cartão** -- Arraste um cartão de uma coluna para a próxima conforme a pessoa avança.
- **Abrir um cartão** -- Clique duas vezes em um cartão (ou clique nele) para abrir a gaveta de detalhes, onde você pode mudar a etapa, reatribuí-lo, adicionar notas e revisar o que já aconteceu.

Se a etapa do cartão tiver [instruções](#building-the-board-with-steps), elas aparecem em uma caixa sombreada no topo da gaveta, para que quem está com o cartão saiba o que fazer nesta etapa. Um cartão adicionado por um [gatilho](#triggers) também mostra **Adicionado por gatilho:** seguido do nome do gatilho.

A partir da gaveta do cartão, você pode:

- **Atribuir** o cartão a outra pessoa ou grupo. Quando o novo responsável é uma pessoa, ela recebe uma notificação e um [e-mail](#assignment-emails), a menos que você atribua o cartão a si mesmo.
- **Adiar** o cartão por 1 dia, 3 dias ou 1 semana para ocultar temporariamente sua data de vencimento, ou escolher **Escolher uma data…** e selecionar um dia na janela **Adiar até** (amanhã ou depois), depois clicar em **Adiar**. O cartão volta no início desse dia.
- **Devolver** para a etapa anterior ou **Pular** para a próxima etapa.
- **Fixar responsável** -- mantém o mesmo responsável no cartão mesmo quando ele se move entre etapas. Por padrão, ao mover um cartão para uma nova etapa, ele é reatribuído ao responsável padrão daquela etapa; fixar mantém a pessoa atual responsável do início ao fim.
- **Concluir** o cartão para finalizá-lo, ou escolher um botão de **Resultado** se a etapa tiver resultados configurados (veja [Roteamento](#routing-cards-with-outcomes-and-conditions)).
- **Remover cartão** -- tira um cartão do quadro sem concluí-lo, por exemplo quando alguém foi adicionado por engano. Depois de confirmar, o cartão é fechado e removido da lista de todos. Nenhum resultado, rota ou ação de etapa é executado, e seu histórico é mantido com um registro de **Removido**. Para um cartão de [confirmação de designação de serviço](#serving-assignment-confirmations), remover o cartão fecha a solicitação da mesma forma.
- **Adicionar notas** e revisar a **Atividade** do cartão -- um registro das ações automáticas que foram executadas (e-mails enviados, esperas etc.), cada uma com a data e a hora em que aconteceu.

Para um cartão sobre uma pessoa, a gaveta também mostra o celular e o e-mail dessa pessoa como links que você pode tocar para ligar ou enviar e-mail, além de um link **Ver perfil** se você tiver permissão para visualizar pessoas. A pessoa a quem o cartão está atribuído vê o telefone e o e-mail mesmo sem acesso a Pessoas. Se você puder editar membros de grupos, clicar no endereço de e-mail abre a janela **E-mail**, onde você pode carregar um modelo salvo e enviar pelo B1 (veja [Enviando e-mail para uma pessoa](../people/adding-people.md#emailing-a-person)); caso contrário, ele abre o seu próprio aplicativo de e-mail.

As notas são salvas com o cartão. Qualquer pessoa que possa abrir o cartão -- incluindo a pessoa ou o grupo a quem ele está atribuído -- pode ler as notas e adicionar as suas. Quem não pode abrir o cartão não vê as notas. Quando alguém adiciona uma nota, a pessoa a quem o cartão está atribuído (ou todos no grupo atribuído) é notificada, junto com quem já tiver escrito uma nota no cartão. A pessoa que escreveu a nota não é notificada.

### E-mails de atribuição {#assignment-emails}

Quando um cartão é atribuído a uma pessoa, o B1 envia um e-mail para ela imediatamente. O e-mail mostra de quem é o cartão, o fluxo de trabalho e a etapa, as datas de criação e de vencimento, e a quem ele está atribuído. Seu botão **Abrir cartão** abre o cartão no aplicativo web móvel do B1. Veja [Minhas tarefas](../../b1-church/getting-started/my-tasks.md).

Pessoas que desativaram o e-mail de **Tarefas e acompanhamentos** em suas [Preferências de notificação](../../b1-church/getting-started/notification-preferences.md) não recebem este e-mail. Cartões atribuídos a um grupo não enviam nenhum.

### Ações em massa

Marque as caixas de seleção de vários cartões para agir sobre eles em conjunto. Para selecionar todos os cartões de uma etapa de uma vez, marque a caixa **Selecionar tudo** no cabeçalho da coluna da etapa; marque-a novamente para desmarcar. Uma barra de ferramentas aparece permitindo **Concluir**, **Adiar** (incluindo **Escolher uma data…**), **Atribuir** (reatribuir) ou **Mover para…** outra etapa para todos os cartões selecionados de uma só vez.

## Roteando cartões com resultados e condições {#routing-cards-with-outcomes-and-conditions}

O roteamento controla para onde um cartão vai quando sai de uma etapa. Abra o editor de uma etapa para configurar dois tipos de roteamento.

### Botões de resultado

Os resultados são botões exibidos na gaveta do cartão quando você está concluindo um cartão naquela etapa. Em vez de um único botão **Concluir**, você pode oferecer opções como "Entrou em um grupo" ou "Sem interesse". Cada resultado pode:

- Enviar o cartão para **outra etapa** deste fluxo de trabalho,
- **Transferir o cartão** para um fluxo de trabalho diferente, ou
- **Fechar** o cartão.

Isso permite que uma única decisão direcione a pessoa para caminhos diferentes.

### Roteamento automático (condicional) {#automatic-routing-conditional}

As rotas automáticas movem um cartão adiante **no momento em que ele entra em uma etapa** (e depois que suas ações automáticas terminam), sem que ninguém clique, se a pessoa corresponder a um conjunto de condições. Adicione uma rota, escolha a etapa de destino e defina uma ou mais **condições** (por exemplo, o campus, a idade ou o status de membresia de uma pessoa). Campos de texto podem ser comparados exatamente ou com **contém**, **começa com** ou **termina com**. Uma rota sem condições se aplica a todos.

Condições de data (Data de hoje, Data de nascimento ou Data de casamento) podem comparar a data completa ou apenas parte dela -- o dia da semana, o **Dia do mês**, o **Mês** ou os anos decorridos. Para a Data de nascimento ou de casamento de uma pessoa, **Dia do mês** oferece uma opção relativa **Hoje**, então uma condição como *Data de nascimento · Dia do mês = Hoje* corresponde a pessoas cujo aniversário cai no dia do mês de hoje. **Mês** oferece **Mês anterior**, **Mês atual** e **Próximo mês**. Valores relativos como esses são calculados usando o fuso horário da sua igreja, para que coincidam com o dia do calendário da sua igreja e não com o do servidor.

O grupo de condições **Contribuições** tem **Doador regular que deixou de contribuir**, que encontra pessoas que costumavam contribuir regularmente e depois pararam. Defina três números: *Contribuiu em pelo menos* **3** *das últimas* **12** *semanas, e depois nada nas últimas* **3** *semanas* (esses são os padrões). As semanas são contadas a partir de hoje, no fuso horário da sua igreja, e uma contribuição estornada não conta. Essa condição é mais útil em um [gatilho de agendamento](#schedule-triggers) -- por exemplo, uma regra semanal que adiciona doadores que deixaram de contribuir a um quadro de acompanhamento pastoral. A condição observa apenas as datas das contribuições, nunca os valores, e cartões e alertas nunca mostram valores. Como ela revela quem parou de contribuir, somente pessoas que podem ver doações veem essa opção e podem adicioná-la, alterá-la ou removê-la.

Se as condições de uma rota não puderem ser verificadas por algum motivo, essa rota é tratada como não correspondente. O cartão permanece na etapa (ou segue outra rota que corresponda), em vez de ficar preso.

:::info
No quadro, cada coluna de etapa mostra pequenas anotações que descrevem o seu roteamento -- por exemplo, um rótulo de resultado ou "se corresponder" seguido de uma seta para a etapa ou o fluxo de trabalho de destino.
:::

## Etapas totalmente automatizadas {#fully-automated-steps}

Você pode fazer com que uma etapa seja executada inteiramente por conta própria, sem ninguém trabalhando nela. Dê à etapa as suas **ações automáticas** e adicione uma **rota automática** (sem condições) apontando para a próxima etapa. Quando um cartão entra, as ações são executadas e, em seguida, a rota o avança imediatamente -- o cartão passa direto.

:::tip
Combine isso com **Aguardar**: *Enviar e-mail de boas-vindas → Aguardar 3 dias → avançar automaticamente para a etapa "Ligação pessoal".* O e-mail e o tempo ficam por nossa conta, e um voluntário só vê o cartão quando chega a hora do contato humano.
:::

## Gatilhos {#triggers}

Os gatilhos adicionam pessoas a um fluxo de trabalho automaticamente quando algo acontece, para que você nunca precise adicionar cartões manualmente. No quadro de um fluxo de trabalho, clique na aba **Gatilhos** e depois em **Adicionar gatilho**. Dê um **Nome** ao gatilho (ele aparece em cada cartão criado como **Adicionado por gatilho:**) e escolha um dos dois tipos com o seletor no topo -- **Quando algo acontece** ou **Em um agendamento**. O tipo não pode ser alterado depois que o gatilho é salvo. Adicionar, editar, pausar e excluir gatilhos exige a permissão de gerenciar fluxos de trabalho (veja [Quem pode fazer o quê](#who-can-do-what)).

### Gatilhos de evento

Disparam assim que um registro muda no B1. Em **Quando isto acontecer**, escolha o evento:

| Evento | O cartão se refere a | Campos pelos quais você pode filtrar |
|---|---|---|
| **Pessoa · Criada** / **Pessoa · Atualizada** | a pessoa | **Status de membresia**, **Gênero**, **Estado civil** |
| **Doação · Criada** | o doador | **Valor**, **Método**, **Doador de primeira vez** (Sim/Não), **Status de membresia do doador**, **Fundo** |
| **Contribuição recorrente · Criada** | o doador | **Valor**, **Fundo**, **Frequência** (**Semanal**, **A cada 2 semanas**, **Mensal**, **Trimestral**, **Anual**) |
| **Grupo · Membro entrou** / **Grupo · Membro saiu** / **Grupo · Pedido de entrada** | o membro | **Grupo**, **Nome do grupo** |
| **Grupo · Criado** | o grupo | **Nome do grupo**, **Categoria** |
| **Formulário · Enviado** | a pessoa a quem o formulário se refere, ou então a pessoa conectada que o enviou. Um envio sem vínculo com ninguém gera um cartão com o nome de quem enviou ou do formulário | **Formulário**, **Status de membresia de quem enviou** |
| **Check-in · Registrado** | a pessoa que fez check-in | **Grupo**, **Status de membresia** |
| **Evento · Inscrição criada** / **Evento · Inscrição cancelada** | o inscrito | **Evento**, **Status de membresia do inscrito** |
| **Lista · Membro adicionado** / **Lista · Membro removido** | a pessoa | **Lista**, **Nome da lista** |

Alguns exemplos: adicionar qualquer pessoa cujo status passe a ser *Visitante* ou *Convidado* (o status dado a pessoas que se cadastram sozinhas) com **Pessoa · Atualizada**; adicionar uma contribuição de primeira vez ou de valor alto a um fluxo de agradecimento com **Doação · Criada**; agradecer a um doador que assume uma contribuição regular com **Contribuição recorrente · Criada** (ele dispara uma vez, quando a contribuição recorrente é configurada pela primeira vez, e não quando é alterada depois); ou transformar um formulário "Sou novo" em acompanhamento com **Formulário · Enviado**.

Um gatilho **Doação · Criada** é iniciado para uma oferta que tem um doador e um pagamento concluído:

- Uma oferta **Anônima** não inicia nada. Se você editá-la depois e escolher o doador, o gatilho é iniciado nesse momento.
- Uma oferta online que ainda está pendente (um pagamento bancário aguardando liquidação) ou foi recusada não inicia nada. O gatilho é iniciado quando o pagamento é concluído, inclusive para uma oferta recusada que é repetida com sucesso.
- Para uma oferta dividida entre vários fundos, **Fundo** *é* (ou *é um dos*) corresponde quando qualquer fundo da oferta corresponde; **Fundo** *não é* (ou *não é um dos*) corresponde somente quando nenhum dos seus fundos corresponde; e **Valor** compara o total da oferta, não a parte de um fundo.

Em **Somente se**, adicione condições para que apenas os registros correspondentes iniciem um cartão. Cada linha de condição é um **Campo**, um **Operador** e um **Valor**: campos de texto oferecem *é*, *não é*, *contém*, *é um de*, e *não é um de*; números oferecem *é*, *não é*, *maior que*, *menor que*, *pelo menos* e *no máximo*; e campos de escolha, como Fundo, Grupo ou Status de membresia, oferecem *é*, *não é*, *é um de* e *não é um de*, com uma lista suspensa dos valores da sua igreja. Escolha **Atender TODAS as condições** ou **Atender QUALQUER condição** para decidir como várias linhas se combinam. Sem linhas, o gatilho *"Executa para cada evento correspondente."*

Adicionar um gatilho de **Doação** ou de **Oferta recorrente**, ou apontar um deles para outro fluxo de trabalho, também exige permissão para ver doações, porque cada cartão mostra quem ofertou.

### Gatilhos de agendamento {#schedule-triggers}

Executam de forma recorrente -- escolha **Diário**, **Semanal**, **Mensal** ou **Anual** em **Repete** -- com base em um conjunto de condições. Use-os para ações de contato baseadas em tempo, como *todas as pessoas cujo aniversário é hoje* (Data de nascimento · Dia do mês = **Hoje**, com o mês correspondendo a **Mês atual**) ou um check-in *mensal*. Mesmo sem **Apenas uma vez por pessoa**, um gatilho de agendamento não adiciona a mesma pessoa novamente dentro de um mesmo período de repetição (um dia, uma semana, um mês ou um ano, conforme a frequência de execução).

As condições de agendamento usam o mesmo editor de condições do [roteamento automático](#automatic-routing-conditional), incluindo as condições de data, de contribuições e de atributos pessoais. Salve o gatilho primeiro; a área **Condições** então oferece **Adicionar condição**, e cada condição salva aparece como um chip que você pode remover. Um gatilho de agendamento sem condições não corresponde a ninguém, então sempre adicione pelo menos uma.

Os gatilhos de agendamento são executados no início de cada dia, no [fuso horário](../settings/church-settings.md#time-zone) da sua igreja, em até cerca de duas horas após a meia-noite. Uma regra diária de aniversário adiciona as pessoas no dia do aniversário no calendário local, não no dia anterior.

### Configurações de todos os gatilhos

- A **Etapa inicial** onde o novo cartão aparece (o padrão é **Primeira etapa**).
- **Apenas uma vez por pessoa** -- para que a mesma pessoa não seja adicionada ao fluxo de trabalho duas vezes pelo gatilho. Com essa opção ativada, quem já tiver um cartão neste fluxo de trabalho é ignorado. Ela começa ativada para todo novo gatilho, exceto **Doação · Criada**, em que começa desativada para que um doador seja agradecido por cada oferta; ative-a ali para um fluxo de trabalho único, como uma boas-vindas à primeira oferta.
  - **Adicionar novamente depois que o cartão for fechado** -- aparece quando **Apenas uma vez por pessoa** está ativada. Marque-a para permitir que o gatilho adicione alguém novamente depois que o cartão anterior dela neste fluxo de trabalho for fechado. Uma pessoa ainda nunca tem dois cartões abertos no fluxo de trabalho ao mesmo tempo. Use isso para situações que podem acontecer mais de uma vez, como um visitante que retorna ou um processo anual.
- **Ativo** -- liga ou desliga o gatilho sem excluí-lo.

:::tip
Combine um gatilho **Formulário · Enviado** com o modelo **Acompanhamento de novo visitante** para transformar o seu formulário "Cartão de contato" ou "Sou novo" em um funil de acompanhamento automático.
:::

### Gerenciando gatilhos

A aba **Gatilhos** lista cada gatilho com o seu evento (ou **Em um agendamento · Semanal**, e assim por diante) e um resumo das suas condições, como *Atender TODAS as condições (2)*. Clique em um gatilho para editá-lo. Os ícones em cada linha permitem:

- **Executar agora** -- aplica o gatilho às pessoas que já correspondem, em vez de esperar o próximo evento. Para um gatilho de agendamento, isso executa a regra imediatamente. Para **Pessoa · Criada** ou **Pessoa · Atualizada**, verifica todas as pessoas do seu diretório em relação às condições. Para **Grupo · Membro entrou** ou **Lista · Membro adicionado**, adiciona os membros atuais do grupo ou da lista nomeado em uma condição de **Grupo** ou **Lista** (o gatilho precisa ter uma). Outros tipos de evento não podem ser executados sob demanda. Quando termina, uma mensagem informa *"Aplicado a 12 pessoas; 3 ignoradas (já estavam no fluxo de trabalho)."* **Apenas uma vez por pessoa** e a regra do período de repetição continuam valendo.
- **Pausar automação** -- interrompe o gatilho sem excluí-lo. Pausar também coloca em espera quaisquer execuções dele que ainda estejam aguardando, e a linha mostra um selo **Pausado**. **Retomar automação** o liga novamente e permite que as execuções retidas continuem.
- O ícone de lixeira exclui o gatilho. Os cartões que ele já criou permanecem no quadro, rotulados como *(gatilho excluído)*.

### Histórico de execução

Abaixo da lista de gatilhos, **Histórico de execução** registra cada vez que um gatilho disparou, com **Quando**, qual **Gatilho**, a **Pessoa** a que se referia, um **Status** e quantas **Tentativas** foram necessárias. Clique em **Atualizar** para atualizar a lista. Os status são:

- **Sucesso** -- o cartão foi criado.
- **Pendente** -- a primeira tentativa falhou e o B1 tentará novamente; as novas tentativas ocorrem cerca de 5 minutos, 30 minutos, 2 horas, 12 horas e 24 horas depois.
- **Falhou** -- seis tentativas falharam. Passe o cursor sobre o status para ver o último erro, depois clique em **Tentar novamente** quando a causa estiver resolvida.
- **Pausado** -- a execução está em espera porque o gatilho foi pausado (ou porque você pausou esta execução). Use **Retomar** para que ela continue, **Tentar novamente** para tentar imediatamente, ou **Pausar** em uma execução pendente para colocá-la em espera.

Uma execução repetida nunca cria um segundo cartão para a mesma pessoa: se o cartão já existir, a execução é marcada como bem-sucedida e nada é adicionado.

## Confirmações de designação de serviço {#serving-assignment-confirmations}

Um tipo especial de fluxo de trabalho pode acompanhar [solicitações de serviço](./plans.md#assigning-team-members) até que cada voluntário aceite ou recuse. Em vez de pessoas, cada cartão deste quadro acompanha **uma designação** -- uma pessoa em uma função em um plano. Duas funções ou dois cultos para a mesma pessoa geram cartões separados. Isso é opcional: nada muda para um plano até que você selecione um fluxo de trabalho de confirmação nas configurações dele.

### Configurando um fluxo de trabalho

1. Na página Fluxos de trabalho, clique em **Adicionar fluxo de trabalho** e escolha o modelo **Confirmação de designação de serviço**. (Ou comece com um **Fluxo de trabalho em branco** e defina a sua **Finalidade do fluxo de trabalho** como **Confirmação de designação de serviço**.) Criar a partir do modelo exige permissão para enviar mensagens de texto, porque ele inclui uma etapa de mensagem de texto.
2. Revise as etapas. O modelo começa com:
   - **Solicitar e aguardar resposta** -- envia a solicitação de serviço por e-mail e por mensagem de texto, aguarda 2 dias, envia um e-mail de lembrete, aguarda mais 1 dia e então move o cartão automaticamente.
   - **Ligar para o voluntário sobre a solicitação sem resposta** -- uma etapa para uma pessoa ligar ao voluntário, com vencimento em 1 dia. Defina um **Responsável padrão** nesta etapa. Se não houver um, o cartão vai para o líder do ministério ou para a equipe do ministério, caso não exista líder.
3. Edite as esperas, as mensagens e as etapas para se adequarem à sua igreja.
4. Abra as [configurações de um plano](./plans.md#plan-settings) e escolha este fluxo de trabalho em **Fluxo de confirmação**.

Esses fluxos de trabalho usam a ação **Enviar solicitação de serviço** no lugar de **Enviar e-mail** e **Enviar mensagem de texto**. Escolha **E-mail** ou **Mensagem de texto** e, opcionalmente, escreva uma **Mensagem da solicitação**. A solicitação sempre inclui a função, o plano, a data do culto e um link para responder; você pode usar `{{planName}}`, `{{positionName}}` e `{{serviceDate}}` na sua mensagem. Deixe a mensagem vazia para usar a solicitação padrão. As preferências de notificação dos voluntários, a permissão para mensagens de texto, o seu provedor de mensagens e a aprovação de e-mail da sua igreja se aplicam, e qualquer tentativa ignorada ou bloqueada é registrada no cartão. **Enviar e-mail**, **Enviar mensagem de texto** e **Adicionar ao fluxo de trabalho** não estão disponíveis nesses quadros.

A aba **Gatilhos** de um fluxo de trabalho de confirmação explica como os cartões são iniciados, em vez de oferecer gatilhos, e esses fluxos de trabalho não aparecem nas listas de **Adicionar ao fluxo de trabalho** das pessoas.

### Como os cartões são iniciados e fechados

- Os cartões começam quando você **Notifica** os voluntários de um plano publicado (veja [Notificando voluntários](./plan-validation.md#notifying-volunteers)). Cada designação nova e sem resposta gera um cartão. Salvar, publicar, copiar ou preencher automaticamente um plano não contata ninguém por conta própria, e planos marcados como provisórios não enviam nada.
- Os voluntários ainda recebem o alerta habitual no aplicativo. O acompanhamento por e-mail e mensagem de texto vem do fluxo de trabalho.
- Quando o voluntário é uma criança, os pais também recebem a solicitação, e o histórico do cartão mostra cada mensagem enviada a um responsável. Veja [Quando um voluntário é uma criança](./plans.md#child-volunteers).
- Quando o voluntário **aceita ou recusa**, o cartão dele é fechado automaticamente, junto com quaisquer tarefas de acompanhamento vinculadas a ele.
- A gaveta do cartão mostra a função, a data do culto e um link para o plano. Em vez de **Concluir**, o botão diz **Registrar acompanhamento feito**. Clicar nele registra que alguém fez o acompanhamento, mas o cartão continua aberto e atribuído (exibido como **Aguardando resposta**) até que o voluntário responda ou o prazo de resposta expire.
- O prazo de resposta é o fim do último horário de culto em que a equipe da função atua. Se o plano não tiver horários correspondentes, é o fim do dia do culto. Se ninguém tiver respondido até então, o cartão é fechado com **Prazo de resposta expirado** e uma tarefa **Revisar solicitação de serviço sem resposta** vai para o responsável atual do cartão ou para o líder do ministério, para que alguém decida como cobrir a vaga. A designação permanece **Não confirmada**.
- Remover a designação, alterar a pessoa, a função ou a data do plano, voltar o plano para provisório, ou trocar o plano para outro fluxo de confirmação fecha o cartão. Um cartão fechado nunca é reaberto por outra **Notificação**; adicione uma nova designação para enviar uma nova solicitação.

:::info
Para as solicitações enviadas por um fluxo de trabalho de confirmação, os [lembretes aos voluntários](./plans.md#volunteer-reminders) são enviados somente aos voluntários que **aceitaram**, para que pessoas que aguardam resposta não recebam lembretes além dos acompanhamentos do fluxo de trabalho.
:::

## Meus cartões

Voluntários e membros da equipe não precisam procurar em todos os quadros para encontrar o seu trabalho. A lista **Meus cartões** na página **Meu trabalho** mostra cada cartão atribuído ao usuário atual em todos os fluxos de trabalho. Para chegar lá, clique em **Meus cartões** no topo da página Fluxos de trabalho ou abra **Serviço > Meu trabalho** no menu de atalhos. Clicar em um cartão abre o seu painel de detalhes diretamente na página Meu trabalho, onde você pode trabalhar no cartão ou removê-lo sem sair da página. Se você puder visualizar fluxos de trabalho, o painel também tem um link **Abrir quadro do fluxo de trabalho** para o quadro ao qual o cartão pertence.

## Relatórios

Abra um fluxo de trabalho e clique em **Relatórios** para ver as análises desse fluxo de trabalho:

- **Atrasados** -- o número de cartões que passaram da data de vencimento.
- **Cartões por etapa** -- quantos cartões estão atualmente em cada etapa, exibidos como um gráfico de colunas.
- **Concluídos (30 dias)** -- a produtividade nos últimos 30 dias, exibida como um gráfico de linhas.

Use-os para identificar gargalos -- por exemplo, uma etapa onde os cartões se acumulam e nunca avançam.

## Quem pode fazer o quê {#who-can-do-what}

O acesso aos fluxos de trabalho vem da seção **Tarefas** das permissões de uma função (veja [Funções e permissões](../settings/roles-permissions.md)), em três níveis:

| Você quer... | Precisa de |
|---|---|
| Trabalhar nos cartões atribuídos a você (ou aos seus grupos) em **Meu trabalho**, adicionar notas, concluí-los | Nada extra -- todo membro da equipe autenticado tem **Meu trabalho** |
| Abrir a lista de **Fluxos de trabalho**, abrir quadros, ler cartões, ver gatilhos e relatórios | Permissões de **Visualizar** tarefas e fluxos de trabalho |
| Arrastar e editar qualquer cartão, adicionar cartões, usar ações em massa, renomear ou excluir tarefas | Permissões de **Editar** tarefas e fluxos de trabalho (cartões e tarefas) |
| Adicionar, editar, duplicar ou excluir fluxos de trabalho e etapas, configurar ações e roteamento, gerenciar gatilhos, executar ou pausar automações | Permissão de **Administrar** (gerenciar) tarefas e fluxos de trabalho |

Sem o nível de visualização, a página Fluxos de trabalho mostra *"Você não tem acesso a esta seção."*, e um cartão aberto a partir de **Meu trabalho** não tem o link **Abrir quadro do fluxo de trabalho** nem a lista de etapas. Criar um fluxo de trabalho de **Confirmação de designação de serviço** a partir do seu modelo também exige permissão para enviar mensagens de texto, porque o modelo inclui uma etapa de mensagem de texto.

## Artigos relacionados

- [Tarefas](./tasks.md) -- os itens de ação individuais nos quais os cartões dos fluxos de trabalho se baseiam
- [Formulários](../forms/index.md) -- crie os formulários que podem disparar fluxos de trabalho
- [Grupos](../groups/index.md) -- os grupos nos quais uma ação **Adicionar ao grupo** pode colocar pessoas
- [Planos de culto](./plans.md) -- escolha um fluxo de trabalho de confirmação para as solicitações de serviço de um plano
- [Funções e permissões](../settings/roles-permissions.md) -- controle quem pode visualizar, editar e gerenciar fluxos de trabalho
