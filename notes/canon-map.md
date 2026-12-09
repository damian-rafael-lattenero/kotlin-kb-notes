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

## `pure-function` — B01 (U16, rung 6)

**Equivalent.** Kotlin has no effect system — the law is positional: a pure
function touches nothing but its parameters and returns everything it made.
`fun totalize(rows: List<Row>): Int` is pure by inspection; a function that
also logs, reads a clock, or mutates a field is not, and the name or the
package says so. The fleet's shape: `computation` functions stay pure, the
suspend/IO ones live at the edges.

```kotlin
// Pure: the answer is fully determined by the arguments.
fun render(v: Verdict): String = when (v) { /* ... */ }

// NOT pure (the edge's job): it touches the world.
suspend fun publish(v: Verdict)   // effects live here, at the edge
```

**Difference.** Haskell ENFORCES it — `IO a` in the signature is the world's
marker, and a pure function cannot lie. Kotlin's signature cannot promise
purity, so the gate, the var-in-main law, and review carry it.

**Trap.** The hidden read: a pure-looking function reading a global or a
companion-object field is two functions in one — its answer depends on state
the signature never mentions.

**Gap.** No `IO` marker, no purity checker; the `@Pure` proposal stays parked
(the owner's U10 decision).

## `first-class-functions` — B03 (U16, rung 7)

**Equivalent.** Functions ARE values: stored, passed, returned. Kotlin's
function types (`(A) -> B`), method references (`::render`), and lambdas are
the whole story; the suspend variant (`suspend (A) -> B`) is a DIFFERENT type
— the one trap.

```kotlin
val steps: List<(String) -> String> = listOf(::trim, ::lowercase, ::escape)
val clean = steps.fold("  Hi ") { acc, step -> step(acc) }
```

**Difference.** Haskell's functions are curried by default — every function
takes one argument; Kotlin's take tuples (parameter lists), so partial
application needs explict lambdas (`{ y -> f(x, y) }`), not `f x`.

**Trap.** The suspend mismatch: passing a `suspend` lambda where a plain one
is expected is a compile error, and wrapping one to fit is the smell — the
shape of the value says whether it may wait.

**Gap.** None: function types, references and lambdas cover it.

## `currying` — B04 (U16, rung 8)

**Equivalent.** No auto-currying: a multi-parameter function is one function
of a parameter list. The Kotlin form of currying is the chained single-
parameter function, used where partial application earns its keep
(`validate(scope)(doc)`), and `curried {}` builders where it does not.

```kotlin
fun rate(currency: String): (Int) -> String = { cents -> "$cents minor of $currency" }
val rateEur = rate("EUR")     // partially applied, reused
rateEur(100)                  // the rest applied later
```

**Difference.** Haskell: `f :: a -> b -> c` IS `a -> (b -> c)` — partial
application is the default and free. Kotlin pays for it deliberately: a
two-parameter function does not partially apply, ever.

**Trap.** Currying everything: `f(a)(b)(c)` chains read worse than one named
function with three parameters — the anti-dogma law applies (adopt where
partial reuse exists, not for the fashion).

**Gap.** No syntax sugar for it; the `curried` pattern is a library shape.

## `composition` — B05 (U16, rung 9)

**Equivalent.** The pipeline replaces the dot: `f(g(x))` reads backwards, so
Kotlin composes forward with extensions and `let` — `x.let(::g).let(::f)` —
or function-valued chains (`steps.fold`, U16's rung 7 drill). Composition is
the fleet's default shape: parse → map → fold.

```kotlin
val names = rows.map(::name).filter(::recent).take(3)
```

**Difference.** Haskell has the operator: `f . g`, and point-free style is
idiomatic. Kotlin composes with `.` and `let` in sequence — the same graph,
stated left-to-right.

**Trap.** The over-chain: a `let`-chain five deep is an imperative program in
a costume — extract the named steps (each pure, each testable) and compose
THEM.

**Gap.** No composition operator; extension chains are the idiom.

## `pattern-matching` — B08 (U16, rung 10)

**Equivalent.** The `when` over a sealed tree, expression-position, NO `else`
— Kotlin's match is exhaustive exactly when the subject is sealed/enum and
the `when` returns a value (B06's law, deepened here).

```kotlin
fun face(c: CorrectionKind): String = when (c) {
    CorrectionKind.STEER -> "steer"
    CorrectionKind.STOP -> "stop"
    CorrectionKind.CANCEL -> "cancel"
    CorrectionKind.EXPLICIT -> "explicit"
}   // the type checker proves coverage; an `else` would end the proof
```

**Difference.** Haskell's `case` matches STRUCTURE (patterns bind parts:
`Just (x:xs)`), Kotlin's `when` matches subjects and conditions — deep
destructuring needs data-class components in the branches.

**Trap.** The statement-position `when`: as a statement the type checker
loses its exhaustiveness grip (a non-exhaustive one only warns), so the law
is `when` as an EXPRESSION, value out, no `else`.

**Gap.** No `@` binders, no nested structural patterns — destructuring plus
guards (2.2+) carry what Haskell's patterns do, noisier.

Sources: the fleet's compiled examples throughout (CorrectionKind's
exhaustive dispatch, the state-record pipelines); kotlinlang.org (functions,
when) source-checked in the earlier rows' era.

## `recursion-folds` — B09 (U17, rung 11)

**Equivalent.** The loop replacement with an order: `fold` is the left fold
(accumulates from the start — the everyday one), `foldRight` the right fold
(ends first — the one that can stop early on lazy structures). Recursion
survives only where the shape is the algorithm (trees); lists fold.

```kotlin
fun total(rows: List<Row>): Int = rows.fold(0) { acc, r -> acc + r.n }
fun best(rows: List<Row>): Row? = rows.foldRight(null) { r, acc -> if (acc == null || r.n > acc.n) r else acc }
```

**Difference.** Haskell's `foldr` can terminate early on INFINITE lists
(laziness feeds it one constructor at a time); Kotlin's `foldRight` materializes
the whole list first — the laziness gap, deferred to B16's row.

**Trap.** The wrong fold: an accumulator whose combining step is not
order-symmetric silently differs between `fold` and `foldRight` (string
building!) — the test that pins the order is the fix.

**Gap.** None for lists; the guard-shape (early exit) is `asSequence()`'s
job, a different rung's concern.

## `type-classes` — B10 (U17, rung 12)

**Equivalent.** The typeclass is an interface carrying LAWS (not just
methods), with instances written OUTSIDE the types they serve. Kotlin's
nearest shape: an interface + extension-or-object instances + a generic
function constrained by it.

```kotlin
interface Codec<T> { fun encode(t: T): String; fun decode(s: String): T? }
object RowCodec : Codec<Row> { /* ... */ }
fun <T> roundTrip(t: T, codec: Codec<T>): T? = codec.decode(codec.encode(t))
```

**Difference.** Haskell instances are checked globally and coherent (one per
type); Kotlin instances are values you pass — coherence is a convention, so
two Codec objects for one type can disagree. The law lives in review and
tests.

**Trap.** The fake instance: an object implementing the interface but breaking
its law (a codec whose decode(encode(x)) != x) — the type checks, the law
doesn't. Every instance carries a law test.

**Gap.** No implicit resolution (no `given`/contextual dispatch in this
codebase); explicit passing is the fleet's shape.

## `functor` — B11 (U17, rung 13)

**Equivalent.** The structure-preserving map: `fa.map(f)` answers the same
shape with every element transformed. kap carries the laws EXECUTABLE
(`~/Projects/kap/LAWS.md`): Functor Identity `fa.map { it } == fa`, Functor
Composition `fa.map(f).map(g) == fa.map { g(f(it)) }`.

```kotlin
// The hand-rolled functor, laws test-pinned (the drill's exercise):
sealed interface Box<out T> { data class Full<T>(val t: T): Box<T>; data object Empty: Box<Nothing> }
fun <T, R> Box<T>.map(f: (T) -> R): Box<R> = when (this) {
    is Box.Full -> Box.Full(f(t)); is Box.Empty -> Box.Empty
}
```

**Difference.** Haskell's `fmap` is checked by the compiler against the
Functor class; Kotlin's `map` per type is by hand — the laws are tests, not
instances (kap's law tests are the executable reference for exactly this).

**Trap.** The shape-changing map: `map` that filters or drops inside is not a
functor — the two laws catch it (identity fails on dropping).

**Gap.** No unified `Functor<T>` interface across collections/Option/Either —
each type maps by its own signature.

## `applicative` — B12 (U17, rung 14): independent validations that accumulate every error, never the short-circuit

**Equivalent.** Independent computations combined — ALL the errors kept, not
just the first: kap's `with`/`zipV`/`traverseV` (LAWS.md: Applicative Identity
`Kap.of(id) with fa == fa`, homomorphism, interchange).

```kotlin
// Two independent validations, both errors accumulated (kap's zipV shape):
fun validate(name: String?, age: Int?): Either<List<String>, Pair<String, Int>> {
    val nameE = name?.let { Right(it) } ?: Left(listOf("name missing"))
    val ageE = if (age != null && age >= 0) Right(age) else Left(listOf("age invalid"))
    return nameE.zipV(ageE) { n, a -> n to a }   // the applicative combine
}
```

**Difference.** Haskell's applicative is a class between functor and monad,
and VALIDATED is applicative-ONLY by design (error accumulation is not a
monad); kap mirrors that ruling — the accumulator keeps every error.

**Trap.** Reaching for `andThen` (the monad) when the validations are
INDEPENDENT: the monad short-circuits on the first error and hides the rest —
the applicative is the tool when neither depends on the other.

**Gap.** No syntactic applicative style; the operators carry it.

## `monad` — B13 (U17, rung 15)

**Equivalent.** The dependent chain: `m.andThen { next }` — each step's shape
decided by the previous step's value. kap's LAWS.md pins the three:
Left Identity `Kap.of(a).andThen { f } == f(a)`, Right Identity
`m.andThen { Kap.of(it) } == m`, Associativity — the executable reference.

```kotlin
val answer = loadUser(id).andThen { user ->
    loadProfile(user).andThen { profile ->
        render(user, profile).map { Either.Right(it) }
    }
}
```

**Difference.** Haskell's do-notation is sugar over `>>=`; Kotlin's chain is
the same graph with `.andThen` — and when the chain reads like ceremony
(forwarding steps that just propagate), extract named functions returning
Either (the taxonomy's direct-style law).

**Trap.** The monad-for-everything habit: andThen chains where the steps are
INDEPENDENT are applicative work in monad clothing (B12's trap again, from
the other side).

**Gap.** No do-notation; deep chains flatten by naming steps.

Sources: kap's `~/Projects/kap/LAWS.md` (the executable laws: Functor,
Applicative, Monad — pinned by tests), `nushell-fp/mods/types.nu` (the
twin implementations in nushell), `fp-kb/notes/kap-abstractions.md` (the
mapping table).

## `foldable-traversable` — B15 (U18, rung 16)

**Equivalent.** The traversal is the fold's sibling with a TWIST: it walks
the shape running a fallible step, and answers the shape INSIDE the result —
`List<A>.traverse(f: (A) -> Either<E,B>): Either<E, List<B>>`. kap carries
it: `traverseV` (accumulating), `traverseSettled` (isolation law — siblings
run even when one fails).

```kotlin
// All-or-nothing: one bad row poisons the whole answer (B12's combine in a loop).
fun parseAll(wires: List<String>): Either<String, List<Kind>> =
    wires.fold(Right(emptyList())) { acc, wire ->
        acc.zipV(parse(wire)) { kinds, k -> kinds + k }
    }
```

**Difference.** Haskell separates Foldable (collapse: `length`, `sum`) from
Traversable (walk-with-effect); Kotlin's collections overload both roles on
one type — `fold` collapses, `map`+sequence traverses.

**Trap.** The fold-with-a-side-effect: a fold whose step writes is traversal
pretending to be collapse — the effect belongs at the edge, the fold stays
pure.

**Gap.** No Traverse class; every type traverses by its own signature.

## `laziness` — B16 (U18, rung 17): the three islands — lazy, by lazy, and the sequence generator

**Equivalent.** Kotlin is strict EVERYWHERE except three islands: `lazy {}`
(a deferred value, computed on first touch), `sequence {}`/`asSequence()`
(generators that produce on demand), and `by lazy` properties. Everything
else evaluates now.

```kotlin
// The island: the expensive value is a promise until first read.
val verdict by lazy { judge.evaluate(sample) }   // never built if never read

// The generator: an unbounded sequence consumed with take — it terminates.
val naturals = generateSequence(0) { it + 1 }.take(3).toList()
```

**Difference.** Haskell is lazy BY DEFAULT — every binding is a promise, and
`foldr` can end early on an infinite list; Kotlin is strict by default and
the islands must be built ON PURPOSE. The B09 gap (no early exit on lists)
is exactly this difference.

**Trap.** The accidental island: `lazy { sideEffect() }` DEFERS the effect
until first touch — a read that never happens is a guard that never runs
(the U8 silent-skip bug's cousin, in the value dimension).

**Gap.** No pervasive laziness; the islands are explicit and rare by design.

## `newtype` — B17 (U18, rung 18)

**Equivalent.** The zero-cost distinct type: `@JvmInline value class TurnId(val
v: String)` — a NEW type to the checker (two ids cannot swap), erased at the
JVM boundary (no allocation). The alias (`typealias`) is NOT this: an alias is
the SAME type wearing a nickname.

```kotlin
@JvmInline value class TurnId(val v: String)
@JvmInline value class ChatId(val v: String)
fun attach(chat: ChatId, turn: TurnId?)   // the checker refuses a swap
```

**Difference.** Haskell's `newtype` is a distinct type with zero runtime cost
and a different INSTANCE space; Kotlin's value class matches both promises —
with the caveats: ONE field, watch reflection/serialization erasure.

**Trap.** The typealias temptation: `typealias TurnId = String` documents
without protecting — the swap compiles. The protection starts at value class.

**Gap.** Not the stack: 2.5.0 ALLOWS `value class Outer(val inner: Inner)`
and flattens both layers to the ultimate underlying type. The real gaps are
the boundaries: boxing at nullable-primitive, generic, interface and array
positions; the public `box-impl` skips a private constructor's `init` for
Java/reflection; and the 2.5 `value object` (zero properties, one value) is
a nullary state, NOT a newtype — `value object Id : String` fails with
`value class cannot extend identity classes`. Full detail and receipts:
`value-classes.md`.

## `higher-kinded-types` — B18 (U18, rung 19)

**Equivalent.** Kotlin has NO higher-kinded types — you cannot abstract over
`Box<T>` the way Haskell abstracts over `f` in `Functor f`. The workaround is
the INSTANCE-PASSING pattern: the "class" is an object whose functions work
on the concrete shape, passed explicitly (B10's typeclass pattern operating on
constructors).

```kotlin
// The "Functor for Box", as an instance object (no F abstraction possible):
object BoxFunctor {
    fun <T, R> map(box: Box<T>, f: (T) -> R): Box<R> = /* ... */
}
```

**Difference.** Haskell writes `fmap :: Functor f => (a -> b) -> f a -> f b`
ONCE; Kotlin writes the abstraction as a family of instance objects, and the
generality costs an explicit parameter everywhere.

**Trap.** Simulating HKT with reflection or raw types (`Class<T>`-based
mappers) — the erasure eats you; the instance object is the honest shape.

**Gap.** REAL: the abstraction ceiling is the JVM's; the fleet's answer is
kap's concrete operators (map/with/andThen per shape) instead of a generic
framework.

## `parametricity` — B19 (U18, rung 20)

**Equivalent.** "Theorems for free" (Wadler): a signature's type parameters
LIMIT what the body can do — `fun <T> choose(flag: Boolean, a: T, b: T): T`
can only return `a` or `b` (T has no operations); the type IS a partial
proof. Kotlin's generics carry the same argument for the shapes that never
inspect `T`.

```kotlin
fun <T> pick(flag: Boolean, a: T, b: T): T = if (flag) a else b   // the ONLY honest body
// The moment the body needs `t.something()`, T is no longer parametric —
// it is constrained, and the constraint belongs in the signature.
```

**Difference.** Haskell's parametricity is a COMPILER guarantee (no `seq`, no
reflection in pure code); Kotlin's generics erase — `T` can be inspected via
`is`/reflection at runtime, so parametricity here is a DISCIPLINE the tests
and review keep, not a theorem the machine proves.

**Trap.** The leaking generic: a `fun <T> f(x: T)` whose body casts or
reflects — the signature promised blindness the body betrayed. The fix is
honesty: constrain `T` in the signature (`T : HasName`) or drop the
generality.

**Gap.** No parametricity checker; the fleet keeps it by signature review and
the laws.

Sources: kap's `traverseV`/`traverseSettled` (LAWS.md and the worker shapes),
`fp-kb/notes/defer-law-nu.md` (the laziness-islands law, nushell side),
Wadler's *Theorems for free!* (parametricity's source), kotlinlang.org
(value classes, sequences).

