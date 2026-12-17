---
title: "Auto-hospedagem com Docker"
description: "Instale um B1 Admin, portal de membros e API privados na sua máquina com Docker e armazenamento SQLite integrado, depois atualize e faça backup com o comando b1."
---

# Auto-hospedagem com Docker

<div class="article-intro">

Execute sua própria instância privada do B1 Admin, do portal de membros e site do B1 e da API em qualquer máquina com Docker — um servidor doméstico, um VPS pequeno ou uma caixa local. Um único comando instala, um único comando atualiza, e toda atualização faz um backup antes. Os dados são armazenados em arquivos SQLite, então não há nenhum servidor de banco de dados para executar. A auto-hospedagem está em beta.

</div>

## Início rápido

<div class="prereqs">
<h4>O que você precisa</h4>

- Uma máquina Linux (ou macOS / Windows com WSL ou Git Bash — o auxiliar `b1` é um script bash) com o [Docker Engine](https://docs.docker.com/engine/install/) e o Compose v2.24.4 ou mais recente (incluído no Docker Desktop)
- Cerca de 2 GB de RAM e 5 GB de disco para executá-lo, e mais dos dois enquanto as imagens são compiladas
- Acesso HTTPS de saída. A leitura e a busca da Bíblia usam a API da ChurchApps
- Para um site público: um nome de domínio apontando para a máquina, com as portas 80 e 443 acessíveis

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

Omita `--domain` para executar em `http://localhost`. O instalador cria uma pasta `b1church`, grava um `.env`, compila as imagens da API, do B1 Admin e do B1App a partir do código-fonte no GitHub, e espera até que a API informe que está saudável. Execute-o em um diretório que ainda não tenha uma pasta `b1church`. A API cria seus arquivos de banco de dados e suas chaves privadas na primeira inicialização.

Assim que uma versão SQLite correspondente for publicada, você pode instalar imagens pré-compiladas em vez de compilá-las, adicionando `--version X.Y.Z`. As imagens `stable` antigas pertencem à versão anterior com MySQL e não funcionam com este instalador.

Quando terminar:

1. Abra **https://church.example.org/admin** (ou http://localhost/admin) e clique em **Registrar**.
2. Siga as instruções no aplicativo para criar sua primeira igreja. Você é o proprietário dessa igreja. O site e o portal de membros dela ficam no ar em **https://church.example.org/** assim que ela existir.
3. Se você precisar das ferramentas de **Administração do servidor**, [conceda a si mesmo acesso ao servidor](#grant-server-admin-access).

:::warning
Até você configurar o [e-mail](#configuration), qualquer pessoa que consiga acessar o site pode se cadastrar com qualquer endereço, porque o servidor não consegue enviar uma mensagem para verificá-lo. Mantenha um servidor novo atrás de um firewall enquanto configura o e-mail e o acesso.
:::

Tudo roda atrás de um único domínio:

| Caminho | Serviço |
|---------|---------|
| `/` | B1App — site da igreja e portal de membros |
| `/admin` | B1Admin — painel da equipe |
| `/api` | API, arquivos enviados e o websocket de atualizações ao vivo |

O HTTPS é automático: o proxy [Caddy](https://caddyserver.com/) incluído obtém e renova um certificado Let's Encrypt para o domínio no `.env`. Somente as portas 80 e 443 ficam expostas. Uma instalação em `localhost` aceita conexões apenas da mesma máquina.

### Conceder acesso de administrador do servidor {#grant-server-admin-access}

O cadastro nunca torna ninguém administrador do servidor, nem mesmo a primeira conta. Conceda o acesso pela máquina que executa o Docker, usando o ID de usuário e o endereço de e-mail da pessoa. Primeiro liste as contas para encontrar o ID e confirme diretamente com a pessoa que a conta é dela:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

Em seguida, conceda o acesso:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

Peça para a pessoa sair e entrar novamente. A página **Administração do servidor** aparecerá para ela.

## O comando `b1`

O instalador deixa um script `deploy/b1` ao lado do `docker-compose.yml`. É a única coisa de que você precisa no dia a dia:

| Comando | O que faz |
|---------|-----------|
| `./deploy/b1 upgrade` | Faz um backup, compila o código-fonte mais recente (ou baixa a versão configurada), reinicia e verifica se a API está saudável |
| `./deploy/b1 upgrade X.Y.Z` | Igual, para uma versão publicada específica. Não se aplica a instalações compiladas a partir do código-fonte |
| `./deploy/b1 backup` | Salva os bancos de dados, os arquivos enviados, as chaves e o `.env` em `backups/<timestamp>-<id>/`. A API para brevemente |
| `./deploy/b1 restore backups/<timestamp>-<id>` | Substitui todos os dados, arquivos, chaves e configurações atuais por um backup |
| `./deploy/b1 rollback` | Restaura o backup mais recente, incluindo a versão em que ele foi feito |
| `./deploy/b1 status` | Versão instalada e saúde dos contêineres |
| `./deploy/b1 logs api` | Acompanha os logs de um serviço |

As versões publicadas são um único pacote versionado, então as três imagens sempre coincidem. As notas de cada versão ficam em [versões do B1Admin](https://github.com/ChurchApps/B1Admin/releases).

## Configuração {#configuration}

Todas as configurações ficam no `.env`, ao lado do `docker-compose.yml`. O instalador preenche as obrigatórias:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # what Caddy serves; http://localhost for a local install
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # how browsers and emails reach the site

# Email — strongly recommended; without it members can't reset their own passwords
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

Depois de editar o `.env`, aplique-o com `docker compose up -d --no-build`. Os aplicativos web descobrem qual API usar pelo endereço no navegador, então mudar o domínio exige apenas atualizar `SITE_ADDRESS` e `PUBLIC_URL` e reiniciar — sem recompilar.

:::warning
A API guarda suas chaves de login e de criptografia no volume `api-keys`, não no `.env`. A chave de criptografia protege as credenciais armazenadas dos gateways de pagamento e do armazenamento, e nada consegue lê-las se ela for perdida. O `./deploy/b1 backup` inclui as chaves e o seu `.env`, então trate todo backup como um segredo.
:::

### Passando a usar um domínio depois

Se você instalou em `localhost` e depois quer torná-lo público: aponte o DNS para a máquina, defina `DOMAIN`, `SITE_ADDRESS` (o domínio puro), `PUBLIC_URL` (`https://` + domínio) e `B1_BIND_ADDRESS=0.0.0.0` no `.env`, depois execute `docker compose up -d --no-build`. O Caddy busca um certificado na primeira requisição.

## E-mail, doações, multi-site e integrações

Estes usam as mesmas variáveis de ambiente de uma instalação no Railway, definidas no `.env` em vez do painel do Railway:

- **[E-mail / SMTP](./railway-template.md#1-email-highly-recommended)** — guias de provedores para Resend, Brevo e Gmail
- **[Multi-site](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** — igrejas ilimitadas por instância. `/` serve a igreja cujo slug é `DEFAULT_CHURCH_SLUG` (a primeira igreja é `church`); aponte domínios extras para a máquina e mapeie-os em **Configurações → Domínios** no B1Admin
- **[Doações online](./railway-template.md#4-online-giving-stripe--paypal)** — configuradas por igreja na interface administrativa
- **[Integrações opcionais](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. As buscas na Bíblia não precisam de chave; o servidor as lê da API da ChurchApps
- **[Notificações push](#push-notifications)** — `WEB_PUSH_*`; o instalador deixa estes em branco, então o push fica desligado até você adicioná-los

Convites e outros e-mails enviados pela igreja são ativados automaticamente em uma instância auto-hospedada (o serviço hospedado os submete a uma análise manual para proteger a reputação do remetente).

## Notificações push {#push-notifications}

O push para navegador e web móvel fica desligado até que o servidor tenha um par de chaves VAPID. O instalador não cria esse par. Até você adicioná-lo, a página de Notificações do aplicativo web móvel informa que o push não está ativado para o site.

1. Gere um par de chaves. Isso só precisa do Docker:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. Adicione os dois valores ao `.env`. `WEB_PUSH_SUBJECT` é opcional e é o endereço de contato que os serviços de push veem:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. Aplique:

   ```bash
   docker compose up -d --no-build
   ```

4. Para confirmar, abra **Administração do servidor → Saúde do servidor** no B1Admin (isto exige [acesso de administrador do servidor](#grant-server-admin-access)). As duas chaves do Web Push devem aparecer como configuradas. Os membros podem então ativar as notificações pelo aplicativo web móvel.

:::warning
Mantenha as mesmas chaves depois que os membros se cadastrarem. Trocá-las invalida todas as assinaturas existentes, e cada dispositivo precisa se registrar de novo.
:::

## Dados, backups e armazenamento de arquivos {#data-backups-and-file-storage}

Quatro volumes nomeados do Docker guardam todo o estado:

| Volume | Conteúdo |
|--------|----------|
| `b1church_api-data` | O banco de dados compartilhado, um arquivo de banco de dados por igreja e os instantâneos locais |
| `b1church_api-keys` | Chaves de login e de criptografia geradas |
| `b1church_api-content` | Arquivos enviados — fotos, documentos, imagens do site |
| `b1church_caddy-data` | Certificados TLS |

`./deploy/b1 backup` grava uma cópia consistente dos três primeiros mais o `.env` em uma nova pasta em `backups/`, com somas de verificação. A API para por um momento enquanto ele roda. Agende-o com o cron:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

Copie as pastas de backup para fora da máquina, e criptografe-as antes. Elas contêm os dados dos seus membros e as chaves que destravam as credenciais armazenadas. Os backups antigos não são removidos automaticamente, então exclua os que você não precisa mais.

Os arquivos enviados ficam sempre no volume `api-content`, então certifique-se de que o disco tenha espaço para a sua mídia.

:::warning
Nunca execute `docker compose down -v` em uma instalação em uso. O `-v` apaga os volumes e tudo o que está neles.
:::

### Restaurar em uma nova máquina {#restoring-on-a-new-machine}

Copie a pasta de implantação e o backup para a nova máquina, compile ou baixe a mesma versão das imagens e execute `./deploy/b1 restore backups/<timestamp>-<id>` com o mesmo nome de projeto do Compose. O Caddy solicita os próprios certificados. Depois, verifique se você consegue entrar, escolher sua igreja e abrir um arquivo enviado. Restaure apenas backups em que você confia.

## Atualizando

```bash
./deploy/b1 upgrade
```

Na ordem: faz um backup, compila ou baixa as novas imagens, reinicia os contêineres e espera a verificação de saúde. Se algo falhar, ele para e orienta a executar `./deploy/b1 rollback`, que restaura esse backup. Tudo o que foi inserido depois do backup se perde ao reverter.

A API atualiza os próprios arquivos de banco de dados. O banco de dados compartilhado é atualizado quando a API inicia, e o arquivo de cada igreja é atualizado antes de essa igreja ser atendida. Não há nenhum comando de banco de dados separado para executar.

Se você compilar a partir do código-fonte, uma reversão usa as imagens que estão atualmente na máquina. Anote quais versões do código-fonte você estava executando para poder recompilá-las caso precise voltar.

## Se você instalou a versão com MySQL {#mysql-installations}

Instalações feitas antes de 16 de dezembro de 2026 mantêm seus dados no MySQL. A versão atual não consegue lê-los, e não há conversão automática.

- Mantenha sua pasta existente, os volumes do Docker e os backups como estão. Não substitua o `docker-compose.yml` nem a pasta `deploy` pelos arquivos atuais.
- Se você fizer isso, o novo comando `b1` para com "Legacy MySQL installation detected" e não altera nada.
- Para testar a versão SQLite, instale-a em outra máquina como um servidor novo e vazio.

## Compilar a partir do código-fonte local {#building-from-source}

Para compilar a partir das suas próprias cópias em vez do GitHub, clone o B1Admin, a Api e o B1App lado a lado e execute isto a partir da pasta do B1Admin:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

Depois, adicione `API_CONTEXT` e `B1APP_CONTEXT` ao `.env` gerado para que as atualizações seguintes usem as mesmas pastas. Cada um também pode ser uma referência do git. Para executar apenas a API, veja [Execute a API no seu próprio servidor](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md).

## Solução de problemas

| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| O contêiner `api` reinicia em loop | uma atualização de banco de dados que falhou, arquivos de chave ausentes ou configurações antigas de banco de dados no ambiente | `./deploy/b1 logs api` mostra a causa. Mantenha os arquivos originais e seus backups antes de alterar qualquer coisa |
| `api` registra "does not match the persistent key" | `JWT_SECRET` ou `ENCRYPTION_KEY` foi adicionada ao ambiente com um valor diferente | remova a configuração; a API usa as chaves que ela gerou |
| O navegador mostra aviso de certificado | DNS ainda não aponta para cá, ou portas 80/443 bloqueadas | corrija o DNS / o firewall; o Caddy tenta de novo sozinho |
| `/` mostra um painel em vez do site | nenhuma igreja ainda, ou `DEFAULT_CHURCH_SLUG` não corresponde | crie a igreja, ou defina o slug em **Configurações → Igreja** |
| "Verifique seu e-mail", mas nenhum e-mail chega | `MAIL_SYSTEM=SMTP` com credenciais erradas | corrija as credenciais, ou remova `MAIL_SYSTEM` para desativar o e-mail |
| O aplicativo web móvel diz que as notificações push não estão ativadas | sem chaves VAPID no servidor | adicione-as como descrito em [Notificações push](#push-notifications) |
| Chat / recursos ao vivo silenciosos | websocket bloqueado por outro proxy na frente | o socket fica em `/api/` na mesma porta; permita os cabeçalhos `Upgrade` |
| `install` recusa: "Existing SQLite data" | uma instalação anterior deixou seu volume de dados para trás | recoloque o `.env` correspondente e use `./deploy/b1 upgrade`, ou escolha um novo nome de projeto |
| `b1` recusa: "Legacy MySQL installation detected" | a pasta ou o projeto pertence a uma instalação com MySQL | veja [Se você instalou a versão com MySQL](#mysql-installations) |
| A leitura ou a busca da Bíblia falha | o servidor não consegue acessar `api.churchapps.org` | permita HTTPS de saída |

Ainda com problemas? Abra uma issue em [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) com a saída de `./deploy/b1 logs`.

## Artigos relacionados

- **[Auto-hospedagem no Railway](./railway-template.md)** — os guias compartilhados de e-mail, domínio, multi-site e doações
- **[Configuração inicial](../../getting-started/initial-setup.md)** — primeiros passos depois que sua igreja é criada
- **[Configuração local da API](../api/local-setup.md)** — executando a stack diretamente para desenvolvimento
