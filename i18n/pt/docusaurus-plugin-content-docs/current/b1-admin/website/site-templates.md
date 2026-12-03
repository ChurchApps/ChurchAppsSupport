---
title: "Modelos de site e páginas com IA"
description: "Monte um site de igreja no B1 rapidamente: crie um conjunto de páginas a partir de um modelo de site, ou descreva uma página e deixe a IA rascunhar as seções para você editar."
---

# Modelos de site e páginas com IA

<div class="article-intro">

Você não precisa começar cada página a partir de uma seção em branco. Um **modelo de site** cria um site inicial completo -- várias páginas com seções prontas e links de navegação correspondentes -- em um único passo. O tipo de página **IA** rascunha uma página a partir de uma breve descrição do que você quer, usando o que o B1 já sabe sobre a sua igreja. Os dois geram páginas normais, que você depois finaliza no [editor de páginas](./page-editor.md).

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Editar conteúdo** (content.edit)
- Preencha o nome e o endereço da sua igreja em [Configurações da igreja](../settings/church-settings.md) -- os modelos e a IA os usam nas páginas que criam
- Se a sua igreja tiver mais de um site, escolha primeiro o site certo no seletor de sites; as páginas são criadas no site selecionado

</div>

## Começando a partir de um modelo de site {#site-templates}

1. Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Site** e clique em **Páginas**.
2. Clique em **Começar a partir de um modelo** (ao lado de **Adicionar página**). A caixa **Começar a partir de um modelo** lista cada modelo com uma pequena prévia da página inicial nas cores do modelo, uma descrição de uma linha e quantas páginas ele cria.
3. Clique em um modelo para abrir a sua visão de detalhes. Ela mostra uma prévia de cada página que será criada. Uma página que você já tenha no mesmo caminho (por exemplo, um `/about` existente) é marcada como **Já existe**, e aparece a nota *Páginas que você já tem não são alteradas.* Abaixo das prévias, *Estes links serão adicionados ao seu menu de navegação.* lista os links de navegação que são novos para o seu site.
4. Clique em **Criar site**. A caixa mostra **Criando Início...**, **Criando Sobre nós...** e assim por diante enquanto trabalha; clique em **Voltar** para escolher outro modelo ou em **Cancelar** para sair sem criar nada.
5. Quando terminar, a primeira página criada abre na sua tela de prévia. Clique em **Editar conteúdo** para começar a substituir o texto e as imagens de exemplo.

### O que cada modelo cria

