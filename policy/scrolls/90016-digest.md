crate: digest
examined-version: 0.10.7
what: Traits for cryptographic hash functions and message authentication codes
own-tree: 1 direct (non-optional) deps (crypto-common); optional: blobby, block-buffer, const-oid, subtle — crates.io metadata for the examined version.
needed-for: appears in 20 managed repos; versions seen: 0.10.6, 0.10.7; direct in: none — transitive only.
verdict: pass
reasoning: The Digest trait crate under sha2. Its one required dep is crypto-common (passed in this same pass); block-buffer and subtle arrive only through its optional features and are likewise passed in this same pass. Part of the sha2 tree Will approved — passing the hash while failing its trait would be bookkeeping, not audit.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
