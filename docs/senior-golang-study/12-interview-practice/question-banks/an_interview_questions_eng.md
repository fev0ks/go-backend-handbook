# Interview questions on Go, design patterns, databases, hardware, and security

## Contents

- [Go types, memory, and OOP](#go-types-memory-and-oop)
- [Go interfaces, slices, and strings](#go-interfaces-slices-and-strings)
- [Go channels and generics](#go-channels-and-generics)
- [Go concurrency and context](#go-concurrency-and-context)
- [Go garbage collection, allocations, and data races](#go-garbage-collection-allocations-and-data-races)
- [Go profiling](#go-profiling)
- [Design patterns](#design-patterns)
- [Algorithms and coding problems](#algorithms-and-coding-problems)
- [Databases](#databases)
- [Message brokers](#message-brokers)
- [Hardware](#hardware)
- [System administration](#system-administration)
- [Security](#security)

This interview covers the backend stack, from the Go language and runtime through design patterns, algorithms, databases, brokers, server hardware, Linux administration, and security fundamentals. The answers are phrased for a technical interview. Links point to further reading in `docs/senior-golang-study/`.

Some original questions have misleading premises. They describe arrays as immutable, suggest that `make` creates an object with default values, or characterize goroutine scheduling simply as preemptive multitasking. The answers examine these distinctions so you can explain them in an interview.

---

## Go types, memory, and OOP

**Which types need memory allocated before use? What allocation options does Go provide?**

- The underlying question is which types are ready to use in their zero state.
- Maps and channels need initialization for ordinary writes and communication. Slices can also be initialized with `make`.
  - Reading a nil map returns the zero value for the element type. Writing to it panics with `assignment to entry in nil map`.
  - Sending to or receiving from a nil channel blocks forever. Closing a nil channel panics.
  - A nil slice supports `len`, `cap`, `range`, and even `append`, which can allocate its own backing array. Use `make` to preallocate capacity.
- An array such as `[N]T` is a fixed-size value. Its storage is part of the variable itself, for example on a stack or inside a struct. It needs no separate initialization.
- Primitive values and many structs are usable immediately. Examples include `var t time.Time`, `var b bytes.Buffer`, and `var mu sync.Mutex`.
- Common allocation and initialization forms

| Form | Result | Use |
| --- | --- | --- |
| `var x T` | A value of type `T` | Zero value. The compiler chooses stack or heap placement. |
| `new(T)` | `*T` | Pointer to a zero-initialized value. |
| `make(T, …)` | A value of type `T` | Initializes a slice, map, or channel. Only slices take both length and capacity. |
| `T{...}` and `&T{...}` | A value or a pointer | Composite literal with the specified fields or elements. |

- Saying that `make` “creates an object with default values” misses its purpose. It sets up the runtime representation of a map or channel, or prepares a slice with backing storage. Slice elements start at zero. A new map starts empty, with no keys.
- `new(map[string]int)` produces a pointer to a nil map. Writing an entry still panics. `new(int)` is convenient for a pointer to an integer, while `&T{}` is idiomatic for a struct.
- The compiler's escape analysis determines placement. Calling `new` does not by itself imply a heap allocation.
- See [01-primitive-types-and-zero-values.md](../../01-go-core/01-primitive-types-and-zero-values.md).

**Stack and heap. How does the compiler decide where an object goes?**

- Each goroutine has its own stack. In the standard runtime it typically starts at about 2 KiB. When more room is needed, the runtime can allocate a larger segment, usually doubling its size, copy the stack, and adjust pointers.
- Stack allocation is cheap. It usually requires moving a stack pointer, and returning from the function releases the frame. The collector scans stack roots, but individual stack values need no separate reclamation.
- The heap is shared and garbage-collected. Heap allocations therefore add work for the collector.
- At compile time, escape analysis checks whether a value can outlive its frame. If the compiler cannot establish a safe stack lifetime, it can place the value on the heap.
- Common reasons a value can escape include
  - returning a pointer to a local variable;
  - boxing a value in an interface, for example when passing it to `fmt.Println(x)`;
  - capturing a variable in a closure that runs in another goroutine;
  - sending a pointer through a channel or storing it in a global data structure;
  - allocating a very large object or one whose size is unknown at compile time, such as `make([]byte, n)` with variable `n`.
- Taking an address alone does not force an escape. In `p := &local; *p = 5`, the value can stay on the stack if `p` stays within the function.
- To inspect the decision, run `go build -gcflags='-m -m' ./...`. Use `go test -bench . -benchmem` to measure allocations per operation.
- See [memory-internals/01-stack-and-heap.md](../../01-go-core/memory-internals/01-stack-and-heap.md) and [memory-internals/03-escape-analysis.md](../../01-go-core/memory-internals/03-escape-analysis.md).

**How do you use object-oriented design in Go? Does Go support inheritance?**

- Encapsulation follows naming and package boundaries. `Name` is exported and `name` is unexported. Any code in the same package can access an unexported field, including code in another file or on another type.
- Interfaces provide polymorphism through implicit implementation. A type satisfies a basic interface when its method set contains the required methods, without declaring an implementation relationship.
- Go has embedding in place of class inheritance. Embedding promotes fields and methods to the outer type through composition and does not establish a subtype relationship.
- Embedding has no virtual dispatch back to the outer type. A method on the embedded type calls methods on its own receiver.

```go
type Base struct{}

func (Base) Name() string  { return "base" }
func (b Base) Hello() string { return "hello, " + b.Name() }

type Child struct{ Base }

func (Child) Name() string { return "child" }

func main() {
    fmt.Println(Child{}.Hello()) // prints "hello, base"
}
```

- `Child` is not a subtype of `Base`. Inside `Hello`, the receiver is a `Base` and has no knowledge of `Child`. A model with virtual method dispatch could instead produce `hello, child`.
- To make that behavior configurable, express the varying operation as an interface and pass the implementation explicitly. This describes what the value can do.
- Go has no classes, constructor syntax, method overloading, or general-purpose `super`. Functions named `NewX` conventionally serve as constructors.
- Interview answer — Go supports object-oriented design without a class hierarchy. Compose behavior from smaller types and describe the abstraction with an interface at the point of use.
- See [03-interfaces-method-sets-and-nil.md](../../01-go-core/03-interfaces-method-sets-and-nil.md) and [go-code-patterns/01-dependencies-and-composition.md](../../04-architecture-and-patterns/patterns/go-code-patterns/01-dependencies-and-composition.md).

---

## Go interfaces, slices, and strings

**What are interfaces for, and how do you use them?**

- Interfaces let code depend on behavior without knowing the concrete type. This decouples layers and makes it possible to substitute an implementation in tests.
- In the standard runtime an interface occupies two words. A nonempty interface holds a method-table pointer and a data pointer, often written `{tab *itab, data unsafe.Pointer}`. An empty interface holds a type and data. The `itab` describes the methods for a particular interface and concrete type.
- An interface equals nil only when both its type and data are absent. Storing a typed nil pointer gives the interface a dynamic type, as this example shows.

```go
var p *MyError = nil
var err error = p
fmt.Println(err == nil) // false: the interface has a type and holds a nil pointer
```

- Inspect a dynamic type using a type assertion such as `v, ok := x.(*Foo)`, or a type switch for several cases. A failed assertion returns false in the two-result form and panics in the single-result form.
- Reflection supports dynamic operations for serialization, ORMs, and validation. It gives up some compile-time checks, can allocate, and is often slower than statically typed code.
- Declare interfaces where the behavior is consumed. A one- or two-method interface usually expresses that need better than an interface covering an entire service.
- If there is one implementation and no need for substitution, an interface can add indirection and sometimes a boxing allocation.
- See [03-interfaces-method-sets-and-nil.md](../../01-go-core/03-interfaces-method-sets-and-nil.md).

**How are arrays, slices, and strings represented and passed?**

- An array `[N]T` is a value. Its length is part of its type, so `[3]int` and `[4]int` are distinct types. Passing a 1,000-element array by value has the semantics of copying all 1,000 elements.
- Arrays are mutable. `a[0] = 1` works. A function receiving an array by value changes its own copy, so the caller does not see the assignment.
- A slice header holds a pointer to the backing array, a length, and a capacity. On a 64-bit platform it takes 24 bytes.

```text
s := make([]int, 3, 5)

slice header           backing array
{ptr, len=3, cap=5} -> [0][0][0][ ][ ]
                        ^len=3     ^cap=5
```

- Passing a slice by value copies the header. Both headers still point at the same array, so assigning `s[0] = 1` inside the function is visible to the caller. What happens on append depends on capacity.
- Appending one element has two cases.
  - With spare capacity, the write goes into the existing array. Other slices sharing it can observe the new value if their bounds include that position.
  - When capacity runs out, Go allocates a new array, copies the elements, and returns a new header. Existing slices still refer to the old array.
- Assign the result, as in `s = append(s, x)`, to keep the new length and any new backing array.
- A string has a `{ptr, len}` header (16 bytes on a 64-bit platform) and immutable contents. `len(s)` counts bytes. Ranging over a string decodes UTF-8 runes.
- Conversions such as `[]byte(s)` and `string(b)` generally copy the data to preserve string immutability. The compiler can elide copies in specific contexts, including comparisons, iteration, and map lookups.
- Build a string incrementally with `strings.Builder`. Repeated concatenation in a loop copies the growing prefix and can take quadratic time.
- See [04-slices.md](../../01-go-core/04-slices.md) and [07-strings.md](../../01-go-core/07-strings.md).

---

## Go channels and generics

**How are channels implemented, and what kinds are there?**

- A channel is a typed queue with built-in synchronization. Its runtime structure, `hchan`, contains a ring buffer, counters, a lock, queues of waiting senders and receivers, and a closed flag.

```text
hchan
├── buf      ring buffer for buffered channels
├── sendx    write index
├── recvx    read index
├── sendq    goroutines waiting to send
├── recvq    goroutines waiting to receive
├── lock     mutex protecting the structure
└── closed   closed flag
```

- An unbuffered channel is a rendezvous. A send waits for a matching receive. A successful handoff tells the sender that a receiver participated, which is a synchronization guarantee in its own right.
- A buffered channel decouples sender and receiver while it has space. On an open buffered channel, a sender waits when the buffer is full and no receiver takes a value. A receiver waits when there is no value or sender.
- If a receiver is already waiting in `recvq`, the runtime can copy the value directly to it and bypass the buffer.
- Channel operations by state

| Operation | Nil channel | Open buffered channel with data | Open buffered channel, empty | Closed channel |
| --- | --- | --- | --- | --- |
| Receive | Blocks forever | Receives a value | Waits for a sender | Drains buffered values, then returns the zero value and `ok == false` |
| Send | Blocks forever | Sends or waits for space | Sends | Panics with `send on closed channel` |
| `close` | Panics | Closes | Closes | Panics with `close of closed channel` |

- Sending to a closed channel panics. The sending side owns closure because a receiver generally cannot know whether anyone still intends to send.
- Receiving from a closed channel drains its buffer, then immediately returns the element type's zero value. Closing a signal channel with `close(done)` can therefore wake all waiting receivers.
- Use a `select` with a `default` case for a nonblocking operation.

```go
select {
case v := <-ch:
    handle(v)
default:
    // Nothing is ready. Continue without waiting.
}
```

- In `v, ok := <-ch`, a false `ok` means the channel is closed and drained. There is no separate general-purpose closed-state query. Its result could already be stale when you use it.
- `len` on a directional channel such as `chan<- T` or `<-chan T` still reports the number of buffered elements at that instant. `cap` reports the buffer capacity. Both are zero for an unbuffered channel.
- A concurrent send or receive can immediately invalidate a `len(ch)` observation. It can inform metrics or logs, but cannot tell you whether a subsequent operation will block.
- See [concurrency-and-performance/02-goroutines-and-channels.md](../../01-go-core/concurrency-and-performance/02-goroutines-and-channels.md).

**What are generics, and how does Go implement them?**

- Go 1.18 introduced type parameters for functions and types, with constraints on the types callers can supply.

```go
func MapSlice[T, R any](in []T, f func(T) R) []R {
    out := make([]R, 0, len(in))
    for _, v := range in {
        out = append(out, f(v))
    }
    return out
}
```

- A constraint is an interface describing a set of types and possibly required methods. Examples include `any`, `comparable`, `constraints.Ordered`, and unions such as `int | float64`. The term `~int` includes any type whose underlying type is `int`.
- The standard compiler uses GC shape stenciling. It generates code for groups of types with the same relevant representation, with pointer types sharing an instantiation, and passes a dictionary containing concrete type information.
- Generic code is not inherently faster than interface-based code. Pointer operations may still go through a dictionary. Value types can benefit when generics avoid interface boxing.
- Go does not provide method-specific type parameters, specialization of a function body for a particular type, or slice covariance. A `[]Dog` cannot be passed as a `[]Animal`.
- Before generics, common options were `interface{}` with runtime assertions, code generation using `go:generate`, or duplicating a function for each type.
- Use generics for containers and data algorithms, such as those in `slices` and `maps`, or for pools and caches. For a contract about behavior, an interface is often the clearer choice.
- See [06-generics.md](../../01-go-core/06-generics.md).

---

## Go concurrency and context

**What is a goroutine? How many can you have, and how does that relate to CPU count?**

- A goroutine is a function executing concurrently with other work. Start one with `go f()`. The runtime maintains its stack and scheduling state independently of any particular OS thread.
- A typical starting stack is about 2 KiB, compared with an OS thread's often much larger stack reservation (roughly 1–8 MiB). Creation can take hundreds of nanoseconds without a kernel call, depending on the workload and machine.
- In the G-M-P model the runtime schedules goroutines (G) on OS threads (M) using logical processors (P). `GOMAXPROCS` determines the number of Ps.
- Goroutines yield at scheduling points, for example when blocking on a channel, lock, or system call. Since Go 1.14 the runtime can also preempt running Go code asynchronously, including a tight loop without function calls. About 10 ms is a scheduling heuristic, not a guaranteed time slice.
- Available memory is a practical limit. A million goroutines with 2 KiB stacks need roughly 2 GB for the stacks alone. Hundreds of thousands may be feasible when each holds little additional state, such as buffers or connections.
- Goroutine count is independent of CPU count. At most `GOMAXPROCS` goroutines execute Go code simultaneously. Others can be runnable or waiting.
  - For CPU-bound work, adding workers beyond that limit often adds scheduling overhead with little gain.
  - For I/O-bound work, thousands of goroutines can wait for network I/O without occupying a P.
- The default accounts for available CPUs. Starting with Go 1.25 on Linux, container-aware defaults also account for cgroup CPU bandwidth limits.
- Limit concurrency to protect database connections, API quotas, and buffer memory. A worker pool or `errgroup.SetLimit` can enforce that budget.
- See [runtime-scheduler/01-scheduler-and-preemption.md](../../01-go-core/runtime-scheduler/01-scheduler-and-preemption.md).

**What does the `runtime` package provide?**

- Runtime observations
  - `runtime.NumGoroutine()` returns the current goroutine count. A rising trend is an inexpensive early sign of a leak.
  - `runtime.NumCPU()` reports the logical CPUs available to the process at startup.
  - `runtime.GOMAXPROCS(n)` queries or sets the number of logical processors used to run Go code.
  - `runtime.ReadMemStats(&m)` reads heap and GC statistics. Collecting this snapshot involves a stop-the-world pause, so keep it off hot paths.
- Execution controls include `runtime.GC()` to force collection (rarely needed in production), `runtime.Gosched()` to yield, and `runtime.SetFinalizer` to register a finalizer. Finalization is unsuitable for timely release of external resources.
- For execution tracing use `runtime/trace` with `trace.Start(w)` and `trace.Stop()`, or request `/debug/pprof/trace?seconds=5` from `net/http/pprof`. Analyze the result with `go tool trace` instead of calling the low-level runtime tracing functions yourself.
- Traces expose scheduling, GC pauses, synchronization waits, and network blocking that a CPU profile cannot show directly.
- Documentation — [pkg.go.dev/runtime](https://pkg.go.dev/runtime).
- See [profiling/05-execution-tracer.md](../../01-go-core/profiling/05-execution-tracer.md).

**How do goroutines communicate?**

- Channels carry data and can transfer ownership when the sender agrees to stop accessing the value after sending it. This is the idea behind “share memory by communicating.”
- Shared memory can be protected by `sync.Mutex`, `sync.RWMutex`, `sync/atomic`, or `sync.Once`. These may cost less than channel coordination for counters, flags, and caches.
- Choose a channel for a stream of values or a change of ownership. A mutex fits shared state that stays in place.
- `context.Context` carries control signals such as cancellation and deadlines, plus small request-scoped values.
- Writing a shared variable without synchronization gives no happens-before relationship with a concurrent reader. Compiler optimizations and hardware behavior mean the reader may never observe the update.
- See [concurrency-and-performance/01-memory-model.md](../../01-go-core/concurrency-and-performance/01-memory-model.md).

**How do WaitGroup and errgroup help coordinate goroutines?**

- A `sync.WaitGroup` waits for completion. Call `Add(n)` before launching the goroutines, use `defer wg.Done()` inside each one, and call `wg.Wait()` from the coordinator.
- Since Go 1.25, `wg.Go(func() { … })` handles registration and completion, removing common bookkeeping mistakes.
- Common WaitGroup mistakes include
  - calling `Add(1)` inside the new goroutine, allowing `Wait` to observe zero and return early;
  - copying a WaitGroup after first use, for example by passing it by value and updating the copy;
  - missing `Done` on an exit path, which can leave `Wait` blocked. Deferring it also runs it during panic unwinding.
- `errgroup.Group` also collects errors. Register work with `g.Go(func() error)`. `g.Wait()` returns the first non-nil error.
- With `errgroup.WithContext(ctx)`, the first error cancels the derived context. Other goroutines can wind down if they observe that context.
- `g.SetLimit(n)` caps the group's active goroutines and provides bounded concurrency without a hand-written semaphore.
- A WaitGroup waits for work to finish. Cancellation is a separate mechanism, usually provided by a context.
- See [concurrency-and-performance/03-sync-primitives.md](../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

**What kinds of contexts are there, and why use them?**

- A context propagates cancellation, deadlines, and small request-scoped values through a call chain.
- Root contexts
  - `context.Background()` is the usual root in `main`, tests, and initialization.
  - `context.TODO()` marks a place where the appropriate context has yet to be wired in. The distinction communicates intent to readers.
- Derived contexts and related operations
  - `WithCancel(parent)` supplies an explicit `cancel()` function.
  - `WithTimeout(parent, d)` cancels after a duration.
  - `WithDeadline(parent, t)` cancels at a specified time.
  - `WithValue(parent, k, v)` associates a value with a key.
  - `WithCancelCause` (Go 1.20) records a reason available through `context.Cause(ctx)`.
  - `WithoutCancel` (Go 1.21) detaches cancellation from a parent. `AfterFunc` (also Go 1.21) registers a function to run after cancellation.
- Ordinarily parent cancellation reaches all descendants. Canceling a child leaves its parent active. A child inheriting its parent's deadline cannot extend it.
- Select on `<-ctx.Done()`. Inspect `ctx.Err()` to distinguish `context.Canceled` from `context.DeadlineExceeded`.
- Usage conventions
  - Pass the context as the first parameter, named `ctx`. Avoid storing it as a struct field.
  - Call the returned cancel function even for a timeout, usually with `defer cancel()`, to release timers and parent references promptly.
  - Use `WithValue` for request-scoped information such as trace IDs, user identity, or locale. Passing business arguments this way hides dependencies from the type checker.
- Cancellation is cooperative. Closing the done channel signals a goroutine, which must check it between steps or pass the context to operations that do.
- See [concurrency-and-performance/04-context-patterns.md](../../01-go-core/concurrency-and-performance/04-context-patterns.md).

**What is a goroutine leak, and how do you prevent one?**

- A leaked goroutine can remain blocked forever. The collector does not reclaim a goroutine merely because the application no longer needs it. Its stack and reachable objects can stay in memory.
- Common causes include
  - sending to a channel after the receiver times out and leaves;
  - receiving from a channel whose senders have left without closing it;
  - ranging over a channel that nobody will close;
  - waiting in a long-running operation that ignores cancellation;
  - leaving a worker waiting on a ticker with no shutdown path. Stopping the ticker alone does not close its channel.

```go
// Leak: the client times out, leaving the send blocked forever.
func leak(ctx context.Context) <-chan int {
    ch := make(chan int) // unbuffered
    go func() {
        ch <- expensive() // no receiver remains
    }()
    return ch
}

// A one-element buffer lets this single result be sent even if the client leaves.
func fixed(ctx context.Context) <-chan int {
    ch := make(chan int, 1)
    go func() {
        ch <- expensive()
    }()
    return ch
}
```

- Rules that prevent most leaks
  - Give every goroutine an owner and an explicit exit condition.
  - Include a `case <-ctx.Done()` in waits that must be interruptible.
  - Give exactly one sender or sending-side coordinator responsibility for closing the channel.
  - Use a buffer of one for a single result whose receiver might leave.
- Look for sustained growth in `runtime.NumGoroutine()`, inspect stacks at `/debug/pprof/goroutine?debug=2`, and use `go.uber.org/goleak` in tests.
- Leaks may take hours to surface as gradual memory growth and a greater burden on the scheduler.
- See [concurrency-and-performance/02-goroutines-and-channels.md](../../01-go-core/concurrency-and-performance/02-goroutines-and-channels.md).

---

## Go garbage collection, allocations, and data races

**Which garbage collection algorithm does Go use, and how does it work?**

- Go uses concurrent tri-color mark and sweep. The collector is nonmoving and nongenerational.
- The colors describe how far traversal has progressed.
  - White objects have yet to be visited and may be garbage.
  - Gray objects are reachable but their outgoing references have yet to be scanned.
  - Black objects and their outgoing references have been scanned.
- Starting at roots such as goroutine stacks and globals, the collector discovers reachable objects. It scans a gray object, shades newly found targets gray, and marks the scanned object black. Once no gray work remains, unreachable white objects can be swept.
- The traversal must not lose track of a reachable white object when the application changes pointers during marking. The classic strong tri-color invariant forbids a black-to-white edge.
- A write barrier shades objects as relevant pointers change. Go has used a hybrid write barrier since Go 1.8 so that the collector can finish without rescanning every stack.
- Collection phases
  1. A short stop-the-world pause prepares marking and enables the barrier.
  2. Marking runs concurrently with the application. Background marking targets roughly a quarter of available CPU capacity while active.
  3. A second short pause completes marking.
  4. Sweeping reclaims unmarked objects concurrently, including as allocation proceeds.
- The two pauses often last tens to hundreds of microseconds. CPU spent marking can matter more than the pauses themselves.
- Mark assist makes fast-allocating goroutines help with marking. Allocation-heavy request paths can therefore experience latency spikes.
- Tuning controls
  - `GOGC` defaults to 100. Roughly speaking, it allows growth comparable to the live heap between cycles. The target calculation also accounts for roots.
  - `GOMEMLIMIT` (Go 1.19) sets a soft limit on runtime-managed memory. A starting point in a container might be 90% of its cgroup limit, with headroom adjusted for memory outside the runtime.
- Green Tea GC was experimental in Go 1.25 and became the default in Go 1.26. It improves scanning locality by grouping work on nearby objects, which can reduce overhead on large heaps.
- Set `GODEBUG=gctrace=1` to print CPU fractions, heap sizes, and pause times for each cycle.
- See [memory-internals/04-garbage-collector.md](../../01-go-core/memory-internals/04-garbage-collector.md).

**What causes allocations, what retains memory, and where does sync.Pool help?**

- Sources of heap allocations include escaping locals, growing slices or maps, repeated string concatenation, conversions between strings and byte slices, interface boxing, and closures that escape into goroutines.
- Deleting map entries frees slots for reuse but does not guarantee that the map shrinks or returns its storage. To shed capacity after a one-time spike, rebuild the map and drop references to the old one.
- Reslicing with `s = s[:0]` or `s = s[:n]` retains the backing array. Pointers beyond the new length can keep objects alive. Clear discarded slots with `clear(s[n:])` before shortening the slice.
- A small subslice such as `small := big[:10]` can retain a large array. Copy the needed elements with `slices.Clone` to detach them.
- `sync.Pool` reuses temporary objects and can relieve GC pressure.

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func handle(w io.Writer, data []byte) {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()        // Return the buffer with its state cleared.
        bufPool.Put(buf)
    }()
    buf.Write(data)
    buf.WriteTo(w)
}
```

- The standard implementation keeps per-P storage so the common path can avoid locking. GC cycles age entries. Since Go 1.13 a victim cache can let an entry survive a cycle, but the API allows entries to disappear at any time.
- Pool usage rules
  - Reset objects before returning them so one request cannot see another's state.
  - Manage resources such as files or connections with an explicit lifecycle and a dedicated pool.
  - Drop oversized buffers or their backing storage before returning them so the pool does not retain peak sizes.
  - Verify the benefit with `-benchmem`. For cheap objects, pooling can cost more than allocating directly.
- First eliminate unnecessary work and preallocate capacity with forms such as `make([]T, 0, n)`. Consider pooling afterward.
- See [memory-internals/02-allocator.md](../../01-go-core/memory-internals/02-allocator.md).

**How do data races differ from race conditions, and how do you address them?**

- A data race involves concurrent accesses to the same memory location, at least one a write, without the required synchronization. Such a program cannot rely on the guarantees provided to race-free Go programs.
- A race condition is broader. Its result depends on event ordering and it can occur without any data race. For example, separately protected check and update operations in different transactions allow another operation to slip between them.
- A race detector can identify executed data races. Finding higher-level race conditions requires reasoning about invariants and testing event orderings.
- Run `go test -race ./...`, `go run -race`, or a race-enabled staging binary. The detector reports only executed paths. Slowdowns and memory overhead can be severalfold, sometimes around 5–10×, depending on the workload.
- Synchronization tools
  - `sync.Mutex` protects an operation on related fields.
  - `sync.RWMutex` distinguishes readers (`RLock`) from writers (`Lock`).
  - `sync/atomic`, including `atomic.Int64` and `atomic.Pointer[T]`, supports atomic operations on individual values.
  - Channels can transfer ownership between goroutines.
  - `sync.Once` coordinates one-time initialization.
- Go's mutex has a fast path using atomic compare-and-swap in user space. Under contention a goroutine may spin briefly and then park. The runtime's starvation mode can hand the lock to queued waiters after waits of roughly 1 ms.
- On Linux a thread mutex can use a similar fast path backed by a futex, entering the kernel only when it needs to sleep or wake a thread. Mutual exclusion depends on all participants following the locking protocol.
- `RWMutex` may disappoint for short critical sections on many cores because readers also update a shared counter. A plain mutex can win. For read-mostly workloads, consider publishing immutable snapshots atomically or using `sync.Map` when its access patterns fit.
- See [concurrency-and-performance/03-sync-primitives.md](../../01-go-core/concurrency-and-performance/03-sync-primitives.md) and [11-race-fuzz-and-benchmarks.md](../../09-testing-and-quality/11-race-fuzz-and-benchmarks.md).

---

## Go profiling

**How does profiling a production server differ from profiling on your workstation?**

- The runtime collects profiles for `pprof`. Use `go tool pprof` for text reports, call graphs, or flame graphs.
- Profile types

| Profile | What it shows | When to collect it |
| --- | --- | --- |
| `profile` | Sampled CPU time by function, typically at 100 Hz | A CPU-bound service |
| `heap` | Sampled live objects and allocations by allocation site | Memory growth or GC pressure |
| `allocs` | Cumulative allocation samples over the process lifetime | Heavy allocation churn |
| `goroutine` | Goroutine stacks | Leaks or hangs |
| `block` | Time blocked on channels and synchronization | Latency with little CPU activity |
| `mutex` | Lock contention | Throughput stops scaling |

- Expose `net/http/pprof` handlers on an internal listener. For CLI programs use `runtime/pprof`. For a benchmark use `go test -bench . -cpuprofile cpu.out`.
- Production considerations
  - Collect from the running service in short windows, commonly 30 seconds, since stopping and restarting the process just to profile it is generally impractical.
  - Budget for overhead. CPU profiling often costs a few percent. Aggressive block or mutex sampling can cost more, so enable it selectively.
  - Retrieve profiles remotely and analyze them locally, for example with `go tool pprof 'http://host:6060/debug/pprof/profile?seconds=30'`. Keep the exact server binary available for symbolization and disassembly.
  - Other workloads, cgroup limits, throttling, and uneven traffic add noise. Compare several snapshots and use `-diff_base` to investigate changes.
  - A real workload can reveal costs a laptop benchmark misses, including network processing and serialization. Traces or blocking profiles can show database and network waits.
  - Continuous profiling with Pyroscope or a cloud profiler retains history for comparisons across releases.
  - Keep `/debug/pprof` off the public internet. It exposes internal details and long-running profile requests consume resources.
- Start with metrics to identify the constrained resource, then choose a profile that locates the cost.
- See [profiling/01-pprof-tools-and-workflow.md](../../01-go-core/profiling/01-pprof-tools-and-workflow.md).

---

## Design patterns

**What do SOLID, KISS, DRY, and YAGNI look like in Go?**

- SRP, the single responsibility principle — a module has one reason to change. In Go the natural unit is often a package, such as `storage`, `httpapi`, or `billing`.
- OCP, the open/closed principle — extend behavior without editing the existing implementation. A decorator around an interface can add logging, metrics, or retries.
- LSP, the Liskov substitution principle — implementations honor the behavior and error contract of the interface. Replacing an `io.Reader` should not turn an expected `io.EOF` into a panic.
- ISP, the interface segregation principle — give callers small interfaces. The single-method `io.Reader` and `io.Writer` are good examples.
- DIP, the dependency inversion principle — high-level modules depend on abstractions. A Go service can declare its own repository interface so its business logic has no dependency on a database driver.
- KISS, keep it simple — choose the straightforward solution. Ask how long the on-call engineer would need to understand it at three in the morning.
- DRY, don't repeat yourself — keep each piece of knowledge in one place. Identical lines in separate domains may be coincidental. Sharing an abstraction can couple rules that change for different reasons.
- YAGNI, you aren't gonna need it — defer generalization until there is a requirement. An interface created for a hypothetical second implementation has an immediate cost and no current benefit.
- Interview answer — these principles help place boundaries so a changed requirement affects one package instead of five.
- See [patterns/06-solid-in-go.md](../../04-architecture-and-patterns/patterns/06-solid-in-go.md) and [patterns/10-dry-kiss-yagni.md](../../04-architecture-and-patterns/patterns/10-dry-kiss-yagni.md).

**How does dependency inversion differ from dependency injection?**

- Dependency inversion (DIP) is a design principle. Both layers depend on an abstraction owned by the higher-level policy, reversing the direction of the source-code dependency.
- Dependency injection (DI) is a technique. A component receives its dependencies from outside instead of constructing them internally.
- DI is a common way to implement DIP, but it does not guarantee inversion. Injecting a concrete type still couples the recipient to that type.
- Injection makes it easier to substitute test implementations, assemble the application in one place, and inspect the dependency graph without tracking hidden globals.
- In Go, wire dependencies manually in `main` or `cmd/app`. Build the database pool, clients, repositories, and services there and pass them through constructors. Tools such as `wire` (code generation), `fx`, or `dig` (reflection) are options for large graphs.
- See [go-code-patterns/01-dependencies-and-composition.md](../../04-architecture-and-patterns/patterns/go-code-patterns/01-dependencies-and-composition.md).

**What are the trade-offs of constructor, setter, and interface injection?**

- Constructor injection passes dependencies to `NewService(...)`.

```go
type Service struct {
    repo   Repository
    logger *slog.Logger
}

func NewService(repo Repository, logger *slog.Logger) (*Service, error) {
    if repo == nil {
        return nil, errors.New("repo is required")
    }
    return &Service{repo: repo, logger: logger}, nil
}
```

  - Advantages — the object starts fully initialized, required dependencies appear in the signature, fields can remain fixed, and construction errors surface at startup.
  - Drawbacks — many dependencies produce a long parameter list. A new required dependency changes every call site.
- Setter injection configures an existing object, for example with `svc.SetCache(c)`.
  - Advantages — setters support optional dependencies, runtime replacement, and wiring cycles during initialization.
  - Drawbacks — callers may see a partially initialized object, nil checks proliferate, and concurrent replacement requires synchronization. Go often uses functional options such as `NewService(repo, WithCache(c), WithTimeout(d))` for optional configuration.
- Interface injection makes the component implement an injection interface such as `SetRepository(Repository)`. The injector invokes that method.
  - Advantages — frameworks or plugin systems can require an explicit injection contract from several types.
  - Drawbacks — this is verbose and adds an interface to the costs of a setter. It is uncommon in Go.
- Start with constructors for required dependencies and functional options for optional ones. Reserve setters for dependencies that actually change during the object's lifetime.

| Method | Readiness guarantee | Complexity | Best fit |
| --- | --- | --- | --- |
| Constructor | Full at construction | Low | Required dependencies and defaults |
| Setters and options | Depends on when configuration is applied | Medium | Optional or replaceable dependencies |
| Interface injection | Partial until injection completes | High | Frameworks and plugins |

**What are TDD and DDD, and when would you use them?**

- Test-driven development (TDD) follows red, green, refactor. Write a failing test for a requirement, implement enough to make it pass, then clean up with the tests green.
- TDD provides design feedback beyond coverage. Code that is hard to call from a test often exposes poorly chosen boundaries or unnecessary dependencies.
- Exploratory problems, unfamiliar external integrations, and UI experiments can benefit from a prototype before tests when the desired outcome is still unclear.
- Domain-driven design (DDD) models software using concepts from its business domain.
  - Ubiquitous language uses the same terms in conversations with domain experts and in code.
  - A bounded context gives each term a specific meaning. An order in delivery may have a different model from an order in billing.
  - An entity has identity over time. A value object is defined by its values.
  - An aggregate groups objects behind one entry point and consistency boundary, often also a transaction boundary.
  - A repository provides access to aggregates while hiding storage details.
- A useful follow-up concerns transactions. Changes inside an aggregate are consistent together, while separate aggregates often converge through events and eventual consistency.
- A simple CRUD service with few business rules may gain little from the extra layers and mappers.
- See [patterns/05-ddd-in-go.md](../../04-architecture-and-patterns/patterns/05-ddd-in-go.md) and [01-testing-strategy.md](../../09-testing-and-quality/01-testing-strategy.md).

---

## Algorithms and coding problems

**Which sorting algorithms do you know? What does Go use, and how does quicksort work?**

| Algorithm | Average time | Worst-case time | Auxiliary space | Stable? |
| --- | --- | --- | --- | --- |
| Quicksort | O(n log n) | O(n²) | O(log n) stack with smaller-side recursion | No |
| Merge sort | O(n log n) | O(n log n) | O(n) | Yes |
| Heapsort | O(n log n) | O(n log n) | O(1) | No |
| Insertion sort | O(n²) | O(n²) | O(1) | Yes |
| Counting sort | O(n + k) | O(n + k) | O(k) counts, plus output for stable records | Can be stable |

- Go 1.19 adopted pattern-defeating quicksort (pdqsort) for `sort.Slice` and `sort.Sort`. The newer `slices.Sort` also uses pdqsort.
- It detects ordered or nearly ordered input, switches to insertion sort for short ranges, and falls back to heapsort after repeated poor partitions. The fallback bounds worst-case time at O(n log n).
- `sort.Sort` and `slices.Sort` can reorder equal items. For stability use `sort.Stable` or `slices.SortStableFunc`. Their block insertion sorts and in-place merges preserve ties at the cost of additional moves, up to an extra log n factor.
- Quicksort works in three steps.
  1. Choose a pivot.
  2. Partition the array around it, moving smaller and larger elements to their respective sides in O(n) time.
  3. Apply the same procedure recursively to the two subranges.
- Balanced partitions produce roughly log n levels with O(n) total partitioning work per level, giving O(n log n).
- Choosing the minimum or maximum every time leaves one side empty. For example, taking the first element of already sorted input can produce depth n and O(n²) work.
- Common defenses include median-of-three or median-of-nine pivot selection, random pivots, and a depth limit with heapsort fallback.
- In practice, use the library and focus on the comparator. It must define a consistent strict weak ordering for the result to be meaningful.
- See [06-sorting-and-heap.md](../../16-algorithms-and-data-structures/06-sorting-and-heap.md).

**Exercise: Sort a string alphabetically. Uppercase vowels sort after their lowercase forms, and uppercase consonants sort before theirs.**

- Clarify the alphabet and what to do with nonletters. The rule describes Latin letters, while input might also include digits, spaces, or Cyrillic characters.
- The primary order ignores case. Case breaks ties only between forms of the same letter, such as `a` and `A` or `b` and `B`.
  - Vowels sort lowercase first, so `a` precedes `A`.
  - Consonants sort uppercase first, so `B` precedes `b`.
- Express the rule with a comparator.

```go
func isVowel(r rune) bool {
    return strings.ContainsRune("aeiou", r)
}

func compareRunes(a, b rune) int {
    la, lb := unicode.ToLower(a), unicode.ToLower(b)
    if la != lb {
        return int(la) - int(lb) // Primary order ignores case.
    }
    if a == b {
        return 0
    }
    // The two forms represent the same letter in different cases.
    upperFirst := !isVowel(la) // Uppercase comes first for consonants.
    if unicode.IsUpper(a) == upperFirst {
        return -1
    }
    return 1
}

func sortString(s string) string {
    rs := []rune(s)
    slices.SortFunc(rs, compareRunes)
    return string(rs)
}
```

- Trace the input `"bBaAcC"`.
  - The vowel pair gives `aA`.
  - The consonant pair `b` and `B` gives `Bb`.
  - Likewise, `c` and `C` give `Cc`.
  - Putting the pairs in alphabetical order gives `aABbCc`.
- Sort `[]rune` because sorting raw UTF-8 bytes can split multibyte characters and produce invalid text.
- Complexity is O(n log n) time and O(n) space for the rune slice.
- With a fixed alphabet of 52 uppercase and lowercase Latin letters, counting sort takes O(n) time. Count occurrences and emit each group in the required order. This is attractive for long strings over a small alphabet.
- The exercise tests whether you can specify a custom ordering precisely and choose an appropriate character representation.

**Exercise: FizzBuzz from 1 through 100**

```go
func fizzBuzz() {
    for i := 1; i <= 100; i++ {
        switch {
        case i%15 == 0:
            fmt.Println("FizzBuzz")
        case i%3 == 0:
            fmt.Println("Fizz")
        case i%5 == 0:
            fmt.Println("Buzz")
        default:
            fmt.Println(i)
        }
    }
}
```

- Branch order matters. If divisibility by 3 comes first, 15 never reaches `FizzBuzz`. Since 3 and 5 are coprime, `i%15 == 0` is equivalent to `i%3 == 0 && i%5 == 0`.
- A version that is easier to extend with additional rules follows.

```go
for i := 1; i <= 100; i++ {
    s := ""
    if i%3 == 0 {
        s += "Fizz"
    }
    if i%5 == 0 {
        s += "Buzz"
    }
    if s == "" {
        s = strconv.Itoa(i)
    }
    fmt.Println(s)
}
```

- Adding “multiples of 7 produce Bazz” takes another short conditional. The switch version would need cases for all relevant combinations.
- Pay attention to inclusive bounds (1 through 100), unnecessary branches, and the choice between simplicity today and future extensibility.
- For 100 lines the output cost is negligible. At much larger volumes, a `fmt.Println` on every iteration can become the bottleneck. Buffer output using `bufio.Writer`.

**Exercise: What is F + 1?**

- The question is deliberately ambiguous. Clarify the intended meaning before calculating.
- Possible interpretations
  - Hexadecimal digit — `F` is 15, so `F + 1 = 0x10 = 16` in decimal.
  - Latin letter — the letter following `F` is `G`.
  - Program variable — the result depends on the type and value of `F`.
- In Go the operand type determines the result.

```go
fmt.Println('F' + 1)         // 71: 'F' is an untyped rune constant, so this is 70 + 1.
fmt.Println(string('F' + 1)) // "G": interpret the same number as a Unicode code point.
fmt.Println("F" + 1)         // Compile error: mismatched types untyped string and untyped int.
```

- Go has no implicit string-to-number or number-to-string coercion for addition. Explicit concatenation with `"F" + strconv.Itoa(1)` produces `"F1"`.
- Converting an integer with `string(71)` yields the single character `G`. The code compiles, but `go vet` can flag an integer-to-string conversion that produces one rune instead of decimal digits. Use `strconv.Itoa` for decimal text.
- In an interview, state the plausible interpretations and ask for the number system or operand type. A single number leaves the ambiguity unresolved.

---

## Databases

**What kinds of databases do you know?**

- Relational databases such as PostgreSQL and MySQL offer schemas, relationships, joins, and ACID transactions. They are a reasonable default unless the workload suggests a different model.
- Key-value stores such as Redis, DynamoDB, and etcd specialize in lookup by key, with fewer general query capabilities. Hash-based lookups can take O(1) on average. Examples of uses include caches, sessions, counters, and locks.
- Document stores such as MongoDB and Couchbase hold JSON-like documents with flexible schemas and support queries on nested fields.
- Column-oriented databases such as ClickHouse and wide-column stores such as Cassandra and HBase serve different access patterns.
  - Column-oriented storage groups values by column so an analytical query can read a few columns across billions of rows.
  - Wide-column systems distribute data by partition key and organize entries within a partition, for example by clustering key in Cassandra. They support heavy writes and predictable key-based reads.
- Search engines such as Elasticsearch and OpenSearch use inverted indexes for full-text search and support aggregations.
- Graph databases such as Neo4j represent nodes and edges and traverse relationships without expressing every step as another join.
- Time-series systems such as TimescaleDB, Prometheus, and VictoriaMetrics optimize ingestion and storage of time-indexed measurements.
- In-memory stores keep data in RAM. Memcached is a simple volatile cache. Redis offers richer data structures and optional disk persistence.
- Object stores such as S3 hold blobs for files, backups, and media and have a different interface from a conventional database.
- An index is a structure within a database. It speeds up particular reads at the cost of storage and additional write work.
- Choose by data model, access pattern (key lookup, range scan, search, or analytics), and consistency requirements.
- See [database-systems-catalog/01-comparison-table.md](../../06-databases/database-systems-catalog/01-comparison-table.md).

**Which index types and transaction isolation levels does PostgreSQL offer?**

- Index access methods

| Type | Supported operations or data | Typical use |
| --- | --- | --- |
| B-tree | Equality, ranges, ordering, prefix searches such as `LIKE 'abc%'` with a suitable collation or operator class | Default for many queries |
| Hash | Equality | Specialized equality lookups where it offers a measured advantage over B-tree |
| GIN | Search within composite values | `jsonb`, arrays, full-text search |
| GiST | Geometry, ranges, nearest-neighbor queries | PostGIS or overlapping `tsrange` values |
| SP-GiST | Space-partitioning structures | Prefix trees and IP addresses |
| BRIN | Summaries of physical page ranges | Large logs or events whose values track physical order |

- Index definitions can also be multicolumn (column order and leading predicates matter), unique, partial (`WHERE deleted_at IS NULL`), expression-based (`lower(email)`), or covering (`INCLUDE` can help enable an index-only scan).
- Indexes take space and require maintenance. Inserts, updates, and deletes can incur extra work. Inspect `pg_stat_user_indexes` to identify candidates for unused-index review.
- Isolation levels and anomalies that can occur in PostgreSQL

| Level | Dirty reads | Nonrepeatable reads | Phantom reads | Serialization anomalies |
| --- | --- | --- | --- | --- |
| Read Uncommitted | No in PostgreSQL | Yes | Yes | Yes |
| Read Committed | No | Yes | Yes | Yes |
| Repeatable Read | No | No | No in PostgreSQL | Yes, e.g. write skew |
| Serializable | No | No | No | No for committed transactions |

- PostgreSQL specifics
  - Read Uncommitted is accepted syntactically but behaves like Read Committed. MVCC prevents dirty reads.
  - Read Committed is the default. Each statement sees its own snapshot, so two selects in one transaction can return different results.
  - Repeatable Read uses a transaction-wide snapshot, also preventing phantom reads. A conflicting write can produce a `could not serialize access` error, although some serialization anomalies can still commit at this level.
  - Serializable uses serializable snapshot isolation (SSI). It detects dangerous dependency patterns and can abort a transaction instead of running every transaction one at a time under locks.
- At Repeatable Read and Serializable, be prepared to retry the whole transaction after a serialization failure.
- See [postgresql/02-indexes.md](../../06-databases/database-systems-catalog/postgresql/02-indexes.md) and [postgresql/04-transactions-and-locking.md](../../06-databases/database-systems-catalog/postgresql/04-transactions-and-locking.md).

**How would you scale a database?**

- Start with the least disruptive change that addresses the observed bottleneck.
- Step 1 — Optimize query plans and indexes, remove N+1 queries, and batch operations. This can solve the problem without architectural changes.
- Step 2 — Scale up with more CPU, RAM, or faster storage. This is straightforward but bounded by available hardware.
- Step 3 — Pool connections, for example with PgBouncer in transaction mode. PostgreSQL uses a backend process per connection. Thousands of direct connections can exhaust resources even before query throughput reaches its limit.
- Step 4 — Offload reads to asynchronous replicas. Replication lag means recent writes may be missing there, so route critical reads to the primary.
- Step 5 — Cache hot keys in Redis. Decide how to invalidate entries and how stale they may be.
- Step 6 — Partition one logical table in one database, for example by range or list. Pruning can speed up matching queries. Old data can be dropped as a partition instead of deleted row by row.
- Step 7 — Shard data across servers to distribute writes. Cross-shard joins and transactions get harder, and you need a shard key and a rebalancing plan.
- Step 8 — Separate workloads. Move analytics to an OLAP store such as ClickHouse and search to Elasticsearch so they do not contend with transactional queries.
- Scaling up and adding read replicas still leave one primary writer. Partitioning can reduce work on that node. Sharding can distribute writes when a single node's capacity is the limit.
- See [postgresql/12-sharding.md](../../06-databases/database-systems-catalog/postgresql/12-sharding.md) and [highload-design-patterns.md](../../05-system-design/highload-design-patterns.md).

**Exercise: Design a marketplace table and find the seller with your second-highest total spend.**

A minimal schema for the query follows.

```sql
CREATE TABLE orders (
    id          bigserial PRIMARY KEY,
    buyer_id    bigint      NOT NULL,
    seller_id   bigint      NOT NULL,
    amount      numeric(12,2) NOT NULL CHECK (amount >= 0),
    status      text        NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX orders_buyer_seller_idx
    ON orders (buyer_id, seller_id) INCLUDE (amount);
```

- Clarify whether to include canceled or refunded orders, the reporting period, how ties should work, and whether line items live in a separate table.
- A simple approach groups by seller and skips the first row.

```sql
SELECT seller_id, SUM(amount) AS total
FROM orders
WHERE buyer_id = $1
  AND status = 'paid'
GROUP BY seller_id
ORDER BY total DESC
OFFSET 1
LIMIT 1;
```

- `WHERE` selects the buyer's paid orders. `GROUP BY` produces a total per seller. Descending order puts the largest total first, and `OFFSET 1 LIMIT 1` retrieves the following row.
- Ties change the meaning. If two sellers tie at 5,000 for first, the second row is still a top spender. The query can return either tied seller and does not find the next distinct total.
- To return all sellers at the second distinct total, rank the grouped results.

```sql
SELECT seller_id, total
FROM (
    SELECT seller_id,
           SUM(amount) AS total,
           DENSE_RANK() OVER (ORDER BY SUM(amount) DESC) AS rnk
    FROM orders
    WHERE buyer_id = $1
      AND status = 'paid'
    GROUP BY seller_id
) ranked
WHERE rnk = 2;
```

- `DENSE_RANK` assigns consecutive ranks to distinct totals. With two sellers tied at the top, the next total ranks second. Ordinary `RANK` yields 1, 1, 3, leaving no row with rank 2.
- A window function ranks the already grouped rows without requiring another scan of the orders table to compute a separate maximum.
- If there is just one seller, both queries return no rows. Code using the dense-rank version must also allow several sellers to tie for second.
- The index leads with the buyer filter and then the seller grouping key. It includes `amount` for the sum. This query also filters on `status`, so an index-only scan would additionally need that column or a partial index restricted to paid orders, along with suitable page visibility.
- See [postgresql/00-sql-basics-and-syntax.md](../../06-databases/database-systems-catalog/postgresql/00-sql-basics-and-syntax.md) and [sql-tasks](../../06-databases/database-systems-catalog/postgresql/sql-tasks/README.md).

---

## Message brokers

**Why use a message broker, and what options are there?**

- Reasons to introduce a broker
  - Decoupling — producers need not know their consumers or fail when a consumer goes offline.
  - Burst handling — a queue absorbs a spike while consumers work through it at their own pace.
  - Reliability — with durable delivery, messages can survive consumer restarts.
  - Fan-out — several independent subscribers can receive the same event.
  - Background work — expensive tasks can run outside the user's synchronous request.
- Kafka is a distributed log. Partitions retain records after reads, and consumer groups track offsets. This enables replay and independent groups. A suitably provisioned cluster can handle hundreds of thousands of messages per second. Ordering is per partition.
- RabbitMQ queues route through direct, topic, fanout, or headers exchanges. Acknowledging a delivery allows its removal. Features include priorities, TTLs, dead lettering, and mechanisms for delayed delivery. It suits flexible routing and individual jobs.
- NATS emphasizes low latency and simple operation. Core NATS delivers without persistence, while JetStream adds storage and acknowledgments.
- Redis Streams provides a log with consumer groups, convenient when Redis is already deployed. Redis Pub/Sub has no retention, so disconnected subscribers miss messages.
- Managed services include SQS, Google Pub/Sub, and Azure Service Bus. The provider operates the service and charges for usage. Latency and ordering guarantees depend on the offering.
- Kafka and conventional RabbitMQ queues compared

| Property | Kafka | RabbitMQ queues |
| --- | --- | --- |
| Model | Retained log with offsets | Queue with removal after acknowledgment |
| Read position | The consumer group tracks its offset | The broker tracks deliveries and acknowledgments |
| Replay after acknowledgment | Yes, within retention | No for a conventional queue |
| Routing | Topics and partitions | Flexible exchange-based routing |
| Strengths | Event streams, analytics, high volume | Jobs, complex routing, priorities |

- At-least-once delivery is common in durable broker configurations. Consumers must handle duplicates, typically with idempotent processing. Exactly-once guarantees apply only within a specified boundary.
- See [00-comparison.md](../../07-message-brokers-and-streaming/00-comparison.md) and [reliability-patterns/06-idempotency.md](../../05-system-design/reliability-patterns/06-idempotency.md).

---

## Hardware

**How do server CPUs differ from desktop and laptop CPUs?**

- Core count and clock speed — a server CPU might have 32–128 or more cores running at a lower clock, while a desktop CPU might have 8–24 cores and a higher per-core clock. A single-threaded task can therefore run slower on a server than on a workstation.
- Memory — server platforms commonly support ECC, which can correct single-bit errors, more memory channels (for example eight or twelve versus two on a desktop), and capacities measured in terabytes.
- Connectivity — multisocket systems may have NUMA, where each socket has local memory and accessing another socket's memory costs more. Server platforms also offer more PCIe lanes for disks and network cards.
- Cache — server CPUs often have more L3 cache per socket, which can matter for databases and shared structures.
- Reliability and serviceability — server platforms provide RAS features, diagnostics, remote management, and support for sustained operation under load.
- Laptop CPUs have tighter power and cooling budgets. Sustained load can cause throttling, and scheduling across performance and efficiency cores can introduce variation in benchmarks.
- A laptop benchmark cannot be extrapolated directly to production. Core count, throttling, and memory configuration can all change the result.
- See [hardware-and-os/01-cpu-architecture.md](../../10-devops-and-observability/hardware-and-os/01-cpu-architecture.md).

**How fast can a CPU access main memory?**

- Theoretical bandwidth per 64-bit channel is about 25.6 GB/s for DDR4-3200 and 38.4 GB/s for DDR5-4800. Two DDR4-3200 channels give about 51 GB/s. Eight channels at those respective speeds give about 205–307 GB/s. Twelve DDR5-4800 channels give about 461 GB/s. Exceeding 500 GB/s with twelve channels requires faster memory. Achieved bandwidth depends on the access pattern.
- A main-memory access may take roughly 70–100 ns. Latency has improved much less between generations than bandwidth.
- A CPU could execute hundreds of instructions during an 80 ns wait if independent work were available. This gap motivates the cache hierarchy.
- Illustrative access latencies and capacities vary by processor

| Level | Latency | Capacity |
| --- | --- | --- |
| Registers | Fraction of a nanosecond | Hundreds of bytes |
| L1 | ~1 ns | 32–64 KiB per core |
| L2 | ~4 ns | 0.5–2 MiB per core |
| L3 | ~20–40 ns | 16–256 MiB per socket |
| RAM | ~80 ns | Tens to hundreds of GB |

- Walking a contiguous slice of structs can be substantially faster, sometimes by an order of magnitude, than following pointers to scattered allocations. Nearby elements share cache lines and the hardware can prefetch ahead. Each pointer chase can introduce a new miss.
- See [hardware-and-os/02-memory-hierarchy.md](../../10-devops-and-observability/hardware-and-os/02-memory-hierarchy.md).

**What performance should you expect from storage devices?**

| Device | Sequential reads | Random 4 KiB operations | Latency |
| --- | --- | --- | --- |
| NVMe SSD (PCIe 4.0) | 5–7 GB/s | Hundreds of thousands of IOPS | 20–100 μs |
| NVMe SSD (PCIe 5.0) | Up to 14 GB/s | Up to a million IOPS in this example | 20–80 μs |
| SATA SSD | ~550 MB/s | ~90,000 IOPS | ~100 μs |
| 7,200 rpm HDD | 150–250 MB/s | 100–200 IOPS | 5–10 ms |
| Cloud network volume | Depends on the service tier | Limited by the IOPS quota | Around 0.5–2 ms in this example |

- Workload matters. A database can be limited by random I/O and latency long before it saturates sequential bandwidth. HDDs and SSDs can differ by three orders of magnitude in IOPS. Figures depend on queue depth and device.
- A durable flush with `fsync` can limit commit throughput. Group commit spreads one flush across several transactions.
- Cloud disks can have provisioned quotas or burst credits. Exhausting credits can abruptly reduce available IOPS and explain a sudden slowdown.

**What kinds of storage systems are there?**

- Direct-attached storage (DAS) connects disks directly to a server. It offers high performance, but capacity and availability are tied to that machine.
- Network-attached storage (NAS) exposes files over protocols such as NFS or SMB. It supports shared access and is sensitive to network latency.
- A storage area network (SAN), using iSCSI or Fibre Channel, presents a remote volume as a block device. It can suit databases but adds cost.
- Object storage such as S3 exposes objects over HTTP in a flat key space. It scales to very large capacities, generally replaces whole objects, and does not offer conventional filesystem semantics.
- Distributed storage such as Ceph or GlusterFS combines multiple nodes with replication and failure recovery.
- RAID combines drives. RAID 1 mirrors them. RAID 10 combines mirrors with striping and is a common database choice. RAID 5 and 6 use parity for space efficiency at the cost of writes and rebuild time.
- Keep backups in addition to RAID. Redundancy tolerates drive failures, while an accidental `DELETE`, logical corruption, or ransomware can affect every redundant copy.

**What are typical network speeds and latencies?**

- Examples of link rates include 1 Gbit/s on older machines, 10 or 25 Gbit/s on servers, and 100 Gbit/s in a backbone. At 25 Gbit/s the raw rate is 3.125 GB/s, well below typical main-memory bandwidth.
- Illustrative round-trip times (RTT)

| Path | RTT |
| --- | --- |
| On the same host (loopback) | Tens of microseconds |
| Within a rack | 0.05–0.2 ms |
| Within a data center | 0.2–0.5 ms |
| Between availability zones | 1–2 ms |
| Between regions on the same continent | 10–40 ms |
| Between continents | 70–150 ms |

- For a chain of small requests, distance and round-trip count can dominate link bandwidth. At the example latencies above, one ocean crossing can take longer than a hundred sequential round trips inside a data center.
- Batch operations, cache near users, use a CDN, and run independent calls concurrently to avoid paying serial round trips.
- TCP window size and slow start also limit achieved throughput. A short-lived connection over a high-latency path may finish before it reaches even a tenth of the available bandwidth.

**How much RAM does a server typically have?**

- Example configurations range from 32–128 GB for application servers, through 256 GB–1 TB for database nodes, to several terabytes for dedicated caching or analytics.
- Estimate the working set, then allow headroom for peaks and garbage collection. For a Go service, a `GOMEMLIMIT` around 90% of the container limit is a possible starting point if it leaves enough space for memory outside the runtime.
- On multisocket NUMA machines, locality matters as well as capacity. Remote memory accesses cost more, which is why databases sometimes bind processes or memory to particular NUMA nodes.
- See [hardware-and-os/README.md](../../10-devops-and-observability/hardware-and-os/README.md).

---

## System administration

**How do Linux permissions and filesystems work?**

- The basic permission model has three classes (owner, group, others) and three bits per class (`r`, `w`, `x`). For example, `rwxr-xr--` is octal `754`.
- The bits have specific meanings on a directory.
  - `r` allows listing entry names.
  - `w`, together with search permission, allows creating and removing directory entries, potentially including files owned by others.
  - `x` allows traversing a directory and looking up a known name.
- Unlinking a file depends on its parent directory's permissions. A sticky directory such as `/tmp` (`chmod +t`) restricts deletion to the file owner, directory owner, or a sufficiently privileged process.
- On an executable, setuid and setgid can change the effective user or group identity. On a directory, setgid makes newly created entries inherit its group.
- Use `chmod` and `chown` for permissions and ownership. `umask` masks permission bits on creation, often with `022`. Use `getfacl` and `setfacl` for rules beyond the three classes.
- Linux capabilities can grant a narrow privilege instead of full root access. For example, `CAP_NET_BIND_SERVICE` permits binding a privileged port, traditionally one below 1024.
- Filesystem structures
  - An inode holds metadata, including owner, permissions, size, timestamps, and data-block references. The directory entry holds the name.
  - A directory maps names to inode numbers.
  - A hard link is another name for the same inode. Its storage can be reclaimed once its link count is zero and no open handles remain.
  - A symbolic link is a separate file containing a path. It can cross mount points or refer to a missing target.
  - A mount attaches a filesystem to a point in the single directory hierarchy rooted at `/`.
  - Virtual filesystems such as `/proc` and `/sys` expose kernel state without storing ordinary files on disk.
- Check both free blocks (`df -h`) and free inodes (`df -i`). Millions of small files can exhaust inodes while bytes are still available.
- See [linux/06-linux-commands.md](../../10-devops-and-observability/linux/06-linux-commands.md).

**How do applications, processes, and threads differ?**

- An application is the software product, including code, files, and configuration. It can consist of several OS processes.
- A process is a running instance with its own virtual address space, file descriptor table, credentials, and ID. Isolated processes communicate through IPC such as pipes, sockets, shared memory, and signals.
- A thread is a schedulable unit within a process. Threads share address space, descriptors, and globals, while each has its own stack, registers, and scheduling attributes.
- Switching processes can cost more because the address-space context changes, affecting page tables and cached translations in the TLB. Threads in the same process retain the same address space.
- Linux represents schedulable entities as tasks. Different `clone()` flags determine which resources are shared, including whether the new task has its own address space or shares the caller's.
- A goroutine is a user-space scheduling unit managed by the Go runtime. The kernel schedules its OS thread. Starting a goroutine usually needs no system call and can be orders of magnitude cheaper than creating a thread.
- Interview answer — processes provide isolation, threads support parallel execution within a process, and goroutines let the runtime schedule concurrent work across those threads.
- See [hardware-and-os/06-processes-and-threads.md](../../10-devops-and-observability/hardware-and-os/06-processes-and-threads.md).

**What are file descriptors, and which limits apply to them?**

- A file descriptor is a small nonnegative integer indexing a process's descriptor table. Through it the kernel finds the open file description, including status, offset where applicable, and the underlying object.
- Standard descriptors are 0 (`stdin`), 1 (`stdout`), and 2 (`stderr`). A normal open uses the lowest available descriptor number.
- Linux also uses descriptors for sockets, pipes, epoll instances, eventfds, timers, and devices. Each connected TCP socket held by an application consumes a descriptor.
- Descriptor limits

| Limit | Where to inspect it | Meaning |
| --- | --- | --- |
| Soft `RLIMIT_NOFILE` | `ulimit -n` | Current process limit. An unprivileged process can raise it up to the hard limit. |
| Hard `RLIMIT_NOFILE` | `ulimit -Hn` | Ceiling that requires additional privilege to raise. |
| `fs.file-max` | `sysctl fs.file-max` | System-wide limit on allocated file handles. |
| `fs.nr_open` | `sysctl fs.nr_open` | Kernel upper bound for a process's descriptor limit. |
| `LimitNOFILE` | systemd unit | Service limit, separate from an interactive shell. |

- A shell's `ulimit` has no effect on a service already launched by systemd. Inspect the service unit or, for a container, the limits set by its runtime.
- Since Go 1.19, Go programs using the relevant standard-library initialization on Unix can automatically raise the soft limit to the hard limit at startup, making the old shell soft limit less likely to be the bottleneck.
- Symptoms include `too many open files`, accept failures with `EMFILE`, and failure to open new database connections while the service remains up.
- Count descriptors with `ls /proc/<pid>/fd | wc -l` and inspect them with `lsof -p <pid>`. Sustained growth can indicate unclosed response bodies, connections, or files.
- A common Go mistake is omitting `defer resp.Body.Close()` after a successful HTTP request. This can prevent connection reuse and leave socket descriptors occupied.
- See [linux/02-file-descriptors-and-io.md](../../10-devops-and-observability/linux/02-file-descriptors-and-io.md).

**How many connections can a server open?**

- There is no general limit of 65,535 incoming connections. Port exhaustion is a different problem, typically affecting outgoing connections to one destination from one source IP.
- A TCP connection is identified by source IP and port plus destination IP and port. Many clients can connect to the same server port, such as 443, because their source endpoints differ.
- Practical limits include
  - File descriptors — each application-held connection needs one, subject to `RLIMIT_NOFILE`.
  - Kernel memory — sockets and their buffers can take several to tens of kilobytes each or more. At a million connections, tens of kilobytes each already means tens of gigabytes.
  - Application memory — a typical Go server uses a goroutine for each connection plus application buffers, depending on its design.
  - Accept and handshake queues — `net.core.somaxconn` and `tcp_max_syn_backlog` affect how well a listener absorbs connection bursts.
  - Connection tracking — firewalls and NAT have separate conntrack table limits that may be reached first.
  - TIME_WAIT — on Linux the endpoint that actively closes commonly holds the connection tuple for around 60 seconds.
- On a client, the ephemeral port range (`net.ipv4.ip_local_port_range`, often around 28,000 ports) can limit concurrent connections from one IP to the same destination address and port. Reuse connections, widen the usable range, or use additional source addresses.
- Tens of thousands may be feasible with ordinary configurations. Hundreds of thousands or a million require appropriate descriptor, memory, buffer, and conntrack budgets. C10M refers to the broader ten-million-connection challenge.
- On Linux the Go network poller uses `epoll` to service many sockets with a small set of OS threads. Application code can still use a straightforward goroutine-per-connection model.
- See [linux/03-tcp-sockets.md](../../10-devops-and-observability/linux/03-tcp-sockets.md).

---

## Security

**How do authentication and authorization differ?**

- Authentication verifies a claimed identity using evidence such as a password, token, certificate, or fingerprint. It answers “Who is making the request?”
- Authorization checks whether that subject may perform a specific action on a specific resource.
- For an identity-based decision, first establish the identity and then evaluate its permissions.
- Identification is the initial claim, such as supplying a username. Authentication verifies the claim.
- In HTTP, 401 Unauthorized means valid authentication credentials are missing. A client might need to refresh an expired token. A 403 Forbidden commonly means the caller lacks permission, so retrying with the same credentials will not help. The historical name of 401 refers to an authentication problem.
- A gateway can authenticate callers. The service usually still needs object-level authorization because access may depend on order ownership, project membership, or an organizational role.
- Authorization models include role-based access control (RBAC), attribute-based access control (ABAC) using subject, resource, and context attributes, and per-object access control lists (ACLs).
- See [authentication/07-authorization-and-rbac.md](../../11-security/authentication/07-authorization-and-rbac.md).

**What authentication methods are available?**

- The classic factors are knowledge (password or PIN), possession (phone, hardware key, or certificate's private key), and inherence (fingerprint or face). Multifactor authentication combines different factor categories.
- Passwords are straightforward to use. Store a salted password hash made with a deliberately expensive algorithm such as Argon2id, scrypt, or bcrypt. A fast hash such as plain SHA-256 makes offline guessing on GPUs far too cheap.
- For sessions, the server issues a random identifier in a cookie with appropriate `HttpOnly`, `Secure`, and `SameSite` settings and stores the session state. This supports immediate revocation but requires shared or coordinated state across instances.
- A signed JWT carries claims a service can validate locally. This avoids a central lookup on every request, but immediate revocation requires additional state or coordination. Short-lived access tokens and refresh tokens limit exposure.
- OAuth 2.0 delegates access to resources, often on a user's behalf. OpenID Connect adds authentication using an `id_token`, enabling sign-in through an external provider.
- With mutual TLS (mTLS), both endpoints present certificates. It is commonly used for service-to-service authentication.
- API keys generally identify a calling application. They can suit internal integrations when securely stored, scoped, and rotated.
- An authenticator app can generate time-based one-time codes (TOTP). SMS is weaker because messages can be intercepted and numbers transferred through SIM swapping.
- WebAuthn and passkeys use a public/private key pair scoped to the relying party. A phishing site on an unrelated domain cannot obtain a valid assertion for the genuine service, making this a phishing-resistant mainstream option.
- Enterprise identity systems also use SAML, LDAP directories, and Kerberos, often as components of organizational single sign-on.
- Match the method to the cost of compromise. An internal tool might use a managed session, while a payment service might also require a second factor and short-lived tokens.
- See [authentication/05-authentication-methods-overview.md](../../11-security/authentication/05-authentication-methods-overview.md) and [authentication/06-jwt.md](../../11-security/authentication/06-jwt.md).

**How do symmetric and asymmetric encryption work?**

- Symmetric encryption uses a shared secret key for encryption and decryption. Examples of authenticated schemes are AES-256-GCM and ChaCha20-Poly1305.
  - Advantage — it is fast, reaching gigabytes per second on suitable hardware, with AES instructions available on many CPUs.
  - Drawback — both endpoints need the secret. If every pair among n participants requires a separate shared key, there are n(n−1)/2 keys to distribute.
- Asymmetric cryptography uses public/private key pairs. Encryption uses a recipient's public key and decryption its private key. Signing uses a private key and verification its public key. RSA supports dedicated encryption and signature schemes, ECDSA and Ed25519 are signature algorithms, and X25519 is for key agreement.
  - Advantage — public keys can be distributed openly once their authenticity is established. Signatures allow public verification and can support nonrepudiation when identity and key custody are established.
  - Drawback — public-key operations can be orders of magnitude more expensive than symmetric operations. Direct public-key encryption also limits the size of a message.
- TLS illustrates a hybrid design.
  1. Certificates and signatures authenticate the server, and an ephemeral key exchange such as ECDHE establishes a shared secret.
  2. Both sides derive symmetric session traffic keys from the secret.
  3. Fast symmetric authenticated encryption protects application traffic.
- An ephemeral exchange provides forward secrecy. Later compromise of the server's long-term key does not reveal previously recorded sessions when their ephemeral secrets are gone.
- Other transformations have different purposes.
  - Hashing (SHA-256 or Argon2) derives a digest without providing a decryption operation to recover the input.
  - Encoding (Base64 or URL encoding) changes the representation and is reversible without a secret. Base64 provides no confidentiality.
- In application code, use established implementations such as `crypto/tls` and authenticated encryption (AEAD), for example AES-GCM. Integrity protection detects tampering that encryption alone might leave unnoticed.
- Obtain keys from a secrets manager and rotate them. Keep secret key material out of repository configuration.
- See [service-to-service-tls/01-tls-termination-re-encryption-and-mtls.md](../../11-security/service-to-service-tls/01-tls-termination-re-encryption-and-mtls.md) and [secrets-management/01-secrets-delivery-options.md](../../11-security/secrets-management/01-secrets-delivery-options.md).
