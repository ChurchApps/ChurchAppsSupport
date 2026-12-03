---
title: "Criando Calendários"
description: "Crie um calendário no B1 Admin, conecte grupos ou importe arquivos .ics e gerencie os eventos, as inscrições e as anotações em um só lugar."
---

# Criando Calendários

<div class="article-intro">

Criar um calendário no B1 Admin permite montar uma visão curada de eventos, conectando um ou mais grupos. Os eventos são gerenciados pelos líderes de cada grupo, e o seu calendário exibe esses eventos em um só lugar. Administradores com acesso de edição podem adicionar ou editar eventos de qualquer grupo. Líderes de grupo que não são administradores só podem gerenciar eventos dos grupos que lideram.

</div>

## Vídeo de Treinamento

<YouTube id="UM-Wpzfrr-A" title="Criando Calendários, Eventos e Reservas de Salas no B1" next="Inscrições e Eventos Pagos no B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure os [grupos](../groups/creating-groups.md) cujos eventos você quer incluir no seu calendário
- Você precisa da permissão **Editar Conteúdo**

</div>

## Criando um Novo Calendário

1. No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Calendários** e clique em **Calendários**.
2. Clique em **Adicionar Calendário** no topo da página. O formulário de novo calendário abre abaixo da lista de calendários.
3. Informe o **Nome do Calendário** (por exemplo, "Eventos do Ministério de Jovens" ou "Calendário Principal da Igreja").
4. Clique em **Criar** para salvar o novo calendário.

Para renomear ou excluir um calendário depois, passe o cursor sobre a linha dele na página Calendários e clique em **Editar** (ou clique em **Editar** na página de detalhes do calendário).

## A Página de Detalhes do Calendário {#the-calendar-detail-page}

Depois de criar um calendário, clique no nome dele (ou passe o cursor sobre a linha e clique em **Gerenciar Eventos**) para abrir a página de detalhes. Essa página tem duas áreas principais:

- **Coluna da esquerda** -- O nome do calendário com as suas ações (**Novo Evento**, **Editar**, **Importar .ics**, **Imprimir** e **Código de incorporação**), um link para quaisquer aprovações pendentes e a lista **Grupos no Calendário**, que mostra quais grupos estão incluídos neste calendário. Clique em **Remover** ao lado de um grupo para tirá-lo do calendário.
- **Área principal** -- A visão **Eventos do Calendário**, com os eventos trazidos dos grupos conectados, e os botões **Assinar** e **Adicionar Grupo** acima dela. Use **Hoje**, **Voltar**, **Avançar** e as visões **Mês**, **Semana**, **Dia** e **Agenda** para navegar. Cada evento é desenhado na cor do seu grupo. As cores são escolhidas automaticamente, e um grupo mantém a mesma cor em todos os calendários.

Clique em **Imprimir** para obter um mês em formato imprimível. A impressão começa com o logotipo da sua igreja em fundo claro (da página [Aparência](../website/appearance.md), se você tiver definido um), o nome da igreja e o nome do calendário. Os nomes dos eventos quebram em mais linhas em vez de serem cortados, e as cores dos grupos são mantidas.

## Conectando Grupos

Os grupos que têm eventos no calendário aparecem automaticamente na lista **Grupos no Calendário**, do lado esquerdo da página de detalhes.

1. Clique em **Adicionar Grupo** acima do calendário para associar um grupo ao seu calendário.
2. Escolha o grupo em **Selecione um Grupo**. A lista inclui todos os grupos regulares da sua igreja (os grupos criados na página [Grupos](../groups/creating-groups.md)), não apenas os grupos de que você participa. As equipes de culto não aparecem na lista.
3. Escolha **Adicionar todos os eventos do grupo** ou **Adicionar eventos específicos** e clique em cada evento desejado no pequeno calendário que aparece ("Clique para adicionar"; um evento escolhido fica verde, e clicar nele de novo o desmarca). Somente os eventos **públicos** do grupo são oferecidos aqui. Se o grupo não tiver eventos públicos, a caixa diz "Nenhum evento encontrado".
4. Clique em **Salvar**.

Cada evento aparece no calendário apenas uma vez. Se você adicionar um grupo inteiro, quaisquer eventos dele que você já tivesse adicionado um a um serão incorporados à entrada do grupo, e escolher eventos específicos de um grupo que já está no calendário não acrescenta nada. Somente os grupos adicionados por inteiro aparecem em **Grupos no Calendário**.

### Importando um Arquivo .ics

