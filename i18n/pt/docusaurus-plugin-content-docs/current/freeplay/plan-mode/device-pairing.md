---
title: "Parear Seu Dispositivo"
description: "Pareie uma TV FreePlay a um tipo de plano no B1 Admin usando um código de quatro letras exibido na tela e depois baixe a mídia do plano para a reprodução no Modo Plano."
---

# Parear Seu Dispositivo

<div class="article-intro">

Para usar o Modo Plano, você pareia sua TV a um tipo de plano no B1 Admin. O FreePlay exibe um código curto de pareamento na TV. Você digita esse código no B1 Admin e escolhe o tipo de plano a seguir, e a TV recebe automaticamente o conteúdo desse plano toda semana.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Instale e abra o FreePlay. Veja [Primeiros Passos](../getting-started/index.md)
- Tenha acesso ao **B1 Admin** em um computador ou celular para concluir o pareamento

</div>

## Gerando o Código de Pareamento

1. Na TV, abra **Configurações** na parte inferior da barra lateral.
2. Selecione **Parear a um calendário**.
3. O FreePlay mostra um código de pareamento de quatro letras em tamanho grande, ao lado de um QR code.
4. Abaixo do código, um indicador pulsante **Aguardando confirmação** mostra que o FreePlay está esperando você concluir o pareamento.

O mesmo código funciona para o [Modo Programado](../scheduled-mode/index.md) no FreePlay Admin e para o Modo Plano no B1 Admin. O QR code e o endereço **freeplay.church/pair** exibidos na tela levam ao FreePlay Admin. Para o Modo Plano, ignore-os e digite o código no B1 Admin, como descrito abaixo.

## Digitando o Código no B1 Admin

1. No B1 Admin, acesse **Perfil** > **Dispositivos** e clique em **Adicionar Tela**.
2. Digite as quatro letras exibidas na TV no campo **Código de pareamento**.
3. Em **Mostrar Planos De**, escolha o tipo de plano que esta tela deve seguir, por exemplo "Culto de Domingo".
4. Salve.

O FreePlay verifica a cada poucos segundos se o pareamento foi concluído. Assim que o B1 Admin confirma, a TV mostra **Conectado!** e passa para a tela de download do plano.

## Baixando o Conteúdo do Plano

Depois do pareamento, o FreePlay carrega o plano atual desse tipo de plano. Ele mostra:

- O nome do plano e a data do culto
- O nome da lição, se o plano incluir conteúdo de lição
- Um indicador de progresso mostrando **Baixando item X de Y**

Quando todos os arquivos de mídia estiverem baixados, o botão **Iniciar Plano** aparece. Pressione **Selecionar** no controle remoto para iniciar a reprodução.

:::tip
O plano é atualizado automaticamente a cada hora enquanto esta tela estiver aberta, e novamente sempre que o FreePlay iniciar. Se alguém atualizar o plano durante o dia, o FreePlay captura as alterações por conta própria. Veja [Reproduzindo o Plano de Hoje](./playing-todays-plan.md) para o restante desta tela.
:::

Se a TV não conseguir acessar a internet, o FreePlay mostra **Você está offline** e **O acesso à internet está indisponível no momento**. Quando o plano foi baixado anteriormente, um botão **Reproduzir Conteúdo Baixado** permite reproduzi-lo mesmo assim.

## Se o Pareamento Falhar

Se o FreePlay não conseguir gerar um código de pareamento (por exemplo, por causa de um problema de rede), você verá uma mensagem de erro com um botão **Tentar novamente**. Certifique-se de que a TV está conectada à internet e tente de novo.

:::warning
Os códigos de pareamento expiram após 15 minutos. O FreePlay mostra um novo código automaticamente quando o antigo acaba, e você pode selecionar **Gerar novo código** a qualquer momento. Se o código que você digitou não funcionar, use o que a TV está exibindo agora.
:::

## Artigos Relacionados

- **[Visão Geral do Modo Plano](./index.md)** - Como o Modo Plano difere do Modo Programado
- **[Reproduzindo o Plano de Hoje](./playing-todays-plan.md)** - Inicie o plano, mantenha-o atualizado e desligue o Modo Plano
- **[Parear uma Tela](../scheduled-mode/pairing-a-screen.md)** - Para parear a mesma TV a um calendário no FreePlay Admin
- **[Reproduzindo Conteúdo](../content-providers/playing-content.md)** - Controles do player para a reprodução de planos
