---
title: "Como Fazer Login no B1 Church Checkin"
sidebar_label: "Login"
description: "Entre no aplicativo de quiosque B1 Church Checkin com sua conta ChurchApps, insira um código de dois fatores se necessário, escolha sua igreja e entenda o login automático no tablet de check-in."
---

# Login

<div class="article-intro">

Antes que o quiosque possa ser usado para o check-in, você precisa entrar com uma conta ChurchApps que tenha acesso à sua igreja. Esta página aborda o processo de primeiro login, os códigos de dois fatores, a seleção de igreja, o comportamento do login automático e o link da política de privacidade.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Instale o B1 Church Checkin no seu tablet iPad ou Android (veja [Primeiros Passos](./index.md))
- Tenha em mãos o e-mail e a senha da sua conta ChurchApps
- A conta precisa da permissão **Checkin** (ou **Editar Presença**) na sua igreja. Um administrador a adiciona no B1 Admin em **Configurações > Funções** -- veja [Contas de quiosque de check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Primeiro Login

1. Abra o aplicativo B1 Church Checkin. Após a tela de apresentação, você verá o cartão de login **Bem-vindo de volta** com o logotipo do B1 Church Checkin.
2. Digite o seu **endereço de e-mail** no campo **E-mail**.
3. Digite a sua **senha** no campo **Senha**. Toque no ícone de olho para mostrar ou ocultar o que você digitou.
4. Toque em **Entrar**.

O aplicativo valida as suas credenciais e faz o seu login. Se um campo estiver vazio ou o e-mail não for válido, o campo mostra uma mensagem como **Por favor, informe seu endereço de e-mail**. Se o e-mail ou a senha estiverem incorretos, um aviso **Falha no login.** aparece e o cartão treme.

### Códigos de dois fatores

Se a conta tiver a [verificação em duas etapas](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) ativada, o cartão muda para **Digite o código de 6 dígitos do seu aplicativo autenticador, ou um dos seus códigos de backup.** Digite o código no campo **Código ou código de backup** e toque em **Entrar** novamente. Um código errado mostra **Esse código não funcionou. Tente novamente.**; toque em **Voltar** para retornar aos campos de e-mail e senha.

Você só precisa do código neste primeiro login; depois disso, o quiosque permanece conectado.

:::info
É o mesmo e-mail e senha que você usa no B1 Admin ou em qualquer outro produto ChurchApps. Você não precisa de uma conta separada para o quiosque de check-in, embora muitas igrejas criem uma conta dedicada ao quiosque com apenas a permissão **Checkin**.
:::

### Política de privacidade

Abaixo do botão **Entrar**, o cartão diz **Ao fazer login, confirmo que li a política de privacidade**. Toque em **política de privacidade** para abrir a política de privacidade da ChurchApps dentro do aplicativo; toque na seta de voltar para retornar à tela de login. O número da versão do aplicativo aparece abaixo do cartão.

## Selecionando Sua Igreja {#selecting-your-church}

Após um login bem-sucedido, a tela **Selecione uma igreja** lista as igrejas em que a sua conta tem a permissão **Checkin** ou **Editar Presença**. As igrejas em que você tem apenas outras permissões ficam de fora. Cada igreja é exibida com o seu nome e logotipo (se um tiver sido configurado no B1 Admin).

- Se a sua conta estiver vinculada a **apenas uma igreja**, você ainda verá a tela de seleção. Toque na sua igreja para continuar.
- Se a sua conta estiver vinculada a **várias igrejas**, toque na igreja que este quiosque deve atender. Com mais de oito igrejas, uma caixa **Pesquisar** aparece acima da lista para filtrar pelo nome.
- Se **nenhuma igreja** se qualificar, a tela mostra **Sem acesso ao check-in** -- *Sua conta precisa da permissão de Check-in para executar este quiosque. Peça ao administrador da sua igreja para adicioná-la a uma das suas funções.* Toque em **Sair**, peça que a permissão seja adicionada e entre novamente.

Depois que você seleciona uma igreja, o aplicativo carrega o logotipo e as configurações de aparência dessa igreja. Se este tablet ainda não tiver PIN do quiosque, a tela **Definir PIN de administrador** pede que você crie um PIN de 4 a 6 dígitos (veja [Protegendo o quiosque com um PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Depois, o aplicativo abre a [tela de cultos](../check-in/selecting-service.md). O logotipo da sua igreja aparece no cabeçalho de todas as telas seguintes; veja [Tela do Quiosque, Tela de Espera e Idioma](./kiosk-display.md).

Se o carregamento da igreja falhar, aparece a mensagem **Não foi possível carregar os cultos.**; verifique a conexão e toque na igreja novamente.

## Login automático em acessos posteriores

Após o primeiro login bem-sucedido, o aplicativo mantém um token de acesso seguro e a sua igreja selecionada no tablet. Ele não armazena a sua senha. Nos próximos acessos, a tela de apresentação mostra o andamento -- **Verificando atualizações...**, **Entrando...**, **Carregando dados da igreja...** -- e depois:

- Faz o login novamente com o token salvo.
- Restaura a igreja salva e leva você diretamente à **tela de cultos** (ou primeiro à **Definir PIN de administrador**, se o tablet não tiver PIN).
- Volta para a tela de **seleção de igreja** se você já tiver entrado antes, mas nunca tiver escolhido uma igreja.
- Volta para a **tela de login** se o acesso salvo não for mais válido ou se o tablet não tiver conexão. Quando a conexão voltar, fechar e reabrir o aplicativo normalmente faz o login sem que você precise digitar nada novamente.

Um tablet [registrado como estação gerenciada](./admin-settings.md#registering-a-managed-station) entra com o registro da estação em vez de uma conta da equipe. Se a estação tiver sido revogada no B1 Admin, o aplicativo abre na tela de login; entre com uma conta da equipe e registre o tablet de novo se ele deve continuar funcionando como estação.

:::tip
Como o quiosque entra automaticamente, você só precisa digitar as credenciais uma vez durante a configuração inicial. Depois disso, o tablet pode ser ligado e já estará pronto para uso.
:::

## Usando o seu próprio servidor B1 {#using-your-own-b1-server}

Pule esta seção, a menos que a sua igreja [mantenha o próprio servidor B1](../../developer/deployment/docker.md). O aplicativo se conecta aos servidores padrão da ChurchApps, a menos que você altere isso.

1. Na tela de login, toque em **Servidor** abaixo do cartão de login. Em um tablet que já esteja conectado, abra as [Configurações de administrador](./admin-settings.md) e toque em **Servidor**.
2. Digite o seu **Endereço do servidor**, como `https://church.example.org/api`. Ele precisa ser um endereço `https://` com um certificado em que o tablet confie. Você pode omitir `https://`; e, se digitar apenas o endereço do seu site, o aplicativo também tenta com `/api` no final.
3. Toque em **Conectar**. O aplicativo verifica se um servidor B1 responde nesse endereço.
4. Se o tablet estava conectado ou ainda tinha um PIN, uma janela **Trocar servidores?** avisa que *Esta estação vai desconectar e apagar o PIN e as listas de espera.* Toque em **Trocar servidor** para continuar.
5. Entre com uma conta do seu próprio servidor.

O endereço em uso aparece ao lado de **Servidor** na tela de login. Para voltar, abra a mesma tela e toque em **Usar o servidor padrão**.

| Mensagem | O que fazer |
|---|---|
| **Informe um endereço seguro, como https://church.example.org/api** | O endereço não é válido ou começa com `http://`. |
| **Não foi possível acessar esse endereço. Verifique a grafia e se o servidor está em execução.** | Nada respondeu. Verifique o endereço, o servidor e o Wi-Fi do tablet. |
| **Esse endereço respondeu, mas não é um servidor B1.** | Um site respondeu, mas não a API do B1. Inclua o caminho da API, geralmente `/api`. |

:::info
- O [QR code de registro de visitantes](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) não é exibido em um tablet que usa o próprio endereço de servidor, porque o aplicativo não conhece o endereço do seu site de membros. Os voluntários ainda podem [adicionar visitantes](../check-in/adding-guests.md) no quiosque.
- Se você não vir **Servidor**, atualize o B1 Church Checkin na loja de aplicativos.
:::

## Configurações de Administrador

As Configurações de administrador ficam ocultas atrás do logotipo do cabeçalho: toque no **logotipo da igreja sete vezes** em sequência rápida e digite o PIN do quiosque, se houver um. A partir dali você pode escolher o modo da estação (Autoatendimento, Check-in assistido ou Check-out), alterar o culto ou a impressora, executar o diagnóstico da estação, trocar o PIN, escolher a câmera do escâner, iniciar pelo leitor, registrar o tablet como estação gerenciada, alterar o servidor ou sair. Veja [Configurações de Administrador e PIN do Quiosque](./admin-settings.md) para todas as opções.

:::warning
Sair apaga o acesso salvo, a igreja selecionada e o PIN do quiosque. Você precisará digitar novamente o seu e-mail e senha para usar o quiosque. Saia somente quando precisar trocar de conta ou reconfigurar o quiosque.
:::

## Próximos Passos

Depois de fazer login, [configure uma impressora](./printer-setup.md), [defina um PIN do quiosque](./admin-settings.md#protecting-the-kiosk-with-a-pin) ou vá direto para o [fluxo de check-in](../check-in/index.md).

## Artigos Relacionados

- [Configurações de Administrador e PIN do Quiosque](./admin-settings.md)
- [Contas de quiosque de check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Solução de problemas e comportamento offline](./troubleshooting.md)