## `semigroup-monoid` — B14 (U19, rung 21)

**Equivalent.** No typeclasses, so the Monoid is the interface encoding —
`empty` + `combine` as a named contract, and one fold serves every case:

```kotlin
interface Monoid<A> { val empty: A; fun combine(a: A, b: A): A }
object SumInt : Monoid<Int> {
    override val empty: Int = 0
    override fun combine(a: Int, b: Int): Int = a + b
}
fun <A, B> foldMap(xs: List<A>, m: Monoid<B>, f: (A) -> B): B =
    xs.fold(m.empty) { acc, x -> m.combine(acc, f(x)) }
```

Verified live: `foldMap(1..5, SumInt) = 15`; identity both sides
(`combine(empty, x) == x && combine(x, empty) == x`). kap has no Monoid —
the do-not-reinvent rule reads it as: plain folds where one combine
suffices, the interface when several combiners must coexist.

**Difference.** Haskell has the two classes plus `Sum`/`Product` newtypes
that give numbers their two monoids; Kotlin's numbers carry one combine
(`+`), so the duality needs wrapper types — and the laws have no compiler
check: they live as property tests (rung 22).

**Trap.** The name suggests appending, but the operation is ANY associative
combine with an honest identity — and `-` is associative? no: only
associativity + identity admits a monoid; a fold hard-wired to `+` hides
the choice.

