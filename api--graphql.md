# GraphQL API

Запросы, мутации и типы, на которые они ссылаются. Кому: веб-клиент и клиенты с гибкими выборками.

_Собрано из кода автоматически: `make api-docs` (в CI — шаг workflow `docs → wiki`). Править страницу вручную нет смысла — источник правды это код и [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Main API Plane

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

_Откуда данные: код в `backend/api` — 26 файлов._

> ⚠ GraphQL: в исходниках не найдено ни `@Query`, ни `@Mutation`

Полей `@Query`/`@Mutation` в исходниках нет.

_GraphQL-полей не нашлось: в исходниках нет `@Query`/`@Mutation`, а SDL в артефактах сборки отсутствует._

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
