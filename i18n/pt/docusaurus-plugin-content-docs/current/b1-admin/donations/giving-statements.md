---
title: "Recibos de Doação"
description: "Crie os recibos de doação de fim de ano para cada doador no B1 Admin e, em seguida, baixe-os como arquivos CSV ou imprima-os para envio pelo correio, com os totais dedutíveis de impostos."
---

# Recibos de Doação

<div class="article-intro">

No fim de cada ano, os seus doadores precisam de um resumo das doações dedutíveis de impostos para os próprios registros. O B1 Admin facilita a geração desses recibos para todos os doadores de uma só vez, economizando horas de trabalho manual.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Verifique se os seus [fundos](funds.md) estão corretamente marcados como **Dedutível de impostos** -- somente as doações para fundos dedutíveis aparecem nos recibos
- Certifique-se de que todas as doações foram [registradas](recording-donations.md) e que as transações online foram [importadas do Stripe](stripe-import.md)
- Você precisa da permissão **Ver Resumos de Doações** para abrir a página, e **Ver Doações** para carregar as doações do ano; alterar as configurações dos recibos exige **Editar Configurações**

</div>

## Acessando os Recibos de Doação

1. No **B1 Admin**, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo) e expanda **Doações**.
2. Clique em **Recibos de Doação**. A página **Recibos de Doação em Lote** é aberta.

## Gerando os Recibos

