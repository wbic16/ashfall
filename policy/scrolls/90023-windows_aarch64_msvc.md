crate: windows_aarch64_msvc
examined-version: 0.53.1
what: Import lib for Windows
own-tree: 0 direct (non-optional) deps — crates.io metadata for the examined version.
needed-for: appears in 19 managed repos; versions seen: 0.34.0, 0.42.2, 0.48.0, 0.48.5, 0.52.0; direct in: none — transitive only.
verdict: pass
reasoning: Zero-dependency prebuilt import-library data for one Windows target; inert in every Linux build. Component of the windows-sys pass — its bulk is data, not code, and none of it executes here.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
