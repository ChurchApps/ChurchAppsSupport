---
title: "Exportando dados"
description: "Exporte pessoas para CSV, listas de membros de grupos ou um backup completo do banco de dados do B1 pelo B1 Admin, e veja o conteúdo do arquivo de backup do B1."
---

# Exportando dados

<div class="article-intro">

O B1 Admin permite exportar os dados da sua igreja para usá-los em planilhas, compartilhá-los com a equipe ou manter um backup. Seja para uma lista rápida de nomes e e-mails ou para uma exportação completa do banco de dados, há opções para cada necessidade.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com permissão para visualizar os dados que deseja exportar. Veja [Funções e permissões](roles-permissions.md) se não tiver certeza do seu nível de acesso.
- Para uma exportação completa do banco de dados, você precisa de acesso à área **Configurações**.

</div>

## Exportando a partir da página Pessoas {#exporting-from-the-people-page}

A forma mais rápida de exportar o seu diretório é diretamente na página **Pessoas**:

1. Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo do B1 Admin), expanda **Pessoas** e clique em **Pessoas**.
2. Use a barra de pesquisa ou os filtros para restringir os resultados que deseja exportar (ou deixe sem filtro para exportar todas as pessoas). Veja [Pesquisando pessoas](searching-people.md) para dicas de filtragem.
3. Clique no botão **Exportar** no cabeçalho da página Pessoas.
4. Um arquivo CSV chamado `people.csv` será baixado para o seu computador, com as pessoas que estiverem nos resultados atuais, incluindo nome, dados de contato, endereço, série e escola, e outros campos padrão. Se você não tiver feito nenhuma pesquisa, a exportação inclui todo o diretório, mesmo que a página mostre apenas a primeira parte dele.

