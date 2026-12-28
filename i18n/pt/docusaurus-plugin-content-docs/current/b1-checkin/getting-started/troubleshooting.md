---
title: "Solução de problemas e comportamento offline"
sidebar_label: "Solução de problemas"
description: "Resolva problemas comuns do quiosque B1 Checkin: sem cultos, buscas que falham, etiquetas que não são impressas, acesso à câmera, PINs esquecidos e o que o quiosque pode ou não fazer sem internet."
---

# Solução de problemas e comportamento offline

<div class="article-intro">

A maioria dos problemas do quiosque se resume a uma destas três coisas: o tablet perdeu a conexão com a internet, a impressora não está acessível ou algo ainda não foi configurado no B1 Admin. Esta página lista as mensagens que o quiosque mostra, o que cada uma significa e o que fazer a respeito.

</div>

## O Quiosque Precisa de uma Conexão com a Internet

O B1 Church Checkin se comunica com os servidores da ChurchApps em cada etapa: carregar os cultos, buscar famílias, salvar os check-ins e registrar as retiradas. Ele **não** enfileira check-ins quando está offline. Se o Wi-Fi cair durante um culto, as famílias não conseguem fazer check-in até que ele volte, e nada do que foi tocado durante a queda é registrado. Uma estação de Check-in assistido pode manter uma [lista de espera](#keeping-a-waiting-list-during-an-outage) para que a equipe saiba quem fazer check-in quando a conexão voltar.

O quiosque só mostra **Tudo certo!** e imprime etiquetas depois que o servidor confirma o check-in, então uma família nunca sai com etiquetas de um check-in que não foi salvo.

O que o quiosque mantém no tablet para se recuperar sem problemas:

- O **token de acesso**, a igreja selecionada, a impressora, o PIN e as configurações da estação, para que ele reinicie sem pedir nada.
- As configurações do **logotipo, cores e tela de espera** da igreja, para que continue com a aparência certa enquanto reconecta.
- Os **modelos de etiqueta** baixados mais recentemente, para que as etiquetas continuem sendo impressas com o seu layout se o download do modelo falhar em determinada carga.

Se o tablet iniciar sem conexão, a tela de abertura não consegue entrar e volta para a tela de login. Restabeleça a conexão e reabra o aplicativo, em vez de digitar a senha novamente; o acesso salvo continua no tablet.

### Mantendo uma lista de espera durante uma interrupção {#keeping-a-waiting-list-during-an-outage}

Em uma estação de [Check-in assistido](./admin-settings.md#self-service-and-manned-stations), a tela de busca tem um botão **Lista de chegadas** que também mostra se o quiosque consegue acessar o servidor. Quando o quiosque não consegue acessar o servidor, o botão mostra **Offline**; quando o servidor responde de novo, ele mostra **Conectado**. Quando há famílias esperando, ele mostra a quantidade, por exemplo **Offline · 3 esperando**.

1. Mantenha o tablet conectado aberto e as crianças com os responsáveis.
2. Toque em **Lista de chegadas**. A janela **Aguardando check-in** abre.
3. Digite os **Últimos quatro dígitos do telefone** de cada família que chega e toque em **Adicionar à lista de espera**. A lista mostra o horário de cada entrada e o horário em que ela expira.
4. Quando o quiosque mostrar **Conectado**, toque em **Consultar** em uma entrada. O quiosque faz uma busca por telefone com esses dígitos. Confira se é a família certa e se alguém já tem check-in feito, e então faça o check-in como de costume.
5. Toque em **Remover** na entrada assim que a família tiver feito o check-in.

A lista de espera é apenas um lembrete. Ela não faz check-in de ninguém, não imprime etiquetas ou códigos de retirada, nem permite check-out. Ela guarda somente os últimos quatro dígitos do telefone, neste tablet, por até duas horas, e comporta até 50 entradas. Várias famílias podem ter os mesmos últimos quatro dígitos, então sempre confirme a família. Se a lista não puder ser salva, a janela mostra **Não foi possível atualizar a lista. Verifique o armazenamento do dispositivo ou use uma lista em papel.**

Se a estação reiniciar, reconecte, entre no mesmo tablet com a mesma conta da equipe e selecione a igreja. Na tela de cultos, um serviço com entradas mostra **Retomar lista de espera** com a quantidade; escolha-o e abra a **Lista de chegadas** de novo. Sair limpa a lista de espera de todos os serviços, então conclua-a antes. Mudar a estação para Autoatendimento oculta a lista.

## Mensagens de Inicialização

A tela de abertura informa o que está fazendo: **Inicializando...**, **Verificando atualizações...**, **Baixando atualização...**, **Entrando...** e **Carregando dados da igreja...**.

- O aplicativo verifica uma atualização over-the-air sempre que é iniciado e a instala antes de continuar. Se a verificação falhar (por exemplo, sem conexão), ele segue com a versão já instalada.
- Se o tablet iniciar antes de o Wi-Fi estar pronto, ele mostra **Não foi possível conectar. Tentando novamente...** e tenta de novo a cada 5 segundos. Ele mantém o login e a configuração da estação, então você não precisa fazer nada além de esperar.
- Se o acesso salvo não for mais válido, o quiosque volta para a [tela de login](./logging-in.md).

## Mensagens no Quiosque e o Que Fazer

| Mensagem | Onde | Causa e solução |
|---|---|---|
| **Sem acesso ao check-in** | Seleção de igreja | A conta não tem nenhuma igreja em que possua a permissão **Check-in** ou **Editar presença**. Peça a um administrador que a adicione em **Configurações > Funções** -- veja [Contas do quiosque de check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Toque em **Sair** e entre novamente depois que ela for adicionada. |
| **Não foi possível carregar os cultos.** | Tela de cultos | O tablet não conseguiu acessar o servidor. Verifique o Wi-Fi e toque em **Tentar novamente**. |
| **Nenhum culto configurado ainda** | Tela de cultos | Não existem cultos no B1 Admin. Veja o [guia de configuração de presença](../../b1-admin/attendance/setup.md). |
| **O check-in deste culto abre ...** / **O check-in não está aberto para este culto no momento.** | Tela de cultos | Cada horário de culto tem um [cronograma de check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e todas as janelas estão fechadas. Aguarde, escolha outro culto ou peça a um administrador que amplie a janela. Confirme se o relógio e o fuso horário do tablet estão corretos. |
| **Não foi possível concluir a busca. Tente novamente.** | Busca | A solicitação de busca falhou. Verifique a conexão e toque em **Tentar novamente**. |
| **Nenhuma correspondência encontrada** | Busca | Nenhuma pessoa corresponde aos números ou letras digitados. Experimente o outro modo de busca ou adicione a família no B1 Admin. Visitantes de primeira vez podem usar [Cadastrar como visitante](../check-in/looking-up-members.md#registering-as-a-guest), se estiver habilitado. |
| **Nenhum membro da família encontrado** | Família | A família da pessoa carregou vazia. Confira a família da pessoa no B1 Admin. |
| **Nenhum grupo disponível para este horário** | Selecionar grupo | Nenhum grupo está vinculado a esse horário de culto. Veja a [configuração de presença](../../b1-admin/attendance/setup.md). |
| **Ainda não é possível fazer o check-in** | Check-in concluído | Uma sala está cheia, fechada, com pouca quantidade de voluntários, ou sua janela foi fechada. Toque em **Trocar salas** e escolha outra. Veja [Salas lotadas e proporção de voluntários](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Check-in não confirmado** | Check-in concluído | O quiosque não conseguiu confirmar o check-in com o servidor, geralmente porque a conexão caiu. Nenhuma etiqueta é impressa. Mantenha as crianças com a família, toque em **Voltar à busca**, procure a família de novo e verifique se alguém já aparece como **Já fez check-in** antes de fazer o check-in novamente. Veja [Se algo der errado](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Etiquetas precisam de atenção** | Depois do check-in, da reimpressão ou da impressão de teste | O check-in foi salvo, mas as etiquetas não puderam ser enviadas para a impressora. Verifique a impressora e toque em **Tentar imprimir novamente** (isso envia o conjunto inteiro de novo, então algumas etiquetas podem sair duas vezes) ou em **Continuar sem imprimir**. Em um navegador web, a mensagem diz que a impressão exige uma estação nativa. |
| **Não foi possível adicionar o visitante. Tente novamente.** | Adicionar visitante | O cadastro da pessoa não pôde ser salvo. Verifique a conexão e toque em **Adicionar visitante** novamente. |
| **Nenhum check-in ativo corresponde a esse código.** | Escanear / Check-out | O código não foi encontrado entre os check-ins ativos de hoje. Veja [Escaneando um código de check-in pelo celular](../check-in/scanning-codes.md). |
| **Falha no registro. Verifique a conexão e a permissão de Editar configurações.** | Registrar estação | O quiosque não conseguiu se registrar como estação gerenciada. A conta conectada precisa da permissão **Editar configurações da igreja**. Veja [Registrando uma estação gerenciada](./admin-settings.md#registering-a-managed-station). |

## As Etiquetas Não Estão Sendo Impressas {#labels-are-not-printing}

1. Observe o **status da impressora** na borda direita do cabeçalho, por exemplo **Último envio OK**, **Não detectada** ou **Erro de impressão**. **Sem impressora** significa que **Nenhuma impressora** está selecionada neste tablet. Veja [Status da impressora no cabeçalho](./printer-setup.md#the-printer-status-dot).
2. Abra as [configurações da impressora](./printer-setup.md) (toque no status da impressora, ou em **Trocar impressora** em [Configurações de administrador](./admin-settings.md)) e toque em **Impressão de teste**, ou use **Imprimir etiqueta de teste** no [Diagnóstico da estação](./admin-settings.md#station-diagnostics). Uma etiqueta de teste deve sair em poucos segundos.
3. Se o teste falhar:
   - Confirme que a impressora está ligada e na **mesma rede Wi-Fi** que o tablet. O quiosque imprime pela rede, não por USB ou Bluetooth.
   - Toque em **Buscar novamente**. Se a impressora não for encontrada, [informe-a pelo endereço IP](./printer-setup.md#entering-a-printer-by-ip-address). Impressoras que recebem um novo endereço do roteador toda vez que são ligadas deixarão de imprimir até serem selecionadas de novo, então dê à impressora um endereço reservado.
   - As impressoras Brother QL só imprimem quando o rolo carregado corresponde ao tamanho da etiqueta, **DK-1201 (1,1" x 3,5")**. Um rolo errado falha sem aviso.
   - Se uma impressora ZPL, TSPL ou ESC/POS imprimir linhas de código, nada, ou uma etiqueta com tamanho errado, escolha outra linguagem ou resolução. Veja [Informando uma impressora pelo endereço IP](./printer-setup.md#entering-a-printer-by-ip-address).
   - Depois de mudar a seleção, toque em **Salvar e reiniciar**.
4. Expanda **Diagnóstico** na parte inferior das configurações da impressora para ver o registro dela. Ele registra cada trabalho de impressão, quantas etiquetas foram produzidas e qualquer erro que o driver da impressora tenha retornado. Toque em **Compartilhar** para enviar o registro ao seu contato de suporte, ou em **Limpar** para começar do zero.

Se o check-in terminou, mas nenhuma etiqueta saiu e a família já foi embora, uma [estação de Check-in assistido ou de Check-out](../check-in/checking-out.md#reprinting-labels) pode reimprimir as etiquetas da família pela tela de check-out, usando o código de segurança.

Se um check-in não gerou **nenhuma etiqueta**, mas a impressora funciona, é provável que os grupos escolhidos não tenham **Imprimir crachá** ou **Retirada pelos pais** ativados. Um escaneamento de check-in pelo celular então diz **Você fez check-in! Não são necessárias etiquetas.** Veja [Impressão de etiquetas](../check-in/completing-checkin.md#label-printing).

## Problemas com a Câmera

O escâner precisa de acesso à câmera. Na primeira vez em que ele abre, o tablet pede permissão; toque em **Permitir**. Se o quiosque mostrar **O acesso à câmera é necessário para escanear códigos de check-in.**, toque em **Permitir câmera**. Se esse botão não aparecer, a permissão foi negada definitivamente -- abra as configurações do sistema do tablet, encontre o aplicativo B1 Checkin e permita a câmera ali.

Se a câmera estiver apontando para o lado errado, toque no botão de **inverter** no canto da visualização da câmera. Tanto o escâner de busca quanto o de check-out começam com a câmera escolhida em **Câmera do escâner** nas [Configurações de administrador](./admin-settings.md#the-admin-settings-options) -- **Frontal** por padrão, para um tablet voltado para a família. Para verificar a câmera antes de um culto, use **Testar câmera** no [Diagnóstico da estação](./admin-settings.md#station-diagnostics).

## PIN do Quiosque Esquecido

Não há redefinição de PIN dentro do aplicativo. Limpe os dados do aplicativo ou desinstale e reinstale-o, depois [faça login](./logging-in.md) e configure-o novamente. Veja [Protegendo o quiosque com um PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Uma estação registrada saiu sozinha da conta {#a-registered-station-signed-itself-out}

Uma [estação gerenciada](./admin-settings.md#registering-a-managed-station) volta para a tela de login quando o registro dela foi revogado no B1 Admin, em **Check-in ao vivo > Estações**. Entre com uma conta da equipe e registre o tablet de novo se ele deve continuar funcionando. Se o modo dela mudou sozinho, alguém o alterou na aba **Estações**; a estação muda em cerca de 15 segundos.

## O Quiosque Mostra o Culto, a Igreja ou a Identidade Visual Errados

- **Culto errado** -- abra [Configurações de administrador](./admin-settings.md) e toque em **Trocar culto**.
- **Igreja errada** -- toque em **Sair** nas Configurações de administrador, entre e escolha a igreja certa.
- **Logotipo ou cores antigos** -- toque em **Trocar culto** ou reinicie o aplicativo para que o quiosque recarregue o tema. Veja [Quando as alterações de aparência passam a valer](./kiosk-display.md#when-appearance-changes-take-effect).

## Obtendo Ajuda

Envie um e-mail para [support@churchapps.org](mailto:support@churchapps.org) com o **número da versão** do aplicativo (exibido na parte inferior da tela de login e na tela de Configurações de administrador), o modelo do tablet, o modelo da impressora e uma cópia do registro de **Diagnóstico** se o problema envolver impressão.

## Artigos Relacionados

- [Configuração da impressora](./printer-setup.md)
- [Configurações de administrador e PIN do quiosque](./admin-settings.md)
- [Concluindo o check-in](../check-in/completing-checkin.md)
- [Segurança no check-in](../../b1-admin/attendance/checkin-safety.md)
