---
title: "Criando calendários"
description: "Crie um calendário no B1 Admin, conecte grupos ou importe arquivos .ics e gerencie seus eventos, inscrições e anotações em um só lugar."
---

# Criando calendários

<div class="article-intro">

Criar um calendário no B1 Admin permite montar uma visão selecionada de eventos conectando um ou mais grupos. Os eventos são gerenciados pelos líderes de cada grupo, e o seu calendário exibe esses eventos em um só lugar. Administradores com acesso de edição podem adicionar ou editar eventos de qualquer grupo. Líderes de grupo que não são administradores só podem gerenciar eventos dos grupos que lideram.

</div>

## Vídeo de treinamento

<YouTube id="kJRCaFK2deU" title="Criando calendários, eventos e reservas de salas no B1" next="Inscrições em eventos e eventos pagos no B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Configure os [grupos](../groups/creating-groups.md) cujos eventos você quer incluir no seu calendário
- Você precisa da permissão **Editar conteúdo**

</div>

## Criando um novo calendário

1. No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), expanda **Calendários** e clique em **Calendários**.
2. Clique em **Adicionar calendário** no topo da página. O formulário de novo calendário abre abaixo da lista de calendários.
3. Digite um **Nome do calendário** (por exemplo, "Eventos do Ministério Jovem" ou "Calendário Principal da Igreja").
4. Clique em **Criar** para salvar o novo calendário.

Para renomear ou excluir um calendário depois, passe o mouse sobre a linha dele na página Calendários e clique em **Editar** (ou clique em **Editar** na página de detalhes do calendário).

## A página de detalhes do calendário {#the-calendar-detail-page}

Depois de criar um calendário, clique no nome dele (ou passe o mouse sobre a linha e clique em **Gerenciar eventos**) para abrir a página de detalhes. Esta página tem duas áreas principais:

- **Coluna esquerda** -- O nome do calendário com suas ações (**Novo evento**, **Editar**, **Importar .ics**, **Imprimir** e **Código de incorporação**), um link para aprovações pendentes e a lista **Grupos no calendário**, que mostra quais grupos estão incluídos neste calendário. Clique em **Remover** ao lado de um grupo para tirá-lo do calendário.
- **Área principal** -- A visão **Eventos do calendário**, com eventos trazidos dos grupos conectados, e os botões **Assinar** e **Adicionar grupo** acima dela. Use **Hoje**, **Voltar**, **Avançar** e as visões **Mês**, **Semana**, **Dia** e **Agenda** para navegar. Cada evento é desenhado na cor do seu grupo. As cores são escolhidas automaticamente, e um grupo mantém a mesma cor em todos os calendários.

Clique em **Imprimir** para obter um mês imprimível. A impressão começa com o logotipo claro da sua igreja (definido em [Aparência](../website/appearance.md), se você tiver escolhido um), o nome da igreja e o nome do calendário. Os nomes dos eventos quebram em mais linhas em vez de serem cortados, e as cores dos grupos são mantidas.

## Conectando grupos

Grupos que têm eventos no calendário aparecem automaticamente na lista **Grupos no calendário**, no lado esquerdo da página de detalhes.

1. Clique em **Adicionar grupo** acima do calendário para associar um grupo ao seu calendário.
2. Escolha o grupo em **Selecione um grupo**. A lista inclui todos os grupos regulares da sua igreja (os grupos criados na página [Grupos](../groups/creating-groups.md)), não apenas os grupos de que você participa. Equipes de culto não aparecem na lista.
3. Escolha **Adicionar todos os eventos do grupo**, ou **Adicionar eventos específicos** e clique em cada evento que quiser no pequeno calendário que aparece ("Clique para adicionar"; um evento escolhido fica verde, e clicar nele novamente o desmarca). Somente os eventos **públicos** do grupo são oferecidos aqui. Se o grupo não tiver eventos públicos, a caixa diz "Nenhum evento encontrado".
4. Clique em **Salvar**.

Cada evento aparece no calendário apenas uma vez. Se você adicionar um grupo inteiro, quaisquer eventos dele que você já tiver adicionado individualmente serão incorporados à entrada do grupo, e escolher eventos específicos de um grupo que já está no calendário não adiciona nada novo. Somente grupos adicionados por inteiro aparecem em **Grupos no calendário**.

### Importando um arquivo .ics

Use **Importar .ics** para trazer eventos do Google Agenda, Outlook, Apple Agenda, Planning Center ou de qualquer outro programa que possa exportar um arquivo `.ics`.

