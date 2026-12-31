---
title: "Avaliação de Risco de Transferência"
description: "Registro de conformidade da ChurchApps para transferências de dados do Reino Unido/EEE aos EUA no B1 Admin: salvaguardas, subprocessadores e acessos."
---

# Avaliação de Risco de Transferência

<div class="article-intro">

Este documento registra a avaliação do ChurchApps de riscos associados a transferências internacionais de dados pessoais do Reino Unido/EEA para os Estados Unidos, conforme exigido sob GDPR do Reino Unido e GDPR da UE. Este é um registro de conformidade interna mantido pelo ChurchApps como processador de dados.

</div>

**Última revisão:** Dezembro de 2026

## 1. Detalhes da Transferência

| Item | Detalhe |
|---|---|
| **Exportador de Dados** | Igrejas que usam ChurchApps (Controladores de Dados) localizadas no Reino Unido/EEA |
| **Importador de Dados** | ChurchApps (Processador de Dados), operando nos Estados Unidos |
| **Categorias de Titulares de Dados** | Membros da igreja, participantes, visitantes, doadores, voluntários, crianças (gerenciadas por pais/administradores) |
| **Categorias de Dados Pessoais** | Nomes, endereços de e-mail, números de telefone, endereços postais, datas de nascimento, gênero, estado civil, fotos de perfil, registros de doações, registros de presença, associações a grupos, atribuições de voluntários, histórico de mensagens, registros de acesso e quaisquer campos personalizados, anotações, formulários e documentos que uma igreja adicionar |
| **Dados Sensíveis** | A membresia e a presença na igreja podem revelar crença religiosa (Artigo 9 do GDPR). As igrejas também podem registrar dados de saúde, mais comumente alergias de crianças em observações das etiquetas de identificação. Registros de doações e mensagens privadas também são armazenados. Números completos de cartão e de conta bancária nunca são armazenados. |
| **Finalidade da Transferência** | Fornecimento de serviços de software de gerenciamento de igrejas (gerenciamento de membros, doações, rastreamento de presença, comunicações, agendamento de voluntários, registro de eventos) |
| **País de Destino** | Estados Unidos |
| **Mecanismo de Transferência** | Cláusulas Contratuais Padrão da UE (SCCs) e Adenda de Transferência de Dados Internacional do Reino Unido (IDTA), incorporadas através da Adenda de Processamento de Dados do AWS. Outros subprocessadores se baseiam em seus próprios acordos, listados abaixo |

## 2. Sub-Processadores

| Sub-Processador | Papel | Localização | Mecanismo de Transferência |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Hospedagem de infraestrutura, armazenamento de dados, entrega de conteúdo (região us-east-2) | Estados Unidos | AWS DPA com SCCs (automaticamente incluído nos Termos de Serviço do AWS) |
| **Vercel** | Hospedagem dos sites do b1.church e do aplicativo dos membros, e ferramentas de sites com IA | Estados Unidos | Em confirmação |
| **Sentry** | Relatórios de erros e gravações de algumas visitas, com texto oculto | Estados Unidos | Em confirmação |
| **Google** (Analytics, reCAPTCHA, Maps, notificações push) | Contagens de uso, verificação de robôs, mapas, notificações | Estados Unidos | Em confirmação |
| **HubSpot** | Registros de contato das igrejas que se cadastram | Estados Unidos | Em confirmação |
| **Mautic** | Registros de contato das igrejas que se cadastram, e contagens de acesso dos líderes das igrejas | Em confirmação | Em confirmação |
| **OpenRouter** e **OpenAI**, com as empresas de IA às quais o OpenRouter se conecta | Chat de ajuda, busca de pessoas com IA, ferramentas de IA para sites e sermões | Estados Unidos | Em confirmação |
| **Expo** e **Apple** | Notificações push | Estados Unidos | Em confirmação |
| **OpenStreetMap** | Localiza o endereço de uma igreja no mapa (sem dados de membros) | Reino Unido e UE | Não necessário para dados de membros |
| **Stripe**, se a igreja o usar | Processamento de pagamentos das doações | Estados Unidos | Stripe DPA com SCCs |

