---
title: "Saída e Segurança da Criança"
description: "Faça a saída de crianças em uma estação manual do B1 Checkin com códigos de segurança, pessoas de retirada verificadas, chamadas aos pais, reimpressão de etiquetas e avisos de emergência."
---

# Saída e Segurança da Criança

<div class="article-intro">

A saída fecha o ciclo do check-in infantil: um responsável apresenta o código de segurança da etiqueta de retirada (ou a equipe busca a família pelo nome ou telefone), o quiosque verifica quem está retirando a criança e as crianças têm a saída registrada. As estações com voluntários também recebem ferramentas de segurança: verificação de pessoas autorizadas para retirada, mensagens para chamar os pais, reimpressão de etiquetas de segurança e um aviso de emergência.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- A saída está disponível nas estações configuradas no modo **manual** (com voluntários) nas configurações de administrador do quiosque
- As crianças precisam ter feito [check-in](./completing-checkin.md) hoje. A etiqueta de retirada impressa com o código de segurança é a forma usual, mas a equipe também pode localizar a família pelo nome ou telefone
- Chamadas e avisos de emergência exigem que a sua igreja tenha um provedor de mensagens de texto conectado no B1 Admin

</div>

## Iniciando uma Saída

1. Em uma estação com voluntários, toque em **Check Out** na tela de busca.
2. Digite o **código de segurança** de 4 caracteres da etiqueta de retirada da família. Você pode digitá-lo, usar o teclado na tela ou escanear o código de barras da etiqueta com um leitor USB ou Bluetooth -- o código é enviado automaticamente assim que os 4 caracteres forem inseridos.
   - Sem leitor? Toque em **Escanear** abaixo do campo do código para usar a câmera do tablet. Segure o código QR ou o código de barras da etiqueta de retirada diante da câmera na janela **Escanear código de retirada** e o código será inserido para você. A câmera traseira é usada por padrão; toque no botão de inverter para trocar de câmera, ou em **Cancelar** para voltar à digitação.
3. O quiosque mostra as crianças com check-in feito sob esse código.

### Encontrando uma família sem o código

Se o responsável perdeu a etiqueta de retirada ou fez check-in sem imprimir uma, a equipe pode buscar a família:

1. Na tela **Check Out**, toque em **Buscar por nome**.
2. Digite pelo menos 2 letras do sobrenome da família e toque em **Buscar**. Para usar um número de telefone, toque em **Usar número de telefone** e digite pelo menos 4 dígitos.
3. Toque em uma pessoa nos resultados. O quiosque encontra todos do domicílio dessa pessoa que fizeram check-in hoje e ainda não tiveram a saída registrada.

Se ninguém do domicílio tiver check-in, o quiosque informa **Ninguém deste domicílio fez check-in no momento.** Toque em **Nova busca** para tentar novamente, ou em **Digitar código** para voltar ao teclado de código.

Se um código for digitado errado, o quiosque mostra **Nenhum check-in ativo corresponde a esse código. Tente novamente.** e limpa o campo; um problema de conexão mostra **Não foi possível buscar esse código. Tente novamente.** Você vê essa mesma mensagem, seja por código ou por nome, quando o quiosque não consegue carregar a lista de retirada da família ou uma das crianças. Ele para nesse ponto para que ninguém marcado como **Não autorizado** seja perdido. Tente novamente e, se o problema continuar, procure a família no B1 Admin e siga o procedimento de segurança infantil da sua igreja. O teclado de código oferece apenas os caracteres que um código pode conter (dígitos de 2 a 9 e consoantes), então um código nunca inclui vogal, 0 ou 1.

:::warning
Buscar uma família pelo nome dispensa a conferência do código de segurança. Por isso, siga o procedimento de segurança infantil da sua igreja, como conferir um documento ou confirmar a pessoa na lista de retirada autorizada do domicílio, antes de fazer a saída das crianças dessa forma.
:::

## Escolhendo quais crianças fazer saída

Em **Fazendo check-out**, cada criança aparece com uma caixa de seleção, e todas começam marcadas. Desmarque as crianças que ficam, por exemplo quando um dos pais busca um bebê enquanto um irmão mais velho fica para um culto posterior. Somente as crianças marcadas têm a saída registrada; as outras continuam com check-in e podem ter a saída feita depois com o mesmo código.

Se você desmarcar todas, o quiosque mostra "Selecione pelo menos uma criança para fazer check-out." e os botões de retirada ficam desabilitados até que você marque pelo menos uma criança.

## Verificando quem está retirando

A tela de saída pergunta quem está buscando as crianças:

- As **pessoas autorizadas para retirada** do domicílio aparecem como cartões tocáveis, com foto e parentesco -- toque na pessoa que está diante de você.
- Os **adultos do domicílio** também aparecem em uma grade de fotos.
- **Outro** permite digitar o nome (com pelo menos 2 caracteres) de alguém que não está na lista e, em seguida, tocar em **Check Out**.

