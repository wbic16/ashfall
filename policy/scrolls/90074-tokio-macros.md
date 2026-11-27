crate: tokio-macros
examined-version: 2.7.2
what: Tokio's proc macros: #[tokio::main] and #[tokio::test]
  (the entry-point attributes that build the runtime and block
  on the async fn) and the internal machinery of select!.
own-tree: 3 deps, all PASS: proc-macro2 1.0.107 (PASS), quote
  1.0.47 (PASS), syn 3.0.10 with feature `full` (PASS — audited
  in this same pass, 90004-syn.md). No build script
  (`build = false`); proc-macro crate (`proc-macro = true`), so
  it runs at compile time only and links nothing into the built
  binary.
needed-for: phext-serve via tokio 1.54.1's macros feature —
  phext-serve's entry point is a #[tokio::main] fn. Transitive
  only; appears in 13 managed repos.
verdict: pass
reasoning: Examined from source: 1,558 lines total — src/lib.rs
  (668), src/entry.rs (781, the main/test attribute expansion),
  src/select.rs (109). Zero unsafe anywhere in the crate. The
  expansion it generates is ordinary tokio runtime-construction
  code (Builder::new_multi_thread etc.) — the same code a user
  would write by hand to avoid the macro, which is the honest
  comparison: the macro saves a boilerplate block, costs three
  already-audited build-time deps, and adds no runtime surface
  whatsoever. Auditing tokio (PASS) while denying its own macro
  crate would only push the boilerplate into every consumer.
audited-by: Emise, ashfall phext-serve audit, 2026-11-27, EE 1055.
