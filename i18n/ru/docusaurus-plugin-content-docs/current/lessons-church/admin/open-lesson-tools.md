---
title: "Инструменты формата Open Lesson"
description: "Используйте конструкторы OLF и OLL на Lessons.church, чтобы писать, загружать, просматривать, печатать и скачивать каналы площадок Open Lesson Format и каталоги Open Lesson List."
---

# Инструменты формата Open Lesson

<div class="article-intro">

Lessons.church включает два браузерных инструмента для работы с Open Lesson Format без написания JSON вручную. **Open Lesson Format Builder** редактирует один канал площадки (разделы и действия одного урока), а **Open Lesson List Builder** редактирует каталог провайдера с программами, учебными курсами, уроками и ссылками на площадки. Церкви также открывают конструктор OLF, когда нажимают **Preview / Print** в расписании или **Export to OLF** в уроке.

</div>

<div class="prereqs">
<h4>Перед началом</h4>

- Прочитайте спецификацию [Open Lesson Format](./open-lesson-format.md), чтобы знать названия полей
- Войдите в Lessons.church; инструменты находятся по адресам `lessons.church/tools/olf` и `lessons.church/tools/oll`

</div>

## Open Lesson Format Builder {#open-lesson-format-builder}

Откройте `https://lessons.church/tools/olf`. На странице три блока.

### Venue Details {#venue-details}

Введите поля заголовка канала: **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (URL), **Lesson Description** (markdown) и **Venue Name**.

### Sections {#sections}

1. Нажмите **+ Section**, введите **Name** и нажмите **Save**.
2. В строке раздела нажмите **+ Action**. В форме действия:
   - Выберите **Action Type**: **Say**, **Do**, **Play** или **Note**.
   - При желании введите **Role (Optional)**, например «Leader». Канал записывает роль в первом действии, где она меняется.
   - Для Say, Do и Note напишите содержимое в редакторе markdown. Для Play введите **Display Name** и добавьте файлы.
   - Для действий Play нажмите **Add File** и заполните **Name**, **URL** (прямая ссылка на файл) и в разделе **Video Details** необязательные **Thumbnail**, **Stream URL** (ссылка Vimeo или YouTube для воспроизведения в браузере), **Loop Video** и **Seconds** (длительность, скрыта при зацикливании). Сохраните файл и повторите для слайд-шоу.
3. Нажмите **Save** в действии. Оно появится под разделом с типом, превью содержимого и количеством файлов.
4. Используйте стрелки вверх и вниз, чтобы менять порядок разделов и действий. Нажмите на название раздела или действия, чтобы изменить или удалить его.

### OLF File {#olf-file}

- **Upload** — загрузите существующий файл `.json` с вашего компьютера в конструктор.
- **Download** — сохраните текущий канал как `olf.json`.
- **Print Preview** — откройте то же окно печати, которым пользуются церкви, с форматами **Lessons.church**, **Color Coded** и **Script**.
- **Play Media** — запустите файлы каждого действия Play в режиме Presenter Mode, чтобы проверить, что ссылки работают.

JSON текущего канала показан под кнопками и обновляется по мере редактирования.

### Загрузка канала по URL {#loading-a-feed-by-url}

Добавьте `?feedUrl=` и закодированный URL канала, чтобы открыть размещённый канал напрямую, например `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. Так работают пункт **Export to OLF** в меню **Share** урока и кнопка **Preview / Print** в расписании. Редактирование загруженного канала не меняет источник; скачайте его, чтобы сохранить изменения.

## Open Lesson List Builder {#open-lesson-list-builder}

Откройте `https://lessons.church/tools/oll`, чтобы составить каталог, который внешний провайдер публикует по своему API URL.

1. Нажмите **+ Program** и введите **Id**, **Name**, **Image** и **Description** (markdown). Id должны быть уникальны в вашем каталоге и не меняться со временем, потому что расписания церквей их сохраняют.
2. В строке программы нажмите **+ Study** и заполните те же четыре поля.
3. В строке учебного курса нажмите **+ Lesson**. Помимо **Id**, **Name**, **Image** и **Description**, у урока есть поля **Parent take-home**: **Bottom line**, **Verse**, **Question** и **Optional note** (markdown). Оставьте их пустыми, если у вас нет материалов для родителей.
4. В строке урока нажмите **+ Venue** и введите **Id**, **Name** и **API Url** площадки — адрес, который возвращает канал OLF этой площадки.
5. Меняйте порядок любого уровня стрелками; нажмите на название, чтобы изменить или удалить его.
6. В разделе **OLL File** нажмите **Download**, чтобы сохранить `lessons.json`, или **Upload**, чтобы продолжить редактирование сохранённого каталога. `?feedUrl=` работает и здесь.

Разместите скачанный файл по публичному URL и передайте этот URL церквям как **API URL** провайдера (см. [Сторонние провайдеры](./third-party-providers.md)).

:::warning
Оба инструмента работают полностью в вашем браузере. Ничего не сохраняется на Lessons.church; перезагрузка страницы отбрасывает несохранённую работу, поэтому скачивайте часто.
:::

## Связанные статьи {#related-articles}

- [Open Lesson Format](./open-lesson-format.md) — спецификация поле за полем
- [Сторонние провайдеры](./third-party-providers.md) — как церковь добавляет ваш каталог
- [Руководства для волонтёров](../presenting/volunteer-guides.md) — форматы печати в Print Preview