**Gap.** No Sum/Product dual monoids in the stdlib; no law checker — the
laws run as tests, nothing more.

Sources: the Canon (`semigroup-monoid`), `nushell-fp/mods/algebra.nu` (the
twin dictionary encoding), `fp-kb/notes/kap-abstractions.md` (no Monoid row
— do-not-reinvent), LYAH § Monoids.

## `laws-as-properties` — B22 (U19, rung 22)

**Equivalent.** A law is a Bool-valued function over GENERATED cases —
evidence, never a proof. Kotlin has no QuickCheck; the fleet encodes it:

```kotlin
fun cases(seed: Long, n: Int): List<Int> =
    generateSequence(seed) { it * 6364136223846793005L + 1442695040912235417L }
        .drop(1).take(n).map { (it ushr 33).toInt() }.toList()

val holds = cases(42L, 100).all { x ->
    SumInt.combine(SumInt.empty, x) == x && SumInt.combine(x, SumInt.empty) == x
}
```

Verified live: 100 generated cases hold; and the evil instance — it
typechecks and violates identity — is caught by the property, NOT the
compiler: `evilFmap(listOf(1)) { it }` is `[1, 1]`, not `[1]`. kap's own
laws (LAWS.md) are green exactly this way (Kotest property tests), and
kap-kotest ships them as parameterised suites:
`backpressureLaws(producer, items).verify()`.

