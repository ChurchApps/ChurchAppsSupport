---
title: "Endpoints de Conteúdo"
description: "Referência de endpoints da API de Conteúdo da ChurchApps: páginas do site, posts de blog, sermões, eventos, inscrições, reserva de salas e recursos, arquivos, armazenamento, consultas bíblicas e músicas."
---

# Endpoints de Conteúdo

<div class="article-intro">

O módulo de Conteúdo gerencia páginas do site, seções, elementos, blocos, posts do blog, redirecionamentos, sermões, playlists, serviços de transmissão, eventos, RSVPs, inscrições em eventos e seus pagamentos, reservas de salas e recursos com o respectivo fluxo de aprovação, calendários curados, arquivos, provedores de armazenamento próprio (bring-your-own), galerias, traduções da Bíblia e consultas de versículos, músicas, arranjos, estilos globais, fotos de banco de imagens e configurações. É o maior módulo da API e alimenta o CMS, a mídia e a transmissão, o calendário e as inscrições em eventos, o planejamento de louvor e os recursos bíblicos em todos os aplicativos do ChurchApps.

</div>

**Caminho base:** `/content`

## Páginas

Caminho base: `/content/pages`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Carrega a árvore completa da página (seções, elementos, blocos) pela URL ou pelo ID. Remove os IDs internos quando buscada pela URL. Buscas por URL aplicam `pages.visibility`: uma página restrita retorna `{ restricted: true, visibility }`, a menos que o JWT (opcional) atenda à restrição |
| GET | `/public/:churchId` | Public | — | Lista as páginas públicas (`url`, `title`, `metaDescription`); somente `visibility = everyone` |
| GET | `/:id` | JWT | — | Obtém uma página pelo ID |
| GET | `/` | JWT | — | Lista todas as páginas da igreja |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica uma página com todas as seções e elementos |
| POST | `/temp/ai` | JWT | Content.Edit | Salva uma página gerada por IA (página, seções e elementos em uma única chamada) |
| POST | `/importTree` | JWT | Content.Edit | Cria uma página a partir de uma árvore aninhada (`title`, `url`, `sections[].elements[]…`). Sempre insere sob a igreja de quem chama; os IDs enviados no corpo são ignorados. As linhas precisam incluir seus filhos `column`. Máximo de 30 seções e 500 elementos |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza páginas (em lote) |
| POST | `/:id/publish` | JWT | Content.Edit | Publica uma página: armazena um snapshot das seções e elementos atuais. As requisições públicas da árvore passam a servir esse snapshot, enquanto os editores continuam vendo a cópia de trabalho. Retorna `{ publishedAt }`. `404` se a página não existir |
| POST | `/:id/discard` | JWT | Content.Edit | Descarta as alterações não publicadas: substitui as seções e elementos de trabalho da página pelo snapshot publicado. Retorna `{ success: true }`. `400` se a página não tiver uma versão publicada |
| DELETE | `/:id` | JWT | Content.Edit | Exclui uma página |
| DELETE | `/:id/published` | JWT | Content.Edit | Remove o snapshot publicado de uma página (limpa `publishedAt`), de modo que as requisições públicas da árvore voltem a servir a cópia de trabalho |

### Exemplo: carregar a árvore de uma página

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Seções

Caminho base: `/content/sections`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma seção pelo ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Duplica uma seção ou a converte em um bloco reutilizável |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza seções (em lote). Atualiza a ordem automaticamente |
| POST | `/tree` | JWT | Content.Edit | Cria uma seção com toda a sua árvore aninhada de elementos em uma única chamada. Corpo: `{ section }`, em que `section` traz um `pageId` ou `blockId` e `elements[]` aninhados. Sempre insere linhas novas sob a igreja de quem chama; os IDs enviados no corpo são ignorados. Retorna a seção salva e atualiza a ordem automaticamente. `400` com `errors[]` quando `pageId` e `blockId` estão ambos ausentes, quando um valor de `answersJSON`, `stylesJSON` ou `animationsJSON` não é JSON válido, ou quando as respostas de um elemento falham na validação |
| DELETE | `/:id` | JWT | Content.Edit | Exclui uma seção (atualiza a ordem automaticamente) |

## Elementos

Caminho base: `/content/elements`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um elemento pelo ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica um elemento com todos os filhos |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza elementos (em lote). Gerencia automaticamente as colunas de linha e os slides de carrossel |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um elemento |

## Blocos

