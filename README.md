# go-backend-handbook

Справочник по Go и backend-разработке: устройство языка и runtime, базы данных, брокеры, system design, эксплуатация и подготовка к senior-собеседованиям. Статьи написаны на русском, привычные индустрии термины оставлены на английском.

В репозитории две основные части:

- **[docs/](./docs/README.md)** — статьи: как устроен механизм, какие у него trade-offs, где он ломается и как коротко ответить о нём на интервью.
- **[topics/](#примеры-кода)** — запускаемые примеры на Go, разборы ловушек языка и алгоритмические задачи.

## С чего начать

| Цель | Куда идти |
| --- | --- |
| Понять, что здесь есть и в каком порядке читать | [Roadmap](./docs/00-roadmap/README.md) |
| Разобраться в языке и runtime | [Go core](./docs/01-go-core/README.md) |
| Подготовиться к system design | [System design](./docs/05-system-design/README.md) |
| Повторить вопросы и задачи перед собеседованием | [Interview practice](./docs/12-interview-practice/README.md) |
| Посмотреть на поведение кода | [Примеры кода](#примеры-кода) |

## Статьи

**Go**

- [01. Go core](./docs/01-go-core/README.md) — типы, интерфейсы, память, планировщик, конкурентность и профилирование
- [02. Стандартная библиотека и инструменты](./docs/02-go-stdlib-and-tools/README.md)
- [03. Библиотеки и экосистема](./docs/03-go-libraries-and-ecosystem/README.md) — сравнения по сценариям
- [15. Изменения между версиями Go](./docs/15-go-version-differences/README.md)

**Проектирование и данные**

- [04. Архитектура и паттерны](./docs/04-architecture-and-patterns/README.md)
- [05. System design](./docs/05-system-design/README.md) — паттерны надёжности, потоки запросов и разборы interview-кейсов
- [06. Базы данных](./docs/06-databases/README.md) — SQL, NoSQL, индексы, транзакции, масштабирование
- [07. Брокеры и стриминг](./docs/07-message-brokers-and-streaming/README.md)
- [08. Сети и API](./docs/08-networking-and-api/README.md)

**Качество и эксплуатация**

- [09. Тестирование](./docs/09-testing-and-quality/README.md)
- [10. DevOps и observability](./docs/10-devops-and-observability/README.md) — Docker, Kubernetes, CI/CD, логи, метрики, трейсы
- [11. Безопасность](./docs/11-security/README.md)

**Собеседования и практика**

- [12. Interview practice](./docs/12-interview-practice/README.md) — вопросы, задачи на код и разборы
- [13. Практические задания](./docs/13-hands-on-labs/README.md)
- [16. Алгоритмы и структуры данных](./docs/16-algorithms-and-data-structures/README.md)

**Отдельные направления**

- [17. LLM и AI](./docs/17-llm-and-ai-integration/README.md) — RAG, агенты, оценка качества
- [18. Blockchain и Web3](./docs/18-blockchain-and-web3/README.md)

## Примеры кода

- [01. Основы языка](./topics/01-language-basics/README.md) — slice, map, defer, интерфейсы, указатели, строки
- [02. Конкурентность](./topics/02-concurrency/README.md) — каналы, rate limiting, lock-free, worker pool
- [03. Runtime](./topics/03-runtime-and-internals/README.md) — atomic, выравнивание, typed `nil`, netpoll, трассировка
- [04. Хранилища и интеграции](./topics/04-storage-and-integrations/README.md) — Redis, MongoDB, сетевые примеры
- [05. Паттерны](./topics/05-patterns-and-system-design/README.md) — observer, outbox, WebSocket
- [06. Алгоритмы и задачи](./topics/06-algorithms-and-tasks/README.md) — LeetCode и короткие задачи с интервью
- [07. Песочница](./topics/07-mixed-sandbox/README.md) — старые разрозненные эксперименты
- [08. Подготовка к интервью](./topics/08-interview-prep/README.md)

В [pkg/](./pkg/README.md) лежат вспомогательные пакеты и бенчмарки.

## Как запускать

Нужен Go версии не ниже указанной в [go.mod](./go.mod). Команды выполняются из корня репозитория:

```bash
# примеры
go run ./topics/01-language-basics/examples/slices
go run ./topics/02-concurrency/examples/channels
go run ./topics/03-runtime-and-internals/examples/nil_interface

# тесты
go test ./topics/06-algorithms-and-tasks/leetcode/...

# бенчмарки
go test -run '^$' -bench . ./pkg/benchmarks
```

Варианты worker pool в `topics/02-concurrency/workerpool` — отдельные Go-модули, поэтому для них нужен флаг `-C`:

```bash
go -C topics/02-concurrency/workerpool/senior test ./cmd/workerpool
```

Запускать лучше отдельные примеры, а не `./...` целиком. Это учебный код: некоторые старые эксперименты не собираются, а часть примеров намеренно показывает ошибку. Например, тест в `code_examples/goleak` падает, потому что находит утечку горутины.

## Как добавлять материалы

- **Статья** — в подходящий раздел `docs/`, со ссылкой из его README. Требования к тексту описаны в [STYLE_GUIDE.md](./docs/STYLE_GUIDE.md), правила размещения и проверки — в [AGENTS.md](./AGENTS.md).
- **Пример кода** — в тематическую папку `topics/`, а не в песочницу. В начале файла стоит описать, что он показывает, а рядом с неочевидным выводом — указать ожидаемый результат и причину. Намеренную панику нужно отметить комментарием.
