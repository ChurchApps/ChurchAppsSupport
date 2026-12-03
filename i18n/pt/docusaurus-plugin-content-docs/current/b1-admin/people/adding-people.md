---
title: "Como adicionar pessoas"
description: "Adicione uma pessoa ao banco de dados da sua igreja no B1 Admin, preencha os dados dela e vincule os membros da família a domicílios para check-in e relatórios."
---

# Como adicionar pessoas

<div class="article-intro">

A seção Pessoas é a base do B1 Admin -- é o banco de dados de membros da sua igreja. Todos os outros recursos (grupos, presença, doações, formulários) se relacionam aos registros de pessoas. Este guia mostra como adicionar alguém ao seu banco de dados, editar os dados dessa pessoa e vincular os membros da família a domicílios.

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="GtsczJ8JPio" title="Como adicionar pessoas e domicílios no B1" next="Como importar seu banco de dados de pessoas no B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com permissão para gerenciar pessoas. Veja [Funções e permissões](roles-permissions.md) se não tiver certeza do seu nível de acesso.
- Se você for adicionar mais de algumas pessoas, considere usar a ferramenta de [Importação CSV](importing-data.md).

</div>

## Adicionando uma pessoa {#adding-a-person}

1. Acesse o painel do B1.church Admin.
2. Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), expanda **Pessoas** e clique em **Pessoas**.
3. Clique no botão **Adicionar pessoa** no cabeçalho da página. A página rola até o formulário **Adicionar uma nova pessoa**, abaixo do diretório.
4. Preencha o **Nome** e o **Sobrenome** da pessoa (ambos obrigatórios). Opcionalmente, adicione um **Título**, o **E-mail** e o **Celular**, e clique em **Adicionar** (ou pressione **Enter**).

O B1 cria um novo domicílio para a pessoa, com o nome da família (sobrenome).

A página de perfil da pessoa será aberta, pronta para você incluir mais detalhes.

:::tip
Se você estiver migrando de outro sistema de gestão de igrejas, o recurso [Importar dados](importing-data.md) permite trazer todo o seu diretório a partir de um arquivo CSV -- bem mais rápido do que adicionar pessoas uma a uma.
:::

### Alertas de duplicidade {#duplicate-warnings}

Ao digitar um endereço de e-mail no formulário **Adicionar uma nova pessoa**, o B1 verifica se há duplicidades antes de salvar. Se o endereço de e-mail (ou, ao criar uma pessoa pelo formulário completo de edição, o telefone ou a combinação de nome, sobrenome e data de nascimento) corresponder a alguém que já está no seu banco de dados, uma caixa de diálogo **Possível duplicidade** aparece antes de o novo registro ser salvo. Ela lista cada pessoa correspondente com o e-mail, o telefone e a data de nascimento, para que você possa comparar.

- Clique em **Usar existente** ao lado de uma correspondência para usar o registro dessa pessoa, em vez de criar um novo.
- Clique em **Criar mesmo assim** para adicionar a nova pessoa, mesmo que uma possível correspondência tenha sido encontrada.

