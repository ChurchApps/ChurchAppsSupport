---
title: "Usando o editor de páginas"
description: "Crie páginas do site no editor de páginas do B1 Admin: adicione seções e elementos, estilize-os, visualize no celular, publique rascunhos e use desfazer e o histórico de edições."
---

# Usando o editor de páginas

<div class="article-intro">

O editor de páginas do B1 é um criador visual de arrastar e soltar que permite desenhar as páginas do site da sua igreja sem escrever nenhum código. Você pode adicionar seções e blocos de conteúdo, personalizar estilos, visualizar o seu trabalho e desfazer alterações -- tudo a partir do seu navegador.

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="m2B_JxmfFm4" title="Editando páginas e navegação no B1" next="Conectando um domínio personalizado no B1" nextUrl="/docs/b1-admin/settings/custom-domain" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Conclua a [Configuração inicial](./initial-setup.md) para configurar o seu site
- Crie pelo menos uma página em [Gerenciando páginas](./managing-pages.md)
- Você precisa da permissão **content.edit** para acessar o editor

</div>

## Abrindo o editor {#opening-the-editor}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Site** e clique em **Páginas**.
2. Encontre a página que deseja editar na tabela Páginas e clique em **Editar conteúdo**.

O editor abre em tela cheia, com uma prévia ao vivo da sua página. A barra de ferramentas no topo tem, da esquerda para a direita:

