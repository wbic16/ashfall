crate: anyhow
examined-version: 1.0.100 (lock resolution in ravel)
what: A flexible concrete Error type: one `anyhow::Error` wrapping
  any `std::error::Error + Send + Sync`, with context chains
  (`Context`), formatted bail-outs (`anyhow!`, `bail!`, `ensure!`),
  and downcasting back to the concrete error.
own-tree: Zero. anyhow 1.0.100 has no dependencies at all — its
  manifest's only feature is `std` (default on); there is no
  backtrace crate (capture, when it happens, is std's own
  `std::backtrace` behind a build-probe). It does carry a
  build.rs: it compiles small probe programs with the build's own
  rustc to detect nightly `error_generic_member_access` support —
  feature detection only; it writes no generated code into the
  crate and reaches nothing outside the target directory.
needed-for: Error propagation across essentially the whole ravel
  tree (the daemon, the graph layer, the CLI): `Result<T>` with
  context strings is the codebase's one error idiom, and the
  alternative in-tree error enum would be a tree-wide rewrite to
  save exactly one dependency-free crate.
verdict: pass
disposition: AUDIT COMPLETE — replaces the census record of
  EE 1037 (status: unaudited) with an examined pass, 2026-11-27,
  EE 1061.
reasoning: Examined from source: 4,459 lines across 12 modules
  (lib.rs docs/API, error.rs the erased-error core, chain.rs,
  context.rs, fmt.rs, kind.rs, wrapper.rs, ptr.rs, macros.rs,
  ensure.rs, backtrace.rs, nightly.rs). The crate does no I/O, no
  networking, no allocation beyond the one box per error value.
  Its unsafe is real and named: ~121 hits, concentrated in
  error.rs (90) and ptr.rs (11) — the type-erasure core, where a
  `*mut ()` plus a hand-written vtable (object_downcast,
  object_drop, object_ref) stands in for a trait object so Error
  can be one thin pointer and context can wrap without a second
  allocation. That is the crate's whole design, it is the most
  scrutinised error crate in the ecosystem (dtolnay), and the
  invariants are local: every vtable entry is generated per
  concrete E in the same module that defines the erasure. The
  remaining unsafe (fmt.rs, ensure.rs, context.rs, lib.rs) is
  small-count and of the same character. Pass: zero tree, no
  ambient authority, unsafe confined to a reviewed erasure core.
audited-by: Emise, ravel ashfall convergence (leg D), 2026-11-27, EE 1061.
