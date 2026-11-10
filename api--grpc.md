# gRPC API

Сервисы, RPC-методы и сообщения из `.proto`-файлов. Кому: воркеры и внутренние сервисы.

_Собрано из кода автоматически: `make api-docs` (в CI — шаг workflow `docs → wiki`). Править страницу вручную нет смысла — источник правды это код и [`api-docs.toml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/api-docs.toml)._

## Main API Plane

Основное API приложения: приём и оркестрация задач, стили и темы, задания конвертации.

_Откуда данные: по шаблонам `src/main/proto/**/*.proto`, `src/main/proto/*.proto` в `backend/api` ничего не нашлось._

Здесь пока пусто: `.proto` ещё нет. Положите файлы в каталог, покрытый `include` поверхности `grpc` в `api-docs.toml`, и страница соберётся сама.

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
