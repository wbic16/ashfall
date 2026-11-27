crate: windows-sys
examined-version: 0.61.2
what: Rust for Windows
own-tree: 1 direct (non-optional) deps (windows-link) — crates.io metadata for the examined version.
needed-for: appears in 19 managed repos; versions seen: 0.45.0, 0.48.0, 0.52.0, 0.59.0, 0.60.2; direct in: none — transitive only.
verdict: pass
reasoning: Target-gated Windows API bindings: the versions the fleet actually carries (0.45–0.52) ride on the windows-targets data crates, and the current line depends on windows-link, a single small linker shim — on every non-Windows target all of it compiles to nothing. It enters fleet trees through cross-platform crates (mio/tokio, the nix lineage) that the estate runs on Linux. The pass is for the crate as a target artifact; a first-party Windows-targeted adoption would be a new audit question.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
