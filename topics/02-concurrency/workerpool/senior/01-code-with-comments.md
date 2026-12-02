# Worker pool с динамическим количеством воркеров: код с комментариями

## Содержание

- [Как читать](#как-читать)
- [Настройки пула](#настройки-пула)
- [Ошибки](#ошибки)
- [Реализация пула](#реализация-пула)
- [Пример использования](#пример-использования)
- [Нюансы существующей реализации](#нюансы-существующей-реализации)
- [Interview-ready answer](#interview-ready-answer)

## Как читать

Это полная копия существующих `config.go`, `errors.go` и `pool.go` с уточнёнными
и добавленными комментариями. Исполняемые выражения сохранены. Пример `main.go`
ниже написан отдельно для этой заметки. Все четыре блока можно сохранить в
одноимённые файлы в отдельной папке; `main.go` заменяет демонстрацию из репозитория.

Начни с `Resize`, затем прочитай `worker`: первый отправляет команды, второй
их принимает между задачами. После этого посмотри `Submit` и `Shutdown`, чтобы
понять жизненный цикл пула. Пул меняет число воркеров только по явному вызову
`Resize(n)`; решения об увеличении и уменьшении принимает вызывающий код.

Исходники: [config.go](./cmd/workerpool/config.go),
[errors.go](./cmd/workerpool/errors.go), [pool.go](./cmd/workerpool/pool.go).
Общий разбор: [README](./README.md).

## Настройки пула

Сохрани как `config.go`.

```go
package main

// OnFullPolicy задаёт поведение Submit при полной очереди.
//
// Zero-value (OnFullBlock) сохраняет поведение middle-версии: Submit
// блокируется до освобождения слота, ctx-отмены или Shutdown.
type OnFullPolicy int

const (
	// OnFullBlock - ждать слот в очереди (дефолт; поведение middle).
	OnFullBlock OnFullPolicy = iota
	// OnFullFailFast - вернуть ErrQueueFull сразу, без ожидания.
	OnFullFailFast
	// OnFullDropNewest - молча дропнуть задачу + инкрементить DroppedTasks.
	OnFullDropNewest
)

// Config задаёт параметры пула. Валидируется в New.
type Config struct {
	Workers   int          // Начальное число одновременно работающих горутин.
	QueueSize int          // Вместимость очереди; 0 — передача напрямую свободному воркеру.
	ErrBuf    int          // Вместимость отдельного канала ошибок; это не очередь задач.
	OnFull    OnFullPolicy // Что делать, если задачу сейчас нельзя передать в tasks.
}

func (c Config) validate() {
	if c.Workers <= 0 {
		panic("workerpool: Workers должен быть > 0")
	}
	if c.QueueSize < 0 {
		panic("workerpool: QueueSize должен быть >= 0")
	}
	if c.ErrBuf < 0 {
		panic("workerpool: ErrBuf должен быть >= 0")
	}
	if c.OnFull < OnFullBlock || c.OnFull > OnFullDropNewest {
		panic("workerpool: неизвестная OnFullPolicy")
	}
}
```

## Ошибки

Сохрани как `errors.go`.

```go
package main

import (
	"errors"
	"fmt"
)

var (
	ErrPoolClosed        = errors.New("workerpool: пул останавливается")
	ErrAlreadyShutdown   = errors.New("workerpool: shutdown уже был вызван")
	ErrNilTask           = errors.New("workerpool: пустая функция задачи")
	ErrQueueFull         = errors.New("workerpool: очередь заполнена")
	ErrResizeNonPositive = errors.New("workerpool: Resize требует n > 0")
)

// PanicError - паника задачи, восстановленная воркером. Доходит до
// потребителя через Errors(); извлекается через errors.As(err, &pe).
type PanicError struct {
	Recovered any
	Stack     []byte
}

func (e *PanicError) Error() string {
	return fmt.Sprintf("workerpool: паника в задаче: %v", e.Recovered)
}
```

## Реализация пула

Сохрани как `pool.go`.

```go
// Учебная реализация worker pool с динамическим числом воркеров.
// Комментарии объясняют существующий код; ограничения приведены после него.
package main

import (
	"context"
	"fmt"
	"runtime/debug"
	"sync"
	"sync/atomic"
)

// Pool - worker pool с graceful shutdown, panic recovery, per-task context,
// неблокирующим возвратом ошибок, выбираемым backpressure (Config.OnFull)
// и динамическим resize'ом числа воркеров (Resize).
type Pool struct {
	cfg Config
	// Отправители кладут задачи в tasks, воркеры забирают их из общего канала.
	// Число воркеров и вместимость очереди — разные ограничения.
	tasks   chan task
	errs    chan error
	stop    chan struct{} // закрывается в начале Shutdown
	done    chan struct{} // закрывается на force-stop
	quitOne chan struct{} // shrink в Resize: K send'ов = K воркеров выйдут (close нельзя - broadcast)

	// wg отслеживает завершение горутин, once допускает только один Shutdown.
	wg            sync.WaitGroup
	once          sync.Once
	droppedErrors atomic.Uint64

	droppedTasks   atomic.Uint64
	workersRunning atomic.Int64 // Учёт для Resize; после Shutdown это не число живых горутин.
	nextWorkerID   atomic.Int64 // Выдаёт каждому воркеру уникальный ID внутри этого пула.
	resizeMu       sync.Mutex   // Сериализует всю операцию Resize, а не отдельные Load/Add.
}

// Отдельный тип ключа предотвращает случайное совпадение со строковыми
// ключами других компонентов. WorkerID получает значение из контекста задачи.
type workerIDKey struct{}

// WorkerID достаёт worker_id из ctx внутри задачи.
// Полезно для structured-логов: slog.Info("...", "worker_id", id).
func WorkerID(ctx context.Context) (int64, bool) {
	v, ok := ctx.Value(workerIDKey{}).(int64)
	return v, ok
}

type task struct {
	ctx context.Context //nolint:containedctx // ctx живёт ровно одну задачу, как у http.Request.ctx
	fn  func(ctx context.Context) error
}

// New валидирует cfg и стартует cfg.Workers горутин.
// Паника на невалидном cfg - программерская ошибка.
func New(cfg Config) *Pool {
	cfg.validate()

	p := &Pool{
		cfg:     cfg,
		tasks:   make(chan task, cfg.QueueSize),
		errs:    make(chan error, cfg.ErrBuf),
		stop:    make(chan struct{}),
		done:    make(chan struct{}),
		quitOne: make(chan struct{}),
	}

	// Сначала резервируем число воркеров и регистрируем их в WaitGroup,
	// затем запускаем горутины. После возврата New они могут ещё не получить CPU.
	// Счётчик хранит число зарегистрированных для работы воркеров.
	p.wg.Add(cfg.Workers)
	p.workersRunning.Add(int64(cfg.Workers))
	for range cfg.Workers {
		go p.worker()
	}
	return p
}

// Submit отправляет задачу в очередь.
//
// Поведение при полной очереди определяется Config.OnFull:
//   - OnFullBlock      - блокирует до слота / ctx.Done() / Shutdown (default);
//   - OnFullFailFast   - вернуть ErrQueueFull сразу, без ожидания;
//   - OnFullDropNewest - молча дропнуть, инкрементить DroppedTasks, вернуть nil.
//
// Возвращает:
//   - nil           - задача принята (либо тихо дропнута при OnFullDropNewest);
//   - ctx.Err()     - ctx отменён до того, как задача попала в очередь;
//   - ErrPoolClosed - Shutdown уже вызван;
//   - ErrNilTask    - fn == nil;
//   - ErrQueueFull  - OnFullFailFast и очередь полная.
func (p *Pool) Submit(ctx context.Context, fn func(ctx context.Context) error) error {
	if fn == nil {
		return ErrNilTask
	}

	// Быстрая проверка перед попыткой отправить задачу.
	// Она не атомарна с последующей отправкой: Shutdown может начаться между ними.
	select {
	case <-p.stop:
		return ErrPoolClosed
	case <-ctx.Done():
		return ctx.Err()
	default:
	}

	t := task{ctx: ctx, fn: fn}

	switch p.cfg.OnFull {
	case OnFullFailFast:
		// default выполняется, если отправить задачу прямо сейчас нельзя.
		// Для QueueSize == 0 это означает, что сейчас нет готового получателя.
		select {
		case p.tasks <- t:
			return nil
		default:
			return ErrQueueFull
		}

	case OnFullDropNewest:
		// Отказ от ожидания ценой потери новой задачи.
		// nil здесь не доказывает, что задача принята: надо учитывать DroppedTasks.
		select {
		case p.tasks <- t:
			return nil
		default:
			p.droppedTasks.Add(1)
			return nil
		}
	}

	// OnFullBlock (default) - ждём слот / ctx / stop.
	select {
	case p.tasks <- t:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	case <-p.stop:
		return ErrPoolClosed
	}
}

// Resize меняет число воркеров. Синхронный, под resizeMu.
//
// Возвращает (учётное число воркеров после изменения, ошибка):
//   - (n, nil)                  - изменение применено;
//   - (current, ErrPoolClosed)  - Shutdown уже был вызван (или пошёл во время Resize);
//   - (0, ErrResizeNonPositive) - n <= 0.
//
// При уменьшении пула лишние воркеры получают сигнал между задачами.
// Resize ждёт приёма каждого сигнала: занятой воркер сначала закончит задачу.
// После приёма сигнала воркер больше не берёт задачи, но его defer wg.Done()
// может ещё не выполниться к моменту возврата Resize.
// Какой воркер выйдет, заранее не задаётся. select не даёт quitOne приоритета:
// если tasks тоже готов, воркер может взять ещё задачу перед сигналом.
func (p *Pool) Resize(n int) (int, error) {
	if n <= 0 {
		return 0, ErrResizeNonPositive
	}

	p.resizeMu.Lock()
	defer p.resizeMu.Unlock()

	select {
	case <-p.stop:
		return int(p.workersRunning.Load()), ErrPoolClosed
	default:
	}

	// Например: было 2, нужно 8 — delta = 6, запускаем ещё 6 воркеров.
	// Было 8, нужно 3 — delta = -5, передаём 5 сигналов остановки.
	current := int(p.workersRunning.Load())
	delta := n - current

	if delta == 0 {
		return current, nil
	}

	if delta > 0 {
		// Добавляем только недостающее число, используя прежний канал tasks.
		// Вместимость очереди при Resize не меняется.
		p.wg.Add(delta)
		p.workersRunning.Add(int64(delta))
		for range delta {
			go p.worker()
		}
		return n, nil
	}

	// На каждый лишний воркер — одна отправка в НЕбуферизованный quitOne.
	// Одна отправка достаётся одному получателю. close(quitOne) разбудил бы всех.
	// После приёма сигнала сразу уменьшаем учётное число под resizeMu:
	// следующий Resize увидит уже применённое изменение, не ожидая defer воркера.
	// При Shutdown прерываем ожидание сигнала, иначе получатели могут уже уйти.
	// Отдельного ctx у Resize нет: без Shutdown он может ждать занятого воркера.
	sent := 0
	for sent < -delta {
		select {
		case p.quitOne <- struct{}{}:
			p.workersRunning.Add(-1)
			sent++
		case <-p.stop:
			return int(p.workersRunning.Load()), ErrPoolClosed
		}
	}
	return n, nil
}

// Shutdown просит воркеров дочитать очередь, затем ждёт их завершения.
// По отмене ctx закрывает done: воркеры получают просьбу выйти между задачами.
// Выполняемую fn это не прерывает; после close(done) метод всё равно ждёт wg.
//
// Возвращает:
//   - nil                 - завершение воркеров выбрано в select;
//   - обёрнутый ctx.Err() - выбрана отмена ctx, затем дождались воркеров;
//   - ErrAlreadyShutdown  - повторный вызов.
func (p *Pool) Shutdown(ctx context.Context) error {
	called := false
	p.once.Do(func() {
		called = true
		close(p.stop)
	})
	if !called {
		return ErrAlreadyShutdown
	}

	// Ожидание вынесено в горутину, чтобы select мог заметить отмену ctx.
	// stop и tasks не закрываются вместе: tasks остаётся открытым каналом.
	drained := make(chan struct{})
	go func() {
		p.wg.Wait()
		close(drained)
	}()

	select {
	case <-drained:
		return nil
	case <-ctx.Done():
		close(p.done)
		// Это ожидание не ограничено дедлайном. Если fn зависла и не возвращается,
		// Shutdown тоже не вернётся: Go не позволяет принудительно убить горутину.
		<-drained
		return fmt.Errorf("workerpool: дедлайн на drain истёк: %w", ctx.Err())
	}
}

// Errors возвращает канал ошибок задач и восстановленных паник (*PanicError).
// В этой реализации канал не закрывается даже после завершения воркеров.
// Поэтому потребитель должен иметь свой способ остановки, а не только range.
func (p *Pool) Errors() <-chan error {
	return p.errs
}

// DroppedErrors - счётчик ошибок, не вместившихся в Errors().
func (p *Pool) DroppedErrors() uint64 {
	return p.droppedErrors.Load()
}

// DroppedTasks - счётчик задач, дропнутых стратегией OnFullDropNewest.
// Этот счётчик нужен, потому что DropNewest возвращает nil даже при потере задачи.
func (p *Pool) DroppedTasks() uint64 {
	return p.droppedTasks.Load()
}

func (p *Pool) worker() {
	// Счётчик для Resize обновляет сам Resize. Здесь уменьшается только wg.
	// Иначе один и тот же выход при shrink мог бы учитываться дважды.
	// Выход через stop/done не меняет workersRunning: после Shutdown
	// его нельзя использовать как метрику реально оставшихся горутин.
	wid := p.nextWorkerID.Add(1)
	defer p.wg.Done()
	for {
		select {
		case <-p.done:
			return
		case <-p.quitOne:
			// Приём сигнала происходит только между вызовами runTask.
			return
		case t := <-p.tasks:
			p.runTask(t, wid)
		case <-p.stop:
			p.drainAndExit(wid)
			return
		}
	}
}

func (p *Pool) drainAndExit(wid int64) {
	// Разбираем то, что можно получить сейчас. default завершает воркера,
	// если очередь пуста; новых поступлений эта ветка не ждёт.
	for {
		select {
		case <-p.done:
			return
		case t := <-p.tasks:
			p.runTask(t, wid)
		default:
			return
		}
	}
}

// runTask - отдельная функция, чтобы defer recover
// срабатывал на каждой задаче, а не один раз на всю жизнь воркера.
func (p *Pool) runTask(t task, wid int64) {
	defer func() {
		if r := recover(); r != nil {
			p.sendErr(&PanicError{Recovered: r, Stack: debug.Stack()})
		}
	}()

	if err := t.ctx.Err(); err != nil {
		p.sendErr(fmt.Errorf("workerpool: ctx задачи отменён до запуска: %w", err))
		return
	}

	// В fn передаётся контекст самой задачи, дополненный ID воркера.
	// Он не связан с ctx, переданным в Shutdown. Задача сама должна проверять ctx.
	ctx := context.WithValue(t.ctx, workerIDKey{}, wid)
	if err := t.fn(ctx); err != nil {
		p.sendErr(err)
	}
}

func (p *Pool) sendErr(err error) {
	// Медленный потребитель ошибок не должен блокировать обработку задач.
	// При полном errs теряется сообщение, но растёт счётчик droppedErrors.
	select {
	case p.errs <- err:
	default:
		p.droppedErrors.Add(1)
	}
}
```

## Пример использования

Сохрани как `main.go`. Порядок сообщений и распределение задач между воркерами
не фиксированы: число воркеров ограничивает параллелизм, но не гарантирует,
что все горутины одновременно начнут выполнять задачи.

```go
package main

import (
	"context"
	"fmt"
	"log"
)

func main() {
	p := New(Config{Workers: 2, QueueSize: 32, ErrBuf: 8})

	// Увеличиваем пул: добавятся 6 воркеров к имеющимся 2.
	if count, err := p.Resize(8); err != nil {
		log.Fatal(err)
	} else {
		fmt.Println("Воркеров для работы:", count)
	}

	for i := range 9 {
		err := p.Submit(context.Background(), func(ctx context.Context) error {
			// Получаем ID воркера, на котором выполняется эта задача.
			id, ok := WorkerID(ctx)
			if !ok {
				return fmt.Errorf("задача %d: отсутствует ID воркера", i)
			}
			fmt.Printf("Задача %d, воркер %d\n", i, id)
			return nil
		})
		if err != nil {
			log.Fatal(err)
		}
	}

	// После постановки задач просим убрать 5 из 8 воркеров.
	// Какие задачи уже успели выполниться, зависит от планировщика.
	if count, err := p.Resize(3); err != nil {
		log.Fatal(err)
	} else {
		fmt.Println("Воркеров для работы:", count)
	}

	// Для коротких задач этого примера ждём завершения без дедлайна.
	if err := p.Shutdown(context.Background()); err != nil {
		log.Fatal(err)
	}

	// Все воркеры уже завершены: забираем оставшиеся сообщения из errs.
	// range не подходит — Shutdown не закрывает этот канал.
	for {
		select {
		case err := <-p.Errors():
			log.Print(err)
		default:
			fmt.Println("Потерянных ошибок:", p.DroppedErrors())
			return
		}
	}
}
```

## Нюансы существующей реализации

- **Уменьшение пула может ждать долго.** При `Resize(3)` из 8 воркеров нужны
  5 приёмов сигнала `quitOne`. Воркеры получают их между задачами. В `select`
  нет приоритета команды остановки перед готовой задачей, а отдельного
  контекста или таймаута у `Resize` нет. `Shutdown` прерывает ожидание сигнала.
- **`workersRunning` — учёт для изменения размера.** После успешного уменьшения
  выбывающие воркеры больше не берут задачи, но могут ещё завершать свой выход.
  После `Shutdown` счётчик не обнуляется. Для метрики живых горутин нужен
  отдельный учёт их фактического старта и выхода.
- **Дедлайн `Shutdown` не ограничивает время возврата.** Закрытие `done`
  не прерывает функцию задачи и не отменяет её контекст. Метод затем ждёт
  завершения воркеров. Если задача зависла, зависнет и остановка; если в `select`
  одновременно готовы `done` и `tasks`, воркер может выбрать задачу.
- **Приём задач и остановка не синхронизированы как одна операция.** `Submit`
  проверяет `stop`, затем отдельно отправляет в очередь. При одновременном
  `Shutdown` возможна отправка после начала остановки, вплоть до принятой
  задачи без оставшегося получателя. Для гарантии «каждая принятая задача
  обработана» нужен общий протокол закрытия приёма и учёт отправителей.
- **Рост пула и остановка тоже требуют согласования.** `resizeMu` защищает
  только вызовы `Resize`; `Shutdown` его не берёт. Между проверкой `stop` и
  `wg.Add` может начаться остановка, а текущие воркеры — завершиться. Если
  `wg.Wait` уже завершился, новые воркеры зарегистрируются слишком поздно.
  Для строгой гарантии завершения всех воркеров регистрацию новых горутин
  и переход к остановке нужно согласовать через общее состояние и блокировку.
- **Ошибки возвращаются отдельно от `Submit`.** Успешный `Submit` означает
  передачу в очередь, а не успешное выполнение. При `DropNewest` он может
  означать и потерю задачи. Канал `Errors` не закрывается; сообщения в нём
  тоже могут теряться, что отражает `DroppedErrors`.

Это особенности прочитанного исходника, а не исправления в нём. Код в заметке
показывает его поведение; дополнительные гарантии потребуют изменения реализации.

## Interview-ready answer

Число воркеров меняю явным `Resize(n)`: при росте регистрирую и запускаю
недостающие горутины, при уменьшении передаю по одному сигналу через общий
небуферизованный канал. Воркер принимает сигнал между задачами и выходит.
Операцию «прочитать размер → вычислить разницу → применить» защищаю mutex:
atomic-счётчик сам по себе не защищает эту последовательность. Текущие задачи
при уменьшении не прерываются. Отдельно согласовываю изменение размера,
приём задач и остановку, иначе теряются гарантии жизненного цикла.
