# GraphQL API

Запросы, мутации и типы, на которые они ссылаются. Кому: веб-клиент и клиенты с гибкими выборками.

_Собрано из кода автоматически: `make api-docs` (в CI — шаг workflow `docs → wiki`). Править страницу вручную нет смысла — источник правды это код и [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Main API Plane

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

_Откуда данные: код в `backend/api` — 27 файлов._

### Запросы

_Читают данные и ничего не меняют._

| Поле | Аргументы | Возвращает | Описание |
|---|---|---|---|
| `sayHello` | name: String = "World" | `String` | Say hello |

#### `sayHello(name: String = "World"): String`

Say hello

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `name` | `String` | `"World"` | — |

_Объявлено: [`HelloGraphQLResource.kt:13`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/HelloGraphQLResource.kt#L13)_

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
