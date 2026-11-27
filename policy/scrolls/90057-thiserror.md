crate: thiserror
examined-version: 2.0.21
what: derive(Error)
own-tree: 1 direct (non-optional) deps (thiserror-impl) — crates.io metadata for the examined version.
needed-for: appears in 14 managed repos; versions seen: 1.0.40, 1.0.48, 1.0.50, 1.0.56, 1.0.69; direct in: gluesql, openfang, phext-mcp, protocol, rust-mcp-filesystem.
verdict: fail
disposition: Exiled by Will, 2026-11-27 ("likely exiled" — the direct-use census below is the confirming data).
reasoning: Will asked whether we even use it directly. Measured answer (fleet manifests + locks, EE 1032): direct in exactly 2 of 53 repos — openfang and protocol, both ordinary [dependencies]; transitive-only in 11 more, where it arrives inside other crates' error handling. A derive macro for error enums, dragging thiserror-impl and the proc-macro stack into every build that touches it, to generate Display impls that are a few hand-written lines each. Exile costs two repos a small hand-write; keeping it costs every future build the stack. Verdict: fail.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
