---
title: "Gerenciar telas"
description: "Verifique quais TVs do FreePlay estão online e prontas para o domingo, renomeie telas, mova-as para outro calendário ou sincronize-as no FreePlay Admin."
---

# Gerenciar telas

<div class="article-intro">

A página **Telas** do FreePlay Admin lista todas as TVs pareadas à sua igreja, com o que cada uma está exibindo agora e se está pronta para o domingo. Cada tela programada segue um calendário, e várias telas podem compartilhar um mesmo calendário. Você adiciona e edita calendários na [página de Calendários](./scheduling-the-calendar.md).

</div>

## Vídeo de treinamento

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Entre no FreePlay Admin em [admin.freeplay.church](https://admin.freeplay.church)
- [Pareie pelo menos uma tela](./pairing-a-screen.md)

</div>

## A página Telas

No topo, três números dão uma verificação rápida da situação:

- **Online agora** - Telas que se conectaram nos últimos 15 minutos
- **Prontas para o domingo** - Quantas telas programadas têm tudo baixado até este próximo domingo
- **Precisam de atenção** - Telas que estão offline, com arquivos faltando ou reproduzindo conteúdo antigo porque um provedor não pôde ser acessado. Estas últimas mostram quantos eventos **não puderam ser atualizados**

O subtítulo abaixo do título da página resume a situação, por exemplo **4 telas · 2 calendários · Igreja Central**.

Logo abaixo, use **Pesquisar telas** para encontrar uma tela pelo nome, pelo calendário ou pelo que ela está exibindo. Os chips de filtro limitam a lista a **Todas**, **Programadas**, **Manuais**, **Precisam de atenção** ou a um único calendário. Alterne entre as visualizações **Tabela** e **Grade** com o seletor à direita; o FreePlay Admin lembra a sua escolha neste navegador.

Cada tela mostra:

- **Nome** - O nome que você deu a ela, com o modelo do dispositivo e a versão do FreePlay abaixo. Uma tela pareada sem nome aparece como **Tela sem nome**
- **Calendário** - O calendário que uma tela programada segue. Telas manuais mostram **—**
- **Modo** - **Programada** ou **Manual**
- **Reproduzindo agora** - O que está na tela neste momento. Telas manuais mostram **Manual · controlado pelo controle remoto da TV**
- **Pronta até** - A data até a qual a tela baixou o conteúdo. Se algum arquivo não foi baixado, mostra **N arquivos faltando** em vez disso. Uma tela nova mostra **Aguardando a primeira sincronização**, e telas manuais mostram **—**
- **Visto por último** - Quando a tela se conectou pela última vez, por exemplo **há 3 min**. Uma tela que não se conecta há 15 minutos mostra **Offline · há 3 h**, e uma que nunca se conectou mostra **Nunca visto**

Use **Apresentar** (somente telas programadas) para reproduzir o calendário da tela no navegador, ou **Editar** para alterar as suas configurações. Clique no nome para abrir a página própria da tela.

## O e-mail de sábado {#the-saturday-email}

O FreePlay pode enviar um e-mail no sábado quando uma tela em um calendário não estiver pronta para o domingo. Ele fica desativado até que você o ative:

1. Na página **Telas**, clique em **E-mail de sábado**.
2. Ative **Enviar o e-mail**.
3. Em **Quem recebe**, escolha as pessoas. Somente pessoas que podem gerenciar telas aparecem na lista.
4. Clique em **Salvar**.

Nada é enviado quando todas as telas estão prontas.

## Visualizar uma tela

Clique no nome de uma tela para abrir a página dela. À esquerda:

- O nome da tela, o modelo do dispositivo e a versão do FreePlay, com etiquetas para o calendário (por exemplo **Calendário do Lobby**, que abre esse calendário) e o modo
- Uma linha de status: **Online · visto por último há 2 min**, **Offline · visto por último há 3 h** ou **N arquivos faltando · visto por último ...**
- **Apresentar no navegador** (somente telas programadas) - Reproduz o calendário desta tela em tela cheia no navegador, como ela ficaria na TV. Consulte [Apresentar a partir de um navegador](./scheduled-playback.md#presenting-from-a-browser)
- **Sincronizar agora** (somente telas programadas) - Pede à TV que busque conteúdo novo de provedores de terceiros conectados (como arquivos recém-colocados no Dropbox ou no Google Drive) na próxima verificação de 5 minutos
- **Editar** - Altera o nome, o calendário ou o modo
- **Mais** > **Desparear** - Desconecta a TV. Ela volta a exibir um código de pareamento
- **Pareada** - A data em que a TV foi pareada

O restante da página tem estas seções:

- **Agora e a seguir** (telas programadas) - O que está tocando agora e até quando, seguido de até seis próximos itens dos próximos 7 dias. Se nada estiver programado, mostra o loop padrão e quando a próxima programação começa, ou **Nada (a tela está apagada)**. Clique em **Abrir calendário do Lobby** (com o nome do calendário da tela) para ir até ele
- **Modo manual** (telas manuais) - Um lembrete de que alguém escolhe o conteúdo com o controle remoto, e que **Editar** muda a tela para **Programada**
- **Downloads** (telas programadas) - **Pronta até** uma data quando tudo está baixado, ou uma tabela com os arquivos que faltam. Uma tela que ainda não se conectou diz **Esta tela ainda não informou os seus downloads**
- **Dispositivo** - **ID do dispositivo**, **Plataforma**, **Modelo**, **Versão do aplicativo**, **Endereço IP**, **Sincronização da programação** (com que frequência a TV se conecta e a revisão atual do manifesto), **Armazenamento** (usado e livre), **Visto por último** e **Modo**
- **Recente** - As atividades mais recentes que a tela informou, até dez entradas

:::tip
Se uma tela mostrar arquivos faltando, verifique se ela está online e se tem armazenamento livre. A TV baixa os arquivos que faltam por conta própria na próxima vez que se conectar.
:::

## Editar uma tela {#editing-a-screen}

1. Clique em **Editar** ao lado da tela, ou na página dela.
2. Altere o **Nome**, o **Calendário** ou o **Modo** (**Programada** ou **Manual**).
3. Clique em **Salvar**.

Escolher outro calendário move a tela para ele. Escolher **Manual** desativa o campo **Calendário**, porque uma tela manual não segue um calendário. Você também pode criar um calendário daqui com **＋ Novo calendário…** e um **Nome do novo calendário**.

## Artigos relacionados

- **[Parear uma tela](./pairing-a-screen.md)** - Adicione uma nova TV
- **[Programar o calendário](./scheduling-the-calendar.md)** - Adicione calendários, defina o que cada um reproduz e o seu loop padrão
- **[Reprodução programada na TV](./scheduled-playback.md)** - O que a data "Pronta até" significa na própria TV
