---
title: "Funções e permissões"
description: "Configure funções no B1 Admin para controlar o que a equipe e os voluntários podem ver e alterar, de doações e presença a pessoas e grupos."
---

# Funções e permissões

<div class="article-intro">

As funções permitem controlar o que cada usuário pode acessar dentro da sua conta do ChurchApps. Você pode criar funções personalizadas para a equipe, os voluntários e outros membros do time, cada uma com seu próprio nível de acesso, para manter seus dados seguros.

</div>

## Vídeo de treinamento

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa ter acesso de Administrador de domínio ou uma função com permissão para gerenciar funções
- Tenha uma lista dos membros da equipe e das áreas às quais eles precisam de acesso
- Revise as categorias de permissão disponíveis abaixo para planejar suas funções

</div>

## Acessar funções

1. No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo) e expanda **Configurações**.
2. Clique em **Funções**.
3. A página Funções exibe todas as funções definidas atualmente para a sua igreja. A coluna **Membros** mostra quantos usuários há em cada função, e a linha **(Todos)** mostra **Todos os usuários**.

As páginas de Funções exigem a permissão **Ver funções e usuários**; alterar qualquer coisa exige **Editar funções e usuários** (ambas na seção **Pessoas e grupos**). Quem tem **Ver funções e usuários** mas não **Editar configurações da igreja** ainda vê **Configurações** no menu de atalhos, mas ela abre diretamente nesta página de Funções. O botão **Adicionar função** e a linha **(Todos)** só aparecem para quem pode editar funções, e o link **Editar** na linha de uma função também exige permissão para visualizar pessoas.

## Criar uma função

Clique em **Adicionar função** no topo da página Funções. O menu oferece:

- **Adicionar função personalizada** -- Abre um formulário **Editar função** acima da lista. Digite um **Nome da função** e clique em **Salvar**. A nova função começa sem permissões.
- **Adicionar função "Contabilidade"**, **Adicionar função "Equipe da igreja"**, **Adicionar função "Administrador de conteúdo"** e **Adicionar função "Administrador de Lessons"** -- Funções prontas com um conjunto sensato de permissões já marcadas. O B1 pede confirmação e então cria a função. Você pode alterar as permissões depois, como em qualquer outra função.

## Renomear ou excluir uma função

Passe o cursor sobre a linha de uma função e clique em **Editar**. No formulário **Editar função**, altere o **Nome da função** e clique em **Salvar**, ou clique em **Excluir** e confirme para remover a função. A função **Administradores de domínio** não pode ser excluída.

## Entender a página de uma função

Clique no nome de uma função para abrir a página dela. Ela tem dois painéis:

- **Membros** (à esquerda) -- As pessoas na função, com nome e e-mail.
- **Editar permissões** (à direita) -- As permissões que você pode conceder à função.

A linha **(Todos)** abre uma página de permissões que se aplicam a todos os usuários da sua igreja; ela não tem lista de membros.

## Adicionar usuários a uma função {#adding-users-to-a-role}

1. Abra a função e clique em **Adicionar** no painel **Membros**. Abre-se um formulário **Adicionar a** para essa função.
2. Digite um nome ou e-mail na caixa de pesquisa e clique no botão de pesquisa.
3. Clique no botão de adicionar ao lado da pessoa. Ela é adicionada à função imediatamente, e o B1 oferece enviar um e-mail de convite para que ela possa entrar.
4. Se a pessoa ainda não estiver na sua igreja, clique em **Criar novo usuário** abaixo dos resultados da pesquisa, informe o **Nome**, o **Sobrenome** e o **E-mail** e clique em **Salvar**.

Para alterar o nome ou o e-mail de um membro, clique no ícone de edição na linha dele.

## Remover usuários de uma função

1. Abra a função que contém o usuário que você deseja remover.
2. Localize a pessoa na lista **Membros**.
3. Clique no ícone de exclusão na linha dela e confirme.

