---
title: "Envio de textos pelo WhatsApp"
description: "Envie textos do B1 pelo WhatsApp: conecte o número próprio da sua igreja, obtenha a aprovação dos modelos de mensagem pela Meta e saiba como o envio difere do SMS."
---

# Envio de textos pelo WhatsApp

<div class="article-intro">

Se os seus membros usam o WhatsApp em vez de SMS, você pode escolher o WhatsApp como o provedor de mensagens de texto da sua igreja. Textos para grupos e pessoas, lembretes, solicitações de serviço, textos de fluxos de trabalho e mensagens de check-in são então enviados pelo número de WhatsApp da própria igreja. A configuração acontece em parte no B1 Admin e em parte no site da Meta, a empresa que é dona do WhatsApp.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Um número de telefone da igreja que possa receber um SMS ou uma chamada de voz e que **não esteja em uso no WhatsApp**. Um número que já esteja no WhatsApp precisa ser excluído lá primeiro, e ele não pode ser usado no aplicativo WhatsApp ou WhatsApp Business enquanto estiver conectado ao B1.
- Uma conta do Facebook para a pessoa que fará a configuração
- Um cartão de pagamento para as cobranças de mensagens da Meta
- O endereço web da política de privacidade da sua igreja, que a Meta pede ao publicar o seu aplicativo
- Um usuário do B1 Admin que possa editar as configurações da igreja e enviar textos
- Permissão das pessoas com quem você vai enviar mensagens (veja [Obter permissão](#getting-permission))

</div>

## Como o WhatsApp difere do SMS {#how-whatsapp-differs-from-sms}

- **A Meta aprova o texto primeiro.** O B1 envia cada mensagem de WhatsApp com um **modelo**, que é um texto revisado pela Meta. Um modelo pode ter espaços em branco que você preenche a cada vez. O B1 oferece dois modelos gerais para enviar, para que você possa começar sem escrever os seus próprios.
- **A Meta cobra a sua igreja diretamente.** O preço depende do tipo de mensagem e do país do destinatário. Mensagens de marketing, que incluem comunicados gerais, costumam custar mais do que mensagens de utilidade, como lembretes. Veja [preços da Meta](https://business.whatsapp.com/products/platform-pricing).
- **Contas novas têm um limite diário.** Você pode iniciar mensagens com até 250 pessoas diferentes em qualquer período de 24 horas. Verificar a sua organização junto à Meta é uma forma de aumentar o limite para 2.000.
- **A entrega não é garantida.** A Meta pode limitar quantas mensagens de marketing uma pessoa recebe, e não as entrega para números dos Estados Unidos.
- **As mensagens são mais curtas.** Uma mensagem que você escreve pode ter até 900 caracteres, e as quebras de linha são removidas.

## Configure a sua conta da Meta {#set-up-your-meta-account}

Mantenha uma nota privada aberta enquanto trabalha. Você vai coletar três valores para o B1: um **Access Token**, um **WhatsApp Business Account ID** e um **Phone Number ID**.

:::info
A Meta muda as suas telas com frequência, então um botão pode ter um nome um pouco diferente do mostrado aqui. O [guia de introdução da própria Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) tem os passos mais recentes.
:::

### 1. Crie um app na Meta {#create-a-meta-app}

1. Acesse o [Meta App Dashboard](https://developers.facebook.com/apps/), entre e clique em **Create App**.
2. Informe um nome, como o nome da sua igreja, e um e-mail de contato.
3. Escolha **Connect with customers through WhatsApp** e clique em **Next**.
4. Escolha o portfólio comercial da sua igreja ou crie um, se ainda não tiver um.
5. Conclua as telas restantes e clique em **Create app**.
6. Clique em **Start using the API**. Em **API Setup**, selecione a sua conta ou clique em **Create a WhatsApp Business account**.
7. Copie o ID da conta. Este é o seu **WhatsApp Business Account ID**. A Meta agora o chama de **Messaging account ID** em algumas telas.

### 2. Adicione o seu número de telefone {#add-your-phone-number}

1. Em **API Setup**, adicione o número de telefone da sua igreja. A Meta também fornece um número de teste, mas não use esse no B1.
2. Informe o nome da igreja como nome de exibição. Este é o nome que as pessoas veem no WhatsApp.
3. Informe o código que a Meta envia para o número por SMS ou chamada de voz.
4. Selecione o seu número na lista **From** e copie o seu **Phone number ID**. É um ID longo, não o próprio número de telefone.
5. No [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), adicione um método de pagamento à conta.

### 3. Crie um token de acesso permanente {#create-a-permanent-access-token}

O token que **API Setup** oferece é para testes e logo deixa de funcionar. Crie um permanente:

1. Abra as [Meta Business Settings](https://business.facebook.com/settings/) e clique em **System users**.
2. Clique em **Add**, informe um nome como *B1* e escolha a função **Admin**.
3. Selecione o novo usuário do sistema e clique em **Assign assets**.
4. Selecione o seu app e ative **Manage app**. Depois selecione a sua conta do WhatsApp e ative o controle total. Se a Meta listar uma conta do WhatsApp e uma conta de Messaging separadamente, faça isso para as duas.
5. Clique em **Assign assets**. Pode levar alguns minutos para a mudança aparecer.
6. Clique em **Generate token**, selecione o seu app e escolha a opção de token que nunca expira.
7. Selecione as permissões **whatsapp_business_messaging** e **whatsapp_business_management**.
8. Clique em **Generate token** e copie o token.

:::warning
Qualquer pessoa com este token pode enviar mensagens que a sua igreja paga. Não o envie por e-mail nem o compartilhe em um chat.
:::

## Conecte o WhatsApp no B1 Admin {#connect-whatsapp-in-b1-admin}

1. Na página **Settings**, clique em **Texting** na lista à esquerda e depois em **Edit** na seção **Texting**.
2. Defina o **Provedor** como **WhatsApp**.
3. Informe o seu **Access Token**, o **WhatsApp Business Account ID** e o **Phone Number ID**.
4. Clique em **Salvar**.

Salvar substitui o seu provedor de mensagens de texto anterior. Se você voltar a esse provedor depois, precisará informar as chaves dele novamente.

### Registre o seu número {#register-the-number}

A Meta não envia mensagens pelo seu número até que ele esteja registrado. Adicione e verifique o número na Meta primeiro, como descrito em [Adicione o seu número de telefone](#add-your-phone-number).

1. Depois de salvar os dados do WhatsApp, abra a seção **Texting** de novo com **Edit**. Encontre **Número do WhatsApp**, que mostra o seu número, o nome de exibição e se ele está **Conectado** ou **Não conectado**.
2. Se estiver **Não conectado**, informe um **PIN de 6 dígitos**. Se o número já tiver um PIN de verificação em duas etapas, informe esse. Caso contrário, escolha um novo, que passará a ser o PIN do número.
3. Clique em **Register number**. Quando funcionar, você verá *O número está registrado na Meta.*

O B1 não salva o PIN, então guarde-o junto com as outras senhas da sua igreja.

Se a Meta aprovar mais tarde um novo nome de exibição para o número, clique em **Register again** para que o novo nome tenha efeito. Você não precisa disso em nenhum outro momento.

:::warning
A Meta bloqueia um número por 72 horas após 10 tentativas de registro. Se aparecer um erro, leia-o antes de tentar de novo.
:::

### Conecte respostas e resultados de entrega {#connect-replies}

Isso permite que o B1 registre respostas STOP e marque mensagens que não puderam ser entregues. A sua igreja precisa disso antes de enviar mensagens aos membros.

1. No B1 Admin, volte à seção **Texting**. Se ela estiver fechada, clique em **Edit**. Copie os dois campos somente leitura: **Inbound (STOP) webhook URL** e **Webhook verify token**.
2. No [Meta App Dashboard](https://developers.facebook.com/apps/), abra o seu app. Vá em **Use cases**, clique em **Customize** ao lado do caso de uso do WhatsApp e abra **Configuration**.
3. Cole a URL de entrada em **Callback URL** e o token de verificação em **Verify token**, depois clique em **Verify and save**.
4. Na lista de campos de webhook, assine **messages**.
5. Clique em **Publish** no menu do app e conclua o que a Meta pedir, como um ícone do app e o endereço da sua política de privacidade. Até que o app seja publicado, a Meta pode enviar ao B1 apenas eventos de teste, e respostas STOP reais seriam perdidas.

Você também precisa enviar pelo menos um modelo geral pelo B1 Admin, como descrito a seguir. Essa etapa diz à Meta para enviar as respostas da conta da sua igreja ao seu app.

## Obtenha a aprovação dos seus modelos {#get-your-templates-approved}

Depois que o WhatsApp é salvo, uma área **Message templates** aparece na seção **Texting**. Ela tem dois modelos gerais:

| Modelo | Usado para | Categoria na Meta |
|---|---|---|
| **Reminder** | Lembretes de eventos, serviço e tarefas, pedidos de voluntários e mensagens de check-in | Utility |
| **General announcement** | Qualquer texto que a sua equipe escreva, incluindo textos para grupos e textos de fluxos de trabalho | Marketing |

1. Escolha um **Idioma**: English, Français, Português ou Kiswahili.
2. Em cada modelo, clique em **Submit to Meta**. O nome da sua igreja é adicionado ao texto automaticamente.
3. Reabra a seção depois para verificar o status: **Em análise**, **Aprovado** ou **Rejeitado**. A análise pode levar até 24 horas.

Por exemplo, o lembrete em inglês diz:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Envie cada modelo geral em um idioma, o que a maioria dos seus membros lê. O B1 não escolhe um idioma para cada pessoa. A palavra para responder é STOP em todos os idiomas.

Se apenas **General announcement** for aprovado, os lembretes são enviados com ele. O inverso não é verdade: até que **General announcement** seja aprovado, a equipe só pode enviar os modelos que a sua igreja tiver escrito.

:::info
A Meta decide a categoria final e pode rejeitar um modelo ou mudar a sua categoria depois. Se ele for rejeitado, o motivo aparece abaixo do modelo.
:::

### Escreva os seus próprios modelos {#writing-your-own-templates}

Para mensagens que você envia com frequência, como uma boas-vindas a visitantes, escreva um modelo em [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Um texto específico é mais claro para a Meta do que um comunicado geral, e mantém as suas quebras de linha.

- Marque cada espaço em branco com chaves duplas, como `{{first_name}}` ou `{{1}}`, e use cada espaço em branco apenas uma vez.
- Coloque texto antes do primeiro espaço em branco e depois do último. A Meta não aceita um modelo que comece ou termine com um espaço em branco.
- Mantenha os espaços em branco no corpo da mensagem. O B1 não consegue usar modelos com imagem, vídeo ou documento no topo, nem com espaços em branco no cabeçalho ou nos botões.

Modelos aprovados aparecem em **Seus próprios modelos** na seção **Texting** e na janela de texto.

## Envie uma mensagem de teste {#send-a-test-message}

Experimente com o seu próprio número antes de enviar mensagens aos membros:

1. Abra o seu próprio registro no B1 Admin e confira se o seu número de celular está correto.
2. Clique em **Enviar mensagem de texto**, escreva uma mensagem curta e clique em **Enviar**.
3. Quando a mensagem chegar no WhatsApp, responda **STOP**. Depois de um momento, o B1 deve mostrar que você saiu das mensagens de texto.
4. Responda **START** para voltar a receber mensagens.

Se a mensagem chegar mas o STOP não tiver efeito, revise [Conecte respostas e resultados de entrega](#connect-replies).

## Envio de mensagens {#sending-messages}

O botão **SMS** funciona nos mesmos lugares que funciona com [outros provedores de mensagens de texto](./church-settings.md#texting). Na janela de texto:

- **Para usar um dos seus próprios modelos**, escolha-o em **Modelo do WhatsApp** e preencha cada **Espaço em branco**. A mensagem final aparece abaixo dos espaços em branco. Clique em um chip, como **Nome**, para colocar um campo de mesclagem em um espaço em branco.
- **Para escrever a sua própria mensagem**, deixe **Escrever sua própria mensagem** selecionado. Ela é enviada dentro do modelo **General announcement**, em uma linha, com até 900 caracteres.

[Textos de fluxos de trabalho](../serving/workflows.md#sending-a-text) não têm lista de modelos. Se o texto final corresponder palavra por palavra a um dos seus modelos aprovados, exceto pelos espaços em branco, o B1 usa esse modelo. Caso contrário, usa **General announcement**. Lembretes e mensagens de check-in funcionam da mesma forma, mas usam **Reminder**.

Respostas diferentes de STOP e START não aparecem no B1.

:::warning
Não dependa apenas do WhatsApp para alcançar os pais em uma emergência. Uma mensagem pode atrasar ou não ser entregue, então tenha sempre uma segunda forma de contato.
:::

### Números de telefone {#phone-numbers}

O melhor é salvar os números com o código do país, como +234 803 123 4567. Se um número não tiver código de país, o B1 usa o país do número de WhatsApp da sua igreja. Para uma igreja com um número nigeriano, 0803 123 4567 vira +234 803 123 4567.

## Obter permissão {#getting-permission}

A Meta exige que as pessoas concordem antes que você lhes envie mensagens. A pessoa precisa informar o celular e confirmar que quer receber mensagens da sua igreja, e o nome da sua igreja precisa estar claro quando ela concorda. Um formulário em papel ou um formulário no seu site serve. Guarde um registro de quem concordou e siga as leis de privacidade do seu país.

Os membros ativam os lembretes por conta própria com **Mensagens do WhatsApp** em suas [Preferências de notificação](../../b1-church/getting-started/notification-preferences.md).

Qualquer pessoa pode responder **STOP** para sair. A exceção é quem oculta o número de telefone atrás de um nome de usuário do WhatsApp. O B1 não consegue saber quem enviou esse STOP; então, se alguém disser que ainda recebe mensagens, remova o número de celular do registro dessa pessoa no B1 Admin.

## Solução de problemas {#troubleshooting}

- **"Não foi possível carregar os seus modelos"** -- O **Access Token** ou o WhatsApp Business Account ID está errado, ou o token não tem a permissão **whatsapp_business_management**. Confira se você não informou o Phone Number ID na caixa errada.
- **A Meta não consegue verificar a URL de callback** -- Copie novamente a **Inbound (STOP) webhook URL** e o **Webhook verify token** do B1 Admin. Os dois precisam corresponder exatamente.
- **"O modelo foi enviado, mas a Meta não conectou as respostas"** -- O seu modelo está bem, mas as respostas STOP não chegarão ao B1. Confira se o usuário do sistema tem controle total tanto do app quanto da conta do WhatsApp. Depois envie um modelo geral novamente, em outro idioma se necessário.
- **"A Meta ainda não aprovou nenhum dos seus modelos de WhatsApp"** -- Envie os modelos gerais ou aguarde a Meta concluir a análise.
- **"Nenhum modelo aprovado do WhatsApp se encaixa nesta mensagem"** -- **General announcement** ainda não foi aprovado, e a mensagem não corresponde a nenhum dos seus próprios modelos.
- **"Não foi possível carregar o seu número"** -- Confira o Access Token e o **Phone Number ID**.
- **O registro falha com o erro 133005** -- O PIN está errado. Se você o esqueceu, abra as configurações do número no WhatsApp Manager e altere-o em **Two-step verification**.
- **O registro falha com o erro 133016** -- Houve tentativas demais. Aguarde 72 horas e tente novamente.
- **Todas as mensagens falham** -- Confira se o número aparece como [**Conectado**](#register-the-number), se a conta tem um método de pagamento e se o **Phone Number ID** no B1 é do seu próprio número, e não do número de teste da Meta.
- **Algumas mensagens falham** -- A pessoa pode não usar o WhatsApp nesse número, você pode ter atingido o seu limite diário, ou a Meta pode ter retido uma mensagem de marketing.

## Artigos relacionados {#related-articles}

- [Configurações da igreja: Mensagens de texto](./church-settings.md#texting) -- Outros provedores de mensagens de texto
- [Envio de textos aos membros do grupo](../groups/group-members.md#texting-group-members) -- Envie uma mensagem a um grupo inteiro
- [Lembretes de eventos](../calendars/event-reminders.md) -- Lembre as pessoas de eventos próximos
- [Preferências de notificação](../../b1-church/getting-started/notification-preferences.md) -- O que os membros podem controlar
