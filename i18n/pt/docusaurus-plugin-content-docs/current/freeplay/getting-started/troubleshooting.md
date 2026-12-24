---
title: "Solucionando problemas no FreePlay"
description: "Resolva problemas comuns do aplicativo FreePlay para TV: uma tela Offline, um vídeo que não reproduz, um código de pareamento ou login expirado, uma pasta vazia ou uma TV que perdeu a programação."
---

# Solucionando problemas no FreePlay

<div class="article-intro">

A maioria dos problemas do FreePlay se resume à conexão com a internet, a um código expirado ou a um arquivo que não foi baixado. Esta página lista as mensagens que você pode ver na TV, o que cada uma significa e o que fazer a respeito.

</div>

## A TV diz "Você está offline" {#the-tv-says-youre-offline}

Esta tela aparece no [Modo Plano](../plan-mode/index.md) quando o FreePlay não consegue acessar a internet para carregar o plano atual, ou quando o carregamento leva mais de alguns segundos.

- Se o plano tiver sido baixado antes, a tela diz **Você ainda pode reproduzir o que foi baixado com antecedência.** Pressione **Reproduzir conteúdo baixado** para reproduzi-lo a partir do armazenamento.
- Se nada tiver sido baixado, ela diz **Nada foi baixado para reprodução offline ainda. Verifique sua conexão e tente novamente.** Reconecte a TV ao Wi-Fi, depois pressione **Voltar** para retornar ao aplicativo e abra **Plano de hoje** na barra lateral novamente.

:::tip
Baixe o conteúdo da semana enquanto o prédio tem uma boa conexão. Tudo o que você baixar será reproduzido sem internet no domingo. Veja [Downloads e armazenamento](./downloads-and-storage.md).
:::

## "Não é possível conectar a ..." {#cant-connect}

Quando você abre um provedor e ele não responde, a TV mostra **Não é possível conectar a (provedor)** e **Verifique a conexão de internet desta TV. Se outros aplicativos funcionam, (provedor) pode estar fora do ar. Tente novamente em alguns minutos.**

- Selecione **Tentar novamente** quando a conexão voltar.
- Selecione **Abrir downloads** para reproduzir algo já salvo na TV. Este botão aparece somente quando a TV tem downloads.

Uma lição que você já baixou ainda abre pelo armazenamento da TV.

Em uma [TV pareada a um calendário](../scheduled-mode/scheduled-playback.md), a mensagem é **Não é possível conectar para carregar o que está programado agora. Esta TV continuará tentando.** Você não precisa pressionar nada; ela retoma quando a conexão voltar.

## "Não foi possível verificar uma escala mais recente" {#couldnt-check-for-a-newer-plan}

A TV não conseguiu acessar a escala, então oferece a que já está salva nela. Você pode reproduzir essa escala normalmente. Ela pode não ter as alterações feitas desde a última verificação da TV.

## Alguns arquivos não foram baixados {#some-files-didnt-download}

Quando arquivos não são baixados, a tela da escala ou do conteúdo informa quantos. Escolha **Tentar baixar novamente** para tentar de novo, ou **Reproduzir mesmo assim** para começar agora. Os arquivos que faltam são transmitidos, então precisam de conexão.

## "Falha ao carregar o vídeo" ou "Falha ao carregar a imagem" {#video-failed-to-load-or-image-failed-to-load}

Durante a reprodução, um arquivo que não abre mostra esta mensagem com **Pulando para o próximo item...** por alguns segundos, depois o FreePlay avança sozinho. Um vídeo que não começa em 15 segundos é tratado da mesma forma.

- **Uma imagem baixada que falha** é excluída do armazenamento para que o próximo download busque uma cópia nova. Baixe a lição novamente pelo provedor.
- **Um vídeo transmitido que perde a conexão** mostra **Reconectando...** e continua de onde parou. O FreePlay continua tentando por um ou dois minutos antes de seguir em frente.
- **Um vídeo transmitido que nunca começa** geralmente indica uma conexão lenta. Baixe o conteúdo em vez de transmiti-lo.
- **Em uma TV pareada a um calendário**, o FreePlay tira o arquivo com problema da rotação e o baixa novamente sozinho.

## "Falha na reprodução - Pressione voltar para retornar"

O player encontrou um erro do qual não conseguiu se recuperar. Pressione **Voltar** para sair do player e depois abra o conteúdo novamente. Se o mesmo item falhar sempre, exclua o download em **Configurações > Downloads** e baixe-o novamente.

## "Não foi possível carregar o plano"

No Modo Plano, isso significa que a TV está pareada, mas não há um plano para mostrar. A tela acrescenta **Verifique se há um plano agendado para este tipo de plano.** Crie ou agende um plano desse tipo no B1 Admin e depois pressione **Tentar novamente**.

## Um código de pareamento ou de login expirou

