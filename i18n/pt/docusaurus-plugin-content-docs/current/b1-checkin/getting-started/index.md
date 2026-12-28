---
title: "Primeiros Passos com o B1 Checkin"
sidebar_label: "Primeiros Passos"
description: "Configure o app de quiosque B1 Checkin em um tablet iPad ou Android: instale, faça login, escolha sua igreja, conecte uma impressora de etiquetas e proteja as configurações de administrador."
---

# Primeiros Passos com o B1 Church Checkin

<div class="article-intro">

Configurar o B1 Church Checkin leva apenas alguns minutos. Esta seção orienta você na instalação do aplicativo em um tablet iPad ou Android, no login com sua conta ChurchApps, na configuração opcional de uma impressora de etiquetas de rede e na proteção das configurações de administrador do quiosque com um PIN.

</div>

## O Que Você Precisa

- **Um tablet iPad ou Android** -- Um tablet de 10 polegadas funciona melhor para a experiência de quiosque. O aplicativo funciona na orientação retrato.
- **Uma conta ChurchApps com acesso ao check-in** -- O e-mail e a senha que você usa no B1 Admin ou em outros produtos ChurchApps, com a permissão **Checkin** na sua igreja (veja [Contas de quiosque de check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)).
- **Wi-Fi** -- O quiosque precisa de conexão com a internet para cada check-in; veja [Solução de problemas e comportamento offline](./troubleshooting.md).
- **Uma impressora de etiquetas de rede** (opcional) -- Uma Brother QL, Zebra ou outra [impressora de etiquetas compatível](./printer-setup.md#supported-printers-and-labels) na mesma rede Wi-Fi, para imprimir etiquetas de nome e comprovantes de retirada para os pais. O aplicativo pode escanear sua rede local para encontrar modelos Brother QL e Zebra.

## Instalação

1. Abra a loja de aplicativos do seu tablet: a [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998) no iPad, a [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) no Android, ou a [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/) em um tablet Fire.
2. Pesquise por **B1 Church Check-In**.
3. Toque em **Instalar** (ou **Obter**) e aguarde o download terminar.
4. Abra o aplicativo. Você verá uma tela de apresentação enquanto ele inicializa e verifica atualizações.

## Configuração Inicial

Ao abrir o aplicativo pela primeira vez, você passará pelas seguintes etapas:

1. **[Fazer login](./logging-in.md)** -- Insira seu e-mail e senha (e um código de dois fatores, se a conta usar).
2. **[Selecionar sua igreja](./logging-in.md#selecting-your-church)** -- Escolha qual igreja este quiosque deve atender.
3. **[Defina um PIN do quiosque](./admin-settings.md#protecting-the-kiosk-with-a-pin)** -- O aplicativo pede um PIN de 4 a 6 dígitos que bloqueia as Configurações de administrador para que as famílias não possam alterar a configuração do quiosque.
4. **[Configurar uma impressora](./printer-setup.md)** -- Abra as Configurações de Administrador ocultas, escolha uma impressora de rede e faça uma impressão de teste. Pule esta etapa se você não precisar de etiquetas.
5. **Escolher o modo da estação** -- Deixe o quiosque em **Autoatendimento**, ou mude para [Check-in assistido ou Check-out](./admin-settings.md#self-service-and-manned-stations) para uma mesa operada por voluntários. Opcionalmente, [registre-o como uma estação gerenciada](./admin-settings.md#registering-a-managed-station) para que ele deixe de usar uma conta da equipe.
6. **[Execute o diagnóstico da estação](./admin-settings.md#station-diagnostics)** -- Verifique a conexão, a câmera e a impressora antes do primeiro culto.

Após o primeiro login, o aplicativo salva seu acesso e a seleção da igreja. Nos próximos acessos, ele irá direto para a tela de cultos automaticamente.

:::info
O aplicativo verifica atualizações over-the-air sempre que é iniciado. Se uma atualização estiver disponível, ela será baixada e aplicada automaticamente antes de você chegar à tela de login ou de cultos.
:::

:::tip
Certifique-se de que o administrador da sua igreja configurou cultos, horários de culto e grupos no B1 Admin antes de configurar o quiosque. Consulte o [guia de configuração de presença](../../b1-admin/attendance/setup.md) para detalhes.
:::

## Nesta Seção

- [Fazer Login](./logging-in.md) -- Login, códigos de dois fatores, seleção de igreja, login automático e a política de privacidade.
- [Configuração da Impressora](./printer-setup.md) -- Como descobrir, selecionar e testar sua impressora de etiquetas, e ler o registro de diagnóstico da impressora.
- [Configurações de Administrador e PIN do Quiosque](./admin-settings.md) -- O menu administrativo oculto, o PIN do quiosque, os modos de estação, estações gerenciadas, diagnósticos e como sair.
- [Tela do Quiosque, Tela de Espera e Idioma](./kiosk-display.md) -- A identidade visual, o protetor de tela e as configurações de idioma que o quiosque respeita.
- [Solução de problemas e comportamento offline](./troubleshooting.md) -- O que cada mensagem significa e o que o quiosque faz sem conexão.

## Próximos Passos

Depois que o quiosque estiver configurado, conheça o fluxo completo em [Fluxo de Check-In](../check-in/index.md).
