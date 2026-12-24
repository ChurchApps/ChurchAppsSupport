---
title: "Endpoints de Commons"
description: "Consulte cada rota da API Commons por trás do WorshipCommons: navegue por músicas e recursos, envie trabalhos para revisão, registre denúncias e modere a fila."
---

# Endpoints de Commons

<div class="article-intro">

O módulo Commons é o backend do [WorshipCommons](https://worshipcommons.org), uma biblioteca compartilhada de músicas e outros recursos de louvor. Ele serve o catálogo público, a biblioteca salva e a página de autor de cada usuário, o fluxo de envio e revisão, as denúncias sobre conteúdo publicado e as ferramentas de moderação.

</div>

**Caminho base:** `/commons`

## Autenticação e Acesso {#authentication-and-access}

O Commons funciona de forma diferente dos outros módulos em três pontos.

**A biblioteca não é limitada a uma igreja.** Todos veem o mesmo catálogo. Os registros pertencem ao usuário que os publicou ou enviou (o `id` do usuário no token), e não ao `churchId` do token, então qualquer token válido do ChurchApps identifica quem faz a chamada. Os IDs do Commons são textos de 11 caracteres, não UUIDs.

**O acesso anônimo é decidido rota por rota.** Nas tabelas desta página:

- **Public** significa que nenhum token é necessário. Quando uma descrição diz que o token é opcional, enviar um adiciona dados para quem faz a chamada.
- **JWT** significa que é necessário um usuário autenticado. Um token ausente ou inválido recebe `401`.

**A moderação não é uma permissão de igreja.** A coluna Permission usa estes valores:

| Permissão | Quem passa |
|------------|------------|
| — | Qualquer pessoa em uma rota Public; qualquer usuário autenticado em uma rota JWT |
| Asset publisher | O publicador principal do asset ou um dos seus corrigidores. Os demais recebem `404` |
| Submitter or reviewer | O usuário que criou o envio, ou um revisor. Os demais recebem `404` |
| Reviewer | Um administrador do servidor ou um editor musical. Os demais recebem `401` |
| Server.Admin | Somente um administrador do servidor. Um editor musical recebe `403` com `{ errors: ["Server admin required"] }`; os demais recebem `401` |

- **Administrador do servidor** é a permissão `Server.Admin` (veja [Autenticação e Permissões](./authentication.md#server-admin)), detida pelas pessoas que operam o servidor: a equipe da ChurchApps na API hospedada. Não é o papel de administrador da própria igreja, e não há permissão do Commons que uma igreja possa conceder. A verificação lê a lista de permissões dentro do JWT, então o token precisa ser um token vinculado a uma igreja que carregue `Server.Admin`, como o token que o B1Admin usa. O site do WorshipCommons autentica os usuários no nível de usuário, e esse token não traz permissões de igreja. Com ele, um administrador do servidor é tratado como um usuário comum, com duas exceções que consultam a permissão no cadastro de membros: `GET /commons/admin/status` informa `admin: true`, e `POST /commons/songs/:id/abc` e `POST /commons/submissions/:id/submit` aplicam a isenção de revisor para músicas fechadas a edições da comunidade.
- **Editor musical** é um usuário cujo id ou e-mail está listado na configuração `COMMONS_MUSIC_EDITORS` do servidor. Editores musicais podem trabalhar a fila de revisão e registrar a trava de escuta, mas uma aprovação que altera direitos precisa de um administrador do servidor: a primeira publicação de um asset novo, uma mudança em `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` ou `detail.masterLicense`, ou uma demo, stems, master ou gravação de acompanhamento adicionada.
- **Revisor** é qualquer um dos dois.

Erros de validação voltam como `{ errors: ["message"] }`, com textos simples. Muitas respostas de não encontrado e de não permitido são um objeto vazio com o código de status.

## Músicas

Caminho base: `/commons/songs`

Visões em formato de música sobre as tabelas de assets, usadas pelo site do WorshipCommons e pela busca de músicas no B1Admin. `GET /library`, as duas rotas `/:id/library`, `POST /:id/abc` e `POST /` são adaptadores sobre as rotas mais novas de [Assets](#assets) e [Envios](#submissions), mantidos para clientes que são anteriores a elas.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Lista músicas publicadas, das mais populares para as menos. `sundayReady=true` mantém somente as músicas prontas para o domingo e tem prioridade sobre `confidence` (um nível exato de confiança); `language` é um nome exato de idioma, como `English`; `q` faz uma busca sem diferenciar maiúsculas de minúsculas no título, na primeira linha ou no autor. As linhas são compactas: campos vazios são omitidos, e os arquivos aparecem como indicadores (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) e um `packageDir`, em vez de URLs |
| GET | `/lyric-index` | Público | — | As letras de todas as músicas publicadas para busca no lado do cliente: `[{ id, lyrics }]`, sem acordes, diretivas e rótulos de seção. Em cache por 5 minutos |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Verificação de duplicidade antes de enviar: até 5 músicas publicadas cujo título ou primeira linha cantada coincida, como `[{ id, title, writer }]`. Um `writer` coincidente apenas coloca um resultado mais acima no ranking. Retorna `[]` quando `title` e `firstLine` estão ambos em branco |
| GET | `/mine` | JWT | — | Músicas que quem chama publica (como publicador principal ou corrigidor) em qualquer status, das mais novas para as mais antigas, cada uma com `status` e `fileUrls` |
| GET | `/library` | JWT | — | As músicas salvas por quem chama (somente publicadas), das salvas mais recentemente para as mais antigas. Visão em formato de música de `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Uma música publicada: seus campos e o texto ChordPro, `fileUrls` (papel do arquivo para URL pública), direitos (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors` e os campos da trava de escuta. 404 quando a música não existe ou não está publicada |
| GET | `/:id/page` | Public | — | Tudo o que a página da música precisa em uma chamada: `{ song, history, family, similar }`. `song` é o conteúdo de `GET /:id`, `history` é a linha do tempo de envios aprovados, `family` são as músicas pai, irmãs e filhas ligadas por `parentSongId`, e `similar` são até 6 músicas no mesmo idioma, cada uma com um `reason` de uma frase. 404 quando não está publicada |
| GET | `/:id/chordpro` | Public | — | Baixa uma música publicada como arquivo de texto ChordPro (um anexo `.cho` com o nome do título). Conta como um download, no máximo um por endereço IP por dia. 404 quando não está publicada |
| GET | `/:id/lyrics` | Public | — | Baixa a letra de uma música publicada, sem os acordes, como anexo `.txt`. Conta como download da mesma forma. 404 quando não está publicada |
| POST | `/` | JWT | — | Envio de música em uma chamada (adaptador). Corpo: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, em que `files` pode conter `demoAudio`, `sheetPdf` e `stemsZip`, cada um como `{ name, contentType, base64 }`. `language` assume `English` por padrão e `license` assume `WC`. Cria um envio em rascunho, armazena os arquivos e o envia para revisão; se isso falhar, o rascunho é descartado. Retorna `{ id, submissionId, title, status: "pending" }`. 400 quando `title`, `chordPro` ou `certified` está ausente ou a validação falha; 409 e 429 como em `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Salva uma música publicada na biblioteca de quem chama (adaptador de `PUT /commons/assets/:id/saved`). Retorna `{ inLibrary: true }`. 404 quando o id não é de uma música publicada |
| POST | `/:id/abc` | JWT | — | Propõe uma transcrição em ABC da melodia de uma música publicada. Corpo: `{ abc }` (texto, obrigatório, com no máximo 100.000 caracteres; 400 caso contrário). Cria um envio do tipo `additionalFile` com `tune.abc` e o envia, retornando `{ id, status: "pending" }` com o id do envio. 403 quando a licença da música mantém todas as alterações com o autor e quem chama não é um de seus publicadores nem um revisor; 404 quando o id não é de uma música publicada; 409 e 429 como em `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Remove uma música da biblioteca de quem chama. Retorna `{ inLibrary: false }`. 404 quando o id não é de uma música publicada |

## Assets {#assets}

Caminho base: `/commons/assets`

Um asset é o registro público de um item da biblioteca de qualquer tipo; uma música é um asset com campos extras de música. O `status` de um asset é `pending` (nunca publicado), `published`, `unpublished` ou `removed`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Busca assets publicados. `tags` é separado por vírgulas e cada tag precisa coincidir; `q` busca no nome ou na descrição; `featured=true` mantém os assets em destaque; `sort` é `downloads`, `saves` ou `featured` (padrão: os publicados mais recentes primeiro); `pageSize` assume 50 por padrão (máximo 200). Retorna `{ assets, total, page, pageSize }`. Cada asset traz `publisherName`, `files` (cada um com um `role`) e `fileUrls` (papel do arquivo para URL pública) |
| GET | `/saved` | JWT | — | Os assets salvos por quem chama (somente publicados), dos salvos mais recentemente para os mais antigos, no mesmo formato dos resultados de busca |
| GET | `/mine` | JWT | — | Assets que quem chama publica (como publicador principal ou corrigidor) em qualquer status, dos mais novos para os mais antigos, cada um com `hasPendingSubmission` |
| GET | `/:id` | Public | — | Obtém um asset com `version` (o número de envios aprovados), `hasPendingSubmission` e, no caso de uma música, os campos da música em `detail`. Um token é opcional: com um, a resposta acrescenta `mySaved`, e os publicadores do asset e os administradores do servidor também podem lê-lo enquanto ele está `pending` ou `unpublished` (os demais recebem 404). Um asset `removed` retorna 410 com `{ removedReason }` |
| GET | `/:id/history` | Public | — | A linha do tempo de envios aprovados do asset, do mais antigo para o mais novo: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 quando o asset não existe ou ainda está `pending` |
| GET | `/:id/editable` | JWT | — | O instantâneo para começar uma edição, no formato do `payload` de um envio: `{ name, description, tags, language, license, detail }`. 404 para um asset `pending` ou `removed`; um asset `unpublished` é retornado somente a seus publicadores e revisores |
| POST | `/:id/download` | Public | — | Conta um download (no máximo um por endereço IP por dia) e retorna `{ url, downloadCount }`, em que `url` é a URL pública do arquivo `content` do asset. Um asset sem arquivo `content` retorna apenas `{ downloadCount }`. 404 quando não está publicado |
| POST | `/:id/files/:name/download` | Public | — | Conta um download da mesma forma e retorna `{ url, downloadCount }` para um arquivo ativo. `:name` é o nome armazenado do arquivo (codifique as barras na URL) ou apenas o seu nome base. 404 quando o asset não está publicado ou não tem esse arquivo |
| POST | `/:id/unpublish` | JWT | Asset publisher | Oculta um asset de quem chama: `published` passa a `unpublished`, mantendo arquivos e histórico. Retorna `{ status: "unpublished" }`. 404 quando o asset não existe ou quem chama não é um de seus publicadores; 400 quando ele não está `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Coloca de volta um asset de quem chama: `unpublished` passa a `published`. Retorna `{ status: "published" }`. 404 e 400 como em unpublish |
| PUT | `/:id/saved` | JWT | — | Salva ou remove dos salvos um asset publicado para quem chama. Corpo: `{ saved }` (booleano). Retorna `{ saved }`. 404 quando não está publicado |

## Autores

Caminho base: `/commons/authors`

Um autor é a página pública de um compositor. Um usuário pode editar a página vinculada à sua conta.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/mine` | JWT | — | A página de autor vinculada a quem chama: `{ id, name, bio, portraitUrl, links, supportLinks }`. Retorna `{}` quando quem chama não tem nenhuma |
| GET | `/by-name?name=` | Público | — | A página do autor com aquele nome exato, no mesmo formato de `/mine`. Retorna `{}` quando não existe nenhuma |
| GET | `/:id` | Public | — | Uma página de autor mais `songs`, as músicas publicadas do autor como `[{ id, title, year, language, license }]`. 404 quando o autor não existe |
| PUT | `/mine` | JWT | — | Substitui a `bio` e os `links` de quem chama. Corpo: `{ bio, links, supportLinks }`; `bio` tem no máximo 2.000 caracteres, e `links` e `supportLinks` são listas de até 5 entradas `{ label, url }` com URLs `http` ou `https`. Omita `supportLinks` para manter os armazenados. Retorna a página salva. 400 em caso de erro de validação; 404 quando nenhuma página de autor está vinculada a quem chama |

## Envios {#submissions}

Caminho base: `/commons/submissions`

Um envio é uma proposta sobre um asset: um asset novo, ou uma alteração em um asset publicado, feita pelo seu publicador ou por qualquer outra pessoa. Seu `type` é `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` ou `removal`, obtido de `payload.type` ou inferido. O ciclo de vida implementado pelo código é este:

1. **Rascunho.** `POST /` cria o envio como `draft`. Para um asset novo, também cria o asset como `pending`, com quem chama como publicador. `PUT /:id` edita o rascunho.
2. **Envio de arquivos.** Cada arquivo precisa do nome convencional do seu papel no tipo de asset, como `demoAudio.mp3` ou `tune.abc`. Chame `POST /:id/postUrl` com o nome. Quando o servidor usa armazenamento S3, a resposta é um post de formulário pré-assinado: envie os `fields` e o arquivo para a `url`, depois registre o arquivo com `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Quando o servidor armazena os arquivos em disco, a resposta aponta para `POST /:id/upload/:name` com `authRequired: true`: envie o mesmo formulário multipart para lá com o token bearer, e a API armazena e registra o arquivo em uma única etapa. Um arquivo de até 1 MB pode pular as duas opções e ir embutido como `base64` em `POST /:id/files`. Os envios ficam privados até a aprovação.
3. **Envio para revisão.** `POST /:id/submit` valida o conteúdo e os arquivos conforme o tipo de asset e passa o envio para `pending`. Apenas um envio por asset pode estar pendente, um usuário pode ter 5 pendentes ao mesmo tempo, e um usuário pode enviar 20 envios que criam um asset novo (`new`, `translation`, `arrangement`) no total, a menos que o servidor defina outro limite para esse usuário.
4. **Revisão.** Um revisor aprova, pede alterações ou rejeita (veja [Administração (Moderação)](#admin-moderation)). Aprovar define `approved`, torna ativos os campos e arquivos propostos e publica o asset; um `removal` aprovado despublica o asset; e uma edição de um asset despublicado o mantém despublicado. Pedir alterações devolve o envio para `draft` com a observação do revisor em `reviewNote`, com os arquivos mantidos, para ser editado e enviado de novo. Rejeitar define `rejected` e exclui os arquivos propostos, junto com o asset se ele nunca foi publicado.
5. **Retirada.** `POST /:id/withdraw` leva um envio pendente de volta para `draft`, e `DELETE /:id` descarta um rascunho. O status `withdrawn` é definido somente pelo sistema, nos envios abertos de um asset que é retirado do ar.

O autor do envio recebe um e-mail quando um envio é recebido, aprovado, devolvido para alterações ou rejeitado. Uma tarefa noturna exclui os rascunhos criados há mais de 14 dias.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/mine?status=` | JWT | — | Os envios de quem chama, dos mais novos para os mais antigos, filtrados opcionalmente por `status`. Cada linha acrescenta `assetType`, `assetName` e `assetStatus` do asset, além de `isNewAsset` e `isThirdParty` (quem chama não é um dos publicadores do asset) |
| GET | `/licenses` | JWT | — | Ids de licença concedidos a quem chama além da lista padrão do tipo de asset, como um array de textos (`[]` quando quem chama não tem concessões) |
| GET | `/:id` | JWT | Submitter or reviewer | Obtém um envio em qualquer status, com `submittedByName`, o `assetType`, `assetName` e `assetStatus` do asset, `isNewAsset`, `isThirdParty`, `files` (os arquivos propostos, cada um com uma `url` assinada válida por 2 horas, exceto quando propõe uma remoção) e `live` (o asset atual com seus `files`, `fileUrls` e `payload` editável). 404 quando não existe ou pertence a outra pessoa |
| GET | `/:id/preview?token=` | Public | — | O mesmo conteúdo de `GET /:id`, para a prévia do produto incorporada à tela de revisão, que não envia sessão. Exige o `token` assinado do `previewUrl` retornado por `GET /commons/admin/submissions/:id` (válido por 2 horas); 404 sem um token válido |
| POST | `/` | JWT | — | Inicia um rascunho. Corpo: `{ assetType, payload, note }` para um asset novo, ou `{ assetId, payload, note }` para propor uma mudança em um existente. `payload` é `{ name, description, tags, language, license, type, detail }`, em que `detail` guarda os campos próprios do tipo de asset. Retorna `{ submissionId, assetId, status: "draft" }`. 400 quando não são enviados nem um `assetId` nem um `assetType` conhecido; 404 quando o asset não existe ou foi removido |
| PUT | `/:id` | JWT | Submitter or reviewer | Atualiza um rascunho. Corpo: `{ payload, note }`; um `payload` enviado substitui o armazenado por inteiro. Retorna 204. 400 quando o envio não é um `draft` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Obtém as instruções de envio de um arquivo de um rascunho. Corpo: `{ name, contentType }`; `name` precisa ser um nome de arquivo aceito pelo tipo de asset (400 caso contrário). Retorna `{ url, fields, method: "POST" }`: com armazenamento S3, um post de formulário pré-assinado que expira em 1 hora e é limitado ao tamanho máximo daquele arquivo; com armazenamento em disco, a URL `upload/:name` e `authRequired: true`. 400 quando o envio não é um `draft` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Envia um arquivo de um rascunho pela API: dados de formulário multipart com um único campo `file`, de até 50 MB (413 acima disso). Armazena o arquivo como pendente, registra-o e retorna o registro do arquivo. 400 quando `file` está ausente ou vazio, quando `:name` não é aceito para o tipo de asset, ou quando o envio não é um `draft` |
| POST | `/:id/files` | JWT | Submitter or reviewer | Registra um arquivo proposto em um rascunho. Corpo: `{ name, sizeBytes, contentHash }` após um envio pré-assinado, `{ name, action: "remove" }` para propor a remoção de um arquivo ativo, ou `{ name, contentType, base64 }` para enviar embutido (limite de 1 MB). O `action` armazenado é `replace` quando existe um arquivo ativo com esse nome, caso contrário `add`. Retorna o registro do arquivo `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 para um nome que o tipo de asset não aceita, para a remoção de um arquivo que não está ativo, ou para um envio que não é um `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Envia um rascunho para revisão: `draft` passa a `pending`. Retorna `{ status: "pending" }`. 400 com todos os problemas de validação listados em `errors` (campos obrigatórios, licença, declarações, regras de arquivo, um arquivo registrado que nunca foi enviado); 409 quando um arquivo idêntico já está publicado em outro asset, ou quando outro envio do mesmo asset está pendente; 429 quando quem envia já tem 5 envios pendentes ou atingiu o limite de assets novos |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Leva um envio pendente de volta para `draft`, para que possa ser editado ou excluído. Retorna `{ status: "draft" }`. 400 quando não está `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Remove um arquivo proposto de um rascunho, tanto o registro quanto o envio pendente. Retorna 204. 400 quando o envio não é um `draft` |
| DELETE | `/:id` | JWT | Submitter or reviewer | Exclui um rascunho e seus arquivos propostos. Se o asset nunca foi publicado e não tem outro envio aberto, o asset também é excluído. Retorna 204. 400 quando o envio não é um `draft` |

## Denúncias

Caminho base: `/commons/reports`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/` | Public | — | Registra uma denúncia sobre conteúdo da biblioteca. Um token é opcional. Corpo: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (o que está sendo denunciado) e `details` são obrigatórios; `reason` é `copyright` (o padrão), `ai`, `policy`, `quality` ou `other`; uma denúncia de direitos autorais também exige `name`, `email`, `signature` e `reporterRole`. Um usuário autenticado que envia `reporterRole: "writer"` registra um pedido de autor: somente `assetId` e `details` são obrigatórios, e `reason` é `copyright` a menos que `other` seja enviado. Retorna `{ id }` e envia um e-mail de confirmação ao endereço da denúncia. 400 quando um campo obrigatório está ausente; 429 após 3 denúncias em uma hora de um mesmo endereço IP ou de um mesmo e-mail (não aplicado quando a API roda em seu ambiente `dev`) |

Administradores do servidor listam, assumem e resolvem as denúncias pelas rotas de administração abaixo.

## Administração (Moderação) {#admin-moderation}

Caminho base: `/commons/admin`

A API de moderação por trás da aba Commons da página Server Admin do B1Admin. As linhas são agrupadas da forma como essa tela é organizada: a fila de revisão, as denúncias, os assets e a manutenção. Veja [Autenticação e Acesso](#authentication-and-access) para o significado de Reviewer e Server.Admin e para o motivo de algumas rotas aqui serem Public.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/status` | Public | — | Informa a um cliente quais ferramentas de moderação mostrar, sem provocar um 401. Retorna `{ admin: false, musicEditor: false }` para visitantes anônimos e usuários comuns, e `{ admin, musicEditor, pendingCount }` para um administrador do servidor ou editor musical |
| GET | `/types` | Public | — | O registro de tipos de asset: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | A fila de revisão de todos os tipos de asset: envios no `status` (padrão `pending`), com a maior pontuação de triagem primeiro e depois os mais antigos, 100 por página. Filtre por `product` ou `assetType`. As linhas omitem `payload` e acrescentam `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate` e, para músicas, um resumo `song` |
| GET | `/submissions/:id` | JWT | Reviewer | Detalhe de revisão de um envio: o envio com seus `files` propostos (URLs assinadas), o asset `live` (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` em relação à versão ativa), `qualityDetail`, `submitterStats`, os `detailFields` e `attestations` do tipo de asset, e um `previewUrl` quando o tipo tem uma prévia do produto. 404 quando o envio ou o asset dele não existe |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Aprova um envio pendente e o publica. Corpo opcional: `{ note, declineFiles }`, em que `declineFiles` é `[{ name, reason }]` com os arquivos propostos a deixar de fora. Retorna `{ status: "approved", assetId, declined }`. 400 quando o envio não está `pending`, o asset foi removido ou `declineFiles` é inválido; 403 quando um editor musical aprova uma mudança de direitos |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Devolve um envio pendente para `draft` com uma observação para quem enviou. Corpo: `{ note }` (obrigatório; os primeiros 500 caracteres são mantidos). Nada é publicado nem descartado. Retorna `{ status: "draft" }`. 400 sem observação; 404 para um envio desconhecido; 409 quando não está `pending` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Rejeita um envio pendente. Corpo: `{ reason, note }`, ambos obrigatórios; `reason` é `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` ou `other`. Exclui os arquivos propostos e, quando nada foi publicado, o asset. Retorna `{ status: "rejected" }`. 400 quando um campo está ausente ou o envio não está `pending` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Serve um envio pendente aos players e às tags de imagem de revisão, que não enviam token. Funciona somente com os valores `exp` e `sig` de uma `url` de arquivo assinada (emitida quando o servidor armazena arquivos em disco, válida por 2 horas) e enquanto o envio está `draft` ou `pending`; caso contrário, 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Lista as denúncias, das mais antigas para as mais novas, filtradas opcionalmente por `status` (`open`, `reviewing`, `resolved`) e `reason`. Cada linha acrescenta o `assetName` e o `assetStatus` do asset vinculado |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Assume uma denúncia aberta: `open` passa a `reviewing`, com quem chama como `reviewedBy`. Retorna `{ status: "reviewing" }`. 400 quando a denúncia não está `open` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Resolve uma denúncia. Corpo: `{ resolution, action, note }`; `resolution` é `upheld`, `dismissed` ou `duplicate`, e `action` é `none` (o padrão), `unpublish` ou `remove`, aplicado ao asset vinculado. Envia um e-mail a quem denunciou e aos publicadores do asset quando ele é retirado do ar. Retorna `{ status: "resolved" }`. 400 para um valor desconhecido, uma denúncia já resolvida ou uma ação em uma denúncia sem asset vinculado |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Navega pelos assets em qualquer status, do modificado mais recentemente para o mais antigo, 100 por página. `q` busca parte do nome ou um id exato de asset. Cada linha acrescenta `publishers` (`[{ id, name }]`), `publisherName` e `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Substitui os publicadores de um asset. Corpo: `{ userIds }`, uma lista de até 20 ids de usuário; o primeiro se torna o publicador principal e os demais, corrigidores. Retorna `{ publishers: [{ id, name }] }`. 400 para uma lista malformada |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Oculta um asset publicado: `published` passa a `unpublished` com o motivo `policy`, mantendo arquivos e histórico. Retorna `{ status: "unpublished" }`. 400 quando não está `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Coloca de volta um asset despublicado: `unpublished` passa a `published`. Retorna `{ status: "published" }`. 400 quando não está `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Retira um asset do ar em definitivo. Corpo: `{ reason }`, `copyright` ou `policy`. Exclui os arquivos dele, marca os envios abertos como `withdrawn` e define o status como `removed`; o id é mantido para que `GET /commons/assets/:id` responda 410 com o motivo. Retorna `{ status: "removed" }`. 400 para qualquer outro motivo ou para um asset já removido |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Alterna a flag `featured` do asset. Retorna `{ featured }` com o novo valor |
| GET | `/authors?q=` | JWT | Server.Admin | Pesquisa autores pelo nome: `[{ id, name, userId, userName }]`, em que `userId` é a conta vinculada ou null. `q` precisa de pelo menos 2 caracteres; caso contrário, `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Vincula uma conta a um autor para que essa pessoa possa editar a página do autor, ou desvincula. Corpo: `{ name, userId }`, com `userId: null` para desvincular. Retorna `{ id, name, userId, userName }`. `400` para um nome ausente ou id malformado, `404` quando o autor ou a conta não é encontrado, `409` quando o vínculo conflita com um já existente |
| POST | `/songs/:id/listen` | JWT | Reviewer | Registra a trava de escuta de uma música. Corpo: `{ keys }`, uma lista de até 12 nomes de tom, como `G`, `Bb` ou `F#m`. A música passa a `sunday-ready` quando os tons cobrem todos os tons publicados e a música disponibiliza partitura, acordes e slides; uma lista vazia limpa o registro e restaura o nível calculado. Retorna o detalhe da música. 400 para uma lista inválida; 404 quando a música não existe ou foi removida |
| POST | `/sync-audio` | JWT | Server.Admin | Manutenção, sem corpo. Para cada música publicada que já tem uma saída de áudio registrada, lista a pasta `output/audio` da música no armazenamento e registra qualquer arquivo `.zip` ou `.m4a` ali que ainda não tenha registro. Retorna `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Manutenção, para o job de publicação do pipeline de conteúdo depois que ele envia os arquivos gerados de uma música. Corpo: `{ ids }`, de 1 a 20 ids de música (400 caso contrário). Para cada música, registra os arquivos gerados encontrados na pasta `output/` do pacote, descarta os registros de arquivos gerados que não existem mais e preenche `scoreSource`, `confidence`, `singTimeSeconds` e um `bpm` ou `songKey` em branco a partir deles. Retorna um mapa de id da música para `{ added, removed }`, ou `null` para uma música sem pacote a ler. Na primeira vez em que os arquivos gerados de uma música são registrados, quem enviou recebe o e-mail de aprovação que a aprovação havia retido |
| POST | `/score-missing` | JWT | Server.Admin | Manutenção, sem corpo. Executa o avaliador de qualidade com LLM em até 8 músicas que não têm pontuação de qualidade, ou que têm apenas uma pontuação heurística de completude, e armazena o resultado como pontuação de triagem somente para revisores. Retorna `{ scored, remaining }`; `remaining` é 1 enquanto ainda houver músicas aguardando, então repita a chamada até que seja 0. 503 quando o servidor não tem uma chave de API de LLM configurada |

As três rotas de manutenção reparam ou preenchem dados e não fazem parte da moderação normal. Somente um administrador do servidor pode executá-las, e um editor musical recebe `403`. Nada na API chama `sync-audio` ou `score-missing` em um agendamento; ambas são seguras para repetir. `sync-output` também roda sem chamada: um temporizador aplica a mesma sincronização a cada 30 minutos às músicas publicadas aprovadas nos últimos 7 dias.

## Páginas Relacionadas

- [Commons de Conteúdo](../../architecture/commons.md) — O modelo de dados dos assets, o ciclo de vida dos envios e onde a moderação fica
- [Referência de Endpoints](./index.md) — URL base, convenções de requisição e o índice de módulos
- [Autenticação e Permissões](./authentication.md) — Fluxo de login, JWT e o modelo de permissões
- [Visão geral do WorshipCommons](../../../worship-commons/index.md) — Como a biblioteca aparece para igrejas e autores
