---
title: "Segurança no Check-In"
description: "Configure a segurança infantil no B1 Admin: capacidade das salas, voluntários por criança, lista de retirada autorizada, textos para chamar os pais e transmissões de emergência no check-in."
---

# Segurança no Check-In

<div class="article-intro">

O B1 inclui um conjunto de controles de segurança infantil para check-in: limites de capacidade de sala e proporções de voluntários para crianças, orientação de idade e série no quiosque, tipos de check-in que distinguem membros, hóspedes e voluntários, e uma lista de pessoa autorizada para buscar por núcleo familiar que é verificada no checkout. Esta página cobre como configurar cada recurso de segurança no B1 Admin.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure sua [estrutura de presença](setup.md) e [quiosques de check-in](check-in.md)
- Salas são [grupos](../groups/creating-groups.md) ligados a horários de serviço — as configurações de segurança abaixo vivem no grupo
- Page-a-parent e difusão de emergência requerem um provedor de mensagens de texto conectado ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md), ou Mutual Ministry)

</div>

## Capacidade de Sala e Fechamento de Uma Sala {#room-capacity-and-closing-a-room}

Cada sala de check-in (grupo) pode aplicar seus próprios limites. Abra o grupo, clique em **Editar** para editar suas configurações, e encontre a seção **Capacidade de Check-In**:

- **Capacidade** -- O número máximo de pessoas que podem fazer check-in nesta sala de uma vez. Quando a sala está cheia, o check-in para ela é bloqueado e o quiosque nomeia a sala cheia. O seletor de salas do quiosque também marca cada sala como **Aberta** ou **Cheia**, atualizado a cada 30 segundos.
- **Capacidade de Hóspedes** -- Um limite opcional separado sobre quantos hóspedes a sala pode acomodar.
- **Fechado para Check-In** -- Defina como **Sim** para parar todos os check-ins para esta sala imediatamente (por exemplo, quando uma classe é cancelada ou uma sala não está disponível). Check-outs ainda funcionam.

## Proporções de Voluntários {#volunteer-ratios}

A mesma seção **Capacidade de Check-In** no grupo inclui regras de pessoal:

- **Crianças por Voluntário** -- O número máximo de crianças que cada voluntário verificado pode cobrir (por exemplo, 5 significa um voluntário para cada cinco crianças).
- **Voluntários Mínimos** -- O menor número de voluntários que devem fazer check-in antes que as crianças possam fazer check-in na sala.

