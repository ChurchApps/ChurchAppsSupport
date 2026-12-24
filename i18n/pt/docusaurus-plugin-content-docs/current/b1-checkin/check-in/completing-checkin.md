---
title: "Concluindo o Check-in"
description: "Finalize o check-in de uma família no quiosque do B1 Checkin, incluindo limites de salas, impressão de etiquetas, códigos de segurança para retirada e o que o aplicativo faz em seguida."
---

# Concluindo o Check-in

<div class="article-intro">

Depois de revisar sua família e fazer as atribuições de grupo necessárias, você está pronto para finalizar o check-in. Esta é a última etapa do fluxo do quiosque: o aplicativo envia a presença, imprime as etiquetas e se reinicia para a próxima família.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Revise sua família](./household-review.md) na tela de revisão da família
- [Atribua grupos](./group-assignment.md) a qualquer membro da família que precise fazer check-in em uma turma ou programa específico
- Opcionalmente, [adicione visitantes](./adding-guests.md) que estejam acompanhando sua família

</div>

## Como Fazer o Check-in

1. Na **tela de revisão da família**, toque em **Check-in** na parte inferior da tela. O botão mostra quantas pessoas estão selecionadas, por exemplo **Check-in -- 3**.
2. O aplicativo envia os dados de presença ao servidor e mostra **Confirmando check-in…** até que o servidor confirme. Depois exibe a etapa **Concluído**: uma marca de verificação verde, **Tudo certo!**, **Tenha um ótimo culto.** e as fotos e os primeiros nomes de todos que fizeram check-in.

É só isso. A presença da sua família foi registrada.

Se alguma pessoa selecionada já tiver feito check-in neste culto hoje, uma janela **Já Fez Check-in** aparece primeiro e indica quem são essas pessoas. Toque em **Fazer Check-in Novamente** para salvar as novas escolhas de grupo, ou em **Cancelar** para voltar à tela da família. Fazer check-in novamente atualiza o check-in que a pessoa já tem, em vez de criar um segundo.

Uma criança que já foi retirada volta sem nenhuma sala selecionada. Se ela estiver retornando, escolha uma sala para fazer check-in novamente. O check-in e a retirada anteriores continuam registrados.

## Salas Lotadas e Proporção de Voluntários {#full-rooms-and-volunteer-ratios}

Se sua igreja tiver configurado [limites de segurança](../../b1-admin/attendance/checkin-safety.md) nas salas, o servidor os verifica antes de salvar:

