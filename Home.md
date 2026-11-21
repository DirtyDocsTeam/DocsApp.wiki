# DocsApp — документация

Сервис оформления документов: на входе Markdown или шаблон DOCX, на выходе
DOCX / PDF / ODT с соблюдением стилей — библиотека тем и коллекций стилей, извлечение стилей из готовых документов, валидация оформления до рендера, публичный API с токенами.
## Структура каталога

| Путь          | Что внутри                                                                                                             |
| ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `README.md`   | этот файл: описание проекта и правила работы с каталогом                                                               |
| `design/`     | архитектура: [лендинг раздела](design), [C4-контекст, отклонения, ERD и черновик схемы БД](design--design) |
| `api/`        | контракты API, **собранные из кода** (`index.md`, `rest.md`, `graphql.md`, `grpc.md`)                                  |
| `md-spec/`    | [лендинг раздела](md-spec): собственный диалект Markdown — рамка и эталоны GFM/GLFM                          |
| `glossary.md` | [глоссарий](glossary): канонические термины предметной области                                                      |
| `research/`   | [лендинг раздела](research) и исследования                                                                   |
| `qa/`         | [лендинг раздела](qa): что складывать в QA — тест-кейсы, чек-листы, отчёты ревью; пока пусто                 |
## Как добавить страницу

- Кладите файл в `documentation/<раздел>/<имя>.md` и коммитьте в `main` — вики обновится сама.
- Имя файла — латиница, цифры, дефисы: `documentation/research/docx-style-extraction.md`.
  Имя страницы собирается из пути: `research/docx-style-extraction.md` → `research--docx-style-extraction`.
- `README.md` (или `index.md`) внутри подраздела становится лендингом раздела:
  `documentation/research/README.md` → страница `research`, первой в навигации.
- Всё, что не `.md` (картинки, `.drawio`, `.pdf`, `.sql`, PoC-скрипты), считается артефактом: попадает  в авто-блок «Файлы в этой папке» своей страницы и в общий инвентарь **Artifacts**. В авто-перечислении  всё показывается ссылкой на файл в репозитории, без встраивания; `png`/`svg` рядом с `.drawio`  трактуется как предпросмотр диаграммы и отдельной строкой не дублируется.
- Относительные ссылки переписываются автоматически: `.md` → страница вики (или blob-ссылка, если файл  не публикуется), изображения → raw-URL, прочие файлы → ссылка на репозиторий.  Ссылки за пределы `documentation/` оставляйте абсолютными — относительные в вики сломаются.
- Файлы, начинающиеся с точки, и страницы без маркера `wiki-sync:managed` синхронизатор не трогает:  страницы, созданные в вики руками, не удаляются.

## Как обновляется вики

- **Автоматически:** push в `main` с изменениями в `documentation/**`, в скрипте синхронизации или в самом  workflow. Дополнительно: ручной запуск (`workflow_dispatch`) и еженедельное расписание  (понедельник, 06:00 UTC) — чтобы подтянуть даты последних коммитов в индекс страниц.
- **Workflow:** `.github/workflows/docs-wiki-sync.yml`, генератор — `.github/scripts/wiki_sync.py`  (только стандартная библиотека Python).
- **Контракты API собираются перед синхронизацией:** шаг `make api-docs` (скрипт
  `.github/scripts/api_docs.py`) перегенерирует `documentation/api/` из кода — REST по аннотациям  Jakarta REST, GraphQL по MicroProfile GraphQL, gRPC по `.proto`; готовые OpenAPI (JSON) и SDL  из сборки имеют приоритет. Для сервисов без кода/аннотаций поддерживается декларативный  YAML-контракт рядом с сервисом (`framework = "api-contracts"`, пример —  `backend/s3-gateway/api-contracts.yaml`). Правила сбора и список источников — в  [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml), руками эти страницы не правятся. Если сборка контрактов  падает, вики не перезаписывается.
- **Что нужно один раз настроить в репозитории:** включённая Wiki с хотя бы одной страницей, созданной  через UI (иначе git-репозитория `<repo>.wiki.git` не существует), и секрет `WIKI_TOKEN` — классический  PAT со scope `repo` (fine-grained-токены прав на вики не дают).
- **Локальный предпросмотр** без публикации (флаг `--wiki /tmp/wiki` пишет в указанную папку вместо  клонирования вики, `--push` добавляет коммит и пуш; по умолчанию скрипт клонирует вики по `WIKI_TOKEN`
  и пушит изменения):

