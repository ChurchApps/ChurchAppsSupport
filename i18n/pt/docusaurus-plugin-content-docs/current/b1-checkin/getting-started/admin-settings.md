---
title: "Configurações de administrador e PIN do quiosque"
sidebar_label: "Configurações de administrador"
description: "Abra as Configurações de administrador ocultas em um quiosque do B1 Checkin, proteja-as com um PIN, escolha os modos Check-in por autoatendimento, Check-in assistido ou Check-out, registre uma estação gerenciada, execute diagnósticos da estação e saia da conta do tablet."
---

# Configurações de administrador e PIN do quiosque

<div class="article-intro">

Todo tablet do B1 Church Checkin tem uma tela oculta de **Configurações de administrador** para o voluntário ou membro da equipe que cuida dele. Dali você escolhe o modo da estação, troca o culto ou a impressora, testa a estação, protege o quiosque com um PIN, escolhe a câmera do escâner, faz o tablet iniciar no escâner da câmera, registra-o como estação gerenciada ou sai da conta. Essas configurações ficam no próprio tablet, então cada quiosque pode ser configurado de um jeito diferente.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Faça login](./logging-in.md) no quiosque e selecione a sua igreja
- Saiba o PIN do quiosque -- não há como redefini-lo de dentro do aplicativo

</div>

## Abrindo as Configurações de Administrador

As Configurações de administrador ficam propositalmente ocultas, para que as famílias que usam o quiosque não possam alterar a configuração.

1. Toque no **logotipo da igreja** no cabeçalho **sete vezes** em sequência rápida. Pause por mais de dois segundos e a contagem recomeça. O gesto só funciona depois que uma igreja foi selecionada.
2. Se um PIN do quiosque estiver definido, aparece a janela **Digite o PIN de administrador**. Digite o PIN no teclado numérico e toque em **OK**.
3. A tela **Configurações de administrador** se abre.

Toque em **Voltar ao quiosque**, na parte inferior, para sair. O quiosque limpa qualquer família em andamento e volta à tela inicial do seu modo de estação (a tela de busca ou o teclado de check-out em uma estação de Check-out), ou à tela de cultos se nenhum culto estiver selecionado ainda.

