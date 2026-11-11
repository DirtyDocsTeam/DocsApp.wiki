# GraphQL API

Запросы, мутации и типы, на которые они ссылаются. Кому: веб-клиент и клиенты с гибкими выборками.

_Собрано из кода автоматически: `make api-docs` (в CI — шаг workflow `docs → wiki`). Править страницу вручную нет смысла — источник правды это код и [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Main API Plane

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

_Откуда данные: код в `backend/api` — 38 файлов._

### Запросы

_Читают данные и ничего не меняют._

| Поле | Аргументы | Возвращает | Описание |
|---|---|---|---|
| `getTheme` | id: Long | `Theme?` | Get theme by id |
| `getThemeCollection` | id: Long | `ThemeCollection?` | Get theme collection by id |
| `getThemeCollections` | ids: List<Long> | `List<ThemeCollection>` | Get theme collections by ids |
| `getThemes` | ids: List<Long> | `List<Theme>` | Get themes by ids |
| `listPersonalThemeCollections` | limit: Int = 10, offset: Int = 0 | `List<ThemeCollection>` | List personal theme collections |
| `listPersonalThemes` | limit: Int = 10, offset: Int = 0 | `List<Theme>` | List personal themes |
| `listThemeCollections` | limit: Int = 10, offset: Int = 0 | `List<ThemeCollection>` | List theme collections |
| `listThemes` | limit: Int = 10, offset: Int = 0 | `List<Theme>` | List themes |
| `me` | — | `User?` | Get current user |
| `myJobs` | limit: Int = 10, offset: Int = 0 | `List<JobRequest>` | List current user jobs |
| `searchPersonalThemeCollections` | query: String, limit: Int = 10, offset: Int = 0 | `List<ThemeCollection>` | Search personal theme collections |
| `searchPersonalThemes` | query: String, limit: Int = 10, offset: Int = 0 | `List<Theme>` | Search personal themes |
| `searchThemeCollections` | query: String, limit: Int = 10, offset: Int = 0 | `List<ThemeCollection>` | Search theme collections |
| `searchThemes` | query: String, limit: Int = 10, offset: Int = 0 | `List<Theme>` | Search themes |
| `userResults` | limit: Int = 10, offset: Int = 0 | `List<JobResult>` | List current user results |

#### `getTheme(id: Long): Theme?`

Get theme by id

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |

<details>
<summary>Пример запроса</summary>

```graphql
query GetTheme($id: Long) {
  getTheme(id: $id) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "id": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:55`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L55)_

#### `getThemeCollection(id: Long): ThemeCollection?`

Get theme collection by id

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |

<details>
<summary>Пример запроса</summary>

```graphql
query GetThemeCollection($id: Long) {
  getThemeCollection(id: $id) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "id": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:56`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L56)_

#### `getThemeCollections(ids: List<Long>): List<ThemeCollection>`

Get theme collections by ids

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `ids` | `List<Long>` | — | — |

<details>
<summary>Пример запроса</summary>

```graphql
query GetThemeCollections($ids: List<Long>) {
  getThemeCollections(ids: $ids) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "ids": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:63`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L63)_

#### `getThemes(ids: List<Long>): List<Theme>`

Get themes by ids

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `ids` | `List<Long>` | — | — |

<details>
<summary>Пример запроса</summary>

```graphql
query GetThemes($ids: List<Long>) {
  getThemes(ids: $ids) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "ids": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:62`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L62)_

#### `listPersonalThemeCollections(limit: Int = 10, offset: Int = 0): List<ThemeCollection>`

