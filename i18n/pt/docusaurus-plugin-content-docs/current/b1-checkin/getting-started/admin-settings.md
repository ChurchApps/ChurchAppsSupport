---
title: "Configurações de administrador e PIN do quiosque"
sidebar_label: "Configurações de administrador"
description: "Abra as Configurações de administrador ocultas em um quiosque do B1 Checkin, proteja-as com um PIN, alterne entre os modos de autoatendimento e estação com voluntário e saia da conta do tablet."
---

# Configurações de administrador e PIN do quiosque

<div class="article-intro">

Todo tablet do B1 Church Checkin tem uma tela oculta de **Configurações de administrador** para o voluntário ou membro da equipe que cuida dele. Dali você troca o culto ou a impressora, protege o quiosque com um PIN, ativa as ferramentas de estação com voluntário, faz o tablet iniciar no escâner da câmera, envia uma transmissão de emergência ou sai da conta. Essas configurações ficam no próprio tablet, então cada quiosque pode ser configurado de um jeito diferente.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Faça login](./logging-in.md) no quiosque e selecione a sua igreja
- Se um PIN do quiosque já tiver sido definido, saiba o PIN -- não há como redefini-lo de dentro do aplicativo

</div>

## Abrindo as Configurações de Administrador

As Configurações de administrador ficam propositalmente ocultas, para que as famílias que usam o quiosque não possam alterar a configuração.

1. Toque no **logotipo da igreja** no cabeçalho **sete vezes** em sequência rápida. Pause por mais de dois segundos e a contagem recomeça.
2. Se um PIN do quiosque estiver definido, aparece a janela **Digite o PIN de administrador**. Digite o PIN no teclado numérico e toque em **OK**.
3. A tela **Configurações de administrador** se abre.

Toque em **Voltar ao quiosque**, na parte inferior, para retornar à tela de onde você veio.

:::tip
Quando uma impressora está selecionada, um pequeno indicador de status aparece na borda direita do cabeçalho. Tocar nele abre diretamente as [configurações da impressora](./printer-setup.md); o pedido de PIN aparece antes, se houver um PIN definido.
:::

## As Opções das Configurações de Administrador

