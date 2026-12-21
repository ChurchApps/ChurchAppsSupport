---
title: "Buscando membros"
description: "Encontre a sua família no quiosque do B1 Checkin digitando os dígitos do telefone ou o sobrenome, veja os resultados enquanto digita, escaneie um código de check-in pelo celular e cadastre-se como visitante se for a sua primeira vez."
---

# Buscando membros

<div class="article-intro">

Depois de selecionar um culto, você chega à tela de busca de membros -- a tela em que o quiosque fica entre as famílias. Ela cumprimenta você com **Bem-vindo! Vamos fazer o seu check-in.** e um teclado numérico na tela. Pesquise pelo número de telefone ou pelo sobrenome, toque no seu nome, e o quiosque carrega a sua família.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- [Selecione um culto](./selecting-service.md) na tela de cultos
- Certifique-se de que a sua família foi [adicionada ao sistema](../../b1-admin/people/adding-people.md) por um administrador da igreja

</div>

## Pesquisando por número de telefone {#searching-by-phone-number}

A tela de busca abre no modo telefone, com um grande teclado numérico na tela.

1. Digite pelo menos os **últimos 4 dígitos** de um número de telefone cadastrado de qualquer pessoa da sua família. Os dígitos aparecem acima do teclado, formatados como número de telefone conforme você digita; o quiosque aceita até 10 dígitos. A dica **O seu número completo também funciona** lembra que digitar mais é aceitável.
2. Pessoas correspondentes começam a aparecer acima do teclado um instante depois que você para de digitar (veja [Resultados enquanto você digita](#results-as-you-type)). Toque no seu nome para continuar, ou toque em **Pesquisar** para ver a tela completa de resultados.

Se você digitar exatamente 4 dígitos, o quiosque os compara com os **últimos 4 dígitos** dos números de telefone cadastrados. Se digitar mais de 4, ele compara com o número completo que você informou. Use a tecla de apagar para corrigir um dígito, ou a tecla de limpar para recomeçar.

## Pesquisando por nome {#searching-by-name}

1. Toque em **Pesquisar por nome** (a tecla do teclado no canto inferior esquerdo do teclado numérico).
2. Na caixa **Digite o sobrenome**, digite pelo menos **2 letras** do sobrenome. A tela lembra: **Digite pelo menos duas letras do sobrenome.**
3. Pessoas correspondentes aparecem abaixo da caixa enquanto você digita. Toque no seu nome, ou toque em **Pesquisar** (ou na tecla de pesquisa do teclado) para ver a tela completa de resultados.

Para voltar ao teclado numérico, toque em **Usar número de telefone**.

## Resultados enquanto você digita {#results-as-you-type}

Você não precisa tocar em **Pesquisar**. Assim que tiver digitado pelo menos 4 dígitos ou 2 letras, as pessoas correspondentes aparecem sob o teclado ou a caixa de nome um instante depois que você para de digitar, e a lista é atualizada conforme você continua digitando. Toque em uma pessoa da lista para continuar. Se ainda não houver correspondência, a lista diz **Nenhuma correspondência encontrada**; continue digitando ou confira o número.

Tocar em **Pesquisar** mostra, em vez disso, a tela completa de resultados, com o número de resultados (por exemplo, **3 resultados**) e um botão **Voltar ao teclado**. Cada resultado mostra o **nome** da pessoa e a **foto** (se houver uma cadastrada).

## Selecionando uma pessoa {#selecting-a-person}

Toque na linha de uma pessoa. O quiosque carrega todos os membros da família dessa pessoa e abre a [tela de revisão do domicílio](./household-review.md). A linha mostra um indicador de carregamento enquanto isso acontece.

Se nenhum resultado for encontrado, a tela mostra **Nenhuma correspondência encontrada**, com uma dica para tentar outro número de telefone ou sobrenome. Toque em **Tentar novamente** para limpar a busca, ou em **Pesquisar por nome** / **Usar número de telefone** para trocar de modo. Se a busca em si falhar -- geralmente porque o tablet perdeu a conexão --, o quiosque mostra **Não foi possível concluir a busca. Tente novamente.**

:::tip
Pesquisar pelos últimos 4 dígitos do telefone é a forma mais rápida de encontrar a sua família. Incentive os membros a usar esse método para um check-in mais rápido.
:::

:::warning
O celular de cada adulto precisa estar no cadastro da pessoa para que a busca por telefone a encontre. Se uma família não for encontrada pelo telefone, pesquise pelo sobrenome, ou peça ajuda a um voluntário para [cadastrar o número de telefone](../../b1-admin/people/adding-people.md). Visitantes de primeira vez podem usar [Cadastrar-se como visitante](#registering-as-a-guest), quando estiver habilitado.
:::

## Outros botões na tela de busca {#other-buttons-on-the-lookup-screen}

Abaixo do teclado, você pode ver até três outras ações, dependendo de como a igreja e este tablet estão configurados:

- **Escanear código** -- para famílias que já [fizeram check-in pelo celular](./scanning-codes.md) e precisam que as etiquetas sejam impressas.
- **Cadastrar-se como visitante** -- aparece quando a igreja ativou o cadastro de visitantes por QR code (veja abaixo).
- **Fazer check-out** -- aparece somente em [estações de check-in assistido](../getting-started/admin-settings.md#self-service-and-manned-stations); abre o [fluxo de check-out](./checking-out.md). Uma estação de Check-out abre no teclado de check-out em vez desta tela.
- **Lista de chegadas** -- aparece somente em estações de check-in assistido; uma lista de espera com os dígitos do telefone de famílias que chegam enquanto o quiosque está offline. Veja [Manter uma lista de espera durante uma interrupção](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Se o quiosque ficar parado nesta tela por tempo suficiente, a apresentação de [tela de espera](../getting-started/kiosk-display.md#idle-screen) da igreja começa (quando houver uma configurada). Toque em qualquer lugar para voltar ao teclado numérico.

## Cadastrando-se como visitante {#registering-as-a-guest}

Se a sua igreja tiver o cadastro de visitantes por QR code ativado, um link **Cadastrar-se como visitante** aparece abaixo do teclado numérico. Visitantes de primeira vez podem usá-lo para adicionar a sua família ao sistema da igreja antes de fazer o check-in.

1. Toque em **Cadastrar-se como visitante**. Abre-se uma janela com um QR code e a mensagem **Escaneie para se cadastrar como visitante**.
2. Escolha como preencher o [formulário de cadastro de visitantes](../../b1-church/checkin/guest-registration.md):
   - **No seu celular** -- Escaneie o QR code, preencha o formulário no seu celular e toque em **OK** para fechar a janela.
   - **No quiosque** -- Toque em **Cadastrar aqui** para abrir o mesmo formulário diretamente no tablet. Preencha-o e toque em **Cadastrar**, depois toque em **Concluído** (ou na seta de voltar) para retornar à tela de busca. Quando o quiosque roda em um navegador web, este botão aparece como **Mostrar QR code maior** e abre um QR code em tela cheia para escanear, em vez do formulário.
3. Depois de se cadastrar, pesquise a sua família pelo nome ou pelo número de telefone para fazer o check-in.

:::info
O formulário aberto com **Cadastrar aqui** permanece na página de cadastro de visitantes -- os visitantes não conseguem navegar para outras partes do site da igreja a partir do quiosque. Se ninguém tocar ou digitar no formulário por 2 minutos, o quiosque o fecha e retorna à tela de busca. Sempre que o formulário é fechado, tudo o que foi digitado nele é apagado, para que a próxima família comece com um formulário em branco.
:::

A equipe da igreja ativa isso e escolhe os campos do formulário no B1 Admin; veja [Cadastro de visitantes por QR code](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code).

## Imprimindo etiquetas para um check-in pelo celular {#printing-labels-for-a-phone-check-in}

As famílias que já fizeram o check-in pelo celular, por meio do [autoatendimento de check-in do B1 Church](../../b1-church/checkin/self-checkin.md), podem imprimir as suas etiquetas de identificação no quiosque sem precisar se buscar: toque em **Escanear código** e aproxime o QR code do celular da câmera. Uma estação também pode ser configurada para abrir direto no escâner. Os dois casos são tratados em [Escaneando um código de check-in pelo celular](./scanning-codes.md).

## Próximo passo {#next-step}

Depois de selecionar uma pessoa, você vai [revisar a sua família](./household-review.md) e gerenciar as atribuições de grupo.

## Artigos relacionados {#related-articles}

- [Escaneando um código de check-in pelo celular](./scanning-codes.md)
- [Revisando a sua família](./household-review.md)
- [Check-out e segurança das crianças](./checking-out.md)
- [Tela do quiosque, tela de espera e idioma](../getting-started/kiosk-display.md)
