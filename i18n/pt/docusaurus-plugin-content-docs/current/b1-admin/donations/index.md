---
title: "Doações"
description: "Registre, organize e gere relatórios sobre as contribuições da igreja no B1 Admin, de lotes, fundos e campanhas a declarações anuais e contribuições online."
---

# Doações

<div class="article-intro">

A seção Doações do B1 Admin oferece tudo o que você precisa para gerenciar as contribuições da sua igreja. Desde o registro das ofertas semanais até a emissão de declarações anuais para fins fiscais, todas as ferramentas de doações ficam organizadas em um só lugar para que você mantenha o controle das finanças da igreja.

</div>

## Subseções

Você encontrará as seguintes páginas na seção Doações:

### Resumo

A página **Resumo** oferece uma visão geral visual de todas as atividades de contribuição. Ela exibe gráficos e relatórios filtrados para que você possa ver rapidamente as tendências de doações na sua igreja. Consulte [Relatórios de doações](donation-reports.md) para mais detalhes sobre o uso das ferramentas de resumo e relatório.

### Lotes

Os **[Lotes](batches.md)** permitem agrupar doações — por exemplo, todos os cheques e dinheiro arrecadados em uma oferta de domingo. Cada lote registra a quantidade de doações e o valor total para facilitar a conferência. Depois que um lote é contado, quem tem a permissão **Editar doações** pode fechá-lo, para que os voluntários da contagem não possam mais alterá-lo. Voluntários com somente a permissão **Lançar doações** veem os lotes abertos, os abrem e lançam contribuições neles, sem ver os lotes fechados nem o restante da seção Doações.

### Fundos

Os **[Fundos](funds.md)** categorizam suas doações por finalidade. Exemplos comuns incluem Fundo Geral, Fundo de Construção e Missões. Você pode marcar cada fundo como dedutível ou não para fins fiscais.

### Campanhas

As **[Campanhas](campaigns.md)** acompanham uma arrecadação com meta, com as promessas dos membros lado a lado com as contribuições efetivas para o fundo da campanha.

### Declarações de contribuição

A página **[Declarações de contribuição](giving-statements.md)** gera declarações anuais para os seus doadores. Você pode baixar arquivos CSV individuais ou imprimir todas as declarações de uma só vez.

### Contribuições recusadas

As **[Contribuições recusadas](failed-gifts.md)** listam as contribuições online recorrentes que o gateway de pagamento não conseguiu cobrar, com o doador, o valor, a data e a mensagem do gateway, e um botão **Tentar novamente**. O B1 lembra o doador por e-mail enquanto a contribuição não for paga.

### Importar contribuições faltantes

Se você aceita doações online pelo Stripe ou pelo Kingdom Funding, a ferramenta **[Importar contribuições faltantes](stripe-import.md)** permite trazer contribuições que o gateway recebeu, mas que o B1 Admin nunca registrou, para que tudo fique em um único sistema.

## Contribuições no registro de uma pessoa

Fora da seção Doações, cada registro de pessoa em **Pessoas** tem um cartão **Doações** com as contribuições deste ano e uma visão completa de doações por trás dele: todas as contribuições registradas, uma **Declaração** imprimível de qualquer ano, uma exportação **CSV** e ferramentas para contribuir em nome do doador e gerenciar as contribuições recorrentes e os métodos de pagamento salvos. Consulte [Contribuições no registro de uma pessoa](person-giving.md).

## Doações online

O B1 Admin se integra ao **Stripe**, ao **Kingdom Funding**, ao **Paystack** e ao **PawaPay** (dinheiro móvel) para receber doações online. Depois de configurado, os membros podem contribuir pelo seu site B1.church, e essas doações aparecem automaticamente nos seus registros. Consulte [Configuração de doações online](online-giving-setup.md) para começar e a [Referência de configurações de contribuição](giving-settings.md) para o que cada campo em **Configurações > Contribuições** faz.

## Quem pode ver o quê {#who-can-see-what}

O acesso à seção Doações é controlado pelas permissões de **Doações** em [Funções e permissões](../settings/roles-permissions.md):

| Página ou ação | Permissão necessária |
|----------------|----------------------|
| Painel de **Resumo**, lista de **Fundos**, **Campanhas**, **Declarações de contribuição** | **Ver resumos de doações** |
| Visão de **Doadores que deixaram de contribuir**, as contribuições na página Declarações de contribuição | **Ver doações** |
| Lista de **Lotes** | **Ver resumos de doações**; somente **Lançar doações** mostra apenas os lotes abertos, sem **Imprimir** ou **Exportar** |
| Abrir um lote e ver as contribuições | **Ver doações**, ou **Lançar doações** enquanto o lote estiver aberto |
| Página de detalhes de um fundo, o **Link de contribuição** de um fundo, imprimir um recibo, **Imprimir** todos os lotes | **Ver doações** |
| Adicionar lotes e lançar contribuições em lotes abertos | **Lançar doações** (ou **Editar doações**) |
| Fechar ou reabrir um lote, excluir um lote, editar fundos e campanhas, adicionar promessas, estornar, **Registrar uma contribuição**, contribuir em nome de um doador | **Editar doações** |
| Página de **Contribuições recusadas** | **Ver doações**; **Tentar novamente** exige **Editar doações** |
| **Importar contribuições faltantes** | **Editar doações**, e o provedor da igreja precisa ser Stripe ou Kingdom Funding |
| Contribuições no registro de uma pessoa | **Ver doações**; **Registrar uma contribuição** exige **Editar doações** |
| **Configurações > Contribuições** e **Privacidade das contribuições** | **Editar configurações** |

Quem tem **Lançar doações** mas não **Ver resumos de doações** vê apenas **Lotes** em **Doações** no menu, e somente os lotes que ainda estão abertos.

:::tip
Se você é novo em doações no B1 Admin, comece [configurando seus fundos](funds.md), depois [crie seu primeiro lote](batches.md) e [registre as doações](recording-donations.md) nele.
:::

## Próximos passos

- [Registrar doações](recording-donations.md) -- lance doações em um lote
- [Contribuições no registro de uma pessoa](person-giving.md) -- o histórico de um doador, a declaração, as contribuições recorrentes e os métodos de pagamento
- [Lotes de doações](batches.md) -- organize as doações em grupos
- [Gerenciar fundos](funds.md) -- configure e gerencie as categorias de contribuição
- [Campanhas e promessas](campaigns.md) -- acompanhe uma meta de arrecadação e as promessas dos membros
- [Declarações de contribuição](giving-statements.md) -- gere declarações fiscais para os doadores
- [Configuração de doações online](online-giving-setup.md) -- conecte o Stripe, o Kingdom Funding, o Paystack ou o PawaPay
- [Referência de configurações de contribuição](giving-settings.md) -- cada campo em Configurações > Contribuições
- [Ofertas Não Pagas](failed-gifts.md) -- tente novamente cobranças recorrentes recusadas e faça o acompanhamento com os doadores
- [Suporte a várias moedas](multi-currency.md) -- contribuições e totais em mais de uma moeda
- [Importar contribuições faltantes](stripe-import.md) -- importe transações online
- [Relatórios de doações](donation-reports.md) -- visualize e filtre os resumos de doações