:::tip
Depois que um serviço é selecionado, um pequeno indicador de status da impressora fica na borda direita do cabeçalho. Tocar nele abre diretamente as [configurações da impressora](./printer-setup.md); o pedido de PIN aparece antes, se houver um PIN definido. Veja [Status da impressora no cabeçalho](./printer-setup.md#the-printer-status-dot).
:::

## As Opções das Configurações de Administrador {#the-admin-settings-options}

A tela tem duas partes: **Modo da estação** no topo e **Configurações do dispositivo** abaixo.

| Opção | O que faz |
|---|---|
| **Modo da estação** | Escolha **Autoatendimento**, **Check-in assistido** ou **Check-out**. Veja [Modos de estação](#self-service-and-manned-stations). |
| **Trocar culto** | Volta para a [tela de cultos](../check-in/selecting-service.md) para que você escolha outro culto para este quiosque. |
| **Trocar impressora** | Abre as [configurações da impressora](./printer-setup.md) para buscar, selecionar e testar uma impressora de etiquetas. |
| **Diagnóstico da estação** | Verifica a conexão, o serviço, a câmera e a impressora. Veja [Diagnóstico da estação](#station-diagnostics). |
| **Definir PIN de administrador** / **Alterar PIN de administrador** | Cria ou altera o PIN que protege as Configurações de administrador. Veja [Protegendo o quiosque com um PIN](#protecting-the-kiosk-with-a-pin). |
| **Câmera do escâner** | Mostra **Frontal** ou **Traseira**. Toque para alternar com qual câmera os escâneres de código são abertos. A câmera frontal é o padrão, para um tablet voltado para a família. |
| **Iniciar no escâner** | Chave. Abre o escâner da câmera em vez do teclado numérico e volta a ele após cada check-in. Não aparece no modo Check-out. Veja [Iniciando no escâner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Registrar estação** | Transforma este tablet em uma estação gerenciada com seu próprio login de dispositivo. Só aparece até que o tablet seja registrado. Veja [Registrando uma estação gerenciada](#registering-a-managed-station). |
| **Servidor** | Mostra **Servidor padrão**, ou o endereço do servidor B1 da sua igreja. Só altere se a sua igreja tiver o próprio servidor; alterá-lo desconecta o tablet. Veja [Usando o seu próprio servidor B1](./logging-in.md#using-your-own-b1-server). |
| **Sair** | Desconecta o tablet. Veja [Saindo](#logging-out). |

O número da versão do aplicativo aparece na parte inferior da tela. Tenha-o à mão se entrar em contato com o suporte.

:::info
A opção **Transmissão de emergência** saiu do quiosque. Agora a equipe envia transmissões de emergência e chamadas a pais pela [Check-in ao vivo](../../b1-admin/attendance/live-check-in.md) no B1 Admin.
:::

## Protegendo o Quiosque com um PIN {#protecting-the-kiosk-with-a-pin}

O quiosque pede um PIN como parte da configuração: logo depois que você [seleciona sua igreja](./logging-in.md#selecting-your-church), e sempre que o aplicativo inicia em um tablet que não tem PIN, a tela **Definir PIN de administrador** pede que você crie *um PIN de 4 a 6 dígitos para proteger as configurações de administrador* antes que a tela de cultos abra.

### Definindo um PIN

1. Na tela **Definir PIN de administrador** (ou em Configurações de administrador, **Definir PIN de administrador**), digite **de 4 a 6 dígitos** no teclado numérico em **Digite um PIN**. Os seis círculos acima do teclado são preenchidos conforme você digita; os dois últimos são tracejados porque são opcionais. Toque em **Continuar**. Um PIN com menos de quatro dígitos mostra **O PIN deve ter pelo menos 4 dígitos**.
2. Em **Confirme seu PIN**, digite os mesmos dígitos novamente e toque em **Confirme seu PIN**. Se as duas entradas forem diferentes, o aplicativo mostra **Os PINs não coincidem. Tente novamente.** e limpa a segunda entrada.

O PIN passa a valer imediatamente. A partir de agora, o gesto de sete toques e o indicador de impressora no cabeçalho pedem o PIN.

### Alterando o PIN

1. Abra as Configurações de administrador (digitando o PIN atual) e toque em **Alterar PIN de administrador**.
2. Digite o **PIN atual** e toque em **OK**.
3. Digite o **novo PIN** e toque em **Continuar**, depois confirme-o.

### PIN Errado e Bloqueio

Cada entrada errada mostra **PIN incorreto. Tente novamente.** com a quantidade de tentativas restantes. Após **três** tentativas erradas, o teclado é bloqueado por **30 segundos**, com uma contagem regressiva e a mensagem **Muitas tentativas sem sucesso. Aguarde.** A contagem é zerada quando o bloqueio termina ou quando um PIN correto é digitado.

:::warning
Não há opção de "esqueci o PIN". O PIN fica armazenado apenas no tablet; então, se ninguém se lembrar dele, o único jeito de voltar às Configurações de administrador é limpar os dados do aplicativo ou desinstalá-lo e instalá-lo de novo, depois [fazer login](./logging-in.md) e configurar o quiosque outra vez. Anote o PIN em um lugar que a sua equipe de check-in consiga encontrar.
:::

### Removendo o PIN

O PIN não pode ser removido sozinho. [Sair](#logging-out) apaga o PIN junto com a seleção de igreja; depois de entrar de novo e escolher a igreja, o quiosque pede um novo PIN.

## Modos de estação {#self-service-and-manned-stations}

Em **Modo da estação**, toque em um dos três modos. A escolha se aplica somente a este tablet e é lembrada entre reinicializações.

| Modo | Exibido no tablet como | O que a estação faz |
|---|---|---|
| **Autoatendimento** | *As famílias fazem o check-in sozinhas e imprimem as etiquetas.* | O padrão. As famílias pesquisam ou escaneiam, escolhem as salas e imprimem as próprias etiquetas. Não há check-out nesta estação. |
| **Check-in assistido** | *Ajude as famílias, gerencie chegadas em espera e faça as retiradas.* | Para uma mesa em que um voluntário está em pé. Adiciona as ferramentas de check-out, a edição de perfil e a lista de espera (veja abaixo). |
| **Check-out** | *Verifique as retiradas e volte ao teclado de código.* | Uma mesa só para retiradas. A estação abre no teclado de código do [check-out](../check-in/checking-out.md) em vez da tela de busca e volta a ele após cada retirada. Não pode fazer check-in de ninguém. |

O **Check-in assistido** adiciona estas ferramentas:

- Um botão **Fazer check-out** na [tela de busca](../check-in/looking-up-members.md), que abre o [fluxo de check-out](../check-in/checking-out.md) com digitação do código de segurança, escaneamento e busca por nome ou telefone.
- Um **ícone de lápis** em cada cartão de membro da família, para [editar o perfil da pessoa](../check-in/household-review.md#editing-a-profile-manned-stations) -- nome, data de nascimento, celular, e-mail e observações da etiqueta de nome. Estações registradas não mostram o lápis.
- **Reimprimir etiquetas** na tela de check-out.
- A **Lista de chegadas**, uma lista de espera para famílias que chegam enquanto o quiosque não consegue acessar o servidor. Veja [Manter uma lista de espera durante uma interrupção](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Uma estação de **Check-out** também tem check-out, reimpressão, escaneamento e busca por nome. Como nunca faz check-in de ninguém, ela ignora a programação de check-in do culto e continua abrindo mesmo quando a janela de check-in de todos os horários de culto está fechada.

:::tip
Uma configuração comum é um ou dois quiosques de Autoatendimento no saguão, uma estação de Check-in assistido na mesa infantil para dúvidas e etiquetas perdidas, e uma estação de Check-out perto das portas das salas no momento da retirada.
:::

Depois que um tablet é [registrado](#registering-a-managed-station), o modo dele é gerenciado pelo B1 Admin e as opções de modo no tablet ficam acinzentadas. A tela mostra **Gerenciado no B1Admin** e o nome da estação.

## Diagnóstico da estação {#station-diagnostics}

Toque em **Diagnóstico da estação** para testar a estação antes de abrir o check-in. A tela verifica:

- **Membership API** e **Attendance API** -- **Conectado**, ou **Verifique a conexão ou as permissões** se o tablet não conseguir acessar o servidor ou se a conta não tiver acesso. Toque em **Executar verificações novamente** para repetir.
- **Serviço** -- os nomes dos horários do serviço selecionado, ou **Selecione um serviço**.
- **Câmera** -- toque em **Testar câmera** para abrir uma prévia com a câmera do escâner selecionada. Ela informa **Prévia aberta**, **Permissão negada** ou **Câmera indisponível**.
- **Impressora de etiquetas** -- o modelo da impressora selecionada, ou **Nenhuma impressora selecionada**. Toque em **Imprimir etiqueta de teste** para imprimir uma etiqueta de teste curta, depois confira a própria etiqueta: **Driver confirmado · verifique a etiqueta** significa que a impressora aceitou o pedido. Em um navegador web esta linha mostra **Requer o aplicativo nativo**.

## Registrando uma estação gerenciada {#registering-a-managed-station}

Por padrão, um quiosque permanece conectado com a conta da equipe que fez login, e pode fazer tudo o que as permissões dessa conta permitem. Registrar o tablet troca esse login por um login de dispositivo próprio, que só pode fazer as tarefas do quiosque permitidas pelo modo da estação. As estações registradas são listadas, renomeadas, alternadas entre modos e revogadas na aba **Estações** do [Check-in ao vivo](../../b1-admin/attendance/live-check-in.md#stations) no B1 Admin.

A conta conectada ao quiosque precisa da permissão **Editar configurações da igreja** para registrar uma estação.

1. Conclua os check-ins em andamento e limpe a lista de espera.
2. Em **Modo da estação**, escolha o modo que esta estação deve usar.
3. Toque em **Registrar estação**.
4. Digite um **Nome da estação** (até 60 caracteres), como "Check-out do berçário", e toque em **Registrar dispositivo**.

O quiosque substitui o login da equipe pelo da estação e volta à tela inicial. Se o registro falhar, ele mostra **Falha no registro. Verifique a conexão e a permissão de Editar configurações.**

Depois do registro:

- O aplicativo nativo mantém o registro entre reinicializações e entra automaticamente com ele. Em um navegador web, o registro dura somente até a página ser recarregada.
- A estação verifica com o servidor aproximadamente a cada 15 segundos. Quando alguém muda o modo dela no B1 Admin, a estação limpa a família na tela e muda para a tela inicial do novo modo. Quando a estação é revogada, ela sai da conta e volta à tela de login.
- A estação ainda pode buscar famílias, fazer check-in delas, adicionar visitantes e registrar retiradas conforme o seu modo permite, mas não pode editar perfis.
- Entrar no tablet com uma conta da equipe de novo remove o registro da estação do tablet. Revogue o registro antigo no B1 Admin para que ele não continue listado.

:::warning
Sair de um tablet registrado não revoga o registro no servidor. Quando você desativar ou substituir um tablet, revogue-o na aba **Estações** do Check-in ao vivo.
:::

## Iniciando no Escâner

Ative **Iniciar no escâner** em uma estação onde a maioria das famílias faz [check-in pelo celular](../../b1-church/checkin/self-checkin.md) primeiro e só precisa que as etiquetas sejam impressas. A tela de busca abre direto no escâner da câmera e permanece nele depois que as etiquetas de cada família são impressas. Os detalhes estão em [Escaneando um código de check-in pelo celular](../check-in/scanning-codes.md#starting-on-the-scanner).

## Saindo {#logging-out}

1. Abra as Configurações de administrador e toque em **Sair**.
2. Uma janela pergunta **Tem certeza de que deseja sair?** e avisa: *Sair limpa suas listas de espera nesta estação para todos os serviços. Conclua antes os check-ins pendentes.* Toque em **Sair** para confirmar ou em **Cancelar** para continuar conectado.

Sair remove o acesso salvo (ou o registro da estação), a seleção de igreja, o PIN do quiosque e qualquer lista de espera, redefine o modo da estação para **Autoatendimento** e volta para a [tela de login](./logging-in.md). As configurações de impressora selecionada, **Câmera do escâner**, **Iniciar no escâner** e **Servidor** permanecem no tablet; então, depois de entrar de novo, você não precisa configurar a impressora outra vez.

:::warning
Saia somente quando precisar trocar de conta ou de igreja. Um quiosque desconectado precisa do e-mail da conta, da senha e de qualquer código de dois fatores antes de conseguir fazer check-in de alguém.
:::

## O Que Fica Armazenado no Tablet

| Item | Onde é definido | Apagado por |
|---|---|---|
| Token de acesso (não a sua senha), ou o registro da estação | [Entrando](./logging-in.md) ou **Registrar estação** | Sair |
| Igreja selecionada e o logotipo dela | Seleção de igreja | Sair |
| PIN do quiosque e bloqueio | Configurações de administrador | Sair |
| Modo da estação | Configurações de administrador (ou B1 Admin para uma estação registrada) | Sair, que a redefine para Autoatendimento |
| Lista de espera (somente os últimos quatro dígitos do telefone, por até duas horas) | Lista de chegadas em uma estação de Check-in assistido | Remoção de cada entrada, expiração ou Sair |
| Impressora selecionada | [Configurações da impressora](./printer-setup.md) | Escolher **Sem impressora** |
| Câmera do escâner, Iniciar no escâner | Configurações de administrador | Alterar a configuração |
| Endereço do servidor, se a sua igreja tiver o próprio | Tela de login ou Configurações de administrador | **Usar o servidor padrão** |
| Modelos de etiqueta em cache e tema do quiosque | Baixados automaticamente | Atualizados a cada carregamento |

## Artigos Relacionados

- [Entrando](./logging-in.md) -- como entrar e selecionar uma igreja
- [Configuração da impressora](./printer-setup.md) -- como escolher e testar uma impressora de etiquetas
- [Check-out e segurança das crianças](../check-in/checking-out.md) -- as ferramentas das estações de check-in assistido e de check-out
- [Check-in ao vivo](../../b1-admin/attendance/live-check-in.md) -- supervisão das salas e gerenciamento de estações registradas no B1 Admin
- [Tela do quiosque, tela de espera e idioma](./kiosk-display.md) -- as configurações da igreja inteira que este quiosque respeita
