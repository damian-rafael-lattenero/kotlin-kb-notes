# Modern language features — the Kotlin way (verified against kotlinlang.org, 2026-11-09)

## Pattern matching: the honest state

Kotlin does NOT have Rust/Scala-style top-level `match`. The shape is
`when` over sealed hierarchies + destructuring + (2.2+) guard conditions:

```kotlin
sealed interface Verdict {
    data class Ok(val data: List<Row>) : Verdict
    data class Cut(val at: Int, val marker: String) : Verdict
    data object Empty : Verdict
}

fun render(v: Verdict): String = when (v) {
    is Verdict.Ok if v.data.size >= 3 -> "data: ${v.data.size} rows"   // guard: 2.2+
    is Verdict.Ok -> "small: ${v.data.size} rows"
    is Verdict.Cut -> "cut at ${v.at} with ${v.marker}"
    Verdict.Empty -> "nothing"
}   // NO else needed — exhaustiveness is compiler-checked over the sealed tree
```

Laws: prefer `data object` over `object` for singleton branches (nicer
toString + equals); prefer destructuring over accessor chains
(`is Ok(data) -> ...` via data-class `component1()`); keep the hierarchy
`sealed interface` + nested data classes — the compiler sees everything.

## Context parameters (STABLE 2.4.0) — the owner's FP lens

Context parameters thread ambient capabilities TYPED, without parameter
plumbing or runtime lookups — Kotlin's answer to ReaderT:

```kotlin
context(Clock, Db)
fun cobertura(grupo: String): Coverage = ...

// the call site supplies them from ITS context — no arg threading,
// no service locator, no reflection
```

Adopt where a data class threads 5+ identical params by hand. Do NOT
adopt where two call sites exist — explicit parameters win below the
third occurrence (the owner's anti-dogma law).

## Explicit backing fields (2.3+)

```kotlin
class Ledger {
    val items: List<Row>          // public, immutable surface
        field = mutableListOf()   // private backing field, mutable core
}
```

Replaces `private var _x + public val x get() = _x` — same denotation,
less ceremony. Interface properties can carry backing fields too.

## Value classes — the domain-type law's tool

```kotlin
@JvmInline value class Huella(val v: String)   // zero allocation at the JVM boundary
@JvmInline value class ChatId(val v: String)
```

Laws: value classes wrap ONE primitive-ish value; they erase to the
underlying type in most positions (watch reflection/serialization);
use them to make invalid states unrepresentable (the domain-types law)
without runtime cost. Pair with `@RequiresOptIn` for experimental APIs.

## Sealed hierarchies + generics — the ADT toolkit

`sealed interface Either<out L, out R>` with data classes, plus
`inline fun <L, R> Either<L,R>.map(f: (R) -> R2)` shapes — the full
denotational mapping lives in `fp-kb/notes/kotlin-fp-practice.md`; this
note only pins the SYNTAX laws: `out` variance on read positions, data
classes for products, data objects for terminals, exhaustive `when`
(returning, not statement) as the only dispatch on an ADT.

## The deliberately-missing list (do not fight it)

- No free-standing pattern matching / `@` binders in `when` — model with
  destructuring + guards instead.
- No checked exceptions, no `throws` (good) — see
  `coroutines-structured-concurrency.md` for the CE discipline instead.
- No protected-in-interface, no multiple field inheritance — composition
  over inheritance stays the law.
