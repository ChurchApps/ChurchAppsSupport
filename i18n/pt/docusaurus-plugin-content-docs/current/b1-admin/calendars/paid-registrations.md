---
title: "Inscrições Pagas"
description: "Configure inscrições pagas em eventos no B1 Admin: tipos de participante com preço, sinais, complementos, códigos de desconto, pagamento posterior, listas de espera e registro de pagamentos e reembolsos."
---

# Inscrições Pagas

<div class="article-intro">

A inscrição em eventos pode ir além de uma simples contagem de pessoas. Você pode definir tipos de participante com preço (como Adulto e Criança), com sinais e faixas etárias opcionais, oferecer complementos opcionais com preços e quantidades próprios, criar códigos de desconto e cobrar o pagamento na inscrição pelo provedor de doações que a sua igreja já usa. Os membros podem pagar depois, em dinheiro ou cheque, quando você permitir, e a equipe pode registrar esses pagamentos e emitir reembolsos na lista de inscritos. Quando um evento lota, uma lista de espera opcional mantém os interessados na fila e os promove automaticamente à medida que surgem vagas.

</div>

## Vídeo de treinamento

<YouTube id="eGSZv24Dlzk" title="Inscrições em eventos e eventos pagos no B1" next="Lançando o site da sua igreja no B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de Começar</h4>

