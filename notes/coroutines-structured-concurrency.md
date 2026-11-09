# Coroutines: structured concurrency and the cancellation discipline

The executable reference is kap (`LAWS.md`, `SPEC-5.0-concurrency.md`);
`fp-kb/notes/questionnaire-1-domain-types-errors.md` carries the daily
questionnaire. This note pins the WHY and the compiler-level shapes, so a
fresh session has the whole picture without opening three repos.

## The one law everything derives from

**CancellationException is control flow, not an error.** It extends
RuntimeException on the JVM, so every catch-all swallows it, and every
swallowed cancellation corrupts structured concurrency: parents stop
learning that a child died, scopes leak, timeouts stop working.

```kotlin
// ❌ the disguised catch-all — runCatching catches CE too
val r = runCatching { motor.preguntar(prompt) }

// ✅ the designed boundary — rethrow CE before anything else
val r = runCatching { motor.preguntar(prompt) }
val e = r.exceptionOrNull() ?: return r
if (e is CancellationException) throw e
// ...domain mapping continues
```

Measured in this ecosystem (8/11): kap 5.2.1 shipped `traverseSettled`
honoring this law and `Process` hook arms rethrowing — the audit rule
set (kap-detekt-rules `ManualWaitLoop`) is the mechanical gate.

## Structured concurrency shapes

- A coroutine lives INSIDE a scope; `CoroutineScope` is built, not
  global (`SupervisorJob() + Dispatchers.Default + CoroutineExceptionHandler`
  at the border, like the daemon's `fondo` scope). `GlobalScope` is
  banned by the CI sweep.
- `withTimeout` bounds the operation, and the timeout ARRIVES AS CE —
  catch-all timeouts that convert CE to a domain error are the classic
  bug (kap's law: check `isActive` before converting).
- `coroutineScope {}` for parallel decompositions that fail together;
  `supervisorScope {}` only where one child's death must not kill its
  siblings (the Supervisor pattern kap formalized in 5.0).
- `Mutex` over `synchronized` (suspending, no thread pinning);
  `AtomicInteger/AtomicBoolean` for counters/flags (the daemon's queue
  depth and single-flight gates).

## Flow — cold streams with the same discipline

`Flow` is a cold declarative stream; `StateFlow`/`SharedFlow` are the
hot ones. Laws: never swallow terminal exceptions in operators
(`catch` + rethrow CE first); `collect` inside a scope (lifecycle-aware
collectors only); backpressure via `buffer`/`conflate` explicitly, never
by accident. kap-stream (5.0) formalizes the streaming laws — use kap's
KapStream where a domain stream needs supervision/backpressure; plain
Flow stays for UI-free internal pipelines.

## The dispatchers table (the honest defaults)

| Dispatcher | Use for | Never for |
|---|---|---|
| `Dispatchers.Default` | CPU work, the background scopes | blocking IO |
| `Dispatchers.IO` | JDBC, HTTP clients without their own engine | CPU loops |
| `Dispatchers.Main` | UI only — none of these repos | anything here |
| a dedicated `limitedParallelism(n)` | the single-flight gates | global mutation |

Blocking inside a coroutine is the second classic sin (a pinned worker
thread is a leaked resource): the JDBC calls in `db.con { }` ride
`withContext(Dispatchers.IO)`; the HTTP clients (Ktor CIO) do NOT need
IO — their engine suspends.

## Virtual time for tests

Deterministic concurrency tests use kap's virtual-time `Kap {}` runs
(`SupervisorLawsTest` style): no sleeps in tests, the scheduler moves
the clock. A test that needs `delay` to pass is a bug in the design, not
in the timing.
