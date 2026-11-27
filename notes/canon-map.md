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

## (next rungs land here, in the measured order: non-total tests, var-in-main, sentinel absence, runCatching-in-suspend)