- Habilite a inscrição no evento primeiro -- veja [Criando Calendários](./creating-calendars.md#enabling-event-registration)
- Você precisa da permissão **Editar Conteúdo** para abrir as páginas de Inscrições, **Ver Inscrições** para ver a lista de inscritos, e **Editar Inscrições** para salvar tipos de participante, seleções e códigos de desconto, adicionar participantes, registrar pagamentos e reembolsos, enviar lembretes de saldo e promover, cancelar, restaurar ou excluir inscrições. As três estão na seção **Conteúdo** de [Funções e Permissões](../settings/roles-permissions.md).
- Para receber pagamentos online, a sua igreja precisa ter [doações online configuradas](../donations/online-giving-setup.md) (Stripe, PayPal ou Kingdom Funding). Eventos gratuitos não precisam de configuração de doações. Sem doações online, as inscrições pagas continuam funcionando, mas as pessoas pagam diretamente à igreja -- veja [Igrejas sem doações online](#churches-without-online-giving).

</div>

## Abrindo as configurações de inscrição

1. No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), escolha **Calendários > Inscrições** e clique no seu evento (ou clique no evento no calendário e escolha **Gerenciar inscrições**).
2. Clique em **Editar configurações**. O cartão **Configurações de inscrição** mostra o básico -- **Habilitar inscrição**, **Capacidade**, **Habilitar lista de espera**, **Membros podem cancelar a própria inscrição**, **Permitir pagamento posterior (dinheiro ou cheque)**, **Abertura/Encerramento das inscrições**, **Etiquetas**, **Perguntas de inscrição** e **Mensagem de confirmação** -- com um botão **Salvar configurações**.
3. Abaixo do básico há três acordeões: **Tipos de participante**, **Seleções** e **Códigos de desconto**. Cada um tem o seu próprio botão **Salvar**, separado de **Salvar configurações**; o B1 avisa se você tentar sair com alterações não salvas neles. Clique em **Voltar para Inscrições** para retornar à lista de inscritos.

## Copiando a configuração de outro evento {#copying-setup-from-another-event}

Se você repetir o mesmo tipo de evento (um retiro anual, ou o VBS todo verão), copie a configuração dele em vez de digitar todos os preços de novo.

1. Abra a página de inscrições do novo evento e clique em **Editar configurações**.
2. Clique em **Copiar configuração de outro evento** no topo do cartão **Configurações de inscrição**. O botão fica acinzentado enquanto houver alterações não salvas; salve ou descarte-as primeiro.
3. Escolha o evento em **Copiar de**. A lista mostra todos os outros eventos com inscrição ativada, do mais recente para o mais antigo, cada um com a sua data. Se não houver nenhum, a caixa diz "Nenhum outro evento tem inscrição ativada."
4. Clique em **Copiar configuração**. Uma mensagem confirma "Configuração copiada de" o evento escolhido, e os três acordeões são recarregados com as linhas copiadas.

A cópia traz as configurações de **Capacidade**, **Habilitar lista de espera**, **Etiquetas** e **Perguntas de inscrição**, além de todos os tipos de participante (com preço, sinal, capacidade e faixa etária), seleções e códigos de desconto. As inscrições nunca são copiadas. Se este evento já tiver um tipo de participante ou seleção com o mesmo nome, ou um código de desconto com o mesmo código, o existente é mantido como está. As datas de abertura e encerramento das inscrições, as opções de pagamento posterior e de autocancelamento e a mensagem de confirmação não são copiadas, então confira-as antes de abrir as inscrições.

## Opções de pagamento e cancelamento {#payment-and-cancellation-options}

Estas configurações do cartão **Configurações de inscrição** controlam como os membros pagam, se podem cancelar online e o que diz o e-mail de confirmação. Clique em **Salvar configurações** depois de alterá-las.

- **Membros podem cancelar a própria inscrição** -- Ativada por padrão. Se você desativá-la, o link **Cancelar inscrição** deixa de aparecer na página [Minhas inscrições](../../b1-church/events/my-registrations.md) do membro, e ele precisa entrar em contato com a igreja. A equipe ainda pode cancelar qualquer inscrição pela lista.
- **Permitir pagamento posterior (dinheiro ou cheque)** -- Desativada por padrão. Quando ativada, a etapa de pagamento de um evento pago oferece um botão **Inscrever-se e pagar depois** abaixo do formulário do cartão, com a nota "Ou inscreva-se agora e pague em dinheiro ou cheque no evento." A inscrição é salva como **pendente**, com o valor total como saldo devedor. Igrejas sem doações online sempre permitem pagar depois (veja [Igrejas sem doações online](#churches-without-online-giving)).
- **Mensagem de confirmação** -- Texto simples opcional (até 2.000 caracteres) acrescentado ao e-mail de confirmação da inscrição, como instruções de acesso, o que levar ou um link de reunião. As quebras de linha são mantidas. Quem entra na lista de espera não recebe a mensagem, porque ainda não tem uma vaga. Limpe a caixa para deixar de enviá-la.

## Tipos de participante {#attendee-types}

Os tipos de participante permitem cobrar preços diferentes para tipos diferentes de participantes -- e limitar cada um separadamente.

1. Expanda o acordeão **Tipos de participante** e clique em **Adicionar tipo**.
2. Informe um **Nome** (por exemplo, "Adulto", "Criança", "Estudante").
3. Defina um **Preço**. Use 0 para um tipo gratuito.
4. Opcionalmente, defina um **Sinal** para cobrar menos que o preço total na inscrição (veja [Sinais](#deposits)).
5. Opcionalmente, defina uma **Capacidade** só para este tipo (por exemplo, apenas 20 vagas de Criança). Deixe em branco para não ter limite por tipo.
6. Opcionalmente, defina a **Idade mínima** e a **Idade máxima**. As idades são em anos e inclusivas, então um tipo Criança de 0 a 12 anos inclui quem tem 12 anos. Quando um membro marca um integrante da família cuja data de nascimento se encaixa na faixa etária de um tipo, a página de inscrição escolhe esse tipo para ele. Ele ainda pode escolher outro tipo.
7. Opcionalmente, defina a **Ordem** para controlar a ordem em que os tipos são listados.
8. Clique em **Salvar**.

Para remover um tipo salvo, clique no ícone de excluir e confirme "Remover este item? Isto não pode ser desfeito."; ele é removido imediatamente. Seleções e códigos de desconto são removidos da mesma forma. Salvar tipos de participante, seleções e códigos de desconto exige a permissão **Editar Inscrições**.

Durante a inscrição, cada participante escolhe um tipo; os tipos esgotados aparecem como **Esgotado** e não podem ser selecionados. A lista de inscritos mostra o tipo de cada participante e as contagens corridas por tipo.

### Sinais {#deposits}

Um sinal permite que as pessoas reservem uma vaga pagando parte do preço e quitem o restante depois. Informe-o na caixa **Sinal** do tipo. Ele precisa ser maior que 0 e não maior que o preço; o B1 mostra "Maior que 0, até o preço" e não salva um tipo com sinal inválido.

Quando alguém paga online na inscrição, cada participante daquele tipo é cobrado pelo sinal em vez do preço total. As seleções continuam sendo cobradas integralmente, e o valor cobrado nunca é maior que o total depois de qualquer código de desconto. A etapa de pagamento mostra **Devido hoje** e **Saldo devedor depois** abaixo do total do pedido, para que o inscrito saiba o que deve. O restante fica na inscrição como saldo devedor, que o membro pode pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md) com **Concluir pagamento**, ou que você pode registrar quando ele pagar presencialmente (veja [Registrando pagamentos e reembolsos](#recording-payments-and-refunds)).

Um sinal igual ao preço cobra o preço total. Se o inscrito escolher **Inscrever-se e pagar depois**, nada é cobrado na inscrição e o valor total fica devido.

## Seleções

As seleções são complementos opcionais pagos -- camisetas, planos de refeição, upgrades de atividades.

1. Expanda o acordeão **Seleções** e clique em **Adicionar seleção**.
2. Informe um **Nome**, uma **Descrição** opcional e um **Preço** (0 aparece como "Grátis").
3. Opcionalmente, defina uma **Capacidade** (total disponível em todas as inscrições) e uma **Qtd. máxima** (o máximo que uma inscrição pode pedir).
4. Clique em **Salvar**.

Os inscritos escolhem as quantidades durante a inscrição, e os totais contam para a capacidade, para que você nunca venda além do limite.

## Códigos de desconto

1. Expanda o acordeão **Códigos de desconto** e clique em **Adicionar código de desconto**.
2. Informe o **Código** que os inscritos vão digitar.
3. Escolha o **Tipo** -- **Percentual** ou **Valor** -- e o seu **Valor**.
4. Opcionalmente, limite o código com uma **Data de início** / **Data de término**, um **Mínimo de participantes** (número mínimo de participantes na inscrição) e um **Máximo de usos**.
5. Clique em **Salvar**.

Cada código mostra uma contagem de **Usos**, para que você veja quantas vezes ele foi resgatado. Os inscritos recebem retorno imediato ao aplicar um código -- inclusive mensagens claras quando um código está vencido, ainda não começou ou exige mais participantes.

## Lista de espera {#waitlist}

Ative **Habilitar lista de espera** no cartão Configurações de inscrição. Quando o evento atinge a capacidade:

- Os novos inscritos recebem uma vaga na lista de espera, em vez de serem recusados. Eles concluem a mesma inscrição (o pagamento é dispensado enquanto estiverem na lista).
- Quando alguém cancela, a inscrição mais antiga da lista de espera é **promovida automaticamente** e recebe um e-mail avisando que surgiu uma vaga. Se ela tiver saldo devedor, o e-mail leva para [Minhas inscrições](../../b1-church/events/my-registrations.md) no site B1 da sua igreja, onde ela pode concluir o pagamento.
- Você pode promover alguém manualmente a qualquer momento com a ação **Promover** em uma linha da lista de espera -- útil depois de aumentar a capacidade do evento.

:::info
Inscrições promovidas permanecem *pendentes* até que qualquer saldo seja pago; ao pagar (ou quando não há nada a pagar), são confirmadas.
:::

## A lista de inscritos

Esta seção trata do lado financeiro da lista. Para a página de listagem, as colunas, os filtros, **Adicionar participante**, **Exportar CSV** e as ações de cancelar, restaurar, promover e excluir em detalhe, veja [Gerenciando inscrições](./managing-registrations.md).

Abra um evento a partir da página Inscrições para ver todas as inscrições. O título do cartão mostra quantas inscrições ocupam uma vaga em relação à capacidade (por exemplo, *Inscrições (18 / 20)*). Só contam as inscrições pendentes e confirmadas; quando há pessoas na lista de espera, o título acrescenta a contagem (por exemplo, *· 3 na lista de espera*), e a mesma contagem aparece abaixo da barra de capacidade. O número maior acima da barra de capacidade conta **pessoas** em vez de inscrições -- todos em cada inscrição pendente ou confirmada -- então uma família de quatro conta como quatro. O limite de capacidade em si ainda conta inscrições. A tabela mostra **Nome**, **Membros**, **Tipo** (o tipo de cada participante), **Pago / Total** (com um aviso de saldo quando ainda há valor devido), **Situação** e **Data**, além de chips de contagem por tipo acima da tabela.

- Clique no ícone de detalhes de uma linha para abrir a caixa **Detalhes da inscrição** -- membros com os seus tipos, seleções com quantidades e preços, pago/saldo, uma tabela de **Pagamentos** com cada pagamento e reembolso (**Valor**, **Método**, **Tipo**, **Data**) e as respostas do inscrito quando o evento tem perguntas. Reembolsos aparecem como valores negativos, e "Nenhum pagamento registrado." aparece até que haja um.
- **Exportar CSV** baixa a lista com colunas para membros, tipos de participante, seleções, pago/total/saldo, situação e uma coluna por pergunta de inscrição. Se você tiver filtros ativos, só as inscrições que você vê são exportadas.
- **Adicionar participante** registra uma inscrição feita presencialmente ou por telefone para qualquer pessoa da sua igreja. Escolha a pessoa e, em um evento pago, o tipo de participante dela. O cartão dela não é cobrado: uma inscrição paga é salva como **pendente**, com o valor total como saldo devedor. Se a sua igreja tiver doações online, a pessoa pode pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md); caso contrário, cobre presencialmente e [registre o pagamento](#recording-payments-and-refunds). Você precisa da permissão **Editar Inscrições** para adicionar participantes. Uma pessoa que já está em outra inscrição ativa do evento não pode ser adicionada novamente.
- **Enviar lembrete de saldo** aparece quando alguém deve dinheiro (veja [Enviando lembretes de saldo](#sending-balance-reminders)).

### Filtrando a lista

Os chips de filtro acima da tabela restringem a lista. Clique em um chip para ativá-lo e clique de novo para desativá-lo; você pode combiná-los.

- **Confirmadas**, **Pendentes**, **Na lista de espera** e **Canceladas** -- Mostram uma situação. Um chip só aparece quando pelo menos uma inscrição tem essa situação.
- Um chip por tipo de participante -- Aparece quando o evento tem mais de um tipo. Mostra as inscrições com pelo menos um participante desse tipo.
- **Saldo devedor** -- Mostra as inscrições que ainda devem dinheiro.
- **Somente perguntas sem resposta** -- Aparece quando o evento tem Perguntas de inscrição. Mostra as inscrições sem nenhuma resposta ainda.

Se nada corresponder, a lista diz "Nenhuma inscrição corresponde a estes filtros."

### Editando uma inscrição {#editing-a-registration}

1. Clique no ícone de detalhes da linha para abrir **Detalhes da inscrição** e depois clique em **Editar**. (Inscrições canceladas não podem ser editadas.)
2. Altere o nome, o sobrenome ou o **Tipo** de cada pessoa (cada tipo mostra o seu preço; **Sem tipo** também é oferecido). Clique no ícone de remover para tirar alguém, ou clique em **Adicionar pessoa** e pesquise alguém da sua igreja para incluí-lo -- pessoas já na inscrição ficam fora da pesquisa. Cada pessoa precisa de nome e sobrenome.
3. Se o evento tiver seleções, altere a **Qtd.** de cada uma, até a **Qtd. máxima** da seleção.
4. Clique em **Salvar**.

O total é recalculado ao salvar, mas nada é cobrado nem reembolsado. Se o novo total deixar um saldo, o membro pode pagá-lo em Minhas inscrições ou você pode registrar um pagamento. Se o total cair abaixo do que ele já pagou, registre um reembolso da diferença. As capacidades de tipo e de seleção continuam valendo, então o B1 avisa se um tipo ou seleção escolhido estiver lotado.

### Cancelando, restaurando e excluindo

Os ícones no fim de cada linha (passe o cursor para ver os nomes) incluem:

- **Cancelar inscrição** -- Marca a inscrição como cancelada depois que você confirma. O inscrito recebe um e-mail avisando do cancelamento, a vaga é liberada e, se o evento tiver lista de espera, a próxima pessoa é promovida automaticamente. Os pagamentos permanecem registrados.
- **Restaurar** -- Aparece no lugar de Cancelar em uma inscrição cancelada. Ela volta a ficar **Pendente** se ainda tiver saldo devedor, ou **Confirmada** se não tiver. A restauração é recusada, com uma mensagem, se o evento estiver lotado, se um dos tipos de participante estiver lotado, se o código de desconto não tiver mais usos, ou se a pessoa se inscreveu de novo em outra inscrição.
- **Excluir** -- Remove a inscrição permanentemente depois que você confirma. Uma inscrição com qualquer pagamento não pode ser excluída: o B1 mostra "Esta inscrição tem pagamentos, então não pode ser excluída. Cancele-a para manter os registros de pagamento."

## Registrando pagamentos e reembolsos {#recording-payments-and-refunds}

Quando alguém paga em dinheiro ou cheque, ou quando você precisa devolver dinheiro, registre na caixa **Detalhes da inscrição** para que a lista e o saldo do membro fiquem corretos. Você precisa da permissão **Editar Inscrições** para ver esses botões.

### Registrando um pagamento em dinheiro ou cheque

1. Na lista, clique no ícone de detalhes da linha para abrir **Detalhes da inscrição**.
2. Clique em **Registrar pagamento**. O botão só aparece quando a inscrição tem saldo devedor e não está cancelada nem na lista de espera.
3. Informe o **Valor**. Ele começa com o saldo total e não pode ser maior que o saldo devedor.
4. Escolha o **Método**: **Dinheiro**, **Cheque** ou **Outro**. Para cheque, você pode informar o **Número do cheque**.
5. Clique em **Registrar pagamento**.

O pagamento aparece na tabela **Pagamentos** e o saldo diminui. Uma inscrição **pendente** torna-se **confirmada** quando é paga integralmente.

### Reembolsando um pagamento online

Cada pagamento online com cartão na tabela **Pagamentos** tem um botão **Reembolsar**.

1. Clique em **Reembolsar** no pagamento.
2. Na caixa **Reembolsar pagamento**, informe o **Valor**. Você pode reembolsar todo o pagamento ou parte dele, até o que ainda não foi reembolsado.
3. Clique em **Reembolsar**.

O reembolso volta para o cartão ou a conta bancária original, pelo seu gateway de pagamento, e não pode ser desfeito. Se o gateway recusar, nada é registrado e o B1 mostra o erro.

### Registrando um reembolso em dinheiro ou cheque

Use **Registrar reembolso** quando devolver dinheiro fora do seu gateway de pagamento (por exemplo, dinheiro na porta ou um cheque da igreja).

1. Em **Detalhes da inscrição**, clique em **Registrar reembolso**. O botão aparece quando a inscrição já tem algum valor pago.
2. Informe o **Valor** (ele começa em branco; a caixa mostra **Até** o valor pago), escolha o **Método** e informe o **Número do cheque**, se for cheque.
3. Clique em **Registrar reembolso**.

:::info
Um reembolso diminui o valor pago; a menos que você também diminua o total da inscrição, o saldo devedor sobe pelo valor reembolsado. Reembolsos nunca alteram a situação de uma inscrição: cancele a inscrição separadamente se a pessoa não for participar.
:::

## Enviando lembretes de saldo {#sending-balance-reminders}

Quando os inscritos ainda devem dinheiro, um botão **Enviar lembrete de saldo** aparece acima da lista.

1. Clique em **Enviar lembrete de saldo**.
2. Confirme a pergunta, que diz quantos inscritos receberão um e-mail.

Cada inscrito pendente ou confirmado que deve dinheiro recebe um e-mail com o evento, o seu total, o que já pagou e o saldo devedor, com um link para pagar em [Minhas inscrições](../../b1-church/events/my-registrations.md). Inscrições na lista de espera e canceladas são ignoradas, e pessoas sem endereço de e-mail não podem ser alcançadas. Uma mensagem mostra quantos lembretes foram enviados. O B1 não guarda o histórico de lembretes anteriores, então cada clique envia e-mail a todos que ainda devem.

## Como funciona o pagamento

Os pagamentos passam pelo mesmo gateway de doações que a sua igreja já usa -- os dados do cartão vão direto ao provedor e nunca passam pelos servidores do B1. Os preços são sempre calculados no servidor a partir dos tipos, seleções e códigos de desconto configurados, então um inscrito não consegue alterar o total. Membros conectados podem pagar com um cartão salvo. Convidados informam um cartão no checkout e precisam marcar a caixa **Não sou um robô** antes de pagar.

### Igrejas sem doações online {#churches-without-online-giving}

Se a sua igreja não tiver um provedor de doações configurado, os eventos pagos ainda podem receber inscrições. A etapa de pagamento informa aos inscritos que o pagamento online não está disponível e que podem pagar diretamente à igreja, e um botão **Inscrever-se e pagar depois** salva a inscrição. Ela é salva como **pendente**, com o valor total como saldo devedor, e aparece na lista com um aviso de saldo. Quando a pessoa pagar, use **Registrar pagamento** na caixa Detalhes da inscrição (veja [Registrando pagamentos e reembolsos](#recording-payments-and-refunds)); quando o saldo for pago integralmente, a inscrição é confirmada.

## Artigos relacionados

- [Criando Calendários](./creating-calendars.md#enabling-event-registration) -- habilite a inscrição e as configurações básicas
- [Gerenciando inscrições](./managing-registrations.md) -- a lista de inscrições, colunas, filtros, exportações e ações de linha
- [Configuração de doações online](../donations/online-giving-setup.md) -- configure o gateway de pagamento usado no checkout
- [Inscrevendo-se em eventos](../../b1-church/events/registering.md) -- o que os membros veem ao se inscrever
- [Minhas inscrições](../../b1-church/events/my-registrations.md) -- como os membros pagam saldos, respondem perguntas e editam ou cancelam inscrições
