# Дизайн и проектирование

Раздел про архитектуру DocsApp: из чего состоит система, какие протоколы между частями и как устроены данные.
**Источник правды — C4-диаграмма контекста**; ERD, `db.sql` и остальные документы сверяются с ней, а расхождения собраны в одном месте и считаются отклонениями.

## Что здесь есть

| Файл | Что это |
|---|---|
| [`design.md`](design--design) | основная страница раздела: расшифровка C4, таблица отклонений артефактов от неё, модель данных, дефекты черновика DDL и открытые вопросы |
| [`context.drawio`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/context.drawio) | **C4-диаграмма контекста — источник правды** по архитектуре: участники, контейнеры, протоколы (редактируется в diagrams.net / draw.io) |
| [`context.jpg`](https://raw.githubusercontent.com/DirtyDocsTeam/DocsApp/main/documentation/design/context.jpg) | экспорт диаграммы для быстрого просмотра |
| [`schema.svg`](https://raw.githubusercontent.com/DirtyDocsTeam/DocsApp/main/documentation/design/schema.svg) | Основной ERD: статичная SVG-диаграмма с автоматической раскладкой таблиц; собирается из чанжлога (`make db-erd`) |
| [`layout.example.yaml`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/layout.example.yaml) | Пример фиксации координат части таблиц: `layout.yaml` используется генератором, когда нужен смешанный ручной/автоматический layout |
| [`erd.md`](design--erd) | Текстовый ERD на Mermaid и таблица внешних ключей; собирается из чанжлога (`make db-erd`) |
| [`db.sql`](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/db.sql) | DDL, собранный из Liquibase-чанжлога (`make db-schema`); не правится руками |

## Как читать

1. Открыть C4-диаграмму — это рамка, в которой принимаются все решения: `Ingress` (HAProxy), `IDProvider`   (Keycloak), `Main API Plane`, `S3 Gateway Plane`, объектное хранилище и пул воркеров `WorkerC/V/T/G`.
2. Прочитать [`design.md`](design--design) — там расшифровка контейнеров и связей, затем таблица «Соответствие  артефактов C4»: что в baseline, ERD или `db.sql` ещё говорит иначе.
3. Смотреть модель данных по [`schema.svg`](https://raw.githubusercontent.com/DirtyDocsTeam/DocsApp/main/documentation/design/schema.svg); `erd.md` оставлен как текстовая альтернатива, а `db.sql` — как черновик DDL.

---

<a id="files"></a>

### Файлы в этой папке

_Сгенерировано автоматически: артефакты рядом со страницей, на которые в тексте нет ссылки._

- [layout.yaml](https://github.com/DirtyDocsTeam/DocsApp/blob/main/documentation/design/layout.yaml) — файл (418 Б)

<!-- wiki-sync:managed · файл генерируется из documentation/, правки в вики перезапишутся -->
