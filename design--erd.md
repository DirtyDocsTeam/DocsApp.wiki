# ERD: модель данных

Схема БД диаграммой. Источник правды — Liquibase-чанжлог
`backend/api/src/main/resources/db/changelog/`: из него собираются и [`db.sql`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/db.sql), и диаграмма ниже
(`make db-schema`, `make db-erd`). Руками файл не правим — меняем чанжлог.

![ERD: модель данных](https://raw.githubusercontent.com/DirtyDocsTeam/DocsApp/main/documentation/design/schema.svg)

Текстовый Mermaid-вариант доступен через `python3 .github/scripts/db_schema.py --mermaid`;
в опубликованной документации используется локально сгенерированный SVG.

## Связи

Внешние ключи в том виде, в каком они объявлены в схеме: `ребёнок.колонка` → `родитель.колонка`.

| Ребёнок | Колонка | Родитель | Колонка | Обязательная |
|---|---|---|---|---|
| `api_tokens` | `user_id` | `users` | `id` | да |
| `domain_event_outbox` | `owner_user_id` | `users` | `id` | нет |
| `job_events` | `job_id` | `job_request` | `id` | да |
| `job_expected_media` | `request_id` | `job_request` | `id` | да |
| `job_expected_media` | `user_id` | `users` | `id` | да |
| `job_expected_media` | `media_id` | `media` | `id` | нет |
| `job_media` | `request_id` | `job_request` | `id` | да |
| `job_media` | `media_id` | `media` | `id` | да |
| `job_request` | `parent_request_id` | `job_request` | `id` | нет |
| `job_request` | `processing_media_id` | `media` | `id` | нет |
| `job_request` | `user_id` | `users` | `id` | да |
| `job_request` | `theme_id` | `themes` | `id` | да |
| `job_result` | `request_id` | `job_request` | `id` | да |
| `job_result` | `result_media_id` | `media` | `id` | да |
| `styles` | `theme_id` | `themes` | `id` | да |
| `theme_collection_themes` | `theme_collection_id` | `theme_collections` | `id` | да |
| `theme_collection_themes` | `theme_id` | `themes` | `id` | да |
| `themes` | `owner_user_id` | `users` | `id` | нет |
| `user_theme_collections` | `user_id` | `users` | `id` | да |
| `user_theme_collections` | `theme_collection_id` | `theme_collections` | `id` | да |

---

<a id="files"></a>

### Файлы в этой папке

_Сгенерировано автоматически: артефакты рядом со страницей, на которые в тексте нет ссылки._

- [context.drawio](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/context.drawio) — исходник draw.io (35.7 КБ) · [открыть в diagrams.net](https://app.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2FDirtyDocsTeam%2FDocsApp%2Fmain%2Fdocumentation%2Fdesign%2Fcontext.drawio)

- [context.jpg](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/context.jpg) — изображение (209.8 КБ)

- [layout.example.yaml](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/layout.example.yaml) — файл (372 Б)

- [layout.yaml](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/layout.yaml) — файл (418 Б)

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
