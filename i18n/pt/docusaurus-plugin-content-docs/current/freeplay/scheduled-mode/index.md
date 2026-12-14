---
title: "Modo agendado"
description: "Configure TVs com FreePlay para reproduzir playlists em um calendário no FreePlay Admin, para que as telas iniciem e parem sozinhas e continuem funcionando mesmo com quedas de Wi-Fi."
---

# Modo agendado

<div class="article-intro">

O Modo agendado permite que uma TV com FreePlay funcione sozinha. Você monta as playlists e as coloca em um calendário no **FreePlay Admin**, em [admin.freeplay.church](https://admin.freeplay.church). Cada TV pareada a esse calendário baixa a semana seguinte e reproduz o que estiver programado, no horário certo, sem que ninguém precise pressionar Iniciar. Como os arquivos já estão baixados, a reprodução continua mesmo se o Wi-Fi cair.

</div>

:::tip
O FreePlay Admin usa o seu login da ChurchApps, o mesmo que você usa no B1 Admin. Não há uma conta separada para criar. Veja [Conhecendo o FreePlay Admin](./getting-around-freeplay-admin.md) para entrar e se orientar no sistema.
:::

## Como tudo se encaixa

O FreePlay Admin tem quatro páginas principais, listadas no topo do site:

- **[Telas](./managing-screens.md)** - As TVs que você pareou e o status delas
- **[Calendários](./scheduling-the-calendar.md)** - O que é reproduzido, e quando. Cada calendário é uma programação semanal, geralmente para um lugar como o Lobby, e toda tela pareada a ele reproduz o que estiver nele
- **[Playlists](./building-playlists.md)** - Loops de imagens e vídeos que você escolhe dos seus provedores de conteúdo
- **[Provedores](./building-playlists.md#connecting-providers)** - As fontes de conteúdo de onde suas playlists puxam. Você conecta cada uma uma única vez para a igreja inteira

Quando nada está agendado, as telas de um calendário reproduzem o seu **loop padrão**. Se o calendário não tiver um loop padrão, as telas ficam apagadas.

## Como ele difere do Modo Plano

- O **[Modo Plano](../plan-mode/index.md)** segue um tipo de plano de culto do B1 Admin. Alguém pressiona **Iniciar plano** na TV, e a lição é reproduzida quando isso acontece
- O **Modo agendado** segue um calendário. O conteúdo começa e para nos horários que você define, então funciona bem para sinalização do lobby, loops de avisos e salas de aula em que a lição deve estar no ar antes de alguém entrar

Uma entrada do calendário ainda pode reproduzir um plano de culto. Escolha o tipo de plano em **Planos de culto** ao adicionar um evento, e a tela reproduz o plano da semana vindo do B1 Admin. Isso inclui as lições do GO! Curriculum, mesmo as que você tiver personalizado no plano. A tela usa o login do GO! Curriculum vinculado ao ministério do tipo de plano no B1 Admin, ou a conexão do GO! Curriculum da igreja se o ministério não tiver nenhuma.

## Primeiros passos {#getting-started}

Até que você conclua cada um destes passos, a página **Telas** mostra uma lista de verificação **Primeiros passos** com um link para cada etapa:

1. **Conectar um provedor** - Vincule Dropbox, OneDrive, Lessons.church ou outra fonte na página **Provedores**
2. **Criar uma playlist** - Escolha imagens e vídeos de um provedor
3. **Colocar no calendário** - Adicione um calendário e depois escolha o que toca e quando, ou defina o loop padrão
4. **Parear uma tela** - Digite o código de quatro letras exibido na TV e escolha o calendário dela

Clique em **Ocultar** para dispensar a lista de verificação.

:::tip
Pressione **Ctrl+K** (**⌘K** em um Mac), pressione **/**, ou clique na caixa de pesquisa no cabeçalho para abrir a paleta de comandos. A partir dela, você pode ir a qualquer página ou iniciar uma ação como **Parear tela**, **Adicionar playlist**, **Adicionar evento ao calendário** ou **Adicionar calendário**. Veja [Conhecendo o FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## Nesta seção

- **[Conhecendo o FreePlay Admin](./getting-around-freeplay-admin.md)** - Entre, encontre as quatro páginas e use a paleta de comandos
- **[Pareando uma tela](./pairing-a-screen.md)** - Mostre o código na TV e pareie-o no FreePlay Admin
- **[Gerenciando telas](./managing-screens.md)** - Confira status e downloads, e mova telas entre calendários
- **[Conectando provedores e montando playlists](./building-playlists.md)** - Vincule fontes de conteúdo e monte loops de imagens e vídeos
- **[Agendando o calendário](./scheduling-the-calendar.md)** - Adicione calendários, decida o que toca e quando, e o que acontece quando termina mais cedo
- **[Reprodução agendada na TV](./scheduled-playback.md)** - O que a TV faz sozinha e como usar o controle remoto durante a reprodução
