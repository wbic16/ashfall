crate: windows-targets
examined-version: 0.53.5
what: Import libs for Windows
own-tree: 9 direct (non-optional) deps (windows-link, windows_aarch64_gnullvm, windows_aarch64_msvc, windows_i686_gnu, windows_i686_gnullvm, windows_i686_msvc, windows_x86_64_gnu, windows_x86_64_gnullvm, windows_x86_64_msvc) — crates.io metadata for the examined version.
needed-for: appears in 18 managed repos; versions seen: 0.42.2, 0.48.0, 0.48.5, 0.52.0, 0.52.6; direct in: none — transitive only.
verdict: pass
reasoning: The link-target hub of the windows-* family: it names windows-link and the per-target data crates (each passed in this same pass). Target-gated and inert off Windows; a component of the windows-sys pass.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