| Opção | O que faz |
|---|---|
| **Trocar culto** | Volta para a [tela de cultos](../check-in/selecting-service.md) para que você escolha outro culto para este quiosque. |
| **Trocar impressora** | Abre as [configurações da impressora](./printer-setup.md) para buscar, selecionar e testar uma impressora de etiquetas. |
| **Definir PIN de administrador** / **Alterar PIN de administrador** | Cria ou altera o PIN que protege as Configurações de administrador. O rótulo mostra **Definir PIN de administrador** até que exista um PIN. Veja [Protegendo o quiosque com um PIN](#protecting-the-kiosk-with-a-pin). |
| **Transmissão de emergência** | Envia mensagens de texto aos responsáveis de todas as famílias com check-in em um culto. Veja [Transmissão de emergência](../check-in/checking-out.md#emergency-broadcast). |
| **Modo estação com voluntário** | Chave. Adiciona check-out, chamada de pais, reimpressão e edição de perfil a esta estação. Veja [Autoatendimento e estações com voluntário](#self-service-and-manned-stations). |
| **Iniciar no escâner** | Chave. Abre o escâner da câmera em vez do teclado numérico e volta a ele após cada check-in. Veja [Iniciando no escâner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Sair** | Desconecta o tablet da conta do quiosque. Veja [Saindo](#logging-out). |

O número da versão do aplicativo aparece na parte inferior da tela. Tenha-o à mão se entrar em contato com o suporte.

## Protegendo o Quiosque com um PIN {#protecting-the-kiosk-with-a-pin}

Sem PIN, qualquer pessoa que conheça o gesto de sete toques pode abrir as Configurações de administrador. Um PIN é fortemente recomendado em qualquer tablet deixado em um saguão.

### Definindo um PIN

1. Abra as Configurações de administrador e toque em **Definir PIN de administrador**.
2. Em **Digite um PIN**, digite **de 4 a 6 dígitos** no teclado numérico. Os seis círculos acima do teclado são preenchidos conforme você digita; os dois últimos são tracejados porque são opcionais. Toque em **Continuar**. Um PIN com menos de quatro dígitos mostra **O PIN deve ter pelo menos 4 dígitos**.
3. Em **Confirme seu PIN**, digite os mesmos dígitos novamente e toque em **Confirme seu PIN**. Se as duas entradas forem diferentes, o aplicativo mostra **Os PINs não coincidem. Tente novamente.** e limpa a segunda entrada.

O PIN passa a valer imediatamente. A partir de agora, o gesto de sete toques e o indicador da impressora no cabeçalho pedem o PIN.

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

O PIN não pode ser removido sozinho. [Sair](#logging-out) apaga o PIN junto com a seleção de igreja; depois de entrar de novo, o quiosque fica desbloqueado até que você defina um novo PIN.

## Autoatendimento e Estações com Voluntário {#self-service-and-manned-stations}

Todo quiosque começa no modo **autoatendimento**, no qual as famílias fazem todo o check-in sozinhas. Ativar o **Modo estação com voluntário** adiciona ferramentas destinadas a uma estação em que um voluntário está em pé:

- Um botão **Fazer check-out** na [tela de busca](../check-in/looking-up-members.md), que abre o [fluxo de check-out](../check-in/checking-out.md) com digitação do código de segurança, escaneamento e busca por nome ou telefone.
- Um **ícone de lápis** em cada cartão de membro da família, para [editar o perfil da pessoa](../check-in/household-review.md#editing-a-profile-manned-stations) -- nome, data de nascimento, celular, e-mail e observações da etiqueta de nome.
- Os botões **Chamar um pai** e **Reimprimir etiquetas** na tela de check-out.

A chave se aplica somente a este tablet e é lembrada entre reinicializações. Toque na linha ou na chave para alternar; a mudança passa a valer na próxima vez que a tela de busca for exibida.

:::tip
Uma configuração comum é um ou dois quiosques de autoatendimento no saguão, mais uma estação com voluntário na mesa de check-in infantil, para check-out, dúvidas e etiquetas perdidas.
:::

## Iniciando no Escâner

Ative **Iniciar no escâner** em uma estação onde a maioria das famílias faz [check-in pelo celular](../../b1-church/checkin/self-checkin.md) primeiro e só precisa que as etiquetas sejam impressas. A tela de busca abre direto no escâner da câmera e permanece nele depois que as etiquetas de cada família são impressas. Os detalhes estão em [Escaneando um código de check-in pelo celular](../check-in/scanning-codes.md#starting-on-the-scanner).

## Saindo {#logging-out}

1. Abra as Configurações de administrador e toque em **Sair**.
2. Uma confirmação do **Menu secreto** pergunta **Tem certeza de que deseja sair?** Toque em **Sair** para confirmar ou em **Cancelar** para continuar conectado.

Sair remove o acesso salvo, a seleção de igreja e o PIN do quiosque, e volta para a [tela de login](./logging-in.md). As configurações de impressora selecionada, **Modo estação com voluntário** e **Iniciar no escâner** permanecem no tablet; então, depois de entrar de novo, você não precisa configurar a impressora outra vez.

:::warning
Saia somente quando precisar trocar de conta ou de igreja. Um quiosque desconectado precisa do e-mail da conta, da senha e de qualquer código de dois fatores antes de conseguir fazer check-in de alguém.
:::

## O Que Fica Armazenado no Tablet

| Item | Onde é definido | Apagado por |
|---|---|---|
| Token de acesso (não a sua senha) | [Entrando](./logging-in.md) | Sair |
| Igreja selecionada e o logotipo dela | Seleção de igreja | Sair |
| PIN do quiosque e bloqueio | Configurações de administrador | Sair |
| Impressora selecionada | [Configurações da impressora](./printer-setup.md) | Escolher **Sem impressora** |
| Modo estação com voluntário, Iniciar no escâner | Configurações de administrador | Desligar a chave |
| Modelos de etiqueta em cache e tema do quiosque | Baixados automaticamente | Atualizados a cada carregamento |

## Artigos Relacionados

- [Entrando](./logging-in.md) -- como entrar e selecionar uma igreja
- [Configuração da impressora](./printer-setup.md) -- como escolher e testar uma impressora de etiquetas
- [Check-out e segurança das crianças](../check-in/checking-out.md) -- as ferramentas da estação com voluntário
- [Tela do quiosque, tela de espera e idioma](./kiosk-display.md) -- as configurações da igreja inteira que este quiosque respeita
