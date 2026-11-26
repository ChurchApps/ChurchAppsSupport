---
title: "Configurações da transmissão"
description: "Escolha as abas de conteúdo exibidas ao lado da sua transmissão ao vivo no B1 Admin: as abas integradas Chat e Oração, além de abas de URL externa, com ícones, ordem e exclusão."
---

# Configurações da transmissão

<div class="article-intro">

A página de Configurações da transmissão controla as **Abas de conteúdo** que aparecem ao lado do vídeo na página de transmissão ao vivo da sua igreja. Use-a para ativar as abas integradas **Chat** e **Oração** e para adicionar abas **URL externa** que levam os espectadores a um boletim, notas do sermão, uma página de doações ou qualquer outro link. As abas aparecem para os espectadores na ordem que você definir aqui.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Tenha em mãos os endereços da web de qualquer link que queira mostrar ao lado da transmissão.

</div>

## Abrindo as Configurações da Transmissão

1. No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Configurações**. Você também pode ir direto para **/sermons/settings**.
2. A página se intitula **Configurações da transmissão** ("Escolha as abas exibidas ao lado da sua transmissão ao vivo") e contém uma caixa, **Abas de conteúdo**, que lista as suas abas na ordem em que os espectadores as veem. Cada linha mostra o ícone da aba e o **Texto da aba**; o nome de uma aba de URL externa é um link que abre o endereço em uma nova aba do navegador, para que você possa conferi-lo.
3. Passe o mouse sobre uma linha para mostrar os botões **Mover para cima**, **Mover para baixo** e **Editar**.

Se você ainda não adicionou nenhuma aba, a lista está vazia e a página da transmissão mostra apenas o vídeo e os horários dos cultos.

## Tipos de Aba

Toda aba tem um **Tipo de link**:

- **URL externa** -- Abre um endereço da web que você informa. A caixa de diálogo explica "A URL externa será aberta em uma nova aba", para que os espectadores mantenham a transmissão aberta enquanto olham o link. Este é o padrão de uma nova aba.
- **Chat** -- O chat ao vivo integrado. O chat abre e fecha em torno de cada culto conforme as configurações **Ativar chat - minutos antes** e **Ativar chat - minutos depois** do culto em [Horários da transmissão ao vivo](./live-streaming.md#configuring-chat-and-video-settings). Anfitriões com a permissão **Chat do anfitrião** também recebem uma aba privada **Chat do anfitrião**; veja [Adicionando anfitriões de transmissão](./live-streaming.md#adding-streaming-hosts).
- **Oração** -- O recurso integrado de pedidos de oração.

As abas de Chat e Oração não precisam de URL; qualquer endereço digitado para elas é apagado ao salvar.

## Adicionando uma Aba

1. Na caixa **Abas de conteúdo**, clique em **Adicionar**. A caixa de diálogo **Criar nova aba** abre ("Configure as opções da aba lateral da transmissão").
2. Em **Exibição da aba**, digite o rótulo que os espectadores verão em **Texto da aba** (por exemplo, "Boletim" ou "Chat"). Clique na caixa **Ícone** para abrir o seletor de ícones e escolha um; uma nova aba começa com o ícone de link.
3. Em **Configuração do link**, escolha o **Tipo de link**: **URL externa**, **Chat** ou **Oração**.
4. Para uma aba de **URL externa**, digite o endereço completo (como `https://exemplo.com`) na caixa **URL externa** que aparece.
5. Clique em **Salvar aba**. O botão mostra **Salvando...** enquanto a aba é armazenada; depois a caixa de diálogo fecha e a nova aba aparece no fim da lista.

Se deixar **Texto da aba** vazio, a caixa de diálogo mostra "Digite um texto válido"; uma aba de URL externa sem endereço mostra "Digite uma URL válida". Clique em **Cancelar** (ou no botão de fechar no canto) para sair sem salvar.

:::tip
Dê a cada aba um rótulo curto e claro. Em telas estreitas, a barra lateral da transmissão tem pouco espaço, então uma ou duas palavras ("Notas", "Doar", "Chat") funcionam melhor.
:::

## Editando uma Aba

1. Passe o mouse sobre a aba e clique em **Editar** (o lápis). A caixa de diálogo **Editar aba** abre com as configurações atuais da aba.
2. Altere o **Texto da aba**, o **Ícone**, o **Tipo de link** ou a **URL externa**, conforme necessário.
3. Clique em **Salvar aba**.

## Reordenando as Abas

As abas são mostradas aos espectadores na ordem em que aparecem na lista. Passe o mouse sobre uma aba e clique em **Mover para cima** ou **Mover para baixo** para mudar a posição dela. A nova ordem é salva imediatamente; não há botão Salvar separado. A primeira aba não tem a seta **Mover para cima** e a última não tem a seta **Mover para baixo**.

## Excluindo uma Aba

1. Passe o mouse sobre a aba e clique em **Editar**.
2. Clique em **Excluir**, na parte inferior esquerda da caixa de diálogo. A janela **Excluir aba** pergunta "Tem certeza de que deseja excluir esta aba? Esta ação não pode ser desfeita."
3. Clique em **Excluir** para confirmar (o botão mostra **Excluindo...** enquanto trabalha), ou em **Cancelar** para manter a aba.

:::info
Excluir uma aba de Chat ou de Oração apenas a remove da barra lateral; não apaga o histórico do chat nem altera as configurações de chat de nenhum culto. Você pode adicionar a aba de novo a qualquer momento.
:::

## Conferindo o Resultado

Abra **Horários da transmissão ao vivo** e clique em **Ver sua transmissão** para abrir a sua página pública de transmissão (`https://suaigreja.b1.church/stream`) em uma nova aba do navegador. Suas abas aparecem ao lado do player na ordem que você definiu. A tela **Transmissão** do aplicativo de membros lista as mesmas abas abaixo do player. Veja [Transmissão ao vivo (membros)](../../b1-church/content/live-streaming.md) para saber o que os espectadores veem.

## Artigos Relacionados

- [Transmissão ao vivo](./live-streaming.md) -- Agende cultos e defina os horários de chat e de início antecipado
- [Gerenciando sermões](./managing-sermons.md) -- Adicione os sermões e os links ao vivo permanentes que os seus cultos reproduzem
- [Aparência](../website/appearance.md) -- As cores e o logotipo que a sua página de transmissão usa
- [Funções e permissões](../settings/roles-permissions.md) -- Conceda **Editar cultos** e **Chat do anfitrião**
