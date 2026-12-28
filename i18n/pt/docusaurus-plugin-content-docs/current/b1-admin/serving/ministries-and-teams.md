---
title: "Ministérios, equipes e tipos de plano"
description: "Configure a área Servindo no B1 Admin: crie ministérios, adicione equipes de serviço e líderes, crie e edite tipos de plano e vincule provedores de conteúdo antes de montar o seu primeiro plano."
---

# Ministérios, equipes e tipos de plano

<div class="article-intro">

Tudo em Servindo depende de três blocos. Um **ministério** é um departamento, como Louvor ou Crianças; ele é dono dos seus tipos de plano, equipes e provedores de conteúdo. Uma **equipe de serviço** é um grupo de voluntários dentro de um ministério, de onde as posições podem ser preenchidas. Um **tipo de plano** é um tipo recorrente de culto dentro de um ministério, como "Domingo 9h" ou "Infantil", e contém os próprios planos. Configure isso uma vez e cada plano semanal se apoiará nessa estrutura.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Adicione os seus voluntários no [cadastro de pessoas](../people/adding-people.md)
- Para criar ministérios e equipes, você precisa da permissão **Editar grupos** (veja [Funções e permissões](../settings/roles-permissions.md)); ministérios e equipes são grupos nos bastidores
- Para criar tipos de plano, você precisa da permissão **Editar Planos** ou ser líder do ministério

</div>

## A Página de Servindo

Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin), expanda **Servindo** e clique em **Planos**. A página é organizada por ministério:

- Os seus ministérios aparecem como abas no topo. Clique em uma aba para trabalhar naquele ministério; o nome dela vira o título da página.
- Se você for administrador, a chave **Meus** / **Todos** decide quais abas você vê. **Meus** mostra os ministérios dos quais você faz parte, além de qualquer ministério sem membros ainda; **Todos** mostra todos os ministérios. Se você escolher um ministério do qual não é membro e voltar para **Meus**, a página informa: *"Seus ministérios estão ocultos porque você não é membro. Escolha "Todos" acima para vê-los."*
- Quando a sua igreja tem mais de seis ministérios, aparece uma caixa **Buscar um ministério** para filtrar as abas pelo nome.
- O ministério selecionado mostra três cartões: **Tipos de plano** e **Equipes de serviço** lado a lado, e **Provedores de conteúdo** abaixo. O cartão **Provedores de conteúdo** só é exibido para pessoas com a permissão **Editar Planos**.

Membros da equipe que não são administradores veem apenas os ministérios dos quais fazem parte. Líderes de um ministério podem criar tipos de plano e planos e gerenciar a equipe de serviço dele sem a permissão Editar Planos. Os demais membros podem ver os planos, mas não alterá-los.

## Criando um Ministério

1. Na página Servindo, clique em **Adicionar ministério** no canto superior direito. O formulário **Novo ministério** abre abaixo das abas.
2. Informe um **Nome** (por exemplo, "Louvor" ou "Ministério Infantil").
3. Clique em **Adicionar**.

Você é adicionado como membro do novo ministério automaticamente, então ele aparece em **Meus** imediatamente. O botão **Adicionar ministério** só é exibido para quem tem a permissão **Editar grupos**.

### Editando um Ministério e os Seus Líderes

Clique em **Editar ministério** no topo da página Servindo para abrir a página de grupo do ministério. Um ministério é um grupo com a etiqueta *ministério*, então você o gerencia como qualquer outro grupo:

