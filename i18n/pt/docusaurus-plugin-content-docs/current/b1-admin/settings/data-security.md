---
title: "Segurança de dados"
description: "Veja como a ChurchApps protege os dados da sua igreja no B1 Admin, o que é armazenado, quais serviços externos os recebem, por quanto tempo as cópias são mantidas e as ferramentas de dados do GDPR."
---

# Segurança de dados

<div class="article-intro">

Embora não exista um sistema perfeitamente seguro, a ChurchApps leva a segurança dos dados a sério. Esta página explica as medidas adotadas para proteger todos os dados inseridos no B1.church Admin e em outros produtos da ChurchApps.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Leia esta página para entender como os dados da sua igreja são protegidos
- Configure [Funções e permissões](./roles-permissions.md) para controlar quem pode acessar informações sensíveis
- Familiarize-se com a [política de privacidade](https://churchapps.org/privacy)

</div>

## Limitando os dados sensíveis armazenados {#limiting-sensitive-data-stored}

Nunca armazenamos os números completos de cartão ou de conta bancária usados para doações. Com o Stripe, os dados do cartão vão direto do navegador ou celular do doador para o Stripe e nunca chegam aos nossos servidores. Para um método de pagamento salvo, podemos manter uma breve descrição, como a bandeira do cartão e os últimos quatro dígitos.

Também nunca armazenamos senhas. Cada senha passa por um hash unidirecional, então ninguém consegue lê-la de volta no banco de dados, nem mesmo nós.

## O que é armazenado {#what-is-stored}

O que o B1 guarda depende do que a sua igreja registra. Grande parte é privada, e parte é sensível:

- **Pessoas:** nomes, dados de contato, datas de nascimento, gênero, estado civil, fotos, domicílios e quaisquer campos personalizados, anotações e documentos que a sua igreja adicionar
- **Crianças:** os mesmos dados das demais pessoas, além dos registros de check-in e de quem pode buscá-las
- **Dados de saúde:** observações nas etiquetas de identificação, que muitas vezes trazem as alergias de uma criança, e qualquer informação de saúde que a sua igreja coloque em um formulário, anotação ou campo personalizado
- **Doações:** quem doou, quando, quanto e para qual fundo
- **Presença, grupos e serviço**
- **Mensagens:** e-mails, SMS, conversas de grupos e mensagens privadas enviadas pelo B1
- **Acessos:** e-mails de login, horários de entrada e endereços de internet

Estar nos registros de uma igreja também pode revelar a religião de uma pessoa, que a legislação do Reino Unido e da UE trata como dado sensível.

:::warning
Se alguém invadisse os registros de uma igreja, qualquer uma das informações acima poderia ser exposta. Os números completos de cartão e de conta bancária e as senhas legíveis não estariam, porque não os armazenamos. Registre apenas o que a sua igreja precisa e use [Funções e permissões](./roles-permissions.md) para limitar quem pode vê-las.
:::

## Seguindo boas práticas padrão {#using-standard-best-practices}

Os dados são criptografados no trajeto de e para os nossos servidores com HTTPS, e criptografados onde são armazenados na Amazon Web Services (AWS). Os bancos de dados não podem ser acessados diretamente pela internet.

Você pode ativar a [confirmação em duas etapas](../profile/managing-profile.md#two-factor-sign-in) para a sua própria conta, e os Administradores de domínio podem revisar as alterações no [Registro de auditoria](../reports/audit-log.md).

## Cópias de segurança {#backups}

O arquivo de cada igreja é copiado para um armazenamento separado na AWS, geralmente em até 15 minutos após uma alteração. Também mantemos cópias mais antigas, geralmente com até duas semanas, caso um problema não seja percebido de imediato. Cópias feitas antes de manutenções nos servidores são mantidas por até 30 dias. As cópias de segurança são criptografadas e não são públicas.

Quando você exclui ou anonimiza uma pessoa, a alteração é imediata no B1, mas as cópias mais antigas continuam guardando os dados dessa pessoa até serem substituídas ou removidas, o que pode levar até 30 dias.

## Segregação de dados {#data-segregation}

Os dados de cada igreja são armazenados em seu próprio arquivo de banco de dados. Seus membros, grupos, doações, presença, mensagens, tarefas e conteúdo do site ficam em um arquivo que pertence somente à sua igreja, e o arquivo não aceita registros de outra igreja. Dentro do arquivo de uma igreja, cada parte do B1 (Membresia, Doações, Presença, Mensagens, Atividades e Conteúdo) mantém seu próprio conjunto de tabelas.

Um banco de dados compartilhado separado guarda o que é necessário antes de uma igreja ser escolhida, como contas de login com senhas com hash, a lista de igrejas e a quais igrejas cada login pertence.

:::info
Como cada igreja tem seu próprio arquivo, os registros dela ficam separados dos de todas as outras igrejas. Suas funções e permissões controlam quem dentro da sua igreja pode ver cada tipo de dado.
:::

## Acesso limitado {#limited-access}

Somente os administradores de servidores que precisam dele podem entrar nos servidores de produção. Atualmente são duas pessoas, que também são membros da diretoria. Desenvolvedores, voluntários e os demais membros da diretoria não recebem acesso. Tarefas automatizadas também acessam os servidores para publicar atualizações e cuidar dos bancos de dados.

## Política de privacidade {#privacy-policy}

Seus dados são seus, e nunca os vendemos. Compartilhamos alguns deles com os serviços que nos ajudam a operar o B1, listados em [Subprocessadores](#sub-processors). Você pode ler nossa política de privacidade completa [aqui](https://churchapps.org/privacy).

## Conformidade com o GDPR {#gdpr-compliance}

A ChurchApps oferece suporte à conformidade com o GDPR para igrejas com membros no Reino Unido ou na União Europeia. Veja como atendemos aos principais requisitos:

### Direitos do titular dos dados {#data-subject-rights}

A ChurchApps oferece ferramentas para ajudar as igrejas a responder às solicitações dos titulares dos dados:

- **Direito de acesso (Artigo 15)** — Os membros podem solicitar uma cópia dos seus dados pessoais entrando em contato com a igreja. Os Domain Admins podem exportar os dados de qualquer pessoa com **Exportar dados** no cadastro da pessoa, ou na seção **Gestão de dados** do formulário de edição da pessoa, no B1.church Admin.
- **Direito ao apagamento (Artigo 17)** — Os membros podem solicitar a exclusão da própria conta diretamente na página de Perfil (veja [Revisando solicitações de exclusão de conta](../profile/account-deletion.md)), ou entrando em contato diretamente com a igreja. Os Domain Admins também podem anonimizar os dados de uma pessoa em todos os módulos pela seção **Gestão de dados** na página de detalhes da pessoa. A anonimização substitui as informações pessoais por valores genéricos, preservando os registros agregados (totais de doações, contagens de presença) necessários para os relatórios financeiros da igreja.
- **Direito à restrição do tratamento (Artigo 18)** — Os membros podem solicitar a restrição do tratamento entrando em contato com a igreja, inclusive optando por não receber comunicações.
- **Direito à portabilidade dos dados (Artigo 20)** — Os Domain Admins podem exportar dados pessoais em formato JSON estruturado e legível por máquina, em nome dos membros que solicitarem.

### Usando as ferramentas de gestão de dados {#using-the-data-management-tools}

Somente **Domain Admins** podem usar essas ferramentas. Para acessar as ferramentas de dados do GDPR de uma pessoa:

1. Acesse **Pessoas** no B1 Admin e abra o cadastro da pessoa.
2. Clique em **Editar** para entrar no modo de edição.
3. Role até a seção **Gestão de dados** (recolhida por padrão) e clique para expandi-la.
4. Use **Exportar dados** para baixar um arquivo JSON com os dados armazenados sobre essa pessoa. Mensagens privadas não são incluídas. (O mesmo link **Exportar dados** também está entre as ações sob o nome da pessoa, sem precisar abrir o formulário de edição.)
5. Use **Anonimizar** para substituir as informações pessoais por valores genéricos. Você será solicitado a digitar `ANONYMIZE` para confirmar — esta ação não pode ser desfeita.

:::warning
A anonimização é permanente. Os totais de doações e as contagens de presença são preservados para fins de relatórios financeiros, mas todos os identificadores pessoais (nome, e-mail, endereço etc.) são removidos e não podem ser recuperados.
:::

### Tratamento de dados {#data-processing}

A ChurchApps atua como **operadora de dados** em nome da sua igreja (a **controladora de dados**). Para os nossos próprios registros das igrejas e líderes que se cadastram, a ChurchApps é a controladora. Nosso [Contrato de Tratamento de Dados](https://churchapps.org/terms) define as responsabilidades de cada parte, incluindo o uso de suboperadores, os procedimentos de notificação de violações e o tratamento dos dados na rescisão.

### Transferências internacionais de dados {#international-data-transfers}

Os dados da ChurchApps são hospedados na Amazon Web Services (AWS) nos Estados Unidos. As transferências para a AWS a partir do Reino Unido/UE são cobertas pelas Cláusulas Contratuais Padrão (SCCs) dela, no âmbito do [Adendo de Tratamento de Dados da AWS](https://aws.amazon.com/compliance/data-processing-addendum/). O Adendo de Tratamento de Dados da AWS é incorporado automaticamente aos Termos de Serviço da AWS para todos os clientes. Os demais serviços listados abaixo têm seus próprios termos.

Para detalhes sobre como os riscos da transferência foram avaliados, veja a [Avaliação de Risco de Transferência](./transfer-risk-assessment.md).

### Suboperadores {#sub-processors}

Estes serviços recebem alguns dados para que o B1 funcione nos servidores do churchapps.org:

| Serviço | Para que serve | O que pode receber |
|---|---|---|
| **Amazon Web Services (AWS)** | Executa nossos servidores, armazena dados e envia e-mails | Todos os dados do B1 |
| **Vercel** | Executa os sites do b1.church e o aplicativo dos membros | Páginas visitadas, endereço de internet e detalhes do navegador. Quando alguém está conectado, o navegador também envia seu nome, e-mail e token de acesso |
| **Sentry** | Nos avisa quando algo quebra | Detalhes de erros, que podem incluir o que estava sendo salvo naquele momento, endereços das páginas, endereço de internet e dispositivo. Também registra as etapas de tela de algumas visitas, com texto oculto e imagens bloqueadas |
| **Google Analytics** | Conta como o B1 é usado | Páginas visitadas, dispositivo, localização aproximada e a qual site de igreja a visita pertence |
| **HubSpot** e **Mautic** | Nosso contato com as igrejas que se cadastram | Nome e endereço da igreja, e o nome e e-mail da pessoa que a cadastrou. O Mautic também recebe o endereço de e-mail usado no login, para contar os acessos dos líderes das igrejas |
| **OpenRouter**, **Vercel**, **OpenAI** e as empresas de IA às quais eles se conectam | Chat de ajuda, busca de pessoas com IA e ferramentas de IA para sites e sermões | O que você digita na ferramenta, o que pode incluir um nome, textos e imagens do site e legendas de sermões. A busca de pessoas com IA não envia a sua lista de membros |
| **Expo**, **Apple**, **Google** e fabricantes de navegadores | Entregam notificações a celulares e navegadores | O texto da notificação e o endereço do dispositivo para notificações |
| **Google** | Verifica se o visitante não é um robô quando alguém doa, se cadastra ou envia um formulário sem entrar, e fornece os mapas dos sites das igrejas | Endereço de internet, detalhes do navegador e o endereço exibido |
| **OpenStreetMap** | Localiza uma igreja no mapa | O endereço da igreja |

Estes recebem dados somente se a sua igreja ou a pessoa que entra decidir usá-los:

| Serviço | O que pode receber |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** ou **ePayMints** | Nome, dados de contato, doação e dados de pagamento do doador |
| Login com **Google** ou **Microsoft** | Que a pessoa está entrando no B1. Eles nos enviam o nome, o e-mail e a foto da pessoa |
| **Provedores de SMS e WhatsApp**, como Twilio ou Clearstream | Números de telefone e texto das mensagens |
| **Google Drive**, **Dropbox**, **OneDrive** e outros provedores de armazenamento de arquivos e conteúdo | Os arquivos que a sua igreja vincula ou armazena neles |
| **Aplicativos que você conecta** com uma chave de API, webhook ou assistente de IA | Tudo o que você permitir que o aplicativo leia |

Se você executa o B1 no seu próprio servidor, os serviços que você configurar ocupam o lugar destes.

:::info
Para detalhes completos sobre como tratamos os dados pessoais, veja nossa [Política de privacidade](https://churchapps.org/privacy) e nossos [Termos de serviço](https://churchapps.org/terms). Se tiver dúvidas sobre a conformidade com o GDPR, entre em contato pelo e-mail support@churchapps.org.
:::
