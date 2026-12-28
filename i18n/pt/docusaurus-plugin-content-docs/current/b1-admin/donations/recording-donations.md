---
title: "Registrando Doações"
description: "Registre as doações da igreja no B1 Admin criando um lote, lançando as contribuições uma a uma, importando um CSV ou registrando uma contribuição a partir do perfil do doador."
---

# Registrando Doações

<div class="article-intro">

Registrar doações no B1 Admin é feito pelo sistema de Lotes. Você cria um lote para representar uma coleta (como a oferta de um domingo) e, em seguida, adiciona as doações individuais a esse lote. Isso mantém os seus registros de doações organizados e fáceis de conciliar.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure os seus [fundos](funds.md) para que você possa atribuir as doações às categorias corretas
- Crie um [lote](batches.md) para armazenar as doações que você vai lançar
- Certifique-se de que os doadores estão no seu [cadastro de pessoas](../people/adding-people.md), para que você possa encontrá-los ao lançar as contribuições
- Você precisa da permissão **Editar Doações**, ou de **Lançar Doações** para um lote que ainda esteja aberto, para lançar contribuições em um lote (veja [Quem Pode Alterar um Lote](batches.md#who-can-change-a-batch))

</div>

## Criando um Lote e Adicionando Doações {#creating-a-batch-and-adding-donations}

1. No **B1 Admin**, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Doações** e clique em **Lotes**.
2. Clique em **Adicionar Lote** no topo da página.
3. Informe um nome para o lote (por exemplo, "Oferta de Domingo - 5 jan") e selecione a data. Clique em **Salvar**.
4. O seu novo lote aparece na lista, mostrando zero doações e $0.00.
5. Clique no **nome do lote** para abri-lo.

## Lançando Doações Individuais {#entering-individual-donations}

1. Na página de detalhes do lote, o painel de lançamento de doações aparece ao lado da lista de doações. Em **Selecione a pessoa ou anônimo**, digite o nome do doador no campo de busca para encontrá-lo, ou clique em **Anônimo**. (Clicar em **Adicionar Doação** no topo da página leva a este painel.)
2. Depois de selecionar uma pessoa, o formulário de lançamento mostra os campos **Data** (começando na data do lote), **Forma** (Cheque, Dinheiro, Cartão, Mobile Money ou Em bens), **Fundo** (exibido quando a sua igreja tem mais de um fundo), **Memorando (aparece no recibo)**, **Observações (interno)**, **Valor** e **Nº do cheque** (ou **Últimos 4 dígitos** para doações com cartão, ou **Item** para descrever uma doação em bens; as doações em dinheiro não têm campo de detalhe). Clique em **Alterar**, ao lado do nome do doador, para escolher outra pessoa.
3. Preencha os dados e clique em **Adicionar Doação** (ou pressione Enter). Se o valor estiver vazio ou for zero, o formulário pedirá um valor maior que zero em vez de salvar. A única exceção é uma [oferta em espécie](#in-kind-gifts), que pode ser salva sem valor.
4. A doação é incluída na lista de doações, e o formulário é limpo para que você lance a próxima. A data, a forma, o fundo, o memorando e as observações permanecem como você definiu, de modo que uma pilha de cheques semelhantes exige apenas o doador, o valor e o número do cheque.

A primeira contribuição que você lançar começa na data do lote. Se você alterar a data, a próxima contribuição começa na data que você usou, tanto ao lançá-la no painel rápido quanto no editor completo de doações, até você sair do lote.

### Ofertas em espécie sem valor {#in-kind-gifts}

Quando alguém dá um item em vez de dinheiro, como um piano ou um carro, você não precisa atribuir um valor a ele. Defina o **Método** como **In-Kind**, descreva a oferta na caixa **Item** e deixe o valor vazio. Isso funciona no painel de lançamento, no editor completo de doações e em **Registrar oferta**. Se o item e o valor estiverem vazios, o formulário pede "Descreva o item ou informe um valor."

No [extrato de ofertas](giving-statements.md#in-kind-gifts) do doador, a oferta aparece como "In-Kind - Upright piano" com o valor vazio, e não soma nada aos totais dele. Suas listas de lotes e de ofertas mostram o valor como $0.00. Se você informar um valor, a oferta é registrada e somada como qualquer outra.

Para retirar uma estimativa de uma oferta que você já lançou, clique em **Editar** na oferta, confirme que a caixa **Item** está preenchida, apague o valor e clique em **Salvar**.

### Adicionando um Doador que Ainda Não Está no Banco de Dados {#adding-a-donor-who-isnt-in-the-database-yet}

Se a busca de doadores não encontrar ninguém, o painel mostra **Nenhum registro encontrado** com um link **Adicionar Nova Pessoa**.

1. Clique em **Adicionar Nova Pessoa**.
2. Informe o **Nome** e o **Sobrenome** do doador e, opcionalmente, o seu **E-mail**, depois clique em **Adicionar**. Se o B1 encontrar pessoas que possam já ser esse doador, ele as listará para que você escolha **Usar Existente** ou **Criar Mesmo Assim**.
3. A nova pessoa é selecionada como doadora imediatamente, para que você possa concluir o lançamento da contribuição sem sair do lote.

O mesmo link aparece na busca de doadores do editor completo de doações. Ele só é oferecido a pessoas que podem editar cadastros de pessoas; as demais ainda podem buscar doadores existentes.

:::tip Memorando ou Observações?
O **Memorando** é impresso no recibo de doação do doador, ao lado da contribuição. Use-o para o que o doador deve ver, como a finalidade de uma doação destinada a um fim específico ("Viagem da juventude"). As **Observações** são apenas para a sua equipe e nunca são impressas. Quando alguém contribui online, o que a pessoa digitar na caixa de memorando do formulário de doação é salvo como o memorando da contribuição.
:::

:::info
Se o lote tiver sido [fechado](batches.md#closing-and-reopening-a-batch), o painel de lançamento e os links **Editar** ficam ocultos para quem não tem a permissão **Editar Doações**, e um aviso no topo do lote informa que ele está fechado. Peça a alguém com a permissão **Editar Doações** para reabri-lo.
:::

:::tip
Você pode lançar várias doações seguidas sem sair da página do lote. O formulário é limpo após cada lançamento, para que você avance com eficiência por uma pilha de cheques ou envelopes.
:::

## Importando Doações de um Arquivo CSV {#importing-donations-from-a-csv-file}

Se as suas doações já estiverem em uma planilha -- por exemplo, uma exportação de outro sistema de doações ou a planilha de contagem da equipe -- você pode importá-las para um lote, em vez de digitar uma a uma.

1. Abra o lote e clique em **Importar CSV** no topo da página. (O botão aparece quando você pode alterar o lote e a sua igreja tem pelo menos um [fundo](funds.md).)
2. Clique em **Escolher arquivo CSV** e selecione o seu arquivo. O arquivo precisa de uma linha de cabeçalho, e as colunas podem estar em qualquer ordem:
   - **Valor** (obrigatório; `Total` também funciona) -- Símbolos de moeda e vírgulas são ignorados, então `$1,250.00` é aceito. O valor precisa ser maior que zero, inclusive para ofertas em espécie.
   - **Date** -- Use um formato como `2026-10-25` ou `10/25/2026`. Se estiver em branco, é usada a data do lote.
   - **Fund** -- O nome do fundo, comparado sem diferenciar maiúsculas de minúsculas. Se estiver em branco, é usado o seu primeiro fundo.
   - **Method** -- **Check**, **Cash**, **Card**, **Mobile Money** ou **In-Kind**. Se estiver em branco, é usado **Check**.
   - **Check Number** -- O número do cheque (ou outro detalhe do pagamento).
   - **Notes**
   - **Email**, **Name**, ou **First Name** e **Last Name** -- Usados para associar o doador a alguém do seu banco de dados. Um nome escrito como "Smith, John" é lido como "John Smith".
3. Revise a prévia. Cada linha mostra o seu número, o doador informado no arquivo, a **Associação**, o fundo e o valor:
   - O nome de uma pessoa significa que o doador foi associado. O B1 associa primeiro pelo e-mail e depois pelo nome exato, e somente quando exatamente uma pessoa corresponde.
   - **Não encontrado — anônimo** significa que não foi encontrada nenhuma correspondência única. A contribuição é importada como anônima, e "Importado como:" com o nome do doador é acrescentado às suas observações, para que você possa atribuí-la depois.
   - Uma mensagem em vermelho, como **Valor inválido**, **Fundo desconhecido**, **Forma desconhecida** ou **Data inválida**, significa que a linha será ignorada. Corrija o arquivo e selecione-o novamente para incluí-la.
4. Clique em **Importar** (o botão mostra quantas linhas serão importadas). As doações são adicionadas ao lote.

:::tip
Depois de importar, use **Editar** em qualquer doação anônima para escolher a pessoa correta. A observação "Importado como:" informa de quem o arquivo dizia que era a doação. Ao escolher a pessoa, também é iniciado o [gatilho de fluxo de trabalho](../serving/workflows.md#triggers) **Doação · Criada** para essa oferta, o que uma oferta anônima não consegue fazer.
:::

## Lançando uma Contribuição a partir do Registro da Pessoa {#logging-a-gift-from-a-persons-record}

Para registrar uma única contribuição sem abrir um lote, abra o registro do doador em **Pessoas** e clique em **Registrar doação** (no resumo de doações ou na visão de doações da pessoa).

1. Defina a **Data** e o **Valor**. (Uma [oferta em espécie](#in-kind-gifts) pode ser salva sem valor.)
2. Escolha o **Fundo** e a **Forma** (Cheque, Dinheiro, Cartão, Mobile Money ou Em bens) e informe o **Nº do cheque**, os **Últimos 4 dígitos** ou o **Item** (para doações em bens), se necessário.
3. Opcionalmente, adicione **Observações** e clique em **Salvar**.

A contribuição é salva no lote dessa data. Se ainda não existir um lote para a data, um será criado automaticamente, com a data como nome.

## Dividindo uma Doação entre Vários Fundos {#splitting-a-donation-across-multiple-funds}

Às vezes, um mesmo doador contribui para mais de um fundo em uma única transação. Para lidar com isso:

1. Abaixo do painel de lançamento, clique no link do **editor completo de doações** (ou clique em **Editar** na linha de uma doação existente). O doador que você escolheu e tudo o que já digitou no painel de lançamento (valor, fundo, método, número do cheque, memorando e observações) são transferidos para o editor. Uma nova contribuição começa com a data do lote, ou com a data da última contribuição que você lançou, se você a tiver alterado.
2. No editor completo, informe um valor e um fundo e clique em **Adicionar mais** para incluir outro fundo e outro valor. O total é calculado a partir dos valores de cada fundo.
3. Clique em **Salvar**. Uma contribuição sem valor em nenhum fundo não é salva, a menos que seja uma [oferta em espécie](#in-kind-gifts); o editor pede um valor maior que zero.

:::info
Dividir doações entre fundos é comum quando um doador emite um único cheque destinado a várias finalidades, como Fundo Geral e Missões.
:::

## Editando ou Removendo Doações {#editing-or-removing-donations}

Para editar uma doação, clique no botão **Editar** na linha dela no lote. Você pode alterar a data, o valor, o fundo, a forma de pagamento (Cheque, Dinheiro, Cartão, Mobile Money ou Em bens) ou qualquer outro detalhe, incluindo o **Memorando** e as **Observações**. Para uma doação em bens, o editor rotula o campo de detalhe como **Item**, para que você descreva o que foi doado. Clique em **Salvar** quando terminar.

:::tip
A linha abaixo do nome do lote, no topo da página, é atualizada automaticamente para mostrar a data do lote, a quantidade de contribuições e o valor somado conforme você adiciona ou edita lançamentos. Use-a para conferir com o seu comprovante de depósito.
:::

### Movendo uma Contribuição para Outro Lote {#moving-a-gift-to-another-batch}

Se uma contribuição foi lançada no lote errado, você não precisa excluí-la e lançá-la de novo. Clique em **Editar** na contribuição e use o menu suspenso **Lote** no editor. Ele lista todos os lotes abertos, do mais recente para o mais antigo, como "1 nov 2025 – Oferta de Domingo" (ou apenas a data, para um lote sem nome), além do lote atual da contribuição, mesmo que ele esteja fechado. Escolha o lote certo e clique em **Salvar**. Os totais dos dois lotes são atualizados e, como se trata de uma edição, e não de uma nova contribuição, nenhum [fluxo de trabalho](../serving/workflows.md#triggers) de **Doação · Criada** é iniciado novamente.

Quem tem a permissão **Lançar Doações** só pode mover uma contribuição entre dois lotes abertos; **Editar Doações** pode movê-la para qualquer lote.

## Status das Contribuições {#gift-statuses}

A maioria das contribuições não tem selo: elas estão concluídas e contam em todos os lugares. Contribuições online podem exibir um destes selos na lista de lotes e na impressão do lote:

- **Pendente** -- uma contribuição bancária (ACH) que o Stripe ainda está liquidando. O valor aparece em laranja e já está incluído no total do lote. Ela se torna concluída automaticamente quando o pagamento for compensado.
- **Estornada** -- a contribuição foi estornada pelo gateway (veja abaixo) ou o doador venceu uma contestação de cartão. O valor aparece riscado e fica fora do total do lote, dos totais dos fundos, dos relatórios e dos recibos.
- **Parcialmente estornada** -- parte da oferta foi estornada online. O valor exibido é o que restou, e é isso que os totais e os extratos contabilizam.
- **Falhou** -- o gateway não conseguiu cobrar a oferta. Ela fica de fora dos totais do lote, dos subtotais de fundos, da exportação para o QuickBooks e do lote impresso.

As ofertas não pagas também aparecem em [Ofertas Não Pagas](failed-gifts.md), onde você pode tentar novamente.

## Estornando uma Doação {#refunding-a-donation}

Se um doador foi cobrado por engano ou pede o dinheiro de volta, você pode estornar uma doação concluída diretamente na tela de edição -- sem precisar acessar o painel do seu gateway de pagamento. Estornos pelo B1 Admin estão disponíveis para o **Stripe**; para os outros provedores, estorne o pagamento no painel do próprio provedor (veja [Estornos feitos no painel do seu provedor](#refunds-in-provider-dashboard)).

1. Abra a doação e clique em **Editar**.
2. Clique no botão **Estornar**, ao lado de Excluir, na parte inferior do formulário.
3. Confirme a caixa de diálogo: "Estornar esta doação integralmente pelo gateway de pagamento? Esta ação não pode ser desfeita."

A doação é estornada integralmente pelo gateway de pagamento original e marcada como **Estornada** nas suas listas de doações. Se o Stripe recusar o estorno (por exemplo, quando a cobrança já foi estornada no painel do Stripe), a mensagem do gateway aparece em vermelho no topo do formulário e a contribuição permanece como estava.

:::warning
O botão **Estornar** sempre devolve tudo o que restou da oferta -- não há como estornar um valor parcial pelo B1 Admin. Para devolver apenas parte de uma oferta, faça o estorno no painel do seu provedor. Um estorno não pode ser desfeito depois de confirmado.
:::

:::info
O botão **Estornar** só aparece para quem tem a permissão **Editar Doações**, e somente para doações pagas online (que têm uma transação no gateway) e que ainda estejam com a situação **Concluída**. As doações lançadas manualmente (dinheiro, cheque) não têm uma transação no gateway para estornar -- edite ou exclua essas doações.
:::

Reembolsos de dinheiro móvel pela **PawaPay** podem levar mais tempo do que um reembolso de cartão. Se o dinheiro ainda estiver a caminho, o B1 informa isso e a oferta muda para **Reembolsado** assim que a PawaPay confirmar.

### Estornos feitos no painel do seu provedor {#refunds-in-provider-dashboard}

Quando você estorna uma oferta no painel do **Stripe**, **PayPal** ou **Paystack**, o B1 atualiza a oferta para você:

- Um estorno **total** marca a oferta como **Estornada**.
- Um estorno **parcial** marca a oferta como **Parcialmente estornada** e reduz o valor ao que restou. Se a oferta foi dividida entre fundos, cada fundo é reduzido pela sua parte.

:::info
**PayPal:** se sua igreja conectou o PayPal antes de dezembro de 2026, abra suas [configurações de ofertas](online-giving-setup.md) e clique em **Salvar** uma vez para que o PayPal comece a informar o B1 sobre os estornos.

**Kingdom Funding:** o B1 só é informado quando um pagamento é anulado antes de ser liquidado, e somente se o evento `transaction.void.success` estiver ativado no seu painel de comerciante. Registre manualmente um estorno feito após a liquidação, editando a oferta.

**PawaPay:** o B1 só conhece os reembolsos que você inicia no B1 Admin. Se você reembolsar uma oferta no painel da PawaPay, edite a oferta no B1 manualmente.
:::

## Imprimindo um Recibo de Uma Contribuição {#printing-a-receipt-for-one-gift}

Quando alguém entrega um cheque, paga por um evento ou uma camiseta, ou quando uma organização visitante traz uma doação, você pode imprimir um recibo apenas para essa contribuição, em vez de um lote inteiro ou um recibo de fim de ano.

1. Abra o lote que contém a doação.
2. Clique em **Recibo**, ao lado de **Editar**, na linha da doação. Qualquer pessoa que possa abrir o lote vê **Recibo**, mesmo que não possa editar contribuições. Você também pode clicar em **Recibo** na parte inferior do formulário Editar Doação.
3. Clique em **Imprimir**, ou em **Fechar** para voltar.

O recibo usa o mesmo layout do recibo de doação: a sua igreja e o doador (ou "Anônimo"), a data e a forma da contribuição, cada fundo e valor, o memorando da doação (se houver), o **Número do Doador** dele (se ele tiver um), a sua Observação de Doação e o bloco oficial de recibo, caso você tenha definido um **Formato do recibo** (veja [Recibos de Doação](giving-statements.md)). O número do recibo nesse bloco é o ID da doação. No formato **Padrão**, o seu **Tax ID** e o **Endereço da organização** são impressos na caixa da organização quando você os preencher (veja [Configurações do Recibo](giving-statements.md#statement-settings)).

:::info
A frase "sem bens ou serviços" (ou o seu próprio **Aviso fiscal**, se você tiver definido um) só é impressa quando todos os fundos da contribuição são marcados como dedutíveis de impostos. Se qualquer parte da contribuição tiver ido para um fundo não dedutível, como uma taxa de evento ou uma compra, o recibo omite essa frase para que seja lido como um pagamento, e não como uma contribuição beneficente.
:::

:::tip
As doações online já recebem automaticamente um e-mail de agradecimento, por isso o recibo é mais útil principalmente para as contribuições que você lança manualmente.
:::

## Próximos Passos {#next-steps}

- Revise os seus lançamentos usando os [Relatórios de Doações](donation-reports.md) para verificar a precisão
- Abra o registro de um doador para ver tudo o que ele contribuiu e imprimir um único recibo -- veja [Doações no Registro de uma Pessoa](person-giving.md)
- No fim do ano, gere os [Recibos de Doação](giving-statements.md) para os seus doadores
