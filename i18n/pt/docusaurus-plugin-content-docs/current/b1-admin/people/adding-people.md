---
title: "Adicionar pessoas"
description: "Adicione uma pessoa ao banco de dados da sua igreja no B1 Admin, preencha os dados dela e vincule os membros da família em domicílios para check-in e relatórios."
---

# Adicionar pessoas

<div class="article-intro">

A seção Pessoas é a base do B1 Admin — é o banco de dados de membros da sua igreja. Todos os outros recursos (grupos, presença, doações, formulários) estão ligados aos registros de pessoas. Este guia mostra como adicionar alguém ao seu banco de dados, editar os dados dela e vincular os membros da família em domicílios.

</div>

## Vídeo de treinamento

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com permissão para gerenciar pessoas. Consulte [Funções e permissões](roles-permissions.md) se não tiver certeza do seu nível de acesso.
- Se você for adicionar mais de algumas poucas pessoas, considere usar a ferramenta de [importação CSV](importing-data.md).

</div>

## Adicionar uma pessoa

1. Acesse o painel do B1.church Admin.
2. Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), expanda **Pessoas** e clique em **Pessoas**.
3. Clique no botão **Adicionar pessoa** no cabeçalho da página. A página rola para baixo até o formulário **Adicionar uma nova pessoa**, abaixo do diretório.
4. Preencha o **Nome** e o **Sobrenome** da pessoa (ambos obrigatórios). Opcionalmente, adicione um **Título**, **E-mail** e **Celular**, depois clique em **Adicionar** (ou pressione **Enter**).

O B1 cria um novo domicílio para a pessoa, com o nome do sobrenome dela.

A página de perfil da pessoa será aberta, pronta para você adicionar mais detalhes.

:::tip
Se você estiver migrando de outro sistema de gestão de igrejas, o recurso [Importar dados](importing-data.md) permite trazer todo o seu diretório a partir de um arquivo CSV — bem mais rápido do que adicionar pessoas uma por uma.
:::

### Alertas de duplicidade {#duplicate-warnings}

Quando você informa um endereço de e-mail no formulário **Adicionar uma nova pessoa**, o B1 verifica duplicidades antes de salvar. Se o endereço de e-mail (ou, ao criar uma pessoa pelo formulário completo de edição, o telefone ou a combinação de nome, sobrenome e data de nascimento) corresponder a alguém que já está no seu banco de dados, uma caixa de diálogo **Possível duplicata** aparece antes que o novo registro seja salvo. Ela lista cada pessoa correspondente com o e-mail, o telefone e a data de nascimento, para que você possa comparar.

- Clique em **Usar existente** ao lado de uma correspondência para usar o registro dessa pessoa em vez de criar um novo.
- Clique em **Criar mesmo assim** para adicionar a nova pessoa mesmo tendo sido encontrada uma possível correspondência.

