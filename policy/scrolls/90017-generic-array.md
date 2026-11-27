crate: generic-array
examined-version: 0.14.7
what: Generic types implementing functionality of arrays
own-tree: 2 direct (non-optional) deps (typenum, version_check); optional: serde, zeroize — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 0.14.7; direct in: none — transitive only.
verdict: pass
reasoning: Two deps (typenum, version_check — both passed in this same pass). Generic-length arrays were the missing std shape the digest stack is built on; part of the sha2 tree Will approved.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