Se um nome digitado corresponder a alguém marcado como **Não autorizado** para aquele domicílio -- a comparação tolera diferenças de maiúsculas, ordem das palavras e pequenos erros de digitação --, o quiosque bloqueia a saída com um aviso **Não autorizado para retirada**: *Rick Sanders está marcado como não autorizado para retirada. Siga o seu procedimento de segurança infantil.* Um membro da equipe pode escolher **Ignorar** para prosseguir mesmo assim; o registro de presença então mostra a pessoa de retirada como "OVERRIDE: " seguido do nome digitado, para que a exceção fique visível depois.

Ao tocar em uma pessoa de retirada (ou digitar um nome em **Outro** e tocar em **Check Out**), as crianças selecionadas têm a saída registrada. O horário da saída e o nome da pessoa de retirada são guardados no registro de presença de cada criança, e a equipe os vê no B1 Admin como **Saída registrada** e **Retirado por**. Veja [Detalhes do check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
As pessoas autorizadas e as não autorizadas para retirada são gerenciadas pela equipe da igreja na página de cada pessoa no B1 Admin -- veja [Segurança do check-in](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Chamando um responsável

Precisa de um responsável durante o culto -- uma troca de fralda, uma criança chorando? Na tela de saída de uma estação com voluntários, a equipe pode enviar uma **chamada**: uma mensagem de texto para os pais ou responsáveis da criança, pelo provedor de mensagens de texto da igreja.

1. Digite o código de segurança da criança (ou busque a família pelo nome) para que o check-in dela apareça na tela.
2. Toque em **Chamar responsável**.
3. Toque na mensagem pronta -- **Por favor, venha ao Berçário.** (usando a sala de retirada da criança) ou **Por favor, venha ao check-in.** quando nenhuma sala se aplicar -- ou digite uma **Mensagem personalizada** e toque em **Enviar mensagem personalizada**.
4. O quiosque informa **Enviado para 2 telefone(s). 0 ignorado(s).** Os pais que recusaram mensagens de texto ou não têm celular cadastrado são ignorados. Toque em **OK** para fechar.

Se a igreja não tiver um provedor de mensagens de texto, o quiosque informa **Nenhum provedor de SMS configurado -- configure-o nas configurações de mensagens de texto do B1Admin.**

## Reimprimindo etiquetas {#reprinting-labels}

Se uma etiqueta de nome ou de retirada for perdida ou danificada, a equipe em uma estação com voluntários pode reimprimir as etiquetas da família na tela de saída: digite o código de segurança (ou busque a família pelo nome) e toque em **Reimprimir etiquetas**. A reimpressão usa a mesma impressora, os mesmos modelos de etiqueta e o mesmo código de segurança do check-in original, e o quiosque confirma com **Etiquetas enviadas para a impressora**. Se os grupos da família não imprimem etiquetas, ele informa **Não há etiquetas para imprimir.**

Quando você encontra uma família pelo nome e as crianças foram registradas em horários diferentes, cada etiqueta mantém o código do seu próprio check-in. **Reimprimir etiquetas** fica desativado se algum dos check-ins na tela não tiver um código de segurança de 4 caracteres.

## Transmissão de emergência {#emergency-broadcast}

Em uma emergência, a equipe pode enviar uma mensagem de texto aos responsáveis de **todas as crianças com check-in** no culto atual de uma só vez:

1. Abra as [Configurações de Administrador](../getting-started/admin-settings.md) do quiosque (7 toques rápidos no logotipo do cabeçalho, mais o PIN se houver um).
2. Toque em **Transmissão de emergência**. Esta opção funciona em qualquer estação, não apenas nas estações com voluntários.
3. Toque no **culto** para o qual a transmissão será feita. O culto atual do quiosque já vem selecionado; a mensagem vai para os responsáveis de todos que fizeram check-in nesse culto hoje.
4. Digite a **Mensagem** (com pelo menos 2 caracteres) e depois digite **EMERGENCY** no campo **Type EMERGENCY to confirm** -- o botão **Enviar transmissão** permanece desabilitado até que você faça isso.
5. O quiosque informa **Enviado para 42 telefone(s). 3 ignorado(s).** -- "ignorado" significa que a pessoa recusou mensagens de texto ou não tem celular cadastrado. Toque em **OK** para fechar.

:::warning
A transmissão vai para todos os domicílios com check-in no culto selecionado. Use-a apenas em emergências reais -- evacuações, bloqueios de segurança e clima severo.
:::

## Artigos relacionados

- [Concluindo o Check-in](./completing-checkin.md) -- de onde vêm os códigos de segurança e as etiquetas de retirada
- [Segurança do check-in](../../b1-admin/attendance/checkin-safety.md) -- configuração de capacidades, proporções, pessoas de retirada e o requisito de provedor de mensagens de texto
- [Configuração da Impressora](../getting-started/printer-setup.md) -- configuração da impressora de etiquetas
- [Configurações de Administrador e PIN do Quiosque](../getting-started/admin-settings.md) -- ativação do modo de estação com voluntários
