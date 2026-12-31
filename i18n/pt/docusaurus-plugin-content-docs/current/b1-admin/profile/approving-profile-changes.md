---
title: "Aprovando alterações de perfil"
description: "Revise e aprove as solicitações de alteração de perfil dos membros no B1 Admin e configure o Grupo de aprovação do diretório que as recebe."
---

# Aprovando alterações de perfil

<div class="article-intro">

Quando a sua igreja exige aprovação do administrador para atualizações de perfil, os membros enviam as alterações pelo B1 App, e essas solicitações aparecem como tarefas no B1 Admin. Este guia explica como revisá-las e aprová-las.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa ser membro do grupo designado como **Grupo de aprovação do diretório** em **Mobile &rarr; Portal do membro**
- Se nenhum grupo de aprovação tiver sido configurado, as alterações de perfil são aplicadas imediatamente, sem revisão, e os pais não podem enviar alterações dos filhos pelo aplicativo

</div>

## Onde encontrar as solicitações pendentes {#where-to-find-pending-requests}

Quando um membro envia uma alteração de perfil, ela aparece como uma tarefa atribuída ao seu grupo de aprovação. Você pode encontrá-la em dois lugares:

**No Painel (sua página inicial):**
1. Entre no B1 Admin -- o Painel é carregado automaticamente.
2. Na seção **Minhas tarefas**, clique em **Todas as tarefas**. (Minhas tarefas lista apenas as tarefas abertas atribuídas diretamente a você.)
3. Clique na aba **Atribuídas aos meus grupos**. As solicitações de alteração de perfil pendentes serão listadas ali.

**Em Serviço &rarr; Meu trabalho:**
1. Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo do B1 Admin) e expanda **Serviço**.
2. Clique em **Meu trabalho**.
3. Clique na aba **Atribuídas aos meus grupos**, em Tarefas.

## Notificação quando uma solicitação chega {#request-notification}

Quando um membro envia uma alteração de perfil, cada membro do Grupo de Aprovação do Diretório (exceto quem enviou) recebe imediatamente uma notificação no B1 e um e-mail, a menos que as suas [preferências de notificação](../../b1-church/getting-started/notification-preferences.md) desativem esse e-mail. Ambos dizem "Uma solicitação de alteração de perfil está aguardando a sua revisão." e o link **Ver detalhes** no e-mail abre a tarefa no B1 Admin.

Os revisores recebem uma notificação cada vez que o membro salva, mesmo que o salvamento contenha várias alterações. Se o membro já tiver uma solicitação de alteração de perfil sobre si mesmo aguardando revisão, nenhuma nova notificação é enviada; a nova solicitação ainda aparece na lista de tarefas.

## Revisando e aprovando uma solicitação {#reviewing-and-approving-a-request}

1. Clique na tarefa de alteração de perfil para abri-la. O título é *Alterações de perfil de* seguido do nome da pessoa.
2. Em **Alterações solicitadas**, você verá cada campo que o membro deseja atualizar, junto com o novo valor enviado. Se alguém que não é a pessoa alterada enviou a solicitação, uma linha acima da lista diz **Enviado por** *solicitante* **para** *pessoa* (por exemplo, "Enviado por Jane Smith para Emma Smith").
3. Revise as alterações.
4. Clique em **Aplicar** para aprovar e salvar as alterações no perfil dele.

Uma solicitação para incluir um familiar mostra o título, o nome, a função no domicílio e o celular da nova pessoa em uma única linha (por exemplo, *Sr. João Silva · Filho · 555-0100*), junto com o e-mail e a foto fornecidos pelo membro, se houver. Ao aplicá-la, a pessoa é criada no domicílio do membro com esses dados, incluindo o e-mail e a foto.

Uma solicitação pode incluir o nome, a foto, a data de nascimento, a data de aniversário de casamento, o e-mail, o endereço e o telefone residencial, celular ou comercial da pessoa. Alguns tipos de alteração aparecem de forma diferente na lista:

- **Nova foto** mostra a imagem enviada. Ao aplicá-la, a foto da pessoa é substituída.
- **Remover foto** aparece quando o membro tocou em **Remover foto** no aplicativo. Ao aplicá-la, a foto é retirada, e o registro dela mostra a imagem padrão.
- **Aniversário de casamento** mostra a nova data. Ao aplicá-la, a data é salva no registro da pessoa.
- **Os campos personalizados da sua igreja** aparecem com os próprios nomes quando a igreja [permite que os membros os alterem](../settings/custom-fields.md#showing-a-field-to-members). Uma lista de opções é separada por vírgulas, e um campo de sim/não mostra *Sim* ou *Não*. Para aplicar essas alterações, você precisa de permissão para editar pessoas. Se um campo personalizado não puder ser salvo, uma mensagem informa o motivo, nada na solicitação é aplicado e a tarefa permanece aberta.

A tarefa é fechada automaticamente assim que as alterações forem aplicadas.

## Solicitações de pais para filhos {#requests-for-a-child}

Um pai ou uma mãe pode pedir alterações no perfil do filho pelo B1 App (veja [Editando o perfil de um filho](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Essas solicitações sempre vão para o seu Grupo de aprovação do diretório para revisão; nunca são salvas diretamente. O título da tarefa é *Alterações de perfil de* o nome da criança *(enviado por* o nome do pai ou da mãe*)*, e o painel **Alterações solicitadas** mostra **Enviado por** *pai ou mãe* **para** *filho*. Ao aplicar a solicitação, o registro da criança é atualizado.

O B1 só aceita essas solicitações quando:

- quem as envia é o **Responsável** ou o **Cônjuge** do domicílio (e não é conhecido como menor de 18 anos),
- a pessoa alterada está no mesmo domicílio com a função **Filho** (e não é conhecida como tendo 18 anos ou mais), e
- sua igreja tem um Grupo de aprovação do diretório configurado.

Pais podem alterar desta forma a foto, o nome e os dados de contato do filho, mas não podem incluir familiares pelo perfil de um filho. Para permitir que um pai ou mãe edite o perfil de um filho, verifique se as funções no domicílio estão corretas no [painel do domicílio](../people/adding-people.md#managing-households).

## Configurando o grupo de aprovação {#setting-up-the-approval-group}

Se a sua igreja quiser que as alterações de perfil exijam aprovação, é preciso configurar antes um Grupo de aprovação do diretório.

1. Abra o menu Jump e expanda **Mobile**.
2. Clique em **Portal do membro** (a página "Configurações do portal").
3. Em **Grupo de aprovação do diretório**, selecione o grupo cujos membros devem revisar as solicitações de alteração de perfil.
4. Clique em **Salvar**.

Qualquer membro desse grupo verá as solicitações de alteração de perfil recebidas em **Atribuídas aos meus grupos** no seu Painel, e é notificado quando uma chega (veja [Notificação quando uma solicitação chega](#request-notification)).

O mesmo Grupo de aprovação do diretório também revisa as **solicitações de exclusão de conta** -- veja [Revisando solicitações de exclusão de conta](./account-deletion.md).

:::tip
Certifique-se de que os aprovadores sejam de fato membros do grupo configurado -- somente os membros do grupo verão as solicitações.
:::

## Artigos relacionados {#related-articles}

- [Gerenciando seu perfil](./managing-profile.md) -- edite as configurações da sua própria conta
- [Revisando solicitações de exclusão de conta](./account-deletion.md) -- o mesmo fluxo de revisão pelo grupo de aprovação, para exclusão de contas
- [Editando seu perfil](../../b1-church/getting-started/editing-your-profile.md) -- o que os membros veem ao enviar uma alteração de perfil
