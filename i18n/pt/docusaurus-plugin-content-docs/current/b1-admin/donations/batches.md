---
title: "Lotes de Doações"
description: "Agrupe as ofertas em lotes de doações no B1 Admin e depois feche, imprima ou exporte cada um para que os totais correspondam aos depósitos bancários."
---

# Lotes de Doações

<div class="article-intro">

Os lotes agrupam as suas doações para facilitar o acompanhamento e a conciliação. Um lote típico representa uma única coleta, como a oferta de domingo ou um evento especial. Usar lotes ajuda a manter tudo organizado e torna simples verificar se os seus registros correspondem aos depósitos reais.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Certifique-se de ter [configurado seus fundos](funds.md) para que estejam disponíveis ao registrar doações
- Você precisa da permissão **Ver Resumos de Doações**, **Editar Doações** ou **Lançar Doações** para ver a página de Lotes (veja [Quem Pode Alterar um Lote](#who-can-change-a-batch))

</div>

## A Página de Lotes

Ao acessar **Doações > Lotes**, você verá a lista dos seus lotes. Cada linha exibe:

- **Nome** -- o rótulo que você deu ao lote
- **Data** -- a data da coleta
- **Doações** -- o número de doações individuais no lote
- **Total** -- o valor combinado em dinheiro
- **Status** -- **Aberto** ou **Fechado** (veja [Fechando e Reabrindo um Lote](#closing-and-reopening-a-batch))

Acima da lista, botões de ano permitem exibir somente os lotes de um ano, ou **Todos** os lotes. Ao lado deles, os botões de status **Todos**, **Abertos** e **Fechados** filtram a lista por status. A página abre em **Abertos**, para que você veja os lotes ainda em andamento, e os lotes concluídos ficam a um clique em **Fechados** ou **Todos**. Se todos os lotes estiverem fechados, a lista informa isso e aponta para **Todos**. Um resumo em uma linha mostra o número de lotes, o número de ofertas e o valor total dos lotes exibidos.

Em um celular, cada lote aparece como um cartão empilhado com os campos identificados (por exemplo, **Doações** e **Total**), e os controles de ordenação da lista ficam acima dos cartões.

## Criando um Novo Lote

1. Clique em **Adicionar Lote** no topo da página.
2. Digite um nome descritivo (por exemplo, "Oferta de Domingo - 9 de fev"). O nome é opcional, mas um nome claro facilita encontrar o lote depois.
3. Selecione a data da coleta. Ela começa com a data de hoje.
4. Clique em **Salvar**.

Seu novo lote aparece na lista, pronto para você adicionar doações.

Para configurar vários lotes semanais em sequência, clique em **Salvar e adicionar outro** em vez de **Salvar**. O B1 salva o lote e mantém o formulário aberto com o próximo já preenchido:

- A data avança uma semana.
- Um nome que termina em número aumenta, então *Semana 1* vira *Semana 2*.
- Um nome que termina com a data do próprio lote muda junto com ela, então *Oferta de domingo - 3 jan* vira *Oferta de domingo - 10 jan*. Qualquer outro nome permanece como você o digitou.

Altere qualquer uma das caixas se precisar e salve novamente. Quando terminar, clique em **Salvar** para o último lote, ou em **Cancelar** se não quiser o que está preenchido.

## Trabalhando com Lotes

- **Ver doações** -- clique no nome de um lote para abri-lo e ver todas as doações individuais que ele contém. A partir daí, você pode adicionar, editar ou remover doações, ou clicar em **Importar CSV** para adicionar muitas doações de uma vez a partir de uma planilha (veja [Importando Doações de um Arquivo CSV](recording-donations.md#importing-donations-from-a-csv-file)).
- **Editar os detalhes do lote** -- clique no botão **Editar** em uma linha de lote (ou em **Editar Lote** no topo de um lote aberto) para alterar o nome ou a data. Somente pessoas com a permissão **Editar Doações** veem **Excluir** ali; excluir um lote remove as doações que ele contém, e se você o excluir pela própria página do lote, volta para a lista de Lotes.
- **Ordenar** -- use os cabeçalhos das colunas para ordenar os lotes por nome ou data.
- **Exportar** -- clique em **Exportar** no topo da página para baixar os lotes exibidos como planilha (CSV).
- **Eventos com falha** -- se o seu gateway de pagamento tiver informado problemas, um botão **Eventos com falha** (com o número de eventos não resolvidos) aparece no topo da página. Clique nele para mostrar ou ocultar a lista de eventos abaixo dos lotes, onde você pode marcar cada um como resolvido. Veja [Eventos de Gateway com Falha na Página de Lotes](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Importar ofertas faltantes** -- clique em **Importar ofertas faltantes** no topo da página para abrir a ferramenta [Importar Ofertas Faltantes](stripe-import.md). O link só aparece quando o gateway de ofertas da sua igreja é Stripe ou Kingdom Funding.

## Quem Lançou Cada Oferta

Cada oferta digitada em um lote mostra **Lançada por** e o nome da pessoa abaixo do nome do doador, para que você saiba quem a registrou sem precisar de uma folha de assinaturas. O B1 registra isso automaticamente com base em quem estiver logado, e editar a oferta depois não altera essa informação. As ofertas trazidas com **Importar CSV** mostram a pessoa que executou a importação.

Ofertas online, ofertas adicionadas pela ferramenta [Importar Ofertas Faltantes](stripe-import.md) e ofertas lançadas antes de isso ser adicionado, em novembro de 2026, não mostram nenhum nome.

Abaixo da data de cada oferta, **Lançada em** mostra a data e a hora em que a oferta foi salva no B1, por exemplo, quando uma oferta datada de domingo foi digitada na manhã de segunda-feira. O lote impresso mostra a mesma linha.

## Fechando e Reabrindo um Lote {#closing-and-reopening-a-batch}

Depois que um lote foi contado e depositado, feche-o para que as doações permaneçam exatamente como estavam quando você o fechou.

1. Abra o lote.
2. Clique em **Fechar Lote** no topo da página.

O selo de status ao lado do nome do lote muda de **Aberto** para **Fechado**, o lote mostra **Fechado** na coluna **Status** da página de Lotes, e um aviso no topo do lote explica que ele está fechado. Enquanto um lote estiver fechado, pessoas que têm somente a permissão **Lançar Doações** deixam de vê-lo: ele sai da página de Lotes delas, elas não podem abri-lo, adicionar, editar ou excluir suas doações, nem alterar o nome ou a data do lote. Fechar cada lote contado é a forma de manter a equipe de contagem restrita à oferta que está diante dela.

Para fazer alterações novamente, abra o lote e clique em **Reabrir Lote**. Novos lotes sempre começam abertos.

:::info
Somente pessoas com a permissão **Editar Doações** veem os botões **Fechar Lote** e **Reabrir Lote**. Elas também podem alterar doações em um lote fechado caso seja necessário fazer uma correção, sem precisar reabrir o lote.
:::

## Quem Pode Alterar um Lote {#who-can-change-a-batch}

Duas [permissões de função](../settings/roles-permissions.md) permitem que alguém trabalhe com lotes:

- **Editar Doações** -- acesso completo: adicionar e excluir lotes, fechá-los e reabri-los, além de adicionar, editar ou excluir qualquer doação, esteja o lote aberto ou fechado.
- **Lançar Doações** -- para equipes de contagem e voluntários que registram as ofertas. Eles podem adicionar lotes e adicionar, editar ou excluir doações, mas somente enquanto o lote estiver aberto. Não podem excluir lotes, fechá-los ou reabri-los, nem alterar ofertas que chegaram pela oferta online.

**Lançar Doações** funciona sozinha. Quem tem apenas essa permissão vê **Doações** no menu do B1 Admin, que leva diretamente à página de Lotes. Ali veem somente os lotes abertos -- sem os botões de status **Abertos** / **Fechados**, sem **Imprimir** ou **Exportar** -- e podem clicar no nome de um lote para abri-lo, ver as ofertas que ele contém e lançar, editar ou excluir essas ofertas. Lotes fechados, **Resumo**, **Fundos**, **Campanhas**, **Extratos de Ofertas**, a impressão de todos os lotes e o histórico de ofertas de cada doador ficam ocultos para eles. Adicione **Ver Doações** somente para a equipe que precisa desse histórico, dos lotes fechados e dos botões **Imprimir** e **Exportar** da página de Lotes.

:::tip
Uma configuração comum é uma função "Equipe de Contagem" com somente **Lançar Doações**, e um tesoureiro com **Editar Doações** que fecha cada lote depois que o depósito é conciliado. Quando o lote está fechado, a equipe de contagem não o vê mais.
:::

## Imprimindo um Lote

Abra um lote e clique em **Imprimir** acima da lista de doações para imprimir uma cópia em papel para a sua equipe de contagem ou para os registros de depósito. A impressão inclui:

- O cabeçalho da sua igreja -- o seu logotipo (o **Logotipo para Fundo Claro** de [Site > Aparência](../website/appearance.md), caso você tenha enviado um), com o nome da igreja abaixo -- depois o nome do lote e a data do lote
- Cada doação do lote, com o nome do doador, quem a lançou, o método, as observações, a data (com a data de lançamento) e o valor (as ofertas estornadas aparecem riscadas e marcadas como estornadas, e ficam fora dos subtotais)
- **Subtotais por Fundo** -- o total destinado a cada fundo no lote
- **Total do Lote** -- o valor combinado de todo o lote

O botão **Imprimir** só aparece quando o lote tem pelo menos uma doação.

### Imprimindo Vários Lotes de Uma Vez

Para imprimir todos os lotes de um período de uma só vez -- por exemplo, todos os depósitos do mês passado -- clique em **Imprimir** no topo da página **Lotes**, ao lado de **Exportar**. A página **Imprimir Lotes** abre com uma **Data inicial** e uma **Data final** que correspondem aos lotes na tela: de 1º de janeiro a 31 de dezembro do ano escolhido, ou da data do lote mais antigo à mais recente quando **Todos** está selecionado. Altere qualquer uma das datas para escolher outro período.

Cada lote com data dentro do período (incluindo as datas inicial e final) é impresso em ordem cronológica, um lote por página, usando o mesmo layout de uma impressão de lote único. Lotes sem doações são omitidos, e se nenhum dos lotes do período tiver doações, você verá "Nenhum lote com doações neste período." Clique em **Imprimir** para abrir a caixa de impressão do seu navegador, ou em **Fechar** para voltar à lista de lotes.

## Exportando um Lote para o QuickBooks Online

Abra um lote e clique em **Exportar para QuickBooks** para baixar o lote como um lançamento contábil que o QuickBooks Online pode importar (**Configurações > Importar Dados > Lançamentos Contábeis**). O arquivo contém um débito em **Fundos a Depositar** no valor total do lote e um crédito para cada fundo, usando o nome de cada fundo como nome da conta. Durante a importação, o QuickBooks pede que você associe esses nomes ao seu plano de contas, por isso nomeie seus fundos da mesma forma que o seu contador nomeia as contas de receita, ou faça o mapeamento uma vez na importação.

:::tip
Nomeie seus lotes de forma consistente para que sejam fáceis de encontrar depois. Incluir a data e o tipo de coleta (por exemplo, "Culto da manhã de domingo - 2025-02-09") mantém a lista organizada à medida que cresce.
:::

## Próximos Passos

Depois de criar um lote, veja [Registrando Doações](recording-donations.md) para aprender a adicionar doações individuais a ele. Você também pode [importar ofertas faltantes](stripe-import.md) do Stripe ou do Kingdom Funding.

Procurando a página **Lotes** em **Configurações**? Ela acompanha alterações e importações em massa de pessoas e grupos que podem ser desfeitas; veja [Lotes (Configurações)](../settings/batches.md).
