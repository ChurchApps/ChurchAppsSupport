---
title: "Conectando a provedores"
description: "Conecte o FreePlay a um provedor de conteúdo na TV com um QR code, um código de uso único ou sem nenhum login, e depois ajuste as Configurações do provedor ou desconecte-o."
---

# Conectando a provedores

<div class="article-intro">

Antes de navegar pelo conteúdo de um provedor, você precisa conectá-lo na TV. Provedores públicos se conectam com um único toque. Provedores que guardam seus próprios arquivos ou um currículo pago pedem que você faça login pelo celular ou pelo computador, então você nunca precisa digitar uma senha com o controle remoto.

</div>

## Vídeo de treinamento

<YouTube id="tvGF47kPBks" title="Conectando provedores de conteúdo na TV" next="Navegando, baixando e reproduzindo conteúdo" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Instale e abra o FreePlay -- veja [Primeiros passos](../getting-started/index.md)
- Tenha o controle remoto da TV à mão para navegar
- Para provedores que exigem login, tenha o celular por perto e saiba o login da conta

</div>

:::tip Configurando o B1 Admin + FreePlay juntos?
Nosso **<a href="/guides/freeplay-b1admin" target="_blank">guia passo a passo</a>** mostra como vincular o B1 Admin, agendar uma lição e conectar o FreePlay -- tudo em um só lugar. Abra-o em uma nova aba para acompanhar.
:::

## Navegando pelos provedores disponíveis

1. Abra **Configurações** na parte inferior da barra lateral e selecione **Provedores** para abrir a tela **Provedores**
2. Você verá uma grade de cartões de provedores, cada um com o logotipo e o nome do provedor
3. Provedores conectados exibem um selo verde **Conectado** abaixo do nome
4. Provedores que ainda não estão disponíveis mostram o rótulo **Em breve**

A forma de conexão depende do provedor:

| Provedor | Como se conecta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Sem login. Conecta assim que você seleciona o cartão |
| **SignPresenter**, **B1.Church** | Leia um QR code ou acesse um endereço web, depois digite um código curto exibido na TV |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | Leia um QR code e entre na sua conta pelo celular. Nenhum código para digitar |

## Conectando sem autenticação

Lessons.church, Bible Project e Jesus Film Project não precisam de login. Selecione o cartão e o FreePlay conecta imediatamente, adiciona o provedor à lista **Navegar** na barra lateral e abre o seu navegador de conteúdo.

## Autenticação por fluxo de dispositivo (QR Code) {#device-flow-authentication-qr-code}

SignPresenter e B1.Church usam um fluxo de dispositivo, semelhante à forma como você entra em aplicativos de streaming na TV:

1. Selecione o cartão do provedor na tela **Provedores**
2. O FreePlay mostra uma tela **Conectar a** com o nome do provedor, um QR code e um endereço web, com a instrução **Leia o QR code com seu celular, ou acesse** o endereço **e digite o código abaixo**
3. Leia o QR code com o seu celular, ou acesse o endereço em qualquer dispositivo
4. Digite o código exibido em **Digite este código:** na TV
5. Conclua o login no seu celular ou computador
6. O FreePlay detecta a aprovação e exibe **Conectado!**, depois **Carregando seu conteúdo...**
7. O navegador de conteúdo abre automaticamente

:::info
Um indicador pulsante **Aguardando confirmação** e a linha **Confira seu celular para confirmar** mostram que o FreePlay está verificando a sua aprovação. **O código expira em N minutos** faz a contagem regressiva do tempo que você tem. Se ele acabar, você verá **O código de autenticação expirou. Tente novamente.** Selecione **Gerar novo código** para obter outro, ou **Cancelar** para voltar.
:::

Ao conectar o **B1.Church**, a aprovação no B1 Admin também pode atribuir um tipo de plano a esta TV. Nesse caso, o FreePlay abre a tela de download do plano em vez do navegador, e **Plano de hoje** aparece na barra lateral. Veja [Reproduzindo o plano de hoje](../plan-mode/playing-todays-plan.md).

## Login pelo celular (somente QR Code) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** usam login por QR code, sem código para digitar:

1. Selecione o cartão do provedor na tela **Provedores**
2. O FreePlay mostra uma tela **Conectar a** com o nome do provedor e um QR code: **Leia o QR code com seu celular para autorizar o acesso. Sua TV se conectará automaticamente assim que você aprovar.**
3. Leia o QR code com o seu celular e entre na sua conta desse provedor (sua conta do Dropbox, sua conta do Google para o Google Drive, sua conta Microsoft para o OneDrive, ou sua conta gocurriculum.com para o GO! Curriculum)
4. Aprove o acesso. A TV mostra **Conectando...**, depois **Conectado!**, e abre o navegador de conteúdo

**O código expira em N minutos** mostra quanto tempo você tem para concluir o login. Se o login for recusado ou expirar, a tela explica o que aconteceu (por exemplo **A sessão de autorização expirou. Tente novamente.**) e oferece **Tentar novamente**. Selecione **Cancelar** para voltar à tela **Provedores**.

:::tip
O GO! Curriculum mostra apenas as faixas etárias e os vídeos que a sua assinatura Go inclui. Entre com a conta que tem a assinatura da sua igreja.
:::

