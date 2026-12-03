---
title: "Campos personalizados"
description: "Registre detalhes extras das pessoas no B1 Admin, como datas de validade de verificação de antecedentes ou tamanhos de camiseta, com campos personalizados definidos em um pacote de personalização, e depois pesquise e filtre por eles."
---

# Campos personalizados

<div class="article-intro">

Os **Campos personalizados** permitem registrar suas próprias informações em todo cadastro de pessoa — coisas para as quais o B1 não tem um campo integrado, como a data de validade de uma verificação de antecedentes, o tamanho da camiseta ou a situação em uma turma de batismo. Você define os campos de pessoas em um [pacote de personalização](./customizations.md), preenche um valor no perfil de cada pessoa e pesquisa ou monta listas com base neles. Isso substitui o antigo recurso alternativo de criar um formulário de Pessoas apenas para guardar um dado personalizado.

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="yUfDEbp2HQ4" title="Campos personalizados, edição em massa e exportação no B1" next="Criando grupos e adicionando membros no B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Campos personalizados passaram para Personalizações
O B1 Admin não tem mais uma seção separada de **Campos personalizados** nas Configurações, por isso o vídeo mostra uma tela antiga. Os campos de pessoas agora são definidos na seção **Personalizações**, da mesma forma que os campos de grupos, fundos, doações e outros registros. Os campos que a sua igreja criou na tela antiga foram transferidos para você, com os valores, para um pacote chamado **Campos personalizados de pessoa**. Links antigos para **/settings/custom-fields** abrem a seção Personalizações.
:::

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar configurações da igreja** para abrir a página de Configurações, publicar pacotes de personalização e salvar a lista de Títulos. Preencher valores em uma pessoa exige a permissão de edição de **Pessoas**, e quem tem permissão de visualização de Pessoas pode ver os valores. Veja [Funções e permissões](./roles-permissions.md).
- Decida o que você quer registrar e qual tipo se encaixa melhor (texto, número, data, sim/não ou lista de opções) antes de começar.

</div>

## Abrindo as Personalizações {#opening-customizations}

No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), escolha **Configurações > Configurações** e clique em **Personalizações** na lista à esquerda para rolar até essa seção. Ela lista os pacotes de personalização da sua igreja, com a versão de cada pacote, uma chave **Ativado** e botões para editar, ver o histórico, baixar ou excluir. Abaixo da lista ficam o cartão **Títulos** e a chave **Modo seguro**.

## Títulos {#titles}

O cartão **Títulos** na seção Personalizações lista os títulos oferecidos na caixa **Título** quando alguém adiciona ou edita uma pessoa, no B1 Admin e no aplicativo B1 (o editor de perfil e o formulário de cadastro de visitantes). A lista começa com Mr, Mrs, Miss, Ms, Dr, Prof, Rev e Pastor.

1. Digite um título em **Novo título** (até 10 caracteres), como *Diácono* ou *Presbítero*, e clique em **Adicionar título**.
2. Para retirar um título da lista, clique no **×** no seu selo.
3. Clique em **Salvar**. Uma mensagem *Títulos salvos.* confirma a alteração. Adicionar um título que já está na lista mostra *Esse título já está na lista.*

:::tip
A caixa Título ainda aceita digitação livre, então a equipe e os membros podem informar um título que não esteja na lista. Remover um título da lista não altera as pessoas que já o possuem.
:::

## Adicionando ou alterando um campo {#adding-or-changing-a-field}

Os campos de pessoas ficam no JSON de um pacote, em `objects.person.fields`. Cada campo tem uma `key` permanente, um `label` (o nome que a equipe vê) e um `type`:

| Tipo | O que armazena | Tipo antigo de Campos personalizados |
|---|---|---|
| `text` | Texto curto de formato livre | Caixa de texto |
| `number` | Um número inteiro | Número inteiro |
| `decimal` | Um número que pode ter casas decimais | Decimal |
| `date` | Uma data do calendário | Data |
| `boolean` | Uma resposta de sim ou não | Sim/Não |
| `select` | Uma lista de opções (informe as opções em `choices`) | Múltipla escolha |

Declarar um campo apenas o cria. O pacote também precisa indicar onde o campo é mostrado (por exemplo, nos detalhes ao lado das informações de contato da pessoa) e onde ele é editado (o formulário **Editar** da pessoa). [Personalizações](./customizations.md) explica como fazer isso, com exemplos completos que você pode copiar.

Para adicionar um campo aos que foram transferidos da tela antiga:

1. Na seção Personalizações, clique no botão **Editar JSON** (ícone de lápis) do pacote **Campos personalizados de pessoa**. Se a sua igreja nunca teve campos personalizados, clique em **Adicionar pacote** e comece por um pacote inicial ou por um dos exemplos.
2. Adicione o campo em `objects.person.fields` e, depois, inclua-o no slot `identity.details` de `person.overview` e no slot `custom.sections` de `person.edit`, da mesma forma como os campos existentes estão listados ali.
3. Corrija os erros que o editor mostrar (cada um indica o ponto exato do JSON) e clique em **Publicar**. Uma mensagem confirma a nova versão.

Para renomear um campo, altere o `label`, não a `key`: os valores são armazenados pela chave, e uma nova chave começa vazia.

:::tip
Você não precisa escrever o JSON sozinho. Clique em **Baixar .json** no pacote, entregue o arquivo e a página [Personalizações](./customizations.md) a um assistente de IA e descreva o campo que você quer. Cole a resposta no editor, que a verifica antes de qualquer publicação.
:::

## Removendo um campo {#removing-a-field}