List personal theme collections

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query ListPersonalThemeCollections($limit: Int, $offset: Int) {
  listPersonalThemeCollections(limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:22`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L22)_

#### `listPersonalThemes(limit: Int = 10, offset: Int = 0): List<Theme>`

List personal themes

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query ListPersonalThemes($limit: Int, $offset: Int) {
  listPersonalThemes(limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:21`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L21)_

#### `listThemeCollections(limit: Int = 10, offset: Int = 0): List<ThemeCollection>`

List theme collections

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query ListThemeCollections($limit: Int, $offset: Int) {
  listThemeCollections(limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:40`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L40)_

#### `listThemes(limit: Int = 10, offset: Int = 0): List<Theme>`

List themes

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query ListThemes($limit: Int, $offset: Int) {
  listThemes(limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:39`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L39)_

#### `me(): User?`

Get current user

<details>
<summary>Пример запроса</summary>

```graphql
query Me {
  me {
    id
    email
    roles
    roleData
    createdAt
    updatedAt
    tokens
    lastTokenChangeAt
    apiTokens {
      id
      createdAt
      expiresAt
      access {
        userData {
          read
          edit
          delete
        }
        apiTokens {
          read
          edit
          delete
        }
        jobs {
          read
          edit
          delete
        }
        themes {
          read
          edit
          delete
        }
      }
    }
  }
}
```

</details>

_Объявлено: [`UserQuery.kt:19`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/users/UserQuery.kt#L19)_

#### `myJobs(limit: Int = 10, offset: Int = 0): List<JobRequest>`

List current user jobs

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query MyJobs($limit: Int, $offset: Int) {
  myJobs(limit: $limit, offset: $offset) {
    id
    parent {
      id
      parent {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      children {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      processingMedia {
        isPrivate
        mimeType
        path
      }
      media {
        isPrivate
        mimeType
        path
      }
      inputType
      outputType
      type
      status
      theme {
        id
        name
        isPublic
        parameters {
          page {
            border {
              left
              leftMeasure
              right
              rightMeasure
              top
              topMeasure
              bottom
              bottomMeasure
            }
            pageSize {
              width
              widthMeasure
              height
              heightMeasure
            }
            pageOrientation
          }
        }
        styles {
          id
          type
          exampleText
          styleDescription {
            todo
          }
        }
        createdAt
        updatedAt
      }
      results {
        id
        request {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        media {
          isPrivate
          mimeType
          path
        }
        completedAt
      }
      parameters {
        todo
      }
      createdAt
      updatedAt
    }
    children {
      id
      parent {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      children {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      processingMedia {
        isPrivate
        mimeType
        path
      }
      media {
        isPrivate
        mimeType
        path
      }
      inputType
      outputType
      type
      status
      theme {
        id
        name
        isPublic
        parameters {
          page {
            border {
              left
              leftMeasure
              right
              rightMeasure
              top
              topMeasure
              bottom
              bottomMeasure
            }
            pageSize {
              width
              widthMeasure
              height
              heightMeasure
            }
            pageOrientation
          }
        }
        styles {
          id
          type
          exampleText
          styleDescription {
            todo
          }
        }
        createdAt
        updatedAt
      }
      results {
        id
        request {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        media {
          isPrivate
          mimeType
          path
        }
        completedAt
      }
      parameters {
        todo
      }
      createdAt
      updatedAt
    }
    processingMedia {
      isPrivate
      mimeType
      path
    }
    media {
      isPrivate
      mimeType
      path
    }
    inputType
    outputType
    type
    status
    theme {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    results {
      id
      request {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      media {
        isPrivate
        mimeType
        path
      }
      completedAt
    }
    parameters {
      todo
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`JobQuery.kt:24`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/jobs/JobQuery.kt#L24)_

#### `searchPersonalThemeCollections(query: String, limit: Int = 10, offset: Int = 0): List<ThemeCollection>`

Search personal theme collections

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `query` | `String` | — | — |
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query SearchPersonalThemeCollections($query: String, $limit: Int, $offset: Int) {
  searchPersonalThemeCollections(query: $query, limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "query": "example",
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:30`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L30)_

#### `searchPersonalThemes(query: String, limit: Int = 10, offset: Int = 0): List<Theme>`

Search personal themes

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `query` | `String` | — | — |
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query SearchPersonalThemes($query: String, $limit: Int, $offset: Int) {
  searchPersonalThemes(query: $query, limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "query": "example",
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:29`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L29)_

#### `searchThemeCollections(query: String, limit: Int = 10, offset: Int = 0): List<ThemeCollection>`

Search theme collections

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `query` | `String` | — | — |
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query SearchThemeCollections($query: String, $limit: Int, $offset: Int) {
  searchThemeCollections(query: $query, limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      todo
    }
    themes {
      id
      name
      isPublic
      parameters {
        page {
          border {
            left
            leftMeasure
            right
            rightMeasure
            top
            topMeasure
            bottom
            bottomMeasure
          }
          pageSize {
            width
            widthMeasure
            height
            heightMeasure
          }
          pageOrientation
        }
      }
      styles {
        id
        type
        exampleText
        styleDescription {
          todo
        }
      }
      createdAt
      updatedAt
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "query": "example",
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeCollectionQuery.kt:47`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/collections/ThemeCollectionQuery.kt#L47)_

#### `searchThemes(query: String, limit: Int = 10, offset: Int = 0): List<Theme>`

Search themes

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `query` | `String` | — | — |
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query SearchThemes($query: String, $limit: Int, $offset: Int) {
  searchThemes(query: $query, limit: $limit, offset: $offset) {
    id
    name
    isPublic
    parameters {
      page {
        border {
          left
          leftMeasure
          right
          rightMeasure
          top
          topMeasure
          bottom
          bottomMeasure
        }
        pageSize {
          width
          widthMeasure
          height
          heightMeasure
        }
        pageOrientation
      }
    }
    styles {
      id
      type
      exampleText
      styleDescription {
        todo
      }
    }
    createdAt
    updatedAt
  }
}
```

```json
{
  "query": "example",
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`ThemeQuery.kt:46`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/themes/ThemeQuery.kt#L46)_

#### `userResults(limit: Int = 10, offset: Int = 0): List<JobResult>`

List current user results

| Аргумент | Тип | По умолчанию | Описание |
|---|---|---|---|
| `limit` | `Int` | `10` | — |
| `offset` | `Int` | `0` | — |

<details>
<summary>Пример запроса</summary>

```graphql
query UserResults($limit: Int, $offset: Int) {
  userResults(limit: $limit, offset: $offset) {
    id
    request {
      id
      parent {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      children {
        id
        parent {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        children {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        processingMedia {
          isPrivate
          mimeType
          path
        }
        media {
          isPrivate
          mimeType
          path
        }
        inputType
        outputType
        type
        status
        theme {
          id
          name
          isPublic
          parameters {
            page {
              pageOrientation
            }
          }
          styles {
            id
            type
            exampleText
            styleDescription {
              todo
            }
          }
          createdAt
          updatedAt
        }
        results {
          id
          request {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          media {
            isPrivate
            mimeType
            path
          }
          completedAt
        }
        parameters {
          todo
        }
        createdAt
        updatedAt
      }
      processingMedia {
        isPrivate
        mimeType
        path
      }
      media {
        isPrivate
        mimeType
        path
      }
      inputType
      outputType
      type
      status
      theme {
        id
        name
        isPublic
        parameters {
          page {
            border {
              left
              leftMeasure
              right
              rightMeasure
              top
              topMeasure
              bottom
              bottomMeasure
            }
            pageSize {
              width
              widthMeasure
              height
              heightMeasure
            }
            pageOrientation
          }
        }
        styles {
          id
          type
          exampleText
          styleDescription {
            todo
          }
        }
        createdAt
        updatedAt
      }
      results {
        id
        request {
          id
          parent {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          children {
            id
            parent {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            children {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            processingMedia {
              isPrivate
              mimeType
              path
            }
            media {
              isPrivate
              mimeType
              path
            }
            inputType
            outputType
            type
            status
            theme {
              id
              name
              isPublic
              createdAt
              updatedAt
            }
            results {
              id
              completedAt
            }
            parameters {
              todo
            }
            createdAt
            updatedAt
          }
          processingMedia {
            isPrivate
            mimeType
            path
          }
          media {
            isPrivate
            mimeType
            path
          }
          inputType
          outputType
          type
          status
          theme {
            id
            name
            isPublic
            styles {
              id
              type
              exampleText
            }
            createdAt
            updatedAt
          }
          results {
            id
            request {
              id
              inputType
              outputType
              type
              status
              createdAt
              updatedAt
            }
            media {
              isPrivate
              mimeType
              path
            }
            completedAt
          }
          parameters {
            todo
          }
          createdAt
          updatedAt
        }
        media {
          isPrivate
          mimeType
          path
        }
        completedAt
      }
      parameters {
        todo
      }
      createdAt
      updatedAt
    }
    media {
      isPrivate
      mimeType
      path
    }
    completedAt
  }
}
```

```json
{
  "limit": 42,
  "offset": 42
}
```

</details>

_Объявлено: [`JobQuery.kt:31`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/backend/api/src/main/kotlin/ru/dirtydocs/api/jobs/JobQuery.kt#L31)_

### Типы

_Только те, на которые ссылаются запросы и мутации._

| Тип | Вид | Содержимое | Описание |
|---|---|---|---|
| `AccessPermissions` | type | 3 поля | — |
| `JobParameters` | type | 1 поле | — |
| `JobRequest` | type | 14 полей | — |
| `JobResult` | type | 4 поля | — |
| `JobStatus` | enum | 10 значений | — |
| `JobType` | enum | 3 значения | — |
| `Measurement` | enum | 5 значений | — |
| `Media` | type | 3 поля | — |
| `PageBorder` | type | 8 полей | — |
| `PageOrientation` | enum | 2 значения | — |
| `PageParameters` | type | 3 поля | — |
| `PageSize` | type | 4 поля | — |
| `Style` | type | 4 поля | — |
| `StyleDescription` | type | 1 поле | — |
| `StyleType` | enum | 3 значения | — |
| `Theme` | type | 7 полей | — |
| `ThemeCollection` | type | 7 полей | — |
| `ThemeCollectionParameters` | type | 1 поле | — |
| `ThemeParameters` | type | 1 поле | — |
| `Token` | type | 4 поля | — |
| `TokenAccessRights` | type | 4 поля | — |
| `User` | type | 9 полей | — |
| `UserRole` | enum | 2 значения | — |

#### `AccessPermissions` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `read` | `Boolean` | `false` | — |
| `edit` | `Boolean` | `false` | — |
| `delete` | `Boolean` | `false` | — |

#### `JobParameters` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `todo` | `Long` | — | — |

#### `JobRequest` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `String` | — | — |
| `parent` | `JobRequest?` | — | — |
| `children` | `List<JobRequest>` | — | — |
| `processingMedia` | `Media` | — | — |
| `media` | `List<Media>` | — | — |
| `inputType` | `String` | — | — |
| `outputType` | `String` | — | — |
| `type` | `JobType` | — | — |
| `status` | `JobStatus` | — | — |
| `theme` | `Theme` | — | — |
| `results` | `List<JobResult>` | — | — |
| `parameters` | `JobParameters` | — | — |
| `createdAt` | `OffsetDateTime` | — | — |
| `updatedAt` | `OffsetDateTime` | — | — |

#### `JobResult` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `String` | — | — |
| `request` | `JobRequest` | — | — |
| `media` | `Media` | — | — |
| `completedAt` | `OffsetDateTime` | — | — |

#### `JobStatus` — enum

Значения: `QUEUED`, `PROCESSING`, `PARSING`, `RENDERING`, `BUILDING`, `VALIDATION`, `COMPLETED`, `COMPLETED_WITH_WARNINGS`, `FAILED`, `VALIDATION_FAILED`

#### `JobType` — enum

Значения: `TEMPLATING`, `CONVERSION`, `VALIDATION`

#### `Measurement` — enum

Значения: `MM`, `CM`, `INCH`, `PT`, `PX`

#### `Media` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `isPrivate` | `Boolean` | — | — |
| `mimeType` | `String` | — | — |
| `path` | `String` | — | — |

#### `PageBorder` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `left` | `Float` | `0f` | — |
| `leftMeasure` | `Measurement` | `Measurement.CM` | — |
| `right` | `Float` | `0f` | — |
| `rightMeasure` | `Measurement` | `Measurement.CM` | — |
| `top` | `Float` | `0f` | — |
| `topMeasure` | `Measurement` | `Measurement.CM` | — |
| `bottom` | `Float` | `0f` | — |
| `bottomMeasure` | `Measurement` | `Measurement.CM` | — |

#### `PageOrientation` — enum

Значения: `PORTRAIT`, `LANDSCAPE`

#### `PageParameters` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `border` | `PageBorder` | `PageBorder()` | — |
| `pageSize` | `PageSize` | `PageSize.A4` | — |
| `pageOrientation` | `PageOrientation` | `PageOrientation.PORTRAIT` | — |

#### `PageSize` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `width` | `Float` | — | — |
| `widthMeasure` | `Measurement` | — | — |
| `height` | `Float` | — | — |
| `heightMeasure` | `Measurement` | — | — |

#### `Style` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |
| `type` | `StyleType` | — | — |
| `exampleText` | `String` | — | — |
| `styleDescription` | `StyleDescription` | — | — |

#### `StyleDescription` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `todo` | `Long` | — | — |

#### `StyleType` — enum

Значения: `TRANSFORM`, `RENDER`, `VALIDATION`

#### `Theme` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |
| `name` | `String` | — | — |
| `isPublic` | `Boolean` | — | — |
| `parameters` | `ThemeParameters` | — | — |
| `styles` | `List<Style>` | — | — |
| `createdAt` | `String` | — | — |
| `updatedAt` | `String` | — | — |

#### `ThemeCollection` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |
| `name` | `String` | — | — |
| `isPublic` | `Boolean` | — | — |
| `parameters` | `ThemeCollectionParameters` | — | — |
| `themes` | `List<Theme>` | — | — |
| `createdAt` | `String` | — | — |
| `updatedAt` | `String` | — | — |

#### `ThemeCollectionParameters` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `todo` | `Long` | — | — |

#### `ThemeParameters` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `page` | `PageParameters` | `PageParameters()` | — |

#### `Token` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |
| `createdAt` | `OffsetDateTime` | — | — |
| `expiresAt` | `OffsetDateTime` | — | — |
| `access` | `TokenAccessRights` | — | — |

#### `TokenAccessRights` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `userData` | `AccessPermissions` | `AccessPermissions()` | — |
| `apiTokens` | `AccessPermissions` | `AccessPermissions()` | — |
| `jobs` | `AccessPermissions` | `AccessPermissions()` | — |
| `themes` | `AccessPermissions` | `AccessPermissions()` | — |

#### `User` — type

| Поле | Тип | По умолчанию | Описание |
|---|---|---|---|
| `id` | `Long` | — | — |
| `email` | `String` | — | — |
| `roles` | `Set<UserRole>` | — | — |
| `roleData` | `List<String?>` | `required("roles")` | — |
| `createdAt` | `OffsetDateTime` | — | — |
| `updatedAt` | `OffsetDateTime` | — | — |
| `tokens` | `Long` | — | — |
| `lastTokenChangeAt` | `OffsetDateTime` | — | — |
| `apiTokens` | `List<Token>` | — | — |

#### `UserRole` — enum

Значения: `ADMIN`, `USER`

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
