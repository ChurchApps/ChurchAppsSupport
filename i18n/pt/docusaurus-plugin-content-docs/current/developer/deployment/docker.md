---
title: "Auto-hospedagem com Docker"
description: "Instale e gerencie o B1Admin, o portal de membros e a API no seu próprio servidor Linux."
---

# Auto-hospedagem com Docker

Execute o B1Admin, o portal de membros e a API em um computador Linux que você gerencia, como um servidor doméstico, um servidor de escritório ou um VPS. O instalador configura o Docker, os aplicativos, o HTTPS automático e os backups noturnos. A pilha usa SQLite e não precisa de um servidor de banco de dados separado.

## Instalação {#install}

O caminho de instalação simples oferece suporte a **Omarchy** e **Ubuntu 24.04**. Abra um terminal no servidor e execute:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

O instalador detecta o sistema operacional e instala o Docker e os serviços do ChurchApps. Em qualquer outro sistema Linux, executá-lo com `sudo` para com **Automatic setup supports Omarchy and Ubuntu.** Nesses sistemas, instale você mesmo o Docker Engine com Compose v2.24.4 ou mais recente e siga as etapas manuais no [guia do B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md). Ele coloca a instalação em `/opt/b1church`. As portas 80 e 443 ficam abertas em todas as interfaces IPv4 por padrão. Use seu firewall para controlar quais dispositivos podem acessar o servidor.

Quando a instalação terminar, ela exibe um link de configuração privado. Abra esse link em um navegador no mesmo computador onde você executou o instalador e faça o cadastro em até 30 minutos. A primeira conta criada por meio desse link se torna a administradora do servidor. Mantenha o link completo em sigilo, incluindo tudo depois do `#`. Se o link expirar antes do cadastro, execute `sudo b1 setup-link` no servidor para criar outro.

Você pode se cadastrar com um endereço de e-mail como `alex@gmail.com` sem configurar um servidor de e-mail. O endereço é usado como nome de login. Sem e-mails de saída, os e-mails de redefinição de senha, os convites e a verificação de endereço ficam indisponíveis. Os alertas no aplicativo continuam funcionando. Configure seu próprio serviço SMTP depois, se precisar de entrega de e-mails.

O instalador precisa de acesso à internet de saída para baixar a versão e as imagens do Docker. A leitura e a busca da Bíblia usam a API da ChurchApps. Não é necessário uma chave de API nem uma conta para instalar.

### Conceder acesso de administrador do servidor {#grant-server-admin-access}

Se você se cadastrou pela página de cadastro comum, criar uma igreja não lhe dá acesso ao servidor. Para conceder acesso total a todas as igrejas, confirme o ID da conta e o endereço de login na página de Perfil do administrador pretendido. Substitua os dois marcadores no comando abaixo e peça que o administrador entre novamente.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## Usar um domínio {#use-a-domain}

Você já pode começar a usar o servidor na sua rede local. Para acesso pela internet, atribua a ele um endereço IP público estável, crie um registro DNS **A** como `church.example.org` apontando para esse endereço e permita as portas TCP 80 e 443 no seu roteador e firewall. Adicione um registro AAAA somente se o IPv6 estiver configurado e acessível. O serviço Caddy incluído obtém e renova certificados HTTPS automaticamente assim que o DNS aponta para o servidor e as portas estão acessíveis.

**Para uma nova instalação**, substitua o domínio de exemplo e use este comando em vez do comando de instalação básico.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**Para uma instalação existente**, edite as entradas a seguir em `/opt/b1church/.env`. Mantenha o arquivo privado, pois ele contém segredos.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

Execute `sudo docker compose up -d --no-build` em `/opt/b1church` para aplicar as alterações. Verifique o certificado e entre em `https://church.example.org/admin/` a partir de outro dispositivo.

## Notificações push {#push-notifications}

Para ativar o push na web, gere um par de chaves VAPID no servidor.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

Salve as duas chaves nas configurações do Web Push e mantenha a chave privada em sigilo. Os clientes devem usar a chave pública correspondente. Outras integrações, como SMTP, Pexels, YouTube, Vimeo e reCAPTCHA, são opcionais. Use HTTPS ou localhost ao informar credenciais.

## Dados, backups e armazenamento de arquivos {#data-backups-and-file-storage}

A instalação mantém os dados da aplicação, os arquivos enviados, os segredos e os backups em volumes do Docker e no diretório privado da instalação. O comando `sudo b1 backup` cria um instantâneo com somas de verificação contendo os bancos de dados, os arquivos, as chaves e as configurações. Mantenha uma cópia criptografada fora do servidor. Veja o [guia do B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) para instruções de backup e restauração.

## Gerenciar o servidor {#manage-the-server}

No seu próprio site do B1Admin, abra **Administração do servidor → Gerenciamento do host** para verificar o status, configurar integrações, agendar ou fazer backups, restaurar um instantâneo, atualizar ou reverter. Se o Admin desconectar durante a manutenção, reconecte-se e verifique o status antes de tentar de novo. Restaurar ou reverter descarta as alterações feitas após o instantâneo.

Você também pode executar estes comandos em um terminal no servidor.

| Tarefa | Comando |
| --- | --- |
| Verificar a saúde, o espaço em disco e os backups | `sudo b1 doctor` |
| Verificar a versão e os serviços em execução | `sudo b1 status` |
| Atualizar para a versão estável atual | `sudo b1 update` |
| Reiniciar os serviços | `sudo b1 restart` |
| Redefinir uma senha localmente | `sudo b1 reset-password` |
| Criar um novo link de configuração antes de alguém se cadastrar | `sudo b1 setup-link` |
| Criar um backup | `sudo b1 backup` |
| Reverter para o instantâneo mais recente | `sudo b1 rollback` |
| Restaurar um backup | `sudo b1 restore` |
| Desinstalar o ChurchApps e manter seus dados | `sudo b1 uninstall` |

