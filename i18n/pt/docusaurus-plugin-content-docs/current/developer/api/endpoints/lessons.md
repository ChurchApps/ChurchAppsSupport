---
title: "Endpoints da API do Lessons"
description: "Referência de endpoints da API do Lessons, por trás do Lessons.church: programas, estudos, lições, feeds de locais, playlists, arquivos, salas de aula e cronogramas."
---

# Endpoints da API do Lessons

<div class="article-intro">

A API do Lessons (LessonsApi) é o backend do [Lessons.church](https://lessons.church). Ela guarda a biblioteca de currículos (programas, estudos, lições e seus locais), os arquivos e vídeos anexados a eles e as salas de aula e cronogramas de cada igreja. É um serviço separado da API principal do ChurchApps: tem URL base e banco de dados próprios, e suas rotas não têm prefixo de módulo (`/programs`, não `/lessons/programs`).

</div>

## URL Base

| Ambiente | URL |
|----------|-----|
| Desenvolvimento local | `http://localhost:8090` |
| Produção | `https://api.lessons.church` |

Os caminhos desta página são anexados diretamente à URL base, por exemplo `https://api.lessons.church/programs/public`. Não há instância de demonstração nem de homologação hospedada deste serviço.

A API principal não serve estas rotas. A única ponte é o seu [servidor MCP](../mcp.md): um `api_call` cujo caminho começa com `/lessons/` é encaminhado a este serviço com esse prefixo removido (`/lessons/programs/public` chega a `/programs/public`), usando um JWT de 15 minutos assinado para o usuário que fez a chamada.

## Autenticação e Permissões

O serviço aceita o mesmo JWT que a API principal emite. Ele verifica o token `Authorization: Bearer` com o segredo JWT compartilhado e lê diretamente do token o usuário, a igreja, os IDs de grupo e as permissões. Ele não tem endpoint de login próprio, então faça o login pela API principal (veja [Autenticação e Permissões](./authentication.md)) e envie esse token para cá. Chaves de API (`cak_...`) não são aceitas diretamente; para elas, use a ponte MCP acima.

A coluna **Auth** significa:

- **Public** — o handler roda de forma anônima. Nenhum token é necessário.
- **JWT** — envie o JWT como token bearer. O handler lê quem faz a chamada a partir do token e limita o trabalho à igreja do token.

Duas permissões são verificadas. Ambas são comparações literais de texto com a lista de permissões do token; não há atalho para administrador de domínio, então o token precisa conter a própria permissão.

| Permissão | Armazenada como (API / tipo de conteúdo / ação) | Usada para |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Criação do currículo: programas, estudos, lições, locais, seções, papéis, ações, pacotes, recursos, arquivos, vídeos, add-ons, planos anuais, provedores |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | As salas de aula, cronogramas, personalizações e provedores externos da própria igreja. No editor de papéis aparece como **Edit Schedules** no grupo **Lessons** |

Uma verificação de permissão que falha retorna `401` com um objeto vazio. Este serviço não usa `403`.

## Convenções de Requisição

- **Content-Type:** os corpos de requisição e resposta são `application/json`
- **Escopo por igreja:** as rotas autenticadas obtêm a igreja a partir do token. Rotas `public` que precisam de uma igreja a recebem no caminho (`/classrooms/public/church/:churchId`)
- **Salvamento em lote:** todo `POST` que salva um recurso recebe um **array**. Itens sem `id` são criados e recebem um ID gerado de 11 caracteres; itens com `id` são atualizados. As atualizações só alteram linhas que pertencem à igreja de quem faz a chamada
- **Imagens:** o campo `image` de programas, estudos, lições e add-ons aceita uma URL `data:image/...` ao salvar. O servidor armazena a imagem (como arquivo `.png`) e substitui o campo pela URL dela
- **Erros:** erros não tratados e rotas desconhecidas retornam `{ error: { message, status, timestamp, path } }`. Um handler que lê um parâmetro de consulta obrigatório (como `ids`) sem encontrá-lo falha dessa forma, com `500`

## Hierarquia de Conteúdo

O currículo é aninhado. Um **provedor** (a organização que publica, pertencente a uma igreja) tem **programas**; um programa tem **estudos**; um estudo tem **lições**. Uma lição tem **locais**, que são variações nomeadas da lição e guardam cada uma o próprio conteúdo. Um local se divide em **seções**, uma seção em **papéis** nomeados, e um papel em **ações** ordenadas. Uma ação tem um `actionType` (o código dá tratamento especial a `Say`, `Do`, `Play`, `Download` e `Add-on`) e pode apontar para um recurso, um asset, um vídeo externo ou um add-on. Essa hierarquia é o motivo de a maioria das rotas ser indexada pelo ID do pai: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

A mídia fica pendurada na mesma árvore. Um **pacote** é anexado a um item de conteúdo, como um programa, estudo ou lição (`contentType` mais `contentId`), e é compactado em um único download. Um pacote contém **recursos**; um recurso tem **variantes** (versões alternativas do recurso inteiro, como a cópia `WEBM` gerada para os players) e **assets** (arquivos individuais ordenados dentro dele), cada um apontando para um registro de **arquivo**. **Vídeos externos** são vídeos hospedados por um provedor de vídeo externo (o código se integra ao Vimeo), e **add-ons** são um catálogo compartilhado de itens extras que uma ação pode referenciar.

Do lado de quem consome, uma igreja tem **salas de aula**; cada sala tem **cronogramas** datados que apontam para um local, ou para uma lição de um **provedor externo** (um URL de catálogo de terceiros que a igreja cadastrou). **Personalizações** permitem a uma igreja ocultar ou reordenar as seções, papéis e ações de um local sem alterar o conteúdo do publicador. **Planos anuais** são uma lista ordenada de semanas do publicador, cada uma apontando para uma lição.

## O que significa "público"

Rotas com `public` no caminho rodam de forma anônima e ignoram o filtro de igreja. Se elas também filtram por uma flag de publicado depende do nível:

- **Programas, estudos, lições e planos anuais** têm uma flag `live`, e suas rotas `public` retornam apenas linhas em que `live` é verdadeiro (a única exceção está indicada em `GET /lessons/public/tree`). Rotas que partem da lista completa de programas (a própria lista de programas, as árvores de biblioteca e catálogo e a exportação de busca) também exigem que o provedor do programa esteja ativo.
- **Locais, seções, papéis, ações, add-ons, vídeos externos, provedores, salas de aula, cronogramas e personalizações** não são filtrados por flag de publicado. Suas rotas `public` retornam linhas pelo ID ou pelo ID do pai, como estão. As rotas de feed e de playlist são a exceção: verificam se a lição pai (e, para os feeds, o estudo) está ativa, como indicado em cada linha.

As seções abaixo começam com as rotas que os aplicativos leem de forma anônima (de programas até ações, depois add-ons, planos anuais, provedores e busca), continuam com os recursos de autoria (pacotes, recursos, arquivos, vídeos, downloads), depois os recursos do lado da igreja (salas de aula, cronogramas, personalizações, provedores externos) e terminam com as rotas internas e de manutenção.

## Programas

Caminho base: `/programs`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public` | Public | — | Lista os programas ativos cujo provedor também está ativo, ordenados por `sort` |
| GET | `/public/:id` | Public | — | Obtém um programa ativo pelo ID |
| GET | `/public/slug/:slug` | Public | — | Obtém um programa ativo pelo slug. Retorna `{}` quando nenhum programa ativo tem esse slug |
| GET | `/public/tree` | Public | — | A biblioteca ativa inteira como árvore para os players: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Cada nó é `{ id, name, description, image, children }`; os nós de local na parte de baixo trazem `apiUrl` (`/venues/playlistNew/:venueId`) em vez de filhos |
| GET | `/` | JWT | Lessons.Edit | Lista os programas da igreja, ativos ou não |
| GET | `/:id` | JWT | — | Obtém um dos programas da igreja pelo ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Lista os programas da igreja de um provedor |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza programas (lote). Cada item: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Um programa novo é vinculado automaticamente ao provedor da igreja; um `providerId` no corpo é ignorado. 404 se um `id` existente enviado com uma nova imagem não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um programa. 404 se não for da igreja; 400 com `{ errors }` enquanto ele ainda tiver estudos ou arquivos. Retorna `{ id }` |

### Exemplo: listar programas públicos

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Estudos

Caminho base: `/studies`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public` | Public | — | Lista todos os estudos ativos |
| GET | `/public/:id` | Public | — | Obtém um estudo ativo pelo ID |
| GET | `/public/ids?ids=` | Public | — | Estudos ativos para IDs separados por vírgula. `ids` é obrigatório |
| GET | `/public/program/:programId` | Public | — | Estudos ativos de um programa, ordenados por `sort`. Cada linha tem um `lessonCount`, que conta todas as lições do estudo, ativas ou não |
| GET | `/public/programs?ids=` | Public | — | Estudos ativos para IDs de programa separados por vírgula, ordenados por `sort`. Retorna `[]` quando `ids` está ausente |
| GET | `/public/slug/:programId/:slug` | Public | — | Obtém um estudo ativo pelo ID do programa e pelo slug. Retorna `{}` quando nenhum corresponde |
| GET | `/` | JWT | Lessons.Edit | Lista os estudos da igreja, ordenados por `sort` |
| GET | `/:id` | JWT | — | Obtém um dos estudos da igreja pelo ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Os estudos da igreja em um programa, ativos ou não, ordenados por `sort` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza estudos (lote). Cada item: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 se `programId`, ou um `id` existente enviado com uma nova imagem, não for da igreja. `programId` é gravado somente na criação; uma atualização não move um estudo para outro programa |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um estudo. 404 se não for da igreja; 400 com `{ errors }` enquanto ele ainda tiver lições ou arquivos. Retorna `{ id }` |

## Categorias de Estudos

Caminho base: `/studyCategories`

As linhas de categoria agrupam os estudos de um programa sob títulos nomeados. Cada linha é `{ id, programId, studyId, categoryName, sort }`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/program/:programId` | Public | — | Todas as linhas de categoria de um programa, ordenadas por `sort`. Nenhum filtro `live` é aplicado |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | Os nomes de categoria distintos usados em um programa, como um array ordenado de textos |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | As linhas de uma categoria em um programa, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza linhas de categoria (lote). Todo `programId` e `studyId` precisa pertencer à igreja, caso contrário 404. Após salvar, a categoria nomeada no primeiro item é renumerada a partir de 0, na ordem atual |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma linha de categoria. 404 se ela não existir ou se o programa não for da igreja |

## Lições

Caminho base: `/lessons`

"Dados expandidos da lição" abaixo significa `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, em que cada local traz suas `sections`, cada seção traz suas `roles` e cada papel traz suas `actions`; pacotes e add-ons trazem seu `file`, e recursos trazem suas `variants` e `assets`, com os arquivos.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/tree?providerId=` | Public | — | O catálogo como JSON aninhado: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Os nomes das lições são `name: title`; as lições também trazem `bottomLine`, `verse`, `parentQuestion` e `parentNote`, e o `apiUrl` de cada local é a URL absoluta do seu `/venues/public/feed/:id`. Apenas estudos e lições ativos. Sem `providerId`, os programas são os ativos com provedor ativo; com `providerId`, todos os programas desse provedor são retornados e a flag `live` do programa não é verificada |
| GET | `/public/actionTree?providerId=` | Public | — | A mesma árvore, detalhada até as ações: programas, estudos, lições, locais, seções e depois `actions` como `{ id, name, actionType, roleName }` (`name` são os primeiros 50 caracteres do conteúdo da ação). Ramos sem ações são omitidos. `providerId` se comporta como em `/public/tree` |
| GET | `/public/:id` | Public | — | Dados expandidos de uma lição ativa. 404 se a lição ou o estudo dela não estiver ativo |
| GET | `/public/ids?ids=` | Public | — | Lições ativas para IDs separados por vírgula. `ids` é obrigatório |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Dados expandidos da lição, encontrados pelos três slugs. Retorna `{}` quando o programa, o estudo ou a lição não existe ou não está ativo |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | A mesma busca, retornada como `{ venues }` com cada local no formato de feed (veja `/venues/public/feed/:id`). Links de vídeo expirados são renovados antes. Retorna `{}` quando nada ativo corresponde |
| GET | `/public/studies?ids=` | Public | — | Lições ativas para IDs de estudo separados por vírgula, ordenadas por `sort`. Retorna `[]` quando `ids` está ausente |
| GET | `/public/study/:studyId` | Public | — | Lições ativas de um estudo, ordenadas por `sort` |
| GET | `/` | JWT | Lessons.Edit | Lista as lições da igreja, ordenadas por `sort` |
| GET | `/:id` | JWT | — | Obtém uma das lições da igreja pelo ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | As lições da igreja em um estudo, ativas ou não, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza lições (lote). Cada item: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 se `studyId`, ou um `id` existente enviado com uma nova imagem, não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma lição. 404 se não for da igreja; 400 com `{ errors }` enquanto ela ainda tiver arquivos. Retorna `{ id }` |

### Exemplo: carregar o catálogo público

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Locais

Caminho base: `/venues`

Os locais trazem os dois formatos que os players usam. O **feed** (`/public/feed/:id`) é o roteiro completo de ensino, com os arquivos. As **playlists** (`/playlist/:venueId`, `/playlistNew/:venueId`) trazem apenas o que é tocado na tela: as ações `Play` e `Add-on`, em ordem.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/:id` | Public | — | Um local com suas `sections`, cada uma com `roles`, cada uma com `actions`. 404 se o local não existir. A flag `live` da lição não é verificada |
| GET | `/public/lesson/:lessonId` | Public | — | Todos os locais de uma lição, ordenados por `sort`, aninhados da mesma forma. A flag `live` da lição não é verificada |
| GET | `/public/feed/:id` | Public | — | O feed do local: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Cada seção é `{ id, name, sort, materials, actions }` e cada ação `{ id, actionType, content, sort, roleId, role, files }`. Os tipos de ação ficam em minúsculas, ações `Download` são omitidas das seções, e ações `Add-on` são informadas como `play`. 404 se o local não existir ou se sua lição ou estudo não estiver ativo |
| GET | `/public/actions/:id` | Public | — | Um resumo para seletores: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` são os primeiros 50 caracteres do conteúdo da ação, `seconds` é uma duração estimada, e seções sem ações são omitidas. 404 se o local não existir |
| GET | `/public/planItems/:id` | Public | — | O local como itens de plano de culto: `{ venueName, items }`, com um item `header` cujos `children` são um item `lessonSection` por seção, cada um com `seconds` estimado. 404 se o local não existir |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` para IDs de local separados por vírgula. Retorna `[]` quando `ids` está ausente |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Playlist agrupada por seção: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` seleciona links de vídeo em 1080p (720p caso contrário); `mode=web` retorna os vídeos como referências `provider:videoId` em vez de links de arquivo. Arquivos em loop e arquivos sem duração conhecida recebem `seconds: 3600`. 404 se o local não existir ou se sua lição não estiver ativa. Registra um download de playlist para a lição, uma vez por endereço IP por dia |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | O mesmo conteúdo no formato de slides: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, com uma mensagem por ação reproduzível. Mesmos parâmetros, regras de 404 e registro de downloads de `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Lista os locais da igreja, ordenados por `sort` |
| GET | `/:id` | JWT | — | Obtém um dos locais da igreja pelo ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Os locais da igreja de uma lição, ordenados por `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | Os nomes distintos de local das lições agendadas em uma das salas de aula da igreja, como um array ordenado de textos |
| GET | `/timeline?venueIds=` | JWT | — | Cartões de linha do tempo para IDs de local separados por vírgula: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, em que `slug` é o caminho `/programa/estudo/lição` da lição. Não se limita à igreja de quem chama. Retorna `[]` quando `venueIds` está ausente |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza locais (lote). Cada item: `{ id?, lessonId, name, sort }`. 404 se `lessonId` não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um local junto com suas seções, os papéis delas e as ações delas. Retorna `{}` |

## Seções

Caminho base: `/sections`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/venue/:venueId` | Public | — | Seções de um local, ordenadas por `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Seções de todos os locais de uma lição, ordenadas por `sort` |
| GET | `/public/feed/:id` | Public | — | Uma seção no formato de feed: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, em que `section` traz suas ações e os arquivos delas. Retorna um corpo vazio quando a seção não existe. Falha com `500` se a lição, o estudo ou o programa da seção não estiver ativo |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | As seções da igreja de um local, ordenadas por `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Copia uma seção, com seus papéis e ações, para outro local. É um `GET` que grava. 401 com `{ errors }` a menos que a seção de origem e o local de destino pertençam à igreja. Retorna `[]` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza seções (lote). Cada item: `{ id?, lessonId, venueId, name, sort, materials }`. 404 se `venueId` ou `lessonId` não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma seção junto com seus papéis e as ações deles. Retorna `{}` |

## Papéis

Caminho base: `/roles`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/lesson/:lessonId` | Public | — | Papéis de todas as seções de uma lição, ordenados por `sort` |
| GET | `/:id` | Public | — | Obtém um papel pelo ID. Esta rota é anônima e não limitada à igreja, embora o caminho não tenha o segmento `public` |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Os papéis da igreja de uma seção, ordenados por `sort` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza papéis (lote). Cada item: `{ id?, lessonId, sectionId, name, sort }`. 404 se `sectionId` ou `lessonId` não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um papel. Suas ações não são excluídas junto com ele. Retorna `{}` |

## Ações

Caminho base: `/actions`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/lesson/:lessonId` | Public | — | Todas as ações de uma lição, ordenadas por `sort` |
| GET | `/public/feed/:id` | Public | — | Uma ação no formato de feed: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, em que `action` traz seus `files` reproduzíveis. Retorna um corpo vazio quando a ação, seu papel ou sua seção não existe. Falha com `500` se a lição, o estudo ou o programa não estiver ativo |
| GET | `/:id` | JWT | — | Obtém uma ação pelo ID. 404 se ela não existir ou pertencer a outra igreja |
| GET | `/role/:roleId` | JWT | Lessons.Edit | As ações da igreja de um papel, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza ações (lote). Cada item: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 se `roleId`, `lessonId`, `resourceId`, `assetId` ou `externalVideoId` não forem da igreja. `addOnId` não é verificado porque os add-ons são um catálogo compartilhado |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma ação. Retorna `{}` |

## Add-ons

Caminho base: `/addOns`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public` | Public | — | Todos os add-ons de todas as igrejas, ordenados por `category` e depois `name`. Add-ons que têm vídeo também trazem o `seconds` dele |
| GET | `/public/:id` | Public | — | Um add-on com seu `video` (o registro do vídeo externo), `seconds` e `file`, quando os tiver. Retorna um corpo vazio quando o add-on não existe |
| GET | `/` | JWT | Lessons.Edit | Lista os add-ons da igreja, ordenados por `category` e depois `name` |
| GET | `/:id` | JWT | — | Obtém um add-on pelo ID. Não se limita à igreja de quem chama |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza add-ons (lote). Cada item: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 se um `id` existente enviado com uma nova imagem não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um add-on. Retorna `{}` |

## Planos Anuais

Caminho base: `/yearPlans`

Um plano anual é `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Cada semana é `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. Na leitura, os valores vazios de `programId`, `studyId`, `studyName`, `lessonName`, `venueId` e `venueName` são preenchidos a partir da lição. Um local vazio é escolhido entre os locais da lição: o primeiro cujo nome corresponda a `venuePreference` (uma lista de nomes separados por vírgula, testada primeiro como correspondência exata e depois como correspondência parcial), ou, na falta disso, o primeiro local da lição.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public` | Public | — | Planos anuais ativos com suas semanas, ordenados por `sort` e depois `name`. Os nomes são preenchidos apenas a partir de lições e estudos ativos |
| GET | `/public/:id` | Public | — | Um plano anual ativo com suas semanas. 404 se ele não existir ou não estiver ativo |
| GET | `/` | JWT | Lessons.Edit | Os planos anuais da igreja com suas semanas, ativos ou não |
| GET | `/:id` | JWT | Lessons.Edit | Um dos planos anuais da igreja com suas semanas. 404 se não for da igreja |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza planos anuais (lote). Quando um item inclui `weeks`, as semanas existentes do plano são excluídas e substituídas por essa lista; omita `weeks` para mantê-las. 404 se um `id` existente não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um plano anual e as suas semanas. Retorna `{}` |

## Provedores

Caminho base: `/providers`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public` | Public | — | Lista todos os provedores. A flag `live` do provedor não é aplicada aqui |
| GET | `/public/:id` | Public | — | Obtém um provedor pelo ID. A flag `live` do provedor não é aplicada aqui |
| GET | `/stats` | Public | — | Totais da biblioteca: `{ providers, studies, lessons }`, contando todos os provedores, os estudos ativos e as lições ativas |
| GET | `/` | JWT | — | Lista os provedores da igreja |
| GET | `/:id` | JWT | — | Obtém um dos provedores da igreja pelo ID |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza provedores (lote). Somente `name` é gravado; `live` não pode ser definido por esta rota |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um provedor. Retorna `{}` |

## Busca

Caminho base: `/search`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/export` | Public | — | Um array simples com um documento de busca por programa ativo (com provedor ativo), estudo ativo e lição ativa, para montar um índice de busca no cliente. Cada documento: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` é `program`, `study` ou `lesson`, e `id` começa com ele (`lesson-...`). `categories` são os nomes de categoria do estudo, separados por vírgula |

## Pacotes

Caminho base: `/bundles`

Um pacote é anexado a um item de conteúdo (`contentType` mais `contentId`, como um programa, estudo ou lição) e é entregue como um único arquivo zip. Salvar um pacote, ou alterar qualquer coisa dentro dele, o marca como `pendingUpdate`; uma tarefa agendada que roda a cada cinco minutos recompacta os pacotes marcados. As rotas de fila abaixo permitem que um autor inspecione essa tarefa e a acione para a própria igreja.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | Lessons.Edit | Obtém um dos pacotes da igreja pelo ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Os pacotes da igreja anexados ao programa ou estudo informado, para escolher onde um recurso vai. Os dois parâmetros são lidos; envie `studyId=` vazio para casar apenas pelo programa |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Os pacotes da igreja anexados a um item de conteúdo, ordenados por `name` |
| GET | `/zip` | JWT | Lessons.Edit | Recompacta agora até cinco dos pacotes marcados da igreja, em vez de esperar pela tarefa agendada. Retorna `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | Status da fila de compactação da igreja: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` é `WARNING` quando um pacote marcado conta como travado (seu `dateModified` está ausente ou tem mais de uma hora), `HIGH_LOAD` quando mais de 10 estão marcados, caso contrário `HEALTHY`. Analisa até 50 pacotes marcados |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza pacotes (lote). Cada item: `{ id?, contentType, contentId, name }`. Todo pacote salvo é marcado para compactação |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Marca um dos pacotes da igreja para compactação. Retorna `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Limpa a flag `pendingUpdate` dos pacotes travados da igreja (mesmo teste de `/queue/health`, até 100 por vez) sem compactá-los. Retorna `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um pacote junto com seus recursos, as variantes e os assets deles, e os arquivos armazenados. Retorna `{}` |

## Recursos

Caminho base: `/resources`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | Lessons.Edit | Obtém um dos recursos da igreja pelo ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Recursos dos pacotes da igreja de um item de conteúdo, ordenados por `name` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza recursos (lote). Cada item: `{ id?, bundleId, name, category, loopVideo }`. 404 se `bundleId` não for da igreja. Mover um recurso para um pacote de outro conteúdo move os arquivos armazenados dele, e os pacotes envolvidos são marcados para compactação |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um recurso junto com suas variantes, assets e os arquivos armazenados deles, e marca o pacote dele para compactação. Retorna `{}` |

## Variantes

Caminho base: `/variants`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | Lessons.Edit | Obtém uma das variantes da igreja pelo ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | As variantes da igreja de cada recurso de um item de conteúdo, ordenadas por `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | As variantes da igreja de um recurso, ordenadas por `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Manutenção. Inicia uma transcodificação WEBM para cada recurso, em qualquer igreja, que tenha uma variante MP4 e ainda não tenha uma variante `WEBM`. Retorna `{}` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza variantes (lote). Cada item: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 se `resourceId` não for da igreja. Marca o pacote para compactação e inicia uma transcodificação WEBM quando o recurso tem um MP4 e não tem uma variante `WEBM` |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma variante e seu arquivo armazenado, e marca o pacote para compactação. Retorna `{}` |

## Assets

Caminho base: `/assets`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | Lessons.Edit | Obtém um dos assets da igreja pelo ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Os assets da igreja de cada recurso de um item de conteúdo, ordenados por `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Os assets da igreja de um recurso, ordenados por `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Os assets da igreja para IDs de recurso separados por vírgula, ordenados por `sort`. `resourceIds` é obrigatório |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza assets (lote). Cada item: `{ id?, resourceId, fileId, name, sort }`. 404 se `resourceId` não for da igreja. Marca o pacote para compactação |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um asset e o arquivo armazenado dele, e marca o pacote para compactação. Retorna `{}` |

## Arquivos

Caminho base: `/files`

Um registro de arquivo é `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` é a URL do arquivo e é definido pelo servidor. Há duas maneiras de adicionar um arquivo: enviar o conteúdo dele embutido em `POST /`, ou pedir um destino de upload com uma das rotas `postUrl`, enviar o arquivo diretamente para o armazenamento e então fazer `POST /` do registro sem `fileContents`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | JWT | — | Lista os registros de arquivo da igreja |
| GET | `/:id` | JWT | — | Obtém um dos registros de arquivo da igreja pelo ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Manutenção. Exclui os registros de arquivo da igreja que nenhum pacote, asset ou variante aponta, depois remove os objetos armazenados nas pastas de arquivos da igreja que nenhum registro restante aponta. Retorna `{ paths }`, os caminhos de armazenamento removidos |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza registros de arquivo (lote). Cada item: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Com `resourceId`, o arquivo é guardado sob esse recurso; caso contrário, sob `contentType` e `contentId`, que precisam nomear um conteúdo que a igreja possui (`program`, `study`, `lesson` ou `addOn`), senão a chamada retorna 401. `fileContents` é uma URL de dados base64 opcional que é gravada no armazenamento |
| POST | `/postUrl` | JWT | Lessons.Edit | Obtém um destino de upload pré-assinado para um arquivo que pertence a um recurso. Corpo: `{ resourceId, fileName }`. Retorna `{ url, fields, key }`, válido por uma hora, ou `{}` quando o serviço armazena arquivos em disco local |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | O mesmo para um arquivo anexado diretamente a um item de conteúdo. Corpo: `{ fileName }`. 401 se o conteúdo não for da igreja |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um registro de arquivo. O objeto armazenado não é removido por esta rota. Retorna `{}` |

## Vídeos Externos

Caminho base: `/externalVideos`

Um vídeo externo é `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Os links de reprodução e de download vêm do provedor de vídeo e expiram, então as rotas públicas os renovam quando `downloadsExpire` já passou.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/:id` | Public | — | Obtém um vídeo externo pelo ID, com os links renovados. 404 se ele não existir |
| GET | `/download/:id` | Public | — | Redireciona para o link de download em 1080p do vídeo, ou para o link em 720p quando não há um de 1080p. 404 se o vídeo não existir ou não tiver nenhum dos dois links. Os feeds usam esta URL para os downloads de vídeo |
| GET | `/:id` | JWT | Lessons.Edit | Obtém um dos vídeos externos da igreja pelo ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Os vídeos externos da igreja de um item de conteúdo, ordenados por `name` |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza vídeos externos (lote). `contentType` e `contentId` precisam nomear um conteúdo que a igreja possui (`program`, `study`, `lesson` ou `addOn`), caso contrário 404. Quando `videoId` está definido, a duração, os links de reprodução e de download e a miniatura são carregados do provedor de vídeo e sobrescrevem os valores enviados |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um vídeo externo. Retorna `{}` |

## Playlists de Add-ons

Caminho base: `/addOnPlaylists`

Uma lista nomeada de add-ons: `{ id, providerId, name }`. O código-fonte marca estas rotas, e as rotas de itens de playlist abaixo, como não utilizadas no momento.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma playlist de add-ons pelo ID. Não se limita à igreja de quem chama |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza playlists de add-ons (lote) |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui uma playlist de add-ons. Retorna `{}` |

## Itens de Playlist de Add-ons

Caminho base: `/addOnPlaylistItems`

O lugar de um add-on em uma playlist: `{ id, playlistId, addOnId, sort }`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um item de playlist de add-ons pelo ID. Não se limita à igreja de quem chama |
| POST | `/` | JWT | Lessons.Edit | Cria ou atualiza itens de playlist de add-ons (lote) |
| DELETE | `/:id` | JWT | Lessons.Edit | Exclui um item de playlist de add-ons. Retorna `{}` |

## Downloads

Caminho base: `/downloads`

O registro de downloads por trás das estatísticas do publicador. As rotas de playlist também gravam nele.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/` | Public | — | Registra downloads (lote). Cada item: `{ lessonId, fileId, fileName }`. Um token é opcional: quando um é enviado, a igreja e o usuário vêm dele; caso contrário, o download é registrado sem igreja nem usuário. O endereço IP e a data são definidos pelo servidor. Quando há uma igreja, os totais de download dela também são enviados aos sistemas de marketing configurados no serviço |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | As igrejas distintas que baixaram de um programa no intervalo de datas, como `[{ churchId }]`. 401 com `{ errors }` se o programa não for da igreja de quem chama. As duas datas são obrigatórias e `endDate` é inclusivo |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Contagem de downloads por localização de um programa: `[{ lat, lon, city, state, country, totalDownloads }]`. Somente downloads cujo endereço IP foi geolocalizado são contados. Mesma regra de acesso e mesmos parâmetros de data |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Downloads por estudo de um programa: `[{ id, studyName, downloadCount }]`, em que `downloadCount` é o número de endereços IP distintos. Mesma regra de acesso e mesmos parâmetros de data |

## Salas de Aula

Caminho base: `/classrooms`

Uma sala de aula é `{ id, name, recentGroupId, upcomingGroupId }`. Os dois IDs de grupo são IDs de grupo da API principal; `GET /person` os compara com os grupos de quem chama.

"Cronograma atual" abaixo significa o primeiro cronograma da sala com data posterior a um dia antes de `date`, ou seja, a aula de hoje ou a próxima que se aproxima. `date` assume por padrão a hora atual em um fuso fixo de UTC-6.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id` | Public | — | Obtém uma sala de aula pelo ID. Esta rota é anônima e não limitada à igreja, embora o caminho não tenha o segmento `public` |
| GET | `/public/church/:churchId` | Public | — | As salas de aula de uma igreja, ordenadas por `name` |
| GET | `/public/tree/:churchId` | Public | — | As salas de aula de uma igreja como menu de player: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Cada `apiUrl` é a URL de produção do `/playlistNew/:classroomId` daquela sala |
| GET | `/player/:churchId?classrooms=` | Public | — | O mesmo menu sem `description`, opcionalmente limitado aos IDs de sala separados por vírgula em `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | A playlist do cronograma atual da sala, no formato de seção de `/venues/playlist/:venueId` (os arquivos não têm `thumbnail`), com as personalizações da igreja que agendou aplicadas (itens removidos descartados, ordem personalizada usada). Um cronograma que aponta para um provedor externo é montado a partir do feed desse provedor. `resolution=1080` seleciona links de vídeo em 1080p. 404 com `{ error }` quando nada está agendado. Registra um download de playlist para a igreja, uma vez por endereço IP por dia |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | O mesmo no formato de slides de `/venues/playlistNew/:venueId`. 404 com `{ error }` quando nada está agendado. Esta rota não trata cronogramas que apontam para um provedor externo: a busca do local falha com `500` |
| GET | `/` | JWT | — | Lista as salas de aula da igreja, ordenadas por `name` |
| GET | `/person` | JWT | — | As salas de aula da igreja cujo `recentGroupId` ou `upcomingGroupId` é um dos grupos de quem chama (obtidos do token). Retorna `[]` quando quem chama não está em nenhum grupo |
| POST | `/` | JWT | Schedules.Edit | Cria ou atualiza salas de aula (lote) |
| DELETE | `/:id` | JWT | Schedules.Edit | Exclui uma sala de aula. Os cronogramas dela não são excluídos junto com ela. Retorna `{}` |

## Cronogramas

Caminho base: `/schedules`

Um cronograma é `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` é gravado como data, sem hora. Para uma lição de provedor externo, `externalProviderId`, `programId`, `studyId`, `lessonId` e `venueId` guardam os IDs desse provedor.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/classroom/:classroomId` | Public | — | Todos os cronogramas de uma sala, ordenados por `scheduledDate` |
| GET | `/:id` | JWT | — | Obtém um cronograma pelo ID. 404 se ele não existir ou pertencer a outra igreja |
| GET | `/classroom/:classroomId` | JWT | — | Os cronogramas da igreja de uma sala, ordenados por `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Cria ou atualiza cronogramas (lote). 404 se um `classroomId` não for uma das salas da igreja. `venueId` não é verificado, porque as salas agendam lições publicadas por outras igrejas |
| DELETE | `/:id` | JWT | Schedules.Edit | Exclui um cronograma. Retorna `{}` |

## Personalizações

Caminho base: `/customizations`

Uma personalização é `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` é o ID de uma seção, papel ou ação do local. As rotas de playlist leem dois valores de `action`: `remove` descarta aquele item, e `sort` usa `actionContent` como seu número de ordenação no lugar do publicador.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | As personalizações de uma igreja para um local. Com `classroomId`, apenas as linhas sem sala mais as linhas dessa sala |
| GET | `/:id` | JWT | — | Obtém uma das personalizações da igreja pelo ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | As personalizações da igreja para um local, com o mesmo filtro opcional `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Cria ou atualiza personalizações (lote) |
| DELETE | `/:id` | JWT | Schedules.Edit | Exclui uma personalização. Retorna `{}` |

## Provedores Externos

Caminho base: `/externalProviders`

Um provedor externo é `{ id, name, apiUrl }`: um catálogo de lições de terceiros que uma igreja cadastrou. `apiUrl` precisa retornar um catálogo no formato de `GET /lessons/public/tree` (programas, estudos, lições, locais), e o `apiUrl` próprio de cada local precisa retornar um feed de local no formato de `GET /venues/public/feed/:id`. As rotas públicas abaixo buscam essas URLs em nome de quem chama. URLs de provedor precisam ser `https` em um nome de host público (sem endereços IP nem hosts privados), um feed de local precisa estar no próprio host do provedor (ou em `lessons.church`), redirecionamentos não são seguidos, e cada busca expira após 10 segundos. Um ID de provedor desconhecido, uma busca que falha ou um local que não está no catálogo resultam em `500`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:id/lessons` | Public | — | O catálogo do provedor, buscado no `apiUrl` dele e retornado como está |
| GET | `/:id/venue/:venueId` | Public | — | O feed de um local, encontrado pelo ID em qualquer parte do catálogo. `bottomLine`, `verse`, `parentQuestion` e `parentNote` são preenchidos a partir da lição do catálogo quando o feed os deixa em branco |
| GET | `/:id/venue/:venueId/actions` | Public | — | Esse local como resumo de ações, no formato de `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Esse local como itens de plano de culto, no formato de `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Esse local como playlist: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Somente ações `play` são incluídas. O local é encontrado seguindo os quatro IDs pelo catálogo |
| GET | `/` | JWT | — | Lista os provedores externos da igreja |
| GET | `/:id` | JWT | — | Obtém um dos provedores externos da igreja pelo ID |
| POST | `/` | JWT | Schedules.Edit | Cria ou atualiza provedores externos (lote). Cada item: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Exclui um provedor externo. Retorna `{}` |

## Internas e de Manutenção

Estas rotas existem para operações, e não para os aplicativos clientes. Nenhuma delas é protegida por um segredo compartilhado, então as colunas **Auth** e **Permissão** são toda a proteção delas. Rotas de manutenção que pertencem a um recurso estão listadas junto dele: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` e `GET /variants/createWebms`.

### Saúde

Caminho base: `/`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | Public | — | Banner do serviço: `{ name, version, status, timestamp }`. Não acessa o banco de dados |
| GET | `/favicon.ico` | Public | — | Sempre responde `204` sem corpo |
| GET | `/health` | Public | — | Verificação de saúde. Executa uma consulta trivial ao banco de dados e retorna `{ status, environment, modules: { loaded }, timestamp }`. O status HTTP é sempre `200`; `status` é `healthy` quando a consulta funciona e `degraded` quando não funciona, então leia o corpo em vez do código de status |

### Retorno de Transcodificação

Caminho base: `/pingback`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/` | Public | — | Não faz nada. O handler está vazio: aceita qualquer corpo, não executa trabalho algum e não retorna dados. Os resultados de transcodificação de vídeo chegam ao serviço como eventos de notificação tratados por uma função de segundo plano separada, e não por esta rota |

### Detalhes de IP

Caminho base: `/ipDetails`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/lookup` | JWT | Lessons.Edit | Executa sob demanda a complementação da geolocalização de IPs. Busca até 10 endereços IP de download que ainda não têm localização em um serviço externo de geolocalização e armazena a cidade, a região, o país, as coordenadas e o provedor de internet que `GET /downloads/:programId/geo` informa. Funciona em todas as igrejas, não recebe corpo e não faz nada quando nenhuma chave de geolocalização está configurada. Retorna `{}` |

### Temp

Caminho base: `/temp`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/venue/:venueId` | Public | — | Uma exportação achatada de um local, mantida em um controller que a fonte chama de `TempController`: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. Ações `Download` são omitidas e somente ações `Play` trazem `files`. Não há tratamento de não encontrado: um local desconhecido, ou um cuja lição, estudo ou programa não esteja ativo, falha com `500`. `/venues/public/feed/:id` cobre o mesmo conteúdo e responde 404 nesses casos |

## Páginas Relacionadas

- [Referência de Endpoints](./index.md) — Convenções de requisição e os módulos da API principal
- [Autenticação e Permissões](./authentication.md) — Fluxo de login e o JWT que este serviço aceita
- [Servidor MCP](../mcp.md) — Como os caminhos `/lessons/...` são encaminhados a este serviço
- [LessonsApp](../../web-apps/lessons-app.md) — O aplicativo web Lessons.church que chama estas rotas
