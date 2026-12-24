---
title: "Conectando provedores e montando playlists"
description: "Configure provedores de conteúdo conectados no FreePlay Admin e depois monte, organize e visualize playlists para as TVs com agendamento."
---

# Conectando provedores e montando playlists

<div class="article-intro">

Uma playlist é um loop de imagens e vídeos que você coloca no calendário. No FreePlay Admin, você conecta seus provedores de conteúdo uma única vez para a igreja inteira. Depois, monta as playlists escolhendo arquivos desses provedores.

</div>

## Vídeo de treinamento

<YouTube id="YPWR51ZOubc" title="Conectando provedores e montando playlists no FreePlay" next="Pareando e gerenciando telas no FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Entre no FreePlay Admin em [admin.freeplay.church](https://admin.freeplay.church)
- Tenha o login de qualquer conta de provedor que você queira vincular, como Dropbox ou OneDrive

</div>

## Conectando provedores {#connecting-providers}

A página **Provedores** lista suas fontes de conteúdo em seções:

- **Conectados** - Provedores que você pode usar agora. Provedores públicos que não exigem login, como Lessons.church e Bible Project, estão sempre listados aqui como **Público · sem necessidade de login**. Contas vinculadas mostram **Conta vinculada** e quando o vínculo expira.
- **Disponíveis** - Provedores em nuvem que exigem que você faça login antes de usá-los.
- **Rede local** - Provedores somente de rede local, como o **FreeShow** (**Na rede da sua igreja · cada TV o encontra sozinha**), que não exigem login pelo FreePlay Admin.
- **Personalizados** - Os arquivos `.json` de provedores personalizados da sua igreja.

Para conectar um provedor:

1. Acesse **Provedores**.
2. Encontre o provedor em **Disponíveis** e clique em **Conectar**.
3. Entre na sua conta com esse provedor:
   - **Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** abrem uma janela pop-up de login. A linha informa isso, por exemplo **Entrar com Google · abre uma janela pop-up**. Se nada aparecer, permita pop-ups para admin.freeplay.church. Fechar a janela cancela o login.
   - **SignPresenter** e **B1.Church** mostram um link e um código. Acesse o link, digite o código (há um botão de copiar ao lado dele) e aprove o acesso. A caixa diz **Aguardando você autorizar...** e se atualiza sozinha quando você terminar.
4. Quando aparecer **Conta vinculada com sucesso!**, o provedor passa para **Conectados**.

Provedores conectados têm até três ações:

- **Navegar** - Veja as pastas do provedor em uma caixa de diálogo, a mesma visualização que você tem ao adicionar itens a uma playlist
- **Atualizar** - Renova o login do provedor e confirma com uma mensagem de status. Exibido somente para contas vinculadas
- **Desvincular** - Desconecta a conta depois que você confirma. As playlists que usam os arquivos dela permanecem como estão, mas as telas não conseguem baixar esses arquivos até que você conecte a conta novamente

Se um provedor mostrar **Login expirado · reconecte para que as telas possam continuar atualizando**, clique em **Reconectar** e entre novamente. As telas continuam reproduzindo o que já baixaram enquanto isso.

Provedores públicos têm apenas **Navegar**, já que não há login a fazer.

:::info
As conexões de provedores no FreePlay Admin pertencem à igreja inteira, não a uma pessoa ou a uma TV. As telas agendadas recebem seus arquivos por meio dessas conexões, então você não precisa entrar em cada provedor em cada TV.
:::

### Provedores personalizados {#custom-providers}

Se a sua igreja publica a própria biblioteca de mídia como um arquivo de provedor (um arquivo `.json` em um endereço `https://`), adicione-o na seção **Personalizados**, no final da página **Provedores**. Você precisa da permissão **Editar configurações da igreja** para adicionar, atualizar ou remover um provedor.