```bash
make docs-preview      # = make api-docs + wiki_sync в /tmp/wiki-dry
make api-docs-check    # проверить, что страницы контрактов соответствуют коду
```

## Чего в каталоге быть не должно

- Секретов, токенов, ключей и конфигурации окружений.
- Документов пользователей и персональных данных: примеры и фикстуры — обезличенные и минимальные.
- Крупных бинарников и сгенерированных артефактов сборки — для них есть внешнее хранилище.
- Правок только в вики: следующий запуск синхронизации их перезапишет.
- Правок руками в `documentation/api/`: каталог генерируется и не коммитится — меняйте код или
  [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml).

## Статус разделов

- `design/` — диаграммы и схема БД. Источник правды по архитектуре — C4-контекст
  (`design/context.drawio`); схема — Liquibase-чанжлог `backend/api/src/main/resources/db/changelog`.
  Из чанжлога собираются `design/db.sql` (`make db-schema`), SVG ERD `design/schema.svg` и текстовый Mermaid
  `design/erd.md` (`make db-erd`) —
  руками эти файлы не правятся. Открытые расхождения и дефекты DDL перечислены
  в [`design/design.md`](design--design).
- `api/` — генерируется, в репозитории не хранится: `make api-docs` собирает контракты из кода
  по правилам [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml) перед каждой публикацией вики.
- `research/` — исследования с проверенными цифрами и PoC-скриптом экстрактора стилей.
- `qa/` — пока пусто; тест-кейсы и отчёты ревью по основной конверсии складывать сюда.

## Разделы

