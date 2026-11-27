crate: bitflags
examined-version: 2.13.2
what: A macro to generate structures which behave like bitflags.
own-tree: 0 direct (non-optional) deps; optional: arbitrary, bytemuck, serde_core — crates.io metadata for the examined version.
needed-for: appears in 17 managed repos; versions seen: 0.4.0, 1.3.2, 2.10.0, 2.11.0, 2.11.1; direct in: none — transitive only.
verdict: pass
reasoning: Zero required deps in its base shape. A macro that generates flag types; the alternative is hand-rolled bit constants with worse type safety. The fleet's duplicate-version findings for bitflags (1.x vs 2.x in single trees) stand as findings — passing the crate does not bless carrying two of it.
audited-by: Emise, ashfall fleet audit, 2026-11-27, EE 1037.