Exclua o campo do pacote (junto com os lugares em que ele é mostrado) e publique. O campo é arquivado: ele desaparece dos perfis, dos formulários e da busca, mas os valores armazenados são mantidos. Excluir um pacote inteiro funciona da mesma forma: os campos definidos somente por ele são arquivados, e os valores são mantidos. Cada pacote mantém o histórico de versões, então **Histórico / Reversão** traz de volta uma versão anterior.

## Preenchendo valores em uma pessoa {#filling-in-values-on-a-person}

Cada campo aparece onde o pacote o posiciona. Os campos transferidos da antiga tela de Campos personalizados ficam junto com os dados integrados no cadastro de cada pessoa.

1. Abra o cadastro de uma pessoa em **Pessoas**.
2. Clique no botão **Editar** à esquerda do perfil, abaixo dos dados de contato da pessoa.
3. Role até o final do formulário de edição e preencha um valor para cada campo. Cada campo mostra o controle que corresponde ao seu tipo — um seletor de data para campos de data, uma escolha sim/não para campos sim/não, uma lista de opções para campos de lista, e assim por diante.
4. Clique em **Salvar**. Os valores dos seus campos personalizados são salvos junto com os demais dados da pessoa.

De volta ao perfil, qualquer campo que tenha valor aparece abaixo dos dados de contato da pessoa. Campos deixados em branco ficam ocultos.

:::tip
O caso de uso clássico é a segurança de voluntários: crie um campo de **data** chamado *Verificação de antecedentes vence em*, registre a data de cada voluntário e depois crie uma [Lista salva](../people/lists.md) que sinalize quem já teve a data ultrapassada.
:::

## Pesquisando e criando listas com campos personalizados {#searching-and-building-lists-on-custom-fields}

Os campos personalizados são totalmente pesquisáveis:

1. Na página **Pessoas**, abra a [Busca avançada](../people/searching-people.md).
2. Expanda a categoria **Campos personalizados**.
3. Marque o campo que deseja filtrar, escolha um operador e digite um valor. Os operadores oferecidos correspondem ao tipo do campo:
   - **Caixa de texto** — contém, é igual a, começa com, termina com.
   - **Número inteiro / Decimal** — é igual a, maior que, maior ou igual a, menor que, menor ou igual a.
   - **Data** — é igual a, depois de (maior que), antes de (menor que).
   - **Sim/Não** — é igual a Sim ou Não.
   - **Múltipla escolha** — é igual a ou contém uma das opções.

Salve qualquer pesquisa por campo personalizado como uma [Lista](../people/lists.md). As listas são consultas dinâmicas, então uma lista criada com *Verificação de antecedentes vence em é anterior a hoje* verifica novamente todas as pessoas sempre que você a abre — sem nenhuma manutenção manual.

## Exibindo um campo personalizado como coluna {#showing-a-custom-field-as-a-column}

Para ver os valores de um campo para todos de uma vez, adicione-o como coluna na página **Pessoas**. Altere **Visualizar como** para **Tabela**, clique no ícone **Selecionar colunas** no cabeçalho da página, mude para a aba **Personalizados** e marque o campo. O valor de cada pessoa aparece em sua própria coluna, ao lado das colunas integradas. Veja [Exibindo campos personalizados como colunas](../people/searching-people.md#showing-custom-fields-as-columns).

## Exportando campos personalizados {#exporting-custom-fields}

O botão **Exportar** na página **Pessoas** inclui os seus campos personalizados. O arquivo `people.csv` ganha uma coluna para cada campo, posicionada depois das colunas padrão e com o nome do campo no cabeçalho. Datas são escritas em formato curto, respostas Sim/Não como *Sim* ou *Não*, e respostas de múltipla escolha pelo rótulo da opção. Veja [Exportando pela página Pessoas](../people/exporting-data.md#exporting-from-the-people-page).

## Definindo um campo personalizado por um fluxo de trabalho {#setting-a-custom-field-from-a-workflow}

Uma etapa de [fluxo de trabalho](../serving/workflows.md) pode preencher um campo personalizado para você. Adicione a ação **Definir campo** à etapa, escolha o campo em **Campos personalizados** e informe o valor. A caixa de valor corresponde ao tipo do campo: um campo Sim/Não oferece **Sim** e **Não**, e um campo de múltipla escolha oferece as suas opções. Veja [Definindo um campo](../serving/workflows.md#setting-a-field).

Se você excluir um campo personalizado usado por uma ação **Definir campo**, essa ação deixa de definir qualquer valor. O editor da etapa sinaliza isso com a mensagem *Este campo personalizado não existe mais, então nada será definido. Escolha outro campo.*

## O que acontece na mesclagem {#what-happens-on-merge}

Ao [mesclar dois cadastros de pessoas](../people/adding-people.md), os valores dos campos personalizados são transferidos automaticamente. A pessoa que você mantém conserva os próprios valores; para qualquer campo em que apenas a pessoa removida tinha um valor, esse valor é copiado, para que nada se perca.

## Artigos relacionados {#related-articles}

- [Pesquisando pessoas](../people/searching-people.md) — busca avançada, incluindo a categoria Campos personalizados, e exibição de campos personalizados como colunas
- [Listas salvas](../people/lists.md) — salve uma pesquisa por campo personalizado e execute-a novamente em tempo real
- [Personalizações](./customizations.md) — escreva o pacote que define e posiciona os seus campos
- [Funções e permissões](./roles-permissions.md) — quem pode definir campos e editar valores
- [Criando formulários](../forms/creating-forms.md) — para coleta de dados com várias perguntas, quando um formulário completo se encaixa melhor do que campos isolados
