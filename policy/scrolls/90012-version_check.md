crate: version_check
examined-version: 0.9.5
what: Tiny crate to check the version of the installed/running rustc.
own-tree: 0 direct (non-optional) deps — crates.io metadata for the examined version.
needed-for: appears in 21 managed repos; versions seen: 0.9.4, 0.9.5; direct in: none — transitive only.
verdict: pass
reasoning: Zero-dependency build-time rustc version probe. Build scripts only; nothing ships in a runtime tree because of it.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
