crate: typenum
examined-version: 1.20.1
what: Typenum is a Rust library for type-level numbers evaluated at compile time. It currently supports bits, unsigned integers, and signed integers. It also provides a type-level array of type-level numbers, but its implementation is incomplete.
own-tree: 0 direct (non-optional) deps; optional: scale-info — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 1.16.0, 1.17.0, 1.19.0, 1.20.1; direct in: none — transitive only.
verdict: pass
reasoning: Zero-dependency compile-time type-level integers; the foundation under generic-array and the RustCrypto stack approved in this same pass. No runtime cost exists to object to — it is arithmetic the compiler does.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
