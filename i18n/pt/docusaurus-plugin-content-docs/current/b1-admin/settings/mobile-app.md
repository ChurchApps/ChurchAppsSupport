---
title: "Configurações do Aplicativo Móvel"
description: "Configure as abas de navegação, os blocos da tela inicial, o aviso de login, as instruções de solicitação de eventos, as cores do aplicativo, as notificações push e as configurações de privacidade do diretório de membros do aplicativo de membros B1.church no B1 Admin."
---

# Configurações do Aplicativo Móvel

<div class="article-intro">

A página Configurações do Aplicativo Móvel permite configurar as abas de navegação que aparecem na **experiência móvel do B1.church (PWA)** para os membros da sua igreja. Você controla quais abas ficam visíveis, para onde levam e como são exibidas.

</div>

## Vídeo de Treinamento

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
As abas configuradas aqui aparecem no B1 App, que os membros podem [instalar como Progressive Web App (PWA)](../../b1-church/getting-started/installing-pwa.md). Compartilhe com os membros a página de instalação da sua igreja — `https://yourchurchname.b1.church/mobile/install` —, que os orienta a instalar o aplicativo no próprio dispositivo, sem precisar baixar nada na App Store ou no Google Play. A caixa **Link de instalação** no topo da página Portal do membro traz esse link e um QR code (veja [Compartilhando o Link de Instalação](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Antes de Começar</h4>

- **Navegação** e **Notificações Push** exigem a permissão **Editar Conteúdo**; **Tema do App**, **Portal do membro** e **B1 CheckIn** exigem **Editar Configurações da Igreja**; **Rótulos** exige **Editar Presença**. Veja [Funções e Permissões](./roles-permissions.md) se você não tiver acesso.
- Configure primeiro as suas [Configurações da Igreja](./church-settings.md), incluindo o nome da igreja e a identidade visual

</div>

## Acessando as Configurações de Navegação

1. No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo) e expanda **Mobile**.
2. Clique em **Navegação** (`/mobile/navigation`). Você precisa da permissão **Editar Conteúdo** para vê-la. Abrir `/mobile` diretamente leva a esta página quando você tem essa permissão, e à página **Tema do App** caso contrário.
3. A lista **Abas do App** mostra as abas atuais na ordem em que aparecem. Cada linha exibe o ícone ou a foto da aba, o nome, um selo com a visibilidade e o que ela abre: o endereço, no caso de uma aba **URL Externa**; o tipo, para as demais abas; ou **Pasta · 3 abas** (o número de abas que ela contém), no caso de uma pasta. As abas dentro de uma pasta ficam recuadas abaixo dela. O aviso acima da lista lembra que as três primeiras abas aparecem na barra de abas do celular e as demais ficam em **Mais**.

O menu Mobile também contém **Tema do App**, **Portal do membro**, **B1 CheckIn**, **Rótulos** e **Notificações Push**. Tema do App e Portal do membro são explicados abaixo; veja [Notificações Push](#push-notifications) para agendar notificações. **B1 CheckIn** reúne as configurações do totem: cadastro de visitantes por QR code, o [aviso de check-in](../attendance/check-in.md#check-in-announcement) que as famílias veem antes de escolher quem registrar, e o tema do totem. Veja [Check-In](../attendance/check-in.md).

## Adicionando uma Nova Aba {#adding-a-new-tab}

1. Clique no botão **Adicionar Aba** no topo da página.
2. Preencha os dados da aba:
   - **Nome da Aba** -- O rótulo que aparece na aba (por exemplo, "Sermões" ou "Ofertas").
   - **Ícone** -- Clique no botão de ícone no final da caixa **Nome da Aba** (com o rótulo **Alterar**) para abrir o seletor de ícones e escolher um. Uma nova aba começa com um ícone de link; escolha outro se preferir.
   - **Imagem** -- Clique em **Selecionar Imagem** (ou **Alterar Imagem**) para dar uma foto à aba. A foto é recortada em 16:9 quando você a escolhe e salva com até 1280 × 720 pixels; então comece com uma imagem de pelo menos esse tamanho e mantenha palavras e logotipos longe das bordas. Abas com foto aparecem como blocos de foto na tela Início do aplicativo -- veja [Blocos da Tela Inicial](#home-screen-tiles). Para remover a foto, clique em **Remover Imagem** e salve; a aba passa a aparecer como uma aba comum, e não como bloco da tela Início.
   - **Tipo da Aba** -- **Bíblia**, **Transmissão ao Vivo**, **Versículo do Dia**, **Sermões**, **Check-in**, **Doação**, **Diretório de Membros**, **Meus Grupos**, **Oportunidades de Voluntariado**, **Planos de Culto**, **Músicas**, **Inscrições**, **Solicitações**, **URL Externa**, **Página Interna** ou **Pasta**. **Músicas** abre uma lista pesquisável de todas as músicas da sua biblioteca (em **Serviços > Músicas**); ao tocar em uma música, aparecem a letra e os acordes, os arquivos e o áudio, na mesma visualização que um plano usa (veja [Biblioteca de Músicas](/docs/b1-church/plans/songs) para saber o que os membros veem). **Inscrições** abre as inscrições em eventos do membro; **Solicitações** abre Minhas Solicitações, onde o membro pode pedir um evento e acompanhar o status de pedidos anteriores. Defina a Visibilidade como Usuários Logados ou Membros e Equipe para essas abas, pois elas exigem um membro autenticado. Para **Músicas**, escolha Membros da Equipe de Culto ou Grupos Específicos (como a equipe de louvor) para limitar quem vê a biblioteca de músicas.
   - **URL** -- Exibido nas abas **URL Externa**: o endereço da web que a aba abre.
   - **Página** -- Exibido nas abas **Página Interna**: escolha uma das páginas do seu site.
   - **Nome curto de navegação (opcional)** -- Um nome mais curto para a barra de abas do celular e o cabeçalho do computador, com até 24 caracteres, para um **Nome da aba** longo que seria cortado (por exemplo, "Grupos" para "Meus pequenos grupos"). A caixa mostra uma prévia na largura de uma aba de celular. A página **Mais** do aplicativo e os leitores de tela ainda usam o **Nome da aba** completo. Aparece para tipos de aba integrados e pastas, mas não para abas **URL externa**, **Página interna** ou **Versículo do dia**, nem para abas dentro de uma pasta.
   - **Aba pai** -- Coloque a aba dentro de uma aba **Pasta**, ou deixe em **Nenhuma (nível superior)**. Veja [Onde Essas Abas Aparecem](#where-these-tabs-appear).
   - **Visibilidade** -- Quem pode ver esta aba: **Todos (incluindo anônimos)**, **Usuários Logados**, **Membros e Equipe**, **Somente Equipe**, **Membros da Equipe de Culto** ou **Grupos Específicos...** (depois marque os grupos em **Selecionar Grupos:**). Para uma aba **Diretório de Membros**, isso controla apenas quem vê a própria aba; quem pode abrir o diretório é definido por **Mostrar no Diretório** na página Portal do membro (veja [Configurações do Diretório de Membros e Mensagens](#member-directory--messaging-settings)).
3. Clique em **Salvar Aba** para adicioná-la ao aplicativo (o botão mostra **Salvando...** enquanto trabalha), ou em **Cancelar** para descartar. Uma aba movida para dentro ou para fora de uma pasta vai para o final da nova lista.

## Editando uma Aba Existente

1. Clique no ícone de editar (lápis) em uma aba na lista **Abas do App**.
2. Atualize o nome, o ícone, a imagem, o tipo ou as configurações de visibilidade da aba.
3. Clique em **Salvar Aba** para aplicar as alterações. Para remover a aba, clique em **Excluir Aba** no final do formulário e confirme. Excluir uma pasta, ou mudar o **Tipo da Aba** de uma pasta para outro tipo, move as abas dela de volta para o nível superior.

## Reordenando as Abas

Você pode alterar a ordem em que as abas aparecem no aplicativo móvel. Use as setas **Mover para cima** e **Mover para baixo** em cada aba para reorganizá-las. As abas dentro de uma pasta se movem apenas dentro dessa pasta. A ordem exibida nesta página é a mesma que os membros verão no aplicativo.

:::info
Algumas abas podem aparecer automaticamente quando certas condições são atendidas -- por exemplo, uma aba de Transmissão ao Vivo pode aparecer quando uma transmissão está ativa. As abas adicionadas manualmente dão a você controle total sobre o que os membros veem o tempo todo.
:::

:::tip
Mantenha o número de abas sob controle. Entre três e cinco abas funcionam bem para a maioria das igrejas. Abas demais podem deixar a navegação confusa para os membros.
:::

## Tema do App {#app-theme}

**Mobile > Tema do App** (`/mobile/theme`) define as cores usadas pelo B1 App, pelo portal do membro e pelo totem de check-in. Você precisa da permissão **Editar Configurações da Igreja**.

1. Expanda **Modo Claro** ou **Modo Escuro**.
2. Para cada cor -- **Fundo**, **Superfície**, **Primária**, **Contraste da Primária** (texto em botões e cabeçalhos com a cor primária), **Secundária** e **Cor do Texto** -- clique na amostra para escolher uma cor, ou digite-a na caixa **Hex**. A **Prévia** abaixo mostra um cabeçalho, um cartão com texto secundário, um botão ao lado de um **Desabilitado** e uma **Aba selecionada** como aparece na barra de abas do aplicativo. Se uma cor estiver difícil de ler sobre o fundo (contraste menor que 4,5 para 1), uma nota acima da prévia indica qual é, por exemplo *Ajuste a Cor do Texto ou o fundo dela para atingir uma taxa de contraste de texto de 4,5 para 1.* O próprio aplicativo também troca por uma cor legível (branco, preto ou um tom mais escuro ou mais claro) sempre que uma cor salva ficaria difícil de ler sobre o fundo.
3. Clique em **Salvar**.

Clique em **Restaurar Padrões** para colocar as cores padrão de volta no formulário e, em seguida, em **Salvar** para mantê-las. O tema **Personalizado** do próprio B1 Admin também usa a cor **Primária** do modo claro -- veja [Gerenciando Seu Perfil](../profile/managing-profile.md). O totem do B1 Checkin sempre usa as cores do **Modo Claro** -- veja [Exibição do Totem](../../b1-checkin/getting-started/kiosk-display.md#colors).

Para estilizar o aplicativo do membro além dessas cores, expanda **CSS do aplicativo**, digite o seu CSS e clique em **Salvar**. Ele se aplica somente dentro do aplicativo do membro, não no seu site nem no quiosque de check-in. O **CSS personalizado** do seu site (em **Site > Aparência**) não se aplica no aplicativo, então os estilos do aplicativo ficam aqui. Comece cada regra com `.mobileAppRoot` (por exemplo, `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Apague a caixa e clique em **Salvar** para removê-lo. **Redefinir para os padrões** não limpa essa caixa.

Para executar seus próprios scripts no aplicativo de membros, expanda **JavaScript do aplicativo**. Até que você altere esta caixa e salve, ela mostra o **HTML personalizado** do seu site (em **Site > Aparência**), e o aplicativo continua executando-o, como sempre fez. Depois que você alterar a caixa e clicar em **Salvar**, o aplicativo executa apenas o que está nesta caixa e não executa mais o HTML personalizado do site, então os dois podem ser diferentes. Use o mesmo formato do HTML personalizado, com o código dentro de tags `<script>`. Ele roda somente dentro do aplicativo de membros, não no seu site. Salvar a caixa vazia significa que nenhum script é executado no aplicativo. Scripts que alteram telas do aplicativo dependem de como essas telas são construídas, o que pode mudar à medida que o aplicativo melhora; por isso, escreva-os para não fazer nada quando um elemento estiver ausente.

## Compartilhando o Link de Instalação {#sharing-the-install-link}

A página **Portal do membro** (`/mobile/b1-mobile`) abre com a caixa **Link de instalação**, que contém o link da página de instalação do aplicativo da sua igreja. Os membros abrem esse link no celular para obter o aplicativo.

1. No menu de atalhos, expanda **Mobile** e clique em **Portal do membro**.
2. Na caixa **Link de instalação** no topo, clique no link para abrir você mesmo a página de instalação, ou clique em **Copiar** para copiá-lo (o botão mostra **Copiado** por um instante) e colá-lo em um e-mail, mensagem de texto ou publicação em redes sociais.
3. Clique em **QR Code** para exibir um QR code do link. Clique em **Baixar PNG** para salvá-lo como imagem, ou clique no ícone de cópia sob o código para copiar o link. Clique em **Fechar** quando terminar.

Quem ler o código cai na página de instalação do aplicativo da sua igreja.

:::tip
Coloque o QR code no boletim ou em um slide antes ou depois do culto, para que as pessoas possam instalar o aplicativo na hora.
:::

## Configurações do Diretório de Membros e Mensagens {#member-directory--messaging-settings}

O item **Portal do membro**, na mesma seção Mobile (`/mobile/b1-mobile`, com o título **Configurações do portal**), reúne as configurações que regem o diretório de membros e as mensagens privadas na experiência do B1.church. Você precisa da permissão **Editar Configurações da Igreja**. Altere qualquer uma das configurações abaixo e clique em **Salvar** na parte inferior da página:

- **Grupo de Aprovação do Diretório** -- O grupo que analisa as atualizações do diretório de membros e as [solicitações de exclusão de conta](../profile/account-deletion.md) antes que elas tenham efeito.
- **Mostrar no Diretório** -- Quem pode abrir o diretório de membros e quem aparece nele: **Somente Administradores**, **Membros e Acima** (o padrão), **Frequentadores Regulares e Acima** ou **Visitantes e Acima**. Pessoas cujo status de membro esteja abaixo do nível escolhido não veem o diretório e não aparecem nele. **Somente Administradores** fecha o diretório para todos, exceto para a equipe com a permissão Pessoas > Ver (o status de membro Equipe sozinho não basta), que sempre pode abrir o diretório e ver todos, independentemente desta configuração. Visitantes nunca são incluídos, pois quem se cadastra online começa como visitante.
- **Diretório abre em** -- Se o diretório lista primeiro **Pessoas** (o padrão) ou **Núcleos familiares**. Os membros podem alternar entre as duas opções.
- **Preferência de Visibilidade** -- Define o padrão de toda a igreja para membros que ainda não escolheram a própria configuração. **Endereço**, **Telefone** e **E-mail** têm cada um sua própria lista suspensa (todas começam em **Membros**), com os mesmos cinco níveis disponíveis em todos os lugares onde a visibilidade é configurada:
  - **Todos** -- visível para qualquer pessoa, inclusive visitantes anônimos
  - **Membros** -- visível apenas para pessoas com um registro de Membro ou Equipe
  - **Somente Grupos** -- visível apenas para pessoas que compartilham um grupo com esta pessoa, além da equipe
  - **Líderes dos Meus Grupos e Equipe** -- visível apenas para líderes de um grupo do qual esta pessoa faz parte, além da equipe
  - **Somente Equipe** -- visível apenas para a equipe (quem tiver o status de membro Equipe ou a permissão Pessoas > Ver) e para a própria pessoa

  "Equipe" nesses níveis significa quem tem o status de membro Equipe ou a permissão Pessoas > Ver. As alterações de grupo têm efeito imediato: quem entra em um grupo, ou é nomeado líder de um grupo, pode ver os dados **Somente Grupos** ou **Líderes dos Meus Grupos e Equipe** dos membros desse grupo sem precisar sair e entrar novamente na conta.

  Os membros podem substituir esses padrões para o próprio registro na aba **Privacidade** do perfil, no PWA do B1.church -- veja [Editando Seu Perfil](/docs/b1-church/getting-started/me-page).
- **Idade Mínima para Mensagens Privadas** -- Um controle de segurança infantil. O B1 não abre uma **nova** conversa privada quando qualquer uma das duas pessoas está abaixo dessa idade, com base na data de nascimento (o papel na família é usado como alternativa quando não há data de nascimento cadastrada). Pessoas abaixo da idade continuam totalmente visíveis no diretório -- apenas a mensagem direta é bloqueada, **nos dois sentidos**, para todos, inclusive a equipe. Conversas em grupo e o envio de mensagens aos pais de uma criança continuam funcionando. As opções são Desligado, 13, 16 ou 18; o padrão é **18**. As conversas existentes não são afetadas. Para bloquear mensagens privadas de uma pessoa específica, independentemente da idade, marque **Desabilitar mensagens privadas** no formulário de [Dados Pessoais](../people/adding-people.md#editing-details) dela; isso funciona mesmo quando esta configuração está Desligada.

:::tip
Como a verificação de idade mínima depende das datas de nascimento, certifique-se de que as datas de nascimento das crianças da sua congregação estejam preenchidas. Esta configuração pertence à mesma família de controles de segurança infantil dos [controles de segurança do check-in](../attendance/checkin-safety.md).
:::

### Prompt de Login na Tela Inicial {#home-screen-sign-in-prompt}

Visitantes que abrem a [tela Início](/docs/b1-church/getting-started/navigating#home) do aplicativo sem fazer login veem um breve aviso -- por padrão, *"Entre para ver seus grupos, ofertas e muito mais."* -- ao lado de um botão **Entrar**. As configurações **Prompt de login na tela inicial**, na mesma página Portal do membro (`/mobile/b1-mobile`), permitem alterá-lo:

- **Mostrar prompt de login na tela inicial do aplicativo** -- Desative esta opção para ocultar da tela Início tanto o aviso quanto o botão **Entrar**. Os visitantes ainda podem fazer login pelo menu do aplicativo.
- **Texto do prompt de login** -- Substitua o texto padrão pela sua própria mensagem (até 150 caracteres). Deixe em branco para usar o padrão. Esta caixa fica desabilitada enquanto o prompt estiver desativado.

Clique em **Salvar** para aplicar. Uma mensagem **Salvo** confirma a alteração. Ao salvar, as configurações em cache do aplicativo são atualizadas, e a mudança aparece na próxima vez que a tela Início for carregada.

### Instruções de Solicitação de Eventos {#event-request-instructions}

Membros que abrem **Solicitar um Evento** no aplicativo (veja [Solicitando Eventos e Salas](../../b1-church/events/requesting-events.md)) veem um breve aviso no topo da página. Por padrão, ele diz *"A equipe aprovará cada sala e item."* A configuração **Página de solicitação de eventos**, na página Portal do membro (`/mobile/b1-mobile`), permite substituí-lo:

- **Instruções de solicitação de eventos** -- Seu próprio texto, de até 1.000 caracteres, exibido no lugar do padrão. Use-o para diretrizes de reserva, a antecedência necessária ou os termos que os membros aceitam ao fazer uma solicitação. Deixe em branco para manter a frase padrão.

Clique em **Salvar** para aplicar. As solicitações em si são analisadas em [Aprovações de Calendário](../calendars/approvals.md).

### Blocos da Tela Inicial {#home-screen-tiles}

As abas que têm uma foto (veja **Imagem** em [Adicionando uma Nova Aba](#adding-a-new-tab)) aparecem na [tela Início](/docs/b1-church/getting-started/navigating#home) do aplicativo como blocos de foto, em uma seção com o nome da sua igreja. Isso inclui uma aba Versículo do Dia, se você lhe der uma foto. As abas com foto continuam aparecendo também na barra de abas.

Nos celulares, os layouts em grade e as abas com foto dentro de uma pasta mostram a foto inteira em 16:9, como na prévia do B1 Admin. Os layouts com rolagem usam blocos um pouco mais estreitos, então uma pequena parte é cortada da esquerda e da direita. Abas exibidas em lista têm uma pequena miniatura quadrada do centro da foto.

A configuração **Blocos da tela inicial**, na mesma página Portal do membro (`/mobile/b1-mobile`), controla como esses blocos são organizados. Escolha um **Layout**:

- **Grade** -- Dois blocos por linha (o padrão). Quando o número de blocos é ímpar, o primeiro bloco ocupa a largura total.
- **Linha com rolagem** -- Uma linha de blocos que os membros deslizam para o lado.
- **Rolagem (automática)** -- A mesma linha lateral, mas que também se move sozinha, avançando um bloco a cada quatro segundos e voltando ao primeiro bloco depois do último. Ela pausa enquanto um membro toca, passa o cursor sobre a linha ou navega até ela pelo teclado, e retoma alguns segundos depois. Em dispositivos configurados para reduzir movimento, a linha fica parada e funciona como **Linha com rolagem**.
- **Lista** -- Uma lista com uma pequena miniatura da foto ao lado do nome de cada aba.
- **Grade e lista** -- As três primeiras abas com foto em grade, com o primeiro bloco ocupando a largura total, e as três seguintes listadas abaixo, com uma pequena miniatura ao lado de cada nome. Quando há mais de três, o título da seção mostra um link **Todas**, que abre a página **Mais** do aplicativo, listando todas as abas.
- **Rolagem (automática) e lista** -- Todas as abas com foto na linha de avanço automático descrita acima, com as três primeiras também listadas abaixo, e o mesmo link **Todas** quando há mais de três.

Nos dois layouts com rolagem, quando há mais blocos do que cabem na largura da tela, uma fileira de pontos aparece sob os blocos, um para cada bloco, com o ponto do bloco atual preenchido. Os membros podem tocar em um ponto para ir até aquele bloco.

Clique em **Salvar** para aplicar.

### Seções da Tela Inicial {#home-screen-sections}

Membros logados sempre veem seu próprio histórico de presença e os formulários enviados na [página Eu](/docs/b1-church/getting-started/me-page). As opções **Seções da tela inicial**, na mesma página Portal do membro (`/mobile/b1-mobile`), podem mostrá-los também na tela Início:

- **Mostrar Minha Presença na Início** -- Adiciona a seção **Minha Presença**, com quantas vezes o membro compareceu nos últimos 90 dias, suas duas visitas mais recentes e um link **Histórico** para a lista completa de presenças.
- **Mostrar Meus Formulários na Início** -- Adiciona a seção **Meus Formulários**, com os dois envios de formulário mais recentes do membro e um link **Todos os formulários**.

Ambas vêm desativadas por padrão. Uma seção só aparece para membros logados que tenham pelo menos um registro para exibir.

- **Mostrar Notícias na Início** -- Adiciona a seção **Notícias** logo abaixo da saudação, que exibe suas cinco publicações mais recentes de [blog](../website/blog.md) como cartões com foto, em uma linha que se move sozinha. Tocar em um cartão abre a publicação completa dentro do aplicativo, e um link **Todas as notícias** lista suas publicações recentes (veja [Notícias](/docs/b1-church/content/news) para a visão do membro). Depois de ativada, **Somente estas categorias** permite marcar uma ou mais categorias do blog (por exemplo, *Avisos* e *Eventos*) para que apenas publicações dessas categorias apareçam; escolha **Todas as publicações** para desmarcar tudo e exibir tudo. As notícias aparecem para todos que abrem o aplicativo, logados ou não, pois as publicações do blog são públicas no seu site. Vêm desativadas por padrão e só aparecem quando há pelo menos uma publicação publicada.

### Versículo do Dia {#verse-of-the-day}

Ative **Mostrar o Versículo do Dia sobre uma imagem na Início** para colocar uma imagem atrás do versículo na [tela Início](/docs/b1-church/getting-started/navigating#home) do aplicativo, com o versículo em branco por cima. A imagem muda todos os dias para combinar com o versículo. Vem desativada por padrão, o que mostra o versículo como texto simples, e só tem efeito se o seu aplicativo tiver uma aba Versículo do Dia. Se a imagem não puder ser carregada, os membros veem o texto simples.

Ative **Adicionar o nome da igreja às imagens compartilhadas do Versículo do Dia** para colocar o nome da sua igreja na parte inferior da imagem do [Versículo do Dia](/docs/b1-church/content/verse-of-the-day) sempre que alguém a compartilhar ou baixar pelo aplicativo ou pelo seu site. Vem desativada por padrão.

Clique em **Salvar** para aplicar.

## Notificações Push {#push-notifications}

**Mobile > Notificações Push** (`/mobile/notifications`) envia ou agenda uma notificação push para pessoas que têm o aplicativo B1 instalado com as notificações ativadas. Você precisa da permissão **Editar Conteúdo** para enviar a todos, ou **Editar Membros do Grupo** para enviar a um grupo.

1. Clique em **Enviar Notificação**.
2. Escolha o **Público**: **Todos com o aplicativo**, ou um dos seus grupos. O B1 mostra quantas pessoas a notificação alcançará e quantas têm as notificações desativadas; você fica de fora do seu próprio envio.
3. Digite um **Título** (até 80 caracteres) e uma **Mensagem** (até 240 caracteres), e opcionalmente um **URL do link ou folheto** (um endereço `https` ou um caminho dentro do aplicativo, como `/groups`) e um **URL da imagem** (um endereço `https`), os mesmos campos de uma [notificação de grupo](../groups/group-members.md#sending-push-notifications-to-group-members). Uma prévia abaixo dos campos mostra como a notificação será exibida.
4. Em **Quando**, mantenha **Enviar agora**, ou escolha **Agendar para depois** e selecione uma data e hora futura em **Enviar em**.
5. Clique em **Enviar Notificação** (ou **Agendar Notificação**).

A página lista as notificações **Agendadas** (com **Editar**, **Enviar agora** e **Cancelar** em cada uma; ao editar, você pode alterar o texto, os links e o horário, mas não o **Público**, e o botão mostra **Salvar Alterações**) e as **Recentes**, com seu status, como *Enviada: 12 de 15*, *Cancelada* ou *Perdida (o horário de envio passou)*. Clique em **Remover** para tirar uma notificação concluída da lista, ou em **Limpar tudo** para remover todas as enviadas, com falha e canceladas. Os horários são exibidos no [fuso horário](./church-settings.md#time-zone) da sua igreja ou, se ela não tiver um configurado, no do seu computador. Quem vai receber uma notificação agendada é determinado novamente no momento do envio.

Uma notificação com mais de 30 minutos de atraso quando o B1 tenta enviá-la é marcada como *Perdida* e não é enviada; uma que falhe três vezes mostra *Falhou* com o erro. Remover uma notificação da lista não a retira de quem já a recebeu. Quando uma push não tem link, tocar nela abre a lista de notificações do aplicativo, no caso de uma push para toda a igreja, ou a página do grupo, no caso de uma push de grupo. Membros que desativaram **Anúncios da Igreja** nas suas [preferências de notificação](../../b1-church/getting-started/notification-preferences.md) não recebem essas pushes, sejam elas enviadas a todos ou a um grupo.

## Onde Essas Abas Aparecem {#where-these-tabs-appear}

As abas que você configura aqui são exibidas no **PWA do B1.church**, que os membros instalam a partir de qualquer página em `https://yourchurchname.b1.church`. As alterações feitas nesta página são refletidas na próxima vez que um membro abrir o aplicativo.

No celular, a barra de abas inferior mostra **Início**, até três das suas abas e **Mais**; no computador, o cabeçalho mostra até cinco, quantas couberem na janela. Uma aba com **Nome curto de navegação** usa esse nome nos dois lugares. As telas integradas (como Sermões, Ofertas ou Grupos) recebem essas vagas primeiro, e as abas **Página interna** preenchem as vagas que sobrarem. As abas **URL externa** e **Versículo do dia** nunca recebem uma vaga. Todas as abas, inclusive as que não cabem, aparecem na página **Mais** do aplicativo.

As abas colocadas dentro de uma aba **Pasta** são a exceção: elas aparecem somente na tela da própria pasta, que os membros abrem tocando nela. Essa tela mostra cada aba que tem imagem como um banner de foto em largura total, com as abas sem imagem listadas abaixo. Uma pasta que não contenha abas visíveis para o membro fica oculta para ele. Veja [Abas de Pasta](../../b1-church/getting-started/navigating.md#folder-tabs). Veja [Navegando no B1App](../../b1-church/getting-started/navigating.md) para saber o que os membros veem.

## Próximos Passos

- [Configurações da Igreja](./church-settings.md) -- Configure as informações e a identidade visual da sua igreja
- [Funções e Permissões](./roles-permissions.md) -- Gerencie o acesso da sua equipe
- [Check-In](../attendance/check-in.md) -- A página **B1 CheckIn**: cadastro de visitantes por QR code, o aviso de check-in e o tema do totem
- [Rótulos de Check-in](../attendance/labels.md) -- Crie as etiquetas de identificação e os comprovantes de retirada que o totem imprime
- [Solicitando Eventos e Salas](../../b1-church/events/requesting-events.md) -- O que os membros veem na página Solicitar um Evento
