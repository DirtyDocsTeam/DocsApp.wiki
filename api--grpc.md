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

| Метод | Тип вызова | Запрос | Ответ | Описание |
|---|---|---|---|---|
| `ExpectMedia` | один запрос → один ответ | `ExpectMediaRequest` | `ExpectMediaResponse` | TODO: Implement when Main API <-> S3 Gateway mTLS connectivity is deployed. |
| `ConfirmMediaReceipt` | один запрос → один ответ | `ConfirmMediaReceiptRequest` | `ConfirmMediaReceiptResponse` | — |
| `EvictMedia` | один запрос → один ответ | `EvictMediaRequest` | `EvictMediaResponse` | — |
| `GetMediaPath` | один запрос → один ответ | `GetMediaPathRequest` | `GetMediaPathResponse` | — |

#### Сообщения

| Сообщение | Полей | Описание |
|---|---|---|
| `ExpectMediaRequest` | 6 | — |
| `ExpectMediaResponse` | 1 | — |
| `ConfirmMediaReceiptRequest` | 7 | — |
| `ConfirmMediaReceiptResponse` | 1 | — |
| `EvictMediaRequest` | 2 | — |
| `EvictMediaResponse` | 1 | — |
| `GetMediaPathRequest` | 1 | — |
| `GetMediaPathResponse` | 1 | — |

##### `ExpectMediaRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `expectation_id` | `string` | — | — |
| 2 | `user_id` | `int64` | — | — |
| 3 | `job_id` | `int64` | — | — |
| 4 | `file_hash` | `string` | — | — |
| 5 | `expires_at` | `string` | — | — |
| 6 | `idempotency_key` | `string` | — | — |

##### `ExpectMediaResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |

##### `ConfirmMediaReceiptRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `expectation_id` | `string` | — | — |
| 2 | `user_id` | `int64` | — | — |
| 3 | `file_hash` | `string` | — | — |
| 4 | `mime_type` | `string` | — | — |
| 5 | `storage_path` | `string` | — | — |
| 6 | `public_path` | `string` | — | — |
| 7 | `receipt_key` | `string` | — | — |

##### `ConfirmMediaReceiptResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |

##### `EvictMediaRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `media_id` | `int64` | — | — |
| 2 | `storage_path` | `string` | — | — |

##### `EvictMediaResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `deleted` | `bool` | — | — |

##### `GetMediaPathRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `external_id` | `string` | — | — |

##### `GetMediaPathResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `storage_path` | `string` | — | — |

### Файл `backend/api/src/main/proto/worker.proto`

- **Пакет:** `worker`
- **Синтаксис:** `proto3`

#### Сервис `WorkerControl`

Worker -> API control plane.

| Метод | Тип вызова | Запрос | Ответ | Описание |
|---|---|---|---|---|
| `RegisterWorker` | один запрос → один ответ | `RegisterWorkerRequest` | `RegisterWorkerResponse` | — |
| `Heartbeat` | один запрос → один ответ | `HeartbeatRequest` | `HeartbeatResponse` | — |
| `ReportStatus` | один запрос → один ответ | `ReportStatusRequest` | `ReportStatusResponse` | — |
| `CompleteJob` | один запрос → один ответ | `CompleteJobRequest` | `CompleteJobResponse` | — |
| `FailJob` | один запрос → один ответ | `FailJobRequest` | `FailJobResponse` | — |

#### Сервис `WorkerExecution`

API -> worker execution plane.

| Метод | Тип вызова | Запрос | Ответ | Описание |
|---|---|---|---|---|
| `AssignJob` | один запрос → один ответ | `AssignJobRequest` | `AssignJobResponse` | — |
| `CancelJob` | один запрос → один ответ | `CancelJobRequest` | `CancelJobResponse` | — |

#### Сообщения

| Сообщение | Полей | Описание |
|---|---|---|
| `Artifact` | 6 | — |
| `Diagnostic` | 5 | — |
| `RegisterWorkerRequest` | 7 | — |
| `RegisterWorkerResponse` | 5 | — |
| `HeartbeatRequest` | 3 | — |
| `HeartbeatResponse` | 3 | — |
| `AssignJobRequest` | 10 | — |
| `AssignJobResponse` | 3 | — |
| `CancelJobRequest` | 3 | — |
| `CancelJobResponse` | 1 | — |
| `ReportStatusRequest` | 6 | — |
| `ReportStatusResponse` | 2 | — |
| `CompleteJobRequest` | 5 | — |
| `CompleteJobResponse` | 3 | — |
| `FailJobRequest` | 8 | — |
| `FailJobResponse` | 3 | — |

##### `Artifact`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `storage_key` | `string` | — | Internal object key. Clients never receive this value. |
| 2 | `download_url` | `string` | — | Optional short-lived URL. Empty means the worker accesses S3 directly. |
| 3 | `mime_type` | `string` | — | — |
| 4 | `sha256` | `string` | — | — |
| 5 | `size_bytes` | `int64` | — | — |
| 6 | `original_filename` | `string` | — | — |

##### `Diagnostic`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `code` | `string` | — | — |
| 2 | `severity` | `DiagnosticSeverity` | — | — |
| 3 | `message` | `string` | — | — |
| 4 | `line` | `int32` | — | — |
| 5 | `column` | `int32` | — | — |

##### `RegisterWorkerRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `worker_id` | `string` | — | — |
| 2 | `host` | `string` | — | — |
| 3 | `port` | `uint32` | — | — |
| 4 | `supported_job_types` | `JobType` | repeated | — |
| 5 | `capacity` | `uint32` | — | — |
| 6 | `version` | `string` | — | — |
| 7 | `instance_id` | `string` | — | New value for every process start. It lets the API distinguish a real worker restart from a duplicate registration of the same live process. |

