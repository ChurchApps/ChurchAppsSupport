---
title: "Configuração de Ofertas Online"
description: "Conecte Stripe, Kingdom Funding, Paystack ou PawaPay ao B1 Admin para que os membros possam ofertar online pelo seu site B1.church e as contribuições sejam sincronizadas com seus registros."
---

# Configuração de Ofertas Online

<div class="article-intro">

O B1 Admin integra-se com **Stripe**, **Kingdom Funding**, **Paystack** (para igrejas na África) e **PawaPay** (dinheiro móvel na África) para que seus membros possam ofertar online pelo seu site B1.church. Depois de configurado, as doações online aparecem automaticamente nos seus registros de doações, junto com as contribuições lançadas manualmente, mantendo tudo em um único sistema.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure seus [fundos de doação](funds.md) para que os doadores possam destinar suas ofertas
- Crie uma conta no Stripe em [stripe.com](https://stripe.com) e ative-a (tire-a do modo de teste)
- Tenha em mãos as suas credenciais de login do B1 Admin

</div>

## Configurando o Stripe

1. Crie uma conta em [stripe.com](https://stripe.com), caso ainda não tenha uma. Certifique-se de **ativar sua conta** e de tirá-la do modo de teste.
2. No Stripe, acesse **Desenvolvedores > Chaves de API**.
3. Copie a sua **Chave Publicável**.
4. Faça login no [B1 Admin](https://admin.b1.church/).
5. Acesse **Configurações** e abra a seção **Ofertas**.
6. Clique em **Editar** na seção **Ofertas**.
7. Defina o **Provedor** como **Stripe**.
8. Cole a sua Chave Publicável no campo **Chave Pública**.
9. Volte ao Stripe e revele a sua **Chave Secreta** (ela só pode ser visualizada uma vez, por isso guarde uma cópia de segurança).
10. Cole a Chave Secreta no campo **Chave Secreta** e clique em **Salvar**.

:::warning
A sua Chave Secreta do Stripe só é mostrada uma vez. Copie-a para um local seguro antes de sair do painel do Stripe. Se você perdê-la, será necessário gerar uma nova chave.
:::

:::info
Todas as pessoas que podem editar as configurações da sua igreja recebem um e-mail quando a doação online é configurada ou quando a conta muda. Veja [E-mail quando as configurações de doação forem alteradas](giving-settings.md#change-alerts).
:::

## Escolhendo a Sua Moeda {#choosing-your-currency}

Depois de selecionar o Stripe como provedor, aparece uma lista suspensa **Moeda** ao lado das suas chaves de API. Escolha a moeda que corresponde à moeda de liquidação da sua conta no Stripe, para que as doações sejam cobradas corretamente.

Se você ainda não salvou uma moeda, a lista começa na moeda do país da sua igreja informada no cadastro, em vez de dólares americanos. Confirme que ela corresponde à sua conta no Stripe antes de salvar.

Se a sua igreja não recebe ofertas online, deixe o **Provedor** em **Nenhum**, mas ainda assim escolha uma **Moeda** -- a lista inclui então todas as moedas, com a observação "A moeda em que sua igreja registra as ofertas." As contribuições lançadas manualmente em lotes são registradas nessa moeda, e os totais de ofertas são exibidos nela.

As moedas suportadas incluem USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL e PHP. Você pode confirmar ou alterar a moeda padrão da sua conta no [Painel do Stripe](https://dashboard.stripe.com/settings/currencies).

:::info
A moeda selecionada aqui é usada para doações únicas, assinaturas recorrentes, cálculos de taxas e relatórios de doações. Se você trocar de moeda depois, apenas as novas doações e assinaturas usarão a nova moeda -- as ofertas recorrentes existentes continuam na moeda em que foram criadas.
:::

:::warning
Certifique-se de que a sua conta no Stripe está configurada para aceitar a moeda escolhida. Se a sua conta no Stripe não suportar a moeda selecionada, as doações falharão no checkout.
:::

## Apple Pay e Google Pay

Igrejas que usam o Stripe recebem automaticamente os botões Apple Pay e Google Pay na página pública de ofertas. Os botões aparecem acima dos campos do cartão, nas ofertas únicas, assim que o doador escolher um fundo e um valor, e somente quando o navegador ou o dispositivo do doador tiver uma carteira configurada. As ofertas recorrentes continuam usando os campos de cartão ou conta bancária.

O Google Pay não exige nenhuma configuração. O Apple Pay exige que o domínio da sua página de ofertas esteja registrado no Stripe; o B1 faz esse registro na primeira vez que a página de ofertas é carregada no seu domínio. Se o botão Apple Pay não aparecer em um iPhone, verifique em **Configurações > Domínios de métodos de pagamento** no Painel do Stripe e confirme se o seu subdomínio `seusubdominio.b1.church` (ou o domínio personalizado) está listado e verificado.

## Ofertas Anônimas

Doadores na página pública de ofertas podem marcar **Ofertar anonimamente**. Uma oferta anônima é registrada sem nenhum doador vinculado, ainda vai para o fundo escolhido pelo doador e aparece como **Anônimo** nos seus lotes e relatórios. O e-mail do doador continua obrigatório para que o recibo possa ser enviado, mas nenhum registro de pessoa é criado. Ofertas anônimas são somente únicas e não aparecem em nenhum extrato de ofertas.

## Ofertas Recorrentes Não Pagas {#failed-recurring-gifts}

Quando uma oferta recorrente no Stripe ou no Kingdom Funding não é paga (por exemplo, por um cartão vencido ou recusado), a cobrança com falha aparece em **Doações > Ofertas Não Concluídas**, com o doador, o valor, a data e o motivo informado pelo gateway. Clique em **Tentar novamente** para tentar a cobrança outra vez, depois que o doador tiver atualizado a forma de pagamento.

O B1 também envia um e-mail ao doador quando a cobrança falha, e de novo três e sete dias depois, caso o pagamento ainda não tenha sido concluído, com um link para atualizar a forma de pagamento no B1.church. Veja [Ofertas Não Pagas](failed-gifts.md) para a página, os e-mails e o painel **Eventos com falha** na página de Lotes.

:::info
Se a sua igreja configurou o Stripe antes deste recurso existir, acesse **Configurações** > **Ofertas**, clique em editar e clique em **Salvar** uma vez. Isso atualiza o webhook do Stripe para que as cobranças com falha sejam informadas ao B1. No Kingdom Funding, verifique se o webhook no painel de controle do Kingdom Funding envia também as transações com falha, e não apenas as bem-sucedidas.
:::

## Disputas de Cartão Perdidas (Stripe)

Se um doador contestar uma oferta no cartão junto ao banco e o Stripe informar que a igreja **perdeu** a disputa, o B1 marca a oferta como **Estornada**, da mesma forma que um estorno. Ela então deixa de constar nos extratos de ofertas, nos totais e nos relatórios. Disputas que a igreja vence, ou que se encerram de qualquer outra forma, mantêm a oferta como estava.

:::info
Se a sua igreja configurou o Stripe antes de novembro de 2026, acesse **Configurações** > **Ofertas**, clique em editar e clique em **Salvar** uma vez. Isso atualiza o webhook do Stripe para que o B1 seja informado quando uma disputa for encerrada.
:::

## Formas de Pagamento Usadas por uma Oferta Recorrente

Um cartão ou conta bancária salva não pode ser excluído enquanto uma das ofertas recorrentes ativas do doador estiver sendo cobrada nele. Ao tentar, aparece a mensagem: "Esta forma de pagamento é usada por uma oferta recorrente. Mude a oferta para outra forma de pagamento e depois exclua esta." Isso se aplica tanto à equipe que gerencia as formas de pagamento de um doador quanto aos membros. Edite a oferta recorrente para usar outro método primeiro, ou cancele-a, e depois exclua o método antigo.

Essa verificação funciona para Stripe, Kingdom Funding e Paystack. Para o PayPal, o B1 não consegue identificar qual forma de pagamento uma oferta recorrente usa, por isso a exclusão prossegue como antes.

## Adicionando uma Página de Doação ao Seu Site B1.church

1. Acesse [b1.church](https://b1.church/) e faça login.
2. Clique no ícone **Configurações**.
3. Clique em **Adicionar Aba**.
4. Escolha **Doação** como tipo.
5. Digite um nome para a aba (por exemplo, "Ofertar") e clique em **Salvar**.
6. Opcionalmente, altere o ícone da aba -- digite "Ofer" na busca de ícones para encontrar um ícone relacionado a ofertas.

Sua página de doação já está no ar. Os membros podem acessá-la em `seusubdominio.b1.church/donate`.

## Compartilhando o Seu Link de Ofertas {#sharing-your-giving-link}

Para encontrar o seu link de ofertas, acesse o **B1 Admin** e clique no ícone **Configurações** para ver o seu subdomínio. O link de doação segue o formato:

`https://seusubdominio.b1.church/donate`

Compartilhe este link no seu site, em e-mails ou no boletim para que os membros saibam onde ofertar online. Para colocar o formulário de ofertas em um site hospedado fora do B1, veja [Incorporando o B1 no Seu Próprio Site](../website/embedding.md).

Você também pode clicar em **Link da Página de Ofertas** no topo de **Doações > Fundos** para copiar este link ou baixá-lo como QR code (**Baixar PNG**).

### Links com Fundo e Valor Pré-definidos {#links-with-a-preset-fund-and-amount}

Para direcionar os doadores diretamente a um fundo específico, acesse **Doações > Fundos** e clique em **Link de Oferta** no fundo. Opcionalmente, digite um valor e copie o link. A janela também exibe um QR code para o mesmo link; clique em **Baixar PNG** para salvá-lo para um boletim, slide ou cartaz. Quando um doador abre o link ou lê o código, o fundo e o valor já estão selecionados na página de ofertas. O link tem o seguinte formato:

`https://seusubdominio.b1.church/donate?fundId=FUND_ID&amount=25`

Os mesmos parâmetros funcionam no elemento **Link para Doação** do construtor de sites.

### Links que Iniciam com uma Oferta Recorrente {#links-that-start-on-a-recurring-gift}

As janelas **Link de Oferta** e **Link da Página de Ofertas** têm uma caixa de seleção **Iniciar como oferta recorrente**. Marque-a e o link (e o seu QR code) passa a incluir `recurring=1`, por exemplo:

`https://seusubdominio.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

O formulário de doação então abre com **Recorrente** selecionado, em vez de única. Os doadores ainda veem as duas opções e podem mudar para uma oferta única antes de ofertar. Use isso para um botão "Ofertar mensalmente" ou um QR code em um cartão de compromisso.

:::info
Membros que já estão logados são enviados de `/donate` para a sua própria página de **Ofertas**. O fundo, o valor e a escolha de recorrência do link são mantidos, e o formulário de doação abre pronto para ser preenchido.
:::

Se um fundo tiver uma **Descrição** (definida na página [Fundos](funds.md#fund-descriptions-on-the-giving-form)), ela aparece abaixo do fundo quando o doador abre o link desse fundo.

## Notificações de Doação

O Stripe envia uma notificação por e-mail sempre que uma doação é recebida. Para alterar o endereço de e-mail das notificações, acesse o painel do Stripe, clique no seu perfil no canto superior direito, escolha **Perfil** e atualize o seu endereço de e-mail.

## E-mails para o Doador {#donor-emails}

O B1 envia seus próprios e-mails ao doador, em nome do nome da sua igreja e com o seu **Logotipo para Fundo Claro** no topo, por isso você não precisa de um processo separado de recibos para as ofertas online:

- **Obrigado por Ofertar** -- enviado ao endereço de e-mail da oferta assim que uma oferta única é concluída ou uma oferta recorrente é configurada. Ele lista cada **Fundo** e **Valor**; quando o doador cobriu a taxa de processamento, inclui uma linha de **Taxa de Transação** e o **Total**. Para uma oferta recorrente, mostra também o **Intervalo** e a data de início, e tem o link "Modifique sua assinatura aqui!" para a página de Ofertas do doador no B1.church. Doadores anônimos também o recebem, pois continuam informando um e-mail.
- **Sua Oferta Recorrente Precisa de Atenção** e **Sua Oferta Recorrente Foi Cancelada** -- enviados quando uma cobrança recorrente falha e se o Stripe acabar cancelando a programação. Veja [Ofertas Não Pagas](failed-gifts.md#what-the-donor-receives).

Ofertas que você registra manualmente em um lote não enviam e-mail; imprima um [recibo](recording-donations.md#printing-a-receipt-for-one-gift) para elas caso o doador queira. Para agradecer aos doadores com suas próprias palavras, use um [fluxo de trabalho](../serving/workflows.md#triggers) de **Doação · Criada** com um modelo de e-mail.

## Opções da Taxa de Processamento

Os doadores sempre veem, no formulário de ofertas, uma caixa de seleção para cobrir a taxa de processamento, de modo que a sua igreja receba o valor integral: "Eu gentilmente acrescento ... para cobrir as taxas de transação para que você possa ficar com 100% da minha oferta." Para tornar a cobertura da taxa *obrigatória* em vez de opcional, acesse **Configurações > Ofertas**, clique em editar e ative o botão **Taxa de Transação** ao lado das suas chaves (o texto de ajuda diz "Obriga automaticamente os usuários a cobrir as taxas de transação"). O formulário então exibe "Taxas de transação de ... são aplicadas." e a taxa é sempre somada ao total.

As taxas usadas para calcular a taxa estão em **Taxas e extratos**: **Taxa Fixa [ Cartão de Crédito ]** e **Taxa de Transação [ Cartão de Crédito ]** para cartões; para ofertas por transferência bancária (ACH) do Stripe em dólares americanos, **Taxa Fixa [ ACH ]** (um percentual) e **Limite máximo [ ACH ]**; e, para ofertas bancárias do Kingdom Funding, **Taxa Fixa [ Kingdom Funding ACH ]** e **Taxa de Transação [ Kingdom Funding ACH ]** (deixadas vazias, as ofertas bancárias usam as taxas de cartão). Elas começam com as taxas padrão do seu provedor; altere-as se as suas taxas negociadas forem diferentes, depois clique em **Salvar**. Cada campo é descrito na [Referência de Configurações de Ofertas](giving-settings.md#processing-fee-rates).

:::tip
Depois da configuração, faça uma pequena doação de teste para confirmar que tudo está funcionando antes de anunciar as ofertas online à sua congregação.
:::

## Configurando o Kingdom Funding

O Kingdom Funding é um processador de pagamentos cristão que aceita cartões de crédito/débito e transferências bancárias ACH. Se a sua igreja estiver cadastrada no Kingdom Funding, você pode conectá-lo como seu gateway de ofertas.

:::info
A integração com o Kingdom Funding está atualmente em beta. Entre em contato com o seu representante de conta B1 para habilitá-la na sua igreja.
:::

1. Cadastre-se ou faça login em [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Obtenha a sua **Chave de Tokenização** e a sua **Chave de Origem** no painel do Kingdom Funding.
3. No B1 Admin, acesse **Configurações**, abra a seção **Ofertas** e clique em editar.
4. Defina o **Provedor** como **Kingdom Funding**.
5. Cole as chaves nos campos **Chave de Tokenização** e **Chave de Origem**.
6. Informe a **Chave do Webhook** (o segredo de assinatura do webhook no painel de controle do Kingdom Funding) e copie a URL do webhook exibida abaixo do provedor para as configurações do Kingdom Funding, para que ele possa notificar o B1 sobre as transações concluídas. Ative os eventos de transações bem-sucedidas e com falha, para que as ofertas recorrentes recusadas apareçam em [Ofertas com Falha](failed-gifts.md).
7. Clique em **Salvar**.

Depois de conectado, os membros verão na página de doação uma alternância entre cartão e conta bancária, e poderão ofertar por cartão de crédito ou transferência ACH. Ofertas bancárias podem ter uma taxa de processamento diferente das ofertas de cartão; veja [Taxas de ACH (conta bancária) do Kingdom Funding](giving-settings.md#kingdom-funding-ach-fees). Se alguma oferta aparecer no Kingdom Funding mas não no B1, use [Importar Ofertas Faltantes](stripe-import.md) para trazê-la.

## Botões do PayPal e do Venmo

O PayPal não é mais oferecido na lista **Provedor** para novas configurações. Igrejas já conectadas ao **PayPal** recebem os botões **PayPal** e **Venmo** acima dos campos de cartão na página de ofertas, para ofertas únicas. Os doadores que clicam em um deles concluem o pagamento em uma janela do PayPal, e a oferta é registrada como qualquer outra doação online. O Venmo aparece somente para doadores dos Estados Unidos em dispositivos considerados elegíveis pelo PayPal. As ofertas recorrentes continuam usando os campos de cartão.

## Configurando o Paystack (África)

O Stripe não abre contas para igrejas em Gana, Nigéria, Quênia, África do Sul ou Costa do Marfim. O [Paystack](https://paystack.com) abre, e aceita cartões locais, **dinheiro móvel** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), transferência bancária e USSD -- os doadores pagam na moeda local (GHS, NGN, KES, ZAR, XOF).

1. Cadastre-se em [paystack.com](https://paystack.com) com o certificado de registro empresarial da sua igreja e uma conta bancária local, e conclua a análise de ativação (go-live) do Paystack.
2. No Painel do Paystack, abra **Configurações → Chaves de API e Webhooks** e copie a **Chave Pública** e a **Chave Secreta** (use as chaves de produção, não as de teste).
3. No B1 Admin, acesse **Configurações**, abra a seção **Ofertas** e clique em editar.
4. Defina o **Provedor** como **Paystack**, cole a Chave Pública e a Chave Secreta e escolha a sua **Moeda**.
5. Copie a **URL do webhook** exibida abaixo do provedor, volte ao Painel do Paystack (**Configurações → Chaves de API e Webhooks**) e cole-a no campo **URL do Webhook**. É assim que as ofertas recorrentes e os pagamentos por dinheiro móvel são registrados.
6. Salve.

Os doadores concluem o pagamento em uma janela segura do Paystack e podem escolher cartão, dinheiro móvel ou transferência bancária ali. Observações:

- **Ofertas recorrentes** exigem cartão; o dinheiro móvel não pode ser cobrado novamente de forma automática, por isso o Paystack só permite ofertas únicas em dinheiro móvel.
- As ofertas recorrentes do Paystack podem ser canceladas pelo B1, mas não pausadas nem editadas -- cancele e crie uma nova para alterar o valor.
- Os padrões de **Taxa de Processamento** refletem as taxas do Paystack para cartões locais na sua moeda; edite-os se as suas taxas negociadas forem diferentes.

## Configurando o PawaPay (dinheiro móvel) {#pawapay}

A [PawaPay](https://pawapay.io) aceita **dinheiro móvel** em cerca de 20 países africanos por meio de uma única conta, incluindo M-Pesa, MTN MoMo, Airtel Money, Orange Money e Wave. Os doadores informam o número de telefone na sua página de contribuições e aprovam a oferta com o PIN do dinheiro móvel. Não é preciso cartão nem conta bancária. Quais redes você pode usar depende do que a PawaPay ativou para a sua conta.

1. Crie uma conta na [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Você começa no painel de testes deles (o sandbox); o painel ao vivo é aberto depois que a PawaPay aprova a sua igreja.
2. No B1 Admin, vá em **Configurações**, abra a seção **Contribuições** e clique em editar. Defina o **Provedor** como **PawaPay** e copie a **URL de webhook** exibida abaixo dele.
3. No painel da PawaPay, abra **System Configuration → Callback URLs** e cole esse endereço tanto em **deposits** quanto em **refunds**. A PawaPay pede isso antes de permitir que você crie um token.
4. Ainda em **System Configuration**, abra **API Tokens**, gere um token e copie-o. A PawaPay o mostra somente uma vez.
5. De volta ao B1 Admin, cole-o em **API Token**, defina o **Modo** de acordo com o painel de onde ele veio (**Teste (sandbox)** ou **Ao vivo**) e escolha a sua **Moeda**.
6. Informe as suas tarifas da PawaPay em **Taxas e extratos** se quiser que os doadores possam cobrir a taxa.
7. Salve. O B1 verifica o token com a PawaPay e avisa se ele não for aceito, ou se a sua conta não puder receber a moeda que você escolheu.

Observações:

- **Entrar em produção** exige um novo token do painel ao vivo, com as URLs de callback configuradas também lá. Mude o **Modo** para **Ao vivo** e cole o novo token.
- **Ofertas recorrentes** não estão disponíveis, porque cada pagamento por dinheiro móvel precisa ser aprovado no telefone do doador.
- **Uma moeda por vez.** Os doadores veem as redes que aceitam a moeda que você escolheu.
- Algumas redes aceitam apenas valores inteiros, e cada uma tem seu próprio valor mínimo e máximo por pagamento. O formulário de contribuição informa isso ao doador.
- Deixe **only accept signed requests** desativado na PawaPay. O B1 não assina as suas solicitações e se recusará a salvar se a opção estiver ativada.
- **Reembolsos** iniciados no B1 podem levar algum tempo. Se a PawaPay ainda estiver devolvendo o dinheiro, a oferta muda para **Reembolsado** assim que a PawaPay confirmar.

## Próximos Passos

- Consulte qualquer campo em **Configurações > Ofertas** na [Referência de Configurações de Ofertas](giving-settings.md)
- Use [Importar Ofertas Faltantes](stripe-import.md) para trazer para o B1 Admin as transações do Stripe ou do Kingdom Funding, caso não estejam sincronizando automaticamente
- Confira os seus [Relatórios de Doações](donation-reports.md) para verificar se as doações online estão aparecendo corretamente
- Gere os [Extratos de Ofertas](giving-statements.md) que incluem doações online e offline
