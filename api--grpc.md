# gRPC API

Сервисы, RPC-методы и сообщения из `.proto`-файлов. Кому: воркеры и внутренние сервисы.

_Собрано из кода автоматически: `make api-docs` (в CI — шаг workflow `docs → wiki`). Править страницу вручную нет смысла — источник правды это код и [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Main API Plane

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

_Откуда данные: `.proto` в `backend/api` — 2 файла._

### Файл `backend/api/src/main/proto/media.proto`

- **Пакет:** `media`
- **Синтаксис:** `proto3`

#### Сервис `MediaService`

_Методов не объявлено._

### Файл `backend/api/src/main/proto/worker.proto`

- **Пакет:** `worker`
- **Синтаксис:** `proto3`

#### Сервис `WorkerService`

_Методов не объявлено._

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
