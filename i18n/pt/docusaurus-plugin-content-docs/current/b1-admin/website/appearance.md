---
title: "Aparência"
description: "Defina cores, fontes, espaçamento, logo e navegação do site da sua igreja no B1 Admin, além de widgets, análises GA4, redirecionamentos e CSS personalizado."
---

# Aparência

<div class="article-intro">

A página Aparência permite personalizar o visual geral do site da sua igreja. De cores e fontes a espaçamento e CSS personalizado, você controla todos os aspectos visuais do seu site em um só lugar.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Conclua a [Configuração inicial](./initial-setup.md) do seu site
- Tenha o logo da sua igreja em formato PNG, com fundo transparente e proporção de 4:1
- Conheça as cores da marca da sua igreja (valores hexadecimais), caso já tenha um guia de estilo

</div>

## Acessando as configurações de aparência {#accessing-appearance-settings}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo) e expanda **Site**.
2. Clique em **Aparência**.
3. A página **Estilos do site** é carregada. O cartão **Tema, fontes e rodapé** mostra a lista **Configurações de estilo** à esquerda e uma prévia de um site de exemplo à direita. Como a página informa, trata-se de um site de exemplo com as suas cores, fontes e logos, não do seu conteúdo real; ele também aplica o seu CSS personalizado para que você confira o efeito. Abaixo dele estão os cartões **Anúncio e widgets** e **Redirecionamentos e análises**.

