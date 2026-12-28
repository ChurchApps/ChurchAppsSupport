---
title: "Lembretes de Eventos"
description: "Configure lembretes de eventos no B1 Admin por notificação push, e-mail e SMS, escolhendo o momento, os destinatários e uma mensagem personalizada para que as pessoas sejam avisadas a tempo."
---

# Lembretes de Eventos

<div class="article-intro">

Os lembretes de eventos avisam automaticamente as pessoas certas antes de um evento -- por exemplo, "Não perca! A oficina de saúde começa amanhã às 9:00." Você configura o lembrete uma única vez no evento, e o B1 o envia no horário programado por notificações push, e-mail e, se a sua igreja tiver o serviço de mensagens de texto configurado, mensagens SMS. Os membros podem controlar quais lembretes recebem nas suas próprias [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md).

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Crie o evento sobre o qual você quer lembrar as pessoas (veja [Criando Calendários](./creating-calendars.md))
- Para alcançar os inscritos, [habilite as inscrições](./creating-calendars.md) no evento
- Para alcançar um grupo inteiro, certifique-se de que o evento pertence a um [grupo](../groups/creating-groups.md) com membros

</div>

## Configurando um Lembrete {#setting-up-a-reminder}

Você configura os lembretes na seção **Lembretes** do evento. Expanda-a para ver as configurações.

- Ao **criar um novo evento**, expanda a seção **Lembretes** na parte inferior do editor **Novo Evento**; o lembrete é salvo quando você salva o evento.
- Para um **evento já existente**, use a seção **Lembretes** em qualquer um destes lugares e clique no botão **Salvar** dentro da seção: a caixa que se abre ao clicar no evento em um calendário, o editor **Editar Evento** ou a página de inscrições do evento (**Calendários > Inscrições** e, em seguida, o evento).