1. No painel **Selecionar ano**, escolha o **Ano** no menu suspenso. Você pode escolher o ano atual ou qualquer um dos cinco anos anteriores. Se o ano do seu recibo não começar em janeiro (veja [Mês de início do ano do recibo](#statement-year-start-month)), cada opção mostra o período completo, como "julho de 2025 – junho de 2026".
2. A página carrega somente as doações com data desse ano (de 1º de janeiro a 31 de dezembro, a menos que você tenha alterado o mês de início), por isso abre rapidamente, mesmo que a sua igreja tenha muitos anos de histórico de doações. Quando você escolhe outro ano, o resumo é atualizado com as doações desse ano. O painel **Resumo**, abaixo do ano, mostra estatísticas desse período, contando as mesmas contribuições que os recibos incluem (contribuições feitas somente a fundos não dedutíveis ficam de fora):
   - **Total de doadores** -- o número de pessoas que contribuíram
   - **Total de doações** -- o número de registros de doação individuais
   - **Valor total** -- o valor somado das contribuições delas

## Baixando os Recibos

O painel **Opções de download** oferece duas formas de entregar os recibos aos seus doadores:

### Baixar como Arquivos CSV

Em **Arquivos CSV individuais**, clique em **Baixar ZIP** (o botão mostra a quantidade de arquivos) para baixar um arquivo ZIP com um arquivo CSV individual para cada doador. Isso é útil se você quiser enviar os recibos por e-mail individualmente ou importá-los em outro sistema.

O ZIP se chama `giving_statements_2026.zip`. Dentro, cada arquivo se chama `Sobrenome_Nome_<id da pessoa>_2026_donations.csv` e tem uma linha por fundo para o qual o doador contribuiu em cada doação, com as colunas `amount`, `donationDate`, `fundName`, `method`, `methodDetails` e `memo`. As observações internas não são incluídas. Doações anônimas não têm doador e não estão no ZIP.

### Imprimir Todos os Recibos

Em **Recibos para impressão**, clique em **Imprimir todos** (o botão mostra a quantidade de recibos) para abrir, no navegador, uma visualização para impressão do recibo de cada doador para o ano selecionado. Enquanto carrega, você verá "Carregando recibos..."; depois clique em **Imprimir** no canto superior direito (ou use a função de impressão do navegador) para enviá-los a uma impressora, ou em **Fechar** para voltar. Cada recibo começa em uma nova página, prontos para serem dobrados e enviados pelo correio, e os recibos seguem a ordem do sobrenome do doador e depois do nome. Quando a caixa de impressão se fecha, a página volta sozinha para Recibos de Doação.

Se você tiver enviado um **Logotipo para Fundo Claro** em [Site > Aparência](../website/appearance.md), ele é impresso centralizado no topo de cada recibo, acima do título do recibo. Isso vale para **Imprimir todos**, para o recibo de um único doador impresso a partir do registro dele e para os recibos que os próprios membros imprimem na página **Doações** do B1.church.

:::tip
Gere os seus recibos logo no início de janeiro, enquanto os registros estão recentes. Confira com atenção se os seus fundos estão corretamente marcados como dedutíveis de impostos antes de gerar os recibos -- somente as doações para fundos dedutíveis são incluídas.
:::

:::info
Os recibos de doação incluem apenas as doações atribuídas a fundos com a configuração **Dedutível de impostos** ativada. Se um fundo não estiver marcado como dedutível, as doações dele não aparecerão no recibo. Você pode gerenciar essa configuração na página de [Fundos](funds.md).
:::

## O Que Há em um Recibo {#whats-on-a-statement}

Todo recibo -- de **Imprimir todos**, do **Recibo** de um único doador na [ficha da pessoa](person-giving.md#the-giving-view) ou o que um membro imprime no B1.church -- usa o mesmo layout:

1. O logotipo da sua igreja (se enviado) e o título **Recibo Anual de Doações 2026**, a linha do período ("Período: 1 jan - 31 dez 2026", ou as datas exatas para um ano de recibo que não começa em janeiro) e a data e a hora em que foi emitido.
2. **Informações do doador** -- o nome do doador, endereço, celular, e-mail e **Número do doador**, quando ele tiver um -- ao lado de **Organização**, o nome e o endereço da sua igreja (ou o **Endereço da organização** e o **CNPJ / Identificação fiscal** das configurações do recibo).
3. Para os formatos do Canadá, da Austrália e da Nova Zelândia, o bloco do recibo oficial.
4. **Resumo do recibo** -- o valor de **Total de contribuições** e uma tabela **Detalhamento por fundo** com o total dado a cada fundo.
5. **Detalhes das contribuições** -- todas as doações com a **Data**, o **Método**, o **Fundo**, o **Memorando** (somente quando pelo menos uma doação tem um) e o **Valor**, terminando em uma linha **Total de contribuições**.
6. **Andamento de promessas** -- somente para doadores com uma promessa em uma [campanha](campaigns.md) ou doações a um fundo de campanha: cada **Campanha** com o valor **Prometido**, o valor **Doado** e a **Situação** da promessa.
7. Uma **Observação** informando que o recibo resume as contribuições recebidas durante o ano, o aviso fiscal e a sua **Observação de doação**, se você tiver definido uma.

Uma doação que foi somente para fundos não dedutíveis fica totalmente de fora. Uma doação dividida entre um fundo dedutível e um não dedutível aparece com as duas linhas e, nos formatos dos países, a parte não dedutível é informada separadamente como "Contribuições não elegíveis para recibo fiscal".

## Configurações do Recibo {#statement-settings}

Clique em **Formato do recibo** no topo da página Recibos de Doação, ou acesse **Configurações** e clique em editar na seção **Doações**. Os campos do recibo estão em **Taxas e recibos**. Clique em **Salvar** quando terminar. Essas configurações valem para **Imprimir todos**, para o recibo de um único doador impresso a partir do registro dele, para os recibos de uma única doação e para os recibos que os membros imprimem no B1.church.

### Identificação fiscal e endereço da organização {#tax-id-and-organization-address}

No formato **Padrão**, preencha **Identificação fiscal** (o seu CNPJ ou outro número fiscal) e o **Endereço da organização** para imprimi-los em todos os recibos:

- O **Endereço da organização** substitui o endereço da igreja, do perfil da igreja, na caixa Organização no topo do recibo. Deixe em branco para continuar usando o endereço do perfil da igreja.
- A **Identificação fiscal** é impressa abaixo do endereço como "Identificação fiscal: ..." Se deixá-la em branco, nenhuma linha de identificação fiscal é impressa.

Para os formatos do Canadá, da Austrália e da Nova Zelândia, a mesma caixa tem o rótulo do número de registro do seu país e os dois valores são impressos no bloco do recibo oficial (veja abaixo).

### Aviso fiscal {#tax-disclaimer}

Todo recibo termina com uma frase padrão informando que a sua igreja é uma entidade sem fins lucrativos registrada e que nenhum bem ou serviço foi dado em troca das contribuições, além de benefícios religiosos intangíveis. Para usar o seu próprio texto, digite-o em **Aviso fiscal**. O seu texto substitui a frase padrão nos recibos. Digite `{churchName}` onde quiser que o nome da sua igreja seja preenchido. Deixe a caixa em branco para manter o texto padrão.

O aviso é impresso como texto simples, e as quebras de linha são mantidas. Em um recibo de uma única doação, ele segue a mesma regra da frase padrão: é omitido quando qualquer parte da doação foi para um fundo que não é dedutível de impostos.

### Mês de início do ano do recibo {#statement-year-start-month}

Se o seu ano fiscal ou de exercício não seguir o ano civil, defina **O ano do recibo começa em** com o primeiro mês dele, por exemplo **julho** para um ano de julho a junho. A configuração começa em **janeiro**, e igrejas que a deixarem assim não verão nenhuma mudança.

Com outro mês escolhido:

- Um ano de recibo recebe o nome do ano em que começa. Com início em julho, "2025" abrange de 1º de julho de 2025 a 30 de junho de 2026, e é exibido como "2025–2026".
- O título do recibo fica "Recibo Anual de Doações 2025–2026" e a linha do período mostra as datas exatas, como "Período: 1 jul 2025 - 30 jun 2026".
- A lista **Ano** desta página, os botões de ano na visão de doações da pessoa em **Pessoas**, a lista **Histórico de doações do membro** e o histórico e os recibos dos membros no B1.church usam todos esses anos de recibo.

Os recibos de uma única doação não são afetados, pois cobrem apenas uma doação.

## Números de doador nos recibos

Se uma pessoa tiver um **Número do doador** no [registro dela](../people/adding-people.md), ele é impresso abaixo do nome e do endereço como "Número do doador: ..." no recibo dela, em **Imprimir todos** e nos recibos de uma única doação. Os membros também o veem nos recibos que imprimem pelo B1.church. Pessoas sem número de doador são impressas como antes.

## Memorandos de doações nos recibos

Cada recibo lista todas as doações com a data, o método, o fundo e o valor. Quando pelo menos uma doação de um recibo tem um **Memorando**, uma coluna **Memorando** é adicionada após o fundo, para que o doador veja a finalidade de cada doação. Recibos sem memorandos mantêm o layout de quatro colunas. As **Observações** de uma doação são internas e nunca aparecem no recibo. Os arquivos CSV do ZIP incluem o memorando como última coluna.

Para indicar uma finalidade no recibo, informe-a como o **Memorando** da doação ao [registrar a doação](recording-donations.md), ou crie um [fundo](funds.md) próprio se quiser que ela seja totalizada separadamente.

## Ofertas em espécie nos extratos {#in-kind-gifts}

Uma oferta em espécie [registrada sem valor](recording-donations.md#in-kind-gifts) aparece com o item na coluna **Método** ("In-Kind - Upright piano") e com o **Valor** vazio. Ela não soma nada ao **Total de contribuições**, e um fundo que recebeu apenas esse tipo de oferta fica fora do **Detalhamento por fundo**. Os recibos de uma única oferta e o extrato que um membro imprime no B1.church funcionam da mesma forma. Nos arquivos CSV do ZIP, o valor é 0 e o item está na coluna `methodDetails`. Uma oferta em espécie registrada com valor imprime esse valor e entra nos totais.

## Formatos de recibo para Canadá, Austrália e Nova Zelândia {#receipt-formats-for-canada-australia-and-new-zealand}

Igrejas fora dos Estados Unidos podem alterar o recibo para o layout oficial de recibo do seu país. Abra as [configurações do recibo](#statement-settings) e defina **Formato do recibo** (que começa em **Padrão**) como **Canadá - recibo oficial da CRA**, **Austrália** ou **Nova Zelândia**; em seguida, preencha os campos desse formato: o seu número de registro (**Número de registro da CRA**, **ABN** ou **Número de registro de entidade beneficente da NZ**), o **Endereço da organização**, o **Nome do signatário autorizado** e, para o Canadá, a **Cidade de emissão**. Clique em **Salvar**.

Os recibos passam então a conter o texto que a sua autoridade tributária espera (no caso do Canadá, "Recibo Oficial para Fins de Imposto de Renda", com a referência da CRA), um número de recibo no formato `YEAR-DONORID`, o valor elegível contado apenas a partir de fundos dedutíveis e uma linha separada para quaisquer contribuições a fundos não dedutíveis. Os doadores veem o mesmo bloco de recibo quando imprimem o próprio recibo pelo B1.church.

## O que os membros veem no B1.church {#what-members-see-in-b1church}

A mesma seção **Doações** das configurações controla o que os membros veem na própria página de doações do B1.church:

- **Histórico de doações do membro** escolhe quais anos os membros podem ver. **Todos os anos** é o padrão. **Até 2025** (ou qualquer outro ano, exibido como **Até 2025–2026** quando o [ano do recibo](#statement-year-start-month) não começar em janeiro) para nesse ano, e os membros não podem visualizar nem imprimir um ano posterior até que você permita. Use essa opção para reter o ano atual enquanto você finaliza correções e reembolsos. **Oculto** remove completamente o histórico de doações, os totais anuais e a impressão de recibos. Os membros continuam podendo contribuir.
- **Observação de doação** é uma breve mensagem exibida na página de doações do membro e no histórico, e impressa no rodapé de cada recibo de doação, inclusive dos recibos que você imprime aqui. Use-a para informações como a sua política de reembolso.

Essas configurações só alteram o que os membros veem. Você ainda pode imprimir qualquer ano nesta página.

## Próximos Passos

Se você precisar revisar os detalhes das doações antes de gerar os recibos, visite a página de [Relatórios de Doações](donation-reports.md) ou verifique os [lotes](batches.md) individuais. Para imprimir ou reimprimir o recibo de um doador, abra o registro dele e use **Recibo** na visão de doações -- veja [Doações no Registro de uma Pessoa](person-giving.md). Todas as configurações do recibo também estão listadas na [Referência de configurações de doações](giving-settings.md#statement-fields).
