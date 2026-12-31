---
title: "Pesquisar pessoas"
description: "Pesquise o diretório de Pessoas do B1 Admin pelo nome, ordene e escolha colunas na visualização em tabela, crie filtros com a Pesquisa avançada e exporte os resultados para CSV."
---

# Pesquisar pessoas

<div class="article-intro">

A página **Pessoas** exibe o diretório da sua igreja como uma lista pesquisável de domicílios, ou como uma tabela ordenável de pessoas individuais. Você pode encontrar rapidamente qualquer pessoa da sua congregação, personalizar as informações exibidas e exportar os resultados. Pesquisar com eficiência é essencial para as tarefas administrativas do dia a dia da igreja, como fazer o acompanhamento de visitantes, preparar listas de contatos e gerenciar os registros de membros.

</div>

## Vídeo de treinamento

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com permissão para visualizar pessoas. Consulte [Funções e permissões](roles-permissions.md) se não tiver certeza do seu nível de acesso.
- O diretório da sua igreja deve ter pessoas cadastradas. Se você ainda não adicionou ninguém, consulte [Adicionar pessoas](adding-people.md) ou [Importar dados](importing-data.md).

</div>

## Domicílios e visualizações em tabela

A página Pessoas lista o seu diretório por **domicílio**, agrupado em ordem alfabética. Cada linha mostra as fotos do domicílio, o nome dele (por exemplo, "A Família Silva") e os nomes de todos que fazem parte dele. Clique em um domicílio para abrir o perfil do responsável pelo lar, ou clique no nome de qualquer membro para abrir essa pessoa. Uma contagem acima da lista mostra quantos domicílios e pessoas estão sendo exibidos.

Use o seletor **Exibir como** acima da lista para alternar entre **Domicílios** e **Tabela**. A visualização **Tabela** lista uma pessoa por linha e é onde você pode ordenar e escolher colunas (veja abaixo). O B1 lembra a sua escolha neste dispositivo.

