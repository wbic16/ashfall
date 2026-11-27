crate: serde_derive
examined-version: 1.0.229
what: Macros 1.1 implementation of #[derive(Serialize, Deserialize)]
own-tree: 3 direct (non-optional) deps (proc-macro2, quote, syn) — crates.io metadata for the examined version.
needed-for: appears in 21 managed repos; versions seen: 1.0.188, 1.0.189, 1.0.190, 1.0.196, 1.0.210; direct in: none — transitive only.
verdict: pass
reasoning: The derive half of serde, whose framework audit is a seed PASS naming this exact stack as the accepted price. Its tree includes syn, whose own status is under review per Will (2026-11-27): this pass covers serde_derive as a component of the audited serde path, and if the syn review lands fail, this scroll is revisited in the same motion.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
