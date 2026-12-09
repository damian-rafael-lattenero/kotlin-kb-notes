# Kotlin-KB — curated best-practice notes for the owner's Kotlin work

The Kotlin twin of `nushell-kb/notes`: a small, dense, verified corpus the
brain indexes so every agent session consults it BEFORE writing Kotlin
(the `rag_query` law). Sources of truth:

- kotlinlang.org official docs and release notes (2.2 → 2.5.0,
  kotlinlang.org also publishes LLM-friendly `_llms/*.txt` mirrors)
- the owner's own stack laws: kap (LAWS.md, the executable reference) and
  `fp-kb/notes/` (denotational design, the questionnaires) — this KB does
  NOT duplicate those; it links them
- web research (JetBrains announcements, the Kotlin YouTube channel,
  release posts), each claim tagged with its source and date

Maintenance law (mirrors nushell-kb's): a NEW boundary case gets verified
against the real compiler/API before it lands here, tagged
`[verified <version>]` when executed live; commit+push after each note;
reindex the brain afterwards.

## Notes

- `releases-and-features.md` — the 2.2 → 2.5-EAP timeline: what stabilized,
  what arrived, what to adopt NOW
- `modern-language-features.md` — guard conditions, context parameters,
  explicit backing fields, pattern-matching reality in Kotlin, sealed
  hierarchies, value classes
- `value-classes.md` — the deep newtype/runtime note: alias vs value class,
  boxing and mangling, Java interop and the private-constructor caveat,
  serialization, and the 2.5 full-value/value-object frontier
- `coroutines-structured-concurrency.md` — the cancellation/CE laws and
  the kap mapping (the companion to fp-kb's questionnaire)
- `idioms-and-pitfalls.md` — nullability, scope functions, runCatching,
  JVM interop, detekt-friendly shapes
