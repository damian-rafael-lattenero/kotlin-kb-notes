# Value classes — newtypes, boxing and the 2.5 full-value frontier

`[verified 2.5.0 · 9/12/2026]` Every claim below was compiled and executed with Kotlin 2.5.0 on Amazon Corretto 25; bytecode was checked with `javap`. The probe list and exact outputs are in "Verification receipts", and the sources are at the end. This note is the deep home for the topic: `canon-map.md` (newtype row), `modern-language-features.md` and `no-opaque-types-kotlin.md` keep the short rule and link here.

## The one distinction

A `typealias` is a nickname for the SAME type: `typealias Cents = Long` accepts a `Long` anywhere, and a `Long` accepts a `Cents`. A value class is a NEW nominal type: the checker refuses the swap, while the JVM still carries the underlying value. That single difference decides when to reach for each tool.

| Need | Tool | New nominal type? | Runtime shape | Generated |
|---|---|---|---|---|
| Readable alias for an existing type | `typealias Cents = Long` | no | the underlying type | nothing |
| New type over one value, swap must fail | `@JvmInline value class Cents(val v: Long)` | yes | underlying at direct sites, wrapper at boundaries | `equals`/`hashCode`/`toString`; no `copy`, no `componentN` |
| A structural record with identity | `data class Money(val amount: Cents, val currency: CurrencyCode)` | yes | one object | `equals`/`hashCode`/`toString`/`copy`/`componentN` |
| One of several shapes | `sealed interface Payment` + `data class` arms | yes | one object per arm | exhaustive `when` |
| A closed vocabulary | `enum class Kind` | yes | constants | `entries`, `valueOf` |
| A payload-free singleton with identity | `data object Empty` | yes | one singleton | structural `equals`/`toString`; `===` allowed |
| A payload-free singleton without identity (2.5 Alpha) | `value object Empty` | yes | one value; representation flexible | structural `equals`/`toString`; `===` forbidden |

The Haskell reading: an inline value class is the newtype; a `data class` is the product; a `sealed interface` is the sum; `data object`/`value object` are the unit cases with and without identity.

## Inline value classes — the stable rules

```kotlin
@JvmInline
value class Id(val value: String)

@JvmInline
value class Email private constructor(val raw: String) {
    init { require(raw.contains("@")) { "email must contain @" } }
    companion object {
        fun parse(text: String): Result<Email> =
            if (text.contains("@")) Result.success(Email(text))
            else Result.failure(IllegalArgumentException("email must contain @"))
    }
}
```

- **Exactly one stored primary property.** It must be a `val`; additional properties need custom getters and cannot have backing fields (`lateinit` and delegated properties are out).
- **`init` and secondary constructors are allowed.** The `require` runs on every Kotlin construction: `Email.parse("bad")` is a failed `Result`; constructing `Email("bad")` throws `IllegalArgumentException`. A `private constructor` plus a companion `parse` puts the check in one place.
- **Interfaces: yes. Classes: no.** A value class may implement interfaces and delegate to them; it cannot extend another class and is always `final`. `value object Id : String` is NOT a newtype and fails with all three diagnostics: `this type is final, so it cannot be extended`, `this type has a constructor, so it must be initialized here`, and `value class cannot extend identity classes`.
- **No `copy`, no `componentN`.** `id.copy()` and `point.component1()` are unresolved references; use the constructor or a named helper. Destructuring of value-class expressions is name-based: `val (x, y) = point` reads the property names, not positions.
- **`===` is prohibited.** `a === b` on two `Id` values is a compile error: `identity equality for arguments of types 'Id' and 'Id' is prohibited`. Use `==`; `equals` is structural.
- **Stacking is allowed and flattens.** `@JvmInline value class Outer(val inner: Inner)` compiles; `javap` shows `Outer` storing the ultimate `String` and `box-impl(String)`. The SOURCE keeps both nominal layers; the JVM erases all of them. The older "value classes cannot stack" claim is wrong for 2.5.0.
- **Generics erase to the bound.** `value class Box<T>(val value: T)` compiles; `Box<Id>` uses `Object` (`boxed-icovrag(Object)`), and `UserId<String>` compiles to a method taking `Any?`. Generic use always boxes.
- **Function types are nominal.** `fun text(id: Id): Int` has type `(Id) -> Int`; it cannot be passed to `caller(f: (String) -> Int)`, even though the JVM signature is `String`: the compiler reports `inapplicable candidate(s): fun text(id: Id): Int`. Pass `::text` only where `(Id) -> Int` is expected, or adapt explicitly with `caller { text(Id(it)) }`; the adapter lambda is where boxing happens. `val exact: (Id) -> Int = ::text` compiles.
- **The inline marker.** In 2.5.0 an inline value class needs `@JvmInline` on the JVM; `inline value class` also compiles and emits the identical bytecode. In `commonMain`, `@JvmInline` is not a default import: add `import kotlin.jvm.JvmInline`, or use `inline value class`. The `inline` form compiled `kap-stream`'s `SlotCount` on all eight targets (JVM, JS, wasmJs, linuxX64, macosArm64, iosArm64, iosX64, iosSimulatorArm64) under 2.5.0. A plain `value class Id(val value: String)` without either fails with `value classes without '@JvmInline' annotation are not yet supported` unless `-Xfull-value-classes` is on, in which case it becomes a full value class (boxed). Kotlin 2.5.20 makes `inline` the cross-platform spelling and requires `inline` or `@JvmInline` everywhere.

