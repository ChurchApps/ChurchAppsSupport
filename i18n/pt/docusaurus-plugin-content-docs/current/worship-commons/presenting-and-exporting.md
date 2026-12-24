---
title: "Apresentando e Exportando Músicas do WorshipCommons"
sidebar_label: "Apresentando e Exportando"
description: "Conduza o louvor ou projete letras de uma música do WorshipCommons pelo seu navegador, ou exporte os slides para FreeShow, OpenLP, ProPresenter, PowerPoint, OnSong ou Planning Center, ou B1."
---

# Apresentando e Exportando Músicas do WorshipCommons

<div class="article-intro">

O WorshipCommons pode colocar a letra de uma música em uma tela diretamente do seu navegador, sem instalar nada. Se a sua igreja já usa um software de apresentação, baixe os slides da música para FreeShow, OpenLP, ProPresenter ou PowerPoint, copie-a para o OnSong ou o Planning Center, ou adicione a música à biblioteca de músicas do seu B1 Admin.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Abra a página da música em [worshipcommons.org](https://worshipcommons.org). Veja [Como Encontrar Músicas](./finding-songs.md).
- Para mostrar a letra em uma TV ou projetor, conecte o seu computador a ele com um cabo HDMI (ou transmita a sua tela).

</div>

## Conduzindo o louvor pelo navegador {#leading-worship-from-the-browser}

**Conduzir o louvor** é uma visão em tela cheia que toca a música e mostra as palavras linha por linha, destacando cada palavra enquanto é cantada. Foi feita para um pequeno grupo, uma sala de aula ou uma igreja em casa sem banda.

1. Na página da música, escolha o tom desejado e clique em **Conduzir o louvor**. (O botão aparece quando a música tem um arquivo de melodia ou uma gravação para acompanhar.)
2. Confira o rótulo ao lado do botão de play. Ele indica o que vai tocar: **Instrumental** (a mistura sem voz feita a partir dos stems da música), **Gravação de demonstração**, **Acompanhamento** ou **Prévia (sintetizada)** (um piano tocando o arquivo da melodia).
3. Escolha o **Tom**. A lista é dividida em **Tons publicados** (o tom recomendado da música aparece marcado como **(recomendado)**) e **Prévia — ainda não revisado** para todos os outros tons. Quando uma gravação toca, o tom fica travado no tom em que foi cantada.
4. Ajuste o controle de **Andamento** (50%–150%). O BPM é atualizado conforme você move o controle.
5. Quando a música toca uma prévia ao piano, escolha **Piano** ou **Órgão**.
6. Clique em **Estrofes** para escolher quais seções cantar. Marque ou desmarque cada uma e use **↑** e **↓** para mudar a ordem. A lista **Ordem de execução** abaixo mostra o resultado e destaca a seção em que você está.
7. Deixe **Contagem** marcada para um compasso de cliques antes de a música começar.
8. Clique em **▶ Tocar**. O botão mostra **Contando...** durante a contagem e **❚❚ Pausar** enquanto toca.

A tela mostra o nome da seção atual, a linha atual com as palavras cantadas destacadas e a próxima linha (ou a primeira linha da próxima seção, com o nome dela). Uma barra de progresso na parte inferior mostra em que ponto do conjunto de estrofes você está. Quando a última seção termina, a reprodução para e volta ao início.

Use **Em branco** para ocultar as palavras (clique na tela ou pressione **B** para trazê-las de volta), **Contraste** para uma tela de alto contraste e **Tela cheia** para ocupar a tela inteira. Clique em **Colocar isto na TV** para três passos rápidos: conecte um cabo HDMI ou transmita a tela inteira, pressione **F** para tela cheia e espelhe a exibição.

:::tip
Atalhos de teclado: **Espaço** tocar/pausar, **← →** mover uma linha, **↑ ↓** mover uma seção, **B** em branco, **H** contraste, **F** tela cheia, **Esc** fecha um painel aberto ou volta para a música. Clique em **Mostrar atalhos** ou **Ocultar atalhos** na parte inferior da tela para alternar a legenda. Veja [Atalhos de teclado](./keyboard-shortcuts.md).
:::

:::info
Se uma música não tiver marcações de tempo das palavras, Conduzir o louvor distribui a letra igualmente pela melodia, para que **▶ Tocar** continue funcionando; o destaque é aproximado. Músicas com a **saída com destaque palavra por palavra** indicada na aba Sobre e direitos seguem a música com precisão.
:::

## Projetando a letra {#projecting-lyrics}

**Abrir projetor** mostra uma seção da letra por tela, e você passa por elas manualmente. Use quando tiver músicos ao vivo.

1. Na página da música, localize o painel **Projeção** e clique em **Abrir projetor**.
2. Pressione **F** ou clique em **Tela cheia** para ocupar a tela inteira.
3. Clique na tela, ou pressione **Espaço**, **→**, **↓** ou **Page Down**, para ir ao próximo slide. Pressione **←**, **↑**, **Page Up** ou **Backspace** para voltar. **Home** e **End** vão ao primeiro e ao último slide. Clique no nome de uma seção na parte inferior para ir direto a ela.
4. Pressione **B** (ou **.**) para deixar a tela em branco e **H** para alto contraste.
5. Pressione **Esc** (ou clique em **← Voltar para a música**) quando terminar.

A barra inferior mostra a seção atual, a contagem de slides (por exemplo **3 / 7**) e **Próximo:** com o nome da seção seguinte. A linha de crédito da música também aparece na tela.

## Exportando slides {#exporting-slides}

O painel **Projeção** na página da música tem um botão para cada ferramenta. Clique em um para baixar a música:

| Botão | O que você recebe | Como importar |
| --- | --- | --- |
| **FreeShow** | Um arquivo `.show` | No [FreeShow](https://freeshow.app), use **Importar** e escolha **FreeShow** |
| **PowerPoint** | Uma apresentação `.pptx`, texto branco sobre preto, uma seção por slide | Abra no PowerPoint, Keynote ou LibreOffice |
| **OpenLP** | Um arquivo `.xml` do OpenLyrics | No OpenLP, use **Músicas**, depois **Importar**, e escolha **OpenLyrics** |
| **ProPresenter** | Um arquivo `.txt` simples com o nome da seção antes de cada slide | No ProPresenter, use **Arquivo**, depois **Importar**, depois **Arquivo…** |
| **OnSong / PCO** | Copia a música para a área de transferência como texto ChordPro, com as seções como linhas `Estrofe 1:` | Cole no OnSong ou no Planning Center |

Cada exportação é feita a partir do mesmo modelo de slides do projetor da web, então o que você vê em **Abrir projetor** é o que o arquivo contém. Os acordes são removidos, indicações de execução como **(2x)** ou **Repetir** são descartadas, e o último slide traz a atribuição da música e o crédito da licença. Os arquivos FreeShow e OpenLyrics também trazem título, autor, direitos autorais e número CCLI como metadados.

A nota abaixo dos botões informa como os slides são divididos. Se a música tiver um mapa de forma aprovado, os slides seguem esse mapa; caso contrário, seguem as estrofes como estão escritas.

:::info
As exportações a partir da página da música usam o tom original da música e a ordem padrão das seções. Para exportar no tom que você escolheu, com as seções que deseja, e para várias músicas de uma vez, monte um [plano de culto](./service-plans.md) e use os botões de exportação ali.
:::

## Adicionando músicas do WorshipCommons ao B1

Se a sua igreja planeja os cultos no B1 Admin, você não precisa baixar nada. As músicas publicadas do WorshipCommons aparecem na busca de músicas do B1 Admin sob **WorshipCommons — gratuitas**. Clique em uma para adicioná-la à sua biblioteca de músicas, com a letra e os acordes, e um link de volta para a página dela no WorshipCommons.

Veja [Músicas no B1 Admin](../b1-admin/serving/songs.md#free-songs-from-worshipcommons) para os passos.

## Artigos relacionados

- [A Página da Música](./song-page.md) -- Defina o tom, imprima uma cifra e pratique
- [Planos de culto](./service-plans.md) -- Planeje, compartilhe e exporte um conjunto completo
- [Atalhos de teclado](./keyboard-shortcuts.md) -- Cada tecla para Conduzir o louvor, o projetor e o modo palco
- [Músicas no B1 Admin](../b1-admin/serving/songs.md) -- Gerencie a biblioteca de músicas da sua igreja