As igrejas também podem conectar outros serviços de pagamento, SMS e armazenamento de arquivos, sob o próprio contrato com esses serviços. Veja [Segurança de dados](./data-security.md#sub-processors) para a lista e o que cada um recebe.

No caso do Stripe, os dados do cartão são enviados diretamente do navegador ou celular do doador para o Stripe. A ChurchApps nunca armazena números completos de cartão ou de conta bancária.

## 3. Avaliação de Risco

### 3.1 Criptografia

- **Em trânsito:** Todos os dados são criptografados usando TLS/HTTPS para todas as comunicações entre usuários e servidores ChurchApps.
- **Em repouso:** Os dados armazenados no AWS são criptografados em repouso usando criptografia gerenciada pelo AWS.

### 3.2 Controles de Acesso

- O acesso do servidor de produção é limitado a dois indivíduos que são membros do conselho de administração do ChurchApps.
- Desenvolvedores, voluntários e outros membros do conselho não têm acesso aos servidores de produção ou bancos de dados.
- Os servidores de banco de dados estão protegidos por um firewall e não são diretamente acessíveis pela internet.
- Tarefas automatizadas também acessam os servidores para publicar atualizações e manter os bancos de dados.
- Cada igreja só pode acessar os próprios dados por meio de controles de acesso no nível da aplicação.

### 3.3 Segregação de Dados

Os dados de cada igreja são armazenados em seu próprio arquivo de banco de dados, separado do de todas as outras igrejas. Um banco de dados compartilhado guarda as contas de login (com senhas com hash), a lista de igrejas e a quais igrejas cada login pertence. O arquivo de uma igreja reúne os registros de membresia, doações, presença, mensagens, tarefas e conteúdo dessa igreja.

### 3.4 Minimização de Dados

- Números completos de cartão e de conta bancária não são armazenados.
- As senhas são armazenadas usando hash unidirecional e não podem ser recuperadas.
- As igrejas controlam quais dados elas coletam de seus membros.

### 3.5 Direitos do Titular de Dados

O ChurchApps fornece ferramentas técnicas que permitem às igrejas cumprir pedidos de titulares de dados:

- **Acesso e Portabilidade:** Exportação completa de dados em formato JSON legível por máquina.
- **Exclusão:** Anonimização em todos os módulos, substituindo dados pessoais por valores genéricos enquanto preserva registros agregados necessários para relatórios financeiros. As cópias de segurança ainda podem guardar a pessoa por até 30 dias.
- **Restrição:** O status de associação inativa exclui indivíduos de pesquisa, diretório, relatórios e mensagens enquanto retém seu registro.
- **Retificação:** Membros e administradores podem editar informações pessoais através da aplicação.

### 3.6 Notificação de Violação

O ChurchApps se compromete a notificar as igrejas afetadas dentro de 72 horas após tomar conhecimento de uma violação de dados pessoais, conforme documentado nos [Termos de Serviço](https://churchapps.org/terms) (Seção 11.6).

### 3.7 Risco de Acesso do Governo dos EUA

O risco principal associado a dados hospedados nos EUA é o acesso potencial pelas autoridades governamentais dos EUA sob FISA Seção 702 ou Ordem Executiva 12333. Este risco é avaliado como **baixo** pelos seguintes motivos:

- O ChurchApps processa registros de igrejas, que têm pouco valor de inteligência, embora possam revelar crença religiosa.
- Os titulares de dados são membros e participantes de igrejas — não categorias normalmente alvo de programas de vigilância.
- A DPA do AWS inclui compromissos relativos a pedidos de acesso do governo e relatórios de transparência.
- O Quadro de Privacidade de Dados UE-EUA (estabelecido em 2023) fornece salvaguardas adicionais para transferências de dados para organizações dos EUA certificadas.

## 4. Conclusão Geral de Risco

Os registros são sensíveis. Eles podem revelar crença religiosa, e incluem dados de crianças, alguns dados de saúde, doações e mensagens privadas. Um vazamento pode causar dano real, então as salvaguardas importam mais do que o baixo valor de inteligência dos dados. São elas:

- Cláusulas Contratuais Padrão para o armazenamento de registros de igrejas na AWS
- Criptografia em trânsito e em repouso
- Login nos servidores de produção limitado a duas pessoas autorizadas
- Um arquivo de banco de dados separado para cada igreja
- Nenhum armazenamento de números completos de cartão ou de conta bancária, nem de senhas legíveis
- Ferramentas técnicas para exercer os direitos do titular de dados

Com essas salvaguardas, o risco restante de armazenar registros de igrejas nos Estados Unidos é avaliado como **baixo a médio**. Os acordos marcados como "Em confirmação" na seção 2 ainda não fazem parte desta conclusão.

## 5. Cronograma de Revisão

Esta avaliação será revisada anualmente ou quando houver uma alteração material no processamento de dados, sub-processadores ou quadro legal governando transferências de dados internacionais.