**Difference.** QuickCheck generates from the types and shrinks; the
Kotlin hand-rolled form generates deterministically from a seed (replay on
failure) and shrinks by hand. kap-kotest covers the concurrency families.

**Trap.** Testing a law only on hand-picked values has not tested it; and
laws between functions run POINTWISE at generated arguments — never by
comparing functions.

**Gap.** No shrinking in the hand-rolled form; no single `quickCheck`
command — the suites are the closest.

Sources: the Canon (`laws-as-properties`), kap LAWS.md § kap-kotest,
`fp-kb/notes/pbt-metamorphic-recipe.md` (the recipe; nushell's prop.nu is
its harness), Typeclassopedia's evil instance.

## `free-monad-tagless-final` — B23 (U19, rung 23)

**Equivalent.** The program as a VALUE: a sealed instruction tree that no
interpreter has run, the meaning arriving as a fold — and the tagless
form: the operations as an interface, each instance its own interpreter.

```kotlin
sealed interface Program
data class Say(val msg: String) : Program
data class Then(val first: Program, val next: Program) : Program
data object Done : Program

fun logInterp(p: Program): List<String> = when (p) {
    is Say -> listOf(p.msg)
    is Then -> logInterp(p.first) + logInterp(p.next)
    Done -> emptyList()
}

interface ConsoleAlg<T> { fun say(m: String): T; fun end(): T }
```

