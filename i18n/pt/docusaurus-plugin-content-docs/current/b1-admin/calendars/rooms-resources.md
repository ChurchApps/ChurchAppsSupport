---
title: "Salas, Recursos e Agendamento"
description: "Configure salas, equipamentos, bloqueios e modelos de evento no B1 Admin para que os grupos possam solicitar reservas e você possa aprová-las, evitando agendamentos duplicados."
---

# Salas, Recursos e Agendamento

<div class="article-intro">

Salas e Recursos permitem controlar os espaços e equipamentos reserváveis da sua igreja. Quando um grupo ou equipe quer usar uma sala ou pegar emprestado um recurso para um evento, pode solicitá-lo pelo B1 -- e você pode aprovar ou recusar essas solicitações para evitar agendamentos duplicados.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Editar Conteúdo**
- Configure os [grupos](../groups/creating-groups.md) cujos membros vão enviar solicitações de reserva

</div>

## Abrindo Salas e Recursos {#opening-rooms--resources}

No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Calendários** e clique em **Salas e Recursos** (ou acesse **/calendars/rooms**). A página tem quatro abas: **Salas**, **Recursos**, **Bloqueios** e **Modelos**. O botão de adicionar no topo da página muda conforme a aba selecionada (**Adicionar Sala**, **Adicionar Recurso**, **Adicionar Bloqueio** ou **Adicionar Modelo**), e uma caixa **Localizar** filtra a lista atual: salas e recursos pelo nome ou pela categoria, bloqueios pelo que eles se aplicam ou pelo motivo, e modelos pelo nome do modelo ou pelo título do evento. Uma linha como *3 de 12 salas* mostra quantas correspondem, com um botão **Limpar** para redefinir a busca e qualquer filtro de categoria.

Clicar em **Adicionar** abre o formulário abaixo da lista; clicar em **Editar** em uma linha o abre acima da lista. Todo formulário tem os botões **Salvar** e **Cancelar**, e os itens salvos também têm **Excluir**, que pede confirmação.

## Salas {#rooms}

Salas são espaços físicos que podem ser reservados junto com eventos do calendário -- um santuário, um salão de confraternização, uma sala de aula etc.

### Adicionando uma Sala {#adding-a-room}

1. Na aba **Salas**, clique em **Adicionar Sala** no topo da página.
2. Informe um **Nome da Sala**.
3. Opcionalmente, defina uma **Capacidade** (número máximo de pessoas) e uma **Descrição**. Ambas aparecem ao lado da sala quando as pessoas escolhem salas para um evento. Você também pode escolher ou digitar uma **Categoria** (por exemplo, Santuário, Cozinha ou Som e Vídeo). Salas da mesma categoria ficam agrupadas sob um cabeçalho quando as pessoas escolhem salas para um evento, e a categoria vira um filtro nesta página.
4. Defina um **Grupo de Aprovação** se as reservas precisarem de autorização. As reservas feitas por membros desse grupo são aprovadas automaticamente; as de qualquer outra pessoa ficam **Pendentes** até serem aprovadas na página de [Aprovações](./approvals.md), e os membros do grupo recebem um e-mail sobre as novas solicitações. Deixe em **Não precisa de aprovação** para aprovar todas as reservas automaticamente.
5. Clique em **Salvar**.

A lista de Salas mostra o **Nome da Sala**, a **Categoria**, a **Capacidade** e o **Grupo de Aprovação** de cada sala. Quando alguma sala tem categoria, aparece uma etiqueta de filtro para cada categoria abaixo das abas, com a quantidade de salas, por exemplo *Sala de aula (6)*, das mais usadas para as menos usadas; clique em uma para mostrar apenas as salas dessa categoria e clique nela de novo para mostrar todas. Trocar de aba limpa o filtro de categoria. Salas desativadas exibem um selo **Inativa** ao lado do nome.

### Editando ou Excluindo uma Sala {#editing-or-deleting-a-room}

Passe o cursor sobre uma sala e clique em **Editar**, faça as alterações e clique em **Salvar**. Use **Excluir** para remover uma sala permanentemente. Excluir uma sala também remove as suas solicitações de reserva, que deixam de aparecer na página de [Aprovações](./approvals.md).

Se uma sala ficar fechada por um tempo -- para uma reforma, uma temporada ou sem data prevista de retorno --, desative a chave **Ativo** e clique em **Salvar** em vez de excluí-la. Uma sala inativa mantém os seus dados e todas as reservas anteriores, mas deixa de aparecer nas listas de salas quando alguém agenda um evento ou solicita uma sala. Ative a chave novamente para torná-la reservável outra vez. Um bloqueio é melhor quando a sala está fechada em datas específicas, porque ela continua na lista e avisa sobre as reservas nessas datas.