- Se uma sala selecionada estiver **lotada ou fechada**, o check-in não é concluído e o aplicativo indica o nome da sala para que você possa escolher outra.
- Se o horário do culto tiver um [cronograma de check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e a janela de check-in não estiver aberta no momento, o check-in nas salas desse horário também é recusado. A tela **Ainda não é possível fazer check-in** lista a sala com o motivo "o check-in não está aberto no momento"; toque em **Alterar Salas** para escolher outro horário ou grupo. (Horários de culto já encerrados aparecem como **Fechado** na [tela da família](./household-review.md) e não podem ser selecionados; por isso, você normalmente só verá isso se uma janela for encerrada durante um check-in.)
- Uma família que fez check-in para um horário de culto anterior pode voltar mais tarde e adicionar um horário de culto aberto, mesmo depois que a janela anterior tiver sido encerrada. Os check-ins existentes são mantidos e não fazem com que o novo check-in seja recusado. O mesmo vale para uma sala que a equipe fechou depois que a família fez check-in: as pessoas que já estão nela hoje continuam com check-in feito, e apenas os novos check-ins nessa sala são recusados.
- Quando uma família faz check-in, o aplicativo preenche previamente as salas que ela usou da última vez. Uma sala que a equipe fechou para check-in desde então, ou um horário de culto cujo check-in não está aberto no momento, fica de fora dessas opções pré-preenchidas; por isso, escolha outra sala para essa pessoa, se necessário.
- Se uma sala infantil estiver **com falta de voluntários** para cumprir a proporção, o que acontece depende de como sua igreja configurou a [aplicação da proporção](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block). Com **Alertar**, uma janela **Aviso de proporção de voluntários** indica qual sala está abaixo da proporção; toque em **Fazer Check-in Mesmo Assim** para prosseguir ou em **Alterar Salas** para voltar. Com **Bloquear**, a sala aparece na tela **Não é possível fazer check-in ainda** como "precisa de mais um voluntário".

Nada é registrado enquanto um check-in é recusado, então você pode trocar de sala e tentar novamente sem criar duplicatas.

## Impressão de Etiquetas {#label-printing}

Se uma impressora de rede estiver configurada, o aplicativo imprime as etiquetas automaticamente assim que o servidor confirmar o check-in. A tela de sucesso mostra **Imprimindo suas etiquetas de nome...** enquanto trabalha e **Etiquetas de nome impressas** quando as etiquetas tiverem sido enviadas à impressora.

- **Etiquetas com nome** são impressas para cada pessoa atribuída a um grupo que tenha a opção **Imprimir Crachá** ativada. As etiquetas incluem o nome da pessoa, a atribuição de grupo e as informações de alergias ou observações, se houver algum registro.
- **Comprovantes de retirada pelos pais** são impressos quando qualquer pessoa com check-in estiver em um grupo que tenha a opção **Retirada pelos Pais** ativada. Pessoas com check-in como **Voluntário** são ignoradas; assim, um cuidador que atua em uma sala com Retirada pelos Pais não recebe um comprovante. O comprovante lista as crianças, suas atribuições de grupo e um **código de segurança de 4 caracteres** exclusivo.

:::info
O mesmo código de segurança aparece na etiqueta com nome da criança e no comprovante de retirada dos pais. No momento da retirada, os voluntários comparam os códigos para confirmar que o adulto correto está buscando cada criança.
:::

O código de segurança é gerado novo a cada check-in e usa apenas consoantes e dígitos (as vogais são excluídas para evitar a formação de palavras inadequadas).

Se a sua igreja criar os próprios crachás no [Designer de etiquetas](../../b1-admin/attendance/labels.md), eles também podem imprimir a **Idade**, a **Série** e a **Data de nascimento** da criança, o seu **Tipo de check-in** (Membro, Visitante ou Voluntário) e o nome e o telefone do adulto que fez o check-in dela.

:::warning
Se as etiquetas não forem impressas, abra as Configurações de Administrador tocando no **logotipo da igreja** sete vezes e, em seguida, toque em **Alterar Impressora** para verificar a conexão com a impressora. Consulte [Configuração da Impressora](../getting-started/printer-setup.md) para ver as etapas de solução de problemas.
:::

## Marcos de Presença

O servidor conta quantas semanas seguidas cada pessoa frequentou o culto. Quando alguém chega a um múltiplo de cinco -- 5, 10, 15 semanas e assim por diante --, a tela de sucesso comemora com confete e um banner **Semanas seguidas!**, e permanece um pouco mais para que a família veja. Não é preciso configurar nada; isso acontece automaticamente.

## Se Algo Der Errado {#if-something-goes-wrong}

**O check-in não pôde ser confirmado.** Se o quiosque perder a conexão ou o servidor não responder, ele mostra **Check-in não confirmado** -- *Mantenha as crianças com você. Peça à equipe que verifique a presença antes de tentar novamente.* -- e nenhuma etiqueta é impressa. Toque em **Voltar à busca** (o quiosque também volta para lá sozinho). O check-in pode ou não ter sido salvo, então busque a família novamente: quem foi salvo mostra **Já fez check-in** na tela do núcleo familiar. Faça check-in apenas das pessoas que estão faltando. Veja [Solução de problemas e comportamento offline](../getting-started/troubleshooting.md).

**As etiquetas não são impressas.** Se o check-in foi salvo, mas as etiquetas não puderem ser enviadas à impressora, aparece uma janela **Etiquetas precisam de atenção**: *Verifique a impressora antes de tentar novamente. Algumas etiquetas podem ter sido impressas. Tentar novamente envia o conjunto inteiro outra vez.* Toque em **Tentar impressão novamente** depois de resolver o problema da impressora, ou em **Continuar sem imprimir** para terminar sem etiquetas -- o check-in continua registrado de qualquer forma. Siga o procedimento da sua igreja para etiquetas ausentes ou duplicadas; um voluntário pode [reimprimi-las](./checking-out.md#reprinting-labels) depois em uma estação Check-in assistido ou Checkout. Quando o quiosque roda em um navegador da web, que não consegue imprimir, a janela informa que a impressão precisa de uma estação nativa.

## O Que Acontece Depois do Check-in

- Se uma impressora estiver configurada, o aplicativo imprime todas as etiquetas e depois retorna automaticamente à **tela de busca**, pronto para a próxima família.
- Se nenhuma impressora estiver configurada, o aplicativo também retorna automaticamente à **tela de busca**.

Em ambos os casos, a tela de sucesso permanece visível por pelo menos 6 segundos a partir do momento em que aparece (8 segundos quando estiver comemorando o marco de presença de alguém), para que as famílias vejam que o check-in funcionou. Se a impressão demorar mais do que isso, o aplicativo retorna cerca de um segundo e meio após o término da impressão.

Uma barra de progresso **Voltando ao início...** na parte inferior mostra quando o quiosque será reiniciado. Você não precisa tocar em nada para voltar à tela de busca; o aplicativo faz a transição automaticamente. Quando a tela estiver visível por um momento, você pode tocá-la para retornar imediatamente; um toque no primeiro segundo e meio é ignorado, portanto um toque duplo rápido em **Check-in** não pula essa tela.

:::tip
O aplicativo se reinicia completamente após cada check-in, portanto não há risco de uma família ver as informações de outra.
:::

## O Que É Registrado

Quando você toca em **Check-in**, o aplicativo envia ao servidor, para cada membro da família que tenha uma atribuição de grupo:

- A **pessoa** que está fazendo check-in
- O **culto** do qual ela participa
- O **horário do culto** e o **grupo** aos quais ela está atribuída
- O seu **tipo de check-in** (Membro, Visitante ou Voluntário) na tela da família
- **Quem fez o check-in da família** -- a pessoa cujo nome ou telefone foi pesquisado, quando essa pessoa é claramente um adulto (não marcada como criança no domicílio e com 18 anos ou mais pela data de nascimento, ou o responsável ou cônjuge do domicílio quando não há data de nascimento cadastrada). Se o nome de uma criança foi pesquisado, ninguém é registrado.

O horário do check-in também é registrado. A equipe vê esses detalhes, junto com o horário do check-out e quem buscou a criança, na lista de presença da sessão no B1 Admin. Veja [Detalhes do check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Esses dados aparecem no B1 Admin, na seção de Presença, onde os administradores da igreja podem visualizar e gerenciar os registros de presença. Consulte o [guia de administração do check-in](../../b1-admin/attendance/check-in.md) para mais detalhes.

## Artigos Relacionados

- [Revisando sua família](./household-review.md)
- [Check-out e segurança infantil](./checking-out.md) -- usando o código de segurança na retirada
- [Escaneando um código de check-in pelo celular](./scanning-codes.md) -- impressão de etiquetas para um check-in pelo celular
- [Segurança do check-in](../../b1-admin/attendance/checkin-safety.md) -- capacidades, proporções e tipos de check-in no B1 Admin
- [Designer de etiquetas](../../b1-admin/attendance/labels.md)