A verificação de duplicidade só acontece ao criar um registro totalmente novo — editar um registro existente nunca a aciona. Ela impede apenas novas duplicatas; não mescla dois registros que já existem. Para encontrar e mesclar registros que já estão duplicados, use [Possíveis duplicatas](./searching-people.md#possible-duplicates) na página Pessoas.

## Editar detalhes {#editing-details}

1. Na página de perfil da pessoa, clique no botão **Editar** à esquerda, abaixo da seção **Domicílio**.
2. No formulário **Dados pessoais**, preencha informações adicionais, como **Título** (escolha Sr., Sra., Srta., Sr.ª, Dr., Prof., Rev. ou Pastor na lista, ou digite o seu próprio, com até 10 caracteres), nome do meio, apelido, **Observações para o crachá** (impressas nos crachás de check-in e exibidas como etiqueta de alerta no perfil), **Número de doador**, status de membresia (**Visitante**, **Convidado**, **Frequentador regular**, **Membro**, **Equipe**, **Inativo** ou **Falecido**), gênero, estado civil, data de nascimento e de casamento, campus, endereço, telefones com ramais e, no caso de crianças e estudantes, série e escola. Marque **Ocultar-me do diretório de membros** para deixar a pessoa fora do [diretório impresso](./print-directory.md) e do diretório de membros do aplicativo. Marque **Desativar mensagens privadas** para impedir que a pessoa inicie ou receba novas mensagens individuais no aplicativo B1; ela ainda poderá participar de conversas em grupo, e as conversas privadas já existentes não são afetadas. Somente a equipe pode alterar essa configuração. Ela funciona em conjunto com a configuração da igreja [Idade mínima para mensagens privadas](../settings/mobile-app.md). Os [campos personalizados](../settings/custom-fields.md) aparecem onde o pacote de personalização da sua igreja os posicionar (os campos migrados da antiga tela de Campos personalizados ficam na parte de baixo do formulário).
3. Clique em **Salvar** para guardar os dados pessoais, ou em **Cancelar** para fechar o formulário sem salvar.

Se você alterar o endereço ou o telefone residencial de alguém que compartilha o domicílio com outras pessoas, o B1 pergunta se deve usar o novo valor para todo o domicílio. A caixa de diálogo tem o título **Atualizar endereço**, **Atualizar telefone residencial** ou **Atualizar endereço e telefone residencial**, conforme o que foi alterado. Clique em **Sim** para copiar o valor para todos do domicílio, ou em **Não** para alterar apenas esta pessoa. Os telefones que você não tocar são salvos exatamente como estavam, então editar outro campo nunca reformata esses números. O perfil exibe todos os números em um único estilo: números dos EUA como (555) 123-4567, e outros números com o código do país seguido de um espaço. Se a sua igreja usar o formato de telefone **Local (como digitado)** nas [configurações de região](../settings/church-settings.md#region-date-and-phone-format), os números são exibidos exatamente como foram armazenados.

O formulário também tem um botão **Excluir** (para excluir a pessoa) e uma seção **Gerenciamento de dados**, exibida somente para **Domain Admins**, para exportar ou anonimizar os dados da pessoa (consulte [Segurança de dados](../settings/data-security.md#using-the-data-management-tools)).

O lado esquerdo do perfil mostra a foto da pessoa, nome, idade, gênero, estado civil, campus, status de membresia, dados de contato, eventuais valores de [campos personalizados](../settings/custom-fields.md) e o domicílio. As etiquetas abaixo do nome indicam quando a pessoa **Tem login** (uma conta do B1), está **Oculta do diretório**, **Optou por não receber SMS**, tem **Mensagens privadas desativadas** ou tem observações para o crachá. **Optou por não receber SMS** significa que a pessoa respondeu SAIR a um dos textos da sua igreja; isso é diferente de ocultá-la do diretório, e somente a pessoa, ao responder ENTRAR, remove essa marcação. Se o último e-mail enviado para o endereço atual da pessoa foi devolvido, um pequeno ícone de alerta aparece ao lado do e-mail; passe o cursor sobre ele para ler "O último e-mail para este endereço foi devolvido." (Somente a equipe que pode ver ou editar pessoas vê esse alerta.) No domicílio, os membros com status de membresia **Inativo** ou **Falecido** exibem esse status abaixo da foto. Acima do domicílio, **Adicionado** mostra a data em que o registro foi criado (apenas para pessoas adicionadas desde o final de outubro de 2026). Clique na foto para alterá-la. Abaixo do domicílio estão os botões **Editar**, **E-mail** e **SMS** (veja abaixo) e algumas outras ações: **Fluxo de trabalho** (adiciona a pessoa a um [fluxo de trabalho](../serving/workflows.md)), **Mesclar** (consulte [Mesclar registros duplicados](#merging-duplicate-records)), **Exportar** (um CSV com os dados e as respostas de formulários da pessoa) e **Exportar dados** (uma cópia em JSON de tudo que o B1 armazena sobre ela). Consulte [Exportar o registro de uma pessoa](./exporting-data.md#exporting-one-persons-record) para ambas as exportações. Se a pessoa fizer parte de um domicílio, a seção **Retirada** lista as pessoas autorizadas a buscar crianças no [check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

O restante do perfil mostra uma seção de resumo para cada tipo de informação relacionada:

- **Presença** — Mostra em quais das últimas semanas a pessoa esteve presente e as visitas mais recentes. Clique em **Todos os anos** para ver o histórico completo de visitas, incluindo o campus, o culto, o horário do culto, o grupo e uma coluna **Check-in** com o horário do check-in no quiosque (exibido como traço para visitas registradas sem check-in no quiosque). Visitas feitas por quiosque ou autoatendimento também podem mostrar **Check-in feito por**, **Check-out** e **Retirado por** (consulte [Detalhes do check-in](../attendance/recording-attendance.md#check-in-details)). Clique em **Imprimir** para imprimi-la (a impressão traz o logotipo e o nome da sua igreja centralizados no topo, acima do nome da pessoa). Para tendências da igreja como um todo, em vez do histórico de uma pessoa, consulte [Acompanhar a presença](../attendance/tracking-attendance.md)
- **Doações** — Mostra as contribuições deste ano, incluindo as destinadas a fundos não dedutíveis. Clique em **Todos os anos** para ver o [histórico completo de doações](../donations/person-giving.md), ou em **Registrar uma doação** para lançar uma nova. A equipe também pode contribuir em nome da pessoa e gerenciar as contribuições recorrentes e as formas de pagamento a partir desta visão; consulte [Doações no registro da pessoa](../donations/person-giving.md). Se a sua igreja ativou a [Privacidade das doações](../settings/church-settings.md#giving-privacy), os valores ficam ocultos até que você clique em **Mostrar doações**
- **Grupos** — Lista as [participações em grupos](../groups/group-members.md) da pessoa (cada nome abre [a página do grupo](../groups/group-page.md)), com **Entrou em** e a data de entrada em cada grupo, quando registrada
- **Observações** — Mostra observações recentes sobre a pessoa (cuidado pastoral, acompanhamentos etc.). Clique em **Todas as observações** para ler e adicionar observações. Cada observação mostra quem a escreveu e a data e hora da publicação. Para formatar uma observação, selecione o texto na caixa de observações e escolha **Negrito**, **Itálico**, **Lista com marcadores** ou **Lista numerada** no pequeno menu que aparece (ou pressione **Ctrl+B** / **Ctrl+I**, ou **Cmd** em um Mac); a observação exibe a formatação depois de publicada. Ao excluir uma observação, o sistema pede confirmação, pois a ação não pode ser desfeita. Para ver as observações recentes de todas as pessoas de uma vez, use a página [Observações](./notes.md)
- **Problemas de entrega** — Lista as falhas mais recentes de e-mails, SMS e notificações do aplicativo da pessoa, com a **Data**, o **Canal** (**E-mail**, **E-mail devolvido**, **Marcado como spam**, **SMS** ou **Notificação do aplicativo**), o **Endereço** para o qual a mensagem foi enviada e o **Erro**. O conteúdo da mensagem nunca é exibido. A seção aparece apenas para a equipe que pode editar pessoas, e somente quando houve alguma falha. Consulte [Problemas de entrega](#delivery-problems) abaixo
- **Documentos** — Arquivos particulares e links mantidos no registro da pessoa, como um certificado de batismo. Consulte [Documentos](#documents) abaixo
- **Formulários** — Lista os formulários da pessoa e se cada um já foi enviado (consulte [Trabalhar com formulários](#working-with-forms) abaixo)
- **Solicitações e inscrições** — Lista as [solicitações de eventos](../calendars/approvals.md) de salas e recursos da pessoa (com as salas ou recursos solicitados e **Pendente**, **Aprovado** ou **Rejeitado**; se você for administrador de Mensagens, uma solicitação rejeitada também mostra o motivo que a equipe deu ao rejeitá-la, por exemplo *Rejeitado: o Salão de Festas está sendo pintado*) e suas [inscrições em eventos](../calendars/paid-registrations.md) (com quantas pessoas ela inscreveu e **Inscrito**, **Pendente**, **Na lista de espera** ou **Cancelado**), das mais recentes para as mais antigas. São exibidas as cinco mais recentes; clique em **Todas as solicitações** para ver a lista completa. Você vê as solicitações de eventos se puder usar a página [Aprovações](../calendars/approvals.md), e as inscrições se puder visualizar inscrições; sem nenhuma das duas permissões, a seção fica oculta
- **Tarefas** — As três [tarefas](../serving/tasks.md) mais recentes sobre a pessoa, abertas e fechadas, incluindo os cartões de [fluxo de trabalho](../serving/workflows.md). Cada linha mostra a data em que a tarefa foi aberta, o título da tarefa (clique nele para abri-la), a quem ela está atribuída, um rótulo **Fluxo de trabalho** para os cartões de fluxo e **Aberta** ou **Fechada**. Quando há mais, aparece "mostrando as 3 mais recentes"; clique em **Todas as tarefas** para ver todas as tarefas sobre a pessoa. A seção só aparece para a equipe com a permissão de visualização de Tarefas

Ao abrir uma dessas visões completas, clique no link **Voltar para** com o nome da pessoa no topo para retornar ao perfil.

## Adicionar uma pessoa a um fluxo de trabalho

A equipe que pode editar pessoas vê um link **Fluxo de trabalho** abaixo do domicílio no perfil de uma pessoa. Clique nele para abrir a caixa de diálogo **Adicionar ao fluxo de trabalho**, escolha um fluxo na lista **Fluxos de trabalho** (somente fluxos ativos são oferecidos; o fluxo de confirmação de designação integrado fica de fora) e clique em **Adicionar**. Um cartão da pessoa é criado no quadro desse fluxo, e a caixa de diálogo confirma a ação. Para adicionar muitas pessoas de uma vez, selecione-as na página Pessoas e use **Ações > Adicionar ao fluxo de trabalho**; consulte [Edição em massa](./bulk-editing.md#add-to-workflow). Os fluxos de trabalho em si são configurados em **Atendimento**; consulte [Fluxos de trabalho](../serving/workflows.md).

## Mesclar registros duplicados {#merging-duplicate-records}

Se a mesma pessoa tiver dois registros, mescle-os a partir do registro que você deseja manter. (Para encontrar duplicatas em todo o diretório, use [Possíveis duplicatas](./searching-people.md#possible-duplicates) na página Pessoas.)

1. Abra o registro que você deseja **manter** e clique em **Mesclar** abaixo do domicílio (você precisa de permissão para editar pessoas). Um painel **Encontrar pessoa para mesclar** se abre acima do perfil.
2. Digite o nome da outra pessoa e pesquise, depois clique em **mesclar** ao lado do registro a ser removido.
3. A caixa de diálogo de mesclagem pergunta *Mesclar `<esta pessoa>` com `<outra pessoa>`?* Quando os dois registros divergem — um e-mail, telefone, endereço, data de nascimento, foto, domicílio diferentes e assim por diante —, a caixa de diálogo lista o campo em *Resolva os conflitos de campos:* com os dois valores. Escolha o valor a manter para cada um; você não pode continuar até que todos os conflitos tenham uma escolha.
4. Clique em **Confirmar**. O botão mostra **Mesclando...** enquanto trabalha, e depois o B1 leva você de volta à página Pessoas.

Tudo do registro removido passa para o registro que você mantém: os demais membros do outro domicílio passam a fazer parte deste domicílio, as participações em grupos são adicionadas (um grupo do qual os dois registros faziam parte é mantido uma única vez), e presença, doações, respostas de formulários, observações, documentos e valores de [campos personalizados](../settings/custom-fields.md) são todos transferidos; o registro removido é excluído. Você não pode mesclar o seu próprio registro. Clique em **Fechar** no painel para cancelar sem mesclar.

## Enviar e-mail para uma pessoa {#emailing-a-person}

Se a pessoa tiver um endereço de e-mail cadastrado, um botão **E-mail** aparece ao lado de **Editar**, abaixo do domicílio no lado esquerdo do perfil.

1. No perfil da pessoa, clique em **E-mail**.
2. Abre-se uma caixa de diálogo **E-mail** com o nome da pessoa no título, mostrando **Enviando para** com o endereço dela.
3. Opcionalmente, escolha um modelo salvo em **Carregar modelo (opcional)**.
4. Digite um **Assunto** e escreva a mensagem.
5. Clique em **Enviar e-mail**.

Para escrever a mensagem no seu próprio programa de e-mail, clique em **Abrir no meu aplicativo de e-mail**.

:::info
O envio pelo B1 usa as mesmas regras de aprovação e limites diários do e-mail para grupos. Se a sua igreja ainda não foi aprovada, a caixa de diálogo pede que você solicite uma revisão — nesse meio-tempo, você ainda pode clicar em **Abrir no meu aplicativo de e-mail**. Consulte [Ativar o e-mail para grupos na sua igreja](../groups/group-members.md#turning-on-group-email-for-your-church). Usuários sem permissão para editar membros de grupos vão direto para o aplicativo de e-mail ao clicar em **E-mail**.
:::

## Enviar SMS para uma pessoa

Se a sua igreja tiver um [provedor de SMS](../settings/church-settings.md#texting) conectado, você tiver permissão para enviar mensagens de texto e a pessoa tiver um número de celular, um botão **SMS** aparece ao lado de **E-mail**. Clique nele, digite a sua **Mensagem** e clique em **Enviar**. A caixa de diálogo mostra o número para o qual o SMS será enviado. Consulte [Enviar SMS para membros de grupos](../groups/group-members.md#texting-group-members) para saber como o envio de SMS funciona.

### Lembretes por SMS {#text-reminders}

Os lembretes de tarefas, eventos e atendimento só são enviados por SMS para pessoas que ativaram o recebimento de mensagens de texto. Com o mesmo provedor de SMS, a mesma permissão e o mesmo número de celular, o registro da pessoa mostra **Lembretes por SMS** abaixo do número de celular, com **Ativado** ou **Desativado**. Clique em **Ativar** para começar a enviar lembretes por SMS, ou em **Desativar** para parar. Trata-se da mesma chave que **Mensagens de texto** nas [Preferências de notificação](../../b1-church/getting-started/notification-preferences.md) da própria pessoa, de modo que qualquer um dos dois pode alterá-la. Quem respondeu SAIR às mensagens da sua igreja continua sem receber lembretes por SMS, mesmo com **Lembretes por SMS** ativado; o registro dessa pessoa mostra **Optou por não receber SMS** até que ela responda ENTRAR.

## Problemas de entrega {#delivery-problems}

Quando um e-mail, SMS ou notificação do aplicativo para uma pessoa falha, o B1 registra a falha. A equipe com permissão para editar pessoas vê a seção **Problemas de entrega** no perfil da pessoa, com as 25 falhas mais recentes, das mais novas para as mais antigas. Use-a para identificar um endereço de e-mail digitado errado, um número que não pode receber SMS ou um endereço que foi devolvido, e então corrija os dados de contato com **Editar**. As notificações do aplicativo não mostram um endereço, pois ele é apenas um código do dispositivo.

A seção fica oculta quando nada falhou.

## Documentos {#documents}

A seção **Documentos** no perfil de uma pessoa guarda arquivos e links particulares dela, como um certificado de batismo, um registro de aula de membresia ou um link para uma verificação de antecedentes. A equipe com permissão para visualizar pessoas pode ver a lista e baixar os arquivos. Enviar, adicionar links e excluir exigem permissão para editar pessoas.

**Para enviar um arquivo:**

1. No perfil da pessoa, localize **Documentos** e clique em **Enviar**.
2. Escolha o arquivo e clique em **Enviar**.

**Para adicionar um link:**

1. Clique em **Adicionar link**.
2. Digite um **Nome** e o **Endereço da web** (ele precisa começar com `http://` ou `https://`).
3. Clique em **Adicionar link**.

Cada arquivo mostra seu **Nome**, **Tamanho** e a data em que foi **Adicionado**, com uma ação **Baixar**; os links mostram **Abrir**. Clique em **Excluir** para remover um arquivo ou link (você será solicitado a confirmar, e a ação não pode ser desfeita). Uma linha abaixo da lista mostra quanto do limite de 100 MB por pessoa já foi usado.

:::info
Os documentos de pessoas são particulares. Eles são sempre armazenados no armazenamento do ChurchApps, mesmo que a sua igreja use um provedor próprio de [armazenamento de arquivos](../settings/church-settings.md), e cada download usa um link que expira após alguns minutos. Os documentos e links de uma pessoa são incluídos quando você exporta os dados dela pelo **Gerenciamento de dados**.
:::

## Trabalhar com formulários {#working-with-forms}

Você pode preencher formulários personalizados diretamente no perfil de uma pessoa. São formulários definidos pelo usuário, que você pode criar seguindo o guia [Criar formulários](../forms/creating-forms.md).

1. No perfil da pessoa, localize a seção **Formulários**. Ela lista cada formulário, indicando se foi **Enviado** ou **Não enviado**.
2. Clique no nome de um formulário para abri-lo (ou clique em **Todos os formulários** para ver a lista completa).
3. Clique no **ícone de edição** (lápis) do formulário, preencha os dados e clique em **Salvar**.

Depois que um formulário é enviado, clique no **ícone de impressão** ao lado dele para imprimir as respostas preenchidas daquela pessoa. Quando a pessoa tem um único envio de um formulário, o formulário mostra **Enviado** com a data acima das respostas.

Se um envio foi associado à pessoa errada, clique no ícone **Alterar pessoa** (duas setas) ao lado dele para movê-lo para outra pessoa ou desvinculá-lo. Consulte [Alterar a pessoa de um envio](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Formulários vinculados ao perfil de uma pessoa usam o tipo de formulário **Pessoas**. Se você precisar de um formulário independente (como uma inscrição em evento), consulte a opção [Formulário independente](../forms/creating-forms.md) no guia de formulários.
:::

:::tip
Se você só precisa acompanhar uma ou duas informações extras sobre as pessoas — uma data, um número, uma resposta sim/não —, use [Campos personalizados](../settings/custom-fields.md) em vez de um formulário. Eles são mais rápidos de preencher e podem ser pesquisados diretamente na Pesquisa avançada.
:::

## Gerenciar domicílios {#managing-households}

Os domicílios permitem vincular os membros de uma família. Isso é especialmente útil para o [check-in](../attendance/check-in.md), em que um dos pais pode fazer o check-in de todos os filhos de uma vez.

1. No perfil de uma pessoa, clique em **Editar** ao lado do título **Domicílio**, à esquerda.
2. O editor de domicílio será aberto. Selecione o **papel no domicílio** da pessoa atual (por exemplo, Responsável, Cônjuge, Filho, Outro).
3. Clique no ícone **Adicionar** para incluir outro membro do domicílio.
4. Em **Adicionar membro do domicílio**, digite o nome da pessoa na caixa de pesquisa e pressione **Enter** ou clique no ícone de pesquisa. (Antes de digitar, é exibida uma lista curta de **Pessoas recentes** — as pessoas que você escolheu com mais frequência em qualquer pesquisa de pessoas, seguidas das pessoas mais novas no B1.)
5. Quando a pessoa aparecer nos resultados, clique no nome dela ou no ícone de adicionar ao lado. A pesquisa continua aberta com os mesmos resultados, para que você possa adicionar vários familiares a partir de uma só busca pelo sobrenome. Pessoas que já estão no domicílio ficam fora dos resultados.
6. Escolha o papel no domicílio de cada novo membro e clique em **Salvar** para concluir a configuração do domicílio. Nada é salvo até que você clique em **Salvar**.

Se a pessoa ainda não estiver no B1, clique em **Adicionar nova pessoa** abaixo da pesquisa. Além de nome, título, e-mail e celular, a caixa de diálogo pede o **Papel no domicílio** (Responsável, Cônjuge, Filho ou Outro). A nova pessoa é criada e colocada neste domicílio com esse papel; clique em **Salvar** para concluir.

:::info O que os papéis do domicílio controlam
Quem tem o papel **Responsável** ou **Cônjuge** pode agir em nome dos membros do domicílio com o papel **Filho(a)** no aplicativo B1: responder às [solicitações de serviço](../../b1-church/plans/viewing-plans.md#your-childs-schedule), definir as datas de indisponibilidade e ver as tarefas deles. Eles também recebem as solicitações de serviço e os lembretes da criança. Isso para quando a data de nascimento da criança mostra que ela tem 18 anos, e nunca se aplica a um Responsável ou Cônjuge cuja data de nascimento mostre que ele tem menos de 18 anos. Verifique os papéis se um pai não consegue ver o filho, ou se alguém não deveria ter esse acesso.
:::