Uma atualização faz um backup antes. Por padrão, os backups noturnos são executados às 3h, no horário do servidor. Verifique o status deles com `sudo b1 doctor`. Para uma segunda cópia, monte um disco criptografado e crie um diretório privado pertencente ao root com permissões `700`. Execute `sudo b1 backup-target /mnt/backup/churchapps` usando o caminho do seu diretório e depois `sudo b1 backup`. O destino é responsável pela criptografia.

A desinstalação pergunta `Continue with uninstall? [y/N]`. Pressione Enter para cancelar ou digite `y` ou `yes` para continuar. Ela para o ChurchApps e remove seus contêineres e serviços do sistema. Seus dados, arquivos enviados, configurações e backups são preservados.

### Restaurar em um novo servidor {#restore-on-a-new-server}

Monte um backup confiável em um servidor novo, com o armazenamento do Docker vazio. Substitua o caminho de exemplo pelo diretório do instantâneo. Use somente backups em que você confia, pois eles incluem arquivos executáveis e credenciais.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

Aplique novamente qualquer agendamento de backup personalizado ou destino externo. Verifique o login e os arquivos enviados antes de direcionar o tráfego para o novo servidor.

## Instalações existentes {#mysql-installations}

As **instalações com MySQL** exigem uma migração separada. O instalador atual não converte bancos de dados MySQL. Mantenha intactos a implantação antiga, os volumes e os backups.

Para uma **instalação SQLite padrão anterior** em `/opt/b1church`, faça um backup independente antes de migrar. Sobreposições personalizadas do Compose exigem um plano separado.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## Sites opcionais de check-in e transferência {#optional-clients}

Uma compilação a partir do código-fonte também pode executar o quiosque web B1Checkin e a ferramenta de importação/exportação B1Transfer como sites próprios no mesmo servidor. Adicione `--checkin`, `--transfer` ou ambos ao comando de instalação. Essas opções mudam a instalação para uma compilação a partir do código-fonte, que precisa de mais tempo e memória (o instalador avisa abaixo sobre cerca de 6 GB de RAM) e não pode ser combinada com `--version`.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| Opção | Endereço local | Com `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

Crie registros DNS para cada subdomínio que você ativar, apontando para o mesmo servidor. O instalador exibe o endereço de cada site ao terminar. No B1Admin, **Configurações** exibe então links de **Importação/Exportação** e **B1Checkin** para os sites ativados. Cada site tem seu próprio login; os links não carregam sua sessão do B1Admin. Todos os dados permanecem nos volumes da API existentes. Para adicionar os sites a uma instalação existente, veja as [instruções dos clientes opcionais](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md).

O B1Transfer também pode ser compilado e hospedado por conta própria com qualquer API do ChurchApps. Veja [Hospedar o B1Transfer por conta própria](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md).

O aplicativo B1 Church Checkin das lojas de aplicativos também pode usar o seu servidor, sem um build separado. Informe o seu endereço de API, como `https://church.example.org/api`, no tablet. Veja [Usando o seu próprio servidor B1](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server). Os relatórios de falha do aplicativo continuam indo para a ChurchApps, e as atualizações continuam vindo das lojas de aplicativos e da ChurchApps; então use o site `--checkin` ou o seu próprio build se uma estação precisar contatar somente a sua rede.

## API do Lessons.church {#lessons-api}

O instalador não inclui o Lessons.church. Para executar sua própria LessonsApi, compile a imagem do Docker a partir do [repositório LessonsApi](https://github.com/ChurchApps/LessonsApi) e forneça a ela os mesmos arquivos de chave `jwt` e `encryption` que sua API do ChurchApps usa, para que os logins funcionem nas duas. Ela armazena seu banco de dados SQLite e os arquivos enviados em um único volume persistente `/data`, criando um banco de dados vazio na primeira inicialização e atualizando-o nas inicializações seguintes. Execute um contêiner por banco de dados, pare-o antes de copiar o volume para um backup e defina `CONTENT_ROOT` como o endereço HTTPS público do caminho `/content` quando ele estiver atrás de um proxy reverso. A imagem não tem dados de currículo nem das Escrituras; envie arquivos de vídeo prontos para reprodução. Veja o README do repositório para os comandos.

## Compilar a partir do código-fonte local {#building-from-source}

Para compilações de desenvolvimento, veja o [guia do operador do B1Admin](https://github.com/ChurchApps/B1Admin/blob/main/README.md) e as [instruções dos clientes opcionais](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md). Registre as revisões do código-fonte que você compilar para poder recriar as imagens durante a recuperação.

## Solução de problemas

- Se o instalador informar que as portas estão ocupadas, use `sudo ss -ltnp` para identificar o serviço nas portas 80 ou 443.
- Se o HTTPS não iniciar, confirme que o registro DNS aponta para o servidor e que as portas TCP 80 e 443 conseguem alcançá-lo. Verifique os logs com `sudo b1 logs caddy`.
- Verifique o status dos serviços e dos backups com `sudo b1 doctor` e veja os logs recentes com `sudo b1 logs`.
- Se uma atualização falhar, examine `sudo b1 status`. Se necessário, restaure o instantâneo mais recente com `sudo b1 rollback`.
