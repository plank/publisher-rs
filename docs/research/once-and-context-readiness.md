# `#[laravel::once]` readiness and context values in laravel-rust 0.2.0

Gathered 2026-12-08 for [#11](https://github.com/plank/publisher-rs/issues/11). Draft mode has to be read synchronously inside `Decode::decode(row, index)` for every `Drafted<T>` field ([ADR 0003](../adr/0003-drafts-are-read-through-a-drafted-field-type.md)). This note checks the three candidate homes for that state against the 0.2.0 source, and against a throwaway probe crate built on the registry copy of laravel-rust 0.2.0. It follows on from §13 and §15 of [`laravel-rust-capabilities.md`](laravel-rust-capabilities.md).

**Path abbreviations.** All paths are under `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/`.

| Prefix | Location |
|---|---|
| `docs/` | `laravel-rust-0.2.0/docs/` |
| `lr/` | `laravel-rust-0.2.0/src/` |
| `core/` | `laravel-rust-core-0.2.0/src/` |
| `dbc/` | `laravel-rust-database-0.2.0/src/` |
| `q/` | `laravel-rust-queue-0.2.0/src/` |
| `ev/` | `laravel-rust-events-0.2.0/src/` |
| `mac/` | `laravel-rust-macros-0.2.0/src/` |
| `fu/` | `futures-util-0.3.34/src/` (the version the probe crate resolved) |

---

## Answers

**1. Is a `#[laravel::once]` value ready on the first poll?** Yes, under two conditions: its body never returns `Pending`, and no other thread is in the middle of the first poll of the same value in the same context. Then `now_or_never()` returns `Some` on the first access in a context, and on every access after it. Once the value has been computed, later reads never wait, whatever the body does (`core/context/once.rs:162-175, 199-228`). Verified in source and by probe.

When `now_or_never()` returns `None`, or doesn't return at all:

| Situation | Result | Why |
|---|---|---|
| First access in a request, command, job or test, with a body that doesn't await anything pending | `Some` | The body runs to completion inside the first poll (`once.rs:204-224, 168-172`) |
| First access with a body that awaits something pending (I/O, `yield_now`) | `None` | The shared computation is pending. The dropped future abandons it, and the next call starts again (`once.rs:31-34, 179-185`) |
| Two tasks sharing one context on **different threads** make the very first access at the same moment | `None` for the caller that arrives while the other is inside the body's poll | `Shared` returns `Pending` to a second poller while the first is polling. The window lasts as long as the body's poll, which is nanoseconds for a body that only allocates (`fu/future/future/shared.rs:281-295`) |
| Any access after the value has been computed | `Some` | The settled value is returned without awaiting (`once.rs:164, 200-201, 261`) |
| Inside a queued job, queued listener or `dispatch_sync` | `Some`, but with a **fresh** value | Every job attempt runs in a new context with empty memos. The dispatcher's value isn't visible (`q/queue/payload.rs:334-342`; `core/context/mod.rs:656-662`) |
| Inside `#[laravel::test]` | `Some` | The test body is one context on a current-thread runtime, so the cross-thread race can't happen. Each `app.get(..)` request in the test gets its own new context (`mac/testing.rs:67-74`; `lr/testing.rs:75-81`; `lr/foundation/kernel.rs:430-433`) |
| Outside any context (raw `tokio::spawn`, a plain thread) | **Panics** | `once` calls `Context::expect_for`, which panics (`once.rs:47-51, 63`; `core/context/mod.rs:452-463, 678-680`). `get_hidden` panics the same way (`core/context/values.rs:87-94`) |

**2. What is a `once` value's scope and lifetime?** One value per context and call site (plus arguments for keyed functions). It's dropped with the context (`core/context/mod.rs:63-76, 516-518`; `lr/context.rs:12`). A context is one HTTP request, one console command, one job attempt, one `Application::scope` call, or one test. Clones of a context share it: `laravel::task::spawn`, `task::spawn_blocking`, `Context::scope`, and after-commit callbacks all see the same value. It is neither global nor carried into jobs. See [Where contexts come from](#where-contexts-come-from) for the sources.

**3. Do `context::add_hidden` values propagate into queued jobs?** Yes, into every job. At dispatch, the dispatcher's logged and hidden values are copied into the job payload, which is serialized as JSON (`context` and `hidden_context`; `q/queue/payload.rs:32-35, 88-97, 110-117`). Each attempt then runs in a fresh context whose values are restored from the payload (`payload.rs:334-342`). This covers `dispatch`, `dispatch_sync`, `queue::bulk`, chains, batches, scheduled jobs and queued listeners. The only public way to stop it is `forget_hidden` before the dispatch (`core/context/values.rs:122-130`), which publisher can't enforce on app code. Verified in source, and by probe for `dispatch_sync` and the `sync` connection.

**4. What does one `context::get_hidden` call cost?** No JSON text is parsed. Values are kept as `serde_json::Value` trees (`core/context/values.rs:10-16, 180-186`). One call does the following:
- a task-local read, plus a `Context` clone (an `Arc` increment and two more task-local reads with the `database` feature; `core/context/mod.rs:441-450`);
- one uncontended `std::sync::Mutex` lock to clone the values' `Arc` snapshot (`mod.rs:779-784`);
- an `IndexMap` lookup, which hashes the key unless the map has exactly one entry (`laravel-rust-core-0.2.0/Cargo.toml:181-186`; `indexmap-2.14.2/src/map.rs:875-887`);
- `bool::deserialize(&Value)`, which doesn't allocate.

Measured on an M1 Pro in a release build: **~25 ns** with one hidden key, **~44 ns** with 41 context keys, and **~31 ns** inside a database transaction. For comparison, `draft().now_or_never()` with an atomic load costs **~63 ns** (~69 ns in a transaction). Either is negligible next to the query that produced the row (1,000 `Drafted` fields cost 25–70 µs).

**5. Does a typed task-local `context::local<T>()` exist?** Yes, as `Internals::local<T: Default + Send + Sync + 'static>(&self) -> Arc<T>` (`core/context/mod.rs:625-627, 775-777`; `core/context/locals.rs:9-20`). It's typed per-context storage, created on first use and shared by context clones, and it's used internally by the cache, the console and the HTTP head.
- It isn't public. `Internals` is a `pub` trait in `laravel-rust-core`, but `laravel` doesn't re-export it, and its docs say so (`core/context/mod.rs:521-524`; `lr/context.rs:22-26`).
- It isn't `#[doc(hidden)]` or `__`-prefixed. It's simply not exported.
- Reaching it means depending on `laravel-rust-core` directly, and that crate says "this crate's API can change in any release" (`core/lib.rs:3-4`). The probe confirmed it compiles that way and costs ~29 ns per read.
- Making it public upstream would, by estimate, be a few lines: a free `context::local<T>()` that calls `Context::expect(..).local()`, added to `laravel::context`'s re-export list.

---

## Evidence

### How a `once` call is polled

- **The attribute is a thin wrapper.** `#[laravel::once] async fn f() -> T { body }` expands to `async fn f() -> T { ::laravel::once(async || -> T { body }).await }` (`mac/once.rs:52-53, 64-69`). The function's future adds no await point of its own.
- **`once` does its lookup synchronously.** It returns `async move { .. }` (`core/context/once.rs:52-74`). On first poll it:
  - gets the context with `Context::expect_for` (`:63`), which panics outside the application (`core/context/mod.rs:452-463, 678-680`);
  - builds the memo key from the closure's `TypeId` and a hash of the arguments (`once.rs:64, 120`);
  - calls `Memos::lookup` synchronously (`:65-70`).
- **A settled value is returned without awaiting.** `Memos::lookup` takes a `std::sync::Mutex`. If a `Done` value or a live computation exists, it returns it (`once.rs:199-202, 258-264`). `settled` returns a `Done` value straight away (`:162-165`).
- **Otherwise the first caller starts the computation and polls it in the same poll.** `lookup` creates the body's future outside the lock, wraps it in `catch_unwind`, boxes it and makes it `Shared` (`once.rs:204-209`), then stores a weak handle as `Computing` (`:210-224`). `settled` immediately awaits its strong clone (`:168`), which polls the body. If the body is ready, `settle` stores `Done` (`:170-172, 230-251`) and the value is returned, all within the one poll.
- **A second poller gets `Pending` while the first is inside the body.** `Shared::poll` returns the output on `COMPLETE`. If another poller holds `POLLING`, it registers the waker and returns `Pending` (`fu/future/future/shared.rs:268-302`). The body runs only under `POLLING` (`:330-353`).
- **`now_or_never` polls exactly once.** It uses a no-op waker and maps `Pending` to `None` (`fu/future/future/mod.rs:590-602`).
- **Concurrent callers share one computation.** The documented behavior is that "Calls that run at the same time ... share one computation. If one call stops waiting ... the computation keeps running for the other calls. Once every call has stopped waiting, Laravel drops the computation, and the next call starts it again" (`once.rs:31-34`). That is why a `None` from `now_or_never` is harmless: the next call either finds the settled value or starts over.
- **Readiness on first poll is not documented anywhere.** The guide only promises memoization: "Its body runs once per request" (`docs/context.md:79-90`; `lr/lib.rs:366-374`). It is a property of the 0.2.0 implementation above.

**Which concurrency can race.** Only polls on different threads can see `POLLING`.
- `task::join!`, `select!` and `try_join!` are Tokio's in-task macros (`core/task.rs:23`), and `task::map` drives a `FuturesUnordered` in the calling task (`core/task.rs:61, 82`). None of them poll in parallel.
- `laravel::task::spawn` and `task::spawn_blocking` carry the context into another task or thread (`core/task.rs:204-212, 236-245`). So does `Context::scope` with `tokio::spawn`. These can race on a multi-thread runtime.
- `#[laravel::test]` runs on a current-thread runtime (`lr/testing.rs:75-81`; `lr/lib.rs:170`).

### Where contexts come from

Memos live in the context's lazily created cold state (`core/context/mod.rs:63-76, 516-518`). Their lifetime is therefore the context's. "Clones share one context, including its memoized values and the values you add" (`mod.rs:44`).

| Unit of work | Context | Source |
|---|---|---|
| HTTP request (also each test request via `app.get(..)`) | New `Context::new(app, Some(RequestState))` per request. Every poll of the handler future re-enters it | `lr/foundation/kernel.rs:430-438, 239-243`; test requests go through the router, `lr/testing/request.rs:635-641` |
| Console command | New context per command | `lr/foundation/console.rs:112` |
| `Application::scope` | New context per call | `lr/foundation/mod.rs:174-178` |
| `#[laravel::test]` body | One `Application::scope` for the whole body | `mac/testing.rs:67-74, 79-85` |
| Queued job attempt, `dispatch_sync`, `sync` connection | `Context::expect(..).fresh()`: a new state with empty memos. Only the database transaction carries over | `q/queue/payload.rs:332-343`; `core/context/mod.rs:656-662`; worker `q/queue/worker.rs:68, 221`; sync `q/queue.rs:436`, `q/queue/dispatch.rs:340-350` |
| `laravel::task::spawn`, `spawn_blocking` | The caller's context (shared) | `core/task.rs:204-212, 236-245` |
| After-commit callbacks | The registering context, restored without its transaction | `core/db/callbacks.rs:304-305, 454-458` |

`Drafted<T>::decode` runs in the caller's context. Model queries decode rows inside the caller's own future (`dbc/model/query.rs:189-201`; `dbc/db/neutral/row.rs:79-86`), and the probe saw `Context::current().is_some()` inside `Decode::decode`.

### Hidden values: storage and propagation

**Storage.**
- `Values { logged, hidden }` are `serde_json::Map<String, Value>` (`core/context/values.rs:10-16`), held as `Mutex<Arc<Values>>` in the context's cold state (`core/context/mod.rs:63-70`).
- `add_hidden` serializes to a `Value` and inserts it with copy-on-write (`values.rs:60-63, 159-178, 188-192`).
- `serde_json` is built with `preserve_order` (`laravel-rust-core-0.2.0/Cargo.toml:181-186`), so `Map` is an `IndexMap`.

**Reading.**
- `get_hidden` does `Context::expect(..)` and then `value()` (`values.rs:90-94`).
- `value()` takes a snapshot `Arc` (one lock: `mod.rs:779-784`) and runs `T::deserialize(values.get(key)?)` outside the lock (`values.rs:180-186`).
- `Context::current()` clones the context and, with the `database` feature, re-reads two more task-locals (`mod.rs:441-450`; `core/db/callbacks.rs:90-96`; `core/db/defaults.rs:12-14`). Inside a transaction, `captured()` walks `Frame::innermost`, locking each frame's state (`callbacks.rs:215-230`). That accounts for the extra ~5 ns measured in a transaction.
- `IndexMap` skips hashing when the map has one entry (`indexmap-2.14.2/src/map.rs:875-887`). That explains 25 ns with one key versus 44 ns with many.

**Propagation into jobs.**
- `Payload` has `context` and `hidden_context` fields (`q/queue/payload.rs:32-35`). `Payload::new` copies them from the dispatcher's values (`:88-97`), and the payload is JSON-encoded (`:110-117`).
- Every dispatch path builds the payload from `context.values()`:
  - `dispatch` (`q/queue/dispatch.rs:128-134`);
  - scheduled jobs (`:185-200`);
  - `queue::bulk` (`:275-283`);
  - `dispatch_sync` (`:340-350`);
  - chains (`q/queue/chain.rs:431`);
  - batches (`q/queue/batch.rs:109, 363, 445`);
  - queued listeners, which dispatch a `Queued<L>` job (`ev/event/queued.rs:212-217`).
- Each attempt calls `restore_values(logged, hidden)` on its fresh context (`q/queue/payload.rs:334-342`; `core/context/mod.rs:786-788`).
- The values a job ends with, including any it added, carry on to its batch bookkeeping, its chain's next job, and its failure hooks and report (`payload.rs:174-180, 209-221, 284-325`).
- The guide documents this: "A queued job starts with the values of the code that dispatched it" (`docs/context.md:61`).

### `Internals::local<T>`

- The method is declared at `core/context/mod.rs:625-627` and implemented at `:775-777`, over `Locals(Mutex<HashMap<TypeId, Erased>>)` (`core/context/locals.rs:9-20`). A per-request twin exists as `RequestState::local` (`mod.rs:406-410`).
- The trait's docs say: "The `laravel` crate doesn't export this trait, so an application can't call these methods" (`mod.rs:521-524`).
- `laravel::context` re-exports only `Context, add, add_hidden, all, forget, forget_hidden, get, get_hidden, has, once, once_for`. Its glob import of the core module is `pub(crate)` (`lr/context.rs:22-26`), and so is the crate-level one (`lr/lib.rs:143`).
- `laravel-rust-core` exposes `pub mod context` (`core/lib.rs:14`) but warns "Depend on `laravel-rust` instead: this crate's API can change in any release" (`core/lib.rs:3-4`).
- Internal callers include the cache memos (`laravel-rust-cache-0.2.0/src/cache/repository.rs:630, 781, 785`), the console (`lr/foundation/console.rs:119-120`) and the HTTP head (`laravel-rust-http-0.2.0/src/head/mod.rs:532`).
- `Context`'s only public methods are `current`, `scope` and `is_request` (`core/context/mod.rs:441, 487, 500`).

### Probe results

The probe was a throwaway crate (not kept), built offline against laravel-rust 0.2.0 with `default-features = false, features = ["database-sqlite"]` and an in-memory SQLite connection. It ran on rustc 1.100.1, tokio 1.54.1 and futures-util 0.3.34, in a release build with tests run serially. The state under test was:

```rust
#[laravel::once]
pub async fn draft() -> Arc<Draft> {
    Arc::new(Draft::default())
}
```

`Draft` holds an `AtomicBool`.

| Probe | Observed |
|---|---|
| First `draft().now_or_never()` in a fresh `#[laravel::test]` context | `Some`. The second call was also `Some`, with the same `Arc` |
| Same, with a body that awaits `tokio::task::yield_now()` | First call `None`. After one `.await`, `now_or_never()` was `Some` with the same `Arc` |
| `Decode::decode` on a `SELECT 1` row, before anything was set | `in_context: true`, `draft_on: Some(false)`, `hidden: None` |
| Same, after `draft().await.on.store(true)` and `add_hidden("publisher.draft", true)` | `draft_on: Some(true)`, `hidden: Some(true)` |
| Job run with `dispatch_sync()` and with `dispatch()` on the `sync` connection, after both were set | `once`: `Some(false)` (fresh). `get_hidden`: `Some(true)` (propagated) |
| `laravel::task::spawn` from a context where both were set | `(Some(true), Some(true))`: shared |
| Raw `tokio::spawn` | `Context::current()` was `None`. `once` and `get_hidden` both panicked: "can only be used inside the application" |
| Multi-thread runtime: task A's body sleeps 300 ms during its first poll, and task B calls `now_or_never()` meanwhile | A `Some`, B `None`. After settling, `Some` |
| `Context::current().local::<Draft>()` through a direct `laravel-rust-core` dependency | Compiles, returns the same `Arc` per context, ~29 ns |
| A publisher-owned `tokio::task_local!` set with `.scope(true, ..)` | Reads in under 1 ns (the loop may be partly optimized away). Not visible inside `laravel::task::spawn`, and gone after the scope |

Per-call cost, 2,000,000 iterations, measured on an M1 Pro:

| Call | ns/call | Inside `db::transaction` |
|---|---|---|
| `Context::current()` | 13–15 | 19 |
| `get_hidden::<bool>`, 1 hidden key | 25–27 | 31 |
| `get_hidden::<bool>`, 21 hidden and 20 logged keys | 44 | not measured |
| `draft().now_or_never()` with an atomic load | 63 | 69 |
| `Internals::local::<Draft>()` with an atomic load (not public) | 29 | not measured |

---

## Implications for the per-request draft context decision

### The mechanisms side by side

| | `#[laravel::once]` with `now_or_never()` | `add_hidden` / `get_hidden` | `Internals::local<T>` | Publisher-owned `tokio::task_local!` |
|---|---|---|---|---|
| Public under [ADR 0005](../adr/0005-documented-public-laravel-rust-api-only.md) | Yes, but relies on undocumented readiness | Yes | No: needs a direct `laravel-rust-core` dependency | Yes (Tokio, not laravel) |
| Sync read in `Decode` | Yes. `None` only in the cross-thread first-access race | Yes | Yes | Yes |
| Typed | Yes | No: string key, serde | Yes | Yes |
| Exists in every context without setup | Yes | Yes | Yes | No: only inside a scope publisher entered |
| Shared with `laravel::task::spawn` | Yes | Yes | Yes | No |
| Carried into jobs, queued listeners and `dispatch_sync` | No | **Yes** | No | No |
| Read cost | ~63 ns | ~25–44 ns | ~29 ns | <1 ns |

### Which is viable for a sync read inside `Decode`

**The `once` route is viable on the public API, given five rules:**
- **The body must never await.** It only builds `Arc<State>`, and `State` holds atomics (or a `Mutex`) so it can be changed through the shared `Arc`.
- **`None` means draft mode is off.** A `None` only happens while another thread is inside the very first computation of the state in that context. No code can have turned draft mode on before that computation finishes, because every setter has to obtain the state through the same `once`. Treating `None` as the default is therefore what a strict ordering would have returned. Synchronous setters can instead retry `now_or_never()` until `Some`, since the competing poll only allocates. Setters can also simply be `async`.
- **Check `Context::current()` first.** `Decode` must call it (public, `Option`) before touching the state, because both `once` and `get_hidden` panic outside a context. A query can't start outside a context, because the database manager is resolved through `Context::expect` (`dbc/db.rs:790-808`; `core/container/mod.rs:376-377`). Raw `AnyRow`s can still be decoded later, wherever app code takes them.
- **Initialize the state early.** Publisher's middleware and every publisher setter should await `draft_state()`, so within a request the value has settled before any handler code decodes a row. That rules the race out in requests. In jobs, commands and tests, the first access may come from `Decode`, which is still ready on first poll.
- **Guard the readiness with a test.** Since readiness is undocumented, publisher should keep a test asserting that `draft_state().now_or_never().is_some()` in a fresh context, so a framework upgrade that adds an await point fails loudly ([ADR 0006](../adr/0006-releases-follow-laravel-rust-major-versions.md) already makes each upgrade deliberate).

**The `get_hidden` route is viable too, and the cheapest public read.** But see the propagation trade-off below.

**`Internals::local<T>` is the exact fit but isn't public.** It would need a maintainer override, or the upstream ask already listed in capabilities §15 (a public `context::local<T>()` or non-propagating hidden values). Either upstream change would also make the readiness caveat moot.

**A publisher-owned task-local doesn't replace per-context state.** It can't back the imperative `allow_draft_content()` in jobs, commands or tests that publisher didn't wrap, and it doesn't follow `laravel::task::spawn`. It does suit the nesting `with_draft_content(fut)` / `without_draft_content(fut)` helpers (F6), as a scoped override read before the per-context state. A toggle written into the shared per-context state can be clobbered by concurrently spawned tasks, as capabilities §15 notes for `add_hidden`. The same holds for `once` state, because both are shared by every clone of the context.

### The job-propagation trade-off

- **PHP behavior.** PHP keeps draft mode in a scoped service: a boolean "scoped to the request or job, default false" ([`php-publisher-inventory.md`](php-publisher-inventory.md) F6). `GLOSSARY.md` defines draft mode per "request, job or test".
- **`once` matches it.** Every job starts with draft mode off, and a job that should see drafts turns it on itself.
- **`add_hidden` diverges.** Every job, queued listener, chained or batched job, and `dispatch_sync` started from a request with draft mode on would read drafts, including app jobs publisher knows nothing about (mailers, search indexing, cache warmers). That would expose unpublished content outside the admin request that allowed it. The only public escape is a `forget_hidden` before each dispatch, which publisher can't impose.
- **Opt-in propagation stays possible.** If propagating draft mode into a job is wanted, publisher can offer it explicitly on top of the `once` state, for example a job wrapper or a dispatch helper that carries the flag in the job's own data. The reverse isn't possible with `add_hidden`, because there's no public job-start hook to reset it (capabilities §15).

**Gist:** use `#[laravel::once]` state read with `now_or_never()`. It's public, typed, ready on first poll by construction, and not carried into jobs (PHP parity). Treat `None` as "off" and guard the readiness with a test. Reject `add_hidden` because it leaks draft mode into every job. Keep the upstream ask for a public `context::local<T>()`.

---

## Unverified or limited

- **Readiness on first poll is not a documented guarantee.** It follows from `core/context/once.rs` in 0.2.0 and was observed by probe, but no guide or rustdoc promises it.
- **Real-worker propagation wasn't run.** Propagation through a worker (`queue:work` on the database, Redis or SQS drivers) is verified from source only (`q/queue/worker.rs:68, 221` → `payload.rs:119-140, 334-342`). The probe ran `dispatch_sync` and the `sync` connection, which share that `Payload::run` path.
- **Several propagation paths are source-only.** Queued listeners, chains, batches, `queue::bulk` and scheduled jobs weren't exercised by the probe.
- **The race was induced, not caught naturally.** The probe forced it by sleeping inside the body. With a body that only allocates, the window is the allocation itself. It wasn't observed occurring naturally, and no attempt was made to.
- **The timings are rough.** They come from single runs of a tight loop on one machine. They indicate magnitude, not precise cost. The task-local figure is likely flattered by loop-invariant optimization.
- **HTTP requests weren't probed.** The request-context behavior (a new context per request, including test requests) is from source (`lr/foundation/kernel.rs:430-438`; `lr/testing/request.rs:635-641`).
