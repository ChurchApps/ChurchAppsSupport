---
title: "Chaves de API, webhooks e aplicativos conectados"
sidebar_label: "Configurações do desenvolvedor"
description: "Use a seção Desenvolvedor das Configurações do B1 Admin para criar chaves de API com escopos, configurar webhooks com conectores de Slack, Discord, Mailchimp ou JSON puro, inspecionar entregas e revogar aplicativos conectados."
---

# Chaves de API, webhooks e aplicativos conectados

<div class="article-intro">

Toda integração desta seção é ativada em um único lugar do B1 Admin: a seção **Desenvolvedor** de **Configurações**. Suas três abas permitem criar **Chaves de API** para ferramentas que chamam o B1, criar **Webhooks** que enviam eventos do B1 para outras ferramentas e revisar os **Aplicativos conectados** que receberam acesso à sua igreja. Esta página percorre cada aba campo a campo; os detalhes técnicos do payload e da assinatura estão na [referência para desenvolvedores](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar configurações da igreja** (a permissão **Configurações** > **Editar** em [Funções e permissões](../settings/roles-permissions.md)). Todas as abas da seção Desenvolvedor, e todas as ações nelas, verificam essa permissão.
- Saiba qual integração você está configurando: as páginas em [Integrações](./index.md) informam se ela precisa de uma chave de API, de um webhook ou de nenhum dos dois.

</div>

## Abrindo a seção Desenvolvedor

1. No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Configurações** e clique em **Configurações**.
2. Na lista **Configuração**, clique em **Desenvolvedor**. A seção abre com três abas em formato de pílula: **Chaves de API**, **Webhooks** e **Aplicativos conectados**.

Você também pode ir direto para lá: **/settings/developer** abre a seção na aba **Chaves de API**, e **/settings/webhooks** a abre na aba **Webhooks**. Os dois endereços redirecionam para a página de Configurações com a seção Desenvolvedor selecionada.

## Chaves de API

Uma chave de API permite que outro programa atue no B1 em seu nome. Use uma para o [Zapier](./zapier.md), o [ChatGPT](./chatgpt.md), o [Claude com chave](./claude.md) ou os seus próprios scripts.

A aba **Chaves de API** lista cada chave com o seu **Nome**, a **Chave** (o prefixo `cak_` seguido dos primeiros caracteres e reticências; a chave completa nunca é mostrada de novo), os **Escopos** (uma etiqueta por escopo), **Último uso** e **Expira em**. Um traço indica que a chave nunca foi usada ou que não expira. Quando você ainda não tem chaves, o cartão diz *Nenhuma chave de API ainda.*

### Criando uma chave

1. Clique em **Nova chave de API**.
2. Preencha o formulário:
   - **Nome** -- Um rótulo que diga para que a chave serve, como *Integração com o Zapier*. Obrigatório.
   - **Expira em** -- Uma data opcional após a qual a chave deixa de funcionar. *Deixe em branco para uma chave que nunca expira.*
   - **Escopos** -- Marque pelo menos um. Os escopos são agrupados por recurso (**pessoas**, **grupos**, **doações**, **presença**, **formulários**, **conteúdo**, **mensagens**, **funções**, **configurações**, **fluxos de trabalho**). Um escopo `write` inclui o `read` correspondente. Veja [Escolhendo escopos](#choosing-scopes).
3. Clique em **Salvar**. Se o nome estiver em branco ou nenhum escopo estiver marcado, você verá *O nome é obrigatório* ou *Selecione pelo menos um escopo*.
4. A caixa de diálogo **Chave de API** mostra a chave completa com a nota *Copie a sua chave de API agora -- ela não será mostrada novamente.* Clique em **Copiar** (o botão muda para **Copiado**), cole a chave na ferramenta que você está conectando e clique em **Fechar**.

:::warning
O B1 armazena apenas um hash da chave; por isso não há como vê-la de novo depois que você fecha a caixa de diálogo. Se você a perder, exclua a chave e crie uma nova.
:::

Uma chave fica vinculada à pessoa que a criou. Ela nunca pode fazer mais do que a função dessa pessoa permite, e os escopos a restringem ainda mais. Se o criador perder uma permissão, todas as chaves que ele criou também a perdem.

### Escolhendo escopos {#choosing-scopes}

| Escopo | Permite que a chave... |
|---|---|
| `people:read` / `people:write` | Ver / adicionar e editar pessoas e núcleos familiares |
| `groups:read` / `groups:write` | Ver / editar grupos e membros de grupos |
| `donations:read` / `donations:write` | Ver / registrar doações |
| `attendance:read` / `attendance:write` | Ver / registrar presença, sessões e check-ins |
| `forms:write` | Gerenciar formulários e seus envios (não há um escopo de leitura separado) |
| `content:read` / `content:write` | Ver / editar o conteúdo do site, inscrições e configurações de transmissão |
| `messaging:read` / `messaging:write` | Ler mensagens / também enviar mensagens de texto |
| `roles:read` / `roles:write` | Ver / editar funções |
| `settings:read` / `settings:write` | Ver / editar configurações da igreja. **Obrigatório** para o Zapier, que registra webhooks para você |
| `workflows:read` / `workflows:write` | Ver / executar e editar [fluxos de trabalho](../serving/workflows.md) |

Dê a cada chave apenas os escopos de que a sua integração precisa. Um script que apenas lê o seu diretório precisa de `people:read`, não de `settings:write`; um Zap que dispara ao cadastrar novas pessoas precisa de `settings:write` mais `people:read`.

### Excluindo uma chave

Clique no ícone de exclusão no fim da linha da chave e confirme *Excluir a chave de API "nome"? Qualquer integração que a use deixará de funcionar.* O acesso termina imediatamente; nada mais no B1 é alterado. Não há formulário de edição para chaves -- para mudar os escopos ou a validade de uma chave, crie uma nova chave e exclua a antiga.

## Webhooks

Um webhook envia uma mensagem para fora do B1 sempre que algo que você escolheu acontece: uma pessoa é adicionada, uma doação chega, um formulário é enviado, e assim por diante. O B1 entrega a mensagem a uma URL que você informa ou, com um conector, diretamente no Slack, no Discord ou no Mailchimp.

A aba **Webhooks** lista cada webhook com o seu **Nome**, a **URL**, a quantidade de **Eventos** e a **Situação** (**Ativo** ou **Desativado**). Clique em uma linha, ou no ícone de editar, para abri-lo; o ícone de exclusão o remove depois que você confirma *Excluir o webhook "nome"?*. Sem nenhum configurado, o cartão diz *Nenhum webhook ainda -- Crie um webhook para avisar ferramentas externas quando pessoas, grupos ou núcleos familiares forem alterados.*

### Criando um webhook

1. Clique em **Novo webhook**.
2. Informe um **Nome**, por exemplo *Zapier -- novos membros*. Obrigatório.
3. Escolha um **Tipo de conector**. Isso define o que o B1 envia e quais campos aparecem em seguida:
   - **Padrão (JSON puro)** -- Uma mensagem JSON assinada para qualquer endereço HTTPS. Use para o seu próprio servidor ou para qualquer ferramenta de automação que aceite webhooks de entrada. Informe a **URL do payload**.
   - **Slack** -- Mensagens de chat legíveis publicadas em um canal do Slack. Cole a URL de Webhook de Entrada do canal em **URL do payload**. Veja [Slack e Discord](./slack-discord.md).
   - **Discord** -- O mesmo, para a URL de Webhook de Entrada de um canal do Discord.
   - **Mailchimp** -- Sem URL. Informe a sua **Chave de API do Mailchimp** (*Encontrada no Mailchimp em Conta > Extras > Chaves de API. Armazenada criptografada.*) e o **ID do público** (*Encontrado no Mailchimp em Público > Configurações > Nome e padrões do público*). Escolher o Mailchimp também pré-seleciona os eventos de pessoa, de membro de grupo e de membro de lista que ele consegue sincronizar, e oculta os demais. Veja [Mailchimp](./services/mailchimp.md).
4. Deixe **Ativo** ligado. Desligue para manter a configuração do webhook, mas parar de enviar.
5. Em **Eventos**, marque cada evento que o webhook deve receber (pelo menos um). Veja [Eventos que você pode assinar](#webhook-events).
6. Clique em **Salvar**. O B1 verifica o formulário (*O nome é obrigatório*, *A URL é obrigatória*, *A chave de API é obrigatória*, *O ID do público é obrigatório*, *Selecione pelo menos um evento*) e, para uma **URL do payload**, recusa endereços que não usem `https`, que apontem para `localhost` ou para uma rede privada, ou que não possam ser resolvidos. No caso do Mailchimp, o B1 verifica a chave e o público no Mailchimp antes de salvar.
7. Para um webhook **Padrão**, **Slack** ou **Discord**, uma caixa de diálogo **Segredo de assinatura** aparece uma única vez: *Copie o seu segredo de assinatura agora -- ele não será mostrado novamente. Use-o para verificar o cabeçalho X-B1-Signature em cada entrega.* Clique em **Copiar**, guarde o segredo junto à sua integração e depois clique em **Fechar**. O Slack, o Discord e a maioria das ferramentas de automação ignoram a assinatura, então você só precisa do segredo se o seu próprio código for verificar as entregas (veja [Verificando assinaturas](/docs/developer/api/webhooks#verifying-signatures)). Webhooks do Mailchimp não têm segredo.

:::info
O Zapier cria seus próprios webhooks aqui quando você ativa um Zap (com nomes como *Zapier -- person.created*) e os remove quando você o desativa. Você não precisa adicioná-los manualmente, mas eles aparecem nesta lista e você pode inspecionar as entregas deles como qualquer outro.
:::

### Eventos que você pode assinar {#webhook-events}

Os eventos são agrupados pelo registro que descrevem:

| Grupo | Eventos |
|---|---|
| Pessoas | `person.created`, `person.updated`, `person.destroyed` |
| Grupos | `group.created`, `group.updated`, `group.destroyed` |
| Membros de grupos | `group.member.added`, `group.member.removed`, `group.member.requested` (alguém pede para entrar em um grupo) |
| Núcleos familiares | `household.created`, `household.updated`, `household.destroyed` |
| Doações | `donation.created`, `donation.updated`, `donation.completed` (uma oferta pendente é liberada), `donation.refunded` |
| Ofertas recorrentes | `subscription.created`, `subscription.cancelled` |
| Presença | `attendance.recorded`, `attendance.checkout` |
| Sessões | `session.created` |
| Formulários | `form.submission.created` |
| Eventos do calendário | `event.created`, `event.updated`, `event.destroyed` |
| Inscrições | `registration.created`, `registration.cancelled` |
| Listas salvas | `list.member.added`, `list.member.removed` |

Um webhook do **Mailchimp** só pode usar os eventos de pessoa, de membro de grupo e de membro de lista. Para ver o conteúdo de cada payload, consulte a [referência para desenvolvedores de webhooks](/docs/developer/api/webhooks#event-catalog).

### Testando, segredos e entregas

Abra um webhook existente para ver dois botões extras abaixo dos eventos e uma lista **Entregas recentes** abaixo do formulário:

- **Enviar evento de teste** (o botão lê **Enviando…** enquanto trabalha) -- Envia um payload de exemplo para o primeiro evento que você marcou, usando o endereço, o formato e a assinatura reais do webhook, e adiciona o resultado em **Entregas recentes** para que você veja a resposta. Para um webhook do **Mailchimp**, o teste verifica a sua chave e o seu público no Mailchimp (assim nenhum assinante falso é gravado no seu público) e não adiciona uma linha.
- **Gerar novo segredo** (não exibido para o Mailchimp) -- Depois que você confirma *Gerar um novo segredo de assinatura? O segredo atual deixa de funcionar imediatamente.*, uma nova caixa de diálogo **Segredo de assinatura** mostra o substituto uma única vez. Atualize a sua integração imediatamente.
- **Entregas recentes** -- As últimas 50 entregas com o seu **Evento**, a **Situação**, as **Tentativas**, a **Resposta** (o código de status HTTP que o seu endpoint retornou, ou um traço) e a **Data**. Enquanto nada tiver sido enviado, diz *Nenhuma entrega ainda.* Clique em uma linha para abrir os **Detalhes da entrega**, que mostram o **Payload** exato enviado pelo B1 e o **Corpo da resposta** recebido. Clique em **Reenviar** em uma linha para colocar o mesmo payload na fila de novo, por exemplo depois de corrigir o seu endpoint.

Situações de entrega:

| Situação | Significado |
|---|---|
| **pendente** | Na fila; um processo em segundo plano a envia em cerca de um minuto |
| **sucesso** | O seu endpoint respondeu com um status 2xx |
| **falhou** | A última tentativa não obteve um 2xx (ou excedeu o tempo limite de 10 segundos); o B1 tentará de novo com intervalos crescentes, de um minuto a alguns dias |
| **esgotada** | Todas as novas tentativas falharam, ou o webhook foi desativado antes de a entrega ser enviada; o B1 desistiu desta entrega |

:::warning
Três entregas esgotadas seguidas mudam o webhook para **Desativado** automaticamente, para que um endpoint quebrado não continue falhando para sempre. Corrija o endpoint, abra o webhook, ative **Ativo** de novo e salve. Qualquer entrega bem-sucedida zera a contagem de falhas.
:::

### Editando ou excluindo um webhook

Abra o webhook, altere qualquer campo (incluindo o **Tipo de conector** ou os eventos marcados) e clique em **Salvar**. Clique em **Excluir** no formulário, ou no ícone de exclusão na lista, para removê-lo; as entregas param imediatamente. Excluir um webhook que o Zapier criou vai quebrar esse Zap até que você o desative e ative de novo.

## Aplicativos conectados

A aba **Aplicativos conectados** lista os aplicativos nos quais você entrou com a sua conta do B1, como o [Claude](./claude.md) conectado pelo seu conector do B1. Cada linha mostra o nome do **Aplicativo**, os **Escopos** que você aprovou ao entrar, quando foi **Autorizado** e quando o acesso **Expira**. Conexões expiradas saem da lista sozinhas; até que um aplicativo se conecte, a aba diz *Nenhum aplicativo foi autorizado ainda.*

Para cortar o acesso de um aplicativo, clique em **Revogar** e confirme *Revogar o acesso de "nome"?*. O aplicativo deixa de funcionar na próxima requisição; para usá-lo de novo, você entra no B1 a partir do aplicativo mais uma vez.

:::tip
Os aplicativos conectados listam somente os aplicativos que entraram com a sua conta. Um aplicativo ao qual você deu uma **chave de API** não aparece aqui -- exclua a chave dele na aba **Chaves de API**.
:::

## Artigos relacionados

- [Integrações](./index.md) -- Qual integração precisa de uma chave, de um webhook ou de nenhum dos dois
- [Slack e Discord](./slack-discord.md) -- Notificações de chat por um webhook com conector do Slack ou do Discord
- [Mailchimp](./services/mailchimp.md) -- Sincronização de público pelo conector do Mailchimp
- [Zapier](./zapier.md) -- Uma plataforma de automação que usa uma chave de API e registra webhooks para você
- [Funções e permissões](../settings/roles-permissions.md) -- Como conceder a permissão Editar configurações da igreja
- [Chaves de API](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks) e [Aplicativos conectados e OAuth](/docs/developer/api/connected-apps) -- Referência para desenvolvedores sobre payloads, cabeçalhos, assinaturas e os endpoints REST por trás dessas abas
