---
title: "Horários da transmissão ao vivo e configuração no B1 Admin"
sidebar_label: "Transmissão ao vivo"
description: "Agende transmissões ao vivo semanais ou únicas, configure o tempo do chat e do vídeo inicial, escolha o que é exibido, conecte um canal do YouTube e resolva problemas de incorporação no B1 Admin."
---

# Horários da transmissão ao vivo e configuração no B1 Admin

<div class="article-intro">

A página Horários da transmissão ao vivo permite configurar a agenda de transmissões da sua igreja e a experiência do espectador em torno de cada culto. Configure cultos semanais recorrentes ou eventos únicos, escolha quando o chat abre e fecha, inicie o vídeo antecipadamente para uma contagem regressiva e escolha qual sermão ou URL ao vivo é exibido. As abas exibidas ao lado da transmissão são definidas na página separada de [Configurações da transmissão](./stream-settings.md).

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="tpEY-sEYW6A" title="Configurando a transmissão ao vivo no B1" next="Personalizando o aplicativo de membros da sua igreja no B1" nextUrl="/docs/b1-admin/settings/mobile-app" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Tenha em mãos o ID do seu canal do YouTube caso pretenda usar a transmissão ao vivo automatizada
- Adicione pelo menos um [sermão](./managing-sermons.md) ou uma URL de transmissão permanente para usar como fonte da sua transmissão

</div>

A transmissão ao vivo é gerenciada em duas páginas da seção **Sermões** do Menu de atalhos: **Horários de transmissão ao vivo** (**/sermons/times**) para a sua agenda e **Configurações** (**/sermons/settings**) para as abas da sua página de transmissão.

## Gerenciando os cultos {#managing-services}

### Visualizando seus cultos {#viewing-your-services}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Horários de transmissão ao vivo**.
2. Seus cultos aparecem em uma tabela com as colunas **Culto** (o nome, com um selo **Semanal** para os cultos recorrentes), **Horário**, **Provedor** e **Duração**. As colunas de provedor e duração são informativas: todo culto mostra **YouTube Live** e **60 min**, e nenhuma das duas pode ser alterada no formulário; o que de fato é exibido é definido pela lista suspensa **Sermão**, descrita abaixo.
3. Passe o mouse sobre uma linha e clique no ícone de edição para alterar um culto. Se você ainda não tiver nenhum, a página diz "Nenhum culto ainda. Adicione um para agendar sua transmissão ao vivo."

### Adicionando um culto {#adding-a-service}

1. Clique no botão **Adicionar culto** no topo da página. O formulário **Adicionar novo culto** substitui a tabela.
2. Em **Informações básicas**, digite um **Nome do culto** (por exemplo, "Culto da manhã de domingo"). Novos cultos começam como "Sunday Morning". O nome é obrigatório.
3. Defina o **Horário do culto** -- escolha a data e a hora em que o culto começa. Novos cultos começam às 9:00 AM do próximo domingo, no fuso horário do seu computador. O horário é obrigatório.
4. Defina **Repete semanalmente** como **Sim** (**Semanal**) para cultos semanais regulares, ou **Não** (**Único**) para um evento único.

### Configurando o chat e as configurações de vídeo {#configuring-chat-and-video-settings}

