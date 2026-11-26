---
title: "Conectando-se aos provedores"
description: "Conecte o FreePlay a um provedor de conteúdo na TV com um QR code, um código de uso único ou sem nenhum login, e depois ajuste suas Configurações do provedor ou desconecte."
---

# Conectando-se aos provedores

<div class="article-intro">

Antes de navegar pelo conteúdo de um provedor, você precisa se conectar a ele na TV. Provedores públicos se conectam com um único toque. Provedores que guardam os seus próprios arquivos ou um currículo pago pedem que você entre pelo celular ou computador, para que nunca precise digitar uma senha com o controle remoto.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale e abra o FreePlay -- veja [Primeiros passos](../getting-started/index.md)
- Tenha o controle remoto da TV pronto para navegar
- Para provedores que pedem um login, tenha o celular à mão e saiba o login da conta

</div>

:::tip Configurando o B1 Admin + FreePlay juntos?
Nosso **<a href="/guides/freeplay-b1admin" target="_blank">guia passo a passo</a>** mostra como vincular o B1 Admin, agendar uma lição e conectar o FreePlay -- tudo em um só lugar. Abra-o em uma nova aba para acompanhar.
:::

## Navegando pelos provedores disponíveis

1. Abra **Configurações** na parte inferior da barra lateral e selecione **Provedores** para abrir a tela **Provedores de conteúdo**
2. Você verá uma grade de cartões de provedores, cada um mostrando o logo e o nome do provedor
3. Provedores conectados exibem um selo verde **Conectado** abaixo do nome
4. Provedores que ainda não estão disponíveis mostram o rótulo **Em breve**

Cada provedor se conecta de um jeito:

| Provedor | Como se conecta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Sem login. Conecta assim que você seleciona o cartão |
| **SignPresenter**, **B1.Church** | Leia um QR code ou acesse um endereço web e depois digite um código curto mostrado na TV |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | Leia um QR code e entre na sua conta no celular. Não há código para digitar |

## Conectando sem autenticação

Lessons.church, Bible Project e Jesus Film Project não precisam de login. Selecione o cartão e o FreePlay se conecta imediatamente, adiciona o provedor à lista **Navegar** na barra lateral e abre o navegador de conteúdo dele.

## Autenticação por fluxo de dispositivo (QR code) {#device-flow-authentication-qr-code}

SignPresenter e B1.Church usam um fluxo de dispositivo, semelhante à forma como você entra em aplicativos de streaming em uma TV:

1. Selecione o cartão do provedor na tela **Provedores de conteúdo**
2. O FreePlay mostra uma tela **Conectar a** com o nome do provedor, um QR code e um endereço web, com a instrução **Leia o QR code com o seu celular, ou acesse** o endereço **e digite o código abaixo**
3. Leia o QR code com o seu celular ou acesse o endereço em qualquer dispositivo
4. Digite o código mostrado em **Digite este código:** na TV
5. Conclua o login no seu celular ou computador
6. O FreePlay detecta a aprovação e exibe **Conectado!**, depois **Carregando seu conteúdo...**
7. O navegador de conteúdo abre automaticamente

:::info
Um indicador pulsante **Aguardando confirmação** e a linha **Confirme no seu celular** mostram que o FreePlay está verificando a sua aprovação. **O código expira em N minutos** mostra quanto tempo você tem. Se acabar o tempo, aparece **Código de autenticação expirado. Tente novamente.** Selecione **Gerar novo código** para um código novo, ou **Cancelar** para voltar.
:::

Ao conectar o **B1.Church**, a aprovação no B1 Admin também pode atribuir um tipo de plano a esta TV. Nesse caso, o FreePlay abre a tela de download do plano em vez do navegador, e **Plano de hoje** aparece na barra lateral. Veja [Reproduzindo o Plano de Hoje](../plan-mode/playing-todays-plan.md).

## Login pelo celular (somente QR code) {#phone-sign-in-qr-code-only}

**Dropbox**, **OneDrive** e **GO! Curriculum** usam um login por QR code, sem nenhum código para digitar:

1. Selecione o cartão do provedor na tela **Provedores de conteúdo**
2. O FreePlay mostra uma tela **Conectar a** com o nome do provedor e um QR code: **Leia o QR code com o seu celular para autorizar o acesso. Sua TV se conectará automaticamente depois que você aprovar.**
3. Leia o QR code com o seu celular e entre na sua conta desse provedor (sua conta Dropbox, sua conta Microsoft para o OneDrive, ou sua conta gocurriculum.com para o GO! Curriculum)
4. Aprove o acesso. A TV mostra **Conectando...** e depois **Conectado!**, e abre o navegador de conteúdo

**O código expira em N minutos** mostra quanto tempo você tem para concluir o login. Se o login for recusado ou o tempo acabar, a tela explica o que aconteceu (por exemplo **Sessão de autorização expirada. Tente novamente.**) e oferece **Tentar novamente**. Selecione **Cancelar** para voltar à tela **Provedores de conteúdo**.

:::tip
O GO! Curriculum mostra somente as faixas etárias e os vídeos que a sua assinatura Go inclui. Entre com a conta que tem a assinatura da sua igreja.
:::

## Configurações do provedor {#provider-settings}

Selecionar um cartão de provedor que exibe o selo **Conectado** abre a tela **Configurações do provedor**, com o logo e o nome do provedor no topo. Cada linha é uma chave que você alterna com **Selecionar**:

- **Navegar pela biblioteca** -- *Mostrar a biblioteca de conteúdo deste provedor no menu.* Desligue para ocultar o provedor da lista **Navegar** na barra lateral sem desconectá-lo. Isso é útil para um provedor que você usa só para avisos. Ligue de novo para voltar a navegar
- **Baixar automaticamente a lição de hoje** -- *Usar este provedor como fonte da lição de hoje e pré-baixar os arquivos.* Exibido somente para o **B1.Church**. Veja [Reproduzindo o Plano de Hoje](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Usar para avisos** -- *Escolher uma pasta deste provedor para exibir em loop a partir do menu Avisos.* Depois que uma pasta é escolhida, a linha mostra **Em loop "nome da pasta" — N slides baixados**. Veja [Avisos](./announcements.md)
- **Verificar atualizações de avisos** -- Exibido assim que uma pasta de avisos é escolhida. *Baixa os novos slides e remove os excluídos. Também roda toda vez que o aplicativo inicia.* Enquanto roda, a linha mostra **Verificando…**, depois **Atualizado — N slides** ou **Não foi possível atualizar**
- **Desconectar** -- Remove a conexão. Veja abaixo

Pressione **Voltar** para retornar à tela **Provedores de conteúdo**.

## Desconectando um provedor

Para desconectar um provedor ao qual você já se conectou:

1. Vá até a tela **Provedores de conteúdo** (**Configurações** > **Provedores**)
2. Selecione o cartão do provedor que exibe o selo **Conectado**
3. Na tela **Configurações do provedor**, selecione **Desconectar**

O FreePlay desconecta na hora, sem etapa de confirmação, e volta à tela **Provedores de conteúdo**. O provedor sai da lista **Navegar** na barra lateral. Se você estava usando uma das pastas dele para avisos, esses slides também são removidos, e, se o B1.Church era a fonte do **Plano de hoje**, isso também para.

:::warning
Desconectar remove o login salvo no seu dispositivo. Você precisará entrar novamente se quiser se reconectar depois. O conteúdo baixado do provedor continua em **Configurações > Downloads** até que você o exclua.
:::

:::info
Provedores que você conecta na TV valem somente para essa TV. Se suas telas seguem um calendário, conecte os provedores uma vez no FreePlay Admin; assim, todas as telas podem reproduzir a partir deles. Veja [Conectando provedores e montando playlists](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Artigos relacionados

- **[Navegando e baixando conteúdo](./browsing-content.md)** - Navegue pelas pastas e reproduza o conteúdo depois de se conectar
- **[Avisos](./announcements.md)** - Exiba em loop uma pasta de slides de um provedor conectado
- **[Visão geral dos provedores de conteúdo](./index.md)** - Veja todos os provedores disponíveis
