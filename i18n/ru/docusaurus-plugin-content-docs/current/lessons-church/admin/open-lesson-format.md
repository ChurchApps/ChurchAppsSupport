---
title: "Открытый формат урока"
description: "Спецификация формата для сторонних поставщиков учебных программ на Lessons.church: дерево программ и поля JSON фида площадки, действия и медиафайлы."
---

# Открытый формат урока

<div class="article-intro">

Открытый формат урока (Open Lesson Format) — это стандартизированная JSON-схема, которая позволяет сторонним поставщикам контента публиковать учебные материалы для Lessons.church. Любая организация, которая размещает фид в этом формате, может быть добавлена церковью как внешний поставщик, и её уроки можно будет планировать и воспроизводить наравне со встроенной библиотекой.

</div>

## Как это работает {#how-it-works}

Поставщик размещает два типа конечных точек:

1. **Provider Tree** — один URL, который возвращает полный каталог программ, курсов, уроков и площадок. Каждая площадка содержит URL фида, ведущий к подробному содержимому урока.
2. **Venue Feed** — один URL на каждую площадку, который возвращает полное содержимое урока (разделы, действия и медиафайлы).

Когда церковь добавляет ваш URL провайдера в Lessons.church, платформа загружает ваше дерево, чтобы найти доступный контент, а затем по требованию загружает фиды отдельных площадок.

## Дерево провайдера {#provider-tree}

Ваш URL провайдера должен возвращать JSON-объект следующей структуры:

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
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

### Поля дерева {#tree-fields}

| Поле | Тип | Описание |
|-------|------|-------------|
| `programs[].id` | string | Уникальный идентификатор программы |
| `programs[].name` | string | Отображаемое название |
| `programs[].slug` | string | Название для URL |
| `programs[].image` | string | URL изображения программы (необязательно) |
| `programs[].about` | string | Описание (необязательно) |
| `studies[].id` | string | Уникальный идентификатор курса |
| `studies[].name` | string | Отображаемое название |
| `studies[].slug` | string | Название для URL |
| `studies[].image` | string | URL изображения курса (необязательно) |
| `lessons[].id` | string | Уникальный идентификатор урока |
| `lessons[].name` | string | Отображаемое название |
| `lessons[].slug` | string | Название для URL |
| `lessons[].title` | string | Полный заголовок |
| `lessons[].image` | string | URL изображения урока (необязательно) |
| `lessons[].description` | string | Краткое описание урока (необязательно). Каталожный текст для преподавателей, которые просматривают библиотеку, — не материал для дома для родителей. |
| `lessons[].bottomLine` | string | Главная мысль для дома для родителей, одно предложение (необязательно) |
| `lessons[].verse` | string | Ссылка на стих для запоминания и краткий текст (необязательно) |
| `lessons[].parentQuestion` | string | Один вопрос, который родители задают дома (необязательно) |
| `lessons[].parentNote` | string | Дополнительная заметка для родителей (markdown, необязательно) |
| `venues[].id` | string | Уникальный идентификатор площадки |
| `venues[].name` | string | Название площадки (например, «Kids», «Adults», «Youth») |
| `venues[].apiUrl` | string | URL, возвращающий фид площадки (см. ниже) |

Четыре поля для дома для родителей (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) необязательны как в дереве, так и в фиде площадки. Если их нет, они считаются пустыми. Не копируйте в них `description`.

**Площадки (venues)** представляют разные версии одного и того же урока, адаптированные для разной аудитории (возрастные группы, условия и т. д.).

## Фид площадки {#venue-feed}

