---
title: "Programar o calendário"
description: "Adicione calendários no FreePlay Admin, vincule telas a eles e programe eventos semanais ou únicos que reproduzem playlists, planos de culto ou pastas de provedores, com um loop padrão entre os eventos."
---

# Programar o calendário

<div class="article-intro">

A página **Calendários** do FreePlay Admin controla o que as suas telas exibem e quando. Cada calendário é uma programação semanal, geralmente para um lugar só, como o Lobby ou a Ala Infantil, e cada tela vinculada a ele exibe o que estiver programado. Adicione um evento para uma playlist, um plano de culto ou uma pasta de provedor e defina-o para se repetir semanalmente ou tocar uma única vez. Entre os eventos, toca o loop padrão do calendário.

</div>

## Vídeo de treinamento

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Entre no FreePlay Admin em [admin.freeplay.church](https://admin.freeplay.church)
- [Crie uma playlist](./building-playlists.md), ou tenha um tipo de plano configurado no B1 Admin

</div>

## Adicionar um calendário

1. Acesse **Calendários**.
2. Se você ainda não tem um calendário, clique em **Adicionar calendário**. Caso contrário, clique na aba **Adicionar calendário** no final das abas de calendário.
3. Digite um **Nome**, geralmente um local, como "Lobby" ou "Ala Infantil".
4. Escolha uma playlist em **Loop padrão**, ou deixe em **Nenhuma — as telas ficam apagadas**. O loop padrão toca sempre que nada estiver programado.
5. Clique em **Adicionar calendário**.

Você também pode adicionar um calendário ao parear ou editar uma tela, escolhendo **＋ Novo calendário…** no campo **Calendário**, ou escolhendo **Adicionar calendário** na paleta de comandos (**Ctrl+K** ou **⌘K**).

:::info
Os calendários costumavam se chamar **grupos de telas** e eram gerenciados em uma visualização **Grupos** na página **Telas**. Cada grupo agora é um calendário na página **Calendários**, com as mesmas telas, programação e loop padrão. Links antigos para o calendário ou para a visualização de grupos abrem a página **Calendários**.
:::

## Ler um calendário

1. Acesse **Calendários**.
2. Escolha um calendário nas abas no topo.
3. Abaixo das abas, um resumo mostra:
   - **Telas neste calendário** - Cada tela vinculada a ele. Clique em uma para abri-la. Se não houver nenhuma, clique em **Parear uma tela** para abrir o formulário de pareamento com este calendário já escolhido
   - **Entre eventos** - **Toca** seguido do nome do loop padrão, ou **As telas ficam apagadas**. Clique em **Alterar** ou **Definir um loop padrão** para escolher um
   - **Sincronizar telas** - Aparece quando há telas no calendário. Consulte [Como as telas recebem alterações](#how-screens-pick-up-changes)
   - **Configurações** - Renomear o calendário, alterar o loop padrão ou excluí-lo
4. A visualização semanal vai de segunda a domingo, em linhas de meia hora, das 6h às 22h. Se um evento começar antes ou terminar depois, a grade cresce para mostrá-lo. Uma linha vermelha marca a hora atual, e a coluna de hoje fica destacada.
5. Use as setas para ir para a semana anterior ou seguinte, ou clique em **Hoje** para voltar à semana atual.

O subtítulo da página mostra o fuso horário usado pelo calendário. Os eventos seguem o fuso horário da sua igreja, que você define no B1 Admin em [Informações da igreja](../../b1-admin/settings/church-settings.md#time-zone). Se a sua igreja não tiver um fuso horário definido, o FreePlay usa o fuso horário do seu campus. O calendário e as suas TVs usam o mesmo fuso horário, então um bloco marcado para as 9:00 no calendário é reproduzido às 9:00 na tela, mesmo que o seu computador esteja configurado para outro fuso horário.

Os eventos são coloridos por tipo. Uma legenda explica as cores:

- **Loop padrão** - Fundo hachurado, exibido atrás de tudo quando o calendário tem um loop padrão
- **Playlist**
- **Plano de culto**
- **Pasta de provedor**

Cada bloco mostra seu nome, e os blocos mais altos também mostram os horários, se ele se repete (**semanal** ou **única**) e o que acontece quando termina mais cedo. Pastas de provedores mostram o nome da pasta.

## Adicionar um evento

Há três maneiras de iniciar um novo evento:

- Clique em um espaço vazio do calendário. O formulário abre com aquele dia e aquela meia hora como **Início**, e um **Término** uma hora depois.
- Clique em **Adicionar evento** no cabeçalho. O formulário abre para hoje, das 9:00 às 10:00.
- Escolha **Adicionar evento de calendário** na paleta de comandos (**Ctrl+K** ou **⌘K**).

O título do formulário indica o calendário, por exemplo **Adicionar evento · Lobby**. Ele começa com a primeira playlist selecionada, o dia da semana clicado ativado e **Repetir até o horário de término**.

Em seguida, preencha o formulário:

1. **Reproduzir** - Escolha o que será exibido:
   - **Playlists** - Qualquer playlist que você tenha criado
   - **Planos de culto** - Um tipo de plano do B1 Admin, marcado como **(plano atual)**. A tela exibe o plano da semana para aquele tipo, incluindo as lições do GO! Curriculum (inclusive as personalizadas), que usam o login do Go vinculado ao ministério do tipo de plano
   - **Pasta de provedor…** - Abre **Escolher uma pasta de provedor**. Navegue até uma pasta e clique em **Usar esta pasta**. Para escolher outra pasta depois, clique em **Alterar**
2. **Repete toda semana em** - Selecione os dias da semana em que este evento será exibido. Para uma data única, ative **Somente uma vez** (o título muda para **Acontece uma vez**) e escolha a **Data**.
3. **Início** e **Término** - Os horários em que o evento começa e para, em intervalos de 5 minutos. Se o horário de término for anterior ao de início, o evento segue após a meia-noite até o dia seguinte, e o formulário mostra **Avança após a meia-noite até o dia seguinte.**
4. **Como reproduz** - Como os slides avançam e o que fazer quando o conteúdo termina:
   - **Repetir até o horário de término** - Recomeça do início. Bom para loops de sinalização, avisos e contagens regressivas
   - **Ritmo do professor** - Os slides aguardam o controle remoto do professor. A lição permanece na tela após o horário de término até o último slide terminar
   - **Tocar uma vez e depois voltar ao loop padrão**
5. Para eventos repetidos, defina **Começa em** como a primeira data. Em **Termina**, escolha **Nunca** ou escolha **Em uma data** e informe uma **Data de término**.
6. Clique em **Salvar**.

:::info
**Ritmo do professor** substituiu a antiga opção "manter o último slide". Eventos salvos com essa opção agora são reproduzidos como ritmo do professor.
:::

Se algo estiver faltando, o formulário informa o que corrigir, por exemplo **Escolha pelo menos um dia, ou ative Somente uma vez.** ou **O horário de término não pode ser igual ao de início.**

## Editar ou excluir um evento

1. Clique no bloco do evento no calendário. O formulário **Editar evento** será aberto.
2. Altere qualquer campo e clique em **Salvar**, ou clique em **Excluir** para remover o evento.
3. Para um evento que se repete, o FreePlay Admin pergunta se ele deve ser excluído, ou se deve mudar o que é reproduzido, seus horários ou como é reproduzido, para **Somente esta semana** ou **Todas as semanas**. Alterações nos seus dias ou datas sempre se aplicam ao evento inteiro.

## Eventos sobrepostos

Se dois eventos se sobrepuserem, o formulário mostra um aviso: **Sobrepõe-se a outro evento. Vence o que começa mais tarde.** Enquanto o evento posterior estiver em andamento, as telas o exibem. Quando ele terminar, elas voltam ao evento anterior, se ainda estiver em andamento.

## Renomear ou excluir um calendário

1. Selecione a aba do calendário e clique em **Configurações**. Abre-se a caixa de diálogo **Configurações do calendário**.
2. Altere o **Nome** ou o **Loop padrão** e clique em **Salvar**.
3. Para remover o calendário, clique em **Excluir** e confirme.

:::warning
Excluir um calendário também exclui os seus eventos. As telas vinculadas a ele ficam apagadas até que você as mova para outro calendário. A confirmação informa quantas telas o seguem.
:::

Para mover uma tela para outro calendário, edite a tela. Consulte [Editar uma tela](./managing-screens.md#editing-a-screen).

## Como as telas recebem alterações {#how-screens-pick-up-changes}

As telas pareadas baixam tudo o que está programado para os próximos 7 dias. Elas verificam no FreePlay Admin se há alterações de calendário, playlist e plano a cada 5 minutos aproximadamente. O conteúdo de provedores de terceiros conectados é atualizado sempre que o FreePlay inicia ou acorda, a cada 15 minutos enquanto reproduz uma pasta de provedor programada (como uma pasta de sinalização do Dropbox ou do Google Drive), e a cada 4 horas quando está ociosa ou reproduzindo playlists ou planos.

Para buscar mais cedo o conteúdo novo de um provedor, clique em **Sincronizar telas** no calendário. Cada tela dele verifica se há conteúdo novo em até 5 minutos. Para sincronizar uma única tela, clique em **Sincronizar agora** na página dela. Você não precisa mexer na TV depois de editar o calendário. Para ver quando uma tela tem tudo de que precisa, verifique **Pronta até** na [página de Telas](./managing-screens.md).

## Artigos relacionados

- **[Criar playlists](./building-playlists.md)** - Crie as playlists que você programa
- **[Parear uma tela](./pairing-a-screen.md)** - Pareie uma TV a um calendário
- **[Reprodução programada na TV](./scheduled-playback.md)** - Como as lições em ritmo do professor e o controle remoto funcionam na TV
- **[Gerenciar telas](./managing-screens.md)** - Mova uma tela para outro calendário e verifique seus downloads
- **[Manter apenas parte de cada lição](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Corte cada lição programada em um tipo de plano para as partes que a sua sala reproduz