- Os códigos de **Parear esta tela a um calendário** duram 15 minutos. O FreePlay mostra um novo código automaticamente quando o antigo acaba, e você pode selecionar **Gerar novo código** a qualquer momento. Digite sempre o código que a TV está mostrando agora. Veja [Pareando uma tela](../scheduled-mode/pairing-a-screen.md).
- Os **códigos de login de provedores** também expiram. A tela **Conectar a** mostra **O código expira em N minutos**. Se ele acabar, você verá **O código de autenticação expirou. Tente novamente.** Selecione **Gerar novo código** ou **Tentar novamente**. Veja [Conectando a provedores](../content-providers/connecting-providers.md).
- **Falha ao gerar o código de pareamento** significa que a TV não conseguiu acessar a internet. Verifique a conexão e selecione **Tentar novamente**.

## "Sua conexão com ... expirou" {#connection-expired}

Quando a TV abre um provedor e o provedor se recusa a renovar o login, o FreePlay mostra **Sua conexão com (provedor) expirou** e **Pareie esta TV novamente para continuar mostrando o conteúdo dela.** Selecione **Parear novamente** para ir direto à tela de login desse provedor e conectá-lo outra vez. Veja [Conectando a provedores](../content-providers/connecting-providers.md).

## "Esse código não corresponde a uma TV" no FreePlay Admin

As quatro letras que você digitou não correspondem a nenhuma TV que esteja aguardando pareamento. Confira o código na tela e veja se ele não expirou. Se a TV já passou para um novo código, use esse.

## "Nenhum conteúdo disponível" em uma pasta

A pasta está vazia, ou o provedor não retornou nada. A tela diz **Esta pasta está vazia. Pressione Voltar para escolher outra.** Pressione **Voltar** para subir um nível e escolher outra pasta. Se um provedor que exige login mostrar pastas vazias em todos os lugares, desconecte-o e entre novamente em **Configurações > Provedores**.

:::info
O **GO! Curriculum** lista apenas as faixas etárias e os vídeos que a sua assinatura Go inclui. Um login sem assinatura vê uma biblioteca vazia. Os guias de Pequenos Grupos são somente texto e não aparecem na TV.
:::

## Um cartão de provedor diz "Em breve"

Esse provedor ainda não está disponível nesta versão do FreePlay. Selecioná-lo mostra apenas a mensagem **Em breve**.

## Uma TV pareada mostra "Nada está agendado agora"

A TV está pareada a um calendário, mas nada está agendado para este momento e o calendário não tem loop padrão. Adicione um evento ou defina um loop padrão no FreePlay Admin. Veja [Agendando o calendário](../scheduled-mode/scheduling-the-calendar.md). A TV percebe a mudança em cerca de 5 minutos, ou imediatamente se você reiniciar o FreePlay.

## Uma TV pareada está presa em "Baixando X de Y arquivos"

A TV ainda não terminou de baixar o conteúdo de que precisa. Verifique se ela está online e se tem espaço livre. Se o FreePlay Admin mostrar **N arquivos faltando** para a tela, veja [Downloads e armazenamento](./downloads-and-storage.md) para saber como o pouco espaço interrompe os downloads.

## Uma TV pareada voltou a mostrar um código de pareamento

Alguém desvinculou a tela no FreePlay Admin, ou o pareamento dela foi removido. Pareie-a novamente pela página **Telas**. Veja [Pareando uma tela](../scheduled-mode/pairing-a-screen.md).

## O FreePlay abriu na tela errada

- Uma TV pareada a um calendário sempre abre no player agendado, e volta a ele sempre que o FreePlay retorna ao primeiro plano. Para navegar pelo conteúdo, pressione **Selecionar** no player e escolha **Navegar pelo conteúdo**. Veja [Reprodução agendada na TV](../scheduled-mode/scheduled-playback.md)
- Uma TV não pareada abre na biblioteca do primeiro provedor conectado, ou na tela **Provedores** quando nenhum está conectado

## Descobrindo a versão do FreePlay {#finding-your-freeplay-version}

O suporte pode perguntar qual versão do FreePlay uma TV está executando. Abra **Configurações > Provedores**. A versão aparece no canto superior direito da tela **Provedores**, por exemplo **v1.5.1**. No Modo Plano, a tela de download do plano também a mostra. Para uma TV pareada a um calendário, o FreePlay Admin lista **Versão do app** na seção **Dispositivo** da tela.

## Quando o FreePlay se atualiza sozinho {#when-freeplay-updates-itself}

A maioria das melhorias do FreePlay chega sozinha. A TV verifica se há atualização todos os dias, baixa-a em segundo plano e a instala somente quando estiver ociosa: ninguém a usou há alguns minutos, nada está sendo reproduzido ou baixado, nada está programado nos próximos 30 minutos e não é o dia da escala à qual ela está pareada. O FreePlay reinicia por um instante e volta à tela habitual. Uma TV que nunca fica ociosa recebe a atualização na próxima vez que o FreePlay for iniciado.

Atualizações maiores chegam pela loja de aplicativos da sua TV, então mantenha as atualizações automáticas de aplicativos ativadas ali.

## Artigos relacionados

- **[Primeiros passos](./index.md)** - Instalação e controles remotos
- **[Downloads e armazenamento](./downloads-and-storage.md)** - Gerencie o que fica salvo na TV
- **[Conectando a provedores](../content-providers/connecting-providers.md)** - Entre novamente em um provedor
