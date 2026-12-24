---
title: "Tela do quiosque, tela de espera e idioma"
sidebar_label: "Tela e idioma"
description: "Como o B1 Checkin mostra o logotipo, as cores, a imagem de fundo e o protetor de tela da sua igreja, e em quais idiomas o quiosque é exibido."
---

# Tela do quiosque, tela de espera e idioma

<div class="article-intro">

O B1 Church Checkin usa automaticamente a identidade da sua igreja: o logotipo no cabeçalho, as cores do app, uma imagem de fundo opcional e um protetor de tela que roda enquanto ninguém usa o tablet. Isso é configurado uma vez no B1 Admin e vale para todos os quiosques. O idioma do quiosque segue a configuração de idioma do tablet.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- [Entre](./logging-in.md) no quiosque e selecione a sua igreja
- A identidade visual é definida por um administrador da igreja no B1 Admin -- veja [Personalizando a aparência do quiosque](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logotipo da igreja

Depois que uma igreja é selecionada, o cabeçalho de cada tela mostra o **logotipo claro** da igreja, das configurações da igreja no B1 Admin. Se nenhum logotipo tiver sido enviado, o logotipo do B1 Church Checkin é exibido. O mesmo logotipo aparece na [tela de espera](#idle-screen) e na lista de igrejas quando você [seleciona uma igreja](./logging-in.md#selecting-your-church).

O logotipo também é a porta oculta para as [Configurações de administrador](./admin-settings.md): toque nele sete vezes rapidamente.

## Cores {#colors}

O quiosque usa as cores do **modo claro** do tema do app da sua igreja, definido no B1 Admin em **Mobile > Tema do aplicativo** (veja [Tema do aplicativo](../../b1-admin/settings/mobile-app.md#app-theme)):

- A cor **primária** preenche o cabeçalho e os botões principais, como **Check In** e **Pesquisar**.
- A cor **secundária** é usada para destaques.
- A cor de **contraste** primária é usada para o texto desses botões.

Se a igreja não tiver definido um tema para o app, o quiosque usa o azul padrão.

## Imagem de fundo

Se um administrador tiver enviado uma **Imagem de fundo** do quiosque, ela aparece atrás de todas as telas do quiosque, suavizada por uma sobreposição clara para que o texto e os botões continuem legíveis. Remova a imagem no B1 Admin para voltar ao fundo liso.

## Tela de espera {#idle-screen}

A tela de espera é um protetor de tela que roda na [tela de pesquisa](../check-in/looking-up-members.md) quando o quiosque fica sem uso.

- Ela só funciona quando um administrador ativou **Ativar tela de espera** e adicionou pelo menos um slide com imagem. Sem slides, nada acontece, não importa por quanto tempo o quiosque fique parado.
- Depois do **Tempo limite (segundos)** configurado sem toque na tela de pesquisa (120 segundos se nenhum for definido), os slides surgem em tela cheia com um leve zoom. Cada slide fica na tela pela sua própria **Duração (s)** (10 segundos se nenhuma for definida), na ordem definida no B1 Admin, e a sequência se repete.
- O logotipo da igreja e uma chamada pulsante **Toque para fazer check-in** aparecem na parte inferior.
- Toque em qualquer lugar para dispensar os slides e voltar à tela de pesquisa.

A tela de espera não aparece nas outras telas. Em vez disso, o quiosque protege uma família que se afasta no meio do check-in com um tempo limite de privacidade. Veja [Limpando um check-in não concluído](#clearing-an-unfinished-check-in) abaixo. O [formulário de cadastro de visitante](../check-in/looking-up-members.md#registering-as-a-guest) é a exceção: ele se fecha sozinho depois de 2 minutos sem digitação ou toque.

:::tip
Use a tela de espera para a arte da série de sermões, os próximos eventos ou um slide de "Bem-vindo -- toque para fazer check-in". As imagens são mostradas em tela cheia, então imagens na horizontal, na proporção do tablet, ficam melhores.
:::

## Limpando um check-in não concluído {#clearing-an-unfinished-check-in}

Nas telas de busca, família, seleção de sala, adicionar visitante, escaneamento, check-in concluído e check-out, o quiosque observa dois minutos sem toque. Nos últimos 15 segundos ele mostra **Ainda está aí?** -- *Limpando os dados da família em 15 segundos.* -- e tocar em qualquer lugar (**Toque para continuar**) mantém a tela como está. Se ninguém tocar, o quiosque limpa os dados da família e volta à tela inicial do seu [modo de estação](./admin-settings.md#self-service-and-manned-stations): a tela de busca, ou o teclado de check-out em uma estação de Check-out. Nada é registrado como check-in ou check-out quando o tempo acaba.

Esse tempo limite é embutido e funciona estando ou não a tela de espera ativada.

## Quando as mudanças de aparência entram em vigor {#when-appearance-changes-take-effect}

O quiosque baixa as configurações de logotipo, cores, fundo e tela de espera quando inicia e de novo cada vez que a [tela de cultos](../check-in/selecting-service.md) é aberta. Depois de alterar as configurações no B1 Admin, abra as [Configurações de administrador](./admin-settings.md) no quiosque e toque em **Alterar culto** (ou reinicie o app) para aplicar a mudança. O último tema baixado fica em cache no tablet, então o quiosque continua com a aparência certa se iniciar sem conexão.

## Idioma

O quiosque exibe as telas no **idioma do tablet**. Não há configuração de idioma dentro do app; altere-o nas configurações do sistema do tablet e reabra o app.

Os idiomas suportados são chinês, tcheco, holandês, inglês, filipino (tagalo), francês, alemão, hindi, italiano, coreano, norueguês, português, russo, espanhol, suázi e sueco. Um tablet configurado em qualquer outro idioma mostra inglês.

Alguns pontos a saber:

- Nomes, nomes de grupos, nomes de cultos e textos de anúncios vêm dos dados do B1 Admin e são mostrados como foram digitados, qualquer que seja o idioma do quiosque.
- Horários como **Fechado · abre dom 9:30 AM** são formatados no idioma do quiosque.
- Nas etiquetas impressas, o texto do **Tipo de check-in** (Membro, Visitante, Voluntário) e as idades abaixo de dois anos (por exemplo "18 m") são impressos no idioma do quiosque. As condições no [Editor de etiquetas](../../b1-admin/attendance/labels.md), como "Tipo de check-in é Visitante", continuam correspondendo em qualquer idioma do quiosque.

## Orientação

O app roda na orientação **retrato** tanto em tablets iPad quanto Android. Fixe ou apoie o tablet na vertical.

## Artigos relacionados

- [Personalizando a aparência do quiosque](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- o lado do B1 Admin dessas configurações
- [Configurações de administrador e PIN do quiosque](./admin-settings.md) -- configurações por tablet
- [Buscando membros](../check-in/looking-up-members.md) -- a tela em que a tela de espera roda
