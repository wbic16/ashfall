crate: subtle
examined-version: 2.6.1
what: Pure-Rust traits and utilities for constant-time cryptographic implementations.
own-tree: 0 direct (non-optional) deps — crates.io metadata for the examined version.
needed-for: appears in 16 managed repos; versions seen: 2.5.0, 2.6.1; direct in: openfang.
verdict: pass
reasoning: Zero-dependency constant-time primitives from the RustCrypto line. Constant-time comparison is a mechanism std does not provide and hand-rolling it is how cryptographic code goes wrong; this is the careful implementation.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
