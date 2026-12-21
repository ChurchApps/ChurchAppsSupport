---
title: "Check-in ao vivo"
description: "Supervisione o check-in durante um culto no B1 Admin: acompanhe a contagem e a escala de voluntários das salas, chame pais, mova crianças entre salas, revise as retiradas, imprima uma lista de evacuação e gerencie os tablets de check-in registrados."
---

# Check-in ao vivo

<div class="article-intro">

**Check-in ao vivo** é a mesa de supervisão de um culto em andamento. Ela mostra a contagem de pessoas, a capacidade e a escala de voluntários de cada sala para um culto, atualizada a cada 15 segundos, e permite que a equipe chame um pai ou mãe, mova uma criança para outra sala, corrija o tipo de check-in, envie um aviso de emergência, revise as retiradas de hoje e imprima uma lista de evacuação. A aba **Estações** gerencia os tablets de check-in registrados na sua igreja.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Configure seus [cultos, horários e salas](setup.md) e seus [quiosques de check-in](check-in.md)
- Abrir o Check-in ao vivo exige **Ver pessoas** e **Ver presença** ou **Editar presença**. Chamar pais, mover salas, corrigir tipos e o aviso de emergência exigem **Editar presença**. A aba **Estações** exige **Editar configurações da igreja**. Veja [Funções e permissões](../settings/roles-permissions.md)
- Chamadas e o aviso de emergência exigem um provedor de SMS conectado -- veja [Chamar pais e aviso de emergência](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Abrindo o Check-in ao vivo {#opening-live-check-in}

1. Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Pessoas** e clique em **Presença**.
2. Clique em **Check-in ao vivo** na coluna da esquerda.
3. Escolha o culto no menu **Culto**. Cultos com campus mostram o campus depois do nome (por exemplo, "Culto da manhã de domingo · Campus Norte"). O primeiro culto é selecionado quando a página abre.

A linha ao lado do menu mostra quando os dados foram **Atualizados** pela última vez. A página se atualiza sozinha a cada 15 segundos; clique em **Atualizar** para atualizar agora mesmo. Clique no link de volta **Presença** para retornar ao resumo semanal.

As abas no topo da página são **Salas**, **Famílias recentes**, **Histórico de retiradas**, **Lista de evacuação** e **Estações**. Todas as abas, exceto **Estações**, mostram apenas o culto selecionado, de hoje.

:::warning
Se a página não conseguir carregar, ela mostra **Presença indisponível. Atualize antes de usar esta lista.** Não confie em uma lista antiga durante uma emergência -- clique em **Atualizar** ou use seu backup em papel.
:::

## Salas {#rooms}

A aba **Salas** abre com o número de pessoas **presentes** (todos que fizeram check-in no culto e ainda não foram retirados, contados uma vez cada) e um selo com o número de **voluntários**. Abaixo há um cartão para cada sala programada para o culto:

- **N aqui** -- pessoas nesta sala, no culto selecionado, que ainda não foram retiradas.
- **Fechada**, **Lotada**, **N vagas restantes** ou **Sem limite** -- a situação da sala em relação à [capacidade](checkin-safety.md#room-capacity-and-closing-a-room). Uma barra se preenche conforme a sala se aproxima da capacidade e fica vermelha quando está lotada.
- Uma linha de escala como "14 no total / 15 · 2 voluntários · 1:5 · Faltam 1". **Total** conta todos que fizeram check-in na sala hoje, em todos os cultos, que é o valor usado pelo limite de capacidade. **1:5** é a [proporção de voluntários](checkin-safety.md#volunteer-ratios) da sala, e **Faltam N** aparece em vermelho quando a sala está abaixo da proporção ou do mínimo de voluntários.

Clique em um cartão de sala para ver a lista dela. Digite em **Buscar pessoa** para filtrar por nome, clique em **Configurações do grupo** para abrir o grupo da sala, ou clique em **Todas as salas** para voltar.

Cada linha de pessoa mostra o nome, a sala e o horário do culto, o tipo de check-in e a hora do check-in. Pessoas com **Editar presença** também veem três botões em cada linha: **Chamar pai/mãe**, **Mover sala** e **Corrigir tipo**.

### Chamando um pai ou mãe {#paging-a-parent}

1. Clique em **Chamar pai/mãe** na linha da criança.
2. Digite uma **Mensagem** (até 480 caracteres). A mensagem vai para os adultos elegíveis da família da criança.
3. Clique em **Enviar chamada**.

Um aviso no topo da página informa o resultado, por exemplo "Enviado para 2 telefones · 0 falhas · 1 ignorado". Pessoas que optaram por não receber SMS ou não têm celular são ignoradas. Se a página mostrar **Entrega não confirmada. Verifique o status de SMS antes de enviar novamente.**, confira seu provedor de SMS antes de enviar de novo, para que os pais não recebam mensagens duplicadas.

### Movendo uma criança para outra sala {#moving-a-child-to-another-room}

1. Clique em **Mover sala** na linha da pessoa.
2. Se a pessoa fez check-in em mais de um horário de culto, escolha qual deles alterar em **Sala atual**.
3. Escolha o **Destino**. Só são listadas as salas que se reúnem no mesmo horário de culto; salas marcadas como **Fechada** ou **Lotada** não podem ser escolhidas.
4. Confira a idade e a série da criança em relação à sala de destino e clique em **Confirmar mudança**.

A mudança mantém o check-in original e o código de retirada. A página confirma com **Sala atualizada. Reimprima a etiqueta corrigida na estação.** -- reimprima as etiquetas da criança em uma estação de Check-in assistido ou Check-out (veja [Reimprimindo etiquetas](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

O servidor verifica novamente a capacidade e a escala de voluntários do destino antes de salvar. Se a sala lotar ou ficar abaixo da escala de voluntários, a caixa de diálogo mostra **Mudança não confirmada. Atualize a lista e verifique capacidade e escala.** e nada é alterado.

### Corrigindo o tipo de check-in {#correcting-a-check-in-type}

Se alguém fez check-in com o [tipo](checkin-safety.md#check-in-types) errado -- por exemplo, um voluntário que fez check-in como membro -- clique em **Corrigir tipo**, escolha o tipo certo em **Corrigir tipo** (**membro**, **visitante** ou **voluntário**) e clique em **Salvar correção**. O tipo afeta a escala de voluntários e a contagem de visitantes da sala.

Você só pode alterar pessoas que ainda estão com check-in ativo. Se a pessoa foi retirada enquanto a caixa de diálogo estava aberta, ela mostra **Esta visita não está mais ativa.**

## Aviso de emergência {#emergency-broadcast}

O botão **Aviso de emergência** no topo da página (vermelho) envia SMS para todos os adultos elegíveis de cada família com check-in ativo no culto selecionado. Ele exige **Editar presença** e só está disponível nas abas **Salas**, **Famílias recentes** e **Lista de evacuação** enquanto alguém estiver com check-in.

1. Confira se o culto certo está selecionado no menu **Culto**.
2. Clique em **Aviso de emergência**.
3. Digite a **Mensagem** (até 480 caracteres).
4. Digite **SEND** no campo **Digite SEND para confirmar**. O botão **Enviar aviso** fica desabilitado até que você faça isso.
5. Clique em **Enviar aviso**. A página informa quantos telefones receberam, quantos falharam e quantos foram ignorados.

:::warning
Use o aviso apenas em emergências reais, como uma evacuação, um bloqueio ou clima severo. Ele vai para toda família com alguém ainda com check-in no culto.
:::

## Famílias recentes {#recent-families}

A aba **Famílias recentes** lista todos que ainda estão com check-in no culto, agrupados por família, com os check-ins mais recentes primeiro. Use **Buscar pessoa** para filtrar por nome. Os mesmos botões **Chamar pai/mãe**, **Mover sala** e **Corrigir tipo** aparecem em cada linha.

## Histórico de retiradas {#pickup-history}

A aba **Histórico de retiradas** lista todos que foram retirados do culto selecionado, do mais recente para o mais antigo. Cada linha acrescenta **Retirado por** com o nome do adulto que fez a retirada e a hora da saída. Retiradas registradas com autorização da equipe mostram **OVERRIDE:** antes do nome (veja [Verificando quem está retirando](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Digite em **Buscar criança ou adulto que retirou** para pesquisar pelo nome da criança ou do adulto.
- Escolha uma **Data da retirada** para ver um dia anterior. A lista deixa de se atualizar automaticamente enquanto você estiver vendo uma data escolhida.

## Lista de evacuação {#evacuation-roster}

A aba **Lista de evacuação** lista todos que fizeram check-in no culto selecionado e ainda não foram retirados, ordenados por sala e depois por nome, com a sala, o horário do culto e o tipo de check-in de cada pessoa. O cabeçalho mostra a contagem, por exemplo "42 pessoas · Culto da manhã de domingo".

- Clique em **Congelar lista** para impedir que a lista mude enquanto você a percorre. A linha ao lado do menu **Culto** muda para **Congelada**. Clique em **Retomar ao vivo** para voltar à lista em tempo real.
- Clique em **Imprimir lista** para imprimir somente a lista, com uma caixa de seleção ao lado de cada nome e um cabeçalho com o culto, o horário e a contagem de pessoas.

Confira cada pessoa com a contagem física. A lista cobre apenas o culto selecionado, então imprima uma para cada culto em andamento.

## Estações {#stations}

A aba **Estações** aparece para pessoas com **Editar configurações da igreja**. Ela lista cada tablet de check-in que foi [registrado como estação gerenciada](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) no B1 Checkin, com o nome, o modo (**Autoatendimento**, **Check-in assistido** ou **Check-out**), o ID e a hora do **Último contato**. A lista é atualizada a cada 30 segundos. Se nenhum tablet estiver registrado, ela mostra **Nenhuma estação registrada.**

- **Configurar** -- abre **Configurar estação**, onde você altera o **Nome da estação** (até 60 caracteres) e o **Modo da estação**. Clique em **Salvar**. O tablet recebe a mudança na próxima vez em que fizer contato com o servidor, cerca de a cada 15 segundos, e volta à tela inicial no novo modo.
- **Revogar** -- pergunta "Revogar *nome da estação*?" e avisa que **Este dispositivo perderá o acesso e precisará ser registrado novamente.** Clique em **Revogar acesso**. O tablet sai da conta na próxima vez em que fizer contato com o servidor.

:::tip
Finalize os check-ins em andamento e limpe a lista de espera do tablet antes de mudar o modo de uma estação. Revogue uma estação quando aposentar ou substituir o tablet -- sair da conta apenas no tablet não remove o registro.
:::

Se uma alteração não puder ser confirmada, a caixa de diálogo mostra **Não foi possível verificar a alteração. Atualize a lista.**

## Artigos relacionados {#related-articles}

- [Presença](index.md) -- o resumo semanal e as listas de salas de **Hoje**
- [Segurança no check-in](checkin-safety.md) -- capacidades, proporções de voluntários, tipos de check-in e pessoas para retirada
- [Configurações do administrador e PIN do quiosque](../../b1-checkin/getting-started/admin-settings.md) -- modos de estação e registro de uma estação no tablet
- [Check-out e segurança infantil](../../b1-checkin/check-in/checking-out.md) -- o lado do quiosque na retirada
- [Guia de check-in infantil](../guides/childrens-checkin.md)