## Configurações do provedor {#provider-settings}

Selecionar um cartão de provedor que exibe o selo **Conectado** abre a tela **Configurações do provedor**, com o logotipo e o nome do provedor no topo. Cada linha é uma chave que você alterna com **Selecionar**:

- **Navegar na biblioteca** -- *Mostrar a biblioteca de conteúdo deste provedor no menu.* Desative para ocultar o provedor da lista **Navegar** na barra lateral sem desconectá-lo. Isso é útil para um provedor que você usa apenas para avisos. Ative novamente para voltar a navegar
- **Baixar automaticamente a lição de hoje** -- *Usar este provedor como fonte da lição de hoje e pré-baixar os arquivos.* Mostrada somente para o **B1.Church**. Veja [Reproduzindo o plano de hoje](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Usar para avisos** -- *Escolha uma pasta deste provedor para repetir pelo menu de Avisos.* Depois que uma pasta é escolhida, a linha mostra **Repetindo "nome da pasta" — N slides baixados**. Veja [Avisos](./announcements.md)
- **Verificar atualizações de avisos** -- Mostrada assim que uma pasta de avisos é escolhida. *Baixa os novos slides e remove os excluídos. Também é executada toda vez que o aplicativo inicia.* Enquanto roda, a linha mostra **Verificando…**, depois **Atualizado — N slides** ou **Não foi possível atualizar**
- **Atualizar configuração do provedor** -- Somente para um [provedor personalizado](#adding-a-custom-provider). Mostra o endereço do arquivo; selecione-o para baixar a versão mais recente do arquivo. A linha mostra **Verificando atualizações de configuração…**, depois **Configuração do provedor atualizada** ou **Não foi possível atualizar a configuração do provedor. Verifique sua conexão e a URL.**
- **Desconectar** -- Remove a conexão. Veja abaixo
- **Remover provedor personalizado** -- Somente para um provedor personalizado. Remove-o desta TV imediatamente e volta para a tela **Provedores**

Pressione **Voltar** para retornar à tela **Provedores**.

## Adicionando um provedor personalizado {#adding-a-custom-provider}

Uma igreja ou ministério pode publicar sua própria biblioteca de mídia como um arquivo de configuração de provedor: um arquivo `.json` hospedado em um endereço `https://`. O [guia de provedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) descreve o formato.

1. Na tela **Provedores**, selecione o cartão **Adicionar provedor** (*De uma URL .json*) no final da lista
2. Digite o endereço do arquivo em **URL da configuração do provedor (JSON)** e selecione **Adicionar provedor**
3. O FreePlay carrega e verifica o arquivo. Se não conseguir, mostra o motivo (por exemplo *Não foi possível carregar a configuração do provedor a partir dessa URL.*) para que você corrija o endereço e tente novamente
4. Um provedor que não precisa de login se conecta na hora e abre o seu conteúdo. Caso contrário, o FreePlay leva você para a tela de login do provedor, da mesma forma que para um provedor integrado

O FreePlay salva o arquivo na TV, então o provedor continua funcionando offline. Provedores personalizados exibem uma etiqueta **Personalizado** no cartão. A tela **Adicionar provedor** também os lista em **Provedores personalizados adicionados**, cada um com um botão **Remover** que pede confirmação antes de remover o provedor desta TV.

:::tip
Provedores personalizados adicionados no FreePlay valem apenas para aquela TV. Para disponibilizar um deles para os planos de culto de todos os ministérios no B1 Admin, adicione o mesmo arquivo nas configurações do B1 Admin. Veja [Adicionando um provedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Desconectando um provedor

Para desconectar de um provedor que você já conectou:

1. Acesse a tela **Provedores** (**Configurações** > **Provedores**)
2. Selecione o cartão do provedor que exibe o selo **Conectado**
3. Na tela **Configurações do provedor**, selecione **Desconectar**

O FreePlay pede **Desconectar** seguido do nome do provedor, explicando que a TV deixa de mostrar o conteúdo dele, incluindo os avisos, até que você conecte novamente. Selecione **Desconectar** para confirmar, ou **Cancelar** para mantê-lo. Depois, o FreePlay volta para a tela **Provedores**. O provedor sai da lista **Navegar** na barra lateral. Se você estava usando uma das pastas dele para avisos, esses slides também são removidos, e se o B1.Church era a fonte do **Plano de hoje**, isso também para.

:::warning
Desconectar remove o login salvo do seu dispositivo. Você precisará entrar novamente se quiser reconectar depois. O conteúdo que você baixou do provedor permanece em **Configurações > Downloads** até que você o exclua.
:::

:::info
Provedores conectados na TV valem apenas para aquela TV. Se suas telas seguem um calendário, conecte os provedores uma vez no FreePlay Admin, e todas as telas poderão reproduzir a partir deles. Veja [Conectando provedores e montando playlists](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Artigos relacionados

- **[Navegando e baixando conteúdo](./browsing-content.md)** - Navegue pelas pastas e reproduza o conteúdo depois de conectar
- **[Avisos](./announcements.md)** - Repita uma pasta de slides de um provedor conectado
- **[Visão geral dos provedores de conteúdo](./index.md)** - Veja todos os provedores disponíveis
