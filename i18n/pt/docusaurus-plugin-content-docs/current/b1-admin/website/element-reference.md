---
title: "Referência de elementos"
description: "Todos os elementos do editor de páginas do B1 Admin, com cada uma das suas configurações: layout, texto, mídia, dados da igreja, doações, formulários, calendários e incorporações avançadas."
---

# Referência de elementos

<div class="article-intro">

Elementos são os blocos de construção que você coloca em uma seção no [editor de páginas](./page-editor.md). Esta página lista todos os elementos do painel **Adicionar elementos** e cada configuração do grupo **Conteúdo**, para que você saiba o que cada campo faz antes de preenchê-lo. Os grupos **Estilo** e **Animação** são iguais para a maioria dos elementos e são descritos uma única vez, no final.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar conteúdo** (content.edit) para abrir o editor
- Leia primeiro [Usando o editor de páginas](./page-editor.md) para saber como adicionar, selecionar, mover e estilizar elementos
- Envie as fotos e os documentos que pretende usar em [Arquivos](./files.md); os botões **Selecionar foto** abaixo abrem a mesma galeria. A aba **Fotos de estoque** também permite pesquisar fotos gratuitas do Pexels e, em **Modelos do site · imagens geradas por IA**, as doze imagens geradas por IA que os [modelos de site](./site-templates.md) usam (digitar um termo de busca também as filtra). Escolher uma foto pesquisada ou de modelo abre a ferramenta de recorte para que você a enquadre primeiro.

</div>

## Como funcionam as configurações do elemento

Clique em um elemento para selecioná-lo: uma barra de ferramentas flutuante aparece acima dele e as configurações abrem no painel à direita (um duplo clique também abre as configurações). O painel tem:

- **Visibilidade:** chaves no topo -- **Ocultar no computador** e **Ocultar no celular** -- que ocultam o elemento apenas naquele tamanho de tela.
- **Conteúdo** -- os campos próprios do elemento, listados abaixo para cada um.
- **Estilo** -- ajustes por elemento de espaçamento, tamanho, borda, cor e fonte (veja [Grupo Estilo](#style-group)).
- **Animação** -- um efeito que é executado quando o elemento rola para a tela (veja [Grupo Animação](#animation-group)).
- **Avançado** -- uma caixa **Classe CSS** (veja [Grupo Avançado](#advanced-group)).

Clique em **Salvar** na parte inferior do painel para manter as alterações, ou em **Cancelar** para descartá-las. **Excluir** remove o elemento; o link **Duplicar** no cabeçalho do painel cria uma cópia logo depois dele. Se você clicar em outro elemento enquanto o painel tiver alterações não salvas, o editor pergunta **Descartar alterações?** -- escolha **Continuar editando** ou **Descartar**.

Campos marcados como "texto formatado" abrem uma barra de formatação para títulos, texto em negrito e itálico, listas, links e alinhamento. Tudo o que você digitar ali é salvo como HTML.

:::info
O painel **Adicionar elementos** organiza os elementos em abas: **Comuns** (elementos de layout e de conteúdo), **Mídia**, **Igreja** (elementos que puxam dados do restante do B1) e **Avançado**. **Todos** mostra tudo, e uma aba **Blocos** aparece quando você tem pelo menos um [bloco reutilizável](./blocks.md). Os títulos abaixo seguem essas abas.
:::

## Comuns: elementos de layout

### Linha

Divide uma seção em colunas lado a lado. Coloque outros elementos em cada coluna.

- **Opções comuns** -- **Metades** (duas colunas iguais), **Terços**, **Quartos**, **Quintos** (cinco colunas iguais) ou **Personalizado**.
- **Personalizado** -- uma tabela com uma linha por coluna. A **Largura** de cada coluna é em doze avos da página (**1 - 1/12** até **12 - Inteiro**). Clique em **Adicionar coluna** ou **Remover** para mudar a quantidade de colunas. As larguras precisam somar 12; a tabela mostra **Total: 12/12** em verde quando somam, e a linha não pode ser salva enquanto não somarem.
- **Fazer todas as colunas com a mesma largura** -- exibido com **Personalizado**. Marque para desenhar todas as colunas com a mesma largura no computador, independentemente das larguras escolhidas, o que é útil para cinco ou sete colunas, que os doze avos não dividem igualmente.
- **Prévia** -- uma barra colorida mostrando a largura resultante das colunas.
- **Mostrar tamanhos para celular** -- abre a tabela **Personalizar layout do celular**, com uma **Largura no celular** para cada coluna (**12 - inteira** por padrão, para que as colunas se empilhem no celular). As larguras no celular não precisam somar 12; por exemplo, duas colunas definidas com 6 ficam lado a lado em um celular.
- **Mostrar ordem para celular** -- abre a tabela **Personalizar ordem no celular**, onde você dá a cada coluna a sua posição de **Ordem no celular**; assim, por exemplo, uma coluna de foto aparece acima do texto no celular, mesmo estando à direita no computador.

Mudar a quantidade de colunas adiciona ou remove colunas na página; o conteúdo de uma coluna removida é excluído.

### Caixa

Um contêiner estilizado que agrupa outros elementos. Coloque elementos dentro da caixa.

- **Cantos arredondados** -- arredonda os cantos da caixa.
- **Translúcida** -- deixa o fundo da caixa parcialmente transparente, para que a seção atrás dela apareça.
- No grupo **Estilo**, a caixa também tem o mesmo seletor **Cores atuais** de uma seção: uma aba **Sugeridas** com combinações da paleta e uma aba **Personalizada** com **Tipo de fundo** (**Cor**, **Imagem** ou **Vídeo do YouTube**), **Cor do título**, **Cor do texto** e **Cor do link**. Com fundo de imagem, você também pode clicar na figura para definir o **Ponto focal**, e definir a **Opacidade do fundo** e a **Cor da sobreposição**. Veja [Estilos de seção](./page-editor.md#section-styles) para o que cada um faz.

### Carrossel

Alterna entre um conjunto de slides em largura total. Cada slide é um contêiner: use os pontos embaixo do carrossel no editor para ir a um slide e depois coloque elementos nele.

- **Altura (px)** -- a altura do carrossel (padrão 250).
- **Slides** -- quantos slides ter. Aumentar o número adiciona slides vazios; diminuir exclui os últimos slides e o conteúdo deles.
- **Animação** -- **Esmaecer** ou **Deslizar** entre os slides.
- **Reprodução automática** -- avança sozinho. Quando está ativada, defina o **Intervalo entre slides (segundos)** (padrão 4).

### Espaço em branco

Um espaçador vazio.

- **Altura (px)** -- a altura do intervalo (padrão 25).

## Comuns: elementos de conteúdo

### Texto

Um bloco de texto formatado.

- **Alinhamento do texto** -- **Esquerda**, **Centro** ou **Direita**.
- O editor de texto formatado para o próprio conteúdo. Use aqui os estilos de título para os títulos da sua página; o [verificador de acessibilidade](./accessibility-checker.md) analisa esses títulos quando verifica a ordem dos títulos.

### Texto com foto

Texto ao lado (ou acima ou abaixo) de uma imagem.

- **Selecionar foto** -- escolha uma imagem da sua galeria ou envie uma.
- **Rótulo da foto** -- o texto alternativo da imagem, lido por leitores de tela e exibido se a imagem não puder ser carregada. Exigido pelo verificador de acessibilidade sempre que uma foto estiver definida.
- **Posição da foto** -- **Esquerda**, **Direita**, **Topo** ou **Base** do texto.
- **Alinhamento do texto** -- **Esquerda**, **Centro** ou **Direita**.
- O editor de texto formatado para o texto.

### Card

Um card com título, imagem, texto e um link opcional.

- **Selecionar foto** e **Rótulo da foto** -- a imagem do card e o seu texto alternativo.
- **URL do link (opcional)** -- para onde a foto e o título levam. O verificador de acessibilidade avisa se um card tem link mas não tem título ou texto.
- **Alinhamento do título** -- alinhamento do título (padrão centralizado).
- **Título** -- o título do card.
- **Alinhamento do texto** e o editor de texto formatado para o corpo do card.

### Expansível

Uma pergunta que se expande para mostrar a resposta, para conteúdo no estilo de perguntas frequentes. Adicione um Expansível por pergunta.

- **Tipo de título** -- **Título** mostra o título como um pequeno cabeçalho com uma seta; **Link** mostra como um link centralizado.
- **Título** -- a pergunta ou o rótulo que o visitante clica.
- O editor de texto formatado para a resposta.
- **Cor do ícone** -- a cor da seta de expansão.

### Destaque com ícone

Um ícone com uma manchete curta e uma descrição, para destacar ministérios ou recursos.

- **Escolher ícone** -- abre o seletor de ícones.
- **Título** -- a manchete.
- O editor de texto formatado para a descrição.
- **Cor do ícone**.
- **Tamanho do ícone** -- **Pequeno**, **Médio** ou **Grande**.
- **Alinhamento do texto**.

### Depoimento

Uma ou mais citações com a identificação do autor.

- **Modo de exibição** -- **Mostrar todos** lista cada citação; **Alternar** mostra uma por vez e troca para a seguinte a cada poucos segundos, com esmaecimento (fica parado para visitantes que pediram para o dispositivo reduzir o movimento).
- **Citações** -- clique em **Adicionar citação** para cada uma e preencha **Selecionar foto** (opcional), **Citação**, **Autor** e **Função** (por exemplo "Membro desde 2015"). Use o ícone de lixeira para remover uma citação.

### Ícones sociais

Ícones com link para os perfis sociais da sua igreja. Somente as redes que você preencher são exibidas.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** -- um link para cada. Para o **WhatsApp**, use um link `https://wa.me/` com o seu número ou um link de convite de grupo.
- **Estilo do ícone** -- **Preenchido** (círculo colorido com ícone branco) ou **Contorno** (círculo com borda).
- **Tamanho** -- **Pequeno**, **Médio** ou **Grande**.
- **Alinhamento** -- **Esquerda**, **Centro** ou **Direita**.
- **Cor** -- a cor do círculo (preenchido) ou do ícone e da borda (contorno).

### Contagem regressiva

Um cronômetro contando até uma data ou até o seu próximo culto semanal.

- **Modo** -- **Culto semanal** conta até a próxima ocorrência de um **Dia da semana** e **Horário** (padrão domingo às 10:00) no horário local do visitante, e recomeça para a semana seguinte cerca de uma hora depois de o culto começar. **Data específica** conta até uma **Data-alvo** e horário.
- **Título** -- um título opcional acima do cronômetro.
- **Texto ao concluir** -- exibido quando o horário chega (padrão "Começando agora!").
- **Mostrar dias** e **Mostrar horas** -- desmarque para ocultar esses blocos e contar apenas nas unidades menores.

### Estatísticas

Uma linha de números grandes com rótulos.

- **Colunas** -- 2, 3 ou 4 por linha.
- **Estatísticas** -- clique em **Adicionar estatística** para cada número e preencha **Prefixo** (por exemplo `R$`), **Valor**, **Sufixo** (por exemplo `+` ou `%`) e **Rótulo** (por exemplo "Membros").

### Tabela

Linhas e colunas de dados simples.

- **Linhas** e **Colunas** -- o tamanho do grid. Digite um número e pressione Enter ou clique fora para redimensionar; células novas começam vazias e as células removidas são excluídas.
- **A primeira linha é cabeçalho** -- **Sim** formata a primeira linha como títulos de coluna.
- **Formatação do texto** -- **Sim** permite formatar as células (negrito, links, listas). Clique em uma célula para abrir o editor dela e em **Concluído** para fechá-lo. **Não** dá caixas de texto simples.
- **Tamanho** -- altura de linha **Média** ou **Pequena**.
- O grid de células abaixo das configurações é onde você digita o conteúdo.

### Botão de link

Um botão de chamada para ação.

- **Texto** -- o rótulo do botão. O verificador de acessibilidade avisa se o botão tem uma URL mas não tem texto.
- **URL** -- para onde ele leva (um caminho de página como `/visite` ou um endereço completo).
- **Variante** -- **Preenchido** (sólido), **Contorno** ou **Somente texto** (sem fundo nem borda).
- **Cor** -- **Primária**, **Secundária**, **Erro**, **Aviso**, **Informação** ou **Sucesso**, tiradas das [cores semânticas da sua paleta](./appearance.md#color-palette).
- **Forma** -- **Padrão do tema**, **Quadrada**, **Arredondada** ou **Pílula**.
- **Alinhamento** -- **Padrão**, **Esquerda**, **Centro** ou **Direita** dentro da coluna.
- **Escolher ícone** -- adiciona um ícone ao lado do rótulo, pelo seletor de ícones; **Sem ícone** o remove.
- **Abrir em nova aba**.
- **Largura total** -- estica o botão por toda a sua coluna.
- **Segundo botão (opcional)** -- um **Texto** e uma **URL** para um segundo botão exibido ao lado do primeiro, com a mesma cor e forma. Assim que você preencher um dos dois, também pode escolher a **Variante** própria dele (**Contorno** por padrão), o **Escolher ícone** e **Abrir em nova aba**. Deixe os dois em branco para um único botão.

## Mídia

### Imagem

Uma única figura, opcionalmente com link.

- **Selecionar foto** -- escolha da sua galeria ou envie uma.
- **Rótulo da foto** -- o texto alternativo. Exigido pelo verificador de acessibilidade.
- **URL do link (opcional)** -- transforma a figura em um link.
- **Abrir link em nova aba**.
- **Não redimensionar imagem** -- mostra a figura no tamanho original, em vez de ajustá-la à coluna.
- **Ativar visualizador de imagem (lightbox)** -- clicar na figura a abre em tela cheia. Isso é desativado automaticamente enquanto houver uma **URL do link** definida.
- **Alinhamento da imagem** -- **Esquerda**, **Centro** ou **Direita**.

### Vídeo

Um player de vídeo incorporado.

- **Tipo** -- **YouTube** ou **Vimeo**.
- **ID** -- somente o ID do vídeo, não o endereço inteiro. No YouTube é a parte após `watch?v=` (por exemplo `dQw4w9WgXcQ`); no Vimeo é o número após `vimeo.com/`.

### Galeria

Um grid de fotos.

- **Layout** -- **Grade** (as fotos mantêm a proporção), **Mosaico** (um layout de colunas escalonadas), **Quadrado** (cada foto recortada em quadrado) ou **Largo** (cada foto recortada em um retângulo largo).
- **Colunas** -- 2, 3 ou 4.
- **Espaçamento** -- intervalos **Pequeno**, **Médio** ou **Grande**.
- **Fotos** -- clique em **Adicionar foto**, depois em **Selecionar imagem** (ou cole uma **URL da imagem**), e preencha o **Texto alternativo** e uma **Legenda** opcional. O verificador de acessibilidade sinaliza fotos da galeria sem texto alternativo. Use o ícone de lixeira para remover uma foto.

### Localização

Um mapa centralizado em um endereço.

- **Endereço** -- o lugar a localizar e centralizar (por exemplo `Prefeitura, São Paulo, SP`).
- **Rótulo** -- um rótulo do marcador, como o nome da sua igreja; o marcador só aparece quando isto está definido.
- **Nível de zoom** -- um controle deslizante de 8 (cidade) a 20 (prédio); o controle começa em 15.

## Igreja

### Logotipo

O logotipo da sua igreja, vindo de [Aparência](./appearance.md#logo-and-branding). Não há nada para enviar aqui.

- **URL do link (opcional)** -- para onde o logotipo leva, como `/`.

### Sermões

A sua biblioteca de sermões.

- **Layout** -- **Navegar (listas de reprodução)** é o navegador interativo completo (lista de reprodução, depois sermão, depois vídeo). **Grade** e **Lista** mostram um conjunto simples de sermões, e **Destaque do mais recente** mostra um cartão grande para o sermão mais novo.
- Para **Grade**, **Lista** e **Destaque do mais recente**: **Lista de reprodução** limita os sermões a uma [lista de reprodução](../sermons/playlists.md) (**Todas as listas** por padrão); **Número de sermões** (somente grade e lista, padrão 6); **Mostrar títulos** e **Mostrar datas**.

### Podcast

Episódios de um feed de podcast, cada um com um player de áudio, um link **Baixar** e um botão **Compartilhar** que envia a página do episódio (ou o arquivo de áudio, quando o feed não tem link de página).

- **URL do feed RSS do podcast** -- o endereço do feed do Apple Podcasts, do Spotify for Creators, do Buzzsprout ou similar. Nada aparece até que isto esteja definido.
- **Episódios a mostrar** -- padrão 10.
- **Mostrar datas** e **Mostrar descrições**.

Este elemento serve para destacar qualquer podcast no seu site. Para publicar os seus próprios sermões como podcast, veja [Gerenciando sermões](../sermons/managing-sermons.md#your-podcast-feed).

### Transmissão

O player da sua [transmissão ao vivo](../sermons/live-streaming.md).

- **Modo** -- **Somente vídeo**, ou **Vídeo e interação** para incluir o chat ao lado do vídeo.
- **Conteúdo offline** -- o que mostrar quando você não está ao vivo: **Próximo horário de culto** (uma contagem regressiva até o próximo culto), **Ocultar** (nada) ou **Bloco** (um [bloco reutilizável](./blocks.md) que você escolhe na lista **Bloco** que aparece).

### Doação

Um formulário de doação completo na página. Requer que as [doações online](../donations/online-giving-setup.md) estejam configuradas.

- **Opções de doação** -- **Permitir doações únicas (avulsas)** e **Permitir doações recorrentes**. Desmarque uma para oferecer apenas a outra.
- **Opções de fundo** -- **Mostrar seletor de fundo para os doadores**; **Limitar a fundos específicos** (escolha os [fundos](../donations/funds.md) que os doadores podem escolher; deixe vazio para permitir todos); **Fundo padrão** (pré-selecionado quando a página carrega). Oculte o seletor de fundo e defina um fundo padrão para enviar todas as doações desta página para um único fundo.

### Link de doação

Botões que abrem a sua página de doações com um valor e um fundo já escolhidos.

- **URL** -- a página que contém o seu elemento **Doação**, geralmente `/doe`.
- **Texto** -- o título acima dos botões (padrão "DOE AGORA").
- **Fundos** -- o fundo para o qual cada botão doa.
- **Valores de doação** -- digite um **Valor** e clique em **Adicionar** para cada valor sugerido, até cinco. Clique no x de uma etiqueta para removê-la.

### Formulário

Incorpora um dos seus [formulários](../forms/creating-forms.md).

- **Selecionar** -- o formulário a mostrar. Somente formulários avulsos aparecem (formulários vinculados a pessoas ou grupos ficam de fora). Se você ainda não tiver nenhum, o painel traz um link para **Criar um novo formulário**. Se o formulário tiver uma [foto de cabeçalho](../forms/creating-forms.md#adding-a-header-photo), ela aparece acima das perguntas.

### Calendário

Eventos de um calendário de grupo ou de um calendário curado. Veja [Usando o elemento Calendário](./page-editor.md#using-the-calendar-element) para o passo a passo completo.

- **Selecionar** -- **Calendário do grupo** ou **Calendário curado**, depois **Selecionar calendário**.
- **Exibição** -- **Calendário mensal** ou **Próximos eventos**.
- Para **Próximos eventos**: **Layout** (**Grade** ou **Rolagem (automática)**), **Número de eventos** (padrão 12) e, para um calendário curado, **Selo do grupo** (**Oculto** ou **Mostrar o grupo em cada evento**).
- **Somente eventos com a tag** -- mostra somente os eventos com esta tag; deixe vazio para mostrar todos os eventos.

### Lista de grupos

Blocos para os seus grupos públicos.

- **Rótulo** -- mostra somente os grupos com este rótulo (por exemplo `Pequenos Grupos`); deixe vazio para todos os grupos públicos.
- **Layout** -- **Grade** ou **Rolagem (automática)** (veja [Layouts com rolagem](./page-editor.md#scrolling-layouts)).

### Navegador de grupos

Um diretório pesquisável e filtrável dos seus grupos.

- **Título (opcional)** -- exibido acima da linha de filtros, por exemplo "Encontre um grupo".
- **Categoria pré-filtrada (opcional)** -- restringe o diretório a uma categoria; isso também oculta a lista suspensa de categorias.
- **Rótulo pré-filtrado (opcional)** -- restringe a grupos com um rótulo (**Qualquer rótulo** por padrão).
- **Mostrar caixa de pesquisa** e **Mostrar lista de categorias** -- **Sim** ou **Não**.
- **Layout** -- **Grade** ou **Rolagem (automática)**.

### Progresso da campanha

Uma barra de progresso ao vivo para uma meta de doações.

- **Fundo** -- o fundo cujas doações contam para a meta.
- **Valor da meta** -- o alvo. A porcentagem só aparece quando uma meta está definida.
- **Título** -- título opcional.
- **Data inicial** e **Data final** -- contam somente as doações dentro desse período; deixe vazio para contar tudo.
- **Mostrar valores** -- desmarque para mostrar somente a porcentagem, sem os valores arrecadados e da meta.
- **URL de doação** -- adiciona um botão **Doar** abaixo da barra que abre este endereço.

### Grade da equipe

Cards com fotos dos membros de um grupo.

- **Grupo** -- o grupo a mostrar. A configuração dele **Mostrar lista de membros no site** precisa estar em **Sim** (veja [Configurando as opções do grupo](../groups/creating-groups.md#configuring-group-settings)); caso contrário, nada é mostrado.
- **Colunas** -- 2, 3 ou 4.
- **Mostrar funções** -- mostra o selo da função de cada líder.

### Horários de culto

A programação de cultos das suas unidades, a partir da sua configuração de presença.

- **Título** -- o título (padrão "Horários de culto").
- **Mostrar unidade** -- desmarque para ocultar os nomes das unidades, por exemplo para uma igreja com uma única unidade.

## Avançado

### HTML

O seu próprio código de marcação, para widgets e incorporações de terceiros.

- **Conteúdo HTML** -- a marcação a ser renderizada. Quaisquer tags `<script>` aqui são executadas no site publicado.
- **JavaScript (sem a tag script)** -- código de script executado quando a página carrega. Veja [Usando o elemento HTML](./page-editor.md#using-the-html-element) para o aviso que aparece se você colar aqui um endereço web solto.

### Página incorporada

Outra página da web exibida em um quadro.

- **Origem** -- o endereço completo da página.
- **Altura (px)** -- a altura do quadro (padrão 1000).

## Blocos

Um elemento **Bloco** é um [bloco reutilizável](./blocks.md) colocado em uma página. Sua única configuração é **Bloco**, o bloco a exibir. Edite o próprio bloco em **Site > Blocos** para alterar o que aparece em todos os lugares onde ele é usado.

## Grupo Estilo {#style-group}

O grupo **Estilo** permite alterar a aparência de um elemento sem mexer no restante do site. Os estilos são listados em três plataformas -- **Todos**, **Somente computador** e **Somente celular** -- e você clica em **Adicionar um estilo** na plataforma desejada. Cada estilo é uma **Propriedade** e um valor; clique em um estilo existente para alterá-lo, e use **Excluir** no formulário do estilo para removê-lo.

As propriedades oferecidas dependem do elemento. A lista completa é:

| Propriedade | Valor |
|---|---|
| **Cor da borda**, **Cor de fundo**, **Cor** | Uma cor do seletor |
| **Raio da borda**, **Largura da borda** | Pixels |
| **Estilo da borda** | nenhum, sólido, pontilhado, tracejado, duplo, sulcado, em crista, interno, externo |
| **Família da fonte** | Um nome de fonte, como `Roboto` |
| **Tamanho da fonte**, **Altura da linha** | Pixels |
| **Estilo da fonte** | normal ou itálico |
| **Altura**, **Largura**, **Largura mínima**, **Altura mínima**, **Largura máxima**, **Altura máxima** | Pixels |
| **Margem**, **Margem superior**, **Margem direita**, **Margem inferior**, **Margem esquerda** | Pixels de espaço fora do elemento |
| **Preenchimento**, **Preenchimento superior**, **Preenchimento direito**, **Preenchimento inferior**, **Preenchimento esquerdo** | Pixels de espaço dentro do elemento |
| **Sombra do texto** | **Deslocamento X - px**, **Deslocamento Y - px**, **Raio de desfoque - px** e uma cor (defina o desfoque como 0 para remover a sombra) |

Elementos de texto (Texto, Destaque com ícone, Ícones sociais) oferecem apenas fonte, cor, espaçamento e sombra do texto; elementos de layout e de mídia oferecem também opções de tamanho e borda. **Link de doação** oferece somente estilos de borda.

:::tip
Você também pode arrastar as margens e os preenchimentos de um elemento diretamente na página. Selecione o elemento e arraste as alças azuis (margem) ou laranja (preenchimento) nas bordas dele; o valor se ajusta aos passos de espaçamento (xs, sm, md, lg, xl, xxl) e uma dica mostra o passo e os seus pixels. Para alterações em todo o site, use [Aparência](./appearance.md) em vez de estilizar os elementos um a um.
:::

## Grupo Animação {#animation-group}

- **Animação ao aparecer** -- **Nenhuma**, **Deslizar para a esquerda**, **Deslizar para a direita**, **Deslizar para cima**, **Deslizar para baixo**, **Surgir**, **Crescer**, **Encolher**, **Pulsar**, **Colorir** ou **Foco**. O efeito é executado quando o elemento rola para a tela.
- **Velocidade ao aparecer** -- **Lenta**, **Normal** ou **Rápida**.

Clique em **Atualizar** no formulário de animação para aplicá-la, depois em **Salvar** o elemento.

## Grupo Avançado {#advanced-group}

Cada elemento tem um grupo **Avançado** com um único campo, **Classe CSS**: nomes de classe separados por espaço, adicionados ao elemento no seu site. Escreva as regras correspondentes em **CSS personalizado**, em [Aparência](./appearance.md#custom-css-and-javascript), para estilizar esse elemento, ou vários elementos que compartilham uma classe, de maneiras que o grupo **Estilo** não oferece. Seções têm o mesmo campo **Classe CSS** (veja [Estilos de seção](./page-editor.md#section-styles)).

## Artigos relacionados

- [Usando o editor de páginas](./page-editor.md) -- Adicione, mova e estilize seções e elementos
- [Blocos reutilizáveis](./blocks.md) -- Crie o conteúdo uma vez e coloque-o em muitas páginas
- [Verificador de acessibilidade](./accessibility-checker.md) -- O que o editor verifica antes de você publicar
- [Arquivos](./files.md) -- Envie as fotos e os documentos que os seus elementos usam
