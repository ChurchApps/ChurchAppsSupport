---
title: "Saída e Segurança da Criança"
description: "Faça o check-out de crianças em uma estação Check-in assistido ou Checkout do B1 Checkin com códigos de segurança, pessoas de retirada verificadas, uma confirmação de retirada e reimpressão de etiquetas."
---

# Saída e Segurança da Criança

<div class="article-intro">

O check-out fecha o ciclo do check-in infantil: um responsável apresenta o código de segurança da etiqueta de retirada (ou a equipe busca a família pelo nome ou telefone), o quiosque verifica quem está retirando a criança e as crianças têm o check-out registrado após uma confirmação final. As estações de check-out também verificam as pessoas autorizadas para retirada e reimprimem etiquetas de segurança. Chamar os pais e a transmissão de emergência são enviados pelo [Live Check-in](../../b1-admin/attendance/live-check-in.md) no B1 Admin.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- O check-out está disponível nas estações configuradas nos modos **Check-in assistido** ou **Checkout** nas [Configurações de Administrador](../getting-started/admin-settings.md#self-service-and-manned-stations) do quiosque
- As crianças precisam ter feito [check-in](./completing-checkin.md) hoje, ou nas últimas 12 horas para um evento que passa da meia-noite. A etiqueta de retirada impressa com o código de segurança é a forma usual, mas a equipe também pode localizar a família pelo nome ou telefone

</div>

## Iniciando uma Saída

1. Em uma estação **Check-in assistido**, toque em **Check out** na tela de busca. Uma estação Checkout já abre no teclado **Check Out**.
2. Digite o **código de segurança** de 4 caracteres da etiqueta de retirada da família. Você pode digitá-lo, usar o teclado na tela ou escanear o código de barras da etiqueta com um leitor USB ou Bluetooth -- o código é enviado automaticamente assim que os 4 caracteres forem inseridos.
   - Sem leitor? Toque em **Escanear** abaixo do campo do código para usar a câmera do tablet. Segure o código QR ou o código de barras da etiqueta de retirada diante da câmera na janela **Escanear código de retirada** e o código será inserido para você. Será usada a câmera escolhida em **Câmera do leitor** nas Configurações de Administrador (a câmera frontal, a menos que você a tenha alterado); toque no botão de inverter para trocar de câmera, ou em **Cancelar** para voltar à digitação.
3. O quiosque mostra as crianças com check-in feito sob esse código.

### Encontrando uma família sem o código

Se o responsável perdeu a etiqueta de retirada ou fez check-in sem imprimir uma, a equipe pode buscar a família:

1. Na tela **Check Out**, toque em **Buscar por nome**.
2. Digite pelo menos 2 letras do sobrenome da família e toque em **Buscar**. Para usar um número de telefone, toque em **Usar número de telefone** e digite pelo menos 4 dígitos.
3. Toque em uma pessoa nos resultados. O quiosque encontra todos do núcleo familiar dessa pessoa que fizeram check-in e ainda não tiveram a saída registrada.

Se ninguém do domicílio tiver check-in, o quiosque informa **Ninguém deste domicílio fez check-in no momento.** Toque em **Nova busca** para tentar novamente, ou em **Digitar código** para voltar ao teclado de código.

Se um código for digitado errado, o quiosque mostra **Nenhum check-in ativo corresponde a esse código. Tente novamente.** e limpa o campo; um problema de conexão mostra **Não foi possível buscar esse código. Tente novamente.** Você vê essa mesma mensagem, seja por código ou por nome, quando o quiosque não consegue carregar a lista de retirada da família ou uma das crianças. Ele para nesse ponto para que ninguém marcado como **Não autorizado** seja perdido. Tente novamente e, se o problema continuar, procure a família no B1 Admin e siga o procedimento de segurança infantil da sua igreja. O teclado de código oferece apenas os caracteres que um código pode conter (dígitos de 2 a 9 e consoantes), então um código nunca inclui vogal, 0 ou 1.

:::warning
Buscar uma família pelo nome dispensa a conferência do código de segurança. Por isso, siga o procedimento de segurança infantil da sua igreja, como conferir um documento ou confirmar a pessoa na lista de retirada autorizada do domicílio, antes de fazer a saída das crianças dessa forma.
:::

## Escolhendo quais crianças fazer saída

Em **Fazendo check-out**, cada criança aparece com uma caixa de seleção, e todas começam marcadas. Desmarque as crianças que ficam, por exemplo quando um dos pais busca um bebê enquanto um irmão mais velho fica para um culto posterior. Somente as crianças marcadas têm a saída registrada; as outras continuam com check-in e podem ter a saída feita depois com o mesmo código.

Se você desmarcar todas, o quiosque mostra "Selecione pelo menos uma criança para fazer check-out." e os botões de retirada e **Reimprimir etiquetas** ficam desabilitados até que você marque pelo menos uma criança.

## Verificando quem está retirando {#verifying-who-is-picking-up}

A tela de saída pergunta quem está buscando as crianças:

- As **pessoas autorizadas para retirada** do domicílio aparecem como cartões tocáveis, com foto e parentesco -- toque na pessoa que está diante de você.
- Os **adultos do domicílio** também aparecem em uma grade de fotos.
- Pessoas marcadas como **Não autorizado** nunca são oferecidas em nenhuma das listas.
- **Outro** permite digitar o nome (com pelo menos 2 caracteres) de alguém que não está na lista e, em seguida, tocar em **Check Out**.

Se um nome digitado corresponder a alguém marcado como **Não autorizado** para aquele núcleo familiar -- a comparação tolera diferenças de maiúsculas, ordem das palavras e pequenos erros de digitação, e funciona em qualquer alfabeto desde que os dois nomes estejam escritos no mesmo -- o quiosque bloqueia a saída com um aviso **Não autorizado para retirada**: *Rick Sanders está marcado como não autorizado para retirada. Siga o seu procedimento de segurança infantil.* Um membro da equipe pode escolher **Ignorar** para prosseguir mesmo assim. O mesmo aviso pode aparecer depois que você tocar em **Confirmar saída**, porque o B1 verifica novamente a lista atual de retirada do núcleo familiar nesse momento. Isso pega alguém que a equipe marcou como **Não autorizado** depois que o quiosque carregou a família. O registro de presença de uma substituição mostra a pessoa que retirou como "OVERRIDE: " seguido do nome digitado e do ID da estação ou da conta de funcionário que o registrou, para que a exceção fique visível depois. Uma estação compartilhada não consegue saber qual voluntário a estava usando, então siga o procedimento da sua igreja para registrar quem aprovou uma substituição.

Ao tocar em uma pessoa de retirada (ou digitar um nome em **Outro** e tocar em **Check Out**), abre-se **Confirmar retirada**, que lista as crianças selecionadas e *Retirando — Nome* (*Ignorar • Retirando — Nome* após uma substituição). Confira os nomes com a pessoa à sua frente e toque em **Confirmar check-out**, ou em **Cancelar** para voltar. O quiosque mostra **Check-out realizado com sucesso** e volta à tela inicial: a tela de busca em uma estação Check-in assistido, ou o teclado de código em uma estação Checkout. O horário da saída e o nome da pessoa de retirada são guardados no registro de presença de cada criança, e a equipe os vê no B1 Admin como **Check-out às** e **Retirado por**. Veja [Detalhes do check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
As pessoas autorizadas e as não autorizadas para retirada são gerenciadas pela equipe da igreja na página de cada pessoa no B1 Admin -- veja [Segurança do check-in](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Chamando um responsável {#paging-a-parent}

Precisa de um responsável durante o culto -- uma troca de fralda, uma criança chorando? A chamada não está mais no quiosque. A equipe com **Editar presença** envia as chamadas pelo [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) no B1 Admin: encontre a criança em uma sala ou em **Famílias recentes**, clique em **Chamar responsável**, digite a mensagem e clique em **Enviar chamada**.

## Reimprimindo etiquetas {#reprinting-labels}

Se uma etiqueta de nome ou de retirada for perdida ou danificada, a equipe em uma estação **Check-in assistido** ou **Checkout** pode reimprimir as etiquetas da família na tela de check-out: digite o código de segurança (ou busque a família pelo nome), confirme que as crianças cujas etiquetas você precisa estão marcadas e depois toque em **Reimprimir etiquetas**. Só as etiquetas das crianças marcadas são reimpressas. A reimpressão usa a mesma impressora, os mesmos modelos de etiqueta e o mesmo código de segurança do check-in original, e o quiosque confirma com **Etiquetas enviadas para a impressora**. Reimprimir não faz o check-out de ninguém.

Depois que a equipe [muda uma criança de sala](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) no Live Check-in, reimprima as etiquetas dela desta forma para que a etiqueta de nome mostre a nova sala. Se os grupos da família não imprimirem etiquetas, o quiosque informa **Não há etiquetas para imprimir.**

Quando você encontra uma família pelo nome e as crianças tiveram check-in em horários diferentes, cada etiqueta mantém o código do seu próprio check-in. **Reimprimir etiquetas** fica desativado se algum dos check-ins selecionados não tiver um código de segurança de 4 caracteres.

Se as etiquetas não puderem ser enviadas, a janela **Etiquetas precisam de atenção** oferece **Tentar impressão novamente** ou **Continuar sem imprimir**.

## Transmissão de emergência {#emergency-broadcast}

A transmissão de emergência, que envia mensagens de texto aos adultos de todos os núcleos familiares com check-in em um culto, saiu das Configurações de Administrador do quiosque e agora está no [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) do B1 Admin. Mantenha o B1 Admin aberto em um celular ou computador na mesa de check-in para que a equipe possa acessá-lo rapidamente. A mesma página tem uma [lista de evacuação](../../b1-admin/attendance/live-check-in.md#evacuation-roster) que você pode congelar e imprimir.

## Artigos relacionados

- [Concluindo o Check-in](./completing-checkin.md) -- de onde vêm os códigos de segurança e as etiquetas de retirada
- [Segurança do check-in](../../b1-admin/attendance/checkin-safety.md) -- configuração de capacidades, proporções, pessoas de retirada e o requisito de provedor de mensagens de texto
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — chamadas aos pais, transmissão de emergência e histórico de retiradas no B1 Admin
- [Configuração da Impressora](../getting-started/printer-setup.md) -- configuração da impressora de etiquetas
- [Configurações de Administrador e PIN do Quiosque](../getting-started/admin-settings.md) — escolha do modo de estação Check-in assistido ou Checkout
