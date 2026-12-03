---
title: "Lotes em massa"
description: "Revise as importações em massa e as ações em massa de pessoas executadas no B1 Admin, veja quais registros cada uma alterou e desfaça um lote em até 30 dias."
---

# Lotes em massa

<div class="article-intro">

Cada alteração em massa no B1 Admin é registrada como um **lote**: uma importação feita pela ferramenta B1 Transfer, uma atualização ou exclusão em massa de pessoas, ou a adição e remoção de muitos membros de grupos de uma só vez. A página **Lotes** lista todos eles, mostra exatamente quais registros cada um alterou e permite desfazer um lote que deu errado, restaurando os registros afetados ao estado anterior.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Editar configurações da igreja** (na seção **Conteúdo** das permissões de uma função). Ela abre o menu **Configurações**, incluindo **Lotes**. Veja [Funções e Permissões](./roles-permissions.md).
- Estes não são lotes de doações. Os lotes de ofertas e depósitos ficam em **Doações > Lotes**; veja [Lotes de doações](../donations/batches.md).

</div>

## Abrindo a página de Lotes

1. Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin) e expanda **Configurações**.
2. Clique em **Lotes**. Você também pode ir direto para **/settings/batches**, ou digitar "batch jobs" ou "bulk edits" na busca do menu Jump.

A página tem o título **Lotes** com o subtítulo *Revise e desfaça importações e ações em massa*. Ela lista os 500 lotes mais recentes, do mais novo para o mais antigo. Até que uma ação em massa ou importação seja executada, ela mostra **Nenhum lote encontrado**.

## O que cria um lote

| Onde | O que você fez | Rótulo do lote | Origem |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Importou pessoas, grupos, doações, presenças ou formulários para o seu **Banco de dados do B1** | *Importação de `<origem>` `<data>`* (por exemplo, *Importação de Breeze 24/11/2026*) | `import` |
| [Ações em massa de pessoas](../people/bulk-editing.md) | **Definir situação de membro**, **Definir estado civil**, **Definir gênero**, **Definir exclusão do diretório** ou **Definir campus** | *Atualização em massa de N pessoas* | `bulk-update` |
| [Ações em massa de pessoas](../people/bulk-editing.md) | **Excluir** pessoas selecionadas | *Exclusão em massa de N pessoas* | `bulk-delete` |
| [Ações em massa de pessoas](../people/bulk-editing.md) | **Adicionar a grupo** | *Adicionar N membros de grupo* | `bulk-add` |
| [Ações em massa de pessoas](../people/bulk-editing.md) | **Remover do grupo** | *Remover N membros de grupo* | `bulk-remove` |

**Definir campo personalizado** e **Adicionar ao fluxo de trabalho** em massa não criam lote, nem as alterações feitas em um registro de cada vez. Essas aparecem no [Log de auditoria](../reports/audit-log.md) como entradas comuns.

:::info
Uma importação só é registrada como lote quando a ferramenta de transferência consegue acessar o B1 no início da importação. Se não conseguir, a importação ainda é executada, mas não aparece aqui e não pode ser desfeita por esta página.
:::

## Lendo a lista

Cada linha mostra:

- **Rótulo** -- o que o lote fez, conforme listado acima.
- **Origem** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add` ou `bulk-remove`.
- **Situação** -- **aberto** enquanto a ação ainda está em execução, **concluído** quando termina, **desfeito** após uma reversão bem-sucedida, **parcial** quando uma reversão restaurou alguns registros, mas ignorou ou falhou em outros, ou **falhou**.
- **Itens** -- quantos registros o lote alterou.
- **Criado** -- a data e a hora em que foi executado.
- **Criado por** -- o ID da conta de usuário que o executou.
- **Ações** -- **Ver resultados** e, para lotes com situação **concluído**, **Desfazer**.

## Vendo o que um lote alterou

Clique em **Ver resultados** em uma linha. A caixa **Resultados do lote** lista cada entrada de auditoria que o lote gravou, uma linha por registro, com a **Data**, a **Ação** (como *Pessoa salva* ou *Membro de grupo excluído*), o **Tipo de entidade** e o **ID da entidade**. Se o lote não gravou nada, a caixa mostra **Nenhum registro neste lote**. Clique em **Fechar** quando terminar.

Para ver os valores antigos e novos de um desses registros, abra o [Log de auditoria](../reports/audit-log.md) e expanda a entrada correspondente.

## Desfazendo um lote

Desfazer devolve cada registro tocado pelo lote ao estado que tinha logo antes da execução: os registros criados pelo lote são excluídos, os registros alterados recebem de volta os valores anteriores, e os registros excluídos são restaurados.

1. Na linha do lote, clique em **Desfazer**. A opção só aparece para lotes com situação **concluído**, e somente em até **30 dias** após a execução do lote.
2. Leia o aviso: *Registros modificados desde a criação deste lote serão ignorados. Isso não pode ser revertido.* A caixa então pergunta *Desfazer o lote "`<rótulo>`"? Isso restaurará os registros afetados ao estado anterior ao lote.*
3. Clique em **Desfazer**. O botão mostra **Desfazendo...** enquanto trabalha; deixe a caixa aberta até que termine.

Quando terminar, a caixa informa o que aconteceu:

- **N registro(s) restaurado(s).** -- mostrado em verde quando tudo foi devolvido, ou em âmbar quando algo foi ignorado ou falhou.
- **Ignorados (N)** -- registros que alguém editou depois que o lote foi executado. O B1 não os altera, para que a reversão não sobrescreva a alteração mais recente. Cada um é listado pelo tipo de entidade e ID para que você possa revisá-lo manualmente.
- **Falhas (N)** -- registros que o B1 não conseguiu restaurar, com o motivo. As causas mais comuns são uma entrada de auditoria cujos detalhes eram grandes demais para serem guardados (aparece como *snapshot truncado*; o Log de auditoria marca essas como *Os detalhes foram truncados e esta entrada não pode ser desfeita*) ou um tipo de registro que não pode ser revertido.

Clique em **Fechar**. A situação do lote muda para **desfeito** quando tudo foi restaurado, ou para **parcial** quando algo foi ignorado ou falhou. Cada registro restaurado também recebe uma entrada *desfeito* própria no Log de auditoria, para que a própria reversão fique rastreável.

:::warning
A reversão em si é permanente: não existe "refazer". Use **Ver resultados** primeiro para confirmar que este é o lote que você quer, e lembre-se de que um registro que alguém tocou desde o lote é ignorado, em vez de restaurado.
:::

:::tip
Depois de uma importação grande que veio errada (pessoas duplicadas, situação de membro incorreta, uma coluna mal mapeada), desfaça o lote da importação aqui, corrija o arquivo de origem e execute a importação novamente, em vez de excluir as pessoas manualmente. Para pessoas que entraram duas vezes em importações separadas, use [Possíveis duplicatas](../people/searching-people.md#possible-duplicates).
:::

## Artigos relacionados

- [Log de auditoria](../reports/audit-log.md) -- o histórico completo de alterações do qual vem cada entrada de lote
- [Edição em massa de pessoas](../people/bulk-editing.md) -- as ações que criam lotes de atualização, exclusão, adição e remoção em massa
- [Importando dados](../people/importing-data.md) -- as importações do B1 Transfer que criam lotes de importação
- [Lotes de doações](../donations/batches.md) -- lotes de ofertas em Doações, que são outra coisa