- Adicione ou remova a equipe e os voluntários que fazem parte dele em **Membros** (veja [Membros do grupo](../groups/group-members.md)). Os membros de um ministério podem ver os planos dele no B1 Admin, e os líderes podem editá-los. As pessoas não podem entrar em um ministério por conta própria no B1.church, independentemente do que a configuração **Enrollment** diga.
- Clique na estrela (**Tornar líder**) ao lado de um membro para marcá-lo como líder. Os líderes do ministério são quem o B1 notifica quando um voluntário aceita ou recusa uma escala, quando uma lição agendada não pôde ser reduzida como esperado, e quando saem os [alertas de falta de líderes](./plans.md#leader-gap-alerts). Uma etapa de [Confirmação de escala de serviço](./workflows.md#serving-assignment-confirmations) sem responsável padrão também recorre ao líder do ministério.
- Use o botão **Editar** do grupo para renomear o ministério ou excluí-lo.

## Criando Equipes de Serviço {#creating-serving-teams}

As equipes de serviço são os grupos de voluntários de onde as posições são preenchidas. Uma equipe pertence a um ministério.

1. Selecione a aba do ministério na página Servindo.
2. No cartão **Equipes de serviço**, clique em **Criar equipe de serviço** (ou **Nova equipe de serviço** quando o ministério já tiver pelo menos uma equipe). O formulário **Nova equipe** abre.
3. Informe um **Nome** (por exemplo, "Vocal", "Som e mídia" ou "Recepcionistas") e clique em **Adicionar**.

O cartão lista cada equipe com a quantidade de **Membros**. Clique no nome de uma equipe para abri-la. A página de uma equipe mostra duas coisas:

- **Membros** -- pesquise pessoas e adicione-as, remova-as ou marque-as como líderes com a estrela (**Tornar líder**). Veja [Membros do grupo](../groups/group-members.md).
- **Datas de indisponibilidade** -- as datas em que os membros disseram que não podem servir, com **Adicionar indisponibilidade** para a equipe registrar uma data em nome de um voluntário. Veja [Datas de indisponibilidade](./plans.md#block-out-dates).

Quando você adiciona uma posição a um plano, escolhe uma dessas equipes como o seu **Grupo de voluntários**. Somente os membros dessa equipe são oferecidos na caixa de diálogo **Atribuir posição** e usados pelo **Agendamento automático**, então mantenha as equipes pequenas e específicas (uma para vocalistas, uma para som e assim por diante) em vez de uma grande equipe "Louvor".

:::tip
Uma equipe pode ser usada pelas posições de qualquer tipo de plano do seu ministério, então você só precisa de uma equipe "Som e mídia" mesmo que tenha um plano das 9h e outro das 11h.
:::

## Criando um Tipo de Plano

Um tipo de plano agrupa os planos de um culto recorrente. Lembretes, alertas para líderes, modelos, grupos associados, o feed de sinalização e a redução de lição são todos definidos por tipo de plano.

1. Selecione a aba do ministério na página Servindo.
2. No cartão **Tipos de plano**, clique em **Criar tipo de plano** (ou **Adicionar tipo de plano** quando já existir um). A caixa de diálogo **Adicionar tipo de plano** abre.
3. Informe o **Nome do tipo de plano** -- o nome do culto, como "Culto de domingo de manhã", "Jovens de quarta" ou "Infantil".
4. Clique em **Salvar**.

O tipo de plano agora aparece no cartão com dois links: **Visão geral** abre a grade da [Visão geral dos planos](./plans-overview.md) para ele, e **Editar** reabre a caixa de diálogo. Clique no nome do tipo de plano para abrir a sua página.

### A Página do Tipo de Plano

A página do tipo de plano lista os seus planos e é onde a maior parte do trabalho semanal começa. No topo:

- **Planos** volta para a página Servindo.
- **Visão geral** abre a [Visão geral dos planos](./plans-overview.md) deste tipo de plano.
- **Grupos associados** leva à seção em que você escolhe quais grupos veem estes planos no aplicativo de membros (veja [Associando grupos a um tipo de plano](./plans.md#associating-groups-with-a-plan-type)).
- **Sinalização digital** abre a caixa de diálogo do feed para as TVs do saguão (veja [Sinalização digital](./digital-signage.md)).
- **Novo plano** inicia um plano (veja [Criando um plano](./plans.md#creating-a-plan)).

Acima da lista de planos, **Agendar lição** abre o menu de lições (**Agendar lição**, **Agendamento em lote**, **Aplicar plano anual**; veja [Agendando lições](./scheduling-lessons.md)) e **Modelos** abre os [modelos de plano](./plan-templates.md) do ministério. Alterne entre os planos **Próximos** e **Anteriores** com as pílulas acima da tabela. Cada linha mostra o **Nome** do plano, a **Data do culto** e se ele tem uma **Ordem do culto**, com um link **Editar** que abre as configurações do plano.

### Editando ou Excluindo um Tipo de Plano

1. No cartão **Tipos de plano**, clique em **Editar** ao lado do tipo de plano. A caixa de diálogo **Editar tipo de plano** abre.
2. Altere o **Nome do tipo de plano**, se necessário.
3. Se uma [redução de lição](./scheduling-lessons.md#keeping-only-part-of-every-lesson) tiver sido salva para este tipo de plano, uma linha como *"Redução da lição: 4 partes mantidas, salva em 5 out (1 out 2026)"* aparece abaixo do nome, com um link **Limpar** que a remove.
4. Expanda **Lembretes** para configurar os [lembretes de voluntários](./plans.md#volunteer-reminders) e os [alertas de falta de líderes](./plans.md#leader-gap-alerts) para os planos deste tipo, e clique em **Salvar lembretes** dentro dessa seção.
5. Clique em **Salvar** para manter as alterações, ou em **Excluir** para remover o tipo de plano depois de confirmar.

:::warning
Excluir um tipo de plano não exclui os planos um a um, mas esses planos deixam de aparecer em qualquer lugar de Servindo, e qualquer feed de sinalização ou programação do FreePlay apontado para o tipo de plano deixa de encontrar um plano atual. Mova ou exclua antes os planos que ainda forem necessários.
:::

## Vinculando Provedores de Conteúdo

O cartão **Provedores de conteúdo** na parte inferior da página Servindo do ministério conecta fontes de currículo e de arquivos -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive e OneDrive -- para que lições e arquivos possam ser agendados nos planos deste ministério. Clique em **Vincular novo provedor** para conectar um. O vínculo é por ministério, então um ministério de Jovens e um ministério de Crianças vinculam cada um as suas próprias contas. Veja [Agendando lições](./scheduling-lessons.md#link-your-lessonschurch-account) para o passo a passo e para o que os botões **Atualizar** e **Desvincular** fazem.

## Quem Pode Fazer o Quê

| Tarefa | Precisa de |
|---|---|
| Adicionar um ministério, adicionar uma equipe, renomear ou excluir qualquer um deles, alterar membros e líderes | Permissão **Editar grupos** |
| Adicionar, editar ou excluir um tipo de plano; criar e editar planos, posições, escalas, horários e a ordem do culto | Permissão **Editar Planos**, ou ser líder do ministério do plano |
| Registrar datas de indisponibilidade de um voluntário na página da equipe | Permissão **Editar Planos** |
| Usar as ferramentas de edição da Visão geral dos planos (atribuir pela grade, Agendamento automático, Enviar e-mail ou SMS aos voluntários) | Permissão **Editar Planos** (líderes do ministério e membros sem ela veem a grade somente para leitura) |
| Vincular ou desvincular um provedor de conteúdo | Permissão **Editar Planos** |

## Artigos Relacionados

- [Planos de culto](./plans.md) -- crie planos e atribua as suas equipes às posições
- [Visão geral dos planos](./plans-overview.md) -- veja a escala de um tipo de plano ao longo de várias semanas
- [Agendando lições](./scheduling-lessons.md) -- vincule provedores e agende currículo em um tipo de plano
- [Membros do grupo](../groups/group-members.md) -- adicione pessoas a ministérios e equipes
- [Funções e permissões](../settings/roles-permissions.md) -- conceda Editar grupos e Editar Planos