- **Sair** -- fecha o editor e abre a [tela de prévia](./managing-pages.md#the-page-preview-screen) da página (ou a lista de Blocos, quando você está editando um bloco).
- O rótulo **Página** ou **Bloco** com o nome, e, nas páginas, um chip de situação: **Ativa ao salvar**, **Publicada** ou **Alterações não publicadas** (veja [Salvando e publicando](#saving-and-publishing)).
- **Desfazer** e **Refazer**, seguidos do status de salvamento: **Salvando…**, **Todas as alterações salvas** com o tempo decorrido, ou **Não foi possível salvar**.
- **Publicar** (somente páginas), os botões de prévia **Computador** e **Celular**, e **Adicionar conteúdo**.
- O ícone **Verificar acessibilidade**, que mostra uma contagem quando a página tem problemas (veja [Verificador de acessibilidade](./accessibility-checker.md)).
- O menu **Mais** (⋮) com **Ver histórico**, **Descartar alterações não publicadas** e **Desativar publicação** (ambos somente em uma página publicada), **Editar rodapé do site** (abre o seu [bloco de rodapé](./blocks.md#your-site-footer-is-a-block)) e **Ajuda**.

Clique em **Adicionar conteúdo** para abrir o painel **Adicionar elementos** à esquerda; clique em uma seção ou elemento para abrir as configurações dele à direita.

**Ajuda** abre **Noções básicas do editor de páginas**, um cartão curto com dicas para adicionar, editar e reorganizar conteúdo, desfazer e histórico, e os atalhos de teclado, além de um link **Documentação completa** para este site.

Você também pode editar em um celular ou outra tela estreita (com cerca de 900 pixels de largura ou menos). Ali a página sempre aparece no layout de celular (a alternância de visualização **Desktop**/**Mobile** fica oculta), a barra de ferramentas quebra em mais de uma linha, e a barra de cada seção permanece visível em vez de aparecer ao passar o mouse. O painel **Adicionar elementos** e o painel de configurações ocupam a tela inteira enquanto estão abertos; escolher um item em **Adicionar elementos** fecha o painel para que você veja a página de novo, e **Esc** também o fecha.

:::info
O editor sempre é exibido no modo claro, independentemente da configuração de tema do seu B1 Admin, e usa as fontes de títulos e do corpo que você escolheu em [Aparência](./appearance.md). Isso garante que a prévia corresponda exatamente a como a sua página aparecerá para os visitantes do site.
:::

## Estrutura da página: seções e elementos {#page-structure-sections-and-elements}

Cada página é montada em dois níveis:

- **Seções** -- Os contêineres de nível superior que dividem a sua página em faixas horizontais (por exemplo, uma seção de destaque, um bloco de conteúdo ou uma faixa de rodapé). Toda página precisa ter pelo menos uma seção antes que você possa adicionar conteúdo.
- **Elementos** -- As peças individuais de conteúdo colocadas dentro de uma seção, como textos, imagens, botões, cards, formulários e calendários.

### Adicionando uma seção {#adding-a-section}

1. Em uma página vazia, clique em **Adicionar sua primeira seção** na caixa **Esta página está vazia**. Caso contrário, clique em **Adicionar conteúdo** e arraste **Seção** para a página, ou passe o mouse entre duas seções e clique no botão **+** (**Adicionar seção**) que aparece na linha entre elas.
2. Na caixa de diálogo **Escolha um layout de seção**, escolha como começar:
   - **A partir de um modelo** -- clique em um cartão de modelo para inseri-lo como uma seção totalmente estilizada e preenchida. Use os chips no topo (**Todas**, **Destaque**, **Sobre**, **Cultos**, **Pessoas**, **Mídia**, **Doações** e **Chamada para ação**) para filtrar por categoria. Os modelos são:
     - **Destaque** -- **Destaque centralizado**, **Destaque dividido**, **Destaque com degradê**
     - **Sobre** -- **Boas-vindas**, **Sobre nós**, **Nossa história**, **Testemunho**
     - **Cultos** -- **Horários de culto**, **Como chegar**
     - **Pessoas** -- **Conheça a equipe**, **Ministérios**, **Explore os grupos**, **Lista de grupos**, **Perguntas frequentes**
     - **Mídia** -- **Últimos sermões**, **Assista online**
     - **Doações** -- **Faixa de doações**, **Formas de contribuir**
     - **Chamada para ação** -- **Chamada para ação**, **Conecte-se**, **Galeria de fotos**, **Faixa com versículo**
   - **Seção em branco** -- uma seção vazia para montar do zero. Para dividi-la em colunas, adicione um elemento **Linha** dentro dela.
3. A nova seção aparece na prévia. Clique nela para selecioná-la e configurar o fundo, as cores e as demais opções de estilo.

Ao passar o mouse sobre uma seção, a barra de ferramentas dela aparece no canto superior direito: uma alça de arrastar (**Arraste para reordenar**), **Configurações da seção**, **Mover seção para cima**, **Mover seção para baixo**, **Duplicar seção**, **Testar outro layout** e **Excluir seção**. Dar um duplo clique em uma parte vazia de uma seção também abre as suas configurações.

### Trocando o layout de uma seção {#switching-a-sections-layout}

Já montou uma seção, mas quer uma estrutura diferente? Clique em **Testar outro layout** na barra de ferramentas da seção. A caixa de diálogo **Trocar layout da seção** mostra a mesma galeria de modelos; escolha um, e os seus títulos, textos, botões e fotos existentes são redistribuídos na nova disposição. Como a caixa avisa, *o conteúdo extra que não cabe no novo layout é descartado. Use desfazer para restaurá-lo.* O botão só é oferecido para seções que têm conteúdo a aproveitar, e não para seções de [blocos reutilizáveis](./blocks.md).

### Adicionando elementos a uma seção {#adding-elements-to-a-section}

1. Clique em **Adicionar conteúdo** para abrir o painel **Adicionar elementos**. Use **Pesquisar elementos** ou as abas (**Todos**, **Comuns**, **Mídia**, **Igreja**, **Avançado** e **Blocos**, quando você tiver [blocos reutilizáveis](./blocks.md)) para encontrar um elemento.
2. Arraste o elemento para uma seção na prévia (aparece um alvo **Solte aqui para adicionar o elemento** onde ele pode ficar), ou selecione um elemento na página e depois clique em um cartão para adicionar o novo elemento logo após ele. Passe o mouse sobre um cartão para ler a descrição de uma linha. Os elementos são (veja a [Referência de elementos](./element-reference.md) para todas as configurações de cada um):
   - **Linha** -- Divide uma seção em colunas lado a lado
   - **Caixa** -- Agrupa elementos em um contêiner estilizado
   - **Carrossel** -- Alterna entre um conjunto de slides em largura total
   - **Espaço em branco** -- Adiciona espaço vertical vazio
   - **Texto** -- Títulos, parágrafos e texto formatado
   - **Imagem** -- Envie ou vincule uma foto
   - **Botão de link** -- Um botão clicável de chamada para ação
   - **Card** -- Uma imagem com título e descrição
   - **Formulário** -- Incorpore um [formulário](../forms/creating-forms.md) diretamente na página. Se o formulário tiver uma [foto de cabeçalho](../forms/creating-forms.md#adding-a-header-photo), ela aparece acima das perguntas
   - **Calendário** -- Exibe um calendário de eventos
   - **Expansível** -- Blocos de perguntas e respostas no estilo sanfona
   - **Vídeo** -- Incorpora um vídeo pela URL
   - **Navegador de grupos** -- Um diretório filtrável de todos os grupos da igreja, com pesquisa opcional, filtro por categoria e filtro por rótulo. Seu **Layout** pode ser **Grade** (o padrão) ou **Rolagem (automática)** -- veja [Layouts com rolagem](#scrolling-layouts)
   - **Lista de grupos** -- Blocos para os seus grupos públicos, opcionalmente apenas os grupos com um determinado rótulo. Seu **Layout** pode ser **Grade** (o padrão; até três blocos por linha) ou **Rolagem (automática)** -- veja [Layouts com rolagem](#scrolling-layouts)
   - **Destaque com ícone** -- Um ícone com título e breve descrição, para destacar recursos ou ministérios
   - **Galeria** -- Um grid de várias fotos ou um layout em mosaico
   - **Depoimento** -- Uma ou mais citações com nome do autor, função e foto
   - **Ícones sociais** -- Ícones com link para os perfis de mídia social da sua igreja: Facebook, Instagram, WhatsApp, YouTube, X, TikTok, Vimeo e Podcast. Preencha um link para cada um que quiser exibir; para o **WhatsApp**, use um link `https://wa.me/` com o seu número ou um link de convite de grupo
   - **Contagem regressiva** -- Um cronômetro até uma data ou até um horário de culto semanal
   - **Estatísticas** -- Uma linha de números grandes com rótulos (membros, anos, unidades)
   - **Progresso da campanha** -- Uma barra de progresso ao vivo de uma campanha de doações, mostrando o total arrecadado para a meta de um fundo
   - **Grade da equipe** -- Cards com fotos dos membros de um grupo; o grupo precisa ter a opção de **lista pública** ativada
   - **Horários de culto** -- A programação de cultos das suas unidades, puxada automaticamente da configuração de presença
   - **Sermões** -- A sua biblioteca de sermões, como um navegador completo ou em grade, lista ou layout de destaque do mais recente
   - **Localização** -- Um mapa incorporado centralizado no endereço da sua igreja
   - **Tabela** -- Um grid simples de linhas e colunas para conteúdo tabular
   - **Texto com foto** -- Texto e uma imagem lado a lado
   - **Logotipo** -- O logotipo da sua igreja, puxado de [Aparência](./appearance.md)
   - **Transmissão** -- O player da sua transmissão ao vivo, incorporado diretamente na página
   - **Podcast** -- Uma lista de episódios puxada de uma URL de feed RSS de podcast externo que você informa, com configurações para a quantidade de episódios a mostrar e para exibir ou não as datas e as descrições. Cada episódio no site publicado tem um player de áudio, um link **Baixar** que salva o arquivo de áudio do episódio com o título do episódio, e um botão **Compartilhar** que envia a página do episódio (ou o arquivo de áudio, quando o feed não tem link de página), copiando o link quando o dispositivo não consegue compartilhar. Isso serve para destacar qualquer feed de podcast no seu site; para publicar os seus próprios sermões como podcast, veja [Gerenciando sermões](../sermons/managing-sermons.md#your-podcast-feed).
   - **Doação** -- Um formulário de doação completo incorporado na página
   - **Link de doação** -- Um botão que abre a sua página de doações
   - **HTML** -- O seu próprio HTML puro, para usos avançados, como incorporar um widget de terceiros (veja [Usando o elemento HTML](#using-the-html-element))
   - **Página incorporada** -- Incorpora outra página da web pela URL em um quadro
3. Configure o elemento usando o painel de configurações que aparece.

### Usando o elemento HTML {#using-the-html-element}

O elemento **HTML** tem duas caixas:

- **Conteúdo HTML** -- A marcação a ser exibida na página. Quaisquer tags `<script>` que você incluir aqui são executadas no seu site publicado.
- **JavaScript (sem a tag script)** -- Código de script executado quando a página carrega. Você também pode colar aqui o trecho de incorporação de um fornecedor com as tags `<script>` incluídas, e ele será executado no site publicado.

Se você colar apenas um endereço web (como o link de uma imagem) na caixa de JavaScript, a caixa fica vermelha com o aviso *"Isto é um endereço web, não JavaScript."* Um endereço solto nessa caixa não faz nada. Para mostrar uma imagem, use um elemento **Imagem** ou coloque `<img src="...">` em **Conteúdo HTML**.

### Usando o elemento Calendário {#using-the-calendar-element}

O elemento **Calendário** mostra os eventos de um dos seus calendários:

1. Em **Selecionar**, escolha **Calendário do grupo** (os eventos de um grupo -- a lista mostra os grupos de que você participa) ou **Calendário curado** (um calendário que você montou em **Calendários**; veja [Calendário curado](../calendars/curated-calendar.md)).
2. Em **Selecionar calendário**, escolha o grupo ou o calendário.
3. Em **Exibição**, escolha como mostrar:
   - **Calendário mensal** -- Um grid mensal que os visitantes podem percorrer. Cada evento é colorido pelo grupo ao qual pertence, então os eventos de um grupo têm a mesma cor em todos os calendários. O B1 escolhe as cores automaticamente; não há nada a configurar.
   - **Próximos eventos** -- Um grid de blocos para os próximos eventos (12 por padrão; altere com a configuração **Número de eventos**), com um evento que se repete exibido uma vez na próxima data. Cada bloco mostra a foto do evento (ou o título sobre a cor escura do seu tema, quando não há foto), um selo de data, o dia e o horário e a primeira linha da descrição. Um botão **Assinar** acima dos blocos permite que os visitantes copiem o link ICS do calendário ou o baixem. Uma configuração de **Layout** aparece para esta exibição: **Grade** (o padrão) ou **Rolagem (automática)**, que coloca os blocos em uma única linha que avança sozinha (veja [Layouts com rolagem](#scrolling-layouts)). Para um **Calendário curado**, ative a configuração **Selo do grupo** para mostrar o nome do grupo de cada evento no canto superior direito do bloco, na cor do calendário daquele grupo. Eventos de grupos arquivados ou confidenciais não recebem selo.
4. Para mostrar apenas alguns eventos, digite uma tag em **Somente eventos com a tag** -- por exemplo, `youth`. Somente os eventos cujas **Tags** incluem essa palavra aparecem. Deixe em branco para mostrar todos os eventos. As tags são definidas em cada evento; veja [Adicionando e editando eventos](../calendars/creating-calendars.md#adding-and-editing-events).

Em qualquer uma das exibições, clicar em um evento abre a página própria dele no seu site. A página do evento mostra a foto, o título, a data e o horário e a descrição do evento, além de uma caixa com **Quando** (incluindo o padrão de repetição, para um evento recorrente) e **Onde** (as salas reservadas para ele). Ela também tem um botão **Inscrever-se neste evento** quando as inscrições estão ativadas, e um link **Adicionar ao meu calendário** que baixa o evento como arquivo de calendário. A página foi preparada para que os buscadores possam mostrar a data e os detalhes do evento nos resultados. As páginas de eventos de calendários curados exibidas nas suas páginas (para eventos dos próximos seis meses) também são listadas no mapa do site, para que os buscadores as encontrem.

### Layouts com rolagem {#scrolling-layouts}

O layout **Rolagem (automática)** do **Navegador de grupos**, da **Lista de grupos** e da exibição **Próximos eventos** do elemento Calendário coloca os blocos em uma única linha, em vez de em um grid. No celular, cada bloco ocupa a linha inteira; no computador, dois blocos cabem lado a lado. Quando há mais blocos do que cabem, a linha:

- Avança um bloco a cada quatro segundos, voltando ao primeiro bloco depois do último.
- Pausa enquanto um visitante passa o mouse, toca ou navega com a tecla Tab sobre ela, e retoma alguns segundos depois.
- Mostra uma fileira de pontos embaixo, um por bloco, com o ponto do bloco atual preenchido. Os visitantes podem clicar em um ponto para ir até aquele bloco.

Em dispositivos configurados para reduzir movimento, a linha fica parada e os visitantes deslizam ou rolam por conta própria. Se todos os blocos couberem, a linha não se move e nenhum ponto aparece.

### Selecionando e organizando elementos {#selecting-and-arranging-elements}

Clique em um elemento para selecioná-lo. Uma borda fina marca a seleção, uma pequena barra de ferramentas aparece acima dele com **Duplicar**, **Mover para cima**, **Mover para baixo** e **Excluir**, e as configurações do elemento abrem no painel à direita. O cabeçalho do painel mostra um caminho de navegação de onde o elemento está -- por exemplo **Seção > Linha > Coluna > Imagem** -- e você pode clicar em qualquer parte dele para ir até aquela seção, linha ou coluna (o painel chama uma coluna selecionada de **Contêiner de layout**). Pressione **Esc** para desselecionar.

Com um elemento selecionado, você também pode arrastar as pequenas alças nas bordas dele para alterar o espaçamento diretamente na página: as alças azuis definem a margem (espaço fora do elemento) e as alças laranja definem o preenchimento (espaço dentro do elemento). Uma dica mostra o valor enquanto você arrasta.

Para reordenar, arraste seções ou elementos usando o ícone de alça (seis pontos) para movê-los. Você pode arrastar elementos dentro de uma seção ou movê-los entre seções; enquanto arrasta, os alvos **Rolar para cima** e **Rolar para baixo** aparecem no topo e na base de uma página longa, para que você alcance o restante dela. Excluir um elemento ou uma seção pede confirmação (**Excluir elemento?** / **Excluir seção?**); ambos podem ser desfeitos com **Desfazer** logo em seguida.

### Atalhos de teclado {#keyboard-shortcuts}

- **Ctrl+Z** / **Cmd+Z** -- Desfazer; **Ctrl+Shift+Z** (ou **Ctrl+Y**) / **Cmd+Shift+Z** -- Refazer
- **Delete** ou **Backspace** -- exclui o elemento selecionado (após confirmar)
- **Ctrl+D** / **Cmd+D** -- duplica o elemento selecionado
- **Alt+Cima** / **Alt+Baixo** -- move o elemento selecionado para cima ou para baixo
- **Esc** -- desseleciona e fecha o painel de configurações

Os atalhos são ignorados enquanto você digita em uma caixa de texto, então não atrapalham a edição do conteúdo.

## Estilizando sua página {#styling-your-page}

### Estilos de seção {#section-styles}

Clique em uma seção (ou no botão **Configurações da seção**) para abrir o painel **Editar seção**. Você pode definir:

- **ID** -- um nome de âncora opcional para a seção, como `equipe`. Os visitantes podem então ir diretamente até ela com um link como `/sobre#equipe`, e um link de navegação pode apontar para ela da mesma forma.
- **Classe CSS** -- nomes de classe opcionais separados por espaço para a seção, que você pode estilizar em **CSS personalizado**, em [Aparência](./appearance.md#custom-css-and-javascript).
- **Cores atuais** -- uma amostra mostra as cores de fundo e de texto atuais da seção. Na aba **Sugeridas**, clique em uma das combinações criadas a partir da sua [paleta](./appearance.md#color-palette); só são oferecidos pares com contraste suficiente, e uma cor de link correspondente é escolhida para você. Na aba **Personalizada**, defina o **Tipo de fundo** -- **Cor** (um seletor de cor, uma linha de cinzas, as amostras da sua paleta ou um valor digitado em **Fundo**), **Imagem** (**Selecionar foto** da sua galeria) ou **Vídeo do YouTube** (informe o **ID do YouTube**) -- e escolha a **Cor do título**, a **Cor do texto** e a **Cor do link** nas amostras da sua paleta. Com fundo de imagem, clique na figura para definir o **Ponto focal** (a parte mantida à vista quando a imagem é recortada), e use a **Opacidade do fundo** (de 0 a 1) e a **Cor da sobreposição** para tingir a imagem, de modo que o texto continue legível.
- **Visibilidade** -- **Ocultar no computador** ou **Ocultar no celular**.
- **Estilos** -- ajustes por seção de borda, cor, fonte, altura, altura da linha, margem, preenchimento e largura, para **Todos**, **Somente computador** ou **Somente celular** (veja [Estilos de uma seção ou elemento](#styles-for-one-section-or-element)).
- **Animações** -- um **Animação ao aparecer** e uma **Velocidade ao aparecer** para quando a seção rola para a tela (as mesmas opções dos elementos; veja o [grupo Animação](./element-reference.md#animation-group)).
- **Divisores de forma** -- um **Divisor superior** e um **Divisor inferior**. Escolha uma **Forma** (**Nenhuma**, **Onda**, **Ondas**, **Inclinada**, **Curva**, **Triângulo** ou **Picos**), depois a **Cor**, um **Estilo** de **Forma preenchida** (o padrão, uma faixa sólida) ou **Linhas** (a borda da forma desenhada como linhas finas, com uma **Cor da linha de destaque** para a última linha), a **Altura** em pixels (padrão 60) e **Inverter horizontalmente** para espelhá-la.

Clique em **Salvar** para aplicar as alterações, ou em **Cancelar** para descartá-las. O cabeçalho do painel também tem **Duplicar** (cria uma cópia da seção abaixo dela) e **Converter em**, que copia a seção para um novo [bloco de seção reutilizável](./blocks.md) depois que você dá um nome ao bloco. **Excluir** remove a seção e tudo o que há nela.

Uma seção que é um [bloco de seção](./blocks.md) colocado na página mostra apenas uma lista **Bloco** para escolher qual bloco exibir; edite o conteúdo do bloco em **Site > Blocos**.

### Configurações do elemento {#element-settings}

Clique em qualquer elemento para abrir o painel **Editar elemento**. A maioria dos elementos tem três grupos -- **Conteúdo** (os campos próprios do elemento), **Estilo** (ajustes de espaçamento, tamanho, borda, cor e fonte) e **Animação** -- além de um grupo **Avançado**, com uma caixa **Classe CSS**, e das chaves **Ocultar no computador** e **Ocultar no celular** no topo. Clique em **Salvar** para manter as alterações. Os campos de **Conteúdo** de cada elemento estão listados na [Referência de elementos](./element-reference.md).

### Estilos de uma seção ou elemento {#styles-for-one-section-or-element}

Para um controle mais fino, abra o painel **Estilos** nas configurações de uma seção ou o grupo **Estilo** nas configurações de um elemento, e clique em **Adicionar um estilo** em **Todos**, **Somente computador** ou **Somente celular**. Escolha uma **Propriedade** (como **Preenchimento superior**, **Tamanho da fonte**, **Cor de fundo** ou **Sombra do texto**), informe um valor e clique em **Atualizar**; clique em um estilo existente para alterá-lo ou em **Excluir** para removê-lo. Cada estilo se aplica somente a essa seção ou elemento, então não afeta o restante da página. A lista completa de propriedades está na [Referência de elementos](./element-reference.md#style-group).

:::tip
Se você precisar aplicar estilos em todo o site -- como uma fonte personalizada ou uma cor global --, use as configurações de [Aparência](./appearance.md) em vez de CSS personalizado em páginas individuais.
:::

## Visualizando sua página {#previewing-your-page}

Use os controles de prévia na barra de ferramentas para verificar como a página fica em diferentes tamanhos de tela:

- **Computador** -- visualização do navegador em largura total
- **Celular** -- visualização estreita, do tamanho de um celular

No celular, as colunas de uma linha se empilham uma sobre a outra, em largura total, a menos que você defina uma **Largura no celular** para elas nas configurações da linha. Listas de sermões e de podcast também empilham o texto de cada episódio abaixo da miniatura no celular.

Para ver a página publicada exatamente como os visitantes a veem, volte à lista de Páginas e clique no caminho da página. Ela abre em uma nova aba do navegador.

## Verificando a acessibilidade {#checking-accessibility}

Clique no ícone **Verificar acessibilidade** na barra de ferramentas (ele mostra uma contagem quando são encontrados problemas) para abrir o painel **Acessibilidade**, que lista textos alternativos ausentes, contraste de cores baixo, títulos fora de ordem e links sem texto, agrupados por seção, com um botão **Mostrar na página** para cada um. Veja o [Verificador de acessibilidade](./accessibility-checker.md) para cada regra e como corrigi-la.

## Desfazendo alterações {#undoing-changes}

O editor acompanha o seu histórico de edições automaticamente. Use os botões da barra de ferramentas ou os atalhos de teclado para navegar:

- **Desfazer** (Ctrl+Z / Cmd+Z) -- reverte a sua última ação
- **Refazer** (Ctrl+Shift+Z ou Ctrl+Y / Cmd+Shift+Z) -- reaplica uma ação desfeita

Você também pode voltar a um ponto anterior. Abra o menu **Mais** (⋮) na barra de ferramentas e clique em **Ver histórico**. A caixa **Histórico de edições** lista cada alteração com o horário, marcando onde você está agora como **(atual)**. Clique em uma entrada (ou no botão **Restaurar para este ponto**) para devolver a página ao estado que tinha naquele ponto.

:::info
As alterações feitas depois do ponto restaurado permanecem no histórico, então você pode usar **Refazer** ou escolher uma entrada posterior para avançar novamente. Quando você faz uma nova edição, essas entradas posteriores são substituídas por ela.
:::

## Salvando e publicando {#saving-and-publishing}

Mover, duplicar e excluir seções e elementos, arrastar as alças de espaçamento e adicionar conteúdo são salvos assim que você faz essas ações; as alterações feitas dentro de um painel de configurações são salvas quando você clica no botão **Salvar** dele. O indicador de status na barra de ferramentas mostra **Salvando…** enquanto um salvamento está em andamento, **Todas as alterações salvas** (com o tempo decorrido) quando tudo está armazenado, ou **Não foi possível salvar** se um salvamento falhou -- nesse caso, verifique a sua conexão e tente a alteração novamente.

### Estado de rascunho e publicação {#draft-and-published-state}

As páginas podem ter um estado **publicado**, que controla quando os visitantes veem as suas alterações. A barra de ferramentas exibe um chip de situação com o estado atual:

- **Ativa ao salvar** -- A página não usa um fluxo de publicação. Toda alteração salva vai ao ar imediatamente. Este é o padrão para páginas novas.
- **Alterações não publicadas** -- A página já foi publicada antes, mas você fez alterações desde a última publicação. Os visitantes ainda veem a versão publicada anteriormente.
- **Publicada** -- A página está no ar e o conteúdo salvo corresponde ao que os visitantes veem.

Para publicar as suas alterações, clique no botão **Publicar** na barra de ferramentas. A página passa a ficar no ar imediatamente.

Para voltar à última versão publicada sem afetar o que os visitantes veem, abra o menu de três pontos (⋮) e clique em **Descartar alterações não publicadas**.

Para deixar de usar o fluxo de publicação, abra o menu de três pontos e clique em **Desativar publicação**. As edições então voltam a ir ao ar imediatamente.

:::tip
Use o fluxo de rascunho e publicação quando quiser preparar uma página -- por exemplo, para um evento que se aproxima -- e só colocá-la no ar no momento certo. Monte e visualize a página e, quando estiver pronto, clique em Publicar.
:::

## Artigos relacionados {#related-articles}

- [Referência de elementos](./element-reference.md) -- Cada elemento e cada uma de suas configurações
- [Verificador de acessibilidade](./accessibility-checker.md) -- O que o editor verifica e como corrigir cada problema
- [Blocos reutilizáveis](./blocks.md) -- Crie o conteúdo uma vez e coloque-o em muitas páginas
- [Gerenciando páginas](./managing-pages.md) -- Crie páginas, defina URLs e gerencie a navegação do site
- [Aparência](./appearance.md) -- Defina cores, fontes e identidade visual do site
- [Arquivos](./files.md) -- Envie imagens e documentos para usar no editor
- [Criando formulários](../forms/creating-forms.md) -- Crie formulários que você pode incorporar em páginas
