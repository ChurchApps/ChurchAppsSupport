---
title: "Doações"
description: "Registre, organize e gere relatórios das doações da igreja no B1 Admin, desde os lotes, fundos e campanhas até os recibos de fim de ano e as doações online."
---

# Doações

<div class="article-intro">

A seção de Doações no B1 Admin oferece tudo o que você precisa para gerenciar as doações da sua igreja. Desde o registro das ofertas semanais até a geração dos recibos fiscais de fim de ano, todas as ferramentas de doação estão organizadas em um só lugar, para que você tenha controle sobre as finanças da igreja.

</div>

## Subseções {#sub-sections}

Você encontrará as seguintes páginas na seção de Doações:

### Resumo {#summary}

A página **Resumo** oferece uma visão geral visual de toda a atividade de doações. Ela exibe gráficos e relatórios filtrados para que você veja rapidamente as tendências de doação na sua igreja. Veja [Relatórios de Doações](donation-reports.md) para mais detalhes sobre o uso das ferramentas de resumo e relatório.

### Lotes {#batches}

Os **[Lotes](batches.md)** permitem agrupar as doações -- por exemplo, todos os cheques e o dinheiro arrecadados em uma oferta de domingo. Cada lote acompanha a quantidade de doações e o valor total, para facilitar a conciliação. Depois que um lote é contado, quem tem a permissão **Editar Doações** pode fechá-lo, para que os voluntários da contagem não possam mais alterá-lo. Voluntários com somente a permissão **Lançar Doações** veem os lotes abertos, os abrem e lançam doações neles, sem ver os lotes fechados nem o restante da seção de Doações.

### Fundos {#funds}

Os **[Fundos](funds.md)** categorizam as suas doações por finalidade. Exemplos comuns incluem Fundo Geral, Fundo de Construção e Missões. Você pode marcar cada fundo como dedutível de impostos ou não.

### Campanhas {#campaigns}

As **[Campanhas](campaigns.md)** acompanham uma arrecadação em direção a uma meta, com as promessas dos membros ao lado das contribuições efetivas para o fundo da campanha.

### Recibos de Doação {#giving-statements}

A página **[Recibos de Doação](giving-statements.md)** gera os recibos de doação de fim de ano para os seus doadores. Você pode baixar arquivos CSV individuais ou imprimir todos os recibos de uma só vez.

### Doações Não Concluídas {#failed-gifts}

**[Doações não concluídas](failed-gifts.md)** lista as doações online recorrentes que o gateway de pagamento não conseguiu cobrar, com o doador, o valor, a data e a mensagem do gateway, além de um botão **Tentar novamente**. O B1 avisa o doador por e-mail enquanto a doação não for paga.

### Importação do Stripe {#stripe-import}

Se você aceita doações online pelo Stripe, a ferramenta de **[Importação do Stripe](stripe-import.md)** permite trazer essas transações para o B1 Admin, para que tudo fique em um único sistema.

## Doações no registro da pessoa {#giving-on-a-persons-record}

Fora da seção de Doações, todo registro de pessoa em **Pessoas** tem um card **Doações** com as contribuições deste ano e uma visão completa de doações por trás dele: todas as doações registradas, um **Recibo** imprimível de qualquer ano, uma exportação em **CSV** e ferramentas para dar em nome do doador e gerenciar as doações recorrentes e os métodos de pagamento salvos. Veja [Doações no Registro da Pessoa](person-giving.md).

## Doações Online {#online-giving}

O B1 Admin se integra ao **Stripe**, ao **Kingdom Funding** e ao **Paystack** para receber doações online. Depois de configurado, os membros podem contribuir pelo seu site B1.church, e essas doações aparecem automaticamente nos seus registros. Veja [Configuração de Doações Online](online-giving-setup.md) para começar, e a [Referência de configurações de doações](giving-settings.md) para o que cada campo em **Configurações > Doações** faz.

## Quem pode ver o quê {#who-can-see-what}

O acesso à seção de Doações é controlado pelas permissões de **Doações** em [Funções e Permissões](../settings/roles-permissions.md):

| Página ou ação | Permissão necessária |
|----------------|----------------------|
| Painel de **Resumo**, lista de **Fundos**, **Campanhas**, **Recibos de Doação** | **Ver Resumos de Doações** |
| Visão de **Doadores inativos** e as doações da página de Recibos de Doação | **Ver Doações** |
| Lista de **Lotes** | **Ver Resumos de Doações**; **Lançar Doações** sozinha vê somente os lotes abertos, sem os botões **Imprimir** ou **Exportar** |
| Abrir um lote e ver as doações nele | **Ver Doações**, ou **Lançar Doações** enquanto o lote estiver aberto |
| A página de detalhes de um fundo, o **Link de doação** de um fundo, imprimir um recibo, **Imprimir** todos os lotes | **Ver Doações** |
| Adicionar lotes e lançar doações em lotes abertos | **Lançar Doações** (ou **Editar Doações**) |
| Fechar ou reabrir um lote, excluir um lote, editar fundos e campanhas, adicionar promessas, estornar, **Registrar uma doação**, dar em nome de um doador | **Editar Doações** |
| Página de **Doações não concluídas** | **Ver Doações**; **Tentar novamente** exige **Editar Doações** |
| **Importação do Stripe** | **Editar Doações**, e o provedor da igreja deve ser o Stripe |
| Doações no registro de uma pessoa | **Ver Doações**; **Registrar uma doação** exige **Editar Doações** |
| **Configurações > Doações** e **Privacidade de doações** | **Editar configurações** |

Quem tem **Lançar Doações**, mas não **Ver Resumos de Doações**, vê apenas **Lotes** em **Doações** no menu, e somente os lotes que ainda estão abertos.

:::tip
Se você é novo com doações no B1 Admin, comece [configurando os seus fundos](funds.md), depois [crie o seu primeiro lote](batches.md) e [registre as doações](recording-donations.md) nele.
:::

## Próximos Passos {#next-steps}

- [Registrando Doações](recording-donations.md) -- lance doações em um lote
- [Doações no Registro da Pessoa](person-giving.md) -- o histórico, o recibo, as doações recorrentes e os métodos de pagamento de um doador
- [Lotes de Doações](batches.md) -- organize as doações em grupos
- [Gerenciando Fundos](funds.md) -- configure e gerencie as categorias de doação
- [Campanhas e Promessas](campaigns.md) -- acompanhe uma meta de arrecadação e as promessas dos membros
- [Recibos de Doação](giving-statements.md) -- gere os recibos fiscais para os doadores
- [Configuração de Doações Online](online-giving-setup.md) -- conecte o Stripe, o Kingdom Funding ou o Paystack
- [Referência de configurações de doações](giving-settings.md) -- cada campo em Configurações > Doações
- [Doações recorrentes não concluídas](failed-gifts.md) -- tente novamente cobranças recusadas e acompanhe os doadores
- [Suporte a múltiplas moedas](multi-currency.md) -- doações e totais em mais de uma moeda
- [Importação do Stripe](stripe-import.md) -- importe transações online
- [Relatórios de Doações](donation-reports.md) -- visualize e filtre os resumos de doações
