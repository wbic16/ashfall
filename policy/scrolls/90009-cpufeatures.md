crate: cpufeatures
examined-version: 0.3.1
what: Lightweight runtime CPU feature detection for aarch64, loongarch64, and x86/x86_64 targets, with no_std support and support for mobile targets including Android and iOS
own-tree: 4 direct (non-optional) deps (libc, libc, libc, libc) — crates.io metadata for the examined version.
needed-for: appears in 21 managed repos; versions seen: 0.2.11, 0.2.12, 0.2.17, 0.2.7, 0.2.9; direct in: none — transitive only.
verdict: pass
reasoning: Runtime CPU feature detection for the RustCrypto stack; its only dep is libc on the targets that need it (passed in this same pass). Part of the sha2 tree Will approved.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
