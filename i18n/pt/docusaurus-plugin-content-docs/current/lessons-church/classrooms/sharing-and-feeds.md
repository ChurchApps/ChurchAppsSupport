---
title: "Páginas da sala, feeds e grupos do B1"
sidebar_label: "Compartilhamento e feeds"
description: "Compartilhe as lições recentes ou próximas de uma sala do Lessons.church com pais e professores, vincule-a a grupos do B1 e obtenha a URL do feed para sinalização digital."
---

# Páginas da sala, feeds e grupos do B1

<div class="article-intro">

Cada sala de aula no portal do Lessons.church tem uma página pública, um feed de playlist e dois links opcionais para grupos do B1. Juntos, eles permitem que os pais vejam o que os filhos estudaram, que os professores vejam o que está por vir e que uma TV ou um player de sinalização mostre a lição agendada. Este guia cobre cada um deles e onde encontrar os links.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Configure pelo menos uma sala de aula](./setting-up-classrooms.md) no portal
- [Agende uma lição](./scheduling-lessons.md) para ela, para que as páginas e os feeds tenham o que mostrar

</div>

## Abrindo a caixa de assinatura

1. Faça login e acesse **Schedules** (a página **Classroom Management** do portal).
2. No quadro **Classrooms**, clique no ícone **Subscribe to feed** (RSS) ao lado de uma sala.
3. A caixa **Subscribe** abre acima do cronograma com três seções: **Display in Your Classroom**, **Use with Digital Signage** e **Share Your Current Lesson**. Clique em **Done** para fechá-la.

Cada link na caixa é específico da sala que você clicou.

## Exibir na sua sala de aula

A forma mais simples de reproduzir as lições agendadas em uma TV da sala é o aplicativo gratuito [FreePlay](https://freeplay.church). Pareie-o com a sua igreja e ele reproduz o que estiver no cronograma da sala. Veja a [documentação do FreePlay](/docs/freeplay/) para a configuração. Os líderes acompanham a lição no celular pelo app B1, descrito em [Ensinando pelo app B1](../presenting/b1-teacher-view.md).

## Usar com sinalização digital

Se você já usa um software de sinalização digital, a sala tem um feed de playlist que você pode apontar para ele:

1. Na caixa **Subscribe**, em **Use with Digital Signage**, clique com o botão direito em **this url** e copie o link. Ele tem a forma `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Adicione-o ao seu software de sinalização. A caixa traz um link para as instruções do SignPresenter para conectar um feed do Lessons.church; outros players que aceitam uma URL de playlist em JSON funcionam da mesma forma.

O feed sempre devolve a mídia da lição atualmente agendada para aquela sala; então você o configura uma vez e ele acompanha o seu cronograma.

## Compartilhe sua lição atual

Cada sala tem uma página pública em `https://lessons.church/classroom/CLASSROOM_ID`. Ninguém precisa entrar para abri-la.

- **Para pais e alunos** -- Compartilhe o link **this page** (o primeiro link em **Share Your Current Lesson**). Ela tem como título o nome da sala seguido de **Lesson** e lista as lições mais recentes, até quatro, da mais nova para a mais antiga. Cada item mostra a data, a imagem da lição, o nome, o título e a descrição; quando o currículo inclui conteúdo para levar para casa destinado aos pais, também mostra **Bottom line**, **Verse**, **Question** e qualquer nota opcional. Clicar em um item abre a lição completa.
- **Para professores** -- Compartilhe o segundo link, que acrescenta `?upcoming=1` ao endereço. Essa versão lista as próximas quatro lições agendadas, da mais próxima para a mais distante, para que os professores possam se preparar com antecedência.

:::tip
A página mostra o logotipo da sua igreja no topo quando ele foi enviado no B1 Admin. Siga o link **here** na caixa Subscribe (ele abre as configurações do B1 Admin) para enviar um.
:::

## Vinculando uma sala a grupos do B1

O formulário de edição da sala tem dois campos de grupo opcionais que conectam a sala ao app B1:

1. No quadro **Classrooms**, clique no ícone **Edit classroom** (lápis).
2. Escolha uma **Volunteer Team (optional)**. A lista mostra as equipes da sua igreja no B1. Os membros dessa equipe têm acesso às próximas lições da sala no app B1.
3. Escolha um **Parent/Student Group (optional)**. A lista mostra os grupos padrão da sua igreja. Os membros desse grupo têm acesso às lições recentes no app B1.
4. Clique em **Save**.

Deixe qualquer um dos campos em **None** se você não o usa. Veja [Ensinando pelo app B1](../presenting/b1-teacher-view.md) para o que os membros da equipe veem.

:::info
As igrejas que agendam lições pelos planos de culto do B1 Admin veem o conteúdo para levar para casa destinado aos pais na página do grupo, no B1. A página da sala descrita aqui é para igrejas que agendam no portal do Lessons.church.
:::

## Artigos relacionados

- [Configurar as salas de aula](./setting-up-classrooms.md) -- Criar e editar salas de aula
- [Agendando lições](./scheduling-lessons.md) -- Colocar lições no calendário da sala
- [Ensinando pelo app B1](../presenting/b1-teacher-view.md) -- Como os voluntários abrem as lições no celular
- [Gerenciando lições](../admin/managing-lessons.md) -- Onde os administradores de conteúdo preenchem os campos para levar para casa destinados aos pais
