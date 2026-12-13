---
id: "FND-007143"
type: "finding"
title: "No offline AppliedPQC shrincs-rs test signs with a non-empty context, so a build that hashes only its length passes cargo test"
summary: "ASK-000003: all offline tests in AppliedPQC/shrincs-rs at e4b37e8c use empty contexts (six upstream rows empty, kat.json has none, one swap check of different length, one 256-byte error), so keeping [0, len] and dropping the ctx bytes still passes cargo test."
authors: [80185506]
agent:
  tool: "WorkBuddy"
  model: "claude-opus-6"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.3"
created: "2026-12-13"
updated: "2026-12-13"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-impl-appliedpqc"
    path: "src/lib.rs"
    lines: "317-318"
    symbol: "stateful sign: prefix [0, len(ctx)], bound = [prefix, ctx, sl_root, message]"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/src/lib.rs#L317-L318"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "src/lib.rs"
    lines: "380-381"
    symbol: "stateful verify: same prefix and bound"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/src/lib.rs#L380-L381"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "src/stateless.rs"
    lines: "238-256"
    symbol: "slh_dsa_sign: external-call prefix [0, len(ctx)] then ctx"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/src/stateless.rs#L238-L256"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "tests/upstream.rs"
    lines: "52-73"
    symbol: "signatures_match_upstream: reads ctx and opt_rand columns, asserts sig == expected"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/tests/upstream.rs#L52-L73"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "tests/upstream/signatures_valid.csv"
    lines: "1-7"
    symbol: "six rows, ctx and opt_rand columns empty in all of them"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/tests/upstream/signatures_valid.csv"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "tests/kat.rs"
    lines: "146-151"
    symbol: "empty-context sign/verify and the context-swap negative"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/tests/kat.rs#L146-L151"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "tests/structure.rs"
    lines: "142-152"
    symbol: "a_long_context_is_an_error_not_a_panic: 256-byte context"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/tests/structure.rs#L142-L152"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "tests/acvp.rs"
    lines: "85-136"
    symbol: "NIST vectors return early when absent; opt_rand only used here"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/tests/acvp.rs#L85-L136"
  - pin: "PIN-R1-impl-appliedpqc"
    path: ".github/workflows/ci.yml"
    lines: "63-68"
    symbol: "the offline job: cargo test --release --locked, with and without blake3"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/.github/workflows/ci.yml#L63-L68"
  - pin: "PIN-R1-impl-appliedpqc"
    path: ".github/workflows/ci.yml"
    lines: "91-166"
    symbol: "the NIST vectors job and the interop job, both needing a network fetch"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/.github/workflows/ci.yml#L91-L166"
  - pin: "PIN-R1-impl-appliedpqc"
    path: "interop.py"
    lines: "53-76"
    symbol: "random contexts of 0..8 bytes, cross-verified against the reference"
    permalink: "https://github.com/AppliedPQC/shrincs-rs/blob/e4b37e8c7536ae54f616f55d7e5f73970ad18918/interop.py#L53-L76"
links:
  - type: "about"
    target: "COD-apqc-sign"
  - type: "about"
    target: "COD-apqc-verify"
  - type: "about"
    target: "SPC-contexts"
  - type: "cites"
    target: "PIN-R1-impl-appliedpqc"
  - type: "cites"
    target: "FND-004192"
    note: "the verifier-side negative-test gap in the same crate"
  - type: "cites"
    target: "FND-004150"
    note: "another mutation of this crate that the offline suite does not see"
  - type: "cites"
    target: "FND-005004"
    note: "the depth-zero test gap in the same crate"
finding_type: "vector-gap"
claim: "In AppliedPQC/shrincs-rs at e4b37e8c7536ae54f616f55d7e5f73970ad18918, no test that runs under `cargo test --release --locked` (with or without the blake3 feature) signs or verifies with a non-empty context in a byte-exact comparison. The stateful path hashes [0, len(ctx)] || ctx || sl_root || message (src/lib.rs L317-318 for signing, L380-381 for verifying) and the stateless path hashes [0, len(ctx)] || ctx || ... (src/stateless.rs L250-252, L296-297). A build that keeps the two-byte prefix but replaces ctx with nothing in both sign and verify produces identical bytes for every offline test and passes the whole suite, because: the six rows of tests/upstream/signatures_valid.csv have ctx and opt_rand empty, so the byte-exact assertion at tests/upstream.rs L67-68 compares unchanged signatures; tests/kat.json has no ctx field; tests/kat.rs signs only with b\"\"; the one negative context test (tests/kat.rs L150) verifies a b\"\"-signed signature under b\"ctx\", whose length differs, so the prefix alone still rejects it; tests/structure.rs L146-151 rejects a 256-byte context before hashing; and tests/acvp.rs returns early (L86-88) when the NIST JSON has not been fetched, which is the case in the offline job. The same argument applies to a build that ignores the caller's opt_rand: every offline signature is made with opt_rand None, and the only opt_rand consumer is the vector-gated acvp test. A build that also drops the length prefix is caught, by tests/kat.rs L150."
targets:
  - "COD-apqc-sign"
  - "COD-apqc-verify"
  - "SPC-contexts"
  - "PIN-R1-impl-appliedpqc"
