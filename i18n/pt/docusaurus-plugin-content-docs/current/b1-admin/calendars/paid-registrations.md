---
title: "Inscrições pagas"
description: "Configure inscrições pagas em eventos no B1 Admin: tipos de participante com preço, sinais, complementos, códigos de desconto, pagamento posterior, listas de espera e registro de pagamentos e reembolsos."
---

# Inscrições pagas

<div class="article-intro">

A inscrição em eventos pode ir além de uma simples contagem de pessoas. Você pode definir tipos de participante com preço (como Adulto e Criança) com sinais e faixas etárias opcionais, oferecer complementos opcionais com preços e quantidades próprios, criar códigos de desconto e receber o pagamento no momento da inscrição pelo provedor de contribuições que a sua igreja já utiliza. Os membros podem pagar depois, em dinheiro ou cheque, quando você permitir, e a equipe pode registrar esses pagamentos e emitir reembolsos a partir da lista de participantes. Quando um evento lota, uma lista de espera opcional mantém os membros interessados na fila e os promove automaticamente à medida que surgem vagas.

</div>

## Vídeo de treinamento

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Ative primeiro a inscrição no evento — consulte [Criar calendários](./creating-calendars.md#enabling-event-registration)
- Você precisa da permissão **Editar conteúdo** para abrir as páginas de Inscrições, **Ver inscrições** para ver a lista de participantes e **Editar inscrições** para salvar tipos de participante, seleções e códigos de desconto, adicionar participantes, registrar pagamentos e reembolsos, enviar lembretes de saldo e promover, cancelar, restaurar ou excluir inscrições. Todas as três estão na seção **Conteúdo** de [Funções e permissões](../settings/roles-permissions.md).
- Para receber pagamentos online, a sua igreja precisa ter [contribuições online configuradas](../donations/online-giving-setup.md) (Stripe, PayPal ou Kingdom Funding). Eventos gratuitos não exigem configuração de contribuições. Sem contribuições online, as inscrições pagas continuam funcionando, mas as pessoas pagam diretamente à igreja — consulte [Igrejas sem contribuições online](#churches-without-online-giving).

</div>

## Abrir as configurações de inscrição

1. No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), escolha **Calendários > Inscrições** e clique no seu evento (ou clique no evento no calendário e escolha **Gerenciar inscrições**).
2. Clique em **Editar configurações**. O cartão **Configurações de inscrição** mostra o básico — **Ativar inscrição**, **Capacidade**, **Ativar lista de espera**, **Membros podem cancelar a própria inscrição**, **Permitir pagamento posterior (dinheiro ou cheque)**, **Abertura/Encerramento das inscrições**, **Etiquetas**, **Perguntas da inscrição** e **Mensagem de confirmação** — com um botão **Salvar configurações**.
3. Abaixo do básico há três acordeões: **Tipos de participante**, **Seleções** e **Códigos de desconto**. Cada um tem seu próprio botão **Salvar**, separado de **Salvar configurações**; o B1 avisa se você tentar sair com alterações não salvas neles. Clique em **Voltar para inscrições** para retornar à lista de participantes.

## Copiar a configuração de outro evento {#copying-setup-from-another-event}

Se você realiza novamente o mesmo tipo de evento (um retiro anual ou a VBS de todo verão), copie a configuração dele em vez de digitar todos os preços de novo.

1. Abra a página de inscrição do novo evento e clique em **Editar configurações**.
2. Clique em **Copiar configuração de outro evento** no topo do cartão **Configurações de inscrição**. O botão fica desabilitado enquanto você tiver alterações não salvas; salve-as ou descarte-as primeiro.
3. Escolha o evento em **Copiar de**. A lista mostra todos os outros eventos com inscrição ativada, do mais recente para o mais antigo, cada um com sua data. Se não houver nenhum, a caixa de diálogo diz "Nenhum outro evento tem inscrição ativada."
4. Clique em **Copiar configuração**. Uma mensagem confirma "Configuração copiada de" o evento escolhido, e os três acordeões são recarregados com as linhas copiadas.

A cópia traz as configurações **Capacidade**, **Ativar lista de espera**, **Etiquetas** e **Perguntas da inscrição**, além de todos os tipos de participante (com preço, sinal, capacidade e faixa etária), seleções e códigos de desconto. As inscrições nunca são copiadas. Se este evento já tiver um tipo de participante ou seleção com o mesmo nome, ou um código de desconto com o mesmo código, o item existente é mantido como está. As datas de abertura e encerramento das inscrições, as opções de pagamento posterior e de autocancelamento e a mensagem de confirmação não são copiadas, então confira-as antes de abrir as inscrições.

## Opções de pagamento e cancelamento {#payment-and-cancellation-options}

Estas configurações no cartão **Configurações de inscrição** controlam como os membros pagam, se podem cancelar online e o que o e-mail de confirmação diz. Clique em **Salvar configurações** depois de alterá-las.

- **Membros podem cancelar a própria inscrição** -- Ativado por padrão. Se você desativar, o link **Cancelar inscrição** deixa de aparecer na página [Minhas inscrições](../../b1-church/events/my-registrations.md) do membro, e ele precisará entrar em contato com a igreja. A equipe ainda pode cancelar qualquer inscrição pela lista de participantes.
- **Permitir pagamento posterior (dinheiro ou cheque)** -- Desativado por padrão. Quando ativado, a etapa de pagamento de um evento pago oferece um botão **Inscrever-se e pagar depois** abaixo do formulário do cartão, com a observação "Ou faça a inscrição agora e pague em dinheiro ou cheque no evento." A inscrição é salva como **pendente**, com o valor total como saldo devedor. Igrejas sem contribuições online sempre permitem o pagamento posterior (consulte [Igrejas sem contribuições online](#churches-without-online-giving)).
- **Mensagem de confirmação** -- Texto simples opcional (até 2.000 caracteres) acrescentado ao e-mail de confirmação da inscrição, como instruções de chegada, o que levar ou um link de reunião. As quebras de linha são mantidas. Pessoas que entram na lista de espera não recebem a mensagem, pois ainda não têm uma vaga. Limpe a caixa para deixar de enviá-la.

## Tipos de participante {#attendee-types}

Os tipos de participante permitem cobrar preços diferentes para diferentes tipos de participantes — e limitar cada um separadamente.

1. Expanda o acordeão **Tipos de participante** e clique em **Adicionar tipo**.
2. Digite um **Nome** (por exemplo, "Adulto", "Criança", "Estudante").
3. Defina um **Preço**. Use 0 para um tipo gratuito.
4. Opcionalmente, defina um **Sinal** para cobrar menos que o preço total na inscrição (consulte [Sinais](#deposits)).
5. Opcionalmente, defina uma **Capacidade** só para este tipo (por exemplo, apenas 20 vagas de Criança). Deixe em branco para não ter limite por tipo.
6. Opcionalmente, defina a **Idade mínima** e a **Idade máxima**. As idades são em anos e inclusivas, então um tipo Criança de 0 a 12 anos inclui quem tem 12 anos. Quando um membro faz check-in de alguém da família cuja data de nascimento se encaixa na faixa etária de um tipo, a página de inscrição seleciona esse tipo para a pessoa. Ela ainda pode escolher outro tipo.
7. Opcionalmente, defina a **Ordem** para controlar a ordem em que os tipos são listados.
8. Clique em **Salvar**.

Para remover um tipo salvo, clique no ícone de exclusão e confirme "Remover este item? Esta ação não pode ser desfeita."; ele é removido imediatamente. Seleções e códigos de desconto são removidos da mesma forma. Salvar tipos de participante, seleções e códigos de desconto exige a permissão **Editar inscrições**.

Durante a inscrição, cada participante escolhe um tipo; tipos esgotados aparecem como **Esgotado** e não podem ser selecionados. A lista de participantes mostra o tipo de cada um e as contagens acumuladas por tipo.

### Sinais {#deposits}

Um sinal permite que as pessoas reservem uma vaga pagando parte do valor e quitem o restante depois. Informe-o na caixa **Sinal** do tipo. Ele deve ser maior que 0 e no máximo igual ao preço; o B1 mostra "Maior que 0, até o preço" e não salva um tipo com sinal inválido.

Quando alguém paga online na inscrição, cada participante daquele tipo é cobrado pelo valor do sinal em vez do preço total. As seleções continuam sendo cobradas integralmente, e o valor cobrado nunca é maior que o total após qualquer código de desconto. A etapa de pagamento mostra **Devido hoje** e **Saldo devedor depois** abaixo do total do pedido, para que o inscrito saiba o que deve. O restante permanece na inscrição como saldo devedor, que o membro pode pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md) com **Concluir pagamento**, ou que você pode registrar quando a pessoa pagar presencialmente (consulte [Registrar pagamentos e reembolsos](#recording-payments-and-refunds)).

Um sinal igual ao preço cobra o preço total. Se o inscrito escolher **Inscrever-se e pagar depois**, nada é cobrado na inscrição e o valor total fica devido.

## Seleções

As seleções são complementos opcionais com preço — camisetas, planos de refeição, upgrades de atividades.

1. Expanda o acordeão **Seleções** e clique em **Adicionar seleção**.
2. Digite um **Nome**, uma **Descrição** opcional e um **Preço** (0 aparece como "Grátis").
3. Opcionalmente, defina uma **Capacidade** (total disponível entre todas as inscrições) e uma **Qtd. máxima** (a maior quantidade que uma inscrição pode pedir).
4. Clique em **Salvar**.

Os inscritos escolhem as quantidades durante a inscrição, e os totais contam para a capacidade, para que você nunca venda além do limite.

## Códigos de desconto

1. Expanda o acordeão **Códigos de desconto** e clique em **Adicionar código de desconto**.
2. Digite o **Código** que os inscritos vão digitar.
3. Escolha o **Tipo** — **Percentual** ou **Valor fixo** — e o **Valor**.
4. Opcionalmente, limite o código com uma **Data de início** / **Data de término**, um **Mín. de membros** (número mínimo de participantes na inscrição) e um **Máx. de usos**.
5. Clique em **Salvar**.

Cada código mostra uma contagem de **Usos**, para que você veja quantas vezes ele foi utilizado. Os inscritos recebem retorno imediato ao aplicar um código — incluindo mensagens claras quando um código expirou, ainda não começou ou exige mais participantes.

## Lista de espera {#waitlist}

Ative **Ativar lista de espera** no cartão Configurações de inscrição. Quando o evento não tem espaço para todos em uma nova inscrição:

- Os novos inscritos recebem uma vaga na lista de espera em vez de serem recusados. Eles completam a mesma inscrição (o pagamento é pulado enquanto estiverem na lista de espera).
- Quando alguém cancela, a inscrição que está esperando há mais tempo e cabe nas vagas abertas é **promovida automaticamente** e recebe um e-mail informando que surgiu uma vaga. Se a pessoa tiver saldo devedor, o e-mail a direciona para [Minhas inscrições](../../b1-church/events/my-registrations.md) no site B1 da sua igreja, onde ela pode concluir o pagamento.
- Você pode promover alguém manualmente a qualquer momento com a ação **Promover** em uma linha da lista de espera — útil depois de aumentar a capacidade do evento.

:::info
Inscrições promovidas permanecem *pendentes* até que qualquer saldo seja pago; o pagamento (ou a ausência de valor a pagar) as confirma.
:::

## A lista de participantes {#the-registration-roster}

Esta seção trata do lado financeiro da lista de participantes. Para a página de listagem, as colunas da lista, os filtros, **Adicionar participante**, **Exportar CSV** e as ações de cancelar, restaurar, promover e excluir por completo, consulte [Gerenciar inscrições](./managing-registrations.md).

Abra um evento na página Inscrições para ver todas as inscrições. O título do cartão mostra quantas inscrições ocupam uma vaga (por exemplo, *Inscrições (18)*). Só contam as inscrições pendentes e confirmadas; quando há pessoas na lista de espera, o título acrescenta a contagem (por exemplo, *· 3 na lista de espera*), e a mesma contagem aparece abaixo da barra de capacidade. O número maior acima da barra de capacidade conta **pessoas** -- todas as pessoas de cada inscrição pendente ou confirmada -- então uma família de quatro conta como quatro. A capacidade limita pessoas, então este é o número a comparar com ela. A tabela mostra **Nome**, **Membros**, **Tipo** (o tipo de cada participante), **Pago / Total** (com um alerta de saldo quando ainda há valor devido), **Status** e **Data**, além de chips de contagem por tipo acima da tabela.

- Clique no ícone de detalhes de uma linha para abrir a caixa de diálogo **Detalhes da inscrição** — membros com seus tipos, seleções com quantidades e preços, pago/saldo, uma tabela de **Pagamentos** listando cada pagamento e reembolso (**Valor**, **Método**, **Tipo**, **Data**) e as respostas do inscrito quando o evento tem perguntas. Reembolsos aparecem como valores negativos, e "Nenhum pagamento registrado." aparece até que haja algum.
- **Exportar CSV** baixa a lista com colunas de membros, tipos de participante, seleções, pago/total/saldo, status e uma coluna por pergunta da inscrição. Se você tiver filtros ativados, somente as inscrições visíveis para você são exportadas.
- **Adicionar participante** registra uma inscrição feita offline ou por telefone para qualquer pessoa da sua igreja. Escolha a pessoa e, em um evento pago, o tipo de participante dela. O cartão dela não é cobrado: uma inscrição paga é salva como **pendente**, com o valor total como saldo devedor. Se a sua igreja tiver contribuições online, a pessoa pode pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md); caso contrário, receba o valor presencialmente e [registre o pagamento](#recording-payments-and-refunds). Você precisa da permissão **Editar inscrições** para adicionar participantes. Uma pessoa que já esteja em outra inscrição ativa do evento não pode ser adicionada novamente.
- **Enviar lembrete de saldo** aparece quando alguém deve dinheiro (consulte [Enviar lembretes de saldo](#sending-balance-reminders)).

### Filtrar a lista

Os chips de filtro acima da tabela restringem a lista. Clique em um chip para ativá-lo e clique novamente para desativá-lo; você pode combiná-los.

- **Confirmadas**, **Pendentes**, **Na lista de espera** e **Canceladas** -- Mostram um status. Um chip só aparece quando pelo menos uma inscrição tem esse status.
- Um chip por tipo de participante -- Exibido quando o evento tem mais de um tipo. Mostra inscrições com pelo menos um participante desse tipo.
- **Saldo devedor** -- Mostra inscrições que ainda devem dinheiro.
- **Somente perguntas sem resposta** -- Exibido quando o evento tem Perguntas da inscrição. Mostra inscrições sem nenhuma resposta ainda.

Se nada corresponder, a lista diz "Nenhuma inscrição corresponde a estes filtros."

### Editar uma inscrição {#editing-a-registration}

1. Clique no ícone de detalhes da linha para abrir **Detalhes da inscrição** e depois clique em **Editar**. (Inscrições canceladas não podem ser editadas.)
2. Altere o nome, o sobrenome ou o **Tipo** de cada pessoa (cada tipo mostra seu preço; **Sem tipo** também é oferecido). Clique no ícone de remoção para retirar alguém, ou clique em **Adicionar pessoa** e pesquise alguém da sua igreja para incluí-lo — pessoas já presentes na inscrição ficam fora da pesquisa. Cada pessoa precisa de nome e sobrenome.
3. Se o evento tiver seleções, altere a **Qtd.** de cada uma, até a **Qtd. máxima** da seleção.
4. Clique em **Salvar**.

O total é recalculado ao salvar, mas nada é cobrado nem reembolsado. Se o novo total deixar um saldo, o membro pode pagá-lo em Minhas inscrições ou você pode registrar um pagamento. Se o total cair abaixo do que já foi pago, registre um reembolso pela diferença. A capacidade de tipos e seleções continua valendo, então o B1 avisa se um tipo ou seleção escolhido estiver lotado.

### Cancelar, restaurar e excluir

Os ícones no final de cada linha (passe o cursor para ver os nomes) incluem:

- **Cancelar inscrição** -- Marca a inscrição como cancelada após a sua confirmação. O inscrito recebe um e-mail informando o cancelamento, a vaga é liberada e, se o evento tiver lista de espera, o próximo da fila é promovido automaticamente. Os pagamentos permanecem registrados.
- **Restaurar** -- Aparece no lugar de Cancelar em uma inscrição cancelada. Ela volta a ser **Pendente** se ainda tiver saldo devedor, ou **Confirmada** se não tiver. A restauração é recusada, com uma mensagem, se o evento estiver lotado, se algum de seus tipos de participante estiver lotado, se o código de desconto não tiver mais usos disponíveis ou se a pessoa já se inscreveu novamente em outra inscrição.
- **Excluir** -- Remove a inscrição permanentemente após a confirmação. Uma inscrição com qualquer pagamento não pode ser excluída: o B1 mostra "Esta inscrição tem pagamentos, então não pode ser excluída. Cancele-a para manter os registros de pagamento."

## Registrar pagamentos e reembolsos {#recording-payments-and-refunds}

Quando alguém paga em dinheiro ou cheque, ou quando você precisa devolver dinheiro, registre na caixa de diálogo **Detalhes da inscrição** para que a lista e o saldo do membro fiquem corretos. Você precisa da permissão **Editar inscrições** para ver esses botões.

### Registrar um pagamento em dinheiro ou cheque

1. Na lista, clique no ícone de detalhes da linha para abrir **Detalhes da inscrição**.
2. Clique em **Registrar pagamento**. O botão só aparece quando a inscrição tem saldo devedor e não está cancelada nem na lista de espera.
3. Digite o **Valor**. Ele começa com o saldo total e não pode ser maior que o saldo devedor.
4. Escolha o **Método**: **Dinheiro**, **Cheque** ou **Outro**. Para cheque, você pode informar o **Número do cheque**.
5. Clique em **Registrar pagamento**.

O pagamento aparece na tabela **Pagamentos** e o saldo diminui. Uma inscrição **pendente** torna-se **confirmada** assim que é paga integralmente.

### Reembolsar um pagamento online

Cada pagamento com cartão online na tabela **Pagamentos** tem um botão **Reembolsar**.

1. Clique em **Reembolsar** no pagamento.
2. Na caixa de diálogo **Reembolsar pagamento**, digite o **Valor**. Você pode reembolsar todo o pagamento ou parte dele, até o que ainda não foi reembolsado.
3. Clique em **Reembolsar**.

O reembolso volta para o cartão ou conta bancária original, pelo seu gateway de pagamento, e não pode ser desfeito. Se o gateway recusar, nada é registrado e o B1 mostra o erro.

### Registrar um reembolso em dinheiro ou cheque

Use **Registrar reembolso** quando devolver dinheiro fora do seu gateway de pagamento (por exemplo, dinheiro na porta ou um cheque da igreja).

1. Em **Detalhes da inscrição**, clique em **Registrar reembolso**. O botão aparece assim que a inscrição tiver algum valor pago.
2. Digite o **Valor** (o campo começa em branco; a caixa de diálogo mostra **Até** o valor pago), escolha o **Método** e informe um **Número do cheque** para cheques.
3. Clique em **Registrar reembolso**.

:::info
Um reembolso reduz o valor pago; a menos que você também reduza o total da inscrição, o saldo devedor sobe pelo valor reembolsado. Reembolsos nunca alteram o status de uma inscrição: cancele a inscrição separadamente se a pessoa não for comparecer.
:::

## Enviar lembretes de saldo {#sending-balance-reminders}

Quando os inscritos ainda devem dinheiro, um botão **Enviar lembrete de saldo** aparece acima da lista.

1. Clique em **Enviar lembrete de saldo**.
2. Confirme o aviso, que informa quantos inscritos receberão um e-mail.

Cada inscrito pendente ou confirmado que deve dinheiro recebe um e-mail com o evento, o total, o que já foi pago e o saldo devedor, além de um link para pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md). Inscrições na lista de espera e canceladas são ignoradas, e pessoas sem endereço de e-mail não podem ser alcançadas. Uma mensagem mostra quantos lembretes foram enviados. O B1 não registra lembretes anteriores, então cada clique envia um e-mail para todos que ainda devem.

## Como funciona o pagamento

Os pagamentos passam pelo mesmo gateway de contribuições que a sua igreja já usa para as doações — os dados do cartão vão direto para o provedor e nunca passam pelos servidores do B1. Os preços são sempre calculados no servidor, a partir dos tipos, seleções e códigos de desconto configurados, então um inscrito não consegue alterar o total. Membros conectados podem pagar com um cartão salvo. Visitantes digitam o cartão no checkout e precisam marcar a caixa **Não sou um robô** antes de pagar.

### Igrejas sem contribuições online {#churches-without-online-giving}

Se a sua igreja não tiver um provedor de contribuições configurado, eventos pagos ainda podem receber inscrições. A etapa de pagamento informa aos inscritos que o pagamento online não está disponível e que eles podem pagar diretamente à igreja, e um botão **Inscrever-se e pagar depois** salva a inscrição. Ela é salva como **pendente**, com o valor total como saldo devedor, e aparece na lista com um alerta de saldo. Quando a pessoa pagar, use **Registrar pagamento** na caixa de diálogo Detalhes da inscrição (consulte [Registrar pagamentos e reembolsos](#recording-payments-and-refunds)); quando o saldo for pago integralmente, a inscrição é confirmada.

## Artigos relacionados

- [Criar calendários](./creating-calendars.md#enabling-event-registration) — ativar a inscrição e as configurações básicas
- [Gerenciar inscrições](./managing-registrations.md) — a lista de inscrições, as colunas da lista, filtros, exportações e ações nas linhas
- [Configuração de contribuições online](../donations/online-giving-setup.md) — configurar o gateway de pagamento usado no checkout
- [Inscrever-se em eventos](../../b1-church/events/registering.md) — o que os membros veem ao se inscrever
- [Minhas inscrições](../../b1-church/events/my-registrations.md) — como os membros pagam saldos, respondem perguntas e editam ou cancelam inscrições