## Recursos {#resources}

Recursos são itens que podem ser reservados junto com um evento -- equipamentos de áudio e vídeo, projetores, cadeiras, uma van etc.

### Adicionando um Recurso {#adding-a-resource}

1. Clique na aba **Recursos** e depois em **Adicionar Recurso**.
2. Informe um **Nome do Recurso** e, opcionalmente, uma **Descrição** e uma **Categoria**. A categoria agrupa o recurso sob um cabeçalho quando as pessoas escolhem recursos para um evento, da mesma forma que acontece com as salas.
3. Defina a **Quantidade** que você possui (por exemplo, 3 projetores). Por padrão, um evento reserva uma unidade; quando um recurso tem mais de uma unidade, o editor de eventos mostra uma caixa **Quantidade** para que um evento possa reservar várias, e o B1 avisa quando eventos no mesmo horário reservam mais do que você tem disponível.
4. Defina um **Grupo de Aprovação** se alguém precisar autorizar o empréstimo de recursos. Funciona da mesma forma que para as salas.
5. Clique em **Salvar**.

A lista de Recursos mostra **Nome do Recurso**, **Categoria**, **Quantidade** e **Grupo de Aprovação**, com as mesmas etiquetas de categoria das salas. Edite ou exclua um recurso da mesma forma que uma sala. Um recurso também tem uma chave **Ativo**: desative-a para retirá-lo das listas de recursos sem perder os seus dados nem as reservas anteriores.

## Bloqueios {#blockouts}

Os bloqueios impedem que salas ou recursos sejam reservados em determinados horários -- para reformas, períodos reservados ou manutenção.

### Adicionando um Bloqueio {#adding-a-blockout}

1. Clique na aba **Bloqueios** e depois em **Adicionar Bloqueio**.
2. Em **Aplica-se a**, escolha uma sala, um recurso ou **Todas as salas e recursos**.
3. Defina a data/hora de **Início** e de **Término** do bloqueio. O botão **Salvar** fica desativado até que o término seja posterior ao início.
4. Opcionalmente, adicione um **Motivo**. Ele aparece no calendário de [Disponibilidade](./availability.md) como *Bloqueado: motivo* (sem motivo, aparece o nome da sala ou do recurso).
5. Clique em **Salvar**.

A lista de Bloqueios mostra **Aplica-se a**, **Início**, **Término** e **Motivo**. Eventos que reservem uma sala ou recurso bloqueado exibem um aviso de conflito no editor de eventos, e solicitações pendentes para aquele horário exibem um selo **Conflitos** na página de [Aprovações](./approvals.md). Um bloqueio emite um aviso, mas não impede o salvamento.

## Modelos de Evento {#event-templates}

Os modelos permitem salvar uma configuração de evento reutilizável -- título, descrição, duração, salas e recursos -- para que os eventos que você cria com frequência sejam configurados sempre da mesma forma.

### Adicionando um Modelo {#adding-a-template}

1. Clique na aba **Modelos** e depois em **Adicionar Modelo**.
2. Informe um **Nome do Modelo** (exibido ao escolher um modelo).
3. Preencha o **Título do Evento**, a **Descrição do Evento** e a **Duração (minutos)** a serem usados nos novos eventos.
4. Opcionalmente, marque as **Salas** e os **Recursos** a reservar. As duas listas são agrupadas por categoria e mostram somente salas e recursos ativos. Os recursos são reservados uma unidade por vez.
5. Clique em **Salvar**.

A lista de Modelos mostra **Nome do Modelo**, **Título do Evento** e **Duração (minutos)**.

Ao criar um novo evento, escolha o modelo na caixa **Modelo** do editor de eventos para preencher o título, a descrição, as salas e os recursos, e para definir o horário de término com base na duração do modelo (defina primeiro o **Início**; a duração é ignorada em um evento de dia inteiro). Você ainda escolhe o **Grupo** do evento, e pode alterar qualquer coisa que o modelo tenha preenchido antes de salvar. A caixa **Modelo** só aparece quando existe pelo menos um modelo.

## Artigos Relacionados {#related-articles}

- [Calendário de Disponibilidade](./availability.md) — veja todas as reservas de uma vez e reserve salas ou recursos diretamente
- [Aprovações de Calendário](./approvals.md) — aprove ou recuse solicitações de reserva de salas e recursos
- [Criando Calendários](./creating-calendars.md) — configure os calendários de eventos
- [Criando Grupos](../groups/creating-groups.md) — configure os grupos que podem reservar salas e recursos