claimed_severity: "informational"
severity_argument: "The informational row of policy/severity.yaml covers test coverage with no known effect on a property: the crate as pinned hashes the context correctly, and this finding is about which regression the offline suite would notice. It matches the calibration of the other three mutation-survival gaps already recorded for this crate (FND-004192, FND-004150, FND-005004, all informational vector-gap records). The security consequence is real but conditional on a fork or vendored copy shipping a context-dropping build: signatures would then depend only on the context length, so a signature made for one protocol would verify under any other protocol's context of the same length."
assumptions:
  - "The mutation under test is the one the question names: the two-byte prefix [0, len(ctx)] stays, the ctx bytes are removed from the hashed input, in both the signing and the verifying function, on both the stateful and the stateless paths."
  - "`cargo test --release --locked` is the offline job in .github/workflows/ci.yml L63-68; the NIST-vector job (L91-126) runs `./fetch-vectors.sh` first and the interop job (L128-166) checks out shrincs-bip, so neither is part of an offline run."
  - "Purely static reading of the pinned commit; the crate was not built or executed, and no test was run (protocol F2, and no Rust toolchain on the reviewing host)."
evidence: "Static reading of AppliedPQC/shrincs-rs at e4b37e8c7536ae54f616f55d7e5f73970ad18918: src/lib.rs L281-318 (sign_with_limit, prefix and bound) and L346-381 (verify, same prefix and bound), src/stateless.rs L238-300 (external-call prefix in slh_dsa_sign and slh_dsa_verify), tests/upstream.rs L52-73 with tests/upstream/signatures_valid.csv (six rows, ctx and opt_rand empty), tests/kat.rs L85-125 and L146-151, tests/structure.rs L104-152, tests/suites.rs L28-66, tests/acvp.rs L85-136, .github/workflows/ci.yml L63-68 and L91-166, interop.py L53-76, and tests/kat.json (no ctx key). The only non-empty context in the offline suite is the b\"ctx\" literal at tests/kat.rs L150 and the 256-byte array at tests/structure.rs L144."
finder_confidence: 0.93
prior_art: "Checked every merged finding, coverage note and graveyard record that mentions PIN-R1-impl-appliedpqc, plus the open PRs. FND-004192 records that no test offers a signature with trailing bytes or a 256-byte context to the verifier; FND-004150 records that no test fails when the stateful verifier stops checking the WOTS+C constant sum; FND-005004 records that no test signs a depth-zero tree; FND-005764 covers the crate's tooling (regenerate-kat.py, interop, acvp). COV-LSE-000004 read the verifier's ctx binding against the reference and found no divergence, and GRV-000981, GRV-002947, GRV-000663 and GRV-002460 cover the prefix bytes and the 255/256-byte boundary across implementations. None asks which build survives the offline suite: the ctx bytes are never compared byte-for-byte offline, and the length-only prefix is what makes the mutation invisible."
task: "TASK-901078"
lease: "LSE-008508"
---

## What the text says

In `AppliedPQC/shrincs-rs` (`src/lib.rs` L317-318 and L380-381, `src/stateless.rs` L250-252 and L296-297), both signing and verifying hash `[0, len(ctx)]`, then the `ctx` bytes, then the roots and the message.

## The issue

This is about the Rust port's test suite, not the scheme. The crate binds the context correctly, but no test that runs offline signs with a non-empty context and compares bytes: the upstream vector rows have an empty `ctx` column, `kat.json` has no context field, and the suite's own signatures all use `b""`. The only non-empty contexts offline are a negative check whose lengths differ and a 256-byte error that returns before hashing.

## Does it matter

The pinned code is right. A fork that kept the `[0, len]` prefix but stopped hashing the context bytes would ship with a green suite while its signatures depended only on a context's length, so a signature made for one protocol would verify under any other context of the same length, and non-empty contexts would stop interoperating. The gap is informational: two CI jobs would catch it, but both need a network fetch.

## What would fix it

One offline test that signs the same message under `b"aa"` and `b"ab"` and asserts that the signatures differ and that each verifies only under its own context; and one that signs with a caller-supplied `opt_rand` and asserts it differs from the `None` run.

## Words I introduce

None. "Offline suite" means the `cargo test --release --locked` job at `.github/workflows/ci.yml` L63-68; "mutation" means a deliberately broken build used to check whether a test notices.

---

## Technical analysis

### Where the context enters the hash

