---
title: "A Página do Grupo"
description: "Conheça a página de um grupo no B1 Admin: seus detalhes e sinalizadores de situação, as ações Editar, E-mail, Texto, Notificar, Compartilhar e Duplicar, e as seções Membros, Sessões, Calendário, Formulários vinculados, Anotações do líder e Saúde."
---

# A Página do Grupo

<div class="article-intro">

Cada grupo no B1 Admin tem a sua própria página. O lado esquerdo mostra o que é o grupo e o que ele tem ativado; o lado direito resume os seus membros, sessões de presença, calendário, formulários vinculados, anotações dos líderes e saúde, cada um com um link para a visão completa. Esta página explica o que você encontra em cada lugar, quais botões aparecem para cada permissão e como as equipes de serviço e os grupos confidenciais são diferentes.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa de pelo menos um grupo. Veja [Criando Grupos](./creating-groups.md).
- Para abrir a lista completa de Grupos, você precisa de **Editar Grupos**, **Ver Membros do Grupo** ou **Ver Pessoas** (ou **Ver Nomes das Pessoas Apenas** junto com **Ver Presença** ou **Editar Presença**). Líderes de grupo sem essas permissões abrem os seus grupos em **Meus Grupos** no [Painel](../dashboard.md#my-tasks-and-my-groups). Veja [Funções e Permissões](../people/roles-permissions.md).

</div>

## Abrindo um grupo

Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin), expanda **Pessoas**, clique em **Grupos** e clique no nome do grupo. Os grupos também se abrem a partir de **Meus Grupos** no Painel, da seção **Grupos** do perfil de uma pessoa, da lista de **Salas** na página [Presença](../attendance/index.md) e da tabela de [Saúde dos Grupos](./groups-health.md). Cada grupo tem um endereço na web no formato **/groups/** seguido do seu ID, então você pode salvar um grupo nos favoritos.

## Detalhes do grupo

A coluna da esquerda mostra a identidade do grupo:

- A **foto** do grupo (ou um ícone genérico de grupo, quando nenhuma foi definida), o **nome** do grupo e a sua **categoria**. Uma equipe de serviço mostra **Equipe** aqui, no lugar de uma categoria.
- O **Horário de encontro** em destaque e o **Local de encontro** abaixo dele, quando estiverem preenchidos.
- A **descrição** do grupo, mostrada como texto simples.
- Uma linha de chips de situação, cada um com um visto verde quando a configuração está ativada e um X cinza quando está desativada: **Registrar presença**, **Imprimir crachá**, **Retirada pelos pais**, **Discussões** e **Avisos**. Os estados desativados continuam visíveis, para que você perceba de relance que um feed de chat ou uma opção de check-in foi desligado.
- As **etiquetas** do grupo, seguidas pelos **horários de culto** aos quais ele está atribuído.

Tudo isso vem das configurações do grupo. Veja [Configurando as opções do grupo](./creating-groups.md#configuring-group-settings) para saber o que cada uma significa e como alterá-la.

## Ações

Abaixo dos detalhes ficam as ações do grupo. O B1 Admin mostra apenas as que as suas permissões permitem:

| Ação | O que faz | Quem vê |
|------|-----------|---------|
| **Editar** | Abre o formulário **Detalhes do grupo**, onde você também pode **Arquivar** ou **Excluir** o grupo. Veja [Configurando as opções do grupo](./creating-groups.md#configuring-group-settings). | **Editar Grupos** |
| **E-mail** | Envia e-mail a todos os membros que têm um endereço de e-mail. Veja [Enviando e-mail aos membros do grupo](./group-members.md#emailing-group-members). | **Editar Membros do Grupo** |
| **Texto** | Envia mensagem de texto a todos os membros com celular que não optaram por sair. Veja [Enviando mensagens de texto aos membros do grupo](./group-members.md#texting-group-members). | **Enviar Mensagens de Texto**, e somente depois que um [provedor de mensagens de texto](../settings/church-settings.md#texting) estiver conectado |
| **Notificar** | Envia uma notificação push aos membros que usam o aplicativo B1.church. Veja [Enviando notificações push aos membros do grupo](./group-members.md#sending-push-notifications-to-group-members). | **Editar Membros do Grupo** |
| **Compartilhar** | Mostra um link e um código QR para a página do grupo no seu site B1.church. Veja [Compartilhando um link do grupo](./creating-groups.md#sharing-a-group-link). | Todos, para grupos comuns que não são confidenciais nem arquivados |
| **Duplicar** | Copia as configurações do grupo para um novo grupo. Veja [Duplicando um grupo](./creating-groups.md#duplicating-a-group). | **Editar Grupos** |

Enquanto você edita o grupo, os botões de ação ficam ocultos até que você salve ou cancele.

## Seções

O lado direito da página tem um pequeno resumo para cada área. Cada resumo termina com um link como **Todos os membros**, que abre a visão completa no mesmo lugar; clique no link **Voltar para** com o nome do grupo no topo para retornar aos resumos. (A barra de endereço muda conforme você navega entre as visões, então você pode salvar ou compartilhar um link direto para a lista de membros ou as sessões de um grupo.)

### Membros

Mostra até seis nomes de membros como chips, com **Líder** depois do nome de cada líder, seguidos de uma contagem de membros e líderes e, quando há pessoas aguardando para entrar, quantas solicitações estão pendentes (por exemplo, "2 pendentes"). Os nomes são links para os registros das pessoas, se você puder vê-las. Clique em **Todos os membros** para abrir a lista de membros, onde você adiciona e remove membros, designa líderes, aprova solicitações de entrada, envia mensagens, imprime e exporta. Veja [Membros do grupo](./group-members.md) e [Solicitações de entrada em grupos](./group-join-requests.md).

Você precisa de **Ver Membros do Grupo**, **Ver Presença** ou **Editar Presença** para ver os nomes; caso contrário, só aparece o link **Todos os membros**.

### Sessões {#sessions}

Para grupos que acompanham a presença, mostra a data da sessão mais recente ("Última 3 de mar. de 2026") e quantas sessões o grupo tem. Clique em **Todas as sessões** para abrir a lista de sessões e registrar a presença. Veja [Registrando a presença](../attendance/recording-attendance.md).

Se **Registrar presença** estiver desativado, a seção diz "Ative o registro de presença para registrar sessões e check-ins deste grupo." Quem tem **Editar Grupos** pode clicar em **Ativar presença** ali mesmo para ativá-lo, sem abrir as configurações do grupo. Veja [Ativando o registro de presença a partir da página do grupo](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Calendário

Mostra o título e a data do próximo evento do grupo (rotulado como **Próximo**), ou do evento mais recente (**Último**) quando nada está agendado. Clique em **Todos os eventos** para ver os eventos do grupo e adicionar uma temporada de encontros de uma só vez. Veja [Calendário do grupo](./group-calendar.md).

### Formulários vinculados {#linked-forms}

Aparece somente quando pelo menos um formulário avulso está [vinculado ao grupo](../forms/creating-forms.md#linking-a-form-to-a-group), e somente para os líderes do grupo e para quem tem **Administrar Formulários**. Cada formulário mostra **Aberto** ou **Fechado**. Os administradores de formulários podem clicar em um formulário para abri-lo, ou em **Todos os formulários** para ir à página Formulários. Veja [Formulários vinculados](./group-members.md#linked-forms).

### Anotações do líder

Aparece somente se você for líder deste grupo. Mostra a anotação mais recente e quantas existem; clique em **Todas as anotações** para ler e escrever anotações que somente os líderes do grupo podem ver. Veja [Anotações do líder](./group-members.md#leader-notes).

### Saúde {#health}

Mostra "12 membros · 3 entraram · 1 saiu em 90 dias". Clique em **Ver saúde** para os gráficos de participação, presença, idade e gênero do grupo. Veja [A saúde de um grupo](./groups-health.md#one-groups-health). Esta seção precisa de **Ver Membros do Grupo**.

## Equipes de serviço e ministérios

As equipes de serviço e os ministérios da área [Servindo](../serving/index.md) são guardados como grupos e se abrem na mesma página, mas não têm os resumos:

- Uma **equipe** abre diretamente na sua lista de membros, seguida de um cartão de **Datas de bloqueio**, onde a equipe com **Editar Planos** registra as datas em que os voluntários não podem servir. Veja [Datas de bloqueio](../serving/plans.md#block-out-dates). A coluna de identidade mostra **Equipe** no lugar de uma categoria, e somente o **Local de encontro** (sem horário, descrição ou chips de situação). Editar uma equipe oferece apenas o **Nome do grupo** e o **Local de encontro**.
- Um **ministério** abre diretamente na sua lista de membros.

Equipes e ministérios não têm seções de Sessões, Calendário ou Saúde, e não aparecem na página principal de Grupos; gerencie-os em **Servindo**.

## Grupos confidenciais

Um grupo marcado como **Grupo confidencial** fica fora da lista de Grupos, e a sua página redireciona para o Painel para quem não é membro, a menos que tenha **Ver Membros do Grupo**, **Editar Grupos** ou **Ver Pessoas**. Os membros do grupo sempre podem abri-lo. Veja [Configurando as opções do grupo](./creating-groups.md#configuring-group-settings).

## Quem pode fazer o quê {#who-can-do-what}

| Para fazer isto | Você precisa de |
|-----------------|-----------------|
| Abrir a lista de Grupos e as páginas dos grupos | **Editar Grupos**, **Ver Membros do Grupo** ou **Ver Pessoas**; ou **Ver Nomes das Pessoas Apenas** com **Ver Presença** ou **Editar Presença**; ou ser membro (para os seus próprios grupos) |
| Adicionar, editar, duplicar, arquivar, restaurar ou excluir um grupo, mostrar grupos arquivados, exportar a lista de grupos e ativar **Ativar presença** | **Editar Grupos** |
| Ver nomes dos membros, a saúde dos grupos, a contagem de solicitações pendentes de um grupo e imprimir listas de chamada | **Ver Membros do Grupo** (os nomes dos membros também aparecem para quem pode registrar presença; líderes podem imprimir a lista do próprio grupo) |
| Adicionar e remover membros, nomear ou remover líderes, aprovar ou recusar solicitações de entrada, enviar e-mail ou notificação ao grupo, enviar uma mensagem no aplicativo aos membros, ver o botão de **solicitações pendentes** na página de Grupos | **Editar Membros do Grupo** |
| Enviar mensagem de texto ao grupo | **Enviar Mensagens de Texto** mais um provedor de mensagens de texto conectado |
| Abrir o perfil de um membro a partir do grupo | **Ver Pessoas** |
| Adicionar sessões e salvar a presença | **Editar Presença** |
| Ver quem compareceu a cada sessão e as contagens de presença | **Ver Presença**, ou liderar o grupo |
| Adicionar eventos do grupo no B1 Admin | **Editar Conteúdo**, ou liderar o grupo |
| Excluir um evento do grupo no B1 Admin | **Editar Conteúdo** |
| Ler e escrever anotações do líder, ver formulários vinculados | Liderar o grupo (formulários vinculados também aparecem para **Administrar Formulários**) |

Os nomes das permissões são os mesmos que aparecem no painel **Editar permissões**. Veja [Configurando permissões](../settings/roles-permissions.md#configuring-permissions).

## Artigos relacionados

- [Criando Grupos](./creating-groups.md) -- configure um grupo e as suas opções
- [Membros do grupo](./group-members.md) -- adicione membros e líderes e comunique-se com o grupo
- [Calendário do grupo](./group-calendar.md) -- agende os encontros do grupo
- [Registrando a presença](../attendance/recording-attendance.md) -- sessões e presença a partir da página do grupo
- [Saúde dos grupos](./groups-health.md) -- tendências de participação e presença