1. Clique em **Adicionar provedor personalizado**.
2. Cole o endereço do arquivo em **URL do JSON do provedor** e clique em **Adicionar provedor**. O FreePlay Admin carrega e verifica o arquivo primeiro e informa se não conseguir. O link **Como criar um** abre o [guia de provedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. O provedor aparece nas listas de provedores com uma etiqueta **Personalizado**. Conecte-o como qualquer outro provedor. Um que não exige login fica pronto para navegar imediatamente.

Cada provedor personalizado na seção **Personalizados** mostra seu nome e endereço. **Atualizar** busca as alterações depois que você edita o arquivo, e **Remover** o tira da lista depois que você confirma. As telas agendadas para uma das pastas dele deixam de carregá-las. **Não foi possível acessar esta URL · a última cópia salva está em uso** significa que o arquivo não pôde ser carregado na última vez que o FreePlay Admin tentou.

A lista é compartilhada com o B1 Admin: um provedor personalizado adicionado aqui também aparece nas configurações de Provedores de Conteúdo do B1 Admin, e um adicionado lá aparece aqui. Veja [Adicionando um provedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## A página de Playlists

A página **Playlists** lista cada playlist em uma tabela com seu **Nome**, o número de **Itens**, a **Duração** total, **Usada em** (**Loop padrão · Lobby** para um calendário, **2 eventos de calendário**, ou **Fora do calendário**) e a data da última **Atualização**. Use **Pesquisar playlists** para filtrar a lista. Cada linha tem estas ações:

- **Apresentar** - Reproduz a playlist em tela cheia no seu navegador. Só aparece quando a playlist tem itens
- **Editar** - Abre o editor de playlists. Clicar no nome faz o mesmo
- **Duplicar** - Cria uma cópia com o nome "(cópia)" e a abre

## Criando uma playlist

1. Acesse **Playlists** e clique em **Adicionar playlist**.
2. Digite um **Nome**, por exemplo "Loop de boas-vindas".
3. Clique em **Adicionar playlist**. O editor de playlists abre.

## Adicionando itens

O editor de playlists mostra os **Itens** da sua playlist à esquerda e **Adicionar do provedor** à direita.

1. À direita, escolha uma aba de provedor. Somente provedores conectados aparecem. Para adicionar outra fonte, clique em **Conectar outro**, que abre a página **Provedores**.
2. Clique nas pastas para entrar nelas. Use a trilha de navegação para voltar. Uma pasta sem nada diz **Nada nesta pasta.**
3. Clique em um arquivo para adicioná-lo ao final da playlist. Cada cartão de arquivo diz **Imagem**, **Vídeo** ou **Áudio**, com a duração quando o provedor a informa. Arquivos já presentes na playlist são marcados com um visto.
4. Para adicionar tudo o que está na pasta atual de uma vez, clique em **Adicionar todos**. O botão mostra quantos arquivos ainda não estão na playlist, por exemplo **Adicionar todos (6)**.
5. Clique em **Salvar** no topo do editor. O resumo ali diz **Itens · 8 · 2:30**.

:::warning
As alterações não são salvas até que você clique em **Salvar**. Enquanto houver alterações não salvas, o resumo mostra **Alterações não salvas**. Clique em **Descartar alterações** para devolver a playlist ao estado da última vez que foi salva.
:::

## Organizando os itens

Na lista de **Itens** à esquerda:

- **Reordenar** - Arraste um item pela alça à esquerda
- **Tempo da imagem** - As imagens ficam na tela por 10 segundos por padrão. Altere o número de segundos ao lado de uma imagem (1 segundo é o mínimo)
- **Vídeos** - Os vídeos mostram **Reproduz até o fim** (ou **Repete** para vídeos de fundo em loop), com a duração depois quando o provedor a informa
- **Remover** - Tira um item da playlist

Cada item mostra sua miniatura, título e de onde veio, por exemplo **Dropbox · Lobby / welcome.jpg**. O resumo no topo mostra o número de itens e a duração total da playlist, contando a duração informada de cada vídeo quando existe.

## Renomeando, duplicando e excluindo

O painel à esquerda do editor mostra uma pilha com as três primeiras miniaturas, o número de itens e a duração total, e onde a playlist é usada: uma etiqueta **Loop padrão · Lobby** para cada calendário que a repete, e **Usada em 2 eventos de calendário** ou **Ainda não está em um calendário**, além da data em que foi salva pela última vez. Ele também tem estas ações:

- **Apresentar** - Reproduz a playlist no seu navegador. Desativado enquanto a playlist estiver vazia
- **Renomear** - Altera o nome da playlist. O novo nome é salvo imediatamente
- **Duplicar** - Cria uma cópia para editar separadamente
- **Excluir** - Remove a playlist depois que você confirma. Se for o loop padrão de um calendário, a caixa de confirmação avisa que essas telas ficarão apagadas entre os eventos; os eventos do calendário que a reproduzem mostram o loop padrão

## Apresentando uma playlist no seu navegador

Clique em **Apresentar** para reproduzir a playlist em tela cheia no seu navegador. Isso é útil para visualizar uma playlist ou para executá-la em um notebook conectado a um projetor. A playlist se repete em loop. Mova o mouse para mostrar a barra de controles, que diz, por exemplo, **Loop de boas-vindas · 2 de 8 — Welcome.jpg** com **Próximo:**, uma barra de progresso e botões clicáveis para Anterior, Reproduzir/Pausar, Próximo, Tela cheia e Sair, e se oculta novamente depois de alguns segundos. Você também pode usar estas teclas:

| Tecla | Ação |
|---|---|
| **Espaço** | Pausar ou retomar |
| **←** / **→** | Item anterior ou próximo |
| **F** | Alternar tela cheia |
| **Esc** | Sair |

## Artigos relacionados

- **[Agendando o calendário](./scheduling-the-calendar.md)** - Coloque sua playlist em um calendário
- **[Gerenciando telas](./managing-screens.md)** - Confira se as suas telas baixaram suas playlists
- **[Provedores de conteúdo](../content-providers/index.md)** - Provedores que você pode conectar na própria TV
