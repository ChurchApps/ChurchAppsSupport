---
title: "Importar doações ausentes"
description: "Traga para os seus registros as doações do Stripe ou do Kingdom Funding que nunca chegaram ao B1 Admin, com uma importação que mostra uma prévia antes e marca cada uma como nova, já importada ou ignorada."
---

# Importar doações ausentes

<div class="article-intro">

Se você aceita doações online pelo Stripe ou pelo Kingdom Funding, a ferramenta Importar doações ausentes permite trazer as doações que o seu gateway de pagamento recebeu, mas que o B1 Admin nunca registrou, para que todos os seus dados de ofertas fiquem em um só lugar. É especialmente útil para capturar transações que não foram sincronizadas automaticamente.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Conclua a [Configuração de doações online](online-giving-setup.md) para conectar o Stripe ou o Kingdom Funding ao B1 Admin. O item de menu **Importar doações ausentes** e o link na página Lotes aparecem somente quando o gateway de doações da sua igreja é o Stripe ou o Kingdom Funding, e somente para pessoas que podem editar doações
- Confirme que você tem doações no seu painel do Stripe ou do Kingdom Funding para o período que deseja importar

</div>

## Como funciona

O processo de importação usa um fluxo em duas etapas: primeiro você faz uma prévia do que seria importado, depois confirma a importação. Essa abordagem de simulação permite revisar tudo antes que qualquer dado seja criado.

## Importando transações

1. No **B1 Admin**, acesse **Doações > Importar doações ausentes**. (Você também pode clicar em **Importar doações ausentes** no topo da página **Lotes**.)
2. A página **Importar doações ausentes** é aberta.
3. Em **Selecione o período**, defina a **Data inicial** e a **Data final** das transações que deseja importar. O período começa em 1º de janeiro deste ano até hoje.
4. Clique em **Pré-visualizar** para executar uma verificação de simulação. **Importar ausentes** permanece desativado até que a prévia encontre transações novas, e alterar qualquer uma das datas apaga a prévia, para que você visualize primeiro o novo período.

:::info Até onde o Stripe vai no histórico
No caso do Stripe, a lista vai até 1º de fevereiro de 2026 para doações únicas. Doações recorrentes só podem ser importadas dos últimos 30 dias aproximadamente, porque esse é o tempo que o Stripe mantém os registros de que o B1 precisa para elas. Uma cobrança recorrente mais antiga aparece como **Ignorada** mesmo que o B1 nunca a tenha registrado, então verifique o registro do doador e [adicione a doação manualmente](recording-donations.md) se ela estiver faltando.
:::

## Revisando a prévia

A prévia lista cada transação com o seu **ID do evento** (o evento do Stripe, ou o ID da transação do Kingdom Funding), o **Tipo**, o **Valor**, a **Data** e um **Status**:

- **Nova** -- esta transação ainda não foi importada e será incluída se você prosseguir.
- **Já importada** -- esta transação já existe no B1 Admin e será ignorada. O B1 faz a correspondência de três formas: o evento ou a transação já foi processado, o ID da transação está em uma doação (é assim que as doações bancárias que são compensadas dias depois são reconhecidas; a coluna **Observações** diz "Doação existente correspondida pelo ID da transação"), ou já existe uma doação com o mesmo valor, data e doador ("Doação existente correspondida por valor/data/pessoa").
- **Ignorada** -- esta transação não será importada. A coluna **Observações** informa o motivo:
  - "Evento de assinatura - tratado pela invoice.paid" (somente Stripe): a cobrança pertence a uma doação recorrente. O Stripe informa essas cobranças duas vezes, uma como cobrança e outra como fatura paga, e o B1 registra a fatura.
  - "Estornado no Stripe - não importado" ou "Contestado no Stripe - não importado": parte ou todo o valor foi devolvido, ou o banco do doador está contestando a cobrança. Se parte da doação deve contar, [adicione-a manualmente](recording-donations.md).
  - "Pagamento de inscrição em evento": o pagamento foi para um evento, não uma doação.

Cobranças com falha não aparecem na lista.

Um resumo no topo mostra o **Total** de eventos e quantos são **Novos**, **Já importados** e **Ignorados**. Se algum evento não puder ser lido, aparece uma contagem de **Erros**, e a linha do evento mostra a mensagem na coluna **Observações**.

:::info
A etapa de prévia não cria nenhum registro. É uma verificação somente leitura para que você confirme o que vai acontecer antes de efetivar.
:::

## Concluindo a importação

1. Revise os resultados da prévia e os totais do resumo.
2. Clique em **Importar ausentes** para importar todas as transações marcadas como **Novas**.
3. Após a conclusão da importação, a lista passa a ser **Resultados da importação**: cada transação que foi adicionada mostra **Importada**, e o resumo ganha uma contagem de **Importadas**. Uma transação que não pôde ser salva mostra **Erro** com o motivo em **Observações**; as demais são importadas normalmente.

As doações importadas são registradas em nome da pessoa vinculada ao cliente do Stripe ou ao método de pagamento salvo no Kingdom Funding (ou como anônimas, quando não há vínculo, para que você atribua o doador depois), no lote atual, e sem um nome em **Lançado por**. Uma doação do Kingdom Funding vai para os fundos da doação recorrente do doador quando ele tem uma, e para o Fundo Geral caso contrário.

## Dicas para usar Importar doações ausentes

- Execute a importação regularmente (semanal ou mensalmente) para manter seus registros atualizados.
- Se uma transação aparecer como **Já importada**, significa que o B1 Admin já tem um registro correspondente -- nenhuma ação é necessária.
- Use o filtro de período para focar em um intervalo específico se estiver procurando transações particulares.

:::tip
Depois de importar, visite a página de [Lotes](batches.md) para confirmar que as doações importadas aparecem corretamente e que os totais coincidem com o que você vê no seu painel do Stripe ou do Kingdom Funding.
:::

## Próximos passos

- Consulte os [Relatórios de doações](donation-reports.md) para revisar as transações importadas junto com os seus outros dados de ofertas
- Garanta que as doações importadas estão atribuídas aos [fundos](funds.md) corretos para [extratos de doações](giving-statements.md) precisos