Use **Importar .ics** para trazer eventos do Google Agenda, Outlook, Apple Agenda, Planning Center ou de qualquer outro programa que possa exportar um arquivo `.ics`.

1. Exporte o calendário do outro programa como um arquivo `.ics`.
2. Na página de detalhes do calendário, clique em **Importar .ics**. A caixa **Importar Calendário .ics** se abre.
3. Escolha o **Grupo** ao qual os eventos importados devem pertencer. Somente grupos regulares são listados.
4. Clique em **Escolher arquivo .ics** e selecione o arquivo, ou cole o texto do arquivo em **Ou cole o conteúdo .ics aqui**.
5. Clique em **Importar**. Uma mensagem como "42 eventos importados." confirma o resultado. Em seguida, o botão **Importar** fica desativado para esse arquivo, para que você não o importe duas vezes; escolha outro arquivo ou grupo para importar novamente.
6. Clique em **Fechar**.

Cada evento mantém do arquivo o título, a descrição, o local, o início e o término, o indicador de dia inteiro e a regra de repetição. Eventos sem título são chamados de "(sem título)", e até 500 eventos são importados de um único arquivo. Os eventos importados são criados como **Públicos** no grupo escolhido, e o grupo é adicionado a este calendário (como uma entrada de grupo inteiro), para que os eventos apareçam imediatamente. Se o arquivo não tiver eventos, você verá "Nenhum evento encontrado no arquivo."; se ele não puder ser lido, "Falha na importação. Verifique o conteúdo do arquivo."

