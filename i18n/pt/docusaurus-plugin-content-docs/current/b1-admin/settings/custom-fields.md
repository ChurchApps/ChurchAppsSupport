---
title: "Campos personalizados"
description: "Registre detalhes extras das pessoas no B1 Admin, como datas de vencimento de verificação de antecedentes ou tamanhos de camiseta, com campos personalizados definidos em um pacote de personalização, e depois pesquise e filtre por eles."
---

# Campos personalizados

<div class="article-intro">

Os **Campos personalizados** permitem registrar informações próprias em cada cadastro de pessoa -- coisas para as quais o B1 não tem um campo integrado, como a data de vencimento de uma verificação de antecedentes, o tamanho de uma camiseta ou a situação em uma classe de batismo. Você define campos de pessoa em um [pacote de personalização](./customizations.md), preenche um valor no perfil de cada pessoa e pesquisa ou monta listas com base neles. Isso substitui a solução antiga de criar um formulário de Pessoas apenas para armazenar um único dado personalizado.

</div>

## Vídeo de treinamento

<YouTube id="yUfDEbp2HQ4" title="Campos personalizados, edição em massa e exportação no B1" next="Criando grupos e adicionando membros no B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Os campos personalizados foram movidos para Personalizações
O B1 Admin não tem mais uma seção **Campos personalizados** separada nas Configurações, então o vídeo mostra uma tela antiga. Os campos de pessoa agora são definidos na seção **Personalizações**, da mesma forma que os campos de grupos, fundos, doações e outros registros. Os campos que a sua igreja criou na tela antiga foram transferidos para você, junto com seus valores, para um pacote chamado **Campos personalizados de pessoa**. Links antigos para **/settings/custom-fields** abrem a seção Personalizações.
:::

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar configurações da igreja** para abrir a página de Configurações, publicar pacotes de personalização e salvar a lista de Títulos. Preencher valores em uma pessoa exige permissão de **edição** em **Pessoas**, e quem tiver permissão de **visualização** em Pessoas pode ver os valores. Veja [Funções e permissões](./roles-permissions.md).
- Decida o que você quer registrar e qual tipo se encaixa melhor (texto, número, data, sim/não ou lista de opções) antes de começar.

</div>

## Abrindo as Personalizações

No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), escolha **Configurações > Configurações** e clique em **Personalizações** na lista à esquerda para rolar até essa seção. Ela lista os pacotes de personalização da sua igreja, com a versão de cada pacote, uma chave **Ativado** e botões para editar, ver o histórico, baixar ou excluir. Abaixo da lista estão o cartão **Títulos**, o cartão **Status de membresia** e a chave **Modo seguro**.

## Títulos

O cartão **Títulos** na seção Personalizações lista os títulos oferecidos na caixa **Título** quando alguém adiciona ou edita uma pessoa, no B1 Admin e no aplicativo B1 (o editor de perfil e o formulário de cadastro de visitantes). A lista começa com Sr., Sra., Srta., Ms., Dr., Prof., Rev. e Pastor.

1. Digite um título em **Novo título** (até 10 caracteres), como *Diácono* ou *Presbítero*, e clique em **Adicionar título**.
2. Para tirar um título da lista, clique no **×** do seu chip.
3. Clique em **Salvar**. Uma mensagem *Títulos salvos.* confirma a alteração. Adicionar um título que já está na lista exibe *Este título já está na lista.*

:::tip
A caixa Título ainda aceita digitação, então a equipe e os membros podem informar um título que não esteja na lista. Remover um título da lista não altera as pessoas que já o possuem.
:::

## Status de membresia

Toda pessoa tem um **Status de membresia**. O B1 vem com sete: Visitante, Convidado, Frequentador regular, Membro, Equipe, Inativo e Falecido. Esses status integrados determinam quem aparece no diretório de membros, quem pode abrir páginas exclusivas para membros e para a equipe, e quais contatos outros membros podem ver. O cartão **Status de membresia** na seção Personalizações permite adicionar seus próprios status e ocultar os integrados que a sua igreja não usa.

**Adicionando seu próprio status**

1. Digite um nome em **Novo status** (até 30 caracteres), como *Voluntário do brechó* ou *Diácono*.
2. Escolha como ele **Se comporta como**: Convidado, Visitante, Frequentador regular, Membro, Equipe ou Inativo. O novo status segue todas as regras do status escolhido. Por exemplo, um status que se comporta como Membro aparece no diretório de membros e pode abrir páginas exclusivas para membros; um que se comporta como Convidado nunca aparece no diretório.
3. Clique em **Adicionar status** e depois em **Salvar**. Uma mensagem *Status de membresia salvos.* confirma a alteração.

Seus status então aparecem na caixa **Status de membresia** do formulário de edição da pessoa, na edição em massa, na Pesquisa avançada, nas condições de listas e automações, e como o chip de status na pessoa e na lista de Pessoas (na cor do status com o qual se comporta).

**Renomeando ou removendo seu status**