Verified live: one script, two interpreters — `logInterp` gives
`[hi, bye]`, a loud `ConsoleAlg<String>` gives `[HI][BYE]`; nothing ran
until an interpreter walked the value.

**Difference.** Haskell has `Free f` with its three monad laws; Kotlin has
no HKT, so no true `Free f` — the sealed tree + fold IS the free shape,
and the interface IS tagless final.

**Trap.** Reading the word monad as effect: what is built is a pure
DESCRIPTION; the effect belongs to the interpreter — and no IO may hide in
the instruction constructors, or the description stops being a value.

**Gap.** No Free machinery in kap (checked: no Monoid, no Free) — the
fleet encodes programs-as-values with sealed ADTs; the tagless-final
precedent is kap-kotest: an interface whose instances are the interpreters
a law suite runs over.

Sources: the Canon (`free-monad-tagless-final`), wiwinwlh § Free Monads
and § Finally Tagless, `fp-kb/notes/kap-abstractions.md`, kap LAWS.md
§ kap-kotest.

## `streaming-backpressure` — B24 (U19, rung 24)

**Equivalent.** Bounded memory with a NAMED policy: kap-stream's
`Backpressure` ADT (Suspend · Buffer(n) · Conflate · DropOldest(n) ·
DropLatest(n)) names the victim class at every stage, and the laws are
mechanical — exact strategies never drop, lossy strategies drop only what
they say, survivors preserve upstream order:

```kotlin
fun <A> dropOldestOffer(q: List<A>, cap: Int, x: A): List<A> =
    (if (q.size == cap) q.drop(1) else q) + listOf(x)
fun <A> dropLatestOffer(q: List<A>, cap: Int, x: A): List<A> =
    if (q.size == cap) q else q + listOf(x)
```

Verified live: cap 2 fed `1,2,3` — `DropOldest` keeps `[2, 3]`,
`DropLatest` keeps `[1, 2]`: the victims differ exactly as the names say,
order preserved among survivors. The same laws as code in the fleet:
`backpressureLaws(producer, items).verify()`.

**Difference.** pipes/conduit compose await/yield protocols; Kotlin's Flow
speaks `buffer(capacity, onBufferOverflow)` with
`BufferOverflow.SUSPEND/DROP_OLDEST/DROP_LATEST`; kap's move is making the
strategy a VALUE at the stage where it applies — named, not global.

**Trap.** Streaming is not lazy IO: laziness ties effect order to
evaluation order (wiwinwlh's degenerate case); and the UNNAMED buffer —
the global one that silently drops or grows without bound — is the
anti-pattern the ADT exists to kill.

**Gap.** No await/yield composition in the stdlib; nushell has no
named-strategy channel at all — the discipline there is bounded jobs +
mandatory deadlines (rung 24's nushell row).

Sources: kap LAWS.md § KapStream laws and § kap-kotest
(`backpressureLaws`), the Canon (`streaming-backpressure`), wiwinwlh
§ Streaming.

## `denotational-design` — B25 (U19, rung 25)

**Equivalent.** The method in Kotlin: the denotation sentence first, the
equations next, the implementation derived last. The fleet's citable
example: kap's `Validated` — its denotation (accumulate ALL errors) forces
applicative-NOT-monad, because a bind would short-circuit and kill the
accumulation:

```kotlin
sealed interface Validated<out E, out A>
data class Valid<out A>(val value: A) : Validated<Nothing, A>
data class Invalid<out E>(val errors: List<E>) : Validated<E, Nothing>

infix fun <E, A, B> Validated<E, A>.zipV(other: Validated<E, B>): Validated<E, Pair<A, B>>
```

Verified live: `invalid("name") zipV invalid("age")` is
`Invalid(errors=[name, age])` — BOTH errors ride; the monad's first
failure would have kept one. The denotation chose the abstraction.

**Difference.** Haskell's denotations yield free theorems; Kotlin's are
stated contracts kept by property tests (rung 22) and the map rows — the
Canon's own rule: every note opens with one Denotes sentence, and a law
may be written only if it is green.

**Trap.** Implementing first and naming the meaning afterwards — the evil
instance is the smallest example (it typechecks, it fails identity). And
patching the code when a law fails: step 4 of the method redesigns the
denotation, never the patch.

**Gap.** No denotation checker anywhere — the method lives as the
design-guard hook (the ladder) and in these rows.

Sources: the Canon (`denotational-design`), `fp-kb/notes/denotational-ladder.md`
(the method, Conal Elliott's form), `fp-kb/notes/kap-abstractions.md` (the
Validated decision), Typeclassopedia's evil instance.