Cada modelo monta as suas páginas a partir da mesma biblioteca de [modelos de seção](./page-editor.md#adding-a-section) (destaque, boas-vindas, horários de culto, onde nos encontrar, conheça a equipe e assim por diante), organizados de forma diferente e com um esquema de cores diferente. Os links de navegação marcados como "apenas link" apontam para as páginas internas do B1 e não criam uma página personalizada.

| Modelo | Descrição | Páginas criadas | Links de navegação |
|---|---|---|---|
| **Clássico** | Tipografia serifada tradicional e uma paleta azul-marinho profunda. | Início, Sobre nós, Planeje sua visita | Início, Sobre, Visite, Pregações (apenas link), Contribua (apenas link) |
| **Simples** | Páginas limpas e sem excesso de elementos, que carregam rápido. | Início, Sobre nós | Início, Sobre, Contribua (apenas link) |
| **Moderno** | Cartões arredondados e uma paleta índigo vibrante. | Início, Sobre nós, Conecte-se | Início, Sobre, Conecte-se, Pregações (apenas link), Contribua (apenas link) |
| **Focado em visitantes** | Construído em torno do planejamento de uma primeira visita. | Início, Planeje sua visita, Sobre nós | Início, Visite, Sobre, Pregações (apenas link), Contribua (apenas link) |
| **Comunidade** | Tons quentes de verde, com os grupos em destaque. | Início, Conecte-se, Sobre nós, Planeje sua visita | Início, Conecte-se, Sobre, Visite, Contribua (apenas link) |
| **Mídia em primeiro lugar** | Ousado e escuro, construído em torno de pregações e transmissões. | Início, Sobre nós | Início, Sobre, Pregações, Ao vivo, Contribua (os três apenas link) |
| **Herança** | Tons neutros quentes e tipografia clássica para uma igreja consolidada. | Início, Sobre nós | Início, Sobre, Pregações (apenas link), Contribua (apenas link) |

As páginas são criadas em `/`, `/about`, `/visit` e `/connect`. As entradas apenas de link apontam para `/sermons`, `/donate` e `/stream`, que o B1 gera a partir da sua [biblioteca de pregações](../sermons/managing-sermons.md), das [doações online](../donations/online-giving-setup.md) e da sua [transmissão ao vivo](../sermons/live-streaming.md).

:::info
Um modelo aplica as suas cores e fontes somente a um site que nunca teve uma paleta de cores salva. Depois que você salva a sua própria paleta em [Aparência](./appearance.md), aplicar um modelo deixa as suas cores e fontes intactas. Os modelos nunca sobrescrevem páginas que você já tem, e um link de navegação é ignorado quando você já tem um com o mesmo caminho ou o mesmo texto.
:::

:::tip
Os modelos são um ponto de partida, não um compromisso. Depois de aplicar um, você pode adicionar, remover e reordenar seções, [trocar o layout de uma seção](./page-editor.md#switching-a-sections-layout) e alterar todas as cores e fontes.
:::

## Gerando uma página com IA {#ai}

O tipo de página **IA** escreve um primeiro rascunho de uma página -- as suas seções, títulos, textos e fotos -- a partir de uma descrição que você digita.

1. Na tela **Páginas**, clique em **Adicionar página**.
2. Em **Tipo de página**, clique em **IA**.
3. Informe o **Título da página**. O caminho da página é criado a partir do título, como em qualquer outra página.
4. Na caixa de descrição, descreva a página que você quer. O texto diz: *Descreva a página que você quer. Detalhes reais (datas, horários, nomes, para quem é) melhoram o resultado. O que você deixar de fora será preenchido com um palpite razoável para você editar.* A descrição precisa ter pelo menos 10 caracteres. A caixa oferece três exemplos:
   - *Crie uma página inicial acolhedora com o nome da nossa igreja, a declaração de missão, os horários de culto e um botão de doação*
   - *Monte uma página de ministérios mostrando nosso grupo de jovens, equipe de louvor e alcance comunitário, com fotos*
   - *Faça uma página de contato com um mapa da nossa localização, telefone, formulário de e-mail e links das redes sociais*
5. Clique em **Salvar**. Uma barra de progresso passa por **Reunindo informações da igreja...**, **Planejando a estrutura da sua página...**, **Gerando 5 seções...** (com o número de seções planejadas), **Criando seções e elementos da página...** e **Abrindo a sua nova página...** enquanto a página é planejada e escrita.
6. A nova página abre na sua tela de prévia. Clique em **Editar conteúdo** para revisar cada seção, corrigir o que a IA supôs e substituir as fotos de banco de imagens pelas suas.

### O que a IA usa

Junto com a sua descrição, o gerador recebe o nome e o endereço da sua igreja, a paleta de cores do seu site, os seus horários de culto e grupos quando você os configurou, e se as fotos devem ser buscadas. Ele planeja primeiro o layout da página, depois escreve cada seção, e preenche lacunas que não pode conhecer (o nome de um pastor, uma data) com um valor plausível que você deve conferir e editar.

Se o seu site ainda não tem páginas quando você gera uma, a IA também escolhe uma paleta inicial e um par de fontes para o site e os salva em [Aparência](./appearance.md). Um site que já tem páginas mantém o visual atual.

### Se a geração falhar

A caixa mostra o problema acima da caixa de descrição -- por exemplo *Informe uma descrição detalhada (pelo menos 10 caracteres).*, *Falha ao gerar o esboço da página* ou *Todas as seções falharam ao gerar. Tente novamente.* Nada é criado quando a geração falha; ajuste a descrição e clique em **Salvar** novamente.

:::warning
Leia com atenção uma página rascunhada pela IA antes de publicá-la. Ela é escrita para soar acabada, então um detalhe supostamente correto (um horário, um nome, um telefone) pode parecer certo sem estar. Use **Configurações da página** para adicionar uma [meta descrição](./managing-pages.md#page-settings) quando o conteúdo estiver final.
:::

## Artigos relacionados

- [Gerenciando páginas](./managing-pages.md) -- Configurações da página, navegação e os outros tipos de página
- [Usando o editor de páginas](./page-editor.md) -- Finalize as páginas que um modelo ou a IA criou
- [Aparência](./appearance.md) -- Altere as cores e fontes que um modelo definiu
- [Referência de elementos](./element-reference.md) -- Configurações de cada elemento que as seções geradas contêm
