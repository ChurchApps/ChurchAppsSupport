---
title: "Conectando Provedores e Criando Playlists"
description: "Configure provedores de conteúdo conectados no FreePlay Admin e depois crie, organize e visualize playlists para telas agendadas."
---

# Conectando Provedores e Criando Playlists

<div class="article-intro">

Uma playlist é um loop de imagens e vídeos que você coloca na agenda. No FreePlay Admin, você conecta seus provedores de conteúdo uma única vez para toda a igreja. Depois, cria playlists escolhendo arquivos desses provedores.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Entre no FreePlay Admin em [admin.freeplay.church](https://admin.freeplay.church)
- Tenha o login de qualquer conta de provedor que queira vincular, como Dropbox ou OneDrive

</div>

## Conectando provedores {#connecting-providers}

A página **Provedores** lista suas fontes de conteúdo em duas seções:

- **Conectados** - Provedores que você pode usar agora. Provedores públicos que não exigem login, como Lessons.church e Bible Project, sempre aparecem aqui como **Público · sem necessidade de login**. Contas vinculadas mostram **Conta vinculada** e quando o vínculo expira.
- **Disponíveis** - Provedores que exigem que você faça login antes de usá-los.

Para conectar um provedor:

1. Acesse **Provedores**.
2. Encontre o provedor em **Disponíveis** e clique em **Conectar**.
3. Faça login na sua conta com esse provedor:
   - **Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** abrem uma janela pop-up de login. A linha informa isso, por exemplo **Entrar com Google · abre uma janela**. Se nada aparecer, permita pop-ups para admin.freeplay.church. Fechar a janela cancela o login.
   - **SignPresenter** e **B1.Church** mostram um link e um código. Acesse o link, digite o código (há um botão de copiar ao lado dele) e aprove o acesso. A caixa de diálogo diz **Aguardando você autorizar...** e se atualiza sozinha quando você terminar.
4. Quando vir **Conta vinculada com sucesso!**, o provedor passa para **Conectados**.

Provedores conectados têm até três ações:

- **Navegar** - Explorar as pastas do provedor em uma caixa de diálogo, na mesma visão que você obtém ao adicionar itens a uma playlist
- **Atualizar** - Renovar o login do provedor. Exibido somente para contas vinculadas
- **Desvincular** - Desconectar a conta imediatamente, sem confirmação. As playlists que usam os arquivos dela continuam como estão, mas as telas não conseguem buscar esses arquivos até que você conecte a conta de novo

Provedores públicos têm somente **Navegar**, já que não há login a fazer.

:::info
As conexões de provedores no FreePlay Admin pertencem à igreja inteira, não a uma pessoa ou a uma TV. As telas programadas recebem seus arquivos por meio dessas conexões, então você não precisa fazer login em cada provedor em cada TV.
:::

**FreeShow** aparece como **Na rede da sua igreja · cada TV o encontra sozinha**. Não há nada para conectar nele no FreePlay Admin.

### Provedores personalizados {#custom-providers}

Se a sua igreja publica a própria biblioteca de mídia como um arquivo de provedor (um arquivo `.json` em um endereço `https://`), adicione-o na seção **Personalizado**, no final da página **Provedores**. Você precisa da permissão **Editar configurações da igreja** para adicionar, recarregar ou remover um provedor.

1. Clique em **Adicionar provedor personalizado**.
2. Cole o endereço do arquivo em **URL JSON do provedor** e clique em **Adicionar provedor**. O FreePlay Admin carrega e verifica o arquivo primeiro, e avisa se não conseguir. O link **Como criar um** abre o [guia de provedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. O provedor aparece nas listas de provedores com a etiqueta **Personalizado**. Conecte-o como qualquer outro provedor. Um que não exige login já está pronto para navegar.

Cada provedor personalizado na seção **Personalizado** mostra o nome e o endereço. **Recarregar** atualiza as alterações depois que você edita o arquivo, e **Remover** o tira da lista depois que você confirma. Telas programadas para uma das pastas dele deixam de carregá-las. **Não foi possível acessar esta URL · a última cópia salva está em uso** significa que o arquivo não pôde ser carregado na última vez que o FreePlay Admin tentou.

A lista é compartilhada com o B1 Admin: um provedor personalizado adicionado aqui também aparece nas configurações de Provedores de conteúdo do B1 Admin, e um adicionado lá aparece aqui. Veja [Adicionando um Provedor Personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## A página de Playlists

A página **Playlists** lista cada playlist em uma tabela com o **Nome**, o número de **Itens**, a **Duração** total, **Usada por** (**Loop padrão · Lobby** para um grupo, **2 agendamentos** ou **Não agendada**) e a data da última **Atualização**. Use **Pesquisar playlists** para filtrar a lista. Cada linha tem estas ações:

- **Apresentar** - Reproduzir a playlist em tela cheia no seu navegador. Exibida somente quando a playlist tem itens
- **Editar** - Abrir o editor de playlists. Clicar no nome faz a mesma coisa
- **Duplicar** - Criar uma cópia com o nome "(cópia)" e abri-la

## Criando uma playlist

1. Acesse **Playlists** e clique em **Adicionar playlist**.
2. Informe um **Nome**, por exemplo "Loop de boas-vindas".
3. Clique em **Adicionar playlist**. O editor de playlists abre.

## Adicionando itens

O editor de playlists mostra os **Itens** da sua playlist à esquerda e **Adicionar do provedor** à direita.

1. À direita, escolha uma aba de provedor. Somente provedores conectados aparecem na lista. Para adicionar outra fonte, clique em **Conectar outro**, que abre a página **Provedores**.
2. Clique nas pastas para entrar nelas. Use a trilha de navegação para voltar. Uma pasta sem nada diz **Nada nesta pasta.**
3. Clique em um arquivo para adicioná-lo ao final da playlist. Cada cartão de arquivo diz **Imagem**, **Vídeo** ou **Áudio**, com a duração quando o provedor informa uma. Os arquivos que já estão na playlist aparecem marcados com um visto.
4. Para adicionar tudo o que está na pasta atual de uma vez, clique em **Adicionar todos**. O botão mostra quantos arquivos ainda não estão na playlist, por exemplo **Adicionar todos (6)**.
5. Clique em **Salvar**, no topo do editor. O resumo ali mostra **Itens · 8 · 2:30**.

:::warning
As alterações não são salvas até você clicar em **Salvar**. Clique em **Cancelar** para sair sem salvar.
:::

## Organizando os itens

Na lista de **Itens** à esquerda:

- **Reordenar** - Arraste um item pela alça à esquerda
- **Tempo da imagem** - As imagens ficam na tela por 10 segundos por padrão. Altere o número de segundos ao lado de uma imagem (1 segundo é o mínimo)
- **Vídeos** - Os vídeos mostram **Reproduz até o fim** e rodam por toda a sua duração, com a duração depois dela quando o provedor informa uma
- **Remover** - Retira um item da playlist

Cada item mostra sua miniatura, o título e de onde veio, por exemplo **Dropbox · Lobby / welcome.jpg**. O resumo no topo mostra o número de itens e a duração total da playlist, contando a duração informada de cada vídeo quando existe.

## Renomeando, duplicando e excluindo

O painel à esquerda do editor mostra uma pilha com as três primeiras miniaturas, o número de itens e a duração total, e onde a playlist é usada: uma etiqueta **Loop padrão · Lobby** para cada grupo que a repete, e **Usada por 2 agendamentos** ou **Ainda não está na agenda**, além de quando ela foi salva pela última vez. Ele também tem estas ações:

- **Apresentar** - Reproduzir a playlist no seu navegador. Desativado enquanto a playlist estiver vazia
- **Renomear** - Alterar o nome da playlist. O novo nome é salvo imediatamente
- **Duplicar** - Criar uma cópia para editar separadamente
- **Excluir** - Remover a playlist depois de confirmar. Os agendamentos que a reproduzem voltam para o loop padrão do grupo

## Apresentando uma playlist no navegador

Clique em **Apresentar** para reproduzir a playlist em tela cheia no seu navegador. Isso é útil para visualizar uma playlist ou para executá-la em um notebook conectado a um projetor. A playlist se repete em loop. Mova o mouse para mostrar a barra de controles, que diz, por exemplo, **Loop de boas-vindas · 2 de 8 — Welcome.jpg** com **Próximo:** e uma barra de progresso, e se oculta de novo após alguns segundos. Use estas teclas:

| Tecla | Ação |
|---|---|
| **Espaço** | Pausar ou retomar |
| **←** / **→** | Item anterior ou próximo |
| **F** | Alternar tela cheia |
| **Esc** | Sair |

## Artigos relacionados

- **[Agendando a agenda](./scheduling-the-calendar.md)** - Coloque sua playlist na agenda de um grupo de telas
- **[Gerenciando telas e grupos](./managing-screens.md)** - Defina uma playlist como loop padrão de um grupo
- **[Provedores de conteúdo](../content-providers/index.md)** - Provedores que você pode conectar na própria TV