- Altere o nome na sua linha e clique em **Salvar**. Todas as pessoas que têm esse status passam para o novo nome.
- Altere **Se comporta como** e clique em **Salvar** para mudar como ele é tratado. Pessoas que estiverem conectadas recebem as novas regras no próximo login.
- Clique no ícone de lixeira para remover um status. Um status que as pessoas ainda possuem aparece como *Em uso* com uma contagem e não pode ser removido; renomeie-o ou use a [edição em massa](../people/bulk-editing.md) para dar a essas pessoas outro status antes.

**Ocultando status integrados**

Desligue a chave ao lado de um status integrado para ocultá-lo. Um status oculto fica fora da lista ao escolher o status de uma pessoa (o formulário de edição e a edição em massa), mas:

- As pessoas que já o possuem continuam com ele, e o formulário de edição delas ainda o mostra, então salvar uma pessoa nunca altera o status dela.
- A Pesquisa avançada e as condições de listas e automações ainda o oferecem, para que você possa encontrar essas pessoas.
- Ele continua funcionando em todos os outros lugares (diretório, páginas exclusivas para membros, dados de contato).

Convidado e Visitante não podem ser ocultados, porque o B1 os atribui automaticamente a novas pessoas. Status integrados não podem ser renomeados nem removidos.

## Adicionando ou alterando um campo

Os campos de pessoa ficam no JSON de um pacote, em `objects.person.fields`. Cada campo tem uma `key` permanente, um `label` (o nome que a equipe vê) e um `type`:

| Tipo | O que armazena | Tipo antigo de Campo personalizado |
|---|---|---|
| `text` | Texto curto livre | Texto |
| `number` | Um número inteiro | Número inteiro |
| `decimal` | Um número que pode ter casas decimais | Decimal |
| `date` | Uma data do calendário | Data |
| `boolean` | Uma resposta sim ou não | Sim/Não |
| `select` | Uma lista de opções (informe as opções em `choices`) | Múltipla escolha |

Declarar um campo apenas o cria. O pacote também precisa posicioná-lo onde ele é exibido (por exemplo, os detalhes ao lado dos dados de contato da pessoa) e onde ele é editado (o formulário **Editar** da pessoa). [Personalizações](./customizations.md) explica como fazer isso, com exemplos completos que você pode copiar.

Para adicionar um campo aos que foram transferidos da tela antiga:

1. Na seção Personalizações, clique no botão **Editar JSON** (lápis) do pacote **Campos personalizados de pessoa**. Se a sua igreja nunca teve campos personalizados, clique em **Adicionar pacote** em vez disso e comece com um pacote inicial ou um dos exemplos.
2. Adicione o campo em `objects.person.fields` e depois inclua-o no slot `identity.details` de `person.overview` e no slot `custom.sections` de `person.edit`, do mesmo modo como os campos existentes estão listados ali.
3. Corrija os erros que o editor mostrar (cada um indica o ponto exato no JSON) e depois clique em **Publicar**. Uma mensagem confirma a nova versão.

Para renomear um campo, altere o `label`, não a `key`: os valores são armazenados pela chave, então uma nova chave começa vazia.

:::tip
Você não precisa escrever o JSON por conta própria. Clique em **Baixar .json** no pacote, entregue o arquivo e a página de [Personalizações](./customizations.md) a um assistente de IA e descreva o campo que você quer. Cole a resposta no editor, que a verifica antes de qualquer publicação.
:::

## Mostrando um campo aos membros {#showing-a-field-to-members}

Campos personalizados são somente para a equipe, a menos que você os abra para os membros. Para mostrar um campo de pessoa no perfil de cada membro no aplicativo B1, adicione `memberApp` ao campo no pacote:

- `"memberApp": "view"` -- os membros podem ver o próprio valor.
- `"memberApp": "edit"` -- os membros também podem alterá-lo.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Publique o pacote, e o campo aparece em **Informações adicionais** no [perfil](../../b1-church/getting-started/editing-your-profile.md#additional-info) do membro. Se sua igreja tiver um [Grupo de aprovação do diretório](../profile/approving-profile-changes.md), as alterações dos membros vão primeiro para esse grupo. Caso contrário, são salvas imediatamente.

:::warning
Um membro sempre vê o próprio valor em um campo marcado dessa forma, mesmo que você tenha limitado quais membros da equipe podem vê-lo. Não marque campos que contêm anotações internas da equipe.
:::

## Removendo um campo

Exclua o campo do pacote (junto com os lugares onde ele é exibido) e publique. O campo é arquivado: ele desaparece dos perfis, dos formulários e da pesquisa, mas os valores armazenados são mantidos. Excluir um pacote inteiro funciona da mesma forma: os campos definidos somente por esse pacote são arquivados, e os seus valores são mantidos. Cada pacote mantém seu histórico de versões, então **Histórico / Reverter** traz de volta uma versão anterior.

## Preenchendo valores em uma pessoa

Cada campo aparece onde o seu pacote o posiciona. Os campos transferidos da antiga tela de Campos personalizados ficam junto aos dados integrados do registro de cada pessoa.

1. Abra o cadastro de uma pessoa em **Pessoas**.
2. Clique no botão **Editar** à esquerda do perfil, abaixo dos dados de contato da pessoa.
3. Role até o final do formulário de edição e preencha um valor para cada campo. Cada campo mostra o controle que corresponde ao seu tipo -- um seletor de data para campos de data, uma escolha sim/não para campos sim/não, uma lista de opções para campos de múltipla escolha, e assim por diante.
4. Clique em **Salvar**. Os valores dos seus campos personalizados são salvos junto com o restante dos dados da pessoa.

De volta ao perfil, qualquer campo que tenha valor aparece abaixo dos dados de contato da pessoa. Campos deixados em branco ficam ocultos.

:::tip
O uso clássico é a segurança de voluntários: crie um campo de **data** chamado *Verificação de antecedentes vence em*, registre a data de cada voluntário e depois monte uma [Lista salva](../people/lists.md) que sinalize quem já teve a data ultrapassada.
:::

## Pesquisando e montando listas com campos personalizados

Os campos personalizados são totalmente pesquisáveis:

1. Na página **Pessoas**, abra a [Pesquisa avançada](../people/searching-people.md).
2. Expanda a categoria **Campos personalizados**.
3. Marque o campo pelo qual quer filtrar, escolha um operador e digite um valor. Os operadores oferecidos correspondem ao tipo do campo:
   - **Texto** -- contém, é igual a, começa com, termina com.
   - **Número inteiro / Decimal** -- é igual a, maior que, maior ou igual a, menor que, menor ou igual a.
   - **Data** -- é igual a, depois de (maior que), antes de (menor que).
   - **Sim/Não** -- é igual a Sim ou Não.
   - **Múltipla escolha** -- é igual a ou contém uma das opções.

Salve qualquer pesquisa por campo personalizado como uma [Lista](../people/lists.md). As listas são consultas ao vivo, então uma lista montada com *Verificação de antecedentes vence em é anterior a hoje* verifica novamente todas as pessoas sempre que você a abre -- sem manutenção manual.

## Exibindo um campo personalizado como coluna

Para ver os valores de um campo para todos de uma vez, adicione-o como coluna na página **Pessoas**. Mude **Exibir como** para **Tabela**, clique no ícone **Selecionar colunas** no cabeçalho da página, vá para a aba **Personalizado** e marque o campo. O valor de cada pessoa aparece em sua própria coluna, ao lado das colunas integradas. Veja [Exibindo campos personalizados como colunas](../people/searching-people.md#showing-custom-fields-as-columns).

## Exportando campos personalizados

O botão **Exportar** na página **Pessoas** inclui os seus campos personalizados. O arquivo `people.csv` recebe uma coluna para cada campo, posicionada depois das colunas padrão e com o nome do campo no cabeçalho. As datas são gravadas no formato de data curta, as respostas Sim/Não como *Sim* ou *Não*, e as respostas de Múltipla escolha pelo rótulo da opção. Veja [Exportando da página Pessoas](../people/exporting-data.md#exporting-from-the-people-page).

## Definindo um campo personalizado a partir de um fluxo de trabalho

Uma etapa de [fluxo de trabalho](../serving/workflows.md) pode preencher um campo personalizado para você. Adicione uma ação **Definir campo** à etapa, escolha o campo em **Campos personalizados** e selecione o valor. A caixa de valor corresponde ao tipo do campo, então um campo Sim/Não oferece **Sim** e **Não**, e um campo de Múltipla escolha oferece as suas opções. Veja [Definindo um campo](../serving/workflows.md#setting-a-field).

Se você excluir um campo personalizado usado por uma ação **Definir campo**, essa ação deixa de definir qualquer valor. O editor da etapa sinaliza isso com *Este campo personalizado não existe mais, então nada será definido. Escolha outro campo.*

## O que acontece na mesclagem

Ao [mesclar dois cadastros de pessoas](../people/adding-people.md), os valores dos campos personalizados são transferidos automaticamente. A pessoa que você mantém conserva os próprios valores; para qualquer campo em que apenas a pessoa removida tinha um valor, esse valor é copiado, para que nada se perca.

## Artigos relacionados

- [Pesquisando pessoas](../people/searching-people.md) -- pesquisa avançada, incluindo a categoria Campos personalizados, e exibição de campos personalizados como colunas
- [Listas salvas](../people/lists.md) -- salve uma pesquisa por campo personalizado e execute-a novamente ao vivo
- [Personalizações](./customizations.md) -- escreva o pacote que define e posiciona os seus campos
- [Funções e permissões](./roles-permissions.md) -- quem pode definir campos e editar valores
- [Criando formulários](../forms/creating-forms.md) -- para coleta de dados com várias perguntas, quando um formulário completo se encaixa melhor do que campos isolados
