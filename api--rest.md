# REST API

Контракт REST-поверхности: ресурсы, операции, параметры, ответы. Собирается из кода (аннотации Jakarta REST) или из OpenAPI-спецификации, если она лежит в артефактах сборки.

_Страница собирается автоматически из кода: `make api-docs` (в CI — шаг workflow `docs → wiki`). Правки в вики перезапишутся: контракт живёт в коде, правила сбора — в [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Сводка

| Источник | Режим сбора | Операций | Ресурсов |
|---|---|---|---|
| Main API Plane | статический разбор | 1 | 1 |

## Main API Plane

_Источник: статический разбор 3 файлов в `backend/api`._

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

### Все операции

| Метод | Путь | Обработчик | Описание |
|---|---|---|---|
| `GET` | `/hello` | `hello` | — |

### `ExampleResource` — `/hello`

- **Где объявлен:** [`ExampleResource.kt:9`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/ExampleResource.kt#L9)

#### `GET /hello`

- **Обработчик:** [`hello`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/ExampleResource.kt#L13)
- **Отдаёт:** `MediaType.TEXT_PLAIN`
- **Ответы:** `200` — тип в коде не объявлен

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
