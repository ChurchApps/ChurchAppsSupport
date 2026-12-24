---
title: "Criando Formulários"
description: "Crie formulários personalizados no B1 Admin para inscrições em eventos, pesquisas e fichas de visitantes, e compartilhe-os por link, QR code ou impressão."
---

# Criando Formulários

<div class="article-intro">

Crie formulários personalizados para coletar informações da sua congregação. Você pode criar formulários para inscrições em eventos, pesquisas, fichas de visitantes, solicitações de membresia e muito mais. Os formulários podem ser vinculados a pessoas no seu banco de dados ou usados como páginas independentes, com URL pública própria.

</div>

## Vídeo de Treinamento

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de Começar</h4>

- Para formulários de **Pessoas** (vinculados a registros de pessoas), você precisa primeiro de [pessoas cadastradas no seu banco de dados](../people/adding-people.md).
- Para formulários que coletam **pagamentos**, você precisa ter o [Stripe configurado para ofertas online](../donations/online-giving-setup.md).

</div>

## Criando um Novo Formulário

1. Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin), expanda **Pessoas** e clique em **Formulários**.
2. Clique em **Adicionar Formulário**.
3. Digite um **nome** para o seu formulário.
4. Escolha o tipo do formulário na lista suspensa **Associar a** (o texto de ajuda diz "Formulários de pessoas são preenchidos a partir do registro de uma pessoa. Escolha Independente para obter um link compartilhável."):
   - **Pessoas** — Associa as respostas aos [registros de pessoas](../people/adding-people.md) do seu banco de dados. Formulários de pessoas são preenchidos a partir do registro de uma pessoa, por isso não recebem um link compartilhável.
   - **Independente** — Cria um formulário autônomo com URL pública própria, ideal para inscrições externas. Somente formulários independentes oferecem [foto de cabeçalho](#adding-a-header-photo), [QR code](#sharing-a-form-with-a-qr-code), [grupo vinculado](#linking-a-form-to-a-group) e **Criar um registro de pessoa a partir das respostas**.
5. Para um formulário independente, você pode preencher as demais [propriedades](#configuring-form-properties) agora ou depois.
6. Clique em **Salvar** para criar o formulário.

Seu novo formulário aparecerá na lista. Clique nele para começar a adicionar perguntas.

## Imprimindo um Formulário em Branco {#printing-a-blank-form}

Precisa de uma cópia em papel para entregar -- para uma ficha de visitante na recepção, ou um formulário que alguém sem acesso à internet possa preencher à mão? Clique em **Imprimir** ao lado de um formulário na lista principal de Formulários para abrir uma prévia de **Imprimir Formulário** e, em seguida, clique em **Imprimir**. Os campos em branco são impressos com uma linha ou uma caixa de seleção para cada pergunta, para que as pessoas possam preenchê-los à mão: uma caixa para perguntas de **Área de Texto**, as caixas **Sim** e **Não** para perguntas **Sim/Não**, um marcador redondo para cada opção em **Múltipla Escolha** e um quadrado para cada opção em **Caixa de Seleção**. As perguntas obrigatórias são marcadas com um asterisco, e as perguntas de **Pagamento** são omitidas da cópia em papel, pois só podem ser pagas online. No topo da página aparece o logotipo da sua igreja (o **Logotipo para Fundo Claro** de [Site > Aparência](../website/appearance.md), caso você tenha enviado um), com o nome da igreja abaixo, seguido do nome do formulário. Não há outras opções de impressão -- imprima o formulário inteiro ou nada.

## Compartilhando um Formulário com QR Code {#sharing-a-form-with-a-qr-code}

Formulários independentes têm um link **QR Code** ao lado deles na lista principal de Formulários (formulários arquivados não). Clique nele para abrir um QR code da URL pública do formulário, com o link exibido abaixo. Clique em **Baixar PNG** para salvar o código como imagem, que pode ser impressa em boletins ou exibida em slides. Quem o ler abre o formulário no celular.

Para exibir um formulário independente em um site hospedado fora do B1, abra o formulário, clique em **Código de incorporação** e siga [Incorporando o B1 no Seu Próprio Site](../website/embedding.md).

## Adicionando Perguntas {#adding-questions}

1. Abra o seu formulário e vá para a aba **Perguntas**.
2. Clique em **Adicionar Pergunta**.
3. Selecione um **Tipo de Campo**:
   - **Título** — Um título de seção que divide um formulário longo em partes (veja [Adicionando Títulos de Seção](#adding-section-headings))
   - **Caixa de Texto** — Para respostas curtas de texto
   - **Número Inteiro** e **Decimal** — Para números
   - **Data** — Para seleção de datas
   - **Sim/Não** — Para uma resposta sim ou não
   - **E-mail** — Para endereços de e-mail
   - **Telefone** — Para entrada de telefone
   - **Área de Texto** — Para respostas mais longas
   - **Múltipla Escolha** — Para escolher uma entre várias opções
   - **Caixa de Seleção** — Para marcar qualquer número de opções
   - **Pagamento** — Para cobrar pagamentos
   - **Envio de Arquivo** — Para um documento ou foto, como uma carteira de motorista (veja [Coletando Arquivos](#collecting-files)). Só aparece depois que sua igreja conectar o próprio armazenamento.
4. Digite um **Título** e uma **Descrição** opcional para a pergunta. A descrição aparece abaixo da pergunta quando as pessoas preenchem o formulário, por isso use-a para dicas como "Inclua quaisquer alergias que devemos conhecer." As descrições podem ter até 255 caracteres e aceitam Markdown: `**negrito**`, `*itálico*`, listas e links como `[nossa política](https://example.com)`.
5. Preencha os campos extras do tipo escolhido:
   - Para perguntas de texto, número, data, e-mail e telefone, um **Texto de exemplo** opcional mostra um texto de exemplo dentro da caixa vazia.
   - Para **Múltipla Escolha** e **Caixa de Seleção**, adicione cada opção em **Opções**: digite um **Valor** (o que é salvo) e um **Texto** (o que as pessoas veem) e clique no botão de adicionar. Clique no ícone de remover para tirar uma opção. As opções são exibidas na ordem em que foram listadas: use as setas para cima e para baixo de uma linha para movê-la ou, quando houver duas ou mais, clique em **Ordenar A–Z** no topo da lista para colocá-las em ordem alfabética pelo texto (números são ordenados numericamente, então 2 vem antes de 10). A nova ordem é salva junto com a pergunta.
   - Para **Pagamento**, escolha o **Fundo** para onde o dinheiro vai e o **Valor**. Marque **Deixar o respondente escolher o valor** para transformar esse valor em uma sugestão que a pessoa que preenche o formulário pode alterar; se ela digitar 0, o formulário é enviado sem pagamento.
6. Marque **Exigir resposta para esta pergunta** se o campo for obrigatório. (As perguntas de pagamento não têm essa opção.)
7. Clique em **Salvar**.
8. Repita para adicionar mais perguntas.

A aba **Perguntas** lista cada pergunta com o seu tipo e se ela é obrigatória. Clique no título de uma pergunta para editá-la, ou clique em **Excluir** no formulário da pergunta e confirme para removê-la. Use as setas **Mover para cima** e **Mover para baixo** de uma linha para alterar a ordem em que as perguntas aparecem.

Para adicionar uma pergunta semelhante a uma que você já tem, clique no ícone de cópia (**Duplicar pergunta**) na linha dela. A cópia, com o mesmo tipo, descrição e opções, é colocada logo abaixo da original com "(cópia)" depois do título, e abre para edição para que você altere o que for necessário.

:::warning
O tipo de campo **Pagamento** exige que o Stripe esteja configurado. Se você ainda não configurou as ofertas online, veja [Configuração de Ofertas Online](../donations/online-giving-setup.md) antes de adicionar campos de pagamento. Pessoas que pagam em um formulário sem fazer login devem marcar a verificação **Não sou um robô** antes que o cartão seja aceito.
:::

### Mostrar uma pergunta somente quando ela se aplica {#conditional-questions}

Você pode deixar um formulário mais curto mostrando uma pergunta somente depois que a pessoa der determinada resposta, por exemplo, perguntando "Quais são as alergias?" apenas quando "Seu filho tem alergias?" for respondida com **Sim**.

1. Coloque primeiro a pergunta que decide. Só perguntas anteriores na lista podem ser usadas como condição.
2. Clique no título da pergunta que você quer ocultar até que ela seja necessária (ou adicione uma nova).
3. Em **Condição**, escolha a pergunta anterior. Perguntas do tipo **Título**, **Pagamento** e **Upload de arquivo** não podem ser escolhidas.
4. Em **Resposta**, escolha a resposta que deve fazer esta pergunta aparecer. Para perguntas de **Sim/Não**, **Múltipla escolha** e **Caixas de seleção**, você pode escolher uma resposta específica ou deixar em qualquer resposta. Para outros tipos, como uma caixa de texto, a pergunta aparece assim que algo for digitado.
5. Clique em **Salvar**.

As condições podem se encadear: uma pergunta que também é condicional pode decidir se uma pergunta posterior aparece. Se uma pergunta estiver oculta, todas as perguntas que dependem dela também ficam ocultas.

### Coletando Arquivos {#collecting-files}

Uma pergunta de **Envio de Arquivo** permite que a pessoa que preenche o formulário anexe um arquivo **PDF**, **JPG** ou **PNG** de até 10 MB, como uma cópia de carteira de motorista ou de certificado de trabalho com crianças para uma inscrição de voluntário. Isso só funciona quando sua igreja conectou o próprio **Google Drive**, **Dropbox** ou **OneDrive** em [Configurações > Armazenamento de Arquivos](../settings/church-settings.md#file-storage), de modo que o tipo **Envio de Arquivo** aparece na lista **Tipo de Campo** assim que o armazenamento estiver conectado. Os arquivos são salvos de forma privada nesse armazenamento e nunca são compartilhados publicamente. Visitantes que não fizeram login também podem enviar arquivos, após a mesma verificação **Não sou um robô** que o formulário já pede. Depois de **Enviar**, o botão mostra um indicador de carregamento e diz **Enviando…**, e cada pergunta de **Envio de Arquivo** mostra uma barra de progresso com a porcentagem enviada até que o arquivo tenha sido carregado.

Na tabela de respostas e em cada resposta, a resposta mostra o nome do arquivo como um link. A equipe que gerencia o formulário pode clicar nele para abrir o arquivo: com Dropbox ou OneDrive, ele abre por meio de um link de validade curta; com o Google Drive, ele abre no Drive, por isso entre com a conta Google que conectou o armazenamento (ou com uma conta com quem a pasta **Arquivos B1** foi compartilhada). A exportação CSV mostra o nome do arquivo, e as perguntas de **Envio de Arquivo** são omitidas do [formulário impresso](#printing-a-blank-form). Os arquivos permanecem no seu armazenamento até que a resposta seja excluída. Se sua igreja desconectar o armazenamento depois, as pessoas verão "Envios de arquivos não estão disponíveis para este formulário no momento." ao enviar um formulário com uma pergunta de Envio de Arquivo.

### Adicionando Títulos de Seção {#adding-section-headings}

Escolha o tipo de campo **Título** para dividir um formulário longo em seções, como "Informações de Contato" ou "Dados Médicos". Digite o **Título** do cabeçalho e, opcionalmente, uma **Descrição** com instruções para essa seção. Os títulos não têm texto de exemplo e não podem ser obrigatórios.

No formulário, um título aparece como um título de seção com a descrição logo abaixo, e no [formulário impresso](#printing-a-blank-form) ele é impresso como um título com uma linha embaixo. Títulos não coletam resposta, por isso são omitidos da tabela de respostas, do resumo e da exportação CSV.

## Gerenciando Membros do Formulário {#managing-form-members}

Formulários independentes têm uma aba **Membros do Formulário** para dar acesso a esse formulário específico.

1. Abra o seu formulário e vá para a aba **Membros do Formulário**.
2. Em **Adicionar Pessoa**, pesquise uma pessoa e clique no ícone de adicionar ao lado do nome dela. Novos membros começam como **Somente Visualização**.
3. Na coluna **Permissão**, clique no papel desejado:
   - **Administrador** — Pode editar o formulário e ver todas as respostas.
   - **Somente Visualização** — Pode ver as respostas, mas não pode editar o formulário.
4. Ative **Notificação por e-mail** para quem deve receber um e-mail sempre que o formulário for enviado.

Para remover alguém do formulário, clique em **Remover** na linha dela e confirme. Para saber como os membros do formulário se comparam com as permissões gerais da igreja **Administrador de Formulários** e **Editar Formulários**, e o que cada um pode ver, leia [Acesso e Permissões de Formulários](./form-access.md).

## Vinculando um Formulário a um Grupo {#linking-a-form-to-a-group}

Você pode vincular qualquer formulário independente a um grupo -- por exemplo, um formulário de pedido de oração para um pequeno grupo, ou uma autorização médica para uma viagem de jovens:

1. Abra o formulário e clique em **Editar Formulário** (ou clique em **Editar** ao lado do formulário na lista de Formulários).
2. Em **Grupo vinculado**, selecione o grupo, ou deixe em **Nenhum**.
3. Clique em **Salvar**.

Depois que um formulário está vinculado:

- **Membros do grupo** veem o formulário em uma seção **Formulários** na página do grupo no B1.church enquanto ele estiver aberto, com um botão **Preencher** que o abre (veja [Detalhes do Grupo](../../b1-church/groups/group-details.md#linked-forms)).
- **Líderes do grupo** também veem formulários fechados e podem ler as respostas de cada envio e imprimi-las (um envio ou **Imprimir tudo**). Os líderes só podem visualizar as respostas -- não podem editar o formulário, a menos que também sejam [membros do formulário](#managing-form-members).
- **No B1 Admin**, a página do grupo mostra uma seção **Formulários vinculados** que lista cada formulário vinculado como **Aberto** ou **Fechado**. Ela aparece para os líderes do grupo e para pessoas que podem administrar formulários. Veja [Membros do Grupo](../groups/group-members.md#linked-forms).

Um formulário está fechado quando está fora do período de disponibilidade. Formulários arquivados não são exibidos na página do grupo.

### Adicionando Automaticamente os Respondentes a um Grupo {#automatically-adding-submitters-to-a-group}

Vincular um formulário a um grupo não adiciona ninguém automaticamente. Para incluir todos os respondentes na lista do grupo vinculado, marque também **Criar um registro de pessoa a partir das respostas** nas configurações do formulário e clique em **Salvar**.

Sempre que alguém envia o formulário, a pessoa encontrada ou recém-criada é adicionada ao grupo (membros que já fazem parte do grupo são ignorados). Isso é útil em casos como um formulário de inscrição em acampamento que deve montar automaticamente a lista do grupo do acampamento.

### Enviando um E-mail de Acompanhamento {#sending-a-follow-up-email}

Com **Criar um registro de pessoa a partir das respostas** marcado, você também pode enviar um e-mail a cada pessoa que enviar o formulário. Preencha **Assunto do e-mail de acompanhamento** e **Corpo do e-mail de acompanhamento** nas configurações do formulário. Você pode usar os marcadores `{firstName}` e `{churchName}` em ambos. O e-mail só é enviado quando os dois campos estão preenchidos.

Adicione o marcador `{answers}` ao corpo para incluir uma cópia do que a pessoa enviou: uma tabela com cada pergunta e a resposta. Perguntas Sim/Não exibem **Sim** ou **Não**, as respostas de múltipla escolha e caixa de seleção mostram o texto da opção que as pessoas viram, e títulos e perguntas deixadas em branco são ignorados. `{answers}` só funciona no corpo; no assunto ele é removido.

:::info
Os e-mails de acompanhamento só são enviados depois que sua igreja for aprovada para enviar e-mails de grupo, e contam para o limite diário de e-mails da igreja. Veja [Ativando o E-mail de Grupo para Sua Igreja](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplicando um Formulário {#duplicating-a-form}

Para reutilizar um formulário como ponto de partida para um novo, clique em **Duplicar** ao lado do formulário na lista de Formulários e confirme. Uma mensagem **Formulário duplicado** aparece, e o B1 cria uma cópia exata do formulário -- incluindo todas as perguntas -- que você pode então renomear e editar de forma independente.

:::tip
A duplicação é útil para eventos recorrentes em que as perguntas de inscrição permanecem as mesmas de um ano para o outro. Duplique o formulário do ano passado, atualize o nome e as datas, e você está pronto.
:::

## Configurando as Propriedades do Formulário {#configuring-form-properties}

Você pode atualizar o nome e as configurações do formulário a qualquer momento: abra o formulário e clique em **Editar Formulário** no lado esquerdo da página, ou clique em **Editar** ao lado do formulário na lista de Formulários. O lado esquerdo da página do formulário mostra o tipo do formulário (**Pessoas** ou **Independente**) e, para formulários independentes, se ele é **Público** ou **Restrito** e a sua **URL pública** exclusiva, que você pode compartilhar com qualquer pessoa.

As configurações de **Editar Formulário** são:

- **Nome do Formulário** -- O nome exibido no B1 Admin e no topo do formulário.
- **Descrição** *(Independente)* -- Texto exibido acima das perguntas na página pública do formulário, útil para explicar às pessoas a finalidade do formulário antes de elas começarem a preenchê-lo. Aceita Markdown, então você pode usar `**negrito**`, `*itálico*`, listas e links. A formatação aparece na página pública do formulário, na página do formulário no B1 Admin e no formulário impresso. Texto simples com quebras de linha continua igual ao que era antes.
- **Foto de Cabeçalho** *(Independente)* -- Veja [Adicionando uma Foto de Cabeçalho](#adding-a-header-photo).
- **Acesso ao Formulário** *(Independente)* -- **Público** permite que qualquer pessoa com o link preencha o formulário; **Restrito** exige que as pessoas façam login no site da sua igreja antes de abri-lo. Veja [Quem Pode Preencher um Formulário](./form-access.md#who-can-fill-in-a-form).
- **Definir período de disponibilidade do formulário** *(Independente)* -- Escolha **Sim** e defina uma **Data de início da disponibilidade** e uma **Data de término da disponibilidade** para aceitar respostas somente entre essas datas (a data final conta por completo). Fora desse período, o formulário fica fechado, embora quem gerencia o formulário ainda possa enviá-lo.
- **Mensagem de agradecimento** -- O que as pessoas veem depois de enviar (veja abaixo).
- **Modo de exibição** -- **Padrão** mostra todas as perguntas em uma única página; **Conversacional (uma pergunta por vez)** avança pelas perguntas uma a uma.
- **Criar um registro de pessoa a partir das respostas** *(Independente)*, **Grupo vinculado** e os campos de e-mail de acompanhamento -- Veja [Vinculando um Formulário a um Grupo](#linking-a-form-to-a-group) e [Enviando um E-mail de Acompanhamento](#sending-a-follow-up-email).

Clique em **Salvar** para manter as alterações. Para remover um formulário permanentemente, clique em **Excluir** nas configurações do formulário e confirme; para mantê-lo, mas ocultá-lo da lista, [arquive-o](./index.md#what-you-can-do).

### Adicionando uma Foto de Cabeçalho {#adding-a-header-photo}

Formulários independentes podem exibir uma **Foto de Cabeçalho** no topo do formulário. Nos detalhes do formulário, clique na caixa da foto ou em **Adicionar Foto** e, em seguida, escolha ou envie uma imagem (ela é recortada no formato 16:9). Clique em **Salvar**. A foto aparece abaixo do nome do formulário, acima da descrição, na página da URL pública do formulário e em qualquer lugar onde o formulário esteja incorporado com o elemento **Formulário** do site. Use **Alterar Foto** para substituí-la ou **Remover** para retirá-la.

Use o campo **Mensagem de agradecimento** para definir o que as pessoas veem depois de enviar o formulário, inclusive na página da URL pública do formulário. Se você deixá-lo em branco, elas verão "Obrigado por enviar o formulário!" Para saber o que os membros veem ao abrir um formulário Público ou Restrito, e onde aparecem os envios anteriores deles, veja [Preenchendo Formulários](../../b1-church/getting-started/filling-out-forms.md) e [Meus Formulários](../../b1-church/getting-started/my-forms.md).

:::tip
Formulários independentes são ótimos para inscrições em eventos. Compartilhe a URL pública por e-mail, redes sociais ou incorpore o formulário diretamente no site da sua igreja.
:::

:::info
Para incorporar um formulário no seu site do B1, acesse o editor do site, adicione uma nova seção e selecione o elemento **Formulário**. Depois, escolha o formulário que deseja exibir. Veja [Gerenciando Páginas](../website/managing-pages.md) para mais detalhes sobre a edição do seu site.
:::
