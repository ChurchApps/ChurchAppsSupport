---
title: "Lendo um código de check-in pelo celular"
sidebar_label: "Lendo códigos"
description: "Imprima as etiquetas de nome em um quiosco do B1 Checkin para uma família que já fez check-in pelo celular, lendo o QR code do aplicativo B1 Church."
---

# Lendo um código de check-in pelo celular

<div class="article-intro">

Famílias que fazem check-in pelo celular através do [autoatendimento do B1 Church](../../b1-church/checkin/self-checkin.md) ainda precisam de etiquetas de nome e de um comprovante de retirada. Em vez de procurarem o próprio cadastro novamente no quiosco, elas apresentam o QR code do celular à câmera do tablet, e o quiosco imprime as etiquetas desse check-in.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- A família concluiu o [autoatendimento de check-in](../../b1-church/checkin/self-checkin.md) no aplicativo B1 Church para o culto de hoje e está com a tela **Você fez check-in!** e o seu QR code aberta
- O quiosco tem uma [impressora selecionada](../getting-started/printer-setup.md) -- a leitura só imprime etiquetas
- O tablet concedeu ao aplicativo acesso à câmera (ele pede na primeira vez)

</div>

## O que o quiosco lê

O QR code da tela de confirmação do celular contém o **código de segurança de 4 caracteres** da família -- o mesmo código impresso nas etiquetas de nome e no comprovante de retirada. O quiosco procura esse código entre os check-ins ativos de hoje e imprime as etiquetas de todos os que ele abrange, exatamente como faria depois de um check-in no quiosco: uma etiqueta de nome para cada pessoa em um grupo com **Imprimir crachá** e um comprovante de retirada quando alguém está em um grupo com **Retirada pelos pais**. O código impresso nas etiquetas é o mesmo do celular, então a retirada funciona da mesma forma.

Somente QR codes são lidos no leitor de busca. O código de barras da etiqueta impressa pode ser lido no [check-out](./checking-out.md).

## Lendo um código

1. Na [tela de busca](./looking-up-members.md), toque em **Ler código** (o ícone de QR abaixo do teclado numérico).
2. A tela **Ler código** abre com a visão da câmera e a dica **Segure o QR code do seu celular em direção à câmera**. A câmera **frontal** é usada por padrão, para que um tablet fixado na parede fique virado para a pessoa (altere o padrão em **Câmera do escâner** nas [Configurações de administrador](../getting-started/admin-settings.md#the-admin-settings-options)); toque no botão **inverter câmera** no canto da visão da câmera para alternar para a câmera traseira.
3. Segure o celular firme, a alguns centímetros da câmera. O tablet vibra quando lê o código.
4. O quiosco mostra **Imprimindo suas etiquetas...** com as fotos e os primeiros nomes das pessoas encontradas, e depois envia as etiquetas para a impressora.
5. Quando a impressão termina, aparece a mensagem **Etiquetas enviadas para a impressora** e o quiosco volta à tela de busca, pronto para a próxima família.

Toque na **seta para trás** no topo da tela de leitura a qualquer momento para voltar ao teclado numérico sem ler nada.

:::info
A leitura nunca registra presença -- isso aconteceu quando a família fez check-in pelo celular. Ela também não pode alterar os grupos delas. Para mover uma criança para outro grupo, busque a família por [telefone ou nome](./looking-up-members.md) e faça o check-in novamente; o quiosco avisa que elas já estão **Já fez check-in** e permite **Fazer check-in novamente** com os novos grupos.
:::

## Mensagens que você pode ver

| Mensagem | Significado |
|---|---|
| **Nenhum check-in ativo corresponde a esse código. Faça o check-in no seu celular primeiro.** | O código não está entre os check-ins ativos de hoje. A família pode não ter concluído o autoatendimento, pode ter feito check-in em outra igreja ou pode já ter feito o check-out. Leia novamente ou busque a família por telefone ou nome e faça o check-in no quiosco. |
| **Não foi possível consultar esse código. Tente novamente.** | A consulta falhou, geralmente porque o tablet perdeu a conexão. Verifique o Wi-Fi e leia novamente. |
| **Você fez check-in! Nenhuma impressora está configurada nesta estação.** | O código foi encontrado, mas este tablet está com **Sem impressora** selecionada. Nada é impresso. Selecione uma impressora nas [configurações de impressora](../getting-started/printer-setup.md) ou encaminhe a família para um quiosco com impressora. |
| **Você fez check-in! Nenhuma etiqueta é necessária.** | O código foi encontrado, mas nenhum dos grupos da família tem **Imprimir crachá** ou **Retirada pelos pais** ativado, então não há nada para imprimir. |
| **É necessário acesso à câmera para ler códigos de check-in.** | O aplicativo não tem permissão de câmera. Toque em **Permitir câmera** ou conceda a permissão nas configurações do sistema do tablet. |

Depois de uma mensagem de erro, a câmera continua ligada para que a família simplesmente tente de novo. O mesmo código é ignorado por alguns segundos depois de lido, então manter o celular diante da câmera não imprime as etiquetas duas vezes.

## Começando pelo leitor {#starting-on-the-scanner}

Se a maioria das famílias de uma estação faz check-in pelo celular, abra as [Configurações de administrador](../getting-started/admin-settings.md) e ative **Começar pelo leitor**. A tela de busca então abre direto na câmera e, depois que as etiquetas de cada família são impressas, o quiosco permanece no leitor em vez de voltar ao teclado numérico.

Uma família sem check-in pelo celular ainda pode usar o teclado numérico: toque na **seta para trás** na tela de leitura para chegar à busca por telefone e nome. Na próxima vez que a tela de busca carregar (depois que o check-in dessa família terminar), o leitor abrirá novamente.

A configuração é guardada somente naquele tablet, então você pode ter uma estação com leitor em primeiro lugar ao lado de um quiosco de autoatendimento comum.

## Artigos Relacionados

- [Autoatendimento de check-in](../../b1-church/checkin/self-checkin.md) -- como as famílias fazem check-in pelo aplicativo B1 Church
- [Buscando membros](./looking-up-members.md) -- o teclado numérico e a busca por nome
- [Concluindo o check-in](./completing-checkin.md#label-printing) -- quais etiquetas são impressas e por quê
- [Check-out e segurança infantil](./checking-out.md) -- lendo a etiqueta impressa na retirada
- [Configuração da impressora](../getting-started/printer-setup.md)
