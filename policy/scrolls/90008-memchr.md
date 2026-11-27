crate: memchr
examined-version: 2.8.3
what: Provides extremely fast (uses SIMD on x86_64, aarch64 and wasm32) routines for 1, 2 or 3 byte search and single substring search.
own-tree: 0 direct (non-optional) deps; optional: log, rustc-std-workspace-core — crates.io metadata for the examined version.
needed-for: appears in 22 managed repos; versions seen: 2.5.0, 2.6.4, 2.7.1, 2.7.4, 2.7.5; direct in: none — transitive only.
verdict: under-review
disposition: REVIEW — under review per Will, 2026-11-27 (phstbox total-complexity comparison); no verdict until that review lands.
reasoning: Recorded as under review by ruling. Use remains a finding meanwhile.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