:::info
Importar cria eventos reais no grupo, exatamente como se um líder os tivesse digitado. Para trazer um calendário que continua mudando, indique às pessoas um [link de assinatura](./curated-calendar.md#sharing-your-calendar) e importe apenas uma vez.
:::

### Removendo um Evento do Calendário

Clique em um evento no calendário e, em seguida, clique em **Remover do Calendário**. Isso apenas tira o evento deste calendário -- o evento em si continua no seu grupo. Se o evento está no calendário porque o grupo inteiro foi adicionado, remover esse evento tira todos os eventos daquele grupo deste calendário (os eventos continuam no grupo). Para excluir um evento de vez, exclua-o pelo [calendário do grupo](../groups/group-calendar.md).

:::tip
Conectar grupos ao seu calendário é uma forma poderosa de agregar eventos automaticamente. Quando um líder de grupo adiciona um evento ao seu [grupo](../groups/creating-groups.md), ele pode aparecer no calendário de toda a igreja sem nenhum trabalho extra da sua parte.
:::

:::info
Se você quer criar um único calendário que reúna eventos de muitos grupos da sua igreja, veja [Calendário Curado](./curated-calendar.md) para uma abordagem mais simples.
:::

## Adicionando e Editando Eventos {#adding-and-editing-events}

Clique em **Novo Evento** na página de detalhes do calendário para adicionar um evento, ou clique em um evento no calendário e depois em **Editar** para alterá-lo. O formulário **Novo Evento** / **Editar Evento** tem estes campos:

- **Grupo** -- O grupo ao qual o evento pertence. Os grupos regulares são listados; as equipes de culto não. Se a sua igreja tiver [modelos de evento](./rooms-resources.md#event-templates), também aparece uma caixa **Modelo**: escolha um para preencher **Título**, **Descrição**, **Salas** e **Recursos**, e para definir o **Término** a partir da duração do modelo (defina primeiro o **Início**; a duração é ignorada em um evento de dia inteiro). Escolha **(sem modelo)** para deixar o formulário como está.
- **Título**
- **Foto do evento** -- Clique em **Adicionar Foto** (ou na caixa de foto vazia) para escolher ou enviar uma imagem, recortada em um formato largo de 16:9. Clique em **Trocar Foto** para substituí-la, ou em **Remover Foto** para retirá-la. A foto é exibida no topo da página do evento no seu site e como o seu bloco quando um elemento de Calendário mostra **Próximos eventos** (veja [Exibindo Eventos no Seu Site](#showing-events-on-your-website)).
- **Descrição** -- Exibida na página do evento no seu site. Texto em negrito, listas e links são suportados.
- **Local** -- Opcional. Onde o evento acontece quando não é em uma das suas salas reservadas, por exemplo "Parque da Cidade, abrigo 3." Ele é exibido na caixa do evento no calendário, sob **Onde** na página do evento no seu site, e nos feeds de calendário e no arquivo de calendário do evento.
- **Início** e **Término**, **Repete** e **Visibilidade** (**Pública** ou **Privada**).
- **Dia inteiro** -- Ative para um evento sem horário definido. **Início** e **Término** passam a ser seletores de data, e o evento vai do início da primeira data até o fim da última.
- **Tags** -- Rótulos separados por vírgula, como `youth, students`. Um elemento de Calendário no seu site pode ser configurado para mostrar apenas eventos com determinada tag. Este é o mesmo campo **Tags** exibido nas configurações de inscrição do evento.
- **Quem pode ver anotações** e **Quem pode publicar anotações** -- Quem pode ler e adicionar anotações ao evento (veja [Anotações do Evento](#event-notes)). Escolha **Somente equipe** (o padrão), **Líderes do grupo** (líderes do grupo do evento) ou **Membros do grupo** (todas as pessoas do grupo do evento, incluindo os líderes).
- **Salas** e **Recursos** -- Reserve espaço e equipamentos para o evento. Cada lista mostra apenas salas ou recursos ativos, agrupados sob os títulos de suas categorias; uma sala mostra seus assentos e descrição sob o nome (por exemplo, *120 lugares · Projetor e piano*). Marque quantos precisar. Para um recurso que a sua igreja possui em mais de uma unidade, aparece abaixo da lista uma caixa **Quantidade**, com uma nota como *3 disponíveis*; informe quantos o evento precisa (nunca mais do que você possui). Depois de escolher uma sala ou recurso, você também pode adicionar **Preparação (min antes)** e **Desmontagem (min depois)**, ou ativar **Janela de reserva personalizada** -- veja [Reservando uma Sala ou Recurso](./availability.md#booking-a-room-or-resource). Um aviso lista quaisquer conflitos com outras reservas ou bloqueios antes de você salvar. Veja [Salas, Recursos e Agendamento](./rooms-resources.md) para configurar salas e recursos.
- **Lembretes** -- Expanda esta seção para enviar lembretes antes do evento. Veja [Lembretes de Eventos](./event-reminders.md).

**Grupo**, **Título**, **Início** e **Término** são obrigatórios para um novo evento, e o término deve ser posterior ao início. Clique em **Salvar**. Para excluir um evento, abra-o no editor e clique em **Excluir** (ao excluir um evento que se repete, será pedida a confirmação de que a série inteira será removida).

Um evento que um membro pediu por meio de **Solicitar um Evento** no aplicativo B1 não tem grupo. Ao editá-lo (por exemplo, a partir de [Aprovações](./approvals.md)), **Grupo** mostra **(sem grupo)** e você pode salvar sem escolher um, ou escolher um grupo, se ele pertencer a algum.

### Eventos Recorrentes {#repeating-events}

Marque **Repete** para que o evento se repita. Defina primeiro o **Início**, porque as opções de repetição são baseadas nele. Os campos de recorrência aparecem abaixo de **Tags**:

- **Intervalo** e **Frequência** -- Com que frequência o evento se repete: a cada *n* **Dias**, **Semanas** ou **Meses**. Por exemplo, 2 e **Semana** significa a cada duas semanas.
- Semanal -- Botões para os dias da semana (**D S T Q Q S S**). O dia da semana da data de início é escolhido para você; clique em outros para acrescentá-los.
- Mensal -- A caixa **Em** oferece **Mensal no dia** *N* (a mesma data em cada mês) ou **Mensal na** *segunda terça-feira* (o mesmo dia da semana em cada mês, calculado a partir da data de início).
- **Termina** -- **Nunca**, **Em** uma **Data final**, ou **Após** um número de **Ocorrências**.

O calendário desenha cada data da série, e as reservas de salas e recursos são verificadas quanto a conflitos em cada data. Para alterar ou remover uma única data depois, veja [Alterando Uma Data de um Evento Recorrente](#changing-one-date-of-a-recurring-event).

### Duplicando um Evento {#duplicating-an-event}

Para criar um evento semelhante sem digitar tudo de novo, clique no evento no calendário e depois em **Duplicar**. Abre-se um formulário **Novo Evento** preenchido com os dados do original:

- O título recebe "(Cópia)" no final.
- O início e o término passam para a data em que você clicou. Em um evento recorrente, essa é a ocorrência em que você clicou, e não a primeira data da série.
- A descrição, a foto, o local, o grupo, **Dia inteiro**, a visibilidade, as tags e as configurações de anotações são copiados.
- As mesmas salas e recursos são escolhidos, com suas quantidades, minutos de preparação e desmontagem e janela de reserva personalizada, se houver.

A cópia não se repete e não tem lembretes nem configurações de inscrição. Altere o que precisar e clique em **Salvar**. As reservas de salas e recursos da cópia são novos pedidos, então as que precisarem de aprovação vão para [Aprovações](./approvals.md), como qualquer outra reserva. Nada é salvo se você fechar o formulário sem salvar.



### Alterando Uma Data de um Evento Recorrente {#changing-one-date-of-a-recurring-event}

Ao clicar em uma data de um evento que se repete no calendário e depois em **Editar**, ao salvar ou excluir será perguntado quais datas alterar:

- **Somente esta data** -- Apenas a data em que você clicou. Ao salvar, essa data passa a ser um evento único com as suas alterações, e o restante da série permanece como estava. Ao excluir, somente essa data é removida, e as salas e recursos que a série reserva ficam livres para essa data, para que outros eventos possam reservá-los e o [Calendário de Disponibilidade](./availability.md) deixe de mostrá-los como ocupados.
- **Esta e todas as datas seguintes** -- A série termina no dia anterior à data em que você clicou. Ao salvar, as suas alterações iniciam uma nova série a partir dessa data; ao excluir, as datas restantes são removidas.
- **Todas as datas** -- A série inteira, como antes.

O formulário mostra a primeira data da série, mas **Somente esta data** e **Esta e todas as datas seguintes** movem as suas alterações de horário para a data em que você clicou. Uma data separada da série mantém as salas e recursos da série, recebe as suas próprias reservas e não copia os lembretes da série. Se você abrir um evento recorrente sem escolher uma data (por exemplo, a partir de **Aprovações**), o B1 pedirá sua confirmação, pois salvar atualiza todas as datas da série.

### Anotações do Evento {#event-notes}

Cada evento tem sua própria linha de anotações para planejamento e acompanhamento. Clique em um evento na página de detalhes do calendário; a caixa mostra os detalhes do evento (incluindo o **Local**, se houver), os lembretes e as **Anotações** abaixo, com os botões **Editar**, **Duplicar**, **Compartilhar**, **Gerenciar Inscrições** e **Remover do Calendário**. Digite uma anotação e publique-a para adicioná-la à linha.

A equipe com permissão para editar conteúdo ou administrar calendários sempre pode ler e publicar anotações de eventos. As configurações **Quem pode ver anotações** e **Quem pode publicar anotações** do evento definem se os líderes ou os membros do grupo do evento também podem.

### Exibindo Eventos no Seu Site {#showing-events-on-your-website}

Para colocar um calendário no seu site, adicione um elemento **Calendário** a uma página e escolha este calendário. O elemento pode mostrar um calendário mensal ou uma grade de blocos de próximos eventos, e pode ser limitado a eventos com uma tag. Os visitantes que clicam em um evento abrem a página própria dele. Veja [Usando o elemento Calendário](../website/page-editor.md#using-the-calendar-element).

## Habilitando a Inscrição em Eventos {#enabling-event-registration}

Você pode habilitar inscrições para qualquer evento do calendário, para que os membros se inscrevam pelo site ou pelo aplicativo B1.

1. Clique em um evento existente no calendário (crie-o primeiro, se necessário) e clique em **Gerenciar Inscrições**. A página de inscrições do evento se abre. (O botão **Ativar inscrições** na página **Inscrições** leva você aos seus calendários para escolher um evento.)
2. Clique em **Editar configurações** e, em seguida, ative **Habilitar Inscrições** no cartão **Configurações de Inscrição**.
3. Configure as opções de inscrição:
   - **Capacidade** (opcional) -- Defina um número máximo de inscrições. Deixe em branco para ilimitado.
   - **Inscrições Abrem** -- A data e a hora em que as inscrições ficam disponíveis.
   - **Inscrições Encerram** -- A data e a hora em que as inscrições são encerradas.
   - **Tags** -- Rótulos separados por vírgula (por exemplo, "jovens, retiro, VBS") para ajudar a categorizar os eventos com inscrição.
   - **Perguntas da Inscrição** -- Opcionalmente, anexe um [formulário](../forms/creating-forms.md) para que os inscritos respondam perguntas adicionais (restrições alimentares, tamanho de camiseta, contato de emergência etc.) como parte da inscrição. Escolha **Nenhum** para não fazer perguntas.
   - **Habilitar Lista de Espera** -- Quando o evento lotar, permita que inscritos adicionais entrem em uma lista de espera em vez de serem recusados. Veja [Inscrições Pagas](./paid-registrations.md#waitlist).
   - **Membros podem cancelar a própria inscrição** -- Ativado por padrão. Desative se os membros devem entrar em contato com a igreja para cancelar.
   - **Permitir pagamento posterior (dinheiro ou cheque)** -- Permite que os membros se inscrevam agora em um evento pago e paguem pessoalmente. Veja [Opções de Pagamento e Cancelamento](./paid-registrations.md#payment-and-cancellation-options).
   - **Mensagem de confirmação** -- Texto simples opcional, acrescentado ao e-mail de confirmação da inscrição, como instruções de chegada ou o que levar.
4. Clique em **Salvar Configurações**.

:::tip
Configurando o mesmo evento de novo? Clique em **Copiar configuração de outro evento** no topo do cartão de configurações para copiar capacidade, lista de espera, tags, perguntas, tipos de participante, seleções e códigos de desconto de um evento anterior. Veja [Copiando a Configuração de Outro Evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Para eventos pagos, a mesma página de configurações permite definir **Tipos de Participante** com preço, **Seleções** opcionais (complementos) e **Códigos de Desconto**, com o pagamento recebido pelo provedor de doações da sua igreja. Veja [Inscrições Pagas](./paid-registrations.md) para o passo a passo completo.

Depois que a inscrição estiver habilitada, os membros verão um botão **Inscrever-se neste Evento** ao visualizar o evento no [B1.church ou no aplicativo B1](../../b1-church/events/registering.md). Se você anexou um formulário, os inscritos verão uma etapa de **Perguntas** durante a inscrição, e as respostas ficam salvas junto com a inscrição.

:::info
As Perguntas da Inscrição só funcionam com formulários que **não** estão marcados como Restritos. Um formulário restrito é ignorado automaticamente durante a inscrição, em vez de ser exibido; por isso, use um formulário não restrito ao anexar perguntas a um evento.
:::

### Compartilhando o Link de um Evento {#sharing-an-event-link}

Para convidar pessoas que não estão no banco de dados da sua igreja, compartilhe a própria página do evento. Clique no evento no calendário e clique em **Compartilhar**, ou clique em **Compartilhar** na página de inscrição do evento. Uma caixa mostra o link do evento e um QR code: clique no ícone de cópia para copiar o link, ou clique em **Baixar PNG** para salvar o QR code para um panfleto ou slide. Qualquer pessoa com o link pode ver o evento, adicioná-lo ao seu calendário e, quando as inscrições estiverem ativas, inscrever-se como convidada apenas com nome e e-mail.

Um evento **Privado** continua fora do calendário do seu site, mas ainda pode ser compartilhado depois que as inscrições forem ativadas. Um evento privado sem inscrições não tem página pública, por isso não tem o botão **Compartilhar**.

No aplicativo B1, os eventos do calendário de um grupo têm um link **Compartilhar** que abre a folha de compartilhamento do telefone com o mesmo link.

### Gerenciando Inscrições

No menu Jump, escolha **Calendários > Inscrições** para ver todos os eventos com inscrição habilitada e o quanto cada um está lotado; em seguida, clique em um evento para trabalhar a sua lista: adicionar participantes, filtrar por situação ou tipo, ver respostas, exportar um CSV e cancelar, restaurar, promover ou excluir inscrições. A lista exige a permissão **Ver Inscrições**, e alterá-la exige **Editar Inscrições**. Veja [Gerenciando Inscrições](./managing-registrations.md) para o passo a passo completo e [Inscrições Pagas](./paid-registrations.md) para pagamentos e reembolsos.

:::tip
Use a barra de progresso de capacidade na página de Inscrições para acompanhar a rapidez com que os eventos estão lotando. A barra fica vermelha quando um evento atinge ou ultrapassa a capacidade.
:::

## Próximos Passos

- [Calendário Curado](./curated-calendar.md) -- Crie um calendário que reúna vários grupos
- [Gerenciando Inscrições](./managing-registrations.md) -- Trabalhe a lista: adicione participantes, filtre, exporte, cancele, restaure e promova
- [Inscrições Pagas](./paid-registrations.md) -- Tipos de participante, seleções complementares, códigos de desconto, pagamentos e listas de espera
- [Lembretes de Eventos](./event-reminders.md) -- Lembre membros do grupo ou inscritos antes do evento
- [Guia de Inscrição em Eventos](../guides/event-registration.md) -- Passo a passo para configurar a inscrição em eventos
- [Visão Geral dos Calendários](./index.md) -- Volte para a visão geral dos calendários
