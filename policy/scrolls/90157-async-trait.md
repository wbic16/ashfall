crate: async-trait
examined-version: 0.1.92
what: Type erasure for async trait methods
own-tree: 3 direct (non-optional) deps (proc-macro2, quote, syn) — crates.io metadata for the examined version.
needed-for: appears in 9 managed repos; versions seen: 0.1.68, 0.1.74, 0.1.77, 0.1.88, 0.1.89; direct in: gluesql, holostore, openfang, rust-mcp-filesystem.
verdict: fail
disposition: EXILED by Will, 2026-11-27: do not use; migrate to native async-fn-in-trait.
reasoning: Exiled by ruling. The macro exists to paper over a language gap that closed: async fn in traits is stable since Rust 1.75, and return-position impl Trait in traits covers the object-safety-adjacent cases this crate boxed around. Every use also drags the proc-macro stack (syn/quote/proc-macro2) into the build. Fleet census: direct in openfang (normal) and gluesql (dev only), transitive-only in 7 more repos — a small, named migration. Existing uses are findings.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
