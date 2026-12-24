---
title: "Gerenciando Lições"
description: "Crie uma lição no admin do Lessons.church com nome, título, slug, descrição, resumo para os pais e trailer, depois adicione os locais que guardam o conteúdo."
---

# Gerenciando Lições

<div class="article-intro">

As lições são as sessões individuais de ensino de um estudo. Cada lição representa o que acontece durante um único encontro de classe. Este guia cobre os detalhes da lição e os seus locais; as seções, funções e ações dentro de um local são explicadas em [Montando o conteúdo do local](./sections-roles-actions.md).

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Crie um programa](./managing-programs.md) e [adicione um estudo](./managing-studies.md) a ele
- Tenha permissões de administrador no Lessons.church (veja a [visão geral da Administração](./index.md))

</div>

## Criando uma Lição

1. Abra **Admin**, clique no programa e clique no cartão do estudo para expandir as suas lições.
2. Clique em **Adicionar lição a este estudo**.
3. Preencha o formulário **Adicionar lição**:
   - **Imagem da lição** -- Clique na caixa para enviar e recortar uma miniatura 16:9.
   - **Publicada** -- **Não** oculta a lição do site público; **Sim** a publica.
   - **Ordem** -- Posição dentro do estudo.
   - **Nome da lição** -- Obrigatório. O rótulo curto, geralmente "Lição 1", "Lição 2" e assim por diante.
   - **Título** -- O título descritivo, como "Jesus alimenta 5.000". Os cartões das lições mostram os dois.
   - **Slug da URL** -- Digite um slug e clique em **Verificar** antes de salvar. O endereço completo da lição é mostrado depois da verificação. Se outra lição já usar o slug, um aviso a identifica; altere o slug ou pressione **Salvar** novamente para mantê-lo.
   - **Descrição** -- Texto do catálogo para professores que navegam pelo lessons.church. Aparece no cartão da lição e abaixo do título na página da lição.
   - **Resumo para os pais** -- Veja abaixo.
   - **URL de incorporação do vídeo** -- Endereço opcional de incorporação do trailer.
4. Clique em **Salvar**. A lição aparece na lista do estudo; clique nela novamente para adicionar locais.

## Resumo para os Pais

Cada lição tem um grupo opcional de campos **Resumo para os pais** abaixo da Descrição. Estes campos são o que os pais veem em seu grupo do B1 após a aula e na página pública da sala de aula. Eles não são uma segunda descrição da lição.

| Campo | Finalidade |
|---|---|
| **Ideia central** | Uma frase. "Deus cumpre as suas promessas." |
| **Versículo** | Referência do versículo para memorizar e um texto curto. |
| **Pergunta** | Uma pergunta para o trajeto de carro que os pais podem fazer sem precisar de um PDF. |
| **Observação opcional** | Extra (sugestão de oração, atividade em família). Markdown. Fica oculto quando vazio. |

A ideia central e a pergunta são mais importantes do que uma visão geral. Deixe os quatro campos vazios se não tiver nada para os pais naquela semana; nada é exibido.

Não coloque conteúdo para os pais na **Descrição**. A Descrição é o texto do catálogo para professores.

## Editando ou excluindo uma lição

Clique na linha da lição para abrir **Editar lição**, altere qualquer campo e clique em **Salvar**. Para remover uma lição, clique no botão **Excluir lição** (ícone de lixeira) e confirme.

## Entendendo a Estrutura da Lição

Cada lição é organizada em várias camadas:

- **Locais** -- Diferentes versões da lição para diferentes faixas etárias ou contextos. Por exemplo, você pode ter um local "Maternal" e um local "Infantil" para a mesma lição. Igrejas escolhem um local ao agendar.
- **Seções** -- Os segmentos dentro de um local, como "Boas-vindas", "Vídeo", "História Bíblica" e "Atividade". As seções controlam o fluxo do tempo da aula.
- **Funções e Ações** -- Dentro de cada seção, você atribui funções (por exemplo, "Líder" ou "Líder de Pequeno Grupo") e dá a cada função ações específicas.

## Adicionando um Local

1. Abra a lição e clique na aba **Locais** no seu painel. (A aba fica disponível depois que a lição for salva.)
2. Clique em **Adicionar Local**.
3. Informe a **Ordem** e um **Nome do local** (por exemplo, "Maternal" ou "Infantil") e clique em **Salvar**.
4. O local aparece na lista **Locais**. Clique no ícone **Editar local** (lápis) para renomear, reordenar ou excluir, ou clique no nome do local para abrir a página de estrutura e começar a adicionar seções. Veja [Montando o conteúdo do local](./sections-roles-actions.md).

## Arquivos no nível da lição

Clique na aba **Arquivos** para anexar a mídia e os materiais imprimíveis da semana -- o vídeo de ensino, os slides, uma folha de atividades ou uma página para colorir. Os arquivos anexados aqui são oferecidos às ações Tocar e Baixar desta lição, no grupo **Lição**. Veja [Gerenciando arquivos e mídia](./managing-files.md).

:::tip
Monte a sua lição a partir da perspectiva do voluntário. Percorra as seções e ações na ordem e pergunte a si mesmo se um voluntário de primeira viagem conseguiria acompanhar sem qualquer outra preparação.
:::

## Artigos Relacionados

- [Montando o conteúdo do local](./sections-roles-actions.md) -- Preencha um local com seções, funções e ações
- [Gerenciando arquivos e mídia](./managing-files.md) -- Envie os vídeos e materiais imprimíveis da lição
- [Gerenciando Estudos](./managing-studies.md) -- Organize as lições em grupos de estudo
- [Estatísticas](./statistics.md) -- Acompanhe como suas lições estão sendo usadas
