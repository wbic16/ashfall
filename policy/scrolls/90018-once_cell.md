crate: once_cell
examined-version: 1.21.4
what: Single assignment cells and lazy values.
own-tree: 0 direct (non-optional) deps; optional: critical-section, parking_lot_core, portable-atomic — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 1.17.1, 1.17.2, 1.18.0, 1.19.0, 1.21.3; direct in: none — transitive only.
verdict: pass
reasoning: Zero required deps in its base shape. Single-purpose lazy initialization; much of its surface is now std (OnceLock), which caps its future growth, but the crate itself is a leaf the fleet's existing trees already carry inertly. Pass covers the base crate; new direct adoption should prefer std OnceLock where it fits.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
