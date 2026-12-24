---
title: "Gerenciando inscrições"
description: "Use as páginas de Inscrições no B1 Admin para encontrar eventos com inscrições abertas, ler a lista de inscritos, filtrá-la, adicionar participantes, ver respostas, exportar um CSV, compartilhar o link do evento e cancelar, restaurar, promover ou excluir inscrições."
---

# Gerenciando inscrições

<div class="article-intro">

Depois que as inscrições são ativadas para um evento, as páginas de **Inscrições** no B1 Admin são onde você acompanha as inscrições que chegam e trabalha a lista de inscritos. A página de listagem mostra todos os eventos que aceitam inscrições, com o quanto cada um está cheio; a própria página do evento mostra cada inscrição com as pessoas, os tipos de participante, os pagamentos e o status, além das ações de que você precisa no dia do evento e nas semanas anteriores.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Ative as inscrições em pelo menos um evento -- veja [Ativando inscrições em eventos](./creating-calendars.md#enabling-event-registration)
- Você precisa de **Ver inscrições** para abrir as páginas de Inscrições e ver a lista de inscritos. Para alterar qualquer coisa nela (adicionar participantes, cancelar, restaurar, promover, excluir, registrar pagamentos, enviar lembretes de saldo ou editar tipos de participante, seleções e códigos de desconto), você também precisa de **Editar inscrições**. **Editar conteúdo** também abre as páginas e é o que permite alterar as configurações de inscrição de um evento, mas não mostra a lista de inscritos por si só. As três estão na seção **Conteúdo** de [Funções e permissões](../settings/roles-permissions.md). Um líder do grupo do evento pode ler a lista de inscritos sem **Ver inscrições**.

</div>

## A lista de inscrições

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Calendários** e clique em **Inscrições** (ou acesse **/registrations**).
2. A página **Inscrições em eventos** lista cada evento com inscrições ativadas, em uma tabela com as colunas **Evento**, **Data**, **Inscrições** e **Etiquetas**. A coluna **Inscrições** mostra quantas pessoas estão inscritas, ou uma barra `pessoas / capacidade` quando o evento tem uma **Capacidade**; a barra fica vermelha ao atingir ou ultrapassar a capacidade.
3. Clique em **Próximos** (o padrão, do mais próximo para o mais distante) ou em **Anteriores** (do mais recente para o mais antigo) para trocar de lista. Um evento passa para **Anteriores** depois de terminar; um evento recorrente continua em **Próximos** enquanto tiver outra data pela frente. A linha acima da tabela informa quantos eventos são mostrados.
4. Digite em **Pesquisar eventos** para filtrar por título ou etiqueta, e clique em **Limpar** para redefinir.
5. Clique no nome de um evento para abrir a página de inscrições dele.

O botão **Ativar inscrições** no topo (e o link **Calendários** ao lado dele) leva você aos seus calendários, pois as inscrições são ativadas no próprio evento: clique no evento em um calendário e escolha **Gerenciar inscrições**. Se nenhum evento tiver inscrições ainda, a página diz "Nenhum evento tem inscrições ativadas ainda." com o mesmo atalho.

## A página de inscrições do evento

A página do evento (**/registrations/** seguido do id do evento) tem duas áreas.

A **coluna da esquerda** mostra o título e a data do evento e estes controles:

- **Editar configurações** -- Abre o cartão **Configurações de inscrição** no lugar da lista de inscritos. É aqui que você ativa ou desativa as inscrições e define capacidade, datas, perguntas e preços; veja [Ativando inscrições em eventos](./creating-calendars.md#enabling-event-registration) e [Inscrições pagas](./paid-registrations.md). Clique em **Inscrições** (ou no link de voltar) para retornar à lista de inscritos.
- **Inscrições em eventos** -- Volta à página de listagem.
- Um contador de **pessoas inscritas**: o responsável pela inscrição mais todas as pessoas de cada inscrição pendente ou confirmada, de modo que uma família de quatro conta como quatro. Com uma **Capacidade**, ele mostra `pessoas / capacidade` com uma barra de progresso que fica vermelha quando lotada. Se alguém estiver na lista de espera, uma linha mostra a contagem, por exemplo *3 na lista de espera*.
- As **Etiquetas** do evento, quando ele tem alguma.
- A seção **Lembretes** do evento, onde você pode configurar e enviar [lembretes do evento](./event-reminders.md) sem abrir o editor do evento.

A **área principal** é o cartão **Inscrições**. Seu título conta as **inscrições**, por exemplo *Inscrições (18)*. Uma inscrição pode incluir várias pessoas, então compare o contador de **pessoas inscritas** com a capacidade. Só contam as inscrições pendentes e confirmadas; quando há inscrições na lista de espera, o título acrescenta *· 3 na lista de espera*.

## Lendo a lista de inscritos

Cada linha é uma inscrição:

| Coluna | Significado |
|--------|-------------|
| **Nome** | Todas as pessoas da inscrição, separadas por vírgulas. Uma inscrição cujas pessoas não puderam ser carregadas mostra **Desconhecido**. |
| **Membros** | Quantas pessoas estão na inscrição. |
| **Tipo** | Os [tipos de participante](./paid-registrations.md#attendee-types) das pessoas da inscrição, se o evento os usa. |
| **Pago / Total** | Em eventos pagos, o que já foi pago em relação ao total, com o saldo em aberto em um selo de alerta quando ainda há dinheiro a receber. |
| **Status** | **Confirmada**, **Pendente** (reserva uma vaga, mas ainda deve o pagamento), **Na lista de espera** ou **Cancelada**. Uma inscrição na lista de espera também mostra a posição na fila, por exemplo *#2*. |
| **Data** | O dia em que a inscrição foi feita. |

Se você vir "Você não tem permissão para ver quem se inscreveu.", peça a um administrador a permissão para ver as inscrições; veja [Funções e Permissões](../settings/roles-permissions.md).

Quando o evento tem tipos de participante, etiquetas acima da tabela mostram quantos participantes ativos têm cada tipo, por exemplo *Adulto: 14* e *Criança: 9*.

### Filtrando

Digite em **Pesquisar nomes** para encontrar uma pessoa na lista de inscritos. Etiquetas de filtro acima da tabela reduzem a lista. Clique em uma etiqueta para ativá-la e clique de novo para desativá-la; você pode combinar várias.

- **Confirmada**, **Pendente**, **Na lista de espera** e **Cancelada** -- Mostram um status. Uma etiqueta aparece somente quando ao menos uma inscrição tem esse status.
- Uma etiqueta por tipo de participante -- Exibida quando o evento tem mais de um tipo. Mostra as inscrições com pelo menos um participante desse tipo.
- **Saldo devido** -- Mostra as inscrições que ainda devem dinheiro. Exibida somente quando alguém deve.
- **Somente perguntas sem resposta** -- Exibida quando o evento tem **Perguntas de inscrição**. Mostra as inscrições que ainda não responderam.

Se nada corresponder, a lista diz "Nenhuma inscrição corresponde a estes filtros."

## Ações da lista

Os botões no topo do cartão **Inscrições**:

- **Enviar lembrete de saldo** -- Aparece quando alguém deve dinheiro. Envia um e-mail a cada inscrito pendente ou confirmado com saldo. Veja [Enviando lembretes de saldo](./paid-registrations.md#sending-balance-reminders).
- **Adicionar participante** -- Inscreve alguém que se inscreveu por fora do sistema ou por telefone. Em um evento com tipos de participante, escolha antes o **Tipo** (a página diz "Selecione um tipo de participante para continuar." até que você faça isso), depois pesquise a pessoa e clique nela. A inscrição é salva na hora: em eventos gratuitos, como **Confirmada**; em eventos pagos, como **Pendente**, com o valor total como saldo devido (nada é cobrado). Se o evento estiver lotado, a pessoa fica **Na lista de espera** quando o evento tem lista de espera (e recebe um e-mail sobre isso); caso contrário, você vê "Este evento está com a capacidade esgotada. Não há vaga para todos nesta inscrição." Uma pessoa que já está em outra inscrição ativa do evento não pode ser adicionada de novo.
- **Compartilhar** -- Abre o link público e o QR code do evento para que pessoas fora da sua base possam se inscrever. Veja [Compartilhando o link de um evento](./creating-calendars.md#sharing-an-event-link).
- **Exportar CSV** -- Baixa um arquivo chamado `registrations-` seguido do título do evento. Cada linha tem **Nome**, **Membros**, **Tipos de participante**, **Seleções** (com quantidades), **Pago**, **Total**, **Saldo**, **Status**, **Data** e uma coluna por pergunta de inscrição. Somente as inscrições atualmente exibidas são exportadas, então defina os filtros antes. Convidados que se inscreveram sem um registro de pessoa aparecem como **Convidado**.

Os ícones no fim de cada linha (passe o cursor para ver os nomes):

- **Detalhes da inscrição** -- Abre uma janela com as pessoas da inscrição e seus tipos, as seleções com quantidades e preços, **Pago** e **Saldo**, uma tabela de **Pagamentos** e as respostas do responsável quando o evento tem perguntas. Daqui você pode **Editar** a inscrição, **Registrar pagamento**, **Registrar reembolso** ou **Reembolsar** um pagamento online -- veja [Editando uma inscrição](./paid-registrations.md#editing-a-registration) e [Registrando pagamentos e reembolsos](./paid-registrations.md#recording-payments-and-refunds).
- **Ver respostas** -- Aparece quando o evento tem **Perguntas de inscrição** e esta inscrição as respondeu. Abre o formulário enviado.
- **Promover** -- Aparece nas linhas da lista de espera. Confirme "Promover esta pessoa da lista de espera para confirmada?" para dar a ela uma vaga. A pessoa recebe um e-mail avisando que uma vaga abriu; se ela ainda deve pagamento, continua **Pendente** até que seja paga. Se não houver espaço para todos na inscrição, você vê "Nenhuma vaga disponível para promover" -- aumente a **Capacidade** primeiro.
- **Cancelar inscrição** -- Pergunta "Cancelar esta inscrição?" e a marca como **Cancelada**. O inscrito recebe um e-mail de cancelamento, as vagas são liberadas e, se o evento tiver lista de espera, as próximas inscrições que couberem são promovidas automaticamente. Os pagamentos continuam registrados.
- **Restaurar** -- Aparece no lugar de Cancelar em uma linha cancelada. A inscrição volta a **Pendente**, se ainda deve dinheiro, ou a **Confirmada**, se não deve. O B1 recusa, com uma mensagem, quando o evento não tem mais espaço para todos nela, um tipo de participante dela está esgotado, o código de desconto não tem mais usos ou a pessoa se inscreveu de novo em outra inscrição desde então.
- **Excluir** -- Pergunta "Excluir esta inscrição permanentemente?" e a remove de vez. Uma inscrição com pagamentos não pode ser excluída: o B1 mostra "Esta inscrição tem pagamentos, então não pode ser excluída. Cancele-a para manter os registros de pagamento." Excluir também libera uma vaga para a lista de espera.

:::tip
No dia do evento, filtre por **Confirmada** e **Pendente** e use **Exportar CSV** para uma lista de check-in, ou mantenha esta página aberta e use **Adicionar participante** para quem chega na hora.
:::

## Artigos relacionados

- [Ativando inscrições em eventos](./creating-calendars.md#enabling-event-registration) -- ative as inscrições e defina capacidade, datas, perguntas e a mensagem de confirmação
- [Inscrições pagas](./paid-registrations.md) -- tipos de participante, seleções, códigos de desconto, pagamentos, reembolsos e lembretes de saldo
- [Lembretes do evento](./event-reminders.md) -- lembre os inscritos antes do evento
- [Inscrevendo-se em eventos](../../b1-church/events/registering.md) -- o que os membros veem ao se inscrever
- [Minhas inscrições](../../b1-church/events/my-registrations.md) -- como os membros pagam saldos e cancelam
