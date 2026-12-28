---
title: "Importando dados"
description: "Traga pessoas, grupos, presenças e doações existentes para o B1 Admin com a ferramenta B1 Transfer, ou exporte um backup dos seus dados quando quiser."
---

# Importando dados

<div class="article-intro">

A ferramenta B1 Transfer facilita trazer os seus dados existentes para o B1, seja você começando do zero a partir de uma planilha, migrando de outra plataforma de gestão de igrejas ou importando registros de doações. Ela também pode ser usada para exportar ou fazer backup dos seus dados a qualquer momento.

</div>

## Vídeo de treinamento

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com acesso às **Configurações**.
- Tenha os seus dados exportados e prontos do sistema anterior antes de começar.
- Esta ferramenta foi feita para a migração inicial de dados. Se você já usa o B1 há algum tempo, importar novamente pode criar registros duplicados.

</div>

## Acessando a ferramenta de transferência

1. Entre no **B1 Admin**.
2. Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), expanda **Configurações** e clique em **Configurações**.
3. Clique no link **Importar/Exportar** abaixo do nome da sua igreja, no topo do menu de configurações à esquerda.
4. Isso abrirá a ferramenta **B1 Transfer** em uma nova aba, em [transfer.b1.church](https://transfer.b1.church).

A ferramenta de transferência guia você por quatro etapas: Origem, Pré-visualização, Destino e Transferência.

---

## Etapa 1 - Escolha a origem

Selecione de onde vêm os seus dados, ou clique em **Detectar formato do arquivo** e deixe a ferramenta sugerir um.

- **Banco de dados do B1** — Lê diretamente de uma igreja no B1. Escolha **Hosted B1** ou **Meu próprio servidor**, entre na conta e clique em **Carregar os dados desta igreja**. Veja [Mudando entre o Hosted B1 e o seu próprio servidor](#moving-servers).
- **B1 Backup** — O arquivo `.sqlite` de uma exportação de backup do B1. Carregá-lo no **Banco de dados do B1** restaura o que o backup contém, exceto ofertas recorrentes (veja [O que o backup contém](./exporting-data.md#b1-backup-contents)). Se o arquivo estiver danificado ou não for um backup do B1, a ferramenta informa isso e nada é importado. Para experimentar a ferramenta antes, use o link para baixar uma igreja de exemplo.
- **CSV / Excel personalizado** — Qualquer arquivo CSV ou Excel com dados de pessoas. Depois do envio, você mapeará as suas colunas para os campos do B1 antes de a importação prosseguir.
- **B1 Import Zip** -- Um arquivo zip de CSVs no formato mais antigo do B1. Use-o para restaurar uma exportação feita antes de os backups passarem a ser um único arquivo `.sqlite`, em 23 de dezembro de 2026. Esses zips não têm observações, campanhas, promessas nem ofertas recorrentes.
- **Breeze** — Pessoas, tags (como grupos), ofertas e anotações.
- **Planning Center** — Pessoas, núcleos familiares e doações.
- **Tithe.ly** — Pessoas, transações e grupos.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** e **TouchPoint** — Pessoas e ofertas.

Você pode arrastar e soltar os seus arquivos na área de envio ou clicar para procurá-los. Para as outras plataformas, escolha os arquivos de pessoas e de ofertas **juntos**; não é necessário compactá-los em zip antes. Se um arquivo não puder ser lido, a ferramenta mostra o erro em vez de recomeçar.

---

## Etapa 1b - Mapeie os seus campos (somente CSV / Excel personalizado)

Se você selecionou **CSV / Excel personalizado**, depois de enviar o seu arquivo a ferramenta mostrará uma tela de mapeamento de campos antes de avançar para a pré-visualização.

Cada coluna do seu arquivo aparece ao lado de um valor de exemplo. Para cada coluna, use a lista suspensa para escolher o campo correspondente do B1. A ferramenta detecta automaticamente nomes de colunas comuns como "First Name", "Email" ou "Zip Code", mas você deve revisar todas as linhas e corrigir o que ela não tiver identificado.

Os campos disponíveis do B1 incluem:

- Nome, Sobrenome, Nome do meio, Apelido, Nome de exibição, Título/Prefixo, Sufixo
- E-mail, Telefone residencial, Celular, Telefone comercial
- Endereço linha 1, Endereço linha 2, Cidade, Estado, CEP
- Data de nascimento, Aniversário de casamento, Gênero, Estado civil, Situação de membro
- Função na família (Responsável, Cônjuge, Filho), Série
- Observações da etiqueta de nome -- alergias e outras observações curtas impressas nas etiquetas de nome, até 20 caracteres. Observações mais longas são cortadas, e a prévia avisa e mostra o que vai sobrar
- Nome do domicílio/família — pessoas com o mesmo valor aqui são colocadas em um mesmo domicílio. Mapeie esta coluna se quiser manter as famílias juntas; compartilhar o sobrenome não basta, e quem não tiver valor recebe um domicílio próprio
- Nome do grupo — atribui a pessoa a um grupo pelo nome
- **Campo personalizado (correspondência pelo nome)** — salva a coluna em um dos [campos personalizados de pessoas](../settings/custom-fields.md) da sua igreja. Aparece uma caixa **Nome do campo no B1**, preenchida com o cabeçalho da coluna. Altere-a para o nome do campo exatamente como aparece no B1 (maiúsculas e minúsculas não importam).
- **Resposta de formulário (campo personalizado)** — salva o valor dessa coluna como um campo personalizado vinculado ao registro da pessoa. Se você usar esta opção, será solicitado um nome para o formulário.

Datas podem estar em formatos comuns como `9/17/1994` e são convertidas automaticamente. Para campos personalizados, campos Sim/Não aceitam valores como Sim, Não, Y, N, True, False, 1 e 0, e campos de múltipla escolha aceitam o texto da opção ou o seu valor.

:::info
Crie os seus campos personalizados de pessoas no B1 Admin (em um [pacote de personalização](../settings/customizations.md)) antes de importar. Quando a importação terminar, a etapa **Campos personalizados** lista quaisquer nomes de colunas que não correspondam a um campo do B1 e conta quaisquer valores que não se encaixem no tipo do campo. Esses valores são ignorados, e o restante da importação é concluído normalmente.
:::

Colunas que você não quer importar podem ser definidas como **(Ignorar)**. Pelo menos um campo de nome (Nome ou Sobrenome) precisa estar mapeado antes de você continuar.

Clique em **Confirmar mapeamento e importar** para avançar para a pré-visualização.

---

## Etapa 2 - Pré-visualize os seus dados

Depois do envio, a ferramenta mostra uma pré-visualização de tudo o que será importado. Use as abas para revisar cada tipo de dado:

- **Pessoas** — Listadas por domicílio, com fotos, se incluídas.
- **Grupos** — Organizados por campus, culto, horário e categoria.
- **Presença** — Datas das sessões, grupos e contagem de visitas.
- **Doações** — Lotes, fundos, doadores e valores.
- **Formulários** — Nomes e tipos de conteúdo dos formulários.

Acima das abas, a ferramenta conta as **Pessoas**, **Núcleos familiares**, **Grupos**, **Ofertas**, **Presença** e **Formulários** que leu, e executa um conjunto de verificações. Uma caixa verde significa que nada está bloqueando a transferência; uma caixa amarela lista as verificações que precisam de atenção (por exemplo, ofertas cujo doador não está no arquivo) e quantas pessoas parecem possíveis duplicatas umas das outras. Uma oferta com problema, como um valor ausente ou valores de fundo que não somam o total da oferta, é identificada pelo valor, pela data, pelo doador, pelo lote e pelo fundo para que você possa encontrá-la. Se as ofertas vieram do **Banco de dados do B1**, corrija-as no B1 Admin e depois comece novamente desde a primeira etapa. Ela também informa quais colunas contêm dados que o B1 não vai salvar, então guarde o arquivo original. Se o arquivo tiver ofertas, **Resumo de ofertas** mostra os totais por moeda para que você possa compará-los com o seu sistema antigo.

Abra **Revisar e corrigir registros** para corrigir problemas sem editar o seu arquivo. As mudanças aqui afetam somente esta transferência:

- **Encontrar uma pessoa** pesquisa por nome, e-mail ou ID. Clique em **Possíveis duplicatas** para listar apenas as pessoas que parecem com outra pessoa do arquivo.
- Edite o **Primeiro nome**, o **Sobrenome**, o **E-mail** ou a **Chave do núcleo familiar** de uma pessoa (pessoas com a mesma chave ficam no mesmo núcleo familiar), ou clique em **Excluir** para deixá-la de fora. Excluir uma pessoa também deixa de fora as suas ofertas, presença, participações em grupos e envios de formulários.
- **Limpar espaços em e-mail e telefone** remove espaços extras e converte os e-mails para minúsculas.
- Se o arquivo tiver unidades, escolha uma **Unidade** e clique em **Manter somente as pessoas e os registros relacionados desta unidade** para transferir uma unidade. Ofertas anônimas ficam de fora; configurações compartilhadas, como fundos, permanecem.
- Para ofertas cujo doador não está no arquivo, escolha uma pessoa em **Atribuir todas as ofertas de doador ausente** para dar essas ofertas a ela.
- **Redefinir edições da revisão** desfaz tudo o que foi feito acima.

Em uma igreja muito grande, cada aba lista apenas o início dos registros. Todos eles, porém, continuam incluídos na transferência.

Para verificar se os dados vão sobreviver à viagem, clique em **Testar backup do B1**. A ferramenta grava um arquivo de backup do B1 no seu navegador, lê-o de volta e informa qualquer diferença nas contagens ou nos totais de ofertas. Clique em **Baixar backup de teste** para guardar esse arquivo.

Revise com cuidado antes de prosseguir. Se algo parecer errado, clique em **Recomeçar** e corrija o seu arquivo de origem.

---

## Etapa 3 - Escolha o destino

Em **Dados a incluir**, desmarque o que você não quer transferir: **Pessoas e núcleos familiares**, **Grupos e membros**, **Presença**, **Doações** ou **Formulários e envios**. Depois, em **Enviar para**, selecione para onde você quer enviar os dados:

- **Banco de dados do B1** — Importa diretamente para uma igreja no B1, no Hosted B1 ou no seu próprio servidor. Depois que você entrar na conta, a ferramenta verifica os seus registros atuais do B1 e mostra **Revisar alterações em** o nome da sua igreja (veja [Revisando correspondências com pessoas existentes](#reviewing-matches)), depois a contagem final de registros a serem adicionados. Clique em **Iniciar transferência** para confirmar.
- **B1 Backup** — Baixa seus dados, incluindo as fotos, em um único arquivo `.sqlite` que pode ser restaurado depois. O arquivo não é criptografado, então mantenha-o em sigilo. Veja [Exportando dados](./exporting-data.md#full-data-export-from-settings).
- **Arquivo ZIP de exportação do Breeze** — Converte os seus dados para o formato do Breeze.
- **Arquivo ZIP de exportação do Planning Center** — Converte os seus dados para o formato do Planning Center.
- **Tithe.ly Export** e **CCB / Pushpay Export** — Converta seus dados para o formato usado por esses sistemas.

Uma doação dividida entre vários fundos é gravada como uma linha por fundo nos arquivos do Breeze, do Tithe.ly e do CCB / Pushpay, cada uma com o valor daquele fundo.

### Revisando correspondências com pessoas existentes {#reviewing-matches}

Ao importar para o **Banco de dados do B1**, a ferramenta compara cada pessoa recebida com as pessoas que já estão no B1 e lista as correspondências prováveis em **Revisar possíveis duplicatas**. Cada uma mostra a pessoa recebida e a existente lado a lado (nome, e-mail, telefones, endereço, aniversário e núcleo familiar) e em que elas coincidiram. Um aniversário que não confere é sinalizado em laranja. Para cada pessoa recebida, escolha:

- **Manter ambas** (o padrão) — adiciona a pessoa recebida como alguém novo.
- **Vincular existente** — usa a pessoa e o núcleo familiar que já existem no B1, em vez de criar um novo. As ofertas, a presença e os outros registros dela são vinculados a essa pessoa, e quaisquer parentes novos e contatos de retirada do arquivo passam a fazer parte do núcleo familiar dessa pessoa. Se os parentes vinculados estiverem em núcleos diferentes no B1, escolha qual usar.
- **Mesclar campos em branco** — vincula como em **Vincular existente**, e também preenche o telefone, o e-mail ou o aniversário da pessoa existente quando o B1 não os tem. Nada que já está no B1 é sobrescrito, e os valores de campos personalizados não são alterados.
- **Ignorar e excluir registros relacionados** — deixa a pessoa de fora, junto com as suas ofertas e outros registros.

**Vincular todas as correspondências únicas de nome e contato** vincula cada pessoa cujo nome e dados de contato correspondem exatamente a uma pessoa do B1. **Redefinir tudo** volta para **Manter ambas** para todas. Uma linha abaixo da lista totaliza o que será vinculado, atualizado e ignorado, e quantas ofertas serão excluídas. Se alguma pessoa for mesclada, marque **Aplicar as atualizações de perfil revisadas. Faça um backup do B1 antes.** antes que **Iniciar transferência** fique disponível.

:::warning
Copiar uma igreja para ela mesma duplicaria tudo. Quando os dados vierem de uma igreja do B1, a ferramenta pede que você escolha outro servidor ou outra igreja como destino.
:::

---

## Etapa 4 - Transferência {#step-4---run}

A ferramenta processa a transferência e mostra o progresso de cada etapa:

- Campi, Cultos e Horários
- Pessoas
- Fotos, e imagens de grupos, contatos de retirada e formulários
- Observações
- Grupos e Membros de Grupos
- Doações, Campanhas e Promessas
- Presença
- Formulários, Perguntas, Respostas e Envios de Formulários
- Campos personalizados (quando você mapeou colunas de Campo personalizado)
- Finalizando o arquivo ou Compactando (quando o destino é um arquivo)

Quando o destino é o **Banco de dados do B1**, o cartão de progresso se intitula **Progresso da importação** e termina com **Importação concluída!** (ou **Importação concluída com erros**). Para destinos de arquivo, as mesmas mensagens dizem **Exportação**.

:::info
Ao restaurar um **B1 Backup** ou um **B1 Import Zip**, registros que apontam para algo que não está mais no arquivo são ignorados em vez de interromper a importação: participações em grupos de pessoas ou grupos que não estão no arquivo, presenças de grupos ou pessoas excluídos, e vínculos entre grupos e horários de culto excluídos. Sessões de presença que nunca foram associadas a um horário de culto ainda são restauradas. Da mesma forma, ao exportar, uma foto que não puder ser baixada ou lida fica de fora para que a etapa **Fotos** continue.
:::

Depois que uma importação para o **Banco de dados do B1** termina, **Verificar a transferência** compara o que está agora no B1 com o que havia antes e com o que você selecionou. Clique em **Verificar contagens do banco de dados** para ver a contagem esperada e a atual de cada tipo de registro, além dos totais de ofertas por moeda, ano, doador, fundo, lote e situação. Um resultado verde significa que as contagens, os relacionamentos e os totais de ofertas coincidem; caso contrário, revise as diferenças antes de alterar qualquer outra coisa. **Baixar relatório de contagem** salva a comparação como um arquivo JSON; ele inclui IDs de registros e totais de ofertas, então mantenha-o em sigilo.

**Atividade recente neste navegador** lista até 20 transferências recentes (formato, horário e resultado). É apenas um registro: não é possível retomar nem desfazer uma execução.

Se uma etapa falhar, a transferência para ali. Em uma importação, a mensagem informa que alguns registros podem ter sido salvos e qual lote verificar. Veja esse lote em **Configurações > Lotes** no B1 Admin e, se necessário, desfaça-o antes de executar a importação novamente. Caso contrário, você pode trazer pessoas ou doações duas vezes. A opção **Desfazer importação** também é oferecida na tela para os registros que o B1 confirmou antes da falha.

:::warning
Não feche o navegador enquanto a transferência estiver em andamento. Aguarde até que todas as etapas apareçam como concluídas.
:::

---

## Mudando entre o Hosted B1 e o seu próprio servidor {#moving-servers}

Você pode mover uma igreja do Hosted B1 para um servidor que você mantém, ou o contrário:

1. Em **Escolha uma fonte de dados**, clique em **Banco de dados do B1** e escolha onde a igreja está agora: **Hosted B1** ou **Meu próprio servidor**.
2. Para o seu próprio servidor, informe o **Endereço da API**, geralmente o endereço do seu site do B1 seguido de `/api`, e clique em **Conectar**. O servidor precisa usar HTTPS.
3. Entre com a sua conta nesse servidor e clique em **Carregar os dados desta igreja**.
4. Revise a pré-visualização e clique em **Continuar para o destino**.
5. Clique em **Banco de dados do B1** novamente, escolha o outro servidor e entre nele. A igreja já precisa existir nesse servidor.
6. Confira a revisão e clique em **Iniciar transferência**. Mantenha a aba aberta até que ela termine.

As fotos das pessoas e as imagens de grupos, contatos de retirada e formulários são copiadas para o novo servidor. Logins, funções, configurações de pagamento, cartões salvos, páginas do site, mensagens e planos não são movidos, e os doadores com ofertas recorrentes precisam configurá-las novamente.

Se você abrir a ferramenta a partir do seu próprio servidor, as opções aparecem como **Este servidor**, **Hosted B1** e **Outro servidor**.

---

## Preparando arquivos de outras plataformas {#preparing-files-from-other-platforms}

Exporte cada tipo de dado para CSV ou Excel e, na Etapa 1, escolha todos os arquivos de uma só vez. As colunas podem estar em qualquer ordem, mas mantenha a linha de cabeçalho e as colunas de ID. Para trazer fotos, adicione um zip de imagens nomeadas com o ID de cada pessoa.

| Plataforma | O que exportar |
|---|---|
| Breeze | **Pessoas**, **Tags**, **Contribuições** e **Anotações**, na página de exportação em **Configurações**. Mantenha os nomes de arquivo do Breeze, porque as tags são reconhecidas pelo nome do arquivo. |
| Planning Center | Uma lista de People (ou todos) em CSV, com as colunas **Person ID** e **Household**. Doações em CSV, com o **Person ID** do doador. |
| Tithe.ly | Pessoas, e transações com as colunas de nome, e-mail, data, valor e fundo visíveis. |
| CCB / Pushpay | Indivíduos e o relatório **Transaction Detail**, cada um com os IDs do indivíduo e da família. No Pushpay Giving, exporte **Transactions** com os nomes e e-mails dos pagadores. |
| Elvanto | Um relatório de pessoas com **Member ID** e as colunas de família, e o relatório **Transactions** em **Reports > Financial**. Seus doadores são correspondidos pelo nome. |
| FellowshipOne | Relatório **P9400** para pessoas e **G1050** para doações. |
| Realm | Uma consulta personalizada como **Individual List (.csv)** com **Individual Id** e **Family Id**, e o relatório **Detailed Giving**. |
| Servant Keeper | Pessoas e contribuições para Excel, com **Individual ID** em cada uma e **Family ID** para pessoas. Mantenha **Account Name**, **Pay Type** e **Batch Date** para as contribuições. |
| ACS | **Advanced Export** para pessoas, com **Individual ID** e **Family ID**, e o relatório **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** com a opção de campos **Full**, e as doações com **User Id**. |
| Subsplash | **Transactions** em **Giving**. Os doadores são adicionados a partir deste arquivo. |
| TouchPoint | A exportação padrão do Excel para pessoas, com **PeopleId** e **FamilyId**, e os dados dos doadores ou as contribuições. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch e outros | Uma planilha de pessoas, usando **Custom CSV / Excel**. O ChurchTrac não inclui os nomes das colunas, então adicione primeiro uma linha de cabeçalho. |

As ofertas são associadas às pessoas pelo ID ou, quando não há ID, pelo nome e e-mail. Um doador identificado que não está no arquivo de pessoas é adicionado. Pagamentos com falha, anulados e reembolsados são ignorados. A pré-visualização lista tudo o que ficou de fora.

:::warning
Essas plataformas permitem escolher quais colunas exportar e podem alterá-las a qualquer momento. Compare a contagem de pessoas e o **Resumo de ofertas** na pré-visualização com o seu sistema antigo antes de fazer a transferência.
:::

---

## Depois da importação

Quando a transferência terminar, reserve alguns minutos para verificar os seus dados:

1. Navegue pela página de [Pessoas](../people/adding-people.md) e confira alguns perfis aleatoriamente.
2. Confirme se nomes, e-mails, telefones e endereços foram importados corretamente.
3. Verifique se as conexões de domicílio estão intactas. O papel de cada pessoa no núcleo familiar (Responsável, Cônjuge, Filho ou Outro) é mantido quando a origem o tem: um **B1 Backup**, a coluna **householdRole** em um **B1 Import Zip**, **Family Role** no Breeze ou no Tithe.ly, **Family Position** no CCB / Pushpay, e a coluna que você associa a **Household Role** em um arquivo CSV / Excel personalizado. Papéis como "Head of Household", "Primary", "Wife" ou "Son" são convertidos para o papel correspondente do B1. Pessoas sem papel no arquivo são definidas como **Outro**, exceto que uma criança marcada como tal na exportação continua sendo filho; você pode alterar um papel a partir do núcleo familiar da pessoa na página de [Pessoas](../people/adding-people.md#managing-households).
4. Revise quaisquer grupos e registros de doações importados.

Se você notar problemas, pode editar perfis individuais na página de Pessoas. Você também pode executar a ferramenta de transferência novamente para [exportar os seus dados](exporting-data.md) como backup.

Se a própria importação tiver dado errado -- o arquivo errado, uma coluna mapeada incorretamente, pessoas que entraram duas vezes --, você pode desfazer a importação inteira em até 30 dias. Cada importação para o **Banco de dados do B1** é registrada como um lote chamado *Importação de `<origem>` `<data>`* em **Configurações > Lotes** no B1 Admin; clique em **Desfazer** nele para remover tudo o que a importação criou e, em seguida, corrija o arquivo e execute a importação novamente. Os registros que alguém editou desde a importação são mantidos. Veja [Lotes](../settings/batches.md).

Enquanto os resultados de uma importação ainda estiverem na tela, o B1 Transfer também tem o botão **Desfazer importação**, que exclui os registros criados pela importação, inclusive os que você tiver editado depois. Se a importação mesclou campos em pessoas existentes, o botão diz **Desfazer alterações**; esses campos voltam aos valores antigos somente se ninguém os tiver alterado desde então. Não desfaça também o lote da mesma importação em **Configurações > Lotes**. Se o B1 não conseguir confirmar que alguns deles foram excluídos, a ferramenta informa quantos. Clique em **Desfazer importação** novamente para tentar apenas esses.
