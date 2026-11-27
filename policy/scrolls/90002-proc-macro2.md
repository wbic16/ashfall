crate: proc-macro2
examined-version: 1.0.107
what: A substitute implementation of the compiler's `proc_macro` API to decouple token-based libraries from the procedural macro use case.
own-tree: 1 direct (non-optional) deps (unicode-ident) — crates.io metadata for the examined version.
needed-for: appears in 24 managed repos; versions seen: 1.0.103, 1.0.105, 1.0.106, 1.0.107, 1.0.39; direct in: none — transitive only.
verdict: pass
reasoning: Build-time only. One dep (unicode-ident, passed). Fleet fact (EE 1032 census): declared directly in zero managed repos — it exists purely as the token-stream foundation under derive macros the estate has already accepted (serde's scroll names this stack as the accepted price of derive). Passing it records that acceptance at the crate level; it is not an invitation to new proc-macro adoption, which goes through audit like anything else.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
