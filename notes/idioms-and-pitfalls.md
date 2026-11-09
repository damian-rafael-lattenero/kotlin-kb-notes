# Idioms and pitfalls — the shapes detekt and the owner's laws keep meeting

Every pitfall here was measured in this ecosystem at least once; the
mechanical gates (detekt + the CI sweeps + kap-detekt-rules) encode the
ones that repeat.

## Nullability — the compiler is the type system's mouth

```kotlin
val archivo = fila.archivo ?: return emptyList()   // early return, no !!, no let-chains
val f = info?.let { File(it.path) }?.takeIf { it.exists() }   // measured shape (AdjuntoLegajo)
```

- `!!` appears in the audits as a code smell — the typed null-flow
  refactor (zcode-bot-kotlin `cc6e114`) replaced three `!!` with typed
  early returns; keep it that way.
- `lateinit` for DI/injection only, never for domain state.

## Scope functions — pick by what the receiver IS

| Function | The receiver is | Read it as |
|---|---|---|
| `let { }` | `it` (a value) | "transform / guard-and-use" |
| `apply { }` | `this` | "configure an object" |
| `also { }` | `it` | "do a side effect and pass through" |
| `run { }` | `this` | "compute + expose a result" |
| `with(x) { }` | `this` | "operate on a receiver" |

The measured trap: chaining three different scope functions on one
expression — nobody can read the receiver anymore. Max ONE scope
function per expression, and prefer a named function past two lines.

## runCatching — the disguised catch-all

Covered in `coroutines-structured-concurrency.md`; the idiom law here is
mechanical: **after every runCatching, CE rethrows BEFORE the domain
mapping** (the turnoDelModelo shape in whatsdigest's ComandosDigest —
the audited, test-pinned shape).

## The `${'$'}` era is over (2.2 multi-dollar interpolation)

Every shell/JSON template that used `${'$'}` escapes can read `$$"..."`;
the measured bug this fixes: the 9/11 daemon edit that printed the
literal `${cfg.brainUrl}` instead of the value. In templates with dollar
signs (cron expressions, shell, JSON examples), write `$$` and the
single-`$` parts stay literal.

## JVM interop — where Java leaks in

- Overloads/bridges may produce platform types — public APIs wrap them
  immediately (the JDBC `rs.getString` results cross into typed Kotlin
  at the repository boundary, never later).
- `kotlin.jvm.Throws` documents but does not enforce; the error-as-value
  law (Result/Either) stays the contract for domain calls.
- SAM conversions + `Function` types in public signatures leak Java
  idioms — prefer real fun interfaces (`fun interface OnProgress`).

## Naming/shape laws detekt keeps enforcing here

- Constants over magic numbers (detekt MagicNumber bit BrainRecall's
  `.take(100)` on 9/11 — named `TRUNC_WARN`).
- One job per function (detekt LongMethod/CyclomaticComplexMethod bit
  the daemon Main twice in one day — extract the wiring).
- A loop with 2+ break/continue jumps gets split (detekt
  LoopWithTooManyJumpStatements bit AdjuntoLegajo on 9/11).
- File name matches the single top-level declaration
  (MatchingDeclarationName moved BlobUploader to its own file).