1. Exporte o calendário do outro programa como um arquivo `.ics`.
2. Na página de detalhes do calendário, clique em **Importar .ics**. A janela **Importar calendário .ics** abre.
3. Escolha o **Grupo** ao qual os eventos importados devem pertencer. Somente grupos regulares são listados.
4. Clique em **Escolher arquivo .ics** e selecione o arquivo, ou cole o texto do arquivo em **Ou cole aqui o conteúdo .ics**.
5. Clique em **Importar**. Uma mensagem como "42 eventos importados." confirma o resultado. O botão **Importar** fica desativado para esse arquivo, para que você não o importe duas vezes; escolha outro arquivo ou grupo para importar novamente.
6. Clique em **Fechar**.

Cada evento mantém do arquivo o título, a descrição, o local, o início e o término, a marcação de dia inteiro e a regra de repetição. Eventos sem título são chamados de "(sem título)", e até 500 eventos são importados de um único arquivo. Os eventos importados são criados como **Públicos** no grupo escolhido, e o grupo é adicionado a este calendário (como uma entrada de grupo inteiro) para que os eventos apareçam imediatamente. Se o arquivo não tiver eventos, você verá "Nenhum evento encontrado no arquivo."; se ele não puder ser lido, "Falha na importação. Verifique o conteúdo do arquivo."

