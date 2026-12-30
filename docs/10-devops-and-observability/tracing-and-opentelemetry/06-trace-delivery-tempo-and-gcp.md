# Доставка трейсов: Tempo и Google Cloud

## Содержание

- [Push, а не scrape](#push-а-не-scrape)
- [Шаг 1. Приложение: очередь спанов](#шаг-1-приложение-очередь-спанов)
- [Шаг 2. Collector: конвейер телеметрии](#шаг-2-collector-конвейер-телеметрии)
- [Шаг 3. Tempo: запись и чтение](#шаг-3-tempo-запись-и-чтение)
- [Логи идут отдельной дорогой](#логи-идут-отдельной-дорогой)
- [Google Cloud: три варианта](#google-cloud-три-варианта)
- [Связь логов и трейсов в Cloud Logging](#связь-логов-и-трейсов-в-cloud-logging)
- [Конфигурация Collector под оба backend'а](#конфигурация-collector-под-оба-backendа)
- [Типичные ошибки](#типичные-ошибки)
- [Interview-ready answer](#interview-ready-answer)

Статья продолжает [модель distributed tracing](./01-opentelemetry-and-tracing-flow.md) и отвечает на два практических вопроса: что происходит со спаном после `span.End()`, пока он не появится в Grafana, и как та же схема выглядит в Google Cloud. Главный вывод: код приложения от выбора backend'а не зависит. SDK и протокол OTLP остаются теми же, а backend выбирается конфигурацией Collector.

---

## Push, а не scrape

Prometheus сам опрашивает приложения и забирает метрики (`scrape`). Трейсы устроены наоборот: приложение само отправляет спаны, а backend их только принимает. Причина в природе данных. Метрика — это текущее значение счётчика, его можно прочитать в любой момент. Спан — это событие с началом и концом, и после завершения оно должно куда-то уйти, иначе пропадёт.

```text
span.End()
    → BatchSpanProcessor (очередь в памяти процесса)
    → OTLP exporter ── gRPC :4317 / HTTP :4318 ──►
    → OpenTelemetry Collector (агент → gateway)
    → backend: Tempo / Cloud Trace / другой OTLP-совместимый
    → Grafana / Trace Explorer (чтение)
```

OTLP (OpenTelemetry Protocol) — стандартный протокол передачи телеметрии: protobuf поверх gRPC или HTTP. Стандартные порты: 4317 для gRPC и 4318 для HTTP.

---

## Шаг 1. Приложение: очередь спанов

`span.End()` не отправляет спан по сети. Он передаёт завершённый спан в `SpanProcessor`, и в production это почти всегда `BatchSpanProcessor`: спаны копятся в очереди и уходят пачками в фоновой горутине.

Значения по умолчанию в OpenTelemetry Go SDK (проверено по исходникам v1.44):

| Параметр | По умолчанию | Смысл |
|---|---|---|
| `MaxQueueSize` | 2048 | Сколько спанов помещается в очередь |
| `BatchTimeout` (schedule delay) | 5 с | Как часто отправлять, даже если пачка не набралась |
| `MaxExportBatchSize` | 512 | Максимум спанов в одной отправке |
| `ExportTimeout` | 30 с | Предел на одну отправку |

Из устройства очереди следуют три практических свойства:

- **Переполнение очереди отбрасывает новые спаны.** Если Collector недоступен дольше, чем очередь успевает накопить, трейсы теряются. Бизнес-запрос при этом не ломается: телеметрия не должна влиять на работу сервиса.
- **Без `Shutdown` теряется последняя пачка.** При остановке процесса до 5 секунд накопленных спанов лежат в памяти. `tp.Shutdown(ctx)` с ограниченным сроком выгружает их до выхода.
- **Отправка асинхронная.** Задержка экспорта не добавляется к latency запроса, но в момент сбоя последние спаны могут не дойти.

---

## Шаг 2. Collector: конвейер телеметрии

OpenTelemetry Collector — отдельный процесс, через который проходит вся телеметрия сервисов. Его конфигурация состоит из трёх частей, соединённых в конвейеры (`pipelines`):

- **receivers** принимают данные: `otlp` слушает 4317 и 4318;
- **processors** обрабатывают их: `memory_limiter` защищает Collector от OOM, `batch` укрупняет отправки, `k8sattributes` добавляет pod, namespace и node, `resourcedetection` — проект и регион облака, а также вычистка чувствительных атрибутов и tail sampling;
- **exporters** отправляют результат в один или несколько backend'ов.

Обычно Collector разворачивают в два слоя:

| Слой | Как развёрнут | Зачем |
|---|---|---|
| Агент | DaemonSet, по экземпляру на ноду | Приложение отправляет на локальную ноду: короткий путь, атрибуты Kubernetes, буфер при сбоях gateway |
| Gateway | Отдельный Deployment | Tail sampling, маршрутизация в разные backend'ы, единая точка с учётными данными backend'а |

Tail sampling принимает решение по трейсу целиком, поэтому все спаны одного трейса должны попасть на один экземпляр gateway. Для этого перед ним ставят `loadbalancing` exporter с маршрутизацией по `trace_id`. Настройка разобрана в [модели distributed tracing](./01-opentelemetry-and-tracing-flow.md).

Приложение может отправлять спаны и прямо в backend, без Collector. Это работает для небольших сервисов, но тогда негде делать tail sampling, вычистку атрибутов и переключение backend'а без изменения конфигурации каждого сервиса.

---

## Шаг 3. Tempo: запись и чтение

Grafana Tempo — хранилище трейсов, которое держит данные в объектном хранилище (S3, GCS, Azure Blob) и почти ничего не индексирует. Путь записи в Tempo 3.0 изменился, поэтому ниже две схемы.

### Tempo 2.x: distributor и ingester

```text
OTLP → distributor ──gRPC──► ingester (память + WAL, репликация)
                                 └─ сброс блоков ──► объектное хранилище
                                                        ▲
                                                compactor (слияние, retention)
чтение: query-frontend → querier → ingester'ы (свежее) + блоки (старое)
```

- **distributor** принимает спаны и раскладывает их по ingester'ам по хешу `trace_id`, чтобы спаны одного трейса оказались вместе;
- **ingester** держит свежие трейсы в памяти и в WAL (журнале на диске), реплицирует их и периодически сбрасывает готовые блоки в объектное хранилище;
- **compactor** сливает мелкие блоки в крупные и удаляет данные старше retention.

### Tempo 3.0: запись через Kafka

В Tempo 3.0 ingester'ов больше нет. Distributor пишет спаны в Kafka (или совместимый брокер) и подтверждает запись клиенту только после подтверждения от Kafka. Дальше данные из Kafka читают независимые потребители:

```text
OTLP → distributor ──► Kafka ──┬─► block-builder ──► блоки в объектное хранилище
                               ├─► live-store (свежие трейсы для запросов)
                               └─► metrics-generator (span metrics, service graph)
backend-scheduler + backend-worker: слияние блоков и retention вместо compactor
чтение: querier → live-store (последние ~30–60 мин) + блоки в хранилище
```

Что изменилось и почему:

- **Надёжность записи перенесена в Kafka.** Раньше её обеспечивала репликация ingester'ов, теперь — журнал брокера, поэтому Tempo работает с коэффициентом репликации 1.
- **Запись и чтение свежих данных разделены.** Block-builder только строит блоки, live-store только отвечает на запросы по последним данным. Их можно масштабировать независимо.
- **Kafka нужна только в режиме микросервисов.** В монолитном режиме все компоненты работают в одном процессе без брокера.
- **Миграция односторонняя.** Tempo 3.0 требует формат блоков vParquet4 или новее, откат на 2.x без переноса данных невозможен.

Подробности — в [руководстве по переходу на Tempo 3.0](https://grafana.com/docs/tempo/latest/set-up-for-tracing/setup-tempo/migrate-to-3/).

### Почему Tempo дешёвый, но поиск небыстрый

Блоки хранятся в колоночном формате Parquet. Поиск трейса по точному `trace_id` дешёвый. Поиск через TraceQL по атрибутам («все трейсы с ошибкой в `payment-service` дольше 2 секунд») читает колонки нужных атрибутов во всех блоках за период. Хранение стоит как объектное хранилище, а не как индексированная база, но широкие запросы за большой период медленнее, чем в системах с полным индексом.

---

## Логи идут отдельной дорогой

Логи обычно не проходят через тот же конвейер:

```text
stdout контейнера → агент (Grafana Alloy, Promtail, Fluent Bit) → Loki → Grafana
```

С трейсами логи связывает только поле `trace_id` в записи. Его добавляет логгер, который достаёт текущий спан из `context.Context` — это разобрано в [Logging In Go And Why Wrap Logger](../logging-and-log-shipping/02-logging-in-go-and-why-wrap-logger.md). В Grafana на этом поле настраивается переход из записи Loki в трейс Tempo и обратно.

Альтернатива — отправлять логи по OTLP через тот же Collector с помощью мостов `otelslog` или `otelzap`. Тогда контекст трейса прикрепляется к записи автоматически, но логи теряют независимость от конвейера трейсов: сбой Collector затрагивает оба сигнала.

---

## Google Cloud: три варианта

Код приложения во всех трёх вариантах один и тот же: SDK отправляет OTLP. Различаются Collector и backend.

### Вариант A: управляемые сервисы Google

```text
Go-сервис ──OTLP──► Collector ──OTLP──► Telemetry API ──► Cloud Trace
   │                (otlphttp + googleclientauth)
   └─ stdout JSON ──► агент логирования GKE / Cloud Run ──► Cloud Logging
```

- **Приём трейсов.** Google рекомендует отправлять трейсы через Telemetry (OTLP) API, сервис `telemetry.googleapis.com`. Он принимает OTLP по gRPC, http/protobuf и http/json, хранит данные в формате OTLP и имеет более высокие квоты, чем прежний Cloud Trace API. Раньше для этого использовали exporter `googlecloud`, который пишет через Cloud Trace API; для новых установок рекомендован OTLP-путь.
- **Collector.** Обычный `otlphttp` exporter с endpoint `https://telemetry.googleapis.com` и расширением `googleclientauth`, которое добавляет к запросам учётные данные Application Default Credentials. Расширение входит в contrib-сборку и в Google-built OpenTelemetry Collector, в базовой сборке его нет.
- **Без своего Collector.** На GKE можно включить Managed OpenTelemetry for GKE вместо самостоятельного развёртывания. Возможна и прямая отправка из приложения; для неё Google советует gRPC-exporter, потому что большинство HTTP-exporter'ов в SDK не умеют обновлять токен.
- **Доступ.** Сервисному аккаунту нужны роли `roles/telemetry.writer` (запись логов, метрик и трейсов) и `roles/serviceusage.serviceUsageConsumer` на проекте квот. На GKE учётные данные приходят через Workload Identity, ключи в секретах не нужны.
- **Где смотреть.** Трейсы, принятые через Telemetry API, видны в новом Trace Explorer, но не в устаревшей странице Trace Explorer.
- **Логи.** На GKE и в Cloud Run stdout контейнера собирается автоматически, JSON-строка разбирается в `jsonPayload`. Связь с трейсами требует специальных полей, см. следующий раздел.

### Вариант B: Grafana-стек на GKE

```text
Go-сервис ──OTLP──► Collector ──OTLP──► Tempo ──► GCS-бакет
   └─ stdout ──► Grafana Alloy ──► Loki ──► GCS-бакет
                       Grafana поверх обоих
```

Tempo и Loki работают в кластере и хранят блоки в GCS. Доступ к бакету выдаётся через Workload Identity ролью на объекты конкретного бакета. Для Tempo 3.0 в режиме микросервисов нужен ещё Kafka-совместимый брокер.

### Вариант C: Grafana Cloud

Стек как в варианте B, но управляемый. Collector отправляет OTLP в endpoint Grafana Cloud, эксплуатировать Tempo и Loki не нужно.

### Сравнение

| | A: Cloud Trace + Cloud Logging | B: Tempo + Loki на GKE | C: Grafana Cloud |
|---|---|---|---|
| Эксплуатация | Нет | Обновления, масштабирование, мониторинг конвейера | Нет |
| Цена | По объёму принятых данных | Хранилище GCS + вычисления кластера | По объёму принятых данных |
| Поиск по трейсам | Trace Explorer | TraceQL | TraceQL |
| Связь логов и трейсов | Специальные поля `logging.googleapis.com/*` | Поле `trace_id` + derived fields в Grafana | Как в B |
| Доступ | IAM проекта, Workload Identity | Свой (Grafana auth) + IAM на бакет | Токены Grafana Cloud |
| Привязка к поставщику | GCP | Нет | Grafana Labs |

Выбор зависит от объёма трейсов и от того, есть ли в команде ресурс на эксплуатацию. При большом потоке спанов цена за объём в вариантах A и C растёт вместе с трафиком, и сэмплирование становится обязательным. Вариант B дешевле на больших объёмах, но требует людей.

---

## Связь логов и трейсов в Cloud Logging

Cloud Logging связывает запись с трейсом не по произвольному полю `trace_id`, а по специальным полям в JSON-записи. Агент переносит их из `jsonPayload` в поля самой записи (`LogEntry`):

| Поле | Значение |
|---|---|
| `logging.googleapis.com/trace` | `projects/PROJECT_ID/traces/TRACE_ID` |
| `logging.googleapis.com/spanId` | идентификатор спана, 16 hex-символов |
| `logging.googleapis.com/trace_sampled` | `true` или `false` |

Обёртка над `slog.Handler` из [статьи про логгер](../logging-and-log-shipping/02-logging-in-go-and-why-wrap-logger.md) добавляет их так:

```go
func (h gcpTraceHandler) Handle(ctx context.Context, r slog.Record) error {
    if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
        r.AddAttrs(
            slog.String("logging.googleapis.com/trace",
                "projects/"+h.projectID+"/traces/"+sc.TraceID().String()),
            slog.String("logging.googleapis.com/spanId", sc.SpanID().String()),
            slog.Bool("logging.googleapis.com/trace_sampled", sc.IsSampled()),
        )
    }
    return h.Handler.Handle(ctx, r)
}
```

С этими полями в Logs Explorer у записи появляется переход в трейс, а в Trace Explorer у спана — связанные записи. Если записать только `trace_id`, логи и трейсы в Google Cloud останутся несвязанными, хотя идентификатор в записи есть. Методы `WithAttrs` и `WithGroup` у такой обёртки нужны по той же причине, что и в обычном `traceHandler`.

Поле `severity` в той же записи задаёт уровень, который Cloud Logging показывает и фильтрует. `slog` по умолчанию пишет уровень в поле `level`, поэтому его переименовывают через `ReplaceAttr` в `slog.HandlerOptions`.

---

## Конфигурация Collector под оба backend'а

Один и тот же Collector может отправлять трейсы в Cloud Trace, в Tempo или в оба сразу. Переключение — это изменение списка exporters в конвейере:

```yaml
extensions:
    googleclientauth: {}

receivers:
    otlp:
        protocols:
            grpc:
                endpoint: 0.0.0.0:4317
            http:
                endpoint: 0.0.0.0:4318

processors:
    memory_limiter:
        check_interval: 1s
        limit_percentage: 80
        spike_limit_percentage: 20
    resourcedetection:
        detectors: [gcp]        # project, cluster, zone из метаданных GCP
    batch: {}

exporters:
    otlphttp/gcp:               # вариант A: Telemetry API → Cloud Trace
        encoding: proto
        endpoint: https://telemetry.googleapis.com
        auth:
            authenticator: googleclientauth
    otlp/tempo:                 # вариант B: свой Tempo
        endpoint: tempo-distributor.observability.svc.cluster.local:4317
        tls:
            insecure: true

service:
    extensions: [googleclientauth]
    pipelines:
        traces:
            receivers: [otlp]
            processors: [memory_limiter, resourcedetection, batch]
            exporters: [otlphttp/gcp]   # или [otlp/tempo], или оба на время миграции
```

Это учебная конфигурация, а не готовый production-шаблон. `memory_limiter` стоит первым, чтобы отказывать в приёме раньше, чем Collector исчерпает память. `tls.insecure` допустим только внутри кластера, где трафик не выходит за пределы доверенной сети. Перед копированием стоит сверить пример с [документацией Google по Collector](https://docs.cloud.google.com/stackdriver/docs/otlp-metrics/deploy-collector): названия компонентов и версии сборок меняются.

Отправка сразу в два backend'а — обычный способ миграции: какое-то время данные идут в оба, команда сравнивает полноту и удобство, потом лишний exporter убирают.

---

## Типичные ошибки

### Не вызывать `Shutdown` при остановке

Последние секунды спанов остаются в очереди `BatchSpanProcessor` и теряются при каждом деплое. Трейсы запросов, которые шли в момент остановки, выглядят оборванными.

### Отправлять из приложения прямо в backend при росте системы

Без Collector негде делать tail sampling и вычистку атрибутов, а смена backend'а означает изменение конфигурации всех сервисов. Для одного-двух сервисов прямая отправка допустима, для десятков — нет.

### Писать в Google Cloud только `trace_id`

Запись содержит идентификатор, но Cloud Logging его не распознаёт: связь работает только через `logging.googleapis.com/trace` в формате `projects/.../traces/...`.

### Искать OTLP-трейсы в устаревшем Trace Explorer

Трейсы, принятые через Telemetry API, видны только в новом интерфейсе. Пустая устаревшая страница не означает, что данные не дошли.

### Забыть роль на запись

Без `roles/telemetry.writer` Collector получает отказ, а приложение этого не видит: экспорт асинхронный. Признак — ошибки экспорта в логах и метриках самого Collector.

### Не учитывать стоимость без сэмплирования

В управляемых сервисах цена растёт с объёмом принятых данных. 100% трейсов при высоком RPS быстро становится заметной статьёй расходов, поэтому сэмплирование планируют до запуска, а не после первого счёта.

### Считать, что Tempo устроен как в 2.x

Схемы с ingester'ами и compactor описывают Tempo 2.x. В Tempo 3.0 путь записи идёт через Kafka, и планирование ёмкости, мониторинг и отказоустойчивость строятся вокруг брокера.

---

## Interview-ready answer

**1. Как спан попадает из Go-сервиса в Tempo?**

- Модель — push: приложение само отправляет спаны, backend их не опрашивает.
- Приложение — `span.End()` кладёт спан в очередь `BatchSpanProcessor`, пачки уходят по OTLP в фоне; при переполнении очереди спаны отбрасываются, при остановке нужен `Shutdown`.
- Collector — receivers, processors (`memory_limiter`, `batch`, атрибуты Kubernetes, tail sampling), exporters; обычно агент на ноде и gateway.
- Tempo — distributor принимает спаны; в 2.x их держат ingester'ы, в 3.0 они идут через Kafka в block-builder и live-store; блоки хранятся в объектном хранилище.

**2. Чем Tempo 3.0 отличается от 2.x?**

- Запись — через Kafka вместо ingester'ов; подтверждение клиенту после записи в брокер.
- Надёжность — обеспечивает журнал Kafka, поэтому репликация 1 вместо репликации ingester'ов.
- Разделение — block-builder строит блоки, live-store отвечает по свежим данным, backend-scheduler и backend-worker заменили compactor.
- Ограничения — Kafka нужна только в режиме микросервисов; миграция требует vParquet4 и необратима.

**3. Как устроить трейсинг в Google Cloud?**

- Код — тот же OTLP из SDK; меняется только exporter в Collector.
- Управляемый вариант — `otlphttp` на `telemetry.googleapis.com` с `googleclientauth`, роли `roles/telemetry.writer` и `serviceUsageConsumer`, Workload Identity; на GKE можно Managed OpenTelemetry.
- Свой стек — Tempo и Loki на GKE с хранением в GCS; дешевле на больших объёмах, но требует эксплуатации.
- Выбор — объём трейсов, цена за объём против цены за людей, нужен ли TraceQL.

**4. Как связать логи и трейсы в Cloud Logging?**

- Механизм — специальные поля `logging.googleapis.com/trace` (`projects/PROJECT_ID/traces/TRACE_ID`), `spanId` и `trace_sampled` в JSON-записи.
- Реализация — обёртка над `slog.Handler` достаёт спан из `ctx` и добавляет эти поля.
- Ошибка — писать только `trace_id`: идентификатор есть, а связи нет.

**5. Зачем нужен Collector, если SDK умеет отправлять напрямую?**

- Tail sampling — решение по целому трейсу, например «сохранить все трейсы с ошибками».
- Обработка — атрибуты Kubernetes, вычистка чувствительных данных, единый batching.
- Независимость — смена или дублирование backend'а меняет конфигурацию Collector, а не всех сервисов.