| Страница | Файл в репозитории | Обновлено |
|---|---|---|
| [GraphQL API](api--graphql) | `api/graphql.md` | — |
| [gRPC API](api--grpc) | `api/grpc.md` | — |
| [API: контракты](api) | `api/index.md` | — |
| [REST API](api--rest) | `api/rest.md` | — |
| [Дизайн и проектирование](design) | `design/README.md` | 2026-11-11 |
| [Архитектура: C4-контекст, ERD и схема БД](design--design) | `design/design.md` | 2026-11-21 |
| [ERD: модель данных](design--erd) | `design/erd.md` | 2026-11-18 |
| [Глоссарий](glossary) | `glossary.md` | 2026-11-11 |
| [Спецификация Markdown DocsApp](md-spec) | `md-spec/README.md` | 2026-11-21 |
| [Пример GFM (GitHub Flavored Markdown)](md-spec--gfm-example) | `md-spec/gfm-example.md` | 2026-11-21 |
| [Пример GLFM (GitLab Flavored Markdown)](md-spec--glfm-example) | `md-spec/glfm-example.md` | 2026-11-21 |
| [QA и тестирование](qa) | `qa/README.md` | 2026-11-11 |
| [UserStory](qa--userstory) | `qa/UserStory.md` | 2026-11-21 |
| [Исследования](research) | `research/README.md` | 2026-11-04 |
| [Подход «Книга в Markdown» — разбор и переносимость (issue #11)](research--book-to-markdown-approach) | `research/book-to-markdown-approach.md` | 2026-11-04 |
| [Извлечение стилей из DOCX — исследование (issue #8)](research--docx-style-extraction) | `research/docx-style-extraction.md` | 2026-11-04 |
| [PoC: экстрактор стилей из DOCX](research--poc) | `research/poc/README.md` | 2026-11-04 |
| [API, jobs, media, and theme lifecycle](superpowers--specs--2026-11-18-api-jobs-media-themes-design) | `superpowers/specs/2026-11-18-api-jobs-media-themes-design.md` | 2026-11-18 |
| [OIDC and API-token authentication](superpowers--specs--2026-11-18-oidc-and-api-token-authentication-design) | `superpowers/specs/2026-11-18-oidc-and-api-token-authentication-design.md` | 2026-11-18 |
| [Theme collection membership commands](superpowers--specs--2026-11-18-theme-collection-membership-design) | `superpowers/specs/2026-11-18-theme-collection-membership-design.md` | 2026-11-18 |
| [Theme style CRUD](superpowers--specs--2026-11-18-theme-style-crud-design) | `superpowers/specs/2026-11-18-theme-style-crud-design.md` | 2026-11-18 |

## Артефакты

Всего файлов вне Markdown: **7** (картинки: 2, drawio: 1, прочее: 4). Полный инвентарь со встроенными картинками и ссылками — страница **[Artifacts](Artifacts)**.

## Быстрые ссылки

- [Репозиторий](https://github.com/DirtyDocsTeam/DocsApp) · [Issues](https://github.com/DirtyDocsTeam/DocsApp/issues)
- [Все артефакты](Artifacts) · [documentation/ в репозитории](https://github.com/DirtyDocsTeam/DocsApp/tree/main/documentation)

## Как добавить страницу

1. Положите файл `documentation/<раздел>/<имя>.md` и запушьте в `main` — вики обновится сама (workflow `docs → wiki`).
2. Первая строка — заголовок `# Название страницы`, дальше обычный Markdown.
3. Имя файла — латиница, цифры, дефисы: `documentation/research/docx-style-extraction.md`.
   Имя страницы в вики получается из пути: `documentation/research/docx-style-extraction.md` → `research--docx-style-extraction`
   (раздел и имя соединяются `--`, вложенность растёт так же: `a/b/c.md` → `a--b--c`).
4. Ссылки на соседние страницы пишите **относительными** — `[отчёт](../research/docx-style-extraction.md)`
   или `[отчёт](docx-style-extraction.md)`: при синке они превращаются в ссылки вики.
5. Внешние ссылки (`https://…`) и `#anchor` остаются как есть.
6. Нужна страница-описание раздела — заведите `documentation/<раздел>/README.md` (или `index.md`): она
   опубликуется как страница с именем раздела (`documentation/research/README.md` → `research`) и встанет первой в навигации.
7. Страницы из вики править бесполезно — они перезаписываются из `documentation/`. Источник правды — репозиторий.

## Как добавить артефакт (картинка, диаграмма, файл)

1. Кладите файл в ту же папку `documentation/…`, имя — латиница/цифры/дефисы (`documentation/research/erd.svg`).
2. Ссылайтесь на него из md относительным путём — тогда он появится там, где нужно:
   `![ERD](erd.svg)` или `[Пояснение](poc/notes.pdf)`.
3. Как это отображается в вики:

| Формат | Что делает синк |
|---|---|
| `.png .jpg .jpeg .gif .webp .svg .bmp .avif` | ссылка на файл; встроить картинку можно только явно — `![подпись](erd.svg)` в тексте страницы |
| `.drawio` / `.dio` | ссылка на исходник + «открыть в diagrams.net» |
| `.pdf` | ссылка (GitHub показывает PDF в браузере) |
| всё остальное (`.docx .zip .xlsx .py .sql` …) | ссылка на файл в репозитории |

4. Файл, на который никто не сослался, всё равно попадёт в вики: в авто-блок **«Файлы в этой папке»**
   под страницей раздела и в общий инвентарь **[Artifacts](Artifacts)** — в обоих местах он показан
   ссылкой, без встраивания.
5. Предпросмотр для `.drawio` делается экспортом: `drawio --export --format png documentation/x.drawio`.
   Чтобы картинка появилась на странице, сослайтесь на неё в тексте: `![Схема](x.png)`.
6. Ограничения: файлы больше ~50 МБ в git не кладём (для тяжёлых — release assets или S3 и обычная ссылка);
   секреты, токены и персональные данные в `documentation/` не коммитим.

## Как это работает

| Что | Откуда | Где в вики |
|---|---|---|
| Страницы | `documentation/**/*.md` | по одной странице на файл, ссылки переписаны под вики |
| Артефакты | все файлы `documentation/**`, кроме `.md` | ссылки в авто-блоке и в `Artifacts`; картинка встраивается только явной ссылкой `![]()` |
| Главная и навигация | генерируются | `Home`, `_Sidebar`, `_Footer`, `Artifacts` |
| Описание проекта | `documentation/README.md` (если есть), иначе встроенный текст | блок «О проекте» на главной |

Сгенерированные страницы помечены комментарием `wiki-sync:managed`: их перезаписывает workflow,
а страницы, удалённые из `documentation/`, из вики вычищаются. Страницы, созданные руками (без пометки), не трогаются.
Исключить файл/папку из синка можно строкой-шаблоном в `documentation/.wikiignore`
(например `poc/*` или `*.draft.md`).


---

_Главная сгенерирована автоматически из `documentation/`. Описание проекта берётся из `documentation/README.md`._
<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
