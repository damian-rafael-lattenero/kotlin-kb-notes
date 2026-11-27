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

## `maybe-either` — B07 (U14): the empty string versus the typed nothing — sentinel absence, the stand-in for a missing id

**Equivalent.** Kotlin's `T?` IS `Maybe` at the type level: `null` is
`Nothing`, the elvis and `?.let` are the binds. The violation is the SENTINEL:
`""` (or `-1`, or a null-with-message pair) as a stand-in for a missing id —
an empty string standing where a typed nothing belongs — one type then
carries two meanings, and every consumer must remember the convention by
heart.

```kotlin
// The sentinel (the measured offender, BusProducer's turn attribution):
val turnId = mutex.withLock { turns[sid]?.turnId ?: lastSeal[sid]?.turnId } ?: ""
// "" flows into the bus payload as if it were a real id — the consumer
// cannot tell "no turn" from a turn whose id is empty.

// The law: keep the typed nothing, translate ONCE at the wire edge.
val turnId: String? = mutex.withLock { turns[sid]?.turnId ?: lastSeal[sid]?.turnId }
put("turn", turnId ?: "")   // "" exists only IN the wire, never in the value
```

The two-shape answer (`FilePlan(null, msg)`) becomes a sum type: `sealed
interface Plan { data class Ready(val path: Path): Plan; data class Refused(val
why: String): Plan }` — the compiler forces every consumer to ask which shape
it holds. Value classes make ids lie-proof: `@JvmInline value class TurnId(val
v: String)` — a `TurnId?` cannot be silently built from `""`.

**Difference.** Haskell makes the two meanings two CONSTRUCTORS (`Maybe`,
`Either e a`) — the shape check is exhaustive; Kotlin's `T?` carries absence
but nothing forces a consumer to ask, so the sentinel sneaks back as a
"default that looks harmless".

**Trap.** The display-default trap: `?: ""` is CORRECT for prose ("resets in
5m" ?: "") and WRONG for identity (a turn, an sid, a key) — same syntax, two
morals. The census (27/11) found 7 id-anchored sites: 3 true offenders, 4
honest display defaults. That is why this concept has NO mechanical gate: the
law needs the tree, and it is enforced by the weekly adherence sample and the
corrections loop instead (the plan's own rule: only unambiguous patterns get
a deny).

**Gap.** Kotlin 2.5's rich errors (KT-68296) will give `Either` a native
syntax; until then Arrow's `Either` or a sealed pair carries the failure side.

Sources: the measured offenders (`BusProducer.kt:156/176`, `BotCommands.kt:2903`
— `hub.peek()?.taskId ?: ""` used as a lookup key); the honest contrast
(`CorrectionStatus.parse(wire): CorrectionStatus?` — null IS the unknown, no
sentinel); the census of 27/11 in `agent-brain/evals/canon-adherence.tsv`.

## `io-effects-edge` — B20 (U15, the measured #5 violation: CE laundering) — errors as values in coroutines

**Equivalent.** Over suspend code there are FOUR channels, never one: the
typed value (`Either<E, A>` / a small sealed error, the caller MUST handle),
`throw` (bugs and invariants only — `requireNotNull`, honest crashes),
CANCELLATION (cooperative only — never caught, converted, wrapped or logged;
rethrown always), and Border Convert (a throwing library converted ONCE at
the edge — convert the KNOWN case, rethrow the unknown). The full taxonomy:
`fp-kb/notes/kotlin-error-taxonomy.md`.

```kotlin
// The laundering (the measured audit shape — now fixed fleet-wide):
val answer = runCatching { client.query(q) }.getOrNull()
// CancellationException IS a Throwable: the rescue leg runs after the
// caller cancelled, and structured scopes hang or lose work.

// The ladder (the fleet's law, measured 17/11 and holding):
try {
    client.query(q)
} catch (ce: CancellationException) {
    throw ce                 // the cancellation arm FIRST — always rethrow
} catch (e:KnownError) {
    Either.Left(map(e))      // the narrow arm
}
// or kap catching/settled at the edge — the operators already do the dance.
```

**Difference.** Haskell has no cancellation channel — `IO` failures are
values (`try`/`Either`) or async exceptions handled in dedicated spots; the
Kotlin/coroutines subtlety is that cancellation LOOKS like an exception, so a
wide arm swallows a control-flow signal. The four channels exist to keep
those apart.

**Trap.** `runCatching` and stdlib `Result` catch `Throwable` — over suspend
code they ARE the laundering. But the census (27/11) found ZERO
suspend-wrapping sites left (the audit's fixes held) and 23 grandfathered
wide arms — pure parse conversions (`runCatching { json.parse... }`) are the
honest total-parse shape and stay legal. The gate denies new laundering only.

**Gap.** Kotlin 2.5's rich errors (KT-68296) change the SYNTAX of the typed
channel, not the taxonomy — the four channels and the CE law survive it.

Sources: `fp-kb/notes/kotlin-error-taxonomy.md` (the four channels, the 17/11
audit of 7 sites); kap's `catching`/`settled` operators (the CE-arm-first
dance, LAWS.md); the census of 27/11: 0 laundering sites, 23 grandfathered
wide arms.

## (next rungs land here, in the measured order)
