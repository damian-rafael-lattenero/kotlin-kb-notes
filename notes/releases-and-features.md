# Kotlin releases and features — the 2.2 → 2.5.0 timeline (2.5.0 verified 9/12/2026)

Sources: kotlinlang.org/docs/whatsnew22.html, whatsnew23.html, whatsnew24.html,
whatsnew25.html (2.5.0, Dec 2026). kotlinlang.org also ships
`docs/_llms/*.txt` plain-text mirrors of the docs — the LLM-friendly way to
re-read a page without scraping HTML.

## What stabilized when (adopt NOW)

| Feature | Where it stands | Why the owner's stack cares |
|---|---|---|
| **Guard conditions** in `when` subjects (`if` clauses per branch, 2.2.0 STABLE) | `when (x) { is Resp.Ok if x.value > 0 -> ... }` | exhaustiveness + a predicate in one branch — kills `else` noise in ADT dispatch |
| **Non-local break/continue** (2.2.0 STABLE) | `break`/`continue` targeting an OUTER loop from a lambda | sparingly — usually the loop wants a named function, not a jump |
| **Multi-dollar interpolation** (2.2.0 STABLE) | `$$"cost: $$amount"` renders `${'$'}amount` literally | the fix for shell/JSON templates — no more `${'$'}` escapes (the bug this repo hit twice on 9/11!) |
| **Context parameters** (preview 2.2 → STABLE in 2.4.0) | `context(Env) fun run(): Int` | typed ambient parameters WITHOUT data-flowing them: the FP answer to Reader-style threading; replaces "pass the logger/db through every call" |
| **Explicit backing fields** (2.3.0) | `val score: Int get() = ...` with a separate `_score` backing field declared in the property | the public-read / private-write pattern without the `private var + public get()` clunk |
| **Unused return value checker** (2.3.0 + `returnsResultOf()` contract 2.4.0 experimental) | compiler warns when an expression's value is discarded | the compile-time net under "fire-and-forget" bugs |
| **Consistent intra-module inlining** on Native/JS/Wasm (2.4.0) | klib compile-time behavior | multiplatform perf parity; irrelevant to JVM-only repos |

## Version pins for this machine's repos

- kap / agent-brain / zcode-bot-kotlin / whatsdigest-kt all pin
  `kotlin = "2.5.0"` (verified in each `libs.versions.toml`, 9/12/2026) and
  compile on Corretto 25; the JVM toolchain is 25 everywhere.
- K2 is the only compiler since 2.0; **from 2.4.0 you cannot roll back to
  the old frontend** (k2-compiler-migration-guide) — treat language-version
  bumps as one-way doors: upgrade in a branch, run the whole gate
  (`./gradlew build`) before merging.

## What to adopt per repo, in order

1. `$$` multi-dollar interpolation wherever a template embeds shell/JSON
   (the `${'$'}` escapes scattered in older Kotlin are now deletable).
