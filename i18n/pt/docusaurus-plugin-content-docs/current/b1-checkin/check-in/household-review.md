---
title: "Revisando sua família"
description: "Revise sua família no B1 Checkin depois de escolher uma pessoa e, em seguida, atribua grupos para cada horário de culto e marque visitantes ou voluntários antes de fazer o check-in."
---

# Revisando sua família

<div class="article-intro">

Depois que você seleciona uma pessoa nos resultados da busca, o aplicativo carrega toda a sua família e a exibe na tela de revisão da família. Este é o centro do processo de check-in, onde você pode ver todos os membros da sua família e gerenciar suas atribuições de grupo antes de fazer o check-in.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- [Selecione um culto](./selecting-service.md) na tela de cultos
- [Busque um membro](./looking-up-members.md) e selecione-o nos resultados da busca

</div>

## Anúncio do check-in {#check-in-announcement}

Se a sua igreja tiver definido um anúncio de check-in, uma janela **Anúncio** aparece primeiro, antes da tela da família. Leia a mensagem e toque em **OK** para continuar. Cada família a vê uma vez; ela não volta quando você retorna a esta tela depois de adicionar um visitante ou trocar de sala. A equipe da igreja define a mensagem no B1 Admin; veja [Anúncio do Check-In](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Visualizando os membros da família

A tela se chama **Quem está fazendo check-in?**, com um indicador de etapas **Buscar / Selecionar / Concluir** acima dela; você está na etapa **Selecionar**. Cada membro da família aparece como um cartão. Membros com a situação de membro **Falecido** não aparecem na lista; membros inativos continuam aparecendo, pois podem estar voltando. Cada cartão tem:

- Sua **foto** (ou um ícone de espaço reservado, se não houver foto cadastrada)
- Seu **nome de exibição**
- Um **resumo das atribuições de grupo atuais** (exibido como pequenas etiquetas abaixo do nome quando o cartão está recolhido)
- Um distintivo **Já fez check-in** se a pessoa já tiver feito check-in neste culto hoje
- Um **distintivo de alerta** amarelo com as **observações do crachá** (alergias ou outros avisos), quando houver alguma cadastrada
- Um **ícone de lápis** nas [estações de check-in assistido](../getting-started/admin-settings.md#self-service-and-manned-stations) para [editar o perfil da pessoa](#editing-a-profile-manned-stations)
- Uma **seta de expandir/recolher** no lado direito

Um cartão ganha uma barra colorida na borda esquerda assim que a pessoa tem pelo menos um grupo selecionado. Se a família carregar sem ninguém, a tela mostra **Nenhum membro da família encontrado**.

## Expandindo um membro

Toque no cartão de um membro para expandi-lo. Se a pessoa tiver observações do crachá, elas são repetidas em um alerta amarelo no topo do cartão expandido. Abaixo disso, você verá uma linha para cada **horário de culto** dentro do culto selecionado, do mais cedo para o mais tarde. Os horários são ordenados pelo dia e pela hora de início programados, quando estiverem definidos; caso contrário, são ordenados pelo horário indicado no nome (por exemplo, "9:00 AM" vem antes de "10:30 AM"). Horários sem hora no nome aparecem por último, em ordem alfabética. Cada linha mostra:

- O **nome do horário de culto** (por exemplo, "9:00 AM" ou "11:00 AM")
- Os **grupos oferecidos** nesse horário, listados abaixo do nome (por exemplo, "Berçário, Pré-escola, Classe Bíblica de Adultos"), para que você veja quais classes estão disponíveis antes de escolher
- Um **botão** mostrando o grupo atualmente atribuído, ou "Selecionar grupo" se nenhum grupo tiver sido atribuído ainda

Se um horário de culto tiver um [cronograma de check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e a janela estiver fechada no momento, a linha mostra **Fechado** no lugar do botão, junto com o próximo horário de abertura quando houver um, como **Fechado · abre dom 9:30 AM**. Se a pessoa já tiver feito check-in nesse horário de culto, a linha mostra o grupo dela com um sinal de verificação (por exemplo, **Sala Kids 1 · Check-in feito**), para que você saiba onde ela está, mesmo com a janela já fechada.

Toque no botão do grupo para ir à [tela de seleção de grupo](./group-assignment.md), onde você pode escolher ou alterar o grupo daquela pessoa naquele horário de culto.

O cartão expandido também mostra as etiquetas **Membro**, **Visitante** e **Voluntário**. Toque em uma delas para definir como essa pessoa está fazendo check-in. Membro é o padrão, exceto que quem fez check-in como **Voluntário** da última vez começa em **Voluntário**, para que voluntários frequentes não precisem trocar a opção toda semana. Um visitante que você acabou de adicionar começa em **Visitante**. O tipo é importante para as salas infantis: voluntários contam para a proporção voluntário-criança da sala, e visitantes contam para a capacidade de visitantes definida pela sua igreja.

Toque novamente no cartão do membro para recolhê-lo.

## Editando um perfil (estações de check-in assistido) {#editing-a-profile-manned-stations}

Em uma estação no [modo de check-in assistido](../getting-started/admin-settings.md#self-service-and-manned-stations), cada cartão de membro tem um **ícone de lápis** (exceto em uma [estação registrada](../getting-started/admin-settings.md#registering-a-managed-station), que não pode editar perfis). Um voluntário pode tocar nele para corrigir um registro na hora, sem abrir o B1 Admin:

1. Toque no **lápis** no cartão do membro. A janela **Editar perfil** carrega os dados atuais da pessoa.
2. Altere qualquer um dos campos **Nome**, **Sobrenome**, **Data de nascimento** (informada como `YYYY-MM-DD`), **Celular**, **E-mail** ou **Observações do crachá**. Uma data de nascimento que não seja um dia real, ou que esteja no futuro, mostra **Informe uma data real no formato AAAA-MM-DD.** e não é salva.
3. Toque em **Salvar**. O botão **Salvar** permanece desativado até que nome e sobrenome estejam preenchidos. Toque em **Cancelar** para fechar sem salvar.

Somente esses campos são alterados; todo o restante do registro da pessoa permanece como está. Uma data de nascimento corrigida afeta imediatamente a [orientação de idade](./group-assignment.md#age-and-grade-guidance) e a idade impressa, e as observações do crachá são impressas nas etiquetas. Se o registro não puder ser carregado ou salvo, a janela mostra **Não foi possível carregar esta pessoa. Tente novamente.** ou **Não foi possível salvar. Tente novamente.**

:::tip
O campo Observações do crachá é o lugar para alergias e alertas médicos. Eles aparecem como um distintivo de alerta na tela da família e são impressos no crachá da criança e no comprovante de retirada.
:::

:::tip
Você não precisa atribuir todos os membros da família a um grupo. Adultos que estão participando do culto principal podem ficar sem atribuição de grupo. Atribua grupos apenas aos membros que precisam fazer check-in em uma classe ou programa específico.
:::

## Navegando a partir desta tela

Na tela de revisão da família, você tem três opções:

- **Expanda um membro** e toque em um botão de horário de culto para [atribuir ou alterar um grupo](./group-assignment.md).
- **Toque em Adicionar um visitante** abaixo da lista de membros para [adicionar um visitante](./adding-guests.md) à sua família.
- **Toque em Fazer check-in** na parte inferior da tela para [concluir o check-in](./completing-checkin.md) de todos da família. O botão mostra quantas pessoas estão selecionadas -- por exemplo **Fazer check-in -- 3** -- e permanece desativado, com a dica **Escolha um grupo para pelo menos uma pessoa**, até que alguém tenha um grupo.

Toque na **seta de voltar** ao lado do título para retornar à tela de busca e começar de novo com outra família.

:::info
As atribuições de grupo de um check-in anterior para o mesmo culto são pré-carregadas automaticamente. Se seus filhos frequentam os mesmos grupos toda semana, talvez você não precise mudar nada. Basta revisar e fazer o check-in.
:::

## Próximos passos

- [Atribua grupos](./group-assignment.md) aos membros da família que precisam fazer check-in em uma classe ou programa específico.
- [Adicione um visitante](./adding-guests.md) se alguém estiver visitando com a sua família.
- [Conclua o check-in](./completing-checkin.md) quando as atribuições de todos estiverem corretas.