Se as colunas **Possui login**, **E-mail de login** ou **Login criado** [estiverem marcadas](searching-people.md#customizing-columns) na página Pessoas, o arquivo também as inclui.

O arquivo também tem uma coluna para cada um dos seus [campos personalizados](../settings/custom-fields.md), posicionada depois das colunas padrão e com o nome do campo no cabeçalho:

- Textos e números aparecem como foram digitados, datas como data curta, campos Sim/Não como *Sim* ou *Não*, e campos de Múltipla escolha com o rótulo da opção.
- A célula fica em branco para quem não tem valor, e um campo que ninguém preencheu ainda recebe a sua coluna.
- Um campo personalizado com o mesmo nome de uma coluna padrão recebe " (personalizado)" no cabeçalho. Por exemplo, um campo personalizado chamado *Série* é exportado como *Série (personalizado)*.
- Um valor que começa com `=` ou `@`, ou com `+` ou `-` quando não for um número, recebe um apóstrofo (`'`) na frente, para que o Excel e o Planilhas Google o exibam como texto em vez de executá-lo como fórmula. Números de telefone como *+1 555 0100* não são alterados. Os demais botões **Exportar** do B1 Admin fazem o mesmo.
- Se o B1 não conseguir carregar os valores de um campo, essa coluna é omitida e você vê a mensagem *Alguns campos personalizados não puderam ser carregados e foram omitidos da exportação.*

:::tip
A exportação inclui todas as pessoas dos seus resultados atuais. Faça uma pesquisa, carregue uma [Lista salva](./lists.md) ou use primeiro a pesquisa **Avançada** para exportar apenas as pessoas de que você precisa.
:::

## Exportação completa de dados em Configurações {#full-data-export-from-settings}

Para uma exportação completa de todos os dados do B1 (não apenas das pessoas), use a ferramenta de exportação em Configurações:

1. No menu Jump, escolha **Configurações > Configurações**.
2. Clique no link **Importar/Exportar** abaixo do nome da sua igreja, no topo do menu de configurações à esquerda.
3. Em **Escolha uma fonte de dados**, clique no cartão **Banco de dados do B1**. Escolha **Hosted B1** ou o seu próprio servidor, entre na conta se for solicitado e clique em **Carregar os dados desta igreja**.
4. Revise a prévia dos dados e clique em **Continuar para o destino**.
5. Em **Dados a incluir**, deixe todas as caixas marcadas para um backup completo.
6. Em **Enviar para**, clique em **B1 Backup** e depois em **Iniciar exportação**.
7. Acompanhe o andamento da exportação até que todas as etapas estejam concluídas.
8. O backup é baixado automaticamente como um único arquivo com a data no nome, por exemplo `B1Backup-2026-12-24.sqlite`. Procure-o na pasta de downloads.

:::warning
O arquivo de backup não é criptografado. Ele contém dados de contato, registros de ofertas e quaisquer observações confidenciais que você possa ler. Guarde-o com o mesmo cuidado que seus registros de ofertas.
:::

### O que o backup contém {#b1-backup-contents}

- pessoas (com fotos) e domicílios, incluindo os contatos de retirada dos domicílios
- observações sobre pessoas
- campi, cultos e horários de culto
- grupos e membros dos grupos
- imagens para grupos, contatos de retirada e formulários
- fundos e doações, incluindo contribuições divididas entre vários fundos
- campanhas e promessas de contribuição
- ofertas recorrentes, apenas como registro
- presença
- formulários, perguntas, envios e respostas
- campos personalizados e seus valores
- listas salvas de pessoas

Ele não contém logins, funções, formas de pagamento salvas, configurações da igreja e de pagamentos, mensagens, planos e escalas de culto, tarefas, calendários, páginas do site, arquivos enviados, grupos e formulários arquivados, nem listas privadas criadas por outras pessoas.

**O backup contém somente o que você tem permissão para ver.** Se a sua função não abrange algo, o B1 Transfer o lista em **Deixado de fora** antes de você exportar, e de novo quando o arquivo for aberto. Para um backup completo, peça a alguém com acesso total para fazê-lo. Uma foto ou imagem que não puder ser baixada é ignorada e registrada no arquivo.

### Restaurando um backup {#restoring-a-backup}

Escolha **B1 Backup** como origem e **Banco de dados do B1** como destino (veja [Importando dados](./importing-data.md)). Núcleos familiares, contatos de retirada e listas salvas são recriados junto com as pessoas. Os filtros das listas salvas passam a apontar para os grupos, fundos, campi e campos personalizados restaurados. Algumas coisas voltam de forma diferente:

- **Ofertas recorrentes nunca são importadas.** As programações existentes continuam rodando no provedor de pagamento. Doadores que mudarem para uma nova conta ou provedor da igreja precisam configurar a oferta novamente.
- **Observações são restauradas** em nome da pessoa que fez a importação, com o autor original e a data original na primeira linha.

:::info
Exportações feitas antes de 23 de dezembro de 2026 eram arquivos zip de CSVs. Você ainda pode restaurá-las escolhendo **B1 Import Zip** como origem.
:::

### Obtendo planilhas em vez disso {#getting-spreadsheets-instead}

O backup é um arquivo de banco de dados, então o Excel e o Planilhas Google não conseguem abri-lo. Para arquivos que você pode abrir em uma planilha, escolha **Breeze Export Zip** (pessoas, tags e ofertas), **Tithe.ly Export** (pessoas, grupos e ofertas) ou **CCB / Pushpay Export** (pessoas e ofertas) em **Enviar para**. Se você precisa apenas de pessoas, [exporte pela página Pessoas](#exporting-from-the-people-page).

## Exportando o registro de uma pessoa {#exporting-one-persons-record}

O perfil de uma pessoa tem duas ações de exportação na linha de links abaixo da sua família, ao lado de **Fluxo de trabalho** e **Mesclar**. Elas têm funções diferentes:

### Exportar (detalhes e respostas de formulários em CSV) {#export-details-and-form-answers-as-csv}

**Exportar** gera uma planilha com os detalhes de uma pessoa e as respostas que ela deu nos seus [formulários de Pessoas](../forms/creating-forms.md). A opção aparece para a equipe que pode editar ou administrar formulários.

1. Abra o registro da pessoa e clique em **Exportar** abaixo da sua família.
2. A caixa **Exportar** lista todos os formulários de Pessoas que a pessoa enviou. Em **Formulários**, desmarque os formulários que deseja deixar de fora, ou use **Todos os formulários** para alternar todos. A tabela à direita mostra uma prévia de cada **Formulário**, **Pergunta** e **Resposta** que serão incluídos; digite em **Pesquisar** para encontrar uma pergunta ou resposta, e as fichas acima da tabela contam as *respostas correspondentes* e os *formulários selecionados*.
3. Clique em **Exportar**. Se você desmarcou todos os formulários, o botão passa a dizer **Exportar sem formulários** e o arquivo contém somente os dados pessoais.

O download recebe o nome da pessoa (por exemplo, `Jane_Smith_details.csv`). Ele começa com uma seção **Pessoa** -- nome de exibição, nome, nome do meio, sobrenome e apelido, e-mail, observações da etiqueta de nome, número de doador, status de membro, gênero, estado civil, data de nascimento, data de aniversário de casamento, endereço, telefones residencial, comercial e celular (com ramais) e se a pessoa está oculta do diretório de membros --, seguida de uma seção por formulário, com uma linha para cada pergunta e sua resposta. Perguntas de título e de pagamento ficam de fora. Respostas Sim/Não aparecem como *Sim* ou *Não*, e datas são escritas como datas curtas.

### Exportar Dados (o que o B1 mantém, em JSON) {#export-data-what-b1-holds-as-json}

**Exportar Dados** baixa um único arquivo JSON com os dados armazenados sobre a pessoa no B1: o registro, a família, as participações em grupos, a presença, as doações, as anotações, os documentos e os envios de formulários. Ele se destina a pedidos de acesso a dados do titular segundo o GDPR e a entregar a um membro uma cópia completa dos seus dados. Mensagens privadas ficam de fora, porque somente as pessoas em uma conversa podem lê-las. A opção aparece somente para **Domain Admins**, e o mesmo botão **Exportar Dados** também está na seção **Gerenciamento de dados** do formulário de edição da pessoa. O arquivo se chama `person-data-<id>.json`. Veja [Usando as ferramentas de gerenciamento de dados](../settings/data-security.md#using-the-data-management-tools).

:::tip
Use **Exportar** quando um líder de ministério precisar das respostas de inscrição ou de cadastro de uma pessoa em uma planilha. Use **Exportar Dados** quando a própria pessoa pedir os seus dados.
:::

## Exportando dados de grupos {#exporting-group-data}

Você também pode exportar as listas de membros de grupos individuais. Na página **Grupos**, abra um grupo e clique no **ícone de download** para exportar a lista de membros desse grupo. Veja [Membros do grupo](../groups/group-members.md) para mais detalhes.

:::info
Os arquivos CSV exportados funcionam com os principais aplicativos de planilha, incluindo Microsoft Excel, Google Sheets e Apple Numbers.
:::
