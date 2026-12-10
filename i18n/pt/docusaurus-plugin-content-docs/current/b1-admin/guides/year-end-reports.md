---
title: "Guia: Gerar Relatórios de Ofertas de Fim de Ano"
description: "No B1 Admin, finalize os registros de doações do ano, verifique as configurações fiscais dos fundos e gere extratos de ofertas dedutíveis de imposto para todos os doadores."
---

# Gerar Relatórios de Ofertas de Fim de Ano

<div class="article-intro">

Acompanhe o processo de fim de ano para finalizar os registros de doações, verificar as configurações dos fundos e gerar extratos de ofertas dedutíveis de imposto para todos os doadores. Normalmente, isso é feito no início de janeiro, referente ao ano civil anterior. Se o ano fiscal da sua igreja começar em outro mês, defina **Ano do extrato começa em** (Passo 4) e execute este processo depois que esse ano fiscal for encerrado.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Conta no B1 Admin com acesso financeiro
- Doações registradas ao longo do ano (online via Stripe e/ou lançadas manualmente)
- Acesso à sua conta no Stripe, caso você aceite doações online

</div>

## Passo 1: Importar as Transações Online Finais

Certifique-se de que todas as doações online do fim do ano estão no seu sistema.

Siga o guia [Importar Ofertas Faltantes](../donations/stripe-import.md) para:

1. No [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu), escolha **Doações > Importar Ofertas Faltantes** (aparece somente quando o seu provedor de ofertas é Stripe ou Kingdom Funding)
2. Defina a **Data inicial** e a **Data final** para cobrir o fim do ano (por exemplo, 1º a 31 de dezembro)
3. Clique em **Pré-visualizar** primeiro para revisar e depois em **Importar Faltantes** para concluir

:::warning
Execute esta importação antes de gerar os extratos. Qualquer transação que você não tenha importado não aparecerá nos extratos dos doadores.
:::

## Passo 2: Revisar os Relatórios de Doações

Verifique se os seus registros estão corretos antes de gerar os extratos.

Siga o guia [Relatórios de Doações](../donations/donation-reports.md) para:

1. No menu de atalhos, escolha **Doações > Resumo**, defina a **Data inicial** e a **Data final** em **Filtrar Relatório** para o ano inteiro e clique em **Gerar Relatório**
2. Revise os totais por fundo e compare com os seus extratos bancários para identificar divergências. Clique em **Opções de download** e escolha **Resumo** para obter um CSV
3. Abra lotes individuais em **Doações > Lotes** para verificar os detalhes por doador, se necessário

## Passo 3: Verificar a Situação Fiscal dos Fundos

Confirme que a configuração de dedutibilidade fiscal de cada fundo está correta para que os extratos sejam precisos.

Siga o guia [Fundos](../donations/funds.md) para:

1. No menu de atalhos, escolha **Doações > Fundos** e verifique a **Situação Fiscal** de cada fundo
2. Clique em **Editar** em um fundo para alterar a configuração **Dedutível de imposto**

:::info
Somente doações para fundos marcados como dedutíveis de imposto aparecerão nos extratos de ofertas. Se um fundo deveria ser dedutível, mas não está marcado dessa forma, atualize-o antes de gerar os extratos.
:::

## Passo 4: Gerar os Extratos de Ofertas

Crie os extratos oficiais de ofertas para os seus doadores.

Siga o guia [Extratos de Ofertas](../donations/giving-statements.md) para:

1. No menu de atalhos, escolha **Doações > Extratos de Ofertas**
2. Clique em **Formato do extrato** e confira as [configurações do extrato](../donations/giving-statements.md#statement-settings) antes de imprimir: **CNPJ/Tax ID** e **Endereço da organização** (impressos no extrato Padrão quando preenchidos), **Aviso fiscal** (seu próprio texto no lugar da frase padrão de "nenhum bem ou serviço"), e **Ano do extrato começa em** (janeiro, a menos que o ano fiscal da sua igreja comece em outro mês). Igrejas no Canadá, na Austrália ou na Nova Zelândia também podem alternar o **Formato do extrato** para o layout oficial de recibo do seu país
3. De volta à página de Extratos de Ofertas, selecione o **Ano** e revise as estatísticas de resumo
4. Escolha o método de download:
   - **Baixar ZIP** -- arquivos CSV individuais, um por doador
   - **Imprimir tudo** -- visualização para impressão, com cada extrato em uma nova página e o logotipo da sua igreja no topo (caso você tenha enviado um)

:::tip
Gere os extratos no início de janeiro, enquanto os registros estão frescos. Isso dá tempo para corrigir eventuais problemas antes de enviá-los pelo correio.
:::

## Passo 5: Distribuir aos Doadores

Leve os extratos às mãos dos seus doadores.

1. Imprima e envie os extratos pelo correio, ou envie por e-mail os CSVs individuais aos doadores
2. Os membros também podem ver o próprio histórico de ofertas e imprimir extratos em [B1.church ou no B1 App](../../b1-church/giving/donation-history.md)

## Pronto!

Seus relatórios de ofertas de fim de ano estão concluídos. Os doadores têm seus extratos dedutíveis de imposto, e os registros financeiros do ano estão finalizados.

## Artigos Relacionados

- [Importar Ofertas Faltantes](../donations/stripe-import.md) -- importar transações online
- [Relatórios de Doações](../donations/donation-reports.md) -- visualizar tendências e totais de ofertas
- [Fundos](../donations/funds.md) -- gerenciar fundos e configurações de dedutibilidade fiscal
- [Extratos de Ofertas](../donations/giving-statements.md) -- gerar extratos de fim de ano, e veja [o que está em um extrato](../donations/giving-statements.md#whats-on-a-statement)
- [Registrando Doações](../donations/recording-donations.md) — lançar manualmente doações em dinheiro/cheque
- [Histórico de Doações (Web)](../../b1-church/giving/donation-history.md) — visão de autoatendimento para o membro
- [Guia de Configuração de Ofertas Online](./online-giving.md) — configuração inicial do Stripe e das ofertas
