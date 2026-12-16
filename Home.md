# DocsApp — документация

Сервис оформления документов: на входе Markdown или шаблон DOCX, на выходе DOCX / PDF / ODT с соблюдением
стилей — библиотека тем и коллекций стилей, извлечение стилей из готовых документов, валидация оформления
до рендера, публичный API с токенами.

Это точка входа в проектную документацию для разработчиков: что где лежит и что считается правдой.
Правила самого каталога — в [«Как вести документацию»](contributing), термины — в
[глоссарии](glossary), продуктовое намерение и инварианты — в
[`.agents/PROJECT.md`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/.agents/PROJECT.md).

## Контур системы

Единственный вход — `Ingress` (HAProxy): REST/GraphQL идут в API, OIDC — в Keycloak, пути объектов — в
S3-шлюз.

- **Main API Plane** — `backend/api/`, Quarkus на JVM (Kotlin). Держит GraphQL и REST, задания и данные в
  PostgreSQL, проверяет токены Keycloak и раздаёт работы воркерам по gRPC.
- **S3 Gateway Plane** — `backend/s3-gateway/`, Go. Отдаёт статику и медиа: токен и путь объекта спрашивает
  у API по gRPC, в объектное хранилище ходит сам.
- **Воркеры** — отдельные деплойменты, а не модули API: `WorkerC` конвертация (C#), `WorkerV` валидация
  (C#/C++), `WorkerT` шаблоны (Python), `WorkerG` генерация стилей (Python). Внешняя LLM доступна только
  `WorkerG`.
- **Данные** — PostgreSQL (пользователи, токены, стили, задания, аудит) и SeaweedFS (исходники, вложения,
  результаты, статика). Клиент объектное хранилище напрямую не адресует.

Задание живёт дольше одного HTTP-запроса: API принимает файл, отвечает `202` с id и URL статуса и ставит
работу воркеру; воркер ведёт её через `QUEUED → PARSING → RENDERING → BUILDING → VALIDATING` до
терминального статуса, клиент опрашивает статус. Результат хранится 3 часа, вложения — 7 дней.

## Карта документации

| Раздел | Что внутри | Когда открывать |
|---|---|---|
| [`design/`](design) | C4-контекст, расшифровка контейнеров и связей, ERD (SVG + Mermaid), черновик DDL | меняете архитектуру или схему БД, ищете границу сервиса |
| [`api/`](api) | контракты REST, GraphQL и gRPC, собранные из кода | нужен контракт эндпоинта, схемы или `.proto` |
| [`md-spec/`](md-spec) | собственный диалект Markdown: рамка спецификации и эталоны GFM/GLFM | пишете парсер, валидатор или превью |
| [`research/`](research) | исследования под задачи: извлечение стилей из DOCX, перенос подхода «Книга в Markdown», PoC | выбираете подход и нужны проверенные цифры |
| [`qa/`](qa) | UserStory; тест-кейсы, чек-листы и отчёты ревью — пока пусто | проверяете приёмку или пишете тест-кейс |
| [`glossary.md`](glossary) | канонические термины предметной области | сомневаетесь, как называется сущность |
| [`contributing.md`](contributing) | как добавить страницу, что собирается скриптами, как обновляется вики | правите сам каталог документации |

## Что считается правдой

| Тема | Источник правды | Производные |
|---|---|---|
| Продукт: возможности, ограничения, безопасность, хранение | [`.agents/PROJECT.md`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/.agents/PROJECT.md) | [`design/design.md`](design--design), глоссарий |
| Архитектура | C4-контекст [`design/context.drawio`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/docs/design/context.drawio): направление связи задаёт наконечник стрелки, а не подпись | расшифровка в [`design/design.md`](design--design); таблица связей там ведётся руками и может отставать — диаграмма важнее |
| Схема БД | Liquibase-чанжлог [`backend/api/src/main/resources/db/changelog`](https://github.com/DirtyDocsTeam/DocsApp/tree/main/backend/api/src/main/resources/db/changelog) | `design/db.sql` (`make db-schema`), ERD [`design/schema.svg`](https://raw.githubusercontent.com/DirtyDocsTeam/DocsApp/main/docs/design/schema.svg) и [`design/erd.md`](design--erd) (`make db-erd`) |
| Контракты API | код, аннотации и правила [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml) | страницы `docs/api/` (`make api-docs`) |
| Термины | [`glossary.md`](glossary) | тексты всех разделов |

Руками не правятся `docs/api/**`, `design/db.sql`, `design/schema.svg` и `design/erd.md`: их
перезапишут сборки.

## Состояние проекта

- Система на ранней стадии: проверяйте предположения по коду, а не по документам.
- Схема БД — черновик: в исходном DDL неполные ограничения (статусы без `CHECK`, токены с уже истёкшим
  сроком), поэтому правда — чанжлог, а не `db.sql`.
- `docs/api/` — снимок того, что объявляет код сегодня, а не подписанный контракт.
- [`md-spec/`](md-spec) — пока рамка и примеры-эталоны: сам диалект не описан.
- Открытые решения и открытые вопросы собраны в
  [`PROJECT.md`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/.agents/PROJECT.md) и
  [`design/design.md`](design--design).

## Разделы

| Страница | Файл в репозитории | Обновлено |
|---|---|---|
| [GraphQL API](api--graphql) | `api/graphql.md` | — |
| [gRPC API](api--grpc) | `api/grpc.md` | — |
| [API: контракты](api) | `api/index.md` | — |
| [REST API](api--rest) | `api/rest.md` | — |
| [Как вести документацию](contributing) | `contributing.md` | 2026-11-22 |
| [Дизайн и проектирование](design) | `design/README.md` | 2026-11-22 |
| [Архитектура: C4-контекст, ERD и схема БД](design--design) | `design/design.md` | 2026-11-22 |
| [ERD: модель данных](design--erd) | `design/erd.md` | 2026-11-22 |
| [Глоссарий](glossary) | `glossary.md` | 2026-11-22 |
| [Спецификация Markdown DocsApp](md-spec) | `md-spec/README.md` | 2026-11-22 |
| [Пример GFM (GitHub Flavored Markdown)](md-spec--gfm-example) | `md-spec/gfm-example.md` | 2026-11-22 |
| [Пример GLFM (GitLab Flavored Markdown)](md-spec--glfm-example) | `md-spec/glfm-example.md` | 2026-11-22 |
| [QA и тестирование](qa) | `qa/README.md` | 2026-11-22 |
| [UserStory](qa--userstory) | `qa/UserStory.md` | 2026-11-22 |
| [Исследования](research) | `research/README.md` | 2026-11-22 |
| [Подход «Книга в Markdown» — разбор и переносимость (issue #11)](research--book-to-markdown-approach) | `research/book-to-markdown-approach.md` | 2026-11-22 |
| [Извлечение стилей из DOCX — исследование (issue #8)](research--docx-style-extraction) | `research/docx-style-extraction.md` | 2026-11-22 |
| [PoC: экстрактор стилей из DOCX](research--poc) | `research/poc/README.md` | 2026-11-22 |
| [SQL ERD renderer and automatic layout — implementation plan](superpowers--plans--2026-11-11-sql-erd-renderer-plan) | `superpowers/plans/2026-11-11-sql-erd-renderer-plan.md` | 2026-11-22 |
| [SQL ERD renderer and automatic layout — design](superpowers--specs--2026-11-11-sql-erd-renderer-design) | `superpowers/specs/2026-11-11-sql-erd-renderer-design.md` | 2026-11-22 |
| [API, jobs, media, and theme lifecycle](superpowers--specs--2026-11-18-api-jobs-media-themes-design) | `superpowers/specs/2026-11-18-api-jobs-media-themes-design.md` | 2026-11-22 |
| [OIDC and API-token authentication](superpowers--specs--2026-11-18-oidc-and-api-token-authentication-design) | `superpowers/specs/2026-11-18-oidc-and-api-token-authentication-design.md` | 2026-11-22 |
| [Theme collection membership commands](superpowers--specs--2026-11-18-theme-collection-membership-design) | `superpowers/specs/2026-11-18-theme-collection-membership-design.md` | 2026-11-22 |
| [Theme style CRUD](superpowers--specs--2026-11-18-theme-style-crud-design) | `superpowers/specs/2026-11-18-theme-style-crud-design.md` | 2026-11-22 |
| [Worker communication protocol](superpowers--specs--2026-12-02-worker-communication) | `superpowers/specs/2026-12-02-worker-communication.md` | 2026-12-02 |

## Артефакты

Всего файлов вне Markdown: **7** (картинки: 2, drawio: 1, прочее: 4). Полный инвентарь со встроенными картинками и ссылками — страница **[Artifacts](Artifacts)**.

## Быстрые ссылки

- [Репозиторий](https://github.com/DirtyDocsTeam/DocsApp) · [Issues](https://github.com/DirtyDocsTeam/DocsApp/issues)
- [Все артефакты](Artifacts) · [docs/ в репозитории](https://github.com/DirtyDocsTeam/DocsApp/tree/main/docs)

## Как вести документацию

Как добавить страницу или артефакт, что собирается скриптами, как обновляется вики и чего в каталоге быть не должно — на странице **[Как вести документацию](contributing)**.

---

_Главная сгенерирована автоматически из `docs/`. Описание проекта берётся из `docs/README.md`._
<!-- wiki-sync:managed · файл генерируется из docs/, правки в вики перезапишутся -->
