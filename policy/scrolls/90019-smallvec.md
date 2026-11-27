crate: smallvec
examined-version: 1.16.6
what: 'Small vector' optimization: store up to a small number of items on the stack
own-tree: 0 direct (non-optional) deps; optional: arbitrary, bincode, malloc_size_of, serde, unty — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 1.10.0, 1.11.0, 1.11.1, 1.13.1, 1.13.2; direct in: none — transitive only.
verdict: pass
reasoning: Zero required deps. Stack-allocated small vectors — a performance mechanism with no std shape, single-purpose and self-contained.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
