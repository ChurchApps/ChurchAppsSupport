---
title: "Reprodução Programada na TV"
description: "Uma TV FreePlay pareada baixa a semana seguinte e reproduz conforme o relógio, mesmo sem internet. Aborda o painel de informações, os botões do controle remoto e como fixar uma playlist."
---

# Reprodução Programada na TV

<div class="article-intro">

Depois que uma TV é pareada a um calendário, o FreePlay a executa para você. Ele baixa a semana seguinte, troca o conteúdo nos horários programados e continua reproduzindo a partir do próprio armazenamento se a internet cair. Um professor ou voluntário ainda pode pausar, pular e navegar com o controle remoto da TV.

</div>

## Vídeo de Treinamento

<YouTube id="HZNTH9RD40I" title="Scheduled Playback on the TV" />

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Pareie a TV a um calendário](./pairing-a-screen.md)
- [Coloque algo no calendário](./scheduling-the-calendar.md), ou defina uma repetição padrão para o calendário da tela

</div>

## O Que a TV Faz Sozinha

- **Abre direto na programação** - Quando uma TV pareada inicia o FreePlay, ela vai diretamente para o player programado
- **Baixa com antecedência** - O FreePlay baixa todos os arquivos programados para os próximos 7 dias, além da repetição padrão, e reproduz a partir desses downloads. A repetição padrão e os três dias seguintes vêm primeiro
- **Reproduz conforme o relógio** - No horário de início de cada item programado, a tela troca para esse conteúdo. Quando nada está programado, reproduz a repetição padrão do calendário
- **Verifica alterações** - O FreePlay consulta o FreePlay Admin em busca de alterações no calendário, nas playlists e nos planos a cada 5 minutos aproximadamente. O conteúdo dentro de provedores de terceiros conectados é atualizado ao iniciar o app, ao acordar, a cada 15 minutos enquanto reproduz ativamente uma pasta programada de um provedor (como uma pasta de sinalização no Dropbox), a cada 4 horas quando ocioso ou reproduzindo playlists/planos, ou sob demanda pelo **Sincronizar agora** no FreePlay Admin. Ele baixa o que for novo e apaga os arquivos que não estão mais no calendário
- **Continua funcionando quando um provedor está fora do ar** - Se um provedor de conteúdo não puder ser acessado, a TV continua reproduzindo os arquivos que já tem para aquele evento. Quando um arquivo é substituído no Lessons.church ou no ChurchApps, a cópia antiga é reproduzida até que a nova tenha sido baixada
- **Pula o que ainda não chegou** - Um item cujo arquivo ainda não terminou de baixar é pulado até que ele chegue
- **Corrige arquivos ruins** - Se um arquivo baixado não reproduzir, o FreePlay o retira da rotação e o baixa novamente
- **Informa de volta** - Após cada verificação, a TV informa ao FreePlay Admin o que está reproduzindo, quanto já foi baixado e quanto armazenamento está livre, o que é exibido na página **Telas**

Uma TV para de baixar conteúdo quando há menos de cerca de 300 MB de armazenamento livre. Veja [Downloads e Armazenamento](../getting-started/downloads-and-storage.md).

Antes que os primeiros arquivos cheguem, a tela mostra **Carregando programação...** ou **Baixando X de Y arquivos**. Se nada estiver programado e o calendário não tiver uma repetição padrão, ela mostra **Nada está programado agora. Adicione um evento ou uma repetição padrão a este calendário em freeplay.church.**

## O Painel de Informações

Pressione **Voltar** no controle remoto para abrir o painel de informações. Ele se fecha sozinho após cerca de 8 segundos, ou pressione **Voltar** novamente para fechá-lo mais cedo. O painel mostra:

- **Canto superior direito** - **Pronto até** seguido de uma data, quando tudo até essa data já foi baixado, ou **Baixando** enquanto arquivos ainda estão chegando. Abaixo, **N de M arquivos baixados** e uma barra de progresso
- **Canto inferior esquerdo** - O nome do que está sendo reproduzido (ou **Repetição padrão**), **item X de Y** e **próximo:** o título e o horário do que vem a seguir
- **Última verificação** - Uma linha como **Programação verificada há 3 min**, que informa quando o FreePlay verificou pela última vez se a programação mudou

O painel também tem três botões:

- **Manter Esta Reprodução** - Mantém o conteúdo atual em loop e ignora o calendário. Selecione **Retomar Programação** para voltar à programação. Uma TV mantida em um único item também deixa de verificar o relógio, por isso retome a programação quando terminar
- **Navegar pelo Conteúdo** - Sai do player programado e abre a biblioteca do seu primeiro provedor conectado, ou a tela **Provedores** se nenhum estiver conectado
- **Configurações** - Abre as configurações do FreePlay, onde você pode [desparear ou parear a um calendário diferente](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

A reprodução continua por trás do painel.

:::tip
Para voltar à programação depois de navegar, pressione **Voltar** no controle remoto a partir da tela **Provedores**, ou abra **Configurações**, selecione **Parear a um calendário** e escolha **Voltar à programação**. Uma TV pareada também volta ao player programado sempre que o FreePlay retorna ao primeiro plano, e sempre abre no player programado.
:::

## Controles Remotos

| Botão do controle | Ação |
|---|---|
| **Selecionar** (centro/OK) | Pausa ou retoma, igual a **Reproduzir/Pausar** |
| **Play/Pause** (ou **Pausar** / **Reproduzir**) | Pausa ou retoma (funciona tanto com botões combinados quanto separados de Play/Pause em controles do Google TV e HDMI-CEC). Um ícone de play aparece enquanto está pausado |
| **Seta para a direita** | Próximo slide ou vídeo |
| **Seta para a esquerda** | Slide ou vídeo anterior |
| **Seta para cima** | Abre a visão geral dos slides para pular para qualquer um deles |
| **Avançar** | Avança 10 segundos em um vídeo |
| **Retroceder** | Volta 10 segundos em um vídeo |
| **Voltar** | Fecha a visão geral dos slides ou o painel de informações, ou abre o painel de informações |

Próximo e anterior permanecem dentro do conteúdo que está sendo reproduzido agora. Eles só voltam do último item para o primeiro quando a programação está configurada para repetir. Avançar e Retroceder funcionam somente durante um vídeo. Não fazem nada em um slide.

### Pulando para um Slide

Pressione **Para cima** para abrir a visão geral dos slides. Ela mostra todos os itens da playlist ou da aula atual, com o que está na tela marcado como **REPRODUZINDO AGORA**. Vá até o que deseja e pressione **Selecionar** para ir diretamente a ele, ou pressione **Voltar** para fechar. Itens cujos arquivos ainda não foram baixados não podem ser acessados. O item na tela recomeça do início quando a visão geral é fechada.

Se **Mostrar títulos dos slides** estiver ativado em **Configurações**, um pequeno aviso com o título aparece no canto superior esquerdo sempre que um novo slide ou vídeo é carregado. Na primeira vez que você abre o player programado, uma dica de controle remoto **Reprodução Programada** também aparece brevemente na parte inferior da tela.

## Aulas com Ritmo do Professor

Quando uma programação está configurada como **Ritmo do professor**, os slides de imagem não avançam sozinhos. O professor avança com a **Seta para a direita**. Um vídeo é reproduzido até o fim e depois passa para o próximo item.

Uma aula com ritmo do professor permanece na tela além do horário de término programado até que o último vídeo termine -- ou, se o último item for um slide de imagem, até que o professor pressione **Seta para a direita** para concluí-lo. Só então a tela passa para o que está programado em seguida. Isso evita que uma aula que se estende seja interrompida no meio.

## Apresentando pelo Navegador {#presenting-from-a-browser}

Você também pode reproduzir o calendário de uma tela em um navegador da web. No FreePlay Admin, abra a tela na página **Telas** e clique em **Apresentar no navegador**, ou clique em **Apresentar** na linha da tela. O navegador segue o calendário dessa tela da mesma forma que a TV: troca o conteúdo nos horários programados, repete ou reproduz uma vez conforme a programação, e recorre à repetição padrão do calendário. Aulas com ritmo do professor aguardam a tecla **→** (ou o botão Próximo), e a barra exibe **Pausado no último slide** quando o último é alcançado.

Mova o mouse para mostrar a barra de controles. Ela exibe **Seguindo o calendário de Lobby left · próximo:** com o nome e o horário da próxima programação, e identifica o item na tela como **2 de 8 — título**. Inclui botões clicáveis para Anterior, Play/Pause, Próximo, Tela cheia e Sair, e se oculta novamente após alguns segundos. Você também pode usar **Espaço** para pausar, **←** / **→** para pular, **F** para tela cheia e **Esc** para sair. Ao transmitir pela internet, o navegador não baixa com antecedência como a TV, por isso precisa de uma conexão o tempo todo. Se não conseguir carregar um evento, mostra **Não é possível conectar para carregar este evento. Tentando novamente…** e tenta de novo a cada 30 segundos. O computador permanece ativo durante a apresentação. O conteúdo do FreeShow só é reproduzido em uma TV.

## Artigos Relacionados

- **[Programando o Calendário](./scheduling-the-calendar.md)** - Defina o que é reproduzido e o que acontece quando termina antes
- **[Gerenciando Telas](./managing-screens.md)** - Confira os downloads de cada tela no FreePlay Admin
- **[Downloads e Armazenamento](../getting-started/downloads-and-storage.md)** - Como o FreePlay libera espaço quando a TV enche
- **[Reproduzindo Conteúdo](../content-providers/playing-content.md)** - Controles do player quando você mesmo reproduz conteúdo