## The JVM reality

### Erasure and mangling

Direct calls use the underlying value, so two Kotlin overloads that differ only by a value-class parameter would collide. The compiler mangles the function name with a hash:

```text
fun userId(id: Id): String        ->  userId-JPrRY24(java.lang.String)
fun countOrNull(value: Count?): Int ->  countOrNull-I7lirqs(probe.Count)   // Int-backed, boxed
fun ids(list: List<Id>): String   ->  ids(java.util.List<probe.Id>)         // elements boxed
fun array(ids: Array<Id>): String ->  array(probe.Id[])                     // elements boxed
```

The suffix is produced per declaration and compilation; do not hardcode it. The same `fun userId(id: Id)` compiled as `userId-tmnojjU` in one file and `userId-JPrRY24` in another. The mangling is also why `fun render(id: Id)` and `fun render(raw: String)` coexist: their JVM names differ.

### Where boxing happens

| Position | Representation | Receipt |
|---|---|---|
| Direct parameter or return | underlying type | `userId-JPrRY24(String)` |
| Nullable, reference underlying (`Id?`) | underlying type; `null` is representable | `nullableId-ww8PL4A(String)` |
| Nullable, primitive underlying (`Count?`) | boxed wrapper | `countOrNull-I7lirqs(probe.Count)` |
| Generic (`List<Id>`, `Box<Id>`) | boxed | `List<probe.Id>`, `boxed-icovrag(Object)` |
| Interface upcast (`NamedId` as `Named`) | boxed | Kotlin docs: "boxed: used as type I" |
| Array (`Array<Id>`) | boxed elements | `array(probe.Id[])` |

The rule of thumb is the official one: value classes are boxed whenever they are used as another type. Direct use stays allocation-free; the boundaries pay.

### Type checks

`a: Id` against `b: String` is a compile error in either direction: `a is String` and `b is Id` both report `check for instance is always 'false'`. Through `Any`, boxing makes the distinction observable: after `val anyA: Any = a`, `anyA is Id` is true and `String::class.isInstance(anyA)` is false; a raw `String` is never `Id`. Do not rely on any of this: the TOP LAW forbids runtime type inspection (`is`, `as`, `::class`, `isInstance`) and routes dispatch through the ADT.

| Expression (statically typed) | Verdict |
|---|---|
| `a is Id` | compiles; warning `check for instance is always 'true'`; runs `true` |
| `a is String` | error: `check for instance is always 'false'` |
| `b is String` | compiles; warning `check for instance is always 'true'`; runs `true` |
| `b is Id` | error: `check for instance is always 'false'` |
| `a !is String` / `b !is Id` | error: `check for instance is always 'true'` |

The call site is just as strict: `fun check(a: Id, b: String)` accepts `check(Id("x"), "x")` only. `check("x", "x")` fails with `Argument type mismatch: actual type is 'String', but 'Id' was expected`; `check(Id("x"), Id("x"))` fails on the second argument; `check("x", Id("x"))` fails on both. There is no implicit conversion from the underlying type to the value class, and no conversion from the value class back without `.value`. When the function is named `check`, the diagnostic also lists the stdlib `check(Boolean, () -> Any)` candidate.