A verificação só acontece quando você está criando uma pessoa nova -- editar um registro existente nunca a aciona. Ela só impede novas duplicidades; não mescla dois registros que já existem. Para encontrar e mesclar registros que já estão duplicados, use [Possíveis duplicatas](./searching-people.md#possible-duplicates) na página Pessoas.

## Editando os dados {#editing-details}

1. Na página de perfil da pessoa, clique no botão **Editar**, à esquerda, abaixo da seção **Domicílio**.
2. No formulário **Dados pessoais**, preencha informações adicionais como **Título** (escolha Sr., Sra., Srta., Dr., Prof., Rev. ou Pastor na lista, ou digite o seu próprio, com até 10 caracteres), nome do meio, apelido, **Observações para crachá** (impressas nos crachás de check-in e exibidas como uma etiqueta de alerta no perfil), **Número de doador**, situação de membro (**Visitante**, **Convidado**, **Frequentador regular**, **Membro**, **Equipe**, **Inativo** ou **Falecido**), gênero, estado civil, data de nascimento e de casamento, campus, endereço, telefones com ramal e (para crianças e estudantes) série e escola. Marque **Ocultar-me do diretório de membros** para deixar a pessoa fora do [diretório impresso](./print-directory.md) e do diretório de membros do aplicativo. Marque **Desabilitar mensagens privadas** para impedir que a pessoa inicie ou receba novas mensagens individuais no aplicativo B1; ela ainda pode participar de conversas em grupo, as conversas privadas existentes não são afetadas, e apenas a equipe pode alterar essa configuração. Isso funciona em conjunto com a configuração de toda a igreja [Idade mínima para mensagens privadas](../settings/mobile-app.md). Os [campos personalizados](../settings/custom-fields.md) aparecem onde o pacote de personalização da sua igreja os posiciona (os campos transferidos da antiga tela de Campos personalizados ficam no final do formulário).
3. Clique em **Salvar** para guardar os dados pessoais, ou em **Cancelar** para fechar o formulário sem salvar.

Se você alterar o endereço ou o telefone residencial de alguém que mora com outras pessoas no mesmo domicílio, o B1 perguntará se deve usar o novo valor para todo o domicílio. A caixa de diálogo tem o título **Atualizar endereço**, **Atualizar telefone residencial** ou **Atualizar endereço e telefone residencial**, conforme o que foi alterado; clique em **Sim** para copiá-lo para todos no domicílio ou em **Não** para alterar apenas esta pessoa. Os números de telefone que você não toca são salvos exatamente como estavam, então editar outro campo nunca os reformata. O perfil mostra todos os números em um mesmo estilo: números dos EUA como (555) 123-4567, e os demais com o código do país seguido de um espaço. Se a sua igreja usar o formato de telefone **Local (como digitado)** nas [configurações de região](../settings/church-settings.md#region-date-and-phone-format), os números são exibidos exatamente como foram salvos.

O formulário também tem um botão **Excluir** (para excluir a pessoa) e uma seção **Gerenciamento de dados** para exportar ou anonimizar os dados da pessoa (veja [Segurança de dados](../settings/data-security.md#using-the-data-management-tools)).

O lado esquerdo do perfil mostra a foto, o nome, a idade, o gênero, o estado civil, o campus, a situação de membro, os dados de contato, os valores de quaisquer [campos personalizados](../settings/custom-fields.md) e o domicílio da pessoa. As etiquetas abaixo do nome indicam quando a pessoa **Tem login** (uma conta do B1), está **Oculta do diretório**, **Recusou mensagens de texto**, tem **Mensagens privadas desativadas** ou tem observações para crachá. **Recusou mensagens de texto** significa que a pessoa respondeu STOP a uma das mensagens da sua igreja; é diferente de ocultá-la do diretório, e somente a própria pessoa, ao responder START, remove essa marca. Se o último e-mail enviado ao endereço atual da pessoa foi devolvido, um pequeno ícone de alerta aparece ao lado do e-mail; passe o cursor sobre ele para ler "O último e-mail para este endereço foi devolvido." (Somente a equipe que pode ver ou editar pessoas vê isso.) No domicílio, os membros com situação **Inativo** ou **Falecido** mostram essa situação abaixo da foto. Acima do domicílio, **Adicionado** mostra a data em que o registro foi criado (apenas para pessoas adicionadas desde o final de outubro de 2026). Clique na foto para alterá-la. Abaixo do domicílio estão os botões **Editar**, **E-mail** e **Texto** (veja abaixo), além de algumas outras ações: **Fluxo de trabalho** (adiciona a pessoa a um [fluxo de trabalho](../serving/workflows.md)), **Mesclar** (veja [Mesclando registros duplicados](#merging-duplicate-records)), **Exportar** (um CSV com os dados e as respostas de formulários da pessoa) e **Exportar dados** (uma cópia em JSON de tudo que o B1 guarda sobre ela). Veja [Exportando o registro de uma pessoa](./exporting-data.md#exporting-one-persons-record) para as duas exportações. Se a pessoa pertencer a um domicílio, a seção **Retirada** lista as pessoas autorizadas a buscar crianças no [check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

O restante do perfil mostra uma seção de resumo para cada tipo de informação relacionada:

- **Presença** -- Mostra em quais das últimas semanas a pessoa esteve presente e as visitas mais recentes. Clique em **Todos os anos** para ver o histórico completo de visitas, com campus, culto, horário do culto, grupo e uma coluna **Check-in** com o horário do check-in no quiosque (exibido como um traço nas visitas registradas sem check-in no quiosque). Visitas feitas por quiosque ou autoatendimento também podem mostrar **Check-in feito por**, **Check-out** e **Retirado por** (veja [Detalhes do check-in](../attendance/recording-attendance.md#check-in-details)). Clique em **Imprimir** para imprimi-lo (a impressão tem o logotipo e o nome da sua igreja centralizados no topo, acima do nome da pessoa). Para tendências da igreja como um todo, em vez do histórico de uma pessoa, veja [Acompanhando a presença](../attendance/tracking-attendance.md)
- **Doações** -- Mostra as contribuições deste ano, inclusive as destinadas a fundos não dedutíveis. Clique em **Todos os anos** para ver o [histórico completo de doações](../donations/person-giving.md), ou em **Registrar uma oferta** para lançar uma nova. A equipe também pode doar em nome da pessoa e gerenciar as doações recorrentes e os métodos de pagamento dela a partir dessa visão; veja [Doações no registro de uma pessoa](../donations/person-giving.md). Se a sua igreja ativou a [Privacidade de doações](../settings/church-settings.md#giving-privacy), os valores permanecem ocultos até você clicar em **Mostrar doações**
- **Grupos** -- Lista as [participações em grupos](../groups/group-members.md) da pessoa (cada nome abre [a página do grupo](../groups/group-page.md)), com **Entrou em** e a data de entrada em cada grupo, quando registrada
- **Anotações** -- Mostra as anotações recentes sobre a pessoa (cuidado pastoral, acompanhamentos etc.). Clique em **Todas as anotações** para ler e adicionar anotações. Cada anotação mostra quem a escreveu e a data e a hora da publicação. Para formatar uma anotação, selecione o texto na caixa da anotação e escolha **Negrito**, **Itálico**, **Lista com marcadores** ou **Lista numerada** no pequeno menu que aparece (ou pressione **Ctrl+B** / **Ctrl+I**, ou **Cmd** em um Mac); a anotação mostra a formatação depois de publicada. Ao excluir uma anotação, o sistema pede confirmação antes, porque ela não pode ser desfeita. Para ver as anotações recentes de todas as pessoas de uma vez, use a página [Anotações](./notes.md)
- **Problemas de entrega** -- Lista as falhas mais recentes de e-mails, mensagens de texto e notificações do aplicativo da pessoa, com a **Data**, o **Canal** (**E-mail**, **E-mail devolvido**, **Marcado como spam**, **Texto** ou **Notificação do aplicativo**), o **Endereço** para o qual a mensagem foi enviada e o **Erro**. O conteúdo da mensagem nunca é exibido. A seção aparece somente para a equipe que pode editar pessoas, e apenas quando algo falhou. Veja [Problemas de entrega](#delivery-problems) abaixo
- **Documentos** -- Arquivos e links privados guardados no registro da pessoa, como um certificado de batismo. Veja [Documentos](#documents) abaixo
- **Formulários** -- Lista os formulários da pessoa e se cada um foi enviado ou não (veja [Trabalhando com formulários](#working-with-forms) abaixo)
- **Solicitações e inscrições** -- Lista as [solicitações de eventos](../calendars/approvals.md) de salas e recursos da pessoa (com as salas ou recursos pedidos e **Pendente**, **Aprovada** ou **Recusada**) e as suas [inscrições em eventos](../calendars/paid-registrations.md) (com o número de pessoas inscritas e **Inscrito**, **Pendente**, **Em lista de espera** ou **Cancelado**), das mais recentes para as mais antigas. São exibidas as cinco últimas; clique em **Todas as solicitações** para a lista completa. Você vê as solicitações de eventos se puder usar a página [Aprovações](../calendars/approvals.md), e as inscrições se puder ver inscrições; sem nenhuma das duas permissões, a seção fica oculta
- **Tarefas** -- As três tarefas mais recentes [sobre a pessoa](../serving/tasks.md), abertas e concluídas, incluindo os [cards de fluxo de trabalho](../serving/workflows.md). Cada linha mostra a data em que foi aberta, o título da tarefa (clique nele para abrir a tarefa), a quem ela está atribuída, um rótulo **Fluxo de trabalho** para os cards de fluxo de trabalho, e **Aberta** ou **Concluída**. Quando há mais, aparece a linha "exibindo as 3 mais recentes"; clique em **Todas as tarefas** para ver todas as tarefas sobre a pessoa. A seção aparece somente para a equipe com a permissão de visualizar tarefas.

Ao abrir uma dessas visualizações completas, clique no link **Voltar para** com o nome da pessoa, no topo, para retornar ao perfil.

## Adicionando uma pessoa a um fluxo de trabalho

A equipe que pode editar pessoas vê um link **Fluxo de trabalho** abaixo do domicílio no perfil de uma pessoa. Clique nele para abrir a caixa de diálogo **Adicionar ao fluxo de trabalho**, escolha um fluxo na lista **Fluxos de trabalho** (somente os fluxos ativos são oferecidos; o fluxo integrado de confirmação de escalas fica de fora) e clique em **Adicionar**. Um card da pessoa é criado no quadro desse fluxo, e a caixa de diálogo confirma. Para adicionar muitas pessoas de uma vez, selecione-as na página Pessoas e use **Ações > Adicionar ao fluxo de trabalho**; veja [Edição em massa](./bulk-editing.md#add-to-workflow). Os próprios fluxos de trabalho são configurados em **Servindo**; veja [Fluxos de trabalho](../serving/workflows.md).

## Mesclando registros duplicados {#merging-duplicate-records}

Se a mesma pessoa tiver dois registros, mescle-os a partir do registro que você quer manter. (Para encontrar duplicatas em todo o diretório, use [Possíveis duplicatas](./searching-people.md#possible-duplicates) na página Pessoas.)

1. Abra o registro que você quer **manter** e clique em **Mesclar** abaixo do domicílio (você precisa de permissão para editar pessoas). Um painel **Encontrar pessoa para mesclar** se abre acima do perfil.
2. Digite o nome da outra pessoa e pesquise; em seguida, clique em **mesclar** ao lado do registro a ser removido.
3. A caixa de diálogo de mesclagem pergunta *Mesclar `<esta pessoa>` com `<outra pessoa>`?* Quando os dois registros divergem -- um e-mail, telefone, endereço, data de nascimento, foto ou domicílio diferentes, por exemplo --, a caixa de diálogo lista o campo em *Resolva os conflitos nos campos:* com os dois valores. Escolha o valor a manter em cada um; você não pode continuar até que todos os conflitos tenham uma escolha.
4. Clique em **Confirmar**. O botão mostra **Mesclando...** enquanto trabalha, e depois o B1 retorna você à página Pessoas.

Tudo do registro removido passa para o que você mantém: os membros do outro domicílio passam a integrar este domicílio, as participações em grupos são adicionadas (um grupo em que os dois registros estavam é mantido uma única vez), e presença, doações, respostas de formulários, anotações, documentos e valores de [campos personalizados](../settings/custom-fields.md) são todos preservados. O registro removido é excluído. Você não pode mesclar o seu próprio registro. Clique em **Fechar** no painel para cancelar sem mesclar.

## Enviando e-mail para uma pessoa {#emailing-a-person}

Se a pessoa tiver um endereço de e-mail cadastrado, um botão **E-mail** aparece ao lado de **Editar**, abaixo do domicílio, à esquerda do perfil.

1. No perfil da pessoa, clique em **E-mail**.
2. Abre-se a caixa de diálogo **E-mail**, com o nome da pessoa no título, mostrando **Enviando para** com o endereço da pessoa.
3. Opcionalmente, escolha um modelo salvo em **Carregar modelo (opcional)**.
4. Digite o **Assunto** e escreva a mensagem.
5. Clique em **Enviar e-mail**.

Para escrever a mensagem no seu próprio programa de e-mail, clique em **Abrir no meu aplicativo de e-mail**.

:::info
O envio pelo B1 usa as mesmas aprovações e os mesmos limites diários do e-mail para grupos. Se a sua igreja ainda não foi aprovada, a caixa de diálogo pede que você solicite uma análise -- enquanto isso, você ainda pode clicar em **Abrir no meu aplicativo de e-mail**. Veja [Ativando o e-mail para grupos na sua igreja](../groups/group-members.md#turning-on-group-email-for-your-church). Usuários sem permissão para editar membros de grupos vão direto para o aplicativo de e-mail ao clicar em **E-mail**.
:::

## Enviando mensagem de texto para uma pessoa {#texting-a-person}

Se a sua igreja tiver um [provedor de mensagens de texto](../settings/church-settings.md#texting) conectado, você tiver permissão para enviar mensagens e a pessoa tiver um número de celular, um botão **Texto** aparece ao lado de **E-mail**. Clique nele, digite a sua **Mensagem** e clique em **Enviar**. A caixa de diálogo mostra o número para o qual a mensagem será enviada. Veja [Enviando mensagens de texto aos membros do grupo](../groups/group-members.md#texting-group-members) para saber como o envio de mensagens de texto funciona.

### Lembretes por SMS {#text-reminders}

Lembretes de tarefas, eventos e escalas só são enviados por SMS para pessoas que ativaram as mensagens de texto. Com o mesmo provedor de mensagens, a mesma permissão e o mesmo número de celular, o registro da pessoa mostra **Lembretes por SMS** abaixo do número de celular, com **Ativado** ou **Desativado**. Clique em **Ativar** para começar a enviar a ela lembretes por SMS, ou em **Desativar** para parar. É o mesmo controle que **Mensagens de texto** nas [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md) da própria pessoa, então qualquer um dos dois pode alterá-lo. Quem respondeu STOP às mensagens da sua igreja continua sem receber lembretes por SMS, mesmo com **Lembretes por SMS** ativado; o registro dessa pessoa mostra **Recusou mensagens de texto** até que ela responda START.

## Problemas de entrega {#delivery-problems}

Quando um e-mail, uma mensagem de texto ou uma notificação do aplicativo para uma pessoa falha, o B1 registra a falha. A equipe com permissão para editar pessoas vê uma seção **Problemas de entrega** no perfil da pessoa, listando as 25 falhas mais recentes, da mais nova para a mais antiga. Use a seção para identificar um e-mail digitado errado, um número que não recebe mensagens de texto ou um endereço que foi devolvido, e então corrija os dados de contato com **Editar**. As notificações do aplicativo não mostram um endereço, porque ele é apenas um código do dispositivo.

A seção fica oculta quando nada falhou.

## Documentos {#documents}

A seção **Documentos** do perfil de uma pessoa guarda arquivos e links privados dessa pessoa, como um certificado de batismo, um registro de aula de membresia ou um link para uma verificação de antecedentes. A equipe com permissão para visualizar pessoas pode ver a lista e baixar os arquivos. Enviar, adicionar links e excluir exigem permissão para editar pessoas.

**Para enviar um arquivo:**

1. No perfil da pessoa, localize **Documentos** e clique em **Enviar**.
2. Escolha o arquivo e clique em **Enviar**.

**Para adicionar um link:**

1. Clique em **Adicionar link**.
2. Informe um **Nome** e o **Endereço da web** (ele precisa começar com `http://` ou `https://`).
3. Clique em **Adicionar link**.

Cada arquivo mostra o seu **Nome**, o **Tamanho** e a data em que foi **Adicionado**, com a ação **Baixar**; os links mostram **Abrir**. Clique em **Excluir** para remover um arquivo ou link (você será solicitado a confirmar, e a ação não pode ser desfeita). Uma linha abaixo da lista mostra quanto do limite de 100 MB por pessoa está sendo usado.

:::info
Os documentos de pessoas são privados. Eles sempre vão para o armazenamento do ChurchApps, mesmo que a sua igreja use o seu próprio provedor de [armazenamento de arquivos](../settings/church-settings.md), e cada download usa um link que expira após alguns minutos. Os documentos e links de uma pessoa são incluídos quando você exporta os dados dela em **Gerenciamento de dados**.
:::

## Trabalhando com formulários {#working-with-forms}

Você pode preencher formulários personalizados diretamente no perfil de uma pessoa. São formulários definidos pelo usuário, que você pode criar seguindo o guia [Criando formulários](../forms/creating-forms.md).

1. No perfil da pessoa, localize a seção **Formulários**. Ela lista cada formulário, com a indicação **Enviado** ou **Não enviado**.
2. Clique no nome de um formulário para abri-lo (ou clique em **Todos os formulários** para ver a lista completa).
3. Clique no **ícone de edição** (lápis) do formulário, preencha os dados e clique em **Salvar**.

Depois que um formulário for enviado, clique no **ícone de impressão** ao lado dele para imprimir as respostas preenchidas daquela pessoa. Quando a pessoa tiver um único envio de um formulário, o formulário mostra **Enviado** com a data acima das respostas.

Se um envio tiver sido associado à pessoa errada, clique no ícone **Alterar pessoa** (duas setas) ao lado dele para transferi-lo para outra pessoa ou desvinculá-lo. Veja [Alterando a pessoa de um envio](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Os formulários vinculados ao perfil de uma pessoa usam o tipo de formulário **Pessoas**. Se você precisar de um formulário independente (como uma inscrição em evento), veja a opção [Formulário independente](../forms/creating-forms.md) no guia de formulários.
:::

:::tip
Se você só precisar registrar uma ou duas informações extras sobre as pessoas -- uma data, um número, uma resposta sim/não --, use [Campos personalizados](../settings/custom-fields.md) em vez de um formulário. Eles são mais rápidos de preencher e podem ser pesquisados diretamente na Pesquisa avançada.
:::

## Gerenciando domicílios {#managing-households}

Os domicílios permitem vincular os membros de uma família. Isso é especialmente útil no [check-in](../attendance/check-in.md), em que um dos pais pode fazer o check-in de todos os filhos de uma vez.

1. No perfil de uma pessoa, clique em **Editar** ao lado do título **Domicílio**, à esquerda.
2. O editor de domicílio será aberto. Selecione a **função no domicílio** da pessoa atual (por exemplo, Responsável, Cônjuge, Filho, Outro).
3. Clique no ícone **Adicionar** para incluir outro membro do domicílio.
4. Em **Adicionar membro do domicílio**, digite o nome da pessoa na caixa de pesquisa e pressione **Enter** ou clique no ícone de pesquisa. (Antes de você digitar, é exibida uma pequena lista de **Pessoas recentes** -- as pessoas que você escolheu mais recentemente em qualquer pesquisa de pessoas, seguidas das pessoas mais novas no B1.)
5. Quando a pessoa aparecer nos resultados, clique no nome dela ou no ícone de adicionar ao lado. A pesquisa continua aberta com os mesmos resultados, então você pode adicionar vários membros da família com uma única pesquisa pelo sobrenome. Pessoas que já estão no domicílio ficam de fora dos resultados.
6. Escolha a função no domicílio de cada novo membro e clique em **Salvar** para concluir a configuração do domicílio. Nada é salvo até você clicar em **Salvar**.

Se a pessoa ainda não estiver no B1, clique em **Adicionar nova pessoa** abaixo da pesquisa. Além de nome, título, e-mail e celular, a caixa de diálogo pede a **Função no domicílio** (Responsável, Cônjuge, Filho ou Outro). A nova pessoa é criada e colocada nesse domicílio com a função escolhida; clique em **Salvar** para concluir.
