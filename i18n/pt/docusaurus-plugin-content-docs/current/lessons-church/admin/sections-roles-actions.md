---
title: "Montando o Conteúdo do Local"
description: "Adicione seções, funções e ações Dizer, Fazer, Tocar, Baixar, Nota ou Complemento a um local do Lessons.church, copie seções entre locais e anexe mídia às ações Tocar."
---

# Montando o Conteúdo do Local

<div class="article-intro">

Um local é uma versão de uma lição para uma faixa etária, e o seu conteúdo é uma árvore de seções, funções e ações. Esta página é onde você escreve a lição de fato: o que o líder diz, o que as crianças fazem, qual vídeo toca. Ela abre pela aba **Locais** de uma lição em **Gerenciamento de programas**.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Crie a lição](./managing-lessons.md) e adicione pelo menos um local a ela
- Envie antes, na aba **Arquivos**, os vídeos, slides ou materiais para impressão que a lição vai usar, para que estejam disponíveis na escolha ao adicionar ações Tocar (veja [Gerenciando arquivos e mídia](./managing-files.md))

</div>

## Abrindo a Página do Local

1. Em **Administração**, selecione o programa, clique no estudo e clique na lição para abrir o painel dela.
2. Clique na aba **Locais** e clique no nome do local.
3. O título da página mostra a lição e o local (por exemplo, "Lição 1: Infantil"). A caixa **Estrutura da lição** lista as seções, com as funções recuadas abaixo delas e as ações de cada função abaixo dessas.

Clique em qualquer seção, função ou ação para abrir o formulário de edição acima da árvore.

## Como as Peças se Encaixam

- **Seção** -- Um bloco do tempo da aula, como "Boas-vindas", "Louvor", "História bíblica" ou "Grupo pequeno". As seções aparecem como cartões na página da lição e como abas no aplicativo B1.
- **Função** -- Quem atua dentro de uma seção, como "Líder", "Anfitrião" ou "Líder do grupo pequeno". As funções agrupam as ações abaixo delas e definem a ordem delas. Os nomes das funções não são impressos na página pública da lição nem no aplicativo B1; as igrejas os veem na página **Personalizar lição**, onde podem remover de uma vez todas as ações de uma função. Quando isso importar, deixe claro nas primeiras palavras de uma ação Dizer ou Fazer quem age.
- **Ação** -- Uma instrução. O seu **Tipo de ação** controla como ela é exibida e se carrega mídia.

Cada nível tem um número de **Ordem**. Números menores vêm primeiro. Itens novos recebem o próximo número automaticamente.

## Adicionando uma Seção

1. Clique no botão **+** no cabeçalho da página e escolha **Criar nova seção**.
2. Preencha o formulário **Criar seção**:
   - **Ordem** -- Posição entre as seções do local.
   - **Nome da seção** -- Obrigatório. Mantenha-o curto; ele vira o rótulo de uma aba nos celulares.
   - **Materiais necessários** -- Opcional. Exibido como **Materiais:** abaixo do nome da seção, para que os voluntários reúnam os suprimentos.
3. Clique em **Salvar**. Um formulário **Criar função** abre logo em seguida para a nova seção.

Para editar uma seção depois, clique no nome dela na árvore. O formulário de edição tem os mesmos campos, além de um botão de exclusão (lixeira).

## Copiando uma Seção de Outro Local

Se o local da pré-escola precisa do mesmo bloco "Louvor" do local infantil, copie-o em vez de digitar de novo.

1. Clique no botão **+** do cabeçalho e escolha **Copiar seção existente**.
2. Em **Copiar seção de**, escolha o **Local** de origem (outro local desta lição) e a **Seção** a copiar.
3. Clique em **Copiar seção**. A seção, suas funções e suas ações são duplicadas neste local.

## Adicionando uma Função

1. Clique no ícone **Adicionar função** (+) em uma linha de seção, ou salve uma nova seção.
2. Informe a **Ordem** e o **Nome da função** (por exemplo, "Líder").
3. Clique em **Salvar**. Um formulário **Criar ação** abre para a nova função.

As funções são por seção. Uma lição que tem um "Líder" em cada seção tem uma função Líder em cada uma delas.

## Adicionando Ações

1. Clique no ícone **Adicionar ação** (+) em uma linha de função.
2. Escolha o **Tipo de ação**:

   | Tipo | O que o voluntário vê | Conteúdo |
   |---|---|---|
   | **Dizer** | Um roteiro em estilo de balão de fala para ler ou parafrasear | Texto em markdown |
   | **Fazer** | Uma instrução ou atividade | Texto em markdown |
   | **Nota** | Contexto ou um lembrete, não lido em voz alta | Texto em markdown |
   | **Tocar** | Um item de mídia clicável que abre um vídeo ou slide, e um slide no Modo apresentador | Um arquivo escolhido em **Recurso** |
   | **Baixar** | Nada dentro da seção; o pacote que contém o arquivo é oferecido na lista **Downloads** do local | Um arquivo escolhido em **Recurso** |
   | **Complemento** | Funciona como uma ação Tocar | Um item da biblioteca compartilhada de [Complementos](./managing-add-ons.md) |

3. Para **Dizer**, **Fazer** e **Nota**, digite o conteúdo no editor de markdown. O conteúdo é obrigatório.
4. Para **Tocar** e **Baixar**, escolha um **Recurso**. A lista é agrupada em **Lição**, **Estudo** e **Programa** e inclui tanto os recursos enviados quanto os vídeos externos (Vimeo). Se o recurso tiver ativos (slides individuais), aparece uma lista **Ativo**; escolha um slide ou deixe em **Todos** para tocar todos os ativos em ordem. O texto de exibição da ação é preenchido com o nome do recurso; você pode alterá-lo.
5. Para **Complemento**, escolha o **Complemento**. O nome dele vira o texto de exibição.
6. Clique em **Salvar**. Outro formulário **Criar ação** abre para que você continue adicionando à mesma função; clique em **Cancelar** quando terminar.

:::tip
O Lessons.church converte as ações para tipos em minúsculas (`say`, `do`, `note`, `play`) no feed público, e as ações Complemento viram `play`. As ações Baixar não aparecem na seção de forma alguma; elas apenas alimentam a lista de Downloads.
:::

## Reordenando e Excluindo

- Altere o campo **Ordem** de qualquer item e salve para movê-lo. Os números não precisam ser consecutivos.
- Abra um item e clique no botão de exclusão (lixeira) para removê-lo. Excluir uma seção remove suas funções e ações.

## Publicando as Alterações

As páginas públicas das lições ficam em cache. Depois de editar, clique em **Limpar cache** no cabeçalho da página para que a mudança apareça imediatamente no lessons.church. Salvar um item também limpa o cache automaticamente.

## Artigos Relacionados

- [Gerenciando Lições](./managing-lessons.md) -- Detalhes da lição e locais
- [Gerenciando arquivos e mídia](./managing-files.md) -- Envie os arquivos que as ações Tocar e Baixar usam
- [Gerenciando complementos](./managing-add-ons.md) -- Músicas de louvor e jogos compartilhados para as ações Complemento
- [Visualizando Lições](../browsing/viewing-lessons.md) -- Como o local pronto aparece para uma igreja
