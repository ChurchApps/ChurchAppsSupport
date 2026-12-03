---
title: "Agendando lições do Lessons.church no B1 Admin"
sidebar_label: "Agendando lições"
description: "Conecte o Lessons.church ao B1 Admin e depois agende lições, programe uma série em massa ou aplique um plano anual aos planos de culto de um ministério."
---

# Agendando lições do Lessons.church

<div class="article-intro">

O B1 Admin se integra diretamente ao [Lessons.church](https://lessons.church), para que você possa agendar o material didático das suas salas dentro dos seus planos de culto. Assim, tudo — voluntários, escalas e conteúdo das lições — fica em um só lugar.

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="weuZJQwA6w0" title="Reutilizando um recorte de lição para todas as semanas no B1" next="Modelos de plano, tarefas e fluxos de trabalho no B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Configure seus ministérios na área Servindo
- Tenha uma conta ativa no [Lessons.church](https://lessons.church) — cadastre-se primeiro se a sua igreja ainda não tiver uma

</div>

:::tip Siga um passo a passo guiado
Quer ver a configuração completa do início ao fim? Nosso **<a href="/guides/freeplay-b1admin" target="_blank">guia passo a passo</a>** aborda a vinculação de provedores, o agendamento de uma lição e a conexão do FreePlay à TV da sua sala, com vídeos curtos e etapas escritas que você pode marcar conforme avança.
:::

## Etapa 1 — Vincule sua conta do Lessons.church {#link-your-lessonschurch-account}

Esta é uma configuração única por ministério. Você precisa conectar sua conta do Lessons.church antes de navegar pelo conteúdo e agendá-lo.

1. Faça login no [B1 Admin](https://admin.b1.church/) e acesse **Servindo**
2. Abra o ministério que deseja conectar (por exemplo, Ministério infantil)
3. Role até a seção **Provedores de conteúdo**
4. Clique em **Vincular novo provedor**
5. Selecione **Lessons.church** na lista
6. Uma tela de autorização de dispositivo será exibida com um código
7. Acesse [lessons.church](https://lessons.church), faça login e digite o código para autorizar a conexão
8. Depois de aprovado, você verá **Vinculado** em Lessons.church no B1 Admin

:::info
A seção Provedores de conteúdo é por ministério. Se você administra vários ministérios (por exemplo, Infantil e Juvenil), precisará vincular o Lessons.church separadamente para cada um.
:::

O Lessons.church não é a única opção. A mesma lista **Vincular novo provedor** também oferece outras fontes de material didático e de arquivos, incluindo SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive e OneDrive. Vincule qualquer uma delas da mesma forma, e elas aparecerão como provedores para os quais você pode alternar ao selecionar uma lição. Provedores que precisam de login usam um de dois fluxos: um código de dispositivo que você digita no site do provedor (como o do Lessons.church acima), ou uma janela pop-up de login (permita pop-ups para o B1 Admin se a caixa informar *"Failed to open popup. Please allow popups for this site."*). Um provedor que não precisa de conta é vinculado assim que você o escolhe.

### Gerenciando provedores vinculados {#managing-linked-providers}

Cada provedor vinculado aparece no cartão **Provedores de conteúdo** com o seu logotipo, a palavra **Vinculado** e, para contas que expiram, uma data **Expires:**. Quando um login expirou, a linha mostra **Token expired - please re-link** no lugar, e as lições desse provedor deixam de carregar até você corrigir isso.

- Clique no ícone **Refresh** para entrar no provedor novamente sem desvinculá-lo. Use isso quando vir **Token expired** ou quando o conteúdo do provedor parar de aparecer.
- Clique em **Unlink** para desconectar o provedor deste ministério. Os planos que já contêm as suas lições mantêm a ordem do culto, mas novas lições não podem ser navegadas até que ele seja vinculado de novo.
- **Vincular novo provedor** só oferece provedores que ainda não estão vinculados.

### Adicionando um Provedor Personalizado {#adding-a-custom-provider}

Se a sua igreja publica a própria biblioteca de mídia como um arquivo de configuração de provedor (um arquivo `.json` hospedado em um endereço `https://`), você pode adicioná-la à lista **Vincular novo provedor** de todos os ministérios da sua igreja. Você precisa da permissão **Editar configurações da igreja**.

1. Abra a seção Provedores de conteúdo das Configurações. Clique em **Provedores personalizados** na parte inferior da janela **Vincular novo provedor**, ou escolha **Configurações > Configurações** no [menu Jump](../introduction.md#getting-around-with-the-jump-menu) e clique em **Provedores de conteúdo** na lista à esquerda.
2. Clique em **Adicionar provedor**.
3. Informe o endereço do arquivo em **URL da configuração** e clique em **Adicionar provedor**. O B1 Admin carrega e verifica o arquivo primeiro. Um endereço que não começa com `https://` ou um arquivo que não é uma configuração de provedor válida é recusado, com uma mensagem explicando o motivo.

O provedor passa a aparecer na lista **Vincular novo provedor** de cada ministério e, depois de vinculado, no card **Provedores de conteúdo**, com uma etiqueta **Personalizado**. Vincule-o como qualquer outro provedor.

De volta à seção Provedores de conteúdo das Configurações, cada provedor personalizado aparece com o nome e o endereço. Uma etiqueta **Não foi possível acessar a URL** significa que o B1 Admin não conseguiu carregar o arquivo na última tentativa. Clique em **Atualizar configuração** depois de alterar o arquivo para que o B1 Admin use a nova versão, ou em **Excluir** para remover o provedor da sua igreja.

:::info
O formato do arquivo de provedor é descrito no [guia de provedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (o link **Saiba como criar um** no formulário de adição). O mesmo arquivo também pode ser adicionado a uma TV com FreePlay; veja [Adicionando um Provedor Personalizado](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) na documentação do FreePlay. Os provedores personalizados que você adiciona aqui também aparecem na página **Provedores** do FreePlay Admin, e os adicionados lá aparecem aqui (veja [Provedores personalizados](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Etapa 2 — Agende uma lição {#step-2--schedule-a-lesson}

Depois de vinculado, você pode agendar lições diretamente pelos Planos.

1. No B1 Admin, acesse **Servindo → Planos**
2. Selecione a aba do seu ministério e clique em **Adicionar tipo de plano** (ou **Criar tipo de plano**, se o ministério ainda não tiver nenhum) — dê ao tipo de plano um nome como Culto infantil ou Escola dominical
3. Clique no tipo de plano que você acabou de criar e clique em **Agendar lição**. Nesse menu, você pode agendar uma lição, programar uma série em massa ou **Aplicar plano anual** para inserir uma sequência anual publicada do Lessons.church.
4. Selecione a **Data agendada** da lição (o padrão é o próximo domingo)
5. Clique em **Selecionar lição** — abre-se uma caixa de diálogo de navegação de conteúdo
6. A caixa de diálogo abre com **Lessons.church** selecionado como provedor (ou o provedor usado nas lições anteriores deste tipo de plano). Se você tiver vinculado outros provedores, pode alternar entre eles no topo da caixa de diálogo
7. Navegue pelo conteúdo:
   - Selecione um **Programa** (por exemplo, "Histórias bíblicas para crianças")
   - Selecione um **Estudo** dentro desse programa (por exemplo, "Criação e primeiras histórias")
   - Selecione a **Lição** específica
   - Selecione o **Local** — esta é a versão da lição para a faixa etária

   Outros provedores organizam o conteúdo de forma diferente. Por exemplo, o **GO! Curriculum** começa com **Elementar** ou **Pré-escola**, depois uma série e, por fim, a própria lição — não há local para escolher.
8. Clique em **Associar lição** para confirmar
9. Escolha a sua **opção de cópia** para os voluntários:
   - **Nada** — plano novo, sem voluntários copiados
   - **Somente posições** — copia as funções de voluntários do plano anterior, mas não quem está atribuído a elas
   - **Posições e escalas** — copia tanto as funções quanto os voluntários atribuídos *(mais comum)*
10. Clique em **Salvar**

O plano é criado e nomeado automaticamente (por exemplo, "23 fev - Elementar"). Os voluntários podem abrir o plano para ver suas escalas e revisar o conteúdo da lição antes do domingo.

:::warning
Certifique-se de selecionar o **Local** correto para a faixa etária da sua sala. Escolher o local errado significa que seus voluntários verão um conteúdo pensado para outro nível de idade.
:::

## Programando uma série em massa {#bulk-schedule-a-series}

Para agendar várias lições da mesma série de uma vez, clique em **Agendar lição → Agendamento em massa**:

1. Em **Lição inicial**, clique em **Selecionar lição** e escolha a primeira lição que deseja agendar
2. Defina a **Data inicial** e escolha um **Intervalo** (**Semanal** ou **Quinzenal**)
3. Escolha o que copiar do plano anterior (**Nada**, **Somente posições** ou **Posições e escalas**)
4. Revise a lista — a lição inicial e o restante da sua série, cada uma com uma data. Desmarque as que deseja pular
5. Clique em **Salvar** para criar um plano por lição

No caso do Lessons.church, a lista também mostra o **Local** que cada lição usará, correspondido pelo nome ao local escolhido para a lição inicial (se uma lição não tiver esse local, outro é usado e marcado como **substituído**). Provedores cujas lições não têm nível de local, como o GO! Curriculum, agendam as lições diretamente, e a coluna Local fica oculta.

## Mantendo apenas parte de cada lição {#keeping-only-part-of-every-lesson}

Se a sua sala usa as mesmas partes de todas as lições (por exemplo, o vídeo de abertura, o versículo para memorizar e as perguntas da história) e conduz o restante ao vivo, você pode salvar esse recorte uma vez por tipo de plano, em vez de editar cada plano:

1. Abra o plano de uma lição agendada, clique em **Editar ordem do culto** e clique em **Personalizar**
2. Exclua as seções que não usa, da forma habitual. Para manter apenas uma etapa de uma seção, como o vídeo do versículo para memorizar, expanda essa seção em suas etapas e exclua as demais
3. Abaixo da ordem do culto, clique em **Usar isto para todas as lições do Elementar** (o link leva o nome do seu tipo de plano)
4. Confira a lista de partes a manter. Deixe marcada a opção **Também recortar as próximas lições já agendadas** para recortar as lições que você já agendou para este tipo de plano (isso substitui a ordem do culto delas)
5. Clique em **Salvar**

A partir daí, toda lição agendada para esse tipo de plano com **Agendar lição**, **Agendamento em massa**, **Aplicar plano anual** ou **Associar lição** (na ordem do culto de um plano) chega já recortada nas mesmas partes, de modo que o FreePlay toca somente essas partes na TV da sala. As partes são correspondidas pelo nome, então uma seção ligeiramente renomeada ("Perguntas da história bíblica" em vez de "Perguntas da grande história bíblica") ainda é encontrada. Uma etapa dentro de uma seção cujo nome muda toda semana, como um vídeo do versículo para memorizar nomeado conforme sua referência, é mantida pela posição dentro da seção.

Quando uma lição não se encaixa no padrão (uma parte está ausente, não tem vídeo ou imagem naquela semana, ou foi mantida pela posição em vez do nome), esse plano ainda é recortado com o que foi correspondido e recebe um aviso: uma mensagem aparece abaixo do plano na lista de planos e no topo da página do plano, e os líderes do ministério recebem uma notificação. Confira a ordem do culto desse plano antes do domingo. O aviso desaparece quando você edita a ordem do culto ou clica em **Dispensar**. Se nada na lição corresponder, a lição fica inteira e marcada com o aviso.

Planos que já têm uma ordem do culto não são alterados quando são agendados. Para mudar o recorte salvo, personalize outro plano e clique em **Substituir o recorte salvo para Elementar** (novamente com o nome do seu tipo de plano). Para deixar de recortar, abra a caixa de diálogo **Editar** do tipo de plano e clique em **Limpar** ao lado de **Recorte da lição**.

## Guias do líder do GO! Curriculum {#go-curriculum-leader-guides}

Ao agendar uma lição do GO! Curriculum, a ordem do culto do plano é montada a partir do guia do líder do **Grande grupo** da lição: cada parte do guia se torna uma seção, e cada etapa dentro dela é listada com seu tipo (como falar, fazer, tocar ou observação) e seu texto. As etapas que reproduzem um vídeo ou outra mídia levam esse arquivo consigo, para que ele seja reproduzido na ordem. (Uma lição sem guia de Grande grupo recorre a uma lista simples dos arquivos de mídia.)

Cada série que tem material de pequenos grupos também começa com uma pasta **Guias de pequenos grupos**. Abra-a e escolha uma lição para agendar o guia de **Pequeno grupo** dessa lição, nomeado como "Nome da lição - Pequeno grupo" — útil para um tipo de plano separado para pequenos grupos. Os guias de pequenos grupos são formados principalmente por etapas de discussão e geralmente não têm mídia. Como a pasta aparece primeiro na lista, o agendamento em massa de uma série a partir de uma de suas lições nunca a inclui.
## Aplicar um plano anual {#apply-a-year-plan}

Se um editor de material didático tiver publicado um plano anual no Lessons.church, você pode carregar a sequência completa para este tipo de plano de uma só vez:

1. Clique em **Agendar lição → Aplicar plano anual**
2. Escolha o plano anual publicado
3. Se o plano estiver ancorado ao calendário (por exemplo, Ark Kids), escolha o **ano de destino**. Os estudos de Páscoa e Natal caem nas datas desse ano. Ajuste a primeira e a última data de aula se estiver agendando apenas parte do ano
4. Se o plano não estiver ancorado ao calendário, defina a data da primeira aula (a semana 1 cai nessa data; as semanas seguintes ficam sete dias de distância umas das outras) e quantas semanas gerar (12, 24, 44 ou 52)
5. Opcionalmente, copie as posições de voluntários do plano anterior
6. Visualize a lista. Desmarque qualquer semana que não queira — as lições seguintes naquele trecho passam para o próximo domingo livre, em vez de deixar um buraco. Datas que já têm um plano são ignoradas da mesma forma nos planos ancorados ao calendário
7. Salve. Cada semana se torna um plano de culto que você pode editar normalmente — alterar a lição, os voluntários ou a data — e o FreePlay reproduzirá o que estiver no plano daquela semana

:::tip
**Planeje com antecedência** — Você pode agendar várias semanas de lições de uma vez, para que sua equipe se prepare com antecedência. Use a lista de lições passadas na visão do plano para evitar repetir conteúdo sem querer.
:::

## Personalizando o conteúdo da lição {#customizing-lesson-content}

Depois que uma lição estiver agendada, você pode adaptá-la à sua sala específica — remover seções que não se aplicam, ocultar funções que a sala não usa ou reordenar o conteúdo para seguir o fluxo de sua preferência. As personalizações podem ser salvas apenas para uma sala ou aplicadas a todas as salas da sua igreja.

Veja o guia [Personalizando lições](/docs/lessons-church/customization/customizing-lessons) para instruções passo a passo.

## Reproduzindo lições na TV da sala com o FreePlay {#playing-lessons-on-a-classroom-tv-with-freeplay}

Agendar uma lição no B1 Admin combina perfeitamente com o **[FreePlay](/docs/freeplay/)** — o reprodutor de mídia gratuito da ChurchApps para TVs de salas e Fire Sticks. Quando o seu plano estiver configurado, o FreePlay pode buscar o conteúdo da lição diretamente no Lessons.church e reproduzi-lo em tela cheia na sala. O professor controla o ritmo com um controle remoto de TV, avançando por vídeos e slides conforme a lição avança.

Isso significa que seus voluntários veem o plano no celular enquanto o conteúdo é reproduzido na TV da sala — sem configuração separada, sem pen drives e sem correria de última hora.

[Saiba como conectar o FreePlay a um provedor de conteúdo →](/docs/freeplay/content-providers/connecting-providers)

## Não encontra o seu provedor de material didático? {#dont-see-your-curriculum-provider}

A lista de provedores disponíveis está crescendo. Se a sua igreja usa um provedor de material didático que ainda não aparece no B1 Admin, entre em contato conosco e trabalharemos para incluí-lo.

Sinta-se à vontade para copiar e enviar a mensagem abaixo diretamente ao seu provedor de material didático — assim que ele entrar em contato conosco, configuraremos a integração:

---

> **Assunto: Solicitação de integração com a ChurchApps**
>
> Olá, equipe [Provedor de material didático],
>
> Adoramos o seu material didático e o usamos toda semana com as nossas crianças. Também usamos a ChurchApps para gerenciar nossos voluntários e planos de culto, e usamos o FreePlay (freeplay.church) para reproduzir o conteúdo das lições diretamente nas TVs das nossas salas. Isso tem sido uma virada de jogo para os nossos professores.
>
> Hoje precisamos gerenciar o seu material separadamente, mas, se vocês estivessem integrados à ChurchApps, poderíamos agendar suas lições diretamente nos nossos planos de culto e reproduzi-las pelo FreePlay nas telas das nossas salas — tudo sem sair das ferramentas que já usamos.
>
> A ChurchApps já funciona com vários provedores de material didático, e a equipe deles está pronta para trabalhar com vocês também. Poderiam entrar em contato com eles pelo e-mail **support@churchapps.org** para iniciar a conversa? Adoraríamos ver isso acontecer!
>
> Muito obrigado!

---

## Artigos relacionados {#related-articles}

- [Planos de culto](./plans.md)
- [Ordem do culto](./service-order.md)
- [Personalizando lições](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay — Reproduzindo lições na TV da sala](/docs/freeplay/content-providers/playing-content)
- [Guia de agendamento do Lessons.church](/docs/lessons-church/classrooms/scheduling-lessons)
- [Ensinando pelo app B1](/docs/lessons-church/presenting/b1-teacher-view)
- [Páginas da sala, feeds e grupos do B1](/docs/lessons-church/classrooms/sharing-and-feeds)