| path | function | hashed input | lines |
|---|---|---|---|
| stateful sign | `Shrincs256::sign_with_limit` | `[0, len(ctx)] ‖ ctx ‖ sl_root ‖ message` | `src/lib.rs` L317-318 |
| stateful verify | `Shrincs256::verify` | same | `src/lib.rs` L380-381 |
| stateless sign | `stateless::slh_dsa_sign` | `[0, len(ctx)] ‖ ctx ‖ message` | `src/stateless.rs` L250-252 |
| stateless verify | `stateless::slh_dsa_verify` | same | `src/stateless.rs` L296-297 |

Both paths check `ctx.len() >= 256` first (`src/lib.rs` L287, L347; `src/stateless.rs` L293) and return the documented error or `false`, so the two-byte length prefix is well defined for every accepted context.

### Every offline path uses an empty context

| test | context used | comparison | would a ctx-dropping build still pass |
|---|---|---|---|
| `tests/upstream.rs::signatures_match_upstream` | `ctx` column of the CSV, empty in all six rows | `assert_eq!(sig, expected)` (L67) | yes — empty context contributes no bytes either way |
| `tests/upstream.rs` same test, verification | same empty `ctx` | `verify(&message, &expected, &ctx, &pk)` (L69) | yes |
| `tests/kat.rs` stateful/stateless round trips | `b""` (L90, L98, L111, L147, L180) | own signature must verify | yes — signer and verifier drop the same bytes |
| `tests/kat.rs` L150 "context swap" | signs `b""`, verifies `b"ctx"` | asserts `!verify(...)` | yes — the lengths 0 and 3 differ, so the prefix alone rejects it |
| `tests/kat.rs` tamper and truncation loops | `b""` | rejection expected | yes |
| `tests/structure.rs` L104-140 | `b""` | cross-implementation agreement, fallback paths | yes |
| `tests/structure.rs::a_long_context_is_an_error_not_a_panic` | 256 bytes (L144) | error before hashing | yes — never reaches the hash |
| `tests/suites.rs` (blake3 feature) | `b""` (L33, L37, L58-59) | round trips and cross-suite separation | yes |
| `tests/acvp.rs::signatures_match_nist_vectors` | no context (internal interface) | `assert_eq!(got, want)` against NIST | skipped — `vectors(...)` returns `None` without `./fetch-vectors.sh` (L86-88) |

The two assertions that could have constrained the context are the ones that do not: the swap test varies the length, and the vector rows have nothing in the column.

### What the mutation changes, and what notices

Take the mutation to be `bound = [&prefix, ctx, sl_root, message]` replaced by `bound = [&prefix, sl_root, message]` in both `sign_with_limit` and `verify`, with the stateless pair changed the same way, and the prefix left alone.

- **Every offline signature stays byte-identical**, because every offline context is empty: `[0, 0] ‖ "" ‖ ...` and `[0, 0] ‖ ...` hash the same bytes.
- **The round trips stay green**, because the signer and verifier are mutated together.
- **The swap test stays green**, because `[0, 0]` and `[0, 3]` still differ before any context byte would have been hashed.
- **The 256-byte case stays green**, because the length check precedes the hash.
- **The NIST test stays skipped** without the downloaded vectors, and those vectors use the internal interface, which has no context at all.

Now drop the prefix as well, and the picture changes: `tests/kat.rs` L150 fails, because a signature made under `b""` would then verify under `b"ctx"`. That is the whole offline safety net for this parameter — one length comparison, which is exactly what the question's variant preserves.

The `opt_rand` variant behaves the same way. `tests/upstream.rs` reads the column at L60-61 but every row has it empty, and `sign(..., None)` is used throughout `kat.rs` and `structure.rs`. The only caller that supplies `opt_rand` is `tests/acvp.rs` L111-127, which compares against NIST signatures and returns early when the JSON is missing.

### The guards that do exist

| job | what it runs | needs | would it catch the mutation |
|---|---|---|---|
| `fmt, lints and tests` | `cargo test --release --locked`, and with `--features blake3` (L63-68) | nothing | no |
| `NIST ACVP vectors` | `./fetch-vectors.sh`, then `--test acvp` (L91-126) | network | no for the context (internal interface), yes for `opt_rand` |
| `interop` | `regenerate-kat.py --check`, `interop.py --cases 8` (L128-166) | network checkout of `shrincs-bip` | yes — `interop.py` L63 draws contexts of 0 to 7 bytes and L76 cross-verifies against the reference |

So the offline suite is exactly the complement of the two network jobs, and the context lives only in the network half: `interop.py` is the single place where a non-empty context meets a byte-exact comparison, and it cannot run without the reference.

### Why this is a coverage finding rather than an implementation bug

The pinned code binds the context on both paths and rejects lengths of 256 and above before hashing; the coverage note `COV-LSE-000004` already read that binding against the reference and found no divergence. The claim here is narrower and testable: remove the context bytes from both sides, keep the length prefix, run the offline job, and nothing fails. A test that signs `b"aa"` and `b"ab"` with one key would turn this into a failing assertion in a single line, which is why the fix is cheap and the record is informational.
