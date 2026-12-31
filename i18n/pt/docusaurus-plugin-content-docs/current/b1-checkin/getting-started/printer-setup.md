---
title: "Configuração da Impressora"
description: "Configure uma impressora de etiquetas de rede Brother QL, Zebra ou outra para os quiosques B1 Checkin: encontre-a no Wi-Fi ou informe o endereço IP, faça um teste de impressão, leia o registro de diagnóstico e salve a seleção."
---

# Configuração da Impressora

<div class="article-intro">

O B1 Church Checkin pode imprimir etiquetas com nomes e comprovantes de retirada para pais em uma impressora de etiquetas de rede. Configurar a impressora é opcional -- você pode usar o aplicativo sem impressora, apenas para o registro de presença.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- [Faça login](./logging-in.md) no aplicativo B1 Church Checkin e selecione sua igreja
- Conecte uma impressora de etiquetas de rede compatível à mesma rede Wi-Fi do tablet

</div>

## Impressoras e Etiquetas Compatíveis {#supported-printers-and-labels}

O quiosque imprime pela rede local (Wi-Fi) nestas impressoras:

- Impressoras de etiquetas **Brother QL** com suporte a rede, como as QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W e QL-580N.
- Impressoras de etiquetas **Zebra** com suporte a rede.
- **Outras impressoras de etiquetas de rede** que entendem a linguagem de impressão ZPL ou TSPL, em 203 ou 300 dpi. A maioria das outras marcas usa uma das duas.
- **Impressoras de recibo de rede** que entendem ESC/POS e usam rolos de 80 mm. Cada etiqueta é impressa como uma faixa ao longo do rolo.

