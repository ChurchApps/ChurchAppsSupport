---
title: "Acesso e Permissões de Formulários"
description: "Entenda quem pode criar, gerenciar, preencher e ler cada formulário no B1 Admin: permissões de formulários para toda a igreja, membros por formulário, acesso Público e Restrito, datas de disponibilidade e líderes de grupos vinculados."
---

# Acesso e Permissões de Formulários

<div class="article-intro">

O acesso aos formulários funciona em dois níveis. As permissões para toda a igreja, dadas a uma função, decidem quem pode abrir a página de Formulários e gerenciar formulários em geral, enquanto cada formulário Independente também pode ter seus próprios **Membros do formulário**, com acesso **Administrador** ou **Somente visualização** apenas àquele formulário. Além disso, o **Acesso ao formulário** e as datas de disponibilidade de um formulário controlam quem pode preenchê-lo. Esta página reúne essas regras para que você dê a cada pessoa exatamente o acesso de que ela precisa.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- As permissões são concedidas às funções em **Configurações > Funções**. Veja [Configurando permissões](../settings/roles-permissions.md#configuring-permissions).
- O acesso por formulário é definido na aba **Membros do formulário** de um formulário Independente. Veja [Gerenciando membros do formulário](./creating-forms.md#managing-form-members).

</div>

## Permissões para toda a igreja

Duas permissões na seção **Formulários e Planos** de uma função controlam os formulários de toda a igreja:

- **Administrador de formulários** -- Controle total de todos os formulários, de Pessoas e Independentes: criar, editar configurações, montar perguntas, gerenciar membros do formulário, ler e exportar respostas, duplicar, arquivar, restaurar e excluir. Os administradores de formulários também veem todos os formulários arquivados e a seção **Formulários vinculados** na [página de um grupo](../groups/group-page.md#linked-forms).
- **Editar Formulários** -- Controle total dos formulários de **Pessoas** (os preenchidos a partir do cadastro de uma pessoa) e a capacidade de adicionar novos formulários. Nos formulários Independentes, quem tem **Editar Formulários** vê e gerencia apenas os formulários aos quais foi adicionado como [membro do formulário](#per-form-members); os demais formulários Independentes não aparecem na lista dessa pessoa.

Para abrir a página de Formulários, a pessoa precisa de uma dessas duas permissões. Quem não tem nenhuma vê uma mensagem de permissão no lugar da lista, mesmo que seja membro de um formulário.

:::tip
Ao adicionar um membro da equipe ou voluntário como membro de um formulário, dê também à função dele **Editar Formulários**, para que ele consiga chegar à página de Formulários e encontrar o formulário. Sem isso, ele só consegue abrir o formulário pelo link direto.
:::

## Membros por formulário {#per-form-members}

Os formulários Independentes têm uma aba **Membros do formulário**, onde você dá a pessoas específicas acesso àquele único formulário. Cada membro tem um de dois papéis:

- **Administrador** -- Pode fazer tudo o que um administrador de formulários pode fazer nesse formulário: editar suas configurações (**Editar formulário**), adicionar e reordenar perguntas, gerenciar os membros, ler, exportar e imprimir respostas, e duplicar ou arquivar o formulário.
- **Somente visualização** -- Pode ler, exportar e imprimir as respostas do formulário na aba **Respostas do formulário**, e nada mais. Novos membros começam como **Somente visualização**.

Cada membro também tem uma chave **Notificação por e-mail**. Quando ela está ativada, essa pessoa recebe um e-mail toda vez que o formulário é enviado, o que é útil para um cartão de visitante ou um formulário de pedido de oração.

Os formulários de Pessoas não têm a aba **Membros do formulário**; o acesso a eles vem somente das permissões para toda a igreja, descritas acima.

## O que cada pessoa vê {#what-each-person-sees}

A página de um formulário mostra até três abas, dependendo de como você obteve o acesso:

| Aba ou ação | Administrador de formulários | Editar Formulários (formulários de Pessoas) | Membro do formulário: Administrador | Membro do formulário: Somente visualização |
|---------------|------------|---------------------------|--------------------|------------------------|
| Aba **Perguntas** | Sim | Sim | Sim | Não |
| Aba **Membros do formulário** (somente Independentes) | Sim | -- | Sim | Não |
| Aba **Respostas do formulário** | Sim | Não (leia as respostas de uma pessoa no cadastro dela) | Sim | Sim |
| Configurações de **Editar formulário**, **Editar**, **Duplicar**, **Arquivar**, **Restaurar** | Sim | Sim | Sim | Não |
| **Imprimir** um formulário em branco e mostrar o **QR Code** | Sim | Sim | Sim | Sim |

Quando só uma aba está disponível, a barra de abas fica oculta e essa aba aparece sozinha. Veja [A página de Formulários](./index.md#the-forms-page) para as ações da lista e [Gerenciando respostas](./managing-submissions.md) para a aba de respostas.

:::info
Quem tem **Editar Formulários**, mas não **Administrador de formulários**, não recebe a aba **Respostas do formulário** nos formulários de Pessoas. Essa pessoa lê as respostas de cada pessoa na seção **Formulários** do cadastro dela. Veja [Trabalhando com formulários](../people/adding-people.md#working-with-forms).
:::

## Líderes de um grupo vinculado

Quando um formulário Independente é [vinculado a um grupo](./creating-forms.md#linking-a-form-to-a-group), os líderes do grupo podem ler e imprimir as respostas dele na página do grupo no B1.church, sem serem membros do formulário e sem terem nenhuma permissão de formulário. No B1 Admin, eles veem o formulário na seção **Formulários vinculados** do grupo, mas não conseguem abri-lo nem alterá-lo, a menos que também tenham uma das permissões acima. Líderes nunca podem editar um formulário vinculado; para que um líder gerencie o próprio formulário, adicione-o como membro **Administrador** do formulário.

## Quem pode preencher um formulário {#who-can-fill-in-a-form}

Quem pode enviar um formulário é uma questão separada de quem o gerencia:

- Os **formulários de Pessoas** são preenchidos a partir do cadastro de uma pessoa no B1 Admin, pela equipe. Eles não têm link público.
- Os **formulários Independentes** têm um endereço público. A configuração **Acesso ao formulário** decide quem pode abri-lo:
  - **Público** -- Qualquer pessoa com o link, conectada ou não. Quem paga em um formulário público sem entrar precisa passar pela verificação **Não sou um robô**.
  - **Restrito** -- A pessoa precisa entrar primeiro no site B1.church da sua igreja. Membros conectados da sua igreja podem enviar; também pode enviar quem tem acesso para gerenciar o formulário.
- **Definir período de disponibilidade do formulário** -- Com **Sim** e uma **Data de início da disponibilidade** e uma **Data de término da disponibilidade**, o formulário só aceita envios entre essas datas (a data final conta por inteiro). Fora delas, ele está fechado: a página pública não aceita envios e a página do grupo mostra o formulário como **Encerrado**. Quem pode gerenciar o formulário ainda pode enviá-lo enquanto ele está fechado, por exemplo para registrar uma inscrição atrasada feita em papel. Formulários arquivados desaparecem das páginas dos grupos.
- Formulários incorporados no seu site com o elemento **Formulário** seguem as mesmas regras de acesso e disponibilidade do endereço público.

Veja [Configurando as propriedades do formulário](./creating-forms.md#configuring-form-properties) para saber onde essas configurações ficam.

## Artigos relacionados

- [Criando formulários](./creating-forms.md) -- monte formulários, vincule-os a grupos e gerencie os membros do formulário
- [Gerenciando respostas](./managing-submissions.md) -- leia, exporte e redistribua respostas
- [Funções e permissões](../settings/roles-permissions.md) -- conceda **Administrador de formulários** e **Editar Formulários** às funções