### Java interop

- **Mangled names are not callable from Java source.** `CoreKt.userId("raw")` fails with `cannot find symbol: method userId(String)`.
- **Reflection can reach them.** A Java caller that discovers `userId-<hash>(String)` invokes it successfully; `Id.box-impl(String)` and `Id.unbox-impl()` are public and also reachable reflectively.
- **`@JvmName` unmangles.** `@JvmName("renderRaw") fun renderNamed(id: Id)` compiles to `renderRaw(String)`, callable from Java. If the chosen name collides with another function's JVM signature, the compiler reports a platform declaration clash.
- **`@JvmExposeBoxed` (2.2+, `ExperimentalStdlibApi` opt-in) adds boxed wrappers.** On a class it adds a public boxed constructor; on a function it emits both the mangled method and an unmangled `handle(probe.Handle)` wrapper. A `private constructor` stays private, and no public constructor is generated for it.
- **The private-constructor guarantee is Kotlin-source only.** `javap -c` shows the `require` inside the private `constructor-impl`; the public `box-impl` calls the private constructor DIRECTLY and skips that check. A Java caller reaching `Email.box-impl("not-an-email")` reflectively gets an invalid `Email` (`accepted-invalid` in the probe). Kotlin construction and kotlinx.serialization DO pass through `constructor-impl` and reject it. Never treat a value class as a security boundary against Java or reflection.

### Reflection and serialization

- `Id::class.isValue` is `true`; `Id::class.java.name` is `probe.Id`. `isValue` needs `kotlin-reflect` on the runtime classpath (the compiler warns otherwise).
- `@Serializable @JvmInline value class UserId(val value: Long)` serializes as the BARE underlying value: a `User` with `id: UserId(7)` becomes `{"id":7,"name":"damian"}`, and a top-level `UserId(7)` becomes `7`. The serialization compiler plugin is required.
- Deserialization runs the `init` validation: feeding `"not-an-email"` to a private-constructor `Email` fails with `JsonDecodingException: ... 'email must contain @'`.
- Generic and polymorphic positions still box (kotlinx.serialization docs); custom serializers for value classes should use `encodeInline`/`decodeInline` instead of the generic element APIs, or the representation depends on whether boxing happened.

## Full value classes — Kotlin 2.5.0 Alpha

The 2.5.0 release adds multi-field value classes behind an experimental flag. They are **Alpha**: breaking changes are expected, and no repo in this fleet enables them.

```kotlin
// build.gradle.kts: freeCompilerArgs.add("-Xfull-value-classes")
value class Complex(val real: Double, val imaginary: Double)

sealed interface UserResponse
value class UserFound(val user: User) : UserResponse
value object UserUnknown : UserResponse
```

- **Rules.** One or more primary `val` properties; no backing fields outside them; `equals`/`hashCode`/`toString` generated; no `copy`/`componentN`; name-based destructuring works (`val (x, y) = point`). Abstract and sealed value classes are allowed and may enforce invariants in `init`; a value class may extend an abstract value class or interfaces, never an identity class. `open` is prohibited.
- **Value objects are nullary states, not wrappers.** `value object UserUnknown : UserResponse` has zero properties, is a unit type with exactly one value, and its `===` is forbidden. It compiles to a singleton `INSTANCE` in 2.5.0, but the language allows any identity-free representation. `value object Id : String` is not a newtype and does not compile. Use it for `UserUnknown`, `Loading`, `Closed`; use `value class Id(val value: String)` for a wrapper.
- **Representation.** Full value classes are NOT inlined: `javap` shows a regular final class with fields, a public constructor, and structural `equals`/`hashCode`/`toString`. Valhalla compilation is a separate opt-in: `-Xvalhalla-value-classes` requires JVM target 28 or later and `-Xjvm-enable-preview`; on Corretto 25 the compiler refuses with exactly that message.
- **Migration path.** 2.5.20 adds the `inline` keyword across platforms and compiler diagnostics for `@WillBecomeValue` (the annotation exists in 2.5.0 behind `kotlin.ExperimentalValueClassesApi`; without the opt-in its use is a compile error, and 2.5.0 emits no migration warnings yet). 2.6.0 is planned to add copy vars. `-Xstrict-equality-for-structural-classes` is the related opt-in that flags `==` between different structural types.
- **Decision for this fleet: do not enable.** The stable tools are `@JvmInline value class` plus sealed interfaces. Revisit when full value classes leave Alpha.

