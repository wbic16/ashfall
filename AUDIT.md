# ashfall — fleet audit

Generated EE 1037 (2026-11-27) by ashfall 0.1.0 in **report mode** (findings only; not a gate anywhere). This is the first fleet audit under the ashfall name and the extended audit phext; it supersedes the phext-dep-lint BASELINE.md of EE 1029.

## What changed since the baseline

Two things, in order. First, the tool was renamed (phext-dep-lint → ashfall, wbic16/ashfall, crates.io `ashfall` 0.1.0) and re-run against the same fleet with the seed policy: **identical result — 6,055 violations, same counts by kind** (55 project entries now, not 54: ashfall itself joined the managed set, passing). The rename changed no findings.

Second, the audit phext was extended from 14 scrolls to the whole fleet census: every distinct crate appearing in any managed tree now has a scroll — **1,602 crates** in total. Verdicts were recorded only where a genuine examination supports one; the rest are recorded-unaudited entries carrying their pull-in counts. Will's rulings of 2026-11-27 (00:17 CST) are incorporated as recorded.

## Headline

- **54 repositories linted, 55 project entries: 10 pass, 45 fail.**
- **5,266 violations** (baseline 6,055; **−789**):
  - `unaudited-transitive`: 3,996 (was 4,741)
  - `unaudited-direct`: 619 (was 756)
  - `duplicate-versions`: 345 (unchanged)
  - `unvendorable-source`: 155 (unchanged)
  - `audit-failed-direct`: 91 (was 19)
  - `audit-failed-transitive`: 24 (was 3)
  - `budget-exceeded`: 19 (unchanged)
  - `no-lock`: 17 (unchanged)
- The −882 drop in unaudited findings is the audit extension working: crates with passing audits stopped being findings. +93 findings moved the other way — from unaudited to **audit-failed** — because thiserror, async-trait, and tracing now carry FAIL verdicts: a finding with a decision attached is progress, not regression.
- phorge flipped from fail to pass on the strength of the new audits alone.

## The audit phext now

- **51 PASS** (10 seed + 41 new), **7 FAIL** (4 seed + thiserror, async-trait, tracing).
- **7 under review** (Will, 2026-11-27 — the phstbox total-complexity comparison reviews them; no verdict recorded): rand, syn, chrono, memchr, getrandom, miniz_oxide, clap.
- **1 pending examination**: futures — Will: "likely ok"; recorded as adopt-pending-examination, leaning pass, with the futures-* family scrolls pointing at the same open examination.
- **1,536 recorded-unaudited**: an entry in the record (fleet use, versions, direct/transitive), not a verdict. Their use remains a finding.
- Dispositions on record: raw_sync and shared_memory — verdicts FAIL, **removal in progress** (Will: remove from SQ, primitives re-implemented first-party; SQ's two exceptions are annotated with the ruling and stand until the removal lands). tracing — FAIL, replace with the phext-native trace replacement Will built (verification of the replacement is a sibling report's subject). async-trait — FAIL, exiled; migrate to native async-fn-in-trait.

## Direct vs transitive — the question Will asked

"thiserror + the proc-macro stack — are we using it directly?" Measured from fleet manifests and locks (EE 1032):

- **thiserror: direct in exactly 2 of 53 repos** — openfang and protocol, both ordinary `[dependencies]`. Transitive-only in 11 more. The exile costs two repos a small hand-write of Display impls.
- **syn, quote, proc-macro2: direct in 0 of 53 repos** — never declared anywhere, not even as build-dependencies. They exist purely as transitive build-time weight under derive macros, in 24 repos. proc-macro2 and quote are passed in this pass as components of the already-accepted serde derive path; syn itself is under review by Will's ruling, and serde_derive's new PASS scroll records that it is revisited if the syn review lands fail.
- async-trait (for the exile's migration list): direct in openfang (normal) and gluesql (dev only); transitive-only in 7.
- tracing (for the replacement's migration list): direct in exo and openfang; transitive-only in 9.

## Worst trees (transitive packages, resolved lock)

| # | Project (repo) | Direct | Transitive | Budget | Violations |
|---|---|---:|---:|---:|---:|
| 1 | openfang-api (openfang) | 79 | 819 | 60 | 916 |
| 2 | holo_accord (holostore) | 41 | 684 | 60 | 645 |
| 3 | exo_rs (exo) | 24 | 535 | 60 | 509 |
| 4 | disentangle-cli (protocol) | 52 | 495 | 60 | 520 |
| 5 | gluesql-cli (gluesql) | 69 | 349 | 60 | 421 |
| 6 | jeff-mitchell-dev-backend (jeff-mitchell-dev) | 4 | 349 | 60 | 307 |
| 7 | locustdb (LocustDB) | 46 | 334 | 60 | 288 |
| 8 | actix-web-datetime-backend (actix-web-datetime) | 3 | 259 | 60 | 219 |
| 9 | ravel (ravel) | 14 | 239 | 60 | 198 |
| 10 | phext-lattice (phext-lattice) | 18 | 217 | 60 | 171 |

## Passing entries

- ashfall (ashfall) — direct 0, transitive 0
- echolocation (echolocation) — direct 2, transitive 2
- exodroid-firmware (exodroid) — direct 0, transitive 0
- kgoat (kgoat) — direct 1, transitive 2
- novafox-bench (nova-fox) — direct 1, transitive 2
- phdoc (phdoc) — direct 1, transitive 2
- phextura (phextura) — direct 1, transitive 2
- phorge (phorge) — direct 2, transitive 11
- vtpu-runtime (exo-plan) — direct 0, transitive 0
- vtpu-runtime (vtpu) — direct 0, transitive 0

## The remaining audit queue (most-used still-unaudited crates)

- `futures` — in 27 project trees
- `rand` — in 24 project trees
- `syn` — in 24 project trees
- `chrono` — in 23 project trees
- `getrandom` — in 22 project trees
- `memchr` — in 22 project trees
- `cc` — in 19 project trees
- `futures-util` — in 17 project trees
- `bumpalo` — in 16 project trees
- `url` — in 16 project trees
- `zeroize` — in 16 project trees
- `gluesql-core` — in 16 project trees
- `reqwest` — in 15 project trees
- `idna` — in 15 project trees
- `rand_chacha` — in 15 project trees
- `rand_core` — in 15 project trees
- `wasm-bindgen` — in 15 project trees
- `windows_i686_gnullvm` — in 14 project trees
- `hashbrown` — in 14 project trees
- `heck` — in 14 project trees
- `js-sys` — in 14 project trees
- `miniz_oxide` — in 14 project trees
- `mio` — in 14 project trees
- `pin-project-lite` — in 14 project trees
- `ring` — in 14 project trees

## Notes

- nixpkgs remains excluded: a promisor-partial NixOS fork, not a managed Rust project.
- libphext-rs still has no Cargo.lock at exo HEAD (`no-lock`): for the format's own library, its transitive tree remains unverifiable — the standing finding from the baseline, unchanged.
- The Jenkins job spec (report mode) rides in `jenkins/`; creating the `ashfall` Pipeline job remains blocked on ranch Jenkins console/API access.
- Method: fleet checkouts refreshed to exo on aletheia-core; crates.io metadata (description + examined-version dependency lists) fetched for the verdict set and every crate in ≥12 repos or direct in ≥3; scroll own-tree fields quote that metadata. Recorded-unaudited scrolls state the census facts only.