1. Ative **Habilitar lembretes**.
2. Escolha **Quando (até 3)** para enviar: **7 dias antes**, **3 dias antes**, **1 dia antes** e **No dia**. **1 dia antes** já vem marcado. Depois que três forem escolhidos, os demais ficam desabilitados e a seção mostra "Máximo de 3 horários selecionados" até que você desmarque um deles. **Salvar** fica desabilitado enquanto nenhum horário estiver escolhido.
3. Defina o **Horário** em que o lembrete deve ser enviado (o padrão é **9:00**, no [fuso horário](../settings/church-settings.md#time-zone) da sua igreja).
4. Escolha **Quem** deve ser lembrado (veja [Quem Recebe o Lembrete](#who-gets-reminded) abaixo).
5. Opcionalmente, adicione uma **Mensagem (opcional)**. Deixe em branco para usar o texto padrão ou escreva a sua própria -- você pode incluir `{{eventTitle}}`, que será substituído pelo nome do evento.
6. Escolha os **Canais**: **Push** (notificação) e **E-mail** (ambos ativados por padrão) e, se a sua igreja tiver um [provedor de mensagens de texto](../settings/church-settings.md#texting) conectado, **SMS**.
7. Clique em **Salvar** (ou salve o novo evento).

Para interromper os lembretes de um evento, desative **Habilitar lembretes** e salve.

Em um evento já salvo, uma **prévia ao vivo** mostra aproximadamente quantas pessoas serão lembradas (*~24 pessoas serão lembradas*), quantos participantes não podem ser alcançados (*2 participantes sem vínculo*) e os próximos horários de envio (*Próximos: 3 de mar., 9:00 e 9 de mar., 9:00*), conforme você faz alterações -- assim você pode confirmar que o lembrete está correto antes de salvar. Um evento recém-criado não tem prévia até ser salvo.

### Enviando um Lembrete Agora {#send-now}

Ao lado de **Salvar**, em um evento já salvo, há um botão **Enviar agora**. Ele envia o lembrete imediatamente para todas as pessoas abrangidas pela configuração **Quem**, usando os canais escolhidos -- útil para uma mudança de última hora ou para um lembrete que você esqueceu de programar. **Enviar agora** só fica disponível depois que o lembrete foi salvo com **Habilitar lembretes** ativado; salve as suas alterações primeiro para que a mensagem e os destinatários estejam atualizados. Depois, uma linha informa o resultado, por exemplo *Enviado para 24 pessoas*, ou, com o canal **SMS** ativado, *Enviado para 24 pessoas · 20 receberam SMS, 4 ignoradas*, seguido do motivo pelo qual os SMS foram ignorados. Enviar agora não altera os lembretes programados, que continuam sendo enviados nos horários definidos.

## Quem Recebe o Lembrete {#who-gets-reminded}

A configuração **Quem** define para quem o lembrete é enviado:

- **Somente inscritos** -- Todas as pessoas inscritas no evento que estão vinculadas a um registro de pessoa. Esse é o padrão quando o evento tem inscrições habilitadas, para que o lembrete de um pequeno evento com inscrições nunca vá por engano para um grupo inteiro.
- **Responsáveis / somente inscritos** -- Um lembrete por inscrição (a pessoa que se inscreveu), em vez de um para cada integrante da família na inscrição.
- **Membros do grupo** -- Todas as pessoas do grupo do evento. Esse é o padrão quando o evento não usa inscrições.
- **Automático** -- Usa os inscritos quando as inscrições estão habilitadas; caso contrário, usa o grupo.

:::info
Convidados informados apenas pelo nome (sem um registro de pessoa vinculado) não podem receber lembretes, porque não há conta, dispositivo ou e-mail para onde enviar. A prévia informa quantos participantes se enquadram nesse caso, para que não haja surpresas. Membros que optaram por não receber comunicações também são ignorados.
:::

## Quando os Lembretes São Enviados {#when-reminders-are-sent}

- Os lembretes são disparados no **horário que você escolher**, no fuso horário local da sua igreja, em cada um dos intervalos selecionados.
- Se você **alterar a data ou o horário do evento**, os lembretes pendentes são reagendados automaticamente -- você não precisa editar o lembrete.
- Se você **excluir o evento** (ou cancelar uma única ocorrência de um evento recorrente), os lembretes pendentes são cancelados automaticamente.
- Eventos recorrentes são tratados automaticamente: cada próxima ocorrência recebe o seu próprio lembrete.

:::tip
Com **Push** e **E-mail** marcados, cada lembrete é entregue como uma notificação push nos dispositivos conectados do membro e, ao mesmo tempo, como um e-mail -- o e-mail não é retido para quem não recebe o push. Os membros escolhem quais canais realmente chegam até eles, por tipo de notificação, nas suas [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md), então quem desativou o e-mail para lembretes de eventos recebe apenas o push.
:::

## Lembretes por SMS {#text-reminders}

O canal **SMS** só aparece quando a sua igreja tem um provedor de mensagens de texto conectado. As mensagens são enviadas pelo provedor de mensagens de texto da sua igreja, e cada mensagem pode gerar custo para a igreja. Elas são enviadas além de qualquer lembrete por push ou e-mail, e somente para as pessoas que:

- Ativaram **Mensagens de texto** nas suas [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md), e
- Têm um número de celular no perfil.

A equipe com permissão para enviar mensagens de texto pode ativar **Lembretes por SMS** para uma pessoa a partir do [registro](../people/adding-people.md#text-reminders) dela, na linha abaixo do número de celular. Ao clicar em **Enviar agora** em um lembrete que inclui **SMS**, o B1 mostra quantas pessoas receberam a mensagem e quantas foram ignoradas, por exemplo *Enviado para 2 pessoas · 1 recebeu SMS, 1 ignorada*.

Cada mensagem começa com o nome da sua igreja, é mantida em uma única mensagem de texto e termina com "Responda STOP para cancelar." Quem responder STOP deixa de receber mensagens de texto da sua igreja. Para que as respostas STOP cheguem ao B1, cole a **URL do webhook de STOP (entrada)** das suas [configurações de mensagens de texto](../settings/church-settings.md#texting) no webhook de mensagens recebidas do seu provedor.

Se a sua igreja envia textos pelo [WhatsApp](../settings/whatsapp.md), o canal aparece com o nome **WhatsApp** no aplicativo B1, e os lembretes são enviados pelo seu modelo aprovado **Reminder**.

## O Que os Membros Podem Controlar {#what-members-can-control}

Os lembretes sempre respeitam as [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md) de cada membro. Um membro pode:

- Desativar os **Lembretes de Eventos** para push, e-mail ou SMS, mantendo as outras notificações ativas.
- Ativar ou desativar os lembretes por SMS com **Mensagens de texto**.
- Definir **horas de silêncio**, para que as notificações não urgentes esperem até um horário razoável.

Você não pode sobrepor a escolha de um membro de não receber lembretes de eventos -- isso mantém o B1 em conformidade com as regras contra spam e mantém os membros no controle da própria caixa de entrada.

## Lembretes de Voluntários {#serving-reminders}

Voluntários escalados em uma escala recebem um **lembrete de atuação** separado, com os detalhes da escala e, quando ainda não responderam, os botões **Aceitar / Recusar** diretamente no e-mail. Esses lembretes são configurados no tipo de escala, e não em um evento do calendário, e também podem ser enviados por SMS -- veja [Lembretes para Voluntários](../serving/plans.md#volunteer-reminders) e [Voluntários do Domingo](../guides/sunday-volunteers.md) para saber como funcionam a escala de voluntários e os lembretes.

## Próximos Passos {#next-steps}

- [Preferências de Notificação](../../b1-church/getting-started/notification-preferences.md) -- o que os membros podem controlar
- [Gerenciando Inscrições](./managing-registrations.md) -- a página de inscrições, onde os lembretes também podem ser configurados
- [Guia de Inscrição em Eventos](../guides/event-registration.md) -- configure as inscrições para que os lembretes cheguem aos participantes
- [Criando Calendários](./creating-calendars.md) -- volte à configuração de calendários
