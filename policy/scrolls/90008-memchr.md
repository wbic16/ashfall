crate: memchr
examined-version: 2.8.3
what: Extremely fast search for 1, 2 or 3 bytes, or a single
  substring, in a byte slice — SIMD-accelerated (SSE2/AVX2 on
  x86_64, NEON on aarch64, simd128 on wasm32) with a portable
  scalar fallback.
own-tree: Zero required deps. Both optional deps are off in
  phext-serve's tree: `log` (PASS; behind the `logging` feature,
  not enabled) and rustc-std-workspace-core (std-internal builds
  only). phext-serve's lock entry for memchr has no dependencies
  list. No build script (`build = false`) — SIMD selection is
  runtime CPU-feature detection, not build-time codegen.
needed-for: phext-serve via serde_json 1.0.154 (PASS), whose
  parser (src/read.rs) and serializer scan bytes through memchr
  — it is the byte-search hot path of every JSON document
  phext-serve serves. Transitive only; appears in 22 managed
  repos.
verdict: pass
disposition: REVIEW COMPLETE — this examination closes the
  under-review recorded EE 1037 (phstbox total-complexity
  comparison) with a pass verdict, 2026-11-27, EE 1055.
reasoning: Examined from source: 15,824 lines including its
  in-tree test suites, #![no_std], laid out as
  src/arch/{x86_64/{sse2,avx2}, aarch64/neon, wasm32/simd128,
  all/generic} — per-arch SIMD modules over one generic scalar
  implementation that is plain safe Rust. 349 unsafe hits are
  concentrated where they must be: the arch modules' intrinsic
  loads over raw pointers, each bounded by the slice length the
  safe public API (memchr/memmem over &[u8]) hands down, with
  runtime feature detection choosing the widest safe path. The
  complexity comparison the review waited on resolves as
  follows: memchr carries zero tree, one purpose, and no build
  script; the work it does cannot be removed from the tree,
  only moved — into serde_json's slower scalar scanning or into
  a first-party SIMD byte-search, which would be this same
  unsafe surface written by us with less testing behind it
  (BurntSushi's crate is the ecosystem's reference
  implementation, shared by ripgrep and serde_json alike).
  Pass; the cost is internal unsafe in one leaf, contained and
  named here.
audited-by: Emise, ashfall phext-serve audit, 2026-11-27, EE 1055.