2. Guard conditions in ADT-heavy dispatch (kap's Schedule/Supervisor paths).
3. Context parameters for cross-cutting deps (config, clock, logger) —
   adopt where a data class currently threads 5+ params by hand; NOT
   dogmatically in libraries that must stay 2.1-compatible.
4. Explicit backing fields for the immutable-surface/mutable-core pattern.
5. The unused-return-value checker as a WARNING first, gate later.

## 2.4.20 + 2.4.21 additions (historical — superseded by 2.5.0 on 2/12/2026)

Details the 2.4.x table above does not carry; these remain available in 2.5.0
(2.4.0 Jul 14 2026, 2.4.20 Sep 7 2026, 2.4.21 patch). Sources: whatsnew24.html,
whatsnew2420.html.

- **Map fallbacks** (`ExperimentalStdlibApi`, 2.4.0): for `Map<K, V?>`,
  `getOrElseIfNull/getOrPutIfNull` (stored null behaves like a missing key) vs
  `getOrElseIfMissing/getOrPutIfMissing` (stored null is a value). The `Missing`
  variants make negative caching correct: a stored null short-circuits the
  default (the semantics the brain's breaker/replay cache wants).
- **`allDistinct()` / `allDistinctBy()` / `allEqual()` / `allEqualBy()`**
  (`ExperimentalStdlibApi`, 2.4.20) on collections/sequences/arrays — replaces
  the `set.size == list.size` uniqueness idiom with named intent.
- **Lazy assertion messages** (`ExperimentalKotlinTestApi`, 2.4.20):
  `assertEquals(expected, actual) { "…$items" }` — the message lambda runs only
  on failure; aligns with JUnit 5 and feeds power-assert. Prefer in new tests.
- **`StackTraceRecoverable`** (`ExperimentalStdlibCoroutineSupportApi`, 2.4.20):
  domain exceptions with non-standard constructors override
  `copyForStackTraceRecovery()` so kotlinx.coroutines recovery keeps error
  codes/partition/offsets instead of falling back to a bare re-wrapped copy.
- **`@IntroducedAt("1.2")`** (experimental, 2.4.0) on newly added optional
  parameters generates the hidden version-based overloads — the binary-compat
  tool for kap's published API; do NOT combine with `@JvmOverloads`.
- **Collection literals** (`-Xcollection-literals`, experimental): `val xs:
  List<String> = ["a", "b"]`; custom containers join via `operator fun of(...)`
  (nested literals resolve recursively against expected types).
- **Const evaluation** (`-Xintrinsic-const-evaluation`, experimental):
  `.lowercase()/.trim()` etc. on const strings, unsigned ops, `enum.name`,
  annotated `IntrinsicConstEvaluation`.
- Stable stdlib: **`kotlin.uuid.Uuid`** cross-platform (parse null on invalid,
  comparable; V4/V7 generation still experimental); **`isSorted()` family**
  (short-circuiting, no sort); **`UInt/ULong.toBigInteger()`** (JVM).
- JVM/runtime: Java 26 bytecode supported; `when` over JVM 21 compiles to
  `invokedynamic` — stable and ON by default since 2.4.20; annotations written
  into Kotlin metadata by default. Gradle: 7.6.3–9.5.0 (2.4.0), 9.7.0 (2.4.20).
- FP tie-in: context parameters are the capability-injection seam — the
  effectful capability (Meter/Clock/Random) travels in the context while the
  function's shape stays pure (fp-kb pure-core-effects-edges.md); explicit
  context arguments at call sites remain experimental
  (`-Xexplicit-context-arguments`).

## 2.5.0 — released 2 December 2026 (the fleet's current version)

Sources: whatsnew25.html, the 2.5.0 release post and the 2026-12 value-classes
blog post. All four repos (kap, agent-brain, zcode-bot-kotlin, whatsdigest-kt)
pin `kotlin = "2.5.0"`.

**Stable in 2.5.0, adopt now:**

- **Kotlin/Wasm is Stable** — production-ready, smaller binaries, semantics
  aligned with the other targets. JavaScript interop and the Wasm Component
  Model remain outside the stability guarantee.
- **Name-based destructuring** in `only-syntax` mode, now the default: `val (x, y)`
  keeps positional behavior; `(val x, val y)` destructures by name. Value
  classes use name-based destructuring automatically.
- **Unused return value checker** enabled by default in `check` mode.
- **Improved compile-time constants**: `.lowercase()`, `.trim()`, unsigned ops,
  `enum.name` on `const` values.
- **`@IntroducedAt`** stable — version-based overloads for optional parameters;
  the binary-compat tool for kap's published API. Never combine with
  `@JvmOverloads`.
- **`kotlin.math.TAU`**, **`KCallable.container`**, **Java 28 bytecode**,
  **ES2020 target**, the **new npm dependency DSL** and the **Kotlin settings
  plugin**.
- **Swift export Beta** with the `export { swift { } }` DSL; **SwiftPM import
  Beta**; **KMP publication as `.kar`** (one archive per library, far fewer
  files); **Node.js 24.22.1** by default (the previous default trusted the
  eMudhra certificates involved in the 2026 incident).

**Experimental, opt-in, do not adopt in released repos yet:**

- **Full value classes** (`-Xfull-value-classes`): multi-field value classes,
  abstract value classes and `value object`. Alpha; breaking changes expected;
  no repo enables the flag. See `value-classes.md`.
- **Companion extensions and blocks** (`-Xcompanion-blocks-and-extensions`):
  `companion` modifier on top-level extensions and `companion { }` blocks
  without declaring a companion object; static members on platforms that
  support them.
- **Strict equality for structural classes**
  (`-Xstrict-equality-for-structural-classes`): warns when a `==`/`!=` between
  data classes, data objects, final value classes or enums is always
  false/true.
- **`onTrue` / `onFalse` / `ifOrNull`** (`ExperimentalStdlibApi`), **Unicode
  `CodePoint`** (`ExperimentalUnicodeApi`), **webpack-free browser apps**,
  the **browser test DSL for `wasmJs`**, the **new KMP compilation scheme**,
  **incremental compilation of common JVM sources** and the **Node.js
  toolchain**.
- **Kotlin/Native:** Xcode 27 supported; `macosX64`, `tvosX64`, `watchosX64`
  and `watchosArm32` are now errors (the Intel Apple targets finish their
  deprecation cycle).

**2.5.20 preview:** the `inline` keyword across platforms, `@WillBecomeValue`
migration diagnostics, and the completion of the inline-class spelling
requirements. **2.6.0 preview:** copy vars for value classes.
