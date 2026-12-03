---
title: "Incorporando o B1 no seu próprio site"
description: "Mostre o formulário de ofertas do B1, um formulário Independente ou um calendário dentro de um site hospedado em outro lugar, listando esse site e colando um código de incorporação."
---

# Incorporando o B1 no seu próprio site

<div class="article-intro">

Se a sua igreja mantém o site principal em um lugar diferente do B1, você ainda pode colocar três páginas do B1 dentro dele: o formulário de ofertas, qualquer formulário Independente e qualquer calendário. Os visitantes dão, preenchem o formulário ou veem seus eventos sem sair do seu site. Você informa ao B1 qual site é o seu, copia um pequeno trecho de código e o cola em uma página.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Seu site precisa carregar por `https`, e você precisa de uma forma de colar HTML nele. A maioria dos construtores de sites tem um bloco de HTML, código ou incorporação para isso.
- Você precisa da permissão **Editar conteúdo** para abrir a tela de Páginas do site e as páginas de calendário, e da permissão **Editar configurações da igreja** para salvar a lista de sites. Veja [Funções e permissões](../settings/roles-permissions.md).
- Configure as [ofertas online](../donations/online-giving-setup.md) antes de incorporar o formulário de ofertas.

</div>

## Quando usar

Use uma incorporação quando o site da sua igreja for feito com outra ferramenta e você quiser que ofertas, um formulário de inscrição ou o calendário de eventos apareçam nele como parte da página.

