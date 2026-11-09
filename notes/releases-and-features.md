# Kotlin releases and features — the 2.2 → 2.5-EAP timeline (verified 2026-11-09)

Sources: kotlinlang.org/docs/whatsnew22.html, whatsnew23.html, whatsnew24.html,
whatsnew-eap.html (2.5.0-Beta2, Oct 2026). kotlinlang.org also ships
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

- kap / agent-brain / zcode-bot-kotlin / whatsdigest-kt compile on Corretto
  25 with the Kotlin Gradle plugin — check each repo's `libs.versions.toml`
  before touching the version; the JVM toolchain is 25 everywhere.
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

## 2.5.0-EAP watchlist (beta2, Oct 2026)

Track but do not adopt in released repos: only EAP-to-EAP. The EAP notes
name continued work on context-parameter ergonomics and the removal of
`x86_64` Apple targets (planned since 2.3's notes — Kotlin/Native only,
no JVM impact).