##### `RegisterWorkerResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `heartbeat_interval_seconds` | `uint32` | — | — |
| 3 | `rejection_reason` | `string` | — | — |
| 4 | `session_token` | `string` | — | Opaque session token for subsequent WorkerControl calls. The worker must send it as `authorization: Bearer <token>` metadata. |
| 5 | `session_ttl_seconds` | `uint32` | — | — |

##### `HeartbeatRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `worker_id` | `string` | — | — |
| 2 | `available_slots` | `uint32` | — | — |
| 3 | `active_job_ids` | `int64` | repeated | — |

##### `HeartbeatResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `heartbeat_interval_seconds` | `uint32` | — | — |
| 3 | `should_reregister` | `bool` | — | — |

##### `AssignJobRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `job_id` | `int64` | — | — |
| 2 | `job_external_id` | `string` | — | — |
| 3 | `delivery_key` | `string` | — | — |
| 4 | `job_type` | `JobType` | — | — |
| 5 | `output_format` | `OutputFormat` | — | — |
| 6 | `deadline` | `google.protobuf.Timestamp` | — | — |
| 7 | `primary` | `Artifact` | — | — |
| 8 | `attachments` | `Artifact` | repeated | — |
| 9 | `theme_json` | `string` | — | Versioned render theme assembled by the API. The worker must not read the database. |
| 10 | `options_json` | `string` | — | Versioned conversion options taken from job_request.parameters. |

##### `AssignJobResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `rejection_reason` | `string` | — | — |
| 3 | `retry_after_seconds` | `uint32` | — | — |

##### `CancelJobRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `job_id` | `int64` | — | — |
| 2 | `delivery_key` | `string` | — | — |
| 3 | `reason` | `string` | — | — |

##### `CancelJobResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |

##### `ReportStatusRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `job_id` | `int64` | — | — |
| 2 | `delivery_key` | `string` | — | — |
| 3 | `status` | `JobStatus` | — | — |
| 4 | `progress_percent` | `uint32` | — | — |
| 5 | `message` | `string` | — | — |
| 6 | `worker_id` | `string` | — | — |

##### `ReportStatusResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `rejection_reason` | `string` | — | — |

##### `CompleteJobRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `job_id` | `int64` | — | — |
| 2 | `delivery_key` | `string` | — | — |
| 3 | `result` | `Artifact` | — | — |
| 4 | `diagnostics` | `Diagnostic` | repeated | — |
| 5 | `worker_id` | `string` | — | — |

##### `CompleteJobResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `result_external_id` | `string` | — | — |
| 3 | `rejection_reason` | `string` | — | — |

##### `FailJobRequest`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `job_id` | `int64` | — | — |
| 2 | `delivery_key` | `string` | — | — |
| 3 | `error_code` | `string` | — | — |
| 4 | `error_message` | `string` | — | — |
| 5 | `retryable` | `bool` | — | — |
| 6 | `diagnostics` | `Diagnostic` | repeated | — |
| 7 | `worker_id` | `string` | — | — |
| 8 | `validation_failed` | `bool` | — | — |

##### `FailJobResponse`

| # | Поле | Тип | Модификатор | Описание |
|---|---|---|---|---|
| 1 | `accepted` | `bool` | — | — |
| 2 | `retry_scheduled` | `bool` | — | — |
| 3 | `rejection_reason` | `string` | — | — |

#### Перечисления

##### `JobType`

| Значение | Номер | Описание |
|---|---|---|
| `JOB_TYPE_UNSPECIFIED` | 0 | — |
| `JOB_TYPE_CONVERSION` | 1 | — |
| `JOB_TYPE_VALIDATION` | 2 | — |
| `JOB_TYPE_TEMPLATING` | 3 | — |

##### `JobStatus`

| Значение | Номер | Описание |
|---|---|---|
| `JOB_STATUS_UNSPECIFIED` | 0 | — |
| `JOB_STATUS_WAITING_FOR_MEDIA` | 1 | — |
| `JOB_STATUS_QUEUED` | 2 | — |
| `JOB_STATUS_PROCESSING` | 3 | — |
| `JOB_STATUS_PARSING` | 4 | — |
| `JOB_STATUS_RENDERING` | 5 | — |
| `JOB_STATUS_BUILDING` | 6 | — |
| `JOB_STATUS_VALIDATION` | 7 | — |
| `JOB_STATUS_COMPLETED` | 8 | — |
| `JOB_STATUS_COMPLETED_WITH_WARNINGS` | 9 | — |
| `JOB_STATUS_FAILED` | 10 | — |
| `JOB_STATUS_VALIDATION_FAILED` | 11 | — |
| `JOB_STATUS_CANCELLED` | 12 | — |

##### `OutputFormat`

| Значение | Номер | Описание |
|---|---|---|
| `OUTPUT_FORMAT_UNSPECIFIED` | 0 | — |
| `OUTPUT_FORMAT_DOCX` | 1 | — |
| `OUTPUT_FORMAT_PDF` | 2 | — |
| `OUTPUT_FORMAT_ODT` | 3 | — |

##### `DiagnosticSeverity`

| Значение | Номер | Описание |
|---|---|---|
| `DIAGNOSTIC_SEVERITY_UNSPECIFIED` | 0 | — |
| `DIAGNOSTIC_INFO` | 1 | — |
| `DIAGNOSTIC_WARNING` | 2 | — |
| `DIAGNOSTIC_ERROR` | 3 | — |

<!-- wiki-sync:managed · файл генерируется из docs/, правки в вики перезапишутся -->