Каждый `apiUrl` площадки должен возвращать JSON-объект, соответствующий этой схеме:

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Поля фида площадки {#venue-feed-fields}

#### Корневой объект {#root-object}

| Поле | Тип | Описание |
|-------|------|-------------|
| `id` | string | Идентификатор площадки |
| `name` | string | Название площадки |
| `lessonId` | string | Идентификатор урока |
| `lessonName` | string | Отображаемое название урока (Lessons.church передает сюда заголовок урока) |
| `lessonImage` | string | URL изображения урока |
| `lessonDescription` | string | Краткое описание урока (каталожный текст) |
| `bottomLine` | string | Главная мысль для дома для родителей, одно предложение (необязательно) |
| `verse` | string | Ссылка на стих для запоминания и краткий текст (необязательно) |
| `parentQuestion` | string | Один вопрос, который родители задают дома (необязательно) |
| `parentNote` | string | Дополнительная заметка для родителей, markdown (необязательно) |
| `studyName` | string | Название родительского курса |
| `studySlug` | string | Название для URL родительского курса |
| `programName` | string | Название родительской программы |
| `programSlug` | string | Название для URL родительской программы |
| `programAbout` | string | Описание программы |
| `downloads` | array | Пакеты файлов для загрузки, показываются в разделе **Downloads** боковой панели урока |
| `sections` | array | Упорядоченные разделы урока |

#### Раздел (Section) {#section}

| Поле | Тип | Описание |
|-------|------|-------------|
| `id` | string | Идентификатор раздела |
| `name` | string | Название раздела |
| `sort` | number | Порядок отображения |
| `materials` | string | Материалы или заметки по подготовке (необязательно) |
| `actions` | array | Упорядоченные действия внутри раздела |

#### Действие (Action) {#action}

| Поле | Тип | Описание |
|-------|------|-------------|
| `id` | string | Идентификатор действия |
| `actionType` | string | Одно из: `say`, `do`, `note`, `play` (см. «Типы действий» ниже) |
| `content` | string | Текст или название медиа |
| `sort` | number | Порядок отображения |
| `role` | string | Название роли, например «Leader» или «Host» (необязательно); указывайте там, где роль меняется |
| `roleId` | string | Идентификатор роли (необязательно) |
| `files` | array | Медиафайлы для действий `play` (необязательно) |

#### Файл (File) {#file}

| Поле | Тип | Описание |
|-------|------|-------------|
| `id` | string | Идентификатор файла |
| `name` | string | Имя файла |
| `url` | string | Прямой URL для скачивания |
| `streamUrl` | string | URL потоковой передачи, например ссылка Vimeo (необязательно) |
| `fileType` | string | MIME-тип (например, `video/mp4`, `image/jpeg`) |
| `seconds` | number | Длительность аудио- или видео в секундах (необязательно) |
| `bytes` | number | Размер файла в байтах (необязательно) |
| `thumbnail` | string | URL миниатюры (необязательно) |
| `loop` | boolean | Нужно ли зациклить медиа (необязательно, по умолчанию false) |

#### Загрузка (Download) {#download}

| Поле | Тип | Описание |
|-------|------|-------------|
| `name` | string | Название пакета загрузки (например, «Printable Materials») |
| `files` | array | Файлы в этом пакете загрузки (те же поля, что и у File выше) |

## Типы действий {#action-types}

| Тип | Назначение |
|------|---------|
| `say` | Текст, который ведущий читает или пересказывает. Отображается в виде речевых пузырей. Markdown. |
| `do` | Инструкция или задание для выполнения. Отображается в виде чек-листа. Markdown. |
| `note` | Справочная информация или напоминание для волонтёра, вслух не читается. Markdown. |
| `play` | Воспроизведение медиа — видео, изображения или слайд-шоу. Обязательно содержит `files`. В `content` указывается отображаемое название. |

Это четыре типа, которые отображают страница урока Lessons.church, приложение B1 и FreePlay. Любое другое значение зрителем игнорируется, поэтому придерживайтесь этих четырёх. Задавайте `role` у первого действия каждой новой группы ролей внутри раздела. Страница урока не выводит названия ролей, поэтому само содержание должно ясно показывать, кто действует.

Когда Lessons.church публикует собственный контент как фид, действия `Say`, `Do`, `Note` и `Play` становятся этими типами в нижнем регистре, действия `Add-on` становятся `play`, а действия `Download` не включаются в `sections` (их пакеты вместо этого появляются в `downloads`).

## Создание фида без написания JSON {#building-a-feed-without-writing-json}

[Конструктор Open Lesson Format](./open-lesson-tools.md) по адресу `lessons.church/tools/olf` создает фид площадки по форме, а конструктор Open Lesson List по адресу `lessons.church/tools/oll` создает дерево провайдера. Оба скачивают JSON, который вы размещаете у себя.

:::tip
Чтобы увидеть работающий пример фида, откройте встроенное дерево контента Lessons.church по адресу `https://api.lessons.church/lessons/public/tree` и загрузите из него любой URL фида площадки.
:::

## Связанные статьи {#related-articles}

- [Инструменты Open Lesson Format](./open-lesson-tools.md) — создание и предпросмотр фидов в браузере
- [Сторонние провайдеры](./third-party-providers.md) — как церковь подключает ваш фид
- [Внешние провайдеры](../browsing/external-providers.md) — что видят церкви после подключения
