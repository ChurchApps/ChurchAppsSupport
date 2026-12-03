---
title: "Downloads e Armazenamento"
description: "Veja o que o FreePlay salvou em uma TV, reproduza ou exclua downloads em Configurações e saiba como o FreePlay libera espaço sozinho quando o armazenamento fica baixo."
---

# Downloads e Armazenamento

<div class="article-intro">

Tudo o que o FreePlay reproduz offline fica no armazenamento da TV. A tela **Downloads**, em **Configurações**, lista as lições e pastas que você salvou, permite reproduzi-las de novo sem conexão e excluí-las para liberar espaço. O FreePlay também limpa downloads antigos sozinho quando o dispositivo fica cheio.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale o FreePlay e abra-o. Veja [Primeiros passos](./index.md)
- Baixe algo antes, por exemplo uma lição de um provedor. Veja [Navegando e baixando conteúdo](../content-providers/browsing-content.md)

</div>

## Abrindo a tela Downloads

1. Abra **Configurações** na parte inferior da barra lateral.
2. Selecione **Downloads** (a linha diz **Reproduzir ou excluir conteúdo salvo neste dispositivo**).

A tela **Downloads** mostra uma grade de cartões, três por linha. Cada cartão tem uma imagem de capa (ou um ícone de download quando não há imagem), um título e uma descrição, quando existe. O download mais recente aparece primeiro.

Se nada tiver sido salvo nesta TV, a tela diz **Nenhum download ainda**.

## O que aparece aqui

A tela Downloads lista o conteúdo que você salvou de propósito:

- **Downloads de provedores** - Uma lição ou pasta que você baixou com o botão **Baixar** de um provedor de conteúdo
- **Planos** - O plano de culto atual baixado no [Modo de Plano](../plan-mode/index.md)

Dois tipos de arquivos salvos são gerenciados em outro lugar e não aparecem nesta lista:

- **Conteúdo agendado** - Arquivos que uma TV no [Modo Agendado](../scheduled-mode/index.md) baixa para o seu calendário. O FreePlay adiciona e remove esses arquivos sozinho, conforme o calendário muda
- **Slides de avisos** - Gerenciados nas **Configurações do provedor**. Veja [Avisos](../content-providers/announcements.md)

:::info
O FreePlay verifica cada download quando a tela é aberta. Se algum dos arquivos de um download estiver faltando no armazenamento, esse download sai da lista. Baixe-o de novo no provedor para recuperá-lo.
:::

## Reproduzindo um download

1. Destaque um cartão com o controle remoto e pressione **Selecionar**.
2. O player abre e reproduz o conteúdo do armazenamento, então funciona sem conexão com a internet.
3. Pressione **Voltar** para retornar à tela **Downloads**.

Veja [Reproduzindo conteúdo](../content-providers/playing-content.md) para os controles remotos durante a reprodução.

## Excluindo um download

1. Destaque o cartão que você quer remover. Um ícone de lixeira aparece no canto superior direito dele.
2. Vá até o ícone da lixeira e pressione **Selecionar**. Você também pode pressionar e segurar **Selecionar** sobre o cartão.
3. Os arquivos do download são removidos imediatamente e o cartão desaparece. Não há etapa de confirmação.

Uma lição excluída pode ser baixada de novo do provedor a qualquer momento.

## Como o FreePlay libera espaço sozinho

Quando o espaço livre cai abaixo de cerca de 500 MB, o FreePlay remove os downloads que você ficou mais tempo sem reproduzir, até que cerca de 1 GB esteja livre de novo. Ele remove lições inteiras, nunca metade de uma, e nunca remove a lição que está sendo baixada no momento.

Essa verificação roda sempre que o FreePlay começa um novo download, inclusive quando uma TV no Modo Agendado busca o conteúdo do calendário. Assim, uma TV pareada a um calendário pode apagar downloads antigos de provedores para abrir espaço para o que está agendado.

:::warning
Uma TV no Modo Agendado para de baixar o conteúdo do calendário quando há menos de cerca de 300 MB livres e nada mais pode ser removido. No FreePlay Admin, uma tela nessa situação mostra **N arquivos faltando**. Exclua os downloads de que não precisa ou use um dispositivo com mais armazenamento. Veja [Escolhendo um dispositivo](./choosing-a-device.md).
:::

## Verificando o espaço livre

O FreePlay não mostra os números de armazenamento na TV. As configurações do próprio dispositivo mostram, por exemplo em **Configurações > Minha Fire TV > Sobre** em uma Fire TV.

Para uma TV pareada a um calendário, o FreePlay Admin também mostra o armazenamento. Abra a tela pela página **Telas** e veja **Armazenamento** na seção **Dispositivo**, que indica **N GB livres**. Veja [Gerenciando telas e grupos](../scheduled-mode/managing-screens.md).

## Artigos relacionados

- **[Navegando e baixando conteúdo](../content-providers/browsing-content.md)** - Baixe as lições antes do domingo
- **[Escolhendo um dispositivo](./choosing-a-device.md)** - Por que o tamanho do armazenamento importa na hora de comprar um dispositivo
- **[Reprodução agendada na TV](../scheduled-mode/scheduled-playback.md)** - Como uma TV pareada baixa a semana seguinte
