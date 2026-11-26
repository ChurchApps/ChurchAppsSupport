---
title: "Ferramentas do formato Open Lesson"
description: "Use os construtores OLF e OLL do Lessons.church para escrever, enviar, visualizar, imprimir e baixar feeds de local no formato Open Lesson e catálogos Open Lesson List."
---

# Ferramentas do formato Open Lesson

<div class="article-intro">

O Lessons.church inclui duas ferramentas no navegador para trabalhar com o formato Open Lesson sem escrever JSON à mão. O **Construtor de Open Lesson Format** edita um único feed de local (as seções e ações de uma lição), e o **Construtor de Open Lesson List** edita um catálogo de provedor com programas, estudos, lições e links de locais. As igrejas também chegam ao construtor OLF quando clicam em **Visualizar / Imprimir** em uma programação ou em **Exportar para OLF** em uma lição.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Leia a especificação do [Open Lesson Format](./open-lesson-format.md) para se familiarizar com os nomes dos campos
- Entre no Lessons.church; as ferramentas ficam em `lessons.church/tools/olf` e `lessons.church/tools/oll`

</div>

## Construtor de Open Lesson Format

Abra `https://lessons.church/tools/olf`. A página tem três caixas.

### Detalhes do local

Informe os campos de cabeçalho do feed: **Nome do programa**, **Nome do estudo**, **Nome da lição**, **Imagem da lição** (uma URL), **Descrição da lição** (markdown) e **Nome do local**.

### Seções

1. Clique em **+ Seção**, informe um **Nome** e clique em **Salvar**.
2. Na linha da seção, clique em **+ Ação**. No formulário da ação:
   - Escolha o **Tipo de ação**: **Dizer**, **Fazer**, **Reproduzir** ou **Nota**.
   - Opcionalmente, informe um **Função (opcional)**, como "Líder". O feed registra a função na primeira ação em que ela muda.
   - Para Dizer, Fazer e Nota, escreva o conteúdo no editor de markdown. Para Reproduzir, informe um **Nome de exibição** e adicione arquivos.
   - Para ações de Reproduzir, clique em **Adicionar arquivo** e preencha **Nome**, **URL** (o link direto do arquivo) e, em **Detalhes do vídeo**, a **Miniatura** opcional, a **URL de transmissão** (um link do Vimeo ou YouTube para reproduzir no navegador), **Repetir vídeo** e **Segundos** (a duração, oculta quando há repetição). Salve o arquivo e repita para uma apresentação de slides.
3. Clique em **Salvar** na ação. Ela aparece sob a seção com o tipo, a prévia do conteúdo e a quantidade de arquivos.
4. Use as setas para cima e para baixo para reordenar seções e ações. Clique no nome de uma seção ou ação para editá-la ou excluí-la.

### Arquivo OLF

- **Enviar** -- Carrega um feed `.json` existente do seu computador no construtor.
- **Baixar** -- Salva o feed atual como `olf.json`.
- **Visualização de impressão** -- Abre a mesma caixa de impressão que as igrejas usam, com os formatos **Lessons.church**, **Código de cores** e **Roteiro**.
- **Reproduzir mídia** -- Executa os arquivos de todas as ações de Reproduzir no Modo Apresentador para verificar se as URLs funcionam.

O JSON do feed atual é mostrado abaixo dos botões e é atualizado conforme você edita.

### Carregando um feed por URL

Acrescente `?feedUrl=` seguido de uma URL de feed codificada para abrir diretamente um feed hospedado, por exemplo `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. É isso que fazem o item **Exportar para OLF** do menu **Compartilhar** de uma lição e o botão **Visualizar / Imprimir** de uma programação. Editar o feed carregado não altera a origem; baixe-o para guardar suas alterações.

## Construtor de Open Lesson List

Abra `https://lessons.church/tools/oll` para montar o catálogo que um provedor externo publica na sua URL de API.

1. Clique em **+ Programa** e informe o **ID**, o **Nome**, a **Imagem** e a **Descrição** (markdown). Os IDs devem ser únicos dentro do seu catálogo e estáveis ao longo do tempo, porque as programações das igrejas os armazenam.
2. Na linha do programa, clique em **+ Estudo** e preencha os mesmos quatro campos.
3. Na linha do estudo, clique em **+ Lição**. Além de **ID**, **Nome**, **Imagem** e **Descrição**, uma lição tem os campos **Levar para casa para os pais**: **Ideia central**, **Versículo**, **Pergunta** e **Observação opcional** (markdown). Deixe-os vazios se não tiver nada para os pais.
4. Na linha da lição, clique em **+ Local** e informe o **ID**, o **Nome** e a **URL da API** do local, o endereço que devolve o feed OLF desse local.
5. Reordene qualquer nível com as setas; clique em um nome para editá-lo ou excluí-lo.
6. Em **Arquivo OLL**, clique em **Baixar** para salvar `lessons.json`, ou em **Enviar** para continuar editando um catálogo salvo. `?feedUrl=` também funciona aqui.

Hospede o arquivo baixado em uma URL pública e informe essa URL às igrejas como a **URL da API** do provedor (veja [Provedores terceiros](./third-party-providers.md)).

:::warning
As duas ferramentas funcionam inteiramente no seu navegador. Nada é salvo no Lessons.church; recarregar a página descarta o trabalho não salvo, então baixe com frequência.
:::

## Artigos Relacionados

- [Open Lesson Format](./open-lesson-format.md) -- Especificação campo a campo
- [Provedores terceiros](./third-party-providers.md) -- Como uma igreja adiciona o seu catálogo
- [Guias para voluntários](../presenting/volunteer-guides.md) -- Os formatos de impressão na Visualização de impressão