Caminho base: `/content/blocks`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um bloco pelo ID |
| GET | `/` | JWT | — | Lista todos os blocos |
| GET | `/:churchId/tree/:id` | Public | — | Carrega a árvore completa do bloco, com seções e elementos |
| GET | `/blockType/:blockType` | JWT | — | Carrega blocos por tipo (ex.: footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Carrega a árvore do bloco de rodapé de uma igreja |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza blocos |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um bloco |

## Links

Caminho base: `/content/links`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — (People.View for person links) | Obtém um link pelo ID. Um link da categoria `personLink` (um link no registro de uma pessoa) retorna `401` sem People.View |
| GET | `/` | JWT | — (People.View for person links) | Lista todos os links. Filtro opcional `?category=`. Os links de pessoa ficam de fora, a menos que `?category=personLink&linkData=` (o ID da pessoa) seja solicitado, o que exige People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Carrega links filtrados por visibilidade (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Carrega os links de uma igreja por categoria (público) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Cria ou atualiza links (em lote). Ordena automaticamente por categoria. Um lote de links `personLink` exige People.Edit, e cada um precisa trazer `linkData` (o ID da pessoa). Links de pessoa não podem ser misturados com outros links em um mesmo lote, e um link existente não pode ser movido para dentro ou para fora da categoria `personLink` (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Exclui um link |

## Estilos globais

Caminho base: `/content/globalStyles`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/church/:churchId` | Public | — | Carrega os estilos globais de uma igreja (retorna os padrões se nenhum tiver sido definido) |
| GET | `/:id` | JWT | — | Obtém um registro de estilos globais pelo ID |
| GET | `/` | JWT | — | Carrega os estilos globais da igreja autenticada |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza estilos globais |
| DELETE | `/:id` | JWT | Content.Edit | Exclui estilos globais |

## Histórico de páginas

Caminho base: `/content/pageHistory`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/page/:pageId` | JWT | Content.Edit | Lista as entradas de histórico de uma página |
| GET | `/block/:blockId` | JWT | Content.Edit | Lista as entradas de histórico de um bloco |
| GET | `/:id` | JWT | Content.Edit | Obtém uma entrada de histórico pelo ID |
| POST | `/` | JWT | Content.Edit | Salva um snapshot de página ou bloco. Limpa periodicamente entradas com mais de 30 dias |
| POST | `/restore/:id` | JWT | Content.Edit | Restaura uma página ou bloco a partir de um snapshot do histórico (exclui o conteúdo atual e o recria a partir do snapshot) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Restaura a partir de um objeto de snapshot embutido. Corpo: `{ pageId, blockId, snapshot }` |

## Posts (blog)

Caminho base: `/content/posts`

Os posts do blog são linhas independentes: `title`, `slug` (único por igreja), `excerpt`, `content` (corpo em markdown), `authorId`, `photoUrl`, `publishDate`, `category` e `tags`. `category` é ajustado removendo espaços do início e do fim quando um post é salvo. Um post é publicado assim que `publishDate` está definido e no passado. Os endpoints de leitura enriquecem cada post com `authorName`, resolvido a partir de `authorId`. Veja [Arquitetura do construtor de sites](../../architecture/website-builder.md#blog).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | Lista os posts publicados, paginados (máximo de 50 por página). Repita `category` (`?category=A&category=B`, até 50) para retornar posts em qualquer uma das categorias listadas; a correspondência ignora espaços no início e no fim |
| GET | `/public/:churchId/categories` | Public | — | Categorias distintas entre os posts publicados, sem espaços extras e em ordem alfabética |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtém um post publicado pelo slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Feed RSS 2.0 dos posts publicados (os links são montados como `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Obtém um post pelo ID. Retorna `null` para um rascunho ou post agendado, a menos que quem chama tenha Content.Edit |
| GET | `/` | JWT | — | Lista todos os posts da igreja. Quem chama sem Content.Edit recebe somente os posts publicados que pode ler |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza posts (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um post |

## Redirecionamentos

Caminho base: `/content/redirects`

Redirecionamentos de URL por igreja (`fromPath` → `toPath`), limitados a 200 por igreja. Os caminhos são normalizados (minúsculos, com barra inicial e sem barra final), e `fromPath` é único por igreja. O B1App resolve esses redirecionamentos quando ocorreria um 404 e responde com HTTP 308.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/public/:churchId?path=` | Public | — | Resolve um caminho (ou lista todos os redirecionamentos quando `path` é omitido) |
| GET | `/:id` | JWT | — | Obtém um redirecionamento pelo ID |
| GET | `/` | JWT | — | Lista todos os redirecionamentos da igreja |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza redirecionamentos. Rejeita `fromPath = toPath` e aplica o limite de 200 linhas |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um redirecionamento |

## Sermões

Caminho base: `/content/sermons`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/public/freeshowSample` | JWT | — | Obtém um exemplo da estrutura de playlist do FreeShow |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Obtém o wrapper do app de TV com as fontes de sermão, lição e FreeShow |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Obtém um único sermão como playlist de feed de TV |
| GET | `/public/tvFeed/:churchId` | Public | — | Obtém todas as playlists e sermões públicos como feed de TV |
| GET | `/public/:churchId` | Public | — | Lista todos os sermões públicos de uma igreja |
| GET | `/public/download/:churchId/:sermonId` | Public | — | Redirecionamento `302` para o arquivo de mídia de um sermão publicado: seu `audioUrl` ou, quando ele aponta diretamente para um arquivo `.mp3`, `.m4a` ou `.mp4`, seu `videoUrl`. Um arquivo enviado aos arquivos de sermão da igreja no armazenamento S3 da plataforma recebe um link assinado de curta duração, que baixa com o título do sermão. `404` quando o sermão não existe, ainda não foi publicado ou não tem uma URL de mídia direta |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Feed RSS 2.0 de podcast (`application/rss+xml`, com tags do iTunes) dos sermões publicados da igreja que têm um arquivo de mídia direto (mesma regra da rota de download). Os links dos itens são montados como `{siteUrl}/sermons/{id}`. O título vem da configuração `podcastTitle` (nome da igreja quando não definida) e a imagem, de `podcastImage` (logo da igreja quando não definida) |
| GET | `/timeline?sermonIds=` | JWT | — | Carrega os dados de linha do tempo dos sermões |
| GET | `/lookup?videoType=&videoData=` | Public | — | Busca os metadados de um sermão no YouTube ou no Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Gera sugestões de posts para redes sociais com IA a partir das legendas do sermão |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Gera um esboço de lição com IA a partir de uma URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Importa vídeos de um canal do YouTube. As entidades HTML que a API de busca do YouTube coloca em títulos e descrições (como `&amp;` e `&#39;`) são decodificadas |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Importa vídeos de um canal do Vimeo |
| GET | `/:id` | JWT | — | Obtém um sermão pelo ID |
| GET | `/` | JWT | — | Lista todos os sermões |
| POST | `/` | JWT | StreamingServices.Edit | Cria ou atualiza sermões. Aceita um array ou um único objeto de sermão (sempre retorna um array); um corpo vazio retorna 400. Oferece suporte a upload de miniatura em base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Exclui um sermão |

### Exemplo: buscar um sermão do YouTube

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Playlists

Caminho base: `/content/playlists`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma playlist pelo ID |
| GET | `/` | JWT | — | Lista todas as playlists |
| GET | `/public/:churchId` | Public | — | Lista todas as playlists públicas de uma igreja |
| POST | `/` | JWT | StreamingServices.Edit | Cria ou atualiza playlists (em lote, com suporte a upload de miniatura em base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Exclui uma playlist |

## Serviços de transmissão

Caminho base: `/content/streamingServices`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Obtém o ID criptografado da sala de chat do anfitrião para um serviço |
| GET | `/` | JWT | — | Lista todos os serviços de transmissão. Remove automaticamente os serviços expirados não recorrentes e avança os recorrentes |
| POST | `/` | JWT | StreamingServices.Edit | Cria ou atualiza serviços de transmissão (em lote) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Exclui um serviço de transmissão (também limpa os IPs bloqueados) |

## Feeds de podcast

Caminho base: `/content/podcast`

Lê um feed de podcast de terceiros para o elemento de podcast do site. O feed de podcast de sermões da própria igreja é `GET /content/sermons/rss/:churchId`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/feed?url=` | Public | — | Busca um feed RSS de podcast e o retorna como JSON: `{ title, description, image, link, author, episodes }`, com cada episódio como `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` em segundos; primeiros 200 episódios). Os resultados ficam em cache por 15 minutos. `400` quando `url` está ausente, não é `http`/`https` ou aponta para um host bloqueado ou privado; `422` quando a resposta não é um feed RSS; `502` quando o feed não pode ser carregado |

## Eventos {#events}

Caminho base: `/content/events`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Carrega os eventos da linha do tempo de um grupo (inclui datas de exceção, para que ocorrências excluídas possam ser ignoradas) |
| GET | `/timeline?eventIds=` | JWT | — | Carrega os eventos da linha do tempo dos grupos do usuário atual (inclui datas de exceção) |
| GET | `/registerable` | JWT | — | Lista os eventos da igreja com `registrationEnabled` definido, ordenados por início |
| GET | `/requests/mine` | JWT | — | Lista as solicitações de evento enviadas por quem chama (eventos cujo `requestedBy` é a pessoa de quem chama), com o início mais recente primeiro. Cada evento traz um array `bookings` com suas reservas de sala e de recurso (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Igual a `/requests/mine`, para outra pessoa |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Lista as solicitações de evento aguardando aprovação (`approvalStatus` = `pending`), ordenadas por início |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Lista as solicitações de evento aprovadas e rejeitadas, com o início mais recente primeiro |
| GET | `/subscribe/mine` | JWT | — | Obtém as credenciais pessoais de feed de calendário de quem chama: `{ churchId, personId, token }`. Enviar os três para `GET /subscribe` (`?churchId=&personId=&token=`) retorna o feed ICS dessa pessoa; um token incorreto recebe `401`. O token é uma assinatura vinculada à igreja e à pessoa, sem data de expiração. `400` quando o usuário não tem registro de pessoa |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Assina os eventos como feed de calendário ICS (`text/calendar`). `churchId` é obrigatório (`400` sem ele), junto com um destes: `groupId` (os eventos públicos do grupo); `roomId` (eventos com uma reserva aprovada dessa sala, em que os eventos que não são públicos aparecem como "Reserved", sem descrição nem local); `curatedCalendarId` (os eventos públicos desse calendário curado); ou `personId` com o `token` de `/subscribe/mine` (eventos futuros e recorrentes dos grupos da pessoa, além dos eventos públicos dos calendários curados da igreja; `401` quando o token está ausente ou incorreto). Quando vários são enviados, usa-se o primeiro nessa ordem |
| GET | `/group/:groupId` | JWT | — | Obtém os eventos de um grupo (inclui datas de exceção) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Lista os eventos públicos cujas `tags` contêm a tag informada, ordenados por início. `confirmationMessage` fica de fora |
| GET | `/public/registerable/:churchId` | Public | — | Lista os eventos da igreja com `registrationEnabled` definido, ordenados por início. `confirmationMessage` fica de fora |
| GET | `/public/group/:churchId/:groupId` | Public | — | Obtém os eventos públicos de um grupo |
| GET | `/public/:churchId/:id` | Public | — | Obtém um evento para sua página pública, com `roomNames` (salas das reservas que não foram rejeitadas). Retorna `null` para eventos pendentes ou rejeitados e para eventos privados que não aceitam inscrições |
| GET | `/public/:churchId/:id/ical` | Public | — | Baixa esse único evento como arquivo `.ics` (`text/calendar`, com as datas de exceção aplicadas). `404` quando o evento está oculto pelas mesmas regras |
| GET | `/holidays?start=&end=` | JWT | — | Lista os feriados de um intervalo de datas como `[{ date, name }]` (`date` no formato `YYYY-MM-DD`), a partir de um conjunto fixo de feriados dos EUA. `start` assume a data de hoje, e `end`, um ano após `start` |
| GET | `/:id` | JWT | — | Obtém um evento pelo ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Cria ou atualiza eventos (em lote). Sem Content.Edit ou Calendars.Admin, cada evento do lote precisa trazer o `groupId` de um grupo que quem chama lidera, e um evento sendo atualizado já precisa pertencer a um grupo que quem chama lidera (caso contrário, `401`) |
| POST | `/conflicts` | JWT | — | Verifica um evento proposto e suas reservas de sala e de recurso quanto a conflitos antes de salvar. Corpo: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Retorna um array de `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, em que `type` é `room` (já reservada), `resource` (quantidade insuficiente restante) ou `blockout`; um array vazio significa que não há conflitos. Reservas rejeitadas e as reservas do próprio `eventId` são ignoradas, e eventos recorrentes são verificados cerca de um ano à frente |
| POST | `/request` | JWT | — | Envia uma solicitação de evento. Corpo: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Cria um evento privado com `approvalStatus` = `pending` e `requestedBy` definido como quem chama, além de uma reserva por sala e por recurso (até 50 de cada; IDs desconhecidos são ignorados). `groupId` só é mantido quando quem chama pertence a esse grupo ou tem Content.Edit. Retorna `{ event, bookings }`. `401` quando o usuário não tem registro de pessoa |
| POST | `/ical` | JWT | Content.Edit | Cria eventos em massa a partir de um arquivo iCalendar. Corpo: `{ ics, groupId, visibility? }`, em que `ics` é o texto do arquivo e `visibility` assume `public` por padrão. Cria um evento no grupo por `VEVENT` (até 500), com título, descrição, local, início, fim, flag de dia inteiro e regra de recorrência; horários sem um `TZID` utilizável são lidos no fuso horário da igreja. Retorna os eventos criados. `400` quando `ics` ou `groupId` está ausente |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Aprova uma solicitação de evento: define `approvalStatus` como `approved`, registra `resolvedBy` e `resolvedDate`, torna o evento público e notifica quem solicitou. `404` se o evento não existir |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Rejeita uma solicitação de evento: define `approvalStatus` como `rejected`, torna o evento privado e notifica quem solicitou. Corpo: `{ reason? }` (opcional; os primeiros 500 caracteres são incluídos na notificação). `404` se o evento não existir |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Reatribui uma solicitação a outra pessoa. Corpo: `{ personId }`. Define `requestedBy` em todas as reservas do evento e, quando o próprio evento é uma solicitação (tem um `approvalStatus`), também no evento. Retorna `{ event, bookings }`. `404` se o evento não existir; `400` quando `personId` está ausente ou não é uma pessoa da igreja |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Exclui um evento e suas reservas. Líderes do grupo do evento podem excluí-lo, e quem solicitou pode retirar a própria solicitação pendente |

Os registros de evento incluem `photoUrl` (a foto do evento no formato 16:9, exibida na página pública do evento e nos cards de próximos eventos), `tags` (separadas por vírgula, usadas pelo filtro de tags do elemento Calendar do site) e `notesViewRole` / `notesPostRole` (`staff` quando `null`, `leaders` ou `members`), que controlam a conversa `eventNote` do evento. Veja [Controle de acesso às notas de grupos e eventos](./messaging.md#group-and-event-notes-access-control). As respostas públicas de eventos curados também trazem o `photoUrl` e as `tags` de cada evento.

Uma solicitação de evento (`POST /request`) é um evento com `approvalStatus` = `pending` e uma pessoa em `requestedBy`. Ela permanece em `GET /pending` até que alguém com Content.Edit ou Calendars.Admin a aprove ou rejeite. Aprovar ou rejeitar o evento não altera as reservas de sala e de recurso dele, que têm status próprio. Veja [Reservas de eventos](#event-bookings).

## RSVPs de eventos

Caminho base: `/content/events`

Os RSVPs pertencem a eventos de grupos e são armazenados por ocorrência: uma resposta (`yes`, `no` ou `maybe`) por pessoa para cada `occurrenceStart`. "Membro do grupo", a seguir, significa um membro do grupo do evento.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | Contagens de RSVP dos eventos do grupo em um intervalo de datas (padrão: de agora até 90 dias à frente). Retorna uma entrada por ocorrência que tenha respostas: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, em que `mine` é a resposta de quem chama ou `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Lista as respostas de uma ocorrência: `[{ id, personId, response, occurrenceStart }]`. `400` sem `occurrenceStart`; `404` se o evento não existir |
| POST | `/:eventId/rsvp` | JWT | Group member | Define a própria resposta de quem chama para uma ocorrência. Corpo: `{ occurrenceStart, response }`. Salvar de novo substitui a resposta anterior. `400` quando o evento tem `rsvpDisabled` definido, `occurrenceStart` está ausente ou `response` não é `yes`, `no` ou `maybe`; `404` se o evento não existir |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Remove a própria resposta de quem chama para uma ocorrência. `400` sem `occurrenceStart`; `404` se o evento não existir |

## Exceções de eventos

Caminho base: `/content/eventExceptions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma exceção de evento pelo ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Cria ou atualiza exceções de eventos (em lote). Líderes só podem adicionar exceções para eventos de grupos que lideram |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Exclui uma exceção de evento |

## Reservas de eventos {#event-bookings}

Caminho base: `/content/eventBookings`

Uma reserva garante uma sala, ou uma quantidade de um recurso, para um evento, e tem um `status` de `pending`, `approved` ou `rejected`. As reservas conectam as rotas de solicitação de evento em [Eventos](#events) com as seções [Salas](#rooms), [Recursos](#resources), [Bloqueios de calendário](#calendar-blockouts) e [Modelos de eventos](#event-templates) abaixo. Uma nova reserva é aprovada na hora quando sua sala ou recurso não tem `approvalGroupId`, ou quando a pessoa que a faz pertence a esse grupo; caso contrário, ela permanece `pending` até que um membro do grupo de aprovação, ou alguém com Content.Edit ou Calendars.Admin, a aprove ou rejeite. Uma tarefa agendada envia por e-mail, como resumo, as novas reservas pendentes aos membros do grupo de aprovação. Os bloqueios marcam os horários em que uma sala, um recurso ou toda a instalação está indisponível, e a verificação de conflitos (`POST /content/events/conflicts`) os informa junto com as reservas sobrepostas. Os modelos são predefinições salvas para novos eventos (título, descrição, duração, visibilidade, salas e recursos); a API apenas os armazena.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/event/:eventId` | JWT | — | Lista as reservas de um evento, cada uma com `roomName` ou `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Lista as reservas que não foram rejeitadas, para um calendário de disponibilidade. Cada linha acrescenta `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` e `resourceName`. Eventos únicos são retornados quando se sobrepõem à janela (padrão: de agora até um ano à frente); eventos recorrentes são sempre retornados, e o cliente os expande. `roomId` e `resourceId` são filtros opcionais |
| GET | `/pending` | JWT | — | Caixa de entrada de aprovações: reservas pendentes, da solicitação mais antiga para a mais recente, com detalhes do evento, da sala e do recurso e um array `conflicts` (mesmo formato de `POST /content/events/conflicts`). Quem tem Content.Edit ou Calendars.Admin vê todas as reservas pendentes; os demais veem somente aquelas cuja sala ou recurso tem um grupo de aprovação ao qual pertencem |
| GET | `/resolved` | JWT | — | Histórico de aprovações: reservas aprovadas e rejeitadas, as decididas mais recentemente primeiro, limitado às mesmas reservas de `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Cria ou atualiza reservas (em lote). Cada item tem um `eventId`, um `roomId` ou um `resourceId` (`400` quando ambos são enviados), uma `quantity` (padrão 1) e, opcionalmente, `setupMinutes` / `teardownMinutes` (margem ao redor de cada ocorrência) ou `startTime` / `endTime` (uma janela absoluta usada no lugar dos horários do evento). Líderes só podem reservar para eventos de grupos que lideram. Uma nova reserva registra quem chama como `requestedBy` e recebe seu status pela regra de grupo de aprovação acima. Uma atualização salva somente `quantity`, `status`, as margens de montagem e desmontagem e `startTime` / `endTime`: o evento, a sala e o recurso de uma reserva são fixos depois de criada, e somente quem tem Content.Edit ou Calendars.Admin pode definir `status` (para um líder, ele é mantido ou recalculado quando a quantidade, as margens de montagem e desmontagem ou `startTime` / `endTime` mudam, de modo que uma reserva aprovada pode voltar para `pending`). `404` quando um `id` não existe |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Aprova uma reserva: define `status` como `approved`, registra `resolvedBy` e `resolvedDate` e notifica quem solicitou. Corpo opcional: `{ publish?, curatedCalendarId? }`. `publish: true` também torna público o evento da reserva e exige Content.Edit ou Calendars.Admin; com `curatedCalendarId`, o evento também é adicionado a esse calendário curado, o que exige Content.Edit (`400` se o calendário não existir). `404` se a reserva não existir |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Rejeita uma reserva: define `status` como `rejected`, registra `resolvedBy` e `resolvedDate` e notifica quem solicitou. Corpo: `{ reason? }` (opcional; os primeiros 500 caracteres são incluídos na notificação). `404` se a reserva não existir |
| DELETE | `/:id` | JWT | Content.Edit or own request | Exclui uma reserva. Quem não tem Content.Edit só pode excluir reservas que solicitou. `404` se a reserva não existir |

## Salas {#rooms}

Caminho base: `/content/rooms`

Salas que os eventos podem reservar. Campos: `name`, `description`, `capacity`, `categoryName`, `active` e `approvalGroupId` (o grupo cujos membros aprovam as reservas da sala; vazio significa que as reservas não precisam de aprovação).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma sala pelo ID |
| GET | `/` | JWT | — | Lista todas as salas, ordenadas por nome |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza salas (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui uma sala. As reservas e bloqueios que a referenciam são mantidos no lugar |

## Recursos {#resources}

Caminho base: `/content/resources`

Itens que os eventos podem reservar por quantidade. Campos: `name`, `description`, `quantity` (quantos a igreja possui; a verificação de conflitos informa um conflito quando reservas sobrepostas precisariam de mais do que isso), `categoryName`, `active` e `approvalGroupId` (mesmo significado que para salas).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um recurso pelo ID |
| GET | `/` | JWT | — | Lista todos os recursos, ordenados por nome |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza recursos (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um recurso. As reservas e bloqueios que o referenciam são mantidos no lugar |

## Bloqueios de calendário {#calendar-blockouts}

Caminho base: `/content/calendarBlockouts`

Um bloqueio marca um intervalo de tempo (`startTime` até `endTime`, com um `reason` opcional) como indisponível para uma sala (`roomId`), para um recurso (`resourceId`), ou para todas as salas e recursos quando nenhum dos dois está definido. Os bloqueios não impedem que uma reserva seja salva; eles são informados pela verificação de conflitos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um bloqueio pelo ID |
| GET | `/` | JWT | — | Lista todos os bloqueios, ordenados por horário de início |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza bloqueios (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um bloqueio |

## Modelos de eventos {#event-templates}

Caminho base: `/content/eventTemplates`

Predefinições salvas para criar eventos. Campos: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` e `resourcesJson` (ambos armazenados como strings, exatamente como enviados).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um modelo de evento pelo ID |
| GET | `/` | JWT | — | Lista todos os modelos de evento, ordenados por nome |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza modelos de evento (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um modelo de evento |

## Calendários curados

Caminho base: `/content/curatedCalendars`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um calendário curado pelo ID |
| GET | `/` | JWT | — | Lista todos os calendários curados |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza calendários curados (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um calendário curado |

## Eventos curados

Caminho base: `/content/curatedEvents`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Obtém os eventos curados de um calendário (inclui os detalhes dos eventos e as datas de exceção, a menos que `?withoutEvents` seja informado) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Obtém os eventos curados públicos de um calendário |
| GET | `/:id` | JWT | — | Obtém um evento curado pelo ID |
| GET | `/` | JWT | — | Lista todos os eventos curados |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza eventos curados. Aceita um array `eventIds` para adicionar eventos específicos de grupos |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um evento curado |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Remove um evento específico de um calendário curado |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Remove de um calendário curado todos os eventos de um grupo |

## Inscrições {#registrations}

Caminho base: `/content/registrations`

Inscrição em eventos com tipos de participante com preço, seleções de itens extras, códigos de desconto, pagamentos e lista de espera. [Inscrições em eventos](../../architecture/registrations.md) descreve o modelo de dados e os fluxos por completo. Regras que valem para as seções de inscrição:

- Uma inscrição tem um `status` de `pending` (aguardando pagamento), `confirmed`, `waitlisted` ou `cancelled`. Somente inscrições `pending` e `confirmed` contam para a `capacity` do evento, para a `capacity` de um tipo de participante ou de uma seleção e para o `maxUses` de um código de desconto.
- Os preços são calculados no servidor a partir dos IDs de tipo, dos IDs de seleção e das quantidades da requisição. `totalAmount` é o preço após qualquer desconto, `amountPaid` são os pagamentos menos os reembolsos, e o saldo devido é a diferença.
- O formulário de inscrição é executado sem login, então as rotas públicas recebem `churchId` na query string ou no corpo.
- O inscrito (a pessoa a quem a inscrição pertence) pode ler, editar, pagar e cancelar a própria inscrição. Qualquer outra pessoa precisa de Registrations.View para ler e de Registrations.Edit para alterar.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Lista todas as inscrições de um evento (todos os status), da mais antiga para a mais recente, cada uma com seus `members`. Líderes do grupo do evento também podem chamá-lo |
| GET | `/event/:eventId/count?churchId=` | Public | — | Retorna `{ count }`: o número de inscrições `pending` e `confirmed` do evento (inscrições, não participantes). `400` sem `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Retorna `{ personIds }`: quem chama e os membros do domicílio de quem chama que já estão em uma inscrição do evento que não foi cancelada, como inscritos ou participantes. Vazio quando o usuário não tem registro de pessoa |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Lista as inscrições feitas por uma pessoa (como inscrito), das mais recentes para as mais antigas, cada uma com seu `event` e seus `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Obtém uma inscrição com seus `members`, `selectionChoices`, `payments` e `event`. Retorna um objeto vazio quando ela não existe |
| POST | `/register` | Public | — | Envia uma inscrição como visitante, como membro autenticado ou como equipe inscrevendo outra pessoa. Corpo: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, mais os campos de pagamento quando houver cobrança devida. Retorna a inscrição com seus `members` (`personId` e `householdId` ficam de fora para quem chama sem registro de pessoa). As regras e os códigos de status estão em [Processo de inscrição](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Edita uma inscrição. Corpo: `{ notes?, formSubmissionId?, members?, selections? }`. `members` e `selections`, quando enviados, substituem os armazenados com as mesmas verificações de `POST /register` (`400` para tipo, seleção ou quantidade inválidos; `409` `type-full` ou `selection-full`, o que deixa a inscrição inalterada; `409` `already-registered`), e um inscrito só pode vincular participantes do próprio domicílio. `totalAmount` é então recalculado, mantendo o código de desconto da inscrição enquanto o seu `minMembers` ainda é atendido. Nada é cobrado nem reembolsado, então um total alterado aparece como saldo. `404` se a inscrição não existir |
| POST | `/:id/promote` | JWT | Registrations.Edit | Tira uma inscrição da lista de espera se o evento tiver vaga. Ela passa para `pending` quando há saldo devido e para `confirmed` caso contrário, e o inscrito recebe um e-mail. `409` quando não há vaga ou a inscrição não está na lista de espera; `404` se ela não existir |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Cancela uma inscrição: define `status` como `cancelled` e `cancelledDate`, emite o webhook `registration.cancelled`, envia um e-mail ao inscrito e, então, promove a inscrição mais antiga da lista de espera se o evento tiver vaga. Os pagamentos são mantidos e nada é reembolsado. `403` quando o inscrito cancela e o evento tem `allowSelfCancel` desativado; `400` se já estiver cancelada; `404` se não existir |
| POST | `/:id/restore` | JWT | Registrations.Edit | Restaura uma inscrição cancelada para `pending` (há saldo devido) ou `confirmed`. `400` se ela não estiver cancelada. `409` com um `code` quando ela não cabe mais: `already-registered` (alguém nela está em outra inscrição; `personIds` as lista), `event-full`, `type-full` (com `registrationTypeId`) ou `coupon-max-uses`. `404` se não existir |
| DELETE | `/:id` | JWT | Registrations.Edit | Exclui permanentemente uma inscrição junto com seus participantes e escolhas de seleção e, então, promove a inscrição mais antiga da lista de espera se o evento tiver vaga. `409` com `code: "registration-has-payments"` quando há algum pagamento ou reembolso registrado; cancele-a em vez disso |

### Processo de inscrição {#registering}

`POST /register` aplica estas regras. Salvo indicação em contrário, uma falha não salva nada.

- **Evento.** `404` se o evento não existir. `400` se as inscrições não estiverem habilitadas, se ainda não tiverem sido abertas (`registrationOpenDate`) ou se já estiverem encerradas (`registrationCloseDate`).
- **Convidados.** Quem chama que não está conectado, ou que está conectado a outra igreja, é tratado como convidado nas regras abaixo.
- **Limite de taxa.** Convidados recebem `429` após 30 inscrições por hora a partir de um mesmo endereço IP, ou 5 por hora para um mesmo e-mail de visitante. Cobranças com falha também são limitadas: `429` após 15 por hora, contadas por login para um membro conectado e por endereço IP para um convidado.
- **Inscrito.** Com `guestInfo`, o inscrito é a pessoa da igreja que tem esse e-mail, ou uma nova pessoa criada com o status de membro `Guest`. Sem ele, um membro autenticado se inscreve enviando o próprio `personId`. Quem chama com Registrations.Edit nessa igreja e que envia o `personId` de outra pessoa a adiciona como equipe (`404` se a pessoa não existir), e essa inscrição nunca é cobrada. `409` se o inscrito já tiver uma inscrição para o evento que não tenha sido cancelada.
- **Participantes e seleções.** `400` para um tipo de participante ou uma seleção que não seja um item ativo deste evento, para uma quantidade que não seja um número inteiro igual ou maior que 1 e, quando o evento tem um tipo de participante com preço, para uma requisição sem participantes ou com um participante sem tipo. O `personId` de um participante só é mantido para pessoas do domicílio do inscrito; adições feitas pela equipe não têm essa limitação, e um envio de visitante por quem chama sem registro de pessoa não pode vincular ninguém. Quando `guestInfo` não foi enviado, a chamada retorna `409` com `status: "already-registered"` e `personIds` quando o inscrito ou um participante vinculado já está em outra inscrição que não foi cancelada.
- **Preço.** O total é o `price` do tipo de cada participante somado ao `price` de cada seleção multiplicado pela quantidade. Um `couponCode` é validado de novo aqui e seu desconto aplicado; um código inválido retorna `400` com um `reason` (listados em [Cupons de inscrição](#registration-coupons)).
- **Capacidade.** Quando o evento está lotado, a inscrição é salva como `waitlisted` se o evento tiver `waitlistEnabled` (nenhum pagamento é cobrado e a resposta traz `status: "waitlisted"`); caso contrário, a chamada retorna `409` com `status: "full"`. Um tipo de participante lotado retorna `409` com `status: "type-full"` e `registrationTypeId`, e uma seleção lotada retorna `409` com `status: "selection-full"` e `selectionId`.
- **Pagamento.** Um total de zero é `confirmed` imediatamente. Qualquer outra inscrição começa como `pending` e é cobrada na mesma chamada, exceto quando foi adicionada pela equipe, quando a igreja não tem gateway de pagamento, ou quando `payLater: true` foi enviado e o evento tem `allowPayLater` (`400` quando o evento não permite). A cobrança é o valor devido agora: o `depositAmount` dos tipos de participante que o têm, o preço integral de todo o restante, e nunca mais que o total com desconto. Os campos de pagamento são `provider` ou `gatewayId` (um dos dois é obrigatório), `type` (padrão `card`), `token` ou `id`, `customerId`, `paymentMethodId` e `currency`. Uma cobrança bem-sucedida é registrada como pagamento e confirma a inscrição, e o que sobrar fica como saldo. Uma cobrança com falha retorna `400`. Quando a verificação de captcha está ativa, um convidado também precisa enviar um `captchaPass` obtido em `POST /giving/donate/captcha-verify`; caso contrário, a chamada retorna `403`.
- **Depois.** Uma inscrição salva emite o webhook `registration.created` e envia uma confirmação por e-mail ao inscrito. Uma inscrição na lista de espera recebe o e-mail, mas não o webhook. Se o gateway pedir autenticação adicional do cliente, a chamada retorna a inscrição ainda `pending` com um objeto `payment`; nenhum pagamento é registrado e nenhum webhook ou e-mail é enviado.

## Pagamentos de inscrições

Caminho base: `/content/registrations`

Toda movimentação de dinheiro em uma inscrição é uma linha no livro de pagamentos dela, com um `kind`: `charge` (um pagamento online pelo gateway de pagamento da igreja), `payment` (registrado pela equipe) ou `refund`. Cobranças e pagamentos aumentam `amountPaid`. Reembolsos reduzem esse valor e nunca alteram o `status` da inscrição.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Lista as linhas do livro de pagamentos de uma inscrição, da mais antiga para a mais recente: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` se a inscrição não existir |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Cobra o saldo devido inteiro pelo gateway de pagamento da igreja. Corpo: os campos de pagamento de `POST /register` (`provider` ou `gatewayId`, `type`, `token` ou `id`, `customerId`, `paymentMethodId`, `currency`). Registra uma linha `charge` e confirma uma inscrição `pending` assim que ela é paga integralmente; retorna a inscrição. `429` após 15 cobranças com falha por hora (compartilhado com `POST /register`), exceto para quem tem Registrations.Edit. Se o gateway pedir autenticação adicional do cliente, a inscrição é retornada com um objeto `payment` e nada é registrado. `409` enquanto estiver `waitlisted`; `400` quando não há saldo ou a cobrança falha; `404` se a inscrição não existir |
| POST | `/:id/payments` | JWT | Registrations.Edit | Registra um pagamento offline. Corpo: `{ amount, method, checkNumber? }`, com `method` sendo `cash`, `check` ou `other` (`checkNumber` só é mantido para cheques). `400` a menos que `amount` seja maior que zero, tenha no máximo duas casas decimais e não seja maior que o saldo devido. Confirma uma inscrição `pending` assim que ela é paga integralmente. `409` para uma inscrição cancelada ou na lista de espera, para o mesmo pagamento digitado novamente em até 60 segundos, ou quando a inscrição mudou durante o salvamento. Retorna `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Registra um reembolso offline; nenhum gateway é chamado. Mesmo corpo de `/:id/payments`. `400` quando `amount` é inválido ou maior que `amountPaid`; `409` para o mesmo reembolso digitado novamente em até 60 segundos ou quando a inscrição mudou durante o salvamento. Retorna `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Reembolsa uma cobrança online, total ou parcialmente, pelo gateway de pagamento. Corpo: `{ amount }`. `400` quando o pagamento não é uma cobrança online, quando `amount` é maior do que o que resta dessa cobrança após reembolsos anteriores ou maior que o `amountPaid` da inscrição, quando o gateway não oferece suporte a reembolsos, ou quando o gateway recusa. `409` quando outro reembolso da inscrição está em andamento. `404` se o pagamento não existir. Retorna `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Envia um e-mail a cada inscrito `pending` ou `confirmed` do evento que ainda deve saldo e tem um endereço de e-mail: o total, o valor pago e o saldo, com um link para pagar. Retorna `{ sent }`. `404` se o evento não existir |

## Tipos de inscrição

Caminho base: `/content/registrations/types`

Tipos de participante (por exemplo, Adulto e Criança) definem o preço por participante. Campos: `eventId`, `name`, `description`, `price`, `depositAmount` (opcional; cobrado por participante no momento da inscrição, em vez do preço integral), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` e `active`. Os limites de idade são armazenados para que os clientes os apliquem; a API não os impõe.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/event/:eventId?churchId=` | Public | — | Lista os tipos de participante ativos de um evento, ordenados por `sort`, cada um com `used` (participantes desse tipo em inscrições `pending` ou `confirmed`) e `remainingCapacity` (`null` quando o tipo não tem `capacity`). `400` sem `churchId` |
| POST | `/` | JWT | Registrations.Edit | Cria ou atualiza tipos de participante (em lote). `400` quando um `depositAmount` é zero ou menor, ou maior que o `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Exclui um tipo de participante |

## Seleções de inscrição

Caminho base: `/content/registrations/selections`

Seleções são complementos com preço escolhidos por quantidade. Campos: `eventId`, `name`, `description`, `price`, `capacity` (quantidade total disponível somando todas as inscrições), `maxQuantity`, `sort` e `active`. `maxQuantity` é armazenado para que os clientes o apliquem; a API não o impõe.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/event/:eventId?churchId=` | Public | — | Lista as seleções ativas de um evento, ordenadas por `sort`, cada uma com `used` (quantidade total escolhida em inscrições `pending` ou `confirmed`) e `remainingCapacity` (`null` quando a seleção não tem `capacity`). `400` sem `churchId` |
| POST | `/` | JWT | Registrations.Edit | Cria ou atualiza seleções (em lote) |
| DELETE | `/:id` | JWT | Registrations.Edit | Exclui uma seleção |

## Cupons de inscrição {#registration-coupons}

Caminho base: `/content/registrations/coupons`

Códigos de desconto para um evento. Campos: `eventId`, `code` (comparado sem diferenciar maiúsculas e minúsculas), `discountType` (`percent` ou `amount`), `value`, `startDate`, `endDate`, `minMembers` (menor número de participantes), `maxUses` e `active`. Um desconto percentual retira `value` por cento do total, e um desconto em valor subtrai `value`; o total nunca fica abaixo de zero. Um código é recusado com um destes motivos: `not-found`, `inactive`, `not-started`, `expired`, `min-members` ou `max-uses`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Lista os códigos de desconto de um evento, cada um com `uses` (as inscrições `pending` e `confirmed` que o usaram) |
| POST | `/validate` | Public | — | Verifica um código de desconto antes do checkout. Corpo: `{ churchId, eventId, code, memberCount? }` (`memberCount` assume 1 por padrão). Retorna `{ valid: true, discountType, value }` ou `{ valid: false, reason }`. `400` sem `churchId`; `429` após 30 verificações por hora a partir de um mesmo endereço IP |
| POST | `/` | JWT | Registrations.Edit | Cria ou atualiza códigos de desconto (em lote) |
| DELETE | `/:id` | JWT | Registrations.Edit | Exclui um código de desconto |

## Arquivos

Caminho base: `/content/files`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Obtém arquivos pelo tipo e pelo ID do conteúdo. O tipo `person` (arquivos no registro de uma pessoa, com o ID da pessoa como `contentId`) exige People.View (`401`) |
| GET | `/` | JWT | — | Lista todos os arquivos do site da igreja |
| GET | `/:id` | JWT | — (People.View for person files) | Obtém um arquivo pelo ID. Um arquivo de pessoa (tipo de conteúdo `person`) exige People.View (`401`) |
| GET | `/download/:id` | Public | — | Baixa um arquivo pelo ID. A resposta normalmente é um redirecionamento `302` para o local onde os bytes estão armazenados; para um arquivo de uma conta conectada do Google Drive, Dropbox ou OneDrive, trata-se de um link de provedor de curta duração, reutilizado por até 30 minutos. Arquivos com tipo de conteúdo `website` ou `arrangement` são abertos a qualquer pessoa. Os demais exigem um JWT da igreja do arquivo (`401`). Arquivos de pessoa (tipo `person`) exigem os valores de query `exp` e `sig` assinados emitidos por `/download/:id/link` (`401` quando ausentes, incorretos ou expirados). `404` se o arquivo não existir |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Obtém uma URL para baixar um arquivo: `{ url }`. Para a maioria dos arquivos, é o `contentPath` do arquivo. Para um arquivo de pessoa, é um link `/download/:id` assinado, válido por 5 minutos, e quem chama precisa de People.View (`401`). `404` se o arquivo não existir |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Descobre onde está armazenado o arquivo de sincronização do FreeShow de uma equipe. `teamId` é o ID do grupo e `fileName` precisa ser `current.zip` ou `previous.zip` (`400` caso contrário). Retorna `{ external: false }` quando o arquivo está no host de conteúdo da plataforma, no caminho habitual, ou `{ external: true, url, md5, modified, size }` quando o Google Drive conectado da igreja o armazena (só `external` é retornado até o primeiro envio) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Envia arquivos (base64). *Também permitido se o usuário for membro do grupo correspondente ao `contentId` (somente tipo de conteúdo `group`). O conteúdo base64 não pode ser decodificado para mais de 25 MB (`400` `file_too_large`). Um lote que contém um arquivo de pessoa (tipo `person`) exige People.Edit: cada arquivo do lote precisa ser um arquivo de pessoa com o ID da pessoa como `contentId` e um `fileName` (`400` `invalid_file`), cada um é sempre salvo como um arquivo novo, e os arquivos de uma pessoa podem somar no máximo 100 MB (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Obtém uma URL de upload pré-assinada do S3. *Também permitido para membros do grupo. Máximo de 100 MB por item de conteúdo. Para um arquivo de pessoa (tipo `person`), quem chama precisa de People.Edit, `contentId` precisa ser o ID da pessoa e `fileName` é obrigatório (`400` `invalid_file`), e os arquivos de uma pessoa podem somar no máximo 100 MB (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Exclui um arquivo e o remove do armazenamento. *Também permitido para membros do grupo. Excluir um arquivo de pessoa (tipo `person`) exige People.Edit. `404` se o arquivo não existir |

## Provedores de armazenamento

Caminho base: `/content/storage`

Uma igreja pode conectar o próprio armazenamento para os arquivos enviados por `/content/files`: `googledrive`, `dropbox`, `onedrive` ou um bucket compatível com S3 (`s3`). Um provedor fica habilitado por vez, e sem nenhum habilitado os arquivos vão para o armazenamento padrão da plataforma. Veja [Armazenamento próprio (bring-your-own)](../../architecture/byos-storage.md) para os fluxos de upload e download.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Lista os registros de provedor de armazenamento da igreja como `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. Os segredos nunca são retornados: `apiKey` e `apiSecret` aparecem como `********` quando definidos, e `connected` indica se há tokens OAuth armazenados |
| GET | `/status` | JWT | — | Obtém o armazenamento que os envios da igreja usam atualmente: `{ provider }` (`churchapps` é o padrão da plataforma), além de `usedBytes` e `quotaBytes` quando o provedor informa uma cota, ou `error: "unavailable"` quando a consulta da cota falha |
| POST | `/providers` | JWT | Content.Edit | Cria ou atualiza registros de provedor (em lote). Campos: `provider`, `enabled`, `apiKey`, `apiSecret` e `settings` (uma string JSON; para `s3`, contém `endpoint`, `region`, `bucket` e `publicBase`). Um item sem `id` atualiza o registro existente da igreja para o mesmo `provider`. Enviar `********` mantém a chave ou o segredo armazenados, e tokens OAuth não podem ser definidos por esta rota. Habilitar um registro desabilita os outros registros da igreja. `400` quando `settings` não é JSON válido, ou quando seu `endpoint` não é uma URL `https` ou aponta para um host bloqueado ou privado |
| POST | `/exchange` | JWT | Content.Edit | Conclui uma conexão OAuth. Corpo: `{ provider, code, codeVerifier, redirectUri }`, com `provider` sendo `googledrive`, `dropbox` ou `onedrive`. Troca o código de autorização por tokens, armazena-os criptografados no registro da igreja para esse provedor, habilita-o e desabilita os demais. Retorna o registro mascarado. `400` para um provedor desconhecido ou uma troca que falhou |
| DELETE | `/providers/:id` | JWT | Content.Edit | Desconecta um provedor. Quando ainda há arquivos armazenados nele, o registro é mantido, mas desabilitado, para que downloads e exclusões continuem funcionando, e a resposta é `{ disabled: true, fileCount }`. Caso contrário, o registro é excluído |

## Galeria

Caminho base: `/content/gallery`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/stock/:folder` | Public | — | Lista as fotos de banco de imagens de uma pasta |
| GET | `/:folder` | JWT | Content.Edit or group leader | Lista as imagens da galeria de uma pasta. Líderes de qualquer grupo podem chamá-lo sem Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Obtém uma URL de upload pré-assinada do S3 para uma imagem da galeria. Corpo: `{ folder, fileName, contentType?, size? }`. Líderes de qualquer grupo podem chamá-lo sem Content.Edit, mas somente para arquivos `.jpg`, `.jpeg`, `.png`, `.webp` ou `.gif` cujo `contentType`, quando enviado, seja `image/jpeg`, `image/png`, `image/webp` ou `image/gif` (`400` caso contrário); a imagem deles é armazenada com um nome de arquivo aleatório. Retorna um objeto vazio quando a API não armazena arquivos no S3 |
| POST | `/upload` | JWT | Content.Edit or group leader | Envia uma imagem da galeria no corpo da requisição, para instalações próprias que guardam arquivos em disco; quando a API armazena arquivos no S3, retorna `400` e `/requestUpload` deve ser usado. Corpo: `{ folder, fileName, contentType, fileContents }`, com `fileContents` em base64 (no máximo 25 MB, caso contrário `400`). Retorna `{ key }`. Líderes de qualquer grupo podem enviar sem Content.Edit, mas somente imagens `.jpg`, `.jpeg`, `.png`, `.webp` ou `.gif` (`400` caso contrário), que são salvas com um nome de arquivo aleatório |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Exclui uma imagem da galeria |

## Bíblias

Caminho base: `/content/bibles`

Todos os endpoints da Bíblia são públicos (não exigem autenticação). Os dados são obtidos de fontes externas e armazenados em cache local. As requisições ao api.bible expiram após 15 segundos; um timeout retorna **504**.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | Public | — | Lista todas as traduções da Bíblia (busca na fonte se o cache estiver vazio) |
| GET | `/stats?startDate=&endDate=` | Public | — | Obtém as estatísticas de consultas bíblicas de um intervalo de datas |
| GET | `/availableTranslations/:source` | Public | — | Lista as traduções disponíveis de uma fonte (ex.: api.bible) |
| GET | `/updateTranslations` | Public | — | Sincroniza todas as traduções de todas as fontes |
| GET | `/updateTranslations/:source` | Public | — | Sincroniza as traduções de uma fonte específica |
| GET | `/updateCopyrights` | Public | — | Atualiza as informações de direitos autorais das traduções que não as têm |
| GET | `/:translationKey/updateCopyright` | Public | — | Atualiza os direitos autorais de uma tradução específica |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Pesquisa versículos em uma tradução |
| GET | `/:translationKey/books` | Public | — | Obtém os livros de uma tradução (armazena em cache localmente) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Obtém os capítulos de um livro (armazena em cache localmente) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Obtém os versículos de um capítulo (armazena em cache localmente) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Obtém o texto de um intervalo de versículos. Registra as consultas. Algumas traduções ignoram o cache por questões de licenciamento |

### Exemplo: obter o texto de versículos

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Músicas

Caminho base: `/content/songs`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/search?q=` | JWT | — | Pesquisa músicas por termo |
| GET | `/categories` | JWT | — | Os nomes de categoria de músicas da igreja, do mais usado para o menos usado |
| GET | `/:id` | JWT | — | Obtém uma música pelo ID |
| GET | `/` | JWT | Content.Edit | Lista todas as músicas |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza músicas (em lote). `categoryName` é aparado e cortado em 50 caracteres; um valor vazio o limpa |
| POST | `/import` | JWT | — | Importa músicas do FreeShow (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui uma música |

## Detalhes de músicas

Caminho base: `/content/songDetails`

Os detalhes de músicas são globais (não limitados a uma igreja). Eles representam os metadados canônicos das músicas, compartilhados entre igrejas.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém os detalhes de uma música pelo ID (global) |
| GET | `/` | JWT | — | Lista os detalhes de músicas da igreja. Com `?limit=&offset=&search=&category=` (qualquer um deles) retorna `{ songDetails, count }`, uma página de linhas com o `songId` e o `categoryName` de cada música; `category` mantém somente as músicas dessa categoria |
| POST | `/create` | JWT | — | Cria detalhes de música a partir do ID do PraiseCharts (retorna os existentes se já tiverem sido criados). Busca automaticamente os metadados no PraiseCharts e no MusicBrainz |
| POST | `/` | JWT | — | Cria ou atualiza detalhes de músicas (em lote) |

## Links de detalhes de músicas

Caminho base: `/content/songDetailLinks`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um link de detalhes de música pelo ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Obtém todos os links de um detalhe de música |
| GET | `/church/:service` | JWT | Content.Edit | Lista os links de um serviço (o valor `service` do link, como `CCLI` ou `Spotify`) para cada música da biblioteca da igreja |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza links de detalhes de músicas (em lote). Busca automaticamente os dados do MusicBrainz quando há vínculo. `400` quando o `serviceKey` de um link `MusicBrainz` não é um ID de gravação (um UUID). Os detalhes de músicas são compartilhados entre igrejas, então, para quem chama sem Server.Admin: um link existente só pode ser alterado enquanto nenhuma outra igreja usar as músicas desse detalhe (`403` caso contrário, e também quando o `id` é desconhecido ou o `songDetailId` não corresponde ao link armazenado); a `url` é recalculada no servidor a partir de `service` e `serviceKey` para os serviços que a API conhece (como `CCLI`, `Spotify` e `YouTube`); e um link de qualquer outro serviço, ou com um `serviceKey` vazio ou que contenha espaços em branco, só é aceito em um detalhe de música que nenhuma outra igreja usa (`400` caso contrário) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um link de detalhes de música. Sem Server.Admin, `403` quando o link não existe ou seu detalhe de música é usado pelas músicas de outra igreja |

## Arranjos

Caminho base: `/content/arrangements`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um arranjo pelo ID |
| GET | `/song/:songId` | JWT | Content.Edit | Obtém os arranjos de uma música |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Obtém os arranjos de um detalhe de música |
| GET | `/` | JWT | Content.Edit | Lista todos os arranjos. Adicione `?summary=1` para omitir as letras (usado pelas exportações da página de Músicas, já que a lista completa de uma biblioteca grande pode ultrapassar o limite de resposta de 6 MB) |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza arranjos (em lote) |
| POST | `/freeShow/missing` | JWT | — | Encontra IDs do FreeShow que não existem na igreja. Corpo: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Exclui um arranjo (também exclui as tonalidades; exclui a música se não restar nenhum arranjo) |

## Tonalidades de arranjos

Caminho base: `/content/arrangementKeys`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/presenter/:churchId/:id` | Public | — | Obtém a tonalidade do arranjo com os dados completos da música para a visualização do apresentador |
| GET | `/:id` | JWT | — | Obtém uma tonalidade de arranjo pelo ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Obtém as tonalidades de um arranjo |
| GET | `/` | JWT | Content.Edit | Lista todas as tonalidades de arranjos |
| POST | `/` | JWT | Content.Edit | Cria ou atualiza tonalidades de arranjos (em lote) |
| DELETE | `/:id` | JWT | Content.Edit | Exclui uma tonalidade de arranjo |

## Configurações

Caminho base: `/content/settings`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/my` | JWT | — | Obtém as configurações do usuário atual |
| GET | `/` | JWT | Settings.Edit | Obtém todas as configurações da igreja |
| GET | `/public/:churchId` | Public | — | Obtém as configurações públicas de uma igreja (retornadas como pares chave-valor) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Lista as configurações de importação automática de sermões da igreja. Cada configuração `autoImportSermons` volta como `{ id, churchId, keyName, playlistId }`, mais seu canal como `youtubeChannelId` ou `vimeoChannelId`. Com `playlistId` e `channelId` informados juntos, só a importação dessa playlist e desse canal é retornada (array vazio quando não há nenhuma); `type` indica então se `channelId` é um canal do `youtube`, caso contrário é tratado como um canal do Vimeo |
| POST | `/my` | JWT | — | Salva configurações no nível do usuário (com suporte a upload de imagem em base64) |
| POST | `/` | JWT | Settings.Edit | Salva configurações no nível da igreja (com suporte a upload de imagem em base64). Um lote que inclua a configuração `blogFooterHtml` também exige Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Exclui uma configuração do usuário |

## Pré-visualização

Caminho base: `/content/preview`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/data/:key` | Public | — | Carrega os dados de pré-visualização da transmissão de uma igreja pela chave de subdomínio (abas, links, serviços, sermões) |

## Galeria (fotos de banco de imagens)

Caminho base: `/content/stock`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/search` | Public | — | Pesquisa fotos do banco de imagens Pexels. Corpo: `{ term: "church" }` |

## PraiseCharts

Caminho base: `/content/praiseCharts`

Integração com o PraiseCharts para descoberta de músicas de louvor e download de partituras.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/raw/:id` | JWT | — | Obtém os dados brutos do PraiseCharts de uma música. Retorna `{}` quando o PraiseCharts não tem correspondência |
| GET | `/hasAccount` | JWT | — | Verifica se o usuário tem uma conta do PraiseCharts vinculada |
| GET | `/search?q=` | JWT | — | Pesquisa no catálogo do PraiseCharts |
| GET | `/products/:id?keys=` | JWT | — | Obtém os produtos de uma música (da biblioteca, se autenticado; caso contrário, do catálogo). Retorna `[]` quando não há correspondência |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Obtém os dados brutos de um arranjo da biblioteca |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Baixa um arquivo do PraiseCharts (PDF ou ZIP). Retorna `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Obtém a URL de autorização OAuth do PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Troca o verificador OAuth por um token de acesso e o salva nas configurações do usuário |
| GET | `/library` | JWT | — | Navega pela biblioteca do PraiseCharts do usuário |

## Suporte

Caminho base: `/content/support`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/createAudio` | Public | — | Converte SSML em áudio MP3 usando o AWS Polly. Corpo: `{ ssml: "<speak>...</speak>" }` |

## Páginas relacionadas

- [Arquitetura do construtor de sites](../../architecture/website-builder.md) -- Como páginas, seções, elementos, posts e redirecionamentos se conectam entre os aplicativos
- [Inscrições em eventos](../../architecture/registrations.md) -- Modelo de dados, preços, capacidade, fluxos de pagamento, reembolso e lista de espera por trás dos endpoints de inscrição
- [Armazenamento próprio (bring-your-own)](../../architecture/byos-storage.md) -- Os provedores de armazenamento por trás de `/content/storage` e os fluxos de upload e download de arquivos
- [Endpoints de Membership](./membership.md) -- Pessoas, igrejas, grupos, funções, permissões
- [Endpoints de Attendance](./attendance.md) -- Rastreamento de cultos e visitas
- [Autenticação e permissões](./authentication.md) -- Fluxo de login, JWT, modelo de permissões
- [Estrutura do módulo](../module-structure.md) -- Padrões de organização do código
