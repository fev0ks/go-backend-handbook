# Logging In Go And Why Wrap Logger

## Содержание

- [Как обычно работают с логами в Go](#как-обычно-работают-с-логами-в-go)
- [Зачем часто делают свою обёртку над логгером](#зачем-часто-делают-свою-обёртку-над-логгером)
- [Что обычно добавляют в обёртку](#что-обычно-добавляют-в-обёртку)
- [Почему не хочется дёргать логгер напрямую везде](#почему-не-хочется-дёргать-логгер-напрямую-везде)
- [Но где опасность](#но-где-опасность)
- [Как trace_id попадает в лог](#как-trace_id-попадает-в-лог)
- [Обогащение из context: помощник или handler](#обогащение-из-context-помощник-или-handler)
- [Типичные ошибки обёртки на zap](#типичные-ошибки-обёртки-на-zap)
- [request_id, trace_id и correlation_id](#request_id-trace_id-и-correlation_id)
- [События логировать, ошибку — один раз](#события-логировать-ошибку--один-раз)
- [Где связь логов с трейсом рвётся](#где-связь-логов-с-трейсом-рвётся)
- [Interview-ready answer](#interview-ready-answer)

Это вопрос не только про библиотеку логирования, а про то, как команда делает логи полезными в production: с едиными полями, понятными уровнями и связью с трейсами, по которой из записи лога можно перейти к запросу целиком.

---

## Как обычно работают с логами в Go

В Go часто используют:

- `log/slog` — стандартная библиотека структурированных логов, начиная с Go 1.21;
- `zap`;
- `zerolog`;
- иногда стандартный `log`, но он быстро становится слишком примитивным.

Практический production logging обычно значит:

- structured logs — записи в виде полей (JSON), а не свободной строки;
- единый набор полей;
- понятные уровни;
- корреляция с трейсом и `request_id`;
- единый формат во всех сервисах.

---

## Зачем часто делают свою обёртку над логгером

Не потому что «надо завернуть всё в интерфейс ради интерфейса», а потому что команде нужно единое поведение.

Своя обёртка помогает:

- задать единый формат логов;
- автоматически добавлять имя сервиса, окружение, `trace_id`, `request_id`;
- скрыть детали конкретной библиотеки;
- сделать удобные помощники для общих полей;
- не размазывать соглашения о логировании по всему коду.

---

## Что обычно добавляют в обёртку

- `Info`, `Warn`, `Error`, `Debug`;
- `With(...)`;
- методы, принимающие `ctx` первым аргументом, или `WithContext(ctx)`;
- добавление `trace_id`, `span_id`, `request_id`, `user_id`, `operation`;
- конвертацию ошибок в структурированные поля.

---

## Почему не хочется дёргать логгер напрямую везде

Если каждый пишет лог как хочет:

- поля называются по-разному;
- в одном месте `requestId`, в другом `request_id`;
- где-то лог строкой, где-то structured;
- корреляция между сервисами ломается.

---

## Но где опасность

Плохая обёртка тоже может навредить:

- слишком толстый слой абстракции;
- потеря возможностей библиотеки;
- бессмысленный интерфейс ради mock в тесте;
- логгер начинает жить как «магический глобальный объект».

Практическое правило: обёртка должна упрощать соглашения, а не прятать половину стандартного API без пользы. Конкретные ошибки, которые встречаются в обёртках на zap, разобраны ниже в разделе [Типичные ошибки обёртки на zap](#типичные-ошибки-обёртки-на-zap).

---

## Как trace_id попадает в лог

Текущий спан OpenTelemetry хранится в `context.Context`: библиотека кладёт его туда через `context.WithValue` под своим ключом. Логгеру не нужно ничего знать о трейсинге, кроме одного: из переданного `ctx` можно достать `trace_id` и `span_id`. Всё остальное держится на том, что `ctx` проходит через все слои.

```text
Сервис A                                          Сервис B
───────────────────────────────                   ───────────────────────────────
otelhttp middleware                               otelhttp middleware
  └ создал span, положил в ctx                      └ прочитал traceparent,
handler(ctx) → service(ctx) → repo(ctx)               создал дочерний span в ctx
  └ log.InfoContext(ctx, ...)                     handler(ctx) → ...
      └ trace_id берётся из ctx                     └ log.InfoContext(ctx, ...)
HTTP-клиент (otelhttp.Transport)                        └ тот же trace_id
  └ записал заголовок:
    traceparent: 00-<trace-id>-<span-id>-01  ───────►
```

Цепочка состоит из трёх участков:

- **Вход.** Middleware (`otelhttp.NewHandler`, `otelgrpc.NewServerHandler`) читает заголовок `traceparent` в формате W3C Trace Context. Если заголовок есть, middleware продолжает чужой трейс, если нет — начинает новый. Затем создаёт серверный спан и кладёт его в `r.Context()`.
- **Внутри сервиса.** `ctx` передаётся первым аргументом во все слои. Слой, которому нужен свой спан, вызывает `ctx, span := tracer.Start(ctx, "repo.FindOrder")`, и новый `ctx` несёт дочерний спан. Логгер в любой точке достаёт текущий спан из `ctx`.
- **Выход.** HTTP-клиент с `otelhttp.NewTransport` или gRPC-клиент с `otelgrpc.NewClientHandler` записывает `traceparent` в исходящий запрос, и следующий сервис продолжает тот же трейс.

```go
// main — один раз при старте
otel.SetTracerProvider(tp)
otel.SetTextMapPropagator(propagation.TraceContext{})

handler := otelhttp.NewHandler(mux, "api")                                       // вход
client := &http.Client{Transport: otelhttp.NewTransport(http.DefaultTransport)}  // выход
```

Полный bootstrap SDK, gRPC и очереди разобраны в [OpenTelemetry в Go-сервисе](../tracing-and-opentelemetry/02-opentelemetry-in-go-services.md).

Ради `trace_id` в логах обычно и настраивают корреляцию в интерфейсе. В Grafana из записи в Loki по `trace_id` открывается трейс в Tempo, а из спана в Tempo — логи с этим `trace_id`. В Elastic APM и Datadog переход устроен так же.

---

## Обогащение из context: помощник или handler

Достать идентификаторы из `ctx` можно в двух местах.

**Помощник, который возвращает логгер с полями.** Вызывающий код должен не забыть его вызвать:

```go
func WithTrace(ctx context.Context, logger *slog.Logger) *slog.Logger {
    sc := trace.SpanContextFromContext(ctx)
    if !sc.IsValid() {
        return logger
    }
    return logger.With("trace_id", sc.TraceID().String(), "span_id", sc.SpanID().String())
}

WithTrace(ctx, log).Error("reserve failed", "err", err)
```

**Обёртка над `slog.Handler`.** Поля добавляются в каждую запись автоматически, а вызывающий код пишет обычный `log.ErrorContext(ctx, ...)`:

```go
type traceHandler struct{ slog.Handler }

func (h traceHandler) Handle(ctx context.Context, r slog.Record) error {
    if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
        r.AddAttrs(
            slog.String("trace_id", sc.TraceID().String()),
            slog.String("span_id", sc.SpanID().String()),
        )
    }
    return h.Handler.Handle(ctx, r)
}

// Без этих двух методов log.With(...) и log.WithGroup(...) вернут
// исходный handler, и trace_id молча пропадёт из всех таких записей.
func (h traceHandler) WithAttrs(a []slog.Attr) slog.Handler {
    return traceHandler{h.Handler.WithAttrs(a)}
}

func (h traceHandler) WithGroup(name string) slog.Handler {
    return traceHandler{h.Handler.WithGroup(name)}
}

log := slog.New(traceHandler{slog.NewJSONHandler(os.Stdout, nil)})
```

Встроенный интерфейс `slog.Handler` даёт метод `Enabled` без лишнего кода. А `WithAttrs` и `WithGroup` переопределить обязательно: встроенные версии возвращают исходный handler, и обёртка теряется.

| | Помощник `WithTrace` | Обёртка над handler |
|---|---|---|
| Где вызывается | В каждом месте записи | Один раз при создании логгера |
| Если забыли | Запись без `trace_id` | Забыть нельзя, нужен только `...Context(ctx, ...)` |
| Стоимость | Новый логгер на каждый вызов `With` | Поиск в `ctx` только при записи, которая прошла фильтр уровня |
| Подводные камни | Нет | Обязательные `WithAttrs` и `WithGroup` |

Готовая альтернатива — мосты `otelslog` и `otelzap` из OpenTelemetry contrib (`go.opentelemetry.io/contrib/bridges/...`). Они сами прикрепляют контекст трейса и отправляют записи по OTLP в тот же коллектор, что и трейсы. Это удобно, когда логи и так идут через OpenTelemetry Collector, а не через агент, читающий stdout контейнера.

---

## Типичные ошибки обёртки на zap

Типичная обёртка на zap из реального проекта выглядит так:

```go
var instance *ServerLogger

func init() {
    cfg := zap.NewProductionConfig()
    cfg.Level = zap.NewAtomicLevelAt(parseLevel(os.Getenv("LOGGING_LEVEL")))
    logger, err := cfg.Build()
    if err != nil {
        log.Fatal("failed to init log", err)
    }
    instance = &ServerLogger{logger}
}

func (l *ServerLogger) Error(ctx context.Context, msg string, fields ...zap.Field) {
    fields = l.addServiceInfo(ctx, fields...) // trace_id, request_id из ctx
    l.WithOptions(zap.AddCallerSkip(2)).Error(msg, fields...)
}
```

Идея правильная: методы принимают `ctx`, а идентификаторы берутся из него автоматически. Проблемы в деталях:

- **`AddCallerSkip(2)` сдвигает `caller` на кадр выше.** Стек вызова: бизнес-код → `ServerLogger.Error` → `zap.Logger.Error`. По умолчанию zap пишет в `caller` функцию, которая вызвала `zap.Logger.Error`, то есть саму обёртку. Пропуск одного кадра (`AddCallerSkip(1)`) указывает на бизнес-код. Пропуск двух — на функцию, вызвавшую бизнес-код. Значение 2 верно только при ещё одной обёртке сверху. Проверить просто: посмотреть поле `caller` в любой записи.
- **`WithOptions` на каждый вызов** клонирует логгер, то есть лишняя аллокация на каждую запись. Опцию задают один раз при сборке.
- **`init()`, глобальная переменная и `log.Fatal`.** Конфигурация читается при импорте пакета, подменить логгер в тестах нельзя, а `log.Fatal` в библиотечном пакете завершает процесс любого, кто его импортировал, без выполнения отложенных вызовов.
- **Непоследовательная проверка `ctx == nil`.** Если одна функция проверяет `nil`, а соседняя сразу вызывает `ctx.Value`, вторая упадёт с паникой. В Go принято не передавать `nil` вместо контекста и не проверять его вовсе. Если проверка нужна, то во всех местах.

Исправленный вариант:

```go
type Logger struct{ z *zap.Logger }

func New(level zapcore.Level) (*Logger, error) {
    cfg := zap.NewProductionConfig()
    cfg.Level = zap.NewAtomicLevelAt(level)
    z, err := cfg.Build(zap.AddCallerSkip(1)) // один кадр — сама обёртка
    if err != nil {
        return nil, fmt.Errorf("build logger: %w", err)
    }
    return &Logger{z: z}, nil
}

func (l *Logger) Error(ctx context.Context, msg string, fields ...zap.Field) {
    l.z.Error(msg, append(fields, ctxFields(ctx)...)...)
}

func ctxFields(ctx context.Context) []zap.Field {
    var fs []zap.Field
    if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
        fs = append(fs,
            zap.String("trace_id", sc.TraceID().String()),
            zap.String("span_id", sc.SpanID().String()),
        )
    }
    if id, ok := RequestIDFromContext(ctx); ok {
        fs = append(fs, zap.String("request_id", id))
    }
    return fs
}
```

Логгер создаётся в `main` и передаётся в компоненты через конструкторы, как любая другая зависимость.

---

## request_id, trace_id и correlation_id

Три идентификатора выглядят похоже, но отвечают на разные вопросы:

| Идентификатор | Что связывает | Откуда берётся |
|---|---|---|
| `trace_id` | Все спаны одного распределённого запроса во всех сервисах | Заголовок `traceparent`, создаёт и переносит OpenTelemetry |
| `request_id` | Один входящий запрос к одному сервису или к edge | Чаще всего выставляет gateway в заголовок `X-Request-ID`; его же отдают клиенту в ответе с ошибкой |
| `correlation_id` | Бизнес-процесс, растянутый на несколько запросов и сообщений | Выставляет приложение в начале процесса и передаёт дальше вручную |

Одного `request_id` для распределённой трассировки недостаточно: он не несёт родительский спан и флаг сэмплирования. Поэтому многие команды сводят `request_id` к `trace_id` и не держат два почти одинаковых идентификатора. Клиенту в ответе с ошибкой отдаётся `trace_id`, и поддержка ищет по нему.

`correlation_id` нужен, когда процесс выходит за рамки одного трейса и контекст трейса не передаётся через асинхронную часть. Например, «оформление заказа»: HTTP-запрос, затем события в Kafka, затем callback от платёжного провайдера. Если контекст трейса переносится через заголовки сообщений, а асинхронные трейсы связаны через span links, отдельный `correlation_id` обычно дублирует `trace_id`. Разбор продолжения трейса через очередь — в [Сквозной пример trace](../tracing-and-opentelemetry/03-end-to-end-trace-example.md).

---

## События логировать, ошибку — один раз

Логгер, который сам добавляет `trace_id` и `request_id`, иногда подталкивает к логированию одной и той же ошибки на каждом слое — «чтобы отследить путь». Для этого дубли не нужны:

| Что нужно узнать | Чем это закрывается |
|---|---|
| Через какие слои прошла ошибка | Цепочка обёрток `%w` в одной записи: `get order: find order 42: connection refused` |
| Что ещё происходило в этом запросе | Поиск по `trace_id` или `request_id`: все события запроса |
| На каком шаге и сколько времени это заняло | Трейс: спан каждого слоя с длительностью и `RecordError` |

Писать на разных слоях разные события («получили запрос», «заказ создан», «отправили в Kafka») нормально: корреляционный идентификатор склеит их в историю запроса. Плохо писать одну и ту же ошибку трижды: она выглядит как три сбоя и втрое завышает счётчики. Правило «ошибку логирует тот, кто её обрабатывает» и исключения из него разобраны в [Context и ошибки](../../04-architecture-and-patterns/patterns/go-code-patterns/04-context-and-errors.md).

---

## Где связь логов с трейсом рвётся

- **Глобальный propagator не установлен.** Если не вызвать `otel.SetTextMapPropagator(...)`, `otel.GetTextMapPropagator()` возвращает no-op propagator: так указано в документации OpenTelemetry Go и видно в исходниках v1.44. Входящий `traceparent` игнорируется, и каждый сервис начинает свой трейс. В логах у всех сервисов есть `trace_id`, но идентификаторы разные.
- **`ctx` потерян.** Где-то вызвали `context.Background()` или `context.TODO()` вместо входящего `ctx`. Ниже по стеку спана нет, и записи теряют `trace_id`. Фоновой горутине нужен `context.WithoutCancel(ctx)`: он снимает отмену, но сохраняет значения, включая спан.
- **Очередь без заголовков.** В Kafka нет HTTP-заголовков. Продюсер записывает `traceparent` в заголовки сообщения через `propagator.Inject`, консьюмер достаёт его через `Extract`. Без этого асинхронная часть процесса теряет связь с трейсом. Именно эту дыру обычно закрывают отдельным `correlation_id`. Подробности — в [OpenTelemetry в Go-сервисе](../tracing-and-opentelemetry/02-opentelemetry-in-go-services.md).
- **Сэмплирование.** SDK выдаёт `trace_id` каждому запросу, даже если трейс не попадёт в выборку: у спана есть валидный контекст, но он не записывается. При head sampling 10% в Tempo окажется каждый десятый трейс, а в 90% записей лога `trace_id` будет вести в пустоту. Обычное решение — tail sampling в OpenTelemetry Collector: решение принимается после завершения трейса, и трейсы с ошибками сохраняются всегда. Разбор — в [Модель distributed tracing и flow OpenTelemetry](../tracing-and-opentelemetry/01-opentelemetry-and-tracing-flow.md).

---

## Interview-ready answer

**1. Зачем своя обёртка над логгером?**

- Польза — единые поля, формат и автоматическое добавление `trace_id` и `request_id` из `ctx` во всех сервисах.
- Вред — когда обёртка превращается в толстый слой абстракции без пользы, прячет API библиотеки или живёт глобальным объектом.
- Правильная форма — конструктор и передача зависимостью, методы с `ctx`, на slog — обёртка над `slog.Handler`.

**2. Как `trace_id` попадает в лог?**

- Механика — текущий спан хранится в `context.Context`, логгер достаёт его через `trace.SpanContextFromContext(ctx)`.
- Вход — middleware читает `traceparent`, создаёт серверный спан и кладёт его в контекст запроса.
- Выход — инструментированный HTTP- или gRPC-клиент записывает `traceparent` в исходящий запрос.
- Условие — `ctx` передаётся через все слои; потерянный `ctx` означает запись без `trace_id`.

**3. Чем `request_id` отличается от `trace_id` и нужен ли `correlation_id`?**

- `trace_id` — связывает спаны запроса во всех сервисах и несёт родительский спан и флаг сэмплирования.
- `request_id` — идентификатор одного входящего запроса; часто его сводят к `trace_id`.
- `correlation_id` — нужен для бизнес-процесса, который выходит за рамки трейса; при переносе контекста через заголовки сообщений обычно лишний.

**4. Почему в логах есть `trace_id`, а трейса в Tempo нет или у сервисов разные `trace_id`?**

- Разные `trace_id` — не установлен глобальный propagator (по умолчанию no-op) или контекст потерян на границе очереди.
- Трейса нет — head sampling отбросил его, хотя `trace_id` в лог записан; решение — tail sampling с сохранением ошибок.
- Пропали поля в части записей — `ctx` заменён на `context.Background()` или обёртка над `slog.Handler` не переопределяет `WithAttrs`.

**5. Нужно ли логировать ошибку на каждом слое, чтобы отследить запрос?**

- Нет — путь ошибки виден в цепочке `%w`, история запроса — по `trace_id`, тайминги слоёв — в трейсе.
- Разные события на разных слоях логировать можно — корреляционный идентификатор склеит их.
- Одна ошибка на каждом слое — дубли и завышенные счётчики; логирует тот, кто ошибку обрабатывает.
