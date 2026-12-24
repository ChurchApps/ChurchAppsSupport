---
title: "Reproduzindo o plano de hoje"
description: "Use a tela Plano de hoje em uma TV com FreePlay: baixe o plano de culto atual, pressione Iniciar plano, saiba como ele é atualizado e desative o Modo Plano quando terminar."
---

# Reproduzindo o plano de hoje

<div class="article-intro">

Assim que uma TV segue um tipo de plano do B1 Admin, um item **Plano de hoje** fica no topo da barra lateral. Ele abre a tela de download do plano, onde o FreePlay baixa a mídia do plano atual e um voluntário pressiona **Iniciar plano** quando a aula começa. Esta página aborda essa tela, como o plano se mantém atualizado e como parar de seguir um plano.

</div>

## Vídeo de treinamento

<YouTube id="bmcNuFINZNs" title="Reproduzindo o plano de hoje com o Modo Plano" next="Reprodução agendada na TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Pareie a TV a um tipo de plano no B1 Admin. Veja [Parear seu dispositivo](./device-pairing.md)
- Certifique-se de que há um plano agendado para esse tipo de plano no B1 Admin

</div>

## A tela Plano de hoje

Selecione **Plano de hoje** no topo da barra lateral. O FreePlay carrega o plano atual do tipo de plano da TV e mostra:

- A imagem de capa do plano, quando houver uma
- O **título** do plano (ou **Plano de culto** se não tiver um) e sua **data do culto**
- **Baixando item X de Y** enquanto os arquivos do plano são salvos na TV
- O botão **Iniciar plano** assim que todos os arquivos estiverem baixados
- O número da versão do FreePlay em letras pequenas abaixo

A barra lateral fica oculta enquanto esta tela está aberta, para que o plano ocupe toda a TV. Pressione **Voltar** para abri-la.

:::tip
O FreePlay também baixa o plano atual em segundo plano toda vez que o aplicativo inicia, então os arquivos normalmente já estão prontos antes de você abrir **Plano de hoje**.
:::

## Iniciando a reprodução

1. Aguarde até que **Iniciar plano** apareça.
2. Pressione **Selecionar** no seu controle remoto.
3. O player abre com os itens do plano em ordem. Use o controle remoto como descrito em [Reproduzindo conteúdo](../content-providers/playing-content.md). Pressione **Cima** para pular para qualquer item e **Voltar** para retornar à tela de download do plano.

## Como o plano se mantém atualizado

- Enquanto a tela **Plano de hoje** estiver aberta, o FreePlay verifica o plano a cada hora e baixa o que tiver mudado.
- Toda semana, quando o B1 Admin tem um novo plano atual para o tipo de plano, a TV o obtém sozinha. Ninguém precisa parear a TV novamente.
- Os planos baixados também aparecem em **Configurações > Downloads**, para que você possa reexibir um plano ou excluí-lo. Veja [Downloads e armazenamento](../getting-started/downloads-and-storage.md).

## Se o plano não carregar

- Se a TV já tiver uma escala salva, ela oferece essa com a nota **Não foi possível verificar uma escala mais recente. Esta é a que está salva nesta TV.**
- **Não foi possível carregar o plano** com **Verifique se há um plano agendado para este tipo de plano** significa que o B1 Admin não tem um plano atual para esse tipo. Agende um e depois selecione **Tentar novamente**.
- **Você está offline** (**O acesso à internet está indisponível no momento**) significa que a TV não consegue acessar a internet. Se o plano tiver sido baixado antes, pressione **Reproduzir conteúdo baixado** para reproduzi-lo mesmo assim. Veja [Solucionando problemas no FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## Conectando o B1.Church como provedor {#connecting-b1church-as-a-provider}

O provedor de conteúdo B1.Church oferece o mesmo plano atual sem o fluxo de código de pareamento:

1. Abra **Configurações > Provedores** e selecione **B1.Church**.
2. Siga os passos **Conectar ao B1.Church** na tela (leia o QR code ou acesse o endereço exibido e digite o código). Veja [Conectando a provedores](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Se a aprovação no B1 Admin também atribuir um tipo de plano a esta TV, o FreePlay mostra **Conectado!** e abre a tela de download do plano. A partir daí, **Plano de hoje** aparece na barra lateral.

Depois que o B1.Church estiver conectado, a tela **Configurações do provedor** dele tem a chave **Baixar automaticamente a lição de hoje** (*Usar este provedor como fonte da lição de hoje e pré-baixar os arquivos*). Ativá-la faz do B1.Church a fonte do **Plano de hoje** e baixa o plano atual imediatamente. Essa chave só aparece para o B1.Church, porque ele é o único provedor da TV que pode fornecer um plano.

## Desativando o Modo Plano

Não há um botão de desparear para o Modo Plano na TV; a linha **Parear a um calendário** em **Configurações** continua mostrando **Não pareada** enquanto a TV segue um plano. Para parar de seguir um plano:

- **No B1 Admin**, remova a tela em **Perfil > Dispositivos**. A TV deixa de receber planos desse tipo.
- **Na TV**, se o B1.Church estiver conectado como provedor, abra **Configurações > Provedores > B1.Church** e desative **Baixar automaticamente a lição de hoje**. O FreePlay esquece o plano atual e **Plano de hoje** sai da barra lateral.
- **Pareie a TV a um calendário.** Uma TV pareada a um calendário sempre abre no player agendado. Veja [Pareando uma tela](../scheduled-mode/pairing-a-screen.md).

## Artigos relacionados

- **[Parear seu dispositivo](./device-pairing.md)** - Pareie a TV a um tipo de plano com o código de quatro letras
- **[Reproduzindo conteúdo](../content-providers/playing-content.md)** - Controles remotos durante a reprodução
- **[Agendando o calendário](../scheduled-mode/scheduling-the-calendar.md)** - Reproduza o plano atual em um horário definido, sem ninguém pressionar Iniciar