A sua igreja precisa sempre ter pelo menos um Administrador de domínio, então o último membro de **Administradores de domínio** não pode ser removido. O B1 mostra "É necessário ao menos um Administrador de domínio. Adicione outro Administrador de domínio antes de remover este." O único Administrador de domínio também não pode sair da igreja nem excluir a própria conta até que alguém seja adicionado a **Administradores de domínio**.

## Configurar permissões {#configuring-permissions}

Cada função pode receber acesso a áreas específicas do B1 Admin. No painel **Editar permissões**, as permissões são agrupadas em seções que você pode expandir, como **Presença**, **Conteúdo**, **Doações**, **Formulários e planos**, **Lessons**, **Mensagens**, **Pessoas e grupos** e **Tarefas**. Digite na caixa **Filtrar permissões** para mostrar apenas as permissões que correspondem.

Marque ou desmarque uma permissão para concedê-la ou removê-la da função. Cada alteração é salva imediatamente; não há botão Salvar. Observe que **Editar configurações da igreja**, que abre a página de Configurações, está na seção **Conteúdo**. O cabeçalho de cada seção mostra quantas de suas permissões a função possui, como **2 de 5**, e essa contagem é atualizada conforme você marca e desmarca as caixas.

### Permissões de doações

A seção **Doações** tem estas permissões:

- **Ver resumos de doações** -- ver a seção Doações, incluindo as páginas Resumo, Lotes, Fundos, Campanhas e Declarações de contribuição.
- **Ver doações** -- ver doações individuais, como as contribuições dentro de um lote, e a página de [Contribuições recusadas](../donations/failed-gifts.md).
- **Editar doações** -- controle total: adicionar, editar e excluir doações e lotes, [fechar e reabrir lotes](../donations/batches.md#closing-and-reopening-a-batch), tentar novamente contribuições recusadas e executar [Importar contribuições faltantes](../donations/stripe-import.md).
- **Lançar doações** -- adicionar lotes, abri-los e lançar, editar ou excluir doações, mas somente em lotes que ainda estão abertos. Quem tem apenas esta permissão não vê lotes fechados, não pode excluir lotes, fechá-los ou reabri-los, imprimir ou exportar a lista de lotes, nem alterar contribuições recebidas por contribuições online.
- **Editar configurações** -- gerenciar as configurações de doações.

Quem tem **Lançar doações** mas não **Ver resumos de doações** vê apenas a página **Lotes** em **Doações**, com os lotes abertos. **Lançar doações** sozinha basta para uma equipe de contagem abrir um lote e ver as contribuições que lançou; deixe **Ver doações** desmarcada para que ela não veja lotes fechados nem o histórico de contribuições de ninguém. Consulte [Quem pode alterar um lote](../donations/batches.md#who-can-change-a-batch) para mais detalhes, e [Quem pode ver o quê](../donations/index.md#who-can-see-what) para todas as páginas de Doações.

### Permissões de conteúdo

A seção **Conteúdo** abrange o site, as mensagens, os calendários e as inscrições:

- **Editar conteúdo** -- editar páginas do site, blocos e aparência, calendários e eventos, a navegação do portal do membro e as notificações push. A maioria das páginas de Calendários e do Site exige esta permissão.
- **Editar cultos** -- gerenciar horários de transmissão ao vivo e configurações de transmissão em Mensagens. Esta é uma permissão diferente de **Editar cultos** na seção **Presença**, que controla a configuração de presença (campus, cultos e horários de culto); confira o título da seção ao concedê-la.
- **Ver inscrições** e **Editar inscrições** -- ler a lista de inscritos de um evento, ou também registrar pagamentos, reembolsos e cancelamentos. Consulte [Gerenciar inscrições](../calendars/managing-registrations.md).
- **Resolver conflitos e aprovações de calendário** -- aprovar ou rejeitar solicitações de salas, recursos e eventos na página [Aprovações](../calendars/approvals.md).
- **Editar configurações da igreja** -- abre a página de Configurações, incluindo campi, [pacotes de personalização](./customizations.md) (campos personalizados) e [Lotes](./batches.md).

### Onde são explicadas as permissões de cada área

Várias seções deste site listam exatamente quais botões cada permissão libera:

- [A página do grupo — quem pode fazer o quê](../groups/group-page.md#who-can-do-what)
- [Acesso e permissões de formulários](../forms/form-access.md)
- [Presença — quem vê o quê](../attendance/index.md#who-sees-what)
- [Doações — quem pode ver o quê](../donations/index.md#who-can-see-what)
- [Ministérios, equipes e tipos de plano](../serving/ministries-and-teams.md) para Atendimento, e os níveis de visualização/edição/administração em [Fluxos de trabalho](../serving/workflows.md)

### Somente nomes de pessoas {#people-names-only}

A seção **Pessoas e grupos** inclui **Ver somente nomes de pessoas**. Use-a para voluntários que precisam procurar pessoas pelo nome — por exemplo, para escolher alguém em uma caixa de pesquisa — sem acesso ao diretório completo. Somente com essa permissão, a pessoa:

- Pode pesquisar pessoas pelo nome e ver a lista de pessoas cadastradas recentemente, mas vê apenas o nome, a foto e o status de membresia de cada uma
- Não pode pesquisar por e-mail, ver dados de contato nem abrir o diretório de **Pessoas**

Combine **Ver somente nomes de pessoas** com **Ver presença** ou **Editar presença** para voluntários que registram a presença das aulas. Em seguida, **Pessoas** no menu deles abre **Grupos**, onde podem abrir a lista **Todos os grupos** e ver os nomes dos membros e as sessões de cada classe. Com **Editar presença**, eles também podem [registrar a presença](../attendance/recording-attendance.md) e adicionar visitantes pesquisando seus nomes. Os nomes não são links para os registros de pessoas, e grupos confidenciais permanecem ocultos, a menos que o voluntário seja membro.

O B1 Admin oculta links e botões que exigem permissões que a função não tem. Por exemplo, a lista **Todos os grupos** só está disponível para quem pode editar grupos, ver membros de grupos ou ver pessoas, ou para quem tem **Ver somente nomes de pessoas** junto com **Ver presença** ou **Editar presença** (os demais são enviados de volta ao Painel). A configuração de presença só aparece com **Editar cultos**; o botão **E-mail** de um grupo só aparece para quem tem **Editar membros de grupos** (a permissão necessária para enviar e-mails ao grupo); imprimir a lista de um grupo exige **Ver membros de grupos** ou ser líder desse grupo; e excluir um evento do calendário exige **Editar conteúdo** (ou retirar a sua própria solicitação pendente).

### Contas de quiosque de check-in {#check-in-kiosk-accounts}

A conta que entra em um quiosque do [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) precisa da permissão **Check-in** na seção **Presença** (ou **Editar presença**). Somente com **Check-in**, o quiosque pode buscar famílias por nome ou telefone, fazer check-in e check-out delas e mostrar quem pode buscar uma criança, sem acesso ao diretório de Pessoas.

O **Check-in** não é mais concedido pela linha **(Todos)**. Estar em uma função com outras permissões não permite operar o quiosque; adicione **Check-in** a uma função como "Voluntários de check-in" e coloque as contas dos quiosques nela.

Os funcionários que supervisionam o check-in pelo [Live Check-in](../attendance/live-check-in.md) precisam de **Ver pessoas** mais **Ver presença** ou **Editar presença**; chamar os pais, mudar as crianças de sala, corrigir os tipos de check-in e a transmissão de emergência exigem **Editar presença**. Registrar e gerenciar as estações de check-in na aba **Estações** exige **Editar configurações da igreja**.

:::warning
Os **Administradores de domínio** têm acesso total a todas as áreas da sua conta do ChurchApps. As permissões deles não podem ser alteradas nem restringidas. Use esta função apenas para os administradores de maior confiança.
:::

:::tip
Crie funções específicas, como "Tesoureiro" somente com acesso a **Doações**, "Equipe de contagem" somente com **Lançar doações**, ou "Voluntário de check-in" somente com acesso a **Presença**. Isso segue o princípio do menor privilégio e mantém seus dados seguros. Consulte [Segurança de dados](./data-security.md) para saber mais sobre como o ChurchApps protege as suas informações.
:::