Na visualização **Tabela**, o status de membresia de cada pessoa aparece abaixo do nome, e cada um dos sete status tem sua própria cor, a mesma usada no perfil da pessoa. Quem tiver o papel no domicílio definido como **Filho** também exibe uma etiqueta **Filho** ao lado do status. Para marcar alguém como filho, defina o papel dele no [painel de domicílio](./adding-people.md#managing-households) do perfil.

Por padrão, a página carrega a primeira parte do seu diretório. Se houver mais pessoas, clique em **Mostrar todos os membros** abaixo da lista para carregar todas.

### Pessoas inativas e falecidas

Pessoas com status de membresia **Inativo** ou **Falecido** ficam fora da página Pessoas por padrão, para que a lista mostre as pessoas com quem você trabalha hoje. Para vê-las, ative **Incluir inativos e falecidos** ao lado do seletor **Exibir como**. O B1 lembra essa configuração neste dispositivo.

Quando uma pesquisa deixa de fora pessoas inativas ou falecidas que correspondem à busca, uma linha acima dos resultados informa isso, por exemplo **3 pessoas inativas ou falecidas também correspondem**. Clique em **Mostrar** para incluí-las. Uma pesquisa ou lista salva que filtra pelo próprio status de membresia, como uma lista de **Inativos**, sempre exibe os status que ela pede.

## Pesquisa rápida

A caixa **Encontrar um domicílio ou pessoa** no topo da página Pessoas permite localizar membros em tempo real:

1. Clique na **caixa de pesquisa** no topo da página Pessoas.
2. Comece a digitar um nome.
3. Os resultados são filtrados automaticamente enquanto você digita (há um pequeno atraso de cerca de meio segundo para que a pesquisa não seja executada a cada tecla).
4. A lista abaixo é atualizada para mostrar somente os resultados correspondentes.

Clique em **Limpar** (abaixo da caixa de pesquisa) para redefinir a pesquisa e mostrar novamente todo o seu diretório.

:::tip
Você não precisa pressionar Enter. A pesquisa é executada automaticamente depois que você para de digitar.
:::

## Ordenar resultados

Na visualização **Tabela**, as pessoas são listadas por sobrenome e depois por nome. Você pode ordenar o diretório de outra forma clicando em qualquer cabeçalho de coluna:

1. Clique em um **cabeçalho de coluna** (por exemplo, **Nome** ou **E-mail**) para ordenar por essa coluna.
2. Clique no mesmo cabeçalho novamente para inverter a ordem.

O primeiro clique ordena a coluna em ordem crescente (de A a Z, do mais jovem ao mais velho, data mais antiga primeiro), e a seta ao lado do cabeçalho indica a direção. Pessoas sem valor naquela coluna sempre aparecem por último. Isso facilita encontrar pessoas em ordem alfabética, por idade ou por qualquer outra coluna visível. O B1 lembra a ordenação neste dispositivo, então a tabela continua ordenada da mesma forma depois que você atualiza a página ou volta mais tarde.

## Personalizar colunas {#customizing-columns}

Nem toda informação precisa estar visível ao mesmo tempo. Você pode escolher quais colunas aparecem na tabela:

1. Clique no ícone **Selecionar colunas** no cabeçalho da página Pessoas. (As colunas se aplicam à visualização **Tabela**, então marcar uma coluna também muda a página para a visualização **Tabela**.)
2. Marque ou desmarque colunas para exibi-las ou ocultá-las. A aba **Padrão** oferece:
   - **Foto** e **Nome de exibição** (exibidos por padrão)
   - **Sobrenome**, **Nome** e **Nome do meio**
   - **Endereço**, **Cidade**, **Estado/Província** e **CEP**
   - **E-mail principal** e **Telefone principal** (o celular, ou o telefone residencial ou comercial quando não há celular)
   - **Data de nascimento**, **Aniversário (sem ano)** e **Idade**
   - **Gênero**, **Série**, **Escola**, **Status de membresia**, **Número de doador**, **Campus**, **Estado civil** e **Data de casamento**
   - **Observações para o crachá**
   - **Data de cadastro** — quando o registro da pessoa foi criado
   - **Possui login**, **E-mail de login** e **Login criado** -- se a pessoa tem uma conta no B1, o e-mail com que ela entra e a data em que criou a conta, que pode ser anterior ao dia em que entrou na sua igreja (disponível somente se você puder ver pessoas)
   - **Opção de exclusão** — adiciona um ícone de exclusão em cada linha (só é oferecida se você puder editar pessoas)
   O **Número de doador** vem desmarcado por padrão. Ative-o se a sua igreja numera seus contribuintes e clique no cabeçalho para ordenar por ele.
3. A tabela é atualizada imediatamente de acordo com as suas escolhas. Clique em **Concluído** (ou **Fechar**) para fechar a caixa de diálogo **Selecionar colunas**. O B1 lembra suas colunas neste dispositivo.

### Exibir campos personalizados como colunas {#showing-custom-fields-as-columns}

O seletor de colunas tem duas abas: **Padrão** reúne as colunas nativas listadas acima, e **Personalizadas** reúne os [Campos personalizados](../settings/custom-fields.md) da sua igreja, junto com as perguntas de quaisquer formulários de Pessoas. Marque um campo personalizado na aba **Personalizadas** para adicioná-lo como coluna, e o valor de cada pessoa para esse campo aparece na tabela. Os valores são exibidos da mesma forma que no perfil da pessoa — campos Sim/Não mostram *Sim* ou *Não*, campos de Múltipla escolha mostram o rótulo da opção, e datas são exibidas em formato curto. Pessoas sem valor para o campo mostram uma célula em branco.

## Exportar resultados da pesquisa

Você pode baixar os resultados da pesquisa atual como um arquivo CSV a qualquer momento:

1. Aplique as pesquisas ou filtros que desejar.
2. Clique no botão **Exportar** no cabeçalho da página Pessoas.
3. Um arquivo CSV será baixado para o seu computador, pronto para abrir no Excel, no Planilhas Google ou em qualquer aplicativo de planilhas.

Para mais detalhes sobre exportação, consulte [Exportar dados](./exporting-data.md).

:::tip
Para consultas mais avançadas — como encontrar todas as pessoas que não compareceram nos últimos três meses —, experimente o recurso [Pesquisa com IA](./ai-search.md), que permite pesquisar usando perguntas em linguagem natural.
:::

## Pesquisa avançada {#advanced-search}

A Pesquisa avançada permite criar filtros precisos combinando condições. Abra-a clicando em **Avançado** abaixo da caixa de pesquisa na página Pessoas; em seguida, expanda uma categoria e marque os campos pelos quais deseja filtrar (você pode clicar no nome do campo ou na sua caixa de seleção), escolhendo um operador e um valor para cada um. As categorias incluem **Nomes**, **Dados demográficos** (incluindo **Série** e **Escola**), **Informações de contato**, **Membresia e grupos** (status de membresia, campus, data de cadastro, possui login, participação em grupos e categoria de grupo), **Atividade** (doações e presença) e **Campos personalizados**.

Não há botão de pesquisa: os resultados são atualizados automaticamente cerca de meio segundo depois que você altera um filtro, e as pessoas precisam corresponder a todos os filtros marcados. Os filtros ativados aparecem como chips acima das categorias — clique no **x** de um chip para removê-lo, ou em **Limpar tudo** para removê-los todos. Clique em **Avançado** novamente para ocultar o painel.

**Status de membresia** permite escolher vários status de uma vez. Escolha **é qualquer um de** para encontrar pessoas com qualquer um dos status marcados (por exemplo, Membros e Frequentadores regulares juntos), ou **não é nenhum de** para encontrar todos, exceto esses status (por exemplo, todos que não são Visitantes). **Série** funciona da mesma forma, com **é qualquer uma de** / **não é nenhuma de** e uma lista de séries; **Escola** é um filtro de texto.

**Categoria de grupo** (em **Membresia e grupos**, logo após **Membro de grupo**) encontra todas as pessoas em qualquer grupo de uma categoria. Escolha uma categoria, como Células, com **é membro de**, ou use **não é membro de** para encontrar pessoas que não estão em nenhum desses grupos. Ela só aparece se você puder ver membros de grupos e os grupos da sua igreja tiverem categorias. Equipes de ministério não aparecem como categorias.

**Mês de nascimento** e **Mês de aniversário de casamento** incluem a opção **Este mês**. Uma [lista salva](./lists.md) que usa essa opção sempre acompanha o calendário, então uma lista "Aniversariantes do mês" mostra os aniversariantes de dezembro em dezembro, sem precisar ser editada.

Para encontrar pessoas novas, abra **Membresia e grupos** e marque **Data de cadastro**. O filtro começa em **nos últimos N dias** com 30 preenchido, para que você encontre todas as pessoas cadastradas no último mês com um único clique; altere o número de dias ou mude para *igual a / depois de / antes de* para escolher uma data. **Data de nascimento** e **Data de casamento** também oferecem **nos últimos N dias**. A data de cadastro só é registrada para pessoas criadas desde o final de outubro de 2026; pessoas cadastradas antes não têm data, então esse filtro não as encontra.

**Possui login** (em **Membresia e grupos**) encontra pessoas que têm uma conta no B1 (**Sim**) ou que ainda não têm (**Não**). Salve a pesquisa **Não** como uma [Lista](./lists.md) para acompanhar quem ainda precisa de um convite. Ela aparece somente se você puder ver pessoas.

### Encontrar pessoas que não fizeram doações

Em **Atividade**, marque **Doações de membros** e clique em **Configurar**. Na caixa **Tipo**, escolha:

- **fez doação (em geral)** ou **fez doação para** (escolha um **Fundo**) para encontrar contribuintes, ou
- **não fez doação (em geral)** ou **não fez doação para** (escolha um **Fundo**) para encontrar pessoas sem contribuições no período.

Defina as datas **De** e **Até** e clique em **Salvar**. O chip de filtro mostra *Sem doação: ...* para as opções "não fez". Você pode salvá-lo como uma [Lista](./lists.md) dinâmica, por exemplo "Frequentadores regulares que não contribuíram este ano". **Doações de membros** só aparece para a equipe que pode visualizar doações.

A categoria **Campos personalizados** lista os [Campos personalizados](../settings/custom-fields.md) da sua igreja — os campos de pessoa que a sua igreja define em um [pacote de personalização](../settings/customizations.md) para acompanhar informações próprias (como a data de vencimento de uma verificação de antecedentes). Os operadores oferecidos correspondem ao tipo de cada campo: campos de texto aceitam *contém / é igual a / começa com / termina com*, campos numéricos aceitam os operadores de comparação, campos de data aceitam *é igual a / depois de / antes de*, e campos Sim/Não e de Múltipla escolha permitem escolher um valor. Qualquer campo que você possa filtrar aqui pode ser salvo como uma [Lista](./lists.md) dinâmica.

## Possíveis duplicatas {#possible-duplicates}

A equipe que pode editar pessoas vê um botão **Possíveis duplicatas** na linha das listas salvas, ao lado de **Todos**. Clique nele para ver pares de registros que podem ser a mesma pessoa. O B1 lista duas pessoas como possíveis duplicatas quando têm o mesmo primeiro nome e o mesmo e-mail ou telefone, ou o mesmo primeiro nome, sobrenome e data de nascimento. (Um telefone residencial ou e-mail compartilhado, por si só, não basta — assim, cônjuges e filhos não aparecem na lista.)

Cada par mostra o nome, e-mail, telefone, data de nascimento e a data de **Cadastro** das duas pessoas, além do que elas têm em comum (por exemplo, *Mesmo e-mail, telefone*). Clique em um nome para abrir o registro dessa pessoa.

1. Clique em **Mesclar** ao lado de um par.
2. A caixa de diálogo de mesclagem abre com o registro cadastrado primeiro definido como o que deve ser mantido (se um dos dois for o seu próprio registro, o seu é mantido no lugar).
3. Resolva os campos em que os dois registros divergem e clique em **Confirmar**.

A mesclagem transfere tudo do outro registro para o que você mantém. A lista é recarregada quando a mesclagem termina. Se nenhum par for encontrado, a página diz "Nenhuma possível duplicata encontrada". Clique em **Todos** para voltar ao seu diretório.

:::tip
Depois de uma grande [importação](./importing-data.md), verifique **Possíveis duplicatas** para identificar pessoas que entraram duas vezes. Para impedir novas duplicatas à medida que forem adicionadas, consulte [Alertas de duplicidade](./adding-people.md#duplicate-warnings).
:::

## Salvar pesquisas como listas

Depois de executar uma pesquisa que retorne pelo menos uma pessoa, um botão **Salvar como lista** aparece no cabeçalho da página Pessoas (para a equipe que pode editar pessoas). Clique nele para guardar a sua consulta atual com um nome e uma categoria opcional, para que você possa recarregá-la instantaneamente em sessões futuras. Consulte [Listas salvas](./lists.md) para todos os detalhes.
