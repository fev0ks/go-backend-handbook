# Andersen and plata Go Interview Questions and Answers

## Contents

- [Go Language and Runtime](#go-language-and-runtime)
- [Concurrency in Go](#concurrency-in-go)
- [HTTP, Networking, and Data Processing](#http-networking-and-data-processing)
- [Practical Go Exercises](#practical-go-exercises)
- [SQL and PostgreSQL](#sql-and-postgresql)
- [Kafka](#kafka)
- [Caching and Sharding](#caching-and-sharding)
- [Order System Design](#order-system-design)
- [Testing, Troubleshooting, and Engineering Practices](#testing-troubleshooting-and-engineering-practices)
- [Experience, Teams, and Workflows](#experience-teams-and-workflows)
- [Career Questions and Employment Terms](#career-questions-and-employment-terms)

This set contains 120 Go and backend interview questions for Middle+ and Senior candidates. Choose a topic, try answering each question aloud, and then expand “Answer.” Use examples from your own work for questions about experience.

---

## Go Language and Runtime

### 1. What happens when you append to a slice with no spare capacity?

<details>
<summary>Answer</summary>

- Mechanism — If the new length exceeds capacity, `append` allocates a new backing array, copies the existing elements, and adds the new ones. Keep the returned slice, for example `items = append(items, item)`. Other slices that referred to the old array continue to see it.
- Growth — In Go 1.27, when `runtime.growslice` handles nonzero-sized elements, it starts at `newLen` if `newLen > 2 * oldCap`. Otherwise it doubles capacities below 256. From 256 elements onward, it applies `c += (c + 3*256) / 4` using integer division until the candidate capacity `c` can hold `newLen`. The growth factor gradually approaches 1.25.
- Example — Appending one element to a full slice with `cap = 128` gives a candidate of 256. Starting at `cap = 512` gives `512 + (512 + 768) / 4 = 832`. The runtime rounds the allocation in bytes. For `[]int` on arm64 with Go 1.27.4, that candidate of 832 gives an observed `cap = 848`. The language guarantees capacity at least as large as the new length.

[Go specification for append](https://go.dev/ref/spec#Appending_and_copying_slices). [Go runtime source](https://go.dev/src/runtime/slice.go#L326).

See [Slices and append allocation](../../../01-go-core/04-slices.md).

</details>

### 2. When should you preallocate slice capacity?

<details>
<summary>Answer</summary>

- Appending — `make([]T, 0, n)` creates a zero-length slice with room for `n` elements. I fill it using `append`.
- Indexed writes — If I know the length and will fill every element immediately, I use `make([]T, n)` and assign to `s[i]`. Preallocation reduces allocations and copying, while overestimating capacity retains unused memory.
- Common mistake — `s := make([]int, 3)` already contains three zeros. After `s = append(s, 7)` it contains `[0 0 0 7]`. If three is the expected number of matches from a filter, start with `make([]int, 0, 3)` so that only matching elements appear in the result.

See [Slice length, capacity, and preallocation](../../../01-go-core/04-slices.md).

</details>

### 3. How do Go strings handle bytes and Unicode?

<details>
<summary>Answer</summary>

- Representation — A string is an immutable sequence of bytes. `len(s)` counts bytes and `s[i]` returns one byte. The string `"é"` takes two bytes in UTF-8.
- Iteration — `range` returns a byte offset and a `rune`, or code point. A visible character can contain multiple code points, such as a letter with a combining accent. Count grapheme clusters when the feature cares about user-perceived characters.
- Example — `range` over `"A界B"` yields byte offsets `0`, `1`, and `4`. The middle rune occupies three bytes, so `s[:2]` includes only its first byte. The result is a valid Go string containing invalid UTF-8.

See [Go strings, bytes, and runes](../../../01-go-core/07-strings.md).

</details>

### 4. How do you wrap an error while preserving its cause?

<details>
<summary>Answer</summary>

- Context — `fmt.Errorf("load order %s: %w", id, err)` adds the operation and preserves the error chain.
- Handling — `errors.Is` checks for a known cause. `errors.As` finds an error of a given type. I put request or trace IDs in structured logs separately.
- At a layer boundary — If the repository wraps `ErrOrderNotFound`, the HTTP handler can use `errors.Is(err, ErrOrderNotFound)` and return 404. A direct `==` comparison would miss the wrapped error. Wrap a driver-specific error with `%w` only if callers are meant to depend on it.

[errors package](https://pkg.go.dev/errors).

See [Wrapping and handling Go errors](../../../01-go-core/05-error-handling.md).

</details>

### 5. What did a Go map bucket store before Swiss Tables?

<details>
<summary>Answer</summary>

- Go 1.23 implementation — A bucket had eight slots, an array of short hash fragments called `tophash`, areas for keys and values, and a link to an overflow bucket. Some key or value types were stored indirectly.
- Go 1.24 and later — Maps use groups of slots and Swiss Table control bytes. These are runtime details. The language specification defines the `map` contract.
- Lookup — The hash selected a bucket. The runtime checked its `tophash` entries and compared full keys only for candidates. An insertion into a full bucket could add an overflow bucket, giving subsequent lookups another bucket to visit.

[Go 1.23 source](https://github.com/golang/go/blob/go1.23.0/src/runtime/map.go) · [Swiss Tables in Go](https://go.dev/blog/swisstable).

See [Go map buckets before 1.24](../../../01-go-core/map-internals/02-hmap-before-1.24.md).

</details>

### 6. What did Go 1.24 gain from switching maps to Swiss Tables?

<details>
<summary>Answer</summary>

- Lookup — The old implementation could follow a chain of overflow buckets. Swiss Tables inspect groups of slots using compact metadata. A hash fragment identifies candidates for a full key comparison.
- Effect — Grouped checks and denser storage reduce scattered memory accesses. Growth is localized to one table, so an insert can split only a bounded part of the map. Benchmark the improvement for the actual workload.
- Lookup example — In Go 1.24 a group contains eight slots. For a long string key, the runtime checks the short hash fragments for the group together. If one fragment matches, only that candidate needs a full string comparison. A fragment match alone does not establish key equality.

[Swiss Tables in Go](https://go.dev/blog/swisstable).

See [Swiss Tables in Go 1.24](../../../01-go-core/map-internals/01-swiss-tables-since-1.24.md).

</details>

### 7. How does struct field alignment affect memory usage in Go?

<details>
<summary>Answer</summary>

- Layout — The compiler places fields according to alignment requirements and inserts padding. A struct may have trailing padding so elements of an array remain aligned.
- Example — On a typical 64-bit platform, `struct{ A byte; B int64; C byte }` occupies 24 bytes. There are seven padding bytes between `A` and `B` and seven after `C`. Putting `B` first reduces the size to 16 bytes. Verify with `unsafe.Sizeof`, `Alignof`, and `Offsetof` on the target architecture.

[unsafe package](https://pkg.go.dev/unsafe).

See [Struct alignment and padding](../../../01-go-core/08-unsafe-and-low-level.md).

</details>

### 8. How does Go's garbage collector work, and how does it affect performance?

<details>
<summary>Answer</summary>

- Mechanism — The collector traces references from roots such as goroutine stacks and global variables, marks reachable objects, and reclaims unmarked heap memory for reuse. Most work runs concurrently with the application, with short stop-the-world pauses at the boundaries of marking.
- Cost — A higher allocation rate triggers more frequent cycles, and the live object graph determines how much the collector has to scan. Marking consumes CPU, and goroutines that allocate quickly may have to help with it. Both can affect tail latency.
- Tuning — I compare p99, allocations, live heap size, and CPU under equivalent load. A higher `GOGC` generally trades memory for fewer cycles. `GOMEMLIMIT` sets a soft limit on memory managed by the Go runtime.

[Go GC guide](https://go.dev/doc/gc-guide).

See [Go garbage collection](../../../01-go-core/memory-internals/04-garbage-collector.md).

</details>

### 9. How does Go's collector keep pauses short, and what does that cost?

<details>
<summary>Answer</summary>

- Pauses — Concurrent marking lets application code keep running. A write barrier keeps the traversal correct while references change. Short pauses occur around marking.
- Cost — Write barriers, background workers, and assistance from allocating goroutines consume CPU. Go 1.26 enabled Green Tea by default to improve scanning locality.
- Measurement — I measure p99 and throughput alongside CPU and live heap size. A higher `GOGC` generally uses more memory and runs collection less frequently.
- Request latency — A handler may spend very little time in global pauses yet spend part of its own execution helping the collector during allocation. If p99 rises while pauses stay short, look for `runtime.gcAssistAlloc` in a CPU profile and use an allocation profile to locate the temporary objects.

[Go 1.26](https://go.dev/doc/go1.26#runtime) · [Go GC guide](https://go.dev/doc/gc-guide).

See [Concurrent GC, the write barrier, and Green Tea](../../../01-go-core/memory-internals/04-garbage-collector.md).

</details>

### 10. When can sync.Pool reduce allocations?

<details>
<summary>Answer</summary>

- Use case — Get short-lived buffers or similar objects with `Get`. Reset them after use and return them with `Put`. Measure `allocs/op`, retained memory, and garbage collection load.
- Ownership — Give up access to the object after `Put`, including any slice backed by its memory. The pool may discard entries at any time, so the code must be able to allocate a replacement. Drop oversized buffers to avoid retaining them.
- Example — `buf.Bytes()` returns a slice backed by the `bytes.Buffer`. If you enqueue the slice and immediately return the buffer to the pool, its next owner can overwrite the queued data. Copy the bytes or hand the buffer to the consumer and let it return the buffer after writing.

[sync.Pool documentation](https://pkg.go.dev/sync#Pool).

See [Object reuse with sync.Pool](../../../01-go-core/profiling/performance-optimization/02-allocations-buffers-and-pools.md).

</details>

---

## Concurrency in Go

### 1. How does a goroutine differ from an OS thread?

<details>
<summary>Answer</summary>

- Scheduling — The Go runtime schedules many goroutines across OS threads. A goroutine starts with a small stack that can grow. A network operation waiting for I/O usually parks the goroutine through the runtime's network poller.
- Practice — Goroutines are practical for many concurrent operations, while `GOMAXPROCS` controls how many threads can execute Go code simultaneously. Queues and limits help keep goroutine and connection counts manageable.
- Example — While one goroutine waits for network data, the same OS thread can run another ready goroutine. A blocking system call can instead tie up the thread in the kernel. The runtime can hand its right to execute Go code to another thread, so the process can have more OS threads than `GOMAXPROCS`.

[Go runtime internals](https://go.dev/src/runtime/HACKING).

See [Go scheduling and the G–M–P model](../../../01-go-core/runtime-scheduler/01-scheduler-and-preemption.md).

</details>

### 2. How do you synchronize access to shared memory in Go?

<details>
<summary>Answer</summary>

- Mutex — Use one locking protocol for both reads and writes when protecting shared state and multi-field invariants. For example, check a balance and debit it inside the same critical section.
- Atomics — Use them for a counter, a flag, or publishing a pointer to an immutable snapshot. Separate atomic operations do not preserve an invariant that spans several values.
- Publishing configuration — A writer builds a complete routing table and publishes its pointer with one `Store`. A handler calls `Load` once at the start of a request and sees one consistent version of all routes. Nested maps and slices in that version must stay immutable after publication.

[Go memory model](https://go.dev/ref/mem).

See [The Go memory model and data races](../../../01-go-core/concurrency-and-performance/01-memory-model.md) · [Mutexes and atomics](../../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

</details>

### 3. When would you choose a mutex or a channel?

<details>
<summary>Answer</summary>

- Mutex — Use one when several goroutines access shared state and need to preserve an invariant. For example, update a counter in a map under the same lock.
- Channel — Use one to deliver work, return results, transfer ownership, or slow a producer to match capacity. Sending a pointer transfers the pointer value. If the underlying object remains shared, it still needs synchronization.
- Ownership example — A worker fills a `[]byte` and sends it to a writer over a channel. The send copies the slice header. Refilling the same backing array immediately can corrupt the pending write. The worker can wait for the writer to return the buffer or hand over a separate copy.

See [Synchronization primitives in Go](../../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

</details>

### 4. What synchronization primitives does Go have, and how do you choose a mutex?

<details>
<summary>Answer</summary>

- Primitives — `Mutex` and `RWMutex` guard state, `WaitGroup` waits for completion, `Once` runs a function once, `Cond` waits for a condition, atomics operate on individual values, and channels carry data or signals.
- Choice — Start with `Mutex` when the workload is unknown. Benchmark `RWMutex` when many concurrent reads last long enough to offset its overhead. Test under representative load.
- Operation boundary — A `WaitGroup` lets you wait for two workers to finish. If both execute `count++`, their reads and writes can still overlap. Use `atomic.Int64.Add` for an independent counter, or hold one mutex across both updates if the counter must stay consistent with a map entry.

See [Synchronization primitives in Go](../../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

</details>

### 5. How can multiple goroutines use a map safely?

<details>
<summary>Answer</summary>

- Contract — A `map` stores key-value pairs. Goroutines can read a safely published map concurrently if it remains immutable. Concurrent writes require synchronization around access.
- Choice — I usually start with a `map` protected by a `Mutex`. I benchmark `RWMutex` if readers can benefit from concurrent access. I consider `sync.Map` for mostly write-once keys or goroutines working on disjoint key sets.
- Iteration — A `range` loop over a map that writers can change also needs protection. For expensive per-entry work, copy the key-value pairs under the lock and process them after releasing it. If a value contains pointers, the snapshot still refers to the same underlying objects.

[sync package](https://pkg.go.dev/sync#Map).

See [Choosing a concurrent map pattern](../../../01-go-core/map-internals/sync-map/04-practical-patterns.md).

</details>

### 6. How would you fix a race between Get and Set?

<details>
<summary>Answer</summary>

- Protection — Guard the shared map with a single `Mutex`. If contention warrants it, benchmark `RWMutex` with `RLock` in `Get` and `Lock` in `Set`.
- Boundary — A pointer or a slice returned by `Get` may still expose mutable state once the lock is released. Return a copy or store immutable values. Implement compound operations such as check-and-set as a single method under the same lock.
- Lost update — Two calls to `Get` can both return 10. If both callers then run `Set(11)`, one increment is lost even if each method uses a lock. An `Increment` method that holds the lock from read to write lets the second caller see 11 and store 12.

See [Mutexes and critical sections](../../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

</details>

### 7. How can you prevent two goroutines from interleaving their work in a loop?

<details>
<summary>Answer</summary>

- Invariant — If the whole loop must be indivisible, both goroutines acquire the same `Mutex` before the loop and release it afterward. Locking each iteration still permits interleaving between iterations.
- Cost — A long critical section increases wait time. Where possible, prepare data outside the lock and publish the result under it. Acquire multiple locks in a consistent order.
- Execution order — A mutex keeps the two protected loops from interleaving, but either loop can acquire it first. If A must finish before B starts, have A close a `done` channel after its last iteration and have B wait on `<-done` before entering its loop.

See [Mutexes and critical sections](../../../01-go-core/concurrency-and-performance/03-sync-primitives.md).

</details>

### 8. What does an unbuffered channel provide, and when does a large buffer hurt?

<details>
<summary>Answer</summary>

- Synchronization — The sender and receiver rendezvous to transfer a value. The sender waits for a receiver, so a slow consumer immediately slows the producer.
- Buffering — A buffer absorbs short bursts. Under sustained overload, even a large buffer fills. A longer queue also uses more memory and increases the time tasks spend waiting.
- Capacity example — If the queue starts empty, the producer sends 120 jobs/s, and the consumer sustains 100 jobs/s, the backlog grows by 20 jobs/s. A 200-job buffer fills in about 10 seconds. After that the sender has to wait for space.

[Go memory model](https://go.dev/ref/mem#chan).

See [Buffered and unbuffered channels](../../../01-go-core/concurrency-and-performance/02-goroutines-and-channels.md).

</details>

### 9. How does select choose a channel operation?

<details>
<summary>Answer</summary>

- Contract — If multiple cases can proceed, Go chooses one uniformly at random. With no ready case, it runs `default` if present or blocks the goroutine. A case on a `nil` channel can never proceed.
- Implementation — In the general case, the runtime polls channels in a shuffled order, locks them in a consistent order, and registers the goroutine as a waiter when needed. A common use is waiting for a result or `ctx.Done()`.
- Closed channel — Once its buffer drains, a receive immediately returns the zero value and `ok == false`. Leaving that case in a loop makes it permanently ready. When reading from several channels, set the closed channel variable to `nil` so the loop can keep waiting on the others.

[Go specification for select](https://go.dev/ref/spec#Select_statements) · [Go runtime source](https://go.dev/src/runtime/select.go).

See [How select works internally](../../../01-go-core/concurrency-and-performance/02-goroutines-and-channels.md).

</details>

### 10. How does a worker pool work?

<details>
<summary>Answer</summary>

- Model — A fixed or bounded number of workers take tasks from a shared queue. This caps concurrent operations and protects downstream capacity such as a database connection pool.
- Overload — Set a queue limit and decide what happens when it fills, such as waiting with a deadline or rejecting work. Measure queue time separately from processing time.
- Sizing — If each worker holds one database connection and the service reserves eight connections for this workload, eight workers can use the whole budget. Adding more can move the queue into the connection pool. Look for rising connection wait time with no increase in completed jobs per second.

See [Worker pools in Go](../../coding-tasks/concurrency/01-worker-pool.md).

</details>

### 11. How would you cap concurrent Process calls at threads?

<details>
<summary>Answer</summary>

- Worker pool — Start `threads` workers. Each worker reads from a shared `jobs` channel and calls `Process` synchronously, picking up its next task only after finishing the current one.
- Shutdown — The producer closes `jobs` after the last send, and the coordinator waits for workers to finish. With multiple producers, one coordinator waits for all senders before closing the channel. Both channel operations and `Process` should honor cancellation when the job can be cancelled.
- Checking the bound — With `threads = 2` and three jobs, the third job may already be queued, but its `Process` call starts only after one of the first two returns. Writing `go Process(job)` inside the worker would let it fetch another job immediately and defeat the limit. Reject `threads <= 0` before starting.

See [Worker pools in Go](../../coding-tasks/concurrency/01-worker-pool.md).

</details>

### 12. How would you implement a semaphore with a channel and support cancellation?

<details>
<summary>Answer</summary>

- Permit — Create `sem := make(chan struct{}, limit)` with a positive capacity. Sending acquires a slot and receiving releases it. Put the acquire in a `select` alongside `ctx.Done()`.
- Behavior — Check `ctx.Err()` before running the work because `select` may choose the semaphore when both cases are ready. Pass the context to the worker. To cap goroutines too, acquire before spawning or use a fixed worker pool.

```go
func withSlot(ctx context.Context, sem chan struct{}, run func(context.Context) error) error {
    select {
    case sem <- struct{}{}:
        defer func() { <-sem }()
    case <-ctx.Done():
        return ctx.Err()
    }
    if err := ctx.Err(); err != nil {
        return err
    }
    return run(ctx)
}
```

See [Semaphore and cancellation exercise](../../coding-tasks/code-review/07-batch-with-semaphore.md).

</details>

### 13. Why can summing values from a channel hang, and how does WaitGroup help?

<details>
<summary>Answer</summary>

- First version — `for range` waits for values or for the channel to close. After all senders exit, the next receive waits indefinitely, and the runtime may report a deadlock.
- Second version — The coordinator waits for all senders and closes the channel while the main goroutine keeps reading. `rand.Int()` can still produce a huge send count, so bound the range and check whether the sum fits its type. In the original question, the print statement is commented out.
- Why wait in another goroutine — If the main goroutine calls `Wait` before it starts reading, senders can fill the buffer and block on their next send. They never reach `Done`, and the reader never reaches `range`. Doing `Wait` and `close` in a separate goroutine breaks the cycle.

```go
func sumRandom() int {
    values := make(chan int, 1000)
    var senders sync.WaitGroup
    senders.Add(100)
    for i := 0; i < 100; i++ {
        go func() {
            defer senders.Done()
            n := rand.Intn(100)
            for j := 0; j < n; j++ {
                values <- n
            }
        }()
    }
    go func() {
        senders.Wait()
        close(values)
    }()

    total := 0
    for n := range values {
        total += n
    }
    return total
}
```

See [Channel closure rules](../../../01-go-core/concurrency-and-performance/02-goroutines-and-channels.md) · [Fan-in with multiple senders](../../coding-tasks/concurrency/03-fan-in-fan-out.md).

</details>

### 14. When does a goroutine leak?

<details>
<summary>Answer</summary>

- Cause — It is no longer needed but is still waiting for an operation that will never finish. Examples include a send after the receiver has gone away or a read from a channel no one will close.
- Prevention — Give each goroutine an owner and an exit path, such as channel closure, cancellation, or an operation deadline. Investigate growth with `runtime.NumGoroutine` and a goroutine profile from `pprof`.
- Example — A handler returns after receiving the first result. The other workers are now stuck sending on an unbuffered channel. If the handler calls `cancel()` on exit and each worker selects between sending and `<-ctx.Done()`, those senders can exit too.

See [Diagnosing goroutine leaks](../../../01-go-core/profiling/04-goroutine-concurrency-profiling.md).

</details>

### 15. Why pass a context in Go?

<details>
<summary>Answer</summary>

- Purpose — A context carries cancellation, deadlines, and request-scoped values down a call chain. For example, an HTTP handler passes `r.Context()` to `QueryContext` and to outbound HTTP requests.
- Lifecycle — Cancellation propagates from parent to child. When I create a context with `WithTimeout`, I defer its cancel function. Cancellation is cooperative, so callees must respond to it.
- Deadline budget — If the request has 80 ms left, a child created with a 200 ms timeout still expires with its parent. A retry against the dependency spends what remains of the same budget. Using `context.Background()` inside the repository would break that link.

[context package](https://pkg.go.dev/context).

See [The context contract and cancellation propagation](../../../01-go-core/concurrency-and-performance/04-context-patterns.md).

</details>

### 16. How do you use context deadlines and cancellation for requests and background jobs?

<details>
<summary>Answer</summary>

- Requests — Start with `r.Context()`, derive a context with a shorter timeout using `WithTimeout` for a downstream call, pass the context to the database or HTTP client, and call `cancel` when done. Use `errors.Is` to distinguish cancellation from deadline expiry.
- Propagation — Pass the derived context to all related goroutines and outbound calls. A client disconnect cancels the incoming request context. `WithCancel` can stop related operations after an error. Include `Done()` in channel waits, wait for owned goroutines to exit, and close resources.
- Background jobs — A long-lived worker uses a service-owned parent context. Give each job its own deadline. If work must outlive the HTTP response, persist it in a durable queue and process it independently.

[context package](https://pkg.go.dev/context).

See [HTTP request context and timeouts](../../../01-go-core/concurrency-and-performance/04-context-patterns.md).

</details>

### 17. Can you learn about the first errgroup error before every task finishes?

<details>
<summary>Answer</summary>

- Contract — `errgroup.WithContext` cancels its derived context on the first error. `Wait` returns that error after all started functions exit.
- Practice — Pass the context through every call and make blocking operations interruptible. If the caller needs immediate notification, publish the error through a separate channel and keep an owner responsible for waiting and cleanup.
- Example — One task returns a database error while another is waiting for an HTTP response. The group's `ctx.Done()` is already signaled. An HTTP call using that context can exit on cancellation. If it ignores cancellation, `Wait` still waits for it. The parent canceling can also close `Done()`.

[errgroup package](https://pkg.go.dev/golang.org/x/sync/errgroup).

See [errgroup and first-error exercise](../../coding-tasks/code-review/08-errgroup-aggregator.md).

</details>

---

## HTTP, Networking, and Data Processing

### 1. What guarantees do TCP and UDP provide?

<details>
<summary>Answer</summary>

- TCP — A connection with an ordered byte stream, retransmission, flow control, and congestion control. The application defines message boundaries.
- UDP — Datagrams preserve message boundaries. Delivery, ordering, and deduplication are left to the application. This fits transport protocols such as QUIC and events that quickly lose their value.
- Example — After two TCP writes of `"ab"` and `"cd"`, a receiver might read `"abcd"` at once or just `"a"` on its first read. A protocol can prefix each message with its length and read the body with `io.ReadFull`. UDP preserves the boundaries of delivered datagrams, but either datagram can be lost.

See [TCP mechanics](../../../08-networking-and-api/protocols/01-transport/01-tcp-mechanics.md) · [UDP guarantees and limitations](../../../08-networking-and-api/protocols/01-transport/02-udp.md).

</details>

### 2. What principles guide API design?

<details>
<summary>Answer</summary>

- Contract — Define use cases, resource boundaries, methods, status codes, errors, filtering, and pagination. Set compatibility rules and publish an OpenAPI specification for an HTTP API.
- Behavior — Account for authorization, limits, and deadlines. Define an idempotency key and its lifetime for retriable writes. Check the contract for successes and dependency failures.
- Creating an order — A client loses the response to `POST /orders` and retries the same request with the same key. To return the original order ID, the service records the key and the order atomically. Define what happens if the client reuses that key with a different body, for example an HTTP 409 response.

See [API design principles](../../../08-networking-and-api/api-design/01-principles.md).

</details>

### 3. How does middleware work with net/http?

<details>
<summary>Answer</summary>

- Composition — A `func(http.Handler) http.Handler` takes the next handler and runs logic before or after calling it. That supports logging, metrics, authentication, and panic recovery.
- Ordering — Place logging outside recovery when the log needs to see the final HTTP status after a panic. Test the actual chain and pass the request context downstream.
- Request flow — In `logging(auth(handler))`, logging starts first. If `auth` rejects a request, it writes 401 and returns without calling `handler`. Control still returns to `logging`, so rejected requests appear in metrics alongside successful ones.

```go
func addHeader(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("X-Content-Type-Options", "nosniff")
        next.ServeHTTP(w, r)
    })
}
```

See [Middleware chains in net/http](../../../08-networking-and-api/protocols/02-http/02-server-in-go.md).

</details>

### 4. How would you organize startup, shutdown, and middleware for a Go HTTP service?

<details>
<summary>Answer</summary>

- Startup — Assemble dependencies, the router, and an `http.Server` with appropriate timeouts in `run`. Start `ListenAndServe` so a coordinator can wait for an error or a signal. `http.ErrServerClosed` is expected during shutdown. A port binding error should cause a clear startup failure.
- Shutdown — Stop accepting traffic and call `Shutdown` with a separate context. Wait for it and define what happens when the deadline expires. Stop background work and close hijacked connections separately. If handlers should finish cleanly, keep their parent context alive until draining completes.
- Composition — Wrap the router with layers that implement `http.Handler`. Outer logging records the final status. Inner recovery catches a panic and can return 500 before the headers have gone out. Test middleware and handlers with `httptest` and verify lifecycle behavior by starting and shutting down a test server.

[HTTP shutdown in Go](https://pkg.go.dev/net/http#Server.Shutdown).

See [Building an HTTP server in Go](../../../08-networking-and-api/protocols/02-http/02-server-in-go.md).

</details>

### 5. How would you implement graceful shutdown in a Go service?

<details>
<summary>Answer</summary>

- Stop intake — Handle `SIGTERM` through `signal.NotifyContext`, mark the instance unready, and stop accepting new requests and jobs.
- Drain — Call `Server.Shutdown` with a separate deadline, let active requests finish, and stop workers separately. Apply the service's forced shutdown policy if the deadline expires. Close connections taken over through `Hijack` separately.
- Cleanup order — An active handler may still need to write its result to the database. Close the connection pool after the handlers and workers that use it have finished. Give `Shutdown` a fresh deadline derived from a live parent because the signal context has already been canceled.

[HTTP shutdown in Go](https://pkg.go.dev/net/http#Server.Shutdown).

See [Graceful HTTP server shutdown](../../../08-networking-and-api/protocols/02-http/02-server-in-go.md).

</details>

### 6. What happens to requests if the process exits immediately?

<details>
<summary>Answer</summary>

- Clients — An in-flight request may see a dropped connection, a partial response, or a proxy error.
- Data — A committed write may survive even if the client never received confirmation. Use the idempotency key to recognize a retry of the same operation. `SIGKILL` gives the process no opportunity to drain.
- Example — The service commits an order and exits before writing the HTTP response. The client sees a broken connection and retries the `POST` with its original key. If the order and key were committed in the same transaction, another service instance can return the existing order ID.

See [Draining in-flight requests](../../../08-networking-and-api/protocols/02-http/02-server-in-go.md) · [Idempotent HTTP retries](../../../08-networking-and-api/protocols/05-integration-patterns/02-idempotency.md).

</details>

### 7. How would you choose between JSON and Protobuf?

<details>
<summary>Answer</summary>

- JSON — A text format that people can read directly and that fits public HTTP APIs. OpenAPI or JSON Schema can describe its structure. Field names are repeated in messages.
- Protobuf — A binary format with numbered fields and usually generated types. It fits internal RPC and high-volume streams. Benchmark speed and size on your data. Keep field numbers stable and reserve removed numbers when evolving a schema.
- Compatibility — Suppose the old string field `email` used number 3. If a new string field `display_name` reuses 3, an old client can interpret a display name as an email address. Give the new field an unused number and mark the deleted number 3 as `reserved`.

[Protobuf schema evolution](https://protobuf.dev/programming-guides/proto3/#updating).

See [Protobuf and code generation](../../../03-go-libraries-and-ecosystem/grpc/01-protobuf-and-codegen.md) · [How to benchmark formats and codecs](../../../01-go-core/profiling/performance-optimization/04-unsafe-and-serialization.md).

</details>

### 8. When would you use json.Unmarshal or json.Decoder?

<details>
<summary>Answer</summary>

- `Unmarshal` — Decodes an existing `[]byte` and expects one complete JSON value. It fits a bounded message already in memory.
- `Decoder` — Reads from an `io.Reader` and can decode successive values or traverse an array with `Token` and `More`. In an HTTP API, limit the request body. For a strict contract, use `DisallowUnknownFields` and require the second `Decode` to return `io.EOF`.
- Pitfall — The body `{} {}` contains two JSON values. The first `Decode` succeeds after reading just one, so a single call would accept the extra data. Likewise, `Decode(&items)` still builds the entire slice for a large array. Decode one element at a time to bound memory use.

[encoding/json package](https://pkg.go.dev/encoding/json#Decoder).

See [JSON decoding in Go](../../../02-go-stdlib-and-tools/02-encoding-json.md).

</details>

### 9. How would you speed up JSON serialization in Go?

<details>
<summary>Answer</summary>

- Measurement — Start with `-benchmem` and profiles using representative data shapes. Typed structs, fewer conversions, and smaller responses often help.
- Memory — Use an `Encoder` to send successive values to an `io.Writer` as they become available. A single huge object can still require a large buffer. Evaluate pools or specialized encoders for allocations, correctness, and compatibility.
- Example of extra work — A handler that calls `json.Marshal`, converts the bytes to a string, and writes the string can write the original `[]byte` directly to the `ResponseWriter` and check the write error. Benchmark the same response and compare `ns/op`, `B/op`, and `allocs/op`.

See [Measuring codec performance](../../../01-go-core/profiling/performance-optimization/04-unsafe-and-serialization.md).

</details>

### 10. How do you stream data efficiently between io.Reader and io.Writer?

<details>
<summary>Answer</summary>

- Contracts — `Read(p)` can return data and an error together, so process `p[:n]` before handling the error. `Write(p)` returns the number of bytes written and must return a non-nil error when `n < len(p)`.
- Composition — `io.Copy(dst, src)` transfers data between files, sockets, buffers, and other streams. A `bytes.Buffer` destination retains the result in memory. Optimized paths can use `WriterTo` and `ReaderFrom`. Check both the number of bytes copied and the error, including after partial transfers.
- Limits — Set deadlines, size limits, and ownership of closing separately. `io.Copy` accepts no context and leaves both streams open. A limited reader stops at the limit, so detecting oversized input requires an additional check.

[io package](https://pkg.go.dev/io).

See [Streaming I/O in Go](../../../02-go-stdlib-and-tools/05-io-and-bufio.md).

</details>

### 11. How would you process a large CSV without loading it all into memory?

<details>
<summary>Answer</summary>

- Reading — Open the file and loop over `csv.Reader.Read()` until `io.EOF`. Handle other errors according to the import policy. The parser understands quoted fields and line breaks inside records.
- Memory — Process each record immediately or in small batches. Bound the queue when using workers. With `ReuseRecord` enabled, copy a record before handing it to another worker.
- Record boundaries — A quoted CSV field may contain a newline. Splitting the file into lines before dispatching to workers can turn one record into two jobs. Let one `csv.Reader` identify complete records and dispatch those records to the workers.

[encoding/csv package](https://pkg.go.dev/encoding/csv#Reader).

See [Streaming CSV into PostgreSQL](../../../06-databases/database-systems-catalog/postgresql/highload-scenarios/01-bulk-insert.md).

</details>

---

## Practical Go Exercises

### 1. How would you increment only the first occurrence of each int in a mixed slice?

<details>
<summary>Answer</summary>

- Algorithm — Use a type assertion for the exact type `int`. Record the original number in `seen` before changing the element. A collision with a previously incremented value therefore leaves the counts correct.
- Result — The update is in place. Average time is O(n), and space is O(k) for k distinct integers. The sample produces `[4 "a" 8 "b" 1 3 5]`, with three first occurrences and two duplicates. With `delta == 0`, the first counter still counts processed first occurrences.

```go
func IncrementUniqueIntsInMixed(xs []any, delta int) ([]any, int, int) {
    seen := make(map[int]struct{})
    updated, duplicates := 0, 0
    for i, item := range xs {
        n, ok := item.(int)
        if !ok {
            continue
        }
        if _, exists := seen[n]; exists {
            duplicates++
            continue
        }
        seen[n] = struct{}{}
        xs[i] = n + delta
        updated++
    }
    return xs, updated, duplicates
}
```

See [Interfaces and type assertions](../../../01-go-core/03-interfaces-method-sets-and-nil.md).

</details>

### 2. How would you remove from one sorted list all values present in another?

<details>
<summary>Answer</summary>

- Algorithm — Walk the first list and advance a pointer in the second while its value is smaller than the current value. Skip matches. Leave the pointer in place on a match so repeated occurrences are also excluded.
- Complexity — O(n + m) time, O(1) auxiliary state, and up to O(n) space for the result.
- Duplicate case — For `[1, 2, 2, 3]` and exclusions `[2]`, the result is `[1, 3]`. Advancing the second pointer after the first match would let the second `2` through. Both input lists must be sorted in nondecreasing order.

```go
func excludeSorted(values, excluded []int) []int {
    result := make([]int, 0, len(values))
    j := 0
    for _, value := range values {
        for j < len(excluded) && excluded[j] < value {
            j++
        }
        if j == len(excluded) || excluded[j] != value {
            result = append(result, value)
        }
    }
    return result
}
```

See [Two-pointer algorithms](../../../16-algorithms-and-data-structures/02-two-pointers-and-sliding-window.md).

</details>

### 3. How would you reverse a letter substitution defined by a lookup table?

<details>
<summary>Answer</summary>

- Invertibility — Build a mapping from output letters to input letters. If two inputs produce the same output, recovering the original requires more information. If characters outside the table pass through unchanged, all replacement letters must also belong to the substitution alphabet.
- Decoding — Iterate over the string by `rune` and use a reverse mapping when one exists. For a table with k entries and a string with n code points, expected time is O(k + n).
- Ambiguity — If the only mapping is `a → b` and other characters pass through unchanged, both `a` and `b` encode as `b`. The table `a → b, b → a` is reversible because each output has exactly one possible input.

```go
func reverseAlphabet(forward map[rune]rune) (map[rune]rune, error) {
    reverse := make(map[rune]rune, len(forward))
    for from, to := range forward {
        if _, exists := reverse[to]; exists {
            return nil, fmt.Errorf("ambiguous output %q", to)
        }
        if _, substituted := forward[to]; !substituted {
            return nil, fmt.Errorf("output %q collides with an unchanged rune", to)
        }
        reverse[to] = from
    }
    return reverse, nil
}

func decodeSubstitution(text string, reverse map[rune]rune) string {
    var result strings.Builder
    result.Grow(len(text))
    for _, r := range text {
        if original, ok := reverse[r]; ok {
            r = original
        }
        result.WriteRune(r)
    }
    return result.String()
}
```

See [Iterating Unicode strings by rune](../../../01-go-core/07-strings.md).

</details>

---

## SQL and PostgreSQL

### 1. How would you choose between a relational and a NoSQL database?

<details>
<summary>Answer</summary>

- Relational — A good fit when data has relationships and you need joins, constraints, or transactions across rows. Orders and payments with explicit relationships are one example.
- NoSQL — A family of models. A document store may suit whole-document reads. A key-value store may suit access by key. Verify the specific product's transaction, consistency, and indexing guarantees against the queries and operational costs.
- Access pattern — A user profile is convenient to read as one document. If a plan name is copied into every profile, a rename that must appear immediately for everyone now requires coordinated updates or versioning. A separate plan record referenced by ID makes renames easier at the cost of another lookup.

See [Comparison of database models](../../../06-databases/database-systems-catalog/01-comparison-table.md).

</details>

### 2. What do the first three normal forms mean?

<details>
<summary>Answer</summary>

- First normal form — Store values from defined domains without repeating groups. For example, represent order lines as rows in `order_items`.
- Second normal form — Each non-key attribute depends on each candidate key in full. With a key of `(order_id, line_no)`, the order date depends only on `order_id` and belongs in `orders`.
- Third normal form — For each nontrivial functional dependency `X → A`, either `X` is a superkey or `A` is part of some candidate key. For example, the current address determined by `customer_id` belongs in `customers`. An address as it was at purchase has a distinct meaning and can be stored with the order.

See [Relational schema normalization](../../../06-databases/database-systems-catalog/postgresql/00-sql-basics-and-syntax.md).

</details>

### 3. How does an ordinary view differ from a materialized view?

<details>
<summary>Answer</summary>

- View — Stores a query definition. The database reads the underlying data according to the transaction snapshot. This can provide a stable interface and simplify queries.
- Materialized view — Stores query results. In PostgreSQL, update them with `REFRESH MATERIALIZED VIEW`. This can speed up repeated expensive reads in exchange for storage, refresh cost, and staleness.
- Example — A report totals yesterday’s sales. An ordinary view aggregates the sales visible to the query. A materialized view serves the saved total. If a sale is corrected after the report was refreshed, the correction appears at the next refresh.

[PostgreSQL materialized views](https://www.postgresql.org/docs/18/rules-materializedviews.html).

</details>

### 4. How would you query employees and their direct managers?

<details>
<summary>Answer</summary>

- Query — Self-join the employee table. `LEFT JOIN` retains employees without a manager and returns `NULL` on the right side.
- Constraint — Use a unique `id` so that an employee doesn't appear multiple times. If row order matters, specify `ORDER BY`.
- Example result — Anna has `head_id = NULL`, and Boris's `head_id` points to Anna. The query returns `(Anna, NULL)` and `(Boris, Anna)`. An `INNER JOIN` would omit Anna's row because she has no matching manager on the right.

```sql
SELECT employee.name AS employee_name,
       manager.name AS manager_name
FROM staff AS employee
LEFT JOIN staff AS manager
    ON manager.id = employee.head_id;
```

See [Self-join example](../../../06-databases/database-systems-catalog/postgresql/00-sql-basics-and-syntax.md).

</details>

### 5. Where does PostgreSQL get the estimates shown by EXPLAIN?

<details>
<summary>Answer</summary>

- Plan — `EXPLAIN` shows selected scan, join, and sort operations, with estimated row counts and costs. The planner uses table and column statistics such as value distributions, along with cost settings.
- Execution — `EXPLAIN ANALYZE` runs the statement and adds measurements. With `UPDATE` or `DELETE`, account for the actual data changes and other side effects.
- Where `rows` comes from — Suppose the planner estimates 100,000 rows in a table and its statistics put the share of `status = 'pending'` at 2%. It expects about 2,000 rows to pass the filter. A bulk status update can leave that estimate out of date until statistics are collected again.

[PostgreSQL EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html).

See [Reading an EXPLAIN plan](../../../06-databases/database-systems-catalog/postgresql/03-query-planning.md).

</details>

### 6. Why can EXPLAIN estimates differ from EXPLAIN ANALYZE results?

<details>
<summary>Answer</summary>

- Comparison — Compare estimated and actual `rows` at the first plan node where they diverge, and account for `loops`. Planner costs use abstract units. Actual execution time is measured in milliseconds.
- Diagnosis — Check for stale statistics, skew, and correlation between columns. Depending on the cause, run `ANALYZE`, adjust the statistics target, or collect extended statistics. `BUFFERS` and loop counts show how expensive a bad estimate was.
- Example — The inner node of a nested loop shows an estimate of `rows=2` and reports `actual rows=20 loops=100`. The per-execution estimate is low by a factor of ten. Across executions the node returned about `20 × 100 = 2,000` rows. Next, inspect its filter and the pages it had to read.

[PostgreSQL EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html).

See [EXPLAIN ANALYZE and BUFFERS](../../../06-databases/database-systems-catalog/postgresql/03-query-planning.md).

</details>

### 7. How do you refresh PostgreSQL planner statistics manually?

<details>
<summary>Answer</summary>

- Command — `ANALYZE orders;` refreshes table statistics. `ANALYZE orders (customer_id, status);` targets specific columns. `VACUUM (ANALYZE) orders;` combines this with cleanup of dead row versions.
- Validation — Compare estimated `rows` and actual rows in the plan afterward. For related columns, consider `CREATE STATISTICS` followed by `ANALYZE`.
- After an import — If a bulk load changed the status distribution, run `ANALYZE orders` before an expensive report. Naming two columns in `ANALYZE` refreshes individual column statistics. To estimate frequent pairs together, use `CREATE STATISTICS order_pairs (mcv) ON customer_id, status FROM orders` and then `ANALYZE orders`.

[PostgreSQL ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html).

See [Planner statistics and ANALYZE](../../../06-databases/database-systems-catalog/postgresql/03-query-planning.md).

</details>

### 8. What PostgreSQL index types would you use in practice?

<details>
<summary>Answer</summary>

- Common methods — B-tree supports comparisons, ranges, and ordering. Hash supports equality. GIN supports operations such as array membership, full-text search, and certain `jsonb` queries.
- Specialized methods — GiST suits cases such as geometric data and ranges. SP-GiST partitions the search space for suitable operator classes. BRIN stores compact summaries of page ranges and works well when values correlate with physical order.
- Choice — Start with the query operator and operator class, then check read and maintenance cost. Partial and composite indexes describe forms that can be combined with an appropriate access method.
- Example — For `WHERE customer_id = $1 ORDER BY created_at DESC LIMIT 20`, a B-tree on `(customer_id, created_at DESC)` can locate one customer's orders and stop after the first 20 matches. Searching descriptions for a word uses a different operator and index, such as GIN on a `tsvector`.

[PostgreSQL index types](https://www.postgresql.org/docs/18/indexes-types.html).

See [PostgreSQL index types](../../../06-databases/database-systems-catalog/postgresql/02-indexes.md).

</details>

### 9. Why does PostgreSQL use a B-tree for disk-based indexing?

<details>
<summary>Answer</summary>

- Pages — A node fits many keys and pointers, which gives the tree high fan-out and low depth. A lookup needs fewer page accesses than in a binary tree with two children and scattered nodes.
- Ranges — Once the starting key is found, PostgreSQL can scan ordered leaf pages. This helps with range queries and with returning rows in index order.
- Range example — To find keys from 100 through 120, descend once to the first key at least 100, then follow the ordered entries to the end of the range. If the query also needs columns absent from the index, it must fetch them from the table.

[PostgreSQL B-tree indexes](https://www.postgresql.org/docs/18/btree.html).

See [B-tree internals](../../../06-databases/database-systems-catalog/postgresql/02-indexes.md).

</details>

### 10. What is a partial index, and when is it useful?

<details>
<summary>Answer</summary>

- Mechanics — A partial index contains rows satisfying its `WHERE` predicate. For example, `CREATE INDEX ON jobs (created_at) WHERE status = 'pending'` indexes the queue of pending jobs.
- Trade-off — When few rows qualify, the index is smaller and cheaper to maintain. PostgreSQL uses it when it can infer the predicate from the query. A generic plan for a parameterized query may be unable to do that.
- Query — `WHERE status = 'pending' ORDER BY created_at LIMIT 1` can use this index to find the oldest pending job. Once the status changes to `done`, the new row version no longer qualifies. A query for completed jobs needs a different access path.

[PostgreSQL partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html).

See [Partial indexes](../../../06-databases/database-systems-catalog/postgresql/02-indexes.md).

</details>

### 11. How would you choose a composite index and diagnose deteriorating performance?

<details>
<summary>Answer</summary>

- Choice — Start with actual filters and ordering. For `WHERE tenant_id = $1 AND status = $2 ORDER BY created_at DESC LIMIT 50`, test a B-tree on `(tenant_id, status, created_at DESC)`. Other query patterns may call for a different column order.
- Diagnosis — Compare actual plans and index sizes. Check statistics, page visibility, dead row versions, and long-running transactions. Data changes, plan changes, or index bloat from updates can all hurt performance.
- Remediation — Address the cause by refreshing statistics, tuning autovacuum, or rebuilding a bloated index with `REINDEX CONCURRENTLY`. Recheck query performance and write cost.

[PostgreSQL multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html).

See [Multicolumn indexes and index bloat](../../../06-databases/database-systems-catalog/postgresql/02-indexes.md).

</details>

### 12. What types of locks does PostgreSQL provide?

<details>
<summary>Answer</summary>

- Table-level locks — Reads acquire `ACCESS SHARE`. Some DDL takes `ACCESS EXCLUSIVE`, which conflicts even with a plain `SELECT`.
- Row-level locks — `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, and `FOR KEY SHARE` protect rows against conflicting operations. Multiversion concurrency control (MVCC) lets ordinary reads see the appropriate version.
- Diagnosis — Advisory locks follow application conventions. PostgreSQL uses predicate locks at `SERIALIZABLE` to help detect conflicts. To trace wait chains, I use `pg_locks`, `pg_stat_activity`, and `pg_blocking_pids`.
- Two sessions — The first transaction runs `SELECT ... FOR UPDATE` on one order. A plain `SELECT` in another transaction at `READ COMMITTED` can still see the last committed version. An `UPDATE` on that row waits for the first transaction to end. Keep the status check and change together in one short transaction.

[PostgreSQL locking](https://www.postgresql.org/docs/18/explicit-locking.html).

See [PostgreSQL transactions and locking](../../../06-databases/database-systems-catalog/postgresql/04-transactions-and-locking.md).

</details>

### 13. What does partitioning make easier in PostgreSQL?

<details>
<summary>Answer</summary>

- Read and maintenance operations — A filter on the partition key can let PostgreSQL prune irrelevant partitions. You can maintain or archive a partition independently.
- Retention — Detach or drop an old partition as a unit to avoid row-by-row deletion. Account for DDL locks. The benefit depends on how well partition boundaries match your queries and retention policy.
- Boundary example — With monthly partitions on `created_at`, the predicate `created_at >= DATE '2026-03-01' AND created_at < DATE '2026-04-01'` selects the March partition. Filtering only by `customer_id` gives no such pruning condition and can touch every month. Inspect the scanned partitions in `EXPLAIN`.

[PostgreSQL table partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html).

See [Partition maintenance and retention](../../../06-databases/database-systems-catalog/postgresql/05-partitioning.md).

</details>

### 14. How can you reclaim disk space without the prolonged exclusive lock of VACUUM FULL?

<details>
<summary>Answer</summary>

- Table — `pg_repack` rebuilds the table, taking brief exclusive locks at specific stages. Check privileges, a primary key or a suitable `NOT NULL` unique key, and disk space for the copy.
- PostgreSQL 19 — Built-in `REPACK (CONCURRENTLY)` takes its exclusive lock during the final swap. Check key, disk space, and snapshot requirements. A transaction using an older snapshot can see the table as empty.
- Alternatives — If only the index is bloated, consider `REINDEX CONCURRENTLY`. Regular `VACUUM` makes most freed space available for reuse and can sometimes return empty pages at the end of the table to the OS.

[pg_repack documentation](https://reorg.github.io/pg_repack/) · [REPACK in PostgreSQL 19](https://www.postgresql.org/docs/19/sql-repack.html).

See [VACUUM and table bloat](../../../06-databases/database-systems-catalog/postgresql/01-mvcc-and-vacuum.md).

</details>

### 15. How would you discuss a PostgreSQL optimization you worked on?

<details>
<summary>Answer</summary>

- Symptoms — “[Query] showed an increase in [p95 latency or read volume]. I used `EXPLAIN (ANALYZE, BUFFERS)` to find [costly plan node].”
- Change and validation — “I added [index] or rewrote the query to match its filters and sort order. I compared plans and metrics under similar load and checked the cost to writes.” Mention partitioning when access patterns or retention actually benefit from it.
- Worked example — A customer's recent-orders query reads many rows and sorts them before `LIMIT 20`. A testable hypothesis is that `(customer_id, created_at DESC)` will supply the requested order directly. In your own account, say whether the sort disappeared and how page reads and latency changed.

See [PostgreSQL query performance tuning](../../../06-databases/database-systems-catalog/postgresql/08-performance-tuning.md).

</details>

---

## Kafka

### 1. How would you explain Kafka in a minute?

<details>
<summary>Answer</summary>

- Model — Kafka stores events in a distributed log. Producers write to topic partitions, and consumers read at positions called offsets. Each consumer group tracks its own position.
- Use case — Teams can process the same event stream independently. A lagging consumer can catch up within the retention window. I monitor lag, key distribution, redelivery, and compatibility between event versions.
- Example — Billing and analytics consume `OrderCreated` in different groups. Analytics can pause and resume from its own saved position while the data is retained. A billing offset commit neither deletes the event nor advances analytics.

See [Kafka architecture and core concepts](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 2. What is a Kafka partition, and can a topic have none?

<details>
<summary>Answer</summary>

- Log — A partition stores an ordered sequence of records. Each record has an offset within that partition. A topic needs at least one partition. Replicas copy a specific partition's log.
- Parallelism — Partitions can be processed independently. Kafka guarantees record order within each partition.
- Choosing a key — With stable key-based partitioning, events for one order land in one partition. Its log preserves the sequence `Created → Paid` for that order. If the consumer dispatches both events to separate workers, the database write for `Paid` can still finish first.

See [What a Kafka partition stores](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 3. How do Kafka's components, rebalancing, and ordering fit together?

<details>
<summary>Answer</summary>

- Data flow — A producer writes to the partition leader, replicas copy the log, and consumers read by offset. Brokers serve the data, and a group coordinator helps manage partition assignment.
- Rebalancing — Membership or subscription changes can move partitions between members. On revocation, coordinate outstanding work and offset commits.
- Ordering — Kafka orders records within a partition. Use the same key for related events and preserve the order of effects during processing. Across partitions there is no global order.
- Partition handoff — Record 40 is still in flight while record 41 has finished in parallel. Committing 42 as the next offset makes the new owner start at 42 and skip unfinished record 40. Advance the offset only past a contiguous sequence of completed records.

[Kafka design](https://kafka.apache.org/42/design/).

See [Kafka rebalancing and message ordering](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 4. How does a Kafka consumer group assign three partitions to two members?

<details>
<summary>Answer</summary>

- Assignment — In a standard consumer group, each partition is assigned to one member at a time. With a balanced assignment for a single topic, one member gets two partitions and the other gets one.
- Changes — Membership or subscription changes can alter the assignment. Worker goroutines can process work in parallel, with ordering and offset commits coordinated per partition.
- Limit — With three partitions, adding a third consumer can give each consumer one partition. A fourth consumer subscribed only to this topic gets none. If almost all traffic goes to one partition, more group members alone cannot spread that load.

See [Consumer group partition assignment](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 5. How do Kafka delivery guarantees relate to producer settings?

<details>
<summary>Answer</summary>

- Semantics — At-most-once permits loss. At-least-once permits repeats. Exactly-once describes an observable effect that occurs once within a defined boundary.
- Producer — I enable idempotence so a producer retry after a network failure does not create a duplicate record. I use transactions and a `transactional.id` for an atomic write across batches or topic partitions.
- Boundary — In a Kafka-to-Kafka pipeline, the same transaction commits output records and input offsets. Downstream consumers read with `read_committed`. External databases and payment providers need their own idempotency mechanisms.
- Lost acknowledgment — The broker writes an event, but the reply never reaches the producer. An idempotent producer can retry that send without appending a second record. If the application makes a new send for the same order, recognizing the business duplicate still requires an event identity.

[Kafka delivery guarantees](https://kafka.apache.org/42/design/).

See [Kafka delivery semantics](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 6. How do you achieve an exactly-once effect on the consumer side?

<details>
<summary>Answer</summary>

- Within Kafka — Disable automatic offset commits. Commit input offsets and output records in the same Kafka transaction. Set `read_committed` when reading transactional records. If processing fails before commit, it can run again, and consumers won't see uncommitted output.
- External database — Record the event ID and apply the business change in one database transaction. Commit the Kafka offset after it succeeds. The unique event ID detects redelivery. For an external API, use an idempotency key it supports or a way to reconcile the outcome.
- Crash example — A consumer credits a bonus and records the event ID in one database transaction. The database commits, then the process crashes before saving its offset. On redelivery the handler finds the recorded ID, skips the credit, and can advance the offset.

[Kafka transactions](https://kafka.apache.org/42/design/).

See [Kafka read-process-write transactions](../../../07-message-brokers-and-streaming/01-kafka.md) · [Consumer-side deduplication with an inbox](../../../04-architecture-and-patterns/patterns/09-saga-and-outbox.md).

</details>

### 7. What should you consider before increasing Kafka's partition count?

<details>
<summary>Answer</summary>

- Change — You can add partitions to an existing topic. Earlier records keep their original partitions and offsets.
- Ordering risk — A hash partitioner that depends on partition count may send new records for the same key to a different partition. If the application guarantees per-key order across the change, coordinate the migration.
- Example — For a partitioner using `hash % N`, a hash of 7 gives `7 % 3 = 1` with three partitions and `7 % 4 = 3` with four. The earlier event stays in partition 1. An independent consumer of partition 3 can process the newer event first.

[Kafka partition management](https://kafka.apache.org/42/operations/basic-kafka-operations/).

See [Changing the partition count](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

### 8. How would you move to fewer Kafka partitions?

<details>
<summary>Answer</summary>

- Constraint — Kafka cannot reduce the partition count of an existing topic.
- Migration — Create a topic with the desired count and plan either a transfer or a cutover after draining the old stream. Account for new offsets and key-to-partition assignments. When ordering matters, define a cutover point per key and prevent concurrent processing of the old and new streams for that key.
- Cutover check — If publishing can pause, wait for the last writes to the old topic to be acknowledged and capture each partition's end offset. Once the group has processed up to those boundaries and persisted its results, start publishing and consuming in the new topic. An old topic offset has no corresponding meaning there.

[Kafka partition management](https://kafka.apache.org/42/operations/basic-kafka-operations/).

See [Changing the partition count](../../../07-message-brokers-and-streaming/01-kafka.md).

</details>

---

## Caching and Sharding

### 1. How does Redis store data?

<details>
<summary>Answer</summary>

- Memory — Keys refer to values of different types, such as strings, hashes, and sorted sets. Internal representations depend on type, size, and version.
- Persistence — RDB makes periodic snapshots. The append-only file (AOF) logs changes. The settings determine how much recent data a crash could lose and what resources persistence uses. Replication and backups address separate failure scenarios.
- Recovery — If the last RDB snapshot predates a batch of writes and there is no other log, those writes are lost on restart. With AOF the loss window depends on the `fsync` policy. For a cache, check whether the database can absorb misses during recovery. For a primary store, decide how many acknowledged writes you can afford to lose.

[Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/).

See [Redis data structures and persistence](../../../06-databases/database-systems-catalog/08-redis.md).

</details>

### 2. How can you invalidate stale cache entries?

<details>
<summary>Answer</summary>

- Expiration — A time to live (TTL) limits how long an entry survives. When many keys may expire together, TTL jitter and coalescing concurrent reloads reduce load on the source.
- Change-driven invalidation — After commit, delete the key or update it from an event. Version checks or versioned keys help when an old read races with invalidation. A transactional outbox can durably record the invalidation event for delivery.
- Race — A reader fetches version 7 from the database and pauses. A writer stores version 8 and deletes the cache entry. A plain `SET` by the reader can now resurrect version 7 for a full TTL. One fix is to retain a minimum-version marker of 8 and atomically reject older fills while delayed writes can still arrive.

See [Cache invalidation](../../../06-databases/caching/01-redis-as-cache.md).

</details>

### 3. What is the difference between partitioning and sharding?

<details>
<summary>Answer</summary>

- Partitioning — It splits a dataset according to a rule. For example, PostgreSQL can store each month in a separate section of one logical table. A query filtered by date may skip unrelated partitions.
- Sharding — It distributes those pieces across nodes and routes requests using a shard key. This adds storage and throughput capacity and makes cross-shard queries and transactions more complex.
- Choosing between them — Monthly partitions on one node can make it cheap to drop data older than a year. If active writes already saturate that node, those partitions still send writes to the same server. Check whether independent writes can be distributed across nodes, for example by tenant.

See [Partitioning and sharding](../../../06-databases/database-systems-catalog/postgresql/12-sharding.md).

</details>

### 4. What costs does sharding introduce?

<details>
<summary>Answer</summary>

- Queries — Routing requires the shard key. Queries without it may fan out to every shard and increase tail latency. Global constraints and transactions need additional coordination.
- Operations — Hot keys and uneven growth can skew load. Moving data, taking backups, and migrating schemas get harder. Before sharding, identify which operations can stay within one shard.
- Example — With `tenant_id` as the shard key, one tenant’s orders can be read from one node. A global recent-orders feed must query multiple shards and merge their results by time. Even if most nodes respond quickly, a complete feed waits for the slowest shard queried.

See [Cross-shard operation costs](../../../06-databases/database-systems-catalog/postgresql/12-sharding.md).

</details>

### 5. How would you choose a sharding strategy and make data movement easier?

<details>
<summary>Answer</summary>

- Key — For entity-scoped queries, choose a stable key that distributes load and keeps related operations on one shard. Hashing spreads keys, ranges support interval scans, and a placement directory makes it easier to move specific groups.
- Movement — Use virtual buckets backed by a placement map. Copy a bucket, catch up on changes, and redirect traffic in a controlled cutover. Account for hot keys and keep one writer per bucket during the switch.
- Move example — A tenant maps to bucket 17, whose placement entry points to node A. After copying it to B, stop writes for that bucket on A, apply the remaining changes, and only then allow writes on B. A must reject or redirect late requests using the stale route.

See [Application-level sharding and resharding](../../../06-databases/database-systems-catalog/postgresql/12-sharding.md).

</details>

---

## Order System Design

### 1. How would you design a highly available order system and migrate it without downtime?

<details>
<summary>Answer</summary>

The source question ends after the initial requirements. For this design, assume the write service-level objective (SLO) covers accepting an order. Inventory reservation, payment, and delivery may complete asynchronously.

- Inputs — Peak traffic is 25,000 reads/s and 5,000 writes/s, with p99 targets below 150 ms and 400 ms respectively, and 99.95% availability. The prompt gives 8 million total users and 3 million daily active users. I’d clarify why it lists 12 million monthly active users. If 120,000 is the number of requests in the system at a sustained 30,000 requests/s, Little's Law gives a mean time in the system of 120,000 ÷ 30,000 = 4 s. I'd ask whether the count includes queued requests, open connections, or stuck requests.
- Order intake — Using an idempotency key, I save the order in its initial state and record an outbox event in one transaction. I return the order ID after commit. The API's p99 budget covers acceptance. I measure end-to-end processing time separately. The event triggers inventory reservation, payment, and delivery. Each step has its own idempotency key, bounded retries, and a compensating action when applicable, such as releasing inventory after a failed payment.
- Reads and recovery — Order history can come from replicas or a read model with monitored lag. For critical status, I read the primary or require a minimum version. I test failover across zones and backup restoration, and monitor queue health and stuck orders. I agree on acceptable data loss (RPO) and recovery time (RTO).
- Capacity — In decimal units, 10 TB/year is about 0.32 MB/s of average growth (10,000,000 MB ÷ 31,536,000 s). That estimates storage growth. Write capacity depends on the 5,000 requests/s peak and measured write amplification from indexes, logs, and replicas. I model 30% user growth as a separate load scenario.
- Migration — I add backward-compatible fields, copy history in batches, and catch up on changes from the old system. I compare shadow reads before cutting over small groups of orders. There is one authoritative writer per order at each stage. Rolling back requires the old system to receive the new changes or accept the new format.

See [Checkout and fulfillment design case](../../../05-system-design/interview-cases/36.3-grocery-cart-checkout-and-fulfillment.md) · [Zero-downtime PostgreSQL changes](../../../06-databases/database-systems-catalog/postgresql/highload-scenarios/06-zero-downtime-patterns.md).

</details>

### 2. How would you handle 5,000 writes/s across Inventory, Payment, and Delivery?

<details>
<summary>Answer</summary>

- Load — Determine how many writes create orders. If all do and each order takes all three steps, each downstream service handles up to 5,000 initial operations/s, for 15,000 total before retries. An assumed mean payment call of 200 ms implies about 1,000 concurrent calls (5,000 calls/s × 0.2 s).
- Flow — The API persists order acceptance and an outbox event. Workers reserve inventory, take payment, and schedule delivery according to the order state. Each step has an idempotency key, timeout, and retry policy. If a payment outcome is unknown, reconcile it using the same key.
- Limits — Set quotas, pool sizes, and backpressure per dependency. If the gateway's sustained limit is below demand, the queue keeps growing. For bursts, check time to drain. For sustained overload, regulate admissions.

See [Inventory reservation, payment, and confirmation](../../../05-system-design/interview-cases/36.3-grocery-cart-checkout-and-fulfillment.md) · [Backpressure and load shedding](../../../05-system-design/highload-design-patterns.md).

</details>

### 3. Should you separate OrderService reads and writes at a 5:1 ratio?

<details>
<summary>Answer</summary>

- First step — Separate the read and write paths in the code and measure where the bottleneck is. At 25,000 reads/s and 5,000 writes/s the ratio is 5:1. Query cost, service-level objectives, and key distribution also affect scaling.
- Next step — If reads remain a bottleneck, use read replicas or a separate read model and scale reads independently. A read model simplifies expensive queries at the cost of lag and an extra recovery process. Keep a primary database path for critical reads.
- Decision example — If updating an order spends most of its time waiting for a write lock, sending history queries to a replica will not directly shorten that lock. If repeated history reads are consuming database capacity, try moving those reads and compare read p99, primary utilization, and replication lag.

See [Scaling reads with replicas](../../../06-databases/database-systems-catalog/postgresql/06-replication.md).

</details>

### 4. How would you provide the right read consistency for orders?

<details>
<summary>Answer</summary>

- Contract — Decide how much staleness each use case tolerates. History can come from a replica or a read model. Immediately after a write, clients may need read-your-writes consistency so they can see their own change.
- Implementation — Return the order version in the write response and accept a minimum version on the next read. If a cache or replica has yet to reach it, read from the primary or wait within the deadline. Confirm payment status with the source of truth.
- Example — After payment the client receives order version 12. A replica still shows version 11 as awaiting payment. For a read requiring at least version 12, use the primary if the replica cannot catch up within the deadline. A later history request without that constraint can use the replica again.

See [Replication and consistency trade-offs](../../../05-system-design/highload-design-patterns.md).

</details>

### 5. How would you cache order status when users check it frequently?

<details>
<summary>Answer</summary>

- Cache-aside — I'd start here if users frequently check only some orders. On a miss, read the database and cache the result. Invalidate after updates. For orders in progress, define acceptable staleness and a short TTL.
- Write-through — The write path synchronously updates persistent storage and the cache. This can help when most updates are read immediately, while adding latency and requiring a plan for partial failures. For payment confirmation, I can read the source of truth and check the version.
- Choosing a TTL — If a paid order may appear as pending for at most five seconds, a one-minute TTL alone misses the requirement. Even a five-second TTL starts when the cache entry is written. Filling from a lagging replica can make the displayed status older than five seconds.

See [Redis caching strategies](../../../06-databases/caching/01-redis-as-cache.md).

</details>

---

## Testing, Troubleshooting, and Engineering Practices

### 1. How do you test Go code?

<details>
<summary>Answer</summary>

- Tools — Use `testing`, `*_test.go` files, and `go test ./...`. Table-driven tests cover sets of inputs, `t.Run` names subtests, and `t.Cleanup` releases resources.
- Scope — I use unit tests for logic and integration tests for a real database or HTTP contract. I use `go test -race` for concurrent code, benchmarks for performance, and fuzzing to discover edge cases.
- Concurrency — A test can release two workers through a shared start channel and wait for both before asserting the result. `-race` detects data races on executed paths. A lost increment caused by separately locked reads and writes also needs an assertion on the final value.

[testing package](https://pkg.go.dev/testing).

See [Unit tests in Go](../../../09-testing-and-quality/02-unit-tests-in-go.md).

</details>

### 2. Why use a mock in a unit test, and when can it make tests worse?

<details>
<summary>Answer</summary>

- Isolation — A mock replaces a dependency and checks a meaningful interaction. For example, a payment client should receive one call with an idempotency key. A stub returns a fixed result when verifying the interaction is unnecessary.
- Cost — Rigid expectations about incidental call order make refactoring expensive. When the outcome is what matters, assert the state or use a small test implementation. Cover the real adapter's behavior with an integration test.

See [Mocks and other test doubles](../../../09-testing-and-quality/03-test-doubles-and-test-design.md).

</details>

### 3. How do you test HTTP handlers in Go?

<details>
<summary>Answer</summary>

- Unit test — Use `httptest.NewRequest` and `httptest.NewRecorder`. Check the status, headers, and decoded body. Supply a controlled dependency that can return either a success or an error.
- Integration — Run the request through the real router and middleware. `httptest.NewServer` helps test client behavior, network interactions, and cancellation.
- Scenario — Send malformed JSON to `POST /orders` through the router. Assert a 400, the documented error code in the body, and zero repository calls. The status alone would miss a handler that writes an error but still proceeds to create the order.

[httptest package](https://pkg.go.dev/net/http/httptest).

See [Testing HTTP servers](../../../09-testing-and-quality/05-http-server-testing.md).

</details>

### 4. How would you diagnose a slow endpoint?

<details>
<summary>Answer</summary>

- Scope — Identify when the regression began. Check p50/p95/p99, request rate, errors, and recent changes. Compare specific routes, input sizes, and groups of clients.
- Diagnosis — Use traces to identify database pool waits, SQL execution, external calls, or queues. If time is spent inside the process, examine CPU, garbage collection, and contention using metrics and the relevant profiles.
- Validation — State a measurable hypothesis, reproduce it under comparable load, and check the effect on tail latency and errors.
- Example diagnosis — A request takes 800 ms, including 700 ms waiting for a pooled connection and 20 ms executing SQL. First inspect who holds connections, transaction lifetimes, and database headroom. Even making that SQL instantaneous would save only 20 ms on this request.

See [Where to find latency along a request path](../../../05-system-design/external-request-flows/06-where-latency-and-failures-appear.md) · [Troubleshooting with pprof](../../../01-go-core/profiling/01-pprof-tools-and-workflow.md).

</details>

### 5. When should you defer a refactor or deliver it in stages?

<details>
<summary>Answer</summary>

- Risk — Verify that existing behavior is understood, tests cover it, and rollback is possible. Changing business behavior and structure together makes regressions harder to diagnose.
- Approach — When failure would be expensive, capture existing scenarios with tests and metrics. Deliver backward-compatible steps or defer until the system is stable. An urgent bug fix can have a narrower scope than an architectural rewrite.
- Staged example — When replacing a discount calculation, capture the boundary cases in tests. Run the new pure function alongside the old one on the same inputs, compare amounts, and investigate mismatches before switching the customer-visible result.

</details>

### 6. How did code review work on your team?

<details>
<summary>Answer</summary>

- Process — “Changes went through pull requests. Authors described the goal and risks, CI ran [checks], and reviewers looked at contracts, behavior, and operation in production.”
- Example — Describe feedback that changed the outcome, such as a correction to a transaction boundary or a test for redelivery.
- Example review comment — “If the database committed the order but the acknowledgment to the broker was lost, what happens on redelivery?” That gives the author a scenario to check. They can point to a uniqueness constraint or add a test that delivers the same event twice and counts the orders.

See [Go code review playbook](../../coding-tasks/code-review/00-code-review-playbook.md).

</details>

### 7. What should you prioritize during a Go code review?

<details>
<summary>Answer</summary>

- Behavior — Check the contract, failure cases, and state after retries. For goroutines, review ownership, cancellation, and termination. For database code, review transaction boundaries, locks, and migration compatibility.
- Feedback — Ask for a test or measurement when you see a concrete risk. Leave formatting to `gofmt` and automated checks. Explain the impact on callers or operations in review comments.
- Review example — A handler starts a goroutine that sends its result on an unbuffered channel. Follow the path where the client cancels and the handler has already returned. Who receives that result now? If there is no receiver, ask for a `ctx.Done()` exit in the sender and a test of that path.

See [Go code review playbook](../../coding-tasks/code-review/00-code-review-playbook.md).

</details>

### 8. How does a multi-stage Docker build help build and ship a Go service?

<details>
<summary>Answer</summary>

- Build — In the builder stage, copy `go.mod` and `go.sum` separately from the source so that dependency downloads can be cached. Build the binary for the target platform.
- Delivery — Copy the binary and necessary runtime files, such as CA certificates, into the final image. Check cgo dependencies, non-root execution, and image size. A smaller final image takes less time to transfer on comparable infrastructure.
- Example change — If only `handler.go` changes, the `go mod download` layer can be reused while the binary is rebuilt. Smoke-test an outbound HTTPS call from the final image if the service makes one. Missing root certificates can break that call even after a successful build.

[Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/).

See [Dockerfiles for Go projects](../../../10-devops-and-observability/dockerfiles-for-go/03-dockerfiles-for-go-projects.md).

</details>

### 9. How would you describe your use of AI at work?

<details>
<summary>Answer</summary>

- Use case — “I use [approved tool] for [drafting tests, navigating code, or exploring implementations]. For [task], it helped me achieve [specific result].”
- Review — “I check the contract, the diff, and the edge cases. I share only data permitted by the project's policy.”
- Interview example — If a tool drafted table-driven tests, pick one case it missed and explain how you spotted it. For instance, a retry after a timeout may need to reuse the original operation key. Choose an actual case you can walk through in code.

</details>

### 10. How should you use AI to write and review code?

<details>
<summary>Answer</summary>

- Generation — Define the contract, constraints, and failure scenarios. Read the diff and check behavior against the documentation and the callers.
- Validation — Run tests, static analysis, and race detection where applicable. Add independently checkable examples for consequential scenarios. Follow project rules for source code, data, and secrets.
- Independent check — For a generated pagination function, build a small dataset with tied timestamps and write down the expected IDs for two pages in advance. This can catch an item skipped at the page boundary even if tests generated alongside the function copied the same mistake.

</details>

### 11. When would you write code yourself?

<details>
<summary>Answer</summary>

- Effort — I write it myself when the change is small, I know the solution, and reviewing generated code would take longer.
- Critical logic — I implement logic myself when mistakes are expensive, such as monetary invariants or data migrations. AI can help identify test scenarios if project policy allows it.
- Example — For a batched migration, first define which rows count as migrated and where processing resumes after a crash. Then test stopping after a batch is written but before its checkpoint is saved. That shows whether the batch can safely run again.

</details>

---

## Experience, Teams, and Workflows

### 1. How would you explain how you got into Go development?

<details>
<summary>Answer</summary>

- Starting point — “I came to Go from [previous experience]. My first hands-on project was [example], where I applied [relevant skill].”
- Growth — Explain what you learned independently, what you learned from the team, and a change you shipped to users.
- Choosing an episode — Think of the first task your prior experience did not fully cover. If you ported a handler to Go, explain which skill carried over, what you had to learn, such as cancellation through `context`, and how you verified the port.

</details>

### 2. How would you introduce your current company and product?

<details>
<summary>Answer</summary>

- Product — “[Company] builds [product] for [users]. My team owns [domain or user journey].”
- Role — “I’m responsible for [services and decisions]. A recent example is [task and verifiable outcome].”
- Example framing — For a delivery platform, start with who uses the product and why. A restaurant accepts an order and a customer tracks the delivery. Then place your team on that path, for example from order acceptance to courier assignment. Use the actual journey from your product.

</details>

### 3. How would you describe your last project and what you did?

<details>
<summary>Answer</summary>

- Context — “The project solved [user problem]. I owned [part of the system].”
- Contribution — “Given [constraint], I chose [solution], aligned the team on [trade-off], and brought the change into production. We measured the result using [metric].”
- Showing your contribution — Trace one user request through the change you owned. For example, if a handler moved to a queue, explain who designed the retry policy, how you tested redelivery, and what evidence the team used to approve the switch.

</details>

### 4. How would you talk about your experience at a particular company?

<details>
<summary>Answer</summary>

- Structure — Describe the company and domain, then explain the team's problem, your responsibility, and the outcome.
- Example — Choose a project with a real constraint such as a migration deadline or latency budget. Be specific about what changed because of your contribution.
- Useful follow-up — What decision would someone else have had to make if you had not been on the project? In a migration that might be the cutover sequence or the rollback threshold. Describe the constraint, your choice, and what the team observed before proceeding.

</details>

### 5. How would you introduce your previous company and project?

<details>
<summary>Answer</summary>

- Context — “The company worked in [domain]. Customers used the product for [value], and our team owned [part of the product].”
- Work — “My responsibilities included [decisions and operations]. A representative example is [task, contribution, and outcome].”
- Project scope — In a large company, say who used your particular project. A payment reconciliation service might belong to a marketplace while its direct users are the finance team. That explains why time spent investigating discrepancies could be a meaningful outcome.

</details>

### 6. How would you describe your contribution to an existing microservices architecture?

<details>
<summary>Answer</summary>

- Starting point — “When I joined, [services] were connected through [APIs or events]. I took ownership of [area].”
- Contribution — “I added or changed [boundary, interaction, or infrastructure] because of [measurable problem]. We validated the migration and the result using [criterion].”
- Scope example — If the services already exchanged events when you joined, choose one change you personally owned. For an event schema change, explain which consumers still needed the old format, the deployment order, and how you verified that consumers handled the transition.

See [Monoliths, modular monoliths, and microservices](../../../04-architecture-and-patterns/service-topologies/01-monolith-vs-modular-monolith-vs-microservices.md).

</details>

### 7. How would you explain your work and the architecture at a previous company?

<details>
<summary>Answer</summary>

- Request flow — “Requests entered through [component] and reached [service]. Data lived in [store], and asynchronous work used [broker or job].”
- Decision — Pick one change, explain how it affected the service boundary, and name an operational trade-off you managed.
- Testing the diagram — Describe what the user sees if the last component is unavailable. For example, the order is saved but the notification service has yet to send the email. That makes it natural to explain where the synchronous request ends and who retries the notification.

See [Monoliths, modular monoliths, and microservices](../../../04-architecture-and-patterns/service-topologies/01-monolith-vs-modular-monolith-vs-microservices.md).

</details>

### 8. How would you briefly summarize your experience and achievements?

<details>
<summary>Answer</summary>

- Profile — “I'm a Go backend engineer with experience in [domains]. My main focus is [type of systems and ownership].”
- Achievements — Pick two relevant examples. For each, state a decision you made and a verifiable result. Connect them to the work in this role.
- Selecting examples — For a role with on-call duties, choose a case where you shortened the path from alert to diagnosis. If nobody measured the time before and after, describe an observable change, such as the on-call engineer being able to find the failing request by trace ID directly from the alert.

</details>

### 9. How would you talk about an achievement you're proud of?

<details>
<summary>Answer</summary>

- Situation — “We had [problem] affecting [users or team]. I was responsible for [goal].”
- Action and result — “I took [specific steps] and made a decision about [trade-off]. We verified the outcome with [fact or metric]. I learned [lesson] from the experience.”
- Checking the outcome — If you compare latency before and after your change, name the route, load, and measurement period. If the measurements are not comparable, choose a different observable fact, such as a manual step the team could remove from every release.

</details>

### 10. How would you justify your level and describe your mentoring or interviewing experience?

<details>
<summary>Answer</summary>

- Level — “I consider myself [level] because I independently owned [scope] and can show how I made trade-offs, shipped changes, and operated them.”
- Impact — Describe how you helped a colleague grow or evaluated candidates. If you haven't conducted interviews, mention actual forms of support such as reviews or pairing on debugging.
- Mentoring example — Pick a task you initially worked on together that the colleague later completed independently. Explain what they learned to do, such as read a SQL plan, test a hypothesis, or run a release. That gives the interviewer an observable outcome without inventing a metric.

</details>

### 11. How would you describe your team's size and your role?

<details>
<summary>Answer</summary>

- Team — “There were [N] of us, including [roles]. I was the [job title] responsible for [area].”
- Decision-making — Give an example of a decision you owned, and explain who helped coordinate it with neighboring teams.

</details>

### 12. How would you describe your team's size and composition?

<details>
<summary>Answer</summary>

- Team — “There were [N] people on the product team. I worked with [roles] day to day and coordinated with [other teams] on [interface or responsibility].”
- Scope — If the team changed over time, specify the period and whether the count includes shared platform specialists.

</details>

### 13. How would you describe a cross-functional team and its sprints?

<details>
<summary>Answer</summary>

- Cross-functional work — “We had [roles] to ship features. Within the team we could [design, test, and release]. For [task], we involved [other teams].”
- Cycle — “We planned work [cadence], checked progress through [method], and assessed the result with [demo or metric].” Explain how you handled unplanned work.
- Sprint example — Pick one feature and say what engineering, QA, and product could decide inside the team. If shipping it required another team's change, explain when you discovered the dependency and how it affected the sprint goal.

</details>

### 14. Who did you work with on your team?

<details>
<summary>Answer</summary>

- Within the team — “There were [N] of us. I worked with [role] on [outcome] and with [role] on [contract or scenarios].”
- Across teams — “We involved neighboring teams when [APIs, events, or SLOs] changed. We agreed on the changes through [design proposal, pull request, or joint validation].”
- Collaboration example — For a new order status, product can clarify what it means to the user, the client team can define how older apps handle an unknown status, and QA can cover that case. Pick an actual change and describe the agreement your collaborators reached.

</details>

### 15. How would you describe your team's composition and autonomy?

<details>
<summary>Answer</summary>

- Composition — “The core team included [roles]. We owned [services] through deployment and operation.”
- Autonomy — “For example, we delivered [feature] from requirements to release. We coordinated [shared infrastructure or security policy] with [team].”
- Decision authority — Who could authorize a rollback overnight? One incident can show whether the team had access to releases and metrics, which actions the on-call engineer could take independently, and when infrastructure owners had to get involved.

</details>

### 16. How would you describe Scrum, Kanban, or a combination on your team?

<details>
<summary>Answer</summary>

- Practice — “We planned at [cadence] and tracked tasks on a board. [Sprints or continuous flow] helped with [goal]. We handled unplanned work by [rule].”
- Outcome — Explain how the actual process affected lead time, the queue, or predictability.
- Working rule — If the board limited work in review, describe what happened when that limit was reached. For example, a developer helped review an open pull request before picking up another task. This shows how the rule changed day-to-day work.

See [Questions about team processes](../questions-to-company.md).

</details>

### 17. How would you describe Scrum and Agile using a real example?

<details>
<summary>Answer</summary>

- Cycle — “We worked in [sprint length] sprints. Planning set a goal, we refined work during the sprint, review examined the result, and the retrospective helped us adjust the process.”
- Adaptation — “When [user feedback or an incident] changed our priorities, we made [change] and assessed [effect].” Name the roles and events your team actually used.
- Feedback example — During a sprint review, users try a report export and find that a clear failure message matters more than another file format. If you have a similar experience, explain how the team changed priorities and what users saw at the next review.

See [Questions about team processes](../questions-to-company.md).

</details>

---

## Career Questions and Employment Terms

### 1. How would you show that you've researched the company?

<details>
<summary>Answer</summary>

- Evidence — “I read [product page or engineering article]. My understanding is that you solve [specific problem] for [customers].”
- Relevance — “I'm interested in [part of the product] because I've worked on [related problem]. How does the team currently handle [specific question]?”
- Example question — If the company publicly describes integrations with couriers, ask, “What does a customer see when a partner sends a late delivery update, and which team owns that case?” The question builds on a known product feature and lets the interviewer explain how the system works.

See [Questions to ask the employer](../questions-to-company.md).

</details>

### 2. How would you explain your current employment status and reason for moving?

<details>
<summary>Answer</summary>

- Status — “I'm currently [employed and available after my notice period / finished with my previous role and available from this date].”
- Reason — “My current role covers [area]. For my next step, I'd like to own [specific type of work], which is why I'm exploring a move.”

</details>

### 3. How would you explain why you are looking for a new role now?

<details>
<summary>Answer</summary>

- Reason — “I'm currently [employment status]. At this point I want to take on [type of work or ownership], so I started exploring opportunities.”
- Relevance — “This role includes [specific work] where my experience in [area] would be applicable.”
- Why now — Pick a specific change in your situation. For example, a major migration has finished and the team's upcoming work is maintenance. If that fits your experience, explain which part of the migration you want to take on again and why it interests you.

</details>

### 4. How would you explain why you left your last job?

<details>
<summary>Answer</summary>

- Facts — “My employment ended because [actual reason].” If the project ended or your position was eliminated, state that directly.
- Next step — “During that time I contributed [relevant work], and now I’m looking for [type of work or ownership].”

</details>

### 5. How would you explain moving from your previous company to your current one?

<details>
<summary>Answer</summary>

- Goal — “I developed [skill] in my previous role. I moved to take on [different scale, domain, or responsibility].”
- Outcome — “In the new role, that meant [example]. I'm now looking for work where that experience can help deliver [result].”
- Making the change concrete — If you moved for more ownership, name a decision that became yours in the new role. For example, you previously implemented an API contract and later negotiated that contract with consumers and owned a backward-compatible rollout.

</details>

### 6. How would you explain why you left and what you're looking for next?

<details>
<summary>Answer</summary>

- Previous role — “I left because [actual reason]. In that role I was responsible for [relevant contribution].”
- Next role — “I'm now looking for [ownership or system type]. I was drawn to this opening because of [specific fit].”

</details>

### 7. How would you describe your priorities for a new role?

<details>
<summary>Answer</summary>

- Priorities — “I'm looking for [type of work] with ownership from design through production. I value [specific team practice], and [work arrangement or constraint] is important to me.”
- Validation — Prepare a question about how the team works that helps you assess your top priority.
- Question for the team — If owning a service after release matters to you, ask who investigated the last incident and who decided on the fix. One real case helps establish which decisions you would actually own in the role.

See [Questions to ask the employer](../questions-to-company.md).

</details>

### 8. How would you describe your biggest professional ambition?

<details>
<summary>Answer</summary>

- Goal — “I'd like to [own a particular kind of system or develop an area of expertise]. I'm interested in [specific problem and its impact].”
- Action — “I've already started [step]. My next role would help me develop experience in [area].” Choose a goal that genuinely matters to you.
- Sign of progress — If your goal is technical leadership, describe a decision you want to learn to carry through. One example is a cross-team migration that needs agreement on compatibility, release order, and rollback criteria. Then name the next step already within your reach.

</details>

### 9. How would you compare two job offers?

<details>
<summary>Answer</summary>

- Role — Compare ownership, priorities for the first few months, and decision-making authority. These determine what you can deliver.
- Team — Ask about feedback, collaboration, and on-call expectations. They shape the pace and workload.
- Terms — Compare compensation over the same period, then consider the work arrangement, stability, and risks. Rank the criteria before making a decision.
- Comparison example — One offer promises autonomy and another promises strong support for new on-call engineers. Ask both teams who helped the last new hire during their first incident and which decisions the new hire could make. That gives you comparable evidence on both criteria.

See [Questions to ask the employer](../questions-to-company.md).

</details>

### 10. What three factors would you consider when choosing between offers?

<details>
<summary>Answer</summary>

- Work — The tasks and authority should match the outcome you're prepared to own.
- Team — Assess feedback, on-call arrangements, and involvement in engineering decisions.
- Terms — Compare total compensation, work arrangement, and predictability. If the criteria conflict, explain which one matters most to you.

See [Questions to ask the employer](../questions-to-company.md).

</details>

### 11. How would you answer a salary expectations question?

<details>
<summary>Answer</summary>

- Range — “For a permanent role, I'm looking for [X–Y] gross per month in [currency]. I'm open to discussing the exact figure once I know more about the responsibilities, bonus, and work arrangement.”
- Contracting — If the role is contract-based, give an hourly or monthly rate and the conditions behind it.

</details>

### 12. How would you give a recruiter a salary range?

<details>
<summary>Answer</summary>

- Range — “For [work arrangement], I'm looking for [X–Y] gross in [currency] per [period]. The lower end would work if [condition], and the upper end reflects [scope of responsibility].”
- Comparison — Clarify whether the quoted range includes bonuses, equity, and on-call compensation.
- When figures differ — A recruiter may quote a package including an annual bonus while you have base pay in mind. Ask for the guaranteed base and the portion of annual pay that depends on performance. Then specify which figure your range applies to.

See [Working conditions and on-call](../questions-to-company.md).

</details>

### 13. How would you respond to a B2B contract offer at €32–35 per hour?

<details>
<summary>Answer</summary>

- Position — “I'm open to B2B. €[rate] per hour works if we agree on [workload and terms],” or “My target is €[rate] under those terms.”
- Details — Clarify expected and billable hours, invoicing currency, payment terms, time off, termination, and on-call arrangements. Compare offers using paid hours per year.
- Worked example — Assume 40 billable hours a week for 46 weeks. That gives 1,840 billable hours a year. At €32/hour the invoiced amount is €58,880, and at €35/hour it is €64,400 before taxes and expenses. If hours are not guaranteed, repeat the calculation for the workload you realistically expect.

See [Working conditions and on-call](../questions-to-company.md).

</details>

### 14. How would you answer questions about other interview processes?

<details>
<summary>Answer</summary>

- Status — “I'm talking with [number or several] companies. I'm at [stage] with [number] of them.”
- Timing — “I [have a firm deadline of date / have no firm deadline yet]. I'll let you know if that changes.” You can answer without naming the companies.

</details>

### 15. How would you communicate an offer deadline?

<details>
<summary>Answer</summary>

- Facts — “I [have an offer / am in a final stage]. I need to respond by [date].” Say so if you have no deadline.
- Coordination — “I'm interested in this role. What stages are left, and when can I expect a decision?”

</details>

### 16. How would you answer questions about your location and willingness to relocate?

<details>
<summary>Answer</summary>

- Location — “I'm currently based in [city, country] and work in [time zone or UTC offset].”
- Conditions — “I'm [open to / not currently considering] relocation to [locations]. A realistic timeline is [time frame], and [visa, support, or work arrangement] matters to me.”

See [Working conditions and on-call](../questions-to-company.md).

</details>

### 17. How would you discuss specific relocation options?

<details>
<summary>Answer</summary>

- Readiness — “I'm considering [locations] because [practical criterion]. I can start discussing timing [time frame].”
- Conditions — “To decide, I'd need to clarify work authorization, relocation support, and office expectations.” If only remote work is possible for you right now, say so.
- Multiple destinations — For each location, distinguish when you can decide from when you could actually start on site. For example, you might be ready to start immediately in one city but need agreement on the start date and the first few weeks of work before moving to another.

See [Working conditions and on-call](../questions-to-company.md).

</details>

### 18. How would you answer questions about studying and full-time availability?

<details>
<summary>Answer</summary>

- Availability — “I’m [currently studying / finished with my studies]. I can work [schedule], and any mandatory classes are at [times].”
- Constraints — Mention known exams or mandatory hours and explain how you would coordinate the schedule.

</details>
