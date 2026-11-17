# No opaque types in Kotlin — aliases, records and sealed choices

Owner law (2026-11-17): a signature must read as the domain. Kotlin makes the
fixes cheap and obvious:

**Scalar roles → typealias.** `typealias ClientId = Int`,
`typealias Cents = Long`, `typealias ClientName = String`,
`typealias Uri = String`. The compiler still sees the primitive; the reader
sees the meaning, and the doc/parameter name never needs to explain the unit.
Prefer a `value class` (inline class) when you also want compile-time
separation: `@JvmInline value class ClientId(val value: Int)` — two ids can no
longer be swapped by accident.

**Nested collections → data classes.** `List<List<Map<Int, String>>>` is
unreadable and unmaintainable; every extra level of nesting is an unnamed
field. Write the shape once:

```kotlin
data class Cars(val clientsForIds: ClientsForIds)
data class ClientsForIds(val clients: List<ClientId>, val name: ClientName)
```

Now `cars.clientsForIds.clients` reads as a sentence, destructuring works, and
the constructor names every position that used to be implicit.

**Choices → sealed interfaces.** "A value that is one of these shapes" is
`sealed interface` with `data class` arms; never a `String` tag or `Any` with
casts. `when` over the sealed type is exhaustive — the compiler enforces the
cases the doc used to promise.

**Parallel lists and positional pairs → records.** `Pair<List<Int>, List<String>>`
almost always means a `data class` with two named lists, or a `List<Row>` where
`Row` names both fields.

**Bare types in public APIs are a smell.** A public `fun rate(x: String, y: Int)`
where `y` is a currency's minor unit is a bug waiting for a caller; name it
`fun rate(currency: CurrencyCode, amount: Cents)`. Keep generics for genuine
infrastructure (traverse, zip, RRF legs) where the element type IS the design.

**Where to declare the alias (Kotlin 2.2+):** nested type aliases are official
— declare the alias INSIDE the class/object when only that declaration uses it
(closer to the code, less package clutter); keep it top-level when several
files in the package share it. And the readability law that travels with it:
**never write a fully-qualified name inline** (`dev.x.channel.QuestionAnswers(...)`
is unreadable) — `import` the type and use the bare name, unless a genuine
name clash leaves no alternative.