## When to wrap, and when not

Wrap a value when the reader must know its role from the signature alone, or when swapping two same-typed values must be a compile error:

```kotlin
fun transfer(from: AccountId, to: AccountId, amount: Cents)   // three roles, three types
@JvmInline value class Email private constructor(val raw: String) {
    companion object { fun parse(s: String): Either<BadEmail, Email> = ... }
}
```

- **Alias instead** when readability is the only need and a swap is harmless: collection bookkeeping, local names, a unit suffix.
- **A `data class` instead** when the value is a structure with identity (it is compared, copied, stored, and its components are destructured positionally).
- **A `sealed interface` instead** when the value is one of several shapes; never a `String` tag or `Any` with casts.
- **An `enum class` instead** when the vocabulary is closed and payload-free; parse wires with a total function, never `enumValueOf`.
- **Do not wrap generic infrastructure.** A traverse, a zip, a fusion keeps its type parameters: the element type IS the design.
- **Do not wrap every local.** The law applies to roles in public signatures and domain values crossing boundaries, not to loop counters and temporary strings.
- **Do not stack wrappers as a design crutch.** Stacking compiles and flattens, but the outer type is the only new nominal layer at the JVM; if the inner wrapper already states the role, stop.
- **One smart-constructor home.** The check lives in the `init`/`parse`; callers cannot build the invalid state from Kotlin. Remember the JVM `box-impl` caveat above.
- **Naming**: name what the value DENOTES, never the representation or a `...Type` suffix. `AccountId`, `Cents`, `Email`, not `StringType`, `IdWrapper`, `ValueObject`.

## Verification receipts

Compiler invocation (the same shape for every case; `libs/*` contains the 2.5.0 compiler and stdlib):

```text
java -cp '/tmp/kvc/libs/*' org.jetbrains.kotlin.cli.jvm.K2JVMCompiler \
  [-Xfull-value-classes] -no-stdlib -classpath <stdlib> -d <out> <probe>.kt
```

