crate: serde_core
examined-version: 1.0.229
what: Serde traits only, with no support for derive -- use the `serde` crate instead
own-tree: 1 direct (non-optional) deps (serde_derive) — crates.io metadata for the examined version.
needed-for: appears in 14 managed repos; versions seen: 1.0.228, 1.0.229; direct in: none — transitive only.
verdict: pass
reasoning: The core trait half of serde 1.0's split, split out by the serde project itself. serde's seed audit (PASS) covers the framework; this scroll records the component under its own name so trees naming serde_core stop reading as unexamined.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
