---
title: "Configurações"
description: "Conheça as Configurações do B1 Admin: informações da igreja, identidade visual, campus, campos personalizados, funções de usuário e a navegação do aplicativo B1.church."
---

# Configurações

<div class="article-intro">

A seção Configurações é onde você configura a conta, a identidade visual e as opções administrativas da sua igreja no B1 Admin. A partir daqui você gerencia desde o nome e o subdomínio da igreja até as permissões dos usuários e a configuração do aplicativo móvel.

</div>

## O que você encontra aqui {#what-you-will-find-here}

A área de Configurações é organizada nas seguintes subseções:

1. **Configurações** -- Configure as informações básicas da igreja, o subdomínio, a região (formato de data e telefone), as doações, o provedor de SMS, o armazenamento de arquivos e outros itens. Veja [Configurações da igreja](./church-settings.md) para detalhes. Para usar um nome de domínio próprio (por exemplo, yourchurch.org), veja [Domínio personalizado](./custom-domain.md).
2. **Campus** -- Adicione e gerencie várias unidades físicas da sua igreja. Depois de criados, os campus aparecem nos perfis de pessoas, na configuração de presença e no painel de Demografia. Acessado como uma seção da página principal de Configurações, e não como um item de navegação separado. Veja [Campus](./campuses.md) para detalhes.
3. **Personalizações** -- Adicione campos personalizados a pessoas, grupos, fundos, doações e outros registros com um pacote de personalização em JSON, e escolha onde cada campo aparece. Também guarda a lista de **Títulos** e o **Modo seguro**. Substituiu a antiga seção **Campos personalizados**, e os campos dela foram transferidos para um pacote para você. Veja [Personalizações](./customizations.md) e, para campos de pessoas, [Campos personalizados](./custom-fields.md).
4. **Funções** -- Controle o que cada membro da equipe e cada voluntário pode ver e alterar. Veja [Funções e permissões](./roles-permissions.md).
5. **Modelos de e-mail** -- Salve conteúdos de e-mail reutilizáveis para envio manual ou por um fluxo de trabalho. Veja [Modelos de e-mail](./email-templates.md) para detalhes.
6. **Log de auditoria** e **Lotes** -- Revise as alterações feitas na sua conta ([Log de auditoria](../reports/audit-log.md)), e revise ou desfaça importações em massa e ações em massa sobre pessoas em até 30 dias ([Lotes](./batches.md)).
7. **Administração do servidor** -- Ferramentas avançadas de administração, exibidas apenas para os administradores de servidor da ChurchApps.

:::info
A configuração de **Aplicativos móveis** e os **Formulários** agora têm seus próprios itens de navegação de primeiro nível -- **Mobile** e **Formulários** (encontrado em **Pessoas**) -- em vez de ficarem dentro das Configurações. Veja [Configurações do aplicativo móvel](./mobile-app.md) e [Criando formulários](/docs/b1-admin/forms/creating-forms) para detalhes.
:::

## A página principal de Configurações {#the-main-settings-page}

Ao abrir a página Configurações pela primeira vez, o painel à esquerda mostra o **nome da igreja**, o **subdomínio** e o endereço, junto com um link **Importar/Exportar** que abre a ferramenta de importação e exportação para transferir dados entre sistemas.

Abaixo disso, uma lista de **Configuração** traz um link para cada seção de configurações: **Informações da igreja**, **Geral**, **Região**, **Doações**, **SMS**, **Armazenamento de arquivos**, **Provedores de conteúdo** (os [provedores de conteúdo personalizados](../serving/scheduling-lessons.md#adding-a-custom-provider) da sua igreja), **Domínios**, **Promoção de séries**, **Check-in**, **Inscrição de voluntários**, **Privacidade de doações**, **Campus**, **Personalizações** e **Desenvolvedor**. Cada item mostra um resumo de uma linha da configuração atual, e as seções que ainda precisam de configuração (como Doações, SMS ou Domínios) são marcadas com um pequeno ponto. **Doações** só aparece para as pessoas que podem editar as configurações de doações. Em um celular, a lista fica oculta; role a página para chegar a cada seção. Todas as seções estão em uma única página — clique em um nome na lista para ir até ele, ou simplesmente role para baixo. Cada seção mostra suas configurações atuais; clique em **Editar** em uma seção para alterá-las.

A seção **Desenvolvedor** tem três abas: **Chaves de API**, **Webhooks** e **Aplicativos conectados**. Veja [Chaves de API, Webhooks e Aplicativos conectados](../integrations/developer-settings.md) para o passo a passo do administrador, e [Chaves de API](../../developer/api/api-keys.md), [Webhooks](../../developer/api/webhooks.md) e [Aplicativos conectados](../../developer/api/connected-apps.md) na documentação para desenvolvedores.

**Modelos de e-mail**, **Log de auditoria** e **Lotes** são páginas separadas -- abra-as pelo [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu), em **Configurações**. Quem tem a permissão **Ver Funções e Usuários**, mas não **Editar Configurações da Igreja**, ainda vê **Configurações** no Menu de atalhos, porém, para essa pessoa, ele abre diretamente em **Funções**, e as outras páginas de Configurações não aparecem na lista.

Comece pela seção **Informações da igreja** para editar o nome, o endereço e as informações de contato da sua igreja -- veja [Configurações da igreja](./church-settings.md). Para gerenciar as funções dos usuários, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) e escolha **Configurações > Funções** -- veja [Funções e permissões](./roles-permissions.md).

:::tip
Comece configurando o nome e a identidade visual da sua igreja em **Informações da igreja** e depois configure as [Funções](./roles-permissions.md) para convidar os membros da sua equipe com o nível de acesso adequado.
:::

:::info
Para saber como os seus dados são protegidos, veja [Segurança de dados](./data-security.md).
:::

## Próximos passos {#next-steps}

- [Configurações da igreja](./church-settings.md) -- Configure as informações e a identidade visual da sua igreja
- [Envio de textos pelo WhatsApp](./whatsapp.md) -- Envie os textos da sua igreja pelo WhatsApp
- [Campus](./campuses.md) -- Adicione unidades para igrejas com várias unidades
- [Personalizações](./customizations.md) -- Adicione campos, cards, botões e colunas às telas do B1 Admin com um pacote em JSON
- [Funções e permissões](./roles-permissions.md) -- Configure as funções dos usuários e o controle de acesso
- [Modelos de e-mail](./email-templates.md) -- Modelos reutilizáveis de e-mail e de texto
- [Lotes](./batches.md) -- Revise e desfaça importações em massa e ações em massa sobre pessoas
- [Log de auditoria](../reports/audit-log.md) -- Quem alterou o quê, e quando
- [Configurações do aplicativo móvel](./mobile-app.md) -- Personalize as abas de navegação e as cores de tema do PWA do B1.church
- [Notificações push](./mobile-app.md#push-notifications) -- Envie ou agende notificações push para os usuários do seu aplicativo
- [Segurança de dados](./data-security.md) -- Saiba como os seus dados são protegidos
