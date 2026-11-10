# GraphQL API

Контракт GraphQL-поверхности: запросы, мутации, их аргументы и типы, достижимые из них. Собирается из кода (MicroProfile GraphQL) или из SDL, если она лежит в артефактах сборки.

_Страница собирается автоматически из кода: `make api-docs` (в CI — шаг workflow `docs → wiki`). Правки в вики перезапишутся: контракт живёт в коде, правила сбора — в [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Сводка

| Источник | Режим сбора | Полей Query/Mutation | Типов |
|---|---|---|---|
| Main API Plane | статический разбор | 1 | 0 |

## Main API Plane

_Источник: статический разбор 3 файлов в `backend/api`._

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

### Запросы (Query)

| Поле | Аргументы | Возвращает | Описание |
|---|---|---|---|
| `sayHello` | name: String = "World" | `String` | Say hello |

#### `sayHello(name: String = "World"): String`

Say hello

- **Где объявлен:** [`HelloGraphQLResource.kt:13`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/HelloGraphQLResource.kt#L13)

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `name` | `String` | `"World"` | — |

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