| Probe | Verdict |
|---|---|
| `Core.kt` (`Id`, private-`Email`, interface `NamedId`, generic `Box`, boxing call sites) | compiles; runs `eq=true`, `isValue=true`, `java=probe.Id`, `parse-ok=true`, `parse-bad=true`, `named=n`, `nullable=null`, `list=a, a`, `array=a`, `box=a` |
| `Identity.kt` (`a === b`) | fails: `identity equality for arguments of types 'Id' and 'Id' is prohibited` |
| `Copy.kt` (`a.copy()`) | fails: `unresolved reference 'copy'` |
| `SignatureClash.kt` (`render(Id)` + `render(String)`) | compiles; mangling keeps the JVM signatures apart |
| `JvmNameProbe.kt` | compiles; `javap` shows `renderRaw(String)` |
| `JvmNameClash.kt` (forced same JVM name) | fails: `platform declaration clash` |
| `FullValue.kt` (multi-field, `value object`, abstract value class) `-Xfull-value-classes` | compiles; runs `point=1.0,2.0`, `describe=unknown`, `interval=1` |
| `MultiNoFlag.kt` (multi-field, no flag) | fails: feature `full value classes` is experimental; add `-Xfull-value-classes` |
| `ValueObjectString.kt` (`value object Id : String`) | fails: final type; constructor; `value class cannot extend identity classes` |
| `ValueObjectEq.kt` (`Unknown === Unknown`) | fails: identity equality prohibited |
| `InlineKeyword.kt` (`inline value class`) | compiles; bytecode identical to `@JvmInline` |
| `PlainOne.kt` (`value class` without marker) | fails: `value classes without '@JvmInline' annotation are not yet supported` |
| `PlainOne.kt` + `-Xfull-value-classes` | compiles as a boxed full value class: public constructor, field, no `box-impl` |
| `kap-stream` multi-target build (`inline value class SlotCount`) | compiles on JVM, JS, wasmJs, linuxX64, macosArm64, iosArm64, iosX64, iosSimulatorArm64 |
| `Stack.kt` (`Outer(val inner: Inner)`) | compiles; `javap` flattens both layers to `String` |
| `WillBecomeValue.kt` | fails: needs `@OptIn(kotlin.ExperimentalValueClassesApi::class)` |
| `WillOptIn.kt` (with the opt-in) | compiles; runs `User(name=damian)` |
| `Valhalla.kt` (`-Xvalhalla-value-classes` on JDK 25) | fails: requires JVM target 28 and `-Xjvm-enable-preview` |
| `Ser.kt` (`@Serializable` value class) | compiles and runs: `{"id":7,"name":"damian"}` and `7` |
| `SerInvalid.kt` (invalid deserialization) | runs: `rejected=JsonDecodingException: ... 'email must contain @'` |
| `DestructurePos.kt` / `DestructureNamed.kt` | both compile and run `1.0,2.0` |
| `NullableInt.kt` | compiles; `javap` boxes a nullable Int-backed value class |
| `FunctionType.kt` (`caller(::text)`) | fails: `inapplicable candidate(s): fun text(id: Id): Int` |
| `FunctionTypeOk.kt` (`(Id) -> Int` + lambda adapter) | compiles and runs `3`, `3`, `3` |
| `TypeCheckStatic.kt` / `TypeCheckReverse.kt` | fail: `check for instance is always 'false'` |
| `SameBoth.kt` (`a is Id`, `b is String`) | compiles with always-true warnings; runs `sameId=true`, `sameString=true` |
| `NegIdString.kt` / `NegStringId.kt` (`!is` cross-checks) | fail: `check for instance is always 'true'` |
| `CallMismatch.kt` (`check("x","x")`, `check(Id,Id)`, `check("x",Id)`) | fail: `Argument type mismatch` in every wrong position; no implicit conversion |
| `TypeCheckRuntime.kt` (checks through `Any`) | runs: `anyA is Id=true`, `anyA is String=false`, `anyB is Id=false`, `anyB is String=true`, `Id::isInstance(anyA)=true`, `Id::isInstance(anyB)=false`, `String::isInstance(anyA)=false`, `a::class==b::class=false` |
| `ValueObjectId.kt` | compiles; runs `Unknown`; `javap` shows `INSTANCE` |
| `DataObjectEq.kt` | compiles; runs `true` (`===` allowed on `data object`) |
| `ExposeBoxed.kt` | compiles; `javap` adds a public boxed constructor and an unmangled wrapper |
| `ExposeBoxedPrivate.kt` (private constructor) | compiles; `javap` keeps the constructor private, no public one is generated |
| `JavaDirect.java` | fails: `cannot find symbol: method userId(String)` |
| `JavaReflect.java` | runs: `mangled=userId-JPrRY24`, `reflective=raw`, `unboxed=boxed` |
| `JavaBox.java` (invalid value through `box-impl`) | runs: `accepted-invalid` (the private-constructor check is bypassed) |

## Sources

- [What's new in Kotlin 2.5.0](https://kotlinlang.org/docs/whatsnew25.html) — release 2/12/2026, full value classes, value objects, abstract value classes, companion blocks, strict equality.
- [Value classes in Kotlin 2.5.0 and beyond](https://blog.jetbrains.com/kotlin/2026/12/value-classes-in-kotlin-2-5-0-and-beyond/) — Alpha status, Valhalla flags and JDK 28, 2.5.20 `inline`/`@WillBecomeValue`, 2.6 copy vars.
- [Inline value classes](https://kotlinlang.org/docs/inline-classes.html) — members, inheritance, representation, boxing rule, mangling, `@JvmName`, alias-vs-inline-class.
- [KEEP-0454 — Multi-Field Value Classes](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md) — MFVC rules, inheritance, abstract value classes, value objects, `===`, representation.
- [KEEP-0470 — @WillBecomeValue](https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0470-will-become-value.md) — annotation, opt-in, 2.5.20 diagnostics.
- [kotlinx.serialization — value classes](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/value-classes.md) — bare-underlying serialization, `encodeInline`.
- [JvmExposeBoxed](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.jvm/-jvm-expose-boxed/) — boxed wrappers for Java (2.2+).