:::info
Importar cria eventos reais no grupo, exatamente como se um líder os tivesse digitado. Para trazer um calendário que continua mudando, informe as pessoas sobre um [link de assinatura](./curated-calendar.md#sharing-your-calendar) e importe apenas uma vez.
:::

### Removendo um evento do calendário

Clique em um evento no calendário e depois em **Remover do calendário**. Isso apenas tira o evento deste calendário -- o evento em si continua no seu grupo. Se o evento está no calendário porque o grupo inteiro foi adicionado, remover esse evento tira todos os eventos daquele grupo deste calendário (os eventos continuam no grupo). Para excluir um evento de vez, exclua-o pelo [calendário do grupo](../groups/group-calendar.md).

:::tip
Conectar grupos ao seu calendário é uma forma poderosa de reunir eventos automaticamente. Quando um líder de grupo adiciona um evento ao seu [grupo](../groups/creating-groups.md), ele pode aparecer no calendário de toda a igreja sem nenhum trabalho extra da sua parte.
:::

:::info
Se você quiser criar um único calendário que reúna eventos de muitos grupos da sua igreja, veja [Calendário selecionado](./curated-calendar.md) para uma abordagem simplificada.
:::

## Adicionando e editando eventos {#adding-and-editing-events}

Clique em **Novo evento** na página de detalhes do calendário para adicionar um evento, ou clique em um evento no calendário e depois em **Editar** para alterá-lo. O formulário **Novo evento** / **Editar evento** tem estes campos:

- **Grupo** -- O grupo ao qual o evento pertence. Grupos regulares são listados; equipes de culto não. Se a sua igreja tiver [modelos de evento](./rooms-resources.md#event-templates), também aparece uma caixa **Modelo**: escolha um para preencher o **Título**, a **Descrição**, as **Salas** e os **Recursos**, e para definir o **Término** a partir da duração do modelo (defina primeiro o **Início**; a duração é ignorada para um evento de dia inteiro). Escolha **(sem modelo)** para deixar o formulário como está.
- **Título**
- **Foto do evento** -- Clique em **Adicionar foto** (ou na caixa vazia de foto) para escolher ou enviar uma imagem, recortada no formato largo 16:9. Clique em **Trocar foto** para substituí-la, ou em **Remover foto** para retirá-la. A foto aparece no topo da página do evento no seu site e como miniatura quando um elemento Calendário exibe **Próximos eventos** (veja [Mostrando eventos no seu site](#showing-events-on-your-website)).
- **Descrição** -- Exibida na página do evento no seu site. Texto em negrito, listas e links são suportados.
- **Local** -- Opcional. Onde o evento acontece quando não é em uma das salas reservadas, por exemplo "Parque da Cidade, abrigo 3." Ele é mostrado na janela do evento no calendário, em **Onde** na página do evento no seu site, e nos feeds de calendário e no arquivo de calendário do evento.
- **Início** e **Término**, **Repete** e **Visibilidade** (**Público** ou **Privado**).
- **Dia inteiro** -- Ative para um evento sem horário definido. **Início** e **Término** passam a ser seletores de data, e o evento vai do início da primeira data até o fim da última.
- **Etiquetas** -- Rótulos separados por vírgula, como `jovens, estudantes`. Um elemento Calendário no seu site pode ser configurado para mostrar apenas eventos com determinada etiqueta. Este é o mesmo campo **Etiquetas** que aparece nas configurações de inscrição do evento.
- **Quem pode ver as anotações** e **Quem pode publicar anotações** -- Quem pode ler e incluir anotações no evento (veja [Anotações do evento](#event-notes)). Escolha **Somente equipe** (o padrão), **Líderes de grupo** (líderes do grupo do evento) ou **Membros do grupo** (todos no grupo do evento, incluindo seus líderes).
- **Salas** e **Recursos** -- Reserve espaço e equipamentos para o evento. Cada lista mostra apenas salas ou recursos ativos, agrupados sob seus títulos de categoria; uma sala mostra seus assentos e descrição abaixo do nome (por exemplo *Assentos 120 · Projetor e piano*). Marque quantos precisar. Para um recurso que sua igreja possui em mais de uma unidade, uma caixa de **Quantidade** aparece abaixo da lista com uma nota como *3 disponíveis*; informe quantos o evento precisa (nunca mais do que você possui). Depois que uma sala ou recurso é escolhido, você também pode adicionar **Preparação (min antes)** e **Limpeza (min depois)**, ou ativar **Janela de reserva personalizada** -- veja [Reservando uma sala ou recurso](./availability.md#booking-a-room-or-resource). Um aviso lista quaisquer conflitos com outras reservas ou bloqueios antes de você salvar. Veja [Salas, recursos e agendamento](./rooms-resources.md) para configurar salas e recursos.
- **Lembretes** -- Expanda esta seção para enviar lembretes antes do evento. Veja [Lembretes de evento](./event-reminders.md).

**Grupo**, **Título**, **Início** e **Término** são obrigatórios para um novo evento, e o término precisa ser depois do início. Clique em **Salvar**. Para excluir um evento, abra-o no editor e clique em **Excluir** (excluir um evento recorrente pede que você confirme que a série inteira será removida).

Um evento solicitado por um membro pelo **Solicitar um evento** no aplicativo B1 não tem grupo. Quando você editar um deles (por exemplo, pelas [Aprovações](./approvals.md)), **Grupo** mostra **(sem grupo)** e você pode salvar sem escolher um, ou escolher um grupo se ele pertencer a algum.

### Eventos recorrentes {#repeating-events}

Marque **Repete** para fazer o evento se repetir. Defina primeiro o **Início**, porque as opções de repetição são baseadas nele. Os campos de recorrência aparecem abaixo de **Etiquetas**:

- **Intervalo** e **Frequência** -- Com que frequência ele se repete: a cada *n* **Dias**, **Semanas** ou **Meses**. Por exemplo, 2 e **Semana** significa a cada duas semanas.
- Semanal -- Botões para os dias da semana (**D S T Q Q S S**). O dia da semana da data de início é escolhido para você; clique em outros para adicionar.
- Mensal -- A caixa **Em** oferece **Mensal no dia** *N* (a mesma data em cada mês) ou **Mensal no** *segundo terça-feira* (o mesmo dia da semana em cada mês, calculado a partir da data de início).
- **Termina** -- **Nunca**, **Em** uma **Data final**, ou **Após** um número de **Ocorrências**.

O calendário desenha cada data da série, e as reservas de salas e recursos são verificadas quanto a conflitos em cada data. Para alterar ou remover uma única data depois, veja [Alterando uma data de um evento recorrente](#changing-one-date-of-a-recurring-event).

### Duplicando um evento {#duplicating-an-event}

Para criar um evento semelhante sem digitar tudo de novo, clique no evento no calendário e clique em **Duplicar**. Um formulário **Novo evento** abre, preenchido a partir do original:

- O título recebe "(Cópia)" no final.
- O início e o término são movidos para a data em que você clicou. Para um evento recorrente, essa é a ocorrência em que você clicou, e não a primeira data da série.
- A descrição, a foto, o local, o grupo, **Dia inteiro**, a visibilidade, as etiquetas e as configurações de anotações são copiados.
- As mesmas salas e recursos são escolhidos, com suas quantidades e quaisquer minutos de preparação e limpeza ou janela de reserva personalizada.

A cópia não se repete e não tem lembretes nem configurações de inscrição. Altere o que for necessário e clique em **Salvar**. As reservas de salas e recursos dela são novas solicitações, então as que precisarem de aprovação vão para as [Aprovações](./approvals.md) como qualquer outra reserva. Nada é salvo se você fechar o formulário sem salvar.



### Alterando uma data de um evento recorrente {#changing-one-date-of-a-recurring-event}

Quando você clica em uma data de um evento recorrente no calendário e depois em **Editar**, ao salvar ou excluir, o sistema pergunta quais datas alterar:

- **Apenas esta data** -- Somente a data em que você clicou. Ao salvar, essa data se torna um evento único próprio com as suas alterações, e o restante da série permanece como estava. Ao excluir, somente essa data é removida, e as salas e recursos que a série reserva ficam livres para essa data, para que outros eventos possam reservá-los e o calendário de [Disponibilidade](./availability.md) não os mostre mais como ocupados.
- **Esta e todas as datas seguintes** -- A série termina no dia anterior à data em que você clicou. Ao salvar, suas alterações iniciam uma nova série a partir dessa data; ao excluir, as datas restantes são removidas.
- **Todas as datas** -- A série inteira, como antes.

O formulário mostra a primeira data da série, mas **Apenas esta data** e **Esta e todas as datas seguintes** movem as alterações de horário para a data em que você clicou. Uma data que foi separada mantém as salas e recursos da série, recebe reservas próprias e não copia os lembretes da série. Se você abrir um evento recorrente sem escolher uma data (por exemplo, a partir de **Aprovações**), o B1 pede que você confirme, porque salvar atualiza todas as datas da série.

### Anotações do evento {#event-notes}

Cada evento tem sua própria conversa de anotações para planejamento e acompanhamento. Clique em um evento na página de detalhes do calendário; a janela mostra os detalhes do evento (incluindo o **Local**, se houver), seus lembretes e suas **Anotações** abaixo, com os botões **Editar**, **Duplicar**, **Compartilhar**, **Gerenciar inscrições** e **Remover do calendário**. Digite uma anotação e publique-a para incluí-la na conversa.

A equipe com permissão para editar conteúdo ou administrar calendários sempre pode ler e publicar anotações do evento. As configurações **Quem pode ver as anotações** e **Quem pode publicar anotações** do evento decidem se os líderes ou os membros do grupo do evento também podem.

### Mostrando eventos no seu site {#showing-events-on-your-website}

Para colocar um calendário no seu site, adicione um elemento **Calendário** a uma página e escolha este calendário. O elemento pode mostrar um calendário mensal ou uma grade de blocos de próximos eventos, e pode ser limitado a eventos com uma etiqueta. Os visitantes que clicam em um evento abrem a página própria dele. Veja [Usando o elemento Calendário](../website/page-editor.md#using-the-calendar-element).

## Ativando inscrições em eventos {#enabling-event-registration}

Você pode ativar inscrições para qualquer evento do calendário para que os membros se inscrevam pelo site do B1 ou pelo aplicativo móvel.

1. Clique em um evento existente no calendário (crie-o primeiro, se necessário) e clique em **Gerenciar inscrições**. A página de inscrições do evento abre. (O botão **Ativar inscrições** na página **Inscrições** leva você aos seus calendários para escolher um evento.)
2. Clique em **Editar configurações** e depois ative **Ativar inscrições** no cartão **Configurações de inscrição**.
3. Configure as opções de inscrição:
   - **Capacidade** (opcional) -- Defina o número máximo de pessoas. Cada pessoa de uma inscrição conta, então uma família de quatro ocupa quatro vagas. Deixe em branco para ilimitado.
   - **Inscrições abrem** -- A data e a hora em que as inscrições ficam disponíveis.
   - **Inscrições fecham** -- A data e a hora em que as inscrições se encerram.
   - **Etiquetas** -- Rótulos separados por vírgula (por exemplo, "jovens, retiro, VBS") para ajudar a categorizar eventos com inscrição.
   - **Perguntas de inscrição** -- Opcionalmente, anexe um [formulário](../forms/creating-forms.md) para que os inscritos respondam perguntas extras (restrições alimentares, tamanho de camiseta, contato de emergência etc.) como parte da inscrição. Escolha **Nenhum** para pular as perguntas.
   - **Ativar lista de espera** -- Quando o evento lotar, permita que inscritos adicionais entrem em uma lista de espera em vez de serem recusados. Veja [Inscrições pagas](./paid-registrations.md#waitlist).
   - **Membros podem cancelar a própria inscrição** -- Ativado por padrão. Desative se os membros devem entrar em contato com a igreja para cancelar.
   - **Permitir pagamento posterior (dinheiro ou cheque)** -- Permita que membros se inscrevam em um evento pago agora e paguem presencialmente. Veja [Opções de pagamento e cancelamento](./paid-registrations.md#payment-and-cancellation-options).
   - **Mensagem de confirmação** -- Texto simples opcional, adicionado ao e-mail de confirmação de inscrição, como instruções de chegada ou o que levar.
4. Clique em **Salvar configurações**.

:::tip
Configurando o mesmo evento novamente? Clique em **Copiar configuração de outro evento** no topo do cartão de configurações para copiar capacidade, lista de espera, etiquetas, perguntas, tipos de participante, seleções e códigos de desconto de um evento anterior. Veja [Copiando a configuração de outro evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Para eventos pagos, a mesma página de configurações permite definir **Tipos de participante** com preço, **Seleções** opcionais (complementos) e **Códigos de desconto**, com o pagamento cobrado pelo provedor de doações da sua igreja. Veja [Inscrições pagas](./paid-registrations.md) para o passo a passo completo.

Depois que as inscrições estiverem ativas, os membros verão um botão **Inscrever-se neste evento** ao visualizar o evento no [B1.church ou no aplicativo B1](../../b1-church/events/registering.md). Se você anexou um formulário, os inscritos verão uma etapa de **Perguntas** durante a inscrição, e as respostas são salvas junto com a inscrição.

:::info
As Perguntas de inscrição funcionam apenas com formulários que **não** estão marcados como Restritos. Um formulário restrito é ignorado automaticamente durante a inscrição, em vez de ser exibido; por isso, use um formulário não restrito ao anexar perguntas a um evento.
:::

### Compartilhando o link de um evento {#sharing-an-event-link}

Para convidar pessoas que não estão no banco de dados da sua igreja, compartilhe a página do próprio evento. Clique no evento no calendário e clique em **Compartilhar**, ou clique em **Compartilhar** na página de inscrições do evento. Uma janela mostra o link do evento e um código QR: clique no ícone de cópia para copiar o link, ou clique em **Baixar PNG** para salvar o código QR para um panfleto ou slide. Qualquer pessoa com o link pode ver o evento, adicioná-lo ao calendário e, quando as inscrições estiverem ativas, inscrever-se como convidada apenas com nome e e-mail.

Um evento **Privado** permanece fora do calendário do seu site, mas ainda pode ser compartilhado quando as inscrições estiverem ativadas. Um evento privado sem inscrições não tem página pública, então não tem botão **Compartilhar**.

No aplicativo B1, os eventos do calendário de um grupo têm um link **Compartilhar** que abre a janela de compartilhamento do telefone com o mesmo link.

### Gerenciando inscrições

No menu de atalhos, escolha **Calendários > Inscrições** para ver todos os eventos com inscrições ativadas e o quanto cada um está cheio, depois clique em um evento para trabalhar a sua lista: adicionar participantes, filtrar por status ou tipo, ver respostas, exportar um CSV e cancelar, restaurar, promover ou excluir inscrições. A lista exige a permissão **Ver inscrições**, e alterá-la exige **Editar inscrições**. Veja [Gerenciando inscrições](./managing-registrations.md) para o passo a passo completo e [Inscrições pagas](./paid-registrations.md) para pagamentos e reembolsos.

:::tip
Use a barra de progresso de capacidade na página Inscrições para acompanhar a rapidez com que os eventos estão lotando. A barra fica vermelha quando um evento está na capacidade máxima ou acima dela.
:::

## Próximos passos

- [Calendário selecionado](./curated-calendar.md) -- Crie um calendário que reúne vários grupos
- [Gerenciando inscrições](./managing-registrations.md) -- Trabalhe a lista: adicione participantes, filtre, exporte, cancele, restaure e promova
- [Inscrições pagas](./paid-registrations.md) -- Tipos de participante, seleções complementares, códigos de desconto, pagamentos e listas de espera
- [Lembretes de evento](./event-reminders.md) -- Lembre membros do grupo ou inscritos antes do evento
- [Guia de inscrição em eventos](../guides/event-registration.md) -- Passo a passo para configurar inscrições em eventos
- [Visão geral dos calendários](./index.md) -- Volte à visão geral dos calendários
