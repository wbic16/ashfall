crate: futures
examined-version: 0.3.32
what: An implementation of futures and streams featuring zero allocations, composability, and iterator-like interfaces.
own-tree: 6 direct (non-optional) deps (futures-channel, futures-core, futures-io, futures-sink, futures-task, futures-util); optional: futures-executor — crates.io metadata for the examined version.
needed-for: appears in 9 managed repos; versions seen: 0.3.28, 0.3.29, 0.3.30, 0.3.31, 0.3.32; direct in: LocustDB, gluesql, openfang, protocol, rust-mcp-filesystem.
verdict: pending-examination
disposition: Will, 2026-11-27: "likely ok" — adopt-pending-examination, leaning pass.
reasoning: No verdict yet: the futures family's own tree (the futures-* subcrates, pin-utils, slab, and the executor's heavier tail in futures-util) has not been examined as a family. Will's disposition leans pass; the examination is the open step and this scroll records the pending state so the family's use is a tracked question, not an unexamined default.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
