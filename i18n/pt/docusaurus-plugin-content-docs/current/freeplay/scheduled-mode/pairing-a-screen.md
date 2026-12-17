---
title: "Conectando uma tela"
description: "Conecte uma TV FreePlay a um calendário no FreePlay Admin usando o código de quatro letras exibido na TV, para que ela reproduza conteúdo agendado por conta própria."
---

# Conectando uma tela

<div class="article-intro">

Para colocar uma TV em um calendário, conecte-a ao **FreePlay Admin**. A TV mostra um código de quatro letras. Você digita esse código em [admin.freeplay.church](https://admin.freeplay.church) e escolhe o calendário que ela deve seguir. Você só precisa fazer isso uma vez por TV.

</div>

## Vídeo de treinamento

<YouTube id="tCi6kxTF4DY" title="Conectando e gerenciando telas no FreePlay" next="Agendando o calendário no FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale e abra o FreePlay na TV. Veja [Primeiros passos](../getting-started/index.md)
- Tenha um login do ChurchApps da sua igreja para entrar no FreePlay Admin
- Opcionalmente, [crie uma lista de reprodução](./building-playlists.md) e [agende-a](./scheduling-the-calendar.md) antes, para que a TV já tenha algo para tocar

</div>

## Mostrando o código na TV

1. Na TV, abra **Configurações** na parte inferior da barra lateral.
2. Selecione **Conectar a um calendário**. A linha mostra **Não conectada** quando a TV ainda não está conectada.
3. A tela **Conectar esta tela a um calendário** mostra um código QR e um código de conexão de quatro letras, com a mensagem **Escaneie com o seu celular, ou acesse freeplay.church/pair e digite este código**.
4. Abaixo do código, **Aguardando confirmação** pisca enquanto o FreePlay espera você concluir a conexão.

O código vale por 15 minutos, e uma contagem regressiva abaixo dele mostra quanto tempo resta. Quando o tempo acaba, o FreePlay mostra um novo código automaticamente. Você também pode selecionar **Gerar novo código** para obter outro, ou **Cancelar** para voltar às Configurações.

## Conectando no FreePlay Admin

1. Escaneie o código QR com o seu celular, ou acesse **freeplay.church/pair** em qualquer computador ou celular. Entre se for solicitado. O FreePlay Admin abre o formulário **Conectar tela** com o código já preenchido.
   - Você também pode abrir o formulário por conta própria. Acesse **Telas** no FreePlay Admin e clique em **Conectar tela**.
2. Confira o **Código de conexão**. São as quatro letras que aparecem na TV.
3. Digite um **Rótulo** para diferenciar esta TV das outras, por exemplo "Lobby esquerdo". Este campo é opcional.
4. Em **Calendário**, escolha o calendário que esta TV deve seguir. Várias telas podem compartilhar o mesmo calendário. Para começar um novo, escolha **＋ Novo calendário…** e digite um **Nome do novo calendário**. Se você abriu o formulário a partir de **Conectar uma tela** em um calendário, esse calendário já estará escolhido.
5. Em **Modo**, deixe **Agendado** selecionado. A TV vai reproduzir o calendário sozinha.
6. Clique em **Conectar**.

A TV mostra **Conectado!** e depois **Carregando sua programação...**. Ela baixa o que está agendado e começa a reproduzir. Veja [Reprodução agendada na TV](./scheduled-playback.md).

:::info
Se o FreePlay Admin disser **Esse código não corresponde a nenhuma TV**, confira o código na tela. Se ele tiver expirado, use o novo código que a TV está mostrando agora.
:::

### Agendado ou manual

A configuração **Modo** tem duas opções:

- **Agendado** - Reproduz o calendário sozinha. Ninguém precisa apertar Iniciar.
- **Manual** - Alguém navega e reproduz conteúdo com o controle remoto da TV, em vez de seguir um calendário. Uma tela em modo manual continua aparecendo na sua lista de **Telas** (com o campo **Calendário** desativado), e na TV ela abre a biblioteca do provedor conectado (ou a tela **Provedores**) em vez do reprodutor agendado. Mudar uma tela agendada para **Manual** em **Editar** a tira do calendário sem desconectá-la da sua igreja.

Você pode mudar o modo de uma tela depois, em **Editar** na [página Telas](./managing-screens.md).

## Conectando a um plano de culto

O código da tela **Conectar esta tela a um calendário** também funciona no B1 Admin. Se você o digitar lá e escolher um tipo de plano em **Mostrar planos de**, a TV segue esse tipo de plano no [Modo Plano](../plan-mode/index.md) em vez de um calendário. Veja [Conectando seu dispositivo](../plan-mode/device-pairing.md).

## Alterando ou desconectando pela TV {#changing-or-unpairing-from-the-tv}

Depois que a TV estiver conectada, a linha **Conectar a um calendário** em **Configurações** mostra o nome do calendário que ela segue. Selecione a linha para abrir a janela **Esta tela segue** (por exemplo **Esta tela segue Lobby**), que tem três opções:

- **Voltar à programação** - Fecha a janela e volta ao reprodutor agendado. Nada na conexão muda.
- **Desconectar** - Deixa de seguir um calendário. O FreePlay abre a tela **Provedores**.
- **Conectar a outro calendário** - Desconecta e depois mostra um novo código de conexão para você conectar a TV de novo.

:::warning
Desconectar remove os arquivos que o FreePlay baixou para aquele calendário.
:::

## Desconectando pelo FreePlay Admin

1. Acesse **Telas** e clique no rótulo da tela.
2. Clique em **Mais** e depois em **Desconectar**.
3. Clique em **Desconectar** novamente para confirmar.

A TV volta a mostrar um código de conexão. Conecte-a de novo sempre que quiser.

## Artigos relacionados

- **[Gerenciando telas](./managing-screens.md)** - Renomear uma tela, mudá-la de calendário ou verificar seus downloads
- **[Agendando o calendário](./scheduling-the-calendar.md)** - Decidir o que as telas do calendário reproduzem
- **[Escolhendo um modo de conexão](../getting-started/pairing-modes.md)** - Comparar o Modo Agendado com o Modo Plano e navegar pelos provedores por conta própria