Voluntários contam para estas regras quando fazem check-in com o tipo **Voluntário** no quiosque (veja [Tipos de Check-In](#check-in-types) abaixo).

### Escolhendo Avisar vs. Bloquear {#choosing-warn-vs-block}

Como as proporções são aplicadas rigorosamente é uma configuração de toda a igreja:

1. No B1 Admin, vá para **Configurações** e abra a seção **Check-In**.
2. Defina **Aplicação de Proporção de Voluntários**:
   - **Avisar (permitir com confirmação)** -- O quiosque mostra um aviso quando uma sala está acima da proporção ou abaixo de seus voluntários mínimos, e um membro da equipe pode confirmar para prosseguir de qualquer forma. Esta é a padrão.
   - **Bloquear (prevenir check-in)** -- O check-in para a sala é recusado até que voluntários suficientes façam check-in.

:::info
Capacidade e Fechado para Check-In são sempre limites rígidos — a escolha de avisar/bloquear se aplica apenas às proporções de voluntários.
:::

## Tipos de Check-In {#check-in-types}

Cada check-in registra se a pessoa é um **Membro**, **Hóspede** ou **Voluntário**. O tipo é escolhido com fichas na tela do quiosque da família (Membro é o padrão); em uma [estação Check-in assistido](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations), o voluntário que opera o quiosque escolhe o tipo. Se um tipo foi escolhido de forma errada, a equipe pode corrigi-lo durante o culto no [Live Check-in](live-check-in.md#correcting-a-check-in-type). Os tipos alimentam as regras de segurança — voluntários fornecem cobertura de proporção, e hóspedes contam contra a Capacidade para Hóspedes da sala.

## Orientação de Sala de Idade e Série {#age-and-grade-room-guidance}

Você pode dar a cada sala limites de idade ou série para que o quiosque oriente famílias para salas apropriadas:

- Nas configurações do grupo, use a seção **Idade e Série** para definir a idade mínima/máxima (anos e meses) e/ou série para a sala.
- No quiosque, salas para as quais uma criança se qualifica são destacadas e salas que ela não se qualifica são escurecidas. Uma sala escurecida ainda pode ser escolhida com uma confirmação da equipe — a orientação nunca bloqueia com dureza. O quiosque marca cada sala como **Elegível**, **Fora da faixa etária** ou **Fechada**; veja [Orientação por Idade e Série](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

As séries mudam na **data de promoção de série** da sua igreja:

1. No B1 Admin, vá para **Configurações** e abra a seção **Promoção de Série**.
2. Defina o mês e o dia em que sua igreja promove alunos (por exemplo, 1º de agosto). As idades e séries no quiosque são computadas a partir da data de promoção mais recente.

## Pessoas Autorizadas e Não Autorizadas para Buscar {#trusted-and-not-authorized-pickup-people}

Cada núcleo familiar pode ter uma lista de pessoas que são — ou não — autorizadas a buscar suas crianças.

1. Abra a página de uma pessoa em **Pessoas** e encontre o card **Buscar**.
2. Clique em **Adicionar**. Pesquise uma pessoa existente, ou adicione alguém não no sistema inserindo seu **Nome**, **Relacionamento** e uma foto.
3. Defina o **Status**:
   - **Autorizada** -- No checkout, esta pessoa aparece como um card de busca tocável com sua foto, tornando a busca verificada rápida.
   - **Não Autorizada** -- Se alguém tentar buscar sob este nome, o quiosque bloqueia o checkout com um aviso. Um membro da equipe pode liberar a retirada mesmo assim, e essa exceção fica no registro de presença. A lista é verificada novamente quando o checkout é confirmado, então uma alteração feita aqui passa a valer imediatamente, mesmo que o quiosque já esteja com a família aberta.

Clique no chip de status de uma pessoa no card para alternar entre Autorizada e Não Autorizada.

Quando uma pessoa de busca foi adicionada pela pesquisa de pessoas (assim ela está vinculada a um registro de pessoa), seu número de telefone aparece abaixo do nome no card **Buscar**: o celular ou, se não houver celular, o telefone residencial ou comercial. Clique nele para ligar. Pessoas adicionadas apenas pelo nome não mostram telefone.

:::tip
Adicione fotos a pessoas autorizadas para buscar sempre que possível — a tela de checkout mostra a foto para que voluntários possam verificar visualmente a pessoa em frente a eles.
:::

## Page-a-Parent e Difusão de Emergência {#page-a-parent-and-emergency-broadcast}

Os dois recursos enviam mensagens de texto através do provedor de mensagens de texto conectado da sua igreja — não há serviço SMS incorporado, portanto um dos provedores suportados deve ser configurado primeiro. Se o seu for o [WhatsApp](../settings/whatsapp.md), tenha uma segunda forma de contatar os pais, porque a entrega não é garantida.

- **Chamar um pai/mãe** -- No [Live Check-in](live-check-in.md#paging-a-parent) do B1 Admin, a equipe clica em **Chamar responsável** na linha de uma criança com check-in para enviar uma mensagem de texto aos adultos do núcleo familiar da criança (por exemplo, "Por favor, venha para a creche").
- **Difusão de emergência** -- No [Live Check-in](live-check-in.md#emergency-broadcast), a equipe pode enviar uma mensagem de texto a todos os adultos de cada núcleo familiar com check-in no culto selecionado de uma vez. O envio exige digitar **SEND** para confirmar.

Ambas exigem a permissão **Editar presença**. Pessoas que optaram por não receber mensagens de texto, ou que não têm número de celular cadastrado, são ignoradas automaticamente -- o B1 Admin informa quantas mensagens foram enviadas, quantas falharam e quantas foram ignoradas.

:::info
As chamadas e a transmissão de emergência não estão mais no quiosque do B1 Checkin. A equipe as envia pelo Live Check-in, em um celular, tablet ou computador com login no B1 Admin.
:::

## Revisando Check-Outs {#reviewing-check-outs}

Em uma estação de quiosque **Check-in assistido** ou **Checkout**, a equipe encontra a família pelo código de segurança ou, quando a etiqueta de busca está faltando, pelo sobrenome ou número de telefone, e pode fazer check-out de algumas crianças enquanto outras permanecem. Cada check-out registra o horário e quem buscou a criança. A equipe pode revisar isso no B1 Admin:

- **Durante o culto** -- O [Live Check-in](live-check-in.md) mostra a lista de cada sala, e a sua aba **Histórico de retiradas** lista quem foi retirado, por quem e quando, para qualquer data.
- **Hoje, por sala** -- Na página de Presença, clique em **Hoje** ao lado de uma sala para ver quem ainda está lá e quem já foi buscado. Veja [Vendo Quem Está em uma Sala Hoje](index.md#seeing-who-is-in-a-room-today).
- **Por sessão ou pessoa** -- A lista de presença da sessão e o histórico de presença de cada pessoa mostram **Check-in feito por**, **Check-out às** e **Retirado por**. Veja [Detalhes do check-in](recording-attendance.md#check-in-details).

## Artigos Relacionados

- [Check-In](check-in.md) — configuração de quiosque e hardware
- [Live Check-in](live-check-in.md) — supervisão das salas, chamadas aos pais e transmissão de emergência durante o culto
- [Check-Out & Segurança Infantil](../../b1-checkin/check-in/checking-out.md) — o fluxo de check-out no quiosque e a verificação de retirada
- [Criando Grupos](../groups/creating-groups.md) — onde as configurações de sala vivem
- [Configuração de Presença](setup.md) — serviços, horários de serviço e atribuições de sala
- [Idade Mínima para Mensagens Privadas](../settings/mobile-app.md#member-directory--messaging-settings) — bloqueia novas conversas de mensagens privadas com crianças enquanto as mantém no diretório
