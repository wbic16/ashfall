crate: tracing
examined-version: 0.1.44
what: Application-level tracing for Rust.
own-tree: 2 direct (non-optional) deps (pin-project-lite, tracing-core); optional: log, tracing-attributes — crates.io metadata for the examined version.
needed-for: appears in 12 managed repos; versions seen: 0.1.37, 0.1.40, 0.1.41, 0.1.44; direct in: exo, holostore, openfang, phext-mcp, protocol.
verdict: fail
disposition: Replace with the phext-native trace replacement (Will, 2026-11-27: "built a phext-native trace replacement"). Verification of the replacement is a sibling report's subject, not this scroll's.
reasoning: Superseded by a first-party mechanism: Will built a phext-native trace replacement, and the doctrine prefers the lineage's own instrument over an imported facade-plus-subscriber ecosystem (tracing-core, tracing-attributes, and the subscriber tail that follows it into trees). Fleet census: direct in exo and openfang, transitive-only in 9 more repos. Migration target is the phext-native replacement; existing uses are findings until they move.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
