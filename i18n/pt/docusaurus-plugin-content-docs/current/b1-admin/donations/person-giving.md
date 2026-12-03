---
title: "Ofertas no registro de uma pessoa"
description: "Veja o histórico completo de ofertas de um doador no B1 Admin, imprima o extrato, exporte-o e gerencie as doações recorrentes e as formas de pagamento salvas a partir do registro da pessoa."
---

# Ofertas no registro de uma pessoa

<div class="article-intro">

Todo registro de pessoa no B1 Admin tem uma seção de ofertas. Ela mostra o que a pessoa (e a sua família) deu neste ano, abre um extrato completo de todas as contribuições registradas e permite que a equipe imprima um extrato, exporte o histórico, contribua em nome do doador e cuide das doações recorrentes e das formas de pagamento salvas do doador -- tudo sem sair do registro.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Ver doações** para ver as ofertas em um registro de pessoa. **Lançar uma doação** também exige **Editar doações** (veja [Quem pode ver o quê](index.md#who-can-see-what))
- As doações online precisam estar [configuradas](online-giving-setup.md) para que as ferramentas **Contribuir**, **Recorrente** e **Formas de pagamento** funcionem; o histórico, o extrato e o CSV também funcionam para doações em dinheiro e cheque

</div>

## O cartão de Doações

Abra uma pessoa em **Pessoas**. Entre os cartões do registro dela está **Doações**. Ele mostra:

- O total deste ano, seguido de "em 2026 · 12 doações". Se a pessoa morar em um núcleo familiar com outras pessoas, o total abrange todos os membros da família e a linha acrescenta "família inteira".
- Uma tabela curta com as doações mais recentes deste ano (até cinco), com a **Data**, o **Fundo** e o **Valor**. Quando mais de um membro da família contribuiu, uma coluna **Doado por** indica quem contribuiu. Abaixo da tabela, "mostrando as 5 mais recentes" indica quando há mais.
- Links para **Lançar uma doação** (se você tiver **Editar doações**; veja [Lançando uma doação pelo registro de uma pessoa](recording-donations.md#logging-a-gift-from-a-persons-record)), **Todos os anos** e **Extrato de 2026**, que abre o extrato deste ano na visualização de impressão.

Se ninguém do núcleo familiar tiver contribuído neste ano, o cartão diz "Nenhuma doação registrada em 2026." (ou "Nenhuma doação do núcleo familiar registrada em 2026.") e, quando houver ofertas mais antigas, "Última doação 3 de mar. de 2025." para que você distinga um doador que deixou de contribuir de alguém que nunca contribuiu.

:::info
Se a sua igreja ativou a [Privacidade de doações](../settings/church-settings.md#giving-privacy), o cartão diz "As ofertas estão ocultas nos registros de pessoas." e mostra um link **Mostrar ofertas** no lugar dos valores. Clique nele para carregar as ofertas desta pessoa; ele se oculta de novo quando você abrir outro registro.
:::

## A visão de ofertas {#the-giving-view}

Clique em **Todos os anos** para abrir a visão completa de ofertas da pessoa. Um link **Voltar** no topo retorna ao registro, e **Lançar uma doação** fica ao lado dele para quem tem **Editar doações**.

O extrato de **Ofertas** mostra:

- Um total em destaque para o ano selecionado e uma linha de resumo como "14 doações em 2026 · R$ 8.450,00 desde 2019" -- o segundo valor é tudo o que está registrado para esta pessoa.
- Botões de **Ano** para cada ano em que a pessoa contribuiu, além do ano atual e de **Todos os anos**. A visão abre no ano atual, ou no ano mais recente com doações, se não houver nenhuma neste ano. Se o ano do seu extrato não começar em janeiro, os botões usam anos de extrato, como **2025–2026** (veja [Mês de início do ano do extrato](giving-statements.md#statement-year-start-month)).
- As doações desse ano, uma linha por fundo para o qual a doação foi destinada, com **Lote** (um link **Ver lote** que abre o lote em que a doação foi registrada), **Data**, **Método** (com o número do cheque ou os dígitos do cartão), **Fundo**, **Observações** e **Valor**. Doações para fundos não dedutíveis são incluídas aqui, embora fiquem de fora dos extratos.

Ao lado do total em destaque estão as ações:

- **Extrato** -- imprime o extrato de ofertas do ano selecionado (oculto em **Todos os anos**). O extrato abre em uma visualização de impressão com os botões **Imprimir** e **Fechar** e volta ao registro depois que você imprime. Ele tem o mesmo layout de [Extratos de ofertas](giving-statements.md#whats-on-a-statement).
- **CSV** -- baixa as doações exibidas como `2026_donations.csv` (ou `all_donations.csv`), com as colunas amount, donationDate, fundName, method, methodDetails e notes.
- **Contribuir** -- contribui em nome do doador (exibido somente quando um provedor de ofertas está conectado).
- **Recorrente** -- as doações agendadas do doador.
- **Formas de pagamento** -- os cartões e contas bancárias salvos do doador.

Cada uma das três últimas abre no lugar do extrato, com um link de retorno **Ofertas** para voltar.

## Contribuindo em nome de um doador

Use **Contribuir** quando um doador ligar para fazer uma doação com cartão ou pedir que você cobre um cartão que ele tem cadastrado.

1. Clique em **Contribuir**. Escolha **Fazer uma doação** para uma contribuição única ou **Fazer uma doação recorrente** para uma programação.
2. Escolha uma forma de pagamento salva ou opte por informar um novo cartão. Com a caixa **Salvar este cartão para doações futuras** marcada, o novo cartão fica no registro do doador para a próxima vez.
3. Para uma doação recorrente, defina a **Data de início** e a **Frequência** (**Semanal**, **Quinzenal**, **Mensal**, **Trimestral** ou **Anual**).
4. Em **Fundo**, informe o valor de cada fundo, usando **Adicionar mais** para dividir a doação. Somente os fundos marcados como **Visível para doadores** são oferecidos aqui, da mesma forma que na página de ofertas.
5. Se o doador quiser cobrir a taxa de processamento, marque a caixa que diz "Eu generosamente acrescento ... para cobrir as taxas da transação para que você possa ficar com 100% da minha doação." (Se a sua igreja obriga o pagamento das taxas, o formulário mostra "Taxas de transação de ... são aplicadas." em vez disso; veja [Configurações de doação](giving-settings.md#transaction-fee-switch).) O **Valor total da doação** é atualizado conforme você avança.
6. Adicione as **Observações** que quiser e clique em **Visualizar doação**. A visualização lista o doador, o **Tipo de doação**, a **Data da doação** ou **Início em**, os **Fundos**, o **Método de pagamento**, qualquer **Taxa de transação** e o **Total**. Clique em **Doar** para cobrar o cartão.

A doação é cobrada pelo seu provedor e registrada em nome do doador como qualquer outra doação online, e o e-mail do doador recebe o e-mail automático de agradecimento (veja [E-mails para doadores](online-giving-setup.md#donor-emails)).

:::warning
Contribuir em nome de outra pessoa exige **Editar doações**. Sem essa permissão, o B1 registra a doação no *seu próprio* registro de pessoa, e não no do doador, mesmo que você tenha aberto o formulário a partir da página dele. O valor deve ser de pelo menos 0,50 na moeda da sua igreja.
:::

## Gerenciando as doações recorrentes de um doador

Clique em **Recorrente** para abrir **Doações recorrentes**. Cada doação agendada mostra a sua **Data de início**, o **Valor** (cada fundo e o **Total**), o **Intervalo** ("A cada 1 mês", "A cada 2 semanas" e assim por diante) e a **Forma de pagamento** (cartão ou nome do banco e os quatro últimos dígitos; "Forma de pagamento não encontrada." se o método usado na cobrança tiver sido removido).

Os ícones de cada linha dependem do seu provedor:

- **Editar** (lápis) -- exibido para o Stripe quando o doador tem pelo menos uma forma de pagamento salva. O formulário **Editar doação recorrente** permite alterar o **Método** (qual cartão ou conta bancária salvo será cobrado) e a **Frequência**. Clique em **Salvar**, ou em **Excluir** para cancelar a doação por aqui. O valor e os fundos não podem ser alterados; para alterá-los, cancele a doação e crie uma nova com **Contribuir**.
- **Pausar** / **Retomar** -- somente Stripe. Pausar interrompe as cobranças até que você retome; uma doação pausada é marcada como **Pausada**. Ambas pedem confirmação.
- **Cancelar** (ícone de lixeira) -- disponível para todos os provedores. Confirme "Tem certeza de que deseja cancelar esta doação recorrente?" e a programação é cancelada no provedor e removida da lista.

Alterar, pausar ou cancelar a doação recorrente de outra pessoa exige **Editar doações**. As programações da Kingdom Funding e da Paystack podem ser canceladas, mas não editadas nem pausadas. Uma programação do Stripe que o próprio Stripe cancela após cobranças falhas repetidas também desaparece desta lista; veja [Doações recorrentes que falharam](failed-gifts.md).

## Gerenciando as formas de pagamento de um doador {#managing-a-donors-payment-methods}

Clique em **Formas de pagamento** para abrir **Formas de pagamento**, uma lista dos cartões e contas bancárias salvos do doador com os quatro últimos dígitos ("Nenhuma forma de pagamento salva." quando não houver nenhuma). A lista só aparece quando o seu provedor consegue armazenar formas de pagamento (Stripe, Kingdom Funding ou Paystack); com o PayPal, a visão fica vazia.

- Clique no botão **+** e escolha **Adicionar cartão** ou **Adicionar conta bancária** (contas bancárias são oferecidas para o Stripe e a Kingdom Funding). Informe os dados no formulário que abrir e salve.
- Uma conta bancária adicionada sem verificação instantânea mostra um link **Verificar conta** até que os valores dos microdepósitos do doador sejam informados.
- Clique em **Editar** (lápis) em uma forma de pagamento para atualizá-la (Stripe) ou para **Excluí-la**. A exclusão pede confirmação.

Os controles de adicionar e editar aparecem para pessoas com a permissão **Editar configurações** (e para alguém que esteja vendo o próprio registro); salvar ou excluir uma forma de pagamento em nome de outra pessoa também exige **Editar doações**.

:::info
Um cartão ou conta bancária que uma das doações recorrentes ativas do doador usa para cobrança não pode ser excluído. Você verá "Esta forma de pagamento é usada por uma doação recorrente. Mova a doação para outra forma de pagamento e depois exclua esta." Altere primeiro o **Método** da doação recorrente, ou cancele-a. No caso do PayPal, o B1 não consegue verificar isso, e a exclusão prossegue.
:::

## Artigos relacionados

- [Lançando doações](recording-donations.md) -- registre doações em dinheiro, cheque e em espécie, incluindo **Lançar uma doação** a partir do registro da pessoa
- [Extratos de ofertas](giving-statements.md) -- extratos de fim de ano para todos os doadores e o que um extrato contém
- [Doações recorrentes que falharam](failed-gifts.md) -- cobranças recorrentes que o gateway não conseguiu cobrar
- [Configuração de doações online](online-giving-setup.md) -- conecte um provedor para que os membros possam contribuir online
- [Histórico de doações no B1.church](../../b1-church/giving/donation-history.md) -- o que o doador vê na sua própria página de Ofertas