- Se o seu site for um site do B1, você não precisa desta página. Adicione o elemento **Doação**, **Formulário** ou **Calendário** no [editor de páginas](./page-editor.md).
- Um link simples ou um QR code continuam funcionando em qualquer site. Veja [Compartilhando seu link de ofertas](../donations/online-giving-setup.md#sharing-your-giving-link) e [Compartilhando um formulário com QR Code](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Passo 1: liste o seu site

O B1 só permite que os sites listados por você mostrem as suas páginas em um quadro. Até que o seu site esteja na lista, uma incorporação fica em branco ali. Isso impede que outros sites coloquem o seu formulário de ofertas dentro das páginas deles.

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Site** e clique em **Páginas**.
2. No painel à direita, abaixo das chaves **Mostrar login** e **Desativar site público**, encontre **Incorporar no seu site**.
3. Em **Sites autorizados a incorporar suas páginas**, digite o endereço do seu site, por exemplo `suaigreja.org`. Coloque cada site em sua própria linha.
4. Clique em **Salvar**. A nota *Salvo. As incorporações podem levar um minuto para refletir a mudança.* confirma.

O que você pode informar:

- **Somente o domínio.** Se você colar um endereço completo, como `https://www.suaigreja.org/ofertas`, o B1 mantém apenas `suaigreja.org`.
- **Subdomínios estão incluídos.** Listar `suaigreja.org` também cobre `www.suaigreja.org` e qualquer outro endereço que termine em `.suaigreja.org`.
- **Até 10 sites.** Entradas extras aparecem listadas em *Somente 10 sites podem ser listados. Não salvo:*.
- **Somente endereços de site.** Qualquer outra coisa, como um endereço IP ou um nome sem ponto, aparece listada em *Não é um endereço de site, então não foi salvo:*.

Para desligar a incorporação, esvazie a caixa e clique em **Salvar**.

:::info
A lista pertence a toda a sua igreja, não a um único site. Se você tiver [mais de um site do B1](./managing-pages.md#multiple-websites), continua tendo uma única lista, e o código de incorporação sempre aponta para o endereço principal do B1 da sua igreja.
:::

## Passo 2: copie o código de incorporação

Cada incorporação tem o seu próprio código. Abra-o a partir do lugar que corresponde ao que você quer mostrar:

| Para incorporar | Onde encontrar o código |
|---|---|
| Seu formulário de ofertas | Na tela **Site > Páginas**, clique em **Código de incorporação do formulário de ofertas** ao lado do título **Incorporar no seu site** |
| Um formulário | Abra o formulário em **Formulários** e clique em **Código de incorporação** do lado esquerdo da página. Somente formulários Independentes que não estejam arquivados têm esse botão |
| Um calendário | Abra o calendário em **Calendários** e clique em **Código de incorporação**, ao lado de **Importar .ics** e **Imprimir** |

A caixa **Código de incorporação** mostra o código daquele item. Clique em **Copiar** (o botão muda para **Copiado**) e depois em **Fechar**.

Se você ainda não listou um site, a caixa avisa *O seu site ainda não está na lista de permitidos, então esta incorporação ficará em branco ali.* Clique em **Adicionar seu site** para ir até a caixa do Passo 1.

## Passo 3: cole no seu site

No editor do seu site, adicione um bloco de HTML ou de incorporação onde o formulário de ofertas, o formulário ou o calendário deve aparecer, cole o código e publique a página.

O código tem duas partes: um `<iframe>`, que mostra a página do B1, e um pequeno `<script>`, que redimensiona o quadro para caber no conteúdo. Cole as duas sem alterações.

- Se o construtor do seu site remover scripts, a incorporação ainda funciona. O quadro mantém a altura inicial (900 pixels para ofertas, 800 para um formulário e 720 para um calendário) e ganha rolagem quando o conteúdo é maior.
- Você pode colocar mais de uma incorporação na mesma página.

### Predefinindo o formulário de ofertas

O formulário de ofertas aceita as mesmas opções de um [link de ofertas](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Acrescente-as ao fim do endereço no `src` do código:

`https://seusubdominio.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` escolhe o fundo, `amount` preenche o valor, e `recurring=1` abre o formulário em uma doação recorrente. Use qualquer uma delas ou as três.

## O que cada incorporação mostra

Cada incorporação usa as cores e as fontes da sua igreja sobre um fundo branco, sem o restante do seu site B1 em volta: sem cabeçalho, rodapé, banner ou analytics. As páginas incorporadas não são indexadas por mecanismos de busca.

Os visitantes são sempre tratados como convidados. Uma incorporação nunca conecta ninguém e nunca mostra as informações de um membro, mesmo para quem está conectado ao seu site B1 no mesmo navegador. Um link que leva para fora da incorporação abre em uma nova aba, para que o seu site continue na tela.

- **Formulário de ofertas** -- O formulário de ofertas para convidados, o mesmo que um visitante não conectado vê em `/donate`. Formas de pagamento salvas e o histórico de ofertas continuam no seu site B1.
- **Formulário** -- O nome do formulário, a foto de cabeçalho, a descrição e as perguntas, seguidos da mensagem de agradecimento depois do envio. As [datas de disponibilidade](../forms/form-access.md) continuam valendo. Incorpore formulários **Públicos**: um formulário **Restrito** mostra um link de login no lugar das perguntas, e esse link abre o seu site B1 em uma nova aba.
- **Calendário** -- O calendário e os seus eventos. Clicar em um evento abre os detalhes dele em uma caixa dentro do quadro.

## Se o seu site público estiver desativado {#if-your-public-website-is-disabled}

As igrejas que ativam [Desativar site público](./managing-pages.md#what-disabling-the-public-website-does) ainda podem incorporar. Quando ao menos um site estiver na sua lista, as incorporações de ofertas, formulário e calendário são servidas a visitantes não conectados. Até lá, elas são enviadas à tela de login, como qualquer outra página oculta, e a incorporação fica em branco.

## Solução de problemas

- **O quadro está em branco.** O seu site não está na lista, ou você o adicionou há menos de um minuto. Confira a grafia em **Sites autorizados a incorporar suas páginas** comparando com o endereço na barra de endereços do navegador, aguarde um minuto e recarregue. Confira também se a sua página carrega por `https`.
- **O quadro está em branco só no construtor do seu site.** Alguns construtores mostram o HTML colado dentro de um quadro próprio, servido de um domínio diferente do seu site. Se a incorporação funciona na página publicada, mas não no construtor, ou não funciona de jeito nenhum, tente também adicionar à lista o domínio de onde o construtor serve esse quadro.
- **O quadro não se redimensiona ou tem uma barra de rolagem própria.** O construtor do seu site removeu o script, então o quadro permanece na altura inicial. Use um bloco que permita scripts ou altere o número de `height` no código para adequá-lo à sua página.
- **O quadro está em branco e o seu site público está desativado.** Liste ao menos um site. Veja [Se o seu site público estiver desativado](#if-your-public-website-is-disabled).
- **Um formulário mostra um link de login.** O formulário é **Restrito**. Mude **Acesso ao formulário** para **Público** nas configurações do formulário para que os visitantes o preencham pela incorporação.
- **Não há link de Código de incorporação em um formulário.** Somente formulários Independentes têm esse link, e formulários arquivados não o têm.

## Artigos relacionados

- [Gerenciando páginas](./managing-pages.md) -- A tela de Páginas do site, incluindo a chave **Desativar site público**
- [Configuração de ofertas online](../donations/online-giving-setup.md) -- Links de ofertas, fundos predefinidos e doações recorrentes
- [Criando formulários](../forms/creating-forms.md) -- Como criar formulários Independentes e compartilhá-los
- [Calendário curado](../calendars/curated-calendar.md) -- Outras formas de compartilhar um calendário
