# MCP-сервер на Go

## Содержание

- [Руками или через SDK](#руками-или-через-sdk)
- [Минимальный сервер без библиотек](#минимальный-сервер-без-библиотек)
- [Почему запросы обрабатываются конкурентно](#почему-запросы-обрабатываются-конкурентно)
- [Чего минимальному серверу не хватает](#чего-минимальному-серверу-не-хватает)
- [Тот же сервер на официальном SDK](#тот-же-сервер-на-официальном-sdk)
- [Streamable HTTP с авторизацией](#streamable-http-с-авторизацией)
- [Тестирование](#тестирование)
- [Разбор учебного сервера mcp-logs](#разбор-учебного-сервера-mcp-logs)
- [Типичные ошибки](#типичные-ошибки)
- [Interview-ready answer](#interview-ready-answer)

Разбор показывает MCP-сервер дважды: сначала без библиотек, чтобы увидеть протокол на проводе, затем на официальном SDK, как его пишут в рабочем коде. Все примеры собраны и запущены. Окружение — Go 1.27, `github.com/modelcontextprotocol/go-sdk` v1.8.0, macOS arm64; ревизия протокола — `2026-07-28`.

---

## Руками или через SDK

| | Своя реализация | Официальный SDK |
| --- | --- | --- |
| Объём кода протокола | сотни строк и растёт с каждой ревизией | ноль, только регистрация инструментов |
| Поддержка старых клиентов | каждую эпоху реализовывать самому | SDK dual-era: отвечает и на `initialize`, и на `_meta` |
| Схема аргументов | пишется вручную и может разойтись с кодом | выводится из Go-структуры |
| Проверка аргументов по схеме | своя | встроена |
| HTTP, SSE, авторизация | своё | `StreamableHTTPHandler`, пакет `auth` |
| Когда уместно | обучение, особые требования к транспорту | практически всегда |

Спецификация меняется раз в несколько месяцев, и ревизия `2026-07-28` переписала рукопожатие, транспорт и обратные запросы. Самописный протокольный слой устаревает вместе со спецификацией, а SDK обновляется версией зависимости. Поэтому ручная реализация ниже нужна для понимания, а не как образец для рабочего кода.

---

## Минимальный сервер без библиотек

Сервер работает по stdio, реализует `server/discover`, `tools/list`, `tools/call` и отмену. Единственный инструмент `slow_search` две секунды имитирует запрос в хранилище.

Типы сообщений повторяют JSON-RPC:

```go
// message — любое входящее JSON-RPC сообщение: запрос или уведомление.
type message struct {
    JSONRPC string          `json:"jsonrpc"`
    ID      json.RawMessage `json:"id,omitempty"` // нет id — это уведомление
    Method  string          `json:"method"`
    Params  json.RawMessage `json:"params,omitempty"`
}

type rpcError struct {
    Code    int    `json:"code"`
    Message string `json:"message"`
    Data    any    `json:"data,omitempty"`
}

type response struct {
    JSONRPC string          `json:"jsonrpc"`
    ID      json.RawMessage `json:"id"`
    Result  any             `json:"result,omitempty"`
    Error   *rpcError       `json:"error,omitempty"`
}
```

`ID` хранится как `json.RawMessage`, потому что по спецификации это строка или число, и сервер обязан вернуть его в ответе в том же виде. Разбор в `int` потерял бы строковые идентификаторы.

Ядро сервера — чтение строк, запуск обработки и запись ответов:

```go
type server struct {
    enc     *json.Encoder
    writeMu sync.Mutex // stdout общий на все горутины
    mu      sync.Mutex
    running map[string]context.CancelFunc // id запроса -> отмена
    wg      sync.WaitGroup
}

func (s *server) serve(ctx context.Context, in io.Reader) error {
    defer s.wg.Wait() // дождаться ответов на запросы в работе
    r := bufio.NewReader(in)
    for {
        line, err := r.ReadBytes('\n')
        if len(line) > 0 {
            s.dispatch(ctx, line)
        }
        if errors.Is(err, io.EOF) {
            return nil // клиент закрыл stdin — штатное завершение
        }
        if err != nil {
            return err
        }
    }
}

func (s *server) dispatch(ctx context.Context, line []byte) {
    var m message
    if err := json.Unmarshal(line, &m); err != nil {
        s.write(response{JSONRPC: "2.0", Error: &rpcError{Code: -32700, Message: "parse error"}})
        return
    }
    if len(m.ID) == 0 { // уведомление: отвечать нельзя
        if m.Method == "notifications/cancelled" {
            s.cancel(m.Params)
        }
        return
    }

    id := string(m.ID)
    reqCtx, cancel := context.WithCancel(ctx)
    s.mu.Lock()
    s.running[id] = cancel
    s.mu.Unlock()

    s.wg.Go(func() { // каждый запрос — своя горутина
        defer func() {
            s.mu.Lock()
            delete(s.running, id)
            s.mu.Unlock()
            cancel()
        }()
        resp := s.handle(reqCtx, m)
        if reqCtx.Err() != nil {
            return // запрос отменён: ответ не отправляется
        }
        s.write(resp)
    })
}

func (s *server) cancel(params json.RawMessage) {
    var p struct {
        RequestID json.RawMessage `json:"requestId"`
    }
    if json.Unmarshal(params, &p) != nil {
        return // битое уведомление игнорируется
    }
    s.mu.Lock()
    cancel, ok := s.running[string(p.RequestID)]
    s.mu.Unlock()
    if ok {
        cancel()
    }
}

func (s *server) write(r response) {
    s.writeMu.Lock()
    defer s.writeMu.Unlock()
    _ = s.enc.Encode(r) // Encode пишет JSON и '\n' — одна строка на сообщение
}
```

Что происходит по шагам:

1. `serve` читает stdin построчно через `bufio.Reader.ReadBytes`, а не `bufio.Scanner`. У `Scanner` лимит токена по умолчанию 64 КиБ, и длинное сообщение с большими аргументами его превысит.
2. `dispatch` сначала проверяет наличие `id`. Уведомление обрабатывается на месте и остаётся без ответа, какой бы метод в нём ни стоял.
3. Для запроса создаётся свой контекст с отменой, функция отмены кладётся в карту `running` по `id`.
4. Обработка идёт в отдельной горутине, поэтому цикл чтения сразу возвращается к stdin и может получить `notifications/cancelled` для запроса, который ещё выполняется.
5. Отмена находит функцию в карте и отменяет контекст. Инструмент, который слушает `ctx.Done()`, прекращает работу, а горутина не пишет ответ.
6. Запись в stdout защищена `writeMu`: без него ответы двух горутин могут перемешаться байтами в одной строке.
7. На EOF `serve` дожидается запросов в работе через `wg.Wait()` и выходит. `WaitGroup.Go` появился в Go 1.25.

Ошибка записи в `write` игнорируется: она означает, что клиент закрыл stdout. Цикл чтения в этот момент получает EOF и завершает сервер.

Обработка запроса проверяет версию протокола и разбирает метод:

<details>
<summary>handle, объявление инструмента и вспомогательные функции</summary>

```go
const protocolVersion = "2026-07-28"

func (s *server) handle(ctx context.Context, m message) response {
    var p struct {
        Meta struct {
            Version string `json:"io.modelcontextprotocol/protocolVersion"`
        } `json:"_meta"`
        Name      string          `json:"name"`
        Arguments json.RawMessage `json:"arguments"`
    }
    if err := json.Unmarshal(m.Params, &p); err != nil || p.Meta.Version == "" {
        return fail(m.ID, -32602, "missing _meta protocolVersion", nil)
    }
    if p.Meta.Version != protocolVersion {
        return fail(m.ID, -32022, "Unsupported protocol version", map[string]any{
            "supported": []string{protocolVersion}, "requested": p.Meta.Version,
        })
    }

    switch m.Method {
    case "server/discover":
        return ok(m.ID, map[string]any{
            "resultType":        "complete",
            "supportedVersions": []string{protocolVersion},
            "capabilities":      map[string]any{"tools": map[string]any{}},
            "ttlMs":             3_600_000,
            "cacheScope":        "public",
        })
    case "tools/list":
        return ok(m.ID, map[string]any{
            "resultType": "complete",
            "tools":      tools,
            "ttlMs":      300_000,
            "cacheScope": "public",
        })
    case "tools/call":
        call, found := handlers[p.Name]
        if !found { // неизвестный инструмент — ошибка протокола
            return fail(m.ID, -32602, "Unknown tool: "+p.Name, nil)
        }
        text, err := call(ctx, p.Arguments)
        if err != nil { // ошибка выполнения — результат, который увидит модель
            return ok(m.ID, toolResult(err.Error(), true))
        }
        return ok(m.ID, toolResult(text, false))
    default:
        return fail(m.ID, -32601, "Method not found", nil)
    }
}

var tools = []map[string]any{{
    "name":        "slow_search",
    "description": "Долгий поиск по логам одного сервиса.",
    "inputSchema": map[string]any{
        "type":                 "object",
        "properties":           map[string]any{"service": map[string]any{"type": "string"}},
        "required":             []string{"service"},
        "additionalProperties": false,
    },
    "annotations": map[string]any{"readOnlyHint": true},
}}

var handlers = map[string]func(context.Context, json.RawMessage) (string, error){
    "slow_search": func(ctx context.Context, raw json.RawMessage) (string, error) {
        var a struct {
            Service string `json:"service"`
        }
        if err := json.Unmarshal(raw, &a); err != nil || a.Service == "" {
            return "", errors.New("service is required: call list_services first")
        }
        select {
        case <-time.After(2 * time.Second): // имитация запроса в хранилище
            return fmt.Sprintf("3 error groups in %s", a.Service), nil
        case <-ctx.Done():
            return "", ctx.Err()
        }
    },
}

func toolResult(text string, isError bool) map[string]any {
    return map[string]any{
        "resultType": "complete",
        "content":    []map[string]any{{"type": "text", "text": text}},
        "isError":    isError,
    }
}

func ok(id json.RawMessage, result any) response {
    return response{JSONRPC: "2.0", ID: id, Result: result}
}

func fail(id json.RawMessage, code int, msg string, data any) response {
    return response{JSONRPC: "2.0", ID: id, Error: &rpcError{Code: code, Message: msg, Data: data}}
}

func main() {
    s := &server{enc: json.NewEncoder(os.Stdout), running: map[string]context.CancelFunc{}}
    if err := s.serve(context.Background(), os.Stdin); err != nil {
        fmt.Fprintln(os.Stderr, err) // stdout занят протоколом
        os.Exit(1)
    }
}
```

</details>

Проверка: в stdin подаются шесть запросов, через полсекунды — отмена запроса `2`:

```text
→ id 1  server/discover
→ id 2  tools/call slow_search {"service":"shortener"}
→ id 3  tools/call slow_search {"service":"analytics"}
→ id 4  tools/call nope
→ id 5  tools/call slow_search {}
→ id 6  tools/list с версией 2025-11-25
   ... 0,5 с ...
→ notifications/cancelled {"requestId": 2}
```

Фактический вывод:

```text
{"jsonrpc":"2.0","id":1,"result":{"cacheScope":"public","capabilities":{"tools":{}},"resultType":"complete","supportedVersions":["2026-07-28"],"ttlMs":3600000}}
{"jsonrpc":"2.0","id":6,"error":{"code":-32022,"message":"Unsupported protocol version","data":{"requested":"2025-11-25","supported":["2026-07-28"]}}}
{"jsonrpc":"2.0","id":4,"error":{"code":-32602,"message":"Unknown tool: nope"}}
{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"service is required: call list_services first","type":"text"}],"isError":true,"resultType":"complete"}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"3 error groups in analytics","type":"text"}],"isError":false,"resultType":"complete"}}
./raw  0.00s user 0.01s system 0% cpu 2.393 total
```

Что видно из вывода:

- **Порядок ответов не совпадает с порядком запросов.** Быстрые ответы (`1`, `6`, `4`, `5`) пришли раньше медленного `3`. Клиент сопоставляет ответы по `id`, а не по порядку.
- **Отменённый запрос `2` остался без ответа,** как требует спецификация.
- **Два медленных вызова выполнились параллельно:** общее время 2,4 с, а не 4.
- **Ошибки разделены по видам:** неизвестный инструмент (`4`) и неподдерживаемая версия (`6`) — ошибки протокола, пропущенный аргумент (`5`) — ошибка выполнения с текстом для модели.

---

## Почему запросы обрабатываются конкурентно

Тот же сервер с одной правкой — `handle` вызывается прямо в цикле чтения, а не в горутине. Запросы `2`, `3` и отмена `2`:

```text
{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"3 error groups in shortener","type":"text"}],"isError":false,"resultType":"complete"}}
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"3 error groups in analytics","type":"text"}],"isError":false,"resultType":"complete"}}
./rawseq  0.00s user 0.01s system 0% cpu 4.210 total
```

| | Последовательная обработка | Горутина на запрос |
| --- | --- | --- |
| Два запроса по 2 с | 4,2 с | 2,4 с |
| Отмена запроса во время выполнения | не прочитана, пока запрос не закончится; ответ на отменённый запрос отправлен | контекст отменён, ответа нет |
| Короткий запрос за длинным | ждёт длинный | отвечается сразу |
| `ping` в старых ревизиях | не отвечается во время долгого вызова, клиент может счесть сервер зависшим | отвечается сразу |
| Запись в stdout | упорядочена сама собой | нужен мьютекс |

Последовательная версия не нарушает формат сообщений, поэтому на демонстрации выглядит рабочей. Проблема проявляется только под нагрузкой или при отмене: клиент по таймауту отправляет отмену, а сервер продолжает нагружать хранилище и в конце отвечает на запрос, который уже никому не нужен.

---

## Чего минимальному серверу не хватает

- **Ограничения параллельности.** Горутина на каждый запрос без предела позволяет клиенту завалить сервер и хранилище. В рабочем коде ставится семафор (`chan struct{}` на N мест или `golang.org/x/sync/semaphore`), и запрос сверх предела ждёт или получает ошибку.
- **Предела длины строки.** `ReadBytes` читает строку любой длины в память. Сообщение на гигабайт без перевода строки съест память процесса.
- **Проверки аргументов по схеме.** В схеме объявлено `additionalProperties: false`, но сервер это не проверяет: лишний аргумент будет молча проигнорирован. Схема — заявление клиенту, а не проверка.
- **Проверки возможностей клиента.** `clientCapabilities` не читается. Для инструментов без MRTR это допустимо, но сервер с elicitation обязан проверять возможности.
- **Старых клиентов.** `initialize` получит ошибку версии. Для поддержки legacy-клиентов нужна вторая ветка обработки.
- **Прогресса, подписок, постраничной выдачи** `tools/list`, **`serverInfo`** в `_meta` ответов.

Каждый пункт — ещё десятки строк, которые придётся переписывать с каждой ревизией. Отсюда выбор SDK для рабочего кода.

---

## Тот же сервер на официальном SDK

Инструмент описывается типизированной функцией. SDK выводит JSON Schema входа и выхода из Go-структур, проверяет аргументы и сериализует результат.

```go
type SearchErrorsInput struct {
    Service string `json:"service" jsonschema:"service name, exactly as returned by list_services"`
    Window  string `json:"window" jsonschema:"time window: 15m, 1h or 24h"`
    Limit   int    `json:"limit,omitempty" jsonschema:"maximum groups to return, 1..20"`
}

type ErrorGroup struct {
    Operation       string `json:"operation"`
    Pattern         string `json:"pattern"`
    Count           int    `json:"count"`
    SampleRequestID string `json:"sample_request_id"`
}

type SearchErrorsOutput struct {
    Groups   []ErrorGroup `json:"groups"`
    Returned int          `json:"returned"`
    Total    int          `json:"total"`
    NextStep string       `json:"next_step"`
}

var known = map[string]bool{"shortener": true, "analytics": true}

func searchErrors(ctx context.Context, req *mcp.CallToolRequest, in SearchErrorsInput) (*mcp.CallToolResult, SearchErrorsOutput, error) {
    if !known[in.Service] {
        // Ошибка из обработчика становится ошибкой выполнения с isError: true.
        return nil, SearchErrorsOutput{}, fmt.Errorf("unknown service %q: call list_services first", in.Service)
    }
    groups := []ErrorGroup{{Operation: "redirect_resolve", Pattern: "short_code=<id> not found", Count: 412, SampleRequestID: "req-7f3a"}}
    return nil, SearchErrorsOutput{
        Groups: groups, Returned: 1, Total: 1,
        NextStep: "call get_request_logs with request_id=req-7f3a",
    }, nil
}

func newServer() *mcp.Server {
    s := mcp.NewServer(&mcp.Implementation{Name: "mcp-logs-demo", Version: "0.1.0"}, nil)
    mcp.AddTool(s, &mcp.Tool{
        Name:        "search_errors",
        Description: "Failures of ONE service grouped by operation and message pattern.",
        Annotations: &mcp.ToolAnnotations{ReadOnlyHint: true},
    }, searchErrors)
    return s
}

func main() {
    if err := newServer().Run(context.Background(), &mcp.StdioTransport{}); err != nil {
        log.Fatal(err)
    }
}
```

- `mcp.AddTool` — generic-функция: типы `In` и `Out` берутся из сигнатуры обработчика.
- Первый возвращаемый `*mcp.CallToolResult` можно оставить `nil`: SDK сам соберёт `content` и `structuredContent` из `Out`. Заполнять его нужно, когда нужны особые блоки, например картинка или ссылка на ресурс.
- Ошибка, возвращённая обработчиком, становится результатом с `isError: true`, а не JSON-RPC ошибкой.
- Тег `jsonschema` становится `description` поля в схеме.

Фрагмент фактического ответа на `tools/list`:

```json
{
  "name": "search_errors",
  "annotations": {"idempotentHint": false, "readOnlyHint": true},
  "inputSchema": {
    "type": "object",
    "properties": {
      "service": {"type": "string", "description": "service name, exactly as returned by list_services"},
      "window": {"type": "string", "description": "time window: 15m, 1h or 24h"},
      "limit": {"type": "integer", "description": "maximum groups to return, 1..20"}
    },
    "required": ["service", "window"],
    "additionalProperties": false
  },
  "outputSchema": {"type": "object", "properties": {"groups": {"type": ["null", "array"], "...": "..."}}}
}
```

Поля без `omitempty` стали обязательными, поле с `omitempty` — необязательным, а `additionalProperties: false` SDK добавил сам. Срез `groups` получил тип `["null", "array"]`, потому что nil-срез Go сериализуется в `null`. Если это нежелательно, обработчик возвращает пустой срез. Диапазон `1..20` в тексте тега остаётся только подсказкой: ограничения `minimum` и `maximum` из описания не выводятся, и сервер проверяет границу сам.

Проверка аргументов встроена. Запросы отправлены в порядке `7` (лишнее поле), `8` (неизвестный инструмент), `9` (нет обязательного поля); фактические ответы:

```text
{"jsonrpc":"2.0","id":8,"error":{"code":-32602,"message":"unknown tool \"nope\""}}
{"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"validating \"arguments\": validating root: unexpected additional properties [\"extra\"]"}],"isError":true,"resultType":"complete"}}
{"jsonrpc":"2.0","id":9,"result":{"content":[{"type":"text","text":"validating \"arguments\": validating root: required: missing properties: [\"service\"]"}],"isError":true,"resultType":"complete"}}
```

Разделение совпадает со спецификацией: ошибки валидации — ошибки выполнения, неизвестный инструмент — ошибка протокола. SDK обрабатывает запросы конкурентно: ответ `8` пришёл раньше `7`, хотя был отправлен позже.

SDK отвечает клиентам обеих эпох. Современный `server/discover` возвращает список версий:

```json
{"resultType":"complete","supportedVersions":["2026-07-28","2025-11-25","2025-06-18","2025-03-26","2024-11-05"],"capabilities":{"logging":{},"tools":{"listChanged":true}}}
```

А старый клиент получает обычное рукопожатие:

```text
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25",...}}
← {"jsonrpc":"2.0","id":1,"result":{"capabilities":{...},"protocolVersion":"2025-11-25","serverInfo":{"name":"mcp-logs-demo","version":"0.1.0"}}}
```

---

## Streamable HTTP с авторизацией

Тот же `*mcp.Server` выставляется по HTTP обработчиком `StreamableHTTPHandler`, а пакет `auth` добавляет проверку bearer-токена и документ Protected Resource Metadata:

```go
func main() {
    server := newServer()

    mcpHandler := mcp.NewStreamableHTTPHandler(
        func(*http.Request) *mcp.Server { return server },
        &mcp.StreamableHTTPOptions{
            Stateless:                    true, // без Mcp-Session-Id для старых клиентов
            PropagateRequestCancellation: true, // разрыв HTTP-запроса отменяет обработчик
        },
    )

    requireToken := auth.RequireBearerToken(verifyToken, &auth.RequireBearerTokenOptions{
        ResourceMetadataURL: "https://mcp.example.com/.well-known/oauth-protected-resource",
        Scopes:              []string{"logs:read"},
    })

    mux := http.NewServeMux()
    mux.Handle("/mcp", requireToken(mcpHandler))
    mux.Handle("/.well-known/oauth-protected-resource", auth.ProtectedResourceMetadataHandler(
        &oauthex.ProtectedResourceMetadata{
            Resource:             "https://mcp.example.com/mcp",
            AuthorizationServers: []string{"https://auth.example.com"},
            ScopesSupported:      []string{"logs:read"},
        }))
    log.Fatal(http.ListenAndServe("127.0.0.1:8080", mux))
}

// verifyToken проверяет подпись, срок и audience токена.
// В примере — заглушка; в рабочем коде — проверка JWT по JWKS сервера авторизации
// или introspection-запрос к нему.
func verifyToken(ctx context.Context, token string, r *http.Request) (*auth.TokenInfo, error) {
    if token == "dev" {
        return &auth.TokenInfo{Scopes: []string{"logs:read"}, Expiration: time.Now().Add(time.Hour), UserID: "u1"}, nil
    }
    return nil, auth.ErrInvalidToken
}
```

- `getServer` вызывается на каждый запрос. Здесь все запросы обслуживает один сервер, но функция позволяет выбрать сервер по запросу, например с набором инструментов под тенанта.
- `Stateless: true` относится к старым клиентам. В этом режиме сервер не выдаёт и не читает `Mcp-Session-Id` и отвечает `405` на `GET` и `DELETE`. Запросы `2026-07-28` stateless в любом случае.
- `PropagateRequestCancellation` связывает контекст обработчика с HTTP-запросом: закрытие потока клиентом отменяет работу инструмента. Это и есть отмена по HTTP из спецификации.
- `RequireBearerToken` отвечает `401` с `WWW-Authenticate` и кладёт `TokenInfo` в контекст. Обработчик инструмента достаёт его через `auth.TokenInfoFromContext(ctx)` и фильтрует данные по `UserID`.
- Проверка audience остаётся в `verifyToken`: SDK не знает, как устроен токен конкретного IdP.

Фактические ответы этого сервера — `401` с `resource_metadata`, документ метаданных, SSE-ответ на вызов и `400 HeaderMismatch` — приведены в [авторизации и безопасности](./03-authorization-and-security.md) и [транспортах](./02-transports.md).

---

## Тестирование

SDK даёт транспорт в памяти: пара связанных транспортов на `net.Pipe`, через которые настоящий клиент говорит с настоящим сервером без процессов и сети.

```go
func connect(t *testing.T) *mcp.ClientSession {
    t.Helper()
    ctx := context.Background()
    clientT, serverT := mcp.NewInMemoryTransports()
    if _, err := newServer().Connect(ctx, serverT, nil); err != nil {
        t.Fatal(err)
    }
    client := mcp.NewClient(&mcp.Implementation{Name: "test", Version: "0"}, nil)
    cs, err := client.Connect(ctx, clientT, nil)
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() { cs.Close() })
    return cs
}

func TestSearchErrorsRejectsUndeclaredArgument(t *testing.T) {
    cs := connect(t)
    res, err := cs.CallTool(context.Background(), &mcp.CallToolParams{
        Name:      "search_errors",
        Arguments: map[string]any{"service": "shortener", "window": "1h", "extra": 1},
    })
    if err != nil {
        t.Fatalf("protocol error: %v", err) // лишний аргумент — не ошибка протокола
    }
    if !res.IsError {
        t.Fatal("undeclared argument must be refused")
    }
}
```

```text
=== RUN   TestSearchErrorsRejectsUndeclaredArgument
--- PASS: TestSearchErrorsRejectsUndeclaredArgument (0.00s)
```

Уровни проверок:

- **Логика инструментов** — обычные unit-тесты сервисного слоя без MCP: нормализация, лимиты, вычистка секретов.
- **Контракт MCP** — транспорт в памяти: схема, разделение ошибок, аннотации.
- **Проводной формат** — бинарник с JSON-строками в stdin, как в примерах выше. Ловит мусор в stdout и неправильное кадрирование.
- **Ручная проверка** — MCP Inspector (`npx @modelcontextprotocol/inspector`): браузерный клиент, который подключается к серверу, показывает инструменты и позволяет вызывать их руками. Режим `--cli` подходит для скриптов и CI.
- **Поведение модели** — отдельные оценки: вызывает ли модель инструменты в задуманном порядке. Протокольные тесты этого не проверяют; методика описана в [оценке качества](../../quality/01-evals.md).

---

## Разбор учебного сервера mcp-logs

`mcp-logs` из проекта sandbox_url_shortener — сервер расследования инцидентов по логам Elasticsearch и трассировкам Tempo. Проектирование его инструментов разобрано в [проектировании сервера](./04-server-design.md). Протокольный слой в нём написан вручную на ревизию `2024-11-05`.

Что сделано хорошо и стоит повторять:

- **Слои.** Транспорт MCP отделён от сервисного слоя. Протокол можно заменить на SDK, не трогая логику расследования.
- **Логи в stderr,** ошибки старта до создания логгера тоже в stderr.
- **Чтение через `bufio.Reader`** вместо `Scanner` с лимитом токена.
- **Чтение stdin в отдельной горутине.** Сигнал остановки не ждёт следующей строки от клиента.
- **Проверка уведомлений раньше метода.**
- **`isError` для ошибок выполнения** и JSON-RPC ошибки только для протокольных.
- **`DisallowUnknownFields`** при разборе аргументов: схема не проверка, и сервер отвергает незаявленные поля сам.
- **Аннотации `readOnlyHint`** на всех инструментах.

Что расходится со спецификацией:

| Проблема | Последствие | Исправление |
| --- | --- | --- |
| Объявлена версия `2024-11-05`, но отдаются аннотации из `2025-03-26` | клиент строгой версии может отбросить незнакомые поля | перейти на SDK или объявить версию, в которой поля существуют |
| Запросы обрабатываются последовательно в цикле чтения | отмена не доходит до выполняющегося запроса, `ping` не отвечается во время долгого поиска | горутина на запрос, карта отмен, мьютекс на запись, как в минимальном сервере выше |
| Контекст один на весь сервер | отменить можно только весь процесс, но не отдельный вызов | контекст на каждый запрос |
| Неизвестный инструмент возвращается как `isError` | спецификация требует ошибку протокола `-32602` | вернуть JSON-RPC ошибку |
| Результат только текстом с JSON внутри | коду клиента приходится парсить текст | добавить `structuredContent` и `outputSchema` |
| Нет `server/discover` и разбора `_meta` | клиенты `2026-07-28` не работают с сервером | SDK v1.8.0 закрывает это вместе с совместимостью со старыми клиентами |

Для обычного клиента ни один пункт не ломает работу. Самое заметное на практике — последовательная обработка: клиент по таймауту отменяет долгий поиск, а сервер продолжает нагружать Elasticsearch и отвечает, когда ответ уже не нужен.

---

## Типичные ошибки

### 1. Писать в stdout что-либо кроме протокола

`fmt.Println` для отладки или логгер по умолчанию ломают поток. Логгер создаётся с `os.Stderr`.

### 2. Обрабатывать запросы последовательно

Отмена и короткие запросы ждут длинный. Нужна горутина на запрос и мьютекс на запись.

### 3. Горутина на запрос без предела

Обратная крайность: клиент одним пакетом запросов создаёт тысячи параллельных поисков в хранилище. Параллельность ограничивается семафором.

### 4. Разбирать `id` в число

Строковый `id` потеряется или приведёт к ошибке разбора. `json.RawMessage` сохраняет исходное значение.

### 5. Писать протокол руками для рабочего сервиса

Каждая ревизия спецификации требует переписывать протокольный слой. SDK берёт это на себя и поддерживает обе эпохи клиентов.

### 6. Доверять выведенной схеме как проверке границ

Диапазон или формат в тексте описания поля не становится ограничением схемы. Границы значений проверяются в обработчике.

### 7. Не пробрасывать контекст в вызовы хранилища

Отмена работает, только если инструмент передаёт `ctx` в HTTP-клиент или драйвер базы. Иначе отменённый запрос продолжает выполняться в хранилище.

---

## Interview-ready answer

**1. Как устроен stdio-сервер MCP на Go?**

- Чтение — построчно из stdin через `bufio.Reader`, одно JSON-RPC сообщение на строку.
- Обработка — горутина на запрос со своим контекстом, карта `id → cancel` для отмены.
- Запись — `json.Encoder` в stdout под мьютексом; логи в stderr.
- Завершение — по EOF на stdin с ожиданием запросов в работе.

**2. Почему нельзя обрабатывать запросы последовательно?**

- Отмена — уведомление не читается, пока выполняется предыдущий запрос.
- Задержка — короткие запросы ждут длинный; в замере два вызова по 2 с заняли 4,2 с вместо 2,4 с.
- Ресурсы — отменённый клиентом поиск продолжает нагружать хранилище.

**3. Зачем SDK, если протокол простой?**

- Эволюция — ревизии меняют рукопожатие, транспорт и обратные запросы; SDK обновляется версией зависимости.
- Совместимость — SDK отвечает и старым клиентам с `initialize`, и новым с `_meta`.
- Схемы — выводятся из Go-структур и проверяются автоматически.
- HTTP и OAuth — готовые `StreamableHTTPHandler` и middleware проверки токена.

**4. Как отмена доходит до хранилища?**

- stdio — `notifications/cancelled` отменяет контекст запроса по `id`.
- HTTP — закрытие потока отменяет контекст HTTP-запроса и через него контекст обработчика.
- Хранилище — инструмент передаёт `ctx` в HTTP-клиент или драйвер, иначе отмена останавливается на сервере.

**5. Как тестировать MCP-сервер?**

- Логика — unit-тесты сервисного слоя без протокола.
- Контракт — транспорт в памяти `NewInMemoryTransports` с настоящими клиентом и сервером.
- Провод — бинарник с JSON-строками в stdin.
- Ручная проверка — MCP Inspector.
- Поведение модели — отдельные оценки на наборе сценариев.
