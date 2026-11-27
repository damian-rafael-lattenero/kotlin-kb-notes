# canon-map — the Canon's concepts in Kotlin (the Mapping piece, plan §2)

One section per Canon concept, added rung by rung (`plan-denotational-engine`
U11–U25, the measured violation order). Each row carries: the Kotlin equivalent,
an example that compiles, the DIFFERENCE from Haskell, and the TRAP or «gap».
Verification is honest per the KB's maintenance law: compiled in this fleet
(where named), or source-checked against kotlinlang.org — never from memory.

## `sum-product-types` — B06 (U11, the measured #1 violation: stringly-typed taxonomies)

**Equivalent.** A sum type is a `sealed interface` with `data class` / `data object`
branches; a product type is a `data class`; a taxonomy whose branches carry no
distinct payload is an `enum class`. A closed wire vocabulary rides the enum with
a `wire` property and a TOTAL parse — never a `Set<String>` of literals.

```kotlin
// The closed taxonomy as an enum with a total parse (this fleet's compiled shape:
// agent-brain CorrectionKind; the degraded constructor is the honest default).
enum class CorrectionKind(val wire: String) {
    STEER("steer"), STOP("stop"), CANCEL("cancel"), EXPLICIT("explicit");
    companion object {
        private val byWire = entries.associateBy(CorrectionKind::wire)
        fun parse(wire: String?): CorrectionKind = wire?.trim()?.lowercase()?.let(byWire::get) ?: EXPLICIT
    }
}

// Sum with payloads: sealed interface + exhaustive when — NO else, ever.
sealed interface Verdict {
    data class Ok(val rows: List<Row>) : Verdict
    data object Empty : Verdict
}
fun render(v: Verdict): String = when (v) {
    is Verdict.Ok -> "rows: ${v.rows.size}"
    is Verdict.Empty -> "nothing"
}   // the compiler checks exhaustiveness; an `else` silently kills that check
```

**Difference.** Kotlin's sums are nominal and closed (like Haskell's ADTs — no
outside module may add a branch), but there is no built-in generic sum
`Either<L, R>`: use Arrow's `Either` or a hand-rolled sealed interface (Kotlin
2.5's rich errors, KT-68296, will change this — tracked in
`fp-kb/notes/kotlin-error-taxonomy.md`). Exhaustiveness is checked only for
`when` used as an EXPRESSION over a sealed/enum/boolean type.

**Trap.** The migration trap is `else`: a `when` over a sealed tree with an
`else` branch compiles forever and swallows every future branch silently. The
parse trap is `enumValueOf` — it THROWS on unknown wires (`IllegalArgumentException`),
so a wire boundary parsed with it is a crash waiting for one typo; the total
`byWire ?: degraded` parse is the law (the bus never breaks a turn).

**Gap.** None for this concept: sealed + enum + total parse covers the
taxonomy need end to end.

Sources: kotlinlang.org docs (sealed classes, enum classes) — source-checked
9/11 for `kotlin-kb/notes/modern-language-features.md`, which carries the same
shapes; compiled and in production as `dev.lattenero.brain.bus.CorrectionKind`
(agent-brain, U8) and `dev.lattenero.brain.memory.CorrectionStatus`.

## `total-functions` — B21 (U12, the measured #2 violation: non-total tests)

**Equivalent.** Kotlin has no totality checker — the totality law here is
discipline with three named shapes: no `!!` (a bare NPE that names nothing:
`?: return` at the edge, `requireNotNull(x) { "context: $x" }` when the
invariant is real, `assertNotNull(x)` before the use in a test), no unsafe
`as` on data you did not just construct (`as?` + `?:` instead), and no
expression-bodied `@Test` without an explicit `: Unit` — a nullable tail makes
the method not-void and JUnit silently SKIPS it (measured in U8: a guard law
that never ran).

```kotlin
// The totality table in a test: every input lands somewhere, and a failure
// names its row (the fleet's fixed shape from the U8 measured bug).
@Test
fun `the guard runs`(): Unit = runBlocking {
    producer.correction("t9", "steer", "still fine")
    assertEquals(1, events(file).size) // Unit is the last statement, declared
}

// The boundary read: total, degraded, no exception channel.
fun parseCount(wire: String?): Int =
    wire?.trim()?.toIntOrNull() ?: 0
```

**Difference.** GHC flags incomplete patterns (`-Wall`) and a partial function
crashes with a pattern-match failure; Kotlin's type checker proves only
sealed-`when` coverage — `!!`, `as`, `first()` and the Unit?-skip all compile
clean. Totality in Kotlin is convention plus gates, not a checker.

**Trap.** The test trap: `assertEquals(x, y.field!!)` in a fixture answers a
bare NPE with no message — `assertNotNull(y.field)` names the row that was
null. The interface trap: `: Unit =` looks like noise, and one dropped `Unit`
silently removes a test from the suite while the suite still reports green.

**Gap.** None for the discipline; the checker-level gap is Kotlin's: partiality
never appears in the type (`!!` is typed `T`, not `T!`), so only gates and
review see it.

Sources: the fleet's compiled U8 fix (`aWriteFailureNeverPropagatesIntoTheTurn`
in zcode-bot-kotlin BusProducerTest, `: Unit = runBlocking` with the explicit
Unit tail); `kotlin-kb/notes/idioms-and-pitfalls.md` (the early-return shapes,
`!!` as the audited code smell); JUnit 5 void-method semantics (JUnitAppender
skip behavior, measured 26/11 in the U8 fix).

## `immutable-data` — B02 (U13, the measured #3 violation: var in main sources)

**Equivalent.** Kotlin bindings are `val` (a reference that never rebinds) or
`var` (a rebindable slot). The law: main sources bind `val` only — a new value
replaces the old one, it is never mutated in place. `var` survives in test
sources (fixtures and `lateinit` live there) and nowhere else.

```kotlin
// The accumulator WITHOUT a slot: the fold produces each intermediate value,
// and only the final one survives (the fleet's totals, the parser's sums).
fun totalize(rows: List<Row>): Int =
    rows.fold(0) { acc, row -> acc + row.n }

// The update WITHOUT a slot: a persistent copy — the old value stays valid.
data class State(val ids: List<String>, val open: Boolean)
fun reopen(s: State): State = s.copy(open = true)
```

**Difference.** Haskell has no rebinding at all — a let shadow is a new
binding, and every update returns a new value (the Okasaki result: immutability's
cost is a myth for everyday shapes; updates share structure instead of
copying). Kotlin's `var` rebinds silently, so the language cannot tell you a
slot was written twice from three call sites — only the gate and review can.

**Trap.** The rebind trap: a `var` mutated inside a suspend block or a lambda
is a hidden channel between code that never mentions each other — the failure
mode the U8 corrections loop was built to catch. The accumulation trap:
`var n = 0; list.forEach { n += it }` is the shape the fold replaces, and it
is the ONLY legitimate shape the denial's fix message names (a fold), not a
worse version of itself.

**Gap.** Kotlin collections declared `val` still mutate from inside
(`mutableListOf` behind a `val`): the binding is immutable, the value is not.
The law covers the binding; the deep-immutability layer (truly persistent
collections) is a library question (kap's records, kotlinx.immutable
collections) — out of this rung's scope.

Sources: `fp-kb/notes/okasaki-persistence-in-one-paragraph.md` (the cost
result, distilled 14/11); the fleet's compiled state-record snapshots
(zcode-bot-kotlin channel state); the U10 measured debt line: 217 var sites in
main sources fleet-wide.

## (next rungs land here, in the measured order: sentinel absence, runCatching-in-suspend)
