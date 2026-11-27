crate: crypto-common
examined-version: 0.1.7
what: Common traits used by cryptographic algorithms
own-tree: 2 direct (non-optional) deps (generic-array, typenum); optional: rand_core — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 0.1.6, 0.1.7; direct in: none — transitive only.
verdict: pass
reasoning: Trait-and-helper crate for the RustCrypto stack; its deps (generic-array, typenum) are both passed in this same pass. Part of the sha2 tree Will approved.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