Se a sua igreja tiver mais de um site, use o seletor de sites no cabeçalho para escolher de qual site você está editando os estilos. Veja [Aparência e vários sites](#appearance-and-multiple-websites).

## Paleta de cores {#color-palette}

1. Clique em **Paleta de cores** no painel Configurações de estilo.
2. Em **Valores de cor**, você verá as cinco **Cores base** -- **Clara** (o tom mais claro, para fundos de seção), **Destaque claro** (destaque suave para fundos discretos), **Destaque** (o destaque principal para botões e realces), **Destaque escuro** (destaque profundo para títulos e links) e **Escura** (o tom mais escuro, para o texto do corpo) -- e as **Cores semânticas**: **Primária** (botões e links principais), **Secundária**, **Sucesso**, **Alerta** e **Erro**. As cores base são as amostras oferecidas em todo o editor de páginas; as cores semânticas definem as opções de **Cor** do elemento **Botão link** e as mensagens de status. A **Primária** também colore os botões integrados do seu site público e das páginas incorporadas (por exemplo, os botões dos formulários de doação, inscrição e cadastro); sem uma Primária salva, eles usam a sua cor **Destaque**.
3. Clique em qualquer amostra de cor para abrir o seletor de cores. Arraste o seletor ou digite um valor hexadecimal para escolher a sua cor.
4. A **Prévia de combinações de cores** mostra cada par das suas cores base como fundo e texto, para que você veja quais combinações se leem bem juntas.
5. Use as **Paletas sugeridas** (dezesseis esquemas prontos, de **Paleta 1** a **Paleta 16**) para começar com um esquema de cores já pronto. Clicar em uma paleta apenas carrega as suas cinco cores base no editor; suas cores semânticas são mantidas.
6. Clique em **Salvar paleta** para aplicar as cores ao site, ou em **Cancelar** para descartá-las.

## Tipografia {#typography}

1. Clique em **Fontes** no painel Configurações de estilo.
2. Clique no botão **Fonte de títulos** ou **Fonte do corpo** para abrir o seletor **Escolha uma fonte**, que lista as Google Fonts por popularidade, dez por página, cada uma com uma linha de **Amostra** naquela fonte. Digite em **Pesquisar** para encontrar uma fonte pelo nome, ou use o **Filtro de categoria** (**Serifada**, **Sem serifa**, **Display**, **Manuscrita** ou **Monoespaçada**). Clique em uma fonte para escolhê-la. Você também pode clicar em uma das **Combinações de fontes populares** -- pares de Open Sans, Montserrat, Oswald, Roboto, Poppins, Playfair Display, Lato, Raleway e Inter -- para definir as duas fontes de uma vez. A **Prévia de tipografia** mostra títulos e texto do corpo com as suas escolhas atuais.
3. Clique em **Salvar fontes** para aplicar as suas escolhas de fonte.
4. Para ajustar a hierarquia de tamanhos dos Títulos 1 a 4, clique em **Escala tipográfica** no painel Configurações de estilo. Defina o **Tamanho base (px)** do texto do corpo (de 12 a 24, padrão 16), o multiplicador **Escala tipográfica** aplicado a cada nível de título (de 1,1 a 2, padrão 1,25) e a **Altura da linha** do texto do corpo (de 1 a 2,5, padrão 1,6). A **Prévia** mostra o tamanho em pixels resultante de cada título e do texto pequeno. Clique em **Salvar tipografia**.

## Espaçamento {#spacing}

1. Clique em **Escala de espaçamento** no painel Configurações de estilo.
2. Ajuste os seis **Valores de espaçamento** em pixels: **Extra pequeno** (padrão 4), **Pequeno** (8), **Médio** (16), **Grande** (24), **Extra grande** (32) e **2X grande** (48). Os **Exemplos práticos** abaixo -- uma linha de ícones, um cartão, uma seção de destaque e um banner de largura total -- são redesenhados conforme você digita, para que você veja como cada valor afeta o layout.
3. Clique em **Salvar espaçamento** para aplicar os valores em todo o seu site. São também os passos em que as alças de espaçamento do editor de páginas se encaixam.

## Logo e identidade visual {#logo-and-branding}

1. Clique em **Logo** no painel Configurações de estilo.
2. Em **Logos principais**, clique em **Enviar logo para fundo claro** e **Enviar logo para fundo escuro** (ou em **Editar ...** para substituir um deles). Cada um abre uma ferramenta de recorte travada na proporção 4:1 e salva em 1280 x 320 pixels; por isso, use um logo horizontal com fundo transparente.
3. Em **SEO e recursos do navegador**, envie uma **Imagem para redes sociais** para as prévias de links (recortada em 1200 x 630) e um **Favicon** para o ícone da aba do navegador (quadrado, salvo em 400 x 400; uma cópia pequena de 16 x 16 é criada automaticamente). A imagem para redes sociais é a figura que aparece quando alguém compartilha um link do seu site no Facebook, em uma mensagem de texto ou em outro aplicativo. Você a recorta em um formato largo de 1200 x 630 pixels, e ela é salva exatamente como recortada, preenchendo toda a prévia, sem borda.
4. Opcionalmente, digite um **Nome curto do PWA** (até 12 caracteres) -- o nome exibido embaixo do ícone do aplicativo da sua igreja quando alguém o adiciona à tela inicial do celular.
5. Clique em **Salvar alterações**. As imagens enviadas só são armazenadas depois que você salva; por isso, se tentar fechar ou recarregar a aba do navegador antes, ele avisará que há alterações não salvas.

Os logos são compartilhados por todos os sites da sua igreja, pelo seu aplicativo e por materiais impressos, como as folhas de chamada.

:::tip
Para melhores resultados, use um logo com fundo transparente em formato PNG. Isso garante que ele fique ótimo tanto em fundos claros quanto escuros, no seu site e no [aplicativo móvel](../settings/mobile-app.md).
:::

## Estilos de navegação {#navigation-styles}

Personalize as cores da barra de navegação do seu site, tanto para o modo sólido quanto para o transparente:

1. Clique em **Navegação** no painel Configurações de estilo
2. Configure as cores de **Cabeçalho (sólido)** e de **Cabeçalho sobre o destaque (transparente)**
3. Clique em **Salvar navegação** para aplicar as cores da navegação

Para instruções detalhadas, veja [Estilos de navegação](./navigation-styles.md).

## Rodapé do site {#site-footer}

Clique em **Rodapé do site** no painel Configurações de estilo para abrir o seu rodapé no editor de blocos (na primeira vez, o B1 cria para você um bloco vazio chamado **Rodapé do site**). Monte-o como qualquer seção de página -- por exemplo, com o seu endereço, os horários dos cultos e as redes sociais -- e clique em **Sair** quando terminar. O rodapé aparece na parte inferior de todas as páginas que usam o layout **Cabeçalho e rodapé**; enquanto você não adicionar conteúdo a ele, os visitantes veem um rodapé padrão com o logo para fundo escuro, o nome e o endereço da igreja. Cada um dos seus sites tem o próprio rodapé. Você também pode chegar ao rodapé a partir de qualquer página do editor, em **Mais** (⋮) > **Editar rodapé do site**. Veja [O seu rodapé do site é um bloco](./blocks.md#your-site-footer-is-a-block).

## Anúncio e widgets {#announcement--widgets}

Os widgets do site aparecem em todas as páginas, flutuando acima do conteúdo da página:

- **Faixa de anúncio** -- Uma barra que pode ser fechada, no topo do site, para mensagens com prazo, como um evento que está por vir ou uma mudança de culto.
- **Lançador** -- Um botão flutuante que abre um menu de acesso rápido, por exemplo com links para contribuir, fazer check-in ou ver o boletim.

1. Localize o cartão **Anúncio e widgets** abaixo das Configurações de estilo.
2. Para a **Faixa de anúncio**, marque **Ativada** e preencha o **Texto**, um **URL do link** e o **Texto do link** (opcionais), além da **Cor de fundo** e da **Cor do texto**. Defina uma **Data inicial** e uma **Data final** para exibir a faixa somente durante esse período. Marque **Rolar o texto pela faixa** para manter a faixa em uma linha e mover a mensagem (e o seu link) da direita para a esquerda. A rolagem pausa enquanto o visitante passa o mouse sobre a faixa, pressiona sobre ela ou navega até o seu link com a tecla Tab, e os visitantes cujo dispositivo está configurado para reduzir movimento veem a faixa normal com quebra de linha.
3. Para o **Lançador**, marque **Ativado**, depois clique em **Adicionar ação** para cada link (até cinco) e informe um **Rótulo**, um **URL** e um **Ícone**. Escolha a sua **Posição** (inferior direita ou inferior esquerda) e a sua **Cor**.
4. Clique em **Salvar**.

Desmarque **Ativada** e clique em **Salvar** para desligar um widget. Esses widgets se aplicam a todos os sites da sua igreja.

## Redirecionamentos e análises {#redirects--analytics}

O cartão **Redirecionamentos e análises** (abaixo das Configurações de estilo) reúne duas configurações diferentes, mas comumente necessárias:

- **Análises** -- Adicione o seu **ID de medição GA4** (formato `G-XXXXXXXXXX`) e clique em **Salvar** para acompanhar o tráfego de visitantes no seu site. O mesmo ID também registra as visualizações de página no aplicativo B1 da sua igreja (o portal de membros em `/mobile`, incluindo o aplicativo instalado), marcadas com um `display_mode` de `installed` ou `browser`, para que você consiga diferenciar as visitas pelo aplicativo instalado das visitas pelo navegador no Google Analytics.
- **Redirecionamentos** -- Associe um caminho de URL antigo a um novo, para que links de uma página que você moveu ou renomeou continuem funcionando, em vez de exibir erro 404. Digite o **Caminho de origem** antigo e o **Caminho de destino** novo, depois clique em **Adicionar**. O redirecionamento é salvo imediatamente e listado acima dos campos; clique no seu ícone de excluir para removê-lo. Os caminhos são salvos em minúsculas, com barra inicial e sem barra final. Ambos os caminhos são obrigatórios, não podem ser iguais, e uma igreja pode ter até 200 redirecionamentos. Um redirecionamento também tem prioridade sobre as páginas integradas do B1 (`/sermons`, `/stream`, `/donate`, `/bible` e `/votd`), então você pode enviar esse endereço para outro lugar (por exemplo, para a sua página de sermões ou para um canal do YouTube). Ele não substitui uma página que você mesmo criou no mesmo endereço. Exclua essa página primeiro se quiser que o redirecionamento seja aplicado.

## CSS e JavaScript personalizados {#custom-css-and-javascript}

1. Clique em **CSS e JavaScript** no painel Configurações de estilo.
2. Adicione **CSS personalizado** para sobrescrever os estilos padrão em personalizações avançadas. Para direcionar uma seção ou elemento, dê a ele uma **Classe CSS** no [editor de páginas](./page-editor.md#section-styles) e escreva uma regra para essa classe aqui.
3. Adicione **HTML personalizado** para códigos de rastreamento ou outros scripts. Esses scripts também são carregados no aplicativo do membro da sua igreja, a menos que você tenha salvado scripts separados para o aplicativo em [JavaScript do aplicativo](../settings/mobile-app.md#app-theme). Por exemplo, se você adicionar o Logos RefTagger aqui, as referências bíblicas nas publicações de [Notícias](/docs/b1-church/content/news) abertas no aplicativo também serão marcadas.
4. Use as seções **Exemplos comuns de CSS** e **Exemplos comuns de JavaScript** para trechos prontos, depois clique em **Salvar alterações**.

:::warning
O CSS personalizado é poderoso, mas pode quebrar o layout do seu site se usado incorretamente. A maioria das igrejas consegue o visual desejado com os controles integrados de cores, fontes e espaçamento. Use CSS personalizado somente se você se sentir à vontade com desenvolvimento web.
:::

:::info
Seu site aplica uma Política de Segurança de Conteúdo que bloqueia scripts embutidos vindos de qualquer outra origem. O campo **HTML personalizado** aqui, e o [elemento HTML](./page-editor.md#using-the-html-element) em páginas individuais, são as exceções confiáveis -- o código salvo ali é executado como está, então cole somente scripts de fontes em que você confia (tags de análise, widgets de chat e incorporações semelhantes).
:::

## Temas de estilo {#style-themes}

Se quiser um ponto de partida rápido, as **Paletas sugeridas** na seção Paleta de cores oferecem temas prontos, com cores coordenadas. Clique em um deles para carregá-lo, ajuste qualquer cor que quiser e depois clique em **Salvar paleta**. Um [modelo de site](./site-templates.md) também define um par de paleta e fontes, mas apenas em um site que nunca salvou uma paleta.

## Aparência e vários sites {#appearance-and-multiple-websites}

Se a sua igreja tiver [mais de um site](./managing-pages.md#multiple-websites), as configurações de **Paleta de cores**, **Fontes**, **Escala tipográfica**, **Escala de espaçamento**, **Navegação**, **CSS e JavaScript** e **Rodapé do site** pertencem ao site selecionado no seletor de sites. Um novo site começa mostrando os estilos do site principal; na primeira vez em que você salvar qualquer uma dessas configurações para ele, ele recebe a sua própria cópia, e os dois sites podem divergir a partir daí.

As configurações de **Logo**, **Anúncio e widgets** e **Redirecionamentos e análises** são compartilhadas por todos os sites da sua igreja.

## Próximos passos {#next-steps}

- [Gerenciando páginas](./managing-pages.md) -- Crie e organize as páginas do seu site
- [Arquivos](./files.md) -- Envie recursos de mídia para o seu site
