---
title: "Histórico de ofertas e extratos no B1.church"
sidebar_label: "Histórico de doações"
description: "Veja suas doações anteriores, filtre por ano e imprima extratos de contribuição para o imposto de renda na página Ofertas do portal de membros do B1.church."
---

# Histórico de doações

<div class="article-intro">

Quando você está conectado, pode ver um registro completo das suas doações anteriores e gerar extratos de contribuição para fins fiscais. Seu histórico de doações fica disponível na página **Ofertas** do portal de membros.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa estar [conectado](../getting-started/logging-in.md) à sua conta do B1.church.
- Você precisa ter feito pelo menos uma doação. Consulte [Fazendo uma doação](./making-donations.md) para começar.

</div>

## Vendo seu histórico {#viewing-your-history}

1. Entre na sua conta do B1.church.
2. Abra a página **Ofertas** (a aba **Doar** da sua igreja), ou toque em **Histórico** na seção **Ofertas** do seu [painel Início](../getting-started/navigating.md#home).
3. Toque em **Todo o histórico** para ver suas doações anteriores. (O link **Histórico** do Início abre essa visão diretamente.)

No topo, use as opções **Anos** para escolher um ano (ou **Todos**) e ver seu total naquele período, quantas contribuições ele inclui e quantas ainda estão pendentes. Se as doações daquele período foram feitas em mais de uma moeda, o total é convertido para a moeda da sua igreja e aparece a nota **Convertido às taxas de câmbio atuais** logo abaixo.

Abaixo do total, suas doações são agrupadas por mês (com o ano acrescentado quando você está vendo **Todos**), e cada uma mostra:

- **Fundo** -- Para qual fundo a doação foi direcionada (por exemplo, Fundo Geral, Fundo de Construção).
- **Data** e **Método** -- Quando a doação foi feita e como você pagou (por exemplo, "Cartão - Visa" ou "Banco - ACH").
- **Valor** -- O valor da doação, na moeda em que foi feita.

:::info
Doações que ainda estão sendo processadas mostram um selo **Pendente** abaixo do valor.
:::

Se você ainda não doou, a lista diz "Nenhuma transação recente" (e a seção **Atividade recente** da página Ofertas diz "Suas doações aparecerão aqui assim que você fizer a primeira contribuição."). Toque em **Voltar para Ofertas** para retornar à página Ofertas.

## Se sua igreja limita o histórico de ofertas {#if-your-church-limits-giving-history}

Sua igreja escolhe quanto do histórico de ofertas os membros podem ver -- veja [Extratos de ofertas](../../b1-admin/donations/giving-statements.md#what-members-see-in-b1church):

- **Todos os anos** (o padrão) -- Tudo nesta página está disponível.
- **Até um ano definido** -- As contribuições posteriores a esse ano não aparecem no seu histórico, nos totais nem nos extratos, e a página Ofertas mostra o total desse ano em vez do ano atual. Igrejas costumam fazer isso para segurar o ano corrente enquanto concluem correções.
- **Oculto** -- O total anual, a **Atividade recente**, **Todo o histórico** e **Imprimir extrato** são removidos da página Ofertas. Você ainda pode contribuir e gerenciar suas doações recorrentes e formas de pagamento.

Se você abrir um extrato de um ano que sua igreja ainda não liberou, verá: "Este extrato de ofertas não está disponível. Entre em contato com a sua igreja para obter uma cópia."

Sua igreja também pode adicionar uma **nota sobre ofertas** -- uma mensagem curta, como a política de reembolso. Ela aparece no topo da página Ofertas, no formulário de doação e em **Todo o histórico**, e é impressa na parte inferior dos seus extratos de ofertas.

## Se sua igreja não oferece ofertas online {#if-your-church-doesnt-offer-online-giving}

Mesmo que sua igreja não tenha configurado ofertas online, você ainda pode ver as contribuições que ela registrou para você, como dinheiro e cheques. Abra a página **Ofertas** estando conectado e você verá a nota "As ofertas online ainda não estão configuradas para esta igreja. Suas contribuições registradas e extratos estão abaixo." O total anual, a **Atividade recente**, **Todo o histórico** e **Imprimir extrato** funcionam normalmente. Os botões **Doar**, **Repetir última doação** e as seções **Recorrentes** e **Formas de pagamento** não aparecem. A seção **Ofertas** do seu painel Início também mostra seu total e o link **Histórico**, sem o botão **Doar**.

## Se o ano de extrato da sua igreja não é o ano civil {#if-your-churchs-statement-year-isnt-the-calendar-year}

Algumas igrejas organizam o ano de ofertas por um ano fiscal, como de julho a junho. Quando é o caso da sua, os anos na página Ofertas, em **Todo o histórico** e nos seus extratos são esses anos de extrato. Eles aparecem com os dois anos, como "2025–2026", e a linha de período do extrato informa as datas exatas, por exemplo "Período: 1º de jul de 2025 - 30 de jun de 2026". Cada doação é contada no ano de extrato em que cai. Sua igreja define isso no B1 Admin (veja [Mês de início do ano de extrato](../../b1-admin/donations/giving-statements.md#statement-year-start-month)).

## Exportando e imprimindo extratos {#exporting-and-printing-statements}

Toque em **Imprimir extrato** no topo da página Ofertas para abrir um extrato de contribuição para impressão, referente ao ano atual (ou ao ano mais recente liberado pela sua igreja), em uma nova aba. O botão aparece assim que você tiver pelo menos uma contribuição registrada. Para imprimir outro ano, abra **Todo o histórico**, escolha o ano e toque em **Imprimir extrato** ao lado do total (ele não é oferecido enquanto **Todos** estiver selecionado). A página abre automaticamente a caixa de impressão do seu navegador; ao fechá-la, você volta à página Ofertas.

O extrato fica centralizado na página e começa com o logotipo da sua igreja (quando ela tiver enviado um), o título "Extrato anual de ofertas de *ano*", o período que cobre ("Período: 1º de jan - 31 de dez", a menos que sua igreja use outro ano de extrato) e a data de emissão. Abaixo, seu nome, endereço, celular e e-mail (com o número de doador, se a sua igreja tiver lhe atribuído um) aparecem ao lado do nome e do endereço da sua igreja (e do CNPJ, se ela tiver informado), seguidos de um resumo com o total das suas contribuições e um total por fundo, e de uma tabela com todas as doações, com data, método, fundo e valor. Se alguma das suas contribuições daquele ano tiver um memorando (a observação digitada ao doar online, ou uma que a igreja tenha acrescentado), uma coluna **Memorando** o mostra ao lado do fundo. Na parte inferior, uma nota confirma que o extrato abrange todas as contribuições que a igreja recebeu de você naquele ano, seguida de um breve aviso de que a igreja é uma organização sem fins lucrativos registrada e de que nenhum bem ou serviço foi fornecido em troca das contribuições, além de benefícios religiosos intangíveis. Sua igreja pode substituir esse aviso pelo texto próprio. A nota sobre ofertas da sua igreja, se houver, é impressa depois disso.

Igrejas fora dos Estados Unidos podem escolher um formato de recibo específico do país no B1 Admin. Um extrato canadense tem o título **Recibo Oficial para Fins de Imposto de Renda** e acrescenta um número de recibo, o número de registro de caridade da igreja, a data e o local de emissão, o valor elegível das suas contribuições, as doações não elegíveis a recibo e uma linha de assinatura; um extrato australiano tem o título **Recibo de Doação** e mostra o ABN da igreja e a sua condição de destinatária de doações dedutíveis.

:::tip
Imprima seu extrato no começo do novo ano, antes de precisar dele para a declaração de imposto de renda, enquanto as doações do ano anterior ainda estão frescas no seu histórico.
:::

## Doações recorrentes {#recurring-donations}

Se você tiver contribuições agendadas, a seção **Recorrentes** da página Ofertas lista cada uma com o valor e o fundo ("$50.00 · Fundo Geral") e o intervalo e a forma de pagamento ("A cada 1 mês · Visa ****4242"); mostra "Nenhuma doação recorrente." quando você não tem nenhuma. Toque em **Gerenciar** para abrir **Contribuições recorrentes e formas de pagamento**.

A tabela **Doações recorrentes** lá lista a **Data de início**, o **Valor** (por fundo, com um total), o **Intervalo** e a **Forma de pagamento** de cada contribuição, com ícones à direita:

- **Lápis** (somente Stripe) -- abre **Editar doação recorrente**, onde você pode alterar o **Método** (outro cartão ou conta bancária salvos) e a **Frequência**, e depois **Salvar** ("Doação recorrente atualizada."). O valor, o fundo e a data de início não podem ser editados -- cancele a contribuição e crie uma nova.
- **Pausar** (somente Stripe) -- pergunta "Tem certeza de que deseja pausar esta doação recorrente?" As ofertas ficam suspensas até que você clique no mesmo ícone para **retomar**; uma doação pausada aparece marcada como **Pausada** na lista.
- **Lixeira** -- pergunta "Tem certeza de que deseja cancelar esta doação recorrente?" e a cancela ("Doação recorrente cancelada.").

Doações recorrentes feitas por Paystack, Kingdom Funding ou PayPal só podem ser canceladas aqui, não editadas nem pausadas.

:::info
A equipe da igreja com acesso às ofertas também pode editar, pausar ou cancelar sua contribuição recorrente e atualizar suas formas de pagamento a partir do seu registro no B1 Admin, então pode perguntar ao escritório se ficar travado. Veja [Doações no registro da pessoa](../../b1-admin/donations/person-giving.md).
:::

## Gerenciando formas de pagamento {#managing-payment-methods}

Toque em **Gerenciar** na seção **Formas de pagamento** para abrir a caixa **Formas de pagamento**. Clique no ícone **+** para **Adicionar cartão** ou, para igrejas que usam Stripe ou Kingdom Funding, **Adicionar conta bancária**:

- **Adicionar cartão** -- informe o cartão em **Adicionar novo cartão** e salve ("Cartão adicionado com sucesso."). Depois, clique no lápis ao lado de um cartão para atualizar o **Mês de validade** e o **Ano de validade**.
- **Adicionar conta bancária** (Stripe) -- **Conectar conta bancária** faz você entrar no seu banco pelo Stripe Financial Connections ("Suas credenciais bancárias nunca são compartilhadas conosco."). A maioria dos bancos verifica na hora; se o seu não conseguir, a conta é adicionada com uma nota para conferir o extrato em busca de dois pequenos microdepósitos. Quando eles chegarem, clique em **Verificar conta** ao lado da conta bancária, informe os valores do **Primeiro depósito** e do **Segundo depósito** e salve ("Conta bancária verificada."). Até lá, a conta não pode ser usada para uma doação. O lápis de uma conta bancária permite corrigir o **Nome do titular da conta** e se o titular é **Pessoa física** ou **Pessoa jurídica**.
- **Excluir** -- o ícone de lixeira pergunta "Tem certeza de que deseja excluir esta forma de pagamento?" e a remove.

As igrejas que usam Paystack salvam um cartão quando você marca **Salvar este cartão** ao doar; igrejas que usam PayPal ou PawaPay (dinheiro móvel) não têm formas de pagamento salvas para gerenciar.

:::info
Você não pode excluir um cartão ou conta bancária que seja usado por uma de suas doações recorrentes. Você verá "Esta forma de pagamento é usada por uma doação recorrente. Mude a doação para outra forma de pagamento e depois exclua esta." Edite a doação recorrente para usar outra forma de pagamento (ou cancele-a) e então exclua a antiga.
:::

## Próximos passos {#next-steps}

- [Fazendo uma doação](./making-donations.md) -- Aprenda a fazer uma contribuição única ou recorrente