A busca encontra impressoras Brother QL e Zebra. Adicione qualquer outra impressora [informando o endereço IP dela](#entering-a-printer-by-ip-address). O manual da sua impressora informa qual linguagem ela entende e a sua resolução (dpi).

Impressoras somente USB e somente Bluetooth não são compatíveis; a impressora precisa ter um endereço IP na mesma rede do tablet.

O modelo de etiqueta padrão do B1 Checkin é dimensionado para etiquetas de **1,1" x 3,5"**. Se você estiver usando uma **impressora Brother QL**, deve usar etiquetas **Brother DK-1201** (1,1" x 3,5"). As impressoras Brother detectam o tamanho da etiqueta a partir do rolo físico carregado na impressora -- se o rolo não corresponder ao tamanho do modelo, a impressora não imprimirá. Não use um tamanho diferente.

Para uma Zebra ou outra impressora de etiquetas, coloque etiquetas de 1,1" x 3,5" e execute a calibração de etiquetas da própria impressora antes da primeira impressão, para que ela saiba onde cada etiqueta começa.

[Etiquetas Brother DK-1201 Compatíveis -- 12 Rolos (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Recomendações de hardware estão em [Check-In: Hardware recomendado](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Acessando as Configurações da Impressora {#accessing-printer-settings}

Você pode abrir a tela **Selecionar uma impressora** a qualquer momento pelo menu **Configurações de Administrador**:

1. Toque no **logotipo da igreja** no cabeçalho **sete vezes** em rápida sucessão (dentro de dois segundos).
2. Se um PIN de quiosque tiver sido definido, insira o PIN quando solicitado.
3. Na tela Configurações de Administrador, toque em **Alterar Impressora**.

Depois que um serviço é selecionado, você também pode tocar no pequeno **indicador de status da impressora** à direita do cabeçalho (PIN obrigatório, se definido) para ir direto a esta tela.

:::info
No iPad, a primeira busca pede permissão para encontrar dispositivos na **rede local**. Toque em **Permitir**; sem isso, a busca não consegue ver nenhuma impressora.
:::

## Buscando Impressoras {#scanning-for-printers}

Quando a tela de configurações da impressora abrir, o aplicativo buscará automaticamente impressoras compatíveis na sua rede local. Você verá um indicador de carregamento com a mensagem **Buscando impressoras...** enquanto a busca estiver em andamento.

Quando a busca terminar, você verá uma lista de impressoras encontradas. Cada linha mostra:

- O **nome do modelo** da impressora, por exemplo *Brother QL-820NWB*
- O **endereço IP** da impressora na sua rede

Uma opção **Nenhuma impressora** sempre está incluída na parte inferior da lista. Toque em **Buscar novamente**, no canto superior direito, para pesquisar de novo, por exemplo depois de ligar uma impressora.

Se nada for encontrado, um aviso **Nenhuma impressora encontrada nesta rede** aparece acima da lista, e a linha **Informar endereço IP** explica que você pode digitar o endereço da impressora.

:::warning
O tablet e a impressora devem estar conectados à mesma rede local para que a busca encontre a impressora. Se sua impressora não aparecer, verifique se os dois dispositivos estão na mesma rede Wi-Fi e se a impressora está ligada, ou [informe-a pelo endereço IP](#entering-a-printer-by-ip-address).
:::

## Informando uma Impressora pelo Endereço IP {#entering-a-printer-by-ip-address}

Se a busca não encontrar a sua impressora (algumas redes bloqueiam a descoberta de impressoras, e a busca só procura modelos Brother QL e Zebra), você pode adicioná-la pelo endereço IP. O endereço está na página de configurações de rede impressa pela impressora ou no visor dela.

1. Abaixo da lista de impressoras, toque em **Informar endereço IP**.
2. Digite o **endereço IP** da impressora, por exemplo `192.168.1.50`.
3. Em **Modelo da impressora**, toque no seu modelo:
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W ou QL-580N
   - **Impressora Zebra**
   - Para outra impressora de etiquetas, sua linguagem e resolução: **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi** ou **TSPL 300 dpi**
   - Para uma impressora de recibo, **ESC/POS 80 mm**
4. Toque em **Usar esta impressora**. O botão fica desativado até que o endereço seja um endereço IP válido.

A impressora é adicionada à lista e selecionada. Execute uma [impressão de teste](#test-printing) e depois toque em **Salvar e Reiniciar**. Uma impressora informada dessa forma continua na lista na próxima vez que você abrir as configurações da impressora, mesmo que a busca não a encontre.

Impressoras adicionadas com a escolha ZPL, TSPL ou ESC/POS precisam aceitar impressão de rede bruta na porta 9100, que é o padrão usual. Se a etiqueta de teste sair com o tamanho errado, tente a outra resolução. Se ela imprimir linhas de código ou nada, tente a outra linguagem.

:::info
As opções ZPL, TSPL e ESC/POS precisam de uma instalação recente do B1 Church Checkin. Uma instalação antiga pode não listá-las, ou pode listá-las mas falhar na impressão. Em qualquer dos casos, atualize o aplicativo na loja de aplicativos.
:::

:::tip
Dê à impressora um endereço IP reservado (estático) no seu roteador, para que o endereço não mude e o quiosque continue imprimindo.
:::

## Selecionando uma Impressora {#selecting-a-printer}

1. Toque na impressora que deseja usar. A linha selecionada fica destacada com uma marca de seleção.
2. Para imprimir sem uma impressora física (para testes ou no modo somente presença), selecione **Nenhuma impressora**.

## Impressão de Teste {#test-printing}

Antes de salvar sua seleção, verifique se a conexão funciona:

1. Selecione uma impressora da lista.
2. Toque em **Imprimir teste** na parte inferior da tela.
3. O aplicativo salva a seleção e envia uma etiqueta de teste com o texto **B1 Check-in · Etiqueta de teste**. Se a impressora estiver conectada corretamente, ela imprime em alguns segundos. Confira se o texto está alinhado e legível na etiqueta.

Se a etiqueta não puder ser enviada, uma janela **Etiquetas precisam de atenção** aparece. Verifique a impressora e toque em **Tentar imprimir novamente**, ou toque em **Continuar sem imprimir** para fechá-la.

**Imprimir teste** fica indisponível enquanto **Nenhuma impressora** estiver selecionada.

:::tip
Sempre execute uma impressão de teste após selecionar uma impressora para confirmar a conexão antes do seu próximo culto.
:::

## Lendo o Registro de Diagnóstico {#reading-the-diagnostics-log}

Abaixo da lista de impressoras, toque em **Diagnóstico** para expandir o registro da impressora. Ele lista, do mais recente para o mais antigo, cada trabalho de impressão que este tablet tentou -- impressões de teste, check-ins de famílias, impressões a partir de leitura de QR code e reimpressões de check-out -- com a quantidade de etiquetas produzidas e qualquer status ou erro informado pelo driver da impressora. Toque em **Compartilhar** para enviar o registro por e-mail ou mensagem ao trabalhar com o suporte, ou em **Limpar** para esvaziá-lo.

## Salvando Sua Seleção {#saving-your-selection}

Quando estiver satisfeito com a escolha da impressora:

1. Toque em **Salvar e Reiniciar** na parte inferior da tela.
2. O aplicativo salva sua seleção de impressora e reinicia para aplicar as configurações. Ele entra novamente automaticamente e volta para a tela de cultos.

Sua seleção de impressora é lembrada entre reinicializações do aplicativo e permanece mesmo ao sair da conta. Você não precisa configurá-la novamente, a menos que queira trocar de impressora.

## Status da impressora no cabeçalho {#the-printer-status-dot}

Depois que um serviço é selecionado, um pequeno indicador com um breve status fica à direita do cabeçalho nas telas do quiosque:

| Status | Indicador | Significado |
|---|---|---|
| **Último envio OK** | Verde | O último trabalho de etiquetas foi impresso com sucesso. |
| **Detectada** | Verde | O quiosque encontrou a impressora selecionada na rede. Enquanto a tela de busca (ou o teclado de check-out em uma estação de Check-out) está aberta, o quiosque procura a impressora cerca de uma vez por minuto. Impressoras adicionadas pelo endereço IP não são verificadas dessa forma. |
| **Não detectada** | Âmbar | A última verificação de rede não encontrou a impressora no endereço IP dela. |
| **Erro de impressão** / **Falha na busca** | Vermelho | A impressora informou um erro, ou a verificação de rede falhou. |
| **Configurada** | Âmbar | Uma impressora está selecionada, mas ainda não foi verificada nem usada. Uma impressora adicionada pelo endereço IP exibe isso até que a primeira etiqueta seja impressa. |
| **Sem impressora** | Âmbar | **Nenhuma impressora** está selecionada neste tablet. |
| **Web · sem impressão** | Âmbar | O quiosque está rodando em um navegador web, que não pode imprimir etiquetas. |

Toque no indicador para abrir as configurações da impressora. Você também pode testar a impressora pelo [Diagnóstico da estação](./admin-settings.md#station-diagnostics). Se as etiquetas pararem de sair, comece por aí; veja [As etiquetas não estão sendo impressas](./troubleshooting.md#labels-are-not-printing).

:::info
Se você mover o quiosque para outro local ou alterar sua configuração de rede, volte às configurações da impressora para buscar impressoras novamente e atualizar sua seleção.
:::

## Próximos Passos {#next-steps}

Com sua impressora configurada, você está pronto para começar o check-in. Veja o [fluxo de check-in](../check-in/index.md) para entender como todo o processo funciona, começando por [selecionar um culto](../check-in/selecting-service.md). Para criar seus próprios crachás e comprovantes de retirada, veja o [Editor de Etiquetas](../../b1-admin/attendance/labels.md).

## Artigos Relacionados {#related-articles}

- [Concluindo o check-in](../check-in/completing-checkin.md#label-printing) -- quais etiquetas são impressas e o que contêm
- [Solução de problemas e comportamento offline](./troubleshooting.md)
- [Configurações de administrador e PIN do quiosque](./admin-settings.md)