5. Em **Configurações do chat**, defina **Habilitar chat - minutos antes** e **Habilitar chat - minutos depois** -- quantos minutos antes e depois do culto o chat deve ser habilitado (10 para cada, em um novo culto). Isso permite que os visitantes comecem a conversar antes do culto e continuem depois. O horário ao lado de cada campo mostra quando o chat abre e fecha.
6. Em **Configurações de vídeo**, defina **Iniciar vídeo antecipadamente** ("Opcional: para vídeos de contagem regressiva ou conteúdo pré-culto") -- quantos minutos antes o vídeo deve começar a transmitir (10 para um novo culto). O horário ao lado mostra quando o vídeo vai começar. O chat abre esse número de minutos *antes* do início antecipado do vídeo, então o horário mostrado ao lado do campo de minutos antes do chat considera os dois números. Por exemplo, um culto às 10:00 com 15 minutos de chat antes e início antecipado de 5 minutos abre o chat às 9:40.
7. Selecione o que será exibido na lista suspensa **Sermão**:
   - **Sermão mais recente** (**Automático**) -- Exibe automaticamente o sermão da sua biblioteca com a **Data de publicação** mais recente, para que um culto semanal sempre mostre a mensagem mais nova sem que você edite o culto.
   - Suas [URLs de transmissão permanente](#setting-up-your-youtube-live-stream), listadas em seguida -- cada uma exibe a transmissão ao vivo atual do seu canal no YouTube, usando o seu ID de canal. Uma nova é chamada **Culto ao vivo atual**, a menos que você a renomeie.
   - Abaixo de uma linha divisória, qualquer sermão específico que você já tenha salvo.
8. Clique em **Salvar** para agendar o culto, ou em **Cancelar** para fechar o formulário. Se o nome ou o horário estiver faltando, uma caixa "Corrija os seguintes erros:" lista o que precisa ser ajustado.

Para remover um culto, edite-o, clique em **Excluir** e confirme "Tem certeza de que deseja excluir este culto?".

:::info
Um culto recorrente avança uma semana por vez depois que um culto passa, permanecendo no mesmo horário local quando o horário de verão começa ou termina. Um culto único é removido da lista automaticamente cerca de seis horas depois do início, então não há nada a limpar depois de um evento especial. Você pode adicionar quantos cultos precisar; os visitantes veem o próximo horário de culto agendado quando acessam a sua página de transmissão.
:::

:::tip
Se o sermão específico para o qual um culto aponta for excluído depois, o culto volta a exibir o sermão mais recente em vez de não mostrar nada.
:::

## Configurações da página de transmissão {#streaming-page-settings}

As abas exibidas ao lado da sua transmissão ao vivo -- as abas integradas **Chat** e **Oração** e os seus próprios links de **URL externa** -- são gerenciadas na página **Configurações**, em **Sermões**. Veja [Configurações da transmissão](./stream-settings.md) para adicionar, reordenar e excluir abas.

### Visualizando sua transmissão {#previewing-your-stream}

Na página **Horários de transmissão ao vivo**, clique em **Ver sua transmissão** no topo da página para abrir a sua página pública de transmissão (`https://suaigreja.b1.church/stream`) em uma nova aba do navegador e ver exatamente como ela aparece para os visitantes, incluindo o seu logotipo, os horários dos cultos e as abas configuradas. Veja [Transmissão ao vivo (membros)](../../b1-church/content/live-streaming.md) para o lado do espectador.

## Configurando sua transmissão ao vivo no YouTube {#setting-up-your-youtube-live-stream}

Para conectar seu canal do YouTube para transmissão ao vivo automática:

1. Vá até **Sermões** e clique em **Adicionar sermão**, depois selecione **Adicionar URL de transmissão permanente**. O formulário **Editar URL de transmissão permanente** abre.
2. O **Provedor de vídeo** vem como **Transmissão ao vivo atual do YouTube**. Digite o seu **ID do canal do YouTube** (não a URL do seu canal; clique em **Obter o ID do seu canal** para obter ajuda).
3. O título começa como **Culto ao vivo atual**. Altere-o se quiser, adicione uma descrição e clique em **Salvar**. As URLs de transmissão permanente não têm playlist nem data de publicação, e ficam fora do seu feed de podcast porque apontam para um player ao vivo, e não para um arquivo de mídia.
4. Em **Horários de transmissão ao vivo**, crie um culto e selecione sua URL de transmissão permanente na lista suspensa **Sermão**.

:::tip
Para encontrar o ID do seu canal do YouTube, acesse o YouTube Studio, abra **Configurações > Canal > Configurações avançadas** e copie o valor de **ID do canal** (ele começa com `UC`).
:::

## Personalizando cores e logotipo {#customizing-colors-and-logo}

Sua página de transmissão ao vivo usa as configurações de [Aparência](../website/appearance.md) do seu site:

- A **cor de destaque clara** com texto escuro é usada no cabeçalho.
- A **cor de destaque escura** com texto claro é usada na barra lateral.
- Seu **Logo para fundo claro** aparece na página de transmissão. Use uma imagem com fundo transparente e proporção de 4:1.

Para alterar esses itens, vá até **Site** e depois **Aparência**, e atualize as configurações de [Paleta de cores](../website/appearance.md#color-palette) e [Logo](../website/appearance.md#logo-and-branding).

## Adicionando anfitriões da transmissão {#adding-streaming-hosts}

Para dar aos membros da equipe acesso ao chat exclusivo para anfitriões, junto com o chat público:

1. No Menu de atalhos, escolha **Configurações > Funções**.
2. Clique em **Adicionar função** e selecione **Adicionar função personalizada**.
3. Nomeie a função como "Anfitrião da transmissão" e clique em **Salvar**.
4. Clique na nova função, depois pesquise pessoas na lista de membros dela e adicione-as (veja [Adicionando usuários a uma função](../settings/roles-permissions.md#adding-users-to-a-role)).
5. Role até **Editar permissões**, expanda a seção **Conteúdo** e marque **Chat do anfitrião**.

Quando os anfitriões entram na página de transmissão ao vivo, uma aba privada **Chat do anfitrião** aparece ao lado do chat público, para conversas exclusivas da equipe durante a transmissão. A função pronta **Administrador de conteúdo** já inclui **Chat do anfitrião** junto com **Editar cultos** e **Editar conteúdo**.

:::info
Para mais detalhes sobre como criar funções e gerenciar permissões, veja [Funções e permissões](../settings/roles-permissions.md).
:::

## Solução de problemas {#troubleshooting}

Se a sua transmissão automática do YouTube não estiver sendo exibida corretamente ao usar a opção "Transmissão ao vivo atual do YouTube" com o seu ID de canal, tente o seguinte:

**Sintomas:**
- A incorporação da transmissão mostra "Vídeo indisponível"
- A página carrega, mas nenhum vídeo aparece
- Incorporações diretas do YouTube funcionam, mas a transmissão automática do canal não

**Solução:**
Verifique no seu canal do YouTube se há transmissões ao vivo antigas ou agendadas e exclua-as:

1. Acesse o seu YouTube Studio.
2. Vá até **Conteúdo** e depois **Ao vivo**.
3. Procure transmissões ao vivo antigas agendadas ou transmissões agendadas futuras.
4. Exclua essas entradas de transmissões antigas ou agendadas.
5. Teste novamente a sua página de transmissão ao vivo.

:::warning
A incorporação automática da transmissão do canal no YouTube pode ser bloqueada quando há várias entradas de transmissões agendadas ou passadas no seu canal. Removê-las permite que o YouTube identifique e exiba corretamente a sua transmissão atual.
:::

**Requisitos adicionais:**
- Sua transmissão ao vivo deve estar definida como **Pública** (não Não listada nem Privada).
- A incorporação precisa estar permitida nas configurações de transmissão do seu YouTube.
- Certifique-se de estar usando o provedor **Transmissão ao vivo atual do YouTube** (com ID do canal), e não o provedor **YouTube** (com ID do vídeo).

## Artigos relacionados {#related-articles}

- [Configurações da transmissão](./stream-settings.md) -- Escolha as abas exibidas ao lado da sua transmissão
- [Gerenciando sermões](./managing-sermons.md) -- Adicione sermões à sua biblioteca
- [Playlists](./playlists.md) -- Organize os sermões em séries
- [Transmissão ao vivo (membros)](../../b1-church/content/live-streaming.md) -- O que os espectadores veem
